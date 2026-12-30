# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 20:30** · publicado em **30/12/2026 20:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 20:30 · sessao 2b0c66eaf634 · RESOLVER-CONFIRMAR-DIZ-QUANTAS · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e tetos | onde: app/chamados/services/resolver_caso.py:124

Diff entregue na cópia. O aviso do caso de origem ficou assim:

> Confirmar também pode tentar gravar 2 respostas desta disputa já aceitas e ainda não gravadas: 21/12 e 23/12.

## Decisões

| Corte | Implementação |
|---|---|
| C-1 | Seletor canônico, excluindo a própria pergunta. `resolver_caso.py:125`, `materializacao.py:2539`. |
| C-2 | Dentro da guarda do Confirmar, acrescentando ao aviso existente. `resolver_caso.py:112` e `:134`. |
| C-3 | Conta respostas, ordena e elimina dias repetidos, incluindo respostas sem dia. `resolver_caso.py:125–133`. |
| C-4 | A expressão “pode tentar gravar” contempla eventuais recusas. `resolver_caso.py:134`. |
| C-5 | Uma consulta adicional por gaveta elegível, zero na lista. `resolver_caso.py:125` e `:443`. Os tetos de 75 consultas permanecem nos testes existentes. Eventual estouro [nao verificado]. | [nao verificado]
| C-6 | Reutiliza `_e_aceite_de_folga`, a guarda que retorna antes da gravação coletiva. `validacao.py:515` e `:818`. |
| C-7 | Dois símbolos existentes reutilizados. `_dia_de_turno_da_pergunta` em `resolver_caso.py:23` e `_e_aceite_de_folga` em `:103`. O segundo tem import local devido ao ciclo `validacao.py:53` → `lista_resolver_lavrada.py:23` → `resolver_caso.py`. |

## RED-CERTO

Arquivo `app/chamados/tests/test_resolver_confirmar_diz_quantas.py`.

- `test_aviso_e_gravacao` deve cair na BASE por ausência do texto nas linhas 15 e 18. Confere a gravação efetiva na linha 23.
- `test_dias_repetidos_conversa_implausivel_e_folga` deve cair na linha 31, por ausência do acréscimo ao aviso existente.

O mutante que remove `resolver_caso.py:124–134` deve derrubar ambos. Execução [nao verificado].

### Cinco defeitos a plantar

| Mutante | Asserção que deve derrubá-lo |
|---|---|
| Incluir outra disputa da mesma pessoa | Linha 21 |
| Incluir resposta já gravada | Linha 21 |
| Contar dias distintos em vez de respostas | Linha 36 |
| Usar `data_evento` diretamente, atribuindo dia de turno à conversa | Linha 31 |
| Retirar a guarda de folga | Linha 40 |

## Teto da entrega

| Arquivo | Linhas modificadas | Teto |
|---|---:|---:|
| `resolver_caso.py` | 13 adicionadas + 1 removida | 20 |
| `test_resolver_confirmar_diz_quantas.py` | 40 adicionadas | 40 |

Sintaxe conferida por AST e diff sem erros de espaços. O teste novo foi contado separadamente por `git diff --no-index`, pois está fora do índice. [nao verificado]

Suíte, RED executado, mutantes executados e desempenho [nao verificado], conforme o brief. [nao verificado]

LEI-AKITA: origem=resolver_caso.py:100, testemunha=materializacao.py:2450, RED=test_resolver_confirmar_diz_quantas.py:8, quem-mais-le=gaveta da Resolver (resolver_caso.py:443), juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 30/12 20:25 · sessao c4a10409991a · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e opus conferir | onde: app/chamados/services/acoes_chamado.py:353

**Pontos entregues**

- P-1. Consulta travada e montagem de `alertas` dentro do `atomic`. Leitura comum sem abertura de transação adicional. (`acoes_chamado.py:353`)
- P-2. Batida de pé criada, com as duas conferências preservadas. (`test_resolver_decide.py:1481`)
- P-3. Transferência simulada durante a busca travada do posto. Conferências de recusa, nota, baixa e auditoria preservadas. (`test_resolver_atos.py:233`, `:296`)
- P-4. Frases e ordem das travas preservadas no diff. (`acoes_chamado.py:353`)

**Mutante m8.** Se o `raise ValueError` virar `pass`, o posto antigo retorna e sua assinatura coincide com a da gaveta. A autorização prossegue e falha na conferência de retorno `erro`. (`acoes_chamado.py:71`, `fio.py:987`, `test_resolver_atos.py:302`). Execução do mutante [nao verificado].

**Medições**

| Controle | Antes | Depois | Teto |
|---|---:|---:|---:|
| Linhas de produto | 161 | 163 | 165 |
| Linhas de teste | 220 | 220 | 220 | [nao verificado]
| Violações de atomicidade | 0 | 0 | 0 |
| Achados de `varrer_travas` | 1 | 0 | 0 |

Contagem pelo `git diff --numstat` contra `07dd177e2ad`. Atomicidade medida por `bin/atomicidade_da_porta.py:97`.

O import direto da catraca falhou por ausência de `django.test`. A função original foi executada em Python puro, retornando `[]` após a cura. (`test_e1_v7_catracas.py:158`)

Suíte pendente de certificação. [nao verificado]. [nao verificado]

LEI-AKITA: origem=acoes_chamado.py:353, testemunha=varrer_travas e reler_chamado_vivo, RED=catraca + m8_transfere, quem-mais-le=fio.py:978 e resolver_caso.py:425, juizes novos=0, padrao=Single Source of Truth.

## 30/12 20:24 · sessao 3cfadec4de66 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: corrigir aviso e proteger subida | onde: app/chamados/services/resolver_caso.py:131

1. **Corte correto.** Entraram somente as três traduções autorizadas. Lista viva, lavrada, gaveta e botão preservam os demais textos e seus fallbacks. `app/chamados/services/resolver.py:270-289`, `resolver_caso.py:171-190`, `resolver_lavrado.py:174-179`.

2. **Emissores conferidos.**
   - Nunca bateu ponto: `sincronizar_adesao` exige veredito correspondente e ausência de batidas não retratadas. `app/chamados/services/adesao.py:28-77`.
   - Turno aberto: `processar_alertas_avancados` e `emitir_turno_aberto_retroativo` exigem turno aberto com pelo menos 24 horas. `app/ponto/turnos.py:3673-3695`, `app/ponto/management/commands/processar_alertas_avancados.py:94-145`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88-165`.

3. **B1 — Aviso perde uma informação decisiva.** O disparo e a hora apresentada estão corretos. Porém, o crivo classifica o relógio intocado como ausência de resposta. A frase nova atribui essa resposta à pessoa. `app/chamados/services/materializacao.py:718-733`, `app/chamados/services/resolver_caso.py:131-136`.
   - A presença de Outro horário acompanha o formulário de correção. `app/chamados/services/resolver_caso.py:122-136`.

4. **B2 — Subida.** O risco está no atributo novo. O `ready()` importa os sinais, que carregam `resolver` na memória. Se um processo antigo carregar `resolver_lavrado` novo antes do reload, a chamada poderá levantar `AttributeError`. `app/chamados/apps.py:8-10`, `app/chamados/signals.py:16`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/services/resolver_lavrado.py:175`. Ocorrência efetiva em produção [nao verificado].

5. **RED correto.** A versão anterior falharia pelas comparações das frases e do aviso. Os testes também cobrem preservação do acervo e presença do botão. `app/chamados/tests/test_resolver_texto_em_portugues.py:32-51,63-80`.

6. **Os quatro bloqueios anteriores ficaram sem lugar.** Nenhuma das quatro subcategorias da disputa recebe tradução nova. `app/chamados/services/resolver.py:270-276`.

Identidade do HEAD [nao verificado]. A cópia disponível está sem metadados Git.

PERGUNTAS DE LEI: 0

## 30/12 20:23 · sessao 998619d6f792 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: seguir os dois itens | onde: CLAUDE.md:214 [nao verificado]

**1. RETRATO-POR-EVENTO — VERDE.** [nao verificado]
- Consumidor existente, escritor único e gatilho por fato respeitam CLAUDE.md:26 e app/config/crons.py:454.
- As restrições anteriores de ordem e aprovação foram expressamente emendadas (app/docs/PROMPTS.md:1341 e app/docs/CORTES.md:3052).
- Rito de mão única, certificação e pouso compatível com CLAUDE.md:163 e .claude/skills/raias-e-pouso/SKILL.md:43.
- Observação 1: medida do dossiê, custo diário e cobertura dos fatos [nao verificado].
- Observação 2: preservar a hora da manhã e o frescor correto exige atenção ao único campo `lavrado_em` existente (app/folha/models.py:462).

**2. PELE — VERDE.** [nao verificado]
- As exceções ao 20/20, Docker e abertura do passo 2 estão expressamente dadas no aval, emendando app/docs/CORTES.md:4049-4056.
- A pista recebe a imagem e possui banco de teste (bin/pista_roda.sh:49 e :54).
- Observação 3: disponibilidade, capacidade e isolamento efetivo da pista [nao verificado].
- Observação 4: os sete consertos, as duas perguntas e o registro dos avais mais recentes na cópia [nao verificado].

## 30/12 19:35 · sessao dab341f2ca49 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e mutantes | onde: app/ponto/calculador/pausa_janela.py:39

**Diff entregue na cópia**, sobre a base `07dd177e2ad8cd3815def2cc0d1cc2a5b098fedd`.

### Teto

| Entrega | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 150 | 150 |
| Teste | 140 | 140 | [nao verificado]

Contagem pelo `git diff --numstat`, acrescida das 129 linhas do arquivo novo `app/ponto/calculador/pausa_janela.py`.

### Construído

- Porta pura de pausa e janela, com envelopes, segmentos líquidos, minutos excluídos, fontes e pendências. `pausa_janela.py:39`
- Decisões de HE carregadas em lote. `dia_e_pares.py:84`
- Modo existente do DIFF ampliado. `diff_calculador.py:75`
- Os 26 grupos de casos escritos antes da implementação, com variantes de fronteira e propriedades fixas. `test_o280_bateria_da_lei.py:6616`
- Caso de origem com resposta esperada de 654 minutos trabalhados, 651 na base e 3 fora. `test_o280_bateria_da_lei.py:6628`

**Achado:** a alimentação completa da classificação de feriado e certeza da escala permanece dependente da fatia 4. A porta aceita essas respostas em memória e registra a indisponibilidade quando necessária. `dia_e_pares.py:97`, `pausa_janela.py:51`

### Defeitos a plantar

Todos os mutantes abaixo são propostos para `app/ponto/calculador/pausa_janela.py`. A morte de cada um está **[nao verificado]**.

| Linha | Trecho literal e troca | Caso que deve cair |
|---|---|---|
| 90 | `ps = ps or fixa` → aceitar `ps` somente acima de 360 min | 03 |
| 90 | `ps = ps or fixa` → `ps = ps[:1] or fixa` | 04 |
| 74 | `intervalos_do_turno(t)` → pausas nominais de `cadeia_do_dia` | 05 |
| 74 | `intervalos_do_turno(t)` → `intervalos_do_turno(t) + pausas_abaixo_do_piso(t)` | 06 |
| 74 | Filtrar `intervalos_do_turno(t)` excluindo duração igual a 15 min | 07 |
| 23 | Substituir o recorte por `tuple(sorted(pausas))` | 08, 10, 11 |
| 71 | `ec.pausas_do_dia(dia, celulas=cels)` → `te.pausas_do_dia(dia)` | 09 |
| 23 | `if max(e, a) < min(s, z)` → `if e <= a < z <= s` | 12 |
| 114 | `piso_intervalo_art71(sum(...))` → comparação `sum(...) >= 240` | 13 |
| 69 | Retirar `and decisao != 'autorizado'` | 14 |
| 69 | `decisao != 'autorizado'` → `decisao not in ('autorizado', 'nao')` | 15 |
| 93 | `extra_min=extras[0]` → `extra_min=0` | 16 |
| 97 | Acrescentar ao teste do teto a igualdade entre a sobra e o teto cadastrado | 16 | [nao verificado]
| 103 | `_medir(e, s, ps, dia)` → `_medir(be, bz, ps, dia)` | 17, 18, 19 |
| 99 | `be = min(max(be, e), s)` → `be = max(be, e)` | 20 |
| 62 | Passar a distância da entrada nas duas posições do predicado L-084 | 21 |
| 68 | `bloqueia_dia = ...` → `bloqueia_dia = False` | 22 |
| 85 | `if t.saida else None` → `if t.saida else e` | 24 |
| 43 | `dias[t.data_turno]` → `dias[julgado.blocos[0].data_turno]` | 25 |
| 52 | `decisoes_he.get(dia)` → consultar a data civil local da saída | 26 |
| 24 | Truncar segundos dos segmentos antes de entregá-los ao núcleo | 02 |

### Prova pendente

O teste de lote exige cinco consultas para uma e trinta pessoas. `test_o280_bateria_da_lei.py:6609` [nao verificado]

Suíte, RED-CERTO, mutantes, impacto financeiro e desempenho **[nao verificado]**. Nenhuma suíte ou compilador foi executado, conforme o brief. [nao verificado]

Os casos adicionais guardados da DIA ficaram fora por ausência de cadastro completo no material fornecido **[nao verificado]**.

**PERGUNTAS DE LEI: 0**

## 30/12 19:30 · sessao 8f1ca259fa27 · ACABAMENTO-DO-LAUDO-3012 · leitura · origem=Code

RESUMO: achado | itens que cabem: 1, 2, 3, 4 (estimativa) | causa do None: confirmada | proximo: medir o caso e preparar RED | onde: app/escala/utils.py:1207,1377

A causa está demonstrada no código. O caso individual do laudo e a quantidade em produção estão [nao verificado]. O anexo contém o aval, sem a sonda do colaborador.

### 1. Busca e praça

- A Central usa `#busca`, campo `q`, variável `f_q`, e `#f-praca`, campo `praca_id`, variável `f_praca`. A praça é um único ID. `app/templates/chamados/painel_gestao.html:147,199`; `app/chamados/views.py:852`.
- A Resolver aceita o mesmo ID em `praca` e a busca em `q`. A Central busca também assunto e título, enquanto a Resolver procura nome ou CPF. `app/chamados/services/painel.py:118`; `app/chamados/views_resolver.py:141`; `app/core/filtro.py:153`.
- O botão já nasce na abertura, mas seu endereço é montado a cada clique. O htmx troca somente `#lista-chamados`. `app/templates/chamados/painel_gestao.html:150,245,613`.
- Alterar `abrirResolver`, depois da linha 625, acrescentando `q` e `praca`, lidos de `volta.searchParams.get('q')` e `volta.searchParams.get('praca_id')`. O endereço antigo está nas linhas 622–626. A volta já guarda os dois filtros. `app/templates/chamados/painel_gestao.html:615`.

### 2. Vazio

- A data efetiva já está em `filtros['de_data']`. `periodo_abertura` contém somente o início do período automático. `app/chamados/views_resolver.py:482,510`.
- Início escolhido ou automático, sem fim: mostrar a frase nova. Com fim, inclusive início e fim juntos, ou sem período usando `ver_todos=1`: frase antiga. Praça ou busca sem correspondência seguem essa mesma regra. `app/chamados/views_resolver.py:151,482`; `app/templates/chamados/resolver.html:130`.
- Data inválida é descartada e pode ativar o período automático. Praça inexistente ou fora do acesso é retirada do filtro. `app/chamados/views_resolver.py:133`; `app/chamados/services/resolver.py:119`.
- O link superior está agora na linha 72. `ver_todos_url` retira os campos de data, acrescenta `ver_todos=1` e conserva `q`, `praca`, posto, empresa, lado e motivo. Reutilizá-lo no vazio com `data-navegar-lista`. `app/chamados/views_resolver.py:208,490`.
- Preparar a data efetiva com `_dia(filtros['de_data'])` no contexto e apresentar com `date:"d/m/Y"`. `app/chamados/views_resolver.py:133,505`.
- A Folha abre a gaveta da pessoa com os dois limites da competência. Usa outro vazio, “Nenhum caso em aberto neste filtro”. `app/templates/folha/_gestao_colunas.html:17`; `app/templates/folha/_gestao_lista.html:35`; `app/chamados/views_resolver.py:551`; `app/templates/chamados/partials/_resolver_pessoa.html:58`.

### 3. O None

- A cobertura parcial nasce com `missing=False`, `hora=None` e `dispensada`. O cartório conserva a marca na ata e o leitor a recupera. `app/escala/utils.py:1377`; `app/ponto/services/cartorio.py:633`; `app/escala/services/leitor_celula.py:185,208`.
- `montar_realizado_grade(gd, marcos, chamados_dia=None)` perde `dispensada`. O previsto está em `hm = marcos[i].get('hora')`, já devolvido em `hora_marco`. `app/escala/utils.py:1178,1191,1207`.

| Leitor | Apresentação atual |
|---|---|
| Calendário do Espelho | `None` — `app/templates/ponto/espelho.html:158` |
| Cartões do Espelho | `None` — `app/templates/ponto/espelho.html:251` |
| Calendário do colaborador | Omite o marco coberto, desenha batidas reais — `app/colaboradores/services/calendario.py:638,987`; `app/templates/colaboradores/partials/_calendario_grade.html:137` |
| PDF do Espelho | Omite o marco coberto — `app/relatorios/pdf_espelho.py:581` |
| Aplicativo, Espelho v2 | Devolve batidas reais, sem o marco coberto — `app/api/views.py:1470,1538,1606` |
| Resolver e gaveta da Folha | Previsto correto, com “não bateu” — `app/chamados/services/resolver.py:360`; `app/templates/chamados/partials/_resolver_pessoa.html:135` |

- **Cura:** transportar `dispensada` no adaptador e apresentar `hora_marco` seguido de “coberto” nos dois desenhos do Espelho. Preservar também a célula coberta na reconstrução da lista por conflito com sobras. `app/escala/utils.py:1207`; `app/ponto/services/espelho.py:792`; `app/templates/ponto/espelho.html:158,251`.
- Manter `hora=None`, `missing=False` e `delta=None` preserva a ausência de batida real. O cartório grava `hora` como luz, o supra_juiz e os turnos a interpretam como batida. Alterar a hora na origem mudaria esse significado. `app/ponto/services/cartorio.py:753,1701`; `app/ponto/supra_juiz.py:104`; `app/ponto/turnos.py:2923`.
- Contadores preservados: faltantes leem `missing`, hora extra lê `delta`, inteligência exclui dispensadas, bordas leem `n_ok` e Folha lê minutos. `app/ponto/views.py:172`; `app/ponto/janela_he.py:267`; `app/relatorios/furos.py:34`; `app/escala/services/leitor_celula.py:168`; `app/ponto/services/bordas_realizado.py:51`; `app/ponto/services/dia_pago.py:386`.
- **Achado adicional:** uma lâmpada desconhecida, sem luz e sem `dispensada`, também pode produzir `None`. Esse caso exige identificação própria. `app/ponto/services/cartorio.py:715,980`; `app/escala/services/leitor_celula.py:185`.

**Contagem em produção, somente leitura**, pela função efetivamente chamada pela tela (`app/ponto/views.py:160–165`; `app/ponto/services/espelho.py:1267`):

```python
agora = timezone.now()
hoje = timezone.localtime(agora).date()
for mes, ano in [(12, 2026), (1, 2027)]:
    ini, fim = janela_fechamento(mes, ano, c.empresa)
    dias = espelho_do_colab(c, hoje, ini, fim, ano=ano,
                          modo_gestor=True, agora=agora)['dias']
    total = sum(ini <= d['data'] <= min(fim, hoje)
                and any(m.get('hora') is None
                        for m in d['realizado_grade']) for d in dias)
```

Repetir para cada colaborador do universo escolhido e somar por competência. Unidade: pessoa-dia. Resultado real [nao verificado].

### 4. As palavras

- **Decidir/Validar no fio:** produzido em `app/chamados/services/tarefa_do_dia.py:951`, publicado em `app/folha/portas_retencao.py:404` e gravado em `RetratoFolha.linhas`, `app/folha/retrato_folha.py:1479`. Cobrar/Abrir estão no mapa histórico sem consumidor encontrado, na linha 1158.
- Leitores: `link_do_endereco`, `texto_das_portas_gravadas`, Folha, bloco O que fazer e destrava. `app/chamados/services/tarefa_do_dia.py:1214`; `app/folha/portas_retencao.py:480`; `app/folha/views_gestao.py:60`; `app/folha/retrato_folha.py:610,1309`; `app/folha/fora_da_folha.py:362`.
- Usar um formatador de apresentação pelo `acao` do endereço, preservando o rótulo dos demais atos. Aplicá-lo aos dois leitores citados. A busca textual encontrou comparação dos rótulos antigos nos testes e deduplicação por rótulo no produto. `app/folha/portas_retencao.py:477`. Igualdade em outros leitores [nao verificado].
- Testes antigos: `app/chamados/tests/test_e3_leitores_c17_chamadores.py:131`; `app/folha/tests/test_os6_botao_do_dia_c2.py:291,346`; `test_os6_botao_do_dia_c3.py:277`; `test_dono_cadastral_do_dia.py:393,460`; `test_haiku_fora_da_folha.py:615`. Preservar os testes do gravado: `app/folha/tests/test_retrato_destinos_no_core.py:93,187`.
- **Datas (ISO):** título e datas em `app/templates/folha/_retrato_o_que_fazer.html:44,47,61,87,94`. Gravadas em `app/folha/retrato_folha.py:1487`. Também aparecem em motivos diários e destrava (`:122,1323`), na Gestão, Retrato, Raio-X e PDF (`app/folha/views_gestao.py:50`; `app/folha/views_retrato.py:335,474,569`).
- Reutilizar `core.filtro.br`, que já transforma ISO em DD/MM, na apresentação, inclusive como filtro de template. Manter as datas usadas nos recortes e endereços. Atualizar o comentário antigo do template, linha 20. `app/core/filtro.py:294`; `app/folha/retrato_folha.py:114,1323`.
- Testes das datas: `app/folha/tests/test_retrato_folha_drawer.py:286,501`; `test_retrato_por_que_por_dia.py:401,416,482,517`.
- **Do retrato lavrado:** literal de apresentação em `app/templates/folha/_retrato_o_que_fazer.html:29`, incluído por `app/templates/colaboradores/partials/painel_colaborador.html:26`. Teste específico do texto antigo [nao verificado].
- **Nenhuma celula missing:** nasce em `app/folha/causas.py:113`, grava em `FechamentoMensal.causa_espelho`, `app/ponto/services/fechamento.py:1359,1451`. Exibição efetiva em `app/templates/folha/_gestao_pessoa.html:30`. Os leitores da coluna ocultam `sem_furo` (`:16`; `app/templates/ponto/_fech_linha.html:36`). Traduzir a evidência na apresentação, inclusive a antiga. Testes do gravado: `app/folha/tests/test_causas.py:124,254,1093,1196`.
- **Relavra individual sem data registrada:** depende da ausência de `relavrado_em`, gravado em `app/ponto/services/he_pendente_lavrado.py:309`. Dois literais: `app/templates/ponto/gestao_he.html:56` e `app/ponto/views.py:844`. Teste antigo: `app/ponto/tests/test_tela_gestao_he.py:114,146`.

### 5. julgamento_celula

Nasce em `app/chamados/services/fabrica_da_celula.py:211,221` e passa à descrição e nota do chamado em `app/chamados/services/disputa_emissao.py:630,643,751`. Pode aparecer no detalhe do chamado, Fio, Atendimento, Histórico e gaveta da Resolver. `app/templates/chamados/detalhe.html:70`; `fio_colaborador.html:235`; `partials/modal_fio.html:504`; `partials/_resolver_pessoa.html:74`; `app/templates/relatorios/historico_chamados.html:135`. Ocorrência no caso do laudo [nao verificado].

### 6. Testes vermelhos [nao verificado]

- **1:** ampliar o navegador existente, trocando busca, praça e empresa com a lista ainda carregando. Conferir destino e volta. `app/chamados/tests/test_smoke_central_abre_resolver.py:44–70`. A permissão já tem teste em `app/chamados/tests/test_resolver.py:147`.
- **2:** caso antigo encontrado por nome e praça após clicar em ver todos. Testar início automático, explícito, fim e ausência de período. `app/chamados/tests/test_resolver_lista.py:108–176`; navegador em `app/core/tests/test_smoke_resolver_lista.py:101,146`.
- **3:** célula coberta, faltante e batida real juntas. Exigir marca preservada, previsto correto, hora real nula e “coberto” nos dois desenhos. Incluir sobra sobreposta. `app/escala/tests/test_realizado_grade.py:8`; `app/ponto/tests/test_impar_tela.py:58`; `test_cobparc_marco_no_periodo.py:177`.
- **4:** foto antiga renderizada com os rótulos novos, datas corretas e endereço preservado. Evidência antiga mostra frase nova. HE testa tela e PDF. `app/folha/tests/test_retrato_folha_drawer.py:501`; `test_gestao_atos.py:102`; `app/ponto/tests/test_tela_gestao_he.py:114,146`.

### 7. Arquivos e teto

| Item | Arquivos de produto | Produto/teste, estimativa | [nao verificado]
|---|---|---:|
| 1 | `painel_gestao.html:625` | 4/15 |
| 2 | `views_resolver.py:510`, `resolver.html:130` | 6/20 |
| 3 | `escala/utils.py:1207`, `ponto/services/espelho.py:799`, `ponto/espelho.html:158,251` | 8/40 |
| 4 | Leitores e templates listados acima | 32/50 |

Total estimado: **50 de produto e 125 de teste**, dentro do teto [nao verificado]. O item 3 pode subir separado dos demais, pois os seus sítios de alteração são próprios. [nao verificado]

### 8. Obras vivas e conferência

- Folha: gaveta compartilhada já presente na cópia. Conferir integração com `app/docs/CORTES.md:3785,4070`. Situação do c60 no ar [nao verificado].
- Resolver Mostra a Causa: mexe na apresentação da lista e da gaveta, inclusive `resolver_caso.py` e `resolver_lavrado.py`. `app/docs/CORTES.md:4074–4084`.
- Central fatia 3: altera barra e lista do mesmo painel, preservado o transporte de filtros aprovado em `app/docs/CORTES.md:3831,3988`.
- O aval é compatível com fonte única, apresentação sem recálculo e RED primeiro. `CLAUDE.md:11–25,128`; `app/docs/LEIS.md:60`; `.claude/skills/cura-e-selos/SKILL.md:13`.
- Registros do aval: painel inicial, pessoas em Sem causa com descrição, 42 chamados e volta da HE para Folha. Dados quantitativos [nao verificado].

### 9. Perguntas de lei

**0.** O formato DD/MM foi autorizado no aval atual. Falta a sonda do caso individual para fechar o item 3, conforme `CLAUDE.md:49`.

## 30/12 19:28 · sessao 373d394cd695 · - · - · origem=Ronald (tmux)

- Rótulos dos atos gravados nas fotos nascem em `app/chamados/services/tarefa_do_dia.py:951`, chegam a `app/folha/portas_retencao.py:404` e `app/folha/retrato_folha.py:1479`. Formatar pela ação em `link_do_endereco` e `texto_das_portas_gravadas` cobre os leitores vivos e antigos, preservando a foto e a URL. O mapa de Cobrar/Abrir está sem consumidor atual (`retrato_folha.py:1158`). Não encontrei comparações de igualdade com os quatro textos em produto.
- Datas aparecem no mapa `retrato_folha.py:103`, gaveta `app/templates/folha/_retrato_o_que_fazer.html:44,47,61,87,94`, destrava `retrato_folha.py:1323`, tabela, Raio X e PDF `app/folha/views_retrato.py:335,474,569`, Gestão `app/folha/views_gestao.py:50`. Formatar DD/MM após recortar e antes de desenhar.
- Evidência nasce em `app/folha/causas.py:113`, grava em `app/ponto/services/fechamento.py:1359,1451`, aparece em `app/templates/folha/_gestao_pessoa.html:30`. Os demais leitores ocultam `sem_furo` (`_gestao_pessoa.html:16`, `app/templates/ponto/_fech_linha.html:36`). Traduzir a evidência na exibição atende também fotos antigas.
- Cabeçalho da foto `app/templates/folha/_retrato_o_que_fazer.html:29`. Texto HE literal `app/templates/ponto/gestao_he.html:56` e `app/ponto/views.py:844`; depende da ausência de `relavrado_em`, lido de `app/ponto/services/he_pendente_lavrado.py:326`.
- `julgamento_celula` nasce em `app/chamados/services/fabrica_da_celula.py:211,221`, entra na descrição e nota em `app/chamados/services/disputa_emissao.py:751,630,643`. Pode aparecer nos detalhes, Fio, Atendimento, Histórico e gaveta da Resolver (`app/templates/chamados/partials/_resolver_pessoa.html:74,129`). Exibição efetiva no caso raspado [nao verificado].
- Para RED, fotos antigas sem alteração do JSON, rótulos e URLs, datas em HTML/PDF e associação motivo/dia (`app/folha/tests/test_dono_cadastral_do_dia.py:452`, `test_retrato_por_que_por_dia.py:401,416,482,517`, `test_retrato_folha_drawer.py:286,501`), evidência (`test_gestao_atos.py:102`), atualização literal HE (`app/ponto/tests/test_tela_gestao_he.py:114,146`). Estimativa do item 4 de 20–32 linhas de produto e 30–50 de teste [nao verificado].
- Obra viva Resolver MOSTRA A CAUSA trata frases e posição do cabeçalho (`app/docs/CORTES.md:4074-4084`). Item 4 não depende dela.

## 30/12 19:28 · sessao 23212860e4c2 · - · - · origem=Ronald (tmux)

- A causa é confirmada no código: `escala/utils.py:1377-1382` cria a marca dispensada sem hora real. `ponto/services/cartorio.py:633-634,751-764` lavra a marca sem luz, e `escala/services/leitor_celula.py:185-209` a recupera. `montar_realizado_grade`, em `escala/utils.py:1178-1209`, descarta `dispensada`. O previsto já está em `hm` e `hora_marco`.
- Calendário e cartões do Espelho mostram `None` em `templates/ponto/espelho.html:158,251`. PDF omite o marco coberto, pois desenha batidas reais, sobras e isenção (`relatorios/pdf_espelho.py:581-613`). Aplicativo também usa batidas reais (`api/views.py:1470-1485,1538,1606`). Calendário do colaborador extrai apenas faltantes da grade (`colaboradores/services/calendario.py:638-640,987-1006`) e desenha batidas (`templates/colaboradores/partials/_calendario_grade.html:137-142`). Resolver exibe “não bateu” e a hora prevista (`chamados/services/resolver.py:360-388`, `templates/chamados/partials/_resolver_pessoa.html:135-136`).
- Cura: transportar `dispensada` no adaptador, conservar `hora=None` e usar `hora_marco` com “coberto” no desenho. Preservar cobertas na reconstrução por conflito com sobras (`ponto/services/espelho.py:792-799`). Alterar a hora real na origem inventaria luz na ata (`cartorio.py:751-764`) e batida para `ponto/supra_juiz.py:104-111` e `ponto/turnos.py:2923-2930`.
- A cura preserva valores, tipos, faltas e deltas. O contador da ata exclui dispensadas (`escala/services/leitor_celula.py:168`), inteligência exclui pelo leitor de marcos (`inteligencia/calculadores.py:57-70`, `relatorios/furos.py:34-36`), folha lê minutos (`ponto/services/dia_pago.py:386-419`), bordas lê `n_ok` (`ponto/services/bordas_realizado.py:51-52`).
- Contagem em produção: `ini,fim=janela_fechamento(mes,ano,c.empresa)` e `dias=espelho_do_colab(c,hoje,ini,fim,ano=ano,modo_gestor=True,agora=agora)['dias']`. Somar, para cada colaborador e competência, os dias no intervalo `ini <= d['data'] <= min(fim,hoje)` com `any(m.get('hora') is None for m in d['realizado_grade'])`. Mesma chamada da tela (`ponto/views.py:160-165`), mesmo recorte (`ponto/janelas.py:66-70`). Quantidade [não verificado].
- Outra origem possível de `None` é lâmpada desconhecida, sem luz e sem dispensada (`ponto/services/cartorio.py:715-716,980-989`, `escala/services/leitor_celula.py:185-187`). Causa do caso particular do laudo [não verificado].
- RED: extensão de `escala/tests/test_realizado_grade.py:8-35`, marcando dispensada, hora prevista, hora real nula e mantendo os demais campos. Renderizar as duas cascas do Espelho no molde `ponto/tests/test_impar_tela.py:58-73`; testar também o conflito com sobra. Contagens já seladas em `ponto/tests/test_cobparc_marco_no_periodo.py:177,188,311,400,405,461`.

## 30/12 19:28 · sessao cba3050bfe0e · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus final | onde: bin/commit_msg.sh:52

**Decisões entregues**

- H-7 — cobrança após o B3, na main da casa, usando o juiz do HEAD aprovado e a árvore do índice. Sem recibo verde, o merge é recusado com a razão. `bin/commit_msg.sh:51-60`
- H-9 — ocasião da bateria, dispensa escrita, inteira a cada sete dias e cobrança no merge documentadas. `.claude/skills/suite-e-pistas/SKILL.md:23-24`

**RED e cinco defeitos plantados**

| Defeito | Caso que o pegou |
|---|---|
| Suprimir a cobrança | Sem recibo, linha 151 |
| Cobrar outra árvore | Recibo válido, linha 153 |
| Cobrar em cópia | Linha 152 |
| Cobrar em outro ramo | Linha 152 |
| Usar juiz da candidata | HEAD sem juiz, linha 154 |

Todos devolveram rc 1 no bloco isolado de `bin/tests/test_hook_mensagem_em_toda_copia.sh:126-154`. O RED original também devolveu rc 1. Após a cura, rc 0. Certificação oficial e integração com o juiz real [nao verificado].

O selo integral ficou pendente por executar `git commit` e consultar hooks instalados (`bin/tests/test_hook_mensagem_em_toda_copia.sh:28,61,99`). As asserções anteriores foram preservadas. `bash -n` e `git diff --check` passaram.

**Teto**

| Grupo | Linhas |
|---|---:|
| Ferramenta e texto | 12/17 |
| Teste | 30/30 | [nao verificado]

**Cabeçalho proposto para `bin/volta_intermediaria.sh:6`**

```bash
# Pre-opus roda a bateria e a suite inteira com motivo. No pouso, suite inteira e bateria por selo, ate o fim. [nao verificado]
# Inteira na fatia inicial, se mudar a porta, diff ilegivel ou ultima inteira verde ausente ou com mais de 7 dias. [nao verificado]
# Dispensa com nome e motivo no recibo da arvore, cobrado no merge da main da casa. O tempo sai na ultima linha do log.
```

Diff entregue na cópia, sujeito ao rito de mão única e APROVA-DIFF (`CLAUDE.md:352-354`).

## 30/12 19:26 · sessao 1c37225c0f97 · - · - · origem=Ronald (tmux)

Itens 1 e 2 cabem estimadamente em 10 linhas de produto e 30 de testes [nao verificado]. A Central monta o endereço da Resolver no clique, lendo os filtros atuais da tela. A alteração precisa entrar em `app/templates/chamados/painel_gestao.html:625`. O texto do vazio fica em `app/templates/chamados/resolver.html:130`, reutilizando `ver_todos_url`, já calculado em `app/chamados/views_resolver.py:490`. A gaveta da Folha usa outro template com período fechado pela competência (`app/chamados/views_resolver.py:551`, `app/templates/chamados/partials/_resolver_pessoa.html:58`). Detalhes e referências enviados ao coordenador.

## 30/12 19:24 · sessao 81269cf06485 · RETRATO-POR-EVENTO · leitura · origem=Code

RESUMO: achado | desenho que cabe: nenhum | fatos sem registro: 3 | proximo: devolver custo e lacunas ao Ronald | onde: app/folha/export.py:1060

Os anexos são citados pela numeração do texto raspado fornecido. Os três achados contam famílias de atos, cuja frequência em produção é [nao verificado].

## 1. Fatos

E = EventoCelula, A = AvisoResolver, F = mudança em FechamentoMensal.atualizado_em. Cada registro guarda pessoa e hora, mas F conserva somente a última atualização. `?` significa condicional. (app/escala/models.py:2129-2152, app/chamados/models.py:5772-5785, app/ponto/models.py:484)

| Ato | E | A | F | Onde |
|---|---|---|---|---|
| Decidir na Resolver | ? | Sim | ? | app/chamados/services/validacao.py:859-873,1094 |
| Decidir na Central | ? | Não | ? | app/chamados/views.py:799,1110 |
| Decidir no fio | ? | ? | ? | app/chamados/services/fio.py:1018-1151 |
| Resposta da pessoa | ? | Não | ? | app/chamados/models.py:5330-5389 |
| Criar ausência | ? | ? | ? | app/ponto/signals.py:179-190 |
| Aprovar ausência | ? | ? | ? | app/ponto/services/ausencia.py:1333-1376 |
| Recusar ausência | ? | ? | ? | app/ponto/services/ausencia.py:235-276 |
| Folga aceita | ? | ? | Sim | app/chamados/services/validacao.py:641-642, app/ponto/portas/celula.py:827-839 |
| Permuta | ? | ? | Sim, ambos | app/ponto/portas/celula.py:1395-1397,1474-1476 |
| Feriado individual | ? | ? | Sim | app/ponto/views.py:3763, app/ponto/portas/celula.py:827-839 |
| Feriado geral | ? | Não | ? | app/ponto/services/cadastro_futuro.py:70-96 |
| Registrar batida | ? | ? | Sim | app/ponto/registro_batida.py:228-236 |
| Retratar batida | ? | ? | Sim | app/ponto/services/flip_batida.py:80-112 |
| Corrigir batida | ? | ? | Sim | app/ponto/registro_batida.py:383-408 |
| Decidir HE | Não direto | Sim na Resolver | Sim | app/ponto/portas/he.py:237-260, app/chamados/services/resolver_he.py:134,168 |
| Vínculo e escala | ? | ? | ? | app/ponto/portas/celula.py:405-447,536-611 |
| **Cadastro: código Domínio** | **Não** | **Não** | **Não** | app/colaboradores/views.py:1619,1633, app/folha/export.py:1060-1068 |
| **Rubrica/homologação** | **Não** | **Não** | **Não** | app/folha/rubricas.py:18-41, app/folha/export.py:1224-1250 |
| **Cadastro: isenção de ponto** | **Não** | **Não** | **Não** | app/chamados/signals.py:304-316, app/folha/export.py:1450-1456 |
| Aprovar individualmente | Não | Não | Sim | app/ponto/services/fechamento.py:1647-1702 |
| Aprovar lote, reabrir lote, reabrir individualmente | Não | Não | Não | app/ponto/services/fechamento.py:1647-1702 |
| Recalcular | Não direto | Não | Sim | app/ponto/services/fechamento.py:1412-1425 |

Aprovação e reabertura mudam o estado do fechamento, mas esse estado não decide a pertença à lista por motivo. (app/folha/export.py:1038-1042)

Há lacunas adicionais condicionais: resposta sem célula, ausência sem mudança de insumo e conferência de data na Central. Sua incidência na lista é [nao verificado]. (app/chamados/models.py:4038-4040,5330-5389, app/chamados/services/validacao.py:1189-1198)

**Avisos.** O código aceita atos de decidir, validar, cobrar, conversar, ausência, veredito, batida, permuta, feriado e disputa quando identificados como originários da Resolver. (app/chamados/services/lista_resolver_lavrada.py:300-333,367-384)

Chamam a emissão diretamente HE, folga, recusa, régua, notas e descarimbo de perguntas. Os sinais cobrem ainda chamados, disputas, batidas, ausências, células, escala e propostas. (app/chamados/services/resolver_he.py:134,168, app/chamados/services/limbo_folgas.py:130, app/chamados/services/validacao.py:1094, app/chamados/views.py:505, app/chamados/views_resolver.py:612, app/chamados/views_cobrar.py:132, app/chamados/services/fio.py:1242, app/chamados/models.py:4134-4138, app/chamados/signals.py:415-489)

Central sem origem Resolver, resposta simples da pessoa, cadastro, homologação, aprovação/reabertura e recálculo isolado ficam fora dessa emissão. Em produção apareceram somente 19 avisos de HE. (app/chamados/services/lista_resolver_lavrada.py:300-326, x_4_medidas.txt:20)

## 2. Conta antes da foto

- Batida, permuta, folga, validação aplicável e HE disparam recálculo pela porta, normalmente após confirmar a transação. Há tratamento de falha. (app/ponto/services/fechamento.py:2323-2440)
- Ausência pode somente invalidar a conta gravada. Vínculo e escala podem pedir recálculo ao consumidor de cada minuto. Prazo máximo de conclusão [nao verificado]. (app/ponto/services/fechamento.py:2138-2185, app/chamados/reconciliador.py:1743-1768, app/config/crons.py:454)
- Produção, 752 comparações com o último fato: 484 refeitas em até 15 minutos, 167 depois, 97 fechamentos mais velhos e quatro inexistentes. (x_4_medidas.txt:35-37)
- O universo vem de FechamentoMensal. O furo de espelho consulta célula, veredito e vínculo vivos. Pode soltar a pessoa antes do recálculo. (app/folha/export.py:858-861,1567-1573)
- Cadastro zero, horas e rubricas dependem também da conta gravada. HE depende da foto mensal de HE e da decisão atual. A saída antes do recálculo não é garantida. (app/folha/export.py:1098-1257)

## 3. Somente linhas afetadas

`classificar_export` já aceita fechamentos recortados. Falta propagar o conjunto de pessoas por `dias_que_seguram`, `fora_da_folha` e `montar_linhas`. Estimativa de 12–20 linhas [nao verificado]. (app/folha/export.py:953-981, app/folha/fora_da_folha.py:129,191, app/folha/retrato_folha.py:1394)

Dependências a preservar:

- Ordem do universo pelo banco, catálogo, rubricas, feriados, competência e leitura da foto de HE da empresa. (app/folha/export.py:858-861,977-981,1180-1265)
- Carga em lote de férias e batidas. O turno de férias de outra pessoa pode ampliar a janela comum. (app/folha/export.py:532-587, app/folha/fora_da_folha.py:228-242)
- Fila de tarefas que depende do universo inteiro, além dos caches por pessoa e dia. (app/chamados/juizes.py:1829-1875, app/chamados/services/tarefa_do_dia.py:557-613,775-792)
- Totais e ordenação são derivados das linhas. A paginação de 50 é posterior, na tela. (app/folha/retrato_folha.py:126-159,1431-1487, app/folha/views_gestao.py:103,183)

Igualdade exata do recorte ainda precisa ser demonstrada [nao verificado]. Uma foto parcial com hora nova diria que todas as linhas foram atualizadas naquele instante. Poderia ainda apagar indevidamente o aviso de desatualizada. (app/folha/management/commands/lavrar_retrato_folha.py:75-79, app/folha/retrato_folha.py:1652-1674, app/templates/folha/_gestao_barra.html:6)

## 4. Custo diário

Foto inteira da empresa 2 em janeiro: 43,7 s para 478 pessoas. Todas as oito fotos: 104,7 s. (x_4_medidas.txt:4-12)

| Desenho | Conta em minutos de máquina | Teto de 20 |
|---|---|---|
| **a** Todos os fatos | Dia 28: `(93×43,7 + 23×43,1 + 71×6 + 5×9,3 + 25×1 + 7×1,6)/60 = 92,73`. Dias 27/29/30: 84,19 / 88,86 / 67,51. (x_4_medidas.txt:21-22) | Estoura |
| **b** Véspera ou antes | Dia 28: `(74×43,7 + 23×43,1 + 42×6 + 5×9,3 + 12×1 + 7×1,6)/60 = 75,78`. Dias 29/30: 68,83 / 57,59. Só células. (x_4_medidas.txt:49-51) | Estoura |
| **c** Situação mudou | `(6×43,7 + 1×9,3 + 3×6)/60 = 4,83`. Incluindo motivo: 5,55. (x_4_medidas.txt:65-84) | Passa somente na estimativa |
| **d** Situação ou dias mudaram | `(41×43,7 + 1×9,3 + 21×6)/60 = 32,12`. (x_4_medidas.txt:70,77,84) | Estoura |
| **e** Linhas afetadas | `44/478 = 0,092 s/linha`. Dia 28: `(2211+1474)×0,092/60 = 5,65`. Dias 29/30: até 6,42 / 5,49 na mesma hipótese, somando todos os 1.188 fechamentos e 19 avisos a cada dia. (x_4_medidas.txt:18-20,42-44) | Passa somente na estimativa |

Mesmo o corte de dia encerrado custa 45,72 / 35,70 / 20,39 minutos nos dias 28–30. Faltam a distribuição por empresa/competência dos outros dias e a idade dos fatos de fechamento. (x_4_medidas.txt:52-54)

Em **c/d** foram medidas diferenças entre duas fotos, sem observar mudanças intermediárias nem o custo de descobrir a mudança. Falta também a comparação das empresas 1 e 4. (x_4_medidas.txt:58-85)

Em **e**, a divisão ignora os custos fixos e a fila global. O tempo unitário real é [nao verificado]. (app/chamados/juizes.py:1829-1875, app/folha/export.py:977-981)

**Prova de lacuna em produção:** uma pessoa da empresa 2, janeiro, mudou de situação sem fato de célula nem fechamento novo. Os avisos daquele dia foram de outra empresa/competência. O ato causador é [nao verificado]. (x_4_medidas.txt:26,65-70)

## 5. Não se perde

`lavrado_em` guarda o início, mas um fato pode receber sua hora antes desse instante e confirmar a transação depois da leitura. Uma fronteira exclusivamente temporal pode perdê-lo. (app/ponto/portas/celula.py:1726-1738, app/folha/management/commands/lavrar_retrato_folha.py:74-79)

Há armazenamento existente em `ParametroSistema.valor`, por empresa e chave. Candidato a guardar por competência os identificadores e versões já observados, confirmados na mesma transação da foto. Viabilidade e tamanho [nao verificado]. (app/core/models.py:251-274, app/chamados/management/commands/marcar_corte_sla.py:30)

A trava existente do consumidor é por esquema. A manhã tem outra trava. A unicidade de RetratoFolha impede duplicar registros físicos, mas permite duas lavras sobrescreverem-se. A checagem dos fatos e a publicação precisariam compartilhar a trava do escritor. (app/chamados/reconciliador.py:1545-1577, bin/encadeado.sh:82-86, app/folha/models.py:467-471)

Eventos processados e avisos confirmados são purgados após sete dias. (app/chamados/reconciliador.py:1543,1740, app/chamados/services/lista_resolver_lavrada.py:407-418)

## 6. Manhã

A chamada direta ao mesmo comando pelo consumidor preservaria o carimbo operacional da manhã. O envelope grava por rotina, empresa e dia. A corrente espera esse arquivo e alarma sua ausência. (bin/cron_run.sh:22-35, bin/encadeado.sh:89-105)

Cadeia: `vigiar_txt_dominio` → `lavrar_retrato_folha` → `vigiar_pausa_export` → `vigiar_retido_calado`. (app/config/crons.py:1760,1800,1824,1831)

O frescor poderá indicar atualização por fato mesmo se a manhã falhar. Ele compara a foto com o fechamento, enquanto o alarme operacional continua pela corrente. A manhã deve efetivamente concluir sua lavra antes de retornar sucesso. (app/folha/retrato_folha.py:1652-1674, bin/cron_run.sh:22-35)

O consumidor tem orçamento de 45 s, quase o tempo de uma foto da empresa 2. (app/chamados/reconciliador.py:1544, x_4_medidas.txt:7)

## 7. Censo de leitores e escritores

- **Escritor único:** app/folha/management/commands/lavrar_retrato_folha.py:77.
- **Leitores diretos:** app/folha/views_retrato.py:202, app/folha/retrato_folha.py:1653, app/folha/vigia_retido_calado.py:59, app/colaboradores/views.py:1142, app/escala/services/cadastro_realidade.py:660.
- **Indiretos:** tela, PDF e raio-X (app/folha/views_retrato.py:306,418,552), Gestão (app/folha/views_gestao.py:261,353,360,367), gaveta (app/colaboradores/views.py:1235), sonda (app/folha/management/commands/sondar_botoes_do_retrato.py:43), cadastro A11 (app/escala/services/cadastro_realidade.py:1112).
- **Hora:** a tela usa a menor hora das empresas selecionadas. O frescor lê `lavrado_em` por empresa/competência. (app/folha/views_retrato.py:211-222, app/folha/retrato_folha.py:1665)
- **Testes:** três consultas constantes (app/folha/tests/test_frescor_do_retrato.py:165), recorte sem consultas extras (app/folha/tests/test_retrato_folha_periodo.py:439), tela sem cálculo (app/folha/tests/test_gestao_folha.py:475,904), escritor único (app/folha/tests/test_retrato_folha_um_derivador.py:60), instante único (app/chamados/tests/test_e3_r3_c15_sem_banco.py:101,231), competência (app/chamados/tests/test_e3_r3_c16_sem_banco.py:96), consumidor (app/ponto/tests/test_o_outbox_celula.py:481,534,565, app/ponto/tests/test_os6_turno_aberto_saida.py:107,125), horários (app/core/tests/test_contract_crons_duracao_horario.py:16,42,75).

## 8. Teto de linhas

Nenhum desenho satisfaz integralmente o aval. Para **e**, estimativa de produto [nao verificado]:

- Recorte e equivalência da janela, 17–40 linhas (app/folha/export.py:953, app/folha/fora_da_folha.py:191, app/folha/retrato_folha.py:1394).
- Fusão ordenada das linhas, 15–25 (app/folha/management/commands/lavrar_retrato_folha.py:67).
- Leitura dos fatos, marca persistente, agrupamento e trava compartilhada, 50–90 (app/chamados/reconciliador.py:1640, app/chamados/management/commands/consumir_eventos_celula.py:18, app/folha/management/commands/lavrar_retrato_folha.py:48).

Total estimado: **82–155 de produto, 180–260 de teste** [nao verificado]. A hora única continua sendo impedimento mesmo no limite inferior. (x_1_aval.txt:14-16, app/folha/management/commands/lavrar_retrato_folha.py:75)

## 9. Perguntas de lei

**0.** O aval já manda retornar ao Ronald quando falta fato importante ou o custo excede 20 minutos. A construção fica parada nesse corte. (x_1_aval.txt:9, CLAUDE.md:274-281, .claude/skills/fila-e-dossie/SKILL.md:32-34)

## 30/12 19:23 · sessao 9f6fc7c7c854 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: revisão da cobrança do recibo | onde: bin/commit_msg.sh [nao verificado]

Nenhum arquivo foi alterado. Testes e defeitos plantados permanecem [nao verificado]. [nao verificado]

## 30/12 19:23 · sessao dc57763d7653 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code | onde: app/chamados/services/resolver_caso.py:176

**T-1 concluída.** Ambos os desvios e comentários foram retirados.

**T-2 confirmada por leitura estática.** `ChamadosConfig.ready()` importa `signals`, que importa `lista_resolver_lavrada`, que carrega `resolver` e `resolver_caso`. Ambos os consumidores também importam `resolver` no topo.

- `app/chamados/apps.py:10`
- `app/chamados/signals.py:16`
- `app/chamados/services/lista_resolver_lavrada.py:23`
- `app/chamados/services/resolver_caso.py:25`
- `app/chamados/services/resolver_lavrado.py:15`

Nenhum carregamento incompatível encontrado. Processos em produção [nao verificado].

**RED estrutural:** `grep -c hasattr` caiu de 1 para 0 em cada arquivo. O mutante que restaura os desvios volta a produzir 1.

**Numstat:** 2 adições, 6 remoções, redução líquida de 4 linhas de produto e zero de teste (`resolver_caso.py:176`, `resolver_lavrado.py:175`). [nao verificado]

Diff entregue na cópia, sem commit e sem execução da suíte. [nao verificado]

## 30/12 19:22 · sessao e4a97beddc2d · - · - · origem=Ronald (tmux)

**5. Persistência e concorrência.** `lavrado_em` guarda o início da rodada, mas um fato pode receber hora antes desse início e confirmar sua transação depois da leitura. A comparação por hora ou pelo maior identificador não garante sua descoberta. Um local persistente existente é `ParametroSistema.valor`, por empresa e chave, armazenando os identificadores e versões observados, confirmados na mesma transação da publicação. Viabilidade e custo ainda estimados. `app/folha/models.py:461`, `app/ponto/portas/celula.py:1726`, `app/chamados/services/lista_resolver_lavrada.py:367`, `app/ponto/models.py:484`, `app/core/models.py:251`.

EventoCelula processado é apagado após sete dias, e AvisoResolver confirmado também. As baixas pertencem aos consumidores atuais. `app/chamados/reconciliador.py:1543,1740`, `app/chamados/services/lista_resolver_lavrada.py:407–418`.

A trava existente é `pg_try_advisory_lock` por esquema, tomada pelo comando consumidor. A manhã usa outro `flock`. O escritor possui unicidade por empresa/competência, mas duas lavras podem sobrescrever-se. A trava compartilhada precisa cobrir leitura, montagem e gravação. O consumidor tem teto de 45 segundos. `app/chamados/reconciliador.py:1544–1577`, `app/chamados/management/commands/consumir_eventos_celula.py:18–23`, `bin/encadeado.sh:82–86`, `app/folha/models.py:467–471`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`.

**6. Manhã.** Chamada interna ao escritor mantém o carimbo e alarme da manhã, desde que não passe pelo envelope do lavrador nem simule sucesso da manhã quando a trava estiver ocupada. O consumidor roda cada minuto. A cadeia lê `vigiar_txt_dominio` → `lavrar_retrato_folha` → `vigiar_pausa_export` → `vigiar_retido_calado`. Carimbo por nome, empresa e dia, somente saídas 0/2, falta de carimbo alarma. `app/config/crons.py:454,1760,1800,1824,1831`, `bin/cron_run.sh:22–35`, `bin/encadeado.sh:89–105`. Frescor pode declarar atualizado após a rodada por fato mesmo com falha matinal, pois mede exclusivamente os carimbos da foto e do fechamento. `app/folha/retrato_folha.py:1652–1674`.

**7. Censo de produção.**

- Escritor único `app/folha/management/commands/lavrar_retrato_folha.py:77`.
- Leitores diretos `app/folha/views_retrato.py:202`, `app/folha/retrato_folha.py:1653`, `app/folha/vigia_retido_calado.py:59`, `app/colaboradores/views.py:1142`, `app/escala/services/cadastro_realidade.py:660`.
- Leitores indiretos tela, PDF, raio-X `app/folha/views_retrato.py:306,418,552`. Gestão da folha `app/folha/views_gestao.py:261,353,360,367`. Gaveta `app/colaboradores/views.py:1235`. Sonda `app/folha/management/commands/sondar_botoes_do_retrato.py:43`. Cadastro A11 `app/escala/services/cadastro_realidade.py:1112`. Vigia retido calado `app/folha/management/commands/vigiar_retido_calado.py:33`. Contador de frescor `app/folha/retrato_folha.py:1694`, sem chamador de produção encontrado.
- Hora exibida é menor hora das empresas selecionadas, sinal constante para todas as pessoas de uma competência. Misturar linhas tornaria essa afirmação incorreta e poderia apagar aviso de desatualização de pessoa não relavrada. `app/folha/views_retrato.py:211–213`, `app/folha/views_gestao.py:324–338`, `app/templates/folha/_gestao_barra.html:6`, `app/folha/retrato_folha.py:1665`.
- Testes `app/folha/tests/test_frescor_do_retrato.py:165` (3 consultas), `test_retrato_folha_periodo.py:439` (sem consultas extras), `test_gestao_folha.py:475,481,904` (leitura sem cálculos, consultas constantes), `test_retrato_folha_um_derivador.py:60–96` (escritor único), `app/chamados/tests/test_e3_r3_c15_sem_banco.py:101,231,238` (instante), `test_e3_r3_c16_sem_banco.py:96` (competência), `app/ponto/tests/test_o_outbox_celula.py:163,209,250,481,505,513,534,565` (baixa, falhas, trava, lote, prazo), `test_os6_turno_aberto_saida.py:107,125` (corte e falha), `app/chamados/tests/test_contract_crons.py:112,238,280,288,340,474,548,614,639`, `app/core/tests/test_contract_crons_duracao_horario.py:16,42,75`.

## 30/12 19:22 · sessao f6fdbbb4e7b3 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: verificação do Code e integração do seletor | onde: bin/suite_impacto_host.sh:471

Diff entregue na cópia, sem commit. [nao verificado]

### Decisões

| Decisão | Implementação |
|---|---|
| H-1 | Ocasião `--pouso` explícita e encaminhada por `--motivo pouso`. `bin/volta_intermediaria.sh:30,76` |
| H-2 | Plano da candidata. Falha ou ausência do seletor executa todos os selos e termina com 71. `bin/suite_impacto_host.sh:411,498` |
| H-3 | Acumula vermelhos e infraestruturas, preservando os tetos. Vermelho vence infra de outro selo. `bin/suite_impacto_host.sh:23,482` |
| H-4 | Cada selo roda isoladamente. O executor externo recolhe seu rc e chama `grava`. Recusa da gravação devolve 71. `bin/suite_impacto_host.sh:487,496` |
| H-5 | Diagnóstico agregado reconhecido pela volta. `bin/suite_impacto_host.sh:499`, `bin/volta_intermediaria.sh:24` |
| H-6 | Contagem de verdes e soma dos rodados e dispensados. `bin/suite_impacto_host.sh:501` |
| H-8 | Deixada fora pelo teto de ferramenta. `bin/volta_intermediaria.sh:61` |

### Teto

Contagem de acréscimos e exclusões pelo `git diff --numstat` contra a BASE.

| Arquivo | + | − | Total |
|---|---:|---:|---:|
| `bin/suite_impacto_host.sh:22` | 45 | 5 | 50 |
| `bin/volta_intermediaria.sh:6` | 4 | 4 | 8 |
| **Ferramenta** | **49** | **9** | **58/58** |
| `bin/tests/test_suite_impacto.py:123` | 55 | 1 | 56 |
| `bin/tests/test_volta_intermediaria_rc.sh:94` | 2 | 2 | 4 |
| **Testes** | **57** | **3** | **60/60** | [nao verificado]

### RED e execução local

- `bin/tests/test_suite_impacto.py` — **93 testes passaram**, incluindo os três novos casos a partir da linha 1086.
- `bin/tests/test_volta_intermediaria_rc.sh` — passou. A asserção da linha 94 agora exige `--pouso` para o motivo correspondente e preserva o contrato do pre-opus.
- Na BASE, os três novos testes e a asserção do motivo pouso falharam pela ausência da nova ocasião. `bin/tests/test_suite_impacto.py:1083`, `bin/tests/test_volta_intermediaria_rc.sh:94`.

### Cinco defeitos plantados

Todos produziram RED em cópias descartáveis durante o ensaio local.

| Defeito | Caso que o detectou |
|---|---|
| Parar no primeiro vermelho | Segundo vermelho ausente. `bin/tests/test_suite_impacto.py:1092` |
| Parar no primeiro timeout | Selos seguintes ausentes. `bin/tests/test_suite_impacto.py:1110` |
| Ignorar a dispensa | Selo dispensado executado. `bin/tests/test_suite_impacto.py:1117` |
| Devolver verde com plano falho | Rc 0 em vez de 71. `bin/tests/test_suite_impacto.py:1121` |
| Recolher rc da saída livre | Resultado forjado no recibo. `bin/tests/test_suite_impacto.py:1093` |

A integração com o seletor e o recibo reais, o tempo da nova bateria e a certificação do Code e do opus permanecem **[nao verificado]**. A bateria completa não foi executada.

## 30/12 19:21 · sessao 46f80c7f13fa · - · - · origem=Ronald (tmux)

O desenho **e** aceita recorte por pessoas com cerca de 12–20 linhas de propagação do filtro [nao verificado]. A equivalência exige preservar a ordem, a fila global, as configurações da empresa e a janela ampliada por férias de outra pessoa. A foto parcial também contraria a hora única da rodada. `app/folha/export.py:858,953,974,1180`; `app/folha/fora_da_folha.py:151,218,242`; `app/chamados/juizes.py:1840`; `app/folha/management/commands/lavrar_retrato_folha.py:75`.

A retenção por espelho lê veredito, célula e vínculo atuais, ignorando os antigos campos do fechamento. Pode liberar antes do recálculo mensal. Cadastro zero, homologação das rubricas e tipo da retenção ainda dependem de campos mensais gravados. `app/folha/export.py:1098,1166,1234,1495,1567`; `app/folha/retrato_folha.py:1362`.

O custo proporcional de 0,092 s por pessoa produziria aproximadamente 4,7–6,4 min/dia pelos fatos brutos de 27–30/12 [nao verificado]. A divisão ignora custos fixos da fila, catálogo e cargas em lote. `app/chamados/juizes.py:1829`; `app/folha/export.py:977`.

A hora única informa a atualização de todas as linhas e participa do aviso de frescor. Avançá-la com linhas antigas pode apagar o aviso indevidamente. `app/folha/views_retrato.py:211`; `app/folha/views_gestao.py:320`; `app/folha/retrato_folha.py:1652`.

## 30/12 19:21 · sessao 1b24b9cb395d · - · - · origem=Ronald (tmux)

Matriz encaminhada ao agente principal, incluindo três famílias comprovadas de lacunas de pertença — código Domínio, rubrica/homologação e isenção de ponto — e os três atos de aprovação/reabertura que não atualizam o carimbo. As lacunas condicionais e a ausência de garantia de recálculo anterior à foto também foram documentadas com referências.

## 30/12 19:20 · sessao b03bfe0a52ea · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação opus | onde: bin/tests/test_selos_pouso.sh:108

Entregues os três arquivos solicitados, sem commit. [nao verificado]

### S-1 a S-9

| Decisão | Implementação |
|---|---|
| S-1 | Base do deploy e diff integral, incluindo renomeações e exclusões. `bin/selos_pouso.py:11-47` |
| S-2 | Dependências exatas, pastas, selo novo e impressão digital. `bin/selos_pouso.py:59-75` |
| S-3 | Alteração nas cinco peças obriga execução inteira. `bin/selos_pouso.py:6,45` |
| S-4 | Envelhecimento da inteira verde após sete dias. `bin/selos_pouso.py:53-56` |
| S-5 | Vermelho em anotação torna o selo obrigatório até revisão da impressão. `bin/selos_pouso.py:66-69` |
| S-6 | Conferência dos resultados, topo, limpeza e gravação atômica. `bin/selos_pouso.py:78-102` |
| S-7 | Cobrança por árvore, elo, base e precedência do vermelho mais recente. `bin/selos_pouso.py:104-114` |
| S-8 | 61 registros com `anota: true`, incluindo os oito sem prova histórica. `bin/tests/test_selos_pouso.sh:105-107` |
| S-9 | Biblioteca padrão e tratamento conservador de erros de leitura. `bin/selos_pouso.py:2-8,124-125` |

### Teto

| Arquivo | Linhas novas | Teto |
|---|---:|---:|
| `bin/selos_pouso.py` | 125 | 125 |
| `bin/tests/test_selos_pouso.sh` | 109 | 110 |
| `bin/selos_pouso.json` | 760 | Isento |

Contagem feita com `git diff --no-index --numstat /dev/null <arquivo>`, pois os três arquivos ainda estão sem registro no índice.

### Mapa de dependências

Oito selos ficaram vigiando `bin/` inteira.

- `test_fonte_unica_antes_do_uso.sh` — `bin/selos_pouso.json:225`
- `test_git_b3_direto.sh` — `bin/selos_pouso.json:233`
- `test_grep_q_sem_sigpipe.sh` — `bin/selos_pouso.json:241`
- `test_hook_stop_borda.sh` — `bin/selos_pouso.json:371`
- `test_orcamento_contexto.sh` — `bin/selos_pouso.json:433`
- `test_parei_estaciona_so_a_obra.sh` — `bin/selos_pouso.json:449`
- `test_raia_declarada_no_estado.sh` — `bin/selos_pouso.json:515`
- `test_verificador_grava_so_laudo.sh` — `bin/selos_pouso.json:724`

Nenhum dos 61 candidatos ficou fora do mapa. `bin/tests/test_selos_pouso.sh:105`

As impressões foram geradas com `PYTHONDONTWRITEBYTECODE=1 python3 -`, usando:

```python
for nome, reg in v['selos'].items():
    reg['impressao'] = hashlib.sha256(
        (Path('bin/tests') / nome).read_bytes()
    ).hexdigest()
```

### Teste local [nao verificado]

O RED inicial apresentou `ModuleNotFoundError: No module named 'selos_pouso'`. Após a construção, a execução terminou com rc 0 e 121 linhas `OK`. `bin/tests/test_selos_pouso.sh:8-108`

```text
OK: mapa real test_vigia_logins_sem_sobreposicao.sh
OK: mapa real test_vigia_sem_veredito.sh
OK: mapa real test_volta_intermediaria_rc.sh
test_selos_pouso: OK
```

[Saída completa do teste](/tmp/tmp.2RXqNMinoh/saida_selos_pouso.txt) [nao verificado]

### Oito defeitos plantados

Cada alteração isolada, executada numa cópia temporária da ferramenta, retornou rc 1.

| Defeito | Caso que apresentou RED |
|---|---|
| Trocar `--no-renames` por `--find-renames` | Duas pontas e apagado — `bin/tests/test_selos_pouso.sh:66` |
| Ignorar impressão divergente | Impressão velha no comboio seguinte — `:68` |
| Retirar a obrigação por mudança de porta | Mudou executor — `:94` |
| Trocar `>` por `>=` no prazo | Idade inteira de sete dias — `:58` |
| Aceitar resultado repetido | Resultado repetido — `:72` |
| Ignorar a árvore na cobrança | Outra árvore — `:77` |
| Aceitar recibo vermelho | Vermelho mais novo vence verde — `:87` | [nao verificado]
| Retirar a guarda do vermelho em anotação | Vermelho que dispensaria fica obrigatório — `:88` |

A certificação oficial, a integração com a parte 2 e a medição dos dois pousos continuam **[nao verificado]**.

## 30/12 19:16 · sessao 5a022b038bb6 · ACABAMENTO-DO-LAUDO-3012 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: dossie apos RETRATO-POR-EVENTO | onde: CLAUDE.md:255 [nao verificado]

- **(1) Busca junto — verde.** A emenda respeita o corte anterior e os filtros aceitos pela Resolver (app/docs/CORTES.md:3832; app/chamados/views_resolver.py:122).
- **(2) Vazio — verde.** Reutiliza o caminho existente de ver todos (app/chamados/views_resolver.py:465).
- **(3) None — verde.** Preservar a marca dispensada na fonte respeita L-001 e L-002 (app/escala/utils.py:1377; app/escala/utils.py:1207).
- **(4) Palavras — verde.** A formatação na apresentação preserva a foto gravada (app/docs/CORTES.md:712).
- **Entrada e rito — verde.** Teto, RED, mão única, verificação final e deploy compatíveis (CLAUDE.md:163,277; .claude/skills/raias-e-pouso/SKILL.md:19).

**Observações**

1. A referência do botão Resolver nesta cópia é app/templates/chamados/painel_gestao.html:613.
2. Provar o vazio também após troca dinâmica de filtros (app/templates/chamados/partials/_js_resolver.html:155).
3. A causa no caso real do laudo e sua ocorrência nos demais leitores seguem [nao verificado].
4. Cobrar e Abrir também têm rótulos em app/folha/retrato_folha.py:1154.
5. O brief deve fechar o censo e os selos de tela devem cobrir ambas as cascas (.claude/skills/fila-e-dossie/SKILL.md:34; .claude/skills/front-ui/SKILL.md:16).
6. Arquivo literal separado, registro da obra no BACKLOG e situação do c60 [nao verificado].

## 30/12 19:15 · sessao 153b9839e0f4 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: dossie Codex | onde: .claude/skills/fila-e-dossie/SKILL.md:34

1. Gatilho por fato e consumidor existente respeitam a proibição de cron periódico de relavra. app/docs/BACKLOG.md:1716; app/config/crons.py:454
2. Escritor único, competência e empresa respeitam o desenho vigente. app/folha/management/commands/lavrar_retrato_folha.py:77
3. Preservar a corrente da manhã e seus alarmes atende à regra de encadeamento. bin/cron_run.sh:22
4. Hora e aviso são compatíveis com a apresentação aprovada em 29/12. app/docs/CORTES.md:3776
5. As quatro emendas resolvem os conflitos anteriores. app/docs/PROMPTS.md:1341,2014,2025; app/docs/CORTES.md:3052
6. Dossiê, teto, ordem e divisão Codex/opus respeitam as regras vigentes. CLAUDE.md:255,277,331
7. Rito de verificação, comboio, certificação e pouso compatível. app/docs/CORTES.md:4066; .claude/skills/cura-e-selos/SKILL.md:50; app/docs/LEIS.md:135
8. Observação 1. Aval lido pelo anexo. Arquivo literal na cópia [nao verificado]. Há registro histórico do censo anterior. app/docs/RELATO-ARQUIVO.md:47173
9. Observação 2. Os 603 colaboradores informados ainda precisam de estratificação conforme a regra de entrada. CLAUDE.md:264
10. Observação 3. EventoCelula não guarda empresa nem competência. O dossiê precisa fechar esse recorte e a cobertura dos avisos. app/escala/models.py:2141; app/chamados/services/lista_resolver_lavrada.py:367
11. Observação 4. A trava precisa cobrir também a concorrência com a rodada da manhã. app/folha/management/commands/lavrar_retrato_folha.py:77
12. Observação 5. O consumidor já tem teto de 45 segundos. Custo atual, volume diário e cumprimento dos 15 minutos [nao verificado]. app/chamados/reconciliador.py:1544
13. Observação 6. A ordem entre recálculo gravado e nova foto precisa ser provada no dossiê. app/chamados/reconciliador.py:1700; app/folha/retrato_folha.py:1665

_8948 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
