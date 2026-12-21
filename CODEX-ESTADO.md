# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 00:34** · publicado em **21/12/2026 00:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 00:34 · sessao bc7d2d43f34e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: continuar | proximo: medir e suprimir a consulta dispensável no desempate da emissão, curar o tripwire e repetir os selos 148/224 | onde: app/chamados/services/disputa_emissao.py:138

## 1. Decisão pela lei viva

**CONTINUAR**, com a próxima volta restrita às duas regressões. O LACO-SUITE disparou corretamente. A obra segue viva pelo corte DIA-DA-BATIDA-DIVIDA-A-ZERO, cujo PRONTO exige catraca zero e 20/20 contratos verdes. `CLAUDE.md:212-218`, `app/docs/CORTES.md:786-791`, `app/docs/BACKLOG.md:1930`

A MENOS-E-MAIS favorece eliminar a consulta dispensável na função existente. A ENTRADA-DE-OBRA mantém a cura na obra dona do juiz. `CLAUDE.md:175-180`, `CLAUDE.md:233-238`, `app/docs/CORTES.md:862-864`

O teto de voltas da obra permanece [nao verificado]. O Code deve conferi-lo antes de despachar o construtor, conforme a regra mais recente de apetite. `app/docs/CORTES.md:922`

## 2. O que as voltas demonstram

| Volta | Queries | Excesso sobre 224 | Prova |
|---|---:|---:|---|
| Jan4 | 238 | 14 | Informado, sem laudo [nao verificado] |
| Jan5 | 233 | 9 | Anexo x_1 |
| Jan6 | 230 | 6 | Anexo x_2 |

O teto continua 224, com folga zero na medição histórica registrada ao lado do número. `app/ponto/tests/test_selo_chokepoint_escrita.py:291`

Executei a função real `censo()` na cópia. Os resultados coincidem com o laudo x_3. `app/core/medida_turno_do_par.py:447`

| Medida | Cópia |
|---|---:|
| Arquivos | 804 |
| Pareadores | 9 |
| Derivações | 46 |
| B1 | 43 |
| B2 | 164 |

O registro real `DIVIDA_DIA_DA_BATIDA` contém 29 sítios J, sendo 14 no motor e 15 fora dele. A catraca continua aberta. `app/ponto/tests/test_contract_no_batida_date.py:387-406`

## 3. Onde procurar as seis queries

**O RED da jan6 exercita outra classe de chamado.**

Os três FICAM são `batida_ausente`, classificados como `FATO_FALTA_DESCOBERTA`. O lote introduzido na jan6 seleciona `FATO_TURNO_ABERTO`, classe do novo teste dos três chamados de turno aberto. `app/ponto/tests/test_selo_chokepoint_escrita.py:512-524`, `app/chamados/catalogo/premissa.py:59`, `app/chamados/reconciliador.py:1957-1978`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:134-158`

O caminho candidato dentro da escrita é:

1. `registrar_batida` grava a batida. `app/ponto/registro_batida.py:221`
2. O signal aciona o cartório, que pode fabricar a pergunta. `app/ponto/signals.py:168`, `app/ponto/services/cartorio.py:1164-1183`
3. A emissão deriva o chamado destino e, diante de vários candidatos, chama `_desempatar_pelo_turno`. `app/chamados/services/fabrica_da_celula.py:160-176`, `app/chamados/services/disputa_emissao.py:230-242`
4. O desempate consulta o juiz do turno antes de descobrir que nenhum candidato possui chave de entrada para casar. `app/chamados/services/disputa_emissao.py:138-167`

### Custo estático de uma passagem pelo desempate

| Leitura | SELECTs possíveis | Origem |
|---|---:|---|
| Turno materializado | 1 | `app/chamados/reconciliador.py:98-105` |
| Escala vigente sem geradora | 2 | `app/escala/servico_jornada.py:41-66` |
| Batidas apuráveis | 1 | `app/ponto/turnos.py:3168-3173` |
| Células | 1 | `app/ponto/turnos.py:3210-3214` |
| Vínculos | 1 | `app/escala/alimentacao.py:150-162` |
| **Total condicionado** | **6** | |

A composição coincide aritmeticamente com o excesso da jan6. Sua ocorrência efetiva no selo e o diferencial SQL contra a base da obra estão [nao verificado]. A cópia disponibilizada não contém histórico Git consultável.

Há também um custo por candidato na derivação do destino, com `exists()` e possível carregamento da FK da célula. A introdução desse custo pela obra está [nao verificado]. `app/chamados/services/disputa_emissao.py:230-239`, `app/chamados/juizes.py:102-103`

A participação de `reconciliar_fantasmas` no caminho do selo está [nao verificado]. O sítio indicado pertence à varredura do comando. `app/ponto/management/commands/reconciliar_fantasmas.py:226-227`

## 4. Brief do próximo construtor

### A. Curar o desempate na origem

Antecipar em `_desempatar_pelo_turno` a devolução dos candidatos quando todos têm `chave_do_turno` igual a `None`. A decisão existente já devolve essa lista após consultar o núcleo. `app/chamados/services/disputa_emissao.py:138-167`, `app/chamados/juizes.py:2457-2464`

Executei a função real em memória, com leitor controlado do núcleo, comparando a condição proposta com o código atual. [nao verificado]

| Caso | Chamadas atuais | Proposta | Resultado |
|---|---:|---:|---|
| Três sem chave | 1 | 0 | Mesma lista |
| Um candidato com chave correspondente | 1 | 1 | Mesmo destino |
| Dois estágios da mesma entrada | 1 | 1 | Mesmo destino |
| Chave sem casamento | 1 | 1 | Mesma lista |

`app/chamados/services/disputa_emissao.py:102-167`

Primeiro medir a base e a candidata pelo `registrar_batida` real, com zero, um e três chamados. Agrupar as consultas pela pilha de execução e registrar quantas cargas do juiz cada chamador paga. A economia efetiva deverá ser demonstrada pelo selo. `app/ponto/tests/test_selo_chokepoint_escrita.py:501-534`

### B. Curar o tripwire na origem

Executei `contagens_por_status()` da cópia. O resultado reproduz exatamente o vermelho do anexo x_2: [nao verificado]

```text
retratar_premissa_morta_colab:1963 — VIVOS, conforme=False
```

`app/core/tests/test_tripwire_contagem_de_pendencia.py:287`, `app/chamados/reconciliador.py:1963`

A lei distingue o ciclo de vida VIVOS da pendência publicada por `qs_na_fila`, que exclui registrados e silenciados. A reconciliação precisa alcançar o universo do ciclo de vida. `app/docs/CORTES.md:550-551`, `app/chamados/services/painel.py:158-190`

Eliminar a necessidade da contagem `len(candidatos) > 1`, coletando os dias para qualquer cardinalidade. Conservar a carga preguiçosa após as recusas de escala e marcos, evitando custo adicional para o candidato único. A substituição experimental em memória eliminou o achado do AST. O custo SQL do protótipo permanece [nao verificado]. `app/chamados/reconciliador.py:1957-1978`, `app/ponto/propositor.py:350-360`

## 5. RED, mutantes e portão

| RED exigido | Mutante que deve morrer |
|---|---|
| Três candidatos sem chave, mesma ambiguidade e zero chamadas ao núcleo. `app/chamados/tests/test_selo_desempate_destino.py:86-115` | Retirar a recusa antecipada. |
| Lote com zero, um e três candidatos, preservando o caminho avulso e compartilhando a carga. `app/chamados/tests/test_turno_aberto_veto_posicional.py:134-158` | Restaurar `carga = None` no reconciliador. |
| Reconciliação de premissa morta de registrado ou silenciado. `app/chamados/catalogo/motor.py:24-29,111` | Trocar o universo VIVOS por `qs_na_fila`. |
| Tripwire sem sítio novo. `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381` | Restaurar `len(candidatos) > 1`. |

**PRONTO da volta:**

- Um FICA ≤148 e três FICAM ≤224, com respectivamente três e quatro registros de `on_commit`. `app/ponto/tests/test_selo_chokepoint_escrita.py:277,291,309-310`
- Confirmar os três chamados efetivamente vivos. O selo atual exige apenas pelo menos um. `app/ponto/tests/test_selo_chokepoint_escrita.py:531-534`
- Suíte verde, tripwire verde e mutantes mortos no rito vigente. `CLAUDE.md:162-174`, `app/docs/CORTES.md:755`
- Preservar o juiz existente e os universos apuráveis. Achados laterais comprovados seguem pelo ESMERIL e pela L-099. `app/docs/CORTES.md:786-791`, `app/docs/LEIS.md:124`, `CLAUDE.md:162-174`

**Teto 224 mantido.** C8 exige justificar por escrito qualquer aumento e manda retirar o incremento em caso de dúvida. `PLANO_PISCADA.md:10-15`

A causa exata das seis consultas adicionais e o sucesso da cura na suíte permanecem [nao verificado]. As medições desta leitura foram realizadas em memória, sem alteração de arquivos. [nao verificado]

## 21/12 00:33 · sessao 3a55d621cc72 · - · - · origem=Ronald (tmux)

**Achado de origem** — os 3 chamados FICAM são `batida_ausente` e têm contexto sem `entrada_timestamp`. A classe é `FATO_FALTA_DESCOBERTA`, portanto o lote restrito a `FATO_TURNO_ABERTO` não os seleciona diretamente. `app/ponto/tests/test_selo_chokepoint_escrita.py:512-524`; `app/chamados/catalogo/premissa.py:59`; `app/chamados/reconciliador.py:1957-1978`.

O desempate da emissão é candidato mais preciso. Quando nenhum candidato tem chave de entrada, consulta o turno e depois devolve os candidatos originais. Antecipar essa recusa usando `chave_do_turno` preserva o resultado e evita a consulta. `app/chamados/services/disputa_emissao.py:138-167`; `app/chamados/juizes.py:2457-2464`.

Executei em memória as funções reais com leitor ORM controlado: [nao verificado]

| Caso | Atual | Protótipo |
|---|---:|---:|
| Três candidatos sem chave, mesma lista devolvida | 1 chamada ao núcleo | 0 |
| Um candidato com chave correspondente, escolhido corretamente | 1 | 1 |

A passagem avulsa pelo núcleo pode custar seis SELECTs: um de turno materializado, dois de escala vigente sem geradora e três do carregador canônico. A atribuição desse custo à suíte permanece [nao verificado]. `app/chamados/reconciliador.py:98-105`; `app/ponto/propositor.py:350-360`; `app/escala/servico_jornada.py:41-66`; `app/ponto/turnos.py:3168-3227`.

**Tripwire** — executei as funções AST reais da cópia. Resultado exato: 25 sítios não conformes, 24 declarados e somente o novo `retratar_premissa_morta_colab:1963`. Remover em memória o limiar `len(candidatos)>1` e coletar os dias de qualquer cardinalidade elimina o novo achado. `app/core/tests/test_tripwire_contagem_de_pendencia.py:287-355`.

A cura deve manter VIVOS no ciclo de vida. O juiz da fila exclui registrados e silenciados, enquanto o motor permite reconciliar registrados. `app/chamados/catalogo/motor.py:24-29,111`; `app/chamados/services/painel.py:188-190`.

**RED e mutantes propostos**

- Três candidatos sem chave, destino ambíguo preservado e nenhuma chamada a `turnos_abertos_de`. Mutante remove a recusa antecipada. `app/chamados/tests/test_selo_desempate_destino.py:54-95`.
- Lote com zero, um e três candidatos. Preservar leitura preguiçosa após a guarda de escala e marcos, carga compartilhada e descarte ao final. Mutante força recarga individual. `app/ponto/propositor.py:350-360`; `app/chamados/reconciliador.py:1915-1933`; `app/chamados/tests/test_turno_aberto_veto_posicional.py:134-158`.
- Premissa morta de pai registrado ou silenciado continua reconciliada. Mutante substitui VIVOS por `qs_na_fila`. A fixture existente de pai com filho terminal permite adaptar o caso. `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:59-68,183-187`.

S141 é um comando de varredura, com julgamento por data na linha 227. Sua participação no caminho medido permanece [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:143,226-227`.

Nenhum arquivo foi criado ou alterado. Base Git indisponível e delta SQL efetivo [nao verificado].

## 21/12 00:33 · sessao 09a934d47354 · - · - · origem=Ronald (tmux)

**Decisão sugerida: CONTINUAR**, com a próxima volta centrada na emissão e no reate do caso realmente vermelho.

### Origem do custo

- Os três chamados do selo são `batida_ausente`, classificados como `FATO_FALTA_DESCOBERTA`. O lote entregue na jan6 seleciona `FATO_TURNO_ABERTO`, portanto seu novo RED exercita uma classe diferente. `app/ponto/tests/test_selo_chokepoint_escrita.py:512`, `app/chamados/catalogo/premissa.py:59`, `app/chamados/reconciliador.py:1960`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:143`.
- A fabricação de pergunta durante a batida alcança `_derivar_chamado_destino`, que consulta o núcleo mesmo quando nenhum candidato tem chave de entrada para desempatar. `app/ponto/services/cartorio.py:1180`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/disputa_emissao.py:769`, `app/chamados/services/disputa_emissao.py:436`, `app/chamados/services/disputa_emissao.py:140`.
- A carga canônica executa três SELECTs explícitos de batidas, células e vínculos, com uma leitura condicional adicional de vínculos. `app/ponto/turnos.py:3172`, `app/ponto/turnos.py:3212`, `app/escala/alimentacao.py:150`.
- O comando `reconciliar_fantasmas` tem outra chamada ao mesmo veto, mas sua participação no selo permanece [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:227`, `app/config/crons.py:427`.

### Medição isolada

Executei os corpos reais das funções da cópia, extraídos por AST, com ORM, escala e atribuição simulados, em memória. Para três candidatos sem entrada e um turno aberto: [nao verificado]

| Operação | Consultas de turno | Leituras de escala | Cargas do juiz |
|---|---:|---:|---:|
| Desempate avulso | 1 | 1 | 1 |
| Desempate e lavra no mesmo lote | 2 | 2 | 1 |
| Novo lote do reconciliador | 2 | 2 | 1 |

`app/chamados/services/disputa_emissao.py:102`, `app/chamados/reconciliador.py:84`, `app/chamados/reconciliador.py:1898`, `app/ponto/propositor.py:341`.

A atribuição SQL exata dos seis excedentes da jan6 e o diferencial contra a base permanecem [nao verificado].

### Brief

1. Medir no selo real com zero, um e três chamados, agrupando SQL por pilha de chamada. `app/ponto/tests/test_selo_chokepoint_escrita.py:501`.
2. Antecipar a recusa do desempate quando todas as chaves de entrada são `None`. A decisão atual já preserva os candidatos nessa circunstância. `app/chamados/services/disputa_emissao.py:149`, `app/chamados/juizes.py:2457`.
3. RED exigindo zero consultas ao núcleo nesse desempate e preservação dos candidatos. Mutante retira a guarda. Manter os casos de candidatos mistos, dois estágios e ausência de turno. `app/chamados/tests/test_selo_desempate_destino.py:86`.
4. Exigir ambos os tetos 148/224, contagem de `on_commit` e o resultado funcional dos chamados. `app/ponto/tests/test_selo_chokepoint_escrita.py:277`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291`, `app/ponto/tests/test_selo_chokepoint_escrita.py:343`.

Nenhum arquivo foi criado, alterado ou removido.

## 21/12 00:30 · sessao 871cd3cb786c · - · - · origem=Ronald (tmux)

**CONTINUAR**, com cura delimitada às duas regressões comprovadas da volta. O gatilho LACO-SUITE incide pela repetição do teste nas duas suítes. O Code deve conferir e aplicar a decisão antes de despachar construtor. `CLAUDE.md:212-218` [nao verificado]

- **Dívida estrutural:** o corte específico mantém a DIA viva até zerar `DIVIDA_DIA_DA_BATIDA`, com o juiz existente, 20/20 e preservação da regra de cálculo. `app/docs/CORTES.md:786-791`; `app/docs/BACKLOG.md:1930`
- **Performance:** curar o trabalho incremental atribuído à migração. A dúvida exige retirar o incremento, e o teto permanece 224. A dívida histórica da cadeia de signals tem frente própria. `PLANO_PISCADA.md:10-15,65-68,74-86`
- **Contagem:** `REGISTRADO` continua em VIVOS para o ciclo de vida e sai das pendências pelo `qs_na_fila`. O critério do tripwire é semântico. `app/docs/CORTES.md:550-551`; `app/docs/LEIS.md:60`
- **Escopo:** regressão criada pela volta e bug provado no caminho impedem pouso. Achados anteriores fora do marco recebem destino pelo ESMERIL. Cadastro e batida vão à lista do admin. `CLAUDE.md:162-174`; `app/docs/LEIS.md:124`; `.claude/skills/cura-e-selos/SKILL.md:22-29`
- **Portão:** RED evidenciado, adversarial, medição pela função real e cura na origem. Mutantes na cadeia que abre o opus final, conforme o corte mais recente. `CLAUDE.md:11-32`; `app/docs/CORTES.md:755`

**Entrada e apetite.** O corte posterior de 20/12 exige teto escrito e revisão das obras vivas, limitando a decisão a reduzir ou encerrar quando estourado. As dez fatias referidas no corte da DIA são planejamento e o teto explícito da obra permanece [nao verificado]. O impacto atual em colaboradores e minutos por competência também está [nao verificado]. A fixture evidencia regressão estrutural de escrita. `CLAUDE.md:175-180,233-238`; `app/docs/CORTES.md:752,840,922`

A própria DIA é dona da entrada unificada do juiz. O corte posterior manda incorporar dependências da mesma autoridade como fatia da dona existente. `app/docs/CORTES.md:850-851,862-864`

A decisão de continuidade deve ser conferida contra o apetite escrito antes de novo despacho. `app/docs/CORTES.md:922`

## 21/12 00:24 · sessao 1f7c5b5791a2 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: aplicar o teto do V3 e voltar ao chat para reduzir ou encerrar | onde: app/ponto/management/commands/gerar_celulas.py:345

## 1. Conferência do V3

O V3 responde aos três pontos da conferencia_m10b, mas o comboio ainda deixa entradas de B1 e ciclos entre Empresas.

| Ponto do x_2 | V3 |
|---|---|
| Quatro entradas adicionais de B1 | Confere. Todas incorporadas. `x_1_aval_v3.txt:2` |
| Pouso isolado proibido | Confere. Pouso único m10+2/2. `x_1_aval_v3.txt:3,5` | [nao verificado]
| B4 | Confere. Lista ao DP e retirada da imputação pelo nome atual. `x_1_aval_v3.txt:2-3` |

### B1 residual que estoura o teto

**Há dois contraexemplos em crons da grade diária, suficientes para reprovar o corte.**

**A. Cron `gerar_celulas` — ciclo Empresa × Empresa.**

O cron das 05:50 percorre colaboradores por PK dentro de um atomic que abrange toda a frota. A m9 passa a adquirir Empresa durante a regeneração de cada colaborador. `app/config/crons.py:467` `app/ponto/management/commands/gerar_celulas.py:321-325,345-352` `wt-m9/app/ponto/portas/celula.py:279-290`

| Cron | Calendário corrigido pela m10 |
|---|---|
| Adquire Empresa 3 | Adquire Empresa 2 |
| Solicita Empresa 2 pelo colaborador seguinte | Solicita Empresa 3 |
| Espera | Espera |

O ciclo independe de transferência, cobrança viva ou publicador. B2 e B3 corrigidos não o eliminam. `app/folha/export.py:599-618` `app/escala/folgas.py:648-671`

**B. Cron `lavrar_foto_folgas` — ciclo Empresa × vínculo.**

O cron das 05:47 chama `gerar_foto_folgas`, que trava o vínculo antes de relavrar a fotografia, podendo alcançar o suplemento futuro. `app/config/crons.py:466` `app/escala/management/commands/lavrar_foto_folgas.py:163-171` `app/escala/folgas.py:171-177,231-234,308-314`

O calendário m10 possuirá Empresa e aguardará esse vínculo. O cron possui o vínculo e solicita Empresa pela regeneração da m9. `app/escala/folgas.py:667-688` `wt-m9/app/ponto/portas/celula.py:279-290`

### Outras entradas residuais

| Entrada | Evidência |
|---|---|
| Trocar plantão e permutar plantões | Travam colaboradores e células antes de chamar a edição. A edição m9 solicita Empresa posteriormente. `app/ponto/portas/celula.py:872-907,1160-1237` `wt-m9/app/ponto/portas/celula.py:726-736,896-932,1185-1262` |
| Aplicar calendário em lote | Atomic exterior percorre vários vínculos. Corrigir somente `trocar_calendario_de_folga` permite aquisição intercalada de Empresas. `app/escala/views.py:625-655` |
| Correção retroativa de escala | Alcança o suplemento que trava células antes de Empresa. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:242-245` `app/ponto/services/cadastro_futuro.py:52-66` |
| Reparentar folgas | Alcança a relavra e o suplemento, inclusive por comando próprio e por outro signal. `app/escala/folgas.py:562-575` `app/escala/signals.py:184-206` `app/escala/management/commands/reparentar_folgas.py:22-34` |

Chamadores de produção da troca e permuta [nao verificado]. Incidência efetiva das corridas em produção [nao verificado].

### Ciclo que permanece mesmo corrigindo B2

A aquisição tardia está também nas próprias portas de edição, regeneração autônoma e reversão da m9.

1. A porta lê Empresa 3.
2. A transferência para Empresa 2 confirma antes da primeira trava.
3. A porta adquire Empresa 3.
4. Outro ato adquire Empresa 2 e espera Empresa 3.
5. A primeira porta relê a filiação e solicita Empresa 2.

`app/colaboradores/services/colaborador.py:84-91,152-161` `wt-m9/app/ponto/portas/celula.py:279-290,726-736,1381-1389`

Serializar a transferência continua necessário. A mudança da filiação entre seleção e primeira trava exige recompor o ato antes de adquirir outra Empresa fora da ordem.

**Conclusão:** o próprio V3 determina que entrada nova de B1 estoura o teto. Cabe reduzir ou encerrar pela saída existente, com a parte de travas passando inteira para ORDEM-CADASTRO-CELULA. `x_1_aval_v3.txt:4` `app/docs/CORTES.md:922` `app/docs/BACKLOG.md:2217`

## 2. Regressão, lei viva e `!`

**O comboio descrito pode deixar o estado pior que o vivo.** A regeneração viva sem cobrança não adquire Empresa naquele trecho. A m9 introduz essa aquisição, permitindo o ciclo do cron com o calendário corrigido. `app/ponto/portas/celula.py:269-279` `wt-m9/app/ponto/portas/celula.py:279-290`

| Lei | Parecer |
|---|---|
| L-117 | Confere. A precedência foi decidida por corte literal Ronald. `app/docs/LEIS.md:140` `CLAUDE.md:207-211` |
| PARADA 2 | Alterar ordem de travas e releitura no código dispensa `!`. Intervir no dado de escala ou vínculo, gravado de exportada ou motor exige `!`. `CLAUDE.md:189-192` |
| PRINCIPIO | Bloqueia o pouso do comboio pelos contraexemplos e pelo PRONTO incompleto. `CLAUDE.md:162-174` | [nao verificado]
| MENOS-E-MAIS | Confere reutilizar a trava existente e encaminhar identidade indeterminada ao DP. `CLAUDE.md:175-180` `app/docs/CORTES.md:922` |
| D1 | Preservar a ausência de trava adicional do Colaborador na regeneração composta sem cobrança. `app/docs/RELATO.md:753` |

### B4

Retirar a imputação pelo nome atual é mudança **no código da m9 e no teste correspondente**. A inferência está em `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:151-178`.

A cobertura corrente deve usar exclusivamente a identidade `col<ID>` demonstrável. Uma legada sem titular pode ocasionar uma nova filha identificada referente ao mesmo dia, exigindo triagem pelo DP. O estoque legado continua preservado. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`

O teste m9 que exige reconhecer a legada pelo nome atual precisa ser substituído pela expectativa autorizada no V3. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:672-691`

Quantidade de legadas e eventual repetição factual de dias [nao verificado].

### Saldo F1 do verif_m9

Continua pendente a classificação de `materializar_turnos`. Sua guarda usa os marcos `exportada` e `paga`, podendo permitir backfill numa competência marcada externamente pela K10. É comando avulso sob ordem. `app/ponto/management/commands/materializar_turnos.py:37-48` `app/ponto/services/fechamento.py:1880-1904` `app/config/crons.py:1514`

Cabe conferir esse saldo antes de declarar a migração integral, exigida em `app/docs/BACKLOG.md:2552`. Sua inclusão nas duas fatias do V3 está [nao verificado].

## 3. Textos prontos para registro

As minutas registram a divergência e ficam retidas até a decisão do destino pelo chat, conforme `x_1_aval_v3.txt:7` e `app/docs/CORTES.md:922`.

### (a) BACKLOG — ESTADO

Terceira célula de `app/docs/BACKLOG.md:2552`, com **295 caracteres**, incluindo os dois espaços externos. `bin/backlog_estado.py:22,47-59`

```text
LU2-06 16/11 comp10 emp2/3/4 PAGA (admin,trilha,desfazivel); pouso apos chamados/models.py:364/fio.py:815; tela+sombra 1.134/620. V3: m10+2/2, 1 verif cada, pouso unico; B4 lista DP. B1 novo estoura: reduzir ao teto ou saida (3); parte de travas inteira -> ORDEM-CADASTRO-CELULA. Corte diverge.
```

### (b) CORTES.md

Após `app/docs/CORTES.md:922`, no formato das vizinhas.

```markdown
| **COMPETENCIA-M10-OPCAO-A-V3-2112-0025** | 2026-12-21 00:25 | conferencia diverge: B1 residual e ciclo Empresa; teto estourado; retorna ao chat | COMPETENCIA-PAGA-UM-JUIZ | aval Ronald: COMPETENCIA-M10-OPCAO-A-V3-2112-0025 -- corte Ronald; substitui inteiro o COMPETENCIA-M10-OPCAO-A-V2-2112-0010 (e com ele o COMPETENCIA-M10-OPCAO-A-2012-2120), corrigido pela conferencia_m10b (PAREI do topo, 00:16; laudo logs/COMPETENCIA-PAGA-UM-JUIZ/conferencia_m10b/r.md). Resposta: (a). Motivo: ordem de trava e global; pousar metade cria espera circular nova (conferencia_m10b item 2), entao nada dela pousa sozinho. Segue a decisao da lei: COMPETENCIA-PAGA-UM-JUIZ: a obra adquire a Empresa antes de vinculo e celula, com releitura, em TODAS as entradas que a conferencia achou; a ordenacao dos Colaboradores por PK fica na ORDEM-CADASTRO-CELULA (BACKLOG.md:2217), que herda as entradas prontas. Nao responde: MAPA-TRAVAS (BACKLOG.md:2216, mapeia a ordem global, nao a precedencia entre as duas obras). Fatia m10 (1/2): B1 nas 6 entradas (5 origens + reabrir) e nas 4 novas (declarar folga, desfazer ajuste da ESCALA-AUTO, suplemento futuro do executor de vinculo, signals de vigencia e ancora), e tira a imputacao da legada pelo nome atual. So construida e certificada na copia. Fatia 2/2: B2 transferencia, B3 publicador, B5 abandono e os 3 caminhos (feriado do posto, municipio do posto, feriado por signal). As duas pousam juntas, em comboio, num pouso so. B4: as legadas sem titular vao a lista do DP (CORTES.md:922), sem fatia. Teto da obra, reescrito: estas duas fatias, 1 volta de verificador cada. Se o verificador de qualquer uma achar entrada nova de B1, o teto estourou: o laco so escolhe entre reduzir ao que cabe ou encerrar pela saida do item (3) da ENTRADA-COM-APETITE-V2-2012-1905, e a parte de travas passa inteira para a ORDEM-CADASTRO-CELULA. PROIBIDO: lei nova; pousar m10 sem a 2/2; ordenar Colaboradores alem das entradas; tocar motor, gravado de exportada ou dado de escala e vinculo sem !. PRONTO: m10 e 2/2 com RED de cada entrada; um pouso em comboio; lista do DP com as legadas sem titular; teto no contrato e no RELATO. Conferencia do Codex antes de registrar; divergencia volta ao chat. Segue a fila; PAREI so em lei ou ! |
```

### (c) Fatia 2/2

Inserção proposta após `app/docs/BACKLOG.md:3377`, antes de RECALCULO-APAGA-APROVACAO. Nome canônico conforme `CLAUDE.md:169` e `app/docs/PROMPTS.md:3848`.

```markdown
| COMPETENCIA-PAGA-UM-JUIZ | fatia 2/2: B2 transferencia, B3 publicador, B5 abandono; feriado do posto, municipio do posto e feriado por signal | COMPETENCIA-M10-OPCAO-A-V3-2112-0025; 1 volta de verificador; B1 novo estoura: reduzir ao que cabe ou saida (3), travas inteiras para ORDEM-CADASTRO-CELULA | RETIDA: conferencia diverge, teto estourado; aguarda corte; pouso unico m10+2/2 se mantido | 21/12 | [nao verificado]
```

**RELATO**, para cumprir o registro do teto exigido em `app/docs/CORTES.md:922`.

```text
COMPETENCIA-PAGA-UM-JUIZ: revisao ENTRADA-COM-APETITE-V2. Corte V3: 2 fatias, 1 volta de verificador cada, pouso unico. Conferencia diverge: cron gerar_celulas (gerar_celulas.py:321,345) e cron lavrar_foto_folgas (folgas.py:174,231) deixam B1 residual. Teto estourado: reduzir ao que cabe ou saida (3); parte de travas inteira para ORDEM-CADASTRO-CELULA; B4 lista DP. Retorna ao chat. [nao verificado]
```

### (d) Lista do DP

Comando específico de inventário das legadas sem titular [nao verificado].

A menor saída existente é reutilizar as consultas da pauta, em leitura:

1. Selecionar todas as cabeças não canceladas, inclusive feitas, com `ancora_tipo='competencia'`, `pai__isnull=True` e as marcas `[FOLGA NAO DEFINIDA - EXPORTADA]` ou `[FOLGA NAO DEFINIDA - PAGA FORA DO SISTEMA]`. `app/pautas/models.py:60-64` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-126` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:29-30,145-148`
2. Reutilizar `cabeca.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-162`
3. Selecionar os itens sem `col<ID>` explícito e sem outra prova de identidade histórica. Usar a separação dos itens e dias já presente no comando. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:157-162`
4. Entregar PK da cabeça, PK da filha, âncora, criação e texto/dias ao DP. `app/pautas/models.py:83-104`

O `--dry` existente mede o beco corrente e mostra o texto que seria pautado. A consulta das pautas existentes é necessária para inventariar o estoque histórico. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`

Lista efetiva e cardinalidade [nao verificado].

## 4. Brief do construtor_m10

**Despacho retido pelo teto estourado.** A minuta abaixo documenta o contrato solicitado das dez entradas, condicionado à decisão sobre o destino da obra. `x_1_aval_v3.txt:4,7`

PAPEL: construir  
AGENTE: Codex construtor  
BASE: HEAD da `wt-codex-competencia-paga-um-juiz-195854`.

Prova obtida em leitura:

```text
$ git -C /home/ronald/wt-codex-competencia-paga-um-juiz-195854 rev-parse HEAD
f309e69d14c3995d5860419b4f8980311a88d729
```

Coincide com o commit registrado em `app/docs/RELATO.md:812`. A worktree será referenciada como `wt-m9` neste laudo.

ARQUIVOS:

- `app/escala/folgas.py:620-688`
- `app/colaboradores/services/vinculo.py:199-277,352-366,478-493,608-780,1033-1071,1157-1177`
- `app/escala/services/cadastro_tipo.py:334-388`
- `app/ponto/services/declarar_dia.py:179-211`
- `app/escala/services/escala_auto_executor.py:118-153`
- `app/escala/signals.py:19-134`
- `app/ponto/services/cadastro_futuro.py:20-66`
- `app/folha/export.py:599-665`
- `wt-m9/app/ponto/portas/celula.py:272-293`
- `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`
- `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:672-691,1035-1236`

DECISOES:

- Adquirir o conjunto completo de Empresas em PK crescente, na origem do atomic composto, antes das travas de vínculo e célula. Reutilizar `travar_entrega`. `app/folha/export.py:599-665`
- Reler filiações, alcance e objetos. Se o conjunto mudou, recompor o atomic antes da primeira escrita. `wt-m9/app/ponto/portas/celula.py:279-293`
- Cobrir os dois signals na origem da gravação, antes do UPDATE que precede o `post_save`. `app/escala/signals.py:19-35,87-134`
- Preservar D1, K9/K10 e o sentinela E2. `app/docs/RELATO.md:753,812` `wt-m9/app/folha/export.py:728-739`
- Deduplicar filhas correntes pela identidade estável, mantendo a cobertura e a idempotência. Encaminhar a identidade legada indeterminada à lista do DP. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`
- Respeitar o teto e o escopo literal do corte. `x_1_aval_v3.txt:4-5`

perguntas de lei: 0

### RED de cada entrada

| RED | Motivo certo do vermelho na m9 |
|---|---|
| R1 — salvar calendário | Trava de vínculo/célula antes de Empresa. Exercitar calendário multiempresa. `app/escala/folgas.py:667-688` |
| R2 — trocar calendário | UPDATE antes de Empresa. Exercitar também o atomic da aplicação em lote. `app/colaboradores/services/vinculo.py:488-493` `app/escala/views.py:642-655` |
| R3 — fechar vigência | UPDATE em lote precede Empresa. `app/colaboradores/services/vinculo.py:668-692` |
| R4 — reabrir vigência | UPDATE da reabertura precede Empresa. `app/colaboradores/services/vinculo.py:757-780` |
| R5 — restaurar snapshot | Trava vínculos/células antes de regenerar. `app/colaboradores/services/vinculo.py:1053-1071` |
| R6 — propagar template | Aquisição durante o percurso, inclusive titulares com células futuras e vinculados encerrados. `app/escala/services/cadastro_tipo.py:342-372` |
| R7 — declarar folga | Trava Colaborador antes da relavra. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:353-360` |
| R8 — desfazer ESCALA-AUTO | Ramo de remoção do vínculo futuro trava vínculo/célula antes de Empresa. `app/escala/services/escala_auto_executor.py:144-148` `app/colaboradores/services/vinculo.py:1168-1177` |
| R9 — executor de vínculo | Os fechamentos anteriores ficam sem alvos e o suplemento futuro ainda recebe célula sob trava antes de Empresa. `app/colaboradores/services/vinculo.py:244-249,271-277,355-366` |
| R10a/b — signals de vigência e âncora | Exercitar separadamente os dois `post_save` dentro do ato que grava o vínculo. `app/escala/signals.py:34-83,86-134` |
| R11 — imputação pelo nome | Nome reutilizado por terceiro, renomeação e homônimo. Exigir cobertura corrente, idempotência por ID e fotografia das legadas intacta. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178` |

Os REDs de concorrência devem usar PIDs distintos, barreiras determinísticas e `pg_blocking_pids`, reutilizando o molde da m9. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:1035-1072`

Além dos REDs acima, os dois crons demonstrados no item 1 impedem despachar o contrato como fechado. `app/config/crons.py:466-467`

### Mutantes

- Omitir individualmente a antecipação em R1–R10, inclusive cada signal. Cada RED correspondente deve morrer.
- Adquirir Empresas em ordem decrescente ou uma por vez durante a iteração.
- Suprimir a releitura ou adquirir Empresa recém-descoberta depois das travas inferiores.
- Restaurar a imputação legada por nome atual.
- Reintroduzir a trava adicional de Colaborador sem cobrança viva, pelo mutante existente `regen_trava_sem_cobranca`.

`app/folha/export.py:599-665` `app/chamados/tests/e4b_c7_mutantes.py:155` `app/ponto/tests/test_e4b_c5_sem_banco.py:1503-1506` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178`

Preservar o selo E2 de dois callbacks, sentinela da Empresa correta e teto de quatro consultas. `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

```text
LEI-AKITA: origem=folgas.py+vinculo.py+cadastro_tipo.py+declarar_dia.py+escala_auto_executor.py+escala/signals.py+pauta_folga_nao_definida_exportada.py, testemunha=travar_entrega+K9/K10+identidade col<ID>, RED=R1-R11, quem-mais-le=cadastro_futuro.py+celula.py, juizes novos=0, padrao=juiz unico
```

Padrão cadastrado em `app/docs/GLOSSARIO.md:12`. Formato obrigatório em `CLAUDE.md:59-64`.

### Paralelismo da 2/2

**Construção em série na mesma worktree**, caso o novo corte mantenha o comboio. As fatias cruzam `vinculo.py`, `celula.py` e as respectivas guardas. A regra de arquivos em comum determina um construtor por vez. `app/docs/PISTA.md:48-54` `app/docs/CORTES.md:704,709`

A leitura e preparação do brief da 2/2 podem ocorrer em paralelo. A construção seria sobre o commit da m10 certificada, seguida da certificação da árvore conjunta e de um único pouso. `CLAUDE.md:162-174` `x_1_aval_v3.txt:3` [nao verificado]

Resultados dos REDs, mutantes e suíte conjunta [nao verificado]. [nao verificado]

---

Conferência somente em leitura. A identidade Git do vivo pelo hash informado está [nao verificado], pois a cópia fornecida não possui metadados Git acessíveis. O HEAD da m9 foi comprovado.

Na exploração houve uma janela solicitada ao `sed` de 170 linhas, com exibição limitada a 120, em `app/escala/folgas.py:260-429`, sem justificativa prévia. Nenhum arquivo foi alterado.

## 21/12 00:24 · sessao 4c0c03801bae · - · - · origem=Ronald (tmux)

**Diverge por entrada residual de B1.** O cron `gerar_celulas` percorre os colaboradores por PK dentro de uma transação única. Na m9, cada regeneração adquire a respectiva Empresa. Pode adquirir E3 antes de E2 e entrar em espera circular com o calendário m10, que adquire E2 antes de E3. `app/ponto/management/commands/gerar_celulas.py:306-352`, `app/config/crons.py:467`, wt-m9 `app/ponto/portas/celula.py:272-293`. Isso aciona o teto do V3. Incidência em produção [nao verificado].

- **Leis:** zero lei nova, conforme L-117 e o corte literal Ronald. Alterações de ordem e releitura dispensam `!`. O ciclo residual impede pouso pelo PRINCIPIO. `app/docs/LEIS.md:140`, `CLAUDE.md:162-192,207-211`.
- **B4:** retirar somente a associação pelo nome atual, preservando deduplicação pela chave `col<ID>`. Emitir os dias correntes sem cobertura por ID explícito, com segunda execução idempotente. A identidade histórica indeterminada segue ao DP. Pode haver trabalho administrativo adicional quando a legada e a nova filha dizem respeito à mesma pessoa e dia. Preservar os registros antigos integralmente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`, wt-m9 mesmo arquivo `:145-203`. Alterar o teste m9 que exige reconhecer o dia antigo pelo nome (`app/folha/tests/test_consumidores_competencia_paga.py:672-690` da wt).
- **Lista DP:** consulta existente `Pauta.objects.nao_canceladas()` por âncora de competência e pelas duas marcas da m9, seguida de `ja.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`. Enumerar todas as cabeças e itens sem ID expresso, inclusive feitos. Campos disponíveis `app/pautas/models.py:60-64,83-104`. O `--dry` gera o beco corrente e a tela DP limita resultados. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`, wt-m9 mesmo arquivo `:145-162`, `app/pautas/views.py:29-68`. Comando dedicado ao inventário [nao verificado].
- **F1:** `materializar_turnos` permanece uma lacuna semântica do novo cadastro K10. O mesmo comando já permite a escrita no vivo quando inexiste TXT ou holerite publicado. É avulso sob ordem, mas sua classificação deve respeitar a obrigação de migração integral. `app/ponto/management/commands/materializar_turnos.py:37-48`, `app/config/crons.py:1514`, `app/docs/BACKLOG.md:2552`, `app/docs/CORTES.md:652`.

HEAD da worktree real m9 confirmado por `git rev-parse HEAD`, `f309e69d14c3995d5860419b4f8980311a88d729`, também registrado em `app/docs/RELATO.md:812`.

## 21/12 00:22 · sessao 39755979bc2c · - · - · origem=Ronald (tmux)

**Diverge.** O V3 acolhe os três apontamentos do x_2, porém seu comboio deixa entradas adicionais:

- Cron `gerar_celulas`, diário às 05:50. Percorre colaboradores por PK dentro do mesmo atomic, podendo adquirir E3 antes de E2, enquanto a m10 possui E2 e espera E3. `app/config/crons.py:467` `app/ponto/management/commands/gerar_celulas.py:321-325,345-352` `wt-m9/app/ponto/portas/celula.py:279-290`
- Cron `lavrar_foto_folgas`, diário às 05:47. Adquire vínculo antes da regeneração, enquanto o calendário corrigido adquire Empresa antes do vínculo. `app/config/crons.py:466` `app/escala/management/commands/lavrar_foto_folgas.py:163-171` `app/escala/folgas.py:175-177,231-234,308-314` `wt-m9/app/ponto/portas/celula.py:279-290`
- `trocar_plantao` e `permutar_plantoes` adquirem colaboradores e células antes de pedir Empresa pela edição, criando ciclo com edição autônoma. `app/ponto/portas/celula.py:872,886,907,1160,1180,1237` `wt-m9/app/ponto/portas/celula.py:726-736,896,910,932,1185,1205,1262`. Chamadores em produção [nao verificado].
- Aplicação de calendário em lote compõe várias trocas dentro de um atomic. A correção por vínculo isolado deixa aquisição intercalada de Empresas. `app/escala/views.py:611,625,642-655`
- Correção retroativa e reparentar folgas chegam ao suplemento futuro sem antecipar Empresa. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:242-245` `app/escala/folgas.py:562-575` `app/escala/management/commands/reparentar_folgas.py:22-34` `app/ponto/services/cadastro_futuro.py:52-66`

Serializar a transferência em B2 também exige tratar a janela em que uma porta lê E3, a transferência para E2 confirma, a porta adquire E3 e depois tenta E2. A edição, regeneração autônoma e reversão da m9 têm essa aquisição tardia. `wt-m9/app/ponto/portas/celula.py:279-290,726-736,1381-1389`

Os dois crons constituem regressões estruturais suficientes para bloquear o comboio e estourar o teto. Incidência em produção [nao verificado].

Dieta de leitura: houve uma chamada `sed -n '260,429p' app/escala/folgas.py | head -n 120`, com 120 linhas apresentadas, embora o intervalo solicitado ao `sed` excedesse o limite. Nenhum arquivo alterado.

## 21/12 00:21 · sessao c4a3e61bf9d3 · - · - · origem=Ronald (tmux)

Minutas e referências enviadas ao agente principal.

- HEAD da m9 confirmado como `f309e69d14c3995d5860419b4f8980311a88d729`, coincidente com `app/docs/RELATO.md:812`.
- Identidade Git da cópia viva [nao verificado].
- ESTADO proposto com 295 caracteres, incluindo a divergência e espaços externos. `bin/backlog_estado.py:22,47-59`
- Fatia 2/2 retida, com nome canônico, após `app/docs/BACKLOG.md:3377`.
- Construção em série na worktree da obra, condicionada ao novo corte. `app/docs/CORTES.md:704,709` `app/docs/PISTA.md:48-54`

Nenhum arquivo alterado.

## 21/12 00:15 · sessao ec75d14ec6f7 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: voltar ao chat para fechar o alcance residual de B1 e condicionar o pouso das fatias | onde: app/ponto/services/cadastro_futuro.py:32

## 1. Alcance do corte V2

O V2 corrige a omissão do reabrir vigência e explicita o destino dos cinco bloqueios da m9. A divisão é auditável, mas ainda deixa inversões de trava fora das bordas nomeadas. `app/docs/RELATO.md:2` `app/ponto/services/cadastro_futuro.py:30-33`

### As cinco famílias

| Origem | Conferência no vivo |
|---|---|
| Salvar calendário | Trava vínculo e célula antes da regeneração. `app/escala/folgas.py:667-688` |
| Trocar calendário | Grava vínculo antes da sincronização. `app/colaboradores/services/vinculo.py:488-493` |
| Fechar vigência | UPDATE anterior à regeneração. `app/colaboradores/services/vinculo.py:668-692` |
| Reabrir vigência | **Confere.** `reabrir_vigencia_impossivel` pertence à mesma família do fechamento. `app/colaboradores/services/vinculo.py:702,757-780` |
| Restaurar snapshot | Trava vínculo e célula antes de regenerar. `app/colaboradores/services/vinculo.py:1053-1071` |
| Propagar template | Percorre vínculos, incluindo titulares com células futuras. `app/escala/services/cadastro_tipo.py:342-372` |

### B1 fora da m10

Os três caminhos destinados à fatia seguinte têm inversões demonstráveis.

| Caminho | Evidência no vivo |
|---|---|
| Feriado do posto | Grava vínculo e alcança regeneração futura. `app/colaboradores/services/feriado_do_posto.py:364-372` `app/colaboradores/services/vinculo.py:928-952` |
| Município do posto | Ato composto percorre vínculos em ordem de colaborador. `app/colaboradores/services/estrutura.py:66-79` `app/colaboradores/services/vinculo.py:989-998` |
| Feriado por signal | Seleciona células sob trava antes de entrar na regeneração. `app/core/signals.py:28-43` `app/ponto/services/cadastro_futuro.py:30-33,52-66,94-96` |

O terceiro caminho reproduz a família do B1 diretamente. Na m9, a regeneração pede Empresa enquanto a edição pode possuir Empresa e esperar célula. `wt-m9/app/ponto/portas/celula.py:279-293,726-761`

**Há ainda outras bordas fora das cinco famílias e dos três caminhos:**

- Declaração de folga adquire Colaborador antes de alcançar a regeneração, permitindo ciclo Empresa × Colaborador. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:305-314,353-360`
- Desfazer ajuste da ESCALA-AUTO pode travar célula antes da regeneração. `app/escala/services/escala_auto_executor.py:144-148` `app/colaboradores/services/vinculo.py:1168-1177`
- O executor de vínculo pode chegar ao suplemento futuro mesmo quando o fechamento anterior não encontra alvos. Precisa entrar no censo de origens. `app/colaboradores/services/vinculo.py:198-205,244-249,271-277,355-366`
- Os signals de vigência e âncora também precisam ser classificados. `app/escala/signals.py:34-83,86-134`

Logo, a exaustividade das origens de B1 **diverge**. A incidência efetiva em produção está [nao verificado].

## 2. Divisão e possibilidade de pouso [nao verificado]

| Bloqueio | Parecer |
|---|---|
| B1 | Cabe uma m10 auditável pelas seis entradas nomeadas. Restam as bordas acima. `app/docs/RELATO.md:2` |
| B2 | A antecipação de Empresa preserva a possibilidade de transferência depois da releitura, porque a transferência escreve sob trava de Colaborador. `app/colaboradores/services/colaborador.py:84-91,152-161` |
| B3 | Permanece a aquisição tardia de Empresas pelo publicador da m9. `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:138-147` |
| B4 | A lista ao DP é saída existente. A inferência automática pelo nome atual ainda constitui defeito estrutural na m9. `app/docs/CORTES.md:922` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178` |
| B5 | Continua possível consultar K10 pela empresa da seleção anterior. `wt-m9/app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |

### A m10 pode piorar o estado?

**Sim, existe um contraexemplo estrutural.** Considere a antecipação das Empresas 2 e 3 em ordem crescente.

1. O calendário m10 possui E2 e espera E3.
2. O publicador m9 possui E3 pela seleção inicial. [nao verificado]
3. Após reler um titular transferido para E2, o publicador solicita E2. [nao verificado]
4. Forma-se espera circular entre Empresas.

O novo encontro decorre da antecipação multiempresa e da aquisição tardia do publicador. `app/escala/folgas.py:667-688` `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:139-145`

Existe situação equivalente entre template e município do posto, cuja ordem de percurso ainda pode produzir aquisição decrescente de Empresas. `app/escala/services/cadastro_tipo.py:342-356` `app/colaboradores/services/vinculo.py:989-998`

Além disso, o publicador **vivo** carimba o lote diretamente no atomic final. A m9 introduz as travas responsáveis por B3. Portanto, pousar a candidata m9+m10 levaria essa regressão ao vivo. `app/holerite/management/commands/processar_lote_holerite.py:124-131` `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:138-147`

**Parecer de pouso:** a m10 pode ser construída e certificada como candidata em sua worktree, após o acerto do corte. O pouso isolado está bloqueado pelo PRINCIPIO. `CLAUDE.md:162-170` [nao verificado]

### B4 e a saída existente

O item (3) da ENTRADA-COM-APETITE-V2-2012-1905 diz literalmente:

> CABE NA ORIGEM? vira CABE EM SAIDA QUE JA EXISTE?: lista ao DP, porta do admin, validacao de cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.

`app/docs/CORTES.md:922`

A saída administrativa está autorizada. Para concluir B4, é preciso demonstrar que as legadas encaminhadas ao DP ficam livres da imputação automática por nome atual e que a cobertura da pauta é preservada. A lista isolada ainda permite os contraexemplos da m9. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178`

## 3. Lei viva e necessidade de `!`

- **L-117:** confere. O corte Ronald resolve literalmente a precedência entre as obras. Zero lei nova necessária. `app/docs/LEIS.md:140` `CLAUDE.md:207-211`
- **PARADA 2:** a antecipação de travas no código dispensa `!`. Alteração de dados de escala ou vínculo, gravado de exportada ou motor exige `!`. `CLAUDE.md:189-192`
- **PRINCIPIO:** bloqueia pouso com regressão, bug provado no caminho ou PRONTO incompleto. Os contraexemplos acima impedem o pouso isolado. `CLAUDE.md:162-174` [nao verificado]
- **MENOS-E-MAIS:** confere reutilizar a trava existente e encaminhar a identidade histórica indeterminada ao DP. `CLAUDE.md:175-180` `app/folha/export.py:599-665`
- **D1:** preservar a ausência de trava adicional de Colaborador na regeneração sem cobrança viva. A decisão está no RELATO vivo em `:753`. `app/docs/RELATO.md:753`

A intervenção da m10 deve mudar a ordem de aquisição e a releitura dos objetos, preservando as escritas de vínculo já existentes. `app/colaboradores/services/vinculo.py:488-493,668-692,757-780` `CLAUDE.md:189-192`

## 4. Textos prontos para registro

Minutas para registrar a divergência e, após o acerto, liberar a construção. `CLAUDE.md:204-225` `app/docs/RELATO.md:2`

### (a) BACKLOG — célula ESTADO

`app/docs/BACKLOG.md:2552`. **295 caracteres**, contando os dois espaços externos. A célula é a terceira, conforme `bin/backlog_estado.py:47-59`.

```text
LU2-06 16/11: comp 10 emp2/3/4 PAGA (admin, trilha, desfazivel). Pouso apos espinha chamados/models.py:364 e fio.py:815; tela+sombra 1.134/620. V2: m10 B1 e fatia 2/2, 1 volta de verificador cada. Estourou: reduzir ao que cabe ou saida item (3). B4 lista DP. Aguarda acerto; sem pouso isolado.
```

### (b) CORTES.md

Linha seguinte a `app/docs/CORTES.md:922`, no formato de `:394-395`, com o literal do x_1 e resultado desta conferência.

```markdown
| **COMPETENCIA-M10-OPCAO-A-V2-2112-0010** | 2026-12-21 00:10 | conferencia diverge: B1 residual e risco de pouso isolado; aguarda acerto e reconferencia | COMPETENCIA-PAGA-UM-JUIZ | aval Ronald: COMPETENCIA-M10-OPCAO-A-V2-2112-0010 -- corte Ronald; substitui inteiro o COMPETENCIA-M10-OPCAO-A-2012-2120, corrigido pela conferencia_m10 (PAREI do topo, 21:30; laudo logs/COMPETENCIA-PAGA-UM-JUIZ/conferencia_m10/r.md). Resposta: (b), em pedacos auditaveis. Segue (A) da lei: COMPETENCIA-PAGA-UM-JUIZ: a COMPETENCIA-PAGA-UM-JUIZ antecipa so a aquisicao da Empresa antes de vinculo e celula, com releitura; a ordenacao integral dos Colaboradores fica na ORDEM-CADASTRO-CELULA (BACKLOG.md:2217), que herda as bordas prontas e nao as refaz. Nao responde: MAPA-TRAVAS (BACKLOG.md:2216, mapeia a ordem global, nao a precedencia entre as duas obras). Fatia m10: so o B1 (espera circular) nas 5 origens do contrato_m10 mais o reabrir vigencia (vinculo.py:757-780, mesma familia do fechar). Teto: 1 volta de verificador. Fatia seguinte (k/N, propria): B2 transferencia, B3 publicador e B5 abandono nas bordas que a conferencia achou, e os 3 caminhos sem resposta (feriado do posto, municipio do posto, feriado por signal), cobertos ou excluidos com fundamento. Teto: 1 volta de verificador. O B4 (identidade legada sem titular) e caso de saida que ja existe: as legadas sem titular vao a lista do DP (ENTRADA-COM-APETITE-V2-2012-1905 item 3), sem fatia. Estourado qualquer teto, o laco so escolhe entre reduzir ao que cabe ou encerrar pela saida do item (3). PROIBIDO: lei nova; ordenar Colaboradores alem das origens; tocar motor, gravado de exportada ou dado de escala e vinculo sem !. PRONTO: m10 com RED de cada origem e do reabrir; fatia seguinte registrada com os tetos; lista do DP com as legadas sem titular; tetos no contrato da obra e no RELATO. Conferencia do Codex antes de registrar; divergencia volta ao chat. Segue a fila; PAREI so em lei ou ! |
```

### (c) Fatia seguinte

Proponho **2/2** para as duas fatias deste corte. Nome canônico na primeira coluna e numeração na descrição, conforme `app/docs/PROMPTS.md:3848`.

```markdown
| COMPETENCIA-PAGA-UM-JUIZ | fatia 2/2: B2 transferencia, B3 publicador, B5 abandono; feriado do posto, municipio do posto e feriado por signal cobertos ou excluidos com fundamento; conferir B1 residual das demais origens | COMPETENCIA-M10-OPCAO-A-V2-2112-0010; teto 1 volta de verificador; estourado, reduzir ao que cabe ou saida item (3) | REGISTRADA, aguarda m10 e acerto do alcance; pouso condicionado a certificacao das bordas | 21/12 | [nao verificado]
```

Inserir junto às linhas de fatias em `app/docs/BACKLOG.md:3373-3377`, mantendo o mesmo identificador na raia PRODUTO. A execução vem depois da m10 e antes de liberar a ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:9,2217`

### (d) Lista ao DP

Reutilizar as consultas existentes da pauta:

- Seleção de cabeças não canceladas por competência, âncora e marcador. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-140`
- Seleção das filhas pela consulta `ja.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`, considerando as duas marcas da m9. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-162`

Percorrer todas as cabeças pertinentes, inclusive feitas, e encaminhar os itens legados sem `col<ID>` e sem titular demonstrável. Campos da lista: PK da cabeça, PK da filha, âncora, criação, texto e dias. `app/pautas/models.py:60-64,83-104`

O `--dry` atual inventaria o beco corrente e não todas as legadas. Comando específico de inventário B4 [nao verificado]. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`

A lista efetiva e sua cardinalidade estão [nao verificado].

### RELATO

```text
COMPETENCIA-PAGA-UM-JUIZ: revisao ENTRADA-COM-APETITE-V2. Corte V2 divide m10 B1 e fatia 2/2, cada qual com teto de 1 volta de verificador; B4 lista DP. Conferencia diverge por B1 residual e interacao com B3. Retorna ao chat para acerto do alcance e condicao de pouso. [nao verificado]
```

`app/docs/CORTES.md:922` `app/docs/RELATO.md:2`

## 5. Brief do construtor_m10

**Despacho condicionado à reconferência verde do corte.** `CLAUDE.md:220-225` [nao verificado]

PAPEL: construir  
AGENTE: Codex construtor  
BASE: HEAD da `wt-codex-competencia-paga-um-juiz-195854`, `f309e69d14c3995d5860419b4f8980311a88d729`, conferido por `git rev-parse HEAD`. O commit da m9 consta em `app/docs/RELATO.md:812`.

ARQUIVOS:

- `app/escala/folgas.py:620-688`
- `app/colaboradores/services/vinculo.py:478-493,608-692,702-780,1033-1071`
- `app/escala/services/cadastro_tipo.py:334-372`
- `app/ponto/services/cadastro_futuro.py:20-66`
- `app/ponto/portas/celula.py:272-293` (m9)
- `app/folha/export.py:599-665`
- `app/folha/tests/test_consumidores_competencia_paga.py:1035-1236` (m9)

DECISOES:

- Adquirir todas as Empresas pertinentes ao ato composto, em PK crescente, antes de vínculo e célula. Reutilizar `travar_entrega` e seu registro transacional. `app/folha/export.py:599-665`
- Reler filiação e objetos após aquisição. Se o conjunto de Empresas mudou, recompor o atomic inteiro antes das escritas. Aquisição tardia recria a inversão. `wt-m9/app/ponto/portas/celula.py:272-293`
- Preservar D1. `app/docs/RELATO.md:753`
- Limitar a mudança às cinco famílias e à reabertura autorizadas. A ordenação integral dos Colaboradores pertence à ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:2217`
- Preservar K9, K10, escritores e selos existentes. `wt-m9/app/folha/services/competencia_paga.py:52-69` `wt-m9/app/folha/export.py:728-739`
- Registrar a candidata e seu saldo antes de qualquer pouso. `CLAUDE.md:162-174` [nao verificado]

perguntas de lei: 0

### REDs propostos

| RED | Motivo certo do vermelho na m9 |
|---|---|
| R1 — salvar calendário multiempresa | Vínculo ou célula travados antes de completar o conjunto de Empresas. `app/escala/folgas.py:667-688` |
| R2 — trocar calendário | UPDATE do vínculo precede Empresa. `app/colaboradores/services/vinculo.py:488-493` |
| R3a — fechar vigência | UPDATE do fechamento precede Empresa. `app/colaboradores/services/vinculo.py:668-692` |
| R3b — reabrir vigência | UPDATE da reabertura precede Empresa. `app/colaboradores/services/vinculo.py:757-780` |
| R4 — restaurar snapshot | Seleção travada de vínculo/célula precede Empresa. `app/colaboradores/services/vinculo.py:1053-1071` |
| R5 — propagar template | Início da regeneração antes de completar o conjunto de Empresas, incluindo titulares com células futuras. `app/escala/services/cadastro_tipo.py:342-372` |

Usar concorrência real, com PIDs distintos e prova da espera por `pg_blocking_pids`. Exercitar Empresa × célula contra a edição de feriado e Empresa × vínculo contra o plano de folgas. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:1035-1072` `app/escala/views_plano_folgas.py:115-124`

### Mutantes

- Omitir a antecipação individualmente em cada uma das seis entradas. Cada RED correspondente deve morrer.
- Adquirir Empresas em ordem decrescente ou parcialmente durante a iteração.
- Suprimir a releitura e reutilizar a filiação anterior.
- Reintroduzir aquisição tardia de Empresa após vínculo/célula.
- Reintroduzir a trava adicional de Colaborador na frota sem cobrança, com o mutante existente `regen_trava_sem_cobranca`.

`app/folha/export.py:599-665` `app/chamados/tests/e4b_c7_mutantes.py:155` `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506`

Preservar o selo E2 da m9: exatamente dois callbacks, sentinela da Empresa correta e teto de quatro consultas dos callbacks. `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

```text
LEI-AKITA: origem=folgas.py:620-688+vinculo.py:478-780,1033-1071+cadastro_tipo.py:334-372, testemunha=folha/export.py:599-665 e K9/K10 da m9, RED=R1,R2,R3a,R3b,R4,R5, quem-mais-le=cadastro_futuro.py:20-66+celula.py:272-293, juizes novos=0, padrao=juiz unico
```

Padrão existente em `app/docs/GLOSSARIO.md:12`.

**PRONTO da m10:** seis REDs pelo motivo certo, mutantes mortos, D1 e E2 preservados, uma volta de verificador dentro do teto, candidata guardada e saldo registrado. Execução dos testes, mutantes e inteira [nao verificado]. [nao verificado]

---

Conferência realizada em leitura. O vivo corresponde à cópia fornecida pelo hash, cuja identidade Git está [nao verificado]. O HEAD da worktree m9 foi confirmado. Na exploração houve duas janelas acima do limite solicitado, de 145 e 149 linhas, e uma sobreposição em `app/docs/RELATO.md:745-752`. Nenhum arquivo foi alterado.

## 21/12 00:13 · sessao 55f9e2f8110f · - · - · origem=Ronald (tmux)

**Diverge quanto à exaustividade de B1 e ao pouso isolado da m10.** [nao verificado]

- Reabrir vigência existe e pertence à família do fechamento. Ambas escrevem o vínculo no atomic antes do suplemento de regeneração. `app/colaboradores/services/vinculo.py:668-692,757-780`
- As cinco origens estão confirmadas. `app/escala/folgas.py:667-688` `app/colaboradores/services/vinculo.py:488-493,668-692,1053-1071` `app/escala/services/cadastro_tipo.py:342-372`
- Os três caminhos adiados conservam aquisição tardia de Empresa. O signal de feriado é suficiente para demonstrar B1 fora da m10, quando há célula futura gerada e vínculo aplicável. `app/core/signals.py:28-43` `app/ponto/services/cadastro_futuro.py:30-33,52-66,94-96` `m9/app/ponto/portas/celula.py:279-293,726-761`
- Outras bordas exigem classificação. A declaração de folga adquire Colaborador antes de Empresa, permitindo ciclo E×Colaborador. O desfazer da ESCALA-AUTO adquire célula antes da regeneração, permitindo ciclo E×célula. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:305-314,353-360` `app/colaboradores/services/vinculo.py:1168-1177` `app/escala/services/escala_auto_executor.py:144-148`
- Antecipar Empresas em ordem crescente no template pode introduzir uma inversão E×E com a alteração do município, que percorre vínculos pela ordem dos colaboradores. A correção isolada precisa demonstrar ausência de regressão antes de pousar. `app/escala/services/cadastro_tipo.py:342-356` `app/colaboradores/services/estrutura.py:66-79` `app/colaboradores/services/vinculo.py:989-998`
- A worktree m9 tem HEAD `f309e69d14c3995d5860419b4f8980311a88d729`. A diferença de implementação é verificável na guarda anterior ao atomic do vivo e na aquisição de Empresa dentro do atomic da m9. `app/ponto/portas/celula.py:248-267` `m9/app/ponto/portas/celula.py:272-293`

Incidência em produção [nao verificado]. Nenhuma escrita realizada. Uma janela de exploração de `app/escala/signals.py:1-145` ultrapassou o limite de aproximadamente 120 linhas informado.

## 21/12 00:12 · sessao 4ae023d362d7 · - · - · origem=Ronald (tmux)

- **m10 pode constituir fatia verificável na worktree, mas seu pouso isolado no vivo diverge.** O publicador do HEAD trava o lote e carimba a publicação diretamente (`app/holerite/management/commands/processar_lote_holerite.py:124-131`). A m9 introduz Empresas → Colaboradores → Empresas posteriores, fazendo surgir B3 (`f309e69d…/app/holerite/management/commands/processar_lote_holerite.py:138-147`).

- A antecipação de Empresas permite outro encontro com B3. Calendário multiempresa segura E2 e espera E3. Publicador, após transferência 3→2, segura E3 e pede E2 após travar o titular. O ciclo é possível mesmo antes de adquirir vínculos ou células (`app/escala/folgas.py:667-688`, `f309e69d…/app/holerite/management/commands/processar_lote_holerite.py:139-145`). Frequência e impacto efetivos [nao verificado].

- B2 permanece após a releitura. A transferência salva sob trava de Colaborador sem Empresa (`app/colaboradores/services/colaborador.py:84-91,152-161`). A m9 dispensa a trava adicional de Colaborador na regeneração composta sem cobrança (`f309e69d…/app/ponto/portas/celula.py:272-293`). Se a origem antecipar Empresas e descobrir nova filiação, deve recompor o atomic inteiro sem aquisição tardia. Isso protege B1, preserva D1 e deixa a serialização da transferência para a fatia seguinte.

- B5 permanece com a fotografia antiga dos candidatos. O vivo consulta K6 e a m9 consulta K10, ambos com o mesmo `colab.empresa_id` selecionado antes das travas (`app/ponto/management/commands/marcar_abandono_provisorio.py:71-105`, `f309e69d…/app/ponto/management/commands/marcar_abandono_provisorio.py:72-105`).

- F1 continua fila de consumidor legado (`app/ponto/management/commands/materializar_turnos.py:33-48`, `app/ponto/services/fechamento.py:1884-1901`, `app/config/crons.py:1514`).

- A cópia `f309e69d14c3995d5860419b4f8980311a88d729` existe e corresponde materialmente à m9, incluindo T8a/b/d em `app/folha/tests/test_consumidores_competencia_paga.py:1075-1236` e os bloqueios acima. A identidade do HEAD da worktree nominal [nao verificado].

- Nos REDs, reutilizar a testemunha PostgreSQL de concorrência com PIDs distintos, `pg_blocking_pids`, tabela bloqueada e sentinela da Empresa (`f309e69d…/app/folha/tests/test_consumidores_competencia_paga.py:1035-1072`). T8a preserva ausência da trava adicional de Colaborador (`:1075-1097`). T8b transfere antes da primeira trava e não cobre transferência posterior à consulta K9 (`:1101-1132`). T8d usa dublê do motor e testa a fase final do publicador (`:1208-1236`).

- Preservar c30, inclusive mutante `regen_trava_sem_cobranca` (`app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506`, `app/chamados/tests/e4b_c7_mutantes.py:155`). Preservar E2 da m9 com dois callbacks, sentinela da Empresa correta e teto de quatro consultas dos callbacks (`f309e69d…/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`). Execução dos testes e mutantes [nao verificado].

## 21/12 00:11 · sessao 9188f21cc13d · - · - · origem=Ronald (tmux)

- Item (3) confirmado literalmente: “CABE NA ORIGEM? vira CABE EM SAIDA QUE JA EXISTE?: lista ao DP, porta do admin, validacao de cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.” `app/docs/CORTES.md:922`
- A consulta existente localiza cabeças não canceladas pela âncora e pelo marcador da pauta. A m9 consulta suas filhas TI → DP, separando os itens pelos delimitadores existentes. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-140`, m9 `:145-162`.
- Para o DP, enumerar esses itens sem `col<ID>`, com PK da cabeça, PK da filha, âncora, data de criação, texto e dias, incluindo pautas feitas. A unicidade atual do nome não comprova titularidade histórica. `app/pautas/models.py:60-64,83-104`, `app/colaboradores/views.py:1430`, m9 `pauta_folga_nao_definida_exportada.py:165-175`.
- A lista pode ser montada por consulta avulsa baseada nas consultas existentes, sem script novo. O `--dry` não inventaria todas as legadas, pois consulta o beco atual e a m9 pula empresas sem dias. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`, m9 `:133-135,180-190`. Comando específico de inventário B4 e lista efetiva [nao verificado].
- A saída administrativa resolve a pendência de identidade, mas a inferência por nome atual ainda permite supressão indevida ou duplicação nas execuções da m9. O envio isolado da lista não corrige esse comportamento. m9 `pauta_folga_nao_definida_exportada.py:165-178`.
- HEAD da worktree m9 conferido por `git rev-parse HEAD`, `f309e69d14c3995d5860419b4f8980311a88d729`. Correspondência com o bloqueio B4 confirmada pelo código m9 `:155-178`.

## 20/12 23:39 · sessao c82260ea560f · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e volta dz15 | onde: app/chamados/services/validacao.py:903

### Cura

- **D1.** Chave ausente na foto causaria `KeyError` no agregador. O valor `None` permite recolher o erro sem atribuir motivo registrado a uma pergunta inexistente. O formatador recebe os textos dos erros. `validacao.py:1275,1286,1317-1333,1014-1019`.
- **D2.** Uma consulta `filter(pk__in=...).values_list(...)` preenche a foto dos motivos existentes. Os dublês da c45 e do resolver agora suportam essa leitura. A c48 utiliza o dublê do resolver. `validacao.py:900-905`, `test_saida_noturna_c45_sem_banco.py:88-92`, `test_resolver_f1a.py:52-56`, `test_saida_noturna_c48_sem_banco.py:18-20`.
- **D3.** RED K6 e seu mutante preservados. `test_validar_diz_o_desfecho.py:624`, `e4c_f5_voltaD_mutantes.py:59-61`.
- **D4.** Todas as asserções dos testes 01, 03 e 04 foram preservadas. O teste 01 exige adicionalmente `None` para o dono sintético. `test_validar_diz_o_seu.py:61,75-106`. [nao verificado]

### Mutantes

- `o38_causa_veto_sem_carimbo` — restaurar `motivo_irma = perg.recusa_motivo`. O RED K6 deve falhar na asserção da causa nominal. `validacao.py:1330`, `test_validar_diz_o_desfecho.py:680`.
- Remover o preenchimento dos donos ausentes, substituindo `dict.fromkeys(donos)` por `{}`. O teste 01 deve falhar na comparação da foto. `validacao.py:903`, `test_validar_diz_o_seu.py:61`. [nao verificado]

### Prova

Sintaxe Python dos arquivos conferida em memória. Âncoras dos dois mutantes únicas e substituições compiláveis. `validacao.py:903,1330`.

Suíte, Ruff e morte efetiva dos mutantes [nao verificado]. [nao verificado]

Commit reservado à sessão pela proibição expressa do wrapper (`bin/codex_pergunta.sh:962`).

LEI-AKITA: origem=releitura da causa no agregador (validacao.py::validacoes_que_ficaram), testemunha=erro devolvido pelo materializador no ato, RED=test_RED_o38_causa_da_irma_vetada_sem_carimbo (test_validar_diz_o_desfecho.py:624), quem-mais-le=inline/lote/copiloto/chat, juizes novos=0, padrao=Single Source of Truth

## 20/12 23:22 · sessao e692bbcf5a7b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado 1 | proximo: sessao executar RED, mutante e volta | onde: app/chamados/reconciliador.py:1898

## Cura entregue

- Carga canônica compartilhada por colaborador e janela durante o lote, com descarte ao término. `app/chamados/reconciliador.py:1898`
- Veto posicional recebe a carga previamente realizada e preserva a consulta avulsa. `app/ponto/propositor.py:341`
- Universo apurável, ordenação e atribuição canônica preservados. `app/ponto/turnos.py:3017,3168`

## RED e mutante

Novo teste exige três chamados vivos e exatamente uma carga do juiz. `app/chamados/tests/test_turno_aberto_veto_posicional.py:134`

**Mutante**, substituição literal única em `app/chamados/reconciliador.py:118`.

Antes:

```python
            carga = ler(dias_turnos)
```

Depois:

```python
            carga = None
```

Alvo único e sintaxe conferidos. Morte do mutante, casos funcionais anteriores e tetos 148/224 **[nao verificado]**.

## Catraca medida

Censo AST de 804 arquivos pela função real. `app/core/medida_turno_do_par.py:447`

| Medida | Jan5 | Jan6 |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações | 46 | 46 |
| B1 | 43 | 43 |
| B2 | 164 | 164 |

## Pendência

A varredura `reconciliar_fantasmas` e o desempate da emissão possuem chamadores fora dos quatro arquivos autorizados. Permanecem pendentes a atribuição das consultas residuais e a eventual ampliação do escopo. `app/ponto/management/commands/reconciliar_fantasmas.py:227`, `app/chamados/services/disputa_emissao.py:140`

Sintaxe dos quatro arquivos e `git diff --check` aprovados. Ruff indisponível. Suíte e commit reservados à sessão, conforme as restrições do brief. [nao verificado]

LEI-AKITA: origem=app/ponto/propositor.py::dia_posicional_completo e o laco do chamador em chamados/reconciliador.py, testemunha=a carga de ponto/turnos.py::_carregar_dias_das_batidas (uma por colaborador e janela), RED=ponto/tests/test_selo_chokepoint_escrita.py (3 FICAM 233 > 224 na jan5), quem-mais-le=chamados/reconciliador.py::_tem_turno_aberto e reconciliar_fantasmas, juizes novos=0, padrao=Single Source of Truth

## 20/12 23:12 · sessao 71bacfd3be6f · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

**O50-CELULA-APOS-DESLIGAMENTO — c21, fatia 2/4 construída.**

### Cura

- Predicado cadastral compartilhado no T4.2, com fotografia cadastral por leitura e cache da classificação O66. `app/escala/services/leitor_celula.py:39-66`
- Carregador do dono migrado, preservando a exigência de batida atribuída ao próprio dia. `app/ponto/supra_juiz.py:215-251`
- Elegibilidade e filtro diário da lavra nominal delegados à mesma autoridade. `app/escala/services/previsto_cego.py:127-179`

### RED-CERTO

R1 executado antes da cura, com três falhas de asserção pelas comparações duplicadas. Após a extração, passou. `app/escala/tests/test_o143_batida_sem_vinculo.py:42-60`

Execução local em memória, com o dublê de `Q` existente:

- R1 e os 15 testes O66 passaram. [nao verificado]
- A asserção material FND passou. [nao verificado]
- Os quatro arquivos passaram pela compilação em memória.

A integração Django, o Ruff e os resultados de R2–R7 estão **[nao verificado]** por indisponibilidade das dependências locais e pela restrição de acesso ao banco.

### Mutantes para o portão final

| Mutante | Alteração | Selo |
|---|---|---|
| M1 | Restaurar predicado inline no supra-juiz | R1, teste:42 | [nao verificado]
| M2 | Restaurar comparação da elegibilidade com hoje | R1, teste:42 | [nao verificado]
| M3 | Restaurar comparação direta do dia da batida | R1, teste:42 | [nao verificado]
| M4 | Retornar `True` sem consultar `esta_desligado` | R3, teste:300 | [nao verificado]
| M5 | Trocar `>` por `>=` na autoridade | R2, teste:287 | [nao verificado]
| M6 | Substituir a consulta pura pelo julgamento completo `_fora` na seleção | R7, teste:1013 | [nao verificado]
| M7 | Usar a classe global posterior como prova de batida própria | R4 e R5, teste:388,419 | [nao verificado]

As referências da coluna selo pertencem a `app/escala/tests/test_o143_batida_sem_vinculo.py`. Execução dos mutantes reservada ao portão final, conforme `app/docs/CORTES.md:755`. Resultado **[nao verificado]**.

### Censo D6

| Consumidor | Autoridade conferida |
|---|---|
| Cartório | `app/ponto/services/cartorio.py:1302,1336` |
| Dia pago | `app/ponto/services/dia_pago.py:477` |
| Fábrica da pauta | `app/chamados/services/fabrica_da_celula.py:416-422` |
| Comandos | `app/ponto/management/commands/supra_juiz.py:155`, `app/ponto/management/commands/emitir_furo_retroativo.py:79` |
| E6 | `app/ponto/management/commands/e6_oraculo.py:199` |
| Carregadores da lista | `app/escala/services/cadastro_realidade.py:202,1358` |

LEI-AKITA: origem=app/escala/services/leitor_celula.py::_fora, testemunha=colaboradores.services.desligamento.esta_desligado, RED=app/escala/tests/test_o143_batida_sem_vinculo.py, quem-mais-le=censo D6, juizes novos=0, padrao=Single Source of Truth

**Entrega ao Code para certificação independente.**

## 20/12 23:01 · sessao 5b20dd5f4118 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: unificar na autoridade T4.2 o predicado de dia posterior ao desligamento efetivado, preparando o previsto zero e o nascimento protegido | proximo: construtor_c21 | onde: app/escala/services/leitor_celula.py:38

## 1. O que a fatia 1/4 efetivamente entregou

**DECIDIDO PELA LEI L-002, L-099 e LEI-AKITA 9 — conservar a entrega ao DP e prosseguir pelo juiz existente | contestavel.** `app/docs/LEIS.md:60,124`; `CLAUDE.md:30-32`.

O contrato vigente contém quatro exigências e prevê expressamente quatro fatias de redesenho. `app/docs/CORTES.md:883-889`; `app/docs/BACKLOG.md:1514`.

### As oito classes

| Classe da c15 | Situação na cópia a00c91802 e prova |
|---|---|
| **1. Fotografia decisória desatualizada** | **Parcialmente protegida por código existente.** O Resolver relê empresa e situação sob C, mas a releitura ainda carece de `data_demissao`. O regenerador continua tomando C condicionalmente à existência de cobrança. Faltam a proteção da decisão de escrita posterior à demissão e seus selos. `app/ponto/services/veredito_celula.py:368-386`; `app/chamados/services/trava_do_colaborador.py:135-151`; `app/ponto/portas/celula.py:248-282,341-357`. |
| **2. Inversão de travas** | **Pendente para a introdução do nascimento protegido.** O calendário percorre escritores num atomic exterior, o template regenera antes do suplemento e este trava células. A ordem coletiva dos colaboradores já tem autoridade própria. `app/escala/views.py:627-659`; `app/escala/services/cadastro_tipo.py:312-373`; `app/ponto/services/cadastro_futuro.py:52-66`; `app/chamados/models.py:3274-3306`. |
| **3. Competência exportada** | **Protegida no encaminhamento ao DP.** A fábrica escreve pauta, inclusive quando a lavra identifica fato em competência entregue. O teste compara integralmente o acervo. A futura exceção de nascimento ainda precisa da guarda, pois o gerador ordinário cria células e completa DNA pelo vínculo vigente. `app/chamados/services/fabrica_da_celula.py:413-445`; `app/escala/tests/test_o143_batida_sem_vinculo.py:649-668`; `app/ponto/portas/celula.py:1453-1494`. |
| **4. Universo incompleto do DP** | **Coberta.** A seleção nominal inclui empresas inativas e desligados isentos. Os desligados percorrem ramo próprio, com batida atribuída ao dia, inclusive fora das competências abertas e com vínculo vigente. `app/escala/services/previsto_cego.py:137-178,182-205`. |
| **5. Classificação monetária indevida** | **Pendente.** O nascimento excepcional ainda inexiste. O motor usa a resposta negativa de trabalho na classificação de FT, enquanto A8/A2 podem comprometer a certeza da escala inteira. `app/ponto/portas/celula.py:1435-1473`; `app/ponto/motor_calculo_v2.py:2729-2778`; `app/ponto/services/esmeril_espelho.py:81-91,122-132`; `app/escala/services/escala_certa.py:35-51`. |
| **6. Aviso falso de adiamento** | **Regressão a prevenir.** O adiamento excepcional da c15 ainda inexiste nesta base. O wizard conserva a transformação de recusas com dias positivos em aviso de competência lavrada. `app/escala/views_wizard.py:119-126`; `app/ponto/portas/celula.py:471-477`. |
| **7. Geradora apagada e DNA órfão** | **Pendente.** Desfazer e restaurar snapshot podem apagar a geradora de célula automática. A FK usa `SET_NULL`, enquanto o DNA permanece congelado. A cura geral possui dona cadastrada. `app/colaboradores/services/vinculo.py:1053-1073,1168-1177`; `app/escala/models.py:1850-1858`; `app/docs/BACKLOG.md:2874`. |
| **8. Segundo juiz do dono** | **Coberta quanto à decisão de dono.** O carregador entrega `data_desligamento_com_batida` ao juiz, que dá precedência ao CADASTRO. A C14 e a lista consomem sua resposta. Resta F1, a duplicação do predicado temporal que alimenta essa autoridade. `app/ponto/supra_juiz.py:215-248`; `app/ponto/management/commands/e6_oraculo.py:100-115,195-213`; `app/escala/services/previsto_cego.py:162-170`; `app/escala/services/cadastro_realidade.py:1384-1403`. |

Portanto, as classes **4 e 8 são as entregas materiais da fatia 1/4**, com proteção da classe 3 no caminho específico da pauta. As demais obrigações continuam distribuídas pelos escritores e leitores da célula citados acima.

### As quatro exigências do aval

| Exigência | Situação |
|---|---|
| **1. Célula somente no dia da batida própria posterior** | **Pendente.** A geração automática e a edição ainda podem materializar célula pela vigência, independentemente desse fato. `app/ponto/portas/celula.py:341-348,726-750,1453-1473`. |
| **2. Previsto zero** | **Parcial.** O leitor T4.1 já apresenta zero em `fora_vinculo`. A autoridade de trabalho ainda devolve `cel.trabalha` ou o cálculo aritmético, consumido pelo previsto. Vínculos posteriores sobrevivem ao desligamento. `app/escala/services/leitor_celula.py:517-523`; `app/escala/models.py:1234-1243`; `app/escala/utils.py:2421-2436`; `app/colaboradores/services/vinculo.py:883-893`. |
| **3. Sem cobrança, fato preservado e O66 respeitada** | **Parcial.** O cartório já exclui desligados da emissão de cobrança. O66 conserva seus vereditos e a O143 encaminha o fato. Falta certificar a futura célula posterior perante esses contratos e a classificação monetária. `app/ponto/services/cartorio.py:2089-2090,2155`; `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`; `app/chamados/services/fabrica_da_celula.py:413-445`. |
| **4. C14 e pauta DP com prazo** | **Cumprida no código.** O comando lavra a relação nominal, a fábrica revalida o fato sob trava e a porta proprietária cria ou complementa a pauta com prazo e trilha. A lista reconsulta o fato atual. `app/escala/management/commands/lavrar_previsto_cego.py:34-88`; `app/chamados/services/fabrica_da_celula.py:413-445`; `app/pautas/services.py:215-230`; `app/escala/services/cadastro_realidade.py:1342-1403`. |

A certificação independente da execução dos testes e mutantes está [nao verificado]. [nao verificado]

## 2. As três fatias restantes

Proponho a seguinte ordem por dependência de código, dentro do teto de quatro fatias registrado no BACKLOG. `app/docs/BACKLOG.md:1514`; `app/docs/CORTES.md:863,922`.

| Fatia | Escopo e critério de pouso | [nao verificado]
|---|---|
| **2/4 — Autoridade do posterior** | Eliminar F1, extraindo do T4.2 o predicado cadastral compartilhado e migrando seus consumidores. Pouso independente, com identidade das respostas de negócio e preservação dos tetos de consultas. `app/escala/services/leitor_celula.py:38-67`; `app/ponto/supra_juiz.py:225-248`; `app/escala/services/previsto_cego.py:149-170`. |
| **3/4 — Semântica do dia posterior e previsto zero** | Cumprir o item 2 e preparar o item 3. Tratar o dia posterior na autoridade do previsto, preservar o passivo, certificar O66 e impedir que o estado posterior produza FT artificial ou contamine A8/A2. `app/docs/CORTES.md:884-885`; `app/escala/models.py:1216-1280`; `app/ponto/services/esmeril_espelho.py:81-132`; `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`. |
| **4/4 — Nascimento e proteção da escrita** | Cumprir o item 1 pelas portas existentes, com batida própria atribuída, proteção da lavra, concorrência, edição, regeneração, integridade referencial, avisos verdadeiros e certificação final dos quatro itens. `app/docs/CORTES.md:883-889`; `app/ponto/portas/celula.py:248-357,726-758,1341-1367,1453-1494`. |

A semântica precisa preceder o nascimento. Uma célula futura com `trabalha=False`, mesmo sem geradora, pode continuar encontrando vínculo vigente e alcançar o ramo de FT. `app/escala/alimentacao.py:282-298`; `app/ponto/motor_calculo_v2.py:2729-2778`.

### F1 — o corte exato da 2/4

Existem três manifestações da mesma decisão cadastral:

- **Autoridade:** `_fora`, que combina data posterior e desligamento efetivado. `app/escala/services/leitor_celula.py:38-59`.
- **Cópia no carregador:** `_insumos_do_vinculo`, que deriva `apos_demissao` e depois escolhe entre essa variável e a resposta T4.2. `app/ponto/supra_juiz.py:229-230,244-248`.
- **Cópias na seleção nominal:** a elegibilidade até hoje e o filtro do dia da batida. `app/escala/services/previsto_cego.py:149-150,161-170`.

A extração deve fornecer uma resposta cadastral pura, reutilizada pelo próprio `_fora`. Chamar o julgamento completo para cada candidato acrescentaria a consulta de existência de batidas que hoje pertence à classificação T4.2. `app/escala/services/leitor_celula.py:50-57`; `app/escala/tests/test_o143_batida_sem_vinculo.py:873-892`.

Há duas perguntas com universos distintos que precisam ser preservados:

- O cadastro determina se o dia é posterior ao desligamento efetivado. `app/colaboradores/services/desligamento.py:27-41`; `app/escala/services/leitor_celula.py:45-50`.
- A O66 julga a classe do passivo considerando a existência de batida posterior, inclusive em outro dia. A entrega C14 exige batida atribuída àquela data específica. `app/chamados/tests/test_o66_classe_c_memoria.py:283-298`; `app/ponto/supra_juiz.py:231-243`.

A questão da saída noturna interpretada pela meia-noite civil permanece para a certificação semântica da 3/4, pela L-085 e pelo contrato da O66. `app/docs/LEIS.md:119`; `app/escala/services/leitor_celula.py:54-57`; `app/escala/tests/test_o143_batida_sem_vinculo.py:697-713`.

### Destino integral das filas x_3 e x_4

| Fila | Destino |
|---|---|
| x_3 F1 | **2/4**, unificação obrigatória da autoridade. `app/ponto/supra_juiz.py:229-248`. |
| x_3 F2 e x_4 item 1 | Diagnóstico anterior sobrescrito e fechamento pela apresentação anterior. DP/ESMERIL. A trilha conserva o texto anterior. `app/chamados/services/fabrica_da_celula.py:338-370`; `app/pautas/services.py:224-228,274-293`. |
| x_3 F3 e x_4 item 2 | Pauta residual após reativação ou retração. DP/ESMERIL. A C14 já retira o fato superado. `app/escala/services/cadastro_realidade.py:1365-1379`; `app/escala/management/commands/lavrar_previsto_cego.py:60-64`. |
| x_4 item 3 | Reacender leitura quando muda o diagnóstico. Saldo da pauta. `app/pautas/services.py:224-228,400-413`. |
| x_3 F4 e x_4 item 5 | Medição de desempenho da O143-SALDO. Conservar os selos de consultas na 2/4. `app/docs/BACKLOG.md:3371`; `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438,873-892`. |
| x_3 F5 | Inclusão intencional do desligado isento. Fato individual ao DP pela L-099. `app/escala/services/previsto_cego.py:192-195`; `app/docs/LEIS.md:124`. |
| x_3 F6 | Relógios da lavra e da revalidação sob trava. ESMERIL, mediante medição. `app/escala/management/commands/lavrar_previsto_cego.py:36-39`; `app/chamados/services/fabrica_da_celula.py:389-394,413-422`. |
| x_3 F7 e x_4 itens 4 e 7 | Nomenclatura e aperfeiçoamento do selo na dona da pauta. `app/pautas/services.py:215-230`; `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:206-265`. |
| x_4 item 6 | Recuperar certificação dos oito mutantes da c17 no portão final da cadeia. Certificação [nao verificado]. `app/docs/CORTES.md:755`. |
| x_4 item 8 | Hipótese de alteração concorrente do prazo causando duas pautas vivas. Saldo da pauta, produtor distinto [nao verificado]. `app/pautas/services.py:224-230`; `app/chamados/services/fabrica_da_celula.py:437-445`. |

### Dependências das fatias 3/4 e 4/4

- A regra geral de exclusão de geradora pertence à **SETNULL-ORFA-DNA**. A 4/4 deve proteger especificamente seu passivo. `app/docs/BACKLOG.md:2874`.
- A generalização da guarda da lavra e do protocolo de permuta pertence à **O10-B-FILA** e à **O10-D-PERMUTA-RECIPROCA**. As travas que a O50 introduzir precisam ser corretas desde seu nascimento. `app/docs/BACKLOG.md:2811-2812`; `CLAUDE.md:24-25,162-169`.
- Eventual mudança da autoridade de turno do motor segue a **DIA-DA-BATIDA-JUIZ-UNICO**, com o aval específico exigido para o motor. `app/docs/BACKLOG.md:1930`; `app/docs/CORTES.md:863`; `CLAUDE.md:119`.
- O encerramento geral de vínculos futuros permanece na **O50-DESLIGAR-ENCERRA-TUDO**. `app/docs/BACKLOG.md:1513`.
- A aplicação sobre o estoque histórico requer DIFF e autorização própria. `app/docs/BACKLOG.md:1514`; `app/docs/CORTES.md:887-889`.

## 3. ENTRADA-DE-OBRA da 2/4

Aplico também a revisão por obra da ENTRADA-COM-APETITE-V2, que nomeia expressamente a O50 como primeira revisão. `app/docs/CORTES.md:922`.

| Pergunta | Resposta |
|---|---|
| **JÁ FAZ OU É PRODUÇÃO?** | A resposta cadastral já existe e suas cópias são equivalentes no código lido. A pendência é estrutural, diretamente respondida pela L-002. `app/escala/services/leitor_celula.py:45-59`; `app/ponto/supra_juiz.py:229-230`; `app/docs/LEIS.md:60`. |
| **QUANTO AFETA?** | Colaboradores, dias e minutos que mudariam de resposta especificamente pelo F1 [nao verificado]. A identidade das respostas constitui a propriedade esperada da migração. `app/docs/LEIS.md:138`. |
| **CABE NA ORIGEM?** | Sim. Extração na autoridade T4.2 e substituição das cópias. Os fatos individuais continuam na C14 e na pauta existente. `app/escala/services/leitor_celula.py:38-67`; `app/docs/LEIS.md:59-60,124`. |
| **DEPENDE DE JUIZ EM OBRA?** | A extração cadastral utiliza T4.2 e `esta_desligado`, ambos existentes. A autoridade de atribuição de batidas é consumida pela carga atual. `app/colaboradores/services/desligamento.py:27-55`; `app/ponto/supra_juiz.py:231-243`; `app/docs/CORTES.md:596,863`. |
| **APETITE** | Quatro fatias no total, conforme o redesenho registrado. A 2/4 deve encerrar a duplicação, preservando o orçamento restante para semântica e escrita. `app/docs/BACKLOG.md:1514`; `app/docs/CORTES.md:922`. |

**Medidas disponíveis para orientar as fatias seguintes**

| Universo | Colaboradores | Dias/células | Fonte |
|---|---:|---:|---|
| Batida posterior, competência 10 | 4 | [nao verificado] | `app/docs/CORTES.md:922` |
| Batida posterior, competência 11 | 2 | [nao verificado] | `app/docs/CORTES.md:922` |
| Batida posterior, competência 12 | 1 | [nao verificado] | `app/docs/CORTES.md:922` |
| Opção (b), sonda c4 | 1 | 25 anteriores, zero na corrente | `app/docs/CORTES.md:887` |
| Estoque com `trabalha=True`, 11/11 | 108 | 2.546 células | `app/docs/BACKLOG.md:1514` |
| Estoque posterior total, 11/11 | [nao verificado] | 4.811 células | `app/docs/BACKLOG.md:1514` |

Os fatos individuais das competências 10–12 já têm saída simples adequada, a lista do DP entregue pela 1/4. Dinheiro exportado errado, incidência contemporânea do previsto positivo e necessidade quantitativa do nascimento excepcional [nao verificado]. `app/docs/CORTES.md:752,886-889,922`.

**Parecer da entrada:** admitir a 2/4 como redução estrutural na própria origem da obra existente. As fatias 3/4 e 4/4 ficam sujeitas à medição por classe antes do respectivo construtor. A medida histórica sustenta a investigação do previsto positivo. `app/docs/CORTES.md:752,759,887,922`.

## 4. BRIEF pronto para colar

PAPEL: construir

OBRA: O50-CELULA-APOS-DESLIGAMENTO, volta 21, fatia 2/4 do redesenho — autoridade única do dia posterior ao desligamento efetivado.

BASE: a00c91802ef36ad4c57c48f06ceb86374e064a64 (hash fornecido, identidade Git independente [nao verificado]).

ARQUIVOS: app/escala/services/leitor_celula.py app/ponto/supra_juiz.py app/escala/services/previsto_cego.py app/escala/tests/test_o143_batida_sem_vinculo.py

Selos existentes: app/chamados/tests/test_o66_classe_c_memoria.py app/ponto/tests/test_fnd_pergunta_a_juiza.py. Preservar as asserções materiais. `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`; `app/ponto/tests/test_fnd_pergunta_a_juiza.py:210-226`.

Perguntas de lei: 0. A L-002 e o contrato vigente respondem à duplicação. `app/docs/LEIS.md:60,140`; `app/docs/CORTES.md:883-886`.

### O FATO

O F1 da c20 continua na base. O T4.2 responde se o dia é posterior ao desligamento efetivado, mas o carregador do dono e a seleção nominal reconstruíram essa decisão. `app/escala/services/leitor_celula.py:45-59`; `app/ponto/supra_juiz.py:229-248`; `app/escala/services/previsto_cego.py:149-170`.

Comece pelos recortes abaixo e explore só o que faltar, conforme `app/docs/CORTES.md:868`.

**Recorte A — app/escala/services/leitor_celula.py:43-59**

```python
def julgar(data, ata):
    nonlocal classe_posterior
    if demissao is not None and data > demissao:
        if classe_posterior is None:
            from colaboradores.services.desligamento import esta_desligado

            classe_posterior = ClasseVinculo.DENTRO
            if esta_desligado(colab):
                from django.utils import timezone
                from ponto.turnos import batidas_apuraveis

                inicio = timezone.make_aware(
                    _dt.datetime.combine(demissao + _dt.timedelta(days=1), _dt.time.min))
                classe_posterior = (ClasseVinculo.POS_DEMISSAO_DP if batidas_apuraveis(colab, inicio).exists()
                                   else ClasseVinculo.POS_DEMISSAO_CURA)
        if classe_posterior.apos_demissao:
            return classe_posterior
```

**Recorte B — app/ponto/supra_juiz.py:229-230,244-248**

```python
apos_demissao = (colaborador.data_demissao is not None and data > colaborador.data_demissao
                 and esta_desligado(colaborador))
```

```python
if ec is None:
    return dict(insumos, folga_nao_definida=False, sem_vinculo_no_dia=True,
                sem_vinculo_em_dia_de_trabalho=bool(celula is not None and celula.trabalha
                                                   and not (apos_demissao if colaborador is not None
                                                            else julgar_vinculo(data, celula.ata).apos_demissao)))
```

**Recorte C — app/escala/services/previsto_cego.py:149-150,165-168**

```python
desligados = [c for c in colabs if esta_desligado(c) and c.data_demissao is not None
              and c.data_demissao < hoje and c.pk not in afastados]
```

```python
for dia, marcas in sorted(por_dia.items()):
    if not terceira[0] <= dia <= min(hoje, corrente[1]) or dia <= colab.data_demissao:
        continue
    dono = dono_da_divergencia(marcas, False, **cadastro(dia))
```

### DECISÕES

**D1. Fonte.** Expôr pelo próprio `leitor_celula.py` o predicado cadastral hoje embutido em `_fora`, utilizando `esta_desligado`. A resposta é verdadeira quando existe data de demissão, o desligamento foi efetivado e o dia é estritamente posterior à demissão. Preservar a fotografia cadastral por leitura. `app/escala/services/leitor_celula.py:38-67`; `app/colaboradores/services/desligamento.py:27-41`.

**D2. Consulta pura.** O predicado compartilhado utiliza os dados cadastrais já carregados. O julgamento das classes `POS_DEMISSAO_CURA` e `POS_DEMISSAO_DP`, incluindo seu cache, permanece no T4.2. `app/escala/services/leitor_celula.py:38-59`.

**D3. Migração do carregador.** Consumir a autoridade compartilhada em `_insumos_do_vinculo`. Preservar a composição de todos os insumos, inclusive o protesto de trabalho sem vínculo e o fato atribuído ao dia. `app/ponto/supra_juiz.py:215-253`.

**D4. Migração da lavra nominal.** Consumir o mesmo predicado na elegibilidade dos desligados e no filtro dos dias. Preservar as três competências, os limites de hoje, as exclusões ordinárias e a exceção de entrega ao DP. `app/escala/services/previsto_cego.py:137-205`.

**D5. O66 e C14.** Preservar a distinção entre a classe do passivo julgada pelo T4.2 e a presença de batida própria atribuída ao dia que alimenta a C14. `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`; `app/ponto/supra_juiz.py:231-243`.

**D6. Censo dos leitores.** Conferir o cartório, `dia_pago`, fábrica da pauta, comandos `supra_juiz`, `emitir_furo_retroativo`, E6 e os dois carregadores da lista. `app/ponto/services/cartorio.py:1302,1336`; `app/ponto/services/dia_pago.py:477`; `app/chamados/services/fabrica_da_celula.py:416`; `app/ponto/management/commands/supra_juiz.py:155`; `app/ponto/management/commands/emitir_furo_retroativo.py:79`; `app/ponto/management/commands/e6_oraculo.py:199`; `app/escala/services/cadastro_realidade.py:202,1358`.

**D7. Limite.** O pouso desta fatia conserva valores, células, DNA, atas, fechamentos, pautas e vereditos. A semântica de previsto zero e a proteção dos escritores

[truncado em 20000 de 24466 caracteres]

## 20/12 22:58 · sessao 09f8caf7e4ee · - · - · origem=Ronald (tmux)

**Classe 5 e itens 2–3 do aval**

- **Previsto zero parcialmente existente.** O leitor T4.1 entrega previsto zero para `fora_vinculo`, inclusive após desligamento efetivado. Porém `eh_dia_trabalho` continua lendo `cel.trabalha` ou o cálculo aritmético, e `minutos_previstos_do_dia` consulta essa resposta. Vínculo futuro conservado pelo desligamento pode produzir previsto positivo. `app/escala/services/leitor_celula.py:517-523`, `app/escala/models.py:1234-1243`, `app/escala/utils.py:2421-2436`, `app/colaboradores/services/vinculo.py:883-893`.
- **Sem cobrança já protegido nas portas existentes.** O cartório exclui desligados dos dois portões de emissão, enquanto O66 continua julgando o veredito. `app/ponto/services/cartorio.py:2089-2090,2155`, `app/chamados/tests/test_o66_classe_c_memoria.py:283-317`.
- **O66 deve conservar seu alcance global.** Batida apurável em OUTRO dia posterior exige `POS_DEMISSAO_DP`, inclusive para célula sem batida própria. Retração da única batida posterior devolve `POS_DEMISSAO_CURA`. Os selos exigem também preservar acervo entregue. `app/chamados/tests/test_o66_classe_c_memoria.py:283-298,394-417`.
- **Permanece divergência temporal.** `_fora` verifica existência desde meia-noite civil, sem limite `ate`. A C14 já usa o dia atribuído e contempla o controle do último turno noturno. Corrigir a classe global exigiria manter abrangência O66, com batida posterior distante, e incluir RED de saída noturna atribuída à demissão. `app/escala/services/leitor_celula.py:38-67`, `app/escala/tests/test_o143_batida_sem_vinculo.py:697-713`, `app/ponto/turnos.py:2992-3024,3380-3383`.
- **Classe 5 ainda pendente.** `False` significa folga e `None` significa limbo que cobra. O motor interpreta `False` como FT. O esmeril classifica três células negativas com turno e duas batidas em A8/A2, contaminando a certeza da escala na competência inteira. Essa certeza decide a rubrica FT ou horas trabalhadas. `app/escala/models.py:1844-1847`, `app/ponto/motor_calculo_v2.py:2729-2753,2776-2778`, `app/ponto/services/esmeril_espelho.py:81-91,122-132`, `app/escala/services/escala_certa.py:35-51`, `app/ponto/calculador/regras.py:398-454`, `app/ponto/services/fechamento.py:1222-1251`.

A geração excepcional ainda está ausente. A geração ordinária percorre vínculos, calcula trabalho e nomeia uma geradora. `app/ponto/portas/celula.py:1435-1473`.

**Corte de dependência:** unificação do predicado posterior pela autoridade T4.2 pode pousar primeiro. A semântica de previsto e classificação deve estar pronta antes de habilitar nascimento excepcional, pois uma nova célula com `trabalha=False` e sem geradora ainda pode ser interpretada como folga de vínculo futuro. `app/escala/alimentacao.py:282-298`, `app/ponto/motor_calculo_v2.py:2729-2753`.

**RED da classe 5:** competência 12, demissão 30/11, folga legítima trabalhada 29/11, vínculo futuro e três dias posteriores com par e célula negativa. Exigir que os fatos posteriores não alimentem A8/A2 nem retirem a FT legítima anterior. Controlar janela HE inaplicável, autorizada e ativa sem autorização. Usar fechamento real pelo precedente existente. `app/escala/tests/test_escala_certa_deterministica.py:19-47,73-88`, `app/ponto/motor_calculo_v2.py:1620-1642,1655-1675`. Rubrica monetária específica do próprio fato posterior, impacto produtivo e execução dos testes [nao verificado].

## 20/12 22:57 · sessao cc30c5c34643 · - · - · origem=Ronald (tmux)

- **Classe 1 — parcialmente coberta.** O Resolver já relê empresa e situação sob a trava, mas a função compartilhada ainda não relê `data_demissao`. O regenerador continua lendo a lavra antes do atomic e adquirindo a trava do colaborador somente quando existe cobrança. `app/ponto/services/veredito_celula.py:367-386`; `app/chamados/services/trava_do_colaborador.py:135-151`; `app/ponto/portas/celula.py:248-282,341-357`.
- **Classe 2 — pendente para a construção do nascimento.** A ordem global admite travar todo o conjunto de colaboradores. O calendário e o template ainda percorrem escritores sucessivamente, enquanto o suplemento trava células antes da regeneração. A inversão específica introduzida pela c15 precisa ser evitada quando a proteção O50 for acrescentada. `app/chamados/models.py:3274-3306`; `app/escala/views.py:627-659`; `app/escala/services/cadastro_tipo.py:312-373`; `app/ponto/services/cadastro_futuro.py:52-66`.
- **Classe 3 — pendente.** A regeneração consulta a lavra. O gerador ordinário cria células por vigência e completa DNA nulo sem consultar essa guarda. `app/ponto/portas/celula.py:248-251,1453-1494`. A exceção O50 deverá consultar o juiz existente da entrega e do holerite. `app/folha/export.py:709-740`.
- **Classe 6 — evitar regressão.** O adiamento excepcional da c15 ainda inexiste. O wizard transforma toda contagem positiva de recusas em dias lavrados, portanto deverá propagar o motivo verdadeiro quando nascer a recusa O50. `app/escala/views_wizard.py:119-126`; `app/ponto/portas/celula.py:471-477`.
- **Classe 7 — pendente.** Desfazer ajuste e restaurar snapshot recusam apenas a exclusão de geradora referenciada por célula editada. A geradora de célula automática pode ser apagada, deixando o DNA congelado sem referência. `app/colaboradores/services/vinculo.py:1053-1073,1168-1177`; `app/escala/models.py:1850-1858`.
- **Exigência 1 — pendente.** O nascimento automático e a edição humana dependem de vigência, sem autoridade que restrinja os dias posteriores ao desligamento às batidas próprias apuráveis. `app/ponto/portas/celula.py:341-348,726-750,1453-1473`. O desligamento mantém vínculos iniciados posteriormente como ocorrência cadastral. `app/colaboradores/services/vinculo.py:883-893`.

Na futura fatia de nascimento e proteção, incluir RED pelas portas reais de cron, regeneração, edição e reversão, com vínculo futuro sobrevivente, desligamento intercalado, dia com e sem batida, último turno noturno, entrega concorrente nas duas ordens e competência trancada. O Resolver chama o gerador já sob C quando existe pergunta aberta e falta célula, circunstância essencial para preservar a ordem das travas. `app/ponto/services/veredito_celula.py:368-369,516-524`; `app/ponto/portas/celula.py:1341-1367`; `app/ponto/management/commands/aplicar_col900.py:174-189`.

Execução dos REDs e incidência produtiva [nao verificado]. Nenhum arquivo alterado.

## 20/12 22:57 · sessao 3c3dee7f1ed5 · - · - · origem=Ronald (tmux)

**Classes 4 e 8 e exigência 4 cobertas pela fatia 1/4.** A lavra encaminha o fato à fábrica existente, que confirma a batida apurável sob trava, encaminha ao DP, atribui prazo e preserva a identidade da pauta viva. A lista consulta o dono pelo juiz existente. `app/escala/management/commands/lavrar_previsto_cego.py:34-88`, `app/chamados/services/fabrica_da_celula.py:413-445`, `app/escala/services/cadastro_realidade.py:1342-1403`, `app/ponto/management/commands/e6_oraculo.py:100-115,195-213`.

Os selos cobrem desligados com e sem vínculo, isentos, empresa inativa, competência entregue e trancada, retração, último turno noturno, reativação e idempotência. `app/escala/tests/test_o143_batida_sem_vinculo.py:252-318,649-734`.

**Destino das filas**

- F1 pertence à fatia 2/4, conforme a autoridade temporal já existente.
- F2 e F3, juntamente com x4.1–3, são saldos de diagnóstico e atendimento ao DP. `app/chamados/services/fabrica_da_celula.py:338-370,435-445`, `app/pautas/services.py:224-230,274-293`, `app/escala/services/cadastro_realidade.py:1365-1379`.
- F4 e x4.5 pertencem à medição de desempenho da O143/ESMERIL. Existem selos de consultas constantes para lista e nominal em uma empresa. `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438,873-892`.
- F5 é inclusão intencional do desligado isento. Eventual irregularidade cadastral cabe ao DP. `app/escala/tests/test_o143_batida_sem_vinculo.py:261-269`.
- F6 pertence ao ESMERIL. A lavra captura seu relógio e a fábrica revalida sob trava com outro instante. `app/escala/management/commands/lavrar_previsto_cego.py:36-39`, `app/chamados/services/fabrica_da_celula.py:389-394,413-422`.
- F7 e x4.4,7 são nomenclatura e cobertura estrutural na dona da pauta. `app/pautas/services.py:215-230`, `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:206-265`.
- x4.6 é certificação pendente para o portão final da cadeia [nao verificado].
- x4.8 continua registrado na dona da pauta. A única escrita produtiva de prazo localizada é a complementação; existência de outra porta concorrente [nao verificado]. `app/pautas/services.py:216-230`, `app/pautas/urls.py:7-15`.

Impacto individual das filas, dias afetados e incidência dos contraexemplos em produção [nao verificado]. Nenhum arquivo alterado.

## 20/12 22:57 · sessao fe2fa74a1b92 · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e volta dz14 | onde: app/chamados/services/validacao.py:900

### Cura

- **D1.** A foto `motivos_no_ato` agora usa `objects.get(pk=pk)`, leitura comum ao ORM e aos dublês existentes. `validacao.py:900`, `test_saida_noturna_c45_sem_banco.py:89`, `test_resolver_f1a.py:48`.
- **D2.** O RED esperava o texto técnico do K6 após sua tradução pelo catálogo. Agora exige a causa nominal na entrada do formatador e a mensagem traduzida no recibo, preservando as asserções anteriores. `catalogo/recusa.py:54`, `test_validar_diz_o_desfecho.py:679-694`.
- **D3.** O mutante `o38_causa_veto_sem_carimbo` restaura a leitura incondicional de `perg.recusa_motivo`. Deve falhar na asserção da causa nominal, linha 680. Âncora única e sintaxe conferidas. Morte efetiva [nao verificado].

### Prova

Sintaxe conferida nos dois arquivos alterados. Suíte e mutante reservados ao Code. Ruff indisponível [nao verificado]. [nao verificado]

Commit reservado à sessão pela proibição expressa do wrapper. [nao verificado]

LEI-AKITA: origem=releitura da causa no agregador (validacao.py::validacoes_que_ficaram), testemunha=erro devolvido pelo materializador no ato, RED=test_RED_o38_causa_da_irma_vetada_sem_carimbo (test_validar_diz_o_desfecho.py:624), quem-mais-le=inline/lote/copiloto/chat, juizes novos=0, padrao=Single Source of Truth

_5989 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
