# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 01:53** · publicado em **27/12/2026 01:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 27/12 01:47 · sessao 8ce6346a5c35 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes, suite inteira e opus final | onde: app/escala/models.py:55,1052

### Decisões

- **V-1** — Corrigido o desconto da pausa na soma nominal dos dias próprios. Testes em `app/escala/tests/test_carga_do_tipo.py:36,211`. Cura em `app/escala/models.py:1052`.
- **V-2** — Folgas insuficientes exigem motivo mesmo com horas indeterminadas. Testes de julgamento, criação, edição, filtro e contador em `app/escala/tests/test_carga_do_tipo.py:90,218,237` e `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939`.
- **V-3** — Fonte documental incluída no inventário. `bin/sombra_regras_pessoais.py:100`. Teste em `app/core/tests/test_carga_semanal.py:470`.
- **V-4** — Retirado `TypeError` da captura de exceções. Teste em `app/escala/tests/test_carga_do_tipo.py:141`. Cura em `app/escala/models.py:1056`.
- **V-5** — Acrescentada cobertura noturna de 40h00 por duração e 35h00 por janela, ambas com duas folgas. `app/escala/tests/test_carga_do_tipo.py:62`.

### REDs e mutantes

| Regra | Mordida esperada na BASE |
|---|---|
| V-1 | O sábado de 4h perde 60 min, e o de 5h perde 60 min em vez de 15. O caso do laudo soma 42h e salva sem motivo. `app/escala/tests/test_carga_do_tipo.py:36,211` |
| V-2 | Criação e edição passam sem motivo. Na lista normal, o contador de afetados fica zerado. No filtro, o tipo desaparece. `app/escala/tests/test_carga_do_tipo.py:218,237`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939` |
| V-3 | A fonte sintética permanece legível e falha na expressão de texto mascarado. `app/core/tests/test_carga_semanal.py:477` |
| V-4 | O `TypeError` interno plantado é capturado e convertido em horário inválido. `app/escala/tests/test_carga_do_tipo.py:141` |

Defeitos a plantar:

- **V-1** — Trocar `intervalo = min(intervalo, piso_intervalo_art71(bruto))` por `intervalo = intervalo`. `app/escala/models.py:1055`.
- **V-2** — Trocar `JulgamentoCarga(True, True, texto, medivel=False)` por `JulgamentoCarga(False, False, texto, medivel=False)`. `app/escala/models.py:64`.
- **V-3** — Trocar `('fonte', 'motivo')` por `('motivo',)`. `bin/sombra_regras_pessoais.py:100`.
- **V-4** — Trocar `except (ValueError, AttributeError, IndexError, OverflowError)` por `except (ValueError, TypeError, AttributeError, IndexError, OverflowError)`. `app/escala/models.py:1056`.

V-5 é cobertura prevista para passar na BASE. Resultado efetivo dos REDs, mutantes e testes [nao verificado]. [nao verificado]

### V-4 — Exceções

| Exceção | Valor de cadastro que a produz |
|---|---|
| `ValueError` | HPD com `hi='hora:00'`. `app/escala/models.py:270` |
| `AttributeError` | HPD `{'0': 'ilegível'}`. `app/escala/models.py:392` |
| `IndexError` | HPD com `hi='07'`. `app/escala/models.py:277` |
| `OverflowError` | HPD com `hi='2147483648:00'`. `app/escala/models.py:277` |

`TypeError` foi retirado porque os horários HPD passam por conversão textual, a duração é um campo inteiro e o escritor a converte antes da soma. `app/escala/models.py:166,270`, `app/escala/services/cadastro_tipo.py:249`. Os valores ilegíveis estão cobertos em `app/escala/tests/test_carga_do_tipo.py:115,127`.

### V-3 — Execução do RED

O selo de host menciona exclusivamente `bin/deploy.sh` entre os itens da LISTA FECHADA, o que proíbe sua alteração nesta volta. `bin/tests/test_inventario_pessoal_no_commit.sh:7`, `bin/codex_pergunta.sh:352-357`.

O teste alternativo lê o inventário real. O Code precisa disponibilizar o `bin/` da cópia em `/sombra_bin` quando executar o teste em container. Sem o arquivo, o caso é marcado como skip. `app/core/tests/test_carga_semanal.py:470-475`.

### V-2 — Leitores e trilha

- **Lista e contador** — Exibem a insuficiência de folgas, a impossibilidade de medir horas e o número de ativos afetados no posto. `app/escala/views.py:178-192,276`.
- **Prévia do wizard** — Exibe as duas informações e a exigência de motivo. `app/escala/views_wizard.py:252`, `app/templates/escala/_wizard_preview.html:5-7`.
- **Vínculo** — Exibe o aviso de escala fora da regra e permite prosseguir. `app/colaboradores/services/vinculo.py:93,183,420`.
- **Trilha** — Grava `minutos=None`, uma folga conhecida, duas exigidas, teto aplicável, autor, data, motivo e texto do julgamento. `app/escala/services/cadastro_tipo.py:390-404`.

**Entrega:** cinco arquivos autorizados alterados. Conferência estática realizada. Certificação do comportamento, REDs, mutantes e suite inteira permanece com o Code e o opus verificador [nao verificado]. [nao verificado]

## 27/12 01:47 · sessao 8f5ddc1cbba2 · - · - · origem=Ronald (tmux)

- **Saiu do censo:** `alarme_sessao_ociosa.py`, cron a cada 20 minutos e selos, pela LIMPEZA-2. Também saiu `fabricante.sh`, pela LIMPEZA-1. [app/docs/LAPIDES.md:1008–1018]
- **Novo leitor:** `gerar_inventario.py` abre o RELATO inteiro e resolve referências numéricas da GRADE por posição e ID. A janela de dias é indeterminada, pois mover linhas desloca índices. É chamado pelo publicador com `--grade-publicada`, portanto pode ler a cada execução de cinco minutos. [bin/gerar_inventario.py:134–138,376–401,460–487,703–718] [bin/relato.sh:175–176] [nao verificado]
- **RC:** mantém leitura integral e janela de 24 horas do mtime. Hoje e ontem bastam para marcas realmente atribuídas a RCs vivos. A identidade atual não distingue datas. O `colher_rc` aceita RC regular sem expiração e precisa de marcas antigas para preservar idempotência. [bin/rc_sem_colher.py:155,190–215,238–260,487–529,576–601,891–907] [bin/colher_rc.py:38–44,94–133]
- **Disjuntor:** mantém a fotografia B3 integral dupla, com até três tentativas, e despacho integral sem TTL. Perguntas abertas e respostas elegíveis do B3 precisam continuar no topo até seu efeito. [bin/disjuntor.py:1229–1299,1302–1356,1375–1406,4152–4185]
- **Custo:** por leitura integral, 6.547.675 bytes (x_3). O juiz de RC pode fazer até 60 leituras em cinco minutos, aproximadamente 392,86 MB em bytes lógicos. O B3 lê 13,10 MB por tentativa completa. Frequência efetiva de Stop, B3 e colheita [nao verificado]. [bin/rc_sem_colher.py:2–9] [bin/disjuntor.py:4025–4038,1302–1356]
- **Topo/handoff:** continuam com faixa, janela e bloco delimitado pela primeira `## ` ou segundo `# RELATO`. [bin/hook_stop_fila1.py:518–590,1732–1777] [bin/handoff_sessao.sh:94–135]

## 27/12 01:47 · sessao 308974ed04cb · - · - · origem=Ronald (tmux)

- **Prova de ato:** permanece restrita ao RELATO vivo nas três portas. Stop verifica antes de liberar o turno, commit verifica o índice e publicador verifica também `RELATORIOS-PLANO.md`. Não existe prazo de expiração que permita arquivar atos sem perder fiscalização. Preservar cada afirmação e sua `PROVA:` na linha ou nas seis seguintes. [bin/hook_stop_fila1.py:1830–1862] [bin/relato_prova_no_commit.sh:8–12] [bin/relato.sh:69–76] [bin/relato_afirma_com_prova.py:30–50] [nao verificado]
- **Publicação:** continua exclusivamente pelo vivo. O timer existente produz até um commit público a cada cinco minutos, após `cd "$DEST"`. O selo de privacidade cobre os arquivos rastreados no público, mas não acusa dias omitidos. [bin/relato.sh:23] [bin/relato.sh:226–262] [bin/hasner-relato.timer:4–8] [bin/tests/test_publicacao_sem_nome.sh:63–80] [nao verificado]
- **Registros:** Fatia2 continua exigindo os quatro tokens no vivo, sem prazo de expiração. Preservar o pedido aberto integralmente até pousar. A guarda AST ainda verifica o vivo e declara essa obrigação expressamente. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:60–61] [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246–261] [bin/tests/test_relato_guarda_pedido_de_patch.sh:261–329]
- **Data:** mudou desde o censo. Agora reconhece três formatos de título, rascunho sem commit, interpretação de minuto com `x`, falha de blame e autoria limitada ao relógio atual. Julga desde 24/10/2026. A rotação perde títulos e pode fazer o blame atribuir autoria nova às linhas movidas. Nenhuma janela móvel garante cobertura integral. [bin/tests/test_hora_da_secao_nao_e_futura.sh:7–12] [bin/tests/test_hora_da_secao_nao_e_futura.sh:33–115] [nao verificado]
- **SELO-SO:** já opera. Na volta intermediária, o diff ou ignorados em `bin/`, `.claude/`, `app/docs/` ou `CLAUDE.md` acionam bateria de host. Pré-Opus e pouso fazem a inteira. Esta obra acionaria a bateria por tocar `app/docs/`. [bin/suite_impacto.py:200–217] [bin/suite_impacto.py:289–306] [bin/volta_intermediaria.sh:70–84] [CLAUDE.md:150–155] [nao verificado]
- **Custo:** normal, a prova e o raspador leem integralmente o vivo a cada ciclo. Só essas duas leituras custam 13.095.350 bytes por cinco minutos, ou 2.619.070 bytes/minuto, tomando a medida de x_3. Stop, commit e selos acrescentam leituras conforme execução, frequência real [nao verificado]. [x_3_medida.txt:3] [bin/relato.sh:69–76] [bin/relato.sh:226–231] [bin/raspar_publico.py:23–40] [nao verificado]

## 27/12 01:41 · sessao 529d9b1ddedd · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code executar os REDs e mutantes, seguido do opus verificador | onde: app/ponto/services/ausencia.py:79

Construção concluída com 76 linhas de produto adicionadas. Verificação sintática por AST e `git diff --check` concluídas. Suíte, REDs e mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação e teste | [nao verificado]
|---|---|
| D-1 | A exceção transporta a ausência escolhida pelo juiz. R3. `app/ponto/services/ausencia.py:72,635,674,729,854` |
| D-2 | Um formatador apresenta número, tipo vigente, período, situação, documento e ação disponível. R1, R2 e R8. `app/ponto/services/ausencia.py:79` |
| D-3 | A apresentação considera as permissões do leitor. R4, R6 e R7. `app/ponto/services/ausencia.py:84` |
| D-4 | Os três lotes identificam as recusas individualmente, até cinco detalhes, com os contadores originais. R5. `app/ponto/views.py:2387,2430,2459,2495` |
| D-5 | A duplicidade pela constraint informa tipo e data, sem número inventado. R9. `app/ponto/services/ausencia.py:86,783` |
| D-6 | As recusas sem ausência vetante ou duplicidade identificada conservam seu motivo. `app/ponto/services/ausencia.py:82`, `app/ponto/precedencia.py:601,628` |
| D-7 | Alterações de texto nas portas existentes. `app/ponto/views.py:2615,3058`, `app/core/views_ia.py:1021` |

## Mensagens e leitores

Exemplo ilustrativo da frase emitida pelo formatador, com os fatos do teste R1 e número demonstrativo 5209. `app/ponto/services/ausencia.py:79`, `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46`

> Já existe a ausência nº 5209 desta pessoa: Atestado clínico, de 10/08/2026 a 14/08/2026, situação Aguardando decisão do DP, com documento. Dois lançamentos não ficam no mesmo dia. Abra a nº 5209 na tela de Ausências: corrija as datas dela, ou rejeite a que estiver repetida.

| Porta | Texto emitido |
|---|---|
| Criar e reabrir | Frase acima. `app/ponto/views.py:2615` |
| Editar | `Nao salvou:` seguido da frase. `app/ponto/views.py:3058` |
| Resolver dia | `Nao foi possivel resolver -- DD/MM: ausencia:` seguido da frase. `app/ponto/views.py:3658`, `app/ponto/services/veredito_celula.py:631` |
| Copiloto, prévia | `Nao da para lancar assim:` seguido da frase. `app/core/views_ia.py:960` |
| Copiloto, confirmação | `Nao lancou:` seguido da frase. `app/core/views_ia.py:1023` |
| Constraint | `Já existe uma ausência desta pessoa do tipo Atestado em 10/08/2026. Confira na tela de Ausências.` `app/ponto/services/ausencia.py:86` |
| API do colaborador | `Ja existe <tipo> em 10/08/2026 ate 14/08/2026. Procure o DP para corrigir.` HTTP 409. `app/api/views.py:1818` |

A criação, edição e decisão exigem `editar_ausencias`. O Resolver exige `regularizar_batida`. Essas permissões atendem também à supervisão. A lista exige `ver_ausencias`; sem acesso a ela, a orientação é pedir ao DP para corrigir. `app/ponto/views.py:2076,2080,2515,3591`, `app/colaboradores/mixins.py:322,355`

O colaborador utiliza a API e o PWA, ambos com o texto original da exceção. `app/api/views.py:1818`, `app/ponto/views.py:2731`

A precedência transporta a linha vetante pela exceção até a porta de ausência. Os consumidores diretos de precedência fora dos arquivos autorizados conservam `str(e)`. `app/ponto/precedencia.py:553`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/declarar_dia.py:130`

A escolha entre **rejeitar** e **cancelar** segue as ações existentes no painel para ausência aberta e aprovada, respectivamente. `app/templates/ponto/partials/painel_ausencia.html:320,344`, `app/templates/ponto/ausencias.html:124`

## RED-CERTO

Os motivos de falha abaixo foram estabelecidos por leitura da BASE. A execução permanece [nao verificado].

| RED | Motivo da falha na BASE | Mutante a plantar |
|---|---|---|
| R1 | Faltam número, situação, documento e rótulo vigente. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46` | `msg=mensagem_recusa_admin(e, request.user)` → `msg=str(e)` |
| R2 | Editar apresenta apenas dia e mês. `app/ponto/tests/test_aus_salvar_erro.py:59` | `mensagem_recusa_admin(e, request.user)` → `str(e)` na edição |
| R3 | A linha vetante perde sua identidade no texto. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:57` | `ausencia=_veta` → `ausencia=conflito`, escolhendo a falta absolvida |
| R3, precedência | A exceção não transporta a linha. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:63` | `ausencia=_e.ausencia` → `ausencia=None` |
| Reabertura | A recusa perde os fatos da ausência viva. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:71` | Retirar `ausencia=_veta_r` |
| R4 | Resolver herda a mensagem incompleta. `app/ponto/tests/test_veredito_view.py:61` | `mensagem_recusa_admin(e, autor)` → `str(e)` |
| R5 | O lote atribui a recusa de anexo com desconto a todos os bloqueados. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:77` | Trocar `{motivo}` pelo texto genérico anterior, ou remover o limite de cinco |
| Outros lotes | Exibem somente a primeira recusa. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:98` | `_resumo_recusas_lote(recusadas)` → `recusadas[0]` |
| R6 | A prévia informa apenas tipo e data inicial, e a confirmação herda a exceção antiga. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:111` | Restaurar a frase antiga na prévia ou `msg=str(e)` na confirmação |
| R6, permissão | Faltam fatos e orientação adequada ao usuário sem acesso à lista. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:121` | `if not edita:` → `if False:` |
| R7 | A API já responde corretamente na BASE. A afirmação sobre a voz administrativa do mesmo veto produz o RED. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:132` | Alterar `Procure o DP para corrigir.` no texto original da exceção |
| R8 | A BASE omite o período aberto e o documento referenciado. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:143` | Retirar a condição de período aberto ou reduzir `doc` a `a.documento` |
| R9 | A constraint orienta genericamente a procurar o DP. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:154` | Retirar `duplicidade=(tipo, data)` |

O teste existente de edição conserva a falta sobreposta e a verificação do campo culpado, exigindo o novo formato de identificação. `app/ponto/tests/test_aus_salvar_erro.py:45,83`

LEI-AKITA: origem=app/ponto/services/ausencia.py:79, testemunha=app/ponto/turnos.py:2946 e app/ponto/precedencia.py:136, RED=app/ponto/tests/test_recusa_diz_o_que_fazer.py:46, quem-mais-le=admin, supervisão, calendário, copiloto, API, PWA e consumidores internos, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11)

## 27/12 01:40 · sessao b73f4a43ee72 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar R15 e confirmar erro de console no cancelamento HTMX | onde: app/templates/folha/gestao.html:7

O HTMX registra `htmx:sendAbort` como erro de console ao cancelar o primeiro pedido. A asserção de console limpo foi mantida. Confirmação no navegador [nao verificado]. (`app/core/tests/vendor/htmx-1.9.10.min.js:1`)

### R15 — asserções e mutantes a plantar

| Item | Asserção | Defeito proposto, antes → depois |
|---|---|---|
| a | `app/folha/tests/test_smoke_gestao_folha.py:311` | `app/folha/views_gestao.py:69` — `get('aberto', '')` → `get('aberto', 'hora_extra')` |
| b | `app/folha/tests/test_smoke_gestao_folha.py:320` | `app/folha/views_gestao.py:169` — `lista['canonica']` → `rec['url'] + recorte` |
| c | `app/folha/tests/test_smoke_gestao_folha.py:321` | `app/folha/views_gestao.py:108` — `pagina=numero` → `pagina=1` |
| d | `app/folha/tests/test_smoke_gestao_folha.py:421` | `app/templates/folha/_gestao_lista.html:40` — `if l.aberta` → `if l.aberta or pessoa_aberta` |
| e | `app/folha/tests/test_smoke_gestao_folha.py:464` | `app/folha/views_retrato.py:237` — `no_periodo(_universo, ...)` → `no_periodo(_universo)` |
| f | `app/folha/tests/test_smoke_gestao_folha.py:484` | `app/folha/views_gestao.py:163` — devolver os quadros → devolver `[]` quando `HX-History-Restore-Request` for `true` |
| g | `app/folha/tests/test_smoke_gestao_folha.py:499` | `app/templates/folha/gestao.html:7` — `hx-sync="this:replace"` → `hx-sync="this:drop"` |
| h | `app/folha/tests/test_smoke_gestao_folha.py:298` | `app/templates/folha/_gestao_barra.html:1` — acrescentar `style="min-width:2200px"` à barra |
| i | `app/folha/tests/test_smoke_gestao_folha.py:629` | `app/templates/folha/gestao.html:32` — acrescentar `console.error('mutante R15')` ao script |

Execução dos nove mutantes [nao verificado].

### Teste antigo [nao verificado]

- Preservados o clique na pílula e a conferência do endereço. (`app/folha/tests/test_smoke_gestao_folha.py:559`)
- Fixture adaptada ao pedido HTMX, com os cabeçalhos reais da resposta e rejeição de rotas desconhecidas. (`app/folha/tests/test_smoke_gestao_folha.py:30`)
- Preservadas integralmente as expectativas de pessoas, números, geometria, gavetas, TXT, abas, paginação do Histórico e troca de empresa. (`app/folha/tests/test_smoke_gestao_folha.py:578`)

### Entrega

Somente [test_smoke_gestao_folha.py](folha/tests/test_smoke_gestao_folha.py) alterado. O R15 prevê uma abertura por combinação de casca e largura, com conferência de `response.templates`. (`app/folha/tests/test_smoke_gestao_folha.py:622`, `app/folha/tests/test_smoke_gestao_folha.py:638`)

A adaptação ao `file://` conserva a pilha nativa do histórico e transporta o endereço canônico pelo fragmento da URL. (`app/folha/tests/test_smoke_gestao_folha.py:66`)

Conferência estática Python e `git diff --check` concluídas. Navegador, suíte e RED-CERTO [nao verificado], devidos à sessão. [nao verificado]

## 27/12 01:39 · sessao 732473785069 · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | commit 8b0f7d932306cd4f75c1407b63c41b3888a27139 | proximo: primeira volta dos quatro bloqueios, suite inteira, bateria e prova 12/01 na sombra | onde: app/escala/models.py:61,1043; app/escala/services/cadastro_tipo.py:378; bin/sombra_regras_pessoais.py:100

Primeira leitura dos dois lotes. A cópia disponibilizada contém o código, mas veio sem metadados Git. A identidade do commit e a comparação integral com a base permanecem [nao verificado]. [nao verificado]

## 1. Vigências e migration

**Conforme por leitura.** As três vigências são semeadas pela migration, com limites inclusivos. A régua consulta o cadastro pela data solicitada. `app/core/migrations/0018_carga_semanal.py:13-27` · `app/core/regua_cct.py:303-341`.

| Data | Regra geral | Posto com vigência particular |
|---|---|---|
| 15/12/2026 | 44h, 1 folga | Carga particular, 1 folga |
| 16/12/2026 | 42h, 2 folgas | Carga particular, 2 folgas |
| 15/12/2027 | 42h, 2 folgas | Carga particular, 2 folgas |
| 16/12/2027 | 40h, 2 folgas | Carga particular, 2 folgas |

Fonte da tabela: `app/core/migrations/0018_carga_semanal.py:13-17` · `app/core/regua_cct.py:320-336`.

A regra geral é comum às empresas do mesmo tenant. A resolução particular utiliza o posto do vínculo do dia, independentemente do regime convencional da empresa. `app/core/regua_cct.py:378-432`.

- A primeira aplicação cria a tabela e semeia as fases. Uma nova execução da semeadura encontra as sementes existentes. A reversão dos dados identifica as sementes pela autoria, fonte, motivo e início. `app/core/migrations/0018_carga_semanal.py:20-43`.
- Existem testes para semeadura repetida, preservação de linha particular na reversão dos dados e reversão do esquema. `app/core/tests/test_carga_semanal.py:397-411,468-485`.
- A aplicação efetiva nas três empresas e o comportamento diante de uma vigência geral previamente cadastrada com outra fonte estão [nao verificado].

## 2. Soma e trava

Os três casos de origem estão corretos pelo algoritmo.

| Cadastro | Resultado | Decisão na vigência de 42h |
|---|---|---|
| 6x1 de 7h20 | 44h, 1 folga | Exige motivo |
| 5x2 de 8h24 | 42h, 2 folgas | Salva |
| 5x2 de 8h48 | 44h, 2 folgas | Exige motivo |

`app/escala/models.py:1003-1061,1080-1108` · `app/escala/tests/test_carga_do_tipo.py:136-150`.

A soma reutiliza os marcos, as pausas e a geometria do turno. A jornada que cruza meia-noite é calculada em minutos com a volta de 24 horas. `app/escala/models.py:342-407,764-770,1034-1051`.

Os ciclos de plantão consideram todas as fases possíveis em 31 dias. O 12x36 de 11h resulta em 176h e cabe nos tetos de 42h e 40h. O de 12h resulta em 192h e excede em 6h o teto mensal da fase de 42h. O 24x48 admite onze plantões. `app/escala/models.py:64-70,1052-1055` · `app/escala/tests/test_carga_do_tipo.py:87-113`.

### Bloqueio 1 — Dia declarado sem pausa perde uma hora na soma

A tela permite declarar um dia com horário próprio e marcar **sem pausa**. O formulário serializa apenas entrada e saída desse dia. `app/templates/escala/wizard_tipo_escala.html:302,328,444-466`.

Caso reproduzível pela porta:

- 5x2, quatro dias das 07h às 17h45, com duração global de pausa de 60 minutos.
- Sexta-feira das 07h às 11h, marcada sem pausa.
- Carga declarada de 43h, com duas folgas.

A soma atual aplica também os 60 minutos à sexta-feira, chega a 42h e libera a gravação sem motivo. O erro nasce na seleção de `pausas=None` para todo dia quando o tipo está em modo duração. `app/escala/models.py:1034-1051` · `app/ponto/juiz_batida.py:151-155` · `app/escala/services/cadastro_tipo.py:388-396`.

O cadastro de jornada curta sem desconto de almoço possui precedente explícito no próprio teste do wizard. `app/escala/tests/test_wizard_intervalo.py:1-11`.

### Bloqueio 2 — Uma folga conhecida deixa de ser julgada quando as horas são indeterminadas

O wizard permite criar 6x1 com calendário de folgas, sem dia fixo e com horários diferentes por dia. `app/templates/escala/wizard_tipo_escala.html:121-148,365-378` · `app/escala/services/cadastro_tipo.py:159-167`.

Nesse caso, `carga_nominal()` devolve minutos indeterminados e **uma folga**. O julgamento retorna antecipadamente com `fora=False` e `exige_motivo=False`. A criação passa sem motivo, apesar de a insuficiência de folgas ser conhecida. `app/escala/models.py:61-65,1056-1060` · `app/escala/services/cadastro_tipo.py:388-396`.

O filtro também deixa de sinalizar esse tipo. `app/escala/views.py:180,276`.

**Sobre a trilha:** a trava fica na porta da tela, compara as fotografias normalizadas e grava autor, instante, tipo, valores anteriores e posteriores, números aplicáveis e motivo. A execução é atômica e a trilha é estrita. `app/escala/services/cadastro_tipo.py:373-404` · `app/core/observ.py:94-153` · `app/core/models.py:371`.

**Sobre o ciclo:** está correto conservar `tipo_ciclo` na fotografia. A edição pelo wizard mantém o ciclo existente e a criação envia ou herda o ciclo. `app/escala/views_wizard.py:53-56` · `app/escala/services/cadastro_tipo.py:155-184`.

## 3. Outras portas e processos automáticos

As quatro portas examinadas continuam sem exigência de motivo:

- Copiar tipo. `app/escala/services/cadastro_tipo.py:484-505`.
- Aceitar folga pelo chamado. `app/chamados/services/limbo_folgas.py:84`.
- Django admin. `app/escala/admin.py:27-28` · `app/escala/services/cadastro_tipo.py:469-479`.
- Derivação automática. `app/escala/services/cadastro_tipo.py:513-537`.

O `clean()` conserva a validação de cadastro existente. A nova trava fica condicionada ao autor informado pela view. `app/escala/models.py:408-412` · `app/escala/services/cadastro_tipo.py:386-404`.

O fluxo de vínculo ganhou uma consulta e um aviso. As demais portas examinadas continuam realizando suas escritas anteriores. `app/colaboradores/services/vinculo.py:91-93,183,420`.

## 4. Filtro, contagem e vínculo

**Conforme na estrutura, sujeito aos bloqueios 1 e 2.**

- A lista utiliza `carga_nominal()` e resolve as vigências em lote. `app/escala/views.py:169-192`.
- A lista normal conserva afastados e desligados cujo vínculo cobre o dia. O filtro de carga restringe o universo aos ativos. `app/escala/views.py:195-228`.
- O contador distingue ativos vinculados ao tipo dos ativos efetivamente fora da regra do posto. Há teste com dois ativos, dos quais apenas um está irregular. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:902-939`.
- O aviso ao vincular usa o posto de destino e a data de início. A operação prossegue. `app/colaboradores/services/vinculo.py:91-93,183,326-327,420`.
- A consulta de carga é feita uma vez por lote, e existe teste de orçamento de consultas com crescimento da frota. `app/core/regua_cct.py:303-319` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:785-843`.

A igualdade com uma sonda contemporânea, executada pela mesma soma, permanece [nao verificado].

## 5. Dinheiro

**Nenhuma alteração financeira direta identificada por leitura.**

A fábrica chama `regua_para(..., incluir_carga=False)` e continua injetando os parâmetros convencionais anteriores. Os três campos de carga semanal ficam fora da construção do motor. `app/core/regua_cct.py:480-540`.

O leitor direto da folha continua consumindo exclusivamente `feriado_12x36_em_dobra`. Inclusive o ramo histórico das competências guardadas utiliza essa mesma chave. `app/folha/export.py:363-397,1192-1197`.

Os consumidores indiretos examinados continuam passando pela fábrica convencional. `app/ponto/services/fechamento.py:988,1072` · `app/ponto/services/espelho.py:1172` · `app/ponto/calculador/alimentacao.py:479`.

A referência de 2640 minutos do banco de horas permanece. `app/ponto/motor_calculo_v2.py:3631,3895`.

A consulta de carga utiliza memória local à chamada. A tabela fraca de fontes convencionais continua associada ao motor construído. `app/core/regua_cct.py:303-336,540-558`.

O diff fornecido em `x_3_o_codigo.diff` não inclui o motor. A verificação independente dessa igualdade com a base permanece [nao verificado].

A neutralidade de horas, HE, adicional, DSR, rubricas e TXT nas competências 11, 12 e 01 permanece [nao verificado]. A prova obrigatória de 12 e 01 segue como próximo portão.

## 6. Concorrência

O cadastro de vigências serializa gravações pelo alcance com trava transacional consultiva. As restrições de exclusão do PostgreSQL protegem contra sobreposição, inclusive fora da porta. `app/core/services/carga_semanal.py:35-41,84-98,107` · `app/core/models.py:228-246`.

### Bloqueio 3 — Edição aberta pode sobrescrever alteração de outra pessoa

A trava de linha relê o tipo antes de salvar, mas o formulário envia todos os horários que estavam na tela quando ela foi aberta. `app/escala/services/cadastro_tipo.py:378-385` · `app/escala/views_wizard.py:21-79`.

Caminho concreto:

1. A e B abrem um tipo regular de 42h.
2. A altera a saída, reduzindo a carga para 40h, e salva.
3. B altera apenas o nome e envia o formulário antigo.
4. O serviço reaplica o horário de 42h enviado por B. Como permanece dentro do teto, grava sem conflito e desfaz a alteração de A.

`app/templates/escala/wizard_tipo_escala.html:78-108` · `app/escala/services/cadastro_tipo.py:225-230,378-396`.

A serialização da escrita garante a sequência das operações. Falta detectar que a fotografia apresentada ao segundo usuário ficou desatualizada.

## 7. Telas e permissão

A leitura e a escrita do cadastro exigem autenticação e a ação `gerir_usuarios`. Essa ação está prevista nos setores DP e TI, e o superusuário ativo também passa. `app/core/views_config.py:17,474-487` · `app/colaboradores/mixins.py:322-332,364-381`.

O POST sem permissão é recusado pela view e a própria porta reconfere a autorização. Existe teste específico. `app/core/services/carga_semanal.py:24-32` · `app/core/tests/test_carga_semanal.py:339-352`.

Os textos de vigência, folgas, fonte documental e ausência de efeito financeiro são claros. O campo posto nasce com `Posto.objects.none()` e recebe o queryset na instanciação do formulário. `app/core/views_config.py:455-471` · `app/templates/core/config/carga_semanal_form.html:7-37`.

## 8. Dado pessoal

### Bloqueio 4 — A fonte documental precisa entrar no inventário

O caminho produtivo está completo:

1. O usuário digita livremente a fonte documental. `app/core/views_config.py:466`.
2. O serviço exige somente que o texto esteja preenchido e o grava. `app/core/services/carga_semanal.py:66-78,97`.
3. O campo é armazenado como `TextField`. `app/core/models.py:201`.
4. A fonte aparece na lista de vigências. `app/templates/core/config/carga_semanal.html:28`.
5. O inventário mascara somente `CargaSemanal.motivo`. O padrão nominal deixa `fonte` escapar. `bin/sombra_regras_pessoais.py:100,164-167`.
6. A máscara percorre os campos explicitamente inventariados. `bin/sombra_mascara_pessoal.py:44-65`.

A fonte pode conter nome de signatário, representante do órgão público, responsável pelo contrato, CPF, telefone ou identificação de empregado mencionada em documento. A presença efetiva desses dados está [nao verificado].

O RED precisa incluir texto pessoal sintético na fonte e verificar sua máscara. A presença de `LogAuditoria.valor_antes` e `valor_depois` no inventário protege as respectivas fotografias, mas a coluna original continua descoberta. `bin/sombra_regras_pessoais.py:147-150`.

## 9. Segunda regra e órfãos

A nova soma nominal tem seus leitores concentrados em `TipoEscala.carga_nominal()`. A trava, o preview, o catálogo e o aviso de vínculo utilizam essa autoridade. `app/escala/models.py:1003` · `app/escala/services/cadastro_tipo.py:388` · `app/escala/views_wizard.py:252` · `app/escala/views.py:172` · `app/colaboradores/services/vinculo.py:93`.

A resolução singular de vigências delega à resolução em lote. `app/core/regua_cct.py:339-341`.

As funções substituídas do preview, `tipo_em_memoria` e `_hora_ou_none`, foram retiradas no diff apresentado. Não identifiquei chamado restante por busca na cópia. A certificação integral de órfãos está [nao verificado].

## 10. Testes [nao verificado]

O código contém casos para as quatro fronteiras, posto, folgas gerais, sobreposição, autoria, rollback, igualdade no teto, horas excedentes, ciclos especiais, edição de nome, mudança de grade, filtro e aviso. `app/core/tests/test_carga_semanal.py:80-179,211-352` · `app/escala/tests/test_carga_do_tipo.py:32-359`.

O placar fornecido registra a morte dos mutantes de ciclo e dias normalizados, assim como os três do último conserto. Registra também o recorte de 1.526 testes aprovado, com 14 falhas esperadas. A execução independente permanece [nao verificado]. [nao verificado]

**O último conserto altera uma decisão:** a inclusão do segundo par na fotografia permite exigir motivo quando esse marco muda em tipo irregular. Ele não altera a soma, que continua lendo `pausas_do_dia()`. O segundo par escalar participa da soma, mas o segundo par dentro do HPD ainda não possui leitor nessa função. `app/escala/services/cadastro_tipo.py:330-362` · `app/escala/models.py:342-369,1928-1938`.

**Fila 1.** A grade HPD do formulário gera apenas `hi`, `hf`, `hii` e `hfi`. O segundo par por dia pode chegar pelo JSON, mas a validação e a soma atuais ignoram seus minutos. A necessidade de incorporar esse segundo par por dia ao produto permanece [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:444-466` · `app/escala/models.py:746-754`.

Os ajustes dos testes antigos apresentados preservam suas expectativas centrais e adaptam os novos campos, dependências ou motivo obrigatório. A certificação de ausência de afrouxamento em todo o diff permanece [nao verificado]. [nao verificado]

Faltam RED específicos pelos quatro caminhos bloqueadores. Também não encontrei caso novo dedicado à soma nominal noturna no conjunto `app/escala/tests/test_carga_do_tipo.py:26-121`.

## 11. Mão única e desfazer

A obra é mão única por incluir migration e mudança na régua convencional. `CLAUDE.md:163-178`.

O revert do código pode retirar os leitores e as telas, deixando a tabela, as linhas inseridas e os eventos de auditoria no banco. A reversão completa da migration remove a tabela, inclusive linhas posteriormente digitadas pelo DP. A distinção decorre das operações `CreateModel` e `RunPython` e está materializada no teste de reversão do esquema. `app/core/migrations/0018_carga_semanal.py:42-99` · `app/core/tests/test_carga_semanal.py:468-485`.

Assim, o recuo preservador das linhas digitadas pelo DP depende de manter a tabela e suas informações. A prova operacional desse recuo em banco migrado permanece [nao verificado].

## 12. Hora ilegível

O tratamento amplo está localizado no cálculo dos marcos, pausas e jornada bruta. Os erros de conversão devolvem carga indeterminada e mensagem em português. `app/escala/models.py:1034-1050`.

Na fotografia, uma hora HPD ilegível permanece com o valor cru. Quando corrigida, a comparação identifica a mudança e, se o resultado estiver fora da regra, exige motivo. O teste verifica a hora inválida anterior e os minutos posteriores gravados. `app/escala/services/cadastro_tipo.py:342-362,392-404` · `app/escala/tests/test_carga_do_tipo.py:190-200`.

Valores crus que passam à trilha incluem strings ilegíveis de marcos reconhecidos e estruturas inválidas preexistentes do HPD. Campos adicionais de um dia válido são descartados da fotografia. `app/escala/services/cadastro_tipo.py:342-362`.

**Fila 2.** A lista de exceções inclui `AttributeError` e `TypeError`, que também poderiam decorrer de defeito interno dos métodos chamados. Um caminho produtivo concreto que demonstre erro de programação ocultado por esse tratamento está [nao verificado].

## Próximo

Primeira volta para os quatro bloqueios acima. Depois dela, permanecem os seguintes portões:

- Suite inteira, bateria e prova de neutralidade financeira nas competências 12 e 01. [nao verificado] [nao verificado]
- Entrega das duas medidas da competência 12, incluindo minutos de HE afetados pela pausa por duração nas competências 11, 12 e 01. [nao verificado]
- Igualdade entre o filtro e a sonda pela função real. [nao verificado]
- Leitura final pelo opus com `APROVA-DIFF`. `CLAUDE.md:177-178` · `.claude/skills/codex-e-agentes/SKILL.md:28-32`.

O teto do aval permanece de duas voltas após esta primeira leitura. `x_1_aval.txt:11`.

## 27/12 01:30 · sessao 776220f2d56e · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e medir consultas | onde: app/chamados/tests/test_resolver_lista_autoridades.py:346

Cura escrita nos três arquivos autorizados. Validação sintática por AST e `git diff --check` concluída. REDs, mutantes, suíte e tempo em produção [nao verificado]. [nao verificado]

### Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| T-1 | Recorte `q_vivas()` comum à lista, competência e gaveta. `app/chamados/juizes.py:2680` | `test_recorte_vivas_exclui_morta_e_conserva_legada_sem_dia` |
| T-2 | Um carregador mensal compartilhado. Preservada a ordem de julgamento da folha paga. `app/chamados/juizes.py:2779`, `:2805` | `test_blocos_do_mes_recebem_so_as_pessoas_e_dias_das_perguntas` |
| T-3 | Consulta de presença somente quando ambas as pontas são cobradas, reaproveitando o histórico julgado. `app/chamados/services/resolver_caso.py:366`, `:421` | `test_1_2`, `test_frase_de_uma_ponta_nao_pede_historico_de_batidas` |
| T-4 | Cobrança de consultas com 1 e 50 pessoas, em um e dois meses. `app/chamados/tests/test_resolver_lista_autoridades.py:346` | `test_custo_da_pagina_e_so_leitura` |
| T-5 | Cargas locais à consulta e teste de operações SQL somente de leitura. `app/chamados/services/resolver_caso.py:410`, `app/chamados/tests/test_resolver_lista_autoridades.py:388` | `test_custo_da_pagina_e_so_leitura` |

### Conta de consultas

Limites exigidos pelo teste em `app/chamados/tests/test_resolver_lista_autoridades.py:346`.

| Período | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Um mês | F + B | F + B |
| Dois meses | ≤ F + 2B | ≤ F + 2B |

F representa as consultas fixas da página e B as consultas da carga de um bloco. Valores absolutos [nao verificado].

**Exceção tratada:** uma batida posterior a `agora` pode faltar no histórico com corte. A última batida apurável é conferida coletivamente, e somente as pessoas que precisam passam pelo juiz avulso. `app/chamados/services/resolver_caso.py:380`, `app/ponto/turnos.py:3032`.

Perguntas legadas sem dia conservam o julgamento avulso. O limite de consultas para legadas materializadas que exigem testemunhas [nao verificado]. `app/chamados/juizes.py:2702`, `:808`.

### REDs e mutantes

Todos no arquivo `app/chamados/tests/test_resolver_lista_autoridades.py`. Motivos previstos pelo código, execução [nao verificado].

| RED | Linha | Por que falha na BASE | Mutante |
|---|---:|---|---|
| A | 243 | Uma carga reúne os três meses. | Restaurar bloco único ou carregar todas as pessoas em cada mês. |
| B | 267 | A frase de uma ponta provoca leitura avulsa de batidas. | Remover a guarda das duas pontas selecionadas. |
| C | 68 | O enriquecedor relê o histórico avulso. | Ignorar o mapa carregado ou usar a data civil da batida. |
| C, histórico ausente | 280 | O avulso recebe também quem cobra uma única ponta. | Enviar todas as pessoas ao avulso. |
| C, histórico com corte | 297 | O avulso recebe ambas as pessoas. | Suprimir a conferência da batida posterior ao corte. |
| D | 321 | A pergunta morta chega ao C6. | Retirar `q_vivas()` ou suprimir o julgamento da legada sem dia. |
| Custo | 346 | Dois meses produzem uma única carga. | Restaurar bloco único ou carregar por pessoa. |

A meta de aproximadamente 1,5 s permanece pendente de medição. [nao verificado]

## 27/12 01:29 · sessao 0f6c9aeac11f · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · leitura · origem=Code

RESUMO: verde | proximo: completar o aviso na porta que ja existe | onde: app/ponto/services/ausencia.py:638

## 1. O que a tela diz hoje

### Painel de ausências

| Porta | Recusa literal | O que falta |
|---|---|---|
| Criar | `Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` | Número, situação, documento e orientação própria para o admin. `app/ponto/services/ausencia.py:638–642` |
| Criar reabrindo uma rejeitada | `Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` | As mesmas lacunas. `app/ponto/services/ausencia.py:599–603` |
| Editar | `Nao salvou: Sobrepoe a ausencia #<número> (<tipo>, <dd/mm>). Cancele ou corrija a outra antes de salvar.` | Ano, fim, situação e documento. `app/ponto/services/ausencia.py:815–822` · `app/ponto/views.py:3046–3050` |
| Estender | A mesma mensagem da edição. | A extensão usa o campo Dias corridos da edição existente. `app/templates/ponto/partials/painel_ausencia.html:145–174` |
| Criar, duplicidade barrada pela constraint | `Ja existe <tipo> em <dd/mm/aaaa>. Procure o DP para corrigir.` | Identificação da linha existente e orientação concreta. `app/ponto/services/ausencia.py:737–751` |

A edição já mantém o formulário aberto, preserva os campos digitados e marca a data em vermelho. Essa parte está pronta. `app/templates/ponto/ausencias.html:251–280`

### Aprovação individual

A aprovação atualmente julga estado, documento e período parcial. Ela não possui veto de sobreposição. `app/ponto/services/ausencia.py:1260–1306`

| Recusa literal | Avaliação |
|---|---|
| `Anexo com tipo que desconta (<tipo>): reclassifique em Corrigir ou confirme que e falta mesmo.` | Explica motivo e saída. Falta identificação do registro e confirmação disponível na tela. `app/ponto/services/ausencia.py:943–948` |
| `<tipo> sem documento anexado: peca o arquivo ao colaborador ou confirme a aprovacao sem lastro.` | Explica motivo e saída. A confirmação depende da permissão da porta e do estado. `app/ponto/services/ausencia.py:954–961` |
| `A ausência #<número> mudou para «<situação>». Reabra o painel e confira antes de tentar novamente.` | **Pronta.** Identifica o registro, o motivo e o próximo ato. `app/ponto/services/ausencia.py:1142–1145` |
| `Periodo invalido: informe inicio e fim (HH:MM).` | **Pronta.** `app/ponto/views.py:2819` |
| `Periodo invalido: inicio e fim iguais.` | Falta orientar a corrigir os horários. `app/ponto/services/ausencia.py:1248` |
| `So ausencia PARCIAL tem periodo.` | Falta orientar a retirar os horários. `app/ponto/services/ausencia.py:1250` |

### Aprovação em lote

A mensagem é composta por estas frases:

- `<N> ausência(s) aprovada(s).` — `app/ponto/views.py:2410`
- `<N> recusada(s): <primeira recusa>` — `app/ponto/views.py:2412`
- `<N> bloqueada(s): anexo com tipo que desconta - aprovar uma a uma (Corrigir ou confirmar).` — `app/ponto/views.py:2414`
- `<N> não encontrada(s) ou já decidida(s).` — `app/ponto/views.py:2416`

**Achado:** o lote descarta o texto original do gate. Uma ausência sem documento pode receber a explicação de que tem anexo com tipo que desconta. Também perde a identificação individual das bloqueadas e das demais recusadas. `app/ponto/views.py:2388–2417`

### Gaveta da Resolver, fio e calendário

| Porta | Comportamento atual |
|---|---|
| Gaveta da Resolver | `Abrir a lista de ausências`. Encaminha à lista filtrada. A decisão acontece nas portas do painel. `app/chamados/views_resolver.py:107–123` · `app/chamados/services/resolver.py:206–216` |
| Fio do chamado de ausência | `A validacao acontece na tela de ausencias. Este chamado encerra sozinho quando voce decidir.` O botão abre o registro existente. **Pronta como encaminhamento.** `app/templates/chamados/detalhe_local.html:208–219` · `app/chamados/views.py:1630–1655` |
| Calendário, abrir ausência | O chip abre o registro existente. Usa as mesmas portas de edição e aprovação. `app/templates/colaboradores/partials/_calendario_grade.html:110` |
| Calendário, Resolver dia | `Nao foi possivel resolver -- <dd/mm>: ausencia: Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` Faltam número, situação, documento e ação concreta. `app/ponto/services/veredito_celula.py:620–630` · `app/ponto/views.py:3669` |
| Calendário, Resolver em lote | `Lote (<veredito>): <N> dia(s) resolvido(s), <N> recusado(s): <falhas>`. Herda o texto da criação e limita a apresentação das falhas. `app/ponto/views.py:3673–3677` |
| Estender afastamento | `Lancar ou corrigir a ausencia de afastamento`. Encaminha à lista de ausências. `app/escala/services/cadastro_realidade.py:825–828` |
| Copiloto, prévia | `Nao da para lancar assim: ja existe <tipo> em <dd/mm/aaaa>.` Faltam número, fim, situação, documento e ação. `app/ponto/services/checar_ausencia.py:36–38` · `app/core/views_ia.py:952–962` |
| Copiloto, confirmação | `Nao lancou: <texto da exceção>`. Herda a recusa da criação. `app/core/views_ia.py:1016–1021` |

O fio também tem uma materialização de declarações que usa `retornar_mesmo_tipo`. Esse contrato permite tipos diferentes no mesmo dia e deve ser preservado. `app/chamados/services/materializacao.py:1131–1139` · `app/ponto/services/ausencia.py:607–623`

## 2. De onde sai a recusa

**O juiz já entrega a outra ausência inteira.**

- `ausencias_sobrepostas` devolve as linhas não rejeitadas que intersectam o período. `app/ponto/turnos.py:2946–2977`
- A criação escolhe a linha que efetivamente veta pelo `linha_que_veta`. A absolvição de falta justificada continua valendo. `app/ponto/precedencia.py:136–178` · `app/ponto/services/ausencia.py:622–642`
- A edição usa a última linha do juiz plural, excluindo o próprio registro. `app/ponto/turnos.py:2980–2994` · `app/ponto/services/ausencia.py:815`

**Os fatos são perdidos na montagem da exceção.** `AusenciaInvalida` guarda a mensagem e o código. Não guarda a ausência que provocou o veto. `app/ponto/services/ausencia.py:59–72`

Os leitores já transportam esse texto:

- Criação reexibe a página com `str(e)`. `app/ponto/views.py:2603–2604`
- Edição acrescenta `Nao salvou:` e entrega o campo culpado. `app/ponto/views.py:3033–3050`
- Aprovação individual entrega `str(e)`. `app/ponto/views.py:2852–2854`
- O envelope apresenta a mensagem Django ou o `HX-Trigger` do toast. `app/core/respostas.py:179–205`
- Calendário acrescenta `ausencia:` à mesma exceção. `app/ponto/services/veredito_celula.py:629–630`

### Censo atualizado

**11 códigos nomeados, mais o código vazio.**

| Código | Orientação ao admin | Fonte |
|---|---|---|
| `efeito_invalido` | Ausente | `app/ponto/services/ausencia.py:80` |
| `suprime_parcial` | Ausente | `app/ponto/services/ausencia.py:82–83` |
| `tipo_invalido` | Ausente | `app/ponto/services/ausencia.py:102` |
| `tipo_sem_faixa` | Ausente | `app/ponto/precedencia.py:96–109` |
| `tipo_nao_parcial` | Presente | `app/ponto/services/ausencia.py:85–88` |
| `ferias_derivada` | Presente, encaminha à Gestão de Férias | `app/ponto/services/ausencia.py:148–176` |
| `origem_invalida` | Ausente, contrato interno de agendamento | `app/ponto/services/ausencia.py:459–460` |
| `sobreposicao` | Incompleta, varia conforme a causa | `app/ponto/services/ausencia.py:600–642,697,751,822` |
| `estado_mudou` | Presente | `app/ponto/services/ausencia.py:1142–1145` |
| `gate_aprovacao` | Presente | `app/ponto/services/ausencia.py:943–961,1289` |
| `motivo_obrigatorio` | Presente | `app/ponto/services/ausencia.py:1562` |
| Vazio | Misto | `app/ponto/services/ausencia.py:705,1246–1250,2048–2052` |

**Resultado:** quatro códigos nomeados das portas administrativas carecem inteiramente de orientação. Somando `sobreposicao` e o código vazio, seis valores têm pelo menos uma mensagem insuficiente. A incidência real dessas recusas em produção está [nao verificado].

## 3. Menor conserto

Uma função de apresentação textual que receba **a linha já escolhida pelo juiz**, usada na criação, reabertura, edição, veto de precedência e prévia do copiloto. `app/ponto/services/ausencia.py:599,638,815` · `app/ponto/precedencia.py:546` · `app/ponto/services/checar_ausencia.py:36`

Formato proposto, com valores ilustrativos:

> Sobreposição com a ausência #5209 — Atestado — DD/MM/AAAA a DD/MM/AAAA — situação: \<estado\> — documento: \<sim/não\>. Abra a ausência #5209 em Ausências, confira o documento e corrija as datas ou cancele o lançamento repetido, se for o caso.

Os valores reais de #5209 e #5210, inclusive qual registro vetou qual, estão [nao verificado].

O formatador lê número, tipo vigente, datas, situação e presença de documento próprio ou referenciado. Para fim nulo, respeita a semântica existente de dia único ou período aberto. `app/ponto/models.py:694–710,756,806` · `app/ponto/catalogo/ausencias.py:303` · `app/ponto/turnos.py:2973–2976` · `app/templates/ponto/ausencias.html:173–174`

Há duas ressalvas:

- A mesma recusa `sobreposicao` também representa folga lançada e falta em dia sem jornada. Essas causas devem conservar suas explicações próprias. `app/ponto/precedencia.py:597–628`
- A constraint pode recusar sem uma linha fornecida pelo juiz. Nesse caminho, informar a duplicidade pela chave comprovada e orientar abrir a lista. Os demais fatos ficam desconhecidos enquanto não houver identificação segura do registro. `app/ponto/services/ausencia.py:737–751`

### Ações disponíveis

| Ação pedida | Porta existente |
|---|---|
| Abrir a outra | Sim. `?registro=<pk>` já abre o registro no drawer. `app/ponto/views.py:2221–2224` · `app/templates/ponto/ausencias.html:203–221` |
| Corrigir datas | Sim. `Editar` e `Salvar alteracoes`. `app/templates/ponto/partials/painel_ausencia.html:145–174` |
| Rejeitar como repetida | Existe `Rejeitar` para ausência aberta e `Cancelar selecionadas` para cancelamento. Uma ação específica de duplicidade está [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:344–350` · `app/templates/ponto/ausencias.html:123–124` |
| Aprovar como está | O POST individual já aceita `confirmar_desconto=1`. O formulário atual carece desse botão de confirmação. A aprovação de quem aguarda documento permanece barrada pelo estado. `app/ponto/views.py:2790–2806` · `app/templates/ponto/partials/painel_ausencia.html:322–343` · `app/ponto/services/ausencia.py:1276–1289` |

Para o recorte de **só aviso**, orientar o uso dessas ações existentes pelo texto. Os leitores atuais exibem a recusa como texto simples. Tornar ações clicáveis dentro da recusa exigiria alteração adicional dos leitores. `app/templates/ponto/lancar_ausencia.html:9` · `app/templates/ponto/ausencias.html:272,318–321`

## 4. Tamanho e cruzamento

| Arquivo | Alteração estimada |
|---|---|
| `app/ponto/services/ausencia.py:599,638,815` | Formatador comum e substituição das frases. 25–40 linhas. |
| `app/ponto/precedencia.py:546` | Consumir o mesmo formatador. 5–10 linhas. |
| `app/ponto/services/checar_ausencia.py:36` | Completar a prévia. 2–4 linhas. |
| `app/ponto/views.py:2388–2417` | Preservar identificação e motivo real das recusas do lote. 10–20 linhas. |

Estimativa total de 42–74 linhas de produto, mais os testes [nao verificado]. [nao verificado]

### Testes existentes [nao verificado]

| Teste | O que cobre e deve ganhar | [nao verificado]
|---|---|
| `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43–66` | Sobreposição recusada e casos permitidos. Passar a exigir os fatos completos na mensagem. |
| `app/ponto/tests/test_aus_salvar_erro.py:43–78` | Número, data, campo culpado e formulário aberto. Acrescentar período inteiro, situação e documento. |
| `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:108–143,166–191` | Escolha da linha efetivamente vetante, reabertura e constraint. Preservar a escolha. |
| `app/ponto/tests/test_veredito_view.py:127,164,194,250` | Resolver dia e lote pelo calendário. Acrescentar recusa factual. |
| `app/ponto/tests/test_gate_anexo_desconta.py:32–38` | Aprovação com confirmação. Preservar. |
| `app/ponto/tests/test_exige_doc_colab.py:21–47` | Gate de ausência sem documento. Preservar. |
| `app/ponto/tests/test_lost_update_ausencia_c16.py:55–77` | Recusa emitida fora do atomic, rollback e mensagem. Preservar. |
| `app/ponto/tests/test_ausencia_lote_honesto.py:27–37` | Resultado de lote parcial. Acrescentar identificação e motivo real. |
| `app/ponto/tests/test_bug107_justificar_falta.py:106–113,152–157` | Orientação ao colaborador para procurar o DP. Preservar essa orientação. |

### Obras em voo

O recorte proposto não inclui nenhum dos arquivos informados como pertencentes às cinco obras em voo. A Resolver e o fio já encaminham às portas existentes. `app/chamados/views_resolver.py:107–123` · `app/chamados/views.py:1630–1655`

LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA constam como pousadas na documentação da cópia. `app/docs/RELATO.md:11751–11754`

## 5. Entrada de obra

- **Já faz?** Parcialmente. O juiz já identifica a linha. A edição já mostra seu número. `app/ponto/turnos.py:2946–2977` · `app/ponto/services/ausencia.py:815–822`
- **Cabe em aviso simples?** Sim. A entrada de 23/12 determina expressamente completar a mensagem existente, sem obra própria. `app/docs/BACKLOG.md:833`
- **Quanto afeta?** Há um caso nominal registrado. Quantidade de pessoas, dias, minutos e valores exportados afetados [nao verificado]. `app/docs/BACKLOG.md:833` · `CLAUDE.md:263–269`
- **Depende de juiz em obra?** Nenhuma alteração no juiz de sobreposição é necessária. `app/ponto/turnos.py:2946–2994`
- **Teto proposto:** uma fatia de aviso, uma volta de verificação, até 80 linhas de produto em quatro arquivos. Estourado o teto, reduzir à mensagem factual de sobreposição. `CLAUDE.md:270–285`

## 6. Pedido de construção pronto

**COMPLEMENTO DE AVISO — RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER**

Entrada autorizada pela fila de 23/12. Sem obra própria. `app/docs/BACKLOG.md:833`

**ARQUIVOS**

- `app/ponto/services/ausencia.py:599,638,815`
- `app/ponto/precedencia.py:546`
- `app/ponto/services/checar_ausencia.py:36`
- `app/ponto/views.py:2388–2417`
- Testes existentes abaixo. [nao verificado]

**DECISÕES**

1. Um formatador recebe a ausência que o juiz já selecionou.
2. Mostrar número, tipo vigente, período inteiro, situação e documento.
3. Explicar a sobreposição e orientar abrir o registro, conferir e corrigir datas ou usar a rejeição/cancelamento existente.
4. Conservar a orientação adequada ao colaborador.
5. No lote, identificar cada recusa com seu motivo real.
6. Na constraint sem linha identificada, informar a duplicidade comprovada e como conferir.
7. Preservar as recusas por folga, escala, estado, documento e férias, cada qual com sua causa.

**LEITORES:** criação, edição, aprovação, lote, calendário, fio e copiloto pelos envelopes atuais. `app/ponto/views.py:2603,2852,3046,3669`

**ESCRITORES:** `criar_ausencia`, `editar_ausencia_registro` e `decidir`. Preservar transações e escritas atuais. `app/ponto/services/ausencia.py:388,793,1260`

**RED — casos previstos por leitura, execução [nao verificado]**

| RED | Por que cai hoje | Defeito a plantar |
|---|---|---|
| Criar sobre atestado multidia | Faltam número, estado e documento. `test_p2_sobreposicao_ausencia.py:43` | Omitir situação ou fim |
| Editar/estender sobre outra ausência | Mostra somente dia/mês. `test_aus_salvar_erro.py:43` | Omitir fim ou documento |
| Falta absolvida e atestado vetante | Mensagem não identifica o número do verdadeiro veto. `test_bo_atestado_range_absolve_tudo.py:108` | Exibir a falta no lugar do atestado |
| Resolver dia pelo calendário | Herda recusa incompleta. `test_veredito_view.py:250` | Voltar a entregar texto sem fatos |
| Lote com ausência sem documento | Troca a causa por anexo com desconto. `app/ponto/views.py:2389–2414` | Descartar novamente a frase do gate |
| Prévia do copiloto | Informa apenas tipo e início. `app/ponto/services/checar_ausencia.py:36–38` | Voltar à frase antiga |

**PROIBIDO:** novo juiz, nova conta de sobreposição, novo escritor, nova rota, mudança de permissões, estados, absolvições, travas ou regras de aprovação. `app/docs/LEIS.md:59–65`

**PRONTO:** mesma decisão das portas, recusa com fatos e orientação concreta, REDs demonstrados e teto respeitado.

## 7. Pergunta de lei

**Zero.**

- L-001 e L-002 determinam cura na origem e autoridade única. `app/docs/LEIS.md:59–60`
- L-003 e L-004 determinam medição e respeito ao alcance do aval. `app/docs/LEIS.md:61–62`
- ENTRADA-DE-OBRA privilegia o aviso existente e exige teto. `CLAUDE.md:259–285`
- O aval específico manda explicar os fatos e as ações sem novo predicado. `app/docs/CORTES.md:688`

A identidade Git desta cópia com o hash informado está [nao verificado]. A leitura foi concluída sem construir ou executar testes. [nao verificado]

## 27/12 01:28 · sessao 855b3d7fb3d4 · - · - · origem=Ronald (tmux)

- **Gaveta Resolver:** somente leitura. O botão “Abrir a lista de ausências” encaminha à lista filtrada, e “Abrir o atendimento” encaminha ao fio. Não há recusa própria de criação ou aprovação. `app/chamados/views_resolver.py:107-123`, `app/chamados/services/resolver.py:206-216`, `app/templates/chamados/partials/_resolver_pessoa.html:43`.
- **Fio do chamado:** “Abrir registro e validar →”, seguido de “A validacao acontece na tela de ausencias. Este chamado encerra sozinho quando voce decidir.” O redirecionamento usa `?registro=<id>`. A publicação “Decidir ausência” também abre o painel existente, em modo somente decisão. `app/templates/chamados/detalhe_local.html:208-219`, `app/chamados/views.py:1630-1655`, `app/chamados/services/tarefa_do_dia.py:945-947`, `app/ponto/views.py:2104-2105`.
- **Calendário:** o chip abre a ausência existente. A ação “Justificado” ou “Não trabalhou (falta)” cria diretamente através de `criar_ausencia`. A recusa individual é “Nao foi possivel resolver -- `<dd/mm>`: ausencia: Ja existe `<tipo>` em `<data>`[ ate `<fim>`]. Procure o DP para corrigir.” No lote, “Lote (`<veredito>`): `<N>` dia(s) resolvido(s), `<N>` recusado(s): `<falhas>`”. Faltam número, situação, documento e orientação concreta. `app/templates/colaboradores/partials/_calendario_grade.html:110,155-159`, `app/templates/ponto/partials/_veredito_dia.html:47-60`, `app/ponto/services/veredito_celula.py:620-633`, `app/ponto/services/ausencia.py:635-642`, `app/ponto/views.py:3641-3642,3669-3677`.
- **Estender:** a edição já oferece data inicial, dias corridos e período indeterminado. A recusa é “Nao salvou: Sobrepoe a ausencia #`<pk>` (`<tipo>`, `<dd/mm>`). Cancele ou corrija a outra antes de salvar.” Faltam ano, fim, situação e documento. `app/templates/ponto/partials/painel_ausencia.html:145-174`, `app/ponto/views.py:2992-3024,3046-3050`, `app/ponto/services/ausencia.py:810-839`. Outra porta autônoma para extensão [nao verificado].
- **Copiloto:** “Nao da para lancar assim: ja existe `<tipo>` em `<dd/mm/yyyy>`.” A confirmação usa `criar_ausencia`, devolvendo “Nao lancou: `<erro>`”. Para a prévia herdar o conserto, ela deve consumir o mesmo formatador textual, com a linha que já seleciona. `app/ponto/services/checar_ausencia.py:35-48`, `app/core/views_ia.py:952-962,1007-1021`.
- **Fio por materialização da declaração:** usa `retornar_mesmo_tipo`, que preserva seu contrato sem veto pela sobreposição de tipos diferentes. Recusas eventuais atravessam catálogo e mensagens do fio; o motivo persistido tem limite de 240 caracteres. `app/chamados/services/materializacao.py:1131-1139,1170-1178,1970-1971,1997-2003`, `app/ponto/services/ausencia.py:607-623,691-699`, `app/chamados/models.py:3169`, `app/chamados/catalogo/recusa.py:92-107`.

Testes das portas indiretas: `app/chamados/tests/test_resolver.py:136,467,482`, `app/ponto/tests/test_chamado_ausencia_botao.py:40,47,53`, `app/ponto/tests/test_veredito_view.py:51,127,164,194,242,250,264`. RED novo sugerido para recusa factual em “Justificado” individual e em lote. Execução [nao verificado].

## 27/12 01:27 · sessao 3ea7739e99f9 · - · - · origem=Ronald (tmux)

- **Entrada:** `app/docs/BACKLOG.md:833` manda completar a mensagem na porta existente, sem obra independente. O aval original está em `app/docs/CORTES.md:688`.
- **Teto:** uma fatia, uma volta proposta. A lei exige teto escrito, sem número universal. `CLAUDE.md:270-285`; `app/docs/CORTES.md:1051`.
- **Permissão:** o proibido antigo sobre todo `app/ponto/` deixou de valer. Os arquivos ordinários de serviço, views e testes estão permitidos ao construtor em cópia autorizada. `CLAUDE.md:328-335`; `bin/codex_pergunta.sh:328-339,963`.
- **RED criação:** enriquecer as verificações existentes para exigir número, tipo, período inteiro, situação, documento e orientação, mantendo a ausência recusada fora da base. `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43-66`.
- **RED edição:** completar a fixture e a mensagem, preservando `X-Campo-Erro` e a interrupção do recarregamento. `app/ponto/tests/test_aus_salvar_erro.py:43-78`.
- **Preservar gate e concorrência:** `app/ponto/tests/test_exige_doc_colab.py:21-47`; `app/ponto/tests/test_gate_anexo_desconta.py:32-38`; `app/ponto/tests/test_lost_update_ausencia_c16.py:55-77`; `app/ponto/tests/test_lost_update_ausencia_c5.py:120-138`.
- **Preservar reabertura da mesma linha:** `app/ponto/tests/test_a4_estados_com_porta.py:324-366`.
- **Pergunta de lei:** nenhuma. L-001, L-002, L-003 e L-004 respondem origem, autoridade única, medição e alcance do aval. `app/docs/LEIS.md:59-62`. Impacto produtivo [nao verificado].

## 27/12 01:27 · sessao 24a22206464a · - · - · origem=Ronald (tmux)

O aviso textual pode ser completado nas portas existentes que efetivamente recusam sobreposição, preservando a escolha do registro pelo juiz atual (`app/ponto/services/ausencia.py:599`, `:638`, `:815`; `app/ponto/precedencia.py:546`).

A aprovação individual não possui veto de sobreposição. Acrescentá-lo mudaria a regra vigente (`app/ponto/services/ausencia.py:1260–1306`).

Há **11 códigos nomeados e o código vazio**. Quatro códigos nomeados têm mensagens sem orientação explícita nas portas administrativas: `efeito_invalido`, `suprime_parcial`, `tipo_invalido` e `tipo_sem_faixa`. `origem_invalida` depende de parâmetro interno de agendamento. O código `sobreposicao` traz orientação genérica ou incompleta. O código vazio apresenta mensagens distintas, algumas insuficientes (`app/ponto/services/ausencia.py:70–112`, `:458–460`, `:600–642`, `:819–822`, `:1246–1250`).

Os testes existentes mais diretamente aplicáveis são `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43`, `app/ponto/tests/test_aus_salvar_erro.py:43`, `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:108` e `app/ponto/tests/test_bug107_justificar_falta.py:106`. A última prova exige preservar a orientação ao colaborador de procurar o DP.

A constraint de duplicidade conserva uma recusa própria, sem registro selecionado. A mensagem precisa reconhecer essa limitação enquanto preserva o HTTP 409 e a limpeza do anexo (`app/ponto/services/ausencia.py:735–751`; `app/ponto/tests/test_lost_update_ausencia_c5.py:247–278`).

## 27/12 01:19 · sessao 13b2ebe26ea1 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, medir consultas e despachar verificador | onde: app/folha/views_gestao.py:136

## Entrega A1

Implementação nos oito caminhos explicitamente enumerados no brief, incluindo os testes R1–R14. Conferência estática de sintaxe dos quatro módulos Python e `git diff --check` concluídas. [nao verificado]

A execução dos REDs, mutantes, suíte, consultas SQL e navegador permanece **[nao verificado]**, conforme as restrições desta chamada. [nao verificado]

## Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| D1 — Fonte única | `app/folha/views_gestao.py:138` | R1, R14 |
| D2 — Autoridade dos números | `app/folha/views_gestao.py:149` | R1, R2 |
| D3 — Cura das pílulas | `app/folha/retrato_folha.py:1077` | R6 |
| D4 — Motivos recolhidos | `app/folha/views_gestao.py:68` | R1 |
| D5 — Expansão do motivo | `app/folha/views_gestao.py:72` | R2 |
| D6 — Pessoa e detalhe individual | `app/folha/views_gestao.py:31,42,85` | R4, R9 |
| D7 — Paginação de 50 | `app/folha/views_gestao.py:83` | R7 |
| D8 — Filtros cumulativos | `app/templates/folha/gestao.html:11` | R3, R8 |
| D9 — Período | `app/folha/views_gestao.py:42` | R5 |
| D10 — Entram e Rescisão | `app/folha/views_gestao.py:66` | R6, R7 |
| D11 — Portas protegidas | `app/folha/urls.py:8–10`, `app/folha/views_gestao.py:173–191` | R9, R10 |
| D12 — Histórico e estados do retrato | `app/folha/views_gestao.py:151,169`, `app/templates/folha/gestao.html:36` | R10, R11 |
| D13 — PDF integral | `app/folha/views_gestao.py:143,166` | R12 |
| D14 — Projeção sob demanda | `app/folha/views_gestao.py:83–100` | R13, R14 |
| D15 — Duas cascas | `app/templates/folha/gestao.html:1` | R10, R15 devido |
| D16 — Lote A1 | `app/folha/tests/test_gestao_folha.py:371–793` | R1–R14 escritos |

## Portas

| Endereço GET | Nome |
|---|---|
| `/folha/gestao/` | `folha:gestao_folha` |
| `/folha/gestao/motivo/` | `folha:gestao_motivo` |
| `/folha/gestao/pessoa/<int:colab>/` | `folha:gestao_pessoa` |

Parâmetros comuns de recorte: `empresa`, `mes`, `ano`, `f`, `tipo`, `dono`, `saldo`, `de`, `ate`, `de_data`, `ate_data`, `praca`, `posto`, `escala`, `estado`, `q`, `comp`. A apresentação utiliza `aberto`, `pagina`, `pessoa`. A casca utiliza `app=1`. (`app/folha/views_gestao.py:48,136`, `app/folha/views_retrato.py:233`)

As portas de fragmento redirecionam o GET direto ao documento canônico após as guardas. O HTMX recebe o parcial e `HX-Push-Url` canônico. A restauração do histórico recebe documento inteiro. (`app/folha/views_gestao.py:151–169`)

## RED-CERTO — defeitos a plantar

Todos os testes abaixo estão em `app/folha/tests/test_gestao_folha.py`. A falha na BASE e a morte dos mutantes são previstas por leitura do código. Execução **[nao verificado]**.

| RED | Linha | Motivo do vermelho na BASE | Mutante a plantar — antes → depois |
|---|---:|---|---|
| R1 | 418 | Projeta as 14 pessoas imediatamente | `_linha` somente na página → projetar previamente todo `rec['vis']` |
| R2 | 443 | Inexiste expansão manual de cabeçalho | `recortar(rec['vis'], {'tipo': tipos})` → abrir todo o recorte |
| R3 | 457 | Limpar busca materializa toda a lista | Usar o `tipo` explícito → ampliá-lo aos tipos do motivo |
| R4 | 472 | Detalhes vêm antecipados e escala inexiste na projeção | `_detalhe` somente na pessoa aberta → montar para todas, ou trocar a linha recebida, ou preencher Dias vazio com zero |
| R5 | 500 | Inexiste porta de detalhe individual | `motivos_diarios` com limites → chamada sem os limites |
| R6 | 512 | Motivos desaparecem em Entram e Rescisão | `ligado['f'] = ['bloqueado']` → remover essa atribuição |
| R7 | 537 | Materializa toda a lista | Recortar antes de `Paginator` → paginar antes de recortar, ou repetir página 1 |
| R8 | 571 | Inexistem página e expansão manual | `_estado_url` com recorte integral → retirar praça, período ou responsável |
| R9 | 610 | Inexistem portas novas | Guarda com ambas as permissões → retirar uma delas, ou buscar a pessoa fora da página |
| R10 | 637 | GET direto com `parcial=1` retorna fragmento | `rec['url'] = reverse(...)` → conservar `request.path`, ou incluir `parcial=1` no histórico |
| R11 | 678 | Retrato velho materializa os detalhes | Incluir barra no parcial → omitir o aviso de frescor, ou chamar classificador quando ausente |
| R12 | 701 | Inexistem página 2 e detalhe individual | `pdf_recorte` integral → acrescentar `aberto`, `pagina` ou `pessoa` ao PDF |
| R13 | 727 | `_linha` e `motivos_diarios` chamados para todo o recorte | Projetar dentro de `for linha in pagina` → projetar antes do paginator |
| R14 | 747 | Inexistem portas paginadas sob a guarda | Consumir `_escala` → consultar escala individualmente, ou classificar na expansão |

## Custo

Contagens esperadas de projeção, explicitamente exigidas pelo R13 (`app/folha/tests/test_gestao_folha.py:727`).

| Estado | Linhas projetadas | Detalhes |
|---|---:|---:|
| Fechado, 5.000 pessoas | 0 | 0 |
| Motivo aberto | 50 | 0 |
| Uma pessoa aberta | 50 | 1 |
| Última página de 51 pessoas | 1 | 0 |

R14 instrumenta `CaptureQueriesContext` com preferência previamente estabelecida, discriminando consultas totais, consultas da preferência e demais consultas (`app/folha/tests/test_gestao_folha.py:760–784`).

| Recorte | Consultas com 1 pessoa | Consultas com 50 pessoas |
|---|---|---|
| Uma empresa e competência | [nao verificado] | [nao verificado] |
| Todas as empresas, mesma competência | [nao verificado] | [nao verificado] |

O mesmo teste compara tela fechada com 1 e 5.000 pessoas. As medições ficam devidas à sessão autorizada a executar os testes. [nao verificado]

## Testes existentes ajustados [nao verificado]

Em `app/folha/tests/test_gestao_folha.py`:

- Linha 118 — comparação dos três baldes com o Fechamento, usando o total integral e a união dos motivos abertos.
- Linha 144 — desligar motivo verifica 14 pessoas no recorte e nenhuma linha projetada.
- Linha 184 — preserva as asserções de posto, motivo, responsável, LED e dias mediante abertura individual.
- Linha 200 — verifica o detalhe diário e agregado da pessoa selecionada.
- Linha 250 — verifica o endereço da gaveta após abrir o motivo.
- Linha 341 — permite reutilizar `recortar` na apresentação do motivo. R14 acrescenta a guarda dinâmica da porta única.

## R15 — segunda chamada

O teste existente `SmokeGestaoFolhaTest.test_do_numero_a_pessoa_e_ao_historico` precisa adequar a fixture de `parcial=1` para enviar `HX-Request: true` e transmitir os cabeçalhos da resposta à sonda. A fixture atual solicita o parcial sem esse cabeçalho e simula respostas XHR sem cabeçalhos. (`app/folha/tests/test_smoke_gestao_folha.py:39–43,151`)

Falha prevista na atualização da barra após mudar empresa **[nao verificado]**.

A prova real das quatro combinações de casca e largura permanece devida ao R15.

**LEI-AKITA:** origem=app/folha/views_gestao.py:136, testemunha=app/folha/views_retrato.py:132, RED=R1–R14, quem-mais-le=Fechamento e PDF (`app/folha/views_retrato.py:297,375`), juizes novos=0, padrao=CQRS com projecoes reconstruiveis.

## 27/12 01:10 · sessao 3a59e0fef751 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes e suite | onde: app/templates/escala/wizard_tipo_escala.html:461

- Marcos lidos de `CelulaDia.chaves_do_turno()`, incluindo o segundo par de pausa (app/escala/services/cadastro_tipo.py:350).
- Campo `posto` inicializado com `Posto.objects.none()` (app/core/views_config.py:457).
- Caso de origem e dado estranho cobertos por `test_hpd_so_mudanca_de_marco_exige_motivo`, incluindo a trilha (app/escala/tests/test_carga_do_tipo.py:243).
- Mutante: restaurar a tupla literal. Detectores: teste novo e `test_MORDE_a_ordem_do_turno_tem_UM_dono` (app/escala/tests/test_celula_segundo_intervalo.py:209).
- Mutante: percorrer todos os campos do dia. O dado estranho dispararia indevidamente a exigência de motivo (app/escala/tests/test_carga_do_tipo.py:253).
- Mutante: restaurar `queryset=None`. Detector: `test_mypy_zero` (app/core/tests/test_contract_mypy.py:19).
- O segundo par por dia passa a influenciar a comparação e a trilha, enquanto a soma e a validação continuam lendo o primeiro par (app/escala/services/cadastro_tipo.py:392, app/escala/models.py:362,735,1041).
- **Achado:** o wizard serializa somente quatro marcos. Se houver segundo par gravado no HPD, salvar pela tela poderá removê-lo e exigir motivo. Existência desse cadastro em produção [nao verificado] (app/templates/escala/wizard_tipo_escala.html:461).
- Sintaxe dos três arquivos conferida. RED, mutantes e suite [nao verificado]. [nao verificado]
- LEI-AKITA: origem=app/escala/models.py:1928, testemunha=app/escala/services/cadastro_tipo.py:350, RED=app/escala/tests/test_carga_do_tipo.py:243, quem-mais-le=app/escala/models.py:735, juizes novos=0, padrao=fonte unica.

## 27/12 01:08 · sessao e83ca9a09a33 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED e mutante | onde: app/core/tests/test_supervisao_campo.py:218
- Criado posto em Curitiba antes do laço, preservando todas as asserções (linhas 219–231).
- Acrescentada a asserção de Londrina sem posto (linha 232).
- Mutante: retirar `if praca_id in pracas else ''` de `app/core/views_painel_campo.py:117` deve derrubar a nova asserção. Execução [nao verificado].
- Censo dos três diretórios: nenhum outro teste incorreto encontrado. O smoke já cobre intencionalmente praça inativa e `todos` (app/core/tests/test_smoke_supervisao_campo.py:579–601).
- LEI-AKITA: origem=app/core/tests/test_supervisao_campo.py:218, testemunha=app/core/views_painel_campo.py:109–117, RED=app/core/tests/test_supervisao_campo.py:232, quem-mais-le=app/core/tests/test_smoke_supervisao_campo.py:579, juizes novos=0, padrao=Single Source of Truth.

## 27/12 01:07 · sessao 936cb9439e07 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e medir nas duas pistas | onde: app/core/tests/test_smoke_chromium.py:107

Construção do lote 1 entregue. [Relatório completo r.md](/tmp/tmp.lRmGl1bDSz/r.md).

## Dúvida do aval

- Os 15 estouros têm stdout vazio e terminam, na saída fornecida, no registro de CORS de `/hora/`. (x_5)
- São 13 páginas `smoke-decidir`, uma `smoke-resolver` e uma `smoke-painel`. (x_5)
- Três nomes de teste estouraram nas duas máquinas. (x_5) [nao verificado]
- Pista teve 6/515 estouros e pista3 teve 9/959. A pista apresentou maior incidência de jobs pequenos demorados. (x_5:1-3)
- A chegada ao veredito e a causa específica das 15 paradas permanecem [nao verificado].
- A cura atua na porta compartilhada pelas duas máquinas. (`app/core/tests/test_smoke_chromium.py:107-145`)

## Decisões

| Decisão | Implementação | Prova pendente |
|---|---|---|
| S-1 | Driver CDP existente generalizado. `smoke_feriado_chromium.js:48-83` | R1 e testes existentes do protocolo | [nao verificado]
| S-2 | Assinatura e retorno de `abre` preservados. `test_smoke_chromium.py:107-145` | R8 e três obras em voo |
| S-3 | Binding `smokeRegistra` com `pronto:true`, respeitando nó provisório. `smoke_feriado_chromium.js:253-267` | R2 |
| S-4 | Janela de observação de console após veredito, com filtro anterior. `smoke_feriado_chromium.js:82`, `test_smoke_chromium.py:144` | R6 |
| S-5 | Tempo real e prazo externo de 120 s. `smoke_processo.py:12`, `smoke_feriado_chromium.js:270` | R3, R7 |
| S-6 | Perfil exclusivo e recolhimento do grupo no `finally`. `test_smoke_chromium.py:134`, `smoke_processo.py:67-75` | R1, R3, R4, R7 |
| S-7 | Rede fechada e navegação HTTP local. `smoke_feriado_chromium.js:20-29,239-250` | Testes existentes de Resolver portas e Drawer atraso | [nao verificado]
| S-8 | Janela de console condicionada ao sinal terminal. `smoke_feriado_chromium.js:76-83` | R1, R2, R3, R7 |

Todos os resultados de execução estão [nao verificado].

## Censo dos chamadores na BASE

| Publica uma vez, no fim | Arquivo e linha |
|---|---|
| Chromium | `core/tests/test_smoke_chromium.py:168,215` |
| Resolver | `core/tests/test_smoke_resolver.py:111,337` |
| Supervisão | `core/tests/test_smoke_supervisao_campo.py:349` |
| Painel | `core/tests/test_smoke_painel_campo.py:96` |
| Gaveta | `core/tests/test_smoke_gaveta_do_posto.py:204` |
| Largura | `core/tests/test_largura_cheia_campo_resolver.py:55` |
| HX | `core/tests/test_hx_nao_se_captura_no_load.py:146` |
| Toast | `core/tests/test_toast_le_o_motivo.py:93` |
| Setas | `core/tests/test_setas_voltar_origem.py:206` |
| Atalho HE | `chamados/tests/test_atalho_he_na_central.py:622` |
| Resolver decide | `chamados/tests/test_resolver_decide.py:1366,1404` |
| BO rótulo | `chamados/tests/test_bo_rotulo_encerrado.py:266` |
| Calendários | `colaboradores/tests/test_calendario_na_gaveta.py:107`, `test_calendario_sete_colunas.py:159` |
| Chip | `colaboradores/tests/test_chip_ausencia_duas_linhas.py:199` |
| Feriado | `colaboradores/tests/test_feriado_botao_cortado.py:232` |
| O122 | `colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:378` |
| Pílulas | `colaboradores/tests/test_ui_pilulas_quebram_linha.py:70` |
| Vínculo | `colaboradores/tests/test_ui_vinculo_mostra_calendario.py:407` |
| Tipos escala | `escala/tests/test_o122_etapa1_barra_em_tipos.py:122` |
| Folha | `folha/tests/test_fechamento_para_folha.py:21`, `test_retrato_folha_smoke_chromium.py:263`, `test_smoke_gestao_folha.py:146,158` |
| Ponto | `ponto/tests/test_camera_alternativa_previa.py:172`, `test_o10d_troca_no_navegador.py:150`, `test_pergunta_da_batida_repetida.py:141`, `test_smoke_gestao_he_cascata.py:201`, `test_tela_diz_o_que_o_servidor_disse.py:131` |
| HTTP | `core/tests/navegador_com_portas.py:146` |

| Troca o texto depois | Escritor BASE |
|---|---|
| Fio geofence | `core/tests/test_smoke_chromium_fio_geofence.py:58-88` |
| Círculo geometria | `core/tests/test_circulo_de_bater_geometria.py:73-76` |
| Raiz disputa | `folha/tests/test_raiz_disputa_col476.py:41-90` |

**Achado:** as três sondas que trocam texto estão fora de ARQUIVOS. A indicação explícita de fim nelas permanece pendente, conforme os escritores acima.

## Tempo real

Cada abertura passa a custar o tempo até o veredito, mais 4 s de observação e o tempo de lançamento e limpeza. (`smoke_feriado_chromium.js:76-82`)

As sondas com temporizadores, respectivos atrasos programados e referências estão discriminadas no [r.md](/tmp/tmp.lRmGl1bDSz/r.md). Durações reais por abertura [nao verificado].

## Porta pronta para o lote 2

Em `app/core/tests/test_smoke_chromium.py:120`:

```python
abre_por_veredito(
    caminho, largura=None, altura=768, *,
    http=False,
    limite_s=PRAZO_SMOKE_CHROMIUM_S,
    id_veredito='HX-VEREDITO',
    cenario=None,
    observacao_ms=4000,
)
```

Exemplo para `app/core/tests/test_smoke_clique_comunicado_criar.py:73-79`, após a própria sonda indicar conclusão:

```python
veredito, _ = abre_por_veredito(
    caminho, id_veredito=VEREDITO
)
return html.unescape(veredito)
```

## RED e mutantes

Motivos previstos pelo código. Execução [nao verificado].

| RED | Falha prevista na BASE | Mutante |
|---|---|---|
| R1 :122 | Dublê entrega DOM e permanece vivo até o prazo | Remover `process.exit(0)` ou limpeza final do grupo |
| R2 :126 | Retorna INICIO | Remover a guarda `data-smoke-pendente` |
| R3 :130 | Retorna None sem diagnóstico de prazo | Remover a exigência `ultima.pronto` |
| R4 :134 | Retorna None após saída 7 | Remover listener `exit` |
| R5 :140 | Retorna OK | Substituir o veredito recebido por OK |
| R6 :145 | Perde erro posterior | Publicar imediatamente, suprimindo a janela de console |
| R7 :152 | Retorna None sem diagnóstico de prazo | Remover a guarda `navegou` |
| R8 :161 | Navegador real envolvido pelo dublê de encerramento atinge prazo | Restaurar abertura por `--dump-dom` |

Referência dos oito testes: [test_smoke_veredito_encerra.py](/home/ronald/wt-codex-smoke-navegador-nao-fecha-005005/app/core/tests/test_smoke_veredito_encerra.py:122). [nao verificado]

O selo exige também o recolhimento final pelo mesmo callback do prazo. Mutante: apagar a chamada final de `encerra_grupo()`. (`test_selo_smoke_processo.py:2238`)

## Entrega à sessão

- AST dos quatro arquivos Python conferido.
- `git diff --check` passou. [nao verificado]
- `find . -name __pycache__` vazio.
- Sintaxe JS [nao verificado], pois Node está indisponível no ambiente.
- RED, mutantes, suíte, navegador real e medições nas duas pistas [nao verificado]. [nao verificado]

A sessão deve medir chegada do sinal terminal, equivalência dos vereditos, duração, pedidos pendentes e recolhimento de processos nas duas máquinas.

**Except/fallback novos no diff: 0.** Há um `suppress(ProcessLookupError)` exclusivamente no teardown do dublê (`test_smoke_veredito_encerra.py:102-120`).

_7299 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
