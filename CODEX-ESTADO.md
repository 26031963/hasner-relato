# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 22:35** · publicado em **19/12/2026 22:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 22:35 · sessao 169829426f07 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir bordas transacionais, recusas novas e carregadores AST | onde: app/ponto/portas/celula.py:277

As referências ao código da cópia usam a numeração da base c3. As alterações posteriores são identificadas pelas posições de destino do diff x_1. Os três bloqueios correspondem à ordem das travas, às recusas introduzidas pela c4 e à incompatibilidade dos testes existentes. Ocorrências nominais em produção, execução dos testes e impasses efetivos [nao verificado]. [nao verificado]

## 1. Censo fechado das bordas

Convenções para a leitura das sequências:

- **E** = entrega da empresa.
- **C** = Colaborador.
- **D, Ch, P** = disputa, chamado e pergunta.
- **EC** = EscalaColaborador.
- **CD** = CelulaDia.

A aquisição coletiva de C por PK crescente está disponível em `app/chamados/models.py:3277-3306`. A exigência de E anterior ao primeiro C está em `app/folha/export.py:630-665`.

### 1.1. Chamadores com atomic anterior à porta

| Chamador e fronteira | Sequência na c4 | Classe |
|---|---|---|
| Cron `gerar_celulas` | E de todas as empresas do lote → C coletivo → regeneração de hoje → geração do período. `app/ponto/management/commands/gerar_celulas.py:345`, x_1 destino :367-379 | **CERTA** |
| Resolver dia | C adquirido antes da eventual criação da célula ausente pelo gerador. `app/ponto/services/veredito_celula.py:365-367,514-522` | **CERTA** |
| Cadastro de tipo pelo wizard e pelo LIMBO | Grava TipoEscala → percorre ECs ativas regenerando passado → percorre todos os vínculos para suplemento futuro. A primeira passagem ordena por colaborador, a segunda pode adquirir outros donos em ordem de início da vigência. `app/escala/services/cadastro_tipo.py:142,309-330,342-372`, `app/escala/models.py:1150` | **ENTREGA TARDIA / VARIOS DONOS** |
| Cadastro de tipo pelo Django Admin | Atomic → grava TipoEscala → suplemento futuro, adquirindo C individualmente. `app/escala/services/cadastro_tipo.py:376-383`, `app/escala/admin.py:28` | **VARIOS DONOS** |
| Passivo validado em exportada | C → D → Ch → P → plantio de batidas e carimbos → regeneração exportada. Pode necessitar E nesse último passo. `app/chamados/services/passivo_validado.py:431-449,535-551,619-652`, `app/chamados/services/materializacao.py:2347-2356` | **ENTREGA TARDIA** |
| Execução de vínculo | Atomic do executor → E → C → fechamento das EC anteriores → suplementos → atualização ou criação da EC → signals → fotos → regeneração explícita. `app/colaboradores/services/vinculo.py:198,226-330,352-366`, x_1 destino :241 | **CERTA** |
| Fechamento de vigência | C coletivo dos vínculos alcançados → UPDATE EC → trilha → suplemento futuro. `app/colaboradores/services/vinculo.py:666-692`, x_1 destino :689-696 | **CERTA**, quando a borda exterior já respeita a ordem |
| Reabertura de vigência | C → UPDATE EC → trilha → suplemento futuro. `app/colaboradores/services/vinculo.py:755-779`, x_1 destino :785-789 | **CERTA** |
| Encerramento de vínculo | E → C → SAVE EC → signal de vigência → regeneração passada e futura. `app/colaboradores/services/vinculo.py:863-880`, `app/escala/signals.py:54-83`, x_1 destino :903 | **CERTA** |
| Desligamento efetivo, imediato ou agendado | C coletivo → D → Ch → P → grava desligamento e acesso → fecha ECs → suplemento futuro. `app/colaboradores/services/desligamento.py:154-184,224-232`, `app/colaboradores/services/vinculo.py:883-893` | **CERTA** |
| Reversão do snapshot por recusa da escala | C → ECs por PK → CDs que referenciam ECs removidas → exclusão/restauração → suplemento futuro → resolução do chamado. `app/colaboradores/services/vinculo.py:1053-1071`, x_1 destino :1090-1100, `app/chamados/services/acoes_chamado.py:142-155` | **CERTA**, com ressalva sobre a cauda do atendimento abaixo |
| `escala_auto_executor.aplicar_no_vinculo` | Cria template derivado → C no fechamento da EC antiga → atualização EC → suplemento → cria EC nova → regeneração futura. `app/escala/services/escala_auto_executor.py:101-107`, `app/colaboradores/services/vinculo.py:1145-1154` | **CERTA** |
| `escala_auto_executor.desfazer` | C → ECs e CDs, quando exclui o trecho inteiro, ou C → fechamento EC, quando conserva parte dele → regeneração futura. `app/escala/services/escala_auto_executor.py:143-148`, `app/colaboradores/services/vinculo.py:1163-1184`, x_1 destino :1209-1214 | **CERTA** |
| Troca individual do calendário de folga | C → SAVE EC → trava EC → alcance das CDs futuras → foto e regeneração. `app/colaboradores/services/vinculo.py:486-495`, `app/escala/folgas.py:667-690`, x_1 destino :504-508, :679-681 | **CERTA** |
| Foto mensal de folgas, isolada | E → C → EC → DELETE/INSERT FolgaDia → regeneração passada → suplemento futuro. `app/escala/folgas.py:173-176,194-234,305-314`, x_1 destino :178-183 | **CERTA** |
| Sincronização individual da foto futura | C → EC → CDs futuras → foto FolgaDia → regeneração. `app/escala/folgas.py:667-690`, x_1 destino :679-681 | **CERTA** |
| Aplicação do calendário a todos os vínculos de um tipo | Atomic único → para cada EC, C → SAVE EC → suplemento → fotos mensais → regeneração passada. A aquisição inicial de C vem da troca de calendário, antes da tentativa de preparar E pela foto mensal. `app/escala/views.py:627-659`, x_1 destinos `vinculo.py:504-508`, `folgas.py:178-183` | **ENTREGA TARDIA / VARIOS DONOS** |
| Edição da definição do calendário | Grava calendário e tamanhos → sincroniza individualmente as ECs vinculadas → C → EC → CD. O queryset segue `-data_inicio`. `app/escala/folgas.py:627-650,667-690`, `app/escala/models.py:1150` | **VARIOS DONOS** |
| Plano de Folgas, individual e lote | E em ordem → Cs ordenados → ECs → fotografia da folha → FolgaDia → editar/regenerar CD → conclusão. `app/escala/views_plano_folgas.py:115-124,134-176,181-254`, `app/escala/folgas.py:387-419` | **CERTA** |
| Declaração de folga pela supervisão/chat | C → FolgaDia → regeneração passada e eventual rejulgamento do mês → suplemento → fechamento do fio. `app/ponto/services/declarar_dia.py:188-209`, `app/escala/folgas.py:353-360,298-314` | **ENTREGA TARDIA** |
| Aceite de resposta de folga | C → D/Ch/P do ato de plantio → carimbo da pergunta → declaração de folga → FolgaDia → regeneração. `app/chamados/services/validacao.py:756-800,589-618`, `app/chamados/services/materializacao.py:2347-2356` | **ENTREGA TARDIA** |
| Marca de feriado do posto | Atomic por vínculo → trava Posto → E → C → grava EC → regeneração passada e futura. `app/colaboradores/services/feriado_do_posto.py:363-374`, `app/colaboradores/services/vinculo.py:928-952`, x_1 destino :961 | **CERTA** |
| Alteração do município do posto | Atomic → grava Posto → percorre vínculos por colaborador/PK → regeneração de hoje e suplemento futuro. Uma cobrança posterior pode exigir E depois do C anterior. `app/colaboradores/services/estrutura.py:66-79,98-107`, `app/colaboradores/services/vinculo.py:989-998` | **ENTREGA TARDIA** |
| Cadastro, importação e exclusão de feriado | Grava Feriado → signal → agrupa CDs por geradora → suplemento por geradora → C individual → CD. O agrupamento não ordena os donos por PK. `app/core/views_config.py:40-85,126-148,184-204`, `app/core/signals.py:28-43`, `app/ponto/services/cadastro_futuro.py:82-97`, `app/escala/models.py:1995` | **VARIOS DONOS** |
| Reparentamento de folga manual | Atomic → SAVE FolgaDia → auditoria → regenerar/rejulgar. Quando chamado por signal depois de gravar EC, depende do preparo do escritor dessa EC. `app/escala/folgas.py:562-574`, `app/escala/signals.py:185-207` | **INVERTIDA**, se a EC já foi escrita sem C. Isoladamente, C antecede CD na c4 |
| Ensaio `diff_col900` | Atomic de toda a comparação → empresas na ordem recebida → regenerações na ordem do arquivo → rollback final. `app/ponto/services/diff_frota.py:60-98`, `app/ponto/management/commands/diff_col900.py:59-81` | **ENTREGA TARDIA / VARIOS DONOS** |

Na exclusão de feriado, a view não declara atomic próprio. A extensão efetiva da transação interna do ORM durante `post_delete` [nao verificado]. O ponto de propagação multicolaborador é o mesmo do cadastro e da importação. `app/core/views_config.py:184-204`, `app/core/signals.py:39-43`.

### 1.2. Signals de vigência e âncora

Os dois signals entram **depois da escrita da EC**. Na base, o regenerador só adquiria C se encontrasse cobrança viva. Na c4, adquire C mesmo sem cobrança. `app/escala/signals.py:34-83,86-134`, `app/ponto/portas/celula.py:277-290`, x_1 destino :274-303.

| Escritor da EC | Situação |
|---|---|
| `executar_vinculo`, inclusive cópia do calendário padrão | Antecipado pela c4. **CERTA**. `app/colaboradores/services/vinculo.py:180-198,226-330`, x_1 destino :241 |
| `encerrar_vinculo`, incluindo tela de desvinculação e cura de vínculo de desligado | Antecipado pela c4. **CERTA**. `app/escala/views.py:504`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:57`, x_1 destino `vinculo.py:903` |
| `corrigir_vinculo_retroativo` | SAVE de EC com âncora e vigência antes do preparo. **INVERTIDA se executado sob atomic exterior**. Seu comando identificado grava o cadastro sem atomic exterior explícito. `app/colaboradores/services/vinculo.py:1012-1018`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-243` |

Os signals de vigência e âncora ignoram criação. O signal de reparentamento alcança também a criação de EC. `app/escala/signals.py:54-55,111-112,196-204`.

### 1.3. Chamadores expressamente examinados fora do atomic exterior

| Chamador | Resultado |
|---|---|
| `corrigir_escala_retroativa` | Cadastro e trilha precedem a regeneração explícita. Não há atomic comum que desfaça o conjunto. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:158-162,194-243` |
| `curar_residuo_bug115` | Chama diretamente `gerar_celulas_periodo`, que tem atomic próprio. A c4 adquire C antes de escrever CD. **CERTA**. `app/ponto/management/commands/curar_residuo_bug115.py:100-101,123,133-147`, x_1 destino `celula.py:1472-1481` |
| `aplicar_col900` | Regeneração individual por dia, sem atomic exterior comum à frota. `app/ponto/management/commands/aplicar_col900.py:227-241` |
| `censo_fase_12x36 --curar` | Chama `executar_vinculo` por segmento. O atomic é o do executor, contemplado no censo acima. `app/ponto/management/commands/censo_fase_12x36.py:401-434` |
| `sincronizar_feriado_admin --apply` | Invoca diretamente `marcar_trabalha_em_feriado`. A c4 introduziu um helper que exige transação aberta nesse caminho. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:70-74`, x_1 destino `vinculo.py:961` |

### 1.4. Ressalva sobre a ordem canônica completa

As classificações CERTA da tabela certificam a posição de E e C perante EC/CD na entrada das portas.

Existe uma inversão adicional, preservada pela c4, que as quatro classes solicitadas não representam integralmente. O regenerador pode adquirir a trava de **Chamado depois de escrever CD**:

1. Escreve a célula. `app/ponto/portas/celula.py:364-372`.
2. Marca cobranças órfãs. `app/ponto/portas/celula.py:388`.
3. Chama `renovar_contexto`. `app/ponto/management/commands/gerar_celulas.py:252-265`.
4. Adquire a trava de escrita do chamado. `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-540`.

Também há fechos posteriores à lavra pelo cartório. `app/ponto/services/cartorio.py:1120-1138,2488-2494`. Portanto, a certificação integral da ordem E → C → D → Ch → P → EC → CD ainda exige esse preparo.

## 2. O que piorou com a c4

A diferença central é verificável no diff. A c3 tomava E e C condicionalmente. A c4 toma C sempre e recusa E ausente ou tardia quando há cobrança viva, inclusive quando ela aparece durante a espera por C. `app/ponto/portas/celula.py:277-290`, x_1 destino :274-303, `app/folha/export.py:650-665`.

### 2.1. Bordas preexistentes agravadas

| Borda | Agravamento e efeito para a pessoa |
|---|---|
| **Cadastro de tipo** | Antes, uma EC sem cobrança podia passar sem C. Agora ela registra C mesmo com zero células alteradas, fazendo a cobrança do colaborador seguinte exigir uma E que ainda não foi adquirida. O erro da propagação passada é capturado e a futura prossegue. O wizard pode anunciar sucesso mantendo parte do passado sem regenerar. `app/escala/services/cadastro_tipo.py:325-330,342-372`, `app/escala/views_wizard.py:108-126`, x_1 destino `celula.py:283-301`. O caminho pelo LIMBO também pode concluir o chamado. `app/chamados/services/limbo_folgas.py:84-98`. Repetição automática desse ato [nao verificado]. |
| **Passivo validado** | O plantio já tomava C antes de E. A c3 ainda podia tomar a entrega tardiamente. Na c4, `EntregaNaoTravada` escapa dos tratamentos de `RegenRecusada` e desfaz o par corrente. Pares já confirmados sobrevivem e a cauda de fechamento das disputas fica interrompida. O operador recebe erro do comando antes do relatório final e precisa repetir manualmente. `app/chamados/services/passivo_validado.py:431-466,484-491,547-553`, `app/chamados/management/commands/materializar_passivo_validado.py:108-129`, `app/config/crons.py:950-955`. |
| **Declaração de folga** | A supervisão já adquiria C antes da regeneração. Com cobrança viva, a c4 pode recusar onde a c3 prosseguia. O atomic do dia desfaz a folga e o fechamento do fio. O chat informa o dia recusado na resposta do lote. `app/ponto/services/declarar_dia.py:165-176,188-210`, `app/core/views_ia.py:787-798`. |
| **Aceite de resposta de folga** | A c4 pode recusar depois do carimbo da validação. O código desfaz o carimbo juntamente com a declaração e devolve “Nao declarei folga [...] A pergunta fica como esta”. A casca apresenta aviso ao admin. A pergunta permanece para decisão manual. `app/chamados/services/validacao.py:589-628`, `app/chamados/services/acoes_disputa.py:60-66`. |
| **Município do posto** | A passagem pelos donos já era individual, embora em PK crescente. O primeiro C adquirido pela c4 pode impedir a preparação da E necessária a uma cobrança de outro dono. A exceção sobe pelo serviço e a alteração do município volta com o atomic. A view não tem tradução específica dessa exceção. `app/colaboradores/services/vinculo.py:989-998`, `app/colaboradores/services/estrutura.py:66-79,98-107`, `app/colaboradores/views.py:927-935`. |
| **Signals após EC** | A base invertia EC e C quando havia cobrança. A c4 torna a aquisição de C incondicional, ampliando o caminho invertido aos atos sem cobrança. Os signals capturam falhas do passado e seguem para o suplemento futuro. Uma falha engolida pode deixar cadastro e passado divergentes. `app/escala/signals.py:69-83,123-134`, x_1 destino `celula.py:274-303`. |
| **Ensaio `diff_col900`** | As aquisições individuais condicionais da c3 passam a ser incondicionais. A nova recusa pode interromper o ensaio antes do relatório. A transação do ensaio é desfeita. `app/ponto/services/diff_frota.py:72-98`, `app/ponto/management/commands/diff_col900.py:59-81`. |

### 2.2. Bordas criadas pela aquisição incondicional da c4

**Aplicação de calendário em lote.** É uma regressão especialmente direta. Mesmo o primeiro colaborador pode falhar:

- A troca de calendário já adquire C, pela nova antecipação. `app/colaboradores/services/vinculo.py:486-493`, x_1 destino :504-508.
- A foto mensal encontra C registrado e pula a aquisição de E. x_1 destino `app/escala/folgas.py:178-183`.
- A regeneração passada encontra cobrança viva e exige E anterior a C. x_1 destino `app/ponto/portas/celula.py:283-301`.

A exceção desfaz o lote abrangido pelo atomic de `app/escala/views.py:642-657`. A função deixa de devolver seu JSON de sucesso. A apresentação exata do erro HTTP no navegador [nao verificado].

**Edição de calendário, feriados e futuro do cadastro de tipo.** As passagens exclusivamente futuras da base não tinham a nova aquisição incondicional de C. Agora acumulam donos na ordem da enumeração dos vínculos ou células, podendo contrariar PK crescente. `app/escala/folgas.py:649-650`, `app/ponto/services/cadastro_futuro.py:82-97`, `app/escala/services/cadastro_tipo.py:369-372`, x_1 destino `cadastro_futuro.py:34-40`.

Um possível impasse interrompe a transação correspondente. Ocorrência, resposta HTTP efetiva e frequência [nao verificado]. A importação de feriados possui tratamento explícito que devolveria “Erro ao importar”. `app/core/views_config.py:176-181`.

### 2.3. Regressão adicional fora do atomic anterior

**`sincronizar_feriado_admin --apply` fica diretamente quebrado.**

O helper novo é chamado antes do SAVE de EC, mas o comando não abre atomic nesse trecho. `travar_entrega` exige transação aberta e lança `TransactionManagementError`. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:70-74`, `app/folha/export.py:599-610`, x_1 destino `app/colaboradores/services/vinculo.py:961`.

A primeira mudança necessária pode abortar o comando antes do SAVE. É ato sob ordem, conforme `app/config/crons.py:1519`.

**Correção retroativa e regeneração individual.** Uma cobrança surgida durante a espera por C agora pode provocar recusa mesmo sem C previamente adquirido pelo chamador. Na correção retroativa, o cadastro já pode estar gravado. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-243`, x_1 destino `app/ponto/portas/celula.py:291-301`.

O comando de correção retroativa é manual, segundo `app/config/crons.py:1521`. O cron de geração, por sua vez, possui nova preparação coletiva e execução diária às 05:50. `app/config/crons.py:467`, x_1 destino `app/ponto/management/commands/gerar_celulas.py:367-385`.

## 3. Cura mínima

O preparo deve ocorrer no primeiro atomic que conserva as travas até a escrita final. Travas adquiridas individualmente dentro de savepoints continuam pertencendo à transação exterior. `app/chamados/services/trava_do_colaborador.py:32-41`.

| Borda | Sítio preciso da antecipação |
|---|---|
| Cadastro de tipo, wizard e LIMBO | `app/escala/services/cadastro_tipo.py:309`, antes de `tipo.save()`. Reunir a união dos donos alcançados pelo passado e futuro, adquirir todas as E em PK crescente e chamar `PerguntaDisputa.trava_na_ordem` uma vez para todos os Cs. |
| Cadastro de tipo pelo Admin | `app/escala/services/cadastro_tipo.py:378-383`, antes do SAVE. Preparar coletivamente os Cs do suplemento futuro. |
| Passivo validado | `app/chamados/services/passivo_validado.py:431-437`, antes de `travar_o_ato_do_plantio`. Adquirir E da empresa do par e conservar a aquisição existente de C/D/Ch/P. Conferir a empresa relida antes do plantio. |
| Passivo validado em ensaio | `app/chamados/management/commands/materializar_passivo_validado.py:99-107`. Como o ensaio tem atomic exterior, preparar todas as empresas e donos do recorte antes do primeiro par. |
| Declaração de folga | `app/ponto/services/declarar_dia.py:188-190`. Preparar E antes da chamada que hoje trava C. |
| Aceite da folga | `app/chamados/services/validacao.py:756-759`, antes de `travar_o_ato_do_plantio`. Também antecipar E nas bordas que já chegam com C, como o fio e validação inline. `app/chamados/services/fio.py:870-882`, `app/chamados/views_cobrar.py:214-226`. O lote classe A possui seleção própria de respostas horárias. `app/chamados/services/validacao.py:1308-1344`. |
| Aplicação de calendário em lote | `app/escala/views.py:642-643`, antes da primeira troca. Preparar todas as E e todos os Cs de `ecs` coletivamente. |
| Edição da definição do calendário | `app/escala/folgas.py:627-628`, antes do primeiro SAVE. Usar aquisição coletiva dos donos das ECs ligadas ao calendário. O alcance é futuro. |
| Feriados | `app/ponto/services/cadastro_futuro.py:93-95`, antes da primeira regeneração individual, adquirindo coletivamente os Cs de `por_geradora`. Na importação, antecipar o conjunto completo antes da primeira criação em `app/core/views_config.py:126-144`, pois vários signals compartilham a mesma transação. |
| Município | `app/colaboradores/services/estrutura.py:74-77,102-103`, antes da escrita do posto nos dois escritores do município. Reunir os donos das ECs do posto e pr

[truncado em 20000 de 29067 caracteres]

## 19/12 22:32 · sessao ee90f38ddd3c · - · - · origem=Ronald (tmux)

## Bordas externas verificadas

Referências dos arquivos alterados usam as linhas da base, complementadas pelos pontos de x_1.

| Borda | Ordem na c4 e classificação |
|---|---|
| `salvar_tipo` | Atomic → `TipoEscala.save` → regenerações passadas por colaborador → suplemento futuro em ordem de início decrescente. **ENTREGA TARDIA / VARIOS DONOS**. `app/escala/services/cadastro_tipo.py:142,309,325-330,342-356,369-372`, `app/escala/models.py:1150` |
| Admin de tipo | Atomic → `TipoEscala.save` → suplemento por EC em ordem de início decrescente. **VARIOS DONOS**. `app/escala/admin.py:28`, `app/escala/services/cadastro_tipo.py:376-383`, `app/escala/models.py:1150` |
| Passivo validado | Atomic por par → C → disputa → chamado → pergunta → plantio de batidas e carimbos → regeneração da exportada. **ENTREGA TARDIA** se houver cobrança viva. `app/chamados/services/passivo_validado.py:431-449,541-553,622-641`, `app/chamados/services/materializacao.py:2347-2355,1685-1693,2240-2248`, `app/ponto/portas/regen_exportada.py:271-280` |
| `escala_auto_executor` | Atomic → criação de tipo derivado → C (c4) → fechamento EC → suplemento futuro → criação EC → regeneração futura explícita. **CERTA** quanto à antecipação de C. Desfazer também prepara C antes de EC e célula nos dois ramos. `app/escala/services/escala_auto_executor.py:100-108,143-148`, `app/colaboradores/services/vinculo.py:1146-1154,1168-1189`, x_1 |
| Resolver dia | Atomic → C → atos do veredito → gerador do dia. **CERTA**. `app/ponto/services/veredito_celula.py:365-367,505-522` |
| Cron | Atomic por lote → empresas crescentes → C em lote crescente → regenerações de hoje → gerador. **CERTA** quanto a E/C/EC/célula. `app/ponto/management/commands/gerar_celulas.py:367-379` conforme x_1 |
| `diff_col900` | Atomic externo de ensaio → empresas na ordem recebida → regenerações diárias na ordem do arquivo. **VARIOS DONOS / ENTREGA TARDIA**. `app/ponto/services/diff_frota.py:60,72-90`, `app/ponto/management/commands/diff_col900.py:59-79`, `app/ponto/portas/celula.py:1312` |
| `censo_fase_12x36 --curar` | Cada segmento chama `executar_vinculo`, que abre seu próprio atomic e prepara E/C na c4. **CERTA** quanto ao C inicial. `app/ponto/management/commands/censo_fase_12x36.py:401-434`, `app/colaboradores/services/vinculo.py:198,226`, x_1:241 |

### Regressões, consequências e sítios de cura

- **Cadastro de tipo.** A c4 cria uma recusa mesmo em uma única empresa. Colaborador 10 sem cobrança e regeneração idempotente, seguido de colaborador 20 com cobrança viva, passaria pela preparação de entrega antes de C20 na base. Na c4, C10 já foi registrado e a porta recusa a entrega faltante. A exceção é engolida e registrada no log, interrompe a propagação passada e o suplemento futuro ainda roda. A tela pode afirmar sucesso e mencionar somente dias barrados pela lavra. Preparar o universo de donos de todas as EC do tipo antes de `tipo.save`, em `cadastro_tipo.py:309` e `:379`, travando coletivamente empresas e donos. `app/ponto/portas/celula.py:278-290`, x_1:274-303, `app/escala/services/cadastro_tipo.py:327-330`, `app/escala/views_wizard.py:108-126`. Também atinge o aceite de LIMBO pelo chamado, que posteriormente fecha chamados e comunica sucesso. `app/chamados/views.py:466-469`, `app/chamados/services/limbo_folgas.py:84-98`. Repetição automática [nao verificado].

- **Passivo validado.** A base tomava entrega após C quando havia cobrança. A c4 levanta `EntregaNaoTravada`, que deriva de `RuntimeError`; os tratamentos existentes são de `RegenRecusada`, `RegenRecusadaDoPar` e `AtoDoPlantioMudou`. O par corrente volta inteiro, os anteriores concluídos sob `--apply` permanecem, e a exceção impede o relatório final. Antecipar a entrega dentro de `reparar`, na linha 431, antes da trava do plantio da linha 437. `--ensaiar` tem atomic externo único, exigindo o preparo coletivo antes do primeiro par. `app/folha/export.py:645-665`, `app/chamados/services/passivo_validado.py:431-464,549-553`, `app/chamados/management/commands/materializar_passivo_validado.py:102-114,117-130`. O comando é um ato sob aval, sem agendamento. `app/config/crons.py:950-955`.

- **Ensaio COL900.** A base já podia tomar entrega depois de C e donos fora de ordem quando havia cobranças. A c4 registra todo C mesmo sem cobrança e pode recusar a próxima empresa. Preparar as empresas e o conjunto de donos globalmente antes do primeiro `_mutacao`, no atomic de `diff_frota.py:72`. O ensaio sempre desfaz, inclusive quando falha, e sem retorno de `medir` não imprime a tabela. `app/ponto/services/diff_frota.py:72-98`, `app/ponto/management/commands/diff_col900.py:59-81`, x_1:274-303.

### Chamadas sem atomic exterior antes da porta

- `corrigir_escala_retroativa`: schema context, cadastro/trilha gravados, regenerador depois, suplemento depois. Recusa por cobrança concorrente na c4 pode deixar o cadastro gravado e a regeneração interrompida. A cura mínima é abrir atomic no `_aplicar`, depois das validações e antes de qualquer escrita, com `_travar_antes_da_regeneracao`. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:48-51,158-162,191-245`, `app/config/crons.py:1521`.
- `curar_residuo_bug115`: chama diretamente o gerador, que possui atomic próprio e agora prepara C. O atomic do tratamento ambíguo é separado. `app/ponto/management/commands/curar_residuo_bug115.py:100-101,123-131,133-147`.
- `aplicar_col900`: regeneração diária sem atomic exterior, atos anteriores sobrevivem a uma falha de dia subsequente. `app/ponto/management/commands/aplicar_col900.py:227-247`.
- `censo_fase_12x36 --curar` captura exceção e imprime `RECUSADO`, prosseguindo com os segmentos posteriores. O cron agenda somente `--lavrar`. `app/ponto/management/commands/censo_fase_12x36.py:427-434`, `app/config/crons.py:692-693`.

### Saldo de ordem anterior à c4

Mesmo nas bordas que passaram a preparar C antes de EC/célula, existe aquisição posterior de Chamado quando o regenerador marca uma cobrança órfã. Ele grava a célula, chama `_marcar_cobrancas_orfas`, que chama `renovar_contexto`, que por sua vez adquire C e Chamado. `app/ponto/portas/celula.py:371-388`, `app/ponto/management/commands/gerar_celulas.py:252-265`, `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-540`.

O cartório também contém fechos após a primeira passada gravar a lâmpada. `app/ponto/services/cartorio.py:1120-1138`.

Para cumprir integralmente a ordem canônica fornecida, as bordas que chegam ao passado com cobranças precisam preparar também o universo de disputas, chamados e perguntas afetados pela porta existente `PerguntaDisputa.trava_na_ordem`, antes de EC e células. `app/chamados/models.py:3251-3259,3277-3287,3301-3342`.

Impasse ocorrido em produção, abrangência nominal e efeito financeiro [nao verificado].

## 19/12 22:31 · sessao 0ad094c656b4 · - · - · origem=Ronald (tmux)

## 5. Carregadores AST e módulos dublês

| Arquivo e extração | Dependência e adaptação |
|---|---|
| `app/ponto/tests/test_cadastro_futuro_sem_banco.py:319-451,630-652,956-1029` | O conjunto de módulos dublês precisa fornecer `_TravaDoColaborador`, `colaboradores_travados`, `donos_relidos_sob_a_trava`, `entregas_travadas`, `travar_entrega`, `exigir_entrega_travada` e `Colaborador`. Representar as travas adquiridas na transação e conferir sua ordem. A consulta em memória necessita de `values_list(...).get(pk=...)`, atualmente ausente (`:204-209`). O carregador do comando também precisa de `TAMANHO_LOTE`, extraído da fonte por `constantes()` (`:125-134,972`). |
| `app/ponto/tests/test_cadastro_futuro_c3.py:18-23,75-102,292-304` | Herda os dublês da base. Acrescentar `TAMANHO_LOTE` ao namespace próprio do comando. Conservar rollback e propagação das exceções nas transações simuladas. O selo de aquisição EC antes da célula deve continuar exigindo ambas as travas (`:272-283`). |
| `app/ponto/tests/test_cadastro_futuro_c3_folgas.py:16-38,99-101` | Herda os dublês. Extrai troca de calendário e sincronização futura. O cenário mensal substitui `gerar_foto_folgas` por `_gerar_foto_folgas_no_ato`. Caso passe a extrair o escritor mensal completo, fornecer as novas dependências e conservar todas as asserções do cenário. |
| `app/ponto/tests/test_cadastro_futuro_c4.py:24-29` | Herda os carregadores e comandos de c3. Mesma adaptação de módulos e constante, mantendo os selos de cobertura e idempotência. |
| `app/ponto/tests/test_cadastro_futuro_c5.py:71-113` | Carregador próprio do regenerador, com fonte possivelmente mutada. Fornecer os novos módulos de trava e entrega mediante o `setUp` compartilhado, conservando suas mutações. |
| `app/ponto/tests/test_cadastro_futuro_c5b.py:74-101,250-263` | Faltam `_travar_antes_da_regeneracao` e `TAMANHO_LOTE`, além dos módulos compartilhados. Selecionar o helper da fonte mutada e a constante da fonte viva. |
| `app/ponto/tests/test_cadastro_futuro_c5d.py:61-145` | Herda base e c5, executa também o módulo inteiro de cadastro futuro mutado. Integrar registro de travas ao dublê de atomic que observa a propagação de falha da trilha. |
| `app/ponto/tests/test_cadastro_futuro_c5e.py:37-110,168-203` | Herda base. Os caminhos com `hoje=None` continuam recusados antes das aquisições novas. O controle positivo requer os dublês preparados. Preservar o selo de uma única leitura do relógio. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1010,1027,1033-1067,1227-1229` | Carregador independente. O módulo dublê de trava precisa de `_TravaDoColaborador`, `donos_relidos_sob_a_trava`. O módulo de entrega precisa de `exigir_entrega_travada` com conferência da ordem. |
| `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:268-290` | Extração isolada de `gerar_celulas_periodo`. Faltam `colaboradores_travados`, `donos_relidos_sob_a_trava`. A consulta retornada por `select_related()` deve admitir a nova filtragem e releitura. Preservar a asserção de duas células criadas e um único recálculo após commit. |
| `app/colaboradores/tests/test_feriado_matriz_p1.py:36,83-93` | Executa o módulo completo de célula em memória, com imports reais. Nenhum símbolo adicional precisa ser inserido no namespace. Preservar as asserções de relógio. |

**Correção ao laudo x_2:** o carregador compartilhado já inclui as funções referenciadas transitivamente (`app/ponto/tests/test_cadastro_futuro_sem_banco.py:30-38`, `app/chamados/tests/e4_apoio.py:23-39`). A falta específica de `_travar_antes_da_regeneracao` ocorre no carregador seletivo c5b.

**Controle incompatível com B1:** `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506` exige ausência de trava do Colaborador quando não há cobrança viva. A c4 exige essa trava. Atualizar o selo para exigir C e preservar a ausência de entrega iniciada pelo regenerador sem cobrança. Manter a asserção de ausência de despacho ao cartório e o carimbo (`:1496-1502`). O mutante associado, `app/chamados/tests/e4b_c7_mutantes.py:151-154`, precisa acompanhar essa mudança, forçando aquisição indevida de entrega na entrada sem cobrança.

O executor de mutantes `app/ponto/tests/evidencia_cadastro_c3.py:18-42,83-94,128-154` utiliza as suítes compartilhadas e continua exigindo que o mutante que remove a trava EC do snapshot morra.

Os contratos reais do registro estão em `app/chamados/services/trava_do_colaborador.py:32-123,135-142` e `app/folha/export.py:599-665`. Os dublês devem representar escopo transacional, releitura dos donos solicitados e ordem das aquisições. Execução e morte dos mutantes [nao verificado].

## 19/12 22:30 · sessao 35854f555eb1 · - · - · origem=Ronald (tmux)

### 4. D5 — competência exportada

O retorno zero pelo veto pós-demissão já existe em c3. A c4 antecipa a trava e relê o colaborador, mantendo o veto. A porta de retificação já executava recálculo, retrato e auditoria independentemente de `_n`. A continuidade desses atos com zero células alteradas é preexistente. `app/ponto/portas/celula.py:350-355` (base), `app/ponto/portas/regen_exportada.py:271-335`.

- **Caso demonstrável:** na competência 09/2026 efetivamente exportada, o recálculo e o retrato são barrados pela guarda existente em ambas as versões. `app/ponto/services/fechamento.py:39-54,1107-1114`, `app/ponto/services/dia_pago.py:482-495`.
- Nas demais competências exportadas, o recálculo pode persistir números mesmo sem reescrita de células. O retrato consulta a grade das células e atualiza previstos, realizados, abonados e a linha de ajuste de DSR e banco. O leitor já responde `fora_vinculo` com zero para o desligamento efetivado. `app/ponto/services/fechamento.py:1319-1359,1397`, `app/folha/export.py:329-338`, `app/ponto/services/dia_pago.py:497-578`, `app/escala/services/leitor_celula.py:38-59,515-523`.

**Diferença numérica atribuível exclusivamente à c4 [nao verificado].** A medida necessária é ensaiar c3 e c4 sobre a mesma fotografia inicial, com idênticos plantio, autor, motivo, relógio e recorte. Comparar retorno `_n`, campos e hashes do mensal e números por dia, versão e ajuste de `DiaPago`. Incluir o caso de desligamento concorrente, que distingue a instância antiga da releitura sob trava. `app/ponto/portas/regen_exportada.py:62-91,296-335`, `app/ponto/services/dia_pago.py:497-578`.

### Passivo validado — itens 1 a 3

**ENTREGA TARDIA, preexistente e agravada pela c4.**

O atomic por colaborador/competência adquire C, disputa, chamado e pergunta, planta as batidas e carimba as perguntas. Só depois alcança a regeneração. Na c3, a regeneração podia tomar a entrega depois de C. Na c4, cobrança viva com entrega ausente ou registrada tardiamente provoca `EntregaNaoTravada`. `app/chamados/services/passivo_validado.py:431-449,535-549,619-652`, `app/chamados/services/materializacao.py:2347-2356`, `app/ponto/portas/celula.py:278-290` (base), `app/folha/export.py:645-665`.

A cobrança viva pode pertencer a outro dia abrangido pelo horizonte da EC ativa. A seleção consulta chamados vivos de batida do colaborador. `app/ponto/portas/regen_exportada.py:279-280`, `app/ponto/portas/celula.py:234-241` (base), `app/ponto/services/cartorio.py:133-156`.

O chamador de produção identificado é `materializar_passivo_validado --apply`. A exceção escapa dos tratamentos de recusa, desfaz o par corrente e interrompe o comando antes do relatório de reversão. Os pares anteriores conservam os commits e a cauda de fechamento de disputas fica interrompida. A repetição requer outro ato manual. `app/chamados/management/commands/materializar_passivo_validado.py:68,108-129`, `app/chamados/services/passivo_validado.py:450-466,484-491,547-553`, `app/config/crons.py:950-955`. Ocorrência nominal [nao verificado].

**Cura mínima:** tomar a entrega da empresa do par imediatamente após abrir o atomic de `reparar`, antes de `travar_o_ato_do_plantio`. Conservar essa função, que usa `PerguntaDisputa.trava_na_ordem` com o universo completo das irmãs. Conferir a empresa relida antes do primeiro plantio. `app/chamados/services/passivo_validado.py:431-449`, `app/chamados/services/materializacao.py:2347-2356`.

O modo de ensaio abre um atomic exterior e está restrito à sombra. Para preservar a ordem nesse modo, preparar as entregas de todas as empresas do recorte antes de adquirir o primeiro colaborador. `app/chamados/management/commands/materializar_passivo_validado.py:71-79,99-107`, `app/folha/export.py:630-665`.

## 19/12 22:26 · sessao 5bd9467104d2 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: Code conferir RED e mutantes, ajustar bordas externas e carregadores AST, Ronald decidir nascimento com batida | onde: app/ponto/portas/celula.py:364

## 1. Entrega c4

Alterações nos sete arquivos autorizados. Sintaxe conferida pelo módulo `py_compile`, com a gravação de bytecode desabilitada. `git diff --check` e a aplicabilidade dos seis mutantes conferidos. Execução da suíte, RED e morte dos mutantes [nao verificado]. [nao verificado]

| Decisão | Implementação |
|---|---|
| D1 | Regenerador relê o colaborador sob C antes de carregar existentes. Gerador relê donos e vínculos em lote. `app/ponto/portas/celula.py:274-303,1471-1481` |
| D2 | Lotes de até 100 colaboradores, empresas em PK crescente, uma aquisição coletiva de C por lote, regeneração de hoje seguida da geração. `app/ponto/management/commands/gerar_celulas.py:303,356-385` |
| D3 | Antecipação de C nas portas indicadas e nos escritores de vínculo atingidos dentro dos arquivos autorizados. `app/ponto/services/cadastro_futuro.py:30-40`, `app/escala/folgas.py:679-681`, `app/colaboradores/services/vinculo.py:1090-1100,1209-1214` |
| D4 | Existente vetada incrementa `puladas`. Ausente continua sem nascimento. `app/ponto/portas/celula.py:1503-1506` |
| D5 | Ato explícito permanece conforme análise abaixo. `app/ponto/portas/regen_exportada.py:271-335` |
| D6 | Alteração exclusiva da fixture para `data_demissao=None`. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:68` |

### Cobrança surgida durante a espera

Após adquirir C, o regenerador invalida o cache de cobranças e consulta novamente. Se houver cobrança viva, exige entrega previamente travada, inclusive conferindo a ordem. Na falta dela, `EntregaNaoTravada` interrompe o atomic antes da escrita de células. O chamador precisa repetir o ato preparando a entrega na borda. `app/ponto/portas/celula.py:291-303`, `app/folha/export.py:650-665`

### Convergência dos lotes

O teste de falha executa a escrita real do segundo lote e lança uma exceção antes do commit daquele lote. Confere a persistência do primeiro, a ausência dos nascimentos do segundo e terceiro e a igualdade do resultado após repetir o comando. O gerador conserva as células existentes e o regenerador compara seus campos antes de reescrever. `app/ponto/tests/test_o50_celula_apos_desligamento.py:382`, `app/ponto/portas/celula.py:370-393,1507-1534`

Resultado executável e duração efetiva das travas [nao verificado].

## 2. Censo de travas

| Chamador | Ordem encontrada |
|---|---|
| Cron | Entrega → C do lote → regenerador e gerador. `app/ponto/management/commands/gerar_celulas.py:369-379` |
| Resolver dia | C adquirido antes do gerador. `app/ponto/services/veredito_celula.py:367,517` |
| Curar resíduo BUG 115 | Chamada direta ao gerador, que adquire C. `app/ponto/management/commands/curar_residuo_bug115.py:100,138` |
| Suplemento futuro | C antes de travar células, pela seleção compartilhada. `app/ponto/services/cadastro_futuro.py:34-40,62-73` |
| Foto futura e foto mensal | C antes de EC. A foto mensal também prepara entrega quando entra sem C. `app/escala/folgas.py:178-183,679-681` |
| Plano de folgas | Entrega → C → EC. `app/escala/views_plano_folgas.py:115-124` |
| Chave de feriado | Entrega preparada quando entra sem C, seguida de C antes do `save` de EC. `app/colaboradores/services/vinculo.py:64-75,961-977` |
| Signals de vigência e âncora | Podem chegar após escrita de EC dentro de atomic externo. Encerramento de vínculo foi antecipado no arquivo autorizado. Outros escritores externos ainda exigem censo da borda. `app/escala/signals.py:35-81,87-125`, `app/colaboradores/services/vinculo.py:903` |
| Cadastro de tipo | Atomic externo e regeneração por colaborador. Existe risco de precisar de entrega de outra empresa depois de C anterior. `app/escala/services/cadastro_tipo.py:142,334-375` |
| Escala automática | Fechamento da EC agora adquire C antes do `UPDATE`; regeneração subsequente acontece sob o mesmo atomic. `app/escala/services/escala_auto_executor.py:101-107`, `app/colaboradores/services/vinculo.py:689-696,1184` |
| Exportada pelo passivo validado | C, disputa, chamado e pergunta já adquiridos; entrega precisa estar preparada na borda se houver cobrança viva. `app/chamados/services/passivo_validado.py:431-449,549`, `app/chamados/services/materializacao.py:2347-2356` |
| Correção retroativa | O comando salva o cadastro e depois chama o regenerador, sem atomic externo explícito nesse trecho. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-231` |

Também antecipei C no escritor da troca de calendário, no fechamento e reabertura da vigência e na execução do vínculo, pois alcançam o suplemento ou a regeneração após escrever EC. `app/colaboradores/services/vinculo.py:241,504-508,689-696,785-789`

As bordas externas de cadastro de tipo e passivo validado continuam sendo achados para tratamento. A possibilidade de impasse ou recusa nominal em produção [nao verificado].

## 3. D5 e lacuna de lei

Com `_n == 0`, a regeneração em exportada prossegue chamando `recalcular_fechamento_mes`, `retratar_exportada` e `registrar_log`. Portanto, pode gravar fechamento, retrato e auditoria mesmo quando o veto preservou todas as células. O retrato atualiza os três campos de grade de `DiaPago` e pode criar linhas ausentes. As guardas próprias e o resultado do recálculo determinam a escrita efetiva. `app/ponto/portas/regen_exportada.py:279-335`, `app/ponto/services/dia_pago.py:482-578`, `app/core/auditoria.py:8-24`

Efeito monetário de um caso nominal [nao verificado].

A futura exceção de nascimento com batida apurável entraria junto ao veto, nas linhas:

- Regenerador — `app/ponto/portas/celula.py:364`.
- Gerador — `app/ponto/portas/celula.py:1503`.

O corte de lei permanece pendente de Ronald. `app/docs/PROMPTS.md:3551,3959`

## 4. RED-CERTO

| Teste | Mordida esperada | [nao verificado]
|---|---|
| T1 regenerador | Instância anterior ao desligamento permitiria nascer células indevidas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:198` |
| T1 gerador | Fotografia obtida antes da trava permitiria nascer células indevidas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:206` |
| T1 cobrança concorrente | Cache anterior à trava permitiria prosseguir sem entrega preparada. `app/ponto/tests/test_o50_celula_apos_desligamento.py:222` |
| T2 | SQL efetivo identifica aquisição de C posterior à primeira trava ou escrita de EC/CelulaDia, ou sua ausência. `app/ponto/tests/test_o50_celula_apos_desligamento.py:234-330` |
| T3 | Lote único indevido ou rollback da frota inteira viola as asserções. `app/ponto/tests/test_o50_celula_apos_desligamento.py:351,382` |
| T4 | Retorno `(0, 0, 0)` em vez de `(0, 0, 1)`. `app/ponto/tests/test_o50_celula_apos_desligamento.py:412` |
| T5 | Releitura coletiva ausente ou custo SQL crescente entre janelas integralmente vetadas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:418` |
| D6 | Geração além da data final do vínculo. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:68-72` |

T5 mede janelas vetadas, isolando o custo da releitura. O cálculo e a escrita de dias admitidos continuam tendo custo por dia. `app/ponto/portas/celula.py:1507-1525`

Todos os resultados RED permanecem [nao verificado].

## 5. Carregadores AST — achado

Os carregadores existentes precisam ser adaptados para representar as novas travas:

- `test_cadastro_futuro_sem_banco.py` fornece um `transaction` fictício sem `get_connection` e um dublê de `PerguntaDisputa`. A nova leitura do registro de travas exige alimentação adicional. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:340-344,393-415`
- Os carregadores do comando extraem somente `Command` e `_regenerar_hoje_existentes`. A constante `TAMANHO_LOTE` fica fora do namespace extraído. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:972`, `app/ponto/tests/test_cadastro_futuro_c3.py:292-304`, `app/ponto/tests/test_cadastro_futuro_c5b.py:250-263`
- Os carregadores derivados c4/c5/c5b/c5e compartilham a infraestrutura da base. Há também a nova dependência de `_travar_antes_da_regeneracao` para extrações isoladas de funções de vínculo. `app/ponto/tests/test_cadastro_futuro_c5.py:71-113`, `app/ponto/tests/test_cadastro_futuro_c5b.py:89-109`, `app/colaboradores/services/vinculo.py:64,241`

Impacto identificado por leitura estática. Execução desses selos [nao verificado].

## 6. Mutantes

Os seis blocos foram conferidos com `git apply --check --recount --unidiff-zero` sobre o resultado da cura, individualmente.

**M1 — Suprime as releituras do regenerador.** Mordem T1 regenerador e T1 cobrança concorrente. `app/ponto/tests/test_o50_celula_apos_desligamento.py:198,222`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -291,3 +290,0 @@
-        ec.colaborador = donos_relidos_sob_a_trava(
-            [ec.colaborador_id], 'regenerar_celulas_vinculo')[ec.colaborador_id]
-        cobrancas_por_dia.cache_clear()
```

**M2 — Utiliza os donos fotografados antes da trava do gerador.** Mordem T1 gerador e T5. `app/ponto/tests/test_o50_celula_apos_desligamento.py:206,418`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1476 +1476 @@
-    donos = donos_relidos_sob_a_trava(_ids, 'gerar_celulas_periodo')
+    donos = {e.colaborador_id: e.colaborador for e in ecs}
```

**M3 — Retira a aquisição antecipada na foto futura.** A aquisição pelo suplemento fica posterior à trava de EC. Morde T2 foto. `app/ponto/tests/test_o50_celula_apos_desligamento.py:273`

```diff
diff --git a/app/escala/folgas.py b/app/escala/folgas.py
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -679,2 +678,0 @@
-        if ec.colaborador_id not in colaboradores_travados():
-            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
```

Os mutantes análogos de ordem retiram as aquisições antecedentes em `alcance_celulas_geradas`, `reverter_para_snapshot`, `desfazer_ajuste_do_sistema` e `fechar_vigencia`. Cada teste T2 correspondente exige o SQL de C anterior à escrita ou trava protegida. `app/ponto/tests/test_o50_celula_apos_desligamento.py:261,304,314,323`

**M4 — Restaura um lote com a frota inteira.** Mordem ambos os testes T3. `app/ponto/tests/test_o50_celula_apos_desligamento.py:351,382`

```diff
diff --git a/app/ponto/management/commands/gerar_celulas.py b/app/ponto/management/commands/gerar_celulas.py
--- a/app/ponto/management/commands/gerar_celulas.py
+++ b/app/ponto/management/commands/gerar_celulas.py
@@ -367,2 +367,2 @@
-        for inicio in range(0, len(ids), TAMANHO_LOTE):
-            lote = ids[inicio:inicio + TAMANHO_LOTE]
+        for inicio in range(0, len(ids), max(1, len(ids))):
+            lote = ids[inicio:]
```

**M5 — Apaga a contagem da existente vetada.** Morde T4. `app/ponto/tests/test_o50_celula_apos_desligamento.py:412`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1504,2 +1503,0 @@
-                if d in existentes:
-                    puladas += 1
```

**M6 — Apaga a guarda de vigência do gerador.** Morde o selo restaurado pela fixture D6. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1498,2 +1497,0 @@
-            if not vinculo_cobre_a_data(ec, d):
-                continue
```

## 7. Diff da cura

```diff
diff --git a/app/colaboradores/services/vinculo.py b/app/colaboradores/services/vinculo.py
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -63,0 +64,14 @@
+def _travar_antes_da_regeneracao(colaborador_id):
+    """Prepara a entrega antes de C para atos de vínculo que podem alcançar o passado."""
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
+    from colaboradores.models import Colaborador
+    from folha.export import entregas_travadas, travar_entrega
+
+    empresa_id = Colaborador.objects.values_list('empresa_id', flat=True).get(pk=colaborador_id)
+    if not colaboradores_travados() and empresa_id not in entregas_travadas():
+        travar_entrega(empresa_id)
+    if colaborador_id not in colaboradores_travados():
+        PerguntaDisputa.trava_na_ordem(colaborador_id)
+
+
@@ -226,0 +241 @@
+        _travar_antes_da_regeneracao(colaborador.pk)
@@ -488,0 +504,5 @@
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import colaboradores_travados
+
+        if ec.colaborador_id not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
@@ -669 +689,8 @@
-        fechados = qs.filter(data_inicio__lte=data_fim).update(ativa=False, data_fim=data_fim)
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import colaboradores_travados
+
+        alvo_fechado = qs.filter(pk__in=_antes, data_inicio__lte=data_fim)
+        faltam = sorted(set(alvo_fechado.values_list('colaborador_id', flat=True)) - colaboradores_travados())
+        if faltam:
+            PerguntaDisputa.trava_na_ordem(faltam)
+        fechados = alvo_fechado.update(ativa=False, data_fim=data_fim)
@@ -757,0 +785,5 @@
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import colaboradores_travados
+
+        if ec.colaborador_id not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
@@ -870,0 +903 @@
+        _travar_antes_da_regeneracao(ec.colaborador_id)
@@ -927,0 +961 @@
+    _travar_antes_da_regeneracao(ec.colaborador_id)
@@ -1036,0 +1071,2 @@
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
@@ -1054 +1090,3 @@
-        # Ordem única E (vínculos em pk) -> C (células), como fechar_vigencia.
+        if colaborador.pk not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(colaborador.pk)
+        # Colaborador -> vínculos em pk -> células.
@@ -1062 +1100 @@
-            escala_geradora_id__in=list(remover.values_list('pk', flat=True))))
+            escala_geradora_id__in=list(remover.values_list('pk', flat=True))).order_by('colaborador_id', 'data'))
@@ -1164,0 +1203,2 @@
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import colaboradores_travados
@@ -1168,0 +1209,3 @@
+            faltam = sorted({antigo.colaborador_id, novo.colaborador_id} - colaboradores_travados())
+            if faltam:
+                PerguntaDisputa.trava_na_ordem(faltam)
@@ -1170 +1213,2 @@
-            referencias = list(CelulaDia.objects.select_for_update().filter(escala_geradora_id=novo.pk))
+            referencias = list(CelulaDia.objects.select_for_update().filter(
+                escala_geradora_id=novo.pk).order_by('colaborador_id', 'data'))
diff --git a/app/escala/folgas.py b/app/escala/folgas.py
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -167,0 +168,4 @@
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
+    from colaboradores.models import Colaborador
+    from folha.export import entregas_travadas, travar_entrega
@@ -173,0 +178,5 @@
+        empresa_id = Colaborador.objects.values_list('empresa_id', flat=True).get(pk=ec.colaborador_id)
+        if not colaboradores_travados() and empresa_id not in entregas_travadas():
+            travar_entrega(empresa_id)
+        if ec.colaborador_id not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
@@ -660,0 +670,2 @@
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
@@ -667,0 +679,2 @@
+        if ec.colaborador_id not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
diff --git a/app/ponto/management/commands/gerar_celulas.py b/app/ponto/management/commands/gerar_celulas.py
--- a/app/ponto/management/commands/gerar_celulas.py
+++ b/app/ponto/management/commands/gerar_celulas.py
@@ -303 +303,4 @@
-def _regenerar_hoje_existentes(ini, fim, *, hoje, colaborador_id=None):
+TAMANHO_LOTE = 100
+
+
+def _regenerar_hoje_existentes(ini, fim, *, hoje, colaborador_id=None, colaboradores_ids=None):
@@ -318,0 +322,2 @@
+    if colaboradores_ids is not None:
+        cels = cels.filter(colaborador_id__in=colaboradores_ids)
@@ -337,0 +343,6 @@
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import donos_relidos_sob_a_trava
+        from colaboradores.models import Colaborador
+        from escala.alimentacao import q_sem_vigencia_declarada
+        from escala.models import CelulaDia, EscalaColaborador
+        from folha.export import exigir_entrega_travada, travar_entrega
@@ -344,0 +356,28 @@
+        medida = medir(ini, fim, hoje=hoje, colaborador_id=opts['colab'])
+        if opts['colab'] is not None:
+            ids = list(Colaborador.objects.filter(pk=opts['colab']).values_list('pk', flat=True))
+        else:
+            ids = set(EscalaColaborador.objects.exclude(q_sem_vigencia_declarada())
+                      .values_list('colaborador_id', flat=True))
+            if ini <= hoje <= fim:
+                ids.update(CelulaDia.objects.filter(data=hoje, origem='gerada')
+                           .values_list('colaborador_id', flat=True))
+            ids = sorted(ids)
+        c = a = p = 0
+        for inicio in range(0, len(ids), TAMANHO_LOTE):
+            lote = ids[inicio:inicio + TAMANHO_LOTE]
+            with transaction.atomic():
+                empresas = sorted(set(Colaborador.objects.filter(pk__in=lote)
+                                      .values_list('empresa_id', flat=True)))
+                for empresa_id in empresas:
+                    travar_entrega(empresa_id)
+                PerguntaDisputa.trava_na_ordem(lote)
+                donos = donos_relidos_sob_a_trava(lote, 'gerar_celulas')
+                exigir_entrega_travada({d.empresa_id for d in donos.values()}, 'gerar_celulas')
+                atualizadas_hoje = _regenerar_hoje_existentes(
+                    ini, fim, hoje=hoje, colaboradores_ids=lote)
+                criadas, atualizadas, puladas = gerar_celulas_periodo(
+                    ini, fim, hoje=hoje, colaboradores_ids=lote)
+                c += criadas
+                a += atualizadas + atualizadas_hoje
+                p += puladas - atualizadas_hoje  # hoje já atualizado não é uma célula pulada
@@ -346,7 +384,0 @@
-            medida = medir(ini, fim, hoje=hoje, colaborador_id=opts['colab'])
-            atualizadas_hoje = _regenerar_hoje_existentes(
-                ini, fim, hoje=hoje, colaborador_id=opts['colab'])
-            c, a, p = gerar_celulas_periodo(ini, fim, hoje=hoje,
-                                            colaborador_id=opts['colab'])
-            a += atualizadas_hoje
-            p -= atualizadas_hoje  # hoje já atualizado não é uma célula pulada
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -258,4 +257,0 @@
-    if apesar_da_lavra:
-        _exp = []
-    else:
-        _exp = _competencias_exportadas(_empresa_do_colab(ec.colaborador_id), colaborador_id=ec.colaborador_id)
@@ -278,11 +274,16 @@
-        tem_cobranca = (desde <= ate_hoje or bool(dias_para_rejulgar)) and any(
-            desde.isoformat() <= dia <= ate_hoje.isoformat() or dia in dias_para_rejulgar
-            for

[truncado em 20000 de 37479 caracteres]

## 19/12 22:19 · sessao 9040ff334338 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: achado 5 | proximo: Code certificar suite, RED e mutantes | onde: app/ponto/services/veredito_celula.py:349

## Cura entregue

| Decisão | Alteração | Testemunha |
|---|---|---|
| D1 | C20 e K6 consultam também as datas civis das batidas. | `app/ponto/services/veredito_celula.py:373` |
| D2 | Empresa travada antes do Colaborador, com recusa se a empresa relida mudou. | `app/ponto/services/veredito_celula.py:421` |
| D3 | Igualdade integral dos mapas de PKs e dias antes e depois dos flips. | `app/ponto/services/veredito_celula.py:398` |
| D4 | Promessa baseada na grade já carregada e na célula soberana. | `app/colaboradores/services/calendario.py:795` |
| D5 | Vínculo vigente exigido pelo carregador do juiz existente antes dos flips. | `app/ponto/services/veredito_celula.py:384` |

**D2 — censo.** A chamada de produção que recebe `trabalhou` está na view, que busca o colaborador antes de chamar o serviço por dia. `declarar_dia` chama exclusivamente `faltou`. `app/ponto/views.py:3514`, `:3519`, `:3565`, `app/ponto/services/declarar_dia.py:215`.

**D3 — desenho do contraexemplo.** O teste usa D 19h S, D 20h S de intervalo manual e D+1 01h S. Exige que o pareador real demonstre a absorção da terceira PK e que a recusa desfaça o ato. `app/ponto/tests/test_folga_trabalhada_resolve.py:370`. Comportamento em execução [nao verificado].

**D4 — resposta da grade.** O feriado sem trabalho recebe `tipo_dia='folga'`. O construtor pula a jornada quando `eh_dia_trabalho` devolve `False` e monta a linha como folga. `app/escala/utils.py:1753`, `:1944`.

**LEI-AKITA.** Reutilizados C20, K6, F6, `vinculo_do_dia`, `dia_das_batidas` e `flip_tipo`. Juízes novos = 0. `app/ponto/services/veredito_celula.py:351`, `:373`, `:384`, `:389`, `:397`.

**Ajuste adicional.** Acrescentei o dublê de `travar_entrega` à matriz existente que executa a porta em memória. `app/ponto/tests/test_resolver_passa_na_frente.py:191`.

## Prova

- Sintaxe dos quatro arquivos conferida pelo `py_compile`, com a gravação de bytecode suprimida.
- `git diff --check` aprovado.
- M1–M5 conferidos individualmente com `git apply --check --recount --unidiff-zero`.
- Suíte, resultado do RED e morte efetiva dos mutantes [nao verificado]. [nao verificado]

## RED e mutantes

### M1 — competência civil

Reduz os dias envolvidos ao dia do turno. Devem cair os testes de competência civil entregue e trancada. `app/ponto/tests/test_folga_trabalhada_resolve.py:262`, `:272`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -373 +373 @@
-    dias_envolvidos = sorted({data} | {timezone.localtime(b.timestamp).date() for b in batidas})
+    dias_envolvidos = [data]
```

### M2 — trava da entrega e releitura da empresa

Retira a aquisição da trava e a recusa pela mudança da empresa. Devem cair os dois testes de D2. `app/ponto/tests/test_folga_trabalhada_resolve.py:281`, `:299`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -421,4 +420,0 @@
-        empresa_id = colaborador.empresa_id
-        if veredito == 'trabalhou' and empresa_id is not None:
-            from folha.export import travar_entrega
-            travar_entrega(empresa_id)
@@ -430,3 +425,0 @@
-        if veredito == 'trabalhou' and colaborador.empresa_id != empresa_id:
-            return {'ok': False, 'veredito': veredito, 'acoes': [],
-                    'erros': ['A empresa do colaborador mudou. Tente novamente.']}
```

### M3 — conjunto de batidas

Restaura a conferência restrita às PKs originais. Deve cair `test_flip_que_absorve_batida_do_vizinho_desfaz_tudo`. `app/ponto/tests/test_folga_trabalhada_resolve.py:370`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -398 +398 @@
-    if dias_depois != dias:
+    if any(dias_depois.get(b.pk) != data for b in batidas):
```

### M4 — promessa do feriado

Restaura a promessa baseada em status e faixa de precedência. Deve cair `test_feriado_promete_folga_so_quando_a_grade_do_clique_diz_folga`. `app/ponto/tests/test_folga_trabalhada_resolve.py:482`.

```diff
diff --git a/app/colaboradores/services/calendario.py b/app/colaboradores/services/calendario.py
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -795,4 +795,2 @@
-        # A promessa segue o tipo da grade e a célula soberana, inclusive feriado editado.
-        celula = _cels_mes.get((colaborador.pk, data))
-        folga_com_batidas = bool(batidas_dia and tipos_dia_grade.get(data) == 'folga'
-                                 and getattr(celula, 'trabalha', None) is not True)
+        folga_com_batidas = bool(batidas_dia and
+                                 (status == 'folga_trabalhada' or _fd.get('faixa') in ('folga', 'feriado')))
```

### M5 — vínculo encerrado

Retira a consulta ao juiz de vínculo e sua recusa. Deve cair `test_folga_de_celula_antiga_sem_vinculo_recusa_antes_do_flip`. `app/ponto/tests/test_folga_trabalhada_resolve.py:393`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -352 +351,0 @@
-    from escala.alimentacao import vinculos_do_dia_carregado
@@ -384,2 +382,0 @@
-    if vinculos_do_dia_carregado([colaborador.pk], data)[colaborador.pk] is None:
-        return False, ['Dia sem vinculo de escala. Corrija o cadastro antes de resolver.']
```

## Diff entregue

```diff
diff --git a/app/colaboradores/services/calendario.py b/app/colaboradores/services/calendario.py
index f51314d10..f0f67ef15 100644
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -443,12 +443,17 @@ def contexto_calendario(colaborador, GET, *, datas_em_aberto=None, agora=None, c
         for data, turnos in turnos_por_dia.items() if data_ini <= data <= data_fim
     }
     atas = {data: celula.ata for (_, data), celula in _cels_mes.items()}
+    tipos_dia_grade = {}
+
     def obter_grade_viva():
         from escala.utils import grade_espelho_janela
 
         batidas = sorted({batida.pk: batida for turno in turnos_calendario
                          for batida in turno.batidas}.values(), key=lambda batida: batida.timestamp)
-        return grade_espelho_janela(colaborador, batidas, data_ini, data_fim, agora=agora, carga=_carga)
+        grade = grade_espelho_janela(colaborador, batidas, data_ini, data_fim, agora=agora, carga=_carga)
+        tipos_dia_grade.update((data_fim - datetime.timedelta(days=i), dia.get('tipo_dia'))
+                               for i, dia in enumerate(grade.get('dias') or []))
+        return grade
 
     sobras_por_data = sobras_das_linhas(atas, batidas_por_data, data_fim, obter_grade_viva)
 
@@ -484,6 +489,8 @@ def contexto_calendario(colaborador, GET, *, datas_em_aberto=None, agora=None, c
             _data = _d.get('data')
             if _data is None:
                 continue
+            # A grade viva, quando lida para as sobras, já respondeu nesta passada.
+            tipos_dia_grade.setdefault(_data, _d.get('tipo_dia'))
             if _d.get('celula_id') is not None:
                 ata_min_map[_data] = int(_d.get('minutos_realizados') or 0)
             # O QUE FALTA, PARA A PALAVRA DIZER (O130). O calendario e o 5o leitor da palavra do dia
@@ -785,8 +792,10 @@ def contexto_calendario(colaborador, GET, *, datas_em_aberto=None, agora=None, c
         # O STATUS E O ROTULO DO DIA SAO DO D4 (E4-CALENDARIO-L1): esta rota nao tem regra de dia.
         _st = _status_d4[(colaborador.pk, data)]
         status = _st['status']
-        folga_com_batidas = bool(batidas_dia and
-                                 (status == 'folga_trabalhada' or _fd.get('faixa') in ('folga', 'feriado')))
+        # A promessa segue o tipo da grade e a célula soberana, inclusive feriado editado.
+        celula = _cels_mes.get((colaborador.pk, data))
+        folga_com_batidas = bool(batidas_dia and tipos_dia_grade.get(data) == 'folga'
+                                 and getattr(celula, 'trabalha', None) is not True)
         batidas_pares_fora_da_ordem = bool(
             folga_com_batidas and len(batidas_dia) % 2 == 0
             and tipos_fora_da_ordem(sorted(batidas_dia, key=lambda b: (b.timestamp, b.pk))))
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
index 664fe4d76..443547b8d 100644
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -349,13 +349,15 @@ def resolver_horario(colaborador, data, acao, alvo, request):
 def _resolver_folga_trabalhada(colaborador, data, autor, request):
     """Sob a trava do colaborador e o atomic do veredito: (ok, ações ou erros)."""
     from chamados.juizes import dia_da_pergunta_trancado
+    from escala.alimentacao import vinculos_do_dia_carregado
     from folha.export import competencia_entregue
     from ponto.janelas import competencia_fechada, janela_atual
     from ponto.nucleo import recompute_turnos
     from ponto.services.flip_batida import flip_tipo, tipos_fora_da_ordem
     from ponto.turnos import batidas_apuraveis, dia_das_batidas
 
-    dias = dia_das_batidas(colaborador, data, data)
+    um_dia = datetime.timedelta(days=1)
+    dias = dia_das_batidas(colaborador, data - um_dia, data + um_dia)
     ids = [pk for pk, dia in dias.items() if dia == data]
     batidas = list(batidas_apuraveis(colaborador).filter(pk__in=ids).order_by('timestamp', 'pk'))
     if not batidas:
@@ -368,16 +370,19 @@ def _resolver_folga_trabalhada(colaborador, data, autor, request):
             return False, ['Batida das %s intocável. Corrija o dia antes de resolver.' %
                            timezone.localtime(b.timestamp).strftime('%d/%m %H:%M')]
 
-    if dia_da_pergunta_trancado(colaborador=colaborador, dia=data):
+    dias_envolvidos = sorted({data} | {timezone.localtime(b.timestamp).date() for b in batidas})
+    if any(dia_da_pergunta_trancado(colaborador=colaborador, dia=dia) for dia in dias_envolvidos):
         return False, ['Competência trancada.']
     if colaborador.empresa_id is not None:
-        _, fim = janela_atual(data, colaborador.empresa)
-        if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
+        competencias = {janela_atual(dia, colaborador.empresa)[1] for dia in dias_envolvidos}
+        if any(competencia_entregue(colaborador.empresa_id, fim.month, fim.year) for fim in sorted(competencias)):
             return False, ['Competência do dia do turno entregue.']
     for b in batidas:
         msg = competencia_fechada(colaborador, b.timestamp, data_turno=data)
         if msg:
             return False, [msg]
+    if vinculos_do_dia_carregado([colaborador.pk], data)[colaborador.pk] is None:
+        return False, ['Dia sem vinculo de escala. Corrija o cadastro antes de resolver.']
 
     acoes = []
     for b in inversoes:
@@ -387,11 +392,10 @@ def _resolver_folga_trabalhada(colaborador, data, autor, request):
         if not ok:
             return False, [msg]
         acoes.append(msg)
-    um_dia = datetime.timedelta(days=1)
     recompute_turnos(colaborador, data - um_dia, data + um_dia)
     # Consulta avulsa, com histórico relido do banco após todos os flips.
-    dias_depois = dia_das_batidas(colaborador, data, data)
-    if any(dias_depois.get(b.pk) != data for b in batidas):
+    dias_depois = dia_das_batidas(colaborador, data - um_dia, data + um_dia)
+    if dias_depois != dias:
         return False, ['O ajuste desloca uma batida para outro dia do turno. Corrija a batida antes de resolver.']
     return True, acoes
 
@@ -414,11 +418,18 @@ def veredito_celula(*, colaborador, data, veredito, autor, tipo_ausencia=None, r
     acoes, erros = [], []
     with transaction.atomic():
         from chamados.models import PerguntaDisputa as _PD_ordem
-        _PD_ordem.trava_do_colaborador(colaborador.pk)  # FIO-E0-V4-E1 v5: ordem global, o colaborador primeiro
+        empresa_id = colaborador.empresa_id
+        if veredito == 'trabalhou' and empresa_id is not None:
+            from folha.export import travar_entrega
+            travar_entrega(empresa_id)
+        _PD_ordem.trava_do_colaborador(colaborador.pk)
         # Uma resposta pode ter sido gravada enquanto o Resolver esperava a trava.
         _agora_do_ato = timezone.now()
         abertas_antes, trilha = set(), ''
         empresa_relida_na_instancia(colaborador, 'veredito_celula')
+        if veredito == 'trabalhou' and colaborador.empresa_id != empresa_id:
+            return {'ok': False, 'veredito': veredito, 'acoes': [],
+                    'erros': ['A empresa do colaborador mudou. Tente novamente.']}
         if motivo is not None:
             if dia_da_pergunta_trancado(colaborador=colaborador, dia=data):
                 return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['competência trancada']}
diff --git a/app/ponto/tests/test_folga_trabalhada_resolve.py b/app/ponto/tests/test_folga_trabalhada_resolve.py
index 1c7f4dbc0..d8845321a 100644
--- a/app/ponto/tests/test_folga_trabalhada_resolve.py
+++ b/app/ponto/tests/test_folga_trabalhada_resolve.py
@@ -4,6 +4,7 @@ import json
 from unittest import mock
 
 from django.contrib.auth.models import User
+from django.db import connection
 from django.template.loader import render_to_string
 from django.test import SimpleTestCase, TestCase
 from django.urls import reverse
@@ -13,7 +14,7 @@ from freezegun import freeze_time
 from chamados.models import ChamadoColaborador, DisputaSupervisao, PerguntaDisputa
 from colaboradores.models import Colaborador, Empresa, Posto, Praca
 from colaboradores.services.calendario import contexto_calendario, resolver_dia_oferecido_nas_datas
-from core.models import LogAuditoria
+from core.models import Feriado, LogAuditoria
 from escala.models import CelulaDia, EscalaColaborador, TipoEscala
 from folha.models import ExportacaoDominio
 from ponto.models import Batida, FechamentoMensal, PeriodoFechado, TurnoMaterializado
@@ -249,6 +250,70 @@ class FolgaTrabalhadaResolveTest(TestCase):
         self.assertEqual(dia_das_batidas(self.colab, FOLGA, FOLGA), mapa)
         self._assert_lavrado()
 
+    def _turno_na_virada_da_competencia(self):
+        Empresa.objects.filter(pk=self.emp.pk).update(dia_inicio_competencia=18)
+        self._celula()
+        batidas = self._batidas(((18, 'S'), (19, 'E'), (23, 'E'), (28, 'S')))
+        self.assertEqual(dia_das_batidas(self.colab, FOLGA, FOLGA), {b.pk: FOLGA for b in batidas})
+        self.assertEqual(timezone.localtime(batidas[-1].timestamp).date(), FOLGA + dt.timedelta(days=1))
+        for mes in (10, 11):
+            FechamentoMensal.objects.create(colaborador=self.colab, mes=mes, ano=2026, status='aberto')
+
+    def test_competencia_civil_da_saida_entregue_recusa_com_fechamento_aberto(self):
+        self._turno_na_virada_da_competencia()
+        ExportacaoDominio.objects.create(empresa=self.emp, mes=11, ano=2026, gerado_por=self.admin,
+                                        nome_arquivo='ft.txt', hash_sha256='0' * 64)
+        antes = self._estado()
+        r = self._resolver()
+        self.assertFalse(r['ok'], r)
+        self.assertEqual(r['erros'], ['Competência do dia do turno entregue.'])
+        self.assertEqual(self._estado(), antes)
+
+    def test_competencia_civil_da_saida_trancada_recusa_com_fechamento_aberto(self):
+        self._turno_na_virada_da_competencia()
+        PeriodoFechado.objects.create(empresa=self.emp, mes=11, ano=2026, fechado_por=self.admin)
+        antes = self._estado()
+        r = self._resolver()
+        self.assertFalse(r['ok'], r)
+        self.assertEqual(r['erros'], ['Competência trancada.'])
+        self.assertEqual(self._estado(), antes)
+
+    def test_trava_da_entrega_antecede_a_do_colaborador(self):
+        self._celula()
+        self._batidas()
+        travas = []
+
+        def registrar(execute, sql, params, many, context):
+            if 'FOR NO KEY UPDATE' in sql:
+                for modelo in (Empresa, Colaborador):
+                    if modelo._meta.db_table in sql:
+                        travas.append(modelo)
+            return execute(sql, params, many, context)
+
+        with connection.execute_wrapper(registrar):
+            r = self._resolver()
+        self.assertTrue(r['ok'], r)
+        self.assertEqual(travas[:2], [Empresa, Colaborador])
+        self._assert_lavrado()
+
+    def test_empresa_alterada_durante_espera_pela_trava_recusa(self):
+        self._celula()
+        self._batidas()
+        nova = Empresa.objects.create(razao_social='FT nova', cnpj='11222333001588')
+        antes = self._estado()
+        adquirir = PerguntaDisputa.trava_do_colaborador
+
+        def mudou_empresa(pk):
+            # Publica a alteração concorrente antes de a trava do colaborador ser tomada.
+            Colaborador.objects.filter(pk=pk).update(empresa=nova)
+            return adquirir(pk)
+
+        with mock.patch.object(PerguntaDisputa, 'trava_do_colaborador', side_effect=mudou_empresa):
+            r = self._resolver()
+        self.assertFalse(r['ok'], r)
+        self.assertEqual(r['erros'], ['A empresa do colaborador mudou. Tente novamente.'])
+        self.assertEqual(self._estado(), antes)
+
     def test_seis_batidas_sem_inventar_horario(self):
         self._celula()
         batidas = self._batidas(((8, 'E'), (10, 'S'), (11, 'S'), (12, 'E'), (13, 'E'), (17, 'S')))
@@ -286,7 +351,7 @@ class FolgaTrabalhadaResolveTest(TestCase):
 
         def mapa(colab, ini, fim):
             dias = dia_das_batidas(colab, ini, fim)
-            if (ini, fim) != (FOLGA, FOLGA):
+            if (ini, fim) != (FOLGA - dt.timedelta(days=1), FOLGA + dt.timedelta(days=1)):
                 return dias
             leituras.append(dias.copy())
             if len(leituras) == 2:
@@ -302,6 +367,41 @@ class FolgaTrabalhadaResolveTest(TestCase):
         self.assertEqual(len(leituras), 2)
         self.assertEqual(self._estado(), antes)
 
+    def test_flip_que_absorve_batida_do_vizinho_desfaz_tudo(self):
+        self._celula()
+        vizinho = FOLGA + dt.timedelta(days=1)
+        batidas = self._batidas(((19, 'S'), (20, 'S'), (25, 'S')),
+                                campos={1: {'origem': 'manual', 'is_intervalo': True}})
+        ini = FOLGA - dt.timedelta(days=1)
+        mapa = dia_das_batidas(self.colab, ini, vizinho)
+        self.assertEqual(mapa, {batidas[0].pk: FOLGA, batidas[1].pk: FOLGA, batidas[2].pk: vizinho})
+        antes = self._estado()
+        mapas_apos_flip = []
+
+        def observar_flip(b, **kw):
+            resultado = flip_tipo(b, **kw)
+            mapas_apos_flip.append(dia_das_batidas(self.colab, ini, vizinho))
+            return resultado
+
+        with mock.patch('ponto.services.flip_batida.flip_tipo', side_effect=observar_flip):
+            r = self._resolver()
+        self.assertFalse(r['ok'], r)
+        self.assertEqual(r['erros'], ['O ajuste desloca uma batida para outro dia do turno. Corrija a batida antes de resolver.'])
+        self.assertEqual(mapas_apos_flip, [{b.pk: FOLGA for b in batidas}])
+        self.assertEqual(self._estado(), antes)
+
+    def test_folga_de_celula_antiga_sem_vinculo_recusa_antes_do_flip(self):
+        self._celula()
+        self._batidas(((8, 'S'), (17, 'E')))
+        EscalaColaborador.objects.filter(pk=self.ec.pk).update(ativa=False, data_fim=FOLGA - dt.timedelta(days=1))
+        antes = self._estado()
+        with mock.patch('ponto.services.flip_batida.flip_tipo', wraps=flip_tipo) as escritor:
+            r = self._resolver()

[truncado em 20000 de 24058 caracteres]

## 19/12 22:10 · sessao 58b378612b48 · O50-CELULA-APOS-DESLIGAMENTO · sonda · origem=Code

RESUMO: achado | proximo: conferir mede.py com o filtro diário do gerador | onde: app/ponto/portas/celula.py:1460
(b) 25 dias antes, 0 na janela | (c) 122 dias antes, 58 na janela até hoje e 2 futuros. Todos com célula, segundo o dado fornecido [nao verificado].

### 1. Números da sonda

Pelos rótulos da saída fornecida [nao verificado].

| Opção | Período | Dias | Pessoas | Com célula | Sem célula reportada |
|---|---|---:|---:|---:|---:|
| b | Antes da janela | 25 | 1 | 25 | 0 |
| b | Janela até hoje | 0 | 0 | 0 | 0 |
| b | Futuro | 0 | 0 | 0 | 0 |
| c | Antes da janela | 122 | 2 | 122 | 0 |
| c | Janela até hoje | 58 | 2 | 58 | 0 |
| c | Futuro | 2 | 2 | 2 | 0 |

Há ainda 4 dias com batida sem vínculo de 4 pessoas antes da janela e 1 dia de 1 pessoa dentro da janela. Todos possuem célula. O gerador exige cobertura do vínculo (app/ponto/portas/celula.py:1460).

### 2. Conferência do código

O arquivo `mede.py` não foi localizado na cópia. A implementação da sonda permanece [nao verificado].

- **Cobertura insuficiente para provar elegibilidade.** O vínculo inativo com fim declarado pode cobrir um dia, mas o gerador pula esse vínculo até hoje, inclusive. No futuro, exige que seja o escolhido por `vinculo_do_dia`. Uma sonda baseada apenas em cobertura pode supercontar ambos os casos (app/escala/alimentacao.py:213; app/ponto/portas/celula.py:1460-1464).
- **Autoridade do vínculo.** Se a sonda consultou `vinculo_do_dia` passando células existentes, uma geradora fora da vigência pode devolver `None` mesmo havendo outro vínculo apto. O gerador percorre os candidatos e verifica a cobertura individualmente (app/escala/alimentacao.py:281-298; app/ponto/portas/celula.py:1453-1464).
- **Dia da batida.** Uma batida civil após a demissão pode pertencer ao turno da véspera. A autoridade atribui a batida reclamada ao dia do turno e a restante ao dia civil (app/ponto/turnos.py:3027-3032).
- **POS_DEMISSAO_DP.** Exige desligamento efetivado e qualquer batida apurável desde a meia-noite seguinte à demissão, sem limite superior da consulta. Batidas pendentes de DP contam e retratadas ficam excluídas (app/escala/services/leitor_celula.py:45-59; app/ponto/turnos.py:3014-3024).

### 3. O que falta responder

- Quantos dos 60 dias da opção (c) na janela satisfazem exatamente o filtro de criação do gerador [nao verificado].
- Se a ausência de chaves `sem_celula` representa zero real ou omissão da medição [nao verificado].
- Quantas pessoas distintas existem na união dos períodos [nao verificado].
- Quantas batidas cruzam a fronteira da demissão pelo dia do turno [nao verificado].
- O alcance anterior a 21/09 e posterior a 20/12 [nao verificado].

## 19/12 22:03 · sessao f02b7b2f3c6a · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a excecao de nascimento da celula com batida apuravel e corrigir B1 | onde: app/docs/PROMPTS.md:3551

## 1. Nascimento da célula — LACUNA REAL

A lei determina o destino do fato pós-demissão, mas deixa em aberto o nascimento da célula necessária para julgá-lo. O O50 manda interromper a geração indevida, enquanto o O66 preserva o julgamento do desligado com batida posterior para o DP. `app/docs/PROMPTS.md:3551,3959`

| Candidata | Lei que sustenta | Lei que contraria e consequência |
|---|---|---|
| **(a) Nunca nasce** | O50 e O155-B mandam conter a geração de células de trabalho posteriores à demissão. `app/docs/BACKLOG.md:1513`, `app/docs/PROMPTS.md:3959` | O66 encaminha o fato ao DP. Sem célula, o cartório perde a possibilidade de lavrar o `FURO_PARCIAL`. `app/docs/PROMPTS.md:3551`, `app/ponto/services/cartorio.py:2427-2429` |
| **(b) Nasce somente no dia com batida apurável própria** | LU-13 ressalva a célula com batida. O66 conserva a exigibilidade do dia com fato próprio. `app/docs/CORTES.md:610`, `app/chamados/tests/test_o66_classe_c_memoria.py:296-304` | LU-13 trata da retirada do passivo. Condicionar a existência de um previsto ao realizado exige resolver a propriedade de independência prevista na LEI-AKITA 13. O DP recupera o julgamento do dia batido, mas os demais dias ausentes da pessoa permanecem sem julgamento. `CLAUDE.md:39-43`, `app/escala/services/leitor_celula.py:38-59` |
| **(c) Nasce em todo dia coberto da pessoa `POS_DEMISSAO_DP`** | T4.2 classifica a pessoa inteira, inclusive quando existe batida apurável em outro dia. O selo anterior exige julgamento dessa situação em célula existente. `app/escala/services/leitor_celula.py:38-59`, `app/chamados/tests/test_o66_classe_c_memoria.py:279-294` | Faz nascer células de trabalho inclusive em dias vazios, contrariando a finalidade da origem O50. O DP ganha também julgamentos de furos em dias sem marca própria. `app/docs/PROMPTS.md:3959`, `app/ponto/portas/celula.py:1484-1490` |

**Por que as demais leis candidatas deixam a pergunta aberta**

- **L-020, célula soberana:** determina a autoridade do dia e a correção do passado por cadastro. O nascimento excepcional pós-demissão permanece indefinido. `app/docs/LEIS.md:71`
- **11-SEM-CELULA:** garante célula ao afastado com vínculo vigente. A exceção pós-demissão com fato próprio permanece indefinida. `app/docs/PROMPTS.md:1328`
- **LU-13/LU-14:** dão direção para conservar exceções e remover com trilha. O contrato detalhado da O50 foi retirado. `app/docs/CORTES.md:610-611`, `app/docs/PROMPTS.md:2421`
- **O66:** determina exigibilidade e destino DP. Seus dois selos relevantes começam com célula existente. `app/docs/PROMPTS.md:3551`, `app/chamados/tests/test_o66_classe_c_memoria.py:279-304`

**Duas opções para o corte Ronald:**

1. **(b)** Autorizar nascimento estritamente no dia do fato apurável. Custo de alimentar a atribuição das batidas em lote e definir a natureza da célula perante o previsto. `app/ponto/turnos.py:3304-3361`, `CLAUDE.md:39-43`
2. **(c)** Autorizar nascimento nos dias cobertos da pessoa classificada para DP. Custo de admitir novas células e possíveis furos nos dias sem batida própria, inclusive no horizonte futuro. `app/escala/services/leitor_celula.py:38-59`, `app/ponto/portas/celula.py:1484-1490`

Minha recomendação para o corte é **(b)**, pelo menor alcance, preservando integralmente o julgamento do passivo existente. Quantidade de nascimentos em cada opção [nao verificado].

Em ambas, o leitor lavrado continua apresentando `fora_vinculo`, com previsto e realizado zerados. O benefício demonstrável é recuperar a ata e o veredito do cartório para o tratamento pelo DP. `app/escala/services/leitor_celula.py:518-523`, `app/chamados/tests/test_o66_classe_c_memoria.py:296-304`

## 2. B2 é produzível pelas portas de produção

Uma sequência suficiente, sem criação direta de registros:

| Ato | Caminho conferido |
|---|---|
| Dia 14, depois do cron | Admin vincula colaborador ativo a EC iniciada no dia 15. `app/colaboradores/views.py:464-478`, `app/colaboradores/services/vinculo.py:317-330` |
| Célula continua ausente | Signals ignoram a criação da EC, a regeneração passada exige início até hoje e o suplemento futuro seleciona células existentes. `app/escala/signals.py:54-55,111-112`, `app/colaboradores/services/vinculo.py:352-366`, `app/ponto/services/cadastro_futuro.py:23-29,52-67` |
| Dia 15, antes das 05:50 | Colaborador registra entrada enquanto ativo. A porta grava a batida, e o cartório retorna sem célula. `app/api/views.py:408-418,659-673`, `app/ponto/registro_batida.py:218-230`, `app/ponto/services/cartorio.py:2427-2429` |
| DP efetiva demissão retroativa ao dia 10 | O juiz admite a data. O executor grava o desligamento e tenta fechar os vínculos. `app/colaboradores/views.py:1563-1576`, `app/colaboradores/services/desligamento.py:57-101,158-184,230-232` |
| EC continua cobrindo dia 15 | Encerramento anterior ao início é recusado pela L-021. `app/docs/LEIS.md:72`, `app/colaboradores/services/vinculo.py:650-669,693-698` |
| Cron das 05:50 | A cobertura admitia o nascimento antes da obra. A c3 sai antes do `create`. `app/config/crons.py:467`, `app/ponto/portas/celula.py:1477-1490`, diff fornecido x_3 |
| Cartório diário | Seleciona somente células existentes. A pauta de batida sem vínculo também exclui desligados e dias cobertos. `app/ponto/management/commands/processar_cartorio.py:47-71`, `app/escala/services/previsto_cego.py:138-156` |

**Bloqueia o pouso pelo PRINCÍPIO.** Há regressão demonstrada pelas portas de produção. A seção 7b aceita essa modalidade de prova e determina bloqueio da regressão criada pela volta. `CLAUDE.md:162-170` [nao verificado]

Ocorrência nominal, frequência e impacto financeiro efetivo em produção [nao verificado].

## 3. Autoridade da batida e alimentação em lote

| Pergunta | Autoridade existente |
|---|---|
| Quais batidas pertencem à jornada deste dia? | `batidas_do_dia_turno(colab, dia) -> tuple`. `app/ponto/turnos.py:3416-3444` |
| Qual dia recebe cada marca, inclusive órfã? | `dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None)`. A órfã sem turno reclamante recebe o dia civil. `app/ponto/turnos.py:3027-3054` |
| Qual universo é apurável? | `batidas_apuraveis(colab, ini=None, fim=None, *, batidas=None)`. Exclui retratadas conforme L-025. `app/ponto/turnos.py:2992-3024`, `app/docs/LEIS.md:76` |

A cauda da madrugada pertence ao dia de início da jornada, conforme L-085, observada a troca efetiva de vínculo da L-132. `app/docs/LEIS.md:119,155`

**Para (b):** alimentar uma `CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0)` e consumir `.turnos(colab, *, ate=None)`, agrupando as marcas por `data_turno`. Se o corte incluir a marca órfã, existe `.dia_das_batidas(colab, *, ate=None)` na mesma carga. O carregamento compartilhado evita consulta por dia. `app/ponto/turnos.py:3304-3361,3380-3383`

**Para (c):** a autoridade continua sendo `_fora(colab)`, que retorna `julgar(data, ata)` e memoriza a classe posterior. A alimentação em lote deve entrar nessa própria autoridade, pela coleção de batidas apuráveis dos colaboradores, conservando seu corte civil D+1. Hoje, há uma consulta por pessoa classificada. `app/escala/services/leitor_celula.py:38-67`, `app/ponto/turnos.py:2992-3024`

Atenção à diferença material: uma saída na madrugada de D+1 pode acionar `POS_DEMISSAO_DP`, embora pertença à jornada de D. Isso distingue as respostas de (b) e (c). `app/escala/services/leitor_celula.py:54-59`, `app/docs/LEIS.md:119`

## 4. B1 — releitura e ordem de travas

### Ordem canônica

| Ordem | Trava |
|---|---|
| 1 | Entrega da Empresa, quando necessária. `app/folha/export.py:599-618,650-665` |
| 2 | Colaborador, `NO KEY UPDATE`. `app/chamados/models.py:3277-3306` |
| 3 | DisputaSupervisao. `app/chamados/models.py:3239-3249,3301-3342` |
| 4 | ChamadoColaborador. `app/chamados/models.py:3239-3249,3301-3342` |
| 5 | PerguntaDisputa. `app/chamados/models.py:3239-3249,3301-3342` |
| 6 | CelulaDia, depois da trava dos donos. `app/ponto/portas/celula.py:741-752,1173-1197` |

### Onde reler

- **Regenerador:** na entrada do `atomic`, antes de carregar `existentes` e decidir o veto. Adquirir C também quando não houver cobrança viva, reler o colaborador inteiro e atualizar a instância utilizada pela porta. Revalidar cobranças e cobertura após a espera. `app/ponto/portas/celula.py:269-292,295,353`
- **Gerador:** antes do laço de escrita, reler em lote colaboradores e vínculos candidatos sob C, usando as instâncias atualizadas no teste de vigência e desligamento. `app/ponto/portas/celula.py:1429-1430,1450-1490`

A porta existente é `PerguntaDisputa.trava_na_ordem(...)`, seguida de `donos_relidos_sob_a_trava(cids, onde)`. A auxiliar `empresa_relida_na_instancia` atualiza empresa e situação, deixando a data de demissão anterior na instância. `app/chamados/models.py:3239-3249`, `app/chamados/services/trava_do_colaborador.py:103-123,135-159`

### Chamadores que condicionam a cura

| Chamador | Trava ou situação ao chegar |
|---|---|
| Resolver dia → gerador | C já adquirido. `app/ponto/services/veredito_celula.py:365-371,514-522` |
| Cron → regenerador e gerador | Atomic externo comum, regenerações de hoje primeiro. `app/ponto/management/commands/gerar_celulas.py:303-325,345-353` |
| Desligamento → suplemento futuro | C, disputa, chamado, pergunta. `app/colaboradores/services/desligamento.py:176-184,230-232`, `app/colaboradores/services/vinculo.py:687-692` |
| Passivo validado → regeneração exportada | C, disputa, chamado, pergunta. Entrega necessária deve ser preparada na borda. `app/chamados/services/passivo_validado.py:431-449,521-551`, `app/chamados/services/materializacao.py:2347-2356` |
| Plano de folgas → regenerador | Entrega, C e vínculo. `app/escala/views_plano_folgas.py:115-124,153-175,211-246` |
| Suplemento futuro, sincronização de folgas, reversão de vínculo e ajuste | Podem chegar com célula ou EC travada. `app/ponto/services/cadastro_futuro.py:30-33,52-66`, `app/escala/folgas.py:667-689`, `app/colaboradores/services/vinculo.py:1053-1071,1168-1177` |

**Risco de impasse:** o suplemento segura célula e espera C, enquanto `editar_dia` segura C e espera célula. A inversão já está registrada em MAPA-TRAVAS. A aquisição incondicional de C dentro do regenerador ampliaria o caminho exposto. A c4 precisa antecipar C nos chamadores atingidos. `app/docs/BACKLOG.md:2215`, `app/ponto/services/cadastro_futuro.py:30-33`, `app/ponto/portas/celula.py:741-752`

### Estratégia para a frota

**DECISÃO TÉCNICA — lote único de colaboradores candidatos a escrita, em PK crescente**, incluindo nascimento, enriquecimento de DNA e regeneração de hoje. Preparar o universo das duas portas antes da primeira escrita do cron. A seleção por presença de `data_demissao` perde precisamente a corrida B1. `app/ponto/portas/celula.py:1429-1502`, `app/ponto/management/commands/gerar_celulas.py:345-353`

Travar uma pessoa por vez ou parcelar os SELECTs dentro do mesmo atomic conserva as travas até o commit e pode introduzir inversão de ordem. A entrega da empresa entra somente na necessidade de lavra, com preparação anterior a C. `app/chamados/services/trava_do_colaborador.py:32-41`, `app/ponto/portas/celula.py:278-290`, `app/docs/BACKLOG.md:2612`

**Custo para a batida de chão:** `NO KEY UPDATE` é compatível com a trava da FK da inserção. Contudo, signals síncronos, cartório e anotação da foto podem esperar pela liberação do colaborador. O tempo potencial de espera corresponde ao restante do atomic externo. Latência efetiva da proposta [nao verificado]. `app/colaboradores/services/feriado_do_posto.py:321-326`, `app/ponto/models.py:27`, `app/ponto/registro_batida.py:222-230,346-380,453-464`, `app/ponto/signals.py:97-114,246-273`

A c4 deve demonstrar que a espera é aceitável e que a batida continua sendo registrada. Caso seja necessário reduzir o tempo de retenção, serão necessárias fronteiras transacionais menores, preservando o contrato do comando. `CLAUDE.md:120-121`, `app/ponto/management/commands/gerar_celulas.py:345-353`

**Sim, quem desliga trava a mesma linha.** O executor imediato e o agendado adquirem C, relêem o dono e efetivam situação, demissão e encerramento sob essa trava. `app/colaboradores/services/desligamento.py:154-184,224-232`

## 5. F5 — devolver a mordida da vigência

Uma única alteração na fixture da linha 68:

```diff
- data_fim=saiu, data_demissao=saiu
+ data_fim=saiu, data_demissao=None
```

Conservar `situacao='desligado'` e ambas as asserções. A guarda O50 deixa de poder mascarar o defeito de vigência. O teste continua exigindo exatamente os dias até `saiu`, inclusive. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72`, `app/ponto/portas/celula.py:140-147`

## 6. Destino de F1 a F4

| Item | Classificação e destino |
|---|---|
| **F1 — data/estado** | **Saldo preexistente.** Agendamento e encaminhamento à rescisão respondem a perguntas distintas. A comparação nova com uma data ISO em memória merece correção na c4 pela releitura de B1. Alcance de um chamador com essa instância [nao verificado]. A harmonização geral fica na O50(b), censo dos leitores. `app/colaboradores/services/desligamento.py:191-205,224-232`, `app/folha/export.py:54-60`, `app/docs/BACKLOG.md:1512` |
| **F2 — previsto aritmético** | **Saldo estrutural preexistente.** O fallback podia responder 480 minutos antes da O50, enquanto T4.2 já zerava a grade do pós-demissão. A volta aumenta a importância do caso ao manter células ausentes. Levar à fila de coerência do previsto/O155. A perda nova do julgamento é B2 e permanece bloqueante. `app/escala/models.py:1216-1243,1245-1280`, `app/escala/utils.py:2421-2436`, `app/escala/services/leitor_celula.py:518-523`, `app/docs/PROMPTS.md:3959` |
| **F3 — correção do passivo** | **Passivo deliberadamente preservado no recorte.** A reescrita automática deixa de alcançar dias cobertos pós-D, conforme o contrato adotado na origem. A neutralização fora da vigência e o `rejulgar` já possuíam caminhos próprios. O destino é a cura do passivo O50, com DIFF e `!`. `app/ponto/portas/celula.py:295-379,403-412`, `app/docs/BACKLOG.md:1513` |
| **F4 — retorno** | **Regressão criada pela volta quanto a `puladas`.** O veto antecede o contador de células existentes que seriam puladas. Restaurar seu significado na c4. `app/ponto/portas/celula.py:1482-1510`, `app/ponto/management/commands/gerar_celulas.py:349-357` |

**F4 também tem uma fronteira sensível:** a regeneração explícita em exportada pode receber zero alterações por causa do novo veto e prosseguir com recálculo, retrato e registro do ato. Há chamador de produção pelo passivo validado. A c4 deve provar o comportamento do ato autorizado e impedir eventual meia-correção. Zero alterações também é retorno legítimo de uma regeneração idempotente. Efeito indevido sobre dinheiro ou gravado [nao verificado]. `app/chamados/services/passivo_validado.py:521-551`, `app/ponto/portas/regen_exportada.py:271-295,309-335`, `CLAUDE.md:162-167`

**Limite da conferência:** leitura somente, sem alteração de arquivos ou execução de testes. Correspondência Git do hash [nao verificado], pois a cópia não contém metadados Git acessíveis. Dois recortes do subleitor em `turnos.py` excederam a janela aproximada solicitada. [nao verificado]

## Decisões da c4

1. PAREI DE LEI no nascimento com fato apurável, recomendação (b). `app/docs/PROMPTS.md:3551,3959`
2. B1 nas duas portas, com releitura sob C e preparação das travas na borda. `app/ponto/portas/celula.py:277-292,1450-1483`
3. Alimentação pela autoridade existente da jornada, preservando T4.2. `app/ponto/turnos.py:3304-3444`
4. Preservar o passivo automático e certificar o ato explícito em exportada. `app/docs/BACKLOG.md:1513`, `app/ponto/portas/regen_exportada.py:271-295`
5. Restaurar `puladas` e a mordida de F5. `app/ponto/portas/celula.py:1493-1510`, `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72`
6. F1 semântica geral, F2 e F3 seguem aos respectivos destinos de fila. `app/docs/BACKLOG.md:1512-1513`, `app/docs/PROMPTS.md:3959`

## Casos RED e resposta pela regra

| RED | Resposta esperada |
|---|---|
| Fotografia ativa anterior à efetivação retroativa, nas duas portas | Releitura sob C impede nascimento indevido. `app/colaboradores/services/desligamento.py:158-184,230-232` |
| EC futura recusada no encerramento, sem batida | Zero nascimento pós-D. `app/docs/PROMPTS.md:3551,3959` |
| B2, entrada apurável própria, célula ausente | LACUNA REAL quanto ao nascimento. O julgamento do fato deve alcançar o DP. `app/docs/PROMPTS.md:3551`, `app/chamados/tests/test_o66_classe_c_memoria.py:296-304` |
| Batida distante, dia ausente sem marca própria | Depende do corte (b)/(c). Célula existente conserva exigibilidade T4.2. `app/chamados/tests/test_o66_classe_c_memoria.py:279-294` |
| Jornada iniciada em D com saída em D+1 | Cauda pertence a D. `app/docs/LEIS.md:119` |
| Somente batida retratada | Excluída do universo apurável, preservada na apresentação. `app/docs/LEIS.md:76` |
| D inclusive, aviso ainda ativo, D vazia, afastado e readmissão | Geração segue a cobertura e o estado efetivado, preservadas as bordas já decididas. `app/ponto/portas/celula.py:140-147,1477-1490`, `app/docs/PROMPTS.md:1328`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:115-164` |
| F5, desligado sem D e vínculo vencido | Última célula exatamente no fim do vínculo. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72` |
| Lote concorrente com desligamento e batida de chão | Serialização por C em ordem canônica, registro da batida preservado e consultas sem crescimento por dia. `app/chamados/models.py:3277-3342`, `app/docs/LEIS.md:78`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:166-179` |

## 19/12 22:03 · sessao cf9f58a541c5 · FOLGA-TRABALHADA-RESOLVE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | proximo: corrigir guardas, universo e promessa do Resolver | onde: app/ponto/services/veredito_celula.py:349

## BLOQUEIA

### B1. A guarda de competência entregue e trancada perde a virada

O serviço consulta três autoridades:

- C20 (`dia_da_pergunta_trancado`), pelo dia do turno. `app/ponto/services/veredito_celula.py:371`
- K6 (`competencia_entregue`), pela competência do turno. `app/ponto/services/veredito_celula.py:374`
- F6 (`competencia_fechada`), pelas competências do turno e da data civil de cada batida. Esta autoridade consulta exclusivamente o status do fechamento individual. `app/ponto/janelas.py:96-104`

**Contraexemplo:** reproduzir o turno noturno do teste existente, com corte da competência no dia 18. O turno de 17/10 pertence à competência 10 e a saída de 18/10 pertence civilmente à competência 11. Se a 11 estiver entregue, com fechamento individual ainda aberto, nenhuma das três guardas acusa essa entrega. O TXT admite colaboradores cujo fechamento permanece aberto. `app/ponto/tests/test_folga_trabalhada_resolve.py:241`, `app/ponto/janelas.py:36`, `app/folha/views.py:216-240`

A mesma lacuna existe para C20 na competência civil. O teste noturno atual usa corte 21, portanto deixa ambas as datas dentro da mesma competência. `app/ponto/tests/test_folga_trabalhada_resolve.py:44`, `:241`

### B2. Corrida entre Resolver e exportação

O Resolver adquire a trava do colaborador, consulta as guardas e escreve. A entrega do TXT usa a trava da empresa. A porta de revisão de batidas já estabelece a ordem Empresa → Colaborador → Batida. `app/ponto/services/veredito_celula.py:415-421`, `app/folha/export.py:599`, `app/ponto/services/par_relampago_na_lista.py:184-186`

**Contraexemplo:** depois da última consulta de `competencia_fechada` dentro de `flip_tipo`, o exportador monta e registra o TXT. O Resolver prossegue para `anotar`, sem repetir K6. A leitura do fechamento feita pelo exportador ocorre em `somente_leitura=True`, fora do ramo que adquire a trava do colaborador. `app/ponto/services/flip_batida.py:48-59`, `app/folha/views.py:206-208`, `:300`, `app/ponto/services/fechamento.py:1105-1140`

A aquisição das duas travas no recálculo posterior ao commit chega depois da escrita da batida. `app/ponto/services/fechamento.py:2292-2296`, `:2323-2343`

### B3. A conferência final permite incorporar uma batida do dia vizinho

O serviço verifica se todas as PKs inicialmente selecionadas continuam no dia. Uma PK adicional que passou a pertencer ao dia satisfaz essa conferência. `app/ponto/services/veredito_celula.py:393-396`

**Contraexemplo de código**, em escala diurna, sem papel atribuído pela ata:

| Instante | Tipo inicial | Particularidade |
|---|---|---|
| D 19h | S | App |
| D 20h | S | Intervalo manual |
| D+1 01h | S | App |

A segunda batida, marcada como intervalo, fica sem turno enquanto inexiste entrada aberta. O mapa atribui-lhe o dia civil. O Resolver seleciona as duas primeiras, inverte a primeira e mantém a segunda, que já está na posição correta e pode ser intocável. A entrada recém-corrigida permite absorver o intervalo e fechar o turno com a saída de D+1. As duas PKs originais continuam em D, portanto a conferência aceita o conjunto agora ímpar. `app/ponto/turnos.py:3105-3113`, `:1378-1383`, `:1426-1502`, `app/ponto/services/veredito_celula.py:358-396`

Existe produtor de batida manual com `is_intervalo` no próprio Resolver de trabalho. `app/ponto/services/veredito_celula.py:511`, `:553-555`

O deslocamento altera a geometria do vizinho, cujas competências receberam nenhuma guarda neste exemplo. Ocorrência efetiva em produção [nao verificado].

### B4. Feriado transformado em dia de trabalho recebe a promessa errada

Existe uma porta de produção que transforma explicitamente o feriado em dia de trabalho, escrevendo `CelulaDia.trabalha=True`. `app/ponto/views.py:3613-3658`, `app/ponto/portas/celula.py:749-756`

**Contraexemplo:** feriado de uma escala 5x2 que normalmente folga em feriados, posteriormente transformado em dia de trabalho pelo admin. A precedência ainda pode devolver faixa `feriado`, pois consulta `feriado_vira_folga` do vínculo. A grade consulta a célula soberana e produz `trabalho`. `app/ponto/precedencia.py:425-467`, `app/escala/models.py:1216-1244`, `app/escala/utils.py:1753-1755`

Com batidas e status irregular elegível, a tela promete acertar tipos pela ordem. O clique entra no tratamento de trabalho, que pode materializar marcações faltantes conforme os marcos previstos. É uma regressão da promessa ao admin. `app/colaboradores/services/calendario.py:788-792`, `app/templates/ponto/partials/_veredito_dia.html:35-40`, `app/ponto/services/veredito_celula.py:463-555`

### B5. Folga legítima e cadastro fora do vínculo chegam pelo mesmo `tipo_dia`

O juiz de vínculo devolve `None` quando a geradora da célula está fora de vigência. O construtor da grade pula o dia sem vínculo e posteriormente produz `tipo_dia='folga'`. `app/escala/alimentacao.py:280-297`, `app/escala/utils.py:1746-1750`, `:1944`

**Contraexemplo:** duas batidas S,E em uma célula antiga de folga. Entre a abertura da tela e o clique, encerra-se retroativamente o vínculo. A porta `fechar_vigencia` preserva as células passadas e altera o fim da vigência. O POST relê o dia, recebe `folga`, corrige as batidas e pode lavrar `trabalhou` na célula preexistente. A geração de célula, que poderia descobrir a falta de vínculo, sequer é necessária nesse caso. `app/colaboradores/services/vinculo.py:669-694`, `app/ponto/services/veredito_celula.py:451-462`, `:578-589`

O caminho aceita decidir uma folga cuja jurisdição de cadastro desapareceu. `app/chamados/services/tarefa_do_dia.py:229-230`

## 1. Censo dos escritores e leitores

| Campo ou função | Escritor e leitores |
|---|---|
| `Batida.tipo` | Nasce em `registrar_batida`, inclusive pelo aplicativo. A inversão nova usa `flip_tipo` → `anotar`. O pareador lê o tipo gravado e o papel da ata. `app/ponto/registro_batida.py:225-229`, `app/api/views.py:659`, `app/ponto/services/flip_batida.py:56`, `app/ponto/turnos.py:1389` |
| `origem`, `aprovada_por_id`, `retratada_em` | Escritas pela porta das batidas. A cura consulta origem e autor da aprovação apenas nas inversões. A seleção apurável exclui retratadas. `app/ponto/registro_batida.py:298-301`, `app/ponto/views.py:482`, `app/ponto/turnos.py:3010-3025`, `app/ponto/services/veredito_celula.py:366-369` |
| `CelulaDia.trabalha`, DNA e geradora | Geração e edição pela porta da célula. `_marcos_do_dia` e `eh_dia_trabalho` leem a célula. `app/ponto/portas/celula.py:749-756`, `:1471-1476`, `app/ponto/services/veredito_celula.py:23`, `app/escala/models.py:1236-1244` |
| Veredito, ata e status | Escritor `lavrar_veredito`. D4 lê a palavra lavrada e aplica o julgamento temporal. `app/ponto/portas/celula.py:1646`, `app/ponto/status_dia.py:279-305` |
| Trilha | `anotar` → `_trilha` → `registrar_log` → `evento`. O fio também grava decisões e ocorrências. `app/ponto/registro_batida.py:319-327`, `:382-388`, `app/core/auditoria.py:8`, `app/core/observ.py:94`, `app/ponto/services/veredito_celula.py:218-244` |
| `tipos_fora_da_ordem` | Função pura compartilhada pelo serviço e calendário. `app/ponto/services/flip_batida.py:10-12`, `app/ponto/services/veredito_celula.py:365`, `app/colaboradores/services/calendario.py:792` |
| `folga_com_batidas`, `batidas_pares_fora_da_ordem` | Produzidos pelo calendário. O primeiro alimenta o texto, o segundo alimenta a oferta. `app/colaboradores/services/calendario.py:788-792`, `:860-861`, `:108`, `app/templates/colaboradores/partials/_calendario_grade.html:158` |
| `resolver_dia_oferecido` | Produzido pelo predicado do calendário. Leitores: template, consulta plural, tarefa e, indiretamente, vigia. `app/colaboradores/services/calendario.py:96`, `:219`, `:265`, `:911`, `app/chamados/services/tarefa_do_dia.py:766`, `app/chamados/services/vigia_fio.py:391` |

**A unidade diverge.** Ambos trabalham por colaborador e dia do turno, com conversão local de horário. A tela usa as batidas dos turnos carregados até `agora`. O serviço usa o mapa histórico por PK, incluindo batida sem turno reclamante, atribuída ao dia civil. O fuso padrão da cópia é `America/Sao_Paulo`. `app/colaboradores/services/calendario.py:362-365`, `:441-444`, `app/ponto/turnos.py:52`, `:3027-3054`, `:3140-3159`, `app/config/settings/base.py:94`

## 2. Matriz tela × clique

Aplicam-se as pernas comuns da oferta: passado, ausência de recusa de precedência, pergunta aberta ou último recurso. O template ainda verifica permissão e impedimento F1a. `app/colaboradores/services/calendario.py:104-108`, `app/templates/colaboradores/partials/_calendario_grade.html:151-158`

| Situação | Tela | Clique em Trabalhou |
|---|---|---|
| Folga, par fora da ordem | Nova oferta quando elegível | Corrige, respeitando guardas |
| Folga, par em ordem | Oferta com pergunta aberta ou status genérico elegível | Lavra com zero inversões |
| Folga, ímpar | Pode oferecer por pergunta aberta ou status genérico | Recusa com contagem |
| Feriado sem jornada prevista | Texto novo | Caminho de folga |
| Feriado com jornada prevista, por escala | Texto usual, se faixa trabalho | Caminho antigo de trabalho |
| Feriado convertido em trabalho | Pode mostrar texto novo | Caminho antigo de trabalho. B4 |
| Ausência aprovada | Texto usual quando elegível, salvo status que indique folga trabalhada | `tipo_dia='ausencia'` recusa |
| Falta aprovada em trabalho | Texto usual quando elegível | `tipo_dia='falta'` recusa |
| Falta aprovada sobre folga | Grade preserva folga | Caminho de folga |
| Sem célula, vínculo vigente | Pode oferecer por `sem_certidao` | Pode gerar célula e lavrar |
| Fora do vínculo, sem célula | Pode oferecer por `sem_certidao` quando há batida | Recusa se a geração não encontrar vínculo |
| Fora do vínculo, com célula antiga | Depende do status | Pode aceitar indevidamente. B5 |

Evidência da matriz: `app/colaboradores/services/calendario.py:96-108`, `:788-792`, `app/ponto/status_dia.py:297-305`, `app/escala/utils.py:1332-1343`, `:1746-1755`, `:1944-1955`, `app/ponto/services/veredito_celula.py:358-396`, `:451-464`, `:578-586`, `app/ponto/portas/celula.py:1460-1476`.

## 3. Ordem das travas, recusas e escritas

| Momento da recusa | Estado |
|---|---|
| Veredito inválido | Antes do atomic. |
| C20 inicial, motivo obrigatório | Dentro do atomic e sob trava do colaborador, antes das inversões. |
| Sem batidas, ímpar, intocável, competência | Antes da primeira inversão. |
| Recusa de qualquer flip | O atomic exterior recebe `set_rollback(True)`. |
| Deslocamento de PK original | Mesmo rollback. |
| Geração sem célula | Mesmo rollback, inclusive das inversões anteriores. |
| Exceção propagada | Saída excepcional do atomic. |
| Sucesso | Fecha perguntas, lavra decisão, reconcilia chamados e registra trilha. |

Evidência: `app/ponto/services/veredito_celula.py:411-433`, `:361-396`, `:451-455`, `:578-603`.

O primeiro flip já pode ter acionado núcleo, cartório, reconciliador e agendamento de recálculo antes do segundo. As escritas transacionais e callbacks registrados para commit estão subordinados ao atomic externo. `app/ponto/registro_batida.py:378-388`, `app/ponto/signals.py:45-49`, `:167-172`, `:245-279`, `app/ponto/services/fechamento.py:2292-2296`

A recusa HTTP deixa registro deliberado no log de recusas críticas, depois do retorno do serviço. O aviso específico de abono permanece condicionado a `justificado`. `app/ponto/views.py:3564-3592`, `app/core/respostas.py:158`, `app/core/recusa_critica.py:70-86`, `app/ponto/services/veredito_celula.py:602-607`

### FILA F1. Trilha e efeitos essenciais são best-effort

Se a gravação de `LogAuditoria` falhar, `evento` trabalha com savepoint próprio e captura a falha. O flip pode retornar sucesso. O recálculo financeiro posterior também captura exceções. Contraexemplo: falha de inserção da trilha durante a primeira inversão, seguida de inversões bem-sucedidas. `app/core/observ.py:108-151`, `app/core/auditoria.py:18-28`, `app/ponto/services/fechamento.py:2283-2290`

Falha real em produção e efeitos externos eventualmente disparados pela cascata completa [nao verificado].

## 4. Duas inversões e vizinhança

Cada flip relê a batida sob trava, pergunta novamente seu dia de turno e usa o tipo encontrado naquele momento. Portanto, o primeiro flip modifica a entrada do pareamento consultado pelo segundo. `app/ponto/services/flip_batida.py:28-31`, `:46-59`

O julgamento de salvamento compara mapas anteriores e posteriores, inclusive mudanças de outras PKs e assinaturas de turnos. Seus consumidores podem atuar sobre dias vizinhos. A proteção final do Resolver é insuficiente diante de B3. `app/ponto/turnos.py:3246-3278`, `app/ponto/signals.py:130-146`

## 5. Competências

- Aprovada ou exportada pelo status individual do fechamento: ambos os lados da virada estão cobertos por F6.
- Entregue pelo TXT vigente: somente o dia do turno está coberto por K6.
- Trancada por C20: somente o dia do turno está coberto, respeitada a exceção do toque administrativo posterior.
- Entrega concorrente: permanece a janela descrita em B2.

`app/ponto/janelas.py:96-104`, `app/ponto/services/veredito_celula.py:371-380`, `app/chamados/juizes.py:1126`, `app/folha/export.py:668-706`

## 6. Lote, tarefa e vigia

O lote chama exatamente o mesmo `_vc` para cada data, com o mesmo motivo e tratamento de recusa. Dias bem-sucedidos permanecem gravados mesmo quando outro dia falha. Depois de qualquer sucesso, a view reconcilia o intervalo inteiro entre as datas selecionadas. `app/ponto/views.py:3564-3580`

### FILA F2. A recusa individual dentro do lote ainda pode receber escritas posteriores

Contraexemplo: sábado resolvido e domingo ímpar recusado. O pós-vínculo percorre ambos os dias, pode julgar novamente a célula recusada e regravar seus furos. Portanto, a garantia de estado intacto demonstrada pelo teste avulso precisa de um caso de lote. `app/ponto/views.py:3573-3580`, `app/colaboradores/services/pos_vinculo.py:67-90`, `app/ponto/tests/test_folga_trabalhada_resolve.py:153`

### FILA F3. Oferta e capacidade de executar Trabalhou são perguntas diferentes

Dia ímpar com pergunta aberta ainda recebe oferta. O mesmo ocorre por `aberto`, `irregular` ou `sem_certidao`. O serviço recusa Trabalhou. A tarefa, quando chega ao ramo sem outra rota elegível, publica `resolver_dia/admin/porta_acao`; o vigia conta essa rota como alcançável. `app/colaboradores/services/calendario.py:93-108`, `app/ponto/services/veredito_celula.py:363-364`, `app/chamados/services/tarefa_do_dia.py:758-771`, `:853-862`, `app/chamados/services/vigia_fio.py:406`, `:644-655`

O contador continua descrevendo a existência de uma porta. A possibilidade de resolver legitimamente esse dia por Faltou ou Justificado depende do caso. Falsidade efetiva do vigia no universo de produção [nao verificado].

## 7. Repetição, concorrência e relógio

Dois administradores que disputem o mesmo colaborador serializam a aquisição da trava. O segundo relê as batidas. O `flip_tipo` também relê a linha travada. `app/chamados/models.py:3304`, `app/ponto/services/veredito_celula.py:415-432`, `app/ponto/services/flip_batida.py:28-31`

Batida chegada entre tela e clique integra o novo histórico. Se tornar a contagem ímpar, haverá recusa. Se duas novas batidas mantiverem a paridade, o serviço poderá corrigi-las junto das anteriores. `app/ponto/services/veredito_celula.py:358-365`

### FILA F4. Idempotência limitada e nova batida durante o ato

Repetir o clique com as batidas em ordem evita nova trilha de inversão e, normalmente, nova decisão. Ainda executa `recompute_turnos`, que apaga e recria materializações, e a view executa pós-vínculo com trilha própria. `app/ponto/services/veredito_celula.py:391-396`, `:461-462`, `:593`, `app/ponto/nucleo.py:61-69`, `app/colaboradores/services/pos_vinculo.py:93-98`

Contraexemplo de concorrência a cobrir: o aplicativo planta uma nova batida depois da seleção das PKs. A criação começa antes dos sinais que reconciliam o estado; a conferência final verifica somente as PKs iniciais. O interleaving completo com o banco [nao verificado]. `app/api/views.py:659`, `app/ponto/registro_batida.py:225-233`, `app/ponto/services/veredito_celula.py:393-396`

O ato captura `agora` depois da trava, mas o helper consulta o histórico sem teto temporal. O flip usa `timezone.localdate()` como fallback do recálculo, e o cartório pode ler novo instante em cada sinal. Contraexemplo a testar: execução atravessando meia-noite com batida sem turno materializado. `app/ponto/services/veredito_celula.py:419`, `:358-360`, `app/ponto/services/flip_batida.py:64`, `app/ponto/services/cartorio.py:2415`

## 8. Dinheiro

O tipo gravado pode modificar pares, intervalos e atribuição ao dia. O papel da ata e `is_intervalo` também influenciam o pareador. Assim, E,S,E,S gravado, isoladamente, é insuficiente para certificar as horas resultantes. `app/ponto/turnos.py:1177-1189`, `:1333-1426`

O motor consome o pareador, produz `periodos_ft`; o fechamento particiona esses períodos e soma os minutos da rubrica de folga trabalhada. A lavratura diária escreve `DiaPago`, e a exportação lê a rubrica mensal `horas_folga_trabalhada`. Feriado possui classificação financeira própria. `app/ponto/motor_calculo_v2.py:551`, `:2776`, `app/ponto/calculador/regras.py:375`, `app/ponto/services/fechamento.py:1227-1245`, `:1462-1465`, `app/ponto/services/dia_pago.py:254`, `app/folha/export.py:460`

Horas antes/depois dos 18 dias mencionados no brief [nao verificado].

## 9. RED e mutantes

O placar fornecido registra controle verde, RED vermelho e sete mutantes mortos. `x_4_placar.txt:1-9` [nao verificado]

| Mutante | Aval do motivo |
|---|---|
| M1 | Compatível. Falha o teste de ímpar e ausência de escrita. `app/ponto/tests/test_folga_trabalhada_resolve.py:153` |
| M2 | Compatível. Morrem os casos manual e aprovado a inverter. `app/ponto/tests/test_folga_trabalhada_resolve.py:178`, `:190` |
| M3 | Compatível. Morrem os três testes com zero inversões. `app/ponto/tests/test_folga_trabalhada_resolve.py:209`, `:219`, `:230` |
| M4 | Compatível. O mesmo rollback protege a segunda recusa e o deslocamento. `app/ponto/tests/test_folga_trabalhada_resolve.py:263`, `:281` |
| M5 | Compatível. Retratada entra indevidamente no universo. `app/ponto/tests/test_folga_trabalhada_resolve.py:165` |
| M6 | Compatível. A asserção adicional protege a folga em ordem mesmo com último recurso. `app/ponto/tests/test_folga_trabalhada_resolve.py:345`, `:432` |
| M7 | Compatível. A retirada da função real invalida a importação do calendário usado pelos dublês. `app/chamados/tests/e3_lu3_apoio.py:118-120`, `app/colaboradores/services/calendario.py:301`, `app/ponto/tests/test_resolver_f1a_grade.py:221` |

### FILA F5. Lacunas dos selos

O RED mistura 20 falhas com 32 erros. Os nomes são compatíveis com as regressões esperadas, porém os tracebacks e as asserções específicas que falharam [nao verificado].

O teste de controle de trabalho também executa folga no final. Sua morte no RED, sozinha, não demonstra alteração do comportamento do trabalho. `app/ponto/tests/test_folga_trabalhada_resolve.py:322-333`

Contraexemplos sem selo específico: B1–B5, lote misto, duas execuções concorrentes, diferença de universo e valor financeiro antes/depois. O teste de deslocamento simula a saída de uma PK original, deixando descoberta a entrada de PK adicional. `app/ponto/tests/test_folga_trabalhada_resolve.py:281-303`

## 10. Classes históricas de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | A alternância tem uma função única. A natureza do dia diverge entre status/faixa e grade. B4 e B5. `app/ponto/services/flip_batida.py:10`, `app/colaboradores/services/calendario.py:788`, `app/ponto/services/veredito_celula.py:451` |
| Segundo escritor | A obra utiliza `flip_tipo` e a porta existente. `app/ponto/services/veredito_celula.py:384`, `app/ponto/services/flip_batid

[truncado em 20000 de 21704 caracteres]

## 19/12 22:02 · sessao a6f7e91cc29b · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite e opus verificar | onde: app/chamados/tests/test_validar_diz_o_desfecho.py:106

**O38 construída sobre a base `b8d22a31f4190746c61f72e1fbb99929784234e5`.**

- [Diff completo da cura](/tmp/tmp.6eBRZWTXbL/O38.diff)
- [r.md com D1–D9, testes alterados e seis mutantes](/tmp/tmp.6eBRZWTXbL/r.md) [nao verificado]
- [Testes pelas portas reais](/home/ronald/wt-codex-o38-214433/app/chamados/tests/test_validar_diz_o_desfecho.py:106) [nao verificado]

`python3 -m py_compile` passou nos 13 arquivos Python alterados. `git diff --check` passou. Os seis mutantes passaram na conferência de aplicabilidade com `git apply --check --recount --unidiff-zero`. [nao verificado]

**RED, suite e morte dos mutantes [nao verificado]**, conforme o rito solicitado. Certificação pendente pelo Code e pelo opus. [nao verificado]

A compatibilidade da materialização foi preservada por um retorno de valor booleano equivalente a 0/1, com o mapa de desfechos por PK em atributo próprio. [materializacao.py:2128](/home/ronald/wt-codex-o38-214433/app/chamados/services/materializacao.py:2128)

## 19/12 22:01 · sessao 87ed81d77d17 · - · - · origem=Ronald (tmux)

**B1 exige releitura sob a trava da linha de Colaborador.** O desligamento imediato e o agendado já tomam essa trava, relêem o cadastro e efetivam situação/data/encerramento do vínculo sob ela. `app/colaboradores/services/desligamento.py:154-184,224-232`.

- Regenerador: na entrada do `atomic`, antes da leitura das células e da decisão pós-demissão, assegurar entrega da empresa quando necessária, tomar a trava C, reler a instância completa e limpar o cache de cobranças. `app/ponto/portas/celula.py:269-292,353-377`.
- Gerador: tomar em lote a trava dos donos candidatos a escrita, por PK crescente, antes do laço. Reler colaboradores e coberturas sob a trava e usar essas instâncias. O conjunto deve incluir nascimentos e enriquecimentos de DNA. Filtrar apenas quem já apresenta data de demissão deixa passar B1. `app/ponto/portas/celula.py:1429-1430,1450-1502`.
- A autoridade é `PerguntaDisputa.trava_na_ordem(...)`, seguida de `donos_relidos_sob_a_trava(cids, onde)`, que entrega mapa por `in_bulk`. `empresa_relida_na_instancia` atualiza somente empresa e situação, portanto deixa D velha. `app/chamados/models.py:3239-3249,3277-3306`, `app/chamados/services/trava_do_colaborador.py:103-123,135-159`.

**Ordem canônica** — entrega da Empresa → Colaborador → Disputa → Chamado → Pergunta → célula. Cada classe por PK crescente, com a célula em ordem colaborador/data nos atos compostos. `app/folha/export.py:599-618,650-665`, `app/chamados/models.py:3241-3249,3277-3342`, `app/ponto/portas/celula.py:741-752,1173-1197`.

Chamadores relevantes:

- Resolver dia chama o gerador já segurando C. `app/ponto/services/veredito_celula.py:365-371,514-522`.
- Cron reúne as duas portas sob um único atomic externo, começando pelos regeneradores de hoje. O conjunto de travas precisa ser preparado antes de ambos os escritores. `app/ponto/management/commands/gerar_celulas.py:303-325,345-353`.
- Desligamento chama suplemento futuro sob C/D/Ch/P. `app/colaboradores/services/desligamento.py:176-184,227-232`, `app/colaboradores/services/vinculo.py:687-692`.
- Passivo validado chama regeneração exportada sob C/D/Ch/P. A entrega deve ser preparada na borda se necessária. `app/chamados/services/passivo_validado.py:431-449,521-551`, `app/chamados/services/materializacao.py:2347-2356`, `app/ponto/portas/regen_exportada.py:271-279`.
- Plano de folgas já prepara entrega, C e vínculo. `app/escala/views_plano_folgas.py:115-124,153-175,211-246`.
- Suplemento futuro, sincronização de calendário, reversão de vínculo e desfazer ajuste podem chegar com célula ou EC previamente travadas. Introduzir aquisição de C dentro da regeneração amplia a inversão já registrada pela MAPA-TRAVAS. A cura exige antecipar C nos chamadores atingidos. `app/ponto/services/cadastro_futuro.py:30-33,52-66`, `app/escala/folgas.py:667-689`, `app/colaboradores/services/vinculo.py:1053-1071,1168-1177`, `app/docs/BACKLOG.md:2215`, `app/docs/PROMPTS.md:2801`.

Travar C por pessoa ou por lotes menores dentro do mesmo atomic mantém as linhas presas até o commit e pode inverter a ordem. Preferível adquirir de uma vez, em ordem crescente, o conjunto de candidatos à escrita, considerando também os regeneradores do cron. Preparar entrega antes de C quando houver lavra. `app/chamados/models.py:3277-3282`, `app/chamados/services/trava_do_colaborador.py:32-41`, `app/ponto/management/commands/gerar_celulas.py:345-353`.

O modo existente é `NO KEY UPDATE`, compatível com o KEY SHARE da FK. A inserção da batida permanece pela porta de chão, mas os receivers síncronos, a lavra e a anotação da foto podem aguardar C ou a entrega. O custo potencial é o restante do atomic externo. Duração efetiva e impacto na latência [nao verificado]. `app/chamados/models.py:3304`, `app/colaboradores/services/feriado_do_posto.py:321-326`, `app/ponto/models.py:27`, `app/ponto/registro_batida.py:222-230,346-380,453-464`, `app/ponto/signals.py:97-114,167-171,246-273`, `app/ponto/services/cartorio.py:1055-1093`, `CLAUDE.md:120-121`, `app/docs/LEIS.md:78`.

## 19/12 22:00 · sessao 252080e590b2 · - · - · origem=Ronald (tmux)

**B2 bloqueia o pouso.** É produzível por portas normais: [nao verificado]

1. No dia 14, depois do cron das 05:50, vincular pessoa ativa a uma EC iniciada no dia 15, sem célula anterior. A criação ignora os signals de regeneração, o trecho passado só regenera quando `data_inicio <= hoje`, e o suplemento futuro seleciona exclusivamente células existentes. `app/colaboradores/views.py:464-478`, `app/colaboradores/services/vinculo.py:317-330,352-366`, `app/escala/signals.py:54-55,111-112`, `app/ponto/services/cadastro_futuro.py:23-29,52-67`, `app/config/crons.py:467`.
2. No dia 15, antes do cron, registrar entrada própria. A API aceita o ativo, grava pela porta única e aciona o cartório, que retorna sem célula. `app/api/urls.py:67`, `app/api/views.py:408-418,659-673`, `app/ponto/registro_batida.py:218-230`, `app/ponto/signals.py:168-171`, `app/ponto/services/cartorio.py:2427-2429`.
3. Efetivar então a demissão retroativa ao dia 10 pela UI. O juiz admite a data, o executor grava o desligamento, e o encerramento recusa a EC iniciada no dia 15. `app/colaboradores/views.py:1563-1576`, `app/colaboradores/services/desligamento.py:57-101,158-184,230-232`, `app/colaboradores/services/vinculo.py:650-669,687-699,883-893`.
4. O cron anterior à O50 criaria a célula coberta, enquanto a c3 sai antes do nascimento. O cartório diário só recebe células existentes. `app/ponto/portas/celula.py:1477-1490`, `app/ponto/management/commands/gerar_celulas.py:337-353`, `app/ponto/management/commands/processar_cartorio.py:47-71`, `x_3_diff_da_obra.patch`.
5. Perde-se a lavratura do `FURO_PARCIAL` exigida pelo selo O66. O cartório conserva o julgamento para desligados, com emissão de cobranças vedada. `app/chamados/tests/test_o66_classe_c_memoria.py:296-304`, `app/ponto/services/cartorio.py:1619-1625,1731-1738,2029-2030,2141`.

O PRINCÍPIO considera suficiente reprodução por porta de produção ou dado real, e regressão criada pela volta bloqueia. Ocorrência efetiva e efeito monetário em produção [nao verificado]. `CLAUDE.md:162-170`.

**Autoridade da jornada:** `batidas_do_dia_turno(colab, dia) -> tuple`, que lê `turnos_do_colab` pelo `data_turno` e exclui retratadas. A forma em lote existente é `CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0).turnos(colab, *, ate=None)`, agrupando as marcas dos turnos por dia em memória. `app/ponto/turnos.py:3416-3444,3304-3327,3341-3361`.

Para a marca órfã sem turno reclamante, a autoridade de apresentação é `dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None)`, com fallback civil. Sua forma em lote é `CargaDaJanela.dia_das_batidas(colab, *, ate=None)`. `app/ponto/turnos.py:3027-3054,3380-3383`. O universo vem de `batidas_apuraveis(colab, ini=None, fim=None, *, batidas=None)`. `app/ponto/turnos.py:2992-3024`.

T4.2 `_fora(colab)` conserva a classe de toda a pessoa conforme presença de marca apurável a partir da meia-noite civil de D+1. Até a cauda de D pode acionar essa classe. Para (c), a alimentação em lote deve morar na própria autoridade, preservando sua semântica. O selo O66 exige julgamento de célula existente mesmo quando a batida é distante. `app/escala/services/leitor_celula.py:38-67`, `app/chamados/tests/test_o66_classe_c_memoria.py:279-294`.

Nenhum arquivo foi escrito. Duas janelas de leitura em `turnos.py` excederam o limite aproximado por erro de seleção, já informado ao agente principal.

## 19/12 22:00 · sessao cb3281ccb898 · - · - · origem=Ronald (tmux)

**LACUNA REAL sobre o nascimento da célula pós-demissão com batida.** A lei determina o destino do fato, mas deixa indefinido o universo de nascimento das células que permitiriam julgá-lo. A pergunta deve seguir o rito de `CLAUDE.md:193–203`.

| Candidata | Lei favorável | Limite ou contradição |
|---|---|---|
| (a) Nunca nasce | O50 manda corrigir o gerador antes do passivo. `app/docs/BACKLOG.md:1513`, `app/docs/PROMPTS.md:3959` | Perde a lavratura da batida que a decisão O66 destina ao DP. `app/docs/PROMPTS.md:3551`, `app/ponto/services/cartorio.py:2427–2429` |
| (b) Nasce somente no dia com batida apurável própria | LU-13 ressalva célula com batida. O66 preserva julgamento de `FURO_PARCIAL` para DP. `app/docs/CORTES.md:610`, `app/docs/PROMPTS.md:3551`, `app/chamados/tests/test_o66_classe_c_memoria.py:296–304` | LU-13 é direção para remoção, o selo prepara uma célula existente. Fazer o previsto depender da marca enfrenta L-110. `CLAUDE.md:39–43` |
| (c) Nasce em todos os dias cobertos da pessoa DP | T4.2 classifica a pessoa inteira. Selo O66 preserva exigibilidade do dia com batida distante. `app/escala/services/leitor_celula.py:38–59`, `app/chamados/tests/test_o66_classe_c_memoria.py:279–294` | A classificação responde pela exigibilidade de fatos existentes. O nascimento de células em dias vazios contraria a finalidade da O50. `app/docs/PROMPTS.md:3959` |

A soberania da célula determina a fonte dos leitores, e o escritor único determina onde decidir. Nenhum dos dois define essa exceção de nascimento. `CLAUDE.md:14–16,26–28,125–140`. LU-14 trata remoção com trilha, e o contrato detalhado da O50 foi retirado. `app/docs/CORTES.md:611`, `app/docs/PROMPTS.md:2421`.

As opções submetíveis são **(b)**, com custo de apurar a atribuição da marca por dia em lote e definir a natureza da célula que sustenta o julgamento, e **(c)**, com custo de admitir novas células, previsões e possíveis furos também nos dias sem marca própria. A opção (a), tal como implementada, perde o julgamento de B2. `app/ponto/services/cartorio.py:2427–2429`, `app/ponto/management/commands/processar_cartorio.py:47–71`.

A pauta O143 não recupera o fato, pois exclui desligados e exige ausência de cobertura de vínculo. `app/escala/services/previsto_cego.py:138–156`. O leitor T4.2 continua mostrando `fora_vinculo`, previsto e realizado zerados em ambas as classes pós-D, inclusive com célula existente. `app/escala/services/leitor_celula.py:518–523`. A retenção de folha permanece dispensada pela lei própria. `app/docs/BACKLOG.md:743`.

**B2 bloqueia o pouso.** A regressão criada pela volta e o bug reproduzível pelas portas são bloqueios expressos, independentemente de frequência nominal em produção. `CLAUDE.md:162–170`. Ocorrência e impacto monetário reais [nao verificado]. [nao verificado]

## 19/12 21:58 · sessao d4d5166b15f2 · PISTA-PESO · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir selo e mutante | onde: bin/tests/test_pista_admissao.sh:667

- **D1:** aplicado `rm -rf "${W:?}"`. O diff contém exclusivamente essa alteração. [nao verificado]
- **D2:** selo `bin/tests/test_rm_com_guarda.sh` intocado.
- **D3:** `caso16` grava `RODA_ANTIGA` na linha 692 e compara a cópia com a própria constante na linha 753. A comparação com os arquivos reais, na linha 732, ocorre após instalar a geração nova. Nenhuma comparação por hash encontrada.
- Pela leitura, nenhuma outra violação da guarda nos três arquivos. A remoção em `bin/pista_roda.sh:67-68` usa argumentos Python. A linha 684 do selo já possui `${id:?}`.

**Validação:** `bash -n` passou nos quatro arquivos e no corpo de `RODA_ANTIGA` (linhas 615–686). [nao verificado]

**RED-CERTO:** o mutante consiste em restaurar `"$W"` na linha 667. O varredor existente deve acusá-lo conforme `bin/tests/test_rm_com_guarda.sh:42-59`. Execução do selo e do mutante [nao verificado].

Juízes novos: 0.

## 19/12 21:56 · sessao 4ab1f2559de0 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar recorte e cinco mutantes | onde: app/chamados/services/validacao.py:888

### Decisões

- **D1.** Retirado `validada_em` dos dois valores da trilha. Preservadas as horas, a diferença e a justificativa da confirmação. A própria auditoria registra autor e instante. `app/chamados/services/validacao.py:885-895`, `app/core/models.py:295-307`.

- **D2.** O nascimento do chamado acorda o cartório, mesmo após sua execução explícita no teste. A cobrança do marco inexistente pode ser encerrada pelo cartório. No reúso da pergunta canônica, a guarda da costura recusa um destino terminal e devolve a pergunta com seu destino anterior, explicando o `None` observado. `app/chamados/signals.py:233-241`, `app/ponto/services/lastro.py:100-117`, `app/ponto/services/cartorio.py:1879-1889`, `app/chamados/models.py:3628-3656`, `app/chamados/services/fio.py:1052-1074`. Diagnóstico por leitura, execução [nao verificado].

  A montagem agora costura a pergunta com a cobrança das 08:00 e estabelece o desacordo de 17:00 pela porta `renovar_contexto`. `app/chamados/tests/test_implausivel_exige_motivo.py:207-218`, `app/chamados/services/contexto.py:82-105`.

- **D3.** Conferidas por leitura as asserções posteriores à costura.

  | Asserção | Autoridade |
  |---|---|
  | Pergunta inicialmente sem resposta | `app/chamados/models.py:3668-3685` |
  | Proposta 08:03 aceita perante o marco 08:00 | `app/chamados/services/declaracao_texto.py:650-663` |
  | Implausibilidade perante 17:00, diferença de 537 minutos | `app/chamados/juizes.py:2062-2087`, `app/chamados/juizes.py:2265-2286` |
  | Toast com aviso de implausibilidade | `app/chamados/views.py:511-514`, `app/chamados/services/validacao.py:795-798` |
  | Resposta gravada e estado RESPONDIDA | `app/chamados/services/disputa_emissao.py:1700-1740`, `app/chamados/models.py:3710-3719` |
  | Ausência de validação, materialização, trilha de aceite e novas batidas | `app/chamados/services/validacao.py:795-815` |
  | Cartão visível, campo de motivo e botão de confirmação | `app/chamados/services/acoes_chamado.py:365-368`, `app/templates/chamados/partials/_pergunta_card.html:25-90` |

  Preservadas as asserções originais e acrescentada uma asserção explícita sobre o desacordo entre os dois leitores. `app/chamados/tests/test_implausivel_exige_motivo.py:215-243`. Execução [nao verificado].

- **D4.** As asserções existentes da trilha continuam compatíveis com o conteúdo gravado. O diff contém os dois arquivos autorizados. `app/chamados/tests/test_implausivel_exige_motivo.py:99-106`.

### Prova

`python3 -m py_compile` passou nos dois arquivos alterados. `git diff --check` passou. Os cinco mutantes abaixo passaram na checagem de aplicabilidade com `git apply --check --recount --unidiff-zero`. [nao verificado]

Suite, RED comportamental e morte efetiva dos mutantes [nao verificado], reservados ao Code. [nao verificado]

### Diff da cura

```text
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -887,10 +887,9 @@ def validar_pergunta(pergunta_id, autor, confirmar_implausivel=False,
                               imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
             valores = {
                 'valor_antes': {'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
-                                'delta_min': imp['delta_min'], 'validada_em': None},
+                                'delta_min': imp['delta_min']},
                 'valor_depois': {'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
-                                 'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel,
-                                 'validada_em': perg.validada_em and perg.validada_em.isoformat()},
+                                 'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
             }
         registrar_log(request or _req_para_trilha(autor), 'val_perg_disp',
                       'PerguntaDisputa', perg.pk, descricao, **valores)
diff --git a/app/chamados/tests/test_implausivel_exige_motivo.py b/app/chamados/tests/test_implausivel_exige_motivo.py
--- a/app/chamados/tests/test_implausivel_exige_motivo.py
+++ b/app/chamados/tests/test_implausivel_exige_motivo.py
@@ -12,6 +12,7 @@ from freezegun import freeze_time

 from chamados.juizes import motivo_implausivel_validacao
 from chamados.models import ChamadoColaborador, DisputaSupervisao, FollowupChamado, PerguntaDisputa
+from chamados.services.contexto import renovar_contexto
 from chamados.services.declaracao_texto import propostas_do_chamado
 from chamados.services.disputa_emissao import disputa_para_declaracao
 from chamados.services.validacao import frase_implausivel, validar_pergunta
@@ -44,14 +45,14 @@ class ImplausivelExigeMotivoTest(TestCase):
     def setUp(self):
         self.client.force_login(self.admin)

-    def _chamado(self, *, modulo='turno_aberto'):
+    def _chamado(self, *, modulo='turno_aberto', hora_prevista='17:00'):
         return ChamadoColaborador.objects.create(
             colaborador=self.colab, assunto='Saida sem entrada', titulo='Saida sem entrada',
             area='supervisao', categoria='saida_sem_entrada', modulo_origem=modulo,
             status_local='aberto', contexto_json={
                 'data_turno': self.DIA.isoformat(),
                 'marcos_faltantes': [
-                    {'tipo': 'E', 'hora': '17:00', 'motivo': 'saida_sem_entrada'}],
+                    {'tipo': 'E', 'hora': hora_prevista, 'motivo': 'saida_sem_entrada'}],
             },
         )

@@ -203,7 +204,9 @@ class ImplausivelExigeMotivoTest(TestCase):
         gerar_celulas_periodo(self.DIA - dt.timedelta(days=1), self.DIA,
                               hoje=self.DIA + dt.timedelta(days=1), colaborador_id=self.colab.pk)
         call_command('processar_cartorio', '--empresa', str(self.empresa.pk), '--apply', verbosity=0)
-        ch = self._chamado(modulo='batida_ausente')
+        # O nascimento acorda o cartório, que fecha a cobrança de marco inexistente.
+        # Costure primeiro no chamado do marco real, ainda vivo.
+        ch = self._chamado(modulo='batida_ausente', hora_prevista='08:00')
         disputa = disputa_para_declaracao(
             self.colab, 'saida_sem_entrada', origem='declaracao_texto', descricao='Conferir entrada.')
         p, _ = PerguntaDisputa.abrir(
@@ -211,6 +214,8 @@ class ImplausivelExigeMotivoTest(TestCase):
             pergunta='Qual a hora da entrada?', tipo_resposta='hora')
         self.assertEqual(p.chamado_destino_id, ch.pk)
         self.assertIsNone(p.respondida_em)
+        renovar_contexto(ch, marcos_faltantes=[
+            {'tipo': 'E', 'hora': '17:00', 'motivo': 'saida_sem_entrada'}])
         fu = FollowupChamado.objects.create(chamado=ch, autor_tipo='colaborador',
                                             autor_user=self.colab.usuario, conteudo='Esqueci de bater as 8:03')
         proposta, = propostas_do_chamado(ch)
@@ -222,6 +227,7 @@ class ImplausivelExigeMotivoTest(TestCase):
         p.refresh_from_db()
         imp = motivo_implausivel_validacao(p)
         self.assertIsNotNone(imp)
+        self.assertEqual((imp['resp'], imp['esperada'], imp['delta_min']), ('08:03', '17:00', 537))
         self.assertEqual(json.loads(resposta['HX-Trigger'])['showToast']['msg'], frase_implausivel(imp))
         self.assertEqual(p.resposta_colab, '08:03')
         self.assertIsNotNone(p.respondida_em)
```

### M1 — Retirada da guarda do motivo

Teste que deve matar o mutante: `test_RED_service_recusa_sem_motivo_e_com_espacos_e_trilha_o_aceite`, pela recusa esperada sem motivo. `app/chamados/tests/test_implausivel_exige_motivo.py:149-154`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -799,8 +798,0 @@
-        if imp and confirmar_implausivel:
-            motivo_implausivel = (motivo_implausivel or '').strip()
-            if not motivo_implausivel:
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Informe o motivo para validar a hora implausivel.', 'erros': [], 'implausivel': imp}
-            if len(motivo_implausivel) > 300:
-                return {'ok': False, 'estado': 'implausivel',
-                        'msg': 'O motivo deve ter ate 300 caracteres.', 'erros': [], 'implausivel': imp}
```

### M2 — Motivo composto de espaços passa

Teste que deve matar o mutante: `test_RED_service_recusa_sem_motivo_e_com_espacos_e_trilha_o_aceite`, no subteste com espaços e tabulação. `app/chamados/tests/test_implausivel_exige_motivo.py:149-154`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -800 +800 @@
-            motivo_implausivel = (motivo_implausivel or '').strip()
+            motivo_implausivel = motivo_implausivel or ''
@@ -803,0 +804 @@
+            motivo_implausivel = motivo_implausivel.strip()
```

### M3 — Cobrança do motivo também para hora plausível

Teste que deve matar o mutante: `test_RED_service_motivo_so_para_hora_implausivel_preserva_folga`, no controle da hora plausível com `confirmar=True`. `app/chamados/tests/test_implausivel_exige_motivo.py:166-171`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -799 +799 @@
-        if imp and confirmar_implausivel:
+        if confirmar_implausivel:
```

### M4 — Trilha perde motivo

Teste que deve matar o mutante: `test_RED_service_recusa_sem_motivo_e_com_espacos_e_trilha_o_aceite`, mediante as asserções do motivo na descrição e em `valor_depois`. `app/chamados/tests/test_implausivel_exige_motivo.py:101-106`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -886,2 +886,2 @@
-                          'diferenca=%d min, motivo=%s' % (
-                              imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
+                          'diferenca=%d min' % (
+                              imp['resp'], imp['esperada'], imp['delta_min']))
@@ -892 +892 @@
-                                 'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
+                                 'delta_min': imp['delta_min']},
```

### M5 — Declaração em texto confirma automaticamente

O mutante fornece também um motivo automático para atravessar a guarda P14 e exercitar a confirmação indevida.

Teste que deve matá-lo: `test_RED_declaracao_texto_implausivel_fica_respondida_no_cartao`, pelo aviso esperado e pela ausência dos efeitos da validação. `app/chamados/tests/test_implausivel_exige_motivo.py:229-243`.

```diff
diff --git a/app/chamados/services/declaracao_texto.py b/app/chamados/services/declaracao_texto.py
--- a/app/chamados/services/declaracao_texto.py
+++ b/app/chamados/services/declaracao_texto.py
@@ -748 +748,2 @@
-                         resposta_esperada=aceita)
+                         resposta_esperada=aceita, confirmar_implausivel=True,
+                         motivo_implausivel="Confirmacao automatica da declaracao em texto.")
```

## 19/12 21:50 · sessao 6b3a71c284b5 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir a leitura concorrente do desligamento e preservar o julgamento do fato pos-demissao | onde: app/ponto/portas/celula.py:1455

## 1. BLOQUEIA

### B1 — As duas portas podem decidir com o cadastro anterior ao desligamento

O gerador materializa todos os vínculos com seus colaboradores antes de percorrer os dias. A decisão posterior utiliza esses mesmos objetos, sem releitura sob trava do colaborador. `app/ponto/portas/celula.py:1450-1483`

**Contraexemplo concreto**

1. O gerador carrega um colaborador ativo, sem demissão, com vínculo iniciado no dia 15.
2. O DP efetiva retroativamente a demissão no dia 10.
3. O encerramento recusa fechar o vínculo iniciado no dia 15, pois produziria uma vigência impossível.
4. O gerador prossegue com a fotografia anterior e cria a célula do dia 16.

A sequência é admitida pelos caminhos de escrita em `app/ponto/portas/celula.py:1455-1490`, `app/colaboradores/services/desligamento.py:230-232` e `app/colaboradores/services/vinculo.py:650-669`.

O regenerador apresenta a mesma exposição. Mesmo quando adquire a trava do colaborador por existir cobrança viva, limpa somente o cache das cobranças. O objeto `ec.colaborador` continua sendo aquele recebido do chamador. A propagação de template é um chamador que carrega antecipadamente os colaboradores. `app/ponto/portas/celula.py:278-290,353` e `app/escala/services/cadastro_tipo.py:342-356`

O produtor automático está registrado na agenda. A ocorrência dessa intercalação em produção está [nao verificado]. `app/config/crons.py:467`

### B2 — Batida posterior à demissão perde o julgamento destinado ao DP

O leitor distingue expressamente pós-demissão sem batida apurável (`POS_DEMISSAO_CURA`) de pós-demissão com batida apurável (`POS_DEMISSAO_DP`). A segunda classe conserva a exigibilidade da falta de batida. `app/escala/services/leitor_celula.py:25-31,45-59`

**Contraexemplo concreto**

Colaborador ainda ativo registra uma entrada no dia 15, antes da efetivação retroativa da demissão no dia 10. Seu vínculo começa no dia 15 e permanece vigente pela recusa de encerramento. A célula desse dia ainda está ausente. Antes da O50, o gerador poderia constituí-la e permitir o julgamento do furo parcial. Depois da O50, ambas as portas vetam seu nascimento. `app/ponto/registro_batida.py:218-229`, `app/colaboradores/services/vinculo.py:883-891`, `app/ponto/portas/celula.py:353,1482`

O efeito é demonstrável pelos consumidores:

- O cartório avulso retorna imediatamente quando falta a célula. `app/ponto/services/cartorio.py:2427-2429`
- O cartório diário seleciona exclusivamente células existentes. `app/ponto/management/commands/processar_cartorio.py:51-68`
- A pauta de batida sem vínculo exclui desligados. `app/escala/services/previsto_cego.py:138-155`
- O selo anterior exige `FURO_PARCIAL` para a classe pós-demissão com batida apurável. `app/chamados/tests/test_o66_classe_c_memoria.py:296-304`

Perde-se a lavratura desse fato no caminho automático registrado em `app/config/crons.py:671`. A ocorrência nominal em produção e seu efeito monetário estão [nao verificado].

## 2. Censo dos escritores

| Caminho | Passagem pela O50 |
|---|---|
| Cron `gerar_celulas` | Ambas as portas. `app/ponto/management/commands/gerar_celulas.py:323,349` |
| Signals de vigência e âncora | Regenerador. `app/escala/signals.py:73,125` |
| Alteração de template | Regenerador e suplemento futuro. `app/escala/services/cadastro_tipo.py:354,372` |
| Vinculação, encerramento e alteração de cadastro | Regenerador e suplemento futuro. `app/colaboradores/services/vinculo.py:352-364,690,943,992` |
| Calendário de folgas, feriado e correção futura | Regenerador. `app/escala/folgas.py:231,308,408` e `app/ponto/services/cadastro_futuro.py:65,95` |
| Ajuste automático de escala | Regenerador. `app/escala/services/escala_auto_executor.py:107,147` |
| Correção pontual e competência exportada | Regenerador. `app/ponto/portas/celula.py:1312` e `app/ponto/portas/regen_exportada.py:279` |
| Resolver dia e curar resíduo BUG115 | Gerador. `app/ponto/services/veredito_celula.py:517` e `app/ponto/management/commands/curar_residuo_bug115.py:138` |
| Edição humana, troca e permuta | Por fora das duas portas. `app/ponto/portas/celula.py:764,916,1249` |
| Reversão de regeneração | Por fora. Pode restaurar `trabalha` e DNA anteriores. `app/ponto/portas/celula.py:1364-1382` |
| Lavratura, precedência e carimbo de insumos | Por fora. Escrevem sobre célula existente. `app/ponto/portas/celula.py:1751,1856,1871,1892` |

O ramo fora da vigência pode continuar reescrevendo células posteriores à demissão, conforme a exceção expressa de D4. `app/ponto/portas/celula.py:295-345`

## 3. FILA

### F1 — Contrato de data e estado possui semânticas diferentes

**Escritores identificados**

- Agendamento grava a data prevista, mantendo a situação anterior. `app/colaboradores/services/desligamento.py:191-205`
- Efetivação grava situação desligada e data da demissão. `app/colaboradores/services/desligamento.py:224-232`
- Reativação limpa a data e grava situação ativa. `app/colaboradores/services/desligamento.py:322-327`
- Afastamento e reversão de afastamento escrevem situação pela porta própria. `app/ponto/views.py:2565` e `app/ponto/management/commands/reverter_situacao_afastado.py:73`
- O cadastro pelo Django Admin é somente leitura. `app/colaboradores/admin.py:48`

**Leitores**

| Leitor | Significado utilizado |
|---|---|
| O50 e leitor da célula | Data inclusiva da saída efetivada. `app/ponto/portas/celula.py:140-147`, `app/escala/services/leitor_celula.py:45-65` |
| Executor agendado | Data prevista para consumação do ato. `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:34-45` |
| Folha e rescisão | Limite da janela e encaminhamento das verbas à rescisão. `app/folha/export.py:54-60,1442-1443`, `app/folha/services/rescisao.py:12-16` |
| Disponibilidade para substituição | Data programada que inviabiliza a cobertura solicitada. `app/ponto/utils.py:190-200` |
| API e emissão de cobranças | Estado efetivado. `app/api/views_core.py:392-395`, `app/ponto/services/cartorio.py:2076` |

**Contraexemplo:** ativo com demissão agendada para dia 30 continua autorizado a gerar dia 31 pela O50. Para uma janela terminada dia 31, `sai_pela_rescisao` já responde verdadeiro. `app/ponto/portas/celula.py:140-147`, `app/folha/export.py:54-60`

A data também pode ser uma string em memória. O veredito do desligamento entrega ISO, `_agendar` passa esse valor a `gravar`, que o atribui diretamente ao objeto. `_efetivar`, por sua vez, converte explicitamente para `date`. `app/colaboradores/services/desligamento.py:94,196-201,224`, `app/colaboradores/services/colaborador.py:134-136`

Se esse objeto agendado chegar à auxiliar sem releitura, a comparação `date <= str` falha antes da consulta ao juiz. Chamador em produção que faça essa passagem específica [nao verificado]. `app/ponto/portas/celula.py:143`

### F2 — Apuração continua derivando previsto pela vigência

**Contraexemplo:** desligado dia 10, vínculo cobrindo dia 12, escala de 480 minutos e célula ausente.

- O juiz do vínculo ainda encontra cobertura. `app/escala/alimentacao.py:296-298`
- `eh_dia_trabalho` e `marcos_do_dia` consultam a aritmética e o template quando falta célula. `app/escala/models.py:1242-1243,1282`
- O juiz do previsto pode responder 480 minutos, consumidos pelo motor. `app/escala/utils.py:2421-2436`, `app/ponto/motor_calculo_v2.py:1424-1427`
- O leitor lavrado responde `fora_vinculo`, com previsto e realizado zerados. `app/escala/services/leitor_celula.py:518-523`

No fechamento, os dias previstos ainda alimentam o motor pela escala, inclusive sem célula. `app/ponto/services/fechamento.py:966-977`

Há divergência demonstrável entre os insumos da apuração e a grade. Valor incorreto efetivamente exportado [nao verificado].

A retenção ordinária da folha já dispensa desligados. O informativo da rescisão termina na data da demissão. `app/folha/export.py:1386-1407,1442-1443`

### F3 — Correções de cadastro deixam de alcançar o passivo coberto

**Contraexemplo:** célula do dia 18 com DNA de 480 minutos, demissão dia 10 e vínculo ainda vigente. Uma correção do template para 360 minutos anteriormente alcançaria essa célula pelo regenerador. Agora retorna antes de montar o DNA. `app/escala/services/cadastro_tipo.py:342-356`, `app/ponto/portas/celula.py:353-377`

O desligamento retroativo que encerra normalmente a vigência conserva a cura das futuras pelo ramo fora da vigência. Entretanto, se outro vínculo recusado continuar cobrindo o dia, `_outro_vinculo_cobre` impede a neutralização da célula antiga. `app/colaboradores/services/vinculo.py:687-692`, `app/ponto/portas/celula.py:317-337`, `app/ponto/management/commands/gerar_celulas.py:285-287`

Existe ainda a exceção expressa de `rejulgar`. Uma célula posterior à demissão, existente e coberta, pode entrar em `_tocadas` pela saída do defeito de folgas e voltar ao cartório. `app/escala/folgas.py:251-260,308`, `app/ponto/portas/celula.py:403-412,550-564`

A preservação do passivo tem, portanto, o alcance delimitado por D4 e D5. Seu tratamento definitivo permanece pendente. `app/ponto/portas/celula.py:351-355`

### F4 — Contadores e consumidores do retorno

A contagem de `barrados` permanece anterior ao veto da demissão. O selo exige nove dias barrados entre 12 e 20, mesmo sem criação de células. `app/ponto/portas/celula.py:346-355`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:181-194`

O significado de `puladas` muda para células existentes posteriores à demissão. Uma célula editada no dia 12 anteriormente incrementava `puladas`; agora sai antes desse contador. `app/ponto/portas/celula.py:1482,1493-1495`

O consumidor identificado dessa contagem é a saída do comando. `app/ponto/management/commands/gerar_celulas.py:349-357`

A regeneração explícita em exportada também pode planejar um dia coberto, receber zero alterações e prosseguir com recálculo e retrato. `app/ponto/portas/regen_exportada.py:246-292`

Efeito monetário indevido desse retorno em exportada [nao verificado].

### F5 — Selos com cobertura insuficiente

O teste anterior `test_MORDE_desligado_sai_pela_data_do_vinculo_nao_pela_situacao` perdeu poder discriminatório. Ele estabelece `data_fim == data_demissao`. A guarda O50 pode mascarar uma regressão na guarda de vigência posterior, mantendo o teste verde. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72`

Os casos novos de readmissão usam a mesma instância atualizada pela reativação. O teste de passivo também parte de um cadastro já desligado. Nenhum desses casos exercita a intercalação de B1 ou o fato de B2. `app/ponto/tests/test_o50_celula_apos_desligamento.py:90-113,135-141`

## 4. Ordem dos atos

| Ato | Ordem conferida |
|---|---|
| Desligamento imediato | Relê o dono sob trava, grava situação e data, encerra vínculos. `app/colaboradores/services/desligamento.py:158-184,230-232` |
| Desligamento agendado | Executor relê o dono e consuma a intenção vencida pelo mesmo caminho. `app/colaboradores/services/desligamento.py:159-169` |
| Suplemento do encerramento | Atualiza a vigência, consulta novamente os vínculos e regenera. `app/colaboradores/services/vinculo.py:669,687-692` |
| Reativação | Atribui ativo e data nula na própria instância, salva pela porta exclusiva. `app/colaboradores/services/desligamento.py:322-327`, `app/colaboradores/services/colaborador.py:184-200` |
| Revinculação posterior | A tela consulta novamente o colaborador e o executor cria o vínculo. `app/colaboradores/views.py:441,478`, `app/colaboradores/services/vinculo.py:317-329` |

Os caminhos sequenciais acima apresentam a ordem correta. A garantia universal de atualização em memória falha na intercalação demonstrada em B1. `app/ponto/portas/celula.py:353,1455-1483`

## 5. RED e mutantes

O placar fornecido registra controle verde, RED com 22 falhas e seis mutantes mortos. A volta c3 registra `20950` testes, zero vermelhos e ruff zero. `x_4_placar.txt:2-9`, `x_5_volta.txt:1` [nao verificado]

| Prova | Conferência do motivo |
|---|---|
| RED | Seis falhas a/b/c, compatíveis com nascimento indevido nas duas portas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:75-88` |
| M1 | Três falhas a/b/c e oito do passivo no regenerador. Motivo compatível. `app/ponto/tests/test_o50_celula_apos_desligamento.py:75-113` |
| M2 | Três falhas a/b/c, dois enriquecimentos do passivo e falha do lote. Motivo compatível. `app/ponto/tests/test_o50_celula_apos_desligamento.py:75-113,166-179` |
| M3 | A perda do dia 10 é cobrada pela igualdade das datas. Os dois erros do noturno são compatíveis com o `.get()` da célula ausente. `app/ponto/tests/test_o50_celula_apos_desligamento.py:86,159` |
| M4 | As duas falhas comportamentais são compatíveis com a exigência de geração sem data de demissão. Os cinco erros adicionais exigem conferência do traceback. `app/ponto/tests/test_o50_celula_apos_desligamento.py:127-131` |
| M5 | Duas falhas compatíveis com o aviso agendado ainda ativo. `app/ponto/tests/test_o50_celula_apos_desligamento.py:121-125` |
| M6 | Dez falhas concentradas na comparação integral do passivo. Motivo compatível. `app/ponto/tests/test_o50_celula_apos_desligamento.py:90-113` |

Os tracebacks individuais e a repetição dos mutantes na c3 estão [nao verificado].

A cura c3 inclui a função real na lista do carregador AST, preservando sua execução. `app/ponto/tests/test_cadastro_futuro_c5.py:71-73,89-113`

### Selos anteriores

- Fora da vigência, continua exigida a neutralização da célula existente. `app/escala/tests/test_selo_celula_alem_do_vinculo.py:70-102`
- D1 da bateria de desligados prepara a célula antes do desligamento. D2/D3 verificam ausência com vínculo encerrado. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:753-778`
- O selo de retenção cria diretamente a célula posterior à saída, conservando sua capacidade de testar o leitor. `app/folha/tests/test_lei_desligado_nao_trava.py:73-77`
- O selo da classe pós-demissão conserva sua fixture de passivo existente. `app/chamados/tests/test_o66_classe_c_memoria.py:279-304`

## 6. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | A auxiliar consulta a autoridade registrada de desligamento. `app/ponto/portas/celula.py:140-147`, `app/core/juizes.py:283` |
| Derivação paralela | F2, pela divergência entre previsto aritmético e grade lavrada. |
| Ordem de trava | B1, pela leitura anterior à trava sem atualização do colaborador. |
| Import circular | A importação nova ocorre dentro da auxiliar. `app/ponto/portas/celula.py:145` |
| Consulta por dia no laço | O gerador carrega o colaborador em lote e o juiz usa o mapa em memória. `app/ponto/portas/celula.py:1450,1470-1483`, `app/colaboradores/services/desligamento.py:36-41` |
| Selo sem mordida | F5, pela sobreposição entre o fim do vínculo e o corte da demissão. |
| Órfão | A marcação de cobranças continua ligada às reescritas efetivas. O fato sem célula de B2 fica sem julgamento. `app/ponto/portas/celula.py:388`, `app/ponto/services/cartorio.py:2427-2429` |

**Conclusão:** a volta certifica os selos executados. Permanecem os dois bloqueios identificados por leitura dos caminhos de produção e as cinco filas acima. A ocorrência nominal, frequência e impacto financeiro em produção estão [nao verificado].

Nenhum arquivo foi criado, editado ou apagado. A correspondência Git da cópia com o hash informado está [nao verificado]. O hash certificado consta do dado fornecido em `x_5_volta.txt:1`.

## 19/12 21:49 · sessao 9dadaec63f3d · BO-ROTULO-FILA-DO-VERIF-C6 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar controle e mutantes M2/M3/M4 | onde: app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:39

- **D1:** `pode_agir` determina a presença do bloco da pergunta e a exigência do texto `Visualizacao — restrito a Supervisão.` (`test_reabrir_recusado_nao_mostra_o_fio.py:141`, `modal_fio.html:125`, `modal_fio.html:723`).
- **D2:** Preservados os asserts do ticket, toast e três textos do titular para ambos os gestores (`test_reabrir_recusado_nao_mostra_o_fio.py:146`, `:152`, `:158`).
- **D3:** Achado adicional corrigido. A fixture gravava a resposta diretamente, sem a nota que o POST real registra e que permite ler a resposta fora do bloco de ação. Acrescentei essa nota pela porta existente (`disputa_emissao.py:1778`, `modal_fio.html:503`, `test_reabrir_recusado_nao_mostra_o_fio.py:39`). O POST válido de ambos os gestores segue o mesmo caminho de reabertura e resposta HX ou nativa (`views.py:1443`, `:1453`, `:1479`, `:1520`). Os demais asserts são compatíveis por leitura estática. Execução [nao verificado].
- **D4:** Diff restrito a `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:13`.

`python3 -m py_compile` e `git diff --check` retornaram 0. Suite e execução dos mutantes [nao verificado]. [nao verificado]

### Diff entregue

```text
diff --git a/app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py b/app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py
--- a/app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py
+++ b/app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py
@@ -12,2 +12,3 @@
 from chamados.models import ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, PerguntaDisputa
+from chamados.services.nota import anexar_ocorrencia
 from chamados.tests._fixture_rota_b import TelaRotaB, relogio_rota_b
@@ -36,1 +37,6 @@
         self.perg.save(update_fields=['pergunta', 'tipo_resposta', 'resposta_colab'])
+        # O POST real da resposta deixa a pergunta e a resposta na trilha do fio.
+        anexar_ocorrencia(
+            self.ch, f'[Resposta automatica - disputa]\nPergunta: {self.PERGUNTA}\nResposta: {self.RESPOSTA}',
+            tipo='resposta_pergunta', autor_tipo='colaborador',
+        )
@@ -135,1 +141,1 @@
-    def _confere_fio_na_recusa_de_formulario(self, *, hx):
+    def _confere_fio_na_recusa_de_formulario(self, *, hx, pode_agir):
@@ -141,1 +147,5 @@
-            self.assertContains(resposta, f'id="fio-pergunta-{self.perg.pk}"')
+            if pode_agir:
+                self.assertContains(resposta, f'id="fio-pergunta-{self.perg.pk}"')
+            else:
+                self.assertNotContains(resposta, f'id="fio-pergunta-{self.perg.pk}"')
+                self.assertContains(resposta, 'Visualizacao — restrito a Supervisão.')
@@ -163,1 +173,1 @@
-                self._confere_fio_na_recusa_de_formulario(hx=hx)
+                self._confere_fio_na_recusa_de_formulario(hx=hx, pode_agir=pode_agir)
```

### M4

```diff
diff --git a/app/templates/chamados/partials/modal_fio.html b/app/templates/chamados/partials/modal_fio.html
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -125 +125 @@
-  {% if chamado.disputa_obj and pode_agir_map|get_dict:chamado.pk %}
+  {% if chamado.disputa_obj %}
```

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`.

**Assert que deve matar M4:** `assertNotContains` do identificador `fio-pergunta-<pk>`, no subteste HX `gerir_c6` (`test_reabrir_recusado_nao_mostra_o_fio.py:150`). RED efetivo [nao verificado].

## 19/12 21:25 · sessao 6a22664995c9 · ROTULO-APLICADA-SEM-BATIDA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/chamados/services/desenlace.py:71

[Diff completo da volta 2](/tmp/tmp.yYs4gzAVMi/rotulo-aplicada-sem-batida-volta2.patch) [nao verificado]

## Decisões implementadas

- **D1.** Frase única de falta de prova, inclusive quando acompanhada de recusa ou validação sem gravação. `app/chamados/services/desenlace.py:70-89`, `app/chamados/services/explicador.py:128`.
- **D2.** O modal exibe dia, pergunta e motivo dos itens encerrados sem prova ou com recusa, em tom neutro e sem botão. `app/templates/chamados/partials/modal_fio.html:480-487`.
- **D3.** Disputa vazia apresenta “Nenhuma pergunta nesta disputa.” com a ação de fechamento existente. `app/chamados/services/desenlace.py:91-93`.
- **D4.** O produtor continua consumindo o juiz existente e a testemunha de aplicação. `app/chamados/services/explicador.py:122-137`.
- **D5.** Testes com relógio congelado, produtor real e renderização do modal. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:82-98,206-305`.

As expectativas anteriores foram ajustadas às novas frases, preservando as asserções de prova, recusa e consultas. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:110-204`, `app/chamados/tests/test_desenlace.py:40-45`.

## RED previsto

Referências em `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py`.

| Teste | Linha | Falha esperada sem a regra | [nao verificado]
|---|---:|---|
| `test_RED_motivo_retratado_nao_nega_batida_viva_da_pergunta` | 206 | Resumo nega a batida vinculada que permaneceu viva |
| `test_RED_modal_mostra_motivo_da_celula_e_recusa_e_oculta_prova` | 232 | Motivos encerrados ausentes do HTML |
| `test_RED_modal_mostra_item_legado_sem_chave_prova` | 253 | Item legado oculto |
| `test_RED_escolha_confirmada_sem_prova_com_motivo_no_modal` | 267 | Motivo e frase incorretos ou ocultos |
| `test_MORDE_lampada_espelho_prova_batida_vinculada` | 284 | `prova_batida=False` sob M7 |
| `test_RED_disputa_sem_perguntas_nao_afirma_gravacao` | 301 | Resumo afirma gravação |

O caso B1 semeia a batida vinculada e executa a porta real `remover_motivo`. O teste da lâmpada exercita o ramo existente do juiz. Suas execuções estão pendentes de certificação pelo Code. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:206-230,284-299`.

## Mutantes da volta 2

**M5 — Restaurar a afirmação de ausência de batida.** Deve falhar o teste da batida viva após retratação do motivo, linha 206. [nao verificado]

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -71,1 +71,1 @@
-            _parte_sem_prova = '%d sem prova de batida desta resposta (motivo por pergunta abaixo)' % _sem_prova
+            _parte_sem_prova = '%d sem batida desta resposta (motivo por pergunta abaixo)' % _sem_prova
```

**M6 — Ocultar novamente todos os itens resolvidos.** Devem falhar os testes de modal das linhas 232, 253 e 267. [nao verificado]

```diff
diff --git a/app/templates/chamados/partials/modal_fio.html b/app/templates/chamados/partials/modal_fio.html
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -480,1 +480,1 @@
-          {% for it in chamado.explicacao.itens %}{% if it.estado != 'resolvida' or not it.prova_batida or it.gravou == False %}
+          {% for it in chamado.explicacao.itens %}{% if it.estado != 'resolvida' %}
```

**M7 — Retirar a prova por lâmpada.** Deve falhar o teste da linha 284. [nao verificado]

```diff
diff --git a/app/chamados/juizes.py b/app/chamados/juizes.py
--- a/app/chamados/juizes.py
+++ b/app/chamados/juizes.py
@@ -752,1 +752,1 @@
-RAMOS_COM_BATIDA = frozenset({'slot', 'slot_vinculada', 'lampada_espelho'})
+RAMOS_COM_BATIDA = frozenset({'slot', 'slot_vinculada'})
```

**M8 — Restaurar a afirmação de gravação para disputa vazia.** Deve falhar o teste da linha 301. [nao verificado]

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -92,1 +92,1 @@
-                    'estado': 'Tudo validado e gravado.' if _itens else 'Nenhuma pergunta nesta disputa.',
+                    'estado': 'Tudo validado e gravado.',
```

## Mutantes da volta 1

Os blocos originais de M1–M4 não vieram no anexo. Sua aplicabilidade literal está [nao verificado]. Os sítios de M1 e M4 continuam presentes. M2 e M3 precisam acompanhar a renomeação de `_outras` para `_sem_prova`. Seguem as quatro reconstruções conforme os mecanismos descritos no laudo.

**M1 — Considerar todo veredito verdadeiro como prova.** Deve falhar `test_RED_celula_absolveu_sem_batida_e_outra_via`, linha 110.

```diff
diff --git a/app/chamados/services/explicador.py b/app/chamados/services/explicador.py
--- a/app/chamados/services/explicador.py
+++ b/app/chamados/services/explicador.py
@@ -124,1 +124,1 @@
-        prova_batida = ramo in RAMOS_COM_BATIDA
+        prova_batida = ramo in RAMOS_COM_BATIDA or veredito
```

**M2 — Suprimir a contagem sem prova.** Deve falhar `test_RED_uma_batida_e_uma_outra_via`, linha 120.

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -70,1 +70,1 @@
-            _sem_prova = sum(1 for i in _itens if i.get('gravou') is not False and not i.get('prova_batida'))
+            _sem_prova = 0
```

**M3 — Contabilizar novamente os itens com `gravou=False`.** Devem falhar `test_RED_recusa_e_outra_via_contam_uma_vez_cada` e `test_RED_validada_sem_gravar_e_outra_via`, linhas 151 e 164.

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -70,1 +70,1 @@
-            _sem_prova = sum(1 for i in _itens if i.get('gravou') is not False and not i.get('prova_batida'))
+            _sem_prova = sum(1 for i in _itens if not i.get('prova_batida'))
```

**M4 — Restaurar `aplicada` pelo mero carimbo.** Deve falhar `test_RED_testemunha_diz_carimbada_mesmo_sem_batida`, linha 200. [nao verificado]

```diff
diff --git a/app/chamados/services/materializacao.py b/app/chamados/services/materializacao.py
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -975,1 +975,1 @@
-        return {'estado': 'carimbada', 'detalhe': ''}
+        return {'estado': 'aplicada', 'detalhe': ''} [nao verificado]
```

## Conferências

- `python3 -m py_compile` retornou 0 para os cinco arquivos Python nomeados no brief, com bytecode direcionado ao diretório temporário.
- `git diff --check` retornou 0.
- Os oito blocos acima passaram individualmente em `git apply --check --recount --unidiff-zero`.
- O selo do modal mede consultas, com teto de 1238. A alteração lê somente chaves dos dicionários existentes. Delta estático de consultas igual a zero. Medição executada [nao verificado]. `app/chamados/tests/test_selo_teto_modal.py:81-97,155-163,187`, `app/templates/chamados/partials/modal_fio.html:480-487`.
- RED, morte dos mutantes, renderização executada e suite [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/desenlace.py e explicador.py, testemunha=chamados/juizes.py::_decisao_materializacao_de_fato, RED=app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py, quem-mais-le=modal_fio.html, juizes novos=0, padrao=Single Source of Truth

## 19/12 21:21 · sessao b447efa191fd · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e reencaminhar M6 e M11 quando houver vaga elegivel | onde: bin/trava_teste.sh:35-42, app/docs/CORTES.md:830

## DIVERGENCIAS — 0

Nenhuma falsidade ou violacao de lei demonstrada. O aval respeita a precedencia da ORDEM VIVA ao proibir alteracoes nela e preserva a obrigatoriedade dos mutantes (x_1, PROIBIDO; `app/docs/CORTES.md:747,830`).

## NOTAS

### 1. Conferencia dos fatos

| Afirmacao do aval | Conferencia |
|---|---|
| Verificador ainda fechado | Confere. Diretorio contendo apenas `q.md` de 16:44 (x_2). |
| Espera pelo recorte | Confere. `lanca.sh` espera as tres filas, monta o placar e julga o recorte antes de chamar o Codex (x_2). |
| Dois jobs esperando a trava | Confere no retrato fornecido. M6 e M11 correspondem aos processos da trava 423029 e 1608133. O titular informado e 2596532, da PISTA-PESO (x_2). |
| Esperas de 52 e 11 minutos | Confere por arredondamento. As idades de 54:22 e 13:04 as 21:18:12 correspondem a aproximadamente 52 e 11 minutos as 21:16 (x_2). |
| Transbordo pela linha 606 | Confere. A mensagem literal dos dois logs coincide com `bin/suite.sh:606`. A rota prossegue para a trava em `bin/suite.sh:821-827,886-896`. |
| SEM-TRANSBORDO ainda sem cura | O transbordo continua demonstrado (x_2; `bin/suite.sh:606`). Estado individual da obra SEM-TRANSBORDO-VM-V4-1912-2045 [nao verificado]. |
| Volta verde desde 17:59 | Confere. `rc=0`, 21.042 testes, zero vermelhos, zero fora da catraca e ruff=0, as 17:59:45 (x_2). | [nao verificado]
| DIA depende da INTERVALO | Confere. A DIA pode construir em arquivos que a INTERVALO nao toca, ficando o restante e o pouso dependentes dela (x_3; `app/docs/CORTES.md:845`). |

O historico completo de abertura do verificador antes da medicao permanece [nao verificado].

### 2. Compatibilidade com leis e cortes

- **L-074:** preservada. O novo pedido passa pela rota normal da suite, mantendo a trava da VM e o rc do processo (`app/docs/LEIS.md:103`; `bin/suite.sh:827,886-896,937-943`).
- **LEI-AKITA 6 e 9:** o desbloqueio operacional cabe no escopo literal do aval (`CLAUDE.md:24-32`; x_1, OBJETIVO e PROIBIDO).
- **PECA-E-PISTA:** as regras 2 e 3 tratam da inteira de pre-opus e de obra nova. A regra 4 trata de volta superada. O presente aval traz autorizacao expressa para reencaminhar suites em espera da volta vigente (x_1; x_4; `app/docs/PROMPTS.md:3906`; `.claude/skills/paradas-e-avais/SKILL.md:52-53`).
- **ORDEM VIVA:** vaga elegivel exige respeitar a precedencia de SELOS-LENTOS, B3-SOLTA, ESMERIL e PISTA-PESO quando tiverem passo andavel. INTERVALO permanece primeira na raia de produto (`app/docs/CORTES.md:830`; `app/docs/BACKLOG.md:8-9,2024`). A disponibilidade atual desses passos [nao verificado].
- **MUTANTE-SO-NO-FIM:** o PROXIMO apresenta f20d na cadeia que segue para DIFF, inteira e opus final, coerente com o corte de 17/12 (x_2; `app/docs/CORTES.md:747`).
- **REAPONTA-SEM-PAR:** a omissao e pertinente ao objeto deste aval. O corte anterior trata da retirada da dependencia da PAR (`app/docs/CORTES.md:740`).

### 3. Encerramento e novo pedido

**Distincao entre espera e execucao**

- Espera: `flock -w` antes de adquirir a trava. Esgotado o prazo, devolve 75 (`bin/trava_teste.sh:35-39`).
- Execucao: depois do flock, publica o titular em `.quem` e chama o comando (`bin/trava_teste.sh:40-42`). O modo `--na-vez` confere a arvore antes de executar os testes (`bin/suite.sh:161-174`).

A presenca de `--na-vez` no argv da trava, isoladamente, e insuficiente para provar que a suite comecou. A confirmacao da espera precisa ocorrer imediatamente antes do encerramento, incluindo o grupo de processos criado por `setsid` (x_2, comum.sh e processos; `bin/suite.sh:898-924`).

**Preservacao do veredito e do universo**

O `na_pista` espera o processo, captura `RC=$?` e exige o marcador final `OK` ou `FAILED`. Sem esse marcador, espera 30 segundos e repete a mesma chamada, ate 40 tentativas (x_2, comum.sh).

Encerrar uma tentativa comprovadamente em espera preserva o mesmo caso para o novo pedido. O placar final enumera os 20 casos explicitamente, espera rc 0 para controle e rc 1 para os demais. Resultado ausente entra em `ruim`, impedindo o verde (x_2, lanca.sh). [nao verificado]

A implementacao da gravacao individual dos `.v` no `fila.sh` [nao verificado].

RED2 deve ser preservado. O `ROTA FOTO` registrado em x_2 corresponde a um pedido ja aceito pela pista (`bin/suite.sh:670-679`).

**Se a vaga desaparecer durante o reenvio**

A rota mede novamente as pistas. Pode encontrar outra vaga, aceitar uma fila com estimativa dentro do limite ou retornar a espera da VM (`bin/suite.sh:514-547,595-606,821-827`). Os selos contemplam esses caminhos (`bin/tests/test_suite_rota_pista.sh:654-663`; `bin/tests/test_suite_pista_c16.sh:212-229`).

Existe uma janela entre medir e pedir. A vaga imediata exige menos de dois jobs entre rodando e fila, mas a medicao e o pedido sao operacoes distintas (`bin/suite.sh:505-516,669`). A reserva atomica dessa vaga [nao verificado].

Na medicao fornecida, nenhuma pista possui vaga imediata: pista3 tem 2 rodando e 19 na fila, pista tem 2 rodando e 4 na fila (x_2, estados das pistas). Portanto, naquele instante, aplica-se a condicao **“sem vaga, ficam onde estao”** de x_1.

### 4. PRONTO

Cumprivel, condicionado aos resultados e a disponibilidade das vagas:

- `recorte_f20d/r.rc` e produzido apos a colheita dos 20 casos (x_2, lanca.sh).
- `verif_f20d/r.rc` e produzido pela cadeia subsequente. Se o recorte ou a volta falharem, recebe rc 3 com `nao aberto`. Com ambos no esperado, a chamada do Codex ainda pode aguardar admissao (x_2, lanca.sh).
- O PROXIMO deve registrar agora a dependencia pelo recorte e avancar conforme os resultados forem colhidos (x_2, PROXIMO e lanca.sh).

A conclusao verde efetiva do recorte e do verificador permanece [nao verificado]. A identidade Git da copia tambem permanece [nao verificado], pois o diretorio fornecido nao possui metadados Git acessiveis. [nao verificado]

## 19/12 21:20 · sessao 9097750d0c39 · VINCULO-DE-HOJE-FORA-DO-CENSO · sonda · origem=Code

RESUMO: verde | proximo: encerrar leitura | onde: saida da sonda [nao verificado]

1. `entregue=False trancada=False` — 7 empresas (saída da sonda).
2. Entregues sem tranca — nenhuma listada. Criações, exclusões, alterações e divergências entre velho e novo — [nao verificado].
3. Linhas do estoque cuja atualização seria bloqueada — [nao verificado].

_5285 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
