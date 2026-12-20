# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 08:41** · publicado em **20/12/2026 08:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 08:41 · sessao 08281a72e63d · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e opus verificar o diff | onde: app/templates/colaboradores/partials/painel_situacional.html:168

Verde de sintaxe. Execução dos testes, REDs e mutantes [nao verificado]. [nao verificado]

## Cura entregue

| Decisão | Alteração |
|---|---|
| D1 | Função única de filtro, com invalidação imediata e preservação do foco e cursor. `painel_situacional.html:168-215` |
| D2 | Validação HTTP e da raiz, preservação do recorte e aviso de falha. `painel_situacional.html:180-217` |
| D3 | Consultas somente leitura e gravações explícitas de praça ordenadas. `painel_situacional.html:160-193`, `colaboradores/views.py:2735` |
| D4 | Total atualizado a cada montagem. `painel_situacional.html:245` |
| D5 | Enter interceptado pela porta comum. `painel_situacional.html:259` |
| D6 | Recorte aplicado e marcador de reabertura incorporados ao envelope existente. `_ps_linha.html:4`, `_drawer_diagnostico.html:4` | [nao verificado]
| D7 | Regularização com contexto de volta e destino padrão no dashboard. `colaboradores/views.py:3151`, `_form_regularizar.html:5` |

Catraca reduzida de 47 para 46 pendentes. `app/core/tests/test_selo_volta_ao_contexto.py:638`.

## Mutantes propostos para o RED-CERTO

| Decisão | Mutante | Teste que deve matá-lo | [nao verificado]
|---|---|---|
| D1 | Postergar a invalidação para depois do debounce. | Smoke:398, Smoke:370 |
| D2 | Restaurar a aceitação indiscriminada da resposta e o tratamento silencioso de erros. | Smoke:422 |
| D3 | Restaurar a escrita incondicional de praça e retirar a distinção das consultas no navegador. | HTTP:50, Smoke:434 |
| D4 | Recolocar `__psTotalServidor` dentro da instalação única. | Smoke:461 |
| D5 | Retirar `event.preventDefault()` do submit do painel. | Smoke:473 |
| D6 | Retirar os filtros situacionais e o marcador do envelope do diagnóstico. | Smoke:482, HTTP:72 |
| D7 | Restaurar o redirect direto ao partial e retirar `contexto_volta` do formulário. | HTTP:72, HTTP:89 |

**Smoke** = `app/core/tests/test_smoke_clique_painel_situacional_busca.py`

**HTTP** = `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py`

Motivos de falha previstos por leitura do código. Morte efetiva dos mutantes [nao verificado].

## Diff

Entregue na cópia de trabalho, sobre a base `c3f771a85b6bcd1bbb949d4eb07acf38ff8ef3cc`.

```text
10 arquivos alterados
524 inserções
82 remoções
```

Incluí uma alteração adicional no executor de Chromium existente para o Enter nativo via CDP, conforme exigido pelo teste. `app/core/tests/smoke_feriado_chromium.js:149-155`.

## Conferência

- `python3 -m py_compile` dos quatro arquivos Python alterados: rc 0.
- Sintaxe JavaScript conferida pelo parser V8. Node indisponível.
- `git diff --check`: rc 0.
- Suite, REDs, mutantes e comportamento no navegador [nao verificado]. [nao verificado]

## 20/12 08:35 · sessao 2b7f74294839 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir a leitura do registro nos selos e no mapa | onde: bin/tests/test_juiz_novo_tem_corte.sh:26, app/core/mapa/contrato.py:167

## 6. Compatibilidade dos leitores

**BLOQUEIA 1 — regressão no selo de host JUIZ-NOVO.**

A expressão regular do selo recolhe referências do arquivo inteiro. As duas referências acrescentadas ao passivo, `PeriodoAquisitivo.pode_agendar` e `_filtrar_universal`, passam a ser consideradas juízes novos, embora estejam fora de `JUIZES`. Nenhuma consta da linha de base nem possui a frase de nascimento exigida. A consequência é falha na régua, que executa os selos de host antes da suíte. `app/core/juizes.py:1704-1709`, `bin/tests/test_juiz_novo_tem_corte.sh:26-45`, `bin/regua.sh:138-145`.

O formato canônico de `JUIZES` permanece compatível com `_registro`. As cinco atribuições originais foram preservadas e as estruturas novas não introduzem usos AST do nome `JUIZES`. `app/core/juizes.py:190,750,1072,1219,1339,1523-1718`, `bin/mao_unica.py:84-142`.

Os demais leitores examinados preservam sua entrada:

- Gerador do mapa de juízes, API e contratos de família consultam o registro importado. `bin/gerar_mapa_juizes.py:40-66`, `app/api/views_mensageria.py:1462-1475`, `app/ponto/tests/test_contract_juiz_celula.py:66`.
- Os leitores AST da autoridade de turno continuam encontrando as declarações originais. `app/core/medida_turno_do_par.py:246-257`, `bin/esmeril_turno_censo.py:200-224`.

**FILA 1 — teste de compatibilidade sem execução demonstrada.** O teste novo pula quando `bin/mao_unica.py` está ausente. O placar monta `app/`, e a certificação P3a registra um skip. Existe caminho para executá-lo na árvore completa, mas nenhuma execução efetiva desse teste foi demonstrada. `app/core/tests/test_piramide_dos_juizes.py:80-87`, `bin/placar_code.sh:140`, `bin/suite.sh:893`, `x_4_placar_p3a.txt:1`.

## 7. Comportamento antigo e contadores

O modo padrão de `le_o_juiz` preserva a resolução anterior de imports, aliases, relativos e reexports. `classificar_pendente` e `cobertura` continuam chamando esse modo. `app/core/management/commands/gerar_diagrama.py:522-599,967-988,1092-1165`.

Os contadores derivados de `PENDENTES`, `SEM_JUIZ` e `PROIBIDOS` preservam suas fontes e fórmulas. A própria volta conjunta passou com 20.965 testes. `app/core/juizes.py:1511-1517`, `app/core/placar_registro.py:15-17`, `app/core/management/commands/gerar_diagrama.py:1153-1164`, `x_9_volta.txt:1`.

| Estrutura nova | Leitor |
|---|---|
| `CAMADAS_PIRAMIDE`, `NAO_CLASSIFICADAS_PIRAMIDE`, `COMPOSICOES_PIRAMIDE` | `conferir_arestas`, pelo selo 1 e controle do ADR. `app/core/tests/test_piramide_dos_juizes.py:49-57,89-95` |
| `PASSIVO_ARESTAS_PIRAMIDE` | Selo 1. `app/core/tests/test_piramide_dos_juizes.py:57` |
| `PASSIVO_CICLOS_PIRAMIDE` | Selo 2. `app/core/tests/test_piramide_dos_juizes.py:59-62` |
| `PASSIVO_RECALCULO_PIRAMIDE` | Selo 3. `app/core/tests/test_piramide_dos_juizes.py:64-68` |
| `PASSIVO_SEM_CHAMADOR_PIRAMIDE` | Selo 4. `app/core/tests/test_piramide_dos_juizes.py:70-78` |

A exceção à preservação dos contadores é justamente o leitor de host do achado 1. `bin/tests/test_juiz_novo_tem_corte.sh:26-45`.

## 9. Custo do censo

Conferi na cópia **797 fontes Python e 286 templates**, pelos mesmos critérios usados pelas funções de coleta. `app/core/management/commands/gerar_diagrama.py:43,435-449,800-812`.

| Operação da P3a | Custo por execução |
|---|---|
| Coleta da fonte | Uma leitura de cada arquivo, 1.083 leituras. `app/core/management/commands/gerar_diagrama.py:435-449,800-812` |
| Censo de autoridades | 797 análises AST e uma varredura de cada template. `app/core/management/commands/gerar_diagrama.py:754-797` |
| Selo de recálculo | Mais 797 análises AST e outra varredura dos templates. `app/core/management/commands/gerar_diagrama.py:909-932` |
| Selos de arestas, ciclos e leitores | Reutilizam o grafo obtido no `setUpClass`. `app/core/tests/test_piramide_dos_juizes.py:42-78` |

São **1.594 análises AST integrais** acrescentadas pela P3a, além dos reexports, controles pontuais e mutantes. Os reexports possuem cache por texto do `__init__.py`. `app/core/management/commands/gerar_diagrama.py:500-519`, `app/core/tests/test_piramide_dos_juizes.py:97-119`.

Em `gerar_diagrama`, o censo novo não é invocado. Permanecem as oito varreduras antigas de `chamadores` e a coleta da cobertura. A execução normal acrescenta a cobertura com leitores, totalizando dez passagens de leitura das fontes Python. Com `--check`, são nove. `app/core/management/commands/gerar_diagrama.py:45-55,119-130,209-215,1098-1107,1291-1323`.

Tempo incremental isolado da P3a [nao verificado]. O placar fornecido mede os testes antigos e novos conjuntamente. `x_4_placar_p3a.txt:1`. [nao verificado]

## 10. Classes de regressão

| Classe | Resultado nesta parte da verificação |
|---|---|
| Segundo juiz | Nenhuma autoridade nova inscrita. O selo de host produz dois falsos juízes, conforme achado 1. `app/core/juizes.py:1703-1710`, `bin/tests/test_juiz_novo_tem_corte.sh:26` |
| Segundo escritor | Nenhuma escrita de domínio acrescentada pelo diff. `x_1_diff.patch:1` |
| Relógio fora da borda | Nenhum relógio de domínio acrescentado pelo diff. `x_1_diff.patch:1` |
| Derivação paralela | Confirmada entre os dois leitores AST do registro. Achados 2 e 3 abaixo. `bin/mao_unica.py:84-142`, `app/core/mapa/contrato.py:167-194` |
| Selo sem mordida | Confirmado no mutante `desempacota`. Fila 2 abaixo. `x_5_placar_p3b.txt:8` |
| Campo com dois significados | A referência `arquivo::função` representa tanto autoridade inscrita quanto descrição do passivo. O mapa foi corrigido para a escrita atual, mas o selo de host ainda confunde os significados. `app/core/juizes.py:190-364,1703-1710` |

**FILA 2 — o mutante `desempacota` não é equivalente.**

Contraexemplo concreto:

```python
JUIZES = {**{}}
```

Com a guarda original, ocorre `ValueError`. Com `or None in no.keys` substituído por `or False`, a projeção percorre o dicionário vazio e termina sem erro. Os casos existentes com `**outras_familias` e `**outras_perguntas` continuam falhando por validações posteriores, razão pela qual o mutante sobrevive. `app/core/mapa/contrato.py:161-194`, `app/core/tests/test_selo_mapa_contrato.py:113-129`, `x_5_placar_p3b.txt:8`.

## 11. P3b — universo e consumidores

| Consumidor | O que recebe |
|---|---|
| `sem_contrato()` | Arquivos declarados, lista dos que têm inscrição incompleta e total do universo. `app/core/mapa/contrato.py:219-223` |
| Selo do mapa | Diferença nos dois sentidos entre arquivos sem contrato e passivo nominal. `app/core/tests/test_selo_mapa_contrato.py:44-61` |
| `bin/gerar_mapa.py` | Papéis dos arquivos, inscrições e contagens do mapa publicado. `bin/gerar_mapa.py:28-42,87-88` |
| Placar | Numerador e denominador de `mapa_sem_contrato`, fora do TOTAL do Code. `bin/placar_code.sh:267-272` |

Conferi as 103 referências declaradas, correspondentes a 90 autoridades distintas, e a existência dos 75 arquivos atuais.

| Universo | Antes da P3b | Depois |
|---|---:|---:|
| Arquivos de juiz | 43 | 42 |
| Arquivos de porta | 39 | 39 |
| União | 76 | 75 |

A diferença é exclusivamente `holerite/views.py`. `app/core/juizes.py:190-364,750-765,1072,1219-1235,1339-1342,1707`, `app/core/portas.py:99`, `app/core/mapa/contrato.py:203-216`.

### BLOQUEIA 2 — hipótese de sobrescrita confirmada

Contraexemplo usando formas canônicas e arquivos existentes:

```python
JUIZES = {'f': {'q': 'core/feriados.py::eh_feriado'}}
JUIZES['f'] = {'q': 'core/respostas.py::destino_volta'}
```

`mao_unica._registro` conserva exclusivamente a segunda família. O leitor do mapa produz ambas as referências, conservando uma autoridade que já foi substituída. O mesmo defeito ocorre com uma pergunta repetida dentro do dicionário literal. `bin/mao_unica.py:80,130,137`, `app/core/mapa/contrato.py:190-191`.

**Hoje não existe essa sobrescrita.** As famílias e perguntas das cinco declarações atuais são distintas. Trata-se de escrita futura admitida pelo leitor canônico, com resultado incorreto demonstrável no caminho do mapa. `app/core/juizes.py:190-364,750-765,1072,1219-1235,1339-1342`.

### BLOQUEIA 3 — forma desconhecida pode alterar o universo silenciosamente

```python
JUIZES = {'f': {'q': 'core/feriados.py::eh_feriado'}}
globals()['JUIZES'] = {'f': {'q': 'core/respostas.py::destino_volta'}}
```

O leitor novo conserva a primeira referência e não levanta erro, pois sua guarda final procura apenas nós `ast.Name` chamados `JUIZES`. Já `_registro` recusa `globals`. Isso contraria a obrigação D2 do brief P3b. `app/core/mapa/contrato.py:173-194`, `bin/mao_unica.py:57-58,95-96`, `x_8_brief_p3b.md` [linha não verificada].

Nenhuma das formas legítimas atualmente utilizadas é recusada pelo leitor novo. As duas falhas acima demonstram que a gramática e a semântica do registro foram derivadas novamente com diferenças. `app/core/mapa/contrato.py:161-194`, `bin/mao_unica.py:60-142`.

**FILA 3 — diagnóstico perdido no placar.** Quando `universo()` levanta o `ValueError` previsto, o subprocesso do placar descarta stderr e pode imprimir `mapa_sem_contrato=` com numerador e denominador vazios. `bin/placar_code.sh:271-272`.

## 12. `holerite/views.py`

A retirada do universo está correta. O arquivo aparece nos pendentes de smoke de portas e no novo passivo HL31. Sua referência a `_filtrar_universal` não é uma inscrição em `JUIZES`, e o arquivo não consta de `PORTAS`. `app/core/juizes.py:1135-1142,1707-1709`, `app/core/portas.py:99`.

A metade que lê as portas permanece igual. `app/core/mapa/contrato.py:211-216`, `x_1_diff.patch` [linha não verificada].

A divergência de negócio HL31 continua sendo o passivo autorizado da P4. O CSV usa igualdade individual de estado, enquanto o filtro universal consulta `BADGE_ESTADOS`. `app/holerite/views.py:397-413,1079`.

**Veredito:** a volta conjunta certifica zero vermelhos na suíte informada. O bloqueio do selo de host e as duas divergências de projeção permanecem demonstráveis pela leitura do código. `x_9_volta.txt:1`, `bin/tests/test_juiz_novo_tem_corte.sh:26-45`, `app/core/mapa/contrato.py:167-194`. 

Nenhum arquivo foi criado, editado ou apagado. A execução efetiva dos selos de host nesta árvore e as medições de produção permanecem [nao verificado].

## 20/12 08:34 · sessao d57efe16895b · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: corrigir a cobertura das arestas e o tratamento das incertezas | onde: app/core/management/commands/gerar_diagrama.py:777-797

## 2. As 26 arestas são todas as leituras diretas?

**BLOQUEIA 1 — A hipótese foi confirmada.** Encontrei quatro arestas diretas adicionais entre autoridades inscritas, ausentes das composições declaradas. `app/core/juizes.py:1647-1699`

| Autoridade leitora | Autoridade consultada | Sítio omitido |
|---|---|---|
| `minutos_previstos_do_dia` | `EscalaColaborador.eh_dia_trabalho` | `app/escala/utils.py:2427` |
| `minutos_previstos_do_dia` | `EscalaColaborador.marcos_do_dia` | `app/escala/utils.py:2430` |
| `classificar_falta` | `EscalaColaborador.marcos_do_dia` | `app/escala/servico_jornada.py:439` |
| `veto_de_lancamento` | `EscalaColaborador.eh_dia_trabalho` | `app/ponto/precedencia.py:623` |

A identidade das instâncias é demonstrável pelo código. `_esc_vigente_do_dia` e `escala_vigente` delegam a `vinculo_do_dia`, cuja resposta é `EscalaColaborador` ou `None`. `app/escala/utils.py:2354`, `app/escala/servico_jornada.py:42-63`, `app/escala/alimentacao.py:240-241`

São quatro composições 2→1 omitidas. A guarda exige sua declaração quando reconhece a aresta, mas perde essas chamadas. O mínimo demonstrado é de **30 arestas**, considerando as 26 certificadas pelo controle de x_4. `app/core/juizes.py:1523-1555`, `app/core/management/commands/gerar_diagrama.py:850-855`, `x_4_placar_p3a.txt:1`

### Limites do resolvedor

| Forma de leitura | Comportamento |
|---|---|
| Apelido de import | Resolve `from ... import b as juiz` e módulo importado com apelido. `app/core/tests/test_piramide_dos_juizes.py:282-285` |
| Import local | Resolve dentro da função e respeita o isolamento entre funções. `app/core/tests/test_piramide_dos_juizes.py:283-289` |
| Apelido por atribuição | Perde `apelido = juiz` no módulo, seguido de chamada a `apelido` dentro da autoridade. A atribuição não propaga a identidade do valor. Cala-se. `app/core/management/commands/gerar_diagrama.py:628-661` |
| Método por instância | Resolve `self.metodo`, mas não infere o tipo retornado por carregadores. Registra atributos incertos. `app/core/management/commands/gerar_diagrama.py:704-709,794-796` |
| Propriedade | Reconhece `PeriodoAquisitivo.dias_saldo.fget(pa)`, como no produtor real. Uma propriedade de instância sem tipo inferido permanece incerta. `app/ferias/models.py:98`, `app/core/management/commands/gerar_diagrama.py:725-738` |
| Constante | Reconhece leituras diretas de `VIVOS` e `ABERTAS`. Uma constante registrada que consulte outra autoridade em sua inicialização fica sem autoridade de origem no grafo. `app/chamados/services/silencio_ausencia.py:55-79`, `app/core/management/commands/gerar_diagrama.py:621,722,792-793` |
| Reexportação | Reconhece um nível de `__init__.py` com o nome original. Reexportação renomeada ou encadeada pode desaparecer silenciosamente. `app/core/management/commands/gerar_diagrama.py:503-519,725-738` |
| Template | Registra coincidências de nomes como incertas. `app/core/management/commands/gerar_diagrama.py:757-763` |

**O problema decisivo** é que os selos 1 e 2 recebem somente o grafo resolvido. As referências incertas não entram em nenhum deles. `app/core/tests/test_piramide_dos_juizes.py:49-62`

**FILA 1 — Dependências mediadas por auxiliares.** Há exemplos reais:

- `minutos_previstos_do_dia` → `_esc_vigente_do_dia` → `vinculo_do_dia`. `app/escala/utils.py:2421,2354`
- `fatos_do_dia` → `fatos_do_periodo` → `folga_lancada_do_dia`. `app/ponto/precedencia.py:288,424`
- `respostas_sem_veredito` → `sem_veredito_entre`, cujo corpo importa os juízes da resposta e da tranca. `app/chamados/models.py:2099-2110`

O grafo se cala sobre essas composições. D4 delimita a entrega às dependências diretas dos corpos inscritos. A extensão às dependências mediadas fica em fila. `app/core/management/commands/gerar_diagrama.py:790-793`

## 3. Falsos verdes e falsos vermelhos

Os contraexemplos abaixo são deduções do código, sem execução de mutantes nesta leitura.

### Selo 1 — Arestas

- **Errado que passa verde.** As quatro arestas reais omitidas do BLOQUEIA 1. Também seria possível esconder uma leitura proibida 1→2 por meio de um apelido atribuído no módulo. `app/core/management/commands/gerar_diagrama.py:628-661,850-855`
- **Certo que fica vermelho.** Em um pacote com `def b()` próprio e um auxiliar que contém `from .juiz import b`, uma autoridade que faça `from pacote import b` pode ser atribuída indevidamente a `juiz.py::b`. `_reexporta` procura imports em toda a AST do pacote, inclusive dentro de funções. `app/core/management/commands/gerar_diagrama.py:503-519`

### Selo 2 — Ciclos

- **Errado que passa verde.** No par real de produtores K9 e `classificar_export`, uma chamada de K9 por um apelido atribuído no módulo, combinada com uma chamada direta de `classificar_export` a K9, esconderia metade do ciclo. `app/folha/export.py:709,879`, `app/core/management/commands/gerar_diagrama.py:628-661,858-871`
- **Certo que fica vermelho.** O falso reconhecimento de reexportação do selo 1, combinado com uma aresta real de volta, produz um ciclo fictício. O percurso de ciclos trabalha sobre as arestas recebidas. `app/core/management/commands/gerar_diagrama.py:503-519,858-871`

Ciclo efetivamente existente na produção atual [nao verificado].

### Selo 3 — Recálculo

**FILA 2 — Reconhecimento sintático restrito.**

- FE05. Um segundo sítio com `{% if p.status == 'adquirido' and p.dias_saldo >= 1 %}` escapa do reconhecimento. A equivalência decorre dos campos inteiros do saldo. `app/ferias/models.py:127-129,219-220`, `app/core/management/commands/gerar_diagrama.py:878-883`
- HL31. Um segundo sítio que atribua `estado = x['estado']` e compare `chip in ('todos', estado)` escapa da inspeção. Preserva o defeito do CSV real, que exclui `lido` do filtro `sem_ciencia`. `app/holerite/views.py:1079`, `app/holerite/matriz.py:379-380`, `app/core/management/commands/gerar_diagrama.py:886-906`
- Código correto que fica vermelho. Um exemplo de FE05 dentro de `{% comment %}` continua reconhecido pela expressão regular. Uma comparação `chip == objeto.estado` de outro domínio também pode ser acusada como HL31. `app/core/management/commands/gerar_diagrama.py:886-932`

A detecção cobre os dois padrões solicitados por D7. A cobertura de equivalências semânticas e dos demais recálculos do ADR permanece incompleta. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:47-64`

### Selo 4 — Respondedores sem chamador

**BLOQUEIA 2 — O contrato de desconhecimento de D8 não está integralmente cumprido.**

- **Errado que passa verde.** Um leitor contendo apenas `responde` como expressão inútil conta como leitura, mesmo sem chamada ou entrega de callback. `app/core/management/commands/gerar_diagrama.py:676-679,790-791`
- Um atributo homônimo também pode encobrir um órfão. Existe exemplo real dessa ambiguidade em `DeviceColaborador.clean`, cujo `super().clean()` pode gerar incerteza para o juiz `AgendamentoFerias.clean`. `app/colaboradores/models.py:854,926-927`, `app/ferias/models.py:357`, `app/core/management/commands/gerar_diagrama.py:794-796`
- **Certo que fica vermelho.** Uma reexportação `from .juiz import responde as r`, seguida de `from pacote import r` e `r()`, perde a identidade da autoridade e pode produzir falso órfão. `app/core/management/commands/gerar_diagrama.py:503-519,786-797`
- Mais grave, `getattr(obj, nome)()` com objeto sem origem resolvida e nome dinâmico desaparece do censo. D8 exige desconhecimento explícito nesses casos. `app/core/management/commands/gerar_diagrama.py:682-691`

Mesmo as incertezas detectadas são descartadas quando existe alguma leitura resolvida. O teste do selo 4 apenas confirma que as demais possuem motivo e ficaram fora de `sem`. `app/core/management/commands/gerar_diagrama.py:935-947`, `app/core/tests/test_piramide_dos_juizes.py:70-78`

## 4. Catracas e passivo vivo

**A catraca funciona nos dois sentidos e por multiplicidade.** `Counter(atuais) - Counter(passivo)` detecta ocorrência nova e a diferença inversa acusa exceção morta. `app/core/management/commands/gerar_diagrama.py:950-957`

- FE05 tem ensaio de repetição da mesma impressão no mesmo template.
- HL31 tem ensaio de repetição em outra função do mesmo arquivo.
- Duas impressões idênticas no mesmo escopo também produzem uma ocorrência excedente pelo `Counter`. `app/core/tests/test_piramide_dos_juizes.py:194-207`

**Limite da identidade do sítio.** A coordenada da linha é descartada na comparação. Remover a impressão original e plantar outra idêntica no mesmo arquivo e escopo conserva a identidade aceita. `app/core/tests/test_piramide_dos_juizes.py:64-68`

**FILA 3 — Encolhimento das não classificadas.** Retirar K9 de `CAMADAS_PIRAMIDE` e colocá-la nas não classificadas, com motivo textual, satisfaz a validação existente. Não há conferência de crescimento dessa lista. `app/core/juizes.py:1611,1638-1643`, `app/core/management/commands/gerar_diagrama.py:825-841`

O passivo nominal contém três itens efetivamente sustentados pelo código.

| Item | Evidência |
|---|---|
| FE05 | Predicado repetido. `app/templates/ferias/saldo.html:46`, `app/ferias/models.py:233-234` |
| HL31 | CSV diverge do universo de estados do filtro universal. `app/holerite/views.py:397-409,1079`, `app/holerite/matriz.py:379-380` |
| Respondedor avulso do status | Inscrito e sem chamada estática de produção encontrada. `app/core/juizes.py:207,1712-1715`, `app/ponto/status_dia.py:201-219` |

**O passivo está incompleto como inventário da arquitetura**, dadas as quatro composições omitidas do BLOQUEIA 1. Outros recálculos vivos e ciclos efetivos [nao verificado].

## 5. `status_do_dia_lavrado` e L-111

**FILA 4 — Retirada do avulso e atualização do registro.**

A busca nominal confirma zero chamadas estáticas de produção encontradas para o avulso. O corpo efetivamente usado é `status_dos_dias_lavrados`, ao qual o avulso delega integralmente. `app/ponto/status_dia.py:201-225`

Leitores reais do lote:

- `app/api/views.py:1457`
- `app/core/services/painel_op.py:308`
- `app/colaboradores/services/calendario.py:212,722`
- `app/relatorios/furos.py:146`
- `app/ponto/services/espelho.py:180`

Quem sustenta o avulso:

- Registro e passivo da P3. `app/core/juizes.py:207,1712-1715`
- Teste de paridade avulso/lote. `app/core/tests/test_e4_7iii_lote_d4.py:137-143`
- Testes de status e consumidores. `app/ponto/tests/test_e3_status_lavrado.py:200`, `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:205`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:149-157`

A L-111 determina a retirada no ato, com os testes correspondentes e a baixa do pendente. Contudo, D10 do brief da P3a determina expressamente registrar as violações adicionais encontradas e deixar sua cura para outra fatia. Nesta entrega, o passivo nominal atende à determinação específica do brief. A próxima cura deve conservar a autoridade viva do lote e atualizar a inscrição. `app/docs/LEIS.md:139`, `x_3_brief_p3a.md`, D10, `app/core/medida_leitor_do_dia.py:297-301`

Chamadores exclusivamente dinâmicos [nao verificado].

## 8. RED e mutantes

### P3a — x_4

Os dez mutantes apresentam falhas de asserção, sem erros de carga registrados no placar.

| Mutante | Asserção correspondente ao defeito |
|---|---|
| M1 | Proibição de 1→2 mesmo declarada. `app/core/tests/test_piramide_dos_juizes.py:136` |
| M2 | Ciclo entre duas autoridades. `app/core/tests/test_piramide_dos_juizes.py:151` |
| M3fe05 | Reconhecimento da impressão FE05. `app/core/tests/test_piramide_dos_juizes.py:162-165` |
| M3hl31 | Reconhecimento da impressão HL31. `app/core/tests/test_piramide_dos_juizes.py:187-190` |
| M3nova | Ocorrência excedente. `app/core/tests/test_piramide_dos_juizes.py:205` |
| M3morta | Exceção morta. `app/core/tests/test_piramide_dos_juizes.py:207` |
| M4 | Autoridade recém-órfã. `app/core/tests/test_piramide_dos_juizes.py:218,231` |
| M5omissa | Aresta sem declaração. `app/core/tests/test_piramide_dos_juizes.py:254-255` |
| M5decorativa | Declaração sem aresta. `app/core/tests/test_piramide_dos_juizes.py:258-259` |
| M5orfa | Chave inválida. `app/core/tests/test_piramide_dos_juizes.py:275` |

Os nomes dos testes que falharam em x_4 são coerentes com essas asserções. `x_4_placar_p3a.txt:3-12` [nao verificado]

**FILA 5 — Limite da certificação RED.** O RED contra a base teve 25 erros, incluindo erro de `setUpClass`. Esse resultado sozinho não demonstra a rejeição semântica dos defeitos. Os mutantes individuais fornecem evidência superior, mas as alterações exatas e os tracebacks não constam do anexo. Motivo exato de cada falha [nao verificado]. `x_4_placar_p3a.txt:2-12`

### P3b — x_5

Os mutantes `raiz`, `familia`, `guarda` e `valor` morreram com falhas coerentes com as verificações de universo e de formas desconhecidas. `x_5_placar_p3b.txt:4-7`, `app/core/tests/test_selo_mapa_contrato.py:78-127`

**FILA 6 — O mutante `desempacota` sobrevive e não é equivalente.**

Contraexemplo concreto de entrada:

```python
JUIZES = {**{}, 'familia': {'pergunta': 'juiz.py::funcao'}}
```

O leitor original levanta `ValueError` pela presença de uma chave AST `None`. O mutante percorre o dicionário vazio e a família literal, aceitando a declaração. As expansões com nomes dinâmicos testadas atualmente falham por outra validação, inclusive no mutante. `app/core/mapa/contrato.py:161-189`, `app/core/tests/test_selo_mapa_contrato.py:119-120`

Portanto, há uma lacuna no ensaio R4. A guarda atual rejeita corretamente esse contraexemplo. `app/core/mapa/contrato.py:161-163`

## Limites da verificação

A volta fornecida registra 20.965 testes verdes e Ruff verde. Os dois bloqueios identificados são defeitos demonstráveis da cobertura da guarda. `x_9_volta.txt:1`, `app/core/management/commands/gerar_diagrama.py:777-797`

Ficaram [nao verificado] o total exaustivo de arestas adicionais, o total de recálculos fora dos padrões FE05/HL31, os ciclos mediados por auxiliares e os tracebacks completos das certificações.

A verificação foi por leitura estática. Uma janela de `app/core/management/commands/gerar_diagrama.py:815-957` excedeu a dieta solicitada.

## 20/12 08:33 · sessao e9cdd760d58e · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 5 | fila 0 | proximo: corrigir as classificacoes e conferir suas composicoes | onde: app/core/juizes.py:1525

## 1. Cobertura da leitura

- Primeira pergunta: nº 1, `o dia e de trabalho para o vinculo?` — `app/core/juizes.py:1525`.
- Última pergunta: nº 51, `o chamado e duplicado (mesmo fato)?` — `app/core/juizes.py:1578`.
- **51 classificadas e 2 não classificadas examinadas.** `app/core/juizes.py:1525-1578,1638-1643`.

O critério considera o julgamento efetivamente executado, inclusive por funções auxiliares, conforme a unidade de pergunta e a matriz do `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24-38`.

## Divergências

### 1. BLOQUEIA — nº 1, dia de trabalho do vínculo

**Declarada 1. Devida 2.** `app/core/juizes.py:1525`.

Na ausência de célula, `eh_dia_trabalho` delega ao cálculo que combina o julgamento do ciclo do template com o julgamento do feriado. `app/escala/models.py:1243,1516-1521,1548-1553`.

Contraexemplo: uma segunda-feira prevista pelo ciclo semanal passa a folga quando o juiz do feriado confirma que o feriado alcança aquele vínculo. São duas respostas distintas combinadas. `app/escala/models.py:967-970,1516-1521`.

### 2. BLOQUEIA — nº 11, turno ao qual pertence a batida

**Declarada 1. Devida 2.** `app/core/juizes.py:1536`.

O corpo efetivo combina o vínculo do dia com os papéis fornecidos por `periodos_do_dia`, autoridade declarada na camada 2. `app/ponto/turnos.py:1645,1905,1926,1958`, `app/core/juizes.py:1220,1627`.

Contraexemplo: uma saída gravada como entrada pode receber papel `S` pela ata. Esse papel integra o pareamento junto com os marcos do vínculo escolhido. A camada 1 estaria lendo uma autoridade da camada 2. `app/ponto/turnos.py:873-895,1645-1660,1958-1960`.

### 3. BLOQUEIA — nº 15, dia aberto descontada a sobra

**Declarada 1. Devida 2.** `app/core/juizes.py:1540`.

Combina o resultado dos períodos apurados com o julgamento das sobras da grade, inclusive quando esta precisa ser calculada ao vivo. `app/ponto/services/fechamento.py:994,1273-1278`, `app/escala/services/leitor_celula.py:314-327`.

Contraexemplo: período aberto com entrada às 08h é excluído quando a sobra vinculada possui esse instante. Sem a sobra, permanece aberto. `app/ponto/juiz_dia_aberto.py:12-23`.

### 4. BLOQUEIA — nº 16, marco previsto ocupado pela batida

**Declarada 1. Devida 2.** `app/core/juizes.py:1541`.

`_match_marcos` combina o papel julgado do turno, os intervalos reconhecidos e o veredito de adequação do cadastro. `app/escala/utils.py:450-468,628-651`.

Contraexemplo: previsto das 08h às 17h, realizado das 14h às 23h. As duas pontas distantes fazem o juiz do cadastro vetar o alinhamento por papel, alterando o caminho de julgamento do marco. `app/ponto/motor_calculo_v2.py:2186-2202`, `app/escala/utils.py:641-645`.

### 5. BLOQUEIA — nº 18, intervalo entre batidas

**Declarada 1. Devida 2, decorrente da classificação correta da nº 11.** `app/core/juizes.py:1543`.

Recebe o turno já julgado e combina seus pares marcados com o piso de duração. Existe caminho efetivo de `turnos_do_colab` até `intervalos_do_turno`. `app/ponto/turnos.py:527-529,739-742,763-778`.

Contraexemplo: uma pausa marcada de dez minutos é recusada pelo piso, enquanto uma marcada de vinte minutos é aceita. O julgamento utiliza a resposta composta da nº 11, proibida para uma autoridade da camada 1. `app/ponto/turnos.py:482,527-529`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:29-33`.

## Demais classificações conferidas

Não encontrei divergência nas outras 46 declarações examinadas, pelos seguintes corpos.

| Perguntas | Evidência |
|---|---|
| 2–10 | `app/escala/utils.py:2391-2481`, `app/ponto/precedencia.py:244-289,333-501`, `app/core/feriados.py:70-105`, `app/ponto/turnos.py:2599-2610,2626-2647,757-778`, `app/escala/servico_jornada.py:280-494`, `app/ponto/status_dia.py:201-369` |
| 12–14 | `app/ponto/turnos.py:2538-2584,2485-2509,2240-2351` |
| 17 | `app/escala/models.py:1245-1280` |
| 19–26 | `app/ponto/motor_calculo_v2.py:2204-2263`, `app/escala/servico_jornada.py:104-156`, `app/escala/utils.py:300-312`, `app/ponto/turnos.py:2001-2050,2061-2202,3518-3528,3561-3569` |
| 27–33 | `app/ponto/catalogo/ausencias.py:293-295`, `app/ponto/turnos.py:2867-2920,2704-2763`, `app/ponto/precedencia.py:514-630`, `app/ponto/services/ausencia.py:1071-1105` |
| 34–43 | `app/ferias/services.py:49-70`, `app/ponto/turnos.py:2839-2864`, `app/colaboradores/services/desligamento.py:27-54`, `app/ferias/models.py:65-106,219-239,357-385`, `app/ferias/situacao.py:56`, `app/ponto/catalogo/ausencias.py:184-195`, `app/ponto/services/alertas_ausencia.py:36-58` |
| 44–51 | `app/chamados/catalogo/motor.py:24,125-163`, `app/chamados/catalogo/premissa.py:116-151`, `app/chamados/utils.py:32-73`, `app/chamados/catalogo/modulos.py:219-225`, `app/chamados/juizes.py:936-980,1595-1691`, `app/chamados/models.py:2137-2146,929-1081` |

## Não classificadas

- **Portas — motivo verdadeiro.** `censo` agrega código, testes de smoke, logs e permissões para produzir um relatório de uso. Tem papel de consumidor, camada 3. A exceção nominal é coerente com a classificação restrita às camadas 1 e 2. `app/core/portas_da_tela.py:101-190`, `app/core/juizes.py:1639-1640`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-10`.
- **Batida — motivo verdadeiro.** `MotorBase.calcular_periodo` levanta `NotImplementedError`. Existem implementações concretas e despacho por `self.calcular_periodo`. `app/ponto/motor_calculo_v2.py:2742,3020-3021,3044,3189,3500`, `app/core/juizes.py:1641-1642`.

Impacto em produção dos cinco achados: [nao verificado].

## 20/12 08:32 · sessao a0e859389fbf · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: corrigir a camada de turnos_do_colab e conferir suas composicoes | onde: app/core/juizes.py:1614

## 1. Classificação das perguntas 52 a 101

**Leitura concluída: 50 de 50 perguntas.**

- Primeira (52): «o prazo (SLA) do chamado estourou?» — `app/core/juizes.py:1579`.
- Última (101): «qual a razao desta ocorrencia que sobrou na grade?» — `app/core/juizes.py:1634`.

### BLOQUEIA — Pergunta 84

**«quais sao os turnos do colaborador (pares de batida)?»** — declarada na camada 1, deveria estar na camada 2. `app/core/juizes.py:752,1614`.

O caminho efetivo de `turnos_do_colab` demonstra a composição:

- Carrega e julga o histórico. `app/ponto/turnos.py:1876,3224`.
- Consulta o papel atribuído pela ata e o vínculo vigente. `app/ponto/turnos.py:1905,1926`.
- A consulta da ata chama `periodos_do_dia`, autoridade declarada na camada 2. `app/ponto/turnos.py:1645`, `app/core/juizes.py:1627`.
- O pareador utiliza essa resposta para decidir o papel da batida. `app/ponto/turnos.py:1958,1389`.

**Contraexemplo concreto:** o teste existente fornece duas batidas gravadas como `S`, às 22h e às 6h do dia seguinte. A ata atribui os papéis `E` e `S`, e o teste exige um turno fechado de 480 minutos. O resultado depende do julgamento de outra autoridade. `app/ponto/tests/test_premarcacao_sem_marcos.py:414-438`.

A declaração atual permite uma dependência 1→2 proibida pela matriz. O censo registra arestas pelo respondedor que contém a leitura direta, deixando essa dependência mediada pelos auxiliares fora da guarda. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:30-39`, `app/core/management/commands/gerar_diagrama.py:697,792-793,854`.

A correção também precisa considerar a pergunta irmã, inscrita na mesma autoridade e na camada 1. `app/core/juizes.py:1536`.

### Demais perguntas conferidas

Não identifiquei outra discordância comprovada de camada neste recorte. Segue a conferência por autoridade, com as classificações declaradas em `app/core/juizes.py:1579-1634`.

| Nº | Camada | Corpo conferido |
|---|---:|---|
| 52 | 1 | `app/chamados/catalogo/motor.py:54` |
| 53 | 1 | `app/escala/services/regeneracao.py:141` |
| 54 | 2 | `app/chamados/services/silencio_ausencia.py:52` |
| 55 | 2 | `app/chamados/services/disputa_emissao.py:845` |
| 56 | 2 | `app/chamados/services/pergunta_no_app.py:164` |
| 57 | 2 | `app/chamados/juizes.py:2651` |
| 58 | 2 | `app/chamados/juizes.py:1707` |
| 59 | 2 | `app/ponto/services/furos_vetados.py:30` |
| 60 | 2 | `app/chamados/juizes.py:1913` |
| 61 | 1 | `app/chamados/juizes.py:502` |
| 62 | 2 | `app/chamados/services/tarefa_do_dia.py:207,1264` |
| 63 | 2 | `app/chamados/juizes.py:1092,1126` |
| 64 | 1 | `app/chamados/juizes.py:1745` |
| 65 | 1 | `app/chamados/services/fabrica_da_celula.py:333` |
| 66 | 2 | `app/chamados/models.py:2082,2102` |
| 67 | 2 | `app/ponto/supra_juiz.py:648,777` |
| 68 | 2 | `app/ponto/precedencia.py:274,330` |
| 69 | 1 | `app/ponto/motor_calculo_v2.py:3925` |
| 70 | 1 | `app/ponto/janelas.py:72` |
| 71 | 2 | `app/ponto/janelas.py:87` |
| 72 | 1 | `app/chamados/catalogo/motor.py:84` |
| 73 | 1 | `app/ponto/catalogo/justificativas.py:39` |
| 74, 75, 88 | 2 | `app/folha/export.py:879` |
| 76 | 2 | `app/folha/export.py:1201` |
| 77 | 1 | `app/ponto/services/fechamento.py:1844` |
| 78 | 1 | `app/ponto/janelas.py:78` |
| 79 | 1 | `app/folha/export.py:668` |
| 80 | 1 | `app/ponto/services/fechamento.py:1835` |
| 81, 89 | 1 | `app/ponto/janelas.py:72` |
| 82 | 2 | `app/folha/export.py:709` |
| 83 | 2 | `app/ponto/turnos.py:2327` |
| 85 | 2 | `app/escala/servico_jornada.py:280` |
| 86 | 2 | `app/ponto/turnos.py:757` |
| 87 | 1 | `app/folha/export.py:419` |
| 90 | 2 | `app/chamados/juizes.py:936,1595` |
| 91 | 1 | `app/ponto/catalogo/ausencias.py:293` |
| 92 | 2 | `app/ferias/models.py:65` |
| 93 | 2 | `app/colaboradores/services/calendario.py:96` |
| 94 | 1 | `app/core/respostas.py:51,80` |
| 95 | 2 | `app/ponto/juiz_batida.py:225` |
| 96 | 1 | `app/ponto/services/geofence.py:95` |
| 97 | 1 | `app/ponto/registro_batida.py:110` |
| 98 | 1 | `app/ponto/services/geofence.py:126` |
| 99 | 1 | `app/escala/alimentacao.py:240` |
| 100 | 1 | `app/escala/alimentacao.py:213` |
| 101 | 2 | `app/escala/orfa_classe.py:78` |

**Limites:** impacto em produção e execução individual do contraexemplo [nao verificado].

A janela de leitura `app/core/respostas.py:1-150` excedeu o limite solicitado pela dieta.

## 20/12 08:28 · sessao 34a15a4d69ea · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar RED, mutantes e suite, e opus conferir o achado D2 | onde: app/chamados/models.py:2624

## Entrega — or8

**D1.** O agregador preserva, antes da substituição do contexto, a união dos PKs anteriormente denunciados, das entradas pendentes e de `entrada_sem_saida.entrada_id`. A lista histórica é deduplicada e ordenada, inclusive quando a emissão altera somente `entrada_sem_saida`. `app/chamados/services/disputa_emissao.py:595-631`.

**D2.** A retratação consome a união da evidência histórica com a corrente. `app/chamados/reconciliador.py:1872-1879`.

### Censo dos escritores

| Escritor | Comportamento |
|---|---|
| `perguntar_entradas_pendentes` | Conserva a chave pelo desempacotamento do dicionário do motivo. `app/chamados/services/disputa_emissao.py:298-308` |
| `gerar_perguntas_disputa` | Substitui o contexto numa cópia transitória da disputa. `app/chamados/services/disputa_emissao.py:326-329` |
| `aparar_motivo_respondido` | Remove a chave inteira do motivo solicitado. O chamador localizado usa `foto_ausente`. `app/chamados/models.py:2435-2438`, `app/api/foto_recebida.py:127` |
| `remover_motivo` | Conserva o contexto na retratação individual. Na remoção coletiva, relê o contexto sob trava e acrescenta a revalidação. `app/chamados/models.py:2521-2543`, `:2564-2567` |
| `anotar_contexto` | Conserva as demais chaves da instância carregada. `app/chamados/models.py:2602-2607` |
| `renovar_contexto` | Conserva as demais chaves da instância carregada. `app/chamados/models.py:2620-2625` |

**Achado D2.** As duas portas genéricas de anotação salvam o JSON inteiro da instância. Uma leitura anterior à agregação pode sobrescrever a evidência recém-preservada. Há um caminho concreto de leitura e escrita no alerta diário. A correção desses escritores está fora de `ARQUIVOS`, conforme o brief. Ocorrência concorrente em produção [nao verificado]. `app/ponto/management/commands/alertar_disputas_pendentes.py:34-48`, `app/chamados/models.py:2602-2607`, `:2620-2625`.

O texto continua consumindo `data`, o repasse consome `entradas_pendentes` e `reconciliar_grade` consome as datas apresentadas. `app/chamados/catalogo/query.py:59-65`, `app/chamados/services/disputa_emissao.py:282-295`, `app/ponto/management/commands/reconciliar_grade.py:375-379`.

**D3.** O PK fechado continua sendo confrontado com `pks_entradas_abertas` e com o dia do turno. Qualquer entrada aberta daquele dia impede a retratação. `app/chamados/reconciliador.py:1884-1893`.

**D4.** A descoberta foi extraída para uma função compartilhada. O primeiro atomic termina após a descoberta. Havendo candidata, o segundo atomic adquire Empresa, depois Colaborador, repete a descoberta e executa a retratação pela cerca existente. `app/chamados/reconciliador.py:1848-1936`, `:1960-1995`.

**D5.** A empresa é consultada antes da aquisição das travas e conferida contra o colaborador relido sob ambas. Divergência gera log e retorno. `app/chamados/reconciliador.py:1981-1989`.

### D6 — custo por leitura

| Caminho | Delta de SELECTs |
|---|---:|
| Sem evidência, sem candidata | 0 |
| Com evidência, sem candidata | 0 para a mesma ramificação da descoberta |
| Com candidata, empresa mudou | +4 |
| Com candidata, descoberta repetida integralmente | +6 + duas cargas históricas |

Os quatro SELECTs adicionais correspondem à consulta de `empresa_id`, trava da Empresa, trava do Colaborador e releitura do dono. A descoberta repetida acrescenta a consulta das perguntas, a consulta das batidas por PK e as duas cargas históricas. `app/chamados/reconciliador.py:1861-1893`, `:1981-1992`, `app/folha/export.py:612-614`, `app/chamados/services/trava_do_colaborador.py:135-140`.

Com históricos não vazios, a estimativa é de **12 a 14 SELECTs adicionais de carga**, conforme a necessidade de vínculos geradores faltantes, mais um par BEGIN/COMMIT. A execução SQL efetiva está [nao verificado]. `app/ponto/turnos.py:3158-3214`, `app/escala/alimentacao.py:54-72`, `:146-159`.

A evidência histórica de D1 pode fazer uma descoberta alcançar consultas anteriormente evitadas por perda de evidência. `app/chamados/reconciliador.py:1874-1888`.

O comentário do selo registra a conta. Os valores de `TETOS` e `ON_COMMIT_DA_BATIDA` permanecem os da base. `app/ponto/tests/test_selo_chokepoint_escrita.py:73`, `:309-320`. A batida continua registrando um callback de retratação. `app/chamados/reconciliador.py:2001`.

### D7 — RED esperado

Todos no arquivo `app/ponto/tests/test_orfao_com_par_nao_pergunta.py`.

| Teste | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_emissao_atrasada_agrega_so_b_e_retratacao_conserva_evidencia_de_a` — linha 751 | A perde sua testemunha depois das agregações de B e fica sem o carimbo de retratação. |
| `test_troca_so_entrada_sem_saida_conserva_evidencia_de_a` — linha 790 | A troca exclusiva de `entrada_sem_saida` elimina o PK de A. |
| `test_empresa_so_trava_com_candidata_e_espera_entrega` — linha 559 | A retratação atravessa a entrega sem esperar a trava da Empresa. Inclui o controle negativo de ausência de SELECT de trava quando a entrada permanece aberta. |
| `test_segundo_ato_rele_a_saida_retratada_enquanto_espera_empresa` — linha 608 | A candidata antiga perde sua premissa de retratação enquanto aguarda Empresa. |
| `test_empresa_mudou_entre_leitura_e_trava_adia_retratacao` — linha 646 | A mudança de empresa exige recusa registrada e pergunta preservada. |

Adaptei a corrida inversa existente ao ponto compartilhado de descoberta, conservando a verificação de espera real pelo Colaborador. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:519-554`.

**D8.** O delta está circunscrito à preservação da evidência, serialização da retratação e respectivos selos. `app/chamados/services/disputa_emissao.py:595-631`, `app/chamados/reconciliador.py:1848-2001`.

## Mutantes

Cada patch foi conferido individualmente com `git apply --check --recount --unidiff-zero` sobre cópias temporárias dos arquivos resultantes. A execução dos testes contra os mutantes está [nao verificado]. [nao verificado]

### M24 — agregador grava somente os PKs novos

RED esperado nos dois testes de agregação. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:751`, `:790`.

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -599,2 +599,2 @@
-                orfao = ctx.get('orfao_14h') or {}
-                denunciadas = set(orfao.get('entradas_denunciadas') or [])
+                orfao = (merge_contexto or {}).get('orfao_14h') or {}
+                denunciadas = set()
@@ -603 +603 @@
-                entrada_id = (ctx.get('entrada_sem_saida') or {}).get('entrada_id')
+                entrada_id = ((merge_contexto or {}).get('entrada_sem_saida') or {}).get('entrada_id')
```

### M25 — retratação ignora a evidência histórica

RED esperado nos dois testes de agregação, pela ausência do carimbo de A. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:783`, `:825`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1874 +1874 @@
-        ids = set(orfao.get('entradas_denunciadas') or [])
+        ids = set()
```

### M26 — segundo ato perde a trava da entrega

RED esperado em `test_empresa_so_trava_com_candidata_e_espera_entrega`. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:597`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1977 +1976,0 @@
-            from folha.export import travar_entrega
@@ -1983 +1981,0 @@
-                travar_entrega(empresa_id)
```

### M27 — segundo ato reutiliza candidatas antigas

RED esperado em `test_segundo_ato_rele_a_saida_retratada_enquanto_espera_empresa`, pela retratação indevida da pergunta cuja entrada reabriu. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:642-643`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1991,2 +1991 @@
-                candidatas_relidas = _candidatas_orfas_de_entradas_fechadas(relido, agora)
-                retiradas = _retratar_orfas_de_entradas_fechadas(relido, candidatas_relidas, agora)
+                retiradas = _retratar_orfas_de_entradas_fechadas(relido, candidatas, agora)
```

### M28 — trava da Empresa incondicional (D7d)

RED esperado no controle negativo de `test_empresa_so_trava_com_candidata_e_espera_entrega`. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:570-574`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1971,3 +1971 @@
-                candidatas = _candidatas_orfas_de_entradas_fechadas(colab, timezone.now())
-            if not candidatas:
-                return
+                _candidatas_orfas_de_entradas_fechadas(colab, timezone.now())
```

### M29 — omite a conferência da empresa relida (D5)

RED esperado em `test_empresa_mudou_entre_leitura_e_trava_adia_retratacao`, pela ausência da recusa registrada. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:678-680`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1986,4 +1985,0 @@
-                if relido.empresa_id != empresa_id:
-                    _log.warning('entrada fechada: empresa mudou antes da trava colab=%s (%s -> %s)',
-                                 colab.pk, empresa_id, relido.empresa_id)
-                    return
```

## Verificação

- `python3 -m py_compile` passou nos quatro arquivos alterados, com cache temporário removido. [nao verificado]
- Aplicabilidade textual dos seis mutantes conferida.
- RED, GREEN, morte dos mutantes, suite e efeitos em produção [nao verificado]. [nao verificado]

A certificação cabe ao Code e ao opus verificador.

## 20/12 08:23 · sessao b959eae0132e · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247

## Entrega da volta 4

- **D1 — B1.** Restaurada a assinatura `(context, chamado)` e o retorno inteiro da tag. Os dois templates usam a chamada histórica. O sinal de pendência chega pelo contexto. `app/chamados/templatetags/chamados_tags.py:263`, `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/detalhe_local.html:324`.
- **D2.** Selo de deploy com a assinatura antiga, exercitando os dois templates, contagens zero e um, texto antigo e resposta HTTP 200. RED esperado na BASE por `TemplateSyntaxError`. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100`.
- **D3 — B2.** Os dois ramos de `pendentes_a_cobrar` julgam pela leitura composta e pela vitalidade. O ramo do banco carrega todas as perguntas da disputa com prefetch das decisões. `app/chamados/services/acoes_disputa.py:105`.
- **D4.** Dois testes HTTP produzem a REABERTURA em T2 e a RESPOSTA humana em T1. O primeiro exige cobrança pelo formulário do modal. O segundo exige cobrança pelo detalhe e preservação integral da resposta irmã. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:264`.
- **D5 — B4.** Envio anterior à trilha, leitura de `ok`, prazo renovado e comunicação coerente com o resultado. A view consome `pendentes` e `push` retornados pelo serviço. Com zero pendentes, o serviço retorna sem efeitos. `app/chamados/services/disputa_emissao.py:2007`, `app/chamados/views.py:1483`.
- **D6.** Quatro casos cobrem ausência de token, FCM recusado, exceção e envio bem-sucedido. Conferem retorno, ordem do envio, prazo, nota, auditoria e mensagem. `app/chamados/tests/test_recobrar_questionario.py:105`.
- **D7.** Incluído teste de conservação da validada sem materialização. Cobra com zero retiradas enquanto a irmã está pendente. Após a irmã responder, exige duas retiradas e a foto da validação original. A leitura do seletor sustenta esse resultado. Execução [nao verificado]. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:287`, `app/chamados/juizes.py:1962`.
- **D8.** Conservadas as recusas e a aquisição de travas. `app/chamados/views.py:1470`, `app/chamados/services/acoes_disputa.py:136`.

## Tetos de consulta

Conta pela leitura do código:

| Situação | BASE | Volta 4 |
|---|---:|---:|
| Disputa vazia, carga do seletor | 1 | 1 |
| Disputa com pendentes na coluna, carga do seletor | 2 | 2 |
| Disputa não vazia, toda respondida na coluna | 1 | 2 |
| Cobrança comum, cargas do seletor durante o POST | 3 cargas | 2 cargas |
| Anúncio com universo carregado pelo modal | 0 consultas de carga | 0 consultas de carga |

As duas consultas correspondem às perguntas e ao prefetch de decisões. A leitura composta utiliza essa carga. `app/chamados/services/acoes_disputa.py:114`, `app/chamados/models.py:5038`, `app/chamados/views.py:1470`, `app/chamados/services/disputa_emissao.py:2008`.

O teto do modal permanece 1238. Seu selo e o teste de zero consultas no anúncio continuam presentes. O total efetivamente executado está [nao verificado]. `app/chamados/tests/test_selo_teto_modal.py:187`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:350`.

## Alterações em testes existentes [nao verificado]

Todas as asserções anteriores foram conservadas.

- Os dublês de envio bem-sucedido passaram a retornar `{'ok': True}`, conforme o contrato FCM. `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:76`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:24`, `app/chamados/tests/test_recobrar_questionario.py:100`.
- C45 recebeu os elementos necessários para executar a leitura composta, a atribuição no contexto da tag e o retorno sem efeitos da recobrança vazia. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:356`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:366`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:401`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:445`.

LEI-AKITA: origem=app/chamados/services/acoes_disputa.py:105, testemunha=app/chamados/juizes.py:1745, RED=app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247, quem-mais-le=app/chamados/templatetags/chamados_tags.py:270, app/chamados/services/acoes_disputa.py:130, app/chamados/services/disputa_emissao.py:2008, juizes novos=0, padrao=juiz unico

## Mutantes

Patches conferidos individualmente com `git apply --check --recount --unidiff-zero` sobre cópias temporárias do resultado. Mordidas esperadas, execução [nao verificado].

### M9 — Reintroduzir o filtro SQL pela coluna

Devem falhar os dois REDs de D4. No modal, a contagem do POST diverge da anunciada. No detalhe, volta a ser anunciada retirada. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:264`.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -115 +115,2 @@
-        perguntas = PerguntaDisputa.objects.filter(disputa=disputa).prefetch_related('decisoes')
+        from chamados.juizes import q_nao_respondida
+        perguntas = PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).prefetch_related('decisoes')
```

### M10 — Afirmar envio sem ler o retorno

Devem falhar os testes sem token e com FCM recusado, pela afirmação falsa de `push=True`. `app/chamados/tests/test_recobrar_questionario.py:164`, `app/chamados/tests/test_recobrar_questionario.py:167`.

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -2018 +2018 @@
-        resultado = push_fcm_colaborador( [nao verificado]
+        push_fcm_colaborador( [nao verificado]
@@ -2022 +2022 @@
-        enviou = bool(resultado['ok'])
+        enviou = True
```

### M11 — Restaurar o argumento incompatível nos templates

Deve falhar o selo da janela de deploy por `TemplateSyntaxError`. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100`.

```diff
diff --git a/app/templates/chamados/partials/modal_fio.html b/app/templates/chamados/partials/modal_fio.html
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -405 +405 @@
-    {% respostas_que_o_reabrir_apaga_no_modal chamado as n_apaga %}
+    {% respostas_que_o_reabrir_apaga_no_modal chamado com_pendentes=True as n_apaga %}
diff --git a/app/templates/chamados/detalhe_local.html b/app/templates/chamados/detalhe_local.html
--- a/app/templates/chamados/detalhe_local.html
+++ b/app/templates/chamados/detalhe_local.html
@@ -324 +324 @@
-    {% respostas_que_o_reabrir_apaga_no_modal chamado as n_apaga %}
+    {% respostas_que_o_reabrir_apaga_no_modal chamado com_pendentes=True as n_apaga %}
```

### M12 — Registrar nota antes do envio

Mutante adicional para a ordem de D5. Devem falhar os quatro casos de D6 pela existência da nota no instante do envio, inclusive os casos de exceção e sucesso. `app/chamados/tests/test_recobrar_questionario.py:142`.

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -2016,7 +2015,0 @@
-    with engolir('chamados', 'push_recobranca', disputa_id=disputa.pk): [nao verificado]
-        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
-        resultado = push_fcm_colaborador( [nao verificado]
-            disputa.colaborador, 'Voce tem pergunta em aberto',
-            'A supervisao esta esperando sua resposta sobre o seu ponto.',
-            tipo='disputa')
-        enviou = bool(resultado['ok'])
@@ -2034,0 +2028,8 @@
+    with engolir('chamados', 'push_recobranca', disputa_id=disputa.pk): [nao verificado]
+        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
+        resultado = push_fcm_colaborador( [nao verificado]
+            disputa.colaborador, 'Voce tem pergunta em aberto',
+            'A supervisao esta esperando sua resposta sobre o seu ponto.',
+            tipo='disputa')
+        enviou = bool(resultado['ok'])
+
```

### M13 — Impedir o retorno da validada sem materialização

Mutante adicional do teste de conservação de D7. Deve falhar pela contagem um onde o teste exige duas retiradas. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:287`.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -133 +133 @@
-    return perguntas_corrigiveis(disputa)
+    return perguntas_corrigiveis(disputa).filter(validada_em__isnull=True)
```

## Conferência

**Sintaxe:** `python3 -m py_compile` concluído com sucesso nos nove arquivos Python alterados, usando cache temporário externo à árvore da obra.

**Certificação:** RED efetivo, morte dos mutantes, renderização e suite [nao verificado]. Permanecem para o Code e o opus verificador, conforme o rito solicitado. [nao verificado]

## 20/12 08:21 · sessao 0244b9d58445 · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: reduzir | proximo: corrigir 1, 2, 3, 4, 6 e 7 na pr3; encaminhar 5 ao ESMERIL | onde: app/templates/colaboradores/partials/painel_situacional.html:161

**DECIDIDO PELA LEI CLAUDE.md:162-170: reduzir escopo | contestavel.**

O laço disparou corretamente. O arquivo do `onde:` permaneceu o mesmo e os bloqueios subiram de 2 para 7, preenchendo a condição de `CLAUDE.md:213-218`, conforme os anexos x_1 e x_2.

## 1. Julgamento dos sete bloqueios

| Bloqueio | Comparação com a main | Julgamento pelo PRINCÍPIO 7b |
|---|---|---|
| **1. Perda da seleção** | **Confirma.** Na main, trocar dois selects com o primeiro GET em andamento já podia apagar a segunda seleção. Na pr3, uma pausa na digitação também inicia esse GET. O contador avança somente depois do debounce e a resposta preserva apenas o texto. `painel_situacional.html:161-198,238-257`, anexo x_6. | **Fica.** Bug no caminho da fatia, com novo produtor introduzido pela volta. |
| **2. Erro de busca** | **Confirma.** Na main, uma troca de empresa, praça ou período já podia substituir o painel pelo corpo de um erro HTTP. A digitação passa a expor esse defeito diretamente. `painel_situacional.html:178-198`, anexo x_6. | **Fica.** Bug no caminho da fatia. |
| **3. Preferência de praça** | **Confirma.** A pr3 transforma pausas da digitação em pedidos capazes de persistir praça. Cancelar o fetch não impede a escrita no servidor. `app/colaboradores/views.py:2733-2737`, `app/colaboradores/models.py:212-216`. A main já envia praça ao mudar selects, conforme x_6. O escritor da view da main [nao verificado]. | **Fica.** Bug no caminho da fatia, com possibilidade de sobrescrita silenciosa do dado de preferência. |
| **4. Total antigo** | **Confirma.** Na main, selecionar outra empresa com menos colaboradores já deixava o total anterior na memória. A pr3 acrescenta a busca como produtor normal de um novo total do servidor. `painel_situacional.html:24-25,94,146-150,224,257`, anexo x_6. | **Fica.** Bug no caminho da fatia. |
| **5. Live-cell** | **Confirma.** Na main, basta aguardar o pedido de uma linha visível, clicar num cartão que a reprova e receber a atualização da linha. A pr3 aumenta as remontagens e chamadas de `scan()`. O agravamento da corrida específica [nao verificado]. `app/static/js/live-cell.js:34-52,65-82`, `painel_situacional.html:112-141,334`. | **Sai.** Nenhuma classe de bloqueio demonstrada para esta volta. O contraexemplo independe da busca SQL e pertence à atualização das células. |
| **6. Enter** | **Confirma.** Enter já podia submeter o formulário à hospedeira na main. A pr3 acrescenta `name="q"`, enviando a busca situacional aos leitores de busca próprios de Vínculos e Chamados. `painel_situacional.html:238-259`, `app/colaboradores/views.py:38-52`, `app/chamados/views.py:761-769`. | **Fica.** Regressão criada pela volta quanto ao parâmetro `q`. |
| **7. Perda do recorte na volta** | **Confirma.** Na main, procurar por nome e abrir um chamado pelo diagnóstico já perdia a busca local. A pr3 cria um recorte HTTP efetivo, mas o diagnóstico continua montando seu envelope sem esse recorte. Também permanece a saída da regularização diretamente para o partial. `app/templates/colaboradores/partials/_ps_linha.html:4`, `_drawer_diagnostico.html:3-13`, `app/colaboradores/views.py:3146`. O redirect exato da main [nao verificado]. | **Fica.** Bug no caminho da fatia, pela perda do recorte recém-incorporado à navegação. |

Os contraexemplos sustentam seis bloqueios por leitura do código. A reprodução efetiva pelo navegador, exigida para a prova conclusiva do PRINCÍPIO, permanece [nao verificado]. A dúvida bloqueia, conforme `CLAUDE.md:165-167`.

Gravação de dinheiro errado, alteração de competência exportada e dano irreversível pelos sete casos [nao verificado].

## 2. Causas comuns

Há **cinco origens de correção**, uma das quais reúne três bloqueios.

| Origem | Bloqueios | Código |
|---|---|---|
| Ciclo de substituição do painel incompleto | 1, 2, 4 | `painel_situacional.html:24-25,94,161-198,224` |
| GET de recorte que também escreve preferência | 3 | `app/colaboradores/views.py:2733-2737` |
| Substituição independente da linha | 5 | `app/static/js/live-cell.js:48-51` |
| Submissão nativa do formulário | 6 | `painel_situacional.html:238-259` |
| Envelope de retorno sem o recorte aplicado | 7 | `_ps_linha.html:4`, `_drawer_diagnostico.html:3`, `app/colaboradores/views.py:3146` |

Os bloqueios 1, 2 e 4 podem ser tratados na mesma revisão da porta de substituição do painel.

## 3. Por que reduzir

A pr3 resolveu os dois bloqueios da pr2. A comparação local por nome saiu e os termos ainda em edição passaram a respeitar as funções do juiz existente. `app/templates/colaboradores/partials/painel_situacional.html:42-57`, `app/colaboradores/services/situacional.py:16-26`.

A arquitetura central da busca pode ser mantida. Tela e lote consultam o mesmo recorte, preservam o gate operacional e ordenam por `nome, pk`. `app/colaboradores/views.py:2758-2759,2814-2836,2935-2963`.

- **Ficam 1, 2, 3, 4, 6 e 7**, por alcançarem a busca introduzida pela pr3.
- **Sai 5**, com destino ao ESMERIL, sob responsabilidade da integração live-cell com os consumidores das linhas. `CLAUDE.md:168-170`, `app/static/js/live-cell.js:48-51`. O BACKLOG registra uma lc1 em obra por questão de guarda, cuja eventual interseção com essa cura está [nao verificado]. `app/docs/BACKLOG.md:1953`.

**O que pesa contra reduzir:** a remontagem adicional do painel reforça a necessidade de conferir o ciclo de vida das células, e o código demonstra que sua substituição pode furar a visibilidade determinada pelo paginador. `painel_situacional.html:188,334`, `app/static/js/live-cell.js:48-51,58-82`. Ainda assim, o gesto que reproduz o bloqueio 5 já existe independentemente da pr3.

A escolha segue a cura na origem, o escopo literal e o destino por dono previstos em `app/docs/LEIS.md:60-63,124` e `CLAUDE.md:162-170`.

O corte de medição do laço pede impacto em colaboradores e minutos por competência. Esse impacto [nao verificado]. O dado fornecido não permite aplicar o limite inferior a dez colaboradores. `app/docs/CORTES.md:744`.

## 4. Menor cura e RED dos bloqueios mantidos

### B1 — Seleção mais recente

**Mudança:**

- Antecipar a invalidação do pedido anterior para o evento de alteração do filtro, antes dos 250 ms. Aplicar somente a resposta ainda correspondente à intenção atual, preservando foco e cursor. `painel_situacional.html:161-198`.
- Eliminar a segunda implementação no dashboard e garantir a instalação da porta comum antes de disponibilizar os controles. `app/templates/core/dashboard2.html:28-42`, `painel_situacional.html:224`.

**RED:** selecionar empresa A, digitar `silva`, segurar a resposta, selecionar B, liberar A antes do segundo GET. Exigir B no select, B no pedido final e somente o recorte correspondente. Repetir para praça e período.

O smoke atual exige a entrega da primeira resposta depois da segunda digitação. Ajustar essa expectativa e preservar, em cenário próprio, a prova do lote antigo desligado. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:101-125,235-245`.

### B2 — Resposta inválida

**Mudança:** conferir status HTTP e presença da raiz esperada antes da substituição. Em caso de falha vigente, conservar o último recorte aplicado, informar que a nova busca falhou e permitir repeti-la. `painel_situacional.html:178-198`. [nao verificado]

**RED:** abrir um recorte, digitar outro termo, interceptar o GET com falha de rede, 403 e 500. Exigir painel utilizável, aviso de falha e sucesso ao repetir a busca com resposta válida.

### B3 — Praça persistida pela consulta

**Mudança:**

- Distinguir consultas de recorte de atos explícitos de alteração da praça. As consultas iniciadas pela busca devem transportar a praça efetiva, inclusive vazia, sem chamar `set_pref`. `painel_situacional.html:170-172,238-257`, `app/colaboradores/views.py:2733-2737`.
- Preservar a escrita da seleção explícita de praça, inclusive quando outra digitação ocorre durante o debounce. Ordenar as escritas explícitas pendentes na mesma abertura. `painel_situacional.html:161-181`.
- Manter o mecanismo genérico de preferências e a leitura pelos lotes. `app/colaboradores/models.py:205-216`, `app/colaboradores/views.py:2922-2923`.

Uma indicação explícita de consulta, por exemplo `somente_recorte=1`, permite manter o contrato dos GETs legados que informam praça.

**RED HTTP:**

1. `GET /colaboradores/painel-situacional/?praca_id=B`
2. Completar uma consulta antiga `GET /colaboradores/painel-situacional/?praca_id=A&q=silva&somente_recorte=1`
3. `GET /colaboradores/painel-situacional/`

O terceiro pedido deve recuperar B. Hoje, o segundo alcança o escritor da preferência. `app/colaboradores/views.py:2733-2737`.

A corrida entre seleções explícitas de praças em abas distintas continua como saldo anterior, cuja incidência [nao verificado].

### B4 — Total por montagem

**Mudança:** mover a atribuição de `__psTotalServidor` para a inicialização executada a cada montagem, antes de `__painelFiltroApply`. Preservar a regra do paginador. `painel_situacional.html:94,146-150,224`.

**RED:** abrir um universo de 131 colaboradores, buscar um termo que encontre 60 e segurar o lote de offset 30. Exigir total 60 e rótulo `de 60, carregando…`. Liberar o lote e conferir o total final.

O selo existente verifica a atribuição no HTML, sem medir o valor efetivo após a troca. `app/colaboradores/tests/test_selo_lotes_x_paginador.py:62-67`.

### B6 — Enter

**Mudança:** interceptar o `submit` do formulário situacional e encaminhar à mesma função de busca. `painel_situacional.html:238-259`.

**RED:** digitar uma matrícula e pressionar fisicamente Enter. Exigir que a URL e os filtros da hospedeira permaneçam intactos, o painel continue aberto e a matrícula determine o recorte. O smoke atual dispara eventos sintéticos de `input`. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:42-48`.

### B7 — Recorte na volta

**Mudança:**

- Transportar no GET do diagnóstico o recorte **aplicado**, publicado pela raiz, e o marcador de reabertura da linha. Incorporá-los pelo `envelope_volta` existente. `painel_situacional.html:2`, `_ps_linha.html:1-4`, `_drawer_diagnostico.html:3`, `app/core/templatetags/nav_extras.py:60-87`.
- O banner e a pílula de chamado já consomem o mesmo envelope. Preservar também as chamadas ao diagnóstico sem recorte situacional. `app/templates/colaboradores/partials/_drawer_diagnostico.html:10-13`, `_calendario_grade.html:120`, `pendencias_disputa.html:10`.
- Incluir `contexto_volta` no formulário de regularização. Usar a captura existente e responder pelo `resposta_acao` com `volta_padrao` e `somente_redirect=True`, apontando o destino padrão para uma tela com casca. `app/templates/colaboradores/partials/_form_regularizar.html:2-4`, `app/templates/core/_posicao_volta.html:55-109`, `app/colaboradores/views.py:3146`, `app/core/respostas.py:123-178`.
- Migrar `colab_regularizar` de `_PENDENTES_HTTP` para `_MIGRADAS` no selo existente. `app/core/tests/test_selo_volta_ao_contexto.py:54-69,632-655`.

A cura usa o juiz de volta já declarado no corte `TELA-JUIZ-DESTINO-0312-2200`. `app/docs/CORTES.md:727`. A obra geral TELA-VOLTA-AO-CONTEXTO foi encerrada sem obra em 13/12, conforme `app/docs/BACKLOG.md:2907`. A intervenção aqui fica delimitada à conservação do recorte introduzido pela pr3.

**RED:** buscar `silva`, aguardar a aplicação, abrir uma linha com disputa, clicar em abrir chamado e depois Voltar. Exigir restauração de `q`, campo e IDs. Repetir pela pílula do calendário. Depois executar uma regularização válida e exigir `Location` para a hospedeira com o envelope do recorte.

O teste existente conserva os filtros do calendário, conforme `app/colaboradores/tests/test_volta_calendario_chamado.py:137-153`.

### Conferência das quatro hospedeiras

| Hospedeira | Compatibilidade da cura |
|---|---|
| Dashboard | A abertura por fetch continua recebendo o recorte do envelope. Precisa retirar a definição concorrente da função de filtro. `app/templates/core/dashboard2.html:13-42`. |
| Painel operacional | Consome o partial comum pelo modal HTMX. `app/templates/core/painel_operacional.html:139`. |
| Central de chamados | Consome o mesmo modal. Interceptar Enter preserva seu leitor próprio de `q`. `app/templates/chamados/painel_gestao.html:17`, `app/chamados/views.py:761-769`. |
| Vínculos | Consome o mesmo modal. Interceptar Enter preserva o filtro da página de vínculos. `app/templates/colaboradores/vincular.html:27`, `app/colaboradores/views.py:38-52`. |

Os três modais convergem em `app/templates/colaboradores/partials/botao_painel_situacional.html:29-50`. A volta contextual utiliza `_posicao_volta.html:106-109`.

Os REDs acima são casos propostos com contraexemplos identificados no código. Sua execução e a compatibilidade após a correção [nao verificado].

## 5. Dependência das fatias irmãs

| Fatia | Dependência comportamental identificada |
|---|---|
| **rf3** | O diagnóstico dos fantasmas possui entrada própria. `app/ponto/management/commands/reconciliar_fantasmas.py:171-194`. |
| **gv2** | A gaveta recebe o colaborador diretamente por PK e monta seu próprio contexto. `app/colaboradores/views.py:3092-3099`, `app/colaboradores/services/drawer.py:17-39,102-135`. |
| **rj2** | A lista do fechamento e o ranking de HE possuem serviços próprios. `app/ponto/services/fechamento_lista.py:54-77`, `app/folha/services/ranking_he.py:94-136`. |

Os objetivos separados das fatias antecessoras estão registrados em `app/docs/RELATO.md:1780-1790`.

Não há dependência comportamental obrigatória da pr3 demonstrada nesses caminhos. A interseção exata de arquivos, os estados das três últimas voltas e a prontidão para junção [nao verificado]. O anexo x_7 contém apenas os arquivos da pr3 contra a main.

A eventual interseção de gv2 com `colaboradores/views.py` ou com o diagnóstico, após a cura de B7, precisa ser conferida pelos respectivos diffs. Pela dependência efetiva exigida em `CLAUDE.md:209-212` e `app/docs/CORTES.md:855-856`, falta fundamento para segurar as três irmãs exclusivamente pela pr3.

**Saldo da decisão:** seis bloqueios ficam na pr3 e um segue ao ESMERIL, conforme o julgamento por achado de `CLAUDE.md:162-170` e `app/docs/BACKLOG.md:3376`.

Nenhum arquivo criado, editado ou apagado.

## 20/12 08:18 · sessao 7be2cf303d12 · - · - · origem=Ronald (tmux)

**B7 confirmado.** A ida ao diagnóstico usa GET sem recorte (`app/templates/colaboradores/partials/_ps_linha.html:4`). O link de chamado empacota página pai e filtros do calendário, sem busca situacional (`app/templates/colaboradores/partials/_drawer_diagnostico.html:3-13`, `app/colaboradores/services/calendario.py:956-967`). A captura de volta atende formulários com `contexto_volta` (`app/templates/core/_posicao_volta.html:55-109`).

A main também perde a busca local ao voltar pelo chamado. A pr3 acrescenta um produtor efetivo do recorte HTTP, tornando a conservação desse parâmetro parte do caminho da fatia. Portanto, cabe a classificação de bug nesse caminho (`CLAUDE.md:162-168`). Reprodução no navegador [nao verificado].

**Cura proposta**

- Transportar o recorte aplicado da raiz no GET do diagnóstico e incorporá-lo, juntamente com `_abrir_volta`, pelo `envelope_volta` existente (`app/templates/colaboradores/partials/painel_situacional.html:2`, `_ps_linha.html:4`, `_drawer_diagnostico.html:3`, `app/core/templatetags/nav_extras.py:60-87`).
- Incluir `contexto_volta` no formulário de regularização e usar `destino_volta` na resposta de sucesso (`app/templates/colaboradores/partials/_form_regularizar.html:2-4`, `app/colaboradores/views.py:3146`, `app/core/respostas.py:80-121`).

RED proposto nas quatro hospedeiras. Buscar `silva`, aguardar aplicação, abrir uma linha com disputa, clicar em abrir chamado e depois Voltar. Exigir recorte, campo e IDs restaurados. Repetir pela pílula do calendário e pela regularização válida, exigindo redirecionamento à hospedeira. O teste existente cobre filtros do calendário (`app/colaboradores/tests/test_volta_calendario_chamado.py:137-153`). Execução [nao verificado].

**Irmãs.** As origens identificadas são independentes da busca situacional.

- rf: `app/ponto/management/commands/reconciliar_fantasmas.py:171-194`.
- gv: `app/colaboradores/services/drawer.py:17-39,102-135`.
- rj: `app/ponto/services/fechamento_lista.py:54-77`, `app/folha/services/ranking_he.py:94-136`.

O histórico confirma os objetivos separados (`app/docs/RELATO.md:1780-1790`). Nenhuma dependência funcional da pr3 aparece nesses caminhos. Os diffs específicos de rf3, gv2 e rj2, sua interseção completa e sua prontidão para junção permanecem [nao verificado].

## 20/12 08:17 · sessao 3572285c9964 · - · - · origem=Ronald (tmux)

- **B1 confirmado.** Na main, mudar dois selects rapidamente já podia perder a última seleção. A pr3 introduz a digitação como novo produtor da corrida. Classificação: bug no caminho da fatia. Invalidar respostas ao mudar qualquer filtro, antes do debounce, preservando foco e cursor. RED: iniciar busca com empresa A, segurar resposta, selecionar B e liberar A antes do próximo GET. Exigir seleção e recorte B. (`painel_situacional.html:161-198,238-257`; anexo x6).
- **B2 confirmado.** A falha já existia ao trocar selects e agora alcança cada busca digitada. Classificação: bug no caminho da fatia. Validar status HTTP e estrutura do partial antes da substituição, identificar falha vigente e permitir repetir. RED: digitar outro termo, simular falha de rede ou HTTP 403/500 e verificar aviso, campo disponível e recuperação. (`painel_situacional.html:178-198`; anexo x6).
- **B3 confirmado.** A praça é persistida em cada GET que a informa. Cancelamento no navegador deixa a escrita no servidor sem ordenação. A pr3 acrescenta escritas originadas pela digitação. Uma flag explícita de leitura nas consultas de busca elimina o novo produtor e preserva o contrato dos GETs anteriores. A corrida entre duas seleções explícitas permanece como saldo anterior. RED HTTP: gravar B, completar GET antigo com praça A, `q=silva` e flag de leitura, consultar sem praça e exigir B. (`app/colaboradores/views.py:2733-2737,2922-2923`, `app/colaboradores/models.py:212-216`, `painel_situacional.html:170-181`).

O único escritor de `situacional_praca` encontrado é `views.py:2735`. O teste existente comprova leitura da preferência persistida, preparada diretamente no modelo (`app/core/tests/test_selo_placar_situacional.py:232-245`).

As quatro hospedeiras compartilham o partial. A correção deve abranger também a definição inicial do dashboard (`app/templates/core/dashboard2.html:28-42`) e preservar a abertura por HTMX dos três modais (`botao_painel_situacional.html:29-41`).

Testes dos contraexemplos e incidência em produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 20/12 08:17 · sessao bb5cbae46cf8 · - · - · origem=Ronald (tmux)

- **B4 — manter.** Confirmado. Já ocorria na main ao trocar selects. A pr3 introduz o mesmo defeito na busca digitada. Bug no caminho da fatia. Mover a atribuição do total da linha 94 para o `onerror` da linha 224, executado em cada montagem. RED: abrir 131 pessoas, buscar 60, segurar o lote e exigir o rótulo com total 60. (`app/templates/colaboradores/partials/painel_situacional.html:24-25,94,146-150,224,257`).
- **B5 — encaminhar ao ESMERIL do live-cell.** Confirmado e preexistente. A atualização da linha ignora o filtro vigente. O agravamento pela pr3 permanece [nao verificado]. O caminho de correção fica na substituição da linha e na reaplicação do filtro após essa substituição. (`app/static/js/live-cell.js:34-52`, `app/templates/colaboradores/partials/painel_situacional.html:112-141`, `CLAUDE.md:167-169`).
- **B6 — manter.** Confirmado. Enter já submetia os selects à hospedeira na main. A pr3 passa a enviar também `q`, afetando os filtros próprios de Vínculos e Chamados. Regressão criada. Interceptar o submit local e chamar a porta existente. RED: digitar, pressionar Enter e verificar URL hospedeira intacta, painel aberto e pesquisa aplicada. (`app/templates/colaboradores/partials/painel_situacional.html:238-259`, `app/colaboradores/views.py:38-52`, `app/chamados/views.py:761-769`).

Os quatro hospedeiros convergem no mesmo partial, portanto as correções locais de B4 e B6 atendem aos quatro caminhos de abertura. Resultado no navegador após correção [nao verificado]. (`app/templates/core/dashboard2.html:13-26`, `app/templates/core/painel_operacional.html:139`, `app/templates/chamados/painel_gestao.html:17`, `app/templates/colaboradores/vincular.html:27`, `app/templates/colaboradores/partials/botao_painel_situacional.html:29-41`).

## 20/12 08:14 · sessao d4422bb8b5dc · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code executar RED-CERTO, mutantes e inteira, seguido de opus APROVA-DIFF | onde: app/ponto/tests/test_intervalo_regressoes_f21.py:25

## Entrega f21

Construídos os sete reparos, os sete REDs e os três controles solicitados. A certificação ORM está [nao verificado].

### Decisões

| Decisão | Cura e retirada | Contraexemplo adicional |
|---|---|---|
| D1 — B1 | Déficit consumido antes da bifurcação da folga. Retirada a segunda conta pelo vão agregado. `app/ponto/calculador/regras.py:815` | Folga de 240 minutos, sem indenização, conferida por leitura do controle existente. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:316` |
| D2 — B2/B6 | Consumo das faixas de HE publicadas, inclusive zero e subconjuntos noturnos. Retirada a derivação diária dos períodos julgados. `app/ponto/calculador/alimentacao.py:720`, `regras.py:905`, `periodo.py:821,891` | Controle com HE240, repartida em 120/120, incluindo 30 minutos noturnos em cada faixa. `app/ponto/tests/test_intervalo_regressoes_f21.py:88` |
| D3 — B3 | Identidade escalar integral, motivo e luz consumidos pelo vigia, nota, reconhecimento de marcos inexistentes e relatório da frota. `app/ponto/services/lastro.py:64,86,111,275,452`, `app/relatorios/dia_da_frota.py:24` | Troca efetiva para pausa fixa após conferir as testemunhas divergentes. `app/ponto/tests/test_intervalo_regressoes_f21.py:199` |
| D4 — B4 | Guarda compartilhada da ata ordinária entregue no horizonte v6, consultando entrega e fato novo. Aplicada também no ramo sem adesão. `app/ponto/services/cartorio.py:1432,1529,1698` | Estoque aberto relavra e estabiliza na segunda passada. `app/ponto/tests/test_intervalo_regressoes_f21.py:243` |
| D5 — B5 | Publicação escalar condicionada à versão da regra do dia. Retirada a autorização pelo horizonte de emissão. `app/ponto/services/cartorio.py:1731` | Estoque com versão vigente e impressão igual, mas ata incompleta, conferido por leitura do selo f20. `app/ponto/tests/test_intervalo_regressoes_f20.py:357` |
| D6 — B7 | Exclusão do período bloqueado antes do consumo da decisão financeira anterior, conservando a pendência. `app/ponto/calculador/alimentacao.py:45,127,612`, `periodo.py:633` | Janela ativa sem bloqueio conserva T60 e HE60. `app/ponto/tests/test_intervalo_regressoes_f21.py:144` |
| D7 | Cura nos consumidores, preservando o escritor da HE por período. `app/ponto/motor_calculo_v2.py:2195,3891` | A10 sem autoridade cadastral conserva a convenção de HE zero. `app/ponto/calculador/alimentacao.py:59`, `app/ponto/tests/test_o280_bateria_da_lei.py:3970` |
| D8 | Composição medida em memória com identidades e ordem iguais ao registro. `app/core/tests/test_medida_turno_do_par.py:534,565,593,662` | Conferidas também as contagens de ocorrências e a classificação informativa. |

### Quem mais lê

- **D1/D2/D6:** fechamento, DIFF e lavratura do DiaPago. `app/ponto/services/fechamento.py:1517`, `app/ponto/management/commands/diff_calculador.py:466,482,578`, `app/ponto/services/dia_pago.py:361`. O relato do bloqueio permanece disponível ao espelho em `app/ponto/services/espelho.py:448`.
- **D3:** concordância da resposta, fábrica de perguntas e reconciliação pelo cartório. `app/chamados/juizes.py:1069,1560`, `app/chamados/services/disputa_emissao.py:833`, `app/ponto/services/cartorio.py:1933,1948`.
- **D4/D5:** processamento ordinário e julgamento unitário do cartório, pelo mesmo corpo. `app/ponto/management/commands/processar_cartorio.py:69`, `app/ponto/services/cartorio.py:1013,2485`.

### REDs e mutantes para o Code

Todos os seletores abaixo pertencem a `app/ponto/tests/test_intervalo_regressoes_f21.py`. Os resultados são os gabaritos das asserções, com execução [nao verificado].

| Caso | Linha | Gabarito | Mutante a aplicar |
|---|---:|---|---|
| B1 | 25 | T510, I60, HE100 450, HE noturna 420, N480 | Restaurar o déficit calculado pelo vão agregado no ramo FT. |
| B2 | 80 | P660, T750, I60, HE0, N0 | Ignorar a HE publicada em `do_dia` e, em mutação independente, restaurar a redistribuição diária em `reler`. | [nao verificado]
| B3 | 160 | Duas identidades, testemunhas 12:40/13:40, T480, perguntas divergentes vivas | Restaurar a exclusão por `hora=None`. Mutar também, separadamente, o leitor de inexistência, a nota e o rótulo da frota. |
| B4 | 232 | Fotografia entregue integralmente idêntica | Restaurar a guarda limitada às identidades especiais. |
| B5 | 254 | Versão 4, fato novo e nenhuma identidade escalar nova | Restaurar `emissao_no_horizonte(...) or toque` na publicação escalar. |
| B6 | 123 | P0, T60, I0, HE60, N0 | Restaurar o veto de HE pelo previsto zero nos leitores. |
| B7 | 130 | T0, I0, HE0, N0, pendência60 | Reintroduzir a decisão anterior ao bloqueio na alimentação ou na releitura. |

Mutantes dos controles:

- **D2, linha 88:** zerar indiscriminadamente a HE publicada. [nao verificado]
- **D4, linha 243:** aplicar a proteção de entrega também ao estoque aberto.
- **D6, linha 144:** excluir períodos com janela ativa independentemente do bloqueio publicado. [nao verificado]

### Validação local

- `py_compile` concluído para os sete arquivos alterados e para a catraca, com a gravação de bytecode interceptada.
- Medida em memória de `app/core/tests/test_medida_turno_do_par.py:522,534,565,593,662`:

```text
pareadores: 8
derivacoes_de_dia: 46
composicao: 97 itens
identidades e ordem: iguais ao registro
REGISTRO, CONTAGENS_REGISTRADAS e CLASSIFICAR: iguais
```

O arquivo da catraca foi preservado conforme D8. `app/core/tests/test_medida_turno_do_par.py:141`

### Limites pendentes

- Valor histórico efetivamente gravado de B5 [nao verificado].
- Lei que imponha HE0 ao cadastro vigente de B6 [nao verificado]. O selo exige os 60 minutos publicados pelo escritor. `app/ponto/tests/test_intervalo_regressoes_f21.py:123`
- Suíte ORM, motivo individual dos REDs, morte dos mutantes, DIFF 10/11/12 e preservações financeiras em execução [nao verificado]. [nao verificado]

A certificação cabe ao Code e ao opus verificador.

## 20/12 08:14 · sessao ba945ec42e6e · REABRIR-QUESTIONARIO-DESTRUTIVO · sonda · origem=Code

RESUMO: achado | proximo: registrar B2=0 e B3=45 sem inferir efeitos da reabertura | onde: mede.py:19-28

## 1. Identificação da execução

- Script informado: `mede.py`, hash `e24a21b937c44c42`, cpuset 4-7, banco `saas_hasner`, acesso de leitor. [nao verificado]
- O script declara transação `REPEATABLE READ, READ ONLY` e timeout de 20 segundos por instrução. `mede.py:6-8` (anexo).

Os números abaixo são transcritos da saída fornecida.

## 2. Leitura da saída

### `agora 2026-12-20 08:12:49.465399-03:00`

- **Mede:** horário local impresso antes da abertura da transação. `mede.py:5-6`.
- **Limite:** o instante impresso não é passado como parâmetro aos juízes. `mede.py:14,22,25`.

### `perguntas em disputa aberta 38665 disputas 521`

- **Mede:** 38.665 perguntas distribuídas em 521 disputas distintas com `fechada_em` nulo. `mede.py:10-18`.
- **Limite:** ficam fora as disputas fechadas e as disputas sem perguntas. Não há filtro por vitalidade, resposta ou validação nessa contagem. `mede.py:10-18`.

### `B2 ato diferente da coluna 0 colabs 0`

- **Mede:** zero perguntas com divergência no resultado booleano de `pergunta_respondida` entre leitura composta e coluna, envolvendo zero colaboradores distintos. `mede.py:14-19`.
- Respondida exige instante preenchido e texto não vazio após `strip()`. `app/chamados/juizes.py:1727-1729,1745-1754`.
- **Limite:** a comparação não verifica igualdade dos instantes, validação ou materialização. A leitura composta utiliza o texto da própria coluna e admite atos sintetizados a partir da projeção. Portanto, o zero também admite ausência de linhas reais correspondentes. `app/chamados/models.py:4988-4998,5038-5055,5156-5163`.

### `disputas com pendente viva e resposta 311`

- **Mede:** 311 disputas contendo simultaneamente pelo menos uma pergunta não respondida pela leitura composta e viva pelo juiz, e pelo menos uma pergunta respondida. `mede.py:14,21-23,27`.
- **Limite:** não conta quantas perguntas pendentes ou respondidas existem nessas disputas, nem exige validação ou materialização da irmã respondida. `mede.py:22-23`.

### `B3 validada sem materializacao com irma pendente viva 45 disputas 18 colabs 18`

- **Mede:** 45 perguntas respondidas e validadas pela leitura composta, com `materializada_em` nulo, em 18 disputas de 18 colaboradores distintos, contendo cada disputa pelo menos uma irmã pendente viva. `mede.py:21-28`.
- A condição `pergunta_sem_lastro_ou_viva(p)` já é satisfeita pela ausência de `materializada_em`. `app/chamados/juizes.py:1694-1698`.
- A vitalidade exigida pertence à irmã pendente. O juiz considera morta a própria pergunta validada. `mede.py:22-25` e `app/chamados/juizes.py:1599-1602`.
- **Limite:** ausência de carimbo não comprova ausência de fato materializado. A contagem também não examina quais atos uma reabertura produziria. `mede.py:25-28`.

### `FIM`

- **Mede:** chegada à impressão final, após a saída do bloco transacional, conforme a saída fornecida. `mede.py:6-29`.

## 3. Resultado da sonda

- **B2:** 0 perguntas, 0 colaboradores, pelo booleano medido. `mede.py:14-19`.
- **B3:** 45 perguntas, 18 disputas, 18 colaboradores, pelo predicado medido. `mede.py:21-28`.
- Efeito destrutivo efetivo de uma reabertura, perda de respostas ou alteração de validações: [nao verificado].

## 20/12 08:13 · sessao aed2f471d88e · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 10 | proximo: corrigir a troca do painel, a submissao do campo e a volta do recorte antes de liberar | onde: app/templates/colaboradores/partials/painel_situacional.html:161

## 1. Quem escreve, quem lê e qual definição vence

Há quatro telas hospedeiras e duas formas principais de abertura.

| Hospedeira | Abertura |
|---|---|
| Dashboard | `fetch` em `app/templates/core/dashboard2.html:13-26`. |
| Painel operacional | Modal em `app/templates/core/painel_operacional.html:139`. |
| Central de chamados | Mesmo modal em `app/templates/chamados/painel_gestao.html:17`. |
| Vínculos | Mesmo modal em `app/templates/colaboradores/vincular.html:27`. |

Os três últimos incluem `botao_painel_situacional.html`, que dispara o GET por HTMX ao abrir. Existe ainda a abertura direta do partial pelo redirecionamento após regularização. (`app/templates/colaboradores/partials/botao_painel_situacional.html:29-41`, `app/colaboradores/views.py:3146`).

**Ordem de carregamento no dashboard:**

1. A definição antiga de `filtrarPainelAninhado` entra no cabeçalho. (`app/templates/base.html:89`, `app/templates/core/dashboard2.html:28-42`).
2. O `DOMContentLoaded` abre o painel. (`app/templates/core/dashboard2.html:44-49`).
3. O partial instala sua própria definição pelo `onerror` da imagem. Essa definição prevalece e possui debounce de 250 ms e cancelamento. (`app/templates/colaboradores/partials/painel_situacional.html:161-198,224`).

Nos modais, a definição funcional também nasce pelo `onerror` do partial. Nas renderizações posteriores, `__pfWired` impede nova instalação. (`app/templates/colaboradores/partials/painel_situacional.html:24-25,224`).

**O caminho da busca fica assim:**

- O campo `ps-q`, agora com `name="q"`, chama a porta JavaScript.
- A porta serializa o formulário e faz GET.
- A view lê `q`, aplica `strip()` e chama `filtrar_recorte`.
- O serviço restringe o universo operacional pelos PKs de `qs_colaborador`.
- As linhas retornam em HTML. O filtro local aplica empresa, plataforma e sinais, e o paginador determina sua visibilidade.

(`app/templates/colaboradores/partials/painel_situacional.html:42-74,123-141,161-198,257`, `app/colaboradores/views.py:2739,2758-2759`, `app/colaboradores/services/situacional.py:16-26`).

**FILA 1 — segunda porta JavaScript durante a inicialização.** Antes da execução do `onerror`, o dashboard ainda possui a implementação antiga, sem debounce nem proteção contra respostas superadas. O smoke espera a primeira linha ter `data-filtered` antes de digitar, deixando esse intervalo fora da prova. Ocorrência prática [nao verificado]. (`app/templates/core/dashboard2.html:28-42`, `app/templates/colaboradores/partials/painel_situacional.html:224`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:83-94`).

## 2. Digitação, concorrência e falhas

| Sequência | Resultado conferido |
|---|---|
| Digitação contínua, com intervalo inferior a 250 ms | O timer anterior é substituído. |
| Digitação nova enquanto a resposta anterior chega, antes do próximo GET | O texto mais recente é preservado. |
| Resposta anterior depois do início de outro GET | O número do pedido impede a substituição. |
| Foco e cursor no campo durante a resposta | São capturados na chegada e restaurados após a substituição. |
| Lote antigo depois da troca do painel | Sua sentinela pertence à árvore removida. |

(`app/templates/colaboradores/partials/painel_situacional.html:161-198,313`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:101-125,235-245`).

**BLOQUEIA 1 — resposta anterior apaga uma seleção mais recente.**

Contraexemplo:

1. Digitar `silva` com empresa A selecionada.
2. Após o GET sair, selecionar empresa B.
3. A resposta de A chega antes dos 250 ms do novo pedido.
4. A substituição restaura o select com A.
5. O timer seguinte lê A novamente e envia A ao servidor.

O texto da busca é preservado, mas os valores atuais dos selects não são. A mesma corrida ocorre com praça e período. O contador de pedidos somente avança quando o timer dispara. (`app/templates/colaboradores/partials/painel_situacional.html:163-190,238-257`).

**BLOQUEIA 2 — erro de busca deixa recorte incorreto ou destrói a interface.**

- Erro de rede: digitar `silva`, perder a conexão e permanecer com as linhas da busca anterior sob o texto novo. O `catch` vazio encerra a tentativa silenciosamente.
- HTTP 403 ou 500: o corpo do erro é convertido em texto e colocado no lugar do painel. Uma resposta sem `ps-q` elimina o campo e a possibilidade de repetir a busca pela mesma interface.

(`app/templates/colaboradores/partials/painel_situacional.html:178-198`, `app/colaboradores/views.py:2726-2728`).

**BLOQUEIA 3 — cancelamento do navegador não protege a preferência de praça.**

Contraexemplo: pedido com praça A aguarda processamento, o usuário seleciona B e o segundo pedido grava B. Se o primeiro ainda alcançar `set_pref` depois, poderá gravar A. A resposta antiga será descartada pelo navegador, mas a abertura seguinte sem praça explícita recuperará A.

A busca digitada passou a produzir GETs que transportam e potencialmente escrevem essa preferência. A ordem efetiva das requisições em produção [nao verificado]. (`app/templates/colaboradores/partials/painel_situacional.html:170-181`, `app/colaboradores/views.py:2733-2737`, `app/colaboradores/models.py:212-216`).

**FILA 2 — fechar e reabrir deixa pedidos e estado da abertura anterior.**

Fechar o modal apenas altera `display` e localStorage. Um timer pendente pode executar com o painel fechado ou encontrar a raiz de uma abertura subsequente. Reabrir dispara outro GET, que normalmente limpa a busca. Após uma volta contextual, pode restaurar novamente o termo antigo, pois `filtrosPainel` permanece capturado no JavaScript. O comportamento desejado de persistência ao fechar voluntariamente [nao verificado]. (`app/templates/colaboradores/partials/botao_painel_situacional.html:38-50`, `app/templates/colaboradores/partials/painel_situacional.html:163-165`, `app/templates/core/_posicao_volta.html:41,106-109`).

## 3. Filtros, cartões e paginador

Os filtros de empresa, plataforma e sinais são reaplicados às linhas novas. A escolha dos cartões permanece em `localStorage`, na chave `painel_situacional_cards_v1`. O `__pfWired` mantém uma instalação dos listeners. O limite de dois filtros pelo FIFO também permanece. (`app/templates/colaboradores/partials/painel_situacional.html:24-74,200-224`).

Os números dos cartões no caminho filtrado são calculados sobre o recorte do servidor antes dos filtros locais. Os cartões ativos são reaplicados após a troca. (`app/colaboradores/views.py:2835-2851`, `app/colaboradores/services/situacional.py:212-237`, `app/templates/colaboradores/partials/painel_situacional.html:58-73,224`).

**BLOQUEIA 4 — total do paginador antigo sobrevive à busca nova.**

Contraexemplo: abrir com 131 pessoas e digitar um termo que encontre 60. Enquanto chegam os lotes, o paginador pode anunciar que está carregando 131.

`__psTotalServidor` é atribuído dentro da instalação única. O HTML novo contém o total correto, mas sua atribuição fica atrás de `__pfWired`. A posição `__psPage` também permanece em memória, sendo apenas ajustada ao tamanho disponível. Este é o item 5 de x_10, agora com produtor direto no campo de busca. (`app/templates/colaboradores/partials/painel_situacional.html:24-25,71-75,94,134-150,224,257`).

**BLOQUEIA 5 — segundo escritor das linhas escapa do filtro e do paginador.**

Contraexemplo: após uma busca, uma linha visível inicia atualização por live-cell. Antes da resposta, o usuário seleciona um cartão que reprova a linha. Quando o GET termina, live-cell substitui a linha inteira por HTML novo, sem `data-filtered` e sem o `display:none` aplicado anteriormente. A linha reaparece indevidamente. [nao verificado]

O produtor está em cada linha, e a troca do painel chama `LiveCell.scan()`. A substituição feita por live-cell não passa pelo listener de lotes nem reaplica o filtro. (`app/templates/colaboradores/partials/_ps_linha.html:1-4`, `app/templates/colaboradores/partials/painel_situacional.html:112-121,334`, `app/static/js/live-cell.js:34-52,65-82`).

**FILA 3 — plataforma continua com dois significados.**

Um colaborador com device ativo `apk` e token mais recente `app` pertence ao recorte HTTP `plataforma=apk`, mas é apresentado como `app`. Além disso, o formulário da busca não transporta `plataforma` HTTP, portanto uma busca sobre um recorte recebido por essa URL elimina essa restrição. Os cartões locais continuam armazenados separadamente.

(`app/colaboradores/services/situacional.py:29-44,171-185`, `app/colaboradores/views.py:3196-3207`, `app/templates/colaboradores/partials/painel_situacional.html:55,170,238-259`). Produtor normal do parâmetro HTTP `plataforma` [nao verificado].

## 4. Mesmo conjunto, ordem e lotes

**Confere sob universo e dados estáveis, para o caminho da busca digitada.** Tela e lote usam o mesmo gate operacional, o mesmo `filtrar_recorte` e ordenação `nome, pk`. A tela entrega 30 linhas e o lote fatia de 100 em 100. A query string da busca segue para cada sentinela. (`app/colaboradores/views.py:2758-2759,2814-2836,2856-2858,2886-2892,2935-2963`, `app/templates/colaboradores/partials/_ps_lote.html:11-12`).

Os testes HTTP comparam os IDs concatenados e sua ordem, incluindo os offsets 30 e 130. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:80-106`).

**FILA 4 — continuidade entre lotes ainda depende de dados mutáveis.** A busca digitada fecha a parte da praça omitida, porque envia `praca_id` inclusive vazio. Permanecem a abertura inicial sem praça explícita e a paginação por offset.

Contraexemplo: após as primeiras 30 linhas, inserir uma pessoa que ordene antes delas. O lote de offset 30 poderá repetir a antiga trigésima pessoa. Uma exclusão naquela faixa produz o salto inverso. A passagem da meia-noite também pode alterar o gate operacional. (`app/templates/colaboradores/partials/painel_situacional.html:170-172`, `app/colaboradores/views.py:2886-2892,2922-2937,2954-2956`, `app/colaboradores/queries.py:62-65`).

**FILA 5 — total lavrado ainda determina a sentinela da abertura coberta.** Com placar lavrado de 30 pessoas e uma 31ª entrando posteriormente em operação, a abertura entrega 30 linhas e nenhuma sentinela. A busca digitada utiliza o caminho vivo, inclusive quando apagada, porque o formulário envia `periodo`. (`app/colaboradores/views.py:2802-2829,2856-2859`, `app/templates/colaboradores/partials/painel_situacional.html:170,240-243`).

**FILA 6 — contador de plataforma ainda é parcial na abertura coberta.** Com 131 colaboradores APP, o cartão pode mostrar 30, pois `by_plat` é produzido pelas primeiras 30 linhas. O caminho da busca digitada calcula os contadores sobre todas as linhas encontradas. (`app/colaboradores/views.py:2689-2696,2820-2836`, `app/colaboradores/services/situacional.py:225-228`).

## 5. Termos completos e incompletos

As duas portas executam o mesmo tratamento de `q`. A regra de admissibilidade usa as funções do próprio juiz de busca. (`app/colaboradores/views.py:2739,2925`, `app/colaboradores/services/situacional.py:18-26`).

| Termo | Resultado nas duas portas |
|---|---|
| Vazio ou somente espaços | Universo sem restrição de busca. |
| `a`, `da`, `de`, `!` | Universo sem restrição de busca. |
| `col204` | Somente PK 204, se pertencer ao universo operacional. |
| `9` | Busca pela matrícula contendo 9. |
| `da 9` | O dígito ativa a busca, mas a matrícula é comparada com o termo inteiro. Resultado vazio para matrículas numéricas. |
| `da 12` | Procura a palavra `12` no nome ou o termo inteiro na matrícula. |
| CPF mascarado incompleto | Busca pelos fragmentos como palavras do nome ou pelo termo inteiro na matrícula. |
| CPF com 11 dígitos | Igualdade pelo CPF cru ou mascarado. |

(`app/core/busca.py:48-76,129-149`, `app/colaboradores/models.py:302,319`, `app/colaboradores/services/situacional.py:24-26`).

O CPF incompleto, portanto, pode resultar em zero pessoas até o CPF completo ser digitado. Isso decorre da regra do juiz. O limite de 20 resultados do formatador `_colab` não se aplica ao painel. (`app/core/busca.py:133-156`).

**FILA 7 — permanece a conversão insegura dos IDs.** `praca_id=²` passa em `isdigit()` e falha em `int()`. A tela consegue gravar o valor antes da falha. Um GET posterior sem praça explícita volta a recuperá-lo. O select normal somente oferece identificadores válidos. (`app/colaboradores/views.py:2733-2744`, `app/colaboradores/services/situacional.py:20-23`, `app/templates/colaboradores/partials/painel_situacional.html:245-256`).

## 6. Volta e tecla Enter

Para a volta por formulário com `contexto_volta`, a cadeia transporta corretamente a **busca já aplicada pelo servidor**: [nao verificado]

- O partial publica `f_q` em `data-volta-filtros`.
- `_posicao_volta` copia esse recorte para `_filtros_painel_volta`.
- O destino de volta incorpora os filtros na URL.
- O dashboard os usa para abrir o painel. Nos modais, são anexados ao GET pelo `htmx:configRequest`.

(`app/templates/colaboradores/partials/painel_situacional.html:2`, `app/templates/core/_posicao_volta.html:67-77,98-109`, `app/core/respostas.py:97-114`, `app/templates/core/dashboard2.html:19-21`).

Durante uma resposta pendente, o campo pode conter `silva jose` e `data-volta-filtros` ainda conter `silva`. Uma ação nesse intervalo transportará o recorte das linhas anteriores. (`app/templates/colaboradores/partials/painel_situacional.html:181-190`, `app/templates/core/_posicao_volta.html:77`).

**BLOQUEIA 6 — Enter submete a busca à página hospedeira.**

O formulário possui `method="get"`, sem `action` e sem interceptação de submit. Com Enter no campo de busca, a submissão nativa leva `q` à URL da página inteira.

Em Vínculos e na Central de Chamados, esse parâmetro possui leitores próprios. O termo digitado para o situacional passa a filtrar a tela hospedeira. No dashboard, o mecanismo de abertura procura `_filtros_painel_volta`, deixando de receber o termo enviado como `q`.

(`app/templates/colaboradores/partials/painel_situacional.html:238-259`, `app/colaboradores/views.py:38-52`, `app/chamados/views.py:761-769`, `app/templates/core/dashboard2.html:19-20`).

**BLOQUEIA 7 — a volta por outras portas perde a busca recém-criada.**

Contraexemplo: buscar `silva`, abrir uma linha com disputa, clicar em **abrir chamado** no diagnóstico e depois usar Voltar. O link do diagnóstico monta o envelope a partir da página pai e dos filtros do calendário. Esses filtros não incluem a busca situacional, e o clique no link não passa pela captura de formulário de `_posicao_volta`.

(`app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-13`, `app/core/templatetags/nav_extras.py:60-87,90-107`, `app/colaboradores/services/calendario.py:956-967`, `app/templates/core/_posicao_volta.html:98-109`).

A regularização também possui caminho de volta próprio. Seu formulário não transporta `contexto_volta`, e o sucesso redireciona diretamente ao partial situacional, sem `q`. Nessa abertura direta, falta a casca que carrega HTMX, deixando indisponível o carregamento progressivo dos lotes. (`app/templates/colaboradores/partials/_form_regularizar.html:2-26`, `app/colaboradores/views.py:3146,2852`, `app/templates/base.html:19`, `app/templates/colaboradores/partials/painel_situacional.html:1,313`).

## 7. Pedidos e consultas

Para uma busca estabilizada, com `N` resultados e HTMX disponível:

| Pedidos | Quantidade |
|---|---:|
| Tela situacional | 1 |
| Disponibilidade | 1 |
| Pendências de disputa | 1 |
| Lotes | `ceil(max(N − 30, 0) / 100)` |

Exemplo com 131 resultados: **cinco pedidos**, sendo três pedidos de tela/abas e dois lotes. (`app/templates/colaboradores/partials/painel_situacional.html:163-198,313,326,330`, `app/colaboradores/views.py:2815,2914,2958-2963`).

Cada pausa superior a 250 ms pode produzir novo GET principal. O `onchange` do formulário também pode provocar outro pedido quando o campo perde o foco. (`app/templates/colaboradores/partials/painel_situacional.html:161-198,238,257`).

Quanto ao SQL:

- A subquery do juiz integra o queryset principal e não demanda uma consulta independente. (`app/colaboradores/services/situacional.py:24-25`).
- A montagem normal de um recorte não vazio possui uma leitura dos colaboradores, oito leituras auxiliares explícitas e quatro cargas de turno, podendo haver carga suplementar de vínculos. (`app/colaboradores/services/situacional.py:95-168`, `app/ponto/turnos.py:2406-2444`, `app/escala/alimentacao.py:150-161`).
- Isso representa 13 consultas explícitas da montagem no caso comum. Na tela, acrescentam-se preferência, empresas e praças. No lote sem plataforma HTTP, acrescenta-se `count()`. (`app/colaboradores/views.py:2733-2737,2846,2880,2954-2956`, `app/colaboradores/queries.py:78-94`).
- O total SQL efetivamente executado por requisição, incluindo autorização, middleware e demais chamadas, permanece [nao verificado].

**FILA 8 — busca repete trabalho de abas sem relação com o termo.**

Mesmo uma matrícula que retorna uma única pessoa causa novas consultas de disponibilidade e pendências de disputa. Ambas são recarregadas por `hx-trigger="load"`, ainda que suas abas estejam ocultas e nenhuma receba `q`. (`app/templates/colaboradores/partials/painel_situacional.html:324-330`, `app/colaboradores/views.py:2980-3025,3154-3159`).

Na abertura inicial sem busca, a pr3 não acrescenta GET nem consulta obrigatória do juiz. Ao limpar uma busca, o `periodo` explícito mantém a tela no caminho de montagem viva. (`app/colaboradores/services/situacional.py:24`, `app/colaboradores/views.py:2802-2808`, `app/templates/colaboradores/partials/painel_situacional.html:170,240-243`).

## 8. RED, mutantes e mordida

O dado fornecido registra controle com 86 testes verdes, RED com 11 falhas, todos os cinco mutantes mortos e volta com 20.982 testes verdes e Ruff zero. (`x_4_placar.txt:1-7`, `x_5_volta.txt:1`). [nao verificado]

| Execução | Conferência |
|---|---|
| RED | As falhas de busca visível, corrida e termos curtos são compatíveis com a base anterior. (`x_4_placar.txt:2`). |
| M1 | As falhas são compatíveis com retirar `name="q"`, perdendo os recortes e a restauração do foco. (`x_4_placar.txt:3`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:218-224`). |
| M2 | As falhas são compatíveis com restaurar a comparação literal por `data-nome`. (`x_4_placar.txt:4`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:218-219`). |
| M3 | As duas falhas de corrida são compatíveis com deixar de preservar a segunda digitação. (`x_4_placar.txt:5`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:109-112,235-236`). |
| M4 | As três falhas são compatíveis com voltar a filtrar `da`, `a` e `de`. (`x_4_placar.txt:6`, `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:119-124`). |
| M5 | O placar mostra falhas dos smokes, sem registrar falha do contrato de juízes indicada pelo construtor. (`x_4_placar.txt:7`, `app/core/tests/test_contract_juiz_tela.py:34-38`). |

Os diffs individuais dos mutantes e as asserções que efetivamente falharam [nao verificado]. A morte de M5 pelo motivo declarado para D5 permanece [nao verificado].

**FILA 9 — selos ainda permitem regressões concretas.**

- Remover o cancelamento ou a comparação entre números de pedidos pode sobreviver à corrida existente. O teste libera a primeira resposta e exige sua entrega antes da segunda. (`app/core/tests/test_smoke_clique_painel_situacional_busca.py:101-119`).
- Um lote que erre exclusivamente na busca de CPF passa pelo teste HTTP de CPF. O caso possui uma pessoa e não solicita lote. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:89-97,108-111`).
- O total do paginador é verificado no texto do HTML, permitindo que seu valor em `window` permaneça errado. (`app/colaboradores/tests/test_lote_situacional_mesm

[truncado em 20000 de 23790 caracteres]

## 20/12 08:06 · sessao 89f2a7549492 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: rodar sonda | onde: app/escala/services/cadastro_realidade.py:287, app/colaboradores/services/ficha.py:159

## 1. Sonda — O261-E-F5C (3) e (5b)

Os dois achados estruturais permanecem. O alcance em produção está [nao verificado]. `cadastro_realidade.py:287,1040`, `ficha.py:159-160`, `chamados/juizes.py:1894-1910`.

A janela do item 3 foi escolhida em 90 dias, conforme o molde. O item 5b percorre todos os chamados vivos. Script entregue sem execução [nao verificado].

```python
# SOMBRA — transacoes somente leitura
import datetime as dt
import builtins
import sys
from collections import defaultdict
from functools import lru_cache
from itertools import groupby
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from escala.models import CelulaDia
from escala.services import cadastro_realidade as cr
from colaboradores.models import Colaborador
from colaboradores.services.ficha import ficha_do_colab
from chamados.models import ChamadoColaborador
from chamados.services.painel import qs_vivos
from chamados.services import verbos
from chamados.juizes import dia_do_fato, fio_pelos_verbos
from ponto.services.fechamento import competencia_do_fato
from folha.export import competencia_entregue

exportada = lru_cache(maxsize=None)(competencia_entregue)

def somar(g, col, dia, tipo='total'):
    mes, ano = competencia_do_fato(col, dia)
    par = (col.pk, dia, bool(exportada(col.empresa_id, mes, ano)))
    g[ano, mes, 'total'].add(par)
    if tipo != 'total':
        g[ano, mes, tipo].add(par)

def numeros(pares):
    return len({p[0] for p in pares}), len({p[1] for p in pares}), len(pares)

def mostrar(g):
    if not g:
        print('divergencias', 0)
    for chave, pares in sorted(g.items()):
        print(chave, 'colabs/dias/pares', numeros(pares),
              'exportada', numeros({p for p in pares if p[2]}))

# 3 — cadastro_realidade.py:270-327,1040
# Injeta o relogio somente no import local da funcao real.
def jornada_em(dia):
    class DataJulgada(dt.date):
        @classmethod
        def today(cls):
            return dia

    original = builtins.__import__

    def importar(nome, globals=None, locals=None, fromlist=(), level=0):
        if nome == 'datetime' and globals is cr.__dict__:
            return SimpleNamespace(date=DataJulgada)
        return original(nome, globals, locals, fromlist, level)

    with patch.object(builtins, '__import__', importar):
        return cr._jornada_que_mente()

def item3():
    g = defaultdict(set)
    civil = dt.date.today()
    hoje = timezone.localdate()
    base = jornada_em(civil)
    qs = (CelulaDia.objects.filter(
        trabalha=True, data__range=(hoje-dt.timedelta(days=89), hoje))
        .order_by('data', 'colaborador_id')
        .values_list('data', 'colaborador_id'))

    for dia, linhas in groupby(qs.iterator(chunk_size=2000),
                               key=lambda p: p[0]):
        ids = {p[1] for p in linhas}
        if dia == civil:
            continue
        julgado = jornada_em(dia)
        mudou = {cid for cid in ids if base.get(cid) != julgado.get(cid)}
        for col in (Colaborador.objects.filter(pk__in=mudou)
                    .select_related('empresa').iterator(chunk_size=500)):
            presenca = (col.pk in base) != (col.pk in julgado)
            somar(g, col, dia, 'presenca' if presenca else 'detalhe')
    mostrar(g)

# 5b — ficha.py:154-163,246; chamados/juizes.py:1894-1910
def item5b():
    g, sem_dia = defaultdict(set), []
    examinados = residuais = 0
    original = verbos.particionar_verbos
    partes = []

    def capturar(*args, **kwargs):
        p = original(*args, **kwargs)
        if sys._getframe(1).f_code is ficha_do_colab.__code__:
            partes.append(p['mapa'])
        return p

    cols = Colaborador.objects.filter(
        pk__in=qs_vivos().order_by().values('colaborador_id')
    ).select_related('empresa').order_by('pk')

    for col in cols.iterator(chunk_size=500):
        partes.clear()
        with patch.object(verbos, 'particionar_verbos', capturar):
            f = ficha_do_colab(col, com_contato=False,
                               com_horas=False, com_proposta=False)
        mapa, = partes
        diferentes = set()
        for i in f['pendencias']['chamados']:
            examinados += 1
            a = {'colaborador': 'colab', 'admin': 'admin'}.get(i['dono'])
            fio = fio_pelos_verbos({i['ref']: mapa.get(i['ref'])})
            b = {'colab': 'colab', 'admin': 'admin'}.get(fio)
            residuais += int(a is None and b is None)
            if a != b:
                diferentes.add(i['ref'])

        for ch in (ChamadoColaborador.objects.filter(pk__in=diferentes)
                   .iterator(chunk_size=500)):
            dia = dia_do_fato(ch, fortes=True)
            if dia is None:
                sem_dia.append(col.pk)
            else:
                somar(g, col, dia)

    mostrar(g)
    print('examinados', examinados, 'residuais', residuais)
    print('sem_dia', len(sem_dia), 'colabs', len(set(sem_dia)))

def bloco(nome, fn):
    try:
        with transaction.atomic():
            with connection.cursor() as c:
                c.execute("SET TRANSACTION ISOLATION LEVEL "
                          "REPEATABLE READ, READ ONLY")
                c.execute("SET LOCAL statement_timeout = '30s'")
            exportada.cache_clear()
            fn()
        print(nome, 'completa 1')
    except Exception as e:
        tb = e.__traceback__
        while tb.tb_next:
            tb = tb.tb_next
        print(nome, type(e).__name__,
              tb.tb_frame.f_code.co_filename, tb.tb_lineno)

bloco('3', item3)
bloco('5b', item5b)
print('FIM')
```

A competência é a do fato, pela autoridade de `app/ponto/services/fechamento.py:1991`. A exportação é consultada pelo K6, `app/folha/export.py:668-705`.

## 2. O que a conta não vê

- C2 é uma assinatura agregada. Os dias contados são datas de julgamento simuladas. `app/escala/services/cadastro_realidade.py:317-327`.
- A lista datada dependente da lavra fica [nao medido]. `dias_na_lista` exclui C2 por ausência de data. `app/escala/services/cadastro_realidade.py:1365-1387`.
- No 5b, a equivalência dos estados residuais da ficha com o fio `chamado` fica [nao verificado]. `ficha.py:159-160`, `chamados/juizes.py:1900-1910`.
- Divergências sem dia forte ficam sem competência. `app/chamados/juizes.py:90-100`.
- Valor financeiro, consultas históricas efetivas e evidência em arquivos de produção [nao medido].

## 3. Corte proposto

| Medida | Destino |
|---|---|
| ≥ 1 divergência C2 de presença ou detalhe | Obra temporal |
| ≥ 1 divergência de dono acionável no 5b | Obra de autoridade única |
| 0 divergências, bloco completo | Aviso estrutural registrado |
| C2 confirmado com relógio correto | Cadastro, lista do admin |
| ≥ 1 divergência em exportada | Aviso prioritário ao DP. Lista ao DP mediante efeito confirmado. |

Os limiares são propostos [nao verificado], fundamentados em L-002 e L-099. `app/docs/LEIS.md:60,124`.

**Arquivos da cura:**

- **3:** `app/escala/services/cadastro_realidade.py:270,287,1040` — receber e propagar a data de julgamento.
- **5b:** `app/colaboradores/services/ficha.py:159-160` — ler a autoridade de `app/chamados/juizes.py:1894-1910`.
- Teste de regressão para cada item, arquivo exato [nao verificado]. [nao verificado]

**Resultado de produção:** colaboradores, dias, competências exportadas e divergências [nao verificado].

## 20/12 08:06 · sessao 21714ce9a2b4 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda na sombra e colher casos reais | onde: app/ponto/services/fechamento.py:2019-2031,2069-2081

## 1. Sonda PREVISTO-FILA-DO-OPUS

**Impacto em produção [nao medido].** Os dois mensais mencionados no aval pertencem ao defeito já tratado pelos invalidadores. O saldo dos itens (1) e (2) permanece condicionado a caso real medido. `app/docs/CORTES.md:803`

O script consulta os juízes reais de competência, entrega, guarda, tranca e prontidão. As coincidências temporais do item (1) são candidatas à investigação de concorrência. `app/ponto/services/fechamento.py:1835,1932,1962,2025-2031`, `app/folha/export.py:668,1201,1271-1277`

```python
# SOMBRA — leitura de fechamento_lido e prontidao.
import datetime as dt
import traceback
from copy import copy
from collections import defaultdict
from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from core.models import LogAuditoria
from colaboradores.models import HistoricoVinculo
from ponto.models import FechamentoMensal, PeriodoFechado
from ponto.services.fechamento import (
    empresas_com_competencia_guardada, competencias_do_fato,
    periodo_trancado, fechamento_lido,
)
from folha.models import ExportacaoDominio
from folha.export import (
    competencia_entregue, janela_competencia,
    grade_do_fechamento, prontidao,
)

def dia(t):
    return timezone.localtime(t).date()

def sondar(bloco):
    conta = defaultdict(set)
    cache = {}
    qs = FechamentoMensal.objects.select_related(
        'colaborador__empresa').order_by()
    if bloco in (1, 3):
        qs = qs.filter(Q(previsto_em__isnull=False) |
                       Q(derivado_em__isnull=False))

    for f in qs.iterator(chunk_size=200):
        c = f.colaborador
        m, a, e = f.mes, f.ano, c.empresa_id
        if not e:
            continue
        k = (e, m, a)
        if k not in cache:
            cache[k] = (
                competencia_entregue(e, m, a, registro=True),
                bool(empresas_com_competencia_guardada(
                    m, a, empresa_id=e)),
                bool(periodo_trancado(e, m, a)),
                ExportacaoDominio.objects.filter(
                    empresa_id=e, mes=m, ano=a
                ).order_by('gerado_em', 'pk').values_list(
                    'gerado_em', flat=True).first(),
            )
        txt, guarda, tranca, primeira = cache[k]

        def marcar(rotulo, dias=None):
            if dias is None:
                ini, fim = janela_competencia(c.empresa, m, a)
                if (m, a) not in competencias_do_fato(c, ini, fim):
                    raise ValueError('janela')
                dias = (ini + dt.timedelta(days=i)
                        for i in range((fim-ini).days + 1))
            chave = (rotulo, a, m, int(bool(txt)),
                     int(guarda), int(tranca))
            conta[chave].update((c.pk, d) for d in dias)

        # (1) Coincidencias de atos registrados.
        # fechamento.py:2019-2031; export.py:599-618
        if bloco == 1:
            edicoes = {
                dia(t) for t in LogAuditoria.objects.filter(
                    Q(modelo='FechamentoMensal', objeto_id=f.pk) |
                    Q(modelo='Colaborador', objeto_id=c.pk),
                    acao='editar'
                ).values_list('criado_em', flat=True)
                .iterator(chunk_size=500)
            }
            if primeira and dia(primeira) in edicoes:
                marcar('1_edicao_primeiro_TXT', [dia(primeira)])
            transferencias = {
                dia(t) for t in HistoricoVinculo.objects.filter(
                    colaborador_id=c.pk, motivo='transferencia'
                ).values_list('criado_em', flat=True)
                .iterator(chunk_size=500)
            }
            if edicoes & transferencias:
                marcar('1_edicao_transferencia',
                       edicoes & transferencias)

        # (2) Atos posteriores ao TXT vigente.
        # fechamento.py:1633-1687,1803-1823; views.py:1479,1571
        elif bloco == 2 and txt:
            if f.aprovado_em and f.aprovado_em > txt.gerado_em:
                marcar('2_aprovacao_candidata')
            if LogAuditoria.objects.filter(
                modelo='FechamentoMensal', objeto_id=f.pk,
                acao='reabrir_fech_colab',
                criado_em__gt=txt.gerado_em
            ).exists():
                marcar('2_reabertura_colab')
            periodos = PeriodoFechado.objects.filter(
                empresa_id=e, mes=m, ano=a
            ).values_list('pk', flat=True)
            if LogAuditoria.objects.filter(
                modelo='PeriodoFechado', objeto_id__in=periodos,
                acao='editar', criado_em__gt=txt.gerado_em,
                valor_antes__status='fechado',
                valor_depois__status='aberto'
            ).exists():
                marcar('2_reabertura_periodo_alcance')

        # (3) Competencias com historia de guarda (LEIS.md:161).
        # export.py:1221-1277
        elif (bloco == 3 and (m, a) in ((9, 2026), (10, 2026))
              and primeira and not guarda):
            vivo = fechamento_lido(c, m, a)
            if vivo is None:
                marcar('3_sem_leitura')
                continue
            campos = ('minutos_previstos', 'dias_previstos')
            previsto = f.previsto_em and any(
                getattr(f, x) != getattr(vivo, x) for x in campos)
            derivado = f.derivado_em and any(
                getattr(f, x) != getattr(vivo, x)
                for x in campos + ('minutos_realizados',
                                    'minutos_abonados'))
            livre = copy(f)
            livre.previsto_em = None
            pront = f.previsto_em and prontidao(f) != prontidao(livre)
            if previsto or derivado or pront:
                dias = [d['data'] for d in
                        grade_do_fechamento(f)['dias']]
                if previsto:
                    marcar('3_previsto_diverge', dias)
                if derivado:
                    marcar('3_derivado_diverge', dias)
                if pront:
                    marcar('3_prontidao_diverge', dias)

    for chave, pares in sorted(conta.items()):
        print(chave, 'colabs', len({c for c, d in pares}),
              'dias', len({d for c, d in pares}),
              'colab_dias', len(pares))
    print('bloco', bloco, 'baldes', len(conta), 'completa 1')

for bloco in (1, 2, 3):
    try:
        with transaction.atomic():
            with connection.cursor() as cur:
                cur.execute('SET TRANSACTION READ ONLY')
                cur.execute("SET LOCAL statement_timeout = '30s'")
            sondar(bloco)
    except Exception as exc:
        t = traceback.extract_tb(exc.__traceback__)[-1]
        print('bloco', bloco, type(exc).__name__,
              t.filename, t.lineno)
print('FIM')
```

A chave da saída contém rótulo, ano, mês, exportada, guardada e trancada, respectivamente. O item (1) conta dias dos atos registrados. Os itens (2) e (3) contam dias da janela ou grade alcançada. A execução do script permanece [nao verificado].

## 2. O que a conta não vê

- Ordem efetiva das transações concorrentes, empresa anterior e sobreposição dos commits. [nao medido] [nao verificado]
- Aprovação automática durante a exportação, indistinguível pelo carimbo isolado. `app/ponto/services/fechamento.py:1633-1643`
- Colaboradores efetivamente aprovados no instante da reabertura coletiva. [nao medido]
- Dia exato da divergência mensal e prova de que ela nasceu na saída da guarda. [nao medido]
- DIFF histórico, conteúdo dos TXT, reversões e arquivos de `/app/media` e `/app/logs`. [nao medido]

## 3. Corte

| Resultado confirmado | Destino |
|---|---|
| Zero casos reais | Manter registrado, sem construtor. `app/docs/CORTES.md:803` |
| 1–9 colaboradores, nenhuma exportada errada | Aviso ou lista ao DP. `app/docs/CORTES.md:744,799-800` |
| Erro comprovadamente cadastral | Cadastro. Limite numérico específico [nao verificado]. |
| ≥10 colaboradores ou alguma exportada errada | Submeter à entrada de obra com impacto medido. `app/docs/CORTES.md:744,803` |

**Arquivos prováveis da cura:**

| Item | Arquivos |
|---|---|
| (1) Concorrência | `app/ponto/services/fechamento.py:2019-2081`, `app/folha/export.py:599-618`, `app/colaboradores/views.py:1491-1517` e teste. |
| (2) Atos em guardada | `app/ponto/services/fechamento.py:1633-1687,1803-1823`, `app/ponto/views.py:1459-1573` e teste. |
| (3) Saída da guarda | `app/ponto/services/fechamento.py:37-44,2027-2031`, `app/folha/export.py:1221-1277`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:158-173`. |

A decisão de construir permanece pendente da medição. `app/docs/CORTES.md:803`

## 20/12 08:05 · sessao 490ecca25363 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda HJ-068 | onde: app/chamados/services/fio.py:448-470

## 1. Sonda HJ-068

Os três itens têm evidência no código. A quantidade de colaboradores atingidos em produção permanece [nao verificado]. `app/chamados/services/fio.py:448-470`, `app/chamados/views.py:929-932,983`, `app/templates/chamados/partials/modal_fio.html:69-76`

A sonda utiliza o juiz da fila, a partição por verbo, o dia do fato e a autoridade da exportação vigente. `app/chamados/services/painel.py:158-190`, `app/chamados/services/verbos.py:30-62`, `app/chamados/juizes.py:177-237`, `app/folha/export.py:668-707`

```python
# SOMBRA — HJ-068, itens 2.1, 2.2 e 2.3
from collections import defaultdict
from functools import lru_cache
import traceback

try:
    from django.utils import timezone
    from django.db import connection, transaction
    from colaboradores.models import Colaborador
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.motor import ENCERRADOS
    from chamados.services.fio import montar_chamados_fio
    from chamados.services.painel import qs_na_fila, qs_vivos
    from chamados.services.verbos import particionar_verbos
    from chamados.juizes import dias_do_fato
    from ponto.janelas import janela_atual
    from folha.export import competencia_entregue

    exportada = lru_cache(None)(competencia_entregue)
    dados = defaultdict(set)
    agora = timezone.now()
    tags = ('2.1', '2.2', '2.3_lista', '2.3_acionaveis',
            '2.3_parcial', 'divergencia_juizes')

    with transaction.atomic():
        with connection.cursor() as c:
            c.execute("SET TRANSACTION READ ONLY")
            c.execute("SET LOCAL statement_timeout = '30s'")

        universo = ChamadoColaborador.objects.order_by()
        cols = Colaborador.objects.filter(
            pk__in=universo.values('colaborador_id')
        ).select_related('empresa').order_by('pk')

        for col in cols.iterator(chunk_size=100):
            base = universo.filter(colaborador=col)
            fio = montar_chamados_fio(col, so_janela=False)
            ids = {ch.pk for ch in fio}
            fila = set(qs_na_fila(_base=base, agora=agora)
                       .values_list('pk', flat=True).iterator(chunk_size=500))
            mapa = particionar_verbos(qs_vivos(_base=base), agora=agora)['mapa']
            verbos = {pk for pk, v in mapa.items()
                      if v in ('validar', 'cobrar', 'decidir')}
            casos = {
                '2.1': ids - fila,
                '2.2': {ch.pk for ch in fio if ch.status_local in ENCERRADOS},
                '2.3_lista': ids ^ fila if len(ids) != len(fila) else set(),
                '2.3_acionaveis': fila - ids,
                '2.3_parcial': fila,
                'divergencia_juizes': fila ^ verbos,
            }
            afetados = set().union(*casos.values())
            dias = dias_do_fato(base.filter(pk__in=afetados)
                               .iterator(chunk_size=500))

            for item, pks in casos.items():
                for pk in pks:
                    dia = dias.get(pk)
                    comp, exp = 'sem_dia', '[nao medido]'
                    if dia:
                        _, fim = janela_atual(dia, col.empresa)
                        comp = fim.strftime('%Y-%m')
                        exp = int(exportada(col.empresa_id, fim.month, fim.year))
                    dados[item, comp, exp].add((col.pk, pk, dia))

    for item in tags:
        total = set()
        for (tag, comp, exp), linhas in sorted(
                dados.items(), key=lambda x: str(x[0])):
            if tag != item:
                continue
            total.update(linhas)
            print(item, comp, 'exportada', exp,
                  'chamados', len(linhas),
                  'colabs', len({c for c, _, d in linhas}),
                  'dias', len({d for c, _, d in linhas if d}),
                  'colab_dia', len({(c, d) for c, _, d in linhas if d}))
        print(item, 'colabs_total', len({c for c, _, d in total}),
              'colab_dia_total', len({(c, d) for c, _, d in total if d}))
    print('HJ-068 completa 1')

except Exception as e:
    t = traceback.extract_tb(e.__traceback__)[-1]
    print('HJ-068', type(e).__name__, t.filename, t.lineno)
```

A composição dispensa `com_explicacao=True`, pois esse parâmetro acrescenta explicações aos cartões e preserva o universo de IDs. `app/chamados/services/fio.py:448-470,543-567,675-680`

`2.3_parcial` mede a exposição potencial à ausência do contador após renderização parcial. `app/chamados/services/fio.py:724-753`, `app/templates/chamados/partials/modal_fio.html:15-20`

## 2. O que a conta não vê

- Aberturas reais do modal e atos omitidos pelo administrador. [nao medido]
- Evidências em mídia e logs. [nao medido]
- Prejuízo financeiro ou necessidade efetiva de ajuste pelo DP. [nao verificado]
- Competência dos chamados sem dia do fato. `app/chamados/juizes.py:237`
- Empresa histórica de eventuais colaboradores transferidos. [nao verificado]

## 3. Corte proposto

| Saída | Número |
|---|---|
| Obra | ≥1 colaborador atingido por 2.1, 2.2 ou 2.3. Fila 2, somente tela. `app/docs/BACKLOG.md:3451` |
| Aviso | ≥1 chamado afetado sem dia do fato ou em competência exportada. Corte proposto [nao verificado]. |
| Cadastro | ≥1 causa cadastral comprovada. [nao verificado] |
| Lista ao DP | ≥1 caso com necessidade comprovada de ato ou ajuste. [nao verificado] |

**Cura estimada em três arquivos**, derivando lista e contador da mesma autoridade, conforme L-002. `app/docs/LEIS.md:60`

- `app/chamados/services/fio.py:448`
- `app/chamados/views.py:929`
- `app/templates/chamados/partials/modal_fio.html:69`

**Sonda entregue, execução em produção pendente.** [nao verificado]

## 20/12 08:04 · sessao 375005404aee · BUG-ORFAO-COM-PAR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 10 | proximo: corrigir a perda da evidência na agregação e serializar a retratação com a entrega da competência | onde: app/chamados/reconciliador.py:1880

## Achados bloqueantes

### B1 — BLOQUEIA. A agregação pode apagar a evidência necessária à retratação concorrente

A or7 espera a trava da emissão, mas a evidência utilizada para retratar pertence ao contexto agregado da disputa. Outra emissão pode substituí-la antes dessa leitura. `app/chamados/services/disputa_emissao.py:609`, `app/chamados/reconciliador.py:1880`.

Contraexemplo concreto:

1. Uma disputa aberta originalmente por `gps_mock` agrega duas perguntas `orfao_14h`, relativas a entradas abertas A e B, em dias diferentes. O contexto contém os dois PKs. `app/chamados/services/disputa_emissao.py:595-620`, `:814`.
2. Uma requisição concorrente detecta A e B, grava outra batida e fica suspensa antes da emissão. `app/api/views.py:440`, `:659`, `:758`.
3. A saída que fecha A é gravada e commitada. Seu callback ainda aguarda execução. `app/ponto/registro_batida.py:223`, `app/chamados/reconciliador.py:1973`.
4. A primeira requisição adquire a trava, relê o histórico, elimina A da lista e agrega o contexto contendo somente B. `app/chamados/services/disputa_emissao.py:758-778`, `:609`.
5. O callback da saída adquire a trava e encontra somente B, que permanece aberta. A pergunta sobre A perde sua testemunha. O retorno antecipado impede a retratação. `app/chamados/reconciliador.py:1880-1894`.

Sem célula, sem chamado histórico correspondente e com pai de `gps_mock`, há caminho para A continuar viva. O C6 conserva a pergunta sem carimbo, a reemissão exige protesto da célula e o catálogo de premissas não contempla esse pai. `app/chamados/juizes.py:1677`, `app/chamados/reconciliador.py:1086-1091`, `app/chamados/catalogo/premissa.py:57-78`.

A mesma perda pode ocorrer sem concorrência entre conexões quando a batida e uma emissão posterior pertencem ao mesmo atomic externo.

**A cura da corrida exige preservar a associação entre pergunta e evidência até a retratação.** A espera pela trava, isoladamente, não preserva essa associação. `app/chamados/reconciliador.py:1880-1901`.

Ocorrência desse entrelaçamento na frota [nao verificado].

### B2 — BLOQUEIA. A retratação nova pode atravessar a entrega da competência

O callback adquire Colaborador. A cerca consulta K6, mas essa consulta não adquire Empresa. A exportação possui sua própria trava de Empresa. `app/chamados/reconciliador.py:1963`, `app/chamados/services/fio.py:1711-1737`, `app/folha/export.py:599-618`.

Contraexemplo concreto:

1. Uma pergunta velha está viva, sem resposta, com entrada já fechada. O callback seleciona a pergunta para retratação. `app/chamados/reconciliador.py:1898-1918`.
2. A cerca consulta K6 e encontra competência ainda aberta. `app/chamados/services/fio.py:1733`, `app/chamados/services/vigia_fio.py:853-862`.
3. Outra transação termina a exportação dessa competência. A porta do TXT grava `ExportacaoDominio` sob Empresa. `app/folha/views.py:157`, `:294-299`, `app/folha/models.py:174-189`.
4. A primeira transação grava a retratação e a decisão sem uma nova conferência de K6. `app/chamados/models.py:4341-4347`, `:5332-5336`.

O cenário admite exportação de outros colaboradores da mesma empresa, enquanto o colaborador da pergunta permanece retido. A entrada no TXT e o carimbo de aprovação são determinados separadamente. `app/folha/views.py:208-246`.

A cerca protege contra competência **já entregue no instante da consulta**. A nova escrita não está serializada com a entrega concorrente. Alteração efetiva de valor monetário [nao verificado].

---

## 1. Escritores, leitores e unidades

| Campo ou função | Escritores e leitores | Significado |
|---|---|---|
| `pks_entradas_abertas` | Autoridade histórica consumida pelo detector, emissão, repasse e retratação. `app/ponto/utils_turno_orfao.py:9-16`, `app/chamados/services/disputa_emissao.py:285-287`, `:758-760`, `app/chamados/reconciliador.py:1892` | Conjunto de PKs das entradas dos turnos abertos. |
| `entradas_pendentes` | Detector escreve, detector de anomalias incorpora, emissor filtra, agregador persiste. Repasse, retratador e `reconciliar_grade` leem. `app/ponto/utils_turno_orfao.py:34-42`, `app/chamados/detector_anomalias.py:50`, `app/chamados/services/disputa_emissao.py:282`, `:609`, `:761-778`, `app/chamados/reconciliador.py:1880`, `app/ponto/management/commands/reconciliar_grade.py:378` | PK, dia civil, HH:MM local, horas decimais arredondadas. |
| `entrada_sem_saida` | APIs produzem. Emissor filtra. Derivador da grade e retratador leem. `app/api/views.py:646-650`, `app/api/views_core.py:635-639`, `app/chamados/services/disputa_emissao.py:64-82`, `:763-764`, `app/chamados/reconciliador.py:1882` | PK e instante ISO da entrada, hora local da tentativa. |
| `saida_sem_entrada` | APIs e triagem escrevem. Emissão considera evidência remanescente. Retratador usa como veto. `app/api/views.py:630-632`, `:737-745`, `app/api/views_core.py:619-621`, `:726-734`, `app/ponto/services/triagem_batida.py:747-756`, `app/chamados/reconciliador.py:1877-1879` | Dia do turno da saída e hora da tentativa. |
| `orfao_14h.data` | Detector, fábrica, emissão e gerador das pendências escrevem. Texto da pergunta, derivador e reconciliador da grade leem. `app/chamados/detector_anomalias.py:47-52`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/disputa_emissao.py:298-308`, `:776`, `app/chamados/catalogo/query.py:59-65`, `app/ponto/management/commands/reconciliar_grade.py:377` | Dia do turno. |
| `hora_abertura` | Detector escreve e emissão recalcula. `app/chamados/detector_anomalias.py:40-52`, `app/chamados/services/disputa_emissao.py:777` | HH:MM local da entrada selecionada. |
| `tem_bloqueio` | Detector calcula por `tem_bloqueio_turno`. Detector de anomalias consome. `app/ponto/utils_turno_orfao.py:47-48`, `app/ponto/services/triagem_batida.py:17-31`, `app/chamados/detector_anomalias.py:33` | Booleano, intervalo de 14 até menos de 96 horas, após arredondamento. |
| `regularizacao_obrigatoria` | Ambas as APIs atribuem `False` e publicam o valor. `app/api/views.py:336-359`, `app/api/views_core.py:322-345` | Booleano de compatibilidade com o app. |
| `motivos_da_emissao` | Emissor escreve em memória. Duas APIs leem para JSON e aviso. `app/chamados/services/disputa_emissao.py:823`, `app/api/views.py:763-814`, `app/api/views_core.py:752-803` | Motivos sobreviventes do ato, deduplicados na ordem da detecção. |

O fuso configurado é `America/Sao_Paulo`, com `USE_TZ=True`. A duração é calculada em horas decimais e apresentada com uma casa decimal. `app/config/settings/base.py:94-96`, `app/ponto/utils_turno_orfao.py:31-42`.

Dia civil, dia do turno e instante da tentativa possuem significados distintos. `app/escala/servico_jornada.py:496-509`, `app/api/views.py:646-650`.

## 2. Mudança de estado e efeito nas telas

O laudo anterior relata 1.705 entradas exclusivas do pareador cru, 697 exclusivas da autoridade histórica e 43 perguntas em 26 pessoas. A lista individual e as respectivas idades estão [nao verificado].

Pelo predicado do código:

- `True → False` quando desaparece a última entrada na faixa de 14 a menos de 96 horas.
- `False → True` quando passa a existir entrada nessa faixa.
- Uma entrada de 100 horas pode mudar de pertencimento ao conjunto sem mudar o booleano.

`app/ponto/utils_turno_orfao.py:32-48`, `app/ponto/services/triagem_batida.py:25-31`.

No `/me/`, os dois campos devolvidos continuam sendo `regularizacao_obrigatoria=False` e `entradas_pendentes=[]`. O efeito visível da emissão ou retratação chega pelo questionário e pelo badge **Responder DP**. `app/api/views.py:336-366`, `app/api/views_core.py:322-352`, `app/chamados/services/pergunta_no_app.py:133-151`.

### F1 — FILA. A triagem web conserva a derivação paralela

Contraexemplo: entrada às 19h e marca das 07h registrada como E, reconhecida pela ata como saída. A autoridade histórica fecha o turno. O pareador cru pode conservar a entrada aberta, como demonstra a fixture do teste. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:129-145`.

A API deixa de detectar a órfã. A web continua utilizando o pareador alimentado pelos marcos do vínculo de hoje e pode abrir `entrada_bloqueada_turno_aberto`, inclusive avisando o DP. `app/ponto/services/triagem_batida.py:135-204`, `app/ponto/views.py:294-333`.

Nesse ramo, a entrada segue para gravação. O caminho preexistente de confirmação de turno aberto permanece. `app/ponto/views.py:330-338`.

A alteração do detector não introduz uma barreira de batida. As recusas preexistentes de situação cadastral continuam nas duas APIs. `app/api/views.py:408-440`, `app/api/views_core.py:392-424`.

## 3. Matriz do contexto da emissão

O = `orfao_14h`, L = `entradas_pendentes`, E = `entrada_sem_saida`, S = `saida_sem_entrada`.

A matriz descreve o envelope filtrado antes da agregação, conforme `app/chamados/services/disputa_emissao.py:748-793`.

| Contexto recebido | Entrada aberta | Entrada fechada |
|---|---|---|
| Só L, PK válido | Mantém O, L, data e hora | Retira O e seu contexto. `None` se único motivo |
| Só E, PK válido | Mantém O e E. Data sai do derivador, se disponível | Retira O e E |
| L e E, mesma entrada | Mantém ambas as evidências | Retira ambas e O |
| L e E, entradas distintas | Mantém as evidências abertas | Conserva a sobrevivente. Se o alvo anterior fechou, recalcula data/hora |
| L com vários PKs | Mantém os PKs abertos | Retira os fechados e substitui o alvo quando necessário |
| L e S | Mantém O enquanto L sobreviver | Conserva O pela presença de S, retirando o contexto de L |
| Só S | Mantém o motivo recebido | A releitura de entradas não se aplica |
| L vazia, sem E ou S | Retira O | Retira O |
| L vazia e E aberta | Mantém contexto recebido | Retira E e O quando E fecha |
| Item de L sem PK | Descarta o item | Descarta o item |
| E sem a chave `entrada_id`, formato legado | Preserva pela ausência do gatilho da releitura | Também preserva |
| E com `entrada_id` inexistente | Retira E | Retira E |
| Contexto da fábrica, somente `data` | Preserva | Preserva |
| Outro motivo junto | Mantém ambos enquanto O sobreviver | Mantém somente o outro quando O perde todas as evidências |

O fallback de data de E depende da batida-origem e da grade de trabalho. `app/chamados/services/disputa_emissao.py:64-87`, `:369-391`.

### F2 — FILA. A matriz conserva combinações inconsistentes

Contraexemplo: L vazia com `data=19/10`, `hora_abertura=19:00`, e E aberta de 21/10 às 20h. O ramo de recálculo não executa e o contexto antigo permanece. `app/chamados/services/disputa_emissao.py:765-782`.

As APIs evitam produzir simultaneamente L e E ou L e S mediante a condição de ausência prévia de `orfao_14h`. Produtor atual do envelope artificial acima [nao verificado]. `app/api/views.py:627-650`, `app/api/views_core.py:616-639`.

### F3 — FILA. Data, hora e evidência agregadas podem divergir

Contraexemplo: pendências de 19/10 às 19h e 21/10 às 20h. O gerador das pendências grava `data=21/10` preservando `hora_abertura=19:00`. `app/chamados/services/disputa_emissao.py:298-308`.

Além disso, o agregador preserva chaves omitidas pelo novo envelope. Uma evidência antiga de `saida_sem_entrada` pode continuar vetando a retratação de outra ocorrência daquele dia. `app/chamados/services/disputa_emissao.py:595-620`, `app/chamados/reconciliador.py:1877-1879`.

O `reconciliar_grade` reúne tanto o dia do turno do contexto quanto o dia civil dos itens da lista. Uma entrada civil de 22/10 pertencente ao turno de 21/10 reivindica dois dias. `app/ponto/management/commands/reconciliar_grade.py:375-379`.

A perda da associação necessária à retratação concorrente constitui o B1.

## 4. Trava e concorrência

A emissão abre atomic e toma a trava do Colaborador antes da releitura. A porta utiliza `SELECT FOR NO KEY UPDATE`. A ordem das demais entidades é Colaborador → Disputa → Chamado → Pergunta. `app/chamados/services/disputa_emissao.py:707-723`, `app/chamados/models.py:3239-3308`.

O INSERT da batida de chão pode ocorrer sem essa trava. O callback novo adquire a mesma linha depois do commit da batida. `app/ponto/registro_batida.py:222-229`, `app/chamados/reconciliador.py:1960-1973`.

Se a saída for gravada entre releitura e commit da emissão, a pergunta ainda pode nascer. Depois, o callback espera o emissor e tenta retratá-la. Esse entrelaçamento é exercitado com conexões distintas e inspeção de `pg_blocking_pids`. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:448-516`.

### F7 — FILA. O aviso da pergunta transitória pode escapar antes da retratação

Contraexemplo: emissão leu A aberta, a saída A foi commitada e a emissão continua utilizando o envelope anterior. O emissor chama o push antes de devolver a disputa e antes de encerrar seu atomic. O callback posterior pode retirar a pergunta. `app/chamados/services/disputa_emissao.py:721`, `:810-824`, `:2095-2123`.

O texto enviado anuncia que a supervisão precisa regularizar a situação. A retirada posterior não tem uma operação correspondente de cancelamento desse push. `app/chamados/services/disputa_emissao.py:2108-2123`, `app/chamados/reconciliador.py:1915-1929`.

Recebimento real dessa notificação e reação visual do APK [nao verificado].

## 5. Relógio e retroatividade

A leitura vem de quatro instantes independentes:

- Detector captura `timezone.now()`.
- Emissão chama `pks_entradas_abertas` novamente.
- Gerador das pendências chama a autoridade outra vez.
- Callback captura seu instante após adquirir a trava.

`app/ponto/utils_turno_orfao.py:13-16`, `:31-32`, `app/chamados/services/disputa_emissao.py:287`, `:760`, `app/chamados/reconciliador.py:1891-1892`.

### F4 — FILA. O corte da geometria difere do corte da atribuição do dia

`pks_entradas_abertas` transmite `ate=agora`. `dias_das_batidas_identificadas` e `dia_do_turno_da_batida` recarregam a história sem esse corte. `app/ponto/utils_turno_orfao.py:16`, `app/ponto/turnos.py:3057-3061`, `:3093-3095`, `:3158-3163`.

Contraexemplos:

- Entrada de ontem às 19h, saída às 07h sincronizada às 14h. O primeiro detector acusa e a emissão posterior à gravação elimina o motivo. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:148-169`.
- Saída previamente gravada com timestamp de amanhã. O conjunto de abertas ignora essa marca até o seu instante. A atribuição de dia já pode considerá-la. `app/ponto/turnos.py:3057-3061`, `:3158-3163`.
- Se o mesmo PK continuar aberto, mas mudar de dia de turno entre as leituras, a emissão preserva a data anterior. `app/chamados/services/disputa_emissao.py:766-778`.

O dispositivo pode retroagir até 48 horas. Timestamp futuro ou mais antigo é substituído pelo instante recebido pelo servidor. `app/api/hora_do_aparelho.py:63`, `:124-153`.

A incidência concreta dessa divergência temporal na frota está [nao verificado].

## 6. Custo do histórico

### F5 — FILA. A obra introduz releituras integrais no caminho quente

`turnos_do_colab(colab, None, None, ate=agora)` carrega todas as marcas apuráveis da vida da pessoa até o corte. As células vão do primeiro dia civil menos três dias até o último mais um. A carga inclui vínculos históricos e vínculos geradores nomeados pelas células. `app/ponto/turnos.py:1848-1861`, `:3158-3214`.

Chamemos H ao custo de uma carga histórica. Em histórico não vazio, H contém pelo menos três consultas de carga: batidas, células e vínculos. Pode existir uma consulta adicional para geradoras faltantes. `app/escala/alimentacao.py:54-72`, `:146-159`, `app/ponto/turnos.py:3188-3214`.

| Caminho | Custo atribuível à alteração, por inspeção |
|---|---|
| Detector anterior | Uma consulta de batidas, mais justificativas quando existiam pendências. `x_7_delta.patch`, `app/ponto/utils_turno_orfao.py:51-59` |
| `/me/` atual | H, mais consulta dos PKs abertos e justificativas quando pertinentes. O resultado do bloqueio é descartado na montagem da resposta. `app/api/views.py:333-359`, `app/ponto/utils_turno_orfao.py:32-59` |
| Batida com órfã detectada | H do detector, busca do alvo e outra carga para resolver seu dia. `app/chamados/detector_anomalias.py:32-52` |
| Emissão | Outra H para filtrar o envelope. Se a lista persistida contiver PKs, outra H para `perguntar_entradas_pendentes`, mais uma carga por batida sobrevivente para determinar seu dia. `app/chamados/services/disputa_emissao.py:758-778`, `:282-295` |
| Callback | Atomic próprio, consulta de trava e consulta de perguntas. Com evidências, acrescenta H e, quando houver PK fechado, nova carga histórica para atribuir dias. `app/chamados/reconciliador.py:1868-1901`, `:1960-1966` |
| Repasse em lote | Uma leitura das pendências por repasse de colaborador, mais resolução dos dias sobreviventes. `app/chamados/services/pergunta_no_app.py:280-289`, `app/chamados/services/disputa_emissao.py:1475` |

Contraexemplo de custo: colaborador com anos de marcas e uma única pendência. A história inteira é carregada repetidamente, inclusive quando a consulta final deseja somente o dia de um PK. `app/ponto/turnos.py:3093-3095`, `:3158-3214`.

O total SQL real nas três operações [nao verificado]. O placar informa aprovação dos tetos existentes, cujo recorte não executa o callback novo. `x_4_placar.txt:2`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301-308`.

## 7. Entradas realmente abertas

| Caso | Verificação |
|---|---|
| Intervalo sem saída final | O teste exige a cobrança da entrada sobrevivente, com dia e hora corretos. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:238-257` |
| Dois turnos no mesmo dia | O teste mantém a segunda entrada aberta depois de fechar a primeira. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:259-273` |
| Saída retratada | Excluída do universo apurável. `app/ponto/turnos.py:3014-3025`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:275-286` |
| Vínculo trocado | O histórico segmenta por vínculo de cada dia. Perda concreta de entrada aberta [nao verificado]. `app/ponto/turnos.py:1918-1954` |
| Sem célula | A autoridade admite segmento sem vínculo e fallback do pareador. O teste de corrida também usa ausência de célula. `app/ponto/turnos.py:1908-1954`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:419-434` |
| Desligado | A emissão recusa nascimento sob a trava. `app/chamados/services/disputa_emissao.py:707-715`, `app/chamados/services/trilha_reabertura.py:8-15` |
| Virada de mês | A carga atravessa a fronteira mensal. Um caso específico de perda na virada [nao verificado]. `app/ponto/turnos.py:3158-3214` |

### F6 — FILA. Uma justificativa pendente silencia todas as entradas

Contraexemplo: uma entrada antiga, agora reconhecida pela autoridade histórica, tem justificativa pendente. Outra entrada de 19 horas continua aberta, sem justificativa. O detector produz `tem_bloqueio=True` e `tem_regularizacao_pendente=True`. O detector de anomalias suprime O inteiro. `app/ponto/utils_turno_orfao.py:48-64`, `app/chamados/detector_anomalias.py:33-36`.

A guarda é preexistente. A nova população de entradas abertas pode mudar sua incidência. Ocorrências no dado fornecido [nao verificado].

## 8. Tratamento de `None`

| Chamador | Tratamento |
|---|---|
| API principal | Testa `disputa is not None`. Lista emitida começa vazia. `app/api/views.py:749-763` |
| API gêmea | Mesmo tratamento. `app/api/views_core.py:738-752` |
| Triagem | Descarta o retorno e prossegue. `app/ponto/services/triagem_batida.py:747-766` |
| Fábrica | Só chama o gerador quando existe disputa. `app/chamados/services/fabrica_da_celula.py:174-176` |
| Comando retroativo de foto | Incrementa contador somente se recebe disputa. `app/ponto/management/commands/marcar_foto_ausente_retro.py:96-106` |
| Repasse | Tem contrato próprio, incluindo `REPASSE_RECUSADO`. `app/chamados/services/disputa_emissao.py:1475-1511` |

Os chamadores diretos encontrados suportam `None`. A distinção entre motivos da disputa agregada e motivos do ato também está implemen

[truncado em 20000 de 35409 caracteres]

## 20/12 08:04 · sessao c8c0497ce57d · REABRIR-QUESTIONARIO-DESTRUTIVO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir o contrato de deploy, a divergencia ato x coluna, a porta de correcao e o retorno da cobranca | onde: app/chamados/templatetags/chamados_tags.py:263

A volta fornecida registra 20.959 testes, zero vermelhos, zero ocorrências fora da catraca e zero erros do Ruff. Os achados abaixo decorrem da leitura da cópia. `x_5_volta.txt:1` [nao verificado]

## 1. Quando uma resposta vigente ainda sai pelo Reabrir

A retirada continua autorizada quando:

- A disputa eleita está aberta e pertence ao colaborador do chamado.
- Nenhuma pendente viva é encontrada pela leitura SQL.
- A resposta tem texto e instante na coluna, passa por `pergunta_sem_lastro_ou_viva` e pelo veto do desligamento.

Fontes: `app/chamados/services/acoes_disputa.py:114-150`, `app/chamados/juizes.py:1694-1699`, `app/chamados/juizes.py:1962-1968`, `app/chamados/services/disputa_emissao.py:1845-1855`.

A reabertura integral sem pendente viva conserva o precedente de guardar a resposta anterior como fato consultável. A retirada na presença de pendente viva contraria o aval de 20/10, situação ainda alcançável pelo **B2**, detalhado no item 10. `app/docs/BACKLOG.md:1256`, `app/docs/BACKLOG.md:3331`

## 2. Anúncio x POST

| Estado | Anúncio e resultado |
|---|---|
| Só respondidas corrigíveis | Anuncia a quantidade e exige confirmação. POST retira e fotografa. |
| Mista, com pendente viva | Anuncia zero e cobrança. POST preserva respostas e renova cobrança. |
| Só pendentes vivas | Anuncia cobrança. POST cobra. |
| Só pendentes mortas | Modal oferece Reabrir. POST avisa que nenhuma está viva. |
| Tela velha, quantidade ou disputa diferente | POST recusa a operação e pede recarga. |
| Dono desligado, ainda com resposta selecionável | Anuncia retirada. Escritor retorna zero e POST avisa que nenhuma resposta voltou. |

Fontes: `app/templates/chamados/partials/modal_fio.html:365-418`, `app/templates/chamados/detalhe_local.html:321-337`, `app/chamados/views.py:1454-1497`.

**F1 — FILA.** Uma disputa aberta contendo somente uma pendente carimbada `competencia_trancada` conserva um botão Reabrir sem ação correspondente. O POST recusa corretamente. No detalhe, a lista filtrada pelo C6 pode esconder o formulário inteiro. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:78`, `app/chamados/services/acoes_chamado.py:358-368`, `app/templates/chamados/detalhe_local.html:321`

**F2 — FILA.** O teste do desligado demonstra anúncio de uma retirada e escrita de zero. A recusa nova elimina o falso sucesso. O teste produz esse estado por atualização direta do cadastro, enquanto a porta normal de desligamento encerra perguntas e disputas. A ocorrência desse estado residual pela porta normal está [nao verificado]. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:182-192`, `app/colaboradores/services/desligamento.py:230-249`

## 3. Contagens, retorno e autoria

- **Contagem anunciada:** nasce em `respostas_que_o_reabrir_retira`, passa pela tag e pelos campos ocultos dos dois formulários. O POST recalcula sob a trava e compara com a quantidade anunciada. `app/chamados/services/acoes_disputa.py:123-150`, `app/chamados/templatetags/chamados_tags.py:251-277`, `app/chamados/views.py:1470-1477`
- **Contagem cobrada:** `recobrar_questionario` usa a lista de pendentes vivas para nota, auditoria e retorno `pendentes`. O POST calcula novamente a mesma lista e usa sua própria contagem na mensagem. O outro leitor localizado do retorno é o teste do serviço. `app/chamados/services/disputa_emissao.py:2009-2034`, `app/chamados/views.py:1483-1490`, `app/chamados/tests/test_recobrar_questionario.py:137-142`
- **Foto:** agora recebe `request.user` e o motivo da reabertura. O escritor os registra em `ato_por` e `ato_motivo`, junto com texto, instante e validação originais. O modal exibe esses campos. As regras que distinguem ressuscitação e manutenção de validação usam campos próprios. `app/chamados/views.py:1479`, `app/chamados/services/disputa_emissao.py:1872-1875`, `app/chamados/models.py:4869-4879`, `app/templates/chamados/partials/modal_fio.html:215`

**B4 — BLOQUEIA.** O retorno `push` e a trilha podem afirmar envio inexistente. Contraexemplo concreto: colaborador com disputa mista faz logout, que limpa seu token. `push_fcm_colaborador` retorna `ok=False`, mas `recobrar_questionario` atribui `enviou=True`, grava «push reenviado» e o POST informa sucesso com aviso reenviado. O defeito antecede a obra, porém o novo caminho das disputas mistas passa a alcançá-lo. `app/api/views.py:2406-2417`, `app/chamados/fcm_utils.py:101-106`, `app/chamados/services/disputa_emissao.py:2017-2034`, `app/chamados/views.py:1486-1490`

## 4. Pendente que nunca será respondida

Para uma resposta ainda sem validação, o gestor conserva **Rejeitar resposta** e, tratando-se de horário, **Corrigir**, com motivo obrigatório. Essas portas operam individualmente. `app/templates/chamados/partials/modal_fio.html:326-354`, `app/chamados/services/validacao.py:974-1033`, `app/chamados/services/acoes_disputa.py:354-473`

**B3 — BLOQUEIA.** Uma resposta validada, ainda corrigível por ausência de materialização, perdeu a porta de correção enquanto houver outra pendente viva.

Contraexemplo:

1. A emissão acrescenta uma pergunta de âncora `data_hora` a uma disputa aberta que já contém outra pergunta pendente. `app/chamados/services/disputa_emissao.py:1503-1554`
2. A supervisão valida a âncora, mas o plantio é recusado por divergência entre o dia da âncora e o instante declarado. A devolução imediata da validação está restrita às respostas de hora. A âncora pode permanecer validada e sem materialização. `app/chamados/services/validacao.py:196-204`, `app/chamados/services/validacao.py:811-849`, `app/chamados/services/materializacao.py:646-677`, `app/chamados/services/materializacao.py:1794-1807`
3. O Reabrir anterior podia devolver essa resposta pelo critério de ausência de lastro. Agora a pendente irmã impede a retirada. Rejeitar e Corrigir recusam perguntas validadas. `app/chamados/juizes.py:1694-1699`, `app/chamados/services/acoes_disputa.py:131-135`, `app/chamados/services/validacao.py:982-985`, `app/chamados/services/acoes_disputa.py:363-369`

A regressão é demonstrável pela composição dessas portas. Sua frequência no banco está [nao verificado].

## 5. Janela do deploy [nao verificado]

**B1 — BLOQUEIA. Template novo + processo antigo.** Os dois templates passaram a entregar `com_pendentes=True` à tag. A assinatura anterior, mostrada em x_1, recebia somente `context, chamado`. O template compilado contra a tag antiga rejeita o argumento desconhecido, produzindo `TemplateSyntaxError`. A janela de versões simultâneas existe pelo bind-mount. `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/detalhe_local.html:324`, `app/chamados/templatetags/chamados_tags.py:263`, `bin/deploy.sh:4-13`

Template antigo + processo novo conserva a saída numérica pelo argumento padrão e pelo filtro histórico. A quantidade segue a regra nova, embora o texto antigo continue dizendo Reabrir durante a cobrança. `app/chamados/templatetags/chamados_tags.py:252-277`

O selo existente de deploy troca o filtro `leitura_da_resposta`, mas mantém a tag atual de reabertura. Portanto, seu verde não cobre o primeiro contraexemplo. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:67-91`

## 6. RED, mutantes e testes alterados [nao verificado]

O placar registra controle verde e oito mutantes mortos. `x_4_placar.txt:1-10` [nao verificado]

| Mutante | Mordida compatível com o contrato |
|---|---|
| M1 | Preservação das respostas e recusa do anúncio antigo na disputa mista. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:132-158` |
| M2 | Pendente morta não entra na cobrança nem impede retirada. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:71-84` |
| M3 | Quantidade da nota e auditoria deve excluir mortas. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:84-95,170-180` |
| M4 | Escritor zero não pode fabricar sucesso. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:182-192` |
| M5 | Reuso da carga e teto de consultas. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:233-266`, `app/chamados/tests/test_selo_teto_modal.py:88-97` |
| M6 | Universo da disputa, incluindo pendente de outro destino. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:306-315` |
| M7 | Chamada ao juiz sem leitura composta. `app/chamados/tests/test_e4c_f5_selo_chamada.py:189-193` |
| M8 | Reconsulta da disputa já carregada, detectada pelo manager ausente. `app/folha/tests/test_os6_botao_do_dia_c2.py:329-350` |

Os patches de M1–M6 e os tracebacks não foram fornecidos. A certificação individual da causa efetiva de cada falha está [nao verificado].

M7 e M8 têm mutações fornecidas em x_2 e correspondem às duas correções de x_7. O RED tem as mesmas quatro falhas esperadas pela retirada dessas correções. `x_4_placar.txt:2,9-10`, `app/chamados/services/acoes_disputa.py:119`, `app/chamados/services/fio.py:489-492`

**Testes alterados:** [nao verificado]

- **C45:** passou de cenário sequencial a duas fixtures independentes. Conserva a prova de retirada da resposta normal e preservação da terminal pelas duas portas. A interação sequencial anterior deixou de ser coberta nesse teste. A preservação da recobrança mista está coberta pelo teste novo. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:450-464`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:132-144`
- **VoltaC3:** conserva a prova de cache por disputa e por render. Depois da reabertura, exige uma leitura de pendentes e nenhuma chamada ao seletor de corrigíveis. `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:90-125`
- **UI:** passa a testar somente respondida e depois mista, mantendo confirmação, quantidade e exigência dos textos próprios dos dois efeitos. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:412-461`

## 7. Classes de reprovação

| Classe | Verificação |
|---|---|
| Segundo juiz | A composição chama C21 e C6 existentes. `app/chamados/services/acoes_disputa.py:111-120` |
| Derivação paralela | A divergência do insumo entre SQL e memória é real. **B2**. |
| Ordem de trava | Mantida C → D → Ch antes da escrita; o escritor utiliza a trava já adquirida do dono. `app/chamados/services/acoes_disputa.py:144`, `app/chamados/services/disputa_emissao.py:1849-1855` |
| Import circular | Os novos imports recíprocos estão dentro das funções. `app/chamados/services/disputa_emissao.py:2007`, `app/chamados/services/acoes_disputa.py:438` |
| Consulta por pergunta no anúncio | Prefetch de decisões e reuso das instâncias, com teste de zero consultas no anúncio. `app/chamados/services/fio.py:284-296`, `app/chamados/models.py:5038`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:233-266` |
| Selo sem mordida | Lacuna específica do deploy identificado em B1. | [nao verificado]
| Órfão | A carga complementar serve ao anúncio e explicador, sem inserir perguntas na lista dos cartões. A obra não cria perguntas nessa operação. `app/chamados/services/fio.py:486-505`, `app/chamados/services/disputa_emissao.py:1872-1887` |

A reabertura de resposta normal sem lastro em competência entregue já é comportamento explicitamente exercitado pelo C45. Alteração indevida de dinheiro ou de exportação vigente produzida por esta obra está [nao verificado]. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:450-464`

## 8. Universo carregado pelo fio

A correção da volta 3 cobre o universo estrutural:

- A carga inicial agrupa por disputa antes de agrupar por cartão, inclusive perguntas sem cartão correspondente. `app/chamados/services/fio.py:322-349`
- A carga complementar seleciona disputas eleitas cujo universo ainda falta, incluindo a aberta preterida no próprio container. `app/chamados/services/fio.py:486-496`
- O anúncio recebe a lista inteira da disputa eleita. `app/chamados/services/fio.py:501-505`, `app/chamados/templatetags/chamados_tags.py:270-274`

Há testes HTTP para outro destino, disputa sem container e disputa preterida no container. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:306-340`

A completude da lista resolve a falta de universo. A igualdade do julgamento continua quebrada pelo B2.

## 9. Outros leitores da carga

O explicador é o leitor afetado. Para a aberta preterida, passa a receber as perguntas e relações carregadas em lote, anteriormente buscadas pelo fallback individual. Ele conserva sua ordenação por `chave_ordem_pergunta`. `app/chamados/services/fio.py:486-496,577-578`, `app/chamados/services/explicador.py:164-171`

O corpo dos cartões, a carga utilizada pela API e a disponibilidade de correção do colaborador conservam seus caminhos anteriores. A carga complementar só executa com `com_explicacao=True`. `app/chamados/services/fio.py:487-497`, `app/api/views.py:1004`, `app/chamados/models.py:2725-2729`

O custo absoluto da consulta com `pk__in` vazio antes da cura está [nao verificado]. O M8 prova que o acesso ao manager é evitado.

## 10. ATO x COLUNA

**B2 — BLOQUEIA.** Com texto preenchido, a presença do instante no ato e sua ausência na coluna, ou vice-versa, produz resultados diferentes. O ramo em memória usa o instante composto. O SQL usa o instante da coluna. `app/chamados/services/acoes_disputa.py:114-120`, `app/chamados/models.py:5150-5163`, `app/chamados/juizes.py:1745-1755,1791-1799`

Existe produtor pela porta normal:

1. Uma reabertura é registrada em T2.
2. O relógio recua para T1 e chega uma nova resposta humana. A porta grava texto e `respondida_em=T1` junto com o ato RESPOSTA. `app/chamados/services/disputa_emissao.py:1700-1740`
3. O registrador conserva o instante da RESPOSTA. A redução ordena por instante e coloca a REABERTURA T2 depois da RESPOSTA T1, zerando a resposta vigente pelo ato. `app/chamados/models.py:5064-5075,5238-5251,5332-5334`

Com a pergunta viva e sem materialização, o modal anuncia **Cobrar de novo**, quantidade zero. O POST encontra resposta corrigível pela coluna, quantidade um, e recusa o próprio formulário recém-renderizado. Nenhum dado precisa mudar entre GET e POST. `app/chamados/juizes.py:1683-1699,1962-1968`, `app/chamados/views.py:1473-1477`

Se houver outra resposta realmente vigente na mesma disputa, o detalhe, que consulta pelo SQL, pode anunciar duas retiradas e o POST efetuar ambas apesar da pendente reconhecida pelo ato. Esse é o contraexemplo ao aval de 20/10. `app/chamados/templatetags/chamados_tags.py:270-274`, `app/chamados/services/acoes_disputa.py:114-135`, `app/docs/BACKLOG.md:3331`

A direção inversa exigiria texto com coluna de instante vazia. A guarda normal recusa esse par. Produtor atual dessa direção e ocorrência efetiva das duas divergências em produção estão [nao verificado]. `app/chamados/services/fio.py:2071-2090`

## 11. Dublê da OS6

A correção cumpre o contrato para a fixture existente, na qual os identificadores de cartão e disputa coincidem. O quinto elemento passa a representar o universo já carregado, preservando as asserções de indisponibilidade da testemunha no modal e na gaveta. `app/folha/tests/test_os6_botao_do_dia_c2.py:61-71,299-326`

O teste adicional exercita a hipótese em que falta apenas o universo da preterida. Exige a identidade da disputa já carregada, as perguntas complementares, o cartão sem perguntas próprias e uma chamada ao carregador. O M8 recupera a mordida que a correção do dublê original retirou daquele cenário. `app/folha/tests/test_os6_botao_do_dia_c2.py:329-350`

A OS6 C5 usa `com_explicacao=False`. O selo de pergunta listada verifica as chamadas por AST. Ambos permanecem compatíveis com a volta 3. `app/folha/tests/test_os6_botao_do_dia_c5.py:130-134`, `app/chamados/tests/test_validar_pergunta_listada.py:83-99`

**Fecho:** quatro bloqueios, duas filas. O verde da volta não elimina os contraexemplos de deploy, correção de resposta validada, divergência ato x coluna e falso registro de envio. A presença desses casos no estoque real está [nao verificado]. [nao verificado]

## 20/12 07:56 · sessao b4fafb04c59d · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: RED de contagem e paridade da leitura de destinos ocupados | onde: app/chamados/services/disputa_emissao.py:230

## 1. Onde estão as consultas

Os maiores sítios de x_1, por cadeia de chamada:

| Cadeia | Consultas | Repetidas |
|---|---:|---:|
| Órfãs → reatar → derivar → `exists` (`disputa_emissao.py:232`) | 7.851 | 6.277 |
| Órfãs → reatar → derivar → dia da célula (`juizes.py:103`) | 2.571 | 2.357 |
| Órfãs → reatar → derivar → chamados vivos (`disputa_emissao.py:206`) | 810 | 775 |
| Mensal → rubricas → intervalo → escala (`escala/utils.py:2341`) | 1.119 | 1.119 |
| Mensal → rubricas → previsto → escala (`escala/utils.py:2341`) | 1.119 | 1.110 |

A cadeia do derivador concentra **9.409 das 23.786 consultas repetidas (39,6%)**. `x_1_placar.txt:4–5`

| Fase | Tempo | Participação |
|---|---:|---:|
| Mensal | 46,26 s | 41,99% |
| Cartório | 30,59 s | 27,77% |
| Resto | 30,57 s | 27,76% |
| Emissão | 1,51 s | 1,37% |
| DiaPago | 0,98 s | 0,89% |
| Trava Empresa | 0,25 s | 0,22% |
| Push mock | 0 s | 0% | [nao verificado]
| Total | 110,16 s | 100% |

Fonte: `x_1_placar.txt:1`. Tempo individual dos sítios SQL e economia em segundos [nao verificado].

## 2. O que o derivador lê

- Uma consulta inicial aos chamados do colaborador em `VIVOS`, excluindo `disputa_supervisao`. `app/chamados/services/disputa_emissao.py:202–206`
- Por chamado compatível com o motivo, consulta a existência de pergunta com aquele destino, mesmo motivo e `materializada_em IS NULL`, inclusive de outra disputa. `app/chamados/services/disputa_emissao.py:215–233`
- Somente após passar essa guarda, consulta o dia do fato. Pode ler célula, batida, disputa, perguntas e histórico. `app/chamados/juizes.py:51–87,102–174`
- Havendo múltiplos candidatos, consulta os turnos abertos para desempatar. `app/chamados/services/disputa_emissao.py:131–167,239–248`

A guarda de existência pode ser alimentada de uma vez por chamada. A leitura da célula também admite alimentação conjunta dos chamados. Existe `dias_do_fato` para leitura em lote, cuja avaliação antecipada exigiria conferir a paridade das exceções e dos degraus percorridos. `app/chamados/juizes.py:177–238`

Preservar a ordem **motivo → ocupação → dia → desempate**, inclusive a ausência de consulta de ocupação quando nenhum motivo casa. Uma escrita concorrente pode alterar a fotografia observada entre consultas. O derivador não adquire trava própria, e a equivalência diante de escritas concorrentes e falhas SQL intercaladas está [nao verificado]. `app/chamados/services/disputa_emissao.py:195–258`

## 3. Quem chama e onde repete

- Batida → reconciliador → órfãs → `reatar_pergunta_orfa`: uma derivação por pergunta selecionada naquela passagem. **810 derivações medidas, média de 11,91 por batida.** `app/ponto/signals.py:245–255` · `app/chamados/reconciliador.py:1868–1878,1966–2023` · `x_1_placar.txt:4`
- `gerar_perguntas_disputa`: deriva por motivo e pode chamar o reatamento após criar a pergunta órfã. `app/chamados/services/disputa_emissao.py:434–436,472–498`

O conjunto de chamados vivos é relido para cada pergunta, inclusive perguntas da mesma disputa. Quantas vezes a mesma pergunta ou disputa foi visitada nas 68 batidas [nao verificado].

**Há escritas entre derivações:** reapontamento, materialização e reemissão podem modificar destino, carimbo e estado. A costura relê sob trava. `app/chamados/reconciliador.py:1174–1237,2085–2137` · `app/chamados/services/fio.py:1023–1053,1174–1183,1252–1261`

## 4. Primeira fatia única

`app/chamados/services/disputa_emissao.py::_derivar_chamado_destino`

Na primeira passagem elegível, ler de uma vez os IDs dos chamados vivos ocupados por perguntas com:

- `chamado_destino_id` pertencente aos chamados carregados.
- `motivo` igual ao solicitado.
- `materializada_em IS NULL`.

Usar pertencimento ao conjunto local de IDs para a guarda da linha 230. Conservar a consulta ao dia e o desempate atuais. `app/chamados/services/disputa_emissao.py:202–258`

**Economia esperada:** 7.851 − 810 = **pelo menos 7.041 consultas** na cadeia das órfãs, aproximadamente 103,5 por batida e 16,3% do total de x_1. A conta pressupõe até uma consulta de ocupação por derivação. Economia efetivamente obtida [nao verificado]. `x_1_placar.txt:1,4`

A candidata supera em quantidade de consultas a fatia de 272 releituras de DNA investigada em x_2. `app/escala/utils.py:1545–1546` · `x_1_placar.txt:1`

## 5. Censo

### Escritores

| Campo | Escritores localizados |
|---|---|
| `chamado_destino` | Nascimento/reuso e reapontamento. `app/chamados/models.py:3657–3685` · `app/chamados/services/fio.py:1258–1261`. Exclusão com `SET_NULL` em `models.py:4303–4308`. |
| `motivo` | Nascimento. `app/chamados/models.py:3020,3674`. |
| `materializada_em` | Escrita do carimbo e descarimbo em lote. `app/chamados/models.py:3796–3800,4105–4107`. |
| `status_local` | Nascimento e `_gravar_estado`. `app/chamados/models.py:261,337,1196`. |

Guardas estáticas dos escritores existentes em `app/core/tests/test_contract_escritores_estado.py:61,85–95,203` e `app/chamados/tests/test_selo_status_so_pelas_portas.py:28–48,340–363,411–462`.

### Leitores

Inventário dos principais sítios explícitos dos campos da fatia:

- Costura, dedup e emissão — `app/chamados/models.py:394,1600,1700,3716,4028–4037` · `app/chamados/services/disputa_emissao.py:232,860,1196,1235,1500–1502,2216–2217` · `app/chamados/services/fio.py:81,178–181,288–290,2577,2658–2662`.
- Julgamento, reconciliação e materialização — `app/chamados/juizes.py:273,300,735,769–800,916–931,1582,1698,2329,2645` · `app/chamados/reconciliador.py:735,747,807,1361,1970,2022` · `app/chamados/services/materializacao.py:151–152,1138,1300,1800,1880,1922,2373,2402`.
- Validação e Cartório — `app/chamados/services/validacao.py:254,462,561,687,1305` · `app/ponto/services/cartorio.py:152,1631,1969,1989`.
- Fila, apresentação e signals — `app/chamados/services/fila.py:126` · `app/chamados/services/painel.py:67,155,189,213–224` · `app/chamados/signals.py:76,200,216,319,388`.

O inventário existente das leituras de carimbo cru registra expressamente o derivador como leitura para dedup. `app/chamados/tests/test_contract_leitores_vitalidade.py:115,364`. Fechamento exaustivo de todos os consumidores dos quatro campos, inclusive leituras dinâmicas [nao verificado].

### Laços semelhantes

- `app/chamados/services/disputa_emissao.py:1191–1237` — consulta perguntas por chamado em dois laços, com possibilidade de escrita entre eles.
- `app/ponto/management/commands/reconciliar_fantasmas.py:167,196–201` — consulta por chamado, com filtro adicional de disputa aberta.
- `app/ponto/services/cartorio.py:152,1631,1969,1989` — alimentação conjunta já existente.

## 6. REDs e mutantes

**RED de volume:** oito chamados compatíveis, em dias distintos, um único destino correto. Capturar SQL e exigir uma consulta de ocupação, com retorno exato `(chamado, dia)`. Hoje o código executa oito. `app/chamados/services/disputa_emissao.py:206–239` · fixture em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:47–56`.

| Caso de paridade | Mutante individual |
|---|---|
| Pergunta viva já pendurada, inclusive de outra disputa | Retirar guarda de destino ou acrescentar filtro de disputa |
| Dois motivos pendurados no mesmo chamado, terceiro livre | Retirar filtro de motivo |
| Pergunta materializada libera destino | Retirar filtro de carimbo nulo |
| Chamado terminal, de outro colaborador ou `disputa_supervisao` | Retirar cada filtro isoladamente |
| Categoria incompatível | Retirar teste de pertencimento ao motivo | [nao verificado]
| Dois candidatos do mesmo dia | Escolher o primeiro sem desempatar |
| Chamado sem dia, candidato único | Exigir dia do chamado |
| Data da pergunta diferente do contexto | Inverter prioridade |
| Candidato ocupado ou incompatível cujo juiz de dia levantaria exceção | Antecipar avaliação do dia |

Base: `app/chamados/services/disputa_emissao.py:195–258`. Controles existentes em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:97–143`, `test_selo_desempate_destino.py:86–127` e `test_selo_derivacao_pela_data_da_pergunta.py:80–108`.

Execução dos REDs e mutantes [nao verificado].

## 7. Arquivos e cruzamentos

Arquivos candidatos:

- `app/chamados/services/disputa_emissao.py:230`
- `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:47`

Pelo filtro exato de caminho de x_3, `disputa_emissao.py` cruza, entre outras, as famílias `diff-abono-*`, `diff-ramo2-*`, `wt-codex-bug-orfao-com-par-*`, `wt-orfpar-rec-*`, `wt-codex-intervalo-pre-assinalado-contrato-*`, `wt-intervalo-*`, `wt-codex-p14-*`, `wt-p14-*`, `wt-codex-reabrir-questionario-*` e `wt-reabrir-rec-*`. A lista integral corresponde às entradas desse caminho em `x_3_copias_que_tocam.txt`. Obra viva, sobreposição de hunks e cruzamento do arquivo de teste [nao verificado]. [nao verificado]

**Perguntas de lei: 0.**

Leitura concluída sem alteração de arquivos.

_5534 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
