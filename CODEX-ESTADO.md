# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 08:48** · publicado em **03/12/2026 08:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 08:48 · sessao 2324288a5eb2 · SITUACAO-LEITOR-CRU · construtor · origem=Code

RESUMO — As oito ocorrências do anexo surgiram na c3, persistiram na c4 e passaram nas verificações locais da c5. A integração Django da escala e do red4 ficou [nao verificado]. [Catraca](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:566) · [Matriz](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:173) · [Escala](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:134)

Comparei a merge-base `dc4b9867` com a c3 `57529e0d`, o topo c4 `831a835a1` e a cópia c5. As oito ocorrências deram `rc=1` na c3 e na c4. Na tabela, os RCs da escala são do teste citado, executado com a C5 real e as bordas de ORM e lavra dubladas. Os RCs da matriz cobrem os seis casos do anexo. [Catraca sem Django](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:28) · [Leitor da C5](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/services/cadastro_realidade.py:168) · [Executor dos mutantes da matriz](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:370)

| Teste | Causa | Sítio | rc base | rc c5 | [nao verificado]
|---|---|---|---:|---:|
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A c3 deslocou sete entradas B1 do registro | [Registro B1](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:263) | 0 | 0 |
| `test_RED_encerrado_pela_tranca_fora_dos_contadores` | O juiz extraído por AST ficou sem `Mapping` | [Matriz:279](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:279) | 0 | 0 |
| `test_RED_pergunta_materializada_viva_nao_conta` | Mesma dependência ausente | [Matriz:270](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:270) | 0 | 0 |
| `test_RED_retido_fora_da_c5_diverge_sem_escrever` | Mesma dependência ausente | [Matriz:253](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:253) | 0 | 0 |
| Subteste `contador_nao_compara_c5` | `NameError` no controle anterior à mutação | [Matriz:30](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:30) | 0 | 0 |
| Subteste `pergunta_viva_vira_alvo` | `NameError` no controle anterior à mutação | [Matriz:47](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:47) | 0 | 0 |
| Subteste `chamado_encerrado_vira_alvo` | `NameError` no controle anterior à mutação | [Matriz:50](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:50) | 0 | 0 |
| `test_MORDE_mutante_juiz_respondendo_false_poe_de_volta` | O mock devolvia `False` para uma consulta em lote, causando `TypeError` na checagem de pertinência | [Escala:134](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:134) · [Leitor:171](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/services/cadastro_realidade.py:171) | 0 | 0 |

| Sítio corrigido | c4 | c5 |
|---|---|---|
| `api_bater_ponto`, público e core | `721`, `715` | `724`, `718`. [Registro:263](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:263) |
| `_julgar_colab_corpo` | `1235, 1392` | `1236, 1393`. [Registro:324](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:324) |
| `_so_a_data` e `recalcular_fechamento_mes` | `1714` e `760, 762, 768, 788, 859, 898, 944, 956` | `1712` e `758, 760, 766, 786, 857, 896, 942, 954`. [Registro:333](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:333) |
| `regularizar_retorno` e `extrato_parcial` | `3415` e `552, 659` | `3417` e `553, 660`. [Registro:346](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:346) |
| Fixture da matriz e mock da escala | `Mapping` ausente e retorno `False` | `Mapping` disponível no ambiente AST e retorno `set()` para o lote vazio. [Matriz:173](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:173) · [Escala:137](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:137) |

**Verificação local e mutantes**

- **Catraca:** 35 testes verdes. Repor `721` no registro do kernel público derrubou a asserção de linhas com `rc=1`. [Registro:263](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:263) [nao verificado]
- **Matriz:** 20 testes verdes com as bordas do vigia dubladas no comando. Retirar `Mapping` do ambiente AST trouxe de volta os seis `NameError`, `rc=1`. Sem as dublagens adicionais, o módulo deu `rc=1` na base e na c5 pelos mesmos dois erros de importação no caminho de `placar_ignora_fio_mudo`. Esses casos ficaram fora da cura. [Fixture do vigia:139](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_c5_memoria.py:139) · [Importação:170](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/management/commands/vigiar_fio_morto.py:170) · [Matriz:175](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:175) [nao verificado]
- **Escala:** o teste afetado e os cinco selos AST passaram na sonda. Repor `False` no mock trouxe de volta o `TypeError`, `rc=1`. A execução direta do módulo parou na importação de `django.core`. Módulo Django completo [nao verificado]. [Importação:15](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:15) · [Mutante:134](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:134) [nao verificado]
- **Red4:** `api.tests.test_l030_selo_porta` passou com 6 testes. A sonda sobre os dois corpos reais da batida passou com 8 casos. Voltar à tupla `('ativo', 'afastado')` devolveu `403` onde o juiz `False` deveria deixar chegar ao `400` de tipo inválido. Remover a guarda `if esta_desligado(colab)` perdeu a consulta e devolveu `colab_ferias` quando o juiz respondeu `True`. Ambos os mutantes deram `rc=1`. A execução direta de `api.tests.test_situacao_leitor_cru_pelo_juiz` parou na importação de `django.contrib`. Módulo Django completo [nao verificado]. [Selo L030:159](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_l030_selo_porta.py:159) · [Red4:89](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_situacao_leitor_cru_pelo_juiz.py:89) [nao verificado]

```text
SITUACAO-LEITOR-CRU c5: registrar linhas B1 e alinhar fixtures ao juiz de desligamento

Atualiza os sete registros B1 deslocados na c3.
Fornece Mapping à extração AST do juiz e usa um conjunto vazio no mock em lote da C5.

OBRA: SITUACAO-LEITOR-CRU
LEI-AKITA: origem=app/colaboradores/services/desligamento.py:25 + app/core/tests/test_medida_turno_do_par.py:263, testemunha=esta_desligado e censo B1, RED=app/chamados/tests/test_e4a2_matriz_memoria.py:253 + app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:134 + app/core/tests/test_medida_turno_do_par.py:566, quem-mais-le=contador de chamados e C5 da escala, juizes novos=0, padrao=juiz unico
```

## 03/12 08:47 · sessao 01591d8f9909 · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: BLOQUEIA 3 | proximo: exigir medição concluída para publicar sucesso, fechar os caminhos de erro do CDP e corrigir a chamada de ações do feriado | onde: [smoke_feriado_chromium.js:144](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:144), [smoke_feriado_chromium_controlado.js:220](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:220), [smoke_feriado_chromium_sonda.js:113](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:113)

### 1–2. Bloqueio 1 da c8 e origem do veredito

**A c9 cura a chamada direta ao binding que o laudo apontou.** Na c8, o JavaScript servido compartilhava o contexto padrão com `smokeRegistra`. Uma chamada imediata ou em `load` passava pelos filtros de sessão, contexto e documento porque vinha do próprio documento esperado. Na c9, os dois lançadores registram o binding pelo nome do mundo isolado e exigem um contexto não padrão no frame principal. O lançador principal também confere a identidade do documento. Atributos DOM, valores em `window.*` e `postMessage` não alimentam o caminho que aceita o payload. `r.md` anexo, item 1. [smoke_feriado_chromium.js:109](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:109) · [smoke_feriado_chromium.js:173](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:173) · [smoke_feriado_chromium.js:331](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:331) · [smoke_feriado_chromium_controlado.js:232](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:232) · [smoke_feriado_chromium_controlado.js:275](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:275) · [smoke_feriado_chromium_sonda.js:8](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:8)

**Ainda há um caminho para `pronto: true` e saída `0` sem o corpo da medição.** No modo feriado, o lançador encaminha `console.error` e exceções do contexto padrão a `smokeErroConsole`. O coletor isolado fica disponível antes da checagem do marcador em `DOMContentLoaded` e publica `pronto: true` com `motivo` preenchido. O lançador aceita esse sinal terminal. Executei o coletor em memória sem o marcador e ele publicou exatamente esse tipo de sinal. O teste de clique rejeita esse resultado pelas medidas ausentes, pelo motivo ou pelos erros de console. Execução ponta a ponta no Chromium e caminho da página para `pronto: true` **com `motivo: null`** sem rodar a medição ficam [nao verificado]. [smoke_feriado_chromium.js:144](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:144) · [smoke_feriado_chromium.js:204](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:204) · [smoke_feriado_chromium.js:273](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:273) · [smoke_feriado_chromium_sonda.js:51](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:51) · [test_smoke_clique_feriado_vira_trabalho.py:42](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:42) · [test_smoke_clique_feriado_vira_trabalho.py:527](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527)

### 3. Bloqueio 2 da c8 e erros restantes

**A c9 corrige os casos específicos do laudo.** Na c8, o contexto destruído resolvia `Runtime.evaluate` como `undefined`, `Page.navigate.errorText` escapava do diagnóstico por método, a saída `2` do filho após `pronto` preservava a saída `0` e faltava o listener de erro do fd 4. O auxiliar também podia manter o sinal após erro na limpeza. Na c9, esses casos registram método ou canal e motivo, marcam saída `1` e, no auxiliar, o erro da limpeza invalida o sinal. `r.md` anexo, itens 2 e 4. [smoke_feriado_chromium.js:58](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:58) · [smoke_feriado_chromium.js:77](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:77) · [smoke_feriado_chromium.js:95](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:95) · [smoke_feriado_chromium_sonda.js:12](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:12) · [smoke_feriado_chromium_controlado.js:199](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:199) · [smoke_feriado_chromium_controlado.js:288](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:288)

**O tratamento ainda tem lacunas.**

- **Saída `0` com erro.** Simulei `exceptionDetails` com `text: ''` no auxiliar após o sinal. O ramo aceita a resposta e preserva `pronto: true` e saída `0`. Também simulei navegação sem medição e sem erro de transporte. O prazo expirou, o lançador escreveu o motivo e saiu `0`. A ocorrência da resposta com texto vazio em Chromium real fica [nao verificado]. [smoke_feriado_chromium_controlado.js:221](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:221) · [smoke_feriado_chromium.js:345](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:345)
- **Erro sem diagnóstico estruturado.** JSON inválido terminado por NUL lança `SyntaxError` fora de `falha` e `interrompe`. O lado simulado do auxiliar também lê o fd 3 sem listener de `error` e escreve no fd 4 com `writeSync` sem tratamento próprio. Esses caminhos escapam do contrato de registrar método ou canal mais motivo. [smoke_feriado_chromium.js:90](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:90) · [smoke_feriado_chromium_controlado.js:42](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:42) · [smoke_feriado_chromium_controlado.js:216](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:216) · [smoke_feriado_chromium_controlado.js:307](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:307)

### 4. Testes e regressão [nao verificado]

As asserções abaixo distinguem a c9 da versão com a respectiva correção retirada na simulação em memória, com CDP e pipes simulados. A execução da suíte em Node e Chromium fica [nao verificado]. Os casos de HTML criam perfil temporário e o teste da limpeza também grava um prelúdio. [test_smoke_feriado_chromium.py:39](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:39)

| Caso | Asserção que falha sem a correção |
|---|---|
| Binding da página imediato e em `load`, direto e controlado | `assertFalse(pronto)` falha quando se restaura o aceite do contexto padrão. [teste:138](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:138) |
| Contexto destruído em `Runtime.evaluate` | A c8 já registrava o erro. O teste morde em `pronto` falso e saída `1`. [teste:220](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:220) · [asserções:383](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:383) |
| `Page.navigate.errorText`, saída `2` do filho, erro no fd 4 e fechamento prematuro dos fds 3 e 4 | Em cada caso, falta o par `(method, motivo)` exigido na primeira asserção do auxiliar. O erro emitido no fd 4 pode lançar mesmo sem o diagnóstico. [teste:261](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:261) · [teste:294](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:294) · [asserção:376](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:376) |
| Erro na limpeza do Chromium do auxiliar, nos dois fds | Sem a propagação após `await fechamento`, o sinal sobrevive e falha `assertFalse(pronto)`. O teste também exige diagnóstico do fd e saída `1`. [teste:348](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:348) |
| Caso positivo reescrito, direto e controlado | Sem injetar a fonte, a asserção de saída `0` com JSON exato e largura `1365` deixa de ser satisfeita. [teste:76](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:76) |

**Terceiro bloqueio.** A transformação do feriado injeta chamadas `acao(...)` dentro de uma função que já declara `acao` a partir do JSON. O valor local é a string `feriado` ou `batida` e encobre a função da ponte. Executei a fonte gerada em memória e confirmei `Exceção na sonda: acao is not a function` ao abrir o drawer, sem pedido à ponte. O teste positivo reescrito injeta uma sonda mínima que não passa por `preparaSonda`. [smoke_feriado_chromium_sonda.js:61](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:61) · [smoke_feriado_chromium_sonda.js:108](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:108) · [test_smoke_clique_feriado_vira_trabalho.py:133](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:133) · [test_smoke_clique_feriado_vira_trabalho.py:257](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:257) · [test_smoke_feriado_chromium.py:76](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:76)

### 5. Capturas e escopo

O delta altera um `.catch()` existente. A nova guarda `if (!erroFatal)` silencia também uma rejeição **distinta** que chegue após a primeira falha. O novo tratador de rejeição do auxiliar encaminha o erro como resposta de `Fetch.fulfillRequest`. [smoke_feriado_chromium.js:160](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:160) · [smoke_feriado_chromium_controlado.js:334](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:334)

Os quatro arquivos do `delta.diff` anexo estão no escopo autorizado e os quatro hashes de blob da cópia conferem com o anexo. O `HEAD~1..HEAD` completo e a ausência de diferenças fora do anexo ficam [nao verificado], pois a cópia não tem metadados Git.

## 03/12 08:47 · sessao dec8e9517c89 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

RESUMO — As cinco trocas têm uma ocorrência cada, compilam em memória e derrubam as asserções esperadas com dublês (`app/chamados/services/tarefa_do_dia.py:922`, `app/chamados/services/tarefa_do_dia.py:931`, `app/chamados/services/tarefa_do_dia.py:936`, `app/chamados/services/tarefa_do_dia.py:948`, `app/folha/retrato_folha.py:1036`, `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:36`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:212`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:359`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:384`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:429`). `RED_base` tem sete módulos com falha por asserção ao usar o código da cópia de `8cca5719b` (`app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:33`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:212`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:378`, `app/chamados/tests/test_e3_r3_c6_sem_banco.py:407`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:88`, `app/folha/tests/test_raiz_disputa_col476.py:140`, `app/folha/tests/test_retrato_folha_drawer.py:141`). Na cópia alvo, o selo de `test_retrato_por_que_por_dia` acusa a gravação do lastro (`app/folha/tests/test_retrato_por_que_por_dia.py:1107`, `app/folha/export.py:1400`). Execução Django integral [nao verificado].

```json
{
  "modulos": [
    "chamados.tests.test_e3_degrau_dono_e_porta",
    "chamados.tests.test_e3_r3_c6_sem_banco",
    "folha.tests.test_e4c_f5_instante_destinos_da_retencao",
    "folha.tests.test_l129_fora_da_folha_so_le_a_tarefa",
    "folha.tests.test_raiz_disputa_col476",
    "folha.tests.test_retrato_folha_drawer",
    "folha.tests.test_retrato_porta_pelo_motivo"
  ],
  "mutantes": [
    {
      "nome": "MUT_chamado",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "        acusadores = set(retido.get('chamados_acusadores', ()))\n        if dono:\n            enderecos = [('chamado', pk) for pk in fila if pk in acusadores]",
      "depois": "        if dono:\n            enderecos = [('chamado', pk) for pk in fila]",
      "deve_cair": "folha.tests.test_e4c_f5_instante_destinos_da_retencao"
    },
    {
      "nome": "MUT_ausencia_parcial",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "            acao_dp = 'conferir_ausencia'",
      "depois": "            acao_dp = 'conferir_ausencia' if motivo != 'espelho_indefinida' else None",
      "deve_cair": "folha.tests.test_retrato_porta_pelo_motivo"
    },
    {
      "nome": "MUT_folga_indefinida",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "                acao_dp = escala[0]",
      "depois": "                acao_dp = escala[0] if escala[0] != 'plano_folgas' else None",
      "deve_cair": "folha.tests.test_retrato_porta_pelo_motivo"
    },
    {
      "nome": "MUT_passivo_e_linha_mista",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "        elif nome_acao in (VALIDAR, 'decidir') or (nome_acao == 'resolver_dia' and turno):",
      "depois": "        elif nome_acao == 'decidir' or (nome_acao == 'resolver_dia' and turno):",
      "deve_cair": "folha.tests.test_retrato_porta_pelo_motivo"
    },
    {
      "nome": "MUT_botao_implica_dono",
      "arquivo": "app/folha/retrato_folha.py",
      "antes": "    if not _cid or DONO_DO_FIO.get(fio_da_linha(linha)) not in ('admin', 'colab'):",
      "depois": "    if not _cid:",
      "deve_cair": "folha.tests.test_retrato_porta_pelo_motivo"
    }
  ]
}
```

## 03/12 08:40 · sessao 28f0962f278b · E4C-F5-82-FALTA · construtor · origem=Code

**RESUMO — c16 entregue na cópia 5b3135424.** O web, a API v2 e o POST de correção leem o botão pelo cartão inteiro. A disputa é eleita pelo chamado antes do filtro de titularidade. As contraprovas em memória deram verde na c16. [fio.py:136](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:136) · [fio.py:254](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:254) · [api/views.py:1098](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1098)

| Item | Sítio | RED | Mutante | rc em memória |
|---|---|---|---|---|
| c12 · Eleição | [cartão misto:333](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:333) | Em `dc4b9867d`, o montador faz zero chamadas ao eleitor compartilhado. Na c15, a externa vence no fio e a API devolve a própria que perdeu. | M1 restringe as candidatas à titularidade antes de eleger. [fio.py:148](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:148) | Base `1` · c15 `1` · c16 `0` · M1 `1` |
| c16 · Botão web e API | [cartão misto:408](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:408) · [destino:94](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:94) | Na c15, web/API dão `False/True` com pendência na outra disputa e `True/False` com a pergunta respondida no cartão. | M2 volta a passar ao leitor do botão só as perguntas da eleita. [api/views.py:1166](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1166) | c15 `1` · c16 `0` · M2 `1` |
| c16 · Guarda do POST | [cartão misto:422](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:422) | Na c15, o POST chama o escritor com pergunta pendente no cartão. A c16 devolve `400` antes da chamada. | M3 suprime o ramo `if not permitido`. [api/views.py:2729](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2729) | c15 `1` · c16 `0` · M3 `1` |
| c12 · 200 refs | [lote:196](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_fila_validar_lote.py:196) | Em `dc4b9867d`, a ordem da mensageria diverge. Isolado, o chat histórico também diverge nas refs e perde a confirmação quando a sugestão vem vazia. A c15 já passa. | M4 troca `fila['refs_lote']` por `p.get('refs', [])`. [core/views_ia.py:141](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/core/views_ia.py:141) | Base `1` · c15 `0` · c16 `0` · M4 `1` |

**Quem mais lê.** A carga do fio atende Meu Atendimento, fio administrativo, modal e seu re-render. A eleição também abastece a API de perguntas, a guarda de encerramento, a tarefa do dia e o escalonamento. [chamados/views.py:577](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:577) · [chamados/views.py:685](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:685) · [chamados/views.py:897](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:897) · [fio.py:632](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:632) · [api/views.py:2587](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2587) · [chamados/juizes.py:2597](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/juizes.py:2597) · [tarefa_do_dia.py:476](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/tarefa_do_dia.py:476) · [escalonar_chamados_supervisao.py:149](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/ponto/management/commands/escalonar_chamados_supervisao.py:149)

**Decisões na cópia.** O POST aceita `chamado_id` opcional. Com apenas `disputa_pk`, procura um cartão vinculado que eleja a disputa e libere o botão. Para disputas legadas sem vínculo com cartão, aplica o mesmo leitor às perguntas da disputa. No GET, o destino terminal passa a informar a eleita, com a pergunta ainda exibida no pai. A fixture da correção de resposta validada agora tem cartão. [api/views.py:2708](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2708) · [destino:64](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:64) · [test_wedge_correcao_assimetrica.py:26](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_wedge_correcao_assimetrica.py:26)

```text
E4C-F5-82-FALTA c16: ler a correção pelo cartão inteiro e eleger pelo chamado

OBRA: E4C-F5-82-FALTA
LEI-AKITA: origem=app/chamados/services/fio.py:136 e :254, testemunha=aguarda_o_colaborador e disputas_do_chamado_em_lote, RED=app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:333 e :408 mais app/api/tests/test_chamados_v2_destino.py:94 e app/chamados/tests/test_fila_validar_lote.py:196, quem-mais-le=Meu Atendimento e fio/modal admin e API de perguntas e guarda e tarefa do dia e escalonamento, juizes novos=0, padrao=single source of truth / um juiz por pergunta
```

**FILA —** Code certifica a suíte ORM, os motivos dos RED e os mutantes, seguido do opus verificador. Os rc da tabela vêm de execução em memória com fontes da cópia e bordas dubladas. Suíte ORM e produção [nao verificado]. [chamados/tests/e4_apoio.py:8](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/e4_apoio.py:8) · [config/settings_test.py:4](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/config/settings_test.py:4) [nao verificado]

## 03/12 08:38 · sessao 85d950705203 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO: Cura c9 aplicada aos dois bloqueios. Os lançadores aceitam o veredito da sonda apenas no mundo isolado, e falhas de CDP ou dos pipes registram a causa e saem com `rc 1`. `app/core/tests/smoke_feriado_chromium.js:58`, `:182`, `:331`; `app/core/tests/smoke_feriado_chromium_controlado.js:199`, `:244`, `:275`

| Item | Sítio | RED | Mutante | rc c8 / c9 / mutante em memória |
|---|---|---|---|---|
| 1. Veredito forjado nos dois lançadores | `smoke_feriado_chromium.js:182`, `:331`; `smoke_feriado_chromium_controlado.js:236`, `:275` | HTML chama `window.smokeRegistra` com `pronto: true` e largura `999`, imediatamente e no `load`. `test_smoke_feriado_chromium.py:129` | Expor o binding no mundo principal e voltar a aceitar o contexto padrão do frame. | `0 / 1 / 0` |
| 2. `Runtime.evaluate` com contexto destruído | `smoke_feriado_chromium.js:98` | Exige diagnóstico `Runtime.evaluate: uniqueContextId not found` e saída `1`. `test_smoke_feriado_chromium.py:220` | Resolver a avaliação como `undefined` e preservar apenas o diagnóstico. | `0 / 1 / 0` |
| 2. `Page.navigate` com `errorText` | `smoke_feriado_chromium.js:102` | Envia `errorText` sozinho e exige método, motivo e saída `1`. `test_smoke_feriado_chromium.py:261` | Rejeitar a navegação sem passar pela rotina que diagnostica e fixa a saída. | `0 / 1 / 0` |
| 2. Filho sai com `2` após `pronto` | `smoke_feriado_chromium.js:85` | Exige diagnóstico do Chromium e saída `1` mesmo após publicar a medição. `test_smoke_feriado_chromium.py:267` | Ignorar o código do filho durante o encerramento. | `0 / 1 / 0` |
| 2. Erro no fd 4 durante o encerramento | `smoke_feriado_chromium_sonda.js:23` | Injeta erro no recebimento e exige diagnóstico com `CDP fd 4` e motivo. `test_smoke_feriado_chromium.py:294` | Remover o tratador `error` do fd 4. | `1 / 1 / 1`, diagnóstico estruturado só na c9 |
| 2. Fechamento prematuro dos fd 3 e 4 | `smoke_feriado_chromium_sonda.js:16`, `:24`, `:30` | Fecha cada pipe durante o encerramento e exige canal, motivo e saída `1`. `test_smoke_feriado_chromium.py:309` | Dispensar a verificação de escrita concluída no fd 3 ou remover o tratador `close` do fd 4. | `0 / 1 / 0` |
| 2. Erro de pipe na limpeza do auxiliar | `smoke_feriado_chromium_controlado.js:199`, `:288` | Injeta erro em cada fd após a medição e exige diagnóstico do canal, invalidação do sinal e saída `1`. `test_smoke_feriado_chromium.py:331` | Retirar a marcação de saída `1` do auxiliar e deixar a limpeza devolver o sinal mesmo com falha registrada. | `0 / 1 / 0` |

Os 27 cenários de CDP simulado concluíram com os resultados esperados. A suíte local coletou 34 testes e parou por falta de Node e Chromium. A execução real dos RED c4–c9, dos mutantes e dos chamadores de feriado e ausência fica [nao verificado]. `app/core/tests/test_smoke_feriado_chromium.py:31`, `:129`

Para preservar os chamadores atuais, a c9 carrega as sondas dos fontes de teste da cópia e encaminha ao mundo principal apenas ações das APIs da aplicação. Em `file://`, o lançador usa uma cópia temporária do HTML sem os blocos de sonda embutidos. `app/core/tests/smoke_feriado_chromium_sonda.js:33`, `:96`; `app/core/tests/smoke_feriado_chromium.js:13`, `:261`

```text
PISTA3-CHROMIUM-SAI c9: isola a sonda e propaga falhas de CDP e dos pipes

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:58 e app/core/tests/smoke_feriado_chromium_controlado.js:199, testemunha=diagnóstico e rc dos lançadores, RED=app/core/tests/test_smoke_feriado_chromium.py:129, quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:598 e app/core/tests/test_smoke_clique_ausencia_efeito.py:161, juizes novos=0, padrao=n/a (instrumento)
```

**FILA:** Code para suíte, motivo dos RED e mutantes, seguido do opus verificador. [nao verificado] [nao verificado]

## 03/12 08:37 · sessao 47fc1d313381 · DESLIGADOS-RETIDOS-UNIVERSO · construtor · origem=Code

RESUMO: `desligados_retidos` agora conta apenas quem `esta_desligado` identifica como desligado e tem dias já calculados em `_por_colab[cid][1]`. O teste da c4 deu `rc=1` na base e `rc=0` com a cura. [app/folha/fora_da_folha.py:181](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/folha/fora_da_folha.py:181) [app/chamados/tests/test_desligados_retidos.py:59](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos.py:59) [nao verificado]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Teste da c4 | `app/chamados/tests/test_desligados_retidos.py:59` | Na base `a7348b443`, `[41, 42] != [41]`. Só o nome e o docstring do teste foram ajustados, nas linhas 1 e 15. | Remover o filtro de dias inclui o desligado 42. Remover `esta_desligado` inclui o ativo 43. Ambos falham na mesma asserção. `app/folha/fora_da_folha.py:181` | Base `1`, cura `0`, mutantes `1/1` |
| Fixture de folha | `app/folha/tests/test_lei_desligado_nao_trava.py:179` | A expectativa passou de `[self.d.pk]` para `[]` quando só o rótulo `furo_espelho` é forçado. | Sem o filtro de dias, o corpo do teste com I/O simulado falha com `[41] != []`. `app/folha/fora_da_folha.py:181` | Cura `0`, mutante `1` em memória |
| Censo e carimbo | `app/chamados/services/vigia_fio.py:580`, `app/chamados/management/commands/vigiar_fio_morto.py:251` e `:296` | — | — | `0` em memória. O censo somou `1` e o vigia publicou `1` na saída e no carimbo. |
| Testes vizinhos | `app/chamados/tests/test_e3_volta7_sem_banco.py:18`, `app/chamados/tests/test_e3_r3_c15_sem_banco.py:256`, `app/chamados/management/commands/vigiar_fio_morto.py:170`, `app/folha/tests/test_lei_desligado_nao_trava.py:18` | O recorte ampliado repetiu os mesmos 14 erros de importação em 27 testes na base e na cópia. | — | Recorte sem banco com a c4 `0` (22 testes), ampliado `1` em ambos |

Suíte completa, produção e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

```text
DESLIGADOS-RETIDOS-UNIVERSO c5: conta desligados com dias retidos pelo juiz

OBRA: DESLIGADOS-RETIDOS-UNIVERSO
Reaproveita os dias de _dias_que_retem já guardados em _por_colab.
Ajusta a expectativa do fixture de folha em app/folha/tests/test_lei_desligado_nao_trava.py:179.
LEI-AKITA: origem=app/folha/fora_da_folha.py:181, testemunha=_por_colab[cid][1], RED=app/chamados/tests/test_desligados_retidos.py:59, quem-mais-le=censo_alcance+vigiar_fio_morto, juizes novos=0, padrao=juiz unico
```

## 03/12 08:31 · sessao 2d2bd2efe5e8 · DESLIGADOS-RETIDOS-UNIVERSO · construtor · origem=Code

RESUMO: `desligados_retidos` restaurado no produtor, no censo e no carimbo. O RED reproduziu a divergência `[41, 42] != [41]` e derrubou três mutantes. [app/folha/fora_da_folha.py:183] [app/chamados/services/vigia_fio.py:580] [app/chamados/management/commands/vigiar_fio_morto.py:296] [app/chamados/tests/test_desligados_retidos.py:59]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Contador igual ao universo do juiz | `app/chamados/tests/test_desligados_retidos.py:30` | A c3, com a chave restaurada em memória, e a cópia falham na comparação dos IDs. O contador inclui o desligado 42, que tem zero dias no juiz. `app/chamados/tests/test_desligados_retidos.py:59` | Contar pelo rótulo `furo_espelho` inclui o 42. Contar todos com dias inclui o ativo 43. Publicar `[]` perde o desligado 41. `app/folha/fora_da_folha.py:181` | RED `1`, controle em memória `0`, mutantes `1/1/1` |
| Opus 2 | `app/docs/BACKLOG.md:740` | Registrado `padrao=n/a (medida)` | — | — |
| Opus 3 | `a49ee1fce:app/docs/DESLIGADOS-RETIDOS-UNIVERSO/c1/r.md:1` | Relatório removido de `app/docs` | — | — |

O delta sobre `dc4b9867d`, anterior à C1, contém o teste e a linha do BACKLOG. A regra que filtra pelos dias foi exercitada só em memória. O RED segue falhando na cópia entregue. [app/docs/BACKLOG.md:740] [app/folha/fora_da_folha.py:181] [app/chamados/tests/test_desligados_retidos.py:59]

O recorte sem banco passou 12 testes. O recorte ampliado teve os mesmos 9 erros de importação na c3 e na cópia, em 39 testes. Suíte inteira, produção e certificação pelo Code e pelo opus [nao verificado]. [app/chamados/tests/test_e3_volta7_sem_banco.py:18] [app/folha/retrato_folha.py:1030] [app/chamados/management/commands/vigiar_fio_morto.py:170] [nao verificado]

```text
DESLIGADOS-RETIDOS-UNIVERSO c4: restaura a chave e mede a divergência com o juiz

OBRA: DESLIGADOS-RETIDOS-UNIVERSO
Restaura desligados_retidos no produtor, leitores e testes da C1. [nao verificado]
Registra padrao=n/a (medida) no BACKLOG e remove o relato c1 de app/docs.
LEI-AKITA: origem=app/folha/fora_da_folha.py:124, testemunha=dias_que_seguram, RED=app/chamados/tests/test_desligados_retidos.py:59, quem-mais-le=censo_alcance+vigiar_fio_morto, juizes novos=0, padrao=n/a (medida)
FILA: Code confere RED, mutantes e suíte. Opus faz a verificação final. [nao verificado]
```

## 03/12 08:30 · sessao 9fe22862d99b · - · - · origem=Ronald (tmux)

- O botão vem da leitura do cartão inteiro em `chamados/services/fio.py:508–516`. A API reduz a lista à disputa eleita em `api/views.py:1113–1118,1180–1184`. A extração precisa compartilhar a lista de perguntas usada pelo cartão para calcular o botão e preservar a lista JSON do app, que segue a consulta C6 e o fallback para o pai em `api/views.py:1018–1038`.
- As leituras API elegem por colaborador em `api/views.py:1018,2605`, enquanto a guarda e o eleitor unitário partem do chamado em `chamados/juizes.py:2595–2598` e `chamados/services/fio.py:120–183`. O filtro de propriedade deve ocultar a eleita alheia após a eleição. O painel admin tem um selo para exibir essa eleita no cabeçalho em `chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:157–168`.
- O POST recebe apenas a disputa pela URL em `api/urls.py:94`. Os testes estabelecem compatibilidade com disputa sem container e sem destino, e com disputa sem container e com destino, em `chamados/tests/test_b8_smoke_portas.py:34–46` e `chamados/tests/test_wedge_correcao_assimetrica.py:26–56`. A porta de escrita revalida aberta e teto sob trava em `chamados/models.py:2519–2536`.
- O teste de destino precisa manter o container da disputa respondida para o web da c15 carregar a pergunta. O teste original remove esse container e também cria a concorrente sem container em `api/tests/test_chamados_v2_destino.py:91–111`. O caso histórico sem container está fixado em `chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:170–177`.
- O caminho do lote já usa as referências canônicas em `core/views_ia.py:135–151,172–181` e `chamados/services/validacao.py:1357–1385`. Um mutante que volta a usar `p.get('refs', [])` atinge as três variações de `chamados/tests/test_fila_validar_lote.py:228–243`. Execução [não verificado].

## 03/12 08:29 · sessao 3bbafb1bc3bc · - · - · origem=Ronald (tmux)

- Use `padrao=single source of truth / um juiz por pergunta`. [docs/PLANO-PADROES.md:55](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/docs/PLANO-PADROES.md:55)
- Os testes de integração são `TestCase` ORM e o settings de teste força PostgreSQL. A cópia já oferece execução de corpos reais sem banco, com mutação em memória. [config/settings_test.py:4](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/config/settings_test.py:4) [chamados/tests/e4_apoio.py:8](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/e4_apoio.py:8) [chamados/tests/e4_catracas.py:8](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/e4_catracas.py:8) [nao verificado]
- O RED do lote usa a contraprova histórica `dc4b9867d`, cujo chat aceitava as referências da proposta. A c15 já lê as referências da fila. [core/views_ia.py:138](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/core/views_ia.py:138)
- O cenário inverso do cartão deve manter o container da disputa cuja pergunta respondida aparece no web. A fixture atual remove o container das duas disputas, e há um selo que exige corpo web vazio para disputa sem container. [api/tests/test_chamados_v2_destino.py:91](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:91) [chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:170](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:170)

## 03/12 08:29 · sessao d5123e86609d · - · - · origem=Ronald (tmux)

A c15 já contém a cura do lote. O chat usa `refs_lote` em `core/views_ia.py:135-151`, e `chamados/services/validacao.py:1357-1385` limita e preserva a ordem das primeiras 200. O mutante que volta a usar as refs sugeridas pelo chat deve cair em `chamados/tests/test_fila_validar_lote.py:241-243`. Execução pelo explorer [nao verificado].

O RED da eleição deve trocar a expectativa de `maior.pk` por `None` na resposta da API quando a disputa externa vence. A eleição fica observável no fio e o descarte do resultado alheio fica observável na resposta. O mutante que filtra pelo colaborador antes de eleger restitui `maior.pk`. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:333-369`, `api/views.py:1018-1040`, `api/views.py:1112-1118`.

A paridade do botão precisa ler a web do colaborador em `chamados/views.py:567-577`. Os dois cenários opostos estão em `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:387-407` e `api/tests/test_chamados_v2_destino.py:91-111`. O POST recebe apenas `disputa_pk` e os testes legados cobrem disputa sem cartão. `api/urls.py:94`, `chamados/tests/test_b8_smoke_portas.py:34-46`, `chamados/tests/test_wedge_correcao_assimetrica.py:26-56`.

## 03/12 08:23 · sessao 8d1af4160d84 · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

RESUMO: parcial paga abona 240 min sem trabalho e respeita o teto de 180 min no caso com par fechado | proximo: Code rodar o RED-CERTO e a suíte, depois Opus verificar | onde: escala/utils.py:2146

A grade usa o cálculo existente de cobertura e limita o abono ao saldo entre previsto e trabalhado. O teste usa uma pausa prevista de 12h a 13h na célula e o modo duração para que o par fechado de 12h a 17h some 300 minutos trabalhados. [escala/utils.py:2146](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/utils.py:2146) [escala/tests/test_abono_parcial_sem_par_fechado.py:20](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/tests/test_abono_parcial_sem_par_fechado.py:20) [nao verificado]

- **Antes da cura**, C1 e C2 falharam com `240 != 0`. C3 passou como contra-prova. Com a cura, os três passaram em memória. [escala/tests/test_abono_parcial_sem_par_fechado.py:52](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/tests/test_abono_parcial_sem_par_fechado.py:52) [nao verificado]
- **Mutantes em memória.** Remover `trabalhado == 0 or` da condição fez C1 e C2 voltarem a 0. Trocar `round(min(saldo, coberto), 2)` por `round(coberto, 2)` fez C3 retornar 240 em vez de 180. [escala/utils.py:2147](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/utils.py:2147) [escala/utils.py:2164](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/utils.py:2164)

A mensagem de commit manteve `padrao=juiz unico` e registrou como `retratar_exportada`, `_gravado_x_grade` e `_cumprido` leem o abono e em que condições seus resultados podem mudar. [docs/ABONO-X-SAIDA-ANTECIPADA.commit.txt:4](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/docs/ABONO-X-SAIDA-ANTECIPADA.commit.txt:4) [nao verificado]

A catraca passou nos 35 testes em memória. A execução pelo Django parou na importação do framework. Suíte Django e efeitos em produção ficam **[nao verificado]**. [core/tests/test_medida_turno_do_par.py:28](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:28) [manage.py:11](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/manage.py:11) [nao verificado]

## 03/12 08:21 · sessao 885de946f5c2 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

RESUMO: cura e cinco REDs na cópia | proximo: certificação do Code e do Opus, seguida do smoke | onde: app/chamados/services/tarefa_do_dia.py:899

A tarefa publica fio, dono e destinos no mesmo registro diário. `fora_da_folha` agrega esses fios, o lavrador grava os registros e o Retrato lê o balde por `DONO_DO_FIO`. A tabela de portas traduz os destinos gravados em links. `app/folha/fora_da_folha.py:221`, `app/folha/retrato_folha.py:230`, `app/folha/retrato_folha.py:1036`, `app/folha/retrato_folha.py:1273`, `app/folha/portas_retencao.py:118`

| Caso | Resultado esperado na nova lavra |
|---|---|
| **col246 · 01/11** | **Sem ação disponível**, sem **Conferir chamado**, para o `cobrar` residual do anexo. O botão exige que o mesmo chamado esteja no lastro do protesto e na fila autorizada pela tarefa. `app/chamados/services/tarefa_do_dia.py:816`, `app/chamados/services/tarefa_do_dia.py:921`, `app/ponto/services/cartorio.py:1910` |
| **col327 · 10/11** | **Admin** com **Conferir ausência**. `PARCIAL_SEM_PERIODO` autoriza a lista de ausências filtrada pelo colaborador e pelo dia. Cobertura incidental fica fora da escolha do destino. `app/chamados/services/tarefa_do_dia.py:928`, `app/folha/portas_retencao.py:77` |
| **col476 · 25/10** | **Admin** com **Plano de Folgas** em **10/2026**, para o vínculo e ciclo do literal. Sem vínculo, a porta é **Vínculo da escala**. Fora dos ciclos do Plano, é o editor da agenda. A asserção anterior foi invertida para exigir o dono junto com o Plano. `app/chamados/services/tarefa_do_dia.py:879`, `app/folha/portas_retencao.py:83`, `app/folha/tests/test_raiz_disputa_col476.py:140` |
| **col265 · 31/10** | A porta existente é **Validar no fio**. Resposta legível e âncora elegível no modal dão **Admin** e botão datado. Se a pergunta 52184 ainda cair em `passivo_sem_linha` sem outra ação alcançável, o dia fica em **Sem leitura (sistema)**, sem botão. A elegibilidade atual em produção está [nao verificado]. `app/chamados/services/tarefa_do_dia.py:157`, `app/chamados/services/tarefa_do_dia.py:467`, `app/chamados/services/tarefa_do_dia.py:946`, `app/chamados/urls.py:39` |

Lista, barra, pílulas, Raio-X e PDF do Retrato compartilham o recorte. O vigia de retido calado lê o balde e conta os dias sem leitura separadamente. O vigia do fio consome a publicação diária, e a pauta dos discordantes lê o fio diário da tarefa. O TXT e o PDF de retidos continuam usando a classificação do export. `app/folha/views_retrato.py:232`, `app/folha/views_retrato.py:260`, `app/folha/views_retrato.py:394`, `app/folha/views_retrato.py:520`, `app/folha/retrato_folha.py:853`, `app/folha/vigia_retido_calado.py:78`, `app/chamados/services/vigia_fio.py:636`, `app/ponto/services/pautas_dos_discordantes.py:84`, `app/folha/export.py:1336`, `app/folha/views.py:867`

**Legado.** Sem relavra, o balde gravado permanece. Destinos causais diários antigos ficam ocultos porque a foto não registrou o dono por dia. As portas gerais do legado ainda exigem fio com dono. Uma ata antiga de cobrança sem lastro também fica sem **Conferir chamado** até que o cartório grave esse lastro. `app/folha/retrato_folha.py:473`, `app/folha/retrato_folha.py:1025`, `app/chamados/services/tarefa_do_dia.py:921`, `app/ponto/services/cartorio.py:1906`

### RED-CERTO

Os cinco testes falharam por asserção na base `8cca5719b`, passaram com a cura e cada um falhou com seu mutante em memória. O recorte local passou **16 testes com dublês** e **57 testes sem banco**. A certificação e a execução Django integral estão [nao verificado]. `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:14`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:201`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:350`, `app/chamados/tests/test_e3_r3_c6_sem_banco.py:60`

| RED | Mutante que falhou |
|---|---|
| Chamado | Tirar o filtro pelo lastro e aceitar qualquer chamado da fila do dono. `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:35` |
| Ausência parcial | Manter o endereço da ausência e suprimir a publicação do fio `admin`. `app/folha/tests/test_retrato_porta_pelo_motivo.py:350` |
| Folga indefinida | Manter o endereço do Plano e suprimir a publicação do fio `admin` só para o Plano. `app/folha/tests/test_retrato_porta_pelo_motivo.py:201` |
| Passivo e linha mista | Retirar `validar` dos destinos publicados. `app/folha/tests/test_retrato_porta_pelo_motivo.py:365` |
| Propriedade fixa | Remover a guarda de `DONO_DO_FIO` da linha e deixar aparecer botão sem dono. `app/folha/tests/test_retrato_porta_pelo_motivo.py:411` |

`bin/suite.sh --dir … --only … --seco` retornou **0** para 18 módulos. A execução efetiva ficou pendente porque a pista usa SSH e a rota local usa Docker e banco. O diff ficou na cópia, com o `HEAD` na base, conforme a restrição de escrita e a proibição de commit do brief. `bin/suite.sh:302`, `bin/suite.sh:325`, `bin/suite.sh:564`

### Texto de smoke para Fernando

> Fernando, na competência 11/2026 da empresa 2, abra o Retrato relavrado e confirme os dois casos já liberados. Na mesma tela, confira col246 sem botão, col327 em Admin com **Conferir ausência** em 10/11 e col476 em Admin com **Plano de Folgas** em outubro. Para col265, confira se **Validar no fio** abre a pergunta de 31/10. Se ainda aparecer **Sem leitura (sistema)**, registre se a pergunta 52184 segue em `passivo_sem_linha`. Resultado em produção [nao verificado].

### Corpo preparado para o commit único [nao verificado]

```text
Publica fio e destinos do Retrato pela tarefa do dia

Inverte a caracterização de col476 para exigir Admin junto ao Plano de Folgas.
Leitores: lista, barra, Raio-X, PDF do Retrato, pílulas, vigia de retido
calado, vigia do fio e pauta dos discordantes.

LEI-AKITA: origem=app/chamados/services/tarefa_do_dia.py, testemunha=fio do cartorio via DONO_DO_FIO, RED=chamado/ausencia parcial/folga indefinida/passivo e linha mista/botao implica dono, quem-mais-le=lista/barra/Raio-X/PDF do Retrato/pilulas/vigia de retido calado/vigia do fio/pauta dos discordantes, juizes novos=0, padrao=Single Source of Truth
OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 03/12 08:19 · sessao 4f22e31f7c2d · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: BLOQUEIA 2 | proximo: isolar a sonda do JavaScript servido e fazer falhas de CDP e do transporte saírem com diagnóstico e código 1 | onde: app/core/tests/smoke_feriado_chromium_controlado.js:245, app/core/tests/smoke_feriado_chromium.js:90

1. **BLOQUEIA 1 continua.** O auxiliar abandonou a leitura do DOM. Atributos, inclusive quando escritos em `load` ou `DOMContentLoaded`, valores em `window.*`, console e `postMessage` por si só ficam fora do caminho que aceita o veredito. O binding nativo `window.smokeRegistra`, porém, está disponível no mesmo contexto padrão em que o HTML servido executa. O filtro confere sessão, nome do binding e contexto do frame principal. Qualquer script nesse contexto pode chamar o binding, inclusive de um listener tardio enquanto o auxiliar ainda coleta o sinal. A c8 aceita o payload sem distinguir qual script chamou. O lançador principal também expõe o binding à página e usa `pronto: true` do payload depois de conferir a identidade do documento. Reprodução ponta a ponta no Chromium: [nao verificado]. `smoke_feriado_chromium_controlado.js:173`, `:207–220`, `:244–251`, `:261–268`; `smoke_feriado_chromium.js:130`, `:182–196`, `:286`.

2. **BLOQUEIA 2 continua.** A c8 registra `method` e motivo antes da guarda de `erroFatal` e fixa saída `1` para erros de comandos pendentes e erros emitidos pelo fd 3, inclusive no encerramento. Ainda há caminhos com saída `0`. Na simulação em memória, `Runtime.evaluate` com contexto destruído registrou o erro e preservou saída `0`, comportamento exigido pelo teste existente. `Page.navigate` com `errorText` sozinho produziu saída `0` e diagnóstico sem `method`. Um filho com código `2` no encerramento após `pronto` também deixou o lançador sair `0`. O fd 4 do lançador principal tem leitura, mas carece de tratamento `error` com diagnóstico do canal. `smoke_feriado_chromium.js:47–78`, `:87–95`, `:231–234`, `:302–325`; `test_smoke_feriado_chromium.py:176–183`, `:256–260`. [nao verificado]

3. **Os três testes novos exercitam estas linhas.** A execução da suíte em Node e Chromium fica [nao verificado]. O teste de HTML cria um perfil temporário, o que exige escrita. `test_smoke_feriado_chromium.py:30–45`. [nao verificado]

   - **Listener de `load`** — a primeira asserção reprovaria na c7 quando o marcador escrito pelo listener fosse lido. Na c8, o único sinal aceito vem do binding e, sem ele, o auxiliar devolve `documento atendido sem executar a sonda`. O teste cobre a escrita do atributo. `test_smoke_feriado_chromium.py:97–110`; `smoke_feriado_chromium_controlado.js` c7 `:184–201`, c8 `:215–217`, `:303–307`. [nao verificado]
   - **Dois erros em voo** — na simulação com o lançador c7, a saída já era `1`, mas faltavam os dois eventos. Com a c8 apareceram ambos, em ordem, antes de `finally`. A asserção de eventos em `test_smoke_feriado_chromium.py:199–204` exige o diagnóstico antes da guarda em `smoke_feriado_chromium.js:47–52`.
   - **Erro no fd 3 durante o encerramento** — com `finish` e `error` simulados, a c7 manteve o JSON de sucesso, sem diagnóstico do canal e com saída `0`. A c8 manteve o JSON, registrou `CDP fd 3` e saiu `1`. As asserções de `test_smoke_feriado_chromium.py:233–240` exercitam `smoke_feriado_chromium.js:48–50` e `:78`.

4. **Escopo e tratamento de erros.** A comparação das duas cópias encontrou diferenças só nos três arquivos do delta, que não introduz `except` nem `.catch()`. Ainda assim, o auxiliar novo pode perder erro de pipe durante a limpeza: o listener chama `abort`, mas, depois de `navega()` resolver com o sinal, a limpeza só aguarda a promessa de fechamento, que resolve sem registrar nem propagar a causa. `delta.diff`; `smoke_feriado_chromium_controlado.js:193–200`, `:250–257`.

## 03/12 08:15 · sessao a2ac9ffcfd1c · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO: A c8 usa o binding nativo do Chromium como prova da sonda, registra cada erro de comando e faz a falha no fd 3 sair com código `1`. [smoke_feriado_chromium_controlado.js:215](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:215) · [smoke_feriado_chromium.js:47](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:47) · [smoke_feriado_chromium.js:78](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:78)

| Item | Sítio | RED na c7, em memória | Mutante e motivo da falha | rc do teste c7 / c8 / mutante | [nao verificado]
|---|---|---|---|---|
| 1. Sinal da sonda | [Filho controlado:173](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:173) | O listener tardio preenche o atributo sem chamar a sonda. A c7 publica `pronto: true`. [Teste:97](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:97) | Restaurar `--dump-dom` e a leitura de `data-smoke-cdp` da c7. Volta a publicar `pronto: true`. | `1 / 0 / 1` | [nao verificado]
| 2a. Dois erros em voo | [Lançador:47](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:47) | A c7 preserva o primeiro motivo no stdout, mas omite os dois diagnósticos por método antes de `finally`. [Teste:193](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:193) | Condicionar o registro a `method && (encerrando \|\| !erroFatal)`. O diagnóstico de `Fetch.failRequest` desaparece. | `1 / 0 / 1` | [nao verificado]
| 2b. Erro no pipe de envio | [Lançador:78](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:78) | A falha injetada no fechamento fica sem diagnóstico e o processo sai com `0`. A c8 registra `CDP fd 3` após `finally` e sai com `1`. [Teste:220](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:220) | Religar `falha` diretamente ao evento `error` do fd 3. O diagnóstico desaparece e o processo volta a sair com `0`. | `1 / 0 / 1` | [nao verificado]

Em memória, as 27 provas passaram na c8, incluindo as regressões da c4 à c7. A execução direta parou por falta de Node e Chromium. Suite, REDs e mutantes ponta a ponta [nao verificado]. [test_smoke_feriado_chromium.py:29](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:29) [nao verificado]

```text
Corrige a origem da medição e os diagnósticos do pipe CDP

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: padrao=n/a (instrumento)
```

**FILA** → Code para suite, motivos dos REDs e mutantes → Opus verificador. [nao verificado] [nao verificado]

## 03/12 08:14 · sessao 31a594a13377 · RAIOX-DIAS-DERIVA · construtor · origem=Code

**RESUMO** — C4 corrigiu os oito erros do anexo nas fixtures. Os 116 testes dos quatro módulos e os 10 testes da c3 passaram com adaptações de dependências em memória. [e3_portas_apoio.py:18](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/chamados/tests/e3_portas_apoio.py:18) · [test_raiox_dias_deriva.py:124](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/tests/test_raiox_dias_deriva.py:124) [nao verificado]

A c3 passou a importar `quantidade_dias_retidos` no lavrador. Para furo de espelho, ele copia `dias` e `datas` já publicados em `colabs`. Quando essa contagem não foi publicada, como em férias com batida, ele aplica a função compartilhada com o preview e o PDF à lista que já veio em `itens`. A consulta continua única. Por isso, o dublê passou a publicar a função real, carregada por AST, junto com o resultado fixo da consulta. [retrato_folha.py:1225](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/retrato_folha.py:1225) · [fora_da_folha.py:186](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/fora_da_folha.py:186) · [views.py:427](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:427) · [retidos_pdf.py:91](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/retidos_pdf.py:91) · [e4_apoio.py:8](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/chamados/tests/e4_apoio.py:8) [nao verificado]

| Erro | Causa | Sítio | Cura | rc |
|---|---|---|---|---|
| 7 `ImportError` | Os dublês em `sys.modules` publicavam apenas `fora_da_folha` | `test_e3_degrau_dono_e_porta.py:916`, `test_e3_r3_c5_sem_banco.py:82` e `:145`, `test_e3_r3_c6_sem_banco.py:80` e `:102`, `test_e3_r3_c7_sem_banco.py:143` | Publicar `quantidade_dias_retidos` da fonte real em `chamados/tests/e3_portas_apoio.py:18` | C4 `0` · M1 `1` |
| 1 `IndexError` | O C5 executa a função real com `furo=[7]` e `itens=[]`. A c3 passou a montar `colabs` percorrendo `itens`, que nesse caso estava vazio | `chamados/tests/test_e3_r3_c5_sem_banco.py:19`, `:31` e `:42`, `folha/fora_da_folha.py:231` | Declarar em `itens` o mesmo retido por `furo_espelho` já presente em `furo` e `dias` | C4 `0` · M2 `1` |

**RED-CERTO.** Reusei os testes do anexo com as asserções originais. Em memória, **M1** omitiu `quantidade_dias_retidos` do módulo falso e reproduziu os sete `ImportError`. **M2** restaurou `itens=[]` e `fora_por_motivo={}` com `furo=[7]` e reproduziu o `IndexError` em `colabs[0]`. [e3_portas_apoio.py:18](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/chamados/tests/e3_portas_apoio.py:18) · [test_e3_r3_c5_sem_banco.py:31](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/chamados/tests/test_e3_r3_c5_sem_banco.py:31) [nao verificado]

**Validação local.** Os oito casos do anexo passaram na execução direta. Nos quatro módulos completos, a execução direta retornou `rc=1` por dois imports de Django que já falhavam na base. Com esses dois pontos adaptados em memória, rodaram 116 testes com `rc=0`. Os dois módulos da c3 rodaram 10 testes com `rc=0`, usando os corpos reais e dublês de Django e ReportLab. A execução oficial do `red_C3` e da inteira4 sobre a C4 segue **[nao verificado]**. [chamados/juizes.py:8](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/chamados/juizes.py:8) · [tarefa_do_dia.py:567](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/chamados/services/tarefa_do_dia.py:567) · [requirements.txt:13](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/requirements.txt:13) · [requirements.txt:28](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/requirements.txt:28) [nao verificado]

```text
RAIOX-DIAS-DERIVA C4: alinhar os dublês do retrato à fonte de dias

OBRA: RAIOX-DIAS-DERIVA
LEI-AKITA: origem=folha/fora_da_folha.py:186, testemunha=chamados/tests/e3_portas_apoio.py:18, RED=chamados/tests/test_e3_r3_c5_sem_banco.py:31+chamados/tests/test_e3_r3_c5_sem_banco.py:82, quem-mais-le=folha/retrato_folha.py:1241+folha/views.py:427+folha/retidos_pdf.py:91, juizes novos=0, padrao=Single Source of Truth
```

**FILA** — Code roda os quatro módulos, `red_C3` e a inteira4, conferindo os motivos dos dois REDs. Depois, opus faz a verificação final. [docs/LEIS.md:147](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/LEIS.md:147)

## 03/12 08:09 · sessao 584dd41224d9 · TURNO-ABERTO-CLASSE · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 08:07 · sessao 06287cb619f7 · SITUACAO-LEITOR-CRU · construtor · origem=Code

RESUMO: batida migrada nos dois kernels e RED reproduzido em memória | proximo: suite integrada e certificação pelo Code e pelo Opus | onde: app/api/views.py:406 e app/api/views_core.py:392

Os dois kernels consultam `esta_desligado` primeiro, devolvem o `403` próprio de férias em seguida e usam `SITUACAO_CHOICES` para recusar valores desconhecidos. Com o juiz real e as quatro situações atuais, os códigos e mensagens das recusas foram preservados no ensaio em memória. `app/api/views.py:406`, `app/api/views_core.py:392`, `app/colaboradores/models.py:295`, `app/colaboradores/services/desligamento.py:25`

**RED-CERTO local.** Com cadastro `desligado`, juiz simulado em `False` e tipo inválido, a base `57529e0d` devolveu `403 colab_situacao_invalida` nos dois kernels. A cura chegou a `400 Tipo inválido.` Restaurar `situacao not in ('ativo', 'afastado')` na terceira guarda reproduziu o `403` e derrubou o selo L030. Trocar `esta_desligado(colab)` por uma comparação crua devolveu `403 colab_desligado` no mesmo cenário. `app/api/tests/test_situacao_leitor_cru_pelo_juiz.py:89`, `app/api/tests/test_l030_selo_porta.py:159`

**Testes.** Sete testes dos selos passaram. O `suite.sh --only … --seco` selecionou os quatro módulos e retornou `0`. A execução integrada, incluindo `test_l030_batida_pela_porta.py` com as asserções originais, ficou [nao verificado] porque a suíte usa SSH ou Docker com banco. A catraca de linhas do turno acusou as mesmas sete divergências na base e na cópia. `app/core/tests/test_selo_leitores_de_desligamento.py:118`, `app/api/tests/test_l030_batida_pela_porta.py:65`, `bin/suite.sh:302`, `bin/suite.sh:379`, `bin/suite.sh:564`, `app/core/tests/test_medida_turno_do_par.py:566`

As duas linhas do censo estão como `migrado`. O texto do commit inclui `LEI-AKITA`, `OBRA` e a coautoria. O commit ficou pendente pela proibição expressa de `git commit` no brief. [app/docs/SITUACAO-LEITOR-CRU.commit.txt:1](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/docs/SITUACAO-LEITOR-CRU.commit.txt:1) [nao verificado]

## 03/12 08:07 · sessao dde6bfd8983f · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: BLOQUEIA 2

1. **Documento servido.** A c7 corrige o caso de `x-data-smoke-cdp`. Com o mesmo DOM simulado, a regex da c6 extraiu `pronto: true` e largura `1366`, enquanto a da c7 leu o marcador vazio. Ainda há falso verde sem chamada à sonda. Um listener de `load` registrado pelo HTML servido depois do listener da instrumentação pode sobrescrever `data-smoke-cdp` com as medidas. O filho aceita o valor serializado como sinal da sonda. A reprodução ponta a ponta no Chromium fica [nao verificado]. [smoke_feriado_chromium_controlado.js:184](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/smoke_feriado_chromium_controlado.js:184) · [smoke_feriado_chromium_controlado.js:197](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/smoke_feriado_chromium_controlado.js:197)

2. **Erro CDP.** A c7 faz `pronto` esperar pelos comandos pendentes e registra uma resposta de erro recebida durante o encerramento, com saída `1`. Ainda há perda de diagnóstico para respostas em voo. Se dois comandos retornam erro enquanto `encerrando` está falso, o segundo encontra `erroFatal` preenchido e sai de `falha` antes de registrar seu motivo. A saída continua `1` pelo primeiro erro. Confirmei esse ramo em memória. Um erro no pipe de envio durante o encerramento também chega a `falha` sem `method`, então esse caminho fica sem diagnóstico e sem atribuição de saída `1`. A ocorrência ponta a ponta fica [nao verificado]. [smoke_feriado_chromium.js:47](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/smoke_feriado_chromium.js:47) · [smoke_feriado_chromium.js:75](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/smoke_feriado_chromium.js:75) · [smoke_feriado_chromium.js:86](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/smoke_feriado_chromium.js:86) · [smoke_feriado_chromium.js:197](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/smoke_feriado_chromium.js:197)

**RED e mutante.** No DOM simulado, a c6 viola a primeira asserção do teste do sufixo pelo motivo certo. O RED concorrente libera a medição antes de responder ao comando concorrente e exige o motivo `Runtime.evaluate: erro interno do CDP`. A ordem vem da troca de comandos, sem atraso cronometrado. O RED de encerramento exige o diagnóstico tardio, mas sua saída `1` já é esperada pela falha de navegação. As execuções contra a c6 ficam [nao verificado]. Para o mutante nomeado da regex restaurada na c5, o anexo registra a morte na c5. Na c7, [nao verificado]. [test_smoke_feriado_chromium.py:84](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/test_smoke_feriado_chromium.py:84) · [test_smoke_feriado_chromium.py:167](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/test_smoke_feriado_chromium.py:167) · [test_smoke_feriado_chromium.py:175](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/test_smoke_feriado_chromium.py:175) · [smoke_feriado_chromium_controlado.js:238](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/smoke_feriado_chromium_controlado.js:238) · [smoke_feriado_chromium_controlado.js:299](/home/ronald/codex_ws/5f33ee64cd142d616423ad1bb883e3a4dcf4f645/app/core/tests/smoke_feriado_chromium_controlado.js:299) · `r.md:9`

## 03/12 07:58 · sessao b0618b8382e4 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: falta inteira de pouso, DIFF limpo 10/11/12, reversão com SHA e lista ao Fernando | proximo: `git worktree add --detach /home/ronald/wt-ramo2-pouso-8cca5719b 8cca5719b` | onde: `/home/ronald/saas-hasner` — [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1) · [recibo da inteira21:7865](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/inteira21/suite.log:7865)

## 1. Código da c20c

**Para o RED pedido e a remoção do (c), o código já está pronto.** A c20c entrega as batidas da borda ao motor com os dois juízos da virada e já removeu a função `_batidas_na_borda_do_feriado` e sua chamada. O RED põe **240 + 300 min em 20/11**, com vão de 4 h. A volta21 confirmou em memória que restaurar o filtro derruba o resultado para **240 min**. A lei já consta no `CORTES.md` da árvore de trabalho principal. [fechamento.py:390](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/fechamento.py:390) · [pouso.diff:1086](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/final/pouso.diff:1086) · [pouso.diff:1214](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/final/pouso.diff:1214) · [RED:712](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:712) · [volta21:5](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/volta21/r.md:5) · [CORTES.md:651](/home/ronald/saas-hasner/app/docs/CORTES.md:651)

**Há uma ressalva para a leitura literal da lei.** O motor usa `<= 6` e mantém exceções para cobertura e turnos distintos confirmados pelo juiz. O teste legado preserva herança a 6 h exatas. Se “menor que 6 h” for um limite exclusivo, ou se a lei também alcançar esses turnos já separados pelo juiz, esse comportamento ainda precisa ser julgado. O RED de 4 h fecha com a c20c. [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1) · [motor_calculo_v2.py:2595](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2595) · [motor_calculo_v2.py:2617](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2617) · [teste do limite:746](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:746)

## 2. Inteira e árvore de pouso [nao verificado]

A **`inteira21` ficou verde na c20c `4711b77fc`**, com 18.678 testes e `rc=0` às 00:57. A `inteira20` anterior tinha dois FAILs. **Falta uma inteira de `8cca5719b + 4711b77fc`**. O merge `44d25af20` usado no DIFF anterior tinha `a7c5db259` como base. [inteira21/suite.log:7865](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/inteira21/suite.log:7865) · [inteira20/suite.log:7905](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/inteira20/suite.log:7905) · [diff_frota2/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/r.rc:1)

**Merge limpo na checagem somente leitura.** Rodei `git merge-tree --trivial-merge "$(git merge-base 8cca5719b 4711b77fc)" 8cca5719b 4711b77fc`. Retornou `0`, com zero marcas de conflito. `git merge-file --object-id -p` também retornou `0` nos dois arquivos alterados de ambos os lados, `test_medida_turno_do_par.py` e `test_feriado_l097_c11.py`. O SHA da árvore de pouso ficou [nao verificado]. O `merge_tree.txt` gravado é da árvore anterior. [final/merge_tree.txt:1](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/final/merge_tree.txt:1) · [ver_final19:9](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/ver_final19/r.md:9)

## 3. DIFF de frota em par limpo

A sonda e o comparador **já cobrem 10, 11 e 12/2026**. O problema estava no `lanca.sh`: eram duas aquisições independentes, e um `--refazer` entrou entre elas. Use duas cópias com SHAs fixos e **uma trava exclusiva para o par inteiro**, depois que o ensaio da C7 soltar. A medida anterior gastou **cerca de 13 min com a trava na mão**, mais a espera. A liberação atual da C7 está [nao verificado]. [sonda:13](/home/ronald/saas-hasner/logs/sombra/diff_ramo2_frota.py:13) · [compara.py:9](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/compara.py:9) · [sombra_espera.jsonl:2976](/home/ronald/saas-hasner/logs/sombra_espera.jsonl:2976) · [diff_frota2/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/r.rc:1) · [RELATO.md:2](/home/ronald/saas-hasner/app/docs/RELATO.md:2)

Comandos para uma sessão com escrita autorizada. O primeiro bloco prepara as cópias e roda a inteira de pouso. O segundo substitui o lançamento antigo. [suite.sh:502](/home/ronald/saas-hasner/bin/suite.sh:502) · [sombra.sh:452](/home/ronald/saas-hasner/bin/sombra.sh:452) · [sombra_trava.sh:21](/home/ronald/saas-hasner/bin/sombra_trava.sh:21) [nao verificado]

```bash
cd /home/ronald/saas-hasner
antes=/home/ronald/wt-ramo2-main-8cca5719b
pouso=/home/ronald/wt-ramo2-pouso-8cca5719b

git worktree add --detach "$antes" 8cca5719b &&
git worktree add --detach "$pouso" 8cca5719b &&
git -C "$pouso" merge --no-commit --no-ff 4711b77fc &&
bash bin/suite.sh --dir "$pouso" --motivo 'pouso RAMO2-HERANCA-VAO'
```

```bash
D="$PWD/logs/RAMO2-HERANCA-VAO/diff_frota3"
mkdir -p "$D" "$antes/app"/{logs,media} "$pouso/app"/{logs,media} [nao verificado]

SOMBRA_ARVORE="$antes/app" SOMBRA_TRAVA_TIMEOUT=7200 \
  bash bin/sombra.sh --com-a-sombra RAMO2-HERANCA-VAO-par -- \
  bash -euo pipefail -c '
    carimbo=$(sha256sum .sombra_stamp)
    dia=$(TZ=America/Sao_Paulo date +%F)
    SOMBRA_ARVORE="$1/app" bash bin/sombra.sh --rodar diff_ramo2_frota.py ramo2_8cca_main >"$3/main.wrapper" 2>&1
    SOMBRA_ARVORE="$2/app" bash bin/sombra.sh --rodar diff_ramo2_frota.py ramo2_8cca_pouso >"$3/obra.wrapper" 2>&1
    test "$carimbo" = "$(sha256sum .sombra_stamp)"
    test "$dia" = "$(TZ=America/Sao_Paulo date +%F)"
    grep "^lavra_de_prod=OK " "$3/main.wrapper" | cmp - <(grep "^lavra_de_prod=OK " "$3/obra.wrapper")
  ' bash "$antes" "$pouso" "$D" [nao verificado]
```

No `compara.py`, mantenha o resumo e acrescente um CSV `competencia,colab_id,rubrica,antes,depois,delta`. O laço atual já calcula `depois − antes`, mas só imprime o delta agregado e o par `(antes, depois)` por ID. Emita uma linha para cada rubrica movida, preserve ausências e liste IDs exclusivos com `entrou` ou `saiu`. Exija **um único dump por competência por lado**, ano `2026`, banco `sombra` e campos compatíveis. Na sonda, acrescente `propagar_falha=True` e confira os IDs contra `universo_da_competencia` para impedir que apuração parcial passe por frota. Os dois `--rodar` importam a lavra, por isso o comando exige que as duas assinaturas coincidam. O CSV validado é a lista para o Fernando conferir contra o holerite do Domínio. [compara.py:2](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/compara.py:2) · [compara.py:16](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/compara.py:16) · [molde de conferência do universo:98](/home/ronald/saas-hasner/logs/sombra/herancadiff_antes.py:98) · [sombra.sh:487](/home/ronald/saas-hasner/bin/sombra.sh:487) · [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1)

## 4. Reversão e competência 11

**Para esta obra, vale a instrução “já paga”, recalcular pela L-113 e preservar o TXT.** Pagamento no Domínio e exportação vigente são fatos distintos. A FUJ encontrou zero exportações da 11 em 28/11, e a sonda de 02/12 ainda mostrou a empresa 2 sem TXT vigente. A situação atual por empresa está [nao verificado]. A guarda do código lista apenas 09/2026. [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1) · [RELATO.md:17355](/home/ronald/saas-hasner/app/docs/RELATO.md:17355) · [causa922/main.out:4](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/causa922/main.out:4) · [fechamento.py:37](/home/ronald/saas-hasner/app/ponto/services/fechamento.py:37)

- **Molde do arquivo.** A FUJ gravou `logs/FERIADO-UM-JUIZ/pouso/rev/reversao_antes_deploy_1135.out` por colaborador e campo, e comparou os hashes `PRE`/`POS` das exportadas. A S6 gravou JSON com os valores e o SHA-256 do arquivo. Para a RAMO2, use `logs/RAMO2-HERANCA-VAO/reversao/comp11_antes.out`, com a sonda `snap.py` adaptada para **todas** as empresas da 11 e a foto antes do merge. Grave o SHA ao lado e valide-o antes do apply. [FUJ/snap.py:5](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/pouso/rev/snap.py:5) · [FUJ/apply11.sh:10](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:10) · [S6/snap.py:49](/home/ronald/saas-hasner/logs/S6-INTERMITENTE-FERIADO-CURA-A/p1p2/snap.py:49)

```bash
R="$PWD/logs/RAMO2-HERANCA-VAO/reversao"
bash bin/sonda_leitura.sh "$R/snap.py" >"$R/comp11_antes.out" &&
grep -qx 'FIM-DA-SONDA' "$R/comp11_antes.out" &&
(cd "$R" && sha256sum comp11_antes.out >comp11_antes.sha256 &&
  sha256sum -c comp11_antes.sha256)
```

- **Porta de recálculo.** O precedente FUJ usou `docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 11 --ano 2026 --empresa "$e" --apply --motivo-exportada "RAMO2-LEI-A-0303-0755 — L-113"`, por empresa. Para reverter depois de um apply, o precedente foi restaurar a foto pela porta com aval, ou reverter o merge, fazer deploy e recalcular pela versão anterior. [FUJ/apply11.sh:6](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:6) · [RELATO.md:17358](/home/ronald/saas-hasner/app/docs/RELATO.md:17358)
- **Se houver exportação vigente.** Fora da guarda, segue pela porta genérica com DIFF publicado antes, trilha e aviso ao DP com pago e devido. Nesta obra o TXT vigente fica preservado por ordem expressa. Se a competência estiver na guarda, aplica-se a porta `REGEN-EM-EXPORTADA`, com aval e trilha próprios. Para aberta, o rito é foto anterior, hash das exportadas intacto e prova de frota depois. [dinheiro-e-exportacao/SKILL.md:20](/home/ronald/saas-hasner/.claude/skills/dinheiro-e-exportacao/SKILL.md:20) · [dinheiro-e-exportacao/SKILL.md:25](/home/ronald/saas-hasner/.claude/skills/dinheiro-e-exportacao/SKILL.md:25) · [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1)

## 5. B3 e a reprovação

**O `ver_final19` não armou o B3 mecânico.** Li o handback com o próprio parser em modo somente leitura. Ele reconheceu a obra e contou zero reprovações, pois a primeira linha diz `REPROVA:` e o parser exige `REPROVADO`. A obra está sem entrada no estado persistido consultado. O laudo continua sendo uma reprovação de **DESENHO**. [ver_final19:1](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/ver_final19/r.md:1) · [ver_final19:12](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/ver_final19/r.md:12) · [disjuntor.py:723](/home/ronald/saas-hasner/bin/disjuntor.py:723) · [disjuntor_estado.json:1](/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1)

A lei nova **responde ao escopo de 82 e 215** ao incluir o (c). O juízo confirmou no feriado **+7,1091 h de HE100** para 82 e **+1,0548 h de saída antecipada** para 215. Para **114, 278 e 468**, seguem os deltas de inconsistência **8→7, 1→0 e 5→3**. A sonda posterior mostrou que os três já tinham os turnos de 20/11 preservados no main. O nexo desses deltas com o escopo autorizado segue [nao verificado]. [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1) · [juizo18:26](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/juizo18/r.md:26) · [rubrica15/comparacao.txt:3](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/rubrica15/comparacao.txt:3) · [RELATO.md:67](/home/ronald/saas-hasner/app/docs/RELATO.md:67)

Se houver **B3 armado por DESENHO**, a soltura é `DESENHO RAMO2-HERANCA-VAO` no topo do `RELATO`, pelo Ronald. **`ERRO-BOBO` em novo opus final independente** só solta quando as reprovações registradas são todas `ACHADO`, e só para a árvore curada e aprovada. A lei das 07:55 respondeu ao PAREI sobre qual regra vence. Para o pouso seguem a inteira nova, a prova de frota, a reversão e a revisão final da árvore. [RELATO.md:1](/home/ronald/saas-hasner/app/docs/RELATO.md:1) · [paradas-e-avais/SKILL.md:20](/home/ronald/saas-hasner/.claude/skills/paradas-e-avais/SKILL.md:20) · [disjuntor.py:1481](/home/ronald/saas-hasner/bin/disjuntor.py:1481) · [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1)

## 03/12 07:58 · sessao 06c32917d16f · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

RESUMO: 1 divergência de autoridade nos 3 casos com botão + 1 caso histórico de pergunta passiva sem rota | proximo: cruzar a lavra do smoke com a tarefa atual e escrever os REDs por causa | onde: `app/folha/fora_da_folha.py:230`, `app/folha/portas_retencao.py:78`, `app/chamados/services/tarefa_do_dia.py:157`

A contraprova registrada é da J.A, empresa 2, competência 11/2026. Ela documenta os quatro sintomas. A lavra exata do smoke de 03/12 e os dois liberados estão [nao verificado]. `app/docs/RELATO.md:15610` · `app/docs/RELATO.md:17284` · `app/docs/RELATO.md:17286`

## 1. Onde nascem o balde e o botão

- **Balde.** O cartório lavra `CelulaDia.veredito` e os protestos. O retentor do export publica os dias que seguram. Para cada um, `fora_da_folha` lê `porta_da_tarefa(carga.tarefa(...))` e extrai o fio. `_grupo` agrega os fios **da pessoa na competência** e `montar_linhas` grava esse fio agregado na chave `dono`. Na abertura, `dono_da_linha` lê essa chave por `fio_da_linha` e aplica `DONO_DO_FIO`, com o corte temporal de `hoje`. O drawer mostra esse rótulo em “Depende de”. Assim, o botão pode ter data própria enquanto o balde exibido pertence à pessoa. `app/ponto/services/cartorio.py:1908` · `app/folha/export.py:1300` · `app/folha/fora_da_folha.py:79` · `app/folha/fora_da_folha.py:103` · `app/folha/fora_da_folha.py:230` · `app/folha/retrato_folha.py:1267` · `app/folha/retrato_folha.py:473` · `app/folha/retrato_folha.py:505` · `app/folha/retrato_folha.py:1137`
- **Botão.** A lista abre `colaboradores.views.painel_colaborador` com `mes` e `ano`. A view lê a mesma linha gravada e chama `portas_da_linha`. O template `_retrato_o_que_fazer.html` imprime `retrato_portas`. O ramo causal vem de `portas_da_retencao`, que renderiza `destinos_retencao` por motivo e data. Esses destinos são produzidos na lavra em paralelo ao fio, por `_destinos_publicados` e `PORTAS_POR_MOTIVO`. Nos dias sem destino causal, `portas_da_linha` também tem os ramos de ação publicada, fio e tipo. `app/templates/folha/_retrato_lista.html:60` · `app/colaboradores/views.py:1012` · `app/templates/folha/_retrato_o_que_fazer.html:66` · `app/folha/fora_da_folha.py:233` · `app/folha/portas_retencao.py:122` · `app/folha/portas_retencao.py:187` · `app/folha/retrato_folha.py:1025`
- **Leitor que não migrou pela LEI-AKITA 2/4.** É o ramo causal `portas_da_linha → portas_da_retencao → destinos_retencao`. A decisão paralela nasce em `_destinos_publicados`, na lavra. O ramo causal pode produzir um botão sem consumir uma rota com dono publicada pela tarefa. `DONO_DO_FIO` já cobre todos os fios gravados, inclusive `chamado → admin`. `CLAUDE.md:14` · `CLAUDE.md:19` · `app/folha/retrato_folha.py:214` · `app/folha/retrato_folha.py:230` · `app/folha/retrato_folha.py:1038` · `app/folha/portas_retencao.py:206`

## 2. Os três “Sem ação disponível” com botão

| Caso | Caminho que explica o par |
|---|---|
| **01/11 · col246 · Conferir chamado** | A contraprova registrou `espelho_cobranca_indevida`, chamado **36424** com verbo `cobrar`, `dono=ninguem` e `acoes=[]`. A tarefa exclui `cobrar` dos residuais que dão rota. `_alvos_cobranca` usa outra saída da mesma carga, `chamados_do_colab`, que inclui chamados com fio **individual** de colaborador mesmo quando a tarefa do **dia** fica sem rota. A lavra grava esse ID como destino do painel do chamado. A classe da causa é **ESTRUTURA**, E4B-SCA-25. `app/docs/RELATO.md:15617` · `app/docs/RELATO.md:16818` · `app/docs/RELATO.md:17284` · `app/chamados/services/tarefa_do_dia.py:739` · `app/chamados/services/tarefa_do_dia.py:816` · `app/folha/portas_retencao.py:17` · `app/chamados/views.py:347` |
| **10/11 · col327 · Conferir ausência** | `espelho_indefinida` com `PARCIAL_SEM_PERIODO`. `_alvos_indefinida` lê o protesto publicado pelo retentor e grava o destino **colaborador + data**. O botão abre a lista de ausências filtrada naquele dia. A lavra histórica tinha `dono=ninguem` e `acoes=[]`. É uma pendência de **CADASTRO** com ação do DP sobre o período da ausência. `app/docs/RELATO.md:17281` · `app/docs/RELATO.md:17284` · `app/ponto/supra_juiz.py:393` · `app/folha/portas_retencao.py:33` · `app/folha/portas_retencao.py:162` · `app/ponto/views.py:2218` |
| **25/10 · col476 · Plano de Folgas** | `espelho_indefinida` por `PREVISTO_COM_DIA_INDEFINIDO`. `_alvos_indefinida` lê a célula, o vínculo do dia e o ciclo pelo DNA ou tipo de escala. Com vínculo e ciclo `12x36`, `24x48` ou `6x1`, publica o Plano por **empresa + mês civil do dia**. A contraprova registra o botão com `sem_acao_disponivel`. O teste do literal reproduz os dois na mesma linha e espera **10/2026** no link. A correção da folga é **CADASTRO**. `app/docs/RELATO.md:17286` · `app/folha/portas_retencao.py:40` · `app/folha/portas_retencao.py:168` · `app/folha/tests/test_raiz_disputa_col476.py:31` · `app/folha/tests/test_raiz_disputa_col476.py:135` |

**Uma classe de divergência no Retrato, três caminhos de origem.** A cobrança usa um chamado da fila, a ausência usa o protesto publicado e a folga usa a subcausa de escala. Em todos, o botão vem de um destino causal que ficou fora do fio agregado. `app/folha/fora_da_folha.py:230` · `app/folha/portas_retencao.py:17` · `app/folha/portas_retencao.py:37`

## 3. O 31/10 com “Sem leitura”

A contraprova do **col265** tinha a célula **135811** lavrada, com `espelho_cobrado`. A pergunta **52184** estava viva no C6 e a tarefa devolveu `passivo_sem_linha`. Esse ramo sinaliza desconhecimento. Sem ação alcançável, a tarefa publica `rota=None` e `nao_sei=True`. `fora_da_folha` lê `nao_sei`, o grupo vira E e o Retrato mostra “Sem leitura (sistema)”. A célula existe. A leitura que faltou foi a da ação alcançável no fio da pergunta. Quando a tarefa conhece o dia e conclui que ele está sem porta, o fio é `nada`, que o Retrato grava como `ninguem`. `app/docs/RELATO.md:15616` · `app/docs/RELATO.md:17286` · `app/chamados/services/tarefa_do_dia.py:157` · `app/chamados/services/tarefa_do_dia.py:350` · `app/chamados/services/tarefa_do_dia.py:816` · `app/folha/fora_da_folha.py:95` · `app/folha/fora_da_folha.py:121` · `app/folha/retrato_folha.py:216` · `app/folha/retrato_folha.py:230`

- **Porta da pergunta.** O chamado **36213** já aparecia com `cobrar`, que por si só não publica rota. A árvore lida já tem a porta **Validar no fio** para o passivo elegível. A tarefa lê a pergunta viva, a resposta legível, a âncora alcançável no modal e a trilha do ato, e publica `admin/validar` quando cabível. O `RELATO` registra que essa obra foi ao ar. Se a sonda devolver `admin/validar` agora e o retrato ainda tiver `nao_sei`, a divergência é entre a lavra e a leitura atual. Se a tarefa ainda devolver `passivo_sem_linha`, o bloqueio continua na origem da pergunta. Qual ramo vale no smoke de 03/12 está [nao verificado]. `app/docs/RELATO.md:15616` · `app/docs/RELATO.md:17636` · `app/chamados/services/tarefa_do_dia.py:157` · `app/chamados/services/tarefa_do_dia.py:462` · `app/chamados/tests/test_raiz_disputa_col265.py:136`
- **Porta do dia.** `espelho_cobrado` tem destino de calendário quando a tarefa publica o dia do turno junto com `resolver_dia`. A oferta normal exige dia anterior à competência corrente, status elegível e ausência de pergunta viva **com resposta**. A contraprova registrou a pergunta como impedimento. “Justificado” fica dentro de “Resolver dia” e usa o tipo de ausência escolhido pelo admin. O ramo de `espelho_cobrado` não publica um botão próprio de ausência, abono ou Plano de Folgas. `app/folha/portas_retencao.py:13` · `app/folha/portas_retencao.py:95` · `app/chamados/services/tarefa_do_dia.py:873` · `app/colaboradores/services/calendario.py:94` · `app/colaboradores/services/calendario.py:117` · `app/colaboradores/services/calendario.py:494` · `app/docs/RELATO.md:15616` · `app/templates/ponto/partials/_veredito_dia.html:23` · `app/ponto/services/veredito_celula.py:336`

## 4. Cura na origem e REDs

**Desenho proposto.** A tarefa do dia publica **um registro por dia com fio, dono da ação e destino autorizado**, alimentado pelo motivo e pelos fatos que o cartório e o retentor já publicam. O escritor da célula fornece o alvo que sustentou a causa quando hoje só grava o código ou a contagem. `fora_da_folha` agrega esses mesmos registros pela `_grupo`. O lavrador grava os registros diários e o fio agregado. O Retrato aplica `DONO_DO_FIO` ao fio agregado e renderiza os destinos dos registros diários. Assim, mudar um destino exige mudar a publicação na origem, e clicar em uma rota só vira ação do dia quando a tarefa a publicou com dono. `app/ponto/services/cartorio.py:1498` · `app/ponto/services/cartorio.py:1908` · `app/chamados/services/tarefa_do_dia.py:778` · `app/folha/fora_da_folha.py:103` · `app/folha/fora_da_folha.py:230` · `app/folha/retrato_folha.py:1263` · `app/folha/portas_retencao.py:187`

- **Arquivos a tocar.** `app/chamados/services/tarefa_do_dia.py` para a publicação única, `app/folha/fora_da_folha.py` para agregar e expor essa publicação também em `o_que_segura`, `app/folha/retrato_folha.py` para gravar e ler, e `app/folha/portas_retencao.py` para traduzir os destinos publicados em links. Onde faltar lastro ou subcausa lavrada, o ajuste pertence a `app/ponto/services/cartorio.py` e à porta existente `app/ponto/portas/celula.py`. Na cobrança indevida confirmada como erro de reconciliação, a cura da causa pertence a `app/chamados/reconciliador.py`, junto com a guarda que hoje lê a célula acusadora. Para ausência e folga, a correção do dado continua sendo o ato do DP pela porta existente. `app/chamados/services/tarefa_do_dia.py:863` · `app/folha/fora_da_folha.py:282` · `app/folha/retrato_folha.py:1230` · `app/folha/portas_retencao.py:148` · `app/escala/models.py:1832` · `app/chamados/reconciliador.py:1158` · `app/docs/RELATO.md:16818` · `app/docs/LEIS.md:122`
- **Quem mais lê.** Lista, barra, Raio-X e PDF do Retrato compartilham o recorte. As pílulas contam pelo mesmo `recortar` que produz a lista. O vigia de retido calado lê o balde da pessoa e `dias_sem_leitura` separadamente. O vigia do fio e a pauta dos discordantes também consomem a tarefa. O TXT e o PDF de retidos do export leem `classificar_export` e o retentor da célula. A presença de um destino no Retrato não deve virar critério de liberação do TXT. Para retratos antigos, a verificação de aceite deve incluir nova lavra e a leitura do legado. `app/folha/views_retrato.py:194` · `app/folha/views_retrato.py:394` · `app/folha/views_retrato.py:415` · `app/folha/views_retrato.py:520` · `app/folha/retrato_folha.py:853` · `app/folha/vigia_retido_calado.py:76` · `app/chamados/services/vigia_fio.py:524` · `app/ponto/services/pautas_dos_discordantes.py:51` · `app/folha/export.py:819` · `app/folha/views.py:867` · `app/folha/models.py:315`

| RED a escrever | O que precisa morder |
|---|---|
| **Chamado** | Com dois chamados no mesmo dia, só o que sustentou a causa pode ser o destino. Um `cobrar` residual sozinho não dá dono ao dia. Se a reconciliação corrigir a causa, balde e botão somem após a nova lavra. `app/ponto/services/cartorio.py:1501` · `app/folha/portas_retencao.py:17` · `app/chamados/services/tarefa_do_dia.py:816` · `app/folha/export.py:1421` |
| **Ausência parcial** | `PARCIAL_SEM_PERIODO` publica destino com dono de ação do DP, e lista e drawer concordam. Uma ausência incidental ou uma mudança lateral na cobertura não troca o destino do protesto lavrado. `app/folha/portas_retencao.py:33` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:174` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:347` |
| **Folga indefinida** | O dia do literal publica Plano com dono de ação e endereço da empresa em outubro. Falta de vínculo vai ao vínculo e ciclo fora do Plano segue a porta de agenda já prevista. Após lançar a folga pela porta existente, a relavra retira a causa e o par balde/botão. O teste atual em `:140` cristaliza justamente o par que precisa mudar. `app/folha/portas_retencao.py:37` · `app/folha/tests/test_raiz_disputa_col476.py:135` · `app/folha/tests/test_raiz_disputa_col476.py:196` |
| **Passivo e linha mista** | Passivo sem âncora elegível conserva `nao_sei` sem botão. Com âncora elegível, publica `admin/validar` e o botão vem dessa publicação. Numa linha mista, o destino de um dia não cobre a falta de leitura de outro. Conferir o mesmo balde na lista, no drawer, no PDF e no número da pílula. `app/chamados/tests/test_raiz_disputa_col265.py:145` · `app/chamados/tests/test_raiz_disputa_col265.py:150` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:259` · `app/folha/views_retrato.py:415` |

## 5. Sonda Django de leitura

Cole numa sessão Django de produção já aberta no schema `juliani` com a role `leitor` em modo somente leitura. Fixei empresa **2** e competência **11/2026** pela contraprova. A sonda compara a foto gravada com a tarefa atual e usa o leitor real dos botões sem abrir os endereços. O calendário usa `NAO_PERGUNTADO` para pular a apuração de dias em aberto, mantendo a leitura de status e da pergunta viva para “Resolver dia”. A sonda não mede uma eventual falha da apuração que foi pulada. A execução em prod está [nao verificado]. `bin/sonda_leitura.sh:38` · `bin/sonda_leitura.sh:140` · `bin/sonda_leitura.sh:239` · `app/docs/RELATO.md:15610` · `app/folha/retrato_folha.py:1025` · `app/colaboradores/services/calendario.py:180` · `app/colaboradores/services/calendario.py:490` · `app/colaboradores/services/calendario.py:600` · `app/colaboradores/services/calendario.py:817`

```python
from datetime import date
from functools import partial
from unittest.mock import patch

from django.db import connection
from django.utils import timezone

from chamados.services.tarefa_do_dia import porta_da_tarefa
from colaboradores.models import Colaborador
from colaboradores.services import calendario
from folha import fora_da_folha as ff, retrato_folha as rf
from folha.export import motivos_retencao_celula
from folha.models import RetratoFolha
from folha.portas_retencao import _acao_publicada, _destinos_publicados
from ponto.janelas import janela_fechamento

EMPRESA, MES, ANO = 2, 11, 2026
ALVOS = (
    (("Guilherme", "Mendon"), None),
    (("Victor", "Armstrong"), None),
    (("Maria", "Izidinha"), date(ANO, 11, 1)),
    (("Elissandra",), date(ANO, 11, 10)),
    (("Kaique",), date(ANO, 10, 25)),
    (("Aparecida", "Dutra"), date(ANO, 10, 31)),
)


def somente_select(execute, sql, params, many, context):
    primeira = sql.lstrip().split(None, 1)
    if many or not primeira or primeira[0].upper() != "SELECT":
        raise RuntimeError("SQL fora do escopo da sonda")
    return execute(sql, params, many, context)


calendario_sem_motor = partial(
    calendario.contexto_calendario, datas_em_aberto=calendario.NAO_PERGUNTADO
)
with connection.execute_wrapper(somente_select), patch.object(
    calendario, "contexto_calendario", calendario_sem_motor
):
    with connection.cursor() as cursor:
        cursor.execute(
            "SELECT current_database(), current_user, current_schema(), "
            "current_setting('transaction_read_only')"
        )
        if cursor.fetchone() != ("saas_hasner", "leitor", "juliani", "on"):
            raise RuntimeError(
                "Use a sessão de produção juliani com a role leitor em modo read-only"
            )

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    casos = []
    for posicao, (termos, dia) in enumerate(ALVOS, 1):
        qs = Colaborador.objects.filter(empresa_id=EMPRESA)
        for termo in termos:
            qs = qs.filter(nome__icontains=termo)
        ids = list(qs.order_by("pk").values_list("pk", flat=True))
        if len(ids) != 1:
            print("busca_inconclusiva", posicao, ids)
            continue
        cid = ids[0]
        print(cid)
        if dia is not None:
            casos.append((cid, dia))

    if casos:
        retrato = RetratoFolha.objects.filter(empresa_id=EMPRESA, mes=MES, ano=ANO).first()
        colabs = Colaborador.objects.select_related("empresa").in_bulk(cid for cid, _ in casos)
        empresa = next(iter(colabs.values())).empresa
        carga = ff._carga(colabs.values(), *janela_fechamento(MES, ANO, empresa), agora)

        for cid, dia in casos:
            colab, data_iso = colabs[cid], dia.isoformat()
            tarefa = carga.tarefa(colab, dia)
            porta = porta_da_tarefa(tarefa)
            fio = ff._fio_da_porta(porta)
            _, retidos = motivos_retencao_celula(colab, dia, dia, hoje=hoje, com_dias=True)
            retido = next(iter(retidos), None)
            projecao = {
                "status": "fora", "motivo": "furo_espelho", "datas": [data_iso],
                "dono": rf.FIO_DA_LETRA[ff._grupo([fio])],
            }
            linha = rf.linha_do_colab(retrato, cid)
            foto = linha or {}
            botoes = rf.portas_da_linha(foto)
            print({
                "id": cid, "dia": data_iso,
                "retrato": getattr(retrato, "pk", None),
                "lavrado_em": getattr(retrato, "lavrado_em", None),
                "status_foto": foto.get("status"), "fio_gravado_linha": foto.get("dono"),
                "acoes_gravadas_linha": foto.get("acoes"),
                "balde_tela": rf.dono_da_linha(linha, hoje=hoje) if linha else None,
                "dia_na_foto": data_iso in (foto.get("datas") or ()),
                "marcas_da_foto": {
                    k: data_iso in foto[k] if k in foto else None
                    for k in ("dias_sem_leitura", "dias_sem_porta")
                },
                "destinos_gravados_dia": [
                    d for d in foto.get("destinos_retencao") or () if d["data"] == data_iso
                ],
                "botoes_dia": [p for p in botoes if p.get("data") == data_iso],
                "botoes_sem_data": [p for p in botoes if not p.get("data")],
                "celula_id": tarefa["celula_id"], "retencao_agora": retido,
                "fio_dia": fio, "dono_projetado_dia": projecao["dono"],
                "balde_se_reter": rf.dono_da_linha(projecao, hoje=hoje) if retido else None,
                "porta_tarefa": porta, "razao_tarefa": tarefa["razao"],
                "instancias": [(i["pergunta_id"], i["razao"]) for i in tarefa["instancias"]],
                "verbos": tarefa["verbos"], "chamados_do_colab": tarefa["chamados_do_colab"],
                "destinos_causa_agora": (
                    _destinos_publicados(colab, retido, carga, _acao_publicada(porta))
                    if retido else []
                ),
            })
```

_9809 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
