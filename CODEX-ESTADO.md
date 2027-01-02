# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 02:34** · publicado em **02/01/2027 02:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 02:34 · sessao 9139373a4cfa · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: fechar a máscara do registro | onde: app/core/recusa_critica.py:86

**1. Os bloqueios do x_2**

- **BLOQUEIA 1:** o CPF isolado passou a ser mascarado, mas a expressão preserva ocorrências adjacentes a outros caracteres. O teste exige essa preservação e chamados ainda entrega valores sem validação ao registrador. `app/core/recusa_critica.py:86`, `app/core/tests/test_contrato_recusa_critica.py:270-281`, `app/chamados/views.py:115`
- O nome continua aparecendo no registro da gaveta do posto. `app/colaboradores/views.py:790-794`
- **VERDE:** os quatro testes anteriormente incompatíveis foram corrigidos. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1558`, `app/ponto/tests/test_aviso_abono_portas_f2.py:162`, `app/folha/tests/test_porta_sem_beco.py:117`, `app/folha/tests/test_he_retem_so_o_colab.py:327`
- **VERDE:** a regularização barrada por permissão registra somente identificadores numéricos e motivo fixo, sem login, CPF ou nome. `app/colaboradores/views.py:3323-3325`, `app/core/recusa_critica.py:77-88`

**2. Tela, campos, endereços e permissão**

- **VERDE:** casca, formulário, gaveta e endereço publicado coerentes com o aval. O juiz permanece `regularizar_batida`. `app/templates/colaboradores/regularizar.html:1-7`, `app/colaboradores/urls.py:97`, `app/colaboradores/views.py:3323`
- A junção dos blocos do template mantém seu conteúdo. `app/templates/colaboradores/regularizar.html:2`

**3. Recusa e gravação**

- **VERDE:** erros de validação impedem a chamada ao escritor. Vínculo encerrado impede a criação da regularização e seus itens. `app/colaboradores/views.py:3334-3349`, `app/chamados/services/regularizacao_ext.py:250-259`
- **VERDE:** a gravação aceita conserva o escritor, parâmetros, tratamento da observação e conversão dos horários. `app/colaboradores/views.py:3330-3345`

**4. Mensagem do commit** [nao verificado]

- Página da casa, retorno com filtros, nome e dias registrados, fallback para o Início — **VERDE**. `app/core/respostas.py:80-118`, `app/colaboradores/views.py:3350-3353`
- Observação preservada, inclusive a quebra inicial — **VERDE** no HTML. `app/colaboradores/views.py:3348`, `app/templates/colaboradores/partials/_form_regularizar.html:12-13`
- Data ou hora inválida recebe motivo de recusa — **VERDE** para linhas com dia. `app/colaboradores/views.py:3334-3342`
- Permissão barrada mantém 403 e ganha registro — **VERDE**. `app/colaboradores/views.py:3323-3325`

**5. Teto**

- Anexo x_1, contando somente entradas: produto **40/40**, teste **61/70**. Numstat Git efetivo [nao verificado]. [nao verificado]

**Fila**

1. A mudança anunciada para o envelope de recusa não aparece na cópia. Continua `render` direto. `app/colaboradores/views.py:3349`
2. «Tudo que digitou» tem ressalvas quanto aos valores aparados, categorias inválidas e horas sem dia. `app/colaboradores/views.py:3330-3341`
3. Retorno a parcial interno continua possível. `app/core/respostas.py:114-115`
4. Teste da permissão negada continua sem cobrar o registro. `app/chamados/tests/test_regularizacao_criar_view.py:50-56`
5. Navegador, três entradas, teclado e resoluções [nao verificado].
6. Identidade do HEAD, mensagem efetiva, produção e resultado da suíte [nao verificado]. [nao verificado]

Leitura somente. Nenhum arquivo alterado, nenhuma suíte executada. [nao verificado]

## 02/01 02:34 · sessao f4a697e5637a · REGISTRO-DE-RECUSA-SEM-CPF · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a perda de cobertura do CPF pontuado | onde: app/core/recusa_critica.py:86

### Bloqueios

- **B1 — Chamados.** Fechou para CPF isolado. Porém, CPF pontuado colado a uma letra escapava da nova máscara, enquanto a expressão da BASE o cobria. O 403 continua gravando a entrada crua. `app/chamados/views.py:111` `app/core/recusa_critica.py:86`
- **B2 — Envelopes.** A mesma regressão alcança a data inválida do Resolver dia e o CEP inválido da admissão. Ambos reproduzem a entrada recebida. `app/ponto/views.py:3633` `app/colaboradores/views.py:1419` `app/core/identifiers.py:113`

### Decisões e máscara

- V-1 e V-2 cumpridas literalmente. CPF isolado, pontuado, corrido, com traços, espaços, `_` ou separadores misturados entre os grupos 3-3-3-2 é mascarado. `app/core/recusa_critica.py:85-87`
- `colab`, `porta`, `objeto`, `dia`, `tipo` e `motivo` recebem essa mesma proteção. Espaços viram `_` nos campos sem espaço. `usuario` recebe somente PK ou `-`. `app/core/recusa_critica.py:53-87`
- Separadores repetidos, agrupamentos diferentes e CPF colado a letras ainda podem escapar. `app/core/recusa_critica.py:86`
- V-3 aceita o mascaramento de onze dígitos isolados. Concordo com a decisão sobre B3. A inexistência de contas desse tamanho em produção está [nao verificado]. `app/colaboradores/migrations/0001_initial.py:68`
- V-4 cumprida. Os novos casos entram na tabela existente. `app/core/tests/test_contrato_recusa_critica.py:270-281`

### Textos comuns

- Telefone `43 99999-0000`, valor `123.456.789,00`, datas, horas e listas separadas por vírgulas permanecem intactos. `app/core/tests/test_contrato_recusa_critica.py:270-281`
- As competências das recusas da folha e dos alertas de ausência permanecem intactas. `app/folha/views.py:252` `app/ponto/views.py:2662-2663`
- A lista de PKs e os nomes da gaveta do posto continuam preservados, ressalvada a decisão dos onze dígitos. `app/colaboradores/views.py:787-794`
- CEP comum permanece intacto. A recusa por tamanho do endereço ou telefone informa somente o campo e o comprimento. `app/colaboradores/views.py:1415-1427` `app/core/validacao.py:62-69`
- Hora com milésimos do próprio registro fica fora da máscara. Ocorrência no motivo de uma recusa [nao verificado]. `app/config/settings/saas.py:122` `app/core/recusa_critica.py:88`

### Testes, leitores e entrega [nao verificado]

- Os dois casos novos ficam vermelhos na BASE, pela expressão antiga do x_5. As conferências anteriores permanecem. `app/core/tests/test_contrato_recusa_critica.py:270-281`
- ESTADO e robô continuam lendo o contador único, com a conta histórica agrupada por PK. `bin/recusa_estado.py:52` `app/api/views_mensageria.py:1886-1889` `app/core/recusa_critica.py:125-127`
- Mensagem do commit verdadeira quanto ao login, agrupamento, telas, motivo da recusa e preservação das linhas antigas. Falsa quanto à cobertura integral do CPF. `app/core/recusa_critica.py:78-127` `app/core/respostas.py:165-206`
- Caso de origem coberto pelo teste. Execução [nao verificado]. `app/core/tests/test_contrato_recusa_critica.py:250-264`
- Pelo x_4, produto **7/15**, testes **50/50**. Pelo x_5, produto **2/2**, testes **3/8**. HEAD e numstat independentes [nao verificado], pois a cópia não dispõe de metadados Git. [nao verificado]

### Fila

1. Telefone corrido de onze dígitos pode ser mascarado. `app/core/recusa_critica.py:86`
2. REGEN grava o login do autor no mesmo arquivo. `app/ponto/portas/regen_exportada.py:332-334`
3. Upload de ausência registra o tipo cru antes da validação. `app/api/views.py:1801-1804` `app/ponto/views.py:2718-2723`
4. Regularização ainda possui recusa fora do envelope. `app/colaboradores/views.py:3324-3325`

## 02/01 02:34 · sessao 8e789b0137b9 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/chamados/tests/test_fila_validar_lote.py:464

**Volta 1 entregue na cópia, dentro do teto.** Os sete arquivos alterados passaram pela análise sintática AST e pelo `git diff --check`. RED, mutantes e suíte aguardam certificação pela sessão [nao verificado]. [nao verificado]

### Decisões implementadas

| Decisão | Implementação |
|---|---|
| R-1 | Uma consulta a `fila_validar_classificada`. `app/api/views_mensageria.py:556` |
| R-2 | Ordenação de apresentação preservada, com detalhes legados e contagens canônicas. `app/api/views_mensageria.py:557-561` |
| R-3 | Bloco `lote` produzido pelo próprio juiz. `app/chamados/services/validacao.py:1614-1617` |
| R-4 | Os detalhes adicionais são condicionados ao pedido da API. `app/chamados/services/validacao.py:1584-1599` |
| R-5 | Opções avaliadas pela guarda da resposta, usando ID ou valor normalizado. `app/api/views.py:2520-2531` |
| R-6 | Cinco testes, cada um com opção aceita e recusada. `app/api/tests/test_hx_api_chamado_vivo.py:81-97` |
| R-7 | Pendência `codigo_folha` pelo juiz cadastral, com ordenação e corte de 20. `app/api/views_mensageria.py:1284-1293` |
| R-8 | Zero juízes novos. Autoridades reutilizadas nos três arquivos de produto acima. |

### Contrato do lote

Exemplo ilustrativo do JSON produzido em `app/chamados/services/validacao.py:1614-1617`.

```json
{
  "lote": {
    "refs": [1, 2],
    "elegiveis": 2,
    "chamados": 1,
    "rotulo": "2 perguntas em 1 chamado",
    "lote_parcial": false,
    "na_fila": "4 perguntas em 2 chamados",
    "rotulos_fora": {
      "b_conversa": "1 pergunta em 1 chamado",
      "d_sem_dado": "1 pergunta em 1 chamado"
    },
    "sem_classificacao": 1
  }
}
```

### Oito defeitos a plantar

| Mutante | Teste que deve pegá-lo | [nao verificado]
|---|---|
| Selecionar as 200 referências pela ordem de apresentação. | `test_fila_validar_lote.py:464` |
| Contar todas as 201 elegíveis antes do corte. | `test_fila_validar_lote.py:464` |
| Reintroduzir o classificador geral na API. | `test_api_mensageria_validar.py:102` |
| Filtrar OUTRO_MOTIVO somente em dicionário. | `test_hx_api_chamado_vivo.py:85` |
| Julgar posto e escala pelo valor em lugar do ID. | `test_hx_api_chamado_vivo.py:88,92` |
| Devolver todas as opções de escolha. | `test_hx_api_chamado_vivo.py:81` |
| Devolver todas as opções de data e hora. | `test_hx_api_chamado_vivo.py:96` |
| Considerar código vazio somente quando nulo ou `""`. | `test_api_mensageria_pend_cadastro.py:94` |

Na fixture das 200 respostas de hora, a leitura do código indica redução de 400 para 200 chamadas ao delta. Os controles adicionais verificam a preservação dos detalhes legados. Medição executada [nao verificado]. `app/api/tests/test_api_mensageria_validar.py:102-117`.

### Teto

Contagem pelo `git diff --numstat HEAD`.

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/chamados/services/validacao.py` | 11 |
| `app/api/views_mensageria.py` | 10 |
| `app/api/views.py` | 7 |
| **Produto** | **28/28** |
| `app/chamados/tests/test_fila_validar_lote.py` | 7 |
| `app/api/tests/test_api_mensageria_validar.py` | 19 |
| `app/api/tests/test_hx_api_chamado_vivo.py` | 26 |
| `app/api/tests/test_api_mensageria_pend_cadastro.py` | 10 |
| **Testes** | **62/62** | [nao verificado]

### AVISO AO RONALD

O caso de origem está contemplado pelo teste das 201 perguntas, exigindo as mesmas 200 referências e o mesmo rótulo da Central. `app/chamados/tests/test_fila_validar_lote.py:464-503`.

Pelos dados fornecidos, AP20 apresentou zero diferenças em 267 e 279 comparações. AP28 apresentou zero diferenças em dois casos. Fonte informada no dossiê, `x_2_lista_3112.md:35,38`; conferência independente [nao verificado].

Uma atualização do dossiê já consta nesta BASE. O passivo de recálculo da pirâmide está vazio. `app/core/juizes.py:2125`.

A integração das ferramentas do robô permanece a cargo da sessão. `mensageria/nucleo/ferramentas.py:176,1526`.

**PERGUNTAS DE LEI: 0**

## 02/01 02:32 · sessao 55df6c6d7c73 · PORTA-SEM-LOGIN · censo · origem=Code

RESUMO: achado relatado | 2 sem exigência, 2 que redesenham na recusa [nao verificado] | proximo: correção e testes de autorização | onde: app/ferias/views.py:415,467 [nao verificado]

O anexo aponta uma falha de controle de acesso em duas views. A confirmação pelo código permanece pendente. [nao verificado]

A correção deve garantir autenticação, preservar as regras de autorização existentes e devolver uma recusa sem dados pessoais.

Os testes devem verificar: [nao verificado]

- Recusa de usuário anônimo.
- Recusa sem dados pessoais para usuário sem direito.
- Preservação do acesso autorizado.

O censo integral, as contagens e a estimativa de linhas permanecem [nao verificado].

PERGUNTAS DE LEI: 0

## 02/01 02:30 · sessao 5276f401d66f · PORTA-SEM-LOGIN · censo · origem=Code

RESUMO: suspeita de exposição de dados na recusa [nao verificado] | proximo: revisar controles de acesso no código | onde: app/ferias/views.py:415,467

O laudo fornecido aponta três funções para revisão.

- `corrigir_concluida_admin` — app/ferias/views.py:415.
- `editar_datas_admin` — app/ferias/views.py:467.
- `cancelar_agendamento_admin` — app/ferias/views.py:378.

O conserto proposto é exigir autenticação e aplicar a autorização existente antes de carregar dados pessoais, mantendo a resposta de recusa sem informações do colaborador.

O censo completo, os quantitativos e a confirmação dos testes permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: [nao verificado]

## 02/01 02:30 · sessao 905d8ba4c36f · REGISTRO-DE-RECUSA-SEM-CPF · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutante e suíte | onde: app/core/recusa_critica.py:86

Alterações entregues na cópia.

- **V-1 e V-2:** expressão única com separadores opcionais e comentário atualizado. `app/core/recusa_critica.py:85-86`.
- **V-3:** onze dígitos isolados continuam mascarados. `app/core/recusa_critica.py:86`.
- **V-4:** formatos novos e identificadores intactos incluídos na tabela. `app/core/tests/test_contrato_recusa_critica.py:270-277`.

**RED e mutante:** restaurar a expressão da BASE na linha 86. Os dois subcasos novos deverão falhar na comparação integral do registro, pela exposição dos CPFs. `app/core/tests/test_contrato_recusa_critica.py:275-284`. Execução [nao verificado].

**Teto conferido por numstat:**

- Produto: **2/2**.
- Testes: **4/8**. [nao verificado]

Diff restrito aos dois arquivos autorizados. `git diff --check HEAD` passou. [nao verificado]

## 02/01 02:28 · sessao 0ad258795812 · REGISTRO-DE-RECUSA-SEM-CPF · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a máscara e o 403 de chamados | onde: app/core/recusa_critica.py:86

A cópia contém a máscara do x_3. A conferência independente do HEAD ficou [nao verificado], pois a cópia não possui metadados Git.

### Decisões

- C-1 — Cumprida. O usuário fornece somente PK ou `-`. `app/core/recusa_critica.py:78`
- C-2 — Parcial. A máscara é única e cobre a linha inteira, mas tem lacunas e pode destruir identificadores. `app/core/recusa_critica.py:80-87`
- C-3 — Cumprida. Conta antiga e nova agrupadas pelo PK. `app/core/recusa_critica.py:125-127`
- C-4 — Descumprida. O `colab` cru admite formatos que escapam da máscara. `app/chamados/views.py:111`
- C-5 — Cumprida. Nome comum preservado e mensagem da tela independente da máscara. `app/core/respostas.py:200-206`
- C-6 — Cumprida. Campos, ordem e leitura histórica preservados. `app/core/recusa_critica.py:46-49,80-95`

### Escritores e bloqueios

- **B1. Chamados.** O 403 registra o valor antes da validação. CPF com espaços ou somente traço permanece reconhecível no registro. `app/chamados/views.py:109-114`
- **B2. Envelopes.** Ambos recebem motivo textual. Resolver dia reproduz data inválida recebida, e admissão reproduz CEP inválido. Esses caminhos também deixam passar CPF nos formatos acima. `app/core/respostas.py:165,200` `app/ponto/views.py:3633` `app/colaboradores/views.py:1415-1419` `app/core/identifiers.py:113`
- A admissão normaliza o CPF repetido para onze dígitos, cobertos pela máscara. Exceções podem trazer outros formatos. `app/colaboradores/views.py:1382,1439,1494`
- Gaveta do posto registra lista de PKs, nome e posto. Texto dos nomes também passa pela máscara. `app/colaboradores/views.py:787-795`
- Exportação registra ator por PK, data, empresa, competência, UUID e motivo textual. CPF em exceção fica sujeito à mesma lacuna. `app/folha/porta_export.py:1089-1101,1114`
- Nos envelopes, `colab` normalmente é PK, `dia` é data, `tipo` é classificação e `objeto` vem dos argumentos da rota. `porta` vem do nome da rota, com caminho como alternativa. `app/core/respostas.py:163-166,198-201` `app/core/recusa_critica.py:58-67` `app/ponto/views.py:3656`

### Máscara, conferência mental

- Com pontos e traço, corrido isolado, ao fim da frase, entre parênteses, na URL, em `objeto`, junto a `_` e seguido de dois-pontos sem número adjacente, mascara. `app/core/recusa_critica.py:86`
- Com espaços, somente traço ou corrido junto a letras, pode escapar. `app/core/recusa_critica.py:54-55,86`
- Datas, horas, UUID, referências curtas de chamados e identificadores numéricos ligados por traços são preservados. `app/core/recusa_critica.py:86` `app/core/tests/test_contrato_recusa_critica.py:270-281`
- **B3.** Uma lista de PKs perde qualquer elemento de onze dígitos isolado por vírgulas. O cadastro admite PKs `BigAutoField`. Isso contraria a preservação das listas em C-2. Ocorrência real [nao verificado]. `app/colaboradores/migrations/0001_initial.py:68` `app/colaboradores/views.py:794` `app/core/recusa_critica.py:86`

### Leitores

- ESTADO, `linha`, `linha_porta_export`, `resolver_dia_recusado` e a porta do robô aceitam o novo agrupamento. Nenhuma dependência do sufixo encontrada nesses consumidores. `bin/recusa_estado.py:45,52-54,68-77` `app/core/recusa_critica.py:130-142` `app/api/views_mensageria.py:1886-1889`
- O robô repassa o dicionário. A busca em `bin/` e `mensageria/` encontrou o gerador do ESTADO como consumidor adicional. `mensageria/nucleo/ferramentas.py:1907-1920` `bin/gerar_estado.py:245-256`

### Testes e entrega [nao verificado]

- Login e admissão repetida ficam vermelhos na BASE pelo motivo correto. O CPF fictício de zeros é expressamente aceito pelo validador. `app/core/tests/test_contrato_recusa_critica.py:250-264` `app/colaboradores/models.py:9-23`
- Os dois subcasos da máscara ficam vermelhos na BASE. A ausência de conta já funcionava e sua conferência protege contra regressão. Faltam os formatos que escapam. `app/core/tests/test_contrato_recusa_critica.py:269-281`
- Agrupamento histórico fica vermelho na BASE, tanto na API quanto no selo do ESTADO. `app/core/tests/test_contrato_recusa_critica.py:293-307` `bin/tests/test_recusa_estado.sh:108-116,228-233`
- As cinco expectativas externas mantêm suas demais conferências. `app/colaboradores/tests/test_gaveta_do_posto.py:278-280` `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1558-1559` `app/ponto/tests/test_aviso_abono_portas_f2.py:162-164` `app/folha/tests/test_porta_sem_beco.py:117-120` `app/folha/tests/test_he_retem_so_o_colab.py:327-330`
- Pelo patch fornecido, produto **7/15** e testes **50/50**. Numstat independente, suíte e mutantes executados [nao verificado]. [nao verificado]

### Fila

1. Telefone de onze dígitos e referências numéricas longas podem ser mascarados indevidamente. `app/core/recusa_critica.py:86`
2. `REGEN-EM-EXPORTADA` grava o username do autor no mesmo arquivo. `app/ponto/portas/regen_exportada.py:332-334` `app/config/settings/saas.py:181`
3. Registro de ausência grava tipo recebido antes da validação, podendo conter CPF. `app/api/views.py:1742,1801-1804` `app/ponto/views.py:2691,2718-2723`
4. A afirmação de que toda ação recusada gera registro é excessiva. Regularização ainda tem 403 direto. `app/colaboradores/views.py:3324-3325`
5. Dois trechos literais dos mutantes descritos no x_4 correspondem à máscara anterior. `app/core/recusa_critica.py:86`

**Mensagem do commit:** verdadeira quanto ao agrupamento, à origem única, à preservação das telas, às regras de negócio e às linhas antigas. Falsa quanto à cobertura de qualquer CPF e à universalidade do registro. O caso de origem tem testemunha adequada no código, mas sua execução e a situação da produção após a cura estão [nao verificado]. `app/core/recusa_critica.py:78-88,98-139` `app/core/respostas.py:165-206` `app/core/tests/test_contrato_recusa_critica.py:250-264`

## 02/01 02:28 · sessao 193ed5583e58 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e mutantes | onde: app/folha/pdf_export.py:122

Diff entregue na cópia, com os cinco lugares tratados.

## Decisões

| Decisão | Implementação |
|---|---|
| F-1 | Uma consulta de adesão por recorte. `app/ponto/services/faltas_de_hoje.py:35`, `app/ponto/services/deslogados.py:156` |
| F-2 | Batida viva antiga comprova adesão. Retratada fica fora. `app/ponto/services/adesao.py:42` |
| F-3 | Extra declarada consultada diretamente ao `TipoEscala`. `app/ponto/management/commands/gerar_celulas.py:128` |
| F-4 | Conversão equivalente nos sete ciclos, com a condição de inclusão da chave preservada. `app/escala/models.py:392`, `app/ponto/management/commands/gerar_celulas.py:129` |
| F-5 | Catálogo julgado em conjunto, com aviso de ambiguidade e tratamento das descrições iguais. `app/folha/pdf_export.py:89`, `app/folha/rubricas.py:11` |
| F-6 | Prioridade da empresa, zeros, tipo e valores preservados. FK antiga também recebe o aviso. `app/folha/pdf_export.py:99`, `app/folha/pdf_export.py:121` |
| F-7 | Consulta e seleção do escritor de rubricas preservadas. `app/folha/rubricas.py:12`, `app/folha/rubricas.py:25` |
| F-8 | Juízes novos, migrations e alterações no motor: zero. `git diff --numstat HEAD` |

## Teto

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 25 | 25 |
| Testes | 60 | 60 | [nao verificado]

Contagem conferida por `git diff --numstat HEAD`. Os 12 arquivos compilam em memória e `git diff --check` passou. Execução da suíte [nao verificado]. [nao verificado]

## REDs para certificação

| RED | Motivo previsto da falha na BASE | Teste | [nao verificado]
|---|---|---|
| R1 | Zero chamadas ao juiz de adesão | `app/ponto/tests/test_faltas_de_hoje_adesao.py:39` |
| R2 | Zero chamadas ao juiz de adesão | `app/ponto/tests/test_lista_viva_dos_deslogados.py:131` |
| R3 | Zero chamadas ao juiz da extra declarada | `app/ponto/tests/test_o146_extra_declarada_da_escala.py:403` |
| R4 | Descrição escolhida em lugar do aviso | `app/folha/tests/test_pdf_export_conservacao.py:259` |
| R5 | Aviso ausente na prévia | `app/folha/tests/test_rescisao_gaveta_txt.py:96` |

Os cinco REDs têm funções de até 21 linhas. Execução e confirmação dos motivos [nao verificado].

## Dez defeitos a plantar

| # | Trecho atual → troca | Teste | [nao verificado]
|---|---|---|
| 1 | `if c.pk not in adesao:` → `if not _B.objects.filter(colaborador=c, retratada_em__isnull=True).exists():`, restaurando o import de `Batida as _B` e retirando a chamada coletiva | R1 |
| 2 | `if cid not in adesao:` → `if not Batida.objects.filter(colaborador=c, retratada_em__isnull=True).exists():`, retirando a chamada coletiva | R2 |
| 3 | `Batida.objects.filter(retratada_em__isnull=True)` → `Batida.objects.all()` | R1 e R2 |
| 4 | `_ex_a, _ex_d = te.extra_declarada_do_dia(data)` → leitura direta dos dois campos `he_extra_antes_min` e `he_extra_depois_min` | R3 |
| 5 | `te.extra_declarada_do_dia(data)` → `ec.extra_declarada_do_dia(data)` | R3 |
| 6 | `_ex_a, _ex_d = te.extra_declarada_do_dia(data)` → `_ex_d, _ex_a = te.extra_declarada_do_dia(data)` | R3 |
| 7 | `if trabalha is True and (_ex_a or _ex_d):` → `if trabalha is True:` | R3 |
| 8 | `if len(descrs) != 1:` → `if not descrs:` | R4 e R5 |
| 9 | `descrs = set(...)` → `descrs = list(...)`, mantendo o argumento literal | R4 |
| 10 | `bruto = int(val)` → `bruto = int(val) + 1` | R4 e R5 |

Mutantes descritos, execução [nao verificado].

## Pendências de certificação

- A lista de passivos da pirâmide já está vazia nesta base. `app/core/juizes.py:2125`
- Igualdade integral do DNA na sombra, folha nas competências abertas e impacto em produção [nao verificado].

**LEI-AKITA:** origem=AP28, H15, NK25; testemunha=`ids_com_adesao`, `TipoEscala.extra_declarada_do_dia`, `_catalogo_inequivoco`; RED=R1–R5 acima; quem-mais-le=pauta da supervisão, célula nova, PDF de validação e prévia da rescisão; juizes novos=0; padrao=Single Source of Truth.

**Perguntas de lei: 0.**

## 02/01 02:21 · sessao f60bc6affa16 · PILULA-UMA-MEDIDA · sonda · origem=Code

TRIAGEM: segue com x_4 | elimina o foco residual dentro do teto | onde: app/templates/core/_drawer_generico.html:137

**Ponto 1 — Segundo Esc**

1. Sim. Esc dispara o fechamento mesmo com a gaveta fechada. A origem do posto permanece guardada e recebe novamente o foco. É regressão do caminho descrito na volta, comparado com x_2. A base Git [nao verificado]. `_drawer_generico.html:103-145`.
2. Mesma classe, sim. Em x_2 o foco não voltava quando devia. Em x_1 volta quando não deve. `_drawer_generico.html:113-137`.
3. O x_4 cura pelo código. Limpa a origem depois da primeira devolução e o teste passa a cobrar o segundo Esc. `_drawer_generico.html:137`, `test_smoke_gaveta_do_posto.py:54-55`. [nao verificado]

   - Ficha e ausência continuam devolvendo pelo `painel.origemFoco`. `_drawer_generico.html:113,136-137`.
   - Histórico usa sua própria origem. `_supervisores_script.html:721-726`.
   - A abertura de dentro da gaveta conserva a origem externa até fechar. `_drawer_generico.html:18-20,47`.
   - Pôr e Tirar podem substituir o painel, mas a origem fica na gaveta externa até fechar. `_gaveta_posto_script.html:147-151,161-162,195-197`.
   - O vigia continua refocando o botão substituído quando a gaveta está fechada e a origem foi limpa. `_drawer_generico.html:114-134`.
   - Nenhum outro leitor de `origemFoco` encontrado. A lightbox usa uma propriedade própria. `_drawer_generico.html:97-101`.

4. Pelos quatro trechos do x_4 fornecido, o conserto substitui linhas dentro do teto existente. Cabe como redução da peça, sem terceiro construtor. `CLAUDE.md:231-235,277-281`.

**Ponto 2 — GPS**

5. Pela medida fornecida, dos 236 postos, os 219 com latitude continuam indicando GPS. Nenhum perde informação. Exatamente zero casos com coordenada zero ou longitude faltante entre os que têm latitude. `_postos_tabela.html:24-29`, `painel_posto.html:119-131`.
   - Latitude sozinha não sustenta indicação de geolocalização completa. A distância exige ambas. `geofence.py:49-59`.
   - Longitude zero é admitida pelo modelo. O caso possível fica na fila, com zero ocorrência medida. `models.py:265-266`.

**DECIDIDO PELA LEI** `CLAUDE.md:166-171,231-235,251-253,277-281` e pelo teto do x_3 — SEGUE com x_4, por redução ao que cabe, preservando o bloqueio de regressões | contestável.

Execução no navegador, RED, suíte e conferência do teto pelo Git [nao verificado]. [nao verificado]

## 02/01 02:20 · sessao 2360351150d2 · REGISTRO-DE-RECUSA-SEM-CPF · construtor · origem=Code

RESUMO: verde | proximo: certificar RED e mutantes pelo Code | onde: app/core/recusa_critica.py:78

Diff entregue na cópia, dentro do teto.

## Decisões aplicadas [nao verificado]

| Decisão | Implementação |
|---|---|
| C-1 | Somente PK da conta ou `-`. `app/core/recusa_critica.py:78` |
| C-2 | Máscara única sobre a linha inteira, com proteção dos identificadores estruturados. `app/core/recusa_critica.py:85-88` |
| C-3 | `7:x` e `7` agrupados sob `7`. `app/core/recusa_critica.py:125-127` |
| C-4 | O `colab` cru de chamados passa pela máscara existente. `app/chamados/views.py:111` |
| C-5 | Preservação do nome e do texto da tela conferida pelos testes adicionados. `app/core/tests/test_contrato_recusa_critica.py:258,270` |
| C-6 | Campos, ordem e leitura histórica preservados. `app/core/recusa_critica.py:80-94` |

## Teto

Contagem por `git diff --numstat HEAD`.

- **Produto: 7/15 linhas.** Registrador e documentação da API.
- **Testes: 50/50 linhas.** Contrato central (39), selo do ESTADO (6) e cinco expectativas ajustadas (5). [nao verificado]

## RED esperado

- Login CPF e admissão repetida expõem o número na base. `app/core/tests/test_contrato_recusa_critica.py:250`
- CPF corrido e pontuado aparecem integralmente na base, inclusive em `colab`. `app/core/tests/test_contrato_recusa_critica.py:269`
- O agrupamento histórico separa a mesma conta na base. `app/core/tests/test_contrato_recusa_critica.py:287`

## Cinco defeitos a plantar

| Trecho literal | Troca | Teste que deve pegar | [nao verificado]
|---|---|---|
| `usuario = u.pk if getattr(u, 'pk', None) else '-'` | Restaurar `pk:username` da base | `test_login_cpf_e_admissao_de_cpf_repetido`, linha 250 |
| `\|(?<![^\W_])(?<![.:-])\d{11}(?![^\W_]\|[.:-])` | Remover a alternativa de CPF corrido | `test_mascara_linha_inteira_sem_conta_preservando_identificadores`, linha 269 |
| `\d{3}\.\d{3}\.\d{3}-\d{2}\|` | Remover a alternativa de CPF pontuado | Mesmo teste, subcaso pontuado, linha 274 | [nao verificado]
| `(?<![^\W_])(?<![.:-])\d{11}(?![^\W_]\|[.:-])` | Substituir por `\d{11}` | Mesmo teste, preservação dos identificadores, linha 270 | [nao verificado]
| `usuario = d['usuario'].split(':', 1)[0]` | `usuario = d['usuario']` | `test_ponte_le_o_MESMO_contador_com_rotulo_de_admin`, linha 287 |

Mutantes em `app/core/recusa_critica.py:78,86,125`. Testemunhas em `app/core/tests/test_contrato_recusa_critica.py`.

**Verificação realizada:** sintaxe dos oito arquivos Python, sintaxe do selo shell e `git diff --check`, sem erros.

Suíte, RED efetivo, morte dos mutantes e produção [nao verificado]. Certificação pendente pelo Code e pelo opus verificador. [nao verificado]

## 02/01 02:19 · sessao 50548f0f6bf2 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: decidir cobertura do alerta na competência aberta | onde: app/core/views_config.py:382

**BLOQUEIO — NX31: alerta de empate perdido na competência aberta.**

- Em 02/01/2027, com corte no dia 21, a competência de janeiro abrange 21/12 a 20/01. Uma CCT vencida em 31/12 pode ter empatado com outra durante essa competência. `app/ponto/janelas.py:22`
- Antes havia alerta. Agora ele desaparece, embora o motor continue aplicando o piso legal nos dias empatados de dezembro. `app/core/services/aplicacao_convencao.py:63`, `app/ponto/calculador/cadastro.py:51`
- O inverso também ocorre: uma segunda CCT começando em 03/01 pode produzir empate no fechamento de 20/01, ainda sem alerta em 02/01. `app/folha/export.py:431`, `app/core/regua_cct.py:297`
- Empates vigentes hoje continuam acusados. O filtro de hoje cumpre literalmente o aval, mas retira um aviso existente sobre conflitos que alcançam competências ainda abertas. `app/core/views_config.py:382`
- Ocorrência e impacto em produção [nao verificado].

**Decisões**

- M-1 — Cumprida. Mesmas recusas, mesma ordem e cancelamento repetido sem novo carimbo ou trilha. `app/pautas/services.py:321-343`
- M-2 — Cumprida. Teto estático compartilhado com a mesma expressão anterior. `app/escala/models.py:1236-1246`, `app/escala/services/fase_na_tela.py:28`
- M-3 — Cumprida. Predicado único, referência de hoje entregue pela view. `app/core/regua_cct.py:252`, `app/core/views_config.py:382`
- M-4 — Cumprida. Seleção e consultas preservadas. `app/core/regua_cct.py:277-298`
- M-5 — Cumprida para hoje. Datas ausentes, vencidas e futuras excluídas, extremos inclusivos e ambos os selos preservados. `app/core/regua_cct.py:253`, `app/templates/core/config/aplicacoes.html:84`
- M-6 — Cumprida. Relógio fixado dentro da vigência, conferências preservadas. `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:46`, `app/core/tests/test_o223_porta_humana_da_aplicacao.py:141`
- M-7 — Cumprida pelo patch fornecido. Passivo de recálculo vazio. `app/core/juizes.py:2125`

**Pauta — antes e depois**

| Pessoa e estado | Botão | Porta |
|---|---|---|
| Autor, aberta | Sim → sim | 204 → 204 |
| Autor, feita | Não → não | 403 → 403 |
| Autor, cancelada | Não → não | 204 → 204 |
| Não autor, qualquer estado | Não → não | 403 → 403 |

Prova: autoria filtrada antes da montagem da resposta, canceladas excluídas de ambos os blocos e exceção convertida em recusa de permissão. `app/pautas/services.py:35,321,337,368,372`, `app/pautas/views.py:63,123`, `app/pautas/models.py:64`, `app/templates/core/_copiloto.html:433`

**Início do turno e convenção**

- Sugestão e cadastro preservam datas, paridade, tratamento de ausência e mensagem de recusa. `app/escala/services/fase_na_tela.py:28-34`, `app/escala/models.py:1232-1246`
- Sem ciclo de importação identificado na leitura estática, nem consumidor do teto antigo identificado na busca. `app/escala/models.py:1-7`, `app/colaboradores/views_fase.py:43-46`. Importação em execução [nao verificado].
- Régua mantém a recusa de referência `None`, `datetime` e demais tipos inválidos. CCT sem datas continua descartada. Motor e exportação continuam lendo a mesma régua. `app/core/regua_cct.py:253,384,437`, `app/ponto/calculador/cadastro.py:51`, `app/folha/export.py:441`
- `listar()` já carrega sindicato, empresa e praça por `select_related`. Sem consulta adicional por linha. `app/core/services/aplicacao_convencao.py:38-43`

**Testes novos — leitura do RED** [nao verificado]

- Pauta: na BASE a oferta ignora a recusa simulada. `app/pautas/tests/test_selo_p2b_render.py:65-71`
- Âncora: na BASE ambos os subtestes ignoram o teto simulado. `app/escala/tests/test_ancora_no_futuro.py:31-37`
- Vigência: na BASE falha pelo falso empate da vencida. `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76-92`
- Predicado comum: na BASE aparece o alerta indevido. `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:94-99`
- Os três testes antigos mantêm suas asserções pelo patch fornecido. `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:120,133`, `app/core/tests/test_o223_porta_humana_da_aplicacao.py:142`
- Execução dos REDs e mutantes [nao verificado].

**Mensagem e teto**

- Mensagem verdadeira pela leitura do patch, inclusive o caso de origem e a preservação dos escritores. Ressalva sobre o alcance temporal do aviso descrita no bloqueio. `app/core/views_config.py:382`, `app/pautas/services.py:335-343`
- Teto pelo patch fornecido: produto **30/30**, testes **50/50**. Numstat independente e HEAD [nao verificado]. A cópia não contém `.git`. [nao verificado]
- Fila 1 — encerramento documental de EMPATES-SEM-VIGENCIA ainda pendente, conforme encaminhamento de x_4. `app/docs/BACKLOG.md:1830`

## 02/01 02:16 · sessao 5707b1af99ba · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir a devolução do foco e o GPS com longitude zero | onde: app/templates/core/_drawer_generico.html:113

**Bloqueios**

1. **F-1 ainda falha.** Abra e feche um posto sem alterar a equipe, vá à busca e pressione Esc. A gaveta já fechada devolve novamente o foco ao botão original, porque `gaveta.origemFoco` continua guardado. Isso interrompe quem estava na busca. `app/templates/core/_drawer_generico.html:103-145`.
2. **T3 retira informação antes visível.** Um posto com latitude diferente de zero e longitude igual a zero perde a indicação de GPS na lista. O modelo aceita zero e o cálculo de distância distingue zero de `None`. O trecho anterior consta no x_5. `app/templates/colaboradores/partials/_postos_tabela.html:24-25`, `app/colaboradores/models.py:265-266`, `app/ponto/services/geofence.py:49-59`. Ocorrência em produção [nao verificado].

**Foco e rolagem**

- F-1: a busca pelo mesmo posto após redesenho está implementada nas duas telas. O observador recupera o foco após uma substituição do botão. `app/templates/core/_drawer_generico.html:114-134`.
- O observador desliga após essa substituição ou quando alguém muda o foco ou clica enquanto o botão está conectado. Uma segunda substituição posterior fica sem essa proteção. `app/templates/core/_drawer_generico.html:121-134`.
- Duas aberturas normais consecutivas têm desligamento pela entrada do foco no painel seguinte. Outros caminhos simultâneos [nao verificado]. `app/templates/core/_drawer_generico.html:45-48,126-134`.
- F-2: o CSS limita os avisos a 40% da altura da janela e permite rolagem própria. O painel ocupa o espaço restante. O teste cobra os 30 avisos e metade da gaveta. `app/static/css/hasner-ponto.css:455-456,482-484`, `app/core/tests/test_smoke_gaveta_do_posto.py:63-65`. Medida efetiva no navegador [nao verificado].
- Celular: a rolagem externa foi preservada e há teste do acesso ao fim de Dados. `app/static/css/hasner-ponto.css:490-494`, `app/core/tests/test_smoke_gaveta_do_posto.py:73-75`. Resultado visual [nao verificado].

**Contratos e outras gavetas**

- Ficha e ausência conservam `painel.origemFoco`. Histórico conserva seu tratamento próprio. `app/templates/core/_drawer_generico.html:113,136-137`, `app/templates/core/partials/_supervisores_script.html:721-726`.
- Pôr mantém `colab_id` e `posto_de_<id>`; Tirar mantém `colab_id`; Trocar mantém `supervisor` e `visto`. `app/templates/colaboradores/partials/_gaveta_posto_script.html:113-115,161-162,197-230,319`.
- Desativar e Reativar mantêm o POST e a confirmação. Editar ganha o contexto de retorno autorizado em T4. `app/templates/colaboradores/partials/painel_posto.html:32,135-144`, `app/templates/colaboradores/posto_form.html:17`.
- Os direitos e escritores conferem com os patches fornecidos. `app/colaboradores/views.py:730-733,799-884,1063-1095`.

**Mensagens dos commits** [nao verificado]

- Forma: moldura, título, foco inicial, Editar no alto e tabelas da casa conferem. A afirmação sobre devolução do foco fica ressalvada pelo bloqueio 1. `app/templates/core/_drawer_generico.html:16-48`, `app/templates/colaboradores/partials/painel_posto.html:14-35,57,108-144`.
- Defeitos: T1 confere quando o vínculo é aplicável; T2 remove as setas nos extremos; T3 tem o bloqueio 2; T4 preserva o endereço de retorno; T5 mostra a recusa antes da releitura. `app/colaboradores/services/vinculo.py:1243-1284`, `app/colaboradores/services/gaveta_posto.py:63-79`, `app/colaboradores/views.py:927,1071,1083`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:184-192`.
- Contagem manual dos patches x_4 e x_5 — forma **90/90 produto, 110/110 testes**; defeitos **20/20 produto, 30/30 testes**. Acumulado **109/110 produto, 140/140 testes**. Conferência por `git diff --numstat` [nao verificado]. [nao verificado]

**Testes** [nao verificado]

- Pelos patches fornecidos, as conferências anteriores foram preservadas, com as adaptações autorizadas de Editar, moldura e setas. `app/colaboradores/tests/test_gaveta_da_ficha.py:82-84`, `app/colaboradores/tests/test_gaveta_do_posto.py:183-196,517-522`.
- A cópia não contém metadados Git. Os comandos `git show HEAD~2` e `git diff --numstat` falharam. Comparação integral com o histórico [nao verificado].

**Fila**

1. T6 — resposta velha da semana. `app/templates/colaboradores/partials/_gaveta_posto_script.html:39-49`.
2. B1 — abertura oferecida sem ambas as permissões. `app/templates/colaboradores/partials/_postos_tabela.html:14`, `app/colaboradores/views.py:720-723`.
3. B2 — Pôr admite destino inativo. `app/colaboradores/views.py:809-845`.
4. Observador permanece vivo indefinidamente se o usuário ficar parado e a lista não mudar. Observa todas as alterações de filhos do `body`. `app/templates/core/_drawer_generico.html:121-134`.
5. Separar as provas da moldura. A matriz usa `subTest`, mas uma falha em Modelo impede Celular e Leitor; uma falha geométrica também impede a prova de foco na mesma cena. `app/core/tests/test_smoke_gaveta_do_posto.py:51-71,124-135`.

Execução do navegador, RED, mutantes, suíte e dados de produção [nao verificado]. [nao verificado]

## 02/01 02:14 · sessao 7f76f425013d · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED na BASE, oito mutantes, guarda, suite e opus final | onde: app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76

**As três curas estão construídas na cópia**, dentro do teto. HEAD confirmado em `892a77c845a8ad0607a58b50505de76b246caa5e`.

## Decisões entregues

| Decisão | Entrega |
|---|---|
| M-1 | Recusa compartilhada, ordem das mensagens e idempotência preservadas. `app/pautas/services.py:321`, `app/pautas/views.py:58` |
| M-2 | Marcação e recusa consultam o mesmo teto estático. `app/escala/models.py:1236`, `app/escala/services/fase_na_tela.py:28` |
| M-3 | Régua e contador consultam `cct_vigente`, com a data entregue pela view. `app/core/regua_cct.py:252`, `app/core/services/aplicacao_convencao.py:63`, `app/core/views_config.py:382` |
| M-4 | Predicado de vigência preservado por extração, sem consulta adicional. `app/core/regua_cct.py:253`, `:285` |
| M-5 | Vigência incompleta, vencida e futura excluídas do empate, com extremos inclusivos. `app/core/regua_cct.py:253` |
| M-6 | Os três testes existentes usam relógio fixado em 02/01/2027. `app/core/tests/test_o223_porta_humana_da_aplicacao.py:141`, `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:46` |
| M-7 | Zero juízes registrados, migrations ou alterações no motor, conforme inventário do diff. |

## RED-CERTO

Quatro testes escritos antes da cura. Motivos esperados do vermelho na BASE. [nao verificado]

| Teste | Falha esperada | [nao verificado]
|---|---|
| `app/pautas/tests/test_selo_p2b_render.py:65` | A oferta ignora a recusa simulada. |
| `app/escala/tests/test_ancora_no_futuro.py:31` | Marcação e recusa ignoram o teto simulado. |
| `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76` | A convenção vencida produz falso empate. |
| `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:95` | A tela acusa empate apesar do predicado simulado. |

Execução dos REDs e da suíte [nao verificado]. [nao verificado]

## Oito defeitos a plantar

Cada troca deve ser aplicada isoladamente. [nao verificado]

| Nº | Local | Trecho literal → mutante | Teste que deve pegar | [nao verificado]
|---|---|---|---|
| 1 | `app/pautas/views.py:58` | `not sv.recusa_cancelamento(p, user)` → `not p.feito_em` | `test_selo_p2b_render.py:65` |
| 2 | `app/pautas/services.py:335` | `if recusa := recusa_cancelamento(pauta, user):` → `if recusa := '':` | `test_selo_p2b_render.py:65` |
| 3 | `app/escala/services/fase_na_tela.py:28` | `EscalaColaborador.teto_da_ancora(hoje, data_inicio)` → `max(hoje, data_inicio) if data_inicio else hoje` | `test_ancora_no_futuro.py:31`, marcação |
| 4 | `app/escala/models.py:1236` | Mesma troca do nº 3 | `test_ancora_no_futuro.py:31`, recusa |
| 5 | `app/core/services/aplicacao_convencao.py:63` | `if not linha.ativo or not regua_cct.cct_vigente(linha.sindicato, hoje):` → `if not linha.ativo:` | `test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76` |
| 6 | `app/core/regua_cct.py:254` | `sindicato.cct_vigencia_inicio <= referencia <= sindicato.cct_vigencia_fim` → `sindicato.cct_vigencia_inicio < referencia < sindicato.cct_vigencia_fim` | `test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76` |
| 7 | `app/core/regua_cct.py:285` | `if not cct_vigente(sd, competencia):` → `if not (sd.cct_vigencia_inicio and sd.cct_vigencia_fim and sd.cct_vigencia_inicio <= competencia <= sd.cct_vigencia_fim):` | `test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:95` |
| 8 | `app/core/views_config.py:382` | `servico.empates(timezone.localdate())` → `servico.empates(timezone.localdate() - datetime.timedelta(days=1))` | `test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:95` |

Mordida efetiva dos mutantes [nao verificado].

## Teto e conferência

Contagem efetiva por `git diff --numstat HEAD`, somente linhas que entram.

| Ficha | Produto | Teste | [nao verificado]
|---|---:|---:|
| PA10 | 9 | 9 |
| NE2 | 8 | 10 |
| NK31 | 13 | 31 |
| **Total** | **30/30** | **50/50** |

- Os 11 arquivos modificados passaram pela leitura AST e `git diff --check`.
- As quatro novas funções de teste têm entre 5 e 17 linhas. [nao verificado]
- A BASE já contém o passivo da pirâmide vazio. `app/core/juizes.py:2125`
- O encerramento documental de EMPATES-SEM-VIGENCIA fica com a sessão, conforme a proibição de editar `app/docs/`.
- Impacto em produção [nao verificado]. O aval fornecido registra zero colaboradores afetados na folha, zero minutos e nenhuma competência (`x_2_aval.txt:3`).

**LEI-AKITA:** origem=app/pautas/views.py:58, app/escala/services/fase_na_tela.py:28, app/core/services/aplicacao_convencao.py:63, testemunha=app/pautas/services.py:328, app/escala/models.py:1208, app/core/regua_cct.py:257, RED=app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76, quem-mais-le=app/ponto/calculador/cadastro.py:51 e app/folha/export.py:441, juizes novos=0, padrao=Single Source of Truth.

Diff entregue sem commit. Certificação pendente da sessão e do opus final. [nao verificado]

## 02/01 02:12 · sessao 053f95b7e571 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: completar T2 na recusa de conta protegida | onde: app/colaboradores/views.py:1498

**Bloqueio**

1. T2 incompleto. Se a conta for protegida entre a abertura e a gravação, a recusa redireciona para Editar sem conservar `contexto_volta`. A proteção continua correta, mas a origem e os dados digitados se perdem, contrariando E-6. `app/colaboradores/views.py:1498`, `app/colaboradores/views.py:1618`, `app/core/credenciais.py:95`.

**Conferência do produto**

- Gravação: conferi contra `HEAD~2`. Nomes de envio, ordem, atributos, opções dos selects, action, enctype e CSRF preservados. A inclusão do envelope é a mudança autorizada. Os formulários laterais continuam fora do principal. `app/templates/colaboradores/editar.html:25-295`.
- Direito: CPF protegido continua readonly. As condições de exibição dos botões e as permissões das rotas permanecem iguais à BASE. `app/templates/colaboradores/editar.html:51,215,230,285`, `app/colaboradores/views.py:1507,1663,1717,1738,1785,1808,1829,1887`.
- T1: data válida retorna preenchida, vazia retorna vazia, ausente recupera a data cadastrada. Data torta fica no atributo HTML, mas o campo `date` não consegue apresentá-la como data válida. `app/templates/colaboradores/editar.html:80,97`.
- As atribuições das datas e a gravação permanecem iguais à BASE. O aviso da foto aparece quando há arquivo no POST que reexibe a tela. `app/colaboradores/views.py:1588-1589,1610-1626`, `app/templates/colaboradores/editar.html:41`.
- T2: na recusa comum, o envelope é repassado. No sucesso, acompanha o redirecionamento. Voltar passa por `destino_volta`, que valida o endereço. Nenhum novo caminho para site externo encontrado. `app/templates/colaboradores/editar.html:14,27`, `app/colaboradores/views.py:1641-1647`, `app/core/respostas.py:51-95,186`.
- T3: botão e Enter passam pela validação do campo obrigatório antes da confirmação. O Sim chama `submit()` diretamente, evitando uma segunda pergunta. `app/templates/colaboradores/editar.html:219-226`, `app/templates/core/_dialogo.html:237-255`.
- T4: a ajuda conserva o texto inteiro e usa `details/summary`, acessível pelo teclado. `app/templates/colaboradores/editar.html:255`.
- T5: nenhuma colisão de ID encontrada na busca dos templates e scripts. O CPF oculto é corretamente pulado. A matrícula permanece desabilitada. Os três campos laterais ganham nomes acessíveis. `app/templates/colaboradores/editar.html:50-56,221,225,244,300-302`.
- CSS: as regras dos quadros e do Desligar estão presas à tela. `badge-info` também muda Configurações, Feriados, Sindicatos e o histórico de vínculos. O aval permite todos os consumidores da marca. `app/static/css/hasner-ponto.css:502-504,599`, `app/templates/core/config/feriados.html:43`, `app/templates/core/config/sindicatos.html:27`, `app/templates/colaboradores/editar.html:191`.
- Aparência: título, quadros, cores, informações e duas colunas preservam o desenho pedido. `app/templates/colaboradores/editar.html:5-295`. Ausência de rolagem horizontal a 1366 e resultado no celular [nao verificado].

**Fila**

1. T1: faltam provas de data vazia, torta, ausente e de ausência do aviso da foto no GET. `app/colaboradores/tests/test_bug109_form_nao_descarta.py:84`.
2. T2: a prova do navegador verifica a pessoa na lista, mas pode passar mesmo perdendo o filtro de Férias. `app/colaboradores/tests/test_editar_no_modelo.py:31,56`.
3. T3: o teste verifica a pergunta e cancela. Pode passar com o envio após confirmar quebrado. Também não exercita Enter no campo de observação. `app/colaboradores/tests/test_editar_no_modelo.py:34-36`.
4. T5: o teste aceita qualquer `aria-label` não vazio e não verifica IDs repetidos na página inteira. `app/colaboradores/tests/test_editar_no_modelo.py:39-41`.
5. A prova visual não mede rolagem horizontal e força a casca app por substituição de `ExtendsNode.get_parent`. A tela real continua declarando `base.html`. `app/colaboradores/tests/test_editar_no_modelo.py:47-50,92-105`, `app/templates/colaboradores/editar.html:1`.
6. A entrega errou a contagem da aparência em cinco linhas de produto. Os tetos continuam respeitados. `app/templates/colaboradores/editar.html:5`, `app/static/css/hasner-ponto.css:502`.

**Commits e tetos** [nao verificado]

| Commit | Produto | Teste | [nao verificado]
|---|---:|---:|
| Aparência | 79/110 | 110/110 |
| Defeitos | 20/20 | 30/30 |

Contagem conferida pelos dois `git diff --numstat`. Mensagens de aparência sustentadas pela leitura do código. A mensagem dos defeitos precisa ressalvar a recusa protegida. O comportamento anterior das datas no navegador [nao verificado]. `app/core/reexibir.py:44`, `app/colaboradores/views.py:1498`.

Os testes de data, foto, envelope, pergunta, ajuda e rótulos contêm verificações que atingem as respectivas alterações. `app/colaboradores/tests/test_bug109_form_nao_descarta.py:84-98`, `app/colaboradores/tests/test_editar_no_modelo.py:34-41`. A execução do RED, dos mutantes e da suíte [nao verificado].

## 02/01 02:12 · sessao e7c1738c9959 · REGISTRO-DE-RECUSA-SEM-CPF · leitura · origem=Code

RESUMO: defeito de produto, CPF gravado na origem | proximo: corrigir escritor e leitor únicos | onde: app/core/recusa_critica.py:77-91

## ENTRADA-DE-OBRA

1. **É obra.** O próprio sistema grava o login em toda recusa, independentemente do cadastro estar correto. `app/core/recusa_critica.py:78`
2. **Impacto.** Dado fornecido de 02/01/2027: 23 de 91 linhas (25,3%) expõem CPF em `usuario`. Pessoas distintas, dias, rotados e demais campos [nao verificado].
3. **Cabe na saída existente.** Corrigir o registrador atual, mantendo os dois envelopes. `app/core/respostas.py:165,200`
4. **Dependência.** Nenhum juiz de negócio precisa mudar. Sobreposição com obra viva [nao verificado]. `app/core/recusa_critica.py:70-139`
5. **Teto proposto.** 60 linhas de produto, 120 de teste, uma fatia e duas voltas. `CLAUDE.md:277-283` [nao verificado]

**Sonda de leitura**, da raiz da aplicação, usando o leitor existente (`app/core/recusa_critica.py:89-105`). Conta candidatos pelo formato, inclusive nos rotados. A confirmação de que cada candidato é CPF [nao verificado].

```bash
python3 -B - <<'PY'
import sys, re
from collections import Counter
sys.path.insert(0, 'app')
from core.recusa_critica import linhas_do_arquivo, ler_linha, PREFIXO

cpf = re.compile(r'(?<!\d)(?:\d{11}|\d{3}\.\d{3}\.\d{3}-\d{2})(?!\d)')
campos = 'porta usuario colab dia objeto tipo motivo'.split()
c = Counter({k: 0 for k in campos})
for linha in linhas_do_arquivo('app/logs'):
    if PREFIXO not in linha:
        continue
    c['recusas'] += 1
    d = ler_linha(linha)
    if not d:
        c['ilegíveis'] += 1
        continue
    achou = [k for k in campos if cpf.search(d[k])]
    c.update(achou)
    c['linhas_com_candidato'] += bool(achou)
print(dict(c))
PY
```

## Decisões de desenho

**A.** Gravar somente `user.pk`, ou `-` quando ausente. Nenhum consumidor encontrado separa ou utiliza especificamente o sufixo do login. O agrupamento usa a chave inteira. `app/core/recusa_critica.py:78,122-123`, `bin/recusa_estado.py:52-54`
- Normalizar também a chave histórica em `contar`: `7:x` e `7` passam a contar juntos. `app/core/recusa_critica.py:122`
- O robô recebe o contador pronto. `mensageria/nucleo/ferramentas.py:1900-1920`

**B.** Uma máscara central, dentro de `registrar`, aplicada aos campos textuais antes da montagem da linha. `app/core/recusa_critica.py:80-85`
- Cobrir CPF corrido e pontuado no motivo, inclusive texto de exceções. `app/colaboradores/views.py:1439,1494`, `app/folha/porta_export.py:1089-1094`
- Em chamados, omitir o `colab` ainda não validado no 403. `app/chamados/views.py:110-115`
- Preservar PKs, listas de PKs, datas, horários e identificadores estruturados, inclusive o UUID da tentativa de exportação. Sanear valores textuais livres da rota. `app/core/recusa_critica.py:58-67`, `app/folha/porta_export.py:1038-1040,1092-1094`
- Onze dígitos sozinhos são ambíguos. Preservar documentos identificados como PIS, RG ou outros por seu contexto de origem. A distinção perfeita em texto livre sem contexto [nao verificado]. `app/colaboradores/models.py:337-338`

**C.** Manter o nome da gaveta. O teste exige expressamente sua presença. `app/colaboradores/tests/test_gaveta_do_posto.py:278-280`
- Há regra de proteção na exportação de dados pessoais. Proibição geral de nome em registro interno [nao verificado]. `CLAUDE.md:159`

**D.** A rotação ocorre por tamanho, 5 MiB, com três arquivos rotados. Prazo em dias [nao verificado]. `app/config/settings/saas.py:160-166`
- O ESTADO recebe o login histórico, mas passa pela raspagem antes do push. `bin/recusa_estado.py:52-54`, `bin/relato.sh:226-262`, `bin/nome_no_texto.py:192`
- A API devolve `por_usuario` diretamente. O robô pode encaminhar esse contexto à Anthropic. Vazamento externo efetivo [nao verificado]. `app/api/views_mensageria.py:1886-1889`, `mensageria/nucleo/copiloto.py:379,660-663`
- Normalizar o leitor desde já e deixar os arquivos antigos expirarem pela rotação. `app/core/recusa_critica.py:122`, `app/config/settings/saas.py:162-165`

**E. Testes e selos encontrados na cópia** [nao verificado]

| Arquivo:linha | Troca |
|---|---|
| `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1558` | PK seguido de espaço |
| `app/ponto/tests/test_aviso_abono_portas_f2.py:162` | Somente PK |
| `app/folha/tests/test_porta_sem_beco.py:117` | Somente PK |
| `app/folha/tests/test_he_retem_so_o_colab.py:327` | Somente PK |
| `app/colaboradores/tests/test_gaveta_do_posto.py:278` | Trocar `:` por espaço |
| `app/core/tests/test_contrato_recusa_critica.py:222` | Igualdade direta do PK |
| `app/core/tests/test_contrato_recusa_critica.py:256-273` | Manter entrada antiga e cobrar agrupamento por PK |
| `bin/tests/test_recusa_estado.sh:100-115,201-210` | Exercitar formatos antigo e novo juntos |
| `bin/tests/test_recusa_estado.sh:147-152,228-232` | Chaves e frase publicada somente com PK |

Preservar o selo estrutural dos envelopes e o hash do medidor. `app/core/tests/test_contrato_recusa_critica.py:121-139`, `bin/tests/test_recusa_estado.sh:73-85`

**F. Mão única.** O diff necessariamente toca testes nas pastas `ponto` e `folha`. `bin/mao_unica.py:25-29,233-244`

## Brief do construtor

- **ARQUIVOS:** `app/core/recusa_critica.py:70-123`, `app/chamados/views.py:111`, `app/api/views_mensageria.py:1875` e testes acima.
- **leitores:** `app/core/recusa_critica.py:89-139`, `bin/recusa_estado.py:44-77`, `app/api/views_mensageria.py:1886`, `mensageria/nucleo/ferramentas.py:1907`.
- **escritores:** `app/core/recusa_critica.py:85`, `app/core/respostas.py:165,200`, `app/chamados/views.py:111`, `app/colaboradores/views.py:794`, `app/folha/porta_export.py:1091`.
- **decisoes:** escritor único, saneamento central por campo e agrupamento histórico por PK. Zero juiz novo. `app/core/recusa_critica.py:9-23,70-123`
- **RED:** CPF nos formatos corrido e pontuado, admissão duplicada, POST cru negado, PK antigo e novo no mesmo dia, preservação de documentos e UUID, usuário ausente. `app/core/tests/test_contrato_recusa_critica.py:203-273`, `app/chamados/tests/test_ui2_abrir_para_colaborador.py:102`
- **Defeitos a plantar:** restaurar login, retirar máscara de um campo, mascarar documento estruturado, publicar sufixo histórico, separar a mesma conta em dois grupos. `app/core/recusa_critica.py:78-85,122`
- **Teto:** 60 linhas de produto, 120 de teste, duas voltas. `CLAUDE.md:277-283` [nao verificado]

A cópia ainda contém o escritor anterior ao x_2, e a regularização negada ainda retorna 403 direto. `app/core/recusa_critica.py:78`, `app/colaboradores/views.py:3324-3325`. Execução dos testes e produção após a cura [nao verificado].

## 02/01 02:09 · sessao 128f87166579 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: garantir recusa sem escrita na resposta HTMX | onde: app/ferias/views.py:871

### 1. L-3 — exclusão

- Nos quatro estados oficiais, a decisão permanece igual. Estado vazio ou qualquer outro texto não cancelado passa a impedir a exclusão. O campo aceita textos sem restrição de escolhas no banco definido pelas migrations. `app/ferias/models.py:247-248,321`, `app/ferias/migrations/0001_initial.py:68`.
- A contagem da mensagem corresponde ao predicado da recusa. Período vazio ou somente com cancelados continua excluível. `app/ferias/services.py:892-898`.
- Quantos períodos reais mudam de resposta [nao verificado].

### 2. L-5 — todos os chamadores produtivos

Legenda: G = aceita a gravação, R = recusa. Antes → depois, sem corrida e satisfeitas as demais condições.

| Porta | Agendado | Em gozo | Concluída | Concluída antiga | Cancelado |
|---|---|---|---|---|---|
| Corrigir concluída (`app/ferias/views.py:433-446`) | R→R | R→R | G→G | G→G | R→R |
| Simulação DP (`app/ferias/management/commands/listar_ferias_dp.py:98-116`) | G→G | G→G | G→G | G→G | R→R |
| Admin individual (`app/ferias/views.py:385-392`) | G→G | G→G | R→R | R→R | R→R |
| Lote (`app/ferias/views.py:581,610-614`) | G→G | G→G | R→R | R→R | R→R |

- O robô consulta férias, sem chamar o escritor. `app/api/views_mensageria.py:919-922`, `mensageria/nucleo/core_client.py:168-176`.
- A simulação desfaz integralmente suas gravações. Nenhuma correção legítima perde acesso fora da corrida nos estados examinados. `app/ferias/services.py:695-710`, `app/ferias/management/commands/listar_ferias_dp.py:109-116`.

### 3. Relógio

- `pode_corrigir_concluida` usa exclusivamente o estado gravado, sem consultar data. Vale igualmente para tela, porta e comando. O teste congela 02/01/2027, mas a data é indiferente ao predicado. `app/ferias/models.py:353-357`, `app/templates/ferias/_secao_colab.html:163`, `app/ferias/test_hj090_um_juiz.py:429`.
- Sem mudança de estado, direito ou justificativa insuficiente, não há divergência causada pelo relógio. `app/ferias/views.py:430-446`.

### 4. Bloqueio — recusa ainda pode gravar

- O escritor recusa antes de devolver saldo, alterar agendamento ou rejeitar ausências. A transação impede devolução parcial. `app/ferias/services.py:691-710`.
- **O POST recusado em HTMX ainda sincroniza todos os períodos do colaborador ao montar a resposta.** Um período adquirido, com saldo e limite vencido em 31/12, pode ser gravado como vencido em 02/01 durante essa resposta. Também existe recálculo de dias de direito. A exigência de recusar sem gravar nada fica incompleta. `app/ferias/views.py:425-429,450-453,836,871`, `app/ferias/services.py:385-399`, `app/ferias/models.py:99-106`.
- O teste novo mantém o período válido até dezembro de 2027 e não confere seu estado gravado. Esse caso escapa. `app/ferias/test_hj090_um_juiz.py:74-76,419,435`.

### 5. Testes [nao verificado]

- Pelo patch fornecido, as conferências anteriores da lista, PDF, direito, calendário, quantidade de consultas e simulação foram preservadas. `app/ferias/test_ferias_em_gozo_pelo_juiz.py:76-89`, `app/ferias/test_hj090_volta7.py:310-334`, `app/ferias/test_hj090_um_juiz.py:82-92`.
- Sem a cura L-3, o teste falha pela exclusão indevida do período com estado vazio. Sem L-5, falha pela alteração do agendamento remarcado. Os testes têm condições para detectar esses defeitos. `app/ferias/test_hj090_um_juiz.py:407-410,423-438`. Execução [nao verificado].

### 6. Mensagem x_5 e fila

1. Lista, PDF e corte em 300 conferem, assim como o caso de origem. Porém, a situação impressa ainda pode dizer Vencido. `app/ferias/views.py:76-79`, `app/relatorios/services.py:323-325,342-355`, `app/templates/ferias/_tabela_ferias.html:29`.
2. Agendar e Cancelar consultam os juízes dos botões. A afirmação de que consultam exatamente o juiz das portas é imprecisa. `app/ferias/services.py:584-587,669`, `app/ferias/models.py:235-236,342-343`. Corrigir a mensagem.
3. Os quatro controles respeitam o direito. O acesso ao saldo está preservado. O aviso Vencendo ainda consulta o relógio da parede. `app/ferias/views.py:119-123`, `app/templates/ferias/saldo.html:10,28,46,70,88`, `app/ferias/models.py:230-232`.
4. Os testes simulam a mudança antes da trava, sem duas conexões concorrentes. Permanecem as lacunas de cobertura da leitura anterior. `app/ferias/test_hj090_um_juiz.py:396-439`.
5. A cópia não contém metadados Git. `git show` e `git diff --numstat` falharam. Comparação direta com a base e tetos de produto 32/40 e testes 90/90 informados em x_6 [nao verificado]. [nao verificado]

A mensagem sobre as duas portas sob trava confere no escritor. A promessa de que nada é alterado precisa da correção do bloqueio acima. `app/ferias/services.py:696-700,892-895`, `app/ferias/views.py:871`.

## 02/01 02:07 · sessao d30c42b81be3 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e opus conferir | onde: app/templates/core/_drawer_generico.html:114

### Decisões

- **F-1.** O foco acompanha o posto pela marca `data-posto`, inclusive após redesenhos posteriores ao fechamento. Ficha e ausência conservam sua regra. `app/templates/core/_drawer_generico.html:18,114-137`.
- **F-2.** Os avisos têm rolagem própria e altura limitada a 40% da janela no computador. O teste cobra metade da gaveta disponível para o painel. A rolagem externa do celular permanece. `app/static/css/hasner-ponto.css:482-493`, `app/core/tests/test_smoke_gaveta_do_posto.py:64-65`.
- **F-3.** Contratos, textos e gravações preservados. `app/colaboradores/views.py:737-741,853`.

### Tetos

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 109 | 110 |
| Testes | 140 | 140 | [nao verificado]

Contagem pelo `git diff --numstat` contra `4c8034c50d54daa982c3244e82ba6e58350415f7`.

Os testes anteriores foram consolidados preservando suas conferências. A cena compartilhada passou a usar 02/01/2027, e o teste geométrico usa 30 avisos produzidos pelo POST com o texto da escala controlado por mock. `app/core/tests/test_smoke_gaveta_do_posto.py:92,121-135`.

### Quatro mutantes a plantar

| Local | Trecho literal | Troca | Teste que deve falhar | [nao verificado]
|---|---|---|---|
| `_drawer_generico.html:117` | `var botao = document.querySelector(seletor);` | `var botao = origem;` | `test_moldura_nas_duas_portas_e_cascas`, Gestão de campo, linha 69 |
| `_drawer_generico.html:134` | `vigia.observe(document.body, {childList:true, subtree:true});` | `vigia.disconnect();` | Mesmo teste, Postos, linha 69 | [nao verificado]
| `hasner-ponto.css:483` | `max-height: 40vh;` | `max-height: none;` | `test_trinta_avisos_deixam_metade_da_gaveta_para_o_posto`, linha 64 |
| `hasner-ponto.css:483` | `overflow-y: auto;` | `overflow-y: hidden;` | Mesmo teste, linha 65 | [nao verificado]

Diff entregue sem commit. Sintaxe Python e JavaScript conferida, e `git diff --check` sem ocorrências. [nao verificado]

Execução do RED, mutantes, navegador e suíte **[nao verificado]**, conforme o rito solicitado. [nao verificado]

**LEI-AKITA:** origem=`_drawer_generico.html:114` e `hasner-ponto.css:482`, testemunha=`data-posto`, RED=`test_smoke_gaveta_do_posto.py:64,69`, quem-mais-le=Postos e Gestão de campo, juízes novos=0, padrão=Single Source of Truth.

## 02/01 02:02 · sessao 077273a711d7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: fechar CPF no motivo e corrigir os quatro testes restantes | onde: app/colaboradores/views.py:1439

## 1. Registro da recusa

- **VERDE** — O bloqueio original do campo `usuario` fechou. O registrador usa somente `user.pk`. A recusa da regularização leva motivo fixo, identificador numérico do colaborador e identificadores da rota. (`app/core/recusa_critica.py:77-85`, `app/colaboradores/views.py:3323-3325`, `app/colaboradores/urls.py:97`)
- **BLOQUEIA 1 — Dados pessoais em outros campos.**
  - Na admissão, uma recusa contém explicitamente o CPF integral no `motivo`. O envelope encaminha essa mensagem ao registrador. (`app/colaboradores/views.py:1438-1439`, `app/core/respostas.py:200-201`)
  - Na gaveta do posto, o `motivo` contém o nome do colaborador. O próprio teste exige sua presença. (`app/colaboradores/views.py:787-795`, `app/colaboradores/tests/test_gaveta_do_posto.py:278-280`)
  - Em chamados, `colab` recebe diretamente o valor do POST antes da validação numérica. Pode carregar CPF ou login. (`app/chamados/views.py:110-116`)
  - Na porta do export, o ator é gravado pelo PK, mas o motivo admite texto de exceções sem saneamento. (`app/folha/porta_export.py:1089-1094`, `1114-1116`, `1312-1319`)
  - `porta` e `objeto` admitem caminho e argumentos da rota sem saneamento de dados pessoais. Exposição efetiva por esses campos [nao verificado]. (`app/core/recusa_critica.py:58-67`)

## 2. Leitores

- **VERDE** — `ler_linha` aceita tanto `usuario=7:x` quanto `usuario=7` e `usuario=-`. Conta sem PK sai como `-`. (`app/core/recusa_critica.py:47-55`, `77-91`)
- **VERDE** — `contar`, `resolver_dia_recusado` e `porta_export_falhou_hoje` conservam a contagem total e o filtro por porta. (`app/core/recusa_critica.py:108-139`)
- **VERDE** — Os consumidores continuam utilizando o leitor central. (`bin/recusa_estado.py:44-54`, `69-77`, `bin/gerar_estado.py:245-254`, `app/api/views_mensageria.py:1886-1889`)
- **FILA 1 — Histórico.** A mesma conta aparecerá em dois agrupamentos quando coexistirem `7:x` e `7`. O login antigo também continua sendo publicado pelo ESTADO e pela API do Resolver dia. A documentação da API ainda descreve `id:username`. (`app/core/recusa_critica.py:122-123`, `bin/recusa_estado.py:52-54`, `app/api/views_mensageria.py:1875-1889`)

## 3. Testes e selos [nao verificado]

**BLOQUEIA 2 — Quatro testes ainda exigem `pk:username`.** São incompatíveis com o novo escritor. [nao verificado]

| Arquivo | Linha |
|---|---:|
| `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py` | 1558 |
| `app/ponto/tests/test_aviso_abono_portas_f2.py` | 162 |
| `app/folha/tests/test_porta_sem_beco.py` | 117 |
| `app/folha/tests/test_he_retem_so_o_colab.py` | 327 |

- **VERDE** — Os dois testes indicados em x_2 foram corrigidos. (`app/core/tests/test_contrato_recusa_critica.py:222`, `app/colaboradores/tests/test_gaveta_do_posto.py:278`)
- **VERDE** — O selo estrutural continua exigindo o registrador único. As linhas antigas sintéticas do teste shell continuam legíveis. (`app/core/tests/test_contrato_recusa_critica.py:121-139`, `bin/tests/test_recusa_estado.sh:100-115`, `228-232`)
- **FILA 2** — Acrescentar cobertura do formato novo ao teste shell e cobrar explicitamente o registro sem CPF no teste de regularização negada. (`bin/tests/test_recusa_estado.sh:100-115`, `app/chamados/tests/test_regularizacao_criar_view.py:51-57`)

## 4. Mensagem x_3, frase a frase

| Afirmação | Veredito |
|---|---|
| Abre na página da casa | **VERDE** — `app/templates/colaboradores/regularizar.html:1-8` |
| Volta à origem com filtros | **VERDE** — `app/core/respostas.py:80-116`, `app/chamados/tests/test_regularizacao_criar_view.py:65-79` |
| Exibe nome e dias registrados | **VERDE** — `app/colaboradores/views.py:3350-3352` |
| Sem origem, volta ao Início | **VERDE** — `app/colaboradores/views.py:3351`, `app/core/urls.py:21` |
| Preserva a observação, inclusive a linha em branco inicial | **VERDE** — `app/colaboradores/views.py:3348-3349`, `app/templates/colaboradores/partials/_form_regularizar.html:12-13` |
| Dia ou hora inválida recebe mensagem de recusa | **VERDE** — `app/colaboradores/views.py:3334-3344` |
| Endereço, permissão e gravação | **VERDE** quanto ao funcionamento atual. Identidade com a versão anterior [nao verificado]. `app/colaboradores/urls.py:97`, `app/colaboradores/views.py:3323-3346` |
| Sem permissão, continua barrado e deixa registro | **VERDE** — `app/colaboradores/views.py:3323-3325` |
| Registro único guarda somente o número da conta | **VERDE** para `usuario`. A ausência de CPF nos demais campos permanece no bloqueio 1. `app/core/recusa_critica.py:78-85` |

- **FILA 3** — As recusas de validação continuam saindo por `render` direto, sem registro crítico. (`app/colaboradores/views.py:3334-3349`)
- **FILA 4** — A expressão «tudo que digitou» é absoluta demais. Os campos de dia e hora passam por `strip()`, e a categoria inválida não possui opção correspondente no formulário. (`app/colaboradores/views.py:3330-3333`, `app/templates/colaboradores/partials/_form_regularizar.html:7-9`)

Os dois serviços publicam o endereço esperado, e a gaveta reutiliza o formulário. (`app/escala/services/cadastro_realidade.py:22`, `app/ponto/services/diagnostico_escala.py:43`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:24`)

**Produção e execução da suíte após a cura:** [nao verificado]. Verificação exclusivamente por leitura. Nenhum arquivo alterado. [nao verificado]

## 02/01 01:59 · sessao d43024ffbefa · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: r_cal2 | onde: app/templates/colaboradores/calendario_partial.html:42

Os dois bloqueios da leitura anterior estão fechados pelo código. A execução dos RED e da prova de defeitos plantados permanece [nao verificado].

## 1. Decisões da volta

| Decisão | Aval | Evidência |
|---|---|---|
| V-1 | Cumprida | Seis botões, sem `href`, com destinos, textos, ordem e modo aceso preservados. `app/templates/colaboradores/calendario_partial.html:41–64` |
| V-2 | Cumprida | Os seis têm `type="button"`. Mesmo dentro de formulário, não disparam submissão. |
| V-3 | Cumprida | Datas, quantidade de dias, batida, status e resumo têm valores esperados explícitos. `app/colaboradores/tests/test_cal_competencia_nucleo.py:110–119` |
| V-4 | Cumprida | Ambos os textos das setas são conferidos nos quatro modos. `app/colaboradores/tests/test_smoke_calendario_periodo.py:67–79` |
| V-5 | Cumprida | As conferências anteriores foram preservadas, com a substituição expressamente pedida em V-3. `app/colaboradores/tests/test_ui_cal_competencia.py:85–175` |
| V-6 | Cumprida | Espera pela borda direita da gaveta conforme a expressão pedida. `app/colaboradores/tests/test_smoke_calendario_periodo.py:38` |

## 2. Os seis controles

- Os textos continuam disponíveis como nomes acessíveis dos botões. Tab e Enter têm teste com gestos reais. Leitura efetiva por leitor de tela [nao verificado]. `app/templates/colaboradores/calendario_partial.html:42–64`, `app/colaboradores/tests/test_smoke_calendario_periodo.py:22–34`.
- Clique do meio não tem mais destino de hiperlink. Ctrl também não dispõe de `href` para abrir outra aba. `app/templates/colaboradores/calendario_partial.html:42–64`.
- O endereço da página conserva o comportamento anterior de navegação HTMX com substituição local. `app/templates/colaboradores/calendario_partial.html:44–64`.
- Os seletores dependentes de `a[hx-get]` foram ajustados na prova da gaveta e na Folha. A classe CSS continua atendendo aos controles. `app/colaboradores/tests/test_calendario_na_gaveta.py:98`, `app/folha/tests/test_smoke_gestao_folha.py:761`, `app/static/css/hasner-ponto.css:352–392`.

## 3. Números e bordas

A prova de V-3 agora tem referência independente do resultado do serviço.

| Modo | Janela | Dias | Abertos | Sem dados |
|---|---|---:|---:|---:|
| Mês | 01–30/09/2026 | 30 | 1 | 29 |
| Competência | 21/08–20/09/2026 | 31 | 1 | 30 |

A entrada isolada de 08/09 permanece aberta porque não há escala que determine sua expiração. Os demais contadores esperados são zero. A regra anterior foi preservada pelo diff. `app/colaboradores/tests/test_cal_competencia_nucleo.py:110–119`, `app/ponto/turnos.py:2100–2130`, `app/ponto/status_dia.py:290–339`, `app/colaboradores/services/calendario.py:1106–1125`.

- **Corte 26** — competência de setembro continua de 26/08 a 25/09, com teste preexistente preservado. `app/ponto/janelas.py:23–36,66–69`, `app/colaboradores/tests/test_cal_competencia_nucleo.py:63–69`.
- **Fevereiro** — segunda quinzena termina em 28 ou 29, conforme o ano. Março termina em 31. `app/colaboradores/services/calendario.py:442–448`.
- **Virada de ano e semana entre meses** — as setas usam as pontas da quinzena e deslocamentos semanais de sete dias. `app/colaboradores/services/calendario.py:1053–1064`.
- **Datas livres** — conservam a janela solicitada e as setas mensais anteriores. `app/colaboradores/services/calendario.py:449–463,1053–1055`.

## 4. Grade e celular

O arquivo `_calendario_grade.html` tem o mesmo hash de conteúdo da BASE `19fbde4036`. O diff preserva integralmente a montagem dos dias e os contadores. `app/templates/colaboradores/partials/_calendario_grade.html:1`, `app/colaboradores/services/calendario.py:466–1041,1106–1125`.

No celular, os controles mantêm a medida da casa e permitem quebra de linha. A volta não introduziu alteração na geometria da grade. A prova de navegador cobre 1366 e 1920 pixels de largura. Ausência de recorte em celular real [nao verificado]. `app/templates/colaboradores/calendario_partial.html:40–52`, `app/colaboradores/tests/test_smoke_calendario_periodo.py:114`.

## 5. Os cinco defeitos da caça

| Cura | Testemunha preservada |
|---|---|
| Volta para a quinzena correta | `app/colaboradores/services/calendario.py:1164`, `app/colaboradores/tests/test_volta_calendario_chamado.py:138–143` |
| Erro da gaveta e nova tentativa | `app/templates/core/_drawer_generico.html:194–203`, `app/colaboradores/tests/test_smoke_calendario_periodo.py:39–48,118–119` |
| Nome da aba Espelho | `app/templates/colaboradores/partials/painel_colaborador.html:56` |
| Título Espelho na Resolver | `app/templates/chamados/partials/_resolver_pessoa.html:229` |
| Barra de lote somente com dia selecionável | `app/colaboradores/services/calendario.py:1163`, `app/templates/colaboradores/calendario_partial.html:72`, `app/templates/colaboradores/partials/_calendario_grade.html:161–163` |

## 6. Testes e contratos [nao verificado]

- A prova do botão do meio verifica o gesto `auxclick`, a conservação do título e a ausência de pedido de Quinzena. `app/colaboradores/tests/test_smoke_calendario_periodo.py:54–58,110–111`.
- A prova das setas reúne as mesmas comparações antes feitas separadamente. Nenhum destino esperado desapareceu. `app/colaboradores/tests/test_cal_competencia_nucleo.py:88–96`.
- O selo das duas cascas inspeciona atributos `hx-target`, independentemente da etiqueta HTML. Continua aplicável aos botões. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:36–103`.
- Os selos da legenda, da barra de lote e do envelope de retorno conservam suas testemunhas. `app/core/tests/test_selo_espelho_sinais.py:98–110`, `app/ponto/tests/test_veredito_view.py:265–269`, `app/core/tests/test_selo_volta_ao_contexto.py:632–637`.
- Em `app/folha/tests/`, a única alteração é o seletor na linha 761, confirmado pelo diff.

Na busca em `core/tests`, `chamados/tests`, `ponto/tests`, `folha/tests` e `bin/tests`, não encontrei contrato incompatível com a troca. Resultado da suíte [nao verificado]. [nao verificado]

## 7. Fila

1. Dia inválido ou ausente na Semana ainda pode deslocar a referência para hoje. Comportamento herdado. `app/colaboradores/services/calendario.py:426–432`.
2. Navegação além dos anos 2000–2100 ainda recai no ano atual. Comportamento herdado. `app/core/sanitiza.py:31–35`.
3. O estado aceso continua comunicado por classe visual, e os controles substituídos por `outerHTML` não têm restauração explícita de foco. O teste procura o próximo controle com Tab, até 220 vezes. Limitação anterior à volta. `app/templates/colaboradores/calendario_partial.html:42–64`, `app/colaboradores/tests/test_smoke_calendario_periodo.py:24–26`.

## 8. Mensagem e tetos

As afirmações funcionais de x_5 conferem pelo código, inclusive o caso de origem, a navegação dos quatro modos, a uniformização da legenda e as cinco curas. `app/colaboradores/services/calendario.py:1044–1164`, `app/templates/colaboradores/calendario_partial.html:40–73`, `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28`.

**Tetos conferidos pelo diff e pelos hashes dos arquivos da cópia:**

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto | 71 | 120 |
| Testes | 180 | 180 | [nao verificado]

A exportação de leitura não contém `.git`. Os hashes de conteúdo coincidem com x_3 e com o diff da worktree indicada em x_1. A existência de um único commit na exportação permanece [nao verificado]. [nao verificado]

Nenhuma suíte executada, nenhum arquivo alterado. Próximo passo é a prova `r_cal2`. [nao verificado]

## 02/01 01:58 · sessao 247c2adb547b · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, quatro mutantes e verificação opus | onde: app/ferias/services.py:697

### Decisões entregues

- **L-3:** `vivo.pode_excluir` consultado após a trava. Estado vazio impede exclusão. A contagem serve à mensagem, cujo texto foi preservado. `app/ferias/services.py:892-898`.
- **L-5:** o agendamento travado responde a `pode_corrigir_concluida` antes de qualquer devolução de saldo. A view apresenta a frase exigida e preserva a mensagem de já cancelado. `app/ferias/services.py:696-701`, `app/ferias/views.py:450-453`.
- **L-7:** zero alterações em `app/ferias/models.py`. Zero juízes novos.
- **L-10:** cenas compartilhadas, com as conferências preservadas conforme o mapa abaixo.

### Tetos

Conferidos por `git diff --numstat 2c78f38b0f36a17784d940f1885f9a79bc93f87d`.

| Categoria | Primeira volta | Total | Teto |
|---|---:|---:|---:|
| Produto | 18 | 32 | 40 |
| Testes | 90 | 90 | 90 | [nao verificado]

### Conferências transferidas

Linhas anteriores referem-se à BASE.

| Arquivo | Linhas anteriores | Destino atual |
|---|---:|---|
| `test_ferias_em_gozo_pelo_juiz.py` | 76, 80, 83–85, 92–95 | 76–86. Cena única, mesmos candidatos e congelamento. |
| Mesmo arquivo | 89–90, 96 | 87. Lista, KPI e total do PDF na mesma asserção. |
| Mesmo arquivo | 97–98 | 88–89. Conferência dos nomes no PDF. |
| `test_hj090_volta7.py` | 311–320 | 310–320, 324, 327–328. Cenário, relógio, autenticação e captura de consultas. |
| Mesmo arquivo | 321–327 | 321–323, 329–334. Presença na véspera, ausência no início e igualdade das consultas. |
| Mesmo arquivo | 11, 329–342 | 310–323. Titular, DP, subtestes, presença e ausência dos controles. |
| Mesmo arquivo | 344–351 | 325–332. Conteúdo do saldo com e sem período, dias e agendamento. |
| `test_hj090_um_juiz.py` | 86, 90–91 | 87, 91. Estado, observação, saldo e ausências após a simulação. |

A redução líquida dos testes da lista/PDF e do saldo liberou 26 linhas, utilizadas em `test_hj090_um_juiz.py`. [nao verificado]

### Quatro defeitos a plantar

| Onde | Trecho literal atual | Troca | Teste que deve falhar | [nao verificado]
|---|---|---|---|
| `services.py:893-894` | `if not vivo.pode_excluir:` seguido da contagem por `exclude(status='cancelado')` | Restaurar a contagem `filter(status__in=['agendado', 'em_gozo', 'concluido'])` seguida de `if ativos:` | `test_hj090_um_juiz.py:396`, pela exclusão indevida do ciclo com estado vazio. |
| `services.py:697-700` | Bloco `if permitir_concluido and not vivo.pode_corrigir_concluida:` até `raise erro` | Apagar o bloco | `test_hj090_um_juiz.py:418`, pela alteração indevida do agendamento remarcado. |
| `services.py:697` | `not vivo.pode_corrigir_concluida` | `not ag.pode_corrigir_concluida` | `test_hj090_um_juiz.py:418`, pela decisão sobre a foto anterior à trava. |
| `views.py:453` | `return _resp(str(_rec), 'erro')` | `return _resp('Este agendamento ja estava cancelado: o saldo nao foi alterado.', 'erro')` | `test_hj090_um_juiz.py:418`, pela mensagem incorreta. |

**Caso de origem:** o teste de `app/ferias/test_hj090_um_juiz.py:418` cobre 02/01/2027, HTMX e POST comum, saldo, datas, 14 ausências e trilha preservados.

Execução dos RED, mutantes e suíte: **[nao verificado]**, conforme o rito solicitado. Sintaxe dos cinco arquivos alterados e `git diff --check` conferidos. Diff entregue na cópia, sem commit. [nao verificado]

LEI-AKITA: origem=app/ferias/services.py, testemunha=PeriodoAquisitivo.pode_excluir e AgendamentoFerias.pode_corrigir_concluida, RED=app/ferias/test_hj090_um_juiz.py, quem-mais-le=tela e simulação do DP, juizes novos=0, padrao=Single Source of Truth

_3365 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
