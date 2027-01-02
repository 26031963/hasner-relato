# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 00:16** · publicado em **02/01/2027 00:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 00:16 · sessao 059b60c75606 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir lote 1 com RED antes | onde: app/inteligencia/views.py:115

## 1. Mapa dos lugares

Os oito lugares autorizados continuam abertos. O IN08 3/4 permanece curado.

| Lugar | Situação atual | Autoridade de destino |
|---|---|---|
| IN06 1/1 | O JavaScript substitui a data final por hoje. `app/templates/inteligencia/index.html:255` | `_filtros`, `app/inteligencia/views.py:48` |
| IN07 1/4 | Cartão multiplica passagem, viagens e dias úteis em float. `app/inteligencia/views.py:168` | `LinhaTransporte.custo_mensal`, `app/colaboradores/models.py:980` |
| IN07 2/4 | Detalhe repete a multiplicação. `app/inteligencia/views.py:475` | Mesmo método |
| IN07 3/4 | Cartão calcula VA por empresa. `app/inteligencia/views.py:170` | Função comum da Inteligência |
| IN07 4/4 | Detalhe repete o cálculo do VA. `app/inteligencia/views.py:487` | Mesma função |
| IN08 1/4 | Painel agrega os fechamentos. `app/inteligencia/views.py:129` | Função comum de totais |
| IN08 2/4 | Detalhe repete o predicado de extras superiores a dez horas. `app/inteligencia/views.py:403` | Consulta comum ao cartão |
| IN08 4/4 | PDF repete três agregações do painel. `app/inteligencia/views.py:553` | Mesma função de totais |
| IN08 3/4 | **Curado.** Detalhe de DSR consulta a competência oficial. `app/inteligencia/views.py:417` | `app/ponto/janelas.py:117` |

O defeito de origem permanece nos três filtros de férias. `app/inteligencia/views.py:108`, `:291`, `:301`.

A cópia contém o código consultado. A confirmação independente do hash é [nao verificado], pois ela não contém metadados Git. Os dois anexos foram lidos a partir do texto fornecido.

## 2. IN06 — Data final

| Etapa | Hoje | Depois |
|---|---|---|
| Formulário | GET com `data_inicio` e `data_fim`. Campo final renderiza hoje. | Renderiza a data final efetiva. `app/templates/inteligencia/index.html:17`, `:33` |
| `_filtros` | Interpreta `data_fim` em qualquer período. | Interpreta somente no personalizado. `app/inteligencia/views.py:48` |
| Painel | Consulta ausências com as duas datas, porém o contexto omite `data_fim`. | Entrega também `data_fim` ao template. `app/inteligencia/views.py:88`, `:183` |
| Texto do período | Mostra sempre hoje como término. | Mostra o término efetivo. `app/templates/inteligencia/index.html:37` |
| Detalhe | `FILTROS` envia hoje no personalizado. | Envia as duas datas efetivas. `app/templates/inteligencia/index.html:255`, `:272` |
| PDF | Recebe o mesmo `FILTROS` incorreto. | Recebe as duas datas efetivas. `app/templates/inteligencia/index.html:256` |

O PDF já filtra ausências por ambas as datas e escreve ambas no subtítulo. `app/inteligencia/views.py:532`, `:597`.

**Casos de borda**

- Data final vazia ou inválida termina em hoje. Data futura é limitada a hoje. `app/inteligencia/views.py:61–66`.
- Data inicial personalizada vazia ou inválida começa no primeiro dia do mês. `app/inteligencia/views.py:55–58`.
- Data final anterior à inicial permanece invertida, produzindo zero ausências no recorte delimitado. `app/inteligencia/views.py:67`, `:88`, `:256`, `:532`.
- Mês atual começa no primeiro dia do mês. Últimos 90 dias começa em hoje menos 90 dias. Ambos devem terminar em hoje, inclusive se chegaram datas antigas pelo formulário. `app/inteligencia/views.py:52–67`, `x_1_aval.txt:6` (anexo).

**Achado adicional:** o cartão e o detalhe de Sem ausência no período consideram apenas o limite inicial. É outra conta, comum aos dois leitores, que permanece fora dos oito lugares enumerados. `app/inteligencia/views.py:101`, `:249`.

## 3. IN07 — Benefícios

### VT

Assinatura proposta: `def custo_mensal(self, dias_uteis=None)`.

Retirar `@property`, calcular os dias somente quando o argumento for `None` e manter o retorno Decimal. Zero informado é válido e deve produzir custo zero. `app/colaboradores/models.py:979–985`.

Os outros leitores encontrados são:

- `app/colaboradores/views.py:2487` — soma da tela de linhas de transporte.
- `app/templates/colaboradores/linhas_transporte.html:59` — valor individual.

A tela de linhas de transporte pode calcular os dias uma vez, chamar o método para cada linha em memória e entregar o valor já calculado ao template.

Os dias úteis já vêm da mesma função nos dois leitores da Inteligência e no próprio modelo. Segunda a sexta, descontados feriados nacionais quando não há município. O mês é o civil de hoje. `app/inteligencia/views.py:163–164`, `:466–467`, `app/colaboradores/models.py:983–985`, `:1152–1163`, `app/core/feriados.py:57`.

Caso da lista: R$ 0,10 × 3 × 22 resulta em Decimal **6,60**. Hoje, a multiplicação em float resulta em `6.600000000000001`. O cartão mostra reais inteiros e o detalhe mostra duas casas. `app/inteligencia/views.py:168`, `:475`, `:481`, `app/templates/inteligencia/index.html:207`.

### VA

Uma função `_custos_va(hoje, empresa_id)` pode devolver configuração, quantidade de ativos e custo Decimal. A contagem deve vir de `Count` condicionado a `situacao='ativo'`, usando a relação `empresa__colaboradores`, com empresa carregada na mesma consulta. `app/colaboradores/models.py:323`, `:988–1007`, `app/inteligencia/views.py:170–176`, `:487–505`.

Somar VT e VA em Decimal, inclusive os vazios:

| VT | VA | Total |
|---:|---:|---:|
| 6,60 | 200,00 | 206,60 |
| 0 | 200,00 | 200,00 |
| 6,60 | 0 | 6,60 |
| 0 | 0 | 0 |

Casos propostos pela regra de composição do cartão. `app/inteligencia/views.py:177`, `app/docs/LEIS.md:138`.

## 4. IN08 — Jornada

O painel agrega quatro campos gravados: inconsistências, turnos abertos, horas extras e semanas de DSR perdido. O PDF agrega três deles e atualmente exibe somente inconsistências. `app/inteligencia/views.py:132–141`, `:553`, `:602–606`.

Os dois já consultam a competência corrente de cada empresa pelo juiz de janela. `app/inteligencia/views.py:129`, `:536`, `app/ponto/janelas.py:117–133`.

Unir:

- `_totais_jornada(qs_fech)` — quatro somas com zero para conjunto vazio, usadas pelo painel e pelo PDF.
- `_extras_acima_10h(qs_fech)` — queryset filtrado por `horas_extras__gt=10`, cujo `count()` abastece o cartão e cujas linhas abastecem o detalhe.

Hoje o predicado de extras é igual nos dois leitores, ambos estritamente acima de dez. `app/inteligencia/views.py:142`, `:403–414`.

O PDF conserva seus elementos atuais e passa a obter o total exibido da função comum. `app/inteligencia/views.py:602–606`.

## 5. Férias em 30 dias

| Filtro atual | Defeito |
|---|---|
| Cartão, `app/inteligencia/views.py:108–115` | Busca `aprovado` e conta períodos aquisitivos distintos. |
| Detalhe externo, `app/inteligencia/views.py:291–298` | Repete a seleção de períodos. |
| Detalhe interno, `app/inteligencia/views.py:301–305` | Repete o filtro e consulta os agendamentos de cada período. |

Os quatro estados válidos são `agendado`, `em_gozo`, `concluido` e `cancelado`. O literal `aprovado` não pertence ao catálogo. `app/ferias/models.py:298–321`.

Uma função comum deve consultar diretamente `AgendamentoFerias`, pela data de início, excluindo `AgendamentoFerias.CANCELADO`. O cartão conta os agendamentos e o detalhe lê os mesmos agendamentos, com colaborador e empresa carregados juntos. A L1 exige a mesma unidade entre contador e lista. `app/ferias/models.py:307–315`, `app/docs/LEIS-UI.md:12–20`.

Caso de origem, em dados de teste: [nao verificado]

| Hoje | Início | Estado | Entra |
|---|---|---|---|
| 05/01/2027 | 04/01/2027 | em_gozo | Não |
| 05/01/2027 | 05/01/2027 | em_gozo | Sim |
| 05/01/2027 | 20/01/2027 | agendado | Sim |
| 05/01/2027 | 04/02/2027 | concluido | Sim |
| 05/01/2027 | 05/02/2027 | agendado | Não |
| 05/01/2027 | 20/01/2027 | cancelado | Não |

Resultado esperado desse conjunto: **3 agendamentos e 3 linhas**, independentemente da situação gravada dos três não cancelados. `x_1_aval.txt:6` (anexo), `app/ferias/models.py:298–303`.

Para a pessoa isolada do caso de origem, resultado esperado: **1 no cartão e uma linha com seu nome**, em 05/01/2027. `x_1_aval.txt:4` (anexo).

Existem duas funções de férias próximas, com outros universos:

- `comecam_entre` admite somente agendado e em gozo. `app/ferias/services.py:46`, `:243–252`.
- `ferias_na_janela` admite agendamentos não cancelados que tocam o intervalo, inclusive os iniciados anteriormente. `app/ferias/services.py:49–56`.

O recorte específico autorizado cabe na função comum da Inteligência.

### Baixa da pendência

Sai a entrada inteira de duas linhas de `app/core/juizes.py:992–993`, família `tela`, grupo 5, e sua publicação derivada TELA-76. `app/docs/BACKLOG.md:3239`, `bin/gerar_backlog.py:145–155`.

Contagem estática do registro nesta cópia: **105 → 104** entradas. O contador deriva do tamanho da lista. `app/core/juizes.py:778–1080`, `:1519–1521`.

O selo que acusa a impressão desaparecida é `test_MORDE_pendente_curado_sai_da_lista`, em `app/core/tests/test_contract_juiz_tela.py:34–38`.

O teto atual é 106. Ao baixar, conferir o tamanho real, ajustar o teto a 104 e nomear a folga anterior de uma entrada, conforme as instruções do próprio teste. `app/core/tests/test_contract_juiz_tela.py:56–104`.

O `PASSIVO_RECALCULO_PIRAMIDE` contém FE05, destinado ao lote 2. `app/core/juizes.py:2127–2131`.

## 6. Leitores, testes e documentos existentes [nao verificado]

| Arquivo | Relação com o lote |
|---|---|
| `app/inteligencia/urls.py:6–9` | Entradas do painel, detalhes e PDF. |
| `app/core/tests/test_setas_voltar_origem.py:262` | Preservação dos filtros personalizados no retorno à Inteligência. |
| `app/inteligencia/tests/test_intel_juiz.py:64` | Exercita o painel inteiro. |
| `app/colaboradores/tests/test_dia_util_pelo_feriado.py:26` | Calendário nacional e municipal. |
| `app/ponto/tests/test_contract_juiz_feriado.py:82` | Exige consulta ao juiz de feriados. |
| `app/ponto/tests/test_selo_turnos_abertos_gravados.py:16` | Protege leitores do fechamento gravado. |
| `app/ponto/tests/test_aus_f6_vencidas_pelo_juiz.py:37` | Protege férias vencidas nos três leitores. |
| `app/core/tests/test_medida_turno_do_par.py:365` | Classifica a leitura do relógio em `LinhaTransporte.custo_mensal`. |
| `app/core/tests/test_piramide_dos_juizes.py:166` | Guarda dos recálculos por lugar. |
| `app/docs/TICKETS.md:970` | Registra a unificação da conta de dias úteis. |
| `app/docs/PENDENTES_RONALD.json:1328` | Registra efeito informativo do calendário de VT. |

**Testes que podem cair:** o selo de impressão desaparecida cai se a baixa de férias faltar. A classificação do relógio precisa de conferência caso a implementação altere a chamada de data atual. Mantendo-a dentro do ramo sem `dias_uteis`, preserva-se a leitura de hoje. `app/core/tests/test_contract_juiz_tela.py:34`, `app/core/tests/test_medida_turno_do_par.py:647`.

Nenhuma execução de teste foi feita nesta leitura. Resultado efetivo da suíte [nao verificado]. [nao verificado]

## 7. Consultas

Contagem estática das consultas diretamente identificáveis. Total HTTP com autenticação, middleware e template base [nao verificado].

| Caminho | Hoje | Proposta |
|---|---:|---:|
| VT cartão | 2 | 2 |
| VT detalhe | 2 | 2 |
| VA cartão, V configurações | 1 + 2V | 1 |
| VA detalhe, V configurações | 2 + V | 1 |
| Férias cartão | 1 | 1 |
| Férias detalhe, P períodos encontrados | 1 + P | 1 |
| Jornada cartão, E empresas | 3 + E | 3 |
| Jornada detalhe de extras | 2 + E | 2 |
| Jornada no PDF | 2 + E | 2 |

Fontes: `app/inteligencia/views.py:108–142`, `:163–176`, `:291–305`, `:403–406`, `:466–496`, `:536–553`.

Há ainda duas economias de carregamento necessárias para tornar fixo o número da tela:

- Carregar o dia de corte junto da empresa e entregar o objeto a `janela_atual`, evitando consultar novamente cada empresa. `app/ponto/janelas.py:48–64`, `:127–133`.
- Carregar o colaborador junto dos alertas. Hoje o template pode consultar um colaborador por alerta. `app/inteligencia/views.py:148`, `app/templates/inteligencia/index.html:61–62`.

Com essas duas pequenas alterações, o painel passa de **27 + E + 2V + A para 27 consultas identificáveis**, sendo A os alertas com colaborador acessado. Estimativa estática a confirmar no teste, incluindo as consultas descritas acima. `app/inteligencia/views.py:77–216`.

O ranking do PDF continua com seu leitor oficial de ausências, cujo custo completo depende dos registros. `app/folha/export.py:181–192`.

---

# 8. BRIEF — Pedido pronto ao construtor

**OBRA:** PIRAMIDE-DOS-JUIZES, lote 1.

Executar RED, cura, oito defeitos plantados, verificador e suíte. Teto de 65 linhas de produto e 100 de teste adicionadas, conforme `x_1_aval.txt:17–19` (anexo). Padrão: fonte única, sem autoridade nova no registro. `CLAUDE.md:14–16`, `app/docs/GLOSSARIO.md:11–12`.

### leitores:

```text
app/inteligencia/views.py:77 — painel e filtros.
app/inteligencia/views.py:224 — detalhe e filtros.
app/inteligencia/views.py:291 — detalhe de férias.
app/inteligencia/views.py:403 — detalhe de extras.
app/inteligencia/views.py:460 — detalhes financeiros.
app/inteligencia/views.py:511 — PDF.
app/templates/inteligencia/index.html:33 — campo final.
app/templates/inteligencia/index.html:117 — contador de férias.
app/templates/inteligencia/index.html:180 — cartões de jornada.
app/templates/inteligencia/index.html:207 — cartões de benefícios.
app/templates/inteligencia/index.html:255 — parâmetros do detalhe e PDF.
app/colaboradores/views.py:2487 — total individual de VT.
app/templates/colaboradores/linhas_transporte.html:59 — custo individual de VT.
app/ponto/janelas.py:117 — universo da competência.
app/core/juizes.py:992 — pendência do caso de origem.
app/core/views.py:440 — outro leitor do juiz de competência.
app/ferias/services.py:243 — consulta de início com universo próprio.
app/core/tests/test_contract_juiz_tela.py:34 — selo da pendência.
```

### escritores:

```text
app/colaboradores/services/beneficios.py:36 — criação de linha de VT.
app/colaboradores/services/beneficios.py:41 — desativação de linha de VT.
app/colaboradores/services/beneficios.py:47 — configuração de VA.
app/colaboradores/services/colaborador.py:126 — gravação cadastral, inclusive situação.
app/colaboradores/services/estrutura.py:90 — alteração do corte empresarial.
app/core/views_config.py:43 — cadastro de feriados.
app/ferias/services.py:273 — agendamento de férias.
app/ferias/services.py:679 — cancelamento administrativo.
app/ferias/services.py:758 — remarcação.
app/ferias/services.py:765 — aprovação de solicitação.
app/ferias/services.py:957 — alinhamento de status.
app/ponto/services/ausencia.py:391 — registro de ausência.
app/ponto/services/fechamento.py:1235 — gravação de horas extras.
app/ponto/services/fechamento.py:1292 — gravação de turnos abertos.
app/ponto/services/fechamento.py:1380 — gravação de inconsistências e DSR perdido.
```

O lote altera leitores e carregamento de dados. Os escritores de negócio acima estão fora do patch, pelo proibido do aval. `x_1_aval.txt:19` (anexo).

### decisoes:

Identificadores locais do brief, conforme a certificação por casos da L-110. `app/docs/LEIS.md:138`.

- **L-1** — Personalizado de 01/12 a 10/12, ausência em 15/12, resulta em zero no painel, detalhe de faltosos e PDF. `app/inteligencia/views.py:88`, `:256`, `:532`.
- **L-2** — Ao voltar de 01/12 a 10/12 para Mês atual, em 31/12, o término passa a 31/12 e a ausência do dia 15 entra uma vez. `app/inteligencia/views.py:48–67`.
- **L-3** — Data final vazia ou inválida termina em hoje, data futura é limitada a hoje e intervalo invertido conserva zero ausências delimitadas. `app/inteligencia/views.py:61–67`.
- **L-4** — Passagem Decimal 0,10, três viagens e 22 dias úteis resulta em 6,60 nos dois leitores, com zero dias resultando em 0. `app/colaboradores/models.py:980–985`.
- **L-5** — VA de 100 para dois ativos resulta em 200, e adicionar VT de 6,60 resulta em 206,60, inclusive quando qualquer parcela está vazia. `app/colaboradores/models.py:993`, `app/inteligencia/views.py:175–177`.
- **L-6** — Dois fechamentos correntes com inconsistências 2 e 3, abertos 1 e 4, extras 10 e 12, DSR 0 e 2 resultam em totais 5, 5, 22 e 2. `app/inteligencia/views.py:132–141`.
- **L-7** — Extras de 9,99h, 10h e 10,01h produzem contador 1 e uma única linha no detalhe. `app/inteligencia/views.py:142`, `:403`.
- **L-8** — Em 05/01/2027, férias agendadas para 20/01 produzem contador 1 e uma linha nominal, com os limites 05/01 e 04/02 incluídos. `x_1_aval.txt:4–6` (anexo).
- **L-9** — Duas frações válidas do mesmo período aquisitivo produzem contador 2 e duas linhas. `app/docs/LEIS-UI.md:12–20`, `app/ferias/models.py:311–315`.

### Testes vermelhos propostos [nao verificado]

- T1 — Conferir campo, texto, `FILTROS` renderizado, detalhe e conteúdo do PDF com a data final personalizada. `app/templates/inteligencia/index.html:33`, `:37`, `:255`.
- T2 — Reenviar a data final antiga com `periodo=mes` e `periodo=trimestre`, exigindo término em hoje. `app/inteligencia/views.py:61`.
- T3 — Exigir custo VT Decimal, argumento de dias úteis respeitado e consulta de feriados feita uma vez, mesmo com várias linhas. `app/inteligencia/views.py:168`, `:475`.
- T4 — Exigir que cartão e detalhe chamem o método de VT, além de conferir o valor formatado. `app/colaboradores/models.py:980`.
- T5 — Exigir função comum de VA, empresa sem ativos, exclusão de inativos e soma dos benefícios com cada parcela vazia. `app/inteligencia/views.py:170–177`, `:487–505`.
- T6 — Conferir totais pela competência oficial de empresas com cortes distintos e comprovar que painel e PDF chamam a mesma função. `app/ponto/janelas.py:117`, `app/inteligencia/views.py:553`.
- T7 — Conferir a fronteira estrita de 10h e o mesmo queryset nos dois leitores. `app/inteligencia/views.py:142`, `:403`.
- T8 — Conferir o caso de origem, ambas as pontas, cancelado, outra empresa e duas frações do mesmo período, incluindo o limite de uma consulta no detalhe. `app/inteligencia/views.py:108–115`, `:291–305`.

Os testes de identidade da função comum são necessários nos lugares em que a conta antiga já dava o resultado esperado. `CLAUDE.md:14–25`. [nao verificado]

### Oito defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| M1 — Reintroduzir hoje no `FILTROS`. `app/templates/inteligencia/index.html:255` | T1 |
| M2 — Aceitar a data final antiga em Mês atual. `app/inteligencia/views.py:61` | T2 |
| M3 — Voltar à multiplicação float no cartão de VT. `app/inteligencia/views.py:168` | T3 |
| M4 — Voltar à multiplicação própria no detalhe de VT. `app/inteligencia/views.py:475` | T4 |
| M5 — Reintroduzir a conta própria no detalhe de VA. `app/inteligencia/views.py:495–496` | T5 |
| M6 — Reintroduzir agregação própria no PDF. `app/inteligencia/views.py:553` | T6 |
| M7 — Trocar `gt=10` por `gte=10`. `app/inteligencia/views.py:403` | T7 |
| M8 — Voltar a contar períodos aquisitivos distintos nas férias. `app/inteligencia/views.py:115` | T8 |

### Estimativa de linhas adicionadas

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/inteligencia/views.py` | 46 | |
| `app/inteligencia/index.html` em `app/templates/` | 3 | |
| `app/colaboradores/models.py` | 5 | |
| `app/colaboradores/views.py` | 5 | |
| `app/templates/colaboradores/linhas_transporte.html` | 1 | |
| `app/ponto/janelas.py` | 2 | |
| `app/core/juizes.py` — baixa e ponteiro | 2 | |
| `app/inteligencia/tests/test_piramide_lote1.py` — proposto | | 94 |
| `app/core/tests/test_contract_juiz_tela.py` | | 3 |
| **Total estimado** | **64/65** | **97/100** |

Estimativa de implementação, diff ainda [nao verificado].

## 9. Perguntas de lei e conferência do aval

- **Intervalo invertido:** o aval determina o transporte da data final, mas não especifica recusa ou correção automática quando ela precede a inicial. Preservar a resposta existente de intervalo vazio nesta fatia. Qualquer mudança desse comportamento pede decisão própria. Lei lida: `app/docs/LEIS.md:138`, `app/inteligencia/views.py:61–67`.
- **Sem ausência no período:** há autorização para ampliar o IN06 a esse contador, que ignora a ponta 

[truncado em 20000 de 20774 caracteres]

## 02/01 00:15 · sessao 6db3e109e38c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: corrigir abertura da gaveta fora do recorte | onde: app/colaboradores/views_uniformes.py:114

**Bloqueio**

- Com A escolhido, Pedir permite buscar uma pessoa de B. Se ela já tiver um pedido aberto da peça, a volta abre automaticamente a gaveta desse pedido, mantendo o aviso de A. A lista respeita o recorte, mas a gaveta exibe B. `app/colaboradores/services/uniformes.py:90`, `app/colaboradores/views_uniformes.py:114`, `:130`, `:146`, `:177`.
- A correção deve preservar a escolha da aba e impedir essa abertura automática fora do recorte, conservando os direitos existentes.

**Demais verificações**

1. **Quem vê.** Lista, barra, Histórico e PDF partem do universo autorizado e depois aplicam o supervisor. Central, supervisão e contas sem direito conservam suas permissões. Foto e Pedir mantêm as autorizações anteriores. `app/colaboradores/views_uniformes.py:48`, `:55`, `:165`, `:250`, `app/colaboradores/services/uniformes.py:60`.
2. **De quem é o pedido.** Vale o posto do pedido, inclusive após mudança da ficha. Posto sem dono, inativo ou ausente entra em Sem supervisor. Com dois donos ativos elegíveis, vence o vínculo de maior PK. `app/colaboradores/views_uniformes.py:55`, `app/colaboradores/services/estrutura.py:242`.
3. **Escolha.** A sessão recebe somente os gestos marcados. Endereço explícito, inclusive vazio, prevalece sobre a sessão. X, troca e retorno pela própria aba seguem esse contrato. Valores inválidos produzem lista vazia. `app/core/filtro.py:75`, `:176`, `app/templates/core/_vendo_so.html:5`, `app/colaboradores/views_uniformes.py:34`.
4. **Números.** Barra, lista e PDF usam o mesmo universo recortado. A pílula do Painel continua global, conforme o aval. `app/colaboradores/views_uniformes.py:55`, `:72`, `:88`, `app/colaboradores/services/uniformes.py:257`.
5. **Outras telas.** O campo continua opcional. A Central conserva seu layout e os demais consumidores dos mixins conservam o comportamento anterior pelo argumento padrão. `app/templates/core/_filtro_campos.html:30`, `app/chamados/views.py:885`, `app/colaboradores/mixins.py:203`, `:243`.
6. **Consultas.** Um mapa compartilhado de donos, carregamento conjunto dos pedidos e passos, recorte em memória. A prova cobre 500 pedidos e 11 postos adicionais. `app/colaboradores/views_uniformes.py:50`, `app/colaboradores/services/uniformes.py:231`, `app/colaboradores/tests/test_uniformes.py:294`.
7. **Celular.** A casca do aplicativo ignora a sessão, oculta o campo e aceita o parâmetro explícito. A futura peça 3 ainda precisa de sua própria porta, pois a conta de Campo continua barrada. `app/core/filtro.py:78`, `app/colaboradores/views_uniformes.py:105`, `app/colaboradores/services/uniformes.py:38`.
8. **Gravação.** As portas de pedido, passos e catálogo conservam suas regras. `app/colaboradores/services/uniformes.py:75`, `:143`, `:197`.
9. **Teto.** Conferido pelos acréscimos do patch fornecido, 36/40 de produto e 70/70 de teste. `x_3_construtor.md:21`, `:22`. [nao verificado]
10. **Provas.** O placar fornecido registra quatro curas verdes e os 11 defeitos plantados capturados. `x_2_placar.txt:1`, `:5`, `:15`. Execução nesta cópia [nao verificado].

**Fila**

1. `q=` ou `pedido=` vazio no endereço também suspende a escolha guardada. Ocorrência por navegação normal [nao verificado]. `app/colaboradores/views_uniformes.py:52`.
2. Caso de origem completo das três telas, por mouse e teclado, e comportamento da futura peça 3 [nao verificado]. A sonda de Uniformes dispara a escolha por JavaScript. `app/colaboradores/tests/test_smoke_uniformes.py:112`.

## 02/01 00:14 · sessao 375d606c0c9f · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir as contraprovas e plantar os REDs | onde: app/ponto/calculador/he_diaria.py:165

C = `app/ponto/calculador/`; T = `app/ponto/tests/`; M = `T/test_o280_fechamento.py`.

**BLOQUEIOS — contas pela regra, respostas deduzidas do código**

1. **Retém minutos normais.** CLT, cinco dias de 528 min, carga 2.520. Segunda com entrada às 07h, marco 08h, saída 17h48, pausa 12–13h e HE recusada. A entrada antecipada já saiu do trabalho. Semana deve 5×528−2.520=120. `_retidos` retira mais 60 do trabalho normal. A semana responde 60. `app/docs/LEIS.md:117`, C/pausa_janela.py:122–126, C/he_diaria.py:146–165, C/ajustes_semanais.py:95.
   - **Noite:** cinco jornadas 22–07, pausa 02–03, segunda entra às 21h, HE recusada. Excedente legal=5×480×8/7+60−2.520=282,857. Retirar 60 diurnos deixa 222,857. O código retém 60 noturnos legais de 68,571 e oferece 214,286. C/he_diaria.py:44–50,67; C/ajustes_semanais.py:27–40.
   - **Partido:** segunda 07–12/16–20, grade 08–12/16–20, recusa; quatro dias de 528. Excedente=480+2.112−2.520=72. Retém 60 já excluídos da entrada e oferece 12. C/he_diaria.py:129–165.
   - **Efeito novo no horista:** cinco dias de 480, segunda antecipa 60 sem decisão, janela exclui a entrada. Normais=2.400/6=400. A volta incorpora os retidos indevidos em `legais` e responde 390. C/ajustes_semanais.py:121,159.

2. **Feriado com pausa suprimida.** Grade 08–17, previsto 480, feriado em dobra, intervalo de 60 indenizável, batidas 08–17, consulta falhou. Espera correta da dobra=540−60=480. Código publica 540 em HE100 e seu subconjunto feriado, incluindo os 60 já indenizados. C/he_diaria.py:102–111, C/fechamento.py:63–67; controle autorizado T/test_v3_he_diaria_dos_julgados.py:78–83.

3. **Espera noturna perdida.** CLT, grade 22–06, pausa 02–03, saída 07h sem decisão, prorrogação vigente. Esperam 60 de HE50, todos noturnos. HE50 recebe espera 60; HE50 noturna recebe espera zero. A subdivisão é conhecida. C/noturno.py:117–118, C/fechamento.py:59–67.

4. **Consulta vira dúvida.** Grade CLT 08–14, intervalo indenizável, saída 14h30, consulta indisponível. Autorização muda o piso de intervalo de 15 para 60. A intrajornada devolve causa de consulta; semana incorpora a causa numa representação textual com data. O reflexo sai `duvida`, pois `_rubrica` procura a causa literal. `app/escala/models.py:10–24`, C/intrajornada.py:30–47, C/ajustes_semanais.py:82–92,141–149, C/fechamento.py:39,93.

**D-1 A D-11 — casos do brief**

- D-1. Cumpre. Fevereiro de 2027, 20×504+3×120=10.440, 120 pagos, 120 pendentes, reflexo conhecido 20. C/fechamento.py:123, M:71–79.
- D-2. Cumpre. 480+4×528−2.520=72; retenção negativa vazia. C/he_diaria.py:64, T/test_v3_ajustes_semanais.py:118–120.
- D-3. Cumpre o caso original. 420×8/7+60+4×525−2.520=120. Pausa e espera distintas; extra semanal zero. C/he_diaria.py:162–165, T/test_v3_ajustes_semanais.py:121–126. Ressalva do bloqueio 1.
- D-4. Cumpre o caso original. 180−120=60 à espera em HE100. C/he_diaria.py:150–165, M:175–177. Bloqueios 2–3.
- D-5. Cumpre. 5×528−2.520=120 por semana, sem atribuição a nenhuma das quatro classes. C/fechamento.py:94–95, M:178–184.
- D-6. Cumpre o caso original: 120 pendentes semanais e reflexo 120/6=20, ambos `consulta`. C/noturno.py:116, C/ajustes_semanais.py:107,141–142. Bloqueio 4.
- D-7. Cumpre. Saída órfã, zero conhecido, trabalho indeterminado. C/fechamento.py:54–57, M:128–130.
- D-8. Cumpre. 10.080+240=10.320 trabalhados pelo isento. C/fechamento.py:68–75, M:155–156.
- D-9. Cumpre. Três semanas conhecidas, 3×2.520/6=1.260, quarta em dúvida. C/ajustes_semanais.py:149, C/fechamento.py:96–97, M:188–192.
- D-10. Cumpre. Plantão aberto, HE indeterminada, reflexo não respondido. C/fechamento.py:84–85, M:161–162.
- D-11. Cumpre. `AnnAssign` recolhe `a` e identifica `a()`. Os ramos autorizados são verificados e retirados da busca externa. T/test_s5b_porta_unica.py:72–94,104–105,708–711.

As contas acima derivam dos casos do brief. Execução independente [nao verificado].

**PONTOS DA LEITURA ANTERIOR**

- Fechados: 1, 3, 9, 10, 11, 12 e 13, conforme D-1, D-2 e D-7 a D-11 acima.
- Reservados: 2, 8 e 14, conforme triagem fornecida. C/dia_e_pares.py:112, C/fechamento.py:104,31.
- Ainda abertos: 4, 5 e 7, pelas contraprovas 1–4. C/he_diaria.py:102,165, C/fechamento.py:63–67,93.
- Ponto 6 fechado. C/fechamento.py:94–95.

**CONTROLES ADICIONAIS**

- Pausa no meio: jornada 22–08 sem pausa, sem prorrogação, previsto 360. Indeniza 05–06 e retém 04–05 mais 06–08: 60+180 relógio, distintos. C/he_diaria.py:26–34,162–165.
- Degrau parcialmente consumido: 60 declarados e 90 pendentes resultam em espera 60 a 50% e 30 a 100%. Folga pendente de 240 fica na rubrica própria. C/he_diaria.py:150–165, C/fechamento.py:63–67.
- Janela corte 1: fevereiro 01–28, abril 01–30, março 01–31. Cortes 2 a 28 conservam a fórmula anterior. Padrão continua 2 para os leitores existentes, inclusive `app/folha/export.py:55` e `app/ponto/views.py:1024`. `app/ponto/janelas.py:23–79`.
- Partes somam conhecido e espera por construção. Repetição com ordem invertida coberta pelo teste mensal. C/fechamento.py:43–46,114, M:193–197.
- Teto pelo anexo x_1: produto 16+1+150+21+3+9+15+5=**220**; testes 197+19+2+10=**228**, selo excluído. Numstat independente e hash [nao verificado]. [nao verificado]
- Placar fornecido: 2.572 testes, 12 defeitos plantados pegos. Anexo x_8:1–15. [nao verificado]

**FAMILIA / FILA**

1. Comparação direta de dobra com zero. C/lavratura_dia.py:90.
2. Espera HE100 inferior a um segundo pode ser subtraída de HE50 sem chegar à HE100. C/fechamento.py:65–67.
3. Ordem e isolamento entre várias pessoas ainda sem prova mensal. M:193–197.
4. RED mensal específico de SDF e órfão exatamente na virada ainda [nao verificado]. M:123–130,157–162.

Ocorrência das contraprovas em produção [nao verificado]. Leitura somente.

## 02/01 00:13 · sessao a32f5a7c691b · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: conferir e escrever o lote 1 | onde: CLAUDE.md:214 [nao verificado]

**a) Conferência por lote**

1. **Inteligência — verde.** Caso de origem confirmado: status `aprovado` inexistente nas férias. IN06 também confirmado. `app/inteligencia/views.py:111,255` e `app/ferias/models.py:298`.
2. **Férias — verde.** Juízes existentes. A conferência após a trava reforça a proteção do saldo. `app/ferias/models.py:235,247,342,353` e `app/ferias/services.py:695`.
3. **Holerites — verde.** A emenda expressa da L3 permite a mudança pretendida. A ciência continua sendo ato do titular. `app/docs/LEIS-UI.md:31` e `app/holerite/views.py:1485`.
4. **Robô e aplicativo — verde.** A consulta do lote é somente leitura. A validação das opções já tem autoridade definida. `app/chamados/services/validacao.py:1583` e `app/chamados/services/disputa_emissao.py:1616`.
5. **Miúdos — verde.** As três mudanças reaproveitam regras existentes. `app/pautas/services.py:322`, `app/escala/models.py:1235` e `app/core/regua_cct.py:279`.
6. **Ponto e folha — verde.** Adesão, DNA e descrição de rubricas têm fontes existentes. `app/ponto/services/adesao.py:32`, `app/escala/models.py:378` e `app/folha/rubricas.py:11`.
7. **Crons — verde.** A travessia da produção pode servir ao ensaio. Construtor opus correto. `app/config/crons.py:1984,2106` e `.claude/skills/codex-e-agentes/SKILL.md:24`.
8. **SO REGISTRAR — verde.** Observação 1: o defeito atual contraria a L4, mas seu destino foi expressamente determinado pelo aval. As portas recusam quem não tem direito. `app/docs/LEIS-UI.md:39` e `app/ferias/views.py:290,350`.

**b) Dinheiro, gravado, migration e registro**

Nenhum lote prevê alterar valor pago, gravar fechamento exportado, criar migration ou declarar juiz novo. FE09 acrescenta uma recusa antes das escritas existentes. `CLAUDE.md:193`, `app/ferias/services.py:695` e `app/core/juizes.py:2127`. Resultado futuro na sombra [nao verificado].

**c) Holerites**

A emenda é compatível com a matriz, que conta pessoas com pelo menos um recibo sem assinatura. A seleção para envio já utiliza o recibo da linha. `app/holerite/matriz.py:154` e `app/holerite/views.py:584`.
O primeiro visto pelo titular é compatível com a regra de entrega e com o comportamento atual do aplicativo. `app/api/views.py:1273` e `app/holerite/views.py:1463`.
Observação 2: o caso de PDF indisponível merece prova, pois a entrega pode devolver 404. `app/holerite/views.py:1368`.
Observação 3: o AVISO sobre lembrete precisa de precisão. O reenvio manual considera o visto, mas o cron continua lembrando quem não assinou. `app/holerite/servicos.py:103` e `app/holerite/management/commands/lembrar_holerites.py:76`.

**d) Extra declarada**

Só troca a fonte da leitura da célula nova. O método de `TipoEscala` devolve os mesmos dois valores. Não exige `!` nesse escopo. `app/escala/models.py:378,392,1480`, `app/ponto/management/commands/gerar_celulas.py:128` e `CLAUDE.md:193`.

**e) Mão única**

Executei `bin/mao_unica.py` sobre os caminhos previstos. Mão única: **3, 5 e 6**. O **2** também será se tocar `ferias/models.py`. Seus demais caminhos previstos deram mão dupla. **1, 4 e 7** deram mão dupla. A classificação definitiva depende do diff. `bin/mao_unica.py:26,31,254`. A leitura final dos cinco lotes expressamente exigidos permanece obrigatória.

**f) Vez, alternância e teto**

Corretos. Lote impedido cede a vaga ao seguinte. Respeitam-se a alternância, os tetos individuais, as duas voltas e o comboio montado. `CLAUDE.md:214,277` e `.claude/skills/raias-e-pouso/SKILL.md:42`.

Observação 4: preservar os consumidores atuais da propriedade `custo_mensal` ao permitir dias úteis previamente calculados. `app/colaboradores/views.py:2487`.
Observação 5: anexos locais ausentes. Conferência feita pelos textos fornecidos. Estado efetivo da produção, construtores abertos e registro dos avais recentes [nao verificado].

## 02/01 00:10 · sessao dacf60baf390 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/core/tests/test_modelo_da_casa.py:44

**Construção entregue na cópia.**

- **L-1.** Dez telas na linha da L13. `app/docs/LEIS-UI.md:222`
- **L-2.** Quatro provas locais executadas e dez referências externas conferidas pelo carregador. `app/core/tests/test_modelo_da_casa.py:23-57,127-131`
- **L-3.** Retirada a chamada duplicada de Colaboradores. `app/core/tests/test_modelo_da_casa.py:30,127-131`
- **L-4.** Rejeição de lista vazia, nome repetido, nome sem prova e referência inexistente. `app/core/tests/test_modelo_da_casa.py:48-56`
- **L-5.** Importação dos módulos externos por `import_module` durante os testes. `app/core/tests/test_modelo_da_casa.py:54`
- **L-6.** Medidas preservadas. `app/core/tests/test_modelo_da_casa.py:90-125`

**RED-CERTO — resultados esperados [nao verificado por execução]**

| Teste | Motivo do RED na BASE | Mutante | [nao verificado]
|---|---|---|
| `test_dez_telas_aprovadas` | Lista vazia | Esvaziar a lista da L13 |
| `test_prova_inexistente` | Referência inexistente aceita | Retirar a conferência pelo `TestLoader` |
| `test_guarda_da_lei` | Nome repetido aceito | Retirar a comparação dos comprimentos |

`app/core/tests/test_modelo_da_casa.py:201-213`

**Cinco defeitos a plantar [nao verificado por execução]**

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| Acrescentar `"Sem prova"` | `test_dez_telas_aprovadas:211` |
| Repetir `"Central"` | `test_guarda_da_lei:204` |
| Apontar Postos para método inexistente | `test_prova_inexistente:207` |
| Aumentar linha de Postos para 30px | `app/colaboradores/tests/test_postos_no_modelo.py:47` |
| Retirar arredondamento da gaveta de Ausências | `app/ponto/tests/test_smoke_gaveta_ausencia.py:29` |

Os três primeiros testes pertencem a `app/core/tests/test_modelo_da_casa.py`.

**Teto conferido por `git diff --numstat HEAD`.**

| Arquivo | Entram | Teto |
|---|---:|---:|
| `app/docs/LEIS-UI.md` | 1 | 10 |
| `app/core/tests/test_modelo_da_casa.py` | 40 | 40 |

Conferência estática das dez telas e 14 referências concluída. Diff entregue sem commit. Suíte, RED e mutantes [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0.

## 02/01 00:05 · sessao 4f103959e0a6 · TEXTO-CRU-EM-COMANDO · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED-CERTO e APROVA-DIFF | onde: app/templates/ponto/fila_justificativas.html:68

**Troca aplicada integralmente.** Os 13 hashes dos arquivos resultantes coincidem com os do anexo `x_1_troca.patch`. HEAD permanece na BASE solicitada. [nao verificado]

### Decisões

- **T-1:** escape na saída com `hxEsc`. Gravadores preservados. `app/templates/core/dashboard2.html:261`, `app/chamados/services/regularizacao_ext.py:71`, `app/colaboradores/views.py:1587`.
- **T-2:** aplicado `urlencode`. `app/templates/ponto/fila_justificativas.html:68`.
- **T-3:** guarda ampliada por forma, sem lista de exceções. `app/core/tests/test_contract_template_bem_formado.py:129`.
- **T-4:** foto abre por `this.src`. `app/templates/core/dashboard2.html:249`.
- **T-5:** aparência no navegador [nao verificado].
- **T-6:** TV carrega `hxEsc` antes da montagem inicial. Calendário usa `Number(t.tamanho)` durante a carga. `app/templates/core/painel_tv.html:7`, `app/templates/escala/folga_calendario_editar.html:114`.

Concordo com a troca proposta.

### RED e mutantes

| Teste | Mutante a aplicar | [nao verificado]
|---|---|
| Dashboard, `test_smoke_texto_cru.py:39` | Retirar `hxEsc` da observação. |
| Turnos, `test_smoke_texto_cru.py:44` | Retirar `hxEsc` do nome. |
| TV, `test_smoke_texto_cru.py:47` | Retirar `hxEsc` de `exib`. |
| Status, `test_smoke_texto_cru.py:50` | Retirar `urlencode`. |
| Guarda, `test_contract_template_bem_formado.py:205` | Suprimir a detecção de campos após textos entre aspas. |

Sintaxe Python conferida. Execução dos RED, mutantes e suíte [nao verificado], conforme atribuição à sessão. [nao verificado]

### Teto

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 36 | 45 |
| Testes | 80 | 90 | [nao verificado]

Contagem conferida por `git diff --numstat HEAD`, somando as 53 linhas do novo `app/core/tests/test_smoke_texto_cru.py:1`.

Diff entregue na cópia, pendente de certificação.

## 02/01 00:04 · sessao be6f3736e468 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | defeitos T=6 B=2 | proximo: RED e construção em dois commits | onde: app/templates/colaboradores/partials/painel_posto.html:90

## A — A caça

O arquivo `x_1_aval.txt` não estava na cópia. Usei o aval transcrito no pedido. A confirmação do hash e os resultados em produção ficam [nao verificado].

Nas referências abaixo, `painel_posto.html`, `_posto_semana.html` e `_gaveta_posto_script.html` são os arquivos de `app/templates/colaboradores/partials/`.

### Inventário da gaveta

| Elemento na tela | Promessa e funcionamento comprovado |
|---|---|
| Nome do posto em Postos | Abre por clique ou Enter no botão da linha. `_postos_tabela.html:14-17` → `abrirPainelPosto`, `_gaveta_posto_script.html:26-33`. |
| Nome do posto em Gestão de campo | Abre a mesma gaveta quando possui os dois direitos de leitura. `app/templates/core/partials/_supervisores_moldes_postos.html:4`, `app/core/views_painel_campo.py:130`. |
| Fechar × | Fecha a gaveta e dispara `drawer:fechou`. Escape também fecha. `app/templates/core/_drawer_generico.html:8,100-120`. |
| Nome, empresa, praça, supervisor | Cadastro do posto e dono consultado por `donos_dos_postos`. `painel_posto.html:14-16`, `app/colaboradores/views.py:729-733`. |
| Aguardando revisão do DP | Depende de `posto.revisar`. `painel_posto.html:25-27`. |
| Trocar | Abre a lista de supervisores somente no clique. `_gaveta_posto_script.html:182-203`. |
| Escolher | Mesmo mecanismo quando o posto está sem supervisor. `painel_posto.html:18`. |
| Campo Supervisor | Lista os habilitados e a opção sem supervisor. Preserva o titular impedido de receber novos postos. `_gaveta_posto_script.html:182-197`. |
| Gravar supervisor | POST de `supervisor` e `visto`, pela porta da supervisão. `_gaveta_posto_script.html:205-211`, `app/core/views_supervisao_campo.py:154-164`. |
| Sem supervisor | POST para retirar o supervisor atual. `_gaveta_posto_script.html:210`, `app/core/views_supervisao_campo.py:161`. |
| Desfazer | Envia o identificador do ato à porta `supervisao_campo_desfazer`. `_gaveta_posto_script.html:275-276`, `app/core/views_supervisao_campo.py:167-169`. |
| Equipe (N) | Mostra os colaboradores ativos vinculados no cadastro. `painel_posto.html:34`, `app/colaboradores/services/gaveta_posto.py:28-42`. |
| Matrícula | `c.matricula_hasner`. A ficha completa mostra o mesmo campo. `painel_posto.html:57`, `app/templates/colaboradores/detalhe.html:12`. |
| Escala de hoje | Tipo do vínculo vigente no dia e eventual divergência de posto. `painel_posto.html:58`, `app/colaboradores/services/gaveta_posto.py:39-50`. |
| Entrada | Horário da entrada do turno aberto, com data quando anterior a hoje. `painel_posto.html:59`. |
| Marca verde | Existe se houver turno aberto. `painel_posto.html:56,70`, `app/colaboradores/services/gaveta_posto.py:31-35`. |
| Abrir | Abre a ficha da pessoa no drawer genérico. `painel_posto.html:61`, `app/templates/core/_drawer_generico.html:129-151`. |
| Tirar do posto | Confirma e envia `colab_id`. `_gaveta_posto_script.html:174-178`, `app/colaboradores/views.py:857-884`. |
| Adicionar colaborador | Abre a aba e solicita a lista de candidatos. `painel_posto.html:36-37`, `_gaveta_posto_script.html:35-40`. |
| Sem posto | Restringe a ativos sem posto cadastrado. `app/colaboradores/views.py:758-761`. |
| Mesma praça | Restringe aos postos da praça, excluindo o destino. `app/colaboradores/views.py:759-763`. |
| Todos | Ativos de fora do posto atual. `app/colaboradores/views.py:758-764`. |
| Buscar por nome ou CPF | Consulta cumulativa a partir de dois caracteres. Uma letra mantém o universo do recorte. `app/colaboradores/views.py:755-763`, `test_gaveta_do_posto.py:406-413`. |
| Caixa de seleção de pessoa | Guarda pessoa e posto observado, inclusive entre filtros diferentes. `_gaveta_posto_script.html:92-125`. |
| Desmarcar × | Retira a seleção local e desmarca a caixa correspondente. `_gaveta_posto_script.html:122-126`. |
| Pôr N pessoas no posto | N vem das marcações locais. Envia `colab_id` e `posto_de_<id>`. `_gaveta_posto_script.html:128-132,291-299`. |
| Semana | Busca `?semana=` somente quando a aba é aberta. `_gaveta_posto_script.html:39,43-53`, `app/colaboradores/views.py:725-727`. |
| ← Semana anterior | Solicita a segunda-feira anterior. `_posto_semana.html:13`, `app/colaboradores/services/gaveta_posto.py:63`. |
| Período da semana | Segunda a domingo, incluindo ano. `_posto_semana.html:14`, `app/escala/services/semana_do_posto.py:51`. |
| → Semana seguinte | Solicita a segunda-feira seguinte. `_posto_semana.html:15`. |
| Sete datas e estados diários | Vêm de `grade_do_posto` e `CelulaDia`. `_posto_semana.html:23-29`, `app/colaboradores/services/gaveta_posto.py:53-69`. |
| Oito estados da legenda | Vêm de `SITUACOES`, na ordem definida pelo serviço. `_posto_semana.html:38-39`, `app/colaboradores/services/gaveta_posto.py:16-25`. |
| Dados do posto | Exibe praça, cidade, endereço, número e estado. `painel_posto.html:98-107`. |
| Latitude, longitude e raio | Campos do cadastro, coordenadas exibidas com cinco casas. `painel_posto.html:110-116`, `app/templates/colaboradores/posto_form.html:89-97`. |
| Mapa | Carrega Google Maps ao abrir Dados, com marcador, zoom 16 e círculo do raio. `_gaveta_posto_script.html:55-69`. |
| Abrir no Google Maps | Link externo com as coordenadas cadastradas. `painel_posto.html:118-119`. |
| Editar posto | GET `postos/<pid>/editar/`, função `form_posto`. `painel_posto.html:128-130`, `app/colaboradores/urls.py:49`. |
| Desativar posto | Confirma e envia POST. Recusa enquanto houver colaboradores ativos. `painel_posto.html:131-135`, `app/colaboradores/views.py:1085-1098`. |
| Reativar posto | Mesma porta, grava `ativo=True`. `app/colaboradores/views.py:1099-1103`. |
| Avisos e recusas | Busca, semana e mapa exibem falhas. POST 409 informa motivo e atualiza a seleção ou gaveta. `_gaveta_posto_script.html:43-88,137-172`. |

### Números comparados

- **Equipe:** bate com Colab. de Postos (`app/colaboradores/models.py:281`) e com Gestão de campo (`app/core/views_supervisao_campo.py:44-53`). O teste `test_a_tabela_e_a_gaveta_contam_a_mesma_gente` cobra quatro pessoas e um turno aberto (`app/core/tests/test_painel_campo_postos.py:95-102`).
- **Durante a gravação:** a lista de fundo permanece temporariamente antiga. O teste exige 1 antes, 1 com a gaveta aberta e 3 depois de fechar. É comportamento existente que deve ser preservado (`app/core/tests/test_smoke_gaveta_do_posto.py:231-254`).
- **Semana:** compartilha `grade_do_posto` com a apuração semanal. Cadastro e escala podem divergir legitimamente. `test_e_a_grade_do_posto_com_hoje_e_futuro_em_previsto` compara célula por célula (`test_gaveta_do_posto.py:472-485`).
- **Pessoas marcadas:** o número do botão corresponde aos campos enviados. O escritor elimina IDs duplicados (`_gaveta_posto_script.html:103-132`, `app/colaboradores/views.py:811-814`).
- **Raio:** a origem é `posto.raio_metros` nas duas telas. A condição de existência do GPS diverge, conforme T3 abaixo.
- **Escala da ficha:** a gaveta do posto usa vínculo vigente hoje. A gaveta individual usa `escala_ativa`. Igualdade em todas as transições de vínculo [nao verificado] (`app/colaboradores/services/gaveta_posto.py:43-49`, `painel_colaborador.html:96-98`).

### Defeitos encontrados

| Classe | Defeito, caso e troca proposta |
|---|---|
| T1 | **Texto falso.** `painel_posto.html:90` promete que a escala fica como está. Dora transferida do Sul para Norte ganha novo vínculo no destino, preservando empresa (`test_gaveta_do_posto.py:212-223`). Trocar por `O posto do cadastro muda na hora. O vínculo de escala, quando aplicável, muda a partir de amanhã. A empresa fica como está.` |
| T2 | **Setas sem efeito no limite de um ano.** `gaveta_posto.py:63,72-79`, `_posto_semana.html:13,15`. Caso: ampliar `test_a_semana_pedida_e_o_pedido_ilegivel` com as duas datas extremas. Entregar `anterior` somente se `segunda > hoje - timedelta(days=365)` e `seguinte` somente se `domingo < hoje + timedelta(days=365)`. Envolver cada botão em `{% if anterior %}` ou `{% if seguinte %}`. |
| T3 | **GPS contraditório.** A lista aceita latitude sozinha, enquanto Dados exige latitude e longitude. Caso já montado com longitude nula em `test_gaveta_do_posto.py:183-194`. Trocar as duas condições `if p.latitude` por `if p.latitude and p.longitude` em `_postos_tabela.html:24-25`. |
| T4 | **Editar e Desativar/Reativar perdem a origem e os filtros.** Caso: Norte aberto por Gestão de campo com praça selecionada, ou Postos com empresa filtrada. `painel_posto.html:128-131`, `app/colaboradores/views.py:1077,1091-1103`, `app/templates/colaboradores/posto_form.html:8,134`. Usar `{% next_para 'colaboradores:editar_posto' posto.pk da_pagina_pai=True %}` e o equivalente para `toggle_posto`. Resolver a volta por `destino_volta`, propagar `voltar_url` aos renders do formulário e usar esse destino em Voltar, Cancelar e nas respostas. O juiz já existe em `app/core/respostas.py:80-120`. |
| T5 | **Motivo da recusa pode desaparecer se a releitura falhar.** `_gaveta_posto_script.html:164-172`. Caso: Caio mudou de posto antes de Tirar e o GET seguinte falha (`test_gaveta_do_posto.py:342`). Acrescentar `dizer(raiz, recusa.erro);` antes de solicitar a releitura. |
| T6 | **Semana pode receber resposta antiga.** `_gaveta_posto_script.html:39,43-53`. Caso: pedir semana anterior, abrir Equipe, retornar à Semana antes da resposta. Acrescentar `lugar.dataset.carregando = '1'`, limpar no `finally` e impedir nova leitura enquanto existir essa marca. Caso de navegador ainda [nao verificado]. |
| B1 | BACKLOG — Postos oferece abertura da gaveta à conta com `ver_postos` sem `ver_cadastro`, que recebe 404. A porta de Gestão de campo já exige ambos. Caso: conta equivalente à de `test_painel_campo_postos.py:194-202`, aberta em Postos. `app/colaboradores/views.py:719-723,888-890`, `_postos_tabela.html:14-17`. |
| B2 | BACKLOG — A porta Pôr aceita destino inativo, enquanto Desativar recusa posto com ativos. Caso proposto: desativar Norte vazio e pôr Dora sem escala. `app/colaboradores/views.py:809-845,1093-1098`, `painel_posto.html:36-37`. |

- **Filtros:** os três recortes da busca têm prova. Uma letra sem refinamento é comportamento explicitamente testado (`test_gaveta_do_posto.py:399-413`).
- **Vazio:** Equipe vazia, semana sem escala e dia sem escala definida possuem mensagens distintas (`painel_posto.html:72`, `_posto_semana.html:17,36`, `test_gaveta_do_posto.py:468`).
- **Teclado:** os controles internos são botões, campos e links. Falta à abertura do posto receber o foco da moldura, previsto em 4a (`app/templates/core/_drawer_generico.html:40,108`).
- **Texto cru:** nomes usam interpolação escapada, `textContent`, `new Option` e `format_html`. Não achei caminho de nome do banco chegando cru neste painel (`_gaveta_posto_script.html:97-99,189-193`, `app/colaboradores/views.py:740`). A segurança geral do drawer genérico permanece [nao verificado].

## B — Dossiê da peça

### 1. Trocas do aval

- **4a, moldura:** acrescentar `[data-gaveta-posto]` aos seletores `:is([data-aus-painel],[data-colab-painel])` em `app/static/css/hasner-ponto.css:440-446,454`. Preservar o raio `12px 0 0 12px`.
- **4a, abrirDrawer:** em `app/templates/core/_drawer_generico.html:16`, acrescentar à expressão existente `|| /^\/colaboradores\/postos\/\d+\/painel\/(?:[?#]|$)/.test(url || '')`. Acrescentar o marcador aos seletores de foco das linhas 40 e 108. O título permanece Posto, pois a substituição por Colaborador depende exclusivamente de `ficha`, linha 22.
- **4a, rolagem:** aplicar ao painel do posto `height:100%;overflow-y:auto;min-height:0;box-sizing:border-box` e espaço interno. Na regra móvel existente, acrescentar o posto aos três seletores. O aval cita corretamente o início do bloco em `hasner-ponto.css:485`, com regras em 486-488.
- **4a, após gravar:** preservar a devolução de foco mesmo quando o nó do painel for substituído e conservar o aviso que precede a raiz no POST. `_gaveta_posto_script.html:142,169,224`, `app/colaboradores/views.py:737-741`.
- **4b, cabeçalho:** nome e identificação já estão em `painel_posto.html:14-24`. Usar um cabeçalho flexível e mover o link das linhas 128-130 para lá, com `Editar` dentro do mesmo `{% if pode_editar %}`.
- **4b, Dados:** conservar integralmente o formulário de Desativar/Reativar das linhas 131-135.
- **4c, Equipe:** trocar a tabela da linha 48 por `<table class="hx-table-modelo">`, retirar estilos concorrentes de cabeçalho, borda e padding. Preservar `data-equipe`, `data-em-turno`, conteúdo e botões.
- **4c, Semana:** mesma troca em `_posto_semana.html:20-29`, mantendo realce de hoje, todas as etiquetas e dicas.
- **4c, Dados:** aproveitar `class="colab-dados"` e `class="colab-linha"` do modelo existente (`hasner-ponto.css:465-469`), com rótulo e valor em duas células. Manter endereço condicional e estado (`painel_posto.html:98-107`).
- **4c, mapa:** conservar o bloco 109-125 e `desenharMapa`, `_gaveta_posto_script.html:55-69`.
- **5:** manter IDs das abas, atributos `data-*`, payloads, permissões e métodos HTTP. As rotas estão enumeradas em `app/colaboradores/urls.py:49-54` e `app/core/urls.py:63-70`.

### 2. Leitores e escritores

- As duas cascas carregam o mesmo CSS e drawer genérico (`app/templates/base.html:17,406`, `app/templates/base_app.html:17,154`). Postos estende `base.html`, linha 1. Gestão de campo estende `base_tpl` (`painel_campo.html:1`).
- `painel_posto.html` é renderizado por `painel_posto` no GET e após Pôr/Tirar (`app/colaboradores/views.py:718-741,853,884`). `_posto_semana.html` é o fragmento do GET com `semana`, linhas 725-727.
- O controlador comum é incluído por `app/templates/colaboradores/postos.html:57` e `app/templates/core/painel_campo.html:23`. Espera os marcadores e IDs existentes.
- GPS depende da opção de abertura com moldura para invalidar resposta atrasada (`app/static/js/geo-colab-map.js:35`). O acréscimo deve ser específico para a rota do posto.
- Pôr grava cadastro, histórico e eventual vínculo de escala por `colaborador.gravar`, `registrar_evento_de_vinculo` e `levar_vinculo_para_posto` (`app/colaboradores/views.py:832-850`).
- Tirar grava posto nulo e histórico (`app/colaboradores/views.py:869-884`). Supervisor e Desfazer escrevem por `estrutura.por_postos_supervisor`, `tirar_posto_supervisor`, `desfazer_supervisao` (`app/core/views_supervisao_campo.py:154-169`).
- Editar usa `estrutura.atualizar_posto`, Desativar/Reativar usa `estrutura.gravar_posto_ativo` (`app/colaboradores/views.py:1069-1077,1102-1103`). Nenhum escritor precisa mudar sua gravação.

### 3. Testes leitores [nao verificado]

Em `app/colaboradores/tests/test_gaveta_do_posto.py`:

- **EquipeTest, 90-178:** `test_o_topo_diz_posto_empresa_praca_e_supervisor`, `test_o_supervisor_do_posto_so_se_troca_com_gerir_usuarios_e_em_posto_ativo`, `test_a_lista_de_supervisores_so_vem_no_clique_e_so_com_quem_esta_ativo`, `test_a_equipe_diz_quem_esta_em_turno_a_entrada_e_a_escala_de_hoje`, `test_entrada_de_ontem_mostra_o_dia`, `test_quem_foi_desligado_nao_aparece`, `test_as_consultas_nao_crescem_por_pessoa`, `test_abrir_a_gaveta_nao_calcula_a_semana`.
- **Cai e pode mudar:** `test_o_mapa_e_as_acoes_moram_em_dados_do_posto`, linha 183. Retirar Editar do conjunto exigido dentro de Dados e exigir a rota no cabeçalho. Manter mapa, endereço e toggle.
- **PorVariasPessoasTest, 198-323:** `test_tres_pessoas_entram_com_tres_linhas_de_historico`, `test_o_posto_e_a_escala_mudam_sem_trocar_empresa`, `test_o_aviso_da_escala_diz_o_nome_de_cada_pessoa`, `test_uma_recusa_no_meio_nao_grava_nenhuma`, `test_quem_saiu_do_posto_que_a_tela_mostrava_tambem_recusa`, `test_a_recusa_deixa_no_log_quem_pediu_e_por_que`, `test_pessoa_que_saiu_do_cadastro_recusa_o_pedido_inteiro`, `test_a_mudanca_que_chega_antes_da_trava_tambem_recusa`, `test_falha_no_meio_da_gravacao_desfaz_as_anteriores`, `test_a_mesma_pessoa_duas_vezes_grava_uma_linha_so`, `test_pedido_sem_ninguem_ou_ilegivel_nao_grava`.
- **TirarDoPostoTest, 334-342:** `test_tirar_grava_uma_linha_e_devolve_a_gaveta`, `test_quem_ja_saiu_do_posto_nao_perde_o_lugar_novo`.
- **PermissaoTest, 362-378:** `test_sem_editar_postos_nada_de_por_tirar_editar_ou_desativar`, `test_quem_nao_abre_a_gaveta_tambem_nao_grava_por_ela`.
- **BuscaTest, 399-430:** `test_os_tres_filtros`, `test_acha_por_nome_sem_acento_e_por_cpf`, `test_uma_letra_ainda_nao_busca`, `test_cada_pessoa_diz_o_posto_atual_e_o_cpf_nao_sai`, `test_trinta_por_vez_e_diz_que_ha_mais`, `test_so_ativos`.
- **SemanaTest, 462-512:** `test_cada_dia_tem_o_seu_nome_e_de_hoje_em_diante_e_previsto`, `test_semana_que_a_escala_ainda_nao_alcancou_nao_diz_que_ninguem_trabalha`, `test_e_a_grade_do_posto_com_hoje_e_futuro_em_previsto`, `test_quando_o_juiz_recusa_o_dia_fica_a_conferir`, `test_a_tela_tem_legenda_setas_e_diz_que_segue_a_escala`, `test_a_semana_pedida_e_o_pedido_ilegivel`, `test_quem_foi_posto_so_no_cadastro_nao_aparece`, `test_a_semana_pede_as_mesmas_permissoes_da_gaveta`.
- **Cai e pode mudar:** `app/colaboradores/tests/test_gaveta_da_ficha.py:82-84`, `test_gaveta_nas_portas_e_cascas`, linha 131. O caso Posto está em `outras`, linha 143. Exigir padding zero e cantos arredondados, mantendo título Posto e a prova de resposta atrasada.

Outros leitores localizados:

- `app/core/tests/test_smoke_gaveta_do_posto.py:231-361`: `test_o_caso_de_origem_nas_duas_cascas`, `test_a_pagina_de_postos_abre_a_mesma_gaveta_com_mapa_semana_e_tirar`, `test_a_recusa_aparece_na_gaveta_e_quem_mudou_sai_da_marcacao`, `test_a_pressa_nao_troca_a_lista_nem_a_gaveta_e_grava_uma_vez`, `test_fechar_o_posto_cancela_a_busca_antes_de_abrir_o_historico`, `test_trocar_posto_por_pessoa_cancela_busca_pendente_nas_duas_cascas`, `test_o_censo_ve_o_clique_e_o_registro_solta_a_porta`.
- `app/core/tests/test_smoke_supervisao_campo.py:731,918,1236,1426,1574`: `test_o_caso_de_origem_arrastando`, `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, `test_permissao_da_gaveta_entra_e_sai_pela_releitura`, `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`, `test_a_gaveta_nao_tira_sem_querer_o_posto_de_quem_nao_esta_ativo`.
- `app/core/tests/test_painel_campo_postos.py:79,95,104,194,237`: `test_empresa_equipe_e_em_turno_agora`, `test_a_tabela_e_a_gaveta_contam_a_mesma_gente`, `test_uma_equipe_alimenta_os_postos_as_pracas_e_a_carga_do_supervisor`, `test_a_linha_abre_so_com_as_duas_permissoes_da_gaveta`, `test_as_paginas_que_abrem_a_gaveta_usam_o_mesmo_script`.
- `app/colaboradores/tests/test_postos_no_modelo.py:70` — `test_postos_no_modelo`. `app/core/tests/test_selo_performance.py:432` — `test_postos_painel`. `app/colaboradores/tests/test_contas_setores_catalogo.py:324` — `test_r8_as_duas_flags_de_campo`.
- Guardas compartilhadas: `test_smoke_gaveta_ausencia.py:186-191`, `test_drawer_ausencia_no_molde.py:98`, `test_retrato_no_drawer.py:273`, `test_volta_calendario_drawer.py:21`, `test_hx_nao_se_captura_no_load.py:67`, `test_pilula_uma_medida.py:39`.
- Previsão: as duas provas explicitamente identificadas acima caem pela aparência antiga. As demais devem ser preservadas. Resultado da suíte e censo exaustivo dos leitores indiretos [nao verificado]. [nao verificado]

### 4. RED e dez defeitos para plantar

| RED proposto | Motivo atual ou guarda de regressão |
|---|---|
| `test_posto_tem_moldura_nas_duas_portas_e_cascas` | Hoje os seletores excluem `data-gaveta-posto`. CSS:440-446. Exercitar 1920×950 e 1366×650, mouse e teclado. |
| `test_editar_no_alto_e_toggle_em_dados` | Editar ainda fica em Dados (`painel_posto.html:128`). |
| `test_equipe_semana_e_dados_no_modelo` | As tabelas ainda têm estilo próprio (`painel_posto.html:48`, `_posto_semana.html:20`). |
| `test_posto_roda_ate_o_fim_no_celular` | Guarda da extensão da regra móvel de CSS:485-488. |
| `test_posto_por_tirar_semana_supervisor_desfazer` | Guarda funcional da aparência nova, reutilizando o smoke existente. Não há RED funcional demonstrado hoje. |
| `test_post

[truncado em 20000 de 22947 caracteres]

## 02/01 00:03 · sessao 63b73f13abff · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | defeitos T=22 B=8 | proximo: RED da peça 1 | onde: app/templates/colaboradores/calendario_partial.html:43

O aval veio pelo anexo raspado. O arquivo `x_1_aval.txt` está ausente da cópia. Das 22 ocorrências T, 4 pertencem ao item (3), 5 são correções adicionais propostas e 13 ficam na fila por restrição do aval. Casos descritos para dados de teste, execução [nao verificado]. [nao verificado]

## A. CAÇA — AS PORTAS

- **Espelho na gaveta da ficha** — carrega o calendário por GET, ao selecionar a aba. `app/templates/colaboradores/partials/painel_colaborador.html:54,177`, `app/templates/core/_drawer_generico.html:185`.
- **Calendário de Ponto na ficha completa** — carrega automaticamente o mesmo GET. `app/templates/colaboradores/detalhe.html:170–186`.
- **Resolver** — HE abre semana, demais casos abrem competência. Exige direito de cadastro. `app/chamados/views_resolver.py:594–608`.
- **Cadastro x realidade** — ação C5 abre ficha completa, sem período explícito. `app/escala/services/cadastro_realidade.py:829–831`, `app/templates/escala/cadastro_x_realidade.html:31`.
- **Furos** — inclui diretamente legenda e grade, em datas livres. `app/templates/relatorios/furos.html:36–50`, `app/relatorios/furos.py:184–188`.
- **Voltar do chamado** — pílula leva envelope com período, pessoa e origem. O Voltar o consome e a gaveta reabre. `app/templates/colaboradores/calendario_partial.html:2–3`, `app/templates/chamados/detalhe_local.html:12–13`, `app/templates/core/_drawer_generico.html:128–200`.

### Controles do calendário

Todos os seis controles de período chegam à rota `colaboradores:calendario_ponto`, `app/colaboradores/urls.py:34`, função `app/colaboradores/views.py:2257`.

- **←** — promete período anterior, envia mês anterior e perde Quinzena/Semana. `app/templates/colaboradores/calendario_partial.html:46–48`.
- **→** — mesmo defeito no sentido seguinte. `app/templates/colaboradores/calendario_partial.html:50–52`.
- **Mês** — mês civil correspondente ao par mês/ano recebido. `app/templates/colaboradores/calendario_partial.html:56`, `app/colaboradores/services/calendario.py:459`.
- **Quinzena** — envia invariavelmente `dia=1`. `app/templates/colaboradores/calendario_partial.html:59`.
- **Semana** — omite dia, serviço usa o dia de hoje mesmo em outro mês. `app/templates/colaboradores/calendario_partial.html:62`, `app/colaboradores/services/calendario.py:429–437`.
- **Competência** — usa corte da empresa. Correto pelo código. `app/templates/colaboradores/calendario_partial.html:65`, `app/colaboradores/services/calendario.py:424–428`.
- **ADMIN** — aparece quando descrição da escala acende, abre Resolver filtrada pela pessoa. `app/colaboradores/views.py:2294–2296`, `app/chamados/views_resolver.py:77–85`.
- **Ponto de presença geo** — abre detalhes da entrada principal. `app/templates/colaboradores/partials/_calendario_grade.html:85–90`, `app/ponto/views.py:3517`.
- **× do detalhe geo** — fecha modal. `app/templates/colaboradores/partials/_geo_modal.html:6`.
- **Trocar plantão** — abre gaveta de troca. `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/ponto/urls.py:60–63`.
- **Tornar dia de trabalho** — alteração de feriado pela porta existente. `app/templates/colaboradores/partials/_calendario_grade.html:98–100`, `app/ponto/views.py:3744`.
- **Chip de ausência** — abre registro em Ausências. Na Resolver é informativo. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/ponto/views.py:2219–2247`.
- **#Chamado** — abre chamado local ou seleciona caso da Resolver. `app/templates/colaboradores/partials/_calendario_grade.html:121`, `app/chamados/views.py:410`.
- **Horário** — abre opções de decisão da marcação para quem regulariza. `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- **Inverter tipo** — POST de inversão. `app/ponto/views.py:3531–3542`.
- **Motivo da retratação** — catálogo ativo, obrigatório. `app/templates/colaboradores/partials/_calendario_grade.html:142`, `app/colaboradores/views.py:2278–2284`.
- **Observação** — complemento opcional da retratação. `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- **Não foi trabalho (retratar)** — POST de retratação. `app/ponto/views.py:3548–3557`.
- **Desfazer retratação** — POST sujeito ao prazo existente. `app/templates/colaboradores/partials/_calendario_grade.html:146`, `app/ponto/views.py:3560–3568`.
- **Ver ausência/Desfazer** — abre registro, não executa o desfazer diretamente. `app/templates/colaboradores/partials/_calendario_grade.html:156`.
- **Checkbox do dia** — seleciona data para lote. `app/templates/colaboradores/partials/_calendario_grade.html:162`.
- **Resolver dia** — abre decisões disponíveis. `app/templates/ponto/partials/_veredito_dia.html:7–81`.
- **Confirmar horário implausível** — confirmação obrigatória quando oferecida. `app/templates/ponto/partials/_veredito_dia.html:24`.
- **Motivo implausível** — texto obrigatório, máximo 300 caracteres. `app/templates/ponto/partials/_veredito_dia.html:29`.
- **Validar horário** — POST F1a. `app/templates/ponto/partials/_veredito_dia.html:32`, `app/ponto/views.py:3648–3655`.
- **Motivo** — texto enviado junto ao veredito. `app/templates/ponto/partials/_veredito_dia.html:53`.
- **Trabalhou no horário da escala** — POST `trabalhou`. `app/templates/ponto/partials/_veredito_dia.html:58`.
- **Não trabalhou (falta)** — POST `faltou`. `app/templates/ponto/partials/_veredito_dia.html:61,71`.
- **Tipo de ausência** — escolha do catálogo. `app/templates/ponto/partials/_veredito_dia.html:62`.
- **Justificado** — POST com o tipo escolhido. `app/templates/ponto/partials/_veredito_dia.html:62`.
- **Cobrar este dia** — aciona pergunta no aplicativo. `app/templates/ponto/partials/_veredito_dia.html:64`, `app/chamados/views_cobrar.py:419–441`.
- **Motivo do abono** — campo obrigatório. `app/templates/ponto/partials/_veredito_dia.html:79`.
- **Botões de abono** — rótulos e códigos do catálogo. `app/templates/ponto/partials/_veredito_dia.html:80`.
- **DP** — abre pauta ancorada na pessoa e no dia. `app/templates/colaboradores/partials/_calendario_grade.html:167`.
- **Motivo em lote** — texto compartilhado pelas datas selecionadas. `app/templates/ponto/partials/_veredito_lote_barra.html:8`.
- **Trabalharam no horário da escala** — veredito coletivo. `app/templates/ponto/partials/_veredito_lote_barra.html:10`.
- **Faltas** — veredito coletivo. `app/templates/ponto/partials/_veredito_lote_barra.html:11`.
- **Tipo de ausência em lote** — catálogo. `app/templates/ponto/partials/_veredito_lote_barra.html:12`.
- **Justificados** — veredito coletivo. Os três POST chegam a `app/ponto/views.py:3618–3703`.

### Números e telas irmãs

O rodapé conta os próprios dias produzidos pelo calendário. Furos inclui a mesma grade e chama o mesmo serviço. Para janelas iguais, a fonte é comum. `app/colaboradores/services/calendario.py:1090–1107`, `app/relatorios/furos.py:184–188`.

- **Título e números das setas** — datas de navegação, com defeitos descritos abaixo. `app/colaboradores/services/calendario.py:1041–1048,1133`.
- **Dia do mês** — data da linha, mesma data do espelho. `app/templates/colaboradores/partials/_calendario_grade.html:83`, `app/templates/ponto/espelho.html:154`.
- **Horários** — batidas vivas e retratadas, compartilhadas com espelho. `app/colaboradores/services/calendario.py:876–889`, `app/templates/ponto/espelho.html:160–163`.
- **Fim da ausência** — data do próprio registro. `app/colaboradores/services/calendario.py:935–944`.
- **Número do chamado** — ID do chamado vivo indexado pelo dia. `app/colaboradores/services/calendario.py:690–707`.
- **Extra 50%/100%** — rubricas lavradas. Espelho usa mesma origem, com diferença de apresentação e tolerância. `app/colaboradores/services/calendario.py:949–958,994–1011`, `app/templates/ponto/espelho.html:301–314`.
- **Atraso** — minutos da rubrica, espelho apresenta horas. Mesma origem. `app/colaboradores/services/calendario.py:949–958`, `app/templates/ponto/espelho.html:301–314`.
- **Antecipada** — idem, rubrica própria. `app/colaboradores/services/calendario.py:949–958`.
- **Ok** — `resumo.ok`, status D4. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:189`.
- **Falta decidida** — `resumo.faltas`, status falta. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:193`.
- **Com HE** — dias com selo HE. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:197`.
- **Trab. folga** — conta `folga_trabalhada`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:201`.
- **Irreg.** — conta `irregular`, coincide com `nfuro` de Furos para a mesma janela. `app/templates/colaboradores/partials/_calendario_grade.html:205`, `app/relatorios/furos.py:146–169`.
- **Escala?** — conta `escala_suspeita`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:209`.
- **Folgas** — conta `folga`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:213`.
- **Abertos** — conta `aberto`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:217`.
- **Sem certidão** — conta `sem_certidao`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:221`.
- **Sem dados** — conta `sem_dados`. Furos compartilha. `app/templates/colaboradores/partials/_calendario_grade.html:225`.
- **Detalhe geo** — amostras, dentro, fora, mock, distância máxima e medidas individuais. Fonte `app/ponto/services/presenca.py:108–139`. Tela irmã [nao verificado].
- **Furos: Empresa**, **De**, **Até**, **Gerar** e **PDF** filtram o conjunto por empresa/janela. `app/templates/relatorios/furos.html:8–17`, `app/relatorios/views.py:1598–1633`.
- **Universo**, **Com pendência**, **Limpos** — pessoas, sendo limpos a diferença entre universo e pendentes. **Mostrar** acrescenta `todos=1`. `app/relatorios/views.py:1611–1615`, `app/templates/relatorios/furos.html:18`.
- **LIMBO** — quantidade de escalas do diagnóstico. **+N** — quantidade de descrições de furos além das primeiras 12. `app/templates/relatorios/furos.html:22,47`.

### Defeitos T que entram

- **T1. Setas perdem modo.** Caso de origem, 20/01/2027. Troca no dossiê abaixo. `app/templates/colaboradores/calendario_partial.html:43–52`.
- **T2. Dia inicial errado.** Quinzena de 20/01 abre 01–15, Semana de dezembro usa dia 20. Entregar `dia_modo` pelo serviço. `app/templates/colaboradores/calendario_partial.html:59–63`.
- **T3. Título errado.** Quinzena/Semana exibem mês, Março sem cedilha. Entregar intervalo pronto. `app/colaboradores/services/calendario.py:1133`.
- **T4. Teclado.** Seis âncoras sem `href`, não entram na navegação normal por Tab. Acrescentar `href` igual a `hx-get`. `app/templates/colaboradores/calendario_partial.html:46–67`.
- **T5. Volta da Quinzena.** GET sem dia, envelope antigo `dia=20`, chamado em 05/01. Volta pode abrir segunda metade. Trocar argumento por `data_ini.day if modo == 'quinzena' else GET.get('dia')`. `app/colaboradores/services/calendario.py:1135`.
- **T6. Falha silenciosa da gaveta.** Simular GET 403/500. Trocar por `.then(function(r){ if(!r.ok) throw Error('Falha no calendário'); return r.text(); })` e acrescentar `.catch(function(){ cont.textContent='Calendário indisponível. Reabra a aba para tentar novamente.'; });`. `app/templates/core/_drawer_generico.html:193–200`.
- **T7. Nome fixo da aba.** Janeiro aberto, navegar dezembro, aba continua janeiro. Trocar `Espelho {{ mes_atual }}` por `Espelho`. `app/templates/colaboradores/partials/painel_colaborador.html:56`.
- **T8. Título externo da Resolver.** Abrir HE, selecionar Mês, cabeçalho continua semana. Trocar título externo por `Espelho`, mantendo título dinâmico interno. `app/templates/chamados/partials/_resolver_pessoa.html:229`.
- **T9. Lote sem alvo.** Pessoa somente com folgas/dias futuros. Formulário aparece sem checkbox. Produzir `tem_lote = any(d['resolver_dia_oferecido'] and not d.get('resolver_f1a_impedimento') for d in dias)` e exigir `pode_veredito and tem_lote` no include. `app/templates/colaboradores/calendario_partial.html:75`, `app/templates/colaboradores/partials/_calendario_grade.html:161–162`, `app/ponto/views.py:3635`.

### T na fila — a grade, as dicas e o relatório estão congelados neste aval

- **T10. Ausências e previstos sem total.** Atestado em 01/07/2026 prova o primeiro. Exibir os dois campos já produzidos. `app/colaboradores/tests/test_calendario_conta_ausencia.py:22–44`, `app/colaboradores/services/calendario.py:1102–1104`.
- **T11. HE zero sem apuração.** Caso sem DiaPago. Mostrar indisponibilidade como no espelho. `app/colaboradores/tests/test_calendario_le_dia_pago.py:224–237`, `app/templates/ponto/espelho.html:291–294`.
- **T12. Geo só por mouse.** Trocar `span` por `button type="button"` com nome acessível. `app/templates/colaboradores/partials/_calendario_grade.html:85–90`.
- **T13. Geo de outro turno.** Dois turnos, primeiro verde e segundo vermelho. A cor é a pior, o clique abre a primeira entrada. `app/colaboradores/services/calendario.py:961–963`.
- **T14. Distância máxima zero escondida.** Caso todas amostras a 0m. Mostrar valor quando presente. `app/templates/ponto/partials/geo_detalhe_turno.html:12`.
- **T15. Dica Ok exige batida.** Isento pode ser Ok sem batidas. Corrigir dica nas duas representações da legenda. `app/templates/colaboradores/partials/_calendario_legenda.html:4`, `app/ponto/status_dia.py:150–154`.
- **T16. Dica Extra 100% restringe a domingo/feriado.** Terça com três horas extras tem contraexemplo. `app/templates/colaboradores/partials/_calendario_legenda.html:19`, `app/ponto/tests/test_he50_isolada.py:48–54`.
- **T17. Dica Tipo corrigido diz decisão humana.** Fixture correção automática. Incluir texto sobre sistema. `app/templates/colaboradores/partials/_calendario_legenda.html:26`, `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- **T18. Volta da ausência perde período HTMX.** Navegar mês anterior, abrir ausência, voltar. Usar envelope do período exibido. `app/templates/colaboradores/partials/_calendario_grade.html:110,156`.
- **T19. Volta dos POST de marcação.** Envelope sai como texto solto, sem input. Acrescentar `<input type="hidden" name="contexto_volta" value="{% envelope_volta volta_url %}">`. `app/templates/colaboradores/partials/_calendario_grade.html:142,146`, `app/ponto/views.py:3541,3556,3567`.
- **T20. Chamado GLPI aponta para detalhe local.** Caso chamado vivo externo. Usar `url_detalhe_chamado`, que distingue as portas. `app/colaboradores/services/calendario.py:690–707`, `app/chamados/utils.py:4`, `app/chamados/views.py:419`.
- **T21. Limpos inclui pessoas sem certidão.** Trocar rótulo por “sem dias irregulares”. `app/relatorios/views.py:1615`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:136–145`.
- **T22. PDF perde Mostrar todos.** Uma pessoa irregular e uma limpa, Mostrar, PDF. Incluir `{% if todos %}<input type="hidden" name="todos" value="1">{% endif %}` no formulário. `app/templates/relatorios/furos.html:8–18`.

### B — linhas propostas para o BACKLOG

- **B1. Cadastro x realidade oferece ficha a quem tem apenas ver_escala.** `app/escala/views.py:947–955`, `app/colaboradores/views.py:564`.
- **B2. Geo oferecido sem ver_painel_situacional.** Fixture com apenas ver_cadastro e entrada geo. `app/templates/colaboradores/partials/_calendario_grade.html:85`, `app/ponto/views.py:3521`.
- **B3. Trocar plantão oferecido a supervisor recortado por posto.** Permissão nativa diverge de `tem_acao`. `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/colaboradores/mixins.py:360–361`.
- **B4. Cobrar exibido fora da Resolver para área recusada.** Fixture regularizador fora da supervisão. `app/templates/ponto/partials/_veredito_dia.html:64`, `app/chamados/views_cobrar.py:427–433`.
- **B5. Validar F1a sem direito específico na ficha.** Fixture regularizador sem avaliar justificativas. `app/colaboradores/views.py:2297–2315`, `app/ponto/views.py:3648–3655`.
- **B6. Chip de ausência oferecido sem ver_ausencias.** Fixture apenas ver_cadastro com atestado. `app/templates/colaboradores/partials/_calendario_grade.html:110,156`, `app/ponto/views.py:2222`.
- **B7. Chamado oferecido a leitor de cadastro sem acesso ao chamado alheio.** Fixture não gestor com permissão de cadastro. `app/chamados/views.py:55,414–419`.
- **B8. Falha de leitura da célula/chamado desaparece da tela.** Simular exceção na indexação. Há warning no servidor, mas a tela segue sem sinal. `app/colaboradores/services/calendario.py:659–711`.
- **Texto cru:** nos três partials examinados não encontrei `safe` ou `autoescape off`. Há outro candidato na ficha, `pontos_mapa_json|safe`, em `app/templates/colaboradores/detalhe.html:195`. Materialização de defeito com dado admissível [nao verificado].

## B. DOSSIÊ DA PEÇA

**Troca proposta, literal por sítio:**

- **(3a)** Preservar `mes_ant/ano_ant/mes_prox/ano_prox` em `app/colaboradores/services/calendario.py:1041–1048`, inclusive a âncora textual de `app/core/juizes.py:897`. Acrescentar `modo_seta = modo if modo in ('quinzena', 'semana', 'competencia') else 'mes'`. Para Quinzena, destinos `data_ini - datetime.timedelta(days=1)` e `data_fim + datetime.timedelta(days=1)`. Para Semana, `data_ref ± datetime.timedelta(days=7)`. Entregar `seta_ant`, `seta_prox` com mês, ano, dia e rótulo.
- **(3b)** Acrescentar `dia_modo = hoje.day if (mes, ano) == (hoje.month, hoje.year) else 1`. Na Quinzena e Semana substituir o dia fixo/omitido por `dia=dia_modo`. `app/colaboradores/services/calendario.py:411–445`, `app/templates/colaboradores/calendario_partial.html:59–63`.
- **(3c)** Entregar `periodo_rotulo` como `f'{data_ini:%d} a {data_fim:%d/%m/%Y}'` para Quinzena, `f'{data_ini:%d/%m/%Y} a {data_fim:%d/%m/%Y}'` para Semana. Trocar `Marco` por `Março`. Preservar título atual de Competência, Mês e custom. `app/colaboradores/services/calendario.py:1127–1135`.
- **(3d)** Nas seis âncoras usar `class="hx-btn{% if modo == 'mes' %} hx-btn-primary{% endif %}"`, com o modo correspondente em cada botão. Repetir destino em `href` e `hx-get`. Nas setas, acrescentar dia somente quando presente: `{% if seta_ant.dia %}&amp;dia={{ seta_ant.dia }}{% endif %}`. Grupo com `flex-wrap:wrap`. `app/templates/colaboradores/calendario_partial.html:46–67`, `app/static/css/hasner-ponto.css:352–395`.
- **Legenda:** substituir `font-size:8px` do HE e `font-size:12px` das duas marcas de decisão por `font-size:inherit`. Preservar palavras, ordem, cores e dicas. `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28`.
- **(3e), (5)** A grade fica intocada. A função de status, rubricas e POST existentes também. `app/colaboradores/services/calendario.py:864–929,1090–1107`.
- **Linhas do aval:** linha 44 é comentário do filtro, a imposição do modo está na 43 e sua aplicação na 46/50. Linha 59 continua exatamente o botão Quinzena. `app/templates/colaboradores/calendario_partial.html:43–59`.

**Leitores e escritores.** Além das cinco portas, o serviço é lido por Gestão de campo (`app/core/views_gestao_campo.py:243–248`), diagnóstico (`app/colaboradores/services/drawer.py:142`), oferta da Resolver (`app/colaboradores/services/calendario.py:369`), feriado e veredito (`app/ponto/views.py:3772`, `app/ponto/services/veredito_celula.py:549`). A legenda tem contrato com a ponte do copiloto (`app/colaboradores/legenda_calendario.py:43`). Escritores existentes estão nas rotas inventariadas. Navegação da peça é GET.

**Cascas.** Ambas carregam CSS, HTMX e gaveta (`app/templates/base.html:17,19,406`, `app/templates/base_app.html:17,19,154`). Ficha completa estende `base.html` fixamente (`app/templates/colaboradores/detalhe.html:1`). O parcial pode ser ensaiado nas duas cascas por hospedeiro de teste. Ficha completa publicada em `base_app.html` [nao verificado].

### Testes existentes — previsão de impacto [nao verificado]

- **Caem e podem mudar:**

[truncado em 20000 de 25306 caracteres]

## 02/01 00:03 · sessao 14e036619479 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | defeitos T=5 B=8 | proximo: RED da peça 3, separar caça da aparência | onde: app/templates/colaboradores/editar.html:25

Leitura da cópia indicada. O arquivo `x_1_aval.txt` não existe nela. Usei o aval anexado ao pedido. Hash, ocorrência dos defeitos em produção e execução dos casos [nao verificado].

## A. CAÇA

Nas referências abaixo, `editar.html` é `app/templates/colaboradores/editar.html`, e `views.py` é `app/colaboradores/views.py`. As rotas estão em `app/colaboradores/urls.py:60-75`.

### Inventário da tela

- Nome — identifica a pessoa pelo cadastro. `editar.html:8`, `views.py:1516`.
- Situação — Ativo, Afastado, Férias ou Desligado, pelo juiz compartilhado com a lista. `editar.html:10-13`, `app/colaboradores/models.py:446-460`.
- Voltar — retorna à origem pelo envelope de navegação, com fallback para Colaboradores. `editar.html:14`, `app/core/templatetags/nav_extras.py:42`.
- Foto — envia arquivo multipart e substitui a foto quando recebido. `editar.html:32-39`, `views.py:1618`.
- Nome completo — grava `nome`, sujeito ao juiz de cadastro. `editar.html:44`, `views.py:1543-1590`.
- CPF (login do app) — grava CPF validado e sincroniza o usuário vinculado. `editar.html:49`, `views.py:1573-1589`, `app/colaboradores/services/colaborador.py:156-180`.
- CPF mostrado — campo oculto que distingue alteração intencional de formulário antigo. `editar.html:48`, `views.py:1620-1642`.
- Matrícula — somente leitura, `matricula_hasner`, sem envio. Mesma fonte da lista e ficha completa. `editar.html:54`, `partials/_lista_tabela.html:18`, `detalhe.html:12`, `app/colaboradores/models.py:440`.
- PIS/PASEP — grava `pis`. Outra tela exibindo o mesmo número [nao verificado]. `editar.html:58`, `views.py:1590-1618`.
- Código folha — `codigo_folha` grava `codigo_dominio`, exige número. Vazio mantém anterior. Folha diagnostica sua validade. `editar.html:64`, `views.py:1543-1546,1614`, `app/templates/folha/_gestao_colunas.html:31`.
- Matrícula folha — `matricula_folha` grava `matricula_nexti` quando preenchida. Número equivalente em outra tela [nao verificado]. `editar.html:68`, `views.py:1614-1618`.
- Cargo — grava `cargo`. `editar.html:74`, `views.py:1591`.
- Data admissão — grava data quando preenchida. Lista e gaveta leem o mesmo atributo. `editar.html:78`, `views.py:1590-1618`, `partials/_lista_tabela.html:46`, `partials/painel_colaborador.html:106`.
- Empresa — grava FK escolhida entre empresas apresentadas. Há defeito B3 abaixo. `editar.html:82-84`, `views.py:1517,1592`.
- Nascimento — grava data quando preenchida. `editar.html:95`, `views.py:1590-1618`.
- Gênero — grava `genero`. `editar.html:99-104`, `views.py:1590-1618`.
- Estado civil — grava `estado_civil`. `editar.html:108-115`, `views.py:1590-1618`.
- RG — grava `rg`. `editar.html:121`, `views.py:1590-1618`.
- Emissor — grava `rg_emissor`. `editar.html:125`, `views.py:1590-1618`.
- Telefone — grava `telefone`. `editar.html:129`, `views.py:1590-1618`.
- Telefone 2 — grava `telefone2`. `editar.html:133`, `views.py:1590-1618`.
- E-mail — grava `email_pessoal`. `editar.html:137`, `views.py:1590-1618`.
- Logradouro — grava `end_rua`. `editar.html:148`, `views.py:1590-1618`.
- Número — grava `end_numero`. Outra tela com o número residencial [nao verificado]. `editar.html:152`, `views.py:1590-1618`.
- Complemento — grava `end_complemento`. `editar.html:156`, `views.py:1590-1618`.
- Bairro — grava `end_bairro`. `editar.html:160`, `views.py:1590-1618`.
- Cidade — grava `end_cidade`. `editar.html:164`, `views.py:1590-1618`.
- UF — grava `end_uf` em maiúsculas. `editar.html:168`, `views.py:1590-1618`.
- CEP — valida e normaliza `end_cep`. Outra tela irmã com o mesmo CEP [nao verificado]. `editar.html:172`, `views.py:1543-1618`.
- Salvar dados — POST `/editar/`, `editar_colaborador`, gravação transacional por `salvar_inteiro`. `editar.html:177`, `views.py:1513,1620-1657`, `app/colaboradores/services/colaborador.py:156-180`.
- Histórico de vínculos — Data, Motivo, Posto e Observação, relação `historico_vinculos`. Vincular mostra seis recentes e o total da mesma relação. As fontes batem. `editar.html:181-194`, `views.py:379-380,405-406`, `app/templates/colaboradores/painel_vinculo.html:53-58`.
- Banco e conta — relação `conta_bancaria`. Mesma fonte da tela bancária. `editar.html:205`, `views.py:1930`, `app/templates/colaboradores/conta_bancaria.html:20-23`.
- Editar/Cadastrar conta — GET `/conta-bancaria/`, `conta_bancaria`. POST grava pela porta bancária e registra histórico. `editar.html:207-208`, `views.py:1923-1963`, `app/colaboradores/services/conta_bancaria.py:8-43`.
- Posto atual — mostra vínculo atual, também exibido na ficha e gaveta. `editar.html:216`, `detalhe.html:13`, `partials/painel_colaborador.html:82`.
- Selecione posto — envia `posto_id` da lista de postos ativos. `editar.html:219-221`, `views.py:1518,1675`.
- Motivo da transferência — envia `obs` ao histórico. `editar.html:223`, `views.py:1664-1709`.
- Transferir — POST `/transferir/`, leva vínculo ao destino a partir de amanhã, incluindo empresa e histórico. `editar.html:224`, `views.py:1664-1709`.
- Resetar para CPF — POST `/resetar-senha/`, redefine senha e exige troca. `editar.html:236`, `views.py:1787-1800`, `app/core/credenciais.py:124-143`.
- Senha temporária — `nova_senha`, mínimo seis caracteres, também conferido no servidor. `editar.html:242`, `views.py:1889-1897`.
- Definir senha manual — POST `/definir-senha-manual/`, grava senha temporária. `editar.html:244`, `views.py:1879-1902`, `app/core/credenciais.py:146-161`.
- Informação do reset — dica fixa sobre os efeitos do onboarding. `editar.html:247-248`.
- Resetar onboarding — POST `/resetar-onboarding/`, apaga foto, token e pareamentos. Defeito B5 abaixo. `editar.html:258`, `views.py:1804-1821`, `app/core/credenciais.py:240-268`.
- Disparar onboarding — POST `/disparar-onboarding/`, sinaliza etapas pendentes. Defeito B6. `editar.html:265`, `views.py:1827-1844`.
- Data de desligamento — `data_demissao`, pode ficar vazia para desligamento imediato. `app/templates/colaboradores/_desligar_form.html:9`, `app/colaboradores/services/desligamento_tela.py:9-25`.
- Motivo de desligamento — `motivo_desligamento`, obrigatório, máximo 200. `app/templates/colaboradores/_desligar_form.html:10`.
- Desligar — POST `/desligar/`, com assinatura oculta `confirmado`; efetiva ou agenda. `app/templates/colaboradores/_desligar_form.html:8-11`, `views.py:1739-1750`.
- Em/Motivo — data e motivo de quem está desligado. A data coincide com a fonte usada pela rescisão. `editar.html:281-282`, `app/templates/folha/_rescisao_posicao.html:10-11`, `app/folha/services/rescisao.py:14-18`.
- Reativar — POST `/reativar/`, limpa desligamento, reativa conta e registra histórico. `editar.html:290`, `views.py:1718-1734`, `app/colaboradores/services/desligamento.py:340-362`.

Sem filtros, abas ou contadores agregados próprios. Histórico vazio fica oculto; banco e posto ausentes têm texto explícito. Igualdade dos números efetivamente existentes em produção [nao verificado]. `editar.html:181-216`.

Recusa principal devolve HTTP 200 com mensagem e dados sobrepostos em memória. Datas e foto têm ressalvas T1. Transferência recusada perde a observação; senha recusada não é reapresentada; a conta bancária apresenta os dados anteriores. `views.py:1520-1541,1673-1711,1893-1897,1944-1947`, `app/core/reexibir.py:21-46`.

Sem `editar_cadastro`, a abertura redireciona ao painel. Alvo superusuário protegido deixa CPF somente leitura e esconde ações de conta para operador comum. `views.py:1514-1515,1655`, `editar.html:49,228-277,284-293`.

### Defeitos T — casos de teste propostos, execução [nao verificado] [nao verificado]

- **T1 — Recusa perde datas e seleção de foto.** CEP inválido, datas válidas novas e foto selecionada. `app/core/reexibir.py:21-46` entrega datas textuais ao filtro `date`. Em `editar.html:78,95`, usar `{% if request.method == 'POST' %}{{ request.POST.data_admissao }}{% else %}{{ colaborador.data_admissao|date:'Y-m-d'|default:'' }}{% endif %}`, análogo para nascimento. Após foto: `{% if request.FILES.foto %}<small>Selecione a foto novamente.</small>{% endif %}`.
- **T2 — Perda da volta.** Entrar pela ficha com período/filtro, recusar ou salvar: perde origem. Após CSRF em `editar.html:26`, inserir `{% tem_contexto_volta as tem_volta %}{% if tem_volta %}<input type="hidden" name="contexto_volta" value="{% envelope_volta herdar=True %}" data-volta-repassar>{% endif %}`. Em `views.py:1648-1650`, preservar a URL da própria edição acrescentando `urlencode({'contexto_volta': contexto_volta(request)})` quando houver envelope. Import no topo. `app/core/respostas.py:38-49,185-193`.
- **T2, saldo da mesma causa —** Conta bancária e demais formulários laterais também perdem volta. Para a ida bancária, `{% next_para 'colaboradores:conta_bancaria' colaborador.pk %}` em `editar.html:207`; na irmã, `{% voltar fallback=voltar_url_tmp rotulo='Colaborador' %}`. Propagar envelope no POST e redirect. Cura integral ultrapassa o teto desta caça; registrar saldo. `conta_bancaria.html:6`, `views.py:1957`.
- **T3 — Transferir confirma antes de validar.** Posto vazio abre confirmação e tenta POST; servidor recusa. Mover `onclick="return hxConfirmSubmit(this, 'Confirma transferência?')"` do botão para `onsubmit` do form. `editar.html:217-224`, `app/templates/core/_dialogo.html:237-256`.
- **T4 — Ajuda do reset dependente do mouse.** Teclado não alcança o `span` com `title`. Trocar por `<details><summary>Detalhes do reset</summary><span>…texto integral do title atual…</span></details>`. Testar Tab/Enter. `editar.html:247-248`.
- **T5 — Rótulos sem associação.** Clicar Nome ou Foto não direciona foco. Acrescentar `id="dados-colaborador"` ao form e, no script existente, associar cada `label` ao primeiro `input:not([type=hidden]),select` do seu pai, usando `el.id=el.id||'editar-'+(el.name||'matricula'); lab.htmlFor=el.id;`. Acrescentar `aria-label` a posto, observação e senha temporária. `editar.html:25,38-173,219-223,242,298-300`.

### Defeitos B — linhas propostas para o BACKLOG, sem cura nesta peça

- **B1 TRANSFERIR-SEM-DIREITO** — DP com `editar_cadastro` sem `editar_postos` vê Transferir e recebe recusa. `editar.html:213-224`, `views.py:1666`, `app/colaboradores/mixins.py:401-410`.
- **B2 CREDENCIAIS-SEM-DIREITO** — editor de cadastro sem `gerir_credenciais_app` vê senha/onboarding para alvo comum. Mesmo operador autorizado vê reset de senha para pessoa sem usuário. `views.py:1655,1788-1794,1811,1831,1889-1897`.
- **B3 EMPRESA-SOME-DA-EDICAO** — pessoa de empresa inativa ou excluída da lista: opção atual desaparece; salvar telefone pode mandar outra empresa selecionada pelo navegador. `app/colaboradores/queries.py:83-92`, `editar.html:82-84`, `views.py:1592`.
- **B4 EDICAO-EXIGE-CADASTRO-COMPLETO** — pessoa com RG vazio não consegue corrigir telefone no navegador, embora o juiz aceite cadastro com pendências. Afeta admissibilidade da gravação. `editar.html:299-300`, `app/colaboradores/services/cadastro.py:63-76`, `app/colaboradores/tests/test_bug109b_pendencia_de_cadastro.py:111`.
- **B5 RESET-ONBOARDING-INCOMPLETO** — pessoa com câmera e GPS concedidos pode continuar com `onboarding_completo=True` depois do reset. O `save` recalcula o flag. `app/core/credenciais.py:253-259`, `app/colaboradores/models.py:408-427`.
- **B6 DISPARAR-SEM-ETAPAS** — pessoa com todas as etapas satisfeitas recebe promessa de modal; o `save` desarma o pendente e o modal exige etapas faltantes. A confirmação ainda cita notificações, ausentes do catálogo. `editar.html:263`, `app/colaboradores/models.py:408-427`, `app/core/views.py:180-184`.
- **B7 RECUSA-DE-CONTA-PROTEGIDA-PERDE-DIGITADO** — alvo promovido enquanto formulário está aberto: proteção redireciona e perde os campos. Exige preservar o contrato de proteção. `views.py:1500-1507`.
- **B8 CONTA-BANCARIA-DIREITO-DIVERGENTE** — operador com permissão de cadastro e sem `is_staff` pode ter a edição escondida; inverso pode ver formulário recusado. `app/templates/colaboradores/conta_bancaria.html:17-39`, `views.py:1930-1941`.

Sem texto universal “Sem login” nesta tela. Confirmações com nome usam `escapejs`; diálogo usa `textContent`. Não encontrei entrada de texto cru do banco nesse caminho. `editar.html:234,256,263,288`, `app/templates/core/_dialogo.html:190,228-235`.

### Alcance de badge-info e hx-input

**badge-info:** 14 ocorrências, todas receberão fundo `#dbeafe`, texto `#1e40af` nas cascas comuns, pela regra proposta abaixo.

- Editar, Férias e motivo de vínculo (`editar.html:12,189`); lista Colaboradores (`partials/_lista_tabela.html:42`).
- Férias na gaveta (`app/templates/ferias/_secao_colab.html:42,120`); Saldo (`saldo.html:20,63`); Lista (`_tabela_ferias.html:29,42`).
- Configurações, Sindicatos e Feriados (`app/templates/core/config/sindicatos.html:27`, `feriados.html:43`).
- Ficha do usuário, ficha do setor e usuários AD (`app/templates/core/config/_ficha_usuario.html:42`, `_ficha_setor.html:5`, `usuarios_ad.html:54`).

**SO REGISTRAR hx-input:** 15 templates com aplicação real e sem regra geral carregada pelas cascas comuns.

- Colaboradores: `admitir.html:33`; Uniformes `uniformes/_pedir.html:5`, `_pecas.html:8`, `_gaveta.html:23`.
- Folha, rescisão: `app/templates/folha/_rescisao_drawer.html:8`, `_rescisao_previa.html:48`.
- Ponto: `app/templates/ponto/partials/painel_tipo_ausencia.html:13`, `_veredito_dia.html:79`, `app/templates/ponto/gestao_he.html:29`; Relatórios `furos.html:9`; Chamados `disputa_admin.html:34`.
- Configuração Contas e Setores: `app/templates/core/config/_contas_setores_contas.html:32`, `_contas_setores_conta.html:15`, `_contas_setores_atividades.html:10`; filtro universal `app/templates/core/_filtro_campos.html:105`.
- Dois resultados adicionais do grep: variável CSS em `app/templates/core/_dialogo.html:127` e regra local parcial em `app/templates/core/config/contas_setores.html:28`.

## B. DOSSIÊ DA PEÇA

### 1. Aval → troca proposta

- **(2)** Caça acima. T em commit separado. B registrado para apreciação. `app/docs/LEIS-UI.md:34-44`, `CLAUDE.md:162-184`.
- **(4d) Cabeçalho:** `editar.html:5,8` → raiz `id="editar-colaborador"` e `<h1 style="margin:0">{{ colaborador.nome }}</h1>`. Manter situação e Voltar.
- **(4d) Campos:** `editar.html:43-173,219-223,242` → `class="hx-campo-filtro" style="width:100%"`, preservando margens necessárias, atributos e nomes. Retirar `class="hx-label"`. Foto, ocultos e partial compartilhado ficam conforme seu contrato.
- **(4d) Quadros:** substituir molduras inline de `editar.html:29-285` por `class="hx-card"`, conservar espaçamentos. Uma regra de quadro: `#editar-colaborador .hx-card { background:#fff; padding:12px; }`. Modelo em `app/static/css/hasner-ponto.css:492-499`. Grade de duas colunas em `editar.html:21`.
- **(4e)** Títulos laterais neutros `color:#64748b`; fundos brancos. `editar.html:247-290`. Manter cores existentes dos botões com `!important` em background, color e border-color: amarelo `#fbbf24/#78350f/#f59e0b`, azul `#2563eb/#fff/#1d4ed8`, verde `#16a34a/#fff/#16a34a`. [nao verificado]
- **Atenção:** hoje a regra global força todos os submits ao azul. Desligar deve receber `#editar-colaborador #btn-desligar:not(:disabled) {background:#dc2626!important;color:#fff!important;border-color:#dc2626!important}`. Neutralizar bordas dos campos do desligamento por CSS local se necessário. Partial intacto. `app/static/css/hasner-ponto.css:378-395`, `app/templates/colaboradores/_desligar_form.html:9-11`.
- **(4f)** Acrescentar `.badge-info { background:var(--hx-primary-bg); color:var(--hx-primary-text); }`. `app/static/css/hasner-ponto.css:9,590-595`.
- **Linhas do aval:** CSS 590 confirma falta de `badge-info`. BACKLOG 3602 e 3604 conferem. `hasner-ui.css:1384` aponta `.hx-label--xs`; regra `hx-label` está em 1383 e `hx-input` em 1391. Apenas `app/templates/login.html:8` carrega esse CSS.
- **(5)** Manter nomes, ordem, ações, direitos, valores e ruas publicadas. Nenhuma mudança na gravação proposta. `editar.html:25-300`, `views.py:1513-1963`. [nao verificado]
- **SO REGISTRAR:** encerrar COLABORADORES-FERIAS-SEM-COR; registrar hx-input e segundo bloco Gestão de HE, Cartões em lote e Relatórios. Destinos: Cartões redesenhados; Absenteísmo/Atestados/Afastados juntos; Horas/Inconsistências/Extrato parcial na Folha; Auditoria na Resolver; Benefícios a decidir. Acesso baixo não condena tela, aguardar destino no ar, conforme anexo [nao verificado]. `app/docs/BACKLOG.md:3045,3046,3141,3602,3604`.

### 2. Leitores e escritores

- Editar estende literalmente `base.html:1` (`editar.html:1`). Ambas as cascas carregam `hasner-ponto.css` na linha 17 e `_dialogo.html` em `app/templates/base.html:395`, `base_app.html:145`. `base_tpl` existe para templates optantes. `app/core/context_processors.py:201-216`.
- Chamadores de Editar: ficha completa `detalhe.html:19`; gaveta `partials/painel_colaborador.html:15`; Conta `conta_bancaria.html:6`; Linhas transporte `linhas_transporte.html:10`; Contas/Setores `app/templates/core/config/_contas_setores_conta.html:50`. Esperam a rota atual.
- Partial de desligamento tem dois leitores, `editar.html:275` e `app/templates/folha/_rescisao_posicao.html:104`. Espera colaborador e URL, usando modo gaveta na Folha. `app/templates/colaboradores/_desligar_form.html:1-13`.
- Escritores: cadastro `services/colaborador.py:156-180`, transferência `views.py:1664-1709` e `services/vinculo.py:1238`, histórico `services/historico_vinculo.py:7-27`, desligamento/reativação `services/desligamento.py:217-289,340-362`, credenciais `app/core/credenciais.py:124-161,240-268`, banco `services/conta_bancaria.py:8-43`, todos sob `app/colaboradores/` salvo o arquivo de credenciais.

### 3. Testes existentes [nao verificado]

Nos arquivos seguintes, as referências identificam os testes pertinentes. Nenhuma queda constatada por execução [nao verificado]. [nao verificado]

- `app/colaboradores/tests/test_bug109_form_nao_descarta.py:69-91`: `test_MORDE_post_invalido_devolve_200_e_nao_302`, `test_MORDE_os_valores_digitados_voltam_no_html`, `test_nada_foi_salvo`, `test_o_erro_chega_junto`, `test_sucesso_continua_redirecionando`.
- `test_bug109b_pendencia_de_cadastro.py:111,123`: `test_MORDE_editar_so_com_nome_agora_GRAVA`, `test_MORDE_sem_nome_recusa_e_devolve_o_HTML_com_o_digitado`.
- `test_codigo_dominio_numerico.py:108-118`: `test_GUARDA_edicao_com_codigo_numerico_grava`, `test_GUARDA_edicao_com_campo_vazio_mantem_o_anterior`, `test_RED_edicao_recusa_codigo_com_letras_e_nada_grava`.
- `test_editar_cpf.py:35-49`: `test_cpf_novo_atualiza_e_sincroniza_username`, `test_cpf_duplicado_rejeita`, `test_cpf_invalido_rejeita`; `test_obrigatorios_cadastro.py:94`, `test_contas_setores_escritor.py:168`.
- `test_gaveta_da_ficha.py:97` (`test_RED_nome_com_apostrofo_nao_derruba_a_confirmacao`); `test_selo_situacao_e_lampada.py:132` (`test_MORDE_a_tela_de_editar_mostra_a_palavra_do_juiz`); `test_detalhe_caracterizacao.py:144`, `test_ficha_no_modelo.py:50`, `test_lista_no_modelo.py:87`.
- `test_troca_de_posto_leva_a_escala.py:97-278` e `test_troca_de_posto_avisa_o_vinculo.py:194-249`; `test_gate_postos.py:31`; `test_colab_views_s109.py:151-261`; `test_lote3_c5_recusa_e_trava.py:56-108`.
- `test_desligar_guards.py:37,58`, `test_reativar_colaborador.py:41,51`, `test_guarda_views_smoke.py:46,51`, `test_tamanho_campos.py:45,76`, `test_contas_setores_catalogo.py:249`. Até aqui, todos sob `app/colaboradores/tests/`.
- `app/core/tests/test_chave_contas.py:392-491,680-735,757-833,872-886`: proteção de conta, CPF mostrado, senha, onboarding, desligamento e reativação. Preservar `name="cpf_mostrado" value="..."` e `name="nome" value="..."` contíguos.
- `app/core/tests/test_bug116_credencial_deixa_trilha.py:65-108`, `test_contract_form_nao_descarta.py:83-118`, `test_contas_setores_tela.py:243-255`, `test_painel_campo.py:196`.
- `app/folha/tests/test_rescisao_ato_unico.py:87-216`, inclusive `test_R6_navegador_confirmacao_cancelar_e_falh

[truncado em 20000 de 24161 caracteres]

## 02/01 00:03 · sessao 5a1e07b4b3a8 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: reforçar a regressão | onde: app/core/tests/test_smoke_chromium_interceptacao.py:242

**1. Causa compatível.** Tanto o gesto quanto o aviso passam pela mesma cadeia de promessas. O driver rejeita a promessa com a mensagem recebida do CDP, e o antigo `.catch(falha)` encerrava a medição. `app/core/tests/test_smoke_supervisao_campo.py:151-153`, `app/core/tests/smoke_feriado_chromium.js:202`

Qual dos dois comandos provocou a queda de 01/01 permanece [nao verificado].

**2. As proteções continuam funcionando.**

- Chromium morre: o evento `exit` chama `falha`. `app/core/tests/smoke_feriado_chromium.js:188-191`
- Aba fecha ou página nova nunca responde: sem veredito válido, o prazo externo de 120 segundos derruba o teste. `app/core/tests/smoke_processo.py:13`, `app/core/tests/smoke_processo.py:74-78`
- O veredito é relido no contexto atual, e o chamador rejeita medições com motivo de falha. `app/core/tests/smoke_feriado_chromium.js:83-100`, `app/core/tests/test_smoke_chromium.py:183`

**3. FILA — aviso pode soltar o gesto da página nova.** A avaliação usa a sessão sem indicar o contexto de origem. Se a página nova já instalou seu próprio `campoEntradaFeita`, o aviso anterior pode resolver a promessa dela. Essa possibilidade já existia antes da alteração. `app/core/tests/test_smoke_supervisao_campo.py:151-153`, `app/colaboradores/tests/test_ficha_no_modelo.py:18-22`

**4. FILA — ordem do navegador falso limitada.** Ele entrega erro, troca de contexto e veredito novo juntos, sempre nessa ordem. Faltam entregas separadas e em ordem invertida. A ordem do Chromium real permanece [nao verificado]. `app/core/tests/test_smoke_chromium_interceptacao.py:236-244`

Por leitura do código, os testes discriminam as duas mutações corretamente. [nao verificado]

- Sem a cura, RED falha pelo motivo recebido e MORDE passa.
- Engolindo qualquer erro, RED passa e MORDE falha pela ausência de `Internal error`.

`app/core/tests/test_smoke_chromium_interceptacao.py:262-270`, `app/core/tests/smoke_feriado_chromium.js:79-81`

**5. NODE_OPTIONS.** `patch.dict` restaura o ambiente ao sair do bloco, inclusive em caso de exceção. `app/core/tests/test_smoke_chromium_interceptacao.py:256-258`

Execução dos testes e comportamento em produção [nao verificado]. [nao verificado]

## 02/01 00:01 · sessao a9f7e772456f · - · - · origem=Ronald (tmux)

**Inventário e defeitos entregues ao agente principal**, com referências e casos de teste propostos. [nao verificado]

- Os totais de status usam os dias do próprio calendário. Furos lê o mesmo D4 e conta os irregulares. `app/colaboradores/services/calendario.py:1090–1107`, `app/relatorios/furos.py:146–188`.
- A grade esconde os totais de ausências e previstos, apresenta HE zero sem lavratura e contém ações que não conferem os mesmos direitos das respectivas rotas. Os casos e a classificação foram enviados ao agente principal.
- A legenda contém três descrições contrariadas por casos do código. `app/templates/colaboradores/partials/_calendario_legenda.html:4,19,26`.

Execução dos casos, navegador e comportamento em produção [nao verificado]. Nenhum arquivo alterado e nenhum teste executado. [nao verificado]

## 02/01 00:00 · sessao 2450c7b10379 · - · - · origem=Ronald (tmux)

- Gaveta da ficha e ficha completa abrem o mesmo GET `colaboradores:calendario_ponto`, com `ver_cadastro`. `app/colaboradores/urls.py:34`, `views.py:51,562,1163,2257-2272`, `painel_colaborador.html:54,174-181`, `detalhe.html:170-186`.
- Resolver oferece calendário da semana para HE e competência para os demais casos elegíveis, inclusive Folha sem casos. `app/chamados/views_resolver.py:594-608`. A seleção interna de caso recalcula o período, `app/templates/chamados/partials/_js_resolver_gaveta.html:327-331`.
- Furos compartilha grade, legenda, produtor e status. `app/templates/relatorios/furos.html:36-45`, `app/relatorios/furos.py:140-188`. `nfuro` conta dias irregulares.
- Cadastro x realidade, assinatura C5, abre ficha completa sem indicar o período. `app/escala/services/cadastro_realidade.py:19,829-831`, `app/templates/escala/cadastro_x_realidade.html:31`.
- Ambas cascas carregam CSS, HTMX e gaveta (`app/templates/base.html:17,19,406`, `base_app.html:17,19,154`). Ficha completa e chamado aberto estendem `base.html` fixamente (`detalhe.html:1`, `detalhe_local.html:1`).
- Volta do chamado pela pílula usa envelope com filtros atuais e destino validado. `calendario_partial.html:2-3`, `_calendario_grade.html:121`, `chamados/detalhe_local.html:12-13`, `app/core/templatetags/nav_extras.py:41-45`, `app/core/respostas.py:80-120`. Gaveta reabre aplicando os filtros, `_drawer_generico.html:128-156,177-200`.
- T: Quinzena sem dia conserva dia antigo do envelope. Troca proposta `data_ini.day if modo == 'quinzena' else GET.get('dia')` em `app/colaboradores/services/calendario.py:1135`. Caso envelope antigo dia 20, quinzena 1–15 sem dia, voltar de chamado do dia 5; deve conservar primeira quinzena.
- T: fetch da gaveta sem verificação da resposta nem tratamento de rejeição; 403 fica vazio com `data-loaded=1`. `_drawer_generico.html:191-200`. Adicionar verificação `r.ok` e mensagem de falha com possibilidade de recarregar.
- T: títulos fixos da aba Espelho e do espelho na Resolver mentem após mudar período. `painel_colaborador.html:56`, `views.py:1259`, `_resolver_pessoa.html:229`. Trocar o texto fixo por “Espelho”, preservando título do período no próprio calendário.
- T, fora da grade autorizada: flip, retratação e desfazer publicam envelope como texto solto, sem input, perdendo retorno ao calendário. `_calendario_grade.html:142,146`, `nav_extras.py:60-87`, `_posicao_volta.html:56-58`, `app/ponto/views.py:3541,3556,3567`. Links de ausência igualmente perdem período navegado, `_calendario_grade.html:110,156`.
- B, direitos: geo oferecido sem `ver_painel_situacional` (`_calendario_grade.html:85-90`, `ponto/views.py:3517-3521`); Cobrar oferecido fora da supervisão na ficha (`_veredito_dia.html:64`, `chamados/views_cobrar.py:427-433`); Validar F1a oferecido sem permissões específicas fora da Resolver (`colaboradores/views.py:2297-2315`, `ponto/views.py:3648-3655`); link C5 disponível com `ver_escala` sem `ver_cadastro` (`escala/views.py:947-955`, `colaboradores/views.py:564-565`). Casos de teste isolam cada permissão.
- Escritores de ações existentes: flip, retratar e desfazer em `ponto/views.py:3531-3568`; veredito/lote e F1a em `:3618-3703`; feriado em `:3744-3782`; cobrar em `chamados/views_cobrar.py:419-441`; troca em `ponto/views_troca_de_plantao.py:62,80,92,101,114`.
- ADMIN é GET opcional cuja resposta é link Resolver?pessoa=ID somente com indicação de escala problemática. `colaboradores/views.py:2294-2296`, `chamados/views_resolver.py:75-85`.
- Testes de volta existentes em `app/colaboradores/tests/test_volta_calendario_chamado.py:81,85,89,105,118,137,153,169,184`, `test_volta_calendario_drawer.py:21`.
- Leitura estática concluída, execução dos casos [nao verificado].

## 02/01 00:00 · sessao 77c750c64961 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | proximo: ligar as dez provas existentes, sem duplicação | onde: app/docs/LEIS-UI.md:222

**1. A trava hoje**

- A lista contém **zero nomes**. O selo extrai o JSON de uma única linha e procura cada nome em `PROVAS`. Nome desconhecido dá `KeyError`. Linha ausente dá `AssertionError`. `app/core/tests/test_modelo_da_casa.py:28-32`
- Nome repetido roda uma vez, porque o resultado é um dicionário. `Ausencias` e `Ausências` também apontam para a mesma prova. `app/core/tests/test_modelo_da_casa.py:21-32`
- Lista vazia deixa quatro provas rodando obrigatoriamente. Uma mudança nas medidas cobradas por elas fica vermelha. A autorização do Ronald é uma exigência da L13, cuja frase o teste não interpreta. `app/core/tests/test_modelo_da_casa.py:66-108`, `app/docs/LEIS-UI.md:216-222`

**2. As dez provas e os nomes propostos para a lista**

| Nome | Arquivo, classe e função | Já roda sozinho? |
|---|---|---|
| Painel Situacional | `app/core/tests/test_modelo_da_casa.py:85` — `ModeloDaCasaTest.prova_painel` | Pelo selo |
| Ausências com a gaveta | `app/core/tests/test_modelo_da_casa.py:88` — `ModeloDaCasaTest.prova_ausencias`; `app/ponto/tests/test_smoke_gaveta_ausencia.py:186-189` — `SmokeGavetaAusenciaTest.test_base_grande`, `test_base_menor`, `test_app_grande`, `test_app_menor` | Selo + testes próprios |
| Colaboradores | `app/colaboradores/tests/test_lista_no_modelo.py:85-87` — `ListaNoModeloTest.test_lista_no_modelo` | Sim |
| Gaveta da ficha | `app/colaboradores/tests/test_gaveta_da_ficha.py:131` — `GavetaDaFichaTest.test_gaveta_nas_portas_e_cascas` | Sim |
| Ficha completa | `app/colaboradores/tests/test_ficha_no_modelo.py:50` — `FichaNoModeloTest.test_ficha_no_modelo` | Sim |
| Postos | `app/colaboradores/tests/test_postos_no_modelo.py:70` — `PostosNoModeloTest.test_postos_no_modelo` | Sim |
| Configurações | `app/core/tests/test_configuracoes_no_modelo.py:29` — `ConfiguracoesNoModeloTest.test_hub_direitos_e_modelo` | Sim |
| Chamado aberto | `app/chamados/tests/test_chamado_no_modelo.py:88` — `ChamadoNoModeloTest.test_navegador` | Sim |
| Central | `app/core/tests/test_modelo_da_casa.py:91` — `ModeloDaCasaTest.prova_central` | Pelo selo |
| Vincular Colaboradores | `app/core/tests/test_modelo_da_casa.py:94` — `ModeloDaCasaTest.prova_vincular` | Pelo selo |

**Nenhuma das dez carece de prova de aparência.** Todas têm verificações de medidas, geometria ou cores nos testes acima. Resultado efetivo da execução [nao verificado]. [nao verificado]

**3. Desenho proposto**

Substituir `app/docs/LEIS-UI.md:222` por exatamente esta linha.

```text
Telas aprovadas: ["Painel Situacional", "Ausências com a gaveta", "Colaboradores", "Gaveta da ficha", "Ficha completa", "Postos", "Configurações", "Chamado aberto", "Central", "Vincular Colaboradores"]
```

Em `app/core/tests/test_modelo_da_casa.py:21-37,103-108,178-180`, acrescentar os imports, substituir `PROVAS`, retirar o import de `prova_colaboradores` da classe e aplicar os trechos abaixo nos respectivos métodos. Proposta [nao verificado por execução].

```python
import unittest
from importlib import import_module
PROVAS = {
    'Painel Situacional': ('prova_painel',),
    'Ausências com a gaveta': ('prova_ausencias',
        'ponto.tests.test_smoke_gaveta_ausencia.SmokeGavetaAusenciaTest.test_base_grande',
        'ponto.tests.test_smoke_gaveta_ausencia.SmokeGavetaAusenciaTest.test_base_menor',
        'ponto.tests.test_smoke_gaveta_ausencia.SmokeGavetaAusenciaTest.test_app_grande',
        'ponto.tests.test_smoke_gaveta_ausencia.SmokeGavetaAusenciaTest.test_app_menor'),
    'Colaboradores': ('colaboradores.tests.test_lista_no_modelo.ListaNoModeloTest.test_lista_no_modelo',),
    'Gaveta da ficha': ('colaboradores.tests.test_gaveta_da_ficha.GavetaDaFichaTest.test_gaveta_nas_portas_e_cascas',),
    'Ficha completa': ('colaboradores.tests.test_ficha_no_modelo.FichaNoModeloTest.test_ficha_no_modelo',),
    'Postos': ('colaboradores.tests.test_postos_no_modelo.PostosNoModeloTest.test_postos_no_modelo',),
    'Configurações': ('core.tests.test_configuracoes_no_modelo.ConfiguracoesNoModeloTest.test_hub_direitos_e_modelo',),
    'Chamado aberto': ('chamados.tests.test_chamado_no_modelo.ChamadoNoModeloTest.test_navegador',),
    'Central': ('prova_central',),
    'Vincular Colaboradores': ('prova_vincular',),
}
# Em provas_aprovadas, substituir o retorno:
    nomes = json.loads(linha[1])
    provas = {prova: nome for nome in nomes for prova in PROVAS[nome]}
    if len(nomes) != len(set(nomes)) or set(nomes) != set(PROVAS):
        raise AssertionError('L13: lista e provas divergem')
    return provas
# Em test_telas_do_modelo, substituir de hoje = ... até o fim:
        for prova, tela in provas_aprovadas(lei).items():
            with self.subTest(tela=tela, prova=prova):
                if '.' not in prova:
                    getattr(self, prova)()
                else:
                    modulo, nome, metodo = prova.rsplit('.', 2)
                    classe = getattr(import_module(modulo), nome)
                    self.assertTrue(issubclass(classe, unittest.TestCase) and classe.__module__ == modulo)
                    self.assertIn(metodo, unittest.TestLoader().getTestCaseNames(classe))
# Acrescentar a test_guarda_da_lei:
        with self.assertRaises(AssertionError): provas_aprovadas('Telas aprovadas: []')
        linha = 'Telas aprovadas: ' + json.dumps(list(PROVAS))
        with self.assertRaises(AssertionError): provas_aprovadas(linha[:-1] + ', "Central"]')
```
Importar o módulo permite consultar a classe sem expô-la à descoberta de testes do selo. Importar diretamente a classe no escopo global pode duplicar sua descoberta. Duplicação efetiva pelo runner [nao verificado]. A duplicação de Colaboradores ocorreria pela chamada manual já existente. `app/core/tests/test_modelo_da_casa.py:37,108`, `app/colaboradores/tests/test_lista_no_modelo.py:87`

**4. Outros leitores.** Só encontrei o selo lendo a lista. `test_leis_indice.sh` lê `CORTES.json` e `LEIS.md`, assim como seu teste em `bin/tests/test_grade_fonte_em_dados.py:739-760`. A suíte inteira inclui os quatro aplicativos envolvidos. `bin/regua.sh:23`

**5. RED e cinco defeitos a plantar na construção** [nao verificado por execução].

RED inicial, exigir lista não vazia em `test_guarda_da_lei`, hoje vermelho pela leitura de `app/core/tests/test_modelo_da_casa.py:32`.

1. Acrescentar `"Sem prova"` — `test_guarda_da_lei` e `test_telas_do_modelo`.
2. Repetir `"Central"` — `test_guarda_da_lei` reforçado.
3. Apontar Postos para método inexistente — `test_telas_do_modelo`.
4. Aumentar a linha de Postos para 30px — `test_postos_no_modelo.py:47`.
5. Tirar o arredondamento da gaveta de Ausências — `test_smoke_gaveta_ausencia.py:28`.

**6. Teto.** Proposta de 1 linha de produto e 34 de teste, sem contar comentários de localização. Contaria conservadoramente `LEIS-UI.md` como produto. Regra específica de contabilização [nao verificado]. Cabe no aval fornecido, em uma volta. [nao verificado]

**7. PERGUNTAS DE LEI: 0.** A L13 e o aval fornecido resolvem o desenho. `app/docs/LEIS-UI.md:216-227`, `CLAUDE.md:197-207`. O anexo `x_1_aval.txt` estava ausente na cópia, por isso usei o texto colado. Hash, RED e suíte [nao verificado].

## 02/01 00:00 · sessao f23ae5733b7c · - · - · origem=Ronald (tmux)

**Leitura concluída**, com referências para o dossiê enviadas ao agente principal.

- O CSS comum sobrepõe as cores dos botões de ação com `!important`. A peça deve restabelecer vermelho, verde, amarelo e azul explicitamente, mantendo o formulário compartilhado da Folha intacto. `app/static/css/hasner-ponto.css:378-395`
- A transferência confirma antes da validação nativa. Mover a confirmação do `onclick` para o `onsubmit` mantém o diálogo e impede envio sem posto selecionado. `app/templates/colaboradores/editar.html:217-225`, `app/templates/core/_dialogo.html:237-256`
- O caminho Editar → Conta bancária → Editar perde o contexto de retorno. As ferramentas `next_para` e `voltar` permitem preservá-lo. `app/templates/colaboradores/editar.html:207`, `app/templates/colaboradores/conta_bancaria.html:6`, `app/core/templatetags/nav_extras.py:41-45,86-105`
- Foram encontrados 14 usos de `badge-info` e 15 templates que realmente aplicam `hx-input`. As listas completas, suas referências e os dois falsos positivos foram encaminhados.
- Os números de matrícula, datas de admissão e demissão, dados bancários e histórico de vínculos foram comparados com as telas irmãs por suas fontes. `app/colaboradores/models.py:304-307,550-591,828-835`, `app/colaboradores/views.py:379-380,405-406,1930`, `app/folha/services/rescisao.py:14-18,137-159`

Nenhum arquivo foi alterado. Testes e aparência no navegador [nao verificado]. [nao verificado]

## 02/01 00:00 · sessao d54fed063d40 · - · - · origem=Ronald (tmux)

Dossiê de testes enviado ao agente principal, incluindo os contratos de navegação, as provas das duas cascas, o censo dos testes relacionados, dez mutantes propostos e o caso RED da barra de lote sem alvos. Nenhum arquivo alterado. Execução da suíte e comportamento visual [nao verificado]. [nao verificado]

## 01/01 23:59 · sessao a97f2a6afc12 · - · - · origem=Ronald (tmux)

- Edição grava pela porta `salvar_inteiro`, com transação, proteção de CPF/conta e preservação dos valores definidos pelo sistema. `app/colaboradores/views.py:1590-1657`, `app/colaboradores/services/colaborador.py:156-180`.
- T — `data_admissao` e `data_nascimento` chegam como texto à reexibição, mas passam pelo filtro `date`. Usar o POST diretamente no render de recusa e ampliar o teste existente. `app/core/reexibir.py:21-46`, `app/templates/colaboradores/editar.html:78,95`, `app/colaboradores/tests/test_bug109_form_nao_descarta.py:45-82`.
- T — Salvar perde a origem, inclusive quando a recusa devolve HTML. Inserir envelope oculto e conservar sua query no redirect para a própria edição, seis linhas estimadas. `app/templates/colaboradores/editar.html:25-26`, `app/core/templatetags/nav_extras.py:49-75`, `app/colaboradores/views.py:1648-1650`, `app/core/respostas.py:38-49,185-193`.
- B — DP padrão vê Transferir, mas não possui `editar_postos`. `app/colaboradores/mixins.py:401-410`, `app/colaboradores/views.py:1666`, `app/templates/colaboradores/editar.html:214-225`.
- B — Editor sem `gerir_credenciais_app` vê ações de senha/onboarding para alvo comum e recebe recusa. `app/colaboradores/views.py:1655,1788,1811,1831,1889`.
- B — Empresa atualmente invisível não aparece na seleção, permitindo troca inadvertida da empresa ao salvar outro campo. `app/colaboradores/queries.py:83-92`, `app/templates/colaboradores/editar.html:82-84`, `app/colaboradores/views.py:1592`.
- B — JavaScript exige cadastro completo, embora o juiz só exija nome na edição. `app/templates/colaboradores/editar.html:299`, `app/colaboradores/services/cadastro.py:63-75`.
- B — Reset onboarding sem limpar as datas de câmera/GPS pode manter `onboarding_completo=True`. Disparar em pessoa sem etapas pendentes também não abre modal. `app/core/credenciais.py:253-259`, `app/colaboradores/models.py:408-427`, `app/core/views.py:180-184`.

Casos propostos por leitura. Execução e ocorrência em produção [nao verificado].

## 01/01 23:59 · sessao 830ae26f8df2 · - · - · origem=Ronald (tmux)

Inventário de testes, guardas, proposta de RED e dez defeitos plantados entregue ao agente principal com referências. A leitura confirmou os contratos de preservação do formulário, CPF, direitos, confirmação de desligamento e cascata CSS. Nenhuma suíte executada, nenhum arquivo gravado. [nao verificado]

## 01/01 23:59 · sessao a32cda4e70c4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir trava e tres cacas | onde: app/docs/LEIS-UI.md:222

**a) Conferência por item**

- **(1) Verde.** A L13 prevê preencher a lista após aprovação. A peça própria inclui teste, atendendo à L-106. app/docs/LEIS-UI.md:216-227; app/docs/LEIS.md:134.
- **(2) Verde.** A caça e o destino dos achados respeitam o escopo literal e a triagem. CLAUDE.md:170-177. [nao verificado]
- **(3) Verde.** Os três defeitos do calendário estão demonstrados. O período e seus destinos podem sair prontos do serviço. app/templates/colaboradores/calendario_partial.html:43-67; app/colaboradores/services/calendario.py:415-451.
- **(4) Verde.** A moldura do posto e a correção de `badge-info` têm autorização expressa no aval fornecido. app/static/css/hasner-ponto.css:440-487,590-593.
- **SO REGISTRAR — Verde.** A classe e os destinos dos relatórios conferem. app/static/css/hasner-ui.css:1391; app/docs/BACKLOG.md:3045-3046,3141,3604.

**b) LEIS-UI**

- L1–L7 continuam exigindo fonte única, ações verdadeiras, retorno de ações lentas e filtros coerentes. app/docs/LEIS-UI.md:12-85.
- L8–L11 preservam diálogos da casa, ícones e medidas. app/docs/LEIS-UI.md:87-201.
- L12 e L13 permitem as mudanças expressamente pedidas neste aval. app/docs/LEIS-UI.md:203-227.

**c) As dez aprovações e suas provas existentes**

As frases abaixo vêm dos avais fornecidos. Os caminhos indicam as provas encontradas na cópia.

| Tela | Frase de aprovação | Prova |
|---|---|---|
| Painel Situacional | “no Painel Situacional: aprovada” — DUAS-RESPOSTAS | app/docs/CORTES.md:4896; app/core/tests/test_modelo_da_casa.py:85 |
| Ausências com gaveta | “a gaveta da Ausencia” — SUPERVISOR, (9) | app/core/tests/test_modelo_da_casa.py:88; app/ponto/tests/test_smoke_gaveta_ausencia.py:186 |
| Colaboradores | “a lista de Colaboradores” — SUPERVISOR, (9) | app/colaboradores/tests/test_lista_no_modelo.py:60 |
| Gaveta da ficha | “a gaveta da ficha” — SUPERVISOR, (9) | app/colaboradores/tests/test_gaveta_da_ficha.py:93 |
| Ficha completa | “a ficha completa” — SUPERVISOR, (9) | app/colaboradores/tests/test_ficha_no_modelo.py:50 |
| Postos | “Postos, Configuracoes e o chamado aberto estao aprovadas” | app/colaboradores/tests/test_postos_no_modelo.py:70 |
| Configurações | Mesma frase — TRES-TELAS-APROVADAS | app/core/tests/test_configuracoes_no_modelo.py:29 |
| Chamado aberto | Mesma frase — TRES-TELAS-APROVADAS | app/chamados/tests/test_chamado_no_modelo.py:88 |
| Central | “Central e Vincular Colaboradores eu aprovo agora” — x_1 | app/core/tests/test_modelo_da_casa.py:91 |
| Vincular Colaboradores | Mesma frase — x_1 | app/core/tests/test_modelo_da_casa.py:94 |

**d) VEZ, TETO e emendas**

- VEZ correta conforme o corte fornecido. Preserva a vaga do motor e o comboio montado. CLAUDE.md:212-215.
- TETO correto — 10/40, uma volta; 100/150, 90/110 e 110/110, duas voltas cada. Adicional de 20/30 por peça somente para defeitos da caça, conforme x_1. CLAUDE.md:277-281.
- Emendas corretas e restritas ao calendário e à gaveta do posto. app/docs/CORTES.md:4854,4866,5129,5140.

**e) Mão única**

- Rodei o juiz sobre os caminhos expressamente previstos. As três peças e a trava são mão dupla. Qualquer inclusão de teste sob `ponto/` ou `folha/` exige nova classificação e, sendo mão única, opus final. CLAUDE.md:163-177; bin/mao_unica.py:234-292.

**Observações**

1. Os dois anexos foram fornecidos no pedido. Seus arquivos e os avais mais recentes estão [nao verificado] na cópia. Os números de produção também estão [nao verificado].
2. Ausências teve a volta pedida pela gaveta. O SUPERVISOR aprova expressamente a gaveta, e o aval atual inclui a tela inteira na lista. app/docs/CORTES.md:4896.
3. A guarda já reprova nome sem prova. O vínculo das dez provas deve evitar execução duplicada. app/core/tests/test_modelo_da_casa.py:28-32,103-108,178-180.
4. O B3 admite também liberação por ERRO-BOBO com outro opus independente. Aguardar Ronald é a opção mais restritiva. .claude/skills/paradas-e-avais/SKILL.md:20-31.
5. O smoke do Ronald pode ocorrer depois do pouso, respeitando a exigência anterior ao push nas duas cascas. app/docs/LEIS.md:101.

## 01/01 23:57 · sessao a98f0ceb6502 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: fechar os briefs e seguir a vez aprovada | onde: CLAUDE.md:214 [nao verificado]

**a) Conferência por item**

- (1) Sem divergência. O corte Ronald autoriza expressamente a mudança de ordem. CLAUDE.md:214, app/docs/CORTES.md:3150.
- (2) Sem divergência. A cobertura conserva sua vez original. app/docs/CORTES.md:3165, app/docs/BACKLOG.md:3088.

**b) Dependência da cobertura**

- Validar: sim. `Batida.posto_efetivo` já existe e recebe o posto da substituição. app/ponto/models.py:94, app/api/views.py:589, app/ponto/services/triagem_batida.py:702.
- Uniformes: nenhuma dependência encontrada da cobertura futura. O pedido já guarda seu posto e usa o vínculo do dia. As portas de pedir e entregar existem. app/colaboradores/models.py:1187, app/colaboradores/services/uniformes.py:71,75,185.
- O recorte dos postos do supervisor também existe. app/colaboradores/services/estrutura.py:454.

**c) e d)** Sem outra divergência encontrada. A leitura da emenda está correta. As exceções de escrita e acesso às fotos estão expressas no anexo x_2, frente às regras anteriores de app/docs/CORTES.md:3620,3868,4369,4374.

**Observações**

1. A linha da exceção é especificamente GESTAO-DE-CAMPO-CELULAR-F1, em app/docs/BACKLOG.md:3088. Seu registro atualizado, o AVISO RESPONDIDA e a conferência anterior estão [nao verificado]. Os anexos x_1 e x_2 foram conferidos pelo texto fornecido.
2. Preservar a precedência da peça 1. A cópia ainda julga pelo posto da ficha. app/ponto/services/geofence.py:433, app/ponto/signals.py:343. Seu pouso posterior está [nao verificado].
3. Preservar também a prova no aplicativo, a medição de desempenho e todos os critérios de Pronto do anexo x_2:23–27.
4. A liberação do B3 pelo Ronald é compatível com a regra viva, que também prevê liberação por aprovação independente em caso de ACHADO. .claude/skills/paradas-e-avais/SKILL.md:20–32.

## 01/01 23:54 · sessao b4669bc6cf53 · ENTRADA-LOTE72-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255

**Referências:** B = app/docs/BACKLOG.md, C = app/docs/CORTES.md, L = app/docs/LEIS.md. A numeração do anexo está uma linha adiante da cópia. O arquivo `x_1_linhas.md` e os metadados Git estavam indisponíveis. Hash da cópia [nao verificado].

**Regra de entrada:** abaixo de dez pessoas, sem dinheiro errado exportado, cabe saída simples. Todas as entradas fechadas têm zero voltas novas. Motor, escala, vínculo e competência entregue exigem `!` (CLAUDE.md:193-196,255-283).

**Medidas e sondas:** o anexo não identifica dia, hora e pessoa de cada ocorrência [nao verificado]. Os exemplos X→Y abaixo são condicionais, em 01/01 às 09h. Sondas propostas, nenhuma executada.

- **Q1:** `DecisaoPergunta.objects.filter(ato='recusa',ato_texto__in=['07:00','00:00'],pergunta__tipo_resposta='hora')`. Contar `pergunta__colaborador_id, pergunta__data_evento`. Origem e toque [nao verificado] (app/chamados/models.py:3039-3076,4886-4891).
- **Q2:** `FuroDiario.objects.filter(colaborador__posto__isnull=True)` pelos campos `colaborador_id,data`. `PostoSupervisor.objects.all()` por `supervisor_id,criado_em__date`. Medem universo e vínculos, respectivamente (app/escala/models.py:2179-2190, app/colaboradores/models.py:648-666).
- **Q3:** `LogAuditoria.objects.filter(modelo=M,acao=A)` por `usuario_id,criado_em__date`. Para F1, `_trilhas()[0].filter(da_correcao=True,modelo='PerguntaDisputa')`, cruzar `objeto_id` com `PerguntaDisputa.pk`. Para F2, perfil, filtrar `modelo='User',acao='alterar_perfil_adm'`, contar `valor_depois__colaborador_id,criado_em__date` (app/core/models.py:349-373, app/core/atos_de_gestao.py:582-591).
- **Q4:** `TokenAcessoWeb.objects.filter(plataforma__gt='',usuario__colaborador__isnull=False)` por `usuario__colaborador__pk,criado_em__date`. Mede pessoas-dia com sessão. Exposição à tela [nao verificado] (app/core/models.py:393-420).
- **Q5:** `Ausencia.objects.filter(tipo='ferias',agendamento_ferias__isnull=False)` por `colaborador_id,data,registrado_por_id,agendamento_ferias__agendado_por_id`. Para ausências em geral, aplicar `dias_do_registro_que_contam` ao intervalo mensal. A igualdade de autores não prova remarcação errada (app/ponto/models.py:774-854, app/relatorios/views.py:205-223).
- **Q6:** para cada colaborador, `consulta_do_app(c)['pendentes']`, contar `colaborador_id,data_evento`. Para mensagens, `FollowupChamado.objects.filter(**filtros_mensagem_nao_lida(),chamado__in=chamados_do_colab(c))`, contar `chamado__colaborador_id,criado_em__date` (app/chamados/models.py:1892-1910, app/chamados/services/pergunta_no_app.py:76,134-171).
- **Q7:** pares de `EnvioHolerite` da mesma empresa e competência com `a.iniciado_em<b.concluido_em` e `b.iniciado_em<a.concluido_em`. Interseção de `alvo`, cruzar com `Holerite.pk` e `colaborador_id`. Mede risco de envio simultâneo (app/holerite/models.py:104-108,243-263).
- **Q8:** `HistoricoVinculo.objects.filter(motivo='vinculo')` por `colaborador_id,data`. `CelulaDia.objects.filter(Q(regenerada_em__isnull=False)|Q(editada_em__isnull=False))` por `colaborador_id,data` (app/colaboradores/models.py:550-585, app/escala/models.py:1978-2029).
- **Q9:** `CasoResolverLavrado.objects.filter(competencia_ano=ano,competencia_mes=mes)` por `colaborador_id,dia`. Para HE, acrescentar `tipo='he'`. `AvisoResolver.objects.filter(aviso_estado__in=['pendente','falha'])` por `colaborador_id,dia` (app/chamados/models.py:5652-5680,5776-5789).
- Aplicar às sondas datadas os intervalos `[01/12,01/01)` e `[01/01,01/02)`. Sobre os pares distintos `(pessoa,dia)`, contar pessoas distintas e pares pessoa-dia. Onde falta histórico, a ocorrência passada permanece [nao verificado].

| Anexo → B / item | Código hoje, impacto e sonda | Cruzamento / teto | Saída | Motivo | Onde |
|---|---|---|---|---|---|
| 3047→3046 Ausências | Três portas ainda separadas. [nao medido], Q5 | Aparência, templates de ausência | ESPERA PALAVRA | Aguarda desenho e autorização | app/relatorios/urls.py:13-17, C:4180,4590 |
| 3049→3048 Toque | API pode aceitar 07:00 sem toque → próxima versão exige toque. 85 recusas, 34 pessoas, 29 com sinal app em 30/12. Q1 | Livro/ESMERIL-V2, api/views.py. Versão próxima | FATIA DE APP | Aval já dado, preserva versões atuais | app/api/views.py:2584-2634, app/chamados/views.py:1476-1488, C:4180 |
| 3064→3063 (1) Regex | Regex própria permanece. Parser comum disponível. [nao medido], instrumento | ESMERIL-DA-FABRICA | ESPERA PALAVRA | Selo precisa reabrir | bin/tests/test_censo_antes_da_vaga.sh:286-290, bin/rc_sem_colher.py:190-203 |
| 3064→3063 (2) Prova | SHA indisponível ou recibo inválido → roda tudo. [nao medido] | Mesma dona | ESPERA PALAVRA | Falha segura | bin/tests/test_censo_antes_da_vaga.sh:282-346 |
| 3064→3063 (3) RED | Byte e Git têm testes isolados. Cadeia completa faltante. [nao medido] | Mesma dona | ESPERA PALAVRA | Teste complementar reservado | bin/tests/test_censo_antes_da_vaga.sh:730-752,885-905 |
| 3064→3063 (4) Host | Quatro recusas presentes. Negativos faltantes. [nao medido] | Mesma dona | ESPERA PALAVRA | Código já recusa | bin/tests/test_censo_antes_da_vaga.sh:252-267 |
| 3064→3063 (5) Timeout | 90 segundos podem produzir vermelho por carga. [nao medido] | Mesma dona | ESPERA PALAVRA | Reservado à reabertura | bin/tests/test_censo_antes_da_vaga.sh:892,910, C:1214-1224 |
| 3065→3064 Concorrência | Células e feriados em lote. Corrida efetiva [nao verificado]. Q8 | O280, fechamento.py, calculador. `!` se motor | ESPERA PALAVRA | Sobras da DIA congeladas | app/ponto/services/fechamento.py:833-901, C:3695-3702 |
| 3065→3064 Comentário | Última batida já vem de fora. Texto incompleto. [nao medido] | Motor novo, nucleo.py | FECHAR | Documentação sem erro demonstrado | app/ponto/calculador/nucleo.py:398-444, app/ponto/motor_calculo_v2.py:854 |
| 3068→3067 Postos | Relê dono após gravação, recusa conflito 409. Pousos 24/12. Q2 | Gestão de campo, estrutura.py | JA FAZ | Entrega pousada | app/colaboradores/services/estrutura.py:295-354,405-411 |
| 3068→3067 Cliques/testes | Cinco cliques pendentes. Teste 409 presente. Demais casos [nao verificado] | Uma última volta já concedida | FECHAR | Resta conferência do Ronald | app/core/tests/test_smoke_supervisao_campo.py:1502,1584, C:1905-1919 |
| 3068→3067 Docstrings | Texto antigo. [nao medido] | Gestão de campo celular, mixins.py | FATIA DE GESTAO-DE-CAMPO-CELULAR | Acerto junto da própria tela | app/colaboradores/services/estrutura.py:7, app/colaboradores/mixins.py:223 |
| 3068→3067 Ranking | `ranking()` existe, só chamadores de teste encontrados. Q2 | Limpeza ESMERIL, L-111 | FATIA DE ESMERIL | Apagar juiz órfão pela lei | app/escala/services/furos_diarios.py:122-167, L:139, CLAUDE.md:172 |
| 3073→3072 F1 | Corrigir e validar antes dava duas linhas → agora uma. 226 ocorrências/120 dias. Q3 | Gestão de campo, atos_de_gestao.py | JA FAZ | Pousou 01/01 10:19 | app/core/atos_de_gestao.py:337,582-591 |
| 3073→3072 F2 | Confirmar trabalho, encerrar pergunta, arquivar e cadastrar feriado classificados. Cerca de 80 confirmações. Q3 | Gestão de campo/F5 | JA FAZ | Parte principal pousada | app/core/atos_de_gestao.py:365-438 |
| 3073→3072 F2 perfil | Alterar perfil ainda cai como efeito. Setor já é ato. Q3, [nao medido] | atos_de_gestao.py | FECHAR | Sobra sem impacto comprovado | app/core/credenciais.py:230-234, app/core/atos_de_gestao.py:432,457-460 |
| 3073→3072 F4 | Frases sem acento. Q3, [nao medido] | Aparência | FECHAR | Defeito textual sem dano | app/core/atos_de_gestao.py:218 |
| 3073→3072 F5 | 15 frases antigas sem nome em 24/12. Q5 | Gestão de campo | FECHAR | Saldo histórico já encerrado | app/core/atos_de_gestao.py:222-227 |
| 3073→3072 F6 | Ex-gestor nunca ligado pode sumir. Q3, [nao medido] | Gestão de campo | FECHAR | Sem caso medido | app/core/atos_de_gestao.py:695-700 |
| 3073→3072 F8 | Primeiro instante do clique agrupado. Q3, [nao medido] | Gestão de campo | FECHAR | Diferença visual sem dano | app/core/atos_de_gestao.py:621-631 |
| 3073→3072 N1 | Cura registra evento. Uma linha/120 dias | Ponto, trilha | JA FAZ | Escrita tem auditoria | app/ponto/management/commands/curar_ausencia_sem_fim.py:60-66 |
| 3073→3072 Célula apagada | 0 em 691. Q3, excluir `objeto_id__in=CelulaDia.objects.values('pk')` | Gestão de campo | FECHAR | Zero ocorrência medida | app/core/atos_de_gestao.py:365-367,468 |
| 3073→3072 Ator sistema/feriados | Ator reconhecido. Importação ainda sem ato específico. Q3, [nao medido] | Gestão de campo | FECHAR | Sem dano demonstrado | app/core/atos_de_gestao.py:331, app/core/views_config.py:147-185 |
| 3074→3073 S1 | Filtro usa device, contador usa sessão. Busca por matrícula diverge. Q4, [nao medido] | Situacional, aparência | FECHAR | Tela não envia esses filtros | app/colaboradores/services/situacional.py:40-114, app/colaboradores/views.py:3140-3151 |
| 3074→3073 S2 | Lê histórico inteiro. 138.025 linhas/70 ms em 25/12. Q4 | Mesmo serviço | FECHAR | Custo medido sem dano | app/colaboradores/services/situacional.py:40-46 |
| 3074→3073 S3 | Comentário antigo, sete dias definidos separadamente. [nao medido] | Pirâmide, auditor de chamados | FECHAR | Sem divergência atual provada | app/core/management/commands/lavrar_placar_situacional.py:29, app/chamados/management/commands/auditar_invariantes_chamados.py:1245 |
| 3074→3073 S4 | Docstring antiga, teste complementar. [nao medido] | Pirâmide | FECHAR | Cobertura complementar | app/colaboradores/tests/test_o200_pino_geo_le_o_juiz.py:25-29 |
| 3074→3073 S5 | Atualização do recorte com tela aberta [nao verificado]. Sonda navegador | Aparência | FECHAR | Sem reclamação ou medida | B:3073 |
| 3075→3074 Remarcar | Dia novo recebe autor original → deveria receber quem remarcou. 33 registros em 26/12. Q5 | Ausência, férias | LISTA AO DP | Reabre acima de dez pessoas | app/ponto/services/ausencia.py:1675, app/ferias/views.py:739-750 |
| 3075→3074 Cancelar comum | Autor ausente na porta. Q5, [nao medido] | Férias | FECHAR | Sem caso medido | app/ferias/services.py:661-676 |
| 3075→3074 Cancelar lote | Grava usuário na observação. Q5 | Férias | JA FAZ | Autor já registrado | app/ferias/services.py:679-707 |
| 3076→3075 Avisos | Formulário e contador compartilhados. 518/518 em 25/12. Q6 | App e PWA | JA FAZ | Pousou, resta clique | app/chamados/views.py:665-696, app/api/painel_do_app.py:49-52, C:2046-2065 |
| 3078→3077 Não lidos | 272/430 chamados, 194 pessoas em 25/12. Predicado humano e visível. Q6 | F5, escolhido | JA FAZ | Pousou 28/12 | app/chamados/services/pergunta_no_app.py:134-171 |
| 3078→3077 Gaveta ticket | URL agora vem da porta própria. Q6 | Templates chamados | JA FAZ | Destino corrigido | app/templates/chamados/partials/_meus_arquivados.html:39 |
| 3078→3077 Comentário ticket | Usa identificador do ticket. Q6 | Chamados/views.py | JA FAZ | 404 de origem corrigido | app/templates/chamados/detalhe.html:131, app/chamados/views.py:276-362 |
| 3078→3077 Fila final | 500 transitório, três moldes, guarda antiga. [nao medido] | F5, ESMERIL-V2. Migration 0064 já pousada | FECHAR | Sem novo caso comprovado | B:3077, app/chamados/services/nota.py:93, C:2426-2428 |
| 3079→3078 Holerite | Indicador e desabilitado no mesmo botão. [nao medido] | Holerite. Teto de uma volta gasto | FECHAR | Depende da trava de envio | app/templates/holerite/_celula_lista.html:31,39 |
| 3079→3078 Folha | Botão usa somente desabilitação | Folha | JA FAZ | Combinação retirada | app/templates/folha/_gestao_lista.html:30 |
| 3080→3079 Envio | Dois pedidos podem enviar dois avisos → esperado um. 28/12: 0 concorrentes, 0 duplicatas. Q7 | Holerite, mão única | FECHAR | Reabre com dez pessoas duplicadas | app/holerite/servicos.py:92-154, app/holerite/views.py:635-649 |
| 3087→3086 Dia/período | Ainda depende de desenho. Q8, [nao medido] | Celular, vínculo `!` | ESPERA PALAVRA | Corte reserva operação | C:2082-2095 |
| 3087→3086 Escala junto | Vínculo e escala desde amanhã já disponíveis. Q8 | Colaboradores/services/vinculo.py | JA FAZ | Porta existente | app/colaboradores/views.py:796-849, app/colaboradores/services/vinculo.py:1238-1296 |
| 3087→3086 Desfazer | Desfazer supervisor existe. Desfazer colocação aguarda. Q8 | Vínculo `!` | ESPERA PALAVRA | Falta desenho | app/templates/colaboradores/partials/_gaveta_posto_script.html:283-295, C:2093-2094 |
| 3087→3086 Casos | [nao medido], Q9 | Celular/F5 | ESPERA PALAVRA | Só registrado | C:2082-2095 |
| 3087→3086 Histórico | [nao medido], Q8 | Gestão de campo | ESPERA PALAVRA | Só registrado | C:2082-2095 |
| 3087→3086 Celular | Postos/Pessoa/Meu dia em leitura. Escrita aguarda desenho. Q8 | GESTAO-DE-CAMPO-CELULAR | ESPERA PALAVRA | Corte autoriza somente leitura | app/core/views_gestao_campo.py:127-156, C:3613-3627 |
| 3095→3094 Lista | Página, colunas e recorte implementados. Q9 | F5 | JA FAZ | Lista pousada | app/chamados/views_resolver.py:156-170,438-480 |
| 3095→3094 (1) HE gaveta | Recorta pessoa aberta. Q9 | F5, resolver.py | JA FAZ | Leitura curta existente | app/chamados/services/resolver.py:73-92, app/ponto/services/gestao_he.py:443-465 |
| 3095→3094 (4) Próxima pessoa | Pré-carregamento presente. Duração real [nao medido] | F5, teto 70/180, uma volta | JA FAZ | Próxima pessoa já carregada | app/templates/chamados/partials/_js_resolver.html:275-357, C:3801 |
| 3095→3094 Fatia 3 | Mais, marcar, cobrar e trilha implementados. Q9 | F5 | JA FAZ | Absorvida pela F5 | B:3125, app/templates/chamados/resolver.html:76-102, app/chamados/views_cobrar.py:476-488 |
| 3095→3094 Cinco campos futuros | Previsto/batido, antigos, agrupamento, responsável, saldo. [nao medido], Q9 | F5 | ESPERA PALAVRA | Alteração de produto reservada | C:2310-2319 |
| 3095→3094 Matriz única | Miolo ficou fora pelo aval posterior. Q9 | F5 | FECHAR | Desenho substituído | C:2686-2698 |
| 3095→3094 Espera e textos | Espera visível e textos presentes. Sonda navegador | F5 | JA FAZ | Complemento absorvido | app/templates/chamados/resolver.html:10-22,62-65 |
| 3096→3095 (1) Leitor de tela | `role=status` dentro da área ocupada. Anúncio [nao verificado]. Sonda leitor | F5 | FECHAR | Sem dano medido | app/templates/chamados/resolver.html:62, app/templates/chamados/partials/_js_resolver.html:48-60 |
| 3096→3095 (2) Endereço | Chave agora usa mapa de bits comprimido. Sonda tamanho com 1.250 pessoas | F5 | JA FAZ | Representação substituída | app/chamados/views_resolver.py:175-195 |
| 3096→3095 (3) Sem dia | Julgamento individual permanece. Q9, perguntas sem `data_evento`. [nao medido] | Pirâmide, F5 | FECHAR | Sem impacto provado | app/chamados/juizes.py:2735, app/chamados/services/resolver_caso.py:505-518 |
| 3096→3095 (4) Espera atrás | Índices 2 e 10999 permitem sobreposição. Sonda navegador | F5, aparência | FECHAR | Sem dano medido | app/templates/chamados/resolver.html:10, app/templates/core/_drawer_generico.html:3-4 |
| 3096→3095 (5) Coletiva | Pode escolher dia distinto do fato mostrado. Comparar `data_evento` com `dia_do_fato(chamado)`. [nao medido] | F5, escala `!` se gravada | FECHAR | Sem caso real demonstrado | app/chamados/views_resolver.py:369-377, app/chamados/services/resolver.py:95-101 |
| 3096→3095 (6) Recusa simultânea | Fotografia transacional e retorno à leitura viva. Q1 | F5 | JA FAZ | F4 protege leitura | app/chamados/views_resolver.py:335-340,443-447, app/chamados/services/resolver_lavrado.py:97-148 |
| 3096→3095 (7) Última pessoa | Pode dizer acabou com pessoa nova. Sonda concorrente, [nao medido] | F5 | FECHAR | Achado raro aceito no corte | app/templates/chamados/partials/_js_resolver.html:552-568, C:2914-2923 |
| 3096→3095 (8) HE | Leitura curta já implementada. Q9 | F5, ponto | JA FAZ | Absorvida pela leitura curta | app/ponto/services/gestao_he.py:443-465 |
| 3096→3095 (9) Avisos externos | Ato pode esperar dez minutos. Após 25, leitura viva. Q9 | F5 | FECHAR | Reabre mediante reclamação ou medida | C:3675-3685, app/chamados/services/resolver_lavrado.py:20-27 |
| 3096→3095 (10) Teste | Tipo de ausência criado se faltar | F5, somente teste | JA FAZ | Cura presente | app/chamados/tests/test_avisos_resolver.py:381-388 |
| 3099→3098 F4 relógio | Cron e leitura viva presentes. 27/12: 17 e 14 segundos. Q9 | F5, sem migration | JA FAZ | Relógio corrigido | app/config/crons.py:434-435, app/chamados/views_resolver.py:443-453 |
| 3099→3098 (2) Medida | 28/12, cópia: 1,6–7,3 s contra 14,7–20,5 s. Tempo atual [nao medido] | F5 | FATIA DE CENTRAL-DE-ACAO-LISTA-F5 | Falta medida após pousos | B:3098, C:3801 |
| 3099→3098 (3) HE lista | Leitura somente dos itens necessários. Q9 | F5. Teto 50/150, uma volta | JA FAZ | Otimização presente | app/ponto/services/gestao_he.py:443-465 |
| 3099→3098 (5) Filtrar antes | Recorte anterior à montagem presente. Tempo atual [nao medido] | F5. Teto 80/200, uma volta | JA FAZ | Caminho já otimizado | app/chamados/services/resolver_lavrado.py:59-150 |
| 3099→3098 Reler pessoa | Releitura recortada presente. Q9 | F5 | JA FAZ | Fatia incorporada | app/chamados/services/resolver_lavrado.py:154-181 |
| 3099→3098 Fila, folga grande | Cerca de 110 pessoas numa rodada. Q9, duração atual [nao verificado] | F5 | FECHAR | Sem nova medida | B:3098 |
| 3099→3098 Parâmetro/ramo/texto | Parâmetro sem uso, texto velho. Ramo atual [nao verificado] | F5 | FECHAR | Limpeza sem impacto medido | app/chamados/services/resolver_lavrado.py:122, app/chamados/models.py:5722-5728 |
| 3099→3098 Cron travado/aba | Ocupado previsto, alarme [nao verificado]. JS atual envia X-Resolver. Q9 | F5 | FECHAR | Sem ocorrência demonstrada | app/chamados/management/commands/reconstruir_lista_resolver.py:65-71, app/templates/chamados/partials/_js_resolver_gaveta.html:113 |
| 3099→3098 Trava folgas | Atomic externo permanece. Q8, [nao medido] | F5, escala/vínculo `!` | FECHAR | Sem corrida produtiva demonstrada | app/chamados/services/limbo_folgas.py:100-119, app/chamados/views.py:482-489 |

**Instrumentos:** a conduta da prova já vive em CLAUDE.md:151-155, .claude/skills/suite-e-pistas/SKILL.md:21-26 e bin/volta_intermediaria.sh:2-12. A regra manda rodar tudo na dúvida. O texto da última batida já está no código do motor. Sua presença em CLAUDE.md, skill ou bin/ [nao verificado].

**Perguntas ao Ronald — sim ou não:** autoriza abrir AUSENCIAS-UI (C:4180)? Reabre o selo ESMERIL (C:1214-1224,5147)? Descongela o saldo da DIA (C:3695-3702)? Autoriza desenhar as operações restantes da gaveta do posto (C:2082-2095)? Autoriza os cinco campos futuros da Resolver (C:2310-2319)?

**Nenhuma obra independente abre.** As sondas de exposição a defeitos visuais, concorrência e autoria histórica permanecem incompletas por falta de registro individual [nao verificado]. Aplica-se a ENTRADA-DE-OBRA (CLAUDE.md:255-283).

_3280 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
