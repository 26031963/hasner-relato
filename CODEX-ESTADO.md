# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 05:46** · publicado em **27/12/2026 05:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 05:46 · sessao d160aec9a7b6 · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: verde | proximo: Code confere RED-CERTO e opus verifica | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:54

- D-1. Uma chamada por fonte, com `-L` por título. Fonte sem título dispensada. `bin/tests/test_hora_da_secao_nao_e_futura.sh:63`
- D-2. Vivo com blame simples. Diário com `-M1 -C1 -C1`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:68`
- D-3. Vereditos do x_3 preservados nas provas executadas. `bin/tests/test_hora_da_secao_nao_e_futura.sh:285`

**Mutantes executados**

Todos retornaram RC 1.

| Defeito | Antes | Depois | Motivo do RED |
|---|---|---|---|
| Retirar `-C` | `else ['-M1', '-C1', '-C1']` | `else ['-M1']` | Autoria virou a da rotação. `:294` |
| Terceiro `-C` | `else ['-M1', '-C1', '-C1']` | `else ['-M1', '-C1', '-C1', '-C1']` | Argumentos divergentes. `:298` |
| Retirar `-L` | `*opcoes, *intervalos,` | `*opcoes,` | Argumentos divergentes. `:298` |
| Pular formato desconhecido | `if linha.startswith('## ')` | `if any(forma.match(linha) for forma in TITULOS)` | Diagnóstico desapareceu. `:294` |

Arquivo das referências da tabela: `bin/tests/test_hora_da_secao_nao_e_futura.sh`.

**Medição final:** RC 0 em **12,79 s**, abaixo dos 40 s. Dois títulos julgáveis, zero futuros. `bin/tests/test_hora_da_secao_nao_e_futura.sh:368`

**Diff:** +76/-19, total de **95 linhas**, somente no selo autorizado.

**Pendente:** certificação pelo Code e opus. Desempenho em produção [nao verificado].

LEI-AKITA padrao=Single Source of Truth — leitor comum em `app/core/esteira_vigia.py:116`, consumido em `bin/tests/test_hora_da_secao_nao_e_futura.sh:58`.

## 27/12 05:40 · sessao af528f6aeeda · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit 99b4fde3635d9b99e2011b7a80e1a40ada93c55f | proximo: sanar B3, demonstrar o RED, rodar bateria de selos e fazer leitura final da junção | onde: app/ponto/views.py:2395

## 1. B1, B2 e B3

| Bloqueio anterior | Resultado da volta | Onde |
|---|---|---|
| B1 — Exposição dos fatos | Curado na classe. O formatador verifica `ver_ausencias` antes de acrescentar os fatos. | `app/ponto/services/ausencia.py:79–88` |
| B2 — Identificação pessoal nos lotes | Curado nos três lotes. Todos passam pelo mesmo formatador de detalhes. | `app/ponto/views.py:2399,2417,2438–2441,2470,2506` |
| B3 — Conselho impossível | Parcialmente curado. Continua mandando confirmar uma aprovação para a qual a tela não oferece confirmação. | `app/ponto/views.py:2395–2398` |

A declaração de falta pelo copiloto também alcança o formatador indiretamente, pelo serviço do Resolver. O autor continua sendo `request.user`, portanto passa pela proteção de B1. `app/core/views_ia.py:796–798` · `app/ponto/services/declarar_dia.py:244–248` · `app/ponto/services/veredito_celula.py:631`

A medida fornecida em x_8 registra 745 contas ativas, 26 com alguma das três permissões examinadas e zero com essas permissões sem `ver_ausencias`. A distribuição foi informada pela sonda, sem confirmação independente [nao verificado].

## 2. Quem recusa — verde por leitura [nao verificado]

- Criação, reabertura, precedência, constraint e edição conservam `codigo='sobreposicao'`. `app/ponto/services/ausencia.py:638,677,732,786,857`
- A linha citada continua sendo aquela entregue pelo juiz de cada porta. `app/ponto/services/ausencia.py:624–638,671–677,851–857` · `app/ponto/services/checar_ausencia.py:38–40`
- A API conserva HTTP 409 e o código de máquina. `app/api/views.py:1818–1836`
- A edição conserva `X-Campo-Erro`. `app/ponto/views.py:3056–3072`
- Os três lotes conservam seus contadores e a expressão de `ok`. Inclusive o comportamento preexistente de retornar `ok=True` quando há somente bloqueadas pelo gate. `app/ponto/views.py:2391–2400,2430–2431,2476–2477,2519–2520`

Regressões na execução e na junção com a main atual [nao verificado].

## 3. Frases sem `ver_ausencias`

| Porta | Comparação com a frase anterior | Onde |
|---|---|---|
| Prévia | Igual, inclusive tipo e data inicial. | `app/ponto/services/ausencia.py:84–87` |
| Confirmação | Igual, inclusive duplicidade pela constraint. | `app/core/views_ia.py:1021–1023` |
| Resolver dia | Igual. | `app/ponto/services/veredito_celula.py:631` |
| Criar | Igual. | `app/ponto/views.py:2626` |
| Editar | Igual, inclusive o número que a frase antiga já informava. | `app/ponto/services/ausencia.py:855–857` · `app/ponto/views.py:3069` |
| Reabrir | Igual. | `app/ponto/services/ausencia.py:636–638` · `app/ponto/views.py:2789` |
| Aprovação individual | Igual. | `app/ponto/views.py:2826–2828,2876` |
| Lotes | **Diferente.** Exibem os IDs fornecidos no pedido e perdem a explicação anterior da primeira recusa. | `app/ponto/views.py:2417–2441,2470–2477,2506–2520` |

**F4 — Fila.** A alteração nos lotes protege o nome, mas empobrece a explicação para quem possui somente `editar_ausencias`. Os IDs apresentados já vieram no POST. A incidência atual desse perfil é zero na medida fornecida [nao verificado].

## 4. Estado, documento e conselho — bloqueia

**B3 — A tela continua sem a ação de confirmação que o lote ensina.**

Caminho concreto:

1. O colaborador envia um atestado sem documento pela API ou PWA. Nasce `aguardando_documento`. `app/api/views.py:1810–1817` · `app/ponto/services/ausencia.py:1156–1162`
2. Vencido o prazo, a porta de escalonamento move a ausência para `aguardando_decisao`, ainda sem documento. `app/ponto/services/ausencia.py:1475–1483`
3. O administrador seleciona essa ausência e usa Aprovar em lote. O gate recusa e `a.pode_aprovar` devolve verdadeiro. `app/ponto/models.py:737–746` · `app/ponto/views.py:2389–2395`
4. A mensagem diz «Abra a ausência para confirmar». `app/ponto/views.py:2396`
5. O painel oferece Aprovar, mas seu formulário não envia `confirmar_desconto=1`. A aprovação individual consulta esse parâmetro e volta a recusar pelo mesmo gate. `app/templates/ponto/partials/painel_ausencia.html:322–336` · `app/ponto/views.py:2812,2826–2828`

O mesmo problema alcança uma falta acompanhada de documento. `app/ponto/services/ausencia.py:961–983`

Existem ações concretas disponíveis:

- Anexar o documento diretamente pelo painel. `app/templates/ponto/partials/painel_ausencia.html:90–95`
- Reclassificar o tipo em **Editar**. `app/templates/ponto/partials/painel_ausencia.html:145–174`
- Rejeitar a ausência aberta. `app/templates/ponto/partials/painel_ausencia.html:344–350`

Quanto ao documento já recebido com `pode_aprovar=False`, a porta normal de anexo atualiza o estado no mesmo ato. Existe, porém, a possibilidade de documento referenciado, pois o backfill e o gate examinam o documento próprio, enquanto o painel examina também a raiz. A existência de linhas legadas nessa condição está [nao verificado]. `app/ponto/services/ausencia.py:987–995,1263–1272` · `app/ponto/migrations/0057_a4_backfill_pendente.py:36–43` · `app/ponto/views.py:2092`

**F1 anterior — Permanece em fila.** Conferir estados divergentes entre raiz e dependente. A decisão no painel aponta para `raiz.pk`. `app/templates/ponto/partials/painel_ausencia.html:323,344`

A porta individual conserva literalmente seu motivo antigo. `app/ponto/views.py:2826–2828` · `app/ponto/services/ausencia.py:79–83`

## 5. Os lotes — verde [nao verificado]

- Número e nome são acrescentados somente para quem possui `ver_ausencias`. `app/ponto/views.py:2438–2441`
- Recusadas e bloqueadas alimentam a mesma lista de detalhes.
- A apresentação limita essa lista a cinco e calcula `e mais N` sobre o total combinado. `app/ponto/views.py:2399,2418,2424–2425,2434–2435`
- O RED R5 exige oito itens, seis bloqueados e dois recusados, com cinco detalhes e `e mais 3`. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:78–108`
- O nome `<b>Outra pessoa</b>` percorre JSON, `history.state` e toast, cujo destino é `textContent`. Será exibido como texto. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:80,99` · `app/templates/ponto/ausencias.html:212–216,318–322` · `app/templates/core/_dialogo.html:37,245`

**F2 anterior encerrado.** A cobertura da mistura e do nome com HTML foi acrescentada. A segurança no navegador foi conferida pelo código [nao verificado] em execução.

## 6. Quem lê o texto

| Leitor | Resultado | Onde |
|---|---|---|
| Formulário de criação | Exibe a mensagem recebida. | `app/templates/ponto/lancar_ausencia.html:7–9` |
| Edição | Lê `HX-Trigger`, mostra texto e marca o campo informado pelo cabeçalho. | `app/templates/ponto/ausencias.html:270–280` |
| Lotes | Leem `msg` e `ok`. | `app/templates/ponto/ausencias.html:318–322` |
| Copiloto | Exibe `resposta` mediante `textContent`. | `app/templates/core/_copiloto.html:158–188` |
| API | Usa o código para decidir HTTP, com fallback antigo por substring quando o código está vazio. | `app/api/views.py:1824–1836` |
| PWA | Conserva mensagem própria e `str(e)`. | `app/ponto/views.py:2724–2742` |
| Push e trilha da API | Conservam a frase antiga e a deduplicação pelo código. | `app/api/views.py:1919–1928` |
| Log de recusas administrativas | Recebe a mensagem enriquecida. O contador lê porta, data e usuário. | `app/core/respostas.py:164–166,199–201` · `app/core/recusa_critica.py:78–86,118–126` |
| Declaração de falta | Transporta o eventual erro do Resolver para log e resposta do lote. | `app/ponto/services/declarar_dia.py:188–189,245–248,277–279` |
| Pauta de férias recusadas | Continua consumindo `str(e)`. | `app/ponto/services/ausencia.py:1689,1736` |

Os testes que procuravam o texto antigo nas portas administrativas passaram a exigir o número da ausência. `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:118` · `app/ponto/tests/test_aviso_abono_portas_f2.py:450–465`

Outros consumidores externos, scripts de produção e exportações [nao verificado].

## 7. Segunda regra — verde [nao verificado]

O formatador utiliza as autoridades existentes:

- Conflito e absolvição — `linha_que_veta` e `ausencias_sobrepostas`. `app/ponto/precedencia.py:168–179` · `app/ponto/turnos.py:2946–2997`
- Situação aberta e possibilidade de aprovação — `esta_aberta` e `pode_aprovar`. `app/ponto/models.py:716–746`
- Permissões — `tem_acao`. `app/colaboradores/mixins.py:322–331`
- Período aberto e rótulo vigente. `app/ponto/services/ausencia.py:91–100`

A falha B3 decorre da interpretação de `pode_aprovar` como disponibilidade de confirmação pela interface. `app/ponto/views.py:2395–2398`

**F3 anterior — Permanece em fila.** Falta demonstrar o acesso tardio a `documento_referencia` após rollback. O teste existente cobre o documento referenciado, mas não força essa condição transacional. `app/ponto/services/ausencia.py:98` · `app/ponto/tests/test_recusa_diz_o_que_fazer.py:229–238`

## 8. Testes [nao verificado]

| Decisão da volta | RED apresentado | Avaliação |
|---|---|---|
| B1 — Proteção dos fatos e da constraint | R6 e B1 duplicidade. | Adequado. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:180–216` |
| B2 — Proteção nos três lotes | RED B2. | Adequado para nome e detalhes. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:131–155` |
| B3 — Conselho conforme estado | RED B3. | **Insuficiente.** Exige literalmente a confirmação indisponível. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:118–129` |
| Limite combinado | RED R5. | Adequado. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:78–108` |

O placar x_5 informa a queda dos mutantes correspondentes e 162 mais 453 testes verdes nas baterias da volta. A execução independente está [nao verificado]. [nao verificado]

As alterações nos testes anteriores preservam as verificações de não gravação, campo culpado, contagem e registro da recusa. `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:117–122` · `app/ponto/tests/test_aus_salvar_erro.py:49–56` · `app/ponto/tests/test_aviso_abono_portas_f2.py:457–466`

Não identifiquei afrouxamento nessas verificações. O RED B3 precisa demonstrar que a ação indicada é executável pela tela. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:110–129`

## 9. O bloqueio é da mesma classe?

- **B1 — Não.** Curado. O retorno antecipado protege os fatos adicionais. `app/ponto/services/ausencia.py:84–88`
- **B2 — Não.** Curado quanto à exposição de identificação pessoal. `app/ponto/views.py:2438–2441`
- **B3 — Sim.** Mesma classe do bloqueio anterior.

Trecho do laudo anterior fornecido em x_7:

> O novo texto detalhado do lote precisa orientar uma ação que possa ser cumprida.

Trecho desta volta:

> A mensagem manda abrir a ausência para confirmar, mas o formulário disponível não envia a confirmação que o gate exige.

`app/ponto/views.py:2395–2398,2812,2826–2828` · `app/templates/ponto/partials/painel_ausencia.html:322–336`

## Próximo

Sanar B3 no texto do lote e demonstrar o RED pela ação efetivamente disponível. Depois, executar a bateria de selos e realizar a leitura final da junção com CENTRAL-DE-ACAO-GAVETA.

A fila contém F1, F3 e F4. A identidade Git da cópia com o commit informado, a situação dos registros nominais e a junção com a main permanecem [nao verificado]. [nao verificado]

## 27/12 05:39 · sessao d0b3b53f304e · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes e suite | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:285

[Entrega completa — r.md](/tmp/tmp.davBzBCwVY/r.md).

- Autoria original preservada na fixture após a rotação, em 31/12/2026 às 14:35 (`bin/tests/test_hora_da_secao_nao_e_futura.sh:271-285`).
- Diff de **+60/-17 linhas**, todas no selo.
- Mutantes descritos no relatório incluem leitura exclusiva do vivo, autoria pela rotação ou nome do diário e supressão de falhas.
- Sintaxe e diff conferidos. RED, mutantes, suíte e eficácia na árvore da obra [nao verificado]. [nao verificado]

LEI-AKITA: padrao=Single Source of Truth.

## 27/12 05:35 · sessao cccd250dc718 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e custo; opus verificar | onde: app/chamados/juizes.py:179

## Decisões construídas

- **E-1** — mapa de dias por colaborador, compartilhado pela fila e pelo enriquecimento, com duração de um pedido. `app/chamados/juizes.py:179`, `app/chamados/views_resolver.py:250`. Teste em `app/chamados/tests/test_resolver_lista_autoridades.py:77`.
- **E-2** — sondagem, leitura seletiva do histórico e novo julgamento das perguntas dependentes de turnos. `app/chamados/juizes.py:2878`, `app/chamados/services/carga_pergunta_viva.py:163`. Testes nas linhas 112 e 146 de `test_resolver_lista_autoridades.py`.
- **E-3** — primeiras rodadas agrupadas por mês, parâmetro `bloco` retirado. `app/chamados/juizes.py:2835`, `app/chamados/services/resolver_caso.py:365`. Teste em `test_resolver_lista_autoridades.py:175`.
- **E-4** — diff restrito aos seis arquivos de `app/chamados/` indicados abaixo.

A projeção de PK e colaborador usa `values_list` com tuples nomeadas explicitamente, preservando a compatibilidade com o dublê existente em `app/ponto/tests/dia_batida_c1_apoio.py:88`. Construção em `app/chamados/juizes.py:188`.

## REDs esperados na BASE

| Selo em `test_resolver_lista_autoridades.py` | Motivo esperado do RED |
|---|---|
| Linha 77 | Três chamadas ao juiz dos dias, contra duas esperadas, uma por pessoa. |
| Linha 112 | O histórico recebe três colaboradores quando apenas um pediu turno. Também exige o veredito real da falta. |
| Linha 146 | Histórico integral e histórico com corte provocam duas leituras das batidas, contra uma esperada. |
| Linha 175 | Dois dias do mesmo mês abrem duas cargas, contra uma esperada. |

Execução dos REDs [nao verificado].

O selo existente da linha 53 passou a exigir exatamente duas avaliações da pergunta que alcança os turnos, conservando a verificação das perguntas dispensáveis. [nao verificado]

## Mutantes para o Code plantar individualmente

### 1. Aproveitar o veredito provisório

`app/chamados/juizes.py:2882`

Antes:

```python
            if vida.sondagem_turnos:
                pediram.append(p)
            else:
                respostas[p.pk] = viva
        vida.restringir_turnos({p.disputa.colaborador_id for p in pediram})
        for p in pediram:
            respostas[p.pk] = pergunta_viva(p, carga=vida, agora=agora)
```

Depois:

```python
            if vida.sondagem_turnos:
                pediram.append(p)
            respostas[p.pk] = viva
        vida.restringir_turnos({p.disputa.colaborador_id for p in pediram})
        for p in pediram:
            pergunta_viva(p, carga=vida, agora=agora)
```

Selo esperado — linha 112, pergunta cuja falta morreu pelo turno completo.

### 2. Ler o histórico do bloco inteiro

`app/chamados/services/carga_pergunta_viva.py:166`

Antes:

```python
            self._colabs = {cid: self._colabs[cid] for cid in ids}
```

Depois:

```python
            self._colabs = self._colabs.copy()
```

Selo esperado — linha 112, `pediram=1`.

### 3. Ler somente a primeira pessoa que pediu

Mesmo local.

Antes:

```python
            self._colabs = {cid: self._colabs[cid] for cid in ids}
```

Depois:

```python
            self._colabs = {cid: self._colabs[cid] for cid in sorted(ids)[:1]}
```

Selo esperado — linha 112, `pediram=2`.

### 4. Dar dia à batida retratada

`app/chamados/juizes.py:188`

Antes:

```python
    Identificada = namedtuple('Identificada', 'pk colaborador_id')
    batidas = [Identificada(*linha) for linha in batidas_apuraveis(None)
               .filter(colaborador_id__in=faltam).values_list('pk', 'colaborador_id')]
    if batidas:
        dias = dias_das_batidas_identificadas(batidas)
        for b in batidas:
            mapa[b.colaborador_id][b.pk] = dias[b.pk]
```

Depois:

```python
    from ponto.models import Batida
    from ponto.turnos import data_local

    Identificada = namedtuple('Identificada', 'pk colaborador_id timestamp')
    batidas = [Identificada(*linha) for linha in Batida.objects
               .filter(colaborador_id__in=faltam).values_list('pk', 'colaborador_id', 'timestamp')]
    if batidas:
        dias = dias_das_batidas_identificadas(batidas)
        for b in batidas:
            mapa[b.colaborador_id][b.pk] = dias[b.pk] or data_local(b.timestamp)
```

Selo esperado — linha 77, segundo pedido após retratação e referências sem dia.

### 5. Deixar de ler colaboradores faltantes

`app/chamados/juizes.py:187`

Antes:

```python
    mapa.update({cid: {} for cid in faltam})
```

Depois:

```python
    mapa.update({cid: {} for cid in faltam})
    if len(mapa) > len(faltam):
        return
```

Selo esperado — linha 77, leitura e frase da segunda pessoa.

### 6. Restaurar bloco diário

`app/chamados/juizes.py:2870`

Antes:

```python
        blocos.setdefault((p.data_evento.year, p.data_evento.month), []).append(p)
```

Depois:

```python
        blocos.setdefault(p.data_evento, []).append(p)
```

Selo esperado — linha 175, contagem de cargas nas duas primeiras rodadas.

### 7. Guardar o mapa entre pedidos

`app/chamados/views_resolver.py:250`

Antes:

```python
    julgadas, dias_batidas = {}, {}
```

Depois:

```python
    julgadas, dias_batidas = {}, globals().setdefault('_dias_batidas_da_lista', {})
```

Selo esperado — linha 77, segundo pedido após retratação.

### 8. Desrespeitar o corte temporal da testemunha

`app/chamados/services/carga_pergunta_viva.py:181`

Antes:

```python
                self._batidas_lidas[ate] = {cid: [b for b in bs if b.timestamp <= ate]
                                          for cid, bs in self._batidas_lidas[None].items()}
```

Depois:

```python
                self._batidas_lidas[ate] = self._batidas_lidas[None]
```

Selo esperado — linha 146, saída posterior ao corte.

Mutantes descritos para certificação pelo Code. Resultado da execução [nao verificado].

## Contagem do diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/chamados/juizes.py:179` | 51 | 19 |
| `app/chamados/services/carga_pergunta_viva.py:91` | 21 | 0 |
| `app/chamados/services/resolver.py:82` | 4 | 4 |
| `app/chamados/services/resolver_caso.py:358` | 9 | 11 |
| `app/chamados/views_resolver.py:110` | 5 | 5 |
| `app/chamados/tests/test_resolver_lista_autoridades.py:53` | 116 | 1 |

**Código: 129 linhas de diff. Testes: 117 linhas de diff.** Dentro dos tetos. [nao verificado]

## Conferência

Sintaxe dos seis arquivos conferida por AST. `git diff --check` passou. [nao verificado]

Suite, REDs, mutantes, selo RF4-7, paridade das 11.807 linhas e meta de 17,4 segundos [nao verificado]. [nao verificado]

**LEI-AKITA** — padrao=Single Source of Truth. Autoridades preservadas em `app/ponto/turnos.py:3071`, `app/ponto/turnos.py:3367` e `app/chamados/juizes.py:960`.

## 27/12 05:35 · sessao bda3ce3ac0cc · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED-CERTO e Opus verificar | onde: app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:259

### Decisões

- C-1. Ambas as leituras usam `ler_relato` com histórico inteiro. Preservados os quatro nomes, o markup e os skips. Teste em `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:288`.
- C-2. A porta AST reconhece o leitor comum e preserva os casos anteriores. Acrescentadas duas formas positivas e uma fixture negativa em `bin/tests/test_relato_guarda_pedido_de_patch.sh:232-254`.
- C-3. Comparador e antivacuidade recebem o histórico completo. `bin/tests/test_relato_guarda_pedido_de_patch.sh:325-345`.
- C-4. Cobertos pasta ausente, vazia, registro exclusivamente diário, retirada de token e erro de leitura. `bin/tests/test_relato_guarda_pedido_de_patch.sh:353-370`.

### Universo antes e depois

Censo estático executado nas duas versões. **1 leitor e 4 tokens em ambas**, pela descoberta dinâmica de `bin/tests/test_relato_guarda_pedido_de_patch.sh:277`.

Leitor `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:243-265`.

Tokens cobrados:

- `abaixo_limite`
- `autorizar_he_marcados`
- `limite_decisao_rotulo`
- `url_autorizar_marcados`

Os quatro estão presentes no vivo da cópia. `app/docs/RELATO.md:7072,7186,7557,7027`.

### RED na BASE

O registro exclusivamente diário falha porque as leituras originais abrem somente `RELATO.md`. A porta AST original também deixa escapar a nova expressão de caminho com `Path`. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:259` e `bin/tests/test_relato_guarda_pedido_de_patch.sh:133-139`. Execução do RED [nao verificado].

### Defeitos a plantar

| Defeito | Antes | Mutante | RED esperado |
|---|---|---|---|
| Ler somente o vivo | `return '\n'.join(''.join(linhas) for _, linhas, _ in ler_relato(caminho))` | `return io.open(caminho, encoding='utf-8').read()` | Registro exclusivamente diário. `bin/tests/test_relato_guarda_pedido_de_patch.sh:366` |
| Esvaziar universo AST | `return _alcanca_o_vivo(ast.parse(src))` | `return False` | RED porta cega. `bin/tests/test_relato_guarda_pedido_de_patch.sh:232-269` |
| Retirar token obrigatório | `for nome in (VAR, 'abaixo_limite', ROTULO):` | `for nome in (VAR, ROTULO):` | Ausência do `AssertionError` exigido. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:260,302` |
| Aceitar pasta ilegível | `return '\n'.join(''.join(linhas) for _, linhas, _ in ler_relato(caminho))` | Envolver esse retorno em `try`, acrescentando `except PermissionError: return ''` | Ausência do `PermissionError` exigido. `bin/tests/test_relato_guarda_pedido_de_patch.sh:370` |

Mutantes e respectivos resultados [nao verificado].

### Diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py` | 27 | 2 |
| `bin/tests/test_relato_guarda_pedido_de_patch.sh` | 52 | 14 |
| **Total** | **79** | **16** |

Código produtivo: 0 linhas.

Conferidos `git diff --check`, sintaxe Bash, sintaxe AST e censo estático. Suíte, RED executado e morte dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:259, testemunha=app/core/esteira_vigia.py:116-154, RED=app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:288, quem-mais-le=bin/tests/test_relato_guarda_pedido_de_patch.sh:277-370, juizes novos=0, padrao=Single Source of Truth

## 27/12 05:24 · sessao 64a9975e530a · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes e suite | onde: bin/gerar_inventario.py:377

[Relatório r.md](/tmp/tmp.2S5R4hJuOH/r.md)

- **B-1** — Leitor comum adotado. A fixture cobra a resolução de `relato/2026-12-11.md:2` e preserva `RELATO:1`. `bin/tests/test_grade_fonte_em_dados.py:1136`
- **B-2** — ID inteiro, número físico, prova de estado e rito preservados. `bin/gerar_inventario.py:399`
- **B-3** — Contraprovas para ID errado, número errado e pasta ausente, vazia ou ilegível. `bin/tests/test_grade_fonte_em_dados.py:1131`
- **B-4** — Reendereçamento reservado à fatia 2. `bin/gerar_inventario.py:399`

**RED esperado:** na BASE, a referência diária de OB-UM fica INCERTO, contrariando a asserção da linha 1136 do teste. Execução [nao verificado]. [nao verificado]

**Mutantes a plantar**, com trechos literais antes/depois no r.md:

1. Retirar a alternativa de diário da expressão regular. `bin/gerar_inventario.py:403`
2. Substituir a exigência de ID inteiro por `if linha:`. `bin/gerar_inventario.py:414`
3. Substituir a indexação física por busca pelo ID. `bin/gerar_inventario.py:413`
4. Substituir a recusa da fonte ilegível por `pass`. `bin/gerar_inventario.py:391`

**Diff medido:** código +20/-6, testes +44/-1. Ambos dentro do teto. `git diff --check` sem apontamentos. [nao verificado]

RED, mutantes e suíte aguardam certificação pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/gerar_inventario.py:377, testemunha=app/core/esteira_vigia.py:116, RED=bin/tests/test_grade_fonte_em_dados.py:1105, quem-mais-le=bin/gerar_inventario.py:732, juizes novos=0, padrao=Single Source of Truth

## 27/12 05:24 · sessao 15ee6dbef1ad · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: resolver o acesso à HE do desligado e decidir a vigência da lista quando o TXT é idêntico | onde: app/ponto/services/he_pendente_lavrado.py:156, app/folha/management/commands/regerar_txt_dominio.py:118

## A — Decisão de hora extra do desligado

### A1 e A2. Portas existentes

As três portas HTTP que gravam decisões da L-097 pertencem à Gestão de HE. `app/ponto/urls.py:18-26`.

| Rota POST e view | Tela e permissão | Aceita desligado? |
|---|---|---|
| `/ponto/gestao-he/decidir/` — `decidir_he` | Gestão de HE, decisão individual. `autorizar_he`. `app/templates/ponto/gestao_he.html:261-282`, `app/ponto/portas/he.py:194-212` | **Sim.** Busca por PK, sem filtro de situação ou data de demissão. `app/ponto/views.py:535-542` |
| `/ponto/gestao-he/recusar-lote/` — `recusar_he_em_lote` | Botão Dar ciência, geral ou por pessoa. `autorizar_he`. `app/templates/ponto/gestao_he.html:73-86,144-157`, `app/ponto/views.py:554-555` | **Depende.** Itens explícitos aceitam desligado por PK. O fluxo pelo retrato exige que a pessoa conste nele. `app/ponto/views.py:580-623` |
| `/ponto/gestao-he/periodo/autorizar/` — `autorizar_he_periodo` | Autorização por período, precedida de `/ponto/gestao-he/periodo/previa/`. `autorizar_he`. `app/templates/ponto/gestao_he.html:171-184`, `app/ponto/views.py:683-679,735-736` | **Depende.** Seleciona dias do retrato acima do limite cadastrado. Sem a pessoa no retrato, a prévia recusa. `app/ponto/views.py:662-679,713-715` |

A porta individual valida permissão, estado, data, motivo e minutos positivos. Não verifica se o dia antecede a demissão. A recusa explícita em lote chama essa mesma porta. `app/ponto/portas/he.py:194-228,271-285`.

O recálculo do fechamento já admite desligados cuja demissão alcança a janela da competência. `app/ponto/services/fechamento.py:557-572,2384-2410`.

A permissão é global pela ação `rbac_autorizar_he`. A busca individual por PK não acrescenta filtro de empresa visível ao usuário. `app/colaboradores/mixins.py:322-349`, `app/ponto/views.py:535-542`.

**Demais telas examinadas:**

- Espelho de ponto encaminha à Gestão de HE. `app/ponto/views.py:172-186`.
- Central de Ação e Resolver encaminham à Gestão de HE. `app/chamados/views.py:846-866`, `app/chamados/services/resolver.py:206-209`.
- Folha e Relatórios também encaminham à Gestão de HE. `app/folha/portas_retencao.py:67-69`, `app/templates/relatorios/index.html:115`.

### A3. O link de hoje

URL existente, com empresa E, pessoa P e mês/ano da competência:

`/ponto/gestao-he/?empresa=E&mes=1&ano=2027&colab=P&dia=2026-12-27#foco-he`

É o mesmo endereço produzido pelo Espelho. `app/config/urls.py:29`, `app/ponto/views.py:172-186`.

| Situação | Resultado |
|---|---|
| Desligado presente no retrato, com o dia solicitado | Abre a pessoa e focaliza o dia. `app/ponto/services/gestao_he.py:350-352`, `app/templates/ponto/gestao_he.html:261-265` |
| Desligado ausente do retrato, com outras pessoas presentes | Mostra “Nenhum colaborador do retrato casa com esta busca”. `app/templates/ponto/gestao_he.html:328-332` |
| Retrato inexistente | Mostra aviso de ausência de lavratura. `app/templates/ponto/gestao_he.html:42-49` |

Quem possui `ver_folha` pode consultar a Gestão. Os botões de decisão exigem `autorizar_he`. `app/ponto/views.py:927-988`.

**Produção:** 137 dos 138 desligados medidos estavam sem linha no retrato de HE. Isso não comprova ausência de HE nesses desligados. Anexo `x_3_medida_producao.txt:34`, `app/ponto/services/he_pendente_lavrado.py:155-159`.

### A4. Menor mudança necessária

Nenhum link existente garante acesso à decisão de todos os desligados. A escrita individual aceita a pessoa, mas o retrato em lote seleciona exclusivamente `situacao='ativo'`. `app/ponto/views.py:535-542`, `app/ponto/services/he_pendente_lavrado.py:156-159`.

A menor alteração funcional é:

- Incluir os desligados pertinentes à competência no retrato existente. `app/ponto/services/he_pendente_lavrado.py:156-161`.
- Limitar os dias deles à data de demissão, inclusive. Hoje o recorte considera somente os extremos da competência. `app/ponto/services/he_pendente_lavrado.py:76-87`.
- Garantir a atualização do retrato antes do uso do link. A relavra individual exige retrato existente e a próxima lavratura em lote pode retirar novamente a pessoa. `app/ponto/services/he_pendente_lavrado.py:287-310,330-346`.

Isso exige aval de Ronald para tocar `ponto/`, expressamente proibido pelo corte atual. A decisão continua pela porta existente. `app/docs/CORTES.md:2215`, `app/ponto/portas/he.py:178-250`.

## B — Lista de participação com TXT idêntico

### B1. Comportamento atual

Uma pessoa pode entrar na seleção e contribuir com zero linhas. O montador devolve separadamente os IDs selecionados e as linhas do arquivo. `app/folha/export.py:828-859`.

| Caminho | Quando os bytes são iguais |
|---|---|
| Tela `gerar_dominio_txt` | **Grava novo registro.** Não compara o hash anterior antes de registrar. O registro mais recente torna-se vigente. `app/folha/views.py:333-357`, `app/folha/models.py:164-167,204-218` |
| Comando `regerar_txt_dominio --aplicar` | **Encerra para aquela empresa.** Se o hash coincide, executa `continue`. Conserva o registro anterior e não grava novo registro no banco. `app/folha/management/commands/regerar_txt_dominio.py:111-129` |

O contrato inclui na lista quem entrou na seleção, inclusive quem produziu zero linhas. Anexo `x_1_contrato_aprovado.md:78`.

### B2. Dois casos

Exemplos hipotéticos. Competência 01/2027, janela 21/12/2026–20/01/2027, data de início satisfeita, sem marca externa de paga, lista conhecida e outras pessoas produzindo linhas. Fundamentos da simulação: `app/folha/export.py:981-1000`, `app/docs/CORTES.md:2216-2217`.

**Caso 1 — Pessoa que entrou depois**

- 10/01: mensal gerado sem P.
- 12/01: P passa a integrar a seleção, com zero linhas.
- 13/01: regeneração produz bytes idênticos.
- 15/01: P é desligada.

| Tratamento da regeneração | Resposta da trava |
|---|---|
| Conservar o registro e a lista de 10/01 | P está fora do vigente. Pode gerar rescisão se houver eventos. |
| Gravar nova versão com a lista de 13/01 | P consta do vigente. Recusa a rescisão até nova regeneração que a exclua ou acerto no Domínio. |

Fundamento: `app/docs/CORTES.md:2216-2217`.

**Caso 2 — Pessoa que saiu depois**

- 10/01: mensal gerado incluindo P, com zero linhas dela.
- 12/01: P é desligada e deixa a seleção.
- 13/01: regeneração produz bytes idênticos.

| Tratamento da regeneração | Resposta da trava |
|---|---|
| Conservar o registro e a lista de 10/01 | P continua no vigente. Recusa. O comando idêntico não consegue liberar a rescisão. |
| Gravar nova versão com a lista de 13/01 | P consta somente do mensal substituído. Gera com confirmação e motivo escrito. |

Fundamento: `app/folha/export.py:981-990`, `app/docs/CORTES.md:2216-2217`.

**Risco de pagamento duplicado:** nenhum valor de P foi lançado nesses dois TXT, pela premissa dos exemplos. A importação e o pagamento efetivos no Domínio são [nao verificado].

**Risco de bloquear a rescisão:** existe nos dois casos, conforme a vigência da lista. A tela mensal oferece caminho de regeneração porque cria nova versão mesmo com bytes iguais. `app/folha/views.py:352-357`, `app/docs/CORTES.md:2216`.

### B3. O que as leis respondem

- **L-080:** preserva a identidade pelo cadastro. Não responde à mudança da seleção com bytes idênticos. `app/docs/LEIS.md:109`, `app/docs/CORTES.md:2217`.
- **L-097:** resolve o pagamento da HE sem decisão. Não define a vigência da lista. `app/docs/LEIS.md:117`.
- **L-113:** manda refazer quando o export diverge e conservar a versão anterior. Não resolve a igualdade dos bytes com seleção diferente. `app/docs/LEIS.md:160-161`.
- **DINHEIRO, item 3:** fixa um TXT vigente e preserva os anteriores. Não especifica quando o comando idêntico constitui outra geração. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`.
- **Contrato aprovado:** manda completar a lista faltante do vigente quando o comando retorna arquivo idêntico. Não define o caso de lista já conhecida e seleção diferente. Anexo `x_1_contrato_aprovado.md:85-87`.

**A decisão permanece aberta.** Duas opções para Ronald:

| Opção | Custo |
|---|---|
| Conservar registro e lista quando os bytes coincidem | Preserva o comportamento do comando, mas pode manter barrada uma pessoa já retirada da seleção. |
| Criar nova versão quando a seleção diverge, mesmo com hash igual | Atualiza a participação vigente e preserva a anterior. Muda o comportamento do comando e pode bloquear quem entrou sem produzir linhas. |

Fundamentos: `app/folha/management/commands/regerar_txt_dominio.py:118-129`, `app/docs/CORTES.md:2216-2217`.

Em ambas, a lista anteriormente capturada deve permanecer como evidência daquela geração. `app/docs/CORTES.md:2217`.

## O que ficou [nao verificado]

- Execução das portas de HE com desligados reais e atualização efetiva dos valores lavrados.
- Importação dos TXT e pagamentos no Domínio.
- Frequência em produção de regenerações idênticas com seleção diferente.
- Testes de navegador e banco dos dois cenários propostos. [nao verificado]
- Identidade Git do HEAD da cópia.

## 27/12 05:23 · sessao 112beb7851cf · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e opus conferir DIFF | onde: bin/relato_afirma_com_prova.py:99

**Entrega do lote 1E:** [r.md](/tmp/tmp.npHj7T0BtL/r.md), com E-1 a E-5, destinos simulados e seis mutantes descritos literalmente.

- Código: 116 linhas de diff, teto 120.
- Testes: 65 linhas de diff, teto 65. [nao verificado]

Os mutantes cobrem omissão da prova, troca da fotografia, omissão da raspagem, omissão do pathspec, interrupção do ESTADO e envio parcial ao gist. [/tmp/tmp.npHj7T0BtL/r.md:20](/tmp/tmp.npHj7T0BtL/r.md:20)

Conferência sintática concluída. RED, mutantes e suíte [nao verificado]. A certificação cabe ao Code e ao opus. [nao verificado]

## 27/12 05:23 · sessao 061e55a8ba8e · - · - · origem=Ronald (tmux)

- As portas de decisão HTTP encontradas são a individual, a recusa em lote e a autorização por período com prévia. Todas pertencem à Gestão de HE. `app/ponto/urls.py:18-26`.
- Central, Resolver, Folha e Relatórios remetem à Gestão de HE. `app/chamados/views.py:846-866`, `app/chamados/services/resolver.py:54-73,206-209`, `app/folha/portas_retencao.py:67-69`, `app/relatorios/views.py:28-60`.
- O POST individual aceita cadastro desligado e verifica permissão `autorizar_he`, estado, data, motivo e minutos positivos. A condição de corte no desligamento não existe nessa porta. `app/ponto/views.py:529-544`, `app/ponto/portas/he.py:194-228`.
- O lote explícito de recusa também aceita desligado. O lote pelo retrato e a autorização por período dependem de a pessoa constar desse retrato. `app/ponto/views.py:580-623,655-679`, `app/ponto/services/gestao_he.py:428-434`.
- O endereço existente é `/ponto/gestao-he/?empresa=<id>&mes=<mês da competência>&ano=<ano>&colab=<id>&dia=AAAA-MM-DD#foco-he`. `app/config/urls.py:29`, `app/ponto/views.py:172-186`.
- O endereço falha em apresentar a pessoa ausente da foto, cujo universo é limitado a `situacao='ativo'`. A relavra individual pode acrescentar linha, mas a próxima lavratura em lote exclui novamente. `app/ponto/services/he_pendente_lavrado.py:156-183,287-310`, `app/ponto/services/gestao_he.py:258-270,350-352`.
- A menor mudança para garantir o link existente consiste em incluir desligados pertinentes à competência no escritor do retrato e limitar seus dias à demissão, inclusive. `app/ponto/services/he_pendente_lavrado.py:156-161,178-183`. Exige aval para tocar `ponto/`.
- Execução das portas com desligados e resultados posteriores da relavra [nao verificado].

## 27/12 05:22 · sessao ac8dc79cc149 · - · - · origem=Ronald (tmux)

**B1.** A tela grava um novo registro a cada geração bem-sucedida, inclusive com hash idêntico, e torna-o vigente. O comando encerra para aquela empresa, mesmo com `--aplicar`, quando o hash coincide. Ele grava os arquivos locais de comparação, mas não um novo registro no banco. `app/folha/views.py:333-357,372-381`; `app/folha/models.py:164-167,204-218`; `app/folha/management/commands/regerar_txt_dominio.py:80-129`.

O montador devolve separadamente as pessoas selecionadas e as linhas produzidas. Uma pessoa selecionada pode contribuir com zero linhas. `app/folha/export.py:828-859`.

**B2.** Exemplo hipotético, competência 01/2027, geração em 10/01, regeneração em 13/01, demais requisitos satisfeitos e sem pagamento externo.

- Pessoa A entra na seleção dia 12/01, sem linhas, e é desligada dia 15/01. Se mantida a lista original, está fora do vigente e pode gerar sua rescisão se houver eventos. Se registrada nova versão com a seleção atualizada, fica barrada até regeneração que a exclua ou acerto pelo Domínio.
- Pessoa B foi selecionada dia 10/01, sem linhas, e desligada dia 12/01. Mantida a lista original, fica barrada e o comando idêntico não resolve. A geração pela tela pode criar novo vigente sem B. Nesse cenário, B consta somente do arquivo substituído e precisa confirmar e informar motivo.

Fundamento dos dois casos: `app/folha/export.py:54-60,985-990`; `app/docs/CORTES.md:2216-2217`. Não existe duplicação de valor proveniente dos dois TXT idênticos nesses exemplos de zero linhas. Pagamento efetivo ou importação no Domínio [nao verificado].

**B3.** A L-080 preserva identificação pelo cadastro, a L-097 exclui HE sem decisão e a L-113 manda refazer quando o export diverge. Nenhuma determina a vigência quando somente a seleção muda. `app/docs/LEIS.md:109,117,160`. DINHEIRO item 3 e o último aval exigem preservação do histórico, mas não resolvem essa lacuna. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`; `app/docs/CORTES.md:2217`.

Duas opções para decisão do Ronald:

- Preservar o registro e a lista original diante da igualdade dos bytes. Conserva a semântica do comando, mas pode manter bloqueada a pessoa que saiu da seleção.
- Registrar nova versão quando a seleção mudar, mesmo com hash igual, mantendo o registro anterior. Permite atualizar a vigência da participação, mas muda a semântica do comando e pode bloquear quem entrou sem produzir linhas.

`app/folha/management/commands/regerar_txt_dominio.py:118-129`; `app/docs/CORTES.md:2216-2217`.

## 27/12 05:19 · sessao fa572193c359 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: despachar B1a e resolver as lacunas da fonte antes de B1c | onde: app/ponto/services/dia_pago.py:836

# FOLHA-GESTAO-ETAPA-2 — Parte B, fatia 1

## Ordem dos lotes

| Lote | Entrega | Por que nesta ordem |
|---|---|---|
| B1a | Três tabelas e restrições | Estabelece a identidade e a integridade do acervo. `app/folha/models.py:77-138` |
| B1b | Guarda de quem entrou no mensal | Produz a evidência que sustentará a trava por pessoa. `app/folha/export.py:804-859` |
| B1c | Fonte lavrada e montagem das linhas | Prova o dinheiro individual antes de permitir sua emissão. `app/ponto/services/dia_pago.py:836-914` |
| B1d | Data de início e trava por pessoa | Decide a elegibilidade em todas as versões do mensal. `app/folha/services/competencia_paga.py:23-63` |
| B1e | Escritor do TXT individual e correção | Reúne fonte, trava e persistência numa transação. `app/folha/export.py:601-620` |
| B1f | Gaveta, download e aviso de correção | Publica as respostas dos serviços anteriores. `app/folha/views_rescisao.py:27-111` |
| B1g | Emendas textuais e pétrea | Registra a exceção autorizada, com recibo próprio. `CLAUDE.md:344-357` |

Os três cortes de x_5 constam em `app/docs/CORTES.md:2215-2217`. Prevalece x_1 consolidado. Seleção múltipla e arquivo conjunto pertencem à fatia 2.

**Apetite comum:** uma passada por lote, até 400 linhas de alteração. Acima disso, repartir o lote. Duas voltas de correção no total da fatia 1. Bloqueio na segunda volta encerra a fatia e volta ao Ronald. `app/docs/PROMPTS.md:4421-4424` e x_1.

**Base:** primeiro lote na cópia indicada, `19a9fecc6f318d3b0b0ba12a463810ba95884be0`. Os seguintes recebem o HEAD aceito do anterior. A cópia está acessível, mas não contém `.git`; identidade do HEAD por Git [nao verificado].

## Mapa do TXT mensal atual

### Quem grava

| Caminho | Situação na cópia |
|---|---|
| Tela | `gerar_dominio_txt`, POST, `editar_folha`, transação. `app/folha/views.py:165-174` |
| Trava da tela | `travar_entrega(empresa.pk)` antes da porta. `app/folha/views.py:214-218` |
| Seleção | Apuração em memória, classificação e IDs que entram. `app/folha/views.py:255-265` |
| Montagem | Usa os mesmos itens e fechamentos da classificação. `app/folha/views.py:300-312` |
| Gravação | Valida, forma conteúdo, nome, trilha e chama `ExportacaoDominio.registrar`. `app/folha/views.py:314-357` |
| Comando | `regerar_txt_dominio`, `--aplicar`, ator, motivo, transação e mesma trava. `app/folha/management/commands/regerar_txt_dominio.py:54-75` |
| Comando, fonte | Monta pelo gravado e calcula o hash. `app/folha/management/commands/regerar_txt_dominio.py:90-103` |
| Comando, gravação | Se idêntico, encerra. Se divergente e autorizado, registra e invalida o anterior. `app/folha/management/commands/regerar_txt_dominio.py:111-129` |
| Escritor comum | `ExportacaoDominio.registrar`. A invalidação tem porta própria. `app/folha/models.py:173-218` |
| Selo do escritor | `app/core/portas.py:504-517` |

### Quem lê cada campo

| Campos do mensal | Leitores |
|---|---|
| Empresa, mês, ano, data, PK | Vigência, K6, K10 e comando. `app/folha/models.py:151-167,233-259`, `app/folha/export.py:670-708`, `app/folha/services/competencia_paga.py:23-63` |
| Conteúdo, nome | Download TXT/PDF e histórico. `app/folha/views.py:656-671,949-967`, `app/folha/pdf_export.py:198-218` |
| Hash, conteúdo, total de linhas | Vigia, comparação e regeneração. `app/folha/services/vigia_txt.py:200-258,300-321`, `app/folha/export.py:769-791` |
| Autor, data, nome, quantidade, reexportação, hash | Histórico e histórico da Gestão. `app/folha/services/exportacoes.py:13-24`, `app/templates/folha/historico_exportacoes.html:17-30`, `app/folha/views_gestao.py:206-209`, `app/templates/folha/_gestao_historico.html:16-22` |
| Invalidação, motivo, substituição | K6, regeneração e Haiku Export. `app/folha/export.py:694-708`, `app/folha/haiku_export.py:38-107` |
| Matrícula contida no TXT | Preservação de quem foi entregue na classificação mensal perante HE pendente. `app/folha/export.py:1119-1134` |
| Entrega e pagamento derivados | Guarda da célula, marco do fechamento e K9. `app/folha/export.py:711-742`, `app/ponto/services/fechamento.py:1905-1937` |

**Trava existente:** `travar_entrega` toma a linha de Empresa com `select_for_update(no_key=True)`, dentro de `atomic`, antes da trava da pessoa. A marcação e a desmarcação de paga usam a mesma porta. `app/folha/export.py:601-620,652-667`, `app/folha/services/competencia_paga.py:93-137`.

## LOTE B1a

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1a  
APETITE: esquema e integridade do banco.

ARQUIVOS: `app/folha/models.py:105`, migration nova em `app/folha/migrations/`, teste novo de esquema. Precedente `app/folha/migrations/0014_competenciapagaforadosistema.py:7-39`.

leitores:
- Vigência mensal, `app/folha/models.py:233-259`.
- K6 e K10, `app/folha/export.py:670-708`, `app/folha/services/competencia_paga.py:23-63`.

escritores:
- Registro e invalidação mensal, `app/folha/models.py:173-218`.
- Escritores de rescisão a serem ligados no B1e.

decisoes:
- H1. Uma migration de `folha/` reúne as três tabelas autorizadas em `app/docs/CORTES.md:2215-2217`.
- H2. Participação mensal guarda FK do arquivo, FK da pessoa, código e empresa utilizados. Restrição única por arquivo e pessoa.
- H3. Distinguir lista ausente, lista capturada na geração e lista acrescentada posteriormente pelo comando. Ausência de filhos sozinha não comprova ausência de participação.
- H4. Arquivo rescisório guarda conteúdo, nome, autor, data e total de linhas. Participação rescisória guarda arquivo, pessoa, episódio de desligamento, competência, código utilizado, HE excluída por dia, motivo e substituição.
- H5. O banco recusa duas participações vigentes para a mesma pessoa e desligamento por restrição única condicional. FKs preservam a identidade e o histórico. Referência de implementação em `app/folha/models.py:77-99`.
- H6. Não preencher participantes de mensais antigos. A migration não altera conteúdo, hash ou vigência dos registros existentes.

RED na BASE:
- `test_esquema_tres_tabelas`: as três estruturas ainda não existem.
- `test_banco_recusa_duas_rescisoes_vigentes`: falta a restrição física.
- `test_banco_recusa_participante_mensal_repetido`: falta a restrição física.
- `test_lista_ausente_difere_da_lista_completa`: falta representação dos estados.

GUARDA: `test_migration_preserva_acervo_mensal`, com registros anteriores à migration, compara todos os campos originais e K6/K10 antes e depois.

perguntas de lei: 0

DEFEITOS A PLANTAR: retirar a unicidade parcial, retirar a unicidade mensal, trocar FK por código Domínio, confundir ausência de lista com lista completa.

PROIBIDO: backfill por código, apagar histórico, alterar `ponto/`, executar migration em produção. `app/docs/CORTES.md:2217`, `CLAUDE.md:194-196`.

ENTREGA: esquema, RED/VERDE, recusas efetivas do banco, demonstração da reversibilidade e prova do acervo preservado. [nao verificado]

## LOTE B1b

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1b  
APETITE: ligar os dois escritores mensais à guarda.

ARQUIVOS: `app/folha/models.py`, `app/folha/export.py`, `app/folha/views.py`, `app/folha/management/commands/regerar_txt_dominio.py`, selo de escritor e testes específicos.

leitores:
- Seleção do mensal, `app/folha/export.py:804-859`.
- Tela, `app/folha/views.py:255-265,300-312`.
- Comando, `app/folha/management/commands/regerar_txt_dominio.py:90-129`.

escritores:
- `ExportacaoDomino.registrar`, nome correto da classe na base `ExportacaoDominio`, `app/folha/models.py:204-218`.
- Tela e comando, `app/folha/views.py:354-357`, `app/folha/management/commands/regerar_txt_dominio.py:123-129`.

decisoes:
- H1. Um escritor comum da lista, na mesma transação da gravação mensal. Reaproveitar os IDs que o montador já devolve.
- H2. Fotografar código e empresa dos mesmos objetos utilizados na montagem. Nenhuma segunda classificação.
- H3. Guardar quem entrou mesmo quando aquela pessoa produziu zero linhas.
- H4. No comando idêntico com `--aplicar`, preencher a lista faltante do vigente. Preservar PK, data, nome, conteúdo e hash.
- H5. Preservar a origem tardia da lista para que os ausentes nela continuem com a incerteza histórica prevista em x_1.
- H6. Comando de leitura, recusa da porta ou falha de layout não grava participação.
- H7. Manter a trava existente e a ordem dos objetos da montagem. `app/folha/export.py:601-620,804-859`.

RED na BASE do lote:
- `test_tela_guarda_todos_que_entram_inclusive_zero_linhas`.
- `test_comando_guarda_mesma_selecao`.
- `test_comando_identico_completa_lista_legada`.
- `test_falha_da_lista_desfaz_registro_do_arquivo`.

Todos caem pela ausência da guarda nos caminhos reais.

GUARDA: `test_mensal_byte_a_byte_antes_depois` executado na base original e depois de B1a/B1b, pela tela e pelo comando. Mesmos cadastros, batidas, relógio e competência. Comparar IDs selecionados, motivos de exclusão, decisão da porta, linhas ordenadas, CRLF, nome, hash SHA-256 e carimbo de aprovação. `app/folha/export.py:553-581`, `app/folha/views.py:255-357`.

perguntas de lei: 0

DEFEITOS A PLANTAR: guardar somente matrículas das linhas, excluir pessoa sem evento, omitir o comando idêntico, gravar fora de `atomic`, alterar um terminador CRLF.

PROIBIDO: mudar `classificar_export`, quem entra, porta, fonte de cálculo mensal ou código do cadastro. `app/docs/CORTES.md:2217`.

ENTREGA: prova pré/pós da igualdade do mensal e os quatro REDs verdes pelos dois caminhos reais.

## LOTE B1c

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1c  
APETITE: fonte individual e montagem, sem gravação de arquivo.

ARQUIVOS: `app/folha/services/rescisao.py`, `app/folha/export.py`, testes específicos. Despacho condicionado à resolução da cobertura lavrada indicada no fim.

leitores:
- Recorte, `app/folha/services/rescisao.py:12-16`.
- Leitor da gaveta, `app/relatorios/cartao_pela_celula.py:326-378`.
- Soma e linhas diárias, `app/ponto/services/dia_pago.py:836-940`.
- Rubricas, `app/folha/export.py:388-474`.
- Faltas decididas, `app/folha/export.py:169-185`.

escritores:
- Nenhum escritor de dinheiro novo. A lavratura existente continua autoridade pela L-095, `app/docs/LEIS.md:115`.

decisoes:
- H1. Do início da competência da empresa ao desligamento inclusive, pela janela existente. L-026, `app/docs/LEIS.md:77`.
- H2. Ler lavratura diária. Comprovar cobertura antes de emitir, inclusive quando há alguns dias lavrados e outros ausentes.
- H3. Adaptar as somas ao insumo do montador existente, em memória. Reutilizar `montar_linhas_export`, rubricas, integração e validador.
- H4. Faltas usam `datas_falta_janela` até a demissão. Dia sem batida permanece informativo. `app/folha/export.py:169-185,1372-1374`.
- H5. Arredondar as parcelas da competência como o mensal, antes da composição da rubrica 8069 pela função `rubrica_atraso_parcial`. `app/ponto/services/fechamento.py:1286-1287`, `app/folha/export.py:400-417`.
- H6. A jornada iniciada na demissão conserva a saída na madrugada seguinte. L-085, `app/docs/LEIS.md:119`.
- H7. Código ausente ou não numérico recebe o motivo correspondente do mensal. Código de largura inválida é recusado pelo layout. `app/colaboradores/services/cadastro.py:53-60`, `app/folha/export.py:266-309,991-1001`.
- H8. Sem evento a lançar, recusar arquivo vazio. Reflexo de DSR e baixa do banco permanecem no Domínio. `app/folha/views.py:314-332`, `app/folha/export.py:466-474`.

RED na BASE:
- `test_rescisao_le_lavrado_ate_demissao`.
- `test_rescisao_recusa_buraco_diario`.
- `test_8069_arredonda_partes_como_mensal`.
- `test_faltas_param_na_demissao`.
- `test_rescisao_codigo_invalido_e_sem_evento`.

A base dispõe da fonte e do montador mensal, mas ainda não da emissão individual recortada.

perguntas de lei: 0

DEFEITOS A PLANTAR: ler fechamento gravado, incluir ajuste mensal, arredondar somente depois da soma, incluir dia posterior, converter dia sem batida em falta, emitir arquivo vazio.

PROIBIDO: recalcular dinheiro, tocar `ponto/`, regravar competência 10, criar montador paralelo ou mudar rubrica mensal. L-002 e L-095, `app/docs/LEIS.md:60,115`.

ENTREGA: valor esperado pela regra em cada caso, igualdade da rubrica 8069 e repetição da guarda mensal de B1b.

## LOTE B1d

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1d  
APETITE: cadastro da vigência de início e veredito individual. Despacho após resolver o encaixe da data no esquema.

ARQUIVOS: `app/folha/services/rescisao.py`, cadastro de empresa e respectivos testes. Superfícies existentes em `app/colaboradores/models.py:40-46`, `app/colaboradores/views.py:597-662`, `app/templates/colaboradores/empresa_form.html:54`.

leitores:
- K2, K4, K6, K9 e K10, `app/core/juizes.py:180-189,339-367`.
- Marca externa, `app/folha/services/competencia_paga.py:46-63`.
- Histórico de vínculo, `app/colaboradores/models.py:548-589`.
- Cadastro da empresa, `app/core/configuracao_efeito.py:183-239`.

escritores:
- Cadastro da empresa pela porta `app/colaboradores/services/estrutura.py:15-26`.
- Marca externa pelas portas existentes, `app/folha/services/competencia_paga.py:93-137`.
- Guarda mensal de B1b.

decisoes:
- H1. Uma função em `app/folha/services/rescisao.py` responde à participação da pessoa em TXT mensal daquela competência, por PK, transversalmente às empresas.
- H2. Essa função consulta o K6 para reconhecer vigência e reúne participação vigente, participação antiga, incerteza legada e ausência comprovada.
- H3. Data de início por empresa; ausente ou demissão anterior recusa antes das demais regras. Vale também na consulta da competência anterior.
- H4. Marca externa ativa da empresa e competência é lida diretamente do cadastro. O K10 preserva sua preferência pela fonte TXT.
- H5. Participação vigente recusa. Participação exclusivamente antiga ou arquivo sem lista exige confirmação e motivo escrito individual.
- H6. Transferência formal registrada na competência acrescenta a incerteza prevista no contrato. Edição posterior de código ou empresa jamais apaga participação conhecida. `app/colaboradores/views.py:1553-1584,1632-1652`.
- H7. Competência anterior mantém destino mensal pela H12. Na gaveta, informar o arquivo vigente quando a participação já existe. `app/folha/export.py:981-990`.
- H8. Correção exige episódio anterior da própria pessoa. Marca de paga externa não bloqueia correção, mas participação no mensal vigente bloqueia.

**Juiz único:** K2 responde elegibilidade mensal; K4, tranca; K6, entrega vigente por empresa; K9, fechamento para célula; K10, pagamento registrado por empresa. Nenhum responde participação histórica por cadastro da pessoa. `app/core/juizes.py:339-367`. A função nova compõe essas autoridades dentro do serviço rescisório. Não registrar juiz novo em `core/juizes.py`, cujo corte literal é exigido por `CLAUDE.md:74-76`.

RED na BASE: os testes de trava por pessoa, arquivo antigo, transferência, marca externa, data de início e competência anterior da matriz abaixo. Caem pela inexistência do veredito individual. [nao verificado]

perguntas de lei: 0

DEFEITOS A PLANTAR: usar matrícula como chave, consultar só a empresa atual, tratar mensal antigo como ausência comprovada, usar K10 booleano como recusa geral, inverter a precedência da data de início.

PROIBIDO: juiz novo de competência paga, alterar K10, criar marca para bloquear 10/11, reclassificar o mensal. `app/docs/CORTES.md:2216-2217`.

ENTREGA: uma resposta individual por situação, compartilhada por leitura e emissão.

## LOTE B1e

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1e  
APETITE: escritor rescisório, idempotência e concorrência.

ARQUIVOS: `app/folha/services/rescisao.py`, `app/folha/models.py`, `app/core/portas.py:504-517`, testes transacionais. 

leitores:
- Fonte de B1c e veredito de B1d.
- Decisões de HE, `app/ponto/services/gestao_he.py:69-107`.
- Pendências por dia e minutos, `app/folha/porta_export.py:160-205`.
- Histórico do desligamento efetivo, `app/colaboradores/services/desligamento.py:191-205,230-232,260-266`.

escritores:
- Um escritor do arquivo e da participação rescisória em `folha/`.
- Escritor mensal de B1b permanece próprio.
- Trava existente da pessoa, `app/chamados/models.py:3238-3248`.

decisoes:
- H1. Identificar o episódio efetivo, distinguindo agendamento, reativação e novo desligamento.
- H2. Abrir uma transação, tomar `travar_entrega` das empresas consultadas em ordem de PK, depois a trava da pessoa. Reler permissão, cadastro, participação mensal, marca de paga, fonte e versão rescisória dentro dela. `app/folha/export.py:601-620,652-667`.
- H3. A consulta transversal inclui acervo de empresas antigas. O filtro de empresas visíveis serve à UI. `app/colaboradores/queries.py:78-87`.
- H4. Primeira emissão grava arquivo e participação juntos. HE sem decisão fica fora do pagamento, com dias e minutos registrados. L-097, `app/docs/LEIS.md:117`.
- H5. Nova solicitação sem alteração devolve a cópia guardada. Correção exige motivo, gera a pessoa inteira, conserva o anterior e substitui a participação do mesmo desligamento.
- H6. A substituição deve respeitar a unicidade condicional também durante a escrita. Qualquer falha desfaz conjuntamente novo arquivo, participação e alteração da vigência anterior.
- H7. Dois cliques simultâneos: uma emissão vigente, segundo clique devolve a mesma cópia. Duas correções simultâneas não criam dois vigentes.
- H8. Mensal vence a trava: rescisão relê a lista e recusa quando a pessoa consta. Rescisão vence: mensal mantém a H12 e sua seleção atual. Marca externa vence: primeira emissão recusa.
- H9. Permissão `editar_folha` e escopo da pessoa em cada ato. `app/colaboradores/mixins.py:238-265,322-349`.

RED na BASE do lote: `test_duplo_clique_um_vigente`, `test_corrige_so_o_mesmo_desligamento`, `test_mensal_concorrente_vence`, `test_marca_paga_concorrente_vence`, `test_correcao_falha_desfaz_tudo`.

Usar conexões independentes e sincronização determinística. Precedente de teste de concorrência em `app/folha/tests/test_he_retem_so_o_colab.py:426`.

perguntas de lei: 0

DEFEITOS A PLANTAR: retirar trava de outra empresa, ler veredito só antes da transação, trocar ordem de locks, gravar arquivo fora da transação, substituir por pessoa sem episódio, emitir somente diferença.

PROIBIDO: segunda trava de entrega, segunda autoridade de dinheiro, emissão rescisória em `ExportacaoDominio`, modificar seleção mensal.

ENTREGA: arquivo individual baixável pelo serviço, histórico íntegro, recusas do banco e provas de concorrência.

## LOTE B1f

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1f  
APETITE: gaveta, emissão, cópia e aviso de correção.

ARQUIVOS: `app/folha/views_rescisao.py`, `app/folha/urls.py`, `app/folha/services/rescisao.py`, `app/templates/folha/_rescisao_posicao.html`, `_rescisao_lista.html`, testes de tela.

leitores:
- Gaveta e posição, `app/folha/views_rescisao.py:27-57`.
- Busca inclusive de reativados, `app/folha/services/rescisao.py:19-32`.
- Lista, `app/folha/services/rescisao.py:47-51`.
- Link existente de HE, `app/ponto/views.py:172-186`.
- Decisão vigente de HE, `app/ponto/services/gestao_he.py:69-107`.

escritores:
- Serviço de B1e, por POST.
- Porta de decisão de HE existente, `app/ponto/views.py:508-555`.

decisoes:
- H1. Exibir motivos, arquivo mensal vigente identificado e, exclusivamente nesta gaveta, nome e data de mensal antigo, sem acesso ao conteúdo antigo.
- H2. Mostrar identificação explícita da incerteza. Confirmação e motivo escrito são por pessoa.
- H3. Antes de gerar, mostrar dias e minutos de HE sem decisão pelo leitor existente. O link precisa permitir encontrar e decidir o dia.
- H4. HE posteriormente autorizada marca a pessoa como necessitando correção na lista. Preservar a referência dos dias excluídos na emissão.
- H5. Cópia rescisória existente disponível a quem vê a folha e tem acesso à pessoa. Gerar e corrigir exigem `editar_folha`.
- H6. Corr

[truncado em 20000 de 32805 caracteres]

## 27/12 05:15 · sessao 614a3768ba6b · - · - · origem=Ronald (tmux)

**Mapa mensal conferido na cópia.**

- Tela: atomic e permissão em `app/folha/views.py:165-174`; trava e porta em `214-218`; classificação e objetos em `255-265`; montador em `300-312`; conteúdo, validação e nome em `314-339`; escritor em `345-357`.
- Comando: atomic e trava em `app/folha/management/commands/regerar_txt_dominio.py:54-75`; montagem gravada e hash em `90-103`; retorno antecipado quando idêntico em `111-120`; escritor e invalidação em `123-129`.
- Escritor comum: `app/folha/models.py:204-218`. Invalidação em `173-201`. `app/core/portas.py:504-517` restringe os escritores.
- Montador retorna a seleção de pessoas independentemente da quantidade de linhas emitidas, conforme `app/folha/export.py:804-859`. Guardar essa seleção com o cadastro e fotografia do código e empresa empregados.
- O caso de regeneração idêntica exige preservar a informação de que o arquivo foi originalmente emitido sem lista. Acrescentar sua lista agora não transforma a ausência de determinada pessoa em prova histórica.

**Autoridades relacionadas.**

- K6 verifica entrega da tripla e exclui vigente invalidado. `app/folha/export.py:670-708`.
- K9 considera K6 e holerite publicado. `app/folha/export.py:711-742`.
- K10 considera K6 ou marca ativa, privilegiando a primeira fonte. `app/folha/services/competencia_paga.py:23-63`.
- A classificação mensal extrai matrículas do conteúdo somente para preservar a entrega diante da HE pendente. `app/folha/export.py:1119-1134`.
- A nova consulta de pertencimento individual deve morar em serviço de `folha/`, reutilizando K6 para determinar quais mensais valem. Alterar o registro de juízes requer corte literal. `CLAUDE.md:74-76`.

**Concorrência.**

`app/folha/export.py:601-620` tem a trava de Empresa comum ao mensal, ao comando e à marca externa (`app/folha/services/competencia_paga.py:93-132`). A rescisão deve tomá-la para todas as empresas pertinentes, ordenadas por PK, antes da trava de pessoa existente em `app/colaboradores/services/colaborador.py:72-81`. O universo interno não deve ser limitado ao filtro de UI, conforme `app/colaboradores/queries.py:78-87`.

**Migration.**

O contrato exige as três tabelas numa migration de folha. A data inicial pertence à Empresa de outro app, `app/colaboradores/models.py:40-46`, cujo precedente de campo está em `app/colaboradores/migrations/0030_empresa_dia_inicio_competencia.py:6-17`. Se uma única migration incluir obrigatoriamente também esse campo, a estratégia cross-app permanece [nao verificado].

Nenhum arquivo alterado.

## 27/12 05:15 · sessao aac42a60ac01 · - · - · origem=Ronald (tmux)

**Fonte diária e montagem:** `app/folha/services/rescisao.py:12-16,91-139` define o recorte. `app/ponto/services/dia_pago.py:836-914` fornece a soma lavrada, excluindo ajustes de DSR e banco. O montador único está em `app/folha/export.py:804-859`, e admite insumos em memória. As faltas decididas por intervalo vêm de `app/folha/export.py:169-185`.

**Arredondamento:** as parcelas mensais são arredondadas antes da composição da rubrica 8069 (`app/ponto/services/fechamento.py:1286-1287`, `app/folha/export.py:400-417`). O teste deve distinguir 0,014 + 0,014 h, que resulta em 0,02 h pelo mensal e 0,03 h ao arredondar somente depois da soma.

**Duas lacunas para o contrato:**

- A cobertura atual comprova existência de uma linha diária por competência, insuficiente para provar todos os dias. Folgas sem ocorrência podem legitimamente não possuir linha (`app/ponto/services/dia_pago.py:836-914,300-311,386-423`). Falta definir o universo cuja lavratura é obrigatória.
- A Gestão de HE lista exclusivamente o retrato, cuja apuração em lote seleciona ativos. O link existente pode abrir sem a pessoa desligada (`app/ponto/services/he_pendente_lavrado.py:155-159`, `app/ponto/views.py:943-966`). A posição já dispõe das pendências e dos estados vivos (`app/ponto/services/espelho.py:952-967`), porém assegurar a decisão pela porta existente quando o retrato não contém a pessoa exige resolução compatível com o aval que proíbe tocar `ponto/`.

A proposta detalhada de testes, autoridades e respectivos arquivos foi encaminhada ao agente principal. Nenhum arquivo alterado. [nao verificado]

## 27/12 05:14 · sessao 3ad637298752 · - · - · origem=Ronald (tmux)

- A guarda de participação deve consultar a lista pelo cadastro da pessoa, transversalmente às empresas, em uma função de `app/folha/services/rescisao.py:12-16`. K2, K4, K6, K9 e K10 respondem outras perguntas (`app/core/juizes.py:180-189,339-367`).
- A marca externa ativa precisa ser consultada diretamente, pois K10 prioriza o TXT (`app/folha/services/competencia_paga.py:46-62`).
- A concorrência usa a trava existente das empresas em ordem estável, seguida da trava da pessoa, com releitura dentro da transação (`app/folha/export.py:601-620,652-667`, `app/chamados/models.py:3238-3248`).
- O episódio efetivo aparece no histórico de vínculo, distinguível do agendamento. A reativação limpa a data de demissão (`app/colaboradores/services/desligamento.py:191-205,260-266,315-339`).
- A edição cadastral troca empresa e código sem registrar a transferência. A transferência formal grava histórico (`app/colaboradores/views.py:1553-1556,1573-1584,1632-1652`).
- A gaveta existente usa `ver_folha` e escopo individual. A nova emissão deve conferir `editar_folha` e o mesmo escopo (`app/folha/views_rescisao.py:27-57,90-111`, `app/colaboradores/mixins.py:238-265,322-349`).
- Os três avais encontram-se na cópia (`app/docs/CORTES.md:2215-2217`). O registro de juiz novo exige corte literal (`CLAUDE.md:74-76`).

Pontos a esclarecer: identidade de dois desligamentos efetivos no mesmo dia, preservação da incerteza antiga quando o comando preenche a lista de um TXT idêntico e possibilidade de migration adicional exclusivamente para o campo de Empresa. [nao verificado]

Nenhum arquivo foi alterado.

## 27/12 05:14 · sessao 4ec532c95a92 · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e opus verificar | onde: bin/colher_rc.py:91

- **A-1.** Leitor comum com origem, terminadores, metadados, datas válidas e ordenação decrescente. `app/core/esteira_vigia.py:116` — teste `app/core/tests/test_no_relato_tem_secao_pinada.py:52`.
- **A-2.** Ausência efetiva aceita, erros de leitura propagados. `app/core/esteira_vigia.py:122-155` — testes `app/core/tests/test_no_relato_tem_secao_pinada.py:72` e `bin/tests/test_colher_rc.sh:251`.
- **A-3.** Colheita consulta todo o histórico por `marcas_datadas`, preservando a fotografia do vivo. `bin/colher_rc.py:91-137` — teste `bin/tests/test_colher_rc.sh:225`.
- **A-4.** Casos de RC antigo, marca idêntica, conflito e pasta ausente, vazia ou ilegível. `bin/tests/test_colher_rc.sh:225-260`.

## RED previsto na BASE

A colheita examinava exclusivamente o RELATO vivo. A marca arquivada permitia repetição ou conflito. `bin/colher_rc.py:110-134` na BASE. Execução do RED [nao verificado].

## Mutantes a plantar

**A-1 — aceitar datas inválidas**, `app/core/esteira_vigia.py:149-154`.

Antes:

```python
            try:
                data = datetime.date.fromisoformat(nome[:-3])
            except ValueError:
                continue
            if dias is None or data.isoformat() in dias:
```

Depois:

```python
            if dias is None or nome[:-3] in dias:
```

Morte esperada: `app/core/tests/test_no_relato_tem_secao_pinada.py:52`.

**A-2 — engolir erro da pasta**, `app/core/esteira_vigia.py:135-140`.

Antes:

```python
    except FileNotFoundError:
        try:
            pasta.lstat()
        except FileNotFoundError:
            return fontes
        raise
```

Depois:

```python
    except OSError:
        return fontes
```

Morte esperada: `bin/tests/test_colher_rc.sh:251`.

**A-3 — limitar a consulta a 24 horas**, `bin/colher_rc.py:91`.

Antes:

```python
    fontes = ler_relato(relato)
```

Depois:

```python
    fontes = ler_relato(relato, dias=[
        time.strftime('%Y-%m-%d', time.localtime(time.time() - s))
        for s in (0, 86400)])
```

Morte esperada: `bin/tests/test_colher_rc.sh:245`.

**A-3/A-4 — regravar o histórico no vivo**, `bin/colher_rc.py:137`.

Antes:

```python
        novo_relato = ''.join(linhas)
```

Depois:

```python
        novo_relato = ''.join(linhas) + ''.join(
            ''.join(ls) for _, ls, _ in fontes[1:])
```

Morte esperada: `bin/tests/test_colher_rc.sh:236`.

## Diff e conferência

| Arquivos autorizados | Adições | Remoções |
|---|---:|---:|
| Código | 50 | 3 |
| Testes | 79 | 1 | [nao verificado]

Tetos respeitados. `git diff --check` e análise sintática passaram.

Suite, RED executado, morte dos mutantes e comportamento em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/colher_rc.py:110 (BASE), testemunha=bin/rc_sem_colher.py:190, RED=bin/tests/test_colher_rc.sh:225, quem-mais-le=censo x_2 do brief, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:09 · sessao e288b4aca355 · RELATO-ENXUTO-1212-1305 · verificador · origem=Code

RESUMO: verde | divergencias 0 | proximo: incorporar as observacoes ao brief e abrir lote 1A na vaga de instrumento | onde: CLAUDE.md:273-282 [nao verificado]

## 1. O aval contra o código de hoje

Os leitores citados continuam pertinentes, com uma exceção confirmada quanto ao `gerar_estado`.

| Leitor | Situação na cópia |
|---|---|
| Stop | Usa `bloco_do_topo` e o juiz `_estacionadas`. `bin/hook_stop_fila1.py:540-590,1732-1778` |
| RC | Lê o RELATO inteiro e julga RCs das últimas 24 horas. `bin/rc_sem_colher.py:238-260,891-907` |
| Colheita | Consulta marcas históricas para garantir idempotência. `bin/colher_rc.py:94-134` |
| B3 | Fotografa o vivo e julga a elegibilidade das respostas pelo topo. `bin/disjuntor.py:1228-1356` |
| DESPACHO | Procura a exceção no RELATO inteiro. `bin/disjuntor.py:4152-4185` |
| ESTADO | Consome a trilha do disjuntor e a fotografia do disco. Dispensa adaptação. `bin/gerar_estado.py:276-282,302-310` |
| Publicador | Raspa e publica o RELATO vivo. `bin/relato.sh:226-262` |
| Selos | Ainda exigem registros no vivo. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:239-261` |
| Inventário | Resolve referências por caminho, número de linha e identidade da obra. `bin/gerar_inventario.py:376-401` |
| verordem e vercode | Implementação externa [nao verificado]. |

### Mudanças desde o aval

- DIETA implantada no wrapper, incluindo a restrição de subagentes por papel. `bin/codex_pergunta.sh:970-971`
- SELO-SO implantada, com bateria de host por escopo do diff. `bin/suite_impacto.py:289-306`
- Pétrea entregue ao Codex construtor, com os resíduos reservados ao Opus. `bin/codex_pergunta.sh:345-358`
- Fabricante e alarme de sessão ociosa retirados. `app/docs/LAPIDES.md:1008-1018`
- O inventário precisa entrar explicitamente no contrato de rotação. Sua data de introdução permanece [nao verificado]. `bin/gerar_inventario.py:376-430`

A comparação Git integral com 12/12 permanece [nao verificado].

## 2. L-109 e destino dos arquivos

**O aval é suficiente para a alteração específica.** O destino diário e a retenção apenas do dia corrente estão explícitos no literal de Ronald. A decisão de entrada está registrada no recorte fornecido. `x_1_aval.txt:1`, RELATO do x_4:24848.

Há duas redações vigentes a atualizar no marco da fatia 2.

| Local | Alteração |
|---|---|
| `app/docs/LEIS.md:137` | L-109, prazo e destino do arquivamento do RELATO. |
| `.claude/skills/relato-e-pendentes/SKILL.md:18` | Mesma regra operacional. |

**Redação pronta para ambas:**

> O diário dos dias anteriores vai para `app/docs/relato/AAAA-MM-DD.md`, no commit do marco. O RELATO.md guarda o topo vigente e o diário do dia corrente. Conservam-se integralmente os registros e suas evidências. Linhas respondidas acompanham o dia correspondente.

A redação preserva o princípio da L-109 de mover sem apagar e o da L-116 de preservar seções já escritas. `app/docs/LEIS.md:137,157`

Atualizar também as mensagens operacionais dos selos afetados e a referência ao arquivamento em `bin/gerar_cortes.py:131` quando couber no diff. O registro SEUS-CORTES deve permanecer no vivo. `bin/gerar_cortes.py:117-136`

## 3. Lista única das pendências antigas

É compatível com a PARADA 1 e 3 desde que a lista seja uma apresentação das pendências ainda vigentes, conservando suas declarações originais no topo. `CLAUDE.md:191,197-206`

Numerar uma linha à frente do `PAREI:` ou arquivá-la enquanto aberta pode retirar seu efeito mecânico. O juiz interpreta prefixos, identidade da obra e `RESPONDIDA por`. `bin/hook_stop_fila1.py:1759-1778`

**Redação pronta para a fatia 2:**

> Consolidar uma vez, em lista numerada ao Ronald, as pendências sem resposta há mais de sete dias. Preservar no topo as declarações vigentes, com seus prefixos, identidade, números e condição de saída. A baixa ocorre mediante `RESPONDIDA por <aval/hora>`.

A regra de baixa já existe. `.claude/skills/paradas-e-avais/SKILL.md:53-54`

O RED deve demonstrar igualdade do conjunto de obras estacionadas antes e depois do saneamento, pela função `_estacionadas`. `bin/tests/test_parei_estaciona_so_a_obra.sh:112-127`

## 4. Commit em lote [nao verificado]

**Compatível com a L-106.** Existem dois caminhos:

- Repositório privado: documentação no commit do marco. `app/docs/LEIS.md:134`
- Espelho público: commit condicionado à existência de mudanças, pelo timer existente de cinco minutos. `bin/relato.sh:243-262`, `bin/hasner-relato.timer:4-8`

**Redação pronta:**

> Acumular as alterações do RELATO privado até o marco/pouso. O timer existente continua publicando em lote no repositório público. [nao verificado]

A quantidade efetiva de commits exclusivamente documentais e o agrupamento atual por marco permanecem [nao verificado]. [nao verificado]

## 5. Conferência da fatia 1

O leitor comum em `app/core/esteira_vigia.py` cabe na arquitetura existente. Uma função pura de leitura, que entrega conteúdo, origem e fotografia aos juízes existentes, respeita a autoridade destes e a L-007. `app/core/esteira_vigia.py:819-858`, `app/docs/LEIS.md:65`

### Observações a incorporar ao brief

| Ponto | Correção |
|---|---|
| **Legado** | Incluir expressamente `RELATO-ARQUIVO.md` para consumidores que necessitam de registros antigos. O PROXIMO do x_4 já previa vivo, dias e legado. Há registros reais nesse arquivo. `app/docs/RELATO-ARQUIVO.md:25547,25605` |
| **B3** | Preservar a proveniência das respostas originalmente vigentes no topo. Uma citação histórica fora dele jamais deve ganhar elegibilidade pela rotação. `bin/disjuntor.py:1228-1245,1283-1299` |
| **RC** | Provar virada de dia e colisão de marcas com mesmo HH:MM, conservando a semântica V6. `bin/rc_sem_colher.py:190-216,238-260` |
| **Prova** | Conservar também a fiscalização de `RELATORIOS-PLANO.md` e a base de dívida existente. `bin/relato.sh:69-76`, `bin/relato_afirma_com_prova.py:62-118` |
| **Publicação** | Provar e raspar a mesma fotografia completa. O raspador atual pula origens ausentes, portanto cabe ao publicador garantir sua completude. `bin/raspar_publico.py:23-40` |
| **Trava** | A fatia 1 permanece de leitura. Antes de mover, resolver a exclusão concorrente dos escritores prevista no PROXIMO do x_4. A trava do vigia possui resíduos e a colheita utiliza outra trava. `app/core/esteira_vigia.py:843-853`, `bin/colher_rc.py:146-168` |
| **Ordem dos lotes** | Onde x_3 diz «pouso limpo do lote anterior», escrever «entrega conferida do lote anterior na mesma cópia». O pouso será único para a fatia 1, conforme o rito solicitado. `app/docs/LEIS.md:133` |

Acrescentar ao lote 1A o verificador de import tardio antes da reserva da VM. É exigência posterior ao aval, de 26/12. `app/docs/CORTES.md:2343-2350`

O teto permanece 400 linhas de código e 500 de testes, conforme x_3. Se excedido, aplica-se a decisão de apetite da `CLAUDE.md:277-282`. [nao verificado]

## 6. Obras sobrepostas

| Obra | Conferência |
|---|---|
| SELO-LE-O-RELATO-ROTACIONADO | x_4 informa entregue. A cópia ainda contém a linha ABERTO e os selos continuam lendo somente o vivo. Existe inconsistência documental a conferir na abertura. `app/docs/BACKLOG.md:1957`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255` |
| PUBLICADOR-NUMA-PASSADA | Primeira fatia registrada no ar, com saldo posterior. x_4 informa ausência de construção concorrente. `app/docs/RELATO.md:11167`, `app/docs/BACKLOG.md:3394` |
| B3-SOLTA-LE-SO-A-SESSAO-ATUAL | Registrada, com sobreposição em `disjuntor.py`. x_4 informa ausência de construção concorrente. `app/docs/BACKLOG.md:3392` |
| ESMERIL-DA-FABRICA | A volta autorizada refere-se à linha 26 de `test_tentativa.sh`. `app/docs/BACKLOG.md:3025` |
| PECA-E-PISTA | Trabalho de conduta registrado, sem conflito de arquivos informado no x_4. `app/docs/BACKLOG.md:3408` |

Nenhuma dependência bloqueante está demonstrada pelo recorte fornecido. Havendo construção efetivamente concorrente no mesmo juiz ou arquivo, aplica-se a incorporação à obra dona. `CLAUDE.md:273-276`

Estado das worktrees [nao verificado].

## 7. Moratória e rito de abertura

**A moratória específica de dezembro perdeu sua condição de vigência.** O pouso requerido das três obras foi registrado em 13/12. O PUBLICADOR, primeiro instrumento previsto depois dela, também teve seu pouso registrado. `app/docs/PROMPTS.md:3870`, `app/docs/RELATO.md:10438,10447,11167`

Os quatro pousos condicionantes do aval RELATO-ENXUTO também estão registrados. `app/docs/RELATO.md:9615,9664,10894,16528`

A abertura respeita estes portões:

- Vaga após as obras de produto. `.claude/skills/paradas-e-avais/SKILL.md:54-55`
- Recibo válido da conferência, quando exigido. `CLAUDE.md:239-242`
- Volta intermediária antes do verificador. `CLAUDE.md:150-154`
- Bateria de host pela regra vigente, suite inteira certificada e Opus final com APROVA-DIFF. `app/docs/CORTES.md:1482`, `.claude/skills/suite-e-pistas/SKILL.md:17-24`, `CLAUDE.md:348-354`
- Pouso próprio de instrumento e primeiro efeito medido antes da fatia 2. `app/docs/LEIS.md:133`, `.claude/skills/raias-e-pouso/SKILL.md:67-71`

## Ficou [nao verificado]

- Vaga disponível no instante da abertura, recibo efetivo e limpeza Git da cópia.
- Implementação dos leitores externos.
- REDs, defeitos plantados, autoria Git das linhas movidas e privacidade do gist.
- Conservação integral das linhas após a rotação.
- RELATO abaixo de 200 KB, redução dos commits documentais e 24 horas sem falso positivo do RC. [nao verificado]

**Veredito:** incorporar as correções de texto acima e abrir 1A pelo rito existente. A autorização de movimentação continua subordinada à conclusão da fatia 1, à conferência dos leitores e ao primeiro efeito medido. `x_1_aval.txt:1`, `.claude/skills/raias-e-pouso/SKILL.md:67-71`.

## 27/12 05:03 · sessao a164dce97caa · RELATO-ENXUTO-1212-1305 · leitura · origem=Code

RESUMO: achado | proximo: pousar o leitor comum antes dos consumidores | onde: app/core/esteira_vigia.py:819

Vale construir a fatia 1. O crescimento para 6,5 MB informado em x_1 justifica reduzir as leituras integrais recorrentes, especialmente a do juiz RC. O ganho efetivo em segundos ainda é [nao verificado]. `bin/rc_sem_colher.py:891-907`

## Leitor comum

**`app/core/esteira_vigia.py`** deve guardar a função única `ler_relato`. O módulo já concentra as portas de escrita do RELATO, usa a biblioteca padrão e roda no host sem Django. `app/core/esteira_vigia.py:27-47,819-851` `bin/vigia_esteira.sh:8-11`

Já é importado por `bin/disjuntor.py:274-283`, `bin/disco_estado.py:449-458`, `bin/esteira_classes.py:120-123` e `app/core/integrador_lote.py:617`.

Contrato proposto para a função:

- Recebe o caminho explícito do vivo e, opcionalmente, os dias pertinentes.
- Devolve as linhas agrupadas por arquivo, com terminadores, numeração física recuperável e metadados para conferir a fotografia.
- Vivo primeiro, arquivos diários em ordem decrescente de data.
- Pasta ausente ou vazia devolve exatamente o vivo.
- Erro de leitura propaga com identificação do caminho. O `_ler` existente é inadequado porque transforma `OSError` em texto vazio. `app/core/esteira_vigia.py:108-113`
- Preserva a origem necessária ao inventário, ao B3 e à fiscalização de datas. `bin/gerar_inventario.py:390-401` `bin/disjuntor.py:1302-1356` `bin/tests/test_hora_da_secao_nao_e_futura.sh:51-119`

## Dias necessários por leitor

| Leitor | Dias necessários e fundamento | Pasta ilegível |
|---|---|---|
| `rc_sem_colher` | Datas civis abrangidas pelas últimas 24 h. Normalmente hoje e ontem. `bin/rc_sem_colher.py:155,238-260` | RC 1, sem veredito de colheita. |
| `colher_rc` | Histórico inteiro. Aceita RC antigo e verifica idempotência. `bin/colher_rc.py:94-134` | Recusa antes de publicar marca ou PROXIMO. |
| B3 | Resposta posterior ao disparo e à última reprovação. Ler todos os dias enquanto o nome do arquivo não garantir a data da resposta. `bin/disjuntor.py:1228-1299` | Impede soltura por resposta histórica desconhecida. |
| DESPACHO | Histórico inteiro, pois a exceção não expira. `bin/disjuntor.py:4152-4185` | Nega a exceção e identifica a falha. |
| Stop, commit e publicador | Histórico inteiro para prova de ato. `bin/relato_afirma_com_prova.py:36-50,80-118` | Stop bloqueia, commit recusa, publicador retém o RELATO. |
| Registro Fatia 2 | Histórico inteiro enquanto vigorar o contrato do pedido. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:236-261` | Selo vermelho. |
| Selo de hora | Registros cuja autoria original seja desde 24/10/2026. `bin/tests/test_hora_da_secao_nao_e_futura.sh:48-119` | Selo vermelho. |
| Inventário | Histórico inteiro, com caminho e número físico da linha. `bin/gerar_inventario.py:376-430` | Recusa a emissão por fonte ilegível. |
| Publicador e gist | Histórico inteiro para conservar o acervo disponível. `bin/relato.sh:226-262` `bin/deploy_agendado.sh:31-46` | Retém atualização do histórico. |
| Stop, handoff, ESPERANDO e PAREI | Somente topo vivo. `bin/hook_stop_fila1.py:518-590` `bin/handoff_sessao.sh:94-135` `bin/rc_sem_colher.py:766-780,907` | Independem da pasta. |
| Disco, vigia, SEUS-CORTES | Vivo, pelas âncoras e registros vigentes. `bin/disco_estado.py:413-446` `app/core/esteira_vigia.py:819-936` `bin/gerar_cortes.py:117-136` | Independem da pasta. |
| `gerar_estado` | Nenhum dia. Lê a trilha e a fotografia do disco. `bin/gerar_estado.py:276-282,302-303` | Independe da pasta. |

O selo de RC pertence à pétrea e suas fixtures copiam os módulos individualmente. Por isso a alteração do juiz RC entra no último lote, junto de seus selos. `bin/tests/test_rc_sem_colher.sh:82,96-97` `bin/codex_pergunta.sh:345-358`

## LOTE 1A

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1A: leitor comum e colheita histórica  
APETITE: 1 passada curta. Teto 65 linhas de código e 80 de testes.   [nao verificado]
BASE: 442d1ab8ed296112d676beeaeb94643c8ef562e7, hash informado. HEAD e limpeza [nao verificado].  
COPIA: `/home/ronald/codex_ws/442d1ab8ed296112d676beeaeb94643c8ef562e7`

CASO-DE-ORIGEM: uma marca V6 existente somente no diário anterior deixa de impedir colheita repetida. `bin/colher_rc.py:110-134`

ARQUIVOS: `app/core/esteira_vigia.py`, `bin/colher_rc.py`, `app/core/tests/test_no_relato_tem_secao_pinada.py`, `bin/tests/test_colher_rc.sh`.

leitores:
- `bin/colher_rc.py:86-134` — identidade, marcas antigas, conflito e idempotência.
- `app/core/tests/test_no_relato_tem_secao_pinada.py:24-49` — fixture existente do módulo comum.

escritores:
- `bin/colher_rc.py:142-168` — publicação sob trava.
- `app/core/esteira_vigia.py:819-936` — escritor e trava do vigia.

decisoes:
- A-1. Implementar `ler_relato` no módulo comum, conforme o contrato acima. Reconhecer somente os arquivos diários de data válida. `app/core/esteira_vigia.py:27-47,108-113`
- A-2. Capturar somente a ausência efetiva da pasta. Propagar erro da pasta existente e de qualquer arquivo selecionado, inclusive desaparecimento durante leitura. `app/core/esteira_vigia.py:108-113`
- A-3. Colheita consulta todas as marcas históricas pela autoridade já existente em `marcas_datadas`. A âncora, a versão conferida e o texto destinado à escrita continuam sendo os do vivo. `bin/colher_rc.py:86-134,146-168`
- A-4. Testar RC antigo, marca idêntica, marca conflitante, pasta ausente, vazia e ilegível. Com ausência ou vazio, cobrar os mesmos retornos e conteúdo da base. `bin/tests/test_colher_rc.sh:50-109,213-224`

RED: na BASE, marca exclusivamente no diário permite repetição ou perde a detecção de conflito. `bin/colher_rc.py:110-134`

Defeitos a plantar: trocar erro por lista vazia, limitar colheita a 24 h, regravar no vivo o texto histórico unido.

perguntas de lei: 0

PROIBIDO: criar instrumento, alterar trava, juiz RC, documentos reais ou arquivos da pétrea, engolir erro, afrouxar selo, criar bytecode, commit. [nao verificado]

ENTREGA: `r.md` com RESUMO na primeira linha, uma linha por decisão, RED/verde, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth. [nao verificado]

## LOTE 1B

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1B: referências históricas do inventário  
APETITE: 1 passada curta. Teto 35 linhas de código e 45 de testes.   [nao verificado]
BASE: pouso limpo do 1A. SHA e cópia de construção [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: referência da GRADE a uma evidência deslocada para um diário deixa de resolver. `bin/gerar_inventario.py:376-401`

ARQUIVOS: `bin/gerar_inventario.py`, `bin/tests/test_grade_fonte_em_dados.py`.

leitores:
- `bin/gerar_inventario.py:376-430,451-466` — resolução da evidência e do rito.
- `app/docs/GRADE-MESTRA.json:4,17` — referências existentes.
- `bin/tests/test_grade_fonte_em_dados.py:1050-1100` — fixture do inventário.

escritores:
- `bin/gerar_inventario.py:694-723` — emissão existente do inventário.

decisoes:
- B-1. Usar `ler_relato` para carregar os documentos, incluindo `relato/AAAA-MM-DD.md:N`. Preservar as referências antigas e os números físicos por arquivo. `bin/gerar_inventario.py:376-401`
- B-2. Preservar identidade inteira da obra, prova de estado, rito e INCERTO para referência sem correspondência. Não procurar outra linha pelo ID para suprir referência inválida. `bin/gerar_inventario.py:390-430,451-466`
- B-3. Resolver referência diária em fixture, cobrar prova correta e testar pasta ilegível, ausente e vazia. Nos últimos dois casos, comparar emissão e veredito com a base. `bin/tests/test_inventario_gerador.sh:6-8`
- B-4. Reendereçar as referências efetivamente deslocadas, incluindo linhas renumeradas do vivo, somente na fatia 2. `bin/gerar_inventario.py:396-401`

RED: referência diária válida com ID e prova de estado permanece INCERTO na BASE. `bin/gerar_inventario.py:390-401`

Defeitos a plantar: retirar reconhecimento de diário, aceitar ID errado, aceitar número errado, converter erro da pasta em documento ausente.

perguntas de lei: 0

PROIBIDO: editar GRADE, suas projeções reais, PROMPTS, BACKLOG ou RELATO, inventar data de prova, afrouxar identidade, criar instrumento, bytecode ou commit. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, referência diária resolvida, contraprovas, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth.

## LOTE 1C

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1C: selos de registro histórico  
APETITE: 1 passada curta. Teto 0 linhas de código produtivo e 80 de testes.   [nao verificado]
BASE: pouso limpo do 1B. SHA e cópia [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: pedido da Fatia 2 arquivado continua existindo, mas seu selo perde a prova. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246-261`

ARQUIVOS: `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py`, `bin/tests/test_relato_guarda_pedido_de_patch.sh`.

leitores:
- `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:236-282`
- `bin/tests/test_relato_guarda_pedido_de_patch.sh:38-130,143-208,261-329`

escritores:
- `.claude/skills/relato-e-pendentes/SKILL.md:15-18` — registro documental pela sessão.

decisoes:
- C-1. As duas leituras do teste Fatia 2 passam pelo leitor comum de todo o histórico. Conservar os quatro nomes exigidos e a fronteira do markup e dos skips. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:239-282`
- C-2. A porta AST reconhece a chamada do leitor comum e o texto que dela resulta, preservando reconhecimento das aberturas antigas e exclusão de meras citações e fixtures próprias. `bin/tests/test_relato_guarda_pedido_de_patch.sh:38-130,143-208`
- C-3. O comparador e sua antivacuidade julgam o conjunto histórico. Preservar a descoberta dinâmica dos leitores e todos os tokens identificados. `bin/tests/test_relato_guarda_pedido_de_patch.sh:261-329`
- C-4. Provar registro exclusivamente diário, retirada de um token de todas as fontes e erro de leitura. Com pasta ausente ou vazia, cobrar mesmo universo, tokens e resultado da base.

RED: pedido exclusivamente no arquivo diário deixa o selo vermelho na BASE. A migração ingênua para a função comum também faz a porta AST perder seu leitor. `bin/tests/test_relato_guarda_pedido_de_patch.sh:261-295`

Defeitos a plantar: ler somente o vivo, esvaziar universo AST, retirar um dos tokens obrigatórios, aceitar pasta ilegível.

perguntas de lei: 0

PROIBIDO: fixar catálogo de leitores, diminuir contratos, alterar skips, markup, documentos reais, criar instrumento, bytecode ou commit. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, universo antes/depois, tokens cobrados, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth.

## LOTE 1D

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1D: selo da hora dos títulos históricos  
APETITE: 1 passada curta. Teto 0 linhas de código produtivo e 60 de testes.   [nao verificado]
BASE: pouso limpo do 1C. SHA e cópia [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: título futuro deslocado para um diário desaparece da fiscalização. `bin/tests/test_hora_da_secao_nao_e_futura.sh:51-119`

ARQUIVOS: `bin/tests/test_hora_da_secao_nao_e_futura.sh`.

leitores:
- `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-119,172-258` — títulos, autoria e fixtures Git.

escritores:
- `.claude/skills/relato-e-pendentes/SKILL.md:15-18` — redação dos marcos.

decisoes:
- D-1. Usar os caminhos do leitor comum, mantendo o julgamento dos três formatos de título, minuto com `x`, fuso e limite pela hora atual. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-119`
- D-2. Preservar autoria original na leitura histórica, mediante blame com detecção de movimentação entre arquivos. Provar em repositório temporário a estratégia de `-M1 -C1 -C1 -C1`. Sua eficácia nesta árvore é [nao verificado].
- D-3. Conservar o tratamento do rascunho vivo e o corte de 24/10/2026. Falha de leitura ou de obtenção da autoria exigida fica vermelha. `bin/tests/test_hora_da_secao_nao_e_futura.sh:48-119`
- D-4. Testar título futuro antes e depois da movimentação simulada, título curto na virada do ano, pasta ilegível, ausente e vazia. Nos últimos dois casos, preservar o resultado da base.

RED: título futuro somente no diário não é fiscalizado na BASE. `bin/tests/test_hora_da_secao_nao_e_futura.sh:34,51-53`

Defeitos a plantar: ler somente o vivo, atribuir autoria pelo nome do diário ou commit da rotação, transformar falha de blame em verde. [nao verificado]

perguntas de lei: 0

PROIBIDO: alterar formatos válidos, período fiscalizado, títulos reais ou relógio de referência, criar instrumento, bytecode ou commit da obra. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, autoria medida antes/depois na fixture, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth.

## LOTE 1E

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1E: prova e espelhos históricos  
APETITE: 1 passada curta. Teto 120 linhas de código e 65 de testes.   [nao verificado]
BASE: pouso limpo do 1D. SHA e cópia [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: diário fica fora da prova de ato e das duas publicações. `bin/relato.sh:69-76,226-262` `bin/deploy_agendado.sh:46`

ARQUIVOS: `bin/relato_afirma_com_prova.py`, `bin/relato.sh`, `bin/deploy_agendado.sh`, `bin/tests/test_relato_afirma_com_prova.sh`, `bin/tests/test_grade_publicada.py`.

leitores:
- `bin/relato_afirma_com_prova.py:36-50,80-118`
- `bin/relato.sh:69-89,145-157,226-262`
- `bin/deploy_agendado.sh:31-46`

escritores:
- `bin/relato.sh:243-262` — repositório público.
- `bin/deploy_agendado.sh:31-46` — vivo e gist.

decisoes:
- E-1. O checador existente ganha modo explícito de fiscalização histórica pelo leitor comum. Julgar cada arquivo com a mesma janela de seis linhas e a mesma base de dívida antiga. `bin/relato_afirma_com_prova.py:36-50,62-118`
- E-2. O publicador prova e raspa a mesma fotografia. Encaminhar cada diário para `relato/AAAA-MM-DD.md` no destino e incluir os caminhos no add e no commit existentes. `bin/relato.sh:226-262`
- E-3. Se o histórico estiver ilegível ou sem PROVA, reter o RELATO e os diários. ESTADO e SESSÃO seguem com aviso. Raspar as cópias anteriormente publicadas, inclusive os diários. `bin/relato.sh:63-89,145-157`
- E-4. Para o gist existente, compor a leitura histórica em temporário com o nome publicado atual. Preservar a escrita privada e a chamada existente de atualização do gist. Erro histórico impede enviar fotografia parcial. `bin/deploy_agendado.sh:31-46`
- E-5. Testar diário sem PROVA, diário válido, nome e CPF sintéticos, histórico retido já publicado, caminhos do commit e falha de leitura. Pasta ausente e vazia conservam as publicações da base. Usar Git e GH simulados, sem publicar. `bin/tests/test_relato_afirma_com_prova.sh:13-45` `bin/tests/test_grade_publicada.py:572-593`

RED: diário sem PROVA não retém o RELATO e diário válido não chega aos espelhos na BASE. `bin/relato.sh:69-76,226-262` `bin/deploy_agendado.sh:46`

Defeitos a plantar: omitir diário da prova, omiti-lo da raspagem, omiti-lo do pathspec, interromper ESTADO por retenção, enviar fotografia parcial ao gist.

perguntas de lei: 0

PROIBIDO: tocar raspador ou selos residuais, ampliar a base de dívida, alterar privacidade, escrever nos diários, criar timer, cron, hook, instrumento, bytecode, commit ou publicação real. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, vereditos e destinos simulados, defeitos antes/depois e contagem do diff. LEI-AKITA, padrão=Single Source of Truth.

## LOTE 1F — PÉTREA, último

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1F: juiz RC, B3, DESPACHO e portas de prova  
APETITE: 1 passada curta, MÃO ÚNICA, Opus final e APROVA-DIFF. Teto 180 linhas de código e 170 de testes. `CLAUDE.md:348-354`   [nao verificado]
BASE: pouso limpo do 1E. SHA e cópia [nao verificado]. [nao verificado]

CASO-DE-ORIGEM: marca de ontem causa falso RC SEM COLHER, resposta B3 elegível desaparece, DESPACHO histórico perde validade e ato arquivado escapa do Stop e do commit. `bin/rc_sem_colher.py:891-907` `bin/disjuntor.py:1228-1356,4152-4185` `bin/hook_stop_fila1.py:1827-1862`

ARQUIVOS: `bin/rc_sem_colher.py`, `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, `bin/relato_prova_no_commit.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_rc_sem_colher_trava_vencida.sh`, `bin/tests/test_b3_solta_sozinho.sh`, `bin/tests/test_disjuntor.sh`, `bin/tests/test_agente_no_modelo.sh`, `bin/tests/test_relato_prova_no_stop.sh`.

leitores:
- `bin/rc_sem_colher.py:190-216,487-601,891-907`
- `bin/disjuntor.py:1228-1356,1375-1405,1995-2018,2074-2123,4152-4185`
- `bin/hook_stop_fila1.py:518-590,1732-1778,1827-1862`
- `bin/relato_prova_no_commit.sh:8-12`

escritores:
- `bin/colher_rc.py:142-168` — marcas.
- `bin/disjuntor.py:309-357,2217-2307` — negativa e rearme.
- `app/core/esteira_vigia.py:819-936` — escritor e trava.

decisoes:
- F-1. RC lê marcas das datas civis tocadas pelas 24 h de sua única fotografia temporal. Incluir viradas de dia e mudanças de relógio. Preservar identidade V6, recibo de aval, `superado`, tolerância e prazo de 15 minutos. `bin/rc_sem_colher.py:155-160,190-216,487-601` `bin/tests/test_rc_sem_colher.sh:373-390`
- F-2. Somente os três julgamentos de marcas recebem histórico. O ESPERANDO, censo, estacionamento e ociosidade continuam consultando o vivo. Erro histórico encerra com RC 1 antes das listas. `bin/rc_sem_colher.py:766-808,891-926`
- F-3. B3 conserva a fotografia do topo vivo, separando o histórico de respostas. Fotografar os dias pertinentes nas duas observações. Preservar elegibilidade pelo aval, disparo, reprovação, SHA já fotografado, consumo e aprovação posterior. Erro ou instabilidade histórica impede soltura por resposta. `bin/disjuntor.py:1228-1405,1995-2018,2074-2123`
- F-4. DESPACHO consulta todo o histórico pelo leitor comum. Erro impede conceder exceção. `bin/disjuntor.py:4152-4185`
- F-5. Stop usa o modo histórico do checador. O commit fiscaliza o RELATO e diários **do índice**, inclusive quando somente um diário mudou. Materializar a fotografia do índice na área temporária existente. `bin/hook_stop_fila1.py:1827-1862` `bin/relato_prova_no_commit.sh:8-12`
- F-6. Adaptar as fixtures que copiam módulos isoladamente e conservar os mutantes existentes. Testar RC de ontem, resposta B3 elegível e consumida, reprovação posterior, pergunta antiga sem vigência, DESPACHO antigo, ato sem PROVA no índice e no Stop, pasta ilegível, ausente e vazia. As duas últimas reproduzem todos os vereditos da base. `bin/tests/test_rc_sem_colher.sh:96-97,1499` `bin/tests/test_rc_sem_colher_trava_vencida.sh:40-69` `bin/tests/test_b3_solta_sozinho.sh:403-501` `bin/tests/test_relato_prova_no_stop.sh:20-42`

RED: na BASE, cada evidência exclusivamente diária fica invisível à respectiva porta, pelos caminhos de leitura acima.

Defeitos a plantar: excluir ontem, usar arquivo antigo como topo vigente, aceitar erro histórico como vazio, soltar B3 com resposta consumida, aceitar DESPACHO de outra obra, fiscalizar a árvore em vez do índice, ignorar commit que toca somente diário. [nao verificado]

perguntas de lei: 0

PROIBIDO: alterar elegibilidade B3, DESPACHO, semântica V6, trava de escritor, janela do topo, base de PROVA, dispensar APROVA-DIFF, criar instrumento, hook, cron, bytecode ou commit. [nao verificado]

ENTREGA: `r.md` com RESUMO, decisões, vereditos das portas, defeitos antes/depois, contagem do diff e material para Opus final e APROVA-DIFF. LEI-AKITA, padrão=Single Source of Truth.

## Raspador — fora dos lotes Codex

**Nenhuma alteração prevista.** O raspador já recebe pares `origem:destino`, suporta caminhos de destino em subpastas e aplica o mesmo juiz de nomes e CPF. Basta o publicador criar a pasta de destino e encaminhar os pares de uma fotografia completa. `bin/raspar_publico.py:19-40`

O selo de publicação já percorre os arquivos rastreados pelo Git, incluindo novos caminhos diários. `

[truncado em 20000 de 21566 caracteres]

## 27/12 05:03 · sessao d244f6b76f79 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/colaboradores/services/troca_pelo_chat.py:75

### Decisões

- **H-1.** Aviso do mesmo julgamento acrescentado à ação, preservando a frase original quando não há aviso. R1 e R2. `app/colaboradores/services/troca_pelo_chat.py:75`, `app/escala/regua_defesa.py:317`.
- **H-2.** Alvo do patch corrigido para `django.urls.reverse`, preservando ambas as verificações. R3. `app/core/tests/test_carga_semanal.py:354`.
- **H-3.** Teste da conversa preservado. Acrescentado teste da frase inteira da realocação, com e sem aviso, verificando também a gravação do vínculo. `app/core/tests/test_haiku_cirurgico.py:221`, `app/escala/tests/test_carga_do_tipo.py:538`.

### RED e mutantes

**R1 — Conversa.** A BASE perde o aviso após a confirmação, conforme x_3. O teste exige `44h00` na resposta final. `app/core/tests/test_haiku_cirurgico.py:221`.

Mutante em `app/colaboradores/services/troca_pelo_chat.py:75`.

Antes:

```python
    msg = executar_vinculo(request, colaborador, v)
    aviso = v.get('aviso_carga')
    if aviso:
        msg = f'{msg.rstrip(".")}. {aviso}'
    return msg
```

Depois:

```python
    return executar_vinculo(request, colaborador, v)
```

**R2 — Realocação.** Na BASE, falta a frase do aviso após `Escala vinculada`. A igualdade da mensagem completa deve falhar no caso de 44h. `app/escala/tests/test_carga_do_tipo.py:538`. RED [nao verificado].

Mutante em `app/escala/regua_defesa.py:317`.

Antes:

```python
    aviso = v.get('aviso_carga')
    if aviso:
        msg = f'{msg.rstrip(".")}. {aviso}'
    return True, 'Vinculo realocado para %s a partir de %s.%s' % (te.codigo or te.descricao, hoje.strftime('%d/%m'),
                                                                 (' ' + msg) if msg else '')
```

Depois:

```python
    return True, 'Vinculo realocado para %s a partir de %s.%s' % (te.codigo or te.descricao, hoje.strftime('%d/%m'),
                                                                 (' ' + msg) if msg else '')
```

**R3 — Hub.** A BASE apresenta `AttributeError` no alvo do patch, conforme x_3. Com o alvo corrigido, o mutante abaixo deve provocar `NoReverseMatch` durante a abertura do hub. `app/core/tests/test_carga_semanal.py:368`.

Mutante em `app/templates/core/config/hub.html:46`.

Antes:

```django
        {% url 'core:lista_cargas_semanais' as url_carga_semanal %}
        {% if url_carga_semanal %}
        <a href="{{ url_carga_semanal }}" class="hx-btn justify-start">Carga semanal</a>
        {% endif %}
```

Depois:

```django
        <a href="{% url 'core:lista_cargas_semanais' %}" class="hx-btn justify-start">Carga semanal</a>
```

### Conferência

Sintaxe AST e `git diff --check` passaram nos quatro arquivos autorizados. Execução dos testes, REDs, mutantes e suite [nao verificado]. Certificação pendente pelo Code e opus verificador. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/vinculo.py:91, testemunha=mesmo julgamento em app/colaboradores/services/vinculo.py:183, RED=R1/R2/R3 acima, quem-mais-le=app/colaboradores/views.py:562 e app/ponto/management/commands/censo_fase_12x36.py:428, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:02 · sessao d40f4c869669 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: resolver a trava dos chamadores em lote antes de S-5 e S-6 | onde: app/chamados/services/vigia_fio.py:640

## Decisões

- **S-1:** removidos `HistoricosDaLeitura`, seus parâmetros e repasses da Resolver. `app/chamados/views_resolver.py:250`
- **S-2:** unificada a rota de `enriquecer_casos`, com inicialização de `julgadas` quando necessário. `app/chamados/services/resolver_caso.py:395`
- **S-3:** removido o reaproveitamento do mapa das cargas. A presença continua sendo julgada pela autoridade de ponto. `app/chamados/services/resolver_caso.py:358`
- **S-4:** aplicado `somente_vida=True` incondicionalmente. `app/chamados/juizes.py:2854`
- **S-5:** interrompida pela existência de chamadores que julgam pessoas em lote. `app/chamados/services/vigia_fio.py:640`
- **S-6:** interrompida conforme a trava da S-5. `app/chamados/juizes.py:2821`
- **S-7:** nenhum corte adicional construído. Ganhos adicionais [não verificado].
- **S-8:** confirmadas as nove utilizações de `_link_da_pagina`, nas linhas 163, 174, 196, 200, 204, 210, 217, 221 e 233. `app/chamados/tests/test_resolver_gaveta.py:163`

## Achado que impede S-5 e S-6

`censo_alcance` reúne os colaboradores retidos de todas as empresas abrangidas e entrega uma única carga da tarefa para esse universo. A primeira chamada de `tarefa()` dispara `_ler_vida()`, que julga as perguntas do lote. A leitura histórica por pessoa multiplicaria consultas nesse consumidor. `app/chamados/services/vigia_fio.py:575`, `:606`, `:640`; `app/chamados/services/tarefa_do_dia.py:702`, `:743`.

Há ainda uma diferença de alimentação. A carga herdada fornece todos os vínculos carregados, enquanto `turnos_do_colab` pede vínculos filtrados pelo período. Equivalência dos resultados [não verificado]. `app/ponto/turnos.py:3335`, `:3372`, `:3228`; `app/escala/alimentacao.py:151`.

O teste `test_rf4_7_c6_reusa_o_cache_da_entrada_publica_turnos` também exige uma única leitura histórica para duas pessoas. `app/ponto/tests/test_juiz_unico_eventos.py:738`.

## S-4 — atributos exigidos da tarefa

| Atributo | Leitor |
|---|---|
| `_cadastro` | `app/chamados/services/carga_pergunta_viva.py:82` |
| `ini` | `app/chamados/services/carga_pergunta_viva.py:83`, `:99` |
| `fim` | `app/chamados/services/carga_pergunta_viva.py:83`, `:100` |
| `agora` | `app/chamados/services/carga_pergunta_viva.py:85` |
| `_trancado` | `app/chamados/services/carga_pergunta_viva.py:88` |

Todos estão presentes no objeto leve. `pergunta_viva` recebe a carga da vida construída a partir deles. `app/chamados/services/tarefa_do_dia.py:1295`; `app/chamados/juizes.py:2857`.

## Censo dos chamadores de produção

| Chamador de `carga_da_vida` fora da Resolver | Pessoas por chamada |
|---|---|
| `CargaDaTarefa._ler_vida` (`app/chamados/services/tarefa_do_dia.py:702`) | N pessoas da tarefa |
| `_ofertas_da_competencia_corrente` (`app/colaboradores/services/calendario.py:282`) | N pessoas da carga recebida |

Entre os consumidores dessas cargas estão:

- `censo` e `censo_alcance`, N pessoas do universo selecionado. `app/chamados/services/vigia_fio.py:389`, `:640`.
- `fora_da_folha`, N retidos da empresa. `app/folha/fora_da_folha.py:242`.
- `medir`, N pessoas do alvo. `app/chamados/services/furo_sem_canal.py:94`.
- `beco_em_lote`, N pessoas por janela. `app/escala/services/cadastro_realidade.py:552`.
- Calendário individual, retenção individual e retrato individual, uma pessoa. `app/colaboradores/services/calendario.py:234`; `app/folha/portas_retencao.py:298`; `app/folha/retrato_folha.py:1220`.
- `diff_e3_sombra`, N pessoas informadas. `app/chamados/management/commands/diff_e3_sombra.py:134`.

Os números efetivos de pessoas em produção são [não verificado].

`perguntas_vivas_em_lote` também é chamado por `competencias_dos_chamados`, cujo universo é o conjunto de chamados recebido. `app/chamados/juizes.py:2757`.

## Selos preservados e adaptados

Em `app/chamados/tests/test_resolver_lista_autoridades.py`:

| Regra antes coberta | Cobertura atual |
|---|---|
| Dia, frase e folha iguais pelo juiz, com contagem do reaproveitamento | `test_ver_todos_mesmo_dia_do_juiz`, linha 60 |
| Paridade da tela, gaveta, competência, ordem e contadores | `test_ver_todos_paridade_com_os_juizes_singulares_e_corte`, linha 108 |
| Virada de dia e batida retratada | `test_1_2_dia_do_juiz_marca_soltas_e_retratadas`, linha 289 |
| Batida posterior ao corte | `test_frase_de_presenca_inclui_batida_posterior_ao_corte`, linha 506 |
| Presença consultada somente quando necessária | Testes das linhas 480 e 489 | [nao verificado]

O teste de blocos mensais permanece com sua exigência original. A unificação da rota passa a expor nele o agrupamento diário que aguarda S-6. `app/chamados/tests/test_resolver_lista_autoridades.py:456`. Resultado em execução [não verificado].

## RED e mutantes para o Code

**1. Descartar julgamentos de perguntas mortas.**  
`app/chamados/juizes.py:2708`

Antes:

```python
        julgadas.update({p.pk: p.pk in vivos for p in pendentes})
        return [p for p in perguntas if julgadas[p.pk]]
```

Mutante:

```python
        julgadas.update({p.pk: True for p in pendentes if p.pk in vivos})
        return [p for p in perguntas if julgadas.get(p.pk)]
```

Selo: `test_julgadas_guardam_tambem_a_pergunta_morta`, linha 191. Deve detectar o segundo julgamento da pergunta morta.

**2. Voltar a julgar todas as candidatas.**  
`app/chamados/services/resolver_caso.py:398`

Antes:

```python
    vivas = _vivas_da_linha(casos, candidatas, agora=agora, julgadas=julgadas)
```

Mutante:

```python
    vivas = perguntas_vivas_em_lote(candidatas, agora=agora, julgadas=julgadas)
```

Selo: `test_enriquecer_sem_julgadas_julga_so_o_que_muda_a_linha`, linha 207.

**3. Voltar à tarefa completa.**  
`app/chamados/juizes.py:2854`

Antes:

```python
                                 somente_vida=True)
```

Mutante:

```python
                                 somente_vida=False)
```

Selo: `test_ver_todos_meses_mortos_nao_abrem_cargas`, linha 77.

**4. Ignorar a batida posterior ao corte.**  
`app/chamados/services/resolver_caso.py:358`, `:415`

Antes:

```python
def _dias_com_batida(colabs):
```

```python
    batidas = list(batidas_apuraveis(None).filter(colaborador_id__in={c.pk for c in colabs}))
```

```python
    com_batida = _dias_com_batida(pares.values()).intersection(pares) if pares else set()
```

Mutante:

```python
def _dias_com_batida(colabs, *, ate=None):
```

```python
    batidas = list(batidas_apuraveis(None).filter(colaborador_id__in={c.pk for c in colabs}))
    if ate is not None:
        batidas = [b for b in batidas if b.timestamp <= ate]
```

```python
    com_batida = _dias_com_batida(pares.values(), ate=agora).intersection(pares) if pares else set()
```

Selo: `test_frase_de_presenca_inclui_batida_posterior_ao_corte`, linha 506.

**5. Atribuir presença de outro dia à pessoa.**  
`app/chamados/services/resolver_caso.py:428`

Antes:

```python
                              sem_batida=(ch.colaborador_id, caso['dia']) not in com_batida)
```

Mutante:

```python
                              sem_batida=not any(cid == ch.colaborador_id for cid, _ in com_batida))
```

Selo: `test_1_2_dia_do_juiz_marca_soltas_e_retratadas`, linha 289.

**6. Tirar o link Próxima.**  
`app/templates/chamados/resolver.html:86`

Antes:

```html
{% if proxima_pagina %}<a data-proxima data-navegar-lista href="?{{ busca }}&amp;depois={{ proxima_pagina|urlencode }}">Próxima</a>{% endif %}
```

Mutante: remover a linha inteira.

Selo: `app/chamados/tests/test_resolver_gaveta.py:160`.

**7. Tirar o `depois=` do Anterior.**  
`app/templates/chamados/resolver.html:84`

Antes:

```html
{% if tem_anterior %}<a data-anterior data-navegar-lista href="?{{ busca }}{% if pagina_anterior %}&amp;depois={{ pagina_anterior|urlencode }}{% endif %}">Anterior</a>{% endif %}
```

Mutante:

```html
{% if tem_anterior %}<a data-anterior data-navegar-lista href="?{{ busca }}">Anterior</a>{% endif %}
```

Selo: `app/chamados/tests/test_resolver_gaveta.py:206`.

**8. Mostrar Próxima na última página.**  
`app/templates/chamados/resolver.html:86`

Antes:

```html
{% if proxima_pagina %}<a data-proxima data-navegar-lista href="?{{ busca }}&amp;depois={{ proxima_pagina|urlencode }}">Próxima</a>{% endif %}
```

Mutante:

```html
<a data-proxima data-navegar-lista href="?{{ busca }}&amp;depois={{ proxima_pagina|urlencode }}">Próxima</a>
```

Selo: `app/chamados/tests/test_resolver_gaveta.py:204`.

**Pendentes pela trava:** RED de três pessoas para uma na S-5 e de uma carga por mês na S-6. `app/chamados/services/carga_pergunta_viva.py:161`; `app/chamados/juizes.py:2814`.

## Situação da entrega

Seis arquivos de `app/chamados/` alterados. Sintaxe conferida por AST e `git diff --check` sem apontamentos.

Suíte, execução dos mutantes, paridade integral e meta de 21 segundos [não verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/services/resolver_caso.py:383, testemunha=app/ponto/turnos.py:3071, RED=app/chamados/tests/test_resolver_lista_autoridades.py:207, quem-mais-le=app/chamados/services/tarefa_do_dia.py:702 e app/colaboradores/services/calendario.py:282, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:00 · sessao 22b6b2e2685b · - · - · origem=Ronald (tmux)

- Leitor comum em `app/core/esteira_vigia.py:27–47,819–851`. Já roda no host sem Django (`bin/vigia_esteira.sh:11`) e é importado por `bin/disjuntor.py:274–283`, `bin/disco_estado.py:449–458`, `bin/esteira_classes.py:120–123` e `app/core/integrador_lote.py:617`. O `_ler` atual engole OSError, portanto precisa de uma porta própria de leitura histórica (`app/core/esteira_vigia.py:108–113`).
- RC usa apenas datas civis abrangidas pelas últimas 24 h, incluindo viradas excepcionais de data (`bin/rc_sem_colher.py:155,238–260`; `bin/tests/test_rc_sem_colher.sh:373–390`). Somente os três julgamentos de marcas recebem histórico; o topo continua exclusivamente vivo (`bin/rc_sem_colher.py:901–907`). Erro de leitura encerra com rc 1 antes dos vereditos (`bin/rc_sem_colher.py:225–226,892–893,908–926`).
- Colheita precisa de todo o histórico para idempotência e conflitos, preservando o texto físico vivo na escrita (`bin/colher_rc.py:35–42,86–134,146–168`). Erros conservam as recusas atuais (`bin/colher_rc.py:179–186`).
- RC deve integrar o último lote, pois seu selo pétreo copia apenas módulos de `bin/` e possui mutantes dependentes dos literais atuais (`bin/tests/test_rc_sem_colher.sh:82,96–97,1476,1499`). A fixture isolada também exige ajuste (`bin/tests/test_rc_sem_colher_trava_vencida.sh:40–69`). Colheita pode preceder esse lote usando `bin/tests/test_colher_rc.sh:50–109`.
- `gerar_estado` já lê a trilha e a fotografia, dispensando alteração (`bin/gerar_estado.py:276–282,302–303`).
- Implementação externa de verordem, vercode, verpouso e vercota [nao verificado].

_7375 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
