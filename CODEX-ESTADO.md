# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 08:19** · publicado em **18/12/2026 08:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 08:19 · sessao 3ef99ca23570 · MOTOR-LE-O-TURNO · construtor · origem=Code

**PAREI: ! MOTOR-LE-O-TURNO — t10**

A candidata está parcial. Dois bloqueios exigem ampliação do aval:

- **B:** HE paga zerada, mas o leitor descarta a pendência de 120 minutos com a janela de saída desligada (`app/ponto/janela_he.py:375`).
- **D:** a classificação mensal do Comercial ainda gera 120 min de HE50 e 360 min de HE100 na linha herdada (`app/ponto/motor_calculo_v2.py:3636`, `:3712`).

A herança de seis horas foi preservada (`app/ponto/motor_calculo_v2.py:2702`).

### Resultado diagnóstico

| Execução | Resultado |
|---|---|
| BASE | 10 falhas por asserção, controles E/F verdes |
| Candidata | 9 testes verdes, 2 vermelhos | [nao verificado]
| Mutantes | 16 falhas por asserção |
| Selos vizinhos | Bloqueados pela ausência de Django |

Evidências e diffs nomeados em [r.md](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:47).

Os mutantes restauram o pagamento automático pela L-084, as pontas cruas, o corte do trabalhado, a ausência do aviso, a base crua após a meia-noite, a autorização de D+1 sobre D e a alteração indevida do feriado. Também exercitam a propagação do dia remunerado, a pendência e a vigência. [Lista completa](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:121).

A proibição de `git commit` foi respeitada. Os hashes dos arquivos e a linha LEI-AKITA estão registrados em [r.md](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:26). [nao verificado]

**Certificação pelo Code e impacto em produção:** [nao verificado].

## 18/12 08:01 · sessao 17a838f9bc1c · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: localizar saída individualizada já existente da rodada 4, se houver [nao verificado] | onde: x_1_saida_rodada4.txt:3

**Bloqueio:** falta a chave individual `(competência, PK do colaborador)` nos objetos `2026-10.r4_residuo` e `2026-12.r4_residuo`. O JSON apresenta contagens, minutos e atributos agregados, sem identificação individual dos colaboradores ou respectivas empresas. (`x_1:3`)

| Comp. | ID do colaborador | Empresa | Minutos absolutos por campo (agregados) | Atributos presentes | Causa |
|---|---|---|---|---|---|
| 2026-10 — 13 FN (`x_1:3`) | [nao verificado] | [nao verificado] | `horas_trabalhadas`: 1.565,4 · `minutos_abonados`: 1.014 · `saldo_banco_horas`: 610,2 · `horas_saida_antecipada`: 570,6 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`: 236,4 cada · `horas_atraso`: 60,6 · `horas_intra_indenizada`: 60 · `horas_noturnas`: 0,6 | `regua_classe_do_vinculo_alterada`: 9 · `foto_de_vinculo_fora_dos_campos_comparados`: 9 · `ramo_executado_pontualidade_no_motor_comercial`: 9 · demais conforme contagens em `atributos_dos_falsos_negativos` | em aberto |
| 2026-12 — 4 FN (`x_1:3`) | [nao verificado] | [nao verificado] | `horas_trabalhadas`: 3.259,2 · `horas_intra_indenizada`: 14,4 | `regua_classe_do_vinculo_alterada`: 4 · `foto_de_vinculo_fora_dos_campos_comparados`: 4 · `ramo_executado_folga_trabalhada_sem_marco_da_janela`: 3 · `jornada_fechada_ate_4h_sem_pausa_batida`: 2 · demais conforme contagens em `atributos_dos_falsos_negativos` | em aberto |

**Conferência dos totais**

| Comp. | FN confirmados | Individualizados | Pendentes de identificação |
|---|---:|---:|---:|
| 10 (`x_1:3`) | 13 | 0 | 13 |
| 12 (`x_1:3`) | 4 | 0 | 4 |
| **Total** | **17** | **0** | **17** |

Os totais fecham quantitativamente. A lista individual ao DP permanece inviável com os anexos fornecidos, pois faltam as PKs e a associação dos minutos e atributos a cada pessoa-competência. (`x_1:3`, `x_2_le_estrat_4.md:8`, `x_2_le_estrat_4.md:10`)

## 18/12 08:00 · sessao aae67f435681 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: registrar os DESENHOS, ensaiar os dois pousos e despachar a opcao A ao Codex construtor | onde: .claude/skills/paradas-e-avais/SKILL.md:35

## (1) UI-SETAS-CLASSE — verde [nao verificado]

- **Solta o B3.** A linha literal `DESENHO` satisfaz o reconhecedor quanto à obra, à lei `juiz unico`, à pergunta e ao sítio existente. Deve entrar no topo do RELATO, com a parada marcada RESPONDIDA. (`bin/disjuntor.py:1122-1145`, `.claude/skills/paradas-e-avais/SKILL.md:35-38`)
- O juiz `destino_volta` existe, está declarado e recebe o Referer quando solicitado, submetendo-o à validação. A tag `voltar` consulta esse juiz. (`app/core/respostas.py:80-93`, `app/core/juizes.py:763-764`, `app/core/templatetags/nav_extras.py:41-45`, `app/docs/CORTES.md:689`)
- A explicação sobre a reprovação anterior ao CLEAR é compatível com a leitura dos verificadores da sessão pelo disjuntor. A cura efetiva de s4 a s11 permanece [nao verificado]. (`bin/disjuntor.py:1436-1454`)

## (2) PORTA-DO-EXPORT-SEM-BECO — verde [nao verificado]

- **Solta o B3 pelo DESENHO do Ronald.** A aprovação automática de árvore anteriormente reprovada sofre veto, enquanto a liberação literal por DESENHO dispensa a vinculação à árvore. (`bin/disjuntor.py:1595-1604`, `bin/disjuntor.py:1993-2013`)
- O sítio `app/docs/LEIS.md:117` existe. Seu item 2 ainda contém a redação anterior. O corte posterior determina expressamente a retenção exclusiva do colaborador com HE acima do limite e sem decisão. A emenda F8 deve entrar com o pouso. (`app/docs/CORTES.md:703`, `app/docs/BACKLOG.md:2513`)
- Os juízes indicados pelo corte existem. `classificar_export` decide a entrada no TXT e `dias_acima_do_limite_sem_decisao` identifica os dias pendentes. (`app/folha/export.py:876-885`, `app/folha/porta_export.py:205-239`)
- Aprovação c9b, identidade da árvore e os 18 dias retidos constam do dado fornecido [nao verificado].

### Rito de pouso dos itens (1) e (2) [nao verificado]

- Registrar as liberações no topo, observando a condição de linha nova e posterior ao disparo. A soltura efetiva do estado do B3 permanece [nao verificado]. (`bin/disjuntor.py:1993-2013`)
- Ensaiar sobre a main, resolver conflitos e certificar a árvore resultante pela inteira do pouso, com comparação antes do commit. (`.claude/skills/raias-e-pouso/SKILL.md:18-19`, `:41-50`, `.claude/skills/suite-e-pistas/SKILL.md:18`)
- Fazer o opus final da UI-SETAS após a inteira, por ser mão única segundo o escopo informado em `folha/`. (`CLAUDE.md:159-174`, `.claude/skills/cura-e-selos/SKILL.md:50-57`)
- Exigir `APROVA-DIFF` se o diff final alcançar caminhos guardados ou a pétrea. A incidência concreta depende dos diffs das duas raias [nao verificado]. (`bin/disjuntor.py:2567`, `:2578-2590`, `CLAUDE.md:301-307`)
- Cumprir o smoke de clique do Ronald nas duas cascas quando incidente a L-072, e registrar o smoke após o deploy. (`app/docs/LEIS.md:101`, `.claude/skills/front-ui/SKILL.md:15-16`, `.claude/skills/raias-e-pouso/SKILL.md:74-77`)

## (3) MOTOR-LE-O-TURNO — verde para a opção A [nao verificado]

O `!` é explícito e cobre os três sítios nomeados. A opção A cumpre a L-097 e o corte que transforma jornada longa em aviso. O novo aval autoriza a intervenção no motor dentro desse escopo. (`CLAUDE.md:119`, `:189-192`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:710`)

**Cura mínima por sítio**

| Sítio | O que deve fazer |
|---|---|
| `app/ponto/motor_calculo_v2.py:1748-1758` | Impedir que a saída da janela pela L-084 transforme jornada longa em HE automática. Preservar trabalhado, dispensa de penalidade de pontualidade e aviso CADASTRO x REALIDADE. Conferir também a saída equivalente em `:1790-1813`. |
| `app/ponto/motor_calculo_v2.py:1927-1934` | Impedir o escape das pontas cruas pela janela de saída desligada e assegurar que a autorização corresponda ao dia da jornada efetivamente remunerada. Preservar as decisões válidas e a vigência do cadastro. |
| `app/ponto/janela_he.py:173-191` | Preservar a saída real após a meia-noite para trabalhado e noturno, classificando como pendente a HE excedente sem decisão. A base da HE precisa respeitar essa separação no chamador (`app/ponto/motor_calculo_v2.py:1944-1948`, `:1975-1992`). |

A cura cabe na MENOS-E-MAIS mediante correção dos caminhos existentes da janela, aproveitando a base de HE, as decisões e os avisos existentes. (`CLAUDE.md:175-180`, `app/ponto/motor_calculo_v2.py:1825-1837`, `:1975-1992`)

**Alcance sobre as causas de x_4**

| Causa informada [nao verificado] | Alcance da opção A |
|---|---|
| L-084 — col988, 1.185,43 min | Coberta pelo caminho `motor_calculo_v2.py:1746-1758`. |
| RAMO2 (b) — col924 e col934, 1.443,51 min | Coberta pela separação de trabalhado e HE em `janela_he.py:183-191` e `motor_calculo_v2.py:1944-1948`. |
| DecisaoHE — col879, 747 min | Coberta pelo objetivo do aval, com ressalva obrigatória sobre o dia da decisão. |
| Dobra de feriado — col129, 1.296 min | Fora da cura. A L-097 tem emenda expressa para pagamento direto do feriado pelo ciclo. (`app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1037`, `:2002-2016`) |

**Ressalva do col879:** a janela consulta a decisão pelo dia do juiz, enquanto o cálculo mensal pode mudar o dia remunerado pela herança de até seis horas. O RED precisa provar a coerência entre autorização e dia remunerado. Corrigir apenas os retornos das pontas cruas pode deixar essa causa viva. Se a cura exigir ampliar o escopo para a herança do dia, cabe delimitar o `!`. (`app/ponto/motor_calculo_v2.py:1719`, `:1837`, `:2663-2691`, `:2742-2744`, `CLAUDE.md:189-192`, `app/docs/BACKLOG.md:2538`)

A sonda informa zero minutos pela causa janela desligada. Os minutos de x_4 são simulados e sua condição de minutos efetivamente novos permanece [nao verificado].

**Quem constrói:** Codex construtor, em cópia própria, com RED, mutantes, verificação, inteira e opus final independente. O motor saiu expressamente dos proibidos do wrapper. Eventual correção de `app/config/crons.py` pertence ao opus. (`CLAUDE.md:278-284`, `:293-307`, `bin/codex_pergunta.sh:270-292`, `app/docs/LEIS.md:149`)

A opção B é incompatível com o princípio que bloqueia pouso com dinheiro errado. (`CLAUDE.md:162-167`) [nao verificado]

## (4) FOLHA-ESTRATIFICA — verde [nao verificado]

O corte literal novo autoriza encerrar a investigação com os 17 resíduos explicitamente registrados. A L-117 reconhece a autoridade do corte do Ronald, e o rito do LAÇO admite decisão dele sobre o escopo. (`app/docs/LEIS.md:140`, `CLAUDE.md:204-210`, `app/docs/CORTES.md:706`)

- **L-099:** os resíduos devem permanecer identificados como causa em aberto. As causas conhecidas conservam suas respectivas donas. (`app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2619`)
- **L-117:** a decisão é do Ronald e resolve a lacuna deixada pelo aval anterior, que mandava investigar os 17 FN. (`app/docs/PROMPTS.md:3982`, `app/docs/LEIS.md:140`)
- **Dinheiro:** encaminhar a lista ao DP atende ao destino previsto. A competência 09 segue guardada e qualquer alteração nela exige `!`. (`app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:39-45`, `CLAUDE.md:189`)

O encerramento deve registrar os 17 FN históricos, seus minutos, a causa incompleta e o controle da 09 indeterminado. A dispensa do PRONTO anterior de FP/FN zero decorre deste corte específico. (`app/docs/CORTES.md:713`, `app/docs/LEIS.md:140`) Os números da R4, a perda da fotografia histórica e a entrega efetiva da lista ao DP permanecem [nao verificado].

**Correção de referência:** nesta cópia, TETO-VIRA-AVISO-1712-1805 está em `app/docs/CORTES.md:710`.

## 18/12 07:37 · sessao bec68e0ce0e9 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

Entregue em [app/r.md](./r.md:1).

- Caso (j) atualizado para `lampadas.[].hora`, preservando ambas as condições (`bin/tests/test_leitores_de_chave.sh:112-121`).
- Bateria completa **verde**, rc 0 em 139 segundos. [nao verificado]
- **DG = `[]`, DL = `1`** (`app/r.md:33`).
- Os dois mutantes falharam como esperado, ao remover a leitura de `hora` e ao introduzir a leitura de `entrada` (`app/r.md:18-19`).

Sem commit. Certificação pelo Code e opus verificador [nao verificado]. [nao verificado]

## 18/12 06:58 · sessao 066b57d3134a · O317 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: certificar os dois mutantes isoladamente | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:504

## 1. Porta de produção — conforme

Os dois testes novos alcançam a conferência real pelo seguinte caminho. [nao verificado]

- O auxiliar chama o comando real com `--apply` e exige uma batida plantada. `app/chamados/tests/test_o317_b1_lavra_unica.py:78-91`
- O passivo compartilha o mapa de lavras, planta pela porta oficial e executa a REGEN. `app/chamados/services/passivo_validado.py:533-551,633` · `app/chamados/services/materializacao.py:1703-1711`
- O registro da batida encaminha o mapa ao callback. A REGEN preenche esse mapa com os insumos efetivamente lavrados. `app/ponto/registro_batida.py:228-278` · `app/ponto/portas/regen_exportada.py:283-305`
- Após o commit, o callback relê o colaborador sob trava e chama `_insumos_da_lavra_conferem`. O observador do teste executa a função original e preserva seu retorno. `app/ponto/services/fechamento.py:2214-2238,2252-2257,2283-2303` · `app/chamados/tests/test_o317_b1_lavra_unica.py:473-484`

A fixture monta as precondições do passivo. A prova de lavra é produzida pelo escritor real. `app/chamados/tests/test_o317_b1_lavra_unica.py:66-91,309-326` · `app/ponto/services/fechamento.py:1553-1559`

**Corrida alcançável em produção.** O cadastro de feriado e a alteração do corte possuem escritores reais capazes de gravar entre o commit do par e a releitura do callback. O teste força essa sequência registrando previamente o callback da alteração. `app/core/views_config.py:83-86` · `app/colaboradores/views.py:564-566` · `app/colaboradores/services/estrutura.py:18-22` · `app/chamados/tests/test_o317_b1_lavra_unica.py:485-500`

Ocorrência efetiva dessa corrida em produção [nao verificado].

## 2. Expectativas pela regra — conforme

| Expectativa | Fundamento |
|---|---|
| Nova lavra | A prova anterior perdeu validade pela alteração de um insumo financeiro. `app/docs/LEIS.md:115,147` |
| HE de feriado positiva | Jornada diurna de 02/07, com quatro batidas, escala 6x1 e cadastro nacional posterior. L-085 e L-086 emendada. `app/docs/LEIS.md:119-120` · `app/chamados/tests/test_o317_passivo_pela_porta.py:59-65` · `app/chamados/tests/test_o317_b1_lavra_unica.py:391-398,514-529` |
| Retirada de 20/07 | O corte passa de 21 para 20. Julho passa a terminar em 19/07, conservando a competência da batida de 08/07. `app/docs/LEIS.md:77,125` · `app/chamados/tests/test_o317_b1_lavra_unica.py:536-558` |

O uso de `_feriados_da_lavra` em R11 serve para controlar a igualdade do calendário. A expectativa financeira e as datas da janela são independentes dessa comparação. `app/chamados/tests/test_o317_b1_lavra_unica.py:550-558`

Relógio fixado em 09/07/2026, fuso explícito e ordem dos callbacks controlada dentro do próprio teste. Nenhuma dependência de ordem entre testes identificada. `app/chamados/tests/test_o317_b1_lavra_unica.py:41-57,483-500`

## 3. Preservação dos R10/R11 originais — conforme

Comparação com o delta x_3.

| Trecho b9 | Trecho b10 | Resultado |
|---|---|---|
| 390–399 | 389–398 | Preparação extraída, preservadas as duas asserções das batidas. |
| 401–441 | 405–445 | R10 preservado integralmente, incluindo pendência, conteúdo do pedido, ausência de lavra pelo cadastro, baixa, contagem de lavras e HE positiva. |
| 443–466 | 447–470 | R11 preservado integralmente, incluindo limites, pendência, duas lavras, retirada da ponta e baixa. |

Referência de conferência na cópia: `app/chamados/tests/test_o317_b1_lavra_unica.py:388-470`. Nenhuma asserção antiga afrouxada.

## 4. BLOQUEIO — certificação dos mutantes

A análise estática indica que ambos os mutantes, aplicados conforme as substituições descritas em x_4, devem cair por `AssertionError` fora do callback. [nao verificado]

| Mutante | Teste | Falha prevista | [nao verificado]
|---|---|---|
| `b4_m_i_feriado_r10` | R10 novo, linha 509 | `assertFalse(confere)` na linha 504, pois a janela confere e o mutante aceita o calendário alterado. |
| `b4_m_j_r11` | R11 novo, linha 531 | `assertFalse(confere)` na linha 504, pois o calendário confere e o mutante aceita a janela alterada. |

`app/ponto/services/fechamento.py:636-645` · `app/chamados/tests/test_o317_b1_lavra_unica.py:502-558`

O anexo x_9 registra candidata `rc=0`, 189 testes, e um RED com `failures=1` identificado como R10 novo. Falta a identificação inequívoca do mutante executado e o resultado individual de R11. `x_9_red.txt:1-3` [nao verificado]

**Certificação individual dos dois mutantes por FAIL, sem ERROR, [nao verificado].** Esse é o único bloqueio desta volta. A prova por mutantes é obrigatória em mão única. `CLAUDE.md:163-173`

## FILA — 2 achados anteriores

1. **Recusa tardia do emissor.** O evento é criado antes da validação de `agora` pela porta de baixa. `app/ponto/portas/celula.py:1517-1545`
2. **Baixa com grade incompleta.** A falha de grade pode deixar campos nulos e ainda contabilizar o mensal como processado. O consumidor decide a baixa por `lavrados`. `app/ponto/services/fechamento.py:1360-1372,1552-1559` · `app/chamados/reconciliador.py:1651-1656`

Ambos são anteriores à b10 e permanecem fora do delta de testes apresentado em x_3. [nao verificado]

**Parecer:** construção estática aprovada. Certificação final pendente dos dois resultados individuais de mutação. `app/chamados/tests/test_o317_b1_lavra_unica.py:472-558` · `CLAUDE.md:163-173`

## 18/12 06:42 · sessao b2130e0c2e29 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: certificar RED de k7_m6 | onde: app/ponto/tests/test_f4e_ordem_batida.py:319

## BLOQUEIO — 0

**1. k7_m6 — morte por asserção demonstrada estaticamente.**

- O teste executa `_Sessao._rastrear` e `_espera_ou_insert` reais. Registra a trava concluída, inicia o UPDATE e fornece ao observador o SQL anterior (`app/ponto/tests/test_f4e_ordem_batida.py:299-317`).
- GREEN retorna `('UPDATE', BATIDA)`. O mutante retorna `('trava', CHAMADO)`. Ambos chegam à asserção da linha 319, que falha no mutante (`app/ponto/tests/test_f4e_ordem_batida.py:90-97,139-154,270-282,319`).
- O relógio monotônico e a espera do evento estão controlados pelo teste (`app/ponto/tests/test_f4e_ordem_batida.py:315-317`).

A execução efetiva do mutante k7_m6 e sua inclusão na certificação PostgreSQL permanecem [nao verificado].

**2. k7_m3 — equivalente.**

A relação reversa `disputas` corresponde ao FK `colaborador`, com `fechada_em` anulável (`app/chamados/models.py:1970-1991`). Na variante descrita, as duas condições sobre `disputas` incidem sobre a mesma linha relacionada.

Para colaborador desligado, sem chamado em `NAO_FECHADOS`, a comparação resulta em:

| Disputas | Subconsulta | Join reverso |
|---|---|---|
| Nenhuma | Exclui | Exclui |
| Somente fechadas | Exclui | Exclui |
| Somente abertas | Inclui | Inclui |
| Aberta e fechada | Inclui | Inclui |

O `OR` inclui também quem possui chamado não fechado. `distinct()` elimina a multiplicação de linhas e `order_by('pk')` garante a mesma ordem dos donos (`app/chamados/management/commands/reparar_passivo_desligamento.py:32-38`). O filtro de desligamento é idêntico (`app/colaboradores/services/desligamento.py:39-50`).

Equivalência demonstrada para um estado fixo dos dados. Custo das consultas [nao verificado].

**3. k7_m2 — órfão removido, via preservada.**

- Todos os retornos do juiz estão enumerados explicitamente e nenhum devolve `cascade`. A guarda consumidora agora verifica somente `desligado` (`app/chamados/models.py:1440-1464,1492-1495`).
- O repasse acrescenta apenas os motivos próprios de limbo, exportação e `porta_nao_reabriu` ao vocabulário do juiz (`app/chamados/services/disputa_emissao.py:2134-2155`).
- O backfill consome esses resultados. Suas recusas adicionais dizem respeito à empresa, ao universo sob trava e à classe da exceção (`app/chamados/management/commands/backfill_fio_morto_e4b.py:94-101,219-226,281,343-351,500-501,530-532,567-570`).

Nenhum caminho produtor de `cascade` como motivo de recusa da reabertura foi encontrado nesses fluxos.

A via `VIA_CASCADE` continua cadastrada, gravada por `encerrar` e tratada no renascimento e na adesão (`app/chamados/catalogo/motor.py:88-96`, `app/chamados/models.py:1108-1110,1839-1846`, `app/chamados/services/adesao.py:93-98`). Os testes preservam a reabertura direta após readmissão e com premissa viva (`app/chamados/tests/test_desligado_porta_do_chamado.py:135-165`).

**4. AST — contrato estrutural adequado para L-111.**

Inspeciona comparações da porta real e rejeita a reintrodução do literal `cascade` na guarda mutada (`app/chamados/tests/test_contract_recusa_reabertura.py:8-23`). O RED fornecido registra uma falha nesse teste (`x_9_red.txt:2-3`).

Seu alcance é específico. Comparações invertidas ou motivos introduzidos por constantes indiretas escapariam ao filtro AST. A prova do vocabulário continua fundamentada nos retornos do juiz (`app/chamados/tests/test_contract_recusa_reabertura.py:15-23`, `app/chamados/models.py:1440-1464`).

## FILA — 1

- A docstring do juiz omite `desligado` da enumeração dos motivos, embora ele seja o primeiro retorno possível. Divergência anterior à cura k16 (`app/chamados/models.py:1422-1423,1440-1441`, `x_2_delta_k15_k16.patch`).

## Limites da verificação

Hash e diff integral contra a main [nao verificado]. A cópia está sem metadados Git. O parecer fundamenta-se nos arquivos disponíveis e nos anexos fornecidos. Nenhum arquivo foi alterado.

## 18/12 06:18 · sessao 35960d302eb0 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

**k16 entregue** em [app/r.md](/home/ronald/wt-codex-desligado-porta-do-chamado-061326/app/r.md:5), com diff, censo e verificações.

- Guarda corrigida para `if _rec == 'desligado':` (`app/chamados/models.py:1494`).
- Nenhum outro leitor órfão encontrado (`app/r.md:11-23`).
- Teste estrutural novo com RED e GREEN locais (`app/r.md:52-65`).

**Mutante:** restaurar `if _rec in ('desligado', 'cascade'):` na linha 1494. O teste falha por `AssertionError` (`app/chamados/tests/test_contract_recusa_reabertura.py:23`).

HEAD preservado, sem commit (`app/r.md:70-77`). Certificação pelo Code e Opus [nao verificado].

## 18/12 06:16 · sessao a099fa6ee43b · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: 8 dias com HE positiva identificados na sonda, somando 4.671,94 min | proximo: Ronald, pode enviar x_2, x_4 e o restante de x_1? | onde: x_1_sonda.jsonl:1-8

O dado recebido termina durante o JSONDUMP de col155 em 14/11. A comparação com os valores anteriores depende dos anexos x_2 e x_4 [nao verificado].

### Tabela de classificação

Os minutos abaixo são os valores simulados. A numeração de x_1 começa no primeiro JSONDUMP recebido.

| Colab | Dia | Rubrica | Min | Causa | Linha x_1 | Arquivo:linha | Dono muda? | Minuto novo ou mudança de dia? |
|---|---|---|---:|---|---|---|---|---|
| col879 | 16/10 | HE50 + HE100 | 120 + 627 | **4 — DecisaoHE autorizada de 17/10** | 1 | app/ponto/motor_calculo_v2.py:1881,1933,2691 | Sim, juiz 17→pago 16 | Pagamento anterior [nao verificado] |
| col924 | 21/09 | HE50 + HE100 | 120 + 665,90 | **3 — RAMO2(b)** | 2 | app/ponto/janela_he.py:183-191 | Juiz e pago em 21/09 | [nao verificado] |
| col934 | 16/10 | HE50 + HE100 | 120 + 537,61 | **3 — RAMO2(b)** | 3 | app/ponto/janela_he.py:183-191 | Batida de 17 absorvida como saída de 16 | [nao verificado] |
| col988 | 16/10 | HE50 + HE100 | 120 + 324,62 | **2 — L-084** | 4 | app/ponto/motor_calculo_v2.py:1746-1758,2691 | Sim, juiz 17→pago 16 | [nao verificado] |
| col988 | 29/10 | HE50 + HE100 | 120 + 620,81 | **2 — L-084** | 5 | app/ponto/motor_calculo_v2.py:1746-1758,2691 | Período aberto de 30→29, com zero trabalhado | [nao verificado] |
| col129 | 02/11 | HE100 feriado | 432 | **5 — Dobra de feriado** | 6 | app/ponto/motor_calculo_v2.py:1037,2002-2016 | Juiz e pago em 02/11 | [nao verificado] |
| col129 | 08/11 | HE100 feriado | 432 | **5 — Dobra de feriado** | 7 | app/ponto/motor_calculo_v2.py:1037,2002-2016 | Juiz e pago em 08/11 | [nao verificado] |
| col129 | 15/11 | HE100 feriado | 432 | **5 — Dobra de feriado** | 8 | app/ponto/motor_calculo_v2.py:1037,2002-2016 | Juiz e pago em 15/11 | [nao verificado] |

A coluna de dono descreve a relação entre o juiz e o dia pago na própria simulação. A mudança histórica em relação ao DIFF permanece [nao verificado].

### Conferência dos dois casos do laudo

**col879 — 16/10, 1.767 minutos**

A sonda confirma dois períodos pagos no dia 16.

- 16/10, 20h até 17/10, 05h — 480 min trabalhados.
- 17/10, 08h até 18/10, 05h27 — 1.287 min trabalhados, dos quais 747 de HE.

Total de **1.767 min**, com intervalo de três horas entre os períodos. O segundo herda o dia do primeiro pela regra de até seis horas. A janela de 17/10 retorna `autorizado=true`, enquanto a decisão de 16/10 é `nao`. Isso explica por que a autorização de outro dia produz HE na linha do dia 16. `x_1_sonda.jsonl:1`, `app/ponto/motor_calculo_v2.py:1837,1933-1934,2663-2691`.

Se os 747 minutos já estavam pagos em 17/10 anteriormente, [nao verificado].

**col934 — desaparecimento de 17/10**

A batida PK 129443, de 17/10 às 06h56, gravada como `E`, aparece no juiz como saída do turno iniciado em 16/10. O motor recebe essa saída e consolida o período em 16/10, com 1.377,61 min trabalhados e 657,61 min de HE. `x_1_sonda.jsonl:3`, `app/ponto/adaptador_motor.py:71-81`, `app/ponto/janela_he.py:183-191`.

Isso explica a absorção da batida de 17/10. O desaparecimento efetivo da linha de pagamento anterior e seu saldo dependem de x_4 [nao verificado].

### Minutos por causa

| Causa | HE simulada (min) | Fonte |
|---|---:|---|
| 1 — Janela desligada | 0 | x_1_sonda.jsonl:1-8 |
| 2 — L-084 | 1.185,43 | x_1_sonda.jsonl:4-5 |
| 3 — RAMO2(b) | 1.443,51 | x_1_sonda.jsonl:2-3 |
| 4 — DecisaoHE autorizada | 747,00 | x_1_sonda.jsonl:1 |
| 5 — Dobra de feriado | 1.296,00 | x_1_sonda.jsonl:6-8 |
| **Total simulado** | **4.671,94** | x_1_sonda.jsonl:1-8 |

A HE100 feriado é contabilizada uma única vez, pois integra HE100 (`app/ponto/motor_calculo_v2.py:2012`).

**Total de minutos NOVOS pagos: [nao verificado].** Faltam os deltas de x_4 para descontar os minutos anteriormente pagos em outros dias.

## 18/12 06:12 · sessao dfb932ebf9ba · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

Entregue em [app/r.md](r.md:3).

- **x_1 — equivalente.** `cascade` é uma recusa inalcançável. Sai da bateria. [Prova](r.md:5)
- **x_2 — equivalente.** Ambas as consultas produzem o mesmo lote de donos. Sai da bateria. [Prova](r.md:13)
- **x_3 — teste entregue.** Restaurar `_operacao(sql)` provoca o FAIL esperado ao confundir a trava anterior com o UPDATE em execução. [Teste](ponto/tests/test_f4e_ordem_batida.py:299)

Certificação RED-CERTO pelo Code [nao verificado].

## 18/12 06:12 · sessao a125f7599dc8 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: script | proximo: rodar na sombra | onde: logs/sombra/causas_he_t9.py

ARQUIVO: logs/sombra/causas_he_t9.py

```python
import sys

sys.dont_write_bytecode = True

import io
import json
import logging
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from unittest.mock import Mock, patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from core.feriados import feriados_do_colab
from escala.servico_jornada import escala_vigente
from ponto import janela_he as jh
from ponto.janelas import janela_fechamento
from ponto.models import DecisaoHE, DiaPago
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import dia_pago
from ponto.services.fechamento import (
    apurar_por_fatia,
    recalcular_fechamento_mes,
)
from ponto.turnos import turnos_do_colab


ANO = 2026
UM_DIA = timedelta(days=1)

# Alvos do anexo x_1 e competencias do x_2.
# Col155: dia especifico [nao verificado].
ALVOS = {
    (879, 10): [date(ANO, 10, 16)],
    (924, 10): [date(ANO, 9, 21)],
    (934, 10): [date(ANO, 10, 16)],
    (988, 10): [date(ANO, 10, 16)],
    (988, 11): [date(ANO, 10, 29)],
    (129, 11): [date(ANO, 11, d) for d in (2, 8, 15)],
    (155, 11): None,
}


def minuto_relogio(t):
    return (
        t.hour * 60 + t.minute
        + t.second / 60 + t.microsecond / 60000000
    )


def serializar(obj):
    if isinstance(obj, datetime):
        local = timezone.localtime(localizar(obj))
        return {
            "dia": local.date().isoformat(),
            "min": minuto_relogio(local),
        }
    if isinstance(obj, date):
        return obj.isoformat()
    if isinstance(obj, time):
        return minuto_relogio(obj)
    if isinstance(obj, Decimal):
        return str(obj)
    raise TypeError(type(obj).__name__)


def batida(b):
    if b is None:
        return None
    return {
        "pk": getattr(b, "pk", None),
        "local": timezone.localtime(b.timestamp),
        "tipo": b.tipo,
        "intervalo": getattr(b, "is_intervalo", None),
    }


# app/ponto/motor_calculo_v2.py:1544-1567
def cadastro_janela(emp):
    if emp is None:
        return None
    return {
        "empresa_pk": emp.pk,
        "ativa": emp.janela_he_ativa,
        "desde": emp.janela_he_desde,
        "saida_ativa": emp.janela_he_saida_ativa,
        "piso_min": emp.janela_he_piso_min,
        "teto_entrada_min": emp.janela_he_teto_min,
        "teto_saida_min": emp.janela_he_saida_teto_min,
    }


# Distancias assinadas, com os helpers reais da janela.
# app/ponto/janela_he.py:44-68,139-147
# app/ponto/motor_calculo_v2.py:1746-1749
def distancias(entrada, saida, marcos, dia_juiz):
    if entrada is None or not marcos or marcos[0] is None:
        return None

    hi, hf = marcos[:2]
    e, s = localizar(entrada), localizar(saida)
    ms = jh.marco_de_saida(s, hi, hf, e, dia_juiz)

    return {
        "entrada_min": -jh.minutos_ate_o_marco(e, hi, dia_juiz),
        "saida_min": (
            -jh.minutos_apos_o_marco(s, ms)
            if ms is not None else None
        ),
        "marco_saida": ms,
    }


# app/ponto/turnos.py:43,1840-1855
def turno(t, marcos):
    return {
        "dono": t.data_turno,
        "entrada": batida(t.entrada),
        "saida": batida(t.saida),
        "aberto": t.aberto,
        "cruza_meia_noite": t.cross_meianoite,
        "batidas": [batida(b) for b in t.batidas],
        "distancias_min": distancias(
            t.entrada.timestamp if t.entrada else None,
            t.saida.timestamp if t.saida else None,
            marcos,
            t.data_turno,
        ),
    }


def batidas_proximas(batidas, dia):
    return [
        batida(b) for b in batidas
        if dia - UM_DIA
        <= timezone.localtime(b.timestamp).date()
        <= dia + UM_DIA
    ]


# Observa os retornos REAIS durante a apuracao da folha.
# app/ponto/services/fechamento.py:965-967,410-442
# app/ponto/services/espelho.py:1212-1220
def criar_trace(fatias, batidas_competencia):
    metodos = (
        "calcular_mes",
        "_empresa_da_janela_do_dia",
        "_janela_do_dia",
        "_saida_efetiva",
        "_feriado_dobra_no_dia",
        "_dia_sem_previsto_fora_da_janela",
    )
    codigos = {
        getattr(MotorBase, nome).__code__: nome
        for nome in metodos
    }
    codigos[jh.saida_efetiva.__code__] = "janela_he.saida_efetiva"

    codigo_fatia = apurar_por_fatia.__code__
    codigo_fechamento = recalcular_fechamento_mes.__code__

    def trace(frame, event, arg):
        if event != "call":
            return None

        if (
            frame.f_code == codigo_fatia
            and frame.f_back.f_code == codigo_fechamento
        ):
            batidas_competencia[:] = list(frame.f_locals["batidas"])
            return None

        nome = codigos.get(frame.f_code)
        if nome is None:
            return None

        ancestral = frame.f_back
        while ancestral is not None:
            if ancestral.f_code == codigo_fatia:
                break
            ancestral = ancestral.f_back

        if (
            ancestral is None
            or ancestral.f_back.f_code != codigo_fechamento
        ):
            return None

        contexto = ancestral.f_locals
        motor = frame.f_locals.get("self")

        if nome == "janela_he.saida_efetiva":
            motor = frame.f_back.f_locals.get("self")

        if not isinstance(motor, MotorBase):
            return None

        fatia = fatias.setdefault(id(motor), {
            "motor": motor,
            "escala_pk": contexto["esc"].pk,
            "ini": contexto["fatia_ini"],
            "fim": contexto["fatia_fim"],
            "dias": set(contexto["_dias_da_fatia"]),
            "eventos": [],
            "turnos": [],
            "batidas": [],
        })

        if nome == "calcular_mes":
            fatia["batidas"] = list(frame.f_locals["batidas"])

        def retorno(f, evento, valor):
            if evento != "return":
                return retorno

            v = f.f_locals
            linha = f.f_lineno

            if nome == "calcular_mes":
                # app/ponto/motor_calculo_v2.py:2656-2657
                fatia["turnos"] = list(
                    getattr(motor, "_turnos_juiz_calc", ())
                )
                return retorno

            pai = (
                f.f_back.f_locals
                if nome == "janela_he.saida_efetiva"
                else v
            )

            entrada = pai.get("entrada")
            saida = pai.get("saida")
            if nome == "_dia_sem_previsto_fora_da_janela":
                saida = v["periodo"].saida

            dia = v.get("dia")
            dia_juiz = None

            if entrada is not None:
                # app/ponto/motor_calculo_v2.py:1039-1054
                dia_motor, dia_juiz = motor._dia_do_turno_do_par(
                    entrada
                )
                if dia is None:
                    dia = dia_motor

            dia_pago = None
            anterior = f.f_back
            while anterior is not None and anterior is not ancestral:
                if anterior.f_code.co_name == "calcular_periodo":
                    dia_pago = anterior.f_locals.get("dia_jornada")
                if anterior.f_code == MotorBase.calcular_mes.__code__:
                    dia_pago = (
                        dia_pago
                        or anterior.f_locals.get("data_jornada")
                    )
                    break
                anterior = anterior.f_back

            registro = {
                "funcao": nome,
                "linha_retorno": linha,
                "dia": dia,
                "dia_juiz": dia_juiz,
                "dia_pago": dia_pago,
                "entrada": entrada,
                "saida": saida,
            }

            if nome == "_empresa_da_janela_do_dia":
                registro.update({
                    "vigente_no_dia": valor is not None,
                    "cadastro": cadastro_janela(
                        getattr(motor, "_empresa_da_janela", None)
                    ),
                })

            elif nome == "_janela_do_dia":
                # app/ponto/motor_calculo_v2.py:1711-1837
                registro.update({
                    "janela": valor,
                    "marcos_lidos": v.get("_marcos"),
                    "dist_entrada_par_min": v.get("_dist_e"),
                    "dist_saida_par_min": v.get("_dist_s"),
                    "dist_entrada_dia_min": v.get("_de_b"),
                    "dist_saida_dia_min": v.get("_ds_b"),
                    "entrada_do_dia": v.get("_ed_b"),
                    "saida_do_dia": v.get("_sd_b"),
                    "L084_excluiu_janela": linha in (1758, 1813),
                    "folga_do_par": getattr(
                        motor, "_folga_do_par", {}
                    ).get(entrada),
                })

            elif nome == "_saida_efetiva":
                # app/ponto/motor_calculo_v2.py:1927-1948
                registro["retorno"] = valor

            elif nome == "janela_he.saida_efetiva":
                # app/ponto/janela_he.py:183-191
                registro.update({
                    "marco_saida": v["marco_saida"],
                    "ramo2_b": linha == 191 if valor is not None else None,
                    "retorno": valor,
                })

            elif nome == "_feriado_dobra_no_dia":
                # app/ponto/motor_calculo_v2.py:1017-1037
                registro["dobra"] = valor

            elif nome == "_dia_sem_previsto_fora_da_janela":
                # app/ponto/motor_calculo_v2.py:1608-1676
                registro.update({
                    "folga": v.get("_por_folga"),
                    "minutos_bloqueados": v.get("_m"),
                })

            fatia["eventos"].append(registro)
            return retorno

        return retorno

    return trace


def apurar(colab, mes):
    fatias = {}
    batidas_competencia = []
    linhas = {}
    periodos = []
    chamadas_lavra = 0

    lavrar_real = dia_pago.lavrar

    # Mesmo mecanismo de interceptacao do anexo x_3.
    # app/ponto/services/dia_pago.py:160-396
    # app/ponto/services/fechamento.py:1423-1515
    def capturar(c, mes_lavra, ano_lavra, **kwargs):
        nonlocal chamadas_lavra

        if kwargs.get("versao") == "oraculo":
            return 0

        if (c.pk, mes_lavra, ano_lavra) != (colab.pk, mes, ANO):
            raise RuntimeError("lavra divergente")

        chamadas_lavra += 1

        # Le a classificacao e o dono publicados pelo motor. [nao verificado]
        # app/ponto/services/dia_pago.py:109-127,198-278
        mapa = kwargs["dia_da_jornada"]

        grupos = {
            "normal": kwargs["periodos"],
            "ft_certa": kwargs["ft_certa"],
            "ft_sem_escala": kwargs["ft_sem_escala"],
            "ft_feriado": [f[0] for f in kwargs["ft_feriado"]],
        }

        for grupo, lista in grupos.items():
            for p in lista:
                periodos.append({
                    "dia_pago": dia_pago._dia_de(p, mapa),
                    "dia_motor": mapa.get(id(p)),
                    "grupo": grupo,
                    "entrada": p.entrada,
                    "saida": p.saida,
                    "entrada_efetiva": p.efetivo_entrada,
                    "saida_efetiva": p.efetivo_saida,
                    "saida_base_he": p.saida_da_base_da_he,
                    "trabalhado_min": p.minutos_trabalhados,
                    "base_he_min": p.minutos_base_da_he,
                    "fora_janela_min": p.minutos_fora_janela,
                    "HE50_min": p.minutos_extra_50,
                    "HE100_min": p.minutos_extra_100,
                    "HE100_feriado_min": p.minutos_extra_100_feriado,
                    "intra_min": p.minutos_intrajornada_indenizada,
                })

        destino = Mock()
        destino.delete.return_value = (0, {})

        with patch.object(
            DiaPago.objects, "filter", return_value=destino
        ) as filtro, patch.object(
            DiaPago.objects, "bulk_create",
            side_effect=lambda novas: novas,
        ) as gravacao:
            quantidade = lavrar_real(
                c, mes_lavra, ano_lavra, **kwargs
            )

        filtro.assert_called_once_with(
            colaborador=c, mes=mes, ano=ANO, versao="motor"
        )
        destino.delete.assert_called_once_with()
        gravacao.assert_called_once()

        novas = gravacao.call_args.args[0]
        if quantidade != len(novas):
            raise RuntimeError("lote incompleto")

        # app/ponto/services/dia_pago.py:202-207,261-267,368-390
        for linha in novas:
            if linha.tipo != DiaPago.TIPO_DIA:
                continue

            if linha.data in linhas:
                raise RuntimeError("dia duplicado")

            linhas[linha.data] = {
                "trabalhado_min": Decimal(str(linha.horas_trabalhadas)) * 60,
                "HE50_min": Decimal(str(linha.horas_extras_50)) * 60,
                "HE100_min": Decimal(str(linha.horas_extras_100)) * 60,
                "HE100_feriado_min": (
                    Decimal(str(linha.horas_extras_100_feriado)) * 60
                ),
            }

        return quantidade

    trace_anterior = sys.gettrace()

    with patch.object(dia_pago, "lavrar", new=capturar):
        try:
            sys.settrace(criar_trace(fatias, batidas_competencia))

            # app/ponto/services/fechamento.py:627-651,720-727
            fechamentos = recalcular_fechamento_mes(
                mes,
                ANO,
                colaborador_ids=[colab.pk],
                somente_leitura=True,
                lavrar_dias_pagos=True,
                retornar_objeto=True,
                propagar_falha=True,
            )
        finally:
            sys.settrace(trace_anterior)

    if set(fechamentos) != {colab.pk} or chamadas_lavra != 1:
        raise RuntimeError("apuracao incompleta")

    return fatias, batidas_competencia, linhas, periodos


def sondar(colab, mes, datas):
    # app/ponto/janelas.py:66-69
    ini, fim = janela_fechamento(mes, ANO, colab.empresa)

    if datas is None:
        datas = [
            ini + timedelta(days=i)
            for i in range((fim - ini).days + 1)
        ]

    fatias, batidas, linhas, periodos = apurar(colab, mes)

    # Juiz historico real do pareamento.
    # app/ponto/turnos.py:1840-1938
    historico = turnos_do_colab(colab, ini, fim + UM_DIA)

    # app/core/feriados.py:135-167
    feriados = feriados_do_colab(colab, ini, fim + UM_DIA)

    cache_marcos = {}

    def marcos_ec(dia):
        if dia not in cache_marcos:
            # app/escala/servico_jornada.py:15-60
            # app/escala/models.py:1237-1272
            ec = escala_vigente(colab, dia)
            cache_marcos[dia] = (
                ec.pk if ec else None,
                ec.marcos_do_dia(dia) if ec else None,
            )
        return cache_marcos[dia]

    for fatia in fatias.values():
        m = fatia["motor"]

        fatia["janela_lida_na_apuracao"] = getattr(
            m, "_janela_lida", False
        )
        fatia["decisoes_lidas_na_apuracao"] = getattr(
            m, "_he_decisoes_lidas", False
        )

        # Consulta pelo carregador REAL, inclusive recusas do sistema.
        # app/ponto/motor_calculo_v2.py:1569-1593
        m._carregar_decisoes_he()

    for dia in datas:
        dias_turnos = (dia, dia + UM_DIA)
        ec_pk, marcos = marcos_ec(dia)

        # app/ponto/models.py:1315-1320,1347-1365
        decisoes = list(
            DecisaoHE.objects.vigentes().filter(
                colaborador_id=colab.pk, data=dia
            ).values(
                "pk", "estado", "origem", "minutos_na_decisao"
            )
        )

        dump = {
            "empresa_pk": colab.empresa_id,
            "colaborador_pk": colab.pk,
            "ano": ANO,
            "mes": mes,
            "dia": dia,
            "competencia": [ini, fim],
            "escala_pk": ec_pk,
            "marcos_hi_hf_hii_hfi_min": marcos,
            "cadastro_empresa": cadastro_janela(colab.empresa),
            "decisoes_vigentes": decisoes,
            "feriado": dia in feriados,
            "dia_pago_simulado_min": linhas.get(dia),
            "batidas_apuraveis": batidas_proximas(batidas, dia),
            "periodos": [
                p for p in periodos if p["dia_pago"] == dia
            ],
            "turnos_do_colab": [
                turno(t, marcos_ec(t.data_turno)[1])
                for t in historico if t.data_turno in dias_turnos
            ],
            "fatias": [],
        }

        for fatia in fatias.values():
            m = fatia["motor"]

            eventos = [
                e for e in fatia["eventos"]
                if dia in (e["dia"], e["dia_pago"], e["dia_juiz"])
            ]

            turnos = [
                t for t in fatia["turnos"]
                if t.data_turno in dias_turnos
            ]

            if dia not in fatia["dias"] and not eventos and not turnos:
                continue

            # Consultas diagnosticas nas instancias REAIS da fatia.
            # app/ponto/motor_calculo_v2.py:1544-1593,2543-2544
            emp_vigente = m._empresa_da_janela_do_dia(dia)
            mapa_decisoes = getattr(m, "_he_decisoes", None)
            md = getattr(m, "_marcos_do_dia_fn", None)

            marcos_motor = md(dia) if callable(md) else None

            for e in eventos:
                if e["funcao"] == "_janela_do_dia":
                    mk = (
                        md(e["dia"])
                        if callable(md) and e["dia"] is not None
                        else None
                    )
                    e["distancias_consulta_min"] = distancias(
                        e["entrada"], e["saida"], mk, e["dia_juiz"]
                    )

            ramo2 = [
                e["ramo2_b"] for e in eventos
                if e["funcao"] == "janela_he.saida_efetiva"
                and e["ramo2_b"] is not None
            ]

            dump["fatias"].append({
                "escala_pk": fatia["escala_pk"],
                "inicio": fatia["ini"],
                "fim": fatia["fim"],
                "dia_coberto": dia in fatia["dias"],
                "janela_lida_na_apuracao": (
                    fatia["janela_lida_na_apuracao"]
                ),
                "janela_vigente_no_dia": emp_vigente is not None,
                "janela_do_motor": cadastro_janela(
                    getattr(m, "_empresa_da_janela", None)
                ),
                "decisoes_lidas_na_apuracao": (
                    fatia["decisoes_lidas_na_apuracao"]
                ),
                "leitura_decisoes_ok": mapa_decisoes is not None,
                "estado_decisao_motor": (
                    mapa_decisoes.get(dia)
                    if mapa_decisoes is not None else None
                ),
                "marcos_motor_min": marcos_motor,
                # app/ponto/motor_calculo_v2.py:1017-1037,1076-1087
                "feriado_motor": m.eh_feriado(dia),
                "feriado_em_dobra": bool(m.feriado_em_dobra),
                "dobra_motor": m._feriado_dobra_no_dia(dia),
                "ramo2_b": any(ramo2) if ramo2 else None,
                "batidas_da_fatia": batidas_proximas(
                    fatia["batidas"], dia
                ),
                "turnos_juiz_motor": [
                    turno(
                        t,
                        md(t.data_turno) if callable(md) else None,
                    )
                    for t in turnos
                ],
                "eventos_motor": eventos,
            })

        yield dump


def cole

[truncado em 20000 de 21822 caracteres]

## 18/12 06:09 · sessao aa61f99609a0 · O317 · construtor · origem=Code

O317 b10 entregue em [app/r.md](/home/ronald/wt-codex-o317-060257/app/r.md).

A causa foi identificada. Os testes anteriores exercitavam a reapuração pelo consumidor de pedidos pendentes, que contorna a conferência dos insumos. [reconciliador.py:1635](/home/ronald/wt-codex-o317-060257/app/chamados/reconciliador.py:1635) [nao verificado]

Acrescentei dois testes pelo callback real da REGEN. [nao verificado]

- **x_1** — substituir a conferência de feriados por `return True`. [R10](/home/ronald/wt-codex-o317-060257/app/chamados/tests/test_o317_b1_lavra_unica.py:509)
- **x_2** — remover a conferência da janela. [R11](/home/ronald/wt-codex-o317-060257/app/chamados/tests/test_o317_b1_lavra_unica.py:531)

Compilação, `diff --check` e verificação isolada dos mutantes passaram. A execução Django e os REDs integrais permanecem [nao verificado], reservados ao Code. [Relato da verificação](/home/ronald/wt-codex-o317-060257/app/r.md:30)

Código de produção intacto. Sem commit. [nao verificado]

## 18/12 06:07 · sessao 0dcc5cfe2aca · - · - · origem=Ronald (tmux)

A sonda pode registrar o retorno efetivo das funções por `sys.settrace`, inclusive o RAMO2 (b) pela linha de retorno `app/ponto/janela_he.py:191`.

- Janela e vigência: `app/ponto/motor_calculo_v2.py:1543-1567`.
- Decisões efetivamente carregadas: `app/ponto/motor_calculo_v2.py:1569-1593`.
- Distâncias e julgamento L-084 por par e por dia: `app/ponto/motor_calculo_v2.py:1746-1813`.
- Saída efetiva e base da HE: `app/ponto/motor_calculo_v2.py:1927-1948`.
- Feriado, dobra e exceção de bloqueio sem previsto: `app/ponto/motor_calculo_v2.py:1017-1037,1643-1654`.
- Dono do pareador e dono publicado pelo cálculo: `app/ponto/motor_calculo_v2.py:970-997,2656-2691,2742-2745`.

Capturar cada instância do motor é necessário porque a autoridade usa várias fatias e devolve a última instância. `app/ponto/services/espelho.py:1212-1247`.

A execução contra a sombra permanece [nao verificado].

## 18/12 06:07 · sessao 1eee033a56f6 · - · - · origem=Ronald (tmux)

- `turnos_do_colab(colab, dia, dia + timedelta(days=1))` retorna os turnos julgados no histórico, inclusive seus donos e PKs. `app/ponto/turnos.py:1840-1855,3116-3219`.
- O pareamento efetivamente usado pelo motor pode ser capturado no retorno de `MotorBase._turnos_do_juiz` em cada fatia. `app/ponto/motor_calculo_v2.py:970-985,2599-2603`.
- `escala_vigente(colab, dia)` resolve o vínculo, permitindo chamar `esc.marcos_do_dia(dia)`. `app/escala/servico_jornada.py:15-60`, `app/escala/models.py:1237-1272`.
- O ramo 2(b) pode ser observado no retorno da linha 191 de `saida_efetiva` por tracing, preservando a lógica original. `app/ponto/janela_he.py:183-191`.
- A porta `--rodar` executa o script dentro do shell Django e do schema `juliani`, sem montar `/sombra_stamp` nem fornecer os argumentos usados por x3. `bin/sombra.sh:182-192,618-628`.

Ocorrências efetivas em produção e execução do script [nao verificado].

## 18/12 06:07 · sessao 2ccc7ab940ec · - · - · origem=Ronald (tmux)

- Use `janela_fechamento(mes, 2026, colab.empresa)` e `autoridade_do_periodo(colab, ini, fim, competencia=(2026, mes))`; a segunda função monta e apura todas as fatias reais. `app/ponto/janelas.py:66-69`; `app/ponto/services/espelho.py:1021-1244`.
- Instrumente durante a execução, pois `Autoridade.motor` contém somente o motor da última fatia. `app/ponto/services/espelho.py:1240-1244`.
- Para reproduzir exatamente a lavratura do x3, utilize `recalcular_fechamento_mes` com `colaborador_ids`, `somente_leitura=True` e a interceptação de persistência fornecida no anexo. `app/ponto/services/fechamento.py:627-651,720-727,1417-1515`.
- Examine todos os dias da competência 11 do col155, confrontando os minutos de HE lavrados em memória. A data específica permanece [nao verificado].
- `turnos_do_colab` consulta o histórico, alimenta e chama o pareador real, retornando `data_turno` e as batidas associadas. `app/ponto/turnos.py:1840-1938,3116-3202`.
- O runner solicitado executa o script dentro do Django já inicializado, via `exec(open(...).read())`. O script deve chamar sua função principal diretamente, sem exigir os argumentos do x3. `bin/sombra.sh:618-628`.

## 18/12 06:05 · sessao f0f801c5d2b8 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: 4.266,97 min de HE nova em dias identificados, mais 432 min agregados do col155; causa individual [nao verificado] | proximo: Ronald, se confirmada a HE automática, autoriza o `!` do motor para cumprir o aval ou retira esses casos do escopo? | onde: app/ponto/motor_calculo_v2.py:1927-1948, app/docs/CORTES.md:707

A cópia está no diretório do hash solicitado. A identidade Git da árvore permanece [nao verificado], pois a cópia veio sem `.git`.

## 1. Tabela de impacto

Minutos incrementais, conforme x_2 e x_3. A assinatura do excedente de jornada é compatível com os escritores de HE em `app/ponto/motor_calculo_v2.py:3158-3165,3708-3714`.

| Colab | Dia | Rubrica | Min | Causa | Arquivo:linha | Dono do dia muda? |
|---|---|---|---:|---|---|---|
| col879 | 16/10 | HE50 / HE100 | 120 + 627 | (1–5) [nao verificado] | motor_calculo_v2.py:1749,1813,1928-1938 | Possível 17→16 [nao verificado] |
| col924 | 21/09 | HE50 / HE100 | 120 + 665,90 | (1–5) [nao verificado] | motor_calculo_v2.py:1749,1813,1928-1938 | [nao verificado] |
| col934 | 16/10 | HE50 / HE100 | 120 + 537,61 | (1–5) [nao verificado] | motor_calculo_v2.py:1749,1813,1928-1938 | Possível absorção de batida de 17/10 [nao verificado] |
| col988 | 16/10 | HE100 | 136,14 | (1–5) [nao verificado] | motor_calculo_v2.py:1749,1928-1938 | [nao verificado] |
| col988 | 29/10 | HE50 / HE100 | 23,51 + 620,81 | (1–5) [nao verificado] | motor_calculo_v2.py:1749,1928-1938 | [nao verificado] |
| col129 | 02/11 | HE100 | 432 | (5) provável dobra de feriado [nao verificado] | motor_calculo_v2.py:1017-1037,1994-2016 | [nao verificado] |
| col129 | 08/11 | HE100 | 432 | (5) provável dobra de feriado [nao verificado] | motor_calculo_v2.py:1017-1037,1994-2016 | Novo par, hipótese [nao verificado] |
| col129 | 15/11 | HE100 | 432 | (5) provável dobra de feriado [nao verificado] | motor_calculo_v2.py:1017-1037,1994-2016 | Novo par, hipótese [nao verificado] |
| col155 | Comp. 11, dia [nao verificado] | HE100 | ≈432 | (5) provável dobra de feriado [nao verificado] | motor_calculo_v2.py:1017-1037,1994-2016 | [nao verificado] |

As referências abreviadas da tabela pertencem a `app/ponto/`. Os deltas estão em `x_2_deltas_he.json`, objetos 5–6, 10–11, 15–16, 28, 42, 46, 50 e 54–55, e em `x_3_resumo.txt:15`.

## 2. Como distinguir as cinco causas

| Causa | Condição que comprovaria a classificação | Código |
|---|---|---|
| 1. Janela desligada | Janela geral inativa, vigência ausente/posterior ao dia ou janela de saída desligada | `motor_calculo_v2.py:1562-1567,1928-1929` |
| 2. L-084 | **Ambas** as pontas distantes mais de 180 min dos marcos, no par ou no conjunto de turnos do dia | `motor_calculo_v2.py:1746-1758,1786-1813,2184-2202` |
| 3. RAMO2 (b) | Marco de saída anterior à virada e batida de saída na madrugada seguinte. A função devolve a saída crua | `app/ponto/janela_he.py:183-191` |
| 4. Decisão autorizada | Decisão vigente carregada para o colaborador e dia, com estado `autorizado` | `motor_calculo_v2.py:1585-1590,1837,1881-1882,1933-1934` |
| 5. Outra | Dobra de feriado, HE declarada na escala, ausência de marco ou folga | `motor_calculo_v2.py:1017-1037,1713-1733,1830-1837,1936-1938` |

Há uma diferença relevante dentro do RAMO2. No turno que cruza a meia-noite, o motor pode preservar o trabalhado integral e limitar a base da HE ao marco. No ramo de saída na madrugada de turno que não cruza, a função devolve a batida com `fora=0`, e a base recebe a saída integral. `app/ponto/motor_calculo_v2.py:1936-1948`; `app/ponto/janela_he.py:183-191`.

Os anexos não contêm os insumos necessários para escolher uma única dessas causas por dia [nao verificado].

## 3. Conferência dos pontos do laudo

**Col879 — 16/10, 1.767 min**

- O aumento é exatamente 1.287 min, equivalente a 21h27. O total passa a 29h27. `x_2_deltas_he.json:38-49`.
- A guarda de 26h limita cada fecho individual. O DiaPago acumula os minutos dos períodos. Assim, 1.767 min numa linha diária podem resultar de mais de um par. `app/ponto/turnos.py:383-387,1473-1484`; `app/ponto/services/dia_pago.py:202`.
- Se a entrada citada no laudo for efetivamente de 17/10 às 08h, com saída em 18/10 às 05h27, o juiz do turno atribuiria esse par a 17/10. Contudo, o motor possui também a herança do dia anterior para períodos separados por até seis horas. É necessário confrontar os dois donos. `app/ponto/turnos.py:285-309`; `app/ponto/motor_calculo_v2.py:2663-2691`.

**Conclusão:** composição dos 1.767 min e eventual violação da L-085 [nao verificado].

**Col934 — 17/10**

A linha desapareceu integralmente, com as nove rubricas anteriormente zeradas. A absorção de um órfão pelo fechamento do turno anterior é possível pelo O68b. A transferência de uma jornada efetiva permanece [nao verificado]. `x_2_deltas_he.json:206-313`; `app/ponto/turnos.py:1074-1084`.

**Col129 — 08/11**

O teste desta obra reproduz precisamente a dobra de 432 min, derivada de 492 − 60, com janela ativa e sem decisão vigente. A hipótese de feriado explica a assinatura observada. `app/ponto/tests/test_teto_vira_aviso.py:401-411,469,503-520`.

A existência de feriado aplicável em 08/11 depende do cadastro e do município do vínculo daquele dia [nao verificado]. `app/core/feriados.py:57-83,135-167`.

## 4. Consultas exatas pendentes

Executar sobre os mesmos dados congelados da sonda, nas duas versões.

**Janela, decisões, células e vínculos.** `app/colaboradores/models.py:40-119`; `app/ponto/models.py:1301-1398`; `app/escala/models.py:999-1028,1237-1272,1820-1840`.

```python
from datetime import date
from colaboradores.models import Empresa
from ponto.models import DecisaoHE
from escala.models import CelulaDia, EscalaColaborador

ids = [879, 924, 934, 988, 129, 155]
lo, hi = date(2026, 9, 21), date(2026, 11, 20)

Empresa.objects.filter(pk__in=[2, 3]).values(
    'pk', 'janela_he_ativa', 'janela_he_desde',
    'janela_he_saida_ativa', 'janela_he_piso_min',
    'janela_he_teto_min', 'janela_he_saida_teto_min'
)

DecisaoHE.objects.filter(
    colaborador_id__in=ids, data__range=(lo, hi)
).values(
    'colaborador_id', 'data', 'estado', 'origem',
    'minutos_na_decisao', 'revogada_em', 'decidida_em'
)

CelulaDia.objects.filter(
    colaborador_id__in=ids, data__range=(lo, hi)
).values(
    'colaborador_id', 'data', 'trabalha',
    'escala_geradora_id', 'dna', 'ata'
)

EscalaColaborador.objects.filter(
    colaborador_id__in=ids
).values(
    'pk', 'colaborador_id', 'data_inicio', 'data_fim',
    'tipo_escala_id', 'posto_id', 'trabalha_em_feriado'
)
```

**Pareamento e dono L-085.** Comparar as mesmas PKs das pontas e seus respectivos `data_turno`. Pontas diferentes ou turno anteriormente aberto agora fechado identificam pareamento novo. `app/ponto/turnos.py:312-324,1840-1855,2968-3000`.

```python
from ponto.turnos import batidas_apuraveis, turnos_do_colab

for cid in ids:
    print(cid, list(batidas_apuraveis(None).filter(
        colaborador_id=cid
    ).order_by('timestamp', 'pk').values(
        'pk', 'timestamp', 'tipo', 'is_intervalo', 'escala_id'
    )))

    print([
        (t.data_turno, getattr(t.entrada, 'pk', None),
         getattr(t.saida, 'pk', None), t.aberto)
        for t in turnos_do_colab(cid, lo, hi)
    ])
```

**Feriados e dia exato do col155.** Comparar `horas_extras_100_feriado` com `horas_extras_100`, multiplicando as diferenças por 60. `app/core/feriados.py:135-167`; `app/ponto/models.py:320-342`.

```python
from core.feriados import feriados_do_colab
from ponto.models import DiaPago

for cid in (129, 155):
    print(cid, feriados_do_colab(cid, lo, hi))

DiaPago.objects.filter(
    colaborador_id__in=[129, 155], ano=2026,
    mes=11, tipo='dia', versao='motor'
).order_by('colaborador_id', 'data').values(
    'colaborador_id', 'data',
    'horas_extras_50', 'horas_extras_100',
    'horas_extras_100_feriado', 'horas_trabalhadas'
)
```

A medição conclusiva deve reproduzir `autoridade_do_periodo` para cada competência, registrar o ramo efetivamente executado de `_janela_do_dia` e `_saida_efetiva` em cada fatia, e confrontar `resultado.dia_da_jornada` com o dono do pareador. `app/ponto/services/espelho.py:1021-1244`; `app/ponto/motor_calculo_v2.py:3011-3013`.

## 5. Minutos por causa

| Causa | Minutos comprovadamente atribuídos |
|---|---:|
| 1. Janela desligada | [nao verificado] |
| 2. L-084 | [nao verificado] |
| 3. RAMO2 (b) | [nao verificado] |
| 4. Decisão autorizada | [nao verificado] |
| 5. Outra | 1.728 prováveis de dobra [nao verificado] |

Balanço dos anexos `x_2_deltas_he.json` e `x_3_resumo.txt:7-15`.

- **Empresa 2:** +2.970,97 min de HE, incluindo o aumento de 16/10 do col988. Há redução adicional de 75,43 min em 17/10.
- **Empresa 3:** +1.728 min informados, incluindo os 432 min agregados do col155.
- **Total positivo informado:** aproximadamente 4.698,97 min.
- **Impacto líquido:** aproximadamente 4.623,54 min.

**PAREI: ! MOTOR-LE-O-TURNO.** A atribuição causal desses minutos permanece pendente. O aval exige que a jornada longa vire aviso para conferência e veda HE automática. `app/docs/CORTES.md:707`; `app/docs/LEIS.md:117`.

## 18/12 06:03 · sessao e7b9292a8c36 · - · - · origem=Ronald (tmux)

- **col129, 02/11, 08/11 e 15/11 — 432 min de HE100 por dia.** Hipótese (5), dobra de feriado [nao verificado]. A fixture reproduz exatamente 492 − 60 = 432 min sem decisão de HE, com as pontas pendentes (`app/ponto/tests/test_teto_vira_aviso.py:401-411,469,503-520`).
- **col155 — 432 min de HE100 na competência 11.** Hipótese (5), provavelmente 15/11 [nao verificado]. A fixture inclui essa data (`app/ponto/tests/test_teto_vira_aviso.py:21-25`), mas x_3 informa somente o agregado.
- **08/11** pode constar como feriado aplicável ao município do vínculo naquele dia [nao verificado]. O juiz consulta feriados nacionais, estaduais e municipais (`app/core/feriados.py:57-83,135-167`).
- O código comprova a possibilidade de pareamento novo preservando o dia original nos domingos (`app/ponto/tests/test_teto_vira_aviso.py:478-486`). As batidas reais permanecem [nao verificado].

Consulta exata para executar nas duas sombras, conforme `app/ponto/models.py:320-342`:

```python
DiaPago.objects.filter(
    colaborador_id__in=[129, 155], ano=2026, mes=11,
    tipo='dia', versao='motor'
).order_by('colaborador_id', 'data').values(
    'colaborador_id', 'data', 'horas_extras_50',
    'horas_extras_100', 'horas_extras_100_feriado',
    'horas_trabalhadas', 'horas_intra_indenizada'
)
```

Cadastro efetivamente aplicável, conforme `app/core/feriados.py:135-167`:

```python
from datetime import date
from core.feriados import feriados_do_colab

for cid in (129, 155):
    print(cid, feriados_do_colab(
        cid, date(2026, 10, 21), date(2026, 11, 20)
    ))
```

**Total provável da causa (5)** — 1.728 min. A atribuição definitiva depende das consultas [nao verificado].

## 18/12 06:03 · sessao c335d989653b · - · - · origem=Ronald (tmux)

- Janela da empresa e vigência consultadas em `app/colaboradores/models.py:40-119` e `app/ponto/motor_calculo_v2.py:1545-1567`. Configuração efetiva das empresas 2 e 3 [nao verificado].
- Decisão por colaborador e dia, incluindo estado, vigência e revogação, consultada em `app/ponto/models.py:1301-1398` e `app/ponto/motor_calculo_v2.py:1569-1592`. Autorizações efetivas [nao verificado].
- Consulta dos insumos e reprodução real da competência via `autoridade_do_periodo`, com rastreamento dos caminhos executados em cada fatia, encaminhada ao agente principal. `app/ponto/services/espelho.py:1021-1244`.
- Deltas positivos dos anexos somam 4.698,9673472 minutos de HE, incluindo os 432 minutos de col155 cujo dia [nao verificado]. A atribuição causal individual depende dos insumos da mesma sombra da sonda.

## 18/12 06:02 · sessao 10f9a28f4124 · - · - · origem=Ronald (tmux)

- A L-085 é aplicada por `_data_do_turno` e `_mk`. A atribuição à véspera depende de escala noturna, horário da entrada, saída dentro do envelope e ocupação da véspera. `app/ponto/turnos.py:285-324`, `:1273-1284`.
- Os três fechos limitam cada par a 26 horas. Os 1.767 minutos do col879 excedem esse limite em 207 minutos. A composição dos períodos permanece [nao verificado]. `app/ponto/turnos.py:383-387`, `:1080-1084`, `:1163-1168`, `:1425-1430`.
- Se o par citado no laudo realmente começa em 17/10 às 08:00 e acaba em 18/10 às 05:27, o juiz atribui o par a 17/10, pois a saída supera o envelope da véspera, de duração máxima inferior a 28 horas. A correspondência com as batidas da sombra permanece [nao verificado]. `app/ponto/turnos.py:85-89`, `:229-231`, `:285-309`.
- Col934 em 17/10 tem nove rubricas zeradas antes e ausentes depois no anexo x_2. A absorção de um órfão pelo fechamento de 16/10 é possível, mas essa causa permanece [nao verificado]. `app/ponto/turnos.py:1074-1084`.
- Para todos os dias com HE nova, a identificação de mudança de dono ou pareamento novo permanece [nao verificado]. As fixtures de col129/155 ilustram novos pares noturnos com dono no início, mas usam dados criados pelo teste. `app/ponto/tests/test_teto_vira_aviso.py:15-25`, `:393-453`, `:478-486`.

Consulta de comparação, a executar nas duas versões sobre a mesma sombra, conforme `app/ponto/turnos.py:1840-1855`, `:2968-3000`, `:3134-3141`, `:3195-3207`:

```python
from datetime import date
from ponto.turnos import turnos_do_colab, batidas_apuraveis

for cid in (129, 155, 879, 924, 934, 988):
    print(list(
        batidas_apuraveis(None).filter(colaborador_id=cid)
        .order_by("timestamp", "pk")
        .values("pk", "timestamp", "tipo", "is_intervalo",
                "criado_em", "escala_id")
    ))
    print(cid, [
        (t.data_turno, getattr(t.entrada, "pk", None),
         getattr(t.saida, "pk", None), t.aberto,
         [b.pk for b in t.batidas])
        for t in turnos_do_colab(cid, date(2026, 9, 19),
                                date(2026, 11, 17))
    ])
```

Mesmas PKs das duas pontas com outro `data_turno` identificam mudança de dono. Bordas diferentes ou fechamento de turno anteriormente aberto identificam pareamento novo. Para medir exatamente o DIFF financeiro, capturar também os pares retornados durante a mesma apuração mensal dos anexos. `app/ponto/turnos.py:312-324`, `:1502-1520`.

## 18/12 05:49 · sessao d5c7bbc25bfc · O122-ETAPA-2 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 10 | proximo: smoke de clique e pouso | onde: app/docs/BACKLOG.md:1913

## BLOQUEIO — 0

**O B novo está curado.** Recorte e `tipos_de_pessoas` passaram a consumir o mesmo conjunto `ids_encontrados`. `app/escala/views.py:224-235`

### 1. As três leituras

O teste novo protege os seguintes resultados: [nao verificado]

| Consulta | Contador e total JSON | Painel automático | Destaque |
|---|---:|---|---|
| `joao` | 1 | João | Sim |
| `joao O122-F` | 1 | João | Sim |
| `O122-F` | 2 | Fechado | Sim |

`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:356-386`

Lista e fragmento compartilham o contador e a construção do painel. O JSON consome o mesmo recorte. `app/escala/views.py:275-285,318-319,358-368`

**Ainda existem dois predicados de casamento de pessoa.** O `cfiltro` compara nome em maiúsculas ou CPF. O outro predicado compara termos com acentos removidos. Ambos alimentam `ids_encontrados`, eliminando a divergência entre os consumidores que causava o bloqueio. `app/core/filtro.py:200-205` · `app/escala/views.py:224-235`

### 2. Decisão sobre termos distribuídos

**Nenhuma contradição demonstrada com o aval ou com os testes existentes.** O aval exige destaque e painel quando a pessoa é encontrada. Os testes de busca por escala admitem painel fechado até o clique. `app/docs/PROMPTS.md:1524` · `app/escala/tests/test_o122_etapa2_clique.py:211-225`

Contraexemplo de fronteira, usando a filha `O122-F`, denominada `Plantão Lago`, com uma pessoa chamada Ivo Lago e outra chamada Bruna Souza:

- `q=lago O122-F` casa integralmente com a linha.
- Ambas as pessoas permanecem no recorte, com contador 2, destaque e painel automático fechado.

Resultado deduzido de `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:123,388-399` · `app/core/templatetags/hasner_filters.py:106-109` · `app/escala/views.py:223-235,280-285`.

Esse caso evidencia a semântica escolhida pelo construtor. Uma exigência de abertura automática também nessa sobreposição específica [nao verificado].

### 3. Regressões

| Item | Parecer | Evidência |
|---|---|---|
| Consultas | Tetos preservados: lista 7, fragmento 7, DP 8, JSON 5, JSON textual 6. | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:783-865` |
| Hora numérica | Porta exclusiva de início preservada. | `app/escala/views.py:169-171,206-208` |
| `so_em_uso` | Preservado, inclusive raiz com uso somente em filha. | `app/escala/views.py:258-262` |
| Contador de filhos | Continua contando todos os descendentes cadastrados. | `app/escala/views.py:258-261` |
| CPF | Casamento original preservado, compartilhado pelas três leituras. | `app/escala/views.py:224,275,360` · `app/core/filtro.py:200-205` |

A equivalência do recorte anterior também é demonstrável. Cada colaborador fornece uma única linha de população. Quando a escala casa sozinha, essa linha permanece. Nos demais casos, conserva-se a união dos casamentos anteriores. `app/escala/views.py:185-195,223-235` · `x_1_delta_c13.patch`

### 4. Mutante `m20_termos.patch`

**A propriedade de casamento por todos os termos permanece guardada.**

- Termos separados, ordem invertida e acentos têm cobertura. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:558-572`
- Termos ausentes têm cobertura pelo oráculo textual. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:643-677`
- O caso `joao O122-F` derruba, por dedução, tanto a remoção do casamento distribuído quanto a troca de `all` por `any`. `app/escala/views.py:218-235` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:365-386`

A propriedade exata do patch antigo e a morte de um substituto executado [nao verificado].

## FILA — 10

Saldo herdado, contando os nove itens anteriores e o encaminhamento adicional decidido no laço. Nenhum novo item demonstrado nesta volta. `x_3_verif_c12.md:1` · `x_2_decisao_laco_c12.md:38-40` · `app/escala/views.py:224-235`

## Evidência de execução

- Candidata informada: 85 testes verdes. RED: quatro falhas no teste novo. `x_9_red.txt:1-6` [nao verificado]
- Reexecução independente, smoke de clique, identidade criptográfica do hash e incidência em produção [nao verificado].

**Parecer: c13 liberada para o smoke exigido pelo aval.** `app/docs/BACKLOG.md:1913`

## 18/12 05:44 · sessao ca0e67e27ee7 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

bw7 entregue em [app/r.md](/home/ronald/wt-codex-selos-lentos-censo-300-053857/app/r.md).

- Cura com `--file`, preservando os logs RO (`bin/suite_impacto_host.sh:193-213,321-337`).
- RED acrescentado antes da cura (`bin/tests/test_suite_impacto_host_mundo.sh:406-410`).
- Mutante bw7 para o Code: substituir `--file` por `--ro-bind-data` na linha 197 da porta.

Sintaxe, `diff --check` e sondas sintéticas passaram (`app/r.md:22-24`).

Suite integral, RED e mutantes reais **[nao verificado]**, conforme os limites do construtor (`app/r.md:25`). Sem commit.

_4112 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
