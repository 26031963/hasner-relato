# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 21:57** · publicado em **21/12/2026 21:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 21:57 · sessao c1818af76eba · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: aplicar item (3), preparar cb1 sem borda1 | onde: x_1_aval.txt:4 [nao verificado]

## 1. Divergência de LEI corrigida

| Trecho do V2 | Veredito |
|---|---|
| Item (4) | **Verde.** Bateria → inteira → opus final completo → pouso. `x_1_aval.txt:5` | [nao verificado]
| PROIBIDO | **Verde.** Veda expressamente opus final antes da bateria e da inteira verdes. `x_1_aval.txt:6` | [nao verificado]
| PRONTO | **Verde.** Exige bateria e inteira verdes, seguidas da aprovação do opus. `x_1_aval.txt:7` | [nao verificado]

Os três trechos agora respeitam a SUITE-ANTES-DO-OPUS e o rito do comboio. O recibo por obra também atende à cláusula pétrea. `.claude/skills/cura-e-selos/SKILL.md:50-57`, `app/docs/BACKLOG.md:3366`, `.claude/skills/codex-e-agentes/SKILL.md:29-33`.

## 2. Encaixe técnico — laudo x_7

O laudo cobre os quatro pontos solicitados em `x_1_aval.txt:2`.

| Ponto | Conferência |
|---|---|
| 18 casos e 46 mutantes iguais | **Confere pelo laudo.** Preservados também os 18 controles, nomes, corpos e associações. `x_7_verif_borda1.md:9-21` |
| Mesmas esperas individuais | **Confere pelo laudo.** A sobreposição reduz a espera acumulada, preservando os prazos individuais. `x_7_verif_borda1.md:25-43` |
| Filho morto ou sem resultado conta como falha | **Bloqueia.** O executor trata essas ocorrências como falha, porém aceita `rc=124` alheio à mutação como prova de morte nos dois mutantes do FIFO. `x_7_verif_borda1.md:3,47-58` |
| Isolamento de pasta e trava | **Conferido estaticamente.** Raízes, resultados, travas e FIFO próprios. O isolamento efetivamente observado em execução está [nao verificado]. `x_7_verif_borda1.md:64-76` |

O bloqueio é procedente. O timeout de 30 s pode vencer antes da primeira leitura do FIFO, inclusive durante operações Git anteriores à leitura, produzindo o diagnóstico aceito pelo mutante. `bin/tests/test_hook_stop_borda.sh:234-239`, `bin/handoff_sessao.sh:36-43`.

A associação independente dos blobs examinados aos commits `59bbe3153` e cb1 está [nao verificado]. A cópia disponível contém o executor serial. `x_7_verif_borda1.md:16-21`, `bin/tests/test_hook_stop_borda.sh:616-638`.

**Vale o item (3).** A borda1 retorna à fatia própria para cura e nova verificação. O cb1 conserva sua primeira bateria depois do PODE-EMITIR, sem a borda1. `x_1_aval.txt:4-5`, `x_5_aval.txt:1-4`, `.claude/skills/cura-e-selos/SKILL.md:42-44`.

## 3. Divergência de LEI residual

**Nenhuma nova encontrada.** A retirada da borda1 está expressamente autorizada e é compatível com a separação de fatia reprovada prevista no comboio. `x_1_aval.txt:4`, `x_4_aval.txt:4`, `.claude/skills/raias-e-pouso/SKILL.md:41-45`.

Permanece o critério de encerramento da SELOS-LENTOS-CENSO-300 de todos os selos em até 200 s, com a VM vazia. O pouso do cb1 sem a borda1 permite continuar a obra. `x_3_aval.txt:9`, `x_1_aval.txt:4-5`, `app/docs/BACKLOG.md:1536`.

**Parecer final: aval V2 verde; borda1 bloqueada tecnicamente; cb1 segue pelo item (3).** `x_1_aval.txt:4-7`, `x_7_verif_borda1.md:3`. [nao verificado]

## 21/12 21:53 · sessao 3cf4ce34e8f8 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

bloqueia 1 | fila 1

**Bloqueio 1 — O executor aceita uma morte por motivo alheio como mutante morto.** Os mutantes `handoff-lista-rele` e `handoff-proximo-rele` aceitam `rc=124` como prova de releitura do FIFO. Qualquer atraso que esgote o timeout produz exatamente o diagnóstico aceito, inclusive antes da primeira leitura. O executor aceita esse diagnóstico mesmo acompanhado de outras falhas. A propriedade de conferir o motivo da morte fica incompleta justamente nas execuções paralelizadas. (`bin/tests/test_hook_stop_borda.sh:233-239,638-642,693-696`, `bin/handoff_sessao.sh:36-43`, `CLAUDE.md:167-171`)

## 1. Censo e identidade

Conferência integral por reconstrução em memória da versão anterior a partir de x_1.

| Elemento | Antes | Depois |
|---|---:|---:|
| Casos | 18 | 18 |
| Controles | 18 | 18 |
| Mutantes | 46 | 46 |
| Total | 82 | 82 |

- Hash reconstruído da base: `5ac35eb78ffe492c0abc1b0ccac8184cb2d0e5ce`.
- Hash da cópia atual: `c3e990431fbeadc84035057ab42cb0fb89aa5368`.

Ambos coincidem com os identificadores dos blobs de x_1. Os nomes, corpos dos casos, asserções, arquivos, âncoras, substituições e associações dos mutantes foram preservados. Foram acrescentadas 46 expressões de motivo esperado e alterado o executor dos controles e mutantes. (`bin/tests/test_hook_stop_borda.sh:40-605,608-642,662-772`)

A associação independente desses blobs aos commits completos está [nao verificado]. [nao verificado]

## 2. Esperas e prazos

| Espera proposital | Individual antes | Individual depois | Referência |
|---|---:|---:|---|
| Caso, controle, `borda-sem-trava`, `prazo-cala` | 5 s cada | 5 s cada | `bin/tests/test_hook_stop_borda.sh:269-282,703-710` |
| `borda-sem-prazo` | 20 s | 20 s | `bin/tests/test_hook_stop_borda.sh:274,707` |
| Dois mutantes do FIFO | 30 s cada | 30 s cada | `bin/tests/test_hook_stop_borda.sh:233,693-696` |
| `trava-presa-na-queda` | 12 × 5 s | 12 × 5 s | `bin/tests/test_hook_stop_borda.sh:90-119,718-722` |
| Caso, controle e dois mutantes da coleta | 1 s cada | 1 s cada | `bin/tests/test_hook_stop_borda.sh:579-604,761-768` |

O prazo normal da borda permanece em 5 s. (`bin/hook_stop_fila1.py:1081-1096`)

A soma nominal das esperas passa de 164 s sequenciais para uma parcela sobreposta de aproximadamente 60 s. A duração efetiva está [nao verificado]. (`bin/tests/test_hook_stop_borda.sh:664-666,922-934`)

Demais limites preservados:

- `chaves`: 30 s para a morte no `diz` e 60 s para a exceção. (`bin/tests/test_hook_stop_borda.sh:111,118`)
- `b3`: 60 s por fase, três fases. (`bin/tests/test_hook_stop_borda.sh:248-249`)
- `trava` livre e `limpeza`: 20 s. (`bin/tests/test_hook_stop_borda.sh:280,291`)
- `prova`, `porta` e `handoff`: 60 s. (`bin/tests/test_hook_stop_borda.sh:324-326,343,360`)
- Teto da bateria: 300 s. (`bin/suite_impacto_host.sh:18-28,47-48`)

## 3. Veredito dos filhos

| Ocorrência | Veredito |
|---|---|
| Filho do executor morto por sinal ou com rc diferente de zero | Falha |
| Resultado ausente, ilegível, inválido ou arquivo irregular | Falha |
| Controle com rc diferente de zero | Falha |
| Âncora ausente, montagem ou sintaxe inválida | Falha |
| Mutante sobrevivente | Falha |
| Mutante com rc 1 e diagnóstico esperado | Morto |

Conferido em `bin/tests/test_hook_stop_borda.sh:608-642,876-895`.

A última condição contém o bloqueio descrito acima. A coincidência textual do diagnóstico pode aceitar uma causa alheia.

**Fila 1 — Fragilidade anterior ao diff.** Os 58 Stops intermediários de `casos_borda` têm seus retornos ignorados. Um Stop morto nesse trecho pode conservar a contagem esperada de avisos e deixar o caso verde. (`bin/tests/test_hook_stop_borda.sh:48,60-61`)

## 4. Isolamento

| Recurso | Conferência |
|---|---|
| Pasta, cwd, resultado e saída | Exclusivos por execução. `bin/tests/test_hook_stop_borda.sh:645-659,857-873` |
| BACKLOG, RELATO, trilha, TSV e trava | Derivados da raiz temporária do caso. `bin/hook_stop_fila1.py:25-34,1070-1096` |
| Estado e travas do disjuntor e orçamento | Derivados da mesma raiz. `bin/disjuntor.py:138-140,210-211,375-402`, `bin/hook_stop_fila1.py:1048-1049,1317-1327` |
| FIFO e fotografia do handoff | FIFO próprio e `TMPDIR` exclusivo. `bin/tests/test_hook_stop_borda.sh:223-234,649-650`, `bin/handoff_sessao.sh:21-25` |
| Escritor do FIFO | `kill` dirigido ao PID obtido por `$!`. `bin/tests/test_hook_stop_borda.sh:229-234` |
| `HOME` e ambiente herdado | Compartilhados. Alterações de variáveis dos filhos ficam nos respectivos ambientes. `bin/tests/test_hook_stop_borda.sh:36-37,649,869` |
| Código fonte e base do checador | Leitura compartilhada pelos casos originais. Cópias próprias nos controles e mutantes. `bin/tests/test_hook_stop_borda.sh:609-627,653`, `bin/hook_stop_fila1.py:1832-1834` |

A tabela de processos continua visível dentro do ambiente da bateria. A limpeza seleciona pelo ID da sessão criada para cada execução. O hook também possui consultas globais a `ps` e `/proc`, condicionadas aos caminhos de orçamento e prova. (`bin/tests/test_hook_stop_borda.sh:832-852,868`, `bin/hook_stop_fila1.py:438-465,884-903`)

O handoff consulta configuração Git e executa `git fetch`. A bateria isola a rede. Configuração efetiva do `HOME`, interferência externa e portas em uso estão [nao verificado]. (`bin/handoff_sessao.sh:36-43`, `bin/suite_impacto_host.sh:218-220`)

## 5. Carga

O pico possível é **13 execuções simultâneas**, pois as 12 selecionadas largam antes da primeira execução da fila restante. (`bin/tests/test_hook_stop_borda.sh:664-666,922-934`)

- Vermelho falso por atraso de escalonamento é possível nos timeouts de parede.
- Verde falso por timeout alheio é possível nos mutantes apontados no bloqueio. [nao verificado]
- Frequência desses efeitos e duração sob carga inferior a 5 estão [nao verificado]. (`bin/tests/test_hook_stop_borda.sh:233-239,274-281,638-642`)

## 6. Limpeza

TERM e INT têm tratamento explícito. O pai adota órfãos, recolhe os processos da sessão e remove a raiz temporária. (`bin/tests/test_hook_stop_borda.sh:793-855,917-956`)

O teto da bateria envia TERM e concede 5 s antes de KILL. A limpeza dentro dessa janela está [nao verificado]. A bateria possui ainda isolamento de PID e `/tmp` privado. (`bin/suite_impacto_host.sh:47-48,218-220`)

## 7. Consumidores

- A bateria continua enumerando o selo por `test_*.sh` e julgando pelo rc. (`bin/suite_impacto_host.sh:18-67`)
- A régua continua executando-o e exigindo rc 0. (`bin/regua.sh:138-145`)
- A volta intermediária preserva a interpretação do rc da bateria. (`bin/volta_intermediaria.sh:16-28`)
- O selo de processos continua compatível com a ausência de `pgrep`. (`bin/selo_espera_por_processo.sh:35-43`)
- A mensagem final, rc 0/2 e modo `SO_CASOS` com rc 3 foram preservados. (`bin/tests/test_hook_stop_borda.sh:944-951`)

**Decisão:** pelo PRINCIPIO, devolver a borda1 para sanar o bloqueio do motivo esperado. O problema está no veredito da própria fatia. (`CLAUDE.md:167-171`)

Bateria, duração real, RED-CERTO dinâmico e limpeza observada permanecem [nao verificado], conforme o corte de somente leitura. Nenhum selo ou bateria foi executado.

## 21/12 21:52 · sessao adf50b7526ec · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | proximo: recortar os sitios independentes do gb2 e medir a trava antes do pouso | onde: app/ponto/services/fechamento.py:1490

## 1. O fato procede?

**Sim. A leitura do código confirma o rollback do mensal por ausência do dia julgado.** O caminho é o seguinte.

| Etapa | Código |
|---|---|
| Motor publica o mapa dos períodos | `app/ponto/motor_calculo_v2.py:3011` |
| Fechamento compõe e recebe o resultado | `app/ponto/services/fechamento.py:124,991-994` |
| Abre a transação que abrange mensal e lavraturas | `app/ponto/services/fechamento.py:1103-1105` |
| Grava o mensal | `app/ponto/services/fechamento.py:1405` |
| Entrega o resultado à lavratura motor | `app/ponto/services/fechamento.py:1449-1466` |
| A lavratura pede o dia do período | `app/ponto/services/dia_pago.py:180-181` |
| Mapa sem resposta levanta `RecusaDeProcedencia` | `app/ponto/services/dia_pago.py:112-119` |
| O `except` captura a recusa e manda reverter a transação | `app/ponto/services/fechamento.py:1487-1491` |

A lavratura anterior sobrevive porque a recusa antecede o `delete` e o `bulk_create`. O mensal novo é desfeito pela transação externa. (`app/ponto/services/dia_pago.py:180-181,376-378`)

O RED acrescentado pelo gb2 exige mensal de quatro horas, um colaborador processado, motivo publicado e lavratura anterior preservada. O estado inicial do ensaio é de duas horas. A execução formal permanece [nao verificado]. (`app/ponto/tests/test_feriado_um_juiz.py:278-279,615-631`)

### O que o rollback protege

- Falha técnica na primeira lavratura, inclusive falha durante o `bulk_create`. O RED C5 exige a reversão do mensal e a preservação das duas lavraturas. (`app/ponto/tests/test_feriado_um_juiz.py:151-152,327-359`)
- Atomicidade da revisão administrativa. Com `propagar_falha=True`, uma falha técnica pode desfazer também a revisão da batida e sua trilha. (`app/ponto/services/fechamento.py:1559-1566,2334-2357`; `app/ponto/tests/test_feriado_um_juiz.py:154-160,266-271`)
- Isolamento do oráculo. Ele já possui savepoint próprio, contagem de recusas de procedência e tratamento distinto para falhas técnicas. (`app/ponto/services/fechamento.py:1493-1546`)

**Há ainda um caminho anterior ao `except` examinado.** A partição da folga trabalhada consulta diretamente `resultado.dia_da_jornada[id(p)]`, e a dobra do feriado chama `_dia_de` durante a composição do mensal. A ausência do dia pode impedir a própria apuração mensal. (`app/ponto/calculador/regras.py:398-427`; `app/ponto/services/fechamento.py:1223-1238`; `app/ponto/services/dia_pago.py:134`)

Esse segundo caminho precisa entrar na medida da trava.

## 2. Cabe curar agora?

**Minha leitura do aval é que o gb2 esgotou sua volta de construção.** O item (4) determina a redução aos sítios sustentáveis ou o encerramento com dívida nomeada diante de novo vermelho. O handback declara vermelho e o próprio brief determina que a falha encontrada em `fechamento.py` seja entregue à junção. (`x_1_construtor_gb2.md`, RESUMO; `x_2_aval_1135.txt`, item 4; `x_3_brief_gb2.md`, D4)

| Caminho | Lei aplicável |
|---|---|
| Curar a recusa sem rollback do mensal | Obrigação funcional expressa no aval x_2 item (3) e em `app/docs/CORTES.md:928`. |
| Abrir outra volta do gb2 | O teto já recebeu sua exceção expressa. O item (4) manda reduzir ou encerrar. `app/docs/CORTES.md:927` também limita a decisão após o teto. |
| Pousar o subconjunto independente | Expressamente permitido pelo item (4), sujeito à certificação do recorte. |
| Encerrar os sítios dependentes com dívida nomeada | Expressamente permitido pelo item (4), preservando a proibição de derrubar mensal ou reter TXT de `app/docs/CORTES.md:928`. |

A LEI-AKITA 6 manda curar o bug provado no caminho. A LEI-AKITA 9 exige o escopo literal do aval. Neste caso, o corte específico do teto resolve o conflito operacional. (`CLAUDE.md:23-31`; `app/docs/CORTES.md:927`)

**DECIDIDO PELA LEI — aplicar o item (4), recortar os sítios independentes e conservar a dívida dos demais.** O item (3) continua sendo a condição de pouso de qualquer solução que introduza a recusa na lavratura motor. A eventual incorporação da cura à junção exige demonstrar autorização naquele escopo. (`app/docs/CORTES.md:927-928,931`; aval x_2, itens 3 e 4)

Existe uma questão de desenho adicional para a folga com dia desconhecido, cuja classificação interfere no próprio dinheiro mensal. O código exige o dia para decidir a rubrica e a dobra. A lei fornecida manda preservar o mensal, mas a resposta financeira dessa situação específica permanece [nao verificado]. (`app/ponto/calculador/regras.py:398-427`; `app/ponto/services/fechamento.py:1223-1238`)

## 3. Sítios do grupo (b) que se sustentam

| Sítio | Parecer |
|---|---|
| `cartorio.py::_julgar_colab_corpo` | **Independente.** Lê a primeira PK apurável pelo juiz. Preserva a ordem cronológica, inclusive quando o primeiro dia atribuído supera o menor dia do mapa. (`app/ponto/services/cartorio.py:1427-1430`; `app/ponto/turnos.py:3158-3160`; `app/ponto/tests/test_pisos_adesao_f5.py:134-148`) |
| `nucleo.py::minutos_do_oraculo`, ramo dos pares | **Independente da cura do mensal.** Exige o terceiro elemento e usa o dia recebido. Deve conservar o teste do turno ímpar. (`app/ponto/calculador/nucleo.py:115-141`; `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-185,207`) |
| Guarda de `alimentacao.py::rubricas_por_dia` | Sustenta o sítio do núcleo, porque impede rubricas parciais. O fechamento já isola a recusa do oráculo. É necessário conferir também o consumidor `diff_calculador`, cuja chamada está fora do `try` da alimentação. (`app/ponto/calculador/alimentacao.py:95,441-442`; `app/ponto/services/fechamento.py:1500-1546`; `app/ponto/management/commands/diff_calculador.py:348,448-461`) |
| `dia_pago.py::_dia_de` | **Dependente.** A recusa alcança o escritor do mensal e a composição do feriado. (`app/ponto/services/fechamento.py:1231,1449-1491`) |
| `porta_export.py` | Complemento da recusa de `_dia_de`. O C2U depende dessa recusa para obter cobertura incompleta declarada. (`app/folha/porta_export.py:108-115,593-603`; `app/ponto/tests/test_ramo2b_c2u_export.py:24-56`) |
| `credito_parcial.py` | Já estava diferido para depois do fechamento, pelo corte das 07:45. (`app/docs/CORTES.md:931`; `app/ponto/tests/test_contract_no_batida_date.py:322`) |

Assim, há **dois sítios J candidatos ao pouso independente**, cartório e núcleo no ramo dos pares, com seus insumos, testes e registros correspondentes. A baixa certificada permanece [nao verificado]. O segundo sítio do núcleo, relativo ao ramo por sequência, continua registrado como J. (`app/docs/RELATO.md:6,1172`; `app/ponto/tests/test_contract_no_batida_date.py:249-254,318-324`)

## 4. Rascunho condicional do brief da cura

Este recorte só ganha execução se couber em autorização vigente de junção. A seguinte é a proposta técnica para cumprir o item (3).

### ARQUIVOS

- `app/ponto/services/fechamento.py:1449-1566` — fronteira transacional, resultado e contadores.
- `app/ponto/services/dia_pago.py:108-119,376-378` — contrato da recusa e preservação da lavratura.
- `app/folha/porta_export.py:593-637,732-737,823-826` — cobertura incompleta publicada.
- `app/ponto/tests/test_feriado_um_juiz.py:151-160,615-631` — RED mensal e proteção das falhas técnicas.
- `app/ponto/tests/test_dia_pago_soma.py:327-345` — preservação das linhas anteriores.
- `app/ponto/tests/test_ramo2b_c2u_export.py:24-56` — cobertura e carimbo.
- `app/folha/tests/test_porta_do_export.py:504` — regressões da porta.

**O escopo acima resolve a recusa na lavratura de um mensal já apurado.** O tratamento da falta de dia durante a partição do feriado exige resolução própria, pela regra financeira vigente. (`app/ponto/calculador/regras.py:398-427`)

### Decisões

1. Usar savepoint para a lavratura motor. Capturar especificamente `RecusaDeProcedencia` na fronteira apropriada e preservar a transação do mensal. (`app/ponto/services/fechamento.py:1449-1500`)
2. Preservar a reversão e a propagação das falhas técnicas, inclusive `ValueError` genérico. (`app/ponto/tests/test_feriado_um_juiz.py:151-160,672-700`)
3. Contar mensal gravado com lavratura recusada, identificando competência, colaborador, versão e motivo. Impedir que entre em `lavras_completas`. (`app/ponto/services/fechamento.py:682-683,1550-1557`)
4. Conferir os chamadores que interpretam `processados` como lavratura efetiva, especialmente `apos_lavra`, e os que reutilizam a prova da REGEN. (`app/ponto/services/fechamento.py:2230-2235,2258-2269`; `app/ponto/portas/regen_exportada.py:300-305`)
5. Preservar a guarda de competência exportada e a autoridade do dia já existente. (`app/docs/LEIS.md:119,127`; `app/ponto/services/fechamento.py:1105-1125`)

### O que impede mensal novo com diário velho de sair como número certo?

**Hoje, a proteção é insuficiente para essa combinação.**

- A porta compara a soma lavrada com o mensal e publica divergências, fora do escalar que governa o TXT. (`app/folha/porta_export.py:521-538,725-737`)
- C2U exige `falhas=0` juntamente com os motivos de cobertura incompleta. O ensaio substitui a classificação de exportação e a medição cartão x TXT por respostas controladas. Portanto, a preservação efetiva da pessoa no TXT ainda carece de prova. (`app/ponto/tests/test_ramo2b_c2u_export.py:34-48`; `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:23-38`)
- Calendário, espelho e app leem as linhas existentes. `rubricas_do_dia` declara `lavrada=True` pela presença da linha. Uma linha anterior preservada pode continuar sendo apresentada como lavrada. (`app/colaboradores/services/calendario.py:774-775,869-870`; `app/ponto/services/espelho.py:464-468`; `app/api/views.py:1420-1424`; `app/ponto/services/dia_pago.py:990-1013`)
- Uma redistribuição entre dias pode conservar a soma mensal. Pela L-085 e pela L-095, a correção da atribuição diária também é obrigatória. (`app/docs/LEIS.md:119,115`)

O brief completo precisa de uma **declaração de cobertura da lavratura associada ao ato mensal**, lida pelos consumidores do diário e publicada pela porta. O carimbo diário `lavrado_em` e o mensal `derivado_em` existem, mas a leitura atual do diário carece dessa conferência. (`app/ponto/models.py:385,469`; `app/ponto/services/dia_pago.py:913-936`)

O mecanismo persistente apropriado para declarar essa recusa ainda está [nao verificado]. Se exigir campo novo e migração, o escopo precisará incluir `app/ponto/models.py:403`, a migração correspondente [nao verificado] e os consumidores atingidos. A LEI-AKITA 7 exige um escritor para esse estado. (`app/docs/LEIS.md:65`)

### Escritores e leitores a conferir

| Papel | Sítio |
|---|---|
| Escritor do dia julgado | `app/ponto/motor_calculo_v2.py:3011` |
| Escritor mensal | `app/ponto/services/fechamento.py:1405` |
| Escritor das linhas diárias | `app/ponto/services/dia_pago.py:376-378` |
| Escritor do carimbo da porta | `app/folha/porta_export.py:798-836` |
| TXT, classificação e montagem | `app/folha/export.py:826-850,903-907` |
| Leitores diários e agregados | `app/ponto/services/dia_pago.py:617-638,832-936` |
| Extrato, gestão de HE, cartão | `app/relatorios/views.py:559`; `app/ponto/services/gestao_he.py:278`; `app/relatorios/cartao_pela_celula.py:135` |

### RED e mutantes

| RED exigido | Mutante que deve morrer |
|---|---|
| Mensal 2 → 4 h, diário anterior preservado, motivo contado, inclusive em revisão | Restaurar `set_rollback(True)` na recusa ou propagá-la ao ato externo. (`app/ponto/tests/test_feriado_um_juiz.py:615-631`) |
| Falha técnica reverte a primeira lavratura e o mensal | Tratar `Exception` ou `ValueError` como recusa de procedência. (`app/ponto/tests/test_feriado_um_juiz.py:151-160,672-700`) |
| Período normal e cada classe de folga sem dia preservam a lavratura anterior | Publicar linha parcial ou derivar dia civil. (`app/ponto/tests/test_dia_pago_soma.py:327-345`) |
| Cobertura incompleta com motivo no carimbo | Suprimir a contagem ou convertê-la em divergência que retenha TXT. (`app/ponto/tests/test_ramo2b_c2u_export.py:34-56`) |
| Mensal novo e diário antigo, inclusive com somas iguais, apresentam cobertura incompleta | Considerar a presença de linha anterior prova de atualidade. (`app/ponto/services/dia_pago.py:935,1003`) |
| Nova tentativa com mapa completo recupera a cobertura | Conservar indefinidamente o estado de recusa. (`app/ponto/services/dia_pago.py:376-378`) |

Os dois últimos REDs são propostas de casos a construir. Sua execução está [nao verificado].

### Perguntas de lei

- **Recusa na lavratura com mensal validamente apurado:** respondida pelo item (3) do aval x_2 e por `app/docs/CORTES.md:928`.
- **Dia desconhecido necessário à própria classificação financeira da folga:** lacuna concreta até demonstrar qual resposta financeira autorizada subsiste sem esse dia. (`app/ponto/calculador/regras.py:398-427`)
- **Declaração de cobertura e encaixe dos leitores:** questão técnica subordinada à L-007 e à L-095. (`app/docs/LEIS.md:65,115`)

## Conclusão

Aplicaria o item (4) ao gb2, com dívida nomeada de `dia_pago._dia_de` e sua fronteira mensal. A cura descrita pelo item (3) permanece devida, sujeita ao escopo autorizado e à prova completa de cobertura. (`app/docs/CORTES.md:927-928`; aval x_2, itens 3 e 4)

As três contagens exigidas na sombra das competências 11 e 12, empresas 2, 3 e 4, permanecem **[nao verificado]**. A certificação formal, os mutantes completos e a baixa efetiva de J também permanecem **[nao verificado]**.

Nenhum arquivo foi alterado. O vínculo Git entre a cópia disponibilizada e o hash declarado está [nao verificado].

## 21/12 21:51 · sessao 423bbee8d61e · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a ordem do opus final e conferir a candidata borda1 | onde: .claude/skills/cura-e-selos/SKILL.md:50

## 1. Alcance das emendas

As referências aos anexos `x_1` a `x_5` usam a numeração das linhas do dado fornecido, começando em `aval Ronald`.

| Aval | Emenda e vigência |
|---|---|
| **x_2** | O item (4) muda quanto ao destino da borda1. Ela entra no cb1 e participa da mesma bateria. Permanecem integralmente os itens (1), (2) e (3), inclusive a abertura do PRODUTO após o pouso do cb1 ou sua segunda queda por teto com VM vazia. `x_1_aval.txt:1`, `x_2_aval.txt:2-5`, `app/docs/BACKLOG.md:10,1536`. |
| **x_3** | O item (2)d passa a incluir a cura da borda na bateria do próprio cb1. Permanecem a meta de 200 s, a precedência da FABRICA, a ordem interna do PRODUTO e toda a REGRA DO TETO. A abertura do tempo 3 segue a emenda de x_2. `x_1_aval.txt:1,5`, `x_3_aval.txt:9-19`, `app/docs/BACKLOG.md:10,3005`. |
| **x_4** | O item (3) recebe a borda1 dentro da obra SELOS-LENTOS-CENSO-300. Permanecem uma junção, uma inteira, uma bateria, aprovação da árvore candidata e pouso próprio, com retirada de fatia conflitante. `x_1_aval.txt:1,4`, `x_4_aval.txt:4`, `.claude/skills/raias-e-pouso/SKILL.md:41-49`. |
| **x_5** | A autorização expressa de x_1 antecipa a montagem da junção originalmente prevista para depois do PODE-EMITIR. A primeira bateria e o pouso continuam posteriores ao PODE-EMITIR. `x_1_aval.txt:1,3,5-6`, `x_5_aval.txt:3-7`, `CLAUDE.md:208-211`. | [nao verificado]

### Demais itens de x_4

- **(1) e (2)** — Ordens anteriores de parada e pouso da RF2. Seu cumprimento está [nao verificado]. `x_4_aval.txt:2-3`. [nao verificado]
- **(3)** — A ordem posterior de x_3 põe a PROVA-POR-ENTRADA depois do cb1. `x_3_aval.txt:5-8`.
- **(4)** — Continua a reserva da main para `app/docs/`, limitada a 90 minutos desde a montagem. `x_4_aval.txt:5`.
- **(5) e (6)** — Continuam a exclusividade da VM e a restrição ao construtor. A carga de largada passa de abaixo de 8 para abaixo de 5 no tempo 2. `x_4_aval.txt:6-7`, `x_3_aval.txt:10-14`.
- **(7)** — A ordem das obras seguintes foi atualizada por x_3 e x_2. A pergunta de lei da PIRAMIDE e o caso RED do isolamento do runner seguem nos seus limites. `x_4_aval.txt:8`, `x_3_aval.txt:7-9,19`, `x_2_aval.txt:2-3`.

## 2. Divergência de LEI

**BLOQUEIO — opus final anterior à prova da junção.**

O item (2) e o PRONTO de x_1 colocam o opus final durante o recálculo, reservando a bateria para depois do PODE-EMITIR. A SUITE-ANTES-DO-OPUS exige a inteira verde da árvore da obra antes do opus final. O rito pre-opus inclui a bateria de host. `x_1_aval.txt:3,5-7`, `.claude/skills/cura-e-selos/SKILL.md:50-57`, `.claude/skills/suite-e-pistas/SKILL.md:20-23`, `bin/volta_intermediaria.sh:74-81`.

A ordem compatível com a lei viva é

1. Depois do pouso da REV1, preparar a junção em cópia, quando cumprida a conferência da borda1. `x_1_aval.txt:2-3`, `.claude/skills/raias-e-pouso/SKILL.md:36-45`.
2. Depois do PODE-EMITIR, obter uma bateria verde e inteira verde da junção candidata. `x_1_aval.txt:5-6`, `.claude/skills/suite-e-pistas/SKILL.md:20-23`.
3. Opus finais completos, com APROVA-DIFF da mesma junção, seguidos pelo pouso. `CLAUDE.md:301-303`, `app/docs/BACKLOG.md:3366-3367`.

### O selo borda é pétrea?

**Sim.** O selo nomeia `hook_stop_fila1.py` e `disjuntor.py`, integrantes da JUIZ-FECHADA. Basta a referência no texto da base ou da candidata para classificá-lo como pétrea e mão única. `bin/tests/test_hook_stop_borda.sh:35,639,661`, `bin/codex_pergunta.sh:338-358`, `bin/mao_unica.py:254-290`.

O Codex construtor cabe no rito vigente desta fatia. É obrigatória a aprovação final completa pelo opus. `app/docs/BACKLOG.md:1536`, `CLAUDE.md:297-305`, `app/docs/CORTES.md:749-750`.

Pode haver uma rodada de verificação do comboio na mesma árvore, com **um recibo por obra declarada**. Um recibo único em nome de uma obra não satisfaz as demais. `bin/disjuntor.py:2654-2694`, `app/docs/BACKLOG.md:3367`.

A correção anterior de x_5(2) é mencionada em x_3, mas o literal dessa conferência está [nao verificado]. O rito vigente exige o opus completo para pétrea e o digest do diff inteiro coberto. `x_3_aval.txt:6`, `CLAUDE.md:301-303`, `bin/disjuntor.py:2587-2605`.

## 3. Encaixe técnico

| Conferência de x_1(1) | Resultado |
|---|---|
| 18 casos | Confirmados na versão serial disponível. `bin/tests/test_hook_stop_borda.sh:609`. |
| 46 mutantes | Confirmadas 46 chamadas, além dos 18 controles. `bin/tests/test_hook_stop_borda.sh:638-734`. |
| Esperas | A referência inclui o prazo de 5 s da trava, o timeout de 20 s, o FIFO de 30 s e o prazo de 1 s da coleta. `bin/hook_stop_fila1.py:1081-1091`, `bin/tests/test_hook_stop_borda.sh:234,275,579`. |
| Filhos mortos ou sem resultado | A candidata precisa distinguir falha de execução da morte esperada do mutante. Na versão serial, o mutante é julgado pelo retorno do caso. `bin/tests/test_hook_stop_borda.sh:622-635`. |
| Isolamento concorrente | A versão serial reutiliza raízes por caso dentro de `_tmp`. A candidata precisa garantir uma raiz independente para cada execução concorrente, inclusive controles e mutantes. `bin/tests/test_hook_stop_borda.sh:37,53-54,271-275,623`. |

A equivalência dessas quatro propriedades na candidata `59bbe3153`, seu diff contra o cb1 e o tempo resultante estão [nao verificado]. A cópia disponível apresenta os laços seriais em `bin/tests/test_hook_stop_borda.sh:616-638`.

A meta de 200 s continua sendo critério de encerramento da obra. O teto do selo borda permanece em 300 s. Segunda queda por teto com VM vazia estaciona somente o cb1. `x_3_aval.txt:9-14`, `bin/suite_impacto_host.sh:18-27`, `x_1_aval.txt:5`.

## 4. Validade do APROVA-DIFF durante mudanças de docs

**Sim, condicionada à igualdade do digest coberto.**

O digest é calculado sobre os registros em bytes do diff entre a base e a árvore candidata. Mudanças ordinárias em `app/docs/` são excluídas, preservando o recibo enquanto o restante do diff permanecer idêntico. Caminhos pétreos continuam cobertos. `bin/disjuntor.py:2576-2605`.

A validade concreta depende do digest recalculado no merge, dos recibos de todas as obras e dos demais portões do pouso. `bin/disjuntor.py:2490-2500,2654-2694`. Os recibos reais estão [nao verificado].

## Parecer

**LEI:** devolver ao chat a antecipação do opus final prevista em x_1(2) e no PRONTO. `.claude/skills/cura-e-selos/SKILL.md:50-57`.

**TÉCNICA:** colher o diff da borda1 para completar a conferência. Se bloquear, aplicar x_1(3) e seguir com o cb1 no horário previsto, sem a borda1. `x_1_aval.txt:4`.

## 21/12 21:49 · sessao 0a6894a4f71d · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: apos CLEAR, colher DIA e O121, garantir rota exclusiva na pista 2 | onde: bin/suite.sh:551-606

**Aval de ORDEM conferido.** Nenhuma divergência de lei identificada. Há um desencaixe técnico na seleção automática da pista que a sessão precisa resolver antes de lançar os testes. (`x_1_aval.txt:1-8`; `bin/suite.sh:551-653`)

## 1. Alcance da emenda

As referências `x_1` a `x_4` abaixo correspondem aos anexos fornecidos, contando as linhas desde o cabeçalho de cada aval.

### x_2 — PARALELO-ABRE-NO-COMBOIO

| Item | Veredito |
|---|---|
| 1 | DIA e O121 ganham abertura antecipada para construção e teste. Para as demais, permanece a abertura no pouso do cb1 ou na segunda queda com VM vazia. (`x_1_aval.txt:1-3`; `app/docs/BACKLOG.md:10`) |
| 2 | Após o cb1, permanece o paralelo entre FÁBRICA e PRODUTO. Durante o TXT, aplica-se a reserva específica do x_1, uma vaga construtora para cada lado, com precedência do TXT. (`x_2_aval_2020.txt:3`; `x_1_aval.txt:4`) |
| 3 | Permanece integral a exclusividade da VM durante bateria de host, inclusive a proibição de lançar Codex e pousar produto durante a bateria. A restrição antecipada do produto à pista 2 é mais específica. (`x_2_aval_2020.txt:4`; `x_1_aval.txt:4-7`) |
| 4 | Permanece o trabalho da SELOS-LENTOS. O RELATO registra borda1 com 18 casos, 46 mutantes e esperas nominais de 164 para 60 segundos. Medição real ainda pendente. (`app/docs/RELATO.md:11228`) |

### x_3 — FOCO-NO-TXT

- **Item 1:** prioridade do TXT preservada, atualmente concentrada em INTERVALO e REV1. (`x_4_aval_1858.txt:2`; `app/docs/RELATO.md:19`)
- **Item 2:** emenda exclusiva para DIA e O121. LOTE, RESOLVER-F1, PIRÂMIDE e demais continuam na espera registrada. (`x_1_aval.txt:3`; `app/docs/RELATO.md:20-30`)
- **Itens 3 e 4:** a ordem atual de pouso segue os cortes posteriores do TXT. A frase do item 4 que adiava a entrada da fatia O121 precisa receber a mesma ressalva de abertura antecipada para construção e teste. O próprio x_1 resolve esse ponto expressamente. É ajuste de redação do alcance da emenda. (`x_3_aval_1145.txt:5-6`; `x_1_aval.txt:1-5`; `app/docs/RELATO.md:11250-11259`)
- **Item 5:** permanece o mensal das competências 11 e 12, reversão e linha PODE-EMITIR. Permanecem os portões RED, DIFF, verificador, opus final e inteira aplicáveis. (`x_3_aval_1145.txt:7-9`; `CLAUDE.md:162-172`)

### x_4 — TXT-ECONOMIA-PRODUTO-V2

- **Tempo 1:** ganha a exceção das duas obras. TXT permanece prioritário em todos os recursos. (`x_1_aval.txt:3-4`; `x_4_aval_1858.txt:2-4`)
- **Tempo 2:** continua após PODE-EMITIR, com cb1 primeiro, PROVA-POR-ENTRADA, registro do runner e demais trabalhos da FÁBRICA. A regra do teto permanece integral. (`app/docs/BACKLOG.md:3005`; `x_4_aval_1858.txt:5-14`)
- **Tempo 3:** DIA e O121 antecipam sua construção. A ordem das demais obras e a abertura modificada pelo x_2 permanecem. A sequência de gd aprovada continua sujeita aos portões de integração e pouso. (`x_4_aval_1858.txt:15-20`; `app/docs/BACKLOG.md:9-10`)

**PODE-EMITIR é condição necessária para pousar o produto.** A prioridade do cb1 e os demais portões de pouso também continuam valendo. (`x_1_aval.txt:5-8`; `app/docs/BACKLOG.md:3005`)

O ! da DIA permanece limitado aos 14 sítios autorizados, sob as quatro invariantes. A O121 conserva o envelope do GERAR-TXT-NAO-FECHA, restrito ao gravado da pessoa tocada pelo ato autorizado. (`app/docs/CORTES.md:928`; `app/docs/BACKLOG.md:1413`; `CLAUDE.md:119`)

## 2. Vaga, pista e lei viva

### Lei — confere

- O dial da cópia é de duas vagas construtoras. Reservar uma ao TXT é decisão de ordem compatível com o corte vigente. (`bin/codex_vagas.conf:1`; `app/docs/CORTES.md:811`; `.claude/skills/fila-e-dossie/SKILL.md:16-27`)
- O adiamento do pouso cabe na janela expressamente prevista pela L-105. A razão deve constar no RELATO. (`app/docs/LEIS.md:133`; `.claude/skills/raias-e-pouso/SKILL.md:47-51`)
- A árvore certificada deve corresponder à árvore que pousará. Os pousos permitidos de INTERVALO e REV1 podem exigir nova integração e certificação das cópias do produto. (`.claude/skills/raias-e-pouso/SKILL.md:43-46`)

### Encaixe técnico

| Componente | Comportamento da cópia |
|---|---|
| Wrapper Codex | Guarda o teto global de dois construtores, sem distinguir TXT de produto. (`bin/codex_pergunta.sh:616-623,752-770`) |
| `suite.sh` | Prefere pista3, depois pista 2, admitindo fila estimada. (`bin/suite.sh:553,589-606`) |
| Falha antes do aceite | Pode tentar a outra pista e transbordar para a VM. (`bin/suite.sh:636-653,824-835`) |
| `ACORDA_GERACAO` | Impede o fallback para a VM no fluxo ACORDA, porém mantém a seleção das duas pistas. (`bin/suite.sh:399-408,553,829-832`) |

**A chamada normal de `suite.sh` não garante a restrição do aval.** A sessão precisa: [nao verificado]

1. Conferir as leases existentes e admitir no máximo um construtor de produto, contando DIA e O121 juntas. Preservar os processos já em voo. (`bin/codex_pergunta.sh:752-770`; `app/docs/CORTES.md:811`)
2. Conferir a disponibilidade real da pista 2 e a precedência do TXT antes de cada bateria, inclusive dos mutantes. (`bin/suite.sh:497-525`; `x_1_aval.txt:4`)
3. Usar um lançamento com destino explícito `pista`, pelo protocolo existente de SHA, `pede`, `espera` e `log`. Se a sessão não dispuser de lançamento que assegure esse destino, o teste espera. A disponibilidade atual desse caminho e a reserva de vaga sem corrida estão [nao verificado]. (`bin/suite.sh:374-385,417-429,665-678`)
4. Conferir os encadeamentos da volta. Ela contém Ruff local e pode executar selos de host conforme o diff, antes da rota Django. Etapa que exigir VM deve aguardar autorização de uso, preservando a prova exigida. (`bin/volta_intermediaria.sh:44-83`; `bin/suite_impacto.py:289-306`)
5. Manter jobs destacados, rc em arquivo e colheita pela espera única. (`.claude/skills/raias-e-pouso/SKILL.md:59-66`; `CLAUDE.md:256-267`)

## 3. Leitura e verificador contam na vaga?

**Não contam na vaga construtora.** Leitura, censo, sonda e verificador usam os slots gerais do wrapper, cujo teto default é seis. Somente o construtor passa pela admissão das duas vagas. (`bin/codex_pergunta.sh:147,541,608-623,1008-1040`)

Todos continuam sujeitos à prioridade do TXT e à exclusividade durante bateria de host. (`x_1_aval.txt:4`; `x_4_aval_1858.txt:11-14`)

## 4. PRONTO

**O critério é verificável. Seu cumprimento está [nao verificado].**

A cópia ainda contém:

- CLEAR devido e parada registrada. (`app/docs/RELATO.md:1,5`)
- DIA e O121 com as esperas antigas. (`app/docs/RELATO.md:20,26`)
- ga4, gb2 e censo_c1 com rc 0 registrados, pendentes de colheita efetiva. (`app/docs/RELATO.md:1483-1484,1491`)

Para comprovar o PRONTO, a sessão deve mostrar um job próprio efetivamente rodando por obra e as duas linhas de espera atualizadas, respeitando a única vaga construtora de produto. É possível uma obra estar em teste enquanto a outra ocupa a vaga construtora. O rc antigo, sozinho, não comprova job vivo. (`x_1_aval.txt:9`; `bin/codex_vagas_estado.py:5-9`)

## Fecho

- **LEI:** nenhuma divergência identificada no corte de ordem. A parada relativa à retenção da competência 11 conserva seu alcance sobre PODE-EMITIR. (`app/docs/RELATO.md:3`)
- **ENCAIXE TÉCNICO:** adequar a seleção da pista e os lançamentos antes de testar, mantendo a fila e os limites do corte. (`bin/suite.sh:551-653`)

## 21/12 21:44 · sessao 1a9696160814 · REV1-REVERSAO-11-12 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: conferir as duas fotos antes do primeiro apply | onde: bin/snapshot_o263_comp10.py:124-154

Roteiro para execução pela sessão. Os comandos abaixo ficam como texto. O estado de produção, os pousos e os resultados das sondas estão [nao verificado].

## 0. Condições de entrada

INTERVALO pousa primeiro, REV1 em pouso próprio depois. Antes do pouso da REV1, conferir a condição para aproveitar a bateria de host anterior. (`x_1_aval_2050.txt:4-5`, anexo fornecido.) [nao verificado]

```bash
git diff --exit-code 2bd2ef330 main -- bin/ .claude/ CLAUDE.md
```

Registrar o resultado no RELATO. Diferença encontrada exige retorno ao Ronald antes de outra bateria. (`x_1_aval_2050.txt:4`.)

## 1. Foto das competências 11 e 12

No host de produção, preparar os instrumentos no container Django. (`bin/snapshot_o263_comp10.py:4-6`, `bin/gerar_mapa_juizes.py:5-6`.)

```bash
docker cp bin/snapshot_o263_comp10.py saas_core:/tmp/snapshot_o263_comp10.py
docker cp bin/restore_o263_comp10.py saas_core:/tmp/restore_o263_comp10.py

docker exec -e PYTHONPATH=/app -e DJANGO_SETTINGS_MODULE=config.settings.saas \
  saas_core python /tmp/snapshot_o263_comp10.py --schema juliani --mes 11 --ano 2026

docker exec -e PYTHONPATH=/app -e DJANGO_SETTINGS_MODULE=config.settings.saas \
  saas_core python /tmp/snapshot_o263_comp10.py --schema juliani --mes 12 --ano 2026
```

- Grava `/app/logs/reversao_o263_juliani_comp11_2026.json` e `/app/logs/reversao_o263_juliani_comp12_2026.json`. (`bin/snapshot_o263_comp10.py:19,70-73`)
- Recusa competência inválida, banco diferente de `saas_hasner`, schema inválido, competência na guarda, empresa inválida, alvo sem colaboradores e sobrescrita de foto existente. (`bin/snapshot_o263_comp10.py:29-67,111-139,150-154`)
- Imprime SHA256, bytes, alvo por empresa, marcos de exportação/tranca, comando do recálculo com IDs congelados, quantidade de mensais, colaboradores sem mensal e diários motor+oráculo. (`bin/snapshot_o263_comp10.py:173-202`)

**Achado:** a foto pode ter colaboradores e zero mensais ou diários. A impressão existente contabiliza o conteúdo da própria foto. Falta a conferência independente exigida pelo aval. (`bin/snapshot_o263_comp10.py:137-149,201-202`, `x_1_aval_2050.txt:3`.)

## 2. Conferência obrigatória das duas fotos

A sonda monta `/app/logs` em tmpfs próprio e recebe um único arquivo Python. A foto do container vivo precisa chegar como conteúdo desse arquivo. (`bin/sonda_leitura.sh:203,214-240`.)

Comandos futuros no host, usando diretório privado e o corpo Python apresentado abaixo. (`bin/sonda_leitura.sh:71-88,214-240`.)

```bash
umask 077
dir=logs/REV1-REVERSAO-11-12
mkdir -p "$dir"

for m in 11 12; do
  docker cp "saas_core:/app/logs/reversao_o263_juliani_comp${m}_2026.json" \
    "$dir/foto${m}.json"
  sha256sum "$dir/foto${m}.json"
done
```

Conferir cada SHA256 com a respectiva linha `SNAPSHOT`. (`bin/snapshot_o263_comp10.py:199`.)

**Texto de `corpo_confere.py`**. Reutiliza a serialização da REV1, o universo oficial e as duas versões de DiaPago. Compara contagens, identidades e conteúdo das linhas numa transação consistente de leitura. (`bin/snapshot_o263_comp10.py:76-108,124-149`.)

```python
import base64
import json
import types
from collections import Counter
from django.db import connection, transaction
from ponto.services.fechamento import universo_da_competencia

n = (0, 0, 0)
iguais = False

try:
    foto = json.loads(base64.b64decode(FOTO_B64, validate=True))
    snap = types.ModuleType("snapshot_o263_comp10")
    exec(compile(base64.b64decode(SNAPSHOT_B64, validate=True),
                 "snapshot_o263_comp10.py", "exec"), snap.__dict__)

    alvo = foto["alvo"]
    ids = [r["colaborador_id"] for r in alvo]
    esperado = (len(alvo), len(foto["fechamento_mensal"]),
                len(foto["dia_pago"]))

    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cur.execute("SELECT current_database(), current_schema()")
            ambiente = tuple(cur.fetchone())

        universo = universo_da_competencia(MES, 2026, foto["empresa"])
        atual = list(universo.order_by("pk").values_list("pk", "empresa_id"))
        fm, dp = snap.estado(MES, 2026, ids)
        n = (len(atual), len(fm), len(dp))

    def linhas(registros):
        return Counter(json.dumps(r, sort_keys=True) for r in registros)

    iguais = (
        foto["formato"] == 2
        and foto["competencia"] == f"{MES:02d}/2026"
        and ambiente == ("saas_hasner", "juliani")
        and ambiente == (foto["banco"], foto["tenant"])
        and atual == [(r["colaborador_id"], r["empresa_id"]) for r in alvo]
        and all(x > 0 for x in n)
        and n == esperado
        and linhas(fm) == linhas(foto["fechamento_mensal"])
        and linhas(dp) == linhas(foto["dia_pago"])
    )
    print("FOTO", esperado, "BANCO", n)

except Exception as exc:
    print("FOTO-ERRO", type(exc).__name__)

print(f'FOTO-CONFERE comp={MES} colabs={n[0]} mensais={n[1]} '
      f'diarios={n[2]} iguais={"sim" if iguais else "nao"}')

if not iguais:
    raise SystemExit(1)
```

Montagem e execução pela porta existente, sem `--sombra`. A inclusão do código do snapshot permite reutilizar `estado()` dentro do container da sonda. (`bin/snapshot_o263_comp10.py:97-108,205-206`, `bin/sonda_leitura.sh:56-59,235-240`.)

```bash
for m in 11 12; do
  {
    printf 'MES = %s\nFOTO_B64 = "' "$m"
    base64 -w0 "$dir/foto${m}.json"
    printf '"\nSNAPSHOT_B64 = "'
    base64 -w0 bin/snapshot_o263_comp10.py
    printf '"\n'
    cat "$dir/corpo_confere.py"
  } > "$dir/confere${m}.py"

  bin/sonda_leitura.sh "$dir/confere${m}.py" || break
done
```

**Portão do Ronald `!`**. Exigir as duas linhas `FOTO-CONFERE`, cada uma com três contagens positivas e `iguais=sim`. Qualquer falha significa `PAREI ! REV1-REVERSAO-11-12` antes de recalcular qualquer uma das competências. (`x_1_aval_2050.txt:3`.) Script ainda sem ensaio de execução [nao verificado].

## 3. Recálculo oficial

Usar exatamente os IDs impressos em `Escopo do recálculo` de cada foto. (`bin/snapshot_o263_comp10.py:180-188`.)

```bash
docker exec saas_core python manage.py tenant_command recalcular_fechamento \
  --schema juliani --mes 11 --ano 2026 --colabs '<CSV da foto 11>' --apply

docker exec saas_core python manage.py tenant_command recalcular_fechamento \
  --schema juliani --mes 12 --ano 2026 --colabs '<CSV da foto 12>' --apply
```

A porta CLI chama o escritor oficial. Sem `--apply`, lê os totais existentes. (`app/ponto/management/commands/recalcular_fechamento.py:77-98,110-133`.)

| Trava ou insumo | Comportamento |
|---|---|
| `GUARDA_COMPETENCIA` | Contém 09/2026. Barra o caminho genérico na competência guardada e exportada. Alteração exige `!`. (`app/ponto/services/fechamento.py:39-55,774-775,850-854`) |
| Exportada | Fora da guarda, o serviço permite recálculo e publica a diferença ao DP. Exige DIFF prévio publicado para ato de frota. (`app/ponto/services/fechamento.py:698-717,754-765,1547-1548`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`) |
| Aprovações de HE | Decisões vigentes e recusas do sistema alimentam o motor. (`app/ponto/motor_calculo_v2.py:1570-1592`) |
| Edição do DP | Célula editada é insumo. O mensal oficial preserva status, aprovação e observação, atualizando os campos calculados. (`app/ponto/portas/celula.py:53-55`, `app/ponto/services/fechamento.py:828-831,1387-1435`) |

O recálculo cria mensal ausente, atualiza o existente e substitui os DiaPago do colaborador, competência e versão por `delete` e `bulk_create`. Falha na lavra do motor desfaz o mensal daquele colaborador. O oráculo usa savepoint separado. (`app/ponto/services/fechamento.py:1192-1200,1385-1566`, `app/ponto/services/dia_pago.py:394-395`.)

O comando imprime processados e deltas e grava o antes/depois em `/app/logs/recalculo/recalculo_MM-YYYY_<timestamp>.json`. Esse arquivo nasce após o apply. (`app/ponto/management/commands/recalcular_fechamento.py:42,133-167`.)

### Concorrência

Há caminhos automáticos capazes de recalcular no meio da operação.

- `consumir_eventos_celula`, a cada minuto, atende regenerações pendentes na competência do evento. (`app/config/crons.py:429`, `app/chamados/reconciliador.py:1744-1769`)
- `gerar_celulas`, às 05:50, recalcula os colaboradores das células tocadas. (`app/config/crons.py:467`, `app/ponto/portas/celula.py:1400-1411,1469-1494`)
- `lavrar_he_pendente --apply` considera a corrente e a anterior ainda não exportada. Uma revogação de recusa do sistema aciona recálculo. (`app/config/crons.py:1696`, `app/ponto/services/he_pendente_lavrado.py:186-215,330-347`, `app/ponto/portas/he.py:549-550`)

Conferir a execução desses elos e a fila de eventos na hora do ato. A disponibilidade de uma janela estável em produção está [nao verificado].

## 4. Provar o recálculo contra `diff_b1`

O anexo informa impacto de 129 colaboradores e aproximadamente −26.345 minutos de intra na 11, atribuído a `classifica_tr5b`. (`x_1_aval_2050.txt:7`.) A saída detalhada de `diff_b1`, seus comandos e a correspondência com a árvore efetivamente pousada estão [nao verificado].

A prova deve seguir esta ordem.

1. Recuperar da sessão o resultado esperado do DIFF aprovado, por competência, empresa, colaborador, dia e rubrica. A medida de efeito entre motores e a diferença do gravado são grandezas distintas. (`app/ponto/services/diff_frota.py:3-25,101-126`)
2. Reler o pós-apply pela mesma função `snapshot.estado(mes, ano, ids_da_foto)`, usando a sonda do item 2. (`bin/snapshot_o263_comp10.py:97-108`)
3. Comparar o gravado posterior com o resultado NOVO esperado. Conferir também o delta pós − pré contra NOVO − GRAVADO, na mesma precisão dos campos. (`app/ponto/services/diff_frota.py:101-126`, `app/ponto/services/fechamento.py:1216-1221,1247-1251`)
4. Registrar ausentes, recusados, diferenças e totais por empresa. A quantidade `processados` sozinha é insuficiente para provar a lavra do oráculo. (`app/ponto/services/fechamento.py:1530-1566`)

Se os insumos da sombra diferirem da produção, a igualdade fica [nao verificado] até uma medida sobre a mesma base. Quem recusar deve ficar identificado com competência, colaborador e motivo. DIFF que surpreende vai a `PAROU: <motivo>` nos PENDENTES. Violação do critério autorizado exige `!`. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20-39`.)

Antes do recálculo, cumprir ainda a lista dos não marcados que continuam com rubrica 243 e os avisos de col255, col282 e col504 ao DP. A entrega destas listas está [nao verificado]. (`x_1_aval_2050.txt:6`.)

## 5. Selo dos leitores

Rodar após ambos os recálculos e suas provas, deixando a competência 11 por último.

```bash
docker exec saas_core python manage.py tenant_command selo_leitores_no_mesmo_numero \
  --schema=juliani --mes 12 --ano 2026 --origem manual

docker exec saas_core python manage.py tenant_command selo_leitores_no_mesmo_numero \
  --schema=juliani --mes 11 --ano 2026 --origem manual
```

Também aceita `--empresa <pk>`. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:66-91`.)

Compara tela × PDF, topo × coluna, presença no builder, calendário × espelho, minuto em duas rubricas e cartão × TXT. O último contador pertence à competência inteira e é contado uma vez. Publica também as testemunhas de DiaPago, badge, HE e dias em aberto. (`app/folha/porta_export.py:713-780`.)

O selo grava carimbo e atualiza o retrato de HE. Exigir `SELO VERDE` literal, pois existe também saída `SEM VEREDITO`. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29-60,250-257,360-388`.)

## 6. PODE-EMITIR, competência 11

O juiz existente é `estado_da_porta(empresa, 11, 2026)`. `PRONTA` exige tentativa concluída, carimbo de hoje correspondente à tentativa e zero falhas. (`app/folha/porta_export.py:1367-1407`.)

Texto de sonda para levantar o estado e a lista por empresa, sem nomes nem CPF. (`app/folha/fora_da_folha.py:129-178`, `app/folha/export.py:1136-1151`.)

```python
from django.utils import timezone
from colaboradores.models import Empresa
from folha.porta_export import estado_da_porta
from folha.fora_da_folha import dias_que_seguram

for e in Empresa.objects.filter(ativa=True).order_by("pk"):
    estado = estado_da_porta(e, 11, 2026)
    u = dias_que_seguram(e, 11, 2026, hoje=timezone.localdate())
    retidos = [i for i in u["itens"] if i["status"] == "fora"]
    carimbo = estado["carimbo"]

    print(e.pk, estado["codigo"],
          carimbo.valor if carimbo else None,
          "aptos", u["entram"], "retidos", len(retidos))

    for i in retidos:
        print("RETIDO", e.pk, f"col{i['colaborador_id']}",
              i["motivo"], i.get("dias_he_sem_decisao", []),
              u["dias"].get(i["colaborador_id"]))
```

Executar pela porta `bin/sonda_leitura.sh <arquivo.py>`. A lista dos retidos por HE tem motivo, dias e minutos próprios. (`app/folha/export.py:1140-1151`, `bin/sonda_leitura.sh:56-59`.)

Escrever no `app/docs/RELATO.md`, no mesmo marco da prova de frota, uma linha por empresa. (`app/docs/PROMPTS.md:4180`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24`.)

Modelo proposto, com campos a preencher pelas provas reais.

```text
PODE-EMITIR comp=11/2026 empresa=<id> estado=PRONTA
falhas=0 tentativa=<id> aptos=<n> retidos=<n>
fotos_conferidas=11,12 diff_b1=<prova> recusas=0
selo=<prova> lista_retidos=<arquivo:linha>
```

Empresa sem `PRONTA` ou sem elegíveis deve ter seu impedimento registrado. A geração ainda possui guardas de integração, ausência de eventos e layout. (`app/folha/views.py:163-190,263-277`.)

**Lista dos 11 retidos:** citar a lista nominal por `colNN`, empresa, motivo e dias/minutos quando aplicáveis. O número 11 e suas identidades estão [nao verificado] no dado fornecido. A HE sem decisão retém individualmente pelo juiz do export. (`app/folha/export.py:1136-1151`.)

## 7. Reversão

Primeiro ensaiar a volta com a foto conferida.

```bash
docker exec -e PYTHONPATH=/app -e DJANGO_SETTINGS_MODULE=config.settings.saas \
  saas_core python /tmp/restore_o263_comp10.py --schema juliani --mes 11 --ano 2026 --dry

docker exec -e PYTHONPATH=/app -e DJANGO_SETTINGS_MODULE=config.settings.saas \
  saas_core python /tmp/restore_o263_comp10.py --schema juliani --mes 12 --ano 2026 --dry
```

O DRY escreve dentro de transação revertida. Confere o resultado restaurado e o retorno ao estado anterior. (`bin/restore_o263_comp10.py:140-176,179-205`.)

Para efetivar a reversão da competência afetada, usar o mesmo comando com `--apply`.

```bash
docker exec -e PYTHONPATH=/app -e DJANGO_SETTINGS_MODULE=config.settings.saas \
  saas_core python /tmp/restore_o263_comp10.py --schema juliani --mes 11 --ano 2026 --apply

docker exec -e PYTHONPATH=/app -e DJANGO_SETTINGS_MODULE=config.settings.saas \
  saas_core python /tmp/restore_o263_comp10.py --schema juliani --mes 12 --ano 2026 --apply
```

A reversão restaura os derivados mensais pela porta oficial, apaga mensais nascidos após a foto e recompõe os diários motor/oráculo. Divergência aborta a transação inteira. (`bin/restore_o263_comp10.py:122-176`.)

**Proibições e `!` do Ronald**

- Foto vazia ou divergente da conferência. **Restore proibido**, inclusive como alternativa para contornar o teste faltante. (`x_1_aval_2050.txt:2-3`) [nao verificado]
- Alteração incompatível da identidade do alvo ou dos campos administrativos. O restore valida e recusa. (`bin/restore_o263_comp10.py:44-119`)
- Competência guardada, mudança retroativa de escala/vínculo, ampliação do escopo ou atalho nas guardas. Exigem `!`. (`CLAUDE.md:189-192`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`.)

O saldo do teste de APPLY da foto vazia permanece para o BACKLOG após o PODE-EMITIR, conforme o aval de 20:50. (`x_1_aval_2050.txt:2`, `bin/tests/test_reversao_o263.sh:351-365`.)

## 21/12 21:42 · sessao 0b7ddd3dc6b1 · - · - · origem=Ronald (tmux)

### Item 3 — recálculo

Após as duas fotos conferidas, executar o comando de escopo congelado que cada snapshot imprime, acrescentando `--apply` (`bin/snapshot_o263_comp10.py:173-188`).

```bash
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema juliani --mes 11 --ano 2026 --colabs '<IDs da foto 11>' --apply
docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema juliani --mes 12 --ano 2026 --colabs '<IDs da foto 12>' --apply
```

Preservar também `--empresa` se a foto tiver esse filtro. A porta CLI chama o mesmo escritor do botão. A lista restringe o universo vigente, de modo que saídas do universo precisam ser detectadas antes do apply (`app/ponto/management/commands/recalcular_fechamento.py:77-98,110-133`, `app/ponto/views.py:1252-1279`, `app/ponto/services/fechamento.py:750-753`).

- **Guarda:** apenas 09/2026 consta de `GUARDA_COMPETENCIA`. A guarda barra escrita em empresas exportadas da competência registrada. Alterá-la exige `!` (`app/ponto/services/fechamento.py:39-55,774-775,850-854`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`).
- **Exportada:** fora da guarda, o serviço recalcula e publica a diferença ao DP. `--motivo-exportada` alimenta a trilha. A ajuda dessa flag conserva a descrição antiga de recusa (`app/ponto/services/fechamento.py:698-717,754-765,1547-1548`, `app/ponto/management/commands/recalcular_fechamento.py:87-88,127-132`).
- **HE:** as decisões são insumos do cálculo. O motor lê decisões vigentes e recusas do sistema. Decisão humana de HE aciona recálculo por evento (`app/ponto/motor_calculo_v2.py:1570-1592`, `app/ponto/portas/he.py:249-250`).
- **DP:** a aprovação do fechamento preserva status, autor, data e observação durante o recálculo oficial. O modelo impede edição via `save()` de mensal aprovado. A edição humana da célula é insumo identificado por `origem='editada'` (`app/ponto/services/fechamento.py:1387-1435`, `app/ponto/models.py:497-506`, `app/ponto/portas/celula.py:14-16,53-55`).
- **Escrita:** cria mensal ausente com status aberto, atualiza campos derivados dos existentes e substitui os `DiaPago` da competência, colaborador e versão, por `delete` e `bulk_create`. Uma falha na lavratura motor desfaz o mensal daquele colaborador. O oráculo usa savepoint separado (`app/ponto/services/fechamento.py:1192-1200,1405-1440,1444-1566`, `app/ponto/services/dia_pago.py:394-395`).
- **Prova:** o comando imprime processados e deltas e grava JSON antes/depois em `/app/logs/recalculo/`. Esse arquivo é escrito após a aplicação. `processados` sozinho não prova sucesso da lavra do oráculo (`app/ponto/management/commands/recalcular_fechamento.py:42,133-167`, `app/ponto/services/fechamento.py:1530-1566`).

### Concorrência

O comando de frota não tem cron próprio (`app/config/crons.py:1239-1249`). Há três concorrentes confirmados no código.

- `consumir_eventos_celula`, a cada minuto, pode processar regeneração pendente e recalcular seu colaborador na competência do evento (`app/config/crons.py:429`, `app/chamados/reconciliador.py:1701,1744-1769`).
- `gerar_celulas`, às 05:50, usa as janelas correntes das empresas e recalcula colaboradores com células tocadas (`app/config/crons.py:467`, `app/ponto/management/commands/gerar_celulas.py:290-301`, `app/ponto/portas/celula.py:1400-1411,1469-1494`).
- `lavrar_he_pendente --apply` considera a competência corrente e a anterior quando ainda não exportada. Se revogar uma recusa do sistema, aciona recálculo financeiro (`app/config/crons.py:1696`, `app/ponto/services/he_pendente_lavrado.py:186-215,330-347`, `app/ponto/portas/he.py:549-550`).

O `pre_fechamento` das 05:35 produz a pauta do DP (`app/config/crons.py:447`, `app/folha/management/commands/pre_fechamento.py:9-14`). Execução real dos crons, eventos pendentes, marcos e cortes de cada empresa em produção [nao verificado].

## 21/12 21:42 · sessao fd757ac08659 · - · - · origem=Ronald (tmux)

**4. Prova do recálculo.** O `diff_b1` e a saída detalhada dele estão [nao verificado]. Usar a foto prévia e reler `snapshot.estado(mes, ano, ids_da_foto)` após o apply, comparando cada colaborador, campo mensal, rubrica diária e universo com o resultado esperado da sombra (`bin/snapshot_o263_comp10.py:97-108`). A identidade é pós = NOVO ou pós − pré = NOVO − GRAVADO. O efeito motor × motor não inclui deriva (`app/ponto/services/diff_frota.py:3-25,101-126`). A igualdade dos totais isoladamente não prova igualdade da frota. Documentar recusas e desvios por empresa, competência e colaborador no RELATO/PENDENTES, com `!` quando houver violação de critério autorizado (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20-39`).

**5. Selo.**

```bash
docker exec saas_core python manage.py tenant_command selo_leitores_no_mesmo_numero --schema=juliani --mes 12 --ano 2026
docker exec saas_core python manage.py tenant_command selo_leitores_no_mesmo_numero --schema=juliani --mes 11 --ano 2026
```

Pode acrescentar `--empresa <pk> --origem manual` (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:66-91`). Mede e grava carimbo por empresa e competência, inclusive retrato HE (`:29-60,250-257`). Compara tela/PDF, topo/coluna, builder, calendário/espelho, dupla rubrica e cartão/TXT (`app/folha/porta_export.py:713-780`). Os contadores de DiaPago, HE e dias em aberto são publicados. O cartão/TXT conta uma vez por competência. Exigir saída literal `SELO VERDE`, pois pode haver `SEM VEREDITO` com sucesso de processo (`selo_leitores_no_mesmo_numero.py:360-388`).

**6. PODE-EMITIR.** A porta é `estado_da_porta(empresa,11,2026)` e exige PRONTA, carimbo de hoje, tentativa coincidente e zero falhas (`app/folha/porta_export.py:1367-1407`). O `classificar_export` é a leitura existente que identifica cada pessoa apta ou retida (`app/folha/export.py:879-906,954-966`). HE retida traz `he_sem_decisao` e dias/minutos (`:1109-1151`). A linha por empresa é requerida pelo `app/docs/PROMPTS.md:4180`. Registrar no RELATO a prova da frota (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24`). Os IDs dos 11 retidos estão [nao verificado].

## 21/12 21:42 · sessao 53b760eb9338 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 11 | proximo: devolver ao Ronald a falta da porta antes do PODE-EMITIR | onde: app/folha/export.py:1087

**Universo:** IDs 87, 255, 282, 327, 522, 819, 865, 885, 932, 933 e 934. São 57 dias e 1.140,7 minutos cobrados a mais, conforme `x_1_lista.md:7,11-78` (anexo fornecido). A retenção efetiva dessas pessoas em produção é [nao verificado].

### 1. Existe retenção individual por decisão declarada?

**Não.** O classificador contempla motivos de rescisão, cadastro, código Domínio, férias com batida, espelho, homologação e HE sem decisão. A tela de emissão recebe apenas empresa, mês e ano. (`app/folha/export.py:983-1151`, `app/folha/views.py:125-150`).

Falta um ato persistido de retenção por pessoa e competência, com motivo declarado, autoria, trilha e possibilidade de liberação, reconhecido pelo classificador do export. (`app/folha/export.py:1087-1151`, `app/docs/LEIS.md:65`).

### 2. Quais retenções existem?

| Porta existente | O que grava ou produz | Serve para x_1? |
|---|---|---|
| Por dia — **Cobrar este dia** | Rejulga o dia, emite pergunta/chamado quando existe fundamento e registra `cobrar_dia_manual`. | Fundamento acusador nos 57 dias [nao verificado]. (`app/chamados/services/cobrar_dia.py:27-70`) |
| Por célula | O veredito acusador ou a ausência de célula/veredito pode produzir `furo_espelho`. O recálculo materializa `motivos_espelho`. | Depende do estado real da célula. (`app/folha/export.py:1404-1484`, `app/ponto/services/fechamento.py:1325-1328`) |
| Por pausa | A L-033 isenta a retenção quando faltam exclusivamente marcos de intervalo, satisfeitas as demais condições. | Não oferece retenção pela cobrança excessiva medida no anexo. (`app/folha/export.py:1322-1347`, `app/docs/LEIS.md:83`) |
| HE sem decisão | Retém a pessoa enquanto houver dia enquadrado na pendência. Autorizar ou recusar grava `DecisaoHE`, minutos, motivo e autor, liberando a pendência. | HE pendente nos 11 IDs [nao verificado]. (`app/folha/export.py:1109-1151`, `app/ponto/portas/he.py:44-99,194-250`) |

A tela **Resolver dia**, acessível com `regularizar_batida`, permite declarar trabalho, falta ou ausência justificada. Pode alterar batidas, registrar ausência e encerrar perguntas, com trilha `veredito_celula`. Nenhuma dessas declarações representa a decisão x_1. (`app/ponto/views.py:3559-3578`, `app/ponto/services/veredito_celula.py:388-537`).

O veredito `cobranca_indevida` também existe, mas sua condição é uma cobrança de chamado sem lastro. O excesso aritmético de atraso ou saída antecipada pertence à L-093. (`app/ponto/supra_juiz.py:544-580`, `app/docs/LEIS.md:113`).

### 3. O que sai do TXT e o que o DP vê?

A retenção existente **exclui a pessoa inteira**, antes da montagem de rubricas e faltas. A rubrica 8069 corresponde à soma de atraso e saída antecipada. (`app/folha/export.py:400-416,828-857`).

O DP dispõe da prévia, PDF de retidos e retrato, com motivo, dias, detalhes e encaminhamento para resolução. A lista deriva do classificador. (`app/folha/views.py:339-451,903-929`, `app/folha/fora_da_folha.py:247-375`).

A lista x_1, por si só, não alimenta esses leitores. (`app/folha/previa.py:31-45`, `app/folha/export.py:1087-1151`).

### 4. Depois do pouso da cura [nao verificado]

- **Segundo TXT:** existe reemissão integral por empresa e competência. O comando `regerar_txt_dominio --aplicar` exige usuário e motivo, registra a nova versão e invalida a anterior, preservando seu conteúdo e hash. (`app/folha/management/commands/regerar_txt_dominio.py:35-60,90-129`, `app/folha/models.py:143-188`).
- **Complementar:** existe TXT parcial no comando de materialização de passivo validado, restrito aos casos materializados que mudaram em competência exportada. Falta uma emissão complementar genérica para pessoas retidas por decisão declarada. (`app/chamados/management/commands/materializar_passivo_validado.py:49-65,276-302`).
- **Reabertura:** reabrir uma pessoa altera sua aprovação para `aberto`. Ambos os estados, aberto e aprovado, são elegíveis ao export. (`app/ponto/services/fechamento.py:1669-1675`, `app/folha/export.py:799-840`).

O corte de 03/12 determina que o pouso de cura gere a lista das diferenças ao DP, sem TXT de reposição como consequência do pouso. (`app/docs/CORTES.md:739`).

### 5. O recálculo da competência 11 desfaz a retenção?

A competência 11 está fora da `GUARDA_COMPETENCIA`, restrita à 09/2026. Pode recalcular inclusive depois da emissão. (`app/ponto/services/fechamento.py:39-53,748-775`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:765`).

Os motivos de retenção do espelho são derivados novamente e a elegibilidade depende dos fatos e vereditos vigentes. Uma retenção existente pode desaparecer quando sua causa for resolvida. (`app/ponto/services/fechamento.py:1325-1328,1405-1435`, `app/folha/export.py:1404-1484`).

**Conclusão:** a decisão x_1 está documentada no anexo, mas falta a porta de produto capaz de garantir sua execução e persistência durante os recálculos da competência 11. (`app/folha/export.py:1087-1151`).

## 21/12 21:41 · sessao 45e8f258efe7 · - · - · origem=Ronald (tmux)

**RESUMO: achado 1 | proximo: conferir ambas as fotos pela sonda antes do recalculo | onde: bin/snapshot_o263_comp10.py:137-149**

Itens 1, 2 e 7 enviados ao agente principal, incluindo comandos, transporte da foto para a sonda e script textual de conferência.

O snapshot imprime contagens da própria foto, mas permite FM e DiaPago vazios quando o alvo contém colaboradores. A conferência independente exigida pelo aval precisa ocorrer antes de qualquer recálculo (`bin/snapshot_o263_comp10.py:137-149,199-202`; x_1 item 2).

A reversão com foto vazia está proibida pelo aval. O teste existente exercita DRY nesse caso (`bin/tests/test_reversao_o263.sh:351-365`). Nenhum comando de produção foi executado.

## 21/12 21:41 · sessao f198035f0acd · - · - · origem=Ronald (tmux)

- A exportação recebe empresa, mês e ano, sem opção de exclusão individual. O juiz determina quem entra, enquanto a aprovação funciona como carimbo. `app/folha/views.py:125-150,203-260`.
- O mapa de portas encaminha retenções existentes para tratamento de suas causas. `app/folha/portas_retencao.py:42-78,112-126`.
- Resolver dia registra trabalho, falta ou ausência justificada, com possíveis alterações de batidas e encerramento de perguntas. `app/ponto/services/veredito_celula.py:388-537`.
- Cobrar este dia rejulga a célula e cobra somente quando identifica fundamento. `app/chamados/services/cobrar_dia.py:27-70`.
- Gestão de HE autoriza ou recusa minutos por data, grava decisão e autoria e solicita recálculo. `app/ponto/portas/he.py:44-99,194-250`.
- A reabertura individual altera somente o carimbo de aprovação. `app/ponto/services/fechamento.py:1669-1675`. A reabertura do período abrange toda a empresa. `app/ponto/services/fechamento.py:1791-1811`.
- O recálculo deriva novamente os motivos do espelho. `app/ponto/services/fechamento.py:1325-1328,1405-1435`.

Nenhuma dessas portas oferece retenção declaratória de pessoa por competência. O estado efetivo dos onze IDs permanece [nao verificado].

## 21/12 21:41 · sessao ad59204816b9 · - · - · origem=Ronald (tmux)

**Bloqueia 11.** Não existe exclusão declarada de colaborador por competência entre os motivos consumidos pelo exportador. O juiz contempla rescisão, código Domínio, férias com batida, cadastro zero, furo de espelho, homologação e HE sem decisão. `app/folha/export.py:879-895,983-1151`.

- `cobranca_indevida` existe, mas representa chamado vivo sem lastro, conforme os códigos `COBRANCA_EM_DIA_SEM_TRABALHO` e `COBRANCA_SEM_FURO`. Cobrança excessiva de minutos de atraso/antecipada não é esse critério. `app/escala/models.py:1769-1778`, `app/ponto/supra_juiz.py:544-552,575-580`.
- A retenção pelo classificador exclui a pessoa inteira antes de gerar eventos e faltas. A rubrica 8069 soma atraso e antecipada. `app/folha/export.py:400-416,828-857`.
- `fora_da_folha` deriva a lista do mesmo juiz e apresenta motivos, datas, grupos e ações. `app/folha/fora_da_folha.py:150-178,247-300,318-375`.
- `regerar_txt_dominio` gera novamente o TXT integral por empresa e competência. Com `--aplicar`, exige usuário existente e motivo, registra novo TXT e invalida o anterior, mantendo hash e conteúdo. Não verifica perfil do usuário informado nem oferece seletor de pessoa. `app/folha/management/commands/regerar_txt_dominio.py:35-60,90-129`, `app/folha/models.py:143-188`.
- Existe comando de passivo validado com seletor de pessoas, mas seus TXT parciais destinam-se exclusivamente aos casos de passivo materializado e alterado em competência exportada, sem registro como vigente ou entrega ao DP. `app/chamados/management/commands/materializar_passivo_validado.py:49-65,276-302`.
- A competência 11/2026 não está na guarda especial de recálculo, restrita à 09/2026. A retenção decorre dos fatos e vereditos vivos, sem persistência de decisão declarada. `app/ponto/services/fechamento.py:39-53,698-728,1920-1932`, `app/folha/export.py:1096-1151,1467-1484`.

Estados, protestos e pendências efetivos dos 11 IDs em produção são [não verificado].

## 21/12 21:40 · sessao b4126040eefe · REV1-REVERSAO-11-12 · verificador · origem=Code

RESUMO: verde | proximo: certificar e pousar INTERVALO b1, depois REV1 | onde: CLAUDE.md:207 [nao verificado]

## 1. REV4 com teste faltante — VERDE [nao verificado]

A EMENDA-V3-1212-2015 admite saldo elegível, mas mantém como bloqueio a entrega obrigatória descumprida. O corte Ronald das 20:50 autoriza expressamente reclassificar **este caso específico** como saldo. A decisão é válida pela L-117. `CLAUDE.md:158-170`, `app/docs/BACKLOG.md:3394`, `app/docs/LEIS.md:140`, `x_1_aval.txt:2`.

O verif_rev4b demonstra falta de cobertura. O contraexemplo exige modificar o `if dry:` do restore para produzir o defeito. O APPLY normal e o rollback integrado passaram segundo o laudo. `x_3_verif_rev4b.md:14-18,26-38`.

A cópia disponível contém os instrumentos antigos, fixados na competência 10. A ausência de defeito na rev4 foi avaliada pelo laudo fornecido. Verificação independente de `cba5e88bc` [nao verificado]. `bin/snapshot_o263_comp10.py:40-41`, `bin/restore_o263_comp10.py:25-26`.

Destino correto do saldo: fatia da REV1 no BACKLOG, depois do PODE-EMITIR. `CLAUDE.md:168-170`, `x_1_aval.txt:2`.

## 2. Trava das fotos — VERDE [nao verificado]

A trava cobre operacionalmente o cenário do contraexemplo. Exigir mensais acima de zero exclui a condição vazia que faria o mutante reverter indevidamente as exclusões. A proibição de restaurar foto vazia fecha essa utilização até a fatia pousar. `x_3_verif_rev4b.md:16-18`, `x_1_aval.txt:3`.

Permanece faltando a prova automatizada do APPLY vazio com universo alterado. A igualdade das contagens também não demonstra, por si, a identidade dos registros. `x_3_verif_rev4b.md:14-18`.

## 3. Reaproveitamento da bateria de host — VERDE CONDICIONAL [nao verificado]

A regra geral exige bateria completa no pouso. O corte das 20:50 autoriza aproveitar a bateria da volta_rev4b mediante identidade dos três caminhos especificados. `app/docs/CORTES.md:746`, `x_1_aval.txt:4`.

O resultado informado das 21:35, diff vazio e RC 0, satisfaz a condição para a main medida. A bateria anterior registrou 143 selos verdes. `x_3_verif_rev4b.md:67`.

Para a junção com b1, vale o reaproveitamento se a identidade de `bin/`, `.claude/` e `CLAUDE.md` continuar satisfeita. A ausência de alteração em `bin/` pela b1 foi informada. A identidade dos outros dois caminhos após a junção [nao verificado].

Registrar a prova no RELATO. Se a condição falhar, voltar ao chat antes de outra bateria. A inteira da árvore que efetivamente pousará continua obrigatória. `x_1_aval.txt:4,8`, `.claude/skills/raias-e-pouso/SKILL.md:42-46`.

## 4. Ordem dos pousos — VERDE, com atualização factual [nao verificado]

**INTERVALO b1 primeiro, REV1 depois, em pousos próprios.** A ordem expressa do corte permanece vigente. O encaixe da REV1 sobre a nova candidata é decisão técnica do Code. `x_1_aval.txt:5`, `CLAUDE.md:207-211`.

Caducaram:

- A aprovação da árvore `498cc358a` como fundamento do próximo pouso. A tr6c ficou bloqueada e o BACKLOG determina a opção (b) em caso de reprovação. `x_4_triagem_tr6c.md:5-25`, `app/docs/BACKLOG.md:2940`.
- A utilização de eventual pouso armado da tr6c. Sua existência atual [nao verificado]. [nao verificado]
- O aproveitamento automático do parecer final anterior para certificar a b1. A aprovação deve corresponder à árvore efetiva, com nova inteira e opus final pelo rito. `.claude/skills/paradas-e-avais/SKILL.md:20-31`, `.claude/skills/cura-e-selos/SKILL.md:50-57`.

Na REV1, o `APROVA-DIFF` deve corresponder ao diff que pousará, gravado pelo verificador final da própria obra. A sessão não pode substituir esse escritor. `bin/disjuntor.py:2587-2603,2654-2694,2697-2707`.

## 5. Portões do recálculo e do PODE-EMITIR

**Antes do recálculo:**

- [ ] INTERVALO e REV1 no ar, na ordem autorizada, com os respectivos portões verdes. `x_1_aval.txt:5,8-9`.
- [ ] Fotos das competências 11 e 12, individualmente, com colabs, mensais e diários acima de zero e totais iguais aos do banco naquele instante. Divergência implica `PAREI !`. `x_1_aval.txt:3`.
- [ ] Lista individual dos não marcados que permanecem com rubrica 243, com o motivo de cada caso. `x_1_aval.txt:6`.
- [ ] Reversão e condições aplicáveis à competência exportada respeitadas. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-39`.

**Leituras paralelas e conclusão antes do PODE-EMITIR:**

- [ ] Conferir os quatro dias de col255 e col282. Confirmada a modalidade, registrar no alto da lista do DP com os minutos. `x_1_aval.txt:6`.
- [ ] Col504 na lista de cadastro do DP. `x_1_aval.txt:6`, `app/docs/LEIS.md:124`.
- [ ] Lista das 11 pessoas provadas retidas, com pessoa, dia e minutos, acrescida dos casos confirmados por `teto_classes`. Citar a lista no PODE-EMITIR e marcar o PAREI como RESPONDIDA. `x_2_resposta_teto.txt:1`.
- [ ] Recálculo concluído, prova de frota e selo dos leitores. Só então registrar `PODE-EMITIR` da competência 11. `x_1_aval.txt:9`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24`.

Cumprimento efetivo desses portões [nao verificado].

## Classificação final

- **LEI:** o excesso do teto identificado na tr6c contraria a L-093. A resposta das 21:30 já decidiu o tratamento para a emissão da 11. A cura do teto fica para depois, com novo `!`. `app/docs/LEIS.md:113`, `x_2_resposta_teto.txt:1`.
- **Encaixe técnico:** substituir tr6c por b1, atualizar a junção, certificar as árvores, conferir o reaproveitamento do host e registrar o saldo. `CLAUDE.md:207-211`.
- **Volta ao chat:** condição do host descumprida, falha na trava das fotos ou necessidade de novo `!` do motor. Segura-se somente o item dependente. `x_1_aval.txt:3-4,8-9`, `CLAUDE.md:187-203`.

O aval permanece conforme a lei viva, interpretado com a resposta posterior das 21:30 e a caducidade técnica da aprovação da tr6c. `CLAUDE.md:207-225`, `x_2_resposta_teto.txt:1`, `app/docs/BACKLOG.md:2940`.

## 21/12 21:35 · sessao 81c809d970af · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 1 | proximo: corrigir o teto onde a pausa ja saiu do trabalhado e medir os casos duvidosos | onde: app/ponto/motor_calculo_v2.py:1334

## 1. Regra e dimensão do achado

A L-093 limita a pontualidade ao déficit efetivo. A L-032 determina que a pausa cadastrada saia da jornada. O motor consulta o previsto pelos marcos da escala, mas o modo DURAÇÃO não emite marcos de intervalo, fazendo o previsto permanecer bruto. (`app/docs/LEIS.md:82,113`, `app/escala/models.py:335-354`, `app/escala/utils.py:2434-2485`).

| Classe original | Comp. | Pessoas | Dias | Main (min) | Déficit líquido (min) | Excesso (min) |
|---|---:|---:|---:|---:|---:|---:|
| BATIDA | 11 | 11 | 57 | 1.934,74 | 794,02 | 1.140,72 |
| BATIDA | 12 | 9 | 58 | 2.266,96 | 797,02 | 1.469,94 |
| MARCADA | 11 | 37 | 86 | 4.074,98 | 2.193,98 | 1.881,00 |
| MARCADA | 12 | 42 | 79 | 3.175,45 | 1.869,02 | 1.306,43 |
| MULTIPLOS_TURNOS | 11 | 2 | 18 | 908,21 | 0,00 | 908,21 |
| MULTIPLOS_TURNOS | 12 | 1 | 15 | 978,33 | 154,26 | 824,07 |
| DURACAO_ATE_4H | 11 | 3 | 12 | 502,10 | 241,61 | 260,49 |
| DURACAO_ATE_4H | 12 | 1 | 1 | 120,00 | 60,00 | 60,00 |
| EM_ABERTO | 11 | 2 | 3 | 927,59 | 747,59 | 180,00 |
| EM_ABERTO | 12 | 0 | 0 | 0,00 | 0,00 | 0,00 |
| CAUDA_FORA_DA_BASE | 11 | 0 | 0 | 0,00 | 0,00 | 0,00 |
| CAUDA_FORA_DA_BASE | 12 | 2 | 4 | 209,31 | 79,71 | 129,60 |

Fonte da tabela: anexo `x_1_dias.txt:2-177` (comp. 11) e `x_1_dias.txt:178-334` (comp. 12), numerado a partir do cabeçalho fornecido. Competência 21–20 conforme `app/docs/LEIS.md:77`. O excesso é aritmético, sujeito aos vereditos abaixo.

## 2. BATIDA — ERRADA

O trabalhado já exclui a pausa efetivamente batida. Tanto o 12x36 quanto o Comercial subtraem a intrajornada real antes de gravar os minutos trabalhados. O previsto correspondente deve ser líquido da pausa contratual. (`app/ponto/motor_calculo_v2.py:3061-3096,3525-3553`, `app/docs/LEIS.md:80,82,113`).

**Conferência manual:**

| Pessoa/dia | Déficit devido | Main | Excesso |
|---|---:|---:|---:|
| Col522 — 22/10 | max(0, 480 − 60 − 424,8241) = 0 | 14,94 | 14,94 |
| Col1058 — 03/12 | max(0, 540 − 60 − 490,9095) = 0 | 49,09 | 49,09 |

Fonte: `x_1_dias.txt:34,258`.

Achado demonstrado pela geometria informada: **115 dias e 2.610,66 minutos de cobrança acima do teto líquido**, nas duas competências. (`x_1_dias.txt:2-334`, `app/docs/LEIS.md:113`).

## 3. MARCADA — DÚVIDA

A indenização do intervalo suprimido não cria obrigação de trabalhar a jornada bruta. Há inclusive um selo da L-093 que reconhece como presença o intervalo efetivamente trabalhado e indenizado. (`app/docs/LEIS.md:79-82,113`, `app/ponto/tests/test_o280_bateria_da_lei.py:3400-3412`).

Existem duas situações relevantes:

- **Supressão efetiva comprovada:** o déficit é `max(0, bruto − pausa − trabalhado)`. Cobrar acima dele é ERRADO.
- **Pré-assinalação com dedução integral da pausa:** previsto e trabalhado perdem a mesma duração. O déficit permanece `max(0, bruto − trabalhado original)`.

A segunda situação está expressamente contemplada para marca sem trilha. O motor da cópia ignora a flag de indenização por determinação anterior. (`app/docs/CORTES.md:823`, `app/ponto/motor_calculo_v2.py:925-930`).

**Conferência manual:**

| Pessoa/dia | Déficit se pausa trabalhada | Déficit se pré-assinalada | Main |
|---|---:|---:|---:|
| Col50 — 05/11 | 660 − 637,1227 = 22,88 | 82,88 | 79,61 |
| Col94 — 07/12 | max(0, 660 − 705,2008) = 0 | 14,80 | 10,28 |

Fonte: `x_1_dias.txt:2,179`.

O déficit contra o bruto nos registros com trabalhado legível soma 4.098,82 min na comp. 11 e 3.174,06 min na comp. 12. Há respectivamente dois e cinco valores de trabalhado raspados. O total bruto exato é [nao verificado].

**Falta medir:** gozo efetivo, cadastro declarado com trilha, rubrica de indenização e base da HE. A ausência de batida não comprova essas condições. A indenização da main também tem gatilhos de duração. (`app/ponto/motor_calculo_v2.py:3068-3092,3530-3549`).

## 4. MULTIPLOS_TURNOS — ERRADA na geometria informada

O adaptador entrega pares independentes por turno. O vão entre eles fica fora da soma do trabalhado. O próprio motor distingue o vão entre turnos da intrajornada interna. (`app/ponto/adaptador_motor.py:61-82`, `app/ponto/motor_calculo_v2.py:3264-3279,1334-1336`).

Se a pausa cadastrada pertence ao envelope bruto previsto desse dia, o teto deve usar o líquido. (`app/docs/LEIS.md:82,113`).

| Pessoa/dia | Déficit devido | Main | Excesso |
|---|---:|---:|---:|
| Col346 — 31/10 | max(0, 720 − 60 − 702,8699) = 0 | 17,13 | 17,13 |
| Col87 — 02/12 | 500 − 70 − 285,8409 = 144,16 | 214,16 | 70,00 |

Fonte: `x_1_dias.txt:25,278`.

São 33 dias e 1.732,28 min de excesso nessa geometria. A confirmação de que todos os vãos correspondem ao mesmo dia contratual e de que o previsto contém a pausa exige os pares e marcos do DNA. [nao verificado]

## 5. DURACAO_ATE_4H — CERTA para previsto de até 4h

O piso legal é zero até 240 minutos. O corte de 17/12 determina que o dia interrompido em até quatro horas, sem pausa batida, conte inteiro. (`app/escala/models.py:6-19`, `app/docs/CORTES.md:759`).

| Pessoa/dia | Déficit contra bruto | Main |
|---|---:|---:|
| Col655 — 31/10 | 240 − 232,7494 = 7,25 | 7,25 |
| Col504 — 24/10 | 360 − 238,7622 = 121,24 | 119,51 |

Fonte: `x_1_dias.txt:125,29`.

- **Previsto de 240:** CERTA. Na comp. 11, são 2 pessoas, 8 dias, 24,57 min cobrados para 30,30 min de déficit bruto.
- **Previsto superior a 240 e realizado curto:** DÚVIDA quanto ao teto. O corte preserva o trabalhado integral, enquanto a L-110 determina a independência do previsto em relação ao realizado. Para col504, é preciso confirmar a obrigação contratual do dia de 360 minutos e o cadastro de 60 minutos, já apontado para confirmação no O270.

(`x_1_dias.txt:29-32,125,127,147-152`, `app/docs/CORTES.md:759`, `app/docs/LEIS.md:138`, `app/docs/BACKLOG.md:1761`).

### Dias classificados incorretamente

Constam como MARCADA, embora tenham previsto de quatro horas e nenhuma pausa batida:

| Pessoa/dia | Previsto | Pausa | Trabalhado | Main |
|---|---:|---:|---:|---:|
| Col885 — 21/11 | 240 | 60 | 213,55 | 20,21 |
| Col885 — 12/12 | 240 | 60 | 221,86 | 18,14 |
| Col1107 — 18/12 | 240 | 15 | 197,31 | 42,69 |

Fonte: `x_1_dias.txt:308,317,334`, `app/docs/CORTES.md:759`.

Também devem ser examinados pela exceção do realizado curto col558 (21/11), col1066 (19/12) e col933 (13/12), todos com trabalhado inferior a 240 minutos. (`x_1_dias.txt:238,268,328`).

Transferindo os seis registros, a comp. 12 passa a ter:

| Classe | Pessoas | Dias | Main (min) |
|---|---:|---:|---:|
| MARCADA | 37 | 73 | 1.667,36 |
| DURACAO_ATE_4H | 6 | 7 | 1.628,09 |

Fonte: reclassificação aritmética do anexo `x_1_dias.txt:178-334` pela regra de `app/docs/CORTES.md:759`.

## 6. EM_ABERTO — DÚVIDA

Se o turno está efetivamente aberto, a pontualidade devida é zero. A guarda já existe na main. O crédito da parte fechada pode ser calculado separadamente. (`app/docs/BACKLOG.md:1459`, `app/ponto/motor_calculo_v2.py:1233-1271`, `app/docs/CORTES.md:820`).

| Pessoa/dia | Déficit aritmético bruto | Main | Devido se aberto |
|---|---:|---:|---:|
| Col655 — 26/10 | 343,81 | 343,81 | 0 |
| Col865 — 23/10 | 283,44 | 283,44 | 0 |

Fonte: `x_1_dias.txt:124,155`.

**Falta medir:** ata, pares efetivos, `turno_aberto` e crédito da parte fechada. Se confirmada a abertura, os 927,59 min dos três dias da comp. 11 são indevidos. A correspondência entre a classificação da sonda e a guarda do motor é [nao verificado].

## 7. CAUDA_FORA_DA_BASE — DÚVIDA

O motor registra o trabalhado integral, incluindo a cauda, e separa a base da HE. O corte determina que a pausa por duração saia primeiro da base e do trecho diurno. (`app/ponto/motor_calculo_v2.py:3054-3099`, `app/docs/CORTES.md:820`).

| Pessoa/dia | Déficit bruto | Déficit líquido | Main |
|---|---:|---:|---:|
| Col442 — 21/11 | 16,89 | 0,00 | 16,89 |
| Col442 — 05/12 | 139,71 | 79,71 | 139,71 |

Fonte: `x_1_dias.txt:206-207`.

**Falta medir:** extensão da base, cauda, parte alcançada da pausa e quanto já foi retirado do trabalhado. São 129,60 min em disputa na comp. 12. (`app/docs/CORTES.md:820`, `x_1_dias.txt:206-209`).

## 8. Forma da cura

A cura deve consumir a decisão do juiz existente sobre a pausa devida e comparar previsto e trabalhado em bases equivalentes. (`app/docs/CORTES.md:807`, `app/docs/BACKLOG.md:2940`).

- Aplicar o teto líquido aos dias BATIDA.
- Aplicá-lo aos MULTIPLOS_TURNOS cuja geometria contratual esteja confirmada.
- Resolver a classificação e as condições pendentes de MARCADA, dias interrompidos, EM_ABERTO e CAUDA antes de alterar seus valores.

O rateio entre atraso e antecipada segue a proporção prevista na L-093. O DIFF deve demonstrar o alcance exclusivo dos casos com cobrança indevida. (`app/docs/LEIS.md:113`, `app/ponto/motor_calculo_v2.py:1337-1344`, `app/docs/CORTES.md:807`).

**Conclusão:** trocar indiscriminadamente o previsto bruto pelo líquido alcançaria também dias em que a pausa cadastrada não era devida. A cura seletiva é necessária. (`app/docs/CORTES.md:759`).

Relatório entregue somente por leitura. Hash da cópia [nao verificado].

## 21/12 21:33 · sessao 98592b886278 · - · - · origem=Ronald (tmux)

**Teto:** `app/ponto/motor_calculo_v2.py:1318-1344` usa o previsto do juiz, soma trabalhado e fora da janela, limita a soma dos descontos. O previsto por duração fica bruto porque os marcos de intervalo são omitidos (`app/escala/models.py:335-354`), e o juiz desconta somente janelas (`app/escala/utils.py:2434-2439`, `2470-2485`).

- **BATIDA — ERRADA:** o trabalhado já desconta a pausa real nos motores 12x36 e comercial (`app/ponto/motor_calculo_v2.py:3061-3096`, `3525-3553`). O previsto correspondente deve ser líquido.
- **MARCADA:** pela L-032 e pelo corte de 19/12, a obrigação contratual é líquida. Retirar a mesma pausa do previsto e do trabalhado conserva o déficit bruto menos trabalhado original. A pontualidade pode estar certa mesmo com indenização e trabalhado errados. A trilha da marca, a indenização efetiva e a base da HE são [nao verificado]. `app/docs/LEIS.md:79`, `82`, `app/docs/CORTES.md:823`, `app/ponto/motor_calculo_v2.py:925-930`.
- **MULTIPLOS_TURNOS:** o vão já ficou fora do trabalhado, pois o adaptador fornece um par independente por turno (`app/ponto/adaptador_motor.py:61-82`). Se a pausa pertence à jornada declarada, o previsto deve ser líquido. O juiz distingue intervalo interno e vão entre turnos (`app/ponto/motor_calculo_v2.py:3264-3279`). A associação do vão à pausa contratual exige marcos, DNA e pares do dia [nao verificado].
- **DURACAO_ATE_4H:** nas jornadas previstas de 240 minutos, o déficit é bruto menos trabalhado. Para os dias previstos de 360 minutos e realizados em até 240, há dúvida sobre o teto, pois a dispensa de descontar a pausa do realizado precisa conviver com a independência do previsto. `app/docs/CORTES.md:759`, `app/docs/LEIS.md:138`.
- **EM_ABERTO:** desconto zero quando o turno está efetivamente aberto para o motor (`app/ponto/motor_calculo_v2.py:1233`, `1258-1271`). A coincidência da classificação da ata com a flag do período é [nao verificado].
- **CAUDA_FORA_DA_BASE:** precisa medir a duração da base, pois nela incide a indenização, enquanto o trabalhado inclui a cauda (`app/ponto/motor_calculo_v2.py:3053-3096`, `app/docs/CORTES.md:820`).

Col885 21/11 e 12/12 e col1107 18/12 estão em MARCADA apesar de previsto e realizado de até quatro horas. Também são realizados curtos col558 21/11, col1066 19/12 e col933 13/12. Fonte: anexo fornecido, aplicação de `app/docs/CORTES.md:759`.

A cura restrita deve comparar bases equivalentes de previsto e trabalhado pela autoridade existente, respeitando as exceções temporais e de geometria, conforme `app/docs/CORTES.md:807` e `app/docs/LEIS.md:113`.

## 21/12 21:33 · sessao dd5cdcdd7ecf · - · - · origem=Ronald (tmux)

- **BATIDA**: previsto líquido, trabalhado já desconta o intervalo efetivo. L-032 e L-093 (`app/docs/LEIS.md:82,113`).
- **MARCADA**: DÚVIDA. Indenizar a supressão não demonstra obrigação de trabalhar a jornada bruta. O selo de intervalo com horário confirma que a pausa trabalhada permanece no trabalhado para o teto (`app/ponto/tests/test_o280_bateria_da_lei.py:3400-3412`). A fatia vigente trata explicitamente de escalas não marcadas (`app/docs/PROMPTS.md:4175,4194`). Medir gozo real, cadastro, trilha e base de remuneração antes de modificar a cobrança.
- **MULTIPLOS_TURNOS**: verificar se o vão representa pausa contratual ou jornada partida. O déficit será calculado sobre a jornada líquida quando o vão contratual já estiver excluído do trabalhado (`app/docs/LEIS.md:82,113`).
- **DURACAO_ATE_4H**: previsto bruto, dia interrompido sem pausa conta integralmente (`app/docs/CORTES.md:759`). Col504 tem cadastro de 60 minutos pendente de confirmação (`app/docs/BACKLOG.md:1761`).
- **EM_ABERTO**: pontualidade deve ser zero quando o turno está efetivamente aberto (`app/docs/BACKLOG.md:1459`, `app/ponto/motor_calculo_v2.py:1233,1258-1271`). Conferir se o motivo da ata caracteriza a mesma condição da guarda do motor.
- **CAUDA_FORA_DA_BASE**: medir base, cauda e parte alcançada da pausa. O intervalo por duração sai primeiro da base e dos minutos diurnos (`app/docs/CORTES.md:820`).

A cura deve consumir a decisão de pausa do juiz vigente e limitar somente a soma da pontualidade onde se demonstrou excesso, conforme `app/docs/CORTES.md:807` e `app/docs/LEIS.md:113`.

## 21/12 21:32 · sessao 545534ba9aab · - · - · origem=Ronald (tmux)

**DURACAO_ATE_4H — CERTA.** Jornada efetivamente interrompida em até 240 minutos sem pausa batida é computada integralmente. O déficit é o previsto bruto menos o trabalhado, limitado a zero. CORTES.md:759, escala/models.py:6-19, ponto/motor_calculo_v2.py:3512-3549.

| Competência | Pessoas | Dias | Cobrança | Déficit bruto |
|---|---:|---:|---:|---:|
| 11 | 3 | 12 | 502,10 | 511,91 |
| 12, classificação original | 1 | 1 | 120,00 | 120,00 |
| 12, classificação corrigida | 3 | 4 | 201,04 | 207,28 |

Dados calculados do anexo fornecido. Reclassificar col885 em 21/11 e 12/12 e col1107 em 18/12, todos previstos de 240 minutos, atualmente MARCADA. CORTES.md:759.

- Col504 24/10: 360 − 238,7622 = 121,2378. Cobrança 119,51.
- Col655 31/10: 240 − 232,7494 = 7,2506. Cobrança 7,25.

**EM_ABERTO — DÚVIDA.** A lei temporal exige fato encerrado. A guarda do teto zera pontualidade em turno aberto ou par nulo. Partes encerradas podem receber crédito de trabalho sem pontualidade. LEIS.md:102, CORTES.md:820, motor_calculo_v2.py:1211-1271 e :2780-2857.

Comp. 11: duas pessoas, três dias, 927,59 minutos cobrados. Comp. 12: zero. Se realmente aberto, cobrança errada, devida zero. Falta medir ata, períodos efetivos, flags de abertura e crédito de pares encerrados.

- Col655 26/10: 540 − 196,1866 = 343,8134. Cobrança 343,81.
- Col865 23/10: 480 − 196,56345 = 283,43655. Cobrança 283,44.

**CAUDA_FORA_DA_BASE — DÚVIDA.** O trabalhado integral inclui a cauda, e a base de HE é segregada. A pausa por duração sem horário deve sair primeiro da base e do trecho diurno. LEIS.md:117, CORTES.md:820, motor_calculo_v2.py:1950-1993 e :3054-3094.

Comp. 12: duas pessoas, quatro dias, 209,31 minutos cobrados. Déficit contra bruto 209,31, contra líquido 79,71. Comp. 11: zero. Falta medir base efetiva de HE, extensão da cauda, autorização, recorte e pausa devida.

- Col442 21/11: 720 − 703,1117 = 16,8883. Cobrança 16,89. Contra líquido, déficit zero.
- Col442 05/12: 720 − 580,2901 = 139,7099. Cobrança 139,71. Contra líquido, déficit 79,71.

O teto deve comparar previsto e trabalhado com a mesma semântica de pausa, usando o juiz declarado. BACKLOG.md:2940, CORTES.md:807, motor_calculo_v2.py:1334-1342. Se uma pausa pré-assinalada precisa ser retirada de ambos, a diferença permanece a mesma. A marca sem trilha exige desconto e pergunta ao colaborador, sem indenização. CORTES.md:823.

## 21/12 21:22 · sessao f417e6a69c25 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes, suite inteira e opus verificador | onde: app/ponto/motor_calculo_v2.py:2087

**b1 construída conforme a opção (b) do aval INTERVALO-TR6-2112-1920.** A decisão de pré-assinalação ficou restrita à pausa fixa. (`app/ponto/motor_calculo_v2.py:2130-2149`)

O [r.md completo](/tmp/tmp.BAyBenfefI/r.md) contém o diff literal contra `7309cd823` e a justificativa de cada alteração nos quatro arquivos de produção.

## 1. Prova estática contra a main

| Arquivo:linha final | Motivo da diferença |
|---|---|
| `motor_calculo_v2.py:251-267` | Documentação e carimbo da fixa, com valor inicial `None`. |
| `motor_calculo_v2.py:930-931` | Documentação do leitor da marca. |
| `motor_calculo_v2.py:2087-2128` | Guardas de contexto, turno, batida e ata preservadas. |
| `motor_calculo_v2.py:2130-2149` | Único escritor do carimbo, condicionado às janelas fixas. Sem horários, retorna `()`. |
| `motor_calculo_v2.py:3126-3143` | Com carimbo `None`, recorte e condições originais do 12x36. |
| `motor_calculo_v2.py:3593-3609` | Com carimbo `None`, recorte e condições originais do Comercial. |
| `motor_calculo_v2.py:3747-3781` | Limite pela autoridade para a fixa. O `else` contém o caminho anterior da main, inclusive o limite legado de 480 minutos. |
| `calculador/alimentacao.py:48-81,148-153` | Mapa de cadastro e intra decidida, preenchido exclusivamente pelo carimbo da fixa. |
| `calculador/alimentacao.py:540,609-619` | Consumidor do mapa. Dia ausente conserva o cadastro anterior e intra opcional `None`. |
| `calculador/periodo.py:334-360` | Com a opção `None`, executa a expressão original de intra. |
| `calculador/periodo.py:759-772` | Transporte da decisão para o par integral e a base da HE. |
| `calculador/regras.py:690-713,865-873` | Leitura da intra decidida pela fixa. Com `None`, executa as expressões da main. |

Conferidos byte a byte contra `7309cd823`:

- Noturno, teto da pontualidade e limite com suprimido. `app/ponto/motor_calculo_v2.py:82,121,1150,2019`.
- Fronteira e pontualidade do calculador. `app/ponto/calculador/regras.py:139,177`.
- Excesso e pontualidade do período. `app/ponto/calculador/periodo.py:389,432`.

O grep dos identificadores retirados encontrou zero ocorrências em código e testes. Permanecem três registros históricos das voltas anteriores em `app/docs/RELATO.md:11197,11203,11221`.

O censo voltou a 13 ajudantes, e os três selos estruturais pertinentes ficaram iguais aos da main. `app/ponto/tests/test_contract_juiz_batida.py:355`, `app/ponto/tests/test_fronteira_pontualidade_completa.py:68`, `app/core/tests/test_medida_turno_do_par.py:306`.

## 2. Caracterizações da duração

Valores em minutos, conforme as funções da main executadas com alimentação isolada.

| Caso | Trabalho | Intra | Limite | HE | Teste | [nao verificado]
|---|---:|---:|---:|---:|---|
| 07–19, ambas as marcas | 720 | 60 | 720 | 0 | `:251-275` |
| 07–20, duração 60 | 780 | 60 | 720 | 60 | `:341` |
| Duração legada 30 | 780 | 60 | 720 | 60 | `:491` |
| Duração 90 | 780 | 90 | 720 | 60 | `:497` |
| Jornada de 241 minutos | 241 | 0 | 720 | 0 | `:387,401` |
| Previsto de seis horas | 360 | 0 | 360 | 0 | `:537,543` |
| Meia-noite, 12x36 | 720 | 60 | 720 | 0 | `:575` |
| Meia-noite, Comercial | 720 | 60 | 480 | 240 | `:575` |
| 07:30–19:30 | 720 | 60 | 720 | 0 | `:617` |
| 07:30–19:00 | 690 | 60 | 720 | 0 | `:617` |

Referências da tabela em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.

Nos dois últimos casos, a main cobra respectivamente 0 e 30 minutos de atraso. Os testes por duração são caracterizações `test_MAIN_*`, com a cura remetida a obra própria. (`:617-629,647-732`) [nao verificado]

## 3. Mutantes para o rito RED-CERTO

| Mutante | Teste que deve matá-lo e motivo | [nao verificado]
|---|---|
| Reintroduzir o ramo de duração na pré-assinalação | `test_MAIN_duracao_nao_marcada` (`:260`). Trabalho 660 contra 720 esperado. |
| Deduzir duração no teto | `test_MAIN_teto_e_guardas_da_pontualidade` (`:687`) e `test_MAIN_calculador_teto_duracao` (`:647`). Atraso 0 contra 30 esperado. |
| Deduzir duração no limite do motor ou do calculador | `test_MAIN_excedente_real_nao_marcada_por_duracao` (`:341`). Limite 660 e HE 120 contra 720 e 60 esperados. |
| Ignorar a intra decidida pelo motor | `test_RED_pausa_fixa_fora_do_par_comercial` (`:421`) e `test_RED_pausa_fixa_fora_do_par_12x36` (`:434`). Intra 60 contra zero esperado. |
| Devolver a pausa fixa inteira em vez do recorte | `test_RED_pausa_fixa_parcialmente_alcancada` (`:408`). Desconto 60 contra 20 esperado. |
| Suprimir a decisão da fixa | `test_RED_invariante_he_intra_dobrada` (`:334`). Trabalho 720 e intra 60 contra 660 e zero esperados. |
| Usar o limite legado para duas pausas fixas no Comercial | `test_RED_duas_pausas_fixas_excedente_real` (`:476`). HE zero contra 60 esperados. |

Referências dos testes em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.

## 4. Execução

- **60/60** testes estruturais dos três selos, com adaptador de `SimpleTestCase` para `unittest`. O primeiro ensaio identificou a entrada órfã em `CLASSIFICAR`, retirada na volta. (`app/core/tests/test_medida_turno_do_par.py:618`)
- **2/2** selos estruturais E3. (`app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158,184`)
- **2/2** caracterizações unitárias de pontualidade em ensaio isolado. A caracterização do calculador também passou com as fontes da main. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:647,687`)
- **Mutante do teto executado em memória.** Deduzir 60 do previsto de 720 produziu oito falhas de asserção nos casos R2, partido e abono parcial. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:678,684,722`)

Os nove arquivos modificados compilam e `git diff --check` passou. [nao verificado]

**Suite Django inteira, demais mutantes e DIFF de frota [nao verificado].** O ambiente carece de `django.test`, `django.conf` e `freezegun`. A certificação permanece com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2087, testemunha=DNA/ata e app/escala/models.py:1313, RED=app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:334,355,408,421,434,471,476, quem-mais-le=motor:3128,3595,3747 e calculador/alimentacao.py:148,540,609, periodo.py:759, regras.py:865, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

## 21/12 21:08 · sessao 7e013984fa75 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 3 | fila 24 | proximo: resolver a cauda e medir os turnos multiplos e intermitentes | onde: app/ponto/motor_calculo_v2.py:2183

**Um defeito comprovado e dois grupos cuja explicação pela regra ainda está pendente.** Os três somam 39 pessoas, 115 dias e 6.970 minutos. A fila de conferência do admin contém 24 pessoas distintas. (`x_1_demais.txt:2-166`; `x_2_aval_1120.txt:6`)

## 1. Classificação por motivo

As contagens abaixo foram recompostas das 165 linhas do anexo `x_1_demais.txt:2-166`.

| Motivo/detalhe | Pessoas | Dias | Minutos | Causa no motor e regra escrita | Destino |
|---|---:|---:|---:|---|---|
| DURACAO_SEM_BASE_INTEGRAL / CAUDA_FORA_DA_BASE | 3 | 23 | 1.380 | A saída integral difere da saída que limita a base da HE. A guarda recusa o desconto, embora o corte mande descontar primeiro da base e do trecho diurno, inclusive quando há cauda. `app/ponto/motor_calculo_v2.py:2182-2183`; `app/docs/CORTES.md:820` | **DEFEITO — bloqueia** |
| TURNOS_OU_PAUSA / MULTIPLOS_TURNOS | 30 | 54 | 3.310 | O motor exige exatamente um turno. L-031/L-032 mandam descontar a pausa declarada sem batida. O corte sobre múltiplos blocos define quando pertencem à mesma jornada. `app/ponto/motor_calculo_v2.py:2139-2141`; `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:721` | **Dúvida — bloqueia**. Dono [nao verificado] |
| SEM_CONTEXTO_OU_REGIME / REGIME_EXCLUIDO | 6 | 38 | 2.280 | Exclusão explícita do MotorIntermitente. O regime carece de jornada ordinária prevista, mas o cadastro admite pausa por duração. Não há confirmação da declaração efetiva de pausa nesses dias. `app/ponto/motor_calculo_v2.py:2118-2120`, `:4004-4015`; `app/ponto/juiz_batida.py:407-427` | **Dúvida — bloqueia**. Pode ser CERTO ou DEFEITO |
| BATIDA_OU_FOLGA / FOLGA | 11 | 18 | 1.080 | Folga trabalhada impede pré-assinalação. Há corte expresso mandando indenizar a intrajornada suprimida em folga trabalhada. `app/ponto/motor_calculo_v2.py:2122`; `app/docs/PROMPTS.md:299` | **CERTO**, considerada a folga declarada pelo motor |
| ATA_BATIDA_OU_IRREGULAR / EM_ABERTO | 11 | 14 | 862 | A ata carece de uma borda. A L-088 manda tratar o furo como pergunta aberta. O corte manda recompor a parte fechada e encaminhar os dias sem projeção completa ao admin. `app/ponto/motor_calculo_v2.py:2147`; `app/docs/LEIS.md:122`; `app/docs/CORTES.md:820` | **BATIDA**, conferir a parte fechada |
| ATA_INCOMPLETA / ORFAS | 11 | 14 | 840 | A existência de batida órfã impede a pré-assinalação. L-087/L-088 determinam julgamento contra o DNA e encaminhamento dos furos. A orfandade por si só não comprova a 243 devida. `app/ponto/motor_calculo_v2.py:2149`; `app/docs/LEIS.md:121-122` | **BATIDA**, conferir a orfandade |
| ATA_BATIDA_OU_IRREGULAR / ATA_BATIDA | 2 | 3 | 192 | A ata reconhece pausa batida. A L-031 complemento manda indenizar o período efetivamente suprimido. A duração batida está [nao verificado] nos três dias. `app/ponto/motor_calculo_v2.py:2147`; `app/docs/LEIS.md:80`; `x_1_demais.txt:104,128,130` | **BATIDA**, medir a pausa |
| SEM_DURACAO_NO_DNA / vazio | 1 | 1 | 60 | Ausência de janela fixa e de declaração afirmativa de intervalo por duração no DNA. É necessário distinguir cadastro sem modo de dia expressamente sem pausa. `app/ponto/motor_calculo_v2.py:2154,2175-2176`; `app/ponto/juiz_batida.py:419-427` | **CADASTRO**, conferir o DNA |
| **Total distinto** | **66** | **165** | **10.004** | | |

A CLT, art. 71 §4, fundamenta a indenização da supressão efetiva. O art. 74 §2 fundamenta a pré-assinalação. A CCT PR000251/2026, cláusulas 35 e 36, prevê indenização e pré-anotação. A aplicação dessa CCT a cada colaborador está [nao verificado]. (`app/docs/LEIS.md:79-82`, `:684-685`)

## 2. O que bloqueia o pouso [nao verificado]

### 1. Cauda fora da base — defeito comprovado

Os 23 dias pertencem aos IDs 287, 442 e 454, todos do tipo de escala 434. A guarda alcançada demonstra que há duração cadastrada e que `s != s_he`. (`x_1_demais.txt:40-42,67-74,80-91`; `app/ponto/motor_calculo_v2.py:2182-2183`)

O corte **INTERVALO-DUAS-LACUNAS-1912-0015**, pergunta 2, determina expressamente que o desconto da pausa por duração em turno com cauda saia primeiro da base e do trecho diurno. (`app/docs/CORTES.md:820`)

O teste atual exige precisamente o resultado contrário para uma escala não marcada, com jornada das 19h às 08h e base até 07h. São 780 minutos trabalhados, 60 indenizados e zero descontados. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:453-460`)

**Pedido da regra por cumprir**, com impacto identificado de 1.380 minutos de 243. A correção exige compatibilizar o desconto com a base da HE e preservar a classificação da cauda. (`app/docs/CORTES.md:820`; `x_2_aval_1120.txt:3`)

### 2. Múltiplos turnos — explicação pendente

A quantidade de turnos é uma condição técnica da implementação. A regra escrita da pré-assinalação continua condicionada à pausa cadastrada. O corte PAR-PELO-TURNO distingue blocos da mesma jornada e jornadas separadas. (`app/ponto/motor_calculo_v2.py:2139-2141`; `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:721`)

Falta medir, nos 54 dias, os pares de entrada e saída de cada turno, os marcos do DNA, a pausa declarada e a razão da separação. Se forem dados incorretos, encaminhar ao admin. Se forem jornadas válidas com pausa contratada recusada exclusivamente pela guarda, há defeito da obra. A distribuição entre esses destinos está [nao verificado]. (`app/docs/LEIS.md:124`)

### 3. Intermitentes — explicação pendente

O MotorIntermitente funciona sem jornada ordinária prevista e herda a apuração de intrajornada do Motor12x36. Entretanto, a estrutura do cadastro permite declarar duração de intervalo, inclusive em DNA posicional. O valor mínimo de 60 minutos isoladamente não comprova essa declaração. (`app/ponto/motor_calculo_v2.py:4004-4015`, `:3199`; `app/escala/models.py:94-109`, `:241-259`; `app/ponto/juiz_batida.py:407-419`)

É necessário medir a modalidade, a duração efetivamente declarada, a convocação, o DNA e o par trabalhado de cada dia. Pausa suprimida sem pré-assinalação contratada pode justificar a 243. Havendo pausa declarada válida, a exclusão por regime contraria a regra geral. (`app/docs/LEIS.md:79-82`; `x_2_aval_1120.txt:3`)

Há ainda cinco dias com `ft=True` nos IDs 348 e 830. A regra S5b determina que intermitente nunca é folga trabalhada. A fábrica do motor verifica tipo base ou ciclo, enquanto o julgamento da folga verifica o ciclo e admite o caminho dos dias semanais. É preciso conferir os dois campos e o calendário. Defeito anterior ou regressão [nao verificado]. (`x_1_demais.txt:49-53,115-124`; `app/docs/PROMPTS.md:15`; `app/ponto/motor_calculo_v2.py:2738,2851-2862,4085-4088`)

## 3. Regressão e cumprimento do aval

- **Regressão numérica contra a main:** [nao verificado]. Falta o DIFF pareado de cada dia contra a base determinada pelo aval, nas competências 11 e 12. (`x_2_aval_1120.txt:6`; `app/docs/PROMPTS.md:4183`)
- **Cauda:** descumprimento demonstrado da regra, independentemente de o mesmo pagamento já existir na main. (`app/docs/CORTES.md:820`; `app/ponto/motor_calculo_v2.py:2183`)
- **Ata aberta e órfãs:** são casos para conferência de batida. Se a parte fechada for válida e tiver pausa cadastrada, resta investigar defeito da guarda. O juiz da L-099 exige insumos adicionais para atribuir definitivamente o dono. (`app/docs/CORTES.md:820`; `app/ponto/management/commands/e6_oraculo.py:100-115`)
- **Ata batida:** os três dias permanecem inconclusivos quanto à batida a menor. A sonda `identificar_A` inclui classificações desconhecidas em DEMAIS. (`x_1_demais.txt:104,128,130`)
- **Tr6:** o aval x_3 restringe a volta ao teto da pontualidade. A contradição da cauda precisa de resolução no escopo autorizado antes do pouso. Em caso de reprovação da tr6, existe a opção expressamente autorizada de pousar somente a pausa fixa. (`x_3_aval_1920.txt:2-6`) [nao verificado]

## 4. Lista para o DP — competência 11/2026

Datas em dia/mês. Os minutos são o valor residual medido pela sonda. A fonte por pessoa permite conferir todos os dias individualmente.

| ID | Dias | Min | Motivo e encaminhamento | Fonte |
|---:|---:|---:|---|---|
| 32 | 1 | 60 | Conferir divisão de turnos, 09/11 | `x_1_demais.txt:2` |
| 82 | 3 | 210 | Conferir divisão de turnos, 27, 28 e 29/10 | `x_1_demais.txt:3-5` |
| 85 | 8 | 480 | Conferir pausa contratada no intermitente, 21, 23, 29/10 e 02, 06, 10, 12, 20/11 | `x_1_demais.txt:6-13` |
| 112 | 1 | 60 | Conferir divisão de turnos, 19/11 | `x_1_demais.txt:14` |
| 114 | 5 | 300 | Batidas órfãs em 01 e 08/11. Folgas trabalhadas em 02, 15 e 20/11 | `x_1_demais.txt:15-19` |
| 130 | 1 | 60 | Conferir batida faltante, 29/10 | `x_1_demais.txt:20` |
| 146 | 5 | 300 | Conferir pausa contratada no intermitente, 27/10 e 02, 08, 10, 16/11 | `x_1_demais.txt:21-25` |
| 207 | 5 | 300 | Folgas trabalhadas, 03, 11, 15, 17, 20/11 | `x_1_demais.txt:26-30` |
| 263 | 7 | 420 | Conferir divisão de turnos, 21, 22, 23, 26, 27, 28, 29/10 | `x_1_demais.txt:31-37` |
| 277 | 1 | 60 | Conferir batida órfã, 28/10 | `x_1_demais.txt:38` |
| 278 | 1 | 60 | Conferir divisão de turnos, 06/11 | `x_1_demais.txt:39` |
| 287 | 3 | 180 | Defeito no desconto da pausa com cauda, 21, 31/10 e 20/11 | `x_1_demais.txt:40-42` |
| 296 | 1 | 60 | Conferir batida faltante, 02/11 | `x_1_demais.txt:43` |
| 320 | 2 | 120 | Conferir batidas órfãs, 23 e 25/10 | `x_1_demais.txt:44-45` |
| 331 | 1 | 60 | Conferir cadastro da pausa do dia, 02/11 | `x_1_demais.txt:46` |
| 334 | 1 | 60 | Conferir divisão de turnos, 03/11 | `x_1_demais.txt:47` |
| 346 | 1 | 60 | Conferir divisão de turnos, 31/10 | `x_1_demais.txt:48` |
| 348 | 5 | 300 | Conferir pausa contratada no intermitente, 24, 31/10 e 08, 14, 20/11. Conferir também marcação de folga em 24, 31/10 e 14/11 | `x_1_demais.txt:49-53` |
| 365 | 8 | 480 | Conferir pausa contratada no intermitente, 31/10 e 01, 02, 07, 08, 14, 15, 20/11 | `x_1_demais.txt:54-61` |
| 369 | 2 | 120 | Conferir batidas órfãs, 01 e 12/11 | `x_1_demais.txt:62-63` |
| 399 | 1 | 60 | Conferir divisão de turnos, 15/11 | `x_1_demais.txt:64` |
| 416 | 1 | 60 | Conferir divisão de turnos, 20/11 | `x_1_demais.txt:65` |
| 428 | 1 | 60 | Conferir divisão de turnos, 10/11 | `x_1_demais.txt:66` |
| 442 | 8 | 480 | Defeito no desconto da pausa com cauda, 22, 24, 28/10 e 03, 11, 13, 17, 19/11 | `x_1_demais.txt:67-74` |
| 446 | 2 | 120 | Conferir divisão de turnos, 25 e 27/10 | `x_1_demais.txt:75-76` |
| 450 | 3 | 180 | Divisão de turnos em 08/11. Batidas faltantes em 16 e 20/11 | `x_1_demais.txt:77-79` |
| 454 | 12 | 720 | Defeito no desconto da pausa com cauda, 21, 23, 27, 29, 31/10 e 02, 04, 12, 14, 16, 18, 20/11 | `x_1_demais.txt:80-91` |
| 567 | 3 | 180 | Conferir divisão de turnos, 28/10 e 09, 19/11 | `x_1_demais.txt:92-94` |
| 583 | 2 | 120 | Folga trabalhada em 02/11. Batida órfã em 19/11 | `x_1_demais.txt:95-96` |
| 592 | 1 | 60 | Conferir divisão de turnos, 31/10 | `x_1_demais.txt:97` |
| 599 | 2 | 120 | Conferir divisão de turnos, 22 e 28/10 | `x_1_demais.txt:98-99` |
| 622 | 1 | 60 | Folga trabalhada, 02/11 | `x_1_demais.txt:100` |
| 634 | 1 | 60 | Conferir batida órfã, 28/10 | `x_1_demais.txt:101` |
| 670 | 2 | 120 | Batida faltante em 12/11. Batida órfã em 14/11 | `x_1_demais.txt:102-103` |
| 709 | 1 | 72 | Conferir duração da pausa batida, 13/11 | `x_1_demais.txt:104` |
| 735 | 1 | 60 | Conferir divisão de turnos, 16/11 | `x_1_demais.txt:105` |
| 749 | 1 | 60 | Conferir divisão de turnos, 31/10 | `x_1_demais.txt:106` |
| 769 | 1 | 60 | Conferir divisão de turnos, 03/11 | `x_1_demais.txt:107` |
| 784 | 1 | 60 | Folga trabalhada, 05/11 | `x_1_demais.txt:108` |
| 787 | 1 | 60 | Conferir batida faltante, 30/10 | `x_1_demais.txt:109` |
| 788 | 1 | 60 | Conferir batida faltante, 30/10 | `x_1_demais.txt:110` |
| 822 | 1 | 60 | Folga trabalhada, 15/11 | `x_1_demais.txt:111` |
| 827 | 1 | 60 | Conferir divisão de turnos, 20/11 | `x_1_demais.txt:112` |
| 829 | 2 | 140 | Batida faltante em 01/11. Divisão de turnos em 11/11 | `x_1_demais.txt:113-114` |
| 830 | 10 | 600 | Conferir pausa contratada no intermitente, 24, 25, 31/10 e 01, 02, 07, 08, 14, 15, 20/11. Conferir também marcação de folga em 02 e 20/11 | `x_1_demais.txt:115-124` |
| 841 | 3 | 180 | Divisão de turnos em 13 e 15/11. Batida órfã em 19/11 | `x_1_demais.txt:125-127` |
| 868 | 3 | 180 | Duração da pausa batida em 14 e 18/11. Divisão de turnos em 16/11 | `x_1_demais.txt:128-130` |
| 877 | 1 | 60 | Conferir batida faltante, 14/11 | `x_1_demais.txt:131` |
| 878 | 1 | 72 | Conferir batida faltante, 22/10 | `x_1_demais.txt:132` |
| 884 | 1 | 60 | Conferir batida órfã, 08/11 | `x_1_demais.txt:133` |
| 909 | 1 | 60 | Conferir divisão de turnos, 11/11 | `x_1_demais.txt:134` |
| 911 | 2 | 120 | Conferir divisão de turnos, 22/10 e 01/11 | `x_1_demais.txt:135-136` |
| 922 | 1 | 60 | Conferir divisão de turnos, 10/11 | `x_1_demais.txt:137` |
| 945 | 1 | 60 | Conferir divisão de turnos, 22/10 | `x_1_demais.txt:138` |
| 949 | 1 | 60 | Conferir batida órfã, 28/10 | `x_1_demais.txt:139` |
| 962 | 1 | 60 | Folga trabalhada, 02/11 | `x_1_demais.txt:140` |
| 975 | 2 | 120 | Conferir pausa contratada no intermitente, 24 e 31/10 | `x_1_demais.txt:141-142` |
| 988 | 12 | 720 | Divisão de turnos em 25/10 e 04, 07, 10, 11, 12, 14, 16, 17, 18, 19/11. Folga trabalhada em 20/11 | `x_1_demais.txt:143-154` |
| 993 | 1 | 60 | Conferir batida faltante, 22/10 | `x_1_demais.txt:155` |
| 996 | 1 | 90 | Conferir divisão de turnos, 23/10 | `x_1_demais.txt:156` |
| 1020 | 1 | 60 | Conferir batida órfã, 08/11 | `x_1_demais.txt:157` |
| 1023 | 4 | 240 | Batidas faltantes em 06, 12, 14/11. Folga trabalhada em 15/11 | `x_1_demais.txt:158-161` |
| 1026 | 1 | 60 | Conferir divisão de turnos, 06/11 | `x_1_demais.txt:162` |
| 1031 | 2 | 120 | Folgas trabalhadas, 12 e 16/11 | `x_1_demais.txt:163-164` |
| 1035 | 1 | 60 | Folga trabalhada, 10/11 | `x_1_demais.txt:165` |
| 1036 | 1 | 60 | Conferir divisão de turnos, 14/11 | `x_1_demais.txt:166` |
| **Total** | **165** | **10.004** | **66 pessoas** | `x_1_demais.txt:2-166` |

**Conferência final das somas**, por destino provisório (`x_1_demais.txt:2-166`).

| Destino | Pessoas distintas no destino | Dias | Minutos |
|---|---:|---:|---:|
| Defeito comprovado | 3 | 23 | 1.380 |
| Classificação bloqueante pendente | 36 | 92 | 5.590 |
| Fila de conferência CADASTRO/BATIDA | 24 | 32 | 1.954 |
| CERTO — folgas trabalhadas | 11 | 18 | 1.080 |
| **Total, deduplicado por pessoa** | **66** | **165** | **10.004** |

Os 165 dias e as 66 pessoas batem integralmente com x_1. São **166 horas e 44 minutos** de intrajornada residual. (`x_1_demais.txt:2-166`)

## 21/12 21:06 · sessao f9a4522ed3cf · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: opcao (b) | onde: CLAUDE.md:162-167

## Achado 1 — BLOQUEIA

**Lei que decide:** a L-093 limita a soma dos descontos ao déficit real. O PRONTO obrigatório descumprido bloqueia o pouso. `app/docs/LEIS.md:113`, `CLAUDE.md:162-165`.

- **Máximo diário:** 0,01 minuto (0,6 segundo) no caso das duas pontas da jornada contínua. Cada arredondamento acrescenta até 0,005 minuto. No exemplo do verificador, o excesso real é de 0,006667 minuto. O limite geral do rateio é 0,005 minuto por parcela arredondada. `app/ponto/motor_calculo_v2.py:1354-1359,2592-2604,3121-3129`.
- **Main:** o lado anterior do patch x_7 contém o mesmo arredondamento. Também no caso por duração, o déficit permanece aritmeticamente igual, pois a tr6 deduz 60 minutos tanto do previsto quanto do trabalhado. Main: 720 − 659,966667 = 60,033333. Tr6: 660 − 599,966667 = 60,033333. `app/ponto/motor_calculo_v2.py:1350-1359,3191-3219,3656-3679`. Identidade independente com a main atual [nao verificado].
- **TXT:** o motor converte minutos em horas, o fechamento arredonda separadamente as duas rubricas mensais a duas casas, e o exportador soma ambas na 8069. O TXT grava `int(round(valor * 100))`, em centésimos de hora, equivalentes a 0,6 minuto. `app/ponto/motor_calculo_v2.py:382-395`, `app/ponto/services/fechamento.py:1261-1269`, `app/folha/export.py:34-45,400-416,465-466,843-850`.
- **Efeito financeiro possível:** no dia isolado do exemplo, ambas as pontas continuam resultando em 0,50 h cada. Entretanto, sete dias com pontas de 30m01s e um com pontas de 30m10s acumulam, por rubrica, 240,283333 minutos reais contra 240,31 arredondados. O fechamento produz respectivamente 4,00 h e 4,01 h. A rubrica 8069 passaria de 8,00 h para 8,02 h. `app/ponto/services/fechamento.py:1268-1269`, `app/folha/export.py:416`. Alteração efetiva no TXT dos colaboradores medidos [nao verificado].

**PRONTO — descumprido.** A função `classificar` da sonda x_5 considera classe A todo excesso positivo por duração, após a eliminação do ruído de ponto flutuante a nove casas. O aval exige zero colaboradores nessa mesma sonda. `x_3_aval_1920.txt:6`.

| Competência | Colabs classe A informados por x_2 | Exigido |
|---|---:|---:|
| 11/2026 | 4 | 0 |
| 12/2026 | 3 | 0 |

Fonte fornecida: `x_2_laudo_opus.md:49-50`. Saídas brutas [nao verificado].

O arredondamento herdado poderia integrar a fila por si só. Nesta volta, o PRONTO explícito determina o bloqueio. O destino autorizado é a opção (b), conforme `CLAUDE.md:164`, `app/docs/CORTES.md:927` e `x_3_aval_1920.txt:7`.

## Achado 2 — DUVIDA

**Lei que decide:** uma reprodução em memória somente pode seguir para a fila quando demonstrada a ausência de produtor nas portas pertinentes. `CLAUDE.md:165-167`.

### Caminho do carimbo

- `_pausa_pre_assinalada` exige vínculo, célula da geradora, ata, ausência de pausa batida, `_folga_do_par` falso, exatamente um turno naquele dia e pontas coincidentes com as da ata, desprezados os segundos. `app/ponto/motor_calculo_v2.py:2118-2153`.
- A modalidade por duração exige também base integral e intervalo livre. Só então o carimbo é escrito. `app/ponto/motor_calculo_v2.py:2175-2204`.
- O motor registra o dia da jornada antes de separar `resultado.periodos` e `resultado.periodos_ft`, usando a mesma classificação que alimenta `_folga_do_par`. `app/ponto/motor_calculo_v2.py:2850-2898`.
- Numa única fatia de vínculo comum, a classificação vem da mesma célula do dia. Isso exclui o contraexemplo simples apresentado. `app/escala/models.py:1236-1243,1994`.

A prova de impossibilidade global fica incompleta. O fechamento recorta batidas por fatia com margem civil e concatena períodos e mapas. O motor pode atribuir uma batida à jornada anterior. Existe ainda uma classificação específica de folga semanal para o ciclo intermitente, com supressão de datas previstas pelo fechamento. `app/ponto/services/fechamento.py:394-439,930-938,967-970`, `app/ponto/motor_calculo_v2.py:1066-1084,2781-2820,2850-2858`.

**Produção de um dia misto que satisfaça simultaneamente todas essas guardas:** [nao verificado]. O registro anterior de 18 dias mistos em `app/docs/CORTES.md:925` também não identifica a presença do carimbo por duração.

### Divergência e dinheiro

O motor usa somente os períodos normais. A releitura soma `_trabalho + _folga`. A divergência aritmética do exemplo é verdadeira. `app/ponto/motor_calculo_v2.py:1193-1203,1348-1351`, `app/ponto/calculador/periodo.py:822-830`.

| Mesmo dia físico | Motor | Releitura |
|---|---:|---:|
| Main, sem dedução pré-assinalada | 720 − 690 = 30 | 720 − 720 = 0 |
| Tr6, com dedução de 60 | 660 − 630 = 30 | 660 − 660 = 0 |

A assimetria já existia no lado anterior do patch x_7. Os dois tetos acima pressupõem as mesmas condições de janela e de jornada. `app/ponto/motor_calculo_v2.py:1348-1351`, `app/ponto/calculador/periodo.py:822-830`. Incidência na main atual [nao verificado].

`periodo.reler` declara-se porta de ensaio. O fechamento financeiro usa o resultado do motor e lavra separadamente uma versão `oraculo`, alimentada por `rubricas_por_dia`. O exportador recebe as rubricas do fechamento. `app/ponto/calculador/periodo.py:543-550`, `app/ponto/services/fechamento.py:1268-1269,1450-1531`, `app/folha/export.py:843-850`.

**Medida que falta:** percorrer a frota das competências 11 e 12 pela porta real, incluindo as trocas de vínculo, identificar os dias mistos pelo mapa da jornada e comparar os tetos. Até essa prova, duvida bloqueia. `CLAUDE.md:167`, `app/docs/CORTES.md:757`.

## Sonda para a sombra

A sonda abaixo chama o fechamento, a lavratura em memória e `reler` reais. Observa os tetos geométricos, registra os descontos efetivos e identifica dias com múltiplas fatias. Todos os valores são em minutos. `app/ponto/services/fechamento.py:991-994,1377`, `app/ponto/services/dia_pago.py:377-396`, `app/ponto/calculador/periodo.py:543,822-853`. Execução [nao verificado].

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from datetime import datetime
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from escala.utils import (
    intervalo_declarado_do_dia,
    minutos_previstos_do_dia,
)
from ponto.calculador import alimentacao, periodo, regras
from ponto.calculador.nucleo import cct_do_motor
from ponto.juiz_batida import intervalo_cadastrado
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import dia_pago, fechamento
from ponto.services.credito_parcial import parciais_com_ponta_por_dia

ANO = 2026
MESES = (11, 12)
AGORA = datetime.fromisoformat("2026-12-21T16:52:00-03:00")
NV = "[nao verificado]"


def emitir(**dados):
    print("JSONDUMP " + json.dumps(dados, allow_nan=False),
          flush=True)


def real(ps):
    return sum(float(p.minutos_trabalhados or 0)
               + float(p.minutos_fora_janela or 0) for p in ps)


def desconto(ps):
    return sum(float(p.minutos_atraso or 0)
               + float(p.minutos_saida_antecipada or 0) for p in ps)


def excesso(cobrado, deficit):
    return round(max(0.0, cobrado - deficit), 9)


def teto(previsto, duracao, trabalhado):
    return max(0.0, max(0.0, previsto - duracao) - trabalhado)


def apurar(cid, mes):
    # fechamento.py:991-994,1377,2159
    recalcular = fechamento.recalcular_fechamento_mes
    forma = fechamento._forma_da_leitura
    teto_original = MotorBase._aplicar_teto_pontualidade
    captura = {}
    motores = {}

    def observar_motor(self, resultado, mapa):
        retorno = teto_original(self, resultado, mapa)
        for p in resultado.periodos + resultado.periodos_ft:
            motores[id(p)] = self
        return retorno

    def colher(objeto, retornar_objeto):
        frame = sys._getframe(1)
        if frame.f_code is recalcular.__code__:
            d = frame.f_locals
            if d.get("fechamento") is objeto:
                r = d["resultado"]
                captura.update(
                    colab=d["colab"],
                    janela=(d["_data_ini"], d["_data_fim"]),
                    celulas=d["_cels_lote"],
                    resultado=r,
                    insumos=dict(
                        periodos=r.periodos,
                        ft_certa=d["_ft_certa"],
                        ft_feriado=d["_ft_feriado"],
                        ft_sem_escala=d["_ft_sem_escala"],
                        orfaos_por_dia=d["_orfaos_por_dia"],
                        faltas_por_dia=d["_faltas_por_dia"],
                        atraso_por_dia=d["_atrasos_dia"],
                        credito_por_dia=d["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=d["_abono_dia"],
                        previsto_por_dia=d["_prev_dia_m"],
                        realizado_por_dia=d["_real_dia_m"],
                        dia_da_jornada=r.dia_da_jornada,
                        furos_do_motor=d["_furos_afirmaveis"],
                    ),
                )
        return forma(objeto, retornar_objeto)

    with (
        patch.object(MotorBase, "_aplicar_teto_pontualidade",
                     new=observar_motor),
        patch.object(fechamento, "_forma_da_leitura", new=colher),
    ):
        leitura = recalcular(
            mes, ANO, colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if cid not in leitura or not captura:
        raise RuntimeError("apuracao ausente")
    if captura["colab"].pk != cid:
        raise RuntimeError("captura divergente")

    return captura, motores


def diario_em_memoria(mes, captura):
    # dia_pago.py:377-396
    linhas = []
    destino = SimpleNamespace(
        filter=lambda **kw: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )
    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(
            captura["colab"], mes, ANO,
            versao="motor", **captura["insumos"],
        )

    diario = {p.data: p for p in linhas if p.tipo == DiaPago.TIPO_DIA}
    ajustes = sum(p.tipo == DiaPago.TIPO_AJUSTE for p in linhas)
    if ajustes != 1 or len(diario) + 1 != total or total != len(linhas):
        raise RuntimeError("lavratura incompleta")
    return diario


def agrupar(resultado):
    # motor_calculo_v2.py:2864,2896-2898,3131
    dias = defaultdict(lambda: ([], []))
    for indice, ps in enumerate(
        (resultado.periodos, resultado.periodos_ft)
    ):
        for p in ps:
            dia = resultado.dia_da_jornada[id(p)]
            dias[dia][indice].append(p)
    return dias


def medir_dia(registro, captura, motores, dia, ps, ft,
              diario, marcos, parciais):
    colab = captura["colab"]
    cels = captura["celulas"]
    duracao = MotorBase._pausa_por_duracao_do_dia(ps)
    trabalhado = real(ps)

    # Mesmo deficit e classificacao da x_5.
    previsto = float(minutos_previstos_do_dia(colab, dia, celulas=cels))
    deficit = max(0.0, previsto - duracao - trabalhado)
    linha = diario.get(dia)
    atraso = round(float(getattr(linha, "horas_atraso", 0)) * 60, 9)
    antecipada = round(
        float(getattr(linha, "horas_saida_antecipada", 0)) * 60, 9
    )
    cobranca = atraso + antecipada
    excesso_dp = excesso(cobranca, deficit)

    marcados = [p for p in ps if p.pausa_pre_assinalada_min is not None]
    somente_duracao = bool(marcados) and all(
        p.pausa_pre_assinalada_duracao > 0 for p in marcados
    )

    registro.update(
        deficit_real=deficit,
        desconto_motor=desconto(ps),
        desconto_dia_pago=cobranca,
        excesso_motor=excesso(desconto(ps), deficit),
        excesso_dia_pago=excesso_dp,
        classe_A=somente_duracao and excesso_dp > 0,
    )

    if not ps:
        registro["estado"] = "sem_periodo_normal"
        return

    # Cada motor aplicou o teto na propria fatia.
    por_motor = defaultdict(list)
    for p in ps:
        por_motor[motores[id(p)]].append(p)

    tetos = []
    previstos = []
    causas = []

    for motor, pares in por_motor.items():
        prev = motor._previsto_do_dia(dia)
        if prev is None:
            registro["estado"] = "sem_juiz"
            return
        previstos.append(float(prev))
        causas.append(regras.motivo_nao_julga_pontualidade(motor))
        tetos.append(teto(
            float(prev),
            MotorBase._pausa_por_duracao_do_dia(pares),
            real(pares),
        ))

    registro.update(
        tetos_por_fatia=tetos,
        teto_motor=sum(tetos),
        fatias_normais=len(por_motor),
    )

    if len(set(previstos)) != 1 or len(set(causas)) != 1:
        registro["estado"] = "fatias_com_reguas_distintas"
        return

    motor = next(iter(por_motor))
    ec = getattr(motor, "_ec", None)
    te = getattr(ec, "tipo_escala", None)

    regua = periodo.Regua(
        previsto_min=previstos[0],
        intervalo_declarado_min=intervalo_declarado_do_dia(
            colab, dia, celulas=cels,
            folgas=motor.folgas_alimentadas,
        ),
        intra_cadastrada_min=intervalo_cadastrado(te, dia)[0],
        intra_do_perfil=getattr(motor, "_intra_do_perfil", None),
    )

    # Observa os argumentos REAIS recebidos pela releitura.
    pt_original = periodo.pontualidade_no_dia
    observado = {}

    def observar_releitura(
        dia, tuplas, trab_dia_min, fora_dia_min,
        regua, marcos_do_dia, fora_por_lei=None, *,
        parciais, pausa_pre_assinalada_duracao_min=0
    ):
        observado["teto"] = teto(
            regua.previsto_min,
            pausa_pre_assinalada_duracao_min,
            trab_dia_min + fora_dia_min,
        )
        return pt_original(
            dia, tuplas, trab_dia_min, fora_dia_min,
            regua, marcos_do_dia, fora_por_lei=fora_por_lei,
            parciais=parciais,
            pausa_pre_assinalada_duracao_min=(
                pausa_pre_assinalada_duracao_min
            ),
        )

    # reler altera os periodos em memoria.
    # O desconto do motor e DiaPago ja foram capturados.
    vista = SimpleNamespace(
        periodos=ps, periodos_ft=ft,
        dia_da_jornada={id(p): dia for p in ps + ft},
    )

    with patch.object(periodo, "pontualidade_no_dia",
                      new=observar_releitura):
        relido, censo = periodo.reler(
            vista, lambda d: regua,
            marcos={dia: marcos[dia]},
            fora_por_lei=causas[0],
            cct=cct_do_motor(motor),
            parciais_por_dia=parciais,
        )

    registro.update(
        teto_releitura=observado.get("teto"),
        desconto_releitura=desconto(relido.periodos),
    )

    if censo.sem_dia or censo.dias_sem_pontualidade_por_par_nao_lido:
        registro["estado"] = "releitura_incompleta"
    elif causas[0]:
        registro["estado"] = "fora_por_lei"
    elif "teto" not in observado:
        registro["estado"] = "teto_nao_observado"
    else:
        registro["estado"] = "medido"
        registro["tetos_diferentes"] = (
            abs(registro["teto_motor"] - observado["teto"]) > 1e-9
        )


def medir_colab(cid, mes):
    captura, motores = apurar(cid, mes)
    diario = diario_em_memoria(mes, captura)
    resultado = captura["resultado"]
    dias = agrupar(resultado)
    ini, fim = captura["janela"]

    marcos = alimentacao.marcos_por_dia(
        captura["colab"], resultado, ini, fim,
        celulas=captura["celulas"],
    )
    datas = sorted(set(dias) | set(diario))
    if datas:
        parciais = parciais_com_ponta_por_dia(
            captura["colab"], min(ini, datas[0]), max(fim, datas[-1])
        )
    else:
        parciais = {}

    registros = []
    for dia in datas:
        ps, ft = dias[dia]
        duracao = MotorBase._pausa_por_duracao_do_dia(ps)
        registro = dict(
            colab=cid, mes=mes, dia=dia.isoformat(),
            duracao_min=duracao,
            ft_min=real(ft),
            misto=duracao > 0 and real(ft) > 0,
        )
        try:
            with transaction.atomic():
                medir_dia(
                    registro, captura, motores, dia, ps, ft,
                    diario, marcos, parciais,
                )
        except Exception as exc:
            registro.update(estado="erro", erro=type(exc).__name__)

        registros.append(registro)

    return registros


def resumir(mes, registros, erros_pares):
    contagem = Counter(r["estado"] for r in registros)
    conhecidos = [r for r in registros if "excesso_motor" in r]
    positivos_a = [r for r in conhecidos if r["classe_A"]]
    mistos = [r for r in registros if r["misto"]]
    divergentes = [r for r in registros if r.get("tetos_diferentes")]

    por_colab = defaultdict(list)
    for r in conhecidos:
        por_colab[r["colab"]].append(r)

    for cid, rs in sorted(por_colab.items()):
        emitir(
            tipo="COLAB", mes=mes, colab=cid,
            maior_excesso_motor_dia=max(r["excesso_motor"] for r in rs),
            maior_excesso_dia_pago=max(r["excesso_dia_pago"] for r in rs),
            soma_excesso_motor=round(sum(r["excesso_motor"] for r in rs), 9),
            soma_excesso_dia_pago=round(
                sum(r["excesso_dia_pago"] for r in rs), 9
            ),
        )

    maior = max(conhecidos, key=lambda r: r["excesso_motor"],
                default=None)
    emitir(
        tipo="RESUMO", mes=mes,
        dias=len(registros),
        dias_mistos=len(mistos),
        colabs_mistos=len({r["colab"] for r in mistos}),
        dias_tetos_diferentes=len(divergentes),
        colabs_tetos_diferentes=len({r["colab"] for r in divergentes}),
        colabs_classe_A=len({r["colab"] for r in positivos_a}),
        dias_classe_A=len(positivos_a),
        maior_excesso_motor=maior if maior is not None else NV,
        estados=dict(contagem),
        erros_pares=erros_pares,
        erros_dias=contagem["erro"],
    )


def main():
    registros = defaultdict(list)
    erros_pares = Counter()
    erros = 0
    ok = 0
    esperados = 0
    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)

    try:
        if (connection.settings_dict["HOST"] != "sombra_db"
                or not connection.get_autocommit()):
            raise RuntimeError("sessao fora da sombra")

        with transaction.atomic(durable=True):
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                cursor.execute("SELECT current_database(), current_schema()")
                if cursor.fetchone() != ("sombra", "juliani"):
                    raise RuntimeError("banco ou schema incorreto")

            # Mesmo universo da frota de x_6.
            frota = list(
                FechamentoMensal.objects.filter(ano=ANO, mes__in=MESES)
                .order_by("colaborador_id", "mes")
                .values_list("colaborador_id", "mes").distinct()
            )
            esperados = len(frota)
            emitir(tipo="INICIO", agora=AGORA.isoformat(),
                   ano=ANO, meses=MESES, esperados=esperados,
                   unidade="minutos")

            for cid, mes in frota:
                try:
                    with transaction.atomic():
                        lote = medir_colab(cid, mes)
                        if transaction.get_rollback():
                            raise RuntimeError("rollback inesperado")
                        transaction.set_rollback(True)
                except Exception as exc:
                    erros += 1
                    erros_pares[mes] += 1
                    emitir(tipo="ERRO", colab=cid, mes=mes,
                           erro=type(exc)

[truncado em 20000 de 21216 caracteres]

_6295 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
