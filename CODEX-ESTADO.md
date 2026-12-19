# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 20:15** · publicado em **19/12/2026 20:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 20:15 · sessao 881cd8f141ca · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval ao chat para acertar os limites da rota e o PRONTO | onde: bin/suite.sh:606

## DIVERGENCIAS

1. **O PRONTO contraria o proprio OBJETIVO.** Exige fila da VM exclusivamente com bateria de host, embora preserve rotas legitimas para a VM. Uma suite com `REGUA_DB`, copia incompativel ou recorte de pouso poderia reprovar o PRONTO mesmo com a cura funcionando corretamente. `bin/regua.sh` e `bin/pre-push.sh` tambem usam a trava. (x_1; `bin/suite.sh:554-588`, `:824`, `:888`; `bin/regua.sh:165`; `bin/pre-push.sh:142`).

2. **O criterio de menor estimativa nao cobre toda pista cheia.** Uma pista pode estar funcionando, ocupada e sem nenhum recibo valido para estimar a espera. Se ambas estiverem assim, cumprir literalmente o OBJETIVO exige uma regra adicional de escolha, que o PROIBIDO impede. (`bin/suite.sh:518-540`; x_1).

## NOTAS

### 1. Conferencia dos fatos

| Afirmacao | Conferencia |
|---|---|
| Linha 606 e limite de 1800 s na 589 | Confere. `bin/suite.sh:589,606`. |
| 57 rotas para a VM | Confere a contagem de **linhas** em x_2. O motivo inclui pista fora, fila acima do limite e fila sem medida. |
| 57/258, 22% | Aritmetica correta. X_2 registra 57/413, aproximadamente 13,8%, minutos depois. A medida original de 258 jobs distintos e [nao verificado]. |
| Trava da PUBLICADOR, 46 min, 52 esperadores | Compativel. X_2 registra `volta_p5` desde 19:23:21, aproximadamente 49 min depois, com 52 esperadores. | [nao verificado]
| Carga 2 de 8 threads | [nao verificado]. X_2 registra load average 3,57/3,86/5,20. |
| Espera de 36 a 78 min | [nao verificado]. X_2 mostra dois jobs rodando e cinco na fila, sem essa medida de espera. |
| PISTA-PESO c8 caiu por VM cheia | Confere com a linha das 16:28 em x_2. |
| Copia em voo toca somente tres arquivos | X_2 confirma isso em duas worktrees. As outras duas mostram diff parcial de 17 arquivos. A base `90bcd7bdb` e qual copia esta efetivamente em voo ficam [nao verificado]. |

Os 57 registros demonstram a existencia da rota agregada. Quantos foram efetivamente causados por fila cheia permanece [nao verificado]. (`bin/suite.sh:503-547,606`; x_2).

### 2. Leis e cortes

- **ROTA-PISTA3-2811-1625 e DESENHO-SEIS (2):** a proibicao original de alterar estimativa pertencia ao corte da troca de host. A lei posterior 1445 permite esperar com ambas cheias. Ha fundamento para retirar o transbordo por saturacao, mediante o novo aval e a atualizacao da skill no mesmo commit. (`app/docs/PROMPTS.md:3253,3425-3426,3435`; `.claude/skills/suite-e-pistas/SKILL.md:16-18`).
- **TRES-B e CINCO:** pouso certificado pela propria copia, nenhuma VM para a inteira de pouso e vermelho real rc 1, inclusive Chromium. As tres exigencias continuam obrigatorias. (`app/docs/PROMPTS.md:3453,3462`; `bin/suite.sh:399-408,803-819`).
- **PISTA-PESO:** o aval e compativel com a admissao por peso e o parallel da certificacao. O pouso B ja contempla estimativa por peso, portanto existe sobreposicao futura em `bin/suite.sh` que precisa ser coordenada. (`app/docs/CORTES.md:801`; `app/docs/BACKLOG.md:2919`).
- **PECA-E-PISTA:** continuam valendo a retencao da inteira de pre-opus, a retencao de obra nova da fila livre e o cancelamento de volta superada. O aval e uma fatia da obra existente. (`app/docs/PROMPTS.md:3906`; x_1).
- **ORDEM-VIVA:** PISTA-PESO tem precedencia expressa quando houver passo andavel. A antecipacao da fatia cabe nessa ordem. (`app/docs/CORTES.md:829-830`).
- **ENTRADA-DE-OBRA e L-117:** a fatia pertence a obra registrada e existe decisao literal do Ronald sobre sua finalidade. (`CLAUDE.md:233-239`; `app/docs/BACKLOG.md:2919`; `app/docs/LEIS.md:140`; x_1).
- **CONTRATO-DE-INSTRUMENTO:** antes do construtor, exige contrato de cinco linhas, incluindo falha, limite e quem desliga. O contrato completo no RELATO esta [nao verificado]. (`app/docs/PISTA.md:174-179`; `.claude/skills/fila-e-dossie/SKILL.md:36`).

### 3. Comportamento da rota

| Situacao | Comportamento atual de `_rp_estima` |
|---|---|
| Ping ou estado falha | Diagnostico de pista fora, retorna 1. `:503-504`. |
| Estado ilegivel | Retorna 1. `:511`. |
| Fila sem medida | Retorna 1. `:539`. |
| Estimativa acima do limite | Calcula o valor e retorna 1. `:544-547`. |

Todos esses retornos sao descartados igualmente pelo chamador em `bin/suite.sh:596`. A escolha inicial e a tentativa da segunda pista precisam reconhecer as causas separadamente. (`bin/suite.sh:596-606,639-654`).

- **`--espera`:** hoje reduz o limite da estimativa quando inferior a 1800 s e e repassado a trava da VM. Retirar simplesmente o corte da estimativa altera o contrato desse argumento. (`bin/suite.sh:185-187,205-206,589-593,888`; `bin/trava_teste.sh:35-38`).
- **Job aceito:** o cliente possui tres tentativas de coleta e keepalive SSH, sem teto explicito de duracao total do job. O teto no servidor remoto esta [nao verificado]. (`bin/suite.sh:688-735`).
- **Pouso:** eliminar o transbordo da VM cabe sem alterar sua certificacao. Aplicar tambem ao pouso a espera acima de 1800 s mudaria sua elegibilidade atual, que termina em rc 71 quando falta pista elegivel. (`bin/suite.sh:399-410,589-606,792-819`).

### 4. Selos e chamadores

| Selo | Comportamento fixado |
|---|---|
| `bin/tests/test_suite_rota_pista.sh:368-369,654-657` | Filas cheias levam a VM sem pedido na pista. |
| `bin/tests/test_suite_pista_c16.sh:211-217,303,354` | Fila sem amostra leva a VM. |
| `bin/tests/test_suite_pista_c16.sh:224-233,304,365-366` | Estimativa de 1800,5 s leva a VM. |
| `bin/tests/test_suite_rota_pista.sh:692-713,824-827` | ACORDA com ambas cheias sai rc 71, sem pedido e sem VM. |
| `bin/tests/test_suite_pouso_na_pista.sh:615-630,680-695` | Pouso sem medida ou acima do limite sai rc 71. |

Os tres primeiros fixam diretamente o comportamento objeto da cura. Os dois ultimos exigem compatibilizacao caso a nova espera alcance ACORDA e pouso, preservando a proibicao da VM. [nao verificado]

O chamador operacional direto encontrado e `bin/volta_intermediaria.sh:71-78`, para volta intermediaria, pre-opus e pouso. Ele repassa `VOLTA_ESPERA` e distingue rc 75 de rc 71 (`:89-94`). A dependencia de cada lancador vivo em `logs/` esta [nao verificado].

### 5. PRONTO

**Parcialmente mensuravel.**

- Zero ocorrencias da mensagem e contavel, mas tambem exigiria eliminar o texto agregado atualmente emitido quando ambas as pistas estao fora. (`bin/suite.sh:606`).
- A contagem por destino deve distinguir linhas de rota de jobs aceitos. A troca de host tambem imprime `ROTA PISTA`. (`bin/suite.sh:644,678`).
- A espera media efetiva e a composicao historica da fila da trava nao estao demonstradas por x_2. [nao verificado].
- A janela de duas horas e objetiva. A homologacao deve manter as medicoes proprias da PISTA-PESO exigidas pelo corte original. (`app/docs/CORTES.md:801`; x_1).

**Conclusao:** a retirada do transbordo por saturacao tem amparo na lei existente. O aval precisa decidir a fila sem medida e compatibilizar o PRONTO com as rotas legitimas da VM antes do construtor. (x_1; `app/docs/PROMPTS.md:3426`; `app/docs/PISTA.md:174-179`).

## 19/12 20:05 · sessao 47aedcc873cd · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | violacoes vivas 2 comprovadas (total [nao verificado]) | perguntas de lei 0 | proximo: construtor P3 estendendo os selos existentes | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:49-75

## 1. JÁ FAZ?

Dos quatro selos, três possuem cobertura parcial na casa. O quarto, ciclo entre autoridades, possui precedente de implementação em outro universo. A guarda integrada continua prevista para P3. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:66-76`

| Selo P3 | O que já existe | O que falta |
|---|---|---|
| Aresta proibida | `@nao-importa` impede a folha de importar o motor e preserva a leitura da régua CCT. `app/core/tests/test_selo_bolha_nao_importa.py:27-65` | Verificar origem e destino por pergunta e função, conforme a matriz do ADR. |
| Ciclo entre autoridades | `test_dag_sem_ciclo` verifica dependências acíclicas dos crons. `app/chamados/tests/test_contract_crons.py:463-471` | Aplicar o percurso ao grafo das autoridades. Guarda específica existente [nao verificado]. |
| Leitor que recalcula | `fora_da_autoridade` verifica padrões proibidos. A catraca E3 acrescenta AST, templates e distinção entre leitura e decisão. `app/ponto/tests/test_contract_juiz_celula.py:48-60`, `app/chamados/tests/test_e3_catraca_respondedores.py:403-458` | Eliminar a isenção por arquivo inteiro e alcançar o escopo efetivo da pergunta. |
| Respondedor sem chamador | Selo explícito contra o retorno de `minutos_realizados_do_dia`, inclusive sem chamador. `app/ponto/tests/test_realizado_do_dia_autoridade.py:176-195` | Estender às demais perguntas com padrões de resposta reconhecidos. |

**O instrumento mais próximo da P3 já existe.** `le_o_juiz`, `classificar_pendente` e `cobertura` resolvem autoridades, leitores, escopos e derivações. Devem ser a base da extensão. `app/core/management/commands/gerar_diagrama.py:533-607,712-785`

O mapa de imports possui contrato próprio. Os 81 vazamentos e o decorativo do anexo x_3 são apurados pela comparação entre imports reais e declarados. `bin/gerar_mapa.py:67-81`

## 2. Onde mora a declaração

**Fonte única: `app/core/juizes.py`.** O registro `JUIZES` já associa família, pergunta e função responsável. Inclusive admite uma função respondendo várias perguntas. `app/core/juizes.py:3-16,329-341`

A extensão mínima proposta é acrescentar ao mesmo registro os metadados de camada e composição, vinculados pela chave existente **família + pergunta**. A referência à autoridade continua vindo exclusivamente de `JUIZES`. O selo exige correspondência entre as chaves e denuncia metadado órfão, ausente ou duplicado. Fundamento: `app/core/juizes.py:7-14`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24-40`.

Há motivo concreto para preservar o formato literal atual. `bin/mao_unica.py::_registro` exige dicionários canônicos de strings. Alterá-lo alcançaria a cláusula pétrea. `bin/mao_unica.py:84-142`, `bin/codex_pergunta.sh:338-359`

A composição pode referenciar as perguntas já inscritas. Fatos crus e consumidores recebem identificação de papel na mesma fonte, respeitando as condições do ADR para cada aresta. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:30-40`

### TRAVA JUIZ-NOVO

- **Camada e composição de autoridade já inscrita = zero juiz novo.** Há precedente explícito em K1/K2. `app/core/juizes.py:329-341`
- A primeira inscrição de uma autoridade é submetida à TRAVA, mesmo quando sua função já existe. `CLAUDE.md:70-72`, `bin/tests/test_juiz_novo_tem_corte.sh:26-41`
- `batidas_apuraveis` possui corte literal de nascimento. `app/docs/CORTES.md:446`
- `pode_agendar` e `_filtrar_universal` são autoridades identificadas pelo ADR, ainda ausentes do registro nominal de `JUIZES` [nao verificado quanto a eventual registro indireto]. `app/ferias/models.py:233-234`, `app/holerite/views.py:397-413`, `app/core/juizes.py:190-364`

Essas duas últimas entram nos ensaios da P3 como casos expressos do ADR. Sua inscrição definitiva segue o rito de juiz antes do sítio na respectiva fatia. `.claude/skills/paradas-e-avais/SKILL.md:40-45,61-63`

## 3. Censo fechado da fonte

### Escritores

| Escritor | Local |
|---|---|
| Declaração original e quatro extensões de `JUIZES`, totalizando dez famílias | `app/core/juizes.py:190,750,1072,1219,1339` |
| Manutenção do registro de pendências e reversão | `app/core/integrador_lote.py:410-443,336-339` |
| Mutação em memória para ensaio | `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:366-377` |

### Leitores diretos de autoridades

| Leitor | Referência |
|---|---|
| Gerador do mapa de juízes | `bin/gerar_mapa_juizes.py:15-19,40-66` |
| Diagrama, consumidores e cobertura | `app/core/management/commands/gerar_diagrama.py:338-348,640-651,712-781,861-898` |
| Universo de bolhas | `app/core/mapa/contrato.py:157-177` |
| Medição turno do par | `app/core/medida_turno_do_par.py:246-257,335-344` |
| Mão única | `bin/mao_unica.py:84-152,200-205` |
| Esmeril de turno | `bin/esmeril_turno_censo.py:200-224` |
| API mensageria | `app/api/views_mensageria.py:1462-1464` |
| Selos de host | `bin/tests/test_mapa_juizes.sh:20-49`, `bin/tests/test_juiz_novo_tem_corte.sh:26-41` |

### Leitores nos testes [nao verificado]

Caminhos relativos às respectivas pastas de testes. [nao verificado]

| Pasta | Arquivos e linhas |
|---|---|
| `app/core/tests/` | `test_contract_juiz_tela.py:25,32,41`, `test_contract_portas.py:16`, `test_selo_diagrama_do_codigo.py:67,172,180` |
| `app/escala/tests/` | `test_contract_juiz_escala.py:166,173,293` |
| `app/ponto/tests/` | `test_contract_juiz_celula.py:66`, `test_contract_juiz_turno.py:25`, `test_contract_juiz_ausencia.py:39`, `test_contract_juiz_feriado.py:26`, `test_contract_juiz_fechamento.py:43`, `test_contract_juiz_batida.py:162` |
| `app/ponto/tests/` | `test_realizado_do_dia_autoridade.py:152`, `test_juiz_classificar_posicao_nasce.py:45`, `test_selfie_ausente_juiz.py:50-52`, `test_par_relampago_pelo_turno.py:139-148`, `test_afastado_hoje.py:85` |
| `app/chamados/tests/` | `test_contract_juiz_chamado.py:25`, `test_sla_pelo_juiz.py:165`, `test_o261e_f5b_juiz_porta.py:356`, `test_pergunta_viva_no_guarda.py:55`, `test_f1nova_b1_juiz_respondida.py:46`, `test_pergunta_no_app_causas.py:114`, `test_juiz_pauta_cadastro_sem_turno.py:240-241,366-377`, `test_disputa_fim.py:26`, `test_c_miudos_1.py:35` |
| `app/folha/tests/` | `test_k6_fechada_para_celula.py:129-131` |

### Leitores associados à catraca

- Placar, contador e publicação de pendências. `app/core/placar_registro.py:6,15-17`, `bin/placar_code.sh:393-394,502`, `bin/gerar_backlog.py:23,76-77`
- Censos e seleção de alvos. `bin/censo_registro.py:35,54`, `bin/fabricante_alvo.py:288-290`, `bin/sitios_por_pergunta.py:22,32-65`
- Mapa de bolhas, por intermédio de `mapa.contrato`. `bin/gerar_mapa.py:19,28-46`

O fechamento acima é das referências estáticas encontradas na cópia. Despachos dinâmicos e consumidores externos [nao verificado].

## 4. Menor guarda que cumpre a P3

### Arquivos e funções a estender

| Arquivo | Extensão proposta |
|---|---|
| `app/core/juizes.py:190,382,1408,1488` | Metadados de camada e composição, aproveitando `JUIZES`, `PENDENTES`, `PROIBIDOS` e o registro de autoridades dos padrões. |
| `app/core/management/commands/gerar_diagrama.py:520-607,712-785` | Estender `_indice`, `_ligacoes`, `le_o_juiz`, `_escopo_da_linha`, `classificar_pendente` e `cobertura` para determinar arestas efetivas entre perguntas. |
| `app/ponto/tests/test_contract_juiz_celula.py:48-60` | Estender `fora_da_autoridade` para verificar sítios individuais, inclusive dentro de arquivos já autorizados. |
| `app/chamados/tests/test_e3_catraca_respondedores.py:403-458,658-679` | Reaproveitar o tratamento AST de expressões, templates, respondedores e declarações mortas. |
| `app/core/tests/test_selo_diagrama_do_codigo.py:187-259` | Estender os ensaios de resolução de autoridade, arestas, ciclos e cobertura. |
| `app/core/contratos_estruturais.py:45-73,225-242` | Incorporar as provas ao contrato existente **um juiz por pergunta**. |

O resolvedor atual já trata aliases, imports relativos e reexportações. Seu índice recolhe imports do arquivo inteiro e, em certos casos, considera o mero import uma leitura. A P3 precisa resolver a referência no escopo da função. `app/core/management/commands/gerar_diagrama.py:520-576`

O ciclo pode aproveitar o percurso já empregado no DAG dos crons. `app/chamados/tests/test_contract_crons.py:463-471`

A guarda deve conferir declaração versus dependência efetiva, aplicar a matriz, detectar ciclos entre perguntas e exigir prova de existência dos respondedores conhecidos. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:28-40,66-75`

### Catraca inicial

| Selo | Violações vivas comprovadas | Total na cópia |
|---|---:|---|
| Aresta proibida | 0 demonstradas | [nao verificado] |
| Ciclo entre autoridades | 0 demonstrados | [nao verificado] |
| Leitor que recalcula | **2** | [nao verificado] |
| Respondedor sem chamador | 0 demonstrados | [nao verificado] |

Os dois sítios comprovados são:

- **FE05:** `saldo.html` repete integralmente `pode_agendar`. `app/templates/ferias/saldo.html:46`, `app/ferias/models.py:233-234`
- **HL31:** CSV emprega igualdade individual de estado, enquanto a gaveta aplica o conjunto de estados correspondente ao filtro. `app/holerite/views.py:397-413,434,1079`, `app/holerite/matriz.py:379-380`

As 35 fichas e os 52 sítios R do anexo x_1 constituem o lote P4. A persistência e equivalência de cada sítio precisam de conferência. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:49-64`

**Verde inicial proposto:** aceitar os dois sítios nominais comprovados como passivo e exigir zero ocorrências novas dentro da cobertura verificada. Antes de declarar o selo verde na árvore inteira, medir o conjunto real de ocorrências por selo [nao verificado]. [nao verificado]

A exceção deve identificar pergunta, função, impressão e sítio. Surgimento, substituição ou declaração decorativa ficam vermelhos. A cura exige a baixa da entrada no mesmo commit. Precedentes: `app/core/juizes.py:10-14`, `app/ponto/tests/test_contract_juiz_celula.py:70-82,103-110`, `app/chamados/tests/test_e3_catraca_respondedores.py:437-458`.

O verde da catraca admite passivo nominal. O verde da célula estrutural exige exceções vazias. `app/core/contratos_estruturais.py:21-31`

### Limites

- Equivalência semântica de fórmulas arbitrárias, resolução de ORM dinâmico e métodos acessados por relações sem import identificável [nao verificado]. `app/core/management/commands/gerar_diagrama.py:555-576`
- Cobertura integral de templates e JavaScript pelo classificador atual [nao verificado]. `app/core/management/commands/gerar_diagrama.py:587-607`
- Respondedores renomeados que escapem dos padrões conhecidos [nao verificado]. `app/ponto/tests/test_realizado_do_dia_autoridade.py:176-195`
- Impacto em produção [nao verificado].

## 5. Matriz de casos

### RED obrigatório

| Defeito | Mutante | Resposta esperada |
|---|---|---|
| Aresta proibida | `batidas_apuraveis` consulta `classificar_export`, com dependência declarada. | **RED**, C1→C2. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:33,70` |
| Ciclo | K9 e `classificar_export` passam a consultar um ao outro, com ambas as dependências declaradas. | **RED**, ciclo entre autoridades. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:71` |
| Leitor que recalcula | Em uma fonte de ensaio curada, repor o predicado próprio de férias. | **RED**, o leitor volta a responder FE05. `app/ferias/models.py:233-234`, `app/templates/ferias/saldo.html:46` |
| Leitor que recalcula, caso HL31 | Repor o filtro independente por igualdade. Ensaio com linha `lido` sob filtro `sem_ciencia`. | **RED**, gaveta 1 × CSV 0. `app/holerite/matriz.py:379-380`, `app/holerite/views.py:1079` |
| Respondedor sem chamador | Reintroduzir `minutos_realizados_do_dia` em `escala/utils.py`, sem referência de produção. | **RED** pela existência. Selo já presente. `app/ponto/tests/test_realizado_do_dia_autoridade.py:176-195` |

Os mutantes de FE05 e HL31 devem ser ensaiados sem a exceção correspondente da catraca, para provar a detecção do defeito. Precedente de mutação em memória: `app/chamados/tests/test_e3_catraca_respondedores.py:650-679`.

### Três controles positivos do ADR

| Caso | Esperado |
|---|---|
| K9 consulta `competencia_entregue` e diretamente a publicação do holerite | **GREEN**, composição autorizada. `app/folha/export.py:730-741` |
| Tela apresenta marcações cruas | **GREEN**, leitura autorizada pela L-025. `app/api/views.py:302-304`, `app/docs/LEIS.md:76` |
| Template consulta `pode_agendar` | **GREEN**, consumo integral do veredito. `app/templates/ferias/_secao_colab.html:57` |

## 6. Arquivos tocados × obras vivas

| Arquivo da P3 | Cruzamento |
|---|---|
| `app/core/juizes.py` | **REGISTRO-LIMPO**, cruzamento certo pelo registro `PENDENTES`. Serializar os pousos. `app/docs/BACKLOG.md:2918`, `app/docs/PROMPTS.md:3573` |
| `app/core/juizes.py` | **COMPETENCIA-PAGA-UM-JUIZ**, possível inscrição do juiz autorizado. Diff efetivo [nao verificado]. `app/docs/BACKLOG.md:2546` |
| `app/core/management/commands/gerar_diagrama.py` e seus selos | Conferir **GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA**, achado do instrumento de geração. `app/docs/BACKLOG.md:1974` |
| Selos AST | **ESMERIL-V2** prevê import-linter e mutantes, registrada sem construir. Reaproveitar os instrumentos existentes. `app/docs/BACKLOG.md:1943` |
| Demais arquivos da guarda | Interseção com diff de obra viva [nao verificado]. |

DIA, INTERVALO, ABONO, VINCULO e COMP possuem cruzamentos nas futuras migrações P4. `app/docs/BACKLOG.md:1929,1953,2326,2546,2923`

### Cláusula pétrea

Os arquivos da extensão mínima acima ficam fora da lista pétrea. `CLAUDE.md:293-305`, `bin/codex_pergunta.sh:338-359`

**`bin/mao_unica.py` é pétrea.** Preservar a representação canônica de `JUIZES` permite evitar esse cruzamento. Alterar sua estrutura exigiria o rito de mão única, opus final e APROVA-DIFF. `bin/mao_unica.py:84-142`, `CLAUDE.md:302-305`

## 7. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| Já faz? | Parcialmente. Existem selos de juiz único, recálculo e existência. Falta integrar a verificação pela matriz de camadas. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:66-76` |
| Quanto afeta? | Dois sítios comprovadamente vivos. Colaboradores, dias, minutos, reais e dinheiro exportado incorretamente [nao verificado]. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:49-64` |
| Cabe na origem? | Sim. Registro de autoridades, resolvedor AST e testes estruturais já existentes. `app/core/juizes.py:3-16`, `app/core/management/commands/gerar_diagrama.py:533-607` |
| Depende de juiz em obra? | A extensão de metadados e guardas cabe na P3 própria. Alteração ou consumo de juiz ainda em unificação passa à obra dona. O cruzamento certo de arquivo com REGISTRO-LIMPO exige serialização. `app/docs/BACKLOG.md:2402,2918`, `app/docs/CORTES.md:855-857` |

## 8. Perguntas de lei

**Zero.**

| Questão examinada | Lei ou corte que responde |
|---|---|
| Fonte da regra e autoridade por pergunta | L-001, L-002. `app/docs/LEIS.md:59-60` |
| Escrita pela porta responsável | L-007. `app/docs/LEIS.md:65` |
| Inscrição de autoridade nova | L-011 e TRAVA JUIZ-NOVO. `app/docs/LEIS.md:69`, `CLAUDE.md:70-72` |
| Leitura direta de marcação | L-025. `app/docs/LEIS.md:76` |
| Leitores e respondedores redundantes | L-110 e L-111. `app/docs/LEIS.md:138-139` |
| Lacuna de lei e baixa de pendência | L-117 e L-118. `app/docs/LEIS.md:140-141` |
| Camada aberta e composição | Corte B e matriz vigente. `app/docs/CORTES.md:863-866`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:19-40` |
| Dependência de juiz em outra obra | Quarta pergunta da ENTRADA-DE-OBRA. `app/docs/CORTES.md:855-857` |

**Próximo passo:** construtor da P3 sobre o registro e os selos existentes, com medição inicial por sítio e os mutantes do ADR. `app/docs/BACKLOG.md:2402`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:66-75`

Leitura encerrada sem alterações de arquivos. Execução dos selos, hash Git da cópia e contagem exaustiva [nao verificado].

## 19/12 20:04 · sessao e72e953e65d6 · - · - · origem=Ronald (tmux)

**Fonte única** — `app/core/juizes.py:1-14,190-364,750-765,1072,1219-1235,1339-1342`. Há 103 inscrições de perguntas e 90 referências distintas. A composição já aparece em prosa para `par_completo` e K9 (`:246-251,354-362`).

Acrescentar camada e composição nessa fonte preservando a identidade família/pergunta e a referência existente equivale a zero juízes novos. A TRAVA exige corte quando se inscreve autoridade ausente (`CLAUDE.md:70-72`, `bin/tests/test_juiz_novo_tem_corte.sh:26-41`, `app/core/juizes.py:329-341`).

- `batidas_apuraveis` está ausente do registro atual, mas tem corte literal em `app/docs/CORTES.md:446` e autoridade reconhecida pela L-025 (`app/docs/LEIS.md:76`).
- `pode_agendar` e `_filtrar_universal` também estão ausentes, embora seus respondedores existam (`app/ferias/models.py:233-234`, `app/holerite/views.py:397-413`). O rito para declará-los está escrito em `.claude/skills/paradas-e-avais/SKILL.md:40-45,61-63`. A unicidade já medida exigida pelo rito permanece [nao verificado].
- O teste do mapa ignora quatro famílias atribuídas por subscript (`bin/tests/test_mapa_juizes.sh:25-40`). A TRAVA ignora nomes de arquivos com dígitos, incluindo três autoridades de `ponto/motor_calculo_v2.py` (`bin/tests/test_juiz_novo_tem_corte.sh:26-28`, `app/core/juizes.py:225,322,1221`).
- O censo de escritores e leitores foi transmitido ao agente principal, incluindo os consumidores diretos, instrumentos indiretos e testes. [nao verificado]

A forma canônica literal de `JUIZES` é exigida por `bin/mao_unica.py:84-142`. Preservá-la permite anexar metadados na mesma fonte sem alterar a projeção consumida pelos instrumentos. Alterar essa projeção exige cuidar dos leitores e do rito da cláusula pétrea (`bin/codex_pergunta.sh:338-359`, `CLAUDE.md:293-305`).

Perguntas de lei demonstradas — **zero**, conforme o ADR, L-011, L-025 e PARADA item 5. Nenhum arquivo foi modificado.

## 19/12 20:02 · sessao 19412febb306 · - · - · origem=Ronald (tmux)

**Selos existentes e ampliação P3**

- **Aresta proibida:** o `@nao-importa` já impede a folha de importar o motor e distingue a leitura autorizada da régua CCT. A cobertura é parcial, por importação. `app/core/tests/test_selo_bolha_nao_importa.py:27-65`.
- **Ciclo entre autoridades:** há algoritmo de percurso de dependências com detecção de ciclo para crons, reutilizável para o grafo das perguntas. A guarda sobre autoridades permanece [nao verificado]. `app/chamados/tests/test_contract_crons.py:463-471`.
- **Leitor que recalcula:** a guarda `fora_da_autoridade` já detecta padrões proibidos. Atualmente isenta arquivos inteiros contendo pendências ou autoridades. `app/ponto/tests/test_contract_juiz_celula.py:48-60`. O classificador AST de chamados distingue formas de recálculo, leitura e escrita, inclusive templates, verificando contagem individual e declarações mortas. `app/chamados/tests/test_e3_catraca_respondedores.py:403-458,485-505,658-679`.
- **Respondedor sem chamador:** existe guarda explícita contra o retorno de `minutos_realizados_do_dia`, mediante inspeção AST das definições e prova de universo. `app/ponto/tests/test_realizado_do_dia_autoridade.py:176-195`. Há ainda censo de órfãos da superfície de batidas, com mutante dedicado. `bin/esmeril_batida_censo.py:203-221`, `bin/tests/test_esmeril_batida_censo.sh:111-120`.

**Menor extensão existente**

O resolvedor `le_o_juiz` do diagrama já reconhece referências por arquivo e símbolo, aliases, imports relativos e reexportações. `app/core/management/commands/gerar_diagrama.py:533-576`. A P3 pode estender esse resolvedor para produzir arestas por função e reaproveitar `classificar_pendente`, que já identifica o escopo onde a pergunta é respondida. `app/core/management/commands/gerar_diagrama.py:579-607`.

A insuficiência atual está expressa no código. O índice recolhe imports do arquivo inteiro e uma leitura em nível de módulo pode corresponder a mero import. `app/core/management/commands/gerar_diagrama.py:520-529,575-576`. Os mutantes existentes cobrem aliases, homônimos, escopo e novos leitores. `app/core/tests/test_selo_diagrama_do_codigo.py:187-259`.

A catraca existente oferece precedentes para dívida nominal que encolhe, baixa obrigatória no mesmo commit, mutação em memória e registro de desconhecidos. `app/ponto/tests/test_contract_juiz_celula.py:70-82,103-110`, `app/chamados/tests/test_e3_catraca_respondedores.py:437-458,491-495`, `app/core/management/commands/gerar_diagrama.py:587-607`.

**Contagem comprovada**

Dois recálculos expressamente classificados como vivos no ADR, FE05 e HL31. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:49-52`, `app/ferias/models.py:233-234`, `app/templates/ferias/saldo.html:46`, `app/holerite/views.py:397-413,1079`, `app/holerite/matriz.py:379-380`. Totais exaustivos por selo [nao verificado].

O verde da catraca com essas dívidas nominais ainda abertas é distinto do verde estrutural, que requer exceções vazias. `app/core/contratos_estruturais.py:21-31`. O contrato a estender é “um juiz por pergunta”, preservando o universo de vinte células da matriz. `app/core/contratos_estruturais.py:7-19,45-59`.

Leitura encerrada sem alterações de arquivos ou execução dos selos.

## 19/12 20:02 · sessao eac9f62b18b7 · - · - · origem=Ronald (tmux)

### Obras vivas e autorização

- A P3 já possui escopo autorizado e lugar na raia INSTRUMENTO. P4 migra uma pergunta por vez. `app/docs/BACKLOG.md:9,2402`, `app/docs/PROMPTS.md:3602`, `app/docs/CORTES.md:863-866`.
- **REGISTRO-LIMPO** compartilha comprovadamente `app/core/juizes.py`. Sua atuação recai sobre `PENDENTES`. Serializar alterações nesse arquivo. O BACKLOG é a fonte única das obras, conforme corte específico. `app/docs/BACKLOG.md:2918`, `app/docs/CORTES.md:800,809`, `app/docs/PROMPTS.md:3573`.
- **COMPETENCIA-PAGA-UM-JUIZ** possui autoridade nova autorizada e menciona `juizes.py` entre seus arquivos. A identidade exata desse caminho e o diff vivo estão [nao verificado]. `app/docs/BACKLOG.md:2546`, `app/docs/PROMPTS.md:2328`.
- **ESMERIL-V2** contempla import-linter e mutantes das autoridades, mas está registrada sem autorização para construir. A P3 aproveita os selos existentes. `app/docs/BACKLOG.md:9,1943`.
- DIA, INTERVALO, ABONO, VINCULO e COMP são cruzamentos potenciais da migração P4. A guarda P3 pode operar sobre metadados, leitores estruturais e mutantes sintéticos. `app/docs/BACKLOG.md:1929,1953,2326,2546,2923`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:60-76`.

### Cláusula pétrea

`app/core/juizes.py`, `app/core/contratos_estruturais.py`, `app/core/mapa/contrato.py`, `bin/gerar_mapa*.py` e testes Django ficam fora da lista pétrea. Um eventual teste em `bin/tests/` deve ser conferido pelo seu conteúdo, pois nomear arquivos da lista fechada o inclui na pétrea. `CLAUDE.md:293-305`, `bin/codex_pergunta.sh:317-359`.

Registrar camada e composição de autoridade já registrada representa zero juízes novos. Inscrever uma autoridade anteriormente ausente do registro aciona a TRAVA, inclusive se sua implementação já existir. `CLAUDE.md:70-72`, `app/docs/LEIS.md:69`, `app/docs/BACKLOG.md:1752`.

### Entrada de obra

1. Já faz parcialmente, pelas guardas de juiz único e existência. Os quatro selos integrados continuam previstos para P3. `app/docs/LEIS.md:60,139`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:66-76`.
2. Há dois recálculos vivos explicitamente reconhecidos pelo ADR. Os 35 IDs são o lote P4. Impacto atual por colaborador, dia, minuto ou real e total de violações [nao verificado]. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:49-64`.
3. Cabe na origem, estendendo registro e guardas estruturais. `app/docs/LEIS.md:59-60,139`.
4. A quarta pergunta está escrita no corte de 19/12. Se a obra muda ou consome juiz, célula ou entrada ainda em unificação por outra obra, vira fatia da dona. Metadados e guardas de autoridades existentes permitem o recorte P3. A interseção com REGISTRO-LIMPO exige serialização. `app/docs/CORTES.md:855-857`, `app/docs/BACKLOG.md:2918`, `app/docs/PROMPTS.md:3573`.

**Perguntas de lei: zero.** L-001, L-002, L-007, L-011, L-025, L-110, L-111, L-117, L-118, L-123 e o corte B respondem ao escopo da guarda. `app/docs/LEIS.md:59-60,65,69,76,138-141,146`, `app/docs/CORTES.md:863-866`.

## 19/12 19:59 · sessao b77829930aeb · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar RED-CERTO e conferir rebase | onde: app/core/tests/test_medida_turno_do_par.py:518

Cura entregue na cópia de trabalho. `py_compile` passou nos 13 arquivos Python alterados. Os seis mutantes passaram em `git apply --check --recount --unidiff-zero`. [nao verificado]

[Diff completo da cura](/tmp/tmp.hIMUyT1888/cura.diff), incluindo o teste novo. [nao verificado]

## D1–D10

- **D1.** F6 recebe o dia julgado e o instante físico no modo marca, ou somente o dia administrativo. Ausência do dia julgado produz recusa explícita. `app/ponto/janelas.py:87-116`.
- **D2.** T1 é consultado depois da deduplicação, exclusivamente para a guarda quando falta o dia forte. Os argumentos do fechamento permanecem como antes. `app/ponto/registro_batida.py:192-233`.
- **D3.** Texto da competência fechada preservado. O catálogo genérico devolvia `OUTRO` para motivos desconhecidos. A nova categoria `DIA_DO_TURNO_DESCONHECIDO` traduz a recusa específica, inclusive no transporte da recusa após rollback do par. `app/ponto/janelas.py:115`, `app/chamados/catalogo/recusa.py:50-59,99-110`, `app/chamados/services/materializacao.py:1709-1713`.
- **D4.** Testemunha recebe o tipo efetivo de cada slot e consulta T1 quando falta o dia forte. K6 conserva precedência sobre F6. `app/chamados/services/materializacao.py:913-935,1021,1046,1684-1694`.
- **D5.** Flip já entrega o dia julgado à F6 e agora recebe recusa quando ele é `None`. Comando de folgas entrega `dia_administrativo=d`. `_meio_dia` removida. `app/ponto/services/flip_batida.py:38-45`, `app/escala/management/commands/lavrar_foto_folgas.py:85-93`.
- **D6.** Recusa encerra a aprovação antes das anotações, foto, ocorrência e transição. A casca entrega o erro pelo `resp`, que encaminha a mensagem para toast HTMX ou mensagem Django. `app/chamados/services/acoes_chamado.py:52-83`, `app/chamados/views.py:449-462`, `app/core/respostas.py:167-174`.
- **D7.** Classificação da projeção física alterada de J para P. Contagem estática da dívida passou de **29 para 28**. `app/ponto/tests/test_contract_no_batida_date.py:258,406`.
- **D8.** Migrações discriminadas abaixo, com asserções existentes preservadas. [Diff da cura](/tmp/tmp.hIMUyT1888/cura.diff).
- **D9.** Oito testes novos com banco e portas reais. `app/ponto/tests/test_guarda_f6_dia_julgado.py:36-214`.
- **D10.** Zero juízes novos, modelos ou migrations. A autoridade permanece em `app/ponto/turnos.py:3074-3100` e a guarda em `app/ponto/janelas.py:87-116`.

## D8 — testes existentes [nao verificado]

| Arquivo e linha | Tratamento |
|---|---|
| `app/ponto/tests/test_f4e_ordem_batida.py:241-243` | Dia forte explícito |
| `app/ponto/tests/test_dia_batida_c1.py:41-55` | Dia forte fornecido à fixture de colisão |
| `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:28-70` | Chamada pública permanece válida |
| `app/ponto/tests/test_registrar_batida.py:32-78` | Chamada pública permanece válida |
| `app/chamados/tests/test_bug_par_projetado.py:684-727,817-822,987-998` | Três consultas diretas e dublê migrados. Teste do chokepoint preservado |
| `app/chamados/tests/test_bug_par_sem_banco.py:152-178` | Mock genérico já aceita a assinatura |
| `app/chamados/tests/test_dia_batida_c1.py:407-425` | Assinatura do dublê migrada |
| `app/ponto/tests/test_dedup_retratada_c2.py:110` | Dublê genérico já compatível |
| `app/escala/tests/test_foto_folga_continua.py:199-206` | Exercita o comando pela porta existente |
| `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39` | Intocado |

Também atualizei o localizador textual do mutante existente de precedência F6/163, necessário pela mudança da tupla do slot. `app/chamados/tests/bug_par_mutantes.py:159`.

## D7 — achado preexistente para o rebase

O instrumento estático encontrou, tanto na base quanto na cura, A1=6, B1=43, pareadores=9 e derivações de dia=46. O registro congelado espera B1=44 e 47 derivações. A diferença é a ocorrência ausente de `dia_posicional_completo`, cuja leitura já usa `dia_das_batidas`. `app/core/tests/test_medida_turno_do_par.py:131-132,229,287`, `app/ponto/propositor.py:341-352`.

Vermelhos previstos por inspeção estática:

- `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit`, linha 518.
- `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit`, linha 548.
- `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao`, linha 625.
- `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca`, linha 768.
- `test_MORDE_dia_novo_sobe_contador_2_e_catraca_fica_RED`, linha 899.

Todos em `app/core/tests/test_medida_turno_do_par.py`. Resultado efetivo da execução [nao verificado].

## RED-CERTO — provas propostas

Seletor dos testes: `ponto.tests.test_guarda_f6_dia_julgado.GuardaF6DiaJulgadoTest`. [nao verificado]

| Teste | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_novembro_fechado_dezembro_aberto_recusa` | M3 permite o ajuste |
| `test_novembro_aberto_dezembro_fechado_recusa` | M2 permite o ajuste |
| `test_abertas_grava_e_dedup_antecede_o_julgamento` | M4 impede a gravação |
| `test_dia_desconhecido_recusa_sem_consultar_so_o_civil` | M1 consulta a competência física e perde a recusa |
| `test_chao_entra_com_as_duas_fechadas_sem_novo_julgamento` | M5 barra a marca de chão |
| `test_folga_administrativa_consulta_as_duas_pontas_do_mes` | Reintroduzir o meio-dia artificial altera a chamada exigida da F6 |
| `test_excecao_recusada_nao_anota_anexa_ou_resolve` | M6 devolve erro de acesso à batida ausente em lugar da recusa |
| `test_conversa_na_virada_testemunha_e_escritor_concordam` | M3 perde novembro na testemunha, M4 perde o dia julgado no escritor |

Provas em `app/ponto/tests/test_guarda_f6_dia_julgado.py:69-214`. Execução dos testes e morte dos mutantes [nao verificado].

### M1 — marca sem dia volta a consultar somente o civil

```diff
diff --git a/app/ponto/janelas.py b/app/ponto/janelas.py
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -104,2 +103,0 @@
-        if data_turno is None:
-            return 'juiz nao respondeu o dia do turno -- ajuste nao gravado'
@@ -108 +106 @@
-        dias = (data_turno, _dloc)
+        dias = (_dloc,) if data_turno is None else (data_turno, _dloc)
```

### M2 — perde a competência física

```diff
diff --git a/app/ponto/janelas.py b/app/ponto/janelas.py
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -108 +108 @@
-        dias = (data_turno, _dloc)
+        dias = (data_turno,)
```

### M3 — perde a competência julgada

```diff
diff --git a/app/ponto/janelas.py b/app/ponto/janelas.py
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -108 +108 @@
-        dias = (data_turno, _dloc)
+        dias = (_dloc,)
```

### M4 — escritor deixa de consultar T1

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -209,3 +208,0 @@
-        if dia_da_guarda is None:
-            from ponto.turnos import dia_do_turno_da_batida
-            dia_da_guarda = dia_do_turno_da_batida(colaborador, tentativa=(timestamp, tipo))
```

### M5 — batida de chão passa pela F6

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -205 +205 @@
-    if not fato_de_chao:
+    if True:
```

### M6 — casca da exceção segue após a recusa

```diff
diff --git a/app/chamados/services/acoes_chamado.py b/app/chamados/services/acoes_chamado.py
--- a/app/chamados/services/acoes_chamado.py
+++ b/app/chamados/services/acoes_chamado.py
@@ -52,2 +51,0 @@
-        if _batida is None:
-            return resp('erro', f'Erro ao aprovar excecao: {_conflito}')
```

**Entrega para certificação pelo Code e pelo opus verificador.** Sintaxe e aplicabilidade dos patches conferidas. Suíte e RED-CERTO [nao verificado]. [nao verificado]

## 19/12 19:58 · sessao 19d4727849e7 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | fichas do lote 35 | perguntas de lei 0 | proximo: registrar P2 e abrir P3 | onde: app/docs/RELATO.md:2139

## 1. Texto do ADR 0004

```markdown
# ADR 0004 — Pirâmide dos juízes com camada aberta

Estado: decidido pelo corte PIRAMIDE-P1-OPCAO-B-1912-1945.

## Por que

O programa PIRAMIDE-DOS-JUIZES organiza as perguntas em quatro camadas:
0 — fatos crus; 1 — juízes de fato; 2 — juízes compostos; 3 — consumidores.
(app/docs/PROMPTS.md:3602)

O P0 fechou 4.344 candidatos: 1.258 a, 1.031 b e 2.055 c.
As 1.031 faces b correspondem a 623 fichas. Das 124 fichas financeiras,
216 faces foram classificadas.
(app/docs/RELATO.md:2130,2158; p0_c15.md:28-205)

O censo parcial encontrou 1.311 pares ficha × sítio, 51 sítios R,
distribuídos por 34 fichas financeiras, com 57 faces.
A ficha HL31 acrescenta uma divergência fora do subtotal financeiro.
(app/docs/RELATO.md:2139; p0_c15.md:28-205)

## Decisão

Corte literal de Ronald:

> um leitor pode ler direto a autoridade do fato quando ela responde a
> pergunta inteira, com composicao declarada, sem ciclo e sem recalcular
> (camada aberta).

Fonte: x_1_corte_b.txt:1.

Este corte substitui, exclusivamente neste ponto, o "ninguém pula camada"
do aval PIRAMIDE-DOS-JUIZES-0612-1820.
(app/docs/PROMPTS.md:3602; x_1_corte_b.txt:1)

A autoridade é identificada pela pergunta e pela função que responde.
Uma composição reúne respostas das autoridades de suas perguntas componentes.
A dependência deve ser declarada e acíclica. O consumidor lê a resposta
publicada; atos de escrita passam pela porta responsável. [nao verificado]
(app/core/juizes.py:3-16; app/docs/LEIS.md:60,65)

O K9 exemplifica a decisão: competência entregue OU holerite publicado. [nao verificado]
A segunda metade consulta diretamente o fato publicado. [nao verificado]
(app/folha/export.py:709-741; app/docs/CORTES.md:482)

A exibição de marcações continua lendo o fato cru pela L-025.
(app/docs/LEIS.md:76)

## Alternativa descartada

Adjacência estrita 3→2→1→0, com exceções individualizadas.
Ela obrigaria a criar intermediários inclusive para composições já autorizadas,
como K9, aumentando a superfície de manutenção.
(app/folha/export.py:730-741; app/docs/CORTES.md:482)

## Consequências

O primeiro lote contém 34 fichas financeiras e HL31.
A migração ocorre uma pergunta por vez, da base para cima.
(x_1_corte_b.txt:2; app/docs/PROMPTS.md:3602)

A matriz P2 identifica as dependências permitidas. A P3 verifica arestas,
ciclos, recálculos e respondedores redundantes, inclusive sem chamador.
(app/docs/LEIS.md:60,139; app/core/juizes.py:3-16)

A contagem exaustiva das violações por camada e o impacto em produção
permanecem [nao verificado].

## Padrão realizado

Single Source of Truth e Aggregate Root, com Single Writer Principle
para os atos persistentes e Architecture Conformance Test para a guarda.
(app/docs/GLOSSARIO.md:11-15; app/docs/PLANO-PADROES.md:49-59)

## Armadilha

Um consumidor pode consultar diretamente dois fatos e, com eles, reproduzir
uma pergunta que já possui juiz composto. Isso continua sendo segundo juiz.

Exemplo: o template de férias combina estado adquirido e saldo positivo,
repetindo a resposta de pode_agendar.
(app/templates/ferias/saldo.html:46; app/ferias/models.py:233-234)

## Selo futuro

A guarda consulta as autoridades por pergunta, verifica suas dependências
e exige mutantes que reproduzam os quatro defeitos.
A conferência dos imports entre módulos mantém seu contrato próprio.
(app/core/mapa/contrato.py:15-30,91-113; app/docs/LEIS.md:139)
```

## 2. Matriz de dependências

A unidade da matriz é a **pergunta respondida**, com sua autoridade e camada. Um módulo pode abrigar funções de papéis diferentes. `app/core/juizes.py:3-16`, `app/docs/PROMPTS.md:3602`

**P** = permitido. **C** = permitido com condição. **X** = proibido. Toda dependência entre autoridades está sujeita à composição declarada, à ausência de ciclos e à vedação do recálculo do corte B. `x_1_corte_b.txt:1-3`

| Quem lê ↓ / Quem é lido → | C0 — Fato cru | C1 — Juiz de fato | C2 — Juiz composto | C3 — Consumidor |
|---|---|---|---|---|
| **C0 — Fato cru** | C | X | X | X |
| **C1 — Juiz de fato** | P | C | X | X |
| **C2 — Juiz composto** | C | P | C | X |
| **C3 — Consumidor** | C | C | P | C |

### Condições e exemplos dos 16 pares

| Aresta | Condição verificável | Exemplo na cópia |
|---|---|---|
| 0→0 | Identidade, relacionamento ou leitura necessária à porta canônica e à idempotência. | Reuso e criação de batida em `app/ponto/registro_batida.py:186-225`. |
| 0→1 | Um fato de chão conserva sua existência independentemente do veredito posterior. Guardas de atos pertencem ao papel da porta. | Registro da batida em `app/ponto/registro_batida.py:171-212`. Ocorrência proibida concreta [nao verificado]. |
| 0→2 | A constituição do fato cru independe do julgamento composto. | A porta recebe `data_turno` para o recálculo em `app/ponto/registro_batida.py:171-181`. Ocorrência proibida [nao verificado]. |
| 0→3 | A apresentação por um consumidor jamais constitui a autoridade do fato. | Entidade e porta de batida em `app/ponto/models.py:26-57`, `app/ponto/registro_batida.py:171`. Ocorrência proibida [nao verificado]. |
| 1→0 | Consultar os insumos elementares da própria pergunta. | `batidas_apuraveis` consulta as batidas e sua retratação em `app/ponto/turnos.py:2992-3024`. |
| 1→1 | Perguntas elementares distintas, resposta integral da autoridade consultada e dependência acíclica. | `app/escala/alimentacao.py:213-224` consulta `tem_vigencia_declarada`, definida em `:197-204`. |
| 1→2 | Se a resposta exige composição de vereditos, a pergunta pertence à C2. | Fronteira demonstrada por `par_completo` em `app/ponto/turnos.py:2182-2202`. Ocorrência ascendente proibida [nao verificado]. |
| 1→3 | O veredito elementar independe da apresentação ou do contador. | `tem_gps`, `app/ponto/services/geofence.py:126-145`. Ocorrência proibida [nao verificado]. |
| 2→0 | A leitura direta do fato responde integralmente a uma pergunta componente. | K9 consulta a publicação do lote em `app/folha/export.py:733-738`. |
| 2→1 | Composição dos vereditos das autoridades elementares. | Exportação consulta `codigo_dominio_e_numerico` em `app/folha/export.py:982-993`, autoridade em `app/colaboradores/services/cadastro.py:53`. |
| 2→2 | Composição de perguntas distintas, declarada e acíclica. | `par_completo` consulta autoridades de turno em `app/ponto/turnos.py:1864,2094,2182-2202`. |
| 2→3 | Uma tela, relatório ou contador não ganha papel de autoridade do veredito. | A fronteira é expressa na L-002, `app/docs/LEIS.md:60`. Ocorrência proibida concreta [nao verificado]. |
| 3→0 | A pergunta de apresentação é integralmente respondida pelo fato cru. | Exibição das marcações em `app/api/views.py:302-304`. |
| 3→1 | Consumir integralmente o predicado publicado. | Contagem de GPS em `app/ponto/views.py:495`, autoridade em `app/ponto/services/geofence.py:126`. |
| 3→2 | Consumir a resposta composta, preservando seu universo. | Template consulta `pode_agendar` em `app/templates/ferias/_secao_colab.html:57`, autoridade em `app/ferias/models.py:233`. |
| 3→3 | Transporte, navegação ou formatação de uma resposta publicada, sem derivação de regra de negócio. | `app/holerite/views.py:80-96` fornece a apresentação consumida por `app/templates/holerite/_quadrinho_celula.html:11-20`. |

### A leitura do fato cru em tela de marcações

**C3→C0, expressamente permitida pela L-025.** A pergunta é quais marcações ocorreram. Para apuração, a pergunta é quais batidas são apuráveis, cuja autoridade é C1. A API exemplifica os dois papéis ao listar marcações e consultar separadamente o juiz do turno. `app/docs/LEIS.md:76`, `app/api/views.py:302-314`, `app/ponto/turnos.py:2992-3024`

A persistência de um veredito pela porta responsável e sua leitura posterior precisam conservar a identidade da pergunta e da versão do fato. Isso permite representar as três naturezas da célula previstas no ADR 0003. `app/docs/ADR/0003-celula-tres-naturezas.md:93-102,117-125`

## 3. Lista nominal do primeiro lote

### Conferência da contagem

Recontagem da coluna R do x_4, cruzada com as faces financeiras do x_3. `p0_c15.md:28-205`, `app/docs/RELATO.md:2139`

| Grupo | Fichas com R próprio | Faces | Sítios R |
|---|---:|---:|---:|
| Colaboradores | 3 | 7 | 7 |
| API | 5 | 5 | 6 |
| Relatórios | 2 | 2 | 2 |
| Holerite | 5 | 7 | 7 |
| Férias | 6 | 10 | 6 |
| Pautas | 2 | 5 | 3 |
| Config e inteligência | 4 | 7 | 10 |
| Fichas c5 | 7 | 14 | 10 |
| **Subtotal financeiro** | **34** | **57** | **51** |
| HL31 | 1 | 1 | 1 |
| **Primeiro lote** | **35** | **58** | **52** |

**Fecha em 35.** Há uma particularidade na contagem literal de células preenchidas da coluna R. A linha HL19 remete à HL31 e contém texto, mas nenhum sítio R próprio. Contando a remissão como ficha adicional, apareceriam 36 IDs, sendo **HL19 a diferença única**. `app/holerite/views.py:550,1079`, anexo x_4, linha HL19.

Nas tabelas seguintes, os caminhos partem de `app/`, com exceção de `bin/` e `mensageria/`. Os sítios e consumidores são os nominais do P0 fornecidos nos anexos x_3 a x_5. As coordenadas atualizadas na cópia são indicadas quando conferidas. Nas faces atualmente classificadas como C3 ou com vários respondedores, a autoridade definitiva da migração permanece [nao verificado]. `app/core/juizes.py:3-16`

### Colaboradores

| ID e pergunta | Autoridade atual e camada | Sítios R | Outros consumidores | Dinheiro |
|---|---|---|---|---|
| **CO18** — Quantos dias úteis multiplicam VT e VA? | `colaboradores/models.py:993`, C2 | `inteligencia/views.py:152,460` | `colaboradores/models.py:825`, `colaboradores/views.py:2235`, `inteligencia/views.py:148,452`, `templates/colaboradores/linhas_transporte.html:59` | Estimativa de custo. |
| **CO45** — Que lançamentos entram na conferência, CSV e consulta pessoal? | `colaboradores/views.py:1754,1984,2015`, C3 | Mesmo arquivo `:1992,2020`. Na cópia, `:2044-2046,2072`. | `colaboradores/urls.py:68,72,73`, `views.py:1773,1839,1856,1857,2001,2021`, `templates/colaboradores/beneficios_lista.html:24,59,63`, `_tabela_beneficios.html:23,36`, `beneficios_colaborador.html:26` | Conferência dos valores dos benefícios. |
| **CO48** — Que linha de VT e valor de VA entram na configuração? | `colaboradores/views.py:2212,2244,2253`, C3 | `colaboradores/models.py:826`, `inteligencia/views.py:152,460` | `colaboradores/urls.py:78,79,80`, `views.py:2234,2235,2248,2269`, `inteligencia/views.py:160,481`, `models.py:825`, `templates/colaboradores/linhas_transporte.html:59,61`, `templates/core/config/hub.html:52` | Insumos do custo de VT e VA. |

### API

| ID e pergunta | Autoridade atual e camada | Sítios R | Outros consumidores | Dinheiro |
|---|---|---|---|---|
| **AP12** — De quem é o PDF e quando download sela o visto? | `api/views.py:1196`, C3, P0 `:1214` | `holerite/views.py:1289` no P0. Escritores atuais `holerite/views.py:1296` e `api/views.py:1229`. | `api/urls.py:77`, `api/views.py:1206,1288`, `holerite/matriz.py:474`, `holerite/views.py:1091,1487`, `holerite/servicos.py:103` | Visto, ciência e guarda de substituição do holerite. |
| **AP13** — Quando o titular pode assinar ciência? | `api/views.py:1239`, C3, P0 `:1257` | `holerite/views.py:1508`, P0 `:1492`. Escritas `:1533` e `api/views.py:1277`. | `api/urls.py:79`, `api/views.py:1197`, `holerite/comprovante.py:26,35`, `matriz.py:160`, `motor.py:442`, `views.py:1019,1092,1173`, `management/commands/lembrar_holerites.py:50,79`, `servicos.py:70` | Ciência protege a substituição. |
| **AP20** — Que opção de hora é ofertável? | `api/views.py:2515`, C3 | `api/views.py:2519-2522` | `api/views.py:2535,2629`, `api/urls.py:92,93`, `chamados/services/disputa_emissao.py:1439,1471` | Valores ofertados no ato de resposta. Consumo nativo [nao verificado]. |
| **AP24** — Quando prontidão vem de snapshot, empresa ao vivo ou frota? | `api/views_mensageria.py:166`, C3 | Mesmo arquivo `:272,283` | `api/urls.py:21`, `api/views_mensageria.py:285`, `mensageria/nucleo/core_client.py:131,142`, `mensageria/nucleo/ferramentas.py:1239` | Conferência de prontidão da folha. |
| **AP28** — Quem aparece sem plano, adesão ou código cadastral? | `api/views_mensageria.py:1208`, C3. Autoridade do código `colaboradores/services/cadastro.py:53`, C1 | `api/views_mensageria.py:1284-1288` | `api/urls.py:20`, `api/views_mensageria.py:1271`, `mensageria/nucleo/core_client.py:421`, `mensageria/nucleo/ferramentas.py:1366,1371,1372`, `folha/export.py:946,978,982` | Guarda do código no TXT. Código `ABC` distingue os predicados. |

### Relatórios e holerite

| ID e pergunta | Autoridade atual e camada | Sítios R | Outros consumidores | Dinheiro |
|---|---|---|---|---|
| **RL09** — Em qual universo medir e publicar divergência? | `relatorios/management/commands/cartao_x_txt_divergentes.py:26`, C3 | `bin/gate_cobranca.sh:63` | `folha/porta_export.py:703`, `bin/gate_cobranca.sh:40`, `bin/placar_code.sh:330` | Guarda do TXT. Ausência de medição convertida em zero. |
| **RL18** — Que pessoas compõem o lote conforme situação? | `relatorios/services.py:124`, C2 | `relatorios/views.py:1266` | `relatorios/services.py:247` | Universo de conferência coletiva. |
| **HL07** — Quem conta como publicado, ausente ou transferido? | `holerite/matriz.py:59,138`, C3 | `holerite/views.py:259-304`, `holerite/matriz.py:262-265` | `matriz.py:207,286`, `views.py:72,182,798`, `templates/holerite/_quadrinho_celula.html:13`, `templates/core/_barra_gestao.html:67` | Presença do comprovante e ciência. |
| **HL23** — Quando avulso publica ou substitui? | `holerite/views.py:1144`, C3, P0 `:1142` | `holerite/motor.py:439-448` | `holerite/urls.py:8`, `templates/holerite/_drawer_modo_avulso.html:11`, `holerite/matriz.py:154`, `views.py:262`, `api/views.py:1189` | Publicação e preservação do comprovante assinado. |
| **HL26** — Que entrega carimba sessão ou visto? | `holerite/views.py:1276,1456`, C3, P0 `:1274,1440` | P0 `holerite/views.py:1454`, `api/views.py:1247`. Escritores atuais `holerite/views.py:1296`, `api/views.py:1229`. | `holerite/views.py:1091,1337,1485`, `urls.py:46`, `templates/holerite/ver.html:169`, `_celula_lista.html:136`, `matriz.py:474`, `servicos.py:103` | Pré-condição da ciência. |
| **HL27** — Que fato satisfaz a prova de entrega? | `holerite/views.py:1486`, C2, P0 `:1470` | `templates/holerite/meus.html:52-54` | `holerite/views.py:1526`, `api/views.py:1270` | Guarda da assinatura. |
| **HL28** — Quando o titular assina e qual ato único fica? | `holerite/views.py:1508`, C3, P0 `:1492` | `api/views.py:1282-1298` no P0. Porta atual `:1239`, escrita `:1277`. | `holerite/urls.py:53`, `templates/holerite/meus.html:15`, `holerite/views.py:850,900,1019,1086,1173`, `motor.py:439`, `matriz.py:160,497`, `api/views.py:1196`, `holerite/servicos.py:70`, `management/commands/lembrar_holerites.py:50,79` | Assinatura protege linha anterior contra substituição. |

### Férias

| ID e pergunta | Autoridade atual e camada | Sítios R | Outros consumidores | Dinheiro |
|---|---|---|---|---|
| **FE05** — Qual ciclo permite oferecer agendamento? | `ferias/models.py:233`, `pode_agendar`, C2 | `templates/ferias/saldo.html:46` | `ferias/views.py:224`, `management/commands/listar_ferias_dp.py:103`, `templates/ferias/_secao_colab.html:57` | Oferta de reserva. |
| **FE06** — Quando oferecer venda e qual quantidade gravar? | `ferias/models.py:241`, `ferias/services.py:917`, C2/C3 | `core/views_ia.py:544` | `ferias/urls.py:17`, `views.py:1036`, `templates/ferias/_secao_colab.html:81`, `ferias/services.py:301,349,538`, `core/views_ia.py:550` | Abono e redução de saldo. |
| **FE07** — Que ciclo pode ser excluído e o que ocorre com filhos cancelados? | `ferias/models.py:245`, `ferias/services.py:864`, C2/C3 | `ferias/services.py:872` | `ferias/urls.py:24`, `views.py:924`, `templates/ferias/_secao_colab.html:100` | Estoque e espelho por origem. |
| **FE08** — Qual agendamento oferece cancelamento comum? | `ferias/models.py:340`, C2 | `ferias/services.py:652` | `ferias/urls.py:18`, `views.py:846`, `templates/ferias/_secao_colab.html:159` | Devolução de reserva e retirada de cobertura. |
| **FE09** — Que estado admite correção administrativa comum ou de concluída? | `ferias/models.py:344,351`, `ferias/views.py:421`, C2/C3 | `ferias/services.py:678-679` | `ferias/urls.py:19,20`, `views.py:391,439,614`, `templates/ferias/_secao_colab.html:141,161,163` | Reserva e validade da ausência. |
| **FE25** — Que empresa e situação selecionam o PDF? | `ferias/views.py:761`, C3 | `ferias/views.py:65-75` | `ferias/urls.py:8`, `views.py:776`, `templates/ferias/lista.html:69`, `relatorios/services.py:312,339` | Conferência de direito e saldo. |

### Pautas, configuração e inteligência

| ID e pergunta | Autoridade atual e camada | Sítios R | Outros consumidores | Dinheiro |
|---|---|---|---|---|
| **PA03** — Que universo compara pago e devido e em qual grupo cai a pessoa? | `pautas/management/commands/pauta_pago_x_devido_exportada.py:74,98`, C2/C3 | Mesmo comando `:126`, `escala/folgas.py:840-853` | Comando `:93,154,160,166,223` | Conferência do pago e devido. |
| **PA10** — Quando gravar leitura, conclusão automática ou cancelamento? | `pautas/services.py:227,279,304`, C3 | `pautas/views.py:58` | `pautas/management/commands/pauta_folga_nao_definida_exportada.py:62`, `pauta_pago_x_devido_exportada.py:273`, `pautas/views.py:123`, `templates/core/_copiloto.html:432` | Cancelamento da conferência. |
| **CF02** — Que elos rodam depois da raiz, com qual ordem e empresas? | `config/crons.py:1867,1875`, C2/C3 | `config/crons.py:1998` | `config/crons.py:1912,1955`, `core/management/commands/crons.py:40`, `bin/encadeado.sh:64` | Sequência de retrato e selo financeiro. |
| **IN06** — Que datas e empresa o painel aceita ou assume? | `inteligencia/views.py:32`, C1/C2 | `templates/inteligencia/index.html:253` | `inteligencia/views.py:61,208,449,511`, `templates/inteligencia/index.html:254,270,358` | Escopo da conferência. |
| **IN07** — Quais valores de VA e VT compõem total e detalhe? | Faces `inteligencia/views.py:55,445`, C3. Autoridade de custo `colaboradores/models.py:821`, C2 | `inteligencia/views.py:152,160,460,481` | `inteligencia/urls.py:7,9`, `templates/inteligencia/index.html:206,210,214,364` | Total e detalhe de custo. |
| **IN08** — Que indicadores e limites de jornada entram no detalhe e PDF? | `inteligencia/views.py:202,496`, C3 | Mesmo arquivo `:116,388,402,538` | `inteligencia/urls.py:8,10`, `views.py:591`, `templates/inteligencia/index.html:187,191,195,254,276` | Conferência de jornada, HE e DSR. |

### Fichas c5

As camadas abaixo foram classificadas pelo papel das funções examinadas na cópia, pois o x_5 contém as fichas da c14. As coordenadas históricas continuam identificando as faces do lote. `p0_c15.md:170-190`

| ID e pergunta | Autoridade atual e camada | Sítios R | Outros consumidores | Dinheiro |
|---|---|---|---|---|
| **H15** — Quantos minutos fixos de HE a escala declara antes e depois? | `escala/models.py:319`, template C1, `:1357`, vínculo/célula C2. P0 `:310,1221` | `ponto/management/commands/gerar_celulas.py:128,129` | `escala/models.py:1250`, `colaboradores/services/calendario.py:522`, `ponto/services/espelho.py:732`, `ponto/motor_calculo_v2.py:1533,1830,1890,1938,2549,2550`, `templates/escala/wizard_tipo_escala.html:189,194`, `_wizard_preview.html:9` | HE declarada e DNA da célula. |
| **NE2** — Qual é a data-limite da âncora do vínculo? | `escala/models.py:1085,1113`, C1. P0 `:949,977` | `escala/services/fase_na_tela.py:25`, C3 | `colaboradores/services/vinculo.py:134`, `management/commands/corrigir_escala_retroativa.py:185`, `escala/services/fase_na_tela.py:31,72,86`, `colaboradores/views_fase.py:58`, `templates/colaboradores/partials/_fase_12x36.html:8,11,12,15,23,27,32,36`, `painel_vinculo.html:176` | Previsto e falta decorrentes da fase. |
| **NC4** — Qual resposta entra no lote e segue elegível sob trava? | `chamados/services/validacao.py

[truncado em 20000 de 38413 caracteres]

## 19/12 19:57 · sessao 2599286299ee · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code roda suite e mutante | onde: app/ponto/tests/test_cadastro_futuro_c5.py:73

### Cura

`PORTA_NOMES` inclui `_dia_apos_desligamento`, carregando a função real da porta pelo AST. Nenhuma alteração em produção, testes ou asserções além da lista de funções. `app/ponto/tests/test_cadastro_futuro_c5.py:71-73,89-92`

### Conferência D3

| Carregador | Motivo pelo qual não quebra |
|---|---|
| C3 | Herda o carregador de dependências da base e o usa também para o gerador. `app/ponto/tests/test_cadastro_futuro_c3.py:19,295` |
| C5b | Herda o carregador da base para regeneração. No gerador, o colaborador sem `data_demissao` evita a chamada da auxiliar. `app/ponto/tests/test_cadastro_futuro_c5b.py:88,253`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:321`, `app/ponto/portas/celula.py:1471,1482` |
| C5e | Usa o carregador da base. Os testes de `hoje=None` também interrompem a execução pela guarda de entrada. `app/ponto/tests/test_cadastro_futuro_c5e.py:38,174,182` |
| Cadastro futuro sem banco | Carrega transitivamente as dependências por AST. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:36,404`, `app/chamados/tests/e4_apoio.py:23-40` |
| Razão sobra C15N | A fixture usa `SimpleNamespace` sem `data_demissao`, preservando o curto-circuito do gerador. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:58,279`, `app/ponto/portas/celula.py:1471,1482` |
| Reverter exportada | Extrai e executa `reverter_regeneracao_dia`. `app/ponto/tests/test_reverter_exportada_sem_banco.py:498-499,526` |
| Feriado matriz P1 | Executa o fonte completo em seu namespace, incluindo a auxiliar. `app/colaboradores/tests/test_feriado_matriz_p1.py:91-92` |

### Prova

- `python3 -m py_compile` e `git diff --check` passaram. `app/ponto/tests/test_cadastro_futuro_c5.py:73`
- Mutante proposto: retirar `_dia_apos_desligamento` de `PORTA_NOMES`, reproduzindo o `NameError` na chamada da porta. `app/ponto/tests/test_cadastro_futuro_c5.py:73`, `app/ponto/portas/celula.py:353`
- Suite e morte do mutante [nao verificado]. [nao verificado]

### Diff

```diff
 PORTA_NOMES = {'regenerar_celulas_vinculo', 'reverter_regeneracao_dia', 'desfazer_julgamento_da_futura',
-               '_valor_da_trilha', 'salvar_e_emitir', 'emitir_evento_celula', '_emitir_eventos_das_folgas_reescritas'}
+               '_valor_da_trilha', 'salvar_e_emitir', 'emitir_evento_celula', '_emitir_eventos_das_folgas_reescritas',
+               '_dia_apos_desligamento'}
```

## 19/12 19:53 · sessao fa1865740f46 · - · - · origem=Ronald (tmux)

O primeiro lote fecha em **35 fichas**, sendo 34 financeiras com 57 faces e HL31 com uma face. A contagem preserva os IDs do x_4, conforme o corte B.

A conferência da cópia encontrou distinções relevantes para a triagem.

- **NK28:** o leitor atual já consulta `estado_da_porta`. O recálculo histórico não está confirmado na cópia. `app/folha/porta_export.py:1367,1428–1429`
- **NK30:** o ramo sem vigência preserva informação das batidas na tela por corte explícito. `app/ponto/services/espelho.py:1224,1231–1242`
- **NC4:** uma escolha afirmativa recebe classe A no juiz genérico e classe C no juiz específico do lote. O comando consulta o primeiro. `app/chamados/juizes.py:2244–2257`, `app/chamados/services/validacao.py:1320–1325`, `app/chamados/management/commands/validar_classe_a.py:41`
- **NK31:** o relatório de empates ativos e o juiz de aplicação vigente examinam universos diferentes. `app/core/services/aplicacao_convencao.py:59–64`, `app/core/regua_cct.py:258–274`

A lista completa, os consumidores, as classificações e as coordenadas atualizadas foram encaminhados ao agente principal. Efeito monetário em produção permanece [nao verificado].

## 19/12 19:52 · sessao 8b199c8142fa · - · - · origem=Ronald (tmux)

Ordem de triagem P4, preservando uma pergunta por fatia. A ordenação decorre das dependências publicadas e precisa de confirmação no dossiê de cada mudança. `app/docs/PROMPTS.md:3602`

| Ordem | Ficha | Motivo |
|---:|---|---|
| 1 | NE2 | Limite elementar da âncora. `app/escala/models.py:1113` |
| 2 | H15 | Minutos de HE declarada antes de congelar DNA. `app/ponto/management/commands/gerar_celulas.py:128-131` |
| 3 | NK25 | Associação de código e unidade antes dos leitores de rubrica. `app/folha/rubricas.py:11-17` |
| 4 | NK31 | Vigência da aplicação da convenção antes da composição financeira. `app/core/regua_cct.py:261-274` |
| 5 | IN06 | Janela do painel antes dos indicadores. `app/inteligencia/views.py:32` |
| 6 | AP28 | Validade cadastral antes da conferência do TXT. `app/colaboradores/services/cadastro.py:53`, `app/folha/export.py:978-984` |
| 7 | CO18 | Dias úteis antes da composição dos benefícios. `app/colaboradores/models.py:993` |
| 8 | CO48 | Insumos de VT e VA. `app/colaboradores/views.py:2212,2244,2253` |
| 9 | FE05 | Oferta de agendamento. `app/ferias/models.py:233` |
| 10 | FE06 | Venda e quantidade. `app/ferias/models.py:241` |
| 11 | FE07 | Exclusão de ciclo. `app/ferias/models.py:245` |
| 12 | FE08 | Cancelamento comum. `app/ferias/models.py:340` |
| 13 | FE09 | Correção administrativa. `app/ferias/models.py:344,351` |
| 14 | NK30 | Composição do cálculo por vigência. `app/ponto/services/fechamento.py:167` |
| 15 | NC4 | Elegibilidade antes do ato do lote. `app/chamados/services/validacao.py:1136,1300,1374` |
| 16 | AP20 | Oferta das opções do ato. `app/api/views.py:2515` |
| 17 | HL27 | Prova de entrega antes da ciência. `app/holerite/views.py:1470` |
| 18 | HL26 | Unificação dos carimbos da entrega. `app/holerite/views.py:1274,1440` |
| 19 | AP12 | Download e primeiro visto pela autoridade da entrega. `app/api/views.py:1214` |
| 20 | HL28 | Ato único de assinatura. `app/holerite/views.py:1492` |
| 21 | AP13 | Guarda da assinatura na API. `app/api/views.py:1257` |
| 22 | HL23 | Substituição condicionada à ciência. `app/holerite/motor.py:439-448` |
| 23 | HL07 | Composição da população de documentos e estados. `app/holerite/matriz.py:59,138` |
| 24 | RL09 | Medição que alimenta o portão da exportação. `app/folha/porta_export.py:703-708` |
| 25 | NK28 | Estado final da tentativa. `app/folha/porta_export.py:1271` |
| 26 | PA03 | Comparação pago/devido após composição do fechamento. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` |
| 27 | PA10 | Cancelamento da conferência. `app/pautas/services.py:304` |
| 28 | RL18 | Universo do PDF em lote. `app/relatorios/services.py:124` |
| 29 | FE25 | Conferência por PDF depois das guardas de férias. `app/ferias/views.py:761` |
| 30 | CO45 | Recortes de consulta de benefícios. `app/colaboradores/views.py:1754,1984,2015` |
| 31 | IN07 | Total e detalhe após dias, valores e janela. `app/inteligencia/views.py:152,160,460,481` |
| 32 | IN08 | Indicadores depois da janela e do fechamento. `app/inteligencia/views.py:116,388,402,538` |
| 33 | AP24 | Prontidão depois dos classificadores da folha. `app/api/views_mensageria.py:272,283` |
| 34 | HL31 | CSV depois da autoridade do universo/estado. `app/holerite/views.py:395-411,1079` |
| 35 | CF02 | Orquestração dos leitores e dos selos. `app/config/crons.py:1867,1875,1998` |

**Destinos de arquivo comum**

- **INTERVALO e DIA:** H15 possui consumidores no motor. Alteração desse arquivo entra na dona e exige `!` de escopo próprio. A cura estrita em `gerar_celulas.py:128-131` ainda não demonstra arquivo comum com INTERVALO. `app/docs/BACKLOG.md:2923`, `app/docs/CORTES.md:834-841`.
- **DIA, VINCULO, COMPETENCIA e ABONO:** NK30 compartilha `espelho.py` e `fechamento.py`. DIA recebeu expressamente a entrada única do juiz do espelho e fechamento. VINCULO lista espelho entre seus sítios. COMPETENCIA e ABONO registram alterações de fechamento. `app/docs/CORTES.md:834-838`, `app/docs/BACKLOG.md:1953,2546`, `app/docs/RELATO.md:1282`. O diff preciso das cópias vivas fica [nao verificado].
- **DIA:** NC4 pode exigir mudança em `validacao.py`, arquivo registrado em diff da DIA. `app/docs/RELATO.md:2247`.
- **DIA/COMPETENCIA:** AP12, AP13, AP20, HL26, HL28 têm autoridade ou R em `api/views.py`, comprovadamente comum às obras. CO45 e CO48 têm autoridade/R em `colaboradores/views.py`, também registrado como comum na mesma passagem. `app/docs/RELATO.md:1048`.
- **VINCULO:** CO45/CO48 também cruzam `colaboradores/views.py` se esse entrar no diff. `app/docs/BACKLOG.md:1953`.
- **COMPETENCIA:** AP28/AP24 entram na dona caso a migração toque `folha/export.py`. `app/docs/BACKLOG.md:2546`.

A regra de destino da dona decorre da instrução do usuário e encontra precedente em `app/docs/CORTES.md:792`. A cópia de `CLAUDE.md:233-239` contém três perguntas, e o registro literal da quarta com a formulação pedida permanece [nao verificado]. Arquivo comum já exige serialização em `app/docs/PROMPTS.md:3573`.

**Autorizações próprias:** NE2, H15, NK30 e PA03 merecem marcação preventiva de `!` se a migração envolver dado de escala/vínculo, motor de ponto ou gravado exportado. NC4 e NK28 merecem marcação quanto ao gravado exportado caso a migração passe a alterá-lo. A comparação PA03 já consulta devido com `somente_leitura=True` e `calcular_devido=True` em `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126-128`. O fluxo de folga também distingue leitura do devido da escrita `app/escala/folgas.py:834-853`. A necessidade efetiva de qualquer desses atos na futura construção permanece [nao verificado]. O aval para os 14 sítios do motor da DIA tem escopo literal. `CLAUDE.md:190-192`, `app/docs/CORTES.md:836-837`.

## 19/12 19:51 · sessao 83f5894a065c · - · - · origem=Ronald (tmux)

Matriz e ADR encaminhados ao agente principal, com referências verificadas na cópia. O corte B preserva a hierarquia semântica por pergunta, permite acesso direto à autoridade e exige composição declarada, acíclica e sem recálculo.

As arestas proibidas sem ocorrência nominal demonstrada permanecem [nao verificado]. A leitura de marcações cruas em C3→C0 é expressamente autorizada por `app/docs/LEIS.md:76` e exemplificada em `app/api/views.py:302-304`.

## 19/12 19:50 · sessao 9adbcc8f1fa0 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar RED-CERTO e Opus verificar diff | onde: app/chamados/tests/test_implausivel_exige_motivo.py:133

**P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO**

Cura construída. Compilação de sintaxe aprovada, `git diff --check` aprovado e cinco mutantes conferidos quanto à aplicabilidade.

[Diff completo, incluindo os testes novos](</tmp/tmp.IkjzF2SNhb/p14.patch>). [nao verificado]

Execução da suíte, RED e morte dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## Decisões

- **D1.** Argumento exclusivamente nomeado, normalização dos espaços, estado cadastrado e recusa antes do carimbo. `app/chamados/services/validacao.py:57`, `:707`, `:795`.
- **D2.** Trilha `val_perg_disp` registra hora respondida, prevista, diferença, motivo, autor e valores antes/depois. A descrição original é preservada nas validações comuns. `app/chamados/services/validacao.py:881-896`. O aceite de folga usa `FOLGA_CONTESTA`, código que o juiz não consegue interpretar como hora. A porta de folga foi preservada. `app/chamados/services/validacao.py:92`, `:509-511`, `app/chamados/juizes.py:2066-2076`, `:2265-2285`.
- **D3.** Detalhe e fio encaminham o motivo e devolvem `aviso` com a mensagem do service. O Resolver encaminha o motivo e devolve `ok=False` com a mesma mensagem, pelo contrato existente. `app/chamados/services/acoes_disputa.py:24`, `:41`, `app/ponto/services/veredito_celula.py:313-316`.
- **D4.** A declaração em texto deixa de confirmar automaticamente. A resposta já gravada permanece disponível ao administrador pela listagem de perguntas vivas. `app/chamados/services/declaracao_texto.py:732-749`, `app/chamados/juizes.py:1619-1629`, `app/chamados/services/acoes_chamado.py:365-369`, `app/templates/chamados/detalhe_local.html:289-291`.
- **D5.** Os três formulários apresentam o rótulo visível, `required` e `maxlength="300"` no ramo do alerta. O servidor também recusa motivos superiores a 300 caracteres. `app/templates/chamados/partials/_pergunta_card.html:85-89`, `app/templates/chamados/partials/modal_fio.html:305-309`, `app/templates/ponto/partials/_veredito_dia.html:22-31`, `app/chamados/services/validacao.py:804-806`.
- **D6.** POST legado sem motivo recebe a recusa da nova guarda. O código da base extrai campos conhecidos do POST, permitindo o campo adicional do template novo. Os contratos de renderização cruzada permanecem nos testes existentes. `app/chamados/tests/test_implausivel_exige_motivo.py:107-134`, base `app/chamados/services/acoes_disputa.py:21-24`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:133-165`. Compatibilidade em execução [nao verificado].
- **D7.** Novos testes pelas portas reais do detalhe, fio, modal, Resolver, service e declaração em texto. A comparação de estado abrange pergunta, decisões, batidas e auditoria. `app/chamados/tests/test_implausivel_exige_motivo.py:81`, `:133-239`.
- **D8.** Adequações dos testes existentes listadas abaixo. [nao verificado]
- **D9.** A cura utiliza o juiz existente `motivo_implausivel_validacao`. Inventário das alterações disponível no [diff completo](</tmp/tmp.IkjzF2SNhb/p14.patch>). `app/chamados/services/validacao.py:795`.

## Testes existentes adequados [nao verificado]

| Arquivo | Caso |
|---|---|
| `app/chamados/tests/test_validacao_implausivel.py:75` | Confirmação de 05:00 contra 17:00. |
| `app/chamados/tests/test_service_validar_puro.py:86` | Confirmação pelo service puro. |
| `app/chamados/tests/test_bug31_irma_orfa.py:90` | Resposta de 07:00 contra saída prevista às 19:00. |
| `app/chamados/tests/test_bug_par_projetado.py:334` | Volta de 14:00 contra 02:00. |
| `app/chamados/tests/test_e3_porta_A_reabrir_nao_planta_segunda.py:125` | Confirmações de 21:00 e 03:00. |
| `app/chamados/tests/test_e3_porta_A_reabrir_nao_planta_segunda.py:178` | Mesmas horas no caminho do limbo. |

As alterações nesses testes acrescentam os motivos de confirmação, preservando as asserções, conforme o diff. [nao verificado]

## Mutantes RED-CERTO

Todos os patches abaixo passaram em `git apply --check --recount --unidiff-zero`. A morte de cada mutante pela suíte aguarda certificação [nao verificado]. [nao verificado]

**M1 — Retira a recusa do motivo vazio.** O teste `test_RED_detalhe_recusa_post_legado_e_exige_motivo` exige a recusa do POST legado e a preservação da pergunta, batida e trilha. `app/chamados/tests/test_implausivel_exige_motivo.py:133`, `:120-128`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -801,3 +800,0 @@
-            if not motivo_implausivel:
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Informe o motivo para validar a hora implausivel.', 'erros': [], 'implausivel': imp}
```

**M2 — Permite motivo composto por espaços.** O teste `test_RED_service_recusa_sem_motivo_e_com_espacos_e_trilha_o_aceite` exige recusa e preservação integral do estado. `app/chamados/tests/test_implausivel_exige_motivo.py:145-153`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -800 +800 @@
-            motivo_implausivel = (motivo_implausivel or '').strip()
+            motivo_implausivel = (motivo_implausivel or '')
```

**M3 — Cobra motivo de uma hora plausível.** O teste `test_RED_service_motivo_so_para_hora_implausivel_preserva_folga` exige sucesso para 17:00 contra 17:00, inclusive com confirmação. `app/chamados/tests/test_implausivel_exige_motivo.py:163-178`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -799 +799 @@
-        if imp and confirmar_implausivel:
+        if confirmar_implausivel:
```

**M4 — Retira o motivo da descrição e dos dados estruturados da trilha.** O teste `test_RED_service_recusa_sem_motivo_e_com_espacos_e_trilha_o_aceite` exige o motivo registrado e a autoria. `app/chamados/tests/test_implausivel_exige_motivo.py:98-105`, `:158-161`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -886,2 +886,2 @@
-                          'diferenca=%d min, motivo=%s' % (
-                              imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
+                          'diferenca=%d min' % (
+                              imp['resp'], imp['esperada'], imp['delta_min']))
@@ -892 +892 @@
-                                 'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel,
+                                 'delta_min': imp['delta_min'],
```

**M5 — Restaura a confirmação automática na declaração em texto.** O mutante fornece também um motivo automático para atravessar D1. O teste `test_RED_declaracao_texto_implausivel_fica_respondida_no_cartao` exige a mensagem do juiz, resposta sem validação, ausência de batida nova e manutenção do cartão. `app/chamados/tests/test_implausivel_exige_motivo.py:196-239`.

```diff
diff --git a/app/chamados/services/declaracao_texto.py b/app/chamados/services/declaracao_texto.py
--- a/app/chamados/services/declaracao_texto.py
+++ b/app/chamados/services/declaracao_texto.py
@@ -747 +747,2 @@
-    r = validar_pergunta(perg.pk, autor, disputa=d, request=request,
+    r = validar_pergunta(perg.pk, autor, confirmar_implausivel=True, disputa=d, request=request,
+                         motivo_implausivel='Declaracao em texto',
```

LEI-AKITA: origem=app/chamados/services/validacao.py::validar_pergunta, testemunha=app/chamados/juizes.py::motivo_implausivel_validacao, RED=app/chamados/tests/test_implausivel_exige_motivo.py, quem-mais-le=acoes_disputa.py:21, veredito_celula.py:310, declaracao_texto.py:747, chamados/views.py:513, juizes novos=0, padrao=juiz unico.

## 19/12 19:47 · sessao 4b16ae98e7dd · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar o V2, conferir os laudos e colher seus caminhos no RELATO | onde: app/docs/CORTES.md:822

## DIVERGENCIA

**Nenhuma comprovada.** As duas divergências do aval anterior foram corrigidas pelo item 2 do V2. (x_1, x_2, app/docs/CORTES.md:822, app/docs/RELATO.md:6456-6457)

## NOTA — conferência dos fatos

| Item | Conferência |
|---|---|
| Substituição do aval 1930 | Confere com as duas divergências registradas no x_2 e no topo do RELATO vivo, reproduzido no x_3. |
| DIA-DA-BATIDA | Censo de 16 sítios em 10 fatias. Os seis desenhos foram entregues às 10:25 e 10:27 e preservados expressamente pelo V4 das 11:50. (app/docs/RELATO.md:1284,1494-1496, app/docs/CORTES.md:834-839) |
| ESMERIL | Etapas 3, 4 e 5 correspondem ao orquestrador, isolamento da volta e isolamento da inteira. A etapa 3 espera o pouso do registro do job. (x_3, RUNNER, app/docs/CORTES.md:754-757) |
| PIRAMIDE | A leitura P1 foi entregue às 19:38:02, com um enunciado rascunhado e três respondidos pela lei escrita. O corte literal da matriz permanece pendente. (x_3, `leis_p1_1`, app/docs/RELATO.md:417) |
| Dial | Continua em 2. O V2 respeita o corte de 18/12 às 18:05. (bin/codex_vagas.conf:1, app/docs/CORTES.md:790) |

## NOTA — conformidade com as leis

- **ORDEM VIVA e VAGA-NUNCA-OCIOSA:** preservadas. SELOS → B3 → ESMERIL e PISTA-PESO mantêm a precedência quando houver passo andável. As demais vagas seguem a ordem existente. (app/docs/CORTES.md:822, .claude/skills/fila-e-dossie/SKILL.md:16-29, x_1 item 2)
- **ENTRADA-DE-OBRA:** preservada. O bloqueio por pista cheia alcança a obra nova da fila livre, com ocupação confirmada nas duas pistas. Permanecem as quatro perguntas de entrada. (CLAUDE.md:233-238, app/docs/PROMPTS.md:3906, app/docs/RELATO.md:6456-6457)
- **L-117 e PARADA 3:** respeitadas. A leitura da PIRAMIDE aguarda corte literal para a lei de camada. (app/docs/LEIS.md:140, CLAUDE.md:193-203, x_3, `leis_p1_1`)
- **PARADAS 2, 4 e 5:** o aval autoriza leitura e contratos, preservando os ritos de `!`, desenho, B3 e encaixe técnico. (x_1, CLAUDE.md:189-192, .claude/skills/paradas-e-avais/SKILL.md:20-46)
- **DOSSIE-ANTES-DO-CONSTRUTOR:** compatível. A abertura de cada construtor continua condicionada ao dossiê conferido e aos pré-requisitos pousados. (.claude/skills/fila-e-dossie/SKILL.md:32-36)
- **L-002 e L-111:** nenhuma violação no texto do aval. A conformidade das soluções descritas nos laudos integrais está [nao verificado]. (app/docs/LEIS.md:60,139, x_1)

## NOTA — cumprimento do PRONTO

| Entrega | Estado comprovado |
|---|---|
| DIA — `leitura_fatias_1` | rc=0 às 19:42:42, declara 6/6 fatias prontas e zero perguntas de lei. Cobertura integral do censo e conteúdo dos dossiês [nao verificado]. (x_3) |
| ESMERIL — `contratos_345_1` | rc=0 às 19:38:41, declara 3/3 contratos, com sete itens dependentes da a13. Conteúdo integral dos contratos [nao verificado]. (x_3) |
| PIRAMIDE — `leis_p1_1` | Leitura entregue. Corte literal da P1 pendente. (x_3) |

**PRONTO parcialmente comprovado.** Os dois laudos exigidos pelo V2 aparecem nos anexos. Falta comprovar a conferência integral e o registro dos respectivos caminhos no RELATO vivo. (x_1, PRONTO, x_3)

O texto integral dos cortes posteriores ENTRADA-E-LACO-POR-CLASSE-1912-1600 e V2 da volta, mencionados no x_2, permanece [nao verificado]. A identidade do hash também está [nao verificado], pois a cópia não contém metadados Git.

## 19/12 19:47 · sessao 4a20db2f485d · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | proximo: registrar P1 e abrir P2 (ADR + matriz) | onde: app/docs/PROMPTS.md:3602

## DIVERGENCIAS

Nenhuma encontrada. O aval responde literalmente à opção B da pergunta viva e substitui expressamente a restrição de adjacência do aval anterior. (Anexo x_1; anexo x_3, RELATO topo; `app/docs/PROMPTS.md:3602`.)

## NOTAS

### 1. Conferência dos registros

- **Obra e etapas conferem.** Programa aberto em 06/12 às 18:20, com sequência P0 → P1 → P2 → P3 → P4. A migração continua sendo uma pergunta por vez, da base para cima. (`app/docs/PROMPTS.md:3602`, `app/docs/BACKLOG.md:2402`.)
- **Estado confere.** P0 fechado em 06/12. P1 rascunhada em 19/12 às 19:40, esperando corte literal. O aval das 19:45 responde a essa espera. (Anexo x_3, PROXIMO e BACKLOG; anexo x_1.)
- **Contagens conferem.** 658 + 25 + 348 = 1.031 faces, diferença zero. São 623 fichas, das quais 124 financeiras, correspondentes a 216 faces. (Anexo x_2, §1; anexo x_3, RELATO topo e PROXIMO.)
- **Referência móvel.** O endereço `RELATO:424` identifica a pergunta pelo conteúdo. O número exato da linha no vivo é [nao verificado]. A cópia contém o registro anterior em `app/docs/RELATO.md:417`.
- **Horário de fechamento.** PROXIMO registra 23:31 e RELATO registra 23:32. Ambos registram P0 fechado. (Anexo x_3; `app/docs/RELATO.md:2158`.)

### 2. Conferência das leis e cortes

| Regra | Resultado |
|---|---|
| L-117 e PARADA 3 | Conforme. Pergunta com números, alternativas, custos e resposta por corte literal de Ronald. (`app/docs/LEIS.md:140`, `CLAUDE.md:193-209`, anexos x_1 e x_3.) |
| PARADA 2 | Conforme. O aval autoriza registro e desenho. Atos que exigem `!` continuam sujeitos à autorização própria. (`CLAUDE.md:190-192`, anexo x_1.) |
| PARADA 4 | Conforme. P2 é etapa de desenho já prevista no programa. Eventual liberação B3 permanece sujeita ao seu rito. (`app/docs/PROMPTS.md:3602`, `.claude/skills/paradas-e-avais/SKILL.md:20-39`.) |
| PARADA 5 | Conforme. A definição da matriz recebeu corte literal. O encaixe técnico compete ao Code, dentro dessa resposta. (`CLAUDE.md:208-210`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.) |
| ENTRADA-DE-OBRA | Conforme. Trata-se da continuação de programa aberto em 06/12. (`CLAUDE.md:233-239`, `app/docs/BACKLOG.md:2402`.) |
| VAGA-NUNCA-OCIOSA | Conforme com a ordem de seguir a fila. (`.claude/skills/fila-e-dossie/SKILL.md:16-29`, anexo x_1.) |
| DOSSIE-ANTES-DO-CONSTRUTOR | Conforme. A abertura de P2 precede a construção. A existência do dossiê completo de cada futura fatia é [nao verificado]. (`.claude/skills/fila-e-dossie/SKILL.md:32-34`, `app/docs/PROMPTS.md:3602`.) |
| L-002 e L-111 | Conforme. A autoridade continua única, o recálculo está proibido e os respondedores redundantes devem desaparecer, inclusive aqueles com zero chamadores. (`app/docs/LEIS.md:60,139`, anexo x_1.) |

**Cortes vivos compatíveis com B**

- K9, de 24/10, compõe `competencia_entregue` com o holerite publicado. A implementação confirma as duas consultas. (`app/docs/CORTES.md:482`, `app/folha/export.py:709-741`.)
- FIO-E0-V4 autoriza juiz composto puro, com zero escritores. (`app/docs/CORTES.md:569`.)
- JUIZ-TEM-GPS-NASCE exige que todos os leitores consultem a mesma autoridade. (`app/docs/CORTES.md:572`.)
- L-025 autoriza expressamente a leitura do fato cru na exibição de marcações. A matriz precisa preservar essa distinção de perguntas. (`app/docs/LEIS.md:76`.)

O corte LACO-MEDE-IMPACTO também exige medida de impacto nas decisões de laço, inclusive para obras anteriores a 11/12 nas condições previstas. O impacto em colaboradores e minutos desta obra é [nao verificado]. (`app/docs/CORTES.md:736`.)

### 3. Origem das 35 fatias

**Conferem com o laudo.**

| Componente | Fichas | Faces |
|---|---:|---:|
| Financeiras com pelo menos um leitor R | 34 | 57 |
| HL31 | 1 | 1 |
| Total do primeiro lote | **35** | **58** |

Fonte: anexo x_2, §§1, 2 e 4, opção B.

HL31 tem prova concreta de divergência, gaveta 1 e CSV 0. A cópia confirma que a gaveta utiliza o filtro universal, enquanto o CSV aplica predicado próprio. (`app/docs/RELATO.md:2139`, `app/holerite/views.py:397-434,1077-1079`, `app/holerite/matriz.py:379-380`.)

As 35 fatias são o custo nominal de triagem e eventual migração. A lista nominal das 34 fichas, a recontagem independente delas e o custo efetivo são [nao verificado]. O anexo x_2 fornece a contagem consolidada, mas as tabelas nominais citadas pelo laudo não foram fornecidas.

### 4. O que P2 precisa receber

1. O corte literal B, com as quatro camadas e a substituição pontual da adjacência obrigatória. (Anexo x_1; `app/docs/PROMPTS.md:3602`.)
2. O ADR com contexto, alternativa A descartada, consequências, padrão conhecido e armadilha de esconder um segundo juiz. (`app/docs/LEIS.md:145`, anexo x_2, §4.)
3. A matriz de dependências por pergunta e autoridade, com critérios verificáveis de leitura integral, composição declarada, ausência de ciclos e ausência de recálculo. (Anexo x_1; anexo x_2, §§2-3.)
4. A lista nominal do primeiro lote, identificando camada, autoridade, consumidores e dinheiro de cada ficha. (`app/docs/PROMPTS.md:3602`, anexo x_2, §4.)
5. Os critérios dos selos P3, incluindo detecção de respondedores redundantes sem chamadores, arestas proibidas, ciclos e mutantes de recálculo. (`app/docs/LEIS.md:139`, anexo x_2, §2.)

A guarda deverá distinguir dependências entre autoridades das dependências entre módulos. Os 81 vazamentos do mapa medem importações, conforme `app/core/mapa/contrato.py:15-30,91-113`. A quantidade de saltos ou ciclos proibidos entre juízes é [nao verificado].

**Encaminhamento:** registrar o aval em PROMPTS e CORTES, marcar a pergunta P1 como RESPONDIDA, atualizar BACKLOG e PROXIMO e abrir P2 pela fila vigente. (`CLAUDE.md:271-273`, `.claude/skills/paradas-e-avais/SKILL.md:54`, anexo x_1.)

## 19/12 19:42 · sessao 9ac5ce2cee3b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | fatias prontas 6 de 6 | perguntas de lei: 0 | proximo: pousar dna1, abrir JANELAS pelo x_3 e seguir para DISPUTA-EMISSAO | onde: app/docs/CORTES.md:834-839

## 1. Delimitação da fila

Dos 16 sítios externos do censo, nove precisam dos seis dossiês abaixo. Os outros sete têm destino definido pelos anexos anteriores.

| Sítios | Destino |
|---|---|
| 8 | PROPOSITOR, prop4 e dna1. Baixa pendente no rebase informado em `x_5_proximo.txt:1`. |
| 5 e 11 | Cura conjunta desenhada em x_2. `app/ponto/calculador/nucleo.py:141`, `app/ponto/services/dia_pago.py:132`. |
| 6 | Retirada na APOSENTA-ORACULO, desenhada em x_2. `app/docs/BACKLOG.md:2925`. |
| 7, 15 e 16 | Separação das perguntas civil e de jornada, desenhada em x_3. `app/ponto/janelas.py:96`, `app/ponto/services/fechamento.py:1958`. |
| 1–4, 9, 10, 12–14 | Dossiês desta entrega. |

**Correção de ordem importante.** O aval MOTOR-VIRA-FATIA-V4 substituiu o caminho do comboio presente nos desenhos anteriores. A INTERVALO pousa sozinha. A MOTOR tornou-se fatia da própria DIA, com entrada única do juiz para espelho, fechamento e C9 antecedendo os 14 sítios do motor. Os seis desenhos anteriores continuam válidos. (`app/docs/CORTES.md:834-839`, `app/docs/BACKLOG.md:1929,2553,2923`)

A cópia examinada ainda contém o filtro civil e a leitura do template vivo no PROPOSITOR. O estado posterior de prop4/dna1 é o informado em x_4 e x_5. Seu conteúdo efetivamente commitado e o pouso [nao verificado]. (`app/ponto/propositor.py:341-368`)

### Contratos comuns aos seis construtores

- L-002, L-020, L-025 e L-085 regem, respectivamente, leitura da autoridade, DNA congelado, universo apurável e dia da jornada. (`app/docs/LEIS.md:60,71,76,119`)
- A PK identifica a marca. O juiz devolve também o dia da marca viva sem turno reclamante. (`app/ponto/turnos.py:3027-3054,3105-3114`)
- Falta de resposta exige declaração de desconhecimento quando o leitor depende dela. A lavra de dinheiro exige cobertura íntegra. (`app/docs/LEIS.md:60,115,119`)
- Todo pouso destas fatias é **MÃO ÚNICA**, inclusive DISPUTA e ESCALA, pela alteração da catraca em `ponto/tests`. Exige RED, contraexemplo, mutantes, conferência e opus final. (`CLAUDE.md:159-174`) [nao verificado]
- A baixa deve ocorrer no mesmo commit nas duas catracas. J registra expressões individuais por escopo e ordinal. B1 registra funções e quantidades de ocorrências. (`app/ponto/tests/test_contract_no_batida_date.py:391-456`, `app/core/tests/test_medida_turno_do_par.py:518-550`)
- Em cada fatia, matar também os mutantes estruturais de ocorrência nova, registro obsoleto e baixa antecipada. (`app/ponto/tests/test_contract_no_batida_date.py:439-456`, `app/core/tests/test_medida_turno_do_par.py:564-607`)
- A medida de impacto deve partir da base já pousada, com GRAVADO, HOJE e NOVO, pelo escritor real. A certificação vem dos casos pela regra. Competência exportada permanece protegida. (`app/ponto/services/diff_frota.py:4-12,45-99`, `CLAUDE.md:34-46`, `app/docs/LEIS.md:127`)

Os REDs seguintes são especificações para reprodução pelas portas reais. Execução, mortes de mutantes, consultas medidas e impacto contemporâneo em produção [nao verificado].

---

## 2. DISPUTA-EMISSAO — sítios 1 e 2

### 2.1. Fato

`_orfao_resolvido_cross_meianoite` responde se o turno denunciado pelo chamado foi fechado na virada. Os dias civis da entrada e saída constituem hoje seu predicado. O juiz já entrega `data_turno`, `cross_meianoite`, estado e composição do turno. (`app/chamados/services/disputa_emissao.py:786-814`, `app/ponto/turnos.py:319-331`)

### 2.2. Leitores e escritores

| Papel | Endereço | Significado |
|---|---|---|
| Escritor da resposta de turno | `app/ponto/turnos.py:255-331,1864-1878` | Dia da jornada, estado e instantes das pontas. |
| Dia de referência do chamado | `app/chamados/juizes.py:90` | Dia do fato. |
| Predicado de resolução | `app/chamados/services/disputa_emissao.py:786-814` | Booleano sobre o turno denunciado. |
| Causa de impedimento da cobrança | `app/chamados/services/disputa_emissao.py:845-894` | Motivo de exclusão da fábrica. |
| Emissores | `app/chamados/services/disputa_emissao.py:1180-1237` | Regularização e perguntas. |
| Ações administrativas | `app/chamados/services/acoes_disputa.py:226` | Consumo do motivo. |
| Painel | `app/chamados/services/pergunta_no_app.py:38,176` | Causa apresentada. |
| Alertas | `app/ponto/management/commands/processar_alertas_turno.py:382`, `app/ponto/management/commands/detectar_ausencias.py:815`, `app/ponto/management/commands/processar_alertas_avancados.py:189` | Consumo da decisão de cobrança. |

### 2.3. Decisões

1. Reconhecer a resolução quando o turno fechado tiver `data_turno` igual à referência e `cross_meianoite` verdadeiro. L-085 e L-002. (`app/docs/LEIS.md:119,60`, `app/ponto/turnos.py:329-331`)
2. Reaproveitar o turno já carregado. A cura exige zero consulta adicional para ler esses atributos. (`app/chamados/services/disputa_emissao.py:802-813`)
3. Conservar exigência das duas pontas, limite de 26 horas, tratamento da referência inválida e precedência dos marcos nomeados pela ata. (`app/chamados/services/disputa_emissao.py:792-813,817-882`)
4. Retirar as duas derivações civis e eventual import que perder finalidade, pela L-111. (`app/docs/LEIS.md:139`, `app/chamados/services/disputa_emissao.py:810-811`)

Perguntas de lei — **0**. (`app/docs/LEIS.md:60,119`)

### 2.4. Recorte do brief

- `app/chamados/services/disputa_emissao.py:786-894,1180-1237`
- `app/ponto/turnos.py:255-331,1864-1878`
- `app/chamados/juizes.py:90`
- Leitores e testes indicados neste dossiê. [nao verificado]

### 2.5. Casos RED

| Cadastro e batidas | Resposta da regra | Falha atual |
|---|---|---|
| D 23:50–D+1 07:50, E00:02/S07:50 em D+1. Referência D. | Turno D fechado na virada. | As duas datas civis iguais produzem falso. |
| D 19:00–D+1 07:00, E19:00/S07:00. Referência D+1. | Falso para D+1. O par resolveu D. | O predicado aceita também a referência D+1. |
| D 22:00–06:00, pausa 00:30–01:30, saída final ausente. | Turno permanece aberto. | Controle contra reconhecer a pausa como fechamento. |

Fundamentos em `app/chamados/services/disputa_emissao.py:786-814`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123,137-148`, `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`.

### 2.6. Mutantes, testes e baixas [nao verificado]

| Mutante | Controle |
|---|---|
| Restaurar comparação civil E/S. | Primeiro RED. |
| Absolver também D+1. | Segundo RED. |
| Aceitar turno aberto ou diurno. | Terceiro caso e controles de virada. |
| Suprimir limite de duração ou precedência da ata. | Casos adversariais da fábrica. |

Preservar `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`, `app/chamados/tests/test_c5_fabrica.py:33-41`, `app/chamados/tests/test_pergunta_no_app_causas.py:33-53`.

- **J −2:** retirar registros de `app/ponto/tests/test_contract_no_batida_date.py:173-174`.
- **Turno do par:** retirar a identidade B1 de `_orfao_resolvido_cross_meianoite` e suas duas ocorrências. (`app/core/tests/test_medida_turno_do_par.py:202,260`)

### 2.7. Mão e abertura

**MÃO ÚNICA.** Arquivos a escrever `disputa_emissao.py`, testes da fábrica e ambas as catracas. (`CLAUDE.md:159-174`) [nao verificado]

O censo x_1 informa conflito com COMPETENCIA-PAGA e possível interseção com ORFAS-VOLTOU. As obras constam em `app/docs/BACKLOG.md:2546,2261`. Ocupação efetiva de `disputa_emissao.py` após dna1 [nao verificado].

**Portão:** liberação dos selos, arquivo próprio livre e prova de que os chamados dos dois dias recebem as respectivas decisões. (`app/chamados/services/disputa_emissao.py:879-894`, `app/core/tests/test_medida_turno_do_par.py:518-550`)

---

## 3. ESCALA-UTILS — sítio 3

### 3.1. Fato

A pergunta é em qual linha da grade deve aparecer uma marca ainda não consumida. `locs[_k][0].date()` determina hoje a linha pela data civil. A resposta deve vir do mapa por PK do juiz que julgou os turnos daquela montagem. (`app/escala/utils.py:1960-1983`, `app/ponto/turnos.py:3027-3054`)

### 3.2. Leitores e escritores

| Papel | Endereço | Significado |
|---|---|---|
| Carga das marcas | `app/escala/utils.py:1452-1466,1536-1544` | Instante, tipo e identidade da marca. |
| Pré-passagem do juiz | `app/escala/utils.py:1582-1604` | Turnos julgados. |
| Escritor do mapa de dias | `app/ponto/turnos.py:3105-3114,3220-3235` | Dia do turno por PK. |
| Destino da sobra | `app/escala/utils.py:1960-2001` | Linha, intervalo ou órfã. |
| Ata da montagem e passagem final | `app/escala/utils.py:2013-2049` | Composição oferecida ao juiz. |
| Reconciliação de ponta e sobra | `app/escala/utils.py:2070-2197` | Destino da ocorrência. |
| Razões das sobras | `app/escala/utils.py:1028-1059,2229-2232` | Identificação da ocorrência. |
| Lavra do cartório | `app/ponto/services/cartorio.py:763-811,1361-1385,1616-1623,2192` | Ata e veredito da célula. |
| Vigia de divergência | `app/ponto/services/vigia_pareador_celula.py:69-114` | Concordância entre ata e turno. |

Os demais leitores incluem espelho, PDF, calendário, fechamento e exportação. (`app/ponto/services/espelho.py:512`, `app/relatorios/pdf_espelho.py:280`, `app/colaboradores/services/calendario.py:437-449`, `app/ponto/services/fechamento.py:600`, `app/folha/export.py:1482`)

### 3.3. Decisões

1. Transportar o mapa por PK produzido pela mesma passagem que fornece `_turnos_pre`. O carregador já retorna `(turnos, dias)`. As interfaces atuais descartam o mapa ao retornar somente os turnos. (`app/ponto/turnos.py:1864-1878,3140-3235,3363-3372`)
2. Usar a resposta do juiz para o destino de cada sobra, preservando multiplicidade e consumo único. A marca sem reclamante continua com o dia que T1 lhe atribuiu. L-085. (`app/ponto/turnos.py:3030-3054,3105-3114`, `app/escala/utils.py:1962-1983`, `app/docs/LEIS.md:119`)
3. Oferecer a ata da montagem corrente à passagem final e transportar também seu mapa. Grade, realizado e ata lavrada precisam concordar. Provar convergência e idempotência das duas passagens. L-020 e L-099. (`app/escala/utils.py:2013-2049,2198-2232`, `app/docs/LEIS.md:71,124`)
4. A reconciliação posterior também precisa migrar. Atualmente procura a saída órfã pela aritmética do dia seguinte. Localizar a ocorrência por identidade e linha julgada, conservando as guardas de pontas, marco apagado e cadastro. (`app/escala/utils.py:2070-2197`, `app/docs/LEIS.md:118,158`)
5. Preservar a distinção entre exibição crua e apuração. O cartório já fornece o universo apurável. A projeção das retratadas para exibição pertence à autoridade existente. L-025. (`app/ponto/services/cartorio.py:1361-1379`, `app/ponto/turnos.py:3117-3139`, `app/docs/LEIS.md:76`)
6. Adaptar o vigia à localização da sobra na linha julgada, conservando sua capacidade de denunciar divergências das atas históricas. (`app/ponto/services/vigia_pareador_celula.py:69-114`, `app/ponto/tests/test_vigia_pareador_celula.py:77-88`)
7. Falta de PK no mapa exige declaração de cobertura incompleta antes da lavra. O mecanismo concreto de recusa disponível nesta montagem [nao verificado]. (`app/docs/LEIS.md:60,115,119`)

**Achado:** a troca isolada de `:1965` deixaria a reconciliação dependente da antiga localização da sobra. O recorte inclui seus consumidores imediatos. (`app/escala/utils.py:2102-2128,2145-2158`)

Perguntas de lei — **0**. A convergência das passagens é obrigação de implementação definida pelas L-002, L-020 e L-085. (`app/docs/LEIS.md:60,71,119`)

### 3.4. Recorte do brief

- `app/escala/utils.py:666-717,1028-1059,1405-1466,1536-1604,1733-1780,1849-1900,1950-2001,2013-2049,2070-2197,2198-2232,2484-2504`
- `app/ponto/turnos.py:1864-1878,3027-3054,3105-3139,3140-3235,3363-3372`
- `app/ponto/services/vigia_pareador_celula.py:69-114`
- Trechos do cartório, leitores e testes enumerados neste dossiê. [nao verificado]

### 3.5. Casos RED

| Cadastro e batidas | Resposta e falha atual |
|---|---|
| D 23:50–07:50 sem pausa fixa. E00:02/S08:00 em D+1. Grade de um dia, D, com `tol_min=1` e carga do pad. | Confirmar que o juiz reclama ambas para D e que a S sobrou na montagem. Hoje a saída pode desaparecer porque D+1 está fora de `_idx_por_data`. Deve ocupar D uma vez, como ponta se admitida pelas guardas ou como sobra. |
| Dois plantões D e D+1, E/S de 00:02–07:50 e 00:10–07:50 nas respectivas madrugadas seguintes. | As sobras reclamadas pertencem a D e D+1. Matar deslocamento de ambas pela data civil. |
| Plantão 21:00–06:00, S09:00 de D+1 sem entrada. | A marca sem reclamante permanece D+1. Controle contra puxar indiscriminadamente as madrugadas à véspera. |
| Duas marcas coincidentes. | Ambas as identidades e respectivas razões permanecem presentes. |
| Duas montagens/lavras sucessivas dos mesmos fatos. | Mesmas atribuições, ata e minutos. |

Fundamentos em `app/escala/utils.py:666-717,1849-1852,1962-1983,2070-2197`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`, `app/escala/tests/test_razao_sobra_fonte.py:101-131`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:175-193,301-346`. Reivindicação integral do primeiro RED e passagem efetiva pelo ramo de sobra [nao verificado].

### 3.6. Mutantes, testes e baixas [nao verificado]

Matar destino civil, identificação por timestamp, perda da marca na borda, leitura de mapa incompatível com a ata corrente, reconciliação fixa em D+1, perda de identidade das sobras e inclusão de retratadas na apuração. (`app/escala/utils.py:1452-1466,1962-2049,2070-2197`, `app/ponto/turnos.py:2992-3054`)

Controles existentes:

- `app/escala/tests/test_razao_sobra_fonte.py:87-131`
- `app/escala/tests/test_saida_valida_vira_orfa.py:80-165`
- `app/ponto/tests/test_bateria_lavratura.py:501-557,633-691`
- `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:175-193,301-346`
- `app/escala/tests/test_cobertura_parcial_periodo.py:342-350`
- `app/escala/tests/test_grade_fuzz.py:75-110`
- `app/ponto/tests/test_vigia_pareador_celula.py:77-88`

**Baixas**

- J −1, registro `locs[_k][0].date()`. (`app/ponto/tests/test_contract_no_batida_date.py:238`)
- B1 de `montar_grade_prevista_periodo_por_turno` de cinco para quatro ocorrências, mantendo a identidade da função e as projeções físicas restantes. (`app/core/tests/test_medida_turno_do_par.py:210,268`)

### 3.7. Mão e abertura

**MÃO ÚNICA.** Arquivos previstos `escala/utils.py`, interfaces de `turnos.py`, vigia, testes e catracas. (`CLAUDE.md:159-174`)

x_1 identifica `escala/utils.py` em ABONO-LE-O-CATALOGO. Há também interseção potencial em `turnos.py` com a entrada única da própria DIA. (`app/docs/BACKLOG.md:2326`, `app/docs/CORTES.md:834-838`) Disponibilidade efetiva [nao verificado].

**Portão:** liberação dos arquivos, demonstração da concordância entre as passagens e preservação da lavra histórica. (`app/escala/utils.py:2013-2049`, `app/docs/LEIS.md:71,127`)

---

## 4. FOLHA-EXPORT — sítio 4

### 4.1. Fato

`dias_ferias_com_batida` responde se há marca física apurável em férias agendadas dentro da competência. A autoridade do agendamento é `ferias_na_janela`. A resposta sobre o dia da jornada já sai de `dia_das_batidas`, em campo próprio. (`app/folha/export.py:478-530`, `app/ferias/services.py:49-67`)

**Achado que resolve o desenho.** Existe controle explícito da virada exigindo retenção pela data física de 07/11 e endereço de Calendário em 06/11. A lei específica está selada. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:9-11,76-85`)

### 4.2. Leitores e escritores

| Papel | Endereço | Significado |
|---|---|---|
| Agendamento | `app/ferias/services.py:273,588` | Datas administrativas. |
| Registro da marca | `app/ponto/registro_batida.py:171-283` | Instante e PK. |
| Cruzamento férias × marca | `app/folha/export.py:501-524` | Datas civis. |
| Mapa de turnos das marcas retidas | `app/folha/export.py:526-530` | Dia da jornada por PK. |
| Classificação do TXT | `app/folha/export.py:910-911,999-1010` | Retenção e endereço do turno. |
| Contagem de dias retidos | `app/folha/fora_da_folha.py:181-188` | Dias civis. |
| Publicação da ação | `app/folha/fora_da_folha.py:230-235,301-315` | Dia do turno. |
| Lavra do retrato | `app/folha/retrato_folha.py:1335-1369` | Ambos os campos. |
| Endereço no retrato | `app/folha/portas_retencao.py:170-198,269-279` | Turnos publicados. |

### 4.3. Decisões

1. Conservar a retenção por presença física em férias vigentes. (`app/folha/tests/test_ferias_com_batida.py:8-21`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-85`)
2. Aplicar L-085 ao endereço da jornada, inclusive quando anterior ao intervalo civil das férias. (`app/docs/LEIS.md:119`, `app/folha/export.py:526-530`)
3. Preservar as exclusões de férias canceladas, marcas retratadas e fatos externos à competência. (`app/docs/LEIS.md:76`, `app/folha/export.py:489-524`)
4. Provar que a retenção civil subsiste quando falta a resposta de turno, deixando a ação diária sem endereço conhecido. O leitor já trata a ausência desse campo mediante conjunto vazio. (`app/folha/export.py:528-530,1009`, `app/folha/portas_retencao.py:170-198`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:102-115`)
5. Após a prova integrada, reclassificar J→P. A expressão civil participa da guarda física e o código já publica o dia julgado separadamente. (`app/ponto/tests/test_contract_no_batida_date.py:244`, `app/folha/export.py:517-530`)

Perguntas de lei — **0**. O controle específico responde à hipótese discriminante levantada em x_1. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-85`)

### 4.4. Recorte do brief

- `app/folha/export.py:478-531,870-911,990-1010`
- `app/ferias/services.py:49-67`
- `app/ponto/turnos.py:2992-3062`
- `app/folha/fora_da_folha.py:181-188,228-236,301-315`
- `app/folha/retrato_folha.py:1335-1369`
- `app/folha/portas_retencao.py:170-198,269-279`

### 4.5. Casos discriminantes

| Cadastro e batidas | Resposta da regra |
|---|---|
| D 19h–D+1 07h. Férias começam D+1. E19h/S07h. | Reter por D+1 civil. Publicar D como endereço do turno. |
| Mesmo plantão, férias canceladas. | Ausência de retenção por férias. |
| Saída retratada ou externa à competência. | Exclusão da marca do cruzamento cabível. |
| Duas marcas em férias reclamadas pelo mesmo turno. | Preservar datas físicas pertinentes e um endereço de ação por turno. |
| Marca retida sem resposta por PK. | Retenção preservada, endereço de turno desconhecido. |

Fundamentos em `app/folha/tests/test_ferias_com_batida.py:74-108`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115`, `app/folha/tests/test_os6_botao_do_dia_c3.py:249-265`.

**Precisão do RED:** o defeito funcional atual no primeiro caso [nao verificado]. O achado demonstrável é a classificação J da expressão cujo fluxo já responde à pergunta física. A fatia é de reclassificação comprovada, com mutantes discriminantes. (`app/ponto/tests/test_contract_no_batida_date.py:244`, `app/folha/export.py:517-530`)

### 4.6. Mutantes, testes e baixas [nao verificado]

| Mutante | Caso que deve matá-lo |
|---|---|
| Fazer retenção exclusivamente pelo dia do turno. | Plantão anterior ao início das férias. |
| Publicar calendário pela data civil. | Mesmo plantão. |
| Inventar endereço civil quando faltar resposta T1. | Mapa sem a PK. |
| Incluir férias canceladas ou retratadas. | Controles de cancelamento e universo. |
| Duplicar ações por quantidade de batidas. | Duas marcas do mesmo turno. |

Controles existentes:

- `app/folha/tests/test_ferias_com_batida.py:74-108`
- `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115`
- `app/folha/tests/test_os6_fio_unico_sem_banco.py:357-401`
- `app/folha/tests/test_os6_botao_do_dia_c3.py:249-265`
- `app/folha/tests/test_retrato_porta_pelo_motivo.py:218-219`
- `app/folha/tests/test_codigo_dominio_invalido.py:152-156`

**Baixas**

- J −1, reclassificação para P da expressão em `app/ponto/tests/test_contract_no_batida_date.py:244`.
- B1 bruto conserva uma função e uma ocorrência. Vincular a ocorrência à classificação P individ

[truncado em 20000 de 44521 caracteres]

## 19/12 19:38 · sessao d680e25726dc · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | contratos 3 de 3 | dependem da a13: 7 itens | proximo: colher a13 e conferir as garantias do registro antes de abrir a etapa 3 | onde: app/docs/CORTES.md:754

## 0. O corte que governa os três contratos

O aval RUNNER-ORQUESTRADOR-1812-1345 recupera o objetivo da antiga fatia 3b sobre o **registro do job**, com prioridade sobre o isolamento. A construção espera o pouso do registro. A política permanece nos juízes. (`app/docs/CORTES.md:754–758`)

O quadro fornecido registra 13 defeitos plantados e pegos na a13, com a volta ainda aguardando a VM. Pouso e efeito real da etapa 1 [nao verificado]. (`x_2_RUNNER.md:4–8`) [nao verificado]

A divisão proposta é:

| Etapa | Responsabilidade | Fundamento |
|---|---|---|
| 3 | Despachar, esperar, reconciliar e consumir jobs autorizados. | `app/docs/CORTES.md:754–758` |
| 4 | Prover ambiente próprio por tentativa da volta. | `app/docs/CORTES.md:778` |
| 5 | Prover ambiente próprio por tentativa da inteira. | `app/docs/CORTES.md:778` |
| 6 | Desligar os leitores substituídos. | `app/docs/CORTES.md:778` |
| 7 | Concentrar a política nos juízes. | `app/docs/CORTES.md:778` |

Os contratos abaixo especificam o comportamento pretendido. Sua implementação e seus resultados permanecem [nao verificado].

## 1. Etapa 3 — Orquestrador

### 1.1 Objetivo e medida

A sessão acorda por lei, laço, divergência ou pouso. Toda obra com passo autorizado e recurso disponível deve avançar. (`app/docs/CORTES.md:754–758`)

| Indicador | Antes | Pronto proposto |
|---|---:|---|
| Turnos COLHE-AUTO em 99 min | 276 | Redução em janela comparável |
| Pontos de cota em 99 min | 1,208 | Redução em janela comparável |
| Turnos por hora | 167,27 | Abaixo da referência |
| Pontos de cota por hora | 0,7321 | Abaixo da referência |
| Passos elegíveis parados com vaga livre | [nao verificado] | 0 |
| Despacho real pelo orquestrador | [nao verificado] | Pelo menos uma volta completa comprovada |

Fonte dos valores e da conversão por hora: `logs/ESMERIL-DA-FABRICA/fatia3b_contrato/r.md:51`, reproduzido em x_3, e `app/docs/CORTES.md:756`.

A comparação conserva fuso, régua de cota, duração, universo de sessões e carga de trabalho comparável. Registra também RETOMA-VAGA, turnos totais e acordadas. A janela original contém trabalho intercalado e 18 turnos SUB. A parcela de cota atribuída exclusivamente à colheita [nao verificado]. (`x_3_contrato_3b.md`, seção 5)

### 1.2 Contrato de instrumento

| Item | Contrato proposto |
|---|---|
| Quem chama | A sessão entrega o plano autorizado. O orquestrador consulta a ORDEM VIVA e as portas de admissão. (`bin/acorda.py:85–105,147–245`) |
| Quem espera | O supervisor acompanha os jobs pelo registro e coleta seus resultados em segundo plano. A sessão conserva sua porta única de espera pelas decisões que exigem sua participação. (`CLAUDE.md:249–265`) |
| Falha e limite | Preservar prazos de admissão, execução e coleta de cada instrumento. Reserva incerta, perda de identidade ou resultado contraditório impedem novo GO e devolvem divergência. (`bin/codex_admissao.py:224–295`; `bin/rc_sem_colher.py:351–411`) |
| Medida | Veraval antes/depois, passos elegíveis parados, tempo entre elegibilidade e GO, disparos duplicados e acordadas por motivo. (`app/docs/CORTES.md:756–758`) |
| Quem desliga | Operador autorizado pela porta de pausa. Após pouso e substituição comprovada, desligar o cron antigo da ACORDA mediante o corte vigente. (`bin/pausar.sh:48–92`; `app/docs/CORTES.md:787`) |

O contrato de cinco linhas deve integrar o RELATO e passar pela conferência única prevista na PISTA antes da construção. (`app/docs/PISTA.md:175–180`)

### 1.3 Entradas, saídas e estados

**Entrada proposta:** obra, volta, SHA, etapa, tipo de job, identidade de seus insumos, dependências, aceites exigidos, recurso pedido, limite de espera, limite de execução e retomadas autorizadas. A política fornece a autorização e sua referência. (`app/docs/CORTES.md:748,754–758`; `bin/acorda.py:44–105`)

**Saída proposta:** identidade da tentativa, resultado terminal com evidência, consumo do resultado e próximo passo autorizado, ou evento de decisão destinado à sessão. (`bin/acorda.py:109–115,215–245`; x_5, `bin/registro_job.py:1`, funções `reserva` e `termina`)

| Estado | Escritor único proposto |
|---|---|
| Plano autorizado | Porta que autoriza a cadeia |
| Passo aguardando, elegível, reservado, em voo, consumido ou devolvido | Orquestrador |
| Tentativa `reservado → rodando → terminado` | `registro_job.py` |
| Veredito e evidência | Porta competente, com publicação pelo registro |
| Aceite RED, laudo, triagem, B3 e autorização final | Juízes e sessão conforme o rito |
| Ocupação do recurso | Titular da reserva efetiva, incluindo os locks do recurso |

Fundamento: `CLAUDE.md:26–28,212–218`; `bin/codex_admissao.py:224–295`; `bin/disjuntor.py:1678–1733,2587–2688`; x_5, `bin/registro_job.py:1`, funções `rodando`, `termina` e `_trava`.

A chave lógica do despacho deve vincular obra, volta, SHA, etapa, gatilho autorizado e geração. Cada execução tem seu próprio ID de tentativa. Isso permite consumir um resultado uma vez, mesmo após reinício do supervisor. (`bin/acorda.py:215–245`; `bin/rc_sem_colher.py:351–404`)

#### Morte e recuperação

| Momento da morte | Ação proposta |
|---|---|
| Antes de GO, com prova de que o executor ficou sem nascer | Encerrar a tentativa e liberar a reserva |
| Entre reserva e confirmação de GO | Reconciliar titular, executor e recurso antes de qualquer repetição |
| Durante execução | Preservar a reserva enquanto houver executor, descendente ou job remoto vivo ou incerto |
| Depois da execução, antes do resultado terminal | Recuperar o resultado da autoridade competente ou devolver divergência |
| Depois do resultado terminal, antes do próximo despacho | Consumir o mesmo resultado de forma idempotente |
| Depois do despacho seguinte, antes da confirmação | Reconciliar pela chave lógica e pela identidade da tentativa |

Fundamento: `bin/acorda.py:147–245`; `bin/rc_sem_colher.py:735–763`; x_5, `bin/registro_job.py:1`, funções `vida`, `_pode_recuperar`, `recupera` e `executa`.

#### Tratamento dos resultados

- **Verde:** avançar somente após o aceite exigido pelo passo seguinte. [nao verificado]
- **Código:** abrir cura previamente autorizada. Aplicar LAÇO antes de construtor novo quando couber.
- **Sem vaga:** preservar a posição e reconsiderar quando houver recurso.
- **LIMITE:** usar o motivo confirmado e somente a alternativa autorizada para o papel.
- **Ambiente:** retomar dentro das condições autorizadas, preservando a identidade da tentativa anterior.
- **Superado:** cancelar a cadeia correspondente, preservar a trilha e confirmar liberação dos recursos.
- **Sem causa ou evidência contraditória:** devolver divergência.

Fundamento: `CLAUDE.md:212–218,284–287`; `bin/volta_intermediaria.sh:85–109`; `bin/codex_pergunta.sh:529–535`; `app/docs/PROMPTS.md:3906–3907`; x_5, `bin/registro_job.py:1`, constante `CAUSAS`.

### 1.4 Peças atuais

| Destino | Peça |
|---|---|
| Absorve | Reserva e lançamento da ACORDA, `_registra`, `_admissao`, `_executa`, `_passagem`. `bin/acorda.py:109–245` |
| Absorve | Publicação atômica de estado. `bin/colher_rc.py:66–85` |
| Reutiliza | Titular, lease, confirmação de vaga, pausa e geração. `bin/codex_admissao.py:224–295`; `bin/pausar.sh:48–92` |
| Fica | Censo, classificação mão única, triagem, LAÇO, B3 e aceites finais. `bin/mao_unica.py:254`; `bin/disjuntor.py:1678–1733,2587–2688`; `CLAUDE.md:212–218` |
| Fica | Portas de construção, volta, verificação e inteira, durante a transição. `bin/acorda.py:85–105`; `bin/volta_intermediaria.sh:34–109` |
| Morre após substituição | Plano textual e gatilho por zero de `r.rc`, `_plano`, `_zero`. `bin/acorda.py:44–84` |
| Morre após substituição | Prazo contado pelo mtime do plano, reconstrução de consumo e vida por logs e `ps`. `bin/rc_sem_colher.py:351–411,465–484,576–603` |
| Morre após substituição | Marcas manuais de colheita dos jobs absorvidos. `bin/colher_rc.py:126–168` |

A etapa recebe o saldo da ACORDA-FATIA2 e da CUSTO-DE-COORDENACAO-TURNOS, conforme o corte de estoque. O cron vigente permanece até o orquestrador pousar. (`app/docs/CORTES.md:787`; `app/docs/BACKLOG.md:2409,2977`)

A adaptação do despertador externo requer conferir seu consumo da decisão única. Sua implementação [nao verificado]. (`app/config/crons.py:345–347`)

### 1.5 Pétrea

Os pontos de contato previsíveis são:

- `bin/disjuntor.py::triagem`, `b1_do_agente`, `espera_nega` e `aprovacao_do_guardado`. (`bin/disjuntor.py:699,1678,2654,4268`)
- `bin/hook_stop_fila1.py::_prova_pid`, `_prova_arquivo`, `_prova_censo` e `_esperando_com_prova`. (`bin/hook_stop_fila1.py:715,765,867,974`)
- `bin/codex_admissao.py::titular` e as interfaces de reserva do wrapper. (`bin/codex_admissao.py:224–295`; `bin/codex_pergunta.sh:683–793`)
- Selos que nomeiam itens da lista fechada na base ou na candidata. (`bin/codex_pergunta.sh:338–359`)

Aplica-se o rito pétreo detalhado na seção 4. A mudança de cron também toca a competência de construção da sessão Opus. (`CLAUDE.md:279–283,293–307`)

### 1.6 Fatias de construção

| Ordem | RED que deve existir | Mutantes que devem morrer |
|---|---|---|
| 3.1 Declaração e consumo do registro | Resultado de outro SHA, tentativa ou etapa é recusado. Zero sem decisão final impede avanço. | Aceitar pelo zero, pelo nome do arquivo ou pelo mtime |
| 3.2 Reserva e recuperação | Duas passagens concorrentes produzem um GO. Queda em cada fronteira da seção 1.3. Job que dura mais de 180 s ainda abre o próximo passo. | Expirar reserva por idade, omitir gatilho da chave, ignorar lease ou geração |
| 3.3 Cadeia autorizada | RED incorreto, laudo alheio, bloqueio, LAÇO e aceite ausente seguram o próximo elo. Mutantes executados no ponto final exigido. | Promover pelo rc, pular aceite, repetir mutantes toda volta, disparar Opus final ou pouso | [nao verificado]
| 3.4 Acordadas e substituição | Fluxo normal segue em segundo plano. Cada exceção acorda uma vez. Falha do registro e morte sem resultado ficam visíveis. | Dois despachantes, polling pela sessão, ocultar divergência, ignorar filho vivo |

Fundamento dos RED propostos: `bin/acorda.py:85–105,215–245`; `bin/rc_sem_colher.py:351–411`; `CLAUDE.md:212–218`; `.claude/skills/cura-e-selos/SKILL.md:42–57`; `app/docs/CORTES.md:739,754–758`.

**Depende da a13:** D1 a D6 da seção 5. A regra de ordem, a chave lógica de despacho, os portões, os casos RED e o procedimento de transição já podem ser definidos. (`app/docs/CORTES.md:754–758`)

---

## 2. Etapa 4 — Isolamento da volta

### 2.1 Objetivo e medida

Cada tentativa deve executar contra uma fotografia identificável da candidata, com área descartável e recursos próprios ou devidamente reservados. A montagem, os caches, os insumos e a vida de uma tentativa ficam vinculados à sua identidade. (`bin/volta_intermediaria.sh:43–84`; `bin/suite.sh:104–184`; `bin/arvore_do_push.sh:35–104`)

**Antes medido:** 341 minutos de ambiente em sete dias, relativos a 14 registros de volta, um deles sem duração informada. Desses minutos, 129 foram atribuídos à jaula sem Docker. (`logs/ESMERIL-DA-FABRICA/mapa_runner/r.md:67`, x_1 e x_2)

A medida posterior deve abranger sete dias comparáveis:

- Minutos e tentativas de ambiente, por causa.
- Minutos de fila, execução e recuperação.
- Quantidade de voltas, selos e testes realmente executados. [nao verificado]
- Tentativas sem final, sem causa ou descobertas pelo registro.
- Ocorrências comprovadas de interferência entre tentativas.

O pronto proposto é reduzir a referência de 341 minutos e zerar a interferência demonstrável entre áreas de execução. O resultado posterior e o percentual de redução alcançável [nao verificado]. (`app/docs/CORTES.md:778`; x_5, `bin/registro_job.py:1`, função `medida`)

Os 211 minutos atribuídos à bateria de host em x_1 devem ser apresentados separadamente até haver identificação dos jobs pais e filhos. A sobreposição com os 341 minutos [nao verificado]. (`x_1_mapa_runner.md`, tabela de classificação)

### 2.2 Contrato de instrumento

| Item | Contrato proposto |
|---|---|
| Quem chama | Orquestrador, pelo passo autorizado de volta, usando a interface da porta atual. (`bin/volta_intermediaria.sh:34–40`) |
| Quem espera | Supervisor da tentativa, que acompanha Ruff, seleção de impacto, host e suite. (`bin/volta_intermediaria.sh:43–84`) |
| Falha e limite | Preservar precedência dos resultados, prazo de fila e limites dos selos. Teto total da volta [nao verificado]. (`bin/volta_intermediaria.sh:85–103`; `bin/suite_impacto_host.sh:16–68`) |
| Medida | Minutos de ambiente por tentativa em sete dias e contraprovas de isolamento. (`app/docs/CORTES.md:778`) |
| Quem desliga | Supervisor cancela a tentativa autorizadamente superada. Operador desliga a rota mediante corte e após equivalência medida. (`app/docs/PROMPTS.md:3906`; `.claude/skills/raias-e-pouso/SKILL.md:67–72`) |

### 2.3 Entradas, saídas e estados

**Entradas propostas:**

- SHA da candidata, base da obra e identidade do mapa de impacto.
- Lista de arquivos examinados, configuração da régua e decisão de executar ou dispensar host.
- Imagem identificada, montagem de staticfiles, ambiente, recursos de teste e prazos. [nao verificado]
- Dados do MUNDO necessários aos selos de host, obtidos pela porta competente e vinculados à tentativa.

Fundamento: `bin/volta_intermediaria.sh:43–84`; `bin/suite_impacto.py:181–233,240–325`; `bin/suite_impacto_host.sh:376–431`; `bin/arvore_do_push.sh:35–83`.

O montador cria uma área exclusiva com Git, temporários e saídas próprios. Cada filho recebe os insumos fixados para sua execução. O supervisor agrega os resultados. O juiz vigente determina a composição final. (`bin/suite_impacto_host.sh:147–249`; `bin/volta_intermediaria.sh:85–109`)

| Resultado | Regra preservada |
|---|---|
| `0` | Provas exigidas verdes |
| `1` | Vermelho da volta tem precedência sobre a ausência de veredito de outra perna |
| `75` | Vez indisponível |
| `3` | Run ficou sem nascer |
| `2` | Uso recusado |
| `71` | Infraestrutura |

Fonte: `bin/volta_intermediaria.sh:85–103`. A causa precisa da falha exige evidência própria. Em particular, o rc 1 da bateria também pode decorrer de ausência de selos ou recusa de montagem. (`bin/volta_intermediaria.sh:16–28`)

**Escritores e morte:** o montador escreve o manifesto da área, cada executor escreve sua evidência, o titular mantém a reserva do recurso e o registro publica o estado da tentativa. Se o supervisor morrer, a área permanece reservada até prova de término dos filhos, containers e eventual job remoto. Uma retomada usa nova identidade e área própria. (`CLAUDE.md:26–28`; `bin/trava_teste.sh:21–42`; x_5, `bin/registro_job.py:1`, funções `rodando`, `vida`, `recupera`)

### 2.4 Peças atuais

| Destino | Peça |
|---|---|
| Absorve | Execução e composição da volta. `bin/volta_intermediaria.sh:43–82` |
| Absorve | Jaula, montagem somente leitura e namespace. `bin/suite_impacto_host.sh:147–249,282–435` |
| Reutiliza | Coleta confiável dos insumos para os selos MUNDO. `bin/suite_impacto_host.sh:376–431` |
| Reutiliza | Montagem, archive e revalidação da árvore. `bin/arvore_do_push.sh:35–104`; `bin/suite.sh:104–184` |
| Fica | Seleção de impacto, decisão de host e ampliação conservadora da seleção. `bin/suite_impacto.py:181–233,240–325` |
| Fica | Precedência de rc, política de rota e trava do banco compartilhado. `bin/volta_intermediaria.sh:85–103`; `bin/suite.sh:366–410`; `bin/trava_teste.sh:21–42` |
| Morre após equivalência | Limpeza compensatória da candidata e reutilização das mesmas saídas das tentativas absorvidas. `bin/suite.sh:43–103`; `bin/volta_intermediaria.sh:42–109` |

**Correção do mapa x_1:** a cópia atual exige `bwrap` e possui execução isolada com verificação da montagem. O fallback direto descrito no mapa está defasado. O isolamento da etapa 4 deve aproveitar essa implementação e tratar as dependências externas que ainda restam. (`bin/suite_impacto_host.sh:294,433`)

O aval fornecido das 18:08 permite VM exclusiva durante a bateria de host da volta da a13. A autorização para exclusividade permanente de toda volta [nao verificado]. (`x_6_backlog.txt:1`)

### 2.5 Pétrea

As portas `volta_intermediaria.sh`, `suite_impacto_host.sh`, `suite_impacto.py`, `suite.sh` e `arvore_do_push.sh` são comuns segundo a lista fechada atual. Atingir `pista_certifica.sh`, leis em `CLAUDE.md` e `.claude/`, ou selos que nomeiem itens fechados, exige o rito pétreo. (`bin/codex_pergunta.sh:338–359`)

Pontos de contato específicos:

- `bin/pista_certifica.sh::unica`, quando uma mudança afetar a certificação. (`bin/pista_certifica.sh:42–84`)
- `bin/codex_pergunta.sh::fechada` e `petrea`, ao julgar os selos modificados. (`bin/codex_pergunta.sh:348–358`)
- A definição da volta em `CLAUDE.md:146–150`, caso seja necessário alterar seu comportamento obrigatório.

### 2.6 Fatias de construção

| Ordem | RED que deve existir | Mutantes que devem morrer |
|---|---|---|
| 4.1 Fotografia | Duas tentativas do mesmo SHA, alteração posterior da WT, mapa ou staticfiles. Cada resultado corresponde aos insumos originalmente declarados. Mapa indisponível conserva seleção conservadora. | Montar árvore viva, usar HEAD móvel, consultar mapa posterior |
| 4.2 Ruff e host | Montagem recusada ou ausência de bwrap gera infra. Escopo considera renomeação e os caminhos exigidos. Ruff 125 gera infra. Ruff vermelho vence ausência de veredito de outra perna. | Bind gravável, retirar jaula, suprimir seleção de host, considerar Ruff 125 verde | [nao verificado]
| 4.3 Recursos e recuperação | Duas voltas concorrentes, disputa de banco, TERM/KILL antes e depois de GO, descendente ainda vivo, saída incompleta. | Soltar recurso pela morte do PID pai, compartilhar diretório, converter trap interrompido em verde | [nao verificado]
| 4.4 Equivalência e efeito | Mesma candidata e política produzem seleção, argv, rc e evidência equivalentes. Nova rota executa volta real e mede seu resultado. | Zero selos como verde, sobrescrever prova anterior, desligar rota antiga antes da equivalência | [nao verificado]

Fundamento: `bin/tests/test_suite_impacto.py:700–858,957–1035`; `bin/tests/test_volta_intermediaria_rc.sh`; `bin/suite_impacto_host.sh:16–68,147–249`; `.claude/skills/raias-e-pouso/SKILL.md:67–72`.

**Depende da a13:** D1 a D6 da seção 5. Fotografia, montagem, jaula, seleção, precedência e provas adversariais podem ser definidos independentemente do pouso. (`bin/volta_intermediaria.sh:43–109`; `bin/suite_impacto_host.sh:147–249`)

---

## 3. Etapa 5 — Isolamento da inteira

### 3.1 Objetivo e medida

Executar a inteira em ambiente exclusivo por tentativa, preservando a identidade da árvore, a fonte única de LABELS e a certificação vigente do pouso. (`.claude/skills/suite-e-pistas/SKILL.md:13–25,46`)

**Antes medido:** 166 minutos de ambiente em sete dias, distribuídos em 12 registros demonstrados. O conjunto inclui 29 minutos de fila excessiva e 14 minutos de poluição entre testes. (`logs/ESMERIL-DA-FABRICA/mapa_runner/r.md:68`, x_1 e x_2)

O pronto proposto é reduzir os 166 minutos em janela comparável, com zero interferência comprovada entre tentativas e zero certificações de árvore alheia. Medir também esperas, execução, tentativas sem causa, volume, carga e resultados de cada rota. Resultado posterior [nao verificado]. (`app/docs/CORTES.md:778`; `.claude/skills/suite-e-pistas/SKILL.md:46`)

Há uma dependência complementar já decidida pela PISTA-PESO. Em 18/12, a pista3 de dez núcleos recebeu simultaneamente duas inteiras com `parallel 8`. O corte estabeleceu admissão pela soma dos trabalhadores em voo, mantendo o paralelo da certificação, e mandou versionar o servidor da pista no repositório. Essa medida tem janela própria de duas horas antes e depois. (`app/docs/CORTES.md:793`)

### 3.2 Contrato de instrumento

| Item | Contrato proposto |
|---|---|
| Quem chama | Orquestrador para inteira pré-Opus após aceite

[truncado em 20000 de 36238 caracteres]

## 19/12 19:38 · sessao 492052e1fef9 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | leis rascunhadas 1 | ja respondidas por lei escrita 3 | proximo: corte literal da matriz de camadas | onde: app/docs/RELATO.md:417

## 1. O que o P0 sustenta

O aval PIRAMIDE-DOS-JUIZES-0612-1820 já determina as quatro camadas e estabelece que ninguém pula camada. Falta definir precisamente quais dependências a guarda aceitará. `app/docs/PROMPTS.md:3602`

| Universo | Faces | Fichas |
|---|---:|---:|
| P0 fechado | 1.031 | 623 |
| Com dinheiro | 216 | 124 |
| Demais | 815 | 499 |
| Financeiras com pelo menos um leitor R | 57 | 34 |

Fontes: anexo x_2, `leitura_c14/r.md:198-450`, `p0_c15.md:28-190`, `app/docs/RELATO.md:2130,2139,2158`. A última linha resulta da contagem das fichas com coluna R preenchida no x_3, cruzada com suas faces no x_2.

Os 51 recalculadores são sítios de leitura dentre 1.311 pares ficha × sítio. A classificação exaustiva das violações por camada permanece [nao verificado]. `app/docs/RELATO.md:2139`

## 2. Os quatro enunciados de camada

### 0 — Fato cru e propriedade da escrita

**Já respondido por lei escrita.**

**Enunciado:** o fato entra pela porta canônica. Juízes consultam os fatos e publicam suas decisões. Consumidores solicitam alterações pela porta do escritor responsável. `app/docs/LEIS.md:65,71,76,78`

- **Leis e cortes.** L-007, escritor único. L-020, célula soberana. L-030, porta da batida. O contrato estrutural exige também idempotência. `app/core/contratos_estruturais.py:32-38`
- **Juízes e entidades ordenados.** Batida, camada 0 (`app/ponto/models.py:12-35`), com escritor em `app/ponto/registro_batida.py:171`. A célula possui porta própria para geração, lavra e carimbo (`app/core/portas.py:99-121`).
- **Violação demonstrada.** Duas operações possuem dois escritores cada. O primeiro visto do holerite é gravado por `app/api/views.py:1229` e `app/holerite/views.py:1296`. A assinatura é criada por `app/api/views.py:1277` e `app/holerite/views.py:1533`.

**Alcance P0:** quatro fichas relacionadas, somando cinco faces financeiras de AP12, AP13, HL26 e HL28. Quatro sítios de escrita demonstrados na cópia. O total exaustivo de escritores irregulares é [nao verificado]. `p0_c15.md:74-132`

**Selo:** censo de escrita por entidade e campo, exigindo uma porta canônica, seguido de teste de idempotência pelos dois canais. Escritas indiretas sem atribuição resolvida permanecem fora da prova estática. `app/core/censo_escritas.py:8-46`

### 1 — Juiz de fato

**Já respondido por lei escrita.**

**Enunciado:** uma pergunta elementar tem uma autoridade. Ela lê seus insumos e publica o predicado que os demais consultam. A persistência passa pela porta declarada. A fronteira geral das dependências fica na decisão da camada 2. `app/core/juizes.py:3-16`, `app/docs/LEIS.md:60,65`

| Juiz | Camada | Fonte |
|---|---:|---|
| `batidas_apuraveis` | 1 | `app/ponto/turnos.py:2992` |
| `tem_gps` | 1 | `app/ponto/services/geofence.py:126` |
| `codigo_dominio_e_numerico` | 1 | `app/colaboradores/services/cadastro.py:53` |
| `recusa_ancora_futura` | 1 | `app/escala/models.py:1085` |

**Leis e cortes:** L-002, L-025, L-011, L-111 e o precedente JUIZ-TEM-GPS-NASCE, que manda todos os leitores consultar o mesmo predicado. `app/docs/LEIS.md:60,69,76,139`, `app/docs/CORTES.md:572`

**Violação demonstrada:** NE2, uma ficha financeira com duas faces. O limite da âncora é calculado pela mesma expressão em `app/escala/models.py:1113` e `app/escala/services/fase_na_tela.py:25`. Há dois respondedores e um excedente.

**Selo:** mutar o predicado canônico e exigir que seus leitores acompanhem a mudança. Complementar com censo AST das expressões equivalentes. Equivalência semântica geral e despachos dinâmicos permanecem [nao verificado]. `app/core/juizes.py:8-16,1408-1441`

### 2 — Juiz composto e direção das dependências

**Único rascunho para corte.**

**Enunciado candidato:** o juiz composto obtém os vereditos das perguntas componentes nas respectivas autoridades. Publica uma decisão própria e, quando houver persistência, utiliza a porta responsável. A matriz deve fixar quais leituras entre camadas são permitidas. `app/docs/PROMPTS.md:3602`, `app/docs/LEIS.md:60,65`

**Já parcialmente respondido:**

- L-024 e L-095 proíbem derivar novamente o previsto e o dinheiro do dia. `app/docs/LEIS.md:75,115`
- O corte K9 determina explicitamente uma composição de competência entregue com holerite publicado. `app/docs/CORTES.md:87`
- O corte FIO-E0-V4 estabelece `tarefa_do_dia` como juiz composto puro, com zero escritores. `app/docs/CORTES.md:569`

| Juiz | Camada | Fonte |
|---|---:|---|
| `par_completo` | 2 | `app/ponto/turnos.py:2182-2202` |
| `competencia_fechada_para_celula` | 2 | `app/folha/export.py:709-741` |
| `tarefa_do_dia` | 2 | `app/chamados/services/tarefa_do_dia.py:1264` |
| `classificar_export` | 2 | `app/folha/export.py:879-897` |

**Achado que exige corte:** K9 consulta outro juiz e também consulta diretamente o fato publicado em `Holerite.objects.filter`. Uma guarda de adjacência estrita acusaria uma composição expressamente autorizada. `app/folha/export.py:730-741`, `app/docs/CORTES.md:87`

**Faces P0 candidatas à guarda:** IN07 contém duas faces em uma ficha financeira, com quatro sítios R nas fórmulas de VA e VT. Os cálculos e a apresentação estão nas próprias views. `app/inteligencia/views.py:152,160,460,481`

A contagem definitiva de saltos proibidos depende do corte sobre a matriz. [nao verificado]

**Selo:** declarar camada por pergunta e função, resolver chamadas por AST e reprovar arestas proibidas ou ciclos de dependência entre autoridades. Um mutante que substitua a consulta ao juiz pelo predicado cru deve ficar vermelho. `app/core/juizes.py:8-16`, `app/core/mapa/contrato.py:91-113`

### 3 — Consumidor

**Já respondido por lei escrita.**

**Enunciado:** tela, API, PDF, TXT, contador e vigia consultam a decisão publicada pela autoridade. Podem formatar a saída e encaminhar atos às portas canônicas. `app/docs/LEIS.md:60,65,88,96-97,115`

**Leis e cortes:** L-002, L-038, L-060, L-061, L-095 e FIO-MORTO-E-ESTRUTURAL. `app/docs/CORTES.md:64`

**Violações demonstradas:**

| Ficha | Autoridade e camada | Consumidor, camada 3 |
|---|---|---|
| FE05 | `pode_agendar`, 2 (`app/ferias/models.py:233`) | Template repete o predicado (`app/templates/ferias/saldo.html:46`) |
| IN07 | `custo_mensal`, 2 (`app/colaboradores/models.py:821`) | Views reproduzem a fórmula de VT (`app/inteligencia/views.py:152,460`) |
| HL31 | Filtro da célula, 2 (`app/holerite/views.py:395-411`) | CSV aplica predicado próprio (`app/holerite/views.py:1079`) |

**Alcance demonstrado:** duas fichas financeiras com três faces associadas, mais HL31, fora do financeiro. Em HL31, para uma linha `lido` sob o filtro `sem_ciencia`, o P0 obteve gaveta **1**, CSV **0**. O predicado divergente continua presente na cópia. `app/docs/RELATO.md:2139`, `app/holerite/matriz.py:379-380`, `app/holerite/views.py:434,1079`

**Selo:** comparar os IDs selecionados pelos consumidores para o mesmo universo e filtro. Para dinheiro, comparar as rubricas publicadas, com caso que morde pela regra. `app/docs/LEIS.md:99,138,159`

Cliente móvel, leitores externos de arquivos e efeito financeiro efetivo em produção permanecem [nao verificado].

## 3. O que o grafo prova

O x_4 informa 97 arestas entre 38 bolhas. O x_5 informa 81 chamadas não declaradas e uma declaração decorativa. São medidas de dependências entre módulos. `app/docs/BACKLOG.md:2402`, `bin/gerar_mapa.py:67-81`

Exemplo concreto de dependência circular entre módulos: `turnos.py` importa `cartorio.marcos_com_teto`, enquanto o cartório consulta `turnos.batidas_apuraveis`. As funções correspondem a perguntas distintas. `app/ponto/turnos.py:3392-3398`, `app/ponto/services/cartorio.py:1374`

A obrigação de declarar chamadas já existe desde o corte de 22/09. A cobertura de camada deverá alcançar funções, perguntas e suas autoridades. `app/core/mapa/contrato.py:15-30`

Os 81 vazamentos ficam como dívida de declaração. Quantos deles representam saltos ou ciclos proibidos entre juízes é [nao verificado].

## 4. Pergunta para o corte

1. **PIRAMIDE P1 — qual matriz de leitura deve virar guarda?** `app/docs/PROMPTS.md:3602`  
   **A)** Adjacência estrita 3→2→1→0, ressalvadas as leituras expressamente autorizadas em lei.  
   Alcance: 1.031 faces, 623 fichas. Custo nominal: até 623 fatias de migração, mais ADR e guarda. `app/docs/BACKLOG.md:2402`  
   Risco: exigir intermediários para dependências legítimas como K9. `app/folha/export.py:709-741`  
   **B)** Autorizar leitura direta da autoridade de fato quando ela responde integralmente à pergunta, composição declarada e acíclica, preservando a proibição de recalcular.  
   Alcance final: 1.031 faces, 623 fichas. Primeiro lote: 34 fichas financeiras, 57 faces associadas, mais HL31. `p0_c15.md:28-205`  
   Custo inicial nominal: 35 fatias de triagem e eventual migração, mais ADR e guarda. Custo efetivo [nao verificado].  
   Risco: uma classificação equivocada permitir esconder um segundo juiz. `app/core/juizes.py:8-16`  
   **Recomendo B**, por preservar as composições autorizadas e atacar a duplicidade demonstrada pelo P0. `app/docs/CORTES.md:87,569`

As duas opções são rascunhos submetidos ao corte literal de Ronald, conforme L-117. `app/docs/LEIS.md:140`

## 19/12 19:37 · sessao d3a1cf79b89d · - · - · origem=Ronald (tmux)

**CREDITO-PARCIAL — sítio 10**

- **Fato e autoridade.** `atraso_por_dia` deriva a chave diária pela entrada civil. O chamador dispõe do mapa de identidade dos períodos publicado pelo motor. (`app/ponto/services/credito_parcial.py:73-88`, `app/ponto/services/fechamento.py:1261-1268`, `app/ponto/motor_calculo_v2.py:313,3011`)
- **Leitores e escritores.** A ausência parcial sem ponta fornece crédito em sua data declarada. O período fornece minutos apurados no dia da jornada. O abatimento alimenta `FechamentoMensal.horas_atraso` e ambas as versões de `DiaPago`. (`app/ponto/services/credito_parcial.py:15-69,91-102`, `app/ponto/services/fechamento.py:1265-1268,1465-1478,1528-1544`, `app/ponto/services/dia_pago.py:293-298`)

Decisões:

1. Transportar o mapa por identidade, reaproveitando o leitor estrito do sítio 11 quando disponível. Retirar o derivador civil conforme L-111. (`app/docs/LEIS.md:139`, `app/ponto/services/credito_parcial.py:73-88`)
2. Ausência de dia em período com atraso impede afirmar o abatimento e sua lavratura integral. (`app/docs/LEIS.md:115,119`, `app/ponto/services/fechamento.py:1098-1160,1499-1508`)
3. Preservar crédito sem ponta, limite do atraso do próprio dia e descarte do saldo excedente. (`app/ponto/services/credito_parcial.py:35-69,91-102`, `app/docs/TICKETS.md:1108`)

**RED:** cadastro D 23:50–D+1 07:50, E00:20/S07:50 em D+1, período com 30 minutos de atraso já apurado e mapa D. Declaração sem ponta de 30 minutos em D zera atraso. Hoje a chave D+1 impede abatimento. Contraexemplo com declaração em D+1 conserva 30 minutos de atraso. A prova pela geometria está em `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`. A reprodução integral pelo motor [nao verificado].

**Recorte:** `app/ponto/services/credito_parcial.py:15-102`, `app/ponto/services/fechamento.py:1098-1160,1261-1268,1462-1498,1525-1544`, `app/ponto/services/dia_pago.py:292-305`.

**Testes e mutantes:** matar fallback civil, chave por timestamp, crédito de outro dia, descarte silencioso de período sem dia, dupla contabilização de parcial com ponta e transferência de crédito excedente. Preservar `app/ponto/tests/test_credito_no_proprio_dia.py:70-94`, `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:134-171,231-268`, `app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:108-119`, `app/ponto/tests/test_dia_pago_soma.py:78-87`.

**Baixa:** J −1 em `app/ponto/tests/test_contract_no_batida_date.py:323-324`. B1 −1 função e −1 ocorrência, `app/core/tests/test_medida_turno_do_par.py:232,290`.

**Mão única.** Compartilha `fechamento.py` com COMPETENCIA-PAGA, ABONO e as curas 5, 11, 12–16. Estado contemporâneo dos arquivos em voo [nao verificado]. (`CLAUDE.md:159-165`, `app/docs/BACKLOG.md:2326,2546`)

**FECHAMENTO — sítios 12–14**

- **12:** pertencimento da batida à fatia usa `_data_local(b.timestamp)`. A seleção deve receber a jornada julgada por PK. A projeção física permanece necessária para alimentar a geometria e os juízos da virada. (`app/ponto/services/fechamento.py:253-264,355-415`)
- **13:** descoberta de dia órfão usa data civil em vez do conjunto de dias julgados menos dias cobertos. (`app/ponto/services/fechamento.py:998,1030-1035`)
- **14:** apropriação dos períodos da passada órfã usa data civil da entrada em vez do mapa publicado pela própria apuração. (`app/ponto/services/fechamento.py:1065-1084`)

Leitores e escritores:

- Vínculo e célula determinam a titularidade da fatia. (`app/escala/alimentacao.py:213,240`, `app/ponto/services/fechamento.py:229-245,277-333`)
- T1 fornece a atribuição por PK e data da jornada. (`app/ponto/turnos.py:3027-3062,3105-3114`)
- Motor publica o dia por identidade do período e fechamento compõe o mapa. (`app/ponto/motor_calculo_v2.py:313,3011`, `app/ponto/services/fechamento.py:424-444`)
- Espelho e fechamento consomem a mesma porta de apuração. (`app/ponto/services/espelho.py:1223-1249`, `app/ponto/services/fechamento.py:991-1002`)
- O mapa órfão alimenta o total mensal e a lavra diária nas duas versões. (`app/ponto/services/fechamento.py:1076-1084,1245-1253,1464-1478,1528-1544`, `app/ponto/services/dia_pago.py:300-303`)

Decisões:

1. Receber atribuição por PK pela entrada única prevista no aval V4, com a mesma autoridade de célula, DNA e universo apurável. Preservar o eixo físico de carga e os juízos da virada, garantindo as marcas reclamadas pela jornada. (`app/docs/CORTES.md:834-838`, `app/docs/LEIS.md:71,76,119`, `app/ponto/turnos.py:3140-3235`, `app/ponto/services/fechamento.py:319-415`)
2. Descobrir dias órfãos pelos dias julgados das PKs apuráveis, descontada a cobertura. A marca sem reclamante conserva o dia devolvido pelo próprio T1. Preservar o escopo O85 de colaboradores com algum vínculo na janela. (`app/ponto/turnos.py:3030-3034,3105-3114`, `app/ponto/services/fechamento.py:1004-1035`)
3. Na passada órfã, apropriar períodos normais e FT pelo mapa de identidade, restringindo ao alvo efetivo. Preservar consulta de objetos frescos, pad físico e soma do mapa comum à lavra mensal e diária. (`app/ponto/services/fechamento.py:1035-1084,1245-1253`, `app/ponto/services/dia_pago.py:300-303`)
4. Declarar ausência de cobertura para minutos sem dia. Preservar gravado íntegro, adicionais vigentes e competências exportadas. (`app/docs/LEIS.md:115,119`, `app/docs/CORTES.md:770-774,834-839`)

**REDs e contraexemplos**

| Sítio | Caso discriminante | Contraexemplo |
|---|---|---|
| 12 | Sobreposição com célula A em D e D+2 e B em D+1. Plantão D 23:50–07:50, E/S D+1 00:02–07:50 julgadas em D. A deve receber 468 minutos uma vez. D+1 está no interior do span A e fora dos dias de A, pelo que o predicado civil elimina ambas as marcas. | Jornada diurna D+1 09h–13h realmente pertence a B. Preservar ainda dois pares no mesmo dia civil atribuídos a dias diferentes. (`app/ponto/services/fechamento.py:277-333,384-390`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-449`) |
| 13 | Último dia de vínculo D e plantão D 23:50–07:50 com E/S na madrugada D+1. T1 responde D, coberto. A descoberta civil cria candidatura órfã D+1 indevida. | Par real 07h–11h em dia sem vínculo deve conservar 240 minutos. (`app/ponto/services/fechamento.py:1030-1035`, `app/ponto/tests/test_o85_buraco_de_vinculo.py:103-148`) |
| 14 | Órfãos D−1 e D+1, jornada D coberta no intervalo da passada. Resultado contém período com entrada D+1 02h e mapa D. O período fica fora do alvo. A chave civil o soma indevidamente. | Par verdadeiro de 240 minutos do dia D+1 permanece no mapa órfão, sem duplicar a jornada D. (`app/ponto/services/fechamento.py:1065-1084`, `app/ponto/motor_calculo_v2.py:2713-2715`) |

A execução dos REDs integrais [nao verificado].

**Recortes:** `app/ponto/services/fechamento.py:121-165,167-276,277-339,340-446,985-1084,1245-1253,1464-1498,1528-1544`, `app/ponto/services/espelho.py:1223-1249`, `app/ponto/turnos.py:3027-3062,3105-3114,3140-3235,3295-3385`, `app/ponto/services/dia_pago.py:300-303`.

**Mutantes e selos:** matar seleção civil, perda de pad, dia UTC cru, perda de PK coincidente, vigência que desrespeita célula, dupla apropriação, descarte de órfão verdadeiro, inclusão de retratada, soma integral do pad, perda de FT, período sem mapa silencioso. Preservar os controles `app/ponto/tests/test_composicao_de_fatias_e_total.py:71-224,233-329`, `app/ponto/tests/test_ramo2_heranca_vao.py:350-465,559-610,896-904,942-982`, `app/ponto/tests/test_o85_buraco_de_vinculo.py:82-157`, `app/ponto/tests/test_o89_motor_nao_escreve_na_batida.py:103-131`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:122-163`, `app/ponto/tests/test_dia_pago_soma.py:78-87`.

**Baixas confirmadas pelo detector AST**, executado em memória com Python 3 `-B`, sem importar Django.

| Sítio | J | B1 |
|---|---|---|
| 12 | −1, conservar registro P físico com ordinal correspondente à expressão sobrevivente | `apurar_por_fatia` atualmente 2 ocorrências, linhas 253 e 255. Se consolidada a projeção física, 2→1. Se mantidas ambas como P, preservar as duas contagens brutas, conforme desenho x3. |
| 13 e 14 | −2 | `recalcular_fechamento_mes` 14→12. As 12 sobreviventes são limites administrativos da competência. |

Registros `app/ponto/tests/test_contract_no_batida_date.py:337-345`, `app/core/tests/test_medida_turno_do_par.py:236-237,294-295`. Resolução de aliases e contagem em `app/core/medida_turno_do_par.py:100-116,197-228,391-401`. Sítios 15 e 16 preservados para desenho x3.

**Mão única.** Abertura depende da entrada comum da obra DIA, prescrita no V4, e dos arquivos compartilhados com COMPETENCIA-PAGA, ABONO e demais fatias. Pouso depende de DIFF das competências 10, 11 e 12, preservação das exportadas e selos atualizados no mesmo commit. (`CLAUDE.md:159-165`, `app/docs/CORTES.md:770-774,834-839`, `app/core/tests/test_medida_turno_do_par.py:518-550`) Estado contemporâneo de arquivos em voo e valores produtivos [nao verificado].

Perguntas de lei destes quatro sítios: **0**, conforme L-020, L-025, L-085, L-095 e o corte do crédito do próprio dia. (`app/docs/LEIS.md:71,76,119,115`, `app/docs/TICKETS.md:1108`)

## 19/12 19:37 · sessao 9db581855eb5 · - · - · origem=Ronald (tmux)

## FOLHA-EXPORT — sítio 4

**1. Fato.** `dias_ferias_com_batida` decide se existe marca física apurável dentro de férias agendadas naquela competência. A autoridade das férias é `ferias_na_janela`, e a do dia da jornada das marcas retidas é `dia_das_batidas`. Existem duas perguntas distintas, já previstas pela lei específica de retenção. (`app/folha/export.py:478-530`, `app/ferias/services.py:49-67`, `app/folha/tests/test_ferias_com_batida.py:1-21`)

**2. Leitores e escritores.**

| Papel | Endereço e significado |
|---|---|
| Escritor do agendamento | `app/ferias/services.py:273,588` — datas administrativas. |
| Escritor da marca | `app/ponto/registro_batida.py:171-283` — instante. |
| Cruzamento das marcas e férias | `app/folha/export.py:501-524` — datas civis. |
| Dia das marcas retidas | `app/folha/export.py:526-530` — dia do turno por PK. |
| Classificador do TXT | `app/folha/export.py:910-911,999-1010` — retenção civil e publicação do endereço do turno. |
| Contagem dos dias retidos | `app/folha/fora_da_folha.py:181-188` — dias civis. |
| Publicação da ação por turno | `app/folha/fora_da_folha.py:230-235,301-315` — dia do turno. |
| Lavra do retrato | `app/folha/retrato_folha.py:1335-1369` — guarda os dois campos. |
| Endereço no retrato | `app/folha/portas_retencao.py:170-198,269-279` — turnos publicados, sem fallback civil. |

**3. Decisões.**

1. Conservar a retenção pelo instante físico dentro do agendamento vigente. A regra específica está escrita em `app/folha/tests/test_ferias_com_batida.py:8-21`. O controle da virada estabelece expressamente data retida 07/11, com Calendário de 06/11. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:9-11,76-85`)
2. A L-085 governa a atribuição da jornada, que chega separadamente por PK. O código já publica a resposta de T1 exclusivamente para as marcas retidas. Preservar o endereço julgado, inclusive quando anterior à janela civil. (`app/docs/LEIS.md:119`, `app/folha/export.py:526-530`)
3. Conservar as exclusões de cancelamento, retratação e fatos de outras competências. (`app/docs/LEIS.md:76`, `app/folha/export.py:489-524`)
4. Provar que a falta de PK no mapa conserva a retenção civil e deixa a ação diária desconhecida. `classificar_export` publica somente o campo vindo de T1, e `datas_da_fonte` utiliza conjunto vazio quando o turno das férias não foi publicado. O controle da ausência de turno já existe. (`app/folha/export.py:528-530,1009`, `app/folha/portas_retencao.py:170-198`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:102-115`)
5. Após prova integrada das duas perguntas, reclassificar J→P pelo desenho x_3. A expressão civil responde à guarda física. Nenhuma fuga civil para o dia do turno foi encontrada nesse fluxo, portanto uma mudança funcional adicional depende de RED que a justifique. (`app/ponto/tests/test_contract_no_batida_date.py:244`, `app/folha/export.py:517-530`)

**Perguntas de lei — 0.** O caso específico de cruzamento da meia-noite já tem gabarito escrito. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-85`)

**4. Recorte.** `app/folha/export.py:478-531,870-911,990-1010`; `app/ferias/services.py:49-67`; `app/ponto/turnos.py:2992-3062`; `app/folha/fora_da_folha.py:181-188,228-236,301-315`; `app/folha/retrato_folha.py:1335-1369`; `app/folha/portas_retencao.py:170-198,269-279`. Testes e catracas abaixo.

**5–6. Casos e mutantes.**

| Caso sintético | Regra e mutante |
|---|---|
| Cadastro D 19h–D+1 07h, férias iniciadas D+1, E19h/S07h. | Retém por D+1 civil, registra D como endereço do turno. Matar troca da retenção pelo dia T1 e troca do endereço pela civil. A execução integrada atual [nao verificado]. O contrato já está selado em `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-85`. |
| Mesmo plantão, férias canceladas. | Não retém por férias. Matar inclusão de cancelada. (`app/folha/tests/test_ferias_com_batida.py:94-100`) |
| Férias D+1, saída retratada ou fora da competência. | Marca retratada fica fora do universo, e o fato fora da janela não retém. Matar ORM cru e alargamento da competência. (`app/folha/export.py:489-518`, `app/folha/tests/test_ferias_com_batida.py:102-108`) |
| Duas marcas físicas em férias, um turno reclamante. | Duas datas físicas quando distintas, um endereço por turno. Matar duplicação de ações. (`app/folha/tests/test_os6_botao_do_dia_c3.py:249-265`) |
| Marca retida sem PK respondida por T1. | Retenção permanece, seção de férias disponível, campo de turno vazio e sem endereço civil inventado. Matar fallback civil. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:102-115`) |

O primeiro caso é uma prova discriminante de reclassificação. Defeito funcional atual nesse caso [nao verificado]. A falha comprovada é a classificação J existente de uma expressão cujo resultado alimenta o cruzamento físico, enquanto o turno sai por campo próprio. (`app/ponto/tests/test_contract_no_batida_date.py:244`, `app/folha/export.py:517-530`)

Preservar `app/folha/tests/test_ferias_com_batida.py:74-108`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:357-401`, `app/folha/tests/test_os6_botao_do_dia_c3.py:249-265`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:218-219`, precedência do código Domínio em `app/folha/tests/test_codigo_dominio_invalido.py:152-156`.

- **J:** −1 semântico por reclassificação da expressão em `app/ponto/tests/test_contract_no_batida_date.py:244`.
- **Turno do par:** conservar uma ocorrência B1 bruta e vincular sua classificação P, conforme desenho x_3, nos registros `app/core/tests/test_medida_turno_do_par.py:211,269,518-550`. Mutantes de ocorrência nova, omitida, troca pela civil e classificação ampla da função.

**7. Mão única.** A regra textual inclui qualquer alteração em `folha/` e `ponto/`. (`CLAUDE.md:159-160,173`) O censo x_1 informa ocupação por COMPETENCIA-PAGA e ABONO-LE-O-CATALOGO. Liberação atual [nao verificado]. Esperar ambos os selos e garantir preservação dos TXTs exportados no corte desta obra. (`app/docs/CORTES.md:829,834-835`)

## CARTORIO — sítio 9

**1. Fato.** `_julgar_colab_corpo` seleciona a primeira marca viva da vida e deriva seu dia pela localização civil. Deve ler o dia da primeira PK apurável, respondido por T1. (`app/ponto/services/cartorio.py:1419-1434`, `app/ponto/turnos.py:3027-3096`)

Há precedente implementado com o mapa histórico completo em `app/ponto/management/commands/emitir_furo_retroativo.py:54-65` e `app/ponto/management/commands/supra_juiz.py:101-115`. O juiz de adesão já está documentado em `app/ponto/services/adesao.py:23-37`, com autorização para consumo pelo cartório em `app/docs/TICKETS.md:357`.

**2. Leitores e escritores.**

| Papel | Endereço |
|---|---|
| Escrita da batida | `app/ponto/registro_batida.py:171-283` — instante e PK. |
| Universo apurável | `app/ponto/turnos.py:2992-3024` — marcas vivas. |
| Escrita da resposta de dia | `app/ponto/turnos.py:3105-3114,3140-3174,3220-3235` — mapa jornada por PK. |
| Coletor atual | `app/ponto/services/cartorio.py:1426-1428` — dia civil. |
| Leitor adesão ausência de marca na vida | `app/ponto/services/cartorio.py:1434-1550`. |
| Leitor normal do piso | `app/ponto/services/cartorio.py:1732-1740` — dia da jornada. |
| Supra-juiz | `app/ponto/supra_juiz.py:314,365-385,505-508` — classificação pré-adoção. |
| Emissão e lavra | `app/ponto/services/cartorio.py:2119-2163,2192-2227`, `app/ponto/portas/celula.py:1646,1817` — chamados, veredito, ata e carimbo. |

**3. Decisões.**

1. Obter o histórico julgado sem recorte, usando a primeira resposta correspondente à primeira PK em ordem `(timestamp, pk)`. A carga já preserva essa ordem. Utilizar a mesma estratégia aplicada aos dois comandos, evitando selecionar previamente uma PK sujeita a desaparecer entre duas leituras. (`app/ponto/turnos.py:3105-3114,3140-3174`, `app/ponto/management/commands/supra_juiz.py:114-115`)
2. A L-025 elimina retratadas, e a L-085 atribui a jornada. Marca viva sem reclamante mantém o dia civil devolvido pelo próprio T1. (`app/docs/LEIS.md:76,119`, `app/ponto/turnos.py:3030-3034`)
3. Preservar ramo `nunca_bateu`, cobertura de ausência, emissores, idempotência e guardas da competência. A ausência real de marcas vivas é distinta de falha técnica durante a carga. (`app/ponto/services/cartorio.py:1434-1550,1650-1675,2192-2227`)
4. Verificar o efeito no carimbo em passagem normal, sem `forcar=True`. A impressão atual utiliza marcas da vizinhança e outros insumos, porém não codifica o piso normal de adesão. A necessidade de mudança do hash para esta cura [nao verificado]. (`app/ponto/services/cartorio.py:500-539,576-584,1597-1599,1640-1675`)

Achado adjacente, fora dos 16. `data_de_adesao` ainda contém derivação civil em `app/ponto/services/adesao.py:39-45`, e os chamadores estáticos encontrados são testes em `app/chamados/tests/test_orfa_sem_candidato.py:27,49`, `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:27,57`, `app/chamados/tests/test_emissao_reata_orfa.py:21,65` e `app/ponto/tests/test_cobparc_v4_procedentes.py:221,237`. Não foi localizado leitor produtivo estático, leitores dinâmicos [nao verificado]. Conferir a L-111 na abertura antes de incluir eventual retirada no recorte. (`app/docs/LEIS.md:139`)

**Perguntas de lei — 0.** A pergunta de atribuição está resolvida pelas L-025/L-085 e pelos controles F5. (`app/docs/LEIS.md:76,119`, `app/ponto/tests/test_pisos_adesao_f5.py:123-174`)

**4. Recorte.** `app/ponto/services/cartorio.py:500-539,576-584,1271-1388,1419-1550,1592-1694,1732-1768,2192-2227,2406-2437`; `app/ponto/supra_juiz.py:308-315,365-419,505-508`; `app/ponto/turnos.py:2992-3096,3105-3114,3140-3235`; `app/ponto/management/commands/emitir_furo_retroativo.py:54-65`; `app/ponto/management/commands/supra_juiz.py:101-115`.

**5–6. Casos e mutantes.**

| Caso sintético | Regra e mutante |
|---|---|
| Primeira jornada da vida D 23:50–D+1 07:50, E00:02/S07:50 em D+1. | T1 devolve D para ambas as PKs. Observar a chamada real ao supra-juiz pelo cartório e exigir `em_operacao_desde=D`, `batidas_no_dia=2`. Hoje o argumento é D+1. Matar retorno à data civil e omissão do piso. (`app/ponto/services/cartorio.py:1428,1735`, `app/ponto/tests/test_pisos_adesao_f5.py:79-84,98-115,123-140`) |
| Primeira marca D−2 retratada, primeira viva D+2, célula de trabalho D encerrada e sem marca. | Piso D+2, protesto `FURO_PRE_ADOCAO`, sem `FURO_SEM_COBRANCA`. Matar universo cru. (`app/ponto/tests/test_pisos_adesao_f5.py:143-166`, `app/ponto/supra_juiz.py:365-385`) |
| Primeira marca distante, diurna, ou nenhuma viva. | Ler a primeira da vida, preservando no segundo caso o ramo `nunca_bateu`. Matar recorte de adesão à janela e fabricação de piso. (`app/ponto/services/cartorio.py:1419-1434`, `app/ponto/tests/test_pisos_adesao_f5.py:169-193`) |
| Primeira PK retratada ou substituída entre leituras. | Toda resposta usada para o piso deve corresponder à mesma carga histórica. Matar seleção de PK seguida de leitura incompatível. (`app/ponto/tests/test_pisos_adesao_f5.py:195-272`, `app/ponto/turnos.py:3140-3174`) |

Criar o cadastro e as marcas do primeiro caso pelas portas reais, usando a geometria já demonstrada no F5 e observando o classificador sem substituir sua resposta. (`app/ponto/portas/celula.py:1415-1468`, `app/ponto/registro_batida.py:171`, `app/ponto/tests/test_pisos_adesao_f5.py:42-115`)

**Precisão do RED.** No caso principal, a divergência do argumento é demonstrável estaticamente. Mudança de cobrança [nao verificado]. Com o dia corretamente casado e duas marcas, o bloco de `FURO_PRE_ADOCAO` exige ausência de fato e, portanto, não basta observar o par completo para afirmar alteração da cobrança. Uma célula que não integra `cels` nem chega à classificação. (`app/ponto/supra_juiz.py:365-385`, `app/ponto/services/cartorio.py:1593-1596,1675-1685`) Usar o RED de fronteira junto dos controles de veredito.

Controles existentes: `app/ponto/tests/test_pisos_adesao_f5.py:123-193,195-272`, `app/ponto/tests/test_supra_juiz.py:92-116`, `app/ponto/tests/test_cartorio_nb_readesao.py:10-23`, `app/ponto/tests/test_x1_folga_sem_adesao.py:83-118,225-256`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:56-57,81-153`.

- **J:** retirar apenas `_tz.localdate(_p.timestamp)` do registro `app/ponto/tests/test_contract_no_batida_date.py:320`. Conservar a projeção física `bj` de `app/ponto/services/cartorio.py:1599`, registrada P em `app/ponto/tests/test_contract_no_batida_date.py:321`.
- **Turno do par:** contagem B1 `_julgar_colab_corpo` 2→1, mantendo a identidade da função e sua ocorrência P. (`app/core/tests/test_medida_turno_do_par.py:231,289,518-550`)

**7. Mão única.** Inclui os arquivos de ponto e a lavra da célula, conforme `CLAUDE.md:159-160,173`. Ocupação de `cartorio.py` por COMPETENCIA-PAGA e ABONO-LE-O-CATALOGO informada pelo censo x_1. Liberação efetiva [nao verificado]. A abertura exige a base posterior ao pouso de dna1, a disponibilidade dos selos e a conferência do arquivo comum. (`app/docs/CORTES.md:834-835`, `app/ponto/tests/test_contract_no_batida_date.py:320-321`, `app/core/tests/test_medida_turno_do_par.py:231,289`)

Execução dos casos, mutantes, consultas e efeito medido em produção [nao verificado]. Nenhum arquivo alterado.

## 19/12 19:36 · sessao 849085a47340 · - · - · origem=Ronald (tmux)

## DISPUTA-EMISSAO — sítios 1 e 2

**Fato.** `_orfao_resolvido_cross_meianoite` responde se a jornada correspondente ao chamado foi fechada na virada. Hoje compara as datas civis da entrada e saída. O juiz já publica `Turno.data_turno`, `cross_meianoite`, bordas e estado. (`app/chamados/services/disputa_emissao.py:786-814`, `app/ponto/turnos.py:329-331`)

**Leitores e escritores.**

- `turnos_do_colab` fornece os turnos julgados, utilizando histórico apurável e cadastro. (`app/ponto/turnos.py:1864-1878,3140-3235`)
- `dia_do_fato` fornece a data de referência do chamado. (`app/chamados/juizes.py:90`, `app/chamados/services/disputa_emissao.py:879-882`)
- `motivo_fora_da_fabrica` transforma a resposta em causa de impedimento da regularização. (`app/chamados/services/disputa_emissao.py:845-894`)
- O repasse utiliza essa decisão antes de criar ou complementar perguntas. (`app/chamados/services/disputa_emissao.py:921,1180-1237`)
- Demais leitores em `app/chamados/services/acoes_disputa.py:226`, `app/ponto/management/commands/processar_alertas_turno.py:382`, `app/ponto/management/commands/detectar_ausencias.py:815`, `app/ponto/management/commands/processar_alertas_avancados.py:189`, `app/chamados/services/pergunta_no_app.py:38,176`.

**Decisões propostas.**

1. Reconhecer a virada exclusivamente quando o turno fechado tiver `data_turno` igual à referência e `cross_meianoite` verdadeiro. L-085, L-002. (`app/docs/LEIS.md:60,119`, `app/ponto/turnos.py:329-331`)
2. Conservar as duas bordas, turno fechado, limite de 26 horas, data inválida retornando falso e a precedência das cobranças por marcos nomeados na ata. (`app/chamados/services/disputa_emissao.py:792-813,817-882`, `app/docs/LEIS.md:97`)
3. Retirar a derivação civil e o import que perder finalidade. L-111. (`app/docs/LEIS.md:139`, `app/chamados/services/disputa_emissao.py:792-813`)

**REDs.**

| Cadastro/batidas | Resposta pela regra e falha atual |
|---|---|
| D 23:50–07:50, E00:02/S07:50 D+1 | Jornada D resolvida. Hoje as duas datas civis iguais produzem falso. |
| D 19:00–07:00, E19:00 D/S07:00 D+1, referência D+1 | Falso. O par pertence a D. Hoje o predicado aceita D+1. |
| D 22:00–06:00, pausa 00:30–01:30, sem saída final | Falso. Turno aberto e intervalo não resolvem o chamado. |

Fundamentos `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123,137-148`, `app/chamados/services/disputa_emissao.py:786-814`, `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`. Execução [nao verificado].

**Mutantes e controles.** Reintroduzir discriminação civil, aceitar referência D+1, eliminar guarda de turno aberto, tratar turno diurno como virada, retirar precedência da ata. Controles `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`, `app/chamados/tests/test_c5_fabrica.py:33-41`, `app/chamados/tests/test_pergunta_no_app_causas.py:33-53`.

**Recorte do brief.** `app/chamados/services/disputa_emissao.py:786-814,817-894,1180-1237`, `app/ponto/turnos.py:255-331,1864-1878`, testes e leitores acima. Baixar dois J em `app/ponto/tests/test_contract_no_batida_date.py:173-174`, retirar a identidade B1 e suas duas ocorrências em `app/core/tests/test_medida_turno_do_par.py:202,260`, conservando os controles de registro.

**Mão única**, pela alteração simultânea da catraca em `ponto/tests` (`CLAUDE.md:159-174`). Conflito indicado no x_1 com COMPETENCIA-PAGA e possível ORFAS-VOLTOU. As obras constam de `app/docs/BACKLOG.md:2546,2261`. Arquivos candidatos efetivamente ocupados [nao verificado]. Aguardar dna1 e liberação dos selos.

## ESCALA-UTILS — sítio 3

**Fato.** O destino das marcas não consumidas pela montagem é decidido pela data civil de `locs[_k][0]`. A resposta de jornada por PK pertence ao juiz, incluindo a marca sem turno reclamante. (`app/escala/utils.py:1960-1983`, `app/ponto/turnos.py:3027-3054,3105-3114`)

**Leitores e escritores.**

- `locs_brutas` conserva timestamp, tipo, indicação de intervalo e objeto da batida. A grade controla consumo e sobras por linha. (`app/escala/utils.py:1452-1466,1536-1544,1569-1604,1894-1900,1962-1983`)
- A sobra participa do preenchimento de `I`, lista de órfãs, overlays e razões por ocorrência. (`app/escala/utils.py:1969-2001,1028-1059,2229-2232`)
- O cartório consome a grade apurável, escreve a ata e lavra o veredito da célula. (`app/ponto/services/cartorio.py:763-811,1361-1385,1616-1623,2192`)
- Leitores de grade em `app/ponto/services/espelho.py:512`, `app/relatorios/pdf_espelho.py:280`, `app/colaboradores/services/calendario.py:437-449`, `app/ponto/services/fechamento.py:600`. Exportação lê o veredito em `app/folha/export.py:1482`.

**Decisões propostas.**

1. Transportar o mapa por PK produzido pela mesma chamada que fornece `_turnos_pre`. O carregador entrega `(turnos, dias)`, porém `turnos_do_colab` e `turnos_para_grade` descartam o mapa. Expor essa resposta conjunta, mantendo os contratos dos outros leitores. L-002/L-085. (`app/ponto/turnos.py:1864-1878,3140-3235,3363-3372`, `app/docs/LEIS.md:60,119`)
2. Usar também esse destino julgado para a marca efetivamente sem reclamante. Preservar ordenação, consumo único, multiplicidade e identidade. (`app/ponto/turnos.py:3043-3054,3105-3114`, `app/escala/utils.py:1452-1466,1962-1983`)
3. Conservar a ata da montagem corrente como insumo da passagem final e transportar junto o mapa dessa passagem. A grade, sua reconciliação, o realizado e as razões das sobras precisam concordar com a resposta do juiz usada para lavrar. Acordo entre mapas após troca da ata deve ser provado pelos REDs de convergência. (`app/escala/utils.py:2013-2049,2198-2232`, `app/docs/LEIS.md:71,124`)
4. Remover a dependência da reconciliação de saída órfã em `data_turno + 1`. Consultar a ocorrência pela mesma identidade e linha decidida. Preservar as guardas de ponta fechada, marco apagado, cadastro L-084 e marco mais próximo. (`app/escala/utils.py:2070-2197`, `app/docs/LEIS.md:118,158`)
5. Preservar o universo apurável e o cru da exibição. O cartório já filtra retratadas e documenta a diferença da exibição. A autoridade prevê projeção crua com reapresentação das retratadas. (`app/ponto/services/cartorio.py:1361-1379`, `app/ponto/turnos.py:3117-3139`, `app/docs/LEIS.md:76`)
6. Atualizar o vigia da divergência ata × turno para reconhecer sobras nas linhas julgadas das atas novas, conservando a detecção nas atas históricas. Hoje o vigia procura a borda na ata do dia civil. (`app/ponto/services/vigia_pareador_celula.py:69-114`, `app/ponto/tests/test_vigia_pareador_celula.py:77-88`)

A forma existente de declarar recusa da grade quando não há resposta para uma PK está [nao verificado]. L-002/L-085 impedem resolver tal ausência pela conversão civil local.

**REDs.**

| Cadastro/batidas | Resposta e falha atual |
|---|---|
| D 23:50–07:50 sem pausa fixa, E00:02/S08:00 D+1. Grade com dia único D, tolerância de 1 minuto e marcas do pad | Provar antes que o juiz atribuiu ambas a D. A S fica fora do envelope do alinhamento, e hoje é descartada por D+1 não estar em `_idx_por_data`. Deve aparecer uma vez em D, como ponta quando cabível ou sobra. |
| Dois plantões, E/S D+1 00:02–07:50 e D+2 00:10–07:50 | Destinos D e D+1, respectivamente. Exercitar a passagem das marcas pelo ramo de sobra. |
| Cadastro 21:00–06:00, S09:00 D+1 sem entrada | Marca residual pertence a D+1. Atribuir todas as madrugadas à véspera viola o controle existente. |
| Duas ocorrências no mesmo minuto | Preservar as PKs e multiplicidade, inclusive no carimbo de razões. |
| Duas lavras consecutivas com os mesmos fatos | Mesma ata, mesmos turnos e minutos, sem inversão do papel causada pela ata anterior. |

Fundamentos `app/escala/utils.py:666-717,1849-1852,1962-1983,2070-2197`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`, `app/escala/tests/test_razao_sobra_fonte.py:101-131`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:175-193,301-346`. Alcance e execução dos novos REDs [nao verificado].

**Mutantes e controles.** Matar destino civil, destino por timestamp coincidente, descarte do pad que pertence à janela, leitura do mapa da ata antiga na passagem final, aritmética D+1 da reconciliação, alteração de cadastro incoerente, perda de ocorrência e perda do cru da exibição. Controles em `app/escala/tests/test_razao_sobra_fonte.py:87-131`, `app/escala/tests/test_saida_valida_vira_orfa.py:80-165`, `app/ponto/tests/test_bateria_lavratura.py:501-557,633-691`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:175-193,301-346`, `app/escala/tests/test_cobertura_parcial_periodo.py:342-350`, `app/escala/tests/test_grade_fuzz.py:75-110`, `app/ponto/tests/test_vigia_pareador_celula.py:77-88`.

**Recorte do brief.**

- `app/escala/utils.py:1028-1059,1405-1466,1536-1604,1733-1780,1849-1900,1950-2001,2013-2049,2070-2197,2198-2232,2484-2504`.
- `app/ponto/turnos.py:1864-1878,3027-3054,3105-3139,3140-3235,3363-3372`.
- `app/ponto/services/vigia_pareador_celula.py:69-114`.
- Cartório, leitores e testes citados acima. [nao verificado]
- Baixar um J, `app/ponto/tests/test_contract_no_batida_date.py:238`. B1 de `montar_grade_prevista_periodo_por_turno` passa de cinco para quatro ocorrências, preservando a identidade da função em `app/core/tests/test_medida_turno_do_par.py:210,268`.

**Mão única.** A fatia alcança célula, catracas em `ponto/tests` e as interfaces de turno. (`CLAUDE.md:159-174`). Espera ABONO-LE-O-CATALOGO conforme x_1, obra registrada em `app/docs/BACKLOG.md:2326`, além da liberação dos selos e da autoridade entregue pela INTERVALO. Ocupações efetivas dos arquivos [nao verificado].

**Perguntas de lei.** Zero nas duas fatias. A atribuição está determinada pela L-085, L-020 e L-002. (`app/docs/LEIS.md:60,71,119`) Coerência da passagem de mapas, existência de recusa da grade e cobertura dos REDs exigem conferência de construção [nao verificado]. Nenhum arquivo criado, editado ou apagado.

_5235 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
