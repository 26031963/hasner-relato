# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 16:32** · publicado em **20/12/2026 16:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 16:32 · sessao cec41b2e8718 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as cadeias de escrita e confrontar a ordem com as portas de cadastro | onde: app/ponto/portas/regen_exportada.py:271, app/ponto/portas/celula.py:267

# MAPA-TRAVAS — etapa LEITURA

Hash informado: `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`. Identidade do checkout com o hash [nao verificado].

**Conclusão parcial:** existe uma ordem explícita para as entidades de atendimento e existem caminhos que precedem essa ordem com Empresa. Há também escritores de CelulaDia que escrevem antes de chamar o fechamento, o qual pode adquirir Empresa e Colaborador na mesma transação. A ordem global envolvendo todas as entidades ainda não está demonstrada. (`app/chamados/models.py:3239`, `app/folha/export.py:599`, `app/ponto/portas/regen_exportada.py:271`, `app/ponto/services/fechamento.py:1127`).

## 1. Referências comuns de trava

As abreviações abaixo representam entidades e seus respectivos pontos de aquisição.

| Entidade | Aquisição |
|---|---|
| Empresa (E) | `select_for_update(no_key=True)`, `app/folha/export.py:611` |
| Colaborador (C) | `select_for_update(no_key=True)`, PK crescente, `app/chamados/models.py:3304` |
| DisputaSupervisao (D) | `select_for_update`, PK crescente, `app/chamados/models.py:3315` |
| ChamadoColaborador (CH) | `select_for_update`, PK crescente, `app/chamados/models.py:3331` |
| PerguntaDisputa (P) | `select_for_update(of=('self',))`, PK crescente, `app/chamados/models.py:3338` |
| CelulaDia (CD) | Trava explícita em `app/ponto/portas/celula.py:737`, `:886`, `:1180`. Também por escrita em `:356`, `:1365`, `:1481`, `:1564`, `:1873` |
| FechamentoMensal (FM) | Trava explícita em `app/ponto/portas/regen_exportada.py:152`, `app/ponto/services/fechamento.py:1192`. Escritas em `:1385`, `:1405`, `:1630`, `:1651`, `:1666`, `:1674`, `:1695`, `:1811`, `:2069` |
| Ausencia (A) | `select_for_update(of=('self',))` em `app/ponto/services/ausencia.py:139`, `:541`, `app/ponto/portas/celula.py:876` |
| ContadorPauta (CP) | `select_for_update` em `app/pautas/services.py:375`, UPDATE em `:392` |

### Chaves estrangeiras relevantes

O código contém as relações abaixo. O modo, momento e ordem efetiva das aquisições implícitas por constraint no banco de produção são [nao verificado].

| Escrita | Pais referenciados |
|---|---|
| CelulaDia | Colaborador, EscalaColaborador, Ausencia. `app/escala/models.py:1839`, `:1850`, `:1956` |
| Batida | Colaborador, Posto efetivo, PerguntaDisputa. `app/ponto/models.py:27`, `:94`, `:43` |
| CartaPermuta | Dois colaboradores. `app/ponto/models.py:938`, `:939` |
| FechamentoMensal | Colaborador. `app/ponto/models.py:410` |
| Ausencia | Colaborador. `app/ponto/models.py:748` |
| DecisaoHE | Colaborador. `app/ponto/models.py:1352` |
| FuroDiario | Colaborador. `app/escala/models.py:2044` |

A aquisição explícita de Empresa e Colaborador usa `no_key=True`. A existência de uma FK, por si, é insuficiente como prova de uma trava conflitante com essas aquisições. (`app/folha/export.py:611`, `app/chamados/models.py:3304`; comportamento concreto das constraints [nao verificado]).

## 2. Tabela de escritores

As sequências representam as aquisições identificadas dentro da porta e das chamadas examinadas. Travas herdadas de chamadores externos e cascatas ainda pendentes estão marcadas como [nao verificado].

### 2.1. Célula, regeneração e permuta

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `regenerar_celulas_vinculo` | Com cobrança viva: E → C → CD (INSERT/UPDATE) → eventual CH pela marcação de órfã. Sem cobrança detectada inicialmente: CD, com eventual aquisição posterior de C/CH. `app/ponto/portas/celula.py:267-282`, `:345`, `:356`, `app/ponto/management/commands/gerar_celulas.py:264`, `app/chamados/services/contexto.py:98`, `app/chamados/models.py:529` | `celula.py:267` | Parcial. Relê células e limpa cache das cobranças. Vínculo recebido continua alimentando DNA. `celula.py:280-285`, `:343` | Julgamento dentro do atomic em ramo de cobrança. Pedido financeiro durável e reavaliação por `on_commit`. `celula.py:373`, `:405`, `:626` | Vigência declarada, competência exportada, origem gerada. `celula.py:175`, `:247`, `:349` | Cadastro humano e serviço. `celula.py:146-158` |
| `invalidar_mensal_da_frota` | Travas do corpo executado no `yield` → FM por UPDATE. `celula.py:125-132`, `app/ponto/services/fechamento.py:2069` | `celula.py:125` | Parcial. Confere competência guardada no término. `celula.py:127-132` | Inválida dentro do atomic. `celula.py:132` | Competência guardada. `celula.py:131` | Serviço |
| `regenerar_celulas_dia` | Mesma sequência de regenerar vínculo. `celula.py:1297` | `celula.py:267` | Parcial, mesma porta | Mesmos efeitos da regeneração | Mesmas guardas, intervalo de um dia | Pessoa/serviço |
| `editar_dia` | C → CD explícita → INSERT/UPDATE → eventual CH. `celula.py:728`, `:737`, `:749`, `:758`, `:778`, `app/chamados/models.py:529` | `celula.py:726` | Parcial. Vínculo carregado sob C, salvo quando fornecido pelo chamador. Empresa e exportação consultadas antes. `celula.py:706-730` | Efeitos posteriores pela cadeia de `_o_chao_do_dia_mudou`, `celula.py:626`; rabo adiado em ato composto `:791-810` | Autor, motivo, competência, vínculo, igualdade e `so_se_folga`. `celula.py:700-741` | Pessoa |
| `trocar_plantao` | C por PK → A por PK → CD por colaborador/data → edição reentrante → eventual CH. `celula.py:872`, `:876-889`, `:900-908` | `celula.py:862` | Sim para cartas e seus donos, parcial para o conjunto do cadastro. `celula.py:877-885` | `on_commit` do par. `celula.py:810`, `:930` | Duas cartas, donos conferidos, documentos, rejeição, guardas da edição. `celula.py:863-905` | Pessoa |
| `permutar_plantoes` | Dois C por PK → quatro CartaPermuta por PK → quatro CD por colaborador/data → duas trocas reentrantes. `celula.py:1160`, `:1162`, `:1180`, `:1230` | `celula.py:1150` | Sim para colaboradores e cartas. Consulta vínculo e ausências na conferência. `celula.py:1182`, `:1203`, `:1215` | `on_commit` do conjunto. `celula.py:1247` | Permissão, papéis, contraparte, documento, CNPJ, barreiras e repetição. `celula.py:1148-1227` | Pessoa |
| `reverter_regeneracao_dia` | CD por UPDATE condicional → possíveis escritas de julgamento → evento. `celula.py:1365`, `:1373`, `:1377` | `celula.py:1354` | Parcial. Predicado do UPDATE revalida DNA, origem e regenerações. Competência e DNA anterior são inicialmente lidos antes. `celula.py:1339-1367` | Evento no atomic. Rabo após atomic local. `celula.py:1373`, `:1393` | Compare-and-set pelo WHERE, competência exportada. `celula.py:1343`, `:1364` | Pessoa/serviço |
| `gerar_celulas_periodo` | CD INSERT/UPDATE em laço → agendamento financeiro. `celula.py:1468`, `:1481`, `:1496` | Decorador `celula.py:1414` | Não. Vínculos e células carregados por lote, sem trava anterior. `celula.py:1434-1452` | Mensal por `on_commit` via `:1409`, `app/ponto/services/fechamento.py:2277` | Vigência, origem e DNA nulo. `celula.py:1457-1488` | Cron, declarado em `celula.py:1486` |
| `salvar_e_emitir` | CD por UPDATE → INSERT EventoCelula → agendamento financeiro. `celula.py:1564-1578` | `celula.py:1563` | Não. Recebe instância e campos prontos | Evento no mesmo atomic, mensal por `on_commit`. `celula.py:1565-1578` | Campos que acordam o consumidor, agrupamento e supressões financeiras. `celula.py:1562-1577` | Serviço |
| `lavrar_veredito` | CD via `salvar_e_emitir`. `celula.py:1696`, `:1711`, `:1725` | Escrita em `celula.py:1563` | Não dentro da porta. Usa veredito e ata da instância. `celula.py:1664-1691` | Outbox condicional. `celula.py:1565` | Precedência humana e igualdade. `celula.py:1691-1725` | Cartório/pessoa |
| `desfazer_julgamento_da_futura` | CD via `salvar_e_emitir`. `celula.py:1805` | `celula.py:1790` | Não, recebe célula e examina seus campos. `celula.py:1780-1791` | Outbox e eventual mensal. `celula.py:1805`, `:1565-1578` | Dia futuro, preservação de decisão humana e trilha obrigatória. `celula.py:1780-1812` | Serviço de regeneração |
| `carimbar` | CD por UPDATE, possível FK de Ausencia e EventoCelula. `celula.py:1827-1837` | `celula.py:1563` | Não, recebe insumos e instância | Outbox quando campos lavrados acordam consumidor. `celula.py:1562-1566` | Igualdade dos insumos. `celula.py:1827` | Cartório |
| `carimbar_precedencia` | CD por UPDATE → EventoCelula. `celula.py:1852` | `celula.py:1563` | Não. Usa ata recebida na instância. `celula.py:1847-1851` | Outbox. `celula.py:1565` | Igualdade da precedência | Serviço |
| `carimbar_insumos_em_lote` | CD por `bulk_update`, FK A possível. `celula.py:1873` | Sem atomic explícito na porta | Não | [nao verificado] | Igualdade dos insumos. `celula.py:1866` | Backfill, `celula.py:1857` |
| `gravar_furos` | FuroDiario por `update_or_create` e DELETE, FK C possível. `celula.py:1894`, `:1904` | `celula.py:1892` | Não. Projeção pronta do chamador. `celula.py:1877-1891` | [nao verificado] | Recorte das linhas vivas | Cron e pós-vínculo, `celula.py:1885` |
| `emitir_evento_celula` | INSERT EventoCelula. IDs inteiros, sem FK de célula/colaborador. `celula.py:1514`, `app/escala/models.py:2019-2021` | Herdado, `celula.py:1504` | Não | Outbox durável | Atomic declarado a cargo do chamador | Serviço |
| `baixar_pedido_recalculo` | UPDATE EventoCelula. `celula.py:1522` | Herdado, `celula.py:1517` | Não | Baixa da etapa financeira | Instante obrigatório | Serviço |
| `agendar_mensal_das_celulas` | No consumidor: E → C → fechamento. `celula.py:1409`, `app/ponto/services/fechamento.py:2323-2326` | Atomic do consumidor | Sim para dono e empresa no consumidor. `fechamento.py:2322-2330` | `on_commit`, `fechamento.py:2277` | Serialização e releitura | Serviço |
| `carta_permuta.registrar` | INSERT CartaPermuta, FKs dos dois C. `app/ponto/portas/carta_permuta.py:34`, `app/ponto/models.py:938-939` | `carta_permuta.py:33` | Não | Gravação do documento dentro do ato, limpeza em exceção. `carta_permuta.py:30-42` | Autor, papel e trilha | Pessoa |
| `carta_permuta.decidir` | CartaPermuta explícita → UPDATE. `carta_permuta.py:64`, `:72` | Decorador `:46` | Sim para carta | Trilha na transação | Permissão, motivo e estado aguardando decisão | Pessoa |

`VinculoEscala` corresponde nesta parte ao modelo `EscalaColaborador`. A relação de C com esse modelo está em `app/escala/models.py:1008`. Escrita direta desse vínculo pelas portas acima [nao verificado].

### 2.2. HE e competência exportada

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `he.decidir_he` | C → DecisaoHE explícita quando existente → INSERT/UPDATE. `app/ponto/portas/he.py:167`, `:215`, `:66`, `:84` | `he.py:177` | Parcial. Relê decisão, minutos são foto fornecida. `he.py:178-215` | Mensal por `on_commit`, `he.py:250`, `app/ponto/services/fechamento.py:2279` | Permissão, motivo, minutos, decisão vigente | Pessoa |
| `he.recusar_em_lote` | C → DecisaoHE a cada chamada de `decidir_he`. `he.py:281` | Atomic de cada dia, `he.py:177` | Parcial | Mensal por evento de cada decisão | Guardas do ato individual | Pessoa |
| `he.recusar_ponta_pequena` | E condicional → C → DecisaoHE. `he.py:163-167`, `:372` | `he.py:316` | Parcial. Linha de decisão relida. Minutos e limite recebidos. `he.py:317-352` | Trilha; chamada de mensal [nao verificado] no corpo que ficou truncado | Competência entregue, limite e decisão vigente, `he.py:324-352` | Sistema |
| `he.revogar_recusa_do_sistema` | E condicional → C → DecisaoHE → fechamento → retrato HE. `he.py:163-167`, `:513-515`, `:550` | `he.py:460` | Parcial. Relê decisão, usa minutos e limite recebidos | Relavra dentro do atomic, `he.py:550`, `fechamento.py:2225` | Origem sistema, vigente, acima do limite; fechamento confere precedência de Empresa. `he.py:518-549`, `fechamento.py:1116-1125` | Sistema |
| `he.autorizar_em_lote` | C → DecisaoHE → `decidir_he` reentrante. `he.py:629-630`, `:643` | `he.py:622`, por dia | Parcial. Relê decisão, limite fornecido | Mensal via porta individual | Um colaborador, motivo, limite e estado vigente. `he.py:606-643` | Pessoa |
| `regen_exportada.restaurar_previsto_exato` | E → C → FM explícito → UPDATE FM. `app/ponto/portas/regen_exportada.py:148-153`, `app/ponto/services/fechamento.py:1695` | `regen_exportada.py:146` | Sim quanto à empresa e ao carimbo da linha. `:150-160` | Callback de snapshot chamado dentro do atomic. `:174` | Universo autorizado, competência guardada, valor anterior e identidade do chamador. `:139-160`, `fechamento.py:1680-1695` | Pessoa/comando |
| `regen_exportada.regenerar_em_exportada` | Conforme cada trecho: E → C → CD quando há cobrança, ou CD primeiro quando ausente; depois fechamento, com E/C condicionais → FM → eventual Pauta. `regen_exportada.py:271-290`, `celula.py:267-356`, `fechamento.py:1104-1135`, `:1192`, `:1548` | `regen_exportada.py:271` | Não para o plano. Carrega vínculos, células, hash e valores anteriores antes do atomic. `:214-265` | Relavra FM e DiaPago, emite pedidos duráveis dentro da mesma transação. `:286-309` | Autor, motivo, vigência e regras da regeneração. `:210-269` | Pessoa/comando |

### 2.3. Registro e utilidades de ponto

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `registrar_batida` | INSERT Batida, com FKs C/Posto/Pergunta conforme campos. Cartório e reconciliador são acionados pelo save. Fechamento posterior E → C → FM. `app/ponto/registro_batida.py:223`, `app/ponto/signals.py:168`, `:246`, `fechamento.py:2324-2326` | Sem atomic explícito no corpo do registro. Pode herdar o do chamador | Não. Dedup, colisão e competência precedem INSERT. `registro_batida.py:183-220` | Julgamento reativo pelo signal, mensal por `on_commit`. `registro_batida.py:267-277` | Dedup, restrição de competência para fatos que não são de chão, tratamento da colisão. `:190-220` | Pessoa e materialização |
| `anotar` | C → Batida explícita → UPDATE, depois cascatas do save. `registro_batida.py:347`, `:348`, `:380` | `:346` | Parcial. Relê Batida e compara campos, cadastro do dono recebido permanece. `:349-370` | Mensal por evento, signals na escrita. `:380-389` | Campos permitidos, idempotência e retratação já feita | Pessoa/serviço |
| `retratar_batida` | C → Batida, pela porta `anotar`. `registro_batida.py:398` | `:346` | Parcial | Mensal `on_commit`. `:397` | Idempotência da retratação | Pessoa/serviço |
| `restaurar_batida` | E → C → Batida, herdadas da revisão, depois FM no mesmo ato. `app/ponto/services/par_relampago_na_lista.py:184-186`, `registro_batida.py:418-421` | Chamador da revisão | Parcial. Competência da revisão relê C e E. `fechamento.py:2348-2357` | Relavra dentro da transação com propagação de falha. `registro_batida.py:408-421` | Estado da retratação e competência da revisão | Pessoa |
| `apagar` | C → Batida explícita → DELETE → cascatas. `registro_batida.py:434-442` | `:433` | Sim para Batida. Cadastro inteiro [nao verificado] | Julgamento por signals, mensal em `on_commit`. `:443-448` | Existência da linha | Pessoa/serviço |
| `anexar_foto` | Se criar registro auxiliar, INSERT FotoBatida antes de C → Batida. Ramo atualizar grava FotoBatida depois de `anotar`. `registro_batida.py:463-468` | Atomic de `anotar`, `:346` | Parcial | Escrita da foto e eventual storage; atomicidade do storage [nao verificado] | Guardas de `anotar` | Pessoa/aparelho |
| `semear` | INSERT em massa Batida, FKs possíveis. `registro_batida.py:492` | Sem atomic explícito na porta | Não | Trilha | Banco de ensaio obrigatório, `:473-485` | Comando |
| `apagar_em_ensaio` | DELETE em massa, cascatas dependentes do queryset. `registro_batida.py:502` | Sem atomic explícito na porta | Não | Trilha | Banco de ensaio | Comando |
| `bloquear_se_sem_posto` | C → eventual INSERT CH. `app/ponto/utils.py:34`, `:47`, `app/chamados/models.py:1163` | `utils.py:9` | Não. `posto_id` consultado antes da trava. `:25` | Push DP dentro do atomic. `:67-75` | Recusa de nascimento e dedup diário | Pessoa |
| `bloquear_se_em_ferias` | C → eventual INSERT CH. `utils.py:107`, `:120` | `utils.py:81` | Não. Agendamento consultado antes da trava. `:100` | Push DP dentro do atomic. `:148-156` | Recusa de nascimento e dedup diário | Pessoa | [nao verificado]

**Batida de chão:** a porta contém a proteção explícita contra falhas do recalculador (`app/ponto/registro_batida.py:240-252`) e dispensa a verificação de competência quando `fato_de_chao=True` (`:202-209`). O ramo de colisão de tipo oposto testa `autoridade_humana` e pode retornar `None` (`:211-220`). O alcance desse ramo pelos chamadores reais de chão ficou [nao verificado].

### 2.4. Views HTTP

Para as linhas delegadas, a tabela identifica a sequência verificada na porta chamada. O restante da cascata permanece [nao verificado].

| Porta em `app/ponto/views.py` | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `bater_ponto` `:261` | Ramo turno aberto: C → CH existente por renovação ou INSERT CH. `:305-321`. Registro E/S delegado em `:367` | `:305` no chamado | Não quanto à triagem anterior, `:278-302` | Push após atomic local, `:324`; batida pela porta própria | `recusa_nascimento`, dedup | Pessoa | [nao verificado]
| `batidas_offline_pendentes` `:444` | Delega a `anotar`/`apagar`, `:462`. C → Batida nessas portas | `registro_batida.py:346`, `:433` | Parcial | Mensal pós-commit | Guardas das portas | Pessoa | [nao verificado]
| `decidir_he` `:506` | C → DecisaoHE, `views.py:538`, `he.py:215` | `he.py:177` | Parcial | Mensal pós-commit | Permissão e decisão vigente | Pessoa | [nao verificado]
| `recusar_he_em_lote` `:554` | C → DecisaoHE a cada ato, `views.py:572`, `he.py:281` | Por dia | Parcial | Mensal pós-commit | Guardas do ato individual | Pessoa | [nao verificado]
| `autorizar_he_periodo` `:734` | Serviço `autorizacao_he_periodo` → HE. Travas externas [nao verificado] | Atomic externo [nao verificado] | Parcial no escritor HE | Pauta do período e sua ordem [nao verificado] | Permissão `:733`, DIFF no serviço citado por `he.py:568` | Pessoa |
| `recalcular_fechamento` `:1252` | E/C condicionais → FM. Em exportada com movimento, eventual Pauta. `:1265`, `fechamento.py:1127-1135`, `:1192`, `:1405`, `:1548` | Atomic por gravação, `fechamento.py:1104` | Parcial. Confere empresa, porém carga de células antecede C. `fechamento.py:840`, `:1130` | Pauta dentro do atomic em ramo exportado | Competência guardada, ordem de aquisição e empresa relida | Pessoa |
| `aprovar_fechamento` `:1283` | FM UPDATE em lote → eventual PeriodoFechado e fechamento de atendimento. `:1388-1393`, `fechamento.py:1630`, `:1786` | Atomic externo [nao verificado] | Não quanto à seleção anterior à escrita | Fechamento de atendimento após tranca; cadeia completa [nao verificado] | Status aberto e critérios da classificação | Pessoa |
| `reavaliar_vazios` `:1409` | FM UPDATE. `:1449`, `fechamento.py:1666` | Sem atomic explícito no escritor | Não | Trilha | Seleção da view | Pessoa |
| `reabrir_colaborador` `:1460` | FM UPDATE. `:1478`, `fechamento.py:1674` | Sem atomic explícito no escritor | Não. Testa aprovado antes do UPDATE. `:1473` | Trilha | Status aprovado, permissão | Pessoa |
| `aprovar_colaborador` `:1487` | FM save ou UPDATE. `:1541`, `fechamento.py:1643`, `:1651` | `fechamento.py:1650` no ramo condicional | Parcial. Atualiza com condição de status; critérios do espelho são anteriores. `views.py:1536` | [nao verificado] | Classificação e condição de estado | Pessoa |
| `reabrir_periodo` `:1546` | PeriodoFechado UPDATE → reabre atendimento → FM UPDATE. `fechamento.py:1799-1811` | Sem transação nova, `fechamento.py:1794` | Não quanto ao período recebido | Reabertura da fila no corpo do serviço | Permissão, motivo e período trancado. `views.py:1549-1568` | Pessoa |


[truncado em 20000 de 44556 caracteres]

## 20/12 16:32 · sessao 5e0a79670c37 · - · - · origem=Ronald (tmux)

**Férias — achado:** existe aquisição tardia de Empresa e Colaborador após travas de AgendamentoFerias/PeriodoAquisitivo, nas portas que produzem ou removem o espelho de férias. A aquisição é condicional. `app/ferias/models.py:444-449`, `app/ponto/services/ausencia.py:115-125,1622-1625,1721,1750`.

A exclusão de período apresenta ordem inversa em relação aos escritores de agendamento. As respectivas guardas de estado restringem a concorrência sobre a mesma linha, portanto o ciclo efetivo permanece [nao verificado]. `app/ferias/services.py:646-654,887-894`.

Enviei ao agente principal o inventário das portas, sequências, transações, guardas, crons, referências e lacunas. Usei quatro comandos exclusivamente de leitura.

## 20/12 16:32 · sessao bb959b381ec9 · - · - · origem=Ronald (tmux)

Mapa das views entregue ao agente principal, com quatro comandos de leitura.

O ponto mais crítico é a ordem **VínculoEscala → Colaborador** no fluxo de aceite (`app/colaboradores/services/vinculo.py:244,669,411,425,57`), potencialmente invertida em relação ao desligamento (`app/colaboradores/services/desligamento.py:158,179,232`). A posição das travas indiretas pelos sinais e a concorrência efetiva em produção permanecem [nao verificado].

As lacunas de leitura decorrentes do truncamento da saída foram comunicadas ao agente principal.

## 20/12 16:31 · sessao bad32356a8b8 · - · - · origem=Ronald (tmux)

Leitura parcial entregue ao agente principal. O achado central é a aquisição de Posto antes do vínculo na propagação de feriado, com `FOR NO KEY UPDATE` para evitar conflito com a FK do vínculo (app/colaboradores/services/feriado_do_posto.py:321-326,365-366; app/colaboradores/services/vinculo.py:896-930). As travas internas subsequentes e a incidência real em produção permanecem [nao verificado].

## 20/12 16:31 · sessao 9b4e2ed5a119 · - · - · origem=Ronald (tmux)

**Reconciliador e rejunção — leitura parcial, quatro comandos.**

Abreviações abaixo: R = `app/chamados/reconciliador.py`; J = `app/chamados/rejuncao.py`. Ordem comum confirmada pelo agente principal em `app/chamados/models.py:3293–3338`: Colaborador SFU `no_key=True` por PK → Disputa SFU → Chamado SFU → Pergunta SFU `of self`. `donos_relidos_sob_a_trava` exige C e relê C+Empresa (`app/chamados/services/trava_do_colaborador.py:112,138`).

| Porta | Travas na ordem | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `retratar_com_motivo` / `retratar` | C→D→Ch (R:580), ramo CSF amplia D→Ch→P (R:630); transição e pauta R:640,654; travas seguintes [não verificado] | R:571,634 | Parcial, refresh somente ponteiro justificativa R:589–593; célula CSF relida R:627–628 | Rejeição justificativas, resolução perguntas e ocorrência dentro do ato R:662–669; despacho externo [não verificado] | Retenção R:593, cerca R:599, CSF R:628 | Serviço público R:673–677; batida e outbox R:1881–1886 |
| `retratar_perguntas_absolvidas_por_celula` | C R:732, depois C→D→Ch→P R:739–747, carimbo R:753, fecho R:773–777 | R:726,752 | Sim, seletor, C+Empresa, célula, decisões R:734–736,749 | Carimbo/fecho e signal descrito R:765–777; outbox reexecuta falha R:721–725 | `exigir_colaboradores_travados` R:733, tranca em lote R:748, transação viva R:787 | Batida R:721–725,1868; cron outbox R:1783 |
| `reemitir_chamado_do_dia` | C R:1179 ou preexistente R:1133; abertura Ch R:1209; costura R:1253; travas internas [não verificado] | R:1177,1201; costura depois do atomic próprio R:1253 | Parcial: nova foto C+Empresa R:1055 e R:1183, existência R:1180–1181; situação R:1023 e alcance R:1153 antes da aquisição R:1179 | Tentativa de lavra R:1194, abertura R:1209 e costura R:1253; efeitos externos [não verificado] | `colaboradores_travados` R:1133, vetos R:1056–1129,1183,1205 | Serviço, batida R:1005,2087 |
| `encerrar_orfas_pela_lampada` | C R:1458; `encerrar_fantasma` R:1480 e fecho D R:1504; travas internas [não verificado] | Por item R:1457; fecho depois do atomic do item R:1491–1505, sob atomic externo se consumidor R:1703–1707 | Parcial: C do chamador preservado, Empresa relida R:1464, pergunta e veredito frescos R:1465–1469 | Trilha dentro do atomic item R:1482–1488; fecho depois R:1504 | `empresa_relida_na_instancia` R:1464, veredito/teto R:1469–1474 e respostas sem veredito R:1496–1503 | Cron outbox R:1430,1795 |
| `consumir_eventos_celula` | EventoCelula SFU R:1754 → recálculo financeiro R:1760 (travas internas [não verificado]); commit; C R:1704 → rejunção/retratações R:1780–1803; commit; C R:1714 → fábrica/HE R:1717–1718; commit; UPDATE EventoCelula R:1726,1732; DELETE R:1740 | R:1753 durable,1703,1713,1723 | Parcial: lê C+Empresa R:1758 para competência R:1759 e C fresco R:1705,1715; travas internas financeiras [não verificado] | Fila de outbox sendo consumida, tentativa ou baixa R:1723–1732 | Falhas mantêm eventos, R:1720–1732; C nas etapas R:1704,1714 | Cron por minuto R:1281–1284 | [nao verificado]
| `consumidor_exclusivo` | Advisory por chave derivada do schema R:1554,1568; unlock R:1575 | Sessão R:1567–1575 | [não verificado] | [não verificado] | `pg_try_advisory_lock` R:1568 | Consumidor exclusivo R:1557–1559; chamada efetiva [não verificado] |
| `semear_eventos_celula` | Emissão EventoCelula R:1636,1649; travas internas [não verificado] | Atomic explícito ausente no corpo R:1617–1651; callee [não verificado] | Não há releitura sob C no corpo R:1628–1649 | Outbox R:1625,1636,1649 | Deduplica pendente R:1634,1647 | Semeadura única R:1618 |
| `rejuntar_celula_dos_vivos` | Ch via `apontar_celula` J:107, `app/chamados/services/vinculos.py:100–101`; ordem interna de `trava_a_ordem_para_escrever` [não verificado]; FK CelulaDia escrita, trava efetiva do pai [não verificado] | `vinculos.py:98` | Não há releitura explícita dos candidatos e célula J:78–95 nem da FK após trava `vinculos.py:96–101` | Save FK dentro do atomic `vinculos.py:101`; signals/externos [não verificado] | Escopo DIA, vivo, célula existente J:59–62,88–95 | Cron outbox R:1780, regeneração J:36–42 |
| `rejuntar_perguntas_dos_eventos` | C J:139 → costura pergunta J:152–153, travas internas [não verificado] | J:138 | Sim para célula, pergunta, disputa, C+Empresa J:140–149 | Save costura J:153; externos [não verificado] | Marco no espelho, competência e pergunta viva J:144–150 | Cron outbox R:1781 |
| `lavrar_sem_turno_aberto` | Carimba P R:410 e fecha D R:417; travas internas [não verificado] | Nenhum atomic próprio em R:343–419; callee [não verificado] | Leitura anterior à chamada da porta de carimbo, R:365–403; releitura interna [não verificado] | Carimbo e fecho R:410–418; signal citado R:412–414 | Motivo, resposta, materializada, turno, pergunta viva R:365–403 | Serviço R:343; batida R:399–400,2085 |
| `encerrar_com_retencao` | Transição e pauta R:547; travas internas [não verificado] | R:536–551 não abre atomic próprio; callee [não verificado] | Retenção antes de chamar transição R:543–547 | Ocorrência R:550; fronteira externa [não verificado] | `retencao_da_retratacao` R:543 | Cascata materialização e aprovação R:539–542 |
| `reconciliar_chamados_colab` | Encadeia carimbo, órfãs e premissa R:1868–1877; travas respectivas nas linhas acima | Atomic dos serviços chamados | Parcial | Falhas da premissa logadas/ignoradas R:1919–1922 | Guardas dos serviços chamados | Signal batida e filho R:1864–1867; `*/15` virou vigia R:1866 |
| `retratar_premissa_morta_colab` | Ch via `_retratar` R:1911,1917 | R:571 | Parcial, decisões chamadas R:1905–1911 antes da porta de retratação; releitura integral [não verificado] | Exceções registradas e ignoradas ou dadas ao consumidor R:1919–1922 | Juiz premissa R:1905–1907, CSF R:1909 | Batida e outbox R:1883–1886 |
| `retratar_chamados_absolvidos_por_celula` | Ch via `_retratar` R:1307 | R:571 e C prévia do consumidor R:1704 | Lê célula e perguntas R:1301–1305 sob C do consumidor R:1704,1788 | Falhas acumuladas R:1314–1317 | `perguntas_que_seguram_csf` R:1305 | Cron R:1281–1284 |
| `reconciliar_perguntas_orfas_colab` / `reatar_pergunta_orfa` | Seleciona e chama reate R:1987–1992; chama lavra ou reemissão R:2085–2087; costura dele [não verificado] | Atomic nos subserviços, R:1177; outros [não verificado] | Parcial, identity map com C recebido R:1990, derivação R:2022–2024, candidato histórico R:2052–2061 | Reate/lavra/reemissão R:2085–2087; falhas ignoradas R:1994–1995 | Elegibilidade R:1966–1972, juiz R:2059–2061 | Batida e emissão R:2004–2006 |

**Inversões:** a etapa financeira toma EventoCelula antes de chamar fechamento R:1753–1762 e não herda C da reconciliação R:1744–1745. A sequência inversa em outra porta, e concorrência real em produção, [não verificado]. No lote de perguntas absolvidas o próprio código documenta a prevenção de C→P→D→Ch mediante pré-trava C→D→Ch→P R:739–747.

**Cadastro e guardas:**

- Reemissão consulta situação ativa antes de C R:1023,1179; a releitura de dono e repetição dos vetos R:1055,1183 não repetem explicitamente situação ativa ou `_viva_em_competencia_aberta` R:1153. Em hipótese de mudança concorrente, emissão indevida a desligado ou fora do alcance. Resultado real [não verificado].
- Rejunção de chamado usa foto de FK nula antes de travar `vinculos.py:96–101`; poderia sobrescrever ponteiro entretanto preenchido se a porta de save não guardar isso internamente [não verificado].
- `encerrar_com_retencao`, `lavrar_sem_turno_aberto`, `reatar_pergunta_orfa` e `semear_eventos_celula` não exibem aquisição ou exigência explícita de C no corpo lido, mas usam guardas de domínio R:543,365–403,2059–2061,1634. Ausência de guarda em toda cadeia [não verificado].
- Exigência de C cabe nos pontos já sob C: R:580–591,1179–1182,1458–1464,1704–1707,1714–1718, J:139–140. A exigência já existe R:733. Inserir antes das respectivas aquisições recusaria caminhos que adquirem a própria trava. Batida chama serviço R:1864–1877 e há comportamento explícito de não a barrar R:721–725,1885–1886; não recomendar guarda no caminho de batida.
- R:1753–1762 é etapa financeira isolada que intencionalmente não herda C R:1745; exigir C aqui sem confirmar travas internas transformaria o comportamento.

**Cobertura:** `rejuncao.py` 1–153 completo. `reconciliador.py` lido parcialmente, janelas 343–432, 442–790, 960–1229, 1240–1320, 1426–1533, 1548–1578, 1617–1925, 1951–2099. Não lidos 1–342, 433–441, 791–959, 1230–1239, 1321–1425, 1534–1547, 1579–1616, 1926–1950, 2100+; saída truncada. Definições completas das travas internas de fio, pauta, fechamento, justificativa e abertura não alcançadas. Dados de impacto real/prod [não verificado].

## 20/12 16:31 · sessao 6dd29f4a847b · - · - · origem=Ronald (tmux)

**Convenção:** referências abaixo relativas a `app/chamados/services/`. Trava comum, conforme leitura central do coordenador, `app/chamados/models.py:3304` Colaborador SFU no_key, `:3315` Disputa, `:3331` Chamado, `:3338` Pergunta. Demais travas das chamadas indiretas [nao verificado].

| Porta | Ordem | Atomic | Releitura | Efeitos | Guarda | Acionamento |
|---|---|---|---|---|---|---|
| `materializar_regularizacao_externa` | Colaboradores `regularizacao_ext.py:110` → Disputas/Chamados/Perguntas `:115` → Batida registrar `:67`, apagar `:139`, anotar `:157` → Item UPDATE `:144,167,192` → Reg UPDATE `:204` → nota/transicionar_com_pauta `:205–209`. Travas internas dessas chamadas [nao verificado]. | `:104` | Parcial. Fecho relido `:111`, disputa aberta `:118`, itens `:127`. Status anterior `:53`, instância `reg` não relida nos trechos. | Auditoria dentro `:82–94`, nota/transição `:205–209`; outbox [nao verificado]. | Fecho dos donos comparado `:112–114`, disputa aberta `:121`. | Confirmação humana `:98–102`. |
| `retomar_regularizacoes_confirmadas` | Por regularização, chama sequência anterior `regularizacao_ext.py:228`. | `:104` por reg | Parcial. Seleção confirmada sem materialização `:222–227` antes da trava. | Como materializador `:228`. | Como materializador `:228`. | [nao verificado]. |
| `criar_regularizacao_externa` | Chamado.criar `regularizacao_ext.py:240–249` → Reg INSERT (FK Colaborador/Chamado) `:252–255` → Item INSERT `:257–261`. Ordem interna de criar [nao verificado]. | `:239` | Não no trecho. Usa nome da instância `:246–247`. | [nao verificado]. | Nenhuma trava C explícita local `:239–262`; guarda interna de criar [nao verificado]. | Serviço `:234`. |
| `abrir_lote` | C `regularizacao_ext.py:321` → sequência criar regularização `:330`. | `:320` | Parcial. Lê lote após C `:324–329`, usa C recebido para criar `:330`. | [nao verificado]. | `recusa_nascimento` `:322`. | Supervisão `:314`. |
| `recusar_regularizacao_externa` | Reg UPDATE `regularizacao_ext.py:271` → nota Ch `:277`, chamada indireta [nao verificado]. | Sem atomic local `:265–278`. | Não, estado recebido `:268`. | Nota `:277`; outbox [nao verificado]. | Idempotência pelo estado `:268`; sem guarda C local. | Colaborador `:266`. |
| `adicionar_item` | Item get_or_create `regularizacao_ext.py:337–339`. FK Reg/alvo [nao verificado]. | [nao verificado]. | Consulta existência por campos `:337–339`; cadastro [nao verificado]. | [nao verificado]. | Sem guarda C local `:334–340`. | [nao verificado]. |
| `remover_item` | Item DELETE `regularizacao_ext.py:347`. | [nao verificado]. | Não, pk recebido `:345`. | [nao verificado]. | Guarda pk `:345`; sem guarda C local. | [nao verificado]. |
| `enviar_lote` | Reg UPDATE `regularizacao_ext.py:355`. | Sem atomic local `:351–356`. | Não, estado recebido `:353`. | [nao verificado]. | Estado recebido `:353`; sem guarda C local. | [nao verificado]. |
| `confirmar_e_materializar` | Reg UPDATE `regularizacao_ext.py:367` → materializador `:368` e sequência deste. | Atualização antes do atomic do materializador `:367–368,104`; atomic do chamador [nao verificado]. | Não para status `:364`; parcial no passo seguinte. | Como materializador `:368`. | Checagem status `:364`; guarda C no materializador. | Pessoa na web/API `:360–362`. |
| `relavrar` | P UPDATE `relavra_via.py:127–128`. | Sem atomic local `:106–139`. | Não. Usa p fornecida `:117–126`; juiz via `:120`. | Evento `:132–138`, outbox [nao verificado]. | Checa via derivada e mudança `:118–122`; guarda C em save/chamador [nao verificado]. | Serviço `:106`. |
| `relavrar_dia` | Query P/Ch destino/D `relavra_via.py:153–156` → `relavrar` `:157` → P UPDATE `:127`. | Sem atomic local `:142–157`. | Não sob trava local. | Evento `:132–138`. | Guarda C [nao verificado]. | Reativa `:143`, cron ou pessoa [nao verificado]. |
| `desfazer_carimbo_sem_lastro` | Foto dos donos `relavra_via.py:228–230` → C ambos/D/P `:234` → descarimbar P `:259` → reabrir D `:274`; travas downstream [nao verificado]. | Por pergunta, `:223`. | Sim para donos/P/D, relê `:238–241`, compara `:244–248`, C frescos `:249–254`, juiz `:255`; Celula relida `:239`, trava própria [nao verificado]. | Evento dentro `:261–265`. Efeitos da reabertura [nao verificado]. | `leitura_de_donos_do_ato` `:223`, `donos_relidos_sob_a_trava` `:249`; desligamento `:250`. | [nao verificado]. |
| `devolver_validacao_recusada` | C/D/Ch/P `validacao.py:284–285` → Decisão/projeção P `:309–313` → reabre D `:324` se necessário. | `:274` quando não há atomic anterior; interno `:306`. | Parcial. Atualiza campos P `:286–287`, composição fresca `:294–297`, D fechada `:320`; C cadastro inteiro [nao verificado]. | Evento dentro `:329–337`. | Resposta de hora, sem materialização, motivo escrito `:288–291`, validação composta `:296–301`; guarda C no downstream [nao verificado]. | Validação e acervo `:248–250`. |
| `devolver_paridade_bug_par_103` | C/D/Ch/P `validacao.py:365` → Decisão/projeção P `:387–392`. | `:364` | Sim P/D/C `:366`, predicado `:367`, K6 usando empresa `:371`; SFU de Empresa/Fechamento [nao verificado]. | Evento interno obrigatório `:393–404`, rollback se falha. | Predicado `:367`, K6 `:371–373`. | Acervo/serviço `:341–354`. |
| `devolver_instante_sem_texto_l130` | C/D/Ch/P `validacao.py:466` (anexo x_2). Escrita da resposta inteira descrita `:448–451`; implementação restante [nao verificado]. | `:465` (x_2) | Predicado `:415–439`; aplicação sob trava [nao verificado]. | Trilha descrita `:449–451`; demais [nao verificado]. | `impedimento_estoque_l130` `:415–439`. | Comando estoque `:410–411`. |
| `validar_pergunta`, inclui ramo `_aceitar_a_folga` | Trava compartilhada do plantio `validacao.py:759` → carimbo Decisão/projeção P `:809,177–180` → recalcular fechamento `:820` → par ou materializar `:837–841` → possível devolução `:847` e fechamento D `:852`; após atomic materializar disputa inteira `:862`. Ramo folga `:799–800`, chamadas de travas `:560,592` (x_2), demais ordem [nao verificado]. | `:756`, par savepoint `:683`, carimbo `:174`; nova transação recusa pós-rollback `:856`. | Parcial. Refresh P `:760`, cartão/estado/resposta/implausibilidade `:765–797`, K6 `:802`; no ramo hora reavalia K6 `:843`. Cadastro das demais entidades [nao verificado]. | Beco e recálculo on_commit descritos `:748–752`; recálculo chamado dentro `:820–821`; logs após atomic `:872,885,898`; aceite folga chama recálculo `:635–636`. | `travar_o_ato_do_plantio` `:759`, confirmação de irmã, cartão, resposta, implausibilidade e K6 acima. | Admin `:717,795`. |
| `recusar_pergunta` | C `validacao.py:1008` → P UPDATE `:1029` → reabrir_para_correcao `:1032–1033` → nota Ch `:1037` após atomic local. Ordem reabertura [nao verificado]. | `:1007`. | Sim P e C relidos `:1012`; guarda/cartão/disputa `:1013–1024`. | Nota/evento/log `:1037–1049`, push FCM direto `:1051–1054` após atomic local; eventual atomic externo/outbox [nao verificado]. | `_guarda` `:980–998`, reavaliada `:1022`, cartão e D `:1013–1021`. | Admin `:935`. | [nao verificado]
| `conferir_data_do_fato` | C `validacao.py:1101` → P UPDATE `:1115`. | `:1100`. | Sim P relida `:1102`, desligamento e fato `:1105–1107`, D/C via acesso [nao verificado]. | Log dentro `:1116–1121`. | Justificativa `:1096–1099`, divergência e idempotência `:1108–1112`. | Humano `:1071`, view `:1075–1078`. |
| `validar_lote_classe_a` | C `validacao.py:1199` → ação validar `:1208`; chamada indireta [nao verificado]. | Por item `:1196`. | Sim P/D/decisões `:1200–1201`, classe A `:1205`. Cadastro de escala/empresa subjacente [nao verificado]. | Ação e log/nota no atomic descrito `:1198`; demais [nao verificado]. | Reclassificação após C `:1202–1207`. | Botão tela e confirmação chat por admin `:1147–1150`. |

### Achados para as alíneas

- Inversão potencial envolvendo `confirmar_e_materializar`, Reg UPDATE antes de C (`regularizacao_ext.py:367–368,110`), versus materializador C antes de Reg UPDATE (`:110,204`), **somente se** houver atomic externo abrangendo confirmação. Atomic externo e simultaneidade em produção [nao verificado].
- Cadastro/estado anterior à trava. Materializador usa `reg.status` antes de C (`regularizacao_ext.py:53,110`) e não relê reg no corpo lido (`:104–209`). Pode, em tese, materializar regularização cujo estado mudou. Retomar seleciona estado antes da chamada `:222–228`. Recusar/enviar/confirmar usam estado da instância e atualizam (`:268–271,353–355,364–367`), com possibilidade lógica de sobrescrever estado concorrente. `relavrar` usa via e juiz sobre instância fornecida `relavra_via.py:117–127`, podendo sobrescrever via/veredito com decisão baseada em estado anterior. Ocorrência real [nao verificado].
- Sem guarda de Colaborador própria visível. `criar_regularizacao_externa` `regularizacao_ext.py:239–262`, `recusar_regularizacao_externa` `:265–278`, adicionar/remover/enviar/confirmar antes de materializar `:334–368`, `relavrar` `relavra_via.py:106–139` e `relavrar_dia` `:142–157`. Guarda indireta ou do chamador [nao verificado].
- Aferição da guarda já existente caberia após C explicitamente adquirido nas portas `materializar_regularizacao_externa` `regularizacao_ext.py:110`, `abrir_lote` `:321`, `devolver_validacao_recusada` `validacao.py:284`, `devolver_paridade_bug_par_103` `:365`, `recusar_pergunta` `:1008`, `conferir_data_do_fato` `:1101`, `validar_lote_classe_a` `:1199`, para os donos efetivamente adquiridos. `desfazer_carimbo_sem_lastro` já usa guarda mediante releitura `relavra_via.py:249`. Nos caminhos sem aquisição explícita local, exigência pode recusar caminho existente e não há prova de equivalência sem verificar chamadas. Quanto às portas da batida, a guarda não deve barrar a batida por regra do usuário no anexo x_1.

### Cobertura

- `regularizacao_ext.py` lido 37–280, 313–368. Não lido 1–36, 281–312.
- `relavra_via.py` lido 82–170, 188–276. Não lido 1–81, 171–187.
- `validacao.py` lido 165–451, 625–915, 934–1126, 1144–1258. Saída intermediária truncou parte das linhas 452–624, portanto detalhes do ramo `_aceitar_a_folga` e da devolução L130 [nao verificado]. Não lidos 1–164, 916–933, 1127–1143, após 1258.
- Chamadas indiretas de escrita e modelos FK cuja implementação não consta nos trechos lidos [nao verificado]. Limite de quatro comandos utilizado. Nenhum arquivo alterado.

## 20/12 16:31 · sessao 53b73e7e421b · - · - · origem=Ronald (tmux)

Leitura entregue ao agente principal, com nove portas identificadas, respectivas chamadas de trava, pontos de releitura e lacunas.

Achado principal: `agrupar_furos_sob_limbo` decide pelo defeito cadastral antes de `agrupar_furo` adquirir a trava do colaborador (`app/chamados/services/limbo_folgas.py:313–324`, `:263–276`).

O reparador do passivo reconfere classificação, dia, competência e entrega após adquirir as travas (`app/chamados/services/passivo_validado.py:431–449`, `:496–510`).

As aquisições transitivas posteriores de Ausência, Batida, FechamentoMensal e Pauta permanecem [não verificado]. Nenhum par invertido comprovado nesta leitura parcial.

## 20/12 16:29 · sessao 36f7dcf30e6b · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as sequências de trava pendentes antes de decidir a ordem global | onde: app/ponto/services/geofence.py:282-292,357-358,394-398

# MAPA-TRAVAS — LEITURA

Hash informado: `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`.

**Resultado parcial.** Há uma ordem explícita para os escritores de chamados e para a trava de entrega. A ordem global envolvendo vínculo, Posto, CelulaDia e ContadorPauta ainda está [nao verificado]. Os trechos lidos também revelam decisões de cadastro tomadas antes da aquisição das travas. `app/chamados/models.py:3239-3338`, `app/folha/export.py:599-620`, `app/ponto/services/geofence.py:282-398`.

## 1. JA FAZ? Mapa dos escritores

### Legenda

- `S/` = `app/ponto/services/`
- `M/` = `app/ponto/management/commands/`
- E = Empresa, C = Colaborador, V = vínculo de escala, D = DisputaSupervisao, Ch = ChamadoColaborador, P = PerguntaDisputa.
- SFU = `select_for_update`.
- Uma chamada delegada com sequência interna pendente está marcada como [nao verificado].
- INSERT, UPDATE e DELETE identificam operações de escrita. A aquisição efetiva das travas decorrentes das FKs e o momento de verificação de cada constraint permanecem [nao verificado].

As referências abreviadas correspondem aos caminhos indicados acima.

### Travas compartilhadas encontradas seguindo as chamadas

| Porta compartilhada | Ordem demonstrada | Referência |
|---|---|---|
| `PerguntaDisputa.trava_na_ordem` | MetricaSnapshot, quando solicitado → C por PK crescente, SFU `no_key=True` → D por PK → Ch por PK → P por PK, SFU `of=('self',)`. Os três últimos grupos dependem dos argumentos. | `app/chamados/models.py:3239-3338` |
| `travar_entrega` | E, SFU `no_key=True`. Exige transação aberta e registra a aquisição. | `app/folha/export.py:599-620` |
| `_abrir_ato` de ausência | E → C → Ausencia, SFU `of=('self',)`, com releitura da instância. | `S/ausencia.py:118-141` |
| Emissão de disputa | C → universo de D abertas → universo de Ch vivos. | `app/chamados/services/disputa_emissao.py:577,714`, `app/chamados/models.py:3239-3338` |
| `travar_contador` | ContadorPauta, criação se necessário → SFU. | `app/pautas/services.py:369-379` |
| `lavrar` contador | ContadorPauta, criação se necessário → UPDATE. Os `count()` sobre Pauta entram no cálculo do UPDATE. | `app/pautas/services.py:382-395` |

### Serviços — cadastro, escala e cobertura

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Designar cobertura | INSERT OrdemSubstituicao → transição Ch → nota. Pais envolvidos incluem titular, substituto, Posto e escala. Travas internas e FK [nao verificado]. `S/cobertura.py:103-138` | `S/cobertura.py:102` | Não. Cadastro e disponibilidade anteriores, `:74-93` | Push síncrono depois do atomic local, `:161-188`. UPDATE da ordem, `:192` | Disponibilidade e IntegrityError, `:85-93,145-159` | Supervisor POST, `:24-34` |
| Declarar cobertura passada, com substituto | INSERT OrdemSubstituicao → marcar Pauta feita → transicionar Ch → nota. `S/cobertura.py:298-337` | `:292` | Não, escala e marcos anteriores, `:285-290` | Evento dentro, `:302-307` | Temporal, identidade e dedup, `:280-296` | Pessoa, `:252-268` |
| Declarar cobertura passada, sem substituto | Ch → nota → escrever Pauta. Ordem efetiva das travas delegadas [nao verificado]. `S/cobertura.py:339-350` | `:292` | Não, `:285-290` | Sem push nesse ato, `:260-262` | Temporal e dedup, `:280-296,339` | Pessoa, `:252-268` |
| Declarar folga | C → `lancar_folga` com vínculo anteriormente carregado → fechar fio. Travas de V/CelulaDia internas [nao verificado]. `S/declarar_dia.py:190-209` | `:188` | Não para V, `:182-193` | [nao verificado] | Veto de precedência, `:120` | Admin, `:156-158` |
| Declarar falta | Delega a `veredito_celula`. `S/declarar_dia.py:213-219` | [nao verificado] | [nao verificado] | [nao verificado] | Veto e confirmação do retorno, `:120,217` | Admin, `:156-158` |
| Lançar ausência pelo copiloto | `criar_ausencia`. Sequência interna [nao verificado]. `S/checar_ausencia.py:45-48` | [nao verificado] | [nao verificado] | [nao verificado] | Delegada [nao verificado] | Pessoa, `:44-48` |

### Serviços — ponto, chamados e batidas

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Reconciliar cluster espúrio | Fechar Ch → abrir Ch. `S/cluster_espurio.py:191-215`. Travas delegadas [nao verificado]. | Sem atomic comum demonstrado, `:178-218` | Não demonstrada, situação e escala anteriores, `:185-189` | [nao verificado] | Situação e escala, `:185-188` | Cron/cartório, `:179-181` |
| Tratar legado do cluster | C, SFU pelo helper → reabrir Ch. `S/cluster_espurio.py:281-289` | `:280` | Sim, Ch, C e universo, `:283-285` | Evento interno, `:293-299` | Conferência do universo, `:264-268,285` | Pessoa, `:241-242` |
| Cobrar supervisão por afastado | Escrever Pauta. `S/afastado_avisa.py:74-79` | Sem atomic local demonstrado, `:46-83` | Não, `:62-68` | Falhas capturadas, `:80-83` | PK e dedup, `:54-68` | Batida, `:93-94` |
| Registrar alerta de turno | AlertaTurno `get_or_create` referenciando C. Trava FK [nao verificado]. `S/alerta_turno.py:24-25` | [nao verificado] | Não local, `:19-25` | [nao verificado] | Idempotência do `get_or_create`, `:24` | Cron, `:22` |
| Apagar alertas em ensaio | DELETE AlertaTurno. `S/alerta_turno.py:32` | [nao verificado] | [nao verificado] | [nao verificado] | Exige banco de ensaio, `:30-31` | [nao verificado] |
| Resolver cobrança de entrada sincronizada | Ch, transição com pauta → nota → Justificativa UPDATE → fechar disputa. `S/entrada_sincronizada.py:28-64` | Delegado [nao verificado] | Dia, Ch e marcos lidos antes, `:28-34` | Nota, `:39` | Delegada [nao verificado] | Evento, `:19-65` |
| `flip_tipo` | C → Batida, SFU. `S/flip_batida.py:23-24` | `:20` | Parcial, Batida relida `:25`, consulta de competência `:41-45` | Anotar e recomputar, `:51-60`. Forma de despacho [nao verificado] | Trava de C, `:23` | Pessoa ou serviço chamador [nao verificado] |
| Verificar geofence | Escritas AlertaGeofence → push → C, SFU → abrir/anexar Ch. `S/geofence.py:271-320,333-340,357-369` | `:357`, subato de chamado | Não para posto e raio, `:258-292,394-398` | Push síncrono antes desse atomic, `:333-340` | Recusa de nascimento e consulta de Ch vivo, `:359-364` | Batida, `:254-406` |
| Reavaliar chamados geofence | Consulta Posto → retratar Ch. Ordem interna [nao verificado]. `S/geofence.py:433-452` | Delegado [nao verificado] | Não demonstrada, `:433-443` | Log, `:458` | Recusa/retenção da porta, `:455-456` | Comando/evento de cadastro, `:417-424` |
| Fechar pelo marco do colaborador | Leitura CelulaDia → porta de fecho → nota. Ordem interna [nao verificado]. `S/lastro.py:488-498` | `:498` | [nao verificado] | Nota no mesmo ato, `:496-498` | Gate de fecho, `:496` | [nao verificado] |
| Regularizar turno órfão | Justificativa `get_or_create` → UPDATE → nota. Chamados e ausência internos [nao verificado]. `S/regularizacao.py:89-137` | `:87` | [nao verificado] | Nota, `:137` | [nao verificado] | [nao verificado] |
| Triagem, solicitar anuência | C, SFU → atendimento delegado. `S/triagem_batida.py:331-332` | `:331,382` | [nao verificado] | [nao verificado] | `leitura_de_donos_do_ato`, `:331` | Pessoa, `:331-382` |
| Triagem, bloqueio de horário CLT | C, SFU → Ch, com contexto horário/escala. `S/triagem_batida.py:450-479` | `:450` | [nao verificado] | Sessão, `:490` | `leitura_de_donos_do_ato`, `:450` | Pessoa, `:450-494` |
| Triagem, regularizar saída | Justificativa `update_or_create` → portas do atendimento. `S/triagem_batida.py:261-281` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa, `:225-281` |
| Triagem, registrar E/S | Turno, escala e substituição anteriormente lidos → chamada de registro da batida → disputa → geofence/autoresolução. `S/triagem_batida.py:663-727,743-766` | Ordem interna do registro [nao verificado] | Dados anteriores às chamadas, `:663-727` | Geofence e autoresolução após registro, `:765-766` | Caminho sem recusa por horário, `:491-494` | Batida de chão, `:630-779` |
| Autoresolver F2/F4 | Consultar turno, Ch e CelulaDia → transicionar Ch → nota → Justificativa UPDATE. `S/triagem_batida.py:539,589-626` | Delegado [nao verificado] | Não demonstrada, `:539,589-609` | Nota, `:616` | [nao verificado] | Evento da batida, `:526-626,765-766` |
| Retratar batida por humano | `retratar_batida`, após conferir motivo ativo. `S/retratar_humano.py:175-185` | Delegado [nao verificado] | [nao verificado] | [nao verificado] | Conferência de motivo, `:175-180` | Pessoa, `:159-197` |
| Desfazer retratação humana | Anotar batida. Ordem interna [nao verificado]. `S/retratar_humano.py:217` | [nao verificado] | Prazo/status anteriores, `:207-215` | [nao verificado] | Prazo e status, `:207-215` | Pessoa, `:200-220` |
| Cobrar furos sem cobrança | `cartorio.julgar_celula`, com `forcar`. `S/furos_sem_cobranca.py:128` | Delegado [nao verificado] | C buscado antes da chamada, `:127` | [nao verificado] | Delegada [nao verificado] | Serviço público, `:117-132` |
| Vigia de hora | Advisory de sessão por E → julgamento CelulaDia. `S/vigia_de_hora.py:146-150,183,189` | Subato de emissão `:123` | Candidatos/decisão anteriores ao atomic, `:108-124` | Outbox `emitir_evento_celula`, `:124` | Advisory e avaliação temporal, `:146-183` | Cron, `M/vigia_de_hora.py:15,24` |

### Serviços — folha, HE e lavras

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Autorizar HE período, prévia | `autorizar_em_lote` → escrever Pauta. `S/autorizacao_he_periodo.py:277,299-302,244-246` | `:321`, rollback `:323` | Parcial, limite lido antes `:276`, números medidos novamente `:280` | On_commit cancelado pelo rollback, `:316-318` | [nao verificado] | Pessoa, `:306-318` |
| Autorizar HE período, confirmação | `autorizar_em_lote` → escrever Pauta. `S/autorizacao_he_periodo.py:277,299-302` | `:343` | Parcial, `:276-280` | Pauta no atomic, `:226-228`. Recalcular por evento em on_commit, `:316-318` | Comparação do diff, `:345-346` | Pessoa, `:330-339` |
| Lavrar DiaPago | DELETE DiaPago → bulk_create DiaPago. Referência C. `S/dia_pago.py:377-395` | `:393` | Não, monta dados antes, `:377-390` | [nao verificado] | [nao verificado] | [nao verificado] |
| Retratar DiaPago exportado | bulk_update DiaPago → salvar ajuste → bulk_create. `S/dia_pago.py:622-629` | `:618` | Não, lê FechamentoMensal, grade e DiaPago antes, `:545-551,588-605` | Evento da guarda antes do atomic, `:538-540` | Competência guardada, `:535-544` | Comando, `:506` |
| Apurar furo da exportada | UPDATE DiaPago verdadeiro → UPDATE falso. `S/dia_pago.py:761-763` | `:759` | Não, seleciona linhas antes, `:730-748` | Evento dentro, `:764-771` | Rejeição de `furos=None`, `:730` | [nao verificado] |
| Apurar lote HE pendente | MetricaSnapshot SFU → se ausente, advisory transacional → repetir SFU. `S/he_pendente_lavrado.py:275-282` | `:224,286` | Parcial, decisões relidas `:227-230`, limite E anterior `:193` | Revogação anterior ao lote, `:198-205` | Trava do retrato, `:226,275-282` | Serviço público, `:186-235` |
| Decidir ponta pequena | `recusar_ponta_pequena`, após leitura de limite E, motivo e minutos. `S/ponta_pequena.py:89-105` | Delegado, comentário `:25` | Parcial alegada no comentário `:25`, execução completa [nao verificado] | Consumidor do outbox, `:110-118` | Pré-filtro, `:102` | Evento, `:110-118` |
| Lavrar par-relâmpago | C, SFU → MetricaSnapshot `get_or_create` e UPDATE. `S/par_relampago_na_lista.py:131,159,168` | `:116` | Sim para C/E, `:141` | [nao verificado] | Trava de C, `:131` | Serviço público |
| Travar batidas do sinal | E → C → Batidas por PK. A ordem E consta do contrato local, sua aquisição completa nesta chamada [nao verificado]. `S/par_relampago_na_lista.py:172-187` | `:182` | [nao verificado] | [nao verificado] | Trava C e Batidas, `:185-186` | Serviço chamado por atos de par |
| Classificar par novo | Travas do sinal delegadas, sequência integral [nao verificado]. `S/par_relampago_na_lista.py:220-239` | `:220` | C relido por empresa, `:239` | [nao verificado] | [nao verificado] | Serviço público |
| Ratificar retratação pelo cron | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:461` | `:461` | [nao verificado] | [nao verificado] | [nao verificado] | Cron, `:461` |
| Restaurar par | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:482` | `:482` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| Manter par | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:511` | `:511` | [nao verificado] | Reabertura da porta tem on_commit em `:453`. Encadeamento específico [nao verificado] | [nao verificado] | [nao verificado] |
| Medir diff da frota | Recalcular → callback de mutação → recalcular. Travas dependem do callback. `S/diff_frota.py:84-88` | `:72`, rollback `:89` | [nao verificado] | Rollback, `:89` | [nao verificado] | Ensaio, `:72-89` |

### Serviços — Pauta e ContadorPauta

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Sincronizar pautas do esmeril | Escrever Pauta / marcar feita. `S/pautas_do_esmeril.py:76-79` | Delegado [nao verificado] | Não, lê C/Posto e pautas antes, `:27-49,63-74` | [nao verificado] | Comparação das pautas vivas, `:63-68` | `M/pautas_do_esmeril.py:10-16` |
| Sincronizar pautas dos deslogados | Escrever Pauta / marcar feita. `S/pautas_dos_deslogados.py:77-80` | Delegado [nao verificado] | Não, alvo e pautas anteriores, `:62-72` | [nao verificado] | Comparação das vivas, `:65-72` | Serviço público, `:52-86` |
| Sincronizar pautas dos discordantes | Escrever Pauta / marcar feita. `S/pautas_dos_discordantes.py:205,211` | Delegado [nao verificado] | Não, `:187-199` | [nao verificado] | Comparação das vivas, `:189-199` | `M/pautas_discordantes.py:122-124` |
| Revisão semanal de ausência | `escrever_semanal`, delega Pauta. `S/vigia_ausencia.py:277` | Delegado [nao verificado] | Contadores anteriores, `:276` | [nao verificado] | [nao verificado] | Cron semanal, `:265-281` |

A escrita de ContadorPauta foi localizada na porta compartilhada `app/pautas/services.py:382-395`. O encadeamento completo de cada `escrever` e `marcar_feita_pelo_sistema` até o contador permanece [nao verificado].

### Comandos — portas de aplicação, reparação e ensaio

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `alertar_disputas_pendentes` | D, renovar contexto. `M/alertar_disputas_pendentes.py:48` | Delegado [nao verificado] | Não demonstrada, D/C/E lidos antes, `:33-35` | Push direto, `:59,103` | Contexto de idempotência, `:48` | Cron diário, `:28` |
| `aplicar_09_corte_b` | Recalcular frota → restaurar FechamentoMensal, em lote. `M/aplicar_09_corte_b.py:230-251` | `:228` | Dados anteriores à trava, `:202-211` | Snapshot externo prévio, `:219-224` | Competência guardada, `:187-192,232` | Pessoa, `--aplicar`, `:23` |
| `aplicar_09_he_intra` | Restaurar FechamentoMensal. `M/aplicar_09_he_intra.py:147-150` | Aplicação sem atomic externo, `:157-158`. Ensaio, `:161-168` | Medição/delta anteriores, `:99-119,139-147` | Foto anterior, `:125-131` | Interna [nao verificado] | Pessoa, `:157-168` |
| `censo_fase_12x36` | Julgar V → executar V. `M/censo_fase_12x36.py:427-428` | Delegado [nao verificado] | Escala/vínculo e decisão anteriores, `:402-425` | Snapshot prévio, `:398-399` | Decisão de no-op/âncora/template, `:419-425` | Pessoa |
| `curar_ausencia_sem_fim` | `rederivar_fim`, Ausencia. `M/curar_ausencia_sem_fim.py:50` | Delegado [nao verificado] | Candidatas anteriores, `:29-34` | Evento depois, `:60-66` | Dry por padrão, `:42-44` | Pessoa |
| `curar_residuo_bug115` | Renovar contexto Ch. Outro ramo gera CelulaDia → julga → transiciona Ch com pauta → nota. `M/curar_residuo_bug115.py:124-165` | `:123`, ramo do contexto | Não demonstrada, ata/escala e chamados anteriores, `:75-87` | Nota, `:162-165` | Aplicação explícita, `:91` | Pessoa |
| `desvio_o68b`, ensaio | Recalcular FechamentoMensal. `M/desvio_o68b.py:93-99` | `:93`, rollback | [nao verificado] | Rollback, `:95-99` | Ensaio | Pessoa |
| `desvio_o68b`, reversão | Restaurar FechamentoMensal por C ordenado. `M/desvio_o68b.py:194-199` | `:192` | Snapshot anterior, `:195-196` | [nao verificado] | Interna [nao verificado] | Pessoa, `:184-199` |
| `marcar_abandono_provisorio` | Ausencia pela porta `garantir_ausencia`, importada em `M/marcar_abandono_provisorio.py:10`. E e competência importadas em `:24-25`. Sequência efetiva [nao verificado]. | `:22` | [nao verificado] | [nao verificado] | `--apply`, `:18-20` | Comando, `:16` |
| `rederivar_minutos_h06_comp11` | E → C → Ausencia SFU via `_abrir_ato` → editar Ausencia. `M/rederivar_minutos_h06_comp11.py:136-140,168-172`, `S/ausencia.py:118-141` | `M/rederivar_minutos_h06_comp11.py:136` | Sim para Ausencia e identidade, `:140-153`. Derivação integral [nao verificado] | Diário de snapshot dentro, `:164-165`, trilha `:180-187` | Identidade, minutos esperados, carimbo, cerca, alteração de outros campos, `:143-188` | Pessoa, `:197-198` |
| `reverter_situacao_afastado` | Colaborador UPDATE por `gravar`; helper de trava do cadastro chama `trava_na_ordem`. `M/reverter_situacao_afastado.py:73`, `app/colaboradores/services/colaborador.py:81,126-137` | Interno em `gravar`, `app/colaboradores/services/colaborador.py:130` | Parcial. Juiz do afastamento anterior, `M/reverter_situacao_afastado.py:60-67`. Há guarda do cadastro, `app/colaboradores/services/colaborador.py:132-135` | Evento após `gravar`, `M/reverter_situacao_afastado.py:77-80` | Guarda de situação, `app/colaboradores/services/colaborador.py:129-133` | Pessoa, `M/reverter_situacao_afastado.py:54-67` |
| `reabrir_chamados_ausencia_aberta` | Reabrir Ch → nota. `M/reabrir_chamados_ausencia_aberta.py:48-53` | Delegado [nao verificado] | Não demonstrada, Ausencia consultada em `:30-38` | Nota, `:49-53` | Seleção de ausência aberta, `:35-38` | Pessoa, `:44-46` |
| `reconciliar_fantasmas` | Resolver perguntas/disputas → nota → evento. `M/reconciliar_fantasmas.py:271-298` | Delegado [nao verificado] | [nao verificado] | Evento de auditoria, `:283-298` | Recusa de competência entregue, `:273-277` | Comando dry/apply, `:307-311` |
| `marcar_foto_ausente_retro` | C → D abertas → Ch vivos, via emissão de disputa. `M/marcar_foto_ausente_retro.py:96-104`, `app/chamados/services/disputa_emissao.py:577,714` | Delegado [nao verificado] | Candidatas e presença de foto lidas antes, `M/marcar_foto_ausente_retro.py:65-77` | [nao verificado] | Dry por padrão, `:89-93` | Pessoa, `:89-104` |
| `reavaliar_ausencias_lancadas` | Ch, pela porta `reconciliar_por_ausencia`. `M/reavaliar_ausencias_lancadas.py:52-55` | Delegado [nao verificado] | Parcial, repete consulta da porta no apply, `:34,53` | [nao verificado] | Modo alarme impede aplicação, `:26,44-50` | Comando |
| `reconciliar_vinculo` | Retratar Ch. `M/reconciliar_vinculo.py:64-71` | Delegado [nao verificado] | Não demonstrada, lê posto/vínculo e GPS antes, `:31-51` | Evento após retratação, `:72-83` | Premissa morta e dry/apply, `:45-61` | Comando |
| `reconciliar_alertas_geofence` | UPDATE AlertaGeofence. `M/reconciliar_alertas_geofence.py:52` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Comando |
| `zerar_dados_operacionais` | Exclusões de AlertaGeofence → AlertaTurno → PushSubscription → Ausencia → FechamentoMensal → Justificativa → Batida → ImportacaoAEJ → PingGeo. `M/zerar_dados_operacionais.py:85-98`. Exclusões de chamados anteriores [nao verificado]. | `:80` | [nao verifi

[truncado em 20000 de 41881 caracteres]

## 20/12 16:24 · sessao 50fe98de48d5 · - · - · origem=Ronald (tmux)

Complemento a-l. Cada referência abaixo tem prefixo `app/ponto/management/commands/`. Onde há delegação, a sequência interna deve ser completada pela leitura do serviço correspondente ou marcada [não verificado]. Execução simultânea em produção [não verificado].

| Porta | Atos em ordem e referências | Atomic externo | Releitura | Efeito/guarda | Origem |
|---|---|---|---|---|---|
| detectar_ausencias | Chamado.abrir :705; espelhar :756, agrupar :773, contexto :777, repasse disputa :830; fechar via transicionar_com_pauta :850,865,877 → nota :853,868,880 | [não verificado] | Cadastro prévio :599–680, revalidação interna [não verificado] | Vetos :608–639,667, pergunta CSF :863, push direto :790–799 | Cron/pessoa [não verificado] | [nao verificado]
| detectar_cluster_espurio | reconciliar_colab :81 | Delegado | Escala prévia :71 | --apply :69 | Comando |
| detectar_intervalo_ausente | transicionar_com_pauta :143 | Delegado | C/empresa/posto/vínculo prévios :116–118 | CSF :141, dry :110 | Comando |
| detectar_par_relampago | classificar_par_novo :248,261 | Delegado | Escala prévia :230 | dry :228 | Comando |
| detectar_vinculo_divergente | lavrar MetricaSnapshot :29–30,52 | Delegado | Itens prévios :42 | frota/janela :44–51 | Comando |
| diff_janela_he | atualizar_empresa :101,103 | :74 | C/empresa prévios :99 | Ensaio; trava interna [não verificado] | Pessoa |
| diff_janela_he_total | atualizar_empresa :106–107 via diff_frota.medir :109–111 | diff_frota | [não verificado] | rollback :114, JSON após :150 | Pessoa |
| diff_reclassificar_partido | recalcular_fechamento_mes :194; no segundo atomic Empresa NO KEY via travar_entrega :244 (competência guardada, sem veto inicial) → TipoEscala reclassificar_base :255 → recalcular_fechamento_frota :256 | :193,235 | Sim para guarda de competência :245–246; plano anterior :232 | rollback :197, guarda :236–251, snapshot :183–188 | Pessoa |
| escalonar_chamados_supervisao | contexto Chamado :65; marcar_escalonado_dp :104; N2 escalar_urgencia :133 → contexto :139; N3 Disputa :158 → Chamado :162; N4/N5 contexto :178,194 | N2 :132 | Prévia :43–47,58–60; interna [não verificado] | push direto antes :99,115,173,189 | Comando | [nao verificado]
| escalonar_documentos_ausencia | escalonar_aguardando_documento :25–26 | Delegado | [não verificado] | apply :26 | Comando |
| fechar_chamados_ausencia | fechar_chamados_ausencia_decidida :44 | Delegado | Alvos prévios :29 | dry :41–43 | Pessoa |
| fechar_chamados_meio_periodo | transicionar_com_pauta → ch.fechar :110–111 | Delegado | Vínculo ativo prévio :60–61, texto usa template anterior :111 | apply :95–97 | Pessoa |
| fechar_chamados_vinculo_na_lista | transicionar_com_pauta → cancelar :58–60 | Delegado | Lista anterior :33–43 | exige lavra :33–35, apply :53 | Pessoa |
| flip_automatico | flip_tipo :72 (C → Batida em services/flip_batida.py:23–24) → notas Chamado :80–83 | :66 | Tipo e causa prévios :42–46,67–71; interna [não verificado] | push após :87–91 | Comando |
| folga_que_sumiu | recalcular_fechamento_mes :70 | :69 | [não verificado] | rollback :71 | Pessoa |
| gerar_batidas_smoke_motor | semear :107 | :106 | [não verificado] | dry/executar :100–103 | Pessoa |
| gerar_celulas | medir :346 → regenerar hoje :347 → gerar_celulas_periodo :349 → lavrar :353 | :345 | Medida anterior :346 | guardas e locks internos [não verificado] | Comando |
| lavrar_deslogados | MetricaSnapshot.update_or_create :69 → sincronizar pauta :82 | Sem atomic comum visível :65–82 | Apuração anterior :82 | apply :65–67 | Comando |
| lavrar_dias_pagos | recalcular com somente_leitura+lavrar DiaPago :108–109 ou retratar_exportada :125 | Delegado | Decisão exportada antes :106 | hash FM :134–141, risco de escolher ramo antigo e DiaPago distinto do gravado :99–101 | Comando |
| lavrar_estoque_par_relampago | travar_batidas_do_sinal :45 (Empresa→C→Batida pelo serviço) → lavrar :67 | :18 | Sim, Batida e C/empresa/origem :46–48 | dry :14–16 | Pessoa |
| lavrar_he_pendente | apurar_lote :38 | Delegado | Empresa prévia :31 | apply :25 | Comando |
| lavrar_status_competencia | julgar_colab :56–57 | Delegado | Empresa/janela :39–40, C/Células :50–54 prévios | Status entregue informativo :43 | Pessoa |
| lavrar_cxr_do_motor | lavrar :40 | Delegado | Dados prévios :36 | apply :37 | Comando |
| lavrar_teto_do_dia | lavrar :34 | Delegado | Dados prévios :30 | apply :31 | Comando |
| cobrar_furos_sem_cobranca | cobrar :30 | Delegado | Medida anterior :19 | apply :27 | Pessoa |
| emitir_turno_aberto_retroativo | Chamado.abrir :151 | Delegado | Vínculo/ausência prévios :104–109, dedupe :118–125, fim :148 | dry verifica porta :134,138 | Pessoa |
| emitir_furo_retroativo | futura emissão [não verificado] | [não verificado] | Célula/EC :78–80, cobertura :104, classifica :106–115, parcial :126, vínculo :135 | [não verificado] | Pessoa |

`fechar_cobranca_com_lastro` apenas vigia no trecho :52–53,77–83. `alertar_justificativas_sla` leitura :19–20 e push :32. `diff_calculador` neutraliza lavra e usa somente leitura :129–143. [nao verificado]

Inversão adicional confirmada [não verificado]. Possíveis dados antigos: detectar_ausencias, vínculo, posto, cobertura e horário :608–680,845–882; fechar_chamados_meio_periodo, template :60–61,110–111; fechar_chamados_vinculo_na_lista, evidência anterior :33–43,58–60; flip_automatico, tipo/causa :42–46,67–72; emitir_turno_aberto_retroativo, cobertura/horário :104–109,148–151; lavrar_dias_pagos, escolha entre motor e retrato :99–109,125. Nos serviços delegados, guarda e releitura internas [não verificado].

Arquivos com sed a-l: alertar_disputas_pendentes, alertar_justificativas_sla, aplicar_09_corte_b, aplicar_09_he_intra, aplicar_col900, aplicar_janela_he_total, apurar_furo_da_exportada, backfill_b5_insumos, celula_veredito_velho, censo_fase_12x36, curar_ausencia_sem_fim, curar_residuo_bug115, desvio_o68b e todos os nomes da tabela acima, mais diff_calculador, fechar_cobranca_com_lastro. Os trechos de aplicar_col900, aplicar_janela_he_total, apurar_furo_da_exportada, backfill_b5_insumos e celula_veredito_velho foram truncados na entrega da ferramenta, logo [não verificado] além das linhas do anexo. 

Sem sed: ausência_bloqueante_sem_fim, ausencias_sem_efeito_na_celula, batidas_retratadas_por_humano, bordas_realizado, carimbo_gravado, censo_col900, checklist_golive, diff_col900, diff_espelho_alimentacao, diff_passivo_s84, dna_x_batida_real, e6_oraculo, e6_piso_autopsia, esmeril_espelho, faltas_de_hoje_sem_cobranca, furos_sem_cobranca_viva, furos_vetados_por_regua, lavrar_abriu_nao_bateu, __init__. Todos foram incluídos na busca inicial rg, cobertura semântica incompleta.

## 20/12 16:23 · sessao b4a8f8196e89 · - · - · origem=Ronald (tmux)

**Fechamento — leitura parcial, com teto de três comandos atingido.** Referências `F` correspondem a `app/ponto/services/fechamento.py`.

| Porta | Ordem das travas | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `recalcular_fechamento_mes` | Na competência guardada, Empresa (F:1127) → Colaborador (F:1132) → FechamentoMensal (F:1192 ou F:1198, F:1405). Fora desse ramo, mensal (F:1106,1192,1198,1405). FK [nao verificado]. | F:1104,1191 | Parcial: empresa_id (F:1133-1138), insumos carregados antes (F:771,840,859-877,890-901). | Pauta DP no mesmo atomic, conforme F:677-681. Ordem ContadorPauta [nao verificado]. | `ordem_travas`, `competencia_entregue`, `empresa_alterada` (F:1112-1138). | Serviço |
| `recalcular_por_evento`, serializado | Empresa → Colaborador (F:2324-2325) → núcleo acima (F:2263). | F:2322 | Sim, quanto ao colaborador/empresa (F:2326-2328). | `on_commit` (F:2280-2287). | Repetição se empresa mudou (F:2327-2328). | Batida/célula (F:2217). |
| `recalcular_por_evento`, comum | Núcleo acima (F:2249-2264). | F:1104 | Parcial no núcleo, competência derivada antes da trava usando objeto recebido (F:2249-2254). | `on_commit` (F:2284). | Núcleo; falha capturada (F:2273-2277). | HE (app/ponto/portas/he.py:250), folga aceita (app/chamados/services/validacao.py:636). |
| `recalcular_por_evento`, `no_atomic_do_ato` | Núcleo (F:2228-2230). | Atomic do chamador [nao verificado]. | Competência do objeto recebido (F:2227). | Imediato, erro propagado (F:2230-2235). | Núcleo. | Serviço. |
| `recalcular_na_revisao` | Empresa → Colaborador → Batida, segundo contrato documentado (F:2337-2340), depois mensal (F:2357). | Chamador (F:2335-2340). | Sim, F:2349-2350. | Mesmo atomic (F:2339-2340). | Competência exportada (F:2354). | Admin (F:2340). |
| `invalidar_previsto` | UPDATE FechamentoMensal (F:2019). | F:2014. | Não demonstrada. | [nao verificado] | Guarda de competência sem atomicidade com primeira entrega TXT (F:2010,2017). | Signal de escala (app/escala/signals.py:137-151). |
| `invalidar_fechamento` | UPDATE FechamentoMensal (F:2069). | F:2057,2060. | Competência calculada do objeto recebido (F:1976,2058). | Captura falha (F:2076-2080). | Guarda de competência (F:2061); sem atomicidade com primeira entrega (F:2041). | Serviço chamado por ausência, justificativa, célula e view. |
| `restaurar_fechamento` | FechamentoMensal S4U `of=self` (F:1741) → UPDATE (F:1749). | F:1739 | [nao verificado] | [nao verificado] | [nao verificado] | Comandos. |
| `reabrir_lote` | UPDATE FechamentoMensal (F:1666). | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | View (app/ponto/views.py:1449). |
| `reabrir` | Save FechamentoMensal (F:1674). | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Serviço. |
| `_repor_previsto_da_regen` | UPDATE FechamentoMensal (F:1695). | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Serviço interno. |
| `aprovar_lote` / `aprovar` | Mensal referenciado (F:1646). Operação exata [nao verificado]. | F:1650 | [nao verificado] | [nao verificado] | [nao verificado] | Views (app/ponto/views.py:1388, app/folha/views.py:243). |
| `trancar_periodo` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | app/ponto/views.py:1393, F:1759. |
| `reabrir_periodo` | UPDATE FechamentoMensal (F:1808-1811), outras travas [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | app/ponto/views.py:1569, F:1791. |
| `apagar_em_ensaio` | DELETE FechamentoMensal (F:2181). | [nao verificado] | [nao verificado] | [nao verificado] | Banco de ensaio (F:2179-2180). | Comando. |

A possível inconsistência principal é apurar com posto, escala, célula e corte carregados antes da trava, verificando somente se `empresa_id` permanece igual (F:771,840,859-895,1133-1138). Isso pode materializar horas divergentes (F:1215-1220). Ocorrência ou dinheiro efetivamente exportado por essa corrida [nao verificado].

`exigir_colaboradores_travados` encontra Colaborador explicitamente adquirido em F:2325 e F:1132, este último apenas no ramo guardado. Para escritores que somente atualizam mensal (F:1666,1674,1741,2019,2069), a precondição não foi comprovada. A batida agenda o recálculo em `on_commit`, capturando inclusive falha no agendamento (F:2273-2287).

Chamadas localizadas, com corpo parcial ou indisponível devido ao teto:

- `app/ponto/views.py:1278,1388,1393,1449,1569,1797`; `app/folha/views.py:203,243`.
- `app/ponto/portas/celula.py:132,1411,1577`; `app/ponto/portas/he.py:250,549`; `app/ponto/portas/regen_exportada.py:286`.
- `app/ponto/registro_batida.py:276,419,446`; `app/escala/folgas.py:788,839`; `app/escala/signals.py:146`.
- `app/chamados/reconciliador.py:1760`; `app/chamados/services/validacao.py:636,820`; `app/chamados/services/foto_e4b.py:78`.
- `app/ponto/services/ausencia.py:273`; `app/ponto/services/justificativa.py:406,737`.
- Comando principal `app/ponto/management/commands/recalcular_fechamento.py:121-132`, somente `--apply` escreve, e foto JSON posterior (133-146).
- Demais comandos localizados em `app/ponto/management/commands/`: `aplicar_09_corte_b.py:230,249,296`, `aplicar_09_he_intra.py:147`, `lavrar_dias_pagos.py:108`, `folga_que_sumiu.py:70`, `apurar_furo_da_exportada.py:111`, `celula_veredito_velho.py:176`, `plano_b_no_dinheiro.py:110`, `diff_reclassificar_partido.py:194,256,285`, `medir_p95_juiz_unico.py:62`, `desvio_o68b.py:94,197`; `app/folha/management/commands/simular_folha.py:123,130`. Contextos adicionais, recorrência cron e ordem de travas anteriores à chamada [nao verificado].

As lacunas não permitem comprovar inversão completa em produção neste recorte. Foram lidos trechos de `fechamento.py`, chamadas de views, registro de batida, portas HE/célula, signals e comando de recálculo. Os corpos restantes, a cadeia interna de Pauta/ContadorPauta, FKs e os atomic dos demais chamadores ficaram [nao verificado].

## 20/12 16:23 · sessao 0882cd84b55d · - · - · origem=Ronald (tmux)

Leitura de `app/ponto/services/ausencia.py` concluída em três comandos, com 17 portas de serviço identificadas e seus chamadores encaminhados à consolidação.

Achados principais:

- A Empresa é travada condicionalmente, antes do Colaborador, quando nenhum Colaborador está anteriormente travado. `app/ponto/services/ausencia.py:115-125`.
- A alteração de uma ausência existente relê a linha sob `select_for_update(of=('self',))`, conferindo seu colaborador. `app/ponto/services/ausencia.py:128-142`.
- A criação deriva `data_fim` antes das travas e posteriormente relê a admissibilidade do tipo sob `FOR SHARE`. `app/ponto/services/ausencia.py:462,499-509,541-563,91-103`.
- O espelhamento de férias calcula a janela desejada antes de travar os donos. `app/ponto/services/ausencia.py:1608-1626`.
- Backfill e reversão de origem das férias possuem caminhos próprios, sem aquisição explícita da trava de Colaborador. `app/ponto/services/ausencia.py:1935-1964,1983-1986`.

A ordem integral dos chamadores externos, os bloqueios efetivos em produção e a aquisição efetiva das travas de FK permanecem [nao verificado].

## 20/12 16:23 · sessao a56f2f9507d6 · - · - · origem=Ronald (tmux)

Leitura do bloco A, 3 comandos utilizados.

Abreviações de caminho: `S/` = `app/ponto/services/`. As travas delegadas ao núcleo de chamados devem receber as referências desse núcleo verificadas pelo agente principal.

| Porta | Entidades na ordem observada | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| Designar cobertura | INSERT OrdemSubstituicao com titular, substituto, Posto, escala e chamado (`S/cobertura.py:103-115`) → transição Chamado (`:117-128`) → nota (`:138`). Ordem das travas FK [nao verificado] | `:102` | Não, cadastro `:74-77`, disponibilidade `:85-93` | Push síncrono após atomic local `:161-188`, UPDATE ordem `:192` | Disponibilidade, IntegrityError `:145-159`, sem guarda colaborador local | Supervisor POST `:24-34` |
| Declarar cobertura passada | Com nome: INSERT OrdemSubstituicao `S/cobertura.py:298-301` → marcar Pauta feita `:312-314` → transicionar Chamado `:318-327` → nota `:331-337`. Sem nome: chamado → nota → escrever Pauta `:339-350`. Travas FK e internas [nao verificado] | `:292` | Não, escala/marcos `:285-290` | Evento `:302-307` interno, sem push `:260-262` | Temporal e identidade `:280-290`; dedup `:295-296`, `:339`; sem guarda colaborador local | Pessoa `:252-268` |
| Declarar dia, folga | Colaborador `S/declarar_dia.py:190` → `lancar_folga` com ec previamente lido `:191-193` → fechar fio `:205-209` | `:188` | Não para ec `:182` | [nao verificado] | Veto de precedência `:120`, trava C `:190` | Admin `:156-158` |
| Declarar dia, falta | Delega `veredito_celula` `S/declarar_dia.py:213-219` | [nao verificado] | Delegado [nao verificado] | [nao verificado] | Veto anterior `:120`, confirmação retorno `:217` | Admin `:156-158` |
| Autorizar HE período, prévia | `autorizar_em_lote` `S/autorizacao_he_periodo.py:277` → Pauta escrever `:299-302`, `:244-246`. Travas internas [nao verificado] | `:321`, rollback `:323` | Parcial, números medidos novamente `:280`, limite cadastro `:276` antes da porta | On_commit cancelado pelo rollback `:316-318` | Sem guarda C local | Pessoa `:306-318` |
| Autorizar HE período, confirmar | Mesma sequência da prévia | `S/autorizacao_he_periodo.py:343` | Parcial `:276-280` | On_commit `:316-318`, pauta dentro atomic `:226-228` | Comparação diff `:345-346`, sem guarda C local | Pessoa `:330-339` |
| Reconciliar cluster | Fechar chamados `S/cluster_espurio.py:191-193` → abrir chamados `:198-215`, travas delegadas | Sem atomic local `:178-218` | Não demonstrada; situação do objeto `:185`, escala ativa `:187`, pendências `:189` | [nao verificado] | Situação/escala `:185-188`, sem guarda C local | Cron/cartório `:179-181` |
| Tratar legado cluster | Colaborador `S/cluster_espurio.py:281` → reabrir chamado `:289` | `:280` | Sim, relê chamado+colaborador `:283` e universo `:285` | Evento interno `:293-299` | Universo esperado `:264-268`, revalida `:285` | Pessoa, aplicar explicitamente `:241-242` |
| Cobrar supervisão afastado | Pauta escrever `S/afastado_avisa.py:74-79` | Sem atomic local `:46-83` | Não; dedup antes `:62-68` | [nao verificado] | PK e dedup `:54-68`, falhas capturadas `:80-83` | Batida `:93-94` |
| Lançar ausência pelo copiloto | Delega criar_ausencia `S/checar_ausencia.py:45-48` | [nao verificado] | [nao verificado] | [nao verificado] | Delegada [nao verificado] | Pessoa `:44-48` |
| Registrar alerta | AlertaTurno get_or_create, referência Colaborador `S/alerta_turno.py:24-25`, FK real [nao verificado] | [nao verificado] | Não local `:19-25` | [nao verificado] | Idempotência get_or_create `:24` | Cron `:22` |
| Apagar alertas ensaio | DELETE AlertaTurno `S/alerta_turno.py:32` | [nao verificado] | [nao verificado] | [nao verificado] | Exigir banco ensaio `:30-31` | Pessoa [nao verificado] |
| Lavrar DiaPago | DELETE DiaPago `S/dia_pago.py:394` → bulk_create DiaPago `:395`, referência Colaborador `:377`, `:389`, FK real [nao verificado] | `:393` | Dados construídos antes `:377-390` | [nao verificado] | [nao verificado] | [nao verificado] |
| Retratar exportada DiaPago | bulk_update DiaPago `S/dia_pago.py:622` → ajuste save `:626` → bulk_create `:629` | `:618` | Não, FechamentoMensal/grade `:545-548`, DiaPago `:550-551`, ajuste `:588-605` | Evento da guarda `:538-540` antes do atomic | Competência guardada `:535-544`, sem guarda C local | Comando `:506` |
| Apurar furo exportada | UPDATE DiaPago true `S/dia_pago.py:761` → UPDATE false `:763` | `:759` | Não, furos recebidos `:730-734`, linhas/situação NULL lidas `:739-740` | Evento interno `:764-771` | Rejeita furos=None `:730`; sem guarda C local | [nao verificado] |
| Medir diff_frota | Recalcular leitura `S/diff_frota.py:84-85` → callback mutacao `:86` → recalcular leitura `:87-88`, locks variáveis [nao verificado] | `:72`, rollback `:89` | Depende callback [nao verificado] | Rollback `:89` | Sem guarda C local | Pessoa [nao verificado] |

**Inversões candidatas:** cobertura passada com nome percorre Pauta → Chamado, sem nome percorre Chamado → Pauta (`S/cobertura.py:312-327`, `:339-350`). A identidade de linhas conflitantes, aquisição efetiva das travas e concomitância em produção [nao verificado].

**Cadastro antes da trava:**

- Cobertura futura, disponibilidade pode mudar antes do INSERT (`S/cobertura.py:74-103`).
- Cobertura passada, horários/tipo de escala podem ser antigos (`S/cobertura.py:285-301`).
- Folga usa ec lido antes da trava C (`S/declarar_dia.py:182-193`).
- HE usa limite da empresa antes da porta (`S/autorizacao_he_periodo.py:276-278`), âncora da Pauta por `colaborador.empresa_id` (`:239`).
- Cluster pode selecionar situação, escala e célula antigas (`S/cluster_espurio.py:167-175`, `:185-198`), guardas internas da emissão [nao verificado].
- Retrato DiaPago pode copiar abono/previsto/realizado/DSR/banco anteriores (`S/dia_pago.py:545-551`, `:588-629`).
- Furo DiaPago pode sobrescrever linha que concorrente já apurou, filtros UPDATE usam apenas PKs escolhidas antes (`S/dia_pago.py:739-748`, `:761-763`). Ocorrência real [nao verificado].

**Encaixe:** exigir_colaboradores_travados é candidato após trava de C na folga (`S/declarar_dia.py:190`) e legado cluster (`S/cluster_espurio.py:281`), sujeito ao registro de trava do helper. A cobrança afastado faz parte da batida e é tolerante a falha (`S/afastado_avisa.py:49`, `:80-83`, `:93-94`), portanto vedado exigir de modo que recuse a batida. Demais portas sem trava C local dependeriam de garantias do chamador [nao verificado].

**Arquivos:** varredura `rg` em `abriu_nao_bateu`, `adesao`, `afastado_avisa`, `alerta_turno`, `alertas_ausencia`, `atestados_lote`, `autorizacao_he_periodo`, `aviso_da_batida`, `bordas_realizado`, `checar_ausencia`, `cluster_espurio`, `cobertura`, `credito_parcial`, `cxr_na_lista`, `declarar_dia`, `deslogados`, `dia_decidido`, `dia_do_colab`, `dia_pago`, `diagnostico_escala`, `dias_em_aberto`, `diff_frota`, `disputa`, `efeito_ausencia`, `efeito_mensal`. Leitura de janelas nos arquivos da tabela e `efeito_ausencia.py:28-65`. `cxr_na_lista.py:145` escreve MetricaSnapshot, demais arquivos somente varridos por `rg`, ausência absoluta de escritor [nao verificado]. Janelas truncadas pelo retorno do comando limitam a verificação integral.

## 20/12 16:23 · sessao a6afcb0302fc · - · - · origem=Ronald (tmux)

Leitura parcial de serviços concluída em três comandos. Os achados, sequências, referências e lacunas foram enviados ao agente principal. Nenhuma alteração realizada.

O caso confirmado de ordem anteriormente invertida está documentado em `app/ponto/services/flip_batida.py:13-16`. A implementação atual trava Colaborador antes de Batida, em `app/ponto/services/flip_batida.py:20-25`.

O geofence decide pelo posto e raio antes da trava de Colaborador, com esses valores incorporados ao chamado posteriormente. `app/ponto/services/geofence.py:258-292,357-358,394-398`.

A ocorrência simultânea em produção e o impacto financeiro permanecem [nao verificado].

## 20/12 16:23 · sessao 8cc5634875e4 · - · - · origem=Ronald (tmux)

Relato de `cartorio.py` enviado ao agente principal, com referências, portas identificadas, ordens condicionais de trava e lacunas. Consumi os três comandos atribuídos.

A releitura de células está comprovada sob a trava do colaborador, mas o objeto `Colaborador` recebido permanece em uso (`app/ponto/services/cartorio.py:1054`, `1096-1122`, `2211`). A proteção contra inversão Empresa → Colaborador existe na lavra unitária (`app/ponto/services/cartorio.py:2444-2470`, `2528-2532`). A abrangência dessa proteção nos chamadores com `reler_lote=False` permanece [nao verificado].

## 20/12 16:08 · sessao 2f4d987ca152 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar as ordens das seis partes e cruzar os bloqueios por porta | onde: app/folha/views.py:145-157, app/pautas/services.py:295-395, app/colaboradores/fcm.py:50-62

# MAPA-TRAVAS — Leitura de folha

**Hash informado:** `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`. A identificação independente pelo Git ficou [nao verificado], pois a cópia não contém repositório Git.

## 1. Inventário de escritores

A leitura encontrou três ordens relevantes:

- **Empresa → FechamentoMensal**, na exportação. `app/folha/views.py:157,243`.
- **Pauta → ContadorPauta**, no pré-fechamento. `app/pautas/services.py:295,390-395`.
- **Colaborador → Holerite**, condicionalmente, quando o envio de uma notificação encontra um token FCM inválido. `app/colaboradores/services/colaborador.py:164-174`, `app/holerite/servicos.py:110-129`.

### Convenções

- `C` = Colaborador. `E` = Empresa.
- `SFU` = `select_for_update`.
- `NK` = `select_for_update(no_key=True)`.
- As referências iniciadas por `folha/`, `ponto/`, `holerite/` e demais apps são relativas a `app/`.
- As FKs identificadas pelo modelo estão assinaladas na sequência. O momento exato e a ordem física da aquisição das respectivas travas pelo PostgreSQL em produção permanecem [nao verificado].

### 1.1. Exportação, lavra e medição

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `gerar_dominio_txt` | E NK (`folha/export.py:612`) → eventual MetricaSnapshot do pedido SFU (`folha/porta_export.py:1056`) → FechamentoMensal UPDATE em lote (`folha/views.py:243`, `ponto/services/fechamento.py:1627-1630`) → ExportacaoDominio INSERT, FK E (`folha/models.py:77,182`) | `folha/views.py:126,173` | **Parcial.** E carregada antes (`:145`). Colaboradores e fechamentos consultados depois da trava E (`:204-210`), sem trava individual C | Disparo de job por `on_commit` (`folha/porta_export.py:1461`). Auditoria dentro da transação (`folha/views.py:245,291`) | Carimbo verde, integração, estado aberto e layout (`folha/views.py:158-170,239,279`) | Pessoa |
| `regerar_txt_dominio --aplicar` | E NK (`folha/export.py:612`) → ExportacaoDominio INSERT, FK E → ExportacaoDominio anterior UPDATE, FK para substituto (`folha/management/commands/regerar_txt_dominio.py:67,123,127`, `folha/models.py:77,94,162,182`) | Comando `:65` | **Parcial.** Relê E em `:68`. Monta TXT sem trava C (`:90`) | Arquivos anterior e novo escritos dentro da transação (`:82-84,103-105`) | Usuário, motivo, identidade do TXT vigente e layout (`:53-59,90-115`) | Pessoa, comando |
| `lavrar_retrato_folha --apply` | RetratoFolha `update_or_create`, FK E (`folha/management/commands/lavrar_retrato_folha.py:77`, `folha/models.py:343`) | ORM implícito. Limites físicos [nao verificado] | **Não.** Montagem em `:65`, escrita em `:77` | Saída do comando (`:69-71`) | `--apply` (`:72`) | Cron encadeado (`config/crons.py:1774-1776`), também manual |
| `selo_leitores_no_mesmo_numero` | Advisory de sessão por schema/competência/E (`folha/porta_export.py:949-1002`) → MetricaSnapshot pedido SFU (`:1056,1131`), commit dessa fase → medição → E NK condicional → MetricaSnapshot retrato HE SFU, ou advisory transacional se ausente → MetricaSnapshot pedido SFU → carimbo `update_or_create` → UPDATE pedido (`relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43-60,198-201,254-257`, `ponto/services/he_pendente_lavrado.py:275-282`, `folha/porta_export.py:1270,795,1068`) | Atomics da porta e atomic final do comando `:255` | **Parcial.** Resultado medido antes da trava E (`:254-257`). Relavra HE relendo decisões sob trava do retrato (`ponto/services/he_pendente_lavrado.py:287-310`) | Log de recusa (`folha/porta_export.py:1282`, `core/recusa_critica.py:70-84`) | Advisory, estado/tentativa e competência entregue (`folha/porta_export.py:1056-1059,1270-1271`, comando `:44`) | Cron (`config/crons.py:1933`), manual ou filho do clique |
| Serviço `travar_entrega` | E NK (`folha/export.py:611-614`) | Requer atomic do chamador (`:599-611`) | **Não.** Consulta a linha para travá-la (`:612-614`) | Sentinela na conexão (`:618`) | `exigir_entrega_travada` verifica aquisição e precedência quando solicitada (`:650-666`) | Serviço |
| Serviço `abrir_a_porta` | MetricaSnapshot pedido, via vigilância ou criação (`folha/porta_export.py:1448-1461,1056,1109`) | Atomics dos serviços chamados | **Parcial.** Estado do pedido conferido sob trava (`:1056-1059`) | `on_commit` (`:1461`) → subprocesso (`:1490-1494`) | Estado/tentativa | Clique |
| Serviço `pedir` | MetricaSnapshot INSERT ou mudança de estado com SFU e UPDATE (`folha/porta_export.py:1108-1110,1056-1068`) | `:1108,1055` | **Sim**, para o estado do pedido. Cadastro [nao verificado] | Disparo pelo chamador (`:1461`) | Estado/UUID (`:1056-1059`) | Serviço |
| Serviço `assumir` | Advisory mantido pelo chamador → MetricaSnapshot pedido SFU, ou cunhagem da linha (`folha/porta_export.py:1206-1236,1131,1157-1193`) | `:1055,1157` | **Sim**, para o pedido (`:1140,1056-1059`) | Log nas recusas (`:1082`) | Tentativa, estado e exclusão da medição concorrente (`:1206-1236`) | Job |
| Serviço `concluir` | MetricaSnapshot pedido SFU → MetricaSnapshot carimbo `update_or_create` → UPDATE pedido (`folha/porta_export.py:1270-1277,795,1068`) | `:1269` | **Parcial.** Confere tentativa atual. Resultado já medido (`:1257-1277`) | Log de recusa (`:1282`) | Estado/tentativa (`:1270-1271`) | Job |
| Serviço `lavrar` | MetricaSnapshot carimbo `update_or_create` (`folha/porta_export.py:784-819`) | Chamador ou ORM | **Não.** Recebe resultado `r` (`:784`) | [nao verificado] | Dados da tentativa recebida (`:784-819`) | Serviço |
| Serviço `encerrar` | MetricaSnapshot pedido SFU → UPDATE (`folha/porta_export.py:1285-1289,1056-1068`) | `:1055` | **Sim**, estado do pedido | Log de recusa (`:1082`) | Estado/tentativa (`:1056-1059`) | Job |
| Serviço `vigiar` | MetricaSnapshot pedido SFU → UPDATE condicional (`folha/porta_export.py:1333-1340,1056-1068`) | `:1055` | **Parcial.** Estado conferido na escrita. Diagnóstico de vida anterior (`:1313-1340`) | Log (`:1082`) | Estado/tentativa | Job ou clique |
| Serviço `vigiar_abertos` | MetricaSnapshot pedidos, um por mudança de estado (`folha/porta_export.py:1341-1353,1056-1068`) | `:1055`, por mudança | **Parcial.** Confirma estado de cada pedido | Log (`:1082`) | Estado/tentativa | Job |
| Serviço `falhar_ao_assumir` | MetricaSnapshot pedido ou tentativa própria, conforme caminho (`folha/porta_export.py:1292-1311,1183-1193`) | `:1055,1157` | **Parcial** | Recusa/log (`:1073-1082`) | Estado/tentativa | Job |
| `ExportacaoDominio.registrar` | ExportacaoDominio INSERT, FK E e usuário (`folha/models.py:77,81,182`) | Do chamador | **Não.** Recebe conteúdo montado (`:174-187`) | [nao verificado] | Hash do conteúdo (`:176-187`) | Serviço público |
| `ExportacaoDominio.invalidar` | ExportacaoDominio UPDATE e FK para substituto (`folha/models.py:94-96,162`) | Do chamador | **Não.** Instância anterior (`:162`) | Auditoria síncrona (`:163`) | [nao verificado] guarda de trava | Serviço público |

**Observação importante:** MetricaSnapshot possui `escopo_id` inteiro. Sua escrita não prova aquisição de uma FK para Empresa. `inteligencia/models.py:89,104`.

### 1.2. Pré-fechamento e recálculo

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `pre_fechamento --apply` | Quando encerra: Pauta UPDATE (`pautas/services.py:295`) → ContadorPauta `get_or_create`/UPDATE (`:390-395`). Quando cria: Pauta INSERT (`:203-207`) → ContadorPauta (`:390-395`). Cada pauta em transação distinta. Âncora de competência textual (`pautas/models.py:84-88`) | `pautas/services.py:278` para encerrar, `:175` para criar | **Não.** Empresa, bloqueios e gavetas lidos previamente (`folha/management/commands/pre_fechamento.py:45-60,94-112`) | LogAuditoria síncrono dentro do atomic, antes do contador (`pautas/services.py:209,298,407-411`, `core/observ.py:139-152`) | `--apply`, existência de pauta do dia, autor, estado da pauta (`folha/management/commands/pre_fechamento.py:62-66,94-112`, `pautas/services.py:292`) | Cron 05:35 (`config/crons.py:447`) |
| `simular_folha --recalcular` | Na competência guardada: E NK → C NK (`ponto/services/fechamento.py:1127,1132`, `chamados/models.py:3304`). Depois FechamentoMensal SFU/get_or_create ou get_or_create comum→ SAVE/UPDATE (`ponto/services/fechamento.py:1192-1200,1385,1405`), FK C (`ponto/models.py:410-412`) → DiaPago DELETE/INSERT, FK C (`ponto/services/dia_pago.py:393-395`, `ponto/models.py:320`). Condicionalmente Pauta cabeça INSERT → ContadorPauta → filhas INSERT, FK cabeça (`chamados/services/passivo_validado.py:257-263`, `pautas/services.py:203-211,390-395`) | Por colaborador (`ponto/services/fechamento.py:1104-1105`) | **Parcial.** Relê `empresa_id` no ramo guardado (`:1133-1138`). Cadastro, células, vínculos e cálculo anteriores (`:840-880,991-994`). Faltas consultadas no atomic (`:1160`) | Pauta e auditoria síncronas (`:1548`, `pautas/services.py:209`) | Banco de ensaio (`folha/management/commands/simular_folha.py:109-111`, `ponto/registro_batida.py:473-485`). Guarda de entrega da competência 09/2026 (`ponto/services/fechamento.py:39,1111-1138`) | Pessoa/script de ensaio |
| Serviço `instantaneo(recalcular=True)` | Mesma sequência do recálculo acima (`folha/management/commands/simular_folha.py:94-123`) | Por colaborador (`ponto/services/fechamento.py:1104-1105`) | **Parcial**, conforme ramo | Mesmas chamadas do recálculo (`ponto/services/fechamento.py:1548`) | Restrição a ensaio (`folha/management/commands/simular_folha.py:109-111`) | Serviço público |

Na competência diferente da guardada, a sequência do recálculo começa pelo FechamentoMensal, sem a aquisição explícita E → C daquele ramo. `ponto/services/fechamento.py:39,1106-1138,1192-1200`.

### 1.3. Cadastro utilizado pela folha e PDFs

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `lista_rubricas` POST | RubricaDominio `update_or_create` ou DELETE, FK E opcional na criação (`folha/views.py:33-60`, `folha/rubricas.py:27-39`, `folha/models.py:50-61`) | ORM implícito na vinculação | **Não.** E e catálogo lidos antes (`folha/views.py:43-44`, `folha/rubricas.py:23-26`) | Resposta HTTP | Permissão e campos obrigatórios (`folha/views.py:36`, `folha/rubricas.py:20-22`) | Pessoa |
| Serviço `vincular_evento` | RubricaDominio `update_or_create`, FKs E e catálogo (`folha/rubricas.py:27-31`, `folha/models.py:50-61`) | ORM implícito | **Não** (`folha/rubricas.py:23-26`) | [nao verificado] | Evento e código obrigatórios (`:20-22`) | Serviço |
| Serviço `desvincular_evento` | RubricaDominio DELETE (`folha/rubricas.py:35-40`). Trava do pai [nao verificado] | Sem atomic explícito | **Não** | [nao verificado] | [nao verificado] guarda de trava | Serviço |
| `nova_integracao` | EmpresaIntegracao INSERT, FK E (`folha/views.py:502-520`, `folha/services/integracao.py:17-18`, `folha/models.py:233`) | Sem atomic explícito | **Não** | Resposta HTTP | Campos obrigatórios e duplicidade (`folha/views.py:513-517`) | Pessoa |
| `editar_integracao` | EmpresaIntegracao UPDATE (`folha/services/integracao.py:21-25`) | Sem atomic explícito | **Não.** Instância anterior (`folha/views.py:528`) | Resposta HTTP | Permissão (`:524`) | Pessoa |
| `excluir_integracao` | EmpresaIntegracao DELETE (`folha/services/integracao.py:28-29`) | Sem atomic explícito | **Não.** Instância anterior (`folha/views.py:542`) | Resposta HTTP | Permissão (`:538`) | Pessoa |
| Serviço `integracao.criar` | EmpresaIntegracao INSERT, FK E (`folha/services/integracao.py:10-18`, `folha/models.py:233`) | Sem atomic explícito | **Não** | [nao verificado] | Duplicidade (`:14`) | Serviço |
| Serviço `integracao.atualizar` | EmpresaIntegracao SAVE (`folha/services/integracao.py:21-25`) | Sem atomic explícito | **Não** | [nao verificado] | [nao verificado] guarda de trava | Serviço |
| Serviço `integracao.excluir` | EmpresaIntegracao DELETE (`folha/services/integracao.py:28-29`) | Sem atomic explícito | **Não** | [nao verificado] | [nao verificado] guarda de trava | Serviço |
| `importar_catalogo_rubricas` | RubricaCatalogo `get_or_create`, modelo sem FK E (`folha/catalogo_rubricas.py:39-43`, `folha/models.py:261-281`) | ORM implícito | **Não se aplica** a C/E | [nao verificado] | Identidade do catálogo (`folha/catalogo_rubricas.py:39-43`) | Comando |
| `views_rescisao.pdf` POST | RegistroPDFAuditavel INSERT (`relatorios/pdf_base.py:92-104`). Identificação C por inteiro (`relatorios/models.py:45-50`) | [nao verificado] | **Não.** C, E e período lidos antes (`folha/views_rescisao.py:90-102`, `folha/services/rescisao.py:12-16`) | Geração síncrona do PDF (`relatorios/services.py:101-115`) | Data e ação (`folha/views_rescisao.py:88-98`) | Pessoa |

### 1.4. Holerite

O aplicativo `holerite/` tem rota própria em `config/urls.py:33`, imediatamente antes de `folha/` em `:34`. Incluído nesta parte porque o escopo o nomeou expressamente.

**Achado relevante:** a cadeia de notificação pode escrever diretamente Colaborador durante uma operação de holerite.

A cadeia é `holerite/servicos.py:24-45` → `chamados/fcm_utils.py:83-105,30-45` → `colaboradores/fcm.py:33-67` → `colaboradores/services/colaborador.py:164-174`.

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `validar_e_enviar` view | Envio pequeno: eventual C UPDATE por token inválido → Holerite UPDATE (`holerite/servicos.py:110-129`, `colaboradores/services/colaborador.py:164-174`). Envio grande: EnvioHolerite INSERT, FK E → UPDATE Envio (`holerite/views.py:637-644`, `holerite/models.py:244-245`) | Serviço `holerite/servicos.py:144-156` no envio pequeno | **Não.** Seleção dos destinatários anterior (`holerite/views.py:552-582`) | FCM/WebPush síncronos no atomic pequeno. Popen no grande (`holerite/servicos.py:37-41`, `holerite/views.py:652-677`) | Estado, autorização e corte quantitativo (`holerite/views.py:604-644`) | Pessoa, DP |
| Serviço `validar_e_enviar` | Em cada destinatário: eventual C UPDATE → Holerite UPDATE. Mantém aquisições anteriores até o fim do lote (`holerite/servicos.py:110-129,144-156`) | `:144` | **Não** | FCM/WebPush dentro (`:37-41`) | Estado do holerite (`:92-109`) | Serviço |
| Serviço `enviar` | Eventual C UPDATE → Holerite UPDATE (`holerite/servicos.py:110-129`, `colaboradores/services/colaborador.py:164-174`) | Sem atomic próprio (`holerite/servicos.py:76-142`) | **Não** | Push síncrono (`:37-45`) | Aviso, visto e intervalo de reenvio (`:92-109`) | Serviço |
| `reenviar_filtro` | Mesma sequência condicional C → Holerite. No lote grande, EnvioHolerite INSERT/FK E (`holerite/views.py:733-747,637-644`) | Sem atomic próprio de `enviar` (`holerite/servicos.py:76-142`) | **Não** | Push ou Popen (`holerite/views.py:652-677,733-747`) | Visto e intervalo (`holerite/servicos.py:103-109`) | Pessoa |
| `enviar_holerites_em_lote` | EnvioHolerite UPDATE → updates de progresso → eventual C UPDATE → Holerite UPDATE → EnvioHolerite UPDATE final (`holerite/management/commands/enviar_holerites_em_lote.py:42-81`) | Sem atomic global explícito | **Não** | Push síncrono (`:42-81`) | Estado do envio (`:47-50`) | Job disparado pelo DP (`config/crons.py:1492`) |
| `avisar_lote` | Eventual C UPDATE → Holerite UPDATE → LoteHolerite UPDATE (`holerite/views.py:1760-1777`) | Sem atomic explícito | **Não** | FCM síncrono (`:1763-1764`) | `avisado_em`/`forcar` (`:1754-1756`) | Pessoa |
| `lembrar_holerites --apply` | Eventual C UPDATE → Holerite UPDATE (`holerite/management/commands/lembrar_holerites.py:74-104`) | Sem atomic explícito | **Não** | Push síncrono (`:94`) | Dias, teto, assinatura e token (`:74-85`) | Manual até definição de horário (`config/crons.py:1495`) |
| `upload_holerite` | Holerite antigo DELETE, com relação de assinatura → Holerite INSERT, FKs C e E folha (`holerite/views.py:1190-1202`, `holerite/models.py:104-106,119-123,193-195`) | Sem atomic explícito de conjunto | **Não.** C e E lidos em `holerite/views.py:1166` | Arquivo e trilha síncronos (`:1184-1202`) | Disputa, autorização e existência de ciência (`:1143-1146,1173-1182`) | Pessoa |
| `upload_lote_v2` | LoteHolerite INSERT, FK E, ou UPDATE → UPDATE PID (`holerite/views.py:1707-1732`, `holerite/models.py:12-15`) | Sem atomic explícito | **Não** | Popen (`holerite/views.py:1638-1670,1731`) | Estado publicado (`:1704-1706`) | Pessoa |
| `processar_lote_holerite` | Lote SFU → UPDATE e commit → motor de publicação → Lote SFU → UPDATE final (`holerite/management/commands/processar_lote_holerite.py:53-69,91-94,124-147`) | `:53,124`, mais atomic do motor | **Parcial.** Estado do lote relido sob trava. Cadastro C/E anterior ao motor | Progresso fora (`:71-83`), evento após (`:149`) | Estado e PID (`:55-62`) | Job DP (`config/crons.py:1490`) |
| Serviço `motor.processar`, publicação | Lote INSERT/UPDATE, FK E → Holerite UPDATE de anexo → Holerite INSERT, FKs C/E/Lote → Lote UPDATE (`holerite/motor.py:424-433,469-485,503-511`, `holerite/models.py:12-15,104-106,119-123,171-173`) | `holerite/motor.py:409` | **Parcial.** Mapa CNPJ relido sem trava (`:451`). Casamento de C anterior (`:334`) | Arquivos dentro da transação (`:405-409,481,507`) | Ciência (`:440-448`) | Serviço/job |
| `backfill_empresa_folha --apply` | Holerite UPDATE, FK E (`holerite/management/commands/backfill_empresa_folha.py:56-57`, `holerite/models.py:119-123`) | Por holerite (`:55`) | **Não** (`:34-49`) | Trilha dentro (`:58-60`) | Empresa folha inicialmente nula (`:35`) | Manual (`config/crons.py:1494`) |
| `ver_holerite` | Holerite UPDATE de visto (`holerite/views.py:1296,1325-1357`) | Sem atomic explícito | **Não** | Entrega do documento (`:1325-1357`) | Titularidade e visto condicional (`:1296,1325-1357`) | Pessoa |
| `api_holerite_download` | Holerite UPDATE de visto (`api/views.py:1196,1225-1235`, `holerite/views.py:1296`) | Sem atomic explícito identificado | **Não** | Entrega do documento | Titularidade/entrega (`api/views.py:1196-1235`) | Pessoa, API |
| `confirmar_ciencia` | AssinaturaHolerite `get_or_create`, FK Holerite (`holerite/views.py:1508-1550`, `holerite/models.py:193-195`) | ORM implícito | **Não** | [nao verificado] | Titularidade, entrega e idempotência (`:1508-1550`) | Pessoa |
| `api_holerite_ciencia` | AssinaturaHolerite `get_or_create`, FK Holerite (`api/views.py:1239-1292`, `holerite/models.py:193-195`) | ORM implícito | **Não** | [nao verificado] | Titularidade, entrega e idempotência (`api/views.py:1239-1292`) | Pessoa, API |
| `estado_envio` | EnvioHolerite UPDATE quando detectado job morto (`holerite/views.py:689,723-728`) | Sem atomic explícito identificado | **Não** | Resposta HTTP | Estado do job (`:723-728`) | Pessoa, polling |
| `estado_lote` | LoteHolerite UPDATE quando detectado job morto (`holerite/views.py:1609,1627-1633`) | Sem atomic explícito identificado | **Não** | Resposta HTTP | Estado do job (`:1627-1633`) | Pessoa, polling |

## 2. Pares de portas com ordem invertida

**Nenhum par com inversão inequívoca entre duas entidades-alvo foi comprovado nesta parte.** Os pares que merecem cruzamento com as demais partes são os seguintes.

| Par | Sequência da primeira | Sequência da segunda | Conclusão e alcance simultâneo |
|---|---|---|---|
| Exportação × job de medição | E → MetricaSnapshot pedido (`folha/views.py:157-158`, `folha/porta_export.py:1056`) | MetricaSnapshot pedido, commit → E → retrato HE → pedido → carimbo (`relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43-60,254-257`) | A primeira aquisição do pedido pelo job termina antes da aquisição de E. Inversão E/MetricaSnapshot não demonstrada. Ambas possuem entrada configurada no código.

[truncado em 20000 de 34890 caracteres]

## 20/12 16:08 · sessao b3b6f5c67e1d · - · - · origem=Ronald (tmux)

15 comandos executados, exclusivamente de leitura. Referências abreviadas na tabela `V = app/api/views.py`, `K = app/api/views_core.py`. Ordem central `C → D → Ch → P` corresponde a Colaborador, DisputaSupervisao, ChamadoColaborador e PerguntaDisputa (`app/chamados/models.py:3304,3315,3331,3338`).

| Porta | Ordem das travas e escritas | Atomic | Releitura | Efeitos e guarda | Ator |
|---|---|---|---|---|---|
| `api_bater_ponto`, V:394/K:378 | INSERT Batida `app/ponto/registro_batida.py:223`, FK C `app/ponto/models.py:27`. Signal síncrono `app/ponto/signals.py:167` → Empresa → C → CelulaDia UPDATE `app/ponto/services/cartorio.py:1073-1101`, `app/ponto/portas/celula.py:1563-1564`. Reconciliador C→D→Ch→P `app/chamados/reconciliador.py:726-744`. Após commit Empresa→C→Fechamento `app/ponto/services/fechamento.py:2322-2326,1192,1385`. Atos posteriores Ch leve V:706/K:695 → C→Ch INSERT `app/chamados/models.py:1164,1196`. Disputa V:756/K:745 → C→D→Ch `app/chamados/services/disputa_emissao.py:714,577-579,619,643`. Foto V:763/K:752 → FotoBatida INSERT → C→Batida `app/ponto/registro_batida.py:463,347-348`. Geofence V:772/K:761 → alerta INSERT e C `app/ponto/services/geofence.py:271,357-358`. Cobrança de entrada V:783/K:772 → Justificativa UPDATE `app/ponto/services/entrada_sincronizada.py:47`. | Atomics do cartório, fechamento e chamados nas linhas citadas. | Parcial. Célula e empresa relidas. Contexto da batida formado anteriormente V:659-760. | Outbox célula `app/ponto/portas/celula.py:1514`, fechamento `on_commit` `app/ponto/services/fechamento.py:2282-2284`. Dedup e colisão `app/ponto/registro_batida.py:186-219`. Batida inviolável. | Pessoa |
| `api_upload_foto`, V:828/K:807 | C→Batida `app/ponto/registro_batida.py:347-348,380`, depois FotoBatida update_or_create :468. C→resposta P `app/api/foto_recebida.py:75-86`, `app/chamados/services/disputa_emissao.py:1917-1937`. Segundo ato C→D→Ch→P validação `app/api/foto_recebida.py:92-96`, `app/chamados/services/validacao.py:284,756`. Aparar/fechar D :125-132 e `app/chamados/models.py:2516-2522,2314,2348`. | Cada etapa com atomic próprio citado. | Sim, predicados :65-79,92-96, pergunta/disputa relidas :1923,1928. | Exigir :1922, outbox decisão `app/chamados/models.py:5321-5329`. Materialização subsequente [nao verificado]. | Pessoa |
| `api_ausencias`, V:1657 | E→C→Ausencia→TipoAusencia FOR SHARE→INSERT `app/ponto/services/ausencia.py:122,125,541,550-562,91-100,732`. FK C/Ch `app/ponto/models.py:748,791`. Signal célula `app/ponto/signals.py:180-185`. Anexo V:1822 E→C→Ausencia :137-140,1230. Chamado V:1826 → `app/ponto/services/ausencia.py:985`, `app/chamados/models.py:998-1070`. | Ausência :499, anexo :369-376. | Parcial, ausência e tipo relidos, empresa vem do objeto :503. | Arquivo dentro da escrita :714-737, limpeza :512, push direto :1006. Guarda precedência, constraint, donos. | Pessoa |
| `api_ausencia_documento`, V:3023 | E→C→A UPDATE `app/ponto/services/ausencia.py:369-376,137-140,1230` → atos separados C→Ch `app/chamados/services/contexto.py:101-104`, `texto.py:31-36`, `app/chamados/models.py:529-540`; Followup INSERT `nota.py:103`. | Atomics individuais. | Parcial, status/doc relidos :1223-1229. Contexto e texto calculados antes `contexto.py:97-100`, `texto.py:28-30`. | Arquivo/trilha :1230-1234, guardas da ausência. | Pessoa |
| `api_justificativas`, V:1914 | C→D→Ch `app/ponto/services/justificativa.py:71-72` → Ch novo :102-120 → Justificativa select_for_update :132 ou UPDATE/INSERT :166,168 → signal célula `app/ponto/signals.py:197-205`. | Justificativa :71. | Parcial, turno consultado sob C :79-92 usando objeto Colaborador prévio, J relida :132. | Outbox célula :1563-1564/1514. Recusa nascimento :73 e guardas :139-155. | Pessoa |
| `api_abrir_chamado`, V:2042 | C→Ch INSERT `app/chamados/models.py:1164,1196`; Followup INSERT posteriormente `app/chamados/services/nota.py:103`, V:2106. | Gate :1156. | Parcial, recusa nascimento :1165 sob C, classificação, nome e empresa anteriores V:2050-2114. | Outbox eventual :1198-1200, push direto V:2108-2120. Guarda recusa/veto :1165-1184. | Pessoa |
| `api_chamados_v2`, V:954 | Followup INSERT POST `app/chamados/services/nota.py:103,107`; GET UPDATE :126-132. | Sem atomic externo, idempotência :106. | Não, pertencimento V:970-972 antes da escrita. | Aviso direto V:976. Guarda de pertencimento. | Pessoa |
| `api_disputa_responder`, V:2540 | C→Ch→Decisao/P `app/chamados/services/disputa_emissao.py:1657,1669`, `app/chamados/models.py:5322-5329`. D explícita e sequência da materialização [nao verificado]. | :1654. | Sim, pergunta :1662, opções :1675, dono :1671 e vitalidade :1690-1694. | Exigir :1658, outbox :5321-5329. | Pessoa |
| `api_solicitar_correcao_disputa`, V:2628 | C→D→Ch `app/chamados/models.py:2791` → Decisao/P `app/chamados/services/disputa_emissao.py:1847,1851,1888-1892` → D UPDATE :2815 (já travada). | Models :2788. | Sim, D/limite :2795-2809. | Outbox :1857/1891, nota após atomic :2819-2824. Exigir :1852. | Pessoa |
| `api_registrar_fcm`, V:2377/K:975 | UPDATE C em lote `app/colaboradores/fcm.py:51-59` → `app/colaboradores/services/colaborador.py:173`, depois UPDATE C alvo V:2399/K:997 → serviço :136. | Sem atomic conjunto. | Não, pks/token anteriores. | Trilha :60-65, guarda whitelist :110-116, guarda situação inaplicável :130. | Pessoa |
| `api_logout`, V:2406 | UPDATE C fcm_token V:2417 → serviço Colaborador :136. | Sem atomic explícito. | Não. | Guarda whitelist, sem exigir C. | Pessoa |
| `api_device_register`, V:2669/K:1004 | Device `app/colaboradores/services/aparelho.py:16-52`, depois UPDATE C plataforma V:2718,2729/K:1053,1064 → Colaborador :136. | Sem atomic C :105-107,130. | Não, plataforma decidida anteriormente. | Push DP direto V:2732/K:1067. Guarda whitelist. | Pessoa |
| `api_trocar_senha`, V:2845/K:1180 | Credenciais usuário V:2894/K:1229, depois UPDATE C V:2899/K:1234 → Colaborador :136. | Sem atomic explícito C. | Não. | Guarda whitelist. | Pessoa |
| `api_regularizar_turno`, V:2783/K:1118 | Justificativa get_or_create/UPDATE `app/ponto/services/regularizacao.py:89,104` → signal célula `app/ponto/signals.py:197-205` → garantia Ausencia :116 → E→C→A `app/ponto/services/ausencia.py:122-125,541,732`; Ch analisar :133-139. | Regularização :87. | Não, turno órfão/dia antes do atomic :47-66. | Guardas do turno anteriores, guardas próprias da ausência, trilha :145. | Pessoa |
| `api_regularizacao_responder`, V:2943/K:1278 | Regularizacao UPDATE recusa `app/chamados/services/regularizacao_ext.py:271` ou confirmação :367, depois C lote→D→Ch→P :110,115, items UPDATE :144,167,192, Batida :223/348, reg :204. | Materialização :104, confirmação anterior. | Parcial, fecho relido :111-114, situação reg anterior :365. | Mensal on_commit da batida; guarda UniversoMudouSobATrava :112-114. | Pessoa |
| `api_ping_geo`, V:2238/K:836 | PingGeo INSERT V:2337/K:935, FK C [nao verificado]. | Sem atomic explícito. | Não, posto/geo calculados anteriormente V:2311-2337. | Push direto V:2361/K:959, sem guarda C. | Pessoa | [nao verificado]
| `api_mensageria_push`, `app/api/views_mensageria.py:491` | Push FCM :508, fallback :518, limpeza eventual C conforme `app/colaboradores/fcm.py:3-8,57-59`, corpo FCM [nao verificado]. | [nao verificado] | Cadastro anterior :505. | Push direto, token HTTP :493. | Serviço mensageria |

**Inversão adicional** J→C no regularizar turno (`app/ponto/services/regularizacao.py:89,104` → signal `app/ponto/signals.py:197-205` → cartório :1100) versus C→J na justificativa (`app/ponto/services/justificativa.py:72,132`). Ambas portas API, concorrência efetiva em produção [nao verificado].

**Decisões pré-trava** regularização pode gravar justificativa/ausências apesar de saída concorrente fechar turno (regularizacao :47-66,89-116). FCM pode apagar token renovado entre seleção e update (`app/colaboradores/fcm.py:51-59`). Contexto de chamado pode sobrescrever JSON com fotografia anterior (`app/chamados/services/contexto.py:97-104`). Confirmação regularização externa usa status anterior (`app/chamados/services/regularizacao_ext.py:365-367`).

**Guarda** cabe nas portas que já detêm C no mesmo atomic, como criação chamado, justificativas, validação, correção. FCM, logout, senha, dispositivo, nota isolada, pauta pura e confirmação externa anterior ao materializador não detêm C registrada. A batida de chão permanece inviolável (`app/ponto/registro_batida.py:240-242`).

**Arquivos varridos:** `app/api/{views.py,views_core.py,views_mensageria.py,urls.py,urls_core.py,login_helpers.py,foto_recebida.py,credencial.py,corpo_recebido.py,hora_do_aparelho.py}`. Todos cinco comandos em `app/pautas/management/commands/`.

**Pendências:** leitura integral dos serviços chamados de geofence/detecção/anomalia/entrada_sincronizada/push, login, fluxos holerite/aviso, materialização de pergunta/validação, cascatas completas de signals, consultas GET da mensageria com possíveis efeitos indiretos, migrações FK/deferral. Alcance real e montantes em produção [nao verificado]. [nao verificado]

Cron `lavrar_pautas` */5 --apply (`app/config/crons.py:417`); suporte_hasner cron somente `--fila` :809. Folga/pago atos únicos :912/918; pauta dia ato de deploy :1367. Pautas foram anteriormente comunicadas com referências.

## 20/12 16:05 · sessao 9dd78f80614c · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: conferir as chamadas transitivas pendentes | onde: app/chamados/services/silencio_isentos.py:41-49

O lote de silenciamento adquire Colaborador e Chamado por item, enquanto o protocolo de backfill adquire previamente o conjunto de colaboradores. Há divergência de ordem demonstrada no código. A ocorrência simultânea e seus efeitos em produção permanecem [nao verificado]. (`app/chamados/models.py:3304,3331`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:240-261`).

Entreguei ao agente principal o inventário dos comandos, referências das travas, guardas, decisões anteriores à aquisição, efeitos externos, configuração dos crons e arquivos pendentes. Limite de 17 comandos de leitura atingido.

## 20/12 16:05 · sessao 220b6d5bc357 · - · - · origem=Ronald (tmux)

### Exportação, lavra e porta de exportação

| Porta | Ordem de travas/escritas | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `gerar_dominio_txt` | Empresa `NO KEY UPDATE` (export.py:612) → eventual MetricaSnapshot do pedido (porta_export.py:1056) → FechamentoMensal UPDATE em lote (views.py:243; ponto/services/fechamento.py:1630) → ExportacaoDominio INSERT, FK Empresa (models.py:77,182) | views.py:126,173 | Parcial. Empresa carregada antes (views.py:145), colaborador e fechamento lidos depois (204–210), sem trava individual | Job em `on_commit` (porta_export.py:1461), auditoria dentro (views.py:245,291; core/observ.py:137–152) | Carimbo verde, integração, status aberto e validação layout (views.py:158–170,239,279) | Pessoa |
| `regerar_txt_dominio --aplicar` | Empresa (export.py:612) → ExportacaoDominio INSERT/FK Empresa → UPDATE anterior/FK substituto (regerar_txt_dominio.py:67,123,127; models.py:77,94,162,182) | regerar_txt_dominio.py:65 | Parcial. Relê Empresa :68; sem trava C | Arquivos anterior e novo dentro da transação :82–84,103–105 | Usuário/motivo, identidade TXT vigente, layout :53–59,90–115 | Pessoa, comando |
| `lavrar_retrato_folha --apply` | RetratoFolha `update_or_create`, FK Empresa (management/commands/lavrar_retrato_folha.py:77; models.py:343) | Implícito no ORM; execução efetiva [nao verificado] | Não, monta antes :65 | stdout :69–71 | `--apply` :72 | Cron config/crons.py:1774; comando manual |
| `selo_leitores_no_mesmo_numero` | Advisory sessão (porta_export.py:992) → pedido MetricaSnapshot, atomic próprio :1056,1131 → solta pedido antes de medir → Empresa condicional → retrato HE Metrica (advisory xact se inexistente) → Metrica pedido → Metrica carimbo → UPDATE pedido. relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43–60,198–201,254–257; ponto/services/he_pendente_lavrado.py:275–282; porta_export.py:1270,795,1068 | Atomic final comando :255, atomics internos da porta | Parcial. Medição :254 antes de Empresa; `janela_he_ativa` :40 antes de trava; relavra :287–310 relê decisões sob retrato | Recusa em log (porta_export.py:1282; core/recusa_critica.py:70–84), stdout | Advisory, CAS tentativa/estado, competência entregue (comando :44) | Cron config/crons.py:1933, manual ou filho do clique |
| `abrir_a_porta` / `pedir` | MetricaSnapshot do pedido via INSERT ou SFU + UPDATE (porta_export.py:1109,1056–1068) | porta_export.py:1108,1055 | Sim, estado do pedido sob CAS; cadastro não relido | `on_commit` :1461, subprocess :1490–1494 | Estado/UUID :1056–1059 | Serviço, chamado pelo clique |
| `vigiar` / `vigiar_abertos` / `encerrar` | MetricaSnapshot pedido (porta_export.py:1056–1068,1285–1289,1333–1353) | porta_export.py:1055 | Estado/UUID conferido sob trava :1056–1059 | Log :1082 | CAS tentativa/estado | Serviços, medição ou clique |
| `concluir` / `lavrar` | MetricaSnapshot pedido → carimbo por `update_or_create` → UPDATE pedido (porta_export.py:1270–1277,795,1068) | :1269 | Sim para estado do pedido, resultado medido antes | Log :1282 | Tentativa/estado :1270–1271 | Serviços do job |
| `lista_rubricas` vincular | RubricaDominio `update_or_create` → FK Empresa opcional e catálogo (views.py:53; rubricas.py:27; models.py:50–61) | Implícito ORM | Não: catálogo lido em rubricas.py:23–26 | Resposta views.py:54 | Evento e código obrigatórios rubricas.py:20–22 | Pessoa / serviço público |
| `lista_rubricas` desvincular | DELETE RubricaDominio (views.py:56; rubricas.py:38–39), trava do pai [nao verificado] | Sem atomic explícito | Não | Resposta views.py:58 | Permissão views.py:36 | Pessoa / serviço público |
| `nova_integracao` | EmpresaIntegracao INSERT → FK Empresa (views.py:520; services/integracao.py:17–18; models.py:233) | Sem atomic explícito | Não | Resposta view | Duplicidade e campos obrigatórios (views.py:513–517) | Pessoa / serviço público |
| `editar_integracao` / `excluir_integracao` | UPDATE/DELETE EmpresaIntegracao (services/integracao.py:24,29), FK pai efetivamente travada [nao verificado] | Sem atomic explícito | Não, instância lida antes (views.py:528,542) | Resposta view | Permissão views.py:524,538 | Pessoa / serviço público |

`MetricaSnapshot.escopo_id` é inteiro, não FK Empresa (inteligencia/models.py:89). O serviço `travar_entrega` exige atomic, trava Empresa e registra sentinela (export.py:599–618), e `exigir_entrega_travada` verifica registro e, quando solicitado, precedência sobre o colaborador (650–666).

**Inversão** entre clique e job não encontrada nas sequências lidas. O clique trava Empresa antes do pedido. O job assume o pedido em uma transação anterior e adquire Empresa na transação final, antes do pedido/carimbo (views.py:157–158; porta_export.py:1055–1068; selo_leitores_no_mesmo_numero.py:254–257). Coincidência em produção [nao verificado].

**Cadastro potencialmente envelhecido.** Matrícula, rescisão, âncora 12x36, rubricas e números/datas de falta entram na decisão ou TXT (export.py:825–854,925–962,985–990). Alteração concorrente pode alterar inclusão, matrícula, valores, dias e carimbo de aprovação. Os serviços de rubricas e integração não seguem `travar_entrega` (rubricas.py:17–40; services/integracao.py:10–29). Nenhum dinheiro errado efetivamente entregue é demonstrado [nao verificado].

**Guarda de colaboradores.** Nenhuma das portas examinadas adquire e registra a trava individual C por `trava_na_ordem`; aplicar `exigir_colaboradores_travados` não seria uma verificação satisfeita pelas travas existentes (export.py:612–618; fechamento.py:1627–1630; chamados/models.py:3302–3306). Nos serviços exclusivos de pedido/carimbo Metrica, integração e rubricas, o alvo cadastral C nem sequer é necessário para a escrita demonstrada.

**Varridos:** export.py, porta_export.py, models.py, views.py, views_retrato.py, retrato_folha.py, admin.py, rubricas.py, catalogo_rubricas.py, services/integracao.py, services/vigia_txt.py, services/vigia_pausa.py, vigia_retido_calado.py, comandos regerar_txt_dominio, lavrar_retrato_folha e vigias TXT, pausa e retido calado. Chamadas seguidas até fechamento, HE pendente, trava de chamados, MetricaSnapshot, auditoria e comando selo_leitores_no_mesmo_numero.

**Pendências:** montagem interna completa do retrato, trechos de cálculo de `medir`, `classificar_export`, `fora_da_folha`, censos dos vigias e demais leitores auxiliares [nao verificado]. Os vigias leem censo e escrevem saída/alarme, conforme seus `handle` (vigiar_txt_dominio.py:52–117; vigiar_pausa_export.py:36–55; vigiar_retido_calado.py:30–42), sem escrita de entidade explícita nesses trechos.

## 20/12 16:05 · sessao 825fcc1f08f2 · - · - · origem=Ronald (tmux)

**Holerite** está em app separado (`app/config/urls.py:33-34`), incluído nesta leitura por solicitação expressa. A principal escrita em entidade-alvo é a remoção condicional de token FCM em Colaborador, inclusive durante uma transação de envio.

| Porta | Entidades e ordem | Atomic | Releitura sob trava | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `validar_e_enviar` | Por destinatário, eventual UPDATE Colaborador por token inválido, UPDATE Holerite (`app/chamados/fcm_utils.py:88-94`, `app/colaboradores/fcm.py:50-62`, `app/colaboradores/services/colaborador.py:164-174`, `app/holerite/servicos.py:110-129`). | `app/holerite/servicos.py:144` | Não | FCM e WebPush síncronos no atomic (`servicos.py:37-41`) | `avisado_em`, sem guarda registrada (`servicos.py:92-109`) | DP (`app/holerite/views.py:604-618`) |
| `reenviar_filtro` | Mesma cadeia condicional acima (`app/holerite/views.py:733-747`). | `enviar` sem atomic próprio (`servicos.py:76-142`) | Não | Push síncrono | Visto e intervalo de reenvio (`servicos.py:103-109`) | DP |
| `validar_e_enviar`/`reenviar_filtro`, acima do corte | INSERT EnvioHolerite → FK Empresa (`views.py:637-642`, `models.py:244-245`), depois UPDATE Envio (`views.py:643-644`). | Sem atomic explícito | Não | Popen (`views.py:652-677`) | Corte quantitativo (`views.py:634-636`) | DP |
| `enviar_holerites_em_lote` | UPDATE Envio, leitura dos destinatários, UPDATE Envio por progresso, eventual UPDATE Colaborador FCM, UPDATE Holerite, UPDATE Envio terminal (`management/commands/enviar_holerites_em_lote.py:42-81`, cadeia FCM acima). | Sem atomic global explícito | Não | Push síncrono | Estado do envio (`:47-50`) | Job disparado pelo DP (`app/config/crons.py:1492`) |
| `avisar_lote` | Eventual UPDATE Colaborador FCM → UPDATE Holerite → UPDATE Lote (`views.py:1760-1777`). | Sem atomic explícito | Não | FCM síncrono (`:1763-1764`) | `avisado_em`/`forcar` (`:1754-1756`) | DP |
| `lembrar_holerites --apply` | Eventual UPDATE Colaborador FCM → UPDATE Holerite (`management/commands/lembrar_holerites.py:74-104`). | Sem atomic explícito | Não | Push síncrono (`:94`) | Dias, teto, estado de assinatura, token (`:74-85`) | Manual até definição de horário (`app/config/crons.py:1495`) |
| `upload_holerite` | DELETE Holerite antigo → INSERT Holerite, FK Colaborador e Empresa (`views.py:1190-1202`, `models.py:104-106,119-123`), ordem SQL dos checks [não verificado]. | Sem atomic explícito de conjunto | Não | Arquivo e trilha síncronos (`views.py:1184-1202`) | Disputa, autorização, existência de ciência (`:1143-1146,1173-1182`) | DP |
| `upload_lote_v2` | INSERT Lote → FK Empresa (`views.py:1723-1729`, `models.py:12-15`), ou UPDATE Lote (`views.py:1707-1711`), depois UPDATE PID. | Sem atomic explícito | Não | Popen (`views.py:1638-1670,1731`) | Estado publicado (`:1704-1706`) | DP | [nao verificado]
| `processar_lote_holerite` | 1º atomic S4U Lote → UPDATE Lote (`management/commands/processar_lote_holerite.py:53-69`), termina; chama motor (`:91-94`); 3º atomic S4U Lote → UPDATE Lote (`:124-147`). | `:53,124`, mais atomic do motor abaixo | Parcial, estado Lote relido, donos não | Progresso fora do atomic (`:71-83`), evento após (`:149`) | Estado e PID (`:55-62`) | Job DP (`app/config/crons.py:1490`) |
| `motor.processar`, publicação | INSERT/UPDATE Lote, FK Empresa (`motor.py:424-433`, `models.py:12-15`), UPDATE Holerite anexo (`motor.py:469-485`), INSERT Holerite (`:503-507`, FK Colaborador, Empresa, Lote `models.py:104-106,119-123,171-173`), UPDATE Lote (`motor.py:511`). Ordem exata dos checks FK [não verificado]. | `motor.py:409` | Parcial. Mapa CNPJ relido sem trava (`:451`); match prévio (`:334`) | Arquivos dentro da transação (`:405-409,481,507`) | Ciência consultada (`:440-448`) | Serviço público/job |
| `backfill_empresa_folha --apply` | UPDATE Holerite, FK Empresa (`management/commands/backfill_empresa_folha.py:56-57`, `models.py:119-123`). | Atomic por Holerite (`:55`) | Não (`:34-49`) | Trilha dentro (`:58-60`) | `empresa_folha` inicialmente nula (`:35`) | Manual (`app/config/crons.py:1494`) |

**Achados adicionais:**

- A limpeza FCM consulta os PKs com token recusado, perde a igualdade com o token original no novo queryset, e atualiza qualquer token não vazio desses PKs. Pode remover token substituído durante o intervalo (`app/chamados/fcm_utils.py:41`, `app/colaboradores/fcm.py:50-62`).
- O upload avulso usa a empresa do cadastro lido antes do INSERT e pode gravar empresa de folha antiga caso ocorra transferência concorrente (`app/holerite/views.py:1166,1192-1202`). A guarda de disputa lê `colaborador_id` no POST enquanto o corpo usa `colaborador` (`:1143,1153`, `app/colaboradores/mixins.py:292-313`).
- O lote casa nome/CPF e empresa antes do atomic (`app/holerite/motor.py:200-259,334,409`), podendo publicar com associação desatualizada.
- O backfill pode carimbar empresa desatualizada (`app/holerite/management/commands/backfill_empresa_folha.py:34-57`).
- O ato de ciência web/API verifica titular e entrega, cria Assinatura com FK Holerite, sem FK direta Colaborador (`app/holerite/views.py:1508-1550`, `app/api/views.py:1239-1292`, `app/holerite/models.py:193-195`). A leitura web/API atualiza visto em Holerite (`app/holerite/views.py:1296,1339`, `app/api/views.py:1225-1235`).
- Polling `estado_envio` e `estado_lote` pode UPDATE Envio/Lote em caso de job morto (`app/holerite/views.py:689,723-728,1609,1627-1633`), sem alterar as respectivas FKs.
- PDF de rescisão usa Colaborador e Empresa lidos previamente (`app/folha/views_rescisao.py:90-102`, `app/folha/services/rescisao.py:12-16`). Persiste RegistroPDFAuditavel sem FK real ao Colaborador (`app/relatorios/services.py:101-115`, `app/relatorios/pdf_base.py:92-104`, `app/relatorios/models.py:45-50`). Pode guardar período desatualizado, impacto [não verificado].
- Nenhum par invertido entre duas entidades-alvo foi comprovado neste recorte. A ordem das verificações de múltiplas FKs permaneceu [não verificado].
- A guarda `exigir_colaboradores_travados` exigiria mudança de caminho nos escritores de Holerite aqui investigados. O UPDATE direto de Colaborador usado pela limpeza FCM não registra aquisição, e a guarda requer registro corrente (`app/colaboradores/services/colaborador.py:164-174`, `app/chamados/services/trava_do_colaborador.py:92-101`). A ocorrência em produção e os impactos reais permanecem [não verificado].

**Cobertura.** Varridos `app/holerite/{views,models,motor,servicos,matriz,comprovante,link_temporario,apps}.py`, quatro comandos de holerite, `app/folha/{views_rescisao,views,rubricas,catalogo_rubricas,models,urls}.py`, `app/folha/services/{rescisao,integracao}.py`, comando importar catálogo e dependências citadas até a escrita. Pendentes testes, migrations, funções de apresentação sem escrita encontrada e SQL efetivo de checks de FK [não verificado]. Nenhum arquivo alterado. [nao verificado]

## 20/12 16:04 · sessao eff6ca0c67ae · - · - · origem=Ronald (tmux)

Achados principais das views:

- `arquivar_lote` acumula pares Colaborador → Chamado dentro de um atomic de lote, sem ordenação explícita por colaborador. O arquivamento individual não abre atomic e a trava explícita torna-se no-op. `views_arquivar.py:39,146-153`, `services/arquivo.py:170-171`, `models.py:538-540`.
- As transições com pauta podem adquirir as travas de chamados antes do contador DP, advisory e Pauta. `services/fecho_runtime.py:164-187,130-142,92`, `models.py:798`.
- Cobranças efetuam push antes de inserir a ocorrência, com seleção e throttle fora de trava. `views_cobrar.py:24-57,88-139`. [nao verificado]
- Validação inline e em lote retomam os critérios sob a trava do colaborador. `views_cobrar.py:214-225`, `services/validacao.py:1196-1210`. O plantio reconfere o universo de perguntas e irmãs após C → D → Ch → P. `services/materializacao.py:2353-2367`.

Inventário detalhado das portas, referências, guardas e pendências transmitido ao agente principal. A simultaneidade em produção, as travas efetivas de FK e os efeitos indiretos dos sinais permanecem [não verificado].

Foram utilizados os 16 comandos atribuídos, exclusivamente de leitura. Nenhum arquivo alterado.

_5767 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
