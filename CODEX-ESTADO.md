# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 03:36** · publicado em **20/12/2026 03:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 03:36 · sessao 66a627ce7339 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir fechamento parcial no Resolver e completar as provas | onde: app/ponto/services/veredito_celula.py:490-524

## Achados

### B1 — BLOQUEIA — Recusa de uma batida permite carimbar o dia

O Resolver registra os erros de cada batida recusada, mas só desfaz o ato quando `erros and not acoes`. Havendo uma batida gravada, segue para `fechar_o_fio_do_dia`, que pode lavrar o veredito administrativo. `app/ponto/services/veredito_celula.py:490-524,235-236`.

**Contraexemplo:** turno de 20/11, 19h–07h, com novembro aberto e dezembro exportado. O preenchimento da entrada em 20/11 pode passar pela F6, enquanto a saída em 21/11 é recusada. O Resolver conserva a entrada e alcança o fechamento do dia. A tela de produção chama essa porta com `motivo` declarado. `app/ponto/views.py:3651-3655`, `app/ponto/services/veredito_celula.py:436-469,490-524`, `app/ponto/janelas.py:108-116`.

O defeito é preexistente ao x_7, mas impede certificar o requisito 6, que exige conferir todos os consumidores da recusa. A execução desse cenário específico [nao verificado].

### F1 — FILA — Fixtures de conversa e exceção precisam nascer pelo produtor

O RED da conversa cria diretamente uma pergunta `conversa=True`, `tipo_resposta='hora'`. O emissor de produção impede precisamente esse nascimento quando falta o dia do turno. `app/ponto/tests/test_guarda_f6_dia_julgado.py:187-198`, `app/chamados/services/disputa_emissao.py:451-458`.

A exceção também usa uma categoria artificial, `entrada_bloqueada`. O produtor de anuência utiliza `categoria` e `modulo_origem` iguais a `batida_fora_horario`, módulo exigido pelas duas telas que oferecem aprovação. `app/ponto/tests/test_guarda_f6_dia_julgado.py:162-179`, `app/ponto/services/triagem_batida.py:348-359`, `app/templates/chamados/detalhe_local.html:224`, `app/templates/chamados/partials/modal_fio.html:630`.

### F2 — FILA — Custo adicional sem medição do lote

Cada ajuste sem dia declarado passa a carregar o histórico apurável do colaborador. Uma conversa materializada pode repetir essa carga na testemunha e no escritor. `app/ponto/turnos.py:3160-3224`, `app/chamados/services/materializacao.py:927-932,1684-1698`, `app/ponto/registro_batida.py:208-212`. Custo medido na frota [nao verificado].

### F3 — FILA — Janela de concorrência entre julgamento e escrita

A F6 é consultada antes da criação da batida, sem aquisição de trava nesse trecho. Uma entrada offline de 20/11 registrada entre o julgamento da tentativa de saída de 21/11 e sua gravação pode alterar o turno que reivindica essa saída. `app/ponto/registro_batida.py:192-229`, `app/api/views.py:566-580,660-673`.

A efetiva ocorrência desse entrelaçamento e seu efeito sobre competência exportada [nao verificado].

### F4 — FILA — Rebase das catracas

Confirmei pelo instrumento estático da cópia os números A1=6, B1=43, pareadores=9 e derivações=46. Falta exclusivamente a ocorrência B1 de `dia_posicional_completo`, congelada no registro anterior. `app/core/medida_turno_do_par.py:447-453`, `app/core/tests/test_medida_turno_do_par.py:131-132,229,287`, `app/ponto/propositor.py:341-352`.

O descompasso pertence à alteração do propositor em x_1. O x_7 preserva a ocorrência B1 física da F6. `app/ponto/janelas.py:107`, `app/core/tests/test_medida_turno_do_par.py:271`.

## Verificação dos dez quesitos

### 1. Censo de F6

Quatro chamadores de produção encontrados.

| Chamador | Argumento entregue |
|---|---|
| `app/ponto/registro_batida.py:207-212` | Dia declarado ou T1 por tentativa |
| `app/ponto/services/flip_batida.py:38-43` | T1 da batida existente |
| `app/chamados/services/materializacao.py:925-932` | Dia declarado ou T1 por tentativa |
| `app/escala/management/commands/lavrar_foto_folgas.py:85-93` | `dia_administrativo` |

Censo dos testes e dublês. [nao verificado]

- Chamadas diretas migradas em `app/chamados/tests/test_bug_par_projetado.py:689,704,822` e `app/ponto/tests/test_f4e_ordem_batida.py:241-243`.
- Apelido `real` e dublê `so_a_saida` migrados em `app/chamados/tests/test_bug_par_projetado.py:721-727`.
- Lambda de assinatura migrada em `app/chamados/tests/test_dia_batida_c1.py:411-421`.
- Dublês genéricos compatíveis em `app/chamados/tests/test_bug_par_sem_banco.py:159-178`, `app/chamados/tests/test_bug_par_volta.py:134`, `app/ponto/tests/test_dedup_retratada_c2.py:110`, `app/ponto/tests/test_dia_batida_c1.py:49-54`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:108`, `app/ponto/tests/test_juiz_unico_eventos.py:804`, `app/ponto/tests/test_resolver_f1a.py:171`, `app/ponto/tests/test_resolver_passa_na_frente.py:470`.
- Preservação e restauração da função em `app/ponto/tests/test_resolver_f1a_grade.py:170-176`.
- Chamadas sem dia deliberadamente inválidas e dublês novos em `app/ponto/tests/test_guarda_f6_dia_julgado.py:105-159`.

### 2. Dia físico e dia do turno

A guarda calcula as competências pelo corte da empresa, usando a data física em horário local. Com corte 21, dia do turno 20/11 e instante físico 21/11, consulta novembro primeiro e dezembro depois, se necessário. Quando ambos estão fechados, prevalece a mensagem de novembro. Se pertencem à mesma competência, faz uma consulta mensal. `app/ponto/janelas.py:23-63,97-116`.

T1 e F6 utilizam `timezone.localtime`, com `America/Sao_Paulo` configurado. `app/ponto/turnos.py:52-55`, `app/config/settings/base.py:94-96`.

### 3. Quando T1 responde `None`

A tentativa é reapresentada em memória, com PK `None`. O mapa começa contendo o dia local de todas as marcas e sobrepõe o dia dos turnos reclamantes. Portanto:

| Situação | Resposta |
|---|---|
| Sem escala | Dia local ou dia reclamado |
| Primeiro dia, sem histórico | A tentativa integra o histórico |
| Transferência | Julgamento por segmentos de vínculo |
| Batida avulsa do DP | Dia local se nenhum turno a reclama |

`app/ponto/turnos.py:3082-3100,3109-3117,3175-3195,1885-1960`.

Nenhuma dessas condições, por si, produz `None`. Batida retratada sem reapresentação, batida ausente ou sem PK são situações de ausência de resposta. `app/ponto/turnos.py:2992-3024,3089-3099`.

A recusa obrigatória diante de `None` atende D1. Ocorrências reais dessas quatro situações em produção [nao verificado].

### 4. Testemunha, escritor e precedência

Para o mesmo slot e a mesma carga, ambos entregam o mesmo tipo e consultam T1 quando falta o dia declarado. `app/chamados/services/materializacao.py:927-934,1684-1698`, `app/ponto/registro_batida.py:208-214`.

A precedência K6 → F6 → espera 163 está preservada. No par, a testemunha passa os tipos das duas metades. A recusa F6 do escritor atravessa o rollback pelo registro compartilhado. `app/chamados/services/materializacao.py:920-924,1021-1037,1046-1051,1709-1739`, `app/chamados/services/validacao.py:681-698`.

A equivalência diante de mudança do histórico durante o ato permanece sujeita a F3.

### 5. Batida de chão

As duas cascas da API e a porta web passam `autoridade_humana=False`. O default de `fato_de_chao` conserva essas chamadas fora da F6 e da nova consulta por tentativa. `app/api/views.py:660-673`, `app/api/views_core.py:648-661`, `app/ponto/services/triagem_batida.py:715-726`, `app/ponto/registro_batida.py:202-214`.

A regularização externa confirmada mantém seu comportamento anterior pela mesma classificação. `app/chamados/services/regularizacao_ext.py:67-78`, `app/chamados/tests/test_reg_externa_fechado_e_trancado.py:78-83`.

### 6. Consumidores de `(None, texto)`

| Porta | Resultado da conferência |
|---|---|
| Aprovar exceção | Interrompe antes dos efeitos. `app/chamados/services/acoes_chamado.py:52-83` |
| Plantio de hora | Recusa ou rollback do par. `app/chamados/services/materializacao.py:1704-1740` |
| Plantio de âncora | Retorna antes da ocorrência. `app/chamados/services/materializacao.py:1814-1839` |
| Aprovação individual de justificativa | Interrompe antes da aprovação. `app/ponto/services/justificativa.py:215-242` |
| Materialização retroativa pelo DP | Interrompe antes do vínculo e fechamento. `app/ponto/services/justificativa.py:544-575` |
| Aprovação em lote de justificativas | Levanta erro e desfaz o item. `app/ponto/views.py:1870-1919` |
| APIs e PWA | Retornam diante da colisão. `app/api/views.py:675`, `app/api/views_core.py:663`, `app/ponto/services/triagem_batida.py:728-736` |
| Regularização externa | Registra conflito; conserva a política de lote. `app/chamados/services/regularizacao_ext.py:74-81` |
| Resolver célula | **Falha B1.** `app/ponto/services/veredito_celula.py:490-524` |

### 7. Legibilidade

A recusa desconhecida ganha categoria própria, anterior à regra genérica de competência. O único leitor produtivo encontrado com comparação explícita a `COMPETENCIA_APROVADA` foi ampliado para aceitar as duas categorias no transporte da recusa do par. `app/chamados/catalogo/recusa.py:50-62,99-110`, `app/chamados/services/materializacao.py:1709-1713`.

Modal e cartão exibem o detalhe de `bloqueada_competencia`. Notas e respostas de validação consomem o catálogo. A aprovação de exceção entrega a mensagem pelo mesmo envelope HTMX/Django. `app/templates/chamados/partials/modal_fio.html:237-240`, `app/templates/chamados/partials/_pergunta_card.html:48`, `app/chamados/services/materializacao.py:1904,1935-1936`, `app/chamados/services/acoes_disputa.py:43-44,176-179`, `app/core/respostas.py:167-174`.

### 8. RED, mutantes e volta

O placar x_4 informa controle verde e seis mutantes mortos. A correspondência estática entre mutação e asserção é correta. [nao verificado]

| Mutante | Asserção que o mata |
|---|---|
| M1 | Recusa sem dia e zero consultas. `app/ponto/tests/test_guarda_f6_dia_julgado.py:116-125` |
| M2 | Dezembro exportado recusa. `app/ponto/tests/test_guarda_f6_dia_julgado.py:80-87` |
| M3 | Novembro aprovado recusa. `app/ponto/tests/test_guarda_f6_dia_julgado.py:69-78` |
| M4 | Duas abertas gravam, com consulta T1. `app/ponto/tests/test_guarda_f6_dia_julgado.py:89-102` |
| M5 | Chão entra com ambas fechadas. `app/ponto/tests/test_guarda_f6_dia_julgado.py:138-148` |
| M6 | Exceção conserva chamado e retorna motivo determinado. `app/ponto/tests/test_guarda_f6_dia_julgado.py:162-185` |

Os tracebacks individuais de x_4 [nao verificado]. A cobertura por produtores reais tem a ressalva F1.

Os seis vermelhos de x_5 são explicáveis pelo mesmo registro desatualizado. Cinco testes consultam os números ou ocorrências congelados e o sexto chama a própria `_catraca`. `app/core/tests/test_medida_turno_do_par.py:480-486,518-550,625-633,768-775,899-906`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164`.

A medição estática reproduz F4. Nenhuma regressão funcional da volta consta do x_5 fornecido.

### 9. Custo

Consultas identificáveis estaticamente, considerando colaborador com empresa.

| Situação | Antes | Agora |
|---|---:|---:|
| Dia forte informado | 2–3 | 2–3 |
| Sem dia forte, mesma competência | 2 | 5–6 |
| Sem dia forte, competências distintas, primeira aberta | 2 | 6–7 |

A F6 consulta o corte e até dois fechamentos. T1 acrescenta a carga de batidas, células, vínculos e eventual geradora fora dos candidatos. Os números excluem os demais efeitos da escrita. `app/ponto/janelas.py:49-63,110-116`, `app/ponto/turnos.py:3160-3224`, `app/escala/alimentacao.py:54-78,147-161`.

Chamadores em lote relevantes são o passivo validado, a materialização de disputas, o lote de justificativas e a lavratura de folgas. Esta última conserva o custo anterior da F6. `app/chamados/services/passivo_validado.py:359-384,624-641`, `app/chamados/services/materializacao.py:2473-2497`, `app/ponto/views.py:1860-1919`, `app/escala/management/commands/lavrar_foto_folgas.py:103-124`.

### 10. Classes de reprovação

- **Segundo juiz:** nenhuma autoridade nova no delta. F6 e T1 seguem como fontes. `app/ponto/janelas.py:87-116`, `app/ponto/turnos.py:3074-3100`.
- **Segundo escritor:** a criação permanece no chokepoint. `app/ponto/registro_batida.py:225-234`.
- **Relógio:** a projeção permanece vinculada ao instante recebido. `app/ponto/janelas.py:107`, `app/ponto/turnos.py:3091`.
- **Derivação paralela:** a ocorrência física passou de J para P. `app/ponto/tests/test_contract_no_batida_date.py:258`.
- **Selo sem mordida:** seis mutantes mortos segundo x_4, com a limitação de F1.
- **Ordem de trava:** F3 permanece pendente.
- **Campo com dois significados:** `dia_da_guarda` é variável local. Os argumentos do fechamento continuam usando `data_turno` original. `app/ponto/registro_batida.py:208-212,225-233`.

**Alteração efetiva de competência exportada em produção:** [nao verificado]. Os anexos fornecem diffs e placares, sem registros de produção que permitam essa comparação.

A cópia não contém metadados Git acessíveis para confirmar independentemente o hash informado [nao verificado]. A verificação foi somente leitura.

## 20/12 03:31 · sessao 6a2329eeba79 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a leitura concorrente do K10 e repetir a certificacao | onde: app/folha/services/competencia_paga.py:49

## Achados

### BLOQUEIA 1 — K10 pode declarar não paga uma competência continuamente entregue

Contraexemplo com o produtor real de TXT:

1. Existe um TXT vigente A, sem marca externa.
2. K10 carrega A em `linhas`.
3. Outra transação registra e confirma o TXT B da mesma competência.
4. `anotar_vigencia` consulta novamente o banco, encontra B e anota A como não vigente.
5. K6 recebe somente A e responde `False`. K10 também responde `False`, embora a competência tenha permanecido entregue durante toda a operação.

A primeira leitura está em `app/folha/services/competencia_paga.py:49`, a segunda em `app/folha/models.py:242`, e a exclusão do TXT anterior em `app/folha/export.py:700`. O produtor real está em `app/folha/views.py:300` e `app/folha/models.py:213`.

A fragilidade vem do carregamento de vigência do próprio K6. Deve ser corrigida na autoridade existente, preservando o juiz único. Ocorrência efetiva em produção [nao verificado].

### FILA 1 — Migration aceita tabela incompatível

Contraexemplo: uma tabela com o nome esperado, porém sem a restrição de unicidade ativa, passa pela reaplicação da 0014. A operação verifica somente o nome e avançará o estado da migration. O teste reaplica sobre a mesma tabela criada originalmente, portanto não exercita incompatibilidade de esquema. `app/folha/migrations/0014_competenciapagaforadosistema.py:10`, `app/folha/migrations/0014_competenciapagaforadosistema.py:57`, `app/folha/tests/test_competencia_ja_paga.py:403`.

Existência de tabela incompatível em produção [nao verificado].

### FILA 2 — Catraca ainda permite escrita não atribuída

Experimentei o varredor em memória com estes três contraexemplos:

- `empresa.competenciapagaforadosistema_set.create(...)`
- `empresa.competenciapagaforadosistema_set.filter(ativo=True).update(ativo=False)`
- `form.save()` dentro do `save_model` do admin.

Os três foram classificados com entidade `None`, que a catraca ignora. O gerente reverso implícito decorre da FK sem `related_name` explícito. `app/folha/models.py:78`, `app/core/censo_escritas.py:153`, `app/core/censo_escritas.py:724`, `app/folha/tests/test_chokepoint_folha_gate.py:40`.

A execução dessas escritas por um produtor atual [nao verificado].

### FILA 3 — Reversão pode devolver sucesso sobre carga ainda não confirmada

Contraexemplo: a carga grava e anuncia o manifesto antes de inserir as marcas. Uma reversão simultânea, iniciada antes do commit da carga, encontra zero registros ativos, termina e deixa a carga original prosseguir. A mesma limitação ocorre quando se apresenta o manifesto ao tenant errado, pois ele contém somente UUID e triplas. `app/folha/management/commands/carregar_competencias_pagas.py:45`, `:94`, `:112`, `:123`.

Execução concorrente ou reversão em tenant incorreto em produção [nao verificado].

### FILA 4 — RED do holerite monta estado diferente do produtor

A fixture cria um lote com `publicado_em` preenchido e deixa `estado` no default `PENDENTE`. A publicação real grava conjuntamente `estado=PUBLICADO` e `publicado_em`. O resultado do teste é compatível com o predicado K9, mas falta exercitar a publicação pela porta real. `app/folha/tests/test_competencia_ja_paga.py:165`, `app/holerite/models.py:53`, `app/holerite/management/commands/processar_lote_holerite.py:127`.

## Verificação das oito perguntas

### 1. Escritor, leitores e censo

- **Escritores:** `marcar` cria e `desfazer` inativa. Admin e carga delegam aos dois. `app/folha/services/competencia_paga.py:107`, `:133`, `app/folha/admin.py:49`, `app/folha/management/commands/carregar_competencias_pagas.py:97`, `:126`.
- **Leitores:** K10 individual e lote, planejamento e reversão da carga, consulta do admin. `app/folha/services/competencia_paga.py:23`, `:46`, `app/folha/management/commands/carregar_competencias_pagas.py:24`, `:112`, `app/folha/admin.py:15`.
- O admin veda exclusão, restringe campos e encaminha a gravação ao serviço. `app/folha/admin.py:24`, `:37`, `:49`.
- Shell e ORM permitem escrita direta. O censo detecta `create`, `update` e `bulk_create` pelo gerente explícito. A limitação dos gerentes implícitos está na FILA 2. `app/core/censo_escritas.py:67`, `:572`.

**Comparação estática efetuada em memória**, na mesma árvore, reconstruindo a regra anterior do censo conforme x_1:

| Medida | Resultado |
|---|---:|
| Sítios atribuíveis pela regra anterior | 406 |
| Sítios atribuíveis pela regra atual | 408 |
| Atribuições anteriores perdidas | 0 |
| Novas atribuições | 2 |

Os acréscimos são precisamente `app/folha/services/competencia_paga.py:107` e `:133`. A comparação utilizou o mecanismo de `app/core/censo_escritas.py:755` e `:774`. Comparação com uma checkout independente da base anterior [nao verificado].

### 2. Resposta individual e lote

O individual delega ao lote de uma tripla, usando a mesma normalização. Em estado estável, as respostas coincidem por construção. `app/folha/services/competencia_paga.py:23`, `:38`, `:66`.

| Situação | Bool | Fonte |
|---|---|---|
| TXT vigente | `True` | `exportacao` |
| TXT revogado, sem marca ativa | `False` | `None` |
| TXT revogado, com marca ativa | `True` | `paga_fora_do_sistema` |
| Marca desfeita, sem TXT vigente | `False` | `None` |
| Sem fechamento, com marca ativa | `True` | `paga_fora_do_sistema` |
| Sem fechamento, TXT ou marca | `False` | `None` |

`app/folha/services/competencia_paga.py:46`, `:56`, `app/folha/export.py:703`.

A ressalva concorrente é o BLOQUEIA 1.

### 3. Janela da empresa

Conforme. O mês e ano são os do fim da janela, pela autoridade existente. Com corte 15, dia 14/12/2026 pertence a dezembro e 15/12/2026 pertence a janeiro de 2027. `app/ponto/janelas.py:22`, `:36`, `:72`, `app/folha/services/competencia_paga.py:28`.

### 4. Ordem das travas

A marcação e o desfazimento adquirem a trava da Empresa antes da escrita. Essa é a mesma porta usada pelo exportador e fechamento. `app/folha/services/competencia_paga.py:102`, `:124`, `app/folha/views.py:157`, `app/ponto/services/fechamento.py:2336`.

- Duas marcações deixam uma marca ativa, com autoria e motivo da primeira.
- Marcação seguida de desfazimento deixa a marca inativa.
- Desfazimento seguido de marcação cria outra linha ativa, preservando a anterior.
- Duas cargas aplicadas serializam por Empresa em ordem crescente de PK. A segunda encontra as marcas ativas da primeira e exclui essas triplas do planejamento. [nao verificado]

`app/folha/services/competencia_paga.py:104`, `:125`, `app/folha/models.py:95`, `app/folha/management/commands/carregar_competencias_pagas.py:85`.

Ensaio efetivo com conexões concorrentes [nao verificado].

### 5. Migration

- Ida cria a tabela, índices, FKs e restrição da marca ativa.
- Volta retira o modelo do estado e conserva fisicamente a tabela.
- Reaplicação reutiliza a tabela preservada.

`app/folha/migrations/0014_competenciapagaforadosistema.py:7`, `:26`.

O código contém criação de tabela nova e referências às tabelas existentes. Reescrita de tabelas antigas não aparece na operação. Duração e impacto das travas de DDL em produção [nao verificado].

A configuração SaaS declara `folha` como app de tenant e utiliza `TenantSyncRouter`. O RED da migration singular usa uma conexão, sem montar dois schemas. Funcionamento da ida, volta e reaplicação em múltiplos tenants [nao verificado]. `app/config/settings/saas.py:34`, `:93`, `app/folha/tests/test_competencia_ja_paga.py:375`.

### 6. Carga

Entra o produto de todas as Empresas cadastradas, inclusive inativas, pelas competências de `--desde` até 08/2026, inclusive. Marcas já ativas ficam fora. Setembro e posteriores ficam fora. A existência de fechamento ou TXT é irrelevante para o planejamento. `app/folha/management/commands/carregar_competencias_pagas.py:19`, `:23`, `:85`.

A segunda aplicação pula marcas ativas e pode criar nova linha para uma tripla anteriormente desfeita. A reversão exige simultaneamente UUID do lote, marca ativa e tripla presente no manifesto. Uma substituição manual posterior com outro UUID ou sem UUID permanece preservada. `app/folha/management/commands/carregar_competencias_pagas.py:112`, `:117`, `app/folha/services/competencia_paga.py:104`.

### 7. RED e mutantes

O placar registra controle verde e **24/24 mutantes mortos**. `x_4_placar.txt:1`, `:25`. [nao verificado]

| Mutantes | Conferência do motivo da morte |
|---|---|
| M1–M5 | Compatível com marca, revogação, inativação, custo e janela. `app/folha/tests/test_competencia_ja_paga.py:99`, `:123`, `:158` |
| M6–M9 | Catraca e declaração da entidade. M6/M7 também provocam falhas auxiliares, mas a catraca real aparece entre as mortes. `x_4_placar.txt:7`, `:8`, `app/folha/tests/test_chokepoint_folha_gate.py:60`, `:68` |
| M10–M15 | Compatível com validação, trilha, trava, idempotência e unicidade. M11/M14 terminaram em erro. `x_4_placar.txt:11`, `:16`, `app/folha/tests/test_competencia_ja_paga.py:177`, `:195`, `:212` |
| M16–M19 | Compatível com corte histórico, isolamento da reversão e atomicidade. `app/folha/tests/test_competencia_ja_paga.py:257`, `:338` |
| M20–M22 | Compatível com preservação física, reaplicação e proibição de exclusão. M21 terminou em erro. `x_4_placar.txt:21`, `:23`, `app/folha/tests/test_competencia_ja_paga.py:375`, `:55` |
| M23–M24 | Compatível com ausência de trilha e serialização prévia da carga. `app/folha/tests/test_competencia_ja_paga.py:212`, `:244`, `:257` |

A exceção exata de M11, M14 e M21 e a certificação independente de cada ramo das mutações compostas [nao verificado].

Os RED principais utilizam POST real do admin, serviço real de marcação, `ExportacaoDominio.registrar` e `call_command`. A duplicata direta exercita deliberadamente a restrição física. `app/folha/tests/test_competencia_ja_paga.py:43`, `:55`, `:177`, `:257`.

A ressalva da fixture de holerite está na FILA 4.

### 8. Classes de reprovação e competências exportadas

- **Segundo juiz:** K10 compõe K6 com a marca ativa. `app/folha/services/competencia_paga.py:58`.
- **Segundo escritor:** dois sítios atribuídos, ambos no serviço. `app/folha/services/competencia_paga.py:107`, `:133`.
- **Relógio fora da borda:** leitura recebe dia explícito, data do desfazimento registrada no ato. `app/folha/services/competencia_paga.py:28`, `:131`.
- **Derivação paralela:** reutiliza janela e vigência existentes. `app/folha/services/competencia_paga.py:32`, `:53`.
- **Selo sem mordida:** lacunas na FILA 2 e FILA 4. `app/folha/tests/test_chokepoint_folha_gate.py:40`, `app/folha/tests/test_competencia_ja_paga.py:165`.
- **Ordem de trava:** conforme nos escritores. `app/folha/services/competencia_paga.py:102`, `:124`.
- **Campo com dois significados:** a marca guarda pagamento externo e K6 conserva a autoridade da entrega. `app/folha/models.py:77`, `app/folha/services/competencia_paga.py:58`.

**Nenhum valor exportado muda por este diff isolado**, conforme o percurso estático das escritas da marca e trilha. A alteração dos consumidores pertence à outra fatia. `app/folha/services/competencia_paga.py:107`, `:133`, `app/docs/PROMPTS.md:2328`. Comparação monetária da frota em produção [nao verificado].

## Certificação

A volta fornecida registra 20.966 testes, zero vermelhos, zero fora da catraca e Ruff verde. `x_5_volta.txt:1`. [nao verificado]

Hash conferido independentemente [nao verificado]. A cópia disponibilizada não contém metadados Git acessíveis.

Nenhuma execução de banco realizada [nao verificado]. O pouso continua condicionado à correção do achado bloqueante e à migração integral dos consumidores. `app/folha/services/competencia_paga.py:49`, `app/docs/PROMPTS.md:2328`.

## 20/12 03:26 · sessao 67e68df93b2c · APP-MENSAGENS · leitura · origem=Code

RESUMO: achado | proximo: medir e esperar MSG-1, apos E4C D05 e RAIZ F1 | onde: app/docs/BACKLOG.md:2709

## 1. JÁ FAZ?

**MSG-0 já entrega parte da infraestrutura necessária à MSG-1.**

- `enviar_justificativa_colaborador` seleciona a cobrança pelo dia do fato, grava a justificativa e estabelece o vínculo. Na ausência de cobrança, abre o envelope `justificativa_colab`. `app/ponto/services/justificativa.py:16-186`
- WEB e API consomem esse mesmo escritor. `app/ponto/views.py:1642`, `app/api/views.py:1938`
- A aprovação encerra a origem elegível. A contagem d3 considera encerramentos efetivos, preservando a origem anteriormente encerrada e descontando retenções. `app/ponto/services/justificativa.py:189-248`, `:397-409`, `:741-763`

**MSG-1 ainda falta.** A abertura WEB e a abertura API seguem caminhos distintos, criam chamados independentes e carecem da associação pelo dia do fato. O aviso de perguntas pendentes já existe, mas apenas informa o colaborador. `app/chamados/services/abertura.py:19-65`, `app/chamados/views.py:165-208`, `app/api/views.py:2057-2139`

### Pré-requisitos

| Obra | Situação encontrada |
|---|---|
| E4C D05 | Exigência por pergunta e `aguarda_admin` implementados. O contrato completo de exigibilidade aditiva ainda carece de confirmação de pouso. `app/chamados/services/tarefa_do_dia.py:502-535`, `app/api/views.py:2457-2493`, `app/docs/BACKLOG.md:2669` |
| RAIZ F1 | Pendente. A abertura ainda procura disputa aberta ou cria outra. A matriz F1 aguarda aval. `app/chamados/services/disputa_emissao.py:580-621`, `app/docs/BACKLOG.md:2614`, `:2620` |
| MSG-1 | Registrada depois de E4C D05 e RAIZ F1. `app/docs/BACKLOG.md:2709` |
| MSG-2 | Depende expressamente da porta única MSG-1. `app/docs/CORTES.md:815` |

**MSG-2 deve esperar MSG-1.**

## 2. QUANTO AFETA?

O dado histórico registra 579 chamados, dos quais 339 com cobrança viva, e uma base posterior de 664. Quantidade de colaboradores distintos, correspondência pelo dia do fato e saldo atual de mensagens desvinculadas [nao verificado]. `app/docs/BACKLOG.md:2708`

### Sonda proposta, exclusivamente de leitura

| Etapa | Fonte e filtro |
|---|---|
| Universo | `ChamadoColaborador`, `modulo_origem='chamados'`, `criado_em__date` a partir de 23/07/2026. `app/chamados/models.py:41-87`, `app/chamados/rotulos.py:14-36` |
| Dia | Chamar `dia_do_fato(chamado, estruturado=True)`. Separar chamados sem data estruturada. `app/chamados/juizes.py:90-142` |
| Cobrança | Chamar `cobranca_da_justificativa(colaborador, dia)`. O seletor usa os módulos `turno_aberto` e `batida_ausente`, estados `VIVOS` e o juiz real de eleição. `app/ponto/services/justificativa.py:16-44`, `app/chamados/juizes.py:2467-2481` |
| Vínculo | Conferir os ponteiros `Justificativa.chamado_origem` e `ChamadoColaborador.justificativa_relacionada`. `app/ponto/models.py:178-182`, `app/chamados/models.py:83-87` |
| Resultado | Contar chamados distintos, colaboradores distintos e pares colaborador-dia com cobrança elegível e vínculo ausente. Declarar separadamente os casos indeterminados. [nao verificado] |

**Limite da sonda:** o módulo é uma aproximação da origem WEB, pois a abertura pode remapear a categoria. Além disso, inexiste nas estruturas consultadas um vínculo genérico mensagem–cobrança. A reconstrução exata dos 579 chamados históricos fica [nao verificado]. `app/chamados/services/abertura.py:28-33`, `app/chamados/models.py:50-87`

**Contador:** `mensagem_sem_cobranca_ligada` consta do corte e do BACKLOG. Nenhuma implementação foi localizada na pesquisa literal do código. `app/docs/CORTES.md:815`, `app/docs/BACKLOG.md:2708`

Resultado da sonda [nao verificado].

## 3. CABE NA ORIGEM?

Sim. A associação da mensagem à cobrança, a eleição do dia e a gravação da resposta cabem na porta do servidor. Já existem o seletor de cobrança, a projeção de perguntas pendentes e a escrita de respostas. `app/ponto/services/justificativa.py:16-44`, `app/chamados/services/pergunta_no_app.py:45-118`, `app/chamados/views.py:1082-1165`

A tela é necessária para apresentar **Avisos**, oferecer respostas prontas, mostrar férias somente para leitura, reorganizar os atalhos e apresentar a pergunta “E sobre isto?”. `app/docs/CORTES.md:811-815`

O beco do aceite de agenda também evidencia uma ação que precisa ser efetivada pelo servidor. `app/docs/BACKLOG.md:2710`

## 4. Mapa das telas afetadas

| Tela ou ícone | Rota, leitor e escritor |
|---|---|
| Dashboard | `/`, `core.views.dashboard`, lê projeção e pendências. Renderiza `dashboard_colaborador_v2.html`. `app/core/urls.py:17-18`, `app/core/views.py:230-269` |
| Chamados / Responder DP | `/chamados/meu-atendimento/`, `meu_atendimento`, lê solicitações, perguntas, justificativas e férias. Grava auditoria de abertura. `app/chamados/urls.py:17`, `app/chamados/views.py:594-679`, `app/templates/chamados/meu_atendimento.html:45-145` |
| Nova solicitação | `/chamados/abrir/`, `abrir_chamado`, escreve por `abrir_chamado_local`. `app/chamados/urls.py:11`, `app/chamados/views.py:147-219`, `app/templates/chamados/form_abertura.html:19-124` |
| Respostas | Rotas `disputa/responder/` e `local/<id>/responder/`, escrevem respostas, notas e declarações. `app/chamados/urls.py:18`, `:45`, `app/chamados/views.py:1082-1165`, `:1269-1323` |
| Justificar | `/ponto/justificativa/abrir/`, lê dias de cobrança e escreve pelo serviço MSG-0. `app/ponto/urls.py:37`, `app/ponto/views.py:1578-1652`, `app/templates/ponto/justificativa_form.html:3` |
| Ausência / Atestado | `/ponto/ausencias/submeter/`, formulário próprio, escreve ausência e chamado associado. `app/ponto/urls.py:66`, `app/ponto/views.py:2616-2715`, `app/templates/ponto/submeter_ausencia.html:8-66` |
| Férias | `/ferias/<cid>/saldo/`, lê períodos e agendamentos e sincroniza estado. A confirmação e recusa pelo colaborador são escritas reais. `app/ferias/urls.py:13`, `:26`, `app/ferias/views.py:108-129`, `:983-1022`, `app/templates/ferias/_meu_atendimento_ferias.html:1-18` |

Os dois templates de dashboard contêm os rótulos que o corte afeta. `app/templates/core/dashboard_colaborador_v2.html:78-112`, `app/templates/core/dashboard_colaborador.html:82-161`

A linha de férias somente para leitura exige atenção ao GET de saldo, que atualmente sincroniza estados, e à porta de confirmação/recusa do colaborador. `app/ferias/models.py:152-158`, `app/ferias/services.py:367-399`, `:912-931`

### Testes diretamente relacionados [nao verificado]

- Chamados e Responder DP — `app/core/tests/test_dashboard_badge.py:38-115`.
- Justificar nos dois dashboards — `app/ponto/tests/test_envio_justificativa_unico.py:639-674`.
- Mesma tela de atendimento na WEB e no app — `app/chamados/tests/test_meu_atendimento_caracterizacao.py:41-53`.
- Solicitações e abas — `app/chamados/tests/test_solicitacoes_no_app.py:29-49`.
- Atestado WEB/API — `app/ponto/tests/test_chamado_ausencia_colab.py:35-71`.
- Confirmação e recusa de férias — `app/ferias/test_confirmacao_agendamento.py:67-85`.

Execução dos testes [nao verificado]. [nao verificado]

## 5. Houve aval posterior para construir?

**Nenhum localizado.**

- O aval original autoriza exclusivamente MSG-0. `app/docs/PROMPTS.md:2105`
- O corte de 19/12 determina somente registro, sem construtor. `app/docs/CORTES.md:811-816`
- A liberação posterior trata da contagem do encerramento da MSG-0. `app/docs/CORTES.md:851-853`
- MSG-1..4 permanecem registradas para MEDIR. `app/docs/BACKLOG.md:2709`

## 6. Decisão proposta

**MEDIR PRIMEIRO E ESPERAR OS PRÉ-REQUISITOS.**

- **L-001, L-002 e L-007:** cura na origem, mesma autoridade para os leitores e escritor único. Reaproveitar a porta existente como fundamento da MSG-1. `app/docs/LEIS.md:59-65`
- **L-003 e ENTRADA-DE-OBRA:** medir pela função real. O limiar de dez colaboradores e a condição relativa a dinheiro exportado ainda carecem de resultado [nao verificado]. `app/docs/LEIS.md:61`, `CLAUDE.md:233-238`
- **Quarta pergunta da entrada:** corte posterior determina que alteração de juiz em unificação pertença à obra dona. A eleição da raiz deve ser resolvida na RAIZ F1. `app/docs/CORTES.md:854-855`
- **L-004:** observar o escopo literal do aval, mantendo MSG-2 registrada até autorização de construção. `app/docs/LEIS.md:62`, `app/docs/CORTES.md:811-816`

Ordem proposta: confirmar D05, concluir RAIZ F1, medir e completar MSG-1 mediante aval próprio, depois abrir MSG-2 consumindo a porta pronta. `app/docs/BACKLOG.md:2709`

Nenhum arquivo criado, editado ou apagado.

## 20/12 03:24 · sessao ea883cefb755 · - · - · origem=Ronald (tmux)

O ícone **Avisos** e o botão **Atestado** dentro de Mensagens não foram encontrados no fluxo atual do colaborador. O atestado está acessível pelo ícone independente Ausência/Solicitar Ausência (`app/templates/core/dashboard_colaborador_v2.html:87-91`, `app/templates/core/dashboard_colaborador.html:109-116`), com formulário próprio (`app/templates/ponto/submeter_ausencia.html:8-66`).

A abertura de chamados também redireciona ao detalhe local, que aceita resposta livre (`app/chamados/views.py:211,389-402,581-585`, `app/templates/chamados/detalhe_local.html:384-409`). Essa é outra entrada a considerar na centralização da MSG-1.

As escritas de férias pelo colaborador confirmadas são confirmar e recusar o agendamento próprio (`app/ferias/views.py:983-1022`, `app/ferias/test_confirmacao_agendamento.py:67-85`). Criar período, agendar e cancelar já exigem permissão administrativa (`app/ferias/views.py:134-136,289-291,349-351`). A sugestão de férias pelo colaborador carece de porta atual identificada [não verificado].

A pesquisa no código não localizou `mensagem_sem_cobranca_ligada` nem “E sobre isto?” [não verificado]. Nenhuma escrita ou teste executado. [nao verificado]

## 20/12 03:24 · sessao 88086819a0b5 · - · - · origem=Ronald (tmux)

**MSG-0 presente.** `app/ponto/services/justificativa.py:16-186` unifica seleção da cobrança, gravação e vínculo da justificativa. Web e API delegam ao serviço (`app/ponto/views.py:1642`, `app/api/views.py:1938`).

**MSG-1 pendente.** A abertura web (`app/chamados/views.py:165-208`, `app/chamados/services/abertura.py:19-65`) e a API (`app/api/views.py:2057-2106`) ainda criam chamados separados, sem data do fato informada ou consulta à cobrança correspondente. O aviso existente apenas informa perguntas pendentes (`app/chamados/services/aviso_pendencia.py:7-19`).

**Sonda proposta, sem execução.** Ler `ChamadoColaborador`, desde 23/07/2026 no fuso do sistema, pela origem `chamados`, proxy oficial web (`app/chamados/rotulos.py:14-36`). Categorias remapeadas limitam a identificação histórica dessa rota (`app/chamados/services/abertura.py:28-33`). Apurar data estruturada com `dia_do_fato`, consultar `cobranca_da_justificativa` e verificar os vínculos efetivos. Contar chamados e colaboradores distintos, deixando data ausente e cobrança ambígua como indeterminadas (`app/chamados/juizes.py:90-142`, `app/ponto/services/justificativa.py:16-44`). Resultado [nao verificado].

O contador `mensagem_sem_cobranca_ligada` consta do corte (`app/docs/CORTES.md:815`). Implementação não localizada na pesquisa literal.

A contagem d3 já está implementada em `app/ponto/services/justificativa.py:189-248,741-763`, com testes de aprovação, cascata e contagem em `app/ponto/tests/test_justificativa_encerra_origem.py:74,86,119,166` e `app/ponto/tests/test_materializar_saida_caracterizacao.py:314,326,337,347,382,416`. Execução dos testes [nao verificado].

## 20/12 03:24 · sessao c65819032bad · - · - · origem=Ronald (tmux)

- **MSG-2 deve esperar MSG-1.** O BACKLOG.md:2709 registra a precedência E4C D05 → RAIZ F1 → MSG-1. O corte CORTES.md:811-816 exige a porta única, autoriza somente registro.
- **D05 parcialmente comprovada.** `app/chamados/services/tarefa_do_dia.py:502-535` implementa a exigência por pergunta e a conservação de `aguarda_admin`. `app/api/views.py:2457-2493` consome essa autoridade. BACKLOG.md:2512 registra F6F7 no ar. A exigibilidade como campo aditivo prevista no BACKLOG.md:2669 não aparece nessa resposta da API. Fecho integral de D05 [não verificado].
- **RAIZ F1 permanece pendente.** BACKLOG.md:2614 e :2620 registram matriz e espera de aval. As portas ainda procuram disputa aberta do colaborador ou criam outra (`app/chamados/services/disputa_emissao.py:580-621`, :1244-1281, :1506-1534). A eleição da fechada mais recente (`app/chamados/services/fio.py:185-198`) atende à reabertura administrativa. A nova pergunta recebe a disputa fornecida (`app/chamados/models.py:3666-3680`).
- **Nenhuma autorização posterior encontrada para MSG-2.** PROMPTS.md:2105 autoriza MSG-0, :4046 somente registra MSG-2/3. CORTES.md:851-853 libera a fatia de contagem do encerramento da MSG-0. BACKLOG.md:2710 mantém o beco do aceite de agenda registrado, com cura sugerida pelo servidor.
- Aplicar também a quarta pergunta da ENTRADA-DE-OBRA (CORTES.md:854-855). Caso MSG-1 pretenda unificar novamente a eleição de raiz ou destino, essa alteração pertence à obra RAIZ. A interface MSG-2 deve consumir a porta pronta.

## 20/12 03:21 · sessao 4a887edd7864 · ATA-X-TURNO-PAUSA · leitura · origem=Code

RESUMO: achado | proximo: medir por competência | onde: app/escala/utils.py:595

### 1. JÁ FAZ?

**Parcialmente. O defeito estrutural ainda tem caminho no código atual.**

- O cartório carrega as batidas apuráveis e chama `montar_grade_prevista_periodo`. O builder por turno é habilitado por padrão. (`app/ponto/services/cartorio.py:1360-1379`, `app/config/settings/base.py:166`)
- A grade consulta `turnos_do_colab` e entrega o turno fechado ao `_match_marcos`. O `_papeis_do_turno` consome os pares reconhecidos por `intervalos_do_turno`. (`app/escala/utils.py:1583-1603`, `app/escala/utils.py:1736-1744`, `app/escala/utils.py:450-479`, `app/escala/utils.py:1849`)
- `_alinhar_por_papel` inicialmente atribui o par inteiro aos marcos da pausa. Entretanto, a guarda [nome] pode retirar uma de suas pernas quando outro marco mais próximo já está ocupado. (`app/escala/utils.py:583-604`)
- A reconciliação posterior alcança somente entrada e saída. O realizado continua vindo do juiz, que desconta a pausa reconhecida independentemente dessa atribuição. (`app/escala/utils.py:2125`, `app/escala/utils.py:2202-2215`, `app/ponto/turnos.py:740-754`)
- O cartório transforma a grade em ata, e `classificar_dia` protesta `FURO_PARCIAL` quando encontra fato realizado e marco faltante. A ata é gravada pela porta da célula. (`app/ponto/services/cartorio.py:763-785`, `app/ponto/supra_juiz.py:468-478`, `app/ponto/services/cartorio.py:2192`)

**Caso que escapa:** col841, 20/10, pausa reconhecida às 21:44–22:41, contra 01:00–02:00 do cadastro, com 681 minutos realizados e uma perna órfã na ata. Essa é a assinatura histórica registrada em `app/docs/BACKLOG.md:1941`. A reprodução nominal nesta versão e o ramo exato percorrido pelo colaborador estão [nao verificado].

Há ainda a classe L-084, na qual `_match_marcos` desativa o alinhamento por papel quando ambas as pontas do turno excedem o limite legalmente declarado no sistema. (`app/escala/utils.py:628-644`, `app/ponto/motor_calculo_v2.py:2186`)

### 2. QUANTO AFETA?

**Sonda proposta, exclusivamente de leitura:**

1. Selecionar `escala.models.CelulaDia` com `protestos__contains=['FURO_PARCIAL']`, `veredito__in=VEREDITOS_ACUSAM`, `veredito_via='cartorio'`, ata lavrada e data vencida. (`app/escala/models.py:1903-1938`)
2. Por colaborador e competência, chamar `ponto.turnos.turnos_do_colab`, com `ate=agora`, e `intervalos_do_turno` para obter as pausas efetivamente reconhecidas. O carregador já exclui batidas retratadas. (`app/ponto/turnos.py:1864-1879`, `app/ponto/turnos.py:485-529`, `app/ponto/turnos.py:3152-3164`)
3. Confrontar esses pares com os papéis e lâmpadas retornados por `ponto.juiz_batida.periodos_do_dia`. Contar quando uma pausa reconhecida pelo turno aparece órfã na ata e possui marco de pausa apagado. Refazer a grade em memória pelo builder oficial para distinguir ata antiga de defeito ainda reproduzível. (`app/ponto/juiz_batida.py:225-246`, `app/ponto/juiz_batida.py:384-390`, `app/escala/utils.py:2245-2251`)
4. Agrupar por empresa e competência usando `competencia_de` e `competencia_entregue`. Incluir a competência 09, conforme o registro da retomada. (`app/ponto/services/passivo_s84.py:38`, `app/folha/export.py:668`, `app/docs/BACKLOG.md:1941`)

Contar colaboradores distintos, dias-colab e minutos por competência.

| Universo | Colabs | Dias-colab | Impacto financeiro |
|---|---|---|---|
| Abertas | [nao verificado] | [nao verificado] | [nao verificado] |
| Exportadas | [nao verificado] | [nao verificado] | [nao verificado] |

Os 122 dias e 40 colaboradores pertencem à medição histórica de 27/10. (`app/docs/BACKLOG.md:1941`)

### 3. CABE NA ORIGEM?

**Cura no produtor da grade.** A divergência nasce na atribuição dos marcos, antes da lavratura. Validação cadastral ou aviso isolado deixa a contradição existente. (`app/escala/utils.py:595-604`, `app/ponto/services/cartorio.py:763-785`)

A cura deve consumir coerentemente o par já reconhecido, respeitando a guarda [nome] vigente e distinguindo pausa realizada de cumprimento do horário cadastrado. A classe de cadastro x realidade tem seu escritor no motor, conforme o aval ATA-PAUSA-NO-MOTOR. (`app/docs/CORTES.md:672`, `app/docs/CORTES.md:518`)

### 4. ARQUIVOS DA CURA

- `app/escala/utils.py:524` — alinhamento por papel e reconciliação.
- `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:321` — regressão, convergência e controles noturnos.
- `app/ponto/motor_calculo_v2.py:1854` — publicação de cadastro x realidade, caso a medição confirme essa classe.

### 5. DECISÃO

**Medir primeiro.** A entrada de obra exige impacto atual. Abaixo de dez colaboradores e sem dinheiro exportado errado, cabe saída simples. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:744`)

Leis e cortes lidos:

- L-001, L-002, L-003 e L-007 — origem, autoridade única, medição na fonte e escritor único. (`app/docs/LEIS.md:59-65`)
- L-084 e L-099 — cadastro x realidade e dono estrutural. (`app/docs/LEIS.md:118`, `app/docs/LEIS.md:124`)
- L-092, L-113 e L-121 — exportadas e reconstrução das projeções. (`app/docs/LEIS.md:127`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:144`)
- ATA-PAUSA-NO-MOTOR e [nome] corrigido. (`app/docs/CORTES.md:518`, `app/docs/CORTES.md:672`)

O defeito tem fundamento no código. A autorização para retomar a construção depende da medição atual. (`CLAUDE.md:233-238`)

## 20/12 03:21 · sessao 1c4936061929 · A4-PUSH-FILA-DO-VERIF-PB2 · leitura · origem=Code

RESUMO: achado | proximo: medir primeiro | onde: app/api/views.py:1819

### 1. JA FAZ?

**O defeito permanece na cópia.** O reenvio reabre a ausência, mas deixa escapar a reabertura do chamado do DP. `app/ponto/services/ausencia.py:1556-1558`, `app/api/views.py:1819-1827`.

Caminho completo:

- O POST autenticado de `api_ausencias` chama `criar_ausencia` com `se_existir='devolver_mesmo_fato'`. `app/api/views.py:1655-1668,1791-1799`.
- `_lancar_ausencia` procura o mesmo colaborador, tipo e data. Encontrando a rejeitada sem conflito, chama `_reabrir`. `app/ponto/services/ausencia.py:515-577`.
- `_reabrir` muda o estado conforme `estado_inicial` e devolve `_criada=False` e `_reaberta=True`. A API responde `ja_recebido` antes de chamar `abrir_chamado_ausencia_colab`. `app/ponto/services/ausencia.py:1542-1558`, `app/api/views.py:1819-1827`.
- O consumidor do `post_save` também deixa escapar o caso. Ele fecha chamados de ausências decididas, enquanto a reconciliação de silêncio exclui `ausencia_colab`. `app/ponto/signals.py:289-318`, `app/ponto/services/ausencia.py:1012-1037`, `app/chamados/services/silencio_ausencia.py:24`.
- A reabertura já existe em `ChamadoColaborador.abrir`, que encontra o chamado anterior e delega seu renascimento à porta canônica. A PWA alcança esse caminho. `app/chamados/models.py:1005-1024,1084-1126`, `app/ponto/views.py:2695-2696`.

### 2. QUANTO AFETA?

Sonda exata, somente leitura:

1. Selecionar `Ausencia` com `status__in=ABERTAS`. Separar `aguardando_documento` e `aguardando_decisao`. `app/ponto/models.py:716-725`, `app/ponto/services/ausencia.py:1073`.
2. Cruzar com `LogAuditoria`, modelo `Ausencia`, ação `editar`, estado anterior `rejeitada`, posterior em `ABERTAS`, descrição contendo `BUG 113: reaberta sobre a rejeicao anterior` e autor correspondente ao colaborador. Considerar a última reabertura do ciclo atualmente aberto. `app/core/models.py:285-307`, `app/ponto/services/ausencia.py:1182-1185,1550-1552`.
3. Consultar `ChamadoColaborador` pela chave exata `colaborador`, `modulo_origem='ausencia_colab'`, `contexto_json__ausencia_id=ausencia.pk`. Identificar os pedidos sem chamado em `VIVOS` e conferir a fila efetiva pelo juiz `qs_na_fila`. `app/ponto/services/ausencia.py:965-983`, `app/chamados/catalogo/motor.py:24`, `app/chamados/services/painel.py:158-190`.
4. Nos chamados encerrados, chamar `recusa_da_reabertura(humano=False)` e considerar as guardas externas de `_renascer_por_premissa_viva`, distinguindo recusas legítimas dos chamados que poderiam renascer. `app/chamados/models.py:1105-1122,1419-1464`.
5. Expandir os dias decorridos até hoje por `dias_da_ausencia`. Classificar cada dia por `competencia_do_dia_entregue`, que chama o juiz da janela empresarial e `competencia_entregue`. Contar colaboradores distintos e pares distintos `(colaborador_id, dia)` por competência. `app/ponto/turnos.py:2922-2938`, `app/chamados/services/vigia_fio.py:839-861`, `app/folha/export.py:668-706`.

| Competência | Colabs | Colab-dias |
|---|---|---|
| Aberta | [nao verificado] | [nao verificado] |
| Exportada | [nao verificado] | [nao verificado] |

**Limite da sonda:** ela mede candidatos vivos ao defeito. A atribuição exclusiva à API é [nao verificado], pois a API e a PWA compartilham o produtor e a trilha registra a transição sem identificar a porta HTTP. `app/api/views.py:1791-1798`, `app/ponto/views.py:2685-2691`, `app/ponto/services/ausencia.py:576-577,1182-1185`.

Dinheiro exportado errado [nao verificado].

### 3. CABE NA ORIGEM?

Sim, na porta do reenvio. Aviso ou validação seriam insuficientes. A cura é reconhecer `_reaberta=True` e alcançar `abrir_chamado_ausencia_colab`, que já usa o escritor canônico `ChamadoColaborador.abrir`. Preservar a idempotência do retry de uma ausência já viva. `app/api/views.py:1819-1827`, `app/ponto/services/ausencia.py:520-527,942-990`, `app/chamados/models.py:1005-1024`.

### 4. Arquivos da cura proposta

- `app/api/views.py:1819` — corrigir o desvio do reenvio.
- `app/ponto/tests/test_chamado_ausencia_colab.py:35` — provar a reabertura pelo POST.
- `app/ponto/tests/test_lost_update_ausencia_c5.py:195` — conferir o contrato existente de idempotência.

### Demais itens

- **Dois pushes na PWA:** confirmados no nascimento do chamado, pelo escritor e pela view. `app/ponto/services/ausencia.py:986-989`, `app/ponto/views.py:2695-2701`.
- **Textos manuais:** permanecem na reversão e na materialização, apesar do mapa `ESPERA`. `app/ponto/views.py:2740-2744`, `app/chamados/services/materializacao.py:1087-1095`, `app/ponto/services/dia_decidido.py:146-149`.
- **Histórico:** o link navega para outra página cujo retorno perde a referência ao formulário anterior, com reprodução em navegador [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:258`, `app/templates/ponto/historico_atestados.html:51-53`.
- **Selo:** o teste do push compara frases literais, permitindo uma cópia idêntica de `ESPERA`. Execução do mutante [nao verificado]. `app/ponto/tests/test_push_diz_a_espera.py:21-71`.

### 5. Decisão proposta

**Medir primeiro.** A ENTRADA-DE-OBRA determina saída simples abaixo de dez colaboradores e sem dinheiro exportado errado. O corte também exige verificar dependência de juiz em outra obra viva, atualmente [nao verificado]. `CLAUDE.md:233-239`, `app/docs/CORTES.md:744,855`.

Leis consultadas:

- L-001 — cura na origem. `app/docs/LEIS.md:59`.
- L-002 e L-003 — autoridade única e medição pela função real. `app/docs/LEIS.md:60-61`.
- L-007 — escritor único com trilha. `app/docs/LEIS.md:65`.
- L-090, L-092 e L-113 — competência e tratamento do exportado. `app/docs/LEIS.md:125,127,160-161`.
- L-123 — padrão da cura: escritor único. `app/docs/LEIS.md:146`, `app/docs/GLOSSARIO.md:12`.



## 20/12 03:20 · sessao eebbab65b352 · DIA-FILA-ABANDONO-COMPETENCIA · leitura · origem=Code

RESUMO: achado | proximo: medir primeiro | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:95-101

## 1. JÁ FAZ? Defeito confirmado

O caminho atual é:

- **Gatilho:** `Command.handle`, com `--apply`. O comando está cadastrado como ação de RH sob ordem. `app/config/crons.py:1520`, `app/ponto/management/commands/marcar_abandono_provisorio.py:18-24`
- Seleciona colaboradores ativos, com usuário e onboarding completo. Chama `turnos_do_colab`, seleciona o último turno aberto com entrada, exige pelo menos 72 horas decorridas e quatro dias de diferença desde `data_turno`. `app/ponto/management/commands/marcar_abandono_provisorio.py:40-71`
- O julgamento passa por `_carregar_dias_das_batidas`, `_turnos_do_colab_puro` e `parear_turnos`. `app/ponto/turnos.py:1864-1879`, `app/ponto/turnos.py:3224`, `app/ponto/turnos.py:1951-1955`
- Percorre D+1 até ontem. A consulta a `competencia_entregue` fica condicionada a `not alcancado_antes`. **Os dias alcançados pela regra antiga escapam da guarda.** `app/ponto/management/commands/marcar_abandono_provisorio.py:87-101`
- `garantir_ausencia` chama `criar_ausencia`, que pode criar uma falta ou reabrir uma rejeitada. A porta retirou expressamente a recusa por período fechado. `app/ponto/services/ausencia.py:754-764`, `app/ponto/services/ausencia.py:456-464`, `app/ponto/services/ausencia.py:543-577`, `app/ponto/services/ausencia.py:672-710`

O próprio teste atual contempla o escape. Com as competências 10 e 11 entregues, espera a criação dos dias 21, 22 e 23/10 quando o alcance antigo passa a valer. `app/ponto/tests/test_abandono_nucleo.py:128-153`

## 2. QUANTO AFETA?

Sonda exclusivamente de leitura, em três etapas:

1. **Alcance atual:** consultar `Colaborador` com `situacao='ativo'`, `usuario__isnull=False` e `onboarding_completo=True`. Chamar `turnos_do_colab` na mesma janela de 365 dias, aplicar os cortes do comando e enumerar D+1 até ontem, identificando `alcancado_antes`. `app/ponto/management/commands/marcar_abandono_provisorio.py:28-71`, `app/ponto/management/commands/marcar_abandono_provisorio.py:87-101`

2. **Escritas potenciais:** para cada dia alcançado, consultar `ausencias_sobrepostas`. Verificar também `Ausencia` rejeitada do mesmo colaborador, tipo e data, seguindo o ramo de reabertura e seu juiz `linha_que_veta`. Contar separadamente criação, reabertura e retorno idempotente. `app/ponto/turnos.py:2941-2973`, `app/ponto/services/ausencia.py:516-599`

3. **Acervo vivo:** consultar `Ausencia` com `tipo='falta'`, descrição contendo `[ABANDONO_PROVISORIO]` e excluir `status='rejeitada'`. O marcador também pode estar numa descrição acrescentada por reabertura. `app/ponto/management/commands/marcar_abandono_provisorio.py:104-110`, `app/ponto/services/ausencia.py:1545-1555`

Em todas as etapas, chamar `competencia_do_fato(colab, dia)` e `competencia_entregue(empresa_id, mes, ano)` para cada competência. Agrupar por empresa e competência, contando colaboradores distintos e pares colaborador-dia. K6 consulta o `ExportacaoDominio` vigente e não invalidado. `app/ponto/services/fechamento.py:1991-1993`, `app/folha/export.py:668-708`

| Medida | Aberta (K6 falso) | Exportada (K6 verdadeiro) |
|---|---|---|
| Colaboradores alcançados | [nao verificado] | [nao verificado] |
| Dias com criação ou reabertura potencial | [nao verificado] | [nao verificado] |
| Colaboradores com abandono vivo | [nao verificado] | [nao verificado] |
| Dias de abandono vivos | [nao verificado] | [nao verificado] |

Dinheiro exportado errado e minutos afetados: [nao verificado].

A presença de falta provisória, por si só, não comprova desconto. O juiz da folha seleciona ausências aprovadas. `app/ponto/turnos.py:2599-2608`

## 3. CABE NA ORIGEM?

**Cura no escritor de abandono**, em `Command.handle`. Aplicar K6 a todos os dias antes de chamar `garantir_ausencia`, aproveitando a trava de entrega já adquirida. Validação de cadastro não cobre esse escape. `app/ponto/management/commands/marcar_abandono_provisorio.py:73-110`

O aviso e a conferência antes do `--apply` servem como saída operacional condicionada à medida. `app/docs/BACKLOG.md:1931`

## 4. Arquivos que a cura tocaria

- `app/ponto/management/commands/marcar_abandono_provisorio.py:95-101` — ampliar a guarda existente.
- `app/ponto/tests/test_abandono_nucleo.py:128-153` — corrigir a expectativa que admite escrita em competência entregue.

## 5. Decisão proposta

**Medir primeiro.** Abaixo de dez colaboradores e sem dinheiro errado exportado, saída simples ao DP. Acima desse limite, encaminhar como fatia da DIA-DA-BATIDA-JUIZ-UNICO, que permanece aberta e fornece o juiz consumido pelo comando. `CLAUDE.md:233-239`, `app/docs/BACKLOG.md:1929`, `app/docs/CORTES.md:854-855`

Leis e cortes lidos:

- **L-003** — medição pela função real. `app/docs/LEIS.md:61`
- **L-007** — escritor canônico. `app/docs/LEIS.md:65`
- **L-026 e L-090** — competência pelo corte da empresa. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`
- **L-113** — preservação do TXT anterior, trilha e DIFF antes de ato de frota. `app/docs/LEIS.md:160`
- **JUIZ-COMPETENCIA-ENTREGUE-NASCE** — autoridade de K6. `app/docs/CORTES.md:489`
- **LACO-MEDE-IMPACTO-1712-1530** e **ENTRADA-E-LACO-POR-CLASSE-1912-1600** — dimensionamento e dependência da obra dona. `app/docs/CORTES.md:744`, `app/docs/CORTES.md:854-859`



## 20/12 03:20 · sessao 054f7126bfac · - · - · origem=Ronald (tmux)

**Sonda proposta, somente leitura**

- Selecionar `Ausencia` com `status__in=ABERTAS`, usando a autoridade de `esta_aberta` (app/ponto/models.py:716-725, app/ponto/services/ausencia.py:1073).
- Identificar a reabertura mais recente do ciclo vigente em `LogAuditoria`, modelo `Ausencia`, ação `editar`, estado anterior `rejeitada`, estado posterior em `ABERTAS` e descrição contendo `BUG 113: reaberta sobre a rejeicao anterior`. Conferir autoria do próprio colaborador (app/core/models.py:285-307, app/ponto/services/ausencia.py:1182-1185,1550-1552).
- Pela chave `colaborador`, `modulo_origem='ausencia_colab'`, `contexto_json__ausencia_id=a.pk`, procurar ausência de chamado em `COBRANCA`, distinguindo encerrados, registrados e inexistentes (app/ponto/services/ausencia.py:965-985, app/chamados/catalogo/motor.py:24-31).
- Nos encerrados, chamar o juiz de leitura `ch.recusa_da_reabertura(marcos=None, humano=False)` e conferir também as guardas externas de renascimento, separando recusas legítimas (app/chamados/models.py:1105-1122,1419-1464,1492-1493).
- Expandir os dias decorridos até hoje com `dias_da_ausencia` e classificar cada dia por `competencia_do_dia_entregue(dia, empresa)`, que chama a janela empresarial e o juiz do TXT vigente (app/ponto/turnos.py:2922-2938, app/chamados/services/vigia_fio.py:839-861, app/folha/export.py:668-706). Contar distintos colaboradores e pares `(colaborador_id, dia)` por competência aberta ou exportada. Totais [nao verificado].

A trilha de transição registra estados e autor, enquanto a origem API/PWA aparece no log operacional. A atribuição exclusiva à API permanece [nao verificado] (app/ponto/services/ausencia.py:1182-1185, app/api/views.py:1750-1756, app/ponto/views.py:2651-2657). O censo proposto mede os candidatos vivos e o passivo de fila. A existência de dinheiro exportado errado permanece [nao verificado].

## 20/12 03:19 · sessao 48a6d469fd41 · - · - · origem=Ronald (tmux)

**Achado confirmado na cópia.** O POST autenticado `api_ausencias` (`app/api/views.py:1655-1666`) chama `criar_ausencia` com `se_existir='devolver_mesmo_fato'` (`app/api/views.py:1791-1799`). O produtor busca o mesmo colaborador, tipo e data e, encontrando rejeitada sem conflito, chama `_reabrir` (`app/ponto/services/ausencia.py:515-577`). Esta muda o estado, devolvendo `_criada=False` e `_reaberta=True` (`app/ponto/services/ausencia.py:1542-1558`). A API responde `ja_recebido` antecipadamente, deixando de chamar `abrir_chamado_ausencia_colab` (`app/api/views.py:1819-1828`).

O consumidor de `post_save` também deixa escapar esse caso. Ele reconcilia cobranças e fecha chamados de ausências decididas (`app/ponto/signals.py:289-318`), enquanto seu universo de reconciliação exclui `ausencia_colab` (`app/chamados/services/silencio_ausencia.py:22-26`).

A cura proposta é distinguir a reabertura efetiva do retry idempotente na porta da API. O escritor existente `abrir_chamado_ausencia_colab` identifica o chamado pela ausência, e `ChamadoColaborador.abrir` já delega o renascimento à porta canônica (`app/ponto/services/ausencia.py:965-990`, `app/chamados/models.py:1001-1024,1084-1126`). Preservar o contrato do retry concorrente já testado (`app/ponto/tests/test_lost_update_ausencia_c5.py:221-238`).

Para medir, cruzar ausências abertas com a última transição rejeitada → aberta no `LogAuditoria`, os chamados da chave exata e a fila real `qs_na_fila` (`app/core/models.py:285-307`, `app/ponto/services/ausencia.py:1182-1185`, `app/chamados/services/painel.py:158-190`). Chamar `recusa_da_reabertura` para encerrados e considerar as guardas adicionais do renascimento (`app/chamados/models.py:1105-1122,1419-1464`). Expandir dias pelo juiz `dias_da_ausencia` (`app/ponto/turnos.py:2922-2938`). Atribuição específica à API permanece [nao verificado], pois API e PWA compartilham a reabertura, cuja trilha recebe `request=None` (`app/ponto/services/ausencia.py:576-577`, `app/ponto/views.py:2685-2691`). Quantidade atual [nao verificado].

Os dois pushes da PWA permanecem no nascimento, um pelo helper e outro pela própria view (`app/ponto/services/ausencia.py:986-989`, `app/ponto/views.py:2695-2701`).

## 20/12 03:19 · sessao 8bf8b716cbbb · - · - · origem=Ronald (tmux)

- **Dois pushes na PWA:** confirmado no código, quando o chamado é recém-criado. `submeter_ausencia` chama o escritor que já envia push e depois envia outro diretamente (`app/ponto/views.py:2695-2701`, `app/ponto/services/ausencia.py:986-989`).
- **Textos manuais:** persistem no retorno da reversão de rejeição e na descrição da ausência materializada, embora exista o mapa central `ESPERA` (`app/ponto/views.py:2740-2744`, `app/chamados/services/materializacao.py:1087-1095`, `app/ponto/services/dia_decidido.py:146-149`).
- **Histórico:** o link navega para outra página, cujo botão Voltar leva à lista sem identificar o formulário anterior (`app/templates/ponto/partials/painel_ausencia.html:148,258`, `app/templates/ponto/historico_atestados.html:51-53`, `app/templates/ponto/ausencias.html:203-217`). Reprodução em navegador [nao verificado].
- **Selo:** os testes do push verificam frases literais, permitindo uma cópia idêntica do mapa (`app/ponto/tests/test_push_diz_a_espera.py:21-71`). O escritor atualmente consulta `ESPERA` (`app/ponto/services/ausencia.py:953,987`). Execução do mutante [nao verificado].

## 20/12 03:17 · sessao cdc76564327e · ROTULO-APLICADA-SEM-BATIDA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e selos | onde: app/chamados/services/explicador.py:105

**Verde de sintaxe.** `python3 -m py_compile` e `git diff --check` passaram nos três arquivos alterados. Suite, RED executado e morte dos mutantes [nao verificado]. [nao verificado]

[Diff integral da volta 3](/tmp/tmp.qtuUoO594i/rotulo-volta3.patch) · [r.md](/tmp/tmp.qtuUoO594i/r.md)

## Decisões

- **D1.** A pergunta muda encerrada pelo C6 recebe `resolvida`, `ninguem`, `Nada a fazer.`, `prova_batida=False`, `sem_resposta=True` e o motivo correspondente ao juiz da tranca. O resumo por dono exclui os itens resolvidos. `app/chamados/services/explicador.py:105-116,206-215`.
- **D2.** Silêncio encerrado e resposta destinada à Pauta do DP possuem contagens próprias. As frases anteriores são preservadas quando ambos os grupos estão vazios. `app/chamados/services/desenlace.py:67-104`.
- **D3.** O template existente já apresenta `Encerrada: <motivo>.` para itens resolvidos sem prova. `app/templates/chamados/partials/modal_fio.html:480-489`.
- **D4.** Confirmada a contradição adicional. O C6 encerra pela tranca antes da resposta, e o C7 dispensa o veredito de dia trancado. A cura usa `resposta_para_dp=True`, com motivo e contagem próprios. `app/chamados/juizes.py:1607-1613`, `app/chamados/models.py:2129-2148`, `app/chamados/services/explicador.py:117-128`.
- **D5.** Análise de custo abaixo.
- **D6.** Delta restrito a `app/chamados/services/explicador.py:105`, `app/chamados/services/desenlace.py:67` e `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333`.
- **D7.** Seis testes novos pelo produtor real, com relógio congelado e renderização do modal. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:36,108-123,333-454`.

LEI-AKITA: origem=app/chamados/services/explicador.py:105, testemunha=chamados/juizes.py::pergunta_viva:940, RED=app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333, quem-mais-le=desenlace.py:67 e modal_fio.html:480, juizes novos=0, padrao=Single Source of Truth.

## D5 — Custo

A propriedade `estado` já consulta C6 antes de devolver `PENDENTE`. A chamada adicional reutiliza o memo por instância, mesmo quando C7 faz curto-circuito por outra pergunta. `app/chamados/models.py:3713-3722,2144-2148`, `app/chamados/juizes.py:918-981,1711-1724`.

| PENDENTE | C7 pode fechar | C7 não pode fechar |
|---|---:|---:|
| Viva | — | +0 SQL |
| Encerrada sem tranca efetiva | +0 | +0 |
| Encerrada por tranca efetiva | +2, +4 ou +5 | +2, +4 ou +5 |

O custo adicional da tranca decorre da releitura do toque humano. Empresa e período já estão aquecidos pelo C6. São duas consultas sem célula, quatro com célula sem chamado e cinco com célula e chamado. `app/chamados/juizes.py:1166-1222,1382-1418,1450-1511`.

Quando `tranca_da_consulta` já alimentou a instância, o delta é zero. D4 apresenta o mesmo custo incremental de leitura da tranca. `app/chamados/juizes.py:1111-1118,1312-1336`.

Pela análise estática, os selos de identidade e teto dispensam alteração. Suas fixtures possuem perguntas mudas em competência aberta e reutilizam as mesmas instâncias. O teto permanece 1238. `app/chamados/tests/test_selo_teto_modal.py:40-97,155-163,187`, `app/chamados/tests/test_selo_identidade_fio_explicacao.py:34-91`, `app/chamados/services/fio.py:558-573`.

SQL medido e execução dos selos [nao verificado].

## RED esperado

Todos os testes abaixo pertencem a `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py`, classe `ResumoSoDizGravadoComBatidaTest`.

| Teste novo | Falha esperada na base | Mutante | [nao verificado]
|---|---|---|
| `test_RED_muda_trancada_encerrada_no_cartao_e_no_modal` (333) | Item aberto, cartão incorreto e espera pelo colaborador | M9, M10, M11 |
| `test_RED_destrancar_devolve_sem_resposta_sem_carimbar` (349) | Estado incorreto enquanto trancada | M9, M11 |
| `test_RED_muda_encerrada_pela_celula_sem_carimbo` (367) | Muda encerrada permanece aberta | M9, M10 |
| `test_RED_disputa_mista_conta_so_a_muda_viva` (377) | Resumo conta duas mudas | M9, M11 |
| `test_RED_mistura_muda_batida_e_outra_via_conta_cada_uma` (393) | Silêncio entra na contagem sem prova | M9, M10 |
| `test_RED_resposta_de_dia_trancado_vai_para_pauta_dp` (421) | Item aguarda validação indevidamente | Retirada de D4, M9, M10, M11 |

Mutante específico de D4 em texto. Remover o bloco de encerramento pela tranca no ramo `RESPONDIDA` (`app/chamados/services/explicador.py:118-124`). Deve falhar o último teste na linha 435.

O teste existente de resposta sem veredito em dia aberto decidido pelo admin protege a espera legítima de validação. `app/chamados/tests/test_explicador_disputa.py:167-180`.

RED efetivamente executado [nao verificado].

## Mutantes M1–M11

O dado raspado contém os mecanismos e o placar de M1–M8. Os hunks originais não foram fornecidos, portanto sua aplicabilidade literal está [nao verificado].

M1, M4, M6, M7 e M8 têm os alvos semânticos preservados. M2, M3 e M5 foram reconstituídos em função das novas contagens de `app/chamados/services/desenlace.py:70-84`.

Todos os onze patches abaixo passaram individualmente em `git apply --check --recount --unidiff-zero`. Morte dos mutantes [nao verificado].

Os testes indicados pertencem ao mesmo arquivo da tabela RED. [nao verificado]

### M1 — Célula absolvida vira prova

Teste `test_RED_celula_absolveu_sem_batida_e_outra_via`, linha 136. [nao verificado]

```diff
diff --git a/app/chamados/services/explicador.py b/app/chamados/services/explicador.py
--- a/app/chamados/services/explicador.py
+++ b/app/chamados/services/explicador.py
@@ -142 +142 @@
-        prova_batida = ramo in RAMOS_COM_BATIDA
+        prova_batida = ramo in RAMOS_COM_BATIDA or ramo == 'via_lei_sem_acusacao_ou_indisponivel'
```

### M2 — Suprime o grupo sem prova

Teste `test_RED_uma_batida_e_uma_outra_via`, linha 146. [nao verificado]

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -72,2 +72 @@
-            _sem_prova = sum(1 for i in _itens if i.get('gravou') is not False and not i.get('prova_batida')
-                             and not i.get('sem_resposta') and not i.get('resposta_para_dp'))
+            _sem_prova = 0
```

### M3 — Dupla contagem de recusa e falha

Testes `test_RED_recusa_e_outra_via_contam_uma_vez_cada`, linha 177, e `test_RED_validada_sem_gravar_e_outra_via`, linha 190. [nao verificado]

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -72 +72 @@
-            _sem_prova = sum(1 for i in _itens if i.get('gravou') is not False and not i.get('prova_batida')
+            _sem_prova = sum(1 for i in _itens if not i.get('prova_batida')
```

### M4 — Carimbo afirma aplicação

Teste `test_RED_testemunha_diz_carimbada_mesmo_sem_batida`, linha 226. [nao verificado]

```diff
diff --git a/app/chamados/services/materializacao.py b/app/chamados/services/materializacao.py
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -975 +975 @@
-        return {'estado': 'carimbada', 'detalhe': ''}
+        return {'estado': 'aplicada', 'detalhe': ''} [nao verificado]
```

### M5 — Afirma ausência de batida preservada

Teste `test_RED_motivo_retratado_nao_nega_batida_viva_da_pergunta`, linha 232. [nao verificado]

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -80 +80 @@
-                _partes_resolvidas.append('%d sem prova de batida desta resposta (motivo por pergunta abaixo)' % _sem_prova)
+                _partes_resolvidas.append('%d sem batida no espelho (motivo por pergunta abaixo)' % _sem_prova)
```

### M6 — Oculta itens resolvidos

Testes `test_RED_modal_mostra_motivo_da_celula_e_recusa_e_oculta_prova`, linha 258, e `test_RED_modal_mostra_item_legado_sem_chave_prova`, linha 279. [nao verificado]

```diff
diff --git a/app/templates/chamados/partials/modal_fio.html b/app/templates/chamados/partials/modal_fio.html
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -480 +480 @@
-          {% for it in chamado.explicacao.itens %}{% if it.estado != 'resolvida' or not it.prova_batida or it.gravou == False %}
+          {% for it in chamado.explicacao.itens %}{% if it.estado != 'resolvida' %}
```

### M7 — Retira a prova da lâmpada

Teste `test_MORDE_lampada_espelho_prova_batida_vinculada`, linha 310. [nao verificado]

```diff
diff --git a/app/chamados/services/explicador.py b/app/chamados/services/explicador.py
--- a/app/chamados/services/explicador.py
+++ b/app/chamados/services/explicador.py
@@ -142 +142 @@
-        prova_batida = ramo in RAMOS_COM_BATIDA
+        prova_batida = ramo in RAMOS_COM_BATIDA and ramo != 'lampada_espelho'
```

### M8 — Disputa vazia afirma gravação

Teste `test_RED_disputa_sem_perguntas_nao_afirma_gravacao`, linha 327. [nao verificado]

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -103 +103 @@
-                    'estado': 'Tudo validado e gravado.' if _itens else 'Nenhuma pergunta nesta disputa.',
+                    'estado': 'Tudo validado e gravado.',
```

### M9 — PENDENTE decide somente pelo estado

Teste `test_RED_disputa_mista_conta_so_a_muda_viva`, linha 377. [nao verificado]

```diff
diff --git a/app/chamados/services/explicador.py b/app/chamados/services/explicador.py
--- a/app/chamados/services/explicador.py
+++ b/app/chamados/services/explicador.py
@@ -106,8 +105,0 @@
-        # O estado ja leu o C6, cujo memo por instancia atende esta consulta.
-        if not pergunta_viva(p):
-            motivo = ('sem resposta do colaborador; a competencia deste dia esta trancada'
-                      if dia_da_pergunta_trancado(p) else
-                      'sem resposta do colaborador; o dia ja nao pede esta resposta')
-            base.update(estado='resolvida', dono='ninguem', acao='Nada a fazer.',
-                        prova_batida=False, sem_resposta=True, motivo=motivo)
-            return base
```

### M10 — Silêncio volta a contar como sem prova

Teste `test_RED_mistura_muda_batida_e_outra_via_conta_cada_uma`, linha 393. [nao verificado]

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -70 +70 @@
-            _sem_resposta = sum(1 for i in _itens if i.get('sem_resposta'))
+            _sem_resposta = 0
@@ -73 +73 @@
-                             and not i.get('sem_resposta') and not i.get('resposta_para_dp'))
+                             and not i.get('resposta_para_dp'))
```

### M11 — Motivo específico da tranca desaparece

Teste `test_RED_muda_trancada_encerrada_no_cartao_e_no_modal`, linha 333. [nao verificado]

```diff
diff --git a/app/chamados/services/explicador.py b/app/chamados/services/explicador.py
--- a/app/chamados/services/explicador.py
+++ b/app/chamados/services/explicador.py
@@ -108,3 +108 @@
-            motivo = ('sem resposta do colaborador; a competencia deste dia esta trancada'
-                      if dia_da_pergunta_trancado(p) else
-                      'sem resposta do colaborador; o dia ja nao pede esta resposta')
+            motivo = 'sem resposta do colaborador; o dia ja nao pede esta resposta'
```

**Entrega do construtor concluída.** Certificação do RED, dos mutantes e dos selos pendente com o Code e o verificador [nao verificado].

## 20/12 03:07 · sessao 456cfa2aa1fa · ROTULO-APLICADA-SEM-BATIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: completar a correcao de B2 para perguntas encerradas pela tranca | onde: app/chamados/services/explicador.py:102

## Achados

### B1 — BLOQUEIA — A contradição da pergunta trancada permanece

O resumo pode dizer «Tudo resolvido: 1 sem prova de batida desta resposta», enquanto o detalhe manda aguardar a resposta do colaborador. `app/chamados/services/desenlace.py:67-91`, `app/templates/chamados/partials/modal_fio.html:480-483`.

**Contraexemplo concreto:**

- Uma disputa contém uma pergunta muda, sem validação e sem materialização. A competência é trancada. O teste existente comprova que a pergunta deixa de ser viva e que a disputa pode fechar, sem receber carimbo. `app/chamados/tests/test_c7_red_minimos.py:110-118,353-368`.
- A propriedade `estado` continua retornando `PENDENTE`. O explicador produz `sem_resposta`, com motivo vazio. `app/chamados/models.py:3713-3722`, `app/chamados/services/explicador.py:100-105`.
- O desenlace contabiliza esse item como sem prova **desta resposta**, embora nenhuma resposta exista. O modal mostra «Aguardando o COLABORADOR responder», sem explicar a tranca. `app/chamados/services/desenlace.py:70-89`, `app/templates/chamados/partials/modal_fio.html:482-483`.

O caminho é alcançável durante o encerramento assíncrono de competências grandes, pois a tranca precede o processamento dos chamados. `app/ponto/services/fechamento.py:1778-1800`, `app/chamados/services/competencia_trancada.py:305-332`.

É a parte restante de B2 do laudo anterior. A ocorrência atual em produção está [nao verificado].

### F1 — FILA — O motivo genérico ainda perde a natureza da escolha

Uma confirmação de presença respondida regularmente com «Confirma» aparece como «Encerrada: encerrada sem prova de batida desta resposta». A frase é literalmente verdadeira, mas deixa de informar que aquela pergunta foi concebida para resolver sem plantar ponto. `app/chamados/catalogo/perguntas.py:87-97`, `app/chamados/services/materializacao.py:1866-1885`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:267-282`.

A implementação cumpre D1 do brief. Resta uma melhoria semântica de apresentação. `x_3_brief.md`, `app/chamados/services/explicador.py:125-128`.

### F2 — FILA — Repetição dos detalhes entre cartões da mesma disputa

Contraexemplo concreto. Uma disputa D tem um chamado-container A e uma pergunta resolvida sem prova cujo destino é B. Ambos os cartões elegem D, recebem a mesma explicação e renderizam o mesmo item encerrado. `app/chamados/services/fio.py:161-182,319-349,558-573`, `app/templates/chamados/partials/modal_fio.html:69,477-489`.

A explicação por disputa já era compartilhada entre cartões. A volta amplia a quantidade de itens visíveis nessa apresentação existente. A repetição não constitui duplicação de perguntas no banco. `app/chamados/services/fio.py:319-322,561-573`.

## 1. Ramos verdadeiros do juiz

| Ramo | Prova de batida viva | Fundamento |
|---|---|---|
| `slot` | Sim | Colaborador, tipo, janela e ausência de retratação. `app/chamados/juizes.py:241-253,887-890` |
| `slot_vinculada` | Sim | Batida vinculada à pergunta, viva e na janela. `app/chamados/juizes.py:256-287,816-821` |
| `lampada_espelho` | Sim | Batidas vinculadas e vivas correspondentes às luzes dos marcos. `app/chamados/juizes.py:816-842` |
| `escolha_carimbo` | Dispensada | Testemunha é o carimbo. `app/chamados/juizes.py:803-806` |
| `via_identidade_ou_sem_dia` | Indeterminada | Retorna a via antes de procurar batida. `app/chamados/juizes.py:776-789` |
| `via_fora_da_janela` | Indeterminada | Testemunha é a via. `app/chamados/juizes.py:790-791` |
| `via_lei_sem_acusacao_ou_indisponivel` | Indeterminada | Testemunha é a via após consultar a lei. `app/chamados/juizes.py:792-802` |
| `destino_encerrado` | Indeterminada | Testemunha é o chamado-destino. `app/chamados/juizes.py:859-871` |
| `turno_saida` | Completude do turno | Existe saída que fecha o turno, sem identificação de batida desta resposta. `app/chamados/juizes.py:437-461,893-894` |
| `retratacao_com_trilha` | Indeterminada | Testemunha é o ato de auditoria. `app/chamados/juizes.py:294-305,744-748` |

**Classificação aprovada.** `RAMOS_COM_BATIDA` contém os três ramos que identificam batidas vivas. Os quatro retornos indiretos por `_materializacao_por_retratacao` também foram contemplados. `app/chamados/juizes.py:752,812,872,891,895`.

O alcance dessa prova merece precisão. `slot` admite reaproveitamento de uma batida sem vínculo de origem com a pergunta. `slot_vinculada` identifica o vínculo e a janela temporal. `app/chamados/juizes.py:241-287`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:100-108`.

## 2. Censo dos leitores

| Leitor | Consumo |
|---|---|
| Explicador | Veredito, ramo e estados de recusa. `app/chamados/services/explicador.py:122-137` |
| Desenlace | `prova_batida`, `gravou` e `estado`. `app/chamados/services/desenlace.py:67-92` |
| Fio | Testemunha, guarda de validação, explicação e desenlace. `app/chamados/services/fio.py:362-386,558-599,661-667` |
| Materializador | Estados de paridade, competência, aplicabilidade e espera. `app/chamados/services/materializacao.py:360-377,830-838` |
| Calendário | `aplicavel` e `ja_satisfeita`. `app/colaboradores/services/calendario.py:126-133` |
| Template | Frase, badges e itens da explicação. `app/templates/chamados/partials/modal_fio.html:118-121,237-281,477-489` |
| JS da Central | Recebe o HTML renderizado e o insere no painel. `app/templates/chamados/painel_gestao.html:556-564` |

Nenhum desses consumidores depende do antigo literal `aplicada` ou compara a frase do resumo. As comparações com `aplicada` encontradas pertencem a outras operações. `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:191,263,275`.

Consumidores externos por API, e-mail ou aplicativos [nao verificado].

## 3. Matriz do resumo

Considerando chamado vivo, C7 favorável e ausência da precedência de filhos vivos. `app/chamados/services/desenlace.py:48-63`.

| Combinação | Frase resultante | Referência |
|---|---|---|
| Tudo com prova | Tudo validado e gravado. | `app/chamados/services/desenlace.py:91-93` |
| Misto | Tudo resolvido: N com batida no espelho e M sem prova de batida desta resposta (motivo por pergunta abaixo). | `app/chamados/services/desenlace.py:85-90` |
| Somente outra via | Tudo resolvido: M sem prova de batida desta resposta (motivo por pergunta abaixo). | `app/chamados/services/desenlace.py:70-71,85-90` |
| Recusa | Tudo resolvido, mas N pergunta(s) SEM gravar ponto: N encerrada(s) pela recusa da porta (o fato de chao prevaleceu). | `app/chamados/services/desenlace.py:72-84` |
| Validada sem gravar | Tudo resolvido, mas N pergunta(s) SEM gravar ponto: N validada(s) e NAO gravada(s) (motivo por pergunta abaixo). | `app/chamados/services/desenlace.py:72-84` |
| Recusa ou falha mais itens sem prova | Acrescenta a contagem sem prova, excluindo os itens já contados por `gravou=False`. | `app/chamados/services/desenlace.py:68-81` |
| Sem itens | Nenhuma pergunta nesta disputa. | `app/chamados/services/desenlace.py:91-93` |
| Escolha confirmada | Tudo resolvido: 1 sem prova de batida desta resposta (motivo por pergunta abaixo). | `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:267-276` |

## 4. Escolha e confirmação

A nova frase é verdadeira para uma escolha legítima. O juiz exige o carimbo e o escritor resolve deliberadamente sem criar ou remover batida. A testemunha de aplicação ordinária retorna `None` para escolha. `app/chamados/juizes.py:803-806`, `app/chamados/services/materializacao.py:972-976,1866-1885`.

O problema restante de linguagem corresponde ao achado F1.

## 5. Custo

| Consulta na fixture do selo | Antes | Depois |
|---|---:|---:|
| Carga compartilhada da disputa | 3 | 3 |
| Pergunta data/hora com prova pelo slot | 2 | 2 |
| Escolha carimbada | 0 | 0 |
| Total | 5 | 5 |

Referências da decomposição. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:184-198`, `app/chamados/services/explicador.py:169-188`.

O booleano anterior já executava o juiz detalhado. O explicador aproveita o retorno da mesma chamada. **Delta estático por pergunta igual a zero.** `app/chamados/juizes.py:738-741`, `app/chamados/services/explicador.py:122-124`.

O selo do modal mede SQL, com teto de 1238 consultas. As novas condições do template consultam dicionários já produzidos. O teto permanece justificado para esta alteração. O tamanho do HTML aumenta conforme os itens exibidos. `app/chamados/tests/test_selo_teto_modal.py:81-97,155-163,187`, `app/templates/chamados/partials/modal_fio.html:480-489`.

Medição individual de todos os ramos, SQL do modal antes/depois e tamanho em bytes [nao verificado].

## 6. RED, mutantes e testes alterados [nao verificado]

O placar fornecido registra controle com 130 testes verdes, RED com 13 falhas e os oito mutantes mortos. `x_4_placar.txt:1-10`. [nao verificado]

| Mutante | Falhas | Mordida correspondente ao mecanismo |
|---|---:|---|
| M1 | 10 | Célula absolvida passa indevidamente a contar como prova. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:110-118` |
| M2 | 9 | Suprime o grupo sem prova. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:120-127` |
| M3 | 2 | Duplica a contagem de recusa e validada sem gravar. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:151-172` |
| M4 | 6 | Carimbo volta a afirmar aplicação. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:200-204` |
| M5 | 9 | Nega batida comprovadamente preservada após retratação do motivo. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:206-230` |
| M6 | 4 | Esconde célula absolvida, recusa, item legado e escolha. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:232-282` |
| M7 | 1 | Retira a prova específica da lâmpada. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:284-299` |
| M8 | 1 | Volta a afirmar gravação em disputa vazia. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:301-305` |

Os nomes das falhas correspondem aos mecanismos esperados. O RED apresentado também contém as mordidas específicas da volta 2. A asserção exata de cada falha e a composição efetivamente aplicada de cada patch mutante estão [nao verificado]. [nao verificado]

O RED geral é compatível com a retirada do delta da volta 2. A falha específica da mudança `aplicada` para `carimbada` está registrada em M4, ausente da lista do RED geral. A reversão integral de x_8 nesse RED está [nao verificado]. `x_4_placar.txt:2,6`. [nao verificado]

**Testes alterados** [nao verificado]

- As duas ordens de validação continuam exigindo batidas reais, horários, vínculos, carimbos e idempotência. `app/chamados/tests/test_bug_par_projetado.py:108-117,1150-1173`.
- O teste do passivo conserva a exigência de ausência de plantio indevido e igualdade da fotografia. `app/chamados/tests/test_bug_par_projetado.py:1208-1220`.
- O dublê positivo exige explicitamente `prova_batida=True` e existe a contraparte legada sem prova. `app/chamados/tests/test_bug_par_projetado.py:310-313`, `app/chamados/tests/test_desenlace.py:40-45`.
- As asserções de cinco consultas, retratação, recusa e prova positiva permanecem presentes. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:129-204`.

Não há enfraquecimento identificado nas asserções alteradas de x_8. O restante de B2 continua sem mordida específica nos testes novos. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:206-305`.

## 7. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | Nenhum identificado. O explicador consulta a autoridade existente. `app/chamados/services/explicador.py:98,122-124` |
| Derivação paralela | Nenhuma nova identificada. A constante classifica o ramo retornado. `app/chamados/juizes.py:752` |
| Import circular | Importação local à função. `app/chamados/services/explicador.py:96-98` |
| Consulta por pergunta no render | Nenhuma introduzida pelo delta. `app/templates/chamados/partials/modal_fio.html:480-489` |
| Selo sem mordida | Oito mutantes mortos no placar. Falta o caso restante de B2. `x_4_placar.txt:3-10` |
| Órfão | `prova_batida` possui produtor e dois leitores. `app/chamados/services/explicador.py:126`, `app/chamados/services/desenlace.py:70`, `app/templates/chamados/partials/modal_fio.html:480` |
| Rótulo que mente para o outro lado | Corrigido para batida preservada. Persiste a contradição da tranca. `app/chamados/services/desenlace.py:70-89`, `app/chamados/services/explicador.py:102-105` |

A volta fornecida registra 20.960 testes, zero vermelhos, zero fora da catraca e Ruff verde. `x_5_volta.txt:1`. [nao verificado]

O diff da obra preserva os escritores de batida e os mecanismos de exportação. Efeitos financeiros observados em produção [nao verificado]. `x_8_obra.patch`, `app/chamados/services/materializacao.py:948-976`.

## 8. Destino dos achados de x_9

| Achado anterior | Situação |
|---|---|
| B1 — Negação de batida existente | **Corrigido.** A frase afirma falta de prova. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:206-230` |
| B2 — Motivo oculto | **Parcialmente corrigido.** Resolvidas sem prova e recusadas aparecem. Permanece o caso da tranca. `app/templates/chamados/partials/modal_fio.html:480-489` |
| F1 — Disputa vazia | **Corrigido.** `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:301-305` |
| F2 — Escolha ordinária | **Corrigida a afirmação incorreta de outra via.** Resta a precisão do motivo, achado F1 deste laudo. `app/chamados/services/explicador.py:125-128` |
| F3 — Lâmpada sem mordida | **Corrigido.** Teste específico de lâmpada e M7 morto. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:284-299`, `x_4_placar.txt:9` |

## 9. Modal nas duas cascas

O carregamento inicial e o re-render parcial alimentam o mesmo template com o mesmo serviço e `com_explicacao=True`. `app/chamados/views.py:924,962-979`, `app/chamados/services/fio.py:697-742,754-758`.

| Estado do item | Apresentação no detalhe |
|---|---|
| `sem_resposta` | Dia, pergunta e espera pelo colaborador. |
| `aguarda_validacao` | Dia, pergunta e resposta aguardando decisão. |
| `validada_sem_gravar` | Dia, pergunta, motivo, responsável e ação. |
| `pendencia_admin` | Dia, pergunta e ação publicada pelo explicador. | [nao verificado]
| `resolvida`, prova falsa ou ausente | Dia, pergunta e «Encerrada: motivo». |
| `resolvida`, recusa | Dia, pergunta e motivo da recusa. |
| `resolvida`, prova verdadeira e sem recusa | Ocultada no bloco de explicação. |

`app/templates/chamados/partials/modal_fio.html:480-489`, `app/chamados/services/explicador.py:102-153`.

O novo bloco usa interpolação ordinária do Django, sem `safe` ou desativação do escape. A pergunta é truncada em 60 caracteres. A execução com texto malicioso está [nao verificado]. `app/config/settings/base.py:71-89`, `app/templates/chamados/partials/modal_fio.html:482-487`.

Cada item entra uma vez no laço de cada cartão. A repetição entre cartões da mesma disputa corresponde ao achado F2. Os testes novos conferem a presença dos motivos, a ausência da pergunta com prova naquele bloco e a ausência de botões. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:232-282`.

O fio administrativo de página inteira chama o montador com `com_explicacao=False` por padrão e utiliza outro template. `app/chamados/views.py:711-732`, `app/chamados/services/fio.py:448,558`.

**Veredito:** a obra resolve a afirmação de ausência de batida e as principais omissões do modal. O bloqueio restante é a apresentação contraditória da pergunta sem resposta encerrada pela tranca. `app/chamados/services/desenlace.py:70-89`, `app/chamados/services/explicador.py:102-105`.

## 20/12 03:06 · sessao 7b9687450031 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED, mutantes e suite | onde: app/colaboradores/services/situacional.py:25

## Entrega

- Busca delegada ao juiz, preservando o queryset de operação, empresa e praça (`app/colaboradores/services/situacional.py:16-26`).
- Censo conferido estaticamente. `views.py` tem 8 ocorrências e `situacional.py` tem zero (`app/core/tests/test_contract_busca.py:34-38`).
- Testes HTTP com relógio congelado, incluindo 131 colaboradores para exercitar a paginação (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:17`, `55`, `80-117`).

**LEI-AKITA:** origem=app/colaboradores/services/situacional.py:16, testemunha=core.busca.qs_colaborador:116, RED=app/core/tests/test_contract_busca.py:69, quem-mais-le=app/colaboradores/views.py:2759 e 2936, juizes novos=0, padrao=Single Source of Truth.

## RED-CERTO

| Mutante a aplicar | Teste que deve matá-lo | [nao verificado]
|---|---|
| Restaurar a busca manual com os três `icontains`. | `test_busca_por_nome_sem_acento_e_fora_de_ordem`, que espera 131 resultados para `silva jose`. A busca antiga devolveria zero (`test_lote_situacional_mesmo_recorte.py:113`). |
| Devolver `qs_colaborador(f_q)` diretamente. | `test_busca_preserva_o_gate_de_operacao_na_tela_e_no_lote`, que detectaria a inclusão do colaborador sem escala (`test_lote_situacional_mesmo_recorte.py:65`, `116`). |
| Comparar o termo somente com o nome. | `test_busca_por_cpf_inteiro_cru_e_mascarado`, que exige encontrar o colaborador pelo CPF (`test_lote_situacional_mesmo_recorte.py:108`). |

O teste de composição também passa a exigir a exclusão do CPF parcial (`test_lote_situacional_mesmo_recorte.py:103`). [nao verificado]

RED e mutantes aguardam execução pelo Code [nao verificado].

## Prova

- `py_compile` executado com sucesso nos três arquivos modificados. Usei seu entry point via `runpy`, interceptando a gravação do bytecode para respeitar a proibição de criar `__pycache__`.
- `git diff --check` passou. [nao verificado]
- Suite não executada, conforme solicitado. [nao verificado]

## Diff

```diff
diff --git a/app/colaboradores/services/situacional.py b/app/colaboradores/services/situacional.py
--- a/app/colaboradores/services/situacional.py
+++ b/app/colaboradores/services/situacional.py
@@ -15,16 +15,14 @@

 def filtrar_recorte(colabs_qs, *, f_empresa, f_praca, f_q):
     """Aplica os filtros SQL de empresa, praça e busca da tela e dos lotes."""
-    from django.db.models import Q
+    from core.busca import qs_colaborador

     if f_empresa.isdigit():
         colabs_qs = colabs_qs.filter(empresa_id=int(f_empresa))
     if f_praca.isdigit():
         colabs_qs = colabs_qs.filter(posto__praca_id=int(f_praca))
     if f_q:
-        colabs_qs = colabs_qs.filter(
-            Q(nome__icontains=f_q) | Q(cpf__icontains=f_q) | Q(matricula_hasner__icontains=f_q)
-        )
+        colabs_qs = colabs_qs.filter(pk__in=qs_colaborador(f_q).order_by().values('pk'))
     return colabs_qs


diff --git a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
--- a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
+++ b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
@@ -37,29 +37,32 @@
             hora_inicio=datetime.time(7), hora_fim=datetime.time(19),
             minutos_jornada=720)

-        def criar(numero, posto, nome, matricula, cpf=None):
+        def criar(numero, posto, nome, matricula, cpf=None, *, com_escala=True):
             cpf = cpf or str([cpf] + numero)
             usuario = User.objects.create_user(username=cpf)
             colab = Colaborador.objects.create(
                 cpf=cpf, nome=nome, matricula_hasner=matricula, empresa=posto.empresa,
                 posto=posto, usuario=usuario, onboarding_completo=True, situacao='ativo')
-            EscalaColaborador.objects.create(
-                colaborador=colab, posto=posto, tipo_escala=escala,
-                data_inicio=hoje - datetime.timedelta(days=30),
-                data_ancora_colaborador=hoje, ativa=True)
+            if com_escala:
+                EscalaColaborador.objects.create(
+                    colaborador=colab, posto=posto, tipo_escala=escala,
+                    data_inicio=hoje - datetime.timedelta(days=30),
+                    data_ancora_colaborador=hoje, ativa=True)
             return colab

         # Matrículas com o termo 87321, nomes em ordem inversa à de criação.
         cls.alvos = [
-            criar(i, posto, f'ALVO {i:03d}', 87321000 + i)
+            criar(i, posto, f'ALVO JOSÉ [nome] {i:03d}', 87321000 + i)
             for i in reversed(range(131))
         ]
         cls.fora_praca = criar(131, posto_outra_praca, 'ZZ OUTRA PRACA', 87321131)
         cls.fora_empresa = criar(132, posto_outra_empresa, 'ZZ OUTRA EMPRESA', 87321132)
-        # O termo 7321 também casa por nome ou CPF; o último não casa por nada.
+        # O termo 7321 casa por nome ou matrícula; CPF exige o número inteiro.
         cls.por_nome = criar(133, posto, 'ALVO 7321', 900133)
         cls.por_cpf = criar(134, posto, 'ALVO CPF', 900134, cpf='[cpf]')
         criar(135, posto, 'FORA DA BUSCA', 900135)
+        # Casa por nome e cairia no último lote, mas está sem escala vigente.
+        criar(136, posto, 'ZZ ALVO JOSÉ SEM ESCALA', 900136, com_escala=False)

         cls.leitor = User.objects.create_user(username='leitor-recorte')
         cls.leitor.user_permissions.add(Permission.objects.get(
@@ -100,7 +103,18 @@
     def test_empresa_praca_e_busca_compoem_o_mesmo_recorte(self):
         self._assert_recorte(
             {'empresa_id': self.empresa.pk, 'praca_id': self.praca.pk, 'q': '7321'},
-            [*self.alvos, self.por_nome, self.por_cpf])
+            [*self.alvos, self.por_nome])
+
+    def test_busca_por_cpf_inteiro_cru_e_mascarado(self):
+        for termo in ('[cpf]', '[cpf]'):
+            with self.subTest(termo=termo):
+                self._assert_recorte({'q': termo}, [self.por_cpf])
+
+    def test_busca_por_nome_sem_acento_e_fora_de_ordem(self):
+        self._assert_recorte({'q': 'silva jose'}, self.alvos)
+
+    def test_busca_preserva_o_gate_de_operacao_na_tela_e_no_lote(self):
+        self._assert_recorte({'q': 'jose alvo'}, self.alvos)

     def test_lote_recusa_sem_acao_antes_de_consultar_colaborador(self):
         self.client.force_login(self.staff)

diff --git a/app/core/tests/test_contract_busca.py b/app/core/tests/test_contract_busca.py
--- a/app/core/tests/test_contract_busca.py
+++ b/app/core/tests/test_contract_busca.py
@@ -31,8 +31,11 @@
 # exatamente a migracao que este censo mede. O que sobra em 239 e
 # `escala_buscar_colabs`, busca de PESSOA a mao, e segue na fila. Vinte e nove
 # viraram vinte e oito.
+# 20/12: `colaboradores/views.py` 10 -> 8. A tela e o lote do situacional
+# passaram a compartilhar `filtrar_recorte`, que recorta pelos IDs de
+# `core.busca.qs_colaborador`. Vinte e oito viraram vinte e seis.
 CENSO = {
-    'colaboradores/views.py': 10,
+    'colaboradores/views.py': 8,
     'ferias/views.py': 6,
     'relatorios/views.py': 4,
     'ponto/management/commands/checklist_golive.py': 4,
```

Diff aplicado na cópia autorizada, com três arquivos modificados. [nao verificado]

## 20/12 03:02 · sessao 390a0ce7a7c8 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: certificar o RED e tratar as ressalvas | onde: app/ponto/tests/test_reverter_exportada_sem_banco.py:36

## 1. Guarda da competência lavrada

**Não encontrei passagem com motivo vazio pelas três guardas.**

| Entrada | Normalização | Guarda |
|---|---|---|
| Regeneração | `celula.py:175` | `celula.py:254-257` |
| Edição | `celula.py:707` | `celula.py:717-719` |
| Reversão | `celula.py:1346` | `celula.py:1353-1356` |
| Corretor retroativo | `corrigir_escala_retroativa.py:64` | `corrigir_escala_retroativa.py:83-88` |
| Comando de reversão | `aplicar_col900.py:150` | `aplicar_col900.py:170-173` |

`None`, `''` e `'   '` produzem igualmente `''`. A regeneração consulta a lavra também nos ramos de vínculo vencido e rejulgamento. `app/ponto/portas/celula.py:140-142,316,342,400`.

**FILA 1 — projeção enganosa da reversão em DRY.** Com a célula lavrada da fixture de 10/08, DNA anterior existente e `--apesar-da-lavra '   '`, executar sem `--aplicar` anuncia `DRY -- repoe`. Executar com `--aplicar` barra a reversão. A divergência já existia e a projeção não escreve na célula. Ocorrência em produção [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:185-195`, `app/ponto/tests/test_contract_competencia_lavrada.py:263-280`.

## 2. Escritores, leitores e significado

| Produtor | Destino |
|---|---|
| Corretor retroativo | Regeneração passada e futura. `corrigir_escala_retroativa.py:235,247` |
| Propositor | `_rodar` do corretor. `escala/services/propositor.py:766-770` |
| Plano de Folgas | Regeneração e edição. `escala/folgas.py:395-415` |
| Cadastro futuro | Repasse de `**opcoes`. `ponto/services/cadastro_futuro.py:65-66` |
| Aplicar COL900 | Motivo do ato na ida e motivo específico de abertura na volta. `aplicar_col900.py:190,242` |
| Diff COL900 | Motivo declarado ou `'ensaio'`, em transação desfeita. `diff_col900.py:76-79`, `ponto/services/diff_frota.py:92-99` |
| REGEN exportada | Motivo validado, com mínimo próprio de dez caracteres. `regen_exportada.py:93-105,215,281` |

A regeneração, edição, reversão e troca registram o texto normalizado em `valor_depois['apesar_da_lavra']`. `app/ponto/portas/celula.py:463,775,933,1396`.

**FILA 2 — trilha do rejulgamento isolado.** Contraexemplo pela assinatura pública da regeneração: intervalo invertido, `estender_horizonte=False`, `rejulgar=(dia_lavrado,)`, `motivo='corrigir cadastro'` e `apesar_da_lavra='  Ato  '`. O rejulgamento passa pela guarda aberta, mas sua trilha registra somente o motivo geral. Com `n=0`, a trilha que contém `apesar_da_lavra` não nasce. `app/ponto/portas/celula.py:254-255,398-411,447-463`.

O produtor localizado passa o mesmo texto nos dois argumentos. Produtor em produção com motivos distintos nesse ramo [nao verificado]. `app/escala/folgas.py:394-415`.

## 3. Chamadores legítimos

Nenhuma regressão identificada para motivos escritos. O normalizador preserva inclusive motivos curtos como `'  Ato  '`, enquanto a REGEN exportada conserva seu mínimo de dez caracteres. `app/ponto/portas/celula.py:140-142`, `app/ponto/portas/regen_exportada.py:102-105`.

Na troca de plantão, ambos os lados recebem o motivo normalizado e a recusa de qualquer lado interrompe a operação composta. `app/ponto/portas/celula.py:907-917,941-946`.

**FILA 3 — selo ausente para a trilha composta da troca.** Retirar somente a normalização de `celula.py:907` deixaria as duas edições corretamente protegidas, mas permitiria gravar `'  Ato  '` na trilha composta, enquanto as trilhas individuais gravariam `'Ato'`. Nenhum dos sete mutantes fornecidos exercita esse contracaso. `app/ponto/portas/celula.py:707,775,907-933`, `x_4_placar.txt:3-9`. Sobrevivência efetiva desse mutante [nao verificado].

## 4. Leitores da trilha da reversão

O leitor funcional localizado, `janelas_de_regeneracao`, exige `desde` e `ate`. A reversão continua sem essas chaves e continua sendo descartada por esse leitor. A cobrança órfã utiliza o carimbo `regenerada_em` atualizado pela reversão. `app/escala/services/regeneracao.py:58-67,116-125`, `app/ponto/portas/celula.py:1374-1379,1395-1396`.

A tela de auditoria exibe e pesquisa a descrição, que foi preservada. `app/core/views.py:709-710`, `app/templates/core/log_auditoria.html:73`.

Nenhuma mudança funcional identificada nesses leitores. Consumidores externos [nao verificado].

## 5. Testes ajustados [nao verificado]

O teste sem banco compila as funções extraídas por AST do arquivo de produção. O normalizador e a reversão executados têm o corpo real da porta, com persistência, eventos e recálculo substituídos. `app/ponto/tests/test_reverter_exportada_sem_banco.py:26-39,511-540`.

As asserções de recusa, reposição do DNA, chamada ao rabo, evento e UPDATE condicional continuam presentes. `app/ponto/tests/test_reverter_exportada_sem_banco.py:542-570`. Pelo diff fornecido, nenhuma asserção anterior foi retirada. `x_1_diff.patch`, hunk correspondente a `test_reverter_exportada_sem_banco.py:508-537`.

Os três selos novos de recusa comparam célula, eventos e trilha. O selo do corretor compara cinco campos da célula. Ele não demonstra igualdade integral do estado financeiro ou dos demais efeitos do pós-vínculo. `app/ponto/tests/test_contract_competencia_lavrada.py:145-225,236-261`, `app/colaboradores/services/pos_vinculo.py:56-91`.

## 6. RED e mutantes

O controle registrado passou 134 testes. Os sete mutantes registraram falhas nos testes pertinentes. `x_4_placar.txt:1,3-9`. [nao verificado]

| Mutante | Falha esperada pelo código | Placar |
|---|---|---|
| M1 | Regeneração com espaços passa e motivo escrito conserva pontas. `test_contract_competencia_lavrada.py:179-190,350-362` | 4 falhas |
| M2 | Edição passa e trilha conserva pontas. `test_contract_competencia_lavrada.py:208-214,293-294` | 2 falhas |
| M3 | Reversão passa e trilha conserva pontas. `test_contract_competencia_lavrada.py:223-225,311` | 2 falhas |
| M4 | Corretor anuncia abertura. `test_contract_competencia_lavrada.py:246` | 1 falha |
| M5 | Preparação indevida da reversão. `test_contract_competencia_lavrada.py:276` | 1 falha |
| M6 | Primeiro e último dias passam. `test_contract_competencia_lavrada.py:195-199` | 6 falhas |
| M7 | Consulta pelo colaborador sem holerite. `test_contract_competencia_lavrada.py:38-43,174-176,331` | 11 falhas |

Fonte dos totais: `x_4_placar.txt:3-9`. As asserções são coerentes com as mortes esperadas. A asserção exata que falhou em cada execução, sem traceback, fica [nao verificado].

**Bordas e colaborador errado estão mordidos.** A fixture cria primeiro o colaborador sem holerite e comprova sua precedência por nome e PK. Os dias 21/07 e 20/08 são exercitados com as três representações do motivo ausente. `app/ponto/tests/test_contract_competencia_lavrada.py:38-43,174-199`.

**FILA 4 — RED contaminado por erros do aparato de teste.** O RED apresenta 20 erros e 25 falhas, incluindo 16 falhas do teste de mutantes do protocolo. Contraexemplo concreto: o novo `_normalizador_real()` exige uma definição ausente na base anterior à obra e pode produzir `KeyError` durante a montagem do teste. `app/ponto/tests/test_reverter_exportada_sem_banco.py:36-40,167,500-505`, `x_1_diff.patch`, `x_4_placar.txt:2`. A causa efetiva dos erros individuais [nao verificado].

## 7. Classes de reprovação

- **Segundo juiz:** K6 continua em `competencia_entregue` e K9 em `competencia_fechada_para_celula`. A enumeração consulta K9. `app/core/juizes.py:352-363`, `app/ponto/management/commands/gerar_celulas.py:164-188`.
- **Segundo escritor:** ausente na alteração examinada. A trilha converge em `evento_kw` e `evento`. `app/core/observ.py:94-152,156-162`.
- **Derivação paralela:** os leitores do argumento de abertura utilizam o normalizador comum antes de decidir. `app/ponto/portas/celula.py:140,175,707,907,1346`.
- **Selo sem mordida:** ressalvas FILA 3 e FILA 4.
- **Órfão:** nenhuma ruptura identificada no leitor da cobrança órfã. `app/escala/services/regeneracao.py:58-67,116-125`.

**Volta:** o dado fornecido registra `rc=0`, 20.966 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

O anexo denominado `x_7` não foi fornecido. Examinei o `x_1_diff.patch` e a cópia disponível. Identidade da cópia com o commit certificado e efeitos em dinheiro de produção [nao verificado]. [nao verificado]

## 20/12 02:57 · sessao c7293d6dde7a · RAIZ-DA-DISPUTA-REAGE-A-REGEN · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda na sombra | onde: app/chamados/juizes.py:1403

O C6 possui um caminho indireto para `get_user_sistema`, que executa `get_or_create`. A sonda evita esse caminho fornecendo o ID previamente consultado ao contexto de leitura `tranca_em_lote`. O juiz permanece o original. (`app/core/utils.py:17`, `app/chamados/juizes.py:1336`, `:1403`)

## Sonda

```python
import logging
from collections import Counter, defaultdict

from django.contrib.auth.models import User
from django.db import connection, transaction
from django.utils import timezone

from chamados.models import PerguntaDisputa
from chamados.juizes import (
    MARCO_DA_PERGUNTA,
    pergunta_viva,
    fato_do_marco_no_espelho,
    tranca_em_lote,
    tranca_da_consulta,
)
from chamados.services.fabrica_da_celula import (
    motivos_pela_ata,
    vencidos_no_instante,
)
from chamados.services.declaracao_texto import (
    ESTADO_LIDO,
    _marcos_faltantes,
)
from chamados.services.vigia_fio import competencia_do_dia_entregue
from core.models import LogAuditoria
from core.observ import engolidos
from escala.models import CelulaDia
from ponto.juiz_batida import periodos_do_dia


GRUPOS = (
    'nao_viva',
    'viva_fora_do_recorte',
    'viva_indevida',
    'viva_indeterminada',
    'indeterminado_juiz',
)
FORA = 'viva_fora_do_recorte'
INCERTO = 'viva_indeterminada'
INDEVIDA = 'viva_indevida'


def marcos(dna):
    # Contrato do DNA: gerar_celulas.py:73 e escala/models.py:1830.
    if not isinstance(dna, dict) or 'marcos' not in dna:
        return None
    if dna['marcos'] is not None and not isinstance(dna['marcos'], dict):
        return None
    return CelulaDia.marcos_presentes(dna['marcos'])


def classificar_viva(p, nascimentos, hoje, agora):
    colab = p.disputa.colaborador
    cel = p.celula

    # A pergunta sem par possui testemunha própria.
    # chamados/juizes.py:1027.
    if p.origem_marco == 'batida_sem_par':
        return FORA

    # Conferência da célula efetivamente usada pelo C6.
    # chamados/models.py:3010, escala/models.py:1994.
    if (
        cel is None
        or cel.colaborador_id != colab.pk
        or p.colaborador_id != colab.pk
        or cel.data != p.data_evento
    ):
        return INCERTO

    regen = cel.regenerada_em
    if regen is None:
        return INCERTO if cel.regeneracoes else FORA

    # Nascimento real pela trilha. chamados/models.py:3693.
    if len(nascimentos) != 1:
        return INCERTO

    nasceu = nascimentos[0]
    if nasceu > regen:
        return FORA
    if nasceu == regen or nasceu < cel.gerada_em:
        return INCERTO

    if regen > agora or cel.origem != 'gerada':
        return INCERTO
    if cel.editada_em and cel.editada_em >= regen:
        return INCERTO

    antes = marcos(cel.dna_anterior)
    atual = marcos(cel.dna)
    if antes is None or atual is None:
        return INCERTO

    # O motivo cobre a mesma ponta de todas as pausas.
    # chamados/juizes.py:996,1043; escala/models.py:1810.
    tipo, _ = MARCO_DA_PERGUNTA[p.motivo]
    chaves = {
        k
        for par in CelulaDia.PARES_PAUSA_DNA
        for k in par
        if CelulaDia.TIPO_DO_MARCO[k] == tipo
    }
    anteriores = {k for _, k, _ in antes if k in chaves}
    atuais = {k for _, k, _ in atual if k in chaves}

    if atuais:
        return INCERTO if anteriores - atuais else FORA
    if not anteriores:
        return INCERTO

    # Testemunha da nova lavra.
    # escala/models.py:1903,1932,1938.
    if (
        not isinstance(cel.ata, dict)
        or not cel.ata.get('lampadas')
        or cel.veredito_via != 'cartorio'
        or not cel.veredito
        or not cel.julgada_em
        or not cel.veredito_em
        or cel.julgada_em < regen
        or cel.veredito_em < regen
    ):
        return INCERTO

    # Leitor real de alinhamento DNA/ata, sem cálculo de intervalo.
    # ponto/juiz_batida.py:225.
    leitura = periodos_do_dia(
        cel, None,
        com_intervalo=False,
        conferir_tipo_nominal=True,
    )
    if (
        leitura['desalinhado']
        or leitura['nao_sei']
        or not leitura['papeis']
        or {x['chave'] for x in leitura['papeis']}
           != {k for _, k, _ in atual}
    ):
        return INCERTO

    if fato_do_marco_no_espelho(p) is not None:
        return INCERTO

    # Confirma que a ata é legível e que o motivo desapareceu.
    # chamados/services/declaracao_texto.py:87.
    estado, _ = _marcos_faltantes(colab, cel.data.isoformat())
    if estado != ESTADO_LIDO:
        return INCERTO

    vencidos = vencidos_no_instante(colab, cel, hoje, agora)
    if not vencidos:
        return INCERTO

    motivos = motivos_pela_ata(colab, cel.data, vencidos=vencidos)
    if p.motivo in motivos:
        return INCERTO

    return INDEVIDA


def sonda():
    numeros = Counter()
    colabs = defaultdict(set)
    dias = defaultdict(set)
    memo_competencia = {}

    if connection.in_atomic_block or not connection.get_autocommit():
        print('sonda_completa', 0)
        return

    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '20s'")

        sistema_pk = (
            User.objects.filter(username='sistema')
            .values_list('pk', flat=True).first()
        )
        if sistema_pk is None:
            print('usuario_sistema_ausente', 1)
            print('sonda_completa', 0)
            return

        agora = timezone.now()
        hoje = timezone.localdate(agora)

        base = (
            PerguntaDisputa.objects.filter(
                motivo__in=('intervalo_saida', 'intervalo_volta'),
                conversa=False,
                data_evento__isnull=False,
                data_evento__lte=hoje,
            )
            .select_related(
                'disputa__colaborador__empresa',
                'celula__escala_geradora',
                'chamado_destino',
            )
            .prefetch_related('decisoes')
            .order_by('pk')
        )

        ultimo = 0
        with tranca_em_lote(sistema_pk=sistema_pk):
            while True:
                lote = list(base.filter(pk__gt=ultimo)[:500])
                if not lote:
                    break
                ultimo = lote[-1].pk

                nascimentos = defaultdict(list)
                trilha = (
                    LogAuditoria.objects.filter(
                        modelo='PerguntaDisputa',
                        acao='pergunta_emitida',
                        objeto_id__in=[p.pk for p in lote],
                    )
                    .order_by()
                    .values_list('objeto_id', 'criado_em')
                )
                for pk, instante in trilha:
                    nascimentos[pk].append(instante)

                antes_tranca = engolidos()['total']
                with tranca_da_consulta(lote):
                    if engolidos()['total'] != antes_tranca:
                        raise RuntimeError()

                    for p in lote:
                        c = p.disputa.colaborador
                        entregue = competencia_do_dia_entregue(
                            p.data_evento, c.empresa,
                            memo=memo_competencia,
                        )
                        competencia = (
                            'exportada' if entregue else 'aberta'
                        )

                        antes = engolidos()['total']
                        viva = pergunta_viva(p, hoje=hoje, agora=agora)

                        if engolidos()['total'] != antes:
                            grupo = 'indeterminado_juiz'
                        elif not viva:
                            grupo = 'nao_viva'
                        else:
                            grupo = classificar_viva(
                                p, nascimentos[p.pk], hoje, agora,
                            )
                            if engolidos()['total'] != antes:
                                grupo = INCERTO

                        for escopo in (competencia, 'total'):
                            for classe in ('universo', grupo):
                                chave = (escopo, classe)
                                numeros[chave] += 1
                                colabs[chave].add(c.pk)
                                dias[chave].add((c.pk, p.data_evento))

        # Detecta inclusive transação invalidada por erro
        # eventualmente absorvido por um leitor.
        with connection.cursor() as cur:
            cur.execute('SELECT 1')

        for escopo in ('aberta', 'exportada', 'total'):
            if sum(numeros[escopo, g] for g in GRUPOS) != (
                numeros[escopo, 'universo']
            ):
                raise RuntimeError()

    print('competencia grupo perguntas colabs pares_colab_dia')
    for escopo in ('aberta', 'exportada', 'total'):
        for grupo in ('universo',) + GRUPOS:
            chave = (escopo, grupo)
            print(
                escopo, grupo, numeros[chave],
                len(colabs[chave]), len(dias[chave]),
            )
    print('sonda_completa', 1)


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)
try:
    sonda()
except Exception:
    print('sonda_completa', 0)
finally:
    logging.disable(nivel_anterior)
```

## Conferência na cópia

| Elemento | Autoridade conferida |
|---|---|
| Modelo, motivo, conversa, data, colaborador e FK da célula | `app/chamados/models.py:3005` |
| Juiz real e assinatura com `hoje` e `agora` | `app/chamados/juizes.py:936` |
| Carregamento antecipado de `decisoes` | `app/chamados/models.py:4852`, `:5038` |
| Trilha de nascimento e seus campos | `app/chamados/models.py:3693`, `app/core/models.py:285` |
| DNA anterior, regeneração e marcos | `app/escala/models.py:1830`, `:1876`, `:1884` |
| Leitor de alinhamento da ata | `app/ponto/juiz_batida.py:225` |
| Teto e motivos pela ata | `app/chamados/services/fabrica_da_celula.py:38`, `:52` |
| Exportação vigente por empresa e competência | `app/chamados/services/vigia_fio.py:839`, `app/folha/export.py:668` |
| Contador de falhas absorvidas | `app/core/observ.py:60` |

A supressão temporária de logging protege a saída, pois o caminho do juiz pode registrar o texto de uma resposta pessoal. (`app/chamados/services/materializacao.py:583`)

## Interpretação

`viva_indevida` exige nascimento anterior à última regeneração, desaparecimento comprovado do marco nominal e testemunha suficiente da nova ata. Adotei uma medida conservadora, encaminhando perdas ambíguas de uma entre duas pausas e histórias sem DNA anterior suficiente para `viva_indeterminada`. (`app/chamados/juizes.py:1043`, `app/escala/models.py:1872`)

As cinco partes são disjuntas por pergunta. A soma das perguntas corresponde ao universo. Os colaboradores e pares distintos são apurados por conjuntos em cada total, pois podem aparecer em várias partes. [nao verificado] quanto aos valores em produção.

## Custo esperado

- Três consultas básicas por lote de 500 perguntas, incluindo decisões e trilha de nascimento. (`app/chamados/models.py:5038`, `app/core/models.py:310`)
- Uma consulta de tranca por empresa e competência presente no lote, mais até cinco consultas de toque humano. (`app/chamados/juizes.py:1133`, `:1448`)
- Uma a duas consultas de exportação por empresa e competência distinta durante toda a sonda. (`app/folha/export.py:697`)
- Consultas adicionais nos caminhos de testemunha e fallback do C6, que podem carregar o histórico de batidas do colaborador. (`app/chamados/juizes.py:1668`, `app/ponto/turnos.py:3140`)

**Rodar na sombra primeiro.** O timeout limita cada consulta individualmente. A duração total, os volumes atuais e a execução efetiva da sonda permanecem [nao verificado].

## 20/12 02:55 · sessao 83606a4a3de4 · SOBRAS-O169-E4C-F5 · leitura · origem=Code

RESUMO: achado | proximo: executar as tres sondas na sombra | onde: CLAUDE.md:233-238

As três sondas são independentes, destinadas ao `exec` no `manage.py shell` do tenant, com recorte de 30 datas locais incluindo hoje. Os resultados de produção permanecem [nao verificado].

A separação por competência exportada usa `janela_atual` e `competencia_entregue`, considerando a empresa atualmente cadastrada. O juiz considera o TXT vigente e sua eventual invalidação. Impacto financeiro efetivamente errado e empresa histórica do fato permanecem [nao verificado]. `app/ponto/janelas.py:48-75`, `app/folha/export.py:668-709`, `app/colaboradores/models.py:321`.

## 1. O169-LIMIAR-15-DUPLO

A ata conserva a classificação produzida por `razao_da_sobra`. A sonda consulta essa classificação e executa também um experimento controlado com os mesmos instantes, comparando a precisão integral com HH:MM pelo próprio juiz. Os demais insumos são neutralizados nesse experimento. `app/escala/utils.py:1028-1059`, `app/ponto/services/cartorio.py:808-810`, `app/escala/orfa_classe.py:78-120`.

```python
import datetime as dt
from collections import defaultdict
from functools import cache
from types import SimpleNamespace
from django.db import connection, transaction
from django.utils import timezone
from escala.models import CelulaDia
from escala.orfa_classe import JANELA_CLUSTER_MIN, razao_da_sobra
from escala.services.leitor_celula import sobras_da_ata
from chamados.juizes import dia_do_fato, dia_sem_trabalho
from ponto.services.cluster_espurio import _leitura_da_celula, pendencias
from ponto.janelas import janela_atual
from folha.export import competencia_entregue


def sonda():
    hoje = timezone.localdate()
    ini = hoje - dt.timedelta(days=29)
    baldes = defaultdict(set)
    colabs = {}
    alvos = defaultdict(set)

    @cache
    def entregue(emp, mes, ano):
        return competencia_entregue(emp, mes, ano)

    def exportada(c, d):
        e = colabs[c].empresa
        _, fim = janela_atual(d, e)
        return entregue(e.pk, fim.month, fim.year)

    def controle(data, locs):
        return {
            o['batida_id']
            for o in razao_da_sobra(
                locs, data=data, sem_trabalho=False,
                papeis={}, saidas_da_parcial=set(),
                esta_no_cxr=lambda _: None
            )
            if o['razao'] == 'BATIDA_REPETIDA'
        }

    cels = CelulaDia.objects.filter(
        data__range=(ini, hoje)
    ).select_related('colaborador__empresa').order_by()

    for cel in cels.iterator(chunk_size=1000):
        c, d = cel.colaborador, cel.data
        par = (c.pk, d)
        colabs[c.pk] = c
        baldes['universo'].add(par)
        ata = cel.ata or {}

        try:
            leitura = _leitura_da_celula(cel)
        except (ValueError, TypeError, AttributeError):
            baldes['ata_invalida'].add(par)
            continue

        if leitura is None:
            baldes['ata_nao_medida'].add(par)
            continue
        if dia_sem_trabalho(cel) or ata.get('cobertura_parcial'):
            baldes['sem_trabalho_ou_parcial'].add(par)
            continue

        try:
            fotos = sobras_da_ata(ata)
            if len(fotos) < 2:
                continue
            if any(
                not o.get('batida_id')
                or not o.get('instante')
                or not o.get('razao')
                or o['tipo'] not in ('E', 'S')
                or len(o['hora']) != 5
                for o in fotos
            ):
                raise ValueError()
            if len({o['batida_id'] for o in fotos}) != len(fotos):
                raise ValueError()
            if any(o['razao'] in (
                'SAIDA_QUE_ABRE_AUSENCIA_PARCIAL',
                'TRABALHO_EM_DIA_SEM_TRABALHO'
            ) for o in fotos):
                raise ValueError()

            reais, minutos = [], []
            for o in fotos:
                if o['razao'] == 'INTERVALO_FORA_DA_ESCALA':
                    continue
                t = dt.datetime.fromisoformat(o['instante'])
                h = dt.time.fromisoformat(o['hora'])
                if not timezone.is_aware(t):
                    raise ValueError()
                if t.strftime('%H:%M') != o['hora']:
                    raise ValueError()

                b = SimpleNamespace(pk=o['batida_id'])
                reais.append((t, o['tipo'], False, b))
                minutos.append((
                    dt.datetime.combine(d, h, tzinfo=dt.timezone.utc),
                    o['tipo'], False, b
                ))
        except (ValueError, TypeError, KeyError, AttributeError):
            baldes['foto_insuficiente'].add(par)
            continue

        if len(reais) < 2:
            continue
        if len({(x[0].date(), x[0].utcoffset()) for x in reais}) != 1:
            baldes['virada_ou_offset'].add(par)
            continue

        baldes['comparavel'].add(par)
        horas = sorted(x[0] for x in minutos)

        if not any(
            b - a == dt.timedelta(minutes=JANELA_CLUSTER_MIN)
            for a, b in zip(horas, horas[1:])
        ):
            continue

        baldes['fronteira'].add(par)
        alvos[c.pk].add(d)

        exato = controle(d, reais)
        hhmm = controle(d, minutos)

        if exato != hhmm:
            baldes['limiar_ids_divergentes'].add(par)
        if bool(exato) != bool(hhmm):
            baldes['limiar_dia_divergente'].add(par)

        repetida = any(
            o['razao'] == 'BATIDA_REPETIDA' for o in fotos
        )
        if repetida != bool(leitura):
            baldes['grade_lavrada_x_assinatura'].add(par)
            if exato != hhmm:
                baldes['grade_x_assinatura_e_limiar'].add(par)

        if leitura:
            baldes['assinatura_cluster'].add(par)

    for cid, datas in alvos.items():
        p = pendencias(colabs[cid], hoje, dias=30)
        for chave in ('achados', 'a_abrir'):
            baldes[chave].update(
                (cid, a[0]) for a in p[chave] if a[0] in datas
            )
        baldes['na_lista'].update(
            (cid, d) for d in p['na_lista'] if d in datas
        )
        for ch in p['a_fechar']:
            d = dia_do_fato(ch, fortes=True)
            if d in datas:
                baldes['a_fechar'].add((cid, d))

    saida = []
    for chave in (
        'universo', 'ata_invalida', 'ata_nao_medida',
        'sem_trabalho_ou_parcial', 'foto_insuficiente',
        'virada_ou_offset', 'comparavel', 'fronteira',
        'limiar_ids_divergentes', 'limiar_dia_divergente',
        'grade_lavrada_x_assinatura',
        'grade_x_assinatura_e_limiar',
        'assinatura_cluster', 'achados', 'a_abrir',
        'na_lista', 'a_fechar'
    ):
        pares = baldes[chave]
        exp = {(c, d) for c, d in pares if exportada(c, d)}
        for rotulo, s in (('total', pares), ('exportada', exp)):
            saida.append((
                chave, rotulo, 'pares', len(s),
                'colabs', len({c for c, d in s}),
                'dias', len({d for c, d in s})
            ))
    return saida


try:
    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '20s'")
        resultado = sonda()
    print('dias_janela', 30)
    for linha in resultado:
        print(*linha)
except Exception:
    print('sonda_incompleta', 1)
```

**Conferência do código**

- Campos `CelulaDia.colaborador`, `data`, `trabalha` e `ata`. `app/escala/models.py:1839-1846,1938`.
- Assinatura do juiz, constante e exclusão de miolos. `app/escala/orfa_classe.py:16-24,78-120`.
- Leitor da fotografia persistida, inclusive representação legada. `app/escala/services/leitor_celula.py:236-267`.
- Assinatura do cluster, pendências e juiz do dia do fato. `app/ponto/services/cluster_espurio.py:15-86,155-175`, `app/chamados/juizes.py:90-134,502-517`.

**Interpretação.** O balde `limiar_dia_divergente` mede o efeito isolado da precisão temporal. `grade_lavrada_x_assinatura` mede a divergência observada entre as duas respostas. A grade também classifica pares degenerados como `BATIDA_REPETIDA`, enquanto o cluster exige lâmpada apagada. `app/escala/orfa_classe.py:97-104`, `app/ponto/services/cluster_espurio.py:33-38`.

**Limite de leitura.** `pendencias(..., dias=30)` delimita os achados, mas consulta chamados vivos de qualquer idade para decidir `a_fechar`. A sonda contabiliza exclusivamente fatos do recorte. Caso a restrição alcance também toda leitura auxiliar, a alternativa é executar somente `dias_com_cluster(colab, None, hoje, 30)` e deixar `a_fechar` [nao verificado]. `app/ponto/services/cluster_espurio.py:42-80,155-175`.

**Custo esperado.** Uma consulta das células, aproximadamente quatro por colaborador investigado em `pendencias`, consultas adicionais de deduplicação, dia do fato e parcial, mais uma ou duas por tripla de competência. **Rodar na sombra.** `app/ponto/services/cluster_espurio.py:42-86,155-175`, `app/ponto/services/cartorio.py:383-450`, `app/folha/models.py:192-230`. Duração efetiva [nao verificado].

## 2. DST-ESCRITOR-FORA-DA-PORTA

A comparação será prospectiva, sobre as justificativas atualmente pendentes que os dois escritores poderão alcançar caso o fechamento seja bem-sucedido. A porta real de seleção admite `travar=False`, e a retenção possui leitor próprio. `app/ponto/services/justificativa.py:453-484,572-589`, `app/chamados/reconciliador.py:442-468`.

Incluo uma contagem histórica auxiliar pela assinatura textual que ambos os escritores gravam na justificativa. A data e o estado imediatamente anteriores à rejeição permanecem [nao verificado]. `app/ponto/services/entrada_sincronizada.py:38-47`, `app/ponto/services/triagem_batida.py:615-626`.

```python
import datetime as dt
from functools import cache
from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from chamados.models import ChamadoColaborador
from chamados.catalogo.motor import VIVOS
from chamados.reconciliador import retencao_da_retratacao
from colaboradores.models import Colaborador
from ponto.models import Justificativa
from ponto.services.justificativa import pendentes_do_vinculo
from ponto.janelas import janela_atual
from folha.export import competencia_entregue


def sonda():
    hoje = timezone.localdate()
    ini = hoje - dt.timedelta(days=29)

    base = Justificativa.objects.filter(
        data_turno__range=(ini, hoje)
    ).order_by()

    chs = list(ChamadoColaborador.objects.filter(
        status_local__in=VIVOS,
        modulo_origem__in=('batida_ausente', 'turno_aberto')
    ).filter(
        Q(pk__in=base.values('chamado_origem_id'))
        | Q(justificativa_relacionada_id__in=base.values('pk'))
    ).order_by())

    vinculos = pendentes_do_vinculo(chs, travar=False)

    js = {
        j.pk: j for j in vinculos
        if ini <= j.data_turno <= hoje
    }
    com = {
        c.pk: c for j, cs in vinculos.items()
        if j.pk in js for c in cs
    }
    pares = {
        (c.pk, j.pk) for j, cs in vinculos.items()
        if j.pk in js for c in cs
    }

    retidos = {
        pk for pk, c in com.items()
        if retencao_da_retratacao(c) is not None
    }

    direto = {
        (c, j) for c, j in pares
        if com[c].justificativa_relacionada_id == j
    }
    porta = {(c, j) for c, j in pares if c not in retidos}

    historico = {
        j.pk: j for j in base.filter(
            status='rejeitada',
            descricao__contains=(
                ' [Auto-rejeitada: batida real registrada em '
            )
        )
    }
    registros = {**js, **historico}

    colabs = Colaborador.objects.filter(
        pk__in={j.colaborador_id for j in registros.values()}
    ).select_related('empresa').in_bulk()

    @cache
    def entregue(emp, mes, ano):
        return competencia_entregue(emp, mes, ano)

    exportados = set()
    for pk, j in registros.items():
        emp = colabs[j.colaborador_id].empresa
        _, fim = janela_atual(j.data_turno, emp)
        if entregue(emp.pk, fim.month, fim.year):
            exportados.add(pk)

    saida = [
        ('chamados_pre_selecao', len(chs)),
        ('chamados_com_pendente_no_recorte', len(com)),
        ('chamados_retidos', len(retidos))
    ]

    def medir(rotulo, ps):
        for faixa, p in (
            ('total', ps),
            ('exportada', {(c, j) for c, j in ps if j in exportados})
        ):
            ids = {j for c, j in p}
            cd = {
                (registros[j].colaborador_id, registros[j].data_turno)
                for j in ids
            }
            saida.append((
                rotulo, faixa, 'pares_chamado_J', len(p),
                'PKs_J', len(ids),
                'colabs', len({c for c, d in cd}),
                'dias', len({d for c, d in cd}),
                'pares_colab_dia', len(cd)
            ))

    for rotulo, ps in (
        ('universo', pares),
        ('direto', direto),
        ('porta', porta),
        ('so_direto', direto - porta),
        ('so_porta', porta - direto),
        ('divergentes', direto ^ porta)
    ):
        medir(rotulo, ps)

    for faixa, ids in (
        ('total', set(historico)),
        ('exportada', set(historico) & exportados)
    ):
        cd = {
            (historico[j].colaborador_id, historico[j].data_turno)
            for j in ids
        }
        saida.append((
            'indicio_rejeicao_historica', faixa,
            'PKs_J', len(ids),
            'colabs', len({c for c, d in cd}),
            'dias', len({d for c, d in cd}),
            'pares_colab_dia', len(cd)
        ))

    return saida


try:
    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '20s'")
        resultado = sonda()
    print('dias_janela', 30)
    for linha in resultado:
        print(*linha)
except Exception:
    print('sonda_incompleta', 1)
```

**Conferência do código**

- Campos `Justificativa.data_turno`, `status`, `descricao`, `chamado_origem` e `colaborador`. `app/ponto/models.py:140-180`.
- Campos `ChamadoColaborador.modulo_origem`, `status_local`, `justificativa_relacionada`. `app/chamados/models.py:51-88`.
- Constante `VIVOS`. `app/chamados/catalogo/motor.py:24`.
- Seleção por origem e ponteiro e opção sem trava. `app/ponto/services/justificativa.py:453-484`.
- Retenção e critério do veredito. `app/chamados/reconciliador.py:442-468`, `app/chamados/juizes.py:2288-2333`, `app/chamados/models.py:2102-2137`.

**Interpretação.** `so_direto` conta rejeições que a retenção impediria. `so_porta` conta justificativas adicionais alcançadas pelo vínculo real. A comparação é por chamado individual, como nos dois escritores. A sonda considera o contexto exterior a um ato de aprovação e um superconjunto das cobranças que poderiam fechar. `app/ponto/services/entrada_sincronizada.py:19-47`, `app/ponto/services/triagem_batida.py:526-626`, `app/chamados/reconciliador.py:429-468`.

A sonda evita `rejeitar_justificativas_dos_chamados`, que trava e grava. A leitura do vínculo pode alcançar outras pendências dos mesmos chamados como contexto auxiliar, pois sua assinatura carece de filtro temporal. O censo é delimitado por `Justificativa.data_turno`. `app/ponto/services/justificativa.py:453-484,527-589`.

**Custo esperado.** Duas consultas iniciais incluindo a seleção de vínculos, uma de indícios históricos, uma de colaboradores, até duas por chamado com candidata e uma ou duas por tripla de competência. **Rodar na sombra.** `app/ponto/services/justificativa.py:453-484`, `app/chamados/models.py:2102-2137`, `app/folha/models.py:192-230`. Duração efetiva [nao verificado].

## 3. ENTRADA-DEPOIS-DA-EXPIRACAO

**Achado de implementação:** `turnos_do_colab` carrega o histórico apurável completo do colaborador antes de recortar os turnos apresentados. Para respeitar os 30 dias, a sonda usa `_turnos_do_colab_puro`, que é o corpo real daquela função, alimentado com batidas, células, vínculos e DNA do recorte. O pareamento é geométrico e só opera nas instâncias em memória. `app/ponto/turnos.py:1864-1964,3140-3233,1177-1200`.

A reconstrução repete o pareamento até o instante efetivo de cada E, consulta `expiracao_da_aberta` e registra a resposta da ata atual. O estado da ata quando a batida nasceu permanece [nao verificado].

```python
import datetime as dt
from collections import defaultdict
from functools import cache
from types import SimpleNamespace
from django.db import connection, transaction
from django.utils import timezone
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from escala.utils import marcos_dna_periodo
from folha.export import competencia_entregue
from ponto.janelas import janela_atual
from ponto.turnos import (
    batidas_apuraveis,
    _turnos_do_colab_puro,
    _dia_das_batidas_puro,
    expiracao_da_aberta,
    papel_por_minuto_da_ata,
    _papel_da_ata,
    data_local,
)


def sonda():
    agora = timezone.now()
    fim = data_local(agora)
    ini = fim - dt.timedelta(days=29)
    desde = timezone.make_aware(
        dt.datetime.combine(ini, dt.time.min)
    )
    grupos = defaultdict(set)

    @cache
    def entregue(emp, mes, ano):
        return competencia_entregue(emp, mes, ano)

    def anota(chave, b, dia):
        emp = b.colaborador.empresa
        _, final = janela_atual(dia, emp)
        grupos[chave].add((
            b.pk, b.colaborador_id, dia,
            entregue(emp.pk, final.month, final.year)
        ))

    lote = defaultdict(list)
    qs = batidas_apuraveis(None, desde, agora).select_related(
        'colaborador__empresa'
    ).order_by('colaborador_id', 'timestamp', 'pk')

    for b in qs:
        lote[b.colaborador_id].append(b)

    cels = celulas_do_periodo(list(lote), ini, fim)
    escalas = escalas_do_periodo_por_colab(
        list(lote), ini, fim,
        mais=[c.escala_geradora_id for c in cels.values()]
    )

    for cid, bs in lote.items():
        cels_c = {
            d: c for (i, d), c in cels.items() if i == cid
        }
        ecs = escalas.get(cid, ())
        dna = marcos_dna_periodo(cid, ini, fim, celulas=cels)

        def julga(marcas, ultimo_dia):
            cels_ate = {
                d: c for d, c in cels_c.items()
                if d <= ultimo_dia + dt.timedelta(days=1)
            }
            return _turnos_do_colab_puro(
                cid, ini, ultimo_dia, marcas, cels_ate,
                ecs, escalas, marcas[-1].timestamp,
                lambda: dna or None
            )

        dias = _dia_das_batidas_puro(
            julga(bs, fim),
            {b.pk: data_local(b.timestamp) for b in bs}
        )
        ata = papel_por_minuto_da_ata(
            cid, ini, fim, celulas=cels_c,
            batidas=bs, escalas=escalas
        )

        es = [b for b in bs if b.tipo == 'E']
        seguinte = {
            a.pk: z.timestamp for a, z in zip(es, es[1:])
        }

        for i, b in enumerate(bs):
            anota('batidas', b, dias[b.pk])
            if b.tipo != 'E':
                continue

            turnos = julga(bs[:i+1], data_local(b.timestamp))
            dia = _dia_das_batidas_puro(
                turnos, {b.pk: data_local(b.timestamp)}
            )[b.pk]

            anota('E_gravada', b, dia)
            if data_local(b.timestamp) < ini + dt.timedelta(days=2):
                anota('E_borda_esquerda', b, dia)

            ts = seguinte.get(b.pk)
            nova_E = (
                ts is not None
                and ts - b.timestamp <= dt.timedelta(hours=12)
            )
            if nova_E:
                anota('E_seguida_E_12h', b, dia)

    

[truncado em 20000 de 24595 caracteres]

## 20/12 02:55 · sessao 956a4948711c · BO-ROTULO-FILA-DO-VERIF-C6 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: conferir os quatro itens de fila | onde: app/chamados/views.py:1436

A volta informa 20.947 testes, zero vermelhos, zero fora da catraca e Ruff verde. (`x_5_volta.txt:1`) [nao verificado]

## 1. Porta de reabrir

| Usuário | Resultado do POST |
|---|---|
| Colaborador sem área | Recusado |
| Colaborador de área compatível ou incompatível, sem perfil gestor | Recusado |
| Gestor com `gerir_chamados` | Passa, independentemente da área |
| Gestor sem `gerir_chamados` | Passa se `pode_agir_chamado` autorizar |
| Superusuário com `is_staff=True` | Passa |
| Superusuário sem staff nem grupo gestor | Recusado |
| Anônimo | Redirecionado ao login |

Fontes: `app/chamados/views.py:27`, `:38`, `:1415`, `:1436`, `:1453`, `app/chamados/utils.py:52`, `app/colaboradores/mixins.py:322`.

Os gestores que possuem o botão Reabrir na tela continuam autorizados. Tanto o modal quanto o detalhe já exigiam a condição contextual e eram protegidos pelo perfil gestor. (`app/chamados/views.py:398`, `:907`, `app/templates/chamados/partials/modal_fio.html:125`, `:407`, `app/templates/chamados/detalhe_local.html:276`, `:321`)

**FILA 1 — Superusuário sem staff.** Um superusuário sem grupo gestor passava pelo antigo POST via `tem_acao`, mas agora recebe a recusa antecipada. A alteração de perfil também pode retirar `is_staff` sem alterar `is_superuser`. Esse cenário já era impedido de acessar o modal pela tela. Ocorrência em produção [nao verificado]. (`app/core/credenciais.py:139`, `app/colaboradores/mixins.py:328`, `app/chamados/views.py:38`, `:907`, `:1436`)

## 2. Dados entregues na recusa

- HX recebe 204, corpo vazio e `HX-Trigger` contendo somente a mensagem fixa de recusa. (`app/core/respostas.py:167`, `app/chamados/views.py:1437`, `:1455`)
- POST nativo recebe 302 para Meu Atendimento e mensagem fixa. O destino explícito prevalece sobre o `next_url` enviado. Meu Atendimento consulta o colaborador autenticado. (`app/core/respostas.py:79`, `:172`, `app/chamados/views.py:594`, `:1455`)
- A recusa antecede a montagem do fio, a reabertura e o push. (`app/chamados/views.py:1436`, `:1454`, `:1479`, `:1508`)
- Para o colaborador recusado, chamado existente e inexistente produzem a mesma resposta, pois a guarda precede a busca. (`app/chamados/views.py:1436`, `:1441`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:214`)

**FILA 2 — Igualdade parcial das recusas.** Um gestor financeiro sem `gerir_chamados` recebe 204/302 ao pedir um chamado existente da supervisão, mas 404 se o chamado inexiste. Há distinção de existência, embora esse gestor já tenha permissão de visualização. O teste de igualdade cobre somente o colaborador comum. (`app/chamados/views.py:1441`, `:1454`, `:907`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:214`)

## 3. Censo das demais rotas

| Rota | Guarda efetiva | Referência |
|---|---|---|
| `detalhe_local` | Gestor ou titular. Atos administrativos exigem gestor e área | `app/chamados/views.py:394`, `:455`, `:491` |
| `fio_colaborador` | Gestor; atos contextuais exigem área | `app/chamados/views.py:697`, `app/chamados/services/fio.py:826`, `:987` |
| `modal_fio` | Mesma guarda do fio | `app/chamados/views.py:907`, `:989` |
| `atribuir_chamado` | Gestor e área | `app/chamados/views.py:1048`, `:1053` |
| `cobrar_chamado`, `cobrar_massa`, `validar_inline` | Ação `gerir_chamados` e área | `app/chamados/views_cobrar.py:25`, `:31`, `:64`, `:92`, `:149`, `:157` |
| `arquivar_chamado`, `desarquivar_chamado`, `arquivar_lote` | Ação `gerir_chamados` e área | `app/chamados/views_arquivar.py:28`, `:34`, `:58`, `:64`, `:109`, `:149` |
| `validar_lote`, `proposta_lote`, `lote_contagem`, `lote_preview`, `validar_lote_tela` | Ação `gerir_chamados` e supervisão | `app/chamados/views_cobrar.py:267`, `:268`, `:300`, `:301`, `:356`, `:368`, `:378`, `:400` |
| `cobrar_dia` | Ação `regularizar_batida` e supervisão | `app/chamados/views_cobrar.py:334`, `:338` |
| Regularização externa administrativa, seis rotas | Gestor e supervisão | `app/chamados/views_regularizacao.py:22`, `:28`, `:44`, `:66`, `:80`, `:142`, `:160` |

A exceção de leitura é `detalhe_local`: o titular pode entrar e o contexto consulta `pode_agir_chamado`. A própria rota protege os verbos administrativos, inclusive a mudança de status. (`app/chamados/views.py:398`, `:455`, `app/chamados/services/acoes_chamado.py:318`, `:426`)

Nenhuma outra porta administrativa encontrada nesse censo concede o ato exclusivamente pelo juiz contextual.

## 4. Outras recusas que devolvem fio

Existem respostas de erro com fio completo para gestores que possuem autorização de leitura.

- Fio/modal, quando a área impede validação, correção ou reabertura administrativa. (`app/chamados/services/fio.py:754`, `:826`)
- Modal, quando uma ação de geofence ou resposta rápida é recusada. (`app/chamados/services/fio.py:801`, `:987`, `app/chamados/views.py:917`, `:989`)
- Encerramento administrativo de disputa, quando a porta retorna `RecusaDaPorta`. A autorização administrativa antecede a busca. (`app/chamados/views_disputa_admin.py:38`, `:64`, `:77`, `:108`)

O colaborador comum é barrado antes dessas renderizações. (`app/chamados/views.py:697`, `:907`, `app/chamados/views_disputa_admin.py:38`)

Outro vazamento de fio para usuário sem autorização de leitura [nao verificado].

## 5. Testes existentes alterados [nao verificado]

**Ambos preservam suas provas.**

- `test_f5_v5_guarda_sob_trava`: acrescentar `is_staff` permite alcançar a trava. Permanecem as asserções de que a trava foi executada, a resposta foi preservada, nenhuma reabertura foi gravada e o resultado recusou o ato. (`app/chamados/tests/test_f5_v5_guarda_sob_trava.py:49`, `:56`, `:69`)
- `test_saida_noturna_c45_sem_banco`: o stub de `_is_gestor` permite alcançar a porta examinada. Permanecem as verificações do terminal legado, da competência entregue e da reabertura somente da irmã corrigível. (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:335`, `:431`, `:447`, `:499`)

O diff fornecido em `x_7_delta.patch` altera somente a preparação desses dois testes. [nao verificado]

## 6. RED e mutantes

| Prova | Resultado informado | Motivo da morte |
|---|---|---|
| Controle | 242 passaram | `x_4_placar.txt:1` |
| RED | 10 falhas | Compatível com a porta anterior |
| M1 | 6 falhas | [nao verificado] |
| M2 | 2 falhas | [nao verificado] |
| M3 | 2 falhas | [nao verificado] |
| M4 | 1 falha HX | Compatível com a remoção de `pode_agir_map` |

Resultados em `x_4_placar.txt:2`, `:3`, `:4`, `:5`, `:6`.

O RED tem contraprova estática. Sem a nova guarda, um colaborador sem área passa pelo juiz contextual. O teste exige recusa e preservação integral do estado. (`app/chamados/utils.py:59`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:86`, `:112`)

M4 tem mordida identificável. Remover a condição de área desenha o bloco que o teste exige estar ausente para `gerir_c6`. (`app/templates/chamados/partials/modal_fio.html:125`, `:162`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:150`)

**FILA 3 — Prova incompleta dos mutantes.** O placar fornece nomes e contagens de falhas. Faltam os diffs de M1–M3 e as asserções efetivamente responsáveis por cada morte. Por exemplo, as duas falhas de M3 são compatíveis com uma diferença de status entre existente e inexistente, mas a linha da asserção que falhou [nao verificado]. (`x_4_placar.txt:5`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:214`)

Na alteração de produção examinada, permanecem os juízes existentes de permissão, reabertura e seleção da disputa. Nenhum novo escritor, derivação de domínio, leitura de relógio ou significado de campo foi introduzido. (`app/chamados/views.py:1433`, `:1453`, `:1459`, `:1473`)

## 7. Nota acrescentada na rc3

**FILA 4 — A fixture reproduz o caminho feliz da nota, mas o POST não garante sua presença.**

O POST real chama o escritor que registra a resposta e posteriormente tenta anexar o texto com pergunta e resposta ao chamado. (`app/chamados/views.py:1316`, `app/chamados/services/disputa_emissao.py:1773`)

A fixture usa a mesma porta de nota e reproduz o conteúdo de uma primeira resposta textual gravada com sucesso. O modal lê esse conteúdo mesmo sem o bloco administrativo. (`app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:39`, `app/templates/chamados/partials/modal_fio.html:503`, `:515`)

Há duas diferenças relevantes.

- O POST real fornece autor, referência e deduplicação, ausentes na fixture. (`app/chamados/services/disputa_emissao.py:1782`, `app/chamados/services/nota.py:94`)
- A nota real é best-effort. Se a gravação falhar, a exceção é registrada e o escritor retorna sucesso mesmo assim. A fixture insere a nota incondicionalmente, portanto seu assert de visibilidade passa nesse cenário preparado. (`app/chamados/services/disputa_emissao.py:1784`, `:1786`, `:1788`)

A fixture é adequada para testar a autorização sobre um fio que contém a nota. A presença universal dessa nota após respostas reais em produção [nao verificado].

**Limites da verificação:** hash da cópia via Git [nao verificado]. Algumas janelas de leitura excederam o limite solicitado, em `app/chamados/views.py:754` e `:1265`. Nenhum arquivo foi criado, editado ou apagado.

## 20/12 02:54 · sessao 8217a94d8f3f · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e conferir mutantes | onde: app/api/views.py:1121

## 1. Cura entregue

- `status_display` passa a consumir `rotulo_para_pessoa` com `aguarda_o_colaborador`, sobre as perguntas do cartão do fio, em todos os estados. `app/api/views.py:1094,1121`.
- Reutilização por PK das instâncias julgadas pela consulta do app, conservando a pergunta original quando ausente desse mapa. `app/api/views.py:1008-1011,1094`.
- A disponibilidade de correção aproveita essas mesmas instâncias. `app/api/views.py:1156`.
- O selo AST recebeu as novas dependências. O selo dos sete estados dispensou alterações. `app/folha/tests/test_os6_botao_do_dia_c6.py:301-326`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90`.

## 2. Consultas antes e depois

Contagem por leitura estática do caminho.

| Caminho | Antes | Depois |
|---|---:|---:|
| Rótulo sem perguntas | 0 | 0 |
| Rótulo com perguntas de memo válido | 0 | 0 |
| Correção de cartão datado, competência aberta, memo inicialmente frio | 2 | 0 |
| Pergunta de conversa morta por identidade | 0 adicionais | 0 adicionais |

A estimativa para a fixture datada de R10 é **14 → 12 consultas**, excluindo autenticação e middleware, nas condições de empresa inicialmente fria, competência aberta e um cartão. `app/chamados/services/pergunta_no_app.py:50-79`, `app/chamados/juizes.py:936-976,1146-1208`, `app/api/views.py:996-1020,1101-1156`.

**Limite do caminho frio:** perguntas ausentes da consulta continuam submetidas ao C6. Uma pergunta validada tem custo adicional zero. Uma pergunta datada pode exigir uma consulta de empresa e uma de tranca por competência ainda fria. Em competência trancada, a busca de toque pode exigir uma consulta de usuário de sistema por memo e de uma a cinco consultas por pergunta efetivamente julgada, conforme os vínculos e as etapas alcançadas. Os caminhos de classificação de falta e testemunha de materialização têm custo variável. `app/chamados/juizes.py:1146-1208,1378-1508,1595-1687`.

Contagem integral em execução [nao verificado].

## 3. REDs entregues

| Caso | Referência em `app/api/tests/test_rotulo_da_espera_no_app.py` |
|---|---|
| R1 — Aberto e em análise | 99 |
| R2 — Resolvido, fechado e demais estados | 107 |
| R3 — Instante e texto | 116 |
| R4 — Instante sem texto | 123 |
| R5 — Duas perguntas vivas | 131 |
| R6 — Morte pelo C6 e julgamento da pergunta ausente | 140 |
| R7 — Destino e fallback para container | 155 |
| R8 — Disputa fechada | 168 |
| R9 — Paridade pela pílula renderizada e eleição de disputa | 76, 84, 175 |
| R10 — Uma e cinco perguntas datadas, contagem de consultas e julgamentos frios | 200, 211 |

Todos usam `TestCase`, relógio congelado e GET real da API. `app/api/tests/test_rotulo_da_espera_no_app.py:26-27,71-90`.

## 4. Mutantes para o Code

| Mutante | Trecho a trocar | RED esperado |
|---|---|---|
| Retirar predicado | Em `app/api/views.py:1121`, trocar `rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))` por `rotulo_para_pessoa(c.status_local)` | R1, R2, R4 |
| Trocar universo | Em `app/api/views.py:1094`, trocar `perguntas_do_fio.get(c.pk, ())` por `perguntas_por_chamado.get(c.pk, ())` | R9, disputa aberta não eleita |
| Restringir estados | Em `app/api/views.py:1121`, condicionar o predicado a `c.status_local in ('aberto', 'em_analise')` | R2 |
| Ignorar pergunta ausente | Em `app/api/views.py:1094`, acrescentar `if p.pk in perguntas_julgadas` à compreensão | R6, chamada do C6 ausente |
| Retirar reutilização do memo | Em `app/api/views.py:1094`, substituir a compreensão por `list(perguntas_do_fio.get(c.pk, ()))` | R10, julgamento frio repetido |

Resultados dos mutantes [nao verificado].

## 5. Conferência e comando de certificação

`python3 -m py_compile` concluiu com rc 0 nos quatro arquivos do brief. Os bytecodes temporários foram removidos. `git diff --check` sem apontamentos.

Comando para execução pelo Code, pela porta da pista (`bin/suite.sh:27-32`).

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh \
  --dir /home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-024700 \
  --only "api.tests.test_rotulo_da_espera_no_app chamados.tests.test_rotulo_do_estado_nos_leitores folha.tests.test_os6_botao_do_dia_c6" \
  --parallel 1
```

Diff restrito a `app/api/views.py`, `app/folha/tests/test_os6_botao_do_dia_c6.py` e ao novo teste `app/api/tests/test_rotulo_da_espera_no_app.py`.

**Verde refere-se à compilação.** Suite, RED e morte dos mutantes permanecem [nao verificado], para certificação pelo Code e verificador opus. [nao verificado]

_5393 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
