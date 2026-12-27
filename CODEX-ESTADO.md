# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 02:53** · publicado em **27/12/2026 03:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 02:53 · sessao a62e020ccb99 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/templates/core/partials/_supervisores_script.html:201

## Decisões construídas

- **B1** — O seletor de praça entra na releitura. A praça escolhida permanece enquanto existir no seletor atualizado. `app/templates/core/partials/_supervisores_quadros.html:70`, `_supervisores_script.html:217-219`. Teste `app/core/tests/test_smoke_supervisao_campo.py:626`.
- **B2** — A resolução do perfil foi extraída de `get_perfil` e compartilhada com a tela, com carregamento em lote. `app/colaboradores/mixins.py:145-172`, `app/core/views_supervisao_campo.py:52-65,80-83,120`. Testes `app/core/tests/test_supervisao_campo.py:296,367,383` e `app/colaboradores/tests/test_ligacao_conta.py:601,641`.
- **F1** — Cancelar devolve o foco ao seletor da conta. `_supervisores_script.html:318-323`. Teste `test_smoke_supervisao_campo.py:790`. [nao verificado]
- **F2** — A releitura conserva a criação aberta, a conta disponível e a busca. Fecha quando a conta é ocupada ou a criação é gravada. `_supervisores_script.html:182,214-230`. Teste `test_smoke_supervisao_campo.py:945`. [nao verificado]
- **F3** — Removido `data-nome` das pessoas. Os testes leem o texto exibido. `_supervisores_pessoas.html:3`, `test_supervisao_campo.py:26-47,161-177`, `test_smoke_supervisao_campo.py:392`. [nao verificado]
- **F4** — `pedir` recebe prazo de 60 segundos. `_supervisores_script.html:156-157`. Teste `test_smoke_supervisao_campo.py:857`. [nao verificado]

## RED previsto por leitura

| Regra | Motivo da falha na Base |
|---|---|
| B1 | Litoral permanece no seletor depois da desativação do último posto. Os postos de Curitiba continuam excluídos. `test_smoke_supervisao_campo.py:661-678` |
| B2 | Os casos inativo, sem setor, DP criado pelo cadastro e contas em lote recebem `Sem setor`. `test_supervisao_campo.py:296-418` |
| F1 | O botão cancelado perde a visibilidade sem devolver o foco. `test_smoke_supervisao_campo.py:204-210` |
| F2 | A releitura fecha a criação mesmo com a conta disponível. `test_smoke_supervisao_campo.py:395-413` |
| F3 | O atributo eliminado ainda existe na Base. `test_supervisao_campo.py:172,177` |
| F4 | A requisição pendente não recebe sinal de aborto e a gravação permanece inerte. `test_smoke_supervisao_campo.py:34-38,339-357` |

## Mutantes a plantar pelo Code

Todos os trechos **antes** correspondem à cura entregue.

**B1 — retirar a praça da troca de regiões.** `_supervisores_quadros.html:70`

Antes

```html
<select data-regiao="pracas" data-filtro-praca aria-label="Praça" style="max-width:100%;">
```

Depois

```html
<select data-filtro-praca aria-label="Praça" style="max-width:100%;">
```

Adversarial da escolha manual em `_supervisores_script.html:218-219`.

Antes

```javascript
if (!Array.from(praca.options).some(opcao => opcao.value === estado.praca)) estado.praca = '';
praca.value = estado.praca;
```

Depois

```javascript
estado.praca = praca.value;
```

**B2 — omitir o perfil oficial.** `app/core/views_supervisao_campo.py:65`

Antes

```python
perfis[conta.pk] = f'{rotulos_perfil.get(perfil, perfil)} (sem setor)'
```

Depois

```python
perfis[conta.pk] = 'Sem setor'
```

Adversarial de consulta por conta em `app/core/views_supervisao_campo.py:64`.

Antes

```python
perfil = perfil_com_competencias(conta, competencias[conta.pk])
```

Depois

```python
perfil = perfil_com_competencias(conta, competencias_por_usuario([conta.pk])[conta.pk])
```

O teste de crescimento compara 2 e 20 contas livres e ligadas. `test_supervisao_campo.py:383-418`. [nao verificado]

**F1 — retirar a devolução do foco.** `_supervisores_script.html:322-323`

Antes

```javascript
alvo.hidden = true;
conta.focus({preventScroll: true});
```

Depois

```javascript
alvo.hidden = true;
```

**F2 — fechar a criação em toda releitura.** `_supervisores_script.html:222`

Antes

```javascript
if (criacaoAberta && (!contaEscolhida || (conta && Array.from(conta.options).some(opcao => opcao.value === contaEscolhida)))) {
```

Depois

```javascript
if (false) {
```

Adversarial da conta que saiu da lista, no mesmo sítio.

```javascript
if (criacaoAberta) {
```

**F3 — restaurar o atributo órfão.** `_supervisores_pessoas.html:3`

Antes

```html
<div data-pessoa="{{ pessoa.pk }}" style="display:flex;gap:6px;align-items:center;padding:5px 10px;border-top:1px solid #f1f5f9;">
```

Depois

```html
<div data-pessoa="{{ pessoa.pk }}" data-nome="{{ pessoa.nome }}" style="display:flex;gap:6px;align-items:center;padding:5px 10px;border-top:1px solid #f1f5f9;">
```

**F4 — retirar o prazo.** `_supervisores_script.html:157`

Antes

```javascript
const resposta = await fetch(url, {credentials: 'same-origin', ...opcoes, signal: AbortSignal.timeout(60000)});
```

Depois

```javascript
const resposta = await fetch(url, {credentials: 'same-origin', ...opcoes});
```

## Lote 5

A leitura ultrapassada continua descartada antes da troca de regiões. A promessa compartilhada continua resolvida ou recusada pela leitura mais recente. A gravação ainda aguarda essa promessa antes de liberar a tela. `_supervisores_script.html:189-239`. O adversarial existente permanece em `test_smoke_supervisao_campo.py:886`.

## Conferência pendente

- HEAD conferido pelo hash informado. Diff restrito aos oito arquivos autorizados.
- Sintaxe Python conferida por AST e `git diff --check` concluído.
- RED, mutantes, consultas efetivas, Chromium e suíte [nao verificado]. [nao verificado]
- Sintaxe JavaScript por Node e referência a `_js_resolver.html` [nao verificado].
- Dados de produção e tempos comparativos [nao verificado].

LEI-AKITA | padrao=Single Source of Truth | perfil em `app/colaboradores/mixins.py:150`, universo de praças em `app/core/views_painel_campo.py:109-119` e seletor atualizado em `_supervisores_script.html:217-219` | certificação pendente do Code e opus.

## 27/12 02:45 · sessao fba2fd950fb1 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, suíte e verificação Opus | onde: app/folha/tests/test_gestao_txt.py:177

## Entrega A2.2

Construção nos seis arquivos autorizados, sobre a BASE `08c888fe0db2127576435b7ad9214ee7b62a63be`. A conferência estática por AST e `git diff --check` passou. Certificação funcional [nao verificado].

| Decisão | Implementação | Prova escrita |
|---|---|---|
| D1 | Mesmas portas, `app/folha/views.py:167` | R4 |
| D2 | Guardas de acesso, `app/folha/views.py:126` | R1 |
| D3 | Gaveta com endereço canônico, `app/folha/views_gestao.py:134` | R1, R8 |
| D4 | Prévia tardia, `app/folha/views.py:435` | R2, R9 |
| D5 | Formulário e PDFs, `app/folha/views.py:532` | R2 |
| D6 | Envelope de volta validado, `app/folha/views.py:135` | R3, R6 |
| D7 | Download, feedback e recusas, `app/templates/folha/gestao.html:42` | R8 |
| D8 | Sequência financeira conservada, `app/folha/views.py:215` | R4, R5 |
| D9 | Pontos de cruzamento com a PILHA, `app/folha/views.py:247`, `:256`, `:289` | R4 |
| D10 | Encaixe posterior conforme x_2. Diff da PILHA [nao verificado] | R4 |
| D11 | Atalho construído com o recorte disponível, `app/folha/views_gestao.py:127` | R9, R10 |

## Diff da porta mensal

| BASE | Cópia |
|---|---|
| Entrada e sanitização, linhas 139–151 | `app/folha/views.py:167–202` |
| Recusa especial de HE, linhas 274–275 | `app/folha/views.py:314–331` |
| Resposta de download, linhas 303–319 | `app/folha/views.py:358–381` |

Comparei literalmente os trechos financeiros da trava de entrega até a montagem e da validação do layout até o registro do TXT. Ambos permanecem idênticos à BASE. `app/folha/views.py:215`, `:312`, `:333`, `:354`.

## RED e mutantes

Falhas esperadas por leitura da BASE. Execução dos REDs e morte dos mutantes [nao verificado].

| RED | Falha esperada na BASE | Mutante |
|---|---|---|
| [R1](app/folha/tests/test_gestao_txt.py:177) | Atalho navega para Exportar | Retirar uma permissão ou aceitar Todas |
| [R2](app/folha/tests/test_gestao_txt.py:224) | Prévia na gaveta ausente | Pré-calcular na abertura, limitar ao recorte pessoal ou ocultar retidos |
| [R3](app/folha/tests/test_gestao_txt.py:262) | Recusa volta a Exportar | Dispensar carimbo, trocar competência ou devolver fragmento |
| [R4](app/folha/tests/test_gestao_txt.py:303) | Formulário da gaveta ausente | Ler gravado, filtrar pessoas, alterar rubrica, ordem, CRLF ou aprovação com turno aberto |
| [R5](app/folha/tests/test_gestao_txt.py:359) | Geração pela gaveta ausente | Sobrescrever histórico, alterar nome ou duplicar registro |
| [R6](app/folha/tests/test_gestao_txt.py:383) | Parâmetro inválido não devolve a Folha | Aceitar envelope externo, seleção adulterada ou fragmento |
| [R7](app/folha/tests/test_gestao_txt.py:441) | Recusa especial volta à Exportação | Oferecer geração sem elegíveis ou perder links da HE |
| [R8](app/folha/tests/test_smoke_gestao_folha.py:837) | Atalho sai da Folha | Duplicar POST, perder nome do arquivo, redirecionar incorretamente ou substituir a página pela recusa |
| [R9](app/folha/tests/test_gestao_folha.py:977) | Acionamento tardio na gaveta ausente | Pré-carregar a prévia em `_atalhos` |
| [R10](app/folha/tests/test_gestao_txt.py:462) | Percurso pela gaveta ausente | Acionar Recalcular ou Reavaliar vazios |

## Conservação financeira

R4 extrai os formulários reais, fixa o relógio e usa rollback entre as duas gerações. Exige igualdade linha a linha e byte a byte, hash, matrícula, rubricas, faltas, aprovações, valores gravados, registros, carimbo e auditoria. Há também um caso pela apuração real. `app/folha/tests/test_gestao_txt.py:303`, `:348`.

Resultados efetivos [nao verificado].

## Custo

Conta prevista pela leitura da A2.1, com `Q` representando as consultas da tela fechada. O atalho utiliza a lista de empresas já carregada. `app/folha/views_gestao.py:127`.

| Estado | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Fechada | Q | Q |
| Motivo aberto | Q | Q |
| Pessoa aberta | Q+1 | Q+1 |

SQL e tempos efetivos da tela, prévia, polling e POST [nao verificado]. Instrumentação em `app/folha/tests/test_gestao_folha.py:977` e `app/folha/tests/test_gestao_txt.py:462`.

## Navegador

A prova utiliza respostas do Client com corpos e cabeçalhos reais, servidas ao Chromium por uma fixture HTTP local. Inclui download e conferência do arquivo em disco, paginação, dupla submissão, recusas e falhas de transporte. `app/folha/tests/test_smoke_gestao_folha.py:837`.

| Casca | Largura | Resultado |
|---|---:|---|
| base.html | 1366 | [nao verificado] |
| base.html | 1920 | [nao verificado] |
| base_app.html | 1366 | [nao verificado] |
| base_app.html | 1920 | [nao verificado] |

**LEI-AKITA:** origem=portas mensais existentes, testemunha=app/folha/views.py:261 e :435, RED=app/folha/tests/test_gestao_txt.py:303, juízes novos=0, geradores novos=0, escritores novos=0, padrão=fonte única.

Pendente a certificação pelo Code e pelo Opus verificador, conforme `CLAUDE.md:175`.

## 27/12 02:43 · sessao b1bb2783f9dd · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e opus verificar | onde: app/core/tests/smoke_processo.py:80

### Decisões entregues

- **D-1** — Espera após o sinal final, inclusive na falha de partida. `smoke_processo.py:62,80`. Testes em `test_smoke_processo_prazo.py:139,150`. [nao verificado]
- **D-2** — Leitura de `pgrp`, estado e número de threads em `/proc`, com tratamento de desaparecimento e nomes com parênteses. `smoke_processo.py:85`. Testes em `test_smoke_processo_prazo.py:222,249`. [nao verificado]
- **D-3** — Teto independente de 5 s, com diagnóstico de cenário, PID, nome e estado. `smoke_processo.py:106`. Teste em `test_smoke_processo_prazo.py:161`. [nao verificado]
- **D-4** — Preservação da exceção original, encadeando eventual falha da espera. `smoke_processo.py:73,117`. Testes em `test_smoke_processo_prazo.py:181,206`. [nao verificado]
- **D-5** — Consulta repetida ao grupo até sua morte ou vencimento do teto. `smoke_processo.py:112`. Testes em `test_smoke_processo_prazo.py:139,150,161`. [nao verificado]
- **D-6** — Selo exige a espera incondicional após o sinal. `test_selo_smoke_processo.py:1027,1038`. Testes em `test_selo_smoke_processo.py:2266,2277`. [nao verificado]
- **D-7** — Igualdade integral atualizada com os dois campos vazios. `test_smoke_feriado_encerramento.py:137`.

### REDs previstos na BASE

| Teste | Motivo previsto da falha | [nao verificado]
|---|---|
| Veredito, `test_smoke_processo_prazo.py:139` | Descendente permanece vivo quando a porta devolve. |
| Prazo, `test_smoke_processo_prazo.py:150` | A exceção sobe enquanto o descendente permanece vivo. |
| Teto, `test_smoke_processo_prazo.py:161` | A porta devolve sem a `AssertionError` esperada. |
| Communicate, `test_smoke_processo_prazo.py:181` | A exceção do prazo substitui o erro original. |
| Prazo e erro da espera, `test_smoke_processo_prazo.py:206` | Falta a causa esperada da exceção. |
| Zumbis, `test_smoke_processo_prazo.py:222` | A consulta obrigatória a `/proc` não ocorre. |
| Zumbi com thread viva, `test_smoke_processo_prazo.py:249` | Falta a `AssertionError` esperada. |
| Selos, `test_selo_smoke_processo.py:2266,2277` | As chamadas de espera exigidas estão ausentes. |

Todos os REDs estão **[nao verificado]**. Os sinais tardios têm uma barreira por evento para que o RED não dependa da corrida dos 300 ms (`test_smoke_processo_prazo.py:99`).

### Mutantes a plantar

**D-1 e D-5** — `smoke_processo.py:79`. Remover a espera após o sinal.

Antes:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                _espera_grupo(processo.pid, cenario)
```

Depois:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
```

**D-2** — `smoke_processo.py:91,96,99`. Plantar separadamente os defeitos de leitura.

```diff
-            cabecalho, _, cauda = (pasta / 'stat').read_bytes().rpartition(b')')
+            cabecalho, _, cauda = (pasta / 'stat').read_bytes().partition(b')')
```

```diff
-        if int(campos[2]) != grupo:
+        if False:
```

```diff
-        if estado == b'X' or (estado == b'Z' and int(campos[17]) <= 1):
+        if estado in (b'X', b'Z'):
```

Para o desaparecimento:

```diff
-            continue  # O processo morreu entre listar e ler.
+            raise
```

**D-3** — `smoke_processo.py:114`. Apagar a falha por vencimento do teto.

```diff
-                raise AssertionError(f'Grupo ainda vivo no cenário {cenario} (pid, nome, estado): {vivos}')
+                return
```

**D-4** — `smoke_processo.py:73,120`. Plantar separadamente a substituição do erro original.

```diff
-                if (expirou.is_set() or monotonic() - inicio >= limite_s) and sys.exception() is None:
+                if expirou.is_set() or monotonic() - inicio >= limite_s:
```

```diff
-        raise erro_original from erro_espera
+        raise
```

**D-6** — `test_selo_smoke_processo.py:2266`. As fontes adversariais removem a espera, antecipam-na ao sinal e colocam-na em ramo condicional.

Antes:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                _espera_grupo(processo.pid, cenario)
```

Depois:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                if opcao:
                    _espera_grupo(processo.pid, cenario)
```

A remoção da espera na falha de partida também está coberta em `test_selo_smoke_processo.py:2277`.

**D-7** — `test_smoke_feriado_encerramento.py:138`. Reverter a expectativa ao resultado anterior.

```diff
-                        'pronto': True, 'motivo': None, 'errosConsole': [], 'recursosBloqueados': [],
+                        'pronto': True, 'motivo': None,
```

### Entrega

Quatro arquivos autorizados alterados. Leitura sintática e `git diff --check` concluídos. Suite, navegador, REDs e mutantes **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/core/tests/smoke_processo.py:80, testemunha=app/core/processo_grupo.py:9, RED=app/core/tests/test_smoke_processo_prazo.py:139, quem-mais-le=app/core/tests/test_smoke_chromium.py:139 e app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:567, juizes novos=0, padrao=n/a (instrumento).

## 27/12 02:40 · sessao e409170cf31e · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | fila 5 | commit d23539f22c89104fada56e3ce13ffd7640290990 | proximo: volta 1 | onde: app/core/views_supervisao_campo.py:40

## BLOQUEIOS

**B1 — Exposição de nomes fora do escopo da conta.** O quadro de permissões permite conceder `gerir_usuarios` a um setor de Supervisão. O juiz de visibilidade restringe essa conta à empresa do setor, mas a Gestão de campo envia os nomes de todas as equipes no HTML. A busca e o Histórico também consultam universos sem esse recorte. `app/core/views_quadro.py:23-45`, `app/colaboradores/mixins.py:239-263`, `app/core/views_supervisao_campo.py:40-49,120-124`, `app/core/views_painel_campo.py:65-79`, `app/templates/core/partials/_supervisores_quadros.html:80`.

RED necessário: duas empresas, usuário de Supervisão de uma delas com `gerir_usuarios`. Conferir página, busca e Histórico, preservando a permissão exigida pelo aval.

**B2 — O conserto da praça é parcial.** Abra a Gestão de campo filtrada por uma praça, desative seu último posto vazio em outra aba e grave uma troca de conta na primeira. O servidor normaliza a praça desaparecida, mas a releitura conserva o seletor e o estado antigos. O quadro fica vazio mesmo havendo postos disponíveis. `app/colaboradores/views.py:1066-1084`, `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_quadros.html:70-73`, `app/templates/core/partials/_supervisores_script.html:212-218`.

RED necessário: estender `test_endereco_antigo_normaliza_praca_e_estado` para conferir o seletor e os resultados depois da releitura. `app/core/tests/test_smoke_supervisao_campo.py:579`.

**B3 — Perdeu-se o clique no supervisor dentro do posto.** O aval anterior preservava esse acesso ao dia a dia. Na página nova, abra uma praça com supervisor e clique no nome dele dentro do posto. O nome virou texto sem ação. `app/docs/CORTES.md:1908`, `app/templates/core/partials/_supervisores_quadros.html:82`, `app/templates/core/partials/_supervisores_script.html:277-282`.

RED necessário: restaurar a conferência do clique dentro do posto em `test_o_supervisor_continua_abrindo_o_dia_a_dia`, que agora procura o botão em qualquer lugar da página. `app/core/tests/test_painel_campo_postos.py:154-158`.

## FILA

- F1 — GESTAO-DE-CAMPO-PAGINA-UNICA: cancelar escolha de conta esconde o botão focado sem devolver o foco. `app/templates/core/partials/_supervisores_script.html:304-308`.
- F2 — GESTAO-DE-CAMPO-PAGINA-UNICA: releitura vinda da gaveta interrompe a escolha de uma nova conta. `app/templates/core/partials/_supervisores_script.html:215-234`.
- F3 — GESTAO-DE-CAMPO-PAGINA-UNICA: atributo `data-nome` da escolha de pessoas ficou sustentado apenas pelos testes. Limpeza L-111. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/core/tests/test_supervisao_campo.py:155,159`.
- F4 — GESTAO-DE-CAMPO-SUPERVISORES-SALDO: leitor antigo de visibilidade usa vínculos ativos diretamente, enquanto o dono oficial desempata vínculos concorrentes. `app/colaboradores/mixins.py:223-226`, `app/colaboradores/services/estrutura.py:148-163`.
- F5 — GESTAO-DE-CAMPO-PAGINA-UNICA: requisição sem resposta mantém a gravação bloqueada sem prazo local de recuperação. `app/templates/core/partials/_supervisores_script.html:153-198`.

## RESPOSTAS 1–10

**1. AVAL.**
- (1) Página única, largura cheia, endereços antigos, barra e Histórico atendidos. (2) Empresa, equipe, turno, busca e agrupamento atendidos, ressalvados B1–B3. `app/core/views_painel_campo.py:85-124`, `app/templates/core/painel_campo.html:6-20`, `app/templates/core/partials/_supervisores_quadros.html:65-85`.
- (3) Elegibilidade, conta livre, recusa, motivos e legado preservado atendidos. (4) Excluir na linha com destino vazio e sem Desfazer atendido. `app/colaboradores/services/estrutura.py:214-237,340-367,431-448`, `app/templates/core/partials/_supervisores_script.html:263-273,313-314`.
- (5) Frase e confirmação explícita atendidas. (6) Histórico, detalhe, retorno e PDF atendidos, ressalvados B1 e B3. Pronto tem roteiro nas duas larguras e cascas. Medida comparativa de tempo e registro de cobertura temporária [nao verificado]. `app/templates/core/partials/_supervisores_script.html:302-328`, `app/core/views_painel_campo.py:152-177`, `app/core/tests/test_smoke_supervisao_campo.py:675-707`.

**2. Três consertos.** Praça parcial pelo B2. Preservação do lado corrigida na classe, inclusive busca combinada com praça. Releitura compartilhada resolve pela mais recente, incluindo erro e ordem invertida, com a ressalva F5. `app/templates/core/partials/_supervisores_script.html:34-51,204-225,309,411-417`, `app/core/tests/test_smoke_supervisao_campo.py:556,800`.

**3. Concorrência.** As cinco operações usam transações e ordem de postos por PK, depois ligações por PK. A troca relê a ligação nova e Excluir trava origem e destino. Nenhum impasse ou gravação parcial identificado nesses caminhos. A reativação do legado sem conta segue o resultado aceito na triagem. `app/colaboradores/services/estrutura.py:195-242,369-388,431-448`, `app/core/views_supervisao_campo.py:217-257`, `app/colaboradores/tests/test_ligacao_conta.py:346-547`.

**4. Escritores e leitores.** Dono e ligação têm escritor único em `estrutura`; gaveta, campo e Histórico usam suas portas. Motivo usa o mesmo juiz na lista e na recusa. Praça e estado passam por `filtro.ler`. Turno vem de `gaveta_posto.equipes` e `turnos_abertos_de`. Divergência preexistente de visibilidade em F4. `app/core/portas.py:462-463`, `app/core/views_supervisao_campo.py:23-90`, `app/core/views_painel_campo.py:109`, `app/colaboradores/services/gaveta_posto.py:28-36`.

**5. Histórico.** Preserva `atos.dia_a_dia`, agrupamento, contagem, PDF e permissão nominal. Retorno conserva dia e busca da lista. Rotas anteriores continuam presentes. B1 afeta o escopo e B3 perdeu um chamador. `app/core/views_painel_campo.py:65-79,92-101,126-177`, `app/core/urls.py:45-60`.

**6. Números.** Equipe usa ativos do posto cadastral, turno usa o leitor oficial em lote, posto inativo fica fora e dono duplicado desempata pelo maior PK válido. Com gente e totais de praça somam o recorte recebido. Não identifiquei segunda conta de turno ou equipe. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/colaboradores/services/estrutura.py:148-163`, `app/templates/core/partials/_supervisores_script.html:34-58,92-96`.

**7. Tela.** Gravação repetida é travada, confirmação precede Excluir, erro de releitura recebe aviso e foco. Persistem B2, B3 e F1–F5. A gaveta genérica desta cópia ainda aceita resposta atrasada. Sua cura na junção com GAVETA fica para a leitura própria. `app/templates/core/partials/_supervisores_script.html:166-225,263-273`, `app/templates/core/_drawer_generico.html:20-39`.

**8. Permissão e dado pessoal.** Rotas de leitura e gravação conferem `gerir_usuarios`, gravações cobram POST e CSRF. Gaveta do posto exige suas duas permissões. Escapamento por template, `escapejs`, `textContent` e `new Option` conferido. Escopo nominal bloqueado por B1. `app/core/views_supervisao_campo.py:129-146,242-257`, `app/core/views_painel_campo.py:85-87,152-170`, `app/colaboradores/views.py:707-711`, `app/templates/core/partials/_painel_campo_abrir.html:1`.

**9. Desempenho.** Carga de equipe, contas, competências e atividade ocorre em lote. Existem testes de consultas com crescimento de postos, supervisores e Histórico. O HTML das opções de contas cresce com supervisores × contas livres. Tempo comparativo real [nao verificado]. `app/core/views_supervisao_campo.py:40-90`, `app/core/tests/test_supervisao_campo.py:391-431`, `app/core/tests/test_painel_campo.py:756-795`, `app/templates/core/partials/_supervisores_linha.html:9-10`.

**10. Testes.** Enfraquecimento comprovado em B3. Os testes de busca que passaram a conferir atributos têm cobertura complementar no Chromium. Nas classes tocadas conferidas, não identifiquei montagem de classe filha herdando classe congelada. `app/core/tests/test_painel_campo_postos.py:110-124,154-158`, `app/core/tests/test_smoke_supervisao_campo.py:517-621`, `app/core/tests/test_supervisao_campo.py:39-43,112-113,434-435`.

## NAO VERIFICADO

- O anexo x_7_provas.txt:2 informa suite inteira verde, 22.128 testes. Execução independente, mutantes dos lotes 1–3 e REDs dos bloqueios acima [nao verificado]. [nao verificado]
- Contas livres em produção por perfil antes da construção, desempenho comparativo na árvore de pouso e integração com GAVETA e CENTRAL-DE-ACAO-LISTA [nao verificado]. [nao verificado]
- A cópia fornecida não contém metadados Git acessíveis. Identidade independente do hash [nao verificado].

## 27/12 02:40 · sessao bd28e0aa04b2 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit d23539f22c89104fada56e3ce13ffd7640290990 | proximo: volta 1 | onde: app/templates/core/partials/_supervisores_script.html:212

## BLOQUEIOS

**B1 — A correção da praça não cobre a releitura.** Abra pelo endereço `?praca=A`, desative o último posto dessa praça em outra janela e ligue uma conta pela Gestão de campo. O servidor normaliza a praça para vazia, mas a releitura conserva o seletor antigo e `estado.praca=A`. A tela continua presa numa praça inexistente no universo atual. `app/colaboradores/views.py:1066`, `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:33-40,212-219`.
- **RED proposto:** ampliar `app/core/tests/test_smoke_supervisao_campo.py:579` com essa sequência, exigindo a atualização do seletor e dos postos exibidos.

**B2 — O perfil solicitado no item (3) não aparece para toda conta elegível.** Crie uma conta pelo cadastro com perfil DP numa instalação sem setor DP ativo. A conta é criada como staff, com o perfil escolhido, mas aparece em + Supervisor como “Sem setor”. O leitor oficial ainda reconhece o perfil legado `dp_rh`. O teste atual consagra a omissão. `app/core/views_usuarios.py:35-59,262-304`, `app/colaboradores/mixins.py:154-176`, `app/core/views_supervisao_campo.py:52-63,110-118`.
- **RED proposto:** ampliar `app/core/tests/test_supervisao_campo.py:279` criando a conta pela rota de cadastro e cobrando a identificação do seu perfil efetivo.

## FILA

- **F1 — GESTAO-DE-CAMPO-PAGINA-UNICA:** cancelar a escolha da conta esconde o botão focado sem devolver o foco ao seletor. `app/templates/core/partials/_supervisores_script.html:304-308`.
- **F2 — GESTAO-DE-CAMPO-PAGINA-UNICA:** uma releitura da gaveta fecha + Supervisor durante a escolha. `app/templates/core/partials/_supervisores_script.html:215-240`.
- **F3 — GESTAO-DE-CAMPO-PAGINA-UNICA:** `data-nome` das pessoas perdeu o leitor de produção. Sobram consumidores de teste. Limpeza de L-111 no mesmo commit, sem gastar volta. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/core/tests/test_supervisao_campo.py:155-159`, `app/core/tests/test_smoke_supervisao_campo.py:364`, `CLAUDE.md:172`.
- **F4 — GESTAO-DE-CAMPO-PAGINA-UNICA:** requisição que nunca termina conserva a tela inerte indefinidamente, até recarga manual. `app/templates/core/partials/_supervisores_script.html:155-198,201-225`.

## RESPOSTAS 1 A 10

**1. Aval e Pronto**
- (1) Página única, endereços, barra e cascas atendidos. (2) Empresa, equipe, turno, busca, agrupamento e Com gente implementados, com ressalva B1. `app/core/views_painel_campo.py:48-122`, `app/templates/core/partials/_supervisores_quadros.html:63-85`.
- (3) Elegibilidade, recusa, troca atômica, legado e motivo da gaveta atendidos, salvo B2. (4) Excluir na linha ignora destino inferior e suprime Desfazer. (5) Escolha exige confirmação. (6) Histórico, PDF e retorno implementados. `app/colaboradores/services/estrutura.py:340-447`, `app/templates/core/partials/_supervisores_script.html:177,263-333`, `app/core/views_painel_campo.py:151-185`.
- Pronto: roteiro nas duas larguras e cascas presente. Suite verde informada no anexo x_7. Medida comparativa de tempo e inventário de contas livres antes da construção [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:675-708`.

**2. Os três consertos.** Praça/estado corrigidos na entrada, com reincidência B1 após releitura. Lado preservado durante busca ou praça. Releitura ultrapassada compartilha o resultado da mais nova, inclusive falha. `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:48-51,201-225,309`.

**3. Dois cliques.** Dar, tirar conta, trocar, Excluir e Desfazer convergem na ordem postos por PK, ligações por PK. A troca relê a ligação substituta, e Excluir tem transação externa abrangendo os dois estados. Não encontrei inversão nesses caminhos. `app/colaboradores/services/estrutura.py:207-237,369-447`, `app/core/views_supervisao_campo.py:217-255`.
- A reativação de posto devolve o dono legado sem conta, conforme triagem aceita, com saída pela ligação ou Exclusão. `app/core/tests/test_supervisao_campo.py:546-579`.

**4. Escritores e leitores.**
- Dono: `_gravar_supervisao` escreve, `donos_dos_postos` lê. Gaveta e quadros usam as mesmas portas. O leitor legado de autorização por `PostoSupervisor` admite vínculos múltiplos, sem a resolução do dono atual. `app/colaboradores/services/estrutura.py:148-163,266-315`, `app/colaboradores/mixins.py:223-227`, `app/core/portas.py:462-463`.
- Conta: `ligar_conta` e `desligar_conta` escrevem. Quadros, Histórico e motivo leem as ligações. A validade vem de `contas_de_gestao`, inclusive a regra vigente que aceita staff sem setor. `app/colaboradores/services/estrutura.py:324-447`, `app/core/atos_de_gestao.py:599-655`.
- Praça: cadastro escreve e página lê. Estado do filtro vem do endereço e do navegador. Turno vem da porta oficial de batidas e do juiz em lote. `app/colaboradores/services/estrutura.py:35-82`, `app/core/views_painel_campo.py:109-119`, `app/ponto/registro_batida.py:171`, `app/colaboradores/services/gaveta_posto.py:28-36`.

**5. Histórico.** Preserva `atos.dia_a_dia`, linhas, números, PDF e `gerir_usuarios`. Endereços e chamadores permanecem resolvidos. O ramo da tabela antiga saiu. Órfão identificado em F3. `app/core/views_painel_campo.py:65-100,126-185`, `app/core/urls.py:45-60`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:242-252`.

**6. Números.** Equipe usa ativos do posto cadastral, excluindo pessoa sem posto. Dois vínculos de escala não duplicam a pessoa. Posto inativo fica fora. Praça, supervisor e Com gente agregam a mesma equipe publicada. `app/core/views_supervisao_campo.py:23-92`, `app/colaboradores/services/gaveta_posto.py:28-36`, `app/templates/core/partials/_supervisores_script.html:32-47,91-95`.

**7. Tela.** Confirmação de conta, foco das marcações, recusa de clique repetido e avisos de erro presentes. Persistem B1 e F1–F4. A correção de respostas atrasadas do drawer depende da junção com GAVETA. `app/templates/core/partials/_supervisores_script.html:68-84,165-225,300-333`, `app/templates/core/_drawer_generico.html:12-39`.

**8. Permissão e dados.** Rotas de dados e gravação mantêm `gerir_usuarios`, com POST e CSRF na escrita. Nomes escapados nos atributos, valores JavaScript e títulos. `app/core/views_painel_campo.py:85-87,151-169`, `app/core/views_supervisao_campo.py:130-145,242-255`, `app/templates/core/partials/_painel_campo_abrir.html:1`.
- O HTML entrega nomes da equipe de todos os postos a quem tem `gerir_usuarios`. Essa é a permissão global do aval. Eventual restrição adicional por empresa aplicável a essa população [nao verificado]. `app/core/views_painel_campo.py:104-110`, `app/templates/core/partials/_supervisores_quadros.html:80`, `app/colaboradores/mixins.py:238-263`.

**9. Desempenho.** Carregamentos em lote e testes de crescimento das consultas presentes, inclusive para o Histórico parcial. A comparação temporal contra a soma das abas antigas permanece [nao verificado]. `app/core/tests/test_supervisao_campo.py:391-430`, `app/core/tests/test_painel_campo.py:756-794`.

**10. Testes.** Os testes de concorrência conferem espera efetiva, estado final e trilha. Os três consertos têm adversariais. Não identifiquei montagem de filha por `setUpTestData` ou `setUpClass` herdada das classes decoradas examinadas. `app/colaboradores/tests/test_ligacao_conta.py:248-291,346-546`, `app/core/tests/test_smoke_supervisao_campo.py:579-601,800-841`, `app/core/tests/test_supervisao_campo.py:43,112-113,434-435`.

## NAO VERIFICADO

- Identidade Git da cópia, pois a árvore disponibilizada não contém metadados Git acessíveis [nao verificado].
- Tempos comparativos, contas livres por perfil em produção, registro das coberturas temporárias e lista completa de testes alterados no RELATO [nao verificado]. [nao verificado]
- Junção com GAVETA e CENTRAL-DE-ACAO-LISTA e respectivas provas finais [nao verificado].

Verificação exclusivamente por leitura. Nenhum arquivo alterado, nenhuma suíte executada. [nao verificado]

## 27/12 02:37 · sessao 58bf9a23da17 · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit e0630d3cb404831001c31140ff7d6e3ab2531222 | proximo: suite inteira, bateria de selos, prova 12/01 na sombra e junção com a main | onde: app/escala/models.py:57,1052; bin/tests/test_inventario_pessoal_no_commit.sh:54

Os três bloqueios acolhidos na triagem estão sanados por leitura. Permanecem duas ocorrências na fila. A cópia veio sem metadados Git. A identidade do commit e a comparação independente com a main estão [nao verificado]. [nao verificado]

## 1. Dia curto — sanado

Para um dia com horário próprio, sem janela de pausa e com duração global de 60 minutos, a conta resulta em:

| Jornada bruta | Pausa descontada | Jornada líquida |
|---|---:|---:|
| 4h00 | 0 min | 4h00 |
| 4h01 | 15 min | 3h46 |
| 5h00 | 15 min | 4h45 |
| 6h00 | 15 min | 5h45 |
| 6h01 | 60 min | 5h01 |

Fonte da tabela: `app/escala/models.py:10-24,1049-1055`.

A regra respeita uma duração declarada menor que o piso. Uma pausa de 10 minutos em jornada de 5h continua descontando 10 minutos. O horário padrão conserva a duração declarada. `app/escala/models.py:1052-1055`.

A travessia da meia-noite funciona pela mesma geometria. Um dia próprio das 22h às 02h tem 240 minutos brutos e desconto zero. Das 22h às 04h, tem 360 minutos brutos e desconto de até 15 minutos. `app/escala/models.py:770-776,1051-1055`.

**Produção.** Entre os horários apresentados em x_6:

- Tipo 240: recupera 60 minutos na soma semanal.
- Tipo 357: conserva o desconto declarado de 15 minutos.
- Os demais horários explicitamente apresentados acima de 6h conservam o desconto anterior.
- Tipo 382: continua com horas indeterminadas.

`app/escala/models.py:1052-1069`.

Nenhuma soma incorreta foi identificada nos horários apresentados. X_6 contabiliza 15 tipos, mas apresenta somente 12 registros e amostras parciais de algumas grades. A conferência integral dos 15 tipos permanece [nao verificado].

A alteração está localizada em `carga_nominal()`. Seus leitores produtivos são o cadastro, a prévia, o catálogo e o aviso de vínculo. Marcos, células, previsto e motor continuam consultando suas autoridades anteriores. `app/escala/services/cadastro_tipo.py:381,388; app/escala/views_wizard.py:252; app/escala/views.py:172; app/colaboradores/services/vinculo.py:93; app/ponto/management/commands/gerar_celulas.py:90; app/escala/utils.py:2466; app/ponto/motor_calculo_v2.py:1198,2205`.

## 2. Folga conhecida com horas indeterminadas — sanado

Com uma folga conhecida, duas exigidas e minutos indeterminados, o resultado é `fora=True`, `exige_motivo=True`, `medivel=False`. O texto informa simultaneamente a insuficiência de folgas e a impossibilidade de medir as horas. `app/escala/models.py:57-65`.

| Porta | Comportamento | Fonte |
|---|---|---|
| Criar | Exige motivo | `app/escala/services/cadastro_tipo.py:392-403` |
| Editar jornada | Exige motivo | `app/escala/services/cadastro_tipo.py:392-403` |
| Filtro | Inclui o tipo | `app/escala/views.py:276-279` |
| Contador | Conta os ativos irregulares | `app/escala/views.py:169-192` |
| Prévia | Exibe texto e exigência de motivo | `app/templates/escala/_wizard_preview.html:5-7` |
| Vincular | Exibe aviso e permite seguir | `app/colaboradores/views_fase.py:53-58; app/colaboradores/services/vinculo.py:183,420` |

Os consumidores utilizam o julgamento e seu texto. A trilha admite `minutos=None`. Não identifiquei quebra ou ocultação causada pela combinação de minutos indeterminados com `fora=True`. `app/templates/escala/_tipos_resultado.html:18-19,44-45,87; app/escala/services/cadastro_tipo.py:396-403`.

O tipo antigo continua dispensado de motivo quando a fotografia da jornada permanece igual. A comparação inclui horários, duração da pausa, dias, folgas, calendário e ciclo. `app/escala/services/cadastro_tipo.py:321-362,392-403`.

Os testes novos cobrem criação, edição, trilha, filtro e contagem. `app/escala/tests/test_carga_do_tipo.py:218-255; app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939-967`.

A medida fornecida aponta 11 tipos e 10 pessoas atingidas. A igualdade entre a sonda e o filtro efetivamente executado permanece [nao verificado].

## 3. Edição sobre tela velha — fila 1

A triagem é coerente com o mecanismo atual. A trava de linha protege a leitura e a escrita durante a transação. A submissão continua reaplicando os horários recebidos da tela. `app/escala/services/cadastro_tipo.py:208-230,373-385; app/escala/views_wizard.py:21-79`.

A volta não introduz alteração nesse mecanismo, conforme o diff fornecido. A comprovação independente de que o defeito já existe na main permanece [nao verificado].

Mantida na fila `TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA`.

## 4. Fonte na máscara — sanado

A coluna `CargaSemanal.fonte` entrou no mesmo inventário de texto utilizado pela máscara e pelo selo. `bin/sombra_regras_pessoais.py:100`.

A máscara obtém o modelo Django, percorre seus registros pelo `_base_manager`, transforma os campos inventariados e grava as colunas por `bulk_update`. O selo posterior consulta essas mesmas colunas. Portanto, a fonte é alcançada no banco da sombra. `bin/sombra_mascara_pessoal.py:44-65; bin/sombra_selo_pessoal.py:74-80; bin/sombra.sh:397-400`.

A retirada de `fonte` do inventário derruba o novo caso pelos dois caminhos:

- Direto: a fonte sintética permanece legível e provoca saída 1.
- Isolado: o mesmo caso executa sobre as regras da candidata, antes da saída antecipada do ramo isolado.

`bin/tests/test_inventario_pessoal_no_commit.sh:18,38-79; bin/suite_impacto_host.sh:422-448`.

O resultado é determinado por leitura. A execução efetiva dos dois caminhos permanece [nao verificado].

## 5. Retirada de TypeError — conforme

Não identifiquei produtor de cadastro capaz de gerar `TypeError` dentro da soma.

- Os horários escalares são campos tipados e a gravação passa por `full_clean()`. `app/escala/models.py:106-112,984-991`.
- A duração é campo inteiro, e a porta da tela converte a entrada numérica. `app/escala/models.py:166; app/escala/services/cadastro_tipo.py:241-249`.
- Horários do JSON são convertidos em texto antes da interpretação. Valores ilegíveis produzem os erros de conversão tratados pela soma. Estruturas sem `.get()` produzem `AttributeError`, que permanece tratado. `app/escala/models.py:270-297,403-407,1056-1057`.
- A duração consumida pela soma é convertida por `int()`, e os pares de pausa são horários já interpretados. `app/ponto/juiz_batida.py:151-155`.

O teste novo comprova a intenção de propagar um `TypeError` interno. Os casos de cadastro ilegível continuam representados pelos testes anteriores e ampliados. `app/escala/tests/test_carga_do_tipo.py:127-144`.

A antiga ocorrência sobre tratamento de exceções sai da fila. A existência de valores anômalos adicionais em produção permanece [nao verificado].

## 6. Demais mudanças, segunda conta e órfãos

A volta acrescenta a cobertura dos casos curtos, da soma noturna, das folgas indeterminadas, dos horários ilegíveis e da máscara. `app/escala/tests/test_carga_do_tipo.py:36-144,211-255; app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939-967; bin/tests/test_inventario_pessoal_no_commit.sh:54-67`.

A condição `bruto <= 360` delimita o alcance da decisão da triagem. Os valores do intervalo continuam saindo da tabela única do Art. 71. Nenhuma segunda tabela de pisos foi introduzida. `app/escala/models.py:10-24,1052-1055`.

**Fila 2.** Permanece o segundo par de pausa dentro do horário próprio. A fotografia reconhece os marcos, mas a soma utiliza as pausas devolvidas por `pausas_do_dia()`, que ainda conhece somente o primeiro par do override. `app/escala/services/cadastro_tipo.py:349-361; app/escala/models.py:364-374`.

A triagem informa zero ocorrências entre 409 tipos. [nao verificado].

Nenhum órfão novo foi identificado nos leitores da soma alterada. A certificação integral contra a base permanece [nao verificado].

## 7. Dinheiro

**Nenhuma alteração financeira direta identificada nesta volta.**

A redução da pausa está confinada à soma nominal de cadastro. O motor continua obtendo seus intervalos pelas portas anteriores, e a fábrica continua excluindo a carga semanal da régua entregue ao motor. O leitor direto da folha continua consumindo a cláusula de dobra de feriado. `app/escala/models.py:1049-1055; app/ponto/motor_calculo_v2.py:1198,2205; app/core/regua_cct.py:510; app/folha/export.py:380`.

A igualdade efetiva de horas, HE, adicional, DSR, rubricas e TXT nas competências 11, 12 e 01 permanece [nao verificado].

## Próximo

X_5 informa 1.534 testes aprovados, 14 falhas esperadas, RED anterior à cura e dez mutantes mortos. Execução independente [nao verificado]. [nao verificado]

Portões pendentes:

- Suite inteira, bateria de selos e execução do caso da fonte pelos dois caminhos. [nao verificado] [nao verificado]
- Prova de neutralidade financeira nas competências 12 e 01 na sombra. [nao verificado]
- Junção com a main e leitura final com `APROVA-DIFF`. [nao verificado]
- Confirmação da igualdade entre filtro e sonda, das duas medidas exigidas no item (5) do aval e da medida de 05/01. [nao verificado]

**Volta 1 de 2 liberada para os próximos portões.** Permanecem duas ocorrências de fila e nenhum bloqueio identificado nesta releitura. `app/escala/models.py:57-77,1049-1057; bin/sombra_regras_pessoais.py:100`.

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

_7320 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
