# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 04:34** · publicado em **27/12/2026 04:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 04:34 · sessao 60292661c32d · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, suite e sonda dos 21 s | onde: app/chamados/tests/test_resolver_lista_autoridades.py:39

### Decisões construídas

- **P-1:** seleção das perguntas do dia para a frase e o aparelho, com ampliação aos outros dias quando nenhuma está viva. A competência usa o container e o corte da competência exibida. Testes R1 e R4. `app/chamados/services/resolver_caso.py:404`, `app/chamados/juizes.py:2723`.
- **P-2:** os vereditos positivos e negativos de C6 seguem da fila ao enriquecimento pelo parâmetro `julgadas`, com o mesmo `agora`. Teste R1. `app/chamados/views_resolver.py:252`, `app/chamados/juizes.py:2695`.
- **P-3:** `HistoricosDaLeitura` guarda os julgamentos integrais por colaborador. O mesmo julgamento serve aos recortes posteriores quando os insumos coincidem. Testes R2 e R3. `app/ponto/turnos.py:3071`, `app/ponto/turnos.py:3257`.
- **P-4:** `com_resposta` conserva sua leitura porque consulta também respostas de perguntas mortas, necessárias à última resposta do colaborador. C6 consulta suas candidatas à vitalidade. `app/chamados/services/resolver.py:172`, `app/chamados/juizes.py:2680`.
- **P-5:** as autoridades de dia, vitalidade, competência e folha paga continuam sendo chamadas. R3 confere frase, competência exibida, aparelho, folha paga, dia, ordem e contagem. `app/chamados/tests/test_resolver_lista_autoridades.py:112`.
- **P-6:** a gaveta recebe os mesmos parâmetros da abertura e usa o mesmo enriquecimento. R3 compara seu primeiro caso com a linha da lista. `app/chamados/views_resolver.py:319`, `app/chamados/tests/test_resolver_lista_autoridades.py:186`. Tempo da gaveta [nao verificado].

### Chamadores e parâmetros

| Função | Chamadores e alimentação |
|---|---|
| `fila`, `da_pessoa` | `pagina` e `pessoa` entregam `julgadas` e `historico`. `app/chamados/views_resolver.py:253`, `:320` |
| `_enriquecer`, `enriquecer_casos` | Página e gaveta entregam os mesmos objetos criados na borda. Chamadas avulsas conservam os parâmetros opcionais. `app/chamados/views_resolver.py:271`, `:323`, `app/chamados/services/resolver_caso.py:422` |
| `_com_dia` | `fila` e `da_pessoa` entregam `historico`. `app/chamados/services/resolver.py:137`, `:235` |
| `dias_do_fato` | `_com_dia` e `competencias_dos_chamados` encaminham `historico`. Os leitores de fila por causa, juízes do dia, propositor, feriado e comandos continuam usando o parâmetro padrão. `app/chamados/juizes.py:2756`, `app/chamados/services/fila_por_causa.py:162`, `:319`, `:367`, `app/chamados/services/juizes_do_dia.py:95`, `app/escala/services/propositor.py:633`, `app/colaboradores/services/feriado_do_posto.py:255`, `app/chamados/management/commands/nomear_marco_por_lampada.py:51`, `app/chamados/management/commands/arquivar_competencia_encerrada.py:102`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:142`, `app/ponto/management/commands/curar_residuo_bug115.py:77` |
| `chamados_de_folha_paga` | `fila` e `da_pessoa` encaminham `julgadas` e `historico`. `app/chamados/services/resolver.py:139`, `:237` |
| `_pergunta_viva_mais_nova`, `_dias_com_pergunta_viva` | Folha paga e seleção da competência da página encaminham os resultados já julgados. A página fornece também as candidatas já carregadas. `app/chamados/juizes.py:2747`, `:2812`, `:2823` |
| `perguntas_vivas_em_lote`, `_perguntas_vivas_por_bloco` | Recebem o agrupamento por dia ou mês, os vereditos anteriores e o histórico da abertura. `app/chamados/services/resolver_caso.py:411`, `:416`, `app/chamados/juizes.py:2704`, `:2759`, `:2841` |
| `competencias_dos_chamados` | `enriquecer_casos` fornece dias, ausências e as perguntas julgadas que determinam a competência exibida. `app/chamados/services/resolver_caso.py:448` |
| `carga_da_tarefa` | O carregador de C6 usa `somente_vida=True` na abertura. Os leitores da tarefa integral usam o padrão. `app/chamados/juizes.py:2855`, `app/chamados/services/furo_sem_canal.py:94`, `app/chamados/services/vigia_fio.py:389`, `:640`, `app/chamados/services/tarefa_do_dia.py:1308`, `app/colaboradores/services/calendario.py:234`, `app/escala/services/cadastro_realidade.py:552`, `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`, `app/folha/retrato_folha.py:1220`, `app/chamados/management/commands/diff_e3_sombra.py:134` |
| `carga_da_vida` | O carregador de C6 fornece `historico`. Tarefa integral e calendário usam o padrão. `app/chamados/juizes.py:2858`, `app/chamados/services/tarefa_do_dia.py:702`, `app/colaboradores/services/calendario.py:282` |
| `_dias_com_batida_da_pagina`, `_dias_com_batida` | Recebem o histórico do enriquecimento. `app/chamados/services/resolver_caso.py:373`, `:459` |
| `dias_das_batidas_identificadas` | Recebe `historico` dos dois degraus de dia do fato e da presença na página. Os demais leitores usam o padrão. `app/chamados/juizes.py:58`, `:202`, `:233`, `app/chamados/services/resolver_caso.py:362`, `app/chamados/services/desvio_escala.py:68`, `:123`, `app/chamados/services/passivo_validado.py:644`, `app/ponto/services/flip_auto.py:59` |
| `_carregar_dias_das_batidas` | O leitor por PK e `_turnos_e_dias` encaminham `historico`. Os demais chamadores usam o padrão. `app/ponto/turnos.py:1880`, `:3065`, `:3094`, `:3125`, `:3162`, `:3305`, `:3307`, `:3409`, `:3418`, `:3434`, `app/colaboradores/services/calendario.py:170`, `app/ponto/management/commands/reconciliar_grade.py:105` |
| `CargaDaJanela` | `CargaDaVida` fornece `historico`. Os demais construtores usam o padrão. `app/chamados/services/carga_pergunta_viva.py:82`, `app/chamados/services/tarefa_do_dia.py:579`, `app/chamados/services/fabrica_da_celula.py:393`, `app/core/services/painel_op.py:299`, `app/relatorios/furos.py:147`, `app/api/views.py:1477`, `app/ponto/status_dia.py:275`, `app/colaboradores/services/calendario.py:429`, `app/escala/services/furos_diarios.py:274`, `app/escala/services/cadastro_realidade.py:1352`, `app/escala/services/previsto_cego.py:155`, `app/ponto/supra_juiz.py:233`, `app/ponto/services/espelho.py:181` |

### Prova do reaproveitamento

- **Batidas:** ambos os caminhos passam por `batidas_apuraveis`. A igualdade compara os campos das marcas, na ordem recebida pelo juiz. Um corte pode compartilhar o julgamento sem corte quando o conjunto efetivamente recebido é igual. `app/ponto/turnos.py:2997`, `:3085`, `:3192`, `:3266`.
- **Células:** o carregador lê as células gravadas e recorta o envelope histórico da pessoa antes do julgamento. Seus campos integram a comparação, inclusive DNA e ata. `app/ponto/turnos.py:3232`, `:3257`.
- **Vínculos:** existe diferença entre os caminhos. O leitor por PK carrega os candidatos do envelope histórico e suas geradoras. C6 fornece todos os vínculos do colaborador, inclusive vínculos fora do envelope. A igualdade compara os vínculos efetivamente apresentados e seus tipos de escala. Insumos diferentes levam a outro julgamento. `app/ponto/turnos.py:3249`, `:3370`, `:3085`, `:3266`.
- **Período:** a resposta integral é guardada antes da seleção das PKs e dos turnos apresentados. Tentativas reapresentadas e eventos de batida ficam fora desse reaproveitamento. `app/ponto/turnos.py:3258`, `:3275`, `:3278`.

R3 monta expressamente a diferença de vínculos com um vínculo inativo futuro e exige dois julgamentos. Também confere a marca posterior ao corte. `app/chamados/tests/test_resolver_lista_autoridades.py:198`.

### RED-CERTO

Motivos previstos para as quedas na BASE, sujeitos à execução pelo Code.

| RED | Motivo da queda | Teste | [nao verificado]
|---|---|---|
| R1 | A folha paga julga a pergunta mais nova e o enriquecimento volta a julgá-la, juntamente com perguntas que não alteram a linha. | `app/chamados/tests/test_resolver_lista_autoridades.py:39` |
| R2 | O histórico da mesma pessoa é pedido pelo dia identificado, pelo dia fraco, pela folha e pela apresentação. O teste conta as chamadas reais ao juiz puro a partir do GET. | `app/chamados/tests/test_resolver_lista_autoridades.py:60` |
| R3 | A BASE julga a pergunta irrelevante do container ligada ao fio de outro chamado. O teste também confronta a apresentação com C6, C14 e dia singulares, com e sem o objeto. | `app/chamados/tests/test_resolver_lista_autoridades.py:112` |
| R4 | A BASE abre cargas para os meses das perguntas mortas que não afetam a linha e lê os fatos da tarefa integral. O teste compara dois e doze meses. | `app/chamados/tests/test_resolver_lista_autoridades.py:81` |

**Mutantes a plantar pelo Code**

1. **R1, R3 e R4 — apagar a seleção das perguntas da linha.** `app/chamados/services/resolver_caso.py:441`

Antes

```python
        vivas = _vivas_da_linha(casos, candidatas, agora=agora, julgadas=julgadas,
                               historico=historico, cargas=cargas)
```

Depois

```python
        vivas = perguntas_vivas_em_lote(candidatas, agora=agora, julgadas=julgadas,
                                        historico=historico, cargas=cargas)
```

2. **R1 — apagar o corte das perguntas da mesma competência.** `app/chamados/juizes.py:2744`

Antes

```python
        if base is None or (dia > base and janela_atual(dia, empresas[ch])[1] !=
                            janela_atual(base, empresas[ch])[1]):
```

Depois

```python
        if base is None or dia > base:
```

3. **R1 — apagar o reaproveitamento dos vereditos de C6.** `app/chamados/juizes.py:2698`

Antes

```python
    pendentes = perguntas if julgadas is None else [p for p in perguntas if p.pk not in julgadas]
```

Depois

```python
    pendentes = perguntas
```

4. **R2 — apagar o reaproveitamento do histórico.** `app/ponto/turnos.py:3266`

Antes

```python
            resposta = next((r for corte, entrada, r in julgados
                             if (corte == ate or corte is None or ate is None)
                             and entrada == insumos), None)
```

Depois

```python
            resposta = None
```

5. **R3 — permitir julgamentos compartilhados com alimentação diferente.** `app/ponto/turnos.py:3266`

Antes

```python
            resposta = next((r for corte, entrada, r in julgados
                             if (corte == ate or corte is None or ate is None)
                             and entrada == insumos), None)
```

Depois

```python
            resposta = next((r for corte, entrada, r in julgados
                             if (corte == ate or corte is None or ate is None)), None)
```

6. **R4 — restaurar a carga integral da tarefa para C6.** `app/chamados/juizes.py:2855`

Antes

```python
        tarefa = carga_da_tarefa(list(colabs.values()), min(datas), max(datas), agora,
                                 **({'somente_vida': True} if historico is not None else {}))
```

Depois

```python
        tarefa = carga_da_tarefa(list(colabs.values()), min(datas), max(datas), agora)
```

### Pendências de conferência

- Conferência estática realizada em oito arquivos Python por AST e `git diff --check`. Execução dos REDs, mutantes e suite [nao verificado], conforme o rito solicitado. [nao verificado]
- A competência exibida usa mês e ano. Nos casos em que outras perguntas pertencem à mesma competência, os campos internos `dia` e `fonte` do fato representativo podem diferir do julgamento integral. `app/chamados/juizes.py:2723`, `app/chamados/services/resolver.py:221`.
- Paridade em produção quando o mapa anteriormente usado por C6 tinha vínculos diferentes do leitor canônico [nao verificado]. `app/chamados/services/resolver_caso.py:370`.
- Quedas do anexo x_8, resultado da suite e tempo de Ver todos ≤ 21 s [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/juizes.py:2695 e app/ponto/turnos.py:3174, testemunha=app/core/juizes.py:301 e :309, RED=app/chamados/tests/test_resolver_lista_autoridades.py:39, :60, :81, :112, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 27/12 04:30 · sessao f6f82e9c2ce4 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suíte [nao verificado] | onde: app/static/js/hasner-table.js:60

- **J-1** — Guarda de cabeçalho e corpo antes de marcar a inicialização. `app/static/js/hasner-table.js:54-61`
- **J-2** — A paginação continua independente. A busca permanece vinculada às tabelas completas. `app/static/js/hasner-table.js:233,286,360`
- **J-3** — Sonda antecipada de `error` e `unhandledrejection`, com verificação em todos os smokes do módulo. Falhas provocadas de download têm mensagens esperadas explícitas. `app/folha/tests/test_smoke_gestao_folha.py:60-88,926,1118`

**RED-CERTO:** o teste nas duas cascas exige lista com pessoa, ausência de exceções, paginação funcional e inicialização da tabela posterior. `app/folha/tests/test_smoke_gestao_folha.py:726-773`

**Mutante a plantar**

Antes:

```js
    // O motor de colunas depende de cabeçalho e corpo.
    if (!thead || !tbody) return;
    table.__hx_init = true;
```

Depois:

```js
    // O motor de colunas depende de cabeçalho e corpo.
    table.__hx_init = true;
```

O mutante deve reproduzir a exceção e impedir a inicialização da tabela posterior. [nao verificado]

**Censo:** a única `.hx-table` sem `<thead>` encontrada nos templates da cópia foi `app/templates/folha/_gestao_lista.html:9`. Ocorrências dinâmicas [nao verificado].

Sintaxe Python conferida. Sintaxe JavaScript, RED, mutante e suíte [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/static/js/hasner-table.js:54, testemunha=app/templates/folha/_gestao_lista.html:9, RED=app/folha/tests/test_smoke_gestao_folha.py:726, quem-mais-le=app/templates/base.html:84 e app/templates/base_app.html:78 e app/templates/chamados/painel_gestao.html:293, juizes novos=0, padrao=Single Source of Truth.

## 27/12 04:26 · sessao fd764b37843b · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_resolver_portas.py:1094

## Decisões implementadas

- **G-1.** Declaração UTF-8 acrescentada à página de teste. As asserções originais foram preservadas. `app/core/tests/test_smoke_chromium.py:288`
- **G-2.** A resposta da view real da fase é obtida com a conta do painel. O driver CDP existente atende o endereço exato, incluindo os parâmetros. A sonda confere o pedido e a inserção do fragmento. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:309,347,406-433`
- **G-3.** Função compartilhada confere quantidade, ordem, literalidade e ausência de trechos repetidos ou vazios. `app/core/tests/test_smoke_chromium.py:184-223`
- **G-4.** Declarações locais dos erros provocados nos Supervisores, na gaveta do posto e na perda da resposta da troca. Retirada a supressão de `htmx:sendError`. `app/core/tests/test_smoke_supervisao_campo.py:481,541`; `app/core/tests/test_smoke_resolver_portas.py:1208`
- **G-5.** Espera baseada no tempo transcorrido desde a abertura da página, com orçamento derivado de `PRAZO_SMOKE_CHROMIUM_S` e folga de 10 segundos para o veredito. Prazo da porta de 120 segundos preservado. `app/core/tests/test_smoke_resolver_portas.py:47,82-88`; `app/core/tests/smoke_processo.py:14`
- **G-6.** Encontrada outra causa para a retenção da resposta. A repetição do calendário e a abertura da troca compartilhavam a origem padrão `body` do HTMX. A abertura ficava enfileirada atrás da resposta que a própria sonda precisava liberar. A repetição agora usa `source: carga`. `app/core/tests/vendor/htmx-1.9.10.min.js:1`; `app/templates/chamados/partials/_js_resolver.html:512`; `app/core/tests/test_smoke_resolver_portas.py:1094`. Confirmação em execução [nao verificado].
- **G-7.** Censo registrado abaixo.

## Destino das 19 quedas de x_1

| Queda | Casca / carregador | Causa | Destino |
|---|---|---|---|
| `test_prazo_cobre_saida_do_contexto_quando_entrada_falha` | — | UnicodeEncodeError | 1f, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:150` |
| `test_a_caixa_alterna_o_bloco_pelos_carregadores_reais_nas_DUAS_cascas` | base / vincular | CORS da fase | 1g, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:438` |
| Idem | base / drawer | CORS da fase | 1g, mesmo teste | [nao verificado]
| Idem | base_app / drawer | CORS da fase | 1g, mesmo teste | [nao verificado]
| `test_c4_caixa_vazia_alterna_o_padrao_nas_DUAS_cascas` | base / vincular | CORS da fase | 1g, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:447` |
| Idem | base / drawer | CORS da fase | 1g, mesmo teste | [nao verificado]
| Idem | base_app / drawer | CORS da fase | 1g, mesmo teste | [nao verificado]
| `test_a_gaveta_nao_tira_sem_querer_o_posto_de_quem_nao_esta_ativo` | base | HTTP 500 provocado | 1g, `app/core/tests/test_smoke_supervisao_campo.py:519` |
| Idem | base_app | HTTP 500 provocado | 1g, mesmo teste | [nao verificado]
| `test_quando_a_releitura_ou_a_gravacao_falha_a_tela_diz_qual` | base | HTTP 500 e 502 provocados | 1g, `app/core/tests/test_smoke_supervisao_campo.py:460` |
| Idem | base_app | HTTP 500 e 502 provocados | 1g, mesmo teste | [nao verificado]
| `test_busca_coletiva_falha_e_mantem_aviso_com_link` | — | Espera de 3 s | 1g, `app/core/tests/test_smoke_resolver_portas.py:659` |
| `test_decisao_durante_busca_coletiva_descarta_a_resposta_velha` | — | Espera de 3 s | 1g, `app/core/tests/test_smoke_resolver_portas.py:610` |
| `test_espelho_decide_outro_dia_e_retorna_ao_caso_batida` | — | Espera de 3 s | 1g, `app/core/tests/test_smoke_resolver_portas.py:350` |
| `test_do_dia_do_calendario_ao_desfazer_nas_duas_cascas` | base | `hx-disabled-elt` | 1f, `app/templates/ponto/partials/_troca_de_plantao.html:24` |
| Idem | base_app | `hx-disabled-elt` | 1f, mesmo arquivo |
| `test_file_preserva_fetch_recusado_e_erro_da_pagina` | — | Codificação | 1g, `app/core/tests/test_smoke_chromium.py:313` |
| `test_troca_e_calendario_por_dentro_da_gaveta` | — | Enfileiramento HTMX | 1g, `app/core/tests/test_smoke_resolver_portas.py:1094` |
| `test_troca_perde_resposta_com_outra_gaveta_aberta_e_pessoa_reabre` | — | `hx-disabled-elt` e conexão encerrada deliberadamente | 1f e 1g, `app/core/tests/test_smoke_resolver_portas.py:1208` |

Resultados verdes após as alterações [nao verificado].

## RED-CERTO e mutantes a plantar

### G-1 — Codificação

`app/core/tests/test_smoke_chromium.py:290`

Antes:

```html
<meta charset="utf-8">
```

Depois: apagar essa linha.

RED esperado em `test_file_preserva_fetch_recusado_e_erro_da_pagina`, pela perda dos acentos na mensagem.

### G-2 — Resposta exata da fase

`app/core/tests/test_smoke_chromium.py:171`

Antes:

```python
Path(arquivo_respostas).write_text(json.dumps(respostas), encoding='utf-8')
```

Depois:

```python
Path(arquivo_respostas).write_text(json.dumps({}), encoding='utf-8')
```

RED esperado nos seis subcasos da caixa e em `test_resposta_virtual_so_serve_o_endereco_exato`, que cobra sucesso para a rota declarada e HTTP 404 para a rota com outro parâmetro. `app/core/tests/test_smoke_chromium.py:324-351`

### G-3 — Conferência dos erros

`app/core/tests/test_smoke_chromium.py:184-223`

| Regra | Trecho antes | Trecho depois | RED esperado |
|---|---|---|---|
| Quantidade | `teste.assertEqual(len(erros), len(erros_esperados),` | Remover a asserção inteira | Erro a mais e erro a menos | [nao verificado]
| Repetição | `teste.assertEqual(len(set(erros_esperados)), len(erros_esperados),` | Remover a asserção inteira | Trecho repetido | [nao verificado]
| Ordem e literalidade | `teste.assertIn(trecho, erro, f'Erro de console: {erro!r}; esperado {trecho!r}\n{resumo}')` | `pass` | Ordem trocada e trecho errado | [nao verificado]
| Trecho vazio | `teste.assertTrue(trecho, 'Trecho de erro esperado vazio')` | `pass` | Trecho vazio | [nao verificado]

### G-4 — Declarações locais

Plantar individualmente os seguintes defeitos.

| Antes | Depois | Onde |
|---|---|---|
| `'console: Supervisores: reler Error: HTTP 500',` | `'console: Supervisores: reler Error: HTTP 501',` | `app/core/tests/test_smoke_supervisao_campo.py:482` |
| `'console: Supervisores: gravar Error: HTTP 502',` | `'console: Supervisores: gravar Error: HTTP 503',` | `app/core/tests/test_smoke_supervisao_campo.py:483` |
| `'console: A mudança foi gravada, mas a gaveta não atualizou Error: HTTP 500'` | `'console: A mudança foi gravada, mas a gaveta não atualizou Error: HTTP 501'` | `app/core/tests/test_smoke_supervisao_campo.py:541` |
| `'console: htmx:afterRequest ',` | Apagar a linha | `app/core/tests/test_smoke_resolver_portas.py:1209` |
| `'console: htmx:sendError ',` | Apagar a linha | `app/core/tests/test_smoke_resolver_portas.py:1210` |
| `'recurso: Failed to load resource: net::ERR_EMPTY_RESPONSE (',` | Apagar a linha | `app/core/tests/test_smoke_resolver_portas.py:1211` |

RED esperado por divergência literal ou de quantidade nos respectivos testes. [nao verificado]

### G-5 — Orçamento da espera

`app/core/tests/test_smoke_resolver_portas.py:47`

Antes:

```javascript
while (performance.now() < __PRAZO_ETAPA_MS__) {
```

Depois:

```javascript
for (let i = 0; i < 300; i++) {
```

RED esperado em `PrazoEtapaResolverTest.test_etapa_pronta_em_quatro_segundos`.

Segundo mutante, trocar a mesma condição por:

```javascript
while (true) {
```

RED esperado em `test_etapa_sem_fim_devolve_prazo_da_etapa_antes_da_porta`, pelo vencimento da porta sem o veredito da etapa. Ambos usam prazo parametrizado de 18 segundos. `app/core/tests/test_smoke_resolver_portas.py:91-129`

### G-6 — Origem da repetição

`app/core/tests/test_smoke_resolver_portas.py:1094`

Antes:

```javascript
source: carga, target: carga, swap: 'innerHTML', values: JSON.parse(carga.closest('[data-espelho]').getAttribute('hx-vals'))
```

Depois:

```javascript
target: carga, swap: 'innerHTML', values: JSON.parse(carga.closest('[data-espelho]').getAttribute('hx-vals'))
```

RED esperado em `test_troca_e_calendario_por_dentro_da_gaveta`, pela resposta retida e abertura enfileirada.

## G-7 — Fila dos relógios próprios

| Lote | Arquivo:linha | Tempo nominal |
|---|---|---|
| 2A | `app/core/tests/test_smoke_gaveta_do_posto.py:61` | 2 s, esperas fixas adicionais de 50 ms em :131 e :159 |
| 2B | `app/core/tests/test_smoke_painel_campo.py:30` | 1,5 s |
| 2C | `app/core/tests/test_smoke_resolver.py:46,166` | 6 s e 3 s |
| 2D | `app/core/tests/test_smoke_supervisao_campo.py:47,235,301` | 2 s e esperas fixas de 700 ms |
| 2E | `app/folha/tests/test_smoke_gestao_folha.py:65-68` | 1,5 s e assentamento de 30 ms |
| 2F | `app/folha/tests/test_fechamento_para_folha.py:65` | 80 ms por espera |
| 2G | `app/ponto/tests/test_o10d_troca_no_navegador.py:68-71` | 600 ms e assentamento de 40 ms |

## Conferência

- AST Python dos quatro arquivos alterados, interpolação de `SONDA_CAIXA` e `git diff --check` conferidos. Referências dos arquivos em G-1 a G-6.
- Sintaxe JavaScript pelo Node [nao verificado], executável ausente.
- Suite, Chromium, REDs executados, mutantes e ordem efetiva dos eventos de console [nao verificado], conforme restrição do brief. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_smoke_resolver_portas.py:47,1094; testemunha=app/core/tests/smoke_processo.py:14 e app/core/tests/smoke_feriado_chromium.js:186,250; RED=app/core/tests/test_smoke_chromium.py:195,324 e app/core/tests/test_smoke_resolver_portas.py:91; quem-mais-le=app/core/tests/test_smoke_supervisao_campo.py:353 e app/core/tests/test_smoke_resolver_portas.py:189; juizes novos=0 de negócio; padrao=n/a (instrumento)

## 27/12 04:14 · sessao d6b759eb9a43 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e mutantes, seguido do verificador | onde: app/ponto/services/ausencia.py:79

## Decisões implementadas

- **E-1 — B1:** proteção dos fatos adicionais por `ver_ausencias`. R1 cobre prévia, confirmação, Resolver e duplicidade. `ausencia.py:84` · `test_recusa_diz_o_que_fazer.py:180,208`
- **E-2 — B2:** formatador único para os três lotes, exibindo somente o ID enviado quando falta permissão de leitura. R2 em `views.py:2438` · `test_recusa_diz_o_que_fazer.py:131`.
- **E-3 — B3:** orientação conforme `a.pode_aprovar`. R3 em `views.py:2394` · `test_recusa_diz_o_que_fazer.py:110`.
- **E-4 — F2:** seis bloqueadas e duas recusadas, nome com HTML literal, cinco detalhes exibidos e três excedentes. R4 em `test_recusa_diz_o_que_fazer.py:78`.
- F1 e F3 permanecem na fila. Limite desta obra conforme o brief.

## Frases finais

| Caso | Mensagem literal, com campos variáveis entre chaves |
|---|---|
| Prévia sem permissão | `Nao da para lancar assim: ja existe {tipo} em 10/08/2026.` |
| Confirmação sem permissão | `Nao lancou: Ja existe {tipo} em 10/08/2026 ate 14/08/2026. Procure o DP para corrigir.` |
| Resolver sem permissão | `Nao foi possivel resolver -- 12/08: ausencia: Ja existe {tipo} em 10/08/2026 ate 14/08/2026. Procure o DP para corrigir.` |
| Duplicidade sem permissão | `Nao lancou: Ja existe {tipo} em 10/08/2026. Procure o DP para corrigir.` |
| Item do lote sem permissão | `#{aid}` |
| Aguardando documento | `#{id} {nome}: Falta o documento: peça o arquivo ao colaborador ou rejeite a ausência.` |
| Aguardando decisão | `#{id} {nome}: {tipo} sem documento anexado: peca o arquivo ao colaborador ou confirme a aprovacao sem lastro. Abra a ausência para confirmar.` |
| Anexo com tipo que desconta | `#{id} {nome}: Anexo com tipo que desconta (falta): reclassifique em Corrigir ou confirme que e falta mesmo. Abra a ausência para confirmar.` |

Fontes: `ausencia.py:84–107,675–677,784–786,978–995` · `views.py:2394–2398,2438–2441` · `test_recusa_diz_o_que_fazer.py:110–155,180–216`.

Com permissão de edição e leitura, o texto do caso nominal continua:

> Já existe a ausência nº {id} desta pessoa: {tipo}, de 10/08/2026 a 14/08/2026, situação Aguardando decisão do DP, com documento. Dois lançamentos não ficam no mesmo dia. Abra a nº {id} na tela de Ausências: corrija as datas dela, ou rejeite a que estiver repetida.

`test_recusa_diz_o_que_fazer.py:41–45`

**Particularidade de E-1:** a prévia entrega `erro=None`. A frase anterior foi recuperada do código histórico da própria cópia, `fb6111472^:app/ponto/services/checar_ausencia.py:37–38`. A confirmação e o Resolver conservam literalmente `str(erro)`, que já continha tipo e datas antes da obra. `ausencia.py:84–88,675–677`

## RED-CERTO

Motivos previstos por leitura. Execução [nao verificado].

| RED | Motivo da queda na BASE |
|---|---|
| R1 | O formatador entrega fatos administrativos mesmo sem permissão. `test_recusa_diz_o_que_fazer.py:180,208` |
| R2 | Os três lotes incluem nome e motivo no item sem permissão. `test_recusa_diz_o_que_fazer.py:131` |
| R3 | O gate aconselha confirmar inclusive em `aguardando_documento`. Em `aguardando_decisao`, falta indicar onde confirmar. `test_recusa_diz_o_que_fazer.py:110` |
| R4 | A mensagem literal esperada inclui a orientação de E-3. A mistura, o limite e o HTML literal já funcionavam na BASE, conforme a montagem existente. `test_recusa_diz_o_que_fazer.py:78–108` · `views.py:2418–2435` |

## Mutantes a plantar

**E-1 — remover a proteção de leitura.** `ausencia.py:84–89`

Antes:

```python
    if not tem_acao(usuario, 'ver_ausencias'):
        if erro is None and ausencia is not None:
            # A prévia do copiloto recebe a linha do juiz, sem exceção.
            return 'ja existe %s em %s.' % (ausencia.get_tipo_display(), ausencia.data.strftime('%d/%m/%Y'))
        return str(erro)
    edita = tem_acao(usuario, 'editar_ausencias')
```

Depois:

```python
    edita = tem_acao(usuario, 'editar_ausencias')
```

**E-2 — liberar identificação em todos os lotes.** `views.py:2438–2441`

Antes:

```python
    if not tem_acao(usuario, 'ver_ausencias'):
        return f'#{aid}'
    return f'#{ausencia.pk} {ausencia.colaborador.nome}: {motivo}'
```

Depois:

```python
    return f'#{ausencia.pk} {ausencia.colaborador.nome}: {motivo}'
```

**E-3 — restaurar o conselho indiscriminado do gate.** `views.py:2394–2398`

Antes:

```python
                if a.pode_aprovar:
                    motivo += ' Abra a ausência para confirmar.'
                else:
                    motivo = 'Falta o documento: peça o arquivo ao colaborador ou rejeite a ausência.'
                detalhes.append(_detalhe_recusa_lote(request.user, aid, a, motivo))
```

Depois:

```python
                detalhes.append(_detalhe_recusa_lote(request.user, aid, a, motivo))
```

**E-4 — perder a composição conjunta.** `views.py:2425`

Antes:

```python
        _msg += ' ' + _resumo_recusas_lote(detalhes)
```

Depois:

```python
        _msg += ' ' + _resumo_recusas_lote(recusadas)
```

## Demais leitores

- Copiloto e Resolver: `core/views_ia.py:960,1021` · `ponto/services/checar_ausencia.py:40` · `ponto/services/veredito_celula.py:631`.
- Portas administrativas individuais: `views.py:2626,2789,2876,3069`.
- Aprovação individual conserva o texto do gate: `views.py:2826` · `ausencia.py:1320`.
- API conserva a mensagem original: `api/views.py:1819`.
- A mensagem do lote chega ao toast por `textContent`: `templates/ponto/ausencias.html:216,321` · `templates/core/_dialogo.html:37`.

## Conferência

Sintaxe AST dos três arquivos e `git diff --check` conferidos. Diff restrito aos três arquivos autorizados.

Suíte, REDs executados, mutantes executados, produção e comportamento no navegador [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: padrao=Single Source of Truth — `ausencia.py:79` centraliza o texto administrativo, `views.py:2438` centraliza a identificação dos lotes e `models.py:737` fornece o predicado existente de aprovação.

## 27/12 04:11 · sessao 78198cce2697 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite, seguido de opus verificador | onde: app/templates/core/partials/_supervisores_script.html:234

## Decisões construídas

- **D1.** Barra e quadros pertencem a `#painel-campo-conteudo`. Uma única operação substitui todos os seus filhos. Os eventos permanecem no recipiente vivo. Teste R3. `app/templates/core/painel_campo.html:15`, `app/templates/core/partials/_supervisores_script.html:234,359,516`, `app/core/tests/test_smoke_supervisao_campo.py:926`.
- **D2.** Aviso e Desfazer conservam o nó original e a posição entre a barra e os quadros. A ausência da unidade produz o erro previsto. Testes R1 e R3. `app/templates/core/painel_campo.html:7-23`, `app/templates/core/partials/_supervisores_quadros.html:5-9`, `app/templates/core/partials/_supervisores_script.html:210`.
- **D3.** O controlador da gaveta é carregado em toda abertura da página. A disponibilidade dos botões acompanha a releitura e a autorização continua na porta existente. Teste R2. `app/templates/core/painel_campo.html:22`, `app/colaboradores/views.py:707`, `app/core/tests/test_smoke_supervisao_campo.py:882`.
- **D4.** A unidade inteira fica `inert` durante a gravação e sua releitura. Uma gaveta aberta é fechada antes do POST. O `finally` libera a unidade. Teste R1. `app/templates/core/partials/_supervisores_script.html:161-195`, `app/core/tests/test_smoke_supervisao_campo.py:791`.
- **D5.** A troca conserva o estado local, as rolagens, a criação aberta, as buscas, os focos e a seleção de texto. A conta escolhida somente permanece se ainda estiver livre. Teste R4. `app/templates/core/partials/_supervisores_script.html:223-309`, `app/core/tests/test_smoke_supervisao_campo.py:978`.
- **D6.** O desaparecimento do elemento focado leva o foco ao quadro correspondente. A gravação concluída leva o foco ao aviso. Testes R1 e R4. `app/templates/core/partials/_supervisores_script.html:195,302-309`.
- **D7.** A divergência de perfil permanece na fila indicada pelo verificador. A alteração está restrita aos cinco arquivos autorizados. A releitura compartilhada e o descarte de respostas atrasadas conservam seus testes. `app/templates/core/partials/_supervisores_script.html:198-220`, `app/core/tests/test_smoke_supervisao_campo.py:1170`.

## RED-CERTO

Motivos previstos por leitura de código. A execução na Base e a certificação dos mutantes estão **[nao verificado]**.

| RED | Motivo da queda na Base |
|---|---|
| R1 | A barra ficava fora do ancestral `inert`. A sonda usa `elementFromPoint` e dispõe do HTML real do Histórico anterior à ligação caso ocorra uma abertura antecipada. Também verifica a liberação após recusa e o fechamento de gaveta aberta. `app/core/tests/test_smoke_supervisao_campo.py:791` |
| R2 | O botão criado pela releitura encontra `window.abrirPainelPosto` indefinida. A sonda concede e retira a permissão pela porta de cadastro. `app/core/tests/test_smoke_supervisao_campo.py:882` |
| R3, navegador | A troca parcial deixa o recipiente anterior e seus atributos. A sonda compara o HTML imediatamente após a substituição, antes do desenho, e verifica cada alteração da resposta. `app/core/tests/test_smoke_supervisao_campo.py:926` |
| R3, servidor | O HTML externo à unidade diverge conforme a conta e os dados. A comparação inclui os atributos do próprio recipiente estável. `app/core/tests/test_painel_campo_postos.py:199` |
| R4 | A substituição do seletor de criação perde seu foco. A sonda também cobra as três rolagens positivas, os filtros, as marcações, a criação, o cursor e o foco de uma linha desaparecida. `app/core/tests/test_smoke_supervisao_campo.py:978` |

## Mutantes para o Code plantar

**M1 — Troca parcial, D1/R3.** `app/templates/core/partials/_supervisores_script.html:234`

Antes:

```javascript
raiz.replaceChildren(...nova.childNodes);
```

Depois:

```javascript
um('#quadros-supervisores').replaceChildren(...nova.querySelector('#quadros-supervisores').childNodes);
```

R3 deve recusar a troca incompleta em `app/core/tests/test_smoke_supervisao_campo.py:926`.

**M2 — Dado do servidor fora da unidade, D2/R3.** `app/templates/core/painel_campo.html:19-20`

Antes:

```django
</div>
{% comment %} Controladores vivem uma vez; a permissão da gaveta é conferida na sua porta. {% endcomment %}
```

Depois:

```django
</div>
{{ cargas|length }}
{% comment %} Controladores vivem uma vez; a permissão da gaveta é conferida na sua porta. {% endcomment %}
```

A comparação entre os dois estados do banco deve recusar o conteúdo externo variável em `app/core/tests/test_painel_campo_postos.py:199`.

**M3 — Aviso fora da posição, D2/R1.** `app/templates/core/partials/_supervisores_quadros.html:8`

```diff
-  #supervisores-aviso { order:1; }
+  #supervisores-aviso { order:3; }
```

R1 deve recusar a posição da faixa. `app/core/tests/test_smoke_supervisao_campo.py:791`.

**M4 — Controlador condicional, D3/R2.** `app/templates/core/painel_campo.html:22`

```diff
-{% include "colaboradores/partials/_gaveta_posto_script.html" %}
+{% if abre_posto %}{% include "colaboradores/partials/_gaveta_posto_script.html" %}{% endif %}
```

R2 deve encontrar o botão novo sem controlador. `app/core/tests/test_smoke_supervisao_campo.py:882`.

**M5 — Barra acionável, D4/R1.** `app/templates/core/partials/_supervisores_script.html:163`

```diff
-    gravando = raiz.inert = true;
+    gravando = um('#quadros-supervisores').inert = true;
```

R1 deve detectar a possibilidade de abrir o Histórico durante o POST. `app/core/tests/test_smoke_supervisao_campo.py:791`.

**M6 — Gaveta atravessando a gravação, D4/R1.** `app/templates/core/partials/_supervisores_script.html:164`

```diff
-    if (document.getElementById('drawer-geral-backdrop').style.display !== 'none') fecharDrawer();
+    // Gaveta permanece aberta.
```

R1 deve recusar a gaveta que continua aberta durante a gravação recusada. `app/core/tests/test_smoke_supervisao_campo.py:791`.

**M7 — Perda do estado local, D5/R4.** `app/templates/core/partials/_supervisores_script.html:211`

```diff
-      trocarConteudo(nova);
+      raiz.replaceChildren(...nova.childNodes);
+      desenhar();
```

R4 deve recusar a perda da criação aberta e do foco. `app/core/tests/test_smoke_supervisao_campo.py:978`.

Mutantes específicos adicionais para R4:

```diff
-    um('[data-busca-postos]').value = buscaPostos;
+    um('[data-busca-postos]').value = '';
```

`app/templates/core/partials/_supervisores_script.html:239`

```diff
-      lista.scrollTop = topo;
+      lista.scrollTop = 0;
```

`app/templates/core/partials/_supervisores_script.html:271`

```diff
-    else if (foco.cursor) alvo.setSelectionRange(...foco.cursor);
+    // Cursor permanece no valor inicial.
```

`app/templates/core/partials/_supervisores_script.html:307`

**M8 — Foco perdido, D6/R4.** `app/templates/core/partials/_supervisores_script.html:306`

```diff
-    if (!alvo || document.activeElement !== alvo) quadro.focus({preventScroll: true});
+    if (!alvo || document.activeElement !== alvo) document.body.focus({preventScroll: true});
```

A remoção do supervisor deve fazer R4 recusar o foco no corpo da página. `app/core/tests/test_smoke_supervisao_campo.py:978`.

**M9 — Perda do tratamento de resposta sem unidade, D1/R3.** `app/templates/core/partials/_supervisores_script.html:210`

```diff
-      if (!nova) throw new Error('a página voltou diferente');
+      // Ausência da unidade segue para a troca.
```

R3 deve recusar a ausência da mensagem contratada. `app/core/tests/test_smoke_supervisao_campo.py:926`.

## Censo dos componentes

As cinco operações da tela, por, tirar, desfazer, ligar ou trocar conta e excluir, convergem em `gravar()` e aguardam `reler()`. A gaveta converge na mesma releitura pelo evento `postos:mudaram`. `app/core/views_supervisao_campo.py:246-259`, `app/templates/core/partials/_supervisores_script.html:161-220,495`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:240-265`.

Após uma releitura bem-sucedida, a coerência de todos os componentes abaixo decorre dessa fronteira comum.

| Componente | Origem e atualização |
|---|---|
| Barra, números de supervisores e postos soltos, atalho Histórico | Contexto atualizado da página. `app/core/views_painel_campo.py:48-60,109-122` |
| Contas livres, nomes, perfis e disponibilidade da criação | HTML novo e validação da conta escolhida no conjunto recebido. `app/templates/core/partials/_supervisores_quadros.html:28-44`, `app/templates/core/partials/_supervisores_script.html:240-251` |
| Lista de pessoas e resultados da busca | Lista inicial nova e nova consulta à porta de busca quando necessário. `app/templates/core/partials/_supervisores_script.html:240,257-266,325-336` |
| Linhas de supervisores, elegibilidade, motivos, cargas, contas e última atividade | Linhas entregues pelo servidor. `app/templates/core/partials/_supervisores_quadros.html:49`, `app/templates/core/partials/_supervisores_linha.html:2-19` |
| Supervisor selecionado, destinos e botões Dar, Tirar e Excluir | Redesenho sobre as linhas e postos novos. `app/templates/core/partials/_supervisores_script.html:29-61,108-126` |
| Praças e opções do filtro | Opções novas, preservando a escolha quando válida. `app/templates/core/partials/_supervisores_quadros.html:71-74`, `app/templates/core/partials/_supervisores_script.html:236-238` |
| Postos, empresa, dono, equipe, turno, disponibilidade da gaveta e atributos de busca | Molde novo fornecido pelo servidor. `app/templates/core/partials/_supervisores_quadros.html:80-86` |
| CSRF e atributos das portas | Elemento dos quadros substituído integralmente. `app/templates/core/partials/_supervisores_quadros.html:21-25` |

Em caso de falha da releitura, a tela conserva o tratamento de erro e libera os controles. A coerência com o estado remoto nessa situação é **[nao verificado]**. `app/templates/core/partials/_supervisores_script.html:185-195`.

**Fora da unidade**

- Aviso e Desfazer, que pertencem ao resultado da última gravação. O nó vivo permanece acessível durante a troca. `app/templates/core/painel_campo.html:10-14`.
- Título e Voltar, determinados pelo endereço. `app/templates/core/painel_campo.html:7-9`.
- Controladores e abertura inicial do Histórico, instalados uma vez. `app/templates/core/painel_campo.html:20-29`.
- Gaveta da casca, cuja leitura e autorização ocorrem na própria porta. A gravação da página fecha a gaveta aberta. `app/templates/core/_drawer_generico.html:12-27,74-79`, `app/colaboradores/views.py:707`, `app/templates/core/partials/_supervisores_script.html:164`.

## Conferência disponível

- Os dois arquivos Python passaram pela análise sintática AST.
- Os 24 blocos JavaScript inspecionados passaram pela análise sintática V8.
- `git diff --check` passou. O diff contém somente os cinco arquivos autorizados. [nao verificado]
- Execução do Chromium, geometria nas duas cascas, RED na Base, mutantes, suíte, tempos comparativos e dados adicionais de produção **[nao verificado]**. [nao verificado]

A certificação permanece com o Code e o opus verificador.

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:234, testemunha=app/core/views_painel_campo.py:109-122, RED=app/core/tests/test_smoke_supervisao_campo.py:791,882,926,978 e app/core/tests/test_painel_campo_postos.py:199, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 27/12 04:08 · sessao 76e1f7147a52 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | commit 49eb91ac3aa737b922a8d9e8983c6a0125c04e2a | proximo: sanar os bloqueios, rodar bateria de selos e fazer leitura final da junção | onde: app/ponto/services/ausencia.py:79

## 1. Quem recusa — verde [nao verificado]

- Os vetos de criação, reabertura, precedência e edição conservam `codigo='sobreposicao'`. `app/ponto/services/ausencia.py:632,671,729,782,851`
- A API conserva o HTTP 409. A edição conserva `X-Campo-Erro`. `app/api/views.py:1826` · `app/ponto/views.py:3044–3061`
- O lote de aprovação continua incrementando `bloq` e pulando o item quando o gate recusa. Os contadores e a expressão de `ok` permanecem iguais, inclusive quando todos os itens são bloqueados. `app/ponto/views.py:2391–2395,2426–2427`

## 2. O colaborador — bloqueio B1

- A API, o push e sua trilha continuam consumindo `str(e)`. `app/api/views.py:1818–1836,1924–1928`
- O PWA conserva sua mensagem própria e o tratamento de `str(e)`. `app/ponto/views.py:2715–2734`
- A materialização pelo chamado conserva a porta `retornar_mesmo_tipo`. `app/chamados/services/materializacao.py:1131–1139`
- Os envelopes administrativos agora gravam os fatos adicionais no log de recusas. O leitor do contador do Resolver publica contagens por usuário. `app/core/respostas.py:164–166,199–201` · `app/core/recusa_critica.py:70–86,118–126`
- A prévia do copiloto permite que um colaborador com `ver_cadastro` receba o texto factual administrativo. **B1**, demonstrado na pergunta 4. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:121–130`

## 3. A linha certa — verde [nao verificado]

| Caminho | Linha transportada |
|---|---|
| Criar | `_veta`. `app/ponto/services/ausencia.py:671–674` |
| Reabrir | `_veta_r`. `app/ponto/services/ausencia.py:613–635` |
| Editar | `_outra`. `app/ponto/services/ausencia.py:847–854` |
| Precedência | A linha escolhida por `linha_que_veta`. `app/ponto/precedencia.py:550–558` |
| Prévia | O próprio `conflito` devolvido pelo juiz. `app/ponto/services/checar_ausencia.py:37–40` |
| Confirmar | A ausência transportada pela exceção da criação. `app/core/views_ia.py:1016–1023` |
| Resolver | A mesma exceção da criação. `app/ponto/services/veredito_celula.py:621–631` |
| Constraint | Somente tipo e data da duplicidade. `app/ponto/services/ausencia.py:780–783` |

Os consumidores diretos de `VetoDePrecedencia` em férias e declaração do dia conservam a mensagem original. `app/ferias/views.py:271–275` · `app/ferias/models.py:436–437` · `app/ponto/services/declarar_dia.py:130`

## 4. Permissão e empresa — bloqueios B1 e B2

**B1 — Exposição dos fatos da ausência sem permissão de leitura.**

Caminho concreto de produção pelo copiloto:

1. `/ia/perguntar/` admite usuário com apenas `ver_cadastro`. `app/core/urls.py:18` · `app/core/ia_acoes.py:49–68`
2. A busca da pessoa ocorre sem filtro obrigatório de empresa ou posto. `app/core/views_ia.py:327–334` · `app/core/busca.py:116–145`
3. A prévia encaminha a ausência conflitante ao formatador. `app/core/views_ia.py:953–963`
4. Mesmo com `abre=False`, o formatador entrega número, tipo, período, situação e presença de documento. A permissão altera somente o conselho final. `app/ponto/services/ausencia.py:84–106`

O teste R6 exige expressamente que o colaborador sem `ver_ausencias` receba o número da ausência. A lista de Ausências recusaria esse usuário. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:121–130` · `app/ponto/views.py:2196–2199`

O mesmo defeito tem outra porta concreta, o Resolver dia, que exige `regularizar_batida` e busca o colaborador pelo PK recebido. `app/ponto/views.py:3591–3599` · `app/ponto/services/veredito_celula.py:631`

**B2 — Identificação pessoal nas recusas dos lotes sem permissão de leitura.**

Os três lotes exigem `editar_ausencias`, aceitam IDs recebidos no POST e acrescentam número e nome da pessoa às recusas. Um usuário sem `ver_ausencias` pode obter essa identificação mesmo sem conseguir abrir o painel. `app/ponto/views.py:2370–2395,2435–2459,2470–2495,2085–2092`

Para quem possui `ver_ausencias`, o painel já permite consulta por PK sem filtro empresarial. Assim, essa amplitude específica precede a obra. `app/ponto/views.py:2085–2092,2196–2231`

`tem_acao(None, ...)` é seguro e devolve `False`. `app/colaboradores/mixins.py:322–331`

A distribuição efetiva dessas permissões em produção está [nao verificado].

## 5. O conselho é possível — bloqueio B3

- **Rejeitar:** disponível para os dois estados abertos, com `editar_ausencias`. `app/templates/ponto/partials/painel_ausencia.html:320–350` · `app/ponto/services/ausencia.py:1127,1308–1313`
- **Cancelar:** existe na seleção da lista e aceita ausência aprovada. `app/templates/ponto/ausencias.html:123–124,151` · `app/ponto/views.py:2470–2493`
- **Férias:** o formatador encaminha corretamente à Gestão de Férias. A porta genérica conserva sua recusa. `app/ponto/services/ausencia.py:99–100,202–207`

**B3 — O novo detalhe do lote oferece uma confirmação impossível pela tela.**

Uma ausência enviada pelo colaborador sem documento pode nascer em `aguardando_documento`. O lote passa a exibir o conselho literal do gate para confirmar a aprovação sem lastro. `app/ponto/services/ausencia.py:1141–1159,985–993` · `app/ponto/views.py:2391–2395`

Nesse estado, o painel oculta o botão Aprovar, e o escritor exige `aguardando_decisao`. A recusa do escritor é anterior ao gate de confirmação. `app/ponto/models.py:737–745` · `app/templates/ponto/partials/painel_ausencia.html:322–343` · `app/ponto/services/ausencia.py:1305–1321`

A limitação da tela é anterior à obra. O novo texto detalhado do lote precisa orientar uma ação que possa ser cumprida.

**F1 — Fila.** Conferir registros legados com documento referenciado e estados diferentes entre raiz e dependente. O botão Rejeitar aponta para a raiz, enquanto o formatador examina o estado da dependente. A existência desse caso em produção está [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:344` · `app/ponto/views.py:2905` · `app/ponto/services/ausencia.py:103–106`

## 6. Os lotes — verde na montagem [nao verificado]

- Recusadas e bloqueadas alimentam a mesma lista de detalhes. O limite de cinco e o cálculo de `e mais N` estão corretos também quando as categorias se misturam. `app/ponto/views.py:2394,2413–2424,2430–2431`
- A mensagem sai pelo JSON e é guardada temporariamente em `history.state`, sendo consumida após recarregar a página. `app/ponto/views.py:2426–2427` · `app/templates/ponto/ausencias.html:318–322,205–217`
- O toast utiliza `textContent`. HTML no nome da pessoa será exibido como texto. `app/templates/core/_dialogo.html:37,245`

**F2 — Fila.** O RED cobre seis bloqueadas, mas falta demonstrar com teste a mistura de bloqueadas e recusadas, incluindo nome com HTML. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:77–109`

## 7. Import e transação — verde por leitura [nao verificado]

Os novos imports antecipam a carga do serviço. Nos módulos examinados, não encontrei dependência circular concreta de volta ao serviço de ausência. `app/ponto/services/ausencia.py:50–52` · `app/colaboradores/mixins.py:7–8` · `app/ponto/catalogo/ausencias.py:240–253`

A criação possui seu próprio `atomic`. A exceção chega aos leitores do copiloto e do Resolver após a saída desse bloco, e o rollback externo é solicitado depois da formatação. `app/ponto/services/ausencia.py:531–547` · `app/core/views_ia.py:1020–1023` · `app/ponto/services/veredito_celula.py:630–634`

**F3 — Fila.** O acesso tardio a `documento_referencia` merece teste com referência ainda não carregada após rollback. Não identifiquei produtor concreto de transação quebrada nesse caminho. `app/ponto/services/ausencia.py:95` · `app/ponto/tests/test_recusa_diz_o_que_fazer.py:143–152`

## 8. Segunda regra — verde [nao verificado]

O formatador consome a linha escolhida pelo juiz, usa `esta_aberta`, `TIPOS_EM_ABERTO`, o catálogo vigente e `tem_acao`. A falha está na aplicação da permissão de leitura, conforme B1, sem criação de outro juiz de sobreposição. `app/ponto/services/ausencia.py:79–106` · `app/ponto/models.py:694,716–723`

## 9. Testes — insuficientes para liberar [nao verificado]

| Decisão | Cobertura identificada |
|---|---|
| D1 — Linha escolhida | R3 e reabertura. `test_recusa_diz_o_que_fazer.py:57–75` |
| D2 — Fatos completos | R1, R2 e R8. `test_recusa_diz_o_que_fazer.py:46,143` · `test_aus_salvar_erro.py:59` |
| D3 — Orientação | R2 e R8. Falta o caso B3. `test_aus_salvar_erro.py:59` · `test_recusa_diz_o_que_fazer.py:143–152` |
| D4 — Voz do colaborador | R7 protege a API. R6 legitima B1. `test_recusa_diz_o_que_fazer.py:121–141` |
| D5 — Lotes | R5 e recusas de férias. `test_recusa_diz_o_que_fazer.py:77–109` |
| D6 — Constraint | R9. `test_recusa_diz_o_que_fazer.py:154–160` |
| D7 — Demais recusas | Cobertura parcial demonstrada pelo material fornecido. Cobertura integral [nao verificado]. |

Os testes existentes alterados reforçam a identificação da recusa e conservam as verificações de não gravação. `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:107–122` · `app/ponto/tests/test_aus_salvar_erro.py:45–56` · `app/ponto/tests/test_aviso_abono_portas_f2.py:447–466`

O placar fornecido relata 668 testes verdes nas três baterias de cura e mutantes derrubados. Execução independente [nao verificado]. [nao verificado]

## Próximo

Sanar B1, B2 e B3. Acrescentar os REDs correspondentes, executar a bateria de selos e fazer a leitura final da junção com CENTRAL-DE-ACAO-GAVETA.

Identidade Git da cópia, situação real dos registros #5209 e #5210 e ausência de regressão na junção com a main atual [nao verificado].

## 27/12 04:07 · sessao bf376cf1c0c7 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suíte; opus final | onde: app/escala/views.py:110

**Decisões implementadas**

- W-1 — A carga permanece visível, marcada na raiz e na filha. O leitor exclui o conteúdo marcado em qualquer profundidade. R2. `app/templates/escala/_tipos_resultado.html:19,45`, `app/escala/views.py:110`.
- W-2 — Os três caminhos compartilham o leitor. R1 cobre ambos os estados do filtro de carga. `app/escala/views.py:153,212,336,436`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:943`.
- W-3 — O serviço devolve a ação. A view apresenta o nome da escala seguido do aviso completo. R3. `app/colaboradores/services/vinculo.py:420`, `app/colaboradores/views.py:562,565`.
- W-4 — O hub apresenta o botão quando a rota resolve. R4. `app/templates/core/config/hub.html:46`, `app/core/tests/test_carga_semanal.py:354`.

**Motivo esperado dos REDs na BASE**

- R1 — A carga provoca os casamentos indevidos por `ana`, `dias`, `ivo` e termos combinados. O teste confere pessoas e contadores nas três portas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:943`.
- R2 — A BASE não possui a marca e o leitor inclui os descendentes marcados. A propriedade exige o texto marcado e preserva o restante do texto pesquisável. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:50,612`.
- R3 — O HTMX posiciona o aviso antes do nome da escala. O ramo sem HTMX já apresenta a frase esperada na BASE e também fica coberto. `app/escala/tests/test_carga_do_tipo.py:512`.
- R4 — O teste confirma o botão com a rota disponível e simula `NoReverseMatch` durante o pouso. A BASE propaga a exceção. `app/core/tests/test_carga_semanal.py:354`.

**Mutantes a plantar pelo Code**

| Regra e sítio | Antes | Depois, com defeito |
|---|---|---|
| W-1 — template, linhas 19 e 45, individualmente | `<span data-fora-da-busca style=` | `<span style=` |
| W-1 — `escala/views.py:139` | `if not self.fora_da_busca:` seguido de `self.nos.append(data)` | `self.nos.append(data)` incondicional |
| W-1 — `escala/views.py:126` | `(self.fora_da_busca or 'data-fora-da-busca' in attrs)` | `('data-fora-da-busca' in attrs)` |
| W-2 — `escala/views.py:438` | `_filtro_tipos(request.GET)` | `{k: v for k, v in _filtro_tipos(request.GET).items() if k != 'q'}` |
| W-3 — `colaboradores/services/vinculo.py:420` | `return acao_msg` | `return ' '.join(filter(None, (acao_msg, v.get('aviso_carga'))))` |
| W-3 — `colaboradores/views.py:562,565`, individualmente | `v.get('aviso_carga')` | `''` |
| W-4 — `templates/core/config/hub.html:48` | `href="{{ url_carga_semanal }}"` | `href="{% url 'core:lista_cargas_semanais' %}"`, retirando também o par `{% if url_carga_semanal %}` e `{% endif %}` |

**Demais leitores do retorno do vínculo**

- Defesa — `app/escala/regua_defesa.py:314`.
- Comando de fase — `app/ponto/management/commands/censo_fase_12x36.py:428`.
- Chat — `app/colaboradores/services/troca_pelo_chat.py:75`. A prévia do chat apresenta o aviso em `app/core/views_ia.py:990`.

Esses consumidores passam a receber o texto da ação do serviço, conforme W-3.

**Conferência**

Alterações restritas aos oito arquivos autorizados. `git diff --check` e análise sintática dos seis arquivos Python concluídos. RED, GREEN, execução dos mutantes, suíte e certificação final [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/escala/views.py:110, testemunha=app/templates/escala/_tipos_resultado.html:19, RED=app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:943, quem-mais-le=app/escala/views.py:336,436, juizes novos=0, padrao=Single Source of Truth (app/docs/GLOSSARIO.md:11).

## 27/12 04:01 · sessao f0cab96da6f2 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/chamados/tests/test_resolver.py:42

## Decisões

- **A-1 —** Relógio centralizado no `setUpClass` da Cena, com hora e `real_asyncio` definidos por atributos de classe. Dois REDs conferem a hora durante a montagem e durante o teste (`app/chamados/tests/test_resolver.py:38`, `app/chamados/tests/test_resolver_lista.py:102`, `app/chamados/tests/test_resolver_lista_autoridades.py:39`).
- **A-2 —** Corrigidas as duas montagens restantes de exceção sem dia (`app/chamados/tests/test_resolver_atos.py:135,165`).
- **A-3 —** O teste de competência passa pela montagem real de `resolver.da_pessoa`, simulando somente o lado do chamado. As asserções originais foram preservadas (`app/chamados/tests/test_resolver_decide.py:1095`, `app/chamados/services/resolver.py:227`).
- **A-4 —** Os três imports de ponto passaram para dentro das respectivas funções. O RED é o contrato existente (`app/chamados/views_resolver.py:67,141,142`, `app/core/tests/test_contract_direcao_a16.py:112`).
- **A-5 —** O servidor informa `periodo_automatico` e a correspondência do recorte com o período de abertura. O template consome esses campos, permitindo a continuidade da frase durante a troca de pílulas (`app/chamados/views_resolver.py:77,271,290`, `app/templates/chamados/resolver.html:44`, `app/chamados/tests/test_resolver_lista.py:107`, `app/core/tests/test_smoke_resolver_lista.py:102,147`).
- **A-6 —** Borda de `1px solid #f1f5f9` aplicada às células do corpo. O smoke confere a borda superior da segunda pessoa (`app/templates/chamados/resolver.html:7`, `app/core/tests/test_smoke_resolver_lista.py:92`).
- **A-7 —** Diff restrito a 12 arquivos autorizados, com alterações de produção concentradas na view e no template (`app/chamados/views_resolver.py:65`, `app/templates/chamados/resolver.html:6`).

## As 27 quedas de x_8

**Nove erros de `tearDownClass`.** A combinação do relógio da Cena com os decoradores das filhas provocava o erro de desmontagem do freezegun registrado em x_8. Os decoradores das seguintes classes foram retirados.

| Classe | Sítio corrigido |
|---|---|
| CorrecaoAtosTest | `app/chamados/tests/test_resolver_atos.py:280` |
| CosturaAtosTest | `app/chamados/tests/test_resolver_atos.py:593` |
| ExcecaoAtosTest | `app/chamados/tests/test_resolver_atos.py:38` |
| HEAtosTest | `app/chamados/tests/test_resolver_atos.py:413` |
| RetratoDosAtosTest | `app/chamados/tests/test_resolver_atos.py:188` |
| DiferencaDaGavetaTest | `app/chamados/tests/test_resolver_decide.py:225` |
| PortasDaGavetaTest | `app/chamados/tests/test_resolver_decide.py:719` |
| GavetaLeituraTest | `app/chamados/tests/test_resolver_gaveta.py:20` |
| HEListaTest | `app/chamados/tests/test_resolver_lista_autoridades.py:517` |

**Oito erros de competência.** Os quatro motivos (`batida_ausente`, `agenda_dia`, `gps_fora_geofence`, `ausencia_colab`), nos dias 20 e 21 de dezembro, recebiam um caso montado à mão sem `posto`. A montagem agora atravessa `casos_de_chamado`, `_com_dia` e `com_resposta` pela porta real da gaveta (`app/chamados/tests/test_resolver_decide.py:1095`, `app/chamados/services/resolver.py:47,53,82,227`).

**Dez erros de exceções sem dia.** A abertura pelo período exclui esses casos. As montagens abaixo solicitam `ver_todos='1'`, preservando os fatos e as asserções de cada teste. [nao verificado]

| Teste | Ocorrências | Correção | [nao verificado]
|---|---:|---|
| `test_1_6_excecao_tem_os_dois_fatos_e_nao_tem_glpi` | 1 | Já na BASE, `app/chamados/tests/test_resolver_lista_autoridades.py:203,208` |
| `test_abertura_sem_glpi_nao_e_pedido_de_batida` | 3 | Já na BASE, `app/chamados/tests/test_resolver_atos.py:83` |
| `test_a_excecao_troca_o_responder_pelo_aprovar` | 1 | Já na BASE, `app/chamados/tests/test_resolver_decide.py:512` |
| `test_aprovar_excecao_exige_a_pessoa_do_endereco_e_o_papel` | 1 | Já na BASE, `app/chamados/tests/test_resolver_decide.py:381,392` |
| `test_excecao_mudou_desde_a_gaveta` | 1 | Já na BASE, `app/chamados/tests/test_resolver_atos.py:197` |
| `test_glpi_da_abertura_nao_e_aprovado_pela_gaveta` | 1 | Já na BASE, `app/chamados/tests/test_resolver_atos.py:62` |
| `test_push_da_excecao_espera_commit` | 1 | Corrigido nesta passada, `app/chamados/tests/test_resolver_atos.py:135` |
| `test_foto_permanece_quando_callback_posterior_ao_commit_falha` | 1 | Corrigido nesta passada, `app/chamados/tests/test_resolver_atos.py:165` |

## REDs e mutantes para o Code

Os motivos de queda abaixo foram estabelecidos pela leitura. Execução e morte efetiva dos mutantes [nao verificado].

### A-1 — Relógio

Os dois testes exigem o atributo `hora_da_montagem`, criado exclusivamente no `setUpTestData` de cada filha, e conferem o instante esperado também durante o teste. Na BASE, o decorador da Cena impedia essa montagem conforme x_7 (`app/chamados/tests/test_resolver_lista.py:36,102`, `app/chamados/tests/test_resolver_lista_autoridades.py:26,39`).

Mutante em `app/chamados/tests/test_resolver.py:42`.

Antes

```python
    @classmethod
    def setUpClass(cls):
        cls.enterClassContext(freeze_time(cls.RELOGIO, real_asyncio=cls.RELOGIO_REAL_ASYNCIO))
        super().setUpClass()
```

Depois

```python
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
```

Mutante adicional para a hora própria da filha de 26/12.

Antes

```python
        cls.enterClassContext(freeze_time(cls.RELOGIO, real_asyncio=cls.RELOGIO_REAL_ASYNCIO))
```

Depois

```python
        cls.enterClassContext(freeze_time(Cena.RELOGIO, real_asyncio=cls.RELOGIO_REAL_ASYNCIO))
```

### A-2 — Montagem das exceções

Para reproduzir as duas quedas restantes de x_8, retirar a escolha de ver todos (`app/chamados/tests/test_resolver_atos.py:135,165`).

Antes

```python
        tela = self.gaveta(self.ana, caso=f'c{chamado.pk}', ver_todos='1')
```

Depois

```python
        tela = self.gaveta(self.ana, caso=f'c{chamado.pk}')
```

Antes

```python
        dados = self.gaveta(self.ana, caso=f'c{chamado.pk}', ver_todos='1').context['aberto']['atos'][0]['ocultos']
```

Depois

```python
        dados = self.gaveta(self.ana, caso=f'c{chamado.pk}').context['aberto']['atos'][0]['ocultos']
```

### A-3 — Montagem do caso de competência

Restaurar o dicionário incompleto reproduz o `KeyError: 'posto'` de x_8 (`app/chamados/tests/test_resolver_decide.py:1102`, `app/chamados/services/resolver.py:209`).

Antes

```python
with patch.object(resolver, 'chamados_por_lado', return_value={chamado.pk: 'resolver'}):
```

Depois

```python
caso = {'chave': f'c{chamado.pk}', 'chamado': chamado, 'colab': self.ana,
        'dia': dia, 'dias': [dia], 'motivo': motivo, 'lado': 'resolver', 'resposta': ''}
contados = {caso['chave']: ['resolver', motivo]}
with patch('chamados.views_resolver.resolver.da_pessoa', return_value=([caso], 0, contados)):
```

### A-4 — Direção dos imports

O contrato existente falha na BASE pelos imports de ponto no topo (`app/core/tests/test_contract_direcao_a16.py:112`).

Mutante em `app/chamados/views_resolver.py:67,141,142`. Retirar os imports locais.

```python
from ponto.janelas import janela_anterior
```

```python
from ponto.janelas import janela_fechamento
from ponto.services.he_pendente_lavrado import competencias_a_lavrar
```

Restaurá-los no topo.

```python
from ponto.janelas import janela_anterior, janela_fechamento
from ponto.services.he_pendente_lavrado import competencias_a_lavrar
```

### A-5 — Período automático

Na BASE falta o campo `periodo_automatico`. O RED confere abertura limpa, data explícita igual ao início, ver todos, dia legado, somente Até e data inválida descartada (`app/chamados/tests/test_resolver_lista.py:107`).

Mutante do servidor em `app/chamados/views_resolver.py:80`.

Antes

```python
    return leitura, '1' if ver_todos else '', inicio, periodo_automatico
```

Depois

```python
    return leitura, '1' if ver_todos else '', inicio, False
```

Mutante do template em `app/templates/chamados/resolver.html:45`.

Antes

```django
{% if not periodo_automatico %} hidden{% endif %}
```

Depois

```django
{% if request.GET.de_data or request.GET.ate_data or request.GET.dia %} hidden{% endif %}
```

O caso da data inválida distingue os dois comportamentos (`app/chamados/tests/test_resolver_lista.py:110-116`).

Mutante da troca sem recarga em `app/templates/chamados/resolver.html:44`.

Antes

```django
{% if periodo_abertura_no_recorte %}
```

Depois

```django
{% if periodo_automatico %}
```

A data explícita igual ao início perderá o elemento oculto que a navegação utiliza (`app/chamados/tests/test_resolver_lista.py:108,116`, `app/core/tests/test_smoke_resolver_lista.py:144`).

### A-6 — Linha entre as pessoas

A BASE tinha a borda no `tr` de uma tabela com `border-collapse:separate`. O RED mede a borda da célula da segunda pessoa (`app/core/tests/test_smoke_resolver_lista.py:92`).

Mutante em `app/templates/chamados/resolver.html:7`.

Antes

```css
#tela-resolver [data-caixa-lista] tbody tr[data-pessoa] > td { border-top:1px solid #f1f5f9; }
```

Depois

```css
#tela-resolver [data-caixa-lista] tbody tr[data-pessoa] { border-top:1px solid #f1f5f9; }
```

## Conferência

- AST dos 11 arquivos Python alterados e sintaxe V8 da sonda modificada conferidos (`app/chamados/views_resolver.py:65`, `app/core/tests/test_smoke_resolver_lista.py:66`).
- Inspeção estática dos imports da view e dos dois services concluída. Nenhum import de ponto no topo nesses três arquivos (`app/chamados/views_resolver.py:32`, `app/chamados/services/resolver.py:16`, `app/chamados/services/resolver_caso.py:15`).
- Execução dos testes, mutantes, navegador, suíte, desempenho e caso de origem em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/tests/test_resolver.py:42 e app/chamados/views_resolver.py:65, testemunha=casos_de_chamado + janela_anterior, RED=app/chamados/tests/test_resolver_lista.py:102,107 e app/core/tests/test_smoke_resolver_lista.py:92, quem-mais-le=filhas da Cena e lista/gaveta da Resolver, juizes novos=0, padrao=Single Source of Truth (app/docs/GLOSSARIO.md:11).

## 27/12 03:59 · sessao 2d642f25bf3b · EC141-JORNADA-42H-1012-1110 · censo · origem=Code

RESUMO: achado | classe e | proximo: perguntar pelos leitores do texto da linha | onde: app/escala/views.py:253

**Classe (e) — NÃO PERGUNTADO.** Falha de quem formulou as perguntas, conforme `.claude/skills/cura-e-selos/SKILL.md:59-62`.

### Prova nos anexos

- **x_2, pergunta 4:** “o filtro e a contagem de pessoas leem a mesma soma e o mesmo universo”. O tema perguntado era o filtro de carga. (`x_2_pergunta_da_primeira.md:16`).
- **x_3, resposta 4:** “Conforme na estrutura, sujeito aos bloqueios 1 e 2.” O verificador examinou a soma, os vínculos, os ativos e a contagem. (`x_3_resposta_da_primeira.md:79-87`).
- **x_4, pergunta 2:** “criar, editar, filtro, contador, previa do assistente e aviso do vinculo dizem o mesmo?”. A pergunta trata das folgas conhecidas com horas indeterminadas. (`x_4_pergunta_da_releitura.md:10`).
- **x_5, resposta 2:** “Não identifiquei quebra ou ocultação causada pela combinação de minutos indeterminados com `fora=True`.” (`x_5_resposta_da_releitura.md:49`).
- **x_6, triagem:** os seis achados registrados não incluem a busca por nome. (`x_6_triagem.md:2-7`).

O defeito estava ao alcance do verificador. O template acrescenta texto à linha, o leitor recolhe esse texto e a busca aceita correspondência por substring. O efeito sobre a busca nominal ficou sem pergunta específica. (`app/templates/escala/_tipos_resultado.html:19,45`; `app/escala/views.py:119-151,235-270`).

### Pergunta que faltou

Quem lê o texto renderizado da linha alterada e que regressões podem surgir nas buscas, filtros e demais consumidores quando o texto novo coincide total ou parcialmente com termos que antes identificavam outros elementos?

## 27/12 03:55 · sessao 99712dc67e8f · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte, seguido do opus verificador | onde: app/core/tests/smoke_processo.py:73

- **F-1.** Removida a condição que impedia o prazo vencido de prevalecer. O teste antigo foi preservado. `app/core/tests/smoke_processo.py:73`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:150`.
- **F-2.** `_espera_grupo` preservada. O epílogo restaura o `__context__`, pois o `raise ... from` da espera também o substitui. `app/core/tests/smoke_processo.py:80`, `:113`.
- **F-3.** Separados os casos de erro do `communicate` antes e depois do prazo. Ambos conferem a causa da falha da espera. `app/core/tests/test_smoke_processo_prazo.py:181`, `:203`.
- **F-4.** Precedência aferida no epílogo, conforme as combinações abaixo. `app/core/tests/smoke_processo.py:71`.
- **F-5.** Fieldset permanente, com trava herdada pelos campos e pelo envio. No HTMX, `dr` coleta os valores antes de `sr` aplicar a trava. `onload` e `onerror` chamam `lr` para removê-la, inclusive em resposta HTTP de erro. `app/templates/ponto/partials/_troca_de_plantao.html:24`, `:43`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
- **F-6.** Sonda nas duas cascas com conferência de 28/12, resposta de 26/12 retida, clique bloqueado, destravamento com frases novas e verificação do console. Esperas migradas para `matches(':disabled')`. `app/ponto/tests/test_o10d_troca_no_navegador.py:90`, `:189`, `app/core/tests/test_smoke_resolver_portas.py:1069`, `:1130`.

**F-4 — Combinações**

| Prazo | Communicate | Espera do grupo | Resultado esperado |
|---|---|---|---|
| Vigente | Sucesso | Sucesso | CompletedProcess |
| Vigente | Sucesso | Falha | Erro da espera |
| Vigente | Falha | Sucesso | Erro original |
| Vigente | Falha | Falha | Erro original, espera na causa |
| Vencido | Sucesso | Sucesso | Prazo |
| Vencido | Sucesso | Falha | Prazo, espera na causa |
| Vencido | Falha | Sucesso | Prazo, erro original no contexto |
| Vencido | Falha | Falha | Prazo, erro original no contexto, espera na causa |

Fonte comum: `app/core/tests/smoke_processo.py:65`, `:73`, `:89`, `:113`.

Partida do alarme falha: prevalece o erro de partida, com eventual falha da espera do grupo na causa. `app/core/tests/smoke_processo.py:59`.

Construção do Popen ultrapassa o prazo: o chamador recebe a falha de prazo. `app/core/tests/smoke_processo.py:32`.

**RED-CERTO — Mutantes previstos**

- Caso A: substituir `raise erro_original from erro_espera` por `raise`. O teste recebe o erro da espera em lugar do `OSError`. `app/core/tests/test_smoke_processo_prazo.py:181`.
- Caso B: restaurar `and sys.exception() is None`. O teste recebe `OSError`. Remover apenas a restauração do contexto também derruba sua asserção de identidade. `app/core/tests/test_smoke_processo_prazo.py:203`, `:224`.
- Navegador: restaurar o seletor `#troca-confirmar` provoca o erro de console na primeira conferência. Cortar a herança permite o clique durante a resposta retida. `app/ponto/tests/test_o10d_troca_no_navegador.py:100`, `:189`.

**Ajuste adicional necessário:** migrado o selo estrutural existente, que exigia expressamente o predicado antigo. Acrescentado o mutante que o restaura. `app/core/tests/test_selo_smoke_processo.py:1009`, `:2263`.

Sintaxe Python e `git diff --check` conferidos. Sintaxe JavaScript [nao verificado], pois Node está ausente. RED, mutantes, suíte e navegador permanecem [nao verificado], para certificação pelo Code. [nao verificado]

## 27/12 03:55 · sessao 0978183be3b9 · GAVETA-CARREGA-UMA-VEZ-SO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:124

### Decisões

- **G-1.** Ouvinte global retirado integralmente. `app/templates/core/_drawer_generico.html:135`.
- **G-2.** Processamento explícito da abertura, Espelho e Férias preservado. Nenhuma dependência do ouvinte encontrada na leitura estática. `app/templates/core/_drawer_generico.html:40,178,191`.
- **G-3.** Histórico conferido. A causa provável está descrita abaixo. `5bbb8475a^:app/templates/core/_drawer_generico.html:25`.
- **G-4.** Quatro percursos escritos pela porta HTTP existente, com ambas as cascas e espera pela conclusão dos XHRs e do settle. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:39,71,124,171,199,266`.
- **G-5.** Mutantes descritos abaixo. Mordida efetiva [nao verificado].
- **G-6.** Comentário da gaveta e nota do selo anterior atualizados. Asserção preservada. `app/templates/core/_drawer_generico.html:35`, `app/holerite/tests/test_selo_previa_lote.py:15,43`.

### G-2 — Censo de HTML recebido do servidor

| Inserção | Processamento explícito | Dependia do ouvinte |
|---|---|---|
| `app/templates/core/_drawer_generico.html:34` | Sim, linha 40 | Não |
| `app/templates/core/_drawer_generico.html:125` | Não | Não |
| `app/templates/core/_drawer_generico.html:176` | Sim, linha 178 | Não |
| `app/templates/core/_drawer_generico.html:191` | Sim | Não |
| `app/templates/core/dashboard2.html:22,40` | Sim | Não |
| `app/templates/core/dashboard2.html:181` | Não | Não |
| `app/templates/chamados/partials/_js_resolver.html:258` | Sim, linha 276 | Não |
| `app/templates/chamados/partials/_js_resolver.html:560` | Não, fragmento usado para leitura | Não |
| `app/templates/chamados/painel_gestao.html:567` | Sim, linha 582 | Não |
| `app/templates/chamados/partials/_busca_arquivados.html:70` | Não | Não |
| `app/templates/chamados/partials/_meus_arquivados.html:50` | Não | Não |
| `app/templates/colaboradores/partials/painel_situacional.html:183` | Sim, linha 184 | Não |
| `app/templates/colaboradores/partials/_gaveta_posto_script.html:44,143,180,231,258` | Não | Não |
| `app/templates/colaboradores/vincular.html:154` | Sim, linha 163 | Não |
| `app/templates/colaboradores/vincular.html:187` | Não | Não |
| `app/templates/colaboradores/partials/agenda_edit_dia.html:225` | Não | Não |
| `app/templates/colaboradores/partials/agenda_modal.html:232,262` | Não | Não |
| `app/templates/colaboradores/fila_solicitacoes_beneficio.html:125` | Não | Não |
| `app/templates/ponto/fechamento.html:365` | Não | Não |
| `app/templates/ponto/ausencias.html:248` | Não | Não |
| `app/templates/ponto/turnos_abertos.html:139` | Não | Não |
| `app/templates/ponto/tipos_ausencia.html:67` | Não | Não |
| `app/templates/ponto/fila_justificativas.html:150` | Não | Não |
| `app/templates/core/config/usuarios_ad.html:115` | Não | Não |
| `app/templates/core/partials/_supervisores_script.html:233` | Não | Não |
| `app/static/js/live-cell.js:46` | Não, instalação própria na linha 51 | Não |
| `app/static/js/hasner-icons.js:51` | Não, SVG estático | Não |

As inserções manuais acima não disparam `htmx:afterSwap`. O `insertAdjacentHTML` encontrado insere um ícone definido localmente. `app/templates/relatorios/espelho_pdf_avulso.html:142`. Dependência indireta em execução [nao verificado].

### G-3 — Histórico

O commit `5bbb8475a`, de 04/09, registra o incidente de 27/08 e introduz o processamento explícito da abertura da gaveta. Seu pai já processava o conteúdo recebido pela aba Férias, mas deixava sem processamento o conteúdo recebido pela abertura genérica. A causa provável do botão mudo era a ausência de processamento nesse último caminho. `5bbb8475a^:app/templates/core/_drawer_generico.html:25,85`.

Hoje a abertura e a aba Férias processam seus respectivos fetches. Os swaps subsequentes são processados pelo próprio HTMX. `app/templates/core/_drawer_generico.html:40,191`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`. O caminho exato do incidente histórico [nao verificado].

### G-4/G-5 — REDs e mutantes

| Teste | Defeito plantado que deve derrubá-lo | [nao verificado]
|---|---|
| Resolver, abertura e releitura — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:124` | Restaurar o ouvinte original. A contagem exigida é de dois GETs de calendário, um por carregamento. |
| Painel Situacional — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:171` | Restaurar o ouvinte original. A contagem exigida é de dois GETs de cada rota, um por abertura. |
| Férias — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:199` | Retirar `htmx.process(contf)` da aba Férias. A primeira correção deixa de emitir o POST HTMX. Impedir o processamento nativo do `outerHTML` deve derrubar a segunda correção. |
| Menu do dia — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:266` | Restaurar o ouvinte original. O teste digita durante o primeiro swap e exige que o mesmo menu e texto sobrevivam às cargas subsequentes. |

**Particularidade de G-5.** Retirar somente `htmx.process(corpo)` provavelmente permite que o percurso de Férias passe, pois a aba possui seu próprio processamento. A abertura genérica é exercitada pelos percursos Resolver e pelo selo anterior. `app/templates/core/_drawer_generico.html:40,191`, `app/holerite/tests/test_selo_previa_lote.py:43`. Resultado dos mutantes [nao verificado].

Central e Lista de Colaboradores declaram `base.html` diretamente. Para exercitar `base_app.html`, o teste adapta apenas o template pai durante o render, seguindo o precedente existente. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:117`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:75`.

**Verificação estática:** sintaxe Python via AST, sintaxe JavaScript via V8 e diff sem erros de whitespace. Apenas os três arquivos autorizados alterados. RED, navegador, mutantes e suite [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/core/_drawer_generico.html:135, testemunha=app/core/tests/vendor/htmx-1.9.10.min.js:1, RED=app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:124, quem-mais-le=censo G-2, juizes novos=0, padrao=processamento nativo HTMX.

## 27/12 03:49 · sessao 453e01f6e945 · GESTAO-DE-CAMPO-PAGINA-UNICA · leitura · origem=Code

RESUMO: mesma classe em B1, B3 e B4; dois bloqueios | proximo: volta 2/2, corrigir a fronteira da releitura | onde: app/templates/core/partials/_supervisores_script.html:212

**1. Mesma classe?**

- **B1 × B3 — Sim.** B1: “a releitura conserva o seletor antigo”. B3: “os postos passam a apresentar botões”, mas o script correspondente está ausente. Ambos decorrem da atualização parcial do estado da página. `x_1_laudo_1.md:5`, `x_2_laudo_2.md:5`, `app/templates/core/partials/_supervisores_script.html:212-219`.
- **B1 × B4 — Sim.** B1 deixa a praça desatualizada. B4 registra que o supervisor “permanece ausente do Histórico aberto”. São componentes dependentes do servidor que escapam da releitura. `x_2_laudo_2.md:9`, `app/templates/core/painel_campo.html:9-14`.
- Disparam os dois gatilhos do LAÇO, por arquivo e por classe. `CLAUDE.md:217-227`.

**2. Quanto afeta?**

- 745 contas ativas, 26 autorizadas a abrir a tela, zero dessas sem `ver_postos`. A quantidade de acessos efetivos e de contas sem `ver_cadastro` é [nao verificado]. `x_3_medida_contas.txt:3`, `app/core/views_painel_campo.py:121`.
- Impacto declarado no aval: 216 postos, zero colaboradores e zero minutos. Medição por competência, dinheiro errado já exportado e ocorrência efetiva de B3/B4 em produção: [nao verificado]. `x_4_aval_da_obra.txt:3`, `app/docs/BACKLOG.md:3057`.
- O aval expressamente determina que a pergunta (2) seja registrada sem barrar esta obra de produto. `x_4_aval_da_obra.txt:3`, `CLAUDE.md:213-214`.

**3. Veredito por achado**

- **B3 — Bloqueia.** O cadastro permite que outro administrador acrescente um grupo à conta staff pela rota de vínculo de setor. O grupo TI padrão reúne as três permissões necessárias. `app/core/urls.py:87`, `app/core/views_usuarios.py:191-206`, `app/colaboradores/mixins.py:315-325,365-375`.
- A ligação passa pela rota real de gravação. O GET posterior recalcula `abre_posto`, entrega os botões, mas a releitura substitui somente as regiões marcadas. A função chamada no clique continua ausente. `app/core/urls.py:55-56`, `app/core/views_painel_campo.py:121`, `app/templates/core/painel_campo.html:14`, `app/templates/core/partials/_supervisores_script.html:212-216,331`.
- A gaveta já possui sua própria autorização no servidor. A sequência tem produtor de produção; sua reprodução executada está [nao verificado]. A sonda de hoje demonstra frequência inicial zero para a condição específica do laudo, sem demonstrar impossibilidade futura. A dúvida bloqueia. `app/colaboradores/views.py:707-713`, `CLAUDE.md:167-171`, `app/docs/LEIS-UI.md:39-41`.

- **B4 — Bloqueia.** `gravar()` torna inerte somente `#quadros-supervisores`. A barra permanece acionável e chama diretamente `abrirDrawer()`. `app/templates/core/partials/_supervisores_script.html:5,165-195`, `app/templates/core/painel_campo.html:9-11`, `app/core/views_painel_campo.py:58-59`.
- O GET do Histórico pode acontecer antes do commit que cria `LigacaoConta`. Após o commit, os quadros são relidos e o Histórico permanece com o HTML anterior na gaveta. `app/core/views_supervisao_campo.py:249-260`, `app/colaboradores/services/estrutura.py:392-415`, `app/core/atos_de_gestao.py:599-633`.
- Fechar e reabrir pelo atalho dispara outro GET e apresenta a lista atualizada, incluindo a nova ligação para o dia correspondente. `app/templates/core/_drawer_generico.html:12-27,87-92`, `app/core/views_painel_campo.py:73-100`.
- A reversibilidade reduz a gravidade. O defeito pertence ao caminho obrigatório da fatia e tem produtor nas portas reais. A reprodução executada está [nao verificado]. Decide o PRINCÍPIO, `CLAUDE.md:166-174`, e o aval, `x_4_aval_da_obra.txt:11`.

**4. Conserto na origem e custo**

- **(i) Acrescentar regiões.** Hoje são seis regiões descobertas pelo DOM, com troca em cinco linhas. Acrescentar o script como região não garante sua execução; o Histórico é servido por outro GET e mora fora da página. Exigiria tratamento específico dos dois componentes. Três testes mínimos, B1, B3 e B4. Preserva boa parte dos filtros, mas continua expondo perdas de foco nas substituições. `app/templates/core/partials/_supervisores_script.html:212-230`, `app/templates/core/_drawer_generico.html:12-27`.
- **(ii) Trocar uma unidade inteira de conteúdo da Gestão de campo.** Manter os controladores carregados uma vez, inclusive o da gaveta, e restaurar o estado local após substituir o conteúdo vindo do servidor. Incluir a disponibilidade da barra na mesma fronteira de gravação/releitura. É a solução que fecha a classe.
  - A alteração alcança as 40 linhas de `reler()` e as referências/eventos da raiz. Foco, criação aberta, conta escolhida, filtros e praça válida precisam de restauração explícita. `app/templates/core/partials/_supervisores_script.html:5-9,64-86,201-240,291-361`.
  - Estimativa de 60–100 linhas modificadas [nao verificado]. Seis grupos de testes, especificados abaixo. [nao verificado]
- **(iii) Tornar a barra inerte durante a gravação e releitura.** Mudança pequena no trecho de 35 linhas de `gravar()`. Resolve a abertura concorrente de B4, mas B3 continua possível. Dois testes mínimos, bloqueio por clique/teclado e liberação após sucesso/erro. Preservar o aviso acessível e impedir a barra de limpar filtros durante a operação. `app/templates/core/partials/_supervisores_script.html:165-199,428-450`.

A cura da classe é **(ii), incorporando a proteção temporal de (iii)**. O Histórico conserva sua porta existente, com abertura após concluída a gravação; impedir também que uma lista já aberta atravesse uma gravação. Aplicam-se L-001 e L-123, `app/docs/LEIS.md:59,146`, e a proporcionalidade de `CLAUDE.md:179-184`.

**5. Decisão**

`DECIDIDO PELA LEI L-001: continuar, volta 2 de 2, com a cura da fronteira de releitura | contestavel`

Cabe no teto do aval. Novo bloqueio encerra a obra e devolve ao Ronald. `CLAUDE.md:277-281`, `x_4_aval_da_obra.txt:13`.

**6. Contrato da última volta**

ARQUIVOS previstos:

- `app/templates/core/painel_campo.html:7-20`, `app/templates/core/partials/_supervisores_quadros.html:17-85`, `app/templates/core/partials/_supervisores_script.html:165-240,291-450`.
- `app/core/views_painel_campo.py:48-60`, para integrar o atalho à proteção da tela. Preservar as restrições do aval sobre gaveta, permissões e rotas. `x_4_aval_da_obra.txt:14`.

**Dois REDs novos e quatro regressões a conferir/ampliar:**

1. B3: conceder e retirar permissões pela porta de cadastro entre duas leituras; verificar o clique efetivo na gaveta. `app/core/tests/test_painel_campo_postos.py:145`.
2. B4: tentar abrir Histórico antes do commit da ligação, depois concluir e abrir a lista atualizada. Apenas atrasar a resposta de um POST já gravado não reproduz o caso. `app/core/tests/test_smoke_supervisao_campo.py:470-481,756`.
3. Praça desaparecida e praça escolhida manualmente. `app/core/tests/test_smoke_supervisao_campo.py:626-682`.
4. Releitura pela gaveta, preservando criação aberta, foco, conta ainda livre e busca. `app/core/tests/test_smoke_supervisao_campo.py:810`, `app/templates/core/partials/_supervisores_script.html:213-230`.
5. Caso de origem nas duas larguras e cascas, incluindo filtros, marcações, Histórico e retorno. `app/core/tests/test_smoke_supervisao_campo.py:756-788`.
6. Respostas fora de ordem, erro e liberação dos controles após a última releitura. `app/core/tests/test_smoke_supervisao_campo.py:857-928`.

**Pergunta obrigatória ao verificador:** todo componente cujo conteúdo ou disponibilidade depende do servidor está coerente após cada porta de gravação e após a mudança pela gaveta? O que ficou fora da unidade substituída, por qual motivo e com qual garantia? `CLAUDE.md:24-25,222-227`, `app/templates/core/partials/_supervisores_script.html:165-240,419-425`.

Caso de origem executado nesta leitura, tempos comparativos e resultado dos novos REDs: [nao verificado].

## 27/12 03:48 · sessao d5f304cdaefb · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os seis testes e confirmar D5 por subcaso | onde: app/folha/tests/test_smoke_gestao_folha.py:1045

- **D1.** Escapei rótulo e cor na expressão regular. Continua cobrando a correspondência entre legenda e LED na barra inicial e OOB. Mutante: trocar a cor ou omitir um LED. `test_gestao_folha.py:868-876`.
- **D2.** Atualizei o texto esperado para `▸ PESSOA 10 sem posto sem escala`. Continua barrando responsável indevido. `_gestao_lista.html:27-39`, `test_gestao_folha.py:200`.
- **D3.** Corrigi a comparação da legenda em maiúsculas. Percorri a sequência restante e preservei as cobranças de geometria, navegação e conteúdo. Mutante: remover a legenda ou o PDF. `_retrato_legenda.html:27`, `test_smoke_gestao_folha.py:310-555`.
- **D4.** As cinco negativas agora verificam o botão e a chamada da prévia. Mutante: remover a guarda de `editar_folha` ou de empresa única. `gestao.html:87`, `views_gestao.py:133`, `test_gestao_txt.py:86-97`.
- **D5.** Identifiquei outro defeito da fixture. O evento `formdata` reescreve `contexto_volta`, provocando a recusa indevida do POST pelo servidor de teste. Isso explica como arquivo e HE ficam aguardando conteúdo que nunca chega, enquanto recusa aguarda navegação que não ocorre. Corrigi a comparação sem perder campos do formulário ou do recorte, desativei o service worker exclusivamente no HTML servido e substituí a espera periódica por eventos. Os 12 subcasos individuais do anexo permanecem [não verificado], pois faltam seus identificadores e pedidos. `gestao.html:58-93`, `_posicao_volta.html:99-101`, `test_smoke_gestao_folha.py:953-1056`. Mutantes: restaurar a comparação literal do envelope, perder um filtro ou permitir POST duplicado. [nao verificado]
- **D6.** Preservadas as cobranças anteriores, incluindo permissões, endereço, feedback, conteúdo do arquivo, unicidade do POST e ausência de pedidos indevidos, nos três arquivos indicados acima.
- **D7.** R8 cobra os quatro endereços nas duas páginas. O mutante `m_pagina_perde_o_recorte`, retirando o recorte de `fragmento_pagina`, passa a encontrar uma asserção específica para o campo perdido. `_gestao_lista.html:58-60`, `views_gestao.py:110`, `test_gestao_folha.py:609-626`.

**Conferência estática:** somente os três arquivos de teste alterados. Sintaxe Python e `git diff --check` passaram. Suíte, navegador e morte dos mutantes [não verificado], conforme o rito solicitado. [nao verificado]

## 27/12 03:48 · sessao fc7c606ce555 · CENTRAL-DE-ACAO-LISTA · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: autorizar o miolo e medir a vazao do escritor | onde: app/ponto/services/gestao_he.py:428

**Conferência do aval.** O desenho respeita a célula soberana, o escritor único e o padrão O-PROJECOES. A fatia 2 da lista segue autorizada. A ampliação para a gaveta espera a resposta de Ronald. O aval atual permite em `ponto/` e `folha/` somente acrescentar avisos. Curas de leitura nesses caminhos exigem autorização própria. (x₁, itens 1, 2, 4; x₃, item 6; `CLAUDE.md:19-32`; `app/docs/PLANO-PADROES.md:11`; `app/docs/CORTES.md:2175`.)

## a) O que a gaveta mostra

A numeração dos atos abaixo segue a ordem dos 31 registros do x₅, seção 3.

**Comum aos casos**

| Pedaço | Fonte | Atos do x₅ que o alteram |
|---|---|---|
| Pessoa, posto, escala, período | `app/chamados/views_resolver.py:199-252` | 21–27 |
| Outros casos, motivos, dias, ordem, entregues e próxima pessoa | `app/chamados/services/resolver.py:123-210,258-262` | 1–31 e relógio |
| Previsto, batido, faltas, marcações cruas, retratadas e GPS | `app/chamados/services/resolver.py:218-256` | 1–4, 8–15, 19, 21–25 |
| Respostas, perguntas do dia e respectivas datas | `app/chamados/services/resolver.py:147-166,236-247` | 9–14 |

**Batida**

| Pedaço | Fonte | Atos |
|---|---|---|
| O que falta, inclusive intervalo ou dia inteiro | `_o_que_falta`, `app/chamados/services/resolver_caso.py:57-68` | 1–4, 8–15 |
| Fala, horário, plausibilidade, confirmar, corrigir, recusar | `_da_pergunta`, `app/chamados/services/resolver_caso.py:70-101` | 10–14 |
| Exceção, horário tentado, anuência e aprovação | `app/chamados/services/resolver_caso.py:261-268`; `app/chamados/views_resolver.py:256-271` | 1, 5, 6, 8 |

**GPS**

| Pedaço | Fonte | Atos |
|---|---|---|
| Hora, distância, localização ausente, mapa, coordenadas e raio | `_do_gps`, `app/chamados/services/resolver_caso.py:104-121`; `app/templates/chamados/partials/_resolver_pessoa.html:61-76` | 1, 2, 5, 8, 24 |
| Ocorrências, explicações, aceitar ou recusar | `app/chamados/services/resolver_caso.py:269-271`; `app/chamados/services/acoes_chamado.py:221,301` | 2, 6, 8; extras 32 e 34 |

**Escala**

| Pedaço | Fonte | Atos |
|---|---|---|
| Classe, evidência, proposta, âncora e destino | `_da_escala`, `app/chamados/services/resolver_caso.py:193-231`; `app/chamados/services/proposta_no_fio.py:36-94` | 1–4, 8, 21–25; extras 33 e 36 |
| Aceitar folga, corroborar, realocar, aplicar, recusar, trocar plantão | `app/chamados/services/resolver_caso.py:200-231`; `app/chamados/services/proposta_no_fio.py:124-177` | 3, 6, 21, 22; extras 33 e 36 |

**Ausência**

| Pedaço | Fonte | Atos |
|---|---|---|
| Tipo, dias cobertos, trabalho/folga, situação e documento | `_da_ausencia`, `app/chamados/services/resolver_caso.py:129-172` | 3, 4, 19–22, 25 e relógio |
| Aviso, horários parciais, aprovar/rejeitar | `app/chamados/services/resolver_caso.py:174-189` | 19, 20; extra 37 |

**Pedido**

| Pedaço | Fonte | Atos |
|---|---|---|
| Assunto, descrição, abertura e últimas cinco mensagens | `app/chamados/services/resolver.py:78-84`; `app/chamados/services/resolver_caso.py:243,276-293` | 5–8, 11; extra 32 |
| Responder, encerrar ou cobrar | `app/chamados/services/resolver_caso.py:124-127,276-293` | 6, 10–14; extra 32 |

**HE**

| Pedaço | Fonte | Atos |
|---|---|---|
| Minutos excedentes, pontas e previsto/batido | `app/chamados/services/resolver_he.py:56-75` | 1–4, 16–19, 21–25 |
| Calendário, competência, estados, autorização e ciência individual/coletiva | `app/chamados/services/resolver_he.py:20-89` | 16–18, 28–31, relógio; extra 35 |

**Outros**

| Pedaço | Fonte | Atos |
|---|---|---|
| Assunto, descrição, perguntas, conversa, resposta e cobrança | `app/chamados/services/resolver_caso.py:233-294` | 5–14; extra 32 |

**Atos adicionais encontrados.** A conta passa de 31 para pelo menos 37 grupos de atos, além do relógio.

- 32. Acrescentar mensagem ou nota sem mudar estado. `app/chamados/services/nota.py:75-113`.
- 33. Recusar proposta de escala. `app/escala/services/propositor.py:705-721`.
- 34. Tornar alerta GPS obsoleto diretamente. `app/ponto/management/commands/reconciliar_alertas_geofence.py:52`.
- 35. Alterar o cadastro da empresa, incluindo limite de HE e início da competência. `app/colaboradores/models.py:82`; `app/colaboradores/services/estrutura.py:20`; `app/colaboradores/views.py:597-634`.
- 36. Corroborar, desfazer e atualizar a régua de confiança. `app/escala/regua_defesa.py:645-753`.
- 37. Alterar catálogo de tipos de ausência. `app/ponto/services/ausencia.py:2027-2053`.
- Anexar documento tem porta própria e entra explicitamente na prova do ato 19. `app/ponto/services/ausencia.py:1214-1237`.

**Limite do desenho.** O calendário de HE mostra dias decididos que já saíram da lista. O espelho mostra dias sem caso, rubricas, feriados, batidas e decisões. Uma linha por caso da lista não representa integralmente esses dias. (`app/chamados/services/resolver_he.py:44-54`; `app/colaboradores/services/calendario.py:943-985`.)

**Decisão técnica.** Montar os casos e seus dias pelo JSON da matriz. Completar os dias decididos de HE pela fonte viva e conservar a requisição do espelho, que já é independente. Evitar repetir uma competência inteira dentro de cada caso. (`app/templates/chamados/partials/_resolver_pessoa.html:154-158`; x₁, item 1.)

## b) O que não pode ser copiado

**Depende de quem olha**

- Acesso à Resolver, empresas, visualização de HE e autorização. `app/chamados/views_resolver.py:38-42,220-225`; `app/chamados/views.py:846-858`.
- Aprovação de exceção, documento e decisão de ausência, editar escala, troca, cobrança e restrição por departamento. `app/chamados/services/resolver_caso.py:157-229,263-291`.
- Espelho, retratação, justificar, materializar saída, encerrar silêncio, editar dia e cobrar. `app/colaboradores/views.py:2205-2259`.
- Guardar fatos e referências. Montar permissões, formulários, botões, CSRF e seleção do caso na requisição. Escopo individual por empresa ainda [nao verificado]. `app/chamados/views_resolver.py:199-252`; x₄, seção 7.

**Depende do relógio**

- Esperando há, silêncio e vencimento. Guardar abertura, resposta e `silenciado_ate`, calcular na leitura. `app/chamados/services/verbos.py:30-57`.
- Competência corrente, janela HE, vida da pergunta e turno encerrado. Guardar datas e prazos dos fatos, consultar os juízes com o relógio comum. `app/ponto/services/gestao_he.py:437-493`; `app/chamados/juizes.py:936-976`.
- Ausência indeterminada, proposta de escala e vencimento de sua recusa. Guardar datas originais, calcular extensão e janela na leitura. `app/chamados/services/resolver_caso.py:161-172`; `app/escala/services/propositor.py:382-416,693-702`.
- As mudanças temporais que alteram colunas de filtro também acionam o escritor pelo passo do relógio. (x₁, item 3.)

**Saúde e texto livre**

- Ausência guarda exclusivamente tipo, dias, situação e booleano de documento. CID, descrição médica, arquivo, URL, formato e horários parciais permanecem na origem. `app/ponto/models.py:773-785`; `app/chamados/services/resolver_caso.py:157-189`.
- Campo sorrateiro: `Chamado.descricao` recebe a descrição da ausência. `app/ponto/services/ausencia.py:964-999`.
- Outros campos perigosos: `assunto`, `titulo`, `resposta`, `frase`, `fala`, `pergunta`, `conversa`, `motivo_anuencia`, `evidencia`, `aviso`, `proposta.evidencia_texto`, `resposta_display` e rótulos de confirmação. `app/chamados/services/resolver_caso.py:77-98,206-279`; `app/chamados/services/resolver.py:152-166,236-247`.
- Também excluir `contexto_json` integral, formulários prontos e dados opacos de objetos. Gerar `contexto_visto` e `resposta_vista` na hora. `app/chamados/services/acoes_chamado.py:34-45`.
- Resposta por PK de `PerguntaDisputa` e data, respeitando destino ou pai pelo `chamado_que_lista`. Conversa por `FollowupChamado` ligado ao chamado. `app/chamados/services/fio.py:98-119`; `app/chamados/models.py:1887-1894`.
- Custo observado de `com_resposta`, em lote: 49 ms/2 consultas sem filtro, 1 ms/0 em HE, 57,3 ms/2 em Batida. Custo isolado dos textos do caso selecionado [nao verificado]. (x₂, vez 1.)

## c) Quanto custa refazer uma linha

Parcelas independentes da primeira execução do x₂. `PREPARO_GAVETA` excluído.

| Modo | Miolo observado do caso escolhido | Tempo | Consultas | Linhas SQL |
|---|---|---:|---:|---:|
| Sem filtro | Dia + caso | 0,2096 s | 18 | 2.015 |
| Batida | Dia + caso | 0,1897 s | 46 | 956 |
| HE | Dia + HE do caso | 0,1498 s | 8 | 1.515 |
| HE | Incluindo leitura do calendário inteiro | 0,2307 s | 36 | 1.552 |

São aproximações do custo individual. A HE depende dos minutos e pontas do retrato. Seu custo marginal reaproveitando a leitura do escritor, o custo de escrita e os casos com múltiplos dias estão [nao verificado]. (`app/chamados/services/resolver_he.py:20-75`; x₂.)

**O excesso da leitura atual**

| Parcela | Custo sem filtro / HE / Batida |
|---|---|
| Pendência geral HE | 0,078 / 0,087 / 0,069 s |
| Todos os casos da pessoa | 1,919 / 2,151 / 1,781 s |
| HE dentro dessa leitura | 1,102 / 1,527 / 0,991 s |

A HE enriquece 6 retratos com 6.557 dias e 895 cadastros, mesmo quando a pessoa não possui caso HE no filtro Batida. (x₂; `app/ponto/services/gestao_he.py:428-435`.)

**A virada de turno ainda não está demonstrada.** O x₂ registra 24.074 avisos em sete dias, mediana 3/min, p95 25/min, pico 193/min, 246 pendentes. Espera mediana 41,4 s, p95 112,5 s, p99 3.560 s, máximo 93.532 s.

- Pico de 193 avisos e 193 células entre 10 pessoas. Quantas linhas da matriz cada aviso invalida [nao verificado]. (x₂.)
- Com `k` linhas por aviso, o orçamento serial é `60 ÷ (193 × k)` = **0,311/k s por linha**. O consumidor atual tem prazo de 45 s, equivalente a **0,233/k s**, antes dos demais trabalhos. `app/chamados/reconciliador.py:1544,1654-1740`.
- Uma linha por aviso consome 36,6–44,5 s/min pelos custos acima. Duas consomem 73,2–89,1 s/min. Refazer a gaveta inteira por aviso consumiria pelo menos 350 s/min. (x₂.)
- Decisão técnica de reunir chaves afetadas pelo mesmo lote e compartilhar leituras equivalentes. Medir quantidade de linhas por aviso, escrita, confirmação e vazão conjunta na rajada de 193/min. (`app/chamados/reconciliador.py:1683-1737`; x₃.)

**Leituras a curar antes de ampliar o escritor**

| Leitura | Custo observado | Quem mais usa / caminho |
|---|---|---|
| `enriquecer`, filtrar pessoa antes, corrigir carga de cadastro | 0,942–1,447 s, 922 consultas | Gestão e atos HE; **ponto/**. `app/ponto/services/gestao_he.py:61,234-435`; `app/ponto/views.py:600,671,817,966` |
| Crédito das perguntas | 0,567–0,587 s | Central, navbar, Copiloto; chamados/. `app/chamados/services/raiox.py:65-176`; `app/core/context_processors.py:90`; `app/api/views_mensageria.py:408` |
| Histórico de marcações, compartilhar carga equivalente | 0,063–0,146 s | Calendário, PDF; **ponto/**. `app/ponto/turnos.py:3154-3247`; `app/colaboradores/services/calendario.py:455`; `app/relatorios/pdf_espelho.py:264` |
| Folha paga e vida das perguntas | 0,015–0,075 s | Resolver e demais leitores de competência; cura em chamados/, consulta folha/. `app/chamados/juizes.py:2676-2753` |

Tempos das parcelas pelo x₂. Ganho efetivo das curas [nao verificado]. Prioridade HE e créditos, preservando os juízes existentes.

## d) Carregar a próxima pessoa

A tela já conhece a próxima pessoa, nomeia o botão e avança automaticamente após resolver a atual. A requisição começa no momento da abertura. `app/templates/chamados/partials/_js_resolver.html:99-159,245-280,455-470`; `app/templates/core/_drawer_generico.html:13-45`.

Antecipar pode esconder os atuais 1,8–2,58 s durante a decisão. Cada abandono da próxima pessoa desperdiçaria uma abertura de 993–1.042 consultas, pela leitura atual. (x₂.)

Decisão técnica de antecipar somente após a matriz entrar em uso. Carregar uma pessoa adiante, conferir chave, filtros, versão e pendências ao avançar. Permissões, respostas e disponibilidade dos atos envelhecem e devem ser conferidas na leitura. Ganho real [nao verificado]. (`app/templates/chamados/partials/_js_resolver.html:245-280`; x₁, item 4.)

## e) Tempo esperado, tamanho e fatias

| Parcela em segundos | Sem filtro | HE | Batida |
|---|---:|---:|---:|
| Mediana atual das três execuções | 2,140 | 1,956 | 2,135 |
| Orçamento de consulta à matriz | 0,100 | 0,100 | 0,100 |
| Resposta viva, referência atual | 0,049 | 0,001 | 0,057 |
| Leitura do caso e permissões, referência atual | 0,099 | 0,0001 | 0,118 |
| Calendário HE complementar | — | 0,081 | — |
| Render + restante da view | 0,084 | 0,108 | 0,095 |
| Reserva adicional | 0,150 | 0,150 | 0,150 |
| **Tempo projetado [nao verificado]** | **0,482** | **0,440** | **0,520** |

Referência x₂, primeira execução e medianas. A projeção é um orçamento condicional. O p95 inferior a 1 s exige prova com 46 mil casos, incluindo textos vivos, permissões e escrita concorrente. O espelho HTMX tem tempo adicional [nao verificado]. (`app/templates/chamados/partials/_resolver_pessoa.html:154-158`; x₃, item 2.)

**Tamanho estimado [nao verificado].** Reservando 2 KiB de JSON e 0,5 KiB de colunas por linha, 46 mil casos ocupam aproximadamente 112 MiB lógicos. Com JSON entre 1 e 4 KiB, 67–202 MiB. Medir `pg_column_size`, índices, TOAST e maiores casos multidias. (x₃, volume de teste.) [nao verificado]

**Reconstrução.** Repetir isoladamente 0,19–0,23 s por linha projetaria 2h25–2h57 para 46 mil casos. Por isso a reconstrução e a comparação horária precisam compartilhar cargas em lote. Duração efetiva [nao verificado]. (x₂; x₁, item 3.)

**Encaixe após autorização.** Fatia 2 recebe o JSON pelo escritor único, fatia 3 prova os 37 grupos e o relógio, fatia 4 adota o leitor. Se a fatia 2 já tiver pousado, acrescentar o miolo como complemento posterior. Antecipação depois. Vale até duas voltas corretivas por fatia. (x₁, itens 1–3; x₃, QUEM E COMO.)

A fatia 4 exige 24 comparações horárias seguidas sem diferença, incluindo viradas da manhã e noite e o bloco de crons da manhã, conforme o tratamento de avisos pendentes determinado pelo x₁, item 3.

## f) Pergunta para Ronald

**Você autoriza acrescentar o miolo da gaveta à matriz, incluindo as curas de leitura necessárias para a fila aguentar, ou prefere terminar primeiro a lista pronta e deixar o miolo para depois?**

- **A. Autorizar agora.** Ganho projetado de aproximadamente 1,5–1,7 s por abertura, condicionado à prova de vazão e à cura de HE em `ponto/`. (x₂.)
- **B. Completar primeiro a lista.** Conserva a gaveta com medianas atuais de 1,96–2,14 s e posterga o custo da ampliação do escritor. (x₂; x₁, item 2.)

**Recomendo A**, com a medição da vazão antes de entregar o miolo à tela. A lista autorizada continua andando enquanto essa prova é feita. (x₁, itens 1–2.)

## 27/12 03:47 · sessao 9478cd899894 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_chromium.py:88

### Decisões entregues

- **D-1.** Manifest removido em `renderiza`, com a constante `SEM_SERVICE_WORKER` compartilhada pelas duas portas. Prova em `app/core/tests/test_smoke_chromium.py:257` e compartilhamento em `app/core/tests/navegador_com_portas.py:133`.
- **D-2.** Resposta local exclusiva para `/hora/`, obtida da própria view e injetada antes dos scripts. Prova em `app/core/tests/test_smoke_chromium.py:257-270`.
- **D-3.** Comparação das chaves com a resposta real de `core:hora`. Classificador preservado. `app/core/tests/test_smoke_chromium.py:273` e `app/core/tests/smoke_feriado_chromium.js:102`.
- **D-4.** Herança interrompida no formulário da troca. O htmx confirma essa semântica em `app/core/tests/vendor/htmx-1.9.10.min.js:1`. O formulário irmão tem o botão presente e nenhum campo com pedido próprio (`app/templates/ponto/partials/_troca_de_plantao.html:12-18`). Prova do console e do botão desabilitado em `app/ponto/tests/test_o10d_troca_no_navegador.py:92,164`.
- **D-5.** Espera pela gaveta substituída, marcada e desocupada. Prova em `app/core/tests/test_smoke_resolver_portas.py:907-913`.
- **D-6.** Espera pelo calendário que contém `f.diaEspelho`. Prova em `app/core/tests/test_smoke_resolver_portas.py:1045-1051`.
- **D-7.** Retenção e liberação pelas portas existentes, com avaliação explícita dos candidatos incorretos nas duas corridas. `app/core/tests/test_smoke_resolver_portas.py:92-109,908-912,1034-1050`.

### REDs esperados na BASE

| Regra | Motivo da queda prevista |
|---|---|
| D-1 | Manifest, registro do SW e relógio produzem erros na página de disco. `test_smoke_chromium.py:257` |
| D-2 | Controle adversarial previsto verde na BASE. A resposta indiscriminada elimina as recusas esperadas. `test_smoke_chromium.py:262` | [nao verificado]
| D-3 | O relógio de disco não devolve o objeto JSON com as chaves da porta. `test_smoke_chromium.py:273` |
| D-4 | A conferência herda o seletor de um botão ainda ausente. `test_o10d_troca_no_navegador.py:164` |
| D-5 | A condição antiga aceita a gaveta ocupada com a marca de reenvio. `test_smoke_resolver_portas.py:910-912` |
| D-6 | A condição antiga aceita a repetição do calendário de janeiro. `test_smoke_resolver_portas.py:1050` |

Resultados dos REDs e mutantes **[nao verificado]**.

### Defeitos a plantar

**Manifest — `app/core/tests/test_smoke_chromium.py:108`.**

Entregue:

```python
    html = re.sub(r'<link\b(?=[^>]*\srel\s*=\s*["\']manifest["\'])[^>]*>', '', html, flags=re.I)
```

Mutante: apagar essa linha. Deve derrubar `test_file_nao_pede_manifest_sw_nem_hora_por_http`.

**Service worker — `app/core/tests/test_smoke_chromium.py:60`.**

Entregue:

```python
SEM_SERVICE_WORKER = '<script>delete Navigator.prototype.serviceWorker;</script>'
```

Mutante:

```python
SEM_SERVICE_WORKER = ''
```

Mesmo RED de D-1.

**Relógio exclusivo — `app/core/tests/test_smoke_chromium.py:116`.**

Entregue:

```javascript
        if (url === '/hora/') return Promise.resolve(new Response({hora}, {{
```

Mutante:

```javascript
        if (true) return Promise.resolve(new Response({hora}, {{
```

Deve derrubar `test_file_preserva_fetch_recusado_e_erro_da_pagina`. Apagar o bloco condicional inteiro deve derrubar o RED de D-1.

**Contrato do relógio — `app/core/tests/test_smoke_chromium.py:111`.**

Entregue:

```python
    hora = json.dumps(hora_servidor(pedido).content.decode())
```

Mutante:

```python
    hora = json.dumps('{}')
```

Deve derrubar `test_file_relogio_tem_as_chaves_da_porta_real`.

**Herança htmx — `app/templates/ponto/partials/_troca_de_plantao.html:24`.**

Entregue:

```html
hx-disabled-elt="#troca-confirmar" hx-disinherit="hx-disabled-elt"
```

Mutante:

```html
hx-disabled-elt="#troca-confirmar"
```

Deve derrubar o console limpo. Em mutação independente, apagar `hx-disabled-elt="#troca-confirmar"` deve derrubar a prova do botão desabilitado (`app/ponto/tests/test_o10d_troca_no_navegador.py:92,164`).

**Gaveta — `app/core/tests/test_smoke_resolver_portas.py:907`.**

Entregue:

```javascript
          const releituraPronta = () => secao() !== antiga && um('[data-reenvio-incerto]') && !secao().hasAttribute('aria-busy');
```

Mutante:

```javascript
          const releituraPronta = () => um('[data-reenvio-incerto]');
```

Deve cair na asserção da gaveta antiga ocupada.

**Calendário — `app/core/tests/test_smoke_resolver_portas.py:1047`.**

Entregue:

```javascript
            return novo && novo !== calendario && novo.querySelector('#' + f.diaEspelho);
```

Mutante:

```javascript
            return novo && novo !== calendario;
```

Deve cair na asserção da repetição de janeiro.

### Quedas de x_2 fora da cura

As seis ocorrências abaixo apresentam divergência no formato do veredito do dublê CDP. A cópia já espera as quatro chaves mostradas no dado (`app/core/tests/test_smoke_feriado_encerramento.py:133-139`).

- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('', 'pendente')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('', 'quadro-tardio')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('', 'erro-no-pipe')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('/lista', 'pendente')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('/lista', 'quadro-tardio')`.
- `test_MORDE_fetch_pendente_no_encerramento_proprio` — `('/lista', 'erro-no-pipe')`.

`test_troca_perde_resposta_com_outra_gaveta_aberta_e_pessoa_reabre` recebe a cura D-4, mas também simula uma desconexão HTTP deliberada. O motivo específico da queda em x_2 está **[nao verificado]** (`app/core/tests/test_smoke_resolver_portas.py:1083-1152`).

Os testes de página de x_2 examinados usam `renderiza`. Inclusive R8 e o smoke do feriado (`app/core/tests/test_smoke_veredito_encerra.py:260`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:559`). Quantidade efetivamente recuperada das 103 quedas **[nao verificado]**.

### Conferência da entrega

Alterações restritas aos cinco arquivos autorizados. AST dos quatro Python e `git diff --check` passaram. Suite, navegador, mutantes e sintaxe JavaScript **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_smoke_chromium.py:88 e app/templates/ponto/partials/_troca_de_plantao.html:24, testemunha=app/core/views.py:16 e app/core/tests/vendor/htmx-1.9.10.min.js:1, RED=test_smoke_chromium.py:257-279 e test_o10d_troca_no_navegador.py:151-164, quem-mais-le=66 arquivos de teste e navegador_com_portas.py:133, juizes novos=0, padrao=Single Source of Truth.

## 27/12 03:46 · sessao 1649fb739fc0 · - · - · origem=Ronald (tmux)

**c) Custo por linha.** X₂, primeira execução, somando exclusivamente etapas independentes que produzem o detalhe escolhido:

| Modo | Etapas | Tempo | Consultas | Linhas SQL |
|---|---|---:|---:|---:|
| Sem filtro | Dia + caso | 0,2096 s | 18 | 2.015 |
| HE | Dia + calendário + caso | 0,2307 s | 36 | 1.552 |
| Batida | Dia + caso | 0,1897 s | 46 | 956 |

O custo marginal real, incluindo escrita, eventual extensão a vários dias e exclusão dos textos e permissões, permanece [nao verificado]. `app/chamados/services/resolver.py:225-250`, `app/chamados/services/resolver_he.py:20-38,63-89`.

O pico de 193 avisos/min concede 0,233 s/aviso com o prazo de 45 s do consumidor existente. Para uma linha/aviso, os três custos consomem respectivamente 40,45, 44,53 e 36,61 s. Com duas linhas/aviso, todos excedem 45 s. Se o consumidor ocupar os 30 s registrados na grade, restam aproximadamente 0,078 s por aviso. Fanout, custo existente sob pico e escrita [nao verificado]. `app/chamados/reconciliador.py:1544,1654-1740`, `app/config/crons.py:446`, `app/config/crons_duracao.json:15`, X₂.

Curar primeiro HE, que enriquece a competência inteira antes de filtrar a pessoa, 0,942–1,447 s e 922 consultas. Compartilhar o recorte antecipado já utilizado no calendário. `app/ponto/services/gestao_he.py:61,234,428-435`, `app/chamados/services/resolver_he.py:29-32`. Essa cura toca `ponto/`, também beneficia os atos em lote `app/ponto/views.py:600,671,817,966`. Requer aval próprio conforme X₃(6).

Também examinar os créditos, 0,567–0,587 s, `app/chamados/services/raiox.py:65-176`, e a carga histórica, 0,063–0,146 s, `app/ponto/turnos.py:3131-3247`. O primeiro atende Central, navbar e Copiloto, o segundo calendário e PDF. `app/chamados/services/painel.py:230`, `app/core/context_processors.py:90`, `app/api/views_mensageria.py:408`, `app/colaboradores/services/calendario.py:455`, `app/relatorios/pdf_espelho.py:264`.

**e) Orçamento de abertura.** X₂ fornece medianas atuais de 2,1401 s, 1,9559 s e 2,1351 s. Com 100 ms reservados para leitura indexada, os custos observados de resposta, caso, calendário HE, próprio da view e render dão aproximadamente 0,332 s, 0,290 s e 0,370 s. Reserva adicional de 150 ms implica orçamento de 0,48 s, 0,44 s e 0,52 s. A matriz e o p95 de abertura continuam [nao verificado]. O espelho externo HTMX precisa de medida separada. `app/templates/chamados/partials/_resolver_pessoa.html:154-158`.

Orçamento de 2 KiB de JSON e 0,5 KiB de colunas por linha implica aproximadamente 112 MiB lógicos em 46 mil casos. Faixa de 1–4 KiB JSON implica 67–202 MiB. Medir tamanho real, TOAST e índices no sintético [nao verificado].

A HE apresenta dias decididos no calendário, embora não sejam casos pendentes da lista. Conservar leitura contextual desses dias, sem repetir calendários inteiros nas linhas pendentes. `app/chamados/services/resolver_he.py:44-54`, `app/ponto/services/gestao_he.py:355-371`, `app/chamados/services/resolver.py:68-76`.

Até duas voltas por fatia, após primeira verificação. X₃. Nenhum arquivo alterado.

## 27/12 03:46 · sessao c42ae17db399 · - · - · origem=Ronald (tmux)

A gaveta inteira foi mapeada e encaminhada ao responsável pela consolidação, com referências e os atos adicionais.

Achados estruturais:

- A HE permite abrir dias decididos que já saíram da lista. O calendário também depende da existência de pendências na competência. `app/chamados/services/resolver_he.py:20-54`
- O espelho semanal ou da competência é carregado em requisição própria. Seu custo não está discriminado no x_2. `app/templates/chamados/partials/_resolver_pessoa.html:154-162`
- A proposta de escala depende de uma janela móvel e da decisão de recusar. O código prevê somente uma dica para apresentação, com recálculo na decisão. `app/escala/services/propositor.py:382-416,693-721`
- Foram identificados atos adicionais relacionados a notas, proposta recusada, alertas GPS obsoletos, parâmetros de HE, régua de confiança e catálogo de ausência. `app/chamados/services/nota.py:75-113`, `app/escala/services/propositor.py:705`, `app/ponto/management/commands/reconciliar_alertas_geofence.py:52`, `app/colaboradores/models.py:82`, `app/escala/regua_defesa.py:645`, `app/ponto/services/ausencia.py:2027`

Nenhum arquivo foi alterado.

## 27/12 03:46 · sessao 2a6b5b5f06ef · - · - · origem=Ronald (tmux)

**b) Restrições da matriz**

- Permissões avaliadas na leitura, incluindo acesso à Resolver, visualização e autorização de HE, aprovação de exceção, documentos e decisão de ausência, edição de escala, troca de plantão, cobrança e departamento. Referências: `app/chamados/views_resolver.py:38,220-227`, `app/chamados/views.py:846-858`, `app/chamados/services/resolver_caso.py:157-189,202-229,286-291`.
- Guardar datas de abertura, resposta, silêncio, fato, competência e limites de ausência. Calcular idade, vencimento e extensão de ausência indeterminada na leitura. `app/chamados/services/verbos.py:30-57`, `app/chamados/juizes.py:936-976`, `app/chamados/services/resolver_caso.py:161-172`.
- Ausência: somente tipo, dias, situação e presença de documento. A descrição do chamado pode conter a própria descrição médica da ausência. `app/ponto/services/ausencia.py:984-999`. Excluir URL, formato do arquivo, horários parciais e texto livre. `app/chamados/services/resolver_caso.py:157-189`.
- Outros campos que podem reproduzir texto livre: `resposta`, `assunto`, `titulo`, `descricao`, `motivo_anuencia`, `fala`, `conversa`, `pergunta`, `aviso`, `evidencia`, `proposta.evidencia_texto`, rótulos de ações e contexto integral. `app/chamados/services/resolver.py:152-166,236-247`, `app/chamados/services/resolver_caso.py:77-98,206-279`, `app/templates/chamados/partials/_resolver_pessoa.html:59-121`.
- Respostas por PK de `PerguntaDisputa`, data e referência do chamado de destino ou pai, lendo decisões vigentes em lote. Conversa por `FollowupChamado`. `app/chamados/services/fio.py:98-119`, `app/chamados/services/resolver.py:147-166`, `app/chamados/services/apresentacao_resposta.py:16-53`, `app/chamados/models.py:1887-1894`. A medida x₂ registra 49 ms/2 consultas sem filtro, 1 ms/0 HE, 57,3 ms/2 Batida. Custo isolado das referências [nao verificado].

**d) Antecipação**

A tela identifica a próxima pessoa, nomeia o botão e avança após decisão. O GET começa na abertura. `app/templates/chamados/partials/_js_resolver.html:99-159,245-280,455-470`, `app/templates/core/_drawer_generico.html:13-45`.

Antecipar o miolo pode ocultar a latência durante a decisão, mas uma abertura desperdiçada custa atualmente 993–1.042 consultas e aproximadamente 1,8–2,58 s (x₂). Recomendo antecipar somente após adoção da matriz, validando filtros, versão, permissões, pendências e resposta atual no avanço [nao verificado]. O espelho da competência ou semana já tem GET independente, cujo tempo está fora da medição fornecida. `app/templates/chamados/partials/_resolver_pessoa.html:155-158`.

## 27/12 03:44 · sessao 50d97fa1699b · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit 0ecce68905fafb4e694ad0e89282e330cf77359e | proximo: volta 2 | onde: app/templates/core/partials/_supervisores_script.html:212

## BLOQUEIOS

**B3 — A releitura pode criar um botão de posto que não funciona.** Abra a página com `gerir_usuarios`, sem `ver_postos`. Outro administrador vincula sua conta ao setor TI. Ligue um supervisor e aguarde a releitura. Os postos passam a apresentar botões, mas `abrirPainelPosto` continua indefinida, pois seu script não entrou na página inicial.
- Porta e causa: `app/core/views_usuarios.py:191-206`, `app/core/views_painel_campo.py:121`, `app/templates/core/painel_campo.html:14`, `app/templates/core/partials/_supervisores_script.html:212-216,331`.
- RED proposto: ampliar `app/core/tests/test_painel_campo_postos.py:145` com smoke da concessão de permissão entre abertura e releitura, exigindo que o botão abra a gaveta.

**B4 — O Histórico pode apresentar dados anteriores à gravação em curso.** Inicie uma ligação de conta, retenha o POST antes da confirmação e abra Histórico pela barra. Após receber a lista, deixe o POST concluir. O novo supervisor aparece no quadro, mas permanece ausente do Histórico aberto.
- A barra está fora de `raiz.inert`, e o Histórico fica fora das regiões substituídas. `app/templates/core/painel_campo.html:9-11`, `app/templates/core/partials/_supervisores_script.html:167,189-216`, `app/core/atos_de_gestao.py:599-633`.
- RED proposto: ampliar `app/core/tests/test_smoke_supervisao_campo.py:756` com essa ordem, exigindo a atualização da lista aberta ou a indisponibilidade temporária do atalho.

## FILA

- **F1 residual — GESTAO-DE-CAMPO-PAGINA-UNICA:** a releitura substitui o seletor de conta focado e perde o foco durante a criação. `app/templates/core/partials/_supervisores_script.html:214-230`.
- **F2 nova — Cadastro de usuários/RBAC:** o perfil legado `dp_rh` pode descrever uma conta staff sem nenhuma permissão efetiva. A divergência antecede esta obra e o aval preserva o juiz de elegibilidade existente. `app/colaboradores/mixins.py:169-172,315-325`, `app/api/login_helpers.py:88-98`.

## RESPOSTAS 1 A 10

**1. Curas anteriores.**
- B1 curado para a praça, inclusive escolha manual e desaparecimento. A classe de releitura incompleta permanece em B3 e B4. `app/templates/core/partials/_supervisores_script.html:212-219`.
- B2 curado perante `get_perfil`, com leitura em lote para contas livres e ligadas. `app/core/views_supervisao_campo.py:52-65,80-83,117-123`.
- F1 curado no Cancelar, com perda de foco residual em outra sequência. F2 curado para conta livre, ocupada e busca em curso. `app/templates/core/partials/_supervisores_script.html:222-230,318-323`.
- F3 curado com eliminação do atributo. F4 curado por prazo aplicado a cada requisição. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/templates/core/partials/_supervisores_script.html:157`.

**2. Regiões.** Voltam `barra`, `contas-livres`, `pessoas`, `supervisores`, `pracas` e `postos`. `app/templates/core/painel_campo.html:9`, `app/templates/core/partials/_supervisores_quadros.html:29,42,49,70,79`.
- Fora ficam os filtros locais, criação aberta, molde de praça, cabeçalhos e estrutura estática. Listas visíveis, contadores, destino e botões são reconstruídos por `desenhar`. O aviso é atualizado por `dizer`. `app/templates/core/partials/_supervisores_script.html:28-140,144-153,198,220-230`.
- O script condicional da gaveta e o Histórico aberto podem envelhecer, conforme B3 e B4.

**3. Perfil e permissão.** Para objetos recém-carregados, antes e depois, por leitura: superusuário `admin_ti`/0 consultas, um ou vários setores/perfil prioritário/1, cadastro ligado/perfil cadastral/2, staff sem setor/`dp_rh`/2, conta comum/`colaborador`/2. Anônimo/`colaborador`/0, sem teste direto deste último caso. `app/colaboradores/mixins.py:110-172`, `app/core/tests/test_supervisao_campo.py:296-362`.
- A ausência da relação continua tolerada pelo `getattr`. Outras exceções passam a propagar. Dependência comprovada do engolimento dessas exceções [nao verificado].
- Chamadores diretos incluem dashboard, transições e reabertura de chamados, vínculo e troca de escala, além dos leitores de visibilidade. `app/core/views.py:173,352`, `app/chamados/models.py:146`, `app/chamados/services/trilha_reabertura.py:40`, `app/colaboradores/views.py:492`, `app/escala/regua_defesa.py:311`, `app/core/views_ia.py:981`, `app/colaboradores/services/troca_pelo_chat.py:72`, `app/colaboradores/mixins.py:202,240`.

**4. Divergência de perfil.** Sim. Uma conta criada como Supervisão sem setor ativo aparece como `DP / RH (sem setor)`, pois o leitor legado aplica o fallback staff. As permissões efetivas dependem dos grupos e permissões individuais. `app/core/views_usuarios.py:44-59,295-299`, `app/colaboradores/mixins.py:169-172,315-325`. Divergência registrada na fila.

**5. Criação aberta.** Respostas ultrapassadas são descartadas, buscas anteriores invalidadas e contas ocupadas retiradas. Dois cliques durante a gravação encontram `gravando`; concorrência entre contas encontra as restrições de unicidade. `app/templates/core/partials/_supervisores_script.html:166-167,209-269`, `app/colaboradores/services/estrutura.py:403-428`, `app/colaboradores/models.py:684-690`. Permanece a perda de foco da fila.

**6. Prazo.** A tela avisa “Não dá para saber se gravou” e relê o servidor. Se já gravou, apresenta o estado atualizado, sem Desfazer. Se repetir sobre uma leitura ainda antiga, a porta recusa a mudança de dono ou de conta, ou reconhece a mesma ligação. `app/templates/core/partials/_supervisores_script.html:183-199`, `app/colaboradores/services/estrutura.py:234-238,403-428`, `app/core/views_supervisao_campo.py:207-222`. A marcação pode permanecer e passar a oferecer a operação inversa. `app/templates/core/partials/_supervisores_script.html:43,115-119,179`.

**7. Comparação com o laudo anterior.** Mudam as respostas 1, 2, 4, 7, 8, 9 e 10 quanto às curas, perfil compartilhado, propagação de exceções e novos testes. As respostas 3, 5 e 6 conservam sua implementação. B3 e B4 são achados da releitura integral. `app/colaboradores/mixins.py:145-172`, `app/templates/core/partials/_supervisores_script.html:157,212-230,323`, `app/core/tests/test_supervisao_campo.py:296-418`.

**8. Escritores e leitores.** Cadastro escreve grupos e flags; a porta de credenciais escreve `Colaborador.perfil` e `is_staff`. Perfil oficial, competências e Gestão de campo leem esses valores, enquanto RBAC lê permissões efetivas. `app/core/views_usuarios.py:82,204-206,295-299`, `app/core/credenciais.py:126-147`, `app/colaboradores/mixins.py:110-172,315-325`.
- Praça vem dos postos ativos; seleção, regiões, conta escolhida e busca são estados do navegador. A ligação continua escrita exclusivamente pela porta existente. `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:212-269,337-361`, `app/colaboradores/services/estrutura.py:392-447`.

**9. Testes.** Os novos testes medem resultados concretos e crescimento de consultas. Faltam os adversariais B3/B4 e `get_perfil(AnonymousUser())`, pois o teste anônimo atual chama apenas `competencias_do_user`. `app/core/tests/test_supervisao_campo.py:333-354,383-418`.
- Não encontrei filha com `setUpTestData` ou `setUpClass` herdada de classe decorada. O mixin `Quadros` que prepara os dados não é decorado. `app/core/tests/test_supervisao_campo.py:53-64,126-127,519-520`.

**10. Mesma classe dos bloqueios anteriores?** **Sim, B1; não, B2.** O laudo anterior dizia que “a correção da praça não cobre a releitura”. Neste laudo, B3 e B4 demonstram outros componentes dinâmicos que ficam fora dela. `app/templates/core/partials/_supervisores_script.html:212-216`, `app/templates/core/painel_campo.html:14`. O perfil oficial de B2 foi compartilhado. `app/core/views_supervisao_campo.py:64-65`.

## NAO VERIFICADO

- Reprodução executada dos novos REDs. Os bloqueios foram demonstrados por leitura dos caminhos de produção.
- O anexo x_7 informa 22.130 testes verdes e os mutantes recusados. Execução independente [nao verificado]. [nao verificado]
- Tempos comparativos, quantidade de contas livres em produção por perfil, identidade Git e junção final com GAVETA e CENTRAL-DE-ACAO-LISTA [nao verificado].

## 27/12 03:43 · sessao 31f2ebec5b4d · GAVETA-CARREGA-UMA-VEZ-SO · leitura · origem=Code

RESUMO: achado | proximo: RED no navegador e retirada do ouvinte global apos o pouso da GAVETA | onde: app/templates/core/_drawer_generico.html:143

### (1) JA FAZ OU E PRODUCAO?

É defeito da classe de carregamento automático. O ouvinte reprocessa o elemento que acabou de receber a resposta. O x_1 demonstra três GETs por carregamento e o x_2 demonstra repetição em produção. `app/templates/core/_drawer_generico.html:139-145`, anexo `x_1_medida_no_navegador.txt:2-13`.

### (2) QUANTO AFETA?

| Rota | Aberturas | Pedidos | Excedentes | Tempo somado dos excedentes |
|---|---:|---:|---:|---:|
| disponibilidade | 113 | 342 | 229 | 2min15s |
| pendencias_disputa | 105 | 202 | 97 | 28min17s |
| calendario | 492 | 645 | 153 | 3min51s |
| preview_exportacao | 7 | 9 | 2 | [nao verificado] |
| fase_12x36 | 7 | 7 | 0 | 0 |

Fonte: anexo fornecido `x_2_producao.txt:2-6`. Total de 481 pedidos acima das 724 aberturas, com 34min23s de duração somada nas rotas cronometradas. Atribuição integral ao defeito, quantidade de colaboradores distintos e impacto financeiro [nao verificado]. A gaveta nova ainda estava fora do ar na medida.

**Censo dos 13 elementos com `load` na cópia**, todos GET. Caminhos relativos a `app/templates/`.

| Elemento e localização | Alvo | Troca | Pedidos por carregamento |
|---|---|---|---|
| `chamados/partials/_resolver_pessoa.html:158` | próprio div | innerHTML | 3, x_1 |
| `chamados/painel_gestao.html:17` | próprio span | innerHTML | 3 esperados [nao verificado] |
| `colaboradores/partials/painel_situacional.html:319` | próprio div | innerHTML | 98 triplas, 4 únicas, demais no x_2 |
| `colaboradores/partials/painel_situacional.html:323` | próprio div | innerHTML | 33 triplas, 62 únicas, demais no x_2 |
| `core/_painel_grid.html:6` | própria sentinela | outerHTML | 1 por offset esperado |
| `core/_painel_lote.html:8` | própria sentinela | outerHTML | 1 por offset esperado |
| `ponto/fechamento.html:281` | própria linha | outerHTML | 1 por offset esperado |
| `ponto/_fech_lote.html:9` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/painel_situacional.html:306` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/_ps_lote.html:12` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/painel_vinculo.html:172-173` | próprio div | outerHTML | 1, confirmado no x_2 |
| `folha/exportar.html:30` | `#preview-box` | innerHTML padrão | 1 esperado |
| `folha/index.html:96-99` | `#preview-exportacao` | innerHTML padrão | 1 esperado |

As seis sentinelas são substituídas e têm `delay:150ms`. A fase substitui o nó por um parcial sem `load`. Os seletores da folha conservam seu nó e carregam mediante empresa selecionada ou mudança. Contagens esperadas sem medição individual [nao verificado]. `app/templates/colaboradores/partials/_fase_12x36.html:3`, vendor HTMX:1.

### (3) SAÍDA EXISTENTE

Cabe obra curta de infraestrutura da interface. Lista ao DP, cadastro, aviso e bateria do motor não eliminam o reprocessamento nem os pedidos excedentes. `CLAUDE.md:261-272`, `app/templates/core/_drawer_generico.html:143-145`.

### (4) DEPENDE DE JUIZ EM OBRA?

Nenhuma dependência de juiz de domínio demonstrada. Existe conflito de arquivo com CENTRAL-DE-ACAO-GAVETA, em curso exclusivamente para pousar. Ela modificou `abrirDrawer` e `fecharDrawer`; a LISTA e HE-GAVETA-CABECALHO-LEGIVEL também dependem das respectivas telas. `app/docs/CORTES.md:2329,2426`, `app/docs/BACKLOG.md:3050-3053`. PS-UM-MONTADOR-SALDO está aberto (`app/docs/BACKLOG.md:3036`). Outros escritores simultâneos [nao verificado].

### (5) APETITE

Proposta de **1 fatia, até 2 voltas**. RED pela porta, cura na origem e conferência dos três caminhos de navegador. `CLAUDE.md:277-283`.

### (6) O OUVINTE AINDA TEM FUNÇÃO?

Conferido diretamente em `app/core/tests/vendor/htmx-1.9.10.min.js:1`:

- `m` insere e agenda `n.tasks.push(Oe(i))`. `Oe` executa `n(e,Q.config.addedClass);zt(e);Nt(e);qe(e);ce(e,"htmx:load")`. `zt` processa o nó e descendentes. [nao verificado]
- **innerHTML** — `Ue` chama `m(e,n,t,r)`. Processamento automático.
- **outerHTML** — `Ie` chama `m`; para BODY delega a `Ue`. Processamento automático.
- **afterbegin, beforebegin, beforeend, afterend** — `ke`, `Pe`, `Me`, `Xe` chamam `m`. Processamento automático; uso efetivo desses estilos na aplicação [nao verificado].
- **delete e none** — `De` remove o nó; `Fe` retorna diretamente para `none`. Sem inserção principal.
- **OOB** — `Ee` chama `Fe` com as mesmas tarefas de settle. Processamento automático, inclusive quando a troca principal é `none`.
- `hx-preserve` reaproveita o nó existente; `hx-disable` impede processamento. Vendor:1; exemplo `app/templates/core/_filtro_campos.html:106`.

O vendor emite `htmx:afterSwap` antes de `oe(n.tasks,function(e){e.call()})`. `_t` compara `initHash` com `Le`, que inclui atributos como `class`; `Ne` limpa os dados, inclusive `loaded`; `qt` dispara novamente o `load`. Isso confirma a causa do x_1. Vendor:1.

**Férias:** `#ferias-secao` e Corrigir usam `outerHTML`; o HTMX processa os novos formulários nativamente. `app/templates/ferias/_secao_colab.html:1,162-173`.

O HTML vindo de fetch já tem processamento explícito na abertura da gaveta, Espelho e Férias. `app/templates/core/_drawer_generico.html:26-41,180-199`. Há fetches manuais sem processamento explícito, mas também sem emissão de `afterSwap` (`_drawer_generico.html:120-126`). Caminho que dependa exclusivamente do ouvinte [nao verificado].

A emissão manual encontrada está em teste de rótulos, `app/chamados/tests/test_bo_rotulo_encerrado.py:215-229`. Emissor manual em produção [nao verificado].

### (7) MENOR CONSERTO NA ORIGEM

**Retirar o bloco 139-145**, preservando o processamento explícito dos fetches. Perde-se a possibilidade de processamento incidental por `afterSwap` manual. Guardar o ouvinte mediante marcador explícito para conteúdo inserido manualmente também seria possível, mas nenhum consumidor real dessa cobertura foi demonstrado. Filtrar apenas o elemento com `load` deixa o risco de reprocessar seus descendentes. Vendor:1.

Atualizar a referência histórica em `_drawer_generico.html:35-40` e `app/holerite/tests/test_selo_previa_lote.py:15-17`. A asserção desse selo protege o fetch, nas linhas 45-51. O ouvinte próprio da paginação situacional desempenha outra função (`app/templates/colaboradores/partials/painel_situacional.html:98-123`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:70-74`).

### (8) CONSEQUÊNCIA NO USO E NA GRAVAÇÃO

Sim, pode interromper uma edição. O calendário tem formulários e textarea dentro do popover; o observador fecha o popover quando seu gatilho é removido pela troca. `app/templates/colaboradores/partials/_calendario_grade.html:142`, `app/static/js/popover-acao.js:105-108,135-155`. Ocorrência em produção [nao verificado].

Nenhum `hx-post` com `load` no censo. `Ne` remove os antigos ouvintes HTMX antes de reinstalá-los, vendor:1. O x_1 mostra um POST de veredito e um de confirmação, atos distintos. Gravação duplicada [nao verificado].

As duas cascas incluem a gaveta (`app/templates/base.html:416`, `base_app.html:154`). A inclusão adicional da Central está dentro do título (`chamados/painel_gestao.html:3`, `base.html:7`). Dupla instalação executável [nao verificado].

### (9) RED PELA PORTA REAL

Usar `app/core/tests/navegador_com_portas.py:89-92,111-170`, que serve o HTMX local, usa Chromium e registra os pedidos atendidos pelo cliente Django.

- **Resolver:** ampliar `test_troca_e_calendario_por_dentro_da_gaveta`, hoje permissivo com `>=2` calendários. Exigir exatamente um GET de calendário por abertura e por releitura, após settle e quiescência, nas duas cascas. `app/core/tests/test_smoke_resolver_portas.py:92-120,956-1036`.
- **Painel Situacional:** abrir pelo `#btn-painel-sit`, esperar os dois conteúdos, contar exatamente um GET de disponibilidade e um de pendências; repetir ao reabrir. Conferir também um GET por offset. `app/templates/colaboradores/partials/botao_painel_situacional.html:29-41`, `painel_situacional.html:306,319,323`.
- **Férias:** abrir ficha e aba Férias, executar uma correção que substitua `#ferias-secao`; depois clicar em Corrigir (admin) de outro agendamento e confirmar. Exigir um POST HX por ato, saldo, ausências e trilha corretos. `app/templates/ferias/_secao_colab.html:162-173`, `app/ferias/views.py:421-465`, `app/ferias/test_canc_admin_view.py:28-58`.
- Prova de sensibilidade: restaurar o ouvinte deve derrubar a contagem de pedidos; o roteiro de Férias protege a retirada contra regressão. Execução desses REDs [nao verificado].

_7344 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
