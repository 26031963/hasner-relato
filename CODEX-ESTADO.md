# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 01:16** · publicado em **02/01/2027 01:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 01:16 · sessao 8d8f445f3ee1 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construtor Codex, lote 4 | onde: mensageria/nucleo/ferramentas.py:176

## 1. Mapa dos quatro lugares

Os quatro lugares continuam abertos.

| Lugar | Conta atual | Juiz que deve consultar |
|---|---|---|
| NC4 2/3 — seleção do lote | `mensageria/nucleo/ferramentas.py:195-218` | `app/chamados/services/validacao.py:1586-1611` |
| NC4 3/3 — número do lote | `mensageria/nucleo/ferramentas.py:1533-1543` | `app/chamados/services/validacao.py:1604-1611` |
| AP20 — opções do aplicativo | `app/api/views.py:2520-2527` | `app/chamados/services/disputa_emissao.py:1616-1645` |
| AP28 — código do Domínio vazio | `app/api/views_mensageria.py:1297-1299` | `app/colaboradores/services/cadastro.py:84-97` |

**Já curados:**

- A Central consulta diretamente o juiz do lote em `app/chamados/views_cobrar.py:401-414,470-478`.
- A confirmação pelo copiloto recompõe o lote canônico antes de pedir o sim, respeitando as pessoas visíveis. `app/core/views_ia.py:143-162`.
- A porta separada de cadastro pendente também consulta o juiz de cadastro. `app/api/views_mensageria.py:1717-1735`.

O comando manual NC4 1/3 está fora deste lote pelo aval fornecido. Seu arquivo, `app/chamados/management/commands/validar_classe_a.py`, está ausente da cópia. O destino desse comando está [nao verificado].

Os anexos locais solicitados também estão ausentes. As referências a eles abaixo correspondem ao texto fornecido na pergunta. A confirmação independente do hash está [nao verificado], pois a cópia não contém o repositório Git.

## 2. NC4 — o lote e o número

### O erro

Há duas ordens distintas:

- Seleção do lote por chegada da resposta, usando `respondida_em, pk`. `app/chamados/juizes.py:1998-2003`.
- Apresentação das perguntas por dia do evento e ID. `app/chamados/services/ordem_perguntas.py:1-3`.

O juiz seleciona as primeiras 200 perguntas da classe A na ordem de chegada. A Central ordena visualmente as perguntas depois dessa seleção. `app/chamados/services/validacao.py:1583-1611`, `app/chamados/views_cobrar.py:470-478`.

A API entrega os itens na ordem de apresentação. O robô usa essa ordem para escolher seu lote e, em outra função, conta todas as perguntas A sem aplicar o limite. `app/api/views_mensageria.py:558-566`, `mensageria/nucleo/ferramentas.py:195-218,1533-1543`.

Exemplo com 201 perguntas A:

| Resposta | Hoje | Depois |
|---|---|---|
| Referências propostas pelo robô | Primeiras 200 por dia | Primeiras 200 por chegada |
| Número na proposta | 200 | 200 |
| Número quando perguntam quantas pode validar | 201 | 200 |

O caso de ordem invertida já existe em `app/chamados/tests/test_fila_validar_lote.py:465-520`.

### Contrato da API

Proposta de extensão aditiva do JSON de `app/api/views_mensageria.py:564-590`:

| Campo | Hoje | Depois |
|---|---|---|
| `total` | Número dos itens | Total do juiz |
| `resumo.por_classe` | `Counter` local | Contagem do juiz, omitindo classes vazias |
| `itens` | Lista por dia do evento | Mesma lista, mesma ordem |
| `lote.refs` | Ausente | `refs_lote` |
| `lote.elegiveis` | Ausente | Número de referências selecionadas |
| `lote.chamados` | Ausente | `chamados_lote` |
| `lote.rotulo` | Ausente | `rotulo_lote` |
| `lote.lote_parcial` | Ausente | Verdadeiro quando há mais perguntas A que as selecionadas |
| `lote.na_fila` | Ausente | Rótulo do total de perguntas e chamados |
| `lote.rotulos_fora` | Ausente | Rótulos por classe fora de A, pela contagem do juiz |
| `lote.sem_classificacao` | Ausente | Número de perguntas sem classificação, quando houver |

Fontes dos novos campos e rótulos: `app/chamados/services/validacao.py:1551-1554,1604-1611`.

Os campos atuais de cada item permanecem disponíveis com os mesmos significados:

`pergunta_id`, `disputa_id`, `colab_id`, `colaborador`, `motivo`, `pergunta`, `tipo_resposta`, `opcoes`, `resposta`, `data_evento`, `respondida_em`, `dias_esperando`, `classe`, `diferenca_min`, `hora_prevista` e `chamado_id`. `app/api/views_mensageria.py:561,574-590`.

Há um cuidado necessário com `hora_prevista`. Hoje uma escolha respondida pode devolver `null`. As respostas de hora legadas também podem trazer detalhe mesmo quando estão fora do lote. Preserve ambos os casos. `app/chamados/juizes.py:2165-2211,2271-2288`.

### Onde mora o robô

Está neste repositório, em serviço separado.

- Cliente HTTP — `mensageria/nucleo/core_client.py:42-53`.
- Proposta — `mensageria/nucleo/ferramentas.py:176-221`.
- Contagem — `mensageria/nucleo/ferramentas.py:1526-1545`.
- Serviço separado — `docker-compose.mensageria.yml:2-14`.

**Ordem de implantação.** API primeiro, robô depois. O robô antigo continua lendo `total` e `itens` e ignora as chaves novas. A confirmação continua pela porta canônica. `mensageria/nucleo/ferramentas.py:194-221,1532-1543`, `app/core/views_ia.py:153-162`.

No robô novo, se faltar o bloco canônico do lote, devolver erro, sem número inventado e sem referências de proposta. A resposta deve dizer que não sabe quantas entram agora. O ponto compartilhado das duas conversas está em `mensageria/nucleo/copiloto.py:640-660`.

Sem referências, o serviço não encaminha proposta de validação ao core. `mensageria/nucleo/views.py:154-158`.

## 3. Consultas com 200 perguntas

Hoje a API chama o classificador geral e o classificador do lote para cada pergunta. `app/api/views_mensageria.py:559-560`.

Para 200 perguntas de hora legível que precisam calcular a distância ao marco:

| Operação | Hoje | Depois |
|---|---:|---:|
| Leituras de `delta_da_resposta` | 400 | 200 |
| SQL desse trecho, quando depende de escala e tipo de escala | 800 | 400 |
| SQL desse trecho, quando procura escala e não encontra | 400 | 200 |
| SQL adicional da grade, quando o marco já está disponível no chamado | 0 | 0 |

Cálculo derivado de `app/chamados/juizes.py:2117-2141,2165-2185` e `app/chamados/services/validacao.py:1527`.

O total SQL do endpoint com 200 perguntas reais está [nao verificado]. Depende também da refundamentação de perguntas vivas, dos marcos e da consulta de batidas próximas. `app/chamados/juizes.py:1998-2003`, `app/chamados/services/validacao.py:1534-1548`.

O construtor deve registrar o antes e depois com uma fixture fixa de 200 perguntas.

## 4. AP20 — opções do aplicativo

A porta de resposta já consulta o juiz antes da trava e sobre a linha relida depois da trava. `app/chamados/services/disputa_emissao.py:1659,1686`.

| Tipo | Regra atual da porta de resposta | O aplicativo recebe hoje |
|---|---|---|
| `escolha` | String igual à opção, ou igual ao `valor` do dicionário | Todas as opções gravadas |
| `hora` | Escape admitido pelo catálogo ou formato `HH:MM`. Recusa `OUTRO_MOTIVO` | Tudo, exceto dicionário com `valor=OUTRO_MOTIVO` |
| `posto_dropdown` | ID convertido em inteiro e presente nas opções | Todas as opções gravadas |
| `escala_dropdown` | ID convertido em inteiro e presente nas opções | Todas as opções gravadas |
| `data_hora` | Prefixo de data e hora conforme a expressão regular atual | Todas as opções gravadas. O catálogo normalmente não oferece opções |

Fontes: `app/chamados/services/disputa_emissao.py:1621-1645`, `app/api/views.py:2520-2527`, `app/chamados/catalogo/respostas.py:21-25`, `app/chamados/catalogo/perguntas.py:118-121`.

Os quatro tipos com opções no catálogo são escolha, hora, posto e escala. `app/chamados/catalogo/perguntas.py:42-62,123-139`, `app/chamados/services/disputa_emissao.py:352-365`.

A cura cabe dentro de `_opcoes_servidas`. Extrair `id`, `valor` ou a string, normalizar como faz o POST e perguntar a `_resposta_invalida_para`. Devolver o objeto original de cada opção aceita, na ordem original. `app/api/views.py:2520-2527,2629-2639`.

A existência de listas legadas misturando dicionários e strings na produção está [nao verificado]. O juiz atual de escolha pressupõe a forma determinada pela primeira opção. `app/chamados/services/disputa_emissao.py:1621-1625`.

## 5. AP28 — código do Domínio

A API usa:

```python
base.filter(Q(codigo_dominio__isnull=True) | Q(codigo_dominio=''))
```

`app/api/views_mensageria.py:1297`.

O juiz usa ausência literal ou texto vazio depois de `strip()`. `app/colaboradores/services/cadastro.py:84-97`.

A solução enxuta é consultar `pendencias_do_colaborador(c)` para encontrar a pendência `codigo_folha`. Contar a lista resultante e exibir os primeiros 20 pela ordem atual de empresa e nome. O recorte continua sendo empregados ativos, não isentos de ponto, das empresas consultadas. `app/api/views_mensageria.py:1292-1310`.

| Código | Resultado esperado |
|---|---|
| `""` | Pendente |
| `"   "` | Pendente |
| Tabulação e quebra de linha | Pendente |
| `" 9001 "` | Preenchido |
| `"ABC"` | Preenchido |

A verificação de conteúdo numérico é outra pergunta já existente no cadastro. `app/colaboradores/services/cadastro.py:53-60,84-97`.

## 6. Compatibilidade e impacto

O contrato do aplicativo mantém as chaves JSON, tipos, IDs, rótulos e objetos das opções aceitas. A alteração está no conteúdo de `opcoes`. `app/api/views.py:2540`.

A versão antiga do aplicativo pode continuar usando esse contrato. O funcionamento no APK instalado está [nao verificado]. O código Android está em outro repositório, conforme `app/docs/CORTES.md:1959`.

**Medida do anexo fornecido:**

| Lugar | Comp. 12/2026 | Comp. 01/2027 |
|---|---:|---:|
| NC4 2/3 | 24 pessoas, 48 dias | 33 pessoas, 45 dias |
| NC4 3/3 | 16 pessoas, 47 dias | 47 pessoas, 71 dias |
| AP20 | 0 diferenças, 267 iguais | 0 diferenças, 279 iguais |

`x_2_lista_3112.md:20-21,35`.

AP28 teve zero diferenças em dois casos comparados. `x_2_lista_3112.md:38`.

A união das pessoas afetadas pelos dois lugares NC4 está [nao verificado].

Não é necessário editar `models.py`, `app/ponto` ou `app/folha`. As correções entram nos leitores da API e do robô, usando as autoridades já existentes. O aval limita este lote a essas mudanças. `x_1_aval.txt:9,19`.

## 7. Outros leitores e testes existentes [nao verificado]

| Teste ou selo | Resultado esperado na construção | [nao verificado]
|---|---|
| `mensageria/nucleo/tests/test_proposta_lote.py:30-88` | Atualizar fixtures que ainda entregam somente itens e retiram o teto do robô |
| `mensageria/nucleo/tests/test_contagem_do_lote.py:9-22` | Atualizar fixture para o contrato canônico |
| `app/chamados/tests/test_fila_validar_lote.py:465-520` | Retirar o mock do classificador geral removido da API e conferir as referências devolvidas pela porta |
| `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:767-775` | Preservar a ordem de apresentação |
| `app/api/tests/test_api_mensageria_validar.py:47-98` | Preservar token, campos, classificação, privacidade e GET |
| `app/api/tests/test_hx_api_chamado_vivo.py:59-72` | Preservar FALTA_DIA e a retirada de OUTRO_MOTIVO |
| `app/chamados/tests/test_e3_app_orm.py:88-104` | Preservar a opção válida e as âncoras |
| `app/api/tests/test_responder_valor.py:37-55` | Preservar respostas de escolha em dicionário e string |
| `app/api/tests/test_f2_teto_consultas_app.py:48-60` | Preservar a igualdade do número de consultas com uma e cinco perguntas |
| `app/api/tests/test_api_mensageria_pend_cadastro.py:21-40,76-91` | Preservar o contrato de cadastro e o selo de adesão |

Os três primeiros grupos necessitam de atualização. Os resultados efetivos da execução estão [nao verificado].

Há testes AST isolados da função da API. Conservar o retorno imediato para opções vazias, antes do import local do juiz. Isso permite manter esses testes sem editar `app/ponto`. `app/chamados/tests/test_ordem_historico_resolver.py:20,29-45`, `app/ponto/tests/test_resolver_passa_na_frente.py:225-240,292`.

A guarda da pirâmide desta cópia tem apenas FE05 registrado no passivo de recálculo. Sua baixa pertence ao lote de férias. `app/core/juizes.py:2127-2131`, `app/core/tests/test_piramide_dos_juizes.py:166-172`.

---

# 8. BRIEF PARA O CONSTRUTOR

**OBRA:** PIRAMIDE-DOS-JUIZES  
**LOTE:** 4  
**PAPEL:** construir  
**PADRÃO:** juiz único  
**TETO:** 40 linhas de produto, 90 de teste, duas voltas. `x_1_aval.txt:18`. [nao verificado]

### Construção

1. Fazer `api_mensageria_validar` consultar `fila_validar_classificada` uma vez. Serializar os detalhes já classificados pelo juiz e acrescentar o bloco `lote`. Preservar a ordenação dos itens para apresentação. `app/api/views_mensageria.py:537-590`.
2. Para preservar os detalhes legados, permitir que o juiz complete o delta para a API nos retornos antecipados C e D, onde ele ainda não foi calculado. A Central mantém o cálculo sob demanda. Preservar também o `null` da hora prevista da escolha respondida. `app/chamados/services/validacao.py:1513-1548,1586-1599`.
3. Fazer as duas ferramentas do robô lerem os números, referências e rótulos recebidos, traduzindo apenas os nomes das classes. Sem contrato completo, devolver erro e responder que não sabe. Retirar o teto local. `mensageria/nucleo/ferramentas.py:53,176-221,1526-1545`.
4. Fazer `_opcoes_servidas` perguntar ao juiz da resposta pelo valor normalizado de cada opção. `app/api/views.py:2520-2527`.
5. Fazer `_cadastro_incompleto` consultar a pendência `codigo_folha` pelo juiz, preservando recorte, ordenação e limite. `app/api/views_mensageria.py:1289-1310`.

### leitores:

```text
app/api/views_mensageria.py:537 — fila de validação do robô
app/chamados/views_cobrar.py:387 — proposta da Central
app/chamados/views_cobrar.py:458 — prévia do lote
app/core/views_ia.py:131 — confirmação canônica da proposta
mensageria/nucleo/core_client.py:42 — cliente HTTP da fila
mensageria/nucleo/ferramentas.py:98 — consulta individual
mensageria/nucleo/ferramentas.py:176 — proposta de lote
mensageria/nucleo/ferramentas.py:1526 — contagem do lote
mensageria/nucleo/copiloto.py:216 — instrução da conversa
mensageria/nucleo/views.py:154 — encaminhamento da proposta
app/api/views.py:2492 — perguntas do aplicativo
app/api/views.py:2540 — opções de cada pergunta
app/chamados/views.py:1474 — resposta pela web
app/api/views_mensageria.py:1289 — pendências de cadastro
app/api/views_mensageria.py:1717 — cadastro pendente pelo juiz
app/colaboradores/views.py:1646 — pendências na tela de cadastro
mensageria/nucleo/core_client.py:419 — cliente das pendências
mensageria/nucleo/ferramentas.py:1361 — apresentação das pendências
app/folha/export.py:1066 — leitura do código do Domínio
app/folha/services/rescisao_txt.py:116 — leitura do código do Domínio
app/core/juizes.py:1014 — inventário histórico
app/core/tests/test_piramide_dos_juizes.py:166 — guarda de recálculo
app/api/tests/test_contract_mensageria_le_o_juiz.py:141 — selo de leitores
```

Documentos relacionados: `mensageria/nucleo/PROMPT_GERADO.md:23`, `app/docs/LEIS-UI.md:12-29`, `app/docs/BACKLOG.md:1979,2436,2744`.

### escritores:

```text
app/core/views_ia.py:245 — guarda da proposta na sessão
app/core/views_ia.py:186 — aplicação da proposta confirmada
app/chamados/views_cobrar.py:345 — validação em lote
app/chamados/views_cobrar.py:497 — validação pela tela
app/chamados/services/validacao.py:1269 — executor canônico
app/api/views.py:2591 — resposta pelo aplicativo
app/chamados/services/disputa_emissao.py:1648 — escritor da resposta
app/colaboradores/services/colaborador.py:140 — gravação de campos
app/colaboradores/services/colaborador.py:156 — gravação cadastral
```

### decisoes:

- R-1. Com 201 respostas A em ordem invertida de dia e chegada, o lote contém as primeiras 200 por chegada. `app/chamados/juizes.py:2003`, `app/chamados/services/validacao.py:1606`.
- R-2. O número informado é 200 e o rótulo conta os chamados distintos dessas mesmas 200 perguntas. `app/chamados/services/validacao.py:1606-1611`.
- R-3. Cada pergunta é classificada pelo juiz do lote uma única vez, preservando seus detalhes de apresentação. `app/chamados/services/validacao.py:1597-1599`.
- R-4. Sem resposta canônica do lote, o robô informa indisponibilidade e não apresenta proposta. `mensageria/nucleo/copiloto.py:133-136`, `mensageria/nucleo/views.py:154-158`.
- R-5. A pergunta de escolha oferece todas as opções aceitas pela guarda de escolha. `app/chamados/services/disputa_emissao.py:1621-1625`.
- R-6. A pergunta de hora retira OUTRO_MOTIVO inclusive legado e conserva horários e escapes admitidos. `app/chamados/services/disputa_emissao.py:1627-1634`.
- R-7. Posto e escala oferecem as opções cujos IDs são aceitos pela guarda. `app/chamados/services/disputa_emissao.py:1638-1645`.
- R-8. Opções legadas de data e hora seguem exatamente a expressão regular da porta. `app/chamados/services/disputa_emissao.py:1635-1637`.
- R-9. Código do Domínio composto somente de espaços aparece na quantidade e lista de pendências. `app/colaboradores/services/cadastro.py:84-97`.

### Testes vermelhos [nao verificado]

- **T1:** 201 perguntas A com ordem de chegada inversa à apresentação devem produzir as mesmas 200 referências e o mesmo rótulo da Central. `app/chamados/tests/test_fila_validar_lote.py:465-520`.
- **T2:** A classificação e o delta de uma hora legível são calculados uma vez, preservando os detalhes de escolha e hora legada. `app/api/tests/test_api_mensageria_validar.py:83-98`.
- **T3:** O robô recebe itens e um lote canônico propositalmente diferentes e repete apenas o lote recebido. `mensageria/nucleo/tests/test_proposta_lote.py:40-54`.
- **T4:** API antiga sem o bloco `lote` produz indisponibilidade nas duas ferramentas, sem pedido de sim. `mensageria/nucleo/tests/test_contagem_do_lote.py:9-22`.
- **T5:** Escolha preserva opções textuais e dicionários válidos e retira opções cuja resposta normalizada é recusada. `app/api/tests/test_responder_valor.py:37-55`.
- **T6:** Hora retira OUTRO_MOTIVO em string e dicionário, conservando FALTA_DIA e horários legais pela guarda. `app/api/tests/test_hx_api_chamado_vivo.py:59-72`.
- **T7:** Posto preserva ID válido e retira opção sem ID ou ID recusado. `app/chamados/services/disputa_emissao.py:1638-1645`.
- **T8:** Escala preserva ID válido mesmo quando o nome ou rótulo é diferente. `app/chamados/services/disputa_emissao.py:1638-1645`.
- **T9:** Data e hora legada conserva opção aceita pelo formato atual e retira a recusada. `app/chamados/services/disputa_emissao.py:1635-1637`.
- **T10:** Código vazio, espaços e tabulação entram na pendência, enquanto códigos preenchidos ficam fora. `app/api/tests/test_api_mensageria_pend_cadastro.py:43-74`.

### Oito defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| Escolher as referências pela ordem dos itens apresentados | T1 |
| Retornar 201 elegíveis quando o lote contém 200 | T1 e T3 |
| Reintroduzir o segundo classificador | T2 |
| Recalcular o lote quando faltar a resposta canônica | T4 |
| Voltar a filtrar somente OUTRO_MOTIVO em dicionário | T6 |
| Julgar dropdown pelo nome ou `valor` | T7 e T8 |
| Retirar também opções boas para simplificar o filtro | T5, T6 e T9 |
| Voltar a considerar vazio apenas `null` e `""` | T10 |

### Estimativa de linhas

Estimativa de planejamento, ainda [nao verificado] por diff real.

| Produto | Linhas que entram |
|---|---:|
| `app/chamados/services/validacao.py` | 4 |
| `app/api/views_mensageria.py` — NC4 e AP28 | 16 |
| `mensageria/nucleo/ferramentas.py` | 10 |
| `mensageria/nucleo/copiloto.py` | 2 |
| `app/api/views.py` | 8 |
| **Total** | **40/40** |

| Testes | Linhas que entram | [nao verificado]
|---|---:|
| `app/chamados/tests/test_fila_validar_lote.py` | 7 |
| `app/api/tests/test_api_mensageria_validar.py` | 12 |
| `mensageria/nucleo/tests/test_proposta_lote.py` | 15 |
| `mensageria/nucleo/tests/test_contagem_do_lote.py` | 13 |
| `app/api/tests/test_hx_api_chamado_vivo.py` | 28 |
| `app/api/tests/test_api_mensageria_pend_cadastro.py` | 15 |
| **Total** | **90/90** |

O orçamento está justo. Se estourar nas duas voltas, aplicar a saída prevista no aval para o lugar que não fechou. `x_1_aval.txt:18`.

RED primeiro, oito defeitos plantados, testes do `mensageria/`, guarda da pirâmide e suíte do comboio. Atualizar o mapa dos quatro destinos e emitir o AVISO AO RONALD. `x_1_aval.txt:17-20`, 

[truncado em 20000 de 20397 caracteres]

## 02/01 01:13 · sessao 6ffe09018fb9 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construtor lote 3, com RED dos cinco lugares | onde: app/holerite/views.py:299

## 1. Mapa dos cinco lugares

Os cinco lugares continuam abertos na cópia.

| Lugar | Conta própria de hoje | Destino |
|---|---|---|
| HL07 — gaveta | Escolhe `desta[0]`. `app/holerite/views.py:299` | Escolha comum do recibo, em `matriz.py`, obedecendo à regra de `matriz.py:154-160`. |
| HL07 — barra | Escolhe `meus[0]`. `app/holerite/matriz.py:258-262` | A mesma escolha da gaveta. |
| HL26 — download web | Escreve diretamente na sessão. `app/holerite/views.py:1447-1449` | `_carimbar_entrega`, `app/holerite/views.py:1253`. |
| HL26 — download aplicativo | Escreve diretamente `visto_em`. `app/api/views.py:1280-1281` | O mesmo `_carimbar_entrega`, com a escrita de sessão desligada. |
| HL28 — ciência aplicativo | Repete recusas, gravação e trilha. `app/api/views.py:1314-1341` | Função comum extraída de `confirmar_ciencia`, `app/holerite/views.py:1497-1525`. |

**Já curados na vizinhança:**

- O juiz do estado individual já é comum à barra e à gaveta. `app/holerite/matriz.py:455-492`.
- A prova de entrega já é comum às duas portas de ciência. `app/holerite/views.py:1463-1480`, `app/api/views.py:1321`.
- A entrega física do PDF já usa `_entregar_pdf` na web, no aplicativo e no link temporário. `app/holerite/views.py:1368-1384,1409,1460`, `app/api/views.py:1283`.
- HL27 está curado. Meus holerites consulta `entrega_comprovada` e o botão nasce habilitado quando a prova existe. `app/holerite/views.py:1199-1200`, `app/templates/holerite/meus.html:26-35`.
- HL31 saiu por lápide. O CSV foi retirado e o PDF usa a seleção comum. `app/holerite/views.py:1070,996`.

Os anexos foram considerados pelo texto fornecido. Os arquivos `x_1_aval.txt` e `x_2_lista_3112.md` não estavam disponíveis diretamente na cópia. A identidade Git do conteúdo e a existência de construtores concorrentes estão [nao verificado].

## 2. HL07 — um recibo para a pessoa

A matriz já conta pessoas distintas que possuem pelo menos um recibo sem assinatura, dentro da empresa da folha e da competência. `app/holerite/matriz.py:154-160,203`.

A gaveta e a barra carregam os recibos em ordem de `seq`, mas entregam ao juiz somente o primeiro. Se ele estiver assinado, o juiz responde `assinado`, mesmo havendo outro sem ciência. `app/holerite/views.py:265-299`, `app/holerite/matriz.py:247-262,472`.

### Resposta pela regra do aval

| Seq. 1 | Seq. 2 | Recibo da linha | Resultado |
|---|---|---|---|
| Assinado | Sem ciência, ainda sem aviso, com canal | 2 | Novo, uma pessoa sem ciência |
| Assinado | Visto, sem ciência | 2 | Lido, uma pessoa sem ciência |
| Sem ciência | Assinado | 1 | Estado do recibo 1 |
| Avisado, sem ciência | Ainda sem aviso, sem ciência | 1 | Enviado, igual a hoje |
| Assinado | Assinado | 1 | Assinado |

A precedência individual vem de `app/holerite/matriz.py:472-492`. A escolha entre recibos vem do anexo do aval, `x_1_aval.txt:8`.

**Construção:** extrair em `matriz.py` uma função que receba a lista já ordenada, escolha o primeiro sem ciência usando `_tem_ciencia`, e devolva o primeiro quando todos estiverem assinados ou `None` quando a lista estiver vazia. Chamá-la nos dois lugares. `app/holerite/matriz.py:258-262,495-499`, `app/holerite/views.py:299`.

A barra precisa pendurar `_tem_webpush` no colaborador da **instância escolhida**. Cada recibo pode carregar uma instância diferente por `select_related`. Deixar o carimbo em `meus[0]` quando o escolhido for outro provoca consulta adicional ao banco. `app/holerite/matriz.py:250-262`, `app/core/canal.py:19-30`.

### Cada consumidor da escolha

- Estado, contagem e objeto `holerite` da linha. `app/holerite/views.py:305-312`.
- Data do filtro de aviso/publicação. `app/holerite/views.py:407-411`.
- Chips, quantidade filtrada e total a enviar. `app/holerite/views.py:455-472,501-528`.
- Data do próximo lembrete na linha que falhou. `app/holerite/views.py:320-333`.
- Datas, estado e botão de abrir PDF. `app/templates/holerite/_celula_lista.html:129-148`.
- Seleção de envio e reenvio. `app/holerite/views.py:553-584,614-618,739-746`.
- IDs gravados para envio em processo separado. `app/holerite/views.py:635-642`, `app/holerite/management/commands/enviar_holerites_em_lote.py:58-70`.
- Maço de PDFs. `app/holerite/views.py:927-938`.
- Relatório e lista de entrega, incluindo datas e QR do documento escolhido. `app/holerite/views.py:996-997,1013-1045`.
- Barra, quadrinhos e atualização depois do envio. `app/holerite/views.py:75-82,152-157,186-191,238-242,801-812`.

Todos esses consumidores recebem a cura mudando a escolha na origem.

### Texto exato para acrescentar à L3

Inserir após o parágrafo inicial de `app/docs/LEIS-UI.md:32-33`, conforme a emenda expressa do aval, `x_1_aval.txt:8`.

> A precedência da L3 vale dentro de cada recibo. Entre recibos da mesma pessoa,
> empresa da folha e mês civil, manda o primeiro sem ciência, na ordem de `seq`.
> Se todos estiverem assinados, manda o primeiro; se nenhum estiver assinado,
> também manda o primeiro. O estado, a linha, o envio e a conta de quem tem
> canal usam esse mesmo recibo.

## 3. HL26 — escritor único da entrega

Hoje existem dois fatos distintos:

| Fato | Escritores atuais | Significado |
|---|---|---|
| `SESSAO_ENTREGUES` | `views.py:1265-1267,1447-1449` | Entrega naquela sessão |
| `visto_em` | `views.py:1270-1274`, `api/views.py:1280-1281` | Primeira abertura pelo titular, persistente |

Referências completas em `app/holerite/views.py:1253-1274,1433-1449`, `app/api/views.py:1273-1281`, `app/holerite/models.py:134-137`.

A solução cabe em `_carimbar_entrega` acrescentando um parâmetro que controle a escrita na sessão. Visualizador e download web usam o comportamento de sessão existente. O download da API chama o mesmo escritor com esse parâmetro desligado. Preservar o teste de titularidade e o `UPDATE` condicionado a `visto_em__isnull=True`. `app/holerite/views.py:1265-1274,1315-1316`, `app/api/views.py:1277-1285`.

A API aceita JWT e autenticação por sessão já existente. O teste da mudança precisa incluir uma requisição JWT sem cookie, pois os selos atuais usam `force_login`. `app/config/settings/base.py:33-45,57`, `app/holerite/tests/test_selo_api_ciencia.py:80-85`.

### Quem lê os carimbos

| Leitor | Efeito esperado |
|---|---|
| `app/holerite/views.py:1478-1480` — prova de entrega | Download web do titular passa a sobreviver ao encerramento da sessão. |
| `app/holerite/views.py:1200` — Meus holerites | Botão de ciência continua disponível depois de novo login. |
| `app/holerite/views.py:1503` — ciência web | Aceita a prova persistente gravada pelo download. |
| `app/api/views.py:1321` — ciência aplicativo | Pode ler a entrega web do mesmo titular. |
| `app/holerite/matriz.py:474-475` — estado | Recibo baixado ainda sem ciência passa a `lido`. |
| `app/templates/holerite/_celula_lista.html:139` — linha | Passa a exibir a data do primeiro visto. |
| `app/holerite/servicos.py:103-105` — reenvio | Passa a pular o recibo já baixado. |

### O lembrete que efetivamente deixa de sair

**É o reenvio pelo DP, com `so_nao_lidos=True`.** A porta `reenviar_filtro` passa essa opção ao serviço e ao job. O serviço incrementa `ja_leu` e pula o recibo com `visto_em` preenchido. A trava restante é de 24 horas. `app/holerite/views.py:734-746`, `app/holerite/servicos.py:103-108`, `app/holerite/tests/test_selo_verbos.py:125-150`.

Há uma diferença relevante no aviso do aval. O lembrete automático de **ciência** continua elegível mesmo após a leitura, porque exige ausência de assinatura, intervalo, teto e token FCM. Também existe o caminho de recuperação do token que voltou. Nenhum dos dois consulta `visto_em`. `app/holerite/management/commands/lembrar_holerites.py:35-56,77-84`.

O catálogo ainda declara que esse comando roda sob ordem, aguardando definição de horário. Sua execução efetiva em produção está [nao verificado]. `app/config/crons.py:1517`.

Portanto, a frase comprovável para o AVISO é **“Quem baixou pelo site deixará de receber o reenvio de holerite não lido.”** `app/holerite/servicos.py:80-82,103-105`.

## 4. HL28 — ciência por uma função só

### Recusas atuais, na ordem

| Ordem | Site | Aplicativo |
|---|---|---|
| 1 | Login obrigatório. `app/holerite/views.py:1483` | Autenticado por DRF. `app/api/views.py:1288-1289` |
| 2 | Apenas POST. `app/holerite/views.py:1484` | Apenas POST. `app/api/views.py:1288` |
| 3 | Documento inexistente, `Http404`. `app/holerite/views.py:1496` | 404, `{"erro": "Holerite não encontrado."}`. `app/api/views.py:1311-1313` |
| 4 | 403, `A ciencia e ato do titular.` | Mesmo 403 e mesma frase |
| 5 | 409, `Abra o holerite antes de confirmar a ciencia.` | Mesmo 409 e mesma frase |

As recusas de titularidade e entrega estão em `app/holerite/views.py:1497-1506` e `app/api/views.py:1314-1324`. As diferenças de formato e autenticação pertencem às portas.

A função comum deve receber o holerite carregado, o request e a indicação da origem. Ela resolve titularidade, prova de entrega, IP, aparelho, `get_or_create` e a trilha. As portas continuam devolvendo seus próprios formatos de resposta. `app/holerite/views.py:1497-1526`, `app/api/views.py:1314-1343`.

Preservar os seguintes contratos:

- IP obtido e normalizado da mesma forma nos dois caminhos e User-Agent limitado a 240 caracteres. `app/holerite/views.py:1507-1514`, `app/api/views.py:1325-1331`.
- Site: `Ciencia do holerite %s (%02d/%s) confirmada pelo titular.` `app/holerite/views.py:1517-1522`.
- Aplicativo: `Ciencia do holerite %s (%02d/%s) confirmada pelo titular no app.`, incluindo `'via': 'api'` em `depois`. `app/api/views.py:1334-1341`.
- Sucesso AJAX web e API: `ok`, `criada`, `assinado_em`. Sucesso web comum: redirect para `holerite:meus`. `app/holerite/views.py:1523-1526`, `app/api/views.py:1342-1343`.

### Duas assinaturas simultâneas

A proteção já existe. `AssinaturaHolerite.holerite` é `OneToOneField`. A unicidade, combinada com `get_or_create`, permite uma única assinatura por recibo. Somente a chamada que recebe `criada=True` emite a trilha. `app/holerite/models.py:192-202`, `app/holerite/views.py:1510-1517`, `app/api/views.py:1328-1334`.

A prova concorrente precisa verificar uma assinatura, uma trilha e o mesmo instante retornado pelas duas portas. A trilha atualmente usa `evento` em regime de melhor esforço. A unicidade física no banco de produção e o comportamento diante de falha de auditoria estão [nao verificado]. `app/core/observ.py:94-110,137-153`.

## 5. Models, dinheiro e folha

**É possível fazer o lote sem tocar `models.py`, `app/folha/`, motor ou migrations.**

Os campos e a unicidade necessários já existem. `app/holerite/models.py:134-137,192-202`.

O juiz da competência fechada para a célula consulta a existência do holerite cujo lote foi publicado. Os carimbos de leitura e ciência ficam fora desse predicado. `app/folha/export.py:792-803`.

Apesar disso, o rito de pouso é de mão única por tocar holerites. `CLAUDE.md:163-164`. Vale a leitura final com APROVA-DIFF expressamente pedida pelo aval. [nao verificado]

## 6. Outros leitores, documentos e testes [nao verificado]

- Histórico individual do DP e listagem do aplicativo mostram recibos individualmente. A escolha da gaveta fica restrita à visão logística. `app/holerite/views.py:1101-1109`, `app/api/views.py:1222-1242`.
- Confirmação do DP conta assinaturas de documentos. Sua unidade continua sendo o documento. `app/holerite/views.py:1539-1550`, `app/templates/holerite/confirmacao.html:28-32`.
- Comprovante e verificação pública leem a assinatura específica. A assinatura mantém seu identificador, data, IP e aparelho. `app/holerite/views.py:849-868,894-913`, `app/holerite/models.py:192-202`.
- Link temporário entrega o PDF e deixa trilha própria. Sua utilização como prova de primeiro visto exige decisão específica. `app/holerite/views.py:1388-1409`.
- A substituição preserva a ciência antiga. `app/holerite/models.py:138-158`, `app/holerite/servicos.py:65-70`.
- Robô do chat consumidor destes campos e implementação do cliente nativo estão [nao verificado].

### Quais testes atuais caem? [nao verificado]

Pela leitura, não encontrei expectativa existente que deva cair com a regra aprovada. Execução dos testes [nao verificado]. [nao verificado]

Especialmente:

- `test_selo_badge_viaja.py:93-112` já possui dois recibos sem assinatura, o primeiro avisado e o segundo sem aviso. Seu resultado deve continuar exatamente igual, inclusive o total a enviar de 2 e o texto do botão. `app/holerite/tests/test_selo_badge_viaja.py:256-260`.
- O orçamento da barra permanece em três consultas. `app/holerite/tests/test_selo_barra_drawer.py:74-97`.
- A leitura pelo titular deve preservar o primeiro visto, e o gestor continua sem carimbar leitura alheia. `app/holerite/tests/test_selo_matriz_dp.py:203-225`.
- Os selos de ciência web e API continuam cobrando titularidade, prova, idempotência e trilha. `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:63-144`, `app/holerite/tests/test_selo_api_ciencia.py:63-120`.
- O reenvio continua pulando quem leu e respeitando a trava. `app/holerite/tests/test_selo_verbos.py:125-150`.

---

## 7. BRIEF pronto para o construtor

**OBRA** PIRAMIDE-DOS-JUIZES — lote 3.

**Padrão** Single Writer Principle, juiz único e escritor único. `app/docs/GLOSSARIO.md:12`, `CLAUDE.md:14-16,26-30`.

**Escopo** Cinco lugares HL07, HL26 e HL28, mais a emenda da L3. Teto de 50 linhas de produto, 90 de teste e duas voltas. Fonte: anexo `x_1_aval.txt:8,22`. [nao verificado]

### leitores:

```text
app/holerite/matriz.py:154 — matriz histórica, pessoas distintas sem ciência.
app/holerite/matriz.py:262 — estado escolhido para a barra.
app/holerite/matriz.py:472 — precedência dos fatos no recibo.
app/holerite/views.py:306 — estado e contagem da gaveta.
app/holerite/views.py:309 — recibo da linha.
app/holerite/views.py:409 — data do filtro.
app/holerite/views.py:583 — seleção dos recibos para ações.
app/holerite/views.py:635 — alvo e corte do job.
app/holerite/views.py:804 — atualização da barra.
app/holerite/views.py:931 — maço de PDFs.
app/holerite/views.py:1014 — relatório e lista de entrega.
app/holerite/views.py:1027 — QR do documento selecionado.
app/holerite/views.py:1200 — disponibilidade do botão de ciência.
app/holerite/views.py:1478 — prova de entrega.
app/holerite/views.py:1549 — relatório de assinaturas.
app/holerite/servicos.py:103 — dispensa de reenvio por visto.
app/holerite/management/commands/lembrar_holerites.py:77 — lembrete de ciência.
app/api/views.py:1229 — assinatura apresentada ao aplicativo.
app/api/views.py:1321 — prova de entrega na API.
app/core/canal.py:19 — juiz do canal de push.
app/templates/holerite/_celula_lista.html:138 — data, estado e PDF da linha.
app/templates/holerite/meus.html:30 — botão de ciência.
app/folha/export.py:797 — existência de holerite publicado.
```

### escritores:

```text
app/holerite/views.py:1253 — escritor existente dos carimbos, destino do HL26.
app/holerite/views.py:1447 — escritor de sessão a substituir.
app/api/views.py:1280 — escritor de visto a substituir.
app/holerite/views.py:1510 — gravação de ciência a extrair como função comum.
app/api/views.py:1328 — gravação duplicada de ciência a retirar.
app/core/observ.py:94 — escritor existente da trilha.
app/holerite/servicos.py:113 — aviso do recibo efetivamente selecionado.
```

### decisoes:

- **H-1.** Recibos seq. 1 assinado e seq. 2 sem ciência produzem uma pessoa sem ciência na matriz, barra e gaveta, com seq. 2 na linha. `app/holerite/matriz.py:154-160,262`, `app/holerite/views.py:299`.
- **H-2.** Com dois recibos sem ciência, permanece o estado do primeiro na ordem atual; com todos assinados, permanece o primeiro. `app/holerite/views.py:265-299`, anexo `x_1_aval.txt:8`.
- **H-3.** Se o segundo recibo escolhido pertence a uma pessoa com Web Push ativo, ela aparece como alcançável, e o envio carimba esse segundo recibo. `app/core/canal.py:12-30`, `app/holerite/views.py:305,583`, `app/holerite/servicos.py:113-114`.
- **H-4.** Abrir ou baixar pelo site como titular grava o primeiro visto e a entrega na sessão, preservando a data em nova abertura. `app/holerite/views.py:1253-1274`.
- **H-5.** Baixar pelo aplicativo autenticado como titular grava o mesmo primeiro visto sem criar sessão ou cookie. `app/api/views.py:1273-1285`, `app/holerite/views.py:1270-1274`.
- **H-6.** Gestor conferindo recibo alheio deixa `visto_em` vazio. `app/holerite/views.py:1270-1274`.
- **H-7.** Recibo já baixado pelo titular fica fora do reenvio de não lidos e soma um em `ja_leu`. `app/holerite/servicos.py:103-105`.
- **H-8.** Ciência exige titularidade e prova de entrega nas duas portas; faltando uma delas, devolve respectivamente 403 ou 409. `app/holerite/views.py:1497-1506`, `app/api/views.py:1314-1324`.
- **H-9.** Ciência simultânea ou repetida produz uma assinatura, preserva os dados da primeira e emite uma trilha com a frase da porta que criou a assinatura. `app/holerite/models.py:192-202`, `app/holerite/views.py:1510-1526`, `app/api/views.py:1328-1343`.

### Testes vermelhos [nao verificado]

Vermelhos previstos pela inspeção, a evidenciar antes da cura.

- **T1:** marcar o primeiro dos dois recibos da fixture como assinado e cobrar matriz, barra, gaveta e envio do segundo recibo, incluindo o canal Web Push e o custo fixo. Base em `app/holerite/tests/test_selo_badge_viaja.py:93-112,234-260`.
- **T2:** baixar diretamente pelo site, confirmar `visto_em` persistido, reiniciar a sessão e comprovar que a ciência continua disponível. Base em `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:74-96`.
- **T3:** baixar pelo site e executar o reenvio de não lidos, esperando zero pushes para aquele recibo e `ja_leu=1`. Base em `app/holerite/tests/test_selo_verbos.py:125-138`.
- **T4:** selo estrutural que conte os escritores de `visto_em`, da sessão de entrega e de `AssinaturaHolerite.objects.get_or_create`, esperando um de cada. Locais atuais em `app/holerite/views.py:1265-1274,1447-1449,1510`, `app/api/views.py:1280,1328`.

**Testes de preservação:** primeiro visto imutável, gestor sem visto, API JWT sem cookie, duas portas com as recusas exatas, trilha com frase e origem exatas e concorrência entre web e API com conexões independentes. Base em `app/holerite/tests/test_selo_matriz_dp.py:203-225`, `app/holerite/tests/test_selo_api_ciencia.py:63-120` e precedente concorrente `app/core/tests/test_ia_botoes_da_proposta.py:166-186`.

### Oito defeitos a plantar

| Mutante | Teste que pega | [nao verificado]
|---|---|
| 1. Gaveta volta a escolher o primeiro recibo sempre. | T1 — estado e recibo da linha. |
| 2. Barra volta a escolher o primeiro recibo sempre. | T1 — barra contra matriz. |
| 3. Se ambos estiverem sem ciência, escolher o último. | `test_selo_badge_viaja.py:129-139,256-260`. |
| 4. Pendurar o Web Push no primeiro recibo mesmo escolhendo o segundo. | T1 — custo fixo no caso Web Push. | [nao verificado]
| 5. Mostrar o segundo, mas enviar pelo primeiro. | T1 — conferir os carimbos dos dois recibos. |
| 6. Download web volta a gravar somente a sessão. | T2 e T3. |
| 7. Download da API passa a escrever na sessão. | Teste JWT sem cookie. | [nao verificado]
| 8. Reintroduzir o `get_or_create` próprio da API. | T4 — escritor duplicado. |

### Estimativa de linhas que entram

Estimativa de planejamento, diff ainda [nao verificado].

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/holerite/matriz.py` | 8 | |
| `app/holerite/views.py` | 25 | |
| `app/api/views.py` | 7 | |
| `app/docs/LEIS-UI.md` | 5 | |
| `app/holerite/tests/test_selo_badge_viaja.py` | | 24 |
| `app/holerite/tests/test_selo_matriz_dp.py` | | 10 |
| `app/holerite/tests/test_selo_hb_ciencia_e_ato.py` | | 10 |
| `app/holerite/tests/test_selo_api_ciencia.py` | | 34 |
| `app/holerite/tests/test_selo_verbos.py` | | 10 |
| **Total** | **45/50** | **88/90** |

A economia vem de extrair o corpo existente de ciência, conservando suas linh

[truncado em 20000 de 24812 caracteres]

## 02/01 01:11 · sessao b9103a05f0be · - · - · origem=Ronald (tmux)

NC4 confirmado na cópia.

- A seleção canônica segue `respondida_em, pk`, com teto de 200. A apresentação segue `data_evento, pk`. A API deve preservar essa apresentação e devolver as referências canônicas separadamente. `app/chamados/juizes.py:1998-2003`, `app/chamados/services/validacao.py:1583-1611`, `app/chamados/views_cobrar.py:397-414,470-478`.
- Os dois lugares do robô ainda refazem a conta. `mensageria/nucleo/ferramentas.py:176-221,1526-1545`. O código está na cópia, embora o serviço tenha implantação própria. `docker-compose.mensageria.yml:2-14`.
- A proposta sem referências não chega ao executor. `mensageria/nucleo/views.py:154-158`, `app/core/views_ia.py:137-162`.
- Preservar o detalhe antigo usando delta previamente calculado uma única vez e apenas no caminho da API. A Central mantém o cálculo sob demanda. `app/chamados/services/validacao.py:1505-1548,1586-1599`, `app/chamados/juizes.py:2165-2211,2271-2288`.
- Para 200 perguntas de hora com fallback à grade, há 400 chamadas a delta hoje e 200 depois. Com escala e tipo acessados, o trecho faz 800 consultas hoje e 400 depois. Sem escala, 400 e 200. O total do endpoint depende das perguntas e da situação de cada uma, portanto está [nao verificado]. `app/chamados/juizes.py:2117-2141,2165-2185`.
- Estimativa NC4 de 24–30 linhas de produto [nao verificado]. Ajustar o teste de ordem existente e as duas famílias de testes de mensageria. `app/chamados/tests/test_fila_validar_lote.py:465-520`, `mensageria/nucleo/tests/test_proposta_lote.py:30-88`, `mensageria/nucleo/tests/test_contagem_do_lote.py:9-22`.

Nenhuma escrita realizada.

## 02/01 01:10 · sessao 5b44b90aa7c8 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutantes e suíte, seguido do Opus verificador | onde: app/ponto/calculador/he_diaria.py:169

Diff entregue na cópia, dentro dos dois tetos. Sintaxe dos seis arquivos verificada. Resultado da suíte e dos mutantes [nao verificado]. [nao verificado]

## Q-1 a Q-8

| Decisão | Construção |
|---|---|
| Q-1 | Desconta a entrada já excluída e prioriza a retenção das pontas efetivamente trabalhadas. `app/ponto/calculador/he_diaria.py:169` |
| Q-2 | O descanso do horista recebe somente os trechos físicos retidos. `app/ponto/calculador/noturno.py:117` |
| Q-3 | Retira a pausa indenizada antes de calcular a espera do feriado. Conserva a causa da consulta quando a indenização é indeterminada. `app/ponto/calculador/he_diaria.py:105` |
| Q-4 | Transporta a espera por rubrica, incluindo a parte noturna e sua eventual indeterminação. `app/ponto/calculador/he_diaria.py:174`, `app/ponto/calculador/fechamento.py:63` |
| Q-5 | Conserva a causa literal `decisão indisponível` na semana. `app/ponto/calculador/ajustes_semanais.py:81` |
| Q-6 | Vizinhos examinados abaixo. |
| Q-7 | Cinco REDs acrescentados nas classes `TestCase` existentes. `app/ponto/tests/test_v3_ajustes_semanais.py:126`, `app/ponto/tests/test_o280_fechamento.py:193` |
| Q-8 | A retenção fracionada conserva a precisão já utilizada por `sobra`. `app/ponto/calculador/he_diaria.py:64`, `app/ponto/calculador/he_diaria.py:171` |

## RED-CERTO

Vermelhos esperados na BASE, conforme leitura do código e ensaio x_7. Execução nesta cópia [nao verificado].

| RED | Vermelho na BASE | Resultado pela regra |
|---|---|---|
| Q-1 | 60 autorizados | 5 × 528 − 2.520 = **120** |
| Q-1, saída tardia | 60 autorizados | 180 de excedente − 60 retidos = **120** |
| Q-1, noturno | 214,286 autorizados | 282,857 − 60 = **222,857** |
| Q-1, partido | 12 autorizados | 480 + 4 × 528 − 2.520 = **72** |
| Q-2 | 390 de descanso | 2.400 ÷ 6 = **400** |
| Q-3 | 540 à espera | 540 − 60 = **480** |
| Q-4 | Zero de espera noturna | **60**; na convenção, 120/120 e 60/60 |
| Q-5 | `duvida` | **`consulta`**, porque o piso pode ser 15 ou 60 |

Testemunhas dos REDs Q-1 e Q-2 em `app/ponto/tests/test_v3_ajustes_semanais.py:126` e `:143`. Q-3 a Q-5 em `app/ponto/tests/test_o280_fechamento.py:193`, `:200` e `:210`.

## Q-6 — Vizinhos

Contas conferidas por leitura. Execução [nao verificado].

| Vizinho | Conta e comportamento esperado |
|---|---|
| 12x36 | 14 × 660 = 9.240 minutos. Feriado com dobra de 660. Ciclo permanece fora da apuração semanal. `app/ponto/tests/test_o280_fechamento.py:86`, `app/ponto/calculador/ajustes_semanais.py:19` |
| Folga trabalhada recusada | 2.520 + 240 − 2.520 − 240 = **0** de HE semanal. `app/ponto/calculador/he_diaria.py:101` |
| Duas jornadas | Controle existente: 630 + 420 = 1.050 trabalhados, sendo 300 noturnos na segunda jornada. Em composição com 60 de HE noturna pendente e 240 de folga pendente, cada rubrica recebe sua própria quantidade. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:136`, `app/ponto/calculador/noturno.py:118` |
| Entrada recusada e saída sem decisão | 180 − 60 efetivamente retidos = **120** de HE semanal autorizável. A porta de origem fornece uma única decisão por dia. Se decisões distintas forem artificialmente injetadas na mesma jornada, permanece a limitação preexistente da espera diária agrupada. `app/ponto/calculador/pausa_janela.py:59`, `app/ponto/calculador/he_diaria.py:87` |
| Hora reduzida na convenção | Para 60 minutos noturnos adicionais, a régua legal retém 60 × 8/7 = 68,571 minutos legais, correspondentes a 60 de relógio. `app/ponto/calculador/he_diaria.py:136`, `app/ponto/calculador/he_diaria.py:174` |
| Espera zero | HE50 = HE100 = 0. A condição com `sobra` encerra a expressão antes da divisão. `app/ponto/calculador/he_diaria.py:174` |

Ajustei a troca ensaiada para transportar as esperas por rubrica desde a origem. Isso evita que, num dia com duas jornadas, a espera noturna normal seja transportada enquanto seu total fique atribuído à folga. `app/ponto/calculador/he_diaria.py:77`, `app/ponto/calculador/noturno.py:118`, `app/ponto/calculador/fechamento.py:63`.

## Mutantes a plantar

| Decisão | Arquivo:linha | Trecho literal → troca |
|---|---|---|
| Q-1 | `app/ponto/calculador/he_diaria.py:169` | `retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))` → `retido = sem_aval` |
| Q-2 | `app/ponto/calculador/noturno.py:117` | `for t in h.retidos` → `for t in _retidos(trabalho,janela,h.pendente_min)` |
| Q-3 | `app/ponto/calculador/he_diaria.py:107` | `trechos = _fora(trabalho,_pausa(trabalho,intra.indenizado,janela)) if feriado else trabalho` → `trechos = trabalho` |
| Q-4 | `app/ponto/calculador/he_diaria.py:177` | `pendente_noturna=espera_noturna` → `pendente_noturna=(0,0)` |
| Q-5 | `app/ponto/calculador/ajustes_semanais.py:81` | Apagar o `if (n.semana is None or n.pendente_min is None) and any('decisão indisponível' in causa for causa in n.nao_decide.values()):` e seu `causas.append('decisão indisponível')`. |
| Q-6, prioridade das pontas | `app/ponto/calculador/he_diaria.py:170` | `pontas = _retidos(_dentro(livres,ponta),janela,retido,fator)` → `pontas = ()` |

Certificação da morte de cada mutante [nao verificado].

## Teto conferido pelo `git diff --numstat`

| Arquivo | Adições |
|---|---:|
| `he_diaria.py` | 22 |
| `noturno.py` | 5 |
| `fechamento.py` | 6 |
| `ajustes_semanais.py` | 2 |
| **Produto** | **35/35** |
| `test_v3_ajustes_semanais.py` | 22 |
| `test_o280_fechamento.py` | 21 |
| **Testes** | **43/45** | [nao verificado]

`git diff --check` limpo. Novos `except` e `fallback` no diff: **0 e 0**, conforme os quatro arquivos de produto acima.

Propriedades de repetição, ordem das batidas, soma das partes e independência do previsto conservadas nos controles existentes. `app/ponto/tests/test_o280_fechamento.py:63`, `:214`. Execução [nao verificado].

**LEI-AKITA:** origem=app/ponto/calculador/he_diaria.py:169, testemunha=trechos do trabalho e causa julgada, RED=app/ponto/tests/test_v3_ajustes_semanais.py:126 e app/ponto/tests/test_o280_fechamento.py:193, quem-mais-le=semana, mês, lavratura e diff_calculador, juizes novos=0, padrao=Single Source of Truth.

## 02/01 01:10 · sessao 2fb4e496fb20 · - · - · origem=Ronald (tmux)

AP20 segue aberto. A API serve as opções gravadas, filtrando somente `OUTRO_MOTIVO` em dicionários do tipo hora. O juiz já valida todos os tipos e é consultado antes e depois da trava. `app/api/views.py:2520-2540`; `app/chamados/services/disputa_emissao.py:1616-1659,1686`.

| Tipo | Regra da porta |
|---|---|
| Escolha | Resposta igual à opção textual ou ao `valor` do dicionário. `disputa_emissao.py:1621-1625` |
| Hora | Aceita escapes do catálogo e formato HH:MM. Recusa `OUTRO_MOTIVO`. `disputa_emissao.py:1627-1634` |
| Posto e escala | Converte resposta em inteiro e compara aos IDs das opções. `disputa_emissao.py:1638-1645` |
| Data e hora | Valida o prefixo AAAA-MM-DD HH:MM. O catálogo não oferece opções nessa pergunta. `disputa_emissao.py:1635-1637`; `app/chamados/catalogo/perguntas.py:118-121` |

Construção estimada em 10–12 linhas de produto e 25–30 de teste [nao verificado]. Criar o filtro junto ao juiz, conservar objetos e ordem, extrair o ID dos dropdowns ou valor das demais opções, normalizar como o POST e consultar a guarda. Manter a casca local da API com retorno imediato para opções vazias, preservando os testes AST isolados. `app/api/views.py:2629-2639`; `app/chamados/tests/test_ordem_historico_resolver.py:20,29-45`; `app/ponto/tests/test_resolver_passa_na_frente.py:225-240,292`.

O APK está em outro repositório. `app/docs/CORTES.md:1959`. Formato JSON e URL permanecem compatíveis pela proposta. O funcionamento no APK instalado está [nao verificado].

## 02/01 01:10 · sessao 4356a55db884 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: RED do lote 2 | onde: app/docs/LEIS-UI.md:39

**a) Regras vivas**

- O aval atende à L2 e à L4 da UI. A decisão fica na view e o template consome a resposta. app/docs/LEIS-UI.md:23-49.
- A reabertura parcial da P4 está expressamente emendada no x_3. app/docs/CORTES.md:647.
- O rito proposto respeita as regras de construção, verificação e pouso. CLAUDE.md:150-178. [nao verificado]

**b) Os quatro lugares cobram `editar_ferias`**

- Novo período — app/ferias/views.py:134.
- Agendar — app/ferias/views.py:290.
- Cancelar — app/ferias/views.py:350.
- Criar primeiro período — mesma porta do Novo período, app/ferias/views.py:134.

**c)** A L-9 corresponde ao aval, inclusive o Pronto e os cenários com e sem período. x_1_aval.txt:2-6 e x_4_pedido_ao_construtor.md:57-59, conforme anexos fornecidos.

**d) Observações**

1. O link Voltar para Férias também leva a uma porta que exige `ver_ferias`. app/templates/ferias/saldo.html:92, app/ferias/views.py:25.
2. O teste citado no x_4 verifica a ausência do atalho, sem abrir o próprio saldo. app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:39.
3. O selo de front deve cobrir as duas cascas ou provar pelo grafo de includes. .claude/skills/front-ui/SKILL.md:16.
4. O aviso informa 751 contas, mas 26 + 719 somam 745. As seis restantes estão [nao verificado].
5. Os anexos foram lidos pelo texto fornecido. Seu registro na cópia e o hash Git estão [nao verificado].

## 02/01 01:09 · sessao 47613ea926bb · - · - · origem=Ronald (tmux)

**AP28 — achado.** `_cadastro_incompleto` reconhece somente código nulo ou vazio literal. O juiz considera vazio também o texto sem conteúdo após `strip()`. `app/api/views_mensageria.py:1289-1310`, `app/colaboradores/services/cadastro.py:50,84-97`.

**Construção estimada em cinco linhas de produto.** Reutilizar `pendencias_do_colaborador`, selecionar os colaboradores com pendência `codigo_folha`, contar a lista resultante e apresentar os primeiros 20 na ordem atual de empresa e nome. Preservar o recorte de ativos, não isentos, das empresas visíveis. `app/api/views_mensageria.py:1292-1310`, `app/colaboradores/services/cadastro.py:84-97`.

**RED estimado em nove linhas de teste.** Reutilizar a fixture existente e conferir quantidade e lista para código vazio, espaços, tabulação, código numérico preenchido e código não numérico preenchido. Somente os três primeiros são pendência de preenchimento. `app/api/tests/test_api_mensageria_pend_cadastro.py:43-74`, `app/colaboradores/services/cadastro.py:53-60,84-97`.

O endpoint distinto `cadastro-pendente/` já consulta o juiz. `app/api/views_mensageria.py:1717-1735`, `app/colaboradores/services/cadastro.py:109-140`.

O contrato JSON permanece igual. O robô recebe e repassa os blocos completos. `mensageria/nucleo/core_client.py:419-421`, `mensageria/nucleo/ferramentas.py:1361-1375`.

A decisão está coberta pela L-002, L-110 e L1/L2 da UI. Nenhuma pergunta nova de lei. `app/docs/LEIS.md:60,138`, `app/docs/LEIS-UI.md:12-29`.

O passivo da guarda nesta cópia ainda contém FE05, que pertence ao lote de férias. `app/core/juizes.py:2126-2131`.

## 02/01 01:09 · sessao 4c1d46c07eda · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: prova r_validar2 e preparar a sonda antes da subida | onde: app/ponto/services/geofence.py:474

**1–2. Leitura anterior e decisões**

- Bloqueio 1: vai à fila por decisão expressa de R-4. A corrida na leitura continua possível. app/core/views_gestao_campo.py:139,158
- Bloqueio 2 e R-2: curados. A segunda transferência ocorre fora da transação desfeita pelo 404. app/core/tests/test_gestao_campo.py:319-329
- Bloqueio 3 e R-3: curados. Comprovante adulterado e sem assinatura têm teste próprio. app/core/tests/test_gestao_campo.py:311-317
- R-1: cumprida. Idade em períodos de 24 horas, com comentário e teste correspondente. app/ponto/services/geofence.py:123-124
- R-4: cumprida pelo diff fornecido. Comparação independente com o commit anterior [nao verificado]. [nao verificado]

**3–4. Dias e janela**

- Sim. Batidas com idades de 86.399, 86.401 e 172.801 segundos ocupam três períodos. Dois segundos depois, ocupam dois. O POST refaz a conta e pode pedir nova conferência. app/ponto/services/geofence.py:124-128; app/core/views_gestao_campo.py:182-195
- Os extremos são inclusivos. Idade zero entra no período 0. Exatamente 720 horas entra no período 30. Depois desse instante, sai da janela. app/ponto/services/geofence.py:108-114
- Sim, dentro do mesmo dia civil em Brasília. A nova expressão subtrai 30 dias da data local. Com UTC−3 constante, ambas as expressões dão a mesma data. app/ponto/services/geofence.py:111; app/config/settings/base.py:95-97
- O teste cruza a meia-noite com minutos de diferença. A classificação por calendário produziria três dias onde existem dois períodos. app/ponto/tests/test_lugar_da_equipe.py:24-26,56-61

**5–6. Provas**

- v14 deve cair pelo motivo certo: a primeira assinatura adulterada conserva as coordenadas válidas. Sem a conferência, grava e falha a exigência do aviso. app/core/tests/test_gestao_campo.py:314-317; app/core/views_gestao_campo.py:185-195
- v2 deve cair no POST: retirada a segunda conferência do dono, retorna 302 em vez de 404. app/core/tests/test_gestao_campo.py:325-326; app/core/views_gestao_campo.py:179-198
- Nenhuma conferência foi retirada nas junções apresentadas. app/core/tests/test_gestao_campo.py:300-359; app/ponto/tests/test_lugar_da_equipe.py:34-85
- Resultado dos defeitos plantados e da catraca [nao verificado].

**7. Medida obrigatória antes da subida**

- Obter `ids, _ = recorte_gestao_campo(usuario)` e os postos por `postos_e_donos(ids)`. Chamar `lugares_da_equipe(postos, timezone.now())` e contar os resultados por `caso`. app/colaboradores/services/estrutura.py:454; app/core/views_supervisao_campo.py:24; app/ponto/services/geofence.py:105
- Para cada posto em a/b, usar o queryset do evento e `reavaliar_chamados_geofence(qs, aplicar=False, posto_editado=pk)`. app/ponto/signals.py:343-347
- **Pendência da sonda:** essa função ainda relê as coordenadas do banco. Falta uma entrada para o pino proposto em memória. O retorno seco conta perdas de premissa, sujeitas ainda às recusas do encerramento. app/ponto/services/geofence.py:474,489-524
- Cronometrar dez chamadas GET de `gestao_campo_postos(request)` com usuário habilitado, incluindo renderização, e calcular a mediana. app/core/views_gestao_campo.py:133-148
- Quantidades e tempos em produção [nao verificado].

**8. Tetos**

- Pelas adições do patch fornecido, **158/190 produto e 210/210 teste**. Teto respeitado. `git diff --numstat HEAD~1` [nao verificado]. [nao verificado]

**9. Mensagem do commit** [nao verificado]

- Validação pelo supervisor, mediana, períodos de 24 horas, releitura do dono e gravação exclusiva das coordenadas: corretos. app/core/views_gestao_campo.py:173-193; app/ponto/services/geofence.py:124-148
- Corrigir a descrição do mapa: no caso b há um ponto e nenhuma distância. O quadro c também existe, sem botão. app/templates/core/gestao_campo.html:25-40
- Precisar o limite de 50 m: a distância é inteira. app/ponto/services/geofence.py:102; app/core/views_gestao_campo.py:188
- «Nenhum pino anda sem o toque» precisa ressalvar a edição pela central. app/colaboradores/views.py:1050-1072
- Caso de origem e trilha cobertos nas duas cascas. Execução [nao verificado]. app/core/tests/test_smoke_validar_posto.py:25-53
- Exclusividade histórica da central e metadados de autoria [nao verificado].

**Fila (4):** corrida de leitura, histórico incompleto, arredondamento da distância e formulário antigo da central. app/core/views_gestao_campo.py:139; app/ponto/services/geofence.py:109,102; app/colaboradores/views.py:1071. A subida ainda depende da medida exigida pelo aval.

## 02/01 01:00 · sessao 800a78c6ca7f · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: abrir ultima volta da 11a e reservar item (2) ao lote 5 | onde: CLAUDE.md:195 [nao verificado]

**a) Conferência por item**

- (1) VERDE. A volta expressamente autorizada respeita o escopo literal do aval. Esgotado o teto, guarda com AVISO. CLAUDE.md:28,277–281. [nao verificado]
- (2) VERDE. Perguntas distintas justificam autoridades distintas. app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24,38.
- Os dois avisos devem baixar como RESPONDIDA. .claude/skills/paradas-e-avais/SKILL.md:53.

**b) Teto e alcance**

- Correto: uma volta, 35 linhas de produto e 45 de teste entrando, sem folga adicional. Totais máximos de 255 e 290. Anexos x_1:1 e x_2:2. [nao verificado]
- O horista do c78 cabe expressamente na autorização do primeiro defeito. Anexo x_2:1.
- A 11b e a 12 seguem conforme x_4, depois da leitura verde da 11a. A 13 permanece fechada. Anexo x_4:15–18. [nao verificado]

**c) Registro dos juízes**

- Cumpre o aval: `data_do_chamado` responde pela data declarada e `dia_do_fato` pelo dia a que o chamado se refere. app/chamados/catalogo/modulos.py:241–247; app/chamados/juizes.py:92–103.
- São duas funções existentes. Documentar suas perguntas não cria predicado novo. app/core/juizes.py:301,1460.

**d) Leis das quatro curas**

1. Entrada recusada e horista: L-097, F9-6 e Portaria 2.041, art. 11, §4. app/docs/LEIS.md:117; app/docs/CORTES.md:4989,4997–5002.
2. Feriado sem duplicar pausa indenizada: L-031 e L-095. app/docs/LEIS.md:79–80,115; app/ponto/tests/test_v3_he_diaria_dos_julgados.py:76–83.
3. Espera noturna: L-035, L-097 e F7-N. app/docs/LEIS.md:85,117; app/docs/CORTES.md:4991.
4. Consulta indisponível: L-097 distingue consulta ausente de consulta vazia. O próprio carregador preserva essa distinção. app/docs/LEIS.md:117; app/ponto/calculador/dia_e_pares.py:93–100; anexo x_4:7.

Nenhuma das quatro curas exige lei nova. CLAUDE.md:200–207.

**Observações**

1. Na cópia, somente `data_do_chamado` consta formalmente em `JUIZES`. Uma eventual inclusão formal de `dia_do_fato` deve observar a PARADA 5 e a L-011. A documentação textual cabe no aval. app/core/juizes.py:301,1460; app/docs/LEIS.md:69; .claude/skills/paradas-e-avais/SKILL.md:41–45.
2. Os anexos foram lidos no texto fornecido. Seus arquivos e os avais posteriores não foram encontrados na cópia. [nao verificado]
3. O cabimento efetivo do conserto, seus testes e o impacto na árvore guardada ainda dependem da prova da volta. [nao verificado] [nao verificado]

## 02/01 00:58 · sessao 53a0c79bdb84 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: reforçar os testes | onde: app/inteligencia/tests/test_piramide_lote1.py:50

**Decisões do aval**

- L-1 — Cumprida. A data escolhida chega ao campo, texto, painel, detalhe e PDF. app/templates/inteligencia/index.html:33,37,255; app/inteligencia/views.py:116,261,514,577.
- L-2 — Cumprida. Fora do personalizado, a data final recebida é ignorada. app/inteligencia/views.py:65.
- L-3 — Cumprida. Final vazio ou inválido vale hoje, futuro é limitado e intervalo invertido produz ausência de resultados nas consultas do período. app/inteligencia/views.py:64-75,116.
- L-4 — Cumprida. Cartão e detalhe consultam `_sem_ausencia`. app/inteligencia/views.py:129,254.
- L-5 — Cumprida. Os três leitores usam `custo_mensal`, com dias úteis calculados previamente. Zero funciona. app/colaboradores/models.py:979-985; app/colaboradores/views.py:2492-2495; app/inteligencia/views.py:180,464.
- L-6 — Cumprida. VA tem função comum e ambas as parcelas são somadas em Decimal. app/inteligencia/views.py:83-88,180-182,478.
- L-7 — Cumprida. Totais e consulta de extras são compartilhados. O limite continua estritamente acima de 10h. app/inteligencia/views.py:90-97,151,156,397,533.
- L-8 — Cumprida. Conta agendamentos, inclui ambas as pontas e exclui cancelados. Caso de origem dá **1 e a pessoa na lista**, pela leitura estática. app/inteligencia/views.py:77-81,136,297-300.
- L-9 — Cumprida. Pendência retirada e lista efetivamente reduzida de 105 para 104, contadas por AST. app/core/juizes.py:778; app/core/tests/test_contract_juiz_tela.py:90.
- L-10 — Cumprida. Nenhum juiz novo no diff do registro. app/core/juizes.py:990-994.

**Números antes e depois**

| Número | Antes → depois | Aval |
|---|---|---|
| Férias em 30 dias | 0 → 1 no caso de origem. Duas frações → 2. | Sim. app/inteligencia/views.py:77-81 |
| Ausências, mês atual com final antigo no endereço | Janela truncada → até hoje | Sim. app/inteligencia/views.py:65,116 |
| Ausências, personalizado | Detalhe recebia hoje → recebe final escolhido | Sim. app/templates/inteligencia/index.html:255 |
| Sem ausência, pessoa com falta somente amanhã | Excluída → incluída | Sim. app/inteligencia/views.py:73-75 |
| VT | Mesma fórmula, agora Decimal | Sim. app/inteligencia/views.py:180 |
| VA | Mesmos ativos por empresa, agora Decimal | Sim. app/inteligencia/views.py:83-88 |
| Benefícios | 206,60 em float → 206,60 em Decimal no exemplo | Sim. app/inteligencia/views.py:180-182 |
| Jornada, inconsistências, abertos, extras e DSR | Mesmos totais | Sim. app/inteligencia/views.py:90-97 |

- VA com várias configurações. A unicidade de empresa/mês/ano impede duplicatas nessa competência. A agregação também opera por configuração. Não identifiquei multiplicação indevida. app/colaboradores/models.py:1007; app/inteligencia/views.py:84-88.
- Formato monetário preservado. Cartões arredondam para reais inteiros, detalhes retornam strings com duas casas e o gráfico não recebe valores financeiros. A correção Decimal pode alterar arredondamentos limítrofes. app/templates/inteligencia/index.html:207,211,215,380-400; app/inteligencia/views.py:470,482-483.
- Quantidades efetivas de pessoas e valores em produção [nao verificado].

**Demais leitores e direitos**

- Nenhum consumidor executável encontrado lendo `custo_mensal` sem parênteses. A referência textual restante no teste identifica o método pelo nome. app/core/tests/test_medida_turno_do_par.py:365.
- Em 05/01, corte 21 dá 21/12–20/01 e corte 2 dá 02/01–01/02, antes e depois. Corte vazio ou ausente usa 21. O campo cadastrado é obrigatório e tem default 21. app/ponto/janelas.py:22-75,130-132; app/colaboradores/models.py:46.
- Dashboard do supervisor e contador de projeções vencidas preservam a janela. app/core/views.py:440-442; app/ponto/services/fechamento.py:2223-2229.
- O filtro repetido de empresa era redundante. ID inexistente produz conjunto vazio, ID malformado continua sujeito ao erro de conversão anterior. app/ponto/janelas.py:128-133.
- Permissões preservadas. As novas pessoas nas listas de férias e sem ausência decorrem das regras autorizadas. app/inteligencia/views.py:44-48,73-81; app/colaboradores/views.py:2471-2473.

**Fila — cinco achados**

1. `test_MORDE_periodo` aceita uma implementação que sempre retorna todos os ativos. Falta ausência dentro do intervalo. O teste de final também não verifica Sem ausência com falta futura. app/inteligencia/tests/test_piramide_lote1.py:50-68.
2. `test_MORDE_beneficios` verifica valores do painel e detalhe VT, mas não verifica valor do detalhe VA nem custo exibido na tela de transporte. app/inteligencia/tests/test_piramide_lote1.py:70-78.
3. `getsource` encontra até chamadas em comentários ou código morto. O teste de leitores comuns também não compara os totais efetivos do painel e PDF. app/inteligencia/tests/test_piramide_lote1.py:80-87.
4. O teste de consultas soma quatro requisições e aumenta três dimensões simultaneamente. Falta verificar isoladamente cada leitor e cada crescimento. app/inteligencia/tests/test_piramide_lote1.py:89-99.
5. A ordenação do detalhe de férias passa de colaborador/período para data do agendamento. app/ferias/models.py:138,461; app/inteligencia/views.py:297.

Os testes de origem e limites de férias, período e final fora do personalizado têm casos que distinguem a BASE da cura. A execução dos vermelhos permanece [nao verificado]. [nao verificado]

**Mensagem do commit e tetos** [nao verificado]

- As frases sobre férias, datas, ausência e contas compartilhadas conferem com L-1 a L-8. O PDF compartilha os totais de jornada e o período. app/inteligencia/views.py:508-585.
- Nenhum escritor de folha alterado no diff. Igualdade dos valores pagos em produção [nao verificado].
- HEAD `b45e6bffbc2356f62777e6bf04620861b40cd9da`. Numstat confirmado: **produto 65/65, testes 100/100**. Sem suíte executada e sem alterações de arquivos.

## 02/01 00:57 · sessao 90f99788b6d3 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a abertura dos links e a prova dos números | onde: app/templates/colaboradores/calendario_partial.html:42

**Bloqueios**

1. Clique do meio abre o fragmento isolado, sem a casca, CSS e JavaScript da página. Sem HTMX, o clique comum faz o mesmo. Antes, as âncoras não tinham `href`. `app/templates/colaboradores/calendario_partial.html:42`; `app/colaboradores/views.py:2316`.
2. A prova dos dias e números anteriores compara duas chamadas ao mesmo serviço alterado. Um erro comum às duas passa verde. Falta uma referência independente dos resultados anteriores em Competência. `app/colaboradores/tests/test_cal_competencia_nucleo.py:113–120`.

**Decisões**

- C-1 cumprida. Destinos e rótulos prontos, campos antigos preservados, salvo o cedilha pedido. `app/colaboradores/services/calendario.py:1044–1064,1145–1162`.
- C-2 cumprida. Quinzena pelas pontas, Semana por ±7 dias, Competência pelo par mês/ano. `app/colaboradores/services/calendario.py:1053–1064`.
- C-3 cumprida pelos botões. `dia_modo` escolhe hoje ou 1. `app/colaboradores/services/calendario.py:1153`; `app/templates/colaboradores/calendario_partial.html:57–64`.
- C-4 cumprida. Mês e Competência recebem o mês da referência semanal. `app/colaboradores/services/calendario.py:432–433,1136–1144`.
- C-5 cumprida. Títulos dos intervalos completos e Março corrigido. `app/colaboradores/services/calendario.py:1149–1162`.
- C-6 parcialmente cumprida. Seis links, medida e azul corretos pelo código. Abertura isolada é o bloqueio 1. `app/templates/colaboradores/calendario_partial.html:41–68`; `app/static/css/hasner-ponto.css:352–392`.
- C-7 cumprida. O diff troca exclusivamente três tamanhos de letra por `inherit`, conservando textos, ordem, cores e dicas. `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28`.
- C-8 cumprida pelo diff. Grade sem alterações, cálculo dos dias e resumo intactos. `app/colaboradores/services/calendario.py:466–1041,1101–1130`.
- C-9 cumprida pelo código de T5–T9. Nenhuma das demais correções entrou nos dois commits. [nao verificado]
- C-10 cumprida. Peça `01d31e09e6`, defeitos `4c8034c50d`, conferidos por Git e discriminados abaixo.

**CASO-DE-ORIGEM — em 20/01/2027**

Leitura das datas abaixo por `app/colaboradores/services/calendario.py:413–448,1044–1064,1153` e `app/templates/colaboradores/calendario_partial.html:41–68`.

| Clique | Entrada mês/ano/dia | Período exibido | Setas anterior / próxima |
|---|---|---|---|
| Abrir | 01/2027/ausente | Janeiro | 12/2026 / 02/2027 |
| Quinzena | 01/2027/20 | 16–31/01 | 15/01 / 01/02 |
| ← | 01/2027/15 | 01–15/01 | 31/12/2026 / 16/01 |
| ← | 12/2026/31 | 16–31/12 | 15/12 / 01/01/2027 |
| Semana | 12/2026/1 | 30/11–06/12 | 24/11 / 08/12 |
| ← | 11/2026/24 | 23–29/11 | 17/11 / 01/12 |
| → | 12/2026/1 | 30/11–06/12 | 24/11 / 08/12 |
| Mês | 12/2026/ausente | Dezembro | 11/2026 / 01/2027 |

Nas três semanas, `data_ref` vale respectivamente 01/12, 24/11 e 01/12. `mes_periodo` vale 12, 11 e 12. Nas demais etapas acompanha `mes`. `app/colaboradores/services/calendario.py:424–448`.

**Bordas e leitores**

- Fila 1. Semana diretamente pedida sem dia ou com dia torto em dezembro usa dia 20; dia 31 em fevereiro/abril cai em 20/01. Comportamento herdado. Quinzena aceita 31 como segunda metade e limita o fim a 28/29/30 corretamente. `app/colaboradores/services/calendario.py:426–448`.
- Semana de referência 01/01/2027 mostra 28/12–03/01, setas 25/12 e 08/01, guarda janeiro. `app/colaboradores/services/calendario.py:429–440,1060–1064`.
- Fila 2. Mês/ano inválidos usam os atuais. A seta além dos anos 2000–2100 também cai no ano atual. `app/core/sanitiza.py:11–35`; `app/colaboradores/services/calendario.py:413–414`.
- `dia` repetido usa o último no `request.GET` do Django; na abertura pela ficha/gaveta, JavaScript usa o primeiro. `app/colaboradores/services/calendario.py:427,442`; `app/templates/core/_drawer_generico.html:177–183`. Execução [nao verificado].
- Datas livres 31/03–02/04 com `mes=4` mostram Março, setas para março e maio, conservando a regra anterior. Corte 26 produz 26 do mês anterior a 25 do indicado. `app/colaboradores/services/calendario.py:449–463,1044–1055`; `app/ponto/janelas.py:26–36,66–69`.
- Furos só consome datas livres, dias e resumo. Gestão de campo consome Mês/custom e os campos antigos de navegação; apenas Março muda de grafia. `app/relatorios/furos.py:184`; `app/templates/relatorios/furos.html:48`; `app/core/views_gestao_campo.py:236–248`.
- Resolver fornece referência válida com dia explícito. Resolver dia e lote trabalham com datas das células; seus filtros de retorno seguem o período exibido. `app/chamados/views_resolver.py:594–608`; `app/templates/ponto/partials/_veredito_dia.html:48`; `app/templates/ponto/partials/_veredito_lote_barra.html:5`; `app/templates/core/_posicao_volta.html:67`.
- Não há duplicação de `dia` nas setas. `herdar=True` guarda filtros antigos dentro de `contexto_volta`; o dia novo é parâmetro externo. T5 substitui o dia herdado na volta. `app/core/templatetags/nav_extras.py:61–105`; `app/templates/colaboradores/calendario_partial.html:41–49`.
- Ctrl com HTMX continua sendo interceptado, pois a exceção para Ctrl é de links boosted. Clique do meio perde também os `hx-vals` da Resolver. `app/core/tests/vendor/htmx-1.9.10.min.js:1`; `app/templates/chamados/partials/_resolver_pessoa.html:228`.

**T5–T9 e testes** [nao verificado]

- T5 cura a volta. Diff `app/colaboradores/services/calendario.py:1164`; teste `app/colaboradores/tests/test_volta_calendario_chamado.py:138–143`.
- T6 cura 403, 500 e rejeição do fetch, permitindo nova tentativa. Diff `app/templates/core/_drawer_generico.html:194,200–203`; teste `app/colaboradores/tests/test_smoke_calendario_periodo.py:44–55,116–117`.
- T7 e T8 curados exatamente em `app/templates/colaboradores/partials/painel_colaborador.html:56` e `app/templates/chamados/partials/_resolver_pessoa.html:229`.
- T9 curado. A condição reproduz a do checkbox, inclusive quando somente Trabalhou está impedido. `app/colaboradores/services/calendario.py:1163`; `app/templates/colaboradores/calendario_partial.html:76`; `app/templates/colaboradores/partials/_calendario_grade.html:159–165`; `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:864–872`.
- Das 38 linhas retiradas do teste UI, as conferências de título condicional, `mes_nome` e competência passam ao núcleo e ao navegador; contagem de duas setas passa à matriz de seis links; modo literal passa a `modo_seta`; quatro usos de `competencia_rotulo` viram dois, mantendo gate, title e contrato com o núcleo. `app/colaboradores/tests/test_ui_cal_competencia.py:123–137,162–184`; `app/colaboradores/tests/test_smoke_calendario_periodo.py:60–77`.
- Fila 3. Rótulo errado de uma seta pode passar nos testes novos, que conferem destino, título central e presença da variável, sem conferir seu texto. `app/colaboradores/tests/test_cal_competencia_nucleo.py:88–99`; `app/colaboradores/tests/test_smoke_calendario_periodo.py:60–65`.
- Em 375px, os botões crescem de 3px/10px para 6px/14px de padding e ganham quebra de linha. A grade continua com sete colunas. Resultado visual e ausência de recorte [nao verificado]. `app/static/css/hasner-ponto.css:352–392`; `app/templates/colaboradores/calendario_partial.html:40,52`.

**Tetos conferidos por `git diff --numstat`**

- `01d31e09e6` — produto **64/100**, testes **150/150**.
- `4c8034c50d` — produto **10/20**, testes **30/30**.

Nenhuma suíte executada. Resultado dos testes em navegador e prova `r_cal1` [nao verificado]. [nao verificado]

## 02/01 00:56 · sessao fd557a3eb967 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

TRIAGEM: segue | os dois achados são de recorte, sem agravamento demonstrado | onde: CLAUDE.md:166

**Impacto.** O aval declara 0 colaboradores, 0 minutos e nenhuma competência afetada. Medição real dos dois achados [nao verificado]. (x_3_aval.txt:3)

### Ponto 1 — Confirmação da Central

- **Mesma classe? Sim.** x_2: “o envio valida as referências recebidas sem conferir supervisor”. x_1: “alterações nesses campos podem permitir validações fora da prévia exibida”. (x_2_leitura_anterior.md:5; x_1_leitura_da_volta.md:5)
- **Verdadeiro.** A pessoa logada precisa ter `gerir_chamados` e poder agir pela supervisão. O servidor aceita supervisor e referências do formulário sem vinculá-los à prévia. (app/chamados/views_cobrar.py:449-505)
- Essa mesma pessoa pode escolher B ou Todos pela tela e validar as perguntas elegíveis de B. O supervisor é um filtro, conforme o aval anterior. (app/core/views_supervisao_campo.py:93-95; app/docs/CORTES.md:4804-4806)
- Cada referência é reclassificada, inclusive sob a trava. A validação registra o autor real e pode materializar a batida. (app/chamados/services/validacao.py:1322-1327,1373-1384,169-184,858-890)
- A prévia oferece até 200 perguntas vivas. O escritor aceita referências além da relação exibida. Esse risco também consta do desenho descrito em x_2. (app/chamados/services/validacao.py:1583-1606,1291-1305; x_2_leitura_anterior.md:5)
- **Regressão:** pelo x_2, o caminho anterior era pior, pois sequer aplicava o recorte no envio. Comparação direta com `f600735826` [nao verificado], pois a cópia não contém `.git`.
- O teste pela porta HTTP confirma o recorte de A, a recusa de valor torto e o alcance global de Todos. Reprodução específica da adulteração [nao verificado]. (app/chamados/tests/test_supervisor_grudado.py:154-166)

### Ponto 2 — Mudança simultânea de dono

- **Mesma classe? Sim.** x_2: “se o posto mudar de dono após a oferta”. x_1: “utiliza os identificadores de postos obtidos antes da trava”. (x_2_leitura_anterior.md:6; x_1_leitura_da_volta.md:6)
- **Verdadeiro.** O administrador confirma o lote de A. Outro usuário autorizado pode transferir o posto para B enquanto o lote ainda usa a relação anterior de postos. (app/chamados/views_resolver.py:387-418; app/core/views_supervisao_campo.py:199-212)
- A janela começa na leitura dos donos e alcança a conferência de cada pergunta. Pode abranger a execução dos itens anteriores do lote. Duração em segundos [nao verificado]. (app/colaboradores/services/estrutura.py:267-270; app/chamados/services/validacao.py:1310-1357)
- Grava-se uma validação atribuída ao administrador sobre uma pessoa cujo posto agora pertence a B. O resultado informa a quantidade validada, sem avisar dessa troca. A autoria fica na auditoria. (app/chamados/services/validacao.py:169-184,1409-1422; app/chamados/views_cobrar.py:481-485)
- O aval x_3 exige expressamente uma leitura dos donos por envio de **Cobrar todos**. O código cumpre essa letra e também lê uma vez nas validações com supervisor escolhido. (x_3_aval.txt:10; app/chamados/views_cobrar.py:182-184,504; app/chamados/views_resolver.py:407)
- Garantir o dono vigente até a gravação exigiria sincronizar a validação com a alteração do posto, por trava compartilhada ou mecanismo equivalente. A trava atual protege a pessoa. (app/colaboradores/services/estrutura.py:317-328; app/chamados/models.py:3326-3331)
- **Regressão:** pelo x_2, a confirmação anterior ignorava totalmente o recorte. A atual respeita as mudanças anteriores à leitura dos donos. (x_2_leitura_anterior.md:6; app/chamados/views_resolver.py:407-418)
- O ensaio existente cobre transferência da pessoa entre postos durante a trava. Reprodução concorrente da troca do dono do próprio posto [nao verificado]. (app/chamados/tests/test_resolver_validacao_lote.py:217-237)

### Decisão

- Nenhum dos dois achados demonstra dinheiro errado, corrupção ou mistura de dados. A guarda da competência entregue continua na validação. Irreversibilidade do dano alegado [nao verificado]. (app/chamados/services/validacao.py:821-823,892-911)
- O aval exige recorte na prévia e no envio, preservando as permissões. A exigência de vínculo assinado na Central ou de trava dos donos durante todo o lote não consta dele. (x_3_aval.txt:10,22)
- O teto está consumido conforme o dado fornecido. A lei manda julgar cada bloqueio pelo achado e destinar os saldos à lista. (x_4_aval_do_teto.txt:2; CLAUDE.md:166-174,277-281)

**DECIDIDO PELA LEI PRINCIPIO e PARADA 3(c): SEGUE, ambos à lista | contestável.** (CLAUDE.md:166-174,222-235)

## 02/01 00:55 · sessao 3ba4fbfe8a93 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/ponto/services/geofence.py:124

**Decisões**

- R-1. Contagem por períodos de 24 horas, com teste atravessando a meia-noite. `app/ponto/services/geofence.py:124`, `app/ponto/tests/test_lugar_da_equipe.py:26`
- R-2. Preservados o 404 do ato e a conferência do pino. A transferência efetiva precede a conferência do 404 da tela. `app/core/tests/test_gestao_campo.py:319`
- R-3. Comprovantes adulterado e sem assinatura testados, exigindo aviso, cadastro intacto e ausência de trilha de gravação. `app/core/tests/test_gestao_campo.py:311`
- R-4. Alterações restritas aos três arquivos autorizados, com conferências anteriores preservadas.

**Teto da peça inteira**, medido por `git diff --numstat HEAD~1`

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 158 | 190 |
| Testes | 210 | 210 | [nao verificado]

**Três defeitos a plantar**

| Mutante | Teste que deve derrubá-lo | [nao verificado]
|---|---|
| Restaurar `timezone.localdate(em)` | `test_limites_batidas_dias_e_concentracao`, `app/ponto/tests/test_lugar_da_equipe.py:56` |
| Retirar a conferência do dono após a trava | `test_validar_dono_muda_ao_travar`, `app/core/tests/test_gestao_campo.py:319` |
| Retirar a conferência da assinatura | `test_validar_comprovante_falso`, `app/core/tests/test_gestao_campo.py:311` |

Diff entregue na cópia, sem commit. Sintaxe conferida e `git diff --check` limpo. [nao verificado]

RED, mutantes, suíte e caso de origem no navegador [nao verificado]. [nao verificado]

## 02/01 00:53 · sessao 339f9daa9de5 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/inteligencia/tests/test_piramide_lote1.py:37

Lote 1 construído na cópia, dentro dos dois tetos. Certificação pendente.

### Decisões implementadas

| Decisão | Implementação |
|---|---|
| L-1 | Data final efetiva no campo, texto, painel, detalhe e PDF. `app/templates/inteligencia/index.html:33`, `:37`, `:255` |
| L-2 | Períodos não personalizados terminam hoje. `app/inteligencia/views.py:65` |
| L-3 | Datas inválidas, futuras e intervalos invertidos tratados. `app/inteligencia/views.py:65`, `:73` |
| L-4 | Sem ausência consulta o mesmo universo nos dois leitores. `app/inteligencia/views.py:129`, `:254` |
| L-5 | VT pelo método `custo_mensal`, aceitando zero dias úteis. `app/colaboradores/models.py:979`, `app/colaboradores/views.py:2494`, `app/inteligencia/views.py:180`, `:464` |
| L-6 | VA por função comum, com total em Decimal. `app/inteligencia/views.py:83`, `:181`, `:478` |
| L-7 | Jornada e extras pelas funções comuns. `app/inteligencia/views.py:90`, `:96`, `:397`, `:533` |
| L-8 | Férias conta agendamentos não cancelados, incluindo ambas as pontas. `app/inteligencia/views.py:77`, `:136`, `:297` |
| L-9 | Pendência removida. Registro conferido estaticamente de 105 para 104, com folga anterior de uma entrada nomeada. `app/core/juizes.py:991`, `app/core/tests/test_contract_juiz_tela.py:90` |
| L-10 | Funções comuns internas à Inteligência. Zero juízes novos. `app/inteligencia/views.py:73` |

### Teto

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 65 | 65 |
| Testes | 100 | 100 | [nao verificado]

Contagem por `git diff --numstat HEAD`, incluindo separadamente as 99 linhas do novo `app/inteligencia/tests/test_piramide_lote1.py` e uma linha do selo do registro.

### Oito defeitos a plantar

Testes em `app/inteligencia/tests/test_piramide_lote1.py`.

| Mutante | Teste que deve matá-lo | [nao verificado]
|---|---|
| M1 — Restaurar hoje em `FILTROS`. | `test_MORDE_periodo`, linha 50 |
| M2 — Aceitar término antigo em Mês atual. | `test_MORDE_fim_so_personalizado`, linha 63 |
| M3 — Restaurar multiplicação float no cartão VT. | `test_MORDE_beneficios`, linha 71 |
| M4 — Restaurar multiplicação própria no detalhe VT. | `test_MORDE_leitores_comuns`, linha 80 |
| M5 — Restaurar cálculo próprio no detalhe VA. | `test_MORDE_leitores_comuns`, linha 80 |
| M6 — Restaurar agregação própria no PDF. | `test_MORDE_leitores_comuns`, linha 80 |
| M7 — Trocar `gt=10` por `gte=10`. | `test_MORDE_leitores_comuns`, linha 85 |
| M8 — Contar períodos aquisitivos distintos nas férias. | `test_MORDE_ferias_limites_e_fracoes`, linha 41 |

O teste de crescimento de consultas está na linha 89. [nao verificado]

**CASO-DE-ORIGEM:** em 05/01/2027, férias agendadas para 20/01/2027 devem produzir contador 1 e uma linha com o nome da pessoa. `app/inteligencia/tests/test_piramide_lote1.py:37`.

**LEI-AKITA:** origem=app/inteligencia/views.py, testemunha=LinhaTransporte.custo_mensal, AgendamentoFerias e ponto.janelas, RED=app/inteligencia/tests/test_piramide_lote1.py, quem-mais-le=tela de linhas de transporte e PDF da Inteligência, juizes novos=0, padrao=Single Source of Truth.

**Reversão da baixa:** a pendência volta se o contador de férias divergir do universo do detalhe.

**AVISO AO RONALD:** o caso de origem prevê a correção de zero para um em dados de teste. Impacto em produção [nao verificado]. [nao verificado]

Sintaxe Python conferida por AST e diff sem erros de whitespace. RED executado, mutantes, suíte e contagem efetiva de consultas [nao verificado]. A sessão certifica esses portões. [nao verificado]

## 02/01 00:53 · sessao b96dd26b7861 · TEXTO-CRU-EM-COMANDO · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: leitura final e conferência do verde integral de r3 | onde: app/core/tests/test_smoke_texto_cru.py:21

1. Ponto anterior curado. A sonda exige o texto literal completo, com 11 ocorrências no Dashboard, 1 nos Turnos e 4 na TV. Escape duplo ou texto incompleto reduz essa contagem. app/core/tests/test_smoke_texto_cru.py:10-49.
2. A sonda pode passar com texto oculto ou cortado visualmente, pois usa `textContent`. A TV inclusive admite reticências. app/core/tests/test_smoke_texto_cru.py:21, app/templates/core/painel_tv.html:53,64,82.
3. r2 passou nas três partes, com uma omissão declarada (`skipped=1`). r3 passou nos 12 testes informados. Verde integral de r3 [nao verificado]. Anexo x_3_placar.txt:1-15. [nao verificado]
4. Os doze defeitos falharam, cada qual no teste esperado, segundo o placar. t10 e t11 confirmam a captura do escape duplo. Anexo x_3_placar.txt:5-18. [nao verificado]

Fila anterior de três pontos mantida. Anexo x_2_leitura_anterior.md, seção 5.

## 02/01 00:52 · sessao a42dd14bc6a8 · TEXTO-CRU-EM-COMANDO · sonda · origem=Code

RESUMO: achado | bloqueia 1 | fila 1 | proximo: repetir a sonda com arquivos de acesso disponíveis | onde: app/core/urls.py:44

**1. Números da sonda**
- Zero arquivos lidos, zero linhas examinadas e zero acessos registrados. [dado fornecido]
- Chrome, Safari, Firefox, Edge e demais navegadores: zero acessos observados em qualquer versão, inclusive abaixo dos limites indicados. [dado fornecido]
- Período coberto e dias sem acesso: [nao verificado]. A sonda não examinou nenhum arquivo.
- A ausência de acessos observados não prova que não existe TV antiga. [nao verificado]

**2. Rota e guarda**
- Exige usuário autenticado, ativo, superusuário ou com permissão `rbac_ver_painel_situacional`. app/core/views.py:776-780; app/colaboradores/mixins.py:348-366.
- Supervisão, DP e TI recebem essa permissão por padrão. Permissões efetivas em produção [nao verificado]. app/colaboradores/mixins.py:395-426.
- Encontrei uma única rota para a tela, com filtro opcional de empresa. app/core/urls.py:44; app/core/views.py:789-795.

**3. Compatibilidade**
- A sintaxe mais recente é `?.` (ES2020). Chrome 80, Safari 13.1, Firefox 74 e Edge 80, conforme os limites fornecidos. app/static/js/hasner-ui.js:66.
- Também existem `const`, funções de seta e template literals (ES2015), além das APIs `closest` e `NodeList.forEach`. app/static/js/hasner-ui.js:6-15,44,55-66.

**4. Divergência importante**
- Nesta cópia, o painel ainda é independente de `hasner-ui.js` e interpola texto diretamente no HTML. A correção descrita não consta da cópia examinada. app/templates/core/painel_tv.html:192-242.
- Se o arquivo falhar, a versão examinada não perde funcionalidades por essa dependência. Desacoplá-la custa zero linhas. app/templates/core/painel_tv.html:1-345.
- Na versão corrigida, caso dependa apenas de `hxEsc`, bastariam aproximadamente seis linhas de função local e a retirada da importação. [nao verificado]. Referência: app/static/js/hasner-ui.js:81-88.
- O próprio painel já usa `padStart` e `NodeList.forEach`, outro limite de compatibilidade para TVs antigas. app/templates/core/painel_tv.html:269,289,328-330.

**5. O que a medida não enxerga**
- TVs desligadas, navegadores instalados, acessos fora da amostra, falhas de JavaScript e sucesso da renderização. [nao verificado].

## 02/01 00:52 · sessao d6b9c7bbc4a4 · - · - · origem=Ronald (tmux)

RESUMO: achado | bloqueia 0 | fila 2 | proximo: repetir sonda com logs e conferir revisão implantada | onde: app/templates/core/painel_tv.html:141

**1. Números**

- Arquivos lidos: 0. Acessos registrados: 0. Versões desconhecidas: 0. (Dado raspado fornecido.)
- Chrome, Safari, Firefox e Edge abaixo dos limites indicados: 0 observados. (Dado raspado fornecido.)
- Período coberto e dias sem acesso: [nao verificado].
- Não houve acesso registrado. A ausência de acesso não prova que não existe TV antiga, especialmente porque nenhum arquivo foi lido. (Dado raspado fornecido.)

**2. Rota e guarda**

- Exige usuário autenticado, ativo, superusuário ou com permissão `ver_painel_situacional`. Supervisão, DP e TI recebem essa permissão por padrão. `app/core/views.py:776-780`, `app/colaboradores/mixins.py:348-426`.
- Nenhuma segunda rota encontrada para a mesma tela. `app/core/urls.py:44`, `app/core/views.py:903`.

**3. JavaScript**

- A sintaxe mais recente é `?.` (ES2020). Chrome 80, Safari 13.1, Firefox 74 e Edge 80. `app/static/js/hasner-ui.js:66` (versões fornecidas, confirmação independente [nao verificado]).
- Também usa `const`, funções seta, interpolação de strings, `closest` e `forEach`. São recursos anteriores. `app/static/js/hasner-ui.js:6-15,44-66`.

**4. Dependência e custo**

- A cópia examinada diverge da premissa. O painel tem JavaScript próprio e ainda não importa `hasner-ui.js`. Sua falha não afetaria esta versão. `app/templates/core/painel_tv.html:1-345`.
- Custo para manter a independência ao aplicar o escape: aproximadamente 6 linhas de função local e 4 interpolações alteradas. `app/static/js/hasner-ui.js:81-86`, `app/templates/core/painel_tv.html:220-236`.
- O painel também usa `padStart` e CSS Grid, cuja compatibilidade precisa ser considerada. `app/templates/core/painel_tv.html:34,328-330`.

**5. Limites da medida**

- TVs desligadas, navegadores reais, telas que renderizaram vazias, falhas de JavaScript e cobertura dos logs: [nao verificado].

## 02/01 00:52 · sessao f81398eb261f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: prova r_uniformes4 e conferir numstat | onde: app/colaboradores/views_uniformes.py:117

**1. Cura confirmada.** Com supervisor escolhido, a abertura automática exige simultaneamente visibilidade e pertencimento ao supervisor. Lista e Histórico compartilham essa regra. `views_uniformes.py:117`, `urls.py:10-13`.

Sem supervisor, o comando de abertura sai independentemente da existência do pedido. A gaveta exige o recorte autorizado e devolve 404 quando não encontra o pedido. `views_uniformes.py:117`, `services/uniformes.py:235`.

**2. Aberturas preservadas.** O recorte não restringe estado. Pedidos abertos, entregues e recusados continuam acessíveis para quem pode vê-los. `services/uniformes.py:60-67`.

Pedir novo, Pedir repetido, Separar, Entregar e Recusar preservam a volta e a escolha do supervisor. `views_uniformes.py:34-38`, `:140-161`.

**3. Consultas.** Para uma conta estável, a exigência já foi satisfeita ao entrar na página. O pior caso acrescenta quatro consultas, uma de Campo e três de perfil para gestor regional ou supervisor de posto. Supervisão acrescenta três, superusuário uma, escolha vazia nenhuma. `views_uniformes.py:48-51`, `mixins.py:150`, `:213`, `:252-265`, `:340-346`. Medição executada [nao verificado].

**4. Teste vermelho pela leitura.** O pedido `sem` perde a visibilidade após a mudança de empresa do colaborador. A linha antiga ainda produziria `abrir_url` preenchida, contrariando a igualdade esperada com `''`. `tests/test_uniformes.py:225-250`.

A junção do preparo preserva as cinco variáveis e suas inicializações. Nenhuma conferência desapareceu. `tests/test_uniformes.py:58-59`, `:250`.

**5. Tetos.** Contagem do anexo x_4_peca.patch:1: produto **40/40**, teste **70/70**. O `git diff --numstat HEAD~1` falhou porque a cópia não contém `.git`. Confirmação independente [nao verificado]. [nao verificado]

**Fila anterior**

- `q=` ou `pedido=` vazio ainda suspende a escolha guardada. `views_uniformes.py:52`.
- Navegação completa por mouse e teclado e futura peça 3 [nao verificado].

Resultado da prova `r_uniformes4` [nao verificado].

## 02/01 00:51 · sessao d52c415c6c7c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: corrigir a confirmação dos lotes | onde: app/chamados/views_cobrar.py:504

**Bloqueios**

1. **Central — confirmação sem vínculo com a prévia.** O servidor confia no supervisor e nas referências enviados pelo formulário. Alterações nesses campos podem permitir validações fora da prévia exibida. app/templates/chamados/partials/_lote_preview.html:22-23; app/chamados/views_cobrar.py:503-505.
2. **Central e Resolver — mudança simultânea de dono.** Sob a trava, o escritor relê o posto da pessoa, mas utiliza os identificadores de postos obtidos antes da trava. Uma mudança de supervisor nesse intervalo pode passar despercebida. app/colaboradores/services/estrutura.py:267-270,319-328; app/chamados/services/validacao.py:1343-1357.

**Conferência dos 11 pontos**

1. A prévia da Central corrige referências, totais e classes pelo supervisor escolhido. Todos conserva a fila global. Mudança de dono anterior à leitura do envio é respeitada. A recusa aparece como “Caso nao encontrado no recorte do supervisor.” app/chamados/views_cobrar.py:467-476,504; app/chamados/services/validacao.py:1356; app/templates/chamados/partials/_lote_preview.html:7-9.
2. Na Resolver, o envelope assinado protege recorte, referências e identidade das respostas. Transferência de pessoa é conferida sob trava. Envelope antigo recebe 403 e “Abra a prévia novamente.” Resta o bloqueio 2. app/chamados/views_resolver.py:350-351,390-418; app/chamados/services/validacao.py:1351-1362.
3. **Lista pronta curada.** Divergência de posto aciona a consulta viva, usando o mesmo filtro da gaveta. Acrescenta uma consulta coletiva, sem consulta por linha. Tempo real [nao verificado]. app/chamados/services/resolver_lavrado.py:142-150; app/chamados/views_resolver.py:457-462,575-576.
4. **Justificativa curada.** `colab` dispensa a escolha guardada e efetivamente filtra a pessoa. Os demais endereços identificados usam parâmetros reconhecidos. Links genéricos da pauta semanal ainda herdam a escolha. app/templates/ponto/partials/painel_justificativa.html:86; app/chamados/views.py:859-869; app/pautas/semanal.py:137,186.
5. **Arquivados.** A consulta aplica supervisor. A reabertura recebe o campo, mas age pelo chamado individual exibido. A pílula conta arquivamento vigente e a gaveta inclui históricos e encerrados pela tranca, conforme seu contrato anterior. app/templates/chamados/partials/_busca_arquivados.html:73-85; app/chamados/views_arquivar.py:61-99,174-207; app/chamados/services/verbos.py:46-51.
6. **Fio.** A triagem procede. A troca do filtro conserva o fio identificado pelo nome e seu botão individual. A exclusão dessa cobrança consta do aval anterior. app/templates/chamados/painel_gestao.html:342-360,490-497; app/chamados/views_cobrar.py:140-145; app/docs/CORTES.md:4820.
7. **Chamadores antigos.** Os argumentos opcionais preservam os caminhos existentes:
   - Escritor de validação — porta JSON, intermediário da tela e IA. app/chamados/views_cobrar.py:374,492; app/core/views_ia.py:200.
   - Filas viva e lavrada — Gestão de campo, com entradas vazias e universo próprio. app/core/views_gestao_campo.py:81-83.
   - Montagem e apresentação — lavra, lista e gaveta. app/chamados/services/lista_resolver_lavrada.py:145; app/chamados/services/resolver.py:185; app/chamados/services/resolver_lavrado.py:186; app/chamados/views_resolver.py:207,491,575.
   - Recorte e donos — painel, placar, estrutura, supervisão, cadastro e furos diários. app/chamados/services/painel.py:134,214; app/chamados/views.py:997; app/colaboradores/services/estrutura.py:267,328,408,461,615; app/core/views_supervisao_campo.py:31,187; app/colaboradores/views.py:724; app/colaboradores/mixins.py:232; app/escala/services/furos_diarios.py:144.
8. **Placar.** H1, H2 e H4 pegam prévia, envio e campo oculto. H6–H9 pegam transferência, envelope antigo, escritor e lavra. H10–H12 pegam link e arquivo. Os ensaios correspondem aos testes. app/chamados/tests/test_supervisor_grudado.py:43,154,168; app/chamados/tests/test_resolver_validacao_lote.py:94,101,217; app/chamados/tests/test_f9_busca_historico.py:53; x_6_placar.txt:33-44.
   - H3 e H5 morreram na repetição correta. O teste exige a URL com supervisor e a exceção do HTMX. app/chamados/tests/test_fila_validar_lote.py:425-434; x_6_placar.txt:45-49.
9. **Relógio.** Retirada correta. A classe inteira agora tem `freeze_time`. app/chamados/tests/test_f9_busca_historico.py:16; app/core/tests/testes_sem_relogio.txt:74-76.
10. **Teto.** Contagem das linhas acrescentadas no x_2 fornecido: 150 de produto e 260 de teste. X_7 já está incluído. Mensagem do commit, hash efetivo e numstat do Git [nao verificado], pois a cópia veio sem `.git`. [nao verificado]
11. **Virada do relógio.** Troca correta. O temporizador dispara na fronteira dos 120 segundos. O dublê responde somente ao endereço exato com `null`, que o placar aceita sem alterar números. As verificações de navegação e erros continuam. app/templates/chamados/painel_gestao.html:276-279,328-333; app/chamados/tests/test_smoke_central_abre_resolver.py:63-87; app/core/tests/smoke_feriado_chromium.js:303; x_6_placar.txt:50-53.

**Fila (8)**

- Permanecem os cinco registros da leitura anterior, com o teto do patch agora conferido. x_3_leitura_anterior.md.
- Fio aberto, conforme triagem. app/templates/chamados/painel_gestao.html:490.
- Arquivados: conferir a reabertura após transferência e esclarecer a diferença de universos da pílula e gaveta. app/chamados/views_arquivar.py:61-99,184-207.
- Resolver: quando toda a seleção sai do recorte antes da prévia, o texto fica vazio, sem explicar a recusa. app/templates/chamados/partials/_js_resolver.html:497-498.

Ocorrência em produção e reexecução independente dos testes [nao verificado]. [nao verificado]

## 02/01 00:50 · sessao 2b43de37015b · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/colaboradores/tests/test_smoke_calendario_periodo.py:111

Cura entregue na cópia, sem commit. HEAD permanece `19fbde40368a19c085a501707eda646cf5a7c11f`.

## Decisões atendidas

| Decisão | Implementação |
|---|---|
| C-1 | Destinos e título produzidos pelo serviço. Campos legados preservados. `app/colaboradores/services/calendario.py:1044–1064,1145–1162` |
| C-2 | Setas avançam conforme o período aceso. `app/colaboradores/services/calendario.py:1053–1064` |
| C-3 | Quinzena e Semana recebem o dia de entrada adequado. `app/colaboradores/services/calendario.py:1153` |
| C-4 | Semana conserva o mês da data de referência. `app/colaboradores/services/calendario.py:424–433,1136` |
| C-5 | Títulos dos intervalos e Março com cedilha. `app/colaboradores/services/calendario.py:1149,1155–1162` |
| C-6 | Seis links com `href`, medida da casa e modo aceso em azul. `app/templates/colaboradores/calendario_partial.html:41–68` |
| C-7 | Letra uniforme na legenda, preservadas cores, ordem, palavras e dicas. `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28` |
| C-8 | Grade e cálculo dos dias intactos no diff. `app/templates/colaboradores/partials/_calendario_grade.html:75`, `app/colaboradores/services/calendario.py:997,1106` |
| C-9 e C-10 | T5 a T9 implementados, com trechos discriminados abaixo. |

## T5 a T9 — segundo commit [nao verificado]

| Defeito | Trecho exato de produto | RED e mutante |
|---|---|---|
| T5 | `app/colaboradores/services/calendario.py:1164` | Restaurar `GET.get('dia')` para Quinzena. `test_volta_calendario_chamado.py:138` detecta a volta com dia herdado incorreto. |
| T6 | `app/templates/core/_drawer_generico.html:194,201–204` | Suprimir a verificação de `r.ok`. `test_smoke_calendario_periodo.py:116` cobra aviso em 403 e 500 e nova tentativa. |
| T7 | `app/templates/colaboradores/partials/painel_colaborador.html:56` | Restaurar `{{ mes_atual }}`. `test_volta_calendario_chamado.py:123` cobra o nome Espelho. |
| T8 | `app/templates/chamados/partials/_resolver_pessoa.html:229` | Restaurar o título externo dependente do período. `test_calendario_na_gaveta.py:110` cobra Espelho na Resolver. |
| T9 | `app/colaboradores/services/calendario.py:1163` e `app/templates/colaboradores/calendario_partial.html:76` | Retirar `and tem_lote`. `test_calendario_na_gaveta.py:115` cobra ausência do lote sem dia selecionável. |

## Dez defeitos a plantar

| Mutante | Teste que deve capturá-lo | [nao verificado]
|---|---|
| 1. Seta de Quinzena pede Mês. | `test_smoke_calendario_periodo.py:111` |
| 2. Seta de Semana anda um mês. | `test_smoke_calendario_periodo.py:111` |
| 3. Semana anda seis dias. | `test_cal_competencia_nucleo.py:88` |
| 4. Semana guarda o mês da segunda-feira. | `test_smoke_calendario_periodo.py:111` |
| 5. Quinzena fixa `dia=1`. | `test_smoke_calendario_periodo.py:111` |
| 6. Semana usa o dia atual em outro mês. | `test_smoke_calendario_periodo.py:111` |
| 7. Datas livres conservam `modo=custom` nas setas. | `test_cal_competencia_nucleo.py:101` |
| 8. Competência perde seu modo nas setas. | `test_cal_competencia_nucleo.py:106` |
| 9. Retirar `href` dos controles. | `test_smoke_calendario_periodo.py:111` |
| 10. Trocar a palavra Hora extra na legenda. | `test_legenda_calendario.py:14` |

Mutantes descritos para plantio e certificação pelo Code [nao verificado].

## Tetos

Contagem pelo `git diff --numstat HEAD`, incluindo separadamente as 117 linhas do arquivo novo mediante `git diff --no-index`.

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça principal | 64/100 | 150/150 |
| T5–T9 | 10/20 | 30/30 |
| Total | **74/120** | **180/180** |

Composição do teste novo em `app/colaboradores/tests/test_smoke_calendario_periodo.py:1–117`. T6 ocupa as linhas 44–51, 55 e 115–117.

## Verificação pendente

- A matriz de navegador contempla as 16 combinações de casca, resolução, porta e gesto. A segunda casca é exercitada mediante troca do template pai no teste. `app/colaboradores/tests/test_smoke_calendario_periodo.py:95–114`.
- A guarda dos dias e números compara Mês e Competência com as respectivas janelas em datas livres. `app/colaboradores/tests/test_cal_competencia_nucleo.py:113`.
- AST dos seis arquivos Python e `git diff --check` conferidos. Sintaxe JavaScript, RED executado, mutantes, Chromium e suíte [nao verificado]. O executável Node não está disponível na cópia. [nao verificado]

**LEI-AKITA:** origem=app/colaboradores/services/calendario.py:1053, testemunha=contexto_calendario, RED=app/colaboradores/tests/test_smoke_calendario_periodo.py:111, quem-mais-le=ficha completa, gaveta, Resolver, Furos e Gestão de campo, juizes novos=0, padrao=Single Source of Truth.

Perguntas de lei: 0.

_3317 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
