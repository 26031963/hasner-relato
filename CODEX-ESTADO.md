# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 04:58** · publicado em **22/12/2026 04:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 04:58 · sessao 22e5ea61c93b · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: m2 matar K4 e K9, certificar inteira, medir sombra e corredor antes do pouso | onde: app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:285

### 1. Aval literal e escopo

**Parte (1) cumprida no código apresentado.** O recorte seleciona empresas ativas em rollout, fixa a data uma vez e concatena todas as anteriores antes das correntes, preservando a ordem por empresa. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:81-100`

- D1, D2 e D7 cumpridos pela seleção e pelo help. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:73-95`
- D3 e D4 cumpridos pela identificação por tripla, universo por competência e máximo dos contadores da competência. A certificação tem duas lacunas, detalhadas no item 5. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:285-406`
- D5 e D6 preservados nos caminhos de medição, recuperação e seleção explícita. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:96-112,243-279`
- D8 exercitado pelo R6 invertido. `app/folha/tests/test_porta_sem_beco.py:308-323`
- D9 respeitado pelo diff fornecido. A parte (2) continua pendente, pois `medir` ainda chama `cartao_x_txt_divergentes` a cada alvo. `app/folha/porta_export.py:691-699`

A autoridade do valor, do carimbo e do veredito permanece a mesma. O clique conserva os argumentos explícitos e a tentativa. A apresentação do stdout também recebeu ajustes nas execuções manuais. `app/folha/porta_export.py:799,1237-1283,1479-1482`

### 2. Competência anterior e integridade dos gravados

O seletor reutiliza `competencias_a_lavrar`, que consulta K6 para a anterior imediata. TXT invalidado sem substituto devolve a competência ao recorte. Os dois seletores da corrente usam `janela_atual` e o mês e ano de seu término. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/ponto/services/gestao_he.py:455-458`, `app/folha/export.py:700-708`

Quanto à persistência:

| Situação | Efeito |
|---|---|
| TXT vigente | Retrato protegido pela nova consulta ao K6 sob trava de entrega. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:41-46` |
| Competência trancada sem TXT vigente | Pode atualizar o snapshot de HE. `app/ponto/services/he_pendente_lavrado.py:238-257` |
| Holerite publicado sem TXT vigente | Pode atualizar o snapshot de HE. A proteção do holerite pertence ao juiz da célula. `app/folha/export.py:711-740` |

Os escritores alcançados pelo retrato atualizam `MetricaSnapshot`. A apuração chamada pela porta ocorre sem a função de revogação de decisões. `app/ponto/services/he_pendente_lavrado.py:125-183,238-257,287-311`

Há proteção específica para o TXT entregue entre a seleção e a gravação. A rodada ainda pode medir o alvo selecionado antes dessa entrega, mas o retrato fica preservado. Existe teste desse contrato para retrato existente e inexistente. `app/folha/tests/test_he_retem_so_o_colab.py:426-465`

### 3. Censo dos leitores

| Leitor | Conferência |
|---|---|
| `pipeline_placar` | Lê nome, empresa, duração e exit do JSONL. Continua contando uma execução do cron, independentemente de quantas competências foram medidas. `app/core/management/commands/pipeline_placar.py:63-84` |
| Vigia da porta | Percorre pedidos abertos e extrai mês e ano de cada registro. `app/folha/porta_export.py:1341-1353` |
| Tela | Consulta estado com empresa, mês e ano. `app/folha/views.py:321-335` |
| Recusa crítica | Registra empresa, competência e tentativa no objeto, contando uma recusa por transição vencida. `app/folha/porta_export.py:1073-1092`, `app/core/recusa_critica.py:108-139` |
| Cron e scripts | O encadeador espera o carimbo do gatilho e encaminha o stdout ao log. O runner registra o resultado da execução. `bin/encadeado.sh:83-109`, `bin/cron_run.sh:13-26` |
| Estado e medidor de duração | Consomem respectivamente o leitor da recusa crítica e os campos do JSONL. `bin/recusa_estado.py:60-75`, `bin/crons_duracao.py:100` |
| Testes | O contrato literal de `SELO SEM VEREDITO` do clique permanece. O rollout usa `alvo(s)`. `app/folha/tests/test_porta_estado_na_tela.py:259`, `app/folha/tests/test_porta_sem_beco.py:445` |

O placar das 08:40, sozinho, não certifica a conclusão de todos os alvos do selo. Os encadeados não integram `esperados()`, e o estado individual continua no registro da porta. `app/core/management/commands/pipeline_placar.py:40-54,112-150`

### 4. Falha, compartilhamento e interrupção

- Falha na anterior permite medir a corrente da mesma empresa e as demais. `app/folha/tests/test_porta_sem_beco.py:375-400`
- Duas falhas da mesma empresa conservam suas identidades e identificam qual ficou sem registro. `app/folha/tests/test_porta_sem_beco.py:403-423`
- Compartilhamento conserva a tentativa alheia e impede selo verde por ausência de medição. `app/folha/porta_export.py:1177-1188`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:399-407`
- Interrupção ao iniciar as correntes preserva os carimbos anteriores já concluídos. `app/folha/tests/test_porta_sem_beco.py:449-468`
- As chaves de pedido e carimbo incluem competência, empresa e dia. A conclusão verifica a identidade da tentativa. `app/folha/porta_export.py:938-947,1257-1283`

O isolamento R8 abrange assumir, medir, concluir e recuperar a tentativa. Uma exceção durante a seleção inicial ainda interrompe a rodada explicitamente. Ocorrência desse caso em produção [nao verificado]. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:89-95,121-128,243-275`

### 5. Mutantes vivos — dois bloqueios de certificação

Pelo PRINCÍPIO, ambos atingem obrigações desta fatia e têm produtores nas portas de produção pertinentes. São lacunas de prova do comportamento correto presente na cura. `CLAUDE.md:166-178`

**B1 — K4: identidade da falha devolvida pelo juiz.**

- Efeito do mutante: a falha da corrente pode aparecer no resumo atribuída à anterior, inclusive duplicando a identificação de um alvo. O carimbo individual permanece correto. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:283-286,380-394`
- Produtor real: `medir` pode devolver contador ausente; `resultado_de` então devolve `FALHOU_R`. `app/folha/porta_export.py:691-699,1243-1251`
- RED faltante: mesma empresa, anterior válida em 11/2026 e corrente com `cartao_x_txt=None` em 12/2026. Pelo `call_command(CMD, rollout=True)`, exigir FALHA somente na corrente, anterior preservada, rc 2 e resumo nomeando exclusivamente `empN 12/2026`. O R8 atual testa exceção lançada e o teste preexistente de contador ausente usa competência explícita. `app/folha/tests/test_porta_sem_beco.py:375-400`, `app/folha/tests/test_porta_sem_beco_item2.py:180-186`
- **Bloqueia D3/R8.** A lacuna permite certificar uma atribuição errada no diagnóstico da rodada. `CLAUDE.md:166-178`

**B2 — K9: soma do universo por competência.**

- Efeito do mutante: duas empresas medidas na mesma competência, com universos 7 e 5, publicariam 5 em vez de 12. O veredito continuaria calculado pelas divergências. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:296-305,346-348,376`
- Produtor real: cada empresa devolve seu universo contado em `medir`. `app/folha/porta_export.py:532-544,717`
- RED faltante: duas empresas na mesma competência pelo comando de rollout, com universos distintos, exigir sua soma; conservar uma segunda competência com total próprio. O teste atual de universo usa uma empresa por competência. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:279-313`
- **Bloqueia D4.** A prova faltante permite perda silenciosa de parte do universo publicado. `CLAUDE.md:166-178` [nao verificado]

Conforme x_5, controle OK, RED com 11 falhas, sete mutantes mortos, dois vivos e ruff verde. A única falha da inteira foi atribuída ao vocabulário da base, corrigido posteriormente na main. O selo correspondente existe em `app/pautas/tests/test_contract_vocabulario.py:27-43`. A execução e a correção dos hashes informados não foram verificadas independentemente. A sessão precisa certificar a árvore final. `CLAUDE.md:175-178`

### 6. Corredor da manhã — portão da sessão

O selo é o último elo declarado da corrente do cartório. Não tem sucessor encadeado. `app/config/crons.py:1923-1936`

Com a grade e as durações da cópia, aplicando os cinco minutos de folga inicial do orçamento, o trecho final fica assim:

| Elo | Duração orçada | Fim projetado |
|---|---:|---:|
| `vigiar_fio_morto` | 375 s | 08:38:33 |
| `vigiar_carimbo_sem_registro` | 72 s | 08:39:45 |
| `vigiar_ausencia_x_veredito` | 30 s | 08:40:15 |
| `vigia_pareador_celula` | 30 s | 08:40:45 |
| `lavrar_cxr_do_motor` | 1.053 s | 08:58:18 |
| `selo_leitores_no_mesmo_numero` | 934 s | 09:13:52 |
| Selo com acréscimo de 21 min | 2.194 s | 09:34:52 |

Projeção derivada de `app/config/crons.py:671,1805,1861,1899-1935`, `app/config/crons_duracao.json:38,66,87,113-123` e `app/config/orcamento_cron.py:32-50`. O prazo do encadeador limita a espera pelo carimbo do gatilho. `bin/encadeado.sh:88-101`

Antes do pouso, a sessão deve medir: [nao verificado]

- Duração real de cada alvo e da rodada completa, atualizando o orçamento pelo medidor existente. `bin/crons_duracao.py:100-122`
- Fim efetivo do `vigiar_fio_morto`, cujo orçamento deixa 87 segundos até o placar das 08:40. Confirmar o carimbo de frota do dia e a leitura dos dois contadores pelo placar. `app/config/crons.py:801-803`, `app/core/management/commands/pipeline_placar.py:87-110,148-149`
- Impacto sobre os demais trabalhos da manhã, incluindo os alertas a partir de 08:41. `app/config/crons.py:657,801-803`
- Na sombra, estado da porta anterior por empresa elegível, duração do clique antes e depois, registro no RELATO e retorno ao chat se superar 20 segundos. Exigências do x_4, realização [nao verificado].

O acréscimo efetivo de duração e a prontidão matinal em produção estão [nao verificado]. O pouso aguarda esses portões e o cb1, conforme x_4. [nao verificado]

### 7. CASO-DE-ORIGEM

`CASO-DE-ORIGEM: DP da empresa 2, 22/12/2026, competência anterior sem TXT vigente -> porta medida naquela manhã, clique encontra o carimbo do dia; 9,6 min antes, tempo depois a medir, acima de 20 s volta ao chat.`

O mês e ano exatos do caso e o resultado posterior estão [nao verificado]. A linha decorre do objetivo de x_4 e do contrato de `CLAUDE.md:46-49`.

**Limite da conferência:** a cópia não disponibilizou metadados Git para confirmar o diff independentemente. Houve também uma janela de leitura acima do teto solicitado em `app/ponto/services/he_pendente_lavrado.py:1`, sem justificativa prévia. Nenhum arquivo foi alterado.

## 22/12 04:57 · sessao 9a67c1e5431a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor p2 na vaga da FABRICA, como continuacao da volta autorizada | onde: app/docs/RELATO.md:997

## 1. Bloqueio da conferência de ontem

**Superado.** O cb1 pousou às 03:26, merge `241107949`, com 143 selos verdes na primeira rodada, carga inicial 2,32 e duração de 2.900 s. Os três opus finais aprovaram, com zero bloqueios. `app/docs/RELATO.md:1049-1050`

As colisões de ordem foram resolvidas assim:

- O PODE-EMITIR da comp 11 ocorreu às 23:43. A prioridade absoluta do cb1 foi cumprida. `app/docs/RELATO.md:8,1049`
- O corte `TEMPO-NAO-PARA-O-CB1-V2-2212-0205` autorizou, exclusivamente para a host_cb1c, relances por tempo até três quedas do mesmo selo com VM vazia. Vedou abrir o tempo 3 na segunda queda. `app/docs/CORTES.md:996-1003`
- O tempo 3 abriu pelo pouso. Agora FABRICA e PRODUTO têm uma vaga cada, com prioridade da FABRICA na VM. `app/docs/BACKLOG.md:9-10`
- O PAREI da ESMERIL decorrente do FOCO está expressamente respondido. `app/docs/RELATO.md:90`

O fecho da SELOS-LENTOS, com todos os selos em até 200 s, continua pendente de medição individual. `app/docs/PROMPTS.md:4193`, `x_5_proximos.txt:7-9`

## 2. Legalidade do brief p2

**D1 a D4 cabem no aval 0845 e na letra b do tempo 2.** A p1b terminou por infra, rc 71, antes do veredito de código. A correção do defeito demonstrado no leitor cabe na continuação da volta autorizada, pela regra de curar o bug encontrado no caminho. `app/docs/RELATO.md:997`, `app/docs/PROMPTS.md:4161,4193`, `CLAUDE.md:24-25`

A denominação p2 deve representar essa continuação. Uma ampliação efetiva do apetite de uma volta exigiria decisão de Ronald. `CLAUDE.md:31-32,277-280`, `app/docs/PROMPTS.md:4161`

### D2 — Equivalência da árvore

**A D2 respeita a lei existente.**

- O 0845 exige igualdade byte a byte do fecho de entrada com a main certificada. A D2 conserva essa condição. `app/docs/PROMPTS.md:4161`
- A casa já compara a árvore aprovada com a árvore efetivamente pousada fora de `app/docs/`, mediante `git diff-tree`. Erro de Git significa informação indisponível. `bin/disjuntor.py:1526-1538,2577`
- Os recibos raspados mostram exatamente essa situação no cb1, com árvores diferentes e sete caminhos divergentes, todos em `app/docs/`. `x_7_recibos_reais.txt:46-56`

A D2 deve aplicar a fronteira precisa `app/docs/`, conservar a comparação de caminhos, blobs, tipos e modos, e recusar prova em caso de erro ou dúvida. A ancestralidade na main e a igualdade das 17 entradas continuam obrigatórias. `bin/tests/test_censo_antes_da_vaga.sh:167-215,254-323` — cópia p1.

**Perguntas de lei para a D2: zero.** A decisão de encaixe técnico cabe ao Code pela lei existente. Qualquer ampliação da fronteira da certificação requer corte de Ronald. `CLAUDE.md:197-207,214-215`

## 3. Regra do teto agora

A volta_p1b caiu aos 420 s, executando os 168 mutantes, com carga chegando a 10,7. `app/docs/RELATO.md:997`

Pela regra geral vigente:

- Registrar selo, teto, carga e processos concorrentes, e repetir **uma vez** com VM exclusiva da largada ao rc, carga inicial inferior a 5. Os responsáveis pela subida da carga da p1b ficam [nao verificado]. `app/docs/PROMPTS.md:4193`
- Se persistir a queda com a VM vazia, `PAREI !` somente da ESMERIL, com os números. `app/docs/PROMPTS.md:4193`
- É proibido aumentar o teto, retirar selo, dispensar mutantes sem prova válida ou transformar timeout em verde. `app/docs/PROMPTS.md:4161`, `bin/suite_impacto_host.sh:19-60`

A autorização excepcional de três quedas terminou com o cb1. `app/docs/CORTES.md:996-1003`

## 4. Conferência do brief x_6

Conferi também a cópia `/home/ronald/wt-codex-esmeril-da-fabrica-084849`. HEAD corresponde ao `02c97484dbbf10c37c7e3a90dc8686b2e68d69e1` e o status está limpo, conforme a base declarada no brief. `x_6_brief_p2.md:4-5`, `app/docs/RELATO.md:1553`

As referências ao porteiro abaixo são da **cópia p1**, onde ele já existe.

| Referência | Conferência |
|---|---|
| `bin/tests/test_censo_antes_da_vaga.sh:216-221` | Confere. `rc_verde` aceita exclusivamente `0` após `strip()`. |
| `bin/tests/test_censo_antes_da_vaga.sh:237-251` | Confere. Exige linha integral, contagem dos selos e árvore inteira igual. |
| `bin/tests/test_censo_antes_da_vaga.sh:254-309` | Confere. Compara também a árvore do `CERTIFICA` integralmente. |
| `bin/rc_sem_colher.py:314-315` | Confere. Aceita o primeiro token `rc=0` ou `0`. |
| `bin/suite_impacto_host.sh:66` | Corrigir referência. A emissão está na linha **67** da cópia viva e nas linhas **80-81** da p1. |
| `bin/pista_certifica.sh:114` | Confere. Emite o `CERTIFICA` no formato apresentado em x_7. |
| `app/docs/PROMPTS.md:4193` | Confere. Registra o V2, com a regra do teto geral. |
| `app/docs/LEIS.md:60,146` | L-002 e L-123 conferem. |

### D3 — Recibos reais

| Elemento | Resultado |
|---|---|
| `r.rc` | Diverge. Os três recibos reais começam por `rc=0`, recusados pelo leitor atual. P1 `:216-221`. |
| Sufixo do log | Confere para `volta.out` e `suite.log`. `certifica.txt` fica fora, mas o certificado também consta de `suite.log`. P1 `:223-234`, x_7. | [nao verificado]
| `SELOS HOST: 143 verde(s)` | Formato conforme. P1 `:240-251`. | [nao verificado]
| `CERTIFICA` | Formato conforme. Diverge a comparação da árvore. P1 `:302-305`. |
| RELATO | **Diverge adicionalmente.** A linha real identifica o pouso e o merge, mas `deploy ok` consta do `r.rc`, enquanto o porteiro exige essa expressão no RELATO. P1 `:269-276`, `app/docs/RELATO.md:1049`, x_7. |

A D3 deve vincular o `deploy ok` do recibo verde de pouso ao mesmo commit identificado no RELATO. Também deve corrigir a remissão a x_5 para x_7. `bin/tests/test_censo_antes_da_vaga.sh:269-296` — cópia p1.

### RED, mutantes e entrega

- Reaproveitar a fixture Git existente, hoje construída com `r.rc` igual a `0` e árvores idênticas. P1 `:448-489`
- Os quatro mutantes novos devem morrer pelas testemunhas correspondentes. Preservar os 15 mutantes do porteiro e os 168 históricos. `app/docs/RELATO.md:1553`, P1 `:563-625`
- `SO_CASOS=casos_porteiro` é a entrada isolada existente e termina com rc 3. Ela permite medir o porteiro, sem certificar o selo inteiro. P1 `:703-705`
- O padrão pode ser `Architecture Conformance Test`, conforme `app/docs/GLOSSARIO.md:15`. Aplicar mão única, opus final completo e APROVA-DIFF. `CLAUDE.md:344-354`

**Limite essencial:** o primeiro pouso da própria PROVA-POR-ENTRADA ainda necessita da execução integral dos 168 mutantes. O cb1 real não contém o porteiro da p1. A fixture do brief representa um pouso futuro com recibos equivalentes aos do cb1. `app/docs/RELATO.md:1577`, P1 `:260-265,311-323`

O enquadramento para construir p2 está verde. A capacidade do selo integral de terminar em 420 s com VM vazia permanece [nao verificado]. [nao verificado]

Nenhum arquivo foi alterado e nenhum teste foi executado. [nao verificado]

## 22/12 04:52 · sessao 8ad444343235 · RESOLVER-F1 · leitura · origem=Code

RESUMO: vermelho | proximo: encerrar: candidata sem pouso no teto declarado, medir alcance da colisão e registrar a saída | onde: app/ponto/services/veredito_celula.py:499-507

## 1. Apetite

O aval estabelece três **voltas de verificador** para a fatia 2/2. (`app/docs/PROMPTS.md:4169`, `app/docs/BACKLOG.md:2577`)

| Etapa | Consumo do teto |
|---|---|
| Fatia 1/2, pousada em 05/12 | Pertence ao contrato anterior. `app/docs/BACKLOG.md:2577` |
| `volta_f2`, rc 71 | Zero. O verificador sequer abriu. `app/docs/RELATO.md:1584-1590` |
| `volta_f2b` / `verif_f2` | Há registro de rc 3, com leitura pendente. Consumo efetivo [nao verificado]. `app/docs/RELATO.md:1612` |
| `verif_f3` | Um verificador com laudo fornecido em x_1. |

**O teto está gasto segundo a declaração expressa de x_1, seção 7.** A comprovação individual das três voltas permanece [nao verificado]. A lei exclui do consumo a volta intermediária que falha antes do verificador. (`CLAUDE.md:150-153`)

É esse teto declarado que adoto para decidir a saída. Se a conferência dos recibos demonstrar saldo, a cura pode ocupar uma volta restante, pelo mesmo contrato. (`CLAUDE.md:231-233,277-281`)

## 2. Natureza do bloqueio

**Defeito anterior, exposto pela cura**, conforme a comparação com a main fornecida na pergunta. A antiguidade foi informada pela sessão e permanece [nao verificado] independentemente.

A cadeia na candidata está demonstrada pela leitura:

- O ensaio exclui retratadas. (`app/ponto/services/veredito_celula.py:396`, `app/ponto/turnos.py:2997-3029`)
- O escritor pode devolver uma retratada pela identidade exata de colaborador e instante. Esse retorno tem inclusive teste de contrato. (`app/ponto/registro_batida.py:195-201`, `app/ponto/tests/test_bater_mesma_chave_idempotente.py:51-58`)
- O Resolver aceita esse retorno como materialização e prossegue para fechar o fio e lavrar. (`app/ponto/services/veredito_celula.py:499-507,533-537,235-236`)

**Classificação pelo PRINCIPIO:** dúvida concreta que bloqueia. A reprodução integral pelo POST ou a ocorrência em dado real permanece [nao verificado]. Com o RED reproduzido, passa a ser bug provado no caminho da fatia, sujeito à LEI-AKITA 6, ainda que anterior. (`CLAUDE.md:22-23,166-171`)

A cura amplia a classe de candidatos capazes de alcançar esse escritor. A interseção efetiva com retratadas nas competências 11 e 12 está [nao verificado].

**CASO-DE-ORIGEM:** col502, comp 12, 09/12 → pausa 14:00–15:00; 13/12 → volta 14:01. Os testes representam os dois casos. A conferência na sombra e pela tela continua [nao verificado]. (`app/ponto/tests/test_veredito_view.py:379-389`, `CLAUDE.md:46-49`)

## 3. Saída pela lei

| Opção | Decisão |
|---|---|
| **(a) Corrigir o laço** | Exige nova verificação do comportamento transacional. É uma cura adicional que consome volta de verificador. `CLAUDE.md:175-179,277-281` |
| **(b) Pousar com o bloqueio em lista** | Vedado enquanto subsistir a dúvida de gravação silenciosa. `CLAUDE.md:166-174` |
| **(c) Encerrar sem pousar a candidata** | Cabe no teto declarado. Registrar a lista e a saída existente ao admin, precedidas da medida de alcance. `CLAUDE.md:250-253,270-282` |

Uma redução que retirasse a materialização das pontas faltantes perderia os dois casos obrigatórios do aval. (`app/docs/BACKLOG.md:2577`, `app/ponto/tests/test_veredito_view.py:379-389`)

**DECIDIDO PELA LEI — PRINCIPIO + ENTRADA-DE-OBRA (5): encerrar a candidata sem pouso, considerado o teto declarado | contestavel.** (`CLAUDE.md:166-174,277-282`) [nao verificado]

A correção futura, caso dependa da mesma entrada do juiz em unificação, pertence à dona DIA-DA-BATIDA-JUIZ-UNICO, conforme a pergunta (4). (`CLAUDE.md:273-276`, `app/docs/BACKLOG.md:1936`)

A quantidade de pessoas, dias e minutos deixados de fora pela colisão específica está [nao verificado]. Os 373 dias e 123 colaboradores são o alcance declarado da cura original. (`app/docs/BACKLOG.md:2577`)

## 4. Censo das outras portas

**Seis outros sítios com guarda explícita de `None`**, todos capazes de receber a retratada pela classe de retorno de mesma chave. (`app/ponto/registro_batida.py:186-201`)

| Porta | Chamada e guarda | Classe |
|---|---|---|
| API de batida | `app/api/views.py:659-674` | Reenvio de toque com chave retratada |
| API core | `app/api/views_core.py:648-663` | Idem |
| Batida web | `app/ponto/services/triagem_batida.py:715-728` | Toque de chão |
| Aprovar justificativa em lote | `app/ponto/views.py:1807-1824` | Saída informada na chave retratada |
| Aprovar justificativa individual | `app/ponto/services/justificativa.py:379-394` | Saída informada na chave retratada |
| Materializar saída retroativa pelo DP | `app/ponto/services/justificativa.py:708-723` | Saída declarada na chave retratada |

As três portas de chão possuem contrato deliberado de reaproveitamento da identidade, inclusive devolvendo sucesso de registro anterior. (`app/ponto/services/resposta_batida.py:7-29`, `app/ponto/tests/test_bater_mesma_chave_idempotente.py:51-58`)

**Demais chamadas relevantes encontradas no censo:**

| Sítio | Tratamento |
|---|---|
| `app/chamados/services/acoes_chamado.py:44-52` | Aprovar exceção. Testa conflito. Pode receber retratada. |
| `app/chamados/services/materializacao.py:1809-1828` | Materializar âncora. Testa conflito. Pode receber retratada. |
| `app/chamados/services/regularizacao_ext.py:64-79` | Consulta previamente a chave exata e pula a existente. Colisão concorrente [nao verificado]. |
| `app/chamados/services/materializacao.py:1685-1739` | Materializar resposta de hora. Possui recusa explícita por `retratada_em`. |
| `app/ponto/management/commands/medir_p95_juiz_unico.py:92-95` | Instrumento de medição, exige criação efetiva. |

A ocorrência real de cada classe permanece [nao verificado]. O censo fundamenta o alcance técnico, mantendo o aval restrito ao Resolver.

## 5. Sonda para a sombra

O planejamento completo está dentro de `veredito_celula`, com `_novas`, seleção do vencedor e escritores na mesma função. A chamada isolada de `grade_dia` fornece o julgamento, sem fornecer o plano vencedor completo. (`app/ponto/services/veredito_celula.py:398-499`)

Portanto, cabe o **limite superior** solicitado, usando os marcos absolutos da autoridade existente. Há uma ressalva matemática: a ponta deslocada pode conservar segundos e também ser calculada por subtração da duração. Para cobrir essa classe inteira, a sonda publica adicionalmente um limite superior conservador que inclui os instantes das apuráveis deslocados pela duração, sem escolher ocupantes. (`app/ponto/services/veredito_celula.py:23-72,448-456`)

Texto para `bin/sonda_leitura.sh --sombra <arquivo.py>`. Execução e resultados [nao verificado].

```python
from collections import defaultdict
from datetime import datetime, time, timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from ponto.janelas import janela_fechamento
from ponto.models import Batida
from ponto.services.veredito_celula import _marcos_do_dia, _abs_marcos
from ponto.turnos import batidas_apuraveis

UM_DIA = timedelta(days=1)


def meia_noite(dia):
    return timezone.make_aware(datetime.combine(dia, time.min))


with schema_context('juliani'):
    for mes in (11, 12):
        minuto_cheio = set()
        limite_superior = set()

        colabs = Colaborador.objects.filter(
            batidas__retratada_em__isnull=False,
        ).select_related('empresa').distinct()

        for colab in colabs.iterator():
            ini, fim = janela_fechamento(mes, 2026, colab.empresa)

            retratadas = Batida.objects.filter(
                colaborador=colab,
                retratada_em__isnull=False,
                timestamp__gte=meia_noite(ini),
                timestamp__lt=meia_noite(fim + 2 * UM_DIA),
            )

            por_dia = defaultdict(list)
            for b in retratadas:
                civil = timezone.localdate(b.timestamp)
                for dia in (civil - UM_DIA, civil):
                    if ini <= dia <= fim:
                        por_dia[dia].append(b)

            for dia, candidatas in sorted(por_dia.items()):
                cel, marcos, pausas = _marcos_do_dia(colab, dia)
                if not marcos or not marcos[0] or not pausas:
                    continue

                cadeia = _abs_marcos(dia, marcos, pausas=pausas)
                cadastrados = {ts for _, ts in cadeia}
                alvos_minuto = set(cadastrados)
                alvos_amplos = set(cadastrados)

                if len(cadeia) == 4:
                    duracao = cadeia[2][1] - cadeia[1][1]
                    alvos_minuto.update(ts + duracao for ts in cadastrados)
                    alvos_amplos.update(alvos_minuto)

                    j0 = meia_noite(dia)
                    j1 = j0 + 2 * UM_DIA
                    reais = batidas_apuraveis(colab, j0).filter(
                        timestamp__lt=j1
                    )
                    for real in reais:
                        alvos_amplos.update((
                            real.timestamp - duracao,
                            real.timestamp + duracao,
                        ))

                ids_minuto = []
                ids_amplos = []

                for b in candidatas:
                    local = timezone.localtime(b.timestamp)
                    if (local.second == local.microsecond == 0
                            and b.timestamp in alvos_minuto):
                        ids_minuto.append(b.pk)

                    if b.timestamp in alvos_amplos:
                        ids_amplos.append(b.pk)

                chave = (colab.pk, dia)
                if ids_minuto:
                    minuto_cheio.add(chave)
                    print('MINUTO_CHEIO', mes, colab.pk,
                          dia.isoformat(), sorted(ids_minuto))

                if ids_amplos:
                    limite_superior.add(chave)
                    print('LIMITE_SUPERIOR', mes, colab.pk,
                          dia.isoformat(), sorted(ids_amplos))

        for rotulo, pares in (
            ('MINUTO_CHEIO', minuto_cheio),
            ('LIMITE_SUPERIOR', limite_superior),
        ):
            print(rotulo, 'comp', mes,
                  'dias', len(pares),
                  'colabs', len({cid for cid, _ in pares}))

print('FIM_OK')
```

A janela de competência vem de `janela_fechamento`. O censo inclui possíveis colisões em dias ainda não comprovados como resolvíveis, razão pela qual o segundo contador é um limite superior. (`app/ponto/janelas.py:66-69`, `app/ponto/services/veredito_celula.py:442-474`)

| Medida | Comp 11 | Comp 12 |
|---|---|---|
| Colisões em candidatos vencedores | [nao verificado] | [nao verificado] |
| Limite superior | [nao verificado] | [nao verificado] |
| Minutos afetados | [nao verificado] | [nao verificado] |

## 6. RED pela porta e RED do M7

O primeiro RED exige erro no POST real e igualdade integral do estado anterior. O segundo caso, com retratada às 15:00, comprova adicionalmente a reversão da primeira ponta eventualmente gravada. A guarda atual `erros and not acoes` é insuficiente para essa atomicidade. (`app/ponto/services/veredito_celula.py:488-507,520-537`)

Devem permanecer iguais:

- Batidas, incluindo identidade, tipo, instante, aprovação e retratação.
- Célula, veredito e ata.
- Turnos materializados e fechamento mensal.
- Chamados, disputas, perguntas, decisões, ocorrências e eventos da célula.
- Trilha de veredito lavrado.

O registro próprio da **recusa** continua devido pelo envelope HTTP. (`app/core/respostas.py:148-166`, `app/core/recusa_critica.py:70-88`)

Diff proposto sobre a fixture existente em `app/ponto/tests/test_veredito_view.py:300-328,379-382,424`. Execução [nao verificado].

```diff
--- a/app/ponto/tests/test_veredito_view.py
+++ b/app/ponto/tests/test_veredito_view.py
@@ -424,2 +424,91 @@
+    def _conferir_recusa_retratada(self, hora, tipo):
+        from chamados.models import (
+            ChamadoColaborador, DecisaoPergunta, DisputaSupervisao,
+            FollowupChamado, PerguntaDisputa,
+        )
+        from core.models import LogAuditoria
+        from escala.models import EventoCelula
+        from ponto import registro_batida
+        from ponto.models import Batida, FechamentoMensal, TurnoMaterializado
+
+        dia = datetime.date(2026, 12, 9)
+        cel, _ = self._preparar(dia, [('06:00', 'E'), ('18:02', 'S')])
+        ts = timezone.make_aware(datetime.datetime.combine(
+            dia, datetime.time.fromisoformat(hora)))
+        Batida.objects.create(colaborador=self.colab, timestamp=ts,
+            tipo=tipo, origem='app', retratada_em=timezone.now())
+        ChamadoColaborador.objects.create(
+            colaborador=self.colab, celula=cel, titulo='Conferir pausa',
+            status_local='aberto', contexto_json={'data_turno': dia.isoformat()})
+        consultas = [
+            Batida.objects.filter(colaborador=self.colab),
+            CelulaDia.objects.filter(colaborador=self.colab),
+            TurnoMaterializado.objects.filter(colaborador=self.colab),
+            FechamentoMensal.objects.filter(colaborador=self.colab),
+            ChamadoColaborador.objects.filter(colaborador=self.colab),
+            DisputaSupervisao.objects.filter(colaborador=self.colab),
+            PerguntaDisputa.objects.filter(colaborador=self.colab),
+            DecisaoPergunta.objects.filter(pergunta__colaborador=self.colab),
+            FollowupChamado.objects.filter(chamado__colaborador=self.colab),
+            EventoCelula.objects.filter(colaborador_id=self.colab.pk),
+            LogAuditoria.objects.filter(acao='veredito_celula',
+                modelo='CelulaDia', objeto_id=cel.pk),
+        ]
+
+        def foto():
+            return [list(q.order_by('pk').values()) for q in consultas]
+
+        antes = foto()
+        with mock.patch.object(registro_batida, 'registrar_batida',
+                               wraps=registro_batida.registrar_batida) as registrar:
+            toast = self._post(dia)
+        alvos = [c.args[1] for c in registrar.call_args_list]
+        self.assertIn(ts, alvos)
+        if hora == '15:00':
+            self.assertLess(alvos.index(ts - datetime.timedelta(hours=1)),
+                            alvos.index(ts))
+        self.assertEqual(toast['tipo'], 'erro', toast)
+        self.assertIn('retratada', toast['msg'].lower())
+        self.assertEqual(foto(), antes)
+
+    def test_RED_resolver_recusa_retratada_14h(self):
+        self._conferir_recusa_retratada('14:00', 'S')
+
+    def test_RED_resolver_desfaz_primeira_ponta_se_segunda_retratada(self):
+        self._conferir_recusa_retratada('15:00', 'E')
+
+    def test_RED_grade_filtra_retratada_das_duas_passagens(self):
+        from types import SimpleNamespace
+        from ponto import turnos
+        from ponto.models import Batida
+        from ponto.services.simular_dia import dia_perfeito, grade_dia
+
+        dia = datetime.date(2026, 12, 9)
+        _, reais = self._preparar(dia, [('06:00', 'E'), ('18:02', 'S')])
+        j0 = timezone.make_aware(datetime.datetime.combine(dia, datetime.time.min))
+        j1 = j0 + datetime.timedelta(days=2)
+        Batida.objects.create(colaborador=self.colab, tipo='E', origem='app',
+            retratada_em=timezone.now(), timestamp=j0 + datetime.timedelta(hours=12))
+        novas = [
+            SimpleNamespace(pk=pk, colaborador_id=self.colab.pk,
+                tipo=tipo, timestamp=j0 + datetime.timedelta(hours=h),
+                is_intervalo=True, origem='sim', aprovada_por_id=None,
+                criado_em=None, retratada_em=None)
+            for pk, h, tipo in ((-2, 14, 'S'), (-3, 15, 'E'))
+        ]
+        lote = self._batidas() + novas
+        with mock.patch.object(turnos, '_turnos_do_colab_puro',
+                               wraps=turnos._turnos_do_colab_puro) as julgar:
+            grade = grade_dia(self.colab, lote, dia, agora=timezone.now(),
+                              janela_ensaio=(j0, j1))
+        ensaios = [c.args[3] for c in julgar.call_args_list
+                   if any(b.origem == 'sim' for b in c.args[3])]
+        self.assertEqual(len(ensaios), 2)
+        esperados = set(reais) | {-2, -3}
+        for bs in ensaios:
+            self.assertEqual({b.pk for b in bs}, esperados)
+            self.assertEqual(len(bs), len(esperados))
+        self.assertTrue(dia_perfeito(*grade), grade)
+
     def test_resolver_recusa_orfa_sem_escrita(self):
         dia = datetime.date(2026, 12, 9)
```

O terceiro teste é a testemunha específica do M7. Entrega a retratada diretamente no lote ensaiado e observa as duas passagens do juiz real, atingindo o filtro de `app/escala/utils.py:1462` e as chamadas de `app/escala/utils.py:1622,2074`. A morte do mutante após acrescentar o teste permanece [nao verificado].

A presença de pergunta viva específica na fixture do POST também permanece [nao verificado]. O chamado aberto é criado explicitamente e a fotografia abrange as perguntas existentes.

## 7. Cura mínima

1. No laço `for nb in novas`, recusar `gravada is None` ou `gravada.retratada_em is not None`. (`app/ponto/services/veredito_celula.py:499-504`)
2. Com retorno retratado, marcar rollback do `atomic()` existente e devolver imediatamente `ok=False`, `acoes=[]` e motivo explícito. (`app/ponto/services/veredito_celula.py:371-374,520-522`)
3. A recusa deve preceder a recomposição, o fechamento do fio e a lavra. (`app/ponto/services/veredito_celula.py:507,533-537`)
4. Preservar o contrato de idempotência do escritor existente. (`app/ponto/registro_batida.py:195-201`)
5. `LEI-AKITA: origem=veredito_celula.py:499, testemunha=retorno de registrar_batida, RED=POST 09/12, quem-mais-le=item 4, juizes novos=0, padrao=escritor unico` (`CLAUDE.md:62-69`, `app/docs/GLOSSARIO.md:12`)

**Entrega somente leitura.** Sonda, REDs, medida de impacto e cura executada [nao verificado].

## 22/12 04:49 · sessao 369ad4048d37 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: repetir a volta p1 com VM exclusiva e teto de 420 s intacto | onde: app/docs/PROMPTS.md:4193

## 1. Quando a p1 dispensa os mutantes

Somente na volta intermediária, quando existe uma prova certificada na história da `main` e os 17 arquivos de entrada, incluindo o próprio selo, coincidem byte a byte. As oito famílias de origem e as oito de controle continuam rodando. (`bin/tests/test_censo_antes_da_vaga.sh:28-34,132-140,167-215,311-323`)

Qualquer diferença ou ausência de prova faz executar os 168 mutantes. Pre-opus e pouso sempre executam todos. (`bin/tests/test_censo_antes_da_vaga.sh:311-323,712-717,2819-2837`)

**A primeira volta da p1 precisa executar os 168 mutantes.** O porteiro exige que o blob do próprio selo já exista na história da `main`. O cb1 foi montado sem a PROVA-POR-ENTRADA. (`bin/tests/test_censo_antes_da_vaga.sh:254-265`, `app/docs/RELATO.md:1522`)

A prova tem três componentes.

| Quem publica | Recibo exigido |
|---|---|
| Selo e executor de host | `mutantes_executados=168 mutantes_por_prova=0 mutantes_mortos=168 sha=<SHA>` e `SELOS HOST: N verde(s)` | [nao verificado]
| Certificador da pista | `CERTIFICA sha=<SHA> ... rc=0 oom=0` |
| Sessão, na colheita do pouso | Registro de pouso verde com `deploy ok` e commit identificável no RELATO da `main` | [nao verificado]

Fontes: `bin/tests/test_censo_antes_da_vaga.sh:223-309,325-371`, `bin/suite_impacto_host.sh:66-81`, `bin/pista_certifica.sh:114`, `bin/colher_rc.py:128-169`.

O leitor procura os recibos em `logs/<OBRA>/{host*,inteira*,pouso*}`. A chave da prova é o commit pousado, ancestral da `main`, com a mesma árvore Git certificada pelo host e pela pista. O reaproveitamento depende da igualdade dos bytes das entradas. (`bin/tests/test_censo_antes_da_vaga.sh:199-323`)

**Lacuna adicional:** `rc_verde()` aceita exclusivamente o conteúdo `0`. O lançador real de x_6 grava `rc=0 <sha> ...`, formato que o juiz geral de colheita aceita. A p1 rejeitaria esse recibo. (`bin/tests/test_censo_antes_da_vaga.sh:216-221`, `bin/rc_sem_colher.py:314-315`, `x_6_host_cb1c.txt:36-38`)

## 2. Tempo integral

| Registro | Tempo observado |
|---|---:|
| p1b, amostras de presença do selo | 418 s até a última amostra (`x_4_amostras.txt:123` e seguintes) |
| p1b, corte efetivo | 420 s (`x_2_volta_p1b.log:5`) |
| p1b, volta até o encerramento | 674 s (`x_2_volta_p1b.log:47`) |
| cb1c, bateria completa de 143 selos | 2.900 s, carga inicial 2,32 (`app/docs/RELATO.md:995`) |
| Censo anterior na main | 323,5 s, 168 mutantes mortos (`app/docs/RELATO.md:1975`) |
| Censo anterior na candidata o10 | 362,8 s (`app/docs/RELATO.md:7834`) |
| Tentativa c420 | 601,84 s e 389,67 s, cargas 16 e 8,5 (`app/docs/RELATO.md:1479`) |

**A p1 inteira cabe em 420 s com a VM vazia?** [nao verificado]. O cb1c demonstra que a versão anterior passou dentro do teto. O construtor da p1 registrou dois estouros de 420 s. (`app/docs/RELATO.md:995,1498`)

## 3. Caminho aceito hoje

- **(a) Rodar integralmente fora da volta e reaproveitar a prova antes do pouso:** recusado pelo requisito de ancestralidade e certificação na `main`. (`bin/tests/test_censo_antes_da_vaga.sh:254-323`)
- **(b) Dispensar esse selo da bateria da volta:** recusado. O executor percorre os selos de host e mantém o teto de 420 s também nas ocasiões finais. (`bin/suite_impacto_host.sh:20-59`, `bin/volta_intermediaria.sh:72-81`)
- **(c) Repetir a volta com VM exclusiva:** caminho escrito e disponível. Carga de um minuto abaixo de 5, exclusividade da largada ao rc, uma repetição com VM vazia e, persistindo o teto, `PAREI !` com números. (`app/docs/PROMPTS.md:4193`)

O antigo aval que permitia prova integral separada, TETO-HOST-1212-0715, tinha prazo de 72 horas. A PROVA-POR-ENTRADA proíbe expressamente prova fora da main e retirada do selo. (`app/docs/CORTES.md:755`, `app/docs/PROMPTS.md:4161`)

## 4. PIRÂMIDE jp4

A jp4 anterior executou a bateria de host e caiu no selo da borda. (`app/docs/RELATO.md:1493`)

Para a cópia `8ab6a1f38`, a entrada na bateria depende do diff contra `d54524b946c2cc2f518de3ae792ca382bd900115` e dos arquivos ignorados nos escopos `bin/`, `.claude/`, `app/docs/` e `CLAUDE.md`. O diff específico dessa cópia está [nao verificado]. (`x_8_lancador.txt:3,12`, `bin/suite_impacto.py:199-217`)

Se entrar na bateria e alcançar o censo, estará sujeita ao mesmo teto de 420 s. Se terminar dentro dele, [nao verificado]. (`bin/suite_impacto_host.sh:20-59`)

## 5. Comandos na ordem

Comandos para a sessão executora. Nenhum foi executado nesta leitura.

**I — Conferir identidade e escopo.** (`x_8_lancador.txt:3,11-12`, `bin/suite_impacto.py:187-217`)

```bash
W=/home/ronald/wt-esmeril-juncao-p1
J=/home/ronald/wt-piramide-juncao-jp4
B=d54524b946c2cc2f518de3ae792ca382bd900115

git -C "$W" rev-parse HEAD
git -C "$W" status --porcelain
git -C "$J" rev-parse HEAD
git -C "$J" diff --name-status --find-renames "$B" HEAD
git -C "$J" ls-files --others --ignored --exclude-standard -- bin/ .claude/ app/docs/ CLAUDE.md
```

Conferir os hashes indicados no enunciado, p1 limpa e o gatilho de host da jp4.

**II — Medir o selo integral isoladamente, caso se queira conhecer sua duração real.** Essa execução produz uma medida diagnóstica. A certificação continua exigindo a bateria e o pouso. (`bin/tests/test_censo_antes_da_vaga.sh:688-717,325-371`)

```bash
cd "$W"
env -u SO_CASOS -u SO_BIN PYTHONDONTWRITEBYTECODE=1 \
  /usr/bin/time -f 'tempo_s=%e rc=%x' \
  bash bin/tests/test_censo_antes_da_vaga.sh
```

Conferir `rc=0`, `mutantes_executados=168`, `mutantes_mortos=168` e o SHA integral de p1.

**III — Relançar a volta oficial em uma etapa nova**, preservando o recibo da p1b. Usar a mesma porta e os mesmos tetos do lançador fornecido. (`x_8_lancador.txt:7-11`, `app/docs/PROMPTS.md:4193`)

```bash
cd /home/ronald/saas-hasner
. logs/ESMERIL-DA-FABRICA/vm_so_minha.sh
E=$PWD/logs/ESMERIL-DA-FABRICA/volta_p1c
```

Nome de etapa proposto, existência [nao verificado]. Com a VM reservada exclusivamente:

```bash
awk '{exit !($1<5)}' /proc/loadavg
pgrep -af 'bin/codex_pergunta\.sh|bin/sombra\.sh|bin/sonda_leitura\.sh'

na_vez "$E" timeout -k 60 14400 \
  bash "$W/bin/volta_intermediaria.sh" "$W" "$B" "$E/volta"
```

Conferir carga inferior a 5 inclusive após adquirir a vez, ausência dos processos concorrentes durante a bateria e `VOLTA_VERDE`, `rc=0` no log. (`x_6_host_cb1c.txt:13-22`, `bin/volta_intermediaria.sh:88-110`)

**IV — Com a volta verde**, seguir verificador, junção, inteira, opus final com APROVA-DIFF e pouso. Os comandos específicos desses lançadores estão [nao verificado]. A sequência está registrada em `app/docs/RELATO.md:1498`.

Antes de considerar a prova reutilizável, conferir também a compatibilidade do formato dos `r.rc` com o leitor da p1. (`bin/tests/test_censo_antes_da_vaga.sh:216-235`)

A cópia disponibilizada permitiu a leitura do código, mas não contém os metadados Git necessários para consultar os dois commits diretamente. [nao verificado] [nao verificado]

## 22/12 04:44 · sessao f49b7e397336 · RESOLVER-F1 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: conferir colisão da ponta sintética com batida retratada pela porta existente | onde: app/ponto/services/veredito_celula.py:499-504

**1. Cura na origem — verde.** [nao verificado]

- As duas passagens de `_parear` recebem `historico_ensaio`, pela alimentação existente até `_turnos_do_colab_puro`. Nenhum juiz ou escritor novo. (`app/escala/utils.py:1602-1607,1622,2074`, `app/ponto/turnos.py:1864-1883,3156-3159,3229`)
- O histórico apurável exterior a `[j0, j1)` é conservado. As marcas interiores são substituídas pelas ensaiadas, excluindo retratadas. (`app/escala/utils.py:1458-1468`, `app/ponto/turnos.py:3019-3029`)

**2. Ponta faltante — verde.** [nao verificado]

- Usa o ocupante casado pela grade e a duração cadastrada. Duas pontas ausentes usam os marcos cadastrados. A busca por proximidade foi eliminada. (`app/escala/utils.py:1877-1880`, `app/ponto/services/veredito_celula.py:428-460`)
- O `KeyError` apontado não tem produtor identificado. `_idx_por_data` cobre todas as linhas devolvidas, inclusive folgas e dias com seis marcos. Cada linha recebe `_ocupantes_ensaio`, mesmo vazio. (`app/escala/utils.py:1941-1986,2255-2261`)
- Órfã, tipo incompatível e candidato fora da janela impedem a escolha daquele candidato. Sem vencedor, a recusa antecede os escritores. (`app/ponto/services/simular_dia.py:12-24`, `app/ponto/services/veredito_celula.py:452-499`)
- A recusa específica por alvo fora da janela tem cobertura pela porta [nao verificado].

**3. Outros leitores — verde pela leitura.** [nao verificado]

Somente o Resolver fornece uma janela de ensaio efetiva. O automático fornece `None`, conservando a seleção anterior do builder e a alimentação do pareador. (`app/ponto/services/veredito_celula.py:399`, `app/ponto/services/flip_auto.py:312-314`, `app/escala/utils.py:1602-1607,2274-2282`)

Calendário, PDF, fechamento, espelho e mapa de divergências continuam pelo contrato anterior. (`app/colaboradores/services/calendario.py:447`, `app/relatorios/pdf_espelho.py:280`, `app/ponto/services/fechamento.py:600`, `app/ponto/services/espelho.py:512`, `app/ponto/management/commands/mapa_divergencia.py:104-105`)

A equivalência na sombra permanece [nao verificado], conforme o corte desta volta.

**4. REDs e regressões — verde no recorte apresentado.** [nao verificado]

| Mutante | Testemunha que o matou, segundo x_6 |
|---|---|
| M1 e M2 | Casos de origem e conferência do turno ensaiado (`app/ponto/tests/test_veredito_view.py:366-389`) |
| M3 | Volta às 14:01 e caso espelhado (`app/ponto/tests/test_veredito_view.py:384-397`) |
| M4 | Caso espelhado (`app/ponto/tests/test_veredito_view.py:391-397`) |
| M5 | `test_perfeito`, testemunha unitária da órfã (`app/ponto/tests/test_flip_auto.py:24-30`) |
| M6 | Recusa pela porta e testes de tipo (`app/ponto/tests/test_veredito_view.py:436`, `app/ponto/tests/test_veredito_celula.py:64`) |

Os positivos passam pelo POST real, conferem batidas gravadas, julgamento anterior à escrita e idempotência. (`app/ponto/tests/test_veredito_view.py:317-377`)

A f3 adapta os dublês ao contrato sem afrouxar asserções. (`app/ponto/tests/test_resolver_passa_na_frente.py:79-80,197,438,472`, `app/escala/tests/test_dia_batida_c1.py:129`, diff x_1)

O único vermelho da inteira, conforme x_9, é o selo de vocabulário. A atribuição à base e as inteiras posteriores verdes são informações do anexo, sem confirmação independente [nao verificado].

**5. BLOQUEIO 1 — possível materialização fictícia sobre batida retratada.**

Há uma dúvida concreta no caminho corrigido.

Considere a fixture de 09/12, acrescentando uma batida retratada exatamente às **14:00**, em vez das 12:00 utilizadas pelo teste existente. (`app/ponto/tests/test_veredito_view.py:379-382,410-412`)

- O ensaio exclui a retratada e pode aprovar uma nova saída sintética às 14:00. (`app/escala/utils.py:1462-1464`, `app/ponto/services/veredito_celula.py:444-474`)
- O escritor existente devolve a batida retratada quando encontra a mesma chave de colaborador e instante. (`app/ponto/registro_batida.py:195-201`)
- O Resolver verifica somente se o retorno é `None`, contabiliza a materialização e prossegue para lavrar o veredito. (`app/ponto/services/veredito_celula.py:499-507,533-537,235-236`)

A execução desse cenário pelo POST está [nao verificado]. **Bloqueia por dúvida concreta de gravação silenciosa na própria fatia**, conforme `CLAUDE.md:166-171`. A sessão deve conferir se o ato pode declarar resolvido um dia cuja pausa continua faltando.

As guardas de competência permanecem presentes. Escala, vínculo e motor estão fora dos arquivos modificados do diff. Impacto monetário efetivo [nao verificado]. (`app/ponto/services/veredito_celula.py:375-376,479-503`, `app/ponto/registro_batida.py:206-210`)

**6. FILA 1 — M7 sobrevivente.**

O RED existente já introduz uma retratada, mas ela é excluída na consulta inicial do Resolver. Os flips preservam os metadados e as sintéticas nascem com `retratada_em=None`. (`app/ponto/tests/test_veredito_view.py:410-422`, `app/ponto/services/veredito_celula.py:396,458-460`, `app/ponto/services/simular_dia.py:33-35`)

Falta uma prova do contrato de `grade_dia`, fornecendo diretamente um lote ensaiado com uma retratada e verificando sua ausência nas duas passagens do juiz. (`app/ponto/services/simular_dia.py:5-9`, `app/escala/utils.py:1462,1622,2074`)

Esse lote cru não tem produtor na porta de produção atualmente identificada. **M7 isoladamente vai à fila**, pelo critério expresso do PRINCIPIO para reprodução somente em memória. (`CLAUDE.md:169-173`)

**7. ENTRADA-DE-OBRA.**

- **(1)** Defeito de produção registrado no aval. Alcance declarado de 373 dias e 123 pessoas. (`app/docs/PROMPTS.md:4169`, `app/docs/BACKLOG.md:2577`)
- **(3)** Cabe na porta existente, Resolver dia → Trabalhou. (`app/ponto/views.py:3611-3625`)
- **(4)** Vira fatia da **DIA-DA-BATIDA-JUIZ-UNICO**, pois altera a alimentação do juiz de turnos que a dona ainda unifica. (`CLAUDE.md:273-276`, `app/docs/BACKLOG.md:1936`, `app/ponto/turnos.py:1864-1883`)
- **(5)** Teto escrito de três voltas, nesta terceira. Esgotado o teto, aplica-se redução ou encerramento pela saída existente, sujeito ao bloqueio acima. (`app/docs/BACKLOG.md:2577`, `CLAUDE.md:277-282`)

`CASO-DE-ORIGEM: col502, 09/12 e 13/12, comp 12 -> 09/12 materializa 14:00 S e 15:00 E; 13/12 materializa 14:01 E; reais preservadas e segundo ato idempotente.` (`app/ponto/tests/test_veredito_view.py:355-389`, `CLAUDE.md:46-47`)

Medida na sombra reservada à sessão posterior. Nenhum arquivo alterado.

## 22/12 04:19 · sessao 8f82df674484 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: conferir o carimbo de elegibilidade dos dois dias da comp 12 | onde: app/ponto/motor_calculo_v2.py:1153

**O portão do DIFF passou. A meta financeira ficou 15,86 minutos aquém da lista.** O dado permite explicar quatro exclusões por feriado. As outras oito dependem de fatos que os anexos não apresentam. `app/docs/CORTES.md:955-957`, `x_4_regua.txt:1-20`.

## 1. Os 12 dias que não caíram

| Comp. | Colaborador | Dia | Queda esperada (min) | Causa |
|---|---|---|---:|---|
| 12 | col87 | 13/12 | 5,54 | Domingo, sem HE. Guarda efetiva [nao verificado]. `app/ponto/motor_calculo_v2.py:1161-1201` |
| 12 | col865 | 21/11 | 10,30 | Borda de feriado. Guarda efetiva [nao verificado]. `app/ponto/motor_calculo_v2.py:1179` |
| 11 | col87 | 25/10 | 4,66 | Domingo, sem HE. Elegibilidade [nao verificado]. `app/ponto/motor_calculo_v2.py:1074-1078` |
| 11 | col87 | 27/10 | 58,33 | Trabalhado lavrado inferior ao da lista. Elegibilidade [nao verificado]. `app/ponto/motor_calculo_v2.py:1398` |
| 11 | col87 | 30/10 | 60,62 | Mesmo caso, com intrajornada indenizada. Guarda efetiva [nao verificado]. `app/ponto/motor_calculo_v2.py:3672-3692` |
| 11 | col87 | 31/10 | 63,85 | Mesmo caso. Guarda efetiva [nao verificado]. `app/ponto/motor_calculo_v2.py:3672-3692` |
| 11 | col87 | 15/11 | 4,74 | **Feriado.** HE 100% de feriado registrada. `app/ponto/motor_calculo_v2.py:1179-1180` |
| 11 | col327 | 15/11 | 50,40 | **Feriado.** Mesma exclusão. `app/ponto/motor_calculo_v2.py:1179-1180` |
| 11 | col522 | 02/11 | 14,93 | **Feriado.** Mesma exclusão. `app/ponto/motor_calculo_v2.py:1179-1180` |
| 11 | col865 | 22/10 | 15,91 | Trabalhado lavrado inferior ao da lista. Guarda efetiva [nao verificado]. `app/ponto/motor_calculo_v2.py:1398` |
| 11 | col865 | 19/11 | 14,76 | Borda de feriado. Guarda efetiva [nao verificado]. `app/ponto/motor_calculo_v2.py:1179` |
| 11 | col933 | 20/11 | 3,18 | **Feriado.** Mesma exclusão. `app/ponto/motor_calculo_v2.py:1179-1180` |

Dados da tabela em `x_5_dias_que_nao_cairam.txt:1-12` e `x_4_regua.txt:2-20`.

### O que o código prova

- **Feriados.** As quatro datas têm a rubrica específica de HE de feriado e constam do calendário nacional do código. O aval exclui expressamente esses dias. A primeira guarda efetivamente acionada durante a execução permanece [nao verificado]. `app/core/views_config.py:119-121`, `app/ponto/motor_calculo_v2.py:1041`, `app/docs/CORTES.md:955`.
- **Borda de feriado.** A guarda consulta o próprio dia da jornada. Estar na véspera ou no dia seguinte ao feriado é insuficiente para excluir a cura. `app/ponto/motor_calculo_v2.py:1035-1041`, `app/ponto/motor_calculo_v2.py:1179`.
- **Domingo.** O domingo pode ser dia previsto. A folga é julgada pelo vínculo e pela escala. Inclusive col522 em 13/12 teve redução de 13,68 minutos, conforme x_3. `app/ponto/motor_calculo_v2.py:1066-1078`, `app/ponto/motor_calculo_v2.py:2862-2870`.
- **Janela de HE.** O teto inclui `minutos_fora_janela` no trabalhado real. A existência de cauda também é compatível com a cura. `app/ponto/motor_calculo_v2.py:1158`, `app/ponto/motor_calculo_v2.py:1398-1400`.
- **Tolerância.** Atua na formação das pontas, antes do teto. Uma alteração de tolerância é desnecessária para reduzir uma pontualidade positiva mediante o novo teto. `app/ponto/motor_calculo_v2.py:2392-2396`, `app/ponto/motor_calculo_v2.py:1385-1413`.

### Hipóteses para os oito restantes

As guardas que ainda precisam ser verificadas são:

- Quantidade de períodos, FT, pausa efetivamente descontada e pré-assinalação. `app/ponto/motor_calculo_v2.py:1161-1169`.
- Divergência entre as pontas do turno do juiz e o período financeiro. `app/ponto/motor_calculo_v2.py:1170-1177`.
- DNA sem modo livre, célula ausente, geradora divergente ou pausa fixa naquele dia. `app/ponto/motor_calculo_v2.py:1181-1201`.
- Composição de fatias por vínculo, que apura cada fatia antes de concatenar seus períodos. `app/ponto/services/fechamento.py:413-440`.

A ocorrência individual de qualquer dessas hipóteses é [nao verificado].

O caminho O73 do calculador pode dispensar uma nova aplicação do teto, pois recebe as pontas financeiras já julgadas pelo motor. Contudo, a sonda x_8 lê o resultado do motor pelo fechamento e pelo `DiaPago`. Portanto, esse desvio do calculador não explica o DIFF apresentado. `app/ponto/calculador/regras.py:235-236`, `app/ponto/calculador/regras.py:289-305`, `app/ponto/services/dia_pago.py:197-210`.

### O que distingue os vizinhos

Os quatro vizinhos têm resultados compatíveis precisamente com a dedução da pausa cadastrada:

| Vizinho | Teto líquido (min) | 8069 após a cura (min) |
|---|---:|---:|
| col87 05/12 | 39,06 | 39,06 |
| col87 09/11 | 0,00 | 0,00 |
| col327 10/11 | 48,43 | 48,43 |
| col522 21/10 | 0,95 | 0,95 |

`x_2_lista.txt:3,34,38,92`, `x_5_dias_que_nao_cairam.txt:13-16`, `app/ponto/motor_calculo_v2.py:1398-1413`.

Os 12 dias compartilham a classificação BATIDA e o excesso calculado pela sonda antiga. Nenhuma guarda exclusiva comum aos 12 pode ser identificada pelos campos fornecidos. [nao verificado]

## 2. Quanto é devido nos dois dias da comp 12?

A regra do aval determina o teto líquido para pausa por duração, batida e descontada, desde que o dia seja elegível. `app/docs/CORTES.md:954-955`.

| Conta em minutos | col87 — 13/12 | col865 — 21/11 |
|---|---:|---:|
| Previsto informado pela lista | 500,00 | 480,00 |
| Pausa cadastrada | 70,00 | 60,00 |
| Trabalhado informado | 423,3327 | 419,3741 |
| Teto bruto | 76,67 | 60,63 |
| Teto líquido | **6,67** | **0,63** |
| 8069 atual | 12,21 | 10,93 |
| Redução condicionada à elegibilidade | **5,54** | **10,30** |

`x_2_lista.txt:93,96`, `x_5_dias_que_nao_cairam.txt:1-2`, `app/ponto/motor_calculo_v2.py:1398-1405`.

No col87, a indenização de 11,4577 minutos coincide ainda com `70 − 58,5423`, reforçando a hipótese de pausa batida reconhecida pelo motor. `x_2_lista.txt:93`, `x_5_dias_que_nao_cairam.txt:1`, `app/ponto/motor_calculo_v2.py:3672-3688`.

**Se os dois dias satisfazem o predicado do aval, o devido é o da lista.** Se incidem numa exclusão legítima, permanece o valor atual. A elegibilidade concreta dos dois dias é [nao verificado].

## 3. Cabe no mesmo teto?

Se houver uma recusa indevida dentro de `_pausa_duracao_para_teto`, o ajuste cabe no sítio autorizado. O calculador já recebe a duração decidida pelo motor e empresta o mesmo método de teto. `app/ponto/motor_calculo_v2.py:1380-1384`, `app/ponto/calculador/alimentacao.py:335-337`, `app/ponto/calculador/regras.py:116,297-302`.

Para decidir isso, falta a captura, por dia, de:

- `prev`, `pausa_duracao_teto_min`, `minutos_trabalhados`, `minutos_fora_janela` e pontas antes do rateio. `app/ponto/motor_calculo_v2.py:1375-1405`.
- Períodos normais, FT, turnos do juiz, `intra_descontada`, DNA, vínculo e janelas cadastradas. `app/ponto/motor_calculo_v2.py:1161-1201`.

A necessidade de corrigir outro trecho do motor é [nao verificado]. O aval limita o trabalho a uma volta. `app/docs/CORTES.md:961`.

**Frase para a lista do DP enquanto faltar essa confirmação:**

> Comp. 12 — col87, 13/12, e col865, 21/11. Mantidos respectivamente 12,21 e 10,93 minutos na 8069. A lista preliminar projetava 6,67 e 0,63 minutos. Diferença de 15,84 minutos pendente de comprovação da elegibilidade à cura autorizada. [nao verificado]

## 4. Os 27 fechamentos ausentes

A exclusão ocorre **antes do laço de colaboradores**. `recalcular_fechamento_mes` seleciona `universo_da_competencia` e o restringe aos IDs solicitados. `app/ponto/services/fechamento.py:749-753,854`.

O predicado exclui quem tem `situacao='desligado'` e:

- `data_demissao` anterior ao início da competência da própria empresa, ou
- `data_demissao` nula.

`app/ponto/services/fechamento.py:559-566`, `app/colaboradores/services/desligamento.py:39-48`, `app/ponto/janelas.py:66-69`.

A guarda de competência também pode excluir apurações, porém na cópia ela abrange somente setembro de 2026. As exceções são propagadas quando `propagar_falha=True`, como na sonda. `app/ponto/services/fechamento.py:39-53,792,1561-1569`.

**Consulta mínima**, para os IDs de x_6:

```python
Colaborador.objects.filter(pk__in=ids).values(
    'pk', 'situacao', 'data_demissao',
    'empresa_id', 'empresa__dia_inicio_competencia',
)
```

Comparar cada demissão com `janela_fechamento(mes, 2026, empresa)[0]`. A causa individual dos 27 pares é [nao verificado].

Esse predicado independe de qualquer campo alterado pela cura. `app/ponto/services/fechamento.py:563`, `app/ponto/motor_calculo_v2.py:1409-1413`.

## 5. Portão do aval e meta financeira

**Portão verde para os pares efetivamente comparados.** Na comp 12, os nove colaboradores que mudaram foram col87, col137, col255, col522, col865, col885, col933, col1058 e col1059. Só atraso e saída antecipada diminuíram, ambos compondo a 8069. `x_3_comparacao.txt:1-2`, `x_4_regua.txt:1`, `app/folha/export.py:416,465-466`.

| Medida | Minutos |
|---|---:|
| 8069 original nos 58 dias da lista | 2.266,96 |
| Redução esperada | 1.469,94 |
| Saldo esperado | 797,02 |
| Redução diária medida | 1.454,08 |
| **Saldo efetivo nos 58 dias** | **812,88** |
| Redução somada pelos campos mensais | 1.454,40 |

`x_2_lista.txt:59-116`, `x_3_comparacao.txt`, `x_4_regua.txt:1-10`.

O mensal arredonda cada rubrica a duas casas decimais de hora. A diferença entre a redução diária e mensal é de 0,32 minuto, compatível com esse arredondamento. `app/ponto/services/fechamento.py:1268-1269`.

**A meta de 797 minutos não foi atingida.** Mesmo a margem máxima de arredondamento dos nove campos mensais alterados, 5,40 minutos, é inferior à diferença de 15,86 minutos. `app/docs/CORTES.md:962`, `app/ponto/services/fechamento.py:1268-1269`.

Leitura exclusivamente da cópia e dos anexos. Sem alterações de arquivos.

## 22/12 04:14 · sessao a74bc91974c8 · O121 · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir: t11 fecha as portas avulsas e retira a migracao D22 e o calendario parcial | onde: app/ponto/services/fechamento.py:2068

## 1. Quanto afeta e caso de origem

| Medida | Evidência |
|---|---|
| 959 dias | Universo registrado no aval. `app/docs/PROMPTS.md:4179` |
| 239 colaboradores | Informados pelo laudo t9, x_1 §8. Medição pela função real [nao verificado]. |
| Colaboradores e dias por competência e causa | [nao verificado] |
| Minutos por competência | [nao verificado] |
| Quantos permanecem retidos depois da t10 | [nao verificado] |
| Estratificação com zero falsos positivos e negativos, conferida na competência anterior | [nao verificado] |

A dimensão informada justifica examinar a cura estrutural. Falta a medição necessária para aplicar conclusivamente o limite de dez colaboradores por competência. `app/docs/CORTES.md:757,927`

**CASO-DE-ORIGEM:** empresa 2, competência 11/2026, validar a hora e definir a folga das duas pessoas retidas, refazer seus gravados, incluí-las no segundo TXT e conservar o conteúdo e o hash do primeiro TXT e o gravado das demais pessoas. Há três reproduções construídas desse contrato. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:139,142,147,299-354`

**Melhorou em produção? [nao verificado].** Os três testes de origem não aparecem entre os vermelhos fornecidos em x_4. O resultado individual deles, os quatro testes pulados e a sonda de remedida estão [nao verificado]. [nao verificado]

O caso de origem continua sendo portão para a próxima volta e para o pouso. `app/docs/CORTES.md:768`

## 2. Teto

**Não encontrei teto escrito especificamente para GERAR-TXT-NAO-FECHA** nos registros indicados. `app/docs/BACKLOG.md:1413`, `app/docs/PROMPTS.md:4179`

O x_1 propõe onze voltas e menciona apetite de três verificações. A existência desse segundo limite no aval reproduzido está [nao verificado].

**Proponho onze voltas totais para esta fatia, contando as dez consumidas.** Uma última construção concentra a conservação dos fechados, a classe oferta/escrita e a certificação das portas avulsas. Se reprovar novamente, aplica-se o encerramento ou a redução ao que estiver integralmente certificado. `app/docs/CORTES.md:927`, `CLAUDE.md:162-172`

## 3. Decisão de escopo

**DECIDIDO PELA LEI L-002, L-123 e ENTRADA-COM-APETITE-V2 — reduzir | contestável.** `app/docs/LEIS.md:60,146`, `app/docs/CORTES.md:927`

O gatilho por classe procede. B1 da t8 e D39 da t9 apresentam a mesma divergência de autoridade entre oferta e confirmação. F3 da t8 e D38 da t9 apresentam a perda da informação sobre dias recusados. `app/chamados/services/tarefa_do_dia.py:613-623`, `app/ponto/views.py:1678`, `app/ponto/services/justificativa.py:380-384`, `app/ponto/services/declarar_dia.py:219-225,263-277`

### Fatia 1/3 — candidata ao pouso após t11 [nao verificado]

| Porta | Contrato a completar |
|---|---|
| Resolver horário avulso | Validar, corrigir, devolver e encerrar silêncio pela porta existente. `app/ponto/services/veredito_celula.py:290-335` |
| Duas escritas DP | Aprovar justificativa e materializar saída, com F6 por competência. `app/ponto/services/justificativa.py:380-384,754-760` |
| Trabalhou avulso e flip | D31 completa, incluindo oferta, juiz do turno, relavra e atomicidade. `app/ponto/services/veredito_celula.py:521-599`, `app/ponto/services/flip_batida.py:39-101` |
| Folga avulsa pelo chat | Dia declarado e rejulgamento dos extras permitidos, com recusas visíveis. `app/ponto/services/declarar_dia.py:195-225`, `app/escala/folgas.py:403-432` |
| Troca integralmente permitida de calendário | Oferta e confirmação com o mesmo alcance, sem efeitos sobre competências protegidas. `app/escala/folgas.py:102-172`, `app/colaboradores/services/vinculo.py:510-551` |
| Feriado vira trabalho | Oferta e escritor existentes alinhados. `app/colaboradores/services/calendario.py:840-845`, `app/ponto/views.py:3705-3713` |
| Revisão C13 | Lista e confirmação lendo os mesmos verbos. `app/ponto/services/par_relampago_na_lista.py:397-398,445-458` |
| Listas administrativas e gaveta da retenção | Publicar exclusivamente destinos efetivamente utilizáveis. `app/chamados/services/tarefa_do_dia.py:932-993,1053-1074` |

O Plano de Folgas é uma saída existente com aval próprio, inclusive para correção de cadastro em competência entregue. Seus selos distinguem holerite sem TXT e competência guardada. A autorização da O121 não se propaga para esse contrato. `app/docs/CORTES.md:737`, `app/escala/tests/test_folga_alcanca_o_dia.py:185,239,267`

### Fatia 2/3 — D22 integral

Retirar a migração inteira da D22:

- Central, incluindo validação, aceite de folga e aprovação individual de exceção. `app/chamados/services/acoes_disputa.py:27`, `app/chamados/services/validacao.py:516,759,815`, `app/chamados/services/acoes_chamado.py:46`
- Vínculo geral, regeneração passada, futura e pós-vínculo. `app/colaboradores/services/vinculo.py:358-373`
- Cobrança humana e seus efeitos no cartório. `app/chamados/services/cobrar_dia.py:41`, `app/ponto/services/cartorio.py:1427,1683`

A Central conserva sua autorização legada. A lista administrativa deve usar a ação avulsa existente no calendário quando esta estiver efetivamente disponível. Para os demais verbos, conserva-se a recusa ou indicação de indisponibilidade. `app/chamados/services/tarefa_do_dia.py:947-950,1053-1074`, `app/colaboradores/services/calendario.py:126-132`

O aceite de folga da Central já possui interseção registrada com a O199-DEVOLVE-O-BOTAO-DA-FOLGA. A execução dessa parte respeita a ordem e o contrato daquela obra. `app/docs/BACKLOG.md:2943`

### Fatia 3/3 — calendário parcial

Retirar a aplicação parcial quando o plano mistura dias permitidos e protegidos. A oferta e o POST precisam recusar conjuntamente essa modalidade antes de salvar o calendário global do vínculo. `app/escala/folgas.py:158-172`, `app/colaboradores/services/vinculo.py:510-516`

Essa redução deixa B3 como dívida explícita da modalidade parcial. Seu fechamento futuro exige conservação da foto fechada, aplicação da fase sobre a foto composta e proteção contra reconciliação posterior pelo cron. `app/escala/folgas.py:163-169,283-298`, `app/escala/management/commands/lavrar_foto_folgas.py:164-170`

**D33 e a proteção do escritor automático permanecem na t11.** Mesmo uma troca integralmente permitida pode atualmente invalidar mensais de outras competências pelo signal. `app/escala/signals.py:138-146`, `app/ponto/services/fechamento.py:2056-2068`

As fatias 2/3 e 3/3 ficam registradas como saldo estrutural. Sua abertura exige a própria medição, teto e conferência de dependências. `CLAUDE.md:168-172`, `app/docs/CORTES.md:867-872,927`

## 4. Censo da classe D38/D39

### Divergências que a t11 precisa fechar

| Oferta ou resposta | Escrita correspondente e divergência |
|---|---|
| Aprovar no painel DP, `app/ponto/views.py:1678` e `app/templates/ponto/partials/painel_justificativa.html:51-62` | A escrita consulta `conferir_f6=j.saida_informada is not None`. `app/ponto/services/justificativa.py:380-384` |
| GET de materializar saída, `app/ponto/views.py:3350` | Omite a F6 já determinável para o próprio turno. O POST consulta também o instante informado. `app/ponto/services/justificativa.py:754-760` |
| Flip no calendário, `app/templates/colaboradores/partials/_calendario_grade.html:141` | Oferta depende da permissão genérica. O escritor consulta fechos e F6 antes e depois da mudança de geometria. `app/ponto/services/flip_batida.py:47-58,84-89` |
| Flip na fila humana, `app/ponto/views.py:3560-3562`, `app/templates/ponto/flip_fila.html:17` | Segunda oferta do mesmo escritor, igualmente sem o impedimento conhecido. |
| Trabalhou no Resolver, `app/colaboradores/services/calendario.py:148-165`, `app/templates/ponto/partials/_veredito_dia.html:54` | A oferta verifica a tranca do acervo. O escritor verifica também os demais fechos e F6 das marcas envolvidas. `app/ponto/services/veredito_celula.py:521-527` |
| Declaração de folga pelo chat, `app/core/views_ia.py:801` | Os dias extras recusados ficam em `acoes`, que a frase omite. `app/ponto/services/declarar_dia.py:219-225,263-277` |
| Troca de calendário, `app/colaboradores/services/vinculo.py:530-541` | A chamada direta de regeneração não coleta `barrados`. A resposta reúne apenas plano e extras. |
| Extensão futura do calendário, `app/colaboradores/services/vinculo.py:549-551` | Sincronização filtra dias protegidos e devolve somente quantidade. `app/escala/folgas.py:819-846` |
| Destinos administrativos de VALIDAR/DECIDIR, `app/chamados/services/tarefa_do_dia.py:932-993` | Publicam a Central, cuja testemunha permanece legada. `app/chamados/services/fio.py:458-473,534-539` |
| Publicação direta e vigente da retenção, `app/folha/portas_retencao.py:304,344,392` | Todos esses caminhos precisam receber a mesma decisão de disponibilidade do destino, inclusive a serialização que chama `_ofertas_da_retencao` diretamente. |

Há ainda duas fronteiras de resposta e escrita na D31:

- O ramo de dia já perfeito pode prosseguir para o fechamento do fio sem passar pela composição consultada no plantio. Deve consultar os impedimentos do ato antes de qualquer escrita protegida. `app/ponto/services/veredito_celula.py:445,521,587`
- A relavra pode levantar `RuntimeError` por ausência de lavra. Os POSTs tratam retornos ordinários. A recusa precisa chegar ao envelope existente após o rollback. `app/ponto/services/fechamento.py:2278-2290`, `app/ponto/views.py:3495-3497,3621-3631`

### Consumidores conferidos

- Resolver horário, testemunha e plantio compartilham a composição F6. `app/colaboradores/services/calendario.py:126-132`, `app/chamados/services/validacao.py:823-825`, `app/chamados/services/materializacao.py:942-949,1043-1069,1710-1746`
- Feriado vira trabalho compartilha a oferta da própria grade e a composição. `app/ponto/views.py:3705-3713`, `app/ponto/portas/celula.py:767`
- Revisão C13 compartilha `verbos_do_sinal`. `app/ponto/services/par_relampago_na_lista.py:305-365,397-398,445-458`
- Plano de Folgas devolve as recusas pelos retornos individuais e coletivos. `app/escala/views_plano_folgas.py:172-176,245-254`

A tranca do acervo do Resolver já participa tanto da oferta quanto do POST. O selo de toque O44 sem TXT em `test_o121_gerar_txt_nao_fecha.py:474-487` exerce diretamente `validar_pergunta`, uma entrada distinta. Preservar os contratos das respectivas portas. `app/chamados/juizes.py:1092-1106`, `app/ponto/services/veredito_celula.py:266-271`

Exaustividade dinâmica dos chamadores e reprodução dos contraexemplos [nao verificado].

## 5. Vermelhos novos da t10

O controle fornecido registra 16 falhas e quatro erros. Os oito vermelhos adicionais pertencem aos selos abaixo. `x_4_vermelhos_t10.txt` (anexo).

### Origem comum

| Sítio | Cura pela autoridade existente |
|---|---|
| `app/ponto/services/flip_batida.py:76` | `app/ponto/turnos.py::dia_do_turno_da_batida`, linha 3070, inclusive para marca sem turno reclamante. |
| `app/ponto/services/flip_batida.py:90-93` | `app/ponto/turnos.py::julgar_evento_da_batida`, linha 3246, e `::dias_do_salvamento`, linha 3288, para todos os dias afetados. |
| `app/ponto/services/veredito_celula.py:529,538` | `app/ponto/turnos.py::dia_do_turno_da_celula`, linha 3099, e os dias julgados pelo evento da batida. A competência civil do instante passa por `app/ponto/services/fechamento.py::competencia_do_fato`, linha 1979. |

O instante civil continua necessário à F6 da outra competência na virada. A obtenção dos dias de turno e a deduplicação das competências devem respeitar essas autoridades. `app/ponto/services/fechamento.py:2038-2053`, `app/docs/LEIS.md:119`

| Vermelho | Classificação |
|---|---|
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | Registro `CLASSIFICAR`, remedir após a cura de produto. `app/core/tests/test_medida_turno_do_par.py:306,616` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | Produto. `app/core/tests/test_medida_turno_do_par.py:518` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | Produto. `app/core/tests/test_medida_turno_do_par.py:548` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | Produto. `app/core/tests/test_medida_turno_do_par.py:768` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | Produto. `app/core/tests/test_medida_turno_do_par.py:625` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | Produto. `app/core/tests/test_medida_turno_do_par.py:907` |
| `test_registro_por_sitio` | Produto nas derivações novas. Atualizar somente o registro residual J/P/E fundamentado. `app/ponto/tests/test_contract_no_batida_date.py:143-148,431-437` |
| `test_selo_turno_sem_derivacao_nova` | Produto. `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164` |

**Teto da catraca: 47 derivações.** Depois da cura, registrar os números e sítios efetivamente medidos no mesmo commit. `app/core/tests/test_medida_turno_do_par.py:131-132,191,249,480-486`

Número resultante [nao verificado].

## 6. Contrato t11

### D41 — Redução efetiva

Retirar D22 e aplicação parcial de calendário nos limites da seção 3, incluindo as respectivas ofertas. Conservar o caminho integralmente permitido, inclusive escolha do calendário padrão e extensão futura.

**RED:** GET do painel e POST de calendário misto, com opção explícita e padrão. Recusa datada, igualdade integral do vínculo, fotos, células e mensais. Repetir com tranca+TXT, holerite e guarda. Manter os positivos de calendário integral. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:147-167,169-250`

### D42 — D33 e proteção automática da foto

Corrigir `invalidar_previsto` no escritor existente, com o alcance efetivo do ato. Preservar os mensais protegidos e os mensais alheios ao ato. Manter a ordem empresa → colaborador → vínculo. `app/ponto/services/fechamento.py:2056-2068`, `app/colaboradores/services/vinculo.py:493-516`

Proteger a foto automática na origem, preservando a natureza aditiva do cron e as folgas manuais. `app/escala/folgas.py:247-298`, `app/escala/management/commands/lavrar_foto_folgas.py:91-125,164-170`

**RED:** fotografia integral antes/depois, inclusive competência protegida fora do mês editado, seguida do comando real. Dia ausente e foto de origem anterior permanecem conservados. Manter os contratos legados do invalidadores. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:193-222`, `app/escala/tests/test_foto_folga_continua.py:125-155,199-207`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:149-189`

### D43 — D38, resposta completa

Propagar cada recusa de plano, regeneração direta, extras e extensão futura até a resposta existente. O chat conserva o sucesso da declaração realizada e publica data e motivo dos dias recusados. `app/ponto/services/declarar_dia.py:219-225,263-277`, `app/colaboradores/services/vinculo.py:530-551`

**RED:** POST real de declaração em mês que sai do defeito, com extra protegido. Exigir data e motivo na frase recebida, além da conservação do dia recusado. Estender à resposta JSON/HTMX do calendário. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:740-765,224-229`

### D44 — D39, mesma oferta e mesma escrita

Aplicar a composição existente às ofertas identificadas na seção 4, com o mesmo contexto e dados conhecidos. Distinguir a informação disponível no GET daquela que somente chega com o horário ou a simulação da confirmação.

**RED:** GET e POST nas duas portas DP, nos dois botões de flip e no Trabalhou. Virada 20–21, competência 11 com TXT, competência 12 aprovada sem TXT. Ambos os pontos de entrada exibem o impedimento conhecido e conservam o gravado. `app/ponto/tests/test_resolver_f1a.py:754,810,871,917`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:576-660`

### D45 — D31 e os oito selos novos

Ler os juízes existentes dos dias julgados. Conferir todas as competências afetadas, inclusive quando a alteração de uma marca desloca o turno de outra. Garantir rollback integral nas recusas, inclusive falha da relavra, e devolvê-las pelo envelope existente. `app/ponto/turnos.py:3246-3293`, `app/ponto/services/veredito_celula.py:565-599`

Conferir também o pós-veredito, que reapura o intervalo e grava `FuroDiario`. Excluir efeitos sobre dias protegidos pela autorização desta fatia. `app/ponto/views.py:3634-3637`, `app/colaboradores/services/pos_vinculo.py:72-91`

**RED:** caso de mudança de associação de outra PK, dia já perfeito com fecho protegido, falha do mensal e virada com segunda competência vetada. Selar lote e flip automático sem a autorização avulsa. `app/ponto/tests/test_resolver_f1a.py:786,810,828,843,871`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:501,518,544`

### D46 — D34 e D40

Construir o caso administrativo real de ausência aprovada e fato incompatível, sem perguntas vivas do colaborador. A fixture atual deixa perguntas faltantes e, pela precedência, recebe `colab`. `app/chamados/services/tarefa_do_dia.py:376-383,827-852`

Explicitar o contexto dos consumidores de `_carga`. Retenção administrativa usa a autorização avulsa pertinente, produtor de pautas e avisos conservam o contexto legado. `app/folha/fora_da_folha.py:67,242,349`, `app/ponto/services/pautas_dos_discordantes.py:85-95`

**RED:** ação administrativa antes/depois do TXT, com destino realmente executável pelo POST. Comparar calendário, lista e gaveta. Selar também a seleção do produtor de pautas. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:788-805`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py:73-98`

### D47 — D35

Reusar a leitura da foto e das origens gravadas. `app/escala/folgas.py:127-130,194-207`

**RED:** preservar o selo de uma consulta por calendário/mês e o teste de crescimento do custo. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:208-250`

### D48 — D36

Completar o dublê de relógio com `is_naive`, conforme o molde existente. `app/chamados/tests/e3_lu3_apoio.py:45-47`, `app/ponto/tests/test_resolver_f1a.py:75`

**RED:** os quatro erros de grade do controle fornecido, mantendo as asserções originais. `app/ponto/tests/test_resolver_f1a_grade.py:179-202`

### ARQUIVOS

Escopo proposto de escrita, agrupado pelas decisões acima.

| Grupo | Arquivos |
|---|---|
| D41–D43 | `app/escala/folgas.py`, `app/escala/signals.py`, `app/escala/management/commands/lavrar_foto_folgas.py`, `app/colaboradores/services/vinculo.py`, `app/colaboradores/views.py`, `app/ponto/services/fechamento.py`, `app/ponto/services/declarar_dia.py`, `app/core/views_ia.py` |
| D44–D45 | `app/ponto/views.py`, `app/ponto/services/flip_batida.py`, `app/ponto/services/veredito_celula.py`, `app/colaboradores/services/calendario.py`, `app/colaboradores/services/pos_vinculo.py`, `app/templates/colaboradores/partials/_calendario_grade.html`, `app/templates/ponto/flip_fila.html`, `app/templates/ponto/partials/_veredito_dia.html` |
| D46–D47 | `app/folha/fora_da_folha.py`, `app/folha/portas_retencao.py`, `app/folha/retrato_folha.py`, `app/chamados/services/tarefa_do_dia.py`, `app/ponto/services/pautas_dos_discordantes.py` |
| Selos | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py`, `app/ponto/tests/test_resolver_f1a.py`, `app/ponto/tests/test_contract_no_batida_date.py`, `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py`, `app/escala/tests/test_foto_folga_continua.py`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py`, `app/folha/tests/test_os6_fio_unico_sem_banco.py`, `app/chamados/tests/e3_lu3_apoio.py` |

### leitores:

- Fechos e competência do fato: `app/folha/export.py:668,709`, `app/ponto/services/fechamento.py:1979,2007`, `app/ponto/janelas.py:87-105`.
- Dia do turno e efeitos de mudança: `app/ponto/turnos.py:3070,3099,3246,3288`.
- Calendário e foto: `app/escala/folgas.py:102,194,795`, `app/colaboradores/views.py:321-327`.
- Oferta das ações: todos os sítios censados na seção 4.
- Contexto administrati

[truncado em 20000 de 22673 caracteres]

## 22/12 04:10 · sessao 9eba578e9b10 · - · - · origem=Ronald (tmux)

**Reduzir a D22 inteira e a aplicação parcial do calendário**, condicionando o pouso à segurança das portas restantes. O calendário misto deve ter a aplicação parcial em fatia própria. A recusa integral deve ser coerente entre painel e confirmação pela mesma fonte, inclusive quanto ao horizonte futuro. `app/escala/folgas.py:102–172,795–846`, `app/colaboradores/views.py:321–327`, `app/colaboradores/services/vinculo.py:510–527`.

O contrato restante exige:

- **D33:** corrigir `invalidar_previsto` no contexto e alcance do ato. Preservar integralmente mensais protegidos e alheios. Manter os contratos legados dos invalidadores. `app/ponto/services/fechamento.py:2056–2068`, `app/escala/signals.py:138–146`, `app/docs/CORTES.md:816`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:149–189`.
- **D34:** construir fixture de ausência aprovada com fato incompatível e ausência de perguntas vivas. Conferir lista e calendário antes e depois do TXT. `app/chamados/services/tarefa_do_dia.py:376–383,827–852`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:788–805`.
- **D35:** aproveitar origens e folgas manuais gravadas na alimentação do alcance do calendário. Conservar uma consulta por calendário e mês. `app/escala/folgas.py:126–130,194–207`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:208–226`.
- **D36:** completar dublê `is_naive`. `app/chamados/tests/e3_lu3_apoio.py:45–47`, `app/ponto/services/fechamento.py:2047–2049`.
- **D37:** proteção no escritor da foto automática permanece necessária. Cron, lote, calendário salvo e padrão de vínculo alcançam esse escritor. A lavra automática continua aditiva, com K9 e guarda, inclusive sob concorrência. `app/escala/folgas.py:247–298,791,843`, `app/escala/views.py:644–647`, `app/colaboradores/services/vinculo.py:194–195`, `app/escala/management/commands/lavrar_foto_folgas.py:91–125,164–170`. RED pelo POST misto e comando real, igualdade integral dos fechados e conservação de dias abertos no ato recusado. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:193–250`, `app/escala/tests/test_foto_folga_continua.py:125–155`.
- **D40:** tornar o contexto administrativo explícito nos leitores da retenção, mantendo o produtor de pautas com contexto legado. `app/folha/fora_da_folha.py:67,242,349`, `app/folha/portas_retencao.py:298`, `app/folha/retrato_folha.py:1153,1348–1366`, `app/ponto/services/pautas_dos_discordantes.py:85–95`. RED no produtor existente `app/ponto/tests/test_o320_pauta_dos_discordantes.py:73–98`. Conferir dublê `app/folha/tests/test_os6_fio_unico_sem_banco.py:108,137–138`.

Outra divergência da classe D39 é o veto prévio do Resolver na oferta por `dias_trancados(acervo=True)`, embora a escrita avulsa preserve o toque O44 sem TXT. `app/chamados/juizes.py:1126–1131`, `app/colaboradores/services/calendario.py:150–162`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:474–487`.

Ao retirar D22, conferir a conservação dos registros pelos efeitos de vínculo geral, inclusive reapuração de furos e reparentamento de folgas. `app/colaboradores/services/vinculo.py:358–373`, `app/colaboradores/services/pos_vinculo.py:86–91`, `app/ponto/portas/celula.py:1941–1953`, `app/escala/folgas.py:706–715`.

Resultados de execução e proteção integral depois das curas propostas: [nao verificado].

## 22/12 04:10 · sessao dc5f7c3e1236 · - · - · origem=Ronald (tmux)

**Decisão proposta:** reduzir D22 inteira para fatia própria. Preservar a validação avulsa no Resolver, as duas portas DP, a declaração avulsa de folga, Trabalhou, flip e revisão C13. Calendário parcial só pode permanecer se D33, D37 e D38 forem curadas conjuntamente. `app/ponto/services/veredito_celula.py:332-370`, `app/colaboradores/services/vinculo.py:510-551`.

### Censo da classe oferta, resposta e escrita

| Sítio | Divergência |
|---|---|
| `app/ponto/views.py:1678` | Aprovação DP omite `conferir_f6` presente em `app/ponto/services/justificativa.py:380-381`. |
| `app/ponto/views.py:3350` | GET da materialização omite F6 do próprio turno. POST exige F6 em `app/ponto/services/justificativa.py:754`. A competência do horário civil será conhecida na confirmação. |
| `app/templates/colaboradores/partials/_calendario_grade.html:141` | Botão flip depende da permissão genérica, enquanto o escritor consulta fechos e F6 em `app/ponto/services/flip_batida.py:47-58,84-89`. |
| `app/ponto/views.py:3560-3562`, `app/templates/ponto/flip_fila.html:17` | Segunda oferta do flip. A classificação da fila não consulta fechos (`app/ponto/services/flip_auto.py:258-327`). Preservar classificação automática e conferir o veto na oferta humana. |
| `app/colaboradores/services/calendario.py:148-165`, `app/templates/ponto/partials/_veredito_dia.html:54` | Trabalhou é oferecido sem consultar os fechos conhecidos pelo escritor em `app/ponto/services/veredito_celula.py:521-527`. A tela já anuncia que combinações impossíveis serão recusadas. |
| `app/ponto/services/declarar_dia.py:219-225,263-277`, `app/core/views_ia.py:801` | Recusas dos extras e alcance posterior ficam em `acoes`, invisíveis na resposta final. |
| `app/colaboradores/services/vinculo.py:530-533,539-541` | Regeneração direta ignora o parâmetro `barrados`. A resposta coleta apenas recusas do plano e extras. |
| `app/escala/folgas.py:819-846`, `app/colaboradores/services/vinculo.py:549-551` | Extensão futura descarta recusas antes de devolver somente o número de células. |
| `app/chamados/services/tarefa_do_dia.py:932-955,983-993,1053-1074` | Listas administrativas publicam destinos da Central, cujo formulário consulta a testemunha legada em `app/chamados/services/fio.py:458-473,534-539`. |

Se D22 for retirada, a oferta administrativa para validação de hora pode aproveitar o calendário existente, já publicado em `app/chamados/services/tarefa_do_dia.py:947-950`, exclusivamente quando a testemunha do Resolver em `app/colaboradores/services/calendario.py:126-132` confirmar aplicação. A Central permanece no contexto legado exigido por `app/chamados/services/validacao.py:759,794`.

**Leitores alinhados conferidos**

- Resolver horário lê a testemunha com `ato_humano=True`, assim como a confirmação. `app/colaboradores/services/calendario.py:126-132`, `app/chamados/services/validacao.py:823-825`, `app/chamados/services/materializacao.py:1043-1045,1067-1069,1710-1746`.
- Feriado que vira trabalho usa a composição tanto na oferta quanto na escrita. `app/colaboradores/services/calendario.py:840-845,885-886`, `app/ponto/views.py:3705-3713`, `app/ponto/portas/celula.py:767`.
- Plano de Folgas publica recusas no avulso e lote. `app/escala/views_plano_folgas.py:172-176,245-254`, `app/templates/escala/plano_folgas.html:261`.
- Revisão C13 compartilha `verbos_do_sinal` na lista e confirmação. `app/ponto/services/par_relampago_na_lista.py:397-398,445-458`, `app/templates/escala/cadastro_x_realidade.html:34-45`.

**Calendário parcial.** A mudança do ID global alcança a extensão futura e a reconciliação automática. Reduzir exige preservar a segurança da oferta e da escrita em todo o alcance, inclusive chamadas automáticas em `app/escala/views.py:646-647`, `app/colaboradores/services/vinculo.py:194-195,549-553`, `app/escala/folgas.py:261,791` e `app/escala/management/commands/lavrar_foto_folgas.py:170`. D33 continua obrigatório mesmo em troca sem conflito nos dois meses, pois o signal invalida todos os mensais da pessoa em `app/escala/signals.py:146`, `app/ponto/services/fechamento.py:2056-2068`.

A execução dos contraexemplos e a certificação permanecem [nao verificado].

## 22/12 04:09 · sessao 65026331c06a · - · - · origem=Ronald (tmux)

**Oito vermelhos novos da t10**, classificados pelo sítio de origem.

| Selo | Decisão |
|---|---|
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | Registro informativo. Conferir `CLASSIFICAR` após eliminar a nova derivação B1. `app/core/tests/test_medida_turno_do_par.py:425,616` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | Defeito do produto. `app/core/tests/test_medida_turno_do_par.py:518` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | Defeito do produto. `app/core/tests/test_medida_turno_do_par.py:548` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | Defeito do produto refletido na catraca. `app/core/tests/test_medida_turno_do_par.py:768` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | Defeito do produto refletido na catraca. `app/core/tests/test_medida_turno_do_par.py:625` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | Defeito do produto refletido na catraca. `app/core/tests/test_medida_turno_do_par.py:907` |
| `test_registro_por_sitio` | Eliminar as derivações novas. Registro J/P/E residual somente com fundamento. `app/ponto/tests/test_contract_no_batida_date.py:143-148,431-437` |
| `test_selo_turno_sem_derivacao_nova` | Defeito do produto refletido na mesma catraca. `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164` |

**Cura da classe.**

- `flip_batida.py:76,90-91` deve ler `turnos.py::dia_do_turno_da_batida` (:3070) e os dias afetados de `dias_do_salvamento` (:3288). O próprio escritor já consome essa autoridade em `registro_batida.py:267-277,379-388`.
- `veredito_celula.py:529,538` deve distinguir dia julgado pela célula/turno e instante civil que toca outra competência. A conversão da competência já existe em `fechamento.py::competencia_do_fato` (:1979), mediante `_so_a_data` (:1935). `recalcular_por_evento` (:2256) aceita data ou instante.
- Preservar F6 de cada competência na virada `fechamento.py:2038-2053`. L-085 rege o dia do turno (`app/docs/LEIS.md:119`), com a resposta para marca sem reclamante no corte `app/docs/CORTES.md:741`.
- Certificar com os RED existentes `test_resolver_f1a.py:786,810,828,843,871`, ORM `test_o121_gerar_txt_nao_fecha.py:501,518,544`, acrescentando o caso em que uma alteração modifica o pareamento de outra PK. O juiz já calcula essas mudanças em `turnos.py:3270-3278`.

A catraca exige igualdade dos números registrados e veto à alta em `app/core/tests/test_medida_turno_do_par.py:480-486`. Após a cura, atualizar no próprio commit os registros efetivamente alterados. Valores resultantes [nao verificado].

**Outra recusa a propagar.** A relavra síncrona pode levantar `RuntimeError` (`fechamento.py:2288-2289`). Trabalhou e flip chegam a ela (`veredito_celula.py:595-598`, `flip_batida.py:96-100`), mas seus POSTs só tratam retornos (`views.py:3495-3497,3621-3631`). Preservar o rollback e devolver a recusa pelo envelope atual.

Nenhum teste executado. Nenhum arquivo criado, editado ou apagado. Uma janela de leitura de 141 linhas excedeu a dieta, sem justificativa prévia, em `app/core/tests/test_medida_turno_do_par.py:506-646`.

## 22/12 04:02 · sessao 87ee9fdf78a3 · LOTE-CONHECE-A-IRMA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: conferir inteira de pouso e contador da fatia da DIA | onde: app/docs/RELATO.md:988

### 1. Bloqueio da l2 — fechado

- A irmã S às 13h e a volta E às 13h ficam em B. A igualdade dos instantes invalida a exceção e impede que o lote alcance o reúso pela chave física. (`app/chamados/services/materializacao.py:151`, `app/chamados/services/validacao.py:1388–1391`, `app/ponto/registro_batida.py:195–201`)
- A reclassificação ocorre também sob a trava, antes da ação de validar. (`app/chamados/services/validacao.py:1224–1226,1239–1248`)
- O RED pela porta HTTP exige preservação do tipo, instante e elo da irmã, ausência de validação e de materialização da volta. (`app/chamados/tests/test_fila_validar_lote.py:577–594`)

### 2. Regra única e leitores

A identidade compartilhada exige PK distinta, mesma disputa, mesmo dia, motivo complementar e mesma instância de pausa. Quando recebe os slots, exige tipos complementares e instantes distintos. A eleição da irmã, o par projetado e o classificador utilizam essa mesma função. (`app/chamados/services/materializacao.py:140–170,250–252`, `app/chamados/services/validacao.py:1388–1391`)

O instante e o tipo continuam derivados pelo materializador através de `_slot_esperado`. (`app/chamados/juizes.py:419–435`)

**Demais leitores**

- Validação do par, testemunha da tela, plantio e inventário das travas. (`app/chamados/services/validacao.py:676`, `app/chamados/services/materializacao.py:1028,1972,2334–2346`)
- Fila, proposta, contador, prévia, chat e mensageria. (`app/chamados/services/validacao.py:1441`, `app/chamados/views_cobrar.py:306,371,384`, `app/core/views_ia.py:140`, `app/api/views_mensageria.py:560`)

### 3. Testes, dinheiro e regressão [nao verificado]

- Nenhuma asserção preexistente afrouxada no diff apresentado. O teste da falha de consulta conserva a exigência da própria instância da exceção. (`app/chamados/tests/test_fila_validar_lote.py:345–362`)
- Paridade preservada, inclusive quando a irmã única permite A e o escritor precisa recusar. (`app/chamados/tests/test_bug_par_projetado.py:213–250`)
- K6 permanece antes da escrita e é reconferido depois do ato. Impacto monetário efetivo [nao verificado]. (`app/chamados/services/validacao.py:810–813,875–879`)

**Recorte:** 100 testes verdes no controle. RED e mutante produzem as mesmas duas falhas, incluindo a testemunha HTTP. (`x_4_placar.txt:1–3`) [nao verificado]

**Inteira da junção: vermelha.** 21.261 testes, uma falha, 104 skips, 28 falhas esperadas e Ruff rc=0. O único vermelho informado corresponde à palavra vedada em `app/docs/RELATO.md:988`, fora do diff da obra. A correção na main consta da nota fornecida. O verde da inteira de pouso permanece [nao verificado]. (`x_5_volta.txt:1–10`, `app/pautas/tests/test_contract_vocabulario.py:27–44`)

### 4. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| (1) Já faz ou é produção? | Produção. O classificador anterior mantinha em conflito a irmã única. (`app/docs/BACKLOG.md:2951`) |
| (3) Cabe em saída existente? | Sim. A cura cabe na classificação e na porta de validação em lote existentes. (`app/chamados/services/validacao.py:1184–1198,1388–1392`) |
| (4) Depende da DIA? | **Sim.** A escrita consome `dia_do_turno_da_batida` na janela de colisão. Continua sendo fatia da DIA, com a precedência escrita no BACKLOG. (`app/ponto/registro_batida.py:54–62,213`, `app/docs/BACKLOG.md:1936,2951`, `CLAUDE.md:273–276`) |
| (5) Teto escrito? | **Não.** A ausência de teto está expressamente registrada. A regra vigente impede nova abertura independente sem teto. (`app/docs/RELATO.md:1522,1580`, `CLAUDE.md:277–281`) |

**Medida:** 50 perguntas de 27 colaboradores candidatas à exceção, sendo 43 voltas e sete saídas. Os 130 conflitos restantes pertencem às outras classes. A quantidade efetivamente liberável após as guardas de tipo e instante e os minutos por competência estão [nao verificado]. (`x_9_medida.txt:7–10`)

**CASO-DE-ORIGEM para o PRONTO**

`CASO-DE-ORIGEM: pessoa, dia e comp [nao verificado] -> irmã única, complementar e em instante distinto admite A; mesmo instante mantém B e preserva o elo original.` (`app/chamados/services/validacao.py:1388–1392`)

### 5. Saldo

- **Fila 1** — classificação paralela do CLI. (`app/chamados/management/commands/validar_classe_a.py:41`)
- **Fila 2** — `_situacao_da_irma` ainda seleciona a primeira PK sem conferir a instância da pausa. (`app/chamados/services/materializacao.py:311–323`)

O contador de irmãs ambíguas exigido pelo BACKLOG permanece com comprovação [nao verificado]. A medida fornecida não discrimina a multiplicidade de irmãs dentro da classe `irma_e_outra`. (`app/docs/BACKLOG.md:2951`, `x_9_medida.txt:8`)

**LAÇO por classe — não.** O bloqueio anterior era transferência indevida do elo por reúso no mesmo instante. Está fechado pela regra compartilhada e pelo RED HTTP. O vermelho observado na junção pertence à classe de vocabulário. (`app/chamados/services/materializacao.py:151`, `app/chamados/tests/test_fila_validar_lote.py:577–594`, `app/docs/RELATO.md:988`)

## 22/12 04:01 · sessao e691143bdb4a · O121 · verificador · origem=Code

RESUMO: vermelho | bloqueia 4 | fila 4 | proximo: t11 corrigir D33-D40 após a t10 e repetir o controle | onde: app/ponto/services/fechamento.py:2068

## 6. Os 12 vermelhos do controle, primeiro

O x_7 registra seis falhas de conservação do calendário, uma das listas administrativas, uma do painel do vínculo e quatro erros da grade. A execução dos 19 mutantes permanece [nao verificado].

### D33 — BLOQUEIO 1. Calendário reescreve carimbo de competência fechada

**Defeito do produto.**

O elemento divergente é o terceiro de `foto_fechada()`, precisamente o `FechamentoMensal`. O traceback mostra uma data antes do POST e `None` depois. A origem dessa alteração está identificada.

- `app/colaboradores/services/vinculo.py:516` salva o calendário do vínculo.
- `app/escala/signals.py:138-146` dispara a invalidação do previsto.
- `app/ponto/services/fechamento.py:2064-2068` seleciona os mensais da pessoa, protege somente a `GUARDA_COMPETENCIA` e grava `previsto_em=None`, além de `atualizado_em`.

As seis falhas correspondem à tranca, ao holerite publicado e à tranca com célula editada, cada qual pelas duas opções de calendário. O x_7 não apresenta falha específica da guarda. Outros campos eventualmente alterados estão [nao verificado]. [nao verificado]

**Cura para t11:** corrigir o escritor existente `invalidar_previsto` para que a invalidação decorrente desse ato respeite a composição dos três fechos e as competências efetivamente alcançadas. Conservar as linhas fechadas integralmente. Manter o teste de igualdade da fotografia em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:216`.

### D34 — FILA 1. Lista administrativa esperava `admin` e recebeu `colab`

**Defeito do teste.** [nao verificado]

A fixture tem três marcos faltantes e responde somente ao de entrada. A tarefa dá precedência ao colaborador quando ainda há perguntas para ele responder (`app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:47-61`, `app/chamados/services/tarefa_do_dia.py:827-852`).

**Cura:** construir o caso administrativo da B1 do x_3, com ausência aprovada, fato incompatível e pendência exclusivamente administrativa. Conferir a ação antes do TXT e depois dele, comparando calendário, lista e gaveta. Preservar as asserções que verificam `ato_humano=True` em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:724-734`.

Trocar simplesmente a expectativa para `colab` deixaria de selar a B1, pois a autorização administrativa não transforma uma pergunta sem resposta em validação (`app/chamados/services/tarefa_do_dia.py:287-291`).

### D35 — FILA 2. Painel do vínculo pergunta duas vezes à fonte

**Defeito do produto.** O teste continua pertinente. [nao verificado]

O vermelho mede chamadas repetidas ao calendário selecionado por mês civil. A duplicação ocorre nesta sequência.

- `app/colaboradores/views.py:317-318` calcula a projeção de cada calendário.
- `app/escala/folgas.py:127-130` chama `divergencia_foto_x_calendario`.
- `app/escala/folgas.py:194-195` pergunta novamente ao calendário selecionado, embora o plano precise apenas das origens e das folgas manuais.

**Cura:** reutilizar a leitura da foto gravada e das suas origens, sem recalcular o calendário anterior para obter esses campos. Preservar a derivação única em `datas_que_o_calendario_manda` e o selo original de uma chamada por calendário/mês (`app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:208-226`).

O x_1 situa a alteração da t9 depois dessa leitura redundante. Classifico como saldo de produto da obra, com correção obrigatória para tornar a suíte verde, sem atribuir uma regressão adicional à t9. `CLAUDE.md:162-172`. [nao verificado]

### D36 — FILA 3. Quatro erros da grade do Resolver

**Defeito do dublê.**

A fixture substitui `django.utils.timezone` por um objeto que fornece `localtime` e `make_aware`, mas omite `is_naive`. A composição agora consulta esse método (`app/chamados/tests/e3_lu3_apoio.py:45-47`, `app/ponto/services/fechamento.py:2047-2049`).

**Cura:** completar o dublê de relógio com `is_naive=lambda t: t.utcoffset() is None`, seguindo o molde existente em `app/ponto/tests/test_resolver_f1a.py:75`. Manter as quatro asserções da grade e autorizar o arquivo de apoio em ARQUIVOS. O percurso real da grade está em `app/ponto/tests/test_resolver_f1a_grade.py:179-202`.

## 1. Os achados da t8

| Achado | Decisão sobre a origem | Contra-exemplo |
|---|---|---|
| B1 | **Curado na seleção da tarefa.** Ambas as listas passam `ato_humano=True` e consultam a composição por pessoa/competência. `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`, `app/chamados/services/tarefa_do_dia.py:613-623`. | Ausência aprovada com fato em 10/11, TXT vigente e sem fechos. O TXT sozinho deixa de suprimir a extensão administrativa. `app/chamados/services/tarefa_do_dia.py:376-383`. Selo adequado pendente em D34. |
| B2 | **Curado no rejulgamento.** A folga avulsa e o calendário alcançam os dias do mês que saiu do defeito. `app/escala/folgas.py:403-415`, `app/colaboradores/services/vinculo.py:534-538`. | Primeira folga em 08/11, com células existentes em 01 e 15/11. As duas passam pela relavra de julgamento, preservando o DNA. O controle contém os selos correspondentes em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:607-647`. |
| B3 | **Curado no plano, ainda bloqueado na escrita.** Um dia fechado deixa de recusar todo o plano. `app/escala/folgas.py:158-172`. | Calendário alterando 10/12 fechado e janeiro aberto. Janeiro passa, mas a gravação do vínculo permite invalidar o mensal fechado. `app/colaboradores/services/vinculo.py:516`, `app/ponto/services/fechamento.py:2068`. |
| F1 | **Curado no plantio e nas duas escritas DP.** A dispensa da F6 pertence à competência com TXT. `app/ponto/services/fechamento.py:2038-2053`. | Turno 20–21/11, comp. 11 entregue e comp. 12 aprovada sem TXT. A F6 da comp. 12 recusa. Selos em `app/ponto/tests/test_resolver_f1a.py:754-795`. A oferta DP ainda diverge, conforme D39. |

As portas D31 e D22 permanecem no escopo da t10 conforme o brief informado. O resultado dessa volta está [nao verificado].

## 2. Calendário dia a dia

**A foto conservada participa corretamente do cálculo da fase.** A t9 reúne a foto anterior dos dias fechados com a nova dos dias abertos e pergunta novamente à juíza do vínculo (`app/escala/folgas.py:163-169`).

Exemplo deduzido do código, em 12x36, com folga conservada no dia 20 e nova folga no dia 25. No dia aberto 21, a referência mais próxima é o dia 20, distância ímpar, dando trabalho. Considerando apenas a nova foto, a referência seria o dia 25, distância par, dando folga. É a própria regra de fase em `app/escala/models.py:1502-1516`.

A escrita imediata da `FolgaDia` respeita `datas_foto`, e as células fechadas ficam fora de `dias`. `app/escala/folgas.py:170-172,283-298`, `app/colaboradores/services/vinculo.py:526-533`. A conservação do mensal falha pela D33.

### D37 — BLOQUEIO 2. O calendário parcial deixa a foto fechada ao alcance do cron

Há um caminho posterior concreto cuja execução precisa ser selada.

1. Um calendário anterior contém o dia 20. O novo contém 19, 20 e 25. A competência 11 tem TXT e tranca, enquanto o dia 25 está aberto. A t9 salva o novo calendário e conserva a foto fechada (`app/escala/folgas.py:158-172`, `app/colaboradores/services/vinculo.py:515-527`).
2. A divergência passa a registrar o dia 19 como `falta`, sem `sobra` (`app/escala/folgas.py:194-207`).
3. O cron `lavrar_foto_folgas` seleciona essa falta consultando apenas F6. Para pessoa retida, com mensal aberto, a F6 pode passar apesar do TXT e da tranca da empresa (`app/config/crons.py:466`, `app/escala/management/commands/lavrar_foto_folgas.py:91-125`, `app/ponto/janelas.py:100-105`). O TXT carimba somente quem entra, conforme `app/folha/views.py:211-245`.
4. O apply chama o escritor mensal sem recorte. Ele pode criar a foto recusada no dia 19 e substituir a origem da foto preservada no dia 20 (`app/escala/management/commands/lavrar_foto_folgas.py:164-170`, `app/escala/folgas.py:261,283-298`).

**Cura:** levar a proteção ao escritor existente da foto automática, mantendo a guarda K9 e a natureza aditiva do cron. Selar POST parcial seguido do comando real, com igualdade integral de fotos, células e mensais fechados. O resultado dessa reprodução está [nao verificado]. A dúvida concreta sobre escrita em competência protegida bloqueia pelo `CLAUDE.md:162-167`.

### D38 — BLOQUEIO 3. Dias recusados desaparecem da resposta

- A troca de calendário publica recusas do plano e dos extras em JSON e HTMX (`app/colaboradores/services/vinculo.py:540-542`, `app/colaboradores/views.py:250-273`).
- A declaração avulsa recebe os vetos dos extras, mas os incorpora apenas a `acoes`. A frase do chat lê `feitos` e `recusados`, omitindo `acoes`. O dia fechado desaparece da mensagem que o administrador recebe (`app/ponto/services/declarar_dia.py:219-225,263-277`, `app/core/views_ia.py:801`).
- A extensão futura do calendário também filtra os dias protegidos sem devolver suas recusas ao chamador (`app/escala/folgas.py:819-826,841-846`, `app/colaboradores/services/vinculo.py:549-551`).

**Cura:** propagar os `barrados` dos efeitos recusados até a resposta existente, conservando o sucesso do dia efetivamente declarado. Estender o selo de `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:669-694` ao POST real do chat, exigindo data e motivo na frase recebida. Selar igualmente a extensão futura do calendário.

## 3. Alcance do rejulgamento

Outra pessoa, **não**. A busca usa `colaborador_id=ec.colaborador_id`, células existentes, datas até hoje e cobertura do vínculo (`app/escala/folgas.py:403-415`).

Outra competência, **sim, deliberadamente**, quando pertence ao mesmo mês civil que saiu do defeito. Novembro civil pode alcançar as competências 11 e 12. Cada dia passa pela composição e os dias tocados são agrupados para o mensal da mesma pessoa (`app/escala/folgas.py:336-345,409-430`, `app/ponto/portas/celula.py:1449-1462`).

O vínculo sobreposto merece distinção: o filtro exige cobertura da data, mas não exige que a célula tenha aquele vínculo como gerador. Ocorrência concreta de rejulgamento indevido por sobreposição [nao verificado]. `app/escala/alimentacao.py:213-224,240-264`.

Cron e lote não ganham a autorização dos extras pelo ramo novo. A autorização permanece no ramo `ato_humano`, enquanto a extensão automática chama a porta com seus parâmetros ordinários (`app/escala/folgas.py:382-449,585-605`, `app/ponto/portas/celula.py:251-254`). O caminho distinto do cron da foto é o bloqueio D37.

## 4. Quem mais chama a composição F6

A mudança de resposta concentra-se nas chamadas que pedem `conferir_f6`.

- Testemunha e escritor de materialização de hora, inclusive pares (`app/chamados/services/materializacao.py:942-947,1044-1069,1714-1746`).
- Aprovação DP com saída informada e materialização explícita da saída (`app/ponto/services/justificativa.py:380-384,754-760`).

Os demais leitores continuam usando o default `False`, preservando a pergunta aos três fechos. São a tarefa, calendário e folgas, porta da célula, veredito, cartório, revisão de par e recálculo. `app/chamados/services/tarefa_do_dia.py:620`, `app/escala/folgas.py:143,409,491,823`, `app/ponto/portas/celula.py:283,767`, `app/ponto/services/veredito_celula.py:271`, `app/ponto/services/cartorio.py:1111`, `app/ponto/services/par_relampago_na_lista.py:339`, `app/ponto/services/fechamento.py:2279,2420`.

A composição ainda aplica tranca e guarda considerando a presença de entrega no ato inteiro, enquanto a F6 passa a decidir por competência própria. `app/ponto/services/fechamento.py:2030-2053`.

### D39 — BLOQUEIO 4. Oferta de aprovação DP diverge da escrita

`painel_justificativa` chama a composição sem `conferir_f6`. O template oferece Aprovar se o resultado vier vazio. A escrita agora consulta também a F6 da competência sem TXT (`app/ponto/views.py:1678`, `app/templates/ponto/partials/painel_justificativa.html:51-62`, `app/ponto/services/justificativa.py:380-384`).

Contra-exemplo: saída informada em 21/11, turno de 20/11, comp. 11 com TXT, comp. 12 aprovada sem TXT. O painel oferece Aprovar e o POST recusa.

**Cura:** fazer a oferta consultar a mesma composição com a mesma condição de F6 da aprovação. Selar GET do painel e POST pela porta real. Para materialização de saída ainda desconhecida, a competência civil definitiva será conferida quando o horário for informado (`app/ponto/views.py:3350-3375`).

## 5. Listas administrativas e calendário

- A fonte C19 está alinhada quanto à abertura introduzida pelo TXT (`app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`, `app/colaboradores/services/calendario.py:162`).
- O calendário só oferece `validar_hora` após consultar a testemunha com `ato_humano=True` e constatar aplicação possível (`app/colaboradores/services/calendario.py:126-132`).
- A gaveta ainda verifica o formulário da Central pela testemunha legada, que não recebe essa autorização. A migração completa dessa oferta pertence à D22 da t10 (`app/chamados/services/tarefa_do_dia.py:1053-1069`, `app/chamados/services/fio.py:463,534-539`).
- A oferta de calendário de folgas usa o mesmo alcance que o POST, inclusive a opção padrão. `app/colaboradores/views.py:242-248,321-327`, `app/colaboradores/services/vinculo.py:510-514`.
- O leitor da gaveta destinado ao colaborador continua verificando especificamente `porta_app`. `app/folha/retrato_folha.py:1151-1160`.

### D40 — FILA 4. Consumidor adicional da carga administrativa

`fora_da_folha._carga` também é utilizada pelo comando de pautas de discordantes. A mudança de contexto chega à seleção de dias sem fio, capaz de alterar o conjunto de pautas (`app/ponto/services/pautas_dos_discordantes.py:70-95`). Esse comando é manual, conforme `app/config/crons.py:1577-1592`.

Explicitar o contexto administrativo nos consumidores das listas, preservando o contrato dos consumidores de aviso conforme D30. O lavrador do retrato administrativo também consome a lista e precisa refletir a nova oferta (`app/folha/retrato_folha.py:1348-1366`). Quantas pautas efetivamente mudariam [nao verificado].

## 7. Mesma classe dos bloqueios da t8?

| Bloqueio atual | Mesma classe? | Comparação com o x_3 |
|---|---|---|
| D33 — carimbo fechado | **Não.** | B3 dizia «um dia fechado recusa o plano inteiro». Agora o plano permite a parte aberta, mas uma escrita indireta alcança a fechada. `app/ponto/services/fechamento.py:2068`. |
| D37 — foto pelo cron | **Não.** | B3 tratava da abrangência da recusa. O novo caminho deixa a foto recusada disponível para reconciliação automática. `app/escala/management/commands/lavrar_foto_folgas.py:164-170`. |
| D38 — recusa invisível | **Sim, quanto à classe de informação omitida.** | F3 já dizia «não diz [...] que dias extras ficaram de fora». A recusa agora nasce no escritor e perde-se na resposta do chat. `app/ponto/services/declarar_dia.py:222,263-277`. |
| D39 — oferta versus escrita | **Sim.** | B1 dizia «dois juízes para a mesma porta». Agora a mesma composição recebe condições diferentes na oferta e na confirmação. `app/ponto/views.py:1678`, `app/ponto/services/justificativa.py:381`. |

A duplicação de leitura da D35 pertence à classe de custo e reaproveitamento da fonte. A composição permanece única (`app/escala/folgas.py:43-56,127-130,195`).

## 8. ENTRADA-DE-OBRA

A cópia contém o texto anterior da ENTRADA-DE-OBRA em `CLAUDE.md:233-239`. As emendas referentes à dependência, ao caso de origem e ao apetite constam de `app/docs/CORTES.md:768,867,927`.

**(1) Já faz ou é produção?** Existe defeito de produto. O TXT interferia na correção individual necessária ao segundo TXT, caso previsto expressamente na O121 (`app/docs/BACKLOG.md:1413`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:325-354`). O aval informa 239 colaboradores e 959 dias. Distribuição individual e impacto atual em produção [nao verificado].

**(3) Cabe em saída que já existe?** Sim. A implementação cabe nas portas existentes de validação, folga, relavra e fechamento, com a composição já criada (`app/ponto/services/fechamento.py:2007`, `app/escala/folgas.py:453-503`). Uma lista ao DP pode identificar o passivo, mas a cura exige que a ação existente produza o resultado correto.

**(4) Dependência de outra obra viva?** A DIA-DA-BATIDA-JUIZ-UNICO e a RESOLVER-F1 atuam nas entradas de turno e de resolução utilizadas pela O121 (`app/docs/BACKLOG.md:1936,2577`). A O199 também compartilha a entrada de aceite avulso de folga (`app/docs/BACKLOG.md:2943`). A dependência impeditiva do pouso dessas outras obras está [nao verificado]. A composição atual já permite concluir as portas delimitadas da O121 (`app/chamados/services/materializacao.py:942`, `app/ponto/services/fechamento.py:2007`).

**(5) Teto proposto:** 11 voltas totais, contando a t10 como décima. O aval x_5 já indica apetite de três verificações, cuja contagem efetiva está [nao verificado]. T11 concentra as correções deste laudo, controle e RED correspondentes. Atingido o teto, aplicar a redução prevista em `app/docs/CORTES.md:927`.

**Pouso parcial:** possível para portas completas e certificadas, conforme `CLAUDE.md:168-172`. O calendário parcial, no estado atual, precisa das curas D33, D37 e D38. A aprovação DP precisa da D39. O restante exige os selos verdes e a prova do caso de origem, antes do pouso. [nao verificado]

**CASO-DE-ORIGEM:** empresa 2, comp. 11/2026, duas pessoas retidas no primeiro TXT, uma por hora pendente e outra por folga 6x1 indefinida → validar a hora, declarar a folga, refazer célula e mensal das duas, gerar segundo TXT com ambas, conservar o primeiro e o gravado das demais pessoas. Molde de reprodução com os códigos fictícios 102 e 103, em 20/11, em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:299-354`. Identidades e datas individuais da sonda de produção [nao verificado].

---

Leitura exclusivamente da cópia e dos anexos. Nenhum arquivo criado, editado ou apagado. Nenhum teste executado. A cópia não contém metadados Git acessíveis para conferir o hash, portanto a identidade do commit está [nao verificado]. [nao verificado]

## 22/12 03:57 · sessao 8814f298da82 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar D31 e concluir D22 | onde: app/ponto/services/veredito_celula.py:521

## Entrega O121 — t10

**D31 construída. D22 permanece pendente.**

- Trabalhou avulso consulta os três fechos e a F6 das competências atingidas antes de plantar as marcas. `app/ponto/services/veredito_celula.py:521`.
- A abertura autorizada pelo TXT usa `fato_de_chao=True` e conserva `data_turno`. `app/ponto/services/veredito_celula.py:545`.
- O flip interno e o botão utilizam o escritor existente e a mesma composição de fechos. Célula e mensal são refeitos no atomic do ato. `app/ponto/services/flip_batida.py:53`, `:78`, `app/ponto/services/veredito_celula.py:588`.
- O lote do Resolver conserva a entrada legada. O flip automático conserva o parâmetro `ato_humano=False`. `app/ponto/views.py:3623`, `app/ponto/services/flip_batida.py:11`.
- A fixture autorizada recebeu exclusivamente dublês adicionais. `app/ponto/tests/test_resolver_passa_na_frente.py:204`.

A aprovação individual de exceção permanece pendente em `app/chamados/services/acoes_chamado.py:46`. A aprovação de justificativas em lote conserva a chamada anterior em `app/ponto/views.py:1813`.

## RED-CERTO

| Selo | Falha observada na base |
|---|---|
| `test_trabalhou_avulso_refaz_competencia_com_txt` | F6 recusa o plantio após TXT. `app/ponto/tests/test_resolver_f1a.py:786` |
| `test_trabalhou_recusa_f6_civil_sem_txt_antes_da_primeira_batida` | A primeira marca é escrita antes da recusa da segunda. `app/ponto/tests/test_resolver_f1a.py:810` |
| `test_trabalhou_recusa_fechos_com_txt_antes_de_gravar` | O ato passa apesar do holerite próprio ou da guarda. `app/ponto/tests/test_resolver_f1a.py:828` |
| `test_trabalhou_flipa_marca_do_txt_pelo_escritor_unico` | F6 recusa o flip interno. `app/ponto/tests/test_resolver_f1a.py:843` |
| `test_flip_avulso_consulta_fechos_e_f6_e_relavra` | O botão devolve a recusa F6 em lugar da tranca viva. `app/ponto/tests/test_resolver_f1a.py:871` |

Ensaio local em memória com **62 testes OK**. M96–M110 produziram falhas de asserção isoladamente. Certificação do Code e do opus [nao verificado]. [nao verificado]

Os três selos ORM foram acrescentados em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:501`, `:518` e `:544`. Execução ORM, RED ORM e efeito financeiro efetivo [nao verificado].

## D22 — tabelas das portas pendentes

A coluna da base 7051de2c0 segue a leitura fornecida em x_4. O comportamento atual foi conferido pelos sítios indicados.

### 1. Central

| Condição | Base 7051de2c0 | t10 |
|---|---|---|
| Trancado sem TXT | Toque O44 | Toque legado. `app/chamados/tests/test_validacao_respeita_tranca.py:57`, `:68` |
| Trancado com TXT | K6 nas metades, F6 no plantio | Mesmas recusas. `app/chamados/services/materializacao.py:877`, `:921` |
| TXT sem tranca | K6 nas metades, F6 se aprovado | Central ainda chama a validação legada. `app/chamados/services/acoes_disputa.py:27` |
| Holerite próprio | K9 da célula | K9 e proteção na declaração de folga. `app/folha/export.py:709`, `app/ponto/services/declarar_dia.py:109` |
| Guarda | Proteção do mensal | Proteção do mensal. `app/ponto/services/fechamento.py:1920` |

A ação também é utilizada pela validação coletiva em `app/chamados/views_cobrar.py:205`, `:226`. A migração inteira exige resolver essa origem, a oferta do fio, o plantio e o aceite de folga. `app/chamados/services/fio.py:458`, `:981`, `app/chamados/services/validacao.py:516`.

### 2. Vínculo

| Condição | Base 7051de2c0 | t10 |
|---|---|---|
| Trancado sem TXT | Regenera | Regenera. `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:252` |
| Trancado com TXT | K9 conserva células | K9 conserva células. `app/ponto/portas/celula.py:254` |
| TXT sem tranca | K9 conserva células | K9 conserva células e devolve barrados. `app/colaboradores/services/vinculo.py:358`, `app/ponto/portas/celula.py:493` |
| Holerite próprio | K9 conserva células | Mesma proteção. `app/folha/export.py:709` |
| Guarda | Protege gravado mensal | Mesma proteção. `app/ponto/services/fechamento.py:1920` |

D23 ainda precisa alcançar a regeneração passada, as futuras e a reconciliação. O pós-vínculo reapura `FuroDiario` pelo intervalo recebido. Para a migração parcial, será necessário excluir os dias barrados dessa reapuração e devolver suas datas e motivos. `app/colaboradores/services/vinculo.py:358`, `:364`, `:373`, `app/colaboradores/services/pos_vinculo.py:86`.

### 3. Cobrança humana

| Condição | Base 7051de2c0 | t10 |
|---|---|---|
| Trancado sem TXT | Toque O44 | Toque existente. `app/chamados/tests/test_cobrar_dia.py:45` |
| Trancado com TXT | Conservação da ata sem-par pelo K6 | Mesma guarda. `app/ponto/services/cartorio.py:1511`, `:1683` |
| TXT sem tranca | Conservação da ata sem-par pelo K6 | Cobrança ainda chama o cartório pelo contexto legado. `app/chamados/services/cobrar_dia.py:41` |
| Holerite próprio | K9 da lavra fora do vínculo | Mesma guarda. `app/ponto/services/cartorio.py:1314` |
| Guarda | Proteção do mensal | Mesma proteção. `app/ponto/services/fechamento.py:1920` |

D24 permanece pendente. A cobrança chega efetivamente à guarda K6 do cartório nos ramos de sem-par. `app/chamados/services/cobrar_dia.py:41`, `app/ponto/services/cartorio.py:1427`, `:1683`. O ensaio da cobrança com TXT sem tranca [nao verificado].

Os selos O44 de D25 foram preservados sem edição. Execução ORM [nao verificado].

## Recorte

Ensaio local:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_passa_na_frente \
  ponto.tests.test_dia_batida_leitores_c10
```

Recorte para certificação pelo Code no ambiente isolado:

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_flip_batida \
  ponto.tests.test_flip_auto \
  ponto.tests.test_veredito_celula \
  ponto.tests.test_resolver_f1a \
  ponto.tests.test_resolver_passa_na_frente \
  ponto.tests.test_resolver_f1a_grade \
  ponto.tests.test_dia_batida_leitores_c10 \
  ponto.tests.test_contract_no_batida_date \
  ponto.tests.test_contract_competencia_lavrada \
  core.tests.test_medida_turno_do_par \
  chamados.tests.test_porta_confere_trava_entrega \
  chamados.tests.test_validacao_respeita_tranca \
  chamados.tests.test_o44_tranca_nao_barra_o_toque \
  colaboradores.tests.test_o207_vinculo_inicio_declarado \
  chamados.tests.test_cobrar_dia
```

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:521, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_resolver_f1a.py:786 e :810, quem-mais-le=app/ponto/services/flip_batida.py:56, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

## Mutantes novos

Cada diff abaixo é isolado contra a entrega t10. Os ensaios locais produziram falha de asserção nos selos indicados. Certificação pelo Code [nao verificado].

Os diffs M77–M93 fornecidos em x_4 não atingem os sítios alterados nesta volta. Aplicabilidade integral de M1–M76 e M94–M95 [nao verificado], pois seus diffs completos não constam do material recebido. Nenhum equivalente necessário foi identificado.

### M96 — Recoloca a F6 no plantio autorizado pelo TXT

Selo `app/ponto/tests/test_resolver_f1a.py:786`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -545,5 +545,5 @@
                         if ato_humano and any(competencia_entregue(empresa_id, *competencia_do_fato(colaborador, d))
                                                for d in (data, nb.timestamp)):
-                            opcoes_ato['fato_de_chao'] = True
+                            opcoes_ato['fato_de_chao'] = False
                         gravada, err = registrar_batida(colaborador, nb.timestamp, nb.tipo, 'manual', autoridade_humana=True,
                                                         aprovada_por=autor, is_intervalo=nb.is_intervalo,
```

### M97 — Dispensa F6 na outra competência sem TXT

Selo `app/ponto/tests/test_resolver_f1a.py:810`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -523,5 +523,5 @@
                     # da outra competência sem TXT continua valendo na virada.
                     for marca in [b for b, _ in fl] + novas:
-                        veto = motivo_que_barra_ato_humano(colaborador, data, outro_dia=marca.timestamp, conferir_f6=True)
+                        veto = motivo_que_barra_ato_humano(colaborador, data, outro_dia=marca.timestamp, conferir_f6=False)
                         if veto:
                             return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [veto]}
```

### M98 — Ignora os fechos consultados antes do plantio

Selo `app/ponto/tests/test_resolver_f1a.py:828`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -524,5 +524,5 @@
                     for marca in [b for b, _ in fl] + novas:
                         veto = motivo_que_barra_ato_humano(colaborador, data, outro_dia=marca.timestamp, conferir_f6=True)
-                        if veto:
+                        if False:
                             return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [veto]}
                     dias_afetados.add(data)
```

### M99 — Apaga a relavra da célula de Trabalhou

Selo `app/ponto/tests/test_resolver_f1a.py:786`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -594,5 +594,5 @@
             if any(competencia_entregue(empresa_id, *comp) for comp in competencias):
                 for dia_turno in sorted(dias_de_turno):
-                    julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
+                    pass
                 for dia in competencias.values():
                     recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
```

### M100 — Apaga a relavra mensal de Trabalhou

Selo `app/ponto/tests/test_resolver_f1a.py:786`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -596,6 +596,5 @@
                     julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
                 for dia in competencias.values():
-                    recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                          ato_humano=True, no_atomic_do_ato=True)
+                    pass
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
```

### M101 — Retira a autorização avulsa do flip interno

Selo `app/ponto/tests/test_resolver_f1a.py:843`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -532,5 +532,5 @@
                     # HX-FLIP: escritor unico do tipo (ponto/services/flip_batida)
                     from ponto.services.flip_batida import flip_tipo
-                    opcoes_flip = {'ato_humano': True, 'dias_de_turno': dias_de_turno} if ato_humano else {}
+                    opcoes_flip = {}
                     okf, msgf = flip_tipo(b, request=request, autor=autor, motivo='veredito_celula trabalhou',
                                          acao_log='veredito_flip', **opcoes_flip)
```

### M102 — Retira a autorização da entrada do botão

Selo `app/ponto/tests/test_resolver_f1a.py:871`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3493,5 +3493,5 @@
         return _ra(request, ok=False, msg='Sem permissao para inverter batida.', volta_padrao='/ponto/espelho/')
     b = get_object_or_404(Batida, pk=batida_id)
-    ok, msg = flip_tipo(b, request=request, motivo=(request.POST.get('motivo') or '').strip(), ato_humano=True)
+    ok, msg = flip_tipo(b, request=request, motivo=(request.POST.get('motivo') or '').strip(), ato_humano=False)
     return _ra(request, ok=ok, msg=msg, volta_padrao='/ponto/espelho/',
                parametros_volta={'colab': b.colaborador_id})
```

### M103 — Recoloca a guarda anterior no flip humano

Selo `app/ponto/tests/test_resolver_f1a.py:871`.

```diff
--- a/app/ponto/services/flip_batida.py
+++ b/app/ponto/services/flip_batida.py
@@ -54,5 +54,5 @@
         from ponto.services.fechamento import motivo_que_barra_ato_humano
 
-        _msg = motivo_que_barra_ato_humano(colab, data_turno, outro_dia=batida.timestamp, conferir_f6=True)
+        _msg = competencia_fechada(colab, batida.timestamp, data_turno=data_turno)
     else:
         _msg = competencia_fechada(colab, batida.timestamp, data_turno=data_turno)
```

### M104 — Apaga a relavra da célula após flip avulso

Selo `app/ponto/tests/test_resolver_f1a.py:871`.

```diff
--- a/app/ponto/services/flip_batida.py
+++ b/app/ponto/services/flip_batida.py
@@ -96,5 +96,5 @@
             if any(competencia_entregue(colab.empresa_id, *comp) for comp in competencias):
                 for dia in sorted(dias):
-                    julgar_celula(colab, dia, apply_=True, forcar=True, ato_humano=True)
+                    pass
                 for dia in competencias.values():
                     recalcular_por_evento(colab, dia, motivo=motivo or acao_log,
```

### M105 — Apaga o efeito mensal do flip

Selo `app/ponto/tests/test_resolver_f1a.py:871`.

```diff
--- a/app/ponto/services/flip_batida.py
+++ b/app/ponto/services/flip_batida.py
@@ -98,6 +98,5 @@
                     julgar_celula(colab, dia, apply_=True, forcar=True, ato_humano=True)
                 for dia in competencias.values():
-                    recalcular_por_evento(colab, dia, motivo=motivo or acao_log,
-                                          ato_humano=True, no_atomic_do_ato=True)
+                    pass
     return True, 'Batida %s invertida %s->%s.' % (hora, antes, novo)
 
```

### M106 — Abre a autorização do TXT para o lote de Trabalhou

Selo `app/ponto/tests/test_resolver_f1a.py:786`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3621,5 +3621,5 @@
         r = _vc(colaborador=colab, data=data, veredito=veredito, autor=request.user,
                 tipo_ausencia=(request.POST.get('tipo_ausencia') or None), request=request, motivo=motivo,
-                ato_humano=veredito == 'trabalhou' and len(datas) == 1)
+                ato_humano=veredito == 'trabalhou')
         if r['ok']:
             oks.append('%s: %s' % (data.strftime('%d/%m'), '; '.join(r['acoes']) or 'nada a escrever'))
```

### M107 — Abre automaticamente o flip legado

Selo `app/ponto/tests/test_resolver_f1a.py:871`.

```diff
--- a/app/ponto/services/flip_batida.py
+++ b/app/ponto/services/flip_batida.py
@@ -9,5 +9,5 @@
 
 def flip_tipo(batida, request=None, autor=None, motivo='', acao_log='flip_tipo_batida', causa='humano', *,
-              ato_humano=False, dias_de_turno=None):
+              ato_humano=True, dias_de_turno=None):
     """Inverte E<->S. Devolve (ok, msg). Batida retratada nao flipa.
 
```

### M108 — Perde o dia do turno no chokepoint

Selo `app/ponto/tests/test_resolver_f1a.py:786`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -548,5 +548,5 @@
                         gravada, err = registrar_batida(colaborador, nb.timestamp, nb.tipo, 'manual', autoridade_humana=True,
                                                         aprovada_por=autor, is_intervalo=nb.is_intervalo,
-                                                        data_turno=data if motivo is not None or ato_humano else None,
+                                                        data_turno=None,
                                                         **opcoes_ato)
                         if gravada is None:
```

### M109 — Retira a exigência de mensal síncrono em Trabalhou

Selo `app/ponto/tests/test_resolver_f1a.py:786`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -597,5 +597,5 @@
                 for dia in competencias.values():
                     recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                          ato_humano=True, no_atomic_do_ato=True)
+                                          ato_humano=True, no_atomic_do_ato=False)
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
```

### M110 — Retira a exigência de mensal síncrono no flip

Selo `app/ponto/tests/test_resolver_f1a.py:871`.

```diff
--- a/app/ponto/services/flip_batida.py
+++ b/app/ponto/services/flip_batida.py
@@ -99,5 +99,5 @@
                 for dia in competencias.values():
                     recalcular_por_evento(colab, dia, motivo=motivo or acao_log,
-                                          ato_humano=True, no_atomic_do_ato=True)
+                                          ato_humano=True, no_atomic_do_ato=False)
     return True, 'Batida %s invertida %s->%s.' % (hora, antes, novo)
 
```

## Estado da entrega

D31 segue para certificação. Central, vínculo geral e cobrança humana ainda precisam da construção de D22. A fatia permanece aberta. Certificação ORM, sombra, contagem dos 959 dias e pouso [nao verificado]. [nao verificado]

## 22/12 03:49 · sessao 9655bcb4bede · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado 2 | proximo: censar comps 09 a 12 e levar a medida à DIA-DA-BATIDA-JUIZ-UNICO | onde: app/ponto/motor_calculo_v2.py:556-559

## 1. Causa, alcance e bordas

**A cadeia está confirmada pelos dois casos do anexo x_1 e pelo código.**

- O pareador absorve a saída próxima ao marco de intervalo. `app/ponto/turnos.py:1363-1383`
- A recuperação O95 exige uma batida posterior, uma duração válida e respeito ao teto da jornada. `app/ponto/turnos.py:1151-1173`
- O motor omite o parâmetro `ultima_batida`, limitando o conhecimento do pareador às marcas recebidas. `app/ponto/motor_calculo_v2.py:556-559`
- A O142 entrega esse conhecimento histórico ao pareador utilizado por `turnos_do_colab`. `app/ponto/turnos.py:1864-1878,1958-1961,3220-3228`

Pelo anexo x_1, com decisões de HE vazias e feriado aplicável, o impacto dos dois casos é compatível com essa causa. `app/ponto/motor_calculo_v2.py:1629-1676,3568-3573`

| Colaborador | Dia | Horas realizadas | HE100 gravada | Minutos perdidos |
|---|---|---:|---:|---:|
| col43 | 20/11 | 3,9383475 | 0 | 236,30 |
| col924 | 20/11 | 7,3806394 | 3,1157722 | 255,89 |
| **Total** | | | | **492,19** |

Uma distinção importante é que a carga da competência 11 já inclui o dia 21/11. O defeito depende de a batida posterior estar fora da carga efetivamente entregue ao pareador. O anexo confirma batidas posteriores no histórico dos dois colaboradores. A data da primeira batida posterior está [nao verificado]. `app/ponto/janelas.py:9-33`, `app/ponto/services/fechamento.py:858-870`

| Alcance | Resultado |
|---|---|
| Dia normal | Sim. O pareamento antecede a classificação de folga. `app/ponto/motor_calculo_v2.py:2663-2675,2794-2843` |
| Folga trabalhada e feriado | Sim. A recuperação BO-B percorre exclusivamente `resultado.periodos`, deixando `periodos_ft` de fora. `app/ponto/motor_calculo_v2.py:2841-2868` |
| Noturno | Sim. O período aberto pode impedir o cálculo do adicional noturno. `app/ponto/motor_calculo_v2.py:3564-3592` |
| Borda interna de vínculo | Sim. Cada fatia recebe seus próprios dias e margens. `app/ponto/services/fechamento.py:278-333,393-418` |
| Último dia do contrato | A cura funciona se houver batida posterior apurável. Na ausência dessa batida, a O95 conserva o aberto, inclusive após o desligamento. `app/ponto/turnos.py:1155-1173`, `app/colaboradores/services/desligamento.py:224-253` |

Nos dias normais, BO-B pode recuperar minutos trabalhados e conservar o rótulo de aberto. Portanto, o censo precisa medir o efeito financeiro efetivo da cura em cada pessoa-dia. `app/ponto/motor_calculo_v2.py:2841-2923`

## 2. Quem consome o período aberto

| Consumidor | Comportamento atual | Fonte |
|---|---|---|
| Mensal | Soma as rubricas apuradas e conta `turnos_abertos`, inclusive os de folga. | `app/ponto/services/fechamento.py:1215-1251,1272-1278` |
| DiaPago | Cria a linha diária, inclusive quando os minutos do período são zero. | `app/ponto/services/dia_pago.py:191-211,249-283` |
| Oráculo | Recebe a geometria do motor. Par sem saída marca o dia como ímpar e deixa de somar seus minutos. | `app/ponto/services/fechamento.py:1500-1532`, `app/ponto/calculador/nucleo.py:142-148` |
| Prontidão | Usa realizado e abono da grade sobre o previsto. Pode estar satisfeita apesar da perda financeira. | `app/folha/export.py:329-339,1249-1258` |
| Espelho/PDF | Apresenta os abertos e também lê os valores lavrados. | `app/ponto/services/espelho.py:371-385,634-637,841-847,1364-1380` |
| Pauta DP | Pode publicar a data em aberto entre os colaboradores elegíveis ao TXT. | `app/ponto/services/dias_em_aberto.py:77-85,109-129` |

**Há acusação, mas o bloqueio do TXT por essa causa específica é insuficiente.**

- `turno_aberto` integra as travas de aprovação. `app/folha/export.py:945-966`
- A elegibilidade ao TXT utiliza o veredito da célula para julgar `furo_espelho`. `app/folha/export.py:1096-1102,1487-1493`
- A testemunha `espelho_x_dia_pago` pode encontrar a diferença financeira. Ela e o contador `dias_em_aberto` ficam fora da soma das falhas bloqueantes. `app/folha/porta_export.py:75,101-125,623-627,713-724,763-780`

Consequentemente, mensal, DiaPago, oráculo e TXT podem concordar sobre um valor deficitário e permitir a exportação. A passagem efetiva dos dois colaboradores pelo TXT está [nao verificado]. `app/folha/export.py:1487-1493`, `app/folha/porta_export.py:713-780`

## 3. Menor sítio da cura

O sítio que já conhece o histórico inteiro é `_carregar_dias_das_batidas`. Ele entrega o instante da última batida a `_turnos_do_colab_puro`, que já utiliza `ultima_batida`. `app/ponto/turnos.py:3140-3165,3220-3228,1958-1961`

Para o caminho financeiro atual, proponho:

- **Provedor fora do motor:** `apurar_por_fatia`, que conhece o colaborador e pode obter a última batida apurável uma vez por apuração, preguiçosamente. `app/ponto/services/fechamento.py:167-169,224-226,342,413-418`
- **Entrega ao pareador:** `app/ponto/motor_calculo_v2.py:556-559`, acrescentando `ultima_batida` à chamada existente.

O parâmetro já aceita instante ou callable. O pareador permanece puro. `app/ponto/turnos.py:1131-1149,1177-1184`

**A entrega explícita nessa porta exige aval literal do Ronald.** Existe ainda a geometria auxiliar de `_turnos_do_juiz`, usada inclusive nas viradas de vínculo, cuja chamada também omite o fato histórico. A entrada única deverá garantir coerência entre ambas. `CLAUDE.md:123`, `app/ponto/motor_calculo_v2.py:971-998`, `app/ponto/turnos.py:1526-1544`

### Competência exportada

A sonda calcula em memória com `somente_leitura=True`, `lavrar_dias_pagos=False` e `calcular_devido=True`. `app/ponto/services/fechamento.py:648-672,744-757`

Reapurações posteriores em modo de escrita podem alterar mensal e DiaPago. A guarda da competência 09/2026 protege as empresas efetivamente exportadas. Nas demais entregues, a L-113 prevê preservação da fotografia TXT e Pauta DP com a diferença financeira. `app/ponto/services/fechamento.py:22-53,613-624,773-809,1371-1408,1547-1548`

A situação de exportação das competências examinadas está [nao verificado].

## 4. x_4 e a DIA-DA-BATIDA-JUIZ-UNICO

**O diff x_4 deixa intacta a causa dos dois casos.**

Ele torna obrigatória a atribuição do dia da jornada. Os dois períodos abertos demonstrados em x_1 já possuem dia atribuído. A geometria sem saída continua produzindo zero minuto naquele período para o núcleo do oráculo. `app/ponto/calculador/alimentacao.py:93-106,424-444`, `app/ponto/calculador/nucleo.py:119-148`

A cura pertence à **DIA-DA-BATIDA-JUIZ-UNICO**. O corte dessa obra já identifica a divergência entre as entradas do juiz de turno nas bordas de competência. `app/docs/CORTES.md:868-873`

O aval de 21/12 restringe as alterações no motor aos 14 sítios nomeados. A inclusão do fato histórico na linha 558 precisa estar expressamente contemplada. `app/docs/CORTES.md:941`, `CLAUDE.md:123`

## 5. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **(1) Já faz ou é produção?** | Defeito de cálculo reproduzido em x_1, na porta financeira do pareador. `CLAUDE.md:260-262`, `app/ponto/motor_calculo_v2.py:556-559` |
| **(2) Quanto afeta?** | Dois colaboradores identificados, 492,19 minutos somados. O censo restrito de x_1 encontra quatro dias dessa classe causal na comp 11. Frota completa, pessoas distintas nesses quatro dias, demais competências e dinheiro exportado [nao verificado]. `CLAUDE.md:263-269` |
| **(3) Cabe em saída existente?** | Caso na bateria do motor v3 e lista ao DP se forem menos de dez colaboradores e sem dinheiro errado exportado. `CLAUDE.md:268-272` |
| **(4) Depende de juiz em obra?** | Sim. Destino em fatia k/N da DIA-DA-BATIDA-JUIZ-UNICO. `CLAUDE.md:273-276`, `app/docs/CORTES.md:868-873` |
| **(5) Apetite?** | Proposto **uma fatia, uma volta**, casos de origem como portão e DIFF das comps 10, 11 e 12. Estourado o teto, reduzir ao que cabe ou encerrar pela saída do item 3. `CLAUDE.md:277-283`, `app/docs/CORTES.md:941` |

`CASO-DE-ORIGEM: col43, 20/11/2026, comp 11 -> 3,9383475 h HE100 feriado; col924, 20/11/2026, comp 11 -> 7,380639444444445 h HE100 feriado.`

Valores esperados pela regra, a partir de x_1. Replay após a cura [nao verificado]. `CLAUDE.md:46-49`, `app/docs/LEIS.md:117,120`

## 6. Sonda SELECT

A sonda abaixo compara duas apurações reais, com a mesma carga, parâmetros, momento de apuração e resolução de fatias. Na segunda, fornece exclusivamente `ultima_batida` à porta financeira.

Os minutos perdidos representam a diferença de trabalho apurado. As rubricas são classificadas pelo `particionar_ft` e pelo cálculo real de dobra. Isso permite contar também os casos de geometria corrigida cujo trabalhado já tenha sido recuperado por BO-B. `app/ponto/services/fechamento.py:1222-1251`, `app/ponto/calculador/regras.py:398-455`, `app/ponto/services/dia_pago.py:139-157`, `app/ponto/motor_calculo_v2.py:2841-2923`

```python
from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from io import StringIO
from unittest.mock import patch
import logging
import re

from django.db import connections
from django.utils import timezone

from ponto import motor_calculo_v2 as m
from ponto import turnos as t
from ponto.calculador import regras
from ponto.janelas import (
    janela_fechamento,
    limites_das_batidas_da_apuracao,
)
from ponto.services import fechamento as f
from ponto.services.dia_pago import dobra_da_folga_feriado


ANO = 2026
MESES = (9, 10, 11, 12)
EPS = 0.000001


class EscritaProibida(BaseException):
    pass


def somente_select(execute, sql, params, many, context):
    texto = sql.lstrip().upper()

    if (
        not re.match(r"SELECT\b", texto)
        or re.search(
            r"\bFOR\s+(UPDATE|SHARE|NO KEY UPDATE|KEY SHARE)\b",
            texto,
        )
        or re.search(r"\bINTO\b", texto)
    ):
        raise EscritaProibida()

    return execute(sql, params, many, context)


def rubricas_por_dia(c, mes, ap):
    # fechamento.py:1222-1251
    # dia_pago.py:191-211,249-283
    r = ap.resultado
    certa, feriado, comum = regras.particionar_ft(
        c, r, ap.contexto_por_periodo_ft, {},
        competencia=(ANO, mes),
    )

    dias = defaultdict(Counter)

    def somar(p, rubrica, minutos, noturno):
        d = r.dia_da_jornada[id(p)]
        dias[d]["trabalhado"] += p.minutos_trabalhados
        dias[d][rubrica] += minutos
        dias[d]["noturno"] += noturno

    for p in r.periodos:
        somar(
            p, "normais",
            p.minutos_trabalhados,
            p.minutos_noturnos_legais,
        )
        d = r.dia_da_jornada[id(p)]
        dias[d]["feriado"] += p.minutos_extra_100_feriado
        dias[d]["he_noturna"] += (
            p.minutos_extra_50_noturna
            + p.minutos_extra_100_noturna
        )

    for p in comum:
        somar(
            p, "normais",
            p.minutos_trabalhados,
            p.minutos_noturnos_legais,
        )

    for p in certa:
        somar(
            p, "folga_trabalhada",
            p.minutos_trabalhados,
            p.minutos_noturnos_legais,
        )

    for ff, he, noturna in dobra_da_folga_feriado(
        feriado, r.dia_da_jornada
    ):
        somar(ff.periodo, "feriado", he, ff.minutos_noturnos_legais)
        d = r.dia_da_jornada[id(ff.periodo)]
        dias[d]["he_noturna"] += noturna

    return dias


def replay(c, mes, ultima, corrigir, agora):
    ap_real = f.apurar_por_fatia
    turn_real = m.turnos_via_autoridade
    parear_real = t.parear_turnos

    apuracao = None
    fatia_por_motor = {}
    carga_fatia = {}
    carga_comp = set()
    dias_por_entrada = defaultdict(set)
    abertos = set()
    fechados = set()

    def ap(colab, ini, fim, batidas, escalas,
           celulas, montar_motor, **kw):

        nonlocal apuracao
        carga_comp.update(b.pk for b in batidas)

        def montar(esc, a, z):
            motor = montar_motor(esc, a, z)
            fatia = (esc.pk, a, z)
            fatia_por_motor[id(motor)] = fatia

            calcular_real = motor.calcular_mes

            def calcular(bs, *args, **kwargs):
                carga_fatia[fatia] = {b.pk for b in bs}
                r = calcular_real(bs, *args, **kwargs)

                for p in r.periodos + r.periodos_ft:
                    chave = (fatia, m.localizar(p.entrada))
                    dias_por_entrada[chave].add(
                        r.dia_da_jornada[id(p)]
                    )

                return r

            motor.calcular_mes = calcular
            return motor

        apuracao = ap_real(
            colab, ini, fim, batidas, escalas,
            celulas, montar, **kw,
        )
        return apuracao

    def turn(motor, batidas):
        fatia = fatia_por_motor.get(id(motor))

        if fatia is None:
            return turn_real(motor, batidas)

        def parear_com_fato(bs, *args, **kw):
            # motor_calculo_v2.py:556-559
            if bs is batidas:
                kw["ultima_batida"] = ultima
            return parear_real(bs, *args, **kw)

        if corrigir:
            with patch.object(t, "parear_turnos", parear_com_fato):
                turnos = turn_real(motor, batidas)
        else:
            turnos = turn_real(motor, batidas)

        for x in turnos:
            if x.entrada is None:
                continue

            entrada = m.localizar(x.entrada.timestamp)

            if x.saida is not None and not x.aberto:
                fechados.add((
                    fatia, entrada,
                    m.localizar(x.saida.timestamp),
                ))
                continue

            last = x.batidas[-1] if x.batidas else None

            # turnos.py:1151-1173
            if (
                x.aberto
                and x.saida is None
                and last is not None
                and last.tipo == "S"
                and getattr(last, "_intra_dur", False)
                and ultima > last.timestamp
            ):
                abertos.add((
                    fatia, entrada,
                    m.localizar(last.timestamp),
                ))

        return turnos

    with (
        patch.object(f, "apurar_por_fatia", ap),
        patch.object(m, "turnos_via_autoridade", turn),
    ):
        f.recalcular_fechamento_mes(
            mes, ANO,
            colaborador_ids=[c.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=agora,
        )

    if apuracao is None:
        raise RuntimeError("apuracao ausente")

    rubricas = (
        rubricas_por_dia(c, mes, apuracao)
        if abertos or corrigir else {}
    )

    return {
        "abertos": abertos,
        "fechados": fechados,
        "dias": dias_por_entrada,
        "rubricas": rubricas,
        "carga_comp": carga_comp,
        "carga_fatia": carga_fatia,
    }


def motivo_borda(c, fatia, saida, limite, base):
    # janelas.py:12-19
    # fechamento.py:393-418,858-870
    posterior = (
        t.batidas_apuraveis(c)
        .filter(timestamp__gt=saida)
        .order_by("timestamp", "pk")
        .values_list("pk", "timestamp")
        .first()
    )

    if posterior is None:
        raise RuntimeError("fato posterior desapareceu")

    pk, instante = posterior

    if instante > limite:
        return "fim_competencia"

    if (
        pk in base["carga_comp"]
        and pk not in base["carga_fatia"][fatia]
    ):
        return "borda_vinculo"

    return "outro"


def sondar(c, mes, agora):
    ini, fim = janela_fechamento(mes, ANO, c.empresa)
    _, limite = limites_das_batidas_da_apuracao(ini, fim)

    ultima = (
        t.batidas_apuraveis(c)
        .order_by("-timestamp", "-pk")
        .values_list("timestamp", flat=True)
        .first()
    )

    if ultima is None:
        return []

    base = replay(c, mes, ultima, False, agora)

    if not base["abertos"]:
        return []

    cura = replay(c, mes, ultima, True, agora)
    casos = defaultdict(set)

    # Mesmo vínculo/fatia, entrada e saída que foi absorvida.
    confirmados = base["abertos"] & cura["fechados"]

    for fatia, entrada, saida in sorted(confirmados):
        chave = (fatia, entrada)

        # Dia efetivamente atribuído pelo motor.
        dias = (
            base["dias"].get(chave, set())
            | cura["dias"].get(chave, set())
        )

        for dia in sorted(dias):
            motivo = motivo_borda(
                c, fatia, saida, limite, base,
            )
            casos[dia].add(motivo)

    linhas = []

    for dia in sorted(casos):
        antes = base["rubricas"].get(dia, Counter())
        depois = cura["rubricas"].get(dia, Counter())

        campos = (
            "normais",
            "feriado",
            "folga_trabalhada",
            "noturno",
            "he_noturna",
        )

        deltas = {
            campo: depois[campo] - antes[campo]
            for campo in campos
        }

        minutos = max(
            0.0,
            depois["trabalhado"] - antes["trabalhado"],
        )

        rubricas = sorted(
            campo for campo in campos[:4]
            if abs(deltas[campo]) > EPS
        )

        if abs(deltas["he_noturna"]) > EPS:
            rubricas = sorted(set(rubricas) | {"noturno"})

        linhas.append((
            dia,
            minutos,
            ",".join(rubricas) or "sem_delta",
            ",".join(sorted(casos[dia])),
            deltas,
        ))

    return linhas


def main():
    agora = timezone.now()
    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)

    try:
        with ExitStack() as guardas:
            for alias in sorted(connections):
                guardas.enter_context(
                    connections[alias].execute_wrapper(
                        somente_select
                    )
                )

            # Universo real do fechamento, sem seleção de alvos.
            # fechamento.py:505-566
            for mes in MESES:
                pessoas = set()
                pessoas_com_delta = set()
                dias = 0
                minutos = 0.0
                erros = 0

                frota = (
                    f.universo_da_competencia(mes, ANO)
                    .select_related("empresa")
                    .order_by("pk")
                )

                for c in frota.iterator():
                    try:
                        with (
                            redirect_stdout(StringIO()),
                            redirect_stderr(StringIO()),
                        ):
                            linhas = sondar(c, mes, agora)

                        for dia, min_perdidos, rubricas, motivo, ds in linhas:
                            pessoas.add(c.pk)
                            dias += 1
                            minutos += min_perdidos

                            if rubricas != "sem_delta":
                                pessoas_com_delta.add(c.pk)

                            print(
                                "DIA", f"{mes:02d}", dia, c.pk,
                                f"min_perdidos={min_perdidos:.6f}",
                                f"rubricas={rubricas}",
                                f"borda={motivo}",
                                "delta_min=" + str({
                                    k: round(v, 6)
                                    for k, v in ds.items()
                                }),
                            )

                    except (Exception, EscritaProibida) as exc:
                        erros += 1
                        print(
                            "ERRO", f"{mes:02d}",
                            c.pk, type(exc).__name__,
                        )

                print(
                    "TOTAL", f"{mes:02d}",
                    "pessoas", len(pessoas),
                    "pessoas_com_delta", len(pessoas_com_delta),
            

[truncado em 20000 de 21055 caracteres]

## 22/12 03:49 · sessao f2f17b25f8b2 · - · - · origem=Ronald (tmux)

RESUMO: achado 1 | proximo: executar sonda da frota 09–12 e encaminhar a cura como fatia da DIA | onde: app/ponto/motor_calculo_v2.py:556-559

## 1. Cadeia causal

**Confirmada, com ressalvas de alcance.**

- A saída próxima ao marco de intervalo pode ser absorvida como pausa. A O95 recupera essa saída quando existe batida apurável posterior, respeitados o piso e o teto de duração da jornada. `app/ponto/turnos.py:1091-1173,1363-1383`
- A O142 entregou ao juiz dos turnos a última batida histórica. A porta do motor continua chamando o mesmo pareador sem esse argumento. `app/ponto/turnos.py:1958-1961,3224-3225`, `app/ponto/motor_calculo_v2.py:556-559`
- O defeito antecede o julgamento de folga e feriado. Portanto, pode atingir dias normais, folgas trabalhadas e jornadas noturnas. `app/ponto/motor_calculo_v2.py:2663-2843`

Há uma diferença importante para o dinheiro. A recuperação BO-B consegue salvar minutos de pares fechados dentro dos períodos comuns abertos. Ela percorre exclusivamente `resultado.periodos`, deixando de fora `resultado.periodos_ft`. Assim, a perda geométrica pode existir sem perda integral das horas normais. `app/ponto/motor_calculo_v2.py:2844-2925`

| Situação | Alcançada pelo defeito? | Fonte |
|---|---|---|
| Último dia da competência | Sim, quando a posterior fica fora do recorte. | `app/ponto/janelas.py:9-33` |
| Borda de vínculo dentro da competência | Sim, quando o recorte da fatia exclui a posterior. | `app/ponto/services/fechamento.py:278-333,393-418` |
| Último dia de contrato com posterior apurável | Pode ocorrer. | `app/ponto/turnos.py:1155-1173` |
| Último dia de contrato sem posterior apurável | A O95 mantém o turno aberto. | `app/ponto/turnos.py:1155-1173` |

**Precisão sobre o corte 21.** A carga alcança o dia 21/11 às 23:59:59. O x_1 comprova a existência de batida histórica posterior à última da fatia. A existência de batida especificamente em 21/11 está [nao verificado]. `app/ponto/janelas.py:9-33`, `app/ponto/services/fechamento.py:858-870`

## 2. Quem lê e quem acusa

| Leitor | Consequência |
|---|---|
| Mensal | Soma as rubricas e conta períodos abertos, inclusive os de folga trabalhada, ressalvada a sobra vinculada à entrada. `app/ponto/services/fechamento.py:1215-1251,1272-1278` |
| DiaPago | Recebe o período com duração zero e pode lavrar o dia zerado. `app/ponto/services/dia_pago.py:191-210,249-283` |
| Oráculo | Recebe a geometria do motor. Pode reproduzir a mesma perda e concordar integralmente com o motor. `app/ponto/services/fechamento.py:1493-1532`, `app/ponto/calculador/alimentacao.py:89-108` |
| Prontidão | Lê o realizado da ata limitado ao previsto. A perda financeira em folga pode passar despercebida. `app/folha/export.py:1248-1283`, `app/ponto/services/dia_pago.py:414-434` |
| Aprovação | Acusa `turno_aberto` pelo contador mensal. `app/folha/export.py:945-965` |
| TXT | A retenção consulta os vereditos da célula. Os argumentos `turnos_abertos` e `inconsistencias` são ignorados nesse julgamento. `app/folha/export.py:1467-1493` |
| Porta do TXT | Publica `dias_em_aberto` e divergências entre espelho e DiaPago, excluindo essas medidas do contador de falhas bloqueantes. `app/folha/porta_export.py:713-727,762-780` |
| Espelho | Publica abertos, realizado do juiz e pago da lavratura. O mensal com contador zerado pode suprimir os candidatos abertos. `app/ponto/services/espelho.py:362-386,830-854,1373-1380` |
| Pauta DP | Pode emitir pauta dos dias abertos dos elegíveis ao TXT, respeitando os dias já decididos e as demais condições da lista. `app/ponto/services/dias_em_aberto.py:104-131`, `app/pautas/management/commands/pauta_dia_em_aberto.py:96-108,137-145` |

**Conclusão:** há acusação possível no mensal, aprovação, espelho e pauta. O período aberto, por si só, pode atravessar a emissão do TXT. `app/folha/export.py:1487-1493`, `app/folha/views.py:198-239`

O estado desses portões para col43 e col924 em particular está [nao verificado].

## 3. Menor sítio da cura

O sítio que já conhece o histórico é `_carregar_dias_das_batidas`. Ele entrega a última batida à função `_turnos_do_colab_puro`, que alimenta `ultima_batida` no pareador. `app/ponto/turnos.py:3224-3225,1958-1961`

No caminho do dinheiro, a menor porta comum ao escritor e ao espelho é `apurar_por_fatia`. Ela possui o colaborador e pode alimentar um provedor preguiçoso da última batida apurável, compartilhado pelas fatias. Atualmente recebe o histórico recortado. `app/ponto/services/fechamento.py:167,252-256,393-418,991-993`, `app/ponto/services/espelho.py:1223-1228`

**A passagem explícita do fato exige alcançar a zona inviolável em `app/ponto/motor_calculo_v2.py:556-559`.** A porta auxiliar de atribuição do dia também precisa receber a mesma alimentação, em `app/ponto/motor_calculo_v2.py:986` e `app/ponto/turnos.py:1526-1544`.

O pareador já aceita valor ou callable em `ultima_batida`. A consulta pertence ao chamador que conhece o colaborador. `app/ponto/turnos.py:1131-1159,1177-1179`

### Competência exportada

- A sonda em modo `somente_leitura=True`, `lavrar_dias_pagos=False`, `calcular_devido=True` deriva os valores em memória. `app/ponto/services/fechamento.py:648-672,744-810`
- Um recálculo posterior em modo de escrita pode alterar mensal e DiaPago de competências exportadas e gerar Pauta DP pela diferença. `app/ponto/services/fechamento.py:699-717,1378-1532,1547-1549`
- A guarda específica da competência 09 veta a escrita nas empresas efetivamente abrangidas. `app/ponto/services/fechamento.py:22-46,771-780`

O estado efetivo de exportação das empresas está [nao verificado].

## 4. DIA-DA-BATIDA-JUIZ-UNICO

O anexo x_4 foi fornecido vazio. O efeito do diff em voo está [nao verificado].

Na cópia examinada, o tratamento da virada de vínculo já existe, mas a omissão de `ultima_batida` permanece. `app/ponto/services/fechamento.py:348-418`, `app/ponto/motor_calculo_v2.py:556-559`

**A cura pertence à DIA como fatia k/N.** O corte MOTOR-VIRA-FATIA-V4 identifica expressamente a borda da competência como problema de alimentação do mesmo juiz e determina a entrada única antes dos 14 sítios do motor. `app/docs/CORTES.md:868-875`

## 5. ENTRADA-DE-OBRA

**(1) Já faz ou é produção?** Erro de alimentação do pareador pelo motor. `app/ponto/motor_calculo_v2.py:556-559`

**(2) Quanto afeta?** O x_1 demonstra os seguintes dois casos na competência 11.

| ID | Dia | Gravado | Pela regra | Perdidos |
|---|---|---:|---:|---:|
| 43 | 20/11 | 0 h | 3,938348 h | 236,300850 min |
| 924 | 20/11 | 3,115772 h | 7,380639 h | 255,892033 min |
| **Total** | | | | **492,192883 min** |

Valores derivados do x_1 fornecido, cuja classificação é compatível com `app/ponto/services/fechamento.py:1222-1242`.

O censo restrito do x_1 conta quatro pessoa-dias com essa combinação de causas na competência 11. O alcance na frota inteira, as pessoas distintas e o dinheiro errado já exportado estão [nao verificado]. O limiar de entrada exige essa medição. `CLAUDE.md:264-270`

**(3) Cabe em saída existente?** Lista ao DP para os casos pendentes e casos de origem na bateria do motor v3. A decisão depende do resultado da estratificação. `CLAUDE.md:270-273`, `app/docs/CORTES.md:872`

**(4) Depende de juiz em obra?** Sim. Fatia da DIA-DA-BATIDA-JUIZ-UNICO. `CLAUDE.md:274-276`, `app/docs/CORTES.md:868-875`

**(5) Teto proposto:** uma fatia, uma volta. RED pela porta real do dinheiro, cobrindo os casos de origem, dia normal, borda de vínculo e ausência de posterior no último dia de contrato. Se exceder o teto, aplicar a saída prevista na entrada de obra. `CLAUDE.md:277-283`, `app/docs/CORTES.md:941`, `app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:58-111`

**CASO-DE-ORIGEM:** col43 20/11/2026, comp 11 → 3,9383475 h HE100 feriado; col924 20/11/2026, comp 11 → 7,380639444444445 h HE100 feriado. Valores do x_1, pela regra de feriado aplicável e ausência de recusa informada. `app/docs/LEIS.md:117,120`, `app/ponto/motor_calculo_v2.py:1649-1655`, `CLAUDE.md:46-49`

## 6. Sonda SELECT

A sonda percorre o universo real do escritor, por competência e ID crescentes. Compara duas derivações independentes, introduzindo `ultima_batida` exclusivamente na chamada real do pareador pela porta do motor. `app/ponto/services/fechamento.py:505-568,648-672`, `app/ponto/motor_calculo_v2.py:506-559`

A seleção dos casos exige a mesma entrada, a mesma saída absorvida, o mesmo recorte e o fechamento obtido com o fato histórico. Os minutos perdidos correspondem à diferença positiva de trabalhado apurado. As rubricas recebem suas diferenças próprias, inclusive quando a recuperação BO-B já salvou o trabalhado. `app/ponto/turnos.py:1151-1173`, `app/ponto/motor_calculo_v2.py:2844-2925`, `app/ponto/calculador/regras.py:398-455`

Execução da sonda [nao verificado].

```python
from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from unittest.mock import patch
import io
import logging
import re

from django.db import connections
from django.utils import timezone

from ponto import motor_calculo_v2 as m
from ponto import turnos as t
from ponto.calculador import regras
from ponto.janelas import janela_fechamento
from ponto.services import fechamento as f
from ponto.services.dia_pago import dobra_da_folga_feriado

ANO = 2026
MESES = (9, 10, 11, 12)
RUBRICAS = ("normais", "feriado", "folga_trabalhada", "noturno")
EPS = 1e-6


class EscritaProibida(BaseException):
    pass


def somente_select(execute, sql, params, many, context):
    texto = sql.lstrip().upper()
    if not texto.startswith("SELECT ") or re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b",
        texto,
    ):
        raise EscritaProibida()
    return execute(sql, params, many, context)


def periodos(r):
    return list(r.periodos) + list(r.periodos_ft)


def replay(cid, mes, ultima, corrigido, agora):
    geometria = {}
    resultados = {}
    apuracao = {}
    ativo = []

    ap_real = f.apurar_por_fatia
    calc_real = m.MotorBase.calcular_mes
    turn_real = m.turnos_via_autoridade
    parear_real = t.parear_turnos

    def ap(colab, ini, fim, batidas, escalas, celulas,
           montar_motor, **kw):
        apuracao["ultima_comp"] = max(
            (m.localizar(b.timestamp) for b in batidas),
            default=None,
        )
        a = ap_real(
            colab, ini, fim, batidas, escalas, celulas,
            montar_motor, **kw
        )
        apuracao["resultado"] = a
        return a

    def calcular(self, batidas, data_ini, data_fim,
                 tipo_escala=None, escala_colaborador=None,
                 colaborador_id=None):
        escopo = (
            getattr(escala_colaborador, "pk", None),
            data_ini, data_fim,
        )
        ultima_bruta = max(
            (m.localizar(b.timestamp) for b in batidas),
            default=None,
        )

        ativo.append((escopo, ultima_bruta))
        try:
            r = calc_real(
                self, batidas, data_ini, data_fim,
                tipo_escala=tipo_escala,
                escala_colaborador=escala_colaborador,
                colaborador_id=colaborador_id,
            )
        finally:
            ativo.pop()

        resultados[escopo] = r
        return r

    def turn(motor, batidas):
        if not ativo:
            return turn_real(motor, batidas)

        escopo, ultima_bruta = ativo[-1]

        def parear(bs, *args, **kw):
            bs = list(bs)
            recorte = tuple(sorted(
                m.localizar(b.timestamp) for b in bs
            ))

            if corrigido:
                kw["ultima_batida"] = ultima

            ts = parear_real(bs, *args, **kw)

            for x in ts:
                if x.entrada is None or not x.batidas:
                    continue

                last = x.batidas[-1]

                if corrigido:
                    if x.aberto or x.saida is None:
                        continue
                    z = m.localizar(x.saida.timestamp)
                else:
                    if not (
                        x.aberto
                        and x.saida is None
                        and last.tipo == "S"
                        and getattr(last, "_intra_dur", False)
                    ):
                        continue

                    z = m.localizar(last.timestamp)
                    if ultima is None or ultima <= z:
                        continue

                chave = (
                    escopo, recorte, x.data_turno,
                    m.localizar(x.entrada.timestamp), z,
                )
                geometria[chave] = ultima_bruta

            return ts

        with patch.object(t, "parear_turnos", parear):
            return turn_real(motor, batidas)

        # A chamada real continua decidindo os marcos,
        # a ata e os limites de duração.

    with (
        patch.object(f, "apurar_por_fatia", ap),
        patch.object(m.MotorBase, "calcular_mes", calcular),
        patch.object(m, "turnos_via_autoridade", turn),
    ):
        f.recalcular_fechamento_mes(
            mes, ANO,
            colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=agora,
        )

    return geometria, resultados, apuracao


def valores_por_dia(colab, mes, passada):
    _, resultados, dados = passada
    a = dados["resultado"]
    r = a.resultado
    mapa = r.dia_da_jornada
    valores = defaultdict(Counter)

    certa, feriado, comum = regras.particionar_ft(
        colab, r, a.contexto_por_periodo_ft, {},
        competencia=(ANO, mes),
    )

    # Mesma composição das rubricas de DiaPago.
    # ponto/services/dia_pago.py:191-283
    def somar(p, rubrica, noturno, dobra=0):
        v = valores[mapa[id(p)]]
        trab = p.minutos_trabalhados or 0

        v["trabalhado"] += trab
        v[rubrica] += dobra if rubrica == "feriado" else trab
        v["noturno"] += noturno or 0

    for p in r.periodos:
        somar(p, "normais", p.minutos_noturnos_legais)
        valores[mapa[id(p)]]["feriado"] += (
            p.minutos_extra_100_feriado or 0
        )

    for p in certa:
        somar(p, "folga_trabalhada", p.minutos_noturnos_legais)

    for p in comum:
        somar(p, "normais", p.minutos_noturnos_legais)

    for ff, he, _ in dobra_da_folga_feriado(feriado, mapa):
        somar(ff.periodo, "feriado", ff.minutos_noturnos_legais, he)

    # O85: horas dos dias sem vínculo coberto entram
    # diretamente em trabalhadas.
    # ponto/services/fechamento.py:1070-1083
    for (ec_id, ini, fim), ro in resultados.items():
        if ec_id is not None:
            continue

        for p in periodos(ro):
            dia = m.localizar(p.entrada).date()
            if ini <= dia <= fim and dia not in a.dias_cobertos:
                trab = p.minutos_trabalhados or 0
                valores[dia]["trabalhado"] += trab
                valores[dia]["normais"] += trab

    return valores


def candidatos(base, cura, ini_comp, fim_comp):
    abertos, rb, dados = base
    fechados, rc, _ = cura

    dias = defaultdict(set)

    for chave in sorted(
        abertos.keys() & fechados.keys(),
        key=lambda k: (k[2], k[3], k[4], k[0][0] or 0),
    ):
        escopo, recorte, dia_turno, entrada, saida = chave
        ec_id, ini_fatia, fim_fatia = escopo

        dia = dia_turno

        if ec_id is None:
            dia = entrada.date()
            if dia in dados["resultado"].dias_cobertos:
                continue
        else:
            # Preferência pelo dia publicado pelo motor. [nao verificado]
            encontrados = []
            for resultados in (rc, rb):
                r = resultados.get(escopo)
                if r is None:
                    continue
                for p in periodos(r):
                    if m.localizar(p.entrada) == entrada and (
                        p.saida is None
                        or m.localizar(p.saida) == saida
                    ):
                        encontrados.append(
                            r.dia_da_jornada[id(p)]
                        )

            if encontrados:
                dia = encontrados[0]

        if not (
            ini_comp <= dia <= fim_comp
            and ini_fatia <= dia <= fim_fatia
        ):
            continue

        ultima_comp = dados["ultima_comp"]
        ultima_bruta = abertos[chave]

        if ultima_bruta and ultima_bruta > saida:
            motivo = "outro"
        elif ultima_comp and ultima_comp <= saida:
            motivo = "fim_da_competencia"
        elif ultima_comp and ultima_comp > saida:
            motivo = "borda_de_vinculo"
        else:
            motivo = "outro"

        dias[dia].add(motivo)

    return dias


def main():
    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    agora = timezone.now()

    try:
        with ExitStack() as guardas:
            for alias in sorted(connections):
                guardas.enter_context(
                    connections[alias].execute_wrapper(
                        somente_select
                    )
                )

            for mes in MESES:
                pessoas = set()
                total_dias = 0
                total_minutos = 0.0
                erros = 0

                frota = f.universo_da_competencia(
                    mes, ANO
                ).select_related("empresa").order_by("pk")

                for colab in frota.iterator():
                    cid = colab.pk

                    try:
                        ini, fim = janela_fechamento(
                            mes, ANO, colab.empresa
                        )

                        ultima = (
                            t.batidas_apuraveis(colab)
                            .order_by("-timestamp", "-pk")
                            .values_list("timestamp", flat=True)
                            .first()
                        )

                        if ultima is None:
                            continue

                        ultima = m.localizar(ultima)

                        # Suprime eventual saída nominal dos serviços.
                        with (
                            redirect_stdout(io.StringIO()),
                            redirect_stderr(io.StringIO()),
                        ):
                            base = replay(
                                cid, mes, ultima, False, agora
                            )

                            if not base[0]:
                                continue

                            cura = replay(
                                cid, mes, ultima, True, agora
                            )

                            afetados = candidatos(
                                base, cura, ini, fim
                            )

                            if not afetados:
                                continue

                            antes = valores_por_dia(
                                colab, mes, base
                            )
                            depois = valores_por_dia(
                                colab, mes, cura
                            )

                        for dia in sorted(afetados):
                            delta = {
                                rubrica: depois[dia][rubrica]
                                - antes[dia][rubrica]
                                for rubrica in RUBRICAS
                            }

                            perdidos = max(
                                0.0,
                                depois[dia]["trabalhado"]
                                - antes[dia]["trabalhado"],
                            )

                            rubricas = ",".join(
                                f"{nome}={delta[nome]:+.6f}"
                                for nome in RUBRICAS
                  

[truncado em 20000 de 21847 caracteres]

## 22/12 03:46 · sessao b1956c7bb309 · - · - · origem=Ronald (tmux)

1. **A cadeia está confirmada**, com duas ressalvas. A margem da competência inclui o dia seguinte, portanto o defeito aparece quando a batida posterior ficou efetivamente fora das marcas fornecidas ao pareador. A recuperação exige saída absorvida, batida posterior, duração válida e respeito ao teto da jornada. `app/ponto/janelas.py:9-33`, `app/ponto/turnos.py:1151-1173`, `app/ponto/services/fechamento.py:858-870`

   A geometria é julgada antes da classificação de folga. Dias normais também podem ficar abertos, mas BO-B pode creditar os pares fechados em `resultado.periodos`, mantendo o período aberto. A recuperação não percorre `periodos_ft`. `app/ponto/motor_calculo_v2.py:2664-2675,2794-2843,2863-2923`

   A borda interna de vínculo também pode apresentar a condição, pois as batidas são recortadas pelos dias da fatia e respectivas margens. `app/ponto/services/fechamento.py:278-333,393-418`

   No último dia do contrato, se houve batida posterior apurável, a mesma cura pode funcionar. Sem batida posterior, a O95 mantém o turno aberto. O ato de desligamento fecha vínculos e perguntas, mas a condição de fechamento da O95 permanece a existência de marca posterior. `app/colaboradores/services/desligamento.py:224-253`, `app/ponto/turnos.py:1155-1173`

2. **Local mínimo da cura no caminho financeiro:** `app/ponto/motor_calculo_v2.py:556-559`, repassando `ultima_batida` ao `parear_turnos`. O parâmetro existente aceita um instante ou provedor preguiçoso. `app/ponto/turnos.py:1131-1149,1177-1184`

   O provedor deve vir de quem conhece o colaborador e pode carregar a última batida apurável uma vez por apuração, aproveitando o ponto de composição `apurar_por_fatia`. `app/ponto/services/fechamento.py:167-169,224-226,342,413-418`, `app/ponto/turnos.py:2992-3024`

   O juiz que já conhece o histórico completo está curado, mas seu resultado não alimenta diretamente a chamada financeira. `app/ponto/turnos.py:3140-3165,3220-3228,1958-1961`

   Há também a geometria auxiliar do motor, usada inclusive nas viradas de vigência, que chama `turnos_de_batidas` sem o fato histórico. Deve-se examinar sua coerência na mesma fatia de obra. `app/ponto/motor_calculo_v2.py:971-998`, `app/ponto/turnos.py:1526-1544`, `app/ponto/services/fechamento.py:349-383`

3. **Exportadas:** a sonda somente leitura sem lavratura calcula em memória. Pousar uma cura de código por si só não executa uma gravação, mas as reapurações subsequentes podem alterar mensal e DiaPago. A guarda da competência 09/2026 barra a escrita nas empresas que efetivamente exportaram. Para outras exportadas, a L-113 admite recálculo com preservação da fotografia TXT e Pauta DP quando os campos financeiros mudam. `app/ponto/services/fechamento.py:22-53,613-624,648-672,698-717,744-757,773-809,1371-1408,1441-1486,1547-1548`, `app/folha/models.py:143-162`

   A situação efetiva das competências e empresas no banco permanece [nao verificado].

## 22/12 03:46 · sessao 68b8bbd96f7f · - · - · origem=Ronald (tmux)

**Cadeia confirmada, com três ressalvas.**

- A absorção de saída perto do marco de intervalo independe da classificação do dia. O95 exige última batida do tipo S absorvida, posterior estrita no universo apurável, duração plausível e par não degenerado. `app/ponto/turnos.py:1141-1173,1363-1383`.
- A competência 11 com corte 21 inclui batidas até 21/11 às 23:59:59. O anexo demonstra que existe batida posterior fora da fatia, mas sua primeira ocorrência está [nao verificado]. `app/ponto/janelas.py:9-33`, `app/ponto/services/fechamento.py:868-870`.
- O defeito também pode ocorrer na borda interna de vínculo devido ao recorte da fatia. No último dia contratual sem marca apurável posterior, O95 continua corretamente em aberto. O crédito BO-B pode recuperar minutos trabalhados em períodos normais, mas exclui `periodos_ft`. A perda financeira generalizada exige medição. `app/ponto/services/fechamento.py:278-333,393-418`, `app/ponto/motor_calculo_v2.py:2844-2925`.

**Menor passagem da cura.** O carregador histórico já fornece a última marca a `_turnos_do_colab_puro`, que a entrega ao pareador. `app/ponto/turnos.py:3224-3225,1958-1961`. A porta comum do fechamento e espelho possui o colaborador, mas recebe batidas recortadas. Pode alimentar um provedor preguiçoso compartilhado pelas fatias, usando `batidas_apuraveis` e preservando a geometria. `app/ponto/services/fechamento.py:167,252-256,356,413,991-993`, `app/ponto/turnos.py:2992-3024`.

Para passagem explícita pelo parâmetro existente, o ponto indispensável sob aval é **`app/ponto/motor_calculo_v2.py:556-559`**. A porta auxiliar de atribuição do dia exige coerência também em `app/ponto/motor_calculo_v2.py:986` e `app/ponto/turnos.py:1526,1544`. O motor não possui hoje alimentação desse fato.

**Exportadas.** O modo `somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True` deriva em memória inclusive na 09 guardada. Em futura escrita, o código permite recálculo em exportadas e publica Pauta DP quando os campos mudam, preservando o TXT anterior. A guarda temporária da 09 veta escrita nas empresas que efetivamente exportaram. `app/ponto/services/fechamento.py:22-46,613-624,648-672,699-717,744-810,1371-1443,1547-1549`. A efetiva situação de exportação por empresa está [nao verificado].

## 22/12 03:45 · sessao f93397a49561 · - · - · origem=Ronald (tmux)

- **Mensal** soma rubricas dos períodos comuns e de folga. Também conta abertos nos dois grupos, exceto quando há sobra vinculada à entrada. `app/ponto/services/fechamento.py:1215-1251,1272-1278`, `app/ponto/juiz_dia_aberto.py:12-23`.
- **DiaPago** agrega os mesmos períodos, inclusive criando linha zerada. `app/ponto/services/dia_pago.py:191-210,249-283`.
- **Oráculo** recebe a geometria do motor e conserva o par aberto sem saída. A concordância monetária pode reproduzir a perda. `app/ponto/services/fechamento.py:1493-1532`, `app/ponto/calculador/alimentacao.py:89-108,129-133`.
- **Prontidão** usa a ata da célula, com realizado limitado ao previsto de cada dia de trabalho ou ausência. A perda monetária em folga pode passar despercebida. `app/folha/export.py:329-338,1248-1283`, `app/ponto/services/dia_pago.py:414-434`.
- **Aprovação** acusa `turno_aberto` pelo contador mensal. O gerador do TXT lê esse contador gravado para impedir o carimbo de aprovação. O colaborador continua elegível ao TXT quando passa pelos demais critérios. `app/folha/export.py:945-965`, `app/folha/views.py:198-219,235-239`.
- **Retenção do TXT** consulta a célula soberana e seus vereditos. Os argumentos `turnos_abertos` e `inconsistencias` são ignorados. `app/folha/export.py:1467-1493`, `app/escala/models.py:1927-1928`.
- **Porta dos leitores** publica `dias_em_aberto`, `espelho_x_dia_pago` e `fechamento_x_soma_dias_pagos`, excluídos do contador de falhas bloqueantes. Divergências monetárias entre as testemunhas efetivamente bloqueantes podem impedir emissão. `app/folha/porta_export.py:713-727,762-780`, `app/folha/views.py:161-166`.
- **Espelho** publica os períodos abertos nos dois grupos, o realizado do juiz dos turnos e o pago da lavratura. A contagem mensal gravada em zero veta os candidatos abertos. `app/ponto/services/espelho.py:362-386,632-637,830-854,1373-1380`, `app/relatorios/cartao_pela_celula.py:397-399`.
- **Pauta do DP** lê `datas_em_aberto` do cartão dos elegíveis ao TXT. A lista inclui turnos abertos, excluindo dias decididos, jornada em curso e candidatos vetados pelo mensal zerado. O comando emite pauta se houver passivo, respeitando a idempotência. `app/ponto/services/dias_em_aberto.py:104-131`, `app/ponto/services/dia_decidido.py:346-355`, `app/relatorios/cartao_pela_celula.py:472-476`, `app/pautas/management/commands/pauta_dia_em_aberto.py:96-108,137-145`.

**Conclusão:** há acusação possível no mensal, aprovação, espelho e pauta. O aberto por si só pode passar pelo TXT. Os estados reais desses portões para col43 e col924 são [nao verificado].

## 22/12 03:45 · sessao cd3eaea176b8 · - · - · origem=Ronald (tmux)

### Pergunta 2 — consumidores e portões

| Consumidor | Efeito |
|---|---|
| Mensal | Soma os minutos apurados nas respectivas rubricas e contabiliza períodos abertos comuns e de folga. `app/ponto/services/fechamento.py:1215-1251,1272-1278` |
| DiaPago | Cria a linha diária e soma os valores dos períodos, incluindo os zerados. `app/ponto/services/dia_pago.py:191-211,249-283` |
| Oráculo | Recebe a geometria do mesmo resultado, registra o par sem saída como ímpar e deixa de somar seus minutos. `app/ponto/services/fechamento.py:1500-1532`, `app/ponto/calculador/alimentacao.py:93-106,130-133`, `app/ponto/calculador/nucleo.py:142-148` |
| Prontidão | Usa realizado e abono da grade soberana divididos pelo previsto. Pode ficar satisfeita independentemente da perda de pagamento. `app/folha/export.py:329-339,1249-1258`, `app/ponto/services/dia_pago.py:399-434` |
| Espelho/PDF | Publica os períodos abertos elegíveis, mas apresenta o dinheiro lavrado e os totais mensais. `app/ponto/services/espelho.py:371-385,634-637,841-847,1364-1380`, `app/relatorios/cartao_pela_celula.py:48-70,98-107` |
| Pauta do DP | Consome as datas em aberto publicadas pelo cartão dos elegíveis ao TXT. Pode acusar a ocorrência como passivo do DP. `app/ponto/services/dias_em_aberto.py:77-85,109-129`, `app/pautas/management/commands/pauta_dia_em_aberto.py:89-103,137-144` |

**O período aberto tem trava de aprovação, mas pode trafegar no TXT.** `classificar_export` publica `turno_aberto` em `travas_aprovacao`, enquanto o portão individual `furo_espelho` depende dos vereditos acusadores da célula. `app/folha/export.py:945-972,1096-1102,1487-1493`, `app/escala/models.py:1927-1928`

A testemunha `espelho_x_dia_pago` pode detectar o dinheiro faltante ao recompor a autoridade com `fim+1`, mas permanece fora da soma de falhas bloqueantes. Também fica fora dessa soma o contador `dias_em_aberto`. `app/folha/porta_export.py:75,101-125,623-627,713-724,763-780`

A comparação tela/PDF inclui `turnos_abertos` e pode bloquear uma divergência. Entretanto, ambos leem o mesmo contador mensal gravado. `app/folha/porta_export.py:540-553,713-715`, `app/relatorios/cartao_pela_celula.py:48-70`, `app/relatorios/pdf_espelho.py:248`

A Pauta DP de correção de competência exportada publica pago × devido quando o recálculo modifica o gravado autorizado. `app/ponto/services/fechamento.py:613-624,1547-1548`, `app/chamados/services/passivo_validado.py:168-210`

A situação efetiva dos portões para col43 e col924 está [nao verificado]. O código permite que o erro passe com mensal, DiaPago, oráculo e TXT concordando sobre valores deficitários. `app/folha/export.py:1487-1493`, `app/folha/porta_export.py:713-780`.

## 22/12 03:45 · sessao 235b9129edc9 · - · - · origem=Ronald (tmux)

**4. x_4 não altera os dois casos de origem.** Ele torna obrigatória a atribuição do dia da jornada, enquanto os períodos abertos dos anexos já possuem esse dia. A saída ausente continua marcando o dia como ímpar, sem somar minutos. `app/ponto/calculador/alimentacao.py:95-106,129-133`, `app/ponto/calculador/nucleo.py:119-145`.

Nos demais casos com dia desconhecido, a nova recusa é capturada na lavratura do oráculo, isolada da lavratura do motor. `app/ponto/services/fechamento.py:1493-1496,1533-1545`.

A cura pertence à DIA-DA-BATIDA-JUIZ-UNICO. Sua entrada única já contempla a divergência entre os recortes das portas do juiz, inclusive borda de competência. O aval dos 14 sítios do motor é literal e limitado à substituição das derivações de dia existentes. `app/docs/CORTES.md:804-809,868-873,941`.

**5. ENTRADA-DE-OBRA**

1. Defeito de cálculo reproduzido no anexo x_1, compatível com `app/ponto/motor_calculo_v2.py:556-559` e `app/ponto/turnos.py:1155-1173`. `CLAUDE.md:260-262`.
2. Há quatro dias da classe causal no censo restrito da competência 11. Pessoas distintas, abrangência das competências 09–12 e dinheiro errado efetivamente exportado estão [nao verificado]. É necessária a sonda pela função real, estratificada por causa, com verificação de falsos positivos e negativos e conferência na competência anterior. `CLAUDE.md:263-269`.
3. Lista ao DP se abaixo de dez colaboradores e sem dinheiro errado exportado. Os casos entram na bateria do motor v3. `CLAUDE.md:268-272`.
4. Destino em fatia k/N da DIA-DA-BATIDA-JUIZ-UNICO. `CLAUDE.md:273-276`, `app/docs/CORTES.md:868-873`.
5. Teto proposto de uma fatia e uma volta. Estourado o teto, reduzir o escopo ou encerrar pela lista ao DP. `CLAUDE.md:277-283`, `app/docs/CORTES.md:941`.

`CASO-DE-ORIGEM: col43, 20/11/2026, comp 11 -> 3,9383475 h HE100 feriado; col924, 20/11/2026, comp 11 -> 7,380639444444445 h HE100 feriado.` Valores derivados de x_1, pela dobra aplicável da L-086 e exceção da L-097, com decisões vazias. `CLAUDE.md:46-49`, `app/docs/LEIS.md:117,120`. Replay após a cura [nao verificado].

_6392 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
