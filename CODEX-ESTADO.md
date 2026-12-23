# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 21:18** · publicado em **22/12/2026 21:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 21:18 · sessao 9c3f768afe83 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | E1 curado: NAO | proximo: corrigir a abertura tardia e acrescentar RED | onde: bin/registro_job.py:457-462,559-561

**NAO.** O defeito original foi corrigido para descendentes que já escreveram o fato inicial. Permanece um contraexemplo quando o descendente fecha o descritor 8 e ainda não escreveu esse fato. O titular pode apagar a pasta antes da abertura herdada. (`bin/registro_job.py:457-462,513-514,559-561`)

## 1. Caminho completo

| Passo | Código da cópia |
|---|---|
| Criação da pasta | `_job_abre` cria `/tmp/registro-job-sombra.XXXXXX`, reserva o titular e exporta a pasta e seu id. `bin/sombra.sh:589-595` |
| Aquisição da posse | `trancar_sombra` abre o FD 8, adquire o flock e exporta a marca de herança. `bin/sombra_trava.sh:21-38` |
| `--com-a-sombra` | Adquire a posse, executa o comando recebido e conserva seu retorno. `bin/sombra.sh:659-668` |
| `--rodar` | Abre seu próprio job, adquire ou herda a posse e captura o bruto do container. `bin/sombra.sh:630-641,690-701` |
| `--conferir` e `--cobre-competencia` | Passam pela abertura comum e executam suas respectivas operações. Quando herdadas, usam `abre-adiado`. `bin/sombra.sh:583-588,631-641,670-682` |
| `simular_folha.sh` | Repete o protocolo de titular ou herdada. `foto` chama as duas conferências e `par` chama duas fotos e a comparação. `bin/simular_folha.sh:73-115,124-129,159-166` |
| `diff_janela_he_total.sh` | Repete o protocolo, instala EXIT sob `set -e` e chama as duas conferências. `bin/diff_janela_he_total.sh:12,30-80` |

No módulo, `abre_adiado` escreve um JSON inicial por tentativa, com id próprio, pai, declaração e identidade. `fecha_adiado` acrescenta o resultado e o instante de conclusão. `_fato_local` substitui atomicamente o arquivo temporário. (`bin/registro_job.py:122-124,259-269,435-484`)

No EXIT, o titular grava seu fato final, fecha seu FD 8 e chama `recolhe`. A chamada herdada grava seu fato local. (`bin/sombra.sh:608-625`, `bin/simular_folha.sh:98-115`, `bin/diff_janela_he_total.sh:55-72`)

A decisão de publicar e apagar pertence a `_recolhe_adiados`. A função verifica a devolução da posse, publica os registros pelo módulo, remove os fatos finais publicados e apaga a pasta quando não encontra mais JSONs de filhos. (`bin/registro_job.py:492-561`)

## 2. Titular sai com descendente aberto

**Se o descendente conserva o FD 8**, a pasta fica. `_posse_devolvida` falha na tentativa de flock não bloqueante e `_recolhe_adiados` retorna antes da publicação e da limpeza. (`bin/registro_job.py:492-514`)

Depois da conclusão do descendente e da devolução efetiva da posse, `recupera` chama `_recolhe_adiados` para publicar o fato. Existem chamadores reais do recuperador.

- `medida`, antes de ler os registros. (`bin/registro_job.py:769-777`)
- `abre_porta`, durante a abertura. (`bin/registro_job.py:386-396`)
- `abre_adiado`, na abertura de um novo titular. (`bin/registro_job.py:463-468`)
- `executa`, depois de publicar `rodando`. (`bin/registro_job.py:665-672`)

A recuperação tem caminho operacional. Sua próxima ocorrência em produção é [nao verificado].

## 3. Contraexemplos

| Caso | Resultado pela leitura |
|---|---|
| Descendente fecha FD 8, mas já tem fato inicial | **Atrasa.** O coletor publica o filho aberto e mantém seu arquivo até a conclusão. `bin/registro_job.py:538-561` |
| Descendente conserva FD 8 e ainda não tem fato inicial | **Atrasa.** O flock impede a coleta enquanto a posse estiver retida. A lista `adiados_abertos` pode ficar desatualizada, pois é fotografada no fechamento do titular. `bin/registro_job.py:482-489,513-514,535-537` |
| **Descendente fecha FD 8 e ainda não tem fato inicial** | **Perde o registro.** O coletor encontra zero filhos, apaga o JSON do titular e remove a pasta. A abertura posterior falha. `bin/registro_job.py:426-431,457-462,559-561` |
| Dois descendentes com fatos iniciais | **Atrasa.** Cada um tem id e arquivo próprios. A pasta permanece enquanto houver fato de filho pendente. O descendente de abertura tardia continua exposto ao contraexemplo anterior. `bin/registro_job.py:450-462,538-561` |
| Titular morto por TERM | Se o EXIT concluir, segue o fechamento normal. Se morrer antes do fato final, o recuperador pode fechar o titular com RCs nulos e recolher os filhos. A execução efetiva do EXIT nesse cenário é [nao verificado]. `bin/sombra.sh:606-625`, `bin/registro_job.py:526-537` |
| Titular morto por HUP | Mesma rota de recuperação quando faltar o fato final. O resultado efetivo do EXIT é [nao verificado]. `bin/sombra.sh:606-625`, `bin/registro_job.py:526-537` |
| Titular morto por KILL | **Perde o RC não registrado do titular.** Os fatos existentes dos descendentes continuam recuperáveis após a devolução da posse, desde que a pasta e os metadados tenham sido criados. `bin/registro_job.py:451-462,526-558` |
| Falha na publicação durável do fato final | **Atrasa**, se o fato local estiver íntegro. A remoção do arquivo do filho ocorre depois da publicação. `bin/registro_job.py:545-558` |
| Falha na escrita do próprio fato local | **Pode perder o registro final.** O erro é tolerado pelo EXIT da porta. `bin/registro_job.py:471-484,907-909`, `bin/sombra.sh:613-615` |
| Descendente morre sem fato final | **Vazamento possível.** Seu JSON aberto nunca satisfaz a condição de remoção. A recuperação genérica também exclui registros externos em execução. `bin/registro_job.py:357-363,460-461,557-561` |

O contraexemplo decisivo é esta sequência.

1. O comando de `--com-a-sombra` deixa um descendente em segundo plano que fecha o FD 8, conservando o ambiente herdado. (`bin/sombra.sh:595,668`, `bin/sombra_trava.sh:26-38`)
2. O titular sai antes de o descendente executar `abre-adiado`. (`bin/sombra.sh:608-625`)
3. `_recolhe_adiados` encontra a posse devolvida e nenhum JSON de filho. Remove a pasta. (`bin/registro_job.py:513-514,559-561`)
4. O descendente tenta abrir sua chamada herdada. A validação da pasta falha, `_JOB_ID` fica vazio e a chamada segue sem registro. (`bin/registro_job.py:426-431,448-449`, `bin/sombra.sh:586-588,611-618`)

## 4. RED existente

**R22** cobre o descendente em segundo plano tanto conservando quanto fechando o FD 8. (`bin/tests/test_registro_job.sh:841-864`)

Ele exige:

- Pasta preservada após o EXIT normal do titular. (`bin/tests/test_registro_job.sh:867-870`)
- Estado dos registros coerente com a retenção da posse. (`bin/tests/test_registro_job.sh:871-877`)
- Dois registros terminados, ligados pelo id do titular, após `medida`. Identidade, declaração, lista de adiados e remoção final da pasta também são conferidas. (`bin/tests/test_registro_job.sh:878-888`)

**Sim**, falharia diante da remoção prematura descrita em x_1, pela asserção da linha 870.

A lacuna do RED é que o titular espera o marcador `aberto`, produzido quando a chamada filha já está dentro da operação. Portanto, a abertura inicial precede a saída do titular. (`bin/tests/test_registro_job.sh:849-861`, `bin/sombra.sh:641,670`)

## 5. Menor cura e RED faltante

- **`bin/registro_job.py`, `abre_adiado` e `_recolhe_adiados`.** Usar os metadados duráveis do titular para permitir uma abertura herdada tardia, inclusive recriando a pasta validada após uma coleta anterior. Coordenar a abertura e a remoção final por uma trava local estável, independente do FD 8. A publicação durável continua condicionada à devolução da posse. Os pontos a corrigir são `bin/registro_job.py:447-462,506-561`.
- **`bin/registro_job.py`, `_recolhe_adiados`.** Reconciliar também o filho comprovadamente morto sem fato final, com RC desconhecido, para permitir a limpeza após sua publicação. (`bin/registro_job.py:127-142,526-532,538-561`)
- **`bin/tests/test_registro_job.sh`, R22.** Acrescentar uma variante em que o descendente fecha o FD 8 e aguarda autorização **antes** de chamar `--conferir`. Aguardar o EXIT do titular, liberar a abertura herdada, chamar `medida` e exigir os dois registros terminados e a pasta removida. Essa variante expõe a remoção prematura nas linhas `bin/registro_job.py:559-561`.

**Execução dos REDs, incidência em produção e confirmação independente do hash:** [nao verificado].

Duas janelas de leitura ultrapassaram aproximadamente 120 linhas sem justificativa prévia (`bin/sombra.sh:571-704`, `bin/registro_job.py:426-569`).

**5. COMANDO — SIM.** `executa` grava um rótulo da lista fechada ou `opaco`, com a contagem de argumentos. R8 exercita explicitamente o segredo no nome do executável. (`bin/registro_job.py:587-593,577-581,40-42`, `bin/tests/test_registro_job.sh:308-322`)

## 22/12 21:18 · sessao 0d5c8aab756e · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | ordem: a16c, fatia b, orquestrador | proximo: fechar a cobertura do Codex na fatia b | onde: bin/registro_job.py:700

**PRECISA DA FATIA B.**

O registro da a16c conhece o término do processo supervisionado, mas perde decisões do wrapper que determinam o próximo passo da obra. Dois resultados que exigem ações diferentes podem produzir recibos indistinguíveis. (`bin/registro_job.py:402-406,692-700`, `bin/codex_pergunta.sh:522-535`)

## 1. Cobertura dos jobs pela a16c

O módulo já possui `reservado_em`, `rodando_em`, `terminado_em`, `rc_executor`, `rc_job`, `veredito`, `decisao` e `evidencia`. A contratação desses campos pelas portas é que determina sua utilidade. (`bin/registro_job.py:259-269,299-341`)

| Job | Registro existente e escritor |
|---|---|
| Construtor | Parcial nas trilhas antigas do wrapper. A projeção da vaga nasce depois da admissão. Recusas anteriores ficam descobertas. `bin/codex_pergunta.sh:747-807,578-606` |
| Verificador | Parcial. Wrapper escreve `chamadas.log` e, no sucesso, `.id`. Falta registro próprio com causa terminal. `bin/codex_pergunta.sh:856-889,1246-1258` |
| Leitura/censo | Mesma cobertura parcial do verificador. `bin/codex_pergunta.sh:856-889,1156-1161` |
| Recorte | Suite escreve registro com início, fim, RC e veredito, podendo resultar em `SEM CAUSA`. `bin/suite.sh:50-83,1018-1023` |
| Volta | A própria volta escreve o resultado composto, preservando o bruto da perna determinante. `bin/volta_intermediaria.sh:16-46,148-160` |
| Inteira | Suite escreve o registro, inclusive identidade do pedido remoto e RC recebido. `bin/suite.sh:729-740,788,865-875,893-894` |
| Bateria de host | `suite_impacto_host.sh` escreve o registro da bateria. Parte dos vermelhos permanece sem causa específica. `bin/suite_impacto_host.sh:16-39,42-93,466-469` |
| Sombra | `sombra.sh` escreve o registro. Publicação adiada até devolver a trava. `bin/sombra.sh:571-642` |
| Inteira de pouso | Suite da própria candidata escreve o registro, se ela contém a instrumentação. Aceite depende do certificador. `bin/suite.sh:856-861,883-887` |
| Ato de pouso | Decisão da sessão. Pode ter registro externo pela entrada `executa`. Cobertura integral do ato [nao verificado]. `app/docs/CORTES.md:762-765`, `bin/registro_job.py:584-700` |

### O Codex lançado pelo próprio orquestrador

| Caminho | O que o recibo comprova |
|---|---|
| ACORDA → `lanca.sh` | A passagem grava `LANCADO` e PID. O leitor descarta o RC entregue pelo titular. O registro `acorda` pode terminar verde enquanto o filho continua executando. `bin/acorda.py:196-214,238-247,289-303` |
| `executa` → `lanca.sh` | Início, término e RC do script supervisionado. A propagação do RC interno depende do script. Implementações reais dos lançadores [nao verificado]. `bin/registro_job.py:584-593,668-700` |
| `executa` → wrapper diretamente | Término e RC final do wrapper. Em retorno vermelho ordinário, grava `decisao=retorno` e `veredito=SEM CAUSA`. `bin/registro_job.py:402-406,692-700` |

O x_5 fornecido retira o registro da própria passagem da ACORDA. O diff apresentado continua carente de publicação terminal do Codex filho. (`x_5`, hunks de `bin/acorda.py:237,247`)

## 2. Dependências efetivas da fatia b

A fatia b precisa alimentar os campos já existentes na origem das decisões do wrapper. O formato definitivo dessa integração está [nao verificado].

| Transição | Fato necessário | Recibo disponível hoje |
|---|---|---|
| Despachar | Admissão efetiva e identidade da tentativa | Titular e locks existentes respondem pela disponibilidade dos recursos. Essa consulta independe da b. `bin/codex_admissao.py:224-295` |
| Esperar | `estado`, identidade do executor e obra exata | Leases respondem pela posse do construtor. Para censo/leitura, `_prova_censo` ainda procura processos em `/proc`. `bin/codex_admissao.py:148-175`, `bin/hook_stop_fila1.py:867-907` |
| Colher | `terminado`, `rc_job`, `rc_executor`, `decisao` e evidência da tentativa | `executa` conhece o retorno externo. `.rc` do wrapper só cobre determinadas saídas do construtor e contém RC, chamada e fim. `bin/registro_job.py:684-700`, `bin/codex_pergunta.sh:868-880` |
| Recusa de vaga | Motivo `SEM_VAGA`, associado ao RC 75 | Existe `CODEX_RESULTADO`, protocolo explícito em stderr do construtor. Falta sua publicação no registro da tentativa. `bin/codex_pergunta.sh:522-535,760-770` |
| Limite de uso | Motivo `LIMITE`, também RC 75 | Mesmo marcador para construtor. `limite.log` registra hora, obra e mensagem, sem identidade individual da tentativa. `bin/codex_pergunta.sh:1223-1232` |
| Lease perdida | Motivo `LEASE_PERDIDA`, RC 3 | Marcador e `.recusa` em determinados caminhos. A própria projeção da vaga pode ficar sem fechamento quando o titular deixa de responder. `bin/codex_pergunta.sh:578-599,1152,1204-1214` |
| Verificador com bloqueio | Resultado do laudo e decisão da sessão | Já existe `RESUMO: bloqueia N`, identidade `.id` e triagem vinculada à resposta. A b fornece o término da chamada, e o juiz existente fornece a decisão. `.claude/skills/codex-e-agentes/SKILL.md:61-70`, `bin/disjuntor.py:1701-1727` |

O `CODEX_RESULTADO` merece atenção. É um recibo de máquina legítimo que o chamador pode capturar diretamente. Sua cobertura é parcial, restrita ao construtor após a instalação dos traps, e `executa` não incorpora seu conteúdo ao resultado terminal. (`bin/codex_pergunta.sh:117-191,522-535,606-607,889`, `bin/registro_job.py:699-700`)

A migração de `_prova_censo` completa o leitor previsto no PRONTO 3 do registro. Sua função é provar a espera existente do Stop. (`app/docs/CORTES.md:756`, `bin/hook_stop_fila1.py:867-922`, x_2, seção 7)

## 3. A proibição do wrapper velho

**Ler exclusivamente um recibo da a16c não viola, por si, a proibição.** A entrada `executa` pertence ao runner e pode chamar o wrapper como porta existente. (`app/docs/RELATO.md:11615-11619`, `bin/registro_job.py:584-700`)

O problema é a insuficiência daquele recibo para conduzir toda a esteira. Fazer do `--encadeia` ou das trilhas antigas do wrapper a autoridade de despacho contraria o corte. (`app/docs/CORTES.md:763-765`, `bin/codex_pergunta.sh:1260-1266`)

## 4. A origem do pré-requisito escrito no x_1

A frase **“Registro fatias a e b: pré-requisito obrigatório”** é conclusão da leitura do x_1, seção 6.

O corte do orquestrador estabelece literalmente:

> “comecar antes do registro do job pousar.”

Essa é uma das ações proibidas. (x_4:810, `app/docs/CORTES.md:765`)

O corte do registro estabelece:

> “Os lancadores de hoje (wrapper do Codex, suite, volta, ACORDA) passam a gravar nele” [nao verificado]

E exige:

> “todo job lancado depois do pouso tem registro com estado final e causa” [nao verificado]

(x_4:801, `app/docs/CORTES.md:756`)

A divisão posterior identifica expressamente a fatia b como wrapper e `_prova_censo`. O quadro original enumera b antes do orquestrador. (`app/docs/RELATO.md:11584`, `app/docs/CORTES.md:786`)

Portanto, a conclusão do x_1 tem fundamento tanto funcional quanto no alcance do corte original.

## 5. Contraexemplos

**Se o orquestrador começar somente com a16c:** um construtor recusado por `SEM_VAGA` e outro encerrado por `LIMITE` podem produzir exatamente o mesmo resultado externo.

```text
rc_executor = 75
rc_job      = 75
veredito    = SEM CAUSA
decisao     = retorno
```

O primeiro deve preservar a vez. O segundo deve seguir pela alternativa autorizada. Uma decisão uniforme pode deixar trabalho pronto parado, provocar nova tentativa inútil ou acordar a sessão desnecessariamente. (`bin/codex_pergunta.sh:523-525,760-770,1223-1232`, `bin/registro_job.py:402-406,699-700`)

**Contraexemplo da própria ordem escolhida:** mesmo com a b pousada, duas passagens que chamem `executa` com o mesmo ID podem repetir o efeito. A segunda reserva é recusada, mas `executa` prossegue sem registro. O caso está expresso no selo escrito. (`bin/registro_job.py:272-292,590-602`, `bin/tests/test_registro_job.sh:642-646`)

Logo, a b é necessária e o contrato de despacho ainda precisa garantir idempotência.

## 6. Ordem e fecho do contrato

**`a16c, fatia b, orquestrador`**

O contrato do orquestrador deve exigir:

- Registro próprio do Codex desde a entrada, incluindo recusas anteriores à admissão, RC bruto, RC final e motivo declarado pelo wrapper. (`app/docs/CORTES.md:756`, `bin/codex_pergunta.sh:522-535`)
- Reserva de despacho pela identidade lógica do passo, vinculada à tentativa, com consumo único do resultado. (`bin/acorda.py:216-247`, `bin/registro_job.py:272-292,590-602`)
- Avanço condicionado ao aceite competente, inclusive triagem do verificador e certificação da inteira de pouso. (`.claude/skills/cura-e-selos/SKILL.md:38-54`, `bin/suite.sh:856-861`)
- Reconsideração do passo quando a vaga estiver disponível, conservando as decisões dos juízes existentes. (`app/docs/CORTES.md:763-765`)

O PRONTO medido, a implantação em produção e o hash Git efetivo estão [nao verificado].

Entrega somente no chat, sem alterações de arquivos ou execução de testes. Uma janela de leitura excedeu o limite solicitado de aproximadamente 120 linhas (`bin/registro_job.py:259-425`).

## 22/12 21:18 · sessao ae13e42edbbe · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergencia de ordem do item (2) | onde: app/docs/CORTES.md:971

### 1. Cortes do runner — VERMELHO no item (2)

- **REGISTRO-DO-JOB:** `app/docs/CORTES.md:801` — “Os lancadores de hoje (wrapper do Codex, suite, volta, ACORDA) passam a gravar nele”. A fatia b compreende justamente o wrapper e o leitor `_prova_censo`, conforme `app/docs/RELATO.md:14453`.
- **ORQUESTRADOR:** `app/docs/CORTES.md:808-810` — “logo depois do registro do job” e “comecar antes do registro do job pousar”. O corte condiciona a construção ao pouso do registro.
- **QUADRO-VIVO:** `app/docs/CORTES.md:895` — “segue com as 7 etapas”. A definição dessas etapas consta em `app/docs/CORTES.md:831` — “1 registro do job (fatia a); 2 registro na petrea (fatia b); 3 orquestrador”.

A divergência decisiva está em `app/docs/CORTES.md:971`, que determina expressamente “Verde: verificador, inteira, opus final, pouso e etapa 2 do runner”.

Portanto, a alternativa **a16c → orquestrador → fatia b** contraria a sequência escrita no 0845, que o novo aval mantém vigente. Mesmo que a leitura demonstre suficiência técnica da a16c, permanece essa divergência de ordem.

### 2. Reescrita do RUNNER.md — VERDE [nao verificado]

`app/docs/CORTES.md:972`, item (7), manda literalmente:

> Reescrever o RUNNER.md, que esta parado em 20/12 10:43.

O item (3) do aval confere integralmente. A data efetiva do quadro neste momento está [nao verificado].

### 3. Codex leitura — VERDE [nao verificado]

`app/docs/CORTES.md:1094` determina “so a leitura que nao alimenta portao” ao Opus até 26/12 18:58.

O novo aval, identificado como `corte Ronald`, pede expressamente “Codex leitura” nos itens (1) e (2). Constitui exceção escrita e específica para essas duas leituras, amparada pelo `CLAUDE.md:214` — “decisao do proprio Ronald [...] que valem como ordem nos seus limites”.

A própria conferência deste aval continua atribuída ao Codex pelo `app/docs/CORTES.md:1093`.

### 4. Cura do E1 na mesma volta — VERDE, nos limites da volta [nao verificado]

- `CLAUDE.md:277-281` — “Dentro do teto, o LACO decide pela lei viva entre continuar, reduzir escopo ou redesenhar”.
- `CLAUDE.md:153` — “vermelho volta ao construtor sem gastar verificador”.
- `CLAUDE.md:147` — “UM run por vez no juliani_db_test”.

A cura condicional na volta existente é compatível com essas regras. Permanecem exigíveis o teto, os gatilhos do LACO e a exclusividade do banco. O teto específico da a16c e a ocorrência atual dos gatilhos estão [nao verificado].

### 5. Ordem viva — ressalva de precedência

- `app/docs/CORTES.md:875` — “pegam a primeira vaga [...] em que tiverem passo andavel”.
- `app/docs/PROMPTS.md:4192-4193` registra a sequência cb1, PROVA-POR-ENTRADA, runner a16c e orquestrador, com prioridade absoluta da SELOS-LENTOS dentro do cb1.
- `app/docs/CORTES.md:971` determina a retomada da a16c após o pouso da PROVA-POR-ENTRADA, seguida da etapa 2.

A fila de pousos já encadeados consta em `app/docs/RELATO.md:2`, incluindo GESTAO-DE-CAMPO atrás da ESMERIL. A ordem exata das próximas vagas está [nao verificado]. O aval preserva expressamente esses pousos.

### 6. Fila de imprecisões e verificações

- **Commit:** `1dd5b7446` confere com a identificação documental da a16c em `app/docs/RELATO.md:2967`. A identidade da árvore está [nao verificado].
- **E1:** `app/docs/RELATO.md:2605` confirma o vermelho “sombra com descendente em segundo plano”. A cura efetiva está [nao verificado].
- **Contrato do orquestrador:** a lacuna citada confere com `app/docs/RELATO.md:2050` — “espera o pouso do registro do job (a16c, fatia b) e as interfaces dele”.
- **NOC-VERRUN:** a omissão procede. `app/docs/PROMPTS.md:4058` registra “so leitura do RUNNER.md e dos rc da obra”.
- **Redação:** “tres leituras” descreve duas leituras e uma reescrita (`x_1_aval.txt:1-4`).
- **Selo v12.2:** a descrição da regra consta em `app/docs/CORTES.md:1310`. Sua implementação e aplicabilidade ao ramo condicional de cura estão [nao verificado].

**Bloqueio único:** a primeira alternativa de ordem do item (2), diante do comando expresso de seguir para a etapa 2 após o pouso da a16c (`app/docs/CORTES.md:971`).

## 22/12 21:17 · sessao 9c497f81e895 · - · - · origem=Ronald (tmux)

**PRECISA DA FATIA B.** A a16c registra o retorno do processo imediato, com `decisao=retorno`. RC 75 ou 3 produzem `SEM CAUSA`, sem preservar a decisão do wrapper. `bin/registro_job.py:402-406,689-700`.

- **Construtor:** recibos existentes incluem `vaga.k.json` e histórico, `chamadas.log` e `<resposta>.rc`. As recusas anteriores à admissão ficam fora da projeção, que também pode permanecer aberta quando a lease é perdida. O marcador `CODEX_RESULTADO` fornece RC e motivo diretamente ao chamador, mas somente após a instalação do trap do construtor. `bin/codex_pergunta.sh:522-535,579-607,747-770,806-812,856-889`.
- **Verificador e leitura:** `chamadas.log` registra início e fim após `INI`, sem motivo estruturado. O `.id` identifica a resposta promovida exclusivamente em RC zero. `bin/codex_pergunta.sh:856-878,925-926,1247-1258`.
- **ACORDA:** registra sua passagem. O titular lança `lanca.sh`, devolve PID e entrega RC a um leitor que o descarta. `bin/acorda.py:195-212,237-245,270-300`.
- **`executa`:** registra o processo imediato e seu retorno. Sua causa genérica não distingue `SEM_VAGA`, `LIMITE` ou `LEASE_PERDIDA`. O corte exige registro próprio de cada job. `bin/registro_job.py:584-700`; `app/docs/CORTES.md:756`.
- **Bloqueio do verificador:** já existe recibo textual `RESUMO: bloqueia N | fila M`, cuja resposta é vinculada pelo `.id`. A conferência e triagem continuam sendo decisões da sessão. `.claude/skills/codex-e-agentes/SKILL.md:61-66`; `.claude/skills/cura-e-selos/SKILL.md:38-50`; `bin/disjuntor.py:1702-1727`.

A fatia b precisa preservar, na origem, `estado`, `rodando_em`, `terminado_em`, `rc_executor`, `rc_job`, `veredito`, `decisao` e `evidencia`, incluindo o motivo de máquina da porta. A representação implementada da fatia b está [nao verificado]. `bin/registro_job.py:299-342`; x_2, seção 3.

A autoridade da vaga continua sendo a lease do kernel. O registro precisa preservar sua decisão, enquanto a migração de `_prova_censo` atende à prova de espera do Stop. `bin/codex_pergunta.sh:65-70`; `bin/hook_stop_fila1.py:867-922`.

**Contraexemplo contra considerar a ordem suficiente:** mesmo com a fatia b, repetir `executa --id` de uma tentativa existente pode executar novamente pela rota sem registro. O contrato precisa reservar o despacho idempotentemente antes de chamar `executa`. `bin/registro_job.py:272-288,593-600`; `bin/tests/test_registro_job.sh:642-646`.

O corte proíbe construir sobre `--encadeia` e wrapper velho. Invocar a porta competente diretamente continua compatível com manter a política nos juízes, mas o registro do lançador sozinho perde as decisões necessárias. `app/docs/CORTES.md:762-765`.

A divisão em fatias consta de `app/docs/RELATO.md:11584`. A sequência histórica lista explicitamente “1 registro do job (fatia a); 2 registro na petrea (fatia b); 3 orquestrador”, com as sete etapas preservadas pelo corte sucessor. `app/docs/CORTES.md:786,850`.

## 22/12 21:17 · sessao f75bf2356939 · - · - · origem=Ronald (tmux)

**PRECISA DA FATIA B.**

- A ACORDA registra o término de sua passagem, inclusive com RC 0 enquanto um `lanca.sh` retorna 75. O teste escrito exige exatamente esse comportamento. `bin/acorda.py:196-214,238-247,266-307`; `bin/tests/test_registro_job.sh:265-303`.
- A entrada `executa` registra início, término e RC do comando que supervisiona. Salvo falha comprovada de `exec`, um retorno vermelho recebe `SEM CAUSA`. `bin/registro_job.py:584-602,660-702`.
- O RC 75 pode indicar `SEM_VAGA` ou `LIMITE`. O primeiro preserva a posição, enquanto o segundo exige seguir pelo caminho anterior. Ambos produzem recibos indistinguíveis quanto à causa pelo `executa`. `bin/codex_pergunta.sh:523-534,760-770,1218-1232`.
- O marcador `CODEX_RESULTADO` é explícito, porém publicado em stderr apenas pelo construtor. O sidecar `.rc` fornece chamada, RC e fim sob condições específicas, sem motivo. A projeção da vaga pode ficar intocada quando se perde a lease. `bin/codex_pergunta.sh:529-534,578-599,856-891`.
- O corte do registro inclui expressamente o wrapper e a migração de um leitor X. O corte do orquestrador condiciona a construção ao pouso desse registro. A divisão da fatia b está documentada no RELATO e na enumeração das etapas. `app/docs/CORTES.md:756,762-765,786`; `app/docs/RELATO.md:11584,11615-11619`.

A ordem **a16c, fatia b, orquestrador** ainda exige idempotência própria de despacho. Uma segunda chamada de `executa` com ID previamente reservado executa o comando sem registro após a recusa da reserva. O contratante precisa vincular a chave lógica do passo à tentativa e impedir repetição de GO. `bin/registro_job.py:272-292,590-602`; `bin/tests/test_registro_job.sh:642-646`.

Efeito em produção e implementação definitiva da fatia b [nao verificado].

## 22/12 21:17 · sessao a6cb4c40a31c · - · - · origem=Ronald (tmux)

A a16c registra as tentativas das portas de suite, volta, bateria de host e sombra. Os respectivos lançadores fornecem os fatos ao `registro_job.py`, que escreve `reservado_em`, `rodando_em`, `terminado_em`, `rc_executor`, `rc_job`, `veredito`, `decisao` e `evidencia`. A causa pode permanecer `SEM CAUSA` e um zero sem decisão não libera avanço. (`bin/registro_job.py:259-267,299-323,335-341,386-414`)

| Job | Escritor e limite |
|---|---|
| Recorte e inteira | Suite, via trap EXIT. Preserva RC bruto e RC da porta. (`bin/suite.sh:50-83,788,1018-1023`) |
| Volta | Volta, via trap EXIT. Registra decisão composta e bruto da perna determinante. (`bin/volta_intermediaria.sh:26-46,148-160`) |
| Bateria de host | `suite_impacto_host.sh`. Um registro da bateria inteira, com ausência de causa específica em parte dos vermelhos. (`bin/suite_impacto_host.sh:16-39,42-93,466-469`) |
| Sombra | Sombra e subportas `simular_folha.sh` e `diff_janela_he_total.sh`. Publicação adiada até devolver a trava. (`bin/sombra.sh:571-642`, `bin/simular_folha.sh:75-115`, `bin/diff_janela_he_total.sh:32-72`, `bin/registro_job.py:447-554`) |
| Inteira de pouso | Suite da própria candidata, sujeita ao certificador. (`bin/suite.sh:856-861,883-887`) |
| Pouso efetivo | Decisão da sessão. Registro do lançamento se executado pela entrada `executa`. (`app/docs/CORTES.md:762-765`, `bin/registro_job.py:584-700`) |

`executa` fornece identidade, partida e retorno do processo diretamente supervisionado. Em saídas não-zero ordinárias, registra `SEM CAUSA` e `decisao=retorno`. A recusa do próprio `exec` recebe AMBIENTE e `diagnostico='comando nao iniciou'`. Isso não fornece por si o motivo semântico do wrapper. (`bin/registro_job.py:584-603,641-700,402-406`)

**PRECISA DA FATIA B** para a cobertura semântica universal exigida pelo registro e seu consumo pelo orquestrador. A integração do wrapper é explicitamente definida como fatia b em `app/docs/RELATO.md:11584`. O corte exige começar depois do registro, que inclui o wrapper e todos os jobs. (`app/docs/CORTES.md:756,762-765`)

Cobertura real e resultados das medições em produção [nao verificado].

## 22/12 21:02 · sessao bfc9153da431 · GESTAO-DE-CAMPO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: devolver ao construtor e repetir os selos | onde: app/core/views_quadro.py:16

**GESTAO-DE-CAMPO — laudo do verificador**

Examinei o x_1 fornecido e os produtores existentes na cópia. A confirmação independente do hash e do diff contra a base ficou [nao verificado], pois a cópia não contém metadados Git acessíveis.

## 1. Endereço oculto

A condição é compartilhada entre o endereço e o quadro de Chamados. A inversão da ordem em relação ao brief preserva o resultado booleano. (`app/core/views_gestao_campo.py:9-19`, `app/chamados/views.py:681`)

| Usuário autenticado | Permissão efetiva | Carimbo | GET |
|---|---|---|---|
| Comum | Sim | Sessão do app | 200 |
| Comum | Sim | Cookie reconhecido | 200 |
| Comum | Sim | Ausente, mesmo com `?app=1` | 404 |
| Comum | Não | Qualquer | 404 |
| Superusuário | Implícita | Reconhecido | 200 |
| Superusuário | Implícita | Ausente | 404 |
| Anônimo | Nenhuma | Qualquer | 404 |

Fonte da tabela — `app/colaboradores/mixins.py:322-331`, `app/core/utils.py:45-74`, `app/core/views_gestao_campo.py:9-19`.

O user agent é indiferente para essa rota, pois `/webview/` está entre os prefixos isentos do gate de plataforma. Isso inclui Android, iOS, computador e UA vazio. (`app/core/middleware.py:247-255`)

**BLOQUEIA 1 — procedência do carimbo.** O leitor aceita o cookie `hasner_app` com qualquer plataforma reconhecida (`app`, `apk`, `ios`), independentemente da origem do cookie. Aceita também sessão com `via_app` verdadeiro, inclusive com plataforma vazia. O cookie é deliberadamente não assinado. Assim, um navegador autenticado e autorizado que apresente um cookie reconhecido entra sem necessariamente ter passado pelo portão. Existe uma divergência entre a exigência literal do aval e a garantia oferecida pela autoridade que ele nomeia. (`app/core/utils.py:25`, `app/core/utils.py:45-65`, `app/core/views.py:1260-1268`)

**BLOQUEIA 2 — descoberta do endereço antes da view.** Existem dois caminhos decorrentes dos middlewares instalados:

- A variante sem barra final pode receber o redirecionamento de normalização do `CommonMiddleware`, revelando que existe uma rota registrada.
- Um POST sem CSRF pode receber 403 antes da condição de acesso, enquanto uma rota inexistente recebe 404.

Os produtores são `app/config/settings/base.py:54-61`, `app/core/urls.py:23` e `app/core/views.py:1220-1230`. O comportamento HTTP decorre desses middlewares do Django. A reprodução das respostas completas ficou [nao verificado].

Demais superfícies:

- A recusa dentro da view levanta `Http404`, sem redirecionamento explícito ou cabeçalho próprio. (`app/core/views_gestao_campo.py:13-19`)
- O middleware geral aplica cabeçalhos de log e de cache também a outras respostas. (`app/core/middleware.py:107-123`, `app/core/middleware.py:202-215`)
- A busca possui catálogo fechado de objetos, sem essa tela. (`app/core/busca.py:203-213`)
- O service worker possui cache de navegação específico para outros caminhos. O manifest inicia em `/`. (`app/static/sw.js:33-84`, `app/static/manifest.json:5`)
- O único link encontrado para o endereço está no quadro condicionado. (`app/templates/chamados/meu_atendimento.html:50`, `app/templates/chamados/partials/_quadro_supervisao.html:4`)
- O access log registra caminho, status e duração. Sua exposição pública, a igualdade integral dos corpos de 404 e a possibilidade de distinguir a rota pelo tempo de resposta ficaram [nao verificado]. (`app/gunicorn.conf.py:48-49`, `app/gunicorn.conf.py:97-103`)

## 2. Habilitação e escritores

| Autoridade | Escritor | Leitor |
|---|---|---|
| Carimbo de plataforma | `app/core/views.py:1251-1268` | `app/core/utils.py:45-65` |
| Permission | `app/colaboradores/migrations/0058_acao_gestao_campo.py:5-10` | `app/colaboradores/mixins.py:322-331` |
| Atribuição aos setores | `app/core/views_quadro.py:16-45` | `app/colaboradores/mixins.py:331` |

A emissão do token nasce na API autenticada e o portão consome o token por atualização condicionada a uso único e validade temporal. (`app/api/views.py:2985-3014`, `app/core/views.py:1232-1255`)

O superusuário passa pelo desenho existente do RBAC. Um usuário de painel com papel de setor depende de possuir efetivamente a ação. O colaborador comum também pode recebê-la individualmente, sem precisar tornar-se staff. O login administrativo em dispositivo móvel possui guardas anteriores à chegada à rota. (`app/colaboradores/mixins.py:322-331`, `app/api/login_helpers.py:146-165`)

**BLOQUEIA 3 — a ação individual entra no quadro geral de setores.**

O produtor real está fora do diff:

1. A API enumera todas as permissões `rbac_` de colaboradores. (`app/core/views_quadro.py:16-20`)
2. O drawer coloca ações ausentes de `FAMILIAS_ACOES` na categoria **Outros** e cria checkboxes por setor. (`app/templates/core/config/usuarios_ad.html:341-369`)
3. O POST aceita qualquer ação desse catálogo e a concede ao grupo escolhido. (`app/core/views_quadro.py:21-45`)

Portanto, a migration abre uma interface de concessão coletiva para a ação destinada, nesta fase, à habilitação individual do col677. O fato de a ação estar ausente de `FAMILIAS_ACOES` é insuficiente. (`app/core/views_usuarios.py:127-135`)

A semeadura automática está correta quanto ao aval. A ação não integra `SEMEIA_PADRAO`, e a criação de setor consome essa fonte. (`app/colaboradores/mixins.py:354-398`, `app/colaboradores/signals.py:23-30`)

A concessão exclusivamente ao col677 em produção e sua linha no RELATO ficam [nao verificado].

## 3. Chamados sem o quadro

A alteração do template mantém a mesma linha e a mesma quebra após `</div>`. Quando a condição é falsa, o bloco acrescentado produz zero caracteres. Isso preserva estaticamente o HTML anterior nas duas cascas. (`app/templates/chamados/meu_atendimento.html:50`, `app/core/context_processors.py:194-210`)

A busca na cópia encontrou um único renderizador de produção desse template. O ramo sem vínculo retorna antes do render. Os demais usos diretos encontrados pertencem a testes. (`app/chamados/views.py:593-599`, `app/chamados/views.py:667-691`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:114-126`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:85`)

**FILA 1 — falta prova byte a byte.** O selo exige ausência da palavra, do endereço e presença da casca esperada. Passaria com uma alteração de espaçamento ou de qualquer outro elemento da tela. A igualdade integral contra a base permanece [nao verificado]. (`app/core/tests/test_gestao_campo.py:118-139`)

## 4. Custo

**Estimativa estática de acréscimo líquido em Chamados: zero consultas**, considerando o backend padrão do Django.

A nova condição antecipa a leitura das permissões, potencialmente duas consultas, uma de permissões individuais e outra de grupos. Entretanto, todo render já executa o processor da IA, que chama o mesmo `tem_acao`. O cache de permissões da instância do usuário permite reaproveitar a leitura. O superusuário retorna antes disso. (`app/chamados/views.py:681`, `app/config/settings/base.py:76-85`, `app/core/context_processors_ia.py:22-34`, `app/core/ia_acoes.py:66-69`, `app/colaboradores/mixins.py:327-331`)

A medição efetiva, com captura de SQL antes e depois, fica [nao verificado].

## 5. Migration 0058

| Aspecto | Resultado da leitura |
|---|---|
| Dependência | 0057 existente. A cadeia anterior já depende de auth. (`app/colaboradores/migrations/0058_acao_gestao_campo.py:19-21`, `app/colaboradores/migrations/0020_setor.py:9-10`) |
| Idempotência | `get_or_create` pelas chaves do ContentType e da Permission. Um nome diferente preexistente seria preservado. (`0058_acao_gestao_campo.py:5-10`) |
| Reversão | Apaga a Permission correspondente, incluindo a perda das atribuições relacionadas. Conserva o ContentType. (`0058_acao_gestao_campo.py:13-16`) |
| Tenant | `colaboradores`, auth e contenttypes pertencem ao tenant. O deploy executa `migrate_schemas --tenant`. (`app/config/settings/saas.py:34-49`, `bin/deploy.sh:294-296`) |
| Public | `colaboradores` está fora de `SHARED_APPS`. A execução da operação deve ser recusada pelo router nesse schema. (`app/config/settings/saas.py:22-34`, `app/config/settings/saas.py:93`) |

A migration faz DML de criação e exclusão. Em PostgreSQL, espera-se lock de escrita nas relações atingidas e locks de linha conforme inserção, exclusão e verificação de referências. Não há operação explícita de alteração de tabela em 0058. A tranca efetivamente adquirida e sua duração ficam [nao verificado]. (`app/colaboradores/migrations/0058_acao_gestao_campo.py:5-21`)

Se o código subir primeiro, os usuários comuns ficam sem a ação até a criação e atribuição da Permission. O superusuário continua passando pelo privilégio implícito. Se houver reversão somente do código, a Permission permanece no banco e continua enumerável pelo quadro geral. (`app/colaboradores/mixins.py:322-331`, `app/core/views_quadro.py:16-20`)

**FILA 2 — prova insuficiente de reversão e isolamento por schema.** O teste chama `forward` e `backward` diretamente, repetindo a criação e verificando ausência de grupos. Falta exercitar a reversão com atribuição individual existente e comprovar a operação nos schemas tenant e public. (`app/core/tests/test_gestao_campo.py:233-257`)

## 6. Universo e leis de UI

A derivação dos exemplos fecha corretamente:

- 150 pessoas, oito postos e 14 pessoas com problema.
- Quatro faltas, quatro casos de ausência de batida e seis atrasos.
- Ordem dos postos por problemas e, no empate, por nome.

Os totais são derivados da mesma coleção que alimenta a lista e suas quebras. (`app/core/gestao_campo_exemplo.py:13-50`)

**BLOQUEIA 4 — leitura indireta de colaborador real.** A nova view chama `render`, que executa os context processors globais. Para um usuário comum autenticado, `navbar_context` acessa `request.user.colaborador`, mesmo antes de saber se a casca utiliza aquele conteúdo. A leitura é alheia ao universo de exemplo, mas integra a nova requisição e ultrapassa a proibição literal do aval. (`app/core/views_gestao_campo.py:16`, `app/config/settings/base.py:83`, `app/core/context_processors.py:161-165`)

O módulo de exemplos é inteiramente em memória. Nenhuma escrita de dados de colaborador, posto ou batida aparece no corpo da nova view ou no agregador. (`app/core/gestao_campo_exemplo.py:1-50`, `app/core/views_gestao_campo.py:13-19`)

| Lei | Veredito |
|---|---|
| L1 | Atendida. Topo e linhas vêm da mesma agregação. (`app/core/gestao_campo_exemplo.py:31-50`) |
| L2 | Atendida na entrada. Quadro e endereço consultam a mesma função. (`app/chamados/views.py:681`, `app/core/views_gestao_campo.py:9-15`) |
| L4 | As linhas dos postos são informativas e sem ação. (`app/templates/core/gestao_campo.html:28-37`) |
| L8 | Nenhum diálogo nativo introduzido pelos templates novos. (`app/templates/core/gestao_campo.html:17-42`, `app/templates/chamados/partials/_quadro_supervisao.html:1-12`) |
| L10 | SVG inline, `currentColor` e `title` no ícone Gestão. (`app/templates/chamados/partials/_quadro_supervisao.html:6`) |

**FILA 3 — retorno para Chamados em situações de borda.** A tela admite superusuário sem vínculo com colaborador e carimbo `apk`. O botão de retorno é produzido para ambos, mas Chamados pode recusar essas situações por falta de vínculo ou pelo gate APK. O componente também omite o voltar com `?app=1`. (`app/templates/core/gestao_campo.html:19-20`, `app/templates/core/_voltar.html:6`, `app/chamados/views.py:595-599`, `app/core/middleware.py:269-271`)

A ergonomia em 360 px e o smoke no aparelho do Ronald ficam [nao verificado].

## 7. RED, mutantes e volta completa

O x_4 informa 11 falhas no RED, os oito mutantes mortos e a volta de 21.481 testes verde, com 104 skips e 28 falhas esperadas. Execução independente [nao verificado]. [nao verificado]

Os selos apresentam mordida nos seguintes pontos:

| Mutante | Propriedade atingida |
|---|---|
| M1–M3 | Obrigatoriedade das duas condições e rejeição de `?app=1`. (`app/core/tests/test_gestao_campo.py:73-116`) |
| M4 | Visibilidade condicionada do quadro. (`app/core/tests/test_gestao_campo.py:118-139`) |
| M5 | Topo recalculado quando muda o universo. (`app/core/tests/test_gestao_campo.py:178-189`, `:218-229`) |
| M6 | Ordenação dos postos. (`app/core/tests/test_gestao_campo.py:174`, `:216`) |
| M7 | Semeadura indevida de grupos pela migration. (`app/core/tests/test_gestao_campo.py:233-257`) |
| M8 | Consulta ao usuário pela rota. (`app/core/tests/test_rota_pede_sessao.py:255-269`) |

O patch exato de M8 e os patches dos demais mutantes ficaram [nao verificado].

As provas fornecidas não cobrem:

- Procedência efetiva do cookie reconhecido.
- Descoberta da rota por normalização de URL ou CSRF.
- Enumeração e concessão pelo quadro geral.
- Leitura real indireta pelos context processors.
- Igualdade byte a byte e custo líquido de Chamados.
- Isolamento da migration por schema.
- Retorno para Chamados nos casos de borda.

Os produtores e respectivos sítios estão nos quatro bloqueios e três itens de fila acima.

## 8. Classes que já reprovaram obras

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum novo juiz de domínio identificado. Composição única de autoridades existentes. (`app/core/views_gestao_campo.py:9-10`) |
| Segundo escritor | BLOQUEIA 3. O escritor genérico existente passa a conceder a nova ação coletivamente. (`app/core/views_quadro.py:16-45`) |
| Relógio | Nenhum relógio novo no agregador ou na view. Testes dependentes do tempo congelados. (`app/core/gestao_campo_exemplo.py:1-50`, `app/core/tests/test_gestao_campo.py:31`, `:231`) |
| Derivação paralela | Nenhuma encontrada entre topo, linhas e quebras. (`app/core/gestao_campo_exemplo.py:31-50`) |
| Selo sem mordida | FILA 1 e FILA 2. Lacunas adicionais correspondem aos bloqueios de acesso e concessão. |
| Fallback | Zero `except` ou fallback novo no x_1. A confiança no cookie existente produz o BLOQUEIA 1. (`app/core/utils.py:45-65`, `app/core/views_gestao_campo.py:9-19`) |
| Campo com dois significados | Nenhum introduzido no universo fictício. Cada pessoa possui uma situação ou `None`. (`app/core/gestao_campo_exemplo.py:6-28`) |

**LEI-AKITA** — juízes novos=0, padrão=`Single Writer Principle` e `Policy Enforcement Point (o gate que APLICA a decisao; o juiz e o Policy Decision Point)`. (`app/docs/GLOSSARIO.md:12`, `:33`)

**Veredito:** retenho a obra pelos quatro bloqueios. O verde da volta completa informado no x_4 não encerra as lacunas demonstradas nos produtores de produção. A leitura foi realizada sem criar, editar ou apagar arquivos. [nao verificado]

## 22/12 20:44 · sessao 94cd9da8b0d0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde | proximo: gerar os 13 patches e executar os rotulos nas pistas | onde: app/ponto/services/fechamento.py:256

```python
import difflib
import sys
from pathlib import Path

F = 'app/ponto/services/fechamento.py'
COMP = 'ponto.tests.test_composicao_de_fatias_e_total.FatiaFiltraPeloDiaLocalTest.'
O85 = 'ponto.tests.test_o85_buraco_de_vinculo.DiaJulgadoDaFatiaEO85Test.'
PRE = 'ponto.tests.test_premarcacao_sem_marcos.PremarcacaoSemMarcosTest.'
CONTRATO = 'ponto.tests.test_contract_no_batida_date.ContractNoBatidaDateTest.test_registro_por_sitio'

D10 = O85 + 'test_RED_D10_descoberta_certa_nao_basta_para_apropriar_o_envelope'
D15 = O85 + 'test_RED_D15_FT_da_propria_passada_usa_dia_publicado'

MUT = [
    (1, F,
     '                             and (dia_julgado in _dias_da_fatia\n'
     '                                  or dia_julgado in (fatia_ini_busca, fatia_fim_busca))]\n',
     '                             and (dia_fisico in _dias_da_fatia\n'
     '                                  or dia_fisico in (fatia_ini_busca, fatia_fim_busca))]\n',
     [O85 + 'test_RED_D2_plantao_de_A_nas_duas_portas_com_B_entre_as_celulas',
      COMP + 'test_RED_D2_pk_julgada_na_vespera_entra_na_fatia_A']),

    (2, F,
     '    for batida, dia in batidas_geometria_com_dia:\n'
     '        batidas_por_dia.setdefault(dia, []).append(batida)\n',
     '    for batida, dia in batidas_geometria_com_dia:\n'
     '        batidas_por_dia.setdefault(dias_das_batidas.get(batida.pk), []).append(batida)\n',
     [PRE + 'test_RED_D5_geometria_fisica_independe_do_dia_julgado']),

    (3, F,
     '            batidas_fatia = [b for b, dia_fisico in batidas_com_dia\n'
     '                             if fatia_ini_busca <= dia_fisico <= fatia_fim_busca\n'
     '                             and (dia_julgado := dias_das_batidas.get(b.pk)) is not None\n'
     '                             and (dia_julgado in _dias_da_fatia\n'
     '                                  or dia_julgado in (fatia_ini_busca, fatia_fim_busca))]\n',
     '            dias_por_instante = {b.timestamp: dias_das_batidas.get(b.pk) for b, _ in batidas_com_dia}\n'
     '            batidas_fatia = [b for b, dia_fisico in batidas_com_dia\n'
     '                             if fatia_ini_busca <= dia_fisico <= fatia_fim_busca\n'
     '                             and (dia_julgado := dias_por_instante.get(b.timestamp)) is not None\n'
     '                             and (dia_julgado in _dias_da_fatia\n'
     '                                  or dia_julgado in (fatia_ini_busca, fatia_fim_busca))]\n',
     [COMP + 'test_RED_D2_duas_pks_em_um_instante_conservam_os_dias_do_juiz']),

    (4, F,
     '    if dias_das_batidas is None:\n'
     '        dias_das_batidas = dia_das_batidas(colab, ini, fim) if any(cargas) else {}\n',
     '    if dias_das_batidas is None:\n'
     '        from ponto.turnos import _carregar_dias_das_batidas\n'
     '        dias_das_batidas = (_carregar_dias_das_batidas(\n'
     '            [colab.pk], ini, fim, escalas_ata={colab.pk: escalas}\n'
     '        ).get(colab.pk, ([], {}))[1] if any(cargas) else {})\n',
     [PRE + 'test_RED_D_juiz_do_dia_le_geradora_da_vespera_fora_da_competencia']),

    (5, F,
     '                    chave = (motor.AUT_INTRA_MAX_S, tuple(id(e) for e in escalas),\n',
     '                    chave = (tuple(id(e) for e in escalas),\n',
     [PRE + 'test_RED_D_cargas_do_motor_so_compartilham_papeis_com_mesmo_teto']),

    (6, F,
     '            _com_batida = {_dias_das_batidas.get(b.pk) for b in batidas}\n',
     '            _com_batida = {timezone.localtime(b.timestamp).date() for b in batidas}\n',
     [O85 + 'test_RED_D7_dia_civil_da_saida_nao_dispara_passada_orfa',
      O85 + 'test_RED_D8_orfaos_espacados_nao_dobram_plantao_coberto',
      CONTRATO]),

    (7, F,
     '                _d_orf = _r_orfa.dia_da_jornada.get(id(_p_orf))\n',
     '                _d_orf = timezone.localtime(_p_orf.entrada).date()\n',
     [D10, D15, CONTRATO]),

    (8, F,
     '                _d_orf = _r_orfa.dia_da_jornada.get(id(_p_orf))\n',
     '                _d_orf = resultado.dia_da_jornada.get(id(_p_orf))\n',
     [O85 + 'test_controle_D9_orfao_verdadeiro_colado_na_vigencia', D10, D15]),

    (9, F,
     '                if _d_orf in _alvo:\n'
     '                    _orfaos_por_dia[_d_orf] = (_orfaos_por_dia.get(_d_orf, 0.0)\n'
     '                                               + (_p_orf.minutos_trabalhados or 0))\n',
     '                _orfaos_por_dia[_d_orf] = (_orfaos_por_dia.get(_d_orf, 0.0)\n'
     '                                           + (_p_orf.minutos_trabalhados or 0))\n',
     [D10]),

    (10, F,
     '            for _p_orf in (list(_r_orfa.periodos) + list(_r_orfa.periodos_ft)):\n',
     '            for _p_orf in _r_orfa.periodos:\n',
     [D15]),

    (11, F,
     '    batidas = batidas_apuraveis(None, batidas=batidas)\n'
     '    cargas = (batidas,) if batidas_da_geometria is None else (\n'
     '        batidas, batidas_apuraveis(None, batidas=batidas_da_geometria))\n',
     '    batidas = list(batidas)\n'
     '    cargas = (batidas,) if batidas_da_geometria is None else (\n'
     '        batidas, list(batidas_da_geometria))\n',
     [COMP + 'test_controle_D12_universo_apuravel_precede_o_mapa']),

    (12, F,
     ['                             and (dia_julgado := dias_das_batidas.get(b.pk)) is not None\n',
      '            _com_batida = {_dias_das_batidas.get(b.pk) for b in batidas}\n'],
     ['                             and (dia_julgado := dias_das_batidas.get(b.pk, dia_fisico)) is not None\n',
      '            _com_batida = {_dias_das_batidas.get(b.pk, timezone.localtime(b.timestamp).date()) for b in batidas}\n'],
     [COMP + 'test_RED_D14_pk_sem_resposta_fica_fora_e_e_contada',
      O85 + 'test_RED_D14_ausencia_de_resposta_nao_vira_orfao_pelo_dia_civil',
      O85 + 'test_RED_D14_consulta_fresca_O85_exclui_pks_sem_resposta',
      CONTRATO]),

    (13, F,
     '        if colab.pk not in barrados_na_leitura and batidas and escalas_periodo:\n',
     '        if colab.pk not in barrados_na_leitura and batidas:\n',
     [O85 + 'test_controle_D11_sem_cadastro_na_janela_nao_entra_no_O85']),
]


def main():
    if len(sys.argv) != 3:
        print(
            'Uso: python3 -I script.py <raiz da copia> <pasta de saida>',
            file=sys.stderr,
        )
        return 1

    raiz, saida = map(Path, sys.argv[1:])
    linhas_tsv = []

    for n, arquivo, antigo, novo, rotulos in MUT:
        try:
            original = (raiz / arquivo).read_bytes().decode('utf-8')
            originais = [antigo] if isinstance(antigo, str) else antigo
            trocas = [novo] if isinstance(novo, str) else novo

            if len(originais) != len(trocas):
                raise ValueError('Quantidades de trechos diferentes')

            alterado = original

            for i, (a, b) in enumerate(zip(originais, trocas), 1):
                ocorrencias = original.count(a)
                if ocorrencias != 1:
                    raise ValueError(
                        f'Trecho {i}: esperado count=1, obtido {ocorrencias}'
                    )
                if alterado.count(a) != 1:
                    raise ValueError(f'Trecho {i}: conflito entre substituicoes')

                alterado = alterado.replace(a, b, 1)

            if alterado == original:
                raise ValueError('Mutacao sem alteracao textual')

            compile(alterado, arquivo, 'exec')

            patch = ''.join(difflib.unified_diff(
                original.splitlines(keepends=True),
                alterado.splitlines(keepends=True),
                fromfile='a/' + arquivo,
                tofile='b/' + arquivo,
                n=3,
            ))

            if not patch:
                raise ValueError('Diff vazio')

            saida.mkdir(parents=True, exist_ok=True)
            destino = saida / f'M_{n}.patch'
            destino.write_bytes(patch.encode('utf-8'))
            linhas_tsv.append(f"M_{n}\t{' '.join(rotulos)}\n")

        except Exception as erro:
            print(f'M_{n}: {arquivo}: {erro}', file=sys.stderr)
            return 1

    try:
        (saida / 'rotulos.tsv').write_bytes(
            ''.join(linhas_tsv).encode('utf-8')
        )
    except OSError as erro:
        print(f'M_1 a M_13: rotulos.tsv: {erro}', file=sys.stderr)
        return 1

    return 0


if __name__ == '__main__':
    sys.exit(main())
```

| Mutante | Por que o teste deve cair | Há caminho em que sobrevive? | [nao verificado]
|---|---|---|
| M_1 | A perde as duas marcas do plantão e os 468 minutos. `test_composicao_de_fatias_e_total.py:312`, `test_o85_buraco_de_vinculo.py:315,320`. | **Sim.** Dia físico igual ao julgado. `fechamento.py:404-408`. |
| M_2 | A marca deslocada pelo mapa sai da janela geométrica. A lista esperada `[10,11]` fica vazia. `test_premarcacao_sem_marcos.py:440`. | **Sim.** Quando as datas julgadas preservam a distribuição física. `fechamento.py:269-270`. |
| M_3 | A segunda PK sobrescreve a primeira no mesmo instante. A lista esperada com uma marca fica vazia. `test_composicao_de_fatias_e_total.py:323`. | **Sim.** Instantes distintos ou PKs coincidentes com o mesmo dia julgado. `fechamento.py:404-408`. |
| M_4 | O julgamento histórico perde a geradora encerrada em 20/10. A sequência de julgamentos esperada muda. `test_premarcacao_sem_marcos.py:291`, `turnos.py:3228-3239`. | **Sim.** Mapa fornecido previamente ou candidatos históricos iguais aos explícitos. `fechamento.py:261-262,1023`, `espelho.py:1234`. |
| M_5 | No subcaso dos tetos diferentes, duas avaliações passam a uma. `test_premarcacao_sem_marcos.py:364-365`. | **Sim.** Tetos iguais ou demais componentes da chave diferentes. `fechamento.py:421-432`. |
| M_6 | D7 dispara passada órfã indevida. D8 amplia o envelope até o dia civil do plantão coberto. `test_o85_buraco_de_vinculo.py:366,392`. | **Sim.** Dias civis e julgados coincidentes. `fechamento.py:1061-1063`. |
| M_7 | D10 soma 468 minutos em dobro, elevando 948 para 1416. D15 perde o aviso esperado no `assertLogs` e a atribuição correta dos 240 minutos. `test_o85_buraco_de_vinculo.py:425,499-502`. | **Sim.** Entrada civil coincidente com o dia publicado e sem publicação ausente. `fechamento.py:1115-1121`. | [nao verificado]
| M_8 | Os IDs dos períodos da passada órfã ficam sem resposta no mapa da fatia. D9 perde 240 minutos, D10 perde 480 e D15 perde 240. `test_o85_buraco_de_vinculo.py:403,425,502`. | **Sim.** Ausência de passada órfã ou de períodos atribuíveis. `fechamento.py:1064,1114-1121`. |
| M_9 | Os 468 minutos já cobertos entram novamente no total, elevando 948 para 1416. `test_o85_buraco_de_vinculo.py:425`. | **Sim.** Todos os períodos publicados pertencem ao alvo. `fechamento.py:1119`. | [nao verificado]
| M_10 | D15 perde os períodos FT e o aviso esperado por `assertLogs`. O total passa de 240 para zero. `test_o85_buraco_de_vinculo.py:499-502,506`. | **Sim.** Passada órfã sem períodos FT. `fechamento.py:1114`. |
| M_11 | A PK retratada chega ao motor falso, alterando a lista esperada de marcas. `test_composicao_de_fatias_e_total.py:343`. | **Sim.** Inclusive D12 nas duas portas, pois ambas já filtram a carga. `fechamento.py:898`, `espelho.py:1082`. |
| M_12 | A PK desconhecida entra na fatia, dispara passada órfã indevida ou amplia seu envelope. `test_composicao_de_fatias_e_total.py:332`, `test_o85_buraco_de_vinculo.py:466,482`. | **Sim.** Mapa completo. `fechamento.py:406,1061`. |
| M_13 | A ausência de cadastro deixa de impedir a passada órfã. `test_o85_buraco_de_vinculo.py:434`. | **Sim.** Cadastro presente, ausência de batidas ou colaborador barrado. `fechamento.py:1060`. |

M6, M7 e M12 têm também o selo estrutural que detecta a nova projeção civil em `test_contract_no_batida_date.py:432`.

Os 13 mutantes passaram pela conferência de unicidade, `compile` e `git apply --check` em memória. Os 17 rótulos distintos tiveram classe e método confirmados na árvore. Morte efetiva dos mutantes e hash Git da cópia **[nao verificado]**.

## 22/12 20:42 · sessao 52d0a5154950 · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: achado | proximo: colher a medicao de 25/12 | onde: bin/crons_duracao.py:78

## 1. Já faz ou é produção?

É um achado operacional real. A recusa da agenda é intencional quando a duração medida ultrapassa o corredor. O ensaio instalado continua funcionando, conforme o dado fornecido. `app/config/crons.py:284-304`, `app/docs/RELATO.md:1083`.

| Componente | Efeito da recusa | Evidência |
|---|---|---|
| `crons.sh check` | RC 1 antes de comparar a agenda | `bin/crons.sh:18` |
| `crons.sh install`, inclusive `--seco` | Impedido | `bin/crons.sh:18-40` |
| Medição das 04:05 | Continua usando os horários instalados | `bin/crons_duracao.py:43-66` |
| Régua na árvore viva | Selo fabricante vermelho quando executado | `bin/tests/test_fabricante_seco.sh:233-255`, `bin/regua.sh:138-145` |
| Push pelo hook | Pode passar usando a cópia do SHA | `bin/pre-push.sh:27-42,65-74,144` |
| Deploy | Portão E2 consulta carimbo de hoje, status OK e existência do banco de ensaio | `bin/deploy.sh:126-150`, `bin/sombra.sh:546-569` |
| Placar A5 das 08:40 | A derivação dos esperados levanta antes de produzir o placar e seus alarmes | `app/core/management/commands/pipeline_placar.py:40-53,112-149` |
| Placar Code | Contadores de crons faltantes e excedentes podem apresentar falso zero | `bin/placar_code.sh:33-40` |
| Vigia de cron quebrado | Continua recebendo o RC 1 pelo envelope | `bin/cron_run.sh:22-35`, `bin/placar_code.sh:472-473` |

O efeito sobre a observação é relevante. O A5 perde também os alarmes consolidados de fio mudo e nunca bateu sem adesão. `app/core/management/commands/pipeline_placar.py:148-174`. A ocorrência efetiva dessa perda em produção é [nao verificado].

**Censo dos leitores**

- `render()` é consumido pelo comando Django, por `crons.sh`, pelo selo fabricante e pelos testes de documentação e derivação. `app/core/management/commands/crons.py:41-55`, `bin/crons.sh:18`, `bin/tests/test_fabricante_seco.sh:234`, `app/core/tests/test_crons_na_documentacao.py:7,43`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:81`.
- `crons_duracao.json` é lido por `_dur_medida()` e pelo próprio medidor para conservar valores anteriores quando faltam amostras. `app/config/crons.py:154-168`, `bin/crons_duracao.py:102-125`.
- `DUR_MAX_S` alimenta `inicio_derivado()` e `duracao_s()`. Este último serve aos prazos dos encadeados, disparos diários e contrato de sobreposição. `app/config/crons.py:284-295`, `app/config/orcamento_cron.py:17-81,98-112`.
- Os demais leitores diretos em selos estão em `app/chamados/tests/test_contract_crons.py:264-459`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:79-195`, `app/chamados/tests/test_jv4a_elo_encadeado_tem_log.py:34-38`, `app/core/tests/test_orcamento_cron.py:3-18`, `app/core/tests/test_crons_marca_cobre_install.py:12-14`, `bin/tests/test_furo_encadeado_ao_cartorio.sh:47-51` e `bin/tests/test_medicao_de_cron_nao_expira.sh:118-127`.

A derivação preguiçosa preserva a consulta das correntes e do próprio bloco da sombra. O bloco exclui os RAW antes de perguntar o horário. `app/config/crons.py:97-114,1962-2008,2062-2068`.

## 2. Quanto afeta?

**A noite de 17/12 sai da janela em 25/12.** O corte é inclusivo pela data de início da corrida. Em 24/12, o corte ainda é 17/12. `bin/crons_duracao.py:78,92`.

A fórmula real é:

```text
corte = hoje - 7 dias
p95 = sorted(vs)[int(round(0.95 * (len(vs) - 1)))]
dur_s = max(30, int(round(p95 * 1.5)))
dur_min = ceil(dur_s / 60)
```

Entram corridas com duração inteira, exit 0 ou 2 e horário compatível com o crontab instalado. O `round` é o do Python. `bin/crons_duracao.py:31-36,43-101`, `app/config/crons.py:291-292`.

| Conta | 22/12 | 25/12, considerando somente amostras conhecidas que permanecerão |
|---|---:|---:|
| P95 bruto | 9.289 s | 8.906 s |
| Com folga | 13.934 s | 13.359 s |
| Minutos arredondados para cima | 233 | 223 |
| Corredor disponível | 225 | 225 |
| Sobra | **−8 min** | **+2 min** |

Fontes da conta: anexo `x_1_tempos.txt:8-15`, `bin/crons_duracao.py:69-101`, `app/config/crons.py:191,241-242,291-304`.

As noites de 23, 24 e 25/12 ainda são [nao verificado]. Para caber, o P95 bruto precisa ficar em até 9.000 segundos. `app/config/crons.py:291-295`.

O registro de `app/docs/BACKLOG.md:3527` indica 24/12 e três minutos de sobra. A função real e as amostras fornecidas dão 25/12 e dois minutos de sobra.

Colaboradores, dias de folha e dinheiro afetados são [nao verificado].

## 3. Cabe em saída existente?

**(a) Esperar a janela virar.**

Preserva o ensaio completo, o backup e a agenda instalada. Custo de três dias com instalação de crons impedida, régua viva potencialmente vermelha e A5 comprometido. A própria medição das 04:05 pode recuperar a agenda. `bin/crons_duracao.py:43-101`, `bin/crons.sh:14-18`, `app/core/management/commands/pipeline_placar.py:40-53`.

**(b) Mover o vizinho.**

O primeiro horário matematicamente possível para o backup seria **04:08**. É necessário acomodar também a sequência existente.

- Medição às 04:05, métricas às 04:07, scores às 04:09, reload às 04:16 e piso do eval às 04:06. `app/config/crons.py:351-359,435-438,635-639`.
- O backup percorre os tenants serialmente, produz dumps, verifica sua leitura e conserva 14 dias. `scripts/backup_all.sh:5-8`, `scripts/backup_tenant.sh:4-17`.
- A variante convencional da sombra consome esses backups. A sombra da virada produz seus próprios dumps. `bin/sombra.sh:330-344`.
- A proteção das raias impede concorrência com o backup entre 03:40 e 04:45. `bin/trava.sh:22-50`, `app/core/esteira_vigia.py:382-390,572`.

A duração viva dos demais crons e a viabilidade de uma nova grade inteira são [nao verificado].

**(c) Encurtar o ensaio.**

| Etapa serial existente | Local |
|---|---|
| Garantir banco e extrair dumps de juliani e public | `bin/sombra.sh:327-342` |
| Recriar banco, restaurar public e juliani, verificar restauração | `bin/sombra.sh:346-389` |
| Capturar classificação, mascarar dados e validar selo | `bin/sombra.sh:391-402` |
| Comparar catálogo, migrations e completude, carimbar | `bin/sombra.sh:411-452` |
| Importar lavra e derivar bloco da agenda | `bin/sombra.sh:454-475` |
| Repor lavra e executar cada comando em sequência | `bin/sombra.sh:476-513` |
| Consolidar resultados, carimbar e publicar captura | `bin/sombra.sh:514-542` |

As consultas independentes de completude e catálogo são candidatas a paralelismo. Os dois dumps também podem ser estudados, sujeito à consistência requerida e à carga em produção. O SHA-256 já corre simultaneamente à restauração. `bin/sombra.sh:330-368,411-451`.

O bloco compartilha banco e lavra, além de preservar a ordem dos encadeados. A independência entre seus comandos é [nao verificado]. `bin/sombra.sh:490-512`, `app/config/crons.py:2049-2093`.

Já há medição suficiente para investigar a origem:

- Duração total pelo envelope. `bin/cron_run.sh:7-13`.
- Espera da trava. `bin/sombra_trava.sh:17-31`.
- Segundos por comando em `resultado.tsv` e `resultado_hist/`, excluindo a reposição anterior da lavra. `bin/sombra.sh:504-524`.

A distribuição dos 9.289 segundos pelas etapas é [nao verificado]. Mesmo encurtando as próximas corridas, a amostra de 17/12 permanece no P95 até sair da janela. `bin/crons_duracao.py:69-101`.

**(d) Usar outra saída existente.**

O incremental exige base completa do dia, mede sua duração e declara a cobertura da janela. Conserva o status anterior do ensaio. `bin/sombra.sh:194-231`.

O portão por comando tocado já está registrado como alternativa, condicionado à cura de escala. Exigiria alterar a cobertura E2. `app/docs/BACKLOG.md:920`. Sua implementação em produção é [nao verificado].

## 4. Depende de juiz ou arquivo em obra?

| Saída | Arquivos envolvidos |
|---|---|
| Esperar | `app/config/crons_duracao.json`, pelo escritor existente `bin/crons_duracao.py:124-125` |
| Mover agenda | `app/config/crons.py`, `app/docs/CRONS.md`, selo `app/core/tests/test_cron_mede_as_0405.py:16-20` |
| Encurtar | `bin/sombra.sh` ou código dos comandos identificados pelo histórico. Arquivos específicos [nao verificado] |
| Portão por comando | `bin/deploy.sh`, lógica de cobertura da sombra e respectivos selos |

`app/config/crons.py` permanece exclusivo do Opus, conforme `CLAUDE.md:331-335` e `bin/codex_pergunta.sh:328`. `bin/deploy.sh` também permanece no residual exclusivo, conforme `bin/codex_pergunta.sh:351-358`.

Há ainda a trilha B já registrada, `CRON-15-FIM-B-0512-1102`, que pretende disparar os dependentes pelo fim da sombra e exige um escritor por vez em `crons.py`. `app/docs/BACKLOG.md:888`. Seu estado atual é [nao verificado]. Se ainda estiver viva, a alteração de agenda pertence à obra dona, conforme `CLAUDE.md:273-276`.

## 5. Apetite

Tetos propostos, sujeitos à decisão de abertura prevista em `CLAUDE.md:277-282`.

| Saída | Voltas |
|---|---:|
| Esperar e colher a medição | 0 de construção, 1 de conferência |
| Mover a agenda | 2 |
| Investigar histórico e executar uma cura de escala comprovada | 2 |
| Portão por comando | 3, dentro da obra já registrada |

Os custos efetivos dessas voltas são [nao verificado].

## Decisão

**Não abrir obra independente agora. Recomendo esperar a medição de 25/12 e conferir o `crons.sh check` existente.** A saída tem custo de construção zero, preserva a cobertura do ensaio e pode recuperar a agenda pela própria renovação da janela. `CLAUDE.md:270-283`, `bin/crons_duracao.py:78-101`.

Ficam [nao verificado] as próximas durações, a ocorrência dos alarmes em produção, o custo de cada etapa, eventuais crons aguardando instalação e o estado atual da trilha B.

## 22/12 20:42 · sessao 48bbd4a85a4c · - · - · origem=Ronald (tmux)

**P1 — problema de produção, com raio delimitado.**

- Instalação e comparação de toda a agenda impedidas, inclusive instalação seca. O render falha antes de ler ou alterar o crontab instalado. `bin/crons.sh:14-40`.
- `crons_duracao.py` continua medindo pelo crontab realmente instalado e escreve antes do render. `bin/crons_duracao.py:43-66`, `bin/crons.sh:14-18`.
- Vigia A5 das 08:40 perde a comparação inteira e os alarmes de fio mudo e nunca bateu sem adesão, pois pergunta o horário da sombra antes de ler medições. `app/config/crons.py:803`, `app/core/management/commands/pipeline_placar.py:40-53`, `:112-114`, `:148-149`.
- Placar Code engole falha e conta somente linhas do diff, portanto falsa ausência de divergência. `bin/placar_code.sh:33-39`, `:460-461`. Vigia independente de cron quebrado continua lendo rc do envelope. `bin/cron_run.sh:11-35`, `app/core/services/crons_quebrados.py:24-48`, `:57-73`.
- Sombra e cadeia de cartório preservadas pelo agendamento preguiçoso. `app/config/crons.py:97-114`, `:1962-2006`, `:2062-2068`, `app/config/orcamento_cron.py:32-50`.
- Deploy lê carimbo de hoje, status OK e existência do banco de ensaio, além do reload instalado. `bin/deploy.sh:126-150`, `:284`, `:404`, `bin/sombra.sh:545-568`, `bin/selo_reciclagem.sh:70-79`.
- Régua viva efetivamente executada cai no selo fabricante. O atalho de régua ainda compara somente `.py` e `.html`, podendo pular o selo quando só JSON mudou. `bin/tests/test_fabricante_seco.sh:233-255`, `bin/regua.sh:25-45`, `:84-94`, `:138-145`.
- Push testa o commit materializado, não a árvore viva, e não roda todos os selos de host. JSON sujo impede equivalência para reaproveitar carimbo, mas sozinho não barra push. `bin/pre-push.sh:12-16`, `:27-42`, `:65-74`, `:144`. O pre-commit só barra divergência dos próprios arquivos staged. `bin/index_vs_arvore.sh:61-77`.
- Vigia da árvore pode pegar JSON vivo via rsync ou ficar cego via fallback HEAD. `bin/vigia_arvore.sh:36-59`, `:75-88`. Resultado real [nao verificado].
- Gerador de diagrama atualmente exclui RAW antes de consultar horário, logo a sombra não o derruba por essa via. `app/core/management/commands/gerar_diagrama.py:166-172`.

O leitor do JSON é `_dur_medida`, além da leitura do próprio valor anterior pelo medidor. `app/config/crons.py:154-168`, `bin/crons_duracao.py:102-118`. Os consumidores diretos de `DUR_MAX_S` em produção são `inicio_derivado` e `orcamento_cron.duracao_s`, este último alimentando prazos de corrente e orçamento/colisões da grade. `app/config/crons.py:284-296`, `app/config/orcamento_cron.py:17-50`, `:61-112`. Os leitores diretos de `render` são o management command, selo fabricante e testes de documentação/cron longo. `app/core/management/commands/crons.py:21,55`, `bin/tests/test_fabricante_seco.sh:234`, `app/core/tests/test_crons_na_documentacao.py:7,43`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:81,401`.

## 22/12 20:41 · sessao 456fab45326d · - · - · origem=Ronald (tmux)

**3b — Mover o vizinho.** O primeiro horário admissível é 04:08 (00:13 + 233 min + 2 min), exigindo mover conjuntamente o `backup_all.sh`, a medição das 04:05, as métricas das 04:07 e os scores das 04:09, preservando a sequência declarada até o reload das 04:16. O selo B6 inclui os RAW. `app/config/crons.py:237-242,309,351-359,435-438`; `app/chamados/tests/test_contract_crons.py:354-373`.

- O backup percorre os tenants serialmente, valida os arquivos e retém 14 dias. `scripts/backup_all.sh:5-8`; `scripts/backup_tenant.sh:4-17`.
- A sombra agendada usa dump próprio. A modalidade `--refazer` sem `--dump-agora` continua lendo os backups. `bin/sombra.sh:330-344`; `app/config/crons.py:385-386`.
- A janela de proteção do backup fecha todas as raias entre 03:40 e 04:45. Dinheiro nos dias úteis fecha desde 03:00. O integrador consulta essas portas, e o vigia consome a janela. `bin/trava.sh:25-38`; `bin/integrador.sh:18-23`; `app/core/esteira_vigia.py:64-65,382-390,572`.
- Na medida da cópia, uma grade candidata seria 04:08 backup, 04:11 medição, 04:14 métricas, 04:17 scores, 04:25 reload. Permaneceria dentro da proteção até 04:45. Durações vivas e validação integral [nao verificado]. `app/config/crons_duracao.json:11-17,56`; `app/docs/CRONS.md:40`.

**4 — Arquivos e dependências.** Mover a agenda toca `app/config/crons.py`, `app/docs/CRONS.md`, `app/docs/INFRA.md`, o selo que fixa 04:05 e referências do medidor. `app/docs/CRONS.md:7-10`; `app/docs/INFRA.md:58-63`; `app/core/tests/test_cron_mede_as_0405.py:16-20`; `bin/crons.sh:12`. Reavaliar também o piso 04:06 do noturno. `app/config/crons.py:635-639`.

`crons.py` é exclusivo do opus. `CLAUDE.md:331-335`; `bin/codex_pergunta.sh:328,963`. A obra registrada CRON-15-FIM-B-0512-1102 também consome esse arquivo, e o registro explicita um escritor por vez. Ela serializa somente `pre_fechamento` e `health_crawl`. `app/docs/BACKLOG.md:888`; `app/docs/RELATO.md:11066`. Estado efetivo da obra e posse atual do arquivo [nao verificado].

O portão por comando já foi registrado como obra SOMBRA-PORTAO-POR-COMANDO, mas requer alterar `bin/deploy.sh`, exclusivo do opus na pétrea. `app/docs/BACKLOG.md:920`; `bin/codex_pergunta.sh:351-358`; `CLAUDE.md:345-355`.

**5 — Apetite proposto.** Esperar vale zero voltas de construção e uma de conferência. Mover a grade vale duas voltas. Encurtar na origem vale uma leitura do histórico existente e uma correção comprovada, teto de duas voltas. Alterar o portão pertence à obra já registrada. Estimativas [nao verificado].

## 22/12 20:40 · sessao f23387cf20e9 · - · - · origem=Ronald (tmux)

**3(c) — Encurtar o ensaio**

- `--refazer --dump-agora` garante o banco de ensaio, faz sequencialmente os dumps juliani/public de produção, recria o banco sombra, restaura public e juliani (SHA-256 simultâneo ao restore juliani), captura classificação pré-máscara, aplica máscara geral, pessoal e selo, compara catálogo/migrations/completude e carimba REFEITA/DIVERGE. `bin/sombra.sh:327-432`, `:437-452`.
- `--bloco` importa a lavra de produção, deriva a lista da própria árvore, ensaia comandos sequencialmente no mesmo banco, repõe lavra antes de cada comando, contabiliza resultados, carimba e publica captura quando OK. `bin/sombra.sh:454-542`.
- Consultas de comparação somente leitura podem ser concorrentes, assim como potencialmente os dumps. Ganho e carga adicional em produção [nao verificado]. Restore, captura, máscaras e selo têm dependências de ordem. Os comandos do bloco compartilham estado, lavra e ordem da agenda, inclusive encadeados. Paralelizá-los genericamente mudaria a semântica do ensaio. `bin/sombra.sh:330-431`, `:490-512`; `app/config/crons.py:2049-2093`.
- Já existem: duração total de cada cron (`bin/cron_run.sh:7-13`), espera individual da trava (`bin/sombra_trava.sh:17-31`), horário registrado após refazer e bloco (`bin/sombra.sh:430,530`) e segundos por comando, excluindo a reposição da lavra, em `resultado.tsv` e histórico diário (`bin/sombra.sh:504-524`). Atribuição dos 9.289 segundos às etapas [nao verificado].

**3(d) — Alternativas existentes**

- Incremental mantém a cobertura da janela, exige base completa do dia, mede sua duração e declara que o bloco não passou sobre a janela atualizada. `bin/sombra.sh:194-216`. A mudança para portão por comando tocado foi registrada em `app/docs/BACKLOG.md:920`; implementação [nao verificado].
- `--refazer` sem `--dump-agora` usa os dumps existentes, exigindo dump do dia para divergência zero. Às 00:13 dependeria de backup anterior à agenda atual. `bin/sombra.sh:339-342,425`; `app/config/crons.py:227-242,309`.
- `--sem-sombra "motivo"` existe como exceção do deploy, mas rotina foi expressamente proibida pelo aval da virada. `bin/deploy.sh:144-147`; `app/docs/PROMPTS.md:3467`.

**Arquivos e apetite.** Medir o histórico existente pode tomar uma volta somente leitura. Otimizar a origem dependerá dos comandos identificados, seus serviços e provas de equivalência. Alterar a orquestração toca `bin/sombra.sh`, o isolamento de CPU é regido por `bin/recursos.sh:37-61` e mudar cobertura envolve `bin/deploy.sh`. Os arquivos específicos da cura e número de voltas [nao verificado].

O precedente manda medir por comando e curar escala na origem (`app/docs/CORTES.md:602`). A agenda atual prevê decisão de agenda quando estourar os 225 minutos (`app/config/crons.py:239`). O achado de 22/12 está registrado como ainda sujeito à ENTRADA-DE-OBRA (`app/docs/BACKLOG.md:3527`).

## 22/12 20:40 · sessao 4401f5ee9a47 · - · - · origem=Ronald (tmux)

Mutantes M9–M13 conferidos e encaminhados ao agente principal. Os rótulos correspondem a métodos existentes em `test_o85_buraco_de_vinculo.py:409,430,455,470,484` e `test_composicao_de_fatias_e_total.py:325,336`.

M11 exige o teste direto com mapa contendo a PK retratada, pois as duas portas reais já filtram as cargas (`fechamento.py:898`, `espelho.py:1082`). Morte efetiva dos mutantes [nao verificado]. [nao verificado]

## 22/12 20:40 · sessao b73ddc5ed33d · - · - · origem=Ronald (tmux)

M1–M4 conferidos por leitura estática. Rótulos completos, trechos únicos e asserções foram enviados ao agente principal. A morte efetiva permanece [nao verificado].

## 22/12 20:39 · sessao a8a50ae636ed · - · - · origem=Ronald (tmux)

M5–M8 conferidos por leitura estática. Os respectivos trechos são únicos em `app/ponto/services/fechamento.py:421,1061,1115`, e os rótulos existem nas classes de teste indicadas ao agente principal.

M7 merece atenção especial. Em D15, a remoção da publicação do dia também elimina o aviso esperado por `assertLogs`, podendo causar falha antes da asserção de minutos (`app/ponto/tests/test_o85_buraco_de_vinculo.py:500,502,506`).

A execução dos mutantes permanece [nao verificado].

## 22/12 20:25 · sessao 9bda00524f78 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, resolver dublês fora do recorte e rodar suite | onde: app/ponto/tests/test_ramo2_heranca_vao.py:25

**LEI-AKITA:** origem=fechamento.py:404,1060,1114, testemunha=turnos.py:3041 e ResultadoMes.dia_da_jornada, RED=D2/D7/D10/D14/D15/cl1d, quem-mais-le=mensal/espelho/DiaPago, juizes novos=0, padrao=Single Source of Truth

**CASO-DE-ORIGEM:** D2, células A/B/A, plantão de 23:50–07:50 batido às 00:02–07:50. Gabarito pela L-020 e L-085: A recebe 468 minutos, B recebe zero, um par. Teste pelas duas portas em `app/ponto/tests/test_o85_buraco_de_vinculo.py:282`. Execução [nao verificado].

## Entrega

A cura dos três sítios foi construída na cópia sobre a BASE indicada.

- **D1/D2.** Mapa histórico por PK entregue pelo mensal e pelo espelho. Busca física, geometria e juízos de virada preservados. (`app/ponto/services/fechamento.py:255,404,898,1019`, `app/ponto/services/espelho.py:1231`)
- **D3/D4.** Descoberta O85 pelo mesmo mapa, descontada a cobertura. Apropriação pelo dia publicado pela própria passada órfã, inclusive FT. (`app/ponto/services/fechamento.py:1060,1113`)
- **D5.** Ausências de resposta excluídas e contabilizadas em log. Consulta fresca O85 também respeita o mapa do ato. (`app/ponto/services/fechamento.py:263,1085,1115`)
- **D6.** Carga histórica independente dos candidatos explícitos do motor. Reutilização dos papéis do motor condicionada à identidade, ordem e teto da carga. (`app/ponto/services/fechamento.py:420`, `app/ponto/turnos.py:3236`)
- **D7.** Registro da projeção física como P e retirada das duas derivações civis O85. (`app/ponto/tests/test_contract_no_batida_date.py:337`)

**ARQUIVOS:** os sete autorizados, conforme `git status` da cópia.

## Contadores medidos

| Contador | BASE | Cópia |
|---|---:|---:|
| Dívida J | 28 | 25 |
| B1 — fatia | 2 | 1 |
| B1 — fechamento mensal | 14 | 12 |
| Ocorrências de derivação | 98 | 95 |
| Contador agregado de derivações | 47 | 47 |

Os quatro testes lexicais das catracas passaram localmente. A BASE efetiva tinha 28 sítios J. (`app/ponto/tests/test_contract_no_batida_date.py:406`, `app/core/tests/test_medida_turno_do_par.py:39,303`)

## RED-CERTO

Casos escritos antes da alteração produtiva, com relógio congelado. A tabela contém o resultado esperado pela regra e o motivo do RED na BASE. A execução comportamental permanece [nao verificado].

Referências abreviadas relativas a `app/ponto/tests/`.

| Caso | Gabarito e comportamento esperado na BASE | Teste | [nao verificado]
|---|---|---|
| D1 | Controle, 468 min em D | `test_o85_buraco_de_vinculo.py:278` |
| D2 | A=468, B=0. BASE exclui as marcas de A | `test_o85_buraco_de_vinculo.py:282` |
| D3 | A=468, B=240 | `test_o85_buraco_de_vinculo.py:323` |
| D4 | Controle da troca definitiva, 468 min | `test_o85_buraco_de_vinculo.py:333` |
| D5 | 240/300 min, descanso de 4 h, geometria física preservada | `test_premarcacao_sem_marcos.py:295,417` |
| D6 | 468 na competência 12, zero na 01 | `test_o85_buraco_de_vinculo.py:336` |
| D7 | BASE dispara indevidamente a passada O85 | `test_o85_buraco_de_vinculo.py:361` |
| D8 | 708 min. BASE candidata também o dia civil 10/12 | `test_o85_buraco_de_vinculo.py:383` |
| D9 | 240 min órfãos adicionais, preservação das rubricas | `test_o85_buraco_de_vinculo.py:394` |
| D10 | 948 min. BASE pode apropriar novamente os 468 cobertos | `test_o85_buraco_de_vinculo.py:409` |
| D11 | Controle, zero de pagamento automático sem cadastro | `test_o85_buraco_de_vinculo.py:430` |
| D12 | Retratada excluída de ambas as cargas | `test_composicao_de_fatias_e_total.py:336`, `test_premarcacao_sem_marcos.py:386` |
| D13 | Marca sem reclamante recebe o dia do juiz, zero de par | `test_o85_buraco_de_vinculo.py:443` |
| D14 | PK ausente excluída e contada. BASE admite pelo dia civil | `test_composicao_de_fatias_e_total.py:325`, `test_o85_buraco_de_vinculo.py:455,470` |
| D15 | FT publicado de 240 min. Período sem publicação excluído | `test_o85_buraco_de_vinculo.py:484` | [nao verificado]
| D16 | Controle diurno, 240 min, cobertura e carimbos iguais | `test_o85_buraco_de_vinculo.py:509` |

**Cl1d.** Geradora histórica encerrada em 20/10 reivindica 06:00 e recusa a ata seguinte. O motor conserva a resposta da sua carga explícita. Selo adicional exige uma avaliação para cargas equivalentes e avaliações distintas quando muda o teto. (`test_premarcacao_sem_marcos.py:241,326`)

## Treze mutantes para a sessão

Referências relativas a `app/ponto/services/fechamento.py`. Morte efetiva dos mutantes [nao verificado].

| # | Alteração a aplicar temporariamente | Teste que deve morder | [nao verificado]
|---|---|---|
| 1 | Em `:404`, substituir o dia julgado por `dia_fisico` | D2, ambas as portas |
| 2 | Em `:270`, agrupar a geometria pelo dia do mapa | D5, geometria física |
| 3 | Em `:404`, converter o mapa para chave `timestamp` e consultar pelo instante | Duas PKs coincidentes, `test_composicao_de_fatias_e_total.py:314` |
| 4 | Em `:262`, chamar `_carregar_dias_das_batidas` restringindo `escalas_ata` aos candidatos da fatia | Cl1d, geradora de 20/10 |
| 5 | Em `:420`, retirar `motor.AUT_INTRA_MAX_S` da chave do memo | Cl1d, cargas com tetos distintos |
| 6 | Em `:1060`, restaurar `timezone.localtime(b.timestamp).date()` | D7/D8 |
| 7 | Em `:1114`, restaurar `timezone.localtime(_p_orf.entrada).date()` | D10/D15 |
| 8 | Em `:1114`, trocar `_r_orfa.dia_da_jornada` por `resultado.dia_da_jornada` | D9/D10/D15 |
| 9 | Em `:1119`, retirar a condição `_d_orf in _alvo` | D10 |
| 10 | Em `:1113`, iterar somente `_r_orfa.periodos` | D15 |
| 11 | Em `:256`, retirar a filtragem `batidas_apuraveis` das cargas | D12 |
| 12 | Em `:404` e `:1060`, usar o dia civil quando faltar a PK no mapa | D14 |
| 13 | Em `:1059`, retirar `and escalas_periodo` da guarda O85 | D11 |

## Recorte e pendências

**leitores:** mensal e espelho, total O85, lavras motor e oráculo. (`fechamento.py:1019,1290,1496,1559`, `espelho.py:1231`)

**escritores:** composição das fatias, mapa O85, mensal e DiaPago. (`fechamento.py:436,459,1119,1428`, `dia_pago.py:303,395`)

**leis lidas:** L-001, L-002, L-020, L-025, L-085, L-090, L-103, L-110, L-113 e L-132 (`app/docs/LEIS.md:59,60,71,76,119,125,131,138,155,160`). Perguntas de lei novas: zero.

**Bloqueios fora dos ARQUIVOS autorizados:**

- `app/ponto/tests/test_ramo2_heranca_vao.py:24,142` precisa fornecer PKs e respostas julgadas nas chamadas em memória.
- `app/ponto/tests/test_feriado_um_juiz.py:1091,1145` precisa alimentar o mapa para as PKs fictícias.
- `app/ponto/tests/feriado_um_juiz_mutantes.py:857` precisa conferir o novo argumento no dublê da porta.
- O alerta de interjornada solicitado em D5 consta como obra registrada, ainda sem construção. O teste cobre as jornadas e as quatro horas de descanso. O alerta permanece pendente da obra INTERJORNADA-ALERTA. (`app/docs/BACKLOG.md:2195`)

Os sete arquivos passaram na análise sintática e no `git diff --check`. Sete testes existentes do escritor e de turnos abertos passaram em execução sem banco. A tentativa de executar `test_razao_sobra_c11_sem_banco` encontrou ausência de `django.db` no ambiente. [nao verificado]

**Impacto:** a medida fornecida permanece 1 pessoa/dia na competência 11 e 2 pessoas/dias na 12, com 63,07 minutos de exposição, em 601 pessoas (`app/docs/RELATO.md:1362` e anexo x₂). DIFF financeiro posterior à cura, REDs comportamentais, mutantes, suite inteira e certificação pelo Code e opus [nao verificado].

Volta de construção encerrada com os sete arquivos modificados e HEAD na BASE. Sem commit. [nao verificado]

## 22/12 20:23 · sessao bcd797d1de13 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os selos, M8 e suite; opus final | onde: app/core/views_gestao_campo.py:10

**Cura entregue:** uma linha de produção alterada. AST, compilação em memória e `git diff --check` passaram (`app/core/views_gestao_campo.py:10`).

**Leitores:**

- Endereço oculto — `app/core/views_gestao_campo.py:14`.
- Chamados — `app/chamados/views.py:681`.
- Quadro SUPERVISÃO, consumidor do contexto — `app/templates/chamados/meu_atendimento.html:50`.

**Custo no navegador:** previsão de zero consultas adicionais no render completo. `tem_acao` usa `get_all_permissions()` (`app/colaboradores/mixins.py:331`), leitura que a tela já solicita pelo processador de contexto da IA (`app/config/settings/base.py:84`, `app/core/context_processors_ia.py:30`, `app/core/ia_acoes.py:69`). O cache de permissões do Django permite reutilizar essa leitura. Contagem efetiva de SQL [nao verificado].

**M8 — mutante que restaura a ordem antiga**, com três linhas de contexto:

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -7,7 +7,7 @@ from core.utils import carimbo_app
 
 
 def gestao_campo_liberada(request):
-    return tem_acao(request.user, 'gestao_campo') and carimbo_app(request) is not None
+    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
 
 
 def gestao_campo(request):
```

Quem mata M8 é `test_MORDE_nenhuma_rota_responde_sem_sessao`, conforme o RED fornecido em x_2 (`app/core/tests/test_rota_pede_sessao.py:265`). Execução após a cura e resultado dos 13 testes existentes [nao verificado].

except/fallback novos no diff: 0, esperado 0 (`app/core/views_gestao_campo.py:10`).

LEI-AKITA: origem=app/core/views_gestao_campo.py:10, testemunha=app/colaboradores/mixins.py:322, RED=app/core/tests/test_rota_pede_sessao.py:265, quem-mais-le=app/chamados/views.py:681, juizes novos=0, padrao=porta / gate do pai (app/docs/GLOSSARIO.md:33).

## 22/12 20:14 · sessao 7013433496d5 · O121 · censo · origem=Code

RESUMO: achado | proximo: medir a parcela removivel por T1 e T2, fechar o RED e construir na ordem da obra | onde: app/colaboradores/services/calendario.py:201-237

## 1. ENTRADA-DE-OBRA

**(1) Já faz ou é produção?**

É uma regressão de desempenho do produto. A fatia 1/3 passou a ensaiar antecipadamente o que o administrador poderia executar. O custo nasce nessa oferta, que atende tanto ao calendário quanto à gaveta. `app/colaboradores/services/calendario.py:201-237`, `app/colaboradores/services/drawer.py:133-143`

**(2) Quanto afeta?**

Medianas das leituras do x_2, considerando separadamente cada tela.

| Acima de 3 s | Base | Fatia 1/3 |
|---|---:|---:|
| Calendário | 0/20 | 6/20 |
| Gaveta | 0/20 | 10/20 |
| Pelo menos uma das telas | 0/20 | 11/20 |

Fonte: `x_2_tempo_medido.txt:6-45,51-90`.

Os 20 colaboradores somam 305 dias pendentes. Os três casos destacados apresentam os seguintes custos.

| Pessoa | Pendentes | Calendário base → obra | Consultas base → obra | Gaveta base → obra | Consultas base → obra |
|---|---:|---:|---:|---:|---:|
| col926 | 25 | 1.340 → 7.294 ms | 138 → 1.034 | 1.836 → 6.360 ms | 443 → 1.128 |
| col607 | 28 | 1.229 → 3.330 ms | 84 → 647 | 2.095 → 4.632 ms | 821 → 1.428 |
| col829 | 6 | 1.448 → 2.412 ms | 216 → 305 | 2.024 → 6.542 ms | 624 → 1.036 |

Fonte: `x_2_tempo_medido.txt:10-13,40-41,55-58,85-86`. Medianas da gaveta arredondadas.

Falta medir na frota, por empresa e competência, quantos colaboradores e dias efetivamente chegam ao simulador, quantos ensaios cada dia exige, quantas testemunhas de horário são consultadas e quantas chegam ao ramo do par. O universo de retenção da folha e o universo das ofertas possuem predicados distintos. `app/folha/fora_da_folha.py:129-168`, `app/colaboradores/services/calendario.py:96-104,191-237`

Minutos de espera são a grandeza relevante nesta entrada. Alteração em minutos de jornada ou dinheiro permanece [nao verificado].

**(3) Cabe em saída que já existe?**

Cabe na alimentação das autoridades existentes, dentro da própria O121. As duas telas já compartilham `contexto_calendario`. A composição dos fechos já possui memo. A grade já aceita carga. `app/colaboradores/services/drawer.py:142`, `app/ponto/services/fechamento.py:2026-2077`, `app/escala/utils.py:1409-1445`

**(4) Depende de juiz em obra?**

Sim. A **DIA-DA-BATIDA-JUIZ-UNICO** está viva, com a causa D em construção, nos três sítios de `fechamento.py:396,1048,1090`. A causa F também alcança `escala/utils.py` e `turnos.py`. `app/docs/BACKLOG.md:1941`, `app/docs/RELATO.md:1056,1187,1193`

O corte de desempenho permanece na fatia já registrada da O121. Qualquer mudança na decisão de pertença das marcas pertence à DIA. A junção precisa respeitar essa dependência, conforme `CLAUDE.md:273-276` e `app/docs/BACKLOG.md:1414`.

**(5) Apetite**

Proponho **duas voltas**, T1 na primeira e T2 na segunda, caso necessária. O teto atende ao rito de `CLAUDE.md:277-283`. A suficiência das duas intervenções na sombra permanece [nao verificado].

## 2. Conferência do x_1 nesta árvore

| Arquivo | Conferência |
|---|---|
| `app/colaboradores/services/calendario.py` | A carga chega a `_marcos_do_dia`, mas o simulador recebe somente as marcas cruas. O memo chega à tarefa e aos vetos de Trabalhou, flip e feriado. Falta na testemunha de horário. Linhas 126, 162-184, 201-237, 432-444, 942. |
| `app/ponto/services/veredito_celula.py` | A primeira grade é reutilizada quando não há flips. O histórico apurável inteiro continua alimentando cada ensaio. Linhas 403-414, 472-489. |
| `app/ponto/services/simular_dia.py` | `grade_dia` transmite `janela_ensaio` e `historico_apuravel`, mas omite `carga`. Linhas 5-9. |
| `app/escala/utils.py` | O construtor aceita carga para vínculos e células. DNA, folgas e overlays continuam com leituras próprias. O ramo de ensaio ainda chama o pareador avulso duas vezes. Linhas 1437-1473, 1566-1625, 2022-2078. |
| `app/ponto/turnos.py` | O carregador histórico continua aceitando `batidas_lidas`, `celulas_lidas`, `escalas_ata` e marcas reapresentadas. Os sítios relevantes do x_1 estão agora em 3154-3247 e 3389-3398. |
| `app/chamados/services/materializacao.py` | A derivação já aceita carga. A testemunha permanece avulsa, inclusive nas composições de fechos. Linhas 522-606, 689-787, 890-955, 1008-1100. |
| `app/chamados/services/validacao.py` | `entrega_que_barra_a_validacao` continua sem receber memo. Linhas 214-229. |
| `app/ponto/services/fechamento.py` | A composição preserva fontes, tranca, guarda e F6 em chaves próprias, por competência. Linhas 2026-2077. |

### O que o último corte já resolveu

A contagem de **três grades no caso simples sem flip deixou de valer**. O ensaio inicial serve de base para o preenchimento. O selo registra 60 consultas para um dia pendente e 100 para três, com dois ensaios por dia. `app/ponto/services/veredito_celula.py:472-485`, `app/core/tests/test_selo_performance.py:283-288`

A distribuição atual é:

- Dia perfeito ou recusa inicial da grade: uma grade.
- Sem flips, com preenchimento ensaiado: duas grades.
- Com flips: até cinco grades, porque os candidatos precisam ser julgados novamente.

`app/ponto/services/veredito_celula.py:411-418,472-489`

O caso com flip e eco de flush possui prova específica para impedir o reaproveitamento indevido da primeira grade. `app/ponto/tests/test_resolver_f1a.py:865-942`

## 3. Menor corte que basta

### T1 — Alimentação do simulador

Consultas explícitas de **uma montagem completa** da grade, antes de alimentar.

| Fonte | Consultas por grade | Onde |
|---|---:|---|
| Vínculos com tipo de escala | 1 | `app/escala/utils.py:1440` |
| Células da janela | 1 | `app/escala/utils.py:1441` |
| Marcos do DNA | 1 | `app/escala/utils.py:1566` |
| Pausas do DNA | 1 | `app/escala/utils.py:1567` |
| Foto mensal das folgas | 1, havendo vínculos | `app/escala/utils.py:1586` |
| Células históricas, primeiro pareamento | 1 | `app/ponto/turnos.py:3205-3215` |
| Vínculos históricos, primeiro pareamento | 1-2 | `app/ponto/turnos.py:3228-3231`, `app/escala/alimentacao.py:145-158` |
| Folgas lançadas da pessoa | 1 | `app/escala/utils.py:1247-1248` |
| Cobertura de ausência | 1 | `app/escala/utils.py:1305` |
| Catálogo de ausência | 0-1 | `app/escala/utils.py:1308` |
| Justificativas | 1 | `app/escala/utils.py:1323-1325` |
| Células históricas, segundo pareamento | 1 | `app/escala/utils.py:2078`, `app/ponto/turnos.py:3205-3215` |
| Vínculos históricos, segundo pareamento | 1-2 | `app/ponto/turnos.py:3228-3231`, `app/escala/alimentacao.py:145-158` |

São **12 a 15 consultas por grade** nesse percurso, havendo contexto histórico nos dois pareamentos. Existem ainda uma leitura condicional para a reserva intermitente e uma possível leitura da lavra CXR. `app/escala/utils.py:1615-1622,1028-1053`, `app/ponto/services/cxr_na_lista.py:152-175`

O ensaio sem flips que chega ao preenchimento percorre essa carga duas vezes, podendo alcançar 24 a 30 consultas. O candidato com cinco grades pode alcançar 60 a 75, nas mesmas condições. A carga inicial da abertura tem custo próprio e deve ser descontada da economia. `app/ponto/services/veredito_celula.py:472-485`

### T2 — Memo dos fechos na testemunha

Contagem das chamadas à composição, quando o caminho chega ao fim.

| Trecho | Hora simples | Par |
|---|---:|---:|
| Guarda inicial da pergunta | 1 | 1 |
| Fechos antes do exame das marcas | 1 | 1 |
| Fechos da irmã, incluindo K6 das duas perguntas | 0 | 3 |
| Composição final | 1 | 4 |
| **Total** | **3** | **9** |

`app/chamados/services/materializacao.py:890-955,1017-1083`, `app/chamados/services/validacao.py:214-229`

Cada composição sem memo pode pagar, por competência:

- Uma consulta aos registros de `ExportacaoDominio`, mais outra se houver registros para anotar a vigência. `app/folha/export.py:696-709`, `app/folha/models.py:203-222`
- Uma consulta ao holerite da pessoa, mediante publicação do lote. `app/folha/export.py:734-739`
- Uma consulta a `PeriodoFechado` quando o ato alcança TXT. `app/ponto/services/fechamento.py:1846-1853,2050-2056`
- Consulta adicional da guarda quando a competência pertence à `GUARDA_COMPETENCIA`. Nesse ramo, a composição de marcos consulta mensal, exportação, tranca e holerite. `app/ponto/services/fechamento.py:1890-1917,1934-1947`
- F6, quando exigida e sem TXT naquela competência: consulta à empresa pelo PK e ao fechamento mensal. `app/ponto/janelas.py:49-60,87-105`

Exemplo de uma competência aberta, sem registros de exportação, percorrendo todos os degraus: **8 consultas de fechos na hora simples e 22 no par**. Com o memo compartilhado, as fontes já lidas deixam de repetir, permanecendo apenas as chaves inéditas. `app/ponto/services/fechamento.py:2040-2077`

### T3 — Cargas das perguntas

Há custo real adicional neste caminho:

- Grade da célula na derivação do tipo, outra quando a resposta exige conferir o relógio padrão. `app/chamados/services/materializacao.py:522-606,721-739`
- Vínculo e DNA na derivação overnight. `app/chamados/juizes.py:308-344`, `app/escala/servico_jornada.py:15-91`
- Uma ou duas consultas de existência de marca, duas de vizinhança e uma condicional de célula. `app/chamados/services/materializacao.py:96-130,435-486,1091-1100`
- No par, consulta das irmãs e prefetch das decisões, nova derivação, consulta de existência e quatro consultas de vizinhança. A colisão acrescenta leitura de marcas e pode consultar geometria e escala. `app/chamados/services/materializacao.py:154-176,198-270`, `app/ponto/registro_batida.py:54-79,124-154`
- C6 avulso na primeira leitura das perguntas, embora a tarefa já disponha de carga própria. `app/colaboradores/services/calendario.py:688-702`, `app/chamados/services/tarefa_do_dia.py:690-699`

### Escolha

**T1 é o primeiro corte proposto**, pela multiplicação das consultas por montagem de grade. T2 fica como segundo corte, conforme a própria ordem registrada no backlog. `app/docs/BACKLOG.md:1414`

A atribuição exata das consultas excedentes aos três caminhos permanece [nao verificado]. O x_2 fornece totais por abertura, sem quantidade de ensaios, perguntas ou chamadas de fechos. Inclusive, um par de horário pode custar mais em fechos do que um ensaio simples custa em alimentação.

| Pessoa | Excesso no calendário | Excesso na gaveta |
|---|---:|---:|
| col926 | 896 | 685 |
| col607 | 563 | 607 |
| col829 | 89 | 412 |

`x_2_tempo_medido.txt:10-13,40-41,55-58,85-86`

É necessário medir T1 isoladamente. Se atingir o PRONTO, encerra-se o pedaço. Se faltar, entra T2. T3 fica fora deste contrato. A suficiência de T1 ou T1+T2 permanece [nao verificado].

## 4. Semântica das alimentações

| Alimentação | Contrato que deve ser preservado |
|---|---|
| `batidas`, `historico_apuravel` | Histórico completo da pessoa. O lote cru é filtrado pelo juiz de apuração. A janela substituída pelo candidato é de **instantes**, com início inclusivo e fim exclusivo `[D 00:00, D+2 00:00)`. `app/ponto/services/veredito_celula.py:399-409`, `app/ponto/turnos.py:2997-3028`, `app/escala/utils.py:1459-1473` |
| `agora`, `ate` | A apresentação usa o corte inclusivo `timestamp <= agora`. Trabalhou usa o histórico inteiro, inclusive marcas posteriores ao corte da apresentação. `app/colaboradores/services/calendario.py:432-444`, `app/ponto/turnos.py:1864-1886` |
| Células e DNA | `celulas_de` e os auxiliares de DNA usam `(colaborador_id, data)`; o pareador recebe células por `data`. A data é a do turno/célula. Os limites das datas são inclusivos. Chave ausente significa inexistência de célula dentro de uma janela comprovadamente carregada. `app/ponto/turnos.py:1848-1886,3351-3355`, `app/escala/utils.py:28-51,85-108` |
| `celulas_lidas` | Usar a chave completa do envelope histórico, incluindo seu pad. Cada candidato pode ampliar o envelope. As células e atas da montagem substituem apenas as da janela fornecida. `app/ponto/turnos.py:3194-3238` |
| `escalas_ata`, vínculos | Preservar o universo de candidatos do carregador avulso, inclusive geradoras admitidas, vigência e ordenação. A lista de geradoras da carga e a lista de vínculos próprios são interfaces distintas. `app/escala/alimentacao.py:145-158,240-299`, `app/ponto/turnos.py:3324-3364` |
| Folgas da foto | `{vinculo_id: datas}`, com meses inteiros. A existência da foto no mês interfere na decisão da fase. A foto do vínculo ativo disponível na tela pode ser insuficiente para o ensaio. `app/escala/alimentacao.py:83-104`, `app/colaboradores/services/calendario.py:729-747` |
| Folgas lançadas | `{data: [FolgaDia]}`, todas da pessoa, ordenadas por PK, janela inclusiva. A folga manual pertence à pessoa e a de calendário ao vínculo. Preservar a eleição existente. `app/ponto/precedencia.py:226-262`, `app/escala/utils.py:1244-1254` |
| Cobertura de ausência | Mapa por dia, para `folha`, somente aprovada, com desempate por `(data, pk)` mais recente. A cobertura de cobrança inclui pendentes e tem outra finalidade. `app/ponto/turnos.py:2604-2614,2872-2924`, `app/colaboradores/services/calendario.py:718,761-765` |
| Catálogo e justificativas | Catálogo `vigente(fresco=True)` quando houver cobertura. Justificativas aprovadas por `data_turno`, limites inclusivos. `app/escala/utils.py:1305-1325`, `app/ponto/catalogo/ausencias.py:240-280` |
| `memo_fechos` | Fontes e F6 por empresa, pessoa, mês e ano. Tranca e guarda por empresa e competência. O turno declarado e o dia civil local do instante plantado podem pertencer a competências diferentes. Reexecutar a composição completa em cada oferta. `app/ponto/services/fechamento.py:1950-2001,2026-2077`, `app/chamados/services/materializacao.py:890-955` |

### Incompatibilidades que o RED precisa alcançar

- O caminho existente `turnos_para_grade` usa `self.fim` e o corte da carga. O simulador deve conservar seu próprio dia de referência, suas marcas substituídas e o histórico integral. `app/ponto/turnos.py:3389-3398`, `app/escala/utils.py:1606-1611`
- A reserva intermitente pode pedir células anteriores ao pad da tela. `app/escala/utils.py:1615-1622`
- A cobertura vazia da tela pode resultar de uma falha engolida. Somente um mapa obtido com sucesso pode alimentar o simulador. `app/colaboradores/services/calendario.py:759-768`
- O primeiro e o segundo pareamento usam atas distintas. O segundo recebe a ata da própria montagem, após os overlays. `app/escala/utils.py:2022-2078`
- O pareamento modifica atributos em memória, inclusive `_eco_flush`. O ensaio seguinte precisa conservar seu julgamento próprio. `app/ponto/turnos.py:351-383,1907,1951-1966`, `app/ponto/services/veredito_celula.py:474-477`

### Frescor dentro do pedido

A carga de leitura morre na abertura da tela. O POST de horário relê a empresa e as guardas sob trava. O POST de Trabalhou faz sua própria simulação. `app/ponto/services/veredito_celula.py:274-304,514-548`

Mesmo depois da trava há mudanças possíveis dentro do ato:

- Flip ou plantio escreve marcas, seguido de nova composição das competências atingidas. `app/ponto/services/veredito_celula.py:572-617`
- A validação carimba a pergunta, chama o recálculo, materializa e consulta de novo a entrega. `app/chamados/services/validacao.py:854-890`
- O lote resolve um dia por vez e pode escrever antes de consultar o seguinte. `app/ponto/views.py:3630-3643`
- C20 já documenta que uma resposta negativa sobre toque humano pode envelhecer no próprio pedido. `app/chamados/juizes.py:1382-1414`

O contrato limita o compartilhamento à leitura. As releituras dos escritores continuam respondendo aos fatos encontrados durante o ato.

## 5. CONTRATO — O121-GERAR-TXT-F2, primeiro pedaço

decisoes:

- **D1.** Alimentar o simulador com a carga da abertura, propagada por `simular_trabalhou` e `grade_dia`, até a grade. `app/colaboradores/services/calendario.py:209-211`, `app/ponto/services/simular_dia.py:5-9`
- **D2.** Compartilhar as fontes invariantes entre os ensaios, conservando integralmente os candidatos, as duas atas e os dois pareamentos de cada montagem. `app/escala/utils.py:1459-1473,1625,2048-2078`
- **D3.** Se T1 for insuficiente, propagar o memo existente por `_opcoes_resolver_f1a`, `estado_aplicacao_pergunta`, `_estado_pelo_derivador`, `entrega_que_barra_a_validacao`, `_k6_que_barra` e `_competencia_que_barra`. `app/chamados/services/materializacao.py:890-1083`, `app/chamados/services/validacao.py:214-229`
- **D4.** Preservar composição, precedências, razões de recusa, universo das marcas e ofertas integrais. `app/ponto/services/fechamento.py:2026-2077`, `app/docs/LEIS.md:60,75-77`
- **D5.** T2 reutiliza `motivo_que_barra_ato_humano` como está. A causa D da DIA está construindo em `fechamento.py`. `app/docs/RELATO.md:1193`
- **D6.** Encerrar assim que o teto de desempenho e as provas de igualdade forem satisfeitos. Apetite máximo proposto de duas voltas. `CLAUDE.md:277-283`

leitores:

- Calendário do perfil e gaveta. `app/colaboradores/views.py:2131-2146,3155-3163`
- Oferta de Trabalhou, flip e C19 na leitura comum. `app/colaboradores/services/calendario.py:107-237`
- Grade viva, cartório e espelho, consumidores do construtor compartilhado. `app/escala/utils.py:2274-2282`, `app/ponto/services/cartorio.py:1397`, `app/ponto/services/espelho.py:512`
- Flip automático e simulação do escritor. `app/ponto/services/flip_auto.py:312-313`, `app/ponto/services/veredito_celula.py:547`
- Testemunhas do fio, explicador e porta de validação. `app/chamados/services/fio.py:463`, `app/chamados/services/explicador.py:129`, `app/chamados/services/validacao.py:817-823`

escritores:

- `veredito_celula` e `resolver_horario` pelas portas existentes. `app/ponto/views.py:3600-3643`
- `flip_tipo` e `registrar_batida`. `app/ponto/services/veredito_celula.py:572-605`
- `validar_pergunta` e materialização, com reconferência sob trava. `app/chamados/services/validacao.py:763-890`, `app/chamados/services/materializacao.py:2412-2434`
- Lavra da célula e recálculo por evento. `app/ponto/services/veredito_celula.py:653-672`

perguntas de lei: 0

leis lidas: LEI-AKITA 1-13 (`CLAUDE.md:8-60`), L-002 (`app/docs/LEIS.md:60`), L-007 (`app/docs/LEIS.md:65`), L-024 (`app/docs/LEIS.md:75`), L-025 (`app/docs/LEIS.md:76`), L-026 (`app/docs/LEIS.md:77`), L-085 (`app/docs/LEIS.md:119`), L-095 (`app/docs/LEIS.md:115`), L-110 (`app/docs/LEIS.md:138`), L-111 (`app/docs/LEIS.md:139`), L-113 (`app/docs/LEIS.md:160-161`), GERAR-TXT-NAO-FECHA-2112-1140 (`app/docs/CORTES.md:964-970`).

DECIDIDO PELA LEI L-002/L-024/L-025: alimentação das autoridades existentes, preservados universo, geometria e resultado | contestavel. `CLAUDE.md:199-207`

### ARQUIVOS

**T1**

- `app/colaboradores/services/calendario.py`
- `app/ponto/services/veredito_celula.py`
- `app/ponto/services/simular_dia.py`
- `app/escala/utils.py`
- `app/ponto/turnos.py`

**T2, se necessário**

- `app/colaboradores/services/calendario.py`
- `app/chamados/services/materializacao.py`
- `app/chamados/services/validacao.py`

**Selos existentes a estender**

- `app/core/tests/test_selo_performance.py`
- `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py`
- `app/ponto/tests/test_resolver_f1a.py`
- `app/ponto/tests/test_veredito_view.py`
- `app/ponto/tests/test_resolver_f1a_grade.py`
- `app/colaboradores/tests/test_drawer_caracterizacao.py`

Lista proposta a partir dos caminhos de produção e provas localizados acima. Resultado de execução [nao verificado].

### RED — Caso e resposta da regra

Para **1, 5 e 31 dias efetivamente candidatos**, usar a mesma pessoa, cadastro, histórico e relógio, variando os dias alcançados. Capturar consultas pela ferramenta de teste existente e comparar o contexto integral das duas telas. [nao verificado]

| Caso | Resposta exigida |
|---|---|
| Dia incompleto, sem flip | Mesmo preenchimento e mesma oferta, com duas grades e menos consultas. |
| Dia perfeito | Nenhum plantio, uma grade. |
| Flip que altera eco de flush | Mesmo candidato vencedor ou mesma recusa, com rejulgamento do candidato vazio. |
| Noturno na virada | Mesmo dia do turno e instante de plantio. Os fechos das du

[truncado em 20000 de 25147 caracteres]

## 22/12 20:10 · sessao 2a7d7f96b3e8 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite, seguido de opus final | onde: app/core/views_gestao_campo.py:9

## Entrega

- Endereço e quadro consultam a mesma condição de acesso. Recusa por HTTP 404 e resposta autorizada com `no-store`. `app/core/views_gestao_campo.py:9`, `app/chamados/views.py:681`.
- Quadro SUPERVISÃO conforme o padrão visual do painel. `app/templates/chamados/partials/_quadro_supervisao.html:1`.
- O exemplo contém **8 postos, 150 pessoas e 14 pessoas com problema**, calculados pela função real do exemplo. `app/core/gestao_campo_exemplo.py:31`.
- Migration reversível e sem semeadura de setores. `app/colaboradores/migrations/0058_acao_gestao_campo.py:5`.
- Comparação byte a byte do template anterior após retirar a inserção confirmou sua igualdade. Inclusores preservados nas linhas 127 e 144. `app/templates/chamados/meu_atendimento.html:50`.

AST e compilação dos seis arquivos Python conferidos. Os nove arquivos alterados pertencem à lista autorizada.

A tentativa de renderização isolada encontrou `ModuleNotFoundError: django.conf`. RED, execução dos mutantes, suite, ergonomia em 360 px e smoke do col677 permanecem [nao verificado]. [nao verificado]

**except/fallback novos no diff: 0, esperado 0**

LEI-AKITA: origem=app/core/views_gestao_campo.py:9, testemunha=app/core/utils.py:45 + app/colaboradores/mixins.py:322, RED=app/core/tests/test_gestao_campo.py:73, quem-mais-le=app/chamados/views.py:681, juizes novos=0, padrao=Single Source of Truth / Aggregate Root

## RED-CERTO

Classificação esperada na base, por leitura do código. Execução [nao verificado].

| Casos | Esperado na base | Teste | [nao verificado]
|---|---|---|
| App autorizado em Android e iOS, cookie após novo login, superusuário no app | RED, endereço ausente | `app/core/tests/test_gestao_campo.py:73,81,114` |
| Recusas por plataforma, permissão, anonimato e `?app=1` | Controle, 404 | `app/core/tests/test_gestao_campo.py:73,93,98,102,107,114` |
| Quadro presente para autorizado | RED, quadro ausente | `app/core/tests/test_gestao_campo.py:118` |
| Quadro ausente nas duas cascas sem autorização | Controle | `app/core/tests/test_gestao_campo.py:127` |
| Universo, somas, ordem e HTML | RED, funcionalidade ausente | `app/core/tests/test_gestao_campo.py:141,178,193,218` |
| Permission criada pela migration | RED, Permission ausente | `app/core/tests/test_gestao_campo.py:233` |

O teste da migration exercita sua criação com setores existentes, incluindo TI, para alcançar efetivamente M7. `app/core/tests/test_gestao_campo.py:240`.

## Mutantes

Patches independentes sobre a árvore construída, gerados com três linhas de contexto. Resultado dos testes contra os mutantes [nao verificado]. [nao verificado]

### M1 — Retirar carimbo

Teste que deve matar: navegador com permissão recebe 404, `app/core/tests/test_gestao_campo.py:93`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -3,11 +3,10 @@
 
 from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
-from core.utils import carimbo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return tem_acao(request.user, 'gestao_campo')
 
 
 def gestao_campo(request):
```

### M2 — Retirar permissão

Teste que deve matar: app sem permissão recebe 404, `app/core/tests/test_gestao_campo.py:73`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -1,13 +1,12 @@
 from django.http import Http404
 from django.shortcuts import render
 
-from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
 from core.utils import carimbo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return carimbo_app(request) is not None
 
 
 def gestao_campo(request):
```

### M3 — Usar modo_app

Teste que deve matar: navegador autorizado com `?app=1` recebe 404, `app/core/tests/test_gestao_campo.py:98`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -3,11 +3,11 @@
 
 from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
-from core.utils import carimbo_app
+from core.utils import modo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return modo_app(request) and tem_acao(request.user, 'gestao_campo')
 
 
 def gestao_campo(request):
```

### M4 — Quadro incondicional

Teste que deve matar: quadro ausente sem as duas condições, `app/core/tests/test_gestao_campo.py:127`.

```diff
--- a/app/templates/chamados/meu_atendimento.html
+++ b/app/templates/chamados/meu_atendimento.html
@@ -47,7 +47,7 @@
       Arquivados</button>
     {% if nova_solicitacao_no_app %}<a href="{% url 'chamados:abrir' %}" class="hx-btn hx-btn-primary" style="font-size:12px;padding:6px 14px;">+ Nova solicitação</a>{% endif %}
   </div>
-</div>{% if gestao_campo_liberada %}{% include 'chamados/partials/_quadro_supervisao.html' %}{% endif %}
+</div>{% include 'chamados/partials/_quadro_supervisao.html' %}
 
 {% if messages %}
 {% for message in messages %}
```

### M5 — Cravar total

O mutante conserva o número correto do exemplo original. Os testes com universo alterado devem matá-lo na função e no HTML. `app/core/tests/test_gestao_campo.py:178,218`.

```diff
--- a/app/core/gestao_campo_exemplo.py
+++ b/app/core/gestao_campo_exemplo.py
@@ -44,7 +44,7 @@
         })
     postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']))
     return {
-        'total_problemas': sum(posto['problemas'] for posto in postos),
+        'total_problemas': 14,
         'total_pessoas': sum(posto['pessoas'] for posto in postos),
         'postos': postos,
     }
```

### M6 — Inverter ordem

Testes que devem matar: ordem dos postos na lista e no HTML, `app/core/tests/test_gestao_campo.py:173,193`.

```diff
--- a/app/core/gestao_campo_exemplo.py
+++ b/app/core/gestao_campo_exemplo.py
@@ -42,7 +42,7 @@
             'problemas': sum(quebra.values()),
             'quebra': quebra,
         })
-    postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']))
+    postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']), reverse=True)
     return {
         'total_problemas': sum(posto['problemas'] for posto in postos),
         'total_pessoas': sum(posto['pessoas'] for posto in postos),
```

### M7 — Semear TI

Teste que deve matar: migration executada com setores existentes e verificação de ausência da permissão em todos os grupos, `app/core/tests/test_gestao_campo.py:233`.

```diff
--- a/app/colaboradores/migrations/0058_acao_gestao_campo.py
+++ b/app/colaboradores/migrations/0058_acao_gestao_campo.py
@@ -5,9 +5,12 @@
 def forward(apps, schema_editor):
     Permission = apps.get_model('auth', 'Permission')
     ContentType = apps.get_model('contenttypes', 'ContentType')
+    Setor = apps.get_model('colaboradores', 'Setor')
     ct, _ = ContentType.objects.get_or_create(app_label='colaboradores', model='setor')
-    Permission.objects.get_or_create(codename='rbac_gestao_campo', content_type=ct,
-                                     defaults={'name': 'Gestao de campo no app'})
+    permissao, _ = Permission.objects.get_or_create(
+        codename='rbac_gestao_campo', content_type=ct, defaults={'name': 'Gestao de campo no app'})
+    for setor in Setor.objects.filter(competencia='ti', group__isnull=False):
+        setor.group.permissions.add(permissao)
 
 
 def backward(apps, schema_editor):
```

**Mão única.** A migration determina o rito de verificação final. `CLAUDE.md:163-178`.

Perguntas de lei = 0.

## 22/12 20:08 · sessao fbb224ad2305 · PREVIEW-REOFERECE-RECUSADA · leitura · origem=Code

RESUMO: achado | proximo: conferir as duas revisoes e rodar a sonda na sombra | onde: app/chamados/services/validacao.py:1196

```python
import collections
import json
import time

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.test import RequestFactory
from django.utils import timezone
from django_tenants.utils import schema_context

import chamados.services.validacao as V
from chamados.catalogo.recusa import traduzir_recusa
from chamados.models import PerguntaDisputa
from colaboradores.models import Empresa
from core.models import LogAuditoria
from escala.services.leitor_celula import grade_da_celula
from ponto.janelas import janela_atual
from ponto.models import Batida
from ponto.services.dia_pago import por_dia_da_grade


TETO = 200
COMPETENCIAS = ('11/2026', '12/2026', '01/2027')
MOTIVOS = ('competencia_entregue', 'data_em_disputa', 'paridade', 'outro')


class Desfaz(Exception):
    pass


def contagens():
    return (
        PerguntaDisputa.objects.filter(validada_em__isnull=False).count(),
        Batida.objects.count(),
        LogAuditoria.objects.count(),
    )


def competencia(dia, empresa):
    if dia is None:
        return 'FORA_SEM_DATA'
    fim = janela_atual(dia, empresa)[1]
    comp = fim.strftime('%m/%Y')
    return comp if comp in COMPETENCIAS else 'FORA_' + comp


# Captura do retorno da porta real.
VISTO = {}
_val = V.validar_pergunta


def espia(pid, *a, **k):
    r = _val(pid, *a, **k)
    VISTO[int(pid)] = r
    return r


def motivo_recusa(ref, texto_lote):
    r = VISTO.get(ref, {})
    estado = r.get('estado', 'nao_chamou')
    erros = r.get('erros') or []
    texto = erros[0] if erros else (r.get('msg') or texto_lote)
    codigo, _, _ = traduzir_recusa(texto)

    if estado == 'bloqueada_competencia_entregue':
        motivo = 'competencia_entregue'
    elif codigo == 'DATA_EM_DISPUTA':
        motivo = 'data_em_disputa'
    elif codigo in ('PARIDADE', 'PARIDADE_METADES') or estado in (
        'bloqueada_paridade', 'recusada_paridade'
    ):
        motivo = 'paridade'
    else:
        motivo = 'outro'

    return motivo, estado, codigo, texto


# Ganchos do x_1, executados sob a transacao descartavel.
BASE = [None]
SOLTANDO = [False]
FALHAS = collections.Counter()
_sai = transaction.Atomic.__exit__


def solta():
    if SOLTANDO[0]:
        return
    SOLTANDO[0] = True
    try:
        while connection.run_on_commit and not connection.needs_rollback:
            fila, connection.run_on_commit = connection.run_on_commit, []
            for _sids, fn, robust in fila:
                try:
                    with transaction.atomic():
                        fn()
                except Exception as exc:
                    if not robust:
                        raise
                    nome = getattr(fn, '__qualname__', type(fn).__name__)
                    chave = (type(exc).__name__, nome)
                    FALHAS[chave] += 1
                    print('GANCHO_FALHA', *chave, 'robust=True', flush=True)
    finally:
        SOLTANDO[0] = False


def sai(self, et, ev, tb):
    r = _sai(self, et, ev, tb)
    if (
        et is None
        and BASE[0] is not None
        and connection.in_atomic_block
        and len(connection.atomic_blocks) == BASE[0]
    ):
        solta()
    return r


def minutos_do_dia(colab, dia):
    if dia is None:
        return None, 'sem_data_evento'

    grade = grade_da_celula(colab, dia, dia)
    linhas = [d for d in grade['dias'] if d['data'] == dia]
    if not linhas:
        return None, 'grade_sem_linha'

    assert len(linhas) == 1, (colab.pk, dia)

    abono, previsto, realizado = por_dia_da_grade(grade)

    if dia not in abono and dia not in previsto and dia not in realizado:
        return None, linhas[0]['tipo_dia']

    return (
        (previsto.get(dia, 0), realizado.get(dia, 0)),
        None,
    )


def imprime(tag, comp, empresa, motivo, numeros):
    pessoas, respostas, dias, previsto, realizado, falta = numeros
    print(
        f'{tag} {comp}|{empresa}|{motivo}|'
        f'{pessoas}|{respostas}|{dias}|'
        f'{previsto:.2f}|{realizado:.2f}|{falta:.2f}'
    )


def medida(tag, comp, empresa, motivo, refs, info, minutos):
    pares = {(info[ref][2], info[ref][3]) for ref in refs}
    pessoas = {cid for cid, _dia in pares}
    previsto = realizado = 0
    sem_medida = collections.Counter()

    for par in pares:
        valor, causa = minutos[par]
        if valor is None:
            sem_medida[causa] += 1
        else:
            previsto += valor[0]
            realizado += valor[1]

    numeros = (
        len(pessoas), len(refs), len(pares),
        previsto, realizado, previsto - realizado,
    )

    imprime(tag, comp, empresa, motivo, numeros)

    for causa, n in sorted(sem_medida.items()):
        print(f'SEM_MEDIDA {comp}|{empresa}|{motivo}|{causa}|{n}')

    assert len(pares) == sum(sem_medida.values()) + sum(
        minutos[par][0] is not None for par in pares
    )
    return numeros


def relatorio(refs, info, rec, nao, pend, colabs, empresas):
    motivos = {}
    minutos = {}

    for ref in sorted(rec):
        comp, emp, cid, dia = info[ref]
        motivo, estado, codigo, texto = motivo_recusa(ref, rec[ref])
        motivos[ref] = motivo

        print(f'DET {ref}|{cid}|{dia}|{comp}|{motivo}')

        if motivo == 'outro':
            print('OUTRO', ref, estado, codigo,
                  json.dumps(texto, ensure_ascii=False))

        par = (cid, dia)
        if par not in minutos:
            minutos[par] = minutos_do_dia(colabs[cid], dia)

    print('MEDIDA comp|empresa|motivo|pessoas|respostas|dias|'
          'previsto_min|realizado_min|falta_min')
    print('TOTAL_OFERTA comp|empresa|oferecidas|validadas|'
          'recusadas|validadas_sem_gravar|reoferecidas')
    print('SEM_MEDIDA comp|empresa|motivo|causa|dias')

    por_escopo = collections.defaultdict(set)

    for ref in refs:
        comp, emp, _cid, _dia = info[ref]
        for chave in (
            (comp, emp), (comp, 'TODAS'),
            ('TODAS', emp), ('TODAS', 'TODAS'),
        ):
            por_escopo[chave].add(ref)

    extras = sorted({info[ref][0] for ref in refs} - set(COMPETENCIAS))

    for comp in (*COMPETENCIAS, *extras, 'TODAS'):
        for emp in (*sorted(empresas), 'TODAS'):
            oferecidas = por_escopo[(comp, emp)]
            recusadas = oferecidas & rec.keys()
            subtotais = []

            for motivo in MOTIVOS:
                grupo = {ref for ref in recusadas if motivos[ref] == motivo}
                subtotais.append(medida(
                    'MEDIDA', comp, emp, motivo, grupo, info, minutos
                ))

            total = medida(
                'TOTAL', comp, emp, 'TODOS', recusadas, info, minutos
            )

            soma = tuple(sum(v) for v in zip(*subtotais))
            sobreposicao = tuple(a - b for a, b in zip(soma, total))

            assert soma[1] == total[1]

            imprime('TOTAL_SOMA_MOTIVOS', comp, emp, 'TODOS', soma)
            imprime('TOTAL_SOBREPOSICAO', comp, emp, 'TODOS', sobreposicao)

            print(
                f'TOTAL_OFERTA {comp}|{emp}|{len(oferecidas)}|'
                f'{len(oferecidas - recusadas)}|{len(recusadas)}|'
                f'{len(oferecidas & nao.keys())}|{len(recusadas & pend)}'
            )


with schema_context('juliani'):
    with connection.cursor() as k:
        k.execute('select current_database()')
        assert k.fetchone()[0] == 'sombra', 'NAO_E_SOMBRA'

    assert not connection.in_atomic_block
    assert not connection.run_on_commit

    agora, antes = timezone.now(), contagens()
    print('AGORA', agora.isoformat())
    print('CONTAGENS_ANTES', antes)

    ult = LogAuditoria.objects.filter(
        acao='validou_lote_tela'
    ).order_by('-pk').first()

    autor = getattr(ult, 'usuario', None)
    autor = autor or get_user_model().objects.filter(
        is_superuser=True, is_active=True
    ).order_by('pk').first()
    assert autor is not None

    transaction.Atomic.__exit__ = sai
    V.validar_pergunta = espia

    fora_ = transaction.atomic()
    fora_._from_testcase = True

    try:
        with fora_:
            t0 = time.monotonic()
            f = V.fila_validar_classificada(agora=agora)
            itens = f['por_classe'][V.LOTE_A]
            refs = [x['ref'] for x in itens]

            assert len(refs) == len(set(refs))

            print('FILA total', f['total'], 'contagem', f['contagem'],
                  'classe_A', len(refs),
                  'segundos', round(time.monotonic() - t0, 1), flush=True)

            empresas = Empresa.objects.in_bulk()
            colabs = {}
            info = {}

            for x in itens:
                p = x['pergunta']
                c = p.disputa.colaborador
                colabs[c.pk] = c
                comp = competencia(p.data_evento, empresas[c.empresa_id])
                info[x['ref']] = (comp, c.empresa_id, c.pk, p.data_evento)

            BASE[0] = len(connection.atomic_blocks)
            rec, nao, ok = {}, {}, 0

            for i in range(0, len(refs), TETO):
                t0 = time.monotonic()
                leva = refs[i:i + TETO]
                rq = RequestFactory().post('/chamados/lote/', {'refs': leva})
                rq.user = autor

                r = V.validar_lote_classe_a(rq, [str(x) for x in leva])
                solta()

                assert not r['erros'], r['erros']
                assert r['validadas'] + len(r['recusados']) == len(leva)

                ok += r['validadas']
                rec.update({x['ref']: x['motivo'] for x in r['recusados']})
                nao.update({x['ref']: x['motivo'] for x in r['nao_gravados']})

                print('LEVA', i // TETO + 1,
                      'pedidas', len(leva),
                      'validadas', r['validadas'],
                      'recusadas', len(r['recusados']),
                      'validadas_sem_gravar', len(r['nao_gravados']),
                      'segundos', round(time.monotonic() - t0, 1), flush=True)

            assert ok + len(rec) == len(refs)
            assert set(rec) <= set(refs)
            assert set(nao) <= set(refs) - set(rec)

            print('SOMA pedidas', len(refs), 'validadas', ok,
                  'recusadas', len(rec), 'confere', True)

            t0 = time.monotonic()
            pend = {
                x['ref']
                for x in V.fila_validar_classificada(agora=agora)['por_classe'][V.LOTE_A]
            }

            print('REOFERECE', len(set(rec) & pend), 'de', len(rec),
                  'classe_A_agora', len(pend),
                  'segundos', round(time.monotonic() - t0, 1))

            relatorio(refs, info, rec, nao, pend, colabs, empresas)

            print('GANCHOS com falha', sum(FALHAS.values()),
                  dict(sorted(FALHAS.items())))

            raise Desfaz

    except Desfaz:
        pass
    finally:
        BASE[0] = None
        transaction.Atomic.__exit__ = _sai
        V.validar_pergunta = _val

        depois = contagens()
        igual = depois == antes
        print('CONTAGENS_DEPOIS', depois)
        print('DESFEITO igual', igual, antes, depois)

    assert igual
    print('FIM_OK')
```

### Funções reais utilizadas

| Função | Fonte |
|---|---|
| `fila_validar_classificada`, `LOTE_A` | app/chamados/services/validacao.py:1442, 1292 |
| `validar_lote_classe_a` | app/chamados/services/validacao.py:1196 |
| `validar_pergunta` | app/chamados/services/validacao.py:708 |
| `traduzir_recusa` | app/chamados/catalogo/recusa.py:96 |
| `janela_atual` | app/ponto/janelas.py:72 |
| `grade_da_celula` | app/escala/services/leitor_celula.py:494 |
| `por_dia_da_grade` | app/ponto/services/dia_pago.py:399 |

**Minutos:** exposição do dia depois do clique, medida pela mesma derivação de previsto e realizado que alimenta a prontidão da folha. Trata-se de realizado limitado ao previsto por dia. A quantidade de minutos que a cura devolveria permanece [nao verificado]. (app/folha/export.py:329, 1270; app/ponto/services/dia_pago.py:399)

**Fechamento das somas:** cada grupo deduplica `(colaborador, data_evento)`. `TOTAL` deduplica também entre motivos. `TOTAL_SOBREPOSICAO` explica a diferença entre a soma dos grupos e o total distinto. (script acima, funções `medida` e `relatorio`)

**Motivos:** `COMPETENCIA_APROVADA` fica em `outro`, preservando o texto, pois a tradução também abrange competência aprovada. A entrega K6 tem estado específico. (app/chamados/catalogo/recusa.py:50; app/chamados/services/materializacao.py:798)

### Conferência das revisões

**Pendente.** Os dois comandos `git show`, para `b678e125c` e `main`, falharam por ausência do repositório Git. O wrapper entrega uma cópia por `git archive`. (bin/codex_pergunta.sh:34)

Na cópia, todos os nomes acima e as classes importadas existem. A compatibilidade dos imports com ambas as revisões e quais funções mudaram ficam [nao verificado]. As classes estão em app/chamados/models.py:3005, app/colaboradores/models.py:40, app/core/models.py:285 e app/ponto/models.py:12.

A cópia contém a guarda individual `ato_humano` da competência. O lote chama a validação comum pela ação do admin. (app/ponto/services/fechamento.py:2026; app/chamados/services/acoes_disputa.py:26; app/chamados/services/validacao.py:1258)

### Tempo

Podem sair as três passagens de `fora_da_folha`, as comparações de entrada na folha, as consultas de trilha histórica e o `DEPOIS_JULGADO`. A medida utiliza diretamente a grade dos dias recusados, uma consulta por par distinto. (x_1, anexo fornecido; app/folha/export.py:329)

Permanecem as duas prévias, as levas reais de 200 e os ganchos. O tempo economizado é [nao verificado].

### Limites

- O tratamento dos ganchos deixa subir as exceções não robustas. A equivalência integral com o Django 5.2.14 fica [nao verificado]. (app/requirements.txt:13)
- Existe callback do cartório que exige estar fora de `atomic`. A simulação transacional do x_1 pode deixar esse callback sem executar seu julgamento. (app/ponto/services/cartorio.py:2462)
- O aval consta no CORTES e é compatível com a medição pela autoridade real exigida no CLAUDE. (app/docs/CORTES.md:1289; CLAUDE.md:28)
- Execução da sonda, números das duas rodadas e igualdade do estado integral do banco [nao verificado]. `DESFEITO` confere as três contagens herdadas do x_1.

O conteúdo de `r.md` está integralmente nesta resposta. A regra de somente leitura foi respeitada.

_6559 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
