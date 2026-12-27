# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 02:35** · publicado em **27/12/2026 02:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 02:35 · sessao 755ab320d0e5 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_resolver_lista.py:65

## Entrega do lote 3

Construção entregue para as decisões 3.1 a 3.7 e para o coordenador de navegação D1 (`app/templates/chamados/partials/_js_resolver.html:100`).

**Achado T-1:** falta ao contexto um indicador de que o período foi aplicado automaticamente. A view entrega `periodo_abertura` mesmo quando recebeu datas explícitas. O molde distingue os endereços ordinários pelo parâmetro recebido e conserva a origem da abertura durante a navegação. Quando uma data inválida é descartada pelo servidor, o contexto não permite distinguir essa situação com precisão. Campo proposto: `periodo_aplicado_automaticamente`. Sítio: `app/chamados/views_resolver.py:67,283`.

## Decisões e REDs

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| 3.1 | Caixa com rolagem própria e cabeçalho fixo. `app/templates/chamados/resolver.html:47` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.2 / T-2 | Onze colunas, na ordem autorizada, e Chegou e viu em Cobrar. `app/templates/chamados/resolver.html:49` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| 3.3 / T-4 | Período, ver todos, Limpar e histórico do navegador. `app/templates/chamados/resolver.html:17,41`; `app/templates/chamados/partials/_js_resolver.html:156` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.4 / T-6 | Coordenador único de fotografia, indicador e controles desabilitáveis. `app/templates/chamados/partials/_js_resolver.html:23,100` | `app/core/tests/test_smoke_resolver_lista.py:160,218,435` |
| 3.5 | Validação da data completa pelo campo, dentro do intervalo aceito pelo servidor. `app/templates/chamados/resolver.html:18`; `app/templates/chamados/partials/_js_resolver.html:182` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.6 / T-7 | Dados completos do primeiro sobrevivente, inclusive cadastro, resposta, folha, idade e aparelho. `app/templates/chamados/partials/_resolver_pessoa.html:7`; `app/templates/chamados/partials/_js_resolver.html:345` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| 3.7 / T-3 | Número separado do texto da medição de HE e criação de novas pílulas na releitura. `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:369` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| T-5 | Busca automática e atualização manual pelo endereço efetivo, com marco assinado. `app/templates/chamados/partials/_js_resolver.html:123` | `app/core/tests/test_smoke_resolver_lista.py:345` |
| D3 | Soma das linhas em páginas sucessivas, incluindo Outros casos. | `app/core/tests/test_smoke_resolver_lista.py:65` |

A largura `hx-view-full` já estava presente nas duas telas da BASE, conforme a emenda do corte LARGURA-CHEIA-VAI-JA. `app/templates/chamados/resolver.html:6`; `app/templates/core/painel_campo.html:6`; `app/docs/CORTES.md:2445,2448`.

A invalidação da abertura pendente reutiliza `fecharDrawer`, que já incrementava `numeroAberturaDrawer`. `app/templates/core/_drawer_generico.html:13,91`.

## Corridas D1

| RED | Prova |
|---|---|
| D1-A | Troca de lado enquanto a atualização manual está retida. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-B | Troca de motivo no mesmo lado enquanto a fotografia automática está retida. `app/core/tests/test_smoke_resolver_lista.py:160` |
| D1-C | POST gravado com resposta retida, navegação aguardando conclusão. `app/core/tests/test_smoke_resolver_lista.py:218` |
| D1-D | Troca de plantão com resposta interrompida no socket e filtro solicitado durante o XHR. `app/core/tests/test_smoke_resolver_lista.py:435` |
| D1-E | Tentativa de submissão e navegação concorrentes durante GET explícito. `app/core/tests/test_smoke_resolver_lista.py:160` |
| D1-F | Abertura atrasada da pessoa aposentada pela troca de recorte. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-G | Erro de releitura antiga entregue depois da instalação de novo recorte. `app/core/tests/test_smoke_resolver_lista.py:218` |
| D1-H | Falha explícita preservando aviso, endereço, fotografia e gaveta. `app/core/tests/test_smoke_resolver_lista.py:160,345` |
| D1-I | Folga coletiva em segunda página de ver todos, atualização manual pelo marco corrente. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-J | Prova existente da segunda decisão durante busca coletiva, adaptada ao endereço efetivo. `app/core/tests/test_smoke_resolver_portas.py:535` |
| D1-K | Prova existente do fim recalculado, complementada pelo clique no próximo marco da gaveta. `app/core/tests/test_smoke_resolver_portas.py:502`; `app/core/tests/test_smoke_resolver_lista.py:65,345` |

A corrida D1-B foi instrumentada com Motivo. Período, página e busca têm provas próprias de troca e trava. A repetição da corrida com cada um desses controles permanece [nao verificado].

## Motivos de RED na BASE

Queda esperada pela leitura do contraste com a BASE. Execução [nao verificado].

- **65:** tabela com seis colunas, navegação de documento e ausência de caixa limitada.
- **160:** pílula executava navegação nativa e não havia identidade da navegação explícita.
- **218:** navegação não aguardava a conclusão do POST.
- **255:** faltavam as células novas, a atualização completa e a apresentação textual da medição.
- **345:** atualização manual sem preservação do marco efetivo e navegação nativa.
- **435:** mudança do filtro durante XHR não aguardava a resposta da troca.

Todos em `app/core/tests/test_smoke_resolver_lista.py`, nas linhas indicadas. D1-J e a parte automática de D1-K já possuíam as provas na BASE, conforme `app/core/tests/test_smoke_resolver_portas.py:502,535`.

## Mutantes para o Code plantar

Os trechos de origem abaixo pertencem aos arquivos entregues. Morte efetiva dos mutantes [nao verificado].

| Regra | Antes → depois |
|---|---|
| 3.1 — rolagem | `max-height:65vh;max-width:100%;` → `max-width:100%;`. `app/templates/chamados/resolver.html:47` |
| 3.1 — cabeçalho | `position:sticky;top:0;z-index:1;` → `position:static;`. `app/templates/chamados/resolver.html:49` |
| 3.2 — frase | `{{ c.frase }}` → `{{ c.resposta }}`. `app/templates/chamados/resolver.html:65` |
| 3.2 — Resposta | `{{ c.resposta_lista }}` → `{{ c.resposta }}`. `app/templates/chamados/resolver.html:66` |
| 3.3 — marca | `<input type="hidden" name="ver_todos" value="{{ filtros.ver_todos }}">` → linha removida. `app/templates/chamados/resolver.html:17` |
| 3.4 — feedback | `indicador.hidden = !ativo;` → `indicador.hidden = true;`. `app/templates/chamados/partials/_js_resolver.html:28` |
| 3.4 — trava | `controle.disabled = true;` → `controle.disabled = false;`. `app/templates/chamados/partials/_js_resolver.html:41` |
| 3.4 — links | `link.inert = ativo;` → `link.inert = false;`. `app/templates/chamados/partials/_js_resolver.html:49` |
| 3.5 — data | `if (navegando || !form.checkValidity()) return;` → `if (navegando) return;`. `app/templates/chamados/partials/_js_resolver.html:183` |
| 3.6 — recuperação | `tela.querySelector('[data-filtro-resolver]').reset();` → linha removida. `app/templates/chamados/partials/_js_resolver.html:167` |
| 3.7 — sobrevivente | `data-primeiro-resposta="{{ primeiro.resposta_lista }}"` → `data-primeiro-resposta="{{ primeiro.resposta }}"`. `app/templates/chamados/partials/_resolver_pessoa.html:8` |
| 3.7 — dica | `dica.title = 'Aberto em ' + dados.primeiroAbertura;` → linha removida. `app/templates/chamados/partials/_js_resolver.html:405` |
| 3.8 — texto de HE | `{{ it.numero_texto\|default:it.numero }}` → `{{ it.numero }}` no ramo optativo. `app/templates/core/_barra_gestao.html:67` |
| 3.8 — delta | `pilula.dataset.numero = atual;` → `pilula.dataset.numero = Number(numero.textContent) + delta;`. `app/templates/chamados/partials/_js_resolver.html:376` |
| 3.9 — marco | `const link = pagina.cloneNode();` → `const link = document.createElement('a'); link.href = tela.dataset.urlInicio;`. `app/templates/chamados/partials/_js_resolver.html:337` |
| D1-A/B | `const vigente = () => geracao === geracaoBusca;` → `const vigente = () => true;`. `app/templates/chamados/partials/_js_resolver.html:105` |
| D1-C/D | `if (explicita) while (gravando.size) await new Promise(resolve => liberarBusca.add(resolve));` → linha removida. `app/templates/chamados/partials/_js_resolver.html:120` |
| D1-E | `if (navegando \|\| !secao?.isConnected \|\| (confirmado && (!form.isConnected \|\| !gavetaVisivel(secao)))) return;` → retirar `navegando \|\|`. `app/templates/chamados/partials/_js_resolver.html:568` |
| D1-F | `fecharDrawer();  // também aposenta a abertura pendente` → linha removida. `app/templates/chamados/partials/_js_resolver.html:154` |
| D1-G | `if (recorteLido !== recorte) return;` → linha removida no tratamento de falha. `app/templates/chamados/partials/_js_resolver.html:450` |
| D1-H | `tela.querySelector('[data-filtro-resolver]').reset();` → linha removida. `app/templates/chamados/partials/_js_resolver.html:167` |
| D1-I | `destino \|\| tela.dataset.urlAtual` → `destino \|\| tela.dataset.urlInicio`. `app/templates/chamados/partials/_js_resolver.html:123` |
| D1-J | `if (versao !== revisao) continue;` → linha removida. `app/templates/chamados/partials/_js_resolver.html:143` |
| D1-K | `if (fim) preencherFim(fim);` → linha removida. `app/templates/chamados/partials/_js_resolver.html:92` |

## Testes antigos alterados [nao verificado]

- `app/core/tests/test_smoke_resolver.py:27` — substituição da captura do submit nativo pela observação das portas reais; em `:302`, ampliação da conferência da linha de HE.
- `app/core/tests/test_smoke_resolver_portas.py:92,122,407,455,502,535,584,956` — instrumento preparado para o endereço efetivo, contador numérico e navegação no mesmo documento.
- `app/core/tests/test_smoke_painel_campo.py:45,82` — conferência da largura e ausência de rolagem lateral.
- `app/chamados/tests/test_resolver_decide.py:383,394,514` — abertura das exceções sem dia em ver todos.
- `app/chamados/tests/test_resolver_atos.py:63,84,199` — mesmo ajuste nas exceções sem dia.
- `app/chamados/tests/test_resolver_lista_autoridades.py:84,199,204` — abertura dessas exceções em ver todos, pela função `comparar`.

## Verificação entregue

- Seis testes novos, com **12 aberturas de navegador previstas**, pelas duas cascas. `app/core/tests/test_smoke_resolver_lista.py:65,160,218,255,345,435`; `app/core/tests/test_smoke_resolver_portas.py:92`.
- AST dos sete arquivos Python alterados e sintaxe V8 do JavaScript de produção e das sondas novas conferidas. `app/templates/chamados/partials/_js_resolver.html:4`; `app/core/tests/test_smoke_resolver_lista.py:21`.
- RED executado, morte dos mutantes, renderização byte a byte dos demais usuários da barra e suíte inteira [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver.html:100, testemunha=app/chamados/views_resolver.py:277 + primeiro enriquecido em :306, RED=app/core/tests/test_smoke_resolver_lista.py:65, quem-mais-le=lista + gaveta + barra compartilhada, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

## 27/12 02:26 · sessao 272637039199 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e verificador decidir sobre o selo fora da fatia | onde: app/core/tests/test_smoke_feriado_encerramento.py:137

**Achado:** esse selo compara o resultado integral com `{'pronto': True, 'motivo': None}`. Os dois campos exigidos por C-2 e C-4 alteram essa igualdade. O selo está fora dos ARQUIVOS autorizados. A queda é prevista pela leitura, sem execução. `app/core/tests/smoke_feriado_chromium.js:56`

### Decisões construídas

- **C-1:** coleta de console, exceções e erros de Log pelo CDP. `app/core/tests/smoke_feriado_chromium.js:185` — E1, E2, E3 e E4.
- **C-2:** ambos os leitores consomem `errosConsole` do resultado. `app/core/tests/test_smoke_chromium.py:149`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:570` — E1 e E6.
- **C-3:** formatação com origem, argumentos e localização disponível. `app/core/tests/smoke_feriado_chromium.js:88` — E1 e E2.
- **C-4:** classificação por origem de rede, URL e código de falha. `app/core/tests/smoke_feriado_chromium.js:102` — E4, E6 e R11.
- **C-5:** acumulação durante toda a sessão, preservando ocorrências repetidas. `app/core/tests/smoke_feriado_chromium.js:36`, `:176` — R6, R9 e R11.
- **C-6:** a sonda do feriado registra o motivo. A asserção consome a lista do protocolo uma única vez. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:43`, `:579` — E6.
- **C-7:** R6 e R9 recebem eventos CDP do dublê. `app/core/tests/test_smoke_veredito_encerra.py:39`, `:92`, `:98`.

### Canais do protocolo

A conferência documental ficou pendente devido à proibição de rede. A documentação CDP não foi localizada na cópia.

| Canal | Contrato implementado | Referência para conferência |
|---|---|---|
| `Runtime.consoleAPICalled` | Chamadas da API console com seus argumentos | [Runtime.consoleAPICalled](https://chromedevtools.github.io/devtools-protocol/tot/Runtime/#event-consoleAPICalled) |
| `Runtime.exceptionThrown` | Exceções JavaScript, incluindo rejeições de promessas | [Runtime.exceptionThrown](https://chromedevtools.github.io/devtools-protocol/tot/Runtime/#event-exceptionThrown) |
| `Log.entryAdded` | Entradas de log do navegador, incluindo falhas de recursos | [Log.entryAdded](https://chromedevtools.github.io/devtools-protocol/tot/Log/#event-entryAdded) |

A ausência de duplicação entre esses canais permanece **[nao verificado]** no navegador real.

### RED esperado na BASE

| RED | Motivo previsto | Selo |
|---|---|---|
| E1 | Lista vazia, apesar do `console.error` | `test_smoke_chromium.py:242` |
| E2 | Lista vazia, apesar das duas exceções | `test_smoke_chromium.py:248` |
| E3 | Controle negativo integrado ao RED de E1–E4 | `test_smoke_chromium.py:254` |
| E4 | Ausência do erro local e do campo de recursos bloqueados | `test_smoke_chromium.py:256` |
| E5 | O filtro antigo não consome os eventos CDP do dublê | `test_smoke_veredito_encerra.py:206`, `:217`, `:234` |
| E6 | `_mede` não devolve o erro registrado pela página | `test_smoke_clique_feriado_vira_trabalho.py:615` |

Execução dos REDs **[nao verificado]**.

### Mutantes para o Code

**C-1 — apagar a captura de `console.error`.** `smoke_feriado_chromium.js:185`

```diff
-  if (method === 'Runtime.consoleAPICalled' && ['error', 'assert'].includes(params.type)) {
+  if (method === 'Runtime.consoleAPICalled' && params.type === 'assert') {
```

Mutantes adicionais independentes, nas linhas 189 e 294.

```diff
-  if (method === 'Runtime.exceptionThrown') {
+  if (false) {
```

```diff
-  await comando('Log.enable', {}, sessionId);
+  // Log desativado pelo mutante.
```

**C-1/E3 — aceitar mensagens informativas.** `smoke_feriado_chromium.js:185`

```diff
-  if (method === 'Runtime.consoleAPICalled' && ['error', 'assert'].includes(params.type)) {
+  if (method === 'Runtime.consoleAPICalled') {
```

**C-2 — restaurar a leitura antiga.** `test_smoke_chromium.py:149`

```diff
-    return resultado['veredito'], resultado['errosConsole']
+    return resultado['veredito'], [l for l in p.stderr.splitlines() if ':ERROR:CONSOLE' in l]
```

**C-3 — perder os argumentos seguintes.** `smoke_feriado_chromium.js:186`

```diff
-    errosConsole.push(linhaErro('console', params.args.map(argumentoConsole).join(' '), [nao verificado]
+    errosConsole.push(linhaErro('console', argumentoConsole(params.args[0]), [nao verificado]
```

**C-4 — perder a separação dos recursos bloqueados.** `smoke_feriado_chromium.js:196`

```diff
-    const destino = recursoBloqueado(entry) ? recursosBloqueados : errosConsole;
+    const destino = errosConsole;
```

**C-5 — descartar eventos durante a observação.** `smoke_feriado_chromium.js:176`

```diff
-    if (method && sessionId === sessao) recebeEvento(method, params);
+    if (method && sessionId === sessao && !assentando) recebeEvento(method, params);
```

**C-5 — apagar ocorrências do documento anterior.** `smoke_feriado_chromium.js:208`

```diff
   if (method === 'Page.frameNavigated' && !params.frame.parentId) {
+    errosConsole.length = 0;
```

**C-5 — deduplicar ocorrências legítimas.** `smoke_feriado_chromium.js:56`

```diff
-  veredito = {...veredito, errosConsole, recursosBloqueados};
+  veredito = {...veredito, errosConsole: [...new Set(errosConsole)], recursosBloqueados};
```

**C-6 — voltar a contar a lista duas vezes.** `test_smoke_clique_feriado_vira_trabalho.py:579`

```diff
-        self.assertEqual(erros, [], 'Erro de console durante o smoke')
+        self.assertEqual([*erros, *medidas['errosConsole']], [], 'Erro de console durante o smoke')
```

**C-7 — devolver o erro tardio ao stderr.** `test_smoke_veredito_encerra.py:92`

```diff
-        setTimeout(() => erroConsole(inicial.executionContextId, 'erro depois do veredito', 'file:///pagina.html'), 1000);
+        setTimeout(() => fs.writeSync(2, '[DUBLE:ERROR:CONSOLE] erro depois do veredito\n'), 1000);
```

### Entrega

Duas novas aberturas reais previstas pelos testes, uma compartilhada por E1–E4 e outra por E6. `test_smoke_chromium.py:215`, `test_smoke_clique_feriado_vira_trabalho.py:615` [nao verificado]

Os cinco arquivos autorizados foram editados. Validação estática Python e `git diff --check` concluídos. Sintaxe JavaScript, suite e mutantes **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=CDP (`app/core/tests/smoke_feriado_chromium.js:182`), testemunha=resultado do driver (`:56`), RED=E1–E6 e R11, quem-mais-le=abre_por_veredito e _mede, juizes novos=0, padrao=n/a (instrumento).

## 27/12 02:23 · sessao 336e6e7673c4 · PECA-E-PISTA-1312-2100 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 29befa30ca25cbf9b58ac0a028cf0c37cca833aa | proximo: suite inteira e bateria de selos de host | onde: CLAUDE.md:150-154

Os seis arquivos conferem com os hashes de conteúdo do diff x_4. O commit e a base Git são [nao verificado], pois a cópia não contém `.git`. [nao verificado]

## 1. Fidelidade das quatro regras

| Regra | Laudo | Onde mora |
|---|---|---|
| Peça padrão | Conforme. O item (7) preserva o alcance e a obrigação de adotar a peça existente. | `CLAUDE.md:288-289` |
| Inteira de pre-opus | Conforme. Preserva a condição de pista cheia e exige os dois verdes da mesma volta. | `.claude/skills/suite-e-pistas/SKILL.md:28` |
| Fila livre | Conforme, incluindo as precedências e reservas aprovadas em x_3. | `.claude/skills/fila-e-dossie/SKILL.md:30` |
| Cancelamento | Conforme. Preserva a identidade da volta e acrescenta o host do aceite. | `.claude/skills/paradas-e-avais/SKILL.md:53` |

As quatro regras estão nos arquivos determinados pela tabela `ONDE MORA CADA BLOCO`. Não identifiquei ampliação ou redução textual indevida. `CLAUDE.md:105,113-116`

## 2. Compatibilidade com as regras vivas

Há sobreposições, resolvidas pelo alcance específico das novas regras.

- **Regra 1.** A L-123 exige nomear o padrão realizado pela cura. A pergunta (7) exige verificar se existe uma peça de mercado que possa ser adotada. São obrigações distintas. `app/docs/LEIS.md:146`, `CLAUDE.md:288-289`
- **Regra 2.** A VOLTA DO MEIO já exige recorte antes do verificador e da inteira. A nova regra condiciona também o despacho da inteira ao verificador verde quando as duas pistas estão cheias. `CLAUDE.md:150-154`, `.claude/skills/suite-e-pistas/SKILL.md:28`
- **Regra 3.** VAGA-NUNCA-OCIOSA manda puxar obra pronta na hora, e CODEX-ASSUME manda preencher as vagas livres. A ressalva local para pista cheia permite cumprir essas regras com entrada e dossiê. `.claude/skills/fila-e-dossie/SKILL.md:16-24,30`
- **Regra 4.** A autorização anterior já dizia “cancelar job na fila ou rodando de VOLTA SUPERADA da mesma obra”. O complemento torna obrigatório o ato imediato. Ambas estão na mesma linha. `.claude/skills/paradas-e-avais/SKILL.md:53`

O corte posterior manda expressamente seguir a PECA-E-PISTA como está, respeitando as reservas da ORDEM VIVA. `app/docs/CORTES.md:967,1007-1008`

## 3. ENTRADA-DE-OBRA

Conforme o diff x_4, os itens (1) a (6) permanecem letra por letra. O fechamento foi deslocado para depois do item (7). Os hashes das duas linhas deslocadas continuam presentes nas referências. `CLAUDE.md:260-291`, `bin/tests/claude_md_linhas.ref:55,628`

As remissões por número continuam corretas. Existe uma remissão histórica a `CLAUDE.md:233` que já estava desatualizada antes deste diff. `CLAUDE.md:251,263,281,284`, `app/docs/CORTES.md:991`

## 4. Significado de pista cheia

**Fila 1 — A medida de ocupação precisa ser conciliada com a PISTA-PESO.**

Os dois textos usam exatamente a mesma condição. Uma pista fora do ar não conta como ocupada, conforme a decisão registrada. `app/docs/RELATO.md:11357`, `.claude/skills/suite-e-pistas/SKILL.md:28`, `.claude/skills/fila-e-dossie/SKILL.md:30`

Hoje coexistem duas medidas:

- `bin/suite.sh` consulta `ping` e `estado` de cada host. Considera haver vaga quando `rodando + fila < 2`. `bin/suite.sh:496-516`
- O servidor da pista admite jobs pela soma dos pesos em relação aos núcleos disponíveis. Seu `ping` publica `nucleos`, `peso_voo` e `peso_fila`. `bin/pista.sh:85-101,178-185,309-315`

A PISTA-PESO foi registrada como instalada nas duas pistas em 24/12. `app/docs/CORTES.md:449,938`

Uma pista de dez núcleos com uma inteira de peso oito não comporta outra inteira de peso oito, embora o estimador antigo indique vaga. A interpretação registrada em 13/12 precisa ser atualizada para esse caso.

As consultas existentes são `ssh pista3 ping`, `ssh pista3 estado`, `ssh pista ping` e `ssh pista estado`. `bin/suite.sh:394,501-505,553`

O estado efetivo das pistas é [nao verificado].

## 5. Cancelamento

O comando `ssh <host-do-aceite> cancela <id>` atua sobre um pedido identificado individualmente.

- O aceite fornece host, ID e SHA. `bin/suite.sh:670-678`
- O servidor procura o ID exato. `bin/pista.sh:77-82,326-327`
- O cancelamento grava no diretório daquele pedido e, se estiver rodando, tenta matar apenas o container `pista_<id>`. `bin/pista.sh:254-273`

O comando não autentica a pertença do ID à obra. Cabe à sessão retirar o host e o ID do aceite da volta superada. Um `kill` sem confirmação conserva a reserva. `bin/pista.sh:257,269-273`

A primeira aplicação registrada cancelou o job `1213202749_4a743f01`, com rc 0, quando ainda estava na fila. `app/docs/RELATO.md:11340`

## 6. Listas de referência

**Conforme.** Recalculei os hashes das seis linhas afetadas, segundo a normalização do selo.

| Linha | Hash novo, abreviado |
|---|---|
| `CLAUDE.md:288` | `e106def1` |
| `CLAUDE.md:289` | `d049f0b0` |
| `suite-e-pistas/SKILL.md:28` | `94f6be4f` |
| `fila-e-dossie/SKILL.md:30` | `8f25dc9f` |
| `paradas-e-avais/SKILL.md:53` | `95c7bb53` |

Correspondem às cinco inclusões em `bin/tests/claude_md_linhas.ref:537,555,557,787,855`.

A única retirada, `169efc1b`, corresponde exatamente à redação anterior da linha de cancelamento. A lista de nomes ganhou somente `PECA-E-PISTA-1312-2100`. `bin/tests/claude_md_regras.ref:153`

Nenhuma regra antiga foi retirada pelo diff apresentado. O procedimento de atualização corresponde ao especificado pelo selo. `bin/tests/test_claude_md_regras_preservadas.sh:118-138,149-150`

## 7. Escritores e leitores

| Componente | Papel | Referência |
|---|---|---|
| Codex construtor | Escreve CLAUDE.md e skills pelo rito da pétrea. | `CLAUDE.md:350-355` |
| Wrapper | Transporta CLAUDE.md e aplica as guardas de escrita e classificação da pétrea. | `bin/codex_pergunta.sh:274-307,345-358` |
| Selo de preservação | Compõe CLAUDE.md e skills, lê os nomes e hashes, regenera a referência de linhas. | `bin/tests/test_claude_md_regras_preservadas.sh:54-68,93-96,122-138` |
| Hook Stop | Lê BACKLOG e identifica o topo da ORDEM VIVA. | `bin/hook_stop_fila1.py:227-242,266` |
| Disjuntor | Controla agentes, espera, polling e gravação do recibo de conferência. | `bin/disjuntor.py:3686-3738,4167,4290` |
| Gerador do ESTADO | Lê os medidores de raias e interrupções, compondo o documento publicado. | `bin/gerar_estado.py:195-218,398`, `bin/relato.sh:53` |

Os selos examinados procuram títulos, comandos, cláusulas específicas ou hashes. Nenhum dos leitores examinados depende da posição antiga de “Passou pelas perguntas = obra”. `bin/tests/test_suite_sh.sh:20-35`, `bin/tests/test_agente_no_modelo.sh:357-369`, `bin/tests/test_teto_construtores_fonte_unica.sh:15-19`, `bin/tests/test_segredo_fora_do_argv.sh:34-40`

**Fila 2 — Aplicação da regra 2 nas cadeias automáticas.** A ACORDA pode despachar uma inteira já armada assim que o passo anterior ficar verde, sem verificar a ocupação das pistas ou a conclusão do verificador. A sessão precisa evitar armar essa sequência incompatível com a nova condição. O wrapper permite escolher a ordem das etapas. `bin/acorda.py:85-102`, `bin/codex_pergunta.sh:637-644`

O anexo x_5 informa 12 selos verdes e quatro defeitos plantados corretamente recusados. Execução independente e bateria integral [nao verificado].

## 8. Completude do aval

**Fila 3 — Completar a descrição dos três baldes no BACKLOG.** A linha existente registra três baldes com horas, mas não nomeia “troca por padrão”, “necessário” e “morto”. Além disso, a condição de realizar a leitura depois do pouso da PAR-PELO-TURNO ficou pendente, pois a candidata foi encerrada sem pouso. `app/docs/BACKLOG.md:3406,2198`

**Fila 4 — Completar as provas de aplicação.** As primeiras aplicações das regras 3 e 4 estão registradas no RELATO. `app/docs/RELATO.md:11424,11340`

Primeiras aplicações das regras 1 e 2, contrato de instrumento de cinco linhas e recibo gravado pelo disjuntor [nao verificado]. São exigências de conclusão documentadas em `app/docs/BACKLOG.md:3406`, `app/docs/PISTA.md:174-179` e `CLAUDE.md:239-242`.

**Conclusão:** nenhuma das quatro redações constitui bloqueio identificado. Restam as quatro observações de fila acima, a suite inteira, a bateria integral de host e, posteriormente, o rito de leitura final da pétrea. `CLAUDE.md:150-154,354-357` [nao verificado]

## 27/12 02:15 · sessao 684b92d874a9 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite na pista | onde: app/folha/tests/test_gestao_folha.py:804

## Entrega A2.1

Construção realizada sobre `fa27ee84a1fef8bd6ac988d5b12d2aa2bcd993ab`, nos nove arquivos autorizados. Sintaxe Python conferida por AST e `git diff --check` limpo. Certificação funcional [nao verificado].

## Decisões implementadas

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| D1 | Recorte compartilhado — `app/folha/views_gestao.py:142` | R2, R8, R9 |
| D2 | Coluna Escala — `app/templates/folha/_gestao_lista.html:25` | R1 |
| D3 | Raio-X integral — `app/folha/views_gestao.py:171` | R2 |
| D4 | Legenda da autoridade — `app/folha/retrato_folha.py:1341` | R3 |
| D5 | Quadro Dias e seleção cumulativa — `app/folha/retrato_folha.py:1102` | R4, R5 |
| D6 | Saldo do período — `app/folha/retrato_folha.py:1528` | R5 |
| D7 | Quatro horas gravadas, consultadas na expansão — `app/folha/views_gestao.py:97` | R6, R7 |
| D8 | Vocabulário do PDF por origem — `app/folha/views_retrato.py:438` | R8 |
| D9 | PDF integral e auditável — `app/folha/views_retrato.py:505` | R8, R12 da A1 |
| D10 | Quebra opcional da barra — `app/templates/core/_barra_gestao.html:63` | R10 |
| D11 | Sete colunas e horas no detalhe — `app/templates/folha/_gestao_lista.html:10` | R10 |
| D12 | Componentes existentes de LED, legenda e gaveta — `app/templates/folha/_gestao_barra.html:8` | R3, R10 |
| D13 | Paginação anterior à projeção e consulta mensal dirigida — `app/folha/views_gestao.py:83` | R9 |
| D14 | Atalhos operacionais da A1 — `app/folha/views_gestao.py:128` | R9 |

## RED e mutantes

Motivos esperados de falha por leitura da BASE. Execução e morte efetiva dos mutantes [nao verificado].

| RED | Falha esperada na BASE | Mutante a executar |
|---|---|---|
| [R1](app/folha/tests/test_gestao_folha.py:804) | Escala dentro de Posto | Escolher vínculo antigo ou inativo. Consultar escala individualmente. |
| [R2](app/folha/tests/test_gestao_folha.py:824) | Ausência do botão Raio-X | Omitir saldo do endereço ou limitar aos IDs da página. |
| [R3](app/folha/tests/test_gestao_folha.py:853) | Legenda ausente | Fixar cores no template ou retirar legenda do parcial. |
| [R4](app/folha/tests/test_gestao_folha.py:878) | Quadro Dias ausente | Contar datas, incluir Entram e Rescisão ou atribuir um dia ao bloqueado sem dias conhecidos. |
| [R5](app/folha/tests/test_gestao_folha.py:900) | Saldo direto sem pílula | Exigir balde bloqueado, ignorar período ou limpar os outros filtros. |
| [R6](app/folha/tests/test_gestao_folha.py:940) | Horas ausentes | Trocar pessoa, competência ou substituir o mensal por soma dos dias. |
| [R7](app/folha/tests/test_gestao_folha.py:956) | Apto sem expansão e horas ausentes | Transformar ausência em zero ou ler mensal antes de verificar pertencimento. |
| [R8](app/folha/tests/test_retrato_pdf.py:355) | PDF sem origem e com vocabulário antigo | Aplicar palavras novas globalmente, ampliar Folga para Escala ou limitar o PDF à página. |
| [R9](app/folha/tests/test_gestao_folha.py:973) | Ausência da consulta mensal individual | Carregar mensais da página, consultar escalas individualmente ou calcular Raio-X na abertura. |
| [R10](app/folha/tests/test_smoke_gestao_folha.py:619) | Coluna, legenda, Dias e Raio-X ausentes | Retirar quebra, aumentar largura mínima ou esconder Escala. |

## Custo

Conta estática prevista pelo contrato, com `Q = 5 + 2C + S + P`. A consulta adicional está em `app/folha/views_gestao.py:97`.

| Estado | BASE 1 | BASE 50 | A2.1 1 | A2.1 50 |
|---|---:|---:|---:|---:|
| Fechada | Q | Q | Q | Q |
| Motivo aberto | Q | Q | Q | Q |
| Pessoa aberta | Q | Q | Q+1 | Q+1 |

SQL efetivo e tempos nas duas modalidades de empresa, documento e parcial [nao verificado]. Instrumentados em `app/folha/tests/test_gestao_folha.py:973`.

## Geometria

| Casca | Largura | Medida |
|---|---:|---|
| base.html | 1366 | [nao verificado] |
| base.html | 1920 | [nao verificado] |
| base_app.html | 1366 | [nao verificado] |
| base_app.html | 1920 | [nao verificado] |
| Ambas | 500, Atalhos | [nao verificado] |

Sondas em `app/folha/tests/test_smoke_gestao_folha.py:299`, `:619` e `:665`.

Impacto declarado no aval de 25/12 de 581 colaboradores, zero minutos e nenhuma competência com dinheiro alterado — `app/docs/CORTES.md:2214`. Confirmação empírica [nao verificado].

**LEI-AKITA:** origem=RetratoFolha e FechamentoMensal gravados, testemunha=app/folha/views_gestao.py:97 e app/folha/views_retrato.py:132, RED=app/folha/tests/test_gestao_folha.py:804, quem-mais-le=Fechamento/PDF/Raio-X, juizes novos=0, padrao=CQRS e fonte unica.

Pendente a certificação pelo Code e Opus final, conforme `CLAUDE.md:175`.

## 27/12 02:12 · sessao a002df4a6e70 · SMOKE-NAVEGADOR-NAO-FECHA · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: construir lote 2A e seguir por app | onde: app/core/tests/test_smoke_chromium.py:120

## Censo fechado

As **31 portas de x_2 continuam presentes**, com os mesmos orçamentos virtuais. São 20 em core, 3 em chamados, 3 em escala, 4 em pautas e 1 em ponto. A porta comum já está disponível em `app/core/tests/test_smoke_chromium.py:120-149`. Os 31 lançamentos estão discriminados nos pedidos abaixo.

Convenção dos pedidos:

- **DIRETA** — o resultado termina no próprio evento ou a primeira escrita já é definitiva.
- **PENDENTE** — existe texto provisório antes da conclusão. A sonda precisa sinalizar expressamente quando terminou.
- **AGREGAR** — a porta comum devolve um nó, e o leitor atual precisa de várias medidas. A própria sonda deve reuni-las num veredito terminal.

A distinção decorre do protocolo em `app/core/tests/smoke_feriado_chromium.js:67-92,260-274`.

## Pedidos de construtor

<<<BRIEF 2A-CORE-CLIQUES-SINCRONOS

PAPEL: construir  
OBRA: SMOKE-NAVEGADOR-NAO-FECHA, lote 2A  
BASE: @H@. COPIA: @W@  
APETITE: uma passada neste sublote, dentro da única fatia de x_1.

ARQUIVOS: app/core/tests/test_smoke_clique_comunicado_confirmar.py, app/core/tests/test_smoke_clique_comunicado_criar.py, app/core/tests/test_smoke_clique_comunicado_encerrar.py, app/core/tests/test_smoke_clique_console_sininho.py, app/core/tests/test_smoke_clique_criar_setor_ad.py, app/core/tests/test_smoke_clique_criar_usuario_ad.py, app/core/tests/test_smoke_clique_feriado_form.py, app/core/tests/test_smoke_clique_grupo_criar.py, app/core/tests/test_smoke_clique_grupo_salvar.py, app/core/tests/test_smoke_clique_sindicato_p5h.py, app/core/tests/test_smoke_clique_vincular_setor_usuario.py

CASO-DE-ORIGEM:

- A sonda já capturou o gesto e o processo fica vivo. A leitura deve terminar pela porta de veredito existente. `app/core/tests/test_smoke_chromium.py:120-149`.

decisoes:

- Migrar as onze funções para `abre_por_veredito(caminho, id_veredito=VEREDITO, cenario=..., observacao_ms=0)`. Preservar o prazo, as montagens, os POSTs reais reenviados pelo Client e a decodificação existente. `app/core/tests/test_smoke_chromium.py:120-149`.
- As onze sondas escrevem mais de uma vez, mas completam a captura síncrona do gesto no evento de load. As Promises devolvidas pelos stubs de fetch são posteriores à captura do pedido. Conservar essa captura. `app/core/tests/test_smoke_clique_criar_setor_ad.py:43-63`, `app/templates/core/config/usuarios_ad.html:288-333`.
- Os onze leitores extraem somente o texto do nó final do DOM. Nenhum cobra console tardio. Todos os helpers admitem `None` se o nó estiver ausente, mas os testes cobram um veredito presente ou um texto negativo determinado. O desaparecimento do nó depois da publicação continua sendo tratado pela porta comum. `app/core/tests/smoke_feriado_chromium.js:67-74`.

leitores:

- `app/core/tests/test_smoke_clique_comunicado_confirmar.py:66` — `clica` — DIRETA, 4000 ms virtuais, quatro aberturas. Lê action, método e campos do submit, nas duas cascas e com dois comunicados. Mutante: perder `app=1`, reprovado em `:131-153`.
- `app/core/tests/test_smoke_clique_comunicado_criar.py:65` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê o formulário de publicação e o bloqueio por título vazio. Mutante: omitir o título capturado, `:99-119`.
- `app/core/tests/test_smoke_clique_comunicado_encerrar.py:66` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê o POST do comunicado escolhido e `SEM-BOTAO`. Mutante: selecionar a outra linha, `:101-123`.
- `app/core/tests/test_smoke_clique_console_sininho.py:68` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê título, corpo, CSRF e voltar. Mutante: perder voltar, `:108-132`.
- `app/core/tests/test_smoke_clique_criar_setor_ad.py:69` — `clica` — DIRETA, 4000 ms, três aberturas. Lê empresa, competência, nome e URL. Mutante: escolher sempre a primeira empresa, `:126-140`.
- `app/core/tests/test_smoke_clique_criar_usuario_ad.py:71` — `clica` — DIRETA, 4000 ms, quatro aberturas. Lê perfil, senha e demais campos. Mutante: postar sem perfil, `:124-151`.
- `app/core/tests/test_smoke_clique_feriado_form.py:69` — `clica` — DIRETA, 4000 ms, três aberturas. Lê criação, edição e base legal. Mutante: omitir fonte, `:119-143`.
- `app/core/tests/test_smoke_clique_grupo_criar.py:71` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê nome e membro marcado. Mutante: perder membro, `:113-135`.
- `app/core/tests/test_smoke_clique_grupo_salvar.py:77` — `clica` — DIRETA, 4000 ms, três aberturas. Lê nome, membros alterados e pré-marcados. Mutante: descartar membro pré-marcado, `:141-154`.
- `app/core/tests/test_smoke_clique_sindicato_p5h.py:80` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê o checkbox marcado/desmarcado. Mutante: sempre enviar `on`, `:139-168`.
- `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:64` — `clica` — DIRETA, 4000 ms, três aberturas. Lê o setor escolhido e impedimentos. Mutante: enviar setor vazio, `:108-128`.
- Os orçamentos de 4000 ms constituem a janela antiga para o DOM após os cliques. A necessidade individual de quatro segundos virtuais não aparece nesses escritores. `app/core/tests/test_smoke_clique_comunicado_criar.py:39-79`, `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:38-79`.

escritores:

- `app/core/tests/test_smoke_clique_comunicado_confirmar.py:44-60` — SEM-FORM, SEM-SUBMIT, SEM-BOTAO ou JSON no submit.
- `app/core/tests/test_smoke_clique_comunicado_criar.py:39-59` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_comunicado_encerrar.py:39-60` — SEM-LINHA, SEM-BOTAO, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_console_sininho.py:40-62` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_criar_setor_ad.py:40-63` — SEM-BOTAO, SEM-EMPRESA, SEM-POST ou JSON no fetch. A Promise propositalmente pendente impede reload. Preservá-la.
- `app/core/tests/test_smoke_clique_criar_usuario_ad.py:40-65` — SEM-BOTAO, SEM-POST ou JSON no fetch.
- `app/core/tests/test_smoke_clique_feriado_form.py:42-63` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_grupo_criar.py:42-65` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_grupo_salvar.py:44-71` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_sindicato_p5h.py:53-74` — SEM-CONTROLE, SEM-POST, SEM-BOTAO ou JSON no submit.
- `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:38-58` — SEM-FICHA, SEM-POST, SEM-BOTAO ou JSON no fetch.

leis lidas:

- Origem única, RED e contraprova. `CLAUDE.md:11-23`.
- Prazo original de 120 s. `app/core/tests/smoke_processo.py:12`.
- Protocolo terminal e observação configurável. `app/core/tests/test_smoke_chromium.py:120-149`.
- Os testes de console tardio continuam com a observação padrão. `app/core/tests/test_smoke_veredito_encerra.py:187-192`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; codigo de producao; afrouxar, pular ou apagar teste; mudar o que cada teste cobra; repetir abertura; aumentar prazo; except novo que engula erro; rodar suite ou navegador; py_compile e __pycache__; commit. [nao verificado]

ENTREGA: uma linha por porta com arquivo:linha, o que mudou, o mutante que prova que o teste ainda morde e a contagem de aberturas. São 30 aberturas neste sublote pela contagem dos leitores acima. Execução e equivalência dos resultados aguardam a sessão. [nao verificado]

BRIEF>>>

<<<BRIEF 2B-CORE-CLIQUES-ASSINCRONOS-E-GEOMETRIA

PAPEL: construir  
OBRA: SMOKE-NAVEGADOR-NAO-FECHA, lote 2B  
BASE: @H@. COPIA: @W@  
APETITE: uma passada neste sublote.

ARQUIVOS: app/core/tests/test_selo_popover_acao.py, app/core/tests/test_smoke_clique_excluir_feriado.py, app/core/tests/test_smoke_clique_ficha_setor_acao.py, app/core/tests/test_smoke_clique_ficha_usuario_acao.py, app/core/tests/test_smoke_clique_ia_perguntar.py, app/core/tests/test_smoke_clique_quadro_setores_api.py, app/core/tests/test_smoke_retratar_1366.py, app/core/tests/test_tela_do_colab_navegador_chromium.py, app/core/tests/test_volta_ao_contexto_chromium.py

CASO-DE-ORIGEM:

- Encerrar o navegador depois da medição completa, inclusive quando a sonda atravessa eventos, Promises, modais, frames ou vários painéis. `app/core/tests/smoke_feriado_chromium.js:87-92,260-274`.

decisoes:

- Usar `abre_por_veredito` com ID, cenário, dimensões e prazo originais. Depois da conclusão explícita das sondas, usar `observacao_ms=0`. Os leitores abaixo cobram a medida produzida pela própria sonda. `app/core/tests/test_smoke_chromium.py:120-149`.
- Nas sondas com texto provisório marcar `data-smoke-pendente` antes de anexar o nó. Retirar a marca somente depois do último gesto, captura e etapa de observação necessários. Finalizar também os caminhos SEM-* legítimos. `app/core/tests/smoke_feriado_chromium.js:260-274`.
- Uma Promise necessária que deixou de resolver deve continuar derrubando o teste. Não confundir conclusão negativa observada com ausência de medição. `app/core/tests/test_smoke_veredito_encerra.py:172-196`.
- Priorizar os eventos já existentes. Quando a ausência de um efeito ou a expiração de um intervalo fizer parte da medida, conservar o checkpoint correspondente.

leitores:

- `app/core/tests/test_selo_popover_acao.py:156` — `_mede` — DIRETA, 3000 ms virtuais. Três aberturas. Geometria após `toggle`, dimensões 1366×768 e 1024×768. Exige medida presente. Mutante: componente ausente com painel cravado, `:174-199`.
- `app/core/tests/test_smoke_clique_excluir_feriado.py:71` — `clica` — PENDENTE, 4000 ms. Três aberturas. Confirmação, cancelamento e ausência de botão. Lê JSON ou SEM-*. Mutante: cancelar e postar, `:128-134`.
- `app/core/tests/test_smoke_clique_ficha_setor_acao.py:84` — `clica` — PENDENTE, 4000 ms. Seis aberturas. Renomear, ativar/desativar, excluir, cancelar. Mutante: cancelar e excluir, `:175-178`.
- `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:84` — `clica` — PENDENTE, 4000 ms. Seis aberturas. Dados, ativo e troca de senha. Mutante: cancelar e desativar, `:164-171`.
- `app/core/tests/test_smoke_clique_ia_perguntar.py:134` — `sonda_no_chromium` — PENDENTE, 6000 ms. Quatro aberturas. Pedido, bolhas, Enter durante espera, conclusão com sucesso/erro e novo Enter. Mutante: destravar antes de concluir, `:203-222`.
- `app/core/tests/test_smoke_clique_quadro_setores_api.py:72` — `clica` — PENDENTE, 4000 ms. Cinco aberturas. Montagem do quadro, concessão, revogação, ausência de setor inativo e trilha. Mutante: inverter valor do checkbox, `:130-145`.
- `app/core/tests/test_smoke_retratar_1366.py:95` — `_abre` — DIRETA, 4000 ms. Duas aberturas. Lê todos os popovers percorridos, ações, bordas e scroll. Exige JSON. Mutante: retirar a marcação do painel de retratar, `:167-178`.
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:22` — `_rodar` — DIRETA, 2500 ms virtuais, prazo externo de **60 s**. Onze aberturas. Lê submit único, restauração, iframe recarregado, formulário sem script, conclusões de onboarding e quatro falhas recuperáveis. Mutante: manter botão desabilitado após recusa, `:395-412`.
- `app/core/tests/test_volta_ao_contexto_chromium.py:13` — `test_envio_nativo_e_programatico_preservam_o_recorte_e_o_scroll` — DIRETA, 2500 ms, prazo externo de **60 s**. Uma abertura. Lê scroll e três envelopes. Passar a URI `file:` inteira com query e fragmento, que a porta aceita. Mutante: omitir o envelope programático, `:81-95`.
- Todos leem a medida final. Os cinco helpers de clique podem devolver `None` quando ausente; seus testes exigem JSON ou texto negativo explícito. Os outros quatro exigem a presença da medida. `app/core/tests/test_smoke_clique_ia_perguntar.py:149-153,175-222`, `app/core/tests/test_selo_popover_acao.py:167-192`, `app/core/tests/test_smoke_retratar_1366.py:103-107`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:34-37`, `app/core/tests/test_volta_ao_contexto_chromium.py:78-95`.

escritores:

- `app/core/tests/test_selo_popover_acao.py:139-151` — escreve MEDIDA uma vez depois de `await toggle`. Já usa o evento correto. Nenhuma espera fixa necessária.
- `app/core/tests/test_smoke_clique_excluir_feriado.py:43-65` — SEM-BOTAO, SEM-CAIXA, SEM-POST e JSON no submit. Espera de 50 ms antes de responder à caixa. Pode conservar os 50 ms e concluir após a resposta e suas microtarefas. A caixa abre sincronamente e confirma por Promise. `app/templates/core/_dialogo.html:172-195,224-242`.
- `app/core/tests/test_smoke_clique_ficha_setor_acao.py:49-78` — textos SEM-* e JSON do fetch. Confirmações esperam 50 ms; renomear é imediato. Mesmo protocolo de modal.
- `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:47-78` — mesma sequência. Preservar captura de fetch e conclusão do Cancelar. Custo de até 50 ms por abertura com confirmação.
- `app/core/tests/test_smoke_clique_ia_perguntar.py:69-126` — publica SEM-COPILOTO inicialmente, depois da espera de 400 ms publica JSON; a segunda sonda atravessa a resposta adiada. Pode publicar pela conclusão real observada nas bolhas e no atributo `disabled` do botão. A cadeia real termina em `env.disabled=false`. `app/templates/core/_copiloto.html:173-191`. Para espaços, observar a ausência de envio. Se mantiver a espera, custa 1,6 s nas quatro aberturas.
- `app/core/tests/test_smoke_clique_quadro_setores_api.py:41-66` — SEM-BOTAO, SEM-CAIXA, SEM-POST e JSON; espera 300 ms pelo quadro. Pode observar `drawerBody` ser preenchido, inclusive quando concluído sem a caixa do setor inativo. `app/templates/core/config/usuarios_ad.html:341-378`. Espera preservada custa 1,5 s nas cinco aberturas.
- `app/core/tests/test_smoke_retratar_1366.py:43-83` — publica JSON uma vez, após percorrer todos os `details`, com 30 ms por painel. Trocar a espera pelo `toggle` de abertura e garantir o fechamento antes de avançar. O componente posiciona no próprio evento. `app/static/js/popover-acao.js:162-169`. Se mantiver a espera, custa 0,03 s por painel por abertura; quantidade renderizada [nao verificado].
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:104-190,226-247,299-306,363-391` — nó inicialmente vazio, uma escrita final por cenário. Usa MessageChannel, microtarefas, load de iframe e temporizadores controlados pelo teste. Não substituir essa simulação por espera real.
- `app/core/tests/test_volta_ao_contexto_chromium.py:39-64` — nó vazio, preenchido uma vez após executar os quadros agendados e três gestos. Preservar o controle de `requestAnimationFrame`.

leis lidas:

- `CLAUDE.md:11-23`.
- Conservação do primeiro sinal terminal e releitura do documento principal. `app/core/tests/test_smoke_chromium.py:120-149`.
- Veredito provisório, erro, prazo e navegação. `app/core/tests/test_smoke_veredito_encerra.py:168-216`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; codigo de producao; afrouxar, pular ou apagar teste; mudar o que cada teste cobra; repetir abertura; aumentar prazo; except novo que engula erro; rodar suite ou navegador; py_compile e __pycache__; commit. [nao verificado]

ENTREGA: uma linha por porta com arquivo:linha, o que mudou, quando fica terminal, o custo de espera ainda presente e o mutante que prova que o teste ainda morde. Total de 41 aberturas pelos leitores acima. [nao verificado]

BRIEF>>>

<<<BRIEF 2C-CHAMADOS

PAPEL: construir  
OBRA: SMOKE-NAVEGADOR-NAO-FECHA, lote 2C  
BASE: @H@. COPIA: @W@  
APETITE: uma passada neste sublote.

ARQUIVOS: app/chamados/tests/test_smoke_clique_regularizacao_add_item.py, app/chamados/tests/test_smoke_clique_regularizacao_criar.py, app/chamados/tests/test_smoke_clique_regularizacao_del_item.py

CASO-DE-ORIGEM:

- O navegador já capturou o formulário de regularização e a leitura depende da sua saída. Usar a porta terminal comum. `app/core/tests/test_smoke_chromium.py:120-149`.

decisoes:

- As três migrações são DIRETAS. O submit é capturado durante o gesto no load. Usar `id_veredito=VEREDITO`, `observacao_ms=0`, cenário e prazo originais. Manter o reenvio para a view real.
- As três usavam 4000 ms virtuais como janela antiga do dump. Nenhum escritor tem temporizador próprio. `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:38-86`, `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:39-79`, `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:40-76`.

leitores:

- `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:72` — `clica`, três aberturas. Lê inclusão, validação de data e lote fechado. Mutante: permitir submit sem data, `:130-140`.
- `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:65` — `clica`, duas aberturas. Lê motivo e criação do lote. Mutante: permitir motivo vazio, `:120-125`.
- `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:62` — `clica`, três aberturas. Lê action da linha escolhida e remoção exclusiva daquele dia. Mutante: selecionar sempre o primeiro item, `:124-135`.
- Os três leitores extraem o nó final e devolvem `None` se ausente. Os testes positivos exigem o pedido e os negativos exigem texto SEM-* determinado. `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:85-86,113-140`, `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:78-79,108-125`, `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:75-76,113-135`.

escritores:

- `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:38-68` — SEM-FORM, SEM-SUBMIT, SEM-BOTAO, JSON no submit.
- `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:39-61` — mesmos estados, com preenchimento do motivo.
- `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:40-58` — mesmos estados, com clique do item escolhido.

leis lidas:

- `CLAUDE.md:11-23`.
- `app/core/tests/test_smoke_chromium.py:120-149`.
- `app/core/tests/smoke_processo.py:12`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; codigo de producao; afrouxar, pular ou apagar teste; mudar o que cada teste cobra; repetir abertura; aumentar prazo; except novo que engula erro; rodar suite ou navegador; py_compile e __pycache__; commit. [nao verificado]

ENTREGA: uma linha por porta com arquivo:linha, o que mudou e o mutante que prova que o teste ainda morde. Oito aberturas. [nao verificado]

BRIEF>>>

<<<BRIEF 2D-ESCALA

PAPEL: construir  
OBRA: SMOKE-NAVEGADOR-NAO-FECHA, lote 2D  
BASE: @H@. COPIA: @W@  
APETITE: uma passada neste sublote, após o pouso da EC141-JORNADA-42H quanto ao O122. [nao verificado]

ARQUIVOS: app/escala/tests/test_o122_etapa2_clique.py, app/escala/tests/test_smoke_clique_folga_calendario.py, app/escala/tests/test_smoke_clique_wizard_preview.py

CASO-DE-ORIGEM:

- Estas portas observam trocas HTMX, confirmações sucessivas e pedidos disparados por temporizadores. A conclusão deve representar a conclusão desses gestos. `app/escala/tests/test_o122_etapa2_clique.py:69-129`, `app/escala/tests/test_smoke_clique_folga_calendario.py:50-98`, `app/escala/tests/test_smoke_clique_wizard_preview.py:46-86`.

decisoes:

- O122 — manter pendente o nó `o122-veredito` até `registra`. A recarga acontece antes do primeiro veredito terminal. A espera de `htmx:afterSettle` já é por evento. Preservar a leitura do documento recarregado, a acusação de pedido inesperado e a distinção entre afterSwap e afterSettle. `app/escala/tests/test_o122_etapa2_clique.py:32-129`.
- Folga — AGREGAR. Hoje `_dom` devolve stdout completo, e `clica` extrai quatro nós. A porta comum devolve um só. Reunir na sonda um JSON terminal contendo veredito do POST, primeiro modal, segundo modal e grades visíveis. Preservar a assinatura e os valores devolvidos por `clica` e `repete`, inclusive os `None` internos. `app/escala/tests/test_smoke_clique_folga_calendario.py:192-244`.
- Na folga, terminar somente depois de todas as etapas agendadas. Capturar o primeiro POST não encerra a sonda. O teste da autorização barrada pelo required precisa medir o segundo modal. `app/escala/tests/test_smoke_clique_folga_calendario.py:79-96,380-392`.
- Wizard — PENDENTE. A sonda esc

[truncado em 20000 de 36425 caracteres]

## 27/12 02:12 · sessao f8ed6bdb79f0 · PECA-E-PISTA-1312-2100 · construtor · origem=Code

RESUMO: verde | proximo: verificador Codex e opus final com APROVA-DIFF | onde: CLAUDE.md:288 [nao verificado]

### Entrega

**P-1 — `CLAUDE.md:288-291`**

> (7) PECA PADRAO (PECA-E-PISTA-1312-2100)? Obra de bin/, .claude/, hook, wrapper, pista ou rito de pouso responde se ja existe peca padrao de mercado que faz isso. Existindo, a obra e adota-la. [nao verificado]

Fechamento deslocado literalmente para depois do item (7).

**P-2 — `.claude/skills/suite-e-pistas/SKILL.md:28`**

> PISTA CHEIA (PECA-E-PISTA-1312-2100): com as vagas de pista3 e da pista 2 todas ocupadas, a inteira de pre-opus so entra depois do recorte e do verificador Codex verdes da mesma volta. A inteira de pouso segue a regra propria. [nao verificado]

**P-3 — `.claude/skills/fila-e-dossie/SKILL.md:30`**

> PISTA CHEIA (PECA-E-PISTA-1312-2100): com as vagas de pista3 e da pista 2 todas ocupadas, a fila livre, respeitados o topo, as precedencias e as reservas da ORDEM VIVA vigente, segue com entrada e dossie no Codex, mas nao lanca construtor nem suite de obra nova. Obra em voo segue. [nao verificado]

**P-4 — `.claude/skills/paradas-e-avais/SKILL.md:53`**

> (declarada a volta superada, a suite dela que ainda roda se cancela no ato, pelo cancela da pista no host do aceite, PECA-E-PISTA-1312-2100) [nao verificado]

**P-5 — Referências**

- `bin/tests/claude_md_regras.ref:153` — inserido `PECA-E-PISTA-1312-2100` em ordem lexical.
- `bin/tests/claude_md_linhas.ref:537` — regenerado pelo selo existente. Cinco hashes acrescentados, um substituído pela alteração autorizada do P-4.

**P-6 —** Os três baldes constam em `app/docs/BACKLOG.md:3406`.

### RED-CERTO

| Arquivo | Base | Cura | Mutante |
|---|---:|---:|---:|
| `CLAUDE.md:288` | 0 | 1 | 0 |
| `suite-e-pistas/SKILL.md:28` | 0 | 1 | 0 |
| `fila-e-dossie/SKILL.md:30` | 0 | 1 | 0 |
| `paradas-e-avais/SKILL.md:53` | 0 | 1 | 0 |

Mutantes exercitados em memória por `grep -c`: retirada do item (7), retirada individual das duas linhas PISTA CHEIA e retirada do parêntese de cancelamento.

### Saída do selo

`bin/tests/test_claude_md_regras_preservadas.sh:138` e `:223`, executado com a cópia temporária do `CLAUDE.md`, rc 0.

```text
claude_md_linhas.ref: 941 linhas
/bin/grep: write error: Broken pipe
test_claude_md_regras: OK (207 nomes de regra preservados em CLAUDE.md+skills+PISTA.md; 16 skills com gatilho e no indice; 17 blocos de pista literais e com linha nos dois arquivos; ponteiros ancorados; 941 linhas de lei congeladas; 8 MORDE vermelhos)
```

O selo também emitiu o aviso informativo de nomes fora da referência (`bin/tests/test_claude_md_regras_preservadas.sh:149-150`).

Certificação final pelo Code e opus [nao verificado].

## 27/12 02:09 · sessao a2bb9c008d40 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir os testes antigos de exceção sem dia | onde: app/chamados/views_resolver.py:67

## Entrega

Construção do lote 2 concluída nos quatro arquivos abaixo, com 19 testes cobrindo os REDs 2.1 a 2.17. [nao verificado]

- `app/chamados/services/resolver.py:61`
- `app/chamados/views_resolver.py:67`
- `app/chamados/tests/test_resolver.py:161`
- `app/chamados/tests/test_resolver_lista.py:100`

Validação sintática por AST concluída. Execução dos REDs, mutantes, suíte e custo SQL efetivo [nao verificado]. [nao verificado]

## Achado para o Code

O período inicial autorizado também exclui, na gaveta, exceções de batida cujo contexto contém somente o tipo e a hora da tentativa, sem dia datado. Há testes anteriores, fora dos arquivos autorizados, que abrem essas exceções sem `ver_todos=1` e esperam encontrá-las. A compatibilidade dessas montagens precisa ser conferida pelo Code. [nao verificado]

- `app/chamados/tests/test_resolver_decide.py:511`
- `app/chamados/tests/test_resolver_lista_autoridades.py:180`
- `app/chamados/tests/test_resolver_atos.py:51,69,195`

A queda efetiva desses testes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação | RED |
|---|---|---|
| 2.1 / L-4 | Menor início de `janela_anterior` das empresas visíveis, exclusivamente na leitura GET. `app/chamados/views_resolver.py:67` | `app/chamados/tests/test_resolver_lista.py:100,111,118,135,302` |
| 2.2 | Conservação de posto e praça existentes pelo cadastro, com `int_ou`. `app/chamados/services/resolver.py:104` | `app/chamados/tests/test_resolver_lista.py:147,160` |
| 2.3 / L-1 | Dia original preservado em `dia_do_fato`, competência da HE vinda do recorte e enriquecimento após a paginação. `app/chamados/services/resolver.py:78,87`; `app/chamados/views_resolver.py:109,260` | `app/chamados/tests/test_resolver_lista.py:229,294,327` |
| L-2 | Resposta e instante obtidos da mesma leitura composta, no corte da requisição. Idade calculada em dias. `app/chamados/services/resolver.py:176,207` | `app/chamados/tests/test_resolver_lista.py:206,229` |
| L-3 | Uma carga de supervisores pelo leitor `donos_dos_postos`. Nome curto composto pelo primeiro e último nome. `app/chamados/services/resolver.py:207` | `app/chamados/tests/test_resolver_lista.py:170,327` |
| 2.4 | Disponibilidade de HE por empresa e período, com número conhecido separado do texto de apresentação. `app/chamados/views_resolver.py:138,169,191` | `app/chamados/tests/test_resolver_lista.py:253` |
| 2.5 | Contagem dos casos no universo recortado, agrupados por pessoa. `app/chamados/services/resolver.py:119,157` | `app/chamados/tests/test_resolver_lista.py:271` |
| 2.6 / x_4 | Bitmap em base64 dentro do marco assinado, com salt novo e Anterior pela ordem vigente. `app/chamados/views_resolver.py:82,85,95,256` | `app/chamados/tests/test_resolver_lista.py:394,411,423` |
| 2.7 | Fotografia assinada de todos os casos vivos da pessoa e enriquecimento do primeiro sobrevivente. `app/chamados/views_resolver.py:268,306` | `app/chamados/tests/test_resolver_lista.py:187` |
| L-5 | Campos estáveis disponibilizados ao contexto da lista e da gaveta. `app/chamados/views_resolver.py:277,292` | `app/chamados/tests/test_resolver_lista.py:170,187,229,253` |
| L-6 | Enriquecimento limitado aos casos principais da página e leitura coletiva dos supervisores. `app/chamados/views_resolver.py:260`; `app/chamados/services/resolver.py:207` | `app/chamados/tests/test_resolver_lista.py:327,360` |

## Contrato para o lote 3

Campos de `pagina[].caso` e de `primeiro` na gaveta.

| Campo | Tipo e ausência | Fonte |
|---|---|---|
| `colab`, `posto`, `praca` | Objetos do cadastro. Posto e praça podem ser `None`. | `app/chamados/services/resolver.py:47` |
| `dia`, `abertura` | `date`. Dia pode ser `None`. | `app/chamados/services/resolver.py:82` |
| `frase` | `str`, conforme apresentador comum. | `app/chamados/services/resolver_caso.py:399` |
| `resposta_lista` | `str`, `-` para ausência, HE e Pedido. | `app/chamados/services/resolver.py:197` |
| `resposta` | `str`, apresentação usada pelos casos internos da gaveta. | `app/chamados/services/resolver.py:198` |
| `resposta_em` | `datetime` ou `None`. | `app/chamados/services/resolver.py:196` |
| `supervisor` | `str`, com fallback `sem supervisor`. | `app/chamados/services/resolver.py:207` |
| `esperando_desde` | `datetime` para chamado ou `date` para HE. | `app/chamados/services/resolver.py:215` |
| `esperando_dias` | `int`. | `app/chamados/services/resolver.py:219` |
| `competencia`, `folha` | Competência do apresentador ou `None`, acompanhada de texto `MM/AAAA` ou `-`. | `app/chamados/services/resolver.py:220` |
| `no_aparelho` | `str`, vazio quando inaplicável ou fora de Cobrar. | `app/chamados/services/resolver_caso.py:441`; `app/chamados/services/resolver.py:222` |

Contexto geral da página, em `app/chamados/views_resolver.py:277`:

- `filtros.de_data`, `filtros.ate_data` e `filtros.ver_todos`: strings, vazias quando inaplicáveis.
- `periodo_abertura`: `date` ou `None` sem empresas visíveis.
- `ver_todos_url`, `url_atual`, `limpar` e `busca`: strings de navegação.
- `proxima_pagina`, `pagina_anterior`: marcos assinados, vazios quando inaplicáveis.
- `he_medicao`: `medida`, `mista`, `ausente`, `sem_recorte` ou `sem_permissao`.
- `he_casos`: inteiro de casos conhecidos.
- `he_ausentes`: lista de nomes de empresas, possivelmente vazia.
- `quadros[].itens[].numero`: inteiro para contagens e deltas.
- `quadros` de Motivo, `itens[].numero_texto`: texto de apresentação da medição, em `app/chamados/views_resolver.py:198`.

A gaveta entrega `primeiro=None` quando esgotada e `diferenca` serializada, conforme `app/chamados/views_resolver.py:126,306,351`.

## REDs e mutantes

Os motivos de queda na BASE abaixo decorrem da leitura do código. A execução e a morte efetiva dos mutantes [nao verificado].

| RED | Motivo de queda esperado na BASE | Mutante a plantar na construção |
|---|---|---|
| 2.1 — `app/chamados/tests/test_resolver_lista.py:100` | Período ilimitado. | Em `views_resolver.py:78`, apagar `entradas['de_data'] = inicio.isoformat()`. |
| 2.2 — `app/chamados/tests/test_resolver_lista.py:111` | Ausência do início automático pelo menor corte visível. | Em `views_resolver.py:75`, calcular o mínimo somente pela empresa selecionada. |
| 2.3 — `app/chamados/tests/test_resolver_lista.py:118` | A marca `ver_todos` desaparece da busca. | Em `views_resolver.py:118`, retirar `'ver_todos': ver_todos`. |
| 2.4 — `app/chamados/tests/test_resolver_lista.py:135` | Ausência do contrato normalizado de `ver_todos`. | Em `views_resolver.py:77`, substituir `sem_data` por `'de_data' not in entradas`, preenchendo De apesar de Até explícito. |
| 2.5 — `app/chamados/tests/test_resolver_lista.py:147` | Objeto que perdeu seu caso volta a Todos. | Em `services/resolver.py:130`, retirar a inclusão das opções selecionadas pelo cadastro e recuperar o filtro pelas opções da fila. |
| 2.6 — `app/chamados/tests/test_resolver_lista.py:160` | Gaveta direta conserva filtro inexistente. | Em `services/resolver.py:109`, substituir `int_ou(..., minimo=1)` por `int(...)`. |
| 2.7 — `app/chamados/tests/test_resolver_lista.py:170,187` | Campos enriquecidos ausentes da linha e da fotografia. | Em `services/resolver.py:209`, substituir a autoridade por vínculos ativos sem excluir donos desligados. Em `views_resolver.py:306`, substituir `_enriquecer(casos[:1], agora)` por `casos[:1]`. |
| 2.8 — `app/chamados/tests/test_resolver_lista.py:206` | Resposta da lista sem o instante associado à apresentação. | Em `services/resolver.py:182`, retirar `agora=agora` de `DecisaoPergunta.composta`, permitindo resposta posterior ao corte. |
| 2.9 — `app/chamados/tests/test_resolver_lista.py:229` | Idade, folha e resposta específica da lista ausentes. | Em `services/resolver.py:216`, retirar a condição do lado Resolver. Em `:78`, substituir competência do recorte pelo mês civil do dia. Em `views_resolver.py:112`, passar o dia exibido ao C14. |
| 2.10 — `app/chamados/tests/test_resolver_lista.py:253` | Disponibilidade de HE ausente do contexto. | Em `views_resolver.py:159`, substituir o registro de recorte ausente por `medidos = True`. |
| 2.11 — `app/chamados/tests/test_resolver_lista.py:271` | Contagens de abertura incluem casos antigos e sem dia. | Em `services/resolver.py:139`, apagar o recorte pelo dia antes da contagem. |
| 2.12 — `app/chamados/tests/test_resolver_lista.py:294` | Frase comum ausente da página. | Em `services/resolver.py:44`, admitir os verbos `None` como Resolver, tornando `gps_ausente` acionável. |
| 2.13 — `app/chamados/tests/test_resolver_lista.py:302` | `ver_todos` ausente da busca da gaveta. | Em `views_resolver.py:432`, substituir `_leitura(request.POST)['entradas']` pela leitura GET que injeta período. A prova inspeciona as entradas do ato real e a recusa de minutos obsoletos. |
| 2.14 — `app/chamados/tests/test_resolver_lista.py:327,360` | Enriquecedor ainda não acionado pela lista. | Em `views_resolver.py:113`, chamar `enriquecer_casos` separadamente para cada caso. Em `services/resolver.py:209`, mover a consulta de supervisão para dentro do laço. |
| 2.15 — `app/chamados/tests/test_resolver_lista.py:394` | Busca assinada sem distinção de `ver_todos`. | Em `views_resolver.py:100`, retirar `if filtro_anterior == busca`. |
| 2.16 — `app/chamados/tests/test_resolver_lista.py:411` | Marco compacto e seu leitor ausentes. | Em `views_resolver.py:85,95`, restaurar a lista de PKs em lugar do bitmap, nos dois lados da serialização. |
| 2.17 — `app/chamados/tests/test_resolver_lista.py:423` | Anterior usa ordem histórica dos vistos, inclusive depois de alteração da ordem vigente. | Em `views_resolver.py:258`, substituir `[-recuo:]` por `[:recuo]`. |

## Consultas de 1 e 50 pessoas

Orçamento pela leitura do código, no cenário homogêneo autorizado.

| Componente | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Enriquecedor do lote 1 | C | C |
| Supervisor | 1 | 1 |
| Idade e formatação da folha | 0 | 0 |
| Disponibilidade dos retratos de HE | K | K |

`C` corresponde à carga coletiva do apresentador e `K` às consultas de competência por empresa para distinguir os retratos ausentes dos atalhos de zero omitidos pela Central. Ambas são independentes da quantidade de linhas no cenário homogêneo. `app/chamados/services/resolver_caso.py:399`; `app/chamados/services/resolver.py:207`; `app/chamados/views_resolver.py:138`; `app/ponto/services/gestao_he.py:505`.

A prova captura as consultas do enriquecedor, do supervisor e da tela completa para 1, 50 e 51 pessoas, exigindo que somente 50 sejam enriquecidas. Há também comparação com motivos, empresas e competências misturados. `app/chamados/tests/test_resolver_lista.py:327,360`.

Totais absolutos e igualdade efetivamente medida [nao verificado].

## Testes existentes alterados pelo aval [nao verificado]

Exclusivamente os previstos na tabela de x_3, localizados em `app/chamados/tests/test_resolver.py:161,171,188,236,265,276,331,362,438,544,550`.

LEI-AKITA: origem=app/chamados/services/resolver.py:119 e app/chamados/views_resolver.py:67, testemunha=dias_do_fato + enriquecer_casos + DecisaoPergunta.composta + donos_dos_postos + janela_anterior, RED=app/chamados/tests/test_resolver_lista.py:100, quem-mais-le=lista e gaveta, juizes novos=0, padrao=Single Source of Truth / Clock Injection (app/docs/GLOSSARIO.md:11,20).

## 27/12 02:07 · sessao 5fa18e4db914 · PECA-E-PISTA-1312-2100 · verificador · origem=Code

RESUMO: verde | divergencias 0 | proximo: construtor Codex com as correcoes abaixo | onde: CLAUDE.md:255 [nao verificado]

## 1. As duas dúvidas

- **Pista fora:** resposta correta. O código distingue pista fora de pista ocupada. As regras 2 e 3 exigem ocupação confirmada nas duas pistas, com `rodando + na fila >= 2` em cada uma. `bin/suite.sh:504` `bin/suite.sh:514` `app/docs/RELATO.md:11357`
- **Topo da ORDEM VIVA:** resposta correta, observadas as precedências e reservas posteriores da ORDEM VIVA vigente. A aplicação à fila livre já foi registrada como decisão pela lei. `.claude/skills/fila-e-dossie/SKILL.md:25` `app/docs/RELATO.md:11358` `app/docs/CORTES.md:967` `app/docs/CORTES.md:1007`

## 2. As quatro regras

**(1) ENTRADA-DE-OBRA — aprovada com ajuste de posição.**

O número (7) está correto. Nesta cópia, porém, `Passou pelas perguntas = obra` aparece **antes** do item (6). Insira o texto proposto após `CLAUDE.md:289` e mova as duas linhas de fechamento, `CLAUDE.md:282–283`, para depois do (7), preservando seus textos. [nao verificado]

Os três baldes já constam na linha da obra no BACKLOG. A PAR-PELO-TURNO foi posteriormente encerrada sem pouso. Portanto, a condição original para realizar a leitura continua pendente. `app/docs/BACKLOG.md:3406` `app/docs/BACKLOG.md:2198`

**(2) Inteira de pre-opus — aprovada como proposta.**

Lugar e alcance corretos. Recorte e verificador verdes da mesma volta condicionam o despacho quando ambas as pistas estão cheias. `.claude/skills/suite-e-pistas/SKILL.md:20` `CLAUDE.md:150` `app/docs/PROMPTS.md:3906`

**(3) Fila livre — aprovada com ressalva explícita.**

Texto mínimo corrigido para inserir após `.claude/skills/fila-e-dossie/SKILL.md:29`:

> PISTA CHEIA (PECA-E-PISTA-1312-2100): com as vagas de pista3 e da pista 2 todas ocupadas, a fila livre, respeitados o topo, as precedencias e as reservas da ORDEM VIVA vigente, segue com entrada e dossie no Codex, mas nao lanca construtor nem suite de obra nova. Obra em voo segue. [nao verificado]

Fundamento em `.claude/skills/fila-e-dossie/SKILL.md:16`, `app/docs/CORTES.md:967` e `app/docs/CORTES.md:1007`.

**(4) Volta superada — aprovada com complemento literal.**

No item (a), em `.claude/skills/paradas-e-avais/SKILL.md:53`, usar o parêntese:

> (declarada a volta superada, a suite dela que ainda roda se cancela no ato, pelo cancela da pista no host do aceite, PECA-E-PISTA-1312-2100) [nao verificado]

A porta de cancelamento já existe e o host e job são identificados no aceite. `bin/pista.sh:254` `bin/suite.sh:678`

## 3. Compatibilidade com as regras vivas

| Regra | Resultado |
|---|---|
| VAGA-NUNCA-OCIOSA | Ressalva local resolve. `.claude/skills/fila-e-dossie/SKILL.md:16` |
| CODEX-ASSUME | Ressalva local resolve. `.claude/skills/fila-e-dossie/SKILL.md:22` |
| ROTA-PISTA3 | Compatível. A nova condição precede o despacho pela rota existente. `.claude/skills/suite-e-pistas/SKILL.md:16` |
| VOLTA DO MEIO | Compatível. `CLAUDE.md:150` |
| ORDEM-VIVA-1912-1012 | A ressalva proposta preserva as precedências e reservas. `app/docs/CORTES.md:967` |
| CORTES.md:1008 | Compatível. O item imediatamente anterior manda aplicar a PECA-E-PISTA como está. Trata-se de registrar conduta anteriormente aprovada. `app/docs/CORTES.md:1007` |

O CONTRATO-DE-INSTRUMENTO permanece exigível para regra de pista, inclusive com cinco linhas no RELATO. Cumprimento [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:36` `app/docs/PISTA.md:174`

A reconferência verde está prevista expressamente no rito do AVAL-CONFERIDO. `CLAUDE.md:237–241` [nao verificado]

## 4. Selos e referências

O selo principal dos quatro arquivos é `bin/tests/test_claude_md_regras_preservadas.sh:93`, que compõe CLAUDE.md e todas as skills.

Outros selos que leem esse conjunto:

- `bin/tests/test_teto_construtores_fonte_unica.sh:15`
- `bin/tests/test_agente_no_modelo.sh:357`
- `bin/tests/test_segredo_fora_do_argv.sh:34`
- `bin/tests/test_suite_sh.sh:20`

**Referências no mesmo commit** [nao verificado]

- `claude_md_linhas.ref` — regenerar pelo `--escrever-linhas`, incorporando as inserções e a linha alterada do item (a). Mover linhas intactas preserva seus hashes. `bin/tests/test_claude_md_regras_preservadas.sh:116–138`
- `claude_md_regras.ref` — acrescentar `PECA-E-PISTA-1312-2100` em ordem lexical. O selo informa nomes novos e orienta sua inclusão no commit. `bin/tests/claude_md_regras.ref:152–155` `bin/tests/test_claude_md_regras_preservadas.sh:149–150`
- `pista_blocos.ref` — nenhuma alteração necessária, pois os blocos de PISTA.md permanecem intactos. `bin/tests/test_claude_md_regras_preservadas.sh:76–85`

A bateria de host é exigível pelo escopo deste diff. `CLAUDE.md:150–153`

## 5. PRONTO e pendências

- **Regra 4:** o RELATO já registra o cancelamento da inteira_j1, na pista 2, job `1213202749_4a743f01`, com rc 0. Registra que estava na fila no momento do cancelamento. `app/docs/RELATO.md:11340`
- **Regra 3:** aplicação já registrada às 22:13. `app/docs/RELATO.md:11424`
- **Regras 1 e 2:** comprovação da primeira aplicação [nao verificado].
- Hash Git da cópia, estado atual das pistas, recibo da reconferência e resultado dos selos [nao verificado].

**Conclusão:** o texto pode seguir para construção com as correções indicadas, pelo rito integral da pétrea. `CLAUDE.md:348–357`

## 27/12 02:05 · sessao 51943a1f7124 · TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA · sonda · origem=Code

RESUMO: achado | proximo: aviso e validacao na EC141 | onde: app/escala/services/cadastro_tipo.py:310

### 1. O caso existe mesmo?

**Sim. A segunda gravação pode apagar a primeira silenciosamente.**

- Os botões de edição de raiz e filha abrem o mesmo wizard. (`app/templates/escala/_tipos_resultado.html:16,33`)
- O wizard carrega o tipo e preenche o formulário com os valores daquele instante. (`app/escala/views_wizard.py:65-92`)
- O POST envia o formulário inteiro, incluindo os horários por dia serializados. (`app/templates/escala/wizard_tipo_escala.html:438-483`)
- A view busca novamente o objeto no banco, sobrepõe o payload recebido e chama `salvar_tipo`, que executa `tipo.save()` sem conferir a versão vista pelo editor. (`app/escala/views_wizard.py:98-112`, `app/escala/services/cadastro_tipo.py:310`)

Perdem-se potencialmente nome, apelido, horários, intervalos, folgas, calendário, permissões de HE e minutos de HE fixa. O ciclo, a base e o pai são preservados na edição normal. (`app/escala/services/cadastro_tipo.py:172-269`)

**Exemplo:** A corrige o horário. B altera somente o apelido na tela aberta anteriormente. B devolve também o horário antigo e desfaz a correção de A. (`app/escala/services/cadastro_tipo.py:186-231`)

**Reescreve a grade, sim.** A edição propaga a regeneração aos vínculos ativos daquele tipo, da competência anterior até hoje, e às células futuras já geradas. Células editadas manualmente e dias protegidos pela lavra são preservados. (`app/escala/services/cadastro_tipo.py:311-374`, `app/ponto/portas/celula.py:329-385`, `app/ponto/services/cadastro_futuro.py:23-62`)

### 2. Quanto afeta?

Pelo dado raspado fornecido:

| Medida | Quantidade |
|---|---:|
| Tipos de escala | 409 |
| Registros de trilha TipoEscala | 19 |
| Ação `retificar_tipo_escala` | 8 |
| Ação `editar` | 3 |
| Dias com edição | 16 |
| Dias com duas pessoas editando o mesmo tipo | 0 |

Fonte: saída fornecida de `mede.py`. Consulta e critérios de agrupamento [nao verificado].

**A edição normal pelo wizard não grava trilha própria de TipoEscala.** Há trilha explícita, por exemplo, na aceitação de folga pelo chamado. (`app/escala/views_wizard.py:98-128`, `app/chamados/services/limbo_folgas.py:82-89`)

Seria possível medir indiretamente as regenerações de vínculos cujo motivo contém `salvar_tipo te=<id>`, contando células alteradas, vínculos, dias e autoria quando disponível. Uma edição sem regeneração efetiva pode escapar dessa contagem. (`app/escala/services/cadastro_tipo.py:352`, `app/ponto/portas/celula.py:464-485`)

O zero observado não permite concluir que houve zero sobrescritas. Colaboradores afetados, dias efetivamente prejudicados e minutos por competência [nao verificado].

### 3. Cabe em saída que já existe?

| Área | Proteção encontrada |
|---|---|
| HE | Compara o DIFF mostrado com o efetivamente produzido e desfaz o ato se divergir. `app/ponto/services/autorizacao_he_periodo.py:329-355` |
| Ausência | Relê sob trava e recusa decisão cujo estado já mudou. A edição cadastral grava campos específicos. `app/ponto/services/ausencia.py:130-142,793-849,1260-1289` |
| Colaborador | Protege contra sobrescrever um desligamento com objeto antigo. `app/colaboradores/services/colaborador.py:152-162` |
| Posto | Confere o posto que a tela mostrava contra o atual, sob trava, recusando o lote divergente. `app/colaboradores/views.py:766-835` |

**Cabe em validação simples.** Reutilizar o padrão do posto: enviar a fotografia original dos campos editáveis, conferir contra o registro sob trava antes de salvar e pedir que o editor recarregue caso tenham mudado. (`app/colaboradores/views.py:787-820`, `CLAUDE.md:269-272`)

### 4. Depende de juiz em obra?

**Vira fatia proposta da EC141.** O corte de 26/12 determina expressamente que a validação da jornada semanal entre pela mesma porta `salvar_tipo`. Há sobreposição direta de cadastro e de escritor. (`app/docs/CORTES.md:2309`, `CLAUDE.md:273-275`)

### 5. Apetite

**Uma volta, dentro da EC141**, com o seguinte recorte proposto:

- `app/templates/escala/wizard_tipo_escala.html:15` — fotografia original.
- `app/escala/views_wizard.py:98` — transporte e resposta da recusa.
- `app/escala/services/cadastro_tipo.py:143` — conferência sob trava e trilha pelo escritor existente.
- `app/escala/tests/test_cadastro_tipo_service.py:63` — RED de duas telas abertas, preservando a primeira gravação.

Teto conforme `CLAUDE.md:277-281`.

**Destino: aviso.** O defeito existe, mas o dano em produção não foi demonstrado, e a validação cabe na EC141. (`CLAUDE.md:267-275`)

## 27/12 02:04 · sessao a0963d7c7c51 · CENTRAL-DE-ACAO-LISTA · leitura · origem=Code

RESUMO: achado | proximo: juntar a lista e a fatia 1 no ar, fechar o censo sobre essa arvore e abrir o construtor da fatia 2 | onde: app/chamados/services/resolver.py:99

# DOSSIÊ — CENTRAL-DE-ACAO-LISTA — FATIA 2

**PAPEL:** leitura. **Padrão:** O-PROJECOES, O-OUTBOX, escritor único e projeção reconstruível. **Teto:** um pouso e duas voltas, conforme x_1 e x_6. `app/docs/PLANO-PADROES.md:10-22` e `.claude/skills/fila-e-dossie/SKILL.md:32-34`.

**Achados principais**

- A função `fila` perde a identidade dos casos de folha entregue quando os reduz a contadores. A reconstrução precisa aproveitar a leitura antes dessa separação. `app/chamados/services/resolver.py:115-120`.
- O lote 1 já entrega autoridades para três campos adicionais, a frase do caso, a competência exata e Chegou e viu. `app/chamados/services/resolver_caso.py:399-443`.
- A alteração de configuração da empresa e os dois atos de chegada e exibição da pergunta no aparelho ampliam o mapa dos 31 atos. `app/colaboradores/views.py:633-635`, `app/colaboradores/admin.py:7-19` e `app/chamados/services/pergunta_no_aparelho.py:28-56`.
- A chave de HE deve distinguir empresa e competência. A chave apresentada hoje na gaveta contém somente o dia. `app/chamados/services/resolver.py:57-75`.

O dossiê usa a cópia fornecida e os anexos x_1 a x_7. Identidade do commit por Git, estado dos pousos, banco, logs e conteúdo final do lote 2 [nao verificado]. [nao verificado]

## 1. Mapa curto

| Precedente | Fonte, escritor e reconstrução | O que copiar |
|---|---|---|
| `RetratoFolha` | Mesma fonte `montar_linhas` e `fora_da_folha`. Escritor `lavrar_retrato_folha`, chave empresa/mês/ano, fotografia com carimbo. `app/folha/models.py:317-403` | Fonte compartilhada, chave única, carimbo, simulação e aplicação explícita. `app/folha/management/commands/lavrar_retrato_folha.py:33-81` |
| `EventoCelula` | Aviso durável escrito por `emitir_evento_celula`. Identificador inteiro da célula, tentativas, confirmação e índices parciais. `app/escala/models.py:2006-2040`, `app/ponto/portas/celula.py:1726-1737` | Inserção do aviso por fato, processamento independente, confirmação própria, recuperação e retenção. `app/chamados/reconciliador.py:1541-1603,1654-1741` |
| Retrato de HE | `MetricaSnapshot`. Pendência e minutos vêm da foto. Decisão vigente vem de `DecisaoHE`. `app/inteligencia/models.py:81-108`, `app/ponto/services/gestao_he.py:69-107` | Reconstrução por empresa/competência e substituição ou retirada da pessoa, inclusive quando ainda inexiste fotografia. `app/ponto/services/he_pendente_lavrado.py:238-311` |

Os modelos examinados de Folha e HE possuem carimbo temporal, mas carecem de coluna explícita de versão do conjunto de juízes. O padrão O-PROJECOES exige essa declaração. `app/folha/models.py:375-403`, `app/inteligencia/models.py:81-108`, `app/docs/PLANO-PADROES.md:11,28-34`.

O precedente de versionamento do dia é `versao_para`, que responde pela competência e pelo horizonte da regra do cartório. A lista precisa de versão do conjunto de autoridades que consome. `app/ponto/services/cartorio.py:288-306`.

**Decisão técnica:** projeção em `chamados`, com leitura canônica compartilhada com a Resolver. A reconstrução da HE consome o retrato existente, pois `apurar_lote` pode revogar uma decisão pela porta original. `app/chamados/services/resolver.py:8,99-120`, `app/ponto/services/he_pendente_lavrado.py:186-214`.

## 2. As duas tabelas

### 2.1. Tabela dos casos

Nome proposto `CasoResolverLavrado`. Unidade de armazenamento de um caso, com agrupamento por pessoa na consulta. `app/chamados/services/resolver.py:49-75,133-140`.

| Coluna proposta | Fonte e unidade | Leitor e motivo da coluna |
|---|---|---|
| `id` | PK técnica da projeção. | Identificação física. |
| `tipo` | Código `chamado` ou `he`. | Distingue as duas autoridades e suas chaves. `resolver.py:49-75` |
| `chamado_id` | PK original, anulável para HE. | Identidade, abertura da gaveta e desempate. `resolver.py:53,123-126` |
| `colaborador_id` | PK do colaborador. | Agrupamento, paginação, invalidação por pessoa. `resolver.py:43-54,133-140` |
| `empresa_id` | Empresa atual do colaborador no chamado. Empresa do recorte de origem na HE. | Filtro e competência. `resolver.py:54,73-75,87-91` |
| `posto_id` | Posto atual, anulável. | Filtro, coluna Posto e opções. `resolver.py:43-46,106-109` |
| `praca_id` | Praça atual do posto, anulável. | Filtro e opções. `resolver.py:43-46,106-109` |
| `verbo` | `validar`, `decidir`, `cobrar` da partição. Anulável para HE. | Conserva a classificação original. `resolver.py:27,37-40`, `verbos.py:30-61` |
| `lado` | `LADO_DO_VERBO`, Resolver para HE. | Pilulas, agrupamento e recorte. `resolver.py:27,74,94-97` |
| `motivo` | Código do catálogo ou HE. | Coluna e pilulas de motivo. `catalogo/modulos.py:204-221`, `resolver.py:53,74,142-145` |
| `dia_fato` | Data ou nulo, `dias_do_fato`. | Competência e distinção entre fato datado e Pedido. `juizes.py:179-239`, `resolver.py:78-84` |
| `dia` | Data apresentada, inclusive abertura no Pedido. | Período, ordem e calendário. `resolver.py:78-84,123-131` |
| `abertura` | Data local da criação ou dia da HE. | Ordenação subsidiária e Esperando há. `resolver.py:53-54,73-75,123-131`, `app/docs/CORTES.md:2144-2148` |
| `competencia_mes`, `competencia_ano` | C14 em lote ou competência do retrato de HE. | Coluna Folha e invalidação por competência. `juizes.py:2653-2679,2720-2737`, `resolver_caso.py:427-430` |
| `folha_paga` | K10 para chamado. HE permanece no universo definido pela Gestão de HE. | Separação entre contador de entregues e casos vivos. `resolver.py:115-120`, `views_resolver.py:34-36` |
| `minutos_he` | Minutos inteiros da foto de HE, anulável. | Valor apresentado e testemunha da pendência. `app/ponto/services/gestao_he.py:397-435` |
| `estado_he` | Código retornado pelo leitor da decisão vigente. | Conferência da condição `sem_decisao`. `app/ponto/services/gestao_he.py:69-107,428-435` |
| `resposta_pergunta_id` | PK da última pergunta respondida que pertence ao chamado pela regra do fio. | Leitura em lote da Resposta. `resolver.py:147-167`, `services/fio.py:98-118` |
| `resposta_em` | Instante `respondida_em` dessa mesma pergunta. | Esperando há e ordenação da última resposta. `resolver.py:147-167`, `app/docs/CORTES.md:2145-2148` |
| `pergunta_exibida_id` | PK da pergunta escolhida pelo apresentador comum, quando aplicável. | Chegou e viu, pela leitura atual do aparelho. `resolver_caso.py:66-73,431-443` |
| `frase_calculada` | Frase derivada de fatos estruturados, com nulo reservado ao ramo que lê assunto/título na origem. | O que falta. `resolver_caso.py:83-93,151-169` |
| `versao_lista` | Carimbo da versão das autoridades usadas para produzir a linha. | Detecção de versão incompatível e reconstrução. `app/docs/PLANO-PADROES.md:11,28-34` |
| `lista_lavrada_em` | Instante da fotografia usada pelo escritor. | Frescor e diagnóstico da projeção. `app/folha/models.py:375-403` |

*Os nomes e a tipagem física das colunas são decisões propostas; implementação [nao verificado]. Nas referências abreviadas da tabela, `resolver.py`, `resolver_caso.py`, `verbos.py` e `services/fio.py` pertencem a `app/chamados/services/`; `juizes.py` e `views_resolver.py` pertencem a `app/chamados/`.*

### 2.2. Chave idempotente

| Tipo | Chave única |
|---|---|
| Chamado | `chamado_id` |
| HE | `empresa_id + competencia_ano + competencia_mes + colaborador_id + dia` |

A unidade chamada decorre de `casos_de_chamado`. A unidade HE decorre do laço por recorte de empresa e competência de `casos_de_he`. `app/chamados/services/resolver.py:49-75`.

Casos que exigem distinguir as chaves:

- Dois chamados da mesma pessoa e dia podem coexistir com uma HE. Existe teste com três casos nessa situação. `app/chamados/tests/test_resolver.py:445-455`.
- Um chamado pode possuir várias perguntas e vários dias. Continua sendo uma linha de chamado. `app/chamados/services/resolver.py:49-54,184-194`.
- A foto de HE pertence à empresa/competência de origem e o cadastro da pessoa pode mudar. A montagem atual conserva a empresa do recorte. Portanto, a mesma pessoa e dia podem aparecer em dois recortes ainda presentes. Ocorrências em produção [nao verificado]. `app/chamados/services/resolver.py:59-75`.
- A chave externa existente `heAAAA-MM-DD` pode colidir nesse último cenário. A projeção deve guardar a chave completa, preservando a compatibilidade da gaveta até a fatia que adotar o leitor novo. `app/chamados/views_resolver.py:203-214`.

**Definição técnica:** duas restrições de unicidade condicionadas ao tipo, verificações dos campos obrigatórios por tipo e referências sem cascata de escrita na projeção. O precedente de referência inteira que sobrevive à recriação da origem é `EventoCelula`. `app/escala/models.py:2006-2040`.

### 2.3. O que fica na leitura

| Informação | Tratamento |
|---|---|
| Nome e CPF | Consulta ao cadastro para apresentação e busca. `app/core/filtro.py:145-156,201-205` |
| Nome do posto e da praça | União pelas referências. `app/chamados/services/resolver.py:43-46` |
| Supervisor | `donos_dos_postos`, em lote e com cadastro atual. `app/colaboradores/services/estrutura.py:146-161` |
| Esperando há | Cálculo em dias com o relógio externo, o lado e as datas guardadas. `app/docs/CORTES.md:2145-2148` |
| Resposta livre | Busca na origem pela referência, preservando o juiz da resposta válida. `app/chamados/juizes.py:1779-1784` |
| Chegou e viu | Leitura em lote da pergunta escolhida pelo apresentador. `app/chamados/services/pergunta_no_aparelho.py:59-87` |
| Permissões | Aplicadas a cada leitura. A HE tem permissão própria. `app/chamados/views_resolver.py:38-41`, `app/chamados/views.py:846-860` |
| Outros casos, pilulas e total de pessoas | Agregação do recorte sobre as linhas. `app/chamados/services/resolver.py:94-97,133-145` |
| Período inicial | Janela da competência, calculada no momento da requisição conforme o corte da lista. `app/docs/CORTES.md:2149-2150` |

**Exclusões.** A tabela não recebe texto da resposta, CPF, CID, texto médico, documento, contexto integral do chamado, histórico de batidas ou JSON do miolo da gaveta. A emenda x_2, itens (1) e (2), limita o conteúdo à lista. `app/chamados/services/resolver_caso.py:96-169,286-355`, `bin/sombra_regras_pessoais.py:83-89`.

Há um cuidado adicional com `frase_do_caso`: o ramo residual devolve `assunto` ou `titulo`, que podem conter texto livre. Extrair da função comum o ramo estruturado e resolver o residual pela referência à origem durante a leitura. `app/chamados/services/resolver_caso.py:151-169`.

Mudanças de **pertencimento** pelo relógio, como janela da HE e vida das perguntas, exigem refazer os casos afetados na fatia 3. O envelhecimento de uma data apresentada é cálculo da leitura. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/chamados/services/verbos.py:48-56`, `app/chamados/services/raiox.py:10-43`.

### 2.4. Tabela dos avisos

Nome proposto `AvisoResolver`. Uma linha por aviso confirmado ou pendente, com confirmação independente do `EventoCelula`, conforme x_1, item (3).

| Campo proposto | Finalidade |
|---|---|
| `id`, `chave_evento` | Identificação e repetição idempotente do mesmo aviso. |
| `tipo_ato` | Código nominal da matriz de atos. |
| `escopo` | Pessoa, chamado, empresa/competência ou frota. |
| `colaborador_id`, `chamado_id`, `empresa_id`, `mes`, `ano`, `dia` | Referências suficientes para localizar as linhas afetadas. Nulos conforme escopo. |
| `criado_em` | Idade do aviso. |
| `estado_aviso` | Pendente, confirmado, falha ou registro de controle. |
| `tentativas`, `tentado_em`, `codigo_erro` | Retentativa e diagnóstico, com erro sanitizado. |
| `aviso_confirmado_em` | Baixa própria, depois da publicação. |
| `versao_lista`, `ultima_reconstrucao_em` | Registro de controle da fotografia completa, inclusive quando há zero casos. |

Molde dos campos e da baixa: `app/escala/models.py:2006-2040`, `app/chamados/reconciliador.py:1579-1603,1654-1741`. Tipagem e implementação propostas [nao verificado].

**Retenção proposta:** sete dias após confirmação, como o consumidor atual. Pendentes, falhas e o registro de controle permanecem até resolução. `app/chamados/reconciliador.py:1541-1603,1738-1741`.

**Falha do item (6):** o futuro escritor de aviso executa a inserção em savepoint próprio. Se falhar, desfaz esse ponto e tenta inserir um sinal durável de falha com escopo suficiente. A falha bloqueia o uso da projeção até reconstrução que cubra o escopo. A falha do próprio sinal também vai a `registrar_engolido`; a comparação periódica será a última cobertura prevista no aval. `app/core/observ.py:73-91`, `app/chamados/reconciliador.py:1703-1737`, x_1, item (6).

### 2.5. Índices

| Tabela e índice proposto | Consulta que o usa |
|---|---|
| Caso, unicidade condicional de `chamado_id` | Localizar e substituir chamado. |
| Caso, unicidade condicional da chave HE | Publicação idempotente da HE. |
| Caso, `(colaborador_id, dia)` | Reconstrução individual e agrupamento por pessoa. |
| Caso, `(lado, dia, colaborador_id)` | Recorte geral e paginação. |
| Caso, `(empresa_id, lado, dia)` | Filtro de empresa. |
| Caso, `(posto_id, dia)` e `(praca_id, dia)` | Recortes de localização e opções. |
| Caso, `(empresa_id, competencia_ano, competencia_mes)` | Invalidação de competência e recuperação de casos entregues. |
| Aviso, `(criado_em, id)` parcial para pendentes | Próximo lote e idade do mais antigo. |
| Aviso, `(colaborador_id, criado_em)` parcial para pendentes | Consumidor e reconciliação individual. |
| Aviso, `(empresa_id, ano, mes)` parcial para pendentes | Invalidação por competência. |
| Aviso, `aviso_confirmado_em` parcial para confirmados | Retenção. |
| Aviso, `estado_aviso` parcial para falhas | Fallback e diagnóstico. |

As consultas correspondem às operações existentes de recorte, agrupamento, competência e consumo. `app/chamados/services/resolver.py:87-145`, `app/chamados/juizes.py:2740-2785`, `app/chamados/reconciliador.py:1579-1603`.

Seletividade, planos de execução e necessidade de índices adicionais após os dados sintéticos [nao verificado]. A busca por nome e CPF conserva a semântica do filtro da casa. `app/core/filtro.py:201-205`.

## 3. O escritor único

**Módulo proposto:** `app/chamados/services/lista_resolver_lavrada.py`.

**Porta principal:** `lavrar_lista_resolver`, com operações por pessoa, caso e frota, delegando à mesma função de publicação das linhas. Molde de substituição individual e integral: `app/ponto/services/he_pendente_lavrado.py:238-311`.

### Fonte compartilhada

Extrair de `resolver.fila` a montagem canônica imediatamente anterior à separação dos entregues, preservando as chaves dos casos pagos e a classificação por verbo. A função continua sendo consumida pela leitura viva. `app/chamados/services/resolver.py:37-40,99-120`.

A classificação complementar utiliza `enriquecer_casos`, `competencias_dos_chamados` e o mesmo leitor da última resposta, aproveitados em lote. `app/chamados/services/resolver_caso.py:399-443`, `app/chamados/juizes.py:2718-2737`, `app/chamados/services/resolver.py:147-167`.

### Alcance

- **Pessoa:** recalcular todos os seus casos, comparar pelo identificador completo, inserir e atualizar os existentes, retirar os que saíram. `app/chamados/services/resolver.py:170-194`.
- **Caso de chamado:** identificar a pessoa e o alcance do pai e dos destinos das perguntas. A regra do crédito usa o universo dos chamados vivos. `app/chamados/services/raiox.py:65-80,153-176`.
- **Caso HE:** localizar a competência/empresa de origem e a pessoa. `app/chamados/services/resolver.py:57-75`.
- **Frota:** enumerar todo o universo canônico, reconciliar as chaves existentes e retirar as ausentes na mesma publicação. Molde de substituição de fotografia em `app/ponto/services/he_pendente_lavrado.py:238-259`.

Quando o caso termina, é arquivado ou deixa de ser acionável, sua linha é retirada. Se permanece vivo e passa a folha paga, permanece na tabela com classificação de entregue. `app/chamados/services/verbos.py:45-61`, `app/chamados/services/resolver.py:115-120`.

### Declaração na casa

- `ESCRITORES` registra os campos de estado e carimbo exclusivos dos novos modelos. `app/core/tests/test_contract_escritores_estado.py:15-39,203-219`.
- `FAMILIA_DE` e `PORTAS` incluem as duas entidades na família `chamado`, com a porta canônica do novo módulo. `app/core/portas.py:40-100`.
- `MATRIZ` associa o selo de exclusividade e a prova de idempotência ao contrato existente da família. `app/core/contratos_estruturais.py:90-105`, `app/core/tests/test_selo_contratos_estruturais.py:133-168`.

A projeção copia respostas de juízes já existentes. A operação de aviso e sua confirmação integram o mesmo contrato de escrita. `app/docs/PLANO-PADROES.md:10-11`.

### Concorrência e travas

**Decisão técnica:** uma trava advisory de publicação por schema, compartilhada entre reconstruções integrais e individuais. Adquirida antes de iniciar a fotografia. Uma segunda reconstrução informa ocupação e pode ser repetida quando a primeira terminar. Precedente de exclusividade por schema em `app/chamados/reconciliador.py:1548-1577`.

Ordem:

1. Nas portas originais, conservar as travas existentes. Onde aplicável, empresa precede colaboradores. O fluxo de perguntas respeita retrato HE, colaboradores em ordem de PK, disputa, chamado e pergunta. `app/ponto/portas/celula.py:1084-1093`, `app/chamados/models.py:3246-3350`.
2. A porta de fato insere o aviso dentro da própria transação.
3. O publicador adquire sua trava exclusiva e lê os fatos pela fotografia, mediante leitura comum. [nao verificado]
4. Publica os casos e confirma os avisos abrangidos na mesma transação.

Essa ordem mantém o consumidor fora da pilha que segura as travas dos fatos. `app/docs/PLANO-PADROES.md:10`, `app/chamados/reconciliador.py:1654-1741`.

Confirmar somente os IDs de avisos efetivamente presentes na fotografia. Avisos gravados por atos concorrentes permanecem pendentes. A repetição do mesmo aviso produz o mesmo conjunto de casos e campos de negócio. `app/escala/models.py:2006-2040`.

O teste dessa concorrência na nova projeção [nao verificado]. [nao verificado]

## 4. O comando de reconstruir

Nome proposto `reconstruir_lista_resolver`.

### Contrato operacional

- Simulação e comparação por padrão.
- Aplicação explícita.
- Escopo integral ou pessoa/competência para diagnóstico e reparo.
- Um relógio externo para toda a execução.
- Resultado agregado por tipo de caso e campo divergente.

Precedentes em `app/folha/management/commands/lavrar_retrato_folha.py:33-81` e `app/chamados/management/commands/medir_ramo_slot_celula.py:264-279`.

### Lote e tempo

Escolha inicial de **50 pessoas por lote de cálculo e escrita**, mantendo uma única fotografia do banco. É a unidade de paginação existente e permite medir e ajustar a memória sem alterar a regra. `app/chamados/views_resolver.py:156-169`.

O perfil x_7 fornecido registra:

| Parcela | Tempo informado |
|---|---:|
| Lados | 0,875 s |
| Casos | 0,999 s |
| Dia de cada caso | 22,345 s |
| Folha paga | 11,492 s |
| **Soma das quatro parcelas** | **35,711 s** |

Funções correspondentes `app/chamados/services/resolver.py:37,49,78,115`, `app/chamados/juizes.py:2740-2785`.

O x_7 registra 5.971 casos. O dia consome 19,405 s dentro do carregamento dos históricos. A folha paga consome 10,414 s na procura da pergunta viva mais recente. `app/ponto/turnos.py:3154`, `app/chamados/juizes.py:2786-2800`, x_7.

Usando os 556 colaboradores do x_3 como hipótese de escala, a divisão dá aproximadamente **3,21 s por lote de 50** e **321 s para 5.000 pessoas**, considerando somente essas quatro parcelas. A quantidade de pessoas do x_7, a linearidade, os ganhos da fatia 1 e o custo total do escritor [nao verificado].

A enumeração global de verbos e a obtenção do retrato de HE devem ser compartilhadas entre lotes, evitando repetir uma consulta de frota para cada grupo de 50. `app/chamados/services/resolver.p

[truncado em 20000 de 49147 caracteres]

## 27/12 02:04 · sessao b518e36c4417 · FOLHA-GESTAO-ETAPA-2 · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: construir lote A2.1 na copia | onde: app/folha/views_gestao.py:136

<<<BRIEF A2.1 — Colunas, leitura individual, filtros e PDF

BASE: @H@
COPIA: @W@ (HEAD = BASE, limpa)
PAPEL: construir
OBRA: FOLHA-GESTAO-ETAPA-2, parte A, fatia A2, lote 1 de 2.
APETITE: uma passada neste lote. Teto compartilhado de duas voltas da A2 depois da primeira leitura do verificador. (app/docs/CORTES.md:2214)

ARQUIVOS: app/folha/views_gestao.py, app/folha/views_retrato.py, app/folha/retrato_folha.py, app/templates/folha/_gestao_lista.html, app/templates/folha/_gestao_barra.html, app/templates/core/_barra_gestao.html, app/folha/tests/test_gestao_folha.py, app/folha/tests/test_retrato_pdf.py, app/folha/tests/test_smoke_gestao_folha.py

CASO-DE-ORIGEM:

- Abro a Folha, escolho Falta resolver, seleciono a quantidade de dias, abro um motivo e uma pessoa. Vejo sua escala em coluna própria e as quatro horas gravadas. Abro o Raio-X e o PDF do recorte. (app/docs/CORTES.md:2214)
- Impacto declarado no aval de 25/12: 581 colaboradores, 0 minutos, nenhuma competência com dinheiro alterado pela obra. Capacidade pretendida de 5.000 pessoas. (app/docs/CORTES.md:2214)
- A1 já entrega escala sob o posto, expansão individual, paginação de 50, filtros cumulativos, PDF integral e escolha das duas cascas. Falta a apresentação e as leituras da A2. (app/folha/views_gestao.py:31, app/folha/views_gestao.py:83, app/folha/views_gestao.py:166, app/templates/folha/_gestao_lista.html:35, app/templates/folha/gestao.html:1)
- x_1 manda no escopo. x_2, item (3), autoriza construir já em cópia. O pouso espera GAVETA, LISTA e registro do ESMERIL. Registro de x_2 na árvore [nao verificado]. [nao verificado]
- Rito de mão única, RED antes, verificador, mutantes, suite inteira pela sessão e opus final. (CLAUDE.md:163, CLAUDE.md:175) [nao verificado]

decisoes:

- **D1 — Padrão e autoridade.** CQRS com projecoes reconstruiveis e fonte unica. Toda porta da Folha continua perguntando a `_recorte_da_barra`. Juízes novos = 0. (app/docs/GLOSSARIO.md:11, app/docs/GLOSSARIO.md:25, app/folha/views_gestao.py:138)

- **D2 — Escala.** A1 já entrega o objeto `_escala` na projeção resumida. Transferir sua `descricao` para uma coluna Escala entre Posto e Motivo, com cabeçalho próprio. A fonte é a escala ativa mais recente, lida em lote por `_cadastro`. Ausência de escala fica identificável. Atualizar todos os `colspan` da tabela, inclusive grupo, vazio, detalhe e paginação. (app/folha/views_retrato.py:104, app/folha/views_retrato.py:122, app/folha/views_gestao.py:35, app/templates/folha/_gestao_lista.html:10)

- **D3 — Raio-X.** Expor `folha:retrato_raiox`, `/folha/exportar/retrato-raiox/`, pela mesma abertura de gaveta usada pelo Fechamento. Levar `qs_do_recorte` integral, inclusive saldo, período e demais filtros. A lente conserva a partição por tipo, o placar ontem x hoje, Aceite quando Colab estiver selecionado e a gaveta pessoal na competência. Excluir `aberto`, `pagina` e `pessoa` do recorte da lente. (app/folha/urls.py:41, app/folha/views_retrato.py:517, app/folha/views_retrato.py:545, app/folha/views_retrato.py:572, app/templates/folha/_retrato_barra.html:72)

- **D4 — Legenda.** Incluir `folha/_retrato_legenda.html` dentro da barra OOB da Folha, passando `legenda_dos_leds()`. As cores saem de `LED_DA_LINHA` e `HEX_DO_TOKEN`. Usar `NOMES_DA_GESTAO` para o vocabulário da Folha, preservando o chamador antigo. (app/folha/retrato_folha.py:350, app/folha/retrato_folha.py:1047, app/folha/retrato_folha.py:1334, app/templates/folha/_retrato_legenda.html:25, app/templates/folha/_gestao_parcial.html:2)

- **D5 — Dias, ajuste 2.** Acrescentar o quadro Dias de `quadros_barra_retrato` a `quadros_da_gestao`, reutilizando `_pilula`, `SALDOS`, `ROTULO_DO_SALDO` e `recortar`. Visibilidade quando `bloqueado` estiver em `grupos['f']` ou houver saldo válido em `grupos['saldo']`. O endereço continua `saldo`, aceito por `ler_grupos`. Faixas `1` (1 dia), `2a5` (2 a 5), `6mais` (6 ou mais) e `cadastro` (Cadastro). Cada número conta pessoas daquela faixa, cumulativamente com motivo, responsável e filtro universal. Entram e Rescisão ficam fora do saldo. A pílula acesa desliga o eixo pelo comportamento vigente. Preservar seleção direta da URL, inclusive combinações vazias. (app/folha/retrato_folha.py:312, app/folha/retrato_folha.py:465, app/folha/retrato_folha.py:714, app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:930, app/folha/retrato_folha.py:1020, app/folha/retrato_folha.py:1099)

- **D6 — Período e dias.** Usar o `saldo` já devolvido por `no_periodo`. A faixa acompanha a quantidade de dias retidos dentro do período. Sem saldo selecionado, mudar o período conserva as pessoas e modifica seus dias. Cadastro conserva a faixa própria. Quem carece de dias para mostrar continua com Dias vazio. (app/folha/views_retrato.py:223, app/folha/views_retrato.py:237, app/folha/retrato_folha.py:1520, app/folha/retrato_folha.py:1558)

- **D7 — Horas da pessoa aberta.** No ramo de `_lista` que já confirmou a pessoa na página e chegou à linha 95, consultar uma vez `FechamentoMensal` por `colaborador_id`, `mes` e `ano`, trazendo somente os quatro campos requeridos:

  - Trabalhadas — `horas_trabalhadas`.
  - Noturnas — `horas_noturnas`.
  - Extras — `horas_extras`.
  - DSR — `horas_reflexo_dsr`.

  Mostrar em horas, com duas casas na apresentação, como a antiga. Zero gravado aparece como `0,00h`. Ausência do mensal aparece como traço. Ler a competência inteira mesmo com período de dias selecionado. A unicidade permite uma consulta direta. Toda pessoa visível, inclusive quem entra sem motivo diário, passa a poder abrir o detalhe para ler horas. Preservar o detalhe atual de motivos. (app/ponto/models.py:417, app/ponto/models.py:472, app/ponto/models.py:490, app/templates/ponto/_fech_linha.html:49, app/folha/views_gestao.py:37, app/folha/views_gestao.py:85)

- **D8 — PDF, ajuste 1.** Acrescentar indicação explícita `origem=gestao` apenas ao `pdf_href` da Folha. Em `retrato_pdf`, selecionar apresentação da Folha nessa origem. Usar `quadros_da_gestao`, `MOTIVOS_DA_GESTAO`, `NOMES_DA_GESTAO` e os leitores atuais.

  | Onde | Vocabulário da Folha |
  |---|---|
  | Eixo Tipo | Motivo |
  | Balde Bloqueados | Falta resolver |
  | Quadro e cabeçalho Depende de | Responsável |
  | Rótulo Colab | Colaborador |

  A BASE já escreve `Colaborador` no cabeçalho da pessoa. A palavra `Colab` vem do dono/LED. Preservar as cores e os textos dos fatos diários. Para `tipo=folga` isolado, identificar esse subconjunto pelo rótulo existente, sem ampliar para todos os tipos de Escala. Para `tipo=falta,ferias`, usar Ausência. O PDF aberto pelo Fechamento mantém o vocabulário atual. (app/folha/views_gestao.py:166, app/folha/views_retrato.py:437, app/folha/views_retrato.py:443, app/folha/views_retrato.py:462, app/folha/views_retrato.py:475, app/folha/retrato_folha.py:1034, app/folha/retrato_folha.py:1047)

- **D9 — Integridade do PDF.** Permanecem `_vis` integral, ordenação, pares diários, totalizações, registro auditável e nome canônico. A origem de apresentação fica fora dos critérios de seleção de pessoas. (app/folha/views_retrato.py:416, app/folha/views_retrato.py:429, app/folha/views_retrato.py:499)

- **D10 — Largura, ajuste 3.** Em `core/_barra_gestao.html:62`, acrescentar opção explícita de quebra da fileira externa, consumida apenas pela Folha. O comportamento padrão continua `nowrap`. A Folha usa o mesmo markup com `wrap`, quadros encolhíveis e Atalhos dentro da largura. A fileira de competência, PDF e Raio-X também admite quebra. Usar a largura integral já disponível nas duas cascas. (app/templates/core/_barra_gestao.html:62, app/templates/folha/_gestao_barra.html:2, app/templates/folha/gestao.html:7)

- **D11 — Espaço da tabela.** Escolha técnica de sete colunas: seta 44 px, Colaborador 25%, Posto 20%, Escala 15%, Motivo 12%, Responsável com o restante e Dias 64 px. Permitir quebra nos textos compridos. As quatro horas ficam no detalhe aberto, abaixo das colunas, em uma fileira que pode quebrar. A casca cheia dispõe nominalmente de cerca de 1.340 px em 1366 e 1.894 px em 1920, pela margem, borda e padding atuais. Verificar a geometria efetiva da tabela e de seu contêiner no navegador. Dimensões medidas [nao verificado]. (app/static/css/hasner-ponto.css:275, app/static/css/hasner-ponto.css:293, app/static/css/hasner-ponto.css:411, app/templates/folha/_gestao_lista.html:8)

- **D12 — Leis de apresentação.** Reutilizar componentes de filtro, LED, PDF e gaveta da casa. Rótulos curtos, números, estados e ações disponíveis. A ajuda vem dos mapas existentes em tooltip. Preservar mensagens necessárias de vazio, frescor, carregamento e erro. (app/docs/LEIS-UI.md:39, app/docs/LEIS-UI.md:56, app/docs/LEIS-UI.md:68, app/docs/LEIS-UI.md:77, app/docs/LEIS-UI.md:95)

- **D13 — Custo.** A escala já vem nas duas consultas de cadastro. Legenda e quadro Dias operam em memória. O Raio-X roda ao ser aberto. A leitura do mensal acrescenta exatamente uma consulta dirigida à pessoa aberta. Preservar a paginação anterior à projeção. (app/folha/views_retrato.py:104, app/folha/views_gestao.py:83, app/folha/retrato_folha.py:1348, app/folha/views_retrato.py:545)

  Conta estática, com retrato não vazio:

  `Q = 5 + 2C + S + P`

  `C` = pares empresa/competência examinados pelo frescor de todas as empresas visíveis, `S` = consulta da empresa específica quando aplicável, `P` = operações da preferência.

  | Estado | BASE com 1 | BASE com 50 | A2.1 com 1 | A2.1 com 50 |
  |---|---:|---:|---:|---:|
  | Tela fechada | Q | Q | Q | Q |
  | Motivo/lista aberta | Q | Q | Q | Q |
  | Uma pessoa aberta | Q | Q | Q+1 | Q+1 |

  Com duas empresas visíveis, quatro pares examinados, empresa explícita e preferência estabelecida, exemplo de subtotal `15 → 15` e `15 → 16` com pessoa aberta. Para Todas, `14 → 14` e `14 → 15`. Autenticação, permissões e processadores de contexto entram na medição SQL real. (app/folha/views_retrato.py:154, app/folha/views_retrato.py:164, app/folha/views_retrato.py:201, app/folha/retrato_folha.py:1634, app/colaboradores/models.py:212)

- **D14 — Exclusões operacionais.** Nenhuma ação de Recalcular, Reavaliar vazios, cobrança ou fechar/reabrir competência é necessária para estas leituras. Os dois primeiros comandos pertencem às portas da tela anterior. (app/ponto/views.py:1254, app/ponto/views.py:1411, app/docs/CORTES.md:2214)

RED — escrever antes do código. Usar `BaseGestao`, data fixa, respostas reais das portas e dados de teste. (app/folha/tests/test_gestao_folha.py:40)

- **R1 — Coluna Escala (D2).** Pessoa com dois vínculos ativos de datas distintas, outro inativo e posto preenchido. Abrir motivo. Cabeçalho Escala próprio e descrição do ativo mais recente na célula correspondente. Outra pessoa sem escala mostra ausência. BASE: escala dentro de Posto. Mutantes: escolher vínculo antigo ou consultar escala por pessoa. (app/folha/views_retrato.py:107, app/templates/folha/_gestao_lista.html:35)

- **R2 — Raio-X (D3).** Retrato misto de empresas, tipos, donos e dias, com mais de uma página. Escolher empresa, período, saldo e responsável. Clicar no Raio-X da primeira e da segunda página. Mesmo recorte integral, grupos, pessoas, placar e competência da lente antiga. Conferir atualização do endereço depois de busca HTMX e Aceite quando Colab ativo. BASE: botão ausente. Mutante: usar os IDs da página ou omitir `saldo` do endereço. (app/folha/views_gestao.py:143, app/folha/views_retrato.py:565, app/folha/tests/test_retrato_raiox.py:169)

- **R3 — Legenda (D4).** Cadastro com os estados publicados em `LED_DA_LINHA`. Abrir Folha e trocar filtro. Legenda visível, pares cor/rótulo provenientes da autoridade e Colaborador na apresentação da Folha. BASE: legenda ausente. Mutante: copiar a tabela de cores no template ou omitir a legenda da resposta parcial. (app/folha/retrato_folha.py:1348, app/templates/folha/_gestao_barra.html:9)

- **R4 — Dias (D5, D6).** Cadastrar bloqueados com 1, 4 e 7 dias, um Cadastro sem dias, um bloqueado sem dias conhecidos, um apto e uma rescisão. Abrir Folha sem escolha: quadro ausente. Clicar Falta resolver: quatro faixas presentes. Clicar cada faixa: IDs e número da pílula concordam com `recortar`. Combinar com motivo e responsável. BASE: quadro ausente. Mutantes: contar datas em vez de pessoas, incluir Entram ou classificar ausência de dia como um dia. (app/folha/retrato_folha.py:465, app/folha/retrato_folha.py:954, app/folha/retrato_folha.py:1099)

- **R5 — Saldo no endereço (D5, D6).** Pessoa com sete datas gravadas, quatro dentro da janela selecionada. Abrir `?saldo=2a5` com o período, sem `f`. Quadro presente, faixa acesa e pessoa visível. Desligar retira somente saldo. Repetir com Cadastro, faixa válida vazia e `saldo` inválido. BASE: endereço filtra sem oferecer a pílula. Mutantes: condicionar quadro exclusivamente a `bloqueado`, usar dias fora da janela ou apagar filtros restantes. (app/folha/retrato_folha.py:714, app/folha/retrato_folha.py:1567)

- **R6 — Horas gravadas (D7).** Pessoa A com 160h trabalhadas, 12h noturnas, 8h extras e 2h DSR. Pessoa B com valores diferentes. Cadastrar mensal de A em outra competência com outros valores. Abrir motivo: nenhum total individual no HTML. Abrir A: exatamente os quatro valores do mensal escolhido. Alterar período: horas do mês permanecem. Abrir B: somente seus valores. Usar valores gravados distintos de qualquer resultado de apuração. BASE: quatro campos ausentes. Mutantes: consultar outro mês, trocar pessoa, recalcular ou somar dias escolhidos. (app/ponto/models.py:417, app/ponto/models.py:490, app/folha/views_gestao.py:95)

- **R7 — Zero, ausência e pertencimento (D7).** Um apto com quatro zeros gravados, uma rescisão com mensal e outra pessoa sem mensal. Expandir cada linha: zeros, valores da rescisão e traços, respectivamente. Pedir ID fora da empresa, motivo ou página: 404. BASE: apto sem motivo carece de seta e não há leitura das horas. Mutantes: trocar ausência por zero ou consultar fechamento antes da verificação de pertencimento. (app/folha/views_gestao.py:37, app/folha/views_gestao.py:88, app/folha/views_gestao.py:101)

- **R8 — Vocabulário e origem do PDF (D8, D9).** Pelo botão efetivamente renderizado na Folha, abrir PDF de `f=bloqueado&dono=colab&tipo=falta,ferias`, com pessoas correspondentes. Conferir no papel Falta resolver, Responsável, Colaborador e Motivo: Ausência. Repetir com `tipo=folga` isolado. Pelo botão do Fechamento, conferir a apresentação antiga e os mesmos IDs. Sem filtro, ambos contêm Entram e Rescisão. Segunda página e pessoa aberta conservam o mesmo recorte auditado. BASE: link sem origem e ambos os PDFs usam vocabulário antigo. Mutantes: aplicar vocabulário novo globalmente, ampliar tipo isolado ou exportar só a página. (app/folha/tests/test_gestao_folha.py:260, app/folha/tests/test_retrato_pdf.py:108, app/folha/views_retrato.py:503)

- **R9 — Custo ampliado (D13).** Estender R13/R14 da A1 com pessoas reais, escalas diferentes e mensais existentes. `CaptureQueriesContext` com uma e 50 pessoas, empresa específica e Todas, cheio, parcial e pessoa aberta. Exigir igualdade do SQL sem pessoa aberta contra a BASE e acréscimo de exatamente uma leitura mensal dirigida ao ID aberto. Instrumentar caminhos de classificar, lavrar, recalcular e montar TXT para rejeitar chamada nessas requisições. Comparar estados gravados antes/depois. BASE: falta consulta dos quatro campos no estado aberto. Mutantes: carregar mensais de toda a página, consultar escala individualmente ou chamar Raio-X na abertura inicial. (app/folha/tests/test_gestao_folha.py:727, app/folha/tests/test_gestao_folha.py:747)

- **R10 — Navegador e ajuste 3 (D10–D12).** Ampliar a sonda R15 nas duas cascas reais, em 1366 e 1920. Testar também 500 px para Atalhos. Usar nomes, postos e escalas longos, todos os quadros visíveis, pessoa aberta e paginação. Exigir acesso às sete colunas, legenda, filtros, PDF e Raio-X, sem rolagem lateral do documento nem da tabela nas larguras exigidas. A 500 px medir os limites do quadro Atalhos e de seus botões. Preservar cliques, histórico, gavetas e console limpo da A1. BASE: coluna, legenda, Raio-X e Dias ausentes, fileira externa `nowrap`. Mutantes: retirar quebra, aumentar largura mínima da tabela ou esconder Escala para caber. (app/templates/core/_barra_gestao.html:62, app/folha/tests/test_smoke_gestao_folha.py:298, app/folha/tests/test_smoke_gestao_folha.py:588)

leitores:

- `app/folha/views_retrato.py:89` e `app/folha/views_retrato.py:132` — cadastro, universo e recorte compartilhado.
- `app/folha/views_gestao.py:60` — projeção paginada e seleção individual.
- `app/folha/retrato_folha.py:552`, `app/folha/retrato_folha.py:749`, `app/folha/retrato_folha.py:1520` — saldo, combinação de filtros e período.
- `app/folha/views_retrato.py:517` — Raio-X existente.
- `app/folha/retrato_folha.py:1334` — legenda existente.
- `app/folha/views_retrato.py:375` — PDF existente.
- `app/templates/ponto/_fech_linha.html:49` — referência das quatro horas.
- `app/ponto/models.py:417`, `app/ponto/models.py:472` — campos do mensal gravado.

escritores:

- `app/folha/management/commands/lavrar_retrato_folha.py:77` — retrato.
- `app/ponto/services/fechamento.py:1233`, `app/ponto/services/fechamento.py:1265`, `app/ponto/services/fechamento.py:1382`, `app/ponto/services/fechamento.py:1403` — horas e DSR do mensal.
- `app/folha/views_retrato.py:499` — trilha existente do PDF.
- `app/colaboradores/models.py:212` — preferência de empresa já existente.
- Escritores novos = 0. (app/docs/CORTES.md:2214)

leis lidas:

- Aval da etapa 2 e escopo A2. (app/docs/CORTES.md:2214)
- Registro dos três ajustes. (app/docs/BACKLOG.md:3058)
- L1, L2, L4–L10 de UI — autoridade, ação disponível, feedback, filtro único, ajuda, diálogo, PDF e ícones. (app/docs/LEIS-UI.md:12, app/docs/LEIS-UI.md:23, app/docs/LEIS-UI.md:39, app/docs/LEIS-UI.md:56, app/docs/LEIS-UI.md:68, app/docs/LEIS-UI.md:77, app/docs/LEIS-UI.md:87, app/docs/LEIS-UI.md:95, app/docs/LEIS-UI.md:120)
- L-001, L-002, L-026, L-095 — origem, testemunha leitora, competência e dinheiro gravado. (app/docs/LEIS.md:59, app/docs/LEIS.md:60, app/docs/LEIS.md:77, app/docs/LEIS.md:115)
- L-117, L-121 e L-123 — lei por corte, projeções e padrão nomeado. (app/docs/LEIS.md:140, app/docs/LEIS.md:144, app/docs/LEIS.md:146)
- DINHEIRO itens 1–3 e rito das duas cascas. (.claude/skills/dinheiro-e-exportacao/SKILL.md:20, .claude/skills/dinheiro-e-exportacao/SKILL.md:36, .claude/skills/dinheiro-e-exportacao/SKILL.md:46, .claude/skills/front-ui/SKILL.md:14)
- A regra escrita resolve apresentação, fonte, ausência de mensal, saldo e custos. Larguras, fragmentos e encaixe são decisões técnicas. (CLAUDE.md:203)

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; ponto/; motor; migration; regra nova de motivo, dono, dia, universo ou de quem entra no TXT; a parte B; alterar a geração do TXT neste lote; alterar o Fechamento, Exportar ou menu; cálculo ao abrir a tela; nenhum except novo que engula erro, nenhum fallback; rodar suite; py_compile e compileall; commit. [nao verificado]

ENTREGA: primeira linha do r.md `RESUMO: verde|achado | proximo: <passo> | onde: arquivo:linha`. Uma linha por decisão com arquivo:linha e teste que prova. Conta de consultas da BASE e da entrega com 1 e 50 pessoas, fechada, motivo aberto e pessoa aberta. Medida de tempo das mesmas requisições. Por que cada RED falha na BASE e o mutante de cada regra. Geometria nas quatro combinações de casca/largura e a prova de Atalhos a 500 px. Linha LEI-AKITA com juízes novos = 0. (CLAUDE.md:63, CLAUDE.md:175, app/docs/CORTES.md:2214)

BRIEF>>>

<<<BRIEF A2.2 — Gerar TXT na gaveta

BASE: @H@
COPIA: @W@ (HEAD = BASE, limpa)
PAPEL: construir
OBRA: FOLHA-GESTAO-ETAPA-2, parte A, fatia A2, lote 2 de 2.
APETITE: uma passada, dentro do teto compartilhado da A2. (app/docs/CORTES.md:2214)

ARQUIVOS: app/folha/views_gestao.py, app/folha/views.py, app/template

[truncado em 20000 de 43632 caracteres]

## 27/12 02:02 · sessao a4facc0046e7 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir R1–R11 | onde: app/core/tests/smoke_feriado_chromium.js:67

### Decisões

- **P-1:** leitura do documento principal por `Runtime.evaluate` ao terminar a observação. Nó ausente devolve `None`. Provas R9, R10 e R11. `app/core/tests/smoke_feriado_chromium.js:67`
- **P-2:** espera pelo primeiro veredito final preservada, inclusive após navegação. Provas R3, R7 e R10. `app/core/tests/smoke_feriado_chromium.js:87`
- **P-3:** as três sondas receberam `data-smoke-pendente`, com retirada na conclusão. Prova do protocolo em R2. `app/core/tests/test_smoke_chromium_fio_geofence.py:58`, `app/core/tests/test_circulo_de_bater_geometria.py:78`, `app/folha/tests/test_raiz_disputa_col476.py:42`
- **P-4:** mantidos os 4 s de relógio. A aceleração por orçamento virtual exigiria provar a entrega dos erros tardios e a leitura após navegação também no caminho de expiração virtual. R6 atualmente exige quatro segundos reais. Essa equivalência permanece [nao verificado]. `app/core/tests/test_smoke_veredito_encerra.py:187`

### Censo de P-1

| Leitor | Dependência |
|---|---|
| `app/core/tests/test_smoke_chromium_fio_geofence.py:156` | Exige veredito presente no cenário saudável. |
| `app/core/tests/test_smoke_chromium_fio_geofence.py:187` | Aceita explicitamente `None` como prova de que a página foi embora. |
| `app/chamados/tests/test_bo_rotulo_encerrado.py:269` | Propaga `None`, posteriormente rejeitado nas linhas 410 e 466. |
| `app/core/tests/navegador_com_portas.py:146` | Encaminha a leitura pela porta compartilhada. |
| `app/folha/tests/test_smoke_gestao_folha.py:147` | Trata ausência como texto vazio para comparação com o endereço esperado. |

O fio de geofence é o único leitor encontrado que aceita expressamente a ausência como prova positiva de navegação. `app/core/tests/test_smoke_chromium_fio_geofence.py:187`

### Quedas de x_4

- **cura_porta:** a BASE publicou o veredito guardado da página anterior. A correção está em `app/core/tests/smoke_feriado_chromium.js:67`.
- **cura_telas e cura_outras:** nenhuma queda registrada. `x_4_o_recorte.txt:2–3`
- **RED e quatro rodadas de mutantes:** quedas esperadas, com `certo=sim` no recorte. As causas individuais das falhas sem traceback fornecido permanecem [nao verificado]. `x_4_o_recorte.txt:4–8`

### RED novos

Motivos previstos por leitura do código. Execução [nao verificado].

| Teste | Por que falha na BASE | [nao verificado]
|---|---|
| R9 — `test_smoke_veredito_encerra.py:198` | Devolve `OK` do documento anterior quando deveria devolver `None`, preservando o erro de console. |
| R10 — `test_smoke_veredito_encerra.py:204` | O novo documento contém `NOVO` enquanto ainda carrega. A BASE conserva `OK`. Inclui os casos de navegação anterior ao primeiro veredito. |
| R11 — `test_smoke_veredito_encerra.py:214` | O dublê também emite um binding do iframe. A BASE aceita `IFRAME`; a leitura principal deve continuar devolvendo `OK`. |

### Mutantes para o Code

| Regra | Trecho correto → mutante | Teste que deve morrer | [nao verificado]
|---|---|---|
| P-1 | `leVereditoFinal().catch(falha)` → `publica(ultima)` | R9, R10, R11 |
| P-2 | `if (!ultima.pronto \|\| assentando) return;` → `if (assentando) return;` | R3, R10 |
| P-3 | `no.hasAttribute('data-smoke-pendente') \|\| no.textContent === 'PENDENTE'` → `no.textContent === 'PENDENTE'` | R2 |
| P-4 | `Number(observacaoMs)` → `0` | R6 |

Referências dos mutantes em `app/core/tests/smoke_feriado_chromium.js:88`, `:92` e `:269`. Mordidas [nao verificado].

### Entrega

- Seis arquivos autorizados alterados.
- AST dos cinco arquivos Python e `git diff --check` passaram.
- Nenhum `__pycache__` encontrado.
- Sintaxe JavaScript [nao verificado]. Node indisponível no PATH.
- R1–R8, R9–R11, mutantes e navegador real aguardam certificação pelo Code e opus. [nao verificado]

## 27/12 02:00 · sessao 981038a8785e · - · - · origem=Ronald (tmux)

Censo nominal e referências enviados ao coordenador.

Achados adicionais para a fatia 3:

- Alterações do cadastro empresarial podem modificar competência e ingresso de HE na fila. `app/colaboradores/services/estrutura.py:20-24`; `app/colaboradores/admin.py:7-19`; `app/ponto/janelas.py:49-74`.
- Chegada e exibição da pergunta no aparelho alimentam a coluna de apresentação prevista pelo lote 1. Podem ser lidas pelas referências originais. `app/chamados/services/pergunta_no_aparelho.py:28-87`; `app/chamados/services/resolver_caso.py:399-443`.
- A frase do caso pode conter assunto ou título livre. A projeção deve preservar as restrições de conteúdo do aval. `app/chamados/services/resolver_caso.py:151-169`.
- A lista fechada de tabelas fotografadas pela E4B deverá acompanhar a instalação dos avisos na fatia 3. `app/chamados/services/foto_e4b.py:18-29`; `app/chamados/tests/test_e4b_c4v7_memoria.py:434-441`.

Execução dos testes, cobertura de chamadas dinâmicas e comportamento em produção [nao verificado]. [nao verificado]

## 27/12 01:59 · sessao f76f27af58d5 · - · - · origem=Ronald (tmux)

Seção 7 entregue ao coordenador, com as 31 portas atualizadas e o efeito correspondente na projeção.

Foram encontrados atos adicionais:

- **Cadastro da empresa:** alteração do limite de HE, da situação ativa e do corte da competência. `app/colaboradores/admin.py:7-19`, `app/colaboradores/views.py:633-635`, `app/ponto/janelas.py:48-75`.
- **Chegada e exibição da pergunta no aparelho:** dois fatos independentes, com escritor próprio. Sua adoção pela lista do lote 2 permanece [nao verificado]. `app/chamados/services/pergunta_no_aparelho.py:28-85`, `app/chamados/services/resolver_caso.py:440-443`.
- **Cadastro de feriados gerais:** criação, edição, importação e exclusão, além da marca de feriado do posto. `app/core/views_config.py:41-88,144-201`, `app/core/signals.py:15-44`.
- **Cadastro de tipos de ausência:** alteração do efeito e da apresentação, com invalidação do catálogo. `app/ponto/services/ausencia.py:2027-2053`, `app/ponto/models.py:567-610,1281-1284`.

A transferência entre empresas foi identificada como subporta do ato 23, alcançando as competências e os retratos da empresa anterior e da nova. `app/colaboradores/views.py:1614,1635-1651`, `app/chamados/juizes.py:2669-2679`.

Nenhum arquivo alterado.

## 27/12 01:59 · sessao f354eb46b719 · - · - · origem=Ronald (tmux)

### 1. Precedentes

- **RetratoFolha** declara fonte, escritor e reconstrução. Usa `montar_linhas`, que chama `fora_da_folha`, com um relógio por rodada. A chave é empresa, mês e ano. Guarda dados de classificação e busca o nome no cadastro. O comando usa `--apply`, oferece simulação e é idempotente. O modelo não possui campo explícito de versão do juiz. `app/folha/models.py:317-403`, `app/folha/management/commands/lavrar_retrato_folha.py:2-25,33-81`, `app/folha/retrato_folha.py:1380,1417`.
- **EventoCelula** declara escritor `emitir_evento_celula`, consumidor e fontes do aviso. Aceita eventos repetidos, guarda identificadores inteiros, confirmação, tentativas e três índices parciais. A ausência de unicidade do pendente evita perder um fato novo durante seu processamento. O consumidor tem exclusividade por schema, limite de cinco tentativas, retenção de sete dias para processados e prazo de 45 segundos. `app/escala/models.py:2006-2040`, `app/ponto/portas/celula.py:1726-1737`, `app/chamados/reconciliador.py:1541-1603,1654-1741`.
- **HE** usa `MetricaSnapshot`, cuja fonte é `dia['he_fora_da_janela']`, produzido pelo montador e juiz existentes. O escritor `lavrar` substitui a foto da competência e a relavra individual substitui ou retira a pessoa, conservando o carimbo do lote. Há trava mesmo antes da primeira foto. Nem o modelo nem esse escritor possuem campo explícito de versão do juiz. A reconstrução da Resolver deve ler o retrato, pois `apurar_lote` pode revogar decisões e, portanto, alteraria fatos. `app/inteligencia/models.py:81-108`, `app/ponto/services/he_pendente_lavrado.py:2-29,186-259,268-346`.
- **Versão obrigatória**. A regra das projeções exige fonte, versão e comando. O precedente de versionamento real é `versao_para`, por dia e empresa. A nova tabela precisa carimbar a versão do conjunto de autoridades que refletem a lista, com reconstrução a cada mudança de juiz. `app/docs/PLANO-PADROES.md:11,28-34`, `app/ponto/services/cartorio.py:288-306`.

### 3–4. Escritor, comando e concorrência

Decisão técnica proposta: `chamados/services/lista_resolver_lavrada.py` possui a única escrita das linhas e a confirmação dos avisos. Extrair de `resolver.fila` o universo canônico anterior à separação de folhas pagas, preservando a chamada das mesmas funções. Atualmente `fila` retorna os pagos somente em contagens, insuficientes para reconstrução caso a caso. `app/chamados/services/resolver.py:99-120,170-193`.

Registrar `ESCRITORES` por campos exclusivos e acrescentar selo por entidade, pois o contrato atual casa nomes de campo e não distingue a entidade. Declarar escritor e idempotência na MATRIZ. `app/core/tests/test_contract_escritores_estado.py:12-39`, `app/core/contratos_estruturais.py:90-105`.

Usar uma trava advisory exclusiva por schema, adquirida antes da fotografia, compartilhada entre reconstruções e publicações individuais. Portas de fatos apenas inserem avisos. O escritor lê fontes mediante SELECT comum e toma travas próprias da projeção depois da leitura. A ordem existente, quando aplicável às portas reais, é retrato HE → colaboradores por PK → disputas → chamados → perguntas, com empresa precedendo colaboradores nas portas pertinentes. `app/chamados/reconciliador.py:1548-1577`, `app/chamados/models.py:3246-3350`, `app/ponto/portas/celula.py:1084-1093`.

Para `reconstruir_lista_resolver`, escolher inicialmente lotes de 50 pessoas dentro de uma fotografia comum da frota e uma transação de publicação. Executar comparação integral antes do commit, contar diferenças por campo e tipo, confirmar somente avisos explicitamente presentes na fotografia. Em queda anterior ao commit, desfazer todas as escritas e retomar pela repetição idempotente. Essa escolha evita retomar parcialmente com fotografias de momentos diferentes. Precedente da fotografia `REPEATABLE READ` e relógio único em `app/chamados/management/commands/medir_ramo_slot_celula.py:264-279`.

O x_7 soma 35,711 segundos em quatro passos, para 5.971 chamados. Usando os 556 colaboradores de x_3 apenas como hipótese de escala, seriam aproximadamente 3,21 segundos por lote de 50 e 321 segundos por 5.000 pessoas. O tempo de cada lote, da escrita, da HE, do enriquecimento e do comando completo permanece [nao verificado].

O comando exige declaração em `FORA_DE_PIPELINE`, sem agenda nesta fatia. O selo B6.1 enumera todos os comandos e proíbe ausência ou duplicidade de casa. `app/config/crons.py:843-860,1533-1536`, `app/chamados/tests/test_contract_crons.py:230-255`.

### 8. Arquivos e cruzamentos

- Codex constrói `app/chamados/models.py`, migration, escritor, adaptação do leitor canônico, comando, testes e máscara de dados pessoais.
- Opus altera `app/config/crons.py` e qualquer caminho com segmento `models/`. O arquivo `models.py` pode ser construído pelo Codex. `CLAUDE.md:331-334`, `bin/codex_pergunta.sh:319-329,963`.
- DIA altera a autoridade consumida e exige reconstrução, sem demandar edição de `ponto/` pela fatia 2. `app/docs/BACKLOG.md:1946`, `app/docs/PLANO-PADROES.md:28-34`.
- FOLHA-GESTAO e PILHA têm suas sequências próprias. `app/docs/BACKLOG.md:3059,826`.
- CAMPO divide `app/colaboradores/services/estrutura.py` e a largura de `painel_campo.html` com a LISTA. A fatia 2 pode apenas chamar os leitores de cadastro e evitar esse conflito. `app/docs/CORTES.md:2362`, `app/docs/BACKLOG.md:3063`.
- O rito coordena por arquivo comum. O estado efetivo dos pousos e os diffs de outras cópias estão [nao verificado]. `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

## 27/12 01:53 · sessao 3fd28755139f · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | fila 0 | commit f8b6067f230d7a75a3b0a7025a6d61e9d5c34571 | proximo: conferir provas da prévia e seguir leitura final no opus | onde: app/docs/CORTES.md:2432

**1. Guarda**

- O fio e o modal chamam o juiz compartilhado com os parâmetros originais. A Resolver passa `estado_primeiro=True`. Ambos chegam a `_avisar`, que consulta o universo do titular antes de qualquer push. `app/chamados/views.py:765,1056`, `app/chamados/views_resolver.py:294`, `app/chamados/services/fio.py:1120-1135,1157-1170`.
- A exclusão abrange exatamente os seis módulos internos, independentemente de status, janela ou arquivamento. Nos comuns, permanecem o título `💬 Resposta do DP`, os primeiros 80 caracteres e os destinos anteriores. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/services/fio.py:1124-1132`.

**2. Intervalo após o commit** [nao verificado]

- Interno que virou comum antes da consulta recebe o aviso. Comum que virou interno tem ambos os envios suprimidos. Excluído ou transferido para outro titular também fica sem aviso. `app/chamados/services/fio.py:1122,1157`, `app/chamados/services/janela_colab.py:49-53`.
- Existe uma janela entre a consulta e os envios, cuja guarda já existe com a mesma forma na main, conforme x_3. Ocorrência efetiva de reclassificação em produção: [nao verificado].

**3. Preservação das duas fatias**

- Permanecem as guardas de resposta web/app, leitura unitária, leitura em lote, GET do app e contagem dos não lidos. A prioridade das perguntas pendentes também permanece. `app/chamados/views.py:1151,1238,1255`, `app/api/views.py:981,1032`, `app/chamados/services/pergunta_no_app.py:146-162`.
- A gaveta conserva os envelopes parcial e final, a transição antes da nota e o rollback na recusa. O fio conserva a nota anterior à transição e seu aviso mesmo quando a transição é recusada. `app/chamados/services/fio.py:851-870,1139-1173`, `app/chamados/views_resolver.py:283-306`.
- Nenhuma perda identificada na resolução apresentada por x_3 e x_4. Identidade integral entre os commits históricos: [nao verificado]. [nao verificado]

**4. Contatos com a main**

- Os auxiliares de `acoes_chamado.py` mantêm as assinaturas esperadas pela gaveta. A guarda adicional da resposta livre no detalhe também foi preservada. `app/chamados/services/acoes_chamado.py:27-56,286,342-372`, `app/chamados/services/fio.py:911-926,1142-1154`.
- A restrição de correção em `models.py` incide sobre `reabrir_por_colab`. A correção administrativa continua pela porta própria. `app/chamados/models.py:2716-2738,2786,2811`, `app/chamados/services/fio.py:1041-1046`.
- As ações administrativas do detalhe conservam o acesso do gestor. A Resolver mantém a exigência de `ver_saude_sistema` e a permissão contextual do chamado. `app/chamados/views.py:386-391`, `app/chamados/views_resolver.py:38-41`, `app/chamados/services/fio.py:1110-1113,1144-1147`.

**5. Outros avisos**

- Recusar pergunta envia uma mensagem genérica para responder novamente, após o commit da Resolver. A pergunta interna continua respondível por autorização expressa do aval. `app/chamados/services/validacao.py:1105-1122`, `app/docs/CORTES.md:2263-2264`.
- Corrigir resposta grava a trilha e chama a validação. Nenhum envio do texto da correção identificado nesse percurso. `app/chamados/services/acoes_disputa.py:451-490`.
- Cobrar usa o texto próprio de cobrança, expressamente preservado pelo aval do sigilo. `app/chamados/views_cobrar.py:52-65`, `app/docs/CORTES.md:2263`.

**6. Prova dos testes** [nao verificado]

- Há teste pela porta real do fio para os seis módulos internos e os comuns, conferindo persistência, status, ausência de ambos os pushes nos internos e argumentos exatos nos comuns. `app/chamados/tests/test_chamado_interno_fatia2.py:328-351`.
- A gaveta tem testes pela porta real para envio após commit, recusa e rollback. A prova específica do interno pela gaveta e do defeito plantado em p23/previa: [nao verificado]. `app/chamados/tests/test_resolver_decide.py:131-199`.

**Caronas**

- LARGURA não interfere no juiz da junção. Preserva o identificador da tela e troca a classe visual. `app/templates/chamados/resolver.html:6`, `app/static/css/hasner-ui.css:1345-1346`.
- REGISTRO apresenta os dois avais no estado informado, em ambos os documentos. `app/docs/CORTES.json:3980,3996`, `app/docs/CORTES.md:2016,2095`.
- ROTEIRO atual exige o conjunto dos chamados, a pergunta correta, a batida efetivamente gravada e a saída dos casos resolvidos. A coleção guarda o HTML decodificado. Sem o histórico Git na cópia, eventual afrouxamento em relação ao roteiro anterior e os resultados de p23 ficam [nao verificado]. `app/core/tests/test_smoke_resolver.py:293-297,378-402,419-440`.

Nenhum bloqueio novo demonstrado na junção. Os dois pontos de HE seguem sob o aceite de Ronald. `app/docs/CORTES.md:2428-2430`.

## 27/12 01:51 · sessao 20edc031bcdb · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code executar os 16 testes | onde: app/ponto/tests/test_resolver_passa_na_frente.py:205

- **B-1:** Acrescentada a função real `mensagem_recusa_admin` ao módulo falso. Diff de uma linha, com todas as cobranças preservadas.
- **B-2:** Nenhum outro dublê precisa de ajuste. As recusas exercitadas ocorrem antes do lançamento da ausência (`veredito_celula.py:530,544`). O dublê de aviso continua suficiente (`test_resolver_passa_na_frente.py:565`).
- **B-3:** Nenhuma ocorrência adicional encontrada na busca estática. Execução [nao verificado].
- **Mutante:** Remover a linha 205 restaura a causa do `ImportError` no `setUp`, linha 225.

Suite não executada. Aprovação dos 16 testes [nao verificado]. [nao verificado]

## 27/12 01:50 · sessao 2a3f4bb1da68 · RELATO-ENXUTO-1212-1305 · leitura · origem=Code

RESUMO: achado | proximo: adaptar leitores antes de mover o diario | onde: bin/gerar_inventario.py:376

## 1. O que mudou desde 12/12

| Sitio | Situacao hoje |
|---|---|
| `rc_sem_colher` | Continua lendo o RELATO inteiro. O universo de RCs tem janela de 24 h pelo mtime. [bin/rc_sem_colher.py:238-260,891-907] |
| `colher_rc` | Continua lendo marcas historicas para evitar colheita repetida. Nao tem limite de idade do RC. [bin/colher_rc.py:38-44,94-133] |
| Disjuntor B3 | Continua fotografando o arquivo inteiro duas vezes por tentativa, com ate tres tentativas. Decide pelo topo e pela elegibilidade da resposta. [bin/disjuntor.py:1229-1356] |
| Disjuntor DESPACHO | Continua procurando a excecao no arquivo inteiro, sem prazo de expiracao. [bin/disjuntor.py:4152-4185] |
| Stop e handoff | Continuam usando o bloco do topo, delimitado pela primeira `## ` ou segundo `# RELATO`. [bin/hook_stop_fila1.py:518-590] [bin/handoff_sessao.sh:94-135] |
| Prova de ato | Stop, commit e publicador continuam verificando exclusivamente o RELATO vivo nas respectivas portas. [bin/hook_stop_fila1.py:1830-1862] [bin/relato_prova_no_commit.sh:8-12] [bin/relato.sh:69-76] | [nao verificado]
| `relato.sh` e raspador | Continuam publicando apenas o RELATO vivo. O commit e feito no repositorio publico. [bin/relato.sh:226-262] [bin/raspar_publico.py:23-40] | [nao verificado]
| Selos de registro | A Fatia 2 continua exigindo o registro no vivo. A dieta anterior ja provocou uma regressao desse contrato. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246-261] [app/docs/BACKLOG.md:1957] |
| Selo de data | **Mudou.** Reconhece tres formatos de titulo, inclui rascunhos e limita a referencia temporal pela hora atual. A fiscalizacao continua exclusiva do vivo. [bin/tests/test_hora_da_secao_nao_e_futura.sh:7-12,33-115] |
| `gerar_cortes` | Preserva os marcadores SEUS-CORTES, le e regrava o arquivo inteiro. [bin/gerar_cortes.py:114-152] |
| `deploy_agendado` | Continua regravando o arquivo inteiro e enviando o vivo ao gist. [bin/deploy_agendado.sh:31-46,68-77] | [nao verificado]
| `disco_estado` | Continua lendo integralmente e editando o topo sob a trava do vigia. [bin/disco_estado.py:413-446] |
| `esteira_vigia` | Continua com a trava do diretorio, temporario unico e substituicao atomica. [app/core/esteira_vigia.py:819-936] |
| `gerar_estado` | Continua lendo a trilha do disjuntor e a fotografia do disco. [bin/gerar_estado.py:276-280,302-310] |
| `alarme_sessao_ociosa` | **Retirado**, inclusive seu cron e selos, pela LIMPEZA-2. [app/docs/LAPIDES.md:1012-1018] |
| `fabricante.sh` | **Retirado** pela LIMPEZA-1. Saem do censo suas duas portas de escrita. [app/docs/LAPIDES.md:1008-1010] |

### Leitor ausente do censo anterior

**`gerar_inventario.py`** abre o RELATO inteiro e resolve referencias `RELATO.md:N` da GRADE por numero de linha e identidade da obra. Mover linhas pode invalidar referencias, inclusive a registros que permaneçam no vivo. A data exata de introducao desse leitor desde 12/12 e [nao verificado]. [bin/gerar_inventario.py:376-430,442-466]

Existem referencias desse tipo em `app/docs/GRADE-MESTRA.json:70,743`. Parte delas aparentemente ja esta desatualizada. O numero de referencias validas que uma rotacao efetivamente quebraria e [nao verificado].

O integrador tambem merece entrada explicita no censo de escritores. Possui quatro chamadas ao escritor do vigia, duas sem data na mensagem. [app/core/integrador_lote.py:649,743,757,768]

Outros escritores novos e a leitura direta pelos executaveis externos `verordem`, `vercode`, `verpouso` e `vercota` ficam [nao verificado].

## 2. Commit a cada linha [nao verificado]

| Periodo | Commits que tocam RELATO | Total | Proporcao | [nao verificado]
|---|---:|---:|---:|
| 12 a 20/12, dias informados | 50 | 555 | 9,0% |
| 21 e 22/12 | 604 | 742 | 81,4% |
| 23 a 26/12 | 35 | 153 | 22,9% |
| Total informado | 689 | 1.450 | 47,5% |

[x_3_medida.txt:5-34]

A frequencia caiu substancialmente nos ultimos quatro dias, para 8,75 commits/dia. Entretanto, os picos de 249 e 355 demonstram que a frequencia elevada voltou durante dezembro. [x_3_medida.txt:14-19] [nao verificado]

**O item (3) ainda nao pode ser declarado cumprido.** O dado mede commits que tocaram o RELATO. A quantidade de commits exclusivamente de docs, a autoria e o agrupamento efetivo de linhas por marco sao [nao verificado]. [nao verificado]

A saida ja existe pela L-106, que manda incorporar docs ao commit do marco. O timer continua fechando lotes do espelho publico. Minha recomendacao e usar esses dois caminhos existentes, sem introduzir commit automatico privado adicional. [app/docs/LEIS.md:134] [bin/relato.sh:243-262] [nao verificado]

## 3. Entrada de obra

### (1) Ja faz?

Parcialmente. A skill e a L-109 ja mandam arquivar o RELATO com mais de tres dias. O destino previsto hoje por elas e `RELATO-ARQUIVO.md`. [‎.claude/skills/relato-e-pendentes/SKILL.md:18] [app/docs/LEIS.md:137]

O destino diario do aval e a compatibilidade dos leitores ainda precisam de execucao. [bin/rc_sem_colher.py:891-907] [bin/gerar_inventario.py:376-401] [x_1_aval.txt:1]

### (2) Quanto afeta?

| Medida | 12/12 | 27/12 |
|---|---:|---:|
| RELATO vivo | 3.304.725 B | 6.547.675 B |
| Linhas | 10.531 | 24.802 |

O vivo praticamente dobrou em bytes e cresceu 135,5% em linhas. Existem 19.667 linhas antes da primeira secao, equivalentes a 79,3% do arquivo. Para chegar abaixo de 200 KB, precisam sair mais de 96,9% dos bytes atuais. [x_2_censo_1212.md, medida inicial] [x_3_medida.txt:3-4,36]

A copia tem 24.625 linhas no vivo, portanto a medida de producao e a copia sao fotografias distintas. [app/docs/RELATO.md:24625] [x_3_medida.txt:4]

Impacto em colaboradores e minutos por competencia [nao verificado]. A medida disponivel caracteriza custo de instrumento. [x_3_medida.txt:1-38]

**Custo das leituras integrais**, usando os 6.547.675 bytes de x_3.

| Leitor | Leituras/minuto | Custo logico |
|---|---:|---:|
| Juiz RC durante espera | Ate aproximadamente 12 | 78,57 MB/min |
| Disjuntor B3 | Conforme eventos | 13,10 MB/tentativa dupla |
| Prova do publicador | 0,2 | 1,31 MB/min | [nao verificado]
| Raspador | 0,2 | 1,31 MB/min |
| Disco | 0,2 | 1,31 MB/min |
| Inventario | Ate 0,2 | 1,31 MB/min |

[bin/rc_sem_colher.py:2-9,891-907] [bin/disjuntor.py:1302-1356,4025-4038] [bin/hasner-relato.timer:4-8] [bin/relato.sh:69-76,175-176,226-231] [bin/disco_estado.py:413-446] [bin/gerar_inventario.py:698-718]

As quatro leituras periodicas representam aproximadamente **5,66 GB/dia de bytes logicos**, supondo 288 rodadas completas. O tempo efetivo de processamento, cache e I/O fisico e [nao verificado].

Stop, commit, colheita, cortes, deploy e escritores da esteira acrescentam leituras por evento. A frequencia efetiva desses eventos por minuto e [nao verificado]. [bin/hook_stop_fila1.py:1830-1839] [bin/relato_prova_no_commit.sh:8-12] [bin/colher_rc.py:142-168] [bin/gerar_cortes.py:114-152] [bin/deploy_agendado.sh:31-46] [app/core/esteira_vigia.py:865-936] [nao verificado]

### (3) Cabe na saida existente?

**A limpeza parcial, sim.** A sessao pode aplicar manualmente a regra dos tres dias, preservando os registros necessarios e provando a conservacao das linhas. [‎.claude/skills/relato-e-pendentes/SKILL.md:18]

O cumprimento integral do aval exige resolver os leitores historicos. O precedente registrado da Fatia 2 demonstra que uma rotacao indiscriminada ja quebrou a bateria. [app/docs/BACKLOG.md:1957]

### (4) Depende de obra viva?

Ha sobreposicoes registradas que precisam de encaixe pela ENTRADA-DE-OBRA.

- `SELO-LE-O-RELATO-ROTACIONADO`, nos registros historicos. [app/docs/BACKLOG.md:1957]
- `PUBLICADOR-NUMA-PASSADA`, em `relato.sh`, disco e raspador. [app/docs/BACKLOG.md:3392] [nao verificado]
- `B3-SOLTA-LE-SO-A-SESSAO-ATUAL`, no juiz B3. [app/docs/BACKLOG.md:3390]

O estado efetivo das worktrees dessas obras e [nao verificado]. Se estiverem unificando os mesmos sitios, a mudanca entra como fatia da dona, conforme `CLAUDE.md:273-276`.

DIETA, SELO-SO e PETREA ja apresentam efeito no codigo da copia. [bin/codex_pergunta.sh:970-971,338-358] [bin/suite_impacto.py:289-306]

## 4. Comparacao das saidas

### (a) Apenas mover

| Leitor | Janela suficiente no vivo | Quebra ao mover |
|---|---|---|
| RC | Hoje e ontem, conservando todas as marcas pertinentes ao RC vivo | Falso `RC SEM COLHER` ou perda de `RC SEM PROXIMA`. [bin/rc_sem_colher.py:238-260,487-601] |
| Colheita | Sem janela fixa | Recolhe RC antigo ou aceita tipo de marca conflitante. [bin/colher_rc.py:38-44,94-133] |
| DESPACHO | Sem janela fixa | Perde excecao valida de despacho. [bin/disjuntor.py:4152-4185] |
| B3 | Ate consumir a resposta elegivel, independentemente dos dias | Obra continua travada. [bin/disjuntor.py:1229-1299] |
| Prova de ato | Sem janela fixa | Atos arquivados escapam da fiscalizacao. Separar ato e PROVA pode causar recusa indevida. [bin/relato_afirma_com_prova.py:30-50,81-118] |
| Registro Fatia 2 | Ate cumprir a obrigacao do registro | Selo perde a prova do pedido. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246-261] |
| Data | Desde 24/10/2026 | Titulos movidos deixam de ser fiscalizados. [bin/tests/test_hora_da_secao_nao_e_futura.sh:33-115] |
| Inventario | Sem janela fixa; depende tambem da posicao | Referencias numericas deixam de resolver a evidencia. [bin/gerar_inventario.py:376-401] |
| Publicador e gist | Todo o historico que hoje publicam | Dias retirados somem do espelho atualizado. [bin/relato.sh:226-262] [bin/deploy_agendado.sh:46] | [nao verificado]

A quantidade de bytes que precisaria permanecer para satisfazer todas essas restricoes simultaneamente e [nao verificado].

### (b) Adaptar leitores, depois mover

**Recomendo (b).** O inventario indexado por linha, a colheita sem prazo e os selos de registro impedem estabelecer uma janela universal segura para (a). [bin/gerar_inventario.py:376-401] [bin/colher_rc.py:94-133] [bin/tests/test_relato_guarda_pedido_de_patch.sh:261-329]

O menor desenho e aproveitar os leitores, escritores e publicador existentes, mantendo a rotacao como ato manual do marco. O juiz de RC deve continuar limitado ao universo de 24 h. A leitura dos demais registros historicos segue a necessidade particular de cada consumidor. [bin/rc_sem_colher.py:238-260] [app/docs/LEIS.md:134,137] [nao verificado]

## 5. Pedido de construtor

**OBRA RELATO-ENXUTO-1212-1305**

Apetite proposto de duas fatias, no maximo duas voltas por fatia. Teto total de 400 linhas de codigo alteradas, 500 de testes e 40 de alteracoes de conduta. Contagem da movimentacao documental registrada separadamente. Se exceder o teto, aplicar o rito de `CLAUDE.md:277-282`. [nao verificado]

### ARQUIVOS

- RC e colheita — `bin/rc_sem_colher.py`, `bin/colher_rc.py`.
- B3 e Stop — `bin/disjuntor.py`, `bin/hook_stop_fila1.py`.
- Prova e publicacao — `bin/relato_afirma_com_prova.py`, `bin/relato_prova_no_commit.sh`, `bin/relato.sh`, `bin/deploy_agendado.sh`.
- Inventario — `bin/gerar_inventario.py`, `app/docs/GRADE-MESTRA.json` e sua projecao existente.
- Registro e selos — `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py` e testes existentes abaixo.
- Conduta e movimentacao — `.claude/skills/relato-e-pendentes/SKILL.md`, `app/docs/LEIS.md`, `app/docs/RELATO.md`, `app/docs/relato/AAAA-MM-DD.md`.

### Decisoes e REDs

1. **RC e colheita.** Ler as marcas nos dias pertinentes, preservando identificacao, idempotencia e `superado`. A colheita contempla tambem os RCs antigos que aceita.

   **RED:** RC de ontem colhido antes da meia-noite, marca exclusivamente no arquivo de ontem. Hoje o juiz acusaria novamente o RC e a colheita perderia a marca. [bin/rc_sem_colher.py:487-601,891-907] [bin/colher_rc.py:94-133]

2. **B3 e DESPACHO.** Preservar o julgamento do topo, a fotografia, a ordem temporal e a prova historica ainda elegivel.

   **RED:** despacho valido somente no dia arquivado e resposta B3 ainda elegivel deslocada. Hoje ambos desaparecem das respectivas leituras. Resposta consumida ou anterior a reprovacao continua sem liberar. [bin/disjuntor.py:1229-1356,4152-4185]

3. **Prova, registro e data.** Estender os checadores existentes aos dias arquivados. Preservar os pares ato/PROVA, a prova dos pedidos e a data original dos registros.

   **RED:** ato sem PROVA, pedido valido da Fatia 2 e titulo futuro, cada um exclusivamente no arquivo diario. Hoje ficam fora das entradas fiscalizadas. [bin/relato_prova_no_commit.sh:8-12] [bin/hook_stop_fila1.py:1830-1862] [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246-261] [bin/tests/test_hora_da_secao_nao_e_futura.sh:33-115]

4. **Inventario.** Adaptar a resolucao das referencias da GRADE aos caminhos diarios. Atualizar as referencias efetivamente deslocadas preservando identidade e prova.

   **RED:** referencia valida a uma linha com ID e evidencia, deslocada para outro arquivo. Hoje o resolvedor consulta somente BACKLOG e RELATO vivo. [bin/gerar_inventario.py:376-430]

5. **Publicacao.** Incluir os dias na publicacao pelo raspador existente e preservar o acesso ao historico pelo espelho. Conferir a cobertura do gist.

   **RED:** arquivo diario omitido e arquivo diario com dado que exige raspagem. Hoje ambos ficam fora da lista explicita do publicador. [bin/relato.sh:226-262] [bin/raspar_publico.py:23-40] [bin/deploy_agendado.sh:46] [nao verificado]

6. **Virada documental.** Manter as ancoras, o topo vigente e o diario corrente. Mover registros respondidos e dias anteriores com data comprovada. Listar uma vez as pendencias antigas ainda vigentes, preservando as travas. Fechar o lote pelo marco.

   **RED de aceite:** comparar o multiconjunto de linhas originais antes/depois, incluindo repetidas e brancas. Hoje o vivo excede 6,5 MB na medida de producao. [x_1_aval.txt:1] [x_3_medida.txt:3]

### `leitores:`

- RC e colheita — `bin/rc_sem_colher.py:891-907`, `bin/colher_rc.py:94-133`.
- B3, DESPACHO e topo — `bin/disjuntor.py:1229-1356,4152-4185`, `bin/hook_stop_fila1.py:518-590`.
- Provas — `bin/hook_stop_fila1.py:1830-1862`, `bin/relato_prova_no_commit.sh:8-12`, `bin/relato.sh:69-76`.
- Registros e datas — `bin/tests/test_relato_guarda_pedido_de_patch.sh:261-329`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-115`.
- Inventario — `bin/gerar_inventario.py:376-430`.
- Publicacao — `bin/relato.sh:226-262`, `bin/raspar_publico.py:23-40`.

### `escritores:`

- Sessao — `.claude/skills/relato-e-pendentes/SKILL.md:15-18`.
- Vigia e delegados — `app/core/esteira_vigia.py:819-936`, `app/core/integrador_lote.py:649,743,757,768`.
- Disjuntor — `bin/disjuntor.py:309-357,2217-2322`.
- Colheita — `bin/colher_rc.py:142-168`.
- Disco — `bin/disco_estado.py:413-446`.
- Cortes e deploy agendado — `bin/gerar_cortes.py:114-152`, `bin/deploy_agendado.sh:31-46`.
- Publicador — `bin/relato.sh:243-262`.

As travas divergentes exigem que a movimentacao manual ocorra com escritores quiescentes e fotografia conferida imediatamente antes da aplicacao. [app/core/esteira_vigia.py:843-866] [bin/colher_rc.py:146-168]

### Petrea

O censo de 12/12 esta superado quanto a quem constroi.

- **Petrea permitida ao Codex**, com Opus final e APROVA-DIFF — `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, a skill em `.claude/`, `test_rc_sem_colher.sh`, `test_relato_prova_no_stop.sh`, `test_disjuntor.sh` e `test_b3_solta_sozinho.sh`. [bin/codex_pergunta.sh:323-358,406-416] [bin/tests/test_rc_sem_colher.sh:82] [bin/tests/test_relato_prova_no_stop.sh:12]
- **Residuo exclusivo do Opus construtor** — `bin/raspar_publico.py` e `bin/tests/test_relato_publica_claude_md.sh`, caso precisem ser alterados. [bin/codex_pergunta.sh:351-358] [bin/tests/test_relato_publica_claude_md.sh:3-15]

A classificacao final dos selos considera seu texto na base e no diff. [bin/codex_pergunta.sh:406-416]

### PROIBIDO

Apagar historico, inventar data, afrouxar juiz ou selo, mexer em PROMPTS/BACKLOG, criar cron, hook, instrumento ou lei nova. [x_1_aval.txt:1] [CLAUDE.md:197-208]

### PRONTO

- Leitores compativeis pousados antes da movimentacao.
- Conservacao integral das linhas e das evidencias, com reversao pelo lote identificado.
- RELATO abaixo de 200 KB.
- Medida comparavel de commits exclusivamente de docs por dia antes e depois. [nao verificado]
- Juiz de RC observado por 24 h com zero falso positivo.

[x_1_aval.txt:1]

**Veredito:** recomenda-se a adaptacao dos leitores **(b)**. A dieta manual pode antecipar parte do beneficio, desde que preserve os registros exigidos. O aceite integral permanece [nao verificado]. [bin/gerar_inventario.py:376-401] [app/docs/BACKLOG.md:1957]

## 27/12 01:48 · sessao 4ef61af6ba01 · - · - · origem=Ronald (tmux)

- **Mudança confirmada desde 12/12:** `fabricante.sh` foi retirado na LIMPEZA-1, cujo pouso está registrado. As duas chamadas antigas deixam o censo. [app/docs/RELATO.md:8672,8678,10388,10432] [nao verificado]
- **Leitor novo:** `gerar_inventario.py` abre o RELATO inteiro, resolve referências por número de linha e confirma o ID da obra. A rotação desloca inclusive linhas retidas e pode perder evidências de estado e rito. Não existe janela de dias que preserve esse contrato. É chamado pelo timer com `--grade-publicada`, uma leitura por execução que chega à derivação. [bin/gerar_inventario.py:376–430,442–466,698–716] [bin/relato.sh:175–176] Exemplo de referência na Grade: [app/docs/GRADE-MESTRA.json:743]. Perda efetiva adicional à obsolescência já existente das referências [nao verificado]. [nao verificado]
- **Escritores restantes:** cortes, deploy agendado, disco e esteira conservam os contratos do censo, inclusive travas divergentes. Cada operação lê o arquivo integral. Cortes e deploy regravam fora da trava comum. Disco faz uma leitura/rodada do timer. Esteira e integrador fazem leituras por evento, com timers de cinco minutos. [bin/gerar_cortes.py:114–152] [bin/deploy_agendado.sh:31–46,68–77] [bin/disco_estado.py:413–446,461–474] [app/core/esteira_vigia.py:108–113,839–936,1576–1646] [app/core/integrador_lote.py:649,743,757,768] [bin/hasner-esteira.timer:7] [bin/hasner-integrador.timer:6] [nao verificado]
- **Mudança da pétrea:** `FECHADA` tem doze itens e selos de `bin/tests/` que nomeiam qualquer deles na base ou na worktree. Somente `deploy.sh`, `raspar_publico.py` e selos que num dos textos nomeiam exclusivamente residuais seguem fechados ao Codex. O restante da pétrea, incluindo CLAUDE.md e .claude/ da raiz, aceita Codex construtor, com mão única e APROVA-DIFF final. [bin/codex_pergunta.sh:323–358,406–416,963] [nao verificado]
- **Selos pétreos pertinentes:** RC, Stop/prova, B3 e parei. [bin/tests/test_rc_sem_colher.sh:3,82,96] [bin/tests/test_relato_prova_no_stop.sh:12] [bin/tests/test_disjuntor_b3cx.sh:2] [bin/tests/test_b3_solta_sozinho.sh:13,25] [bin/tests/test_parei_estaciona_so_a_obra.sh:6,175]. `test_relato_publica_claude_md.sh` nomeia exclusivamente raspador e fica com Opus. [bin/tests/test_relato_publica_claude_md.sh:3,9,15]

## 27/12 01:48 · sessao 6163682d2230 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutante e suíte | onde: app/chamados/tests/test_resolver_lista_autoridades.py:382

- **Q-1:** busca antecipada dos IDs das disputas, com filtro pelas duas colunas da tabela de perguntas. Preservados `q_vivas`, ordenação, `select_related` e `prefetch_related`. O leitor de competências também usa os IDs das disputas. `app/chamados/juizes.py:2680`, `app/chamados/juizes.py:2724`.
- **Q-2:** vínculos válidos desde 10/10/2026, incluindo as pessoas criadas nos testes de custo. O cenário noturno reutiliza o vínculo existente. `app/chamados/tests/test_resolver_lista_autoridades.py:28`.

### Conferência das 14 montagens por leitura

A porta continua sendo `ChamadoColaborador.criar`. Os vínculos atendem ao predicado de `motivo_do_veto`, com horários distintos de início e fim. `app/chamados/models.py:1157`, `app/ponto/services/furos_vetados.py:30`, `app/escala/regua_defesa.py:16`.

| Teste | Por que a montagem atende à porta | [nao verificado]
|---|---|
| `test_1_1` | Vínculo diurno e célula com DNA correspondente. Batida X posterior à abertura. `app/chamados/tests/test_resolver_lista_autoridades.py:95` |
| `test_1_2` | Régua noturna instalada antes da abertura, reutilizando o vínculo. Batidas e retratação preservadas. `app/chamados/tests/test_resolver_lista_autoridades.py:104` |
| `test_1_3` | Vínculo vigente nos três dias e destinos compatíveis com as datas das perguntas. `app/chamados/tests/test_resolver_lista_autoridades.py:142` |
| `test_1_8` | Vínculo cobrindo novembro e dezembro. `app/chamados/tests/test_resolver_lista_autoridades.py:215` |
| `test_1_9` | Vínculos vigentes, carimbo de identidade e ausência preservados. `app/chamados/tests/test_resolver_lista_autoridades.py:226` |
| `test_1_10` | Régua válida, duas perguntas distintas e resposta permitida pelas opções. `app/chamados/tests/test_resolver_lista_autoridades.py:246` |
| `test_1_11` | Régua válida antes da emissão e dos registros de aparelho. `app/chamados/tests/test_resolver_lista_autoridades.py:260` |
| `test_blocos_do_mes` | Vínculos cobrindo outubro e dezembro para todas as pessoas. `app/chamados/tests/test_resolver_lista_autoridades.py:279` |
| `test_frase_de_uma_ponta` | Vínculo vigente nos dois dias, com batida posterior à emissão. `app/chamados/tests/test_resolver_lista_autoridades.py:303` |
| `test_avulso_so_para_frase` | Ambas as pessoas possuem escala e respostas válidas. `app/chamados/tests/test_resolver_lista_autoridades.py:316` |
| `test_historico_com_corte` | Vínculos vigentes em 23/12, mantendo os instantes das batidas e do corte. `app/chamados/tests/test_resolver_lista_autoridades.py:333` |
| `test_recorte_vivas` | Régua válida para a pergunta datada e emissão pela porta antes de simular a legada. `app/chamados/tests/test_resolver_lista_autoridades.py:357` |
| `test_custo_da_pagina` | Cada uma das 50 pessoas recebe vínculo cobrindo os dois meses. `app/chamados/tests/test_resolver_lista_autoridades.py:420` |
| `test_custo_motivos_mistos` | Vínculos com postos das respectivas empresas e vigência nos dias utilizados. `app/chamados/tests/test_resolver_lista_autoridades.py:467` |

Confirmação em execução dos 14 testes [nao verificado]. [nao verificado]

### Conta de consultas

- A busca de candidatas passa de duas para três consultas quando há perguntas, incluindo o prefetch. `app/chamados/tests/test_resolver_lista_autoridades.py:408`.
- Com 1 ou 50 pessoas em um mês, `F + 1 + B`. Em dois meses, até `F + 1 + 2B`. `F` representa as consultas fixas anteriores e `B`, as consultas por bloco. `app/chamados/tests/test_resolver_lista_autoridades.py:456`.
- Mantidos os limites do teste de motivos mistos, com cobrança de exatamente uma busca de disputas por página. `app/chamados/tests/test_resolver_lista_autoridades.py:499`.

### RED e mutante

O RED compara a consulta antiga com a nova em conteúdo e ordem, incluindo os quatro tipos de relacionamento e o chamado sem disputa. Na BASE, a condição SQL contém `disputa.chamado_id`. `app/chamados/tests/test_resolver_lista_autoridades.py:382`.

**Mutante Q-1:** substituir `Q(disputa_id__in=disputas)` por `Q(disputa__chamado_id__in=ids)`. As asserções da condição SQL devem derrubá-lo. `app/chamados/tests/test_resolver_lista_autoridades.py:405`, `app/chamados/tests/test_resolver_lista_autoridades.py:417`.

AST dos dois arquivos e `git diff --check` concluídos sem erros. Suíte, RED executado, mutante e desempenho em produção [nao verificado]. [nao verificado]

_7314 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
