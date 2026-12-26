# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 01:11** · publicado em **26/12/2026 01:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 01:11 · sessao 14fea2f7242c · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: Code medir os gemeos, executar RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_v3_intra_dia_misto.py:77

Os quatro itens foram construídos. Nenhum caso precisou sair por divergência no gabarito da lei.

### Bateria entregue

| Caso | Teste | Resposta da regra (min) | Lei | Espera hoje | Gêmeo | Mutante | [nao verificado]
|---|---|---|---|---|---|---|
| S2, pausa pré-assinalada | [intra_dia_misto.py:77](ponto/tests/test_v3_intra_dia_misto.py#L77) | Intra 60 | LEIS.md:79, PROMPTS.md:299 | Vermelho pinado, alimentacao.py:390 | Linha 81, intra 0 | M1 |
| S2, pausa batida de 20 | intra_dia_misto.py:85 | Intra 100 | LEIS.md:80, PROMPTS.md:299 | Vermelho pinado, nucleo.py:135 | Linha 89, intra 0 | M1, M2 |
| col428 pendente | justificativa_sem_aprovacao.py:71 | Abonos 0/0/0, previsto 660, realizado 589 | CORTES.md:735 | Verde, dia_pago.py:413 | — | M3 | [nao verificado]
| col428 rejeitada | justificativa_sem_aprovacao.py:74 | Abonos 0/0/0, previsto 660, realizado 589 | BACKLOG.md:2575 | Verde, dia_pago.py:413 | — | M3 | [nao verificado]
| col1023, partição, ambas as janelas | col1023_particao_calculador.py:85 e :88 | Abertos 1, demais contadores 0, trabalho 500,8402 | PROMPTS.md:1244,1356 | Verde, periodo.py:662 | — | M4, M5 | [nao verificado]
| col1023, calculador, janela ligada | col1023_particao_calculador.py:114 | Dia publicado, trabalho 500,8402, descontos 0, CxR | PROMPTS.md:250,3996 | Vermelho pinado, nucleo.py:122 | Linha 118, dia ausente | M5, M6 | [nao verificado]
| col1023, calculador, janela desligada | col1023_particao_calculador.py:122 | Mesma resposta | PROMPTS.md:3996 | Vermelho pinado, alimentacao.py:558 | Linha 126, dia ausente | M5, M6 |
| L-084 fechado | l084_turno_fechado.py:96 | Trabalho 300, descontos 0, HE 0, intra 0, CxR | LEIS.md:118, PROMPTS.md:3996 | Verde, motor_calculo_v2.py:2376 | — | M7 | [nao verificado]
| Controle, dia cheio | l084_turno_fechado.py:108 | Trabalho 660, pausa descontada 60 | LEIS.md:82 | Verde, motor_calculo_v2.py:3210 | — | M8 | [nao verificado]
| Controle, uma ponta longe | l084_turno_fechado.py:114 | Trabalho 450, antecipada 210, CxR vazio | LEIS.md:113,118 | Verde, motor_calculo_v2.py:2337 | — | M9 | [nao verificado]
| L-084 em `realizado_do_dia` | l084_turno_fechado.py:125 | Realizado 300, desconto 0 | PROMPTS.md:3996 | Vermelho pinado, turnos.py:743 | Linha 130, realizado 240, desconto 60 | M10 |

Todos os resultados da coluna **Espera hoje** e dos gêmeos são previsões por leitura. Execução [nao verificado].

### Mutantes propostos

| Mutante | Onde | Antes → depois |
|---|---|---|
| M1 | calculador/alimentacao.py:390 | Na futura composição da intra, `intra_normal + intra_ft` → `intra_normal`. |
| M2 | calculador/regras.py:885 | Na futura composição, `intra_normal + intra_ft` → `intra_ft`. Também cobrar a inclusão indevida do vão de 60 minutos na pausa normal, conforme nucleo.py:135. |
| M3 | services/dia_pago.py:413 | `elif _d.get('tipo_dia') == 'ausencia' and (...)` → `elif _d.get('tipo_dia') == 'trabalho' or (_d.get('tipo_dia') == 'ausencia' and (...))`. |
| M4 | calculador/periodo.py:662 | `censo.abertos += 1` → `censo.abertos += 0`. |
| M5 | motor_calculo_v2.py:2982 | `_abs[0].minutos_trabalhados = float(_cred_a)` → `_abs[0].minutos_trabalhados = 0.0`. |
| M6 | calculador/nucleo.py:122 | Após a futura publicação do crédito R3, reintroduzir o descarte atual `if _s is None: ... continue` para o período creditado. |
| M7 | motor_calculo_v2.py:2337 | `return bool(_longe_e and _longe_s)` → `return False`. |
| M8 | motor_calculo_v2.py:3210 | `intra_real = self._intra_real(intervalos)` → `intra_real = 0.0`. |
| M9 | motor_calculo_v2.py:2337 | `return bool(_longe_e and _longe_s)` → `return bool(_longe_e or _longe_s)`. |
| M10 | turnos.py:743 | Após a futura correção, retirar a condição de isenção da L-084 e restaurar `elif not livre and _janela_declarada(ini_m, intervalo):`. |

M1, M2, M6 e M10 descrevem mutantes da regra ainda ausente. O RED atual deve ser observado com a asserção legal intacta e sem o decorador, conforme `test_o280_bateria_da_lei.py:50`.

### Estado da entrega

- **17 testes, 5 pinos e 5 gêmeos**, com sintaxe conferida por AST nos quatro arquivos. [nao verificado]
- Pinos com dono ESTRUTURA e montagem compartilhada com seus respectivos gêmeos, conforme `test_v3_intra_dia_misto.py:77`, `test_v3_col1023_particao_calculador.py:114` e `test_v3_l084_turno_fechado.py:125`.
- Auxiliares do lote 2 reutilizados por import.
- Alterações restritas aos quatro arquivos autorizados. HEAD permanece na BASE.
- Suíte, RED, mutantes e selo do inventário [nao verificado]. [nao verificado]

**Perguntas de lei bloqueantes: 0.** HE e intra indenizada do col1023 permanecem fora do julgamento, conforme o docstring de `test_v3_col1023_particao_calculador.py:1`.

## 26/12 01:09 · sessao e8328ef67393 · PERGUNTA-CHEGOU-E-VIU · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | commit 04b756d3ec940a451b806cf783f046b954832cc9 | proximo: colher RED, controle dos quatro arquivos e vizinhos, 51 mutantes, suite inteira e selos de host | onde: app/api/views.py:2544

## Achados bloqueantes

**B1. Dois testes existentes perderam o acesso ao nome `transaction`.** [nao verificado]

- **Prova:** a volta acrescentou `transaction.atomic()` à função extraída pelos testes em memória. O extrator compila somente a função, sem os imports do módulo. Os dois ambientes fornecem `registrar_exibicao`, mas não fornecem `transaction`. O resultado esperado é `NameError`. `app/api/views.py:2544`, `app/chamados/tests/e4_apoio.py:8`, `app/chamados/tests/test_ordem_historico_resolver.py:43`, `app/ponto/tests/test_resolver_passa_na_frente.py:237`.
- **Classe:** bloqueio por regressão da volta e descumprimento do PRONTO. `CLAUDE.md:167-171`.
- **Destino:** corrigir os ambientes dos testes, preservando suas afirmações. Execução [nao verificado]. [nao verificado]

**B2. Dois aparelhos podem produzir uma hora de exibição anterior à de chegada.**

- **Prova pela porta de produção:** `/api/disputa/perguntas/` captura `agora` às 07:02. Antes de sua gravação, outro aparelho abre `/api/me/` às 07:03 e grava a chegada. A primeira requisição prossegue e grava `viu_em=07:02`, conservando `chegou_em=07:03`. A tela administrativa apresenta essa inversão. `app/api/views.py:2479`, `app/api/views.py:302`, `app/api/views.py:386`, `app/chamados/services/pergunta_no_aparelho.py:49-54`, `app/chamados/services/pergunta_no_aparelho.py:77`.
- O teste concorrente usa o mesmo instante nos quatro escritores. Assim, não distingue qual deles forneceu a primeira hora. `app/chamados/tests/test_pergunta_chegou_e_viu.py:409-414`.
- **Classe:** bloqueio por possibilidade de gravação silenciosa de informação incorreta. Reprodução no PostgreSQL [nao verificado]. `CLAUDE.md:167-171`.
- **Destino:** comprovar a ordenação das duas horas com requisições concorrentes de instantes diferentes.

**B3. O novo ponto de volta está parcialmente fora da proteção contra falhas.**

- **Prova pela porta de produção:** a entrada e a saída do `atomic()` exterior podem levantar exceção fora do `engolir()` do serviço. Uma falha nesse limite pode derrubar `/api/disputa/perguntas/`. O teste de falha injeta erro apenas em `bulk_create`. `app/api/views.py:2544-2556`, `app/chamados/services/pergunta_no_aparelho.py:32-35`, `app/core/observ.py:86-92`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:246-267`.
- A transação exterior também existe quando não há perguntas. A medição de custo conserva essa transação nos dois lados da comparação, portanto não mede seu custo adicional. `app/chamados/tests/test_pergunta_chegou_e_viu.py:307-316`.
- **Classe:** bloqueio por dúvida sobre a garantia obrigatória de nunca atrapalhar a resposta. `CLAUDE.md:169-171`.
- **Destino:** comprovar o isolamento da falha nos limites da transação. Custo efetivo em produção [nao verificado].

## Respostas às dez perguntas

### 1. Travas

A trava explícita da `PerguntaDisputa` saiu. A migration também retirou a restrição referencial. `app/chamados/services/pergunta_no_aparelho.py:43-54`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:17`.

| Comando | Trava esperada no PostgreSQL |
|---|---|
| `SELECT` com `Exists` | `ACCESS SHARE` nas tabelas consultadas, sem trava de linha da pergunta. `app/chamados/services/pergunta_no_aparelho.py:47-48` |
| `bulk_create` | `ROW EXCLUSIVE` na tabela nova, com possível espera por conflito de unicidade. `app/chamados/services/pergunta_no_aparelho.py:51` |
| `UPDATE` | `ROW EXCLUSIVE` na tabela nova e trava das linhas atualizadas. `app/chamados/services/pergunta_no_aparelho.py:53-54` |

O `UPDATE` usa IDs materializados em Python. O esquema declarado dispensa a verificação de chave estrangeira na pergunta. Gatilhos instalados no banco real e SQL efetivamente executado [nao verificado]. `app/chamados/migrations/0062_pergunta_no_aparelho.py:8-21`.

### 2. Órfãos

**F1 — Fila, sem produtor de produção localizado.**

Existe uma corrida possível. A leitura encontra a pergunta, outra transação a apaga e, em seguida, o serviço insere a linha de acompanhamento. A ausência da restrição permite que ela sobreviva órfã. `app/chamados/services/pergunta_no_aparelho.py:47-51`, `app/chamados/models.py:5607`.

- O `CASCADE` do Django permanece no modelo. O teste cobre exclusão sequencial por queryset. `app/chamados/tests/test_pergunta_chegou_e_viu.py:341-346`.
- A disputa possui exclusão em cascata até suas perguntas. O vínculo direto da pergunta com o colaborador e as decisões possuem `PROTECT`. Chamado e célula usam `SET_NULL`. `app/chamados/models.py:1970-1974`, `app/chamados/models.py:3013-3036`, `app/chamados/models.py:4303-4308`, `app/chamados/models.py:4852-4862`.
- A limpeza operacional é restrita a ensaio. A sombra completa recria o banco e a incremental não substitui perguntas. `app/ponto/registro_batida.py:480-492`, `bin/sombra.sh:348-359`, `bin/sombra_incremental.sh:33-39`.

O leitor administrativo consulta as linhas pelas perguntas existentes que está exibindo. Uma órfã fica fora desse universo. `app/chamados/services/pergunta_no_aparelho.py:63-69`.

**Destino:** registrar o risco residual de integridade. Exclusões externas ao código e ocorrência efetiva em produção [nao verificado]. `CLAUDE.md:169-173`.

### 3. Migration

Modelo e migration apresentam os mesmos campos, nulabilidade, `CASCADE`, `related_name` e `db_constraint=False`. O `BigAutoField` corresponde ao padrão do aplicativo. `app/chamados/models.py:5603-5609`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:10-18`, `app/chamados/apps.py:5`.

A cadeia disponível é 0060 → 0061 → 0062. `app/chamados/migrations/0061_via_desligamento.py:5`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:6`.

Resultado de `makemigrations --check` [nao verificado].

### 4. Concorrência

A unicidade impede linhas duplicadas. `ignore_conflicts=True` preserva a chegada gravada e `viu_em__isnull=True` protege a exibição já registrada. `app/chamados/models.py:5607`, `app/chamados/services/pergunta_no_aparelho.py:49-54`.

Permanece o bloqueio B2. Além disso, o `order_by('pk')` ordena as inserções, mas não determina a ordem de aquisição das travas no `UPDATE`. Ausência de deadlock em lotes parcialmente sobrepostos [nao verificado]. `app/chamados/services/pergunta_no_aparelho.py:48-54`.

### 5. Retorno direto

O anexo x_2 mostra as mesmas seis chaves e expressões do retorno anterior. O retorno direto foi restaurado. `app/api/views.py:2546-2556`.

As duas catracas examinam a árvore completa da função, reconhecendo legitimamente o `Return` dentro do `with`. `app/chamados/tests/test_contract_pergunta_viva.py:66-76`, `app/chamados/tests/test_pergunta_no_app.py:69-79`.

O comportamento em erro e o custo adicional continuam sujeitos ao B3.

### 6. Texto do serviço

O texto acompanha a retirada da trava. A busca no serviço e no teste da obra não encontrou a frase sobre registrar no próximo acesso. `app/chamados/services/pergunta_no_aparelho.py:11-12`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:418-438`.

### 7. Testes e mutantes [nao verificado]

O teste da pergunta presa mantém `select_for_update()` dentro da transação principal enquanto aguarda o término das threads. Verifica as horas antes de liberar a trava, exige resposta HTTP 200 e zero erros engolidos nas três portas. O desenho é adequado para provar o item (1). `app/chamados/tests/test_pergunta_chegou_e_viu.py:79-81`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:421-438`.

Dois pontos na bateria de mutantes do anexo x_6:

- A falha B1 pode contaminar a atribuição das mortes dos mutantes. `app/chamados/tests/test_ordem_historico_resolver.py:43`.
- O `n04_sem_pergunta_paga` pode sobreviver porque o ORM pode eliminar a consulta com `pk__in=[]` e a medição desconsidera savepoints. `app/chamados/services/pergunta_no_aparelho.py:40-48`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:310`.

Compilação individual e motivo efetivo da morte dos 51 mutantes [nao verificado].

### 8. Entre merge e recarregamento

O serviço importa o módulo de modelos. A resolução de `PerguntaNoAparelho` acontece dentro da proteção, permitindo absorver a ausência do modelo novo em memória. `app/chamados/services/pergunta_no_aparelho.py:20-21`, `app/chamados/services/pergunta_no_aparelho.py:26-45`.

O teste simula essa ausência nas cinco portas e nas duas telas administrativas. `app/chamados/tests/test_pergunta_chegou_e_viu.py:280-292`.

A ressalva é B3. Comportamento dos workers vivos e selo de import tardio [nao verificado].

### 9. Proibidos do aval

O anexo x_1 não apresenta alteração em allowlists, `trava_na_ordem`, selos, templates, textos de tela ou conjunto de perguntas que contam como vistas. Os pontos modificados estão em `app/api/views.py:2544`, `app/chamados/models.py:5607` e `app/chamados/services/pergunta_no_aparelho.py:47-54`.

A medição prévia de acessos automáticos a `/api/disputa/perguntas/`, exigida pelo aval original, não consta do dado fornecido [nao verificado].

### 10. Defeito novo e ciclo de importação

B1 e B3 foram introduzidos pela volta. O risco de órfã resulta da retirada da restrição, conforme F1. `app/api/views.py:2544`, `app/chamados/services/pergunta_no_aparelho.py:47-54`.

Não identifiquei ciclo novo de importação. O serviço importa o módulo de modelos e só importa `fio` dentro da leitura administrativa. `app/chamados/services/pergunta_no_aparelho.py:20`, `app/chamados/services/pergunta_no_aparelho.py:61-62`, `app/chamados/services/fio.py:234`.

## Encaminhamento

Sem liberar o pouso nesta leitura. Aplicam-se os bloqueios do PRINCÍPIO 7b. `CLAUDE.md:167-173`. [nao verificado]

A cópia não contém metadados Git acessíveis para confirmar o hash e seus pais [nao verificado]. Nenhum arquivo foi alterado e nenhuma suíte foi executada. [nao verificado]

## 26/12 01:09 · sessao 7ed3fd8bdbc9 · HAIKU-OPERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 13 | proximo: registrar o aval e fechar o dossie, respeitando o QUANDO | onde: CLAUDE.md:255 [nao verificado]

## DIVERGENCIA

Nenhuma das seis divergências anteriores permanece. As dispensas expressas e as alterações de escopo respondem às regras que motivaram a devolução. — `CLAUDE.md:212-215,255-283`; `x_1_aval.txt:7-19`.

### Conferência das seis divergências anteriores

| Divergência | Trecho do novo aval | Veredito e fundamento |
|---|---|---|
| D1 — Entrada de obra | “Pergunta (2): e produto novo, de leitura” | **Respondida.** Dispensa expressa, custo e teto escritos. `CLAUDE.md:263-269`; `app/docs/CORTES.md:1349`. |
| D2 — Universo de ausências | “O universo de ausencia e a mesa do DP” | **Respondida.** Universo, exclusões e unidade de lançamento definidos. `app/ponto/turnos.py:3473-3497`; `app/docs/LEIS-UI.md:12-15`. |
| D3 — Tipos médicos | “TIPOS_MEDICOS [...] nenhuma lista fixa” | **Respondida.** Consome o cadastro conforme a O124. `app/docs/PROMPTS.md:358`; `app/ponto/catalogo/ausencias.py:371-392,472`. |
| D4 — Juiz em obra | “Pergunta (4): so para LER o juiz do turno no conselho de escala” | **Respondida por dispensa expressa.** Limitada à leitura. `CLAUDE.md:273-276`; `app/docs/CORTES.md:1606-1615`. |
| D5 — Precedência | “Depois o procedimento [...] Pergunta que hoje tem caso em eval/golden.py mantem o destino de hoje” | **Respondida.** Preserva procedimentos e casos anteriores, com ordem explícita. `mensageria/nucleo/ferramentas.py:2164-2180`; `eval/golden.py:72-80`. |
| D6 — Limite do construtor | “mensageria/ e eval/ [...] a sessao escreve” | **Respondida.** O trabalho externo é atribuído à sessão pelo próprio corte. `bin/codex_pergunta.sh:335`; `.claude/skills/codex-e-agentes/SKILL.md:38-44`. |

## OBSERVACAO

### O1 — Conferência item por item

| Item | Veredito | Fundamento |
|---|---|---|
| (1) Catálogo | Conforme | Fonte única e declaração central de permissões. `app/core/ia_acoes.py:1-19`. |
| (2) Assuntos | Conforme, com O3 e O5 | Leitores existentes e universo médico cadastrado. `app/ponto/catalogo/ausencias.py:472`. |
| (3) Quem faz o quê | Conforme, com O3 e O4 | Visibilidade, autorização e projeção de dados. `app/colaboradores/mixins.py:238-266,322-332`. |
| (4) Roteamento | Conforme, com O6 | Preservação expressa do golden. `eval/golden.py:72-80,176-178`. |
| (5) Pessoa e período | Conforme, com O7 | Autoridade de busca existente. `app/core/busca.py:116-149`. |
| (6) Resposta e arquivo | Conforme, com O8 | Mesmo universo para número e lista. `app/docs/LEIS-UI.md:12-15`. |
| (7) Escala | Conforme pela dispensa, com O9 | Propositor existente e proposta recalculada. `app/docs/LEIS.md:91-92`. |
| (8) Férias | Conforme, com O10 | Sugestão pela autoridade existente. `app/ferias/situacao.py:309-355`. |
| (9) Saúde | Conforme, com O11 | Escritor único da auditoria. `app/core/observ.py:94-152`. |
| (10) Diário | Conforme, com O12 | Escritor existente. `mensageria/nucleo/diario.py:128-149`. |
| (11) Rito | Conforme, com O13 | RED, revisão independente, teto e autoria expressos. `CLAUDE.md:175-178,277-281`. |
| QUANDO | Emenda válida | `app/docs/CORTES.md:904`; `CLAUDE.md:212-215`. |
| DISPENSA | Válida nos limites escritos | `CLAUDE.md:263-276`. |
| Proibido | Conforme | Escopo literal e escritores existentes. `CLAUDE.md:26-32`. |
| Pronto | Conforme como contrato de entrega | Permanecem os portões gerais da casa. `CLAUDE.md:166-178`. |

### O2 — Cortes antecedentes, MEDIDA, IMPACTO, PROCUREI e OMITI

Os registros citados conferem nos seguintes pontos.

| Registro | Conferência |
|---|---|
| HAIKU-OPERADOR-1812-1735 | Texto correspondente nos dois formatos. `app/docs/CORTES.md:904`; `app/docs/CORTES.json:2843`. |
| IA-DOMINIO-POR-FERRAMENTA | Registrada para depois do 20/20. `app/docs/CORTES.md:615`; `app/docs/BACKLOG.md:832`. |
| HAIKU-INSUMO-WKGOV-V2 | Registro existente. `app/docs/PROMPTS.md:4069`. |
| ESMERIL-V2 | Segue vinculada ao estrutural. `app/docs/BACKLOG.md:1961`. |
| O-HAIKU-INVESTIGA | Fechada em 11/12. `app/docs/BACKLOG.md:1298`. |
| BUILDER-POR-POSTO | Fechada. Posto significa lotação cadastral. `app/docs/BACKLOG.md:1909`. |
| POSICAO-FERIAS-ATE-A-DATA | Fechada. Trata do saldo em data histórica. `app/docs/BACKLOG.md:1218`. |
| PARAMETROS-SEM-EFEITO-16-CAMPOS | O124 efetivamente manda consumir o campo médico. `app/docs/BACKLOG.md:1425`. |

O motivo do aval é parcialmente confirmado. O contexto atual contém blocos gerais incondicionais e funções selecionadas conforme a pergunta. — `mensageria/nucleo/ferramentas.py:372-434`.

As três primeiras esperas estão registradas como obras abertas na cópia. — `app/docs/BACKLOG.md:3050,3052,3054`.

A CENTRAL-DE-ACAO aparece com a etapa de leitura pousada e o mapa das etapas seguintes registrado. A abertura específica da CENTRAL-DE-ACAO-GAVETA permanece [nao verificado]. — `app/docs/BACKLOG.md:3047-3048`; `app/docs/CORTES.md:2007`.

Os números da MEDIDA e do IMPACTO em produção permanecem [nao verificado].

### O3 — Ausências, raiz e dias

`ausencias_do_dp` efetivamente usa o juiz de vigência e exclui férias e rejeitadas. A divergência histórica com a tela permanece documentada no próprio código. — `app/ponto/turnos.py:3473-3522`.

`linha_do_tempo` devolve uma linha por raiz, incluindo sua duração, documento e situação. Existe teste do lançamento de 14 dias representado por raiz e filhas. — `app/ponto/services/dia_decidido.py:625-685`; `app/ponto/tests/test_linha_do_tempo.py:49-61`.

**Atenção ao construtor.** A representação legada pode ter uma filha dentro do período e a raiz fora dele. O catálogo precisa identificar a raiz pelas linhas alcançadas por `ausencias_do_dp`, conforme o item (3), reaproveitando a autoridade do histórico para os dados do lançamento. O próprio relatório em lote atualmente recorta pelas datas da raiz. — `app/ponto/models.py:806-810`; `app/ponto/services/atestados_lote.py:46-65`.

O corte AUSENCIAS-DRAWER-E-LOTE continua proibindo montagem própria de janela, efeito e dias. A contagem autorizada pelo aval deve permanecer uma agregação da fonte existente. — `app/docs/CORTES.md:526`; `app/docs/LEIS.md:60`.

### O4 — As quatro permissões existem

| Ação | Declaração existente |
|---|---|
| `ver_ausencias` | `app/core/ia_acoes.py:32` |
| `ver_ferias` | `app/core/ia_acoes.py:30-31` |
| `ver_escalas` | `app/core/ia_acoes.py:34-37` |
| `ver_cadastro` | `app/core/ia_acoes.py:47-50` |

As quatro também constam nas migrations do catálogo de permissões. Nenhuma ação nova é necessária. Se outra surgir, a sua nomeação exige decisão do Ronald. — `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8`; `0037_acoes_folha_ferias_comunicados.py:8`; `0038_acoes_classe2_residuais.py:8-12`; `app/core/ia_acoes.py:11-17`.

`tem_acao` com várias ações significa OU. Cada assunto combinado precisa da sua própria autorização. O recorte de `get_colaboradores_visiveis` também é obrigatório. — `app/colaboradores/mixins.py:238-266,322-332`.

A autorização do arquivo do catálogo deve seguir a ação do assunto prevista no aval. O Gerador e o lote de atestados possuem portas próprias, com permissões diferentes. — `app/relatorios/views.py:21-24,349-354`.

### O5 — Nomes e alcance dos leitores

Todos os nomes indicados no aval existem.

| Função ou conjunto | Alcance efetivo |
|---|---|
| `ausencias_do_dp` | Janela e pessoa opcional. `app/ponto/turnos.py:3473`. |
| `ferias_na_janela` | Agendamentos que cruzam a janela, excluindo cancelados. `app/ferias/services.py:49-56`. |
| `situacao_de_ferias` | Saldo atual, períodos, agendamentos e avisos. `app/ferias/situacao.py:138-171,299-305`. |
| `vinculo_do_dia` | Vínculo pela célula geradora e vigência. `app/escala/alimentacao.py:240-298`. |
| `TIPOS_MEDICOS` | Conjunto vivo derivado do cadastro. `app/ponto/catalogo/ausencias.py:371-392,472`. |
| `diagnostico_escala` | Uma pessoa, com janela configurável. `app/ponto/services/diagnostico_escala.py:115-145`. |
| `propostas` | Uma ou várias pessoas, proposta por vínculo. `app/escala/services/propositor.py:382-441`. |
| `avisos_de_agendamento` | Avisos para uma data e duração propostas. `app/ferias/situacao.py:309-355`. |
| `evento` | Auditoria, com propagação de erro quando `estrito=True`. `app/core/observ.py:94-152`. |

O cadastro do Gerador representa o cadastro atual. A posição histórica de saldo de férias também continua indisponível. O período solicitado precisa respeitar a semântica de cada assunto. — `app/relatorios/views.py:1392-1403`; `app/docs/BACKLOG.md:1218`.

### O6 — Ordem do item (4) e golden

A última frase do item (4) estabelece a exceção necessária à ordem geral. Ela preserva, entre outros, estes destinos.

- Procedimento de vínculo e atestado parcial. — `eval/golden.py:72-80`.
- Ficha com escala e posto. — `eval/golden.py:176-178`.
- Avisos de férias. — `eval/golden.py:208-211`.
- HE em 12x36. — `eval/golden.py:285-287`.
- Homônimo e diagnóstico de escala. — `eval/golden.py:309-327`.

A preservação precisa valer pela intenção da pergunta, incluindo suas variações em português.

Também permanece o comportamento da ação em andamento. Outra pergunta recebe resposta, mantém a ação aberta e apresenta o lembrete. — `app/core/views_ia.py:908-936`.

### O7 — Pessoa e período

A busca atual admite matrícula e referência interna. O catálogo precisa limitar sua entrada aos identificadores autorizados no aval, reutilizando o mecanismo de busca com o universo visível previamente delimitado. — `app/core/busca.py:116-149`; `CLAUDE.md:126`.

A regra escrita de dia ou faixa sem mês pode ser implementada para os períodos livres pedidos pelo administrador. Competência continua sendo a janela definida pela empresa. — `app/docs/LEIS.md:125,132`.

### O8 — Arquivo, segurança e front

O Gerador produz CSV e PDF como attachment. O título do PDF e os nomes dos arquivos estão fixados em colaboradores. A seleção vazia atualmente retorna todas as colunas. — `app/relatorios/views.py:1474-1500,1535-1561`.

A lista permitida deve ser aplicada antes da montagem do documento e a permissão deve ser novamente julgada na porta do download. [nao verificado]

Há um portão adicional de front a cumprir. O copiloto atualmente insere a resposta com `textContent`, e o arquivo exigirá uma saída clicável. O partial integra a casca base. — `app/templates/core/_copiloto.html:157-188`; `app/templates/base.html:418`.

Continuam exigidos o botão PDF padrão e o smoke de clique aplicável antes do pouso. A prova de produção posterior do Ronald pode coexistir com esse rito. — `app/docs/LEIS-UI.md:95-115`; `.claude/skills/front-ui/SKILL.md:15-17`.

### O9 — Conselho de escala

A porcentagem já é calculada por `_casamento`. O propositor devolve `casa_hoje`, `casaria`, `dias_batidos`, motivo e identificação do vínculo. A recusa cala a assinatura da mesma proposta por 30 dias. — `app/escala/services/propositor.py:235-242,308-377,539-590,653`.

A proposta existente é recalculada no preview e no sim. O estado em andamento pode guardar a assinatura, conforme a L-042. — `app/core/views_ia.py:579-601,637-654`; `app/docs/LEIS.md:92`.

Uma ressalva à justificativa da dispensa. A DIA ainda distingue `parear_turnos` e `turnos_de_batidas` da referência do juiz. A completude do propositor foi atribuída à bateria do v3. A melhora automática de ambos após a DIA permanece [nao verificado]. — `app/docs/CORTES.md:1231,1606-1612`.

### O10 — Conselho de férias e limites do aval

Os padrões da ação atual conferem. Período mais antigo com saldo e até 30 dias. — `app/core/views_ia.py:502-521`.

`avisos_de_agendamento` devolve avisos, inclusive de colisão. A decisão definitiva permanece na porta de escrita. — `app/ferias/situacao.py:309-355`; `app/ferias/services.py:337-357`.

A ordenação por avisos, colegas ausentes e proximidade é uma preferência de apresentação expressamente autorizada. Deve contar pessoas distintas e preservar a decisão da porta existente. — `x_1_aval.txt:16`; `CLAUDE.md:14-16`.

O corte **FRAC5-SO-O-QUE-O-CORTE-MANDOU** continua vigente. A cura da recusa de frações menores de cinco dias permanece guardada e exige outro corte. — `app/docs/CORTES.md:705`; `app/docs/BACKLOG.md:806`.

### O11 — Consistência interna e auditoria

Os quatro pontos de possível contradição interna conferem.

- A exceção do golden resolve a precedência do item (4). — `x_1_aval.txt:12`; `eval/golden.py:72-80,176-178`.
- Os quatro casos de origem cabem em contagens, datas, descrição e porcentagens, dentro dos limites de informação pedidos. — `x_1_aval.txt:8,21`; `app/escala/services/propositor.py:235-242`.
- O conselho de férias permanece sugestão, sujeito às regras existentes. — `app/ferias/situacao.py:309-315`.
- A escrita de auditoria, diário e pedido em andamento está expressamente autorizada como exceção à leitura de negócio. — `x_1_aval.txt:17,21`; `app/core/observ.py:94-152`.

A auditoria estrita precisa estar efetivamente gravada antes da entrega do arquivo. Também cabe projetar os dados de saúde antes da serialização, pois o histórico contém a descrição livre e a instância completa da ausência. — `app/ponto/services/dia_decidido.py:678-685`.

### O12 — Diário, madrugada e chamadores

`contexto_do_chat` tem como chamadores as duas portas da mensageria, o harness e o investigador. — `mensageria/nucleo/views.py:101,146`; `eval/harness.py:38`; `eval/investigador.py:35,61,128`.

O diário deriva as ferramentas das chaves do contexto. Registrar o assunto evita a falha `sem_ferramenta`. Os demais critérios legítimos de falha continuam aplicáveis. — `mensageria/nucleo/diario.py:105-149`.

O harness atual mede oráculo, endpoint e contexto real. Os quatro novos casos precisam de um percurso de avaliação que termine no pedido estruturado, conforme o aval. — `eval/harness.py:64-86`.

### O13 — Cruzamento de arquivos e rito

Além das obras já nomeadas pelo aval, encontrei estas candidatas à conferência de arquivo em comum.

| Obra | Cruzamento |
|---|---|
| **IA-DOMINIO-POR-FERRAMENTA** | `app/core/ia_acoes.py`. Segue registrada para depois do 20/20. `app/docs/BACKLOG.md:832`. |
| **EXAME-NOTURNO-SEM-VEREDITO** | `eval/noturno.py` e percurso do harness. Registrada sem abrir. `app/docs/BACKLOG.md:1419`. |
| **SUITE-DO-NUCLEO-ENTRA-NA-REGUA** | Testes da mensageria e sua certificação. Registro de entrega em raia. `app/docs/BACKLOG.md:1348`. |

A CONTADOR-ELEGIVEIS-DA-11 e a O30-F3-CONSTRUIR estão corretamente incluídas no item (11). — `app/docs/BACKLOG.md:2451,2712`.

IA-LEITURAS-LENTAS e IA-RESPONDE-INDISPONIVEL constam fechadas. Convém preservar os comportamentos entregues. — `app/docs/BACKLOG.md:1418,2773`.

O dossiê precisa fechar o censo pelos arquivos efetivamente previstos, incluindo as raias em andamento, antes da abertura do construtor. A regra exige arquivo em comum, independentemente da família do código. — `.claude/skills/raias-e-pouso/SKILL.md:36-40`; `.claude/skills/fila-e-dossie/SKILL.md:29-34`.

A suite precisa cobrir também a mensageria. O registro de dívida da SUITE-DO-NUCLEO documenta essa fronteira. — `app/docs/BACKLOG.md:1348`.

## NAO VERIFICADO

- As 1.256 conversas, as 117 automáticas e as três humanas. [nao verificado]
- O impacto real de zero colaboradores, minutos e competências. [nao verificado]
- O corte CENTRAL-DE-ACAO-GAVETA-RESOLVE-2512-2355 e seu estado atual. [nao verificado]
- O conteúdo do pacote Haiku_WK_GOV_v1_2. [nao verificado]
- A relação definitiva de arquivos das cópias em voo. [nao verificado]
- Os tempos das quatro perguntas de origem e o comportamento do modelo em produção. [nao verificado]

**Destino:** aval conferido para registro. A abertura do construtor depende do dossiê e das condições de QUANDO. — `CLAUDE.md:255-283`; `.claude/skills/fila-e-dossie/SKILL.md:29-34`.

## 26/12 01:09 · sessao abab92b6ea1c · CENTRAL-DE-ACAO · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | observacoes 12 | proximo: devolver os tres pontos ao chat e seguir os itens sem divergencia | onde: app/docs/LEIS-UI.md:56

## DIVERGENCIA

### D1 — Item (4), aviso de espera

- **Aval:** incorpora somente a parte da data digitada do item (8) da CENTRAL-DE-ACAO-AJUSTES. [nao verificado — literal do anexo fornecido]
- **Regra viva:** “Toda acao que passa de um segundo trava o proprio botao e diz o que esta fazendo”. `app/docs/LEIS-UI.md:56-60`.
- **Conflito:** a troca de filtro sem aviso de espera já é um defeito registrado. A leitura atual leva entre 23,4 e 24,8 segundos sem filtro. O aval modifica justamente essa operação, sem dispensar a L5. `app/docs/BACKLOG.md:3049`, `app/docs/RELATO.md:2740`.
- **Saída:** incorporar também o aviso de espera do item (8), ou dispensar expressamente a L5 nesta fatia.

### D2 — Item (7), leitura final

- **Aval:** “a leitura final so se o diff cair em mao unica”. [nao verificado — literal do anexo fornecido]
- **Regra viva:** “obra MAO DUPLA [...] tem a verificacao FINAL pelo Codex verificador [...] no lugar do opus final”. Concorrência, schema e multi-tenant também exigem opus final. `.claude/skills/cura-e-selos/SKILL.md:55-57`.
- **Conflito:** a leitura literal elimina a verificação final da mão dupla, embora o rito normal a exija.
- **Saída:** explicitar que o **opus final** segue o PRINCIPIO e que a verificação final da mão dupla continua pelo Codex. `CLAUDE.md:175-178`.

### D3 — Pronto, soma das linhas

- **Aval:** “a soma dos casos das linhas, o caso mais os Outros casos, igual a pilula do lado e do motivo no periodo”. [nao verificado — literal do anexo fornecido]
- **Regra viva:** “O numero exibido sai do MESMO queryset que produz a lista e a acao”. `app/docs/LEIS-UI.md:12-15`.
- **Conflito:** com GPS escolhido, a lista contém somente GPS, enquanto a pílula Resolver continua contando todos os motivos. A paginação também limita as linhas visíveis a 50 pessoas. A igualdade simultânea exigida pelo Pronto é incompatível com o Proibido de mudar essas contas. `app/chamados/views_resolver.py:61-74`, `app/chamados/views_resolver.py:95-97`, `app/chamados/tests/test_resolver.py:174-178`.
- **Saída:** somar todas as páginas do lado para conferir a pílula do lado. Com motivo escolhido, conferir a soma contra a pílula desse motivo.

## OBSERVACAO

**1. Largura.** `hx-view-full` existe e é utilizado pela Central. A Resolver e a Gestão de campo usam `hx-view-lg`. A troca pedida é compatível com o padrão existente. `app/static/css/hasner-ponto.css:292-293`, `app/templates/chamados/painel_gestao.html:7`, `app/templates/chamados/resolver.html:6`, `app/templates/core/painel_campo.html:6`.

**2. Supervisor e praça.** `donos_dos_postos` já recebe IDs em lote, devolve o supervisor por posto ativo e exclui supervisores desligados. É efetivamente o leitor da Gestão de campo. Praça e posto já estão carregados nos casos da lista. `app/colaboradores/services/estrutura.py:145-160`, `app/core/views_supervisao_campo.py:24-38`, `app/core/views_painel_campo.py:91-98`, `app/chamados/services/resolver.py:41-50`.

**3. Folha — a principal dificuldade técnica do item (2).**

- `competencia_do_chamado` existe e devolve dia, mês, ano e fonte pelo fato datado mais recente, incluindo perguntas vivas e ausência. `app/chamados/juizes.py:2651-2673`.
- A forma em lote existente, `chamados_de_folha_paga`, devolve somente os IDs dos chamados pagos. Ela inclusive dispensa o julgamento de perguntas que poderiam mudar a competência sem mudar a condição de folha paga. `app/chamados/juizes.py:2676-2715`.
- Portanto, a nova coluna exige ampliar a leitura da autoridade existente. O retorno atual não basta para preencher Folha. O teste de equivalência existente confirma a condição de pagamento por competência. `app/chamados/tests/test_resolver.py:234-255`.
- Outros leitores do juiz singular são a porta de renascimento do chamado e o serviço de tranca de competência. `app/chamados/models.py:1141-1145`, `app/chamados/services/competencia_trancada.py:81-105`.
- Na HE, o mês e o ano estão disponíveis no recorte original, antes da montagem do caso. Devem viajar com o caso. `app/chamados/services/resolver.py:61-73`.

**4. Demais colunas e custo.** A última resposta já é selecionada em lote. Seu instante vem da mesma pergunta selecionada. A abertura do chamado e o dia da HE também já estão disponíveis. Esperando há pode ser uma apresentação desses fatos, respeitando o dia local e a L-130. `app/chamados/services/resolver.py:47-73`, `app/chamados/services/resolver.py:136-156`, `app/docs/LEIS.md:153`.

A leitura exata da competência merece atenção especial no teste de consultas. `_dias_com_pergunta_viva` hoje carrega por blocos do calendário, e o número de blocos pode crescer com a diversidade de datas. O teste de 1 e 50 pessoas deve incluir datas e competências diferentes. `app/chamados/juizes.py:2718-2753`.

**5. Frases de O que falta e Chegou e viu.** A gaveta desta cópia ainda usa resposta ou título na lista de casos, assunto e descrição no detalhe, e `_gps` para exibir o alerta. A função da gaveta nova não está disponível para conferência. `app/templates/chamados/partials/_resolver_pessoa.html:9-11`, `app/templates/chamados/partials/_resolver_pessoa.html:27`, `app/chamados/services/resolver.py:199-203`.

O corte CHEGOU-E-VIU existe. Determina frases específicas para ausência de registro, chegada e aparecimento na tela. Sua unidade é **pergunta**, enquanto a Resolver apresenta caso. Falta determinar qual pergunta representa um chamado com várias perguntas pendentes, reutilizando a autoridade dessa obra. O sinal colorido por pessoa permanece registrado para depois. `app/docs/CORTES.md:1991-1992`, `app/docs/CORTES.md:1997-2000`.

**6. Período de abertura.** `janela_anterior(data, empresa)` existe e respeita o corte cadastrado da empresa. Com corte 21, em 26/12/2026, o início da competência anterior é 21/11/2026. Os cortes efetivos das empresas em produção estão [nao verificado]. `app/ponto/janelas.py:22-45`, `app/ponto/janelas.py:48-84`.

O leitor oficial das empresas para a UI é `empresas_visiveis()`, que retorna empresas ativas e exclui as de diagnóstico. A função não recebe usuário. Não encontrei autoridade específica para o menor início das competências anteriores desse universo. A composição do menor início é uma escolha de apresentação dada pelo aval, apoiada nos juízes existentes. `app/colaboradores/queries.py:78-87`, `app/ponto/janelas.py:78-84`.

Com cortes diferentes por empresa, um piso global pode incluir dias de uma competência mais antiga de alguma delas. É consequência do recorte global solicitado. `app/ponto/janelas.py:22-45`.

**7. Quem mais lê os números.** A Central, o placar e o badge da navegação possuem caminhos próprios de leitura de `qs_vivos` e `particionar_verbos`. O período aplicado na Resolver pode mudar seus totais locais sem mudar esses leitores. `app/chamados/services/resolver.py:35-38`, `app/chamados/services/resolver.py:85-113`, `app/chamados/services/painel.py:229-231`, `app/core/context_processors.py:90`, `app/core/management/commands/lavrar_badge_navbar.py:39`.

A igualdade com a Central em **ver todos** precisa continuar separando chamados, folhas entregues e HE, conforme o contrato original. `app/docs/CORTES.md:1935-1937`.

**8. Filtro universal.** A casa já possui `de_data` e `ate_data`, inclusive para limites isolados. Exclui casos sem dia quando há período informado. Também usa `de` e `ate` para iniciais de nomes. O parâmetro antigo `dia` precisa continuar aceito nos links existentes. `app/core/filtro.py:34-42`, `app/core/filtro.py:68-101`, `app/core/filtro.py:193-199`, `app/chamados/views_resolver.py:86-88`.

**9. CENTRAL-DE-ACAO-AJUSTES.** A numeração confere integralmente no registro de 25/12.

| Item | Registro |
|---|---|
| (1) | Consulta por pessoa da HE |
| (2) | Nove segundos do juiz do dia |
| (3) | Cinco segundos da vida das perguntas |
| (4) | Posto ou praça perde o último caso |
| (5) | Distância GPS sem dizer que é do posto |
| (6) | HE 0 sem folha lida |
| (7) | Teste da dica Aberto em | [nao verificado]
| (8) | Aviso de espera e data digitada |
| (9) | Falha por arrasto no teste de folha paga | [nao verificado]

Fonte de todos os itens: `app/docs/BACKLOG.md:3049`. O registro também confirma que os itens 4 a 6 tiveram código guardado em `refs/rescaldo/central-volta2-larga`. A existência atual da ref está [nao verificado].

**10. Contrato de velocidade.** O item (6) respeita o desenho de projeção reconstruível, com fonte, escritor único, versão do juiz e reconstrução. A obra dona do programa é O-PROJECOES. Como o pedido atual é somente contrato, pode ser estudado antes da decisão de encaixe. `app/docs/PLANO-PADROES.md:10-11`, `app/docs/PLANO-PADROES.md:28-34`, `app/docs/BACKLOG.md:829`.

O contrato deve incluir a fonte de cada campo, idempotência, invalidadores, eventos de prazo e tratamento do atraso da projeção. Deve respeitar a L-121 e preservar o contrato do filtro universal ao migrar o recorte para SQL. `app/docs/LEIS.md:144`, `app/docs/LEIS-UI.md:68-75`, `.claude/skills/crons-e-tabuleiro/SKILL.md:11-15`.

A projeção de 46 mil casos em teste é uma exigência futura do aval. O desempenho de uma tabela ainda não construída está [nao verificado]. [nao verificado]

**11. Obras que cruzam arquivos.**

- **E4D-PUREZA-CONSTANTE-DE-MODULO** tem saldo registrado especificamente em `app/chamados/juizes.py`, arquivo provável da ampliação da competência em lote. `app/docs/BACKLOG.md:2456`.
- **E4C-F5-FILA-OPUS-B0935-COMENTARIO** tem uma correção documental destinada ao próximo marco que tocar esse mesmo arquivo. `app/docs/BACKLOG.md:2508`.
- **E4CAL-P3-LEITURA-ESCREVE** registra defeito anterior também alcançado pela abertura da Resolver. O sítio identificado é `chamados/services/materializacao.py`. É uma dependência de comportamento, sem cruzamento de arquivo de construção demonstrado. `app/docs/BACKLOG.md:1024`.
- FOLHA-GESTAO, SUPERVISORES e PERGUNTA estavam em andamento na cópia de 25/12. O registro das quatro obras dizia que não havia arquivo em comum naquela configuração. Isso precisa ser reconferido para o novo diff. `app/docs/RELATO.md:2822`, `app/docs/RELATO.md:2842`.

O cruzamento exato das cópias atualmente vivas está [nao verificado]. A regra de raia julga arquivo em comum. `.claude/skills/raias-e-pouso/SKILL.md:36-40`.

**12. Pronto e portões.** Devem ser nomeadas as mudanças dos testes existentes: [nao verificado]

- Soma com Central — `app/chamados/tests/test_resolver.py:161`.
- Resposta da HE — `app/chamados/tests/test_resolver.py:261`.
- Resposta do Pedido — `app/chamados/tests/test_resolver.py:353`.
- Posto ou praça sem casos — `app/chamados/tests/test_resolver.py:323`.
- Alcance da gaveta e propagação do período — `app/chamados/tests/test_resolver.py:335-343`.

Se a ampliação da competência tocar o arquivo do juiz registrado, o rito deve considerar a classificação de mão única. `app/core/juizes.py:309`, `bin/mao_unica.py:263-284`.

A dispensa do smoke do Ronald é compatível com a etapa anterior para alteração localizada na tela. Caso a implementação toque JavaScript compartilhado, service worker ou template base, permanece o portão específico das duas cascas. `app/docs/CORTES.md:1944`, `.claude/skills/front-ui/SKILL.md:15-16`.

## ITENS QUE SEGUEM

| Item | Parecer | Fundamento |
|---|---|---|
| (1) Largura | **Sem divergencia** | `app/templates/chamados/painel_gestao.html:7` |
| (2) Colunas | **Sem divergencia** | `CLAUDE.md:14-16`, `app/chamados/juizes.py:2651-2673` |
| (3) Período | **Sem divergencia** | `app/core/filtro.py:193-199`, `app/docs/LEIS.md:77` |
| (4) Ajustes | Divergência parcial D1. Os demais ajustes seguem. | `app/docs/BACKLOG.md:3049` |
| (5) Desenho | **Sem divergencia** | `.claude/skills/front-ui/SKILL.md:11-12` |
| (6) Contrato | **Sem divergencia** | `app/docs/PLANO-PADROES.md:11` |
| (7) Rito | Divergência parcial D2. | `.claude/skills/cura-e-selos/SKILL.md:55-57` |
| Registrar | **Sem divergencia** | `CLAUDE.md:212-215` |
| Proibido | **Sem divergencia** | `app/docs/CORTES.md:1943`, `CLAUDE.md:14-16` |
| Pronto | Divergência parcial D3. | `app/chamados/tests/test_resolver.py:174-178` |

A exceção da consulta por pessoa da HE havia sido concedida somente à etapa anterior. O novo aval volta a autorizá-la expressamente até a lista pronta. `app/docs/PROMPTS.md:4401-4403`, `app/docs/RELATO.md:2721`.

## ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| (1) Já faz? | **Parcialmente.** A tela existe, mas ainda não oferece as colunas e o período pedidos. `app/templates/chamados/resolver.html:16-16`, `app/templates/chamados/resolver.html:40-53`. |
| (2) Quanto afeta? | Declarados no anexo 581 colaboradores, 5.337 casos, 0 minutos e nenhuma competência financeira. A etapa anterior também registrou 581 colaboradores e 0 minutos. `app/docs/CORTES.md:1932`. Universo atualizado, dias afetados e medida independente [nao verificado]. |
| (3) Cabe em saída existente? | **Não.** A Resolver existente é a própria tela que recebe os ajustes. O objetivo é melhorar sua leitura e navegação. `app/chamados/views_resolver.py:84-104`. |
| (4) Depende de juiz em obra? | **Sim, como leitora do dia.** A entrada anterior já admitiu a leitura da autoridade publicada enquanto a DIA-DA-BATIDA-JUIZ-UNICO permanecia viva. O mesmo fundamento vale enquanto esta fatia preservar o juiz e sua regra. `app/docs/RELATO.md:2684`, `app/chamados/juizes.py:177-205`. |
| (5) Apetite | **Tem teto escrito.** Duas voltas depois da primeira leitura, com uma correção adicional expressa para erro de regra da casa apanhado exclusivamente pela suite. Compatível com o teto definido pelo próprio Ronald. `CLAUDE.md:277-283`. | [nao verificado]

## NAO VERIFICADO

- O literal do aval anterior CENTRAL-DE-ACAO-GAVETA-RESOLVE-2512-2355, incluindo seu item (10) a).
- O commit `1a1e9fd03ec031abe805a8a1e1d70f7c00972df5` e as duas refs de rescaldo. A cópia não possui metadados Git.
- A função da frase da gaveta nova e sua compatibilidade literal com o Proibido.
- A implementação pousada da PERGUNTA-CHEGOU-E-VIU.
- A prioridade escrita no CODEX-VOLTOU-2612-0045.
- Os números da sonda de 25/12 às 23:30, os cortes efetivos das empresas e a primeira linha resultante do período.
- Os diffs das obras em andamento depois do registro de 25/12.

**Destino:** os três pontos divergentes voltam ao chat. Os demais itens podem seguir nos limites do aval, após os respectivos pré-requisitos e a conferência da entrada pela árvore atualizada. `CLAUDE.md:31-32`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

## 26/12 01:06 · sessao 57a80a4d0056 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: medir o candidato na sombra e decidir o alcance da cura | onde: app/ponto/turnos.py:1474

# DIA-DA-BATIDA-JUIZ-UNICO — Contrato da cura do juiz

## 1. Pessoas e limite de impacto

São **17 pessoas distintas nos 27 casos**, pela união dos identificadores de `x_2_item2.md` e `x_3_compara2.md`. A conferência independente em produção está [nao verificado].

| Pessoa | Dia da jornada em 2026 | Casos |
|---|---|---|
| col174 | 14/11 | 86 |
| col220 | 10/11, 19/12 | 96, 98 |
| col382 | 17 a 20/12 | 162–165 |
| col474 | 17 a 21/12 | 203–207 |
| col922 | 18 e 20/12 | 325, 326 |
| col087 | 25/10 | 359 |
| col202 | 26/11 | 384 |
| col217 | 29/09 | 385 |
| col263 | 02/12 | 394 |
| col297 | 24/10 | 397 |
| col502 | 01/10 | 418 |
| col532 | 26/09 | 421 |
| col788 | 12/10, 09/11 | 444, 446 |
| col849 | 13/12 | 455 |
| col868 | 16/11 | 461 |
| col924 | 08/10 | 476 |
| col988 | 25/10 | 502 |

Fonte da tabela: anexos fornecidos x_2, x_3 e x_5, por número de caso. [nao verificado] em banco.

Considerando as competências dos casos, inclusive as explicitadas em x_6:

| Competência | Pessoas distintas dos 27 |
|---|---:|
| 09/2026 | 0 |
| 10/2026 | 5 |
| 11/2026 | 7 |
| 12/2026 | 7 |
| 01/2027 | 1 |

Há **cinco pessoas com erro do juiz demonstrado batida a batida**. As demais ainda precisam da separação entre erro de geometria e erro de cálculo. [nao verificado] para a classe estrutural completa dos 13.

A contagem de 17, sozinha, não satisfaz a ENTRADA-DE-OBRA. É necessário medir os afetados pela causa, por competência, pela função real. Abaixo de dez pessoas, sem dinheiro errado exportado, cabe lista ao DP. `CLAUDE.md:250-269`, `app/docs/CORTES.md:851`.

### O que falta medir no dinheiro exportado

Quatro respostas por pessoa e competência:

- Gravado em `FechamentoMensal`. `app/ponto/models.py:403-435,479-480`.
- Recálculo com o juiz atual.
- Recálculo com o juiz candidato. Ambos pela porta real `app/ponto/services/fechamento.py:654-693`.
- Rubricas e valores do TXT efetivamente entregue. `app/folha/models.py:105-116`, `app/folha/export.py:310-320`.

O juiz da exportada é **`folha.export.competencia_entregue(empresa_id, mes, ano, registro=True)`**. Ele devolve a exportação vigente. `app/folha/export.py:670-710`, `app/core/juizes.py:345-353`.

Medir as cinco competências, de setembro a janeiro, para cada empresa de 1 a 4. O estado atual de exportação de cada uma e os valores efetivamente exportados estão [nao verificado].

---

## 2. Causa dos 14 casos

Os endereços principais do anexo continuam nos mesmos números de linha na cópia disponível. A identificação Git do HEAD em si está [nao verificado], pois a cópia não contém `.git`.

| Causa | Casos | Condição atual |
|---|---|---|
| C1 — ida da pausa próxima da borda | 86, 162, 163, 164, 165, 203, 204, 205, 206, 207, 326 | `_ds_pd > 90`, `app/ponto/turnos.py:1474` |
| C2 — volta da pausa próxima da borda | 325 | `_dn > 90`, `app/ponto/turnos.py:1480` |
| C3 — saída posterior absorvível pelo marco da pausa | 163, 164, especificamente a jornada de 19/12 | `not _absorvivel(_nx2)`, `app/ponto/turnos.py:1234-1239,1482` |
| C4 — volta gravada S, saída gravada E, ata abstida | 96, 98 | Retorno ao tipo gravado, `app/ponto/turnos.py:1389,1697` |

C1 e C3 aparecem nos mesmos números de caso porque alguns casos contêm duas jornadas. A competência de janeiro repete parte dos casos de dezembro. Fonte dos agrupamentos: x_4, P1 e P2. [nao verificado] em banco.

Depois de conhecida a causa da separação, a atribuição errada dos fragmentos decorre de três condições:

- Entrada do fragmento após o fim previsto. `app/ponto/turnos.py:308`.
- Véspera já ocupada por outro fragmento. `app/ponto/turnos.py:1283-1286`.
- Véspera de folga sem marcos no DNA. `app/ponto/turnos.py:1287-1289`.

**A cura deve acontecer antes dessas três condições**, reunindo as marcas que pertencem à mesma jornada. O gabarito do dia é L-085, `app/docs/LEIS.md:119`.

As proteções do dia da véspera têm finalidade própria e continuam necessárias. `app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:33,42`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65,149,160`.

---

## 3. Os 13 dias, um a um

Os anexos x_3 e x_5 oferecem os valores e o gabarito, mas omitem, para esses 13 dias, o conjunto completo de turnos efetivamente devolvidos pelo juiz. Isso impede atribuir todas as causas com certeza.

| Caso | Pessoa e dia | Gabarito em minutos | Classificação e causa provável |
|---|---|---|---|
| 359 | col087 25/10 | Atraso 23, antecipada 0 | **Conta.** Investigar tolerância e teto da pontualidade. `motor_calculo_v2.py:1205,2400`. |
| 384 | col202 26/11 | Trabalho 529, pausa 12 | **Valoração.** Piso de 15 minutos elimina a pausa da conta. `turnos.py:480-529`. |
| 385 | col217 29/09 | Trabalho 475, pausa 7 | **Valoração.** Mesmo piso, conferir também que a madrugada de 29/09 pertence a 28/09. `turnos.py:485-529,308`. |
| 394 | col263 02/12 | Trabalho 605, pausa 7 | **Valoração.** Mesmo piso. `turnos.py:485-529`. |
| 397 | col297 24/10 | Trabalho 421 | **Dia ou papel, a confirmar.** Investigar atribuição da madrugada anterior e fechamento da jornada com entrada do supervisor. `turnos.py:308,1389,1697`. |
| 418 | col502 01/10 | Atraso 5, antecipada 0 | **Conta.** Teto da pontualidade. `motor_calculo_v2.py:1205`. |
| 421 | col532 26/09 | Trabalho 285 | **Papel, a confirmar.** Saída registrada E, possivelmente dentro do raio da ata. `turnos.py:1389,1562`. |
| 444 | col788 12/10 | Trabalho 282, atraso 138 | **Dia, a confirmar.** Excesso compatível com cauda da jornada de 11/10 atribuída ao dia 12. `turnos.py:308,1283-1289`. |
| 446 | col788 09/11 | Trabalho 347, antecipada 61 | **Dia, a confirmar.** Investigar inclusão da madrugada pertencente a 08/11. `turnos.py:308,1283-1289`. |
| 455 | col849 13/12 | Trabalho 263, antecipada 157 | **Papel ou conta, a confirmar.** Investigar ausência da saída posicional e corte da conta. `turnos.py:1389,928`, `motor_calculo_v2.py:1205`. |
| 461 | col868 16/11 | Trabalho 637, atraso 23, antecipada 0 | **Conta.** O trabalhado do juiz coincide com a lei. Investigar distribuição da pontualidade. `motor_calculo_v2.py:1205,2400`. |
| 476 | col924 08/10 | Trabalho 559, atraso 0, antecipada 0 | **Papel, a confirmar.** Os 60,44 minutos do juiz correspondem aproximadamente ao vão da pausa. `turnos.py:1389,1480-1487,781-865`. |
| 502 | col988 25/10 | Trabalho 531 | **Papel, a confirmar.** Mesma suspeita: 61,92 minutos correspondem aproximadamente ao vão da pausa. `turnos.py:1389,1480-1487,781-865`. |

Todos os arquivos abreviados nessa tabela estão em `app/ponto/`. A passagem efetiva de cada caso pelos ramos indicados está [nao verificado].

Há uma distinção importante nos casos 384, 385 e 394. O próprio código declara que a pausa curta conserva a geometria e perde efeito na valoração. Alterar o pareamento para resolver esses minutos misturaria duas perguntas. `app/ponto/turnos.py:480-529`, `app/docs/LEIS.md:80`.

O caso 421 exige cuidado adicional. L-115 mantém expressamente a última E solta sem pausa fechada. L-087 pode decidir o papel pela ata. É preciso ver a resposta efetiva da ata nesse dia. `app/docs/LEIS.md:121,158`.

**Contrato de inclusão:** entram na cura os casos cuja sonda mostrar dia errado ou papel errado. Os seis dias classificados como conta ou valoração só entram se essa hipótese for derrubada pela leitura do turno real.

---

## 4. Menor mudança candidata

O candidato atua em duas funções de `app/ponto/turnos.py`:

| Função | Alteração |
|---|---|
| `parear_turnos`, linha 1177 | Reconhecer quatro marcas consecutivas de uma jornada contínua antes da absorção e da separação por proximidade de borda. |
| `_pares_marcados`, linha 781 | Reconhecer o par de pausa carimbado pela posição quando a volta foi registrada com tipo invertido. |

Para C1 e C2, a continuidade exige pausa dentro do limite existente e jornada inteira dentro do envelope existente. `app/ponto/turnos.py:65-92,1474-1487`.

Para C3, a saída posterior absorvível só ganha a exceção experimental quando a jornada cruza a meia-noite. Isso preserva a situação diurna de col301. `app/ponto/tests/test_pausa_deslocada.py:59-66`.

Para C4, a hipótese exige a figura E–S–S–E, ata abstida, começo de pausa reconhecível e saída próxima do fim previsto. O tipo gravado permanece como testemunho. O papel efetivo passa pela borda do turno. `app/ponto/turnos.py:43,873-895`, `app/docs/LEIS.md:121,158`.

O candidato abaixo passou por `git apply --check` na cópia. Aplicação efetiva, testes e resultado na frota estão [nao verificado]. [nao verificado]

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -862,4 +862,6 @@
         _par_misto = _marcado_nx and _ata_abriu_saindo
+        _par_posicional = (getattr(b, '_intra_posicional', False)
+                           and getattr(nx, '_intra_posicional', False))
         if (marcado and id(b) not in _bordas and id(nx) not in _bordas
-                and (_par_da_ata or _par_misto or (_tb == 'S' and _tnx == 'E'))
+                and (_par_da_ata or _par_misto or _par_posicional or (_tb == 'S' and _tnx == 'E'))
                 and nx.timestamp >= b.timestamp):
@@ -1291,3 +1293,4 @@
     _ult_iv_s = None  # S163: ultima S absorvida como intervalo do turno corrente
     papeis = [_papel_da_ata(b, papel_por_minuto) for b in bs]
+    saidas_continuas = set()
     for _i, b in enumerate(bs):
@@ -1331,4 +1334,41 @@
                 b._intra_dur = True
                 volta._intra_dur = True
-        _iv = getattr(b, "is_intervalo", False) or getattr(b, "_intra_dur", False)
+        # Pausa de uma jornada continua, com as quatro marcas presentes.
+        if (len(_ivm) == 2 and intra_max_s > 0 and cur is not None
+                and len(cur["batidas"]) == 1 and _i + 2 < len(bs)
+                and not borda_ata and not papeis[_i + 1][1]):
+            volta, fim = bs[_i + 1], bs[_i + 2]
+            ent = cur["entrada"]
+            bm = _bm_de(ent)
+            tipos = tuple((getattr(x, "tipo", "") or "").upper()[:1]
+                          for x in (b, volta, fim))
+            m = (marcos_por_dia or {}).get(data_local(ent.timestamp)) or bm
+            teto = min(cont_max_s, _teto_da_jornada(m, cont_max_s)[0])
+            gap = (volta.timestamp - b.timestamp).total_seconds()
+            total = (fim.timestamp - ent.timestamp).total_seconds()
+            if (len(bm) == 2 and ent.timestamp < b.timestamp < volta.timestamp < fim.timestamp
+                    and not _par_degenerado((b.timestamp - ent.timestamp).total_seconds())
+                    and not _par_degenerado((fim.timestamp - volta.timestamp).total_seconds())
+                    and 0 < gap <= intra_max_s and total <= teto
+                    and papeis[_i + 2] in ((None, False), ("S", True))
+                    and not _carimbada_como_miolo(fim)
+                    and not any(getattr(x, "_eco_flush", False) for x in (b, volta, fim))):
+                hi, hf = bm
+                noite = hi > hf and data_local(ent.timestamp) != data_local(fim.timestamp)
+                inversa = (noite and tipos == ("S", "S", "E")
+                           and _pa_b is None and papeis[_i + 1][0] is None
+                           and papeis[_i + 2][0] is None and _absorvivel(b)
+                           and gap >= PISO_INTERVALO_SEGUNDOS
+                           and _dist_marco(fim.timestamp, [hf]) <= 90
+                           and _dist_marco(fim.timestamp, [hf]) < _dist_marco(fim.timestamp, [hi]))
+                if ((tipos == ("S", "E", "S") and _pa_b in (None, "S", "X", "Xi")
+                     and papeis[_i + 1][0] in (None, "E", "X", "Xi")
+                     and (not _absorvivel(fim) or noite))
+                        or inversa):
+                    b._intra_dur = volta._intra_dur = True
+                    if inversa:
+                        b._intra_posicional = volta._intra_posicional = True
+                    saidas_continuas.add(_i + 2)
+        saida_continua = _i in saidas_continuas
+        _iv = not saida_continua and (getattr(b, "is_intervalo", False) or getattr(b, "_intra_dur", False))
         _ivm_b = _ivm_de(b)
@@ -1362,3 +1402,3 @@
                 _ult_iv_s = None
-        if not _iv and _ivm_b and cur is not None:
+        if not saida_continua and not _iv and _ivm_b and cur is not None:
             _di = _dist_marco(b.timestamp, _ivm_b)
@@ -1388,3 +1428,4 @@
         # `Xi` nem chega aqui -- o carimbo acima ja poe `_intra_dur` e o `_iv` a consome.)
-        t = ('X' if _pa_b == 'Xi' else _pa_b) or (getattr(b, "tipo", "") or "").upper()[:1]
+        t = ('S' if saida_continua else
+             (('X' if _pa_b == 'Xi' else _pa_b) or (getattr(b, "tipo", "") or "").upper()[:1]))
         if t == "X":
@@ -1473,3 +1514,3 @@
                 _ds_pd = _dist_marco(b.timestamp, _bm_pd) if _bm_pd else None
-                if _ivm and _i + 2 < len(bs) and (_ds_pd is None or _ds_pd > 90):
+                if not saida_continua and _ivm and _i + 2 < len(bs) and (_ds_pd is None or _ds_pd > 90):
                     _nx, _nx2 = bs[_i + 1], bs[_i + 2]
```

### Proteções

| Teste | Resposta esperada com o candidato | [nao verificado]
|---|---|
| `test_pausa_deslocada.py:46-52` | Continuam dois turnos. Os vãos são de 12h e 5h30, superiores ao teto de pausa. |
| `test_pausa_deslocada.py:54-57` | Continua exigindo saída posterior como prova de continuidade. |
| `test_pausa_deslocada.py:59-66` | Continua preservando o primeiro trecho fechado de col301. |
| `test_o280_bateria_da_lei.py:3858-3877` | A caracterização de dois turnos deve mudar. |
| `test_o280_bateria_da_lei.py:3879-3904` | O pino pela lei deve passar. |

Os resultados acima são previstos pela leitura do candidato. Execução dos testes [nao verificado]. [nao verificado]

---

## 5. Contraexemplo fora dos 27

Considere escala de 08:00 a 17:00, pausa declarada de 12:00 a 13:00, com marcas:

| Entrada | Saída | Entrada | Saída |
|---|---|---|---|
| 08:00 | 16:00 | 16:40 | 19:00 |

Se os dois períodos forem jornadas realmente distintas, o candidato poderá uni-los. A figura temporal satisfaz as condições de continuidade propostas. `app/ponto/turnos.py:65-92,1474-1487`.

Essa é uma limitação estrutural da informação disponível. Uma jornada com pausa e duas jornadas com descanso curto podem apresentar as mesmas quatro marcas. A existência de duas jornadas verdadeiras nesse exemplo é hipotética. [nao verificado].

A frota contém ainda um caso concreto adicional informado em x_4, col220, jornada de 12/11, com retorno S e saída E às 06:00 de 13/11. [nao verificado] em banco.

A medida deve listar todos os dias em que dois turnos passam a um, inclusive os dias sem mudança de minutos. Para cada um, conferir se há continuidade real ou duas jornadas. L-085, L-132 e L-099, `app/docs/LEIS.md:119,155,124`.

**Este é o primeiro bloqueio do contrato de construção.** O candidato é adequado para medir a classe. A preservação universal das duas jornadas ainda depende dessa classificação.

---

## 6. Testes RED [nao verificado]

| RED a escrever | Resposta da regra |
|---|---|
| 86, 325, 326 | Um turno fechado no dia de início, pausa reconhecida mesmo próxima da borda. L-085, `LEIS.md:119`. |
| 162–165 | Uma jornada por noite, inclusive a iniciada em folga e a de 19/12 cuja saída coincide com a região da pausa declarada. L-085, `LEIS.md:119`. |
| 203–207 | Cinco jornadas, cada madrugada pertencendo ao início correspondente, inclusive na virada de competência. L-085, `LEIS.md:119`. |
| 96 e 98 | E–S–S–E, pausa fechada e última E fazendo papel de saída. L-087 e L-115, `LEIS.md:121,158`. |
| 397, 421, 444, 446, 455, 476, 502 | RED individual após capturar o papel e o dia que o juiz efetivamente devolveu. [nao verificado]. |
| Contraexemplo de duas jornadas reais | Conservar os dois turnos quando a fonte permite distinguir a separação. L-132, `LEIS.md:155`, na hipótese de troca de vínculo. |

Os REDs dos casos reais devem usar a sequência completa de marcas, DNA e resposta da ata coletados pela sonda. Os anexos não contêm todos esses insumos. [nao verificado].

### Testes que já fixam comportamento errado [nao verificado]

- `app/ponto/tests/test_o280_bateria_da_lei.py:3853-3877` fixa o gêmeo F7e com dois pares, 630 minutos trabalhados, zero de pausa descontada, 60 de intrajornada indenizada e 90 de extra.
- `app/ponto/tests/test_o280_bateria_da_lei.py:3879-3904` contém o gabarito como `expectedFailure`. Um turno, 630 trabalhados, 30 de pausa descontada, 30 indenizados, 120 de extra.
- `app/ponto/tests/test_bug100_intra_da_autoridade.py:87-103` fixa o piso monetário da pausa curta. Esse comportamento pertence à discussão dos casos 384, 385 e 394, fora da alteração de geometria. L-031 complemento, `app/docs/LEIS.md:80`.

Proteções adicionais obrigatórias:

- Última E solta sem pausa fechada, ata dizendo E, saída fora do envelope e nenhuma batida perdida. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:260-324`.
- Pares declarados pela ata e veto ao desconto de trecho de trabalho. `app/ponto/tests/test_r1_pausa_de_autoridade_mista.py:116,191,214,292,309,354`.

---

## 7. Censo dos leitores

Censo textual das chamadas diretas em código de produto e comandos de administração, excluindo testes. [nao verificado]

### `turnos_do_colab`

47 pontos de chamada encontrados, com seis internos e 41 externos.

| Leitor | Resposta que poderá mudar |
|---|---|
| `app/chamados/juizes.py:459,2420` | Turno com saída e turno que cruza meia-noite. |
| `app/chamados/models.py:1413` | Premissa de falta ou turno aberto. |
| `app/chamados/services/disputa_emissao.py:803` | Órfão resolvido. |
| `app/chamados/materializacao.py:416,515` | Origem e total de abertos e órfãos. |
| `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:146` | Dia do fato. |
| `app/escala/servico_jornada.py:249,403` | Jornada completa e universo para falta. |
| `app/escala/regua_defesa.py:353` | Suspeita de deslocamento. |
| `app/escala/utils.py:1141,1608,1611` | Sobras, grade e ata. |
| `app/escala/detector_proposta.py:65` | Padrão de turnos completos. |
| `app/escala/services/impacto_troca.py:18` | Dias trabalhados. |
| `app/escala/services/escala_auto.py:87` | Mediana e pausa observadas. |
| `app/ponto/views.py:1610,3410` | Justificativa e regularização. |
| `app/ponto/nucleo.py:48` | Turno materializado, dia e bordas. |
| `app/ponto/turno_leitura.py:89,95` | Invariância de janela. |
| `app/relatorios/pdf_espelho.py:252` | Total de turnos. |
| `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:124` | Divergências por vínculo. |
| `app/colaboradores/services/drawer.py:50` | Presença recente. |
| `app/colaboradores/services/feriado_do_posto.py:474` | Jornada completa em feriado. |
| `app/ponto/services/passivo_s84.py:82` | Classe do dia. |
| `app/ponto/services/esmeril_espelho.py:125` | Assinatura dia/par. |
| `app/ponto/services/vigia_pareador_celula.py:99` | Divergência de bordas. |
| `app/ponto/services/teto_na_lista.py:68` | Pares separados pelo teto. |
| `app/ponto/services/bordas_realizado.py:66` | Realizado e aberto. |
| `app/ponto/services/justificativa.py:81` | Turno aberto a justificar. |
| `app/ponto/services/espelho.py:634` | Abertos publicados. |
| `app/ponto/management/commands/censo_fase_12x36.py:180` | Fase do ciclo. |
| `app/ponto/management/commands/e6_oraculo.py:172` | Insumos do oráculo. |
| `app/ponto/management/commands/verificar_nucleo.py:29` | Comparação vivo/gravado. |
| `app/ponto/management/commands/vigia_plantio_overnight.py:38` | Turnos materializados em folga. |
| `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88` | Emissão de cobrança. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:54` | Abandono. |
| `app/ponto/management/commands/dna_x_batida_real.py:69` | Comparação de marcos. |
| `app/ponto/management/commands/detectar_par_re

[truncado em 20000 de 51852 caracteres]

## 26/12 01:04 · sessao 956748604ef2 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 26/12 01:02 · sessao e69cee8303a9 · PERGUNTA-CHEGOU-E-VIU · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite inteira | onde: app/chamados/services/pergunta_no_aparelho.py:38

**Construção concluída.** Certificação dos testes pendente. [nao verificado] [nao verificado]

### Alterações

| Arquivo | Cura |
|---|---|
| `app/chamados/services/pergunta_no_aparelho.py:38` | Retirada a trava. Preservadas a leitura única, a inserção em lote e a primeira hora. |
| `app/chamados/models.py:5607` | `db_constraint=False`, mantendo `OneToOneField` e `CASCADE`. |
| `app/chamados/migrations/0062_pergunta_no_aparelho.py:17` | Mesma alteração na migration existente. |
| `app/api/views.py:2544` | Registro e retorno direto dentro de `transaction.atomic()`. Retorno conferido literalmente contra `0da974207`, descontada a indentação. |
| `app/chamados/tests/test_pergunta_chegou_e_viu.py:341` | Provas de concorrência, exclusão por queryset e ausência de FK física. |

### RED esperado

| Teste | O que acusa sem a cura | [nao verificado]
|---|---|
| `test_a_pergunta_presa_pelo_admin_nao_segura_o_aparelho:418` | Hora ausente durante a trava do admin. Exercita os dois kernels e Avisos, com `lock_timeout` de 1 segundo. |
| `test_a_pergunta_nao_tem_chave_estrangeira_no_banco:348` | FK física encontrada no catálogo. |
| `test_dois_aparelhos_dao_uma_linha_e_nenhum_erro:399` | Erro concorrente, duplicidade ou perda da primeira hora. Reforçado para exigir as duas horas imediatamente. |
| `test_apagar_a_pergunta_leva_a_linha_junto:341` | Linha órfã se retirado o `CASCADE`. |
| `test_resposta_que_nao_saiu_nao_conta:269` | Hora persistida após falha de montagem da resposta. Mantido integralmente nas cinco portas. |
| `test_quem_so_aponta_para_a_pergunta_nao_atrasa_a_hora:440` | Atraso causado por trava de chave. Mantido. |

Todos os testes desta tabela pertencem a `app/chamados/tests/test_pergunta_chegou_e_viu.py`. Seus resultados são [nao verificado].

### Mutantes para o Code

| Trecho curado | Mutante | Prova que deve morrer |
|---|---|---|
| `.order_by('pk').values_list(...)` | Reintroduzir `.select_for_update(skip_locked=True, no_key=True)` | Admin segurando a pergunta e catraca E1. `app/chamados/services/pergunta_no_aparelho.py:48` |
| `db_constraint=False` | `db_constraint=True`, isoladamente no modelo e na migration | Catálogo e definição do campo. `app/chamados/models.py:5607`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:17` |
| `on_delete=models.CASCADE` | `on_delete=models.DO_NOTHING` | Exclusão por queryset. `app/chamados/models.py:5607` |
| `ignore_conflicts=True` | `ignore_conflicts=False` | Concorrência e corrida determinística. `app/chamados/services/pergunta_no_aparelho.py:51` |
| `viu_em__isnull=True` | Retirar o filtro | Perda da primeira hora na corrida determinística. `app/chamados/services/pergunta_no_aparelho.py:54` |
| `with transaction.atomic():` | Retirar o bloco, conservando registro e retorno | Resposta interrompida deixa hora persistida. `app/api/views.py:2544` |
| `return Response({...})` | Atribuir a resposta a `resposta` e retornar a variável | Contratos do retorno direto. `app/api/views.py:2546` |

### Conferência

Sintaxe dos cinco arquivos e `git diff --check` conferidos. A inscrição da coluna na sombra já consta em `bin/sombra_regras_pessoais.py:236`.

RED, mutantes, suíte inteira e leitura final pelo opus permanecem [nao verificado]. A certificação deve usar um esquema de teste criado com a migration 0062 corrigida. [nao verificado]

## 26/12 01:01 · sessao b0a7564132ce · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: construir os quatro casos em uma volta, só testes | onde: app/docs/BACKLOG.md:1781

**Nenhum dos quatro itens sai.** A cobertura de S2, a contraprova sem aprovação, a publicação do calculador no col1023 e a condição de turno efetivamente fechado continuam pendentes. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:152`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114`, `app/ponto/tests/test_v3_pausa_l084.py:124`

## 1. S2 — intra no dia misto, competência 11

**Caso pela regra.** Fixture sintética de 06/11/2026, corte 21, escala comercial 6x1, jornada 07–14, pausa fixa 11–12, previsto 360 minutos. A folga trabalhada, já classificada, vai das 15 às 22, sem pausa. A lei manda conservar a intra indenizada da FT e somá-la à intra normal. `app/ponto/janelas.py:22`, `app/docs/PROMPTS.md:299`, `app/docs/LEIS.md:80`

| Batidas do período normal | Intra normal | Intra FT | Total pela regra |
|---|---:|---:|---:|
| E07 S14, pré-assinalada de 60 | 0 | 60 | **60** |
| E07 S11 E11:20 S14 | 40 | 60 | **100** |

Gabaritos derivados de `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80` e `app/docs/PROMPTS.md:299`.

**Porta e montagem.** Usar `criar_vinculo` e `criar_celula` do lote 2. Montar `ResultadoMes` com `periodos=[normal]`, `periodos_ft=[ft]` e ambos identificados em `dia_da_jornada`. Passar `particao_ft=([ft], [], [])` e `feriado_classificado=True` a `insumos_do_calculador` → `rubricas_por_dia`. Esta é a fronteira posterior à classificação consumida pelo fechamento da competência 11. `app/ponto/tests/test_v3_pausa_l084.py:29`, `app/ponto/motor_calculo_v2.py:297`, `app/ponto/services/fechamento.py:1524`, `app/folha/export.py:385`

Os vizinhos são S1, pela alimentação do calculador, e o teste de lavra de normal mais FT no mesmo dia. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:211`, `app/ponto/tests/test_dia_pago_soma.py:271`

**Hoje.** Previsão pela leitura de **0/0 minutos de intra**. A partição FT transporta trabalhadas e HE, a pausa agregada incorpora o vão de 14–15 e a atualização final das rubricas FT deixa a intra de fora. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/nucleo.py:127`, `app/ponto/calculador/regras.py:885`, `app/ponto/calculador/regras.py:1006`

- Dois `expectedFailure`, com 60 e 100 minutos, dono **ESTRUTURA · V3/O280**. `app/docs/LEIS.md:124`
- Gêmeos pela mesma montagem, cobrando intra atual de 0/0, trabalho normal de 360/400 e FT de 420 minutos. A medição dos novos gêmeos está [nao verificado].
- Mutantes-alvo: perder a intra FT, sobrescrever a intra normal pela FT e considerar o vão entre jornadas como pausa intrajornada. `app/ponto/calculador/nucleo.py:135`, `app/ponto/calculador/regras.py:885`

**Sonda.** Pessoa e data originais [nao verificado]. Uma vez identificadas, colher `CelulaDia` com DNA e ata, `EscalaColaborador`, `TipoEscala` em D, `Batida` de D−1 a D+1 e `DiaPago` motor/oráculo em D. A fixture sintética basta para certificar a composição após classificação. `app/escala/models.py:1793`, `app/escala/models.py:1007`, `app/escala/models.py:23`, `app/ponto/models.py:12`, `app/ponto/models.py:286`

## 2. col428 — 25/09/2026, justificativa sem aprovação

**Caso pela regra.** Competência 10, escala 12x36 de 07–19, pausa fixa 12–13, previsto 660. Conservar as quatro batidas nominais do lote 2. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:84`

- E08:11:55.869586
- S12:00:24.361984
- E13:00:27.219919
- S19:00:00

`app/ponto/tests/test_v3_justificativa_ate_previsto.py:89`

A grade realiza 589 minutos e deixa déficit de 71. Com justificativa aprovada, o abono pela regra é 71. Com justificativa pendente ou rejeitada, é **zero**. A aprovação é condição expressa do corte, e o modelo distingue os três estados. `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`, `app/ponto/models.py:135`

**Porta e montagem.** Reutilizar os auxiliares do lote 2 e reproduzir `_col428`, variando o status persistido de `Justificativa`, com `saida_informada=None`. Chamar `julgar_celula` → `grade_da_celula` → `recalcular_fechamento_mes` → releitura de `DiaPago` e `FechamentoMensal`. Conservar as asserções dos 660 previstos, 589 realizados, quatro marcos e turno fechado. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:30`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:44`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:84`

O vizinho direto é `test_lei_col428_abona_71_e_completa_o_previsto`, com seu gêmeo já existente. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114`

**Hoje.** Verde esperado, abono diário e mensal zero. O fechamento carrega exclusivamente justificativas aprovadas e o mapa financeiro atual credita ausência elegível. `app/ponto/services/fechamento.py:913`, `app/ponto/services/dia_pago.py:400`, `app/ponto/services/fechamento.py:1338`

A contraprova entra como teste verde, cobrando o estado sem aprovação e os valores `(0, 0, 0)` de abono diário, soma dos dias e mensal. Execução [nao verificado]. [nao verificado]

**Mutante-alvo.** Uma implementação que credita `max(0, previsto − realizado)` independentemente da aprovação, ou que aceita qualquer justificativa cadastrada, pagaria indevidamente 71 minutos. `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`

**Sonda.** A contraprova é uma variante sintética da foto aprovada já reproduzida no lote 2. Eventual testemunha real sem aprovação exigiria `Justificativa`, `Batida`, `CelulaDia`, `EscalaColaborador`, `TipoEscala` e `DiaPago`, col428, 25/09/2026, com as bordas de 24–26/09. Existência dessa testemunha real [nao verificado]. A variante sintética basta, pois isola exclusivamente a condição de aprovação exigida pela lei. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:34`, `app/docs/BACKLOG.md:2575`

## 3. col1023 — 06/11/2026, partição e calculador

**Caso pela regra.** Competência 11, 6x1 comercial, escala 14:40–23:00, pausa fixa 18–19, previsto 440. Batidas E10:00:07.385 e S18:20:57.797. As duas pontas distam aproximadamente 280 minutos dos marcos. `app/ponto/tests/test_v3_pausa_l084.py:77`, `app/ponto/tests/test_v3_pausa_l084.py:90`

- Trabalho do par **500,8402 minutos**.
- Desconto cadastral **zero**.
- Atraso e saída antecipada **zero**.
- Dia encaminhado a Cadastro x Realidade.

O corte nominal de 18/12 decide expressamente col1023. A L-084 antecede a janela de HE. O R3 garante o crédito dos pares fechados mesmo quando o turno permanece aberto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/docs/PROMPTS.md:250`, `app/docs/PROMPTS.md:1356`

**Porta e montagem.** Reproduzir `_apurar` do lote 2, incluindo as batidas da véspera. Conservar o `ResultadoMes`, os insumos, as rubricas e o período correspondente a 06/11. Exercitar janela ligada e desligada. `app/ponto/tests/test_v3_pausa_l084.py:90`, `app/ponto/tests/test_v3_pausa_l084.py:103`

Acrescentar duas provas.

### A. Partição da releitura

Chamar `periodo.reler`, com `regua_do_dia`, `marcos_por_dia`, `motivo_nao_julga_pontualidade` e `parciais_com_ponta_por_dia`, como na bateria O280. `app/ponto/tests/test_o280_bateria_da_lei.py:4033`

Cobrar:

- Um período no dia, identificado pelo mapa de jornada.
- `abertos=1`, `relidos=0`, demais contadores de recusa zero.
- Soma de `relidos + abertos + sem_carimbo + sem_dia + efetivo_invertido + par_duplicado` igual ao universo de períodos.
- Conservação dos 500,8402 minutos creditados.

`app/ponto/calculador/periodo.py:224`, `app/ponto/calculador/periodo.py:661`, `app/ponto/motor_calculo_v2.py:2982`, `app/ponto/tests/test_o280_bateria_da_lei.py:5456`

**Hoje.** Verde esperado para a partição. O motor credita o par fechado no período que continua aberto, e a releitura conta esse período em `abertos`. Medição da montagem [nao verificado]. `app/ponto/motor_calculo_v2.py:2914`, `app/ponto/calculador/periodo.py:661`

### B. Calculador

Chamar `insumos_do_calculador` → `rubricas_por_dia`. Cobrar a presença do dia 06/11 e **500,8402 minutos trabalhados**, com o par creditado conservado, desconto cadastral zero e publicação de CxR conforme o corte nominal. `app/ponto/tests/test_v3_pausa_l084.py:115`, `app/docs/PROMPTS.md:3996`

**Hoje.** A leitura indica que o calculador pode perder o dia inteiro:

1. A saída das 18:20 é absorvida como marca intermediária e o fechamento da pausa sem volta depende de batida posterior. `app/ponto/turnos.py:1348`, `app/ponto/turnos.py:1172`
2. O motor credita os trabalhados, mantendo `turno_aberto`. `app/ponto/motor_calculo_v2.py:2973`, `app/ponto/motor_calculo_v2.py:2982`
3. A alimentação recebe o período sem saída efetiva, o núcleo deixa de somá-lo e o dia fica fora do universo de rubricas. `app/ponto/calculador/alimentacao.py:96`, `app/ponto/calculador/nucleo.py:118`, `app/ponto/calculador/alimentacao.py:558`

**Pino:** `expectedFailure` para a publicação do dia e seus trabalhados, dono **ESTRUTURA · V3/O280**, pela perda do crédito R3. Gêmeo pela mesma montagem, cobrando 500,8402 no período e no `DiaPago` e ausência de D nas rubricas, se confirmada pela execução. O deslocamento cadastral em si tem dono CADASTRO. `app/docs/LEIS.md:124`, `app/ponto/tests/test_o280_bateria_da_lei.py:50` Medição do gêmeo [nao verificado].

**Mutantes-alvo.** Perder o contador de abertos, apagar o crédito de um par fechado, recortar a pausa cadastral em dia L-084 ou aplicar a janela antes da L-084. `app/ponto/calculador/periodo.py:661`, `app/ponto/motor_calculo_v2.py:2982`, `app/docs/PROMPTS.md:250`, `app/docs/PROMPTS.md:3996`

**Sonda.** A foto fornecida informa 440 previstos/realizados financeiros, 500,8402 trabalhados e 60 de intra. HE, CxR e condição de fechamento físico do turno na foto [nao verificado].

Colher exatamente:

- `Batida`, col1023, 07/11 até a primeira marca apurável posterior à saída de 06/11, com tipo, instante, aprovação e dia da jornada.
- `CelulaDia`, `EscalaColaborador`, `TipoEscala`, `Justificativa` e `DecisaoHE`, col1023, 05–07/11.
- `DiaPago`, motor/oráculo, col1023, 06/11, incluindo todas as rubricas HE, e `he_pendente_lavrado.apurar` na competência 11.

`app/ponto/turnos.py:1172`, `app/ponto/models.py:12`, `app/ponto/models.py:120`, `app/ponto/models.py:286`, `app/ponto/models.py:1322`, `app/ponto/services/he_pendente_lavrado.py:125`

A montagem do lote 2 basta para o caso do crédito de um par em dia aberto. A batida posterior é necessária para afirmar a reprodução integral do estado real na foto. `app/ponto/tests/test_v3_pausa_l084.py:97`, `app/ponto/turnos.py:1172`

## 4. L-084 — turno efetivamente fechado

**Caso pela regra.** Sintético de 06/11/2026, 12x36 diurno, marcos 07–19, pausa fixa 12–13, intervalo não indenizável, previsto 660. Batidas E10:30 S15:30. Ambas as pontas distam 210 minutos dos marcos e o par tem duração de 300 minutos, dentro do teto de fechamento. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:1265`

| Campo | Regra |
|---|---:|
| Trabalhado | **300 min** |
| Desconto cadastral de pausa | **0 min** |
| Atraso e antecipada | **0 min** |
| HE e intra indenizada | **0 min** |
| Cadastro x Realidade | **Publicado** | [nao verificado]

`app/docs/LEIS.md:79`, `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`

**Porta e montagem.** Auxiliares do lote 2, `turnos_do_colab` → `calcular_mes` → partição/releitura → calculador → lavra. Cobrar expressamente a saída real 15:30, `turno.aberto=False`, `periodo.turno_aberto=False`, limites efetivos do par e CxR identificado pelo dia e horários. `app/ponto/tests/test_v3_pausa_l084.py:29`, `app/ponto/tests/test_v3_pausa_l084.py:90`, `app/ponto/motor_calculo_v2.py:2376`

O vizinho F9c já contém a geometria e os valores financeiros. A extensão nova é provar o fechamento físico e a publicação explicitamente. `app/ponto/tests/test_o280_bateria_da_lei.py:3435`, `app/ponto/tests/test_o280_bateria_da_lei.py:4107`

**Hoje.** Verde financeiro previsto por leitura. A saída está a 150 minutos do marco intermediário mais próximo, fora da absorção de 90, e o juiz fecha o par. O motor deixa de descontar a pausa e a pontualidade dispara a L-084. `app/ponto/turnos.py:1363`, `app/ponto/turnos.py:1493`, `app/ponto/motor_calculo_v2.py:2189`, `app/ponto/motor_calculo_v2.py:2376`

Contudo, `realizado_do_dia` aplica a interseção da pausa fixa, com resultado estático de **240 minutos**. Cobrar também nessa porta os 300 pela regra. Se confirmada a divergência, pino com dono **ESTRUTURA · juiz da pausa L-084**, e gêmeo de 240 pela mesma montagem fechada. `app/ponto/turnos.py:739`, `app/ponto/turnos.py:757`, `app/docs/LEIS.md:124` Execução [nao verificado].

**Controles e mutantes.**

- E07 S19, com pausa pré-assinalada: 660 trabalhados, desconto de 60.
- E07 S12 E13 S15:30: 450 trabalhados, 210 de antecipada, atraso zero e CxR vazio.

O caso principal distingue a retirada da L-084 e a subtração indevida da pausa. O segundo controle distingue a troca de `and` por `or` no predicado das duas pontas. `app/docs/LEIS.md:113`, `app/docs/LEIS.md:118`, `app/ponto/tests/test_v3_pausa_l084.py:136`

**Sonda.** Identidade e data de caso fechado real [nao verificado]. Quando houver colNNN e D, colher `Batida` em D−1 a D+1, `CelulaDia` com DNA e ata, `EscalaColaborador`, `TipoEscala`, `Empresa`, `DecisaoHE` e `DiaPago` em D. O sintético basta para demonstrar o predicado das duas pontas com turno fechado. `app/docs/PROMPTS.md:1238`, `app/docs/PROMPTS.md:1265`

## Pedido ao construtor

**ARQUIVOS**

Quatro arquivos novos, conforme o contrato da bateria. `app/docs/BACKLOG.md:1781`

- `app/ponto/tests/test_v3_intra_dia_misto.py`
- `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py`
- `app/ponto/tests/test_v3_col1023_particao_calculador.py`
- `app/ponto/tests/test_v3_l084_turno_fechado.py`

**DECISÕES**

Uma volta. Gabarito da regra no docstring antes da montagem. Todo vermelho confirmado recebe pino, dono e gêmeo verde medido pela mesma porta. O sucesso inesperado deve cobrar a retirada do pino. `app/docs/LEIS.md:138`, `app/ponto/tests/test_o280_bateria_da_lei.py:50`

**LEITORES**

`turnos_do_colab`, `realizado_do_dia`, `periodo.reler`, `insumos_do_calculador`, `rubricas_por_dia`, `grade_da_celula`, `DiaPago` e `FechamentoMensal`. `app/ponto/turnos.py:757`, `app/ponto/calculador/periodo.py:541`, `app/ponto/tests/test_v3_pausa_l084.py:115`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:48`

**ESCRITORES**

Os quatro arquivos novos de teste. No banco isolado, as fixtures e as portas existentes `julgar_celula`, `recalcular_fechamento_mes` e `lavrar`. Escopo autorizado exclusivamente de testes. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:44`, `app/ponto/tests/test_v3_pausa_l084.py:120`, `app/docs/BACKLOG.md:1781`

**PERGUNTAS DE LEI**

Zero bloqueantes para os quatro casos. Uma questão residual se a certificação do col1023 incluir intra e HE:

- O aval nominal conserva a pausa sem desconto e manda valer o resultado da main. `app/docs/PROMPTS.md:3996`
- A L-031 e os avais posteriores determinam intra zero na pré-assinalada e desconto apenas do trecho alcançado. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:4175`, `app/docs/PROMPTS.md:4201`
- A L-097 disciplina a ausência de autorização de HE, enquanto a L-084 retira o dia da janela. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:250`

**Pergunta residual:** para o col1023, prevalecem os 60 minutos de intra da foto ou intra zero? Nesta segunda hipótese, qual a classificação dos 60,8402 minutos acima do previsto? A resposta específica dessas rubricas está [nao verificado]. Os 500,8402 trabalhados, desconto cadastral zero, partição e CxR têm gabarito definido. `app/docs/PROMPTS.md:3996`

O teto L-093 de S3 segue fora do S2 por decisão expressa. `app/docs/PROMPTS.md:4215`

**CASO-DE-ORIGEM**

- S2 sintético, comp. 11 → intra **60/100**. `app/docs/PROMPTS.md:299`
- col428, 25/09 → abono sem aprovação **0**. `app/docs/BACKLOG.md:2575`
- col1023, 06/11 → **500,8402** trabalhados e desconto cadastral **0**. `app/docs/PROMPTS.md:3996`
- L-084 fechado, sintético → **300** trabalhados, descontos **0**, CxR. `app/docs/LEIS.md:118`

**TETO:** uma volta, com testes focados, gêmeos, mutantes, suíte e selo do inventário. Os arquivos novos ficam fora do padrão `test_inventario_*.py`, cujo gerador exige etiqueta. `app/ponto/tests/test_o280_bateria_da_lei.py:50`, `bin/gerar_inventario.py:235`

Execução dos testes, medição dos novos gêmeos, mutantes e sondas adicionais [nao verificado]. Trabalho concluído em leitura, sem escrita no repositório. [nao verificado]

## 26/12 01:00 · sessao 943bdc7b442c · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: colher a conferencia do Haiku e, confirmada a volta do Codex, despachar PISTA-PESO | onde: app/docs/BACKLOG.md:2949

## DIVERGENCIA

Nenhuma divergência comprovada contra regra viva. Os nove pontos abaixo seguem dentro dos limites indicados.

## OBSERVACAO

**1. Item (1) — Prova primeiro.** Conforme. A regra vigente em caso de LIMITE manda aguardar o Codex, preservando os trabalhos independentes. A antecipação da chamada é autorizada pelo próprio corte. `app/docs/CORTES.md:1701-1704`.

**2. Item (2) — Dispensas.** Conforme. O PAINEL estabelece literalmente: “O que a fatia certificou dentro do prazo vale no pouso dela, mesmo depois; volta aberta depois disso e do Codex”. O novo aval amplia expressamente essa condição para as exceções nomeadas. Os tetos de voltas continuam aplicáveis. `app/docs/CORTES.md:1761-1763,1959,1980,1998`.

Continuam vigentes as demais restrições do LEITURA-VOLTA-AO-CODEX e do ESCALADA-OPUS-SUSPENSA até 30/12 18:00. `app/docs/CORTES.md:1652-1667`.

**3. Item (3) — Ordem.** Conforme, sem trocar o marcador. A DIA já integra o TEMPO3. A execução deve respeitar os três tempos e a precedência da fábrica. `app/docs/BACKLOG.md:8-10`.

- INTERVALO, SELOS-LENTOS, ESMERIL e LIMPEZA-3 estão encerradas. `app/docs/BACKLOG.md:2961,1545,3024,3028`.
- **PISTA-PESO tem passo de Codex antes da DIA:** pouso B, incluindo G1, e painéis. `app/docs/BACKLOG.md:2949`.
- REGISTRO-LIMPO também tem saldo para o Codex no TEMPO2. `app/docs/BACKLOG.md:2948`.
- CUSTO-DE-COORDENACAO espera o primeiro efeito real. O121 está encerrada. `app/docs/BACKLOG.md:3016,1414`.
- O dial registrado é de duas vagas. `bin/codex_vagas.conf:1`.

O saldo da V3 segue como conjunto de casos pela regra, em testes, sem alteração do motor. `app/docs/BACKLOG.md:1781`.

**4. Item (4) — Contrato da DIA.** Conforme. O corte anterior já autorizava medir em memória e reservava a construção e o `!` do motor à decisão do Ronald. `app/docs/CORTES.md:1611-1615`.

A cópia descartável atende à LEI-AKITA 10. A medição deve chamar a função real, preservando o juiz único. Nenhuma autoridade nova pode nascer sem o corte correspondente. `CLAUDE.md:29-34,74-76`.

Conferência dos números:

| Número do aval | Resultado |
|---|---|
| 14 de 346 casos | Confere. São 5 pessoas. `app/docs/RELATO.md:2215` |
| 13 de 162 dias | Confere nos registros complementares. `app/docs/RELATO.md:2217,2222` |
| 4 motor, 5 nenhum, 4 misto | [nao verificado] |

O BACKLOG:1945 registra os 14 erros do juiz, mas não detalha os denominadores nem a divisão dos 13 dias.

A decisão entre contrato e lista ao DP exige medir pessoas distintas e minutos por competência, estratificados pela causa. O limite de dez pessoas e a condição de dinheiro exportado seguem literais. `CLAUDE.md:250-269`, `app/docs/CORTES.md:851`.

Os saldos F e H permanecem estacionados pelo escopo deste corte. `app/docs/CORTES.md:1526`.

**5. Item (5) — Medida da PILHA.** Conforme como ensaio de desempenho em banco lateral. O commit real é necessário para medir o comportamento dos callbacks `on_commit`. A fila existente tem consumidor próprio. `app/ponto/services/fechamento.py:2428-2430`, `app/chamados/reconciliador.py:1654,1748-1767`.

Cuidados obrigatórios no roteiro:

- Banco `juliani_ref_*`, dentro do `sombra_db`, com identificação explícita do banco e contagem antes/depois. `CLAUDE.md:158-159`.
- Configuração da sombra, com execução e PostgreSQL confinados aos vCPU 4–7. `.claude/skills/infra-operacional/SKILL.md:14-17`, `bin/recursos.sh:40-41`.
- Se houver smoke por porta HTTP, permanece a exigência de `atomic()` com `raise`. Para executar esse smoke com commit persistente, seria necessária dispensa literal da L-077. `app/docs/LEIS.md:106`.

**6. Item (6) — Prioridade da sombra.** Conforme. A prova de disponibilidade é adquirir o `flock` em `logs/sombra.lock`. `bin/sombra_trava.sh:4-14`.

A sessão deve conferir os pousos pendentes pelo RELATO e pelos respectivos lançadores, além do portão `bin/sombra.sh --conferir`, que exige carimbo do dia, status OK e banco existente. `app/docs/RELATO.md:1114,1336`, `bin/sombra.sh:546-569`, `bin/deploy.sh:144-147`.

A disponibilidade da trava, isoladamente, não prova ausência de pouso esperando o ensaio. [nao verificado]

**7. IMPACTO.** Os números conferem integralmente com a fonte citada.

| Competência | Pessoas com minuto mudado |
|---|---:|
| 10 | 31 |
| 11 | 46 |
| 12 | 59 |

Fonte: `app/docs/BACKLOG.md:1945`, corroborada por `app/docs/RELATO.md:2222`.

O impacto de produção autorizado pelo novo aval é zero, condicionado à execução exclusivamente de leitura e medida isolada. A efetiva execução permanece [nao verificado].

**8. Proibido.** Conforme. Preserva a zona inviolável do motor, a competência exportada e a autorização prévia para construção. `CLAUDE.md:123,193-196`, `app/docs/LEIS.md:127`.

O encerramento da PILHA após duas voltas também permanece respeitado. O novo corte autoriza medida, sem reabrir construção. `app/docs/BACKLOG.md:826`.

**9. Pronto.** Conforme, com aplicação condicional do item (4). Se a medida ficar abaixo do limite, o entregável da DIA será a lista ao DP, conforme o LACO-MEDE-IMPACTO. `CLAUDE.md:250-253`.

Para o Haiku, a autorização de dossiê deve ser conferida contra o corte de 26/12. O registro anterior determina “sem vez antes do 20/20”. `app/docs/CORTES.md:904`.

## NAO VERIFICADO

- Literal do HAIKU-OPERADOR-PERGUNTA-2612-0020, SUPERVISORES-UMA-LINHA-2612-0020 e aval específico da CENTRAL-DE-ACAO-GAVETA, ausentes da cópia consultada.
- RC da primeira chamada, agendamento das 19:00 e estado efetivo das provas das quatro obras em 26/12.
- Disponibilidade atual da sombra e existência de pouso esperando o ensaio. [nao verificado]
- Divisão dos 13 dias em 4 motor, 5 nenhum e 4 misto, e dinheiro errado já exportado no universo da nova medida.

**Destino:** nenhuma divergência segura os itens do aval. Permanecem devidos a prova do item (1) e os portões expressos dos itens (4) a (6).

## 26/12 01:00 · sessao e5e692942a27 · PISTA-PESO · leitura · origem=Code

RESUMO: achado | proximo: reduzir o pouso B e fechar G1, paineis e medida | onde: bin/suite.sh:514

## 1. Pedidos e espera

| Data | Pedidos | Com resumo |
|---|---:|---:|
| 24/12 | 18 | 15 |
| 25/12 | 31 | 20 |
| 26/12 | 5 | 1 |
| **Total** | **54** | **36** |

Fonte: `x_1_pedidos.tsv:2-55`.

- **pista3:** 49 pedidos, 36 com resumo.
- **pista:** 5 pedidos, nenhum com resumo.
- Sem resumo: 54 − 36 = 18 pedidos. `x_1_pedidos.tsv:2-55`

**Custo fixo observado:** 28,551 segundos, medido no pedido `1224195025`: 986 − 957,449 = 28,551 s. `x_1_pedidos.tsv:14`

Apliquei a fórmula solicitada aos pedidos com resumo. Estes ultrapassaram dois minutos. [nao verificado]

| Pedido | Conta da espera em segundos | Minutos | Ocupante provável da pista3 | Outra pista |
|---|---|---:|---|---|
| `1224112844_d1c30c49` | 1857 − 895,803 − 28,551 | **15,54** | `1224112844_79d36a24` | Sem pedido registrado |
| `1224195710_0d7452e2` | 1561 − 951,123 − 28,551 | **9,69** | `1224195025_0ce237c4` | Sem intervalo de ocupação conhecido |
| `1225023407_64b12993` | 1087 − 924,620 − 28,551 | **2,23** | Identidade [nao verificado] | Ocupada segundo ROTA |
| `1225212804_98331bb5` | 1237 − 998,406 − 28,551 | **3,50** | Possivelmente `1225212309_e0d97740` | Ocupada segundo ROTA |

Fontes, respectivamente: `x_1_pedidos.tsv:2-3`, `x_1_pedidos.tsv:14-15`, `x_1_pedidos.tsv:20`, `x_1_pedidos.tsv:40-43`.

Os dois primeiros casos têm forte evidência de serialização: a espera calculada coincide aproximadamente com o fechamento do pedido anterior. A disponibilidade real da outra pista permanece [nao verificado]. `x_1_pedidos.tsv:2-3,14-15`

## 2. Perda evitável estimada

| Medida | Conta | Resultado |
|---|---|---:|
| Espera dos casos acima de dois minutos | 15,54 + 9,69 + 2,23 + 3,50 | 30,96 min |
| Potencialmente evitável pela ocupação visível | 15,54 + 9,69 | **25,23 min** |
| Média por data observada | 25,23 ÷ 3 | **8,41 min/dia** |
| Maior caso | 932,646 ÷ 60 | **15,54 min** |

Fonte: `x_1_pedidos.tsv:2-3,14-15,20,43`.

A média inclui o dia 26 parcial. Normalizando pelo intervalo observado de 37h27min34s, obtém-se 25,23 ÷ (37,4594 ÷ 24) = **16,17 minutos por 24 horas**. `x_1_pedidos.tsv:2,55`

O total efetivamente evitável em produção permanece [nao verificado].

## 3. O que falta na tabela

- **Mutantes e recortes por outros caminhos:** podem acrescentar esperas omitidas, fazendo a estimativa total ficar para menos. Também podem ocupar a pista aparentemente vazia, fazendo a estimativa evitável ficar para mais. [nao verificado]
- **Pedidos sem resumo:** são 54 − 36 = 18. Podem esconder esperas, cancelamentos e trocas de pista. O efeito líquido é [nao verificado]. `x_1_pedidos.tsv:2-55`
- **Custo fixo variável:** usar o menor custo observado atribui ao tempo de espera eventuais atrasos adicionais de preparação e coleta, podendo superestimá-lo. `bin/pista_roda.sh:49-62`, `bin/suite.sh:758-766`.

## 4. ENTRADA-DE-OBRA — reduzir

| Pergunta | Veredito | Fundamento |
|---|---|---|
| 1. Já faz? | Servidor já admite por peso. Cliente ainda conta pedidos. | `bin/pista.sh:178-186`, `bin/suite.sh:514-517` |
| 2. Quanto afeta? | Potencial de 25,23 minutos na amostra. | `x_1_pedidos.tsv:2-3,14-15` |
| 3. Cabe em saída existente? | Existe a porta manual de pedido por host. | `bin/suite.sh:374-376,417-429` |
| 5. Apetite | O ganho observado é pequeno diante do teto proposto. | `CLAUDE.md:277-283` |

Como referência, duas das suites observadas consumiram somente em testes: [nao verificado]

(900,682 + 957,449) ÷ 60 = **30,97 minutos**, antes de selos, construção e leitura final. `x_1_pedidos.tsv:2,14`

**Recomendo reduzir o pouso B.** A perda observada ainda não sustenta economicamente duas voltas completas. O prazo de retorno futuro é [nao verificado]. `CLAUDE.md:270-283` [nao verificado]

### Menor saída existente

O `bin/suite.sh` tem a ordem `hosts=(pista3 pista)` fixa, sem opção ou variável para escolher o host. `bin/suite.sh:191-214,553,595-605`

A porta manual já permite direcionar o pedido grande à pista 2:

```bash
ssh pista pede "$sha" --parallel 8
```

Exige a referência `refs/pista/$sha` publicada e conferência prévia da capacidade pelo `ping`. `bin/pista_roda.sh:55-61`, `bin/pista.sh:310-317`

Para certificação oficial de pouso, permanece exigida a passagem pelo `bin/suite.sh` da própria cópia. O uso manual como substituto desse rito é [nao verificado]. `bin/suite.sh:817-825`

## 5. Saldo da obra

| Item | O que ainda exige |
|---|---|
| G1 | Tratar `ProcessLookupError`, RED, controle e mutante; reinstalar `pista.sh` nas pistas por Ronald. `bin/pista.sh:44-66`, `bin/tests/test_pista_admissao.sh:1079-1108`, `app/docs/RELATO.md:2237` |
| Painéis | Conferir NOC e vercodex, consultas paralelas, prazos independentes e exibição de `sem resposta`. `app/docs/BACKLOG.md:2949` |
| Medida de duas horas | Repetir sob carga representativa nas duas pistas e registrar suites/hora, duração, estado, carga, memória e OOM. `app/docs/RELATO.md:2249,2281` |
| SEM-TRANSBORDO-VM | Conferir a incorporação da fatia. A cópia ainda contém o transbordo. `app/docs/PROMPTS.md:4070`, `bin/suite.sh:606` |

A recomendação é fechar a entrada da ampliação do cliente por peso e cumprir o saldo expresso do contrato. `CLAUDE.md:282-283`, `app/docs/BACKLOG.md:2949`

## 26/12 01:00 · sessao f4e9a2430bd3 · - · - · origem=Ronald (tmux)

Conferi os pontos do anexo em `app/ponto/turnos.py:1389`, `1474`, `1480`, `1482` e `1697`. Enviei o candidato de alteração, com `git apply --check` aprovado em leitura. Sua eficácia na frota permanece [nao verificado].

Os controles essenciais são:

- `test_pausa_deslocada.py:46-52` — preserva duas jornadas separadas por 12h ou 5h30.
- `test_pausa_deslocada.py:54-57` — exige uma saída posterior.
- `test_pausa_deslocada.py:59-66` — preserva o primeiro trecho fechado do col301.
- `test_o280_bateria_da_lei.py:3858-3877` — fixa o comportamento errado atual.
- `test_o280_bateria_da_lei.py:3879-3904` — contém a resposta correta já escrita como `expectedFailure`.

A inversão S-S seguida de E exige carimbar a pausa pela posição sem atribuir falsamente esse julgamento à ata, porque `_pares_marcados` rejeita normalmente o par de tipos iguais (`app/ponto/turnos.py:858-865`).

A preservação universal de duas jornadas genuínas com intervalo inferior a três horas depende de distinguir sua figura de uma jornada contínua. Essa distinção permanece [nao verificado].

## 26/12 00:59 · sessao 7e1a24c1623f · - · - · origem=Ronald (tmux)

**Item 3 permanece no saldo.** O lote 2 prova o desconto zero e os 500 minutos inteiros na lavra do motor. As rubricas do calculador são descartadas na asserção nominal. `app/ponto/tests/test_v3_pausa_l084.py:112-133`

- **Regra:** previsto 440, E10:00:07.385 e S18:20:57.797, trabalho de **500,8402 min**, desconto cadastral zero, pontualidade zero e Cadastro x Realidade. O par fechado contribui mesmo em turno aberto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/ponto/motor_calculo_v2.py:2920`
- **Porta:** aproveitar a montagem do lote 2, chamar `insumos_do_calculador`, `rubricas_por_dia` e `periodo.reler`. A partição do censo deve somar `relidos + abertos + sem_carimbo + sem_dia + efetivo_invertido + par_duplicado` e corresponder ao universo de períodos. Vizinho `app/ponto/tests/test_o280_bateria_da_lei.py:5453-5459`.
- **Defeito identificado por leitura:** sem batida posterior, a saída próxima da pausa mantém o turno aberto. O motor credita os pares fechados, mas o calculador recebe entrada sem saída efetiva, exclui o par da soma e não publica a rubrica do dia. Pino esperado para 500,8402 min no calculador, dono ESTRUTURA/V3-O280, com gêmeo verificando ausência da chave do dia e 500,8402 min lavrados pelo motor na mesma montagem. Execução e gêmeo [nao verificado]. `app/ponto/turnos.py:1172`, `app/ponto/motor_calculo_v2.py:2982`, `app/ponto/calculador/alimentacao.py:96`, `app/ponto/calculador/nucleo.py:118`, `app/ponto/calculador/alimentacao.py:569`
- **Partição:** `reler` pula o período aberto, registra `abertos=1, relidos=0, dias=0` e conserva seu trabalho previamente creditado. Cobrar a partição e o valor conservado. Mutantes que omitem o contador de abertos, perdem o crédito dos pares fechados ou aplicam a pausa cadastral indevidamente. `app/ponto/calculador/periodo.py:660`, `app/ponto/calculador/periodo.py:865`
- **Pergunta de lei:** a exceção nominal mantém 60 minutos de intra e limite de HE de 500, ou prevalece o corte geral de intra zero, deixando 60,8402 minutos excedentes contra o previsto de 440? Nesta segunda hipótese, a classificação do excedente como pendência também precisa de resposta, pois o cadastro não descreve o dia. `app/docs/PROMPTS.md:3996`, `app/docs/PROMPTS.md:4175`, `app/docs/PROMPTS.md:4201`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:117`
- **Sonda:** col1023, `Batida` de 07/11 até a primeira marca posterior à saída de 06/11, com aprovação e dia da jornada. Essa informação decide se incide o fechamento da pausa sem volta. A fotografia nominal fornecida apresenta intra de 60 minutos, enquanto o ramo de crédito do período aberto transporta somente trabalhadas e fora da janela. O estado do pareador na fotografia está [nao verificado]. `app/ponto/turnos.py:1172`, `app/ponto/motor_calculo_v2.py:2928`

## 26/12 00:59 · sessao bbd3881e9094 · - · - · origem=Ronald (tmux)

**Item 4 — L-084 com turno efetivamente fechado.**

- **Regra:** caso sintético em 06/11/2026, 12x36 diurno, previsto 660, marcos 07–19, pausa fixa 12–13, não indenizável. E10:30/S15:30, ambas as pontas a 210 minutos dos marcos. São **300 minutos trabalhados, desconto cadastral zero, atraso zero, antecipada zero, HE zero, intra zero**, com Cadastro x Realidade publicado. L-084, L-031 e aval de 18/12. `app/docs/LEIS.md:79`, `:118`, `app/docs/PROMPTS.md:3996`, `:4175`, `:4201`.
- **Porta/montagem:** aproveitar os auxiliares de `test_v3_pausa_l084.py:29-68` e a cadeia de apuração de `:90-122`. Cobrar `turnos_do_colab` com saída real e `aberto=False`, `calcular_mes` com um período fechado, seguidos de partição, calculador e lavra. Conferir CxR com dia, horários reais e cadastrados. `app/ponto/turnos.py:1864`, `app/ponto/motor_calculo_v2.py:2376`, `:3148`.
- **Hoje:** a saída está a 150 minutos do marco intermediário mais próximo, fora da absorção de 90. O pareador fecha a S normal. O motor rejeita a pausa pré-assinalada quando a ata carece de bordas e calcula 300 minutos pela geometria. A pontualidade conserva ambos os marcos, acusa CxR e zera descontos. A intra não indeniza porque a duração não supera 360 minutos. `app/ponto/turnos.py:1363-1383`, `:1493-1500`, `app/ponto/motor_calculo_v2.py:2189-2198`, `:2376-2393`, `:2536-2565`, `:3196-3234`, `:3995-4006`. Resposta financeira prevista verde por leitura, execução [nao verificado].
- **Gêmeos:** E07/S19, desconto 60 e 660 trabalhados. Controle unilateral E07/S12/E13/S15:30, 450 trabalhados, 210 antecipados, atraso zero, CxR vazia. Mata a troca de `and` por `or`. O caso principal mata a retirada da L-084, que deixaria o teto da L-093 cobrar 360 minutos, além do desconto indevido de 60. `app/docs/LEIS.md:113`, `:118`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448-3452`.
- **Cobertura adicional:** F9c antigo cobra os 300 minutos e demais valores, mas não a condição `abertos=0`. Seu correspondente V3 cobra a quantidade de ocorrências no censo, sem provar fechamento físico. Lote 2 permite crédito de par em turno aberto explicitamente. `app/ponto/tests/test_o280_bateria_da_lei.py:3461-3466`, `:4107-4115`, `app/ponto/tests/test_v3_pausa_l084.py:125-128`. Item permanece.
- **Ressalva:** o juiz de realizado pode descontar a interseção fixa e devolver 240, pela leitura de `app/ponto/turnos.py:739-754`, `:764-778`. Se incluída essa asserção, documentar a divergência e medir o gêmeo antes do pino. Dono ESTRUTURA, juiz da pausa em dia L-084. `app/docs/LEIS.md:124`. Medição [nao verificado].
- **Sonda:** não há caso nominal fechado no dado fornecido [nao verificado]. O sintético basta para a cláusula. Caso nominal exigiria pessoa colNNN e `Batida`, `CelulaDia` com DNA/ata, `EscalaColaborador`, `TipoEscala`, `Empresa`, `DiaPago` e `DecisaoHE` em D±1 [nao verificado].

## 26/12 00:59 · sessao 3f8d51f4c9f8 · - · - · origem=Ronald (tmux)

Fila e diff enviados ao coordenador, com estas conclusões:

- A fila já recebe pedido financeiro durável, identificado por `pedido_recalculo`. O emissor exige célula existente para o dia representante da competência. `app/escala/models.py:2006-2028`, `app/ponto/portas/celula.py:1748-1768`.
- O consumidor toma trava exclusiva por schema, tenta até cinco vezes e roda por minuto. `app/chamados/reconciliador.py:1542-1588`, `app/config/crons.py:429`.
- O diff preserva a trava Empresa → Colaborador do cálculo original. Parte da contenção pode passar ao consumidor. `app/ponto/services/fechamento.py:2457-2476`.
- A medição distingue lavra completa, veto definitivo e lavra incompleta. O atraso deve ser contado após confirmação do commit. [nao verificado]
- Aplicação e execução do diff [nao verificado]. Nenhum arquivo foi alterado.

## 26/12 00:58 · sessao 620957885f3f · - · - · origem=Ronald (tmux)

Conferência concluída, somente leitura.

- **47 chamadas diretas** a `turnos_do_colab`, incluindo seis internas.
- **14 chamadas diretas** a `parear_turnos`, incluindo três internas.
- **4 chamadas diretas** a `papel_por_minuto_da_ata`, incluindo duas internas.

Censo detalhado encaminhado ao agente principal. Nenhuma chamada direta fora de `app/` encontrada no `rg` dos arquivos Python.

O juiz da competência exportada é `competencia_entregue`, em `app/folha/export.py:670-710`, declarado em `app/core/juizes.py:353`.

A medida precisa comparar o gravado, os dois recálculos e o TXT vigente. `app/folha/models.py:116`, `app/ponto/services/fechamento.py:654-705`, `app/folha/services/vigia_txt.py:120-188`. A situação real das exportações permanece [nao verificado].

## 26/12 00:58 · sessao c0e7174c7af2 · - · - · origem=Ronald (tmux)

### Sonda da medida

- A porta real é `recalcular_fechamento_mes(..., somente_leitura=True, calcular_devido=True, retornar_objeto=True, coletar_furos=furos, propagar_falha=True, agora=agora)`. Retorna `{colaborador_id: FechamentoMensal}`. `calcular_devido=True` garante a derivação mesmo em competências guardadas. `app/ponto/services/fechamento.py:654-693,755-825,1389-1395,1631`.
- O universo é `universo_da_competencia(mes, ano, empresa_id)`, `app/ponto/services/fechamento.py:511-573`.
- O exportado se verifica por `competencia_entregue(empresa_id, mes, ano, registro=True)`, que devolve o TXT vigente. `app/folha/export.py:670-704`.
- Comparar o fechamento gravado, os dois recálculos e o TXT efetivamente entregue. `agregar_export_dominio(ed.conteudo.splitlines())` agrega matrícula e código de rubrica. `app/folha/export.py:310-320`, `app/folha/models.py:105-116`.
- As rubricas de horas saem de `eventos_do_fechamento_da_competencia(fech)` e `_rubricas_map(empresa)`. `app/folha/export.py:388-477,1156-1164`. No TXT, cada unidade de hora centesimal representa 0,6 minuto. As rubricas de dias permanecem contagens. `app/folha/export.py:34-46`.
- Capturar a resposta diária interceptando `apurar_por_fatia`, cujo resultado contém `periodos`, `periodos_ft` e `dia_da_jornada[id(periodo)]`. `app/ponto/services/fechamento.py:419-448,1007-1011`, `app/ponto/motor_calculo_v2.py:208-274,297-320`. A conta mensal também incorpora órfãos e créditos após a fatia. `app/ponto/services/fechamento.py:1266-1289`.
- Fazer a comparação em uma transação PostgreSQL `REPEATABLE READ, READ ONLY`, verificando papel `leitor` e esquema `juliani`, e garantindo rollback no `finally`. A cópia descartável pode conter `ponto/turnos_antes.py` com o original e `ponto/turnos.py` com o candidato. Trocar temporariamente os atributos `__code__`, `__defaults__` e `__kwdefaults__` das funções alteradas preserva as referências importadas. Teste em execução [nao verificado].
- `SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra <sonda.py>` monta o código somente leitura e chama o shell Django. `bin/sonda_leitura.sh:227-241`. O wrapper registra a trilha operacional em arquivo e administra a role de leitura. `bin/sonda_leitura.sh:28-29,160,246-250`.

O workspace disponível carece de `.git`. A identificação Git do HEAD permanece [nao verificado]. Nenhuma escrita ou consulta ao banco foi feita nesta leitura.

## 26/12 00:57 · sessao d507cacd2bef · - · - · origem=Ronald (tmux)

O banco lateral pode ser clonado de `sombra` com `createdb -T`, dentro de `sombra_db`. Use uma base imutável com nome `juliani_ref_*` e um clone novo para cada rodada, mantendo a trava real de `logs/sombra.lock`. (`bin/sombra_db.sh:39-49`, `bin/sombra_trava.sh:15-39`).

O tamanho histórico da sombra é 1,2 GB. Base e rodada simultâneas exigiriam aproximadamente 2,4 GB adicionais, além de WAL e margem operacional. Tamanho e tempo atuais [nao verificado]. (`bin/recursos.sh:71-79`).

O isolamento literal do runner com `--network none` pode usar somente o socket Unix de `sombra_db`, montado como somente leitura. A montagem pelo `/proc` precisa ser provada previamente pela sessão [nao verificado]. A identificação do banco e do cluster deve ser conferida em cada conexão.

A receita exata, as guardas, os comandos de criação/remoção e os critérios de saneamento foram encaminhados ao agente principal. Nenhum arquivo foi criado ou alterado.

## 26/12 00:57 · sessao 227731e25be5 · - · - · origem=Ronald (tmux)

S2 permanece no lote 3. A cobertura anterior comprova a publicação dos intervalos dos períodos e a soma de outras rubricas, mas falta a intra indenizada mista pela porta do calculador. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:152`, `app/ponto/tests/test_dia_pago_soma.py:271`.

- **Regra:** caso sintético de 06/11/2026, normal 07–14 com pausa de 60 ou 20 minutos, mais FT 15–22 sem pausa. Gabaritos de **60 e 100 minutos**, respectivamente. `app/docs/PROMPTS.md:299`, `app/docs/LEIS.md:80`
- **Porta:** `insumos_do_calculador` → `rubricas_por_dia`, com a partição FT explicitada após classificação, vigente na competência 11. `app/folha/export.py:385`, `app/ponto/services/fechamento.py:1524`
- **Resposta atual prevista pela leitura:** 0/0 de intra. A partição não transporta essa rubrica e o núcleo contabiliza o vão entre períodos na pausa agregada. Medição dos gêmeos [nao verificado]. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/nucleo.py:135`, `app/ponto/calculador/regras.py:885`
- **Pinos:** dois `expectedFailure`, dono ESTRUTURA — V3/O280. Gêmeos na mesma montagem, cobrando também trabalho normal de 360/400 minutos e FT de 420 minutos. `app/docs/LEIS.md:124`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:230`
- **Arquivo novo:** `app/ponto/tests/test_v3_intra_dia_misto.py`, com os moldes e campos encaminhados ao agente principal.
- **Mutantes:** perder a intra FT, sobrescrever a intra normal pela FT e tratar o vão entre jornadas como descanso intrajornada. `app/ponto/calculador/regras.py:885`, `app/ponto/calculador/nucleo.py:135`
- **Sonda:** identidade e data reais de S2 [nao verificado]. A montagem sintética basta para comprovar a composição pós-classificação, conforme o registro dos casos pendentes. `app/docs/BACKLOG.md:1781`

Nenhuma pergunta de lei nova para S2. A questão do teto L-093 no dia misto permanece fora deste caso. `app/docs/PROMPTS.md:4215`.

## 26/12 00:57 · sessao f956b663c059 · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal.

**Risco confirmado:** a defasagem alcança decisões e gravações. A aprovação em lote e o carimbo automático da exportação consultam o fechamento gravado. A conferência da exportação também grava resultados derivados de `FechamentoMensal` e `DiaPago`. `app/ponto/views.py:1298,1324,1390` · `app/folha/views.py:207,237` · `app/folha/porta_export.py:804,817-831`

O holerite publicado e o PDF do TXT já gravado têm fontes próprias. `app/holerite/views.py:1226,1396` · `app/folha/pdf_export.py:54-82`

A cobertura de comandos manuais e usos dinâmicos permanece [nao verificado].

## 26/12 00:57 · sessao 0de444a05614 · PERGUNTA-CHEGOU-E-VIU · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: confirmar estado da 0062 e abrir o RED dos dois pontos | onde: app/docs/CORTES.md:1996

## DIVERGENCIA

Nenhuma incompatibilidade incontornável entre o novo aval e as regras vivas encontradas. O item (2) precisa preservar a garantia de que uma resposta cuja montagem falhou não conta como exibida. (`app/docs/CORTES.md:1994-1996`)

## OBSERVACAO

**1. Item (1) — `db_constraint=False` é admissível.**

A catraca exige que a aquisição das travas das quatro entidades passe por `trava_na_ordem`. Retirar a aquisição da trava satisfaz essa regra sem abrir exceção. (`app/chamados/tests/test_e1_v7_catracas.py:5-7`)

- Não encontrei precedente de `db_constraint=False` no código pesquisado. [nao verificado]
- Existe exigência expressa de chaves estrangeiras físicas na migration da competência paga, restrita aos três campos daquele modelo. (`app/folha/migrations/0014_competenciapagaforadosistema.py:40-45`)
- O leitor de esquema da sombra compara colunas, tipos, migrations e completude. Ele não compara restrições referenciais. (`bin/sombra.sh:411-425`)
- As rotinas de dump e restauração utilizam `pg_dump` e `pg_restore` sem exigir uma FK específica. (`scripts/backup_tenant.sh:10-12`, `scripts/restore_tenant.sh:8`)

**2. A sombra exige uma inscrição adicional.**

A coluna `chamados_perguntanoaparelho.pergunta_id` casa com o padrão `pergunta`. O selo recusa qualquer coluna correspondente que esteja fora do inventário, inclusive quando a tabela está vazia. (`bin/sombra_regras_pessoais.py:163-167`, `bin/sombra_selo_pessoal.py:30-36`)

A saída é inscrevê-la em `ISENTOS`, como referência à pergunta. Há precedente para `chamados_decisaopergunta.pergunta_id`. (`bin/sombra_regras_pessoais.py:235`)

O BACKLOG já registra que a linha de `bin/` ficou a cargo da sessão por decisão do Ronald. Portanto, essa obrigação está contemplada no registro da obra. (`app/docs/BACKLOG.md:3054`)

**3. Censo do apagar junto.**

| Caminho | Resultado |
|---|---|
| Exclusão pelo ORM, inclusive `QuerySet.delete()` | `on_delete=CASCADE` permanece aplicável com `db_constraint=False`. A execução precisa ser certificada no novo modelo. (`anexo x_4`, campo `pergunta`) |
| Remoção de motivo em produção | A pergunta é retratada, preservando a linha. (`app/chamados/models.py:2546`) |
| Pergunta com decisão | A decisão protege a pergunta contra exclusão. (`app/chamados/models.py:4824`, `:4852`) |
| Exclusão pelo Django Admin do colaborador | O cadastro utiliza `SoLeitura`, que recusa exclusão. (`app/colaboradores/admin.py:48`, `app/core/admin.py:65`) |
| `_raw_delete` ou SQL cru dirigido à pergunta | Nenhum produtor encontrado na pesquisa da cópia. [nao verificado] |
| Restauração integral | O ensaio trunca todas as tabelas do schema e restaura o dump. (`scripts/drill_restore.sh:40-48`, `:65-66`) |
| Sombra incremental | Não inclui chamados nem perguntas. (`bin/sombra_incremental.sh:4-6`, `:34-39`) |

Há exclusões por queryset nas suítes existentes. Exemplos em `app/chamados/tests/test_avisos.py:164`, `app/chamados/tests/test_e1_v15d.py:138` e `app/ponto/tests/test_bateria_lavratura.py:1159`.

O RED deve incluir também a exclusão por queryset. Sem FK física, uma futura exclusão concorrente com a inserção poderia deixar uma linha órfã. A presença desse caminho concorrente em produção é [nao verificado].

**4. Espera na pergunta e concorrência.**

Retirados o `select_for_update` e a FK física, a leitura ordinária da pergunta e a escrita na tabela nova deixam de solicitar a trava de linha da pergunta pelo mecanismo identificado no serviço. (`anexo x_3`, `_gravar_a_primeira_vez`, `anexo x_4`, campo `pergunta`)

A unicidade da `OneToOneField` permanece. Dois aparelhos disputando a mesma chave podem esperar pela gravação na tabela nova. O `ignore_conflicts=True` e a atualização condicionada por `viu_em__isnull=True` preservam a linha vencedora e a primeira hora. (`anexo x_3`, `_gravar_a_primeira_vez`)

A ausência de deadlock e a gravação imediata pelas duas rotas ainda precisam do RED concorrente com conexões reais. [nao verificado]

**5. Catracas — a cura proposta cabe sem allowlist.**

| Regra | Conferência estática |
|---|---|
| A — trava única | Retirada a aquisição, desaparece a ocorrência. (`test_e1_v7_catracas.py:119-134`) |
| B — seleção canônica | O serviço não seleciona canônica de fato. (`test_e1_v7_catracas.py:208-252`) |
| C — escrita do backfill | A catraca examina dois arquivos determinados. (`test_e1_v7_catracas.py:254-261`) |
| D — retratação | O serviço não carimba duplicata nem retrata perguntas. (`test_e1_v7_catracas.py:309-339`) |
| A2 — escrita anterior à trava | Examina métodos de `DisputaSupervisao`. (`test_e1_v7_catracas.py:357-383`) |

Todas as referências da tabela pertencem a `app/chamados/tests/`. O verde efetivo dos testes permanece [nao verificado]. [nao verificado]

**6. Item (2) — retorno direto.**

Os dois contratos exigem literalmente um `return Response({...})`, contendo a chave `perguntas` derivada da seleção única. (`app/chamados/tests/test_contract_pergunta_viva.py:66-76`, `app/chamados/tests/test_pergunta_no_app.py:69-79`)

O terceiro arquivo executa esses mesmos contratos e seus mutantes. (`app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:117-143`)

A gravação seguida de um retorno direto desprotegido faria falhar o teste `test_resposta_que_nao_saiu_nao_conta`, fornecido no anexo x_6. A própria montagem do dicionário pode falhar ao executar `_item`. (`app/api/views.py:2540-2550`)

O menor arranjo compatível com a prova existente é conservar a gravação e o `return Response({...})` dentro de uma fronteira de rollback comum, somente quando houver perguntas, preservando o savepoint próprio do serviço. Uma exceção na montagem da resposta precisa desfazer a hora gravada.

Também é necessário demonstrar que falhas da nova fronteira transacional permanecem isoladas da resposta, conforme a obrigação original. (`app/docs/CORTES.md:1996`)

**7. QUEM, teto, pouso, Proibido e Pronto.** [nao verificado]

- **QUEM:** a dispensa da sessão é expressa e termina em 26/12 às 18:58. (`app/docs/CORTES.md:1761-1762`, `:1998`)
- **Teto:** o novo corte fixa um limite adicional explícito. A regra da casa exige apetite escrito. (`CLAUDE.md:277-281`)
- **Pouso:** a antecipação está autorizada pelo próprio corte. Seguem exigíveis a árvore certificada e o merge com deploy no mesmo ato. (`.claude/skills/raias-e-pouso/SKILL.md:41-48`)
- **Proibido:** preservar os selos é coerente com a catraca de zero exceções. (`app/chamados/tests/test_e1_v7_catracas.py:1-7`)
- **Pronto:** permanecem a volta intermediária, a inteira, os mutantes, a leitura final independente e o `APROVA-DIFF` da migration. (`CLAUDE.md:150-154`, `:176-178`, `.claude/skills/codex-e-agentes/SKILL.md:29-34`)

A dispensa do recibo de conferência do aval original não dispensa o `APROVA-DIFF` do pouso. (`app/docs/CORTES.md:2002`, `.claude/skills/codex-e-agentes/SKILL.md:29-34`)

**8. PROCUREI e OMITI.**

Convém complementar a lista com:

- `FIO-E1-CLASSE-NA-CATRACA`, pela regra de aquisição das travas. (`app/chamados/tests/test_e1_v7_catracas.py:1-7`)
- `SOMBRA-MASCARA-2`, pelo inventário obrigatório da coluna nova. (`bin/sombra.sh:394-401`)
- `CENTRAL-DE-ACAO-MAPA-DA-TROCA-2512-2325`, cuja etapa 3 depende expressamente desta obra no ar. (`app/docs/CORTES.md:2014`)

Nenhum desses três impede a cura proposta. A etapa posterior da Central continua registrada. (`app/docs/CORTES.md:2017-2018`)

**9. Obrigação anterior ainda visível no diff.**

O aval original determina: “A rota importa o servico dentro da funcao”. (`app/docs/CORTES.md:1996`)

O anexo x_6 mostra imports no topo de `app/api/views.py`, `app/api/views_core.py`, `app/core/views.py` e `app/chamados/views.py`. É uma desconformidade da implementação anterior que merece conferência na volta. O texto do novo aval não manda infringir essa obrigação.

## NAO VERIFICADO

- Aplicação da migration 0062 em produção ou na sombra. A cópia termina na 0061, o que não certifica o estado dos bancos. (`app/chamados/migrations/0061_via_desligamento.py:5`)
- Resultado da medição exigida para decidir se `/api/disputa/perguntas/` grava chegou ou viu. (`app/docs/CORTES.md:1994`)
- Causa das 28 falhas e dos 1327 erros. [nao verificado]
- Inclusão efetiva da coluna no inventário da sombra na cópia candidata. [nao verificado]
- Resultado dos testes concorrentes, inteira e leitura final. [nao verificado] [nao verificado]

**Conclusão:** o aval pode seguir para a volta. O verde desta conferência é do desenho autorizado, condicionado à preservação das provas e dos portões vigentes. (`CLAUDE.md:167-178`) [nao verificado]

_7004 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
