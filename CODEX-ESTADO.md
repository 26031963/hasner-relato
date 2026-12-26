# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 15:37** · publicado em **26/12/2026 15:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 15:37 · sessao 92375cd8fa0e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 1 | proximo: seguir x_7 corrigido | onde: app/docs/CORTES.md:1039

## DIVERGENCIA

Nenhuma. O ponto 4 corrigido de x_7 cumpre a regra «roda tudo, sempre», inclusive com árvore idêntica. Resolve o bloqueio de x_9 sem ampliar nem encolher o aval. A divergência original permanece resolvida. (`x_7_como_se_cumpre_o_item_5.txt:4–8`, `CLAUDE.md:150–154`, `app/docs/CORTES.md:1037–1039`)

## OBSERVACAO

1. A bateria integral é obrigatória tanto no pre-opus quanto no pouso. A dispensa condicional dos 168 mutantes continua restrita à volta do meio. (`app/docs/CORTES.md:1037–1039`, `.claude/skills/suite-e-pistas/SKILL.md:23`)

## NAO VERIFICADO

- Cumprimento efetivo das provas e dos ritos de execução. [nao verificado]

## 26/12 15:37 · sessao ebc63b3475f0 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: Ronald decidir a antecipacao da construcao e a cobertura das portas | onde: app/docs/CORTES.md:1685

# ESMERIL-DA-FABRICA — Contrato do orquestrador

## 1. Contrato integral

### Objeto

Ler o registro de tentativas, despachar o próximo passo autorizado de cada obra e acordar a sessão somente por lei, laço, divergência ou pouso. A precedência, a admissão e os aceites são decisões dos juízes existentes. (`app/docs/CORTES.md:878-881`)

### Entrada

O registro é `logs/tentativas/registro.jsonl`. A versão guardada admite exclusivamente a porta da volta. (`x_3_registro_novo.py:14-23`)

| Campo | Significado para o orquestrador |
|---|---|
| `evento` | Abertura ou fechamento da tentativa. |
| `tentativa` | Identidade individual, gerada a cada lançamento. |
| `obra` | Obra declarada pelo chamador. |
| `passo` | Passo declarado pelo chamador. |
| `tipo` | Porta executada. Atualmente, somente `volta`. |
| `arvore` | SHA declarado ou `nao declarado`. |
| `recurso` | Recurso declarado ou `nao declarado`. |
| `evidencia` | Caminho da saída da unidade. |
| `teto` | Limite de execução em segundos. |
| `hora` | Instante da abertura ou do fechamento. |
| `invocacao` | Identidade da execução no systemd. |
| `resultado` | Resultado informado pelo systemd. |
| `forma` | Forma de término do processo. |
| `codigo` | Código de saída ou informação de sinal. |

Fonte dos campos e seus escritores: `x_3_registro_novo.py:20-23,32-41,83-88,138-162`.

O registro antigo também informaria comando, insumos, reserva, início efetivo, causa julgada, decisão da porta e vínculos entre jobs. Esses campos desapareceram. A árvore declarada tampouco constitui uma certificação automática da árvore executada. (`app/docs/CORTES.md:872`; `x_3_registro_novo.py:138-162`)

O orquestrador precisa receber separadamente o plano autorizado, suas dependências, a geração do despacho e as referências aos aceites exigidos. A chave lógica do passo deve ser vinculada à tentativa individual antes de seu resultado poder ser consumido. (`bin/acorda.py:44-105,215-245`)

### Leitura dos estados

| Estado | Conduta |
|---|---|
| Verde | Fechamento único, íntegro, `success`, `exited`, código inteiro zero. Consultar o aceite exigido para avançar. | [nao verificado]
| Rodando | Aguardar a execução identificada. |
| Sem vez | Consultar a decisão da porta e reconsiderar quando o recurso estiver disponível. |
| Vermelho | Entregar a evidência ao juiz competente. |
| Sem fim | Reconciliar lançamento, término e recursos. Persistindo a dúvida, devolver divergência. |
| Desconhecida | Conferir se houve efetivamente lançamento. |

A palavra `vermelho` do registro é um fato de execução. Na volta, 1 significa vermelho de prova, 3 significa que a suite ficou sem rodar, 75 significa falta de vez e 71 significa infraestrutura. (`x_3_registro_novo.py:73-121`; `bin/volta_intermediaria.sh:88-110`)

### Saída e escritores

- **Plano e autorização:** sessão e juízes competentes.
- **Reserva lógica, despacho, vínculo com a tentativa e consumo único:** orquestrador.
- **Abertura:** `tentativa.py lanca`.
- **Fechamento:** gancho de término da unidade transitória.
- **Evidência e veredito:** porta executada e juiz competente.
- **Aceites finais e decisões:** sessão, pelo rito vigente.

(`bin/acorda.py:215-245`; `bin/colher_rc.py:86-168`; `x_3_registro_novo.py:83-88,138-168`; `.claude/skills/cura-e-selos/SKILL.md:42-57`)

O despacho produz uma tentativa vinculada, uma espera comprovada, um próximo passo autorizado ou uma solicitação de decisão à sessão. A reserva e o consumo devem sobreviver à queda do despachante. (`bin/acorda.py:195-245`; `bin/rc_sem_colher.py:343-410`)

### Casos vermelhos obrigatórios

| Caso | Exigência |
|---|---|
| Dois despachantes | Um lançamento efetivo por passo autorizado. |
| Queda entre despacho e confirmação | Recuperar a tentativa existente ou declarar divergência. |
| Recibo órfão, antigo ou de outra árvore | Impedir avanço. |
| Abertura sem fechamento | Distinguir execução viva de fim desconhecido. |
| Fechamento duplicado ou registro ilegível | Impedir avanço. |
| Porta vermelha, descendente posterior verde | Preservar o código da porta colhido inicialmente. | [nao verificado]
| Cliente local morto com trabalho remoto possivelmente vivo | Consultar o recibo da pista antes de repetir. |
| Falta de vaga e limite de uso | Preservar as respectivas decisões do juiz. |
| Colheita interrompida | Consumir uma vez, preservando plano utilizável. |
| Verificador com bloqueio ou obra encerrada | Encaminhar a decisão e reconsiderar os dependentes. |

(`bin/acorda.py:195-245`; `bin/rc_sem_colher.py:343-410,630-676`; `bin/colher_rc.py:104-168`; `bin/suite.sh:669-782`; `bin/codex_pergunta.sh:522-535`; `x_3_registro_novo.py:44-75,124-136`; `x_1_aval.txt:2-6`)

### Fronteiras

Arquivos candidatos à construção, mediante aval:

- `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/colher_rc.py` e seus selos.
- `bin/tentativa.py`, caso seja autorizada a ampliação da lista de portas.
- Uma peça pequena para persistir a identidade lógica e o consumo, caso essas responsabilidades não caibam nas interfaces existentes.

(`bin/acorda.py:215-245`; `bin/rc_sem_colher.py:343-410`; `bin/colher_rc.py:137-168`; `x_3_registro_novo.py:17`)

Proibidos o uso de `--encadeia` como fundamento do novo despacho, a duplicação da política dos juízes, o pouso automático, a aceitação de verde pelo retorno de um script lançador, a substituição do certificador da pista e a retirada prematura dos leitores vigentes. Unidade ou timer permanente e alterações pétreas exigem autorização e rito próprios. (`app/docs/CORTES.md:881,1580,1688`; `bin/suite.sh:669-782`; `CLAUDE.md:344-357`)

A sessão conserva a porta única de espera. A proposta é aproveitar o cron existente, fazendo o juiz da espera reconhecer as decisões pendentes do orquestrador. O encaixe definitivo desse aviso ainda exige prova. (`bin/disjuntor.py:4026-4038,4268-4298`; `app/config/crons.py:343-347`)

### Pronto

| Medida | Referência | Pronto proposto |
|---|---:|---:|
| Turnos COLHE-AUTO em 99 min | 276 | Menos de 276 |
| Turnos por hora | 167,27 | Menos de 167,27 |
| Pontos de cota em 99 min | 1,208 | Menos de 1,208 |
| Pontos de cota por hora | 0,732 | Menos de 0,732 |
| Peso da mecânica em 24 h | 31,0% | Menos de 31,0% |
| Peso da mecânica em 72 h | 30,1% | Menos de 30,1% |
| Passos prontos parados com vaga disponível | [nao verificado] | 0 |
| Despachos duplicados e acordadas mecânicas indevidas | [nao verificado] | 0 |

As comparações usam janelas, cargas e critérios equivalentes. A medida histórica COLHE-AUTO inclui todo o trabalho das respectivas janelas. A medida nova inclui vigiar, colher, despachar e registrar. (`app/docs/CORTES.md:880`; `app/docs/RELATO.md:11708,11718`; `x_1_aval.txt:12`)

O pronto também exige casos vermelhos demonstrados, defeitos plantados pegos, pelo menos uma cadeia completa despachada e colhida pelo orquestrador, conferência final e pouso próprio. (`.claude/skills/cura-e-selos/SKILL.md:42-57`; `.claude/skills/fila-e-dossie/SKILL.md:32-36`)

Quem desliga é a sessão autorizada, pela porta de pausa, recuperando a execução anterior com reconciliação dos trabalhos vivos. (`bin/pausar.sh:48-92`)

---

## Conferência do contrato antigo, x_2

Abaixo estão os destinos de suas disposições e a conferência de suas interfaces na cópia viva.

### Seções 1 e 2 — Atualização e mapa

| Linha ou disposição de x_2 | Destino | Conferência |
|---|---|---|
| Etapa 3 do mapa | Fica | `app/docs/CORTES.md:878-881` |
| Dependências da a13, a16 e a16c | Cai | Registro anterior encerrado. `app/docs/CORTES.md:1572` |
| Recibo, árvore, RC bruto e publicação da sombra pelo registro | Muda | O novo registro tem declaração e fechamento da porta, sem aquelas integrações. `x_3_registro_novo.py:20-23` |
| Provas dos 44 mutantes e cura do E1 | Cai como pré-requisito | A fonte agora é o registro com pai. `app/docs/RELATO.md:2146-2155` |
| Duas raias e empréstimo | Muda | A configuração atual apresenta três tempos. `app/docs/BACKLOG.md:9-14` |
| Pouso do registro pendente | Fica | A reabertura vem do aval fornecido. Pouso efetivo [nao verificado]. `x_1_aval.txt:1,9` | [nao verificado]

| Sítio citado em x_2 | O que há na cópia viva |
|---|---|
| `bin/acorda.py` | Lê plano e seleciona passo, usa admissão, escreve trilha sob trava. O leitor do executor descarta seu RC. `:44-105,109-113,147-245` |
| `bin/rc_sem_colher.py` | Continua reconstruindo pendência por RC, caminhos, mtime, trilha e processos. Reserva envelhecida em 180 s e identidade por caminho ainda existem. `:229-276,287-410,465-501` |
| `bin/colher_rc.py` | Continua publicando PROXIMO atomicamente, recusando sobrescrever plano vivo e marcando colheita no RELATO. `:66-84,86-168` |
| `bin/hook_stop_fila1.py` | Continuam os juízes de estacionamento, obras despacháveis e parada. `:1732-1801` |
| `bin/codex_pergunta.sh` | Continua escrevendo PROXIMO pelo `--encadeia`, sob trava. `:646-675` |
| `bin/codex_admissao.py` | Ficam titular, lease, identidade do executor e retorno. `:148-176,224-306` |
| `bin/suite.sh` | Ficam aceite remoto, coleta, conferência do recibo e preservação do RC. `:669-782,907-943` |
| `bin/volta_intermediaria.sh` | Fica a decisão da volta. `:68-110` |
| `bin/suite_impacto_host.sh` | Fica o julgamento de cada selo. `:16-67` |
| `bin/sombra.sh` e `bin/sombra_trava.sh` | Ficam execução e posse da trava. `:571-628` e `:21-39` |
| `bin/disjuntor.py` e `app/config/crons.py` | Ficam espera única e disparo periódico. `:4026-4038` e `:343-347` |

Os cinco arquivos principais pedidos ainda usam as interfaces antigas. A cópia não contém histórico Git utilizável nem o arquivo `bin/tentativa.py`. A conferência do registro guardado foi feita sobre x_3. Alterações exatas de código desde 21/12 [nao verificado].

Há uma mudança normativa comprovável desde aquela data, a substituição das duas raias pelos três tempos. As cabeças de raia em `rc_sem_colher.py` servem à lista de ociosas. A ACORDA percorre os planos válidos. (`app/docs/BACKLOG.md:9-14`; `bin/rc_sem_colher.py:717-726,799-825`; `bin/acorda.py:233-245`)

A política delegada da seção 2 de x_2 fica integralmente:

- Vagas e leases. (`bin/codex_pergunta.sh:618-623,729-770`)
- Pétrea. (`bin/codex_pergunta.sh:338-359`; `CLAUDE.md:344-357`)
- B3. (`bin/hook_stop_fila1.py:1687-1725`)
- Cota e orçamento. (`bin/hook_stop_fila1.py:1871-1892`)
- Prova de espera. (`bin/hook_stop_fila1.py:867-922,965-1020`)

### Seções 3 e 4 — Entrada, saída e vermelhos

| Disposição de x_2 | Destino |
|---|---|
| Identidade e declaração imutável | Muda para abertura declarada e vínculo externo com o plano. `x_3_registro_novo.py:138-145` |
| Reservado, rodando, terminado | Muda para abertura, fechamento e consulta de vida. `x_3_registro_novo.py:99-121` |
| Verde, CODIGO, AMBIENTE, SUPERADO, SEM CAUSA | Muda. A causa passa ao leitor competente. `app/docs/CORTES.md:1577` |
| Universo de todas as portas | Muda. A versão guardada cobre somente volta. `x_3_registro_novo.py:17` |
| Falha do registro preserva RC em até 2 s | Cai. Falha ao abrir impede lançamento; término sem prova pode devolver 90. `x_3_registro_novo.py:91-96,143-148,163-168` |
| Quatro saídas do orquestrador | Ficam, com vínculo à nova tentativa. `bin/acorda.py:215-245` |
| Máquina de estados, escritor único e idempotência | Ficam como obrigações do consumidor. `bin/colher_rc.py:137-168` |

Dos dez vermelhos de x_2:

| Vermelho antigo | Destino |
|---|---|
| Dois despachantes | Fica. `bin/acorda.py:215-245` |
| Queda depois de GO | Fica, com recuperação pela identidade lógica. `bin/acorda.py:242-245` |
| Causa ausente | Muda para evidência da porta e divergência quando insuficiente. `app/docs/CORTES.md:1577` |
| RC órfão ou antigo | Fica. `bin/rc_sem_colher.py:365-398` |
| Executor vivo com despachante morto | Fica. `bin/codex_admissao.py:148-176` |
| Aceite remoto | Fica. `bin/suite.sh:669-782` |
| Vaga livre | Fica. `app/docs/CORTES.md:880` |
| Colheita interrompida | Fica. `bin/colher_rc.py:104-168` |
| Obra encerrada | Fica. `bin/rc_sem_colher.py:630-676` |
| Verificador com bloqueio | Fica. `.claude/skills/cura-e-selos/SKILL.md:42-57` |

Os selos antigos continuam sendo material aproveitável. Os casos de concorrência, encadeamento, reserva vencida e recibo órfão precisam ganhar a identidade nova em sua prova. (`bin/tests/test_acorda.sh:155-270,723-811`; `bin/tests/test_rc_sem_colher.sh:945-955,1079-1111`)

### Seções 5 a 8 — Fronteiras, dependências e pronto

| Disposição de x_2 | Destino |
|---|---|
| RED do isolamento da bateria de host | Fica na etapa de isolamento. A bateria ainda pode preceder a trava da suite. `bin/suite.sh:248-276,886-897` |
| Fatia a e antiga b como pré-requisitos | Cai. A nova b é a semana. `app/docs/CORTES.md:1685`; `x_1_aval.txt:10` |
| ACORDA e colheita como núcleo candidato | Fica. `bin/acorda.py:215-245`; `bin/colher_rc.py:137-168` |
| TRAVA-DA-VM-POR-CHEGADA | Fica como interface do juiz do recurso. `bin/trava_teste.sh:14-19,194-214` |
| PROVA-POR-ENTRADA e precedência da VM | Ficam sujeitas à ordem vigente. `x_1_aval.txt:9` |
| Rito pétreo | Fica. `CLAUDE.md:344-357` |
| Isolamentos e desligamento dos leitores X | Ficam como etapas posteriores, salvo substituição pontual comprovada. `app/docs/CORTES.md:879`; `app/docs/LEIS.md:139` |
| Três perguntas antigas | Continuam respondidas. `app/docs/RELATO.md:6343` |
| Medida de 276 turnos, 1,208 ponto e zero passo parado | Fica, acrescida das medidas de 24 h e 72 h. `app/docs/RELATO.md:11708,11718`; `x_1_aval.txt:12` |
| Lacuna sobre interface definitiva do registro | Muda. A interface está descrita em x_3. Ainda faltam o pouso, a prova semanal e a contratação das demais portas. `x_3_registro_novo.py:17-23`; `x_1_aval.txt:9-10` | [nao verificado]

## 2. Quantas voltas vale

**Recomendo três fatias, com teto de seis voltas de código**, duas por fatia. É uma estimativa de construção [nao verificado].

| Fatia | Entrega |
|---|---|
| 1 | Leitura do registro, reserva lógica, despacho da volta, recuperação e consumo único. |
| 2 | Cobertura das demais portas necessárias, encadeamento autorizado e tratamento das evidências emitidas pelos juízes. |
| 3 | Integração com colheita, espera única, acordadas por decisão, substituição comprovada e medida. |

A divisão separa a correção da identidade, a verdade do resultado de cada porta e a substituição da coordenação antiga. São três problemas que o registro novo deixa ao consumidor. (`x_3_registro_novo.py:17-23,138-168`; `bin/acorda.py:215-245`; `bin/disjuntor.py:4026-4038`)

Orçamento inicial proposto de quatro a cinco arquivos de código, três a quatro de teste, aproximadamente 400–700 linhas de código e 400–700 de testes novos ou alterados [nao verificado]. Uma ampliação que exija mexer no wrapper ou no Stop terá de ser dimensionada pelo rito pétreo antes de entrar nesse teto. (`CLAUDE.md:344-357`) [nao verificado]

Seis voltas é o teto recomendado para **o orquestrador**. A volta atual do registro continua com seu teto próprio de uma volta, 225 linhas de código e 310 de teste. (`x_1_aval.txt:7`) [nao verificado]

## 3. A fatia b

**A antiga fatia b deixa de ser pré-requisito técnico. A nova fatia b continua sendo portão obrigatório.** O redesenho retirou a integração interna do registro e o aval novo identifica expressamente a b com a semana de uma porta. (`app/docs/CORTES.md:1577,1584,1588,1685`; `x_1_aval.txt:10`)

| Custo | Antiga b | Nova b, proposta |
|---|---|---|
| Arquivos de código | Wrapper e leitor do Stop | 0 |
| Linhas de código | [nao verificado] | 0 |
| Voltas de construção | Teto de 2 | 0 |
| Casos vermelhos próprios | 34 | Provas do registro já exigidas |
| Pétrea | Sim | 0 alterações |
| Bateria de host adicional | Exigida no pouso | 0 pela observação | [nao verificado]
| Prazo | [nao verificado] | 7 dias corridos |

A antiga b cobriria os cinco papéis do Codex, seus motivos desde a entrada e a migração da prova de espera. (`app/docs/RELATO.md:1302-1314`)

A nova b pode consistir no lançamento diretamente pela porta `volta`, no registro já previsto, nas evidências ordinárias e num quadro de conciliação diário e final. O custo operacional depende da quantidade de voltas reais [nao verificado]. (`x_3_registro_novo.py:138-168`; `app/docs/RELATO.md:1839-1840`)

A bateria obrigatória do pouso do registro permanece, bem como as baterias exigidas pelas voltas realizadas durante a semana. (`x_1_aval.txt:9`; `bin/volta_intermediaria.sh:68-82`)

### O que se perde sem a antiga b

A falta de vaga e o limite de uso continuam podendo produzir o mesmo código 75. O marcador `CODEX_RESULTADO` distingue motivos no papel construtor, mas sua cobertura é parcial. (`bin/codex_pergunta.sh:522-535,606-607,762-770,889,1229-1232`)

Há ainda saídas posteriores que podem mudar o RC depois da publicação da trilha. (`bin/codex_pergunta.sh:871-880`)

Consequentemente, é possível começar o orquestrador sem refazer aquela fatia, usando os juízes e as evidências existentes. Quando a decisão for insuficiente, haverá divergência e acordada. A prova de censo continuará usando `/proc` até existir uma substituição equivalente. (`bin/hook_stop_fila1.py:867-922`)

Isso permite uma primeira entrega sobre a volta. A economia integral sobre o Codex depende de completar a cobertura das demais portas [nao verificado].

Sem a **nova** b, perde-se a observação real do registro antes de confiar nele para avançar obras. Dispensá-la exigiria mudar o corte vigente. (`app/docs/CORTES.md:1685`)

## 4. Construção em cópia durante a semana

**Recomendo permitir a construção depois do pouso do registro, durante a semana, prendendo o pouso do orquestrador ao resultado dela.** Essa antecipação depende da decisão solicitada no item (7) do aval. (`x_1_aval.txt:10-11`) [nao verificado]

O ganho potencial é antecipar até sete dias de calendário de construção. A economia de cota em produção somente poderá ser constatada após a entrada em uso [nao verificado].

| Consequência | Avaliação |
|---|---|
| Construção e selos dos leitores podem avançar durante a observação | Provável, se houver vaga livre. |
| Recomposição com a main antes do pouso | Provável. | [nao verificado]
| Ajustes na correlação entre plano, tentativa e recibo | Provável, pela ausência dessa identidade lógica no registro. |
| Mudança dos campos ou da regra de fechamento | Possível, caso apareça defeito novo. |
| Perda de parte substancial da construção | Possível, se a semana invalidar a fonte de verdade. |

Fundamentos dessa avaliação: `x_3_registro_novo.py:20-23,73-121,138-168`; `.claude/skills/raias-e-pouso/SKILL.md:36-50`. Probabilidades e custo efetivo [nao verificado].

Se a semana revelar defeito no registro:

- **Cura interna sem mudar sua interface:** recompor a cópia do orquestrador, repetir os testes de consumo e recuperação e validar novamente o registro. O caso da trava do primeiro código tem essa natureza. (`x_1_aval.txt:5-6`) [nao verificado]
- **Mudança de campos ou significado de estados:** refazer a leitura, as transições afetadas e seus selos. (`x_3_registro_novo.py:20-23,73-121`)
- **Verde falso:** suspender a liberação do orquestrador e devolver o caso ao Ronald. Proponho reiniciar a semana depois da cura e de seu pouso. (`x_1_aval.txt:8`; `app/docs/CORTES.md:1647-1648`)
- **Erro na forma de chamar a porta:** corrigir a chamada e recompor a amostra válida. O registro guardado supervisiona a volta diretamente. (`x_3_registro_novo.py:153-162`)

Deve-se ainda conservar a precedência das outras obras e a exclusividade exigida pela bateria de host. A experiência de execução concorrente registrou três quedas nas três primeiras baterias. (`x_1_aval.txt:9`; `app/docs/CORTES.md:1462,1469`)

## 5. O que a semana precisa provar

O requisito escrito é que cada abertura tenha fechamento ou seja reconhecida como sem fim. O aval admite essa última condição. (`app/docs/CORTES.md:1588,1685`; `app/docs/RELATO.md:1839`)

Proponho a seguinte régu

[truncado em 20000 de 24222 caracteres]

## 26/12 15:33 · sessao 4d80968387a3 · - · - · origem=Ronald (tmux)

- **Hook e wrapper confirmados na cópia.** O Stop conserva prova viva pelo `/proc`, também consumida pelo handoff e pelo leitor de obras ociosas (`bin/hook_stop_fila1.py:867-922,965-1020`). Conserva os juízes de estacionamento, despacho e parada (`:1732-1801`), B3 (`:1687-1725`) e orçamento (`:1871-1892`). O wrapper conserva publicação atômica do PROXIMO pelo `--encadeia` (`bin/codex_pergunta.sh:646-675`), admissão (`:729-770`) e motivos do construtor (`:522-535,606-607,889,1152,1229-1243`). Histórico Git indisponível. Diffs exatos desde 21/12 [nao verificado].
- **Falta de vaga e limite continuam compartilhando o código 75.** O marcador `CODEX_RESULTADO` permite distinguir os motivos no construtor, mas não cobre os outros papéis nem todas as recusas anteriores à instalação do trap. O `chamadas.log` pode publicar verde antes de falhar a escrita do `.rc`. (`bin/codex_pergunta.sh:522-535,606-607,762,871-889,1229-1232`; `app/docs/RELATO.md:1314`)
- **Antiga fatia b:** cinco papéis, migração do leitor do Stop, 34 casos vermelhos, duas voltas de código, descobertos zero e meta de causa superior a 42% em três dias (`app/docs/RELATO.md:1302-1314`). Alterações no wrapper, hook e selos que os nomeiam exigiriam rito pétreo (`CLAUDE.md:344-358`; `bin/codex_pergunta.sh:338-359`). Quantidade de linhas [nao verificado].
- **Nova fatia b:** semana de uma porta depois do pouso. Estimativa de zero arquivos de código, zero linhas de código, zero voltas de construção, zero mudança pétrea e zero bateria de host adicional para a observação. Permanecem os recibos normais e duas linhas de registro por tentativa regular, além do quadro de conciliação da semana. A bateria de cada volta segue a decisão vigente da porta. (`app/docs/CORTES.md:1577,1584,1588,1685`; `x_1_aval.txt`, item 6; `x_3_registro_novo.py`, funções `grava` e `lanca`).
- **Sem a antiga b,** um consumidor consegue usar o registro novo e os juízes existentes. Para automatizar todos os papéis do Codex, a cobertura precisa ser ampliada. O construtor pode fornecer motivo pelo marcador existente, enquanto motivos ausentes ou contraditórios exigem divergência e acordada. O ganho integral sobre a rotina de Codex permanece [nao verificado]. (`bin/codex_pergunta.sh:522-535,606-607,889`; `bin/hook_stop_fila1.py:867-907`; `x_3_registro_novo.py`, constante `PORTAS`)
- **Bateria de host:** a experiência de 23/12 terminou com as três primeiras baterias reprovadas dividindo a VM e aprovadas em nova rodada exclusiva. A regra do teto voltou a valer. Construção antecipada em cópia deve respeitá-la. (`app/docs/CORTES.md:1462,1465,1469`)

Nenhum arquivo foi alterado e nenhuma prova foi executada.

## 26/12 15:33 · sessao 92d16079f8ba · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 3 | proximo: corrigir o ponto 4 de x_7 e seguir os itens independentes | onde: app/docs/CORTES.md:1039

## DIVERGENCIA

**1. Nova divergência no cumprimento do item (5).**

O ponto 4 de x_7 diz que “a bateria da volta do meio vale para o pouso so se a arvore for a mesma”. (`x_7_como_se_cumpre_o_item_5.txt:8`) [nao verificado]

O corte vivo PROVA-POR-ENTRADA-2112-0845 determina expressamente que a bateria de pre-opus e de pouso rode tudo, sempre. A volta do meio pode aproveitar a prova dos 168 mutantes do censo, sob condição. (`app/docs/CORTES.md:1037–1039`)

O código também distingue essas execuções. (`bin/suite_impacto_host.sh:54–59`, `bin/volta_intermediaria.sh:70–83`)

A bateria integral do pouso continua obrigatória mesmo com árvore idêntica. Corrigir esse ponto de x_7 pela lei escrita. [nao verificado]

## OBSERVACAO

1. **A divergência original está resolvida.** A construção e a prova na VM podem andar nas vagas disponíveis. A volta do meio e o verificador esperam as duas obras prioritárias. Esse encaixe respeita a precedência, o escopo literal e a bateria obrigatória antes do verificador, pela PARADA 3 e 5. (`x_7_como_se_cumpre_o_item_5.txt:3–7`, `CLAUDE.md:29–30,150–154,198–206`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`)

2. **A prova antecipada na VM é compatível com o aval.** Se a junção mudar a árvore, os casos e defeitos plantados também precisam ser certificados sobre a candidata do pouso. (`x_1_aval.txt:9`, `x_6_avais_citados.txt`, ESMERIL-BATERIA-4-CASOS-2312-1729) [nao verificado]

3. **A complementação do C7 cabe no escopo autorizado.** Preservar a prova da saída 75 e acrescentar a da saída 1, com tentativa própria e estado vermelho. Isso satisfaz o caso de origem declarado. (`x_1_aval.txt:4,6`, `x_5_teste_guardado.sh:199–202`, `x_7_como_se_cumpre_o_item_5.txt:10`)

## NAO VERIFICADO

- Cumprimento efetivo das correções dos selos, captura das dispensas e respeito ao teto de 310 linhas. [nao verificado]

## 26/12 15:33 · sessao 413f30c8f57f · - · - · origem=Ronald (tmux)

- O registro novo mantém dois portões: registro pousado e semana de uma porta concluída. A semana passa a ser a fatia b, conforme x_1(6). A ordem antiga da a16c está superada. (`app/docs/CORTES.md:1588,1685`; x_1)
- A semana custa sete dias corridos, zero voltas de código e zero linhas de código, sem alteração pétrea ou bateria adicional pela observação em si. A execução da semana ainda está [nao verificado].
- O contrato exige teto escrito, dossiê, contrato de instrumento em cinco linhas, conferência dos achados pela sessão e pouso próprio com prova da árvore efetivamente aprovada. (`CLAUDE.md:277-280,344-357`; `app/docs/PISTA.md:174-180`; `.claude/skills/fila-e-dossie/SKILL.md:32-36`; `.claude/skills/cura-e-selos/SKILL.md:42-57`; `.claude/skills/raias-e-pouso/SKILL.md:44-50`)
- A configuração de duas raias do contrato antigo está superada. O marcador atual apresenta três tempos. O orquestrador precisa consultar o juiz da ordem vigente. (`app/docs/BACKLOG.md:9-14`)
- As três perguntas do contrato anterior já receberam resposta. (`app/docs/RELATO.md:6343`)
- A referência histórica é de 276 turnos e 1,208 ponto de cota em 99 minutos, contando todo o trabalho das janelas COLHE-AUTO. (`app/docs/RELATO.md:11708,11718`)
- A bateria de host exige VM exclusiva, carga de um minuto inferior a 5 e uma repetição antes da parada por teto. O piloto de execução concorrente encerrou após três quedas. (`app/docs/PROMPTS.md:4193`; `app/docs/CORTES.md:1462,1469`)

Recomendo perguntar a Ronald se autoriza construir em cópia durante a semana, com o pouso retido, e se aceita incorporar a cobertura das demais portas nas próprias fatias do orquestrador. Os cortes existentes não autorizam expressamente a antecipação nem resolvem a cobertura futura do registro reduzido a uma porta. (`app/docs/CORTES.md:872,879-881,1685`; x_1(6)-(7); x_3)

Nenhum arquivo alterado e nenhum teste executado. [nao verificado]

## 26/12 15:33 · sessao 487e7f18596a · - · - · origem=Ronald (tmux)

As três interfaces da cópia continuam compatíveis com as citações de x_2:

- `bin/acorda.py:44-105,109-113,147-245` lê o plano, consulta a admissão e escreve a trilha. O RC do executor é descartado pelo leitor.
- `bin/rc_sem_colher.py:229-276,287-410,465-501` reconstrói pendência e consumo por caminhos, RC, mtime e processos. A reserva de 180 segundos não comprova o fim de um executor. A seleção por cabeças de raia pertence à lista de ociosas (`:717-726,799-825`), enquanto a ACORDA percorre todos os planos válidos (`:343-349`).
- `bin/colher_rc.py:66-84,86-134,137-168` preserva publicação atômica, colheita idempotente e recusa de sobrescrita de plano utilizável.

O orquestrador novo precisa de identidade lógica persistente, vínculo com a tentativa e consumo único. A janela entre GO e LANCADO permanece exposta a resultado incerto (`bin/acorda.py:242-245`; `bin/rc_sem_colher.py:358-370`).

A fatia b atual é a semana de uma porta. A antiga integração pétrea foi retirada pelo redesenho aprovado (`app/docs/CORTES.md:1577,1588,1685`; x_1, item 6). A distinção entre falta de vaga e limite continua necessária para cobertura integral do Codex.

Histórico Git indisponível na cópia. Alterações efetivas desde 21/12 [nao verificado]. Nenhum arquivo alterado e nenhum teste executado. Uma janela de leitura teve 133 linhas. [nao verificado]

## 26/12 15:24 · sessao 65583dfca188 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: conferir a dependencia do juiz do turno e abrir os REDs na vez aprovada | onde: app/chamados/reconciliador.py:1753

# 1. Conferência antes da construção

## 1.a. O que já existe

| Parte | Reaproveitar | Mudança necessária |
|---|---|---|
| Escritor da batida | `registrar_batida`, inclusive deduplicação | Vincular a emissão financeira à mesma transação da nova batida. `app/ponto/registro_batida.py:171-236` |
| Pedido durável | `EventoCelula.pedido_recalculo` e `recalculado_em` | Estender o pedido existente às batidas do app. `app/escala/models.py:2020-2028` |
| Escritor do pedido | `emitir_evento_celula` | Transportar a identidade das competências atingidas pela batida. `app/ponto/portas/celula.py:1726-1737` |
| Conta mensal | `recalcular_fechamento_mes` | Reutilizar a mesma função, com propagação de falha no percurso financeiro da fila. `app/ponto/services/fechamento.py:1572-1593` |
| Tarefa | `consumir_eventos_celula`, exclusividade por schema, cinco tentativas | Prioridade financeira, releituras durante o minuto e ordem de travas. `app/chamados/reconciliador.py:1542-1599,1654-1769` |
| Vigia | `reconciliar_chamados --alarme` | Incorporar idade superior a 600 segundos à condição de alarme financeiro. `app/chamados/management/commands/reconciliar_chamados.py:116-143` |
| Cadastro | `ParametroSistema`, com chave por empresa | Acrescentar chave desligada por padrão, formulário e leitor operacional. `app/core/models.py:187-212` |

A perda atual está localizada entre a gravação da batida e a execução de `on_commit`. O reenvio encontra a batida existente e retorna antes de agendar novamente a conta. `app/ponto/registro_batida.py:189-202,229-236`; `app/ponto/services/fechamento.py:2420-2433`.

## 1.b. Dependência da DIA-DA-BATIDA-JUIZ-UNICO

**Sim, existe dependência semântica do juiz do turno.**

| Pergunta | Autoridade atual |
|---|---|
| A qual dia pertence uma batida? | `dia_do_turno_da_batida`, resposta de T1. `app/ponto/turnos.py:3084-3108` |
| Quais dias foram atingidos por uma gravação? | `julgar_evento_da_batida`, incluindo mudanças nos demais turnos atingidos. `app/ponto/turnos.py:3260-3293` |
| Como reutilizar o julgamento da gravação? | `dias_do_salvamento`. `app/ponto/turnos.py:3295-3307` |
| A qual competência pertence cada dia? | `competencia_do_fato`. `app/ponto/services/fechamento.py:2010-2017` |

A obra DIA permanece viva pela cura do juiz do turno, especialmente pausa batida e entrada anterior ao marco em jornada noturna. O contrato dessa cura está previsto para depois da entrega do TXT 12. `app/docs/BACKLOG.md:1946-1947`; `app/docs/CORTES.md:2192`.

A fatia proposta consegue utilizar as interfaces já existentes. Antes de abrir o construtor, deve-se conferir se alguma delas está sendo substituída pela obra DIA. Se estiver, aplica-se a pergunta 4 da ENTRADA-DE-OBRA, incorporando a dependência à obra dona do juiz. O estado posterior à cópia está [nao verificado]. `CLAUDE.md:273-276`.

O construtor deve aproveitar exatamente a união de dias que `_fechamento_por_evento` já entrega hoje. `app/ponto/registro_batida.py:274-283`.

## 1.c. Falha dupla e dono da conta

**Hoje ninguém fica dono da conta.** A execução registra aviso quando o cálculo falha, e a falha de agendamento também termina em aviso. `app/ponto/services/fechamento.py:2420-2433`.

A simples invalidação de `derivado_em` também é insuficiente. Ela depende de mensal existente, pode falhar e seu vigia apenas alarma. `app/ponto/services/fechamento.py:2133-2248`.

### Desenho mínimo proposto

1. Pedido normal e batida entram no mesmo atomic. Todos os pedidos financeiros daquela batida têm um savepoint comum. `app/ponto/portas/celula.py:1726-1737`.
2. Quando a emissão falhar, preservar a batida e registrar a obrigação de recuperação antes do commit. Executar imediatamente a conta pelo escritor mensal existente, conforme o contrato. `app/ponto/registro_batida.py:251-283`.
3. Para a obrigação excepcional, aproveitar `LogAuditoria`, que já possui identidade do objeto, JSON, timestamp e escritor em modo estrito. Registrar abertura e quitação por batida e competência. A abertura deve sobreviver inclusive à morte do processo antes da conta imediata. `app/core/models.py:285-314`; `app/core/observ.py:94-152`.
4. A própria tarefa existente recupera obrigações sem quitação. Havendo célula representante, materializa pelo escritor único do pedido. Sem célula, executa a mesma autoridade mensal. A baixa da obrigação acompanha a lavra ou o veto definitivo. `app/ponto/portas/celula.py:1740-1768`; `app/chamados/reconciliador.py:1744-1769`.

Essa utilização da trilha como testemunha durável da falha dupla é proposta de construção [nao verificado]. A prova deverá derrubar simultaneamente a emissão e a conta imediata, encerrar a execução e demonstrar recuperação por uma nova execução da tarefa.

Há um limite técnico a conferir. Se também falhar a gravação da própria testemunha durável, a solução acima ainda não demonstra como preservar simultaneamente a batida e a obrigação. A entrega fica condicionada à prova de ausência de perda, conforme o contrato. [nao verificado].

## 1.d. Ordem das travas

| Caminho atual | Achado | Impasse possível |
|---|---|---|
| Etapa financeira da tarefa | Trava `EventoCelula` antes de carregar o colaborador. `app/chamados/reconciliador.py:1753-1765` | Inverte a ordem exigida quando outra transação possui Empresa e Colaborador e espera o pedido. |
| Reconciliação e fábrica da tarefa | Adquire Colaborador diretamente. `app/chamados/reconciliador.py:1703-1718` | Pode chegar à decisão financeira com Empresa ainda ausente. |
| Edição da célula | A edição humana toma Empresa antes de Colaborador. A automática pode começar por Colaborador. `app/ponto/portas/celula.py:758-784` | Uma aquisição posterior de Empresa produziria ciclo com a batida nova. |
| Cartório | Reconhece ordem inversa e adia determinadas lavras. `app/ponto/services/cartorio.py:1063-1103,2448-2476` | Herdar Colaborador sem Empresa pode adiar uma lavra que o pedido precisa representar. |
| Decisão de HE | `_travar_dono_da_decisao` toma Colaborador e, condicionalmente, Empresa antes dele. `app/ponto/portas/he.py:151-167,214-215` | A tarefa pode entregar à decisão uma transação que já possui Colaborador e ainda precisa de Empresa. |
| Sinal do núcleo | Recompõe turnos, com escritas dentro de atomic próprio. `app/ponto/nucleo.py:40-97` | Escritas nas projeções anteriores à trava do dono podem competir com a nova batida sob trava. |
| Sinal dos chamados | Percorre portas que também travam Colaborador. `app/ponto/signals.py:246-257`; `app/chamados/reconciliador.py:580,630,1848-1873` | Pode conservar Colaborador até o fim do novo atomic, alterando a ordem de uma operação posterior. |
| Escritor mensal | Já reconhece e veta determinadas ordens inversas. `app/ponto/services/fechamento.py:1126-1156` | A inversão pode deixar o pedido pendente por veto `ordem_travas`, mesmo sem deadlock SQL. |

Os ciclos descritos são possibilidades decorrentes da ordem de aquisição. A ocorrência efetiva em produção está [nao verificado].

A construção deve reutilizar `travar_entrega`, `PerguntaDisputa.trava_na_ordem` e a releitura do cadastro de `_colaborador_do_evento_travado`. A ordem vale também nas etapas posteriores à conta. `app/folha/export.py:601-624`; `app/chamados/models.py:3239`; `app/ponto/services/fechamento.py:2457-2475`.

## 1.e. Efeitos defensivos da batida

| Efeito existente | Ponto de retomada necessário |
|---|---|
| `_recompute_around` | Savepoint envolvendo recomposição e emissão reativa, antes da captura existente. `app/ponto/signals.py:19-33` |
| `_julgar_dias` | Utilizar o parâmetro `usando_savepoint` já existente no receiver da batida. `app/ponto/signals.py:97-114,168-171` |
| `publicar_batida` | Isolar o SQL de `pg_notify` antes do `except` existente. `app/ponto/realtime.py:22-46` |
| Reconciliação de chamados | Savepoint próprio antes da captura existente. `app/ponto/signals.py:246-257` |
| Fechamento de adesão | Savepoint independente do anterior. `app/ponto/signals.py:269-276` |
| Emissão financeira | Savepoint para a tentativa inteira, antes da fronteira de erro já existente. `app/ponto/registro_batida.py:251-283` |

O precedente está em `invalidar_fechamento`, cuja captura sem savepoint já deixou o atomic do chamador abortado. `app/ponto/services/fechamento.py:2163-2187`.

A conversão de campos geográficos ocorre antes da gravação. Os demais receivers examinados pertencem a exclusão, escala, ausência ou alteração de posto, fora da criação normal da batida. `app/ponto/registro_batida.py:10-21,187`; `app/ponto/signals.py:61-95,175-201,289-346`.

## 1.f. O que a tarefa faz além da conta

A tarefa executa também:

- Rejunção, retratação de cobranças, revisão de premissas e fechamento pelo lastro. `app/chamados/reconciliador.py:1773-1805`.
- Fabricação de perguntas pela leitura das células atuais. `app/chamados/services/fabrica_da_celula.py:290-305`.
- Decisão automática de ponta pequena de HE, utilizando os minutos, o limite da empresa e o instante pertinente. `app/ponto/services/ponta_pequena.py:83-119`.

**A igualdade final ainda precisa ser demonstrada.** A célula representante de uma competência pode pertencer a outro dia. Se o pedido financeiro novo for tratado como evento ordinário desse dia, poderá despertar perguntas ou decisões adicionais. `app/chamados/reconciliador.py:1700-1718`; `app/chamados/services/fabrica_da_celula.py:290-305`.

Identificar os pedidos novos como financeiros na caixa JSON existente. Preservar os eventos ordinários gerados pelos sinais e os pedidos legados da REGEN. Os efeitos de chamado e HE devem conservar seus dias verdadeiros. `app/escala/models.py:2027`; `app/ponto/portas/celula.py:1748-1800`.

---

# 2. Brief integral do construtor

**Padrão:** Transactional Outbox — O-OUTBOX, com escritor único do fato, do evento e do dinheiro. `app/docs/GLOSSARIO.md:17`; `app/docs/PLANO-PADROES.md:10-23`.

**Entrada:** depois das quatro obras precedentes identificadas no contrato. Ancorar a alteração de cadastro por `form_empresa`, pelo texto de leitura de `regime_trabalhista` e pelas chamadas `atualizar_empresa` e `criar_empresa`. O patch fornecido da obra precedente altera `calendario_ponto`. O pouso efetivo está [nao verificado]. `app/colaboradores/views.py:597-654`.

Os arquivos novos abaixo são propostas. Todos os caminhos indicados estão dentro das classes permitidas pelo wrapper. `bin/codex_pergunta.sh:317-359`.

## Lote 1 — Cadastro, batida, pedido e isolamento

### ARQUIVOS

- `app/colaboradores/views.py` — `form_empresa`. `app/colaboradores/views.py:597`.
- `app/colaboradores/services/estrutura.py` — `criar_empresa`, `atualizar_empresa`. `app/colaboradores/services/estrutura.py:15-24`.
- `app/templates/colaboradores/empresa_form.html` — formulário do cadastro. `app/colaboradores/views.py:653`.
- `app/core/configuracao_efeito.py` — declaração do leitor da chave. `app/core/configuracao_efeito.py:65`.
- `app/ponto/registro_batida.py` — `registrar_batida`, `_fechamento_por_evento`. `app/ponto/registro_batida.py:171,274`.
- `app/ponto/portas/celula.py` — `emitir_evento_celula`, `_emitir_pedido_recalculo`. `app/ponto/portas/celula.py:1726,1748`.
- `app/ponto/signals.py`, `app/ponto/realtime.py` — isolamento dos efeitos defensivos. `app/ponto/signals.py:19,97,246`; `app/ponto/realtime.py:22`.
- `app/ponto/services/fechamento.py` — percurso estrito da conta imediata autorizada. `app/ponto/services/fechamento.py:2318-2433`.
- `app/ponto/tests/test_batida_recalculo_fila.py` e `app/colaboradores/tests/test_empresa_recalculo_fila.py` — novos. [nao verificado].
- `app/ponto/tests/test_selo_chokepoint_escrita.py` — prova OFF e calibração medida do teto. `app/ponto/tests/test_selo_chokepoint_escrita.py:301-351`.

### Decisões

**1.1. Chave.** Usar `ParametroSistema`, com nome técnico proposto `batida_recalculo_na_fila`. Ausência significa desligada. Cadastro antigo sem o campo conserva o valor existente. Gravar pela porta da empresa e declarar seu leitor, seguindo o precedente `app_solicitacoes`. `app/core/models.py:187-212`; `app/chamados/services/solicitacoes_no_app.py:14-21`; `app/colaboradores/views.py:620-635`.

**1.2. OFF.** A bifurcação acontece antes das travas e consultas exclusivas do percurso ON. Aplicar somente à origem `app`, compartilhada pelas duas APIs e pela PWA. `app/api/views.py:667`; `app/api/views_core.py:656`; `app/ponto/services/triagem_batida.py:721`.

**1.3. ON.** Abrir atomic externo, tomar Empresa e Colaborador, reler cadastro, executar dedup, criar batida e executar os efeitos existentes. Emitir os pedidos financeiros dentro de savepoint, antes do commit. `app/ponto/registro_batida.py:189-236`; `app/ponto/services/fechamento.py:2457-2475`.

**1.4. Identidade do pedido.** Conservar no JSON o tipo de pedido, ID da batida, ID original da empresa, competência original, dias julgados, motivo e autoria. Uma batida distinta gera seu próprio pedido por competência atingida. `app/escala/models.py:2006-2028`; `app/ponto/portas/celula.py:1755-1764`.

**1.5. Representante.** Preferir célula do dia atingido. Procurar outra da mesma pessoa e competência pelo recorte da autoridade existente. Sem representante, executar a conta imediata autorizada. `app/ponto/services/fechamento.py:2010-2017`; `app/ponto/portas/celula.py:1748-1768`.

**1.6. Falha.** Desfazer a tentativa inteira de emissão, preservar a batida e entregar a obrigação à recuperação durável descrita em 1.c. A conta imediata utiliza modo estrito do escritor mensal. `app/ponto/registro_batida.py:251-283`; `app/ponto/services/fechamento.py:1579-1593`.

### REDs e mutantes

Arquivo `app/ponto/tests/test_batida_recalculo_fila.py` proposto [nao verificado], exceto R1.1, também no teste de cadastro.

| RED | Dado → ato → esperado pela regra | Mutante |
|---|---|---|
| R1.1 | Duas empresas sem parâmetro → criar e editar pela UI → ambas OFF; ligar uma no ensaio, somente ela passa a ON. | Default ligado ou parâmetro global. `app/core/models.py:187-212` |
| R1.2 | Mesma base, chave ausente e explicitamente desligada → passar pelas três portas reais → mesma resposta, mesmo SQL normalizado e mesma conta, admitida exclusivamente a leitura da chave. | Tomar trava, abrir atomic novo ou gerar pedido em OFF. `app/ponto/tests/test_selo_chokepoint_escrita.py:301-351` |
| R1.3 | Jornada comum, chave ON → registrar entrada → batida e pedido visíveis juntos depois do commit; cálculo mensal ainda não executado. | Emitir em `on_commit` ou calcular antes da resposta. `app/ponto/registro_batida.py:229-236` |
| R1.4 | Mesmo instante reenviado e segunda batida efetivamente distinta → registrar ambos → reenvio conserva ID; segunda marca tem pedido próprio. | Emitir novamente no dedup ou deduplicar pedidos pendentes por célula. `app/ponto/registro_batida.py:189-202`; `app/escala/models.py:2009-2011` |
| R1.5 | Dia sem célula, outra célula na mesma competência → bater → pedido aponta representante válida e guarda o dia verdadeiro do fato. | Usar representante de outra competência ou perder a data real. `app/ponto/portas/celula.py:1755-1764` |
| R1.6 | Pessoa sem célula na competência → bater → batida gravada e conta imediata. | Inventar célula ou deixar a conta sem dono. `app/escala/models.py:2020-2028` |
| R1.7 | Duas competências atingidas; erro SQL no segundo INSERT → bater → nenhum pedido parcial, batida preservada, ambas as competências entregues à conta imediata. | Savepoint individual por pedido ou captura dentro do atomic abortado. `app/ponto/services/fechamento.py:2163-2187` |
| R1.8 | Falha SQL separadamente em cada um dos cinco efeitos defensivos → bater → batida comprometida, transação utilizável e obrigação financeira preservada. | Retirar o savepoint de cada efeito, um mutante por sítio. `app/ponto/signals.py:19-33,97-114,246-276`; `app/ponto/realtime.py:22-46` |
| R1.9 | Emissão falha e cálculo imediato falha → terminar execução → obrigação continua durável, identificável e recuperável. | Conservar somente o warning atual. `app/ponto/services/fechamento.py:2420-2433` |
| R1.10 | Entrada em competência guardada → bater → marca de chão preservada; guardas financeiras continuam vigentes. | Transformar veto financeiro em veto à marca. `app/docs/LEIS.md:78,160-161` |
| R1.11 | Registro manual com empresa ON → gravar → temporalidade existente preservada. | Aplicar a chave a qualquer origem. `app/ponto/registro_batida.py:171-236` |

### Testes atuais [nao verificado]

- Acrescentar a leitura da chave ao orçamento medido dos cenários de origem `app` em `test_selo_chokepoint_escrita.py`. Frase do aval, «com a chave desligada, a resposta e as consultas da batida são as de hoje, salvo ler a chave». `app/ponto/tests/test_selo_chokepoint_escrita.py:301-351,380-414`.
- Preservar as expectativas de deduplicação e colisão existentes em `RegistrarBatidaGuardTest`. Frase do aval, «nenhuma batida e barrada». `app/ponto/tests/test_registrar_batida.py:32-67`.
- Preservar a atomicidade da REGEN e a autoria dos seus vetos. `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87-125`.

**Estimativa:** 220–340 linhas de produção e 300–450 de teste. [nao verificado]. [nao verificado]

---

## Lote 2 — Consumidor, recuperação, travas e equivalência

### ARQUIVOS

- `app/chamados/reconciliador.py` — `consumir_eventos_celula`, `_consumir_recalculo_da_regen`, `_processar_eventos_do_colaborador`. `app/chamados/reconciliador.py:1654,1744,1773`.
- `app/chamados/management/commands/consumir_eventos_celula.py` — `_rodar`. `app/chamados/management/commands/consumir_eventos_celula.py:25`.
- `app/ponto/services/fechamento.py` — `_colaborador_do_evento_travado`, resultado da lavra e veto. `app/ponto/services/fechamento.py:1572-1625,2457-2475`.
- `app/ponto/portas/celula.py` — `baixar_pedido_recalculo`. `app/ponto/portas/celula.py:1740-1745`.
- `app/ponto/tests/test_o_outbox_celula.py`. `app/ponto/tests/test_o_outbox_celula.py:481-565`.
- `app/ponto/tests/test_ponta_pequena_prazo_evento.py`. `app/ponto/tests/test_ponta_pequena_prazo_evento.py:159-199,342-383`.
- `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py` e `app/ponto/tests/test_batida_recalculo_fila_igualdade.py` — novos. [nao verificado].

### Decisões

**2.1. Prioridade.** Na seleção, pedidos financeiros vivos e ainda sem baixa passam antes dos eventos ordinários. Dentro da prioridade conservar `criado_em, pk`. As etapas ordinárias continuam tendo oportunidade de processamento em cada execução. `app/chamados/reconciliador.py:1582,1680-1701`.

**2.2. Releitura.** Retirar o filtro temporal fixado no começo. A tarefa real consulta novamente inclusive após encontrar a fila vazia, com pequena espera limitada pelo prazo. Preservar o limite de execução de 45 segundos como ponto de partida do ensaio e a cadência existente de um minuto. `app/chamados/reconciliador.py:1544,1680-1689,1738-1739`; `app/config/crons.py:429`.

Para não converter cada teste de drenagem em espera real de 45 segundos, deixar o prazo e a espera controláveis pelos testes. A execução do comando real deve exercitar a releitura contínua. `app/ponto/tests/test_o_outbox_celula.py:505-518`.

**2.3. Relógio.** Eventos que chegam depois do começo recebem instante válido de julgamento e de baixa. Conservar `lidos` durante toda a execução, de modo que uma falha consuma apenas uma tentativa por passada. `app/chamados/reconciliador.py:1684-1689,1724-1739`; `app/ponto/services/ponta_pequena.py:110-119`.

**2.4. Travas.** Usar a leitura inicial do pedido somente para descobrir o dono. Dentro do atomic, tomar Empresa, Colaborador e então pedido por `select_for_update`; reconferir sua existência, pendência e identidade. Aplicar Empresa antes de Colaborador também nas etapas de fábrica e HE. `app/ponto/services/fechamento.py:2457-2475`; `app/chamados/reconciliador.py:1703-1718,1753-1765`.

**2.5. Competência vigente.** Reaplicar `competencia_do_fato` aos dias originais com o cadastro

[truncado em 20000 de 41012 caracteres]

## 26/12 15:21 · sessao 3cf49905b308 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 9 | proximo: esclarecer o item (5) com Ronald e seguir os itens independentes | onde: CLAUDE.md:150

## DIVERGENCIA

**1. Item (5) — bateria de host antes do verificador.**

O aval manda que “a construcao, a prova na VM e o verificador andam ja”, mas determina que “a bateria de host e o pouso daqui so largam depois das duas”. (`x_1_aval.txt:9`) [nao verificado]

A regra viva exige que a volta do meio rode a bateria de host quando o diff toca `bin/`, **ANTES do verificador**, precisamente o caso desta cura. (`CLAUDE.md:150–154`)

O próprio código aplica essa condição. (`bin/suite_impacto.py:204–217`, `bin/suite_impacto.py:296–306`)

Ronald precisa esclarecer se a espera abrange apenas a bateria do pouso ou se dispensa expressamente a bateria da volta do meio antes do verificador. [nao verificado]

## OBSERVACAO

**1. Reabertura e moratória de ferramenta.** O encerramento de 24/12 às 01:34, sua causa, o ref guardado e o hash `b60bd3341` conferem. A exceção à moratória já existe para esta fatia no RUNNER-REGISTRO-DO-JOB-1812-1305. Convém citá-la no aval. (`app/docs/BACKLOG.md:3025,3359`, `app/docs/CORTES.md:872,1679–1685`)

**2. Motivo e cura do item (1).** O bloqueio 1 procede. O laço compara cada PID colhido com `porta.pid` e sobrescreve `codigo` mesmo depois da primeira coleta. A cura deve distinguir se a porta já foi colhida por uma condição própria, pois 90 também é um código de saída possível. O retorno inicial de 90 e a espera dos demais descendentes precisam ser preservados. (`x_2_laudo_que_bloqueou.md:5`, `x_4_codigo_guardado.py:124–136`)

**3. Item (2) — o teste direto prova o bloqueio?** Sim, prova o defeito lógico no pai sob a sequência de respostas que caracteriza a reutilização do PID. [nao verificado]

O teste precisa: [nao verificado]

- Chamar a função `pai` real.
- Entregar duas coletas com o PID da porta, usando os estados brutos de `waitpid` correspondentes às saídas 1 e 0. Para saída 1, o estado bruto é 256.
- Terminar a sequência com `ChildProcessError`, assegurando que o pai consumiu ambas as coletas.
- Exigir retorno 1 e demonstrar que retirar a trava devolve 0.

Isso exercita exatamente o ramo defeituoso. A ocorrência da reutilização real de PID no kernel continua sendo uma prova distinta. (`x_4_codigo_guardado.py:124–136`, `.claude/skills/cura-e-selos/SKILL.md:16–18`)

**4. CASO-DE-ORIGEM — falta uma prova.** Nenhum dos 19 casos existentes exige expressamente que uma porta real saia com 1 dentro da unidade e produza `estado=vermelho`.

C14 usa registro sintético. C19 verifica saída 1 diretamente no pai. C7 exerce saída 75 na unidade. A execução precisa acrescentar a prova integrada dentro do arquivo de teste autorizado, para cumprir o caso de origem. (`x_5_teste_guardado.sh:80–97,114–121,199–202,261–278`, `CLAUDE.md:46–51`) [nao verificado]

**5. Contagens e tetos.**

| Afirmação | Conferência |
|---|---|
| 19 casos anteriores | Confere a existência de C1 a C19. `x_5_teste_guardado.sh:281–290` |
| 24 defeitos plantados | Relatados pelo laudo. A execução individual está [nao verificado]. `x_2_laudo_que_bloqueou.md:36` |
| 220 linhas de código e 290 de teste | Confirmado pelo laudo e pelo teto anterior. `x_2_laudo_que_bloqueou.md:33`, `app/docs/CORTES.md:1684` |
| 225 e 310 | Novos tetos expressos, com margens de 5 e 20 linhas. `x_1_aval.txt:7` |
| Um defeito plantado adicional | Total esperado de 25. A prova ainda está por fazer. `x_1_aval.txt:6` |

**6. Dispensas da bateria.** O selo guardado executa cinco casos sem barramento e dispensa 14. O corte original era de quatro executados e 11 dispensados. O novo caso direto deve executar na bateria, ajustando o seletor e a contagem de dispensas se receber o nome C20. A dispensa precisa aparecer no log da bateria. (`app/docs/CORTES.md:1605,1684`, `x_5_teste_guardado.sh:13,281–290`)

O coletor da cópia principal descarta a saída de sucesso dos selos comuns. O laudo relata que a candidata já contém a cura desse coletor. A junção deve preservar essa cura. (`bin/suite_impacto_host.sh:54–84`, `x_2_laudo_que_bloqueou.md:35`)

**7. Item (4) — mudança de encerramento clara.** O aval anterior mandava encerrar diante de verde falso novo ou teto ultrapassado. O novo manda parar a obra e devolver a decisão ao Ronald, com o caso e sua reprodução. Nenhuma volta adicional está autorizada. (`app/docs/CORTES.md:1684`, `x_1_aval.txt:8`)

Portão futuro ainda pendente não constitui vermelho do verificador. Isso é compatível com a regra da casa. A guarda dos dois scripts da prova anterior, contudo, continua sendo uma obrigação herdada. (`.claude/skills/codex-e-agentes/SKILL.md:66–67`, `app/docs/CORTES.md:1681`, `x_2_laudo_que_bloqueou.md:6`)

**8. Ordem, vagas e VM do item (5).** Além da divergência apontada, a execução deve respeitar:

- O teto de duas vagas do Codex. (`bin/codex_vagas.conf:1`, `app/docs/CORTES.md:914`)
- A exclusividade da VM durante a bateria de host e carga inicial inferior a 5. A experiência de compartilhar a VM foi encerrada. (`app/docs/CORTES.md:433,1465,1469`)
- A precedência temporária como preferência sobre esta volta da ESMERIL, preservando a ordem das demais obras. (`app/docs/CORTES.md:946,2064,2167`)
- A retirada apenas do pedido próprio ainda enfileirado. O juiz da trava continua consultando a precedência anterior, de modo que a conduta expressa no aval é necessária. (`bin/trava_teste.sh:113–118,152–164,297–319`)

**9. Itens (6), (7), (8), Proibido e Pronto.** A leitura do contrato pode ocorrer sem abrir construtor do orquestrador ou da fatia b. A semana de uma porta e a fatia b são portões herdados, respectivamente, do aval de 24/12 e do FATIA-B-CONSTROI-JA. A construção de ambos continua dependendo de nova palavra de Ronald. (`app/docs/CORTES.md:881,1402,1685`, `x_1_aval.txt:10–14`)

O pouso pode cumprir o pronto desta volta. A obra de instrumento fica **NO AR SEM EFEITO** até a primeira utilização real medida. O RUNNER.md também continua sujeito à atualização em cada colheita, pelo corte vivo que o aval omite. (`.claude/skills/raias-e-pouso/SKILL.md:67–72`, `app/docs/CORTES.md:966`)

A medida mecânica acrescenta uma referência ao pronto do orquestrador, cujas medidas anteriores eram 276 turnos e 1,208 ponto de cota. (`app/docs/CORTES.md:880`, `x_1_aval.txt:12`)

## NAO VERIFICADO

- Reprodução de 26/12 com reutilização real do PID, resultados 2/2 e códigos 0, 3, 75 e 137. [nao verificado]
- Impacto efetivamente medido de 0 colabs e 0 min, execução dos 24 mutantes anteriores, guarda dos scripts e provas completas de pouso. [nao verificado] [nao verificado]
- `/tmp/mecanico.py`, saída das 72 h e medidas de 31,0% e 30,1%. [nao verificado]
- Estado atual das vagas, das duas obras prioritárias e da fila da VM. [nao verificado]
- Registro do novo aval no CORTES.md e demais cortes posteriores ao último registro da cópia. [nao verificado]

## 26/12 15:21 · sessao 89ad98677a72 · SMOKE-NAVEGADOR-NAO-FECHA · leitura · origem=Code

RESUMO: achado 1 | proximo: isolar tempo virtual e migrar a abertura para encerramento por veredito | onde: app/core/tests/test_smoke_chromium.py:115

## 1. ENTRADA-DE-OBRA — ABRE

Pelo rito de `CLAUDE.md:255-283`:

| Pergunta | Resposta |
|---|---|
| (1) Já faz? | Não. Existe proteção contra processo interminável, mas falta encerramento por conclusão da página nas aberturas com `--dump-dom`. `app/core/tests/smoke_processo.py:40-74` |
| (2) Quanto custa? | **536 quedas em 16 logs.** A 120 s por queda, equivalem a **17 h 52 min** de espera, fora o custo de refazer suítes. A duração individual das quedas antigas é [nao verificado]. `x_3_paradas_antigas.txt:2-17` |
| (3) Cabe em saída existente? | A cura cabe no lançador de navegador existente. Já existe um protocolo CDP de conclusão explícita que pode ser reaproveitado. `app/core/tests/smoke_feriado_chromium.js:40-73` |
| (4) Depende de juiz em obra? | A cura é de infraestrutura de teste. GAVETA usa `abre`, HAIKU tem comando próprio e LISTA está aberta. Há dependência de coordenação dos arquivos de teste. A coincidência exata com os diffs vivos é [nao verificado]. `app/core/tests/test_smoke_resolver.py:92`, `app/core/tests/test_smoke_clique_ia_perguntar.py:142-146`, `app/docs/BACKLOG.md:3049-3061` |
| (5) Teto | Proponho uma fatia, duas voltas de verificação. O teto precisa constar do contrato antes da abertura efetiva. `CLAUDE.md:277-283` |

**SMOKE-CHROMIUM-ENCERRA-0 não cobre esta parada.** A obra anterior tratou a saída prematura do Chromium. O pouso consta em `app/docs/BACKLOG.md:860`. O driver CDP trata a saída prematura e encerra após publicar o veredito, mas `abre` continua esperando `--dump-dom`. `app/core/tests/smoke_feriado_chromium.js:40-50,97-98`, `app/core/tests/test_smoke_chromium.py:115-125`.

O diff do commit `557110fab` é [nao verificado].

## 2. CAUSA

### O que está provado

- 6/19 paradas chegaram a `PASSO fim`. As 13 restantes ficaram entre passos. Todas tinham zero bytes de DOM na saída capturada. `x_1_paradas.txt:2-20`.
- `PASSO fim` é emitido antes da criação do veredito, inclusive após uma exceção capturada pela sonda. Portanto, chegar ao fim não comprova aprovação da tela. `x_2_instrumentacao.txt`, hunk de `test_smoke_resolver.py:261`.
- O helper espera o processo terminar para ler o veredito. O prazo externo de 120 s encerra o grupo e levanta a falha. `app/core/tests/test_smoke_chromium.py:115-125`, `app/core/tests/smoke_processo.py:12,40-74`.
- A sonda instrumentada corta o processo após aproximadamente 28 s, incluindo a amostragem de CPU. Ela não observa se aquelas mesmas 19 aberturas permaneceriam presas durante 120 s. `x_2_instrumentacao.txt`, hunk de `test_smoke_chromium.py:101`.
- Rodada a: 0/836 paradas. Rodada b: 19/625, ou 3,04%. Máquina e comportamento do `AbortSignal.timeout` mudaram juntos. `x_2_instrumentacao.txt:1-3`.

### Mecanismo possível

Uma hipótese comum aos dois casos é que o avanço do tempo virtual ou a finalização da captura fique condicionado a trabalho pendente do navegador. Isso explicaria tanto a sonda incompleta quanto a concluída sem saída de DOM. A presença de `Compositor` e `VizCompositorTh` nas amostras é compatível com essa hipótese, mas não identifica o bloqueio. [nao verificado]

O orçamento virtual de 4 s é distinto do prazo externo de 120 s. Há inclusive registro no código de transições CSS que não avançam sob tempo virtual. `app/core/tests/test_smoke_chromium.py:117`, `app/core/tests/smoke_processo.py:12`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:342`.

A relação causal entre compositor, pedido pendente e o prazo de 60 s do `AbortSignal` é [nao verificado]. A atribuição desse prazo ao código original também é [nao verificado] nesta cópia. A instrumentação fornecida demonstra a substituição do timeout por um sinal que nunca vence.

### Menor medida discriminante

Manter os mesmos casos, navegador, instrumentação e quantidade de aberturas. Completar o cruzamento de fatores identificado em `x_2_instrumentacao.txt:1-3`:

| Máquina | AbortSignal original | AbortSignal sem vencimento |
|---|---|---|
| pista3 | Medir | Medir |
| pista | Medir | Medir |

Registrar, por abertura, tempo real, avanço do relógio virtual, pedidos iniciados e concluídos, evento de aborto, último passo, veredito recebido e saída do processo. Depois, variar isoladamente o modo de tempo virtual e o compositor, caso a primeira medida aponte para eles. **Resultados dessas medidas: [nao verificado].**

## 3. ORIGEM — censo das portas

### `abre` — 26 arquivos chamadores externos e dois pontos de chamada no próprio módulo

Todos chegam à mesma abertura em `app/core/tests/test_smoke_chromium.py:104-125`.

- `app/core/tests/test_smoke_chromium.py:168,215`
- `app/core/tests/test_smoke_resolver.py:92`
- `app/core/tests/test_smoke_supervisao_campo.py:349`
- `app/core/tests/test_smoke_painel_campo.py:96`
- `app/core/tests/test_smoke_gaveta_do_posto.py:204`
- `app/core/tests/test_smoke_chromium_fio_geofence.py:147`
- `app/core/tests/test_hx_nao_se_captura_no_load.py:146`
- `app/core/tests/test_toast_le_o_motivo.py:93`
- `app/core/tests/test_setas_voltar_origem.py:206`
- `app/chamados/tests/test_atalho_he_na_central.py:622`
- `app/chamados/tests/test_bo_rotulo_encerrado.py:266`
- `app/colaboradores/tests/test_calendario_sete_colunas.py:159`
- `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:199`
- `app/colaboradores/tests/test_feriado_botao_cortado.py:232`
- `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:378`
- `app/colaboradores/tests/test_ui_pilulas_quebram_linha.py:70`
- `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:407`
- `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:122`
- `app/folha/tests/test_fechamento_para_folha.py:21`
- `app/folha/tests/test_raiz_disputa_col476.py:168`
- `app/folha/tests/test_retrato_folha_smoke_chromium.py:263`
- `app/folha/tests/test_smoke_gestao_folha.py:146,158`
- `app/ponto/tests/test_camera_alternativa_previa.py:172`
- `app/ponto/tests/test_o10d_troca_no_navegador.py:150`
- `app/ponto/tests/test_pergunta_da_batida_repetida.py:141`
- `app/ponto/tests/test_smoke_gestao_he_cascata.py:201`
- `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:131`

### Comando próprio com tempo virtual — 31 portas adicionais

- `app/core/tests/test_selo_popover_acao.py:163`
- `app/core/tests/test_smoke_clique_comunicado_confirmar.py:74`
- `app/core/tests/test_smoke_clique_comunicado_criar.py:73`
- `app/core/tests/test_smoke_clique_comunicado_encerrar.py:74`
- `app/core/tests/test_smoke_clique_console_sininho.py:77`
- `app/core/tests/test_smoke_clique_criar_setor_ad.py:78`
- `app/core/tests/test_smoke_clique_criar_usuario_ad.py:79`
- `app/core/tests/test_smoke_clique_excluir_feriado.py:79`
- `app/core/tests/test_smoke_clique_feriado_form.py:77`
- `app/core/tests/test_smoke_clique_ficha_setor_acao.py:93`
- `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:93`
- `app/core/tests/test_smoke_clique_grupo_criar.py:80`
- `app/core/tests/test_smoke_clique_grupo_salvar.py:87`
- `app/core/tests/test_smoke_clique_ia_perguntar.py:144`
- `app/core/tests/test_smoke_clique_quadro_setores_api.py:81`
- `app/core/tests/test_smoke_clique_sindicato_p5h.py:88`
- `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:73`
- `app/core/tests/test_smoke_retratar_1366.py:99`
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:31`
- `app/core/tests/test_volta_ao_contexto_chromium.py:75`
- `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:80`
- `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:73`
- `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:70`
- `app/escala/tests/test_o122_etapa2_clique.py:186`
- `app/escala/tests/test_smoke_clique_folga_calendario.py:199`
- `app/escala/tests/test_smoke_clique_wizard_preview.py:116`
- `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:93`
- `app/pautas/tests/test_smoke_clique_pauta_escrever.py:112`
- `app/pautas/tests/test_smoke_clique_pauta_feita.py:97`
- `app/pautas/tests/test_smoke_clique_pauta_lida.py:130`
- `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:99`

### CDP — quatro chamadores reais, uma implementação

Estes já têm encerramento explícito por veredito:

- `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:131,566`
- `app/core/tests/test_smoke_clique_ausencia_efeito.py:36-41,193`
- `app/core/tests/test_smoke_clique_rescisao.py:78-79,132`
- `app/ponto/tests/test_aviso_abono_portas_f2.py:669-670,692`
- Driver comum — `app/core/tests/smoke_feriado_chromium.js:40-73,144-148`.

Há também testes do protocolo com dublês: [nao verificado]

- `app/core/tests/test_smoke_chromium_interceptacao.py:217-218`
- `app/core/tests/test_smoke_feriado_encerramento.py:126-127`
- `app/core/tests/test_smoke_feriado_chromium_encerramento.py:491-497`

**A fronteira comum já existe.** `executa_com_prazo` controla o processo e seu prazo. O selo existente fiscaliza as portas de lançamento. A migração precisa alcançar as 32 portas com tempo virtual, incluindo `abre`, e reaproveitar o driver CDP. `app/core/tests/smoke_processo.py:16-74`, `app/core/tests/test_selo_smoke_processo.py:2454-2455`.

O censo é da cópia fornecida. As classes adicionais presentes no anexo da GAVETA e nos diffs vivos são [nao verificado].

## 4. CURA PROPOSTA

1. Generalizar o driver CDP existente para receber o veredito terminal da sonda. `app/core/tests/smoke_feriado_chromium.js:144-148`.
2. Fazer a conclusão depender desse evento, com tempo real para execução da página. `app/core/tests/smoke_feriado_chromium.js:201-232`.
3. Publicar veredito e erros uma única vez e encerrar o navegador. `app/core/tests/smoke_feriado_chromium.js:40-54`.
4. Preservar a limpeza de todo o grupo pelo lançador existente. `app/core/tests/smoke_processo.py:40-66`.
5. Migrar `abre` e as 31 portas próprias, preservando seus contratos de medição. `app/core/tests/test_smoke_chromium.py:104-125`.
6. RED determinístico: dublê emite o veredito correto e permanece vivo até receber encerramento explícito. A porta antiga expira. A nova deve devolver o veredito e recolher o processo. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:593-608`.
7. Contraprovas: sonda sem conclusão, saída prematura, veredito de erro e pedido necessário sem resposta devem continuar vermelhos. `app/core/tests/smoke_feriado_chromium.js:52-54,97-98,225-232`.
8. Usar o selo de lançamento existente para impedir portas antigas sobreviventes. `app/core/tests/test_selo_smoke_processo.py:2454-2455`.

Sem reabertura e sem aumento do prazo, conforme `CLAUDE.md:11-23` e a restrição desta obra. RED e cura ainda [nao verificado].

## 5. Até o pouso — classificação de suíte vermelha [nao verificado]

`^AssertionError: Prazo de` basta **para localizar falhas de prazo do lançador**, quando o traceback passa pela porta que as produz. `app/core/tests/smoke_processo.py:30,69-72`.

Para classificar a causa:

| Evidência | Conclusão autorizada |
|---|---|
| Prazo de 120 s em `abre` | A abertura não terminou no prazo. `app/core/tests/test_smoke_chromium.py:115-122` |
| `PASSO fim` e DOM de saída vazio | A sonda chegou ao final, sem entrega do resultado ao Python. `x_1_paradas.txt:2-20` |
| Veredito completo e válido, seguido de processo preso | Parada de encerramento demonstrável pelo protocolo. `app/core/tests/smoke_feriado_chromium.js:40-50` |
| Último registro `PASSO espera` | Causa da espera [nao verificado]. |
| Veredito contendo erro ou asserção de tela violada | Suíte vermelha pela medição da tela. `app/core/tests/test_smoke_resolver.py:94-104` |

**A última queda fornecida em `p15/r1_parou` prova o vencimento do processo.** Pelo traceback e pela saída vazia, a qualidade da tela e a causa específica da parada permanecem [nao verificado]. As mensagens DBus e VAAPI, isoladamente, são insuficientes. `x_3_paradas_antigas.txt`, trecho final.

A assinatura serve para triagem. Absolver a tela exige o veredito íntegro e a avaliação das asserções originais. `app/core/tests/test_smoke_resolver.py:94-104`.

## 26/12 14:38 · sessao f9d168355a5e · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: registrar os cortes e concluir o brief na vez aprovada | onde: CLAUDE.md:46 [nao verificado]

## DIVERGENCIA

Nenhuma divergência remanescente.

| Divergência anterior (x_9) | Resposta recebida | Reconferência |
|---|---|---|
| 1. Caso de origem incompleto | x_8, item (CASO-DE-ORIGEM), manda escolher pessoa e dia reais da rajada. x_7 identifica col707, 24/12/2026, competência 01/2027, entrada às 07:00:07, com resultado esperado. | **Respondida.** Cumpre a forma exigida em `CLAUDE.md:46-49` e `app/docs/CORTES.md:871`. A ocorrência em produção está [nao verificado]. |
| 2. Recalcular na tela dia já lavrado | x_8, item (2), determina «mostra o gravado ate a conta chegar», com indicação de pendência no dia, total, PDF e cartão. | **Respondida.** Preserva a L-095 e o tratamento existente do dia sem lavratura. `app/docs/LEIS.md:115`; `app/ponto/services/espelho.py:122-138`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:12-14`. |

A parada pelos cinco leitores também foi respondida. O item (1) de x_8 diz «opcao (a), segue» e estabelece expressamente as condições da prova e da próxima parada. As duas divergências de x_9 e aquela condição de parada estão superadas no desenho aprovado. (`x_8_resposta_do_ronald.txt:3-5`)

## OBSERVACAO

### 1. Caminho do TXT

Censo confirmado em x_9, aproveitado nesta reconferência conforme solicitado.

| Leitor | Campo decisório | Fonte atual | Efeito com conta na fila |
|---|---|---|---|
| `index.html:87` → `app/folha/urls.py:24` | Empresa, mês e ano | POST | Define o universo. |
| `app/folha/porta_export.py:1377-1417` | Liberação da porta | Carimbo gravado | Pode liberar ou recusar a emissão. |
| `app/folha/views.py:179-197` | Existência de mensal aberto/aprovado | Mensal gravado | Pode recusar toda a emissão. |
| `app/ponto/services/fechamento.py:758-814` | Universo da apuração | Cadastro e fatos atuais | Recalcula em memória. |
| `app/ponto/services/fechamento.py:1198-1201` | Estado do mensal | Gravado, ou aberto quando inexistente | Conserva estado anterior. |
| `app/folha/export.py:903-912,978-1015` | Rescisão, código Domínio, férias | Cadastro e fatos | Aplica exclusões ordinárias. |
| `app/folha/export.py:1030-1097` | Cadastro zero | Recálculo e cadastro | Pode excluir por falta de jornada cadastrada. |
| `app/folha/export.py:1430-1495` | Veredito, furo, protesto | Célula gravada | Pode reter pela situação lavrada. |
| `app/folha/export.py:1104,1166-1189` | Rubricas homologadas | Recálculo e catálogo | Pode excluir por rubrica. |
| `app/folha/export.py:1121-1127` | Matrículas entregues | TXT vigente | Preserva inclusão quanto ao crivo de HE. |
| `app/folha/export.py:1129-1149` | HE sem decisão | Retrato gravado | Pode determinar retenção. |
| `app/folha/export.py:832-840` | Estado permitido no TXT | Estado herdado do mensal | Pode excluir da montagem. |
| `app/folha/export.py:419-475,842-849` | Quantidade das rubricas | Recálculo em memória | Apura o valor no clique. |
| `app/folha/export.py:169-185,850-855` | Faltas | Ausências decididas | Acrescenta os lançamentos correspondentes. |
| `app/folha/export.py:34-44` → `app/folha/models.py:204-219` | Linha e conteúdo definitivo | Resultado dos leitores anteriores | Grava o arquivo. |

Os cinco leitores devolvidos na conferência anterior foram expressamente autorizados pelo item (1) de x_8:

- `estado_da_porta`;
- `gerar_dominio_txt`, na guarda `fechamentos.exists()`;
- `_dias_sem_decisao`;
- `he_pendente_lavrado.ler`;
- `montar_linhas_export`.

A autorização exige igualdade linha a linha, inclusão dos casos de HE nova e mudança de veredito, mesmo carimbo da porta e nenhuma medição intermediária. Se a pendência alterar a composição ou o conteúdo do arquivo, a parada volta a valer. (`x_8_resposta_do_ronald.txt:4`)

**Cuidados adicionais da prova:**

- O primeiro TXT altera `matriculas_entregues`. As duas execuções precisam partir do mesmo estado inicial. (`app/folha/export.py:1121-1129`)
- Dois arquivos iguais podem carregar o mesmo erro de HE. A prova pela L-097 continua obrigatória. (`app/docs/LEIS.md:117`)
- O consumo completo também executa a fábrica de perguntas e decisões de HE. A igualdade deve alcançar esses efeitos. (`app/chamados/reconciliador.py:1700-1718`)
- A empresa sem mensal tem prova própria de recusa seguida de emissão, conforme a exceção expressa de x_8. (`app/folha/views.py:179-197`; `x_8_resposta_do_ronald.txt:4`)

### 2. Carimbo, medição e aprovação

| Porta | Situação atual | Entrada de `conta_pendente` |
|---|---|---|
| Gerar TXT | Turno aberto integra `travas_aprovacao`, impedindo o carimbo. | Acrescentar a trava, preservando a classificação para emissão. `app/folha/export.py:950-960`; `app/folha/views.py:236-244`. |
| Aprovação individual | Turno aberto impede aprovação antes do escritor. | Consultar a mesma autoridade. `app/ponto/views.py:1534-1543`. |
| Aprovação em lote | Pula pessoas com trava e aprova as aptas. | Integrar classificação, ordem das travas e mensagem de pulados. `app/ponto/views.py:43-55,1327-1357,1385-1399`. |
| Escritor da aprovação | Grava sem consultar pendência financeira. | Revalidar sob trava, evitando corrida entre consulta e escrita. `app/ponto/services/fechamento.py:1646-1687`. |
| Medição da porta | Mede em dois universos. | Excluir pendentes de ambos os laços e declarar a quantidade excluída. `app/folha/porta_export.py:537-551,681-697,738-804`. |
| Cartão × TXT | Possui universo próprio. | Aplicar a mesma pergunta. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-68`. |

Após cinco falhas, a pessoa volta ao universo da medição, mas permanece pendente para aprovação, conforme a distinção expressa do aval. (`x_1_aval.txt:5`)

O carimbo no clique seguinte depende de mensal existente, estado aberto e ausência das demais travas. (`app/folha/views.py:238-240`)

### 3. Cortes vivos

| Corte | Conferência |
|---|---|
| HE-RETEM-SO-O-COLAB-1712-1445 | Preservado. A pendência financeira deixa de ser motivo adicional de retenção. `app/docs/CORTES.md:857`. |
| RESPOSTAS-COERENCIA-1.6 | Continua devido: «o filtro mora DENTRO do juiz». x_7 declara expressamente essa dívida. `app/docs/CORTES.md:709`. |
| COERENCIA-PORTAO | A divergência efetivamente medida continua sujeita à recusa existente. `app/docs/BACKLOG.md:1448`. |
| PORTA-MEDE-O-MES-QUE-FECHA | Preservar medição da competência anterior, validade diária e cartão × TXT por competência. `app/docs/CORTES.md:1064,1125-1134`. |
| POUSO-REGRAVA | Continua integralmente vigente. `app/docs/CORTES.md:1344-1351`. |
| O-OUTBOX-CONTRATO-DE-ENTRADA | Compatível com pedido durável emitido pela porta única, no mesmo atomic do fato. `app/docs/CORTES.md:680`. |
| PORTA-DO-DINHEIRO-JA-EXISTE | Preservar a autoridade financeira existente e a deduplicação por competência. `app/docs/CORTES.md:558`. |

A busca por obra e funções não revelou outro corte contrário às emendas recebidas. Os cortes encontrados no `app/docs/CORTES.md:2064-2074,2167-2180` tratam da ordem e da autorização anterior de medir, posteriormente complementadas pelos anexos x_3, x_1 e x_8.

### 4. Trava JUIZ-NOVO

A frase literal de `x_1_aval.txt:1` contém a autorização exigida para `conta_pendente`. Para satisfazer o selo, precisa constar do `CORTES.md`, que é o arquivo consultado pelo teste. (`CLAUDE.md:74-76`; `bin/tests/test_juiz_novo_tem_corte.sh:27-44`)

A busca pelo identificador `conta_pendente` na cópia não encontrou colisão. A pergunta autorizada é distinta das travas existentes em `app/core/juizes.py:331-340` e `app/folha/export.py:950-960`.

### 5. Chave no cadastro

`ParametroSistema` comporta a chave por empresa sem migration. Existe precedente de leitura operacional com chave ausente significando desligado. (`app/core/models.py:187-212`; `app/chamados/services/solicitacoes_no_app.py:14-21`)

O cadastro pela UI continua obrigatório. A tela atual de parâmetros é somente leitura. O cadastro da empresa possui escritor próprio. (`app/docs/LEIS.md:64`; `app/core/views_config.py:483-497`; `app/colaboradores/services/estrutura.py:20-24`)

Leitores existentes no caminho da batida:

- Cascas da API, entregando colaborador e origem ao chokepoint. (`app/api/views.py:667`; `app/api/views_core.py:656`)
- Apuração, lendo o corte da empresa. (`app/ponto/services/fechamento.py:875`; `app/ponto/janelas.py:48-75`)
- Escritor financeiro, relendo colaborador e empresa sob trava. (`app/ponto/services/fechamento.py:2457-2475`)
- Consumidor, resolvendo a competência pelo cadastro atual e data do evento. (`app/chamados/reconciliador.py:1753-1761`)

### 6. Percursos da batida com a chave ligada

| Caminho | Dono da conta e cuidado |
|---|---|
| Normal | Pedido durável junto da batida, com baixa pelo escritor existente. `app/ponto/registro_batida.py:229-283`; `app/ponto/portas/celula.py:1726-1789`. |
| Pedido dá erro | Conta síncrona prevista pelo aval. Se também falhar, o código atual registra aviso e existe risco de ficar sem pedido durável. `app/ponto/services/fechamento.py:2420-2433`. |
| Dia sem célula | Outra célula da competência serve como representante. Sem nenhuma, conta síncrona, sujeita ao risco anterior. `app/escala/models.py:2020-2028`; `app/ponto/portas/celula.py:1748-1768`. |
| Batida retirada antes do consumo | Retração pelo escritor existente e recálculo pelos fatos apuráveis atuais. `app/ponto/registro_batida.py:399-408`; `app/ponto/turnos.py:2997`. |
| Competência guardada | Veto definitivo com baixa identificada, preservando a guarda. `app/ponto/services/fechamento.py:1608-1625`; `app/chamados/reconciliador.py:1760-1765`. |
| Cinco falhas | Pedido gravado, fora da fila viva, com alarme. Continua pendente até recuperação. `app/chamados/reconciliador.py:1580-1599,1724-1742`. |

Três cuidados sobre as conclusões novas de x_7:

- A recusa `sem_dia_da_jornada` permite processar o mensal, mas preserva eventual lavra diária anterior. A afirmação de que o dia fica sempre sem linha só vale quando não havia linha. (`app/ponto/services/fechamento.py:1465-1467,1507-1514,1573-1578`)
- A ordem de travas proposta precisa ser implantada também no consumidor. Hoje ele trava primeiro o evento financeiro. (`app/chamados/reconciliador.py:1753-1761`)
- Troca de empresa ou corte precisa manter identificável o pedido pendente durante a transição, considerando que o consumidor resolve a competência pelo cadastro relido. (`app/chamados/reconciliador.py:1758-1761`)

A execução deve provar principalmente a falha combinada do pedido e da conta síncrona. O alarme de cinco tentativas cobre pedidos existentes. (`app/chamados/management/commands/reconciliar_chamados.py:116-143`)

### 7. Apresentação do dinheiro

A solução de x_8, item (2), preserva a autoridade do `DiaPago`, incluindo valores zero. O dia sem lavratura conserva o caminho atual e o rótulo «sem apuração ainda». (`app/ponto/services/espelho.py:122-138`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:12-14`)

A marca na página servida dentro do app está expressamente autorizada no Proibido de x_8. A exceção para o restante do aplicativo também está escrita no item (2). (`x_8_resposta_do_ronald.txt:5,16`)

A prova precisa alcançar o dia, o total mensal correspondente, PDF e cartão. Todos são leitores da mesma autoridade financeira. (`app/docs/LEIS.md:115`)

### 8. Proibido, Pronto, rito e números

- **Proibido:** motor, migration fora da exceção, segundo cálculo mensal, alteração da competência guardada e nova barreira à batida são compatíveis com `CLAUDE.md:123-134` e `app/docs/LEIS.md:78,115`.
- **Pronto:** igualdade entre os dois caminhos é prova de regressão pertinente. Permanecem os casos pela regra e propriedades fixas. (`CLAUDE.md:39-49`; `app/docs/LEIS.md:159`)
- **Rito:** mão única, RED, verificador, inteira, mutantes, opus final e teto de duas voltas por fatia são compatíveis com `CLAUDE.md:163-178,277-283`.
- **Escopo do brief:** incluir consumidor, vigia, cadastro e leitores da API. (`app/chamados/reconciliador.py:1654`; `app/colaboradores/services/estrutura.py:20-24`; `app/api/views.py:1439`)
- **Dependência:** conferir no brief o consumo do juiz do dia ainda em unificação pela DIA-DA-BATIDA-JUIZ-UNICO. A regra de dependência continua vigente. (`CLAUDE.md:273-276`; `app/docs/BACKLOG.md:1946`)
- **Alarme:** a cadência de um minuto, cinco tentativas e vigia de quinze minutos estão confirmados no código. O alarme novo de dez minutos é requisito de construção. (`app/config/crons.py:429-430`; `app/chamados/reconciliador.py:1542-1544`; `app/chamados/management/commands/reconciliar_chamados.py:128-143`)

## NAO VERIFICADO

- Impacto final de 0 colaboradores e 0 minutos e igualdade das rodadas da sombra. [nao verificado]
- P95 de 11 s contra 5 s, atraso de 77 s, estimativa de 20 s, 14 pedidos em sete dias e máximo de 30 s. [nao verificado]
- As 3 batidas sem célula entre 5.645, as 27 batidas da rajada, o caso de origem, as reservas, as trocas de empresa e o alcance por empresa declarados em x_7. [nao verificado]
- Compatibilidade efetiva das marcas com o aplicativo instalado. [nao verificado]
- Entrega do TXT da competência 12 e estado operacional das obras precedentes. [nao verificado]
- Registro dos avais de 26/12 posteriores à cópia e execução efetiva das provas previstas. [nao verificado]

O encaminhamento é verde para o brief, respeitada a vez aprovada. O portão específico dos cinco leitores permanece como condição de aceitação da obra. (`x_8_resposta_do_ronald.txt:4`; `.claude/skills/fila-e-dossie/SKILL.md:32-35`)

## 26/12 14:38 · sessao 48a99c228473 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: registrar a resposta de x_8 e seguir a fila, com medicao previa das contas livres | onde: app/core/views_supervisao_campo.py:89

## DIVERGENCIA

**D1 de x_9 — RESPONDIDA integralmente.**

O Proibido de x_1 mandava dizer que o supervisor ausente da lista estava sem conta.

O item (3) de x_8 determina expressamente:

> A gaveta diz o motivo de verdade, pela mesma funcao do quadro Supervisores do CAMPO-PAGINA-UNICA-2612-1340, que passa a cobrir tambem a pessoa que nao esta ativa, com a situacao dela.

A resposta satisfaz as duas regras que fundamentavam D1.

- L2 — “Tela e acao consultam a MESMA funcao.” `app/docs/LEIS-UI.md:23-25`.
- L7 — o texto explicativo “sai do MESMO mapa que o juiz usa”. `app/docs/LEIS-UI.md:77-80`.

O Proibido de x_8 também autoriza expressamente essa alteração na gaveta. A função compartilhada pode distinguir a situação cadastral da pessoa e a validade da conta, preservando `contas_de_gestao` como autoridade. `app/colaboradores/services/estrutura.py:310-316`, `app/templates/core/partials/_supervisores_linha.html:4`.

**Nenhuma divergência nova decorrente da resposta.** A alteração cabe na rota existente, no momento em que a gaveta carrega a lista de supervisores. `app/core/views_supervisao_campo.py:89-95`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:188-204`.

## OBSERVACAO

As 12 observações de x_9 permanecem aplicáveis. As confirmações anteriores sobre o código foram aproveitadas nesta reconferência.

**O1. Entrada e cortes vivos.** A exceção à pergunta (2) da ENTRADA-DE-OBRA está expressa. As demais perguntas continuam devidas. Preservar a precedência da LISTA e das outras obras já priorizadas, considerando também QUATRO-RESPOSTAS-2612-0620. Nenhum outro corte contrário foi identificado na busca por obra e função. `CLAUDE.md:255-283`, `app/docs/CORTES.md:1984-1991`, `:2150-2156`, `:2193`.

**O2. Impacto.** O registro confirma 216 postos, dos quais 211 estavam sem supervisor, na medição anterior. O item (3) modifica a aceitação de gravações concorrentes e exige o rito correspondente. `app/docs/BACKLOG.md:3057`, `CLAUDE.md:175-178`.

**O3. Endereços antigos.** Preservar os chamadores identificados em x_9.

| Chamador | Referência |
|---|---|
| Pílulas e atalhos | `app/core/views_painel_campo.py:38-44` |
| Formulário e link Sem supervisor | `app/templates/core/painel_campo.html:14-34`, `:61` |
| Configurações | `app/templates/core/config/hub.html:15` |
| Redirecionamento antigo, com `modo_app` | `app/core/views_supervisao_campo.py:58-61` |
| Consulta situacional | `app/colaboradores/views.py:2800` |

Preservar os significados dos parâmetros `posto`, `q`, `praca`, `estado` e `dia`. `app/core/views_painel_campo.py:88-112`.

**O4. Números e busca.** Equipe e turno devem continuar vindo de `gaveta_posto.equipes`. Os contadores, os filtros e as marcações precisam representar o mesmo universo. A busca por pessoa deve preservar a prova contra a combinação indevida de nomes de pessoas diferentes. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/core/tests/test_painel_campo_postos.py:46`, `:70-72`, `app/docs/LEIS-UI.md:12-25`.

**O5. Elegibilidade e a emenda de x_8.** A lista da gaveta hoje devolve somente `pk` e `nome` dos supervisores ativos. O script deduz a causa da ausência e imprime “não está ativo”. Para cumprir x_8, a resposta dessa mesma rota deve disponibilizar também o motivo real pelo leitor compartilhado, inclusive para o supervisor indisponível que a gaveta já mostrava. O identificador dele já está disponível em `data-dono`. Isso cabe nas permissões expressas dos dois avais. `app/core/views_supervisao_campo.py:89-95`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:192-204`, `app/templates/colaboradores/partials/painel_posto.html:10`.

**O6. Escritores atuais, conforme o censo de x_9.**

| Estado | Escritor | Trava atual |
|---|---|---|
| Supervisor do posto | `por_postos_supervisor` e executor comum | Postos por PK, `no_key=True`. `app/colaboradores/services/estrutura.py:164-166`, `:207-225` |
| Retirada e Desfazer | Mesmo executor | Mesma trava. `app/colaboradores/services/estrutura.py:169-182` |
| Ligação de conta | `ligar_conta` | Transação e unicidade. `app/colaboradores/services/estrutura.py:325-348` |
| Desligamento de conta | `desligar_conta` | Trava da ligação. `app/colaboradores/services/estrutura.py:364-374` |
| Perfil, grupos e ativação | Portas atuais de credenciais e usuários | Sem trava compartilhada com a supervisão. `app/core/credenciais.py:126-141`, `:199-204`, `app/core/views_usuarios.py:70-88`, `:191-212`, `:347-352` |

O Desfazer atribui o dono anterior pelo executor comum, por fora de `por_postos_supervisor`, e também precisa da recusa prevista. `app/colaboradores/services/estrutura.py:174-182`, `:215-225`.

**O7. Ordem das travas.** A recusa cabe nas portas existentes, mantendo a ordem postos → ligações. O desligamento deve proteger a ligação antes de verificar postos, sem adquirir suas travas em ordem inversa. A troca de conta mantém a transação externa, e o Excluir precisa conferir os postos remanescentes com a ligação protegida. A prova concorrente continua devida, inclusive contra a gravação de feriado. `app/colaboradores/services/estrutura.py:207-225`, `:364-374`, `app/core/views_supervisao_campo.py:163-191`, `app/colaboradores/tests/test_porta_posto_supervisor.py:355-389`.

**O8. Excluir e conta.** O Excluir da linha envia destino vazio pela rota existente. O quadro inferior conserva seu destino escolhido. Retira-se somente a oferta de Desfazer após Excluir. A correção da seleção por teclado deve impedir a gravação pelo simples evento `change`. `app/core/views_supervisao_campo.py:174-191`, `app/templates/core/partials/_supervisores_script.html:246-259`, `:290-295`.

**O9. Histórico.** Reaproveitar `_historico`, `_dia_de`, a rota do detalhe, o PDF e a gaveta da casa. A troca de dia precisa carregar a origem da abertura e manter a volta quando veio da lista. A etapa 3 da Central permanece apenas registrada, conforme x_8. `app/core/views_painel_campo.py:56-63`, `:116-170`, `app/templates/core/partials/_painel_campo_dia.html:5-9`.

**O10. O que sai pela L-111.**

- Estrutura de abas, `_ABAS`, `_ICONES` e tabela antiga de Postos, preservados os leitores necessários. `app/core/views_painel_campo.py:21-22`, `:66-107`, `app/templates/core/painel_campo.html:46-64`.
- Ramo de atualização exclusivo da tabela antiga. O ramo compartilhado com a página cadastral permanece necessário. `app/templates/colaboradores/partials/_gaveta_posto_script.html:239-263`.
- Quadro Colaboradores, inclusão provisória, estado `novos` e arrastar pessoas. A busca existente continua com chamador na escolha de colaborador. `app/templates/core/partials/_supervisores_quadros.html:26-30`, `app/templates/core/partials/_supervisores_script.html:27-70`, `:262-281`, `:312-330`, `app/core/views_supervisao_campo.py:80-104`.
- Oferta de Desfazer após Excluir. A rota e o escritor continuam necessários aos movimentos de postos e à gaveta. `app/core/urls.py:55-56`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:282-283`.

Código e testes exclusivos que perderem o último chamador saem no mesmo pouso. `app/docs/LEIS.md:139`.

**O11. Testes atingidos.** Mantém-se o censo de x_9, especialmente os testes de abas, inclusão provisória, Excluir seguido de Desfazer, filtros, histórico, gaveta e a prova da trava única antiga. A nova prova da causa real deve cobrir também a situação cadastral da pessoa, conforme x_8. `app/core/tests/test_supervisao_campo.py:133-176`, `:282`, `app/core/tests/test_smoke_supervisao_campo.py:384-420`, `:483-515`, `app/core/tests/test_painel_campo_postos.py:32-119`, `app/colaboradores/tests/test_porta_posto_supervisor.py:89-110`, `app/colaboradores/tests/test_ligacao_conta.py:308-343`.

**O12. Proibido, Pronto e rito.** Com D1 respondida, nenhuma impossibilidade de cumprimento foi identificada. Permanecem RED, volta intermediária, suite inteira, verificação do Codex, mutantes, censo e opus final pela concorrência. Se o diff exigir apagar arquivo usado em produção, a classificação passa pelo juiz de mão única e permanece a exigência de `!`. Os selos de interface abrangem as duas cascas. `CLAUDE.md:150-178`, `:193-196`, `bin/mao_unica.py:285-286`, `.claude/skills/ front-ui/SKILL.md:15-17`, `.claude/skills/cura-e-selos/SKILL.md:50-57`.

## NAO VERIFICADO

- Quantidade atual de contas de gestão livres por perfil, exigida antes da construção. **[nao verificado]**
- Impacto atual de zero colaboradores e zero minutos, quantidade de supervisores sem conta e distribuição dos motivos de inelegibilidade. **[nao verificado]**
- Teste manual de 26/12, uso real dos endereços antigos em produção, desempenho e apresentação nas duas larguras. **[nao verificado]** [nao verificado]
- Registro integral de CAMPO-PAGINA-UNICA-2612-1340 e TARDE-TRES-ITENS-2612-1415 na cópia. A reconferência utiliza os textos literais fornecidos nos anexos. **[nao verificado]**
- Estado atual dos pousos da fila. **[nao verificado]**

A pendência de medição das contas livres deve ser cumprida pela função real, considerando as ligações vivas, antes do construtor. `app/colaboradores/services/estrutura.py:310-316`, `app/core/views_supervisao_campo.py:72-77`.

## 26/12 14:32 · sessao a2515e4a5f1a · PILHA-DA-BATIDA-RECALCULO-INLINE · sonda · origem=Code

RESUMO: verde | proximo: ligar a chave na emp4 | onde: col707, 24/12 [nao verificado]

**1. Sim, a col707 é uma entrada comum.** Tipo E, origem app, intervalo False, pergunta None, retratada False e substituição None. (sonda/anexos:4)

**2. Alcance em 14 dias inteiros até 25/12/2026**

| Empresa | Batidas/dia média | Maior | Pessoas/dia média | Maior | Pessoas distintas | Fonte |
|---|---:|---:|---:|---:|---:|---|
| emp1 | 0,1 | 1 | 0,1 | 1 | 1 | sonda/anexos:8 |
| emp2 | 670,3 | 792 | 257,6 | 287 | 403 | sonda/anexos:9 |
| emp3 | 141,1 | 169 | 61,7 | 70 | 91 | sonda/anexos:10 |
| emp4 | 25,4 | 36 | 11,4 | 14 | 16 | sonda/anexos:11 |

**3. A emp4 deve ser a primeira a ligar a chave.** É a menor empresa com batidas todos os dias, com mínimo de 16 batidas diárias e 16 pessoas distintas no período. (sonda/anexos:8-11)

Referências numeradas a partir da primeira linha de conteúdo do dado raspado.

## 26/12 14:29 · sessao 4d560bd94be4 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 1 | proximo: fechar o brief da fatia 1 e registrar o corte do juiz | onde: app/chamados/reconciliador.py:1753

## 1. MAPA DO CONTRATO

| Seção | Existe hoje | Falta ou diverge |
|---|---|---|
| Resposta antecipada | Escritor único da batida, dedup e resposta pelas três portas de registro. | Retirar a conta mensal da pilha da resposta. `app/ponto/registro_batida.py:171,229-236` |
| Batida e pedido juntos | Outbox transacional e porta única de emissão. | A batida ainda agenda o mensal em memória. `app/ponto/services/fechamento.py:2430`, `app/ponto/portas/celula.py:1726-1737` |
| Falha do pedido | Proteção contra falha do recálculo. | Savepoint próprio para a emissão, seguido do caminho síncrono quando ela falhar. `app/ponto/registro_batida.py:251-259` |
| Dia sem célula | Pedido financeiro associado a `celula_id` obrigatório. | Procurar representante na mesma competência. Hoje a REGEN procura apenas a célula do primeiro dia atingido. `app/escala/models.py:2020`, `app/ponto/portas/celula.py:1748-1768` |
| Fila parada | Fila durável, consumidor de minuto em minuto, exclusividade e cinco tentativas. | Prioridade financeira, novas leituras durante o minuto e alarme financeiro por idade. `app/chamados/reconciliador.py:1542-1599,1654-1742` |
| Aprovação | Autoridade central das `travas_aprovacao`. | Acrescentar a pendência às travas e reconferir no escritor. `app/folha/export.py:881-967`, `app/ponto/services/fechamento.py:1646-1687` |
| TXT | Recálculo em memória e carimbo de aprovação separado da entrada no arquivo. | Pular a aprovação de quem tem conta pendente e modificar a mensagem da empresa sem mensal elegível. `app/folha/views.py:179-244` |
| Medida da porta | Medição por pessoa e carimbo por empresa/competência. | Excluir temporariamente a pessoa da medição, contabilizar a exclusão e reincluir após cinco falhas. `app/folha/porta_export.py:537-551,681-804` |
| Dia sem número | `horas_do_dia` oferece número calculado com identificação da fonte. | Transportar a identificação existente até os leitores pertinentes. `app/ponto/services/espelho.py:122-138` |
| Dia lavrado | O gravado prevalece, inclusive zero. | Acrescentar a marca de pendência. `app/ponto/services/espelho.py:122-138` |
| Total, PDF e cartão | Autoridade compartilhada de totais. | Transportar a pendência das competências abrangidas. `app/relatorios/cartao_pela_celula.py:54-83,292-381` |
| Retrato, fechamento, relatórios e ranking | Leitores de projeções financeiras. | Linha sem número e contador de pessoas pendentes. `app/folha/retrato_folha.py:1380`, `app/ponto/services/fechamento_lista.py:52`, `app/folha/services/ranking_he.py:94-157` |
| Chave e volta | Cadastro de parâmetros por empresa. | Nova chave, escritor pelo cadastro e bifurcação na batida. `app/core/models.py:187-212`, `app/chamados/services/solicitacoes_no_app.py:10-21` |
| Mesmo número | Mesma autoridade mensal e mesmos fatos apuráveis. | Prova de igualdade com a atomicidade definitiva, concorrência e todos os casos RED. `app/ponto/services/fechamento.py:654,1572-1589`, `app/ponto/turnos.py:2997-3030` |

### Achados que qualificam o contrato

- **Os 77 segundos são a mediana da espera.** Nas três rodadas completas B, as medianas foram 77,554 s, 76,683 s e 77,653 s. O pior observado foi 86,806 s. O canário esperou 81,447 s. `x_7_medida_da_sombra.txt:4,6,8,10` (anexo).
- O ganho de P95 foi de aproximadamente 10,3–11,3 s para 4,0–4,8 s. As projeções numéricas fornecidas coincidem nas seis rodadas completas. A previsão de aproximadamente 20 s para a fila reformada permanece [nao verificado]. `x_7_medida_da_sombra.txt:5-10` (anexo).
- **A baixa financeira atual pode declarar concluído um pedido cuja rubrica diária foi recusada.** O mensal incrementa `processados` mesmo com `recusou_motor`; o consumidor aceita `lavrados` como condição de baixa. `app/ponto/services/fechamento.py:1507-1515,1572-1578`, `app/chamados/reconciliador.py:1760-1765`.
- **A fila atual exclui eventos posteriores ao corte inicial da rodada**, mesmo quando ainda existe tempo disponível. `app/chamados/reconciliador.py:1680-1684,1738-1739`.
- A conta mensal preserva os carimbos existentes e cria mensal aberto quando necessário. Assim, um mensal anteriormente aprovado continua aprovado durante a pendência. O novo clique deverá impedir um novo carimbo conforme o aval. `app/ponto/services/fechamento.py:1198-1218,1405-1423`.
- A afirmação sobre HE e veredito exige qualificação. O mensal não é o escritor desses fatos, mas o mesmo consumidor executa posteriormente decisões de HE e outros efeitos da célula representante. A equivalência dos TXT precisa cobrir esses efeitos. `app/chamados/reconciliador.py:1700-1718`, `app/ponto/services/ponta_pequena.py:110-119`.
- A promessa de nenhuma batida barrada deve ser entendida como nenhuma barreira adicional por causa da fila. As recusas e a deduplicação atuais continuam regidas pelas portas existentes. `app/docs/LEIS.md:78`, `app/ponto/registro_batida.py:189-225`.

## 2. ESCRITORES

### Batida e agendamento financeiro

- `registrar_batida` — criação e chamada de `_fechamento_por_evento`. `app/ponto/registro_batida.py:229-236`.
- API de ponto, casca principal — registro pelo chokepoint. `app/api/views_core.py:654-674`.
- API de ponto, outra casca — registro pelo mesmo chokepoint. `app/api/views.py:665-685`.
- PWA — registro de chão com origem `app`. `app/ponto/services/triagem_batida.py:719-735`.
- `anotar` — alteração de campos e agendamento quando muda a apuração. `app/ponto/registro_batida.py:337-397`.
- `retratar_batida` — retirada lógica da marca, delegando a `anotar`. `app/ponto/registro_batida.py:399-408`.
- `restaurar_batida` — reapresentação e recálculo síncrono na revisão. `app/ponto/registro_batida.py:411-429`.
- `apagar` — exclusão e chamada direta de `recalcular_por_evento`. `app/ponto/registro_batida.py:431-453`.
- `anexar_foto` — grava foto e anota a Batida, podendo despertar novamente seus sinais. `app/ponto/registro_batida.py:460-475`.
- `semear` — criação em lote para ensaio. `app/ponto/registro_batida.py:495-499`.
- `apagar_em_ensaio` — exclusão de lote para ensaio. `app/ponto/registro_batida.py:505-509`.
- Resolução pelo chamado — registro, anotação, foto e retratação. `app/chamados/services/acoes_chamado.py:44-69,262`.
- Materialização de resposta de disputa — criação e vinculação da pergunta de origem. `app/chamados/services/materializacao.py:1753,1817,1880`.
- Regularização externa — criação, exclusão e alteração. `app/chamados/services/regularizacao_ext.py:67,139,157`.
- Justificativas — criação e anotação de saída. `app/ponto/services/justificativa.py:424,440,764,782`.
- Ajustes pela página de ponto — anotação, exclusão e criação. `app/ponto/views.py:464,1812-1834`.
- Troca de tipo — anotação e relavra das competências julgadas. `app/ponto/services/flip_batida.py:53-107`.
- Retratação humana — retirada e anotação pela porta. `app/ponto/services/retratar_humano.py:171,203`.
- Veredito de célula — criação de marca pela porta. `app/ponto/services/veredito_celula.py:503`.
- Revisão da retratação — restauração pela porta. `app/ponto/services/par_relampago_na_lista.py:511`.
- Foto posterior das duas APIs e da tela — delegação a `anexar_foto`. `app/api/views_core.py:760,826`, `app/api/views.py:771,847`, `app/ponto/views.py:3130`.

A declaração dos escritores permitidos de Batida e FotoBatida confirma a concentração em `registro_batida.py`. `app/core/portas.py:105-106`.

### EventoCelula

- `emitir_evento_celula` — INSERT único. `app/ponto/portas/celula.py:1726-1737`.
- `_emitir_pedido_recalculo` — pedido financeiro da REGEN. `app/ponto/portas/celula.py:1748-1768`.
- `salvar_e_emitir` — emissão no atomic da célula. `app/ponto/portas/celula.py:1780-1789`.
- Emissão de folgas reescritas. `app/ponto/portas/celula.py:1771-1777`.
- Emissão na reescrita da grade. `app/ponto/portas/celula.py:1594`.
- Núcleo — emissão pelo turno aberto que fechou. `app/ponto/nucleo.py:87-97`.
- Signal da pergunta — emissão. `app/chamados/signals.py:224-232`.
- Nascimento de chamado pelas duas portas. `app/chamados/models.py:1078-1079,1199-1200`.
- `PerguntaDisputa.acordar_celulas` — emissão por mudança relevante da pergunta. `app/chamados/models.py:4044-4063`.
- Vigia de hora — emissão pelo prazo vencido. `app/ponto/services/vigia_de_hora.py:103-124`.
- Semeadura — chamados vivos e perguntas órfãs. `app/chamados/reconciliador.py:1617-1649`.
- `baixar_pedido_recalculo` — grava `recalculado_em`. `app/ponto/portas/celula.py:1740-1745`.
- REGEN — baixa imediata quando aquele ato já produziu a lavra completa. `app/ponto/portas/celula.py:1766-1768`.
- Consumidor — baixa financeira depois da lavra ou veto definitivo. `app/chamados/reconciliador.py:1744-1769`.
- Consumidor — incrementa tentativas, registra erro, adia ou baixa o processamento geral. `app/chamados/reconciliador.py:1724-1733`.
- Morte — predicado de cinco tentativas, sem nova escrita de estado. `app/chamados/reconciliador.py:1582-1594`.
- Retenção — apaga eventos processados depois de sete dias. `app/chamados/reconciliador.py:1543,1740`.
- Rearme de pedido financeiro morto — nenhuma porta localizada na busca de escritores. [nao verificado].

### Mensal e rubricas do dia

- `recalcular_fechamento_mes` — criação, gravação e atualização dos números. `app/ponto/services/fechamento.py:654,1210-1218,1403-1423`.
- `recalcular_fechamento_frota` — delega ao mesmo escritor. `app/ponto/services/fechamento.py:575-589`.
- `recalcular_por_evento` — agenda ou executa o escritor financeiro. `app/ponto/services/fechamento.py:2318-2433`.
- `lavrar_efeito_mensal_no_ato` — recálculo sob as travas do ato. `app/ponto/services/fechamento.py:2436-2453`.
- `recalcular_na_revisao` — relavra da revisão de batida. `app/ponto/services/fechamento.py:2480-2522`.
- Aprovação individual. `app/ponto/services/fechamento.py:1658-1687`.
- Aprovação coletiva, inclusive pelo TXT. `app/ponto/services/fechamento.py:1646-1655`.
- Reabertura individual. `app/ponto/services/fechamento.py:1694-1699`.
- Reabertura coletiva. `app/ponto/services/fechamento.py:1689-1691`.
- Reabertura de período. `app/ponto/services/fechamento.py:1816-1836`.
- Reposição do previsto da REGEN. `app/ponto/services/fechamento.py:1711-1720`.
- Restauração financeira. `app/ponto/services/fechamento.py:1723-1774`.
- Invalidação do previsto. `app/ponto/services/fechamento.py:2113-2130`.
- Invalidação do derivado. `app/ponto/services/fechamento.py:2133-2187`.
- Exclusão financeira de ensaio. `app/ponto/services/fechamento.py:2288-2292`.
- `dia_pago.lavrar` — substituição atômica das rubricas da competência. `app/ponto/services/dia_pago.py:147,380-382`.
- `dia_pago.retratar_exportada` — atualização das linhas existentes e criação das faltantes. `app/ponto/services/dia_pago.py:478,605-616`.
- `dia_pago.apurar_furo_da_exportada` — atualização específica do furo. `app/ponto/services/dia_pago.py:669,746-750`.
- Backfill de DiaPago — escritor mensal em modo de lavratura diária. `app/ponto/management/commands/lavrar_dias_pagos.py:108`.
- Recálculo pela tela. `app/ponto/views.py:1280`.
- Recálculo pelo comando existente. `app/ponto/management/commands/recalcular_fechamento.py:216`.
- Lavra de célula e regeneração — agendamentos financeiros. `app/ponto/portas/celula.py:1634,1800`.
- Decisão e revogação de HE — agendamentos financeiros. `app/ponto/portas/he.py:250,549`.
- Validação de pergunta e folga — agendamentos financeiros. `app/chamados/services/validacao.py:638,865`.
- Veredito humano — agendamento ou relavra no ato. `app/ponto/services/veredito_celula.py:298,666`.
- Justificativa humana — relavra no ato. `app/ponto/services/justificativa.py:354`.

A chave nova alcança somente as três portas de registro de chão. Os demais caminhos permanecem com a temporalidade que já possuem. `app/api/views_core.py:656`, `app/api/views.py:667`, `app/ponto/services/triagem_batida.py:721`.

## 3. LEITORES

Proposta de entrada compartilhada da marca por `conta_pendente`, carregada em lote e entregue aos produtores atuais de contexto. As funções abaixo são os pontos de integração existentes.

### Dia, cartão e totais

| Leitor | Entrada da marca |
|---|---|
| Espelho individual web | `espelho_do_colab` e `montar_dias`. `app/ponto/services/espelho.py:412,1267` |
| Espelho do gestor | Mesmo produtor do espelho. `app/ponto/views.py:163-166` |
| Calendário individual | `contexto_calendario`. `app/colaboradores/services/calendario.py:365,871-906` |
| Calendário na gaveta | Mesmo `contexto_calendario`. `app/colaboradores/services/drawer.py:141-142` |
| Relatório de furos com calendário | Consumir a marca do contexto calendário. `app/templates/relatorios/furos.html:44` |
| Espelho PDF | `_coletar_dados_espelho`. `app/relatorios/pdf_espelho.py:176,615-618` |
| Cartão-ponto | `folha_manda` e coletor compartilhado do PDF. `app/relatorios/cartao_pela_celula.py:292`, `app/relatorios/pdf_espelho.py:693` |
| Total mensal no espelho | `folha_manda`. `app/ponto/services/espelho.py:1376` |
| Ficha do copiloto | `ficha_do_colab`, recebendo a marca do resumo. `app/colaboradores/services/ficha.py:99,200-211` |
| Rescisão, rubricas diárias | `posicao`. `app/folha/services/rescisao.py:91`, `app/templates/folha/_rescisao_posicao.html:53-54` |
| Rescisão, total e banco | `posicao` e `saldo_banco_da_rescisao`. `app/folha/services/rescisao.py:73,91` |
| Espelho dentro do app servido pelo servidor | Mesmo espelho web. `app/api/painel_do_app.py:41-46` |
| API nativa, dias | `api_espelho_v2`, lendo `horas_do_dia`. `app/api/views.py:1507,1577` |
| API nativa, totais | Resumo de `espelho_do_colab`. `app/api/views.py:1640-1668` |

`espelho_do_colab` cobre simultaneamente web, parte do PDF e resumo da API. `folha_manda` cobre os totais compartilhados. `contexto_calendario` cobre o calendário individual e sua gaveta. `app/ponto/services/espelho.py:1267,1376`, `app/colaboradores/services/drawer.py:141-142`, `app/api/views.py:1652-1664`.

### Decisões financeiras

| Leitor | Entrada da marca |
|---|---|
| Aprovar individual | `classificar_export.travas_aprovacao`, reconferido em `aprovar`. `app/ponto/views.py:1534-1543`, `app/ponto/services/fechamento.py:1658` |
| Aprovar lote | Mesmo classificador e `aprovar_lote`. `app/ponto/views.py:1327-1399`, `app/ponto/services/fechamento.py:1646` |
| Aprovação decorrente do TXT | Mesmas travas. `app/folha/views.py:236-244` |
| Gerar TXT | `classificar_export` para o carimbo e `gerar_dominio_txt` para a mensagem da empresa sem mensal elegível. `app/folha/export.py:881`, `app/folha/views.py:196-244` |
| Medir a porta | `medir`, compartilhando a carga entre seus dois universos. `app/folha/porta_export.py:537,681` |
| Medida cartão × TXT | `divergencia` e comando que a percorre. `app/relatorios/cartao_pela_celula.py:207-245`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-68` |
| Estado e apresentação da porta | `estado_da_porta`, lendo cobertura da medição. `app/folha/porta_export.py:1377-1417` |
| Reavaliar vazios | `reavaliar_vazios`, evitando atuação pelo zero provisório. `app/ponto/views.py:1411,1437-1452` |
| Trancar competência | `classificar_export` e `trancar_periodo`. `app/ponto/services/fechamento.py:1784-1814` |
| Validação de PDF | `referencia_do_espelho`. `app/folha/validacao_pdf.py:29,61` |

### Painéis e relatórios

| Leitor | Entrada da marca |
|---|---|
| Lista do fechamento mensal | `montar_resumos`. `app/ponto/services/fechamento_lista.py:52-122` |
| Linhas paginadas do fechamento | Mesmo `montar_resumos`. `app/ponto/views.py:1067-1113` |
| Painel lateral do fechamento | `painel_fechamento`. `app/ponto/views.py:992,1016-1032` |
| Retrato da folha | Carga em lote na leitura do retrato. `app/folha/views_retrato.py:132,202-222` |
| PDF do retrato | Mesmo conjunto de linhas consumido pela tela. `app/folha/views_retrato.py:375` |
| Raio-X da folha | Mesmo retrato e sua classificação. `app/folha/views_retrato.py:517` |
| Prévia da folha | `montar_previa`, repassando a pendência do classificador. `app/folha/previa.py:29-45` |
| Horas do mês e CSV | Carga do relatório. `app/relatorios/views.py:76-120` |
| Extrato parcial | Carga e resumo do extrato. `app/relatorios/views.py:554-587` |
| Gestão de HE e PDF | Produtor da gestão. `app/ponto/services/gestao_he.py:278,321`, `app/ponto/views.py:860` |
| Prévia de autorização de HE | Produtor da autorização. `app/ponto/services/autorizacao_he_periodo.py:172-175` |
| Ranking HE | `ranking`. `app/folha/services/ranking_he.py:94-157` |
| Consulta individual HE | `apuracao_colab`. `app/folha/services/ranking_he.py:174,209-235` |
| API de mensageria, ranking | Consumidor de `ranking` e `apuracao_colab`. `app/api/views_mensageria.py:1637-1675` |
| API de mensageria, classificação financeira | Carga do classificador. `app/api/views_mensageria.py:292` |
| Painel de supervisão | `dashboard_supervisor`. `app/core/views.py:341,421` |
| Ficha 360 | `contexto_detalhe`. `app/colaboradores/services/detalhe.py:10,115-140` |
| Fio do colaborador | Produtor de histórico mensal. `app/inteligencia/resumo.py:36-38` |
| Inteligência, agregado, HE e PDF | Carga dos respectivos relatórios. `app/inteligencia/views.py:116-126,388-399,538` |
| Alertas e scores financeiros | Carga dos comandos existentes. `app/inteligencia/management/commands/gerar_alertas.py:132`, `app/inteligencia/management/commands/calcular_scores.py:88` |

A pendência deve ser carregada antes de agregar, contar ou ordenar por horas. Ocultar somente o número na última coluna deixaria os agregados e rankings usando a informação antiga. `app/folha/services/ranking_he.py:111-157`, `app/ponto/services/fechamento_lista.py:52-122`.

A exaustividade fora dos caminhos identificados pelo censo e pelos anexos permanece [nao verificado].

## 4. CONTRATO DE ENTRADA DE `conta_pendente`

| Elemento | Desenho proposto |
|---|---|
| Fonte | `EventoCelula.pedido_recalculo` e `recalculado_em`. `app/escala/models.py:2027-2028` |
| Unidade | Empresa, colaborador, mês e ano da competência atingida. `app/ponto/services/fechamento.py:2010,2398-2410` |
| Universo | Pessoas alcançadas por pedido financeiro sem baixa, inclusive sem mensal gravado. `app/ponto/portas/celula.py:1748-1768` |
| Exclusão | Eventos ordinários com `pedido_recalculo=None` e pedidos financeiros com `recalculado_em` preenchido. `app/chamados/reconciliador.py:1699-1701` |
| Pendente vivo | Pedido sem baixa financeira e com menos de cinco tentativas. `app/chamados/reconciliador.py:1542,1582` |
| Pendente morto | Pedido sem baixa financeira e com cinco ou mais tentativas. Continua pendente para apresentação e aprovação. `app/chamados/reconciliador.py:1585-1594` |
| Em execução | Continua pendente até o commit da lavra e da baixa. O modelo atual não possui estado individual de execução. `app/escala/models.py:2020-2028` |
| Outros efeitos pendentes | Pedido com baixa financeira e processamento geral incompleto fica fora da pendência financeira. `app/chamados/reconciliador.py:1700-1733` |

Interface proposta: receber em lote os pares de empresa, pessoa e competência e devolver um mapa com presença de pendência, quantidade viva e quantidade esgotada. A mesma resposta serve para aprovação, marca, alarme e medida da porta. A estrutura existente permite a distinção pelos campos citados. `app/escala/models.py:2020-2028`.

**Uma consulta por página ou ato.** Carregar todos os pedidos relevantes dos IDs do recorte, de uma vez. Resolver as competências legadas com os colaboradores e empresas já carregados. Os leitores recebem o mapa, inclusive os produtores que chamam outros produtores. `app/folha/export.py:927-939`, `app/ponto/services/fechamento.py:2010`.

Para os pedidos novos, guardar no JSON a identidade original da empresa, competência atingida, batida, dias julgados, autoria e motivo. `EventoCelula.data` conserva a data da célula representante. A caixa JSON existente comporta os campos adicionais. `app/escala/models.py:2020-2028`, `app/ponto/portas

[truncado em 20000 de 44702 caracteres]

## 26/12 14:18 · sessao 1c2da1ff3d62 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: completar o caso de origem e corrigir os registros x_7 e x_8 antes do construtor | onde: CLAUDE.md:46 [nao verificado]

## DIVERGENCIA

Nenhuma confirmada no aval literal. As duas respostas da Batida respeitam a autoridade do gravado, condicionam a construção à prova e preservam as proibições anteriores. A etapa 3 da Central continua sendo exclusivamente registro. (`CLAUDE.md:31-49`, `app/docs/LEIS.md:115`, `x_1_aval.txt:4-13`)

## OBSERVACAO

### 1. Conferência das cláusulas, inclusive Proibido e Pronto

| Trecho do aval | Conferência |
|---|---|
| Nada muda na ordem | Compatível com a ordem anteriormente aprovada nos anexos. O corte anterior da DIA já a retirava da frente. `app/docs/CORTES.md:2192` |
| Impacto 0 colabs e 0 min | Declara o efeito imediato do registro. O impacto da construção ainda exige medida pela função real. `CLAUDE.md:259-268` |
| Caso de origem escrito antes do construtor | Compatível. Falta materializar pessoa por id, dia, competência e resultado esperado pela regra. `CLAUDE.md:46-49` |
| Item (1), igualdade dos TXT e parada se divergirem | Compatível com o escopo literal e a preservação do resultado financeiro. `CLAUDE.md:31-32,42-49` |
| Item (2), gravado com marca | Cumpre a L-095. A apresentação provisória não autoriza uma segunda conta diária. `app/docs/LEIS.md:115` |
| Item (3), mesma função dos Supervisores | Compatível com juiz único e com a exceção expressa para a frase da gaveta. `CLAUDE.md:35-37`, `x_1_aval.txt:6,12` |
| Item (4), registro da etapa 3 | Compatível com o mapa. Permanecem a validação da etapa 2, CHEGOU-E-VIU no ar e a solução da batida sem localização. `app/docs/CORTES.md:2023-2027,2192` |
| Proibido | Preserva motor, competência guardada, versão do app, escritor único, permissões atuais e as fronteiras das obras. `CLAUDE.md:123-134,201-203`, `x_3_aval_batida.txt`, `x_4_aval_campo.txt` |
| Pronto | É o pronto do registro deste aval. Continuam exigíveis as provas de construção dos avais anteriores. `CLAUDE.md:31-32,169-180`, `x_1_aval.txt:13` |
| Conferência, PROCUREI, OMITI e ATALHO | A conferência é compatível com o rito. A busca declarada pelo autor está [nao verificado]. `CLAUDE.md:239-242` |

### 2. Cortes vivos encontrados por função e por obra

| Corte | O que permanece obrigatório |
|---|---|
| RESPOSTAS-COERENCIA-1.6 | O filtro `STATUS_NO_TXT` deve morar dentro de `classificar_export`. **O código atual ainda filtra em `montar_linhas_export`.** O aval novo não dispensa aquele corte. `app/docs/CORTES.md:709`, `app/folha/export.py:832-840` |
| HE-RETEM-SO-O-COLAB-1712-1445 | HE acima do limite e sem decisão continua sendo motivo de retenção individual. `app/docs/CORTES.md:857` |
| PORTA-MEDE-O-MES-QUE-FECHA-2212-0230 | Continua a medição diária da competência anterior até a entrega, com cartão × TXT por competência. `app/docs/CORTES.md:1125-1133` |
| POUSO-REGRAVA-2212-1900 | Continua o dever de regravar e medir as competências abertas cuja conta mudou por pouso. `app/docs/CORTES.md:1344-1351` |
| O-OUTBOX-CONTRATO-DE-ENTRADA | Emissão pela porta única e no mesmo atomic do fato. `app/docs/CORTES.md:680` |
| ESPELHO-TELA-LE-A-FOLHA | Tela e cartão compartilham a autoridade dos totais. `app/docs/CORTES.md:521` |
| O256-RAIO-X-DO-RETRATO | O Raio-X da Folha conserva a função de aceite das cobranças. `app/docs/CORTES.md:587` |
| GESTAO-POSTO-ABRE-A-GAVETA-2512-1750 | A gaveta do posto é compartilhada pelas duas páginas e pelas portas existentes. `app/docs/CORTES.md:1908-1916` |
| FOLHA-GESTAO-ETAPA-2-2612-0815 | O encaminhamento da pessoa retida à Resolver pertence à futura troca. `app/docs/CORTES.md:2193` |

O corte RESPOSTAS-COERENCIA-1.6 merece atenção especial no brief. Seguir com a prova dos cinco leitores não constitui dispensa para conservar o filtro de estado fora do juiz. (`CLAUDE.md:14-20`, `app/docs/CORTES.md:709`)

### 3. Dois TXT sob o mesmo carimbo da porta

**Sim, o código atual permite.** Uma tentativa concluída, verde e do mesmo dia libera sucessivos cliques. Gerar o TXT aprova os elegíveis e registra uma exportação, sem solicitar automaticamente outra medição. (`app/folha/porta_export.py:1377-1417,1458-1473`, `app/folha/views.py:238-244,298-299`)

O que pode disparar medida nova entre os dois:

- Clique com estado `SEM_MEDICAO` ou `FALHA`. (`app/folha/porta_export.py:1468-1473`)
- Virada do dia ou carimbo antigo que ainda contabilizava a HE como falha da empresa. (`app/folha/porta_export.py:1366-1417`)
- Execução do comando de medição pelo cron ou manualmente. (`app/config/crons.py:1933`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:21-26,244-268`)
- Regravação e medição exigidas por pouso que mudou conta. (`app/docs/CORTES.md:1346`)

A prova deve conferir a identidade da tentativa e do carimbo, além do conteúdo dos dois arquivos. (`app/folha/porta_export.py:1406-1417`)

### 4. Os cinco leitores e os cuidados na prova

| Leitor | Confirmação |
|---|---|
| `he_pendente_lavrado.ler` | Lê o retrato gravado da HE. `app/ponto/services/he_pendente_lavrado.py:313-320` |
| `_dias_sem_decisao` | Lê veredito e protestos da célula gravada. `app/folha/export.py:1428-1487` |
| `montar_linhas_export` | Filtra pelo estado do mensal. `app/folha/export.py:832-840` |
| `estado_da_porta` | Lê pedido e carimbo da medição. `app/folha/porta_export.py:1377-1417` |
| `fechamentos.exists()` | Exige algum mensal aberto ou aprovado. `app/folha/views.py:179-197` |

Três cuidados indispensáveis:

- A primeira geração registra um TXT vigente. A segunda passa a considerar suas matrículas no crivo de HE. A prova precisa distinguir esse efeito da chegada da conta. (`app/folha/models.py:204-219`, `app/folha/export.py:1121-1129`)
- O retrato da HE é atualizado também pela medição. Os dois TXT podem concordar lendo o mesmo retrato anterior. A pessoa com HE nova precisa ter seu resultado conferido também pela L-097. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61,267-268`, `app/docs/LEIS.md:117`)
- O cartório julga a célula no sinal da própria batida. O caso de mudança de veredito deve demonstrar essa mudança efetivamente. (`app/ponto/signals.py:97-114,167-171`)

**Empresa sem mensal:** a recusa atual está em `app/folha/views.py:196-197`:

> Nenhum fechamento calculado para %s em %02d/%d — recalcule a competencia.

A mesma recusa alcança uma empresa cujos mensais existentes estejam todos fora dos estados admitidos. A frase nova precisa distinguir a pendência financeira dessa outra situação. (`app/folha/views.py:179-197`)

### 5. Censo dos leitores do dia e dos totais

**Número gravado por dia**

| Lugar | Arquivo:linha |
|---|---|
| Espelho individual, colaborador e gestor | `app/ponto/views.py:163-166`, `app/templates/ponto/espelho.html:290-314` |
| Calendário individual | `app/colaboradores/services/calendario.py:871-906`, `app/templates/colaboradores/partials/_calendario_grade.html:165` |
| Calendário na gaveta | `app/colaboradores/services/drawer.py:141-142` |
| Relatório de furos com calendário | `app/templates/relatorios/furos.html:44` |
| Espelho PDF e cartão-ponto | `app/relatorios/pdf_espelho.py:615-618,693` |
| Rescisão, rubricas diárias | `app/templates/folha/_rescisao_posicao.html:53-54` |
| API do espelho, dias com e sem batidas | `app/api/views.py:1507-1524,1577-1592` |

**Totais do período ou competência**

| Lugar | Arquivo:linha |
|---|---|
| Espelho web, badges e rubricas mensais | `app/templates/ponto/espelho.html:40-88` |
| Espelho, total das linhas | `app/ponto/services/espelho.py:937-950` |
| Cartão e PDF, badges e total das linhas | `app/relatorios/pdf_espelho.py:448,615-618` |
| Fechamento mensal e paginação | `app/ponto/views.py:1106-1113,1166-1182`, `app/templates/ponto/_fech_linha.html:49-51` |
| Painel lateral do fechamento | `app/ponto/views.py:1016-1032`, `app/templates/ponto/partials/painel_fechamento.html:32-34` |
| Relatório Horas do mês e CSV | `app/relatorios/views.py:76-120`, `app/templates/relatorios/horas_mes.html:33,67-69` |
| Extrato parcial, individual e agregado | `app/relatorios/views.py:554-587`, `app/templates/relatorios/extrato_parcial.html:71-91` |
| Gestão de HE, tela e PDF | `app/ponto/services/gestao_he.py:278,321`, `app/templates/ponto/gestao_he.html:223`, `app/ponto/views.py:860` |
| Prévia de autorização de HE | `app/ponto/services/autorizacao_he_periodo.py:172-175` |
| Ranking HE e consulta individual | `app/folha/services/ranking_he.py:111-157,209-235`, `app/api/views_mensageria.py:1637-1675` |
| Ficha 360 | `app/colaboradores/services/detalhe.py:115`, `app/templates/colaboradores/detalhe.html:48-58` |
| Ficha do copiloto | `app/colaboradores/services/ficha.py:200-211` |
| Fio do colaborador, histórico mensal | `app/inteligencia/resumo.py:36-38`, `app/templates/chamados/fio_colaborador.html:42-52` |
| Inteligência, agregado, lista de HE e PDF | `app/inteligencia/views.py:116-126,388-399,538` |
| Rescisão, totais | `app/templates/folha/_rescisao_posicao.html:29-32` |
| API do espelho, resumo mensal | `app/api/views.py:1640-1668` |

Os totais hoje têm fontes diferentes conforme o recorte. `folha_manda` pode ler a lavratura diária ou o fechamento calculado em memória. Portanto, a presença de um pedido pendente precisa acompanhar os leitores antes de chegar ao desenho da marca. (`app/relatorios/cartao_pela_celula.py:54-65,330-381`, `app/ponto/services/fechamento.py:2277-2285`)

A Folha nova também deverá herdar a marca quando incorporar as horas gravadas previstas na parte A2. (`app/docs/CORTES.md:2193`)

### 6. App, PDF legal e documentos já emitidos

- **Página do app servida pelo sistema:** o painel do app 35 abre Espelho em `/ponto/espelho/`. Essa página usa o mesmo template do sistema, inclusive a casca do app. (`app/api/painel_do_app.py:41-46`, `app/templates/ponto/espelho.html:1`, `app/core/context_processors.py:210`)
- **API nativa:** o gravado prevalece inclusive quando vale zero. Sem lavratura, existe a leitura calculada e identificada como tal. (`app/ponto/services/espelho.py:122-138`, `app/api/views.py:1490-1507`)
- **Batida recente:** o servidor devolve imediatamente os dados da batida registrada e dispõe da leitura da última marcação. (`app/api/views_core.py:800-810`, `app/api/painel_do_app.py:64-72`)
- **Espelho legal:** não encontrei proibição escrita de acrescentar a marca de pendência ao PDF novo. Permanecem a exibição das marcações cruas, o limite até ontem, a recusa por disputa aberta e o procedimento de hash. (`app/docs/LEIS.md:76`, `app/relatorios/services.py:15-48`, `app/relatorios/pdf_espelho.py:812-851`)
- **PDF já emitido:** a marca deve integrar uma nova geração, preservando a autenticidade e o artefato anterior. (`app/relatorios/pdf_base.py:149-180`, `app/relatorios/models.py:12-58`)
- **TXT já gerado:** conteúdo e hash são imutáveis. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`)
- **Holerite publicado:** continua fora da mudança conforme o contrato. Seu universo e sua fonte são próprios. (`app/docs/LEIS.md:132`, `x_7_contrato_batida_depois.md:35`)

### 7. A função da frase dos Supervisores

O produtor do quadro já existe: `supervisores(linhas)` reúne donos dos postos, contas ligadas e respectivas cargas. (`app/core/views_supervisao_campo.py:38-53`)

A autoridade para determinar se uma conta é de gestão também existe: `contas_de_gestao()`. (`app/colaboradores/services/estrutura.py:310-316`)

A função compartilhada que explica **sem conta, conta desativada, sem perfil de gestão, conta presa ao login de colaborador ou pessoa inativa** ainda precisa nascer na obra de Gestão de campo. Hoje a linha dos Supervisores desenha diretamente a situação do colaborador. (`app/templates/core/partials/_supervisores_linha.html:2-10`)

A frase atual da gaveta é decidida no JavaScript. Quando o dono atual fica fora da lista devolvida pelo servidor, acrescenta-se literalmente **«não está ativo»**. (`app/templates/colaboradores/partials/_gaveta_posto_script.html:195-203`)

### 8. Afirmações sobre a Central

| Afirmação | Veredito |
|---|---|
| Existe quadro Equipe | Confirma. `app/templates/chamados/painel_gestao.html:130` |
| Hoje, 48h, 72h e 7 dias | Confirma, com último rótulo `7d`. `app/templates/chamados/painel_gestao.html:132-135` |
| Contador do sistema sozinho | Confirma. Hoje conta encerramentos sem `respondido_por`. `app/chamados/services/painel.py:276`, `app/templates/chamados/painel_gestao.html:136` |
| Raio-X da Folha usa `placar_aceite` | Confirma, quando o dono Colab está aceso. `app/folha/views_retrato.py:571-574` |
| Raio-X leva o filtro aceso | Confirma para verbo e empresa. Praça, busca e urgência ficam fora desse transporte atual. `app/templates/chamados/painel_gestao.html:665-667`, `app/chamados/views.py:1620-1628` |
| Raio-X está junto de Resumo e Colunas | Confirma. `app/templates/chamados/painel_gestao.html:218-254` |
| Histórico usa `atos_de_gestao.py` | Confirma. `app/core/views_painel_campo.py:56-63` |
| Histórico pede `gerir_usuarios` | Confirma na página, no dia a dia e no PDF. `app/core/views_painel_campo.py:84-86,142-152` |
| Resolver pede `ver_saude_sistema` | Confirma, cumulativamente com a condição de gestor. `app/chamados/views_resolver.py:28-31` |

A leitura do Histórico hoje é diária. Ela entrega instante, grupo, cor e frase, embora a trilha original carregue antes e depois. A etapa 3 terá de ampliar essa mesma leitura para cumprir integralmente o mapa. (`app/core/atos_de_gestao.py:519-535,599-644`)

### 9. Fidelidade de x_7 aos itens (1) e (2)

**Item (1):** foram preservados a igualdade linha a linha, os dois casos adicionais, o mesmo carimbo, a ausência de nova medida, a condição de parada e a prova própria da empresa sem mensal. (`x_1_aval.txt:4`, `x_7_contrato_batida_depois.md:59-66`)

Há uma afirmação acrescentada:

> A conta do mês não escreve os quatro primeiros.

Precisa ser qualificada. A conta cria mensal quando ele falta, e o estado desse mensal é justamente um dos cinco insumos identificados. O objeto calculado em memória também nasce aberto nesse caso. (`app/ponto/services/fechamento.py:1198-1218`)

**Item (2):** preservou gravado, marca diária, marca no total, PDF, cartão e limite das páginas servidas pelo sistema. (`x_7_contrato_batida_depois.md:30-35`)

Dois ajustes de redação:

- O dia sem gravado deve conservar a identificação **sem apuração ainda**, conforme a S3, no caminho autorizado. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:11-13`)
- A frase inicial «Nada no botão nem no app» precisa refletir a exceção expressa para a página servida pelo sistema. (`x_7_contrato_batida_depois.md:6,33`)

A prova adicional de desaparecimento da marca quando a conta chega é consequência do item (2). (`x_1_aval.txt:5`, `x_7_contrato_batida_depois.md:76`)

### 10. Fidelidade de x_8 ao item (4)

A linha preserva a abertura da Resolver pela Central, os filtros, a volta, a condição do número, o acesso pela pessoa retida na Folha e a preservação do Raio-X da Folha. (`x_1_aval.txt:8-10`, `x_8_linha_do_backlog.md:1`)

Faltaram estes trechos do quadro Equipe:

| Trecho do aval | Situação em x_8 |
|---|---|
| «sem nascer um segundo Equipe em Atalhos» | Ausente. |
| «os ultimos 7 dias ao lado do dia» | Os sete dias estão presentes. Falta manter expressamente o dia ao lado. |
| «nas cores de hoje» | Ausente. |
| «o placar do Raio-X morre com ele» | Implícito na substituição do placar. Convém registrar literalmente. |
| «hoje o Historico pede gerir_usuarios e a Resolver pede ver_saude_sistema» | Ausente. Ficou somente a decisão futura das permissões. |

Referência dos cinco trechos: `x_1_aval.txt:11` e `x_8_linha_do_backlog.md:1`.

## NAO VERIFICADO

- Pessoa por id, dia, competência e resultado concreto da rajada de origem das 07:00. [nao verificado]
- Igualdade efetiva dos TXT, impacto financeiro após o dreno, tempos da sombra e atraso da fila. [nao verificado]
- Comportamento visual do aplicativo instalado e disponibilidade efetiva da versão 35. [nao verificado]
- Registro dos avais posteriores às 08:15 de 26/12, das duas paradas respondidas e da nova linha do BACKLOG na árvore viva. [nao verificado]
- Entrega efetiva do TXT da competência 12 e estado operacional das obras precedentes. [nao verificado]
- Exaustividade dos leitores fora dos caminhos de código identificados nesta conferência. [nao verificado]

O aval pode seguir para registro. A abertura do construtor continua condicionada ao caso de origem completo, ao dossiê e à conferência das dependências. (`CLAUDE.md:46-49,273-283`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`)

## 26/12 14:11 · sessao 2fbe8239d5b4 · PILHA-DA-BATIDA-RECALCULO-INLINE · sonda · origem=Code

RESUMO: verde | proximo: validar contrato da batida assincrona | onde: col707, 24/12 [nao verificado]

**CASO-DE-ORIGEM: col707, 24/12/2026, 07:00:07, 01/2027 -> a tela responde sem esperar a conta do mes; a conta chega pela fila com o mesmo numero de hoje; o TXT gerado nesse meio tempo ja traz a pessoa com o numero certo.** [nao verificado]

**Escolha:** col707 é a primeira entrada da rajada, com mensal aberto e somente o dia 24/12 lavrado pelo motor e pelo oráculo. A classificação como batida normal é [nao verificado]. (`sonda/anexos:8`)

**Reservas:**

- col953 — 24/12, 07:00:11, comp 01/2027. (`sonda/anexos:11`)
- col974 — 24/12, 07:00:20, comp 01/2027. (`sonda/anexos:16`)

Ambas atendem aos mesmos critérios observáveis.

**Rajada:** 27 batidas, 27 pessoas distintas. Coincide com as 27 informadas na medida de 26/12. (`sonda/anexos:3`) A medida independente é [nao verificado].

Referências numeradas a partir da linha `sonda_leitura` do dado raspado.

## 26/12 14:07 · sessao 139cf1d6e100 · TXT-RESCISAO-DOMINIO · sonda · origem=Code

RESUMO: verde | proximo: seguir análise da rescisão | onde: app/colaboradores/views.py:1642

1. **Trocas de empresa**, segundo a sonda:
   - Maio/2026: 1 troca.
   - Junho/2026: 2 trocas.
   - Total: 3 trocas, 2 pessoas distintas.
   - Desligados após a troca: 0.
   - Desligados na mesma competência: 0.

   A transferência registra a mudança de CNPJ em `app/colaboradores/views.py:1642-1652`. A edição direta do cadastro altera a empresa sem gravar esse histórico (`app/colaboradores/views.py:1555` e `:1584`). Quantas trocas ocorreram por essa via e quantas pessoas distintas trocaram em cada mês: [nao verificado].

2. **Não.** As sete empresas apresentam a mesma janela, de 21/12/2026 a 20/01/2027, segundo a sonda. O corte é configurável por empresa (`app/colaboradores/models.py:46`).

3. **Não.** A sonda retornou `marcas de paga fora []`. O registro é definido por empresa, mês e ano (`app/folha/models.py:77-81`).

Implementação da sonda `s.py`: [nao verificado].

## 26/12 14:05 · sessao 8085c6b2dc39 · GESTAO-DE-CAMPO-PAGINA-UNICA · censo · origem=Code

RESUMO: achado | perguntas de lei 1 | proximo: decidir D1, conferir contas livres e aguardar a LISTA | onde: app/templates/colaboradores/partials/_gaveta_posto_script.html:192-204

# 1. Mapa dos seis itens

## Item 1 — Uma página

| Já existe | Falta | Menor caminho |
|---|---|---|
| Página comum às três abas, barra de gestão e casca escolhida por `base_tpl`. | Abertura simultânea dos quadros, navegação interna e Histórico na gaveta. | Transformar `pagina` numa abertura dos quadros com interpretação compatível dos endereços antigos. `app/core/views_painel_campo.py:84-114` |
| Classes `hx-view-lg` e `hx-view-full`. | Usar a largura cheia. | Aproveitar a alteração da LISTA ou realizá-la nesta obra se aquela encerrar sem pouso. `app/static/css/hasner-ponto.css:291-293`, `app/docs/CORTES.md:2122` |
| Barra com duas pílulas e três atalhos. | Pílulas agindo na página e somente Histórico em Atalhos. | Adaptar `_quadros` e conservar o componente da barra. `app/core/views_painel_campo.py:34-45`, `app/templates/core/painel_campo.html:9` |

## Item 2 — Quadro Postos

| Já existe | Falta | Menor caminho |
|---|---|---|
| Todos os postos ativos, praça, dono e número de pessoas. | Empresa em todos os postos, equipe e turno. | Alimentar os quadros com `_com_equipe` e `gaveta_posto.equipes`. `app/core/views_supervisao_campo.py:25-35`, `app/core/views_painel_campo.py:66-74` |
| Praça recolhida, marcas individuais e coletivas, arrastar e botões. | Total de pessoas por praça, pílula Com gente e busca nos dois lados. | Ampliar os dados do molde e a partição existente em `desenhar`, `preencher` e `praca`. `app/templates/core/partials/_supervisores_script.html:17-54`, `:72-139` |
| Busca dos quadros sem acento por posto e praça. Busca da tabela por posto, supervisor e colaborador. | Reunir as duas capacidades sem misturar nomes de colaboradores diferentes. | Reutilizar os nomes carregados em lote e a normalização existente. `app/core/views_painel_campo.py:66-79`, `app/templates/core/partials/_supervisores_script.html:13`, `:38-39`, `app/core/tests/test_painel_campo_postos.py:70-72` |
| Evento de atualização após fechar a gaveta do posto. | Atualizar todos os números novos pela mesma releitura. | Conservar `postos:mudaram` e `reler`. `app/templates/core/partials/_supervisores_script.html:213-224`, `:367-369` |

## Item 3 — Só recebe posto quem tem conta válida

| Já existe | Falta | Menor caminho |
|---|---|---|
| `contas_de_gestao`, `contas_livres` e busca de colaboradores ativos. | + Supervisor, com conta escolhida antes da pessoa e gravação imediata da ligação. | Aproveitar a busca e a rota ligar existentes. `app/colaboradores/services/estrutura.py:310-348`, `app/core/views_supervisao_campo.py:72-104`, `:163-171` |
| Supervisor aparece quando possui posto ou ligação viva. | Motivo vermelho da conta inválida e condição de receber postos. | Enriquecer a leitura de `supervisores` mantendo a autoridade de `contas_de_gestao`. `app/core/views_supervisao_campo.py:38-53` |
| Escritores transacionais, conferência do dono visto e trilha. | Conferência da conta sob trava compartilhada na atribuição, retirada de conta e Desfazer. | Completar `estrutura.py` e a composição transacional da view. `app/colaboradores/services/estrutura.py:185-247`, `:325-374`, `app/core/views_supervisao_campo.py:201-210` |

## Item 4 — Excluir na linha

Já existe a confirmação da casa e a operação que transfere postos e desliga a conta numa transação. Falta o botão na linha, com destino vazio obrigatório, e retirar o Desfazer deste ato. O quadro inferior continua usando o destino escolhido. `app/templates/core/partials/_supervisores_script.html:246-259`, `app/core/views_supervisao_campo.py:174-210`.

## Item 5 — Conta

Hoje o `change` do seletor grava imediatamente. A escolha com as setas do teclado pode, portanto, produzir o POST. O menor caminho é o seletor com confirmação explícita da escolha, aproveitando a rota e os campos atuais. A frase sobre perfil e ligação cabe junto da coluna existente. `app/templates/core/partials/_supervisores_linha.html:7-11`, `app/templates/core/partials/_supervisores_script.html:290-295`.

## Item 6 — Histórico

`_historico`, `_dia_de`, a rota de detalhe, o PDF e a gaveta genérica já existem. Falta devolver a lista como parcial pela rota existente, conservar dia e busca na navegação interna e distinguir a origem do detalhe. `app/core/views_painel_campo.py:56-63`, `:116-170`, `app/templates/core/_drawer_generico.html:12-39`.

O seletor de dia do detalhe atualmente reabre a própria gaveta levando somente `dia`. Deve preservar também o contexto de retorno quando a abertura veio do Histórico. `app/templates/core/partials/_painel_campo_dia.html:5-9`.

# 2. Leitores e escritores

## PostoSupervisor

| Leitor ou escritor | Função |
|---|---|
| `app/colaboradores/services/estrutura.py:146-161` | `donos_dos_postos`, autoridade do dono visível. |
| `app/core/views_supervisao_campo.py:25-53` | Postos, cargas e supervisores da página. |
| `app/core/views_supervisao_campo.py:89-104` | Lista da gaveta e busca de pessoas, indiretamente. |
| `app/core/views_supervisao_campo.py:184-185` | Conferência de postos remanescentes no Excluir. |
| `app/colaboradores/views.py:718-722` | Dono exibido na gaveta do posto. |
| `app/escala/services/furos_diarios.py:140-144` | Ranking de furos por supervisor. |
| `app/colaboradores/mixins.py:221-225` | Leitura direta dos vínculos ativos para escopo de postos do perfil supervisor de posto. |
| `app/colaboradores/services/estrutura.py:214-225`, `:250-289` | Leitura durante a escrita, normalização dos vínculos e releitura final. |
| `app/core/atos_de_gestao.py:365-368`, `:422-425` | Interpretação da trilha para o Histórico. |
| `app/colaboradores/services/estrutura.py:281-284` | Escritor efetivo, `bulk_update` e `bulk_create`. |

A porta registrada é exclusivamente `estrutura.py`. Há ainda a cascata prevista nas FKs de `PostoSupervisor` caso se exclua fisicamente o posto ou colaborador. Chamador de produção dessa exclusão, no escopo desta obra, [nao verificado]. `app/core/portas.py:462`, `app/colaboradores/models.py:646-667`.

A LISTA também tem previsto o consumo de `donos_dos_postos` para a coluna Supervisor. A semântica desse leitor deve ser preservada para mostrar os donos antigos, inclusive os que perderam a conta. `app/docs/CORTES.md:2125`.

## LigacaoConta

| Leitor ou escritor | Função |
|---|---|
| `app/colaboradores/services/estrutura.py:319-322` | `ligacoes_vivas`, ligação sem `fim`. |
| `app/core/views_supervisao_campo.py:48-51` | Conta atual de cada supervisor. |
| `app/core/views_supervisao_campo.py:72-77` | Excluir as contas ocupadas das contas livres. |
| `app/core/views_supervisao_campo.py:189-190` | Conferência da conta ausente no Excluir. |
| `app/colaboradores/services/estrutura.py:351-362` | Conferência de unicidade do par. |
| `app/colaboradores/services/estrutura.py:367-374` | Leitura travada para desligamento. |
| `app/core/atos_de_gestao.py:590-596` | Contas que são ou já foram de gestão. |
| `app/core/atos_de_gestao.py:599-637` | Ligações vigentes durante o dia, para atribuir atos às pessoas. |
| `app/core/atos_de_gestao.py:641-653` | Última atividade dentro dos períodos ligados. |
| `app/core/atos_de_gestao.py:367-368`, `:425` | Interpretação dos atos de ligar e desligar. |
| `app/colaboradores/services/estrutura.py:325-348` | Criação da ligação. |
| `app/colaboradores/services/estrutura.py:364-374` | Encerramento da ligação mediante gravação do `fim`. |

As ligações históricas precisam continuar disponíveis ao Histórico, inclusive após desativação da conta. O modelo protege suas FKs e estabelece uma ligação viva por conta e por colaborador. `app/colaboradores/models.py:670-690`.

## Chamadores das funções a mudar

| Função | Chamadores de produção |
|---|---|
| `por_postos_supervisor` | `_por` e `_excluir`, este último quando há destino. `app/core/views_supervisao_campo.py:140-145`, `:180-182` |
| `tirar_posto_supervisor` | `_tirar` e `_excluir` sem destino. `app/core/views_supervisao_campo.py:147-151`, `:180-182` |
| `desfazer_supervisao` | `_desfazer`. `app/core/views_supervisao_campo.py:153-155` |
| `_executar_supervisao` | As três portas anteriores. `app/colaboradores/services/estrutura.py:164-182` |
| `ligar_conta` | `_ligar`. `app/core/views_supervisao_campo.py:163-171` |
| `desligar_conta` | `_desligar_a_vista`, chamada por `_ligar` e `_excluir`. `app/core/views_supervisao_campo.py:158-191` |
| `supervisores` | Página, lista da gaveta e busca de colaboradores. `app/core/views_painel_campo.py:93`, `app/core/views_supervisao_campo.py:89-104` |
| `postos_e_donos` | Os mesmos três leitores. `app/core/views_painel_campo.py:92`, `app/core/views_supervisao_campo.py:89-104` |
| `contas_livres` | A página. `app/core/views_painel_campo.py:98-100` |
| `quem_pode_ser` | A página e a rota de busca. `app/core/views_painel_campo.py:100`, `app/core/views_supervisao_campo.py:98-104` |
| `contas_de_gestao` | `contas_livres` e `ligar_conta`. `app/core/views_supervisao_campo.py:74-77`, `app/colaboradores/services/estrutura.py:334-335` |
| `gaveta_posto.equipes` | `_com_equipe` e `equipe_com_escala`. `app/core/views_painel_campo.py:66-74`, `app/colaboradores/services/gaveta_posto.py:39-48` |

As rotas de atribuição, retirada e Desfazer também são consumidas diretamente pelo script da gaveta do posto. A recusa tem de funcionar pelos dois pontos de entrada. `app/templates/colaboradores/partials/painel_posto.html:10-12`, `app/templates/core/partials/_supervisores_quadros.html:21-24`.

## Escritores que podem invalidar uma conta

Estes continuam podendo alterar a elegibilidade, produzindo o aviso vermelho previsto pelo aval.

| Estado | Escritor identificado |
|---|---|
| Ativação da conta | `alternar_ativo_de_sistema`. `app/core/credenciais.py:196-204` |
| Perfil e `is_staff` | `alterar_perfil`. `app/core/credenciais.py:126-145`, `app/colaboradores/views.py:1727-1737` |
| `is_superuser` | `alternar_super_admin`. `app/core/views_usuarios.py:70-88` |
| Grupos | `vincular_setor_usuario`. `app/core/views_usuarios.py:191-212` |
| Perfil inicial de nova conta de gestão | `_criar_usuario_sistema`. `app/core/views_usuarios.py:262-304` |
| Associação posterior de uma conta existente como login de colaborador | Censo completo desse escritor [nao verificado]. A condição lida é `colaborador__isnull=True`. `app/colaboradores/services/estrutura.py:310-316` |

# 3. Contratos de entrada dos números

| Número | Fonte | Unidade, universo e exclusões |
|---|---|---|
| Postos | `postos_e_donos` | Um por PK de posto ativo, incluindo posto vazio e sem supervisor. Exclui posto inativo. `app/core/views_supervisao_campo.py:25-35` |
| Pessoas | Anotação `Count` dos colaboradores do posto | Pessoa com cadastro ativo, pelo posto cadastral. Exclui afastados, férias, desligados e pessoas sem aquele posto cadastral. `app/core/views_supervisao_campo.py:26-27` |
| Equipe | `gaveta_posto.equipes` | Quantidade das pessoas ativas do posto cadastral. Mesmo universo de Pessoas. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/core/views_painel_campo.py:66-74` |
| Em turno agora | `turnos_abertos_de` | Pessoa da equipe cujo turno retornado é diferente de `None`, numa leitura temporal. Usa o juiz de turno existente. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/ponto/turnos.py:2359-2405` |
| Supervisores | `supervisores` | Pessoa distinta com ao menos um posto visível ou uma ligação viva. Inclui quem perdeu a validade da conta e quem possui conta sem posto. `app/core/views_supervisao_campo.py:38-53` |
| Sem supervisor | `donos_dos_postos` e página | Posto ativo sem dono reconhecido pelo leitor. Exclui da escolha do dono os colaboradores desligados. `app/colaboradores/services/estrutura.py:146-161`, `app/core/views_painel_campo.py:112-113` |
| Postos de um supervisor | `supervisores` | Quantidade de postos ativos cujo dono visível é aquela pessoa. `app/core/views_supervisao_campo.py:41-47` |
| Pessoas de um supervisor | `supervisores` | Soma da equipe dos postos visíveis desse dono. `app/core/views_supervisao_campo.py:41-47` |
| Com gente | Contrato novo apoiado na equipe existente | Postos com equipe maior que zero, independentemente de haver turno aberto. Pílula desligada na abertura. `app/core/views_painel_campo.py:66-74`; comportamento novo [nao verificado]. |
| Totais da praça | `praca` recebe a lista já repartida | Hoje conta postos. Deve também somar as pessoas dos postos daquele recorte. `app/templates/core/partials/_supervisores_script.html:72-107` |
| Atos do dia | `atos.dia_a_dia` e `_historico` | Número de atos reconhecidos da pessoa ou conta, dentro dos períodos de ligação. `app/core/atos_de_gestao.py:599-637`, `app/core/views_painel_campo.py:56-63` |
| Última atividade | `atos.ultima_atividade` | Último ato nos intervalos em que a conta esteve ligada à pessoa. `app/core/atos_de_gestao.py:641-653` |

### Onde os números podem discordar

- Atualmente a busca reduz os postos renderizados, mas os contadores dos lados usam as listas completas. Também ficam fora desse filtro os postos do supervisor escolhido. `app/templates/core/partials/_supervisores_script.html:38-51`.
- A barra conta todos os postos ativos sem dono, enquanto a lista pode estar recortada por busca, praça ou Com gente. Ao clicar na pílula da barra, o recorte precisa corresponder ao número prometido. `app/core/views_painel_campo.py:108-113`, `app/docs/LEIS-UI.md:12-21`.
- Hoje a soma de Sem supervisor, Com outro e postos do escolhido corresponde ao universo total. Exibir achados nos dois lados exige especial cuidado para que um posto do escolhido não seja contado ou marcado duas vezes. `app/templates/core/partials/_supervisores_script.html:17-25`, `:38-51`.
- Equipe e Pessoas usam o mesmo conceito, atualmente por consultas diferentes. Uma alteração concorrente de cadastro entre as consultas pode produzir fotografias diferentes. Derivá-los da mesma carga em lote na página única resolve essa diferença de fonte. `app/core/views_supervisao_campo.py:26-27`, `app/colaboradores/services/gaveta_posto.py:28-36`.
- A situação da conta não determina se o posto tem dono. Um supervisor com conta inválida continua contando como dono. `app/colaboradores/services/estrutura.py:146-161`.
- O escopo de acesso do perfil supervisor de posto consulta os vínculos ativos diretamente. Em dados antigos com dois vínculos ativos, pode divergir do dono único mostrado na página. `app/colaboradores/mixins.py:221-225`, `app/colaboradores/services/estrutura.py:146-161`.
- Uma pessoa pode ter posto cadastral diferente do posto da escala. A equipe permanece cadastral, e o turno é o reconhecido pelo juiz de turno. `app/colaboradores/services/gaveta_posto.py:28-48`.

### Dado de produção disponível

| Medição | Resultado |
|---|---:|
| Postos ativos registrados na entrega anterior | 216 — `app/docs/BACKLOG.md:3057` |
| Sem supervisor naquela entrega | 211 — `app/docs/BACKLOG.md:3057` |
| Com supervisor naquela entrega, por diferença | 5 — `app/docs/BACKLOG.md:3057` |
| Pessoas na medição anterior da gaveta | 553 — `app/docs/BACKLOG.md:3043` |
| Supervisores com posto sem conta | [nao verificado] |
| Contas livres por perfil | [nao verificado] |
| Postos com gente e pessoas em turno agora | [nao verificado] |
| Impacto atual em colaboradores e minutos | [nao verificado] |

A quantidade de contas livres deve sair da função real, excluindo ligações vivas. O anexo não contém o resultado dessa sonda. `app/core/views_supervisao_campo.py:72-77`.

# 4. A recusa do item 3

## Quatro causas

O juiz atual considera conta de gestão aquela que está ativa, satisfaz `is_admin_user` e não é login de colaborador. `app/colaboradores/services/estrutura.py:310-316`.

| Cadastro encontrado | Estado da linha e resposta esperada |
|---|---|
| Nenhuma ligação viva | Vermelho, Sem conta, seletor Escolha a conta. Recusar novos postos. `app/colaboradores/services/estrutura.py:319-322`; recusa nova [nao verificado]. |
| Ligação viva com conta desativada | Vermelho, Conta desativada. Permitir corrigir pela troca ou Excluir. `app/colaboradores/services/estrutura.py:310-316`; comportamento novo [nao verificado]. |
| Conta sem condição de gestão | Vermelho, Sem perfil de gestão. Recusar em conferência pelo juiz existente. `app/api/login_helpers.py:88-99`; comportamento novo [nao verificado]. |
| Conta vinculada ao login de colaborador | Vermelho, Conta usada como login de colaborador. Recusar recebimento. `app/colaboradores/services/estrutura.py:310-316`; comportamento novo [nao verificado]. |

A conferência deve usar a mesma autoridade na página, na lista da gaveta, no destino de Excluir e dentro do escritor. O texto do motivo deve sair dessa leitura comum. `app/docs/LEIS-UI.md:23-25`, `:77-80`.

A condição de gestão aceita `is_staff`, `is_superuser` ou os grupos reconhecidos em `is_admin_user`. O colaborador ainda precisa estar ativo para nova atribuição. `app/api/login_helpers.py:88-99`, `app/colaboradores/services/estrutura.py:218-220`.

## Ordem de trava

A proposta mínima a ser provada pelo construtor é:

1. Em atos sobre postos, travar todos os postos pedidos, em ordem crescente de PK e com o `no_key` atual. `app/colaboradores/services/estrutura.py:207-225`.
2. Ainda na mesma transação, travar as ligações necessárias em ordem determinística, exclusivamente suas linhas. No Excluir com transferência, incluir a ligação do excluído e a do destinatário antes de mover, evitando que dois Excluir cruzados adquiram essas travas em ordem inversa. `app/colaboradores/services/estrutura.py:367-374`, `app/core/views_supervisao_campo.py:174-191`; ordem nova [nao verificado].
3. Sob as travas, reler a ligação viva, o juiz da conta, os donos e a trilha pertinente. Se uma troca encerrou a ligação encontrada durante a espera, a conta nova precisa ser efetivamente relida e protegida ou a operação deve recusar para releitura. `app/colaboradores/services/estrutura.py:214-247`, `:325-374`; comportamento novo [nao verificado].
4. No desligamento definitivo da conta, travar a ligação antes de consultar os postos remanescentes. Fazer essa consulta sem adquirir posteriormente trava de posto. `app/colaboradores/services/estrutura.py:364-374`; guarda nova [nao verificado].
5. Manter a troca em uma transação externa, incluindo fechamento da antiga, criação da nova e trilha. `app/core/views_supervisao_campo.py:163-171`, `:201-210`.
6. Releitura final, gravação e trilha conservam a atomicidade existente. `app/colaboradores/services/estrutura.py:225-230`, `:281-303`.

A recusa precisa estar no escritor `desligar_conta`, com tratamento explícito da substituição atômica. Deixá-la somente na view conservaria uma chamada da porta capaz de desligar a conta sem conferir postos. `app/colaboradores/services/estrutura.py:364-374`, `app/core/portas.py:463`.

A ordem também precisa conservar o teste de ausência de impasse com feriado e a releitura contra desligamento do próprio colaborador. `app/colaboradores/tests/test_porta_posto_supervisor.py:355-389`, `:451-582`.

## Dois cliques juntos

Respostas exigidas na nova implementação, ainda sem prova de execução.

| Concorrência | Primeiro ato vence | Segundo ato |
|---|---|---|
| Dar posto × desligar conta | Dar posto grava | Desligamento recusa com orientação para trocar conta ou Excluir. |
| Desligar conta × dar posto | Desliga, quando ainda sem postos | A atribuição recusa por falta de ligação válida. |
| Trocar conta × dar posto | Troca válida termina | Atribuição lê e protege a ligação que passou a valer. | [nao verificado]
| Dar posto × trocar conta | Posto é atribuído | Troca válida continua permitida atomicamente. |
| Trocar conta com erro × dar posto | Troca sofre rollback | Atribuição pode prosseguir com a conta antiga válida. |

Fundamento atual das transações e ponto da extensão dos cinco casos: `app/colaboradores/services/estrutura.py:185-230`, `:325-374`, `app/core/views_supervisao_campo.py:163-1

[truncado em 20000 de 54141 caracteres]

## 26/12 14:05 · sessao eea16e0d0aae · TXT-RESCISAO-DOMINIO · censo · origem=Code

RESUMO: achado | perguntas de lei 4 | proximo: responder as perguntas da secao 10 e aguardar a parte A | onde: app/folha/services/competencia_paga.py:46

## 1. Mapa do contrato

| Seção | O que existe | O que falta |
|---|---|---|
| O que nasce | Gaveta individual, lista paginada, busca e histórico de PDFs. | Emissão de TXT individual e seleção de várias pessoas. `app/folha/urls.py:11-17` |
| Quem entra | Cadastro com data de demissão, código Domínio e juiz de desligamento efetivado. | Data de início do TXT por empresa, verificação da lavratura e apresentação dos motivos de recusa. `app/colaboradores/models.py:40-46`, `app/colaboradores/models.py:311-325`, `app/colaboradores/services/desligamento.py:27-54` |
| Quem saiu no mensal | Registro do arquivo, conteúdo, hash e classificação dos colaboradores. | Relação histórica entre arquivo e cadastro de cada pessoa participante. `app/folha/models.py:105-139`, `app/folha/export.py:830-859` |
| Trava por pessoa | K6 e K10 respondem por empresa e competência. | Consulta à participação individual em mensais de todas as empresas do tenant, com tratamento do passado desconhecido. `app/folha/export.py:670-709`, `app/folha/services/competencia_paga.py:30-63` |
| Competência anterior | O mensal exclui quem foi desligado até o fim da janela. Desligamento posterior ao fim permite participação no mensal anterior. | Aplicar a guarda individual e a data de início também nessa competência. `app/folha/export.py:54-60` |
| Fonte dos números | Leitura diária lavrada e leitura por janela livre existem. | Entregar essa fonte ao montador do TXT e comprovar cobertura do intervalo. `app/ponto/services/dia_pago.py:621-640`, `app/ponto/services/dia_pago.py:836-914` |
| HE sem decisão | Retrato de HE pendente, decisões vigentes e endereços da Gestão de HE. | Informativo na rescisão, fotografia dos minutos excluídos e indicação de correção necessária. `app/ponto/services/gestao_he.py:69-107`, `app/folha/portas_retencao.py:94-107` |
| Gerar novamente | Mensal registra cada geração. PDFs permitem recuperar o arquivo armazenado. | Repetição idempotente e cadeia de substituição por desligamento individual. `app/folha/models.py:204-219`, `app/folha/views_rescisao.py:105-111` |
| Guarda | `ExportacaoDominio` e `RegistroPDFAuditavel`. | As três tabelas estipuladas pelo contrato. `app/folha/models.py:105-139`, `app/folha/services/rescisao.py:54-60` |
| Permissão | `ver_folha`, `editar_folha` e universo de colaboradores visíveis. | Conferência de edição e visibilidade de cada integrante da emissão ou correção. `app/folha/views.py:128-132`, `app/folha/views_rescisao.py:50-58`, `app/colaboradores/mixins.py:238-264` |
| Emendas | Regra do mensal e exclusão da rescisão já escritas. | Remissões autorizadas e porta própria da rescisão. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/BACKLOG.md:1555`, `app/folha/export.py:54-60` |
| Vez e provas | Parte A aprovada no corte da etapa 2. | Construção posterior em duas fatias, conforme o contrato fornecido. `app/docs/CORTES.md:2193`, `x_1_contrato.md:93-94` |

**Diferença importante:** a gaveta atual limita os dias ao último dia encerrado. Além disso, quando o recorte coincide exatamente com uma competência, `folha_manda` ainda pode consultar `fechamento_lido`. O TXT de rescisão precisa ler diretamente as parcelas diárias lavradas, inclusive nesse caso. `app/relatorios/cartao_pela_celula.py:27-40`, `app/relatorios/cartao_pela_celula.py:330-379`

## 2. Censo dos leitores e escritores

### 2.1 ExportacaoDominio

**Escritores identificados**

| Operação | Autoridade | Chamador |
|---|---|---|
| Registrar mensal | `app/folha/models.py:204-219` | Tela em `app/folha/views.py:299-302` |
| Registrar mensal regenerado | Mesmo escritor | `app/folha/management/commands/regerar_txt_dominio.py:123-125` |
| Invalidar | `app/folha/models.py:174-201` | `app/folha/management/commands/regerar_txt_dominio.py:126-128` |

**Leitores identificados**

| Uso | Arquivo:linha |
|---|---|
| Vigência e acervo histórico | `app/folha/models.py:149-172`, `app/folha/models.py:222-263` |
| K6 e K10 | `app/folha/export.py:694-709`, `app/folha/services/competencia_paga.py:46-63` |
| Tela inicial, download e PDF | `app/folha/views.py:482-489`, `app/folha/views.py:569-580`, `app/folha/views.py:864-869` |
| Histórico da Gestão | `app/folha/services/exportacoes.py:3-24`, `app/folha/views_gestao.py:75-78` |
| Tradução do TXT e retidos | `app/folha/pdf_export.py:55-71`, `app/folha/retidos_pdf.py:4` |
| Consulta e comparação histórica | `app/folha/haiku_export.py:65-67`, `app/folha/haiku_export.py:98-100`, `app/folha/haiku_export.py:156-157` |
| Vigia do TXT | `app/folha/services/vigia_txt.py:201` |
| Tarefa do dia | `app/chamados/services/tarefa_do_dia.py:625-635` |
| Geração de células e medição de passivo | `app/ponto/management/commands/gerar_celulas.py:160-182`, `app/chamados/management/commands/medir_passivo_slot_celula.py:123-130` |
| Regeneração | `app/folha/management/commands/regerar_txt_dominio.py:75-86` |

A porta de HE também acessa a tabela de exportações para adquirir trava `SHARE`, inclusive quando ainda inexiste registro mensal. `app/ponto/portas/he.py:386-398`

### 2.2 Marca de competência paga fora

- Modelo com chave empresa, mês e ano e unicidade parcial da marca ativa. `app/folha/models.py:77-99`
- Escritores exclusivos `marcar` e `desfazer`, com motivo, autoria e trilha. `app/folha/services/competencia_paga.py:93-133`
- Interface administrativa chama esses escritores. Exclusão pela interface é vedada. `app/folha/admin.py:36-55`
- Leitor de negócio atual é K10. A própria tela administrativa consulta as marcas para apresentá-las. `app/folha/services/competencia_paga.py:46-63`, `app/folha/admin.py:13-21`

### 2.3 K6

A autoridade é `competencia_entregue`. Ele responde pela tripla empresa, mês e ano e descarta a entrega invalidada sem substituto. `app/core/juizes.py:345-353`, `app/folha/export.py:670-709`

Censo das chamadas diretas e das principais composições encontradas em código operacional:

| Área | Leitores |
|---|---|
| Folha | `app/folha/views.py:384`, `app/folha/export.py:732,769,1121`, `app/folha/services/competencia_paga.py:58`, `app/folha/services/ranking_he.py:89` |
| Fechamento e HE | `app/ponto/services/fechamento.py:1664,1770,2349,2446`, `app/ponto/services/gestao_he.py:479`, `app/ponto/services/he_pendente_lavrado.py:344`, `app/ponto/portas/he.py:397` |
| Atos de ponto | `app/ponto/services/veredito_celula.py:292,586,661`, `app/ponto/services/justificativa.py:341`, `app/ponto/services/flip_batida.py:103`, `app/ponto/services/declarar_dia.py:116`, `app/ponto/services/par_relampago_na_lista.py:202,206`, `app/ponto/services/cartorio.py:1322,1431`, `app/ponto/services/esmeril_espelho.py:50`, `app/ponto/services/ponta_pequena.py:58` |
| Escala | `app/escala/folgas.py:304,460,863,957,1044`, `app/escala/services/cadastro_realidade.py:666`, `app/escala/services/previsto_cego.py:143` |
| Chamados | `app/chamados/services/vigia_fio.py:833,858,860`, `app/chamados/services/materializacao.py:885,1746`, `app/chamados/services/passivo_validado.py:144,443`, `app/chamados/services/tarefa_do_dia.py:635`, `app/chamados/services/foto_e4b.py:249,256`, `app/chamados/services/fio.py:1152,1749`, `app/chamados/services/fabrica_da_celula.py:233`, `app/chamados/services/disputa_emissao.py:1231,2150`, `app/chamados/models.py:416`, `app/chamados/reconciliador.py:943` |
| Comandos e medições | `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:93`, `app/ponto/management/commands/gerar_celulas.py:182,207,213`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:45`, `app/ponto/management/commands/lavrar_status_competencia.py:43`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:114`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:505,532`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:273,440,507`, `app/chamados/management/commands/medir_passivo_slot_celula.py:130`, `app/escala/management/commands/lavrar_foto_folgas.py:96` |

A expansão integral de todos os chamadores transitivos dos serviços intermediários permanece [nao verificado].

### 2.4 K10

- Autoridade `competencia_ja_paga`, com leitura em lote por `competencias_ja_pagas`. Quando coexistem as duas fontes, retorna `exportacao`. `app/folha/services/competencia_paga.py:23-63`
- Consumidores diretos encontrados em `app/chamados/juizes.py:2684-2704`, `app/chamados/services/cobranca_folha.py:47-78` e `app/ponto/services/fechamento.py:1917-1925`.

### 2.5 data_demissao

**Escritores:** agendamento grava a data, efetivação grava data e situação, reativação limpa a data. Todos usam as portas do cadastro. `app/colaboradores/services/desligamento.py:191-205`, `app/colaboradores/services/desligamento.py:224-230`, `app/colaboradores/services/desligamento.py:315-327`

**Leitores encontrados:**

- Cadastro, vínculos e agendamentos — `app/colaboradores/services/desligamento.py:62,108,161`, `app/colaboradores/services/vinculo.py:123-124`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:34-42`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:42-64`, `app/colaboradores/management/commands/tripwire_vinculo_orfao.py:57`.
- Escala e apuração — `app/escala/services/leitor_celula.py:39-52`, `app/escala/services/previsto_cego.py:170`, `app/ponto/services/fechamento.py:540-568`, `app/ponto/services/fechamento_lista.py:27-28`, `app/ponto/utils.py:167,197,200`.
- Folha e rescisão — `app/folha/export.py:54-60,984-989,1265-1266,1438-1439,1474`, `app/folha/services/rescisao.py:12-17,47-51`, `app/folha/views_rescisao.py:56,92`, `app/folha/services/ranking_he.py:217`, `app/folha/services/vigia_pausa.py:29`.

O desligamento agendado pode ter `data_demissao` preenchida e continuar ativo. A emissão própria deve conferir o desligamento efetivado pelo juiz existente. `app/colaboradores/services/desligamento.py:27-54,88-113`

### 2.6 codigo_dominio

**Escritores:** admissão e edição do cadastro, com validação numérica. Na edição, o valor anterior pode ser sobrescrito no mesmo cadastro. `app/colaboradores/views.py:1344-1345,1448-1454,1505-1506,1574-1584`

**Leitores encontrados:**

- Cadastro e pendências — `app/colaboradores/services/cadastro.py:50-60`, `app/api/views_mensageria.py:1297-1299`, `app/colaboradores/admin.py:62`.
- Classificação, montagem e homologação — `app/folha/export.py:843,959,991-1002,1127`.
- Prévia, retrato e apresentação — `app/folha/previa.py:99`, `app/folha/retrato_folha.py:92,96,254-255,306-308,405,450,877,1445`, `app/folha/views.py:444,678,764-774,829,853`.
- Conferência de arquivos — `app/folha/haiku_export.py:111-116`, `app/folha/services/vigia_txt.py:99-114`, `app/folha/pdf_export.py:147-148`, `app/folha/validacao_pdf.py:72`, `app/folha/retidos_pdf.py:103`.
- Holerite e relatórios — `app/holerite/matriz.py:90-91`, `app/holerite/motor.py:210`, `app/relatorios/views.py:1719,1726-1727`, `app/relatorios/views_pend.py:49-50`.

O campo admite repetição no banco. A relação histórica proposta identifica o cadastro pelo próprio PK. `app/colaboradores/models.py:311-324`

## 3. Contrato de entrada dos números da rescisão

### Fonte e recorte

A cadeia atual é:

`rescisao.posicao` → `_coletar_dados_espelho` → `espelho_do_colab` → `folha_manda` → `soma_do_periodo`. `app/folha/services/rescisao.py:91-106`, `app/relatorios/pdf_espelho.py:239-247`, `app/ponto/services/espelho.py:1372-1378`, `app/relatorios/cartao_pela_celula.py:330-338`

Para o TXT, a soma deve abranger do começo da competência até o dia do desligamento, inclusive, usando `DiaPago` de tipo `dia`, versão `motor`. O ajuste da competência fica excluído. `x_1_contrato.md:34-38`, `app/ponto/services/dia_pago.py:836-875`

### Parcelas emitidas

| Evento | Fonte lavrada e transformação | Unidade no TXT |
|---|---|---|
| HE 50% | `horas_extras_50`. Minutos dos períodos divididos por 60. | Horas centesimais. `app/ponto/services/dia_pago.py:191`, `app/folha/export.py:453` |
| HE 100% normal | `horas_extras_100` menos `horas_extras_100_feriado`. | Horas centesimais. `app/folha/export.py:437-439,454` |
| HE 100% feriado | `horas_extras_100_feriado`, incluindo a partição da folga em feriado e a regra de vigência do mensal. | Horas centesimais. `app/ponto/services/dia_pago.py:245-261`, `app/folha/export.py:388-397,455` |
| Folga trabalhada | `horas_folga_trabalhada`, relativa à folga com escala certa. | Horas centesimais. `app/ponto/services/dia_pago.py:237-244`, `app/folha/export.py:458` |
| Adicional noturno | `horas_noturnas`, proveniente dos minutos noturnos legais, inclusive os da folga. | Horas centesimais. `app/ponto/services/dia_pago.py:190,233-244`, `app/folha/export.py:459` |
| Intrajornada | `horas_intra_indenizada`, também presente na folga trabalhada quando devida. | Horas centesimais. `app/ponto/services/dia_pago.py:197,233-244`, `app/folha/export.py:460` |
| Atraso e saída antecipada | `horas_atraso` após crédito parcial, mais `horas_saida_antecipada`. Arredondar cada parcela como o mensal antes da soma. | Horas centesimais, rubrica 8069. `app/ponto/services/dia_pago.py:278-285`, `app/ponto/services/fechamento.py:1286-1287`, `app/folha/export.py:400-416,463-464` |
| Faltas | Ausências aprovadas dos tipos que descontam pelo catálogo, recortadas no intervalo. | Quantidade de dias, com registros 10 e 11. `app/folha/export.py:71-94,169-186,215-221` |

Exclusões e condições:

- HE noturna é subconjunto das horas extras e entra também na base do adicional noturno. A montagem evita emitir novamente esse subconjunto. `app/folha/export.py:440-455`
- Horas trabalhadas normais, saldo de banco, DSR, férias e abonos informativos não são eventos emitidos nessa montagem. Existe leitor de dias abonados 8932, mas o montador mensal atual utiliza eventos e o bloco de faltas. `app/folha/export.py:193-213,452-473,845-858`
- Cargo isento zera os eventos de horas pela função existente. `app/folha/export.py:430-436`
- Lacuna de batida permanece informativo. Falta requer decisão. `app/folha/export.py:169-182,1391-1404`
- Rubricas vêm do cadastro ativo da empresa, com prevalência sobre o cadastro global. Eventos de valor zero ou sem rubrica são pulados pelo montador atual. `app/folha/export.py:845-852,1156-1163`
- Código da pessoa vem do cadastro e código do sistema vem de `EmpresaIntegracao`. O layout é validado pela mesma função de hoje. `app/folha/export.py:23-44,266-308,843`

### Cobertura e arredondamento

**Achado técnico:** `soma_do_periodo` distingue falta de lavratura por competência, mas a presença de uma única linha diária pode satisfazer sua cobertura. Isso não comprova que todos os dias exigíveis da rescisão estão lavrados. `app/ponto/services/dia_pago.py:852-854,889-914`

O leitor `linhas_do_periodo` permite conferir os dias individualmente. A casa já distingue ausência de linha legítima, fora de vínculo ou folga, de ausência de evidência de trabalho devido. `app/ponto/services/dia_pago.py:424-475,917-940`

A ordem de arredondamento precisa ser compartilhada. `soma_da_competencia` arredonda campos separadamente. `soma_do_periodo` devolve a soma bruta. O teste deve demonstrar a igualdade da rubrica 8069 com o mensal usando a mesma função. `app/ponto/services/dia_pago.py:621-640,870-875`, `app/folha/export.py:400-416`

### Dado raspado

| Medida informada | Resultado |
|---|---:|
| Universo do ensaio lavrado | 363 |
| Com lavratura completa | 128 |
| Com linhas a pagar | 80 |
| Linhas validadas | 198 |
| Iguais ao recálculo | 124 de 128 |
| Sem lavratura suficiente | 235 |
| Barrados pela data de início entre esses 235 | 229 |
| Restantes sem lavratura suficiente | 6 |
| Pessoas com dia lavrado após a saída | 7 |

Fonte exclusiva dos números da tabela: `x_1_contrato.md:36,67-73`. Medição independente e dados individuais [nao verificado].

O anexo atribui as nove diferenças ao arredondamento e à mudança histórica da apuração da competência 10. A medição relatada indica que o arredondamento corrigido eliminou as diferenças das competências 11 e 12. `x_1_contrato.md:67-73`

## 4. Quem saiu no mensal

### Ponto da guarda

O ponto comum de gravação é `ExportacaoDominio.registrar`. A tela e o comando já chegam ali dentro da transação com a trava da empresa adquirida. `app/folha/models.py:204-219`, `app/folha/views.py:127-164,299-302`, `app/folha/management/commands/regerar_txt_dominio.py:65-67,123`

A fotografia deve ser colhida durante a montagem, conservando da mesma instância de colaborador:

- PK da pessoa.
- Código Domínio utilizado.
- Empresa utilizada na emissão.

`app/folha/export.py:830-858`, `x_1_contrato.md:17-21`

Há três universos no código:

| Universo | Fonte |
|---|---|
| Classificados como `entra` | `app/folha/export.py:830` |
| Aprovados pelo ato de gerar | `app/folha/views.py:233-249` |
| Participantes da montagem | `app/folha/export.py:832-858` |

A fotografia deve acompanhar a participação na montagem, incluindo quem passou pelo filtro existente `STATUS_NO_TXT` e produziu zero linhas. O contrato explicitamente inclui a pessoa sem eventos a pagar. `app/folha/export.py:801,832-858`, `x_1_contrato.md:77`

Um colaborador pode produzir linhas sem receber o carimbo de aprovação. Por isso `_apv` é uma fonte inadequada para guardar participação. `app/folha/views.py:214-249`

Também é preciso distinguir lista conhecida vazia de lista inexistente por uma indicação persistida de completude, pois a tabela de integrantes sozinha não expressa essa diferença. `x_1_contrato.md:28,86`

### Todos os caminhos que geram o mensal

| Caminho | Comportamento |
|---|---|
| POST `exportar/gerar/` | Calcula, valida, registra e devolve TXT. `app/folha/urls.py:24`, `app/folha/views.py:128-302` |
| `regerar_txt_dominio --aplicar` | Monta, valida, registra e invalida o anterior quando há substituição. `app/folha/management/commands/regerar_txt_dominio.py:90-128` |
| `regerar_txt_dominio` sem aplicar | Grava arquivos de comparação em disco, sem registrar emissão no banco. `app/folha/management/commands/regerar_txt_dominio.py:18-20,83-106,121` |
| Download histórico | Recupera conteúdo já armazenado. `app/folha/views.py:569-580` |
| Simulação | Monta linhas sem registrar emissão. `app/folha/management/commands/simular_folha.py:20,134` |

**Caso especial do comando:** quando o hash coincide, ele termina sem nova gravação **no banco**. Os arquivos de comparação já foram escritos antes dessa saída. `app/folha/management/commands/regerar_txt_dominio.py:103-125`

Minha proposta para o caso idêntico sem lista é registrar a nova emissão com seus mesmos bytes e hash e guardar a participação no ato. Assim, o registro antigo permanece historicamente desconhecido, inclusive para quem saiu entre as duas gerações. Igualdade de bytes não comprova igualdade de cadastros participantes. `app/folha/export.py:830-859`, `app/folha/models.py:204-219`, `x_1_contrato.md:28,85-86`

A forma canônica, a ordem das linhas e o SHA-256 continuam pelas funções existentes. A prova de igualdade antes e depois é futura [nao verificado]. `app/folha/export.py:536-581`

## 5. Troca de empresa

O banco conserva o mesmo PK quando o cadastro troca empresa ou código Domínio. A edição direta sobrescreve os valores. A transferência pela tela de postos também registra um evento histórico, incluindo observação textual da mudança de empresa. `app/colaboradores/views.py:1555-1584,1628-1652`

`HistoricoVinculo` guarda pessoa, posto, data, motivo, observação e autoria. Ele não possui campos estruturados de empresa anterior e código Domínio anterior. `app/colaboradores/models.py:548-588`

O fechamento mensal é identificado por colaborador, mês e ano. A seleção da empresa utiliza o cadastro atual. `app/ponto/models.py:490`, `app/folha/export.py:834-836`

### Marca externa

Hoje vale a marca da tripl

[truncado em 20000 de 39004 caracteres]

## 26/12 13:53 · sessao daf63175ed91 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 8 | proximo: devolver ao chat os leitores do gravado que decidem a emissao do TXT | onde: app/folha/export.py:1129

## DIVERGENCIA

**1. O caso de origem está incompleto.**

O aval diz «no pico das 07:00 uma pessoa bate» e exige no Pronto a reprodução desse caso na sombra. 

A regra viva exige literalmente `CASO-DE-ORIGEM: <pessoa, dia, comp> -> <resultado pela regra>`. Faltam a identificação anonimizada da pessoa, a data e a competência. O aval não dispensa esses elementos. (`CLAUDE.md:46-49`; `app/docs/CORTES.md:871`)

**2. A fonte do dinheiro diário durante a pendência.**

O contrato aprovado manda que o dia pendente mostre o número calculado na hora por `horas_do_dia`.

A L-095 estabelece que «todo leitor le; ninguem recalcula». O caminho citado permite a conta em memória quando falta a lavratura. Existindo `DiaPago`, inclusive com valor zero, ele prevalece. A dispensa dessa precedência para um dia já lavrado cuja conta esteja na fila precisa ser explicitada. (`app/docs/LEIS.md:115`; `app/ponto/services/espelho.py:122-138`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:11-13`)

## OBSERVACAO

### 1. O caminho inteiro do TXT — condição de parada acionada

A premissa do aval é parcialmente verdadeira. `gerar_dominio_txt` chama o recálculo somente de leitura e entrega os mesmos objetos à classificação e à montagem do arquivo. Contudo, vários leitores decisórios consultam dados gravados. (`app/folha/views.py:204-211,261`)

| Leitor e sítio | Campo ou decisão | Fonte | Efeito enquanto a conta está na fila |
|---|---|---|---|
| Formulário e rota (`app/templates/folha/index.html:87`; `app/folha/urls.py:24`) | Empresa, mês, ano | POST | Define o escopo do clique. |
| `abrir_a_porta` → `estado_da_porta` (`app/folha/views.py:165`; `app/folha/porta_export.py:1377-1417,1458-1473`) | Liberação do TXT | Pedido e carimbo gravados em `MetricaSnapshot` | Pode impedir a geração inteira ou liberar pela medição anterior. |
| `gerar_dominio_txt` (`app/folha/views.py:179-197`) | Existência de fechamento aberto/aprovado | `FechamentoMensal` gravado | Sem nenhuma linha nesses estados, recusa todo o arquivo, mesmo havendo batidas apuráveis. |
| `recalcular_fechamento_mes` (`app/ponto/services/fechamento.py:758-814,885-886,1007-1011`) | Universo e apuração | Cadastro, batidas e fatos atuais | Produz os valores em memória nas competências abertas. |
| `_destacar_fechamento` (`app/ponto/services/fechamento.py:1198-1201,2261-2267`) | `status` e demais fatos do mensal | Linha gravada copiada; sem linha nasce `aberto` | O estado anterior acompanha o novo valor calculado. |
| `classificar_export` (`app/folha/export.py:903-912,978-1015`) | Rescisão, código Domínio, férias com batida | Cadastro, férias e batidas apuráveis | Conserva os motivos ordinários de exclusão. |
| `classificar_export` (`app/folha/export.py:1030-1097`) | Cadastro zero | Horas recalculadas, batidas e previsto | Pode excluir quando há batidas e o cadastro não descreve jornada. |
| `motivos_retencao_espelho` → `_dias_sem_decisao` (`app/folha/export.py:1098,1430-1495`) | Furo, veredito, protestos, ausência de célula | **`CelulaDia` gravada** | Pode reter pela situação lavrada do dia. |
| `_codigos_nao_homologados` (`app/folha/export.py:1104,1166-1189`) | Rubricas homologadas | Valores em memória, catálogo e faltas decididas | Pode excluir por rubrica fora do catálogo. |
| `classificar_export` (`app/folha/export.py:1121-1127`) | Matrículas já entregues | Conteúdo do TXT vigente | Preserva quem já estava no TXT quanto à retenção por HE. |
| `he_pendente_lavrado.ler` (`app/folha/export.py:1129-1149`; `app/ponto/services/he_pendente_lavrado.py:313-320`) | Dias e minutos de HE pendente | **Retrato gravado** e decisões vigentes | Pode incluir ou reter a pessoa por informação de HE anterior à batida. |
| `montar_linhas_export` (`app/folha/export.py:801,832-840`) | Estados admitidos no TXT | **`status` herdado do mensal gravado** | Uma pessoa classificada como `entra`, mas com estado `exportado`, fica fora da montagem. |
| `eventos_do_fechamento_da_competencia` (`app/folha/export.py:388-397,419-475,842-849`) | Quantidade das rubricas | Objeto recalculado e cadastro | Em competência aberta, utiliza os valores apurados no clique. |
| `datas_falta` (`app/folha/export.py:169-185,850-855`) | Datas e quantidade de faltas | Ausências decididas | Acrescenta os blocos de falta pela autoridade existente. |
| `montar_linha_10` → `ExportacaoDominio.registrar` (`app/folha/export.py:34-44`; `app/folha/views.py:277-299`; `app/folha/models.py:204-219`) | Linha definitiva e conteúdo do arquivo | Valores recebidos dos leitores anteriores | Grava o TXT produzido pelo conjunto de decisões. |

**Leitores que devem voltar ao chat pelos termos do próprio aval:**

- `folha.porta_export.estado_da_porta` — carimbo de conferência que libera o arquivo inteiro.
- `folha.views.gerar_dominio_txt` — guarda `fechamentos.exists()`.
- `folha.export.motivos_retencao_espelho` / `_dias_sem_decisao` — veredito e protestos lavrados.
- `ponto.services.he_pendente_lavrado.ler` — retrato da HE que determina retenção.
- `folha.export.montar_linhas_export` — filtro `STATUS_NO_TXT` sobre estado herdado do gravado.

A condição de parada está satisfeita independentemente das duas divergências de regra.

### 2. O que decide exclusivamente o carimbo de aprovado

O aval acerta o comportamento de `matriculas_entregues`, com uma ressalva: a preservação alcança o crivo específico de HE. A pessoa continua sujeita aos demais motivos de retenção. (`app/folha/export.py:1121-1127`)

O turno aberto segue este caminho:

| Leitor | Decisão |
|---|---|
| `gerar_dominio_txt` (`app/folha/views.py:209-211`) | Carrega `turnos_abertos` gravados. |
| `classificar_export` (`app/folha/export.py:950-960`) | Insere `turno_aberto` em `travas_aprovacao`. |
| `motivos_retencao_espelho` (`app/folha/export.py:1489-1495`) | Ignora a contagem de turnos abertos e inconsistências recebida. Consulta a célula. |
| `gerar_dominio_txt` (`app/folha/views.py:236-244`) | Exclui do carimbo quem tem trava, preservando a classificação do TXT. |

O precedente para `conta_pendente` é adequado quanto ao carimbo. A aprovação no clique seguinte depende de mensal existente, estado `aberto` e ausência das outras travas. Quem já estava aprovado também exige atenção, pois o filtro do carimbo só alcança abertos. (`app/folha/views.py:238-240`)

### 3. Medir a porta e aprovar

**Medição.** Inserir a pergunta única em todos estes pontos:

- Primeiro laço de `medir`, antes de incrementar o universo e produzir as testemunhas da pessoa. (`app/folha/porta_export.py:537-551`)
- Segundo laço, que mede pessoas com mensal ou lavratura mesmo fora do TXT. (`app/folha/porta_export.py:681-697`)
- Comando `cartao_x_txt_divergentes`, que possui universo próprio, abrange todas as empresas e chama `divergencia`, cujo lado TXT ainda lê o mensal gravado. (`app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-68`; `app/relatorios/cartao_pela_celula.py:240-245`)
- Resultado e lavratura do carimbo, com quantidade explícita de pessoas ainda sem medição. (`app/folha/porta_export.py:738-804`)

Excluir somente no primeiro laço deixaria a pessoa reaparecer nos outros contadores. Depois das cinco falhas, o aval determina sua reinclusão na medição, embora continue pendente para aprovação. (`x_1_aval.txt:5`)

**Aprovação individual.** A pergunta entra na autoridade das `travas_aprovacao`, lida por `aprovar_colaborador`. Hoje turno aberto provoca recusa nominal antes de chamar o escritor. A única dispensa do modo selecionado é `conta_vazia`. (`app/ponto/views.py:36,1534-1543`)

**Aprovação em lote.** A mesma resposta entra em `classificar_export`, em `ORDEM_TRAVA`, nos grupos de pulados e nas respectivas mensagens. Hoje as pessoas com turno aberto são puladas, as aptas seguem e o período permanece sem tranca. (`app/ponto/views.py:43-55,1327-1357,1385-1399`)

Ambos os escritores precisam reconferir a pendência sob as travas do ato. Atualmente `aprovar_lote` executa `update` diretamente, e `aprovar` não consulta a fila financeira. (`app/ponto/services/fechamento.py:1646-1687`)

### 4. Cortes vivos encontrados por função e por obra

| Corte ou regra | Conferência |
|---|---|
| `LEITURA-LITERAL-DO-CARIMBO` | Confirma a exceção de conta vazia e a manutenção da trava de turno aberto. Compatível com o modelo escolhido. (`app/docs/CORTES.md:579`; `app/folha/export.py:876`) |
| `HE-RETEM-SO-O-COLAB-1712-1445` | A retenção específica por HE permanece vigente. O abandono do segundo motivo proposto pelo contrato está correto. (`app/docs/CORTES.md:857`; `app/docs/LEIS.md:117`) |
| O1 `COERENCIA-PORTAO` | O TXT recusa quando `pdf_x_espelho` ou `cartao_x_txt` divergem. A dispensa de medição durante a pendência é expressa no novo aval, devendo ficar restrita a esse estado. (`app/docs/BACKLOG.md:1448`) |
| `PORTA-MEDE-O-MES-QUE-FECHA-2212-0230` | Continua exigindo medição da competência anterior até a entrega e cartão × TXT uma vez por competência. (`app/docs/CORTES.md:1125-1130`) |
| `POUSO-REGRAVA-2212-1900` | A proposta anterior de retenção por divergência caiu. Regravação no pouso continua devida onde a conta mudar. (`app/docs/CORTES.md:1344-1348`) |
| `FOLHA-ESTRATIFICA-1712-1845` | Exige impacto por classe, pela função real. A porta do export continua como rede de proteção. (`app/docs/CORTES.md:867`) |
| `O-OUTBOX-CONTRATO-DE-ENTRADA` | Emissão pela porta única, no mesmo atomic do fato. Compatível com a proposta. (`app/docs/CORTES.md:680`) |

A ordem nova é expressa como corte. A dependência com a unificação do dia da batida continua precisando ser examinada no brief, pois a obra consome os dias julgados para escolher as competências. (`CLAUDE.md:273-275`; `app/docs/BACKLOG.md:1946`; `app/ponto/registro_batida.py:274-283`)

### 5. Trava JUIZ-NOVO

**A frase tem a forma literal exigida:** `corte Ronald: juiz conta_pendente nasce`.

O selo procura exatamente essa frase em `app/docs/CORTES.md` para a função declarada em `core/juizes.py`. O anexo fornece a autorização, mas ela ainda precisa estar registrada no arquivo que o selo consulta. (`CLAUDE.md:74-76`; `bin/tests/test_juiz_novo_tem_corte.sh:27-44`)

A busca por `conta_pendente` na cópia não encontrou ocorrência. A pergunta nova é distinta das três travas existentes de aprovação. (`app/core/juizes.py:331-340`; `app/folha/export.py:950-960`)

A ressalva de `x_4` sobre a proibição de o Codex construtor tocar `ponto/portas/celula.py` está desatualizada. A skill viva permite expressamente esse caminho. (`.claude/skills/codex-e-agentes/SKILL.md:36-42`)

### 6. Chave por empresa

**Existe caminho sem migration.** `ParametroSistema` já comporta chave e valor por empresa, com unicidade do par, e existe precedente de switch operacional desligado quando falta o registro. (`app/core/models.py:187-212`; `app/chamados/services/solicitacoes_no_app.py:14-21`)

Se a escolha for acrescentar um campo booleano diretamente em `Empresa`, será necessária a migration expressamente admitida no aval. (`app/colaboradores/models.py:40-46,54-57`)

O cadastro pela UI permanece obrigatório. A tela atual de parâmetros é somente leitura. A porta de cadastro de empresa já delega ao escritor `atualizar_empresa`. (`app/docs/LEIS.md:64`; `app/core/views_config.py:483-497`; `app/colaboradores/views.py:630-635`; `app/colaboradores/services/estrutura.py:20-24`)

Leitores atuais do cadastro da empresa no caminho da batida:

- Ambas as cascas da API entregam o colaborador e a origem `app` ao chokepoint. (`app/api/views.py:667`; `app/api/views_core.py:656`)
- A apuração usa o corte cadastrado pela empresa. (`app/ponto/services/fechamento.py:875`; `app/ponto/janelas.py:48-75`)
- O mensal por evento relê colaborador e empresa sob trava. (`app/ponto/services/fechamento.py:2457-2475`)
- O consumidor relê a empresa para determinar a competência do pedido. (`app/chamados/reconciliador.py:1753-1758`)

O alcance exato da chave precisa distinguir o registro vindo do app dos atos posteriores de correção e retransmissão. (`app/ponto/registro_batida.py:171-235,337-397`)

### 7. Percurso da batida com a chave ligada

| Caminho | Dono da conta e condição necessária |
|---|---|
| Normal | O pedido deve ficar durável junto da batida. Hoje o registro grava primeiro e agenda posteriormente. (`app/ponto/registro_batida.py:229-236,274-283`) |
| Erro ao inserir pedido | O savepoint deve preservar a batida e permitir a conta síncrona. Se esta também falhar, o caminho atual apenas registra aviso. Existe risco de conta sem pedido durável. (`app/ponto/registro_batida.py:251-259`; `app/ponto/services/fechamento.py:2420-2433`) |
| Dia sem célula | `EventoCelula` exige `celula_id`. Outra célula da competência permite emitir sem migration. Sem representante, resta o caminho síncrono, sujeito ao risco anterior. (`app/escala/models.py:2020-2028`; `app/ponto/portas/celula.py:1748-1768`) |
| Batida retirada antes do consumo | A retratação agenda recálculo e retira a marca do universo apurável. O pedido anterior deve recalcular pelos fatos vivos existentes no consumo. (`app/ponto/registro_batida.py:399-408`; `app/ponto/turnos.py:2997`; `app/chamados/reconciliador.py:1753-1765`) |
| Competência guardada | O escritor veta a lavra. O consumidor pode baixar o pedido por veto definitivo `competencia_entregue`, com trilha da guarda. (`app/ponto/services/fechamento.py:1608-1625,1951-1963`; `app/chamados/reconciliador.py:1760-1765`) |
| Cinco falhas | O evento permanece gravado, mas sai da fila viva. O vigia alarma os mortos. A conta continua sem atendimento automático até existir uma recuperação. (`app/chamados/reconciliador.py:1580-1599,1724-1742`; `app/chamados/management/commands/reconciliar_chamados.py:116-143`) |

Há ainda três condições financeiras importantes:

- A baixa deve significar lavra completa. Hoje `processados` pode aumentar mesmo com recusa do motor diário, e o consumidor usa esse número para baixar. (`app/ponto/services/fechamento.py:1572-1578`; `app/chamados/reconciliador.py:1757-1765`)
- O pedido deve conservar a empresa e a competência originais. Atualmente o consumidor as determina pelo cadastro relido e pela data do evento. (`app/chamados/reconciliador.py:1753-1758`)
- Usar uma célula representante também acorda os consumidores de chamados e HE daquele dia. Esses efeitos precisam ser considerados na prova de equivalência. (`app/chamados/reconciliador.py:1700-1718`; `app/ponto/services/ponta_pequena.py:110-119`)

### 8. Rito, Proibido, Pronto e números

- **Mão única, RED, verificador, inteira, mutantes e opus final:** compatíveis. Permanecem exigidos o dossiê e o censo dos leitores e escritores. (`CLAUDE.md:163-180`; `.claude/skills/fila-e-dossie/SKILL.md:32-35`; `.claude/skills/cura-e-selos/SKILL.md:31-53`)
- **Duas fatias, duas voltas cada, encerramento sem LACO:** teto escrito e dispensa expressa no aval. (`CLAUDE.md:277-283`)
- **Proibido motor, segunda função mensal, tocar competência guardada e barrar batida:** compatível com as regras vivas. A promessa de nenhuma nova barreira por causa da fila precisa preservar as recusas anteriores da API e a deduplicação existentes. (`CLAUDE.md:123-134`; `app/api/views_core.py:400-412`; `app/ponto/registro_batida.py:189-225`)
- **Pronto por igualdade:** é prova adequada de regressão de uma mudança de execução. Os casos pela regra e as propriedades fixas continuam obrigatórios. (`app/docs/LEIS.md:138,159`)
- **Escopo:** o consumidor, o vigia e o cadastro exigem sítios também em `chamados/`, `colaboradores/` e possivelmente `api/` e `core/`. O brief precisa declarar esses caminhos. (`app/chamados/reconciliador.py:1654`; `app/colaboradores/views.py:597`; `app/core/models.py:187`)
- **Alarme:** o consumidor existente tem cadência de um minuto, teto de 45 segundos, lote de até 500 e cinco tentativas. O vigia de 15 minutos já conta mortos, mas a idade ainda é informação e não alarme por dez minutos. (`app/config/crons.py:429-430`; `app/chamados/reconciliador.py:1542-1544,1654,1738`; `app/chamados/management/commands/reconciliar_chamados.py:128-143`)

## NAO VERIFICADO

- Impacto de **0 colaboradores e 0 minutos** após o dreno, igualdade das rodadas e igualdade do TXT linha a linha. [nao verificado]
- P95 de **11 s contra 5 s**, espera de 77 s, estimativa de 20 s, 14 pedidos em sete dias, máximo de 30 s, e as 3 batidas sem célula entre 5.645. Constam dos anexos, sem resultados primários disponíveis. [nao verificado]
- O registro histórico de 643 fotos perdidas, 223 colaboradores afetados, 99% sem foto acima de 30 s e 234–258 consultas por batida consta do BACKLOG. Sua reprodução em produção está [nao verificado]. (`app/docs/BACKLOG.md:826`)
- Compatibilidade da apresentação provisória dos números com o aplicativo instalado. [nao verificado]
- Registro dos cortes `TRES-RESPOSTAS-2612-1245` e `BATIDA-RESPONDE-ANTES-2612-1355` na documentação posterior à cópia, entrega efetiva do TXT da competência 12 e situação operacional das obras precedentes. [nao verificado]
- Identidade do hash pelo Git, pois a cópia não contém o repositório Git. [nao verificado]

**Encaminhamento:** voltar ao chat antes do construtor, conforme a condição expressa do aval. O leitor determinante é `he_pendente_lavrado.ler`, acompanhado dos outros quatro sítios decisórios identificados acima. (`app/folha/export.py:1129`)

## 26/12 13:53 · sessao 1a61b98dddc1 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 12 | proximo: emendar o texto da gaveta e seguir os itens liberados | onde: app/templates/colaboradores/partials/_gaveta_posto_script.html:199

## DIVERGENCIA

**D1. O Proibido manda apresentar uma causa que pode ser falsa.**

Trecho do aval: “trocar o texto que chama de nao ativo o supervisor fora da lista, para dizer que ele esta sem conta.”

Regra viva: “Tela e acao consultam a MESMA funcao” e o texto de ajuda “sai do MESMO mapa que o juiz usa”. `app/docs/LEIS-UI.md:23-25`, `app/docs/LEIS-UI.md:77-80`.

O supervisor pode estar afastado, possuir uma conta de gestão válida e continuar dono de postos. A lista da gaveta exclui colaboradores inativos, enquanto a ligação da conta continua existindo. Portanto, ausência na lista não significa ausência de conta. `app/core/views_supervisao_campo.py:89-95`, `app/colaboradores/services/estrutura.py:146-161`, `app/colaboradores/services/estrutura.py:319-322`.

O próprio item (3) distingue conta inexistente, desativada, sem perfil de gestão e vinculada ao login de colaborador. A troca literal da frase na gaveta perderia essas distinções. `app/templates/colaboradores/partials/_gaveta_posto_script.html:192-204`.

**Emenda necessária:** permitir que a gaveta informe a causa real da indisponibilidade, pela mesma autoridade utilizada no quadro Supervisores.

## OBSERVACAO

### O1. Entrada, ordem e cortes anteriores

- A exceção escrita à pergunta (2) da ENTRADA-DE-OBRA é compatível com o rito adotado anteriormente para produto novo. As perguntas (1), (3), (4) e (5) continuam devidas. `CLAUDE.md:255-283`, `app/docs/CORTES.md:1770`.
- A ordem proposta cabe antes da parte A da Folha. A prioridade da LISTA, da primeira fatia de velocidade e da primeira fatia do Haiku consta do corte anterior. A nova obra deve respeitar as demais precedências, conforme determina seu próprio texto. `app/docs/CORTES.md:2193`, `app/docs/BACKLOG.md:3056`.
- Há um corte posterior ao aval da LISTA, QUATRO-RESPOSTAS-2612-0620, que resolve sua conferência e separa a primeira fatia da velocidade. Deve ser considerado na entrega da dependência. `app/docs/CORTES.md:2150-2156`.
- SUPERVISORES-UMA-LINHA-2612-0020 está registrado e sua mudança aparece no código. É preciso preservar `modo_app`, inclusive quando o endereço recebido não contém `app=1`. `app/docs/PROMPTS.md:4408`, `app/core/views_supervisao_campo.py:58-61`.

Não encontrei outro corte contrário ao desenho da página única dentre os resultados relativos à obra e às funções citadas. Os contratos anteriores de escritor único, trilha, gaveta compartilhada, atomicidade e releitura do dono permanecem aplicáveis. `app/docs/CORTES.md:1636`, `app/docs/CORTES.md:1729`, `app/docs/CORTES.md:1908-1916`, `app/docs/CORTES.md:1984-1991`.

### O2. Impacto declarado

Os 216 postos estão documentados no endereço citado pelo aval. O mesmo registro informa 211 sem supervisor. A contagem anterior de 553 pessoas consta da entrega da gaveta. `app/docs/BACKLOG.md:3057`, `app/docs/BACKLOG.md:3043`.

A expressão “so tela” descreve apenas parte do trabalho. O item (3) altera a aceitação de gravações de supervisão e de ligações de conta. O dossiê precisa tratar esse comportamento como alteração de negócio concorrente. `app/colaboradores/services/estrutura.py:164-230`, `app/colaboradores/services/estrutura.py:325-374`, `CLAUDE.md:175-178`.

### O3. Item (1) — página única e endereços antigos

A cópia ainda possui `hx-view-lg`. A classe `hx-view-full` já existe e é utilizada pela Central. `app/templates/core/painel_campo.html:6`, `app/templates/chamados/painel_gestao.html:7`, `app/static/css/hasner-ponto.css:291-293`.

Censo dos endereços:

| Origem | Endereço ou comportamento | Referência |
|---|---|---|
| Pílula Supervisores | `aba=supervisores` | `app/core/views_painel_campo.py:38` |
| Pílula Postos sem supervisor | `aba=postos&estado=sem` | `app/core/views_painel_campo.py:39-40` |
| Atalhos das três abas | `aba={chave}`, inclusive histórico | `app/core/views_painel_campo.py:42-44` |
| Formulário da tela | `aba`, `dia`, `praca`, `estado`, `q` | `app/templates/core/painel_campo.html:14-34` |
| Link Sem supervisor | `aba=supervisores&posto=...`, com casca | `app/templates/core/painel_campo.html:61` |
| Configurações | `aba=supervisores` | `app/templates/core/config/hub.html:15` |
| Endereço antigo de supervisão | Redireciona para `aba=supervisores`, preservando a casca | `app/core/views_supervisao_campo.py:58-61` |
| Consulta situacional | Entrada sem aba, com `next=/` | `app/colaboradores/views.py:2800` |

A interpretação dos parâmetros deve acontecer na entrada da página única. Hoje `posto` alimenta a busca dos quadros, enquanto `q`, `praca` e `estado` alimentam a tabela de Postos. No Histórico, `q` filtra nomes. `app/core/views_painel_campo.py:88-112`.

A tela própria do celular continua sendo outro endereço, `/webview/gestao-campo/`. `app/core/urls.py:25`.

### O4. Item (2) — números, busca e recortes

| Afirmação do aval | Conferência |
|---|---|
| Todos os postos ativos entram nos quadros | Confirmada. `app/core/views_supervisao_campo.py:25-35` |
| Os quadros já mostram quantidade de pessoas | Confirmada. `app/templates/core/partials/_supervisores_quadros.html:66` |
| Empresa aparece apenas na tabela | Parcial. O quadro já mostra empresa quando há nomes de postos repetidos. `app/core/views_supervisao_campo.py:30-35` |
| Equipe e Em turno agora vêm da tabela | Confirmada. `app/core/views_painel_campo.py:66-74`, `app/templates/core/painel_campo.html:59-63` |
| Praças chegam fechadas | Confirmada. `app/templates/core/partials/_supervisores_script.html:7`, `:98-117` |
| Busca atual dos quadros ignora acento | Confirmada, atualmente para posto e praça. `app/templates/core/partials/_supervisores_script.html:13`, `:38-39` |

A fonte de equipe e turno é `gaveta_posto.equipes`, que consulta ativos pelo posto cadastral e chama `turnos_abertos_de` em lote. Deve alimentar os quadros, preservando os testes de paridade da tabela e da gaveta. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/core/tests/test_painel_campo_postos.py:46`.

A busca deve conservar a propriedade de não juntar nomes de pessoas diferentes como se fossem um único achado. `app/core/tests/test_painel_campo_postos.py:70-72`.

Com gente, os lados, as praças e as marcações precisam compartilhar o mesmo universo visível. A pílula da barra também deve conservar o universo que promete alcançar. `app/docs/LEIS-UI.md:12-21`, `app/templates/core/partials/_supervisores_script.html:38-45`, `:121-139`.

### O5. Item (3) — contas e elegibilidade

O juiz indicado existe. `contas_de_gestao()` exige conta ativa, reconhecida por `is_admin_user`, sem login de colaborador associado. `app/colaboradores/services/estrutura.py:310-316`.

Seu significado é mais amplo que um perfil cadastral específico. `is_admin_user` aceita `is_staff`, `is_superuser` ou participação nos grupos de gestão reconhecidos. Esse é o predicado que o aval manda conservar. `app/api/login_helpers.py:88-99`.

A lista de contas livres já exclui ligações vivas, mas devolve somente identificador e nome. Será necessário apresentar a informação de perfil pela leitura do cadastro existente. Os perfis de criação e a condição atual do usuário têm representações diferentes. `app/core/views_supervisao_campo.py:72-77`, `app/core/views_usuarios.py:35-61`, `:139-144`.

A busca existente exclui quem já é supervisor. Pode servir ao novo botão, mantendo a escolha de conta diretamente na linha dos supervisores antigos sem conta. `app/core/views_supervisao_campo.py:80-84`, `app/templates/core/partials/_supervisores_linha.html:7-10`.

### O6. Item (3) — censo dos escritores

| Estado | Escritor atual | Trava atual |
|---|---|---|
| Atribuição de posto | `por_postos_supervisor` → `_executar_supervisao` → `_gravar_supervisao` | Postos em ordem crescente de PK, `no_key=True`. `app/colaboradores/services/estrutura.py:164-166`, `:207-225`, `:281-284` |
| Retirada de posto | `tirar_posto_supervisor` → mesmo escritor | Mesma trava dos postos. `app/colaboradores/services/estrutura.py:169-171`, `:207-225` |
| Desfazer | `desfazer_supervisao` → mesmo escritor | Mesma trava, conferência da última trilha e do dono. `app/colaboradores/services/estrutura.py:174-182`, `:233-247` |
| Ligar conta | `ligar_conta` | Transação e restrições de unicidade. Não trava previamente a ligação. `app/colaboradores/services/estrutura.py:325-348`, `app/colaboradores/models.py:684-690` |
| Desligar conta | `desligar_conta` | Trava a própria linha de `LigacaoConta` antes de gravar `fim`. `app/colaboradores/services/estrutura.py:364-374` |
| Perfil de colaborador | `credenciais.alterar_perfil`, chamado pela tela de cadastro | Grava perfil e `User.is_staff`, sem trava compartilhada com a supervisão. `app/colaboradores/views.py:1727-1737`, `app/core/credenciais.py:126-141` |
| Superusuário | `alternar_super_admin` | Grava `is_superuser`. `app/core/views_usuarios.py:70-88` |
| Grupos de usuário | `vincular_setor_usuario` | Adiciona ou remove grupos. `app/core/views_usuarios.py:191-212` |
| Ativação da conta de sistema | `ficha_usuario_acao` → `alternar_ativo_de_sistema` | Grava `is_active`. `app/core/views_usuarios.py:347-352`, `app/core/credenciais.py:199-204` |

O registro de escritores atribui `PostoSupervisor` e `LigacaoConta` exclusivamente a `estrutura.py`. Há também atribuição por fora de `por_postos_supervisor`: o Desfazer restaura donos diretamente pelo executor comum. `app/core/portas.py:462-463`, `app/colaboradores/services/estrutura.py:174-182`, `:215-225`.

Os leitores externos identificados do dono são a gaveta do posto, o ranking de furos e o escopo de postos do supervisor. A validação de novas atribuições deve permanecer no escritor, conservando esses leitores. `app/colaboradores/views.py:718`, `app/escala/services/furos_diarios.py:140-144`, `app/colaboradores/mixins.py:221-225`.

### O7. Item (3) — a recusa cabe nas portas existentes

A implementação é viável, condicionada à seguinte ordem de trava:

1. Nas operações sobre postos, manter a trava ordenada dos postos, depois adquirir as ligações necessárias em ordem determinística. Conferir a elegibilidade após a aquisição. `app/colaboradores/services/estrutura.py:207-225`.
2. No desligamento simples, adquirir a mesma ligação antes de conferir se ainda existem postos. A conferência dos postos pode ser uma leitura, evitando adquirir a trava dos postos em ordem inversa. `app/colaboradores/services/estrutura.py:364-374`.
3. Na troca de conta, preservar a transação externa que engloba desligar a antiga e ligar a nova. A recusa precisa distinguir retirada definitiva de substituição válida, inclusive quando a nova ligação falhar. `app/core/views_supervisao_campo.py:163-171`, `:201-210`.
4. No Excluir, a conferência final de postos remanescentes precisa ocorrer com a ligação protegida. Hoje ela ocorre antes de `_desligar_a_vista`. Isso importa inclusive quando a tela mostrava zero postos. `app/core/views_supervisao_campo.py:174-191`.
5. No Desfazer, validar todos os destinos anteriores antes da escrita. Hoje a recusa examina a situação de desligamento, sem verificar conta válida. `app/colaboradores/services/estrutura.py:233-247`.

É especialmente importante conservar a prevenção de impasse com a gravação de feriado do posto. Existe teste concorrente específico dessa ordem de trava. `app/colaboradores/tests/test_porta_posto_supervisor.py:355-389`.

A prova deverá usar duas conexões, em ambas as ordens de chegada, incluindo atribuição contra retirada de conta, troca, Excluir e Desfazer. A existência das transações atuais permite esse desenho, mas o comportamento concorrente novo ainda exige prova. `CLAUDE.md:175-178`, `app/colaboradores/tests/test_porta_posto_supervisor.py:394`, `app/colaboradores/tests/test_ligacao_conta.py:202`.

### O8. Itens (4) e (5) — Excluir e conta

O aval descreve corretamente o comportamento atual:

- Excluir usa o destino escolhido no quadro inferior, a confirmação da casa e a rota `supervisao_campo_desligar`. `app/templates/core/partials/_supervisores_script.html:246-259`.
- A operação devolve um identificador de ato, que a interface oferece para Desfazer. `app/core/views_supervisao_campo.py:174-191`, `app/templates/core/partials/_supervisores_script.html:156-164`, `:188-207`.
- A seleção de conta grava no evento `change`. Isso explica o comportamento das setas do teclado. O saldo também registra o defeito. `app/templates/core/partials/_supervisores_script.html:290-295`, `app/docs/BACKLOG.md:3059`.

O Excluir na linha deve enviar sempre destino vazio. O Excluir do quadro inferior preserva o destino escolhido. Ambos podem continuar usando a mesma função e transação. `app/core/views_supervisao_campo.py:174-191`.

### O9. Item (6) — Histórico

A lista atual já possui um leitor separado, `_historico(dia)`, baseado em `atos.dia_a_dia`. O detalhe e o PDF compartilham `_dia_de`. Essas três funções continuam necessárias. `app/core/views_painel_campo.py:56-63`, `:116-146`, `:151-170`.

A gaveta da casa aceita uma URL e substitui seu conteúdo. O histórico pode aproveitar a rota de página existente em uma resposta parcial, enquanto o detalhe permanece na rota atual. `app/templates/core/_drawer_generico.html:12-39`, `app/core/urls.py:45-47`.

A data escolhida e a origem da abertura precisam acompanhar o detalhe: hoje trocar o dia chama novamente `abrirDrawer`, levando somente a data. `app/templates/core/partials/_painel_campo_dia.html:5-9`.

### O10. O que sai pela L-111

| Componente | Destino |
|---|---|
| `_ABAS`, `_ICONES` e desvio por aba | Retirar a estrutura de abas. Preservar a interpretação dos endereços antigos. `app/core/views_painel_campo.py:21-22`, `:34-45`, `:88-107` |
| Tabela antiga de Postos | Retirar o molde. Reutilizar `_com_equipe` e a leitura de busca na página única. `app/templates/core/painel_campo.html:46-64`, `app/core/views_painel_campo.py:66-79` |
| Ramo especial de atualização da tabela antiga | Retirar `data-tabela-postos="refaz"` e a correspondente condição do script. A atualização da página de Postos do cadastro permanece necessária. `app/templates/core/painel_campo.html:53`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:239-263`, `app/templates/colaboradores/partials/_postos_tabela.html:12` |
| Quadro Colaboradores | Retirar a seção, inclusão provisória, estado `novos`, `linhaNova`, `incluir`, `sair` e os ramos de arrastar pessoas. `app/templates/core/partials/_supervisores_quadros.html:26-30`, `:68`, `app/templates/core/partials/_supervisores_script.html:27-37`, `:56-70`, `:148-152`, `:262-281`, `:312-330` |
| Busca de colaboradores | Reaproveitar a rota `supervisao_campo_busca`, sua busca e o partial para a escolha de colaborador da conta. `app/core/urls.py:49`, `app/core/views_supervisao_campo.py:80-104` |
| Histórico como tabela principal | Transportar seu conteúdo para a gaveta. Conservar os leitores e o botão PDF. `app/templates/core/painel_campo.html:65-75`, `app/core/views_painel_campo.py:56-63`, `:151-170` |
| Desfazer do Excluir | Retirar a oferta específica. A rota, o escritor e os botões de Desfazer continuam com chamadores nos quadros e na gaveta do posto. `app/core/urls.py:55-56`, `app/templates/core/partials/_supervisores_script.html:288`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:282-283` |

A L-111 exige retirar também os testes exclusivos de caminhos que perderem todos os chamadores de produção. `app/docs/LEIS.md:139`.

### O11. Testes para retirada ou adaptação [nao verificado]

A lista inicial dos testes atingidos é: [nao verificado]

- `app/core/tests/test_supervisao_campo.py:133-176` — quadro Colaboradores, busca, entrada antiga e empresa.
- `app/core/tests/test_supervisao_campo.py:282` — Excluir seguido de Desfazer.
- `app/core/tests/test_smoke_supervisao_campo.py:384-420` — caminhos de inclusão, arrastar, troca e Excluir.
- `app/core/tests/test_smoke_supervisao_campo.py:483-515` — inatividade, inclusão e devolução de pessoas.
- `app/core/tests/test_painel_campo_postos.py:32-119` — provas da tabela substituída, números, busca, permissões e gaveta.
- `app/core/tests/test_painel_campo.py:628-647` — filtros de Postos e Histórico.
- `app/core/tests/test_smoke_painel_campo.py:78-103` — Histórico nas duas cascas.
- `app/core/tests/test_smoke_gaveta_do_posto.py:222-273` — atualização da tela pela gaveta.
- `app/colaboradores/tests/test_porta_posto_supervisor.py:89-110` — afirma expressamente que existe uma única trava, sobre postos. A nova trava exige adaptar essa prova.
- `app/colaboradores/tests/test_ligacao_conta.py:308-343` — desligamento, troca atômica e conta mostrada pela tela.

As provas de gravar postos sem conta precisam receber contas válidas quando estiverem comprovando atomicidade, trilha ou concorrência. Acrescentar a recusa explícita aos casos pertinentes. `app/colaboradores/tests/test_porta_posto_supervisor.py:68-294`.

Há compartilhamento de infraestrutura de testes. `Campo`, `em` e `hora`, de `test_painel_campo`, são importados pelos testes da gaveta e dos quadros. `app/colaboradores/tests/test_gaveta_do_posto.py:17`, `app/core/tests/test_smoke_supervisao_campo.py:17`.

O teste de ponto citado no aval anterior abre o endereço geral sem aba. Continua atendido se a página única conservar essa entrada. `app/ponto/tests/test_o10d_troca_no_navegador.py:145`.

### O12. Proibido, Pronto e rito

Com a correção de D1, os requisitos funcionais cabem nas portas, leitores e componentes existentes.

Há uma condição para a classificação final como mão dupla. Se a L-111 resultar na exclusão de um arquivo utilizado em produção, o juiz classifica o diff como mão única. Apagar esse arquivo também está entre os atos que exigem `!`. `bin/mao_unica.py:285-286`, `CLAUDE.md:163-165`, `CLAUDE.md:193-196`.

A verificação final do Codex, os mutantes, o censo e o opus final estão corretamente previstos pela concorrência. RED antes, volta intermediária e suite inteira continuam obrigatórios. `CLAUDE.md:22-23`, `:150-154`, `:175-178`, `.claude/skills/cura-e-selos/SKILL.md:50-57`.

O Pronto de preservar números deve ser acompanhado pelas provas existentes de fonte única e igualdade entre lista, barra e gaveta. `CLAUDE.md:14-16`, `:29-30`, `app/docs/LEIS-UI.md:12-25`.

## NAO VERIFICADO

- Quantidade atual de contas de gestão livres, discriminada por perfil. O registro de 27 contas é de 24/12 e antecede as ligações posteriores. `app/docs/CORTES.md:1765`. **[nao verificado]**
- Impacto real de zero colaboradores e zero minutos, quantidade atual de postos sem conta e distribuição das quatro causas previstas no item (3). **[nao verificado]**
- O teste manual de 26/12 relatado no aval e o uso real dos endereços antigos fora dos chamadores encontrados na cópia. **[nao verificado]** [nao verificado]
- Texto integral de SUPERVISORES-UMA-LINHA-2612-0020. Há registro resumido em `app/docs/PROMPTS.md:4408` e a implementação correspondente em `app/core/views_supervisao_campo.py:58-61`.
- Estado atual do pouso da LISTA, das demais obras da fila, desempenho da página e comportamento a 1920 e 1366 pixels. **[nao verificado]** [nao verificado]
- Identidade independente do hash da cópia, pois ela não contém metadados Git. **[nao verificado]**

A medição das contas livres exigida antes da construção permanece pendente. Deve entrar no RELATO pela função real `app/colaboradores/services/estrutura.py:310`, com a exclusão de ligações vivas já utilizada em `app/core/views_supervisao_campo.py:72-77`.

_7146 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
