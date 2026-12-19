# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 20:47** · publicado em **19/12/2026 20:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 20:47 · sessao 3dae9ee28297 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 1 | fila 4 | proximo: resolver o alcance da escrita em competencia entregue | onde: app/escala/services/furos_diarios.py:76

## 1. Dono do dia

A correção consulta a autoridade declarada. `vinculos_dos_dias` carrega inclusive as geradoras que estão fora da janela e delega a escolha a `vinculo_do_dia`. `app/escala/alimentacao.py:362-370`.

No cenário dos testes: [nao verificado]

| Dia | Dono |
|---|---|
| 03 e 04/08 | Vínculo anterior |
| 05 a 07/08 | Vínculo atual |

A premissa confere os IDs das geradoras efetivamente gravadas. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:83-89`.

**FILA 1 — Órfão de vínculo com ata positiva.** Contraexemplo: célula de 05/08 cuja geradora encerrou em 04/08. A juíza devolve `None`, mesmo existindo outro vínculo vigente. A grade pode continuar apresentando a ata como trabalho. `app/escala/alimentacao.py:281-298`, `app/escala/services/leitor_celula.py:515-553`.

Se o vínculo ativo estiver suspeito, antes o furo desaparecia. Depois, o dia sem dono passa pelo veto e pode ganhar FuroDiario. A passagem está expressamente autorizada pela D2, mas merece prova específica para a geradora fora da vigência, cuja responsabilidade é de cadastro. `x_7_delta.patch:26-28`, `app/escala/services/furos_diarios.py:50-56`, `app/escala/tests/test_escala_vigente_pergunta_a_celula.py:80-86`.

O teste existente cobre 12/08 sem vínculo cadastrado. O caso com geradora inválida e vínculo atual suspeito permanece sem prova dedicada. `app/escala/tests/test_hx_furos_diarios_celula.py:13-30`.

Dias e colaboradores efetivamente sem dono em produção: [nao verificado].

## 2. Escritores e leitores

| Papel | Sítio |
|---|---|
| Escritor único | `app/ponto/portas/celula.py:1877` |
| Chamador do cron | `app/escala/services/furos_diarios.py:98` |
| Chamador pós-vínculo | `app/colaboradores/services/pos_vinculo.py:89-93` |
| Ranking agregado | `app/escala/services/furos_diarios.py:132` |
| Ranking por colaborador | `app/escala/services/furos_diarios.py:177` |
| Quem cobrar | `app/relatorios/views.py:1704-1713` |
| Relatório de pendências | `app/relatorios/views_pend.py:23-26` |
| Auditoria A4 | `app/chamados/management/commands/auditar_invariantes_chamados.py:1411-1430` |
| Lista de deslogados | `app/ponto/services/deslogados.py:92-102` |

**FILA 2 — Classe `apurado` esconde cadastro suspeito.** Contraexemplo: vínculo atual suspeito e dois dias confiáveis do anterior. O colaborador passa a ter classe `apurado`. A classificação da régua atual fica reservada a quem não possui apuração. O relatório de pendências cadastrais pula justamente a classe `apurado`. `app/escala/services/furos_diarios.py:277-282`, `:300-314`, `app/relatorios/pendencias.py:123-133`.

O campo passa a representar também apuração parcial de uma janela com cadastro suspeito. O brief exclui a revisão desse sítio desta fatia. `x_3_brief.md:15`.

**FILA 3 — Ranking por template continua atribuindo o passado ao ativo.** Os furos recuperados de 03 e 04/08 serão agrupados pelo template atual, caso os vínculos tenham templates distintos. Dívida declarada no selo. `app/escala/services/furos_diarios.py:119`, `:155-159`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:221`.

**FILA 4 — Deslogados ficou fora do censo do construtor.** Dois plantões confiáveis inteiramente furados, anteriores à troca para vínculo suspeito, podem agora tornar o colaborador candidato à lista. Satisfeitas as demais condições, o comando encadeado lavra o retrato e abre pauta de supervisão. `app/ponto/services/deslogados.py:105-186`, `app/ponto/management/commands/lavrar_deslogados.py:69-82`, `app/ponto/services/pautas_dos_deslogados.py:63-83`, `app/config/crons.py:1680-1682`.

A necessidade de alterar esse comportamento permanece [nao verificado].

## 3. O próximo cron e a competência exportada

Considerando a ata positiva de cinco dias dos testes: [nao verificado]

| Régua suspeita | Antes do diff | Depois do diff |
|---|---|---|
| Atual | Apaga os cinco dias | Mantém ou cria 03 e 04; apaga 05 a 07 |
| Anterior | Grava os cinco dias | Apaga 03 e 04; mantém ou cria 05 a 07 |

`x_7_delta.patch:26-28`, `app/escala/services/furos_diarios.py:36-56`, `app/ponto/portas/celula.py:1890-1904`.

**BLOQUEIA 1 — Alteração de FuroDiario em competência entregue.**

Contraexemplo concreto de código:

- Empresa com corte 21, cron em 22/08 e competência de agosto já exportada, ainda sem tranca. A entrega e a tranca possuem predicados independentes. `app/ponto/janelas.py:22-45`, `app/ponto/services/fechamento.py:1844-1851`, `app/folha/models.py:174-188`.
- O cron inclui a competência anterior porque consulta somente `competencia_trancada`. `app/escala/services/furos_diarios.py:72-77`.
- Nesse estado, o diff permite criar os furos confiáveis de 03 e 04/08 ou apagar os suspeitos de 03 e 04/08, conforme o cenário. A porta executa a alteração. `app/escala/services/furos_diarios.py:98-108`, `app/ponto/portas/celula.py:1892-1904`.

Classifico como bloqueio pelo critério explícito de alcance da escrita em competência exportada. O conteúdo do TXT é produzido pela apuração do fechamento, e a retenção consulta o espelho. `app/folha/views.py:203-210`, `app/folha/export.py:1096-1101`. Alteração efetiva de dinheiro ou do TXT já entregue: [nao verificado].

O dado fornecido contém apenas as contagens da sombra de outubro, novembro e dezembro. PKs, datas individuais, estado das exportações e estoque a apagar ou criar: [nao verificado]. `x_3_brief.md:9`.

## 4. Busca do dono

Acesso por chave em `donos[(colab.pk, dt_)]` é seguro para a grade real. A carga inclui cada data que passa pelos mesmos limites usados no laço, e o carregador devolve uma entrada para cada par solicitado, inclusive com valor `None`. `app/escala/services/furos_diarios.py:36-50`, `app/escala/alimentacao.py:362-370`.

Nenhum `KeyError` demonstrado nesse caminho.

## 5. Portas e mutantes

Os cinco testes usam objetos reais, geração pela porta e lavra delegada à porta da célula. A ata e os valores da régua são preparados pela fixture. O teste de persistência chama `apurar(empresa)` e atravessa `gravar_furos`. As duas medições de SQL executam as funções reais por `wraps`. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:37-81`, `:109-144`, `app/escala/models.py:1979-1989`.

| Mutante | Mordida semântica conferida por leitura |
|---|---|
| M1 | Atual suspeito elimina indevidamente 03 e 04 |
| M2 | Vínculo único suspeito devolve cinco linhas |
| M3 | Anterior suspeito elimina indevidamente 05 a 07 |

`app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91-107`.

O placar fornecido registra controle verde e morte dos três mutantes pelos testes esperados. `x_4_placar.txt:1-5`. Tracebacks e asserções exatas das falhas em execução: [nao verificado]. [nao verificado]

A volta fornecida registra 20.949 testes, zero vermelhos, zero fora da catraca e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

## 6. Classes recorrentes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum novo no diff. `app/escala/alimentacao.py:370` |
| Derivação paralela | Contagem continua delegada. `app/escala/services/furos_diarios.py:12-16` |
| Relógio fora da borda | Teto de ontem preservado no cron. Pós-vínculo inclui hoje pela borda explícita existente. `app/escala/services/furos_diarios.py:26`, `:108`, `app/colaboradores/services/pos_vinculo.py:62-63`, `:89` |
| Selo sem mordida | Selo estrutural acusa M1 e os testes comportamentais acusam M1, M2 e M3. `x_4_placar.txt:3-5`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:362-371` |
| Órfão | FILA 1 |
| Campo com dois significados | FILA 2 |

**Condição para liberar:** resolver a escrita sobre competências entregues e certificar sua fronteira com a autoridade `competencia_entregue`. `app/folha/export.py:668`, `app/escala/services/furos_diarios.py:76`.

## 19/12 20:47 · sessao aa27f89be9c6 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: comprovar a montagem dos RED pelos produtores e medir consultas | onde: app/ponto/services/justificativa.py:228

### 1. Chamadores e retorno

| Chamador | Tratamento do retorno |
|---|---|
| Aprovação individual | Descarta o retorno. `app/ponto/services/justificativa.py:408` |
| Aprovação em lote | Descarta o retorno e incrementa a quantidade de justificativas aprovadas. `app/ponto/views.py:1826-1827` |
| Materialização | Soma o inteiro à cascata e publica o total na auditoria e na mensagem. `app/ponto/services/justificativa.py:754-763` |

O Resolver transmite a mensagem da materialização. Nenhum dos três chamadores reduz o inteiro a booleano. `app/ponto/services/veredito_celula.py:345-346`

### 2. Alcance do encerramento

O novo alcance compreende cobranças vivas `turno_aberto` e `batida_ausente`, do mesmo colaborador, dia canônico e justificativa, independentemente do módulo e estado da origem. `app/ponto/services/justificativa.py:16-26,224-232` e `app/chamados/catalogo/modulos.py:83`

- Outro dia, outra justificativa e envelope posterior ficam fora pelo filtro do laço.
- Irmã respondida sem consumo e justificativa alheia pendente continuam protegidas pela unidade de retratação. `app/chamados/reconciliador.py:442-468,591-606`
- A justificativa aprovada regulariza a premissa antes da inspeção dos marcos faltantes. Portanto, uma cobrança que ainda nomeia outra batida pode encerrar. Essa precedência já existe no juiz e na grade, que dispensa os marcos faltantes do dia justificado. `app/chamados/models.py:1367-1389` e `app/escala/utils.py:1382-1387`

**FILA 1 — Divergência de data na cascata preexistente.** O controle de R7 possui célula em D+1 e contexto em D. Se submetido à materialização de D, entraria na cascata pelo contexto, embora esteja corretamente excluído do novo laço pelo dia canônico. A existência desse formato em produção é [nao verificado]. `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:54-68` e `app/ponto/services/justificativa.py:235-247,742-754`

### 3. Duplicação e instância velha

A consulta do laço ocorre após a retratação da origem e seleciona somente vivos. Caso um signal encerre outro chamado depois de carregada a consulta, `reconciliar` relê seu estado no banco antes de decidir. O motor recusa nova retratação de terminal. `app/ponto/services/justificativa.py:22-26,224-232`, `app/chamados/models.py:727-730,788-808` e `app/chamados/catalogo/motor.py:111`

A cascata também relê o estado antes de encerrar. `app/chamados/models.py:1830-1846`

**FILA 2 — Tentativa redundante sobre a origem retida.** Uma origem `batida_ausente`, viva, apontando para J e retida por J2 pendente, recebe uma tentativa como origem e outra no laço. Ambas retornam falso. A auditoria deduplica a retenção, porém as consultas se repetem. `app/ponto/services/justificativa.py:225-231` e `app/chamados/reconciliador.py:591-596,509-513`

### 4. Travas

A ordem permanece Colaborador → Disputas abertas → Chamados → Justificativa na entrada das três portas. A trava inicial já abrange todos os vivos, incluindo os novos alvos do laço. `app/ponto/services/justificativa.py:281-335,689-691` e `app/ponto/views.py:1781-1784`

A retratação reutiliza o mesmo universo de travas antes de consultar a retenção. A rejeição de justificativas pendentes trava essas linhas depois dos chamados. `app/chamados/reconciliador.py:578-593,662-664` e `app/ponto/services/justificativa.py:478-484,572`

Deadlock novo demonstrado [nao verificado].

### 5. Folha

O abono já decorre do status aprovado da justificativa. O fechamento mensal consome `datas_justificadas`, e a grade preserva batidas reais. `app/ponto/services/fechamento.py:897-902` e `app/escala/utils.py:1382-1387`

O encerramento pode disparar julgamento da célula e, pela lavra, recálculo mensal. `app/chamados/signals.py:233-241` e `app/ponto/portas/celula.py:1557-1577`

A retratação conserva a cerca sobre escritas de perguntas de competências entregues. A proteção específica do recálculo mensal depende de `GUARDA_COMPETENCIA`. `app/chamados/reconciliador.py:599-603` e `app/ponto/services/fechamento.py:39-53,1106-1131`

Alteração efetiva de dinheiro ou competência exportada [nao verificado].

### 6. Custo no lote

| Situação da justificativa | Consultas adicionais |
|---|---|
| Sem origem | Zero. `app/ponto/services/justificativa.py:209-210` |
| Origem envelope | Zero consultas de seleção adicionais frente ao HEAD. `x_1_diff.patch`, primeiro hunk |
| Outra origem, sem cobrança elegível | Uma consulta de seleção, com célula carregada junto. `app/ponto/services/justificativa.py:22-26,228-231` |
| Outra origem, com cobrança elegível | Uma consulta de seleção mais as consultas de cada retratação. `app/chamados/reconciliador.py:578-599` |

Chamados sem data forte podem provocar consultas adicionais no juiz do dia. O total SQL por justificativa permanece [nao verificado]. `app/chamados/juizes.py:131-141`

### 7. RED e mutantes

**FILA 3 — Proveniência das montagens.** R1 e R5 injetam deliberadamente célula em D e contexto em D+1 para escapar da cascata. R7 cria diretamente uma justificativa com origem GPS e liga manualmente as cobranças. Os POSTs e a função observada são reais. A produção desses formatos pelos emissores permanece [nao verificado]. `app/ponto/tests/test_materializar_saida_caracterizacao.py:199-229,249-273,305-324` e `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:54-68`

R6 tem respaldo no caminho de reenvio que conserva a origem histórica e liga a nova cobrança. O teste anterior R13 já exercita esse caminho pelo envio real. `app/ponto/services/justificativa.py:128-183` e `app/ponto/tests/test_envio_justificativa_unico.py:387-428`

| Mutante | Falha esperada compatível com x_4 |
|---|---|
| M1 | Tipo booleano ou quantidade incorreta. `app/ponto/tests/test_materializar_saida_caracterizacao.py:271-273,323-324` |
| M2 | R1/R5, total reduzido a um. `app/ponto/tests/test_materializar_saida_caracterizacao.py:323,424` |
| M3 | R3/R7, tentativa retida contabilizada. `app/ponto/tests/test_materializar_saida_caracterizacao.py:380` |
| M4 | R2, cobrança sobrevivente ao envelope terminal. `app/ponto/tests/test_materializar_saida_caracterizacao.py:347-361` |
| M5/M6 | R4, total da cascata incorreto. `app/ponto/tests/test_materializar_saida_caracterizacao.py:397` |
| M7 | R6/R7, cobrança permanece viva. `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:26-104` |
| M8 | R7, origem GPS permanece viva ou falta a trilha de retenção. `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:85-104` |

O placar fornecido é compatível com essas previsões. A asserção exata que falhou em cada execução, particularmente o `ERROR` de M8, permanece [nao verificado].

### 8. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | A seleção reutiliza catálogo e juiz do dia. `app/ponto/services/justificativa.py:16-26` |
| Segundo escritor | Retratação delegada ao escritor existente. `app/chamados/reconciliador.py:647-670` |
| Relógio fora da borda | Testes congelam o instante antes do fim do turno. `app/ponto/tests/test_materializar_saida_caracterizacao.py:171-194` |
| Derivação paralela | Contagem proveniente do retorno de cada retratação. `app/ponto/services/justificativa.py:224-232` |
| Selo sem mordida | x_4 informa oito mutantes mortos. Motivos exatos [nao verificado]. |
| Campo com dois significados | Origem histórica e ponteiro de resposta conservam papéis distintos. A divergência entre data canônica e contexto consta na FILA 1. `app/ponto/services/justificativa.py:163-183,228-229,242-243` |

**Volta informada:** 20.954 testes, zero vermelhos, zero fora da catraca e ruff zero (`x_5_volta.txt:1`). Execução independente [nao verificado]. [nao verificado]

## 19/12 20:43 · sessao b5e419109b90 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: conferir tracebacks do RED e mutantes, registrar filas | onde: app/colaboradores/views.py:2918

## 1. Portas de acesso — confirmadas

- **Lote:** exige `ver_painel_situacional` e devolve 403 antes da consulta de colaboradores e da montagem das linhas. `app/colaboradores/views.py:2918-2943,2965-2969`.
- **Lista:** exige a mesma ação antes de importar e executar `coletar()`. `app/colaboradores/views.py:3170-3173`.
- Ambas obedecem ao juiz oficial, que autoriza superusuário ou usuário com a permissão correspondente. `app/docs/JUIZES.md:56`, `app/colaboradores/mixins.py:322-331`.

## 2. Consumidores — acesso preservado

O painel já exige a mesma ação. Ele gera a primeira sentinela HTMX e cada lote autorizado gera a seguinte. A lista também nasce desse painel. `app/colaboradores/views.py:2726,2860,2973`, `app/templates/colaboradores/partials/painel_situacional.html:306,323`, `app/templates/colaboradores/partials/_ps_lote.html:12`.

Todos os consumidores de interface encontrados na cópia seguem esse caminho. Consumidores externos e acessos efetivos em produção [nao verificado].

## 3. Testes existentes [nao verificado]

| Teste | Verificação | [nao verificado]
|---|---|
| Lotes × paginador | Superusuário, com exigência efetiva dos atributos das linhas. `app/colaboradores/tests/test_selo_lotes_x_paginador.py:38,60,86-98`. |
| Placar situacional | Superusuário, com fragilidade preexistente descrita na F1. `app/core/tests/test_selo_placar_situacional.py:159,251-260`. |
| Performance da lista | Superusuário, exige 200 nos dois GETs. `app/core/tests/test_selo_performance.py:290,337,347,352,384-387`. |
| Autorização da lista | Preserva os casos anteriores e acrescenta staff, ausência de coleta na recusa e coleta efetiva na autorização. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:47-72`. |

## 4. RED e mutantes

| Prova | Placar informado | Motivo esperado pelo código |
|---|---|---|
| RED | 2 falhas no lote (`x_4_placar.txt:2`) | Staff indevidamente admitido e autorizado sem staff recusado. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:81,87`. |
| M1 | 2 falhas no lote (`x_4_placar.txt:3`) | Mesma inversão de autorização do RED. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:81,87`. |
| M2 | 2 falhas na lista (`x_4_placar.txt:4`) | Colaborador e staff sem ação deixam de receber 403. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:50-57`. |
| M3 | 2 falhas na lista (`x_4_placar.txt:5`) | A coleta antecipada viola `assert_not_called()`. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:55-59`. |

Os resultados são coerentes com os mutantes entregues. As linhas exatas das falhas em execução estão [nao verificado], pois o placar contém apenas nomes e quantidades de falhas.

## 5. Achados

**F1 — FILA — Selo sem mordida preexistente.** O teste `test_lote_progressivo_nao_repete_nem_pula` ignora a asserção quando qualquer conjunto está vazio. Contraexemplo: lote devolve 403 ou nenhuma linha, `ids2` fica vazio e o teste passa. Também aceita a perda de linhas intermediárias. `app/core/tests/test_selo_placar_situacional.py:246-260`.

**F2 — FILA — Derivação paralela preexistente.** O painel pesquisa nome, CPF e matrícula, enquanto o lote pesquisa apenas nome e CPF. Contraexemplo: 31 colaboradores em operação com matrículas contendo `12`, sem correspondência desse termo nos nomes ou CPFs. O painel apresenta 30 e solicita o restante, mas o lote retorna vazio. `app/colaboradores/views.py:2784-2788,2823,2843-2844,2864,2948-2951`. Ocorrência em produção [nao verificado].

**F3 — FILA — Lacuna de cobertura da ordem da guarda do lote.** O teste comprova autorização e conteúdo. Contraexemplo: executar `list(colaboradores_em_operacao())` antes da guarda manteria as respostas esperadas pelo teste, violando D1. A implementação atual possui a ordem correta. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:74-87`, `app/colaboradores/views.py:2918-2943`.

## 6. Demais classes

- **Segundo juiz:** eliminado nas duas portas pela adoção de `tem_acao`. `app/colaboradores/views.py:2726,2918,3170`.
- **Órfão:** rotas, templates e importação do juiz possuem consumidores identificados. `app/colaboradores/urls.py:82-85`, `app/colaboradores/views.py:10,2918,3170`.
- **Regressão da volta:** o anexo registra 20.946 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. Execução independente [nao verificado]. [nao verificado]
- **Hash:** conferência independente [nao verificado], pois a cópia não contém metadados Git.

## 19/12 20:38 · sessao 059089e6184d · PISTA-PESO · verificador · origem=Code

RESUMO: verde | proximo: registrar SEM-TRANSBORDO-VM-V4 e seguir o rito da petrea | onde: bin/suite.sh:496-654

## DIVERGÊNCIA

Nenhuma. A V4 resolve as cinco divergências da V2 e a divergência da V3, preservando expressamente as rotas protegidas. (x_1, x_2, x_4; `bin/suite.sh:496-654`).

## NOTAS

### 1. Conferência dos fatos

| Afirmação | Resultado |
|---|---|
| Transbordo na linha 606 | Confere quando nenhuma pista passa pela elegibilidade atual. `bin/suite.sh:594-606`. |
| Data inválida pode contar como vaga | Confere. `bin/suite.sh:508-516`. |
| Data inválida pode contar como fila sem medida | Confere. `bin/suite.sh:539-541`. |
| Cinco divergências da V2 e uma da V3 | Confere. x_2 e x_4. |
| Pouso B de estimativa por peso | Confere. `app/docs/BACKLOG.md:2919`. |
| Cancelamento de volta superada | Regra vigente, com aplicação registrada. `app/docs/PROMPTS.md:3906`; `app/docs/BACKLOG.md:3389`. |

A medida das 20:12 confirma os seguintes números. (x_3).

- 413 linhas ROTA, sendo 356 PISTA e 57 VM.
- 52 processos esperadores da trava.
- Trava detida por PUBLICADOR-NUMA-PASSADA/volta_p5 havia 49 minutos e 11 segundos. [nao verificado]
- Dois jobs rodando e cinco na fila no estado apresentado.
- Quatro worktrees da PISTA-PESO.

A distribuição das 57 rotas VM por causa específica, a ocupação simultânea das duas pistas, o estado da admissão por peso em produção e a correspondência do HEAD com o hash informado estão [nao verificado].

### 2. Leis e cortes vivos

| Norma | Conferência |
|---|---|
| DESENHO-SEIS, item 2 | Compatível. A V4 escolhe a espera entre as alternativas autorizadas, mantém a prioridade da vaga e a tentativa na outra pista. `app/docs/PROMPTS.md:3426,3435`. |
| ROTA-PISTA3 | A restrição original à estimativa pertencia à troca de host. A escolha dinâmica foi autorizada posteriormente. `app/docs/PROMPTS.md:3253,3425-3426`. |
| TRES-B | Preservada a certificação pela própria cópia e a ausência de VM na inteira de pouso. `app/docs/PROMPTS.md:3453`; x_1. |
| CINCO | Preservado o vermelho real, inclusive Chromium, sem repetição. `app/docs/PROMPTS.md:3462`; `bin/suite.sh:799-808`. |
| PISTA-PESO | Preservadas a admissão por peso e a certificação. O pouso B continua previsto. `app/docs/CORTES.md:801`; `app/docs/BACKLOG.md:2919`. |
| PECA-E-PISTA | Preservadas as retenções de pre-opus e obra nova, além do cancelamento de volta superada. `app/docs/PROMPTS.md:3906`; x_1. |
| ORDEM-VIVA | A PISTA-PESO tem precedência quando houver passo andável. `app/docs/CORTES.md:829-830`. |
| ENTRADA-DE-OBRA | A mudança pertence à obra dona já registrada. `CLAUDE.md:233-239`; `app/docs/CORTES.md:854-855`. |
| CONTRATO-DE-INSTRUMENTO | Os cinco campos exigidos estão presentes. O limite da espera na pista foi expressamente decidido. `app/docs/PISTA.md:174-179`; x_1. |
| L-117 | A decisão consta literalmente do aval Ronald. `app/docs/LEIS.md:140`; x_1. |

O registro do contrato no RELATO está [nao verificado]. A alteração da skill exige mão única, opus final completo e APROVA-DIFF antes do merge. (`CLAUDE.md:293-305`).

### 3. Viabilidade técnica e limites

`_rp_estima` distingue as causas pelo diagnóstico, mas todas chegam ao chamador com rc 1.

| Causa | Código |
|---|---|
| Ping inválido ou indisponível | `bin/suite.sh:501-504` |
| Estado indisponível | `bin/suite.sh:505` |
| Linha ilegível | `bin/suite.sh:511` |
| Fila sem medida | `bin/suite.sh:539` |
| Data ilegível, quando convertida | `bin/suite.sh:540-541` |
| Estimativa acima do limite | `bin/suite.sh:547` |

**O objetivo cabe no escopo autorizado.** A distinção das causas, a validação antecipada das datas e a nova escolha podem ficar no roteamento, incluindo a segunda tentativa. (`bin/suite.sh:496-547,589-606,637-654`; x_1).

- **`--espera` nas rotas comuns:** passa a limitar a espera pela trava da VM quando esta for utilizada. O vencimento continua devolvendo rc 75. (`bin/suite.sh:888`; `bin/trava_teste.sh:35-38`; x_1).
- **Job aceito:** a coleta já pode esperar indefinidamente. As três tentativas e os keepalives SSH limitam aspectos do transporte. O teto efetivo do servidor está [nao verificado]. (`bin/suite.sh:688-735`).
- **Pouso e ACORDA:** preservam o teto de elegibilidade de 1800 s, reduzido quando `--espera` for menor, e rc 71 quando nenhuma pista for elegível. (`bin/suite.sh:399-410,589-593,813-832`; x_1).
- **Pedido sem ID:** a variável `_RP_SEM_ID` é reiniciada a cada pedido. A nova linha ROTA VM exige conservar o motivo das duas pistas. (`bin/suite.sh:641-650,664-676`; x_1).
- **Timeouts:** continuam em 30 s para ping e estado, 20 s por consulta histórica e 60 s para o pedido. (`bin/suite.sh:429,501-505,523`).

A expressão “pouso sem VM” refere-se à inteira certificável. O recorte com motivo de pouso mantém seu encaminhamento atual à VM. (`bin/suite.sh:813-825`; `bin/tests/test_suite_rota_pista.sh:354-359`).

### 4. Selos e chamadores

**Selos que precisam acompanhar a mudança**

| Arquivo:linha | Comportamento atual fixado |
|---|---|
| `bin/tests/test_suite_rota_pista.sh:368-369` | Fila cheia encaminha à VM. |
| `bin/tests/test_suite_rota_pista.sh:654-657` | Duas pistas acima do limite encaminham à VM sem pedido. |
| `bin/tests/test_suite_pista_c16.sh:210-217,303` | Fila sem medida encaminha à VM. |
| `bin/tests/test_suite_pista_c16.sh:224-233,304,365-366` | Estimativa de 1800,5 s encaminha à VM. |
| `bin/tests/test_suite_pista_c16.sh:351-354` | Mutante de histórico ambíguo ligado ao caso sem medida. |
| `bin/tests/test_suite_rota_pista.sh:591-597` | Dupla recusa com uma ida à VM. A prova precisa contemplar os dois motivos. |
| `bin/tests/test_suite_rota_pista.sh:824-839` | Âncoras dos mutantes de elegibilidade e segunda tentativa, caso os trechos correspondentes mudem. |

**Selos de comportamento a preservar**

- ACORDA com duas pistas acima do limite, rc 71 e zero VM. (`bin/tests/test_suite_rota_pista.sh:692-713`).
- Pouso com fila sem medida ou acima do limite, rc 71. (`bin/tests/test_suite_pouso_na_pista.sh:615-630,680-695`).
- Volta com SSH indisponível encaminhada à VM. (`bin/tests/test_suite_impacto.py:1072-1093`).
- Tradução de rc 75 remoto para rc 1. (`bin/tests/test_suite_rota_pista.sh:805`).

**Chamadores**

- `bin/volta_intermediaria.sh:71-78` chama a suite para volta, pre-opus e pouso, repassando `VOLTA_ESPERA`, com default 3600. O chamador distingue `VOLTA_SEM_VEZ` de vermelho e infra. (`bin/volta_intermediaria.sh:89-103`).
- A chamada canônica e a política de rota estão documentadas em `.claude/skills/suite-e-pistas/SKILL.md:12-24`.
- Régua e pre-push chamam diretamente a trava. (`bin/regua.sh:165`; `bin/pre-push.sh:142`).

Dependência obrigatória de algum lançador operacional do transbordo por saturação está [nao verificado].

Os comentários de `bin/suite.sh:33,185-188,380-384` também precisam refletir a política aprovada.

### 5. PRONTO

**Mensurável**, após a mudança da linha ROTA VM prevista no aval. (x_1; `bin/suite.sh:606,649`).

- A causa efetiva da ida à VM precisa ser distinguível da ocupação observada. Uma recusa de pedido continua legítima mesmo em pista cheia. (x_1, SEGUNDA TENTATIVA).
- A contagem de aceites deve usar especificamente `ROTA PISTA: host=... job=... sha=...`. (`bin/suite.sh:678`). Outras linhas ROTA registram troca e término. (`bin/suite.sh:644,793,808`).
- A base discriminada de duas horas antes e a espera média efetiva estão [nao verificado]. A medida x_3 cobre seis horas com motivo agregado.
- Para fechar a fatia, é necessário comprovar efeito real em produção, conforme a regra vigente de instrumento. (`.claude/skills/raias-e-pouso/SKILL.md:67-72`).
- As medidas da obra-mãe continuam devidas. (`app/docs/CORTES.md:801`).

### 6. Tabela completa de decisão

Rotas comuns, conforme x_1, ESCOLHA, itens 1–6. Ilegível inclui data de job rodando que não se converte.

| Pista3 ↓ / Pista 2 → | Fora | Ilegível | Vaga | Cheia medida | Cheia sem medida |
|---|---|---|---|---|---|
| **Fora** | VM | VM | 2 | 2 | 2 |
| **Ilegível** | VM | VM | 2 | 2 | 2 |
| **Vaga** | 3 | 3 | 3 | 3 | 3 |
| **Cheia medida** | 3 | 3 | 2 | Menor estimativa | Menor ocupação |
| **Cheia sem medida** | 3 | 3 | 2 | Menor ocupação | Menor ocupação |

Ocupação é a soma de rodando + fila. Todo empate favorece pista3. Estimativas acima do limite atual participam da escolha. (x_1, ESCOLHA).

**Segunda tentativa**

| Primeiro pedido | Estado da outra pista | Decisão |
|---|---|---|
| ID válido | Qualquer | Coleta no host do aceite |
| Sem ID | Fora | VM, com motivo da recusa e indisponibilidade |
| Sem ID | Ilegível | VM, com motivo da recusa e ilegibilidade |
| Sem ID | Vaga | Pedir na outra pista |
| Sem ID | Cheia medida | Pedir na outra pista |
| Sem ID | Cheia sem medida | Pedir na outra pista |

| Resultado do segundo pedido | Decisão |
|---|---|
| ID válido, inclusive com rc SSH diferente de zero | Coletar na segunda pista |
| Sem ID | VM, registrando ambas as recusas |
| Falha de transporte após aceite | ERRO-INFRA rc 71 |

Fundamento: x_1, SEGUNDA TENTATIVA e CONTRATO; `bin/suite.sh:637-678,715-748`.

**As 25 combinações iniciais e os resultados da segunda tentativa têm decisão única.** A V4 também delimita expressamente a validação antecipada da data às rotas comuns, encerrando a divergência da V3. (x_1; x_4; `bin/suite.sh:508-541`).

## 19/12 20:29 · sessao c2ac38aa3ed8 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver a V3 ao chat para corrigir a classificacao de data ilegivel | onde: bin/suite.sh:507-515

## DIVERGÊNCIA

**1. Estado com data ilegível nem sempre significa pista fora hoje.**

O aval afirma que estado ilegível, por linha ou data, equivale a pista fora, «como hoje». (x_1, PISTA VIVA).

O código apresenta três comportamentos distintos:

- Linha fora do formato esperado: pista descartada. (`bin/suite.sh:507-511`).
- Data no formato esperado, mas inválida, com vaga imediata: a pista é considerada elegível antes da conversão da data. (`bin/suite.sh:509-515`).
- A mesma data inválida com fila cheia: pode ser classificada como fila sem medida, pois a ausência de histórico é julgada antes da validade da data. (`bin/suite.sh:539-541`).

Exemplo deduzido do código: um único job rodando desde `2026-13-19 20:10:47` resulta em vaga imediata. (`bin/suite.sh:509-515`).

O objetivo é executável, mas o aval precisa declarar a validação antecipada da data como mudança nas rotas comuns. Aplicá-la também ao pouso e à ACORDA alteraria comportamento expressamente protegido. (x_1, FICA COMO ESTA e PROIBIDO). [nao verificado]

## NOTAS

### 1. Conferência com o vivo

| Afirmação | Resultado |
|---|---|
| Transbordo em `bin/suite.sh:606` | Confirmado quando nenhuma pista passa pela elegibilidade atual. |
| Cinco divergências da V2 | Confirmado. As cinco constam em x_2. |
| 413 linhas ROTA | 356 pista + 57 VM. (x_3) |
| 57 rotas VM por saturação ou indisponibilidade | Confirmada a mensagem agregada. A distribuição por causa está [nao verificado]. (x_3) |
| Trava da VM | 52 processos esperadores e detentor `PUBLICADOR-NUMA-PASSADA/volta_p5` havia 49 min e 11 s. (x_3) | [nao verificado]
| Ocupação | Dois jobs rodando e cinco na fila no estado apresentado. Ocupação simultânea das duas pistas [nao verificado]. (x_3) |
| PISTA-PESO e pouso B | Confirmados em `app/docs/BACKLOG.md:2919`. |
| Cancelamento de volta superada | Regra existente e aplicação registrada. (`app/docs/PROMPTS.md:3906`; `app/docs/BACKLOG.md:3389`). |

A correspondência do HEAD com o hash informado está [nao verificado]. A cópia não disponibiliza metadados Git.

### 2. Leis e cortes vivos

| Norma | Conferência |
|---|---|
| ROTA-PISTA3 | A proibição de alterar a estimativa pertencia à troca de host. A ordem posterior autorizou a escolha pela vaga. (`app/docs/PROMPTS.md:3253,3425-3426`). |
| DESENHO-SEIS, item 2 | Compatível. A V3 preserva a prioridade de vaga imediata e a tentativa na outra pista, escolhendo a espera entre as alternativas autorizadas. (`app/docs/PROMPTS.md:3426,3435`; x_1). |
| TRES-B | Preservada a certificação pela própria cópia e a ausência de VM no pouso certificável. (`app/docs/PROMPTS.md:3453`; x_1). |
| CINCO | Preservado o vermelho real, inclusive Chromium, sem repetição. (`app/docs/PROMPTS.md:3462`; `bin/suite.sh:790-808`). |
| PISTA-PESO | Compatível com admissão por peso, parallel 8 da certificação e futuro pouso B. A medida original da obra continua obrigatória. (`app/docs/CORTES.md:801`; `app/docs/BACKLOG.md:2919`). |
| PECA-E-PISTA | Continuam valendo a retenção da inteira de pre-opus até recorte e verificador verdes, a retenção de obra nova da fila livre e o cancelamento de volta superada. (`app/docs/PROMPTS.md:3906`; x_1). |
| ORDEM-VIVA | A PISTA-PESO tem precedência quando houver passo andável. (`app/docs/CORTES.md:830`; `app/docs/BACKLOG.md:8-9`). |
| ENTRADA-DE-OBRA | A V3 constitui fatia de obra existente, em conformidade com a regra de vincular a mudança à obra dona. (`CLAUDE.md:233-239`; `app/docs/CORTES.md:854-855`). |
| CONTRATO-DE-INSTRUMENTO | Os cinco campos estão presentes. A ausência de teto de fila agora é decisão expressa do aval. Registro no RELATO ainda [nao verificado]. (`app/docs/PISTA.md:174-179`; x_1). |
| L-117 | A mudança vem de decisão literal do Ronald. (`app/docs/LEIS.md:140`; x_1). |

A alteração da skill exige construtor Codex, mão única, opus final completo e APROVA-DIFF antes do merge. (`CLAUDE.md:293-305`).

### 3. Viabilidade e limites

`_rp_estima` distingue as causas pelas mensagens, porém devolve o mesmo rc 1 ao chamador:

| Causa | Código |
|---|---|
| Ping ou estado falha | `bin/suite.sh:501-505` |
| Linha ilegível | `bin/suite.sh:511` |
| Fila sem medida | `bin/suite.sh:539` |
| Data ilegível, quando convertida | `bin/suite.sh:540-541` |
| Estimativa acima do limite | `bin/suite.sh:547` |

A mudança cabe no roteamento de `bin/suite.sh`, disponibilizando os estados separadamente e preservando a elegibilidade antiga nos caminhos protegidos. (`bin/suite.sh:496-547,589-606,637-654`; x_1).

- **`--espera`** passa a limitar somente a trava nas rotas comuns que chegam à VM. O rc 75 continua sendo devolvido pelo vencimento dessa espera. (`bin/suite.sh:888`; `bin/trava_teste.sh:35-38`; x_1).
- **Job aceito:** a coleta atual já pode esperar indefinidamente pelo job. As três tentativas de coleta e os keepalives SSH não constituem teto total de espera. (`bin/suite.sh:688-735`). O limite efetivo do servidor está [nao verificado].
- **Pouso e ACORDA:** preservam o limite atual de 1800 s, inclusive sua redução quando `--espera` for menor, e o rc 71 sem pista elegível. (`bin/suite.sh:399-410,589-593,812-832`).
- **Segunda recusa:** hoje `_RP_SEM_ID` é sobrescrito pelo novo pedido. A V3 exige conservar os dois motivos para publicar a linha discriminada. (`bin/suite.sh:641-650,662-676`; x_1).
- **Timeouts:** ping e estado 30 s, consulta de recibo histórico 20 s e pedido 60 s, conservados pelo aval. (`bin/suite.sh:429,501-505,523`; x_1).

### 4. Selos e chamadores

**Selos que precisam mudar:**

| Arquivo:linha | Comportamento fixado hoje |
|---|---|
| `bin/tests/test_suite_rota_pista.sh:368-369` | Fila cheia leva à VM. |
| `bin/tests/test_suite_rota_pista.sh:654-657` | Duas pistas acima do limite levam à VM sem pedido. |
| `bin/tests/test_suite_pista_c16.sh:211-217,303` | Fila sem medida leva à VM. |
| `bin/tests/test_suite_pista_c16.sh:224-233,304,365-366` | Estimativa de 1800,5 s leva à VM. |
| `bin/tests/test_suite_rota_pista.sh:591-597` | Dupla recusa e formato da mensagem VM. Preservar os dois pedidos e a única ida à trava. |
| `bin/tests/test_suite_rota_pista.sh:824-835` | Âncoras dos mutantes ligadas à elegibilidade e à segunda tentativa. |

**Selos de comportamento protegido:**

- ACORDA com duas pistas cheias, rc 71 e zero VM. (`bin/tests/test_suite_rota_pista.sh:692-713`).
- Pouso com fila sem medida ou acima do limite, rc 71. (`bin/tests/test_suite_pouso_na_pista.sh:615-630,680-695`).
- Volta com SSH indisponível, encaminhada à VM. (`bin/tests/test_suite_impacto.py:1072-1093`).
- Recorte com motivo de pouso permanece na VM, conforme a distinção existente entre recorte e inteira certificável. (`bin/tests/test_suite_rota_pista.sh:354-359`).

**Chamadores comprovados:**

- `bin/volta_intermediaria.sh:71-78` chama a suite para volta, pre-opus e pouso, repassando `VOLTA_ESPERA`, default 3600. Distingue `VOLTA_SEM_VEZ` de infra e vermelho real em `:89-99`.
- `.claude/skills/suite-e-pistas/SKILL.md:12-24` documenta a chamada e a política atual.
- `bin/regua.sh:165` e `bin/pre-push.sh:142` usam diretamente a trava.

Dependência obrigatória de algum lançador operacional do transbordo por saturação está [nao verificado].

A documentação interna de `bin/suite.sh:33,185-188,380-384` também descreve a política anterior.

### 5. PRONTO

**Mensurável após a mudança da linha ROTA VM**, desde que a causa efetiva da ida à VM seja identificável separadamente da ocupação observada em cada pista. (x_1; `bin/suite.sh:606,649`).

- Esperado zero encaminhamentos à VM por saturação com pista viva. Recusas e incompatibilidades continuam sendo causas legítimas. (x_1).
- A contagem de aceites deve usar `ROTA PISTA: host=... job=... sha=...`. Existem outras mensagens ROTA PISTA relativas à troca de host, coleta e término. (`bin/suite.sh:644,678,737,793,808`).
- A base comparável de duas horas, discriminada por causa, e a espera média efetiva das pistas estão [nao verificado]. A medida x_3 apresenta seis horas e uma mensagem agregada.
- Continuam exigidas as medidas da obra-mãe de suites por hora, tempo médio, tempo do estado e carga por pista. (`app/docs/CORTES.md:801`).

### 6. Tabela completa da escolha

Para as rotas comuns, segundo a ESCOLHA de x_1:

| Pista3 ↓ / Pista 2 → | Fora | Ilegível | Vaga | Cheia medida | Cheia sem medida |
|---|---|---|---|---|---|
| **Fora** | VM | VM | 2 | 2 | 2 |
| **Ilegível** | VM | VM | 2 | 2 | 2 |
| **Vaga** | 3 | 3 | 3 | 3 | 3 |
| **Cheia medida** | 3 | 3 | 2 | Menor estimativa | Menor ocupação |
| **Cheia sem medida** | 3 | 3 | 2 | Menor ocupação | Menor ocupação |

Menor ocupação significa menor soma de rodando + fila. Todo empate favorece pista3. Estimativas acima do limite atual participam normalmente da escolha. (x_1, itens 1–6).

As 25 combinações têm decisão única pela redação da V3, ressalvada a divergência sobre o comportamento atual da data ilegível.

**Segunda tentativa:**

| Resultado do primeiro pedido | Estado da outra pista | Decisão |
|---|---|---|
| ID válido | Qualquer | Coletar na pista do aceite. |
| Sem ID | Fora | VM com motivo da recusa e indisponibilidade. |
| Sem ID | Ilegível | VM com motivo da recusa e ilegibilidade. |
| Sem ID | Vaga | Pedir na outra. |
| Sem ID | Cheia medida | Pedir na outra, qualquer estimativa. |
| Sem ID | Cheia sem medida | Pedir na outra. |

| Resultado do segundo pedido | Decisão |
|---|---|
| ID válido | Coletar na segunda pista. |
| Sem ID | VM com os dois motivos de recusa. |
| Falha de transporte após aceite | ERRO-INFRA rc 71. |

Fundamento: x_1, SEGUNDA TENTATIVA e CONTRATO; `bin/suite.sh:637-678,688-735,748-750`.

**Parecer final:** as cinco lacunas de escolha e contrato apontadas na V2 foram respondidas. Resta corrigir a afirmação factual sobre a data ilegível e delimitar sua mudança às rotas comuns. (x_2, divergências 1–5; x_1; `bin/suite.sh:507-541`).

## 19/12 20:24 · sessao b03ad7e0b5fb · HAIKU-OPERADOR · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval V2 | onde: app/docs/BACKLOG.md:2917

## DIVERGÊNCIA (0)

A divergência apontada no anexo x_3 foi corrigida pelo V2. O comportamento descrito agora corresponde ao código. `app/ponto/views.py:1585-1614`.

## NOTAS

- **HAIKU-OPERADOR:** obra, linha 2917, aval de 18/12, raia PRODUTO, estado REGISTRADA, NAO CONSTRUIR e espera pelo 20/20 conferem. `app/docs/BACKLOG.md:2917`, `app/docs/CORTES.md:355`, `app/docs/PROMPTS.md:4019`.
- **Insumo:** caminho, data de 19/12, 24 OPs, 9 casos, 30 perguntas e plano de homologação reservada conferem. Anexo x_2, trecho «contagem da sessao». Autoria e conteúdo integral [nao verificado].
- **MSG-0:** no ar em 19/12 às 14:12, commit `e3b107e69`, 21 arquivos e deploy às 14:12:41 conferem. `app/docs/BACKLOG.md:2708`, `app/docs/RELATO.md:1649`, anexo x_2. A confirmação no aplicativo [nao verificado].
- **Ícone Justificar:** aponta para `abrir_justificativa` nos dois templates do dashboard do colaborador. A V2 é a tela padrão. `app/templates/core/dashboard_colaborador.html:97-107`, `app/templates/core/dashboard_colaborador_v2.html:82-85`, `app/core/views.py:269-270`.
- **Comportamento:** cobrança viva ou justificativa pendente permite acessar a página de justificativa. Na ausência de ambas, redireciona para Abrir chamado. As opções incluem entradas de turnos abertos das últimas 48 horas e dias com cobrança viva, eliminando a duplicação de dias já representados pela entrada. Quando ambas as listas estão vazias, a página exibe um aviso e o link Abrir chamado. `app/ponto/views.py:1585-1614`, `app/templates/ponto/justificativa_form.html:17-36`.
- **Avisos/Chamados:** layout das fases MSG-2 (web-view) e MSG-3 (Android/iOS), registrado e ainda por construir. A MSG-1 fornece a porta única do servidor. `app/docs/BACKLOG.md:2708-2709`, `app/docs/CORTES.md:811-816`, `app/docs/PROMPTS.md:4046`.
- **Referência do RELATO:** o pouso consta na linha 1658 do vivo raspado e na linha 1649 da cópia. O fato registrado coincide. Anexo x_2, `app/docs/RELATO.md:1649`.

## Leis e cortes

Nenhuma incompatibilidade identificada no escopo do registro. O V2 preserva o aval original da HAIKU-OPERADOR, a espera pelo 20/20 e o corte Avisos/Chamados. `app/docs/CORTES.md:797`, `app/docs/CORTES.md:811-816`, `app/docs/LEIS.md:140`.

## PRONTO × PROIBIDO

**Cumprível.**

- Acrescentar somente ponteiro e data à linha existente. `app/docs/BACKLOG.md:2917`, anexo x_1.
- Criar o `PROXIMO.md` informativo, ausente na listagem do anexo x_2. A linha proposta não arma execução automática. `bin/acorda.py:44-58`.
- Registrar o aval no PROMPTS e o despacho no RELATO. `CLAUDE.md:271-275`.
- Manter o ZIP em `logs/`, ignorado pelo Git, e incorporar os registros documentais no próximo marco, conforme L-106. `.gitignore:53`, `app/docs/LEIS.md:134`.

A conferência independente do hash por Git [nao verificado], pois a cópia não contém metadados Git.

## 19/12 20:24 · sessao b4dc677097f6 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | violacoes vivas 3 | nao classificadas 2 | proximo: Code certificar RED-CERTO e opus verificar | onde: app/core/tests/test_piramide_dos_juizes.py:49

## 1. Entrega

- Declarações de camada e composição por família e pergunta. `app/core/juizes.py:1523-1699`
- Resolução de dependências por escopo lexical e quatro selos com catracas nominais. `app/core/management/commands/gerar_diagrama.py:610-957`
- 17 testes estruturais, incluindo os mutantes solicitados. `app/core/tests/test_piramide_dos_juizes.py:40-303`

**Juízes novos = 0.** A projeção do registro pelo `_registro` de `mao_unica.py` retornou conteúdo idêntico ao da base. `bin/mao_unica.py:84-142`

## 2. Classificação

103 perguntas, correspondentes a 90 autoridades distintas. Todas as autoridades possuem definição identificada no censo estático. `app/core/juizes.py:1523-1643`, `app/core/management/commands/gerar_diagrama.py:741-797`

| Família | Camada 1 | Camada 2 | Não classificadas | Declaração |
|---|---:|---:|---:|---|
| célula/precedência | 5 | 5 | 0 | `juizes.py:1524` |
| turno/marcos | 12 | 4 | 0 | `juizes.py:1535` |
| ausência/férias | 14 | 3 | 0 | `juizes.py:1552` |
| chamado | 9 | 15 | 0 | `juizes.py:1570` |
| feriado/prazo | 4 | 2 | 0 | `juizes.py:1595` |
| fechamento | 5 | 4 | 0 | `juizes.py:1602` |
| tela | 5 | 7 | 0 | `juizes.py:1612` |
| portas | 0 | 0 | 1 | `juizes.py:1638` |
| batida | 3 | 1 | 1 | `juizes.py:1626` |
| escala | 2 | 1 | 0 | `juizes.py:1631` |
| **Total** | **59** | **42** | **2** | `juizes.py:1523-1643` |

Não classificadas, nominalmente:

- `MotorBase.calcular_periodo`, cuja implementação registrada é abstrata. `app/ponto/motor_calculo_v2.py:3020-3021`
- `portas_da_tela.censo`, cujo papel envolve consumo de código e logs de uso. `app/core/portas_da_tela.py:156-190`

## 3. Arestas efetivas

O censo encontrou **26 arestas diretas**, todas declaradas, em 797 fontes Python e 286 templates. `app/core/juizes.py:1647-1699`, `app/core/management/commands/gerar_diagrama.py:741-855`

| Autoridade leitora | Autoridades consultadas | Sítio |
|---|---|---|
| competencia_do_chamado | janela_atual | `app/chamados/juizes.py:2672` |
| fio_vivo | pergunta_viva | `app/chamados/juizes.py:1720` |
| ChamadoColaborador.abrir | decidir | `app/chamados/models.py:1034` |
| DisputaSupervisao.pode_fechar | fio_vivo, respostas_sem_veredito | `app/chamados/models.py:2146` |
| retencao | motivo_fora_da_fabrica | `app/chamados/services/pergunta_no_app.py:176` |
| reconciliar_por_ausencia | VIVOS, ABERTAS, ausencia_cobre | `app/chamados/services/silencio_ausencia.py:62-79` |
| vinculo_do_dia | vinculo_cobre_a_data | `app/escala/alimentacao.py:297` |
| classificar_falta | turnos_do_colab | `app/escala/servico_jornada.py:403` |
| status_de_periodo | PeriodoAquisitivo.dias_saldo | `app/ferias/models.py:98` |
| classificar_export | esta_desligado, minutos_previstos_do_dia, competencia_entregue | `app/folha/export.py:1070,1119,1126` |
| competencia_fechada_para_celula | competencia_entregue | `app/folha/export.py:730` |
| janela_anterior | janela_atual | `app/ponto/janelas.py:83-84` |
| periodos_do_dia | vinculo_do_dia | `app/ponto/juiz_batida.py:256` |
| veto_de_lancamento | folga_lancada_do_dia | `app/ponto/precedencia.py:595` |
| resumo_atestados | janela_atual, cobertura_ausencia_periodo | `app/ponto/services/alertas_ausencia.py:45-48` |
| batida_dentro_da_parcial | periodo_da_parcial_no_dia | `app/ponto/turnos.py:2754-2762` |
| par_completo | turnos_do_colab | `app/ponto/turnos.py:2194` |
| proximo_tipo_de | turno_aberto_de | `app/ponto/turnos.py:2562` |
| realizado_do_dia | turnos_do_colab | `app/ponto/turnos.py:763` |
| turno_aberto_de | esta_desligado | `app/ponto/turnos.py:2342-2344` |

## 4. Violações vivas

| Selo | Violações | Catraca |
|---|---:|---|
| 1 — Arestas | 0 | `app/core/juizes.py:1717` |
| 2 — Ciclos | 0 | `app/core/juizes.py:1718` |
| 3 — Recálculos | 2 | `app/core/juizes.py:1703-1710` |
| 4 — Respondedor sem chamador | 1 | `app/core/juizes.py:1712-1715` |
| **Total detectado** | **3** | |

Passivo nominal:

- **FE05.** O template repete o predicado de `PeriodoAquisitivo.pode_agendar`. `app/templates/ferias/saldo.html:46`, `app/ferias/models.py:233-234`
- **HL31.** O CSV aplica igualdade individual de estado, divergindo do filtro universal. `app/holerite/views.py:1079,397-413`
- **Achado adicional da P3.** `status_do_dia_lavrado` possui zero leitores estáticos de produção identificados. Sua forma de lote atende os consumidores. `app/ponto/status_dia.py:201-223`, `app/core/juizes.py:1712-1715`

## 5. RED-CERTO — mutantes entregues

| Caso | Mutante da fonte em memória | Mutante da guarda que deve morrer |
|---|---|---|
| M1 | `batidas_apuraveis` consulta `classificar_export`, com composição declarada. | Retirar a proibição 1→2. `test_piramide_dos_juizes.py:121` |
| M2 | K9 e `classificar_export` consultam-se reciprocamente, com ambas as declarações. | Suprimir a detecção do retorno ao nó inicial. `test_piramide_dos_juizes.py:138` |
| M3 — FE05 | Reintroduzir o predicado próprio após a cura simulada. | Suprimir o reconhecimento do predicado de agendamento. `test_piramide_dos_juizes.py:153` |
| M3 — HL31 | Reintroduzir a igualdade de estado após a cura simulada. | Suprimir o reconhecimento da comparação por igualdade. `test_piramide_dos_juizes.py:169` |
| M3 — catraca | Acrescentar segundo sítio ao mesmo arquivo ou fazer desaparecer a impressão aceita. | Isentar o arquivo inteiro ou retirar uma direção da comparação da catraca. `test_piramide_dos_juizes.py:194` |
| M4 | Remover a chamada preservando o import, ou plantar respondedor sem chamador. | Suprimir a inclusão do respondedor no conjunto de autoridades sem chamador. `test_piramide_dos_juizes.py:209,222` |
| M5 | Retirar aresta efetiva, omitir composição, duplicar declaração ou plantar chave órfã. | Suprimir a conferência entre declaração e grafo ou a validação de chaves. `test_piramide_dos_juizes.py:248,261` |

Também foram incluídos ensaios de import sem uso, isolamento entre funções, aliases, imports relativos, reexportação, sombra lexical e referências entre perguntas irmãs. `app/core/tests/test_piramide_dos_juizes.py:277`

Os três controles positivos do ADR estão no teste de linha 89. A execução dos testes e a morte dos mutantes permanecem **[nao verificado]**, aguardando certificação pelo Code. [nao verificado]

## 6. Limites

Dos 90 respondedores, 86 possuem leitor estático identificado, um integra o passivo do selo 4 e três permanecem como **não sei**. `app/core/management/commands/gerar_diagrama.py:935-947`

| Autoridade com leitura indeterminada | Exemplo de sítio |
|---|---|
| EscalaColaborador.eh_dia_trabalho | `app/api/views.py:266` |
| EscalaColaborador.marcos_do_dia | `app/api/views.py:267` |
| AgendamentoFerias.clean | Despacho de método, sem prova estática de identidade. `app/ferias/models.py:357`, `app/colaboradores/models.py:927` |

O grafo cobre dependências diretas dos corpos inscritos. Dependências mediadas por auxiliares, inferência geral de tipos, despacho dinâmico sem origem identificável e equivalência semântica de outras fórmulas permanecem [nao verificado]. `app/core/management/commands/gerar_diagrama.py:610-797,878-932`

Impacto em produção e total de violações fora dessa cobertura [nao verificado].

## 7. Prova do construtor

- `python3 -m py_compile` concluído com sucesso nos três arquivos alterados.
- Projeção canônica de `mao_unica._registro` conferida na cópia.
- Resultado estático de `cobertura`, no modo padrão, comparado com a base e preservado. `app/core/management/commands/gerar_diagrama.py:1092`
- O teste de formato possui skip explícito quando `bin/mao_unica.py` estiver ausente. A montagem do placar leva `app/` ao container. `app/core/tests/test_piramide_dos_juizes.py:80-87`, `bin/placar_code.sh:140-142`

Comando exato para o Code, a partir de `app/`:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  core.tests.test_piramide_dos_juizes \
  core.tests.test_selo_diagrama_do_codigo \
  --settings=config.settings.ci --noinput
```

Suíte reservada à certificação. A cópia foi devolvida com os três arquivos solicitados e sem artefatos da compilação. [nao verificado]

## 19/12 20:24 · sessao f900d1a1750e · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval ao chat para completar a regra de escolha e o contrato | onde: bin/suite.sh:596-606

## DIVERGÊNCIAS

1. **A escolha entre uma pista medida e outra sem medida continua indefinida.** O x_1 oferece duas grandezas diferentes, segundos de espera e quantidade de jobs. Falta estabelecer a precedência entre elas. A PROIBIÇÃO de acrescentar regras impede o construtor de resolver esse caso por conta própria. (`bin/suite.sh:539-547,596-604`; x_1; `app/docs/PISTA.md:174-179`).

2. **O desempate pode contrariar a prioridade legal da vaga imediata.** Uma pista3 cheia pode ter estimativa de zero segundos quando seus jobs ultrapassaram a duração histórica máxima. A pista 2 pode ter vaga imediata, também com espera zero. O desempate literal do aval escolheria pista3, contrariando a ordem de aproveitar a pista com vaga. (`bin/suite.sh:512-514,540-547`; `app/docs/PROMPTS.md:3426`; x_1).

3. **A fronteira entre pista fora e pista cheia permanece incompleta.** O contrato diz que pista fora antes do aceite segue pela VM. Hoje, a rota ainda consulta a outra pista. O aval precisa decidir expressamente o caso de uma pista fora e outra cheia, além do estado ilegível recebido com SSH bem-sucedido. A lei exige tentar a segunda pista elegível. (`bin/suite.sh:503-511,539-541,594-606`; `app/docs/PROMPTS.md:3435`; x_1).

4. **A segunda tentativa pode reintroduzir o transbordo.** Após pedido sem ID, o código consulta novamente a outra pista pelo limite atual. Se ela estiver cheia ou sem medida, será descartada e o pedido seguirá à VM. O x_1 deixa indefinida a aplicação da nova elegibilidade nessa segunda tentativa e a distinção entre recusa do pedido e saturação. (`bin/suite.sh:637-654,670-676`; x_1).

5. **O contrato de falha e limite está incompleto.** `PISTA.md:174-179` exige erro, timeout e limite. O texto «sem teto novo» não esclarece a consequência operacional de aceitar uma espera potencialmente ilimitada, nem resolve as situações anteriores. O cliente tem prazos nas sondagens e no pedido, mas a coleta após aceite não possui teto total explícito. (`bin/suite.sh:429,501-523,688-735`; x_1). O limite no servidor está [nao verificado].

## NOTAS

### 1. Conferência dos fatos

| Afirmação | Resultado |
|---|---|
| Transbordo na linha 606 | Confere. `bin/suite.sh:606`. |
| 57 rotas VM em seis horas | Confere com as 57 de 413 linhas da medida às 20:12:31. (x_3). |
| 52 esperadores | Confere como contagem de processos `trava_teste.sh`. (x_3). |
| Trava presa aproximadamente 49 minutos | Confere, desde 19:23:21 até 20:12:32. (x_3). |
| PUBLICADOR-NUMA-PASSADA, volta_p5 | Confere a identificação do detentor da trava. A execução específica da bateria de host está [nao verificado]. (x_3). | [nao verificado]
| Saturação das pistas | A medida mostra dois jobs rodando e cinco na fila. O estado simultâneo das duas pistas está [nao verificado]. (x_3). |
| Fatia da PISTA-PESO | Confere o nome da obra, o arquivo e a previsão do pouso B por peso. `app/docs/BACKLOG.md:2919`. |

Quantas das 57 rotas decorreram especificamente de saturação está [nao verificado]. A mensagem atual agrega indisponibilidade, ausência de medida e estimativa acima do limite. (`bin/suite.sh:503-547,606`; x_3).

A correspondência do HEAD com o hash informado está [nao verificado]. A cópia disponibilizada não possui metadados Git acessíveis.

### 2. Leis e cortes vivos

| Norma | Conferência |
|---|---|
| ROTA-PISTA3 | A restrição original à alteração da estimativa pertencia à troca de host. A ordem posterior autoriza a escolha entre pistas. `app/docs/PROMPTS.md:3253,3425-3426`. |
| DESENHO-SEIS, item 2 | Autoriza a espera com ambas cheias, preservando a preferência por vaga e a tentativa na outra pista. Ressalvas nas divergências 2–4. `app/docs/PROMPTS.md:3426,3435`. |
| TRES-B e CINCO | O aval preserva a certificação pela própria cópia, a ausência de VM no pouso e o vermelho real rc 1, inclusive Chromium. `app/docs/PROMPTS.md:3453,3462`; x_1. |
| PISTA-PESO | Compatível com admissão por peso e parallel da certificação. As medidas originais continuam obrigatórias. `app/docs/CORTES.md:801`. |
| PECA-E-PISTA | Continuam valendo a retenção da pre-opus, a retenção de obra nova da fila livre e o cancelamento de volta superada. `app/docs/PROMPTS.md:3906`; x_1. |
| ORDEM-VIVA | A PISTA-PESO tem precedência expressa quando houver passo andável. `app/docs/CORTES.md:829-830`. |
| ENTRADA-DE-OBRA e L-117 | O aval é decisão literal do Ronald dentro de obra registrada. `CLAUDE.md:233-239`; `app/docs/CORTES.md:854-855`; `app/docs/LEIS.md:140`; x_1. |
| Cláusula pétrea | A alteração da skill no mesmo commit exige o rito de mão única e APROVA-DIFF. `CLAUDE.md:293-305`; x_1. | [nao verificado]

### 3. Cobertura da escolha

| Situação | Decisão pelo x_1 |
|---|---|
| Duas estimativas válidas | Menor estimativa, empate pista3. |
| Só uma estimativa válida | Indefinida. |
| Nenhuma medida, ambas com estado legível | Menor quantidade de jobs, empate pista3. |
| Estado ilegível | Classificação insuficientemente explicitada. |
| Uma fora e outra cheia | Limite de aplicação da regra indefinido. |
| Segunda tentativa após pedido sem ID | Nova elegibilidade precisa ser explicitada. |

Fundamento: x_1 e `bin/suite.sh:496-547,594-606,637-654`.

**`--espera` e rc 75.** Pela redação do x_1, nas rotas comuns a fila da pista deixa de respeitar o teto de `--espera`. O rc 75 continua disponível quando expira a espera da trava da VM. O rc 75 recebido de um job remoto continua sendo traduzido para 1. (`bin/suite.sh:589-593,807,888`; `bin/trava_teste.sh:35-38`; x_1).

**Pouso e ACORDA.** A preservação expressa exige manter a elegibilidade atual, inclusive os limites de estimativa, rc 71 sem pista elegível e zero pedidos à VM. A retirada global do limite de `_rp_estima` violaria essa preservação. (`bin/suite.sh:399-410,589-606,812-832`; x_1).

**As duas divergências da V1:**

- PRONTO incompatível com rotas legítimas da VM: resolvida. (x_1; x_2, divergência 1).
- Ausência de regra para filas sem medida: parcialmente resolvida. O caso misto continua aberto. (x_1; x_2, divergência 2).

O contrato contém os cinco campos exigidos, mas precisa completar suas decisões operacionais. Seu registro no RELATO está [nao verificado]. (`app/docs/PISTA.md:174-179`; x_1).

### 4. Selos e chamadores

**Selos que precisam mudar:**

| Arquivo e linha | Comportamento fixado |
|---|---|
| `bin/tests/test_suite_rota_pista.sh:368-369,654-657` | Pistas cheias levam à VM, sem pedido na pista. |
| `bin/tests/test_suite_pista_c16.sh:211-217,303` | Fila sem medida leva à VM. |
| `bin/tests/test_suite_pista_c16.sh:224-233,304,365-366` | Estimativa de 1800,5 segundos leva à VM. |
| `bin/tests/test_suite_rota_pista.sh:824-827,834-835` | Âncoras dos mutantes da rota sem pista e da segunda tentativa. |

**Selos de preservação:**

- ACORDA com ambas cheias, rc 71 e zero pedidos à VM. (`bin/tests/test_suite_rota_pista.sh:692-713`).
- Pouso sem medida ou acima do limite, rc 71. (`bin/tests/test_suite_pouso_na_pista.sh:615-630,680-695`).
- Recusa sem ID nas duas pistas, atualmente uma ida à VM. (`bin/tests/test_suite_rota_pista.sh:591-597`).
- Tradução do rc 75 remoto para 1. (`bin/tests/test_suite_rota_pista.sh:445,805`).

**Chamadores comprovados:**

- `bin/volta_intermediaria.sh:71-78` chama a suite para volta, pre-opus e pouso, repassando `VOLTA_ESPERA`, com default 3600.
- O mesmo chamador distingue rc 75 de rc 71 e de vermelho real. (`bin/volta_intermediaria.sh:89-99`).
- A chamada canônica está em `.claude/skills/suite-e-pistas/SKILL.md:12-24`.
- Régua e pre-push usam diretamente a trava. (`bin/regua.sh:165`; `bin/pre-push.sh:142`).

Dependência obrigatória de algum lançador operacional do transbordo por saturação está [nao verificado].

### 5. PRONTO

**Mensurável como meta, com aferição ainda incompleta.** (x_1; x_3).

- A mensagem agregada atual precisa identificar os motivos individualmente para permitir a contagem exigida. (`bin/suite.sh:606`).
- A contagem de jobs aceitos deve usar a linha com host, job e SHA. Existem outras linhas `ROTA PISTA` referentes a troca de host, coleta e término. (`bin/suite.sh:644,678,737,793,808`).
- A janela comparável de duas horas antes, a condição simultânea das duas pistas e a espera média efetiva estão [nao verificado] na medida fornecida. (x_3).
- O PRONTO da obra-mãe continua exigindo suites por hora, duração média, tempo do estado e carga por pista. (`app/docs/CORTES.md:801`).

**Parecer:** o objetivo tem amparo na lei viva. O vermelho decorre das decisões de rota ainda incompletas diante da proibição de regras adicionais e do contrato obrigatório antes do construtor. (`app/docs/PISTA.md:174-179`; x_1).

## 19/12 20:22 · sessao 51d86821c23d · HAIKU-OPERADOR · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a frase do item 2 e reconferir | onde: app/ponto/views.py:1585-1614

## DIVERGÊNCIA (1)

- O aval afirma que o ícone Justificar **só oferece dia com cobrança viva**. O formulário oferece também turnos abertos das últimas 48 horas, sem exigir cobrança viva para cada turno listado. A existência de uma justificativa pendente também permite acessar o formulário. `app/ponto/views.py:1585-1614`, `app/templates/ponto/justificativa_form.html:28-36`.

## NOTAS

- **HAIKU-OPERADOR:** obra, linha 2917, aval de 18/12, estado registrado e espera pelo 20/20 conferem. `app/docs/BACKLOG.md:2917`, `app/docs/CORTES.md:355`, `app/docs/PROMPTS.md:4019`.
- **Insumo:** caminho, data de 19/12, 24 OPs, 9 casos, 30 perguntas e plano de homologação conferem pelas contagens do anexo x_2. Autoria e conteúdo integral [nao verificado].
- **MSG-0:** pouso às 14:12, commit `e3b107e69`, 21 arquivos e deploy às 14:12:41 conferem. Anexo x_2, RELATO vivo:1658, `app/docs/RELATO.md:1649`. Confirmação efetiva no aplicativo [nao verificado].
- **Ícone Justificar:** ambos os dashboards do colaborador apontam para `abrir_justificativa`. Sem cobrança viva nem justificativa pendente, encaminha para Abrir chamado. `app/templates/core/dashboard_colaborador.html:97-106`, `app/templates/core/dashboard_colaborador_v2.html:82-85`, `app/ponto/views.py:1585-1588`.
- **Avisos/Chamados:** pertencem à MSG-2 (web-view) e MSG-3 (Android/iOS). O corte está registrado e a implantação permanece futura. `app/docs/BACKLOG.md:2708-2709`, `app/docs/CORTES.md:811-816`. O anexo x_2 confirma que OP07 e OP23 originalmente descrevem essa mudança como decidida e ainda não implantada.

## Leis e cortes

Nenhuma incompatibilidade adicional identificada no escopo do registro. O insumo candidato respeita o aval original da HAIKU-OPERADOR e a moratória de lei até 20/20. `app/docs/CORTES.md:797`, `app/docs/LEIS.md:140`, `CLAUDE.md:31`.

## PRONTO × PROIBIDO

**Cumprível**, após corrigir a divergência.

- Acrescentar somente ponteiro e data à linha existente, preservando o estado registrado. `app/docs/BACKLOG.md:2917`, anexo x_1.
- Criar o `PROXIMO.md` informativo. Sua ausência consta da listagem do anexo x_2. A linha proposta não arma execução automática. `bin/acorda.py:44-58`.
- Registrar o aval no PROMPTS e o despacho no RELATO. `CLAUDE.md:271-275`.
- O pacote já está em diretório ignorado pelo Git. Os registros documentais devem acompanhar o próximo marco, conforme L-106. Anexo x_2, `.gitignore:53`, `app/docs/LEIS.md:134`.

Nenhum arquivo foi criado, editado ou apagado nesta conferência.

## 19/12 20:19 · sessao d2e98ae154aa · PISTA-PESO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e o contrato de 5 linhas antes do construtor | onde: bin/suite.sh:589

## DIVERGENCIAS

**Nenhuma comprovada.** A V2 resolve as duas divergencias da V1, definindo a escolha sem estimativa e excluindo as rotas legitimas da VM do PRONTO. (x_1, x_2)

## NOTAS

### 1. Conferencia dos fatos

| Afirmacao do aval | Conferencia |
|---|---|
| Limite de 1800 s | Confere. `bin/suite.sh:589`. |
| Mensagem agregada na linha 606 | Confere literalmente. `bin/suite.sh:606`. |
| 57 linhas de rota para a VM | Confere. x_3, 57 de 413 linhas, todas pelo motivo agregado. |
| 52 esperadores da trava | Confere. x_3, secao trava da VM. |
| PUBLICADOR-NUMA-PASSADA, volta_p5, desde 19:23 | Confere. x_3 registra 19:23:21. | [nao verificado]
| Fatia da PISTA-PESO | Confere o nome canonico e o arquivo. `app/docs/BACKLOG.md:2919`. |

Quantas das 57 rotas foram efetivamente causadas por saturacao permanece [nao verificado]. A mensagem agrega causas distintas. (`bin/suite.sh:504-547,606`)

A correspondencia do HEAD com o hash informado esta [nao verificado]. A copia disponibilizada nao possui metadados Git acessiveis.

### 2. Leis e cortes

- **ROTA-PISTA3 e DESENHO-SEIS (2)** — a proibicao de alterar a estimativa pertencia ao corte da troca de host. A lei posterior admite espera com ambas cheias, e a V2 determina essa escolha expressamente. (`app/docs/PROMPTS.md:3253,3425-3426,3435`; x_1)
- **TRES-B e CINCO** — preservados pela excecao expressa do PROIBIDO da V2. Pouso pela propria copia, certificador, rc 71 de infra e rc 1 de vermelho real, inclusive Chromium. (`app/docs/PROMPTS.md:3453,3462`; `bin/suite.sh:792-819`)
- **PISTA-PESO** — compativel com o corte de admissao por peso. O pouso B tambem preve estimativa por peso, portanto as duas fatias precisarao ser conciliadas. (`app/docs/CORTES.md:801`; `app/docs/BACKLOG.md:2919`)
- **PECA-E-PISTA** — continuam exigiveis a retencao da pre-opus, a retencao de obra nova da fila livre e o cancelamento da volta superada. (`app/docs/PROMPTS.md:3906`)
- **ORDEM-VIVA** — autoriza a prioridade da PISTA-PESO quando houver passo andavel. (`app/docs/CORTES.md:829-830`)
- **ENTRADA-DE-OBRA e L-117** — a V2 e decisao literal do Ronald dentro de obra existente. (`CLAUDE.md:233-239`; `app/docs/LEIS.md:140`; x_1)
- **CONTRATO-DE-INSTRUMENTO** — o aval exige corretamente o contrato antes do construtor. Deve conter quem chama, quem espera, falha e limite, medida e quem desliga. Sua existencia no RELATO esta [nao verificado]. (`app/docs/PISTA.md:174-179`)
- **CLAUSULA PETREA** — o aval autoriza expressamente a alteracao dos selos. O rito de mao unica e APROVA-DIFF continua exigivel. (`CLAUDE.md:293-305`; x_1)

### 3. Comportamento da rota

`_rp_estima` distingue as causas pelo diagnostico, mas devolve rc 1 para todas.

| Causa | Codigo |
|---|---|
| Pista fora | `bin/suite.sh:503-504` |
| Estado ilegivel | `bin/suite.sh:511,541` |
| Fila sem medida | `bin/suite.sh:539` |
| Estimativa acima do limite | `bin/suite.sh:544-547` |

O objetivo cabe na rota do cliente, respeitado o PROIBIDO. A escolha inicial e a tentativa da segunda pista precisam consumir essas causas distintamente. (`bin/suite.sh:596-606,639-654`)

Pontos para o construtor:

- **Uma pista fora e outra cheia:** a pista viva permanece candidata, inclusive sem estimativa, pelas regras 3 e 5 de x_1.
- **Estado ilegivel:** hoje a falta de amostra encerra a funcao antes da validacao das datas dos jobs rodando. A classificacao precisa respeitar essa borda. (`bin/suite.sh:539-541`)
- **`--espera`:** atualmente reduz o teto da estimativa e chega a trava da VM. Pela V2, na rota comum, exceder o limite explicito inferior a 1800 s passa a devolver rc 75. (`bin/suite.sh:589-593,888`; x_1, regra 4)
- **Job aceito:** `--espera` atualmente nao chega ao pedido remoto. Existem tres tentativas de coleta e keepalive SSH, sem teto total explicito no cliente. O teto interno do servidor esta [nao verificado]. Se a regra 4 exigir prazo real ate o inicio, inclusive sem amostra, a estimativa sozinha nao o garante. (`bin/suite.sh:665-669,688-735`)
- **Pouso e ACORDA:** devem conservar a elegibilidade atual, inclusive rc 71 acima do limite. Aplicar-lhes indiscriminadamente as regras 2 a 4 feriria o PROIBIDO. (`bin/suite.sh:399-410,589-606,812-832`; x_1)
- **Recusa sem ID:** a segunda pista tambem precisa ser considerada pela nova escolha. A causa de eventual recusa por saturacao do servidor esta [nao verificado]. (`bin/suite.sh:639-654,670-676`)

### 4. Selos e chamadores

Os dois selos nomeados no aval sao os corretos.

| Selo | Assercao a mudar |
|---|---|
| `bin/tests/test_suite_rota_pista.sh:368-369` | Fila cheia vai a VM. |
| `bin/tests/test_suite_rota_pista.sh:654-657` | Ambas cheias, uma trava e zero pedidos. |
| `bin/tests/test_suite_pista_c16.sh:211-217,303` | Fila sem amostra vai a VM. |
| `bin/tests/test_suite_pista_c16.sh:224-233,304,365-366` | 1800,5 s leva a VM. |

A ancora do mutante da ACORDA tambem precisara acompanhar a mudanca da mensagem agregada. (`bin/tests/test_suite_rota_pista.sh:824-827`)

Devem continuar passando os controles de pouso e ACORDA sem pista, fila sem medida ou acima do limite. (`bin/tests/test_suite_rota_pista.sh:692-713`; `bin/tests/test_suite_pouso_na_pista.sh:615-630,680-695`)

**Chamadores comprovados:**

- `bin/volta_intermediaria.sh:71-78` — volta, pre-opus e pouso. Repassa `VOLTA_ESPERA`, default 3600, e distingue rc 75 de rc 71 em `:89-94`.
- `.claude/skills/suite-e-pistas/SKILL.md:12-24` — chamada canonica pelos agentes e humanos.
- `bin/regua.sh:165` e `bin/pre-push.sh:142` — usuarios diretos da trava, corretamente ressalvados pelo aval.

Dependencia obrigatoria de algum lancador operacional do transbordo para a VM [nao verificado]. O censo dos lancadores vivos em `logs/` tambem esta [nao verificado].

### 5. PRONTO

**Mensuravel quanto ao criterio. Parcialmente demonstravel pelas fontes atuais.** (x_1, x_3)

- A contagem de aceites deve usar `ROTA PISTA: host=... job=... sha=...`, pois ha outras linhas `ROTA PISTA` de troca de host, coleta e termino. (`bin/suite.sh:644,678,737,793,808`)
- A versao do roteador deve ser identificavel. O SHA impresso hoje pertence a arvore pedida para teste. (`bin/suite.sh:636-637,678`)
- A espera media do pedido ao inicio e a composicao dos esperadores por motivo e versao estao [nao verificado] em x_3.
- A medida de base de seis horas precisa ser complementada pela janela comparavel de duas horas. O PRONTO da obra-mae continua exigindo suas medidas proprias. (`app/docs/CORTES.md:801`; x_1, x_3)

**Parecer final:** registrar a V2, cumprir o contrato e seguir para o RED. As notas delimitam a implementacao e a prova do PRONTO. (`app/docs/PISTA.md:174-179`; `CLAUDE.md:24-28`; x_1)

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

_5245 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
