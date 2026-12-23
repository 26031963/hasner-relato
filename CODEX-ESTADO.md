# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 23:06** · publicado em **22/12/2026 23:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 23:06 · sessao 77400c5e5601 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | perguntas de lei 0 | casos vermelhos 34 | proximo: construtor em copia da a16c com E1 curado, volta e verificador verdes | onde: bin/codex_pergunta.sh:860

# ESMERIL-DA-FABRICA — Dossiê e contrato da fatia b

## A. MAPA CURTO

A fatia b fecha duas lacunas do registro do job.

| Peça | Existe na cópia | Falta na fatia b |
|---|---|---|
| Registro durável | Reserva exclusiva, declaração, identidade do processo, transições e veredito terminal. `bin/registro_job.py:259-351` | Consulta pública validada e recuperação apropriada ao job cuja execução observada é o próprio lançador. |
| Wrapper | Motivos, RC do executor, RC entregue, trilhas e projeção da vaga. `bin/codex_pergunta.sh:522-607,856-892,1152-1269` | Registro próprio de todas as tentativas dos cinco papéis, inclusive recusas anteriores à admissão. |
| Prova de espera | O Stop procura um wrapper vivo por `/proc`, argv e ambiente. `bin/hook_stop_fila1.py:867-922` | Ler o registro e comprovar a vida da identidade declarada. |
| Medida | Contagem por tipo, causa e cobertura. `bin/registro_job.py:707-809` | Fechar a unidade de contagem das chamadas Codex e seus vínculos. |

**Confirmação de x_3.** O orquestrador precisa da fatia b. `executa` sozinho pode entregar dois registros com RC 75 e `decisao=retorno`, embora uma chamada tenha sido recusada por `SEM_VAGA` e outra tenha terminado por `LIMITE`. `bin/registro_job.py:402-406,692-700`, `bin/codex_pergunta.sh:762,1223-1232`.

**O que mudou em relação a x_4.**

- Já existem `id_pai`, `boot`, `starttime`, `pgid`, escritor exclusivo e validação de término. `bin/registro_job.py:102-142,259-351`.
- A recuperação já existe, porém exclui registros externos em execução e exige prova sobre o grupo para os demais. `bin/registro_job.py:353-383`.
- O núcleo já separa `decisao`, `veredito` e `evidencia`. A fatia b pode aproveitar esses campos. `bin/registro_job.py:312-332`.
- A escolha de `_prova_censo` permanece correta. O universo dessa pergunta corresponde aos papéis leitura e censo. `bin/hook_stop_fila1.py:863-922`.
- O E1 continua presente na abertura adiada tardia. A pasta pode desaparecer antes de o descendente escrever seu primeiro fato. `bin/registro_job.py:447-462,559-561`.

A ordem autorizada é a16c, fatia b, orquestrador. O início antecipado da construção da b e as condições do seu pouso vêm de `x_1_aval.txt:3-9`. O quadro antigo já identifica a b como etapa 2. `app/docs/CORTES.md:756,762-765,786`.

O hash Git efetivo, a situação das baterias, os pousos em produção e a cura posterior do E1 estão [nao verificado]. A cópia fornecida não disponibiliza metadados Git. Nenhum teste foi executado. Na exploração delegada, duas janelas excederam o limite solicitado, em `bin/registro_job.py:1-145,253-425`.

## B. SAÍDAS DO WRAPPER

Convenções da tabela:

- **C** representa o papel construtor.
- **L4** representa leitura, censo, verificador e sonda.
- **Bruto** é o RC observado do executor Codex. `∅` significa que esse RC não existe ou não foi observado.
- **Motivo** é o literal usado pelo wrapper hoje. Nos L4, o décimo campo da linha `fim` é ausente e normalmente inexiste `CODEX_RESULTADO`. `bin/codex_pergunta.sh:531-535,856-859,873,889`.
- Os RCs abaixo correspondem ao ramo de saída. O trap posterior pode alterá-los conforme as últimas linhas da tabela.

### Tabela fechada dos caminhos explícitos

| Papel | Saída ou condição | Arquivo e linha | Bruto | Entregue | Motivo hoje | Momento |
|---|---|---|---:|---:|---|---|
| Todos | Falta argumento de `--sonda`, `--anexo`, `--construtor`, `--encadeia` | `bin/codex_pergunta.sh:118-121` | ∅ | 2 | nenhum | Antes de validar obra/papel |
| Todos | Quantidade de argumentos inválida | `bin/codex_pergunta.sh:125` | ∅ | 2 | nenhum, stderr `uso:` | Antes da validação |
| Todos | Pergunta ilegível ou caminho irresolúvel | `bin/codex_pergunta.sh:127,130` | ∅ | 2 | nenhum, `pergunta ilegivel` ou `pergunta sem caminho resolvido` | Antes da validação |
| Todos | Repo vivo ilegível | `bin/codex_pergunta.sh:134` | ∅ | 2 | nenhum, `repo vivo ilegivel` | Antes da validação |
| Todos | Resposta com nome reservado das vagas e pausas | `bin/codex_pergunta.sh:141-142` | ∅ | 2 | nenhum, `resposta com nome reservado` | Antes da validação |
| Todos | Hash inválido | `bin/codex_pergunta.sh:143` | ∅ | 2 | nenhum, `hash invalido` | Antes da validação |
| Todos | Obra ausente ou papel inválido | `bin/codex_pergunta.sh:145-148` | ∅ | 2 | nenhum, `CODEX_OBRA obrigatoria` ou `CODEX_PAPEL obrigatorio` | Na validação |
| Todos | `--encadeia` incompatível com papel ou flag | `bin/codex_pergunta.sh:150` | ∅ | 2 | nenhum | Antes da vaga |
| Todos | Papel sem teto ou timeout inválido | `bin/codex_pergunta.sh:162-164` | ∅ | 2 | nenhum. Papel sem teto é ramo defensivo após a validação | Antes da vaga |
| Todos | Sonda/anexo ilegível ou irresolúvel | `bin/codex_pergunta.sh:166-169` | ∅ | 2 | nenhum | Antes da vaga |
| Todos | Saída reservada ao opus final ou fronteira indeterminada | `bin/codex_pergunta.sh:191` | ∅ | 2 | nenhum | Antes da vaga |
| L4 | Raiz de logs, LOGD, resposta, diretório, symlink ou nome recusado | `bin/codex_pergunta.sh:232-257` | ∅ | 2 | `PRE_CHECK` internamente, stderr `<papel>: ... (rc 2; Codex nao chamado)`, nenhum marcador | Antes das travas |
| C e L4 com flag construtor indevida | Combinação papel/flag inválida, sonda no construtor, obra inválida | `bin/codex_pergunta.sh:541-611` | ∅ | 2 | `PRE_CHECK` | Antes da vaga |
| C | Topologia, configuração de N, universo ou prazo da meta inválidos | `bin/codex_pergunta.sh:612-624` | ∅ | 2 | `PRE_CHECK` | Antes da vaga |
| C | Pausa já presente | `bin/codex_pergunta.sh:626` | ∅ | 75 | `PAUSADO` | Antes da vaga |
| C | Fronteira das saídas ou declaração de cadeia recusada | `bin/codex_pergunta.sh:628-644` | ∅ | 2 | `PRE_CHECK` | Antes da vaga |
| C | WT inválida, identidade Git divergente, CENSO recusado | `bin/codex_pergunta.sh:700-729` | ∅ | 2 | `PRE_CHECK` | Antes da vaga |
| C | Provisionamento, symlink, abertura de meta ou geração de pausa inválidos | `bin/codex_pergunta.sh:735-744,750` | ∅ | 2 | `PRE_CHECK` | Antes da vaga |
| C | Meta ocupada até o prazo | `bin/codex_pergunta.sh:747` | ∅ | 75 | `META_OCUPADA`, ou `PAUSADO` quando a pausa vence | Antes da vaga |
| C | Pausa após esperar a meta | `bin/codex_pergunta.sh:749` | ∅ | 75 | `PAUSADO` | Antes da vaga |
| C | Titular não nasce, não responde ou devolve resposta ilegível | `bin/codex_pergunta.sh:754-768` | ∅ | 2 | `PRE_CHECK` | Admissão, antes da vaga comprovada |
| C | WT já admitida | `bin/codex_pergunta.sh:761` | ∅ | 2 | `MESMA_WT` | Admissão |
| C | Vagas ocupadas | `bin/codex_pergunta.sh:762` | ∅ | 75 | `SEM_VAGA` | Antes da vaga |
| C | N+1 excede N | `bin/codex_pergunta.sh:770` | ∅ | 75 | `SEM_VAGA` | Depois de tomar a vaga, antes da publicação |
| C | Janela, saúde, latência, série ausente ou titular legado | `bin/codex_pergunta.sh:771-795` | ∅ | 2 | `PORTAO` | Depois da vaga |
| C | HEAD divergente ou inventário inicial recusado | `bin/codex_pergunta.sh:796-801` | ∅ | 2 | `PRE_CHECK` | Depois da vaga |
| C | Projeção da vaga ou `abriu` não gravado | `bin/codex_pergunta.sh:804-810` | ∅ | 3 | `FALHA_TRILHA` | Depois da vaga |
| Todos | LOGD não nasce, não abre, muda de destino, colide com resposta ou `chamadas.log` recusado | `bin/codex_pergunta.sh:834-854` | ∅ | 2 | C `PRE_CHECK`; L4 stderr da recusa, nenhum marcador | Depois da vaga C; antes do Codex L4 |
| Todos | `mktemp` ou cópia por hash falha | `bin/codex_pergunta.sh:895,917,931-936,956` | ∅ | 3 | C `FALHA_OPERACIONAL`; L4 `mktemp falhou`, `git archive falhou` ou saída sem motivo | Antes do Codex |
| Todos | Pasta CLAUDE.md ou linha `ini` falha | `bin/codex_pergunta.sh:922-926` | ∅ | 3 | C `FALHA_TRILHA`; L4 diagnóstico `codex: ... (rc 3)` | Antes do Codex |
| Todos, conforme insumos permitidos | Lista de nomes, envelope da sonda ou raspagem recusados | `bin/codex_pergunta.sh:942-951` | ∅ | 4 | C `FALHA_EXECUCAO`; L4 `sem a lista de nomes`, `envelope de leitura falhou` ou `raspagem recusou` | Antes do Codex |
| Todos | Gate/slot quebrado, abertura/descritor/flock ou CPUSET inválido | `bin/codex_pergunta.sh:987-1000,1008,1018,1025-1033,1091` | ∅ | C 2, L4 3 | C `PRE_CHECK`; L4 `codex: ... (rc 3; Codex nao chamado)` | Antes do Codex |
| C | Prazo de gate/slot vencido | `bin/codex_pergunta.sh:1006` | ∅ | 75 | `ESPERA_SLOT` | Depois da vaga |
| C | Pausa enquanto espera gate, slot ou resposta | `bin/codex_pergunta.sh:1010,1026,1055` | ∅ | 75 | `PAUSADO` | Depois da vaga |
| Todos | Trava da resposta não abre ou não recebe o FD | `bin/codex_pergunta.sh:1047-1048` | ∅ | 3 | C `FALHA_OPERACIONAL`; L4 `chamada recusada` | Antes do Codex |
| Todos | Trava da resposta ocupada até TIMEOUT | `bin/codex_pergunta.sh:1056,1059` | ∅ | 3 | C `FALHA_OPERACIONAL`; L4 `trava ... ocupada ha ...s: chamada recusada` | Antes do Codex |
| Todos | JSONL/.err inválidos ou abertura recusada | `bin/codex_pergunta.sh:1067-1073` | ∅ | 2 | C `PRE_CHECK`; L4 diagnóstico da recusa | Antes do Codex |
| C | Sinais antigos `.rc`, `.inventario`, `.recusa` não saem | `bin/codex_pergunta.sh:1076-1077` | ∅ | 3 | `FALHA_TRILHA` | Antes do Codex |
| Todos | `.id` velho não removido | `bin/codex_pergunta.sh:1082` | ∅ | 3 | C `FALHA_OPERACIONAL`; L4 `sidecar velho ... nao removido: chamada recusada` | Antes do Codex |
| C | Meta não abre na autorização | `bin/codex_pergunta.sh:1097` | ∅ | 2 | `PRE_CHECK` | Depois da vaga |
| C | Meta vencida ou pausa na revalidação | `bin/codex_pergunta.sh:1099-1101` | ∅ | 75 | `META_OCUPADA` ou `PAUSADO` | Depois da vaga |
| C | N, CONFERE, WT ou insumo mudou/falhou na revalidação | `bin/codex_pergunta.sh:1103-1118` | ∅ | 2 | `REVALIDACAO` | Depois da vaga |
| C | Projeção não publicou `iniciou` | `bin/codex_pergunta.sh:1119` | ∅ | 3 | `FALHA_TRILHA` | Depois da vaga |
| C | Cadeia, `r.rc` preexistente ou PROXIMO recusado | `bin/codex_pergunta.sh:1128-1134` | ∅ | 2 | `PRE_CHECK` | Antes do Codex |
| C | Transporte de CLAUDE.md ou arquivo argv falha | `bin/codex_pergunta.sh:1138,1142` | ∅ | 3 | `FALHA_OPERACIONAL` | Antes do Codex |
| C | Titular morreu antes de receber GO | `bin/codex_pergunta.sh:1152` | ∅ | 3 | `LEASE_PERDIDA` | Fronteira de nascimento do Codex |
| C | Titular não devolve RC válido | `bin/codex_pergunta.sh:1153-1155` | ∅ | 1 inicialmente | `FALHA_EXECUCAO`, sujeito a inventário/lease | No Codex |
| Todos | Executor verde e resposta válida | `bin/codex_pergunta.sh:1246-1269` | 0 | 0 | C `OK`; L4 `sessao=... rc=0 jsonl=...` | Depois do Codex |
| Todos | Erro reconhecido como limite/indisponibilidade | `bin/codex_pergunta.sh:1223-1232` | b≠0,124 | 75 | `LIMITE`, texto comum `codex: LIMITE (rc=75) -- siga pelo caminho anterior (sonnet), sem esperar nem repetir` | Depois do Codex |
| C | RC bruto 2 ou 75 sem evidência de limite | `bin/codex_pergunta.sh:1237-1239` | 2/75 | 1 | `FALHA_EXECUCAO` | Depois do Codex |
| C | Retorno 124 | `bin/codex_pergunta.sh:1237-1241` | 124 | 124 | `TIMEOUT` | No Codex |
| L4 | Retorno 124 | `bin/codex_pergunta.sh:1158-1160,1223,1268-1269` | 124 | 124 | nenhum, `sessao=... rc=124 jsonl=...` | No Codex |
| C | Demais retornos vermelhos | `bin/codex_pergunta.sh:1241` | b | b | `FALHA_EXECUCAO` | No Codex |
| L4 | Demais retornos vermelhos, inclusive 2 e 75 sem limite reconhecido | `bin/codex_pergunta.sh:1158-1160,1237-1242,1268-1269` | b | b | nenhum, `sessao=... rc=... jsonl=...` | No Codex |
| C | Prova de vida perdida após o executor/inventário | `bin/codex_pergunta.sh:1205-1214,1221` | b ou ∅ | 3 | `LEASE_PERDIDA` | Depois do Codex |
| C | Inventário proibido ou falho | `bin/codex_pergunta.sh:1194-1214,1221` | b ou ∅ | 3 | `INVENTARIO` | Depois do Codex |
| Todos | Promoção, inventário/recusa, `limite.log`, resposta verde ausente ou `.id` falhou | `bin/codex_pergunta.sh:1164-1178,1187-1201,1222,1228-1229,1250-1257` | b ou ∅ | 3 | C `FALHA_TRILHA`; L4 stderr `codex: ... (rc 3)` | Depois do Codex |
| C | `--encadeia` não arma após RC 0 | `bin/codex_pergunta.sh:1262-1265` | 0 | 0 | `OK`, com aviso `construtor: --encadeia NAO armou` | Depois do Codex |
| C | TERM/INT/HUP, após instalação do tratador | `bin/codex_pergunta.sh:548-552,561-567` | b se colhido, senão ∅ | 143/130/129 | `SINAL` | Antes/depois da vaga ou no Codex |
| Todos | Sinal fatal fora do tratador anterior | `bin/codex_pergunta.sh:111,548-552,892` | ∅ ou b observado | Conforme status observado pelo chamador | nenhum motivo de sinal garantido | Qualquer fase |
| Todos | KILL do wrapper | `bin/codex_pergunta.sh:548-552,607,892` | ∅ ou fato previamente observado | 137, se colhido pelo supervisor | nenhum, o trap não executa | Qualquer fase |
| C | Falha no fecho de vagas.log/projeção | `bin/codex_pergunta.sh:574-605` | preservado | 0→3, demais preservados | `FALHA_TRILHA` na conversão | Trap de saída |
| C | Lease perdida no fecho, GO entregue e RC<128 | `bin/codex_pergunta.sh:581-584` | preservado | 3 | `LEASE_PERDIDA` | Trap de saída |
| Todos | Falha na linha `fim` | `bin/codex_pergunta.sh:873-876` | preservado | qualquer RC→3 | C `FALHA_TRILHA`; L4 `linha fim do chamadas.log nao gravada (rc 3)` | Trap de saída |
| C | Abertura, escrita ou rename do `.rc` falha | `bin/codex_pergunta.sh:867-884` | preservado | qualquer RC→3 | `FALHA_TRILHA` | Trap de saída |

A derivação final ainda tem os literais defensivos `PRE_CHECK`, `FALHA_OPERACIONAL`, `SEM_MOTIVO`, `TIMEOUT` e `FALHA_EXECUCAO`, pela tabela de RC de `_motivo`. `bin/codex_pergunta.sh:529-533`.

**Bordas da tabela.**

- `_fim_cons` é instalado antes da validação da combinação papel/flag. Assim, uma chamada com papel L4 e flag `--construtor` indevida pode emitir `CODEX_RESULTADO` por esse trap inicial. `bin/codex_pergunta.sh:541,606-609`.
- Erros não tratados do próprio Bash, falhas de comandos sem conferência e sinais fora dos traps não possuem uma tabela própria de motivos. Sua incidência e o RC concreto de cada interrupção estão [nao verificado]. `bin/codex_pergunta.sh:111,548-552,607,892`.
- O construtor usa `timeout -k 30`, os L4 usam `timeout` sem essa escalada explícita. Os tetos são 1929, 657 e 1179 segundos, respectivamente construtor, verificador e grupo leitura/censo/sonda. `bin/codex_pergunta.sh:151-165,1143-1160`.

## C. ESCRITA

### 1. Nascimento e fechamento

**Escolha técnica:** a unidade registrada pela porta é a tentativa do wrapper, desde sua entrada. O processo cuja vida interessa ao Stop é o wrapper, inclusive quando espera uma trava. O Codex CLI é seu executor subordinado. `bin/hook_stop_fila1.py:867-908`, `bin/codex_pergunta.sh:1000-1059,1152-1160`.

O registro deve nascer no começo do wrapper, antes das operações que podem bloquear e antes da primeira recusa de admissão. Instalar uma guarda de saída inicial antes de `bin/codex_pergunta.sh:118`. O parser existente fornece a declaração segura. Se sair durante o parser, a guarda inicial registra a tentativa recusada e fecha com o RC 2, sem fabricar nascimento do Codex. `bin/codex_pergunta.sh:112-150`, `bin/registro_job.py:259-310,386-425`.

O núcleo deverá aceitar ausência explícita de procedência representável. Atualmente exige `obra` e `tipo` como rótulos, ao passo que o wrapper L4 aceita qualquer obra não vazia. Uma chamada inválida ou uma obra sem representação segura precisa deixar registro, preservando o significado da ausência e o RC original. `bin/registro_job.py:201-224,232-235,259-269`, `bin/codex_pergunta.sh:145-148`.

Toda recusa da tabela B anterior ao Codex deve terminar com `rc_executor=null`, inclusive `SEM_VAGA`, `PRE_CHECK`, `PORTAO` e `ESPERA_SLOT`. `bin/codex_pergunta.sh:193,535,762-795,1006`, `app/docs/CORTES.md:756`.

KILL anterior à primeira publicação e armazenamento indisponível podem deixar tentativa descoberta. O contrato anterior já determina que falha de registro não derruba o job e conta como descoberta. `app/docs/RELATO.md:11615-11620`.

### 2. Campo que recebe o motivo

Usar **`decisao`**, já existente.

`bin/registro_job.py:312-323` recebe a decisão textual, validada por `_rotulo` em `bin/registro_job.py:232-235` segundo `[A-Za-z0-9_.-]{1,160}`. Todos os motivos de máquina da tabela B cabem nessa representação.

`veredito` permanece o enum `verde`, `CODIGO`, `AMBIENTE`, `SUPERADO`, `SEM CAUSA`. `bin/registro_job.py:20,312-320`.

O núcleo precisa de três extensões mecânicas.

1. Consulta validada de registros, reaproveitando `_le` e `vida`. `bin/registro_job.py:127-142,201-224`.
2. Identidade de origem verificável, com raiz e UID, e declaração explícita de ausência para entradas inválidas. `bin/registro_job.py:259-269`.
3. Recuperação genérica de uma porta cuja execução observada é o próprio processo lançador. O atual `externo=True` impede essa recuperação. Apenas trocar para `externo=False` também deixa a dependência do grupo inteiro. `bin/registro_job.py:353-396`.

A função `_resultado` já recebe o texto sem precisar conhecer seu significado. A tabela de motivos continua em `bin/codex_pergunta.sh:522-535`.

### 3. Quem classifica e qual evidência leva

O wrapper fornece motivo, veredito e referência ao fato que presenciou. O núcleo valida e publica a declaração terminal. `app/docs/CORTES.md:756`, `bin/registro_job.py:312-351`.

| Motivo literal ou ramo | Veredito contratado | Evidência |
|---|---|---|
| `OK` | `verde` quando RC efetivamente entregue é 0 | Resposta promovida, `.id` e ramo final. `bin/codex_pergunta.sh:1250-1269` |
| `SEM_VAGA`, `META_OCUPADA`, `MESMA_WT`, `ESPERA_SLOT` | `AMBIENTE` | Ramo real da recusa do recurso. `bin/codex_pergunta.sh:747,761-770,1006` |
| `PAUSADO` | `AMBIENTE`, como indisponibilidade temporária que preserva a vez | Predicado de pausa ou geração. `bin/codex_pergunta.sh:523-526,539-540,749,1101` |
| `PORTAO` | `AMBIENTE` | Subcausa observada de janela, saúde, latência, série ou legado. `bin/codex_pergunta.sh:771-795` |
| `LIMITE` | `AMBIENTE` | Evento de erro/stderr reconhecido pelo ramo atual e referência ao recibo. `bin/codex_pergunta.sh:1223-1232` |
| `LEASE_PERDIDA` | `AMBIENTE` | GO sem titular, prova VIVO sem SIM ou falha no fecho. `bin/codex_pergunta.sh:581-584,1152,1205-1214` |
| `PRE_CHECK`, `REVALIDACAO` | `AMBIENTE` quando o ramo demonstra indisponibilidade operacional. `CODIGO` quando demonstra violação concreta de código. Demais `SEM CAUSA` | Predicado específico que recusou. `bin/codex_pergunta.sh:193,612-624,729,796-801,1103-1118` |
| `INVENTARIO` | `CODIGO` com alteração proibida comprovada e lease própria viva. `AMBIENTE` com falha operacional comprovada. Demais `SEM CAUSA` | Inventário e `.recusa` desta tentativa. `bin/codex_pergunta.sh:1194-1214` |
| `FALHA_TRILHA` | `AMBIENTE` quando há prova da falha de E/S | Ramo da escrita, promoção ou fecho que falhou. `bin/codex_pergunta.sh:195,808-810,867-884` |
| `FALHA_OPERACIONAL` | `AMBIENTE` quando há prova da falha operacional, inclusive trava vencida. Demais `SEM CAUSA` | Ramo específico. `bin/codex_pergunta.sh:531,917,1047-1059,1138-1142` |
| `TIMEOUT` | `AMBIENTE` com vencimento comprovado. RC 124 isolado fica `SEM CAUSA`, preservando o motivo declarado | Prazo efetivo e retorno observado. `bin/codex_pergunta.sh:1143-1160,1240` |
| `SINAL` | `AMBIENTE` com interrupção operacional demonstrada, `SUPERADO` com cancelamento explícito comprovado, demais `SEM CAUSA` | Sinal recebido ou recibo do observador. `bin/codex_pergunta.sh:551-552,561-567` |
| `FALHA_EXECUCAO`, `SEM_MOTIVO` | `SEM CAUSA` para retorno genérico | RC bruto e ramo. `bin/codex_pergunta.sh:531,1237-1242` |
| Raspagem recusada | `AMBIENTE` com a falha concreta do insumo/envelope/raspador | Referência ao ramo, sem reproduzir o dado bruto. `bin/codex_pergunta.sh:942-951` |
| Morte sem recibo recuperável | `SEM CAUSA` | Identidade e prova de morte. RCs desconhecidos permanecem nulos. `bin/registro_job.py:127-142,366-380` |

Nenhum ramo atual do wrapper comprova por si uma decisão explícita de superação da tentativa. A pausa preserva a vez. Portanto, `SUPERADO` exige fato documentado que o justifi

[truncado em 20000 de 66606 caracteres]

## 22/12 23:05 · sessao 348d73acae15 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho | proximo: sessão executar selo com Django e mutantes | onde: app/chamados/veredito_lavrado.py:90

## Cura

Q1 e Q2 implementadas nos dois arquivos autorizados.

- `app/ponto/services/espelho.py:396` — eliminada `alimentacao`. A autoridade recebe sempre `dias_das_batidas` por nome.
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:79` — exige o mapa `{}`.
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:104` — exige `dias_das_batidas=None`.
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:412` — exige `{1: DIA}`.

Os mapas correspondem exatamente às respostas do dublê em `app/chamados/tests/e3_lu3_apoio.py:82,113`.

## Verificação

O selo inteiro foi executado nas duas versões.

| Resultado | BASE | Após a cura |
|---|---:|---:|
| Testes executados | 33 | 33 | [nao verificado]
| Falhas de asserção | 2 | 0 |
| Erros, incluindo subtestes | 37 | 37 |

Na BASE, a linha 79 falhava para ambos os valores de `minutos`, pois a autoridade recebia `dias_das_batidas={}`.

Após a cura, as asserções das linhas 79 e 104 passaram. A chamada exigida pela linha 412 foi confirmada em sonda isolada. O teste completo dessa linha permanece [nao verificado], bloqueado na linha 399. [nao verificado]

Os 37 erros após a cura decorrem da ausência de `django.db` e `django.template` (`app/chamados/veredito_lavrado.py:90`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:722`).

Q3 respeitada. O diff contém exclusivamente a chamada da autoridade e as três asserções autorizadas. Nenhuma outra falha de asserção foi observada nos testes que chegaram a executá-las. [nao verificado]

## RED-CERTO

Com as asserções atualizadas e Q1 ainda ausente, a linha 104 falhou porque a chamada omitia o argumento esperado. Com Q1 aplicada, passou. [nao verificado]

**Mutante de Q1:** restaurar o dicionário condicional `alimentacao` e a chamada com `**alimentacao` da BASE. Esse mutante reproduz o RED observado em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:104`.

## Mutantes do construtor D3

M1 e M2 conservam seus contextos. M3 e M4 têm suas posições atualizadas pela redução de uma linha em Q1.

**M1 — Calendário omite o mapa.** Deve morrer na contagem de cargas (`app/colaboradores/tests/test_calendario_le_dia_pago.py:315`).

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -786,6 +786,4 @@
                 sobras_por_data=sobras_por_data, turnos=turnos_calendario,
                 medir_abertos=_medir_abertos, com_recortes_he=bool(fora_map),
-                # A apuração considera o histórico inteiro, inclusive as marcas depois de agora.
-                dias_das_batidas=_carga.dia_das_batidas(colaborador),
             )
             if _medir_abertos:
```

**M2 — Calendário corta em agora.** Deve morrer pela ausência da PK da saída futura (`app/colaboradores/tests/test_calendario_le_dia_pago.py:317`).

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -787,5 +787,5 @@
                 medir_abertos=_medir_abertos, com_recortes_he=bool(fora_map),
                 # A apuração considera o histórico inteiro, inclusive as marcas depois de agora.
-                dias_das_batidas=_carga.dia_das_batidas(colaborador),
+                dias_das_batidas=_carga.dia_das_batidas(colaborador, ate=agora),
             )
             if _medir_abertos:
```

**M3 — Autoridade ignora mapa recebido.** Deve morrer na contagem de cargas (`app/colaboradores/tests/test_calendario_le_dia_pago.py:315`).

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1229,6 +1229,5 @@
             return ultimas_batidas_apuraveis([colaborador.pk]).get(colaborador.pk)

-        if dias_das_batidas is None:
-            dias_das_batidas = _dia_das_batidas(colaborador, ini, fim) if batidas else {}
+        dias_das_batidas = _dia_das_batidas(colaborador, ini, fim) if batidas else {}
         _ap = _apurar_por_fatia(colaborador, ini, fim, batidas, _escalas, _celulas, _montar_motor,
                                 competencia=competencia, celulas_da_geometria=_celulas_da_geometria,
```

**M4 — Autoridade usa mapa vazio quando omitido.** Deve morrer na cobrança da consulta ao juiz (`app/colaboradores/tests/test_calendario_le_dia_pago.py:325`).

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1230,5 +1230,5 @@

         if dias_das_batidas is None:
-            dias_das_batidas = _dia_das_batidas(colaborador, ini, fim) if batidas else {}
+            dias_das_batidas = {}
         _ap = _apurar_por_fatia(colaborador, ini, fim, batidas, _escalas, _celulas, _montar_motor,
                                 competencia=competencia, celulas_da_geometria=_celulas_da_geometria,
```

Diferenças geradas sobre o código final, com sintaxe conferida. Execução dos quatro mutantes, suite ORM, teto 55 e minutos do caso de origem [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/espelho.py:1231, testemunha=app/colaboradores/services/calendario.py:789, RED=app/ponto/tests/test_razao_sobra_c11_sem_banco.py:104, quem-mais-le=app/ponto/services/espelho.py:396, juizes novos=0, padrao=Single Source of Truth.

## 22/12 23:03 · sessao 82f68e08093d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: cura do E1 na mesma volta da a16c, observados os portoes vigentes | onde: app/docs/CORTES.md:1316

### 1. Divergência anterior — SANADA

- `app/docs/CORTES.md:973`: “Verde: verificador, inteira, opus final, pouso e etapa 2 do runner.”
- `app/docs/RELATO.md:1114`: “A conferencia so reprovou a outra ordem, que a leitura descartou; o ponto fica sem efeito”.
- `app/docs/CORTES.md:1333`: “A ordem de pouso segue: a16c, fatia b, orquestrador”.

**VERDE.** A ordem fixada coincide integralmente com o corte posterior. [nao verificado]

### 2. Cura do E1 — AUTORIZADA

- `app/docs/CORTES.md:1316`: “Se nao, a cura entra na mesma volta da a16c, antes do verificador.”
- `CLAUDE.md:153`: “vermelho volta ao construtor sem gastar verificador”.
- `app/docs/CORTES.md:803`: “excecao a moratoria de ferramenta so para esta fatia”.
- `app/docs/RELATO.md:1140`: “merge db9691d81, 7 arquivos, deploy ok 22:55:16”.

A condição de pouso da PROVA-POR-ENTRADA foi cumprida. A cura cabe no aval vigente. [nao verificado]

**A abertura imediata permanece sujeita a dois portões:**

- `app/docs/CORTES.md:1334`: “abrir Codex na VM com bateria de host rodando ou na fila” está proibido. O RELATO registra às 22:58 a `host_dois` armada (`app/docs/RELATO.md:1144`). Seu estado atual está [nao verificado].
- `CLAUDE.md:239-241` exige, quando aplicável o AVAL-CONFERIDO, “reconferencia verde com prova da chamada real do Codex pelo wrapper e recibo valido pelo escritor existente”. O recibo exigível para a abertura está [nao verificado]. O código cobra o aval mais recente aplicável à obra (`bin/disjuntor.py:3775-3783`).

### 3. Demais itens — VERDES

- Codex leitura autorizado especificamente pelo corte Ronald (`CLAUDE.md:214`, `app/docs/CORTES.md:1316-1317`).
- Reescrita do RUNNER cumprida conforme registro literal “RUNNER.md reescrito” (`app/docs/RELATO.md:1115`), atendendo ao item (7) (`app/docs/CORTES.md:974`).
- Precedência preservada por “tirar a vez dos pousos encadeados de hoje; mudar a ordem viva” constarem expressamente do proibido (`app/docs/CORTES.md:1319`).

**Fila:** corrigir a referência do item (6) da PROVA-POR-ENTRADA para `app/docs/CORTES.md:973`. Identidade da árvore a16c, teto específico, recibos e implementação da dispensa do leitor v12.2 [nao verificado].

**Conclusão:** nenhuma divergência normativa remanescente no aval. A largada efetiva depende dos portões acima.

## 22/12 23:01 · sessao 6a9170b300dd · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho | proximo: conferir e autorizar ajuste das asserções fora de ARQUIVOS | onde: app/ponto/tests/test_razao_sobra_c11_sem_banco.py:79

**OBRA DIA-DA-BATIDA-JUIZ-UNICO — causa D**

### CURA

Implementada nos três arquivos autorizados.

- P1: as duas portas recebem `dias_das_batidas=None` por nome, preservando a consulta ao juiz quando o mapa é omitido (`app/ponto/services/espelho.py:390`, `:1032`, `:1232`).
- P2: o calendário entrega `_carga.dia_das_batidas(colaborador)` sem corte temporal (`app/colaboradores/services/calendario.py:789`).
- P4: teto 55 preservado (`app/core/tests/test_selo_performance.py:260`). Medição após a cura [não verificado].

### P3 — Prova da equivalência

Para o mesmo estado das marcas e do cadastro:

1. A carga cobre `[data_ini, data_fim]`, enquanto a apuração termina em `min(fim, hoje)` (`app/colaboradores/services/calendario.py:429`, `app/ponto/services/espelho.py:394`).
2. A apuração carrega marcas com margem de um dia de cada lado. O juiz apresenta PKs com margem de dois dias à esquerda e um à direita. Portanto, toda PK carregada pela apuração está contida na janela de apresentação da carga (`app/ponto/janelas.py:12-19`, `app/ponto/turnos.py:1848-1861`, `app/ponto/services/espelho.py:1082-1083`).
3. Ambos recebem o histórico apurável inteiro, na ordem de instante e PK. A janela solicitada apenas recorta a apresentação depois do julgamento (`app/colaboradores/services/calendario.py:440-444`, `app/ponto/turnos.py:3170-3180`, `:3200-3247`).
4. A carga contém todos os vínculos do colaborador. O juiz singular carrega os candidatos da extensão histórica e as geradoras das células. Ambos chegam à mesma autoridade de vigência e às mesmas geradoras. O desempate possui unicidade por colaborador e data de início (`app/ponto/turnos.py:3333-3345`, `:3228-3239`, `app/escala/alimentacao.py:150-162`, `:283-298`, `app/escala/models.py:1151`).

Assim, sob essas condições, o recorte maior conserva a resposta de cada PK da apuração.

### RED-CERTO

Teste escrito antes da cura em `app/colaboradores/tests/test_calendario_le_dia_pago.py:255`.

O caso congela o relógio às 22h, com entrada às 19h e saída às 07h do dia seguinte, pela rota real do calendário.

| Cobrança | BASE esperada |
|---|---|
| Uma carga histórica efetiva | Vermelho: 2 cargas |
| Igualdade do mapa por PK, inclusive saída futura | Verde | [nao verificado]
| Porta chamada sem mapa consulta o juiz | Verde | [nao verificado]

Resultados ORM na BASE e após a cura [não verificado]. As cobranças estão nas linhas `314-327` do teste. [nao verificado]

### MUTANTES

**M1 — Calendário omite o mapa.** Deve morrer na contagem de cargas.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -786,6 +786,4 @@
                 sobras_por_data=sobras_por_data, turnos=turnos_calendario,
                 medir_abertos=_medir_abertos, com_recortes_he=bool(fora_map),
-                # A apuração considera o histórico inteiro, inclusive as marcas depois de agora.
-                dias_das_batidas=_carga.dia_das_batidas(colaborador),
             )
             if _medir_abertos:
```

**M2 — Calendário corta em agora.** Deve morrer pela ausência da PK da saída futura.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -787,5 +787,5 @@
                 medir_abertos=_medir_abertos, com_recortes_he=bool(fora_map),
                 # A apuração considera o histórico inteiro, inclusive as marcas depois de agora.
-                dias_das_batidas=_carga.dia_das_batidas(colaborador),
+                dias_das_batidas=_carga.dia_das_batidas(colaborador, ate=agora),
             )
             if _medir_abertos:
```

**M3 — Autoridade ignora mapa recebido.** Deve morrer na contagem de cargas.

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1230,6 +1230,5 @@
             return ultimas_batidas_apuraveis([colaborador.pk]).get(colaborador.pk)

-        if dias_das_batidas is None:
-            dias_das_batidas = _dia_das_batidas(colaborador, ini, fim) if batidas else {}
+        dias_das_batidas = _dia_das_batidas(colaborador, ini, fim) if batidas else {}
         _ap = _apurar_por_fatia(colaborador, ini, fim, batidas, _escalas, _celulas, _montar_motor,
                                 competencia=competencia, celulas_da_geometria=_celulas_da_geometria,
```

**M4 — Autoridade usa mapa vazio quando omitido.** Deve morrer na cobrança da consulta ao juiz.

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1231,5 +1231,5 @@

         if dias_das_batidas is None:
-            dias_das_batidas = _dia_das_batidas(colaborador, ini, fim) if batidas else {}
+            dias_das_batidas = {}
         _ap = _apurar_por_fatia(colaborador, ini, fim, batidas, _escalas, _celulas, _montar_motor,
                                 competencia=competencia, celulas_da_geometria=_celulas_da_geometria,
```

Execução dos quatro mutantes pela sessão [não verificado].

### BLOQUEIO FORA DE ARQUIVOS

Confirmei uma incompatibilidade executando o selo sem banco. A asserção em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:79` passa na BASE e falha após a cura porque exige a chamada sem `dias_das_batidas`. A asserção da linha 412 exige igualmente a assinatura anterior. Sua execução ficou bloqueada pela ausência de Django.

Ambas permanecem fora do escopo autorizado.

### P5 — Espelho

Confirmada a duplicidade existente. A tela chama `autoridade_do_periodo` e depois `montar_dias`, que consulta novamente o juiz (`app/ponto/services/espelho.py:1313`, `:1334`, `:486`).

### ENTREGA

Seis testes existentes sem banco passaram. A sintaxe dos três arquivos alterados e `git diff --check` passaram. Suite ORM, teto 55 e caso de origem após a cura [não verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/espelho.py:1232, testemunha=app/colaboradores/services/calendario.py:789, RED=app/colaboradores/tests/test_calendario_le_dia_pago.py:255, quem-mais-le=app/ponto/services/espelho.py:486, juizes novos=0, padrao=Single Source of Truth.

## 22/12 23:00 · sessao f1776c23bed2 · - · - · origem=Ronald (tmux)

### B. Saídas do wrapper

Referências de linha desta tabela: `bin/codex_pergunta.sh`. C = construtor. L = leitura, censo, verificador e sonda. O bruto é ausente até existir retorno observável do executor.

| Saída | Linhas | Bruto → entregue | Motivo atual | Fase |
|---|---|---|---|---|
| Argumentos, pergunta, repo, nomes reservados, hash, obra e papel inválidos | 118–148 | — → 2 | nenhum | Antes da validação |
| Encadeamento, teto, timeout, sonda, anexos ou fronteira final inválidos | 150–191 | — → 2 | nenhum | Antes da vaga, antes dos traps |
| Saídas fora da raiz, pasta ou sidecar inválidos em L | 234–257 | — → 2 | nenhum marcador | Antes da vaga |
| Flags incompatíveis, obra, configuração, cadeia, worktree, censo, provisão ou titular inválidos | 608–624,628–644,700–768 | — → 2 | `PRE_CHECK` | Antes da vaga |
| Pausa | 626,747,749 | — → 75 | `PAUSADO` | Antes da vaga |
| Meta ocupada | 747 | — → 75 | `META_OCUPADA` | Antes da vaga |
| WT já admitida | 761 | — → 2 | `MESMA_WT` | Antes da vaga |
| Vaga indisponível | 762 | — → 75 | `SEM_VAGA` | Antes da vaga |
| N+1, após concessão kernel | 770 | — → 75 | `SEM_VAGA` | Após vaga |
| Portão de janela/health/legado | 771–795 | — → 2 | `PORTAO` | Após vaga |
| Base velha/inventário inicial sujo | 796–801 | — → 2 | `PRE_CHECK` | Após vaga |
| Projeção da vaga ou `vagas.log` não publicado | 808,810 | — → 3 | `FALHA_TRILHA` | Após vaga | [nao verificado]
| Diretório e trilha do LOGD inválidos | 834–854 | — → 2 | C `PRE_CHECK`, L nenhum | C após vaga |
| Temporários, cópia e cabeçalho não produzidos | 917,931–936,956 | — → 3 | C `FALHA_OPERACIONAL`, L nenhum | Antes do executor |
| Pasta CLAUDE.md/linha ini | 922,926 | — → 3 | C `FALHA_TRILHA`, L nenhum | Antes do executor |
| Lista de nomes, envelope ou raspagem recusados | 942,946,951 | — → 4 | C `FALHA_EXECUCAO`, L diagnóstico humano literal | Antes do executor |
| Trava gate/slot quebrada ou CPUSET inválido | 987–1000,1008,1018,1025,1029,1033,1091 | — → C 2/L 3 | C `PRE_CHECK`, L nenhum | Antes do executor |
| Espera gate/slot vencida | 1006 | — → 75 | `ESPERA_SLOT` | Após vaga |
| Pausa esperando gate/slot/resposta | 1010,1026,1055 | — → 75 | `PAUSADO` | Após vaga |
| Trava resposta não abre/ocupada | 1047–1059 | — → 3 | C `FALHA_OPERACIONAL`, L nenhum | Antes do executor |
| JSONL inválido/não abre | 1067–1073 | — → 2 | C `PRE_CHECK`, L nenhum | Antes do executor |
| Sinais velhos/ID antigo não removidos | 1077,1082 | — → 3 | C `FALHA_TRILHA`/`FALHA_OPERACIONAL`, L nenhum | Antes do executor |
| Meta na autorização | 1097–1101 | — → 2/75 | `PRE_CHECK`, `PAUSADO`, `META_OCUPADA` | Após vaga |
| N, titular, lease, WT ou insumo mudaram | 1103–1118 | — → 2 | `REVALIDACAO` | Após vaga |
| Publicação do iniciou falhou | 1119 | — → 3 | `FALHA_TRILHA` | Após vaga |
| Cadeia não pronta | 1128,1132,1134 | — → 2 | `PRE_CHECK` | Após vaga |
| CLAUDE.md/argv temporário | 1138,1142 | — → 3 | `FALHA_OPERACIONAL` | Após vaga |
| Pipe GO quebrado | 1152 | — → 3 | `LEASE_PERDIDA` | Partida não comprovada |
| Titular não devolve RC | 1153–1155 | — → 1 sintético, sujeito aos demais juízos | `FALHA_EXECUCAO` se chegar à normalização | Executor |
| Promoção/inventário/recusa não gravados | 1164–1176,1187–1194,1201,1222 | Qualquer → 3 | C `FALHA_TRILHA`, L nenhum | Após executor |
| Lease perdida | 1205–1207,1221 | Qualquer → 3 | `LEASE_PERDIDA` | Após executor |
| Inventário recusado | 1208–1214,1221 | Qualquer → 3 | `INVENTARIO` | Após executor |
| Limite reconhecido | 1223–1232 | ≠0,≠124 → 75 | `LIMITE` também explícito em stderr dos quatro outros papéis | Após executor |
| Escrita de `limite.log` falha | 1228–1229 | ≠0,≠124 → 3 | C `FALHA_TRILHA`, L nenhum | Após executor |
| RC bruto 2/75 sem limite | 1237–1239 | 2/75 → 1 C, inalterado L | C `FALHA_EXECUCAO`, L nenhum | Após executor |
| Timeout | 1240,1158–1160 | 124 → 124 | C `TIMEOUT`, L nenhum | Executor |
| Outros RCs vermelhos | 1241 | bruto → bruto | C `FALHA_EXECUCAO`, L nenhum | Após executor |
| RC zero sem resposta/ID de chamada | 1250–1257 | 0 → 3 | C `FALHA_TRILHA`, L nenhum | Após executor |
| Encadeia não armou | 1262–1266 | 0 → 0 | Aviso `--encadeia NAO armou`, C `OK` | Após executor |
| Sucesso | 1268–1269 | 0 → 0 | C `OK`, L nenhum | Após executor |
| TERM/INT/HUP C | 548–552,561–567 | observado se disponível → 143/130/129 | `SINAL` | Desde trap C |
| Sinal anterior ao trap C ou papel L | 111,548–552,892,1158 | [nao verificado] | nenhum marcador próprio | Qualquer fase |
| KILL wrapper | 548–552,607,892 | RC bruto ausente ou desconhecido, observador externo pode colher 137 | nenhum | Qualquer fase |
| Fecho da vaga falha | 574,584,602,605 | anterior 0 → 3 | `FALHA_TRILHA` | EXIT C |
| Vida titular perdida no fecho | 582–583 | GO=1 e anterior <128 → 3 | `LEASE_PERDIDA` | EXIT C |
| .rc não abre, linha fim ou .rc não gravados | 868–883 | qualquer anterior → 3 | C `FALHA_TRILHA`, L nenhum | EXIT |

A linha 534 é o emissor de `CODEX_RESULTADO`, invocado pelos traps 606 e 889. A exceção é opção `--construtor` passada a outro papel, que entra no trap inicial por 541 e recusa em 608. O décimo campo de `chamadas.log` é opcional e exclusivo do construtor. O motivo pode mudar depois de escrevê-lo, se a publicação do `.rc` falhar. (`bin/codex_pergunta.sh:528–535,541,606–608,873–883,889`)

### C. Escrita e recuperação

- Instalar fecho antes de qualquer recusa. Abrir o registro ordinário após obter identidade e declaração seguras, antes de qualquer espera. A mesma rotina de abertura/fecho deve alcançar as recusas iniciais, inclusive quando obra/papel são ausentes ou inválidos, declarando ausência explícita com valores seguros. O RC bruto permanece ausente. (`bin/codex_pergunta.sh:118–191,257,607,745–749`; `bin/registro_job.py:259–269,386–399`)
- O campo `decisao` já aceita os motivos literais do wrapper. Sua validação é rótulo alfanumérico com `_`, `.`, `-`, de 1 a 160 caracteres. Não introduzir conceitos de política no núcleo. A causa é escolhida pela porta, com referência de evidência. (`bin/registro_job.py:232–250,312–323,402–406,853–857`)
- `verde` quando RC entregue zero. Indisponibilidade, limite reconhecido, lease perdida, pausa preservando vez, portão, trava e falha operacional comprovada são `AMBIENTE`. Recusa de inventário por alteração proibida comprovada é `CODIGO`. Inventário quebrado e `PRE_CHECK`/`REVALIDACAO` exigem a subcausa comprovada. Sinal sem origem, morte sem testemunha e falha genérica são `SEM CAUSA`. `SUPERADO` exige decisão de substituição comprovada. Nenhum ramo atual declara essa decisão. (`bin/codex_pergunta.sh:523–531,626,771–801,1103–1119,1205–1242`)
- RC 124 sozinho permite preservar o motivo literal emitido hoje, mas não demonstra se timeout venceu ou se o comando devolveu aquele inteiro. (`bin/codex_pergunta.sh:1145,1158,1240`)
- Capturar o bruto em 1153–1160. Nunca interpretar o 1 sintético de 1155 como RC observado. Fechar depois dos juízos, das mutações de RC nos traps, da limpeza de `.id` e da devolução dos recursos. Usar o mesmo RC/motivo final de `CODEX_RESULTADO`. (`bin/codex_pergunta.sh:605–607,860–890,1153–1160`)
- Reusar prazo e falha tolerada existentes, sem contaminar saída legada. A reserva+fecho síncronos podem somar tempo mesmo com o teto existente de 1,8 s por operação. Nenhuma espera do registro deve consumir prazo de gate, slot, resposta ou executor, nem prolongar posse de recurso. Falha total de armazenamento implica cobertura incompleta. (`bin/registro_job.py:46–64,386–423,907–910`; `bin/codex_pergunta.sh:151–160,1001–1006`)
- A raiz deve ser a origem canônica do script, fornecida explicitamente ao registro. O Stop exige o wrapper da própria raiz. `REGISTRO_JOB_RAIZ` herdado, repo de vaga e WT de trabalho não podem deslocar a testemunha. (`bin/codex_pergunta.sh:113–114,134–139,232–257,731–732,914,1149,1159`; `bin/registro_job.py:67–74,817,867`; `bin/hook_stop_fila1.py:881`)
- Proteger o namespace `logs/registro_jobs`, incluindo resposta, LOGD e aliases, para impedir colisão com o escritor do registro. A reserva atual cria pais ausentes, portanto deve preservar a recusa por `logs/` ausente do wrapper. (`bin/registro_job.py:73–74,276–278`; `bin/codex_pergunta.sh:234,238–254,834–854`)
- O Python isolado precisa importar `colher_rc` pelo bin canônico do próprio módulo. A publicação depende desse import tardio e de módulos locais transitivos. (`bin/registro_job.py:226–229`; `bin/colher_rc.py:15–16`)
- A cópia admite `R==WT`, pois confere WT contra VIVOR. O registrador tem de fixar seu código e dependências antes de autorizar o executor, evitando recarregar um módulo que o construtor acabou de poder editar. (`bin/codex_pergunta.sh:700–722,1139–1149`)
- Filhos recebem ambiente através da execução direta ou do titular. Construção passa somente descritores da lease pelo titular. Outros papéis fecham descritores das trilhas na chamada, mantendo os locks. Isolar ID de escrita, raiz, descritores, canal e aviso do registro. A autoridade por ancestralidade não constitui isolamento contra um descendente. (`bin/codex_admissao.py:294–296`; `bin/codex_pergunta.sh:1145–1159`; `bin/registro_job.py:111–119,294–296`)
- `abre_porta` marca `rodando` com PID da própria porta antes das esperas. O padrão `externo=True` impede recuperar um rodando morto. Mesmo `externo=False` exige grupo morto e o wrapper pode pertencer ao grupo do shell. A menor extensão é declarar objetivamente o processo local supervisionado para permitir recuperar seu término pela identidade, independentemente da vida de recursos ou grupo alheio. Ausência de testemunha do RC gera `SEM CAUSA`, com RCs desconhecidos. (`bin/registro_job.py:122–142,353–399`)
- `executa` preserva ID de pai em env quando reserva funciona. O filho deve ter seu ID nativo próprio e validar o vínculo na mesma raiz. A unidade da medida é uma tentativa, sem dupla contagem de supervisor e tentativa nativa idêntica. A passagem de ACORDA existe na cópia e remove o ID antes do `lanca.sh`, portanto o vínculo automático não existe. Não inventar elo. (`bin/registro_job.py:259–269,584–700,789–808`; `bin/acorda.py:239–247,266–307`)
- A cobertura atual marca todo `LANCADO` da ACORDA como descoberto e até uma correspondência de `vagas.log` como indeterminada. A medida tem de deixar explícitos esses estados e distinguir os tipos. (`bin/registro_job.py:742–766,789–809`)

O anexo x_3 afirma retirada do registro da passagem ACORDA em outro diff, mas o x_5 fornecido nesta conversa trata apenas de E1 da sombra. Retirada dessa passagem [nao verificado].

Nenhum arquivo alterado. Nenhum teste executado. [nao verificado]

## 22/12 22:58 · sessao a0d99a963675 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: seguir o aval, respeitada a precedencia vigente | onde: app/docs/CORTES.md:1328

1. **PROVA-POR-ENTRADA — confere.** O item (6) determinava “Verde: verificador, inteira, opus final, pouso e etapa 2 do runner” (`app/docs/CORTES.md:973`). O novo aval emenda expressamente o início da etapa 2 e preserva a ordem de pouso (`:1328`). A exigência geral de “pre-requisito pousado” (`.claude/skills/fila-e-dossie/SKILL.md:17`) fica excepcionada nesse ponto. Os demais itens do PROVA-POR-ENTRADA permanecem compatíveis (`app/docs/CORTES.md:968-977`).

2. **ESMERIL-ANDA — confere.** O corte diz “segura-se so o pouso” e, no item (3), “proibido tocar o wrapper, o disjuntor ou o bin/ vivo; a troca so com aval meu” (`app/docs/CORTES.md:785`). A construção em cópia própria, a autorização posterior para gravar no registro e o pouso separado são compatíveis com esses limites (`:803`, `:1330-1334`).

3. **RUNNER-REGISTRO-DO-JOB — confere.**

   - Autorização literal: “Os lancadores de hoje (wrapper do Codex, suite, volta, ACORDA) passam a gravar nele” (`app/docs/CORTES.md:803`).
   - A ampliação da exceção à moratória é expressa no item (4) do novo corte Ronald (`:1332`). A autoridade do texto decorre do `CLAUDE.md:214-216`, “`corte Ronald` (decisao do proprio Ronald) ou `!` dele, que valem como ordem nos seus limites”.
   - “O nucleo e burro: nao sabe o que e petrea, cota, vaga, obra, ordem nem B3” (`app/docs/CORTES.md:803`). Registrar o motivo textual já decidido pelo wrapper preserva essa regra.
   - Os proibidos relativos à política, fluxo, ordem dos jobs, peça velha e rito da pétrea permanecem aplicáveis (`:803`, `:1334`). A conformidade da implementação futura é [nao verificado].

4. **Os três cortes do runner convivem com o aval.**

   - ORQUESTRADOR: “comecar antes do registro do job pousar” é proibido (`app/docs/CORTES.md:812`). O item (5) preserva isso (`:1333`).
   - QUADRO-VIVO: “reescrito inteiro a cada colheita de job da propria obra OU da obra que a trava”, pela sessão, sem instrumento (`:897`). A obrigação continua durante a fatia b.
   - FECHA-CONTRATO: “E1 nao curado por inteiro, cura entra na volta da a16c; ordem a16c, fatia b, orquestrador” (`:1315`). Os itens (2), (3) e (5) reproduzem essa dependência (`:1330-1333`).

5. **CLÁUSULA PÉTREA — confere.** O wrapper e o hook pertencem à `FECHADA`; os selos que nomeiam seus integrantes também (`bin/codex_pergunta.sh:345-358`). O `CLAUDE.md:348-354` determina “em obra de petrea ABERTA DEPOIS do 0950, o Codex constroi” e “todo diff que toca a petrea e MAO UNICA, com opus final completo e `APROVA-DIFF` antes do merge”. O item (2) descreve corretamente o rito. A ressalva dos selos exclusivamente residuais continua valendo.

   A ESMERIL-DA-FABRICA aparece como programa em 13/12 (`app/docs/PROMPTS.md:3906`), e a fatia do registro consta explicitamente como “ABERTA 18/12” (`app/docs/BACKLOG.md:3015`). Portanto, a fatia b está sob o rito posterior ao 0950. O instante exato da abertura do programa é [nao verificado].

6. **Dossiê, entrada, suíte e contagem — confere, observadas as condições cumulativas.** [nao verificado]

   - Dossiê, censo e contrato prévios são obrigatórios: “PROIBIDO [...] construir sem dossie” e “CONTRATO de 5 linhas no RELATO” (`.claude/skills/fila-e-dossie/SKILL.md:20-36`).
   - O teto de duas voltas atende ao APETITE: “toda obra nasce com o teto escrito no contrato” (`CLAUDE.md:277-282`).
   - A inteira verde antes do opus final permanece obrigatória (`.claude/skills/cura-e-selos/SKILL.md:50-51`). “UM run por vez no juliani_db_test” permanece vigente (`CLAUDE.md:146-148`).
   - B3 conta chamadas de verificador julgadas procedentes (`.claude/skills/cura-e-selos/SKILL.md:47-48`; `bin/disjuntor.py:151-152,1701-1709`). LACO-SUITE dispara quando “os mesmos testes falharem na suite inteira em duas voltas seguidas” (`CLAUDE.md:217-220`). O código distingue teto de selo comprovado, `rc=71`, de vermelho, `rc=1` (`bin/suite_impacto_host.sh:57-62`). Excluir infra do teto de voltas de código é compatível com essas contagens. Os limites operacionais de repetição da bateria continuam aplicáveis (`app/docs/PROMPTS.md:4193`).

7. **CODEX-SO-CONSTROI-V2 — confere.** O corte preserva no Codex “tudo o que alimenta portao”, inclusive “o censo, cuja espera o hook prova pelo processo do wrapper” (`app/docs/CORTES.md:1095`). A skill estabelece “Dossie = Codex leitura/censo” (`.claude/skills/fila-e-dossie/SKILL.md:34`). O hook aceita expressamente `CODEX_PAPEL=censo` e `CODEX_PAPEL=leitura` (`bin/hook_stop_fila1.py:863`), e o disjuntor julga o censo pelo conteúdo dos briefs (`bin/disjuntor.py:3203-3228`). O dossiê e contrato pedidos no item (1) alimentam esse rito. Cabe no corte vigente sem precisar de exceção adicional.

8. **Ordem viva — confere.** A ORDEM-VIVA-1912-1012 estabelece a cadeia SELOS-LENTOS → B3-SOLTA → ESMERIL (`app/docs/CORTES.md:877`). B3-SOLTA consta encerrada (`app/docs/BACKLOG.md:1203`). O TXT-ECONOMIA-V2 preserva “prioridade absoluta no tempo 2” da SELOS-LENTOS (`app/docs/PROMPTS.md:4193`), posteriormente emendado para FABRICA e PRODUTO juntas, uma vaga cada (`:4199`). O novo aval mantém a precedência e exige terminar os pousos encadeados (`app/docs/CORTES.md:1329`). Disponibilidade efetiva de vagas e baterias [nao verificado].

9. **Consistência interna e referências.** O anexo corresponde ao corte registrado (`app/docs/CORTES.md:1327-1340`), também indexado em `app/docs/LEIS.md:633`. A numeração das etapas confere: “1 registro do job (fatia a); 2 registro na petrea (fatia b); 3 orquestrador” (`app/docs/CORTES.md:833`). O hash `1dd5b7446` coincide com o registrado em `:1316` e `app/docs/RELATO.md:1112-1113`. Seu conteúdo integral, os recibos de produção e a execução do leitor independente v12.2 são [nao verificado].

**Bloqueios de lei ou corte encontrados: 0.** A liberação textual do aval está fundamentada em `app/docs/CORTES.md:1328-1335`, condicionada aos portões vigentes acima.

## 22/12 22:58 · sessao 4eee85e81959 · - · - · origem=Ronald (tmux)

D e E conferidos e encaminhados ao agente principal.

Achados decisivos:

- A prova atual aceita o wrapper vivo inclusive durante espera de trava, antes de qualquer execução do Codex. (`bin/hook_stop_fila1.py:867-908`)
- `vida()` já distingue PID reciclado, boot anterior, zumbi e identidade incerta. O leitor precisa consumir a declaração do registro e exigir identidade comprovadamente viva. (`bin/registro_job.py:102-142`)
- O selo do censo contém um mutante cuja âncora precisa acompanhar a migração da lista de papéis. (`bin/tests/test_censo_antes_da_vaga.sh:2460`)
- A entrada de prova certificada descrita no x6 precisa incluir o novo import de `registro_job.py`.
- Existe leitor adicional de `vagas.log` na medida da própria a16c. Atualmente até seus casamentos aproximados são considerados indeterminados. (`bin/registro_job.py:742-767`)
- A pasta do registro precisa ingressar na proteção existente das saídas do wrapper, pois hoje uma resposta JSON pode ocupar esse destino. (`bin/codex_pergunta.sh:232-256`)

Nenhum teste foi executado, nenhum arquivo foi alterado. Duas janelas de leitura excederam o limite solicitado, circunstância comunicada ao agente principal. [nao verificado]

## 22/12 22:58 · sessao dac32aefffca · - · - · origem=Ronald (tmux)

## H. Arquivos e cruzamentos

| Arquivo | Classificação e mudança |
|---|---|
| `bin/codex_pergunta.sh` | Pétrea, Codex constrói, opus confere. Grava tentativa na entrada e término pelo motivo efetivo. `bin/codex_pergunta.sh:347-358` |
| `bin/hook_stop_fila1.py` | Pétrea. Substitui `_prova_censo` pela consulta ao registro, preservando a gramática e consumidores. `bin/hook_stop_fila1.py:863-922` |
| `bin/registro_job.py` | Comum, núcleo genérico. Aproveita `decisao`, recuperação e leitura validada. `bin/registro_job.py:201-226,312-424` |
| `bin/tests/test_registro_job.sh` | Comum hoje. Se passar a nomear o wrapper ou Stop, torna-se pétreo. `bin/codex_pergunta.sh:348-358` |
| `bin/tests/test_hook_esperando_com_prova.sh` | Pétrea. Fixtures hoje dependem de wrapper falso vivo sem registro, inclusive handoff. `bin/tests/test_hook_esperando_com_prova.sh:193-236` |
| `bin/tests/test_censo_antes_da_vaga.sh` | Pétrea. Atualiza fixture `casos_papel`, reancora `hook-verificador-prova-parei` no predicado novo, acrescenta registro aos imports cobertos pela comparação do x_6. Inventário de 168 preservado. `bin/tests/test_censo_antes_da_vaga.sh:1759-1774,2460`; x_6, hunk `ENTRADAS`. |
| `bin/tests/test_rc_sem_colher.sh` | Pétrea. Migra a fixture de censo e mantém as provas dos consumidores. `bin/tests/test_rc_sem_colher.sh:477-483,596-602,692-693,1328-1331` |
| `bin/tests/test_codex_pergunta.sh`, `test_codex_n_vagas.sh`, `test_codex_limite.sh` | Pétrea. As raízes de mentira que recebem o wrapper precisam receber também o registro. `bin/tests/test_codex_pergunta.sh:95,1066,1232`; `bin/tests/test_codex_n_vagas.sh:133-166`; `bin/tests/test_codex_limite.sh:11-19`. |
| Selo específico novo de integração wrapper-registro-Stop | Pétrea pela menção aos arquivos protegidos. Casos isolados e leves. `bin/codex_pergunta.sh:348-358`. |

O rito vigente vale imediatamente para obras abertas depois de 12/12 09:50, com Codex construtor, opus final completo, mão única e `APROVA-DIFF`. O bloco JUIZ-FECHADA está em `bin/codex_pergunta.sh:338-359`, e não nas linhas antigas indicadas pelo x_4. `CLAUDE.md:293-305`, `app/docs/CORTES.md:736-737`.

**Recortes a anexar ao construtor**, com os bytes correspondentes aos seguintes intervalos da árvore após a cura E1, conforme `app/docs/CORTES.md:860`:

- Wrapper `112-193`, `338-359`, `522-607`, `734-831`, `860-892`, `920-1018`, `1140-1268`.
- Núcleo `18-99`, `102-142`, `201-269`, `272-365`, `366-425`, `447-484`, `506-561`, interface CLI e `medida`.
- Stop `678-749`, `863-922`, `950-1025`.
- Testes `test_censo_antes_da_vaga.sh:1759-1774,2218-2261,2460`, `test_hook_esperando_com_prova.sh:193-236`, `test_rc_sem_colher.sh:477-483,596-602,692-693,1328-1331`. [nao verificado]
- O trecho de `ENTRADAS`, da comparação de bytes e os mutantes do porteiro contidos no x_6, com linhas conferidas na árvore da junção [nao verificado].

O cruzamento E1 é em `bin/registro_job.py:447-462,506-561` e `bin/tests/test_registro_job.sh:841-888`. A cura do E1 precede a abertura da b, conforme x_1 item 2 e x_5. O x_6 cruza o selo do censo, o selo das vagas, handoff e o transporte da ocasião na volta/suite/host. A junção precisa conservar as alterações da a16c e a opção `--volta-intermediaria`, sem restaurar o código antigo na integração.

## I. Selos e tempo

- A volta do meio roda a bateria de host pelo diff em `bin/`, `.claude/` ou `app/docs/`. O critério está em `bin/suite_impacto.py:199-216,293-309`.
- A bateria percorre `bin/tests/test_*.sh`, teto de 300 s, com exceção do censo a 420 s. `bin/suite_impacto_host.sh:42-94`.
- As mudanças no wrapper e no Stop atingem diretamente as entradas da comparação do x_6. Mudança em qualquer um deles ou em `bin/disjuntor.py` obriga os 168 mutantes também na volta do meio. **A inclusão do novo import `registro_job.py` no conjunto explícito `ENTRADAS` é necessária**, inclusive para futura reutilização correta da prova. O x_6 ainda não o inclui. x_2, PROVA-POR-ENTRADA itens 1-3, x_6 hunk `ENTRADAS`.
- Pre-opus e pouso sempre executam os 168. x_2, PROVA-POR-ENTRADA item 3. [nao verificado]
- Tempos históricos registrados na cópia:

| Selo | Tempo/teto |
|---|---|
| Censo | 290,5 → 277,2 s, outra medição 423,4 s contra 420. `app/docs/RELATO.md:1063,1702`. x_2 fornece 389,67 s e 601,84 s sob cargas distintas. |
| Vagas | 281 s e 412 s conforme carga contra 300. `app/docs/RELATO.md:11687`. |
| Wrapper | 361 s candidata e 363 s base contra 300. `app/docs/RELATO.md:6746`. |
| B3 | 296 s contra 300 na base em uma medição. `app/docs/RELATO.md:6746`. |

Tempos atuais da árvore que vai pousar e da bateria de hoje [nao verificado]. Concentrar novos casos e mutantes de integração em selo pequeno, fora do laço das 168 mutações. Migrar os controles existentes sem ampliar a família repetida, mantendo a mordida do mutante de papel e a prova por entrada. O inventário e julgamento atuais estão em `bin/tests/test_censo_antes_da_vaga.sh:2218-2261`.

## J. Leis e instrumento

- L-001 origem, L-002 testemunha lê, L-003 medida na fonte, L-004 escopo literal, L-005 cópia, L-007 escritor único. `app/docs/LEIS.md:59-65`.
- L-074 RC do processo, precedente aplicável à suite. L-076 proteção de segredo no argv. `app/docs/LEIS.md:103,105`.
- L-105 pouso próprio de instrumento, L-111 retirada do sítio órfão, L-117 moratória de lei, L-123 padrão nomeado, L-127 Parallel Change. `app/docs/LEIS.md:133,139-140,146,150`.
- RED primeiro, prova adversarial, pergunta da semântica e pre-verificador no alcance completo dos campos. `CLAUDE.md:22-30`; `.claude/skills/cura-e-selos/SKILL.md:13-54`.
- Padrões `Single Writer Principle`, `Single Source of Truth`, `Parallel Change / Expand-Contract`. `app/docs/GLOSSARIO.md:11-12,19`.
- Juízes novos **0**. A porta existente continua decidindo admissão e resultado, e o Stop continua decidindo a prova de espera. `app/docs/CORTES.md:756`.

Contrato de instrumento, conforme `app/docs/PISTA.md:174-180`:

1. Quem chama — wrapper nas cinco funções, por tentativa individual, com identidade do pai quando existente. `bin/codex_pergunta.sh:145-149`, `bin/registro_job.py:259-269`.
2. Quem espera — chamadores atuais, Stop consulta a fonte e identidade do produtor. `bin/hook_stop_fila1.py:867-922`.
3. Falha e limite — falha do registro observável e RC original da porta, orçamento limitado da gravação. `bin/registro_job.py:46-64,386-424`.
4. Medida — nos três dias posteriores ao pouso, proporção de vermelhos com causa maior que 42%, por tentativa, cobertura e incompletos explícitos. `app/docs/CORTES.md:756`.
5. Quem desliga — sessão pelo rito de reversão do pouso próprio em caso de defeito comprovado do instrumento. `app/docs/LEIS.md:133`.

## K. Fora da fatia

A autorização cobre o registro paralelo e a migração de um leitor. Troca do wrapper, orquestrador antecipado, nova política de vaga/cota/B3, isolamento, alterações na JUIZ-FECHADA, desativação de outras trilhas, aumento de teto, alteração da ordem de pousos ou execução concorrente de construtores no mesmo arquivo seguem vedados. `app/docs/CORTES.md:738,756,765`; x_1 itens 2-5 e proibidos, x_2 PROVA-POR-ENTRADA.

O RUNNER.md continua sendo reescrito pela sessão a cada colheita prevista, com as duas linhas de topo, sem novo instrumento. `app/docs/CORTES.md:850`.

## L. Perguntas de lei

**Zero.** A autorização para escrever vem do RUNNER-REGISTRO-DO-JOB, e a mudança da ordem temporal inicial vem do x_1. A proibição anterior de trocar o wrapper permanece vigente, e o rito da pétrea coincide com o aval. `app/docs/CORTES.md:736-738,756,765`; `CLAUDE.md:293-305`.

O tratamento de registro morto, a preservação do RC e o encaixe dos campos são definições técnicas dentro do corte. `CLAUDE.md:195-205`. A cobertura de produção, o fim das baterias em curso, os respectivos pousos e a cura E1 posterior a esta cópia estão [nao verificado].

## 22/12 21:20 · sessao 0a25778f7def · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suite e conferir T3 | onde: app/ponto/tests/test_ramo2_heranca_vao.py:459

Relatório completo, com causa e cura teste a teste, em [r.md](/tmp/tmp.mVawdB39IW/r.md). [nao verificado]

- Diff restrito aos três arquivos autorizados. As 260 asserções foram preservadas.
- 19 casos diretos passaram localmente.
- **Mutante de entrada:** substituir `dias_das_batidas` por `{}` provocou 29 falhas de asserção nos 19 casos, sem erros técnicos. [Prova](/tmp/tmp.mVawdB39IW/r.md:80)
- **Mutante T4:** restaurar a assinatura antiga do dublê provocou dois erros adicionais de argumento inesperado. [Prova](/tmp/tmp.mVawdB39IW/r.md:59)

**Achado T3:** expectativas legadas atribuem 540 minutos à véspera em casos de virada. A L-132 determina 240 minutos em D e 300 em D+1 quando há jornada nova. As expectativas foram preservadas e os casos estão enumerados no [relatório](/tmp/tmp.mVawdB39IW/r.md:45).

Suite completa e certificação pelo Code e opus [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0, padrao=Single Source of Truth.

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

_6568 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
