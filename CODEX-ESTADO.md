# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 12:28** · publicado em **19/12/2026 12:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 12:28 · sessao 4a5f3f4fd28e · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: bloqueia 2 | leis 1 | proximo: construir a parte independente da a8 e completar a sonda para a O28 | onde: app/ponto/migrations/0052_seed_tipoausencia.py:12-13; app/docs/BACKLOG.md:1489

Os dois bloqueios são a incompatibilidade determinística da trava com a semente e a falta de comprovação da condição de pouso em produção. A O28 ainda exige autorização para a troca de efeito. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`; `app/docs/BACKLOG.md:1489`; `x_5_sonda_acervo.md:42-48`.

## 1. O que x_5 prova

**O quadro D está ausente do material recebido.** A própria sonda declara que a saída foi truncada e que os códigos dos tipos ativos SUPRIME parciais ficaram sem verificação. `x_5_sonda_acervo.md:3,42-44`.

| Informação | Resultado |
|---|---|
| Total de tipos cadastrados | 27 (`saída:7`) |
| Tipos ativos | 26 (`saída:7`) |
| `atraso` ativo, SUPRIME, parcial | [nao verificado] |
| `saida_antecipada` ativo, SUPRIME, parcial | [nao verificado] |
| Ausências vinculadas a cada tipo em 2026 | [nao verificado] |
| Acervo inválido alcançado pela v6 | [nao verificado] |

A sonda apresenta 231 competências completas, de `0026-03` a `0045-05`, com união A ∪ B ∪ C zerada. A saída termina em `0045-06`. Esses resultados não alcançam as competências de 2026. `x_5`, `saída:24-6261`.

O **código da MAIN** comprova que os dois tipos nascem ativos, SUPRIME e parciais. O catálogo congelado repete a combinação. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13,33-37`; `app/ponto/catalogo/ausencias.py:90-91`.

Há também uma medida histórica de setembro registrada nos selos.

| Tipo | Medida histórica registrada |
|---|---|
| `atraso` | 0 lançamentos desde 21/06 |
| `saida_antecipada` | 16 aprovadas, 13 colaboradores, 3.963 minutos |

`app/ponto/tests/test_contract_rotulo_x_efeito.py:12-22`.

A permanência desses números em dezembro está [nao verificado].

## 2. Alcance da trava e regressão para o DP

Se o cadastro vivo conservar a combinação semeada, a trava contratada recusará qualquer admissão desses tipos, inclusive com zero minutos. A edição que conserva o tipo ou troca para ele também será recusada. A edição para um tipo válido poderá passar. `app/ponto/services/ausencia.py:417-437,776-787`; x_3, seção 1.

### Portas atingidas

| Entrada | Consequência |
|---|---|
| DP — Lançar ausência | Recusa lançamento aprovado. A tela oferece expressamente minutos para atraso e saída antecipada. `app/ponto/views.py:2637-2643,2667-2668`; `app/templates/ponto/lancar_ausencia.html:68` |
| Colaborador — PWA | Recusa solicitação. `app/ponto/views.py:2702-2737,2772-2781` |
| Colaborador — aplicativo/API | Recusa POST, com resposta de erro. `app/api/views.py:1658,1792-1819` |
| DP — Editar ausência | Recusa edição cujo tipo resultante continue inválido. `app/ponto/views.py:3012-3019,3053-3064` |
| Resolver dia — individual e lote | Recusa o veredito justificado que materializa um desses tipos. `app/ponto/views.py:3601-3607,3651-3661`; `app/ponto/services/veredito_celula.py:500-513` |
| Copiloto — confirmar lançamento | Recusa a materialização pela porta de ausência. `app/core/views_ia.py:983-1005`; `app/ponto/services/checar_ausencia.py:43-48` |

### Produtores internos examinados

- Materialização de disputas produz falta ou atestado. `app/chamados/models.py:4676-4679`; `app/chamados/services/materializacao.py:1265-1268`.
- Regularização de retorno e abandono provisório produzem falta. `app/ponto/services/regularizacao.py:116-122`; `app/ponto/management/commands/marcar_abandono_provisorio.py:104-112`.
- Espelhamento de férias produz `ferias`. `app/ponto/services/ausencia.py:1615-1623`.
- Atestados em lote consulta e exporta registros. `app/ponto/services/atestados_lote.py:46-66,118-128`.

Esses produtores específicos não têm os dois códigos como destino fixo, conforme os sítios acima.

Aprovar, rejeitar e editar apenas o período horário possuem percursos próprios, fora dos três escritores que o contrato manda validar. `app/ponto/services/ausencia.py:1217-1307,1495-1554`; `app/ponto/views.py:2909-2924`.

**É regressão funcional para o DP**, caso o cadastro continue inválido. Uma operação oferecida pela tela e aceita hoje passará a ser recusada. `app/templates/ponto/lancar_ausencia.html:68`; `app/ponto/services/ausencia.py:436-437,786-787`; `CLAUDE.md:162-167`.

Frequência demonstrável pela regra proposta — 100% das tentativas que alcançarem os escritores com a combinação inválida. Quantidade efetiva de tentativas, separadas por porta, tipo e competência [nao verificado].

## 3. Leis aplicáveis

### (i) Efeito de `saida_antecipada`

**DECIDIDO PELA LEI — DESCONTA em minutos.**

O corte de 24/09 determina expressamente esse efeito e o uso de `palavra_do_dia` para apresentar o desconto. A O28 mantém a decisão e condiciona sua aplicação financeira ao `!`. `app/docs/CORTES.md:408,410`; `app/docs/BACKLOG.md:1489`.

### (ii) Efeito de `atraso`

| Candidata | Resposta |
|---|---|
| Corte original de 24/09 | Favorece DESCONTA pela expressão “sem abono”, mas manda **revisar** os demais SUPRIME. `app/docs/PROMPTS.md:51,119` |
| CATALOGO-SAIDA-ANTICIPADA-DESCONTA | Decide saída antecipada. Mantém a revisão dos outros tipos. `app/docs/CORTES.md:408` |
| L-084 | Determina desconto da pontualidade real em relação aos marcos. Não define individualmente o efeito cadastral de `atraso`. `app/docs/LEIS.md:118` |
| L-093 | Limita a soma do atraso e da saída antecipada ao tempo efetivamente faltante. Não escolhe o efeito do cadastro. `app/docs/LEIS.md:113` |
| L-039 | Define falta decidida pelo efeito DESCONTA do cadastro. Não estabelece quais tipos devem ganhar esse efeito. `app/docs/LEIS.md:89` |
| L-089 | Limita abono e desconto aos dias previstos. Não escolhe o efeito. `app/docs/LEIS.md:123` |
| L-095 | Determina como o dinheiro diário é lavrado e consumido. Não define o cadastro. `app/docs/LEIS.md:115` |

DESCONTA parcial é a escolha coerente com o nome e a finalidade de `atraso`. A decisão específica para esse código permanece aberta, pois o corte manda revisar os outros SUPRIME. `app/ponto/catalogo/ausencias.py:90`; `app/docs/CORTES.md:408`.

### (iii) Quem pode trocar o cadastro de produção

| Candidata | Resposta |
|---|---|
| L-006 | Cadastro pela UI, com leitor declarado. `app/docs/LEIS.md:64` |
| L-007 | Escritor canônico. `app/docs/LEIS.md:65` |
| L-099 | Cadastro incorreto pertence à lista do DP/admin. `app/docs/LEIS.md:124` |
| L-008 | Autoriza construção, medida, sombra e cadastro de rotina. `app/docs/LEIS.md:66` |
| L-009 e L-004 | Apply de dinheiro exige autorização específica e escopo literal. `app/docs/LEIS.md:62,67` |
| L-126 | Codex constrói em cópia. Banco e deploy pertencem ao Code. `app/docs/LEIS.md:149` |
| O28 | Exige medida na competência aberta e `!` de Ronald. Competência paga segue ao DP. `app/docs/BACKLOG.md:1489` |

Tecnicamente, o superusuário ou usuário com `editar_ausencias` pode modificar efeito e parcialidade pela tela existente, usando `gravar_tipo_ausencia`. A permissão da tela não satisfaz por si só a autorização financeira da O28. `app/ponto/views_tipos_ausencia.py:19-20,57-96`; `app/ponto/services/ausencia.py:1987-2000`; `app/docs/BACKLOG.md:1489`.

### (iv) A trava pode pousar antes da troca?

**Com cadastro inválido, não.**

- L-001, L-002 e L-007 determinam origem, testemunha e escritor único. `app/docs/LEIS.md:59-65`.
- MENOS-E-MAIS determina a validação na origem com aviso simples. `CLAUDE.md:175-180`.
- O portão de pouso bloqueia regressão criada pela obra e condição obrigatória sem comprovação. `CLAUDE.md:162-167`. [nao verificado]
- L-113 e L-124 determinam os alcances da relavra. Não concedem autorização para a troca de efeito da O28. `app/docs/LEIS.md:147,160-161`.

A construção da trava pode avançar em cópia. Seu pouso depende da compatibilidade do cadastro vivo, da semente para novas instalações e da condição de acervo. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`; `CLAUDE.md:162-173`.

## 4. Comparação dos desenhos

A troca de SUPRIME para DESCONTA já possui consequência financeira na MAIN. SUPRIME retira o previsto. DESCONTA o conserva e inclui minutos das ausências aprovadas na apuração de falta. `app/ponto/services/efeito_ausencia.py:10-13,54-63`; `app/folha/export.py:125-143`; `app/ponto/services/fechamento.py:1163-1165,1270`.

| Desenho | Produção e dinheiro | Tenant novo e fixtures |
|---|---|---|
| Trava estrita imediata | Recusa admissões com o cadastro inválido. Produz regressão. | A 0052 já nasce incompatível. Quatro arquivos de testes canônicos precisam de adequação. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`; `app/ponto/tests/test_lost_update_ausencia_c12.py:45` |
| Exceção para os dois códigos | Conserva SUPRIME parcial e admite novamente a combinação inválida. | Repete a dívida em novos tenants. Contraria a origem definida pelo contrato. `app/ponto/catalogo/ausencias.py:90-91`; `CLAUDE.md:175-180` |
| Desligar `parcial` | Conserva SUPRIME, perde lançamento em minutos e pode transformar cobertura parcial em integral. A retirada é vedada se houver uso efetivamente parcial. | Exige adequação do cadastro semeado e contraria a prova de saída habilitada para minutos. `app/ponto/turnos.py:2673-2690`; `app/ponto/tests/test_camada2_parcial.py:37-47` |
| Corrigir efeito pela porta existente e depois ativar a trava | Grava DESCONTA com `parcial=True` para saída e, mediante decisão, atraso. Conserva os lançamentos por minutos e muda a apuração conforme o catálogo. | Fixtures locais podem declarar o cadastro válido. Cada tenant criado pela 0052 ainda exige correção de cadastro. `app/ponto/services/ausencia.py:1987-2000`; `app/folha/export.py:125-143`; `app/ponto/migrations/0052_seed_tipoausencia.py:12-13` |

**Escolha — corrigir o cadastro pela porta existente e depois pousar a trava estrita.** É o desenho que satisfaz a O28 e MENOS-E-MAIS sem introduzir juiz novo. `app/docs/BACKLOG.md:1489`; `CLAUDE.md:175-180`.

### A semente precisa de tratamento próprio

A 0052 usa `get_or_create` com valores históricos congelados. As migrations 0062 e 0063 alteram duração e parcialidade do atestado, respectivamente. `app/ponto/migrations/0052_seed_tipoausencia.py:1-5,33-37`; `app/ponto/migrations/0062_fim_dos_17_tipos.py:48-55`; `app/ponto/migrations/0063_atestado_aceita_horas.py:19-24`.

O tenant novo cria seu schema e passa pelo bootstrap, que cadastra empresa, setores e administrador. Esse bootstrap não corrige os dois tipos. `app/tenants/models.py:21`; `app/tenants/services.py:11-21`; `app/tenants/bootstrap.py:19-43`.

Há duas saídas técnicas usando mecanismos existentes.

- Corrigir cada cadastro novo pela UI antes de oferecer os lançamentos.
- Tratar a semente em uma fatia autorizada da O28, com migration posterior, preservando a história da 0052.

A segunda saída excede a D7 da a8b, que veda migration. A primeira deixa uma obrigação operacional por tenant. `app/ponto/migrations/0052_seed_tipoausencia.py:1-5`; `app/ponto/services/ausencia.py:1987-2000`; x_2, D7.

O impacto financeiro líquido da troca em produção está [nao verificado]. O caso histórico da O28 tinha 300 minutos sem desconto. `app/docs/BACKLOG.md:1489`.

## 5. Censo fechado dos testes da MAIN [nao verificado]

Censo estático consolidado de **8 arquivos, 21 métodos e 44 casos**, contando subtestes e métodos herdados que recebem fixtures desses tipos. A quantidade de INSERTs físicos está [nao verificado].

| Arquivo e sítios | Métodos/casos | Necessidade |
|---|---:|---|
| `app/ponto/tests/test_lost_update_ausencia_c12.py:45,55,98,102` | 3/4 | Fixture saída DESCONTA parcial. Preserva edição de 45 minutos e trilha. |
| `app/ponto/tests/test_lost_update_ausencia_c13.py:27-30,48,66,79,83` | 2/8 | Fixture dos dois tipos. Atraso nasce por ORM, saída passa por edição canônica. |
| `app/ponto/tests/test_ausencia_tipo_rejulga.py:33,44,53,61,83,87,94` | 6/6 | Fixture saída DESCONTA parcial nas quatro provas canônicas. Dois métodos usam ORM e rejulgamento de status. |
| `app/ponto/tests/test_ausencia_doc_na_tela.py:21,31,36` | 2/2 | Fixture saída DESCONTA parcial na preparação compartilhada. |
| `app/ponto/tests/test_lost_update_ausencia.py:97-107,239-246,340-348` | 2/2 | ORM. A edição para atestado resulta em tipo válido. |
| `app/ponto/tests/test_lost_update_ausencia_c15.py:25-33,89-93,109-121` | 2/18 | ORM, atraso de 30 minutos. Declarar cadastro coerente na fixture. |
| `app/ponto/tests/test_abono_dia_inteiro_zera_pontualidade.py:53-60,123-138` | 1/1 | ORM. DESCONTA preserva a exigência `efeito != ABONA`. |
| `app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:55,107,147,157,160,176-177` | 3/3 | ORM. Fixture saída DESCONTA parcial, conservando os 195 minutos e as provas de parcial sem período. |

Os primeiros quatro arquivos concentram as admissões canônicas dos tipos em questão. Os demais usam ORM nos registros desses tipos. O resultado da suíte após adequar fixtures está [nao verificado]. [nao verificado]

### Selos adicionais atingidos por uma correção global

Há três selos que registram o estado congelado do catálogo.

- `app/ponto/tests/test_catalogo_ausencias.py:36-37` exige que somente falta tenha efeito DESCONTA.
- `app/ponto/tests/test_rotulo_x_efeito.py:30,48-63` declara a lista atual de conflitos entre rótulo e efeito.
- `app/ponto/tests/test_contract_rotulo_x_efeito.py:30,45-53` exige redução explícita da lista quando uma cura elimina conflito.

Consequentemente, corrigir globalmente o catálogo congelado exige alterar os valores esperados desses selos. Essa alteração precisa pertencer à obra de mudança de efeito. A D7 da a8b permite somente as alterações de gabarito de versão especificadas no contrato. x_2, D7.

## 6. O que pode ser construído já

Os REDs genéricos podem ser desenvolvidos usando cadastros válidos e inválidos criados expressamente pelas respectivas provas. A definição do efeito real de `atraso` e o `!` da O28 não são dependências para construir essas validações em cópia. x_3, seções 1 e 4; `app/docs/LEIS.md:66,149`.

| Fatia | Arquivos da MAIN | REDs |
|---|---|---|
| Validação comum e serialização dos três escritores | `app/ponto/services/ausencia.py:84-108,357,475-485,767-817,1987-2000`; `app/ponto/views_tipos_ausencia.py:57-96` | R1 e R2, incluindo as duas ordens concorrentes de inativação/admissão |
| Fotografia fresca do cadastro | `app/ponto/catalogo/ausencias.py:240-281`; `app/escala/utils.py:1274-1353` | R2, cadastro recém-criado, processo com cache anterior, erro de banco |
| Transporte do efeito pela ata e impressão v6 | `app/ponto/services/cartorio.py:162-165,500,763,1475-1484,1614-1645`; `app/escala/services/leitor_celula.py:562-563` | R2 e R6, relavra, horizonte e idempotência |
| Três mapas, mensal, prontidão e causa | `app/ponto/services/dia_pago.py:399-444`; `app/ponto/services/fechamento.py:1317-1366`; `app/folha/causas.py:28,58,119`; `app/folha/export.py:1201`; `app/folha/retrato_folha.py:271`; `app/templates/ponto/_fech_linha.html:6,37` | R5 e R6 |
| Prova positiva do previsto zero | `app/ponto/services/dia_pago.py:399`; `app/relatorios/cartao_pela_celula.py:119,146-189,289`; `app/escala/services/leitor_celula.py:38`; `app/escala/models.py:1216-1244` | R4, vínculo, folga, trabalho, indeterminação e ata legada |
| Plano de Folgas, cobrança e vigia pelas portas atuais | `app/escala/views_plano_folgas.py:135,182`; `app/chamados/services/cobrar_dia.py:16`; `app/ponto/services/furos_sem_cobranca.py:117`; `app/ponto/services/vigia_de_hora.py:128` | R3 e R7 |

As contas de R5 permanecem as especificadas pelo contrato.

| Efeito | Previsto | Real limitado | Abono |
|---|---:|---:|---:|
| ABONA, sem batida | 660 | 0 | 660 |
| ABONA, 300 batidos | 660 | 300 | 360 |
| DESCONTA, 600 batidos | 660 | 600 | 0 |
| SUPRIME, 240 batidos | 0 | 0 | 0 |

x_3, seção 4, R5. A MAIN contém o derivador que será estendido em `app/ponto/services/dia_pago.py:399-444`.

Também podem avançar as adaptações previstas de versão nos testes abaixo. [nao verificado]

- `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167`
- `app/ponto/tests/test_o219_versao_da_regra.py:79-82`
- `app/ponto/tests/test_os6_lastro_sem_banco.py:48`
- `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:177`
- `app/ponto/tests/test_x1_folga_sem_adesao.py:135-151`
- `app/relatorios/tests/test_lavratura_parcial.py:140-237`

Os três arquivos novos de testes previstos no x_2 são `app/ponto/tests/test_abono_le_catalogo.py`, `app/ponto/tests/test_abono_a4_portas.py` e `app/folha/tests/test_abono_le_catalogo.py`. x_2, ARQUIVOS.

A ordem definitiva das travas e a execução dos REDs, mutantes e inteira estão [nao verificado].

## 7. Perguntas de lei — 1

**Qual efeito cadastral deve ter `atraso`?**

| Opção | Custo |
|---|---|
| A — DESCONTA parcial | Conserva lançamento por minutos. Passa a apurar os minutos aprovados como falta, com possível alteração financeira. |
| B — SUPRIME integral | Conserva a supressão do previsto. Perde o lançamento por minutos e exige regularizar usos efetivamente parciais para retirar a flag. |

`app/ponto/services/efeito_ausencia.py:10-13`; `app/folha/export.py:125-143`; `app/ponto/turnos.py:2673-2690`.

**Número disponível:** historicamente, zero lançamentos de atraso desde 21/06 na medida registrada em setembro. Quantidade atual de ausências, colaboradores e minutos de cada opção [nao verificado]. `app/ponto/tests/test_contract_rotulo_x_efeito.py:13`.

As demais decisões são técnicas ou já possuem lei escrita.

- Saída antecipada DESCONTA, com `!` após medida. `app/docs/BACKLOG.md:1489`.
- Trava na origem, sem recusa no julgamento. `CLAUDE.md:175-180`.
- Compatibilização das fixtures, semente e ordem de aquisição das travas. x_2, D1, D2 e D7.
- Acervo incorreto entregue à lista do DP. `app/docs/LEIS.md:124`.

**Próximo passo de leitura:** receber o quadro D e os quadros de ausências alcançadas pela v6 completos. Isso permite quantificar a decisão de atraso e preparar o impacto da O28 na competência aberta. `app/docs/BACKLOG.md:1489`; `x_5_sonda_acervo.md:42-48`.

Leitura exclusivamente estática, sem alteração de arquivos, acesso a banco ou execução de testes. Identidade Git da cópia [nao verificado]. [nao verificado]

## 19/12 12:25 · sessao 1b6199ec8e58 · - · - · origem=Ronald (tmux)

**Leis e decisões conferidas**

- **Saída antecipada** — DESCONTA em minutos. O corte de 24/09 manda trocar seu efeito e revisar os demais SUPRIME. A O28 exige DIFF na competência aberta seguido do `!` de Ronald. Competências pagas vão ao DP. `app/docs/CORTES.md:408,410`, `app/docs/BACKLOG.md:1489`.
- **Atraso** — DESCONTA é a opção coerente com o rótulo e a pontualidade. A L-084 e a L-093 regulam descontos por atraso real e seu teto, mas não fixam expressamente o efeito do tipo cadastrado. O corte original diz revisar os outros SUPRIME. `app/docs/LEIS.md:113,118`, `app/docs/PROMPTS.md:51,119`.
- **Demais candidatas** — L-039 define falta decidida, L-089 limita efeitos a dias previstos, L-095 regula a lavratura, L-006 determina cadastro pela UI e L-099 atribui o cadastro incorreto ao DP. Nenhuma delas define individualmente o efeito cadastral de `atraso`. `app/docs/LEIS.md:64,89,115,123,124`.
- **Autorização** — superusuário ou usuário com `editar_ausencias` pode alterar o cadastro pela UI. O escritor é `gravar_tipo_ausencia`. O `!` exigido pela O28 é autorização do ato da obra. `app/ponto/views_tipos_ausencia.py:19-20,55-96`, `app/ponto/services/ausencia.py:1987-2000`, `app/docs/BACKLOG.md:1489`.
- **Pouso** — MENOS-E-MAIS exige trava na origem. O princípio de pouso bloqueia regressão e dúvida demonstrada. O contrato integral precisa de cadastro compatível e sonda completa antes do pouso. `CLAUDE.md:162-180`. [nao verificado]
- **Dinheiro** — a troca para DESCONTA preserva previsto e inclui minutos aprovados na apuração de faltas. Isso pode alterar `horas_falta` antes mesmo da a8. `app/ponto/services/fechamento.py:903-938,1163-1165,1270`, `app/folha/export.py:125-143`. Impacto líquido [nao verificado].

**Pergunta de lei restante — 1**

Qual efeito deve ser definido para `atraso`?

- DESCONTA parcial — conserva lançamento por minutos e passa a computar a ausência aprovada como falta.
- SUPRIME integral — conserva a semântica de retirar previsto, perde a admissão em minutos e exige regularização dos registros efetivamente parciais antes de retirar a flag.

`app/ponto/models.py:576-594`, `app/ponto/services/efeito_ausencia.py:10-13`, `app/folha/export.py:125-143`, contrato x_3 seção 1.

Universo e impacto de ambas as opções [nao verificado]. O x_5 fornecido foi truncado antes do quadro D. Seu relatório informa 27 tipos e 26 ativos, sem identificar quais possuem a combinação inválida. O `!` da saída já está exigido pela lei escrita. Sonda, alteração de fixtures e ordem das travas são condicionantes técnicos. `app/docs/BACKLOG.md:1489`, `CLAUDE.md:199-203`.

## 19/12 12:25 · sessao 7ac12d1a6a2a · - · - · origem=Ronald (tmux)

**Censo estático: 8 arquivos, 21 métodos, 44 casos de teste que alcançam os dois tipos**, contabilizando subtestes e fixtures compartilhadas. [nao verificado]

| Arquivo e linhas | Métodos / casos | Ajuste |
|---|---:|---|
| `app/ponto/tests/test_lost_update_ausencia_c12.py:45,55,98,102` | 3 / 4 | Saída DESCONTA parcial em fixture. Preserva edição de 45 minutos e trilha. |
| `app/ponto/tests/test_lost_update_ausencia_c13.py:27-30,48,66,79,83` | 2 / 8 | Ambos DESCONTA parcial em fixture. Atraso por ORM, saída pela edição canônica. |
| `app/ponto/tests/test_ausencia_tipo_rejulga.py:33,44,53,61,83,87,94` | 6 / 6 | Saída DESCONTA parcial para quatro provas canônicas. Os dois testes do passivo criam por ORM e exercitam correção de status. |
| `app/ponto/tests/test_ausencia_doc_na_tela.py:21,31,36` | 2 / 2 | Saída DESCONTA parcial na fixture compartilhada. |
| `app/ponto/tests/test_lost_update_ausencia.py:97-107,239-246,340-348` | 2 / 2 | ORM. Edição resultante para atestado passa pela guarda do tipo resultante. |
| `app/ponto/tests/test_lost_update_ausencia_c15.py:25-33,89-93,109-121` | 2 / 18 | ORM, atraso de 30 minutos. Fixture DESCONTA parcial se exigida coerência do cadastro. |
| `app/ponto/tests/test_abono_dia_inteiro_zera_pontualidade.py:53-60,123-138` | 1 / 1 | ORM. Saída DESCONTA conserva a exigência `efeito != ABONA`. |
| `app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:55,107,147,157,160,176-177` | 3 / 3 | ORM. Saída DESCONTA parcial conserva 195 minutos, parcial sem período e as três provas herdadas. |

Quatro arquivos admitem o tipo pelas portas canônicas. Os outros criam diretamente por ORM. A execução das provas com fixtures corrigidas está [nao verificado].

Alterar também o catálogo congelado exige ajustar os valores esperados em três selos preexistentes.

- `app/ponto/tests/test_catalogo_ausencias.py:36-37` exige que apenas falta desconte.
- `app/ponto/tests/test_rotulo_x_efeito.py:30,48-63` exige a lista atual de conflitos.
- `app/ponto/tests/test_contract_rotulo_x_efeito.py:30,45-53` obriga reduzir explicitamente essa lista ao curá-la.

Desligar a flag parcial também contradiz `app/ponto/tests/test_camada2_parcial.py:37-47`, que exige saída antecipada no catálogo parcial.

Não há execução de testes nem alteração de arquivos. [nao verificado]

## 19/12 12:25 · sessao a658075b82e3 · - · - · origem=Ronald (tmux)

A trava tem alcance sobre seis entradas genéricas, condicionado à confirmação do cadastro vivo como SUPRIME parcial.

- DP, lançamento de ausência aprovado. `app/ponto/views.py:2566,2637,2667`.
- Colaborador pelo PWA. `app/ponto/views.py:2703,2772,2779`.
- Colaborador pelo aplicativo. `app/api/views.py:1658,1792,1800`.
- DP, edição de registro existente. `app/ponto/views.py:3012,3053`.
- Resolver dia, individual ou lote, com veredito justificado. `app/ponto/views.py:3651`, `app/ponto/services/veredito_celula.py:500-513`.
- Copiloto, confirmação do lançamento. `app/core/views_ia.py:983-1005`, `app/ponto/services/checar_ausencia.py:43-48`.

A validação contratada alcança inclusive lançamentos sem minutos e edições que conservam o tipo, pois verifica sua combinação de cadastro. `app/ponto/services/ausencia.py:776-787`, x_3 §1.

As materializações de disputas produzem falta e atestado. A regularização de retorno e abandono produzem falta. O espelho de férias produz férias. Nenhum desses produtores tem os dois tipos como destino fixo. `app/chamados/models.py:4676-4679`, `app/chamados/services/materializacao.py:1265-1268`, `app/ponto/services/regularizacao.py:116`, `app/ponto/management/commands/marcar_abandono_provisorio.py:104`, `app/ponto/services/ausencia.py:1615`.

Atestados em lote apenas consulta e exporta. As declarações textuais gravam contexto e ocorrências, com menu fixo. `app/ponto/services/atestados_lote.py:46-66`, `app/chamados/services/declaracao_texto.py:163-215`.

O cadastro pode ser alterado por superusuário ou por quem possui `editar_ausencias`, pela porta existente. `app/ponto/views_tipos_ausencia.py:19-20,57-96`, `app/ponto/services/ausencia.py:1987-2000`. O aval financeiro permanece exigido pela O28 do x_4.

A regressão funcional sobre o DP é demonstrável condicionalmente. A tela oferece minutos para atraso e saída antecipada e a nova combinação seria recusada. `app/templates/ponto/lancar_ausencia.html:68`, x_3 §1. Frequência efetiva, distribuição por porta e confirmação atual dos dois tipos [nao verificado]. O x_5 termina antes do quadro D.

## 19/12 12:22 · sessao 4a2ab95ff21f · ABONO-LE-O-CATALOGO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: obter a saída compacta completa e a seção 6 de x_1 | onde: bin/codex_pergunta.sh:952.

**A medida está incompleta.** O wrapper limita o dado raspado a 300.000 bytes e o trecho recebido termina no cabeçalho `competencia=0045-06`. (`bin/codex_pergunta.sh:952,979`, `saída:6261`).

As referências `saída:N` numeram o dado fornecido a partir de `sonda_leitura`, inclusive linhas em branco.

### 1. Competências sem TXT vigente

Cada par representa ausências/colaboradores.

| Competência | Universo | A | B | C | União | Saída |
|---|---:|---:|---:|---:|---:|---|
| 0026-03 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 24–49 |
| 0026-04 a 0026-09 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 51–211 |
| 0026-10 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 213–238 |
| 0026-11 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 240–265 |
| 0026-12 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 267–292 |
| 0027-01 a 0045-05 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 294–6259 |

Em cada uma das 231 competências com quadro completo, a distribuição é:

| Estado | A | B | C | União |
|---|---:|---:|---:|---:|
| Aprovada | 0/0 | 0/0 | 0/0 | 0/0 |
| Aguardando documento | 0/0 | 0/0 | 0/0 | 0/0 |
| Aguardando decisão | 0/0 | 0/0 | 0/0 | 0/0 |
| Rejeitada | 0/0 | 0/0 | 0/0 | 0/0 |
| Outros | 0/0 | 0/0 | 0/0 | 0/0 |

Fonte — `saída:24–6259`. Demais competências [nao verificado].

### 2. Competências entregues alcançadas pela v6

| Medida | Resultado |
|---|---|
| Janelas entregues no universo geral | 7 (`saída:12`) |
| Competências alcançadas pela v6 | [nao verificado] |
| Células alcançadas | [nao verificado] |
| Colaboradores alcançados | [nao verificado] |
| Acervo inválido nas entregues | [nao verificado] |

### 3. Tipos ativos SUPRIME com flag parcial

Códigos e respectivas contagens de ausências [nao verificado]. O cabeçalho informa 27 tipos, dos quais 26 ativos (`saída:7`).

### 4. Condição de pouso [nao verificado]

**Cumprimento [nao verificado].** A seção 6 de `x_1` não foi localizada na cópia.

O código permite identificar as responsabilidades pelas correções:

- **Cadastro do tipo:** administrador autorizado a editar ausências, responsável por código, efeito e flag parcial. `app/ponto/views_tipos_ausencia.py:19–20,64–94`.
- **Ausência:** administrador responsável por corrigir tipo, período e minutos do lançamento. `app/ponto/services/ausencia.py:767–811`.

Lista do DP por tipo e competência, com contagens de aprovadas e demais estados [nao verificado].

### 5. Consistência da sonda

- **Achado:** 48.078 janelas empresa-competência, abrangendo de `0026-03` a `2029-09`. `saída:11–13`.
- Das 231 competências integralmente exibidas, 227 têm universo vazio. `saída:24–6259`.
- A causa do ano `0026` e eventual defeito de seleção da sonda [nao verificado].
- O defeito comprovado é o truncamento da entrega, que impede aferir a condição de pouso. `bin/codex_pergunta.sh:952`, `saída:6261`.

Nenhuma contradição aritmética comprovada nos quadros completos. A consistência do restante da medida [nao verificado].

## 19/12 12:10 · sessao dfb6fd7d81ae · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar adequação das fixtures da MAIN | onde: app/ponto/migrations/0052_seed_tipoausencia.py:13

**PAREI pela D7.** O contrato de admissão conflita com o cadastro semeado na MAIN.

A migration declara `atraso` e `saida_antecipada` com `efeito='suprime'` e `parcial=True`. A nova validação obrigatoriamente recusará esses tipos. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13,33-35`.

Há testes preexistentes que exigem justamente a admissão desses registros pelas portas canônicas. [nao verificado]

| Selo da MAIN | Resultado exigido |
|---|---|
| `app/ponto/tests/test_lost_update_ausencia_c12.py:45,94` | Edição para saída antecipada de 45 minutos, com trilha correspondente. |
| `app/ponto/tests/test_lost_update_ausencia_c13.py:48,66` | Edição bem-sucedida para saída antecipada. |
| `app/ponto/tests/test_ausencia_tipo_rejulga.py:37,39` | Edição seguida de estado `aguardando_decisao`. |
| `app/ponto/tests/test_ausencia_doc_na_tela.py:21` | Criação pela porta canônica. |

Esses arquivos estão fora da lista da obra. A solução que preserva suas asserções é explicitar, nas respectivas fixtures, um cadastro válido com DESCONTA e parcial habilitada. Essa ampliação precisa de aval.

**Travas encontradas na origem**

- Criação adquire as travas dos donos dentro da transação. `app/ponto/services/ausencia.py:475-480`.
- Edição adquire as travas de entrega, colaborador e Ausencia, nessa ordem. `app/ponto/services/ausencia.py:84-108,776`.
- Cadastro atualmente grava diretamente. `app/ponto/services/ausencia.py:1987-2000`.

Ordem definitiva com a nova trava [nao verificado].

**Entrega:** base conferida no hash solicitado, árvore limpa. Cura, REDs R1–R7, mutantes e suíte pendentes [nao verificado]. Nenhum arquivo alterado. [nao verificado]

Perguntas de lei: 0. O bloqueio é de compatibilidade das fixtures dentro do escopo autorizado.

## 19/12 12:08 · sessao a85e42dd8c87 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code certificar REDs, mutantes e recortes | onde: app/ponto/motor_calculo_v2.py:1354,4010

Cura construída nos oito arquivos autorizados. O bloqueio conhecido remanescente é o do plantão, excluído desta volta pela D6. A certificação da cura permanece [nao verificado].

## 1. Diff por decisão

| Decisão | Alteração | Onde |
|---|---|---|
| D1 | O teto chama diretamente `MotorBase._base_financeira_main(ps)`. | `app/ponto/motor_calculo_v2.py:1354` |
| D2 | A projeção transporta a decisão inteira como sétimo elemento. As duas remontagens preservam esse elemento. | `app/ponto/calculador/alimentacao.py:350,688`, `app/ponto/calculador/periodo.py:475` |
| D2 | O período mínimo recebe explicitamente `decisao_intervalo`. | `app/ponto/calculador/regras.py:166–182,290–292` |
| D2 | O oráculo utiliza o previsto histórico e o intervalo descontado histórico publicados pelo juiz. | `app/ponto/calculador/alimentacao.py:620`, `app/ponto/calculador/regras.py:868–898` |
| D2 | A releitura utiliza a referência histórica no piso da intra e no limite de HE, preservando a régua cadastral. | `app/ponto/calculador/periodo.py:637–641,781–789,882–885` |
| D3 | A catraca percorre transitivamente as chamadas internas do motor e cobra a identidade da decisão projetada. | `app/ponto/tests/test_fronteira_pontualidade_completa.py:64–153` |
| D4 | F7c recebe a geometria E21/S22:31/E23:31/S03 e exige primeiro o par externo, a pausa reconhecida e a classe reservada. | `app/ponto/tests/test_intervalo_regressoes_f17.py:119–132` |
| D5 | As fixtures nascem às 06:57. O relógio avança para 07:05, preservando as cobranças 0/2/0. | `app/ponto/tests/test_intervalo_regressoes_f17.py:248–271` |
| D6 | O plantão conserva as cobranças P1440/T1410/HE0/I60. A cobrança de atraso30 permanece no B-I27f. | `app/ponto/tests/test_intervalo_regressoes_f17.py:108–117`, `app/ponto/tests/test_o280_bateria_da_lei.py:4327–4344` |
| D7 | Fundamentação RAMO2 atualizada para T735. Gêmeo com HE11 e pinado com HE0 preservados. | `app/ponto/tests/test_o280_bateria_da_lei.py:5171,5181,5258,5279,5286` |

### Achado adicional durante a construção

A geometria original do multipar 12x36 exige também o escritor existente do O73. Antes do teto, o oráculo teria atraso30 e antecipada90 pela saída interna das 17:30. Mesmo com o teto70 correto, o rateio produziria atraso17,50 e antecipada52,50. (`app/ponto/calculador/regras.py:231–298`, `app/ponto/motor_calculo_v2.py:1354–1381`.)

Extraí o escritor O73 de sua localização original e reutilizei-o no calculador. Ele elimina a cobrança das pontas internas mantendo a tolerância e o teto existentes. Essa foi uma alteração complementar necessária ao RED solicitado de atraso30 integral. (`app/ponto/motor_calculo_v2.py:1170–1183,3308`, `app/ponto/calculador/regras.py:294–298`.)

## 2. REDs pela regra

| Caso | Conta exigida | Testemunha |
|---|---|---|
| B-O271a | T = 540 − 60 − 17 = 463. Teto = 480 − 463 = 17. A17/HE0. | `app/ponto/tests/test_intervalo_regressoes_f17.py:178–183` |
| Multipar 12x36 | T = 600 + 50 = 650. P publicado660. Base720. Teto70, atraso30 integral. | `app/ponto/tests/test_intervalo_regressoes_f17.py:185–196` |
| Multipar comercial | T = 330 + 230 = 560. P publicado480. Base540. HE20. | `app/ponto/tests/test_intervalo_regressoes_f17.py:198–209` |
| Conservação L-084 | P300/T360/base360/HE0. A perda da referência financeira produziria HE60. | `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:209–235` |
| Transporte | A mesma decisão deve chegar por identidade ao período mínimo, pelo oráculo e pela releitura. | `app/ponto/tests/test_intervalo_regressoes_f17.py:134–176` |
| Catraca | Sete elementos na projeção, com os seis anteriores preservados e a decisão inteira no sétimo. | `app/ponto/tests/test_fronteira_pontualidade_completa.py:135–153` |

O caso L-084 também distingue o mutante do limite de HE quando a indenização da intra poderia mascarar a perda da referência financeira em outros casos.

### F7c

Executei isoladamente as funções geométricas extraídas por AST, sem importar Django. [nao verificado]

- Saída22:31 a 91 minutos da borda.
- Retorno23:31 a 151 minutos da borda mais próxima.
- Pausa reconhecida de 60 minutos.
- Presença de 360 minutos.

As condições de reconhecimento foram satisfeitas em `app/ponto/turnos.py:393–436,485–529`. A condição de reserva corresponde a `app/ponto/juiz_batida.py:372–373`.

O julgamento integrado pela porta de apuração e as asserções P300/T360/base360/HE0 permanecem [nao verificado].

## 3. Os 75 vermelhos

| Grupo | Ocorrências | Tratamento nesta volta |
|---|---:|---|
| A | 72 | D1 elimina a chamada incompatível. D2 completa o transporte financeiro. `app/ponto/motor_calculo_v2.py:1354` |
| B | 1 | D4 corrige a montagem F7c e exige a classe reservada. `app/ponto/tests/test_intervalo_regressoes_f17.py:119–132` |
| C | 1 | D6 exclui a cura do plantão. `app/ponto/motor_calculo_v2.py:4010–4013` |
| D | 1 | D5 corrige o instante de criação das fixtures. `app/ponto/tests/test_intervalo_regressoes_f17.py:248–271` |
| **Total** | **75** | **74 tratados no escopo, com certificação pendente. Um fora da volta.** |

O grupo A compreende as 18 ocorrências do controle e as 54 da bateria, conforme o anexo `x_1_triagem_f17.md` e as pilhas do `x_2_controle.txt:26–721`. A distribuição fornecida é de 19 pelo oráculo, 47 pela releitura e seis pela unidade de pontualidade.

O resultado dos recortes após a cura permanece [nao verificado].

## 4. Quem mais lê

- **Lavratura de produção:** `app/ponto/services/fechamento.py:1508–1558`.
- **DIFF do calculador:** `app/ponto/management/commands/diff_calculador.py:466`. A remontagem em `:513–536` serve à impressão diagnóstica das seis grandezas. As rubricas vêm da porta em `:549`.
- **Consumidores financeiros do motor:** `app/ponto/motor_calculo_v2.py:2130,2195,3874`.
- **Dublê do teto L-093:** `app/ponto/tests/test_l093_trabalhado_real.py:27–47`.
- **Chamadas avulsas de pontualidade com seis elementos:** `app/ponto/tests/test_s5b_regra_pontualidade.py:157–164` e `app/ponto/tests/test_o280_bateria_da_lei.py:5978`. Essa entrada histórica continua aceita em `app/ponto/calculador/regras.py:232–233`.

## 5. Mutantes para o Code

Todos os mutantes abaixo estão descritos para aplicação individual. Execução e morte dos mutantes [nao verificado].

**D1 — restaurar a chamada pelo contexto mínimo.**

RED esperado em B-O271a pela ausência do método no contexto. `app/ponto/tests/test_intervalo_regressoes_f17.py:178`.

```diff
--- app/ponto/motor_calculo_v2.py:1354
- base_main = MotorBase._base_financeira_main(ps)
+ base_main = self._base_financeira_main(ps)
```

**D2 — projeção descarta a decisão.**

A catraca deve acusar os seis elementos recebidos em lugar de sete. `app/ponto/tests/test_fronteira_pontualidade_completa.py:135–153`.

```diff
--- app/ponto/calculador/alimentacao.py:350
- out.setdefault(_dia, []).append((_ce, _cs, _me, _ms, 0.0, 0.0,
-                                  getattr(p, 'decisao_intervalo', None)))
+ out.setdefault(_dia, []).append((_ce, _cs, _me, _ms, 0.0, 0.0))
```

**D2 — período mínimo perde a decisão.**

As cobranças de identidade devem falhar nos dois leitores. `app/ponto/tests/test_intervalo_regressoes_f17.py:145–165`.

```diff
--- app/ponto/calculador/regras.py:182
- self.decisao_intervalo = decisao_intervalo
```

**D2 — remontagem da tupla do oráculo.**

A primeira parcela chega ao teto sem sua testemunha. `app/ponto/tests/test_intervalo_regressoes_f17.py:145–148`.

```diff
--- app/ponto/calculador/alimentacao.py:688
- float(mins or 0), float(_fora_por_dia.get(k, 0.0)), *_p0[6:])
+ float(mins or 0), float(_fora_por_dia.get(k, 0.0)))
```

**D2 — remontagem da tupla da releitura.**

A cobrança de identidade da primeira parcela deve falhar. `app/ponto/tests/test_intervalo_regressoes_f17.py:163–165`.

```diff
--- app/ponto/calculador/periodo.py:475
- _t[0] = (_p0[0], _p0[1], _p0[2], _p0[3], float(trab_dia_min or 0), float(fora_dia_min or 0), *_p0[6:])
+ _t[0] = (_p0[0], _p0[1], _p0[2], _p0[3], float(trab_dia_min or 0), float(fora_dia_min or 0))
```

**D2 — piso da intra.**

Cada hunk é um mutante independente. O oráculo deve acusar o piso cadastral, e a releitura deve acusar a régua recebida pelo mínimo. `app/ponto/tests/test_intervalo_regressoes_f17.py:154–175`.

```diff
--- app/ponto/calculador/regras.py:872
- _base_piso = float(previsto_financeiro or 0) or (_trab_he + _pausa_he)
+ _base_piso = float(previsto_min or 0) or (_trab_he + _pausa_he)

--- app/ponto/calculador/periodo.py:640
- regua_intra = (dataclasses.replace(regua, previsto_min=base_main['previsto'])
-                if base_main is not None else regua)
+ regua_intra = regua
```

**D2 — limite de HE.**

Cada hunk é um mutante independente. No caso conservado L-084, T360 contra P300 produziria HE60. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:209–235`.

```diff
--- app/ponto/calculador/regras.py:896
- _limite = float(previsto_financeiro or 0) + min(suprimido, float(descontado_financeiro or 0))
+ _limite = float(previsto_min or 0) + min(suprimido, float(intervalo_declarado_min or 0))

--- app/ponto/calculador/periodo.py:882
- regua_he = (dataclasses.replace(regua, previsto_min=base_main['previsto'],
-                                 intervalo_declarado_min=base_main['intervalo_descontado'])
-             if base_main is not None else regua)
+ regua_he = regua
```

**D3 — apagar a travessia transitiva.**

A catraca deve perder `decisao_intervalo`, e o caso sintético de duas chamadas deve falhar. `app/ponto/tests/test_fronteira_pontualidade_completa.py:109–131`.

```diff
--- app/ponto/tests/test_fronteira_pontualidade_completa.py:76
  lidos.update(_campos_do_periodo(fn))
- for no in ast.walk(fn):
-     if (isinstance(no, ast.Call) and isinstance(no.func, ast.Attribute)
-             and isinstance(no.func.value, ast.Name)
-             and no.func.value.id in ('self', 'MotorBase') and no.func.attr in metodos):
-         pendentes.append(no.func.attr)
```

### Mutantes complementares

**Perda da decisão conservada antes das rubricas.** O caso L-084 deve acusar a referência perdida. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:209–235`.

```diff
--- app/ponto/calculador/alimentacao.py:620
- decisao = next((p.decisao_intervalo for p in periodos_intervalo
-                if 'base_financeira_main' in p.decisao_intervalo), None)
+ decisao = None
```

**Remoção da chamada compartilhada do O73.** O multipar 12x36 volta a apresentar antecipada interna e perde o atraso integral. `app/ponto/tests/test_intervalo_regressoes_f17.py:185–196`.

```diff
--- app/ponto/calculador/regras.py:294
- if len(_marcos_das_pontas) == 1:
-     MotorBase._corrigir_pontas_sem_marcos_intervalo(_ps, next(iter(_marcos_das_pontas)))
```

## 6. LEI-AKITA e entrega

- **Origem:** `app/ponto/calculador/alimentacao.py:350–352`.
- **Testemunha:** decisão publicada por `app/ponto/juiz_batida.py:847–883,1270–1273`.
- **RED principal:** `app/ponto/tests/test_intervalo_regressoes_f17.py:178–209`.
- **Juízes novos:** zero. O escritor O73 foi extraído e compartilhado. `app/ponto/motor_calculo_v2.py:1170,3308`.

**Verificações locais realizadas**

- Compilação em memória dos oito arquivos concluída.
- Catraca por AST antes da cura apontou a falta de `decisao_intervalo`. Depois da cura, encontrou dez campos, sem faltas ou sobras. `app/ponto/tests/test_fronteira_pontualidade_completa.py:64–107`.
- Geometria pura de F7c reconheceu a pausa60. `app/ponto/turnos.py:393–436`.

**Pendentes de certificação:** RED-CERTO, morte dos mutantes, recortes de 90 e 180 testes da base, suíte inteira, DIFF sombra e APROVA-DIFF do opus [nao verificado]. [nao verificado]

## 19/12 12:08 · sessao 9f03b5ef2261 · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: verde | proximo: executar a sonda em role de leitura e conferir o acervo | onde: app/ponto/turnos.py:2922

```python
# ABONO-LE-O-CATALOGO — sonda da seção 6 do x_1.
# Executar via manage.py shell no tenant do acervo, com role de leitura.
# Seleção do tenant de referência: bin/sonda_frota.sh:45.
# Consultas ORM e agregação em memória.

from collections import Counter, defaultdict
from datetime import timedelta
from functools import lru_cache
from types import SimpleNamespace

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from escala.models import CelulaDia
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.catalogo.ausencias import ABONA, DESCONTA, SUPRIME
from ponto.janelas import janela_atual, janela_fechamento
from ponto.models import Ausencia, FechamentoMensal, TipoAusencia
from ponto.services.cartorio import REGRA_VERSOES, versao_para
from ponto.turnos import cobre_parte_do_dia, dias_da_ausencia


# Horizonte da v6 previsto no anexo x_1, seção 2.
# Nesta cópia, a v5 tem exatamente esse horizonte.
# app/ponto/services/cartorio.py:161-164,284-303
HORIZONTE_V6 = "2026-11"

EFEITOS_VALIDOS = {ABONA, DESCONTA, SUPRIME}
ESTADOS = tuple(dict(Ausencia.STATUS_CHOICES)) + ("outros",)
UM_DIA = timedelta(days=1)


def medidas(linhas):
    return (
        f"ausencias={len({r[0] for r in linhas})} "
        f"colaboradores={len({r[1] for r in linhas})}"
    )


def detalhar(linhas):
    por_estado = defaultdict(list)
    por_tipo = defaultdict(list)
    por_tipo_estado = defaultdict(list)

    for linha in linhas:
        _, _, tipo, estado, _ = linha
        por_estado[estado].append(linha)
        por_tipo[tipo].append(linha)
        por_tipo_estado[tipo, estado].append(linha)

    for estado in ESTADOS:
        print(f"  estado={estado} {medidas(por_estado[estado])}")

    for tipo in sorted(por_tipo):
        print(f"  tipo={tipo!r} {medidas(por_tipo[tipo])}")
        for estado in ESTADOS:
            print(
                f"    estado={estado} "
                f"{medidas(por_tipo_estado[tipo, estado])}"
            )


def imprimir_quadros(escopo, competencias, empresas_por_comp):
    print(f"\nQUADROS A/B/C/UNIAO — {escopo}")
    print("Universo: ausencias de todos os estados com dia ocupado na janela.")
    print("A: codigo ausente do cadastro ativo.")
    print("B: SUPRIME ativo e cobertura efetivamente parcial.")
    print("C: efeito fora das tres escolhas, incluindo efeito ausente.")
    print("UNIAO: ausencia distinta que pertence a A, B ou C.")

    for comp in sorted(competencias):
        universo = competencias[comp]

        print(
            f"\ncompetencia={comp} "
            f"empresas={empresas_por_comp[comp]} "
            f"total_lido_na_competencia={len(universo)} "
            f"{medidas(universo)}"
        )

        for quadro in ("A", "B", "C", "UNIAO"):
            if quadro == "UNIAO":
                selecionadas = [r for r in universo if r[4]]
            else:
                selecionadas = [r for r in universo if quadro in r[4]]

            print(f"quadro={quadro} {medidas(selecionadas)}")
            detalhar(selecionadas)

            if quadro == "C":
                com_cadastro = [
                    r for r in selecionadas if "A" not in r[4]
                ]
                print(f"  C_com_cadastro_ativo {medidas(com_cadastro)}")


def sondar():
    declaracoes = dict(REGRA_VERSOES)

    if declaracoes.get(6) == HORIZONTE_V6:
        limiar_versao = 6
    elif (
        declaracoes.get(5) == HORIZONTE_V6
        and max(declaracoes, default=0) == 5
    ):
        # A autoridade real da v5 identifica o mesmo alcance temporal
        # da v6 proposta, pela igualdade dos horizontes.
        limiar_versao = 5
    else:
        raise RuntimeError("Declaracao de horizontes diferente da conferida.")

    # app/colaboradores/models.py:40-46
    empresas = {
        e.pk: e
        for e in Empresa.objects.order_by().only(
            "pk", "dia_inicio_competencia"
        )
    }

    # app/ponto/models.py:576-613
    tipos = list(
        TipoAusencia.objects.order_by().values_list(
            "codigo", "efeito", "parcial", "ativo"
        )
    )

    ativos = {
        codigo: (efeito, parcial)
        for codigo, efeito, parcial, ativo in tipos
        if ativo
    }

    parciais = {
        codigo
        for codigo, (_, parcial) in ativos.items()
        if parcial
    }

    # app/ponto/models.py:748-760,814
    ausencias = list(
        Ausencia.objects.order_by().values_list(
            "pk",
            "colaborador_id",
            "colaborador__empresa_id",
            "tipo",
            "data",
            "data_fim",
            "minutos",
            "status",
        )
    )

    # app/escala/models.py:1839-1843
    # app/colaboradores/models.py:321
    celulas = list(
        CelulaDia.objects.order_by().values_list(
            "colaborador_id", "colaborador__empresa_id", "data"
        )
    )

    # app/folha/models.py:120-137,192-226
    exportacoes = list(
        ExportacaoDominio.objects.order_by().only(
            "pk", "empresa_id", "mes", "ano", "invalidada_em"
        )
    )

    exportacoes_por_tripla = defaultdict(list)
    for registro in anotar_vigencia(exportacoes):
        chave = (registro.empresa_id, registro.mes, registro.ano)
        exportacoes_por_tripla[chave].append(registro)

    # Fechamentos existentes também delimitam o acervo observado.
    # O status do fechamento não participa do juiz de entrega.
    # app/ponto/models.py:403-415; app/folha/export.py:668-706
    fechamentos = set(
        FechamentoMensal.objects.order_by().values_list(
            "colaborador__empresa_id", "mes", "ano"
        ).distinct()
    )

    # Recorte finito por empresa, incluindo a competência corrente,
    # datas de ausências, células, exportações e fechamentos existentes.
    # Necessário porque dias_da_ausencia aceita fim indeterminado.
    # app/ponto/turnos.py:2922-2936
    hoje = timezone.localdate()
    limites = {eid: [hoje, hoje] for eid in empresas}

    def incluir_data(eid, data):
        if data is not None:
            limites[eid][0] = min(limites[eid][0], data)
            limites[eid][1] = max(limites[eid][1], data)

    for _, _, eid, _, data, data_fim, _, _ in ausencias:
        incluir_data(eid, data)
        incluir_data(eid, data_fim)

    for _, eid, data in celulas:
        incluir_data(eid, data)

    for eid, mes, ano in set(exportacoes_por_tripla) | fechamentos:
        ini, fim = janela_fechamento(mes, ano, empresas[eid])
        incluir_data(eid, ini)
        incluir_data(eid, fim)

    # Índices exclusivamente internos.
    @lru_cache(maxsize=None)
    def tripla_do_dia(eid, data):
        _, fim = janela_atual(data, empresas[eid])
        return eid, fim.month, fim.year

    def competencia(chave):
        _, mes, ano = chave
        return f"{ano:04d}-{mes:02d}"

    quadros = {
        "SEM_TXT_VIGENTE": defaultdict(list),
        "ENTREGUE_ALCANCADA_V6": defaultdict(list),
    }
    empresas_por_comp = {
        escopo: Counter() for escopo in quadros
    }
    janelas_por_empresa = defaultdict(list)
    entregues_v6 = set()
    total_janelas = 0
    total_entregues = 0

    # app/ponto/janelas.py:66-76
    # app/folha/export.py:668-706
    # app/ponto/services/cartorio.py:284-303
    for eid, empresa in empresas.items():
        primeira_data, ultima_data = limites[eid]
        inicio, _ = janela_atual(primeira_data, empresa)

        while inicio <= ultima_data:
            chave = tripla_do_dia(eid, inicio)
            _, mes, ano = chave
            ini, fim = janela_fechamento(mes, ano, empresa)
            comp = competencia(chave)
            total_janelas += 1

            entregue = competencia_entregue(
                eid,
                mes,
                ano,
                exportacoes=exportacoes_por_tripla.get(chave, ()),
            )

            escopo = None

            if entregue:
                total_entregues += 1
                versao = versao_para(fim, empresa)
                if versao is not None and versao >= limiar_versao:
                    entregues_v6.add(chave)
                    escopo = "ENTREGUE_ALCANCADA_V6"
            else:
                escopo = "SEM_TXT_VIGENTE"

            if escopo is not None:
                # Materializa também competências com zero ocorrências.
                quadros[escopo][comp]
                empresas_por_comp[escopo][comp] += 1
                janelas_por_empresa[eid].append(
                    (escopo, comp, ini, fim)
                )

            if fim >= ultima_data:
                break

            inicio = fim + UM_DIA

    tipos_utilizados = Counter()

    for pk, colab, eid, tipo, data, data_fim, minutos, status in ausencias:
        tipos_utilizados[tipo] += 1

        efeito, _ = ativos.get(tipo, (None, False))
        marcas = set()

        if tipo not in ativos:
            marcas.add("A")

        ausencia = SimpleNamespace(
            tipo=tipo,
            data=data,
            data_fim=data_fim,
            minutos=minutos,
        )

        # app/ponto/turnos.py:2673-2690
        if efeito == SUPRIME and cobre_parte_do_dia(
            ausencia, parciais=parciais
        ):
            marcas.add("B")

        if efeito not in EFEITOS_VALIDOS:
            marcas.add("C")

        estado = status if status in ESTADOS else "outros"

        for escopo, comp, ini, fim in janelas_por_empresa[eid]:
            # Poda de candidatos por limites explícitos.
            if data > fim:
                continue
            if data_fim is not None and data_fim < ini:
                continue

            # Autoridade da ocupação, inclusive ranges anteriores
            # à competência e os legitimamente indeterminados.
            # app/ponto/turnos.py:2922-2936
            if dias_da_ausencia(tipo, data, data_fim, ini, fim):
                quadros[escopo][comp].append(
                    (pk, colab, tipo, estado, frozenset(marcas))
                )

    print("UNIVERSO GERAL — ACERVO LIDO")
    print(f"empresas_lidas={len(empresas)}")
    print(f"ausencias_lidas={len(ausencias)}")
    print(f"colaboradores_com_ausencia={len({r[1] for r in ausencias})}")
    print(f"tipos_lidos={len(tipos)} tipos_ativos={len(ativos)}")
    print(f"celulas_lidas={len(celulas)}")
    print(f"exportacoes_lidas={len(exportacoes)}")
    print(f"triplas_de_fechamento_lidas={len(fechamentos)}")
    print(f"janelas_empresa_competencia={total_janelas}")
    print(f"janelas_entregues={total_entregues}")

    todas_janelas = sorted(
        competencia(tripla_do_dia(eid, data))
        for eid, datas in limites.items()
        for data in datas
    )
    if todas_janelas:
        print(
            f"primeira_competencia={todas_janelas[0]} "
            f"ultima_competencia={todas_janelas[-1]}"
        )

    print("Recorte: acervo representado e competencia corrente.")
    print("Ausencias sem fim: medidas ate o limite do acervo da empresa.")

    imprimir_quadros(
        "SEM_TXT_VIGENTE",
        quadros["SEM_TXT_VIGENTE"],
        empresas_por_comp["SEM_TXT_VIGENTE"],
    )

    # Quadro adicional de tipos, independentemente de referências.
    # app/ponto/models.py:576-613
    suprime_parcial = sorted(
        codigo
        for codigo, (efeito, parcial) in ativos.items()
        if efeito == SUPRIME and parcial
    )

    print("\nQUADRO D — TIPOS ATIVOS SUPRIME COM FLAG PARCIAL")
    print(
        f"universo_tipos_lidos={len(tipos)} "
        f"universo_tipos_ativos={len(ativos)} "
        f"tipos_encontrados={len(suprime_parcial)}"
    )

    for codigo in suprime_parcial:
        print(
            f"tipo={codigo!r} "
            f"ausencias_vinculadas_no_acervo={tipos_utilizados[codigo]}"
        )

    # Quadro E: todas as células das janelas entregues alcançadas.
    celulas_por_comp = Counter()
    colabs_por_comp = defaultdict(set)
    empresas_entregues_por_comp = Counter(
        competencia(chave) for chave in entregues_v6
    )

    for colab, eid, data in celulas:
        chave = tripla_do_dia(eid, data)
        if chave in entregues_v6:
            comp = competencia(chave)
            celulas_por_comp[comp] += 1
            colabs_por_comp[comp].add(colab)

    print("\nQUADRO E — COMPETENCIAS ENTREGUES ALCANCADAS PELA V6")
    print(
        f"horizonte={HORIZONTE_V6} "
        f"versao_consultada={limiar_versao} "
        f"universo_celulas_lidas={len(celulas)} "
        f"universo_janelas_entregues={total_entregues} "
        f"janelas_entregues_alcancadas={len(entregues_v6)} "
        f"competencias_alcancadas={len(empresas_entregues_por_comp)}"
    )

    for comp in sorted(empresas_entregues_por_comp):
        print(
            f"competencia={comp} "
            f"empresas_entregues={empresas_entregues_por_comp[comp]} "
            f"celulas={celulas_por_comp[comp]} "
            f"colaboradores={len(colabs_por_comp[comp])}"
        )

    # Acervo inválido nas entregues alcançadas, necessário para
    # avaliar a condição de liberação da seção 6.
    imprimir_quadros(
        "ENTREGUE_ALCANCADA_V6",
        quadros["ENTREGUE_ALCANCADA_V6"],
        empresas_por_comp["ENTREGUE_ALCANCADA_V6"],
    )


# Transação PostgreSQL somente leitura, com fotografia consistente.
# A role de leitura deve estar configurada na conexão do shell.
with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )
    sondar()
```

### Assinaturas conferidas

| Autoridade | Assinatura | Onde |
|---|---|---|
| Ocupação | `dias_da_ausencia(tipo, data, data_fim, ini, fim)` | `app/ponto/turnos.py:2922-2936` |
| Parcialidade efetiva | `cobre_parte_do_dia(a, parciais=None)` | `app/ponto/turnos.py:2673-2690` |
| Janela | `janela_fechamento(mes, ano, empresa=None)` | `app/ponto/janelas.py:66-69` |
| Entrega | `competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None)` | `app/folha/export.py:668-706` |
| Versão | `versao_para(data, empresa=None)` | `app/ponto/services/cartorio.py:284-303` |
| Janela da data | `janela_atual(data, empresa=None)` | `app/ponto/janelas.py:72-75` |
| Vigência em lote | `anotar_vigencia(regs)` | `app/folha/models.py:203-226` |

**Decisões de recorte**

- A v6 projetada tem o mesmo horizonte da v5 existente. A sonda verifica essa igualdade antes de consultar a autoridade real. `app/ponto/services/cartorio.py:161-164,284-303`.
- C inclui efeito ausente. O subtotal `C_com_cadastro_ativo` permite identificar separadamente os efeitos inválidos efetivamente cadastrados. `app/ponto/catalogo/ausencias.py:294-295`.
- Os quatro estados cadastrados aparecem separadamente, inclusive `aguardando_documento`. `app/ponto/models.py:706-709`.
- Ausências indeterminadas são medidas até o limite finito do acervo observado. A autoridade conserva sua consulta ao catálogo vivo com cache. `app/ponto/turnos.py:2922-2936`, `app/ponto/catalogo/ausencias.py:257-281`.

**[nao verificado]** Execução da sonda, role efetiva, resultados de produção, competências futuras além do recorte e quantidade efetivamente relavrada. A identidade Git independente também não pôde ser conferida na cópia fornecida.

## 19/12 12:06 · sessao bc606ba5f8eb · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar R14 e mutante | onde: app/ponto/tests/test_envio_justificativa_unico.py:555.

- O R14 exige exatamente uma disputa `disputa_supervisao`, com contexto `orfao_14h` de `DIA` e sem justificativa relacionada. `app/ponto/tests/test_envio_justificativa_unico.py:555-560`
- O segundo envio fixa o PK da disputa. O terceiro exige igualdade da coleção completa de PKs. `app/ponto/tests/test_envio_justificativa_unico.py:561-564`
- As demais asserções foram preservadas. Somente o arquivo de teste foi alterado. `app/ponto/tests/test_envio_justificativa_unico.py:531-564`

**Mutante proposto [nao verificado]**

Reemitir o chamado da disputa já existente a cada novo envio.

```diff
--- a/app/ponto/signals.py
+++ b/app/ponto/signals.py
@@ -203,2 +203,10 @@
+    from chamados.models import ChamadoColaborador
+    disputa = ChamadoColaborador.objects.filter(
+        colaborador=instance.colaborador,
+        modulo_origem='disputa_supervisao',
+        contexto_json__orfao_14h__data=instance.data_turno.isoformat(),
+    ).first()
     _julgar_dias(instance.colaborador, lambda: [instance.data_turno],
                  usando_savepoint=using if rejeicao_dp else None, justificativa_id=instance.pk)
+    if disputa is not None:
+        disputa.pk = None
+        ChamadoColaborador.objects.bulk_create([disputa])
```

Falha esperada no terceiro envio por duplicidade da disputa em `app/ponto/tests/test_envio_justificativa_unico.py:557` [nao verificado].

**Verificação:** sintaxe Python e `git diff --check` passaram. R14, RED, mutante e suíte Django [nao verificado]. [nao verificado]

## 19/12 12:05 · sessao 66c045f5574c · - · - · origem=Ronald (tmux)

- `janela_fechamento(mes, ano, empresa=None)` e `janela_atual(data, empresa=None)` resolvem as competências usando a empresa carregada em lote. `app/ponto/janelas.py:48-76`.
- `competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None)` aceita exportações previamente anotadas e agrupadas por tripla. `app/folha/export.py:668-706`.
- `anotar_vigencia(regs)` faz uma consulta em lote. Basta carregar `pk`, `empresa_id`, `mes`, `ano` e `invalidada_em`. `app/folha/models.py:120-137,192-226`.
- `versao_para(data, empresa=None)` existe. A declaração termina na v5, com horizonte 2026-11. A v6 precisa da constante proposta no anexo. `app/ponto/services/cartorio.py:161-164,284-303`.
- O universo finito recomendado abrange competências históricas e futuras representadas no acervo, incluindo a corrente. Ausências indefinidas são avaliadas até esse limite explícito, pois a autoridade aceita qualquer fim de janela. `app/ponto/turnos.py:2922-2938`. Competências futuras além do recorte [nao verificado].
- A contagem de células por competência entregue usa `CelulaDia.colaborador_id`, `data` e a empresa do colaborador, carregados em lote. `app/escala/models.py:1839-1847`, `app/colaboradores/models.py:321`.

## 19/12 12:04 · sessao c286cf91bdfc · - · - · origem=Ronald (tmux)

- `versao_para(data, empresa=None)` existe e consulta exclusivamente a versão declarada aplicável à competência. A v6 ainda está ausente, e a v5 tem o mesmo horizonte previsto, `2026-11`. `app/ponto/services/cartorio.py:161-164,284-303`.
- A sonda pode declarar `HORIZONTE_V6 = '2026-11'`, confirmar a igualdade com o horizonte da v5 e usar o retorno real de `versao_para(fim, empresa) >= 5`, sem alterar a declaração. A equivalência depende da declaração conferida neste hash. `app/ponto/services/cartorio.py:161-164,302-303`.
- A data final de `janela_fechamento` pertence à própria competência e respeita o corte da empresa. `app/ponto/janelas.py:22-44,66-76`.
- Contar todas as `CelulaDia` das empresas e janelas entregues alcançadas, inclusive competências com zero células, usando `colaborador__empresa_id`, `data` e colaboradores distintos. `app/escala/models.py:1839-1843`, `app/colaboradores/models.py:321`.
- Quantidade efetivamente sujeita à relavra [nao verificado]. O horizonte define o alcance potencial, e existem guardas adicionais. `app/ponto/services/cartorio.py:1310-1324,1658-1673`.

## 19/12 12:04 · sessao 383a01663bf7 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: baixar o selo compartilhado e Code executar RED, mutantes e suite | onde: app/core/tests/test_medida_turno_do_par.py:131

## 1. Cura construída

- **D1/D3:** o coletor seleciona as PKs pelo dia atribuído por `dia_das_batidas`, incluindo marcas vivas sem turno reclamante. `app/ponto/propositor.py:360-364`
- **D2:** a carga usa `batidas_apuraveis`, limitada às PKs selecionadas pelo juiz. `app/ponto/propositor.py:368`
- **D4:** a conversão reutiliza `hora_no_eixo`, preservando o deslocamento desde a meia-noite do dia julgado. `app/ponto/propositor.py:365-374`
- **D6:** uma chamada ao mapa por julgamento, com carga das marcas em lote. `app/ponto/propositor.py:361,368`

Fundamento: L-025 e L-085. Perguntas de lei: **0**. Juízes novos: **0**. `app/docs/LEIS.md:76,119`

## 2. RED e controles

Executei isoladamente o juiz posicional puro, antes da cura, com as marcas que cada coletor entregaria. Os testes ORM estão escritos com relógio congelado. Sua execução permanece **[nao verificado]**. [nao verificado]

| Caso | Régua na base | Régua pela regra | Teste | [nao verificado]
|---|---:|---:|---|
| a. Saída do plantão anterior | False | True | RED, linha 80 |
| b. Saída realmente ausente | False | False | Controle, linha 91 |
| c. Tipos trocados | True | True | Controle, linha 99 |
| d. Saída retratada | True | False | RED, linha 106 |
| e. Marca sem reclamante | True | True | Controle, linha 118 |
| f. Saída às 00:10 | False | True | RED, linha 128 |
| g. Próprio dia seguinte completo | False | True | RED, linha 135 |

Fonte dos casos: [test_propositor_dia_do_juiz.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-115540/app/ponto/tests/test_propositor_dia_do_juiz.py:80).

**Motivos dos REDs previstos na base**

- a e g recebem três marcas para dois marcos de uma jornada curta. A régua recusa a completude. `app/ponto/propositor.py:307-309`
- d inclui a saída retratada na consulta crua. `app/ponto/propositor.py:362` (base).
- f perde a saída de D+1 no recorte civil e fica com o marco S faltante. `app/ponto/propositor.py:364` (base).

**Conta de f:** `24:10 = 1450 min`. O marco `23:00 = 1380 min`. Desvio de **70 minutos**, dentro da tolerância de 240 minutos. A execução isolada de `atribuir_global` devolveu deslocamentos `{0: 0, 1: 70}`. `app/ponto/propositor.py:78,128-180`

**Contra-exemplo adicional:** par 09:00–13:00 completo, acrescido de uma marca viva às 15:00, pendente de DP e sem turno reclamante. A régua recusa as três marcas. Ao descartar a sobra, declara o dia completo. O controle ORM está escrito em `app/ponto/tests/test_propositor_dia_do_juiz.py:144`. Sua execução é [nao verificado].

Também conferi isoladamente que uma marca às 23:59 de D−1 produz `-1:59`, recusado por `_tem_hora`. `app/ponto/propositor.py:24-31,83-91,370-373`

## 3. Catracas

Censo AST executado antes e depois, empregando os instrumentos existentes.

| Medida | Antes | Depois |
|---|---:|---:|
| Registro J | 30 | 29 |
| Registro P | 83 | 82 |
| Registro E | 55 | 55 |
| Total do registro | 168 | 166 |
| B1 | 44 | 43 |
| B2 | 165 | 164 |
| Derivações do dia | 47 | 46 |
| Ocorrências | 99 | 98 |

Fontes: `app/ponto/tests/test_contract_no_batida_date.py:387-433`, `app/core/medida_turno_do_par.py:335-447`.

O detector do contrato devolveu listas vazias de sítios novos e registros obsoletos. `app/ponto/tests/test_contract_no_batida_date.py:413-433`

**Baixa pendente no selo em voo**, pelos endereços da cópia:

- Linha 131, `derivacoes_de_dia`: 47 → 46.
- Linha 132, B1: 44 → 43.
- Linha 229, retirar a identidade de `dia_posicional_completo`.
- Linha 287, retirar sua ocorrência registrada.

`app/core/tests/test_medida_turno_do_par.py:131-132,229,287`

## 4. Diff

### Propositor

```diff
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -345,7 +345,7 @@
     (pura nao-confiavel) — sempre conservador."""
     import datetime as _dtp
     from django.utils import timezone as _tzp
-    from ponto.models import Batida
+    from ponto.turnos import batidas_apuraveis, dia_das_batidas
     from escala.servico_jornada import escala_vigente
@@ -357,11 +357,21 @@
     if hii and hfi:
         slots += [('S', hii.strftime('%H:%M')), ('E', hfi.strftime('%H:%M'))]
     slots.append(('S', hf.strftime('%H:%M')))
-    viz = (dia - _dtp.timedelta(days=1), dia, dia + _dtp.timedelta(days=1))
-    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
-              for b in Batida.objects.filter(
-                  colaborador=colab, timestamp__date__in=viz).order_by('timestamp')
-              if _tzp.localdate(b.timestamp) == dia]
+    um_dia = _dtp.timedelta(days=1)
+    dias = dia_das_batidas(colab, dia - um_dia, dia + um_dia)
+    # L-085: a janela de PKs do juiz inclui as marcas sem turno reclamante
+    # e todas as marcas dos turnos apresentados, inclusive alem do pad civil.
+    pks = [pk for pk, dia_da_batida in dias.items() if dia_da_batida == dia]
+    meia_noite = _dtp.datetime.combine(dia, _dtp.time.min)
+    marcas = []
+    # L-025: universo apuravel, ja ordenado por timestamp.
+    for b in batidas_apuraveis(colab).filter(pk__in=pks):
+        local = _tzp.localtime(b.timestamp)
+        deslocamento_dias = (local.replace(tzinfo=None) - meia_noite).days
+        hora = hora_no_eixo(local.strftime('%H:%M'), deslocamento_dias)
+        if not _tem_hora(hora):
+            return False  # instante fora do eixo representavel pela regua
+        marcas.append(hora)
     if not marcas:
         return False
     r = primeiro_furo_posicional(slots, marcas)
```

### Contrato

```diff
--- a/app/ponto/tests/test_contract_no_batida_date.py
+++ b/app/ponto/tests/test_contract_no_batida_date.py
@@ -312,4 +312,0 @@
-@ ponto/propositor.py | ponto
-P | dia_posicional_completo | 1 | timestamp__date__in=viz | Borda civil das marcas que alimentam a posição no turno.
-J | dia_posicional_completo | 1 | _tzp.localdate(b.timestamp) | O calendário seleciona marcas para o teste de completude posicional. [nao verificado]
-
```

### Testes novos [nao verificado]

Adição integral de 159 linhas em [app/ponto/tests/test_propositor_dia_do_juiz.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-115540/app/ponto/tests/test_propositor_dia_do_juiz.py:1).

O arquivo contém as sete respostas da regra, os casos ORM correspondentes, o contra-exemplo da sobra viva e o controle de cadastro noturno. `app/ponto/tests/test_propositor_dia_do_juiz.py:1-159`

## 5. Mutantes para o Code

Os quatro mutantes abaixo estão especificados para aplicação individual. Execução e morte dos mutantes **[nao verificado]**.

**D1 — restaurar o recorte civil.** Deve morrer em a e g. `app/ponto/propositor.py:368`

```diff
-    for b in batidas_apuraveis(colab).filter(pk__in=pks):
+    for b in batidas_apuraveis(colab).filter(timestamp__date=dia):
```

**D2 — restaurar o universo cru.** Deve morrer em d. O mapa também exclui a retratada, portanto o teste observa a chamada real a `batidas_apuraveis` com `wraps`, preservando sua execução ORM. A mutação elimina essa chamada do coletor. `app/ponto/tests/test_propositor_dia_do_juiz.py:106-116`

```diff
-    for b in batidas_apuraveis(colab).filter(pk__in=pks):
+    from ponto.models import Batida
+    for b in Batida.objects.filter(
+            colaborador=colab, pk__in=pks).order_by('timestamp'):
```

**D3 — descartar marcas sem turno reclamante.** Deve morrer em e e no contra-exemplo da sobra viva. `app/ponto/tests/test_propositor_dia_do_juiz.py:118,144`

```diff
-    pks = [pk for pk, dia_da_batida in dias.items() if dia_da_batida == dia]
+    from ponto.turnos import batidas_do_dia_turno
+    reclamadas = {b.pk for b in batidas_do_dia_turno(colab, dia)}
+    pks = [pk for pk, dia_da_batida in dias.items()
+           if dia_da_batida == dia and pk in reclamadas]
```

**D4 — perder o deslocamento do dia.** Deve morrer em f. `app/ponto/tests/test_propositor_dia_do_juiz.py:128`

```diff
-        hora = hora_no_eixo(local.strftime('%H:%M'), deslocamento_dias)
+        hora = local.strftime('%H:%M')
```

## 6. Quem mais lê

| Leitor | Endereço |
|---|---|
| Juiz da completude | `app/ponto/propositor.py:277` |
| Veto posicional dos turnos abertos | `app/chamados/reconciliador.py:113-115` |
| Turno do chamado e premissa booleana | `app/chamados/reconciliador.py:119,142,160,171` |
| Premissa da cobrança | `app/chamados/reconciliador.py:290` |
| Emissor, desempate pelo turno | `app/chamados/services/disputa_emissao.py:102,140` |
| Consumidor da decisão de retratar | `app/chamados/reconciliador.py:1796-1808` |

Impacto quantitativo em produção [nao verificado].

## 7. Estado da entrega

Os três arquivos autorizados foram escritos. A sintaxe AST dos três foi conferida. `app/ponto/propositor.py:341`, `app/ponto/tests/test_propositor_dia_do_juiz.py:1`, `app/ponto/tests/test_contract_no_batida_date.py:312`

HEAD, suite Django, RED ORM e execução dos mutantes [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

`LEI-AKITA: origem=app/ponto/propositor.py::dia_posicional_completo, testemunha=ponto/turnos.py::dia_das_batidas, RED=app/ponto/tests/test_propositor_dia_do_juiz.py, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico`

## 19/12 12:04 · sessao 1032179eb15a · - · - · origem=Ronald (tmux)

- `dias_da_ausencia(tipo, data, data_fim, ini, fim)` retorna as datas ocupadas no intervalo inclusivo. Pode receber o recorte completo e alimentar várias competências. `app/ponto/turnos.py:2922-2936`.
- `cobre_parte_do_dia(a, parciais=None)` aceita o conjunto de códigos parciais carregado em lote. `app/ponto/turnos.py:2673-2690`.
- Os estados cadastrados são `aguardando_documento`, `aguardando_decisao`, `aprovada` e `rejeitada`. `app/ponto/models.py:706-709`.
- O conjunto de tipos com fim indeterminado utiliza catálogo vivo com cache de 60 segundos, inclusive durante as chamadas de `dias_da_ausencia`. `app/ponto/models.py:694`, `app/ponto/catalogo/ausencias.py:267-281,393-433,464`.
- Os resultados de produção permanecem [nao verificado].

## 19/12 12:01 · sessao 463e5d165865 · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: vermelho | leis 0 | proximo: sondar acervo e construir a8 a partir da MAIN | onde: app/escala/utils.py:1309

## 1. D2 — A trava exclusiva no cadastro é insuficiente

Há três caminhos para uma lavra inválida.

| Caminho | Consequência |
|---|---|
| Cadastro recém-criado em outro processo, enquanto o cron conserva o catálogo anterior por 60 segundos | `ausencia_efeito=None`, mesmo com cadastro e ausência válidos. `app/ponto/catalogo/ausencias.py:257-295`, `app/escala/utils.py:1312` |
| Inativação de tipo ainda sem referências, concorrente com o lançamento de ausência | A validação do lançamento pode passar antes da inativação, e o INSERT ocorrer depois. `app/ponto/services/ausencia.py:417-485,706,1998` |
| Falha de consulta ao catálogo vivo | O catálogo congelado pode voltar a fornecer SUPRIME parcial para `atraso` e `saida_antecipada`. `app/ponto/catalogo/ausencias.py:90-91,240-281` |

**O primeiro contraexemplo tem produtor de produção demonstrado.** O código `declaracao_acompanhante_sem_ab` já tem faixa declarada. O DP pode cadastrá-lo, lançar a ausência e outro processo julgá-la pelo cron `--apply`, ainda com a fotografia anterior do catálogo. A atribuição de `None` à grade chega à ata v6. `app/ponto/precedencia.py:64`, `app/ponto/views_tipos_ausencia.py:94`, `app/ponto/views.py:2637`, `app/config/crons.py:671`, `app/ponto/services/cartorio.py:814-815`.

Sua ocorrência efetiva em produção é [nao verificado].

### Contrato fechado da origem

1. **Cadastro.** `gravar_tipo_ausencia` valida o estado resultante, dentro da transação e sob `select_for_update` da linha existente de `TipoAusencia`. Recusa efeito fora das três escolhas, SUPRIME com `parcial=True`, inativação de tipo referenciado e retirada da flag parcial quando houver uso efetivamente parcial. A consulta de referências inclui todos os estados, inclusive rejeitados reversíveis. A resposta usa `AusenciaInvalida` e o aviso existente da tela. `app/ponto/services/ausencia.py:97-111,1495-1554,1987-2000`, `app/ponto/views_tipos_ausencia.py:63-66`.

2. **Admissão da ausência.** `criar_ausencia` e `editar_ausencia_registro` validam o tipo ativo pela mesma linha bloqueada, dentro da transação que persiste o registro. Aplicam a mesma validação da combinação efeito/parcial e a aceitação de minutos. A guarda antecipada baseada em cache deixa de ser a validação definitiva. Isso fecha a corrida entre a contagem de referências e o INSERT sem adquirir trava do julgamento. `app/ponto/services/ausencia.py:417-485,706,775-817`.

3. **Fotografia da grade.** `_marcar_ausencias` seleciona primeiro a cobertura aprovada e depois consulta uma única fotografia fresca do cadastro. Dessa fotografia saem efeito, rótulo e conjunto de parciais entregue a `cobre_parte_do_dia`. A seleção da cobertura já é independente da flag parcial. `app/ponto/turnos.py:2887-2918`, `app/escala/utils.py:1309-1335`.

4. **Catálogo.** Reutilizar `_do_banco` e `vigente` com modo de leitura fresca, sem cache nem substituição pelo catálogo congelado, para a fotografia da grade. Consulta vazia responde vazia. Erro de banco conserva seu tratamento como erro de infraestrutura. Os consumidores herdados conservam o modo atual de leitura. `app/ponto/catalogo/ausencias.py:240-295`.

A definição de uso efetivamente parcial já existe. É a combinação de tipo habilitado, ausência de um dia ou sem fim e `0 < minutos < 480`. É essa autoridade que protege a retirada da flag, inclusive quando a edição tenta desligá-la e selecionar SUPRIME no mesmo POST. `app/ponto/turnos.py:2656-2690`.

**Prova da suficiência:** com cadastro e admissão serializados pela mesma linha, a inativação precede o lançamento e este é recusado, ou o lançamento precede a inativação e esta encontra a referência. A fotografia posterior à seleção da cobertura resolve o código recém-cadastrado e evita combinar duas versões das flags. São extensões das autoridades existentes. `app/ponto/services/ausencia.py:97-111,706,817,1987-2000`, `app/ponto/turnos.py:2887-2918`.

Resta a condição de acervo descrita na seção 6.

## 2. Diff definitivo da a8 contra a MAIN

### Produção

| Arquivo::função | Contrato |
|---|---|
| `app/ponto/services/ausencia.py::gravar_tipo_ausencia` | Trava e valida o cadastro resultante antes de persistir. `:1987-2000` |
| `app/ponto/services/ausencia.py::criar_ausencia` | Valida o tipo ativo sob a trava da linha de cadastro antes de inserir. `:357,475-485,706` |
| `app/ponto/services/ausencia.py::editar_ausencia_registro` | Aplica a mesma validação antes de trocar tipo ou minutos do registro. `:767-817` |
| `app/ponto/views_tipos_ausencia.py::salvar_tipo_ausencia` | Converte a recusa do escritor em aviso simples pela resposta existente. `:57-96` |
| `app/ponto/catalogo/ausencias.py::_do_banco` | Permite leitura direta que propaga a falha de consulta. `:240-254` |
| `app/ponto/catalogo/ausencias.py::vigente` | Oferece fotografia fresca sem substituição pelo catálogo congelado para a grade. `:267-281` |
| `app/escala/utils.py::_marcar_ausencias` | Alimenta efeito e parcialidade pela mesma fotografia viva após selecionar a cobertura. `:1274,1309-1353` |
| `app/ponto/services/cartorio.py::REGRA_VERSOES` | Declara v6 com horizonte 2026-11. `:161-165` |
| `app/ponto/services/cartorio.py::impressao_insumos` | Inclui o efeito no hash a partir da v6. `:504-506,592-593` |
| `app/ponto/services/cartorio.py::ata_do_dia` | Transporta o efeito para a ata quando a versão habilita esse insumo. `:770,814-815` |
| `app/ponto/services/cartorio.py::_julgar_colab_corpo` | Conserva o percurso da MAIN e acrescenta somente o efeito à ata e à impressão nos dois ramos. `:1523,1534,1678,1744-1748` |
| `app/escala/services/leitor_celula.py::grade_da_celula` | Transporta o efeito lavrado para os leitores. `:566-567` |
| `app/ponto/services/dia_pago.py::por_dia_da_grade` | Deriva os três mapas pela ata, preservando a interpretação legada sem chave de efeito. `:399-444` |
| `app/ponto/services/dia_pago.py::previsto_zero_lavrado` | Exige prova positiva de zero em todo o recorte pela autoridade triestado. `:447-493` |
| `app/ponto/services/fechamento.py::recalcular_fechamento_mes` | Materializa os três mapas, dias previstos e incertos no mensal e no DiaPago. `:1323-1349,1463-1464,1523-1524` |
| `app/folha/causas.py::_afastado` | Reconhece jornada positiva suprimida e denominador exigível zerado na grade. `:28-38` |
| `app/folha/causas.py::_classificar_legado` e `_classificar_com_parcial` | Incorporam a causa afastado, preservando a precedência das órfãs. `:81-91,163-165` |
| `app/folha/export.py::prontidao` | Lê a fotografia ou os três mapas comuns, com precedência da rescisão. `:1241-1254,1265-1284` |
| `app/folha/retrato_folha.py::TIPO_POR_CAUSA` | Associa afastado à categoria existente. `:296` |
| `app/relatorios/cartao_pela_celula.py::_totais_da_lavratura`, `_rubricas_da_lavratura`, `folha_manda` | Entregam competência e recorte à prova do zero antes de publicar previsto zerado. `:143-167,338-342` |
| `app/templates/ponto/_fech_linha.html` | Exibe afastado na prontidão e na causa. `:6,37` |

A validação comum da combinação efeito/parcial deve permanecer no serviço de ausência e ser compartilhada pelos três escritores. `CLAUDE.md:11-27`.

### O que sai da a7

- `_erro_de_efeito`, `_recusar_efeito`, `_celulas_a_conferir`, `chain`, `_pulo_nb`, `_pulo_normal`, `_contar_pulo` e a publicação temporária exclusiva da conferência. Restaurar as guardas e contadores da MAIN. `app/ponto/services/cartorio.py:1323-1333,1429-1463,1481-1549,1653-1755,1830-1847`.
- `EfeitoAusenciaRecusado` e o tratamento em `julgar_celula`. `app/ponto/services/cartorio.py:1280,2593-2599`.
- Os acréscimos em `processar_cartorio::Command.handle`, `vigia_de_hora::rodar`, `furos_sem_cobranca::cobrar` e `chamados/services/cobrar_dia::cobrar_dia`. Esses arquivos voltam integralmente à MAIN. `app/ponto/management/commands/processar_cartorio.py:39,80-85`, `app/ponto/services/vigia_de_hora.py:142,185-195`, `app/ponto/services/furos_sem_cobranca.py:123-136`, `app/chamados/services/cobrar_dia.py:42-46`.

### Testes no diff contra a MAIN [nao verificado]

| Arquivo | Contrato |
|---|---|
| `app/ponto/tests/test_abono_le_catalogo.py` | Preservar relavra, idempotência, horizonte, aprovação, mensal e SUPRIME batido. Substituir `_provar_inativacao_recusa` e a prova de SUPRIME parcial pela recusa no POST de cadastro. `:102-168,172-215,217-311` |
| `app/ponto/tests/test_abono_a4_portas.py` | Preservar transição, entrega, 09 guardada e ausência de reabertura de cobrança. Reescrever provas de entregue sem par e completar status com cadastro válido. Acrescentar concorrência e POST Plano de Folgas. `:52-129,131,185-274` |
| `app/folha/tests/test_abono_le_catalogo.py` | Preservar a matriz D7, igualdade foto/vivo, causa e rótulos. `:56-144` |
| `app/relatorios/tests/test_lavratura_parcial.py` | Preservar as provas da lavratura e substituir o mock de desconhecido por escala e célula reais. `:140-237` |
| `app/ponto/tests/test_c7_razao_sobra_sem_banco.py` | Conservar o ajuste para v6. `:160-167` |
| `app/ponto/tests/test_o219_versao_da_regra.py` | Conservar a declaração v6. `:79-82` |
| `app/ponto/tests/test_os6_lastro_sem_banco.py` | Conservar o insumo `incluir_efeito` da função extraída. `:48` |
| `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py` | Conservar o mutante que cega os dois insumos da cobertura. `:177` |
| `app/ponto/tests/test_x1_folga_sem_adesao.py` | Conservar o efeito como insumo da impressão. `:135,148` |

Apagar as provas exclusivas da recusa tardia em `test_abono_a4_portas.py:149,275,310`, `app/chamados/tests/test_cobrar_dia.py:112-138`, `app/ponto/tests/test_vigia_de_hora.py:132-179` e o stub correspondente em `app/ponto/tests/test_e4b_c5_sem_banco.py:1261-1266`. Destino pela L-111. `app/docs/LEIS.md:139`.

## 3. CENSO FECHADO

Escopo do censo estático: consumidores diretos do efeito, da parcialidade, do catálogo vivo, dos três mapas e da autoridade numérica que a a8 deixará de usar na prova do zero. Os sítios de produção, projeção e persistência estão referenciados pelas linhas da cópia fornecida.

leitores:

- app/ponto/catalogo/ausencias.py:250 (cadastro → catálogo vivo)
- app/ponto/catalogo/ausencias.py:285 (códigos válidos)
- app/ponto/catalogo/ausencias.py:294 (efeito)
- app/ponto/catalogo/ausencias.py:299 (rótulo)
- app/ponto/catalogo/ausencias.py:304 (choices)
- app/ponto/catalogo/ausencias.py:309 (tipos que abonam)
- app/ponto/catalogo/ausencias.py:315 (choices agrupadas)
- app/ponto/catalogo/ausencias.py:327 (tipos que bloqueiam)
- app/ponto/catalogo/ausencias.py:332 (tipos que descontam)
- app/ponto/catalogo/ausencias.py:357 (tipos parciais)
- app/ponto/catalogo/ausencias.py:385 (tipos médicos)
- app/ponto/catalogo/ausencias.py:426 (flag viva)
- app/ponto/catalogo/ausencias.py:433 (tipos em aberto)
- app/ponto/catalogo/ausencias.py:457 (conjunto vivo)
- app/ponto/catalogo/ausencias.py:192 (fim do tipo)
- app/chamados/services/declaracao_texto.py:180 (catálogo)
- app/ponto/services/atestados_lote.py:28 (catálogo)
- app/ponto/models.py:626 (efeito do tipo)
- app/ponto/models.py:630 (efeito do tipo)
- app/ponto/models.py:857 (efeito da ausência)
- app/ponto/status_dia.py:325 (efeito para o status)
- app/ponto/services/ausencia.py:270 (efeito na validação)
- app/ponto/services/ausencia.py:436 (parcialidade no lançamento)
- app/ponto/services/ausencia.py:786 (parcialidade na edição)
- app/ponto/services/ausencia.py:916 (efeito)
- app/ponto/services/dia_decidido.py:527 (efeito)
- app/ponto/services/efeito_ausencia.py:38 (parcialidade)
- app/ponto/services/efeito_ausencia.py:58 (efeito)
- app/ponto/services/credito_parcial.py:27 (parcialidade)
- app/ponto/services/vigia_ausencia_veredito.py:49 (parcialidade)
- app/ponto/services/vigia_ausencia.py:132 (tipos reconhecidos)
- app/ponto/services/vigia_ausencia.py:181 (divergência do catálogo)
- app/ponto/services/fechamento.py:934 (efeito da ausência)
- app/colaboradores/services/calendario.py:792 (efeito no calendário)
- app/ponto/turnos.py:2687 (juiz da parcialidade)
- app/ponto/turnos.py:2819 (alimentação da parcialidade)
- app/ponto/turnos.py:2824 (efeito da ausência)
- app/chamados/services/materializacao.py:86 (cobertura integral)
- app/api/views.py:1855 (parcialidade na API)
- app/ponto/views.py:2182 (parcialidade na tela)
- app/ponto/views.py:2409 (parcialidade na tela)
- app/ponto/views.py:2609 (parcialidade na resposta)
- app/ponto/views.py:2668 (parcialidade na resposta)
- app/ponto/views.py:2670 (parcialidade na resposta)
- app/ponto/views.py:2695 (parcialidade na resposta)
- app/ponto/views.py:2699 (parcialidade na tela)
- app/ponto/views.py:2795 (parcialidade na resposta)
- app/ponto/views.py:2799 (parcialidade na tela)
- app/ponto/views_tipos_ausencia.py:34 (efeito no cadastro)
- app/escala/utils.py:1309 (parcialidade candidata)
- app/escala/utils.py:1312 (efeito candidato)
- app/ponto/management/commands/ausencias_sem_efeito_na_celula.py:39 (diagnóstico de parcialidade)
- app/ponto/management/commands/ausencias_sem_efeito_na_celula.py:51 (diagnóstico de efeito)
- app/ponto/services/cartorio.py:592 (efeito na impressão)
- app/ponto/services/cartorio.py:814 (efeito na ata)
- app/ponto/services/cartorio.py:1433 (recusa que sai)
- app/ponto/services/cartorio.py:1534 (impressão NB)
- app/ponto/services/cartorio.py:1678 (impressão normal)
- app/escala/services/leitor_celula.py:566 (ata lavrada)
- app/ponto/services/dia_pago.py:430 (efeito lavrado)
- app/ponto/services/dia_pago.py:477 (mapas para prova do zero)
- app/ponto/services/dia_pago.py:553 (mapas para retrato)
- app/folha/causas.py:33 (SUPRIME com jornada positiva)
- app/folha/causas.py:37 (mapas para causa)
- app/folha/export.py:1272 (mapas para prontidão)
- app/folha/porta_export.py:145 (mapas para conferência)
- app/ponto/services/fechamento.py:1323 (mapas do mensal)
- app/relatorios/cartao_pela_celula.py:166 (prova do zero)
- app/ponto/services/espelho.py:1367 (projeção da lavratura)
- app/relatorios/pdf_espelho.py:240 (cartão parcial)
- app/escala/regua_defesa.py:357 (previsto numérico)
- app/escala/services/previsto_cego.py:111 (previsto numérico)
- app/escala/services/leitor_celula.py:539 (previsto numérico)
- app/escala/folgas.py:744 (previsto numérico)
- app/ponto/calculador/periodo.py:515 (previsto numérico)
- app/ponto/calculador/alimentacao.py:604 (previsto numérico)
- app/ponto/models.py:900 (previsto numérico)
- app/ponto/services/espelho.py:1214 (previsto numérico)
- app/ponto/services/espelho.py:1341 (previsto numérico)
- app/ponto/motor_calculo_v2.py:1425 (previsto numérico)
- app/folha/export.py:1070 (previsto numérico)
- app/folha/porta_export.py:589 (previsto numérico)
- app/ponto/management/commands/diff_calculador.py:515 (diagnóstico numérico)
- app/ponto/management/commands/e6_piso_autopsia.py:124 (diagnóstico numérico)
- app/ponto/services/dia_pago.py:492 (prova numérica da a7 que sai)

escritores:

- app/ponto/services/ausencia.py:1998 (edição operacional do tipo)
- app/ponto/services/ausencia.py:2000 (criação operacional do tipo)
- app/ponto/services/ausencia.py:706 (inserção da ausência)
- app/ponto/services/ausencia.py:817 (edição da ausência)
- app/ponto/models.py:1281 (invalidação local do cache)
- app/ponto/migrations/0052_seed_tipoausencia.py:33 (semeadura histórica)
- app/ponto/migrations/0052_seed_tipoausencia.py:42 (reversão histórica)
- app/ponto/migrations/0062_fim_dos_17_tipos.py:51 (alteração histórica)
- app/ponto/migrations/0062_fim_dos_17_tipos.py:54 (alteração histórica)
- app/ponto/migrations/0062_fim_dos_17_tipos.py:62 (alteração histórica)
- app/ponto/migrations/0063_atestado_aceita_horas.py:20 (flag histórica)
- app/ponto/migrations/0063_atestado_aceita_horas.py:24 (reversão histórica)
- app/escala/utils.py:1335 (efeito na grade candidata)
- app/escala/utils.py:1353 (cobertura parcial candidata)
- app/ponto/services/cartorio.py:815 (efeito na ata)
- app/ponto/services/cartorio.py:593 (efeito na impressão)
- app/ponto/services/cartorio.py:1587 (lavra NB)
- app/ponto/services/cartorio.py:2276 (lavra normal)
- app/ponto/portas/celula.py:1698 (ata com veredito humano)
- app/ponto/portas/celula.py:1725 (ata com veredito ordinário)
- app/ponto/portas/celula.py:1829 (impressão persistida)
- app/ponto/portas/celula.py:1835 (persistência da lavra)
- app/escala/services/leitor_celula.py:567 (projeção da ata)
- app/ponto/services/fechamento.py:1324 (abono mensal)
- app/ponto/services/fechamento.py:1326 (realizado mensal)
- app/ponto/services/fechamento.py:1342 (causa mensal)
- app/ponto/services/fechamento.py:1345 (previsto mensal)
- app/ponto/services/fechamento.py:1387 (persistência mensal)
- app/ponto/services/fechamento.py:1463 (alimentação do DiaPago)
- app/ponto/services/fechamento.py:1523 (alimentação do DiaPago)
- app/ponto/services/dia_pago.py:319 (lavratura diária)
- app/ponto/services/dia_pago.py:394 (lavratura)
- app/ponto/services/dia_pago.py:565 (retrato diário)
- app/ponto/services/dia_pago.py:627 (retrato mensal)

A porta operacional do cadastro continua sendo uma, com dois sítios de persistência. `app/core/portas.py:492`, `app/ponto/services/ausencia.py:1998-2000`.

### Alcance das portas de ausência

A admissão pelo DP, pelo colaborador web, pela API, por férias e pelos produtores internos converge no escritor canônico. A edição de registro converge no segundo sítio da mesma família. Isso justifica fechar a concorrência nesses serviços. `app/ponto/views.py:2637,2772,3053`, `app/api/views.py:1792`, `app/ponto/services/ausencia.py:762,1615-1620`, `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/checar_ausencia.py:46`.

## 4. REDs pelas portas de produção

**R1 — POST criar/editar tipo.**

- Criar SUPRIME parcial → aviso, zero tipos criados.
- Inativar tipo utilizado, inclusive pendente ou rejeitado reversível → aviso, tipo conservado.
- Trocar DESCONTA parcial para SUPRIME desligando `parcial` no mesmo POST, com uso de 60 minutos → aviso, ata e ausência conservadas.
- Controle positivo, alteração válida DESCONTA integral → SUPRIME integral → gravação permitida e relavra pela impressão.

`app/ponto/views_tipos_ausencia.py:57-96`, `app/ponto/services/ausencia.py:1495-1554,1987-2000`, `app/ponto/tests/test_abono_le_catalogo.py:133-215`.

**R2 — POST de ausência concorrente com edição do tipo, seguido do lote real.**

Em duas transações, testar as duas ordens de aquisição da linha do cadastro. Se a ausência ganha primeiro, a inativação é recusada. Se a inativação ganha primeiro, o lançamento é recusado. Repetir com edição de ausência existente. `app/ponto/services/ausencia.py:475-485,706,812-817,1998`.

Aquecer o catálogo do processo julgador antes de um código novo nascer no outro processo. Cadastrar ABONA, lançar ausência integral aprovada e rodar `processar_cartorio --apply`. Para plantão de 660 minutos sem batida, exigir ata ABONA e previsto/abono 660/660. Após edição válida para SUPRIME, exigir 0/0. `app/ponto/services/dia_pago.py:427-443`, `app/ponto/management/commands/processar_cartorio.py:70`, `app/config/crons.py:671`.

**R3 — POST Plano de Folgas.**

Após a tentativa recusada de inativação, retirar pela tela uma folga sobre ausência ABONA integral. Exigir sucesso da operação, folga retirada, relavra válida e previsto/abono 660/660. Exercitar as duas entradas da tela. `app/escala/urls.py:9-10`, `app/escala/views_plano_folgas.py:135,182,245-254`, `app/escala/folgas.py:393-409`, `app/ponto/portas/celula.py:547-563`.

**R4 — Cartão parcial pela porta real.**

| Caso | Resposta exigida |
|---|---|
| SUPRIME lavrado, 240 minutos trabalhados | Previsto 0 h, trabalhadas 4 h, saldo +4 h |
| SUPRIME e plantão de 660 minutos sem DiaPago | Projeção `None`, resumo conserva 11 h |
| SUPRIME e folga conhecida sem DiaPago | Projeção `0.0` |
| SUPRIME e 12x36 sem âncora nem foto | Projeção `None` |
| SUPRIME e `CelulaDia.trabalha=None` | Projeção `None` |
| Linha diária sem ata ou ata legada | Projeção `None` |

[truncado em 20000 de 26896 caracteres]

## 19/12 11:56 · sessao 4ba9285d5104 · - · - · origem=Ronald (tmux)

**Contrato do diff de produção contra a MAIN**

- `app/ponto/services/cartorio.py::impressao_insumos`, `ata_do_dia`, `_julgar_colab_corpo` e `REGRA_VERSOES` conservam somente o transporte e a impressão do efeito a partir da v6, nos dois ramos. Restaurar laços, guardas, contadores e ordem da MAIN. `cartorio.py:165,592-593,770,814-815,1523,1534,1678,1744-1748`.
- `app/ponto/services/fechamento.py::recalcular_fechamento_mes` materializa os três mapas, dias previstos e incertos pelo derivador comum. `fechamento.py:1323-1326,1342-1349,1463-1464,1523-1524`.
- `app/folha/causas.py::_afastado`, `_classificar_legado`, `_classificar_com_parcial` classificam afastamento perante SUPRIME de jornada positiva com denominador zerado, preservando precedência de órfãs. `causas.py:28-38,81-91,163-165`.
- `app/folha/export.py::prontidao` lê a foto gravada ou os mesmos mapas usados pelo mensal, com rescisão prioritária e afastamento de denominador zero. `export.py:1243-1254,1265-1284`.
- `app/folha/retrato_folha.py:296` mapeia afastado para `TIPO_SEM_CAUSA` e `app/templates/ponto/_fech_linha.html:6,37` mostra afastado.
- Restaurar `Command.handle` em `processar_cartorio.py:39,80-82`, `rodar` em `vigia_de_hora.py:142,185-195`, `cobrar` em `furos_sem_cobranca.py:123-136`, `cobrar_dia` em `chamados/services/cobrar_dia.py:42-46`, e `julgar_celula` em `cartorio.py:2596-2597`. Eliminar classe da recusa e todos os tratamentos especializados.

**Censo do efeito lavrado e mapas**

leitores:

- app/ponto/services/cartorio.py:592 (efeito na impressão)
- app/ponto/services/cartorio.py:814 (efeito da grade)
- app/ponto/services/cartorio.py:1534 (ata no ramo NB)
- app/ponto/services/cartorio.py:1678 (ata no ramo normal)
- app/escala/services/leitor_celula.py:566 (ata na grade)
- app/ponto/services/dia_pago.py:430 (efeito/legado)
- app/folha/causas.py:33 (SUPRIME com previsto positivo)
- app/folha/causas.py:37 (mapas para causa)
- app/folha/export.py:1272 (mapas para prontidão)
- app/folha/porta_export.py:145 (conferência)
- app/ponto/services/fechamento.py:1323 (mapas do mensal)
- app/ponto/services/dia_pago.py:477 (mapas para prova do zero)
- app/ponto/services/dia_pago.py:553 (mapas para retrato)
- app/relatorios/cartao_pela_celula.py:166 (prova do zero)

escritores:

- app/escala/utils.py:1335 (efeito na grade)
- app/ponto/services/cartorio.py:815 (efeito na ata)
- app/ponto/services/cartorio.py:593 (efeito na impressão)
- app/ponto/services/cartorio.py:1587 (lavra NB)
- app/ponto/services/cartorio.py:2276 (lavra normal)
- app/ponto/portas/celula.py:1698 (ata com veredito humano)
- app/ponto/portas/celula.py:1725 (ata com veredito ordinário)
- app/ponto/portas/celula.py:1829 (grava impressão)
- app/ponto/portas/celula.py:1835 (persiste lavra)
- app/escala/services/leitor_celula.py:567 (transporte ata → grade)
- app/ponto/services/fechamento.py:1324 (abono mensal)
- app/ponto/services/fechamento.py:1326 (real mensal)
- app/ponto/services/fechamento.py:1345 (previsto mensal)
- app/ponto/services/fechamento.py:1387 (persiste mensal)
- app/ponto/services/fechamento.py:1463 (entrega mapas ao DiaPago)
- app/ponto/services/fechamento.py:1523 (entrega mapas ao DiaPago)

**REDs**

- POST de cadastro, lançamento e edição intercalados com lote `processar_cartorio --apply`. Com ABONA integral e 660 previstos sem batida, exigir 660 previstos e 660 abonados. Após edição válida para SUPRIME, exigir 0/0. Tentativa de tornar inválido devolve aviso de cadastro. `app/ponto/tests/test_abono_le_catalogo.py:58-83,133-168`, `app/config/crons.py:671`.
- POST Plano de Folgas após tentativa recusada de inativação. Remover folga, exigir ato gravado, relavra, efeito válido e 660/660 para ABONA integral, ou 0/0 para SUPRIME. `app/escala/urls.py:9-10`, `app/escala/views_plano_folgas.py:245-254`, `app/escala/folgas.py:393-409`.
- Lote v5 → unidade v6 → lote v6, 1320/1320 → 660/660 → 0/0, segunda passada `carimbadas=0`, igualdade das atas e linhas. Guarda integral da 09 e chamada sem fato novo sem reabertura. `app/ponto/tests/test_abono_a4_portas.py:52-129,185-212`.
- Matriz da prontidão e igualdade com foto, abrangendo órfãs, folgas, falta literal, abono parcial, HE com cap diário e afastamento. `app/folha/tests/test_abono_le_catalogo.py:56-144`.

**Testes a remover ou adaptar** [nao verificado]

Remover provas exclusivas da recusa tardia. `app/chamados/tests/test_cobrar_dia.py:112`, `app/ponto/tests/test_vigia_de_hora.py:132`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1261-1266`, `app/ponto/tests/test_abono_a4_portas.py:149,275,310`.

Migrar provas à origem em `app/ponto/tests/test_abono_le_catalogo.py:172-215`. Preservar as guardas de entregue sem par e completar status com cadastro válido em `app/ponto/tests/test_abono_a4_portas.py:215,250`. Preservar ajustes de C7, O219, OS6, B5u e folga sem adesão. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167`, `test_o219_versao_da_regra.py:79-82`, `test_os6_lastro_sem_banco.py:48`, `test_selo_b5u_nunca_bateu_ve_ausencia.py:177`, `test_x1_folga_sem_adesao.py:135,148`. Catraca com declaração e tetos 24/1 preservados. `app/core/tests/test_tripwire_contagem_de_pendencia.py:134,145-146`.

Execução dos REDs e inteiras [nao verificado]. Nenhum arquivo escrito.

## 19/12 11:56 · sessao 7513bc5335d3 · - · - · origem=Ronald (tmux)

**D2 permanece vermelho com a trava exclusiva em `gravar_tipo_ausencia`.**

- `None` chega à grade quando um processo conserva fotografia anterior ao cadastro de um código que possui faixa declarada, enquanto outro cadastra e lança a ausência. `app/ponto/catalogo/ausencias.py:257-295`, `app/ponto/precedencia.py:64`, `app/ponto/views.py:2637`, `app/escala/utils.py:1312`.
- O lançamento pode aceitar um tipo inativado enquanto ainda não tinha referências, pelo cache ou pela concorrência entre validação e INSERT. `app/ponto/services/ausencia.py:419-436,475-485,706,1998`.
- O fallback congelado admite SUPRIME parcial para atraso e saída antecipada, inclusive quando a consulta ao banco lança exceção. `app/ponto/catalogo/ausencias.py:90-91,240-281`.

**Contrato da cura.** Serializar cadastro e admissão/edição de ausências com a trava ORM existente na linha de `TipoAusencia`, dentro da transação de persistência. Validar o cadastro e o uso pela leitura fresca sob essa trava. Na grade, selecionar primeiro a cobertura aprovada, depois consultar uma fotografia fresca do catálogo, sem fallback, e alimentar os dois juízes pela mesma fotografia. A seleção da cobertura ordena por data/pk e não depende de parcialidade. `app/ponto/services/ausencia.py:97-111,419-438,475-485,780-786,817,1987-2000`, `app/ponto/turnos.py:2887-2918`, `app/escala/utils.py:1309-1313`.

O escritor do cadastro impede SUPRIME com `parcial=True`, inativação de tipo utilizado e desligamento da flag quando existir ausência efetivamente parcial. A classificação exige tipo parcial, ausência de um dia ou sem fim e `0 < minutos < 480`. `app/ponto/turnos.py:2670-2690`. Incluir os rejeitados reversíveis na verificação. `app/ponto/services/ausencia.py:1495-1554`.

O cadastro legado ativo precisa ser saneado antes de liberar a relavra ou ter a entrada de novas ausências inválidas recusada até essa correção. A semente admite as duas configurações inválidas. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`. Situação atual em produção [nao verificado].

Censo completo das chamadas consultadas e dos escritores operacionais encaminhado ao agente principal.

## 19/12 11:54 · sessao 899b4327ec82 · - · - · origem=Ronald (tmux)

D4 fechado por leitura estática.

- Preservar a prova existente sobre todas as linhas diárias, exigindo ata SUPRIME, pelo derivador único. `app/ponto/services/dia_pago.py:459-479`.
- Nas datas sem linha, consultar `_fora(colab)(data, ata).fora_vinculo`. Se dentro do vínculo, selecionar `esc = vinculo_do_dia(colab.pk, data, escalas, celulas=celulas)` e exigir `esc.eh_dia_trabalho(data, celulas=celulas, folgas=folgas, feriados=feriados) is False`. `app/escala/services/leitor_celula.py:38-65`, `app/escala/alimentacao.py:240-298`, `app/escala/models.py:1216-1244`.
- Folga conhecida ou exclusão comprovada contribui para provar zero. Trabalho, fase desconhecida, escala ausente ou geradora inválida conservam a projeção `None`. Apenas a prova integral permite publicar `0.0`. `app/relatorios/cartao_pela_celula.py:162-167,194-204`.
- Reutilizar `feriados_do_colab` para alimentação completa, evitando consultas por data. `app/core/feriados.py:135-167`.

RED pela porta real `_coletar_dados_espelho(..., origem=ORIGEM_RESCISAO)`, verificando também `espelho_do_colab(...)['totais_da_folha']['horas_previstas']`. Plantão ausente da lavratura com 660 minutos mantém resumo de 11 horas. Fase desconhecida e célula `trabalha=None` mantêm projeção `None`. Folga conhecida permite zero. SUPRIME lavrado com 240 minutos trabalhados produz previsto 0, trabalhadas 4 e saldo +4 horas. `app/relatorios/pdf_espelho.py:240-247`, `app/ponto/services/espelho.py:1337-1372,1393`, `app/relatorios/tests/test_lavratura_parcial.py:140-237`.

Censo e referências adicionais enviados ao agente principal. Execução e ocorrência desses cenários em produção [nao verificado].

## 19/12 11:52 · sessao 3f6750de47bf · MOTOR-VIRA-FATIA-V4-1912-1150 · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval V4 e atualizar os contratos | onde: app/docs/RELATO.md:2, app/docs/CORTES.md:746,749-751

## DIVERGÊNCIAS

Nenhuma encontrada nos trechos alterados. A V4 corrige integralmente o alcance do portão exigido pelas três conferências. (`x_1_aval.txt:1-2`, `app/docs/RELATO.md:2-6`)

## 1. As cinco correções

| Correção pedida | Resultado | Prova |
|---|---|---|
| Dois pares de 29/11 | Entrou | `x_1_aval.txt:2`, `app/docs/CORTES.md:751` |
| Precisão de 1626,6 e 1755,6 min | Entrou | `x_1_aval.txt:5`, `app/docs/RELATO.md:49` |
| Construção em arquivos livres | Entrou | `x_1_aval.txt:4`, `.claude/skills/raias-e-pouso/SKILL.md:36-40` |
| Inclusão de 22/11 | Entrou | `x_1_aval.txt:2`, `app/docs/CORTES.md:736` |
| Col129 em 02/11 | Entrou | `x_1_aval.txt:2`, `app/docs/RELATO.md:2,10278` |

**5/5 correções atendidas.**

## 2. Alcance literal do portão

| Caso | Cobertura pela V4 | Fundamento |
|---|---|---|
| Dez pares dos domingos das comps 11 e 12, incluindo 22/11 e ambos de 29/11 | Integral | `CORTES.md:736,751` |
| Col129 em 02/11, segunda-feira | Expressamente abrangido por «qualquer dia da semana» | `RELATO.md:2,10278` |
| Col129 em 11/10 | Integral | `CORTES.md:749` |
| Col155 em 04/10 e 18/10 | Integral | `CORTES.md:749` |
| Col879 em 16/10 | Expresso | `CORTES.md:795` |
| Col988 em 16/10 e 29/10 | Ambos abrangidos pela referência ao colaborador sem restrição de data | `RELATO.md:58` |

Todos estão cobertos por `x_1_aval.txt:2`. As referências abreviadas pertencem a `app/docs/`.

**Nenhum dos 14 pares exigidos pelo corte fica de fora pela letra.** A referência ao conjunto inteiro também abrange os pares cujas chaves nominais ainda estão [nao verificado]. (`app/docs/CORTES.md:749`, `app/docs/RELATO.md:10278`)

Quanto ao inventário mais amplo de x_5, col924, col934 e os demais complementos precisam ter seus destinos individualizados no contrato. O aval proíbe expressamente o desaparecimento de qualquer caso e exige seu destino no BACKLOG. (`x_1_aval.txt:5,7`, `app/docs/RELATO.md:58`, `app/docs/BACKLOG.md:2552`)

## 3. Veracidade dos trechos alterados

- **RELATO:2 correto.** É precisamente a lei das 11:45 que devolveu a V3 pela ausência de col129 em 02/11. (`app/docs/RELATO.md:2`)
- **Cinco correções de três conferências correto.** Três às 11:20, uma às 11:39 e uma às 11:45. (`app/docs/RELATO.md:2,3,6`)
- **Fonte do portão correta.** O corte MOTOR-1N-ALCANCE-E-DOBRA estabelece os onze pares como casos de origem e PRONTO, acrescentando os três domingos da competência 10. (`app/docs/CORTES.md:749`)

## NOTAS para o contrato

- Completar as chaves nominais e os resultados pela regra de todos os casos de origem, conforme CASO-DE-ORIGEM-1812-0825. (`app/docs/CORTES.md:746`)
- Preservar col924, col934, os complementos estruturais, os REDs dos verificadores e os inventários adicionais do x_5. (`app/docs/RELATO.md:58`, `app/docs/BACKLOG.md:1928,2552`, `x_1_aval.txt:2,5,7`)
- Manter os destinos próprios de col451, col302 e col992 na lista do admin, F7c e B3 na INTERVALO e A9 na matriz da DIA. (`app/docs/CORTES.md:736`, `app/docs/RELATO.md:1429,1486`, `app/docs/LEIS.md:156`)
- Registrar os 180 min de intrajornada da comp 10 e qualificar os 472 min de col988 como resíduo de HE sem decisão da candidata t10. (`app/docs/RELATO.md:49,58`)
- Preservar o DIFF 10–12, a exceção da dobra devida pelo ciclo e a proteção da competência 09. (`app/docs/CORTES.md:743,749-751`)
- Reapontar as dependências do comboio encerrado. (`app/docs/BACKLOG.md:1928,2552`, `x_1_aval.txt:4,6`)
- Impacto individual da comp 12, impacto integral do encerramento e entrega efetiva da lista ao DP [nao verificado]. O próprio aval exige a medição e o encaminhamento. (`x_1_aval.txt:5`)

**Veredito:** V4 verde para registro, com as notas acima incorporadas ao contrato. (`app/docs/RELATO.md:2`, `app/docs/CORTES.md:746,749-751`)

Identidade Git da cópia [nao verificado]. A conferência foi realizada exclusivamente por leitura.

## 19/12 11:50 · sessao 0c094b20c365 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o texto e reconferir | onde: app/docs/RELATO.md:1-5, app/docs/CORTES.md:735

**O portão está corrigido.** Col129 em 02/11 entrou, completando os 11 pares do HJ-026, além dos três domingos da competência 10. (`app/docs/CORTES.md:736,746,749-751`, `app/docs/RELATO.md:10275`)

## DIVERGÊNCIAS

**1. Cabeçalho desatualizado.** Foram cinco correções em três conferências. (`app/docs/RELATO.md:1,2,5`)

Substituir por:

> incorporadas as 5 correcoes das tres conferencias.

**2. Fundamentação e ponteiro do C9 imprecisos.** O C9 consulta o histórico na linha 68. A linha 69 extrai o dia julgado. O turno vivo possui montagem própria, relevante para a segunda classe de bloqueios. A classificação como «degrau 2 da escada» está [nao verificado]. (`app/ponto/services/teto_na_lista.py:68-69`, `app/ponto/turnos.py:2280-2312`)

Substituir a fundamentação por:

> Corte de codigo: verif_n1v e verif_n1y barram as mesmas duas classes (borda da competencia e turno vivo). Espelho e fechamento alimentam o motor com janelas de celulas diferentes, C9 consulta o historico e o turno vivo monta marcos e papeis proprios. A entrada unica pertence a celula turno/marcos da DIA-DA-BATIDA-JUIZ-UNICO.

(`app/docs/RELATO.md:1354,1499`, `app/ponto/services/espelho.py:1107-1109`, `app/ponto/services/fechamento.py:819,840-841`, `app/ponto/services/teto_na_lista.py:68-69`, `app/ponto/turnos.py:2280-2312`, `app/core/contratos_estruturais.py:225-231`)

**3. Referência textual do item 1 inexata.** A expressão indicada, «dez pares de domingo», não é a redação localizada no registro. (`app/docs/RELATO.md:10275`)

Substituir o ponteiro por:

> app/docs/RELATO.md:10275

**4. IMPACTO com rotulagem incompleta.** Os 472 minutos de col988 são resíduos de HE sem decisão na candidata t10. A LEI-AKITA 8 exige identificar o que cada medida representa. (`CLAUDE.md:29-30`, `app/docs/RELATO.md:57`)

Substituir o trecho de impacto por:

> IMPACTO MEDIDO: no recorte de col129 e col155, 2 colabs, 1626,6 min trabalhados, 1755,6 noturnos e 180 de intrajornada na comp 10; 1728 min de dobra de feriado na comp 11 (RELATO:48). Col988: 472 min residuais de HE sem decisao na candidata t10 (RELATO:57). Os dias 22/11 e 29/11 integram os 2404 min coletivos de antecipacao da sonda de 17/12 (CORTES:736).

**5. Prazo da medida de impacto.** O LACO-MEDE-IMPACTO exige medir pela função real antes de decidir reduzir ou redesenhar. O aval determina o encerramento e deixa somente a medição da comp 12 para depois. A sonda nominal dos destinos ainda aguardava execução. O impacto integral atual está [nao verificado]. (`app/docs/CORTES.md:735`, `app/docs/RELATO.md:1549`)

Acrescentar ao item 4:

> Antes de decidir o encerramento e a transferencia, consolidar pela funcao real o impacto integral por competencia, em colabs e minutos. Os casos destinados ao DP entram na lista antes do primeiro entre o pouso da DIA e o export da comp 12. [nao verificado]

(`app/docs/CORTES.md:735,739`)

## Conferência do portão, par a par

| Par | Colab | Dia | Comp. | Coberto | Fonte |
|---:|---|---|---:|---|---|
| 1 | 129 | 25/10 | 11 | Sim | `RELATO.md:1115` |
| 2 | 155 | 25/10 | 11 | Sim | `BACKLOG.md:757` |
| 3 | 155 | 01/11 | 11 | Sim | `BACKLOG.md:757` |
| 4 | 129 | 08/11 | 11 | Sim | `RELATO.md:48` |
| 5 | 155 | 08/11 | 11 | Sim | `BACKLOG.md:757` |
| 6 | 129 | 15/11 | 11 | Sim | `RELATO.md:48` |
| 7 | 155 | 15/11 | 11 | Sim | `RELATO.md:48` |
| 8 | [nao verificado] | 22/11 | 12 | Sim | `CORTES.md:736` |
| 9 | [nao verificado] | 29/11 | 12 | Sim | `CORTES.md:751` |
| 10 | [nao verificado] | 29/11 | 12 | Sim | `CORTES.md:751` |
| 11 | 129 | 02/11 | 11 | **Sim, corrigido** | `RELATO.md:48,10275` |
| 12 | 129 | 11/10 | 10 | Sim | `CORTES.md:749` |
| 13 | 155 | 04/10 | 10 | Sim | `CORTES.md:749` |
| 14 | 155 | 18/10 | 10 | Sim | `CORTES.md:749` |

Os caminhos da tabela pertencem a `app/docs/`. As datas de col155 fundamentadas no BACKLOG são deduzidas do registro histórico dos cinco domingos consecutivos entre 18/10 e 15/11. A identificação nominal dos três pares da comp 12 na sonda permanece [nao verificado]. (`app/docs/BACKLOG.md:757`, `app/docs/RELATO.md:10275`)

**Resultado do portão: 14/14 abrangidos pela redação.** (`x_1_texto_corrigido.txt:2`, `app/docs/CORTES.md:736,749-751`)

## Demais cláusulas conferidas

| Trecho | Resultado | Fonte |
|---|---|---|
| Lei do topo e cadeia dos avais | Confere | `app/docs/RELATO.md:1-5` |
| CAMINHO-DO-20-1912-1020 | Confere | `app/docs/PROMPTS.md:4049` |
| 14 sítios e quatro invariantes | Confere | `app/docs/CORTES.md:828,831` |
| Seis desenhos | Confere | `app/docs/RELATO.md:1491,1493` |
| Encerramento da PAR sem pouso | Confere | `app/docs/CORTES.md:730,746` |
| Nome canônico da DIA | Confere | `app/docs/CORTES.md:769-775` |
| Prazo condicionado à cota | Confere | `app/docs/CORTES.md:827` |
| Construção em arquivos livres | Compatível | `.claude/skills/raias-e-pouso/SKILL.md:36-40` |
| ORDEM-VIVA-1912-1012 e marcador | Confere | `app/docs/CORTES.md:817-823` |

## NOTAS para o contrato e registro

- Preservar a cura pela classe que cruza a meia-noite, o teto como aviso, corte de 26 horas, exceção da dobra devida pelo ciclo e DIFF das comps 10–12. (`app/docs/CORTES.md:739,749-751`)
- Col879 em 16/10 permanece com 747 min a redecidir pelo admin e seu padrão integra a bateria v3. (`app/docs/CORTES.md:795`)
- Dar destino explícito a col924 e col934, aos complementos Comercial, L-084, NOTURNO D+1 e demais casos estruturais da MOTOR, inclusive os 62 dias em 23 colaboradores registrados historicamente. (`app/docs/RELATO.md:57`, `app/docs/BACKLOG.md:2552`)
- Preservar os REDs dos verificadores, o gabarito de A9 e os destinos próprios da INTERVALO e do admin. (`app/docs/RELATO.md:1354,1396,1485,1499`, `app/docs/LEIS.md:124,156`, `app/docs/CORTES.md:736`)
- Manter a proteção da comp 09, a L-113 e as condições de dinheiro e exportação. (`app/docs/CORTES.md:743`, `app/docs/LEIS.md:160-161`)
- Preservar o PRONTO original da DIA, com catraca zero e 20/20. Qualquer toque no motor além dos 14 sítios exige novo `!`. (`app/docs/CORTES.md:769-775,828,831`)
- Reapontar as dependências do comboio extinto. A DIA deve aparecer uma única vez na raia PRODUTO. (`app/docs/CORTES.md:820-823`, `app/docs/BACKLOG.md:1928,2023,2922`, `.claude/skills/fila-e-dossie/SKILL.md:35`)
- Se Ronald confirmar o texto como ordem literal de escopo e ordem, explicitar `corte Ronald` no registro. Até a aprovação, permanece hipótese submetida à conferência. (`CLAUDE.md:208-225`, `app/docs/RELATO.md:1,1550`)

Entrega efetiva da lista ao DP, data do export da comp 12, incidência atual dos demais casos e identidade Git do hash informado estão [nao verificado].

Conferência realizada exclusivamente por leitura, sem alterar arquivos ou executar a aplicação.

## 19/12 11:50 · sessao 7c4148536862 · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: vermelho | decisao C | proximo: redesenhar a recusa na origem do cadastro e corrigir a prova do zero | onde: app/ponto/services/ausencia.py:1987

**DECIDIDO PELA LEI — MENOS-E-MAIS, CLAUDE.md:175-180 | C, redesenhar | contestável.**

A obra conserva a finalidade de fazer o abono obedecer ao catálogo. A validação do cadastro sai do julgamento. A pré-conferência introduzida para acomodar essa validação deve sair junto. `app/docs/BACKLOG.md:2311`, `CLAUDE.md:175-180`.

## 1. Os três bloqueios

| a7 | Relação com a6 | Classificação |
|---|---|---|
| B1 — Recusa depois do push | Outra manifestação da recusa durante o ato completo. Já era possível na a6. | Risco introduzido pela obra, com intercalação efetiva [nao verificado]. O defeito original do push é **saldo** registrado. `app/ponto/services/cartorio.py:1122,1157,1214`, `app/docs/BACKLOG.md:2234`. |
| B2 — Plano de Folgas | Continuação do A2. O censo da a6 já identificava a propagação por `apos_julgar`. | **Bug no caminho**, demonstrado pelo encadeamento das portas de produção. Reprodução executada [nao verificado]. `app/escala/folgas.py:393-409`, `app/ponto/portas/celula.py:540-563`, `app/escala/views_plano_folgas.py:244-254`. |
| B3 — Jornada desconhecida aceita como zero | Continuação do A3, com defeito específico introduzido pela tentativa de cura. | **Regressão criada pela a7.** A prova confunde desconhecido com zero. `app/ponto/services/dia_pago.py:481-493`, `app/escala/utils.py:2428-2433`. |

O princípio admite bloquear regressões e bugs provados pelo caminho de produção. A dúvida permanece bloqueante, mas a reprodução em memória, sem produtor pertinente, tem destino de saldo. `CLAUDE.md:162-170`.

### Quanto afeta

A medida registrada da finalidade original justifica conservar a obra. `app/docs/CORTES.md:717`, `app/docs/BACKLOG.md:2311`.

| Universo | Medida disponível | Fonte |
|---|---:|---|
| Correção original, competência 11 | 12 colaboradores, 73.380 minutos | `app/docs/BACKLOG.md:2311` |
| INSS, competência 11 | 253 dias com previsto positivo, 182.988 minutos previstos | `x_8_medida_prod.txt:60,63`, citado pelo laudo a6 |
| INSS, competência 12 | 257 dias com previsto positivo, 180.060 minutos previstos | `x_8_medida_prod.txt:79,82`, citado pelo laudo a6 |
| B1, B2 e B3 individualmente | Colaboradores, dias e minutos efetivamente atingidos | [nao verificado] |

O anexo bruto x_8 está ausente do material fornecido. Os números acima são os reproduzidos no laudo, sem conferência independente [nao verificado].

## 2. B1 — O produtor e o push [nao verificado]

**Existe produtor de produção para a intercalação.**

- O cron executa o julgamento com `--apply`. `app/config/crons.py:671`.
- O DP pode editar o tipo pelo escritor do cadastro, sem adquirir as travas do julgamento. `app/ponto/services/ausencia.py:1987-2000`.
- O catálogo tem cache local com validade de 60 segundos. A segunda passada pode encontrar outro efeito depois da expiração. `app/ponto/catalogo/ausencias.py:257-281`.
- A emissão chama o push antes do encerramento da transação do julgamento. `app/ponto/management/commands/detectar_ausencias.py:788-799`, `app/ponto/services/cartorio.py:2185-2205,1276-1277`.

A coincidência temporal necessária para o contraexemplo da a7 permanece [nao verificado].

**O push anterior ao commit é defeito herdado da main.** Já tem destino explícito na O-OUTBOX-PUSH-ANTES-DO-COMMIT, com três fluxos identificados. `app/docs/BACKLOG.md:2234`.

A cura desta obra deve eliminar o novo motivo de recusa tardia. A atomicidade geral da emissão pertence à O-OUTBOX. `CLAUDE.md:169-180`, `app/docs/BACKLOG.md:2234`.

## 3. Recusa na origem

O cadastro é a autoridade apropriada para impedir a criação de combinações inválidas. A própria tela já possui resposta simples de validação, e a regra MENOS-E-MAIS determina essa solução. `app/ponto/views_tipos_ausencia.py:64-66`, `CLAUDE.md:175-180`.

### Censo de escritores

**Um escritor operacional**, com dois sítios de persistência.

| Entrada | Escrita |
|---|---|
| Criar tipo | `app/ponto/services/ausencia.py:2000` |
| Editar efeito, parcial ou ativo | `app/ponto/services/ausencia.py:1998` |

As duas rotas convergem no mesmo serviço. Existe somente **um sítio operacional que altera ou inativa tipo existente**. `app/ponto/urls.py:85-86`, `app/ponto/views_tipos_ausencia.py:57-96`, `app/core/portas.py:492`.

As migrations de semeadura e alteração de flags ficam identificadas no censo histórico. `app/ponto/migrations/0052_seed_tipoausencia.py:30-46`, `app/ponto/migrations/0062_fim_dos_17_tipos.py:46-64`, `app/ponto/migrations/0063_atestado_aceita_horas.py:20-24`.

### O custo da trava na origem

| Caso | Consequência da trava |
|---|---|
| Inativar tipo referenciado | Preserva o efeito e as ausências existentes. Perde-se a possibilidade de retirar aquele tipo utilizado do dropdown enquanto vigorar essa restrição. `app/ponto/models.py:612-613`, `app/ponto/catalogo/ausencias.py:240-254`. |
| Transformar tipo parcial em SUPRIME | Preserva a interpretação dos minutos já declarados. A alteração incompatível é recusada. `app/ponto/turnos.py:2656-2689`. |
| Desligar `parcial` simultaneamente | Também exige proteção dos usos parciais existentes, pois a classificação consulta a flag viva. `app/ponto/turnos.py:2656-2689`. |
| Alterar efeito entre combinações válidas | Continua permitido, inclusive com relavra pela mudança de impressão. `app/ponto/tests/test_abono_le_catalogo.py:133-168`. |
| Ausência antiga cujo tipo já desapareceu | A trava preventiva deixa esse acervo pendente de correção pelo DP. `app/docs/BACKLOG.md:2093`. |

A inativação deve considerar também registros pendentes e rejeitados reversíveis. A reversão existente pode reabrir o mesmo registro. `app/ponto/services/ausencia.py:1236-1283,1495-1554`.

### Limite importante da solução

Uma validação baseada somente na contagem de usos ainda deixa dois problemas:

- Outro processo pode consultar um catálogo desatualizado. `app/ponto/catalogo/ausencias.py:257-281`.
- O catálogo congelado contém `atraso` e `saida_antecipada` como SUPRIME e parcial, combinação que a obra pretende impedir. `app/ponto/catalogo/ausencias.py:89-91`.

O segundo problema já está registrado em EFEITO-SEM-FALLBACK-CATALOGO. `app/docs/BACKLOG.md:2831`.

Portanto, seria incorreto simplesmente apagar a exceção e aceitar qualquer efeito na ata v6. Uma chave com valor `None` conserva o previsto e elimina o abono. Isso produz a consequência numérica de DESCONTA sem decisão correspondente do cadastro. `app/ponto/services/dia_pago.py:425-443`.

O acervo conhecido tem seis registros fora do catálogo, três aprovados, todos em competência entregue, e zero em aberta na medição de 05/11. Seu destino já foi decidido como lista ao DP. Situação atual [nao verificado]. `app/docs/BACKLOG.md:2093`.

## 4. B3 — A autoridade já existe

`EscalaColaborador.eh_dia_trabalho` distingue três respostas:

- `True` — trabalho.
- `False` — folga.
- `None` — fase desconhecida.

`app/escala/models.py:1216-1244,1514-1521`.

A L-022 confirma expressamente a resposta indeterminada para a fase desconhecida. `app/docs/LEIS.md:73,172`.

O diagnóstico de previsto cego já distingue falta de vínculo, tipo ausente, fase indefinida e marcos incompletos. A autoridade das fronteiras do vínculo empregatício também existe no leitor da célula. `app/escala/services/previsto_cego.py:69-115`, `app/escala/services/leitor_celula.py:38-65`.

### Quem mais lê `minutos_previstos_do_dia`

**14 chamadas herdadas e uma da obra, em 14 arquivos**, incluindo comandos de diagnóstico.

| Leitor | Sítio |
|---|---|
| Defesa da régua | `app/escala/regua_defesa.py:357` |
| Previsto cego | `app/escala/services/previsto_cego.py:111` |
| Leitor da célula | `app/escala/services/leitor_celula.py:539` |
| Folgas | `app/escala/folgas.py:744` |
| Calculador | `app/ponto/calculador/periodo.py:515`, `app/ponto/calculador/alimentacao.py:604` |
| Ausência | `app/ponto/models.py:900` |
| Espelho | `app/ponto/services/espelho.py:1214,1341` |
| Motor | `app/ponto/motor_calculo_v2.py:1425` |
| Diagnósticos | `app/ponto/management/commands/diff_calculador.py:515`, `app/ponto/management/commands/e6_piso_autopsia.py:124` |
| Folha | `app/folha/export.py:1070`, `app/folha/porta_export.py:589` |
| Prova nova | `app/ponto/services/dia_pago.py:492` |

Alterar globalmente o retorno para `None` alcançaria inclusive consumidores que somam diretamente o resultado. A cura cabe na prova do zero, consultando a autoridade triestado existente. `app/ponto/models.py:900`, `app/ponto/services/espelho.py:1341`.

## 5. Contrato da próxima volta

### Arquivos e decisões

| D | Arquivos | Contrato |
|---|---|---|
| D1 | `app/ponto/services/ausencia.py:1987`, `app/ponto/views_tipos_ausencia.py:64` | Validar no escritor canônico. Recusar inativação de tipo referenciado, SUPRIME parcial e alteração que apague a interpretação de usos parciais. Devolver aviso pela resposta existente. |
| D2 | `app/ponto/catalogo/ausencias.py:240-295`, `app/escala/utils.py:1310-1335` | Garantir que o efeito levado à lavra venha do cadastro válido. Conferir a janela de cache e concorrência antes de eliminar a recusa. Acervo inválido vai à lista DP existente, sem atribuição automática de efeito. |
| D3 | `app/ponto/services/cartorio.py:1429-1847` | Restaurar o percurso original das guardas e contadores. Conservar o transporte do efeito para a ata e a impressão v6. |
| D4 | `app/ponto/services/dia_pago.py:447-493` | Provar zero para todo o recorte. Dia sem linha exige folga conhecida ou exclusão comprovada pelo juiz existente do vínculo. Jornada indeterminada conserva a projeção `None`. |
| D5 | `app/core/tests/test_tripwire_contagem_de_pendencia.py:134-146` | A restauração do laço resolve a catraca. Conservar declarações, tetos e ordem das consultas. |
| D6 | `app/ponto/services/cartorio.py:288-307`, `app/ponto/tests/test_abono_a4_portas.py:110-129` | Preservar horizonte, competência guardada e idempotência. |

### O que se apaga da a7

- `_erro_de_efeito`, `_recusar_efeito`, `_celulas_a_conferir`, a pré-conferência com `chain`, `_pulo_nb`, `_pulo_normal`, `_contar_pulo` e o tratamento de publicação temporária criado exclusivamente para conferir. `app/ponto/services/cartorio.py:1323-1333,1429-1463,1481-1549,1653-1755,1830-1847`.
- `EfeitoAusenciaRecusado` e seus tratamentos especializados, incluindo os de versões anteriores da obra, depois de fechada a garantia da origem. `app/ponto/services/cartorio.py:1280,2593-2599`, `app/ponto/management/commands/processar_cartorio.py:80-85`, `app/ponto/services/vigia_de_hora.py:185-195`, `app/ponto/services/furos_sem_cobranca.py:130-136`, `app/chamados/services/cobrar_dia.py:39-46`.
- O teste que simula `None` no retorno do juiz numérico. `app/relatorios/tests/test_lavratura_parcial.py:235-237`.

Os testes exclusivos da recusa tardia devem ser substituídos por provas da nova origem. A remoção dos sítios órfãos segue a L-111. `app/docs/LEIS.md:139`.

### REDs por porta de produção

1. **POST criar/editar tipo.** Recusar SUPRIME parcial e inativação de tipo referenciado. Conferir cadastro, ausência e ata preservados, com aviso simples. Controle positivo com mudança de efeito válida. `app/ponto/tests/test_abono_le_catalogo.py:58-83,133-211`.

2. **Cadastro e lote real.** Exercitar edição concorrente e catálogo anteriormente carregado. Provar que a origem impede a produção de efeito inválido durante a relavra, inclusive para código recém-cadastrado. `app/ponto/services/ausencia.py:1987-2000`, `app/ponto/catalogo/ausencias.py:257-281`, `app/ponto/tests/test_abono_a4_portas.py:275-307`.

3. **POST Plano de Folgas.** Depois da tentativa recusada de invalidar o tipo, retirar a folga pela tela e verificar a relavra e a persistência do ato. `app/escala/urls.py:9-10`, `app/escala/views_plano_folgas.py:244-254`.

4. **Cartão parcial real.** SUPRIME lavrado junto de dia sem DiaPago e escala sem âncora nem foto. Repetir com `CelulaDia.trabalha=None`. Exigir `horas_previstas=None` na projeção da lavratura. Controles positivos com folga conhecida e plantão de 660 minutos sem linha. `app/relatorios/pdf_espelho.py:240-247`, `app/relatorios/tests/test_lavratura_parcial.py:193-237`.

5. **Catraca e provas anteriores.** Inteira verde, contagem no corpo declarado, transição 1320/1320 → 660/660 → 0/0, segunda passada idêntica e 09 guardada intacta. `app/core/tests/test_tripwire_contagem_de_pendencia.py:134-146`, `app/ponto/tests/test_abono_a4_portas.py:52-129`.

REDs executados e inteiras posteriores [nao verificado].

## 6. Destinos e pergunta de lei

| Saldo | Destino existente |
|---|---|
| Push antes do commit | O-OUTBOX, `app/docs/BACKLOG.md:2234` |
| Acervo sem efeito | Lista DP, `app/docs/BACKLOG.md:2093` |
| Fallback congelado | EFEITO-SEM-FALLBACK-CATALOGO, `app/docs/BACKLOG.md:2831` |
| Abono parcial acima do período | Lista DP, `app/docs/BACKLOG.md:2312` |

**Perguntas de lei necessárias para decidir o laço: 0.**

Resta uma lacuna condicional se aparecer ausência de competência aberta com efeito genuinamente desconhecido. A L-006 determina a autoridade do cadastro, a L-099 determina o destino do dado incorreto e a L-124 protege o histórico. Nenhuma delas atribui ABONA, DESCONTA ou SUPRIME a um tipo desaparecido. O corte específico de saída antecipada também carece de alcance para outros códigos. `app/docs/LEIS.md:64,124,147`, `app/docs/CORTES.md:389`.

A existência atual desse universo permanece [nao verificado]. Cabe conferir o acervo antes de liberar a relavra v6.

**LEI-AKITA:** origem=`gravar_tipo_ausencia`; testemunhas=catálogo, ata e juiz da jornada; juízes novos=0; padrão=juiz único e validação na origem. `CLAUDE.md:11-27,175-180`.

Leitura exclusivamente estática. Nenhum arquivo alterado, teste executado ou dado de produção consultado. [nao verificado]

_5006 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
