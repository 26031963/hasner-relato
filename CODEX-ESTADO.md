# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 23:23** · publicado em **30/12/2026 23:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 23:23 · sessao 16635674be75 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: executar A2-R9, V10 e colisão A/B na pista | onde: app/folha/retrato_folha.py:1671

A correção corresponde ao diff decidido em x_3. A leitura sustenta a agregação por empresa e competência. SQL compilado, execução dos testes e desempenho efetivo [nao verificado]. `app/folha/retrato_folha.py:1669-1693`

## 1. Os dois máximos

- `Cast('colaborador_id', TextField())` resolve a chave estrangeira de `FechamentoMensal`. É a coluna do fechamento que fornece a chave do JSON. `app/ponto/models.py:410-412`, `app/folha/retrato_folha.py:1671`
- O filtro fica dentro do segundo `MAX`. A previsão é de agrupamento exclusivamente por empresa, mês e ano, porque `values_list` antecede `annotate`. SQL compilado [nao verificado]. `app/folha/retrato_folha.py:1675-1677`
- Há um parâmetro JSON por foto na expressão SQL. A extração consulta a chave da pessoa de cada fechamento. `app/folha/retrato_folha.py:1670-1674`
- Em PostgreSQL, o cast esperado para `DateTimeField` é `timestamp with time zone`, preservando microssegundos e o instante representado pelo fuso. Execução [nao verificado]. `app/config/settings/prod.py:11`, `app/config/settings/base.py:97`, `app/folha/retrato_folha.py:1674`

**Fila F1.** Texto vazio no carimbo quebra a equivalência com a versão anterior. A condição Python de x_2 recorria à manhã quando recebia `''`. O cast atual pode levantar erro antes do `Coalesce`. O escritor canônico produz apenas ISO ou `None`, portanto a existência desse dado em produção permanece [nao verificado]. `app/folha/retrato_folha.py:1674`, `app/folha/management/commands/lavrar_retrato_folha.py:62-63`, `CLAUDE.md:169-170`

## 2. Ausências e nulos

| Entrada | Resultado previsto pela leitura |
|---|---|
| Pessoa sem `visto` | Compara com a manhã. |
| `visto.fechamento = null` | Compara com a manhã. |
| Foto antiga sem nenhum `visto` | Compara cada fechamento com a manhã. |
| `_vistos = None` ou `[]` | Normaliza para `{}`. |
| Foto com `linhas = []` | Agregado vazio, normalizado para `{}`. |

Todos esses caminhos convergem no fallback de `Coalesce`. `app/folha/retrato_folha.py:1664-1674`

## 3. Universo vazio

- Empresa visível com fechamento, mas sem foto: a consulta continua calculando `_novo`, enquanto `_atrasado` resulta em `None`. Rótulo `nunca lavrado`. `app/folha/retrato_folha.py:1669-1684`
- Foto sem fechamento: ambos os máximos resultam em `None`. Rótulo `atualizado`. `app/folha/retrato_folha.py:1681-1688`
- Empresas inativas e de diagnóstico ficam fora do universo. Sem empresas visíveis, há retorno antecipado. `app/colaboradores/queries.py:83-92`, `app/folha/retrato_folha.py:1654-1663`

## 4. Tamanho e frequência

Estimativa para seis fotos e seis combinações empresa/competência. `app/folha/retrato_folha.py:1659-1677`

| Medida | Estimativa |
|---|---:|
| Parâmetros da consulta dos máximos | 54 |
| Entre eles, parâmetros JSON | 6 |
| SQL com placeholders | 3–4 kB |
| JSON para 600 pessoas no total | 22–28 kB |
| JSON para 600 pessoas por foto | 130–170 kB |

Estimativas considerando vistos preenchidos, IDs de quatro a seis algarismos e carimbos ISO. Tamanho compilado e tráfego efetivo [nao verificado].

Há uma chamada por requisição de Gestão, inclusive nos cliques parciais de motivo e pessoa. Retrato, PDF e raio-X também passam pelo mesmo leitor. `app/folha/views_gestao.py:259-261,354-369`, `app/folha/views_retrato.py:225,312,424,558`

**Fila F2.** V10 mede consultas e linhas devolvidas. R4.1 mede quantidade de consultas. Nenhum desses dois testes mede o volume dos parâmetros JSON. O custo com todos os vistos preenchidos fica [nao verificado]. `app/folha/tests/test_gestao_volta1.py:301-316`, `app/folha/tests/test_frescor_do_retrato.py:165-180`

## 5. Regra de atraso

Preservada para carimbos canônicos.

```text
fechamento > manhã
E
fechamento > visto da própria pessoa
```

Na ausência de visto, o segundo termo utiliza a manhã. O máximo geral permanece disponível em `fechamento_mais_novo`. A frase de atraso utiliza o máximo filtrado. `app/folha/retrato_folha.py:1671-1692`

## 6. Teste substituído [nao verificado]

O novo teste conserva a prova de que `refeita_em` não substitui o fechamento visto. Também verifica que o visto mais recente de B não pode encobrir o atraso de A. `app/folha/tests/test_retrato_por_fato.py:168-179`

**Fila F3.** A troca literal dos vistos de A e B escaparia desse teste isolado. Na primeira asserção, ambas as pessoas têm fechamento `b`. Se os vistos forem trocados, B fica atrasado em vez de A e o rótulo continua correto por coincidência. Na segunda, ambos os vistos já são iguais. Uma asserção antes de avançar A distinguiria a troca. `app/folha/tests/test_retrato_por_fato.py:170-179`

## 7. Lavrador

O x_2 fornecido confirma que a última volta se restringiu ao frescor e aos dois arquivos de teste. O lavrador continua com a relavra individual e a gravação integral da manhã. `app/folha/management/commands/lavrar_retrato_folha.py:111-133,174-188`

B4, B6 e B7 permanecem como saldos da decisão fornecida em x_3.

## 8. Cinco pontos que podem escapar aos testes [nao verificado]

Passagem efetiva dos mutantes pela suíte [nao verificado]. [nao verificado]

| Defeito possível | Lacuna |
|---|---|
| Cast de carimbo vazio | F1. `app/folha/retrato_folha.py:1674` |
| Retirar a comparação explícita com a manhã | Falta caso com visto anterior à manhã e fechamento entre ambos. `app/folha/retrato_folha.py:1673` |
| Arredondar ambos os carimbos para milissegundos | O teste usa a mesma fração `.123456` nos dois instantes. `app/folha/tests/test_retrato_por_fato.py:169` |
| Desconsiderar o deslocamento do fuso | Os carimbos das provas de frescor usam UTC. `app/folha/tests/test_frescor_do_retrato.py:28-31`, `app/folha/tests/test_retrato_por_fato.py:24-28` |
| Usar `_novo` na frase de atraso, mesmo quando o fechamento mais recente já foi visto | O teste A/B iguala os horários dos dois fechamentos. `app/folha/retrato_folha.py:1692`, `app/folha/tests/test_retrato_por_fato.py:175-179` |

**Limite da verificação.** Somente leitura. Uma janela excedeu o limite de leitura por 36 linhas, em `app/folha/tests/test_frescor_do_retrato.py:50-205`. Suite, banco e logs [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 23:20 · sessao 0ed83d1adfa4 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, seis mutantes e suíte | onde: app/ponto/calculador/pausa_janela.py:19

**Cura entregue na cópia, dentro do teto.**

| Linhas inseridas contra 07dd177e | Medido | Teto |
|---|---:|---:|
| Produto | 150 | 150 |
| Testes | 140 | 140 | [nao verificado]

Arquivos alterados: `app/ponto/calculador/pausa_janela.py` e `app/ponto/tests/test_o280_bateria_da_lei.py`. Medição por `git diff --numstat`.

### Contas pela regra

| Caso | Trabalho | Base | Fora entrada | Fora saída | Fora dia |
|---|---:|---:|---:|---:|---:|
| G-1 — aberto e fechado | 300 | 300 | 0 | 0 | 0 |
| G-2 — união das pausas | 360 | 240 | 120 | 0 | 0 |
| G-3 — ata vazia ou nula | 241 | 241 | 0 | 0 | 0 |
| G-3 — ata confirmada | 181 | 181 | 0 | 0 | 0 |

- **G-1:** 120 + 180 = 300 minutos. Os 30 segundos descartados pelo juiz ficam excluídos da medição. A pendência de aberto permanece. `pausa_janela.py:91-93`
- **G-2:** 540 − 180 = 360. A base após a pausa é 240, e os 120 anteriores ficam fora da janela. `pausa_janela.py:19-31`
- **G-3:** 241 minutos provisórios com a pendência `pausa não confirmada pela ata`. Com confirmação, 241 − 60 = 181. `pausa_janela.py:84-85`

### RED previsto

- G-1 falha na BASE com 300,5 minutos. `test_o280_bateria_da_lei.py:6662`
- G-2 sobreposta falha com base de 300 minutos. Encostada e repetida falham pela lista de pausas sem união. O teste usa os carimbos lidos pelo juiz de pausa sobre um bloco julgado sintético. `test_o280_bateria_da_lei.py:6635` [nao verificado]
- G-3 falha pela ausência da pendência, mantendo 241 minutos. `test_o280_bateria_da_lei.py:6667`

Fundi as conferências de envelope, base e pausas em uma assertiva e agrupei as linhas repetidas dos casos 13, 15, 16 e 22, preservando seus valores esperados. Retirei a variável intermediária `julgados`. `test_o280_bateria_da_lei.py:6641-6717`

### Seis mutantes para plantar

| Mutante | Trecho literal → troca | Caso que deve cair |
|---|---|---|
| G-1a | `trechos = _unir(fechados + list(menores))` → `trechos = ((e, s),) if e and s else ()` | 24 G-1 aberto, 300,5 |
| G-1b | Mesmo trecho → `trechos = ((e, s),) if t.saida and e else _unir(fechados + list(menores))` | 24 G-1 fechado, 300,5 |
| G-2a | `max(z, unidos[-1][1])` → `z` | 08 G-2 sobreposta |
| G-2b | `a <= unidos[-1][1]` → `a < unidos[-1][1]` | 08 G-2 encostada |
| G-3a | `and cel is not None and not fechada` → `and cel is not None and cel.ata is not None and not fechada` | 28 G-3 ata nula |
| G-3b | Mesmo trecho → `and cel is not None and cel.ata != {} and not fechada` | 28 G-3 ata vazia |

Referências dos mutantes no produto: `pausa_janela.py:22-23`, `:85`, `:93`.

**CASO-DE-ORIGEM:** 20/12/2026, comp. 12, 654 trabalhados = 651 base + 3 fora da entrada. `test_o280_bateria_da_lei.py:6627`

**LEI-AKITA:** origem=app/ponto/calculador/pausa_janela.py:19, testemunha=julgado.pares e ata da célula, RED=G-1 a G-3, quem-mais-le=diff_calculador.py:77, juizes novos=0, padrao=Single Source of Truth.

RED executado, mutantes mortos, suíte, G-4 e identidade dos valores pagos: **[nao verificado]**. Certificação pela sessão pendente. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:20 · sessao f0993474307b · ACABAMENTO-DO-LAUDO-3012 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e certificar os REDs | onde: app/ponto/services/espelho.py:421

## Bloqueios

**B1. A palavra transforma atraso e saída antecipada aprovados em falta.** Ambos têm efeito `DESCONTA` no catálogo-semente. A função nova imprime `falta` para qualquer tipo com esse efeito, inclusive ausência parcial. O corte PARCIAL-NAO-E-DIA-3012-1645 distingue expressamente essas situações. O próprio teste novo exige a palavra errada para atraso. [nao verificado]

`app/ponto/services/espelho.py:421`, `app/ponto/catalogo/ausencias.py:95-96`, `app/folha/export.py:132`, `app/docs/CORTES.md:4164`, `app/ponto/tests/test_impar_tela.py:95`.

**B2. Marco de hoje ainda não vencido pode aparecer com interrogação.** Pelo caminho da grade viva, um marco sem batida nasce `missing=True`. O calendário o esconde e o cartão imprime `?`. A condição nova só trata marcos sem hora que não sejam `missing`. O RED de hoje fornece artificialmente quatro células não faltantes e deixa escapar esse caminho.

`app/escala/utils.py:695`, `app/escala/utils.py:2546`, `app/ponto/services/espelho.py:604`, `app/templates/ponto/espelho.html:158`, `app/templates/ponto/espelho.html:250`, `app/ponto/tests/test_impar_tela.py:95-109`.

**B3. O RED da lista vazia tem expectativa incompatível com o filtro existente.** A fixture cria o nome em caixa mista. O filtro converte `q` para maiúsculas e a URL conserva esse valor normalizado. A asserção nova exige o nome original. A divergência é demonstrável pelo código. Execução [nao verificado].

`app/chamados/tests/test_resolver.py:54`, `app/core/filtro.py:92`, `app/chamados/views_resolver.py:491`, `app/chamados/tests/test_resolver_lista.py:132-141`.

**B4. A mensagem nova pode afirmar que não há casos desde determinada data quando existem casos em páginas anteriores.** Se os casos restantes desaparecerem durante a paginação viva, `restantes` fica vazio mesmo com `linhas` preenchida. O template imprime a mensagem de ausência no período inteiro.

`app/chamados/views_resolver.py:445-466`, `app/chamados/views_resolver.py:511`, `app/templates/chamados/resolver.html:130`.

## Leitores e dinheiro

| Leitor | Resultado da conferência |
|---|---|
| Calendário e cartão do espelho | Consomem `realizado_grade` diretamente. `app/templates/ponto/espelho.html:158,249` |
| Calendário do colaborador | Extrai somente marcos `missing` do adaptador. `app/colaboradores/services/calendario.py:638-640` |
| PDF | Monta marcações a partir das batidas efetivas, sobras e isenções. `app/relatorios/pdf_espelho.py:581-613` |
| Aplicativo | Consome as batidas e as palavras do dia publicadas pelo espelho. `app/api/views.py:1380,1407-1423` |
| Hora extra | Processa `_real_grade` antes da reconstrução alterada. `app/ponto/services/espelho.py:760-811` |
| Falta | A lista de marcos faltantes é construída antes da reconstrução. `app/ponto/services/espelho.py:799` |
| Inteligência e atraso | Nenhum consumidor direto adicional identificado no censo de código. `app/ponto/status_dia.py:189`, `app/relatorios/furos.py:36`. Equivalência integral [nao verificado]. |

Não identifiquei alteração de cálculo ou escrita financeira no diff fornecido. A reconstrução modificada ocorre depois da apuração exibida. Impacto real em minutos, colaboradores e competências [nao verificado]. `app/ponto/services/espelho.py:712-724,760-831`.

## Palavra dos marcos

Considerando o catálogo-semente e um marco sem batida:

| Registro | Palavra produzida |
|---|---|
| Falta | `falta` |
| Abono, atestado, declaração | `coberto` |
| Folga compensatória | `coberto` |
| Suspensão | `coberto` |
| Atraso e saída antecipada | `falta`, conforme B1 |
| Justificativa | `coberto` |

`app/ponto/catalogo/ausencias.py:93-110`, `app/ponto/services/espelho.py:414-421`.

Ausência integral aprovada prevalece sobre a marca da célula. Ausência parcial conserva o tipo da célula, inclusive quando ele diverge do registro atual. A ocorrência concreta dessa divergência [nao verificado]. `app/ponto/services/espelho.py:416-418`, `app/ponto/turnos.py:2738`.

## Fila

1. **Hora prevista incompleta.** `hora_marco` pode receber `None` se o marco não fornecer hora. O template então imprime vazio ou apenas a palavra. A existência dessa forma no acervo [nao verificado]. `app/escala/utils.py:1192,1209`, `app/templates/ponto/espelho.html:254`.

2. **Datas malformadas.** `br` aceita vazio, `None` e strings ISO com sufixo de hora. Uma entrada `''` dentro da lista renderizada por `slice` produz `/`. As listas gravadas normalmente contêm strings ISO. Presença de elementos inválidos em fotos antigas [nao verificado]. `app/core/filtro.py:294-299`, `app/folha/retrato_folha.py:1528`, `app/templates/folha/_retrato_o_que_fazer.html:46,60,93`.

3. **Rótulos históricos.** Endereço sem `acao` conserva o rótulo antigo. A deduplicação textual também reúne destinos de mesma palavra. Os botões continuam distintos pela chave de data, rota, argumentos e consulta. Existência de fotos com o rótulo antigo sem ação [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1217,1228-1234`, `app/folha/portas_retencao.py:479`, `app/folha/retrato_folha.py:1231-1232`.

4. **Cobertura do teste de navegador.** Há caso com `&` e praça sem empresa, mas faltam casos explícitos com nome acentuado, aspas e vazio no lado Cobrar. `app/chamados/tests/test_smoke_central_abre_resolver.py:53-78`, `app/chamados/tests/test_resolver_lista.py:130-148`.

## Resolver, Central e subida

- Período automático ou somente início escolhido produz o aviso novo. Somente fim, ambos os limites e `ver_todos` efetivo conservam a frase anterior. A URL de ver todos retira as datas e conserva os outros filtros. `app/chamados/views_resolver.py:155-170,210,491,511`.
- A Central transfere `q` e `praca` por `URLSearchParams`, inclusive sem empresa. O endereço de volta é atualizado antes de montar o destino. A Resolver normaliza a busca para maiúsculas. `app/templates/chamados/painel_gestao.html:613-630`, `app/core/filtro.py:92`.
- Na subida com Python antigo e template novo, o aviso do vazio cai na frase antiga, e o espelho recebe a hora prevista que já existia no adaptador. A palavra do marco ainda estará ausente e os textos de datas montados pelo Python podem continuar em ISO até a recarga. `app/templates/chamados/resolver.html:130`, `app/escala/utils.py:1209`, `app/templates/ponto/espelho.html:254`, `app/folha/retrato_folha.py:1324,1333`. Ensaio de subida [nao verificado].

## Conferência das 52 linhas excluídas do teto

A contagem manual do diff fornecido fecha em **52 linhas substituídas de apresentação**. Uma delas é a atualização do título numa docstring.

| Arquivo de teste | Linhas alteradas | Quantidade | [nao verificado]
|---|---|---:|
| `chamados/tests/test_e3_leitores_c17_chamadores.py` | 131 | 1 |
| `chamados/tests/test_e3_r3_c14_sem_banco.py` | 162-163 | 2 |
| `colaboradores/tests/test_retrato_no_drawer.py` | 218 | 1 |
| `folha/tests/test_bo_deise_destrava.py` | 93 | 1 |
| `folha/tests/test_dono_cadastral_do_dia.py` | 200-201, 393, 397, 401, 450, 460, 474, 477, 480, 499, 501, 509, 511-512, 516, 532, 543, 546-547, 571-572, 608, 1270-1271 | 25 |
| `folha/tests/test_haiku_fora_da_folha.py` | 615 | 1 |
| `folha/tests/test_lei_desligado_nao_trava.py` | 165-166 | 2 |
| `folha/tests/test_os6_botao_do_dia.py` | 101-102 | 2 |
| `folha/tests/test_os6_botao_do_dia_c2.py` | 291, 346, 357 | 3 |
| `folha/tests/test_os6_botao_do_dia_c3.py` | 277 | 1 |
| `folha/tests/test_os6_botao_do_dia_c5.py` | 66 | 1 |
| `folha/tests/test_os6_fio_unico_sem_banco.py` | 472, 474, 476 | 3 |
| `folha/tests/test_retrato_folha_drawer.py` | 83, 316, 326-327, 453, 539 | 6 |
| `folha/tests/test_retrato_porta_pelo_motivo.py` | 32 | 1 |
| `ponto/tests/test_tela_gestao_he.py` | 114, 146 | 2 |
| **Total** | | **52** |

A contagem manual do anexo resulta em 52 linhas de produto e 202 brutas de teste, com 150 após a exclusão. O `git diff --numstat` independente [nao verificado]. [nao verificado]

As provas antigas dos endereços, permissões e rótulos efetivamente gravados foram conservadas. O teste das sobras passou a excluir marcos sem hora da lista de batidas regulares e acrescentou uma asserção para esses marcos. `app/folha/tests/test_dono_cadastral_do_dia.py:394-403`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:467-470`.

### Cinco defeitos que as asserções novas deixam escapar

- Atraso aprovado rotulado como falta, inclusive exigido pelo teste. `app/ponto/tests/test_impar_tela.py:95`.
- Saída antecipada aprovada rotulada como falta. `app/ponto/tests/test_impar_tela.py:91-97`.
- Marco pendente de hoje proveniente da grade viva exibido com `?`. `app/ponto/tests/test_impar_tela.py:100-109`.
- Dia antigo com elemento vazio apresentado como `/`. `app/folha/tests/test_retrato_folha_drawer.py:474-492`.
- Página restante vazia com casos existentes em páginas anteriores. `app/chamados/tests/test_resolver_lista.py:130-148`.

Execução dos testes e dos mutantes [nao verificado]. [nao verificado]

## Registros pedidos no aval

O texto `julgamento_celula` chega à descrição do chamado pela emissão da disputa e pode aparecer no modal do fio, no detalhe local e no atendimento. `app/chamados/services/fabrica_da_celula.py:221`, `app/chamados/services/disputa_emissao.py:625-631,750`, `app/templates/chamados/partials/modal_fio.html:504`, `app/templates/chamados/detalhe_local.html:78`, `app/templates/chamados/partials/_card_atendimento.html:41`.

Caso concreto do laudo, quantidade em Sem causa com descrição, os 42 chamados, painel inicial e volta da Gestão de HE para a Folha [nao verificado]. O anexo fornecido não contém as observações individuais de produção.

PERGUNTAS DE LEI: 0

## 30/12 23:18 · sessao 960543665ebc · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 11 | fila 5 | proximo: corrigir os contraexemplos e certificar os RED | onde: app/escala/folgas.py:763

## Bloqueios

**B1. A fase pode inverter na divisão da foto.**

12x36, com folgas fotografadas em 28/12 e 31/12. Troca em 28/12, com efeito em 29/12.

| Dia | Antes | Depois |
|---|---|---|
| 29/12 | Trabalho | **Folga** |
| 30/12 | Trabalho | Trabalho |
| 31/12 | Folga | Folga |

A função procura uma folga equivalente somente em 29 e 30. Como ambos eram trabalho, não cria referência. A foto nova contém apenas 31/12 naquele mês e passa a determinar outra paridade. O valor correto em 29/12 é trabalho. `app/escala/folgas.py:765-775`, `app/escala/models.py:1624-1637`.

Outro caso: troca em 30/12, foto com folga em 30/12 e âncora de trabalho nesse mesmo dia. Em 31/12 deveria trabalhar. Como não cabe outra referência no mês, o sucessor volta à âncora e declara folga. `app/escala/folgas.py:766-770`, `app/escala/models.py:1559-1568`.

**B2. Migrar folga manual pode reescrever a fase anterior ao corte.**

Âncora de trabalho em 27/12, única folga manual de dezembro em 29/12, sem célula em 28/12. Antes da troca, 28/12 é trabalho pela foto. Depois da migração da folga, dezembro fica sem foto no vínculo antigo e 28/12 passa a folga pela âncora. O correto é conservar trabalho em 28/12. `app/escala/folgas.py:747-748`, `app/escala/folgas.py:776`, `app/escala/models.py:1559-1568`.

**B3. A→B→A não recompõe a chave de feriado de todos os futuros.**

Em 28/12, vínculo futuro de 01/01/2027 com chave `False`. A não tem marca e B opera em feriado. A primeira troca grava `True`. No retorno a A, o vínculo de 01/01 herda o `True` intermediário, porque seu início difere de 29/12. O correto é recuperar `False`. Em um 5x2 com feriado em 01/01, isso troca folga por trabalho previsto. `app/colaboradores/services/vinculo.py:1260-1265`, `app/colaboradores/services/feriado_do_posto.py:194-206`, `app/escala/models.py:1646-1676`.

**B4. Célula futura pode sobreviver sem vínculo que a cubra.**

A está aberto desde 01/12. Existe futuro declarado de 01/01 a 05/01. Uma célula gerada de 06/01 aponta para A e declara trabalho. A troca em 28/12 limita o sucessor a 31/12. Em 06/01, nenhum futuro cobre a data e o laço pula a célula.

Pelo recorte de vigência implementado, a célula gerada deveria ficar com `trabalha=False`, geradora nula e DNA sem vínculo. Essa operação já existe na porta de regeneração. `app/colaboradores/services/vinculo.py:1246-1256`, `app/colaboradores/services/vinculo.py:1273-1280`, `app/ponto/portas/celula.py:328-356`.

**B5. A proteção de competência depende da existência de célula e da empresa de origem.**

- Troca em 28/12, efeito em 29/12, competência 01/2027 entregue na origem, sem célula em 29/12. O vínculo e a foto são alterados sem consultar o veto daquela data.
- Transferência na mesma data para empresa B, com competência entregue em B e aberta em A. A regeneração consulta A antes de gravar a mudança de empresa.

Nos dois casos, o correto é recusar o efeito sobre a competência protegida e conservar os registros anteriores. `app/colaboradores/services/vinculo.py:1252-1278`, `app/colaboradores/views.py:1701-1704`, `app/ponto/services/fechamento.py:2058-2077`, `app/ponto/portas/celula.py:257-259`.

**B6. A troca altera fechamento de competência anterior ao efeito.**

Em 28/12, suponha competência 12/2026 encerrada em 20/12, ainda livre, com `previsto_em` preenchido. A chamada irrestrita de `invalidar_previsto` limpa esse carimbo e altera `atualizado_em`. O correto é preservar integralmente esse fechamento anterior. `app/colaboradores/services/vinculo.py:1283`, `app/ponto/services/fechamento.py:2118-2134`.

**B7. Concorrência com o gerador pode criar célula com vínculo vencido.**

Interleaving possível em 28/12:

1. Gerador carrega A aberto e verifica que 29/12 está sem célula.
2. Troca fecha A e cria B a partir de 29/12.
3. Gerador cria a célula de 29/12 usando a instância antiga de A.

O correto é gravar a geradora B. O gerador carrega candidatos e cria células sem reler a vigência sob a trava da pessoa. A juíza posteriormente rejeita a geradora A vencida. `app/ponto/portas/celula.py:1666-1696`, `app/colaboradores/services/vinculo.py:1269`, `app/escala/alimentacao.py:289-304`.

**B8. A empresa relida pode estar fora das travas adquiridas.**

Em 28/12, uma transferência A→B lê A como empresa de origem. Outra transferência A→C conclui antes da aquisição das travas. A primeira operação relê a pessoa em C, mas adquiriu somente A e B. Pode alterar a escala de 29/12 enquanto a entrega de C ocorre.

O correto é recusar a operação pela mudança concorrente de empresa, conforme já fazem outros escritores. `app/colaboradores/views.py:795-802`, `app/ponto/services/fechamento.py:1145-1157`, `app/ponto/portas/celula.py:761-779`.

**B9. Existe falha engolida dentro da regeneração.**

Troca em 28/12 com célula gerada em 29/12. Se falhar exclusivamente a trilha `regenerar_celulas_vinculo`, o evento admite falha e a exceção também é capturada pela regeneração, pois a chamada não usa `ato_humano=True`. A ficha e a célula podem confirmar a troca mesmo sem essa trilha.

Pela exigência de tudo ou nada, o correto é recusar e reverter o ato. `app/colaboradores/services/vinculo.py:1279-1280`, `app/ponto/portas/celula.py:466-490`, `app/core/observ.py:94-161`.

**B10. A frase omite ou antecipa a mudança de vínculo futuro.**

- Em 28/12, pessoa sem vínculo atual, mas com vínculo A a partir de 05/01. A operação muda o futuro para B e devolve aviso vazio. O correto é informar efeito em 05/01.
- Se A termina em 28/12 e o próximo vínculo começa em 05/01, a frase anuncia escala em B desde 29/12, embora exista intervalo sem cobertura.

`app/colaboradores/services/vinculo.py:1240-1247`, `app/colaboradores/services/vinculo.py:1284`, `app/colaboradores/services/aviso_posto.py:27-29`.

**B11. Falta certificação da entrega obrigatória.**

O teste de navegador está escrito para as três portas, incluindo o caso de 28/12→29/12. Suíte, navegador, RED na base e mutantes permanecem sem certificação no anexo x_2. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:223-241` [nao verificado].

A lista individual dos 71, com dinheiro antes e depois, também permanece pendente para o fechamento da obra, conforme os anexos x_2 e x_3. [nao verificado]

## Demais verificações

- **Âncora pura.** A cópia integral conserva a âncora, calendário, tipo e campos da régua. Com âncora de trabalho em 28/12 e sem foto, 29/12 é folga, 30/12 trabalho, 31/12 folga, 01/01 trabalho, seguindo a mesma alternância até 31/01. `app/colaboradores/services/vinculo.py:1250-1252`, `app/escala/models.py:1562-1568`.
- **Ciclo personalizado.** Conserva o template e seus horários por dia da semana. Caso específico com blocos executado [nao verificado]. `app/escala/models.py:392-413`, `app/escala/models.py:1119-1124`.
- **Fechamento da vigência.** Com `regenerar=False`, `fechar_vigencia` atualiza o fim e desativa A sem executar a regeneração própria. A seleção direta de células começa em amanhã. `app/colaboradores/services/vinculo.py:747-769`, `app/colaboradores/services/vinculo.py:1254-1256`, `app/colaboradores/services/vinculo.py:1269-1270`.
- **Madrugada.** A geometria carrega os vínculos e seleciona o dono por data. O teste exige entrada em 28/12 e saída em 29/12 pertencentes a 28/12. Resultado executado [nao verificado]. `app/ponto/turnos.py:2058-2069`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:207-220`.
- **Feriado.** Administrativo recebe `False`. Marca declarada do posto prevalece nos demais cargos. A localização municipal acompanha o vínculo do dia, inclusive no leitor utilizado pelo fechamento. Ressalva de trocas repetidas em B3. `app/colaboradores/services/feriado_do_posto.py:194-206`, `app/core/feriados.py:135-166`, `app/ponto/services/fechamento.py:900-901`.
- **Atomicidade.** As três portas chamam a função dentro do atomic da ficha. O lote marca rollback quando a função recusa qualquer pessoa. A trilha principal é estrita. Os callbacks da regeneração são registrados com `on_commit`. Ressalva B9. `app/colaboradores/views.py:443-451`, `:837-871`, `:1698-1721`, `app/colaboradores/services/vinculo.py:1266`, `app/ponto/portas/celula.py:658`.
- **Travas.** A ordem normal empresa→pessoa→vínculo acompanha a confirmação do Plano. A edição humana toma empresa→pessoa→célula. Travamento cruzado efetivamente reproduzido [nao verificado]. `app/escala/views_plano_folgas.py:132-141`, `app/ponto/portas/celula.py:761-787`.
- **Retirada e ausência de vínculo.** A retirada continua alterando somente a ficha. Sem vínculo declarado, a função retorna antes de criar escala. `app/colaboradores/views.py:887-903`, `app/colaboradores/services/vinculo.py:1243-1244`.

## Fila

1. **Painel operacional.** Agrupa a pessoa pelo posto da ficha imediatamente. Saldo conhecido. `app/core/services/painel_op.py:98-104`, `:250-255`.
2. **Semana do posto.** Seleciona pessoas por qualquer vigência naquela semana e depois carrega previsto e realizado por pessoa-dia, permitindo duplicidade entre A e B. Saldo conhecido. `app/escala/services/semana_do_posto.py:66-85`, `:135-143`.
3. **Outros leitores.** O aplicativo escolhe vínculo ativo futuro. A gaveta individual usa o posto da escala ativa. A visibilidade do supervisor segue o posto da ficha. Cobrança ou gravação indevida adicional por esses caminhos [nao verificado]. `app/api/views.py:331-333`, `:917-929`, `app/colaboradores/services/drawer.py:28-38`, `app/colaboradores/mixins.py:263-265`.
4. **Resposta do lote.** Falha na ficha ou histórico posterior à chamada de troca propaga exceção, embora desfaça o lote. O teste antigo exige essa propagação. `app/colaboradores/views.py:862-869`, `app/colaboradores/tests/test_gaveta_do_posto.py:301-312`.
5. **Cobertura antiga retirada.** O teste de falha do carregador perdeu a porta de retirada. A defesa simulada de vínculo sem posto e a prova de falha na leitura do nome também foram removidas no diff fornecido. A prova de trilha estrita acrescentada cobre outra falha. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:116-132`, `:203-225`.

## Cinco defeitos que escapam da matriz escrita

| Defeito | Prova ausente |
|---|---|
| B1 | Foto com paridades distintas dos dois lados do corte. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:144-161` |
| B2 | Fase de hoje sem célula após migrar a última folga manual do mês. Mesmo arquivo, `:144-177`. |
| B3 | Retorno a A com futuro preexistente de chave própria. Mesmo arquivo, `:130-143`. |
| B4 | Célula após o fim declarado de um futuro. Mesmo arquivo, `:107-128`. |
| B5 | Competência entregue sem célula ou transferida entre empresas. Mesmo arquivo, `:86-105`. |

A passagem efetiva desses defeitos pela suíte completa está [nao verificado]. [nao verificado]

**Produção.** O anexo x_3 informa 71 divergências, 18 com diferença de cidade, praça ou marca de feriado, e dinheiro ainda não medido. Impacto financeiro individual e estado atual [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 23:15 · sessao eb269ea7304b · RETRATO-POR-EVENTO · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar RED, mutantes e suíte | onde: app/folha/retrato_folha.py:1669

- **T-1.** Consulta agrupada por empresa e competência, com dois máximos e comparação individual do fechamento visto. `app/folha/retrato_folha.py:1669-1677`.
- **T-2.** SQL construído pelo ORM. Conferi estaticamente a referência `colaborador_id` pela chave estrangeira em `app/ponto/models.py:410` e pela junção em `app/colaboradores/models.py:323`. SQL compilado [nao verificado].
- **T-3.** Preservados `nunca lavrado` e a comparação com a manhã quando falta o visto. `app/folha/retrato_folha.py:1674,1681-1688`.
- **T-4.** Teste individual substituído pelo A/B. Preserva a prova sobre `refeita_em` e acrescenta colisão entre pessoas e precisão de microssegundos. `app/folha/tests/test_retrato_por_fato.py:168-179`.

**RED e mutante.** Substituir `Cast('colaborador_id', TextField())` pelo identificador da pessoa com maior instante visto. A primeira asserção A/B deverá falhar, pois B esconderá o atraso de A. `app/folha/tests/test_retrato_por_fato.py:176`.

Os testes antigos de custo permanecem intactos. `app/folha/tests/test_gestao_folha.py:1145` e `app/folha/tests/test_gestao_volta1.py:296`.

**Teto medido pelo `git diff --numstat`:**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 160 | 160 |
| Testes | 260 | 260 | [nao verificado]

Diff entregue na cópia, limitado aos três arquivos autorizados. `git diff --check` passou. Suíte, RED executado, mutantes e caso de origem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:12 · sessao 709cada15942 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: regularizar a referência congelada e conferir os REDs | onde: bin/tests/claude_md_linhas.ref:490

### Entrega

- **F-1:** escolha pelo `merge-base`, mediante igualdade das árvores fora de `app/docs/`. O recibo conserva o commit no ar. `bin/selos_pouso.py:11,46-52,79`.
- **F-2:** cobrança pela árvore da base ou dos elos. Bases vazias e desconhecidas são descartadas. `bin/selos_pouso.py:105-112`.
- **F-3:** hotfix, recibos vencidos, futuros, vermelhos e selos faltantes ou sobrando continuam recusados. `bin/tests/test_selos_pouso.sh:50-52,72-84`.
- **F-4:** o mapa exige dependências legíveis e os 61 registros em anotação. Simulei a alteração de `juizes.py` em memória. As 18 impressões divergiram, o teste antigo caiu e o novo passou. `bin/tests/test_selos_pouso.sh:105-108`.
- **F-5:** frase acertada em `/tmp/tmp.Eu45C3PkRE/CLAUDE.md:151`, preservando as demais linhas da regra.

### Teto

| Categoria | Acrescentadas | Limite |
|---|---:|---:|
| Ferramenta e texto, incluindo CLAUDE.md | 200 | 200 |
| Testes | 200 | 200 | [nao verificado]

Conta contra `91c2fd28a71d0edc2d3c99ad04bff789775db6d9`. `bin/selos_pouso.py:124`, `bin/tests/test_selos_pouso.sh:110`, `CLAUDE.md:151`.

### Resultados

- `test_selos_pouso.sh`: **rc 0**. Os três merges passaram em ordem. `bin/tests/test_selos_pouso.sh:74-76`.
- Na BASE: **rc 1**, no plano dos três elos. As cobranças isoladas com o código da BASE também falharam nos casos de documento, merge de documento e bases inválidas. O caso do hotfix caiu na aceitação após restaurar a base legítima. `bin/tests/test_selos_pouso.sh:57,78-82`.
- A história reta continua coberta em `bin/tests/test_selos_pouso.sh:42-53`. Os antigos casos de dois elos, avanço direto da base e documentos foram substituídos pela história de três merges e pelas duas formas de avanço documental. `bin/tests/test_selos_pouso.sh:54-82`.

### Achado no CLAUDE.md

O selo já estava vermelho na BASE por uma linha alterada em `.claude/skills/suite-e-pistas/SKILL.md:23`. Com a nova frase, passou a apontar duas linhas sem correspondência.

A referência exige regeneração por `--escrever-linhas`, conforme `bin/tests/test_claude_md_regras_preservadas.sh:116-138`. Conferi essa regeneração exclusivamente numa cópia temporária. O selo retornou **rc 0**.

A atualização definitiva acrescentaria quatro linhas à referência e retiraria duas. Faltam, portanto, **quatro linhas no teto de testes**, caso essa referência entre na peça. [nao verificado]

### Seis defeitos a plantar

Todos experimentados localmente em cópias temporárias, com rc 1.

| Mutante | Caso que o pega |
|---|---|
| Restaurar a exigência de ancestralidade | `test_selos_pouso.sh:57` |
| Retirar a igualdade de código do merge-base | `test_selos_pouso.sh:98` |
| Cobrar a base pelo nome do commit | `test_selos_pouso.sh:80` | [nao verificado]
| Retirar a validação das bases dos recibos | `test_selos_pouso.sh:78` |
| Retirar a comparação da base na cobrança | `test_selos_pouso.sh:82` |
| Ignorar a divergência da impressão, mantendo a leitura dos caminhos | `test_selos_pouso.sh:60` |

Diff entregue na cópia, sem commit. A certificação RED-CERTO fica com o Code e o opus verificador. Suite e bateria inteira [nao verificado]. [nao verificado]

## 30/12 23:07 · sessao ce7cfe12bcc8 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado | proximo: Code verificar suíte, RED e mutantes | onde: app/colaboradores/services/vinculo.py:1235

A implementação das três portas está na cópia. T-15 ficou fora pelo teto autorizado.

### Teto

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 130 | 130 |
| Testes | 280 | 280 | [nao verificado]

A contagem inclui as 242 linhas do novo arquivo de testes, ainda não rastreado pelo Git. `git diff --check` e a análise sintática passaram. Suíte, navegador e mutantes [nao verificado]. [nao verificado]

### Entrega T-1 a T-15

| Decisão | Implementação |
|---|---|
| T-1 | Função compartilhada pelas três portas, no atomic da ficha. `app/colaboradores/services/vinculo.py:1235`, `app/colaboradores/views.py:446`, `:856`, `:1701` |
| T-2 | Fechamento hoje e sucessor com fim limitado ao menor intervalo. `app/colaboradores/services/vinculo.py:1245` |
| T-3 | Futuros conservam PK, vigência e template. Posto e chave são atualizados. `app/colaboradores/services/vinculo.py:1263` |
| T-4 | Reutilização do sucessor e herança recalculada pela origem nas trocas repetidas. `app/colaboradores/services/vinculo.py:1259` |
| T-5 | Transferência da foto e materialização da referência equivalente de fase. `app/escala/folgas.py:763` |
| T-6 | Regeneração das células geradas e reapontamento das editadas, incluindo DNA. `app/ponto/portas/celula.py:371` |
| T-7 | Migração explícita da folga pela porta existente, com propagação da falha. `app/escala/folgas.py:776` |
| T-8 | Recusa do vínculo desfaz o ato. Na gaveta, desfaz o lote. `app/colaboradores/views.py:859` |
| T-9 | Confirmação simples sem vínculo e retirada com o aviso anterior. `app/colaboradores/services/vinculo.py:1243`, `app/colaboradores/views.py:876` |
| T-10 | Históricos usam o dia local capturado pela porta. `app/colaboradores/views.py:864`, `:897`, `:1712` |
| T-11 | Transferência conserva a mudança imediata de empresa. `app/colaboradores/views.py:1703` |
| T-12 | Corte das células a partir de amanhã. Prova de madrugada preparada. `app/colaboradores/services/vinculo.py:1268`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:208` |
| T-13 | Travas de empresa, pessoa e vínculo, com trilha estrita. `app/colaboradores/views.py:795`, `app/colaboradores/services/vinculo.py:1238`, `:1265` |
| T-14 | Frase compartilhada com postos e datas de efeito. `app/colaboradores/services/aviso_posto.py:27` |
| T-15 | **Pendente.** O painel ainda pode agrupar a pessoa em B no dia 28, e a semana pode atribuir dias aos dois postos. Teto disponível de zero linhas. Estimativa adicional de 25–40 linhas [nao verificado]. `app/core/services/painel_op.py:98`, `:254`, `app/escala/services/semana_do_posto.py:143` |

O sucessor copia também `chamado_ancora_id`, `regua_confianca`, `regua_classe`, `regua_avaliada_em`, `regua_dias_baixo`, `regua_corroborada_em` e `regua_corroborada_por`, preservando a certificação da fase e a avaliação já existente da régua. `app/colaboradores/services/vinculo.py:1249`, `app/escala/models.py:1132`, `:1259`

### RED preparados

Todos os motivos abaixo são expectativas pela leitura da BASE. A certificação está pendente [nao verificado].

| Teste | Motivo esperado do vermelho na BASE | [nao verificado]
|---|---|
| Três portas, feriados, fase, hora e relógio | Amanhã continua no posto A. `test_troca_de_posto_leva_a_escala.py:87` |
| Limites e futuros | O sucessor inexiste e os futuros conservam A. Mesmo arquivo, `:108`. |
| Duas trocas | Falta o sucessor reutilizável e a recomposição da chave. `:131` |
| Foto e folga manual | Foto e folga permanecem no vínculo anterior. `:145` |
| Células gerada e editada | As referências permanecem no vínculo anterior. `:164` |
| Recusa da folga | A porta grava a ficha sem executar a migração exigida. `:181` |
| Feriado marcado e administrativo | O futuro conserva a chave e o posto anteriores. `:192` |
| Batida noturna e trilha | Falta o sucessor em B e sua trilha estrita. `:208` |
| Chromium nas três portas | A frase nova inexiste. `:225` |
| Recusa no lote | Falta a operação de troca de escala cuja recusa deve desfazer a primeira gravação. `test_gaveta_do_posto.py:254` |
| Falha da trilha estrita | A trilha obrigatória da escala inexiste. `test_troca_de_posto_avisa_o_vinculo.py:213` |

Os controles antigos de aviso, ausência de vínculo, retirada, histórico local e empresa foram adaptados em `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73` e `app/colaboradores/tests/test_gaveta_do_posto.py:211`.

Os RED de serviço foram escritos antes da implementação. O caso Chromium e os ajustes dos testes antigos foram concluídos depois. [nao verificado]

### Doze defeitos a plantar

| Nº | Arquivo e trecho literal | Mutação | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `colaboradores/views.py:446` — `aviso = levar_vinculo_para_posto(...)` | Substituir por `aviso = ''` | Três portas e Chromium |
| 2 | `colaboradores/services/vinculo.py:1253` — `fechar_vigencia(atual, anterior, ...)` | Trocar `anterior` por `inicio` | Três portas, fechamento hoje |
| 3 | Mesmo arquivo, `:1250` — `data_fim=fim` | Trocar por `data_fim=None` | Limites e futuros |
| 4 | Mesmo arquivo, `:1256` — `for ec in futuros:` | Trocar por `for ec in ([novo] if novo else []):` | Limites e futuros |
| 5 | Mesmo arquivo, `:1261` — `herdada = atual.trabalha_em_feriado if ...` | Trocar por `herdada = ec.trabalha_em_feriado` | A→B→A no mesmo dia |
| 6 | Mesmo arquivo, `:1263` — `ec.trabalha_em_feriado = chave_ao_nascer(...)` | Trocar por `ec.trabalha_em_feriado = herdada` | Feriado marcado e administrativo |
| 7 | `escala/folgas.py:769` — `if dia and not any(f.data == dia for f in foto):` | Remover `not` | Foto anterior ao corte |
| 8 | Mesmo arquivo, `:776` — `elif reparentar_folga(...) not in ('migrada', 'ja_cobre'):` | Trocar por `elif False:` | Folga manual e recusa |
| 9 | `colaboradores/services/vinculo.py:1279` — `regenerar_celulas_vinculo(...)` | Substituir a chamada por `pass` | Células gerada e editada |
| 10 | Mesmo arquivo, `:1265` — `estrito=True` | Trocar por `estrito=False` | Falha da trilha estrita |
| 11 | `colaboradores/views.py:859` — `_tx.set_rollback(True)` | Remover a chamada | Recusa no lote |
| 12 | Mesmo arquivo, `:864` — `data=hoje` | Trocar por `data=timezone.now().date()` | Virada do relógio local |

### Pendências para a verificação

- A preservação da fase em fotos com referências de paridades diferentes nos dois lados do corte requer conferência específica. `app/escala/folgas.py:765` [nao verificado].
- A concorrência envolvendo mudança de empresa entre a primeira leitura e a trava da pessoa requer conferência. `app/colaboradores/views.py:795` [nao verificado].
- A prova de navegador está no arquivo novo, usando a infraestrutura Chromium existente. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:224` [nao verificado].
- A lista dos 71 continua pendente do aval do Ronald. Estado em produção [nao verificado].

**PERGUNTAS DE LEI: 0**

## 30/12 23:05 · sessao 4b7058d476da · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: censo curto da fatia 1 | onde: x_1_aval.txt:3-5 [nao verificado]
- Telefone e data antiga são mudanças expressamente autorizadas sobre o item 3c (app/docs/CORTES.md:4002).
- Dado pessoal: Central e conversa exigem a mesma permissão de gestor. Vale a proibição de exportar (app/chamados/views.py:848,1027; CLAUDE.md:159).
- Telefone já chega em lote pelo `in_bulk()` e fica em `g.colab.telefone`, sem consulta por pessoa (app/chamados/services/painel.py:498-512; app/colaboradores/models.py:341).
- Salto: `abrirFio` já procura o chamado pelo ID, rola até ele e destaca por 1,4 segundo (app/templates/chamados/painel_gestao.html:512-520).
- A conversa carrega todos os chamados da pessoa, sem limite de 47 (app/chamados/services/fio.py:583-607).
- Falta devolver os chamados à lista e passar o ID exato do clicado (app/chamados/services/painel.py:512-516; app/templates/chamados/partials/_lista_resumo.html:48-49).
- Obs. 1. O teste atual verifica a existência do destino. A nova prova deve conferir também a rolagem e o destaque do chamado do meio (app/chamados/tests/test_smoke_central_limpa.py:157; x_1_aval.txt:5).
- Obs. 2. Anexos conferidos pelo texto fornecido. Registro local dos dois avais novos [nao verificado].

## 30/12 23:04 · sessao c1b2b90c26c3 · RETRATO-POR-EVENTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir o frescor agrupado e testar a colisão entre pessoas na última volta | onde: app/folha/retrato_folha.py:1670

## 1. Mesma classe?

**Sim para a espera e a recuperação. Não para o frescor.**

| Caso | Laudo anterior — x_2 | Laudo novo — x_1 |
|---|---|---|
| B4 | “Espera permanente” | “pode esperar indefinidamente” |
| B6 | “a relavra pode falhar” | “o lavrador ignora essa fonte” |
| B7 | “sem tentar novamente a foto” | “outro múltiplo de cinco” |
| Frescor | “Conforme à comparação pedida” | “regressão dos dois testes de frescor” | [nao verificado]

Os trechos estão no dado raspado fornecido. Os arquivos originais dos laudos estão [nao verificado].

O laço por classe procede para B4, B6 e B7, conforme `CLAUDE.md:221-230`. O frescor constitui um bloqueio distinto, demonstrado pelas duas quedas relatadas em x_5 e pela consulta individual introduzida em `app/folha/retrato_folha.py:1670-1673`.

## 2. Quanto afeta e o que a pessoa vê

O PRINCÍPIO estabelece três critérios decisivos:

- “Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio ou nao tem volta.” `CLAUDE.md:166-167`
- “Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia e a entrega obrigatoria ou o PRONTO da fatia nao cumpridos”. `CLAUDE.md:167-168`
- “Para este portao, o corte define a prova da LEI-AKITA 6 como reproducao por porta de producao ou por dado real.” `CLAUDE.md:169`

Os 603 colaboradores e zero minutos do aval correspondem ao impacto declarado da obra inteira. O dado fornecido não quantifica a incidência de B4, B6 ou B7 por competência. Essa estratificação permanece [nao verificado].

### A manhã fecha a espera?

**Fecha a espera pela montagem da foto.** A manhã chama `montar_linhas` sem recorte individual e substitui todo o JSON, independentemente das guardas da rotina por fato. `app/folha/management/commands/lavrar_retrato_folha.py:174-188`

A recuperação da própria conta depende da derivação. A manhã pode fotografar um fechamento ainda vencido. `app/folha/management/commands/lavrar_retrato_folha.py:64`, `app/ponto/services/fechamento.py:2233-2252`.

### B4 — SALDO

A pessoa conserva sua linha anterior enquanto `derivado_em` estiver nulo. O código documenta quatro fechamentos de desligados fora do universo da derivação, numa medição histórica em sombra de 18/10. A incidência atual está [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:64,97-99`, `app/ponto/services/fechamento.py:2239-2250`.

O usuário poderá continuar vendo a retenção anterior até a manhã. A manhã publica novamente a classificação disponível. Se a conta continuar vencida, a nova foto pode conservar a retenção. `app/folha/management/commands/lavrar_retrato_folha.py:174-188`.

**Decide o aval x_3:** “Se a conta da pessoa ainda nao se refez, a linha espera por ela”. O próprio código classifica a aposentadoria desses fechamentos como problema de outra família, o ciclo de vida do fechamento. Aplica-se “Achado fora do marco segue o ESMERIL”. `app/ponto/services/fechamento.py:2246-2250`, `CLAUDE.md:172-174`.

### B6 — SALDO

A decisão de HE fica gravada e pode produzir `AvisoResolver`. A relavra do fechamento ocorre depois do commit. A descoberta da foto consulta eventos e fechamentos, deixando o aviso fora de suas fontes. `app/chamados/services/resolver_he.py:166-168`, `app/ponto/portas/he.py:235-259`, `app/folha/management/commands/lavrar_retrato_folha.py:43-66`.

A pessoa pode ver sua decisão na Resolver enquanto permanece retida na Folha. Se nenhum fechamento mudou depois da manhã, o indicador de frescor pode continuar verde. `app/chamados/services/resolver_he.py:169-175`, `app/folha/retrato_folha.py:1677-1691`.

A manhã consulta novamente a classificação, incluindo o estado das decisões de HE. Uma decisão concluída pode eliminar aquela retenção, respeitadas as demais condições de entrada. `app/folha/export.py:1186-1222`.

**Decide o mesmo trecho do aval sobre aguardar a conta.** B6 possui registro do ato, mas a conta pode não ter sido refeita. A incidência de decisões com relavra mal-sucedida está [nao verificado]. A reprodução exigida pelo PRINCÍPIO permanece ausente. `CLAUDE.md:169-174`.

### B7-A — Próxima tentativa em cinco minutos — SALDO

Uma montagem que falha às 09:25 encontra a próxima oportunidade nominal às 09:30. O consumidor roda a cada minuto, mas chama o lavrador somente nos múltiplos de cinco. `app/config/crons.py:454`, `app/chamados/management/commands/consumir_eventos_celula.py:40-42`.

A espera nominal para nova tentativa cabe nos quinze minutos do aval. O tempo efetivo de recuperação, considerando trava, volume e duração do processamento, está [nao verificado].

Há um saldo adicional. O sucesso do consumidor às 09:26 pode encerrar seu alarme sem uma nova tentativa de montagem. `bin/cron_run.sh:27-35`.

**Decide a entrega obrigatória do aval de quinze minutos**, combinada com a exigência de prova do PRINCÍPIO. O laudo anterior exigiu recuperação no minuto seguinte, requisito que o aval não estabelece literalmente. `CLAUDE.md:167-169`.

### B7-B — Uma foto impede as seguintes — SALDO, por falta de margem

Aqui existe um defeito estrutural mais relevante. Uma exceção em `montar_linhas` interrompe o laço das fotos. A ordenação por ano, mês e empresa permite repetir a interrupção nas rodadas seguintes, enquanto a foto defeituosa continuar candidata. `app/folha/management/commands/lavrar_retrato_folha.py:83,107-133`, `app/folha/models.py:467-473`.

Uma rodada seleciona até 150 pares pessoa/foto. Uma falha na primeira foto pode impedir todo o restante desse lote. As fotos gravadas anteriormente conservam seus commits. `app/folha/management/commands/lavrar_retrato_folha.py:103-133`.

O DP continua vendo as linhas antigas das fotos impedidas. A manhã tem execução, carimbo e alarme próprios. `app/config/crons.py:1800-1802`, `bin/cron_run.sh:22-35`.

A dependência entre fotos foi criada no caminho incremental. Sua ocorrência real e eventual impedimento da manhã estão [nao verificado]. Pelo item 5 do próprio pedido, fica como SALDO se faltar espaço, sujeito à regra de reprodução do `CLAUDE.md:169-174`.

### Dinheiro

B4, B6 e B7 afetam diretamente a atualização da lista, seus contadores e o PDF da lista. O TXT, a aprovação do fechamento e o PDF de validação continuam consultando a classificação canônica. `app/folha/views_retrato.py:202-209,424-440`, `app/folha/views.py:271,314`, `app/ponto/views.py:1318-1325`, `app/folha/validacao_pdf.py:65-67`.

Ocorrências de dinheiro errado, competência exportada alterada ou dado misturado nos três casos estão [nao verificado].

## 3. Frescor — BLOQUEIA

O dado x_5 registra as duas quedas. A causa está na mudança da cardinalidade da consulta. Cada fechamento passou a produzir uma linha devolvida ao Python. `app/folha/retrato_folha.py:1670-1673`.

### Diff exato proposto

Em `app/folha/retrato_folha.py:1645-1681`:

```diff
@@ -1645,5 +1645,4 @@
-    from collections import defaultdict
-    from django.db.models import JSONField, Q
+    from django.db.models import DateTimeField, Func, JSONField, Max, Q, TextField, Value
     from django.db.models.expressions import RawSQL
+    from django.db.models.functions import Cast, Coalesce
     from django.utils import timezone
-    from django.utils.dateparse import parse_datetime
@@ -1670,4 +1669,9 @@
-    _fechamentos = defaultdict(dict)
-    for _eid, _m, _an, _cid, _hora in FechamentoMensal.objects.filter(_filtro_fechamentos).order_by().values_list(
-            'colaborador__empresa_id', 'mes', 'ano', 'colaborador_id', 'atualizado_em'):
-        _fechamentos[_eid, _m, _an][_cid] = _hora
+    _pendentes = Q(pk__isnull=True)
+    for (_eid, _m, _an), (_lav, _vistos) in _lavras.items():
+        _visto = Func(Value(_vistos, output_field=JSONField()), Cast('colaborador_id', TextField()),
+                      function='jsonb_extract_path_text', output_field=TextField())
+        _pendentes |= Q(colaborador__empresa_id=_eid, mes=_m, ano=_an, atualizado_em__gt=_lav) & Q(
+            atualizado_em__gt=Coalesce(Cast(_visto, DateTimeField()), Value(_lav)))
+    _fechamentos = {(_eid, _m, _an): (_novo, _atrasado) for _eid, _m, _an, _novo, _atrasado in
+                    FechamentoMensal.objects.filter(_filtro_fechamentos).order_by()
+                    .values_list('colaborador__empresa_id', 'mes', 'ano').annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes))}
@@ -1677,5 +1681,2 @@
-            _lav, _vistos = _lavras.get((_eid, _m, _an), (None, {}))
-            _fechos = _fechamentos[_eid, _m, _an]
-            _novo = max(_fechos.values(), default=None)
-            _atrasado = max((_hora for _cid, _hora in _fechos.items() if _lav and _hora > _lav and
-                             _hora > (parse_datetime(_vistos[str(_cid)]) if _vistos.get(str(_cid)) else _lav)), default=None)
+            _lav, _ = _lavras.get((_eid, _m, _an), (None, {}))
+            _novo, _atrasado = _fechamentos.get((_eid, _m, _an), (None, None))
```

A consulta continua devolvendo o maior fechamento do grupo em `_novo`. O segundo `MAX` considera exclusivamente os fechamentos posteriores à manhã e ao visto da própria pessoa. Ausência de visto ou visto nulo utiliza o carimbo da manhã. A classificação `nunca lavrado` continua sendo decidida pelo laço existente. `app/folha/retrato_folha.py:1664-1691`.

### Compatibilidade e precisão

| Pergunta | Resposta |
|---|---|
| O Django aceita `filter=` no agregado? | Sim, por API. A versão é 5.2.14 e a casa já usa `Max` com `filter=Q(...)`. `app/requirements.txt:13`, `app/escala/services/furos_diarios.py:187-188`. |
| Aceita expressão do lado direito do lookup? | Sim. Há uso de `Coalesce` nessa posição. `app/core/atos_de_gestao.py:737`. |
| Tipo do visto no JSON | String ISO 8601 produzida por `isoformat()`, ou `null`. `app/folha/management/commands/lavrar_retrato_folha.py:62-63`, `app/folha/models.py:455`. |
| Fuso | UTC por padrão da leitura Django com `USE_TZ=True`. O fuso de apresentação é `America/Sao_Paulo`. `app/config/settings/base.py:95-97`. |
| Fração | Seis casas de microssegundos quando presentes, omitidas quando zero, pelo `isoformat()`. `app/folha/management/commands/lavrar_retrato_folha.py:63`. |
| Perda de precisão | A conversão proposta de texto para timestamp com fuso preserva os microssegundos e o instante de `atualizado_em`. `app/ponto/models.py:484`, `app/config/settings/prod.py:11`. Execução e SQL compilado [nao verificado]. |

### Os dois testes da pista [nao verificado]

- **A2-R9** procura literalmente `MAX("ponto_fechamentomensal"."atualizado_em")`. Conta consultas que contêm a expressão, permitindo até uma, e exclui essa consulta das outras leituras mensais. Dois agregados no mesmo `SELECT` satisfazem esse contrato. `app/folha/tests/test_gestao_folha.py:1146-1148,1194-1206`.
- **V10** identifica consultas por `sql.lstrip().upper().startswith('SELECT')` e soma `cursor.rowcount`. Acrescentar 299 fechamentos ao mesmo grupo conserva uma linha no resultado agrupado. `app/folha/tests/test_gestao_volta1.py:301-316`.

A previsão é corrigir ambas as quedas sem alterar esses testes. Passagem efetiva [nao verificado]. [nao verificado]

## 4. Teste da colisão A/B [nao verificado]

Aproveitar a fixture de dois colaboradores já existente na suíte da obra permite preservar as provas anteriores dentro das 260 linhas. `app/folha/tests/test_retrato_por_fato.py:24-58,76-78`.

Sai integralmente o teste individual de `app/folha/tests/test_frescor_do_retrato.py:164-175`, incluindo sua linha em branco final. São 12 adições da obra removidas.

Entra, imediatamente antes de `app/folha/tests/test_retrato_por_fato.py:168`, este teste de 12 linhas:

```diff
@@ -167,0 +168,12 @@
+    def test_refeita_em_nao_substitui_o_fechamento_visto(self):
+        a, b = FATO.replace(microsecond=123456), RODADA.replace(microsecond=123456)
+        self.fecho(0).update(atualizado_em=a)
+        self.fecho(1).update(atualizado_em=b)
+        self.foto.linhas = [{'colab': self.colabs[i].pk, 'refeita_em': b.isoformat(),
+                             'visto': {'eventos': None, 'fechamento': visto.isoformat()}} for i, visto in enumerate((a, b))]
+        self.foto.save(update_fields=['linhas'])
+        self.fecho(0).update(atualizado_em=b)
+        self.assertEqual('desatualizado', self.frescor())
+        self.foto.linhas[0]['visto']['fechamento'] = b.isoformat()
+        self.foto.save(update_fields=['linhas'])
+        self.assertEqual('atualizado', self.frescor())
```

A primeira asserção exige detectar A às 09:25 apesar de B já ter visto exatamente aquele instante. A segunda exige reconhecer a igualdade dos carimbos individuais, incluindo os microssegundos. O teste também conserva a prova de que `refeita_em` não substitui o fechamento visto. Referência do teste substituído `app/folha/tests/test_frescor_do_retrato.py:165-174`.

**Conta: −12 +12 = 0.** Execução [nao verificado].

## 5. Isolamento da montagem defeituosa

**Não coube. SALDO.**

A menor variante legível que examinei acrescentaria oito linhas de produto, capturando as exceções de montagem, acumulando-as e levantando `ExceptionGroup` depois de tentar as demais fotos selecionadas. A imagem utiliza Python 3.13. `app/Dockerfile:1`, `app/folha/management/commands/lavrar_retrato_folha.py:106-112,138`.

O total passaria a 168/160, antes de acrescentar a prova específica. Essa variante fica fora da última volta.

## 6. Escopo final e teto

**DECIDIDO PELA LEI §7b: reduzir o escopo da última volta à correção do frescor e à prova da colisão individual.** `CLAUDE.md:231-235,278-281`.

O `git diff --numstat 07dd177e2a` retornou que a cópia não contém repositório Git. A conta abaixo é reconstituída pelo x_4 fornecido. Numstat efetivo [nao verificado].

| Produto | Adições finais previstas |
|---|---:|
| Lavrador | 109 |
| Consumidor | 5 |
| Fora da Folha | 11 |
| Retrato | 25 |
| Views | 8 |
| Templates | 2 |
| **Total** | **160/160** |

No frescor, as importações economizam uma adição, a consulta agrupada acrescenta quatro e a leitura do resultado economiza três. Uma linha da consulta coincide literalmente com a base reproduzida em x_4. Saldo líquido zero. `app/folha/retrato_folha.py:1645-1681`.

| Testes | Adições finais previstas | [nao verificado]
|---|---:|
| Retrato por fato, incluindo o teste A/B | 259 | [nao verificado]
| Classificação temporal | 1 |
| **Total** | **260/260** |

Conta pelo x_4 e pela substituição descrita no item 4. Numstat efetivo [nao verificado].

### Entra

- Agregação do frescor por empresa, mês e ano, com comparação individual. `app/folha/retrato_folha.py:1670-1681`.
- Teste da colisão A/B, preservando a prova de precisão e igualdade. `app/folha/tests/test_retrato_por_fato.py:168` — inserção proposta.
- Correções anteriores de descoberta, transferência, revalidação e teto do lote. `app/folha/management/commands/lavrar_retrato_folha.py:48-133`.

### Saldos — texto pronto para registro

| Saldo | Texto |
|---|---|
| B4 | Fechamento vencido de desligado fora da derivação pode permanecer aguardando recálculo. A manhã refaz a foto. Resolver o ciclo de vida desses fechamentos na família responsável. `app/ponto/services/fechamento.py:2239-2250`. |
| B6 | Decisão de HE com relavra mal-sucedida pode conservar a foto antiga até a manhã. Aval permite aguardar a conta. Incidência [nao verificado]. `app/chamados/services/resolver_he.py:166-168`. |
| B7-A | Nova tentativa nominal no múltiplo de cinco seguinte. O alarme do consumidor pode fechar antes dessa tentativa. `bin/cron_run.sh:27-35`, `app/chamados/management/commands/consumir_eventos_celula.py:41-42`. |
| B7-B | Isolar exceções de montagem entre fotos e devolver erro ao fim da rodada. Oito linhas adicionais de produto. Sem margem nesta obra. `app/folha/management/commands/lavrar_retrato_folha.py:107-138`. |

### Fila secundária dos laudos

Além dos quatro saldos acima, ficam registrados os achados já levantados, cuja ocorrência ou impacto real estão [nao verificado]:

- Hora da última remoção isolada pode desaparecer com a linha. `app/folha/management/commands/lavrar_retrato_folha.py:128-129`, `app/folha/views_retrato.py:215-218`.
- Renomeação pode conservar a posição anterior da linha. `app/folha/management/commands/lavrar_retrato_folha.py:126-131`.
- Limpeza de eventos antigos pode alterar a impressão. `app/chamados/reconciliador.py:1740`, `app/folha/management/commands/lavrar_retrato_folha.py:61-63`.
- Alteração concorrente entre a segunda leitura e o save. `app/folha/management/commands/lavrar_retrato_folha.py:117-133`.
- Custo real sob trava e cumprimento dos vinte minutos diários. `app/chamados/reconciliador.py:1544,1570-1576`.
- Causa individual da publicação independente de HE. `app/ponto/services/he_pendente_lavrado.py:249-257`.

## 7. Seis defeitos a plantar

As quedas abaixo são previstas pela leitura das asserções. Execução dos mutantes [nao verificado].

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/folha/retrato_folha.py:1670-1673` — agregação proposta `.values_list(...).annotate(...)` | Inverter para `.annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes)).values_list('colaborador__empresa_id', 'mes', 'ano', '_x', '_y')` | `test_V10_custo_clique` — `app/folha/tests/test_gestao_volta1.py:301-316`. |
| 2 | `app/folha/retrato_folha.py:1670` — `Cast('colaborador_id', TextField())` proposto | `Value(max(_vistos, key=lambda cid: _vistos[cid] or '', default=''))` | Novo teste A/B, primeira asserção `desatualizado`. Inserção proposta em `app/folha/tests/test_retrato_por_fato.py:168`. |
| 3 | `app/folha/management/commands/lavrar_retrato_folha.py:54` — `\| Q(processado_em__gte=corte)` | Suprimir o trecho | `test_evento_na_fila_morto_e_antigo_processado_tarde`, `app/folha/tests/test_retrato_por_fato.py:194-197`. |
| 4 | `app/folha/management/commands/lavrar_retrato_folha.py:120` — `and not depois[cid][1]` | Suprimir a guarda | `test_contas_vencidas_antes_e_durante_montagem_e_frescor`, `app/folha/tests/test_retrato_por_fato.py:175-178`. |
| 5 | `app/folha/management/commands/lavrar_retrato_folha.py:121` — `and depois[cid][0] == leitura[cid][0]` | Suprimir a comparação | `test_fato_confirmado_depois_da_leitura_com_hora_anterior`, `app/folha/tests/test_retrato_por_fato.py:200-205`. |
| 6 | `app/folha/management/commands/lavrar_retrato_folha.py:104` — `sorted(candidatos)[:150]` | `sorted(candidatos)` | `test_teto_da_rodada_prioriza_o_fato_mais_velho`, `app/folha/tests/test_retrato_por_fato.py:239-241`. |

**Conclusão:** a última volta tem uma correção delimitada, com previsão de caber exatamente no teto. O pouso continua condicionado à prova do frescor, ao caso de origem e aos portões de mão única previstos no `CLAUDE.md:175-179`. Suíte, custo real, mutantes e execução do diff permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:03 · sessao 392022dc07e6 · O280 · leitura · origem=Code

RESUMO: mesma classe sim | seguram 3 | continuar última volta | proximo: corrigir composição dos julgados | onde: app/ponto/calculador/pausa_janela.py:88

**1. Classe e origem**

- **Sim.** x_2 B1: «Parte fechada perdida». x_1 B1: «a recomposição pode ressuscitar pares degenerados». Mesma classe de defeito na medição da parte fechada de jornada aberta. `app/ponto/calculador/pausa_janela.py:86-88`
- B1 nasceu na volta 1 para blocos abertos. Antes devolvia zero. A recomposição de blocos fechados já apresentava o mesmo risco. `x_3_fatia.patch`, `_medir`.
- B2 e B3 já existiam na fatia examinada por x_2. O patch anterior contém respectivamente o recorte sem união e a guarda de confirmação da ata. `x_3_fatia.patch`, `app/ponto/calculador/pausa_janela.py:23,78-81`

**2. B1 — recomposição de par degenerado**

- Fatia 2 recebe E08 S10 E11 S11:00:30 E12 S15 E16 aberto. Com as pausas reconhecidas, entrega 120 + 180 minutos. Descarta os 30 segundos e mantém E16 em aberto. `app/ponto/calculador/dia_e_pares.py:49-57`
- O piso do par é 60 segundos. O piso da pausa é 15 minutos. As pausas intermediárias de 60, 59,5 e 60 minutos passam pelo segundo piso. `app/ponto/turnos.py:137-138,496,542`
- A fatia 3 escolhe S15 pelo `max`. Mede 420 − 60 − 59,5 = **300,5 minutos**. Ressuscita o segmento descartado. `app/ponto/calculador/pausa_janela.py:88,106`
- **Devido: 300 minutos**, com pendência de aberto. L-088 e corte da recomposição da parte fechada. `app/docs/LEIS.md:122`, `app/docs/CORTES.md:1044`
- Alcançável pelo pareador com marcas internas e separador positivo. O caminho de escrita humana admite colisão de tipos opostos, permitindo inclusive os 30 segundos. `app/ponto/turnos.py:1385-1439`, `app/ponto/registro_batida.py:220-233`
- Ocorrência das sete marcas em produção [nao verificado]. **Segura**, por regressão introduzida na volta. `CLAUDE.md:166-171`

**3. B2 — sobreposição de pausas**

- Trabalho integral 08–17, descontando 10–13, resulta em 360. Na faixa 08–11:15, resulta em 120. `app/ponto/calculador/periodo.py:295-303`
- Na faixa 11:15–17, o recorte produz 11:15–12 e 11:15–13. O segmentador aceita o primeiro, avança para 12 e ignora o segundo. Base incorreta de **300**, total repartido de **420**. `app/ponto/calculador/pausa_janela.py:23-25,106-108`
- **Devido: 360 trabalhados = 240 base + 120 fora da entrada**, descontando a união da pausa uma vez. CLT art. 71 e L-097. `app/ponto/turnos.py:499-544`, `app/docs/LEIS.md:117`
- O juiz aceita a pausa declarada pelas lâmpadas e um par interno adicional. O pareador publica `Xi` e `X`, e `_pares_marcados` admite ambos. `app/ponto/turnos.py:808-883,1888-1898,1936-1964`
- Ressalva decisiva: cadastro com vão de três horas em turno comum ativa o separador zero. Plantão ou pausa efetivamente declarada na ata de um cadastro contínuo permitem outra resposta. `app/escala/servico_jornada.py:114,130-157`, `app/ponto/calculador/dia_e_pares.py:32`
- Produção da ata exata do laudo [nao verificado]. Ausência de produtor também [nao verificado]. **Segura pela dúvida.** `CLAUDE.md:169-171`

**4. B3 — ata indisponível**

- Com DNA de duração declarada, E08–S12:01, trabalha=True e `ata={}`, o juiz devolve desalinhamento por falta de lâmpadas. `app/ponto/juiz_batida.py:240,294-302`
- O pareador exige lâmpadas para registrar essa espécie de recusa. A ata vazia passa sem pendência. `_ata_fecha` recusa confirmação e `duracao` fica zero. Saída: **241 minutos sem pendência da pausa**. `app/ponto/turnos.py:1745-1753`, `app/ponto/calculador/pausa_janela.py:27-33,78-81`
- Pela L-032 e corte acima de quatro horas, a jornada confirmada deve entregar **181 minutos**. Enquanto faltar confirmação, 241 é valor provisório com pendência explícita, pela L-088. `app/docs/CORTES.md:983`, `app/docs/LEIS.md:82,122`
- A célula recém-criada nasce com ata nula, equivalente à vazia para esse juiz. Há produtor real da classe. `app/ponto/portas/celula.py:367-368`, `app/escala/models.py:2061`, `app/ponto/juiz_batida.py:240`
- Escrita literal de `{}` pelo cartório [nao verificado]. **Segura**, pois a indisponibilidade produz silêncio no caminho da fatia. `CLAUDE.md:167-171`

**5. Direção da última volta**

- **B1:** conservar os pares fechados julgados no recorte e acrescentar somente pausas abaixo do piso pertencentes à parte fechada. Substituir 87–88; fundir as guardas 21–22 e 90–91. Preservar os 240 minutos do caso 24. `app/ponto/calculador/pausa_janela.py:21,87,90`, `app/ponto/tests/test_o280_bateria_da_lei.py:6668`
- **B2:** unir pausas antes de qualquer medição, substituindo o recorte de 23. Fundir as guardas simples de 52–53, 63–64 e 100–101. Mudam os valores com sobreposição efetiva. `app/ponto/calculador/pausa_janela.py:23,52,63,100`
- **B3:** publicar a falta de confirmação em 78–81. Fundir a guarda 104–105. Preservar 241 provisórios e os 181 dos casos confirmados. `app/ponto/calculador/pausa_janela.py:78,104`
- **Testes:** reaproveitar a matriz dos casos 08, 24 e 28, exercitando os produtores reais. Liberar linhas fundindo as assertivas relacionadas de envelope e base e eliminando a variável intermediária `julgados`. `app/ponto/tests/test_o280_bateria_da_lei.py:6634,6668,6673,6707-6715`. Cabimento final em 150/140 [nao verificado].

**Decisão: continuar com a última volta.** Os três achados estão no escopo da composição já autorizada. Nenhum exige alterar os juízes compartilhados. A ausência de leitor pagador permite corrigir localmente, mas o PRINCÍPIO também bloqueia defeito no caminho da própria fatia. `app/docs/CORTES.md:3874-3884`, `CLAUDE.md:166-171`

PERGUNTAS DE LEI: 0

## 30/12 23:01 · sessao 1bf81d1312dd · - · - · origem=Ronald (tmux)

**Frescor:** a troca proposta mantém o teto de 160 linhas de produto por contagem do x_4. O agregado com filtro é compatível com Django 5.2.14, conforme `app/requirements.txt:13` e o uso de `Max(..., filter=Q(...))` em `app/escala/services/furos_diarios.py:187-188`. Execução [nao verificado].

**Teste:** substituir as 12 linhas de `app/folha/tests/test_frescor_do_retrato.py:164-175` pelo teste de 12 linhas comunicado ao agente principal, aproveitando a fixture de duas pessoas em `app/folha/tests/test_retrato_por_fato.py:32-48`. O teste cobre a colisão dos vistos e a preservação dos microssegundos, mantendo 260 linhas por contagem do x_4.

O comando `git diff --numstat 07dd177e2a` retornou que a cópia não possui repositório Git. Contagem efetiva pelo Git [nao verificado].

## 30/12 23:01 · sessao 89ded0191c5e · ACABAMENTO-DO-LAUDO-3012 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e opus conferir APROVA-DIFF | onde: app/ponto/services/espelho.py:414

Construção concluída na cópia, sobre a BASE solicitada.

**Teto conferido pelo `git diff --numstat`**

| | Acrescentadas | Teto |
|---|---:|---:|
| Produto | 52 | 60 |
| Testes | 150 | 150 | [nao verificado]

São 202 linhas brutas de teste, descontadas 52 atualizações de expectativas antigas. [nao verificado]

Sintaxe Python e `git diff --check` conferidos. Execução dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

### Decisões implementadas

| Decisão | Resultado | Onde |
|---|---|---|
| A-1 | Busca e praça acompanham a empresa. Filtros vazios são omitidos. | `app/templates/chamados/painel_gestao.html:613` |
| A-2 | Vazio explica o início efetivo e oferece ver todos com os filtros conservados. | `app/chamados/views_resolver.py:511`, `app/templates/chamados/resolver.html:130` |
| A-3 | Uma função apresenta a palavra da ação gravada, inclusive nas fotos antigas. | `app/chamados/services/tarefa_do_dia.py:1214`, `app/folha/portas_retencao.py:488` |
| A-4 | A deduplicação conserva portas distintas. Caso conferido: **Decidir** e **Decidir ausência**. | `app/folha/portas_retencao.py:478`, `app/folha/tests/test_retrato_folha_drawer.py:124` |
| A-5 | Dias em DD/MM nos motivos, destrava, datas, informativo e botões da gaveta. | `app/folha/retrato_folha.py:1324`, `app/templates/folha/_retrato_o_que_fazer.html:43` |
| A-6 | Compatibilidade com a subida pelo uso dos filtros existentes e das condições sobre o contexto. | `app/templates/chamados/resolver.html:130`, `app/templates/ponto/espelho.html:158` |
| A-7 | Textos da Folha, evidência antiga e carimbo da HE traduzidos. | `app/templates/folha/_gestao_pessoa.html:30`, `app/templates/ponto/gestao_he.html:56`, `app/ponto/views.py:844` |
| A-8 | Novos imports no topo dos módulos. | `app/folha/portas_retencao.py:5`, `app/folha/retrato_folha.py:25`, `app/ponto/services/espelho.py:12` |
| A-9 | Ausência integral aprovada prevalece sobre a marca antiga. Ausência parcial respeita a marca da célula. | `app/ponto/services/espelho.py:414` |
| A-10 | Transporte de `dispensada` e preservação do marco durante a reconstrução por sobra. | `app/escala/utils.py:1208`, `app/ponto/services/espelho.py:811` |
| A-11 | Calendário e cartão apresentam a hora prevista seguida da palavra, com as cores existentes. | `app/templates/ponto/espelho.html:158`, `app/templates/ponto/espelho.html:254` |
| A-12 | Sem palavra publicada, aparece somente a hora prevista. | `app/ponto/services/espelho.py:814`, `app/templates/ponto/espelho.html:254` |

O mapa histórico `PORTA_DO_FIO` de `app/folha/retrato_folha.py:1159` possui referências em testes, como `app/folha/tests/test_retrato_folha_drawer.py:138`, mas nenhum chamador de apresentação encontrado na cópia.

### Os 11 defeitos a plantar

| Nº | Mutante | RED que o pega |
|---:|---|---|
| 1 | Retirar `q` e `praca` do destino da Central. | (a) `app/chamados/tests/test_smoke_central_abre_resolver.py:44` |
| 2 | Explicar o vazio somente no período automático. | (b) `app/chamados/tests/test_resolver_lista.py:130` |
| 3 | Restaurar o rótulo gravado em `link_do_endereco`. | (c) `app/folha/tests/test_retrato_folha_drawer.py:114` |
| 4 | Restaurar os rótulos gravados em `texto_das_portas_gravadas`. | (c) `app/folha/tests/test_retrato_folha_drawer.py:128` |
| 5 | Restaurar a apresentação ISO dos dias. | (d) `app/folha/tests/test_retrato_folha_drawer.py:474` |
| 6 | Restaurar a evidência `nenhuma celula missing`. | (e) `app/folha/tests/test_gestao_atos.py:107` |
| 7 | Restaurar a frase antiga da HE na tela e no PDF. | (f) `app/ponto/tests/test_tela_gestao_he.py:114`, `:146` |
| 8 | Descartar `dispensada` no adaptador da grade. | (j) `app/escala/tests/test_realizado_grade.py:9` |
| 9 | Fazer a marca antiga vencer a ausência aprovada. | (i) `app/ponto/tests/test_impar_tela.py:91` |
| 10 | Retornar `falta` quando não houver marca nem cobertura. | (k) `app/ponto/tests/test_impar_tela.py:95` |
| 11 | Reconstruir a lista conservando somente os marcos faltantes. | (l) `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:452` |

Os casos (g), (h) e (j) também conferem a saída do montador real nos dois desenhos do espelho, em `app/ponto/tests/test_impar_tela.py:82`.

### Testes antigos com atualização de texto esperado [nao verificado]

- `app/chamados/tests/test_e3_leitores_c17_chamadores.py:131`
- `app/chamados/tests/test_e3_r3_c14_sem_banco.py:162`
- `app/colaboradores/tests/test_retrato_no_drawer.py:218`
- `app/folha/tests/test_bo_deise_destrava.py:93`
- `app/folha/tests/test_dono_cadastral_do_dia.py:200`
- `app/folha/tests/test_haiku_fora_da_folha.py:615`
- `app/folha/tests/test_lei_desligado_nao_trava.py:165`
- `app/folha/tests/test_os6_botao_do_dia.py:101`
- `app/folha/tests/test_os6_botao_do_dia_c2.py:291`
- `app/folha/tests/test_os6_botao_do_dia_c3.py:277`
- `app/folha/tests/test_os6_botao_do_dia_c5.py:66`
- `app/folha/tests/test_os6_fio_unico_sem_banco.py:472`
- `app/folha/tests/test_retrato_folha_drawer.py:83`
- `app/folha/tests/test_retrato_porta_pelo_motivo.py:32`
- `app/ponto/tests/test_tela_gestao_he.py:114`

As expectativas sobre os rótulos efetivamente gravados foram preservadas em `app/folha/tests/test_retrato_destinos_no_core.py:93` e `:187`.

**CASO-DE-ORIGEM:** o teste de navegador está fixado em 30/12/2026, com empresa, nome e praça, incluindo a conferência da volta à Central. `app/chamados/tests/test_smoke_central_abre_resolver.py:41`. Execução [nao verificado].

**LEI-AKITA:** origem=app/chamados/services/tarefa_do_dia.py:1214, testemunha=ação gravada no endereço e cobertura aprovada da Folha, RED=casos a–l acima, quem-mais-le=gaveta da pessoa, lista da Folha, Gestão de HE e espelho, juizes novos=0, padrao=Single Source of Truth.

Diff entregue na cópia, sem commit. [nao verificado]

## 30/12 23:00 · sessao c38e610278b9 · - · - · origem=Ronald (tmux)

**Mesma classe? Sim para B4, B6 e B7.** O laudo anterior apontou espera permanente, relavra mal-sucedida e recuperação incompleta. O novo conserva os três casos. Frescor é regressão distinta, com duas quedas registradas na pista pelo dado fornecido.

- **B4 — SALDO.** A manhã remonta integralmente o retrato e substitui suas linhas, embora possa permanecer a conta vencida de desligados fora da derivação. O próprio código registra quatro casos históricos em sombra e classifica o problema como ciclo de vida do fechamento. Incidência atual [nao verificado]. `app/ponto/services/fechamento.py:2239-2250`, `app/folha/management/commands/lavrar_retrato_folha.py:64,174,186-188`.
- **B6 — SALDO.** A decisão tem aviso gravado. A relavra pode falhar após o commit, situação para a qual o aval permite aguardar a conta. A manhã consulta novamente o estado vivo das decisões de HE e a pessoa pode sair da retenção correspondente, se os demais critérios permitirem. Incidência atual [nao verificado]. `app/chamados/services/resolver_he.py:166-175`, `app/ponto/portas/he.py:235-259`, `app/folha/export.py:1186-1222`.
- **B7, nova tentativa — SALDO.** A tentativa seguinte ocorre nominalmente em cinco minutos, dentro dos quinze do aval. A execução comum intermediária pode encerrar o alarme mesmo sem tentar novamente a foto. `app/chamados/management/commands/consumir_eventos_celula.py:40-42`, `bin/cron_run.sh:27-35`.
- **B7, exceção persistente — SALDO se não couber.** Uma montagem defeituosa impede as seguintes naquela rodada e pode fazê-lo nas seguintes. A manhã permanece independente, com carimbo e alarme próprios. Ocorrências, afetados e minutos reais [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:107-133`, `app/config/crons.py:1800-1802`, `bin/cron_run.sh:22-35`.

A lei distingue regressão criada pela volta, bug provado no caminho e entrega obrigatória descumprida, exigindo reprodução por porta de produção ou dado real. Achados fora do marco seguem o ESMERIL. `CLAUDE.md:166-174`. Os 603 colaboradores do aval representam o universo declarado, sem estratificação dos três casos [nao verificado]. `CLAUDE.md:250-253,263-269`.

PERGUNTAS DE LEI: 0

## 30/12 23:00 · sessao 2c330346732b · - · - · origem=Ronald (tmux)

**B7 — isolamento:** oito adições de produto frente ao x_4, usando `ExceptionGroup` para preservar todas as exceções e seus tracebacks. Python 3.13 consta em `app/Dockerfile:1`. Inserir a captura exclusivamente em `app/folha/management/commands/lavrar_retrato_folha.py:106-112`, e lançar o grupo antes do retorno em `:138`. Sem oito linhas livres, SALDO.

**Seis defeitos plantados**, com quedas previstas por leitura:

1. Inverter `.values_list(...).annotate(...)` para `.annotate(...).values_list(...)` na agregação proposta. V10 perde a constância de linhas. `app/folha/tests/test_gestao_volta1.py:301-316`.
2. Trocar a extração do visto pelo identificador da pessoa pela extração da maior hora de qualquer pessoa. O teste novo A/B perde a detecção de A desatualizada. `app/folha/retrato_folha.py:1670-1681`.
3. Remover `| Q(processado_em__gte=corte)`. Teste de evento antigo confirmado tarde. `app/folha/management/commands/lavrar_retrato_folha.py:54`, `app/folha/tests/test_retrato_por_fato.py:194-197`.
4. Remover `and not depois[cid][1]`. Teste de conta vencida durante montagem. `app/folha/management/commands/lavrar_retrato_folha.py:120`, `app/folha/tests/test_retrato_por_fato.py:175-178`.
5. Remover `and depois[cid][0] == leitura[cid][0]`. Teste de fato confirmado durante a montagem. `app/folha/management/commands/lavrar_retrato_folha.py:121`, `app/folha/tests/test_retrato_por_fato.py:200-205`.
6. Trocar `sorted(candidatos)[:150]` por `sorted(candidatos)`. Teste do teto. `app/folha/management/commands/lavrar_retrato_folha.py:104`, `app/folha/tests/test_retrato_por_fato.py:239-241`.

Execução dos mutantes e numstat Git [nao verificado]. O comando Git retornou ausência de repositório.

## 30/12 23:00 · sessao 371dff9942a3 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: censo curto da fatia 1 | onde: x_1_aval.txt:10 [nao verificado]
- Os valores explícitos do cartão, bordas, seta, círculo, nome e empresa conferem integralmente (x_2_lista_antiga.html:30-37).
- Obs. 1. Anexos ausentes como arquivos locais, conferidos pelo texto fornecido. Registro da LETRA-DA-CASA e da PILULA na cópia [nao verificado].
- Obs. 2. Contraste mínimo, tamanho mínimo de letra e área mínima de toque como regras da casa [nao verificado]. O cinza sobre branco tem contraste de 2,56:1 (x_2_lista_antiga.html:30-37).
- Obs. 3. Os cortes que exigem classes da casa tratam de outras telas. Aqui os valores escritos estão autorizados (app/docs/CORTES.md:3798,3920,3952; x_1_aval.txt:29).
- Obs. 4. Posto e mensagem em 12 px, cor #374151 e hora #94a3b8 são novidades. Vale o aval. O antigo trazia telefone e pilhas flexíveis (x_2_lista_antiga.html:39-52; x_1_aval.txt:17-19).
- Obs. 5. O antigo dizia «mais antigo» seguido da data. Valem os novos textos de espera, mantendo 10 px e #94a3b8 (x_2_lista_antiga.html:53; x_1_aval.txt:17,24).
- Obs. 6. O arranjo até 600 px, recuo reduzido e foco são novidades autorizadas. Preservar Tab, Enter e contorno (app/templates/chamados/partials/_lista_resumo.html:32-40; x_1_aval.txt:18,22).
- Obs. 7. Abrir fio confere com o nome antigo: 11 px, borda #bfdbfe, fundo #eff6ff, texto #0078d4, canto 6 px, folga 2 × 10 px. Família herdada e peso 600 vêm da LETRA-DA-CASA (x_2_lista_antiga.html:54-55; x_5_letra_da_casa.txt:3).
- Obs. 8. Pílulas por remissão: 10 px, folga 1 × 8 px, canto 999 px. Fundo/texto: Validar #dcfce7/#166534; Decidir #ede9fe/#6d28d9; Cobrar #fef3c7/#92400e; Registro #f1f5f9/#64748b; urgente #fee2e2/#991b1b (x_2_lista_antiga.html:45-50).
  Proposta #dbeafe/#1e3a8a, borda #93c5fd. O antigo usa peso 700 na proposta e 600 nas demais. A PILULA ainda deve observar 600 no rótulo e 700 no número (x_5_letra_da_casa.txt:3).
- Obs. 9. Chamados abertos: folga 5/10/5/44 px, intervalo 8 px, letra 12 px, mínimos de 52/60/210 px. O construtor decide quanto reduzir o recuo no celular (x_2_lista_antiga.html:58-69; x_1_aval.txt:18).
  Frases a conservar: «resposta chegou, aprovar ou rejeitar», «aguardando o colaborador», «exige julgamento humano», «nada a fazer», com o rótulo do juiz atual (x_2_lista_antiga.html:70-73).
- Obs. 10. O novo Pronto exige sobreposição das fotos e teste dos valores do cartão. O selo deve cobrir as duas cascas (x_1_aval.txt:30; .claude/skills/front-ui/SKILL.md:16). Disponibilidade da foto histórica [nao verificado].

## 30/12 22:58 · sessao 5e34e6908f89 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 1 | proximo: restaurar o frescor agrupado e testar a correspondencia por pessoa | onde: app/folha/retrato_folha.py:1670

## 1. Mesma classe?

**Sim, quanto à espera e à recuperação. Não, quanto ao frescor.**

| Classe | Laudo anterior x_2 | Laudo novo x_1 |
|---|---|---|
| B4 — Espera | “pode conservar `derivado_em=None` indefinidamente” | “pode esperar indefinidamente” |
| B6 — Descoberta | “Reconhecer o aviso desse ato” | “o lavrador ignora essa fonte” |
| B7 — Recuperação | “Falta a recuperação no minuto seguinte” | “próxima tentativa para outro múltiplo de cinco” |
| Frescor | “Conforme à comparação pedida” | “O quarto bloqueio é a regressão dos dois testes de frescor” | [nao verificado]

Os três primeiros encontram correspondência em `app/folha/management/commands/lavrar_retrato_folha.py:43-98` e `app/chamados/management/commands/consumir_eventos_celula.py:40-42`. A regressão de custo do frescor está em `app/folha/retrato_folha.py:1670-1673`.

O disparo do laço por classe procede. A decisão cabe ao laço dentro do teto. `CLAUDE.md:223-233`.

## 2. Impacto e julgamento pelo PRINCÍPIO

### A manhã fecha a espera da foto?

**Sim, quando a lavra matinal termina com sucesso.**

A manhã chama `montar_linhas` sem recorte de colaboradores e substitui integralmente `linhas` e `lavrado_em`. A guarda de `derivado_em` pertence à rodada por fato. `app/folha/management/commands/lavrar_retrato_folha.py:64,96-98,171-188`.

Isso encerra a espera da foto. A recuperação da conta gravada continua dependendo do escritor do fechamento. `app/ponto/services/fechamento.py:2199-2250`.

### B4 — SALDO

- **Impacto conhecido.** O código documenta quatro fechamentos entre 609, na sombra de 18/10, pertencentes a desligados fora do universo da derivação. Quantidade atual [nao verificado]. `app/ponto/services/fechamento.py:2239-2245`.
- **O que a pessoa vê.** A linha anterior permanece até a manhã. Na manhã, a classificação volta a considerar inclusive os desligados com fechamento gravado e sua saída pelo módulo de rescisão. `app/folha/export.py:865-868,1051-1066`.
- **Decisão.** A espera pela conta está expressamente autorizada no segundo aval. O problema de ciclo de vida desse fechamento já está identificado como dívida de outra família. `app/ponto/services/fechamento.py:2246-2250`.

A frase decisiva é **“Achado fora do marco segue o ESMERIL.”** `CLAUDE.md:172`.

### B6 — SALDO

- **Impacto.** Uma decisão de HE cuja relavra falhou pode deixar a linha esperando a manhã. Número de ocorrências [nao verificado]. `app/ponto/services/fechamento.py:2424-2431`.
- **O que a pessoa vê.** Pode continuar em HE sem decisão na foto, inclusive com aviso de frescor apagado caso o fechamento conserve seu carimbo anterior. `app/folha/retrato_folha.py:1677-1691`.
- **A manhã.** A classificação consulta o estado das decisões de HE, além do retrato de pendências publicado. Ela pode corrigir a retenção ao remontar a foto inteira. A recuperação de uma conta cuja relavra falhou continua [nao verificado]. `app/folha/export.py:1204-1222`.

O aviso de HE é uma testemunha existente nos atos da Resolver. Portanto, B6 tem registro do ato quando sua emissão é bem-sucedida. A autorização aplicável é a espera pela conta. `app/chamados/services/resolver_he.py:166-168`, `app/chamados/services/lista_resolver_lavrada.py:328-339,367-384`.

A frase decisiva é **“Satisfeitos os demais portoes, a obra pousa com a lista do que falta.”** `CLAUDE.md:174`.

### B7a — Próxima tentativa em cinco minutos — SALDO

Uma falha às 09:25 deixa a próxima tentativa ordinária para 09:30, desde que o consumidor consiga executar. O aval estabelece 15 minutos. O teste atual confirma deliberadamente a borda de cinco minutos. `app/chamados/management/commands/consumir_eventos_celula.py:40-42`, `app/folha/tests/test_retrato_por_fato.py:223-229`.

Tempo efetivo de recuperação e quantidade de falhas [nao verificado].

A frase decisiva é **“Bloqueiam [...] a entrega obrigatoria ou o PRONTO da fatia nao cumpridos.”** A cadência de cinco minutos, isoladamente, respeita o prazo escrito. `CLAUDE.md:167-168`.

### B7b — Uma foto impede todas as seguintes — SALDO prioritário

O problema é mais abrangente. Uma exceção na montagem interrompe o laço inteiro. A ordenação das fotos é estável por ano, mês e empresa, então uma exceção determinística pode impedir as mesmas fotos seguintes em todas as rodadas. `app/folha/models.py:473`, `app/folha/management/commands/lavrar_retrato_folha.py:107-112`.

Até 150 pares pessoa/foto concorrem por rodada. Quantidade efetivamente prejudicada e existência de uma falha determinística em produção [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:104-106`.

Há também uma recuperação prematura do alarme possível quando o consumidor termina bem no minuto intermediário. `bin/cron_run.sh:27-35`.

A classificação como saldo vale para a evidência disponível. Uma reprodução pela porta de produção demonstrando que outras fotos ultrapassam o prazo obrigatório mudaria a decisão para bloqueio. `CLAUDE.md:167-171`.

### Dinheiro

Os três casos mantêm o problema na lista, nos contadores e no PDF do retrato. O TXT e seu PDF de validação continuam lendo a classificação canônica dos fechamentos. `app/folha/views.py:271,314`, `app/folha/validacao_pdf.py:65-67`, `app/folha/views_retrato.py:424-440`.

O aval informa impacto geral de 603 colaboradores e zero minutos de dinheiro. A estratificação desse número entre B4, B6 e B7 permanece [nao verificado].

## 3. Frescor — BLOQUEIA

Os dois testes caíram na pista conforme o anexo fornecido `x_5_provas.txt:4-5`. O código da cópia confirma a causa, materializando uma linha por fechamento. `app/folha/retrato_folha.py:1670-1673`.

A expressão que precisa ser preservada é, para cada pessoa, fechamento atual posterior à manhã **e** posterior ao seu próprio fechamento visto. `app/folha/retrato_folha.py:1680-1681`.

### Diff exato proposto

`app/folha/retrato_folha.py:1645-1681`

```diff
@@ -1645,5 +1645,4 @@
-    from collections import defaultdict
-    from django.db.models import JSONField, Q
+    from django.db.models import DateTimeField, Func, JSONField, Max, Q, TextField, Value
     from django.db.models.expressions import RawSQL
+    from django.db.models.functions import Cast, Coalesce
     from django.utils import timezone
-    from django.utils.dateparse import parse_datetime
@@ -1670,12 +1669,14 @@
-    _fechamentos = defaultdict(dict)
-    for _eid, _m, _an, _cid, _hora in FechamentoMensal.objects.filter(_filtro_fechamentos).order_by().values_list(
-            'colaborador__empresa_id', 'mes', 'ano', 'colaborador_id', 'atualizado_em'):
-        _fechamentos[_eid, _m, _an][_cid] = _hora
+    _pendentes = Q(pk__isnull=True)
+    for (_eid, _m, _an), (_lav, _vistos) in _lavras.items():
+        _visto = Func(Value(_vistos, output_field=JSONField()), Cast('colaborador_id', TextField()),
+                      function='jsonb_extract_path_text', output_field=TextField())
+        _pendentes |= Q(colaborador__empresa_id=_eid, mes=_m, ano=_an, atualizado_em__gt=_lav) & Q(
+            atualizado_em__gt=Coalesce(Cast(_visto, DateTimeField()), Value(_lav)))
+    _fechamentos = {(_eid, _m, _an): (_novo, _atrasado) for _eid, _m, _an, _novo, _atrasado in
+                    FechamentoMensal.objects.filter(_filtro_fechamentos).order_by()
+                    .values_list('colaborador__empresa_id', 'mes', 'ano').annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes))}
     _out = []
     for _eid, _comps in _universo:
         for _m, _an in _comps:
-            _lav, _vistos = _lavras.get((_eid, _m, _an), (None, {}))
-            _fechos = _fechamentos[_eid, _m, _an]
-            _novo = max(_fechos.values(), default=None)
-            _atrasado = max((_hora for _cid, _hora in _fechos.items() if _lav and _hora > _lav and
-                             _hora > (parse_datetime(_vistos[str(_cid)]) if _vistos.get(str(_cid)) else _lav)), default=None)
+            _lav, _ = _lavras.get((_eid, _m, _an), (None, {}))
+            _novo, _atrasado = _fechamentos.get((_eid, _m, _an), (None, None))
```

### Compatibilidade e precisão

O repositório declara Django **5.2.14**, que admite expressões e `Q` no `filter=` dos agregados. A própria casa já usa `Max` com `filter=Q(...)`. `app/requirements.txt:13`, `app/escala/services/furos_diarios.py:187-188`.

A compilação da expressão específica proposta e sua execução no PostgreSQL permanecem [nao verificado].

| Propriedade | Constatação |
|---|---|
| Tipo do visto | String ISO 8601 no JSON, ou nulo. `app/folha/management/commands/lavrar_retrato_folha.py:62-63` |
| Tipo da foto | `JSONField`. `app/folha/models.py:455` |
| Tipo do fechamento | `DateTimeField(auto_now=True)`. `app/ponto/models.py:484` |
| Fuso | UTC, `+00:00`, na conexão padrão com `USE_TZ=True`. A apresentação usa São Paulo. `app/config/settings/base.py:95-97` |
| Fração de segundo | `isoformat()` conserva seis casas quando há microssegundos e omite a fração quando zero. `app/folha/management/commands/lavrar_retrato_folha.py:63` |
| Ida e volta | O texto com offset, convertido para timestamp com fuso, conserva a precisão de microssegundos. Execução no banco [nao verificado]. |

O `Coalesce` cobre tanto o visto ausente quanto o JSON nulo. O primeiro predicado conserva a exigência de fechamento posterior à manhã. O agregado `_x` conserva o fechamento mais novo e `_y` identifica o mais novo dentre os desatualizados. `app/folha/retrato_folha.py:1677-1691`.

### O que os testes realmente procuram [nao verificado]

- **A2-R9** procura literalmente `MAX("ponto_fechamentomensal"."atualizado_em")`. A consulta proposta recupera essa expressão. O teste conta consultas que contêm o texto, com limite de uma. `app/folha/tests/test_gestao_folha.py:1146-1148,1195-1206`.
- **V10** conta chamadas ao banco e soma `cursor.rowcount` dos comandos iniciados por `SELECT`. A inserção dos 299 fechamentos já pertence a um grupo existente. O agrupamento conserva a cardinalidade devolvida. `app/folha/tests/test_gestao_volta1.py:301-316`.

Passagem dos dois testes após a troca [nao verificado]. [nao verificado]

## 4. Teste da colisão entre pessoas [nao verificado]

Substituição de **12 linhas por 12 linhas**. Conserva a prova de igualdade do carimbo visto e acrescenta a colisão pedida, usando microssegundos diferentes de zero.

`app/folha/tests/test_frescor_do_retrato.py:164-175`

```diff
-    @freeze_time(AGORA)
+    @freeze_time(AGORA.replace(minute=25, microsecond=123456))
     def test_refeita_em_nao_substitui_o_fechamento_visto(self):
-        self._fechamento(11, 2026, FECHOU)
-        r = self._retrato(11, 2026, ANTES_DO_FECHO)
-        r.linhas = [{'colab': self.colab.pk, 'refeita_em': AGORA.isoformat(),
-                     'visto': {'eventos': 1, 'fechamento': ANTES_DO_FECHO.isoformat()}}]
-        r.save(update_fields=['linhas'])
-        self.assertEqual('desatualizado', self._linha(11, 2026)['rotulo'])
-        r.linhas[0]['visto']['fechamento'] = FECHOU.isoformat()
-        r.save(update_fields=['linhas'])
+        outra = self.emp.colaboradores.create(nome='FR B', cpf='[cpf]')
+        b = outra.fechamentos.create(mes=11, ano=2026).atualizado_em
+        f = self._fechamento(11, 2026, b.replace(minute=20))
+        self.emp.retratos_folha.create(mes=11, ano=2026, lavrado_em=ANTES_DO_FECHO, linhas=[
+            {'colab': cid, 'refeita_em': b.isoformat(), 'visto': {'fechamento': visto.isoformat()}}
+            for cid, visto in ((self.colab.pk, b.replace(minute=20)), (outra.pk, b))])
         self.assertEqual('atualizado', self._linha(11, 2026)['rotulo'])
+        self.colab.fechamentos.filter(pk=f.pk).update(atualizado_em=b)
+        self.assertEqual('desatualizado', self._linha(11, 2026)['rotulo'])
```

Os acessores usados estão declarados em `app/colaboradores/models.py:323`, `app/ponto/models.py:410-412` e `app/folha/models.py:449`.

Sai a montagem do cenário com uma única pessoa e a correção manual do JSON após a primeira asserção. Entra a alteração real do carimbo de A depois que A e B já estão atualizadas.

| Momento | A visto | A atual | B visto e atual | Resultado |
|---|---|---|---|---|
| Inicial | 09:20 | 09:20 | 09:25 | Atualizado |
| Após recalcular A | 09:20 | 09:25 | 09:25 | Desatualizado |

A segunda asserção derruba os dois `__in` independentes. A primeira derruba a perda de precisão na conversão do visto. Execução [nao verificado].

## 5. Isolamento de uma montagem defeituosa

**Não coube — SALDO.**

A menor alteração que conserva todas as exceções pode usar `ExceptionGroup`, disponível na versão Python 3.13 da imagem. `app/Dockerfile:1`.

A alteração teria este formato em `app/folha/management/commands/lavrar_retrato_folha.py:107-138`:

- Inicializar `falhas = []`.
- Envolver as duas linhas da montagem em `try`.
- Capturar `Exception`, acrescentar a exceção à lista e continuar.
- Após o laço, levantar `ExceptionGroup` se a lista contiver falhas.

**Sete adições líquidas**, ou oito identificando também a foto com `exc.add_note(...)`. A captura preservaria as exceções para apresentação no término do comando. Execução [nao verificado].

## 6. Escopo definitivo da última volta

**REDUZIR O ESCOPO da última volta ao frescor e sua testemunha de teste.** A lei permite essa decisão dentro do teto. `CLAUDE.md:231-233,277-282`. [nao verificado]

### Conta de linhas

Considerando o diff fornecido em x_4 contra a base indicada:

| Alteração de produto | Variação das adições |
|---|---:|
| Importações | −1 |
| Predicado e consulta agrupada | +5 |
| Recuperação da linha de consulta idêntica à base | −1 |
| Leitura do resultado agrupado | −3 |
| **Total** | **0** |

`app/folha/retrato_folha.py:1645-1681`.

| Categoria | Antes | Depois previsto | Teto |
|---|---:|---:|---:|
| Produto | 160 | 160 | 160 |
| Teste | 260 | 260 | 260 | [nao verificado]
| Margem | 0 | 0 | 0 |

A conta foi feita pelo patch fornecido. A cópia está sem repositório Git. A confirmação por `git diff --numstat 07dd177e2a` permanece [nao verificado].

### Saldos para registro

- **B4:** fechamento vencido de desligado fora do universo da derivação aguarda o tratamento do ciclo de vida do registro. A foto é reconstruída integralmente pela manhã. `app/ponto/services/fechamento.py:2239-2250`, `app/folha/management/commands/lavrar_retrato_folha.py:171-188`.
- **B6:** decisão de HE com relavra malsucedida permanece sujeita à espera pela conta. Medir ocorrências e avaliar incorporação do aviso persistente à descoberta, respeitando essa espera. `app/chamados/services/resolver_he.py:166-168`, `app/ponto/services/fechamento.py:2424-2431`.
- **B7a:** recuperação no próximo múltiplo de cinco minutos. Medir atraso efetivo e encerramento prematuro do alarme. `app/chamados/management/commands/consumir_eventos_celula.py:40-42`, `bin/cron_run.sh:27-35`.
- **B7b:** isolar falhas por foto, tentar as seguintes e devolver erro ao final. A alteração excede o teto. `app/folha/management/commands/lavrar_retrato_folha.py:107-112,138`.

Permanecem também os itens da fila anterior relativos à perda da hora por remoção, renomeação com mudança de posição, limpeza dos eventos, janela concorrente final e custo real da montagem. `app/folha/management/commands/lavrar_retrato_folha.py:117-133`, `app/folha/views_retrato.py:215-218`, `app/chamados/reconciliador.py:1740`. Ocorrências reais [nao verificado].

## 7. Seis defeitos a plantar

Aplicar individualmente sobre o resultado proposto. Captura prevista por leitura. Execução [nao verificado].

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/folha/retrato_folha.py:1670-1673` — `.annotate(_x=Max('atualizado_em'), _y=Max(...))` | Restaurar a consulta individual por fechamento da cópia atual | `test_A2_R9_sql_e_tempo_por_estado`, `test_V10_custo_clique` |
| 2 | `app/folha/retrato_folha.py:1670-1681` — `Cast('colaborador_id', TextField())` | Substituir a comparação individual pela exclusão mediante dois `__in` independentes de IDs e instantes vistos | `test_refeita_em_nao_substitui_o_fechamento_visto`, segunda asserção |
| 3 | `app/folha/retrato_folha.py:1680-1681` — `atualizado_em__gt=Coalesce(...)` | Trocar `__gt` por `__gte` | `test_refeita_em_nao_substitui_o_fechamento_visto`, primeira asserção |
| 4 | `app/folha/retrato_folha.py:1681` — `Coalesce(Cast(_visto, DateTimeField()), Value(_lav))` | Trocar por `Cast(_visto, DateTimeField())` | `test_MORDE_o_MESMO_fechamento_com_DOIS_carimbos_da_DOIS_rotulos` |
| 5 | `app/folha/retrato_folha.py:1681` — `Cast(_visto, DateTimeField())` | Trocar por `Func(Value('second'), Cast(_visto, DateTimeField()), function='date_trunc', output_field=DateTimeField())` | `test_refeita_em_nao_substitui_o_fechamento_visto`, primeira asserção |
| 6 | `app/folha/management/commands/lavrar_retrato_folha.py:54` — `Q(processado_em__gte=corte)` | Suprimir esse ramo do predicado | `test_evento_na_fila_morto_e_antigo_processado_tarde` |

As testemunhas estão em `app/folha/tests/test_gestao_folha.py:1195-1206`, `app/folha/tests/test_gestao_volta1.py:301-316`, `app/folha/tests/test_frescor_do_retrato.py:95-109,164-175` e `app/folha/tests/test_retrato_por_fato.py:194-197`.

**Decisão final:** a última volta cabe por substituição e resolve a única regressão demonstrada na pista. O pouso continua condicionado à suíte verde e aos demais portões obrigatórios. `CLAUDE.md:175-179`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:58 · sessao 31dcab495488 · - · - · origem=Ronald (tmux)

RESUMO: mesma classe sim | seguram 3 | continuar última volta | proximo: corrigir composição e pendência | onde: app/ponto/calculador/pausa_janela.py:88

### 1. Comparação dos laudos

- **B1, mesma classe.** x_2 dizia “parte fechada perdida”; x_1 diz “recomposição pode ressuscitar pares degenerados”. A volta 1 recuperou o trabalho fechado, mas introduziu uma regressão na sua valorização. `pausa_janela.py:86-88`
- **B2, preexistente.** O recorte defeituoso já estava no patch x_3, em `_medir`. `pausa_janela.py:23-25`
- **B3, preexistente.** A exigência de confirmação da ata e o silêncio quando ela falha já estavam no patch x_3. `pausa_janela.py:76-81`

### 2. Prova dos três bloqueios

**B1 — Parte fechada do bloco aberto.**

- E08, S10, E11, S11:00:30, E12, S15, E16. A fatia 2 conserva 120 + 180 = **300 min**; descarta os 30 segundos pelo limite de 60 segundos e mantém E16 aberto. `dia_e_pares.py:49-59`; `turnos.py:124-137`; `detectar_par_relampago.py:13`
- A fatia 3 encontra S15 pelo `max`, recompõe 420 minutos e desconta 60 + 59,5. Resultado **300,5 min**. `pausa_janela.py:86-88,106`
- Há caminho pelo pareador: uma escala plantão com marcos 08–19 e intervalo 11:30–14:30 permite absorver as seis marcas internas pela tolerância de 90 minutos. `dia_e_pares.py:32`; `turnos.py:1420-1437,1558`
- Correto: **300 min e pendência de aberto**, conforme recomposição da parte fechada e L-088. `app/docs/CORTES.md:1044`; `app/docs/LEIS.md:122`
- **Segura.** Regressão introduzida pela volta 1. `CLAUDE.md:167`

**B2 — Pausas sobrepostas.**

- O juiz pode publicar 10–13 como `Xi` e 11–12 como `X`. O pareador carimba ambos e `_pares_marcados` aceita os dois pares. `turnos.py:1881-1938,1962-1965,1357-1366,808-880`
- No total 08–17, a pausa maior prevalece: 540 − 180 = **360 min**. No recorte 11:15–17, ambas começam às 11:15; a menor termina primeiro, fazendo o segmentador ignorar a maior. `pausa_janela.py:23`; `periodo.py:295-304`
- Hoje: trabalho **360**, base **300**, fora da entrada **120**. Soma indevida de 420. Correto: **360 = 240 + 120**, pela exclusão do descanso e pela L-097. `app/docs/LEIS.md:82,117`; `pausa_janela.py:106-108`
- A porta aceita essa configuração de lâmpadas e marcas. A produção da ata exata pelo escritor [nao verificado]. `juiz_batida.py:109-123`; `turnos.py:1824-1838`
- **Segura por dúvida.** A ausência de produtor não foi demonstrada. `CLAUDE.md:169-171`

**B3 — Ata vazia.**

- Com `ata={}`, o juiz responde desalinhado, sem papéis. O pareador exige lâmpadas para registrar essa recusa e passa adiante. `juiz_batida.py:294-302`; `turnos.py:1745-1752`
- Para E08–S12:01, duração cadastrada 60 e DNA de intervalo livre, `_ata_fecha` é falsa, `duracao=0`. Saem **241 min sem pendência da pausa**. `pausa_janela.py:27-34,71-81,92`
- Há produtor equivalente: a geração cria célula sem ata, o campo aceita NULL e o juiz o normaliza para `{}`. `app/ponto/portas/celula.py:1691-1694`; `app/escala/models.py:2061`; `juiz_batida.py:237`
- Correto provisório: **241 min com pendência**. Confirmado o fechamento, **181 min**, pela L-032, CLT art. 71 e corte de jornada acima de quatro horas. `app/docs/LEIS.md:82,122`; `app/docs/CORTES.md:983`
- **Segura.** Incerteza alcançável pela porta de leitura e omitida no resultado. `CLAUDE.md:167-171`

### 3. Direção dos consertos e teto

- **B1:** recompor pelos pares fechados válidos, valorizando pausas abaixo do piso entre segmentos válidos. Substituir `86-88` e `106-108`; fundir imports `10-11`. Reaproveitar o caso `24` em `test_o280_bateria_da_lei.py:6668`, preservando os 240 min originais.
- **B2:** unir pausas sobrepostas antes de recortar em `pausa_janela.py:23`. Recuperar linhas das separações em branco `18-19,35-36`. Acrescentar variante à tabela existente, fundindo as assertivas de envelope e base `test_o280_bateria_da_lei.py:6714-6715`.
- **B3:** publicar pendência quando a falta de confirmação impedir o desconto, em `pausa_janela.py:78-81`. Reutilizar a parametrização do caso 28 e seu construtor de célula em `test_o280_bateria_da_lei.py:6673,6699`. O valor provisório permanece 241.
- Cabimento efetivo em 150/140 e preservação dos demais resultados [nao verificado].

### 4. Decisão

**Continuar com a última volta.** Os três ajustes têm direção localizada e ainda há uma volta autorizada. O motor novo é exercitado pela comparação e pela bateria. O aval exige devolver ao Ronald se ultrapassar o teto ou permanecer bloqueado após essa volta. `app/docs/CORTES.md:3877-3878,3884`; `diff_calculador.py:75-77`

**Pergunta 1.** E/S fechadas bastam para descontar a duração quando existe célula com ata vazia? [nao verificado]. Recomendo conservar o valor factual com pendência até confirmação, conforme L-088. `app/docs/LEIS.md:122`

PERGUNTAS DE LEI: 1

## 30/12 22:51 · sessao 5e44fdcd3c33 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: restaurar MAX agrupado, tratar esperas e recuperar montagem | onde: app/folha/retrato_folha.py:1670

**Ainda não aprovo a entrega.** Os anexos x_4, x_5 e x_6 foram lidos pelo texto fornecido. Os arquivos correspondentes estão ausentes da cópia. Suíte, mutantes e produção [nao verificado]. [nao verificado]

## 1. Os sete bloqueios anteriores

| Bloqueio | Estado | Caso |
|---|---|---|
| B1 — Evento antigo confirmado tarde | Fechado | A consulta passou a considerar `processado_em__gte=corte`. `app/folha/management/commands/lavrar_retrato_folha.py:54` |
| B2 — Colisão da contagem | Fechado | A impressão considera PK e instante de processamento. Substituir um evento por outro altera a impressão. `app/folha/management/commands/lavrar_retrato_folha.py:61-63` |
| B3 — Transferência | Fechado no caso anterior | A diferença entre o universo gravado e o atual gera candidatura mesmo com fechamento antigo. `app/folha/management/commands/lavrar_retrato_folha.py:95` |
| B4 — Espera permanente | Aberto | Fechamento com `derivado_em=None` de desligado fora do universo da derivação pode esperar indefinidamente. `app/folha/management/commands/lavrar_retrato_folha.py:64`, `app/ponto/services/fechamento.py:2239-2250` |
| B5 — Conta vencida durante montagem | Fechado no caso anterior | A segunda leitura descarta individualmente a conta invalidada. Resta a janela concorrente examinada no item 3. `app/folha/management/commands/lavrar_retrato_folha.py:117-125` |
| B6 — HE decidida com relavra mal-sucedida | Aberto | Existe aviso gravado do ato, mas o lavrador ignora essa fonte. `app/chamados/services/resolver_he.py:166-168`, `app/folha/management/commands/lavrar_retrato_folha.py:43-66` |
| B7 — Recuperação no minuto seguinte | Aberto | Uma exceção continua deixando a próxima tentativa para outro múltiplo de cinco. `app/chamados/management/commands/consumir_eventos_celula.py:40-42` |

O quarto bloqueio é a regressão dos dois testes de frescor registrada em x_6. [nao verificado]

### Conserto de B4

A espera deve continuar enquanto a conta estiver vencida. Falta identificar quem ficou fora do alcance do recalculador e registrar essa causa.

Em `lavrar_retrato_folha.py:74`, importar `universo_da_competencia`. Depois da primeira leitura, em `:85`, acrescentar:

```python
        vencidos = {cid for cid, f in fechos.items() if f.derivado_em is None}
        if vencidos:
            fora = vencidos - set(universo_da_competencia(foto.mes, foto.ano, foto.empresa_id)
                                  .filter(pk__in=vencidos).values_list('pk', flat=True))
            if fora:
                logger.warning('Retrato %s: contas fora da derivacao: %s', foto.pk, sorted(fora))
```

`logger` deve ser o logger do módulo. O predicado já existe em `app/ponto/services/fechamento.py:511-572`. A saída definitiva dessas contas depende do ciclo de vida do fechamento existente [nao verificado].

### Conserto de B6

Em `lavrar_retrato_folha.py:43-66`, incorporar os avisos de HE à mesma impressão, usando identificadores negativos para distinguir os avisos dos eventos:

```python
    from chamados.models import AvisoResolver

    for cid, pk, criado in AvisoResolver.objects.filter(
            tipo_ato=AvisoResolver.TipoAto.DECIDIR_HE, criado_em__gte=corte,
            colaborador_id__in=pessoas, dia__range=janela_fechamento(foto.mes, foto.ano, foto.empresa)
    ).order_by('pk').values_list('colaborador_id', 'pk', 'criado_em'):
        f = fechos.get(cid)
        eventos[cid].append((-pk, criado, criado, f is not None and
                            (f.derivado_em is None or f.derivado_em < criado)))
```

Inserir antes de `leitura = {}`. A segunda leitura passará pela mesma fonte. Uma decisão confirmada pela lista Resolver pode continuar esperando a conta da Folha. `app/chamados/models.py:5746,5784-5790`, `app/ponto/portas/he.py:235-259`, `app/ponto/services/fechamento.py:2424-2435`.

### Conserto de B7

Reutilizar o alarme persistente já criado pelo envelope do cron. Em `consumir_eventos_celula.py:40-42`:

```python
        from core.services.crons_quebrados import _vivas
        agora = timezone.now()
        if timezone.localtime(agora).minute % 5 == 0 or _vivas('consumir_eventos_celula', '-').exists():
            self.stdout.write(refazer_por_fato(agora=agora))
```

A Pauta viva já identifica a quebra e é encerrada após recuperação. `app/core/services/crons_quebrados.py:51-83`, `bin/cron_run.sh:27-35`.

Para uma montagem defeituosa permitir o avanço das outras fotos, envolver `lavrar_retrato_folha.py:111-112` em `try/except Exception`, registrar a exceção, acumular a falha e continuar. Antes do retorno em `:138`, levantar `CommandError` se houve falha, preservando o alarme e o retry. A acomodação conjunta desses consertos no teto permanece [nao verificado].

## 2. Frescor — quarto bloqueio

**Derrubo o filtro com dois `__in` independentes.** Ele forma um produto cartesiano entre pessoas e instantes vistos.

| Caso | Resultado correto |
|---|---|
| A viu 09:20, B viu 09:25. A é recalculada às 09:25 | A está desatualizada. O filtro proposto a excluiria indevidamente. |
| A e B têm o mesmo microssegundo, ambas efetivamente vistas | Ambas estão atualizadas. |
| Fechamento visto nulo | Comparar com `lavrado_em`. |
| Pessoa saiu da foto, mas ainda possui fechamento | Sem visto individual, vale a comparação com a manhã. |
| Foto nunca lavrada | Conservar `nunca lavrado`. |
| Muitas pessoas vistas | Evitar listas independentes e milhares de condições SQL por pessoa. |

Esses resultados decorrem da comparação individual atual em `app/folha/retrato_folha.py:1677-1691`. O carimbo do fechamento é `auto_now`, sem unicidade entre pessoas. `app/ponto/models.py:484-490`.

### Troca exata proposta

Em `app/folha/retrato_folha.py:1645-1649`:

```python
    from json import dumps
    from django.db.models import BooleanField, JSONField, Max, Q
    from django.db.models.expressions import RawSQL
    from django.utils import timezone
```

Substituir `:1670-1673` por:

```python
    _pendentes = Q(pk__isnull=True)
    for (_eid, _m, _an), (_lav, _vistos) in _lavras.items():
        _pendentes |= Q(colaborador__empresa_id=_eid, mes=_m, ano=_an, atualizado_em__gt=_lav) & Q(
            RawSQL('"ponto_fechamentomensal"."atualizado_em" > COALESCE((%s::jsonb ->> '
                   '"ponto_fechamentomensal"."colaborador_id"::text)::timestamptz, %s)',
                   (dumps(_vistos), _lav), output_field=BooleanField()))
    _fechamentos = {(_eid, _m, _an): (_novo, _atrasado) for _eid, _m, _an, _novo, _atrasado in
                    FechamentoMensal.objects.filter(_filtro_fechamentos).order_by()
                    .values_list('colaborador__empresa_id', 'mes', 'ano').annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes))}
```

Substituir `:1677-1681` por:

```python
            _lav, _ = _lavras.get((_eid, _m, _an), (None, {}))
            _novo, _atrasado = _fechamentos.get((_eid, _m, _an), (None, None))
```

O JSON permite consultar o instante pela própria pessoa. O `COALESCE` resolve ausência e nulo. A comparação estrita preserva inclusive a semântica atual quando o carimbo corrente é anterior ao visto.

A troca ocupa uma linha física adicional, mas recupera uma linha idêntica à base de x_1 na consulta de fechamentos. Assim, a previsão é conservar o teto de **160 adições**. Diff e execução [nao verificado].

**Os dois testes de x_6 devem voltar a passar sem alteração:** [nao verificado]

- A2-R9 identifica a consulta pela presença de `MAX(atualizado_em)` e conta consultas, ainda que contenham duas agregações. `app/folha/tests/test_gestao_folha.py:1146-1148,1195-1206`.
- V10 mede quantidade de consultas e linhas devolvidas. Acrescentar 299 fechamentos a um grupo existente conserva a quantidade de linhas do resultado agrupado. `app/folha/tests/test_gestao_volta1.py:301-316`.

Passagem efetiva e custo do SQL [nao verificado].

## 3. Concorrência

| Situação | Resultado por leitura |
|---|---|
| Manhã grava antes da segunda leitura | A rodada por fato descarta sua montagem pelo carimbo diferente. `lavrar_retrato_folha.py:114-116` |
| Manhã grava depois da rodada por fato | A manhã substitui o JSON inteiro. Fatos posteriores ao início da manhã voltam a concorrer na próxima rodada. `lavrar_retrato_folha.py:48-64,158-188` |
| Dois consumidores simultâneos | A trava consultiva permite uma execução por schema. O segundo retorna. `consumir_eventos_celula.py:20-25`, `app/chamados/reconciliador.py:1548-1576` |
| Fechamento salvo após a segunda leitura | Uma linha provisoriamente velha pode ser gravada. O próximo confronto detecta o carimbo novo. `lavrar_retrato_folha.py:94,117-133` |
| Pessoa sai durante montagem | A correspondência entre montagem e universo relido impede gravar resultado incompatível. `lavrar_retrato_folha.py:120-125` |
| Pessoa volta depois da remoção | A ausência de linha volta a torná-la candidata. `lavrar_retrato_folha.py:90-95` |

Os caminhos do lavrador nesta tabela são `app/folha/management/commands/lavrar_retrato_folha.py`.

A foto fica trancada pelo `select_for_update()` na gravação por fato. A manhã usa `update_or_create()` para substituir a foto completa. `app/folha/management/commands/lavrar_retrato_folha.py:113-133,186-188`.

A gravação por fato parte das linhas relidas da foto trancada. Uma atualização de outra pessoa feita anteriormente é preservada. `app/folha/management/commands/lavrar_retrato_folha.py:128-133`.

Há casos de perda permanente de frescor:

- B4, quando a conta nunca volta ao universo da derivação.
- B6, quando o aviso é a única testemunha disponível e a relavra falha.
- Uma manhã parada por mais de sete dias pode perder a testemunha de evento já processado devido à limpeza do outbox. `app/chamados/reconciliador.py:1740`.

Não há teste de concorrência real entre transações no arquivo novo. O teste da manhã simula a troca do carimbo dentro da montagem. `app/folha/tests/test_retrato_por_fato.py:206-212`.

## 4. Dinheiro e exportação

| Leitor | Fonte verificada |
|---|---|
| TXT Domínio | Fechamentos gravados, classificados pelo export. `app/folha/views.py:271,314`, `app/folha/export.py:865-868` |
| PDF de validação do TXT | Mesmo leitor e montador do export. `app/folha/validacao_pdf.py:65-67` |
| PDF do TXT registrado | Registro da exportação. `app/folha/views.py:966-977` |
| PDF de retidos | `dias_que_seguram`. `app/folha/views.py:1002-1005` |
| Porta de exportação | `classificar_export`. `app/folha/porta_export.py:537,1449` |
| Aprovação de fechamento | Fechamento e classificação canônica. `app/ponto/views.py:1299,1318-1325,1391` |
| PDF da lista da Folha | **Lê o retrato**, pelo mesmo recorte da tela. `app/folha/views_retrato.py:202-209,424-440` |

Atualizar uma linha altera a lista, os contadores e o PDF da lista. Os caminhos de dinheiro acima continuam decidindo pela fonte canônica.

O recorte de pessoas mantém essa fonte e restaura a ordem original do leitor dos fechamentos. `app/folha/fora_da_folha.py:153-160`, `app/folha/retrato_folha.py:1440-1455`.

Igualdade integral dos resultados de classificação em produção [nao verificado].

## 5. Custo e falha

Com quatro empresas, duas competências por empresa e oito fotos existentes:

| Leitura sem fato | Consultas |
|---|---:|
| Empresas visíveis | 1 |
| Fotos e empresas relacionadas | 1 |
| Fechamentos completos, colaboradores e empresas | 8 |
| Eventos de cada foto | 8 |
| Montagem e gravação | 0 |
| **Total da rotina por fato** | **18** |

`app/colaboradores/queries.py:83-92`, `app/folha/management/commands/lavrar_retrato_folha.py:48-66,79-108`, `app/folha/export.py:865-868`.

Com aproximadamente 750 pessoas presentes nas duas competências, podem ser materializados aproximadamente 1.500 fechamentos completos, mais as linhas JSON das fotos e os eventos encontrados desde o corte. O volume real [nao verificado].

A volta aumentou o custo da descoberta para duas consultas por foto. O teste cobre duas fotos e substitui a montagem por uma função simulada. `app/folha/tests/test_retrato_por_fato.py:138-148`.

**O consumidor pode ultrapassar um minuto.** Seus 45 segundos de prazo pertencem ao consumo do outbox. A montagem por fato ocorre posteriormente, ainda dentro da trava. `app/chamados/reconciliador.py:1544,1737-1741`, `app/chamados/management/commands/consumir_eventos_celula.py:21-42`.

Se a montagem falhar:

- A exceção encerra o comando inteiro e a trava é liberada pelo `finally`. `app/chamados/reconciliador.py:1570-1576`.
- As baixas anteriores do outbox permanecem gravadas. `app/chamados/reconciliador.py:1723-1732`.
- O envelope registra a quebra, mas a próxima execução comum pode encerrar o alarme sem ter tentado novamente a montagem. `bin/cron_run.sh:11-35`, `app/chamados/management/commands/consumir_eventos_celula.py:41`.
- Uma exceção determinística pode repetir indefinidamente e atrasar as fotos seguintes. É B7. `app/folha/management/commands/lavrar_retrato_folha.py:107-112`.

Tempo diário dentro dos 20 minutos e atraso real do consumidor [nao verificado].

## 6. Defeitos plantados e fila

Os dez mutantes de x_3 têm asserções capazes de detectá-los por leitura.

| Mutante | Testemunha em `app/folha/tests/test_retrato_por_fato.py` |
|---|---|
| Omitir processamento tardio | :194-197 |
| Voltar à contagem | :157-164 |
| Trocar `ultima` por `corte` | :164 |
| Omitir tempo de execução | :197 |
| Omitir entrada por transferência | :218 |
| Perder a ordem canônica | :117-127 |
| Ignorar conta vencida | :175-178 |
| Ignorar segunda impressão | :200-205 |
| Retirar teto de 150 | :239 |
| Retirar guarda da manhã | :210 |

O x_6 informa dez de dez capturados **na volta anterior**. A execução destes dez mutantes na cópia atual [nao verificado].

### Seis itens de fila

Os primeiros cinco são defeitos que podem passar calados nos testes apresentados. [nao verificado]

1. **Remoção isolada perde a hora da mudança.** Se a única pessoa refeita sai, a marca desaparece com sua linha. A barra pode voltar a mostrar somente a manhã. `app/folha/management/commands/lavrar_retrato_folha.py:128-129`, `app/folha/views_retrato.py:215-218`.
2. **Colisão entre pares no frescor.** O teste acrescentado usa uma única pessoa. A cura proposta com dois `__in` passaria nele. `app/folha/tests/test_frescor_do_retrato.py:165-175`.
3. **Renomeação com mudança de posição.** Linha já existente é substituída na posição anterior. A reinserção ordenada vale para linhas novas. `app/folha/management/commands/lavrar_retrato_folha.py:126-131`.
4. **Limpeza de eventos antigos altera a impressão sem fato da pessoa.** Uma manhã parada permite esse cenário. `app/chamados/reconciliador.py:1740`, `app/folha/management/commands/lavrar_retrato_folha.py:61-63,93-94`.
5. **Reentrada concorrente após a segunda leitura.** Os testes simulam mudanças antes dessa leitura, deixando a janela final descoberta. `app/folha/tests/test_retrato_por_fato.py:62-67`, `app/folha/management/commands/lavrar_retrato_folha.py:117-133`.
6. **Custo real da montagem e publicação independente de HE.** Existe fonte de retenção publicada separadamente. A relação com o caso individual de produção [nao verificado]. `app/folha/export.py:1204-1222`, `app/ponto/services/he_pendente_lavrado.py:249-257`.

## 7. Teto e aval

Pelas adições do x_1 reproduzido no pedido:

| Categoria | Adições |
|---|---:|
| Comando lavrador | 109 |
| Consumidor | 5 |
| Fora da Folha | 10 |
| Retrato | 26 |
| Views | 8 |
| Templates | 2 |
| **Produto** | **160/160** |
| Teste por fato | 247 | [nao verificado]
| Frescor | 12 |
| Classificação temporal | 1 |
| **Teste** | **260/260** | [nao verificado]

A comparação Git com a base [nao verificado], pois a cópia está sem repositório Git.

O x_1 preserva os arquivos proibidos pelo aval. As gravações da obra destinam-se ao JSON do retrato, no escritor existente. `app/folha/management/commands/lavrar_retrato_folha.py:132-133,186-188`.

**A última volta precisa caber por substituição.** A troca de frescor tem margem por leitura do patch. A acomodação dos outros três bloqueios e de seus respectivos testes dentro do teto ainda está [nao verificado]. A passagem da suíte e a entrega do caso de origem também permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:48 · sessao 5e5943832052 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: medir o resumo com os chamados leves da pagina e construir o RED | onde: app/chamados/services/painel.py:467

A cópia não contém histórico Git. O `git log --oneline -3` falhou e os três anexos não existem como arquivos locais. Usei os respectivos textos fornecidos na pergunta. A reconstrução anterior a `125f9e067` é parcial. [nao verificado]

## 1. MAPA

| Peça | Funcionamento atual | Onde |
|---|---|---|
| Entrada | `painel_gestao`, com controle de acesso de gestor | app/chamados/views.py:846 |
| Serviço | `montar_contexto_painel`, recebe filtros, página e modo | app/chamados/services/painel.py:198 |
| Universo | Filtros de urgência, busca, pessoa, empresa e praça | app/chamados/services/painel.py:113 |
| Juiz | `particionar_verbos` produz mapa por chamado e contagens | app/chamados/services/painel.py:235 |
| Recorte | Status, pílula escolhida e pessoas com mensagens por ler | app/chamados/services/painel.py:316 |
| Paginação | Agrupa chamados filtrados e pagina 25 pessoas | app/chamados/services/painel.py:467 |
| Página completa | `painel_gestao.html` | app/chamados/views.py:880 |
| Fragmento HTMX | `_lista_resumo.html` ou `_lista_chamados.html` | app/chamados/views.py:867 |
| Clique atual | A linha inteira chama `abrirFio`, com `fio_id` como destino | app/templates/chamados/partials/_lista_resumo.html:48 |

### O que acontece quando se clica

1. `abrirFio` mostra o painel direito e faz o `fetch` do modal. `app/templates/chamados/painel_gestao.html:477`
2. O servidor marca as mensagens do colaborador como lidas e monta os chamados da conversa. Também marca as aberturas ainda não lidas. `app/chamados/views.py:1033`
3. A escrita efetiva de `lido_dp_em` acontece em `marcar_lidas`. A de `abertura_lida_dp` acontece em `marcar_aberturas_lidas`. `app/chamados/services/nota.py:131`, `app/chamados/models.py:1205`
4. A resposta dispara `atualizarListaCentral`, posiciona a conversa no cartão solicitado e destaca o destino. `app/templates/chamados/painel_gestao.html:507`

`atualizarListaCentral` pede novamente o fragmento inteiro, com os filtros atuais e a página pedida. O swap substitui `#lista-chamados`, atualiza as pílulas e preserva foco e rolagem. Respostas e decisões dentro do fio também provocam essa releitura. `app/templates/chamados/painel_gestao.html:304`, `:363`, `:418`

### O que a linha já tem

| Dado | Disponibilidade atual |
|---|---|
| IDs dos chamados, urgência e criação | Lidos durante o agrupamento |
| Número de casos e contagens por verbo | Mantidos no grupo |
| Destino preferencial da conversa | `fio_id` |
| Urgência e prioridade | `urgente`, `urgencia_ord`, `acao` |
| Pessoa, empresa e posto | Carregados em lote para a página |
| Última mensagem e situação de leitura | Já presentes no grupo |

Fontes: `app/chamados/services/painel.py:474`, `:485`, `:494`, `:500`, `:512`.

Falta entregar a coleção individual de chamados ao template, incluindo `assunto`, `titulo`, `status_local` e o resultado de `rotulo_de_linha`. O caminho detalhado já utiliza o juiz e exibe número, assunto, data e verbo. `app/chamados/services/painel.py:399`, `app/templates/chamados/partials/_lista_chamados.html:45`, `:58`, `:80`, `:97`

**Reconstrução da forma anterior.** O teste exige expressamente a ausência de `g.chamados` e de `hx-grp-corpo`, enquanto o template ainda conserva uma referência a `g.chamados.0.obj.pk`. A Gestão de HE preserva o molde colapsável inspirado na Central, inclusive seta e corpo. `app/chamados/tests/test_resumo_so_a_pagina.py:44`, `app/templates/chamados/partials/_lista_resumo.html:49`, `app/templates/ponto/gestao_he.html:426`

## 2. ESCOLHA DO ITEM B

**Recomendo trazer os chamados com a própria página, condicionado à aprovação da medida do item f).** O serviço já dispõe do queryset filtrado, do mapa dos verbos e dos IDs das 25 pessoas. `app/chamados/services/painel.py:357`, `:474`, `:499`

### Volume

- A paginação limita pessoas. Uma pessoa pode ter dezenas de chamados, como já demonstra o teste com 30. `app/chamados/tests/test_painel_gestao_caracterizacao.py:213`
- Na frota de teste do aval, 600 pessoas com 6.000 chamados, o máximo matemático em uma página de 25 é **5.425 chamados**, supondo que cada uma das outras 575 pessoas tenha pelo menos um. Sem essa condição, o limite é o universo filtrado. Distribuição real [nao verificado]. [nao verificado]
- No caso de origem, os 47 chamados daquela pessoa devem aparecer integralmente. [nao verificado — requisito do anexo x_1]

### Custo do juiz

`rotulo_de_linha(status_local, verbo)` custa **zero consultas ao banco por invocação**. Trata duas entradas, consulta `ESTADO_TITLE` e devolve texto e tooltip. `app/chamados/services/verbos.py:149`

O trabalho mais caro já ocorre antes, em lote:

- `creditos_perguntas` lê perguntas vinculadas, vitalidade e respostas. `app/chamados/services/raiox.py:72`, `:161`
- `particionar_verbos` lê cinco colunas dos chamados vivos e produz o mapa de verbos. `app/chamados/services/verbos.py:25`, `:38`
- O resumo reutiliza esse mapa para produzir contagens, prioridade e destino da conversa. `app/chamados/services/painel.py:474`

Logo, uma consulta adicional sobre o **mesmo queryset filtrado**, limitada aos colaboradores da página, pode trazer `id`, `colaborador_id`, `assunto`, `titulo`, `criado_em`, `urgencia` e `status_local` por `values_list`. O restante é organização e aplicação do juiz existente em memória. `app/chamados/services/painel.py:474`, `:499`, `app/chamados/services/verbos.py:149`

Tempo dessa consulta, renderização e transferência [nao verificado].

| Alternativa | Custo e consequência |
|---|---|
| Com a página | Uma consulta adicional e HTML maior. A lista e seus detalhes chegam no mesmo recorte. `app/chamados/services/painel.py:499` |
| Pedido imediatamente posterior | HTML inicial menor. Exige transportar filtros e página, identificar a resposta vigente, tratar carregamento e evitar repetir a partição já calculada. O padrão assíncrono das propostas oferece referência. `app/templates/chamados/partials/_lista_resumo.html:73` |

### Régua única

Proposta de ensaio, ainda não executado. [nao verificado]

- Mesmas 600 pessoas e 6.000 chamados, incluindo a pessoa com 47 e uma página concentrada.
- Medir abertura e troca entre as pílulas, três séries de 20 operações por cenário.
- Registrar mediana e máximo de cada série. Usar a série intermediária conforme o aval.
- Exigir acréscimo de até 100 ms na mediana e no pior de 20, preservando também os limites anteriores de velocidade do corte. `app/docs/CORTES.md:4006`
- Medir consultas, bytes, tempo de servidor e tempo até os chamados estarem disponíveis para expansão. Para o pedido posterior, contabilizar também sua latência e processamento.
- Reaproveitar a instrumentação de consultas e medição de rota existente. `app/chamados/tests/test_central_rapida.py:79`, `app/core/tests/test_selo_performance.py:353`

A escolha definitiva depende desse ensaio. [nao verificado]

## 3. CENSO FECHADO

### Produto

| Arquivo e linha | Responsabilidade | Decisão |
|---|---|---|
| `app/chamados/services/painel.py:467` | Produtor dos grupos | Acrescentar chamados leves da página |
| `app/templates/chamados/partials/_lista_resumo.html:48` | Renderização e clique da pessoa | Restaurar expansão e botão Conversa |
| `app/templates/chamados/painel_gestao.html:304` | Preservação do estado durante swap | Restaurar pessoas abertas |
| `app/chamados/views.py:846` | Entrada e seleção do fragmento | Preservar contrato |
| `app/templates/chamados/partials/_lista_chamados.html:44` | Lista detalhada | Preservar |
| `app/chamados/views.py:1024` | Conversa e marcação de leitura | Preservar |
| `app/chamados/services/verbos.py:149` | Juiz do rótulo | Consumir |
| `app/chamados/templatetags/chamados_tags.py:19` | URL da conversa | Reutilizar |

### Testes que precisam mudar [nao verificado]

| Arquivo e linha | Alteração |
|---|---|
| `app/chamados/tests/test_resumo_so_a_pagina.py:23` | Preservar a proteção contra materialização de objetos. Acrescentar prova de que os detalhes pertencem exclusivamente às 25 pessoas da página |
| `app/chamados/tests/test_resumo_so_a_pagina.py:39` | Substituir as exigências de botão único, ausência do corpo e ausência de chamados |
| `app/chamados/tests/test_smoke_central_limpa.py:39` | Abrir pessoa, conferir expansão sem pedido e sem leitura, depois abrir conversa |
| `app/chamados/tests/test_smoke_central_limpa.py:104` | Conferir a contagem de pedidos após a mudança. Com detalhes na página, a expectativa de seis pedidos à Central pode permanecer |
| `app/chamados/tests/test_smoke_central_limpa.py:169` | O clique que testa a conversa passa a acionar o botão Conversa |

### Testes que ficam [nao verificado]

| Arquivo e linha | Guarda preservada |
|---|---|
| `app/chamados/tests/test_central_rapida.py:65` | Pílulas e recortes |
| `app/chamados/tests/test_central_rapida.py:79` | Consultas constantes |
| `app/chamados/tests/test_central_rapida.py:122` | Leitura somente ao abrir fio |
| `app/chamados/tests/test_central_rapida.py:132` | Mensagens seleciona pessoas e seus casos |
| `app/chamados/tests/test_central_rapida.py:150` | Abertura não lida |
| `app/chamados/tests/test_central_rapida.py:163` | Última fala humana |
| `app/chamados/tests/test_central_rapida.py:186` | Propostas em lote |
| `app/chamados/tests/test_central_rapida.py:198` | Contrato do placar e barra limpa |
| `app/chamados/tests/test_painel_gestao_caracterizacao.py:207` | Agrupamento e modo detalhado |
| `app/chamados/tests/test_contract_filtros_painel.py:35` | Contrato cumulativo dos filtros |
| `app/chamados/tests/test_proposta_faixa_na_tela.py:117` | Badge proposta |
| `app/chamados/tests/test_ui45_a_gaveta_nao_engole_a_acao.py:195` | Contagem por pessoa ou chamado |
| `app/chamados/tests/test_ui_fatia2_taxonomia.py:113` | Palavra do juiz na lista detalhada |
| `app/chamados/tests/test_ui_fio_cabecalho.py:72` | Cabeçalho e telefone do fio |
| `app/chamados/tests/test_smoke_central_limpa.py:107` | Detalhada, destinos diretos, respostas atrasadas e recusa |
| `app/core/tests/test_selo_central_escala.py:74` | Ausência de consultas proporcionais às pessoas |
| `app/core/tests/test_selo_performance.py:412` | Teto de consultas da Central |

### Folha e Ponto

- **Folha:** `test_os6_botao_do_dia_c2.py:370` recorta o alerta de destino, URL publicada e chamada `fetch`. `test_os6_botao_do_dia_c6.py:202` extrai e executa o JS real de `DOMContentLoaded` e `abrirFio`, inclusive o seletor `.hx-grp[data-colab]`. Preservar esses contratos permite manter ambos. [nao verificado]
- **Folha:** os testes do montador da conversa em `test_os6_botao_do_dia_c2.py:184`, `test_os6_botao_do_dia_c5.py:109` e `test_os6_botao_do_dia_c6.py:280` ficam para a verificação da fatia correspondente. [nao verificado]
- **Ponto:** `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:113` consome a Central para conferir o atalho HE.
- **Ponto:** os seletores `hx-grp-corpo` em `app/ponto/tests/test_dstl1_espelho_le_a_decisao_de_he.py:280`, `test_tela_gestao_he_forma_b.py:231` e `test_smoke_gestao_he_cascata.py:174` pertencem à Gestão de HE. Seu molde é referência para a Central.

Resultado do censo para a solução proposta: **zero alterações necessárias em testes de folha/ e ponto/**. Confirmação por execução [nao verificado]. [nao verificado]

## 4. LETRAS D A H

| Requisito | Caminho curto | Risco |
|---|---|---|
| Chamado abre nele | Botão com `abrirFio` e o PK daquele chamado, reutilizando `fio_url` | Abrir o destino preferencial da pessoa por engano. `app/templates/chamados/painel_gestao.html:511` |
| Conversa | Botão irmão do expansor, com o `fio_id` atual | Botão dentro de botão ou propagação do clique. `app/templates/chamados/partials/_lista_resumo.html:48` |
| Seta | `.hx-seta`, girada por `aria-expanded` | Estado visual divergente do corpo. `app/templates/ponto/gestao_he.html:429` |
| Inicial | Reaproveitar o círculo da lista detalhada | Deslocamento das colunas. `app/templates/chamados/partials/_lista_chamados.html:49` |
| Borda | `g.urgente` → vermelha, senão `g.acao` → azul, demais → cinza | Confundir prioridade com nova classificação. `app/chamados/services/painel.py:487`, `:494` |
| Preservação | Capturar IDs abertos no `beforeSwap`, restaurar os ainda presentes no `afterSwap` | Perder expansão ou restaurar pessoa de resposta antiga. `app/templates/chamados/painel_gestao.html:304` |
| Tab e Enter | Botões nativos `type="button"` com foco visível e `aria-expanded` no expansor | Foco perdido durante swap. `app/templates/chamados/partials/_lista_resumo.html:32` |
| Celular | Conservar grid responsivo, acrescentar quebra do assunto e área para Conversa | Texto ou botão impondo largura mínima. `app/templates/chamados/partials/_lista_resumo.html:29`, `:37` |

**Estrutura recomendada:** um grupo com expansor, botão Conversa e corpo oculto como irmãos. Um expansor nativo controla o `hidden` do corpo e seu `aria-expanded`. É a adaptação curta do `toggleHe` já existente. `app/templates/ponto/gestao_he.html:429`

Usar IDs estáveis de grupo, expansor e chamado para preservar o foco. Restaurar a expansão antes da restauração de foco e rolagem. `app/templates/chamados/painel_gestao.html:309`

O expansor opera localmente. Os dois tipos de abertura de conversa reutilizam `abrirFio`, sem chamar `filtrarPorColab`. A lista detalhada conserva seu gesto atual. `app/templates/chamados/partials/_lista_chamados.html:44`

**HTMX:** a lista herda `hx-sync="#lista-chamados:replace"`. Um pedido adicional disparado pelo expansor introduziria disputa com a atualização da lista. O smoke atual já reproduz abandono de requisição e `htmx:sendAbort` na concorrência entre filtros. `app/templates/chamados/painel_gestao.html:261`, `app/chamados/tests/test_smoke_central_limpa.py:107`

## 5. CRUZAMENTO COM AS OUTRAS OBRAS

| Obra | Arquivo em comum |
|---|---|
| ACABAMENTO-DO-LAUDO-3012 | `app/templates/chamados/painel_gestao.html:613`, função `abrirResolver`. O aval manda incluir busca e praça. `app/docs/CORTES.md:4290` |
| Teste do acabamento | `app/chamados/tests/test_smoke_central_abre_resolver.py:44`. A interseção com o diff futuro [nao verificado] |
| PILULA-UMA-MEDIDA | `app/templates/chamados/painel_gestao.html:46`, pílulas e atalhos |
| Letra da lista | `app/templates/chamados/partials/_lista_resumo.html:30` |
| Família e medidas da casa | `app/static/css/hasner-ponto.css:49`, `:342`, `:396`, `:535` |

A fatia 1 deve usar a família herdada da página e as medidas existentes, incluindo `.hx-btn-sm` para controles pequenos. A linha atual já utiliza `font:inherit`. `app/templates/chamados/partials/_lista_resumo.html:30`, `app/static/css/hasner-ponto.css:396`

A regra global do anexo x_3 pertence à PILULA-UMA-MEDIDA. O aval LETRA-DA-CASA citado por ele não está disponível no material fornecido. Seu conteúdo integral e eventual diff em construção [nao verificado].

Seguir a ordem estabelecida no x_1, ACABAMENTO → fatia 1 → PILULA, respeitando a exceção de construtor já aberto. Estado atual dessas construções [nao verificado].

## 6. CASOS E RED

Os nomes abaixo são propostas de testes. Os vermelhos foram previstos por leitura, sem execução. [nao verificado] [nao verificado]

| Teste | Resposta exigida pelo aval | Vermelho esperado hoje | [nao verificado]
|---|---|---|
| `test_origem_25_pessoas_47_chamados` | 47 aparecem sem pedido, mensagem continua não lida, chamado escolhido abre nele | A pessoa abre o modal imediatamente. `app/templates/chamados/partials/_lista_resumo.html:48` |
| `test_chamados_apenas_da_pagina` | 25 pessoas com todos os respectivos casos, nenhuma da página seguinte | Grupo não contém os casos. `app/chamados/services/painel.py:512` |
| `test_expandidos_respeitam_filtro_e_juiz` | Validar, Cobrar, Decidir e demais recortes mostram os chamados e palavras corretos | Falta coleção individual. `app/chamados/services/painel.py:357` |
| `test_mensagens_preserva_abertura_e_followup` | Expandir preserva as duas formas de não lido. Conversa marca ambas | O modal marca imediatamente. `app/chamados/views.py:1033` |
| `test_varias_pessoas_abertas_apos_swap` | Duas pessoas abertas continuam assim após atualização. Pessoa removida desaparece | Swap só preserva foco e rolagem. `app/templates/chamados/painel_gestao.html:304` |
| `test_conversa_e_chamado_tem_destinos_distintos` | Conversa abre como hoje. Chamado abre exatamente no PK clicado | Só existe o primeiro gesto. `app/templates/chamados/partials/_lista_resumo.html:49` |
| `test_mouse_teclado_e_largura` | Pessoa, Conversa e chamados alcançáveis a 1920, 1366 e 375 | Faltam os controles da expansão. `app/templates/chamados/partials/_lista_resumo.html:48` |
| `test_bordas_e_seta` | Urgente vermelha, ação azul, resto cinza. Seta acompanha expansão | Só há borda superior e badge urgente. `app/templates/chamados/partials/_lista_resumo.html:30`, `:57` |

Para a ordem dos chamados, a melhor testemunha sobrevivente é `chave_fio`: Validar, Decidir, Cobrar, Registro; dentro do verbo, criação ascendente, urgência e PK. O teste R5 protege a escolha do destino mesmo quando outro chamado é mais antigo. `app/chamados/services/painel.py:472`, `:477`, `app/chamados/tests/test_central_rapida.py:132`

A sequência integral do antigo expandido [nao verificado].

### Dez defeitos para plantar

Proposta de mutantes para o construtor, conforme o rito RED e adversarial de `CLAUDE.md:22`.

| Nº | Defeito | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | Voltar a chamar `abrirFio` ao expandir | `test_origem_25_pessoas_47_chamados` |
| 2 | Limitar a 25 chamados por pessoa | `test_origem_25_pessoas_47_chamados` |
| 3 | Buscar chamados por pessoa, criando N+1 | `test_R2_consultas_constantes` |
| 4 | Buscar casos fora do filtro efetivo | `test_expandidos_respeitam_filtro_e_juiz` |
| 5 | Exibir `status_local` como palavra da linha | `test_expandidos_respeitam_filtro_e_juiz` |
| 6 | Marcar abertura ou followup como lido ao expandir | `test_mensagens_preserva_abertura_e_followup` |
| 7 | Usar `fio_id` em todos os botões de chamado | `test_conversa_e_chamado_tem_destinos_distintos` |
| 8 | Fechar todas as expansões no swap | `test_varias_pessoas_abertas_apos_swap` |
| 9 | Trocar a prioridade das bordas | `test_bordas_e_seta` |
| 10 | Retirar o foco nativo do expansor ou do chamado | `test_mouse_teclado_e_largura` |

Execução dos mutantes [nao verificado].

## 7. DECISÕES PARA O CONSTRUTOR

- **A-1.** Medir a base antes de construir. Usar a mesma frota e a mesma régua para as duas alternativas. `app/docs/CORTES.md:4006`
- **A-2.** Preferir uma consulta leve por página, após selecionar suas 25 pessoas. `app/chamados/services/painel.py:499`
- **A-3.** Reutilizar `_part['mapa']` e `_rotulo_de_linha`, com seu texto e tooltip. `app/chamados/services/painel.py:193`, `:399`
- **A-4.** Preservar `fio_id` e usar a chave existente como referência para ordenar os detalhes, com a ressalva histórica registrada neste dossiê. `app/chamados/services/painel.py:477`
- **A-5.** Restaurar expansão independente por pessoa, conservando as cinco colunas atuais. `app/templates/chamados/partials/_lista_resumo.html:44`
- **A-6.** Fazer Conversa e cada chamado reutilizarem a porta existente do fio. `app/templates/chamados/painel_gestao.html:477`
- **A-7.** Restaurar os grupos abertos no próprio ciclo de substituição da lista. `app/templates/chamados/painel_gestao.html:304`
- **A-8.** Preservar o selo de consultas constantes, os contratos de Folha e a taxonomia. `app/chamados/tests/test_central_rapida.py:79`, `app/folha/tests/test_os6_botao_do_dia_c6.py:202`, `app/docs/LEIS-UI.md:25`
- **A-9.** Fotografar antes e depois, conferir dimensões e teclado, executar RED e os dez mutantes conforme o aval. `CLAUDE.md:22`

### Orçamento estimado de linhas que entram

| Produto | Linhas |
|---|---:|
| `app/chamados/services/painel.py` | 24 |
| `app/templates/chamados/partials/_lista_resumo.html` | 58 |
| `app/templates/chamados/painel_gestao.html` | 

[truncado em 20000 de 21022 caracteres]

## 30/12 22:46 · sessao 4b23a720c094 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: censo curto da fatia 1 | onde: app/docs/CORTES.md:4006
- A volta da lista de chamados e do botão Conversa está coberta pela EMENDA (app/docs/CORTES.md:4000).
- Obs. 1. Leis específicas sobre linha expansível, botão dentro da linha e teclado ausentes da cópia [nao verificado]. O botão atual envolve a linha inteira (app/templates/chamados/partials/_lista_resumo.html:48).
- Obs. 2. A ação que passar de um segundo exige aviso e trava do controle acionado (app/docs/LEIS-UI.md:57).
- A lista deve consumir `rotulo_de_linha` e a classificação existente, conforme o aval (app/chamados/services/painel.py:399; app/docs/LEIS.md:60).
- A abertura da conversa carimba a leitura. Expandir a pessoa deve preservar o não lido (app/chamados/views.py:1035).
- Obs. 3. Os tetos são cumulativos: 0,5 s no comum, 1 s no pior de 20 e acréscimo máximo de 0,1 s. O teto anterior permanece vigente (app/docs/CORTES.md:4006).
- Obs. 4. BUG 73 exige clique do Ronald se tocar também template base ou seus includes. Todo selo de front cobre as duas cascas (.claude/skills/front-ui/SKILL.md:15).
- Obs. 5. O x_3 fornecido exige preservar a letra e fotografar mudanças de elemento. Seu registro na cópia [nao verificado].
- Obs. 6. O dossiê precisa atualizar suas referências. O modal atual também carimba aberturas lidas (app/chamados/views.py:1044).
- Os dois testes expressamente emendados existem (app/chamados/tests/test_resumo_so_a_pagina.py:23; app/chamados/tests/test_smoke_central_limpa.py:65).
- A fatia 2 corresponde ao MODAL-LOTE, com alvo registrado de 1 segundo (app/docs/TICKETS.md:1163).
- O rito proposto atende aos portões de revisão, certificação e pouso (CLAUDE.md:175; .claude/skills/suite-e-pistas/SKILL.md:46; .claude/skills/raias-e-pouso/SKILL.md:46).

_9023 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
