# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 15:03** · publicado em **23/12/2026 15:04** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 15:03 · sessao ce86e361443a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e fechar o contrato de instrumento antes de construir | onde: .claude/skills/fila-e-dossie/SKILL.md:36

## 1. Conferência contra os cortes e leis

**O aval é compatível com a construção do registro redesenhado, dentro do escopo escolhido por Ronald.** `x_1_aval.txt:1`, `x_2_pergunta.txt:1`.

- **Moratória:** a autorização antiga era expressamente limitada: “excecao a moratoria de ferramenta so para esta fatia” (`app/docs/CORTES.md:821`). Sua extensão alcançava a fatia b por ser “a segunda parte do mesmo registro” (`app/docs/CORTES.md:1350`).
- **Encerramento confirmado:** “23/12 11:54 fatia a (registro unico de tentativas) ENCERRADA sem pouso [...] fatia b nao abre” (`app/docs/BACKLOG.md:3018`). Os três laudos somaram 22 bloqueios (`app/docs/RELATO.md:1596-1598`).
- **Autorização atual:** Ronald respondeu diretamente ao PAREI escolhendo a alternativa de redesenhar e incorporando seu teto, casos e pronto. Interpreto essa resposta como autorização específica posterior ao encerramento, suficiente para este redesenho. `x_1_aval.txt:1`, `x_2_pergunta.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:35-39`.
- A autorização atual altera o antigo pronto de registrar todos os jobs, medir suas causas e migrar um leitor. Altera também a necessidade da fatia b. `app/docs/CORTES.md:821`, `app/docs/CORTES.md:1351-1353`, `x_3_redesenho.md:226-244`.
- A extinção geral da moratória de ferramenta permanece [nao verificado]. Sua condição original consta em `app/docs/PROMPTS.md:3870`, item (2).

**O CONTRATO-DE-INSTRUMENTO continua obrigatório.** O trecho decisivo é:

> instrumento, hook, wrapper, cron ou regra de pista novos so depois de CONTRATO de 5 linhas no RELATO (quem chama, quem espera, falha/limite, medida, quem desliga), mandado UMA vez ao Codex.

`.claude/skills/fila-e-dossie/SKILL.md:36`.

O desenho fornece matéria para esse contrato em `x_3_redesenho.md:180-196,232-235,264`. A identidade do chamador durante a semana, a responsabilidade pela espera e quem desliga ainda precisam ser fechadas. O registro desse contrato no RELATO é [nao verificado].

O pronto de uma semana é compatível com a exigência de “PRIMEIRO EFEITO REAL medido em producao”. `.claude/skills/raias-e-pouso/SKILL.md:68-73`.

## 2. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **1. Já faz ou é produção?** | Em parte. O systemd supervisiona, mas perde a unidade verde e não fornece registro durável da tentativa. `CLAUDE.md:259-261`, `x_3_redesenho.md:62-74`. | [nao verificado]
| **2. Quanto afeta?** | Instrumento da esteira. Dos 60 bloqueios, 27 desaparecem pelo desenho, 17 ficam e 16 saem por escopo. Benefício futuro depende do orquestrador. Colabs, dias e minutos por competência [nao verificado]. `CLAUDE.md:262-268`, `x_3_redesenho.md:9-11`. |
| **3. Cabe em saída existente?** | A supervisão cabe no systemd existente. A persistência da identidade e do término permanece descoberta. `CLAUDE.md:269-271`, `x_3_redesenho.md:62-74`. |
| **4. Depende de juiz em obra?** | Não pelo escopo escrito. As portas permanecem intactas e a política dos juízes permanece onde está. `CLAUDE.md:272-275`, `x_3_redesenho.md:180,245`. |
| **5. Apetite?** | Sim. Duas voltas, 200 linhas de código e 250 de teste. `CLAUDE.md:276-281`, `x_3_redesenho.md:232`. | [nao verificado]

## 3. Pétrea, mão única e responsáveis

O arquivo novo em `bin/` fica fora da lista pétrea fechada, desde que seja realmente um arquivo independente. O trecho decisivo é:

```python
if p in FECHADA: return True
return p.startswith("bin/tests/") and any(_NOME_RE.search(t) for t in ler(p))
```

`bin/codex_pergunta.sh:348-350`.

Um selo novo que nomeie exclusivamente esse supervisor também fica fora da pétrea. O reconhecimento considera nomes dos arquivos e módulos da lista no texto do selo. `bin/codex_pergunta.sh:345-350`.

**A classificação esperada é mão dupla por caminho**, ressalvados os nomes definitivos dos arquivos e a leitura do diff. `bin/mao_unica.py:233-292`. O conteúdo definitivo é [nao verificado].

- **Construtor:** Codex, em cópia própria, incluindo código e teste. `CLAUDE.md:329-332`. [nao verificado]
- **Leitura final:** opus, pois há concorrência entre supervisor, unidade e gancho de fim. `CLAUDE.md:176-178`, `x_3_redesenho.md:186-189`.
- **Merge:** exige `APROVA-DIFF` mesmo para `bin/` comum. `.claude/skills/codex-e-agentes/SKILL.md:28-32`, `bin/disjuntor.py:2576,2600-2604`.

## 4. Casos, teto, encerramento e pronto

Os oito casos estão escritos literalmente na mesma linha.

| Nº | Caso vermelho | Fonte |
|---|---|---|
| 1 | `TERM` | `x_3_redesenho.md:233` |
| 2 | `systemctl stop` | `x_3_redesenho.md:233` |
| 3 | unidade que não existe | `x_3_redesenho.md:233` |
| 4 | ainda rodando | `x_3_redesenho.md:233` |
| 5 | pasta inexistente | `x_3_redesenho.md:233` |
| 6 | porta que devolve 75 | `x_3_redesenho.md:233` |
| 7 | quem espera morto por KILL | `x_3_redesenho.md:233` |
| 8 | tempo estourado com o principal já em 0 | `x_3_redesenho.md:233` |

**Teto** (`x_3_redesenho.md:232`)

> **2 voltas:** construir e uma correção. Até 200 linhas de código e 250 de teste (a cópia tem 868 e 1.196). [nao verificado]

**Encerramento** (`x_3_redesenho.md:234`)

> **Encerra sem nova pergunta** se um verificador achar qualquer verde falso, ou se passar do tamanho. [nao verificado]

**Pronto** (`x_3_redesenho.md:235`)

> **Pronto:** os casos verdes, e uma semana de uma porta só (sugiro a volta) em que cada "abriu" tem "fechou" ou sai como "sem fim".

As quatro cláusulas são compatíveis. A volta de correção cabe para defeitos que não constituam verde falso. O teto impede uma terceira volta. `x_3_redesenho.md:232-235`. [nao verificado]

### Fila de definições técnicas

- Os oito casos têm nomes, mas faltam os resultados esperados completos. Em particular, 75 é “sem vez”, fora da contagem dos vermelhos, e a morte do esperador permite que o trabalho termine posteriormente em verde legítimo. `x_3_redesenho.md:30,189-191,206,233`. [nao verificado]
- A lista dos casos positivos ainda precisa ser explicitada. `x_3_redesenho.md:235`.
- Faltam formato das linhas, tipos permitidos, nomes dos arquivos, campos obrigatórios e comportamento da escrita concorrente. `x_3_redesenho.md:180-189,204,209`.
- Falta definir o código devolvido ao chamador quando há sinal, parada, timeout ou ausência de fechamento comprovado. `x_3_redesenho.md:183,191-194`.
- Conteúdo recebido pelo `ExecStopPost`, morte de descendentes e timeout depois de o principal sair 0 permanecem [nao verificado]. `x_3_redesenho.md:194,251,290`.
- A garantia de ausência de argumento sensível no diário permanece [nao verificado]. `x_3_redesenho.md:140,181,208`.

## 5. Leitores existentes

**Nenhuma porta existente passa a ler o registro nesta etapa.** O desenho determina literalmente:

> O `r.rc` continua sendo o que a esteira lê. Até a etapa dos leitores, nenhuma porta pode ler o registro novo.

`x_3_redesenho.md:252`.

O orquestrador espera a semana do pronto. A migração dos leitores existentes acontece depois dele ou junto dele. `x_3_redesenho.md:242-244`.

**Limites da conferência:** as referências aos anexos contam a partir da primeira linha de seu conteúdo. A identidade Git da cópia e os resultados das provas em execução permanecem [nao verificado].

## 23/12 14:53 · sessao f5916f1f1289 · JUSTIFICATIVA-PAGA-O-PERIODO · leitura · origem=Code

RESUMO: achado | proximo: lista ao DP dos descontos e casos na V3-BATERIA | onde: app/ponto/services/dia_pago.py:408-421
SAIDA: lista ao DP | pessoas com desconto: 20 | minutos: 1886

## 1. Impacto financeiro da divergência

A contagem confere, considerando o arredondamento dos minutos de desconto por dia. As referências aos anexos abaixo numeram as linhas do conteúdo fornecido.

| Medida | Comp. 10 | Comp. 11 |
|---|---:|---:|
| Dias divergentes no x_2 | 141 | 30 |
| Dias divergentes visíveis no x_3 | 141 | 29 |
| Pessoas divergentes no x_2 | 83 | 25 |
| Dias divergentes com desconto | 24 | 3 |
| Pessoas com desconto | 17 | 3 |
| Desconto na sombra, minutos exatos | 1.758,29 | 128,71 |
| Desconto arredondado por dia | 1.757 | 129 |
| Desconto na lavratura, minutos exatos | 1.645,11 | 128,71 |
| Dias divergentes sem desconto, confirmados | 117 | 26 |

Fontes: `x_2_soma.txt:1-42`, `x_3_dias.txt:1-381`.

São **20 pessoas distintas, 27 dias e 1.887 minutos exatos** de desconto na sombra. A segunda linha deste relatório usa a medida da sessão, arredondada individualmente por dia. (`x_3_dias.txt:1-381`)

A diferença de novembro corresponde a um dia, uma pessoa e 660 minutos de abono faltante. O x_3 contém uma linha DSR de col1004, mas a identidade do dia omitido permanece [nao verificado]. (`x_2_soma.txt:25-36`, `x_3_dias.txt:110`)

### O que muda para a pessoa

| Efeito | Conclusão | Fonte |
|---|---|---|
| Rubrica 8069 | Soma atraso e saída antecipada. Há 26 dias divergentes com esses descontos. | `app/folha/export.py:453-475` |
| Rubrica 8792 | Uma falta decidida de 528 minutos, col507 em 02/10. A exportação expressa a falta em dias. | `app/folha/export.py:125-143,215-220` |
| DSR | Zero furo do motor nas datas justificadas. A proteção já funciona por esse caminho. | `app/ponto/motor_calculo_v2.py:3023-3050,3918-3924` |
| HE | O abono faltante não integra diretamente a rubrica de HE. O efeito individual sobre HE permanece [nao verificado]. | `app/folha/export.py:453-475,845-857` |
| Espelho, fechamento e prontidão | O abono faltante altera os totais apresentados e a cobertura do previsto. | `app/ponto/services/fechamento.py:1338-1342`, `app/folha/export.py:1250-1258` |

### Lista dos dias com desconto

Minutos apurados na sombra, por dia, com datas de 2026.

| Comp. | Pessoa | Dia e minutos | Rubrica | Fonte |
|---|---|---|---|---|
| 10 | col055 | 27/09 — 176,16 | 8069 | `x_3_dias.txt:304` |
| 10 | col224 | 11/10 — 14,60 | 8069 | `x_3_dias.txt:15` |
| 10 | col358 | 30/09 — 1,24 | 8069 | `x_3_dias.txt:241` |
| 10 | col373 | 16/10 — 113,49 | 8069 | `x_3_dias.txt:137` |
| 10 | col428 | 25/09 — 71,93 | 8069 | `x_3_dias.txt:34` |
| 10 | col451 | 01/10 — 15,03 | 8069 | `x_3_dias.txt:326` |
| 10 | col507 | 02/10 — 528 | 8792 | `x_3_dias.txt:331` |
| 10 | col564 | 23/09 — 162,89; 01/10 — 20,06; 10/10 — 18,15 | 8069 | `x_3_dias.txt:44,46,49` |
| 10 | col634 | 12/10 — 18,63 | 8069 | `x_3_dias.txt:264` |
| 10 | col736 | 26/09 — 56,49; 03/10 — 29,34; 10/10 — 18,45 | 8069 | `x_3_dias.txt:60-62` |
| 10 | col741 | 30/09 — 17,47 | 8069 | `x_3_dias.txt:155` |
| 10 | col826 | 10/10 — 22,84 | 8069 | `x_3_dias.txt:271` |
| 10 | col836 | 03/10 — 45,07; 10/10 — 34,80 | 8069 | `x_3_dias.txt:77-78` |
| 10 | col869 | 22/09 — 30,89 | 8069 | `x_3_dias.txt:177` |
| 10 | col922 | 01/10 — 10,53 | 8069 | `x_3_dias.txt:284` |
| 10 | col961 | 26/09 — 199,39; 29/09 — 89,08; 10/10 — 57,87 | 8069 | `x_3_dias.txt:201-204` |
| 10 | col967 | 09/10 — 5,89 | 8069 | `x_3_dias.txt:378` |
| 11 | col334 | 24/10 — 15,18 | 8069 | `x_3_dias.txt:238` |
| 11 | col788 | 27/10 — 26,54 | 8069 | `x_3_dias.txt:69` |
| 11 | col996 | 25/10 — 86,99 | 8069 | `x_3_dias.txt:108` |

Duas diferenças entre sombra e lavratura explicam os 113,18 minutos adicionais de outubro.

- col564, 23/09. Sombra 162,89, lavrado 109,71. (`x_3_dias.txt:44`)
- col373, 16/10. Sombra 113,49, lavrado 53,49. (`x_3_dias.txt:137`)

### Abono faltante sem desconto

- **Comp. 10:** 117 dias, com 36.421 minutos de abono faltante.
- **Comp. 11:** 26 dias visíveis, com 10.711 minutos de abono faltante. Pelo agregado, são 27 dias e 11.371 minutos.

Esses dias apresentam falta, atraso e saída antecipada zerados. O efeito comprovado está nos totais de abono, espelho e prontidão. (`x_2_soma.txt:1-42`, `x_3_dias.txt:1-381`, `app/folha/export.py:1250-1258`)

**Importante:** a coexistência de desconto e abono faltante ainda não demonstra quanto do desconto seria eliminado pela cura. As rubricas possuem cálculos próprios. (`app/folha/export.py:125-143,453-475`)

## 2. A regra vigente

O corte JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO de 14/11 determina literalmente:

> a justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto, nunca mais que isso e nunca negativo; todo trabalho do dia entra na soma, inclusive turno curto anterior; o que passar do previsto NAO e pago pela justificativa, vai para a lista do admin como hora alem do turno (porta da HE). Nenhum dia vira falta nem perde DSR por causa desta regra. Esqueci_saida aprovada sem saida informada segue a mesma conta. O motor e o periodos_justificados leem o MESMO juiz: um numero so.

`app/docs/CORTES.md:693`

O aval posterior confirma:

> JUSTIFICATIVA paga max(0, previsto - trabalhado) e nada alem, excedente sem porta nova

`app/docs/PROMPTS.md:2312`

O aval COBERTURA-ABONO-DO-PERIODO já havia determinado:

> NAO pousa enquanto nao houver quem pague o periodo

E exige DIFF de frota publicado antes da pergunta do motor. (`app/docs/CORTES.md:608`, `app/docs/LEIS.md:371,442`)

### Compatibilidade com as demais regras

| Regra | Conclusão |
|---|---|
| L-032 | Compatível. O intervalo cadastrado sai da jornada. A conta do abono usa o previsto e o realizado apurados respeitando essa regra. (`app/docs/LEIS.md:82`, `app/docs/CORTES.md:811`) |
| Célula soberana | Compatível. O previsto e o realizado devem vir da autoridade do dia, preservando o DNA congelado e o número único. (`app/docs/LEIS.md:60,71`) |
| Informar a hora | Compatível. O formulário pede literalmente “Informe o horário mais próximo do real”. Quando informada e vinculada à entrada, a saída pode ser materializada. Para a justificativa já aprovada sem hora informada, vale expressamente o corte de 14/11. (`app/templates/ponto/justificativa_form.html:60-63`, `app/ponto/services/justificativa.py:385-455`, `app/docs/CORTES.md:693`) |

A classe específica de `esqueci_saida` sem batida casada ao marco pertence à lista de cadastro do admin. A identificação dessa classe em cada dia da sonda permanece [nao verificado]. (`app/docs/CORTES.md:614`)

## 3. ENTRADA-DE-OBRA

| Pergunta | Veredito |
|---|---|
| **(1) Já faz ou é cadastro?** | **ESTRUTURA.** A justificativa conserva o tipo `trabalho`, enquanto o mapa financeiro exige `ausencia` para abonar. Cadastro e decisões particulares precisam de tratamento próprio. (`app/escala/utils.py:1386-1391`, `app/ponto/services/dia_pago.py:408-421`) |
| **(2) Quanto afeta?** | 17 pessoas em outubro, três em novembro, pelos descontos medidos na função real. A devolução efetivamente devida permanece [nao verificado]. (`x_3_dias.txt:1-381`, `CLAUDE.md:263-269`) |
| **(3) Cabe em saída existente?** | **Sim.** Lista ao DP para conferência financeira, porta do admin para fatos e decisões de cadastro, V3-BATERIA para a regra estrutural. (`CLAUDE.md:270-272`, `app/docs/LEIS.md:124,138`, `app/docs/BACKLOG.md:1779`) |
| **(4) Depende de juiz em obra?** | Uma construção que consuma a entrada ainda em unificação da DIA-DA-BATIDA-JUIZ-UNICO deve entrar como fatia da dona. O cruzamento preciso permanece [nao verificado]. (`CLAUDE.md:273-276`, `app/docs/BACKLOG.md:1943`) |
| **(5) Teto** | Uma entrega de lista ao DP e três casos pela regra na V3-BATERIA, como saída proposta. A abertura de construtor exigiria teto escrito próprio. (`CLAUDE.md:277-283`) |

### Outubro já pago fora do sistema

O corte confirma o pagamento externo da competência 10 das empresas 2, 3 e 4. O estado `ABERTA` da sonda verifica a existência de TXT vigente no sistema. (`app/docs/CORTES.md:709`, `app/folha/export.py:670-708`)

Isso mantém os 17 colaboradores medidos no item (2), acima do limiar de dez, e encaminha a conferência do pagamento efetivo ao DP. O holerite, o valor efetivamente descontado e eventual restituição permanecem [nao verificado]. (`CLAUDE.md:252-269`, `app/docs/LEIS.md:160`)

## 4. Decisão pela lei viva

**Lista ao DP, acompanhada dos casos da V3-BATERIA.**

O item (3) da ENTRADA-DE-OBRA admite saída existente mesmo acima de dez pessoas. Novembro já está abaixo desse limiar. (`CLAUDE.md:263-283`)

A cura integral na V2 exige `!` do Ronald.

- A tentativa anterior pela porta de ausência parcial, com motor intocado, está registrada em `app/docs/CORTES.md:614`.
- O corte JUSTIFICATIVA-B-NAO-FECHA passou a exigir que o motor leia a mesma fonte do período pago. (`app/docs/CORTES.md:631`)
- O motor recebe datas justificadas e calcula abono binário. O mapa financeiro pode ser corrigido em `por_dia_da_grade`, mas a autoridade do motor continuaria divergente. (`app/ponto/motor_calculo_v2.py:3028-3050`, `app/ponto/services/dia_pago.py:386-421`)
- O aval anterior do motor está gasto. Uma nova intervenção exige DIFF publicado e novo `!`. (`app/docs/BACKLOG.md:2570,3508`)

Portanto, a saída atual cabe na lista e na bateria. O DIFF necessário para autorizar uma cura integral na V2 permanece [nao verificado].

## 5. CASOS-DE-ORIGEM

Escolho três casos que cobrem o caso histórico, o desconto de pontualidade e a falta decidida, conforme a exigência de resposta pela regra em `CLAUDE.md:39-49`.

| Caso | Conta pela regra de 14/11 | Efeito observado |
|---|---|---|
| **col789, 11/10, comp. 10** | 440 − 0 = **440 min de abono** | Abono atual zero, desconto zero. É o RT-04 da própria obra. (`x_3_dias.txt:158`, `app/docs/BACKLOG.md:2570`) |
| **col428, 25/09, comp. 10** | 660 − 589 = **71 min de abono** | Abono atual zero, atraso de 71,93 minutos, zero marcos dispensados. (`x_3_dias.txt:34`) |
| **col507, 02/10, comp. 10** | 528 − 0 = **528 min de abono** | Abono atual zero, falta decidida de 528 minutos. Exige conferência do veredito pelo DP. (`x_3_dias.txt:331`, `app/folha/export.py:125-143`) |

A resposta dos três casos decorre de `app/docs/CORTES.md:693`. No terceiro, o cancelamento da falta decidida depende da resolução das decisões coexistentes. (`app/escala/utils.py:1335-1345`)

## Pendências de verificação

- Identidade do trigésimo dia divergente de novembro [nao verificado].
- Universo de dezembro, marcado `universo_nao_sei=4` em `x_2_soma.txt:63`.
- Pagamento efetivo, HE individual e delta financeiro após a cura [nao verificado].
- Confirmação independente do hash Git, pois a cópia não contém metadados Git [nao verificado].

Leitura concluída. Nenhum arquivo criado, editado ou apagado.

## 23/12 14:51 · sessao d5669ff94348 · - · - · origem=Ronald (tmux)

- **Comp. 10:** x3 confirma 141 dias/83 pessoas. Desconto em 24 dias/17 pessoas, total exato 1.758,29 minutos na sombra. O total informado de 1.757 resulta do arredondamento individual por dia. No lavrado, 1.645,11 minutos. O restante, 117 dias e 36.421 minutos de abono faltante, apresenta zero desconto. Dados x2/x3.
- **Comp. 11:** x3 contém 29 dias/24 pessoas, contra 30 dias/25 pessoas no x2. Falta uma linha de 660 minutos de abono. Os 3 dias com desconto somam 128,71 minutos, aproximadamente 129. A identidade do dia omitido está [nao verificado].
- **Rubricas:** 8069 soma atraso e saída antecipada. 8792 conta faltas decididas em dias, pela Ausencia aprovada. Abono não integra diretamente esses eventos ou HE. `app/folha/export.py:125-143,165-181,215-220,400-416,453-475,845-857`.
- **DSR:** nenhum furo justificado medido. A justificativa aprovada já exclui a falta injustificada do motor e preserva DSR por esse caminho. `app/ponto/motor_calculo_v2.py:3023-3050,3057-3083,3910-3947`.
- **Efeito da cura:** mudar somente o mapa de abono altera DiaPago, fechamento e prontidão, mas não reverte os descontos nas rubricas. `app/ponto/services/dia_pago.py:278-310,386-421`, `app/ponto/services/fechamento.py:1279-1288,1338-1342`, `app/folha/export.py:1250-1258`.
- **Atenção:** `grade['justificado']` depende de uma lâmpada dispensada. Há casos aprovados no x3 com zero lâmpadas dispensadas. A fonte precisa representar explicitamente a justificativa aprovada para aplicar a lei a todos os casos. `app/escala/services/leitor_celula.py:134-145,575-578`, `app/ponto/services/fechamento.py:913-918`.
- **Casos de origem:** col788 26/09, 420−59=361, sem desconto, caso expressamente exigido no corte (`app/docs/CORTES.md:693`). Col507 02/10, 528−0=528, falta decidida de 528 minutos com rubrica 8792 de um dia (`app/escala/utils.py:1335-1345`, `app/folha/export.py:215-220`). Col428 25/09, 660−589=71, atraso de 71,93 minutos em 8069 e zero marco dispensado (x3).
- **Comp. 10 paga externamente:** o corte confirma esse pagamento nas empresas 2, 3 e 4 (`app/docs/CORTES.md:709`). O estado ABERTA da sonda responde somente à ausência de TXT vigente (`app/folha/export.py:670-708`). Dinheiro efetivamente descontado no holerite permanece [nao verificado].

## 23/12 14:51 · sessao ce38a1eee7a8 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI CLAUDE.md:250-283: lista ao DP e casos na V3-BATERIA | contestável.**

1. **Já faz ou cadastro?** Há defeito estrutural comprovado. O mapa financeiro abona somente `ausencia` com efeito correspondente, enquanto a justificativa conserva `trabalho`. (`app/ponto/services/dia_pago.py:386-421`, `app/escala/utils.py:1386-1391`)

2. **Impacto.** Comp. 10 tem 24 dias de 17 pessoas com 1.758,29 minutos brutos, ou 1.757 arredondando cada dia. A lavratura soma 1.645,11 minutos devido às diferenças de saída antecipada de col564 e col373. Comp. 11 tem 3 pessoas e 128,71 minutos, arredondados para 129. São 20 pessoas distintas. Pagamento externo incorreto e abatimento que uma cura efetivamente produziria: [nao verificado]. Comp. 10 foi paga fora do sistema para as empresas 2–4, embora a sonda marque ABERTA. Isso conserva os 17 afetados pela função real e direciona a conferência financeira ao DP. (`app/docs/CORTES.md:709`, `CLAUDE.md:263-272`)

3. **Saída existente.** Lista simples ao DP para os descontos. A Pauta pago × devido de exportada não alcança ABERTA (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:113-118`). Col507, 02/10, tem 528 minutos de falta decidida, cuja autoridade é independente da justificativa (`app/folha/export.py:125-143`, `app/escala/utils.py:1335-1344`). Casos estruturais entram na bateria prevista por L-110 (`app/docs/LEIS.md:138`, `app/docs/BACKLOG.md:1779`).

4. **Dependências.** A DIA-DA-BATIDA ainda unifica a entrada do dia da jornada (`app/docs/BACKLOG.md:1943`, `app/ponto/motor_calculo_v2.py:3005-3009`). Se houver construção consumindo essa entrada, será fatia da dona conforme `CLAUDE.md:273-276`. O cruzamento específico é [nao verificado]. A K1 de ORDEM-CADASTRO-CELULA hoje alcança cobrança e marco (`app/docs/LEIS.md:647`). A lista pode seguir.

5. **Teto e motor.** A tentativa pela porta parcial sem tocar o motor foi expressamente autorizada em `app/docs/CORTES.md:614`. O aval posterior JUSTIFICATIVA-B-NAO-FECHA exigiu leitura da mesma fonte pelo motor (`app/docs/CORTES.md:631`). O corte de 14/11 exige motor e `periodos_justificados` consumindo um número só (`app/docs/CORTES.md:693`). Como o motor trabalha com conjunto de datas e abono binário (`app/ponto/motor_calculo_v2.py:3028-3050`), corrigir exclusivamente o mapa financeiro deixa a regra incompleta. O aval anterior foi gasto (`app/docs/BACKLOG.md:3508`). Uma cura integral na V2 precisa de novo `!` e DIFF prévio de frota (`CLAUDE.md:123,193-196`, `app/docs/BACKLOG.md:2570`). A saída atual cabe em uma entrega de lista e casos, sem abrir construção independente.

## 23/12 14:50 · sessao 0d92b166aabf · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: conferir mensagem do commit e executar os selos de host | onde: bin/tests/test_inventario_gerador.sh:6

## 1. Bloqueios anteriores

**Ambos resolvidos na árvore candidata.**

- **INVENTARIO:** `ler_casos` seleciona quatro módulos explícitos e arquivos `test_inventario_*.py`. O arquivo novo fica fora dos dois conjuntos. A leitura usa AST, sem seguir imports. Portanto, os testes S4 sem etiqueta ficaram fora do gerador. (`app/folha/tests/_inventario_bateria.py:8-12`, `bin/gerar_inventario.py:208-256`)
- **col211:** a busca nos arquivos Python de `app/` encontrou zero ocorrências de `col211` e da matrícula 992911. O arquivo anteriormente reprovado termina no teste da pausa interior, anterior ao acréscimo rejeitado. (`app/ponto/tests/test_bateria_lavratura.py:1549-1597`)

O registro do col211 permanece no BACKLOG com os 660 minutos pela regra, 599 recalculados e 660 gravados, conforme a decisão de retirada. (`app/docs/BACKLOG.md:1378`, `app/docs/BACKLOG.md:1779`)

## 2. S4

A classe coincide linha a linha com o x_1 fornecido, considerando o CPF raspado. Foram preservados cadastro, vínculos, batidas, fechamento, asserções, decorador e gêmeo. A igualdade literal do CPF e com a versão intermediária do x_2 está [nao verificado]. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:14-62`)

Todos os imports são utilizados:

- `unittest`, `freeze_time`, `AGORA` nos decoradores.
- `time`, `Colaborador`, `Posto`, `TipoEscala` no cadastro.
- `DiaPago`, `ANO` na consulta.
- `dia`, `NOTURNO`, `UM_DIA`, `_Inventario` na montagem e herança.

(`app/ponto/tests/test_v3_fator_noturno_vinculo.py:3-62`)

**Sem duplicação de testes pela importação.** `_Inventario` contém apenas auxiliares. A classe concreta `InventarioEscalaTest`, que possui os testes anteriores, fica no módulo original. O runner delega a descoberta ao `DiscoverRunner`. (`app/ponto/tests/test_inventario_escala.py:47-189`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:11`, `app/core/runner_quarentena.py:72-76`)

## 3. Selos

| Selo | Resultado pela leitura |
|---|---|
| Relógio | Cumpre. `freeze_time(AGORA)` satisfaz o predicado do varredor. `AGORA` é fixo. (`app/core/tests/test_selo_teste_sem_relogio.py:29-59`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:14`, `app/ponto/tests/test_inventario_escala.py:25`) |
| Nome | Fixture denominada `V3 FIXTURE FATOR NOTURNO`. O selo consulta arquivos rastreados do repositório público contra nomes do banco. Resultado efetivo [nao verificado]. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:23`, `bin/tests/test_publicacao_sem_nome.sh:37-81`) |
| Cadastro | As escritas da fixture ficam excluídas pelo censo de produção. A criação de `TipoEscala` passa pela validação do modelo. (`app/colaboradores/tests/test_chokepoint_cadastro_gate.py:46-48`, `app/core/censo_escritas.py:74-90`, `app/escala/models.py:934`) |
| Inventário pessoal | O selo examina campos de modelos Django. A classe nova apenas utiliza modelos existentes. (`bin/inventario_pessoal_dos_modelos.py:65-80`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:8-10`) |
| Proporção | O caminho novo satisfaz o critério B de arquivo de teste e fica fora da exceção nominal. (`bin/selo_proporcao.py:110-128`, `app/docs/CORTES.md:647`) |

Execução efetiva dos selos e classificação do diff pelo Git [nao verificado].

## 4. S1 e sábado

**S1 preservado.** Coincide com o x_1 raspado, inclusive gabarito de 420 minutos de relógio e 480 legais, pela L-035. (`app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182-241`, `app/docs/LEIS.md:85`)

**Sábado preservado.** Coincide com o x_1 raspado, inclusive as tuplas do pino e do gêmeo. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260-310`)

A frase do docstring permanece mais abrangente que a prova. O RED está na leitura histórica auxiliar. Os 240 minutos previstos entram como argumento e o realizado é conferido pela asserção. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:296-310`)

## 5. Mensagem do commit [nao verificado]

[nao verificado]. A cópia não contém metadados Git e os anexos não fornecem a mensagem candidata.

A linha LEI-AKITA deve refletir os três casos conservados e reconhecer o gerador do INVENTARIO, chamado pelo RELATO, cuja seleção foi respeitada pela mudança do S4. (`CLAUDE.md:62-64`, `bin/relato.sh:175`, `bin/gerar_inventario.py:232-235`)

## Fila

1. S4 ainda carece do espelho 6x1 → 12x36. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:30-35`)
2. Alcance do RED e precisão do docstring do sábado. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:296-310`)
3. Contrato histórico concorrente do override fixo vazio, que exige 60 minutos. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:204-205`)
4. Explicitar nos registros do BACKLOG que o col211 está pendente de reconstrução. (`app/docs/BACKLOG.md:932`, `app/docs/BACKLOG.md:1378`, `app/docs/BACKLOG.md:1779`)

Titularidade dos CPF de fixture, recorte, suite inteira e resultados dos selos de host [nao verificado]. [nao verificado]

Pelo PRINCIPIO, nenhum dos quatro achados de fila sustenta bloqueio nesta árvore. Os portões de execução continuam pendentes de comprovação. (`CLAUDE.md:165-178`)

## 23/12 14:50 · sessao 81e7a7105df6 · - · - · origem=Ronald (tmux)

- CORTES.md:693 determina literalmente “a justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto, nunca mais que isso e nunca negativo”. Inclui `esqueci_saida` aprovada sem saída informada, todo trabalho realizado e encaminhamento do excedente à porta de HE. PROMPTS.md:2312 confirma `max(0, previsto - trabalhado)`.
- CORTES.md:608 exige DIFF de frota publicado antes da pergunta do motor, preservando ausência de novas faltas e perdas de DSR. [nao verificado]
- A L-032 determina a composição da jornada descontada da pausa prevista, observada a exceção do turno interrompido em até quatro horas. LEIS.md:82, CORTES.md:811.
- A célula fornece o previsto e o realizado soberanos. Seus leitores devem compartilhar a mesma autoridade. LEIS.md:60,71.
- O formulário pede “Informe o horário mais próximo do real”. A API declara `requer_saida=True`, e a aprovação com entrada vinculada materializa a saída pela porta de batida. A aprovação sem saída também é possível e está expressamente contemplada pela regra de 14/11. app/templates/ponto/justificativa_form.html:60-63, app/api/views.py:1979, app/ponto/services/justificativa.py:385-455, app/docs/CORTES.md:693.
- LEIS.md:371,442 indexa os dois cortes sob a seção de atos dispensados do selo (LEIS.md:212). O conteúdo vinculante da fórmula consta de CORTES.md:693 e PROMPTS.md:2312.
- A classificação individual como cadastro por falta de casamento de batida ao marco permanece [nao verificado]. CORTES.md:614.

## 23/12 14:44 · sessao 341d1adc3277 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: reduzir a S1, sabado e S4, mover S4 e devolver col211 ao BACKLOG | onde: app/ponto/tests/test_bateria_lavratura.py:1619
MESMA CLASSE: sim | SAIDA: b

## 1. Mesma classe de reprovação

**Sim.** O col211 repete a classe do BLOQUEIA 4 do col879, uma prova que permite o verde enquanto o defeito permanece. [nao verificado]

- **x_1, BLOQUEIA 2:** “A exigencia de adjacencia nunca e exercitada.” (`app/escala/utils.py:480`)
- **x_2, BLOQUEIA 4:** “O controle descarta justamente as quatro rubricas de HE”. (`app/ponto/tests/test_o280_bateria_da_lei.py:6393`, linha da versão anterior citada no anexo.)

O x_2 já apontava, na FILA 1, a insuficiência da geometria do col211. O x_3 manteve a ressalva, mas liberou o caso. O bloqueio do gerador do INVENTARIO é uma regressão adicional. (`app/ponto/tests/test_bateria_lavratura.py:1614`, `bin/gerar_inventario.py:232-256`)

## 2. Teto

O registro das 11:56 estabelece **uma volta de construtor só de teste**. Foram consumidas três: [nao verificado]

| Volta | Registro |
|---|---|
| construtor_v1 | 12:51 |
| construtor_v2 | 13:18 |
| construtor_v3 | 13:40 |

(`x_5_registro.md:7-13`)

A inscrição formal do teto no contrato está [nao verificado]. A linha da obra no BACKLOG também não especifica quantidade de voltas. (`app/docs/BACKLOG.md:1779`)

**Não cabe uma quarta volta de construtor.** O registro operacional já foi excedido, e o item (5) da ENTRADA-DE-OBRA determina redução ou encerramento quando o teto se esgota. (`CLAUDE.md:277-283`)

## 3. Decisão pela lei viva

### ENTRADA-DE-OBRA (2) — quanto afeta

A sonda fornecida apresenta:

| Competência | Pessoas/dias examinados | Dias divergentes | Diferença |
|---|---:|---:|---:|
| 08/2026 | 13/14 | 0 | 0 min |
| 09/2026 | 3/4 | 1 | −61 min |
| 10/2026 | 3/4 | 0 | 0 min |
| 11/2026 | 3/3 | 0 | 0 min |
| 12/2026 | 0/0 | 0 | 0 min |
| 01/2027 | 0/0 | 0 | 0 min |

(`x_6_col211_sonda.txt:28-33`)

Na competência 09, o col211 tem 660 minutos pela regra, 599 no recálculo e 660 gravados. Na competência 08, há 13 dias exportados sem comparação com valor diário gravado. (`x_6_col211_sonda.txt:6`, `:28-29`)

A medida sustenta o encerramento pela saída existente, lista ao DP e caso pendente na bateria, conforme o limite de dez pessoas. (`CLAUDE.md:250-253`, `:263-272`, `app/docs/BACKLOG.md:1378`)

### CASO-DE-ORIGEM

**CASO-DE-ORIGEM: col211, 03/09/2026, comp 09 → 660 minutos pela regra.** (`app/docs/BACKLOG.md:1378`)

A sonda registra a marca das 20:00:20 e o par interior 21:01:59–21:02:07. A fixture omite a primeira marca e coloca duas saídas consecutivas, separadas por dois minutos. A deduplicação elimina a segunda saída antes do alinhamento. (`x_6_col211_sonda.txt:6`, `app/ponto/tests/test_bateria_lavratura.py:1614-1615`, `app/escala/utils.py:1478-1486`, `:1554`)

O defeito de adjacência permanece. Consequentemente, o teste verde não satisfaz o portão do caso de origem. O mutante MA demonstrou sensibilidade à deduplicação, conforme x_1 e x_2. (`app/escala/utils.py:480`, `CLAUDE.md:39-49`)

### Saída escolhida

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (2), (3) e (5): opção (b) | contestavel.**

- Preservar S1 e seu gêmeo, com 420 minutos de relógio e 480 legais como gabarito. (`app/docs/LEIS.md:85`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:230-241`)
- Preservar sábado e seu gêmeo, com a ressalva de alcance indicada abaixo. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:296-310`)
- Preservar S4 e seu gêmeo mediante mudança de arquivo. (`app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:530-542`)
- Retirar o col211 deste diff e devolvê-lo ao BACKLOG com seu gabarito e a medida original. (`CLAUDE.md:39-49`, `app/docs/BACKLOG.md:1378`)

O PRINCIPIO exige resolver a regressão criada pela volta. MENOS-E-MAIS e a ENTRADA-DE-OBRA autorizam aproveitar os casos válidos e reduzir o restante à saída existente. (`CLAUDE.md:162-184`, `:271-281`)

**É retirada e mudança de lugar**, sem nova volta de produto. A opção (c) exigiria reconstruir a fixture do col211, demonstrar seu RED e repetir a construção. (`CLAUDE.md:231-234`, `:277-281`)

## 4. Destino do S4 e selos de host

Mover integralmente `FatorNoturnoNaTrocaDeVinculoTest` para:

`app/ponto/tests/test_v3_fator_noturno_vinculo.py`

A regra do gerador seleciona os módulos explícitos e os arquivos `test_inventario_*.py`. O novo nome fica fora dessa seleção. (`bin/gerar_inventario.py:232-256`, `app/folha/tests/_inventario_bateria.py:8-12`)

Imports necessários, conforme as dependências da classe atual. (`app/ponto/tests/test_inventario_escala.py:3-35`, `:494-542`)

```python
import unittest
from datetime import time

from freezegun import freeze_time

from colaboradores.models import Colaborador, Posto
from escala.models import TipoEscala
from ponto.models import DiaPago
from ponto.tests.test_inventario_escala import (
    AGORA, ANO, NOTURNO, UM_DIA, _Inventario, dia,
)
```

**Selos exigidos:**

- `bin/tests/test_inventario_gerador.sh`, especificamente a geração sobre a árvore candidata. (`bin/tests/test_inventario_gerador.sh:6-9`, `bin/tests/test_grade_fonte_em_dados.py:1096-1111`)
- A bateria inteira `bin/tests/test_*.sh` no pre-opus e no pouso. A dispensa por impacto vale para a volta intermediária. (`.claude/skills/suite-e-pistas/SKILL.md:21-24`, `bin/volta_intermediaria.sh:75-80`, `bin/suite_impacto_host.sh:16-23`)

O leitor real do INVENTARIO é chamado também pelo RELATO. Portanto, o censo da mensagem de pouso precisa reconhecer esse leitor. (`bin/relato.sh:175`, `:209`)

## 5. Destino dos registros anteriores

Manter os registros históricos e corrigir seus ponteiros:

- **PAR-NAO-ADJACENTE:** manter o encerramento sem pouso, a lista ao DP e apontar para o col211 **pendente de reconstrução** na V3-BATERIA-DE-CASOS-PELA-REGRA. (`app/docs/BACKLOG.md:1378`, `app/docs/RELATO.md:1529`)
- **ATA-DEFASADA-COMP09:** preservar a história da medição e apontar para a mesma pendência, com o registro dos 660 gravados e 599 recalculados. (`app/docs/BACKLOG.md:932`, `x_6_col211_sonda.txt:6`)
- **V3-BATERIA-DE-CASOS-PELA-REGRA:** acrescentar col211 à lista de casos a refazer, junto de S2, col1023 e col879. (`x_5_registro.md:15`)

O encerramento atualizado da ATA-DEFASADA-COMP09 na cópia está [nao verificado].

## 6. Outros verdes indevidos

Nenhum outro falso verde integral foi demonstrado entre os testes acrescentados. Há três ressalvas: [nao verificado]

| Caso | Alcance demonstrado |
|---|---|
| S1 | Pino e gêmeo exercitam a mesma porta e as rubricas noturnas. (`test_v3_dobra_split_noturno_porta.py:212-241`) |
| S4 | Exercita a troca 12x36 → 6x1. O caso de origem do col174 na direção inversa continua pendente. (`test_inventario_escala.py:496-542`, `app/docs/BACKLOG.md:1779`) |
| Sábado | O RED está na leitura histórica auxiliar. O DNA e o realizado já respondem corretamente. Uma cura no consumidor pode deixar esse RED intacto. (`test_o62_pausa_sem_marco_no_dia.py:296-310`, `app/ponto/juiz_batida.py:175-184`) |

O sábado possui ainda um contrato histórico concorrente que exige 60 minutos para override fixo vazio. Deve entrar no registro da futura cura. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:189-205`)

## Pendências

- Bateria de host, recorte e inteira da futura árvore reduzida: [nao verificado].
- Conjunto completo de batidas reais do col211, com tipos gravados: [nao verificado].
- Contrato original com teto formal: [nao verificado].

Leitura encerrada. Nenhum arquivo criado, editado ou apagado.

## 23/12 14:42 · sessao b22130fbb1fb · O121 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar suite, RED, mutantes e Ruff, depois opus verificador | onde: app/ponto/turnos.py:3336

LEI-AKITA (padrao=Identity Map) — reutilização das células e ampliação pelo envelope solicitado pelo juiz. `app/ponto/turnos.py:3377`.

### Quatro pontos

1. **Curado sim.** Reserva e D+1 independem das marcas. O envelope repetido reaproveita a leitura. `app/ponto/turnos.py:3336`, `:3377`.
2. **Curado sim.** A vigência passa pela autoridade existente, preservando a precedência e as geradoras nomeadas. `app/ponto/turnos.py:3415`.
3. **Curado sim.** A asserção espera `historico_ensaio=None`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:117`.
4. **Curado sim.** A foto respeita os vínculos elegíveis, inclusive diante de falha na leitura. `app/colaboradores/services/calendario.py:731`, `app/ponto/tests/test_resolver_f1a.py:152`.

### Equivalência D-3

Para vigências ordenadas, `min(fim, max(ini, data_inicio))` fornece o dia testemunha da interseção. A juíza decide sua cobertura, inclusive para fim vazio e vínculo desativado. As vigências invertidas antigas, preservadas pela constraint `NOT VALID`, são respondidas pelo próprio carregador SQL. `app/escala/alimentacao.py:213`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:1`, `app/ponto/turnos.py:3423`.

### Evidência local

- **45 derivações, zero cópias da pergunta 2.** Os nove testes vermelhos de x_3 passaram localmente, com substituição em memória de `SimpleTestCase` por `unittest.TestCase` nos selos AST. `app/core/tests/test_medida_turno_do_par.py:523`, `app/escala/tests/test_contract_juiz_escala.py:370`.
- **51 testes selecionados verdes.** `app/ponto/tests/test_resolver_f1a.py:116`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:108`.
- **RED:** (a) nasceu vermelho por asserção. A reexecução final contra os fontes da BASE produziu seis falhas e zero erros. (b), (c) e o recorte inclusivo nasceram verdes. `app/ponto/tests/test_resolver_f1a.py:152`, `:210`, `:239`, `:266`.

Ruff, suite integral, tetos SQL e tempo de abertura de col926 [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

### Mutantes

Os três patches passaram `git apply --check` na raiz da cópia. A execução local em memória produziu as falhas por asserção descritas abaixo. `app/chamados/tests/e4_catracas.py:8`.

**MA — suprime a ampliação.** Morto por `test_historico_fora_da_janela_preserva_turnos_e_dias_por_marca`, pela ausência das células exteriores entregues ao juiz. `app/ponto/tests/test_resolver_f1a.py:231`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3397,7 +3397,6 @@
         if getattr(self, '_ensaio', False):
             if ini > fim or cid not in self._colabs:
                 raise ValueError('Envelope de células fora da carga de ensaio.')
-            self._alargar_ensaio(ini, fim)
         return {(cid, d): c for d, c in self._cels.get(cid, {}).items() if ini <= d <= fim}
 
     def celula(self, cid, data):
```

**MB — restaura a leitura de todos os vínculos.** Morto por `test_RED_abertura_sem_vinculo_elegivel_dispensa_foto_antiga`, pela consulta indevida e pela falha propagada. `app/ponto/tests/test_resolver_f1a.py:202-206`.

```diff
diff --git a/app/colaboradores/services/calendario.py b/app/colaboradores/services/calendario.py
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -729,8 +729,9 @@
     # HE passou a precisar dela e DUAS cargas da mesma janela seriam a copia que a S4 arrancou. Aqui fica [nao verificado]
     # so o consumo.
     from escala.alimentacao import folgas_do_periodo
-    if com_resolver_f1a and ec is not None:
-        _folgas_mes = _carga.folgas_foto(colaborador, vinculos=[ec], desde=data_ini)
+    if com_resolver_f1a:
+        foto = _carga.folgas_foto(colaborador)
+        _folgas_mes = {ec.pk: foto[ec.pk]} if ec is not None and ec.pk in foto else {}
     else:
         _folgas_mes = (folgas_do_periodo([ec.pk], data_ini, data_fim)
                        if ec is not None else {})
```

**MC — perde a borda final inclusiva.** Morto por `test_recorte_inclusivo_conserva_candidatos_e_geradoras_do_carregador`, pela ausência do vínculo 5, iniciado no último dia da janela. `app/ponto/tests/test_resolver_f1a.py:250-251`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3438,7 +3438,7 @@
             # O primeiro dia possível, limitado à janela, é testemunha da
             # interseção de duas vigências válidas. A juíza responde por ele.
             vigentes = [e for e in vinculos if cid in cids
-                        and vinculo_cobre_a_data(e, min(fim, max(ini, e.data_inicio or ini)))]
+                        and vinculo_cobre_a_data(e, min(fim - datetime.timedelta(days=1), max(ini, e.data_inicio or ini)))]
             presentes = {e.pk for e in vigentes}
             faltam = geradoras - presentes
             nomeadas = sorted((e for e in vinculos if e.pk in faltam),
```

Relatório gravado em [r.md](/tmp/tmp.Fi11c5yzsS/r.md:1).

## 23/12 14:41 · sessao 64445fe93f29 · REJULGAR-61-COBPARC · leitura · origem=Code

RESUMO: achado | proximo: medir as quatro partes e levar os dois numeros ao Ronald (!) | onde: app/docs/BACKLOG.md:947

### 1. O que a leitura resolveu

- A partida continua sendo **61 atas, 55 entregues e 6 trancadas**, medidas em 08/11. Quantidade atual, pessoas distintas e minutos [nao verificado]. `app/docs/BACKLOG.md:947`
- O juiz da ausência integral e a materialização respondem perguntas complementares. Uma parcial sem período declarado ainda pode calar a cobrança e encaminhar o problema ao cadastro. `app/ponto/turnos.py:2807-2814`, `app/chamados/services/materializacao.py:60-87`
- O fechamento aceita as três flags solicitadas. Com elas, `grava=False`, e o mensal é calculado em memória, inclusive nas competências guardadas. `app/ponto/services/fechamento.py:654-679,755-766,801-818,1389-1395,1460-1465`
- Há emissão possível de logs durante a leitura. A sonda desabilita o logging no próprio processo. `app/ponto/services/fechamento.py:1272-1273,1586-1594`, `app/config/settings/saas.py:160-183`
- A porta `lavrar_veredito(save=False)` pode escrever auditoria. A sonda usa o juízo anterior à lavra e a função existente de projeção da célula em memória. `app/ponto/portas/celula.py:1633-1669,1730-1742,1779-1790`

### 2. Sonda

O recorte inclui as competências de origem das 61 e procura também outras atas atualmente lavradas com ausência parcial vigente e sem o carimbo `sem_periodo`. A comparação com a partida original fica explícita nos contadores. O instante exato do pouso de `36fbac82` [nao verificado].

Cada ata recebe três números mensais por rubrica:

- `G` = gravado.
- `A` = devido atual, conservando a ata antiga.
- `R` = devido com aquela ata rejulgada em memória.

Assim, `A-G` mede a deriva já existente e `R-A` mede o efeito da troca da ata sob o mesmo código e cadastro. O efeito conjunto das atas da pessoa sai uma vez em `GRUPO`. Atribuição exclusiva das mudanças ao código histórico da COBPARC [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:20-21`, `app/ponto/services/fechamento.py:849-855,1304-1342`

```python
import sys
sys.dont_write_bytecode = True

import io
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import deepcopy
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Exists, OuterRef, F, Q
from django.db.models.query import ModelIterable
from django.utils import timezone

from chamados.services.materializacao import _coberto_por_ausencia
from escala.models import CelulaDia
from folha import export
from ponto.catalogo.ausencias import parciais_vigentes
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, DiaPago, FechamentoMensal
from ponto.portas import celula as porta
from ponto.services import cartorio, dia_pago
from ponto.services.fechamento import (
    competencia_do_fato,
    competencia_trancada,
    recalcular_fechamento_mes,
)
from ponto.management.commands.aplicar_09_corte_b import CAMPOS
from ponto.turnos import (
    MINUTOS_DIA_INTEIRO,
    ausencia_cobre,
    ausencia_explica_o_dia_inteiro,
    cobre_parte_do_dia,
    periodo_da_parcial_no_dia,
)


PARTE = 0
PRAZO = 70

assert PARTE in range(4)


class PrazoExcedido(BaseException):
    pass


class EscritaTentada(BaseException):
    pass


class NaoSei(Exception):
    pass


def prazo(signum, frame):
    raise PrazoExcedido()


# PostgreSQL READ ONLY. Se uma dependência tentar escrever ou
# tomar uma trava incompatível, interrompe inclusive os catches
# internos de Exception.
def vigiar_sql(execute, sql, params, many, context):
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        causa = exc.__cause__
        estado = (
            getattr(causa, "sqlstate", None)
            or getattr(causa, "pgcode", None)
        )
        if estado == "25006":
            raise EscritaTentada()
        raise


cont = defaultdict(Counter)
pendentes = {}
grupos = defaultdict(list)
estados = {}
universo_pronto = False
incompleta = False

for mes in (8, 9):
    for estado in ("ENTREGUE", "TRANCADA", "ABERTA", "NAO_SEI"):
        cont[(f"{mes:02d}/2026", estado)]


def contar(dados, nome):
    cont[dados["comp"], dados["estado"]][nome] += 1


def motivo_da_falha(exc):
    return exc.args[0] if isinstance(exc, NaoSei) else type(exc).__name__


def nao_sei(pk, motivo):
    dados = pendentes.pop(pk)
    contar(dados, "nao_sei")
    print("NAO_SEI", dados, "motivo", motivo, flush=True)


def estado_da_competencia(empresa, mes, ano):
    chave = (empresa, mes, ano)
    if chave not in estados:
        k6 = export.competencia_entregue(empresa, mes, ano)
        k4 = competencia_trancada(empresa, mes, ano)
        estado = "ENTREGUE" if k6 else "TRANCADA" if k4 else "ABERTA"
        estados[chave] = (estado, k6, k4)
    return estados[chave]


def numero(v, fator=1):
    return None if v is None else round(float(v) * fator, 4)


def delta(a, b):
    return None if a is None or b is None else round(b - a, 4)


# Campos canônicos do mensal, em minutos; semanas DSR em semanas.
# aplicar_09_corte_b.py:71-78; folha/export.py:388-475.
def numeros_mensais(fech, rubricas):
    if fech is None:
        return {}
    out = {}
    for campo in CAMPOS:
        if campo.startswith("horas_") or campo == "saldo_banco_horas":
            out[campo] = numero(getattr(fech, campo), 60)
        elif campo.startswith(("minutos_", "semanas_dsr_")):
            out[campo] = numero(getattr(fech, campo))

    for evento, valor in export.eventos_do_fechamento_da_competencia(fech):
        rubrica = rubricas.get(evento)
        codigo = rubrica.codigo_fopag if rubrica else "NAO_SEI_CODIGO"
        out[f"TXT:{codigo}:{evento}"] = numero(valor, 60)

    return out


def comparar(g, a, r):
    # G, A, R, deriva anterior, efeito da ata, diferença total.
    out = {}
    for k in sorted(set(g) | set(a) | set(r)):
        vg, va, vr = g.get(k), a.get(k), r.get(k)
        out[k] = (
            vg, va, vr,
            delta(vg, va),
            delta(va, vr),
            delta(vg, vr),
        )
    return out


# Captura a resposta REAL do cartório antes da lavra.
# cartorio.py:69-89,1811-1816.
def rejulgar(col, cels, alvos, agora):
    capturadas = {}
    original = porta.veredito_que_a_lavra_escreve

    def capturar(cel, **kw):
        par = original(cel, **kw)
        if cel.pk in alvos:
            ata = cartorio.ata_deste_julgamento(
                cel.colaborador_id, cel.data
            )
            if ata is not None:
                capturadas[cel.pk] = (deepcopy(ata), par)
        return par

    with patch.object(
        porta, "veredito_que_a_lavra_escreve", capturar
    ), redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        cartorio.julgar_colab(
            col, cels,
            hoje=timezone.localdate(agora),
            agora=agora,
            apply_=False,
            forcar=True,
            emissor=None,
            out=cartorio.contadores(),
        )

    return capturadas


# Projeta somente as atas escolhidas nas duas cargas de células:
# fechamento.py:849-855,1304; folha/export.py:329-339.
# A cópia da célula vem da porta pura: portas/celula.py:1654-1669.
def calcular(col, mes, ano, trocas, agora):
    original_iter = ModelIterable.__iter__
    original_pdg = dia_pago.por_dia_da_grade
    original_falta = export.minutos_de_falta_por_dia
    captura = {}

    def iterar(iterable):
        for obj in original_iter(iterable):
            if isinstance(obj, CelulaDia) and obj.pk in trocas:
                ata, par = trocas[obj.pk]
                obj = porta.celula_como_o_julgamento_deixa(
                    obj, ata=deepcopy(ata), par=par
                )
            yield obj

    def pdg(grade):
        mapas = original_pdg(grade)
        captura["grade"] = {
            d["data"]: d for d in grade.get("dias", [])
        }
        captura["mapas"] = mapas
        return mapas

    def falta(*args, **kwargs):
        resultado = original_falta(*args, **kwargs)
        captura["faltas"] = resultado
        return resultado

    with patch.object(ModelIterable, "__iter__", iterar), \
         patch.object(dia_pago, "por_dia_da_grade", pdg), \
         patch.object(export, "minutos_de_falta_por_dia", falta), \
         redirect_stdout(io.StringIO()), \
         redirect_stderr(io.StringIO()):
        resultado = recalcular_fechamento_mes(
            mes, ano,
            empresa_id=col.empresa_id,
            colaborador_ids=[col.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=agora,
        )

    fech = resultado.get(col.pk)
    if fech is None:
        raise NaoSei("sem_fechamento_devido")
    if fech.minutos_previstos is None or "mapas" not in captura:
        raise NaoSei("grade_sem_resposta")

    return fech, captura


# Os mapas são os consumidos pelo fechamento, sem chamar lavrar.
# fechamento.py:1181-1183,1338-1342; dia_pago.py:386-421.
def minutos_do_dia(captura, dia):
    g = captura["grade"].get(dia)
    if g is None or g.get("tipo_dia") in ("sem_celula", "indefinido"):
        return {}

    abono, previsto, realizado = captura["mapas"]
    faltas = captura.get("faltas")

    return dict(
        minutos_abonados=numero(abono.get(dia, 0)),
        minutos_previstos=numero(previsto.get(dia, 0)),
        minutos_realizados=numero(realizado.get(dia, 0)),
        horas_falta=numero(faltas.get(dia, 0)) if faltas is not None else None,
    )


def minutos_lavrados(linha):
    if linha is None:
        return {}
    return dict(
        minutos_abonados=numero(linha.minutos_abonados),
        minutos_previstos=numero(linha.minutos_previstos),
        minutos_realizados=numero(linha.minutos_realizados),
        horas_falta=numero(linha.horas_falta, 60),
    )


def apurar_grupo(alvos, mes, ano, agora):
    col = alvos[0].colaborador
    ini, fim = janela_fechamento(mes, ano, col.empresa)

    # Janela inteira. Um recorte por dia pode modificar o pareamento.
    # cartorio.py:1015-1039,1390-1397.
    cels = list(CelulaDia.objects.filter(
        colaborador_id=col.pk,
        data__range=(ini, fim),
        data__lt=timezone.localdate(agora),
    ).order_by("data"))

    capturas = rejulgar(
        col, cels, {cel.pk for cel in alvos}, agora
    )
    trocas = {}

    for cel in alvos:
        dados = pendentes[cel.pk]
        if cel.pk not in capturas:
            nao_sei(cel.pk, "cartorio_nao_projetou_ata")
            continue

        nova, par = capturas[cel.pk]
        antiga = cel.ata or {}

        dados.update(
            veredito_regra=par[0],
            periodo_regra=nova.get("periodo_parcial"),
            ata_min_gravados={
                k: antiga.get(k) for k in (
                    "minutos_previstos", "minutos_realizados"
                )
            },
            ata_min_regra={
                k: nova.get(k) for k in (
                    "minutos_previstos", "minutos_realizados"
                )
            },
            campos_ata_mudaram=sorted(
                k for k in set(antiga) | set(nova)
                if antiga.get(k) != nova.get(k)
            ),
        )

        if nova == antiga and par[0] == cel.veredito:
            contar(dados, "iguais")
            pendentes.pop(cel.pk)
            continue

        contar(dados, "atas_diferentes")

        if par[0] != cel.veredito:
            contar(dados, "veredito_muda")
            if dados["recorte_historico"]:
                contar(dados, "veredito_muda_recorte_historico")
        else:
            contar(dados, "muda_ata_mesmo_veredito")

        if nova.get("periodo_parcial") == "sem_periodo":
            contar(dados, "passa_a_sem_periodo")

        trocas[cel.pk] = (nova, par)

    if not trocas:
        return

    rubricas = export._rubricas_map(col.empresa)
    gravado = FechamentoMensal.objects.filter(
        colaborador_id=col.pk, mes=mes, ano=ano
    ).first()
    g = numeros_mensais(gravado, rubricas)

    lavrados = {
        x.data: x for x in DiaPago.objects.filter(
            colaborador_id=col.pk,
            mes=mes, ano=ano,
            versao="motor",
            tipo=DiaPago.TIPO_DIA,
        )
    }

    atual, cap_atual = calcular(col, mes, ano, {}, agora)
    a = numeros_mensais(atual, rubricas)

    conjunto, cap_conjunto = calcular(col, mes, ano, trocas, agora)
    r_conjunto = numeros_mensais(conjunto, rubricas)

    print(
        "GRUPO", f"{mes:02d}/{ano}", f"col{col.pk:03d}",
        col.empresa_id, "atas", len(trocas),
        "G_A_R_AmenosG_RmenosA_RmenosG",
        comparar(g, a, r_conjunto),
        flush=True,
    )

    for cel in alvos:
        if cel.pk not in trocas:
            continue

        dados = pendentes[cel.pk]

        try:
            with transaction.atomic():
                if len(trocas) == 1:
                    devido, cap = conjunto, cap_conjunto
                else:
                    devido, cap = calcular(
                        col, mes, ano, {cel.pk: trocas[cel.pk]}, agora
                    )

                r = numeros_mensais(devido, rubricas)
                gd = minutos_lavrados(lavrados.get(cel.data))
                ad = minutos_do_dia(cap_atual, cel.data)
                rd = minutos_do_dia(cap, cel.data)

                dados["rubricas_mensais_min"] = comparar(g, a, r)
                dados["dia_min"] = comparar(gd, ad, rd)
                contar(dados, "apuradas")

                print("DIA", dados, flush=True)

                motivos = []
                if gravado is None:
                    motivos.append("sem_mensal_gravado")
                if not gd:
                    motivos.append("sem_dia_pago")
                if not ad or not rd:
                    motivos.append("sem_resposta_diaria")
                if any(
                    k.startswith("TXT:NAO_SEI_CODIGO:")
                    and v for foto in (g, a, r)
                    for k, v in foto.items()
                ):
                    motivos.append("rubrica_sem_codigo_configurado")

                if motivos:
                    nao_sei(cel.pk, tuple(motivos))
                else:
                    pendentes.pop(cel.pk)

        except Exception as exc:
            nao_sei(cel.pk, motivo_da_falha(exc))


nivel_log = logging.root.manager.disable
logging.disable(logging.CRITICAL)

anterior = signal.signal(signal.SIGALRM, prazo)
signal.alarm(PRAZO)

try:
    assert not connection.in_atomic_block

    with transaction.atomic():
        try:
            with connection.cursor() as cur:
                cur.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                cur.execute("SET LOCAL statement_timeout = '12000ms'")

            with connection.execute_wrapper(vigiar_sql):
                agora = timezone.now()
                hoje = timezone.localdate(agora)
                parciais = parciais_vigentes()

                # Pré-seleção dos possíveis casos do juiz real.
                # turnos.py:2604-2653,2680-2706.
                candidatas = Ausencia.objects.filter(
                    colaborador_id=OuterRef("colaborador_id"),
                    status="aprovada",
                    tipo__in=parciais,
                    minutos__gt=0,
                    minutos__lt=MINUTOS_DIA_INTEIRO,
                ).filter(
                    Q(data_fim__isnull=True) | Q(data_fim=F("data"))
                ).filter(
                    Q(data=OuterRef("data"))
                    | Q(
                        data__lte=OuterRef("data"),
                        data_fim__isnull=True,
                        tipo__in=tuple(Ausencia.TIPOS_EM_ABERTO),
                    )
                )

                qs = CelulaDia.objects.filter(
                    julgada_em__isnull=False,
                    data__lt=hoje,
                ).filter(
                    Exists(candidatas)
                ).select_related("colaborador__empresa")

                print("PARTE", PARTE, "INSTANTE", agora.isoformat())

                for cel in qs.iterator(chunk_size=500):
                    cid = cel.colaborador_id
                    if cid % 4 != PARTE:
                        continue

                    ata = cel.ata or {}
                    if ata.get("periodo_parcial") == "sem_periodo":
                        continue

                    col = cel.colaborador
                    mes, ano = competencia_do_fato(col, cel.data)
                    estado, k6, k4 = estado_da_competencia(
                        col.empresa_id, mes, ano
                    )

                    dados = dict(
                        comp=f"{mes:02d}/{ano}",
                        col=f"col{cid:03d}",
                        empresa=col.empresa_id,
                        dia=cel.data.isoformat(),
                        estado=estado,
                        entregue=k6,
                        trancada=k4,
                        recorte_historico=(
                            ano == 2026 and mes in (8, 9)
                            and col.empresa_id in (2, 3, 4)
                        ),
                        veredito_gravado=cel.veredito,
                        periodo_gravado=ata.get("periodo_parcial"),
                    )

                    pendentes[cel.pk] = dados

                    try:
                        with transaction.atomic():
                            a = ausencia_cobre(
                                col, cel.data, para="folha"
                            )
                            if a is None or not cobre_parte_do_dia(
                                a, parciais=parciais
                            ):
                                contar(dados, "parcial_nao_vence")
                                pendentes.pop(cel.pk)
                                continue

                            dados.update(
                                juiz_dia_inteiro=ausencia_explica_o_dia_inteiro(
                                    a, parciais=parciais
                                ),
                                periodo_declarado=periodo_da_parcial_no_dia(
                                    a, ()
                                ),
                                materializacao_cala=_coberto_por_ausencia(
                                    col, cel.data
                                ),
                            )

                            contar(dados, "universo")

                            if not cel.ata or not cel.veredito:
                                nao_sei(cel.pk, "ata_ou_veredito_ausente")
                                continue

                            grupos[cid, mes, ano].append(cel)

                    except Exception as exc:
                        nao_sei(cel.pk, motivo_da_falha(exc))

                universo_pronto = True

                for (_, mes, ano), alvos in sorted(grupos.items()):
                    try:
                        with transaction.atomic():
                            apurar_grupo(alvos, mes, ano, agora)
                    except Exception as exc:
                        for cel in alvos:
                            if cel.pk in pendentes:
                                nao_sei(cel.pk, motivo_da_falha(exc))

        finally:
            transaction.set_rollback(True)

except PrazoExcedido:
    incompleta = True
    print("INCOMPLETA", "prazo", flush=True)

except EscritaTentada:
    incompleta = True
    print("INCOMPLETA", "tentativa_de_escrita_ou_trava", flush=True)

except Exception as exc:
    incompleta = True
    print("INCOMPLETA", motivo_da_falha(exc), flush=True)

finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, anterior)
   

[truncado em 20000 de 23169 caracteres]

## 23/12 14:37 · sessao 227fbefb8842 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: repartir a entrega em A/B, certificar A, provar sua publicacao e certificar B contra A no ar | onde: bin/import_tardio_contra_o_ar.py:197
MESMA CLASSE: sim | DOIS POUSOS: cabe

## 1. Classe dos dois laudos

**Regressão introduzida pela própria entrega, com produtor em produção e reprovação de um selo obrigatório de publicação.**

- Primeiro laudo: “Classe: regressao criada por esta volta, com produtor em producao. Nao muda desenho nem lei.” (`x_2_laudo_primeiro.md:20`).
- Segundo laudo: “O conteudo do diff faz o que o aval pediu. O que nao passa e a FORMA DE POUSAR”. (`x_1_laudo_segundo.md:7`).

Nos dois casos, a entrega descumpre um contrato que a infraestrutura existente verifica. O PRINCIPIO determina expressamente “Bloqueiam a regressao criada pela volta” (`CLAUDE.md:168`).

### Os selos de host

A bateria enumera os 144 scripts pelo glob `test_*.sh` e interrompe diante da primeira reprovação. (`bin/suite_impacto_host.sh:20`, `:67`).

Na tabela, **verde esperado** significa ausência de vermelho adicional identificado pela leitura. A execução desses selos permanece [nao verificado]. [nao verificado]

| Selo | O que alcança no diff | Veredito |
|---|---|---|
| `bin/tests/test_import_tardio_contra_o_ar.sh:24` | Imports tardios dos dois consumidores de K10 | **Vermelho**, dois acusados conforme x_1 |
| `bin/tests/test_inventario_pessoal_no_commit.sh:42` | Modelo novo e inventário `TEXTO` | Verde esperado, cura em `bin/sombra_regras_pessoais.py:107` |
| `bin/tests/test_mapa_juizes.sh:44` | K10 e mapa gerado | Verde esperado, `app/docs/MAPA-JUIZES.md:130` |
| `bin/tests/test_juiz_novo_tem_corte.sh:37` | Declaração do K10 | Verde esperado, corte existente em `app/docs/CORTES.md:697` |
| `bin/tests/test_atomicidade_da_porta.sh:107` | Escritor novo | Verde esperado, `app/folha/services/competencia_paga.py:94`, `:117` |
| `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:46` | Fechamento alterado | Verde esperado |
| `bin/tests/test_esmeril_batida_censo.sh:28` | Varredura de produção | Verde esperado |
| `bin/tests/test_esmeril_celula_censo.sh:29` | Chamadores e autoridades da célula | Verde esperado |
| `bin/tests/test_esmeril_chamado_censo.sh:35` | Chamadores e funções novas de cobrança | Verde esperado |
| `bin/tests/test_esmeril_turno_censo.sh:33` | Fechamento e chamadores | Verde esperado |
| `bin/tests/test_esmeril_vinculo_censo.sh:14` | Escritas e ordenação de vínculo | Verde esperado |
| `bin/tests/test_catalogo_le_o_vivo.sh:21` | Varredura dos Python de produção | Verde esperado |
| `bin/tests/test_leitores_de_chave.sh:52` | Chaves consumidas de célula e DNA | Verde esperado |
| `bin/tests/test_selo_nao_nasce_vazio.sh:27` | Arquivos novos de testes | Verde esperado |
| `bin/tests/test_sem_arquivo_de_mount.sh:26` | Arquivos Python novos | Verde esperado |
| `bin/tests/test_recursos_sourced.sh:31` | Varredura de comandos em app e bin | Verde esperado |
| `bin/tests/test_relato_guarda_pedido_de_patch.sh:262` | Testes novos e leitura de registros | Verde esperado |
| `bin/tests/test_mao_unica.sh:34` | Registro de juízes e classificação | Verde esperado |
| `bin/tests/test_turno_do_par_estado.sh:38` | Varredura de produção e família turno | Verde esperado |
| `bin/tests/test_leitor_dia_estado.sh:40` | AST da produção, vocabulário do estado do dia | Verde esperado |
| `bin/tests/test_lei_protege_sitio.sh:101` | Diff contra a base | Verde esperado |
| `bin/tests/test_cpuset_de_teste.sh:26` | Python de bin, incluindo o inventário alterado | Verde esperado |
| `bin/tests/test_parei_estaciona_so_a_obra.sh:438` | AST de bin | Verde esperado |
| `bin/tests/test_labels_fonte_unica.sh:24` | Existência dos testes por aplicação | Verde esperado |
| `bin/tests/test_censo_antes_da_vaga.sh:137` | Entrada do censo, incluindo `juizes.py` | Certificado anterior não serve para a árvore nova. [nao verificado] |
| `bin/tests/test_lei_akita.sh:464` | Mensagem e histórico dos commits | Depende das mensagens finais. [nao verificado] |
| `bin/tests/test_achado_por.sh:15` | Histórico e trailer de commit quando exigível | [nao verificado] |
| `bin/tests/test_deck_tamanho.sh:41` | Contagem de linhas e deck | [nao verificado] |
| `bin/tests/test_publicacao_sem_nome.sh:35` | Repositório publicado e nomes provenientes do banco | [nao verificado] |
| `bin/tests/test_prepush_testa_o_commit.sh:82` | Montagem e publicação da árvore | [nao verificado] |
| `bin/tests/test_wrapper2_lista_fechada.sh:245` | Copia `juizes.py` para a prova do wrapper | Sem novo vermelho identificado |
| `bin/tests/test_papel_prazo_nao_deriva.sh:62` | Comandos cadastrados nos crons | Sem alvo novo identificado |
| `bin/tests/test_esmeril_familias.sh:26` | Contratos e famílias do censo | Sem mudança pertinente identificada |
| `bin/tests/test_suite_impacto_host_mundo.sh:517` | Inventário de fixture e isolamento | Sem mudança pertinente identificada |
| `bin/tests/test_inventario_gerador.sh:6` | Gerador do inventário da grade | Sem mudança pertinente identificada |
| `bin/tests/test_placar_grade.sh:8` | Fixture da grade | Sem mudança pertinente identificada |
| `bin/tests/test_suite_impacto.sh:4` | Testes do seletor de impacto | Sem mudança pertinente identificada |

Nos outros 107 scripts, a busca por pontos de entrada e dependências não identificou uma regra substantiva alterada pelo x_4. O resultado individual de execução permanece [nao verificado]. Todos os nomes abaixo correspondem a `bin/tests/test_<nome>.sh`, enumerados por `bin/suite_impacto_host.sh:20`.

- `acorda`, `agente_no_modelo`, `apagar_residuo_tudo_ou_nada`, `artefato_de_estado`, `avais_na_mesa`, `b3_solta_sozinho`, `baixa_diferida_host`, `bloco_repoe_a_lavra`, `claude_md_regras_preservadas`.
- `codex_estado`, `codex_estado_evento`, `codex_limite`, `codex_n_vagas`, `codex_papel_estado`, `codex_pergunta`, `codex_pergunta_mutantes`, `codex_sonda`, `colher_rc`, `commit_so_o_declarado`, `cortes_registrados`, `crons_na_documentacao`, `crons_sh_nao_passa_o_crontab_do_host`. [nao verificado]
- `deploy_portoes_antes_do_migrate`, `deploy_recusa_conflito`, `deploy_reload_gracioso`, `disco_estado`, `disjuntor`, `disjuntor_agentes_em_fluxo`, `disjuntor_b3cx`, `ensaio_de_dinheiro_sincroniza_lavra`, `ensaio_fora_do_postgres_de_prod`. [nao verificado]
- `fabricante_backlog`, `fabricante_le_a_ordem`, `fabricante_seco`, `fio_estado`, `fonte_unica_antes_do_uso`, `furo_encadeado_ao_cartorio`, `git_b3_direto`, `grep_q_sem_sigpipe`, `handoff_sessao`.
- `hook_esperando_com_prova`, `hook_estado_e_a_coluna`, `hook_le_o_marcador`, `hook_mensagem_em_toda_copia`, `hook_nao_cobra_congelado`, `hook_nao_e_copia`, `hook_nao_escreve_parei`, `hook_nao_para_por_processo`, `hook_parei_casa_id_inteiro`, `hook_parei_com_andavel`, `hook_parei_so_lei`, `hook_parei_trava_o_item_em_curso`, `hook_stop_borda`, `hook_stop_saida_valida`, `hook_stop_vivo`.
- `hora_da_secao_nao_e_futura`, `ia_mapa_ferramentas`, `instrumento_so_com_efeito`, `interrompidas_estado`, `leis_indice`, `medicao_de_cron_nao_expira`, `montagem_vem_do_arvore_do_push`, `nome_numa_varredura`, `orcamento_contexto`, `painel_e_do_code`.
- `pista_admissao`, `pista_certifica`, `placar_conta_o_retido_do_lastro`, `placar_nao_afirma_fora_do_ar`, `pos_push_fecha_o_topo`, `prepush_veredito_e_o_rc`, `prompt_virou_item`, `raia_declarada_no_estado`, `raias_viva`, `rc_sem_colher`, `rc_sem_colher_trava_vencida`, `recusa_estado`, `regua_tickets_padrao_de_fatia`.
- `relato_afirma_com_prova`, `relato_prova_no_stop`, `relato_publica_claude_md`, `reversao_o263`, `rito`, `rm_com_guarda`, `segredo_fora_do_argv`, `selo_espera_processo_morde`, `selo_proporcao`, `smoke_lancadores`.
- `sombra_bloco_falhou_rc`, `sombra_captura_teste`, `sombra_guarda_num_sitio`, `sondas_rollback`, `suite_motivo`, `suite_pista_c16`, `suite_pouso_na_pista`, `suite_rota_pista`, `suite_sh`, `suite_uma_vez_por_arvore`, `teto_construtores_fonte_unica`, `trava_a_vazia_le_a_pausa`, `trava_teste`, `verificador_grava_so_laudo`, `vigia_arvore_delega_no_relato`, `vigia_logins`, `vigia_logins_sem_sobreposicao`, `vigia_sem_veredito`, `volta_intermediaria_rc`.

### O que mais está escondido

**Há três incompatibilidades de publicação que escapam ao selo de import tardio.** O checador compara a existência dos nomes importados em `bin/import_tardio_contra_o_ar.py:197-203`.

| Mistura | Trecho literal que decide | Consequência possível |
|---|---|---|
| View B com serviço A de assinatura antiga | `excluidos=excluidos` (`app/chamados/views_cobrar.py:104`) | `TypeError` |
| Template B com resposta JSON A antiga | `p.excluidos.map(function(e)` (`app/templates/chamados/painel_gestao.html:70`) | Falha da prévia de cobrança |
| Materializador B com marco A antigo | `marcos["holerite_publicado"]` (`app/ponto/management/commands/materializar_turnos.py:41`) | `KeyError` |

Também existe a mistura inversa do último caso. O materializador antigo consultaria `paga` quando esse campo já significa K10, podendo barrar a materialização por marca. (` app/ponto/services/fechamento.py:1929`, hunk de `materializar_turnos.py` em x_4).

A incidência dessas misturas em produção permanece [nao verificado]. A preparação aditiva em A elimina as dependências de assinatura e formato durante B.

## 2. Aval, teto e precedente

**Cabe como decisão técnica de publicação da mesma entrega.** O teto de construção e leitura de produto está gasto. A autorização alcança o recorte da entrega existente e sua certificação pelos portões obrigatórios.

| Lei viva | Trecho que decide |
|---|---|
| PARADA 3 | “Se uma lei do desenho ESCRITA ja responde [...] nao espera” (`CLAUDE.md:199-202`) |
| PARADA 4 | “reprovacao classificada ACHADO, um opus final NOVO e independente que APROVA a volta curada com `ERRO-BOBO <obra>` no handback” (`.claude/skills/paradas-e-avais/SKILL.md:24-28`) |
| PARADA 5 | “DECISAO TECNICA E DO CODE [...] sem aval [...] ordem e encaixe na fila por DEPENDENCIA DE CODIGO” (`.claude/skills/paradas-e-avais/SKILL.md:40-46`) |
| ENTRADA (5) | “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar” (`CLAUDE.md:277-281`) |
| AKITA 9 | “ESCOPO DO AVAL E' LITERAL” (`CLAUDE.md:31-32`) |
| LACO | “sim = mesmo rito antes de qualquer construtor novo, mesmo com arquivo diferente” (`CLAUDE.md:222-228`) |

O precedente específico para o teto está em `app/docs/RELATO.md:1070`:

> a cura e o arquivo gerado pelo proprio selo que faltava na mesma entrega, sem volta nova de construtor nem escopo a mais

O precedente específico para a publicação está em `app/docs/RELATO.md:1063`:

> menor saida pela MENOS-E-MAIS = mi7 em dois pousos pelo deploy existente (fornecedores compativeis, depois consumidores) [nao verificado]

A P14 teve partição hunk a hunk, confirmação posterior do Ronald e publicação de B depois da troca comprovada dos workers de A. (`app/docs/RELATO.md:1064`, `:2384`, `:2424`, `:2431`). O corte de apetite continua aplicável, inclusive conforme `app/docs/CORTES.md:979`.

O aval atual é a opção (a), registrada em `app/docs/CORTES.md:1486`, com teto de uma volta e uma leitura em `app/docs/RELATO.md:1536`. Se a repartição exigir outra construção de produto, esse limite exige o Ronald. A certificação independente das árvores continua obrigatória pelo PRINCIPIO. (`CLAUDE.md:175-178`).

**Impacto para a ENTRADA (2):** 499 chamados de 116 pessoas, conforme x_6, acima do limite de dez pessoas de `CLAUDE.md:268-269`. Dias e minutos por competência [nao verificado].

### Existe saída menor?

Pela leitura, dois pousos pelo deploy existente são a menor saída identificada que fecha o vermelho e preserva o resultado do aval. [nao verificado]

> A CURA, quando ele acusa, e uma so: `bin/deploy.sh`. Nao se "ajusta o selo".

`bin/import_tardio_contra_o_ar.py:20`.

A publicação de A coloca os símbolos e a tabela em produção antes da introdução dos consumidores. O deploy executa o migrate antes do HUP. (`bin/deploy.sh:294-305`).

## 3. Partição dos 25 arquivos

A partição recomendada inclui a preparação das interfaces descobertas acima. Ela requer pequenos trechos transitórios nos arquivos divididos, com a semântica antiga durante A e o texto integral de x_4 depois de B.

| Arquivo | A | B |
|---|---|---|
| `app/chamados/services/cobranca_folha.py` | Assinatura aditiva, exclusões, tratamento sem data. Preservar consulta booleana antiga. `:39-72` | Import e consulta K10, motivo por fonte e prosa definitiva. `:20`, `:47`, `:77-81` |
| `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py` | | Ambos os hunks, incluindo a troca do juiz exigido. `:11`, `:157` |
| `app/chamados/tests/test_e4_backfill.py` | | Dublê aceita e repassa `exportacoes=`. `:214-219` |
| `app/chamados/views_cobrar.py` | Acréscimo dos campos JSON da massa, mantendo cobrança antiga. `:89-90`, `:104-113`, `:126-129`, `:154-155` | Recusa individual e prosa K10. `:34-41`, `:96` |
| `app/core/censo_escritas.py` | Todos os hunks. `:43`, `:301`, `:468`, `:510-540`, `:592-595`, `:609-628`, `:637-692` | |
| `app/core/juizes.py` | Pergunta K10, corte e registro. `:189`, `:364`, `:367` | As duas linhas `LEEM`. `:365-366` |
| `app/core/portas.py` | Família e porta da entidade. `:78`, `:512` | |
| `app/core/tests/testes_sem_relogio.txt` | | Retirada de `test_marco_da_competencia.py`, junto com o relógio introduzido no teste. `:385` |
| `app/docs/ARQUITETURA.mmd` | Todos os hunks. `:356-358` | |
| `app/docs/MAPA-JUIZES.md` | Todos os hunks. `:130`, `:198`, `:202` | |
| `app/docs/MAPA.md` | Todos os hunks. `:91`, `:216` | |
| `app/folha/admin.py` | Integral. `:1-56` | |
| `app/folha/migrations/0014_competenciapagaforadosistema.py` | Integral. `:1-96` | |
| `app/folha/models.py` | Imports, modelo e `anotar_vigencia`. `:1-2`, `:77-102`, `:233-259` | |
| `app/folha/services/competencia_paga.py` | Integral. `:1-137` | |
| `app/folha/tests/test_chokepoint_folha_gate.py` | Todos os hunks, incluindo provas do admin e censo. `:13`, `:33`, `:77`, `:91-155` | |
| `app/folha/tests/test_competencia_ja_paga.py` | Integral. `:1-532` | |
| `app/folha/tests/test_competencia_paga_lote2.py` | Integral. `:1-141` | |
| `app/folha/tests/test_consumidores_competencia_paga.py` | Controles do dia, HE, célula e marca sem bloqueio. Detalhamento abaixo. | Testes dos consumidores de cobrança. Detalhamento abaixo. |
| `app/ponto/management/commands/materializar_turnos.py` | Hunk integral, após disponibilizar a chave em A. `:37-42` | |
| `app/ponto/services/fechamento.py` | Fornecer `holerite_publicado` com a evidência antiga de `paga`. `:1915`, `:1931-1937` | Ativar K10 e completar o hunk definitivo. `:1908-1937` |
| `app/ponto/tests/test_feriado_guarda_c11n.py` | | Dublê aceita e repassa `exportacoes=`. `:221-224` |
| `app/ponto/tests/test_marco_da_competencia.py` | | Todos os hunks. `:3`, `:14`, `:22`, `:58-118` |
| `app/templates/chamados/painel_gestao.html` | | CSS e lista de exclusões. `:39`, `:66-75` |
| `bin/sombra_regras_pessoais.py` | Entrada integral das duas colunas. `:107` | |

### Trechos transitórios que decidem a compatibilidade

**Cobrança em A.** Disponibilizar `excluidos`, mantendo o import e a consulta da exportação da main. O ramo verdadeiro pode devolver:

```python
return _excluir('exportada', 'DP', f'{comp.month:02d}/{comp.year}')
```

O argumento é opcional e `_excluir` registra detalhes somente quando a lista foi passada. B ativa a escolha de motivo pelo K10. (`app/chamados/services/cobranca_folha.py:39`, `:54-64`, `:78-81`).

A view de massa passa a fornecer os campos adicionais em A. O template antigo continua apresentando sua prévia anterior. B introduz a lista e a recusa individual. (`app/chamados/views_cobrar.py:107-129`, `app/templates/chamados/painel_gestao.html:66-75`). A ampliação do JSON é observável por consumidores diretos da API. A equivalência da experiência em tela permanece [nao verificado].

**Marco em A.** Acrescentar `holerite_publicado` como a própria evidência antiga de holerite, preservando `paga`, `marco` e `violacoes` da main. Isso permite que o materializador passe a consultar a chave definitiva antes da mudança de significado de `paga` em B. (`app/ponto/services/fechamento.py:1915`, `:1931-1937`, `app/ponto/management/commands/materializar_turnos.py:41`).

O materializador consta como “backfill E3 sob ordem” em `app/config/crons.py:1514`. Sua execução durante a janela de A também precisaria ser excluída. A existência de processo em curso [nao verificado].

### Teste de consumidores dividido [nao verificado]

Em `app/folha/tests/test_consumidores_competencia_paga.py`:

- **A:** controles de HE, ponta pequena, outbox, abandono, folga, aceite, vínculo, cartório e materialização (`:135-677`), preparação de marca (`:689-691`) e controles de pergunta viva, costura, tarefa e vigia (`:758-847`), com os imports e fixtures que utilizam.
- **B:** T1 (`:111-133`), preparação e provas da cobrança R6/R7 (`:680-688`, `:692-757`), imports correspondentes e prosa de conclusão (`:3-4`).

O teste antigo da cobrança continua exigindo o juiz da exportação em A. Sua mudança para o K10 acompanha B. (`app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:157`).

### Registros, selos e identidade final

- **Censo e portas em A:** a nova casa do escritor e a detecção de escrita indevida no admin nascem juntas. O censo declara literalmente “em `ModelAdmin.save_model`, `obj.save()`” como escrita atribuível (`app/core/censo_escritas.py:43-46`).
- **Juízes e mapas em A:** o K10 pode constar como autoridade disponível. As linhas que declaram seus dois consumidores entram em B (`app/core/juizes.py:364-367`). O gerador diz expressamente que os leitores efetivos “saem na saida do command e NAO no MAPA.md commitado” (`app/core/management/commands/gerar_diagrama.py:712-716`).
- **B pode ficar inteiro fora de bin e docs**, pois os mapas registram o juiz já fornecido em A e o inventário acompanha o nascimento do modelo. (`app/core/management/commands/gerar_diagrama.py:339-358`, `bin/sombra_regras_pessoais.py:107`).
- **Zero acusados esperado:** A disponibiliza o módulo e o símbolo que B importa em `app/chamados/services/cobranca_folha.py:47` e `app/ponto/services/fechamento.py:1917`. A execução contra o hash intermediário real permanece [nao verificado]. A simulação informada em x_1 usou a candidata inteira como ar.
- Identidade byte a byte da árvore final com x_4, suites intermediárias, mutantes e selos executados [nao verificado].

A condição entre os pousos é a troca comprovada dos workers das três cascas. O deploy contém o ramo: [nao verificado]

```sh
[ -z "$velhos" ] && { echo "  aviso $c: nao consegui listar workers antes do HUP"; continue; }
```

`bin/deploy.sh:341`.

Portanto, a confirmação positiva da troca é indispensável antes do merge de B, como na P14 (`app/docs/RELATO.md:2424`). A aprovação das duas árvores depende dos portões já existentes.

## 4. Marca gravada entre A e B

**Cabe aviso simples ao DP/admin, mesmo com os dois pousos no mesmo dia.** A tela de A permite marcar e desfazer (`app/folha/admin.py:49-56`), enquanto a ativação da cobrança depende da mudança em `app/chamados/services/cobranca_folha.py:78-81`.

Texto suficiente:

> O cadastro já registra a competência paga fora do sistema. A suspensão da cobrança começa após a conclusão do segundo pouso. Até lá, o cadastro pode ser consultado e desfeito. [nao verificado]

O aviso simples é uma saída expressamente prevista em `CLAUDE.md:270-272`. O intervalo entre A e B em produção permanece [nao verificado].

## 5. Ordem de volta e sombra

**Reverter B, provar a troca dos workers, depois avaliar a volta de A.** A ordem preserva as dependências de publicação descritas em `bin/deploy.sh:330-351`.

Reverter somente B deixa:

- Cadastro, marcas ativas e inativas, autoria, motivos e trilha. (`app/folha/models.py:77-102`, `app/folha/services/competencia_paga.py:94-137`).
- Cobrança pela regra anterior e marco pela evidência anterior. (`app/chamados/services/cobranca_folha.py:78`, `app/ponto/services/fechamento.py:1929`, recorte A).
- Modelo, migrat

[truncado em 20000 de 22266 caracteres]

## 23/12 14:35 · sessao ec759a68fda3 · - · - · origem=Ronald (tmux)

- A chamada solicitada deriva fechamento em memória, inclusive sob guarda, com `grava=False`. A escrita mensal e de `DiaPago` ficam em ramos excluídos pelas flags. `app/ponto/services/fechamento.py:755-766,801-818,1184-1201,1389-1506,1570-1576`.
- Há mensagens de log possíveis durante leitura, inclusive nome numa falha. O SaaS possui `RotatingFileHandler` em `/app/logs/ponto.log`. Suprimir logging no processo da sonda e usar `propagar_falha=True`. `app/ponto/services/fechamento.py:1100-1101,1272-1273,1586-1594`, `app/config/settings/saas.py:160-183`.
- O fechamento consulta células diretamente e consulta outra vez através da grade. Para o contrafactual integral, substituir somente os objetos `CelulaDia` correspondentes à ata rejulgada em memória, instrumentando temporariamente `ModelIterable.__iter__`. `app/ponto/services/fechamento.py:849-850,1304-1305`, `app/folha/export.py:329-339`, `app/escala/services/leitor_celula.py:494-518`. Execução dessa instrumentação [nao verificado].
- Comparar o gravado mensal, a leitura atual sem substituição e a leitura com substituição. O efeito isolado da ata é a diferença entre as duas leituras atuais. A soma de efeitos individuais pode divergir do efeito do grupo [nao verificado].
- Os três mapas diários de minutos devidos podem ser coletados de `por_dia_da_grade`, na chamada real do fechamento. A porta de lavratura diária escreve, portanto não deve ser chamada. `app/ponto/services/fechamento.py:1338-1342`, `app/ponto/services/dia_pago.py:380-421`. Os campos diários restantes são calculados na lavratura, sem retorno de linhas diárias pela porta mensal. `app/ponto/services/dia_pago.py:147-382`, `app/ponto/services/fechamento.py:1389-1395`.
- A comparação de rubricas emitíveis deve utilizar `eventos_do_fechamento_da_competencia`. A rubrica 8069 é desconto de atraso mais saída antecipada. Horas extras, folga, noturno e intrajornada são acréscimos. DSR reflexo é derivado no Domínio. `app/folha/export.py:388-475`.
- Pagamento efetivamente realizado, tempo de execução e quantidade atual de divergências [nao verificado].

## 23/12 14:35 · sessao 92f838ee8b28 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: colher suite inteira | onde: app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:306

## 1. Retirada dos quatro bloqueios

| Bloqueio anterior | Veredito |
|---|---|
| S2 — vigência e classificação | Retirado. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:220–241` |
| col1023 — resposta contrária à L-084 | Retirado. O arquivo termina na linha 733. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:733` |
| col879 — geometria e decisão | Retirado. `app/ponto/tests/test_o280_bateria_da_lei.py:6304` |
| col879 — montagem e controle | Retirado junto com o caso. `app/ponto/tests/test_o280_bateria_da_lei.py:6304` |

Os quatro bloqueios de conteúdo desapareceram. Os imports adicionados pelo diff têm uso nos casos restantes. Persiste uma provável sobra nominal de S2, registrada na fila 3. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:30`, `:33`, `:183`, `:229`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:305`.

A comparação independente contra a main `b83ca6726` permanece [nao verificado], pois a cópia veio sem metadados Git.

## 2. Contas refeitas pela regra

| Caso | Conta manual | Veredito |
|---|---|---|
| S1 | CLT, 6x1. 00–04 = 240; 05–08 = 180 de prorrogação. Total 420 × 60 ÷ 52,5 = **480 legais**. | Correto. `app/docs/LEIS.md:85`, `app/docs/PROMPTS.md:1937`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:192–224` |
| S4 — vínculo antigo | 12x36, CCT cadastrada, pausa 21–22. Janela noturna 22–05 = 420 × 1 = **420 legais**. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:58–72`, `:85–89` |
| S4 — vínculo novo | 6x1. 22–02 = 240; 03–05 = 120. Total 360 × 60 ÷ 52,5 = **411,428571 legais**. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:505–515` |
| Sábado | 08–12 = 240. Override sem pausa, piso legal zero. Resultado **240 minutos integrais**. | Correto. `app/docs/LEIS.md:71`, `:82`, `app/escala/models.py:6–15`, `:307–317`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:277–295` |
| col211 | 19–07 = 720. Pausa 21–22 = 60. A saída repetida de 21:02 dista dois minutos do marco, enquanto 21:00 coincide com ele. Resultado **660 minutos**. | Correto. `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1605–1626` |

## 3. Expected failures e provas

| Caso | Asserção normativa | Gêmeo de hoje |
|---|---|---|
| S1 | 420 minutos de relógio | 240 de relógio e 274,285714 legais. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:234–241` |
| S4 | 420 legais no plantão antigo | 480 legais no plantão antigo; ambos exigem 411,428571 no novo. `app/ponto/tests/test_inventario_escala.py:535–542` |
| Sábado | `(0, 0, 0, 240)` | `(0, 60, 0, 240)`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:300–310` |

Os três gêmeos executam os mesmos auxiliares, incluindo cadastro, consultas e asserções intermediárias. A divergência está nas asserções normativas. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:234–241`, `app/ponto/tests/test_inventario_escala.py:518–542`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:302–310`.

O recorte fornecido terminou com 320 testes, 15 skips, 16 expected failures e `rc=0`. Os tracebacks individuais e a vinculação independente da execução ao hash desta cópia permanecem [nao verificado]. `x_3_recorte.txt:1–2`. [nao verificado]

**col211:** o mutante MA derrubou precisamente o teste novo, com uma única falha em 53 testes. Isso demonstra sensibilidade à mutação. O valor efetivo produzido pelo mutante nesta volta permanece [nao verificado]. `x_3_recorte.txt:3`. [nao verificado]

## 4. Relógio, cadastro e regressões

- **Relógio:** congelado nos quatro casos, com datas explícitas. `app/ponto/tests/test_bateria_lavratura.py:1604`, `app/ponto/tests/test_inventario_escala.py:25`, `:494`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182`.
- **Cadastro:** nomes de fixture e registros criados pelos próprios testes. A origem fictícia dos identificadores numéricos e sua eventual correspondência com pessoas reais permanecem [nao verificado]. `app/ponto/tests/test_inventario_escala.py:503`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:203`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:274`, `app/ponto/tests/test_bateria_lavratura.py:454`.
- **Regressões:** nenhuma demonstrada pelo recorte fornecido. Suíte inteira [nao verificado]. `x_3_recorte.txt:2`. [nao verificado]

## 5. Fila

1. **col211 — alcance da referência.** A LEI-PAR-ANINHADO trata de pausa interna completa. A fixture cobre uma saída repetida dentro da pausa externa. O número 660 encontra respaldo no corte de preferência pelo marco. `app/docs/PROMPTS.md:2003`, `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1614`.

2. **Sábado — vizinho concorrente.** O teste antigo exige 60 minutos para override fixo vazio. A futura correção do leitor datado precisará alinhar esse contrato ao gabarito normativo novo. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:204–205`, `:310`.

3. **Sobra nominal de S2.** A classe `NoturnoProrrogadoEIntraMistaTest` conserva a expressão `IntraMista` embora seus métodos cubram somente S1. A origem exata desse nome na volta anterior permanece [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:183–241`.

**Veredito:** liberado pelo conteúdo dos quatro casos. Resultado da suíte inteira [nao verificado]. [nao verificado]

## 23/12 14:35 · sessao 31fa66840ae5 · - · - · origem=Ronald (tmux)

- Acervo histórico de 61 atas, 55 entregues e 6 trancadas, com `!` próprio. Quantidade atual [nao verificado]. `app/docs/BACKLOG.md:947`.
- K6 verifica TXT vigente e não invalidado. K4 verifica tranca ainda viva. Conservar os dois indicadores, inclusive quando ambos forem verdadeiros. `app/folha/export.py:670-708`, `app/ponto/services/fechamento.py:1857-1864`.
- Entregue vai à Pauta DP por lista fechada, com gravado e devido. A porta de retificação individual exige staff, motivo, trilha e material para TXT retificador. A guarda da 09 permanece. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:5-32`, `app/ponto/portas/regen_exportada.py:2-27,93-104`, `app/ponto/services/fechamento.py:30-53`.
- Trancada tem porta de reabertura com autorização, motivo e trilha, devolvendo aprovados a aberto. `app/ponto/views.py:1547-1576`, `app/ponto/services/fechamento.py:1816-1836`.
- Diferença positiva devido menos gravado em HE, adicional noturno, intra, folga trabalhada ou abono indica crédito a menos no gravado. Em falta e atraso/saída antecipada, indica desconto a menos. Diferença negativa inverte o sentido. Abono é hora paga sem trabalho. Falta no TXT é em dias, e 8069 soma atraso e antecipada. DSR reflexo é calculado pelo Domínio. `app/folha/export.py:400-475,215-221,853-857`, `app/ponto/models.py:330-356`. Pagamento efetivo [nao verificado].
- Separar deriva anterior comparando gravado, devido atual sem intervenção e devido com apenas a ata contrafactual. O comando de pauta documenta que diferença gravado/devido pode conter deriva anterior. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:20-21`, `app/ponto/management/commands/celula_veredito_velho.py:53-57`.
- Usar `veredito_que_a_lavra_escreve` e `celula_como_o_julgamento_deixa`, funções puras que respeitam decisão humana e produzem cópia em memória. `lavrar_veredito(save=False)` pode escrever auditoria. `app/ponto/portas/celula.py:1633-1670,1730-1742,1779-1790`, `app/core/observ.py:137-152`.
- Ronald decide com `!`. `CLAUDE.md:193-196`, `app/docs/BACKLOG.md:947`.

## 23/12 14:35 · sessao bf031801ff60 · - · - · origem=Ronald (tmux)

- A cobertura vencedora deve ser consultada duas vezes, para folha e para cobrança. A primeira exige aprovação, a segunda aceita ausência não rejeitada. O desempate é pelo lançamento mais recente. `app/ponto/turnos.py:2604-2613,2631-2653`
- O juiz `ausencia_explica_o_dia_inteiro` responde sobre cobertura integral. `_coberto_por_ausencia` também silencia cobrança de parcial sem período, encaminhando o cadastro ao DP. `app/ponto/turnos.py:2807-2814`, `app/chamados/services/materializacao.py:60-87`
- O veredito atual pode ser obtido pelo cartório com `apply_=False, forcar=True`, capturando em memória a ata e o par produzido por `veredito_que_a_lavra_escreve`. A execução deve abranger toda a janela do colaborador para preservar a geometria dos turnos. `app/ponto/services/cartorio.py:69-89,1015-1039,1811-1816`
- A projeção da ata pode usar `celula_como_o_julgamento_deixa`, cuja implementação copia a célula em memória e preserva a decisão humana. `app/ponto/portas/celula.py:1633-1669`
- O ramo sem adesão só calcula o veredito dentro de `apply_`. A ausência de captura nesse ramo requer `NAO_SEI`. `app/ponto/services/cartorio.py:1513-1570`
- A quantidade atual de atas atingidas permanece [nao verificado]. O ponto de partida documentado é 61. `app/docs/BACKLOG.md:947`

## 23/12 14:34 · sessao 751b18a1e9f8 · - · - · origem=Ronald (tmux)

Foram identificados 144 scripts de host, enumerados pelo glob de `bin/suite_impacto_host.sh:20`. A bateria interrompe no primeiro selo reprovado (`:67`).

O vermelho confirmado é `test_import_tardio_contra_o_ar.sh:24-30`. O inventário pessoal foi corrigido em `bin/sombra_regras_pessoais.py:107`. Os demais selos relevantes e suas previsões foram encaminhados ao agente principal. A execução integral permanece [nao verificado].

Há incompatibilidades potenciais adicionais durante B que escapam à comparação de nomes do importador (`bin/import_tardio_contra_o_ar.py:197-203`):

- Assinatura nova `excluidos=` em `app/chamados/views_cobrar.py:36,104`.
- Chave nova `holerite_publicado` em `app/ponto/management/commands/materializar_turnos.py:41`.
- `p.excluidos.map` no template novo contra resposta de view residente antiga, em `app/templates/chamados/painel_gestao.html:70`.

A incidência dessas misturas em produção permanece [nao verificado].

## 23/12 14:34 · sessao 50cc1f749d9e · - · - · origem=Ronald (tmux)

Partição de 25 arquivos entregue ao agente principal. Os mapas podem acompanhar A, pois `app/core/management/commands/gerar_diagrama.py:712–716` declara que os leitores efetivos saem na saída do comando, fora do mapa commitado.

Há uma dependência adicional entre os consumidores de B. `app/templates/chamados/painel_gestao.html:70` exige `p.excluidos`, `app/chamados/views_cobrar.py:104` exige o argumento `excluidos` e `app/ponto/management/commands/materializar_turnos.py:41` exige `holerite_publicado`. A publicação de contratos aditivos em A, mantendo a semântica anterior de cobrança e pagamento, permite preservar a interface visível e obter a árvore final idêntica a x4.

A passagem efetiva dos selos, das suites intermediárias e das misturas permanece [nao verificado].

## 23/12 14:33 · sessao 3d3a26933367 · - · - · origem=Ronald (tmux)

**Mesma classe: sim. Dois pousos: cabe**, como publicação ordenada da mesma entrega.

- Ambos os laudos classificam a reprovação como `ACHADO`. O primeiro identifica “regressao criada por esta volta, com produtor em producao”. O segundo identifica “a FORMA DE POUSAR”. Ambos são regressões em portões obrigatórios introduzidas pela entrega, com causas imediatas distintas. (x_1, x_2, `CLAUDE.md:166-170`).
- O teto permanece uma volta e uma leitura. A divisão de publicação cabe na decisão técnica por dependência, prevista na PARADA 5. Uma construção adicional que altere o desenho excederia o teto. (`CLAUDE.md:231-235`, `:277-281`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`, `app/docs/RELATO.md:1536`).
- P14 estabeleceu “mi7 em dois pousos pelo deploy existente (fornecedores compativeis, depois consumidores)”. Ronald posteriormente confirmou o pouso daquele caso. A precedência técnica existe, sem constituir dispensa geral de teto. (`app/docs/RELATO.md:1063-1064`, `:2384`, `:2424`, `:2431`, `app/docs/CORTES.md:979-980`).
- Cada árvore requer sua aprovação independente e suite verde. O B3 de ACHADO admite a aprovação de novo opus final com `ERRO-BOBO` no handback. (`.claude/skills/paradas-e-avais/SKILL.md:20-28`, `CLAUDE.md:175-178`).
- O menor caminho é publicar fornecedores antes dos consumidores. O próprio checador determina “A CURA, quando ele acusa, e uma so: `bin/deploy.sh`. Nao se ‘ajusta o selo’.” (`bin/import_tardio_contra_o_ar.py:20,215`).
- Entre pousos, cabe aviso simples ao DP/admin sobre a marca registrada ainda sem efeito na cobrança. A conclusão de B depende da troca comprovada dos workers, mesmo no mesmo dia. (`CLAUDE.md:270-272`, `bin/deploy.sh:330-351`, `app/folha/admin.py:49-56`).
- Há incompatibilidades de mistura além dos imports. A assinatura `excluidos`, as novas chaves JSON e `holerite_publicado` devem preceder seus consumidores. (`app/chamados/services/cobranca_folha.py:39`, `app/chamados/views_cobrar.py:36,104,112`, `app/templates/chamados/painel_gestao.html:70`, `app/ponto/management/commands/materializar_turnos.py:41`, `app/ponto/services/fechamento.py:1937`). Prova executada [nao verificado].
- Reverter B preserva cadastro, marcas e inventário. Reverter também A preserva a tabela física pela migration, mas retira modelo e inventário. Manter `TEXTO` sem modelo também falha. Isentar colunas de texto livre pode silenciar o selo e deixar motivos crus. A reversão integral segura permanece [nao verificado]. (`app/folha/migrations/0014_competenciapagaforadosistema.py:46-49`, `bin/inventario_pessoal_dos_modelos.py:52-60`, `bin/sombra_selo_pessoal.py:24-36,74-80`, `bin/sombra_mascara_pessoal.py:44-64`).

## 23/12 14:32 · sessao 10cc82941b0b · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: concluir inteira_k1r7, medir sombra, conferir 09, rodar selos de host e smoke da cobrança | onde: app/folha/services/competencia_paga.py:23

Os mecanismos dos quatro bloqueios anteriores foram retirados. A marca altera a cobrança e o marco de pagamento. As portas do dia e da HE voltaram às autoridades K6 e K9. `app/folha/export.py:732`, `app/chamados/services/vigia_fio.py:852`.

A cópia não contém metadados Git. A identidade dos hashes e a igualdade byte a byte contra a main estão **[nao verificado]**. A comparação abaixo usa x_1, x_3 e o código presente.

## 1. Lista fechada

O censo de produção encontrou estes consumidores.

| Consumidor | Uso | Onde |
|---|---|---|
| K10 individual e lote | Consulta marca ativa e TXT | `app/folha/services/competencia_paga.py:23-63` |
| Cobrança | Exclui chamado com motivo e destino | `app/chamados/services/cobranca_folha.py:78-82` |
| Cobrança individual e massa | Consulta a mesma regra antes do push | `app/chamados/views_cobrar.py:36,104` |
| Marcos | Expõe pagamento e sua fonte | `app/ponto/services/fechamento.py:1920-1937` |
| Admin | Cadastro e desfazimento | `app/folha/admin.py:49-56` |
| Pré-fechamento | Imprime marco e violações | `app/folha/management/commands/pre_fechamento.py:74-76` |

Dois consumidores indiretos merecem atenção. A guarda financeira lê exclusivamente `exportada`. A materialização lê `exportada` e `holerite_publicado`. A marca isolada não altera esses predicados. `app/ponto/services/fechamento.py:1902,1926`, `app/ponto/management/commands/materializar_turnos.py:39-42`.

**Lista de produção apresentada em x_1**, integralmente contida na autorização de x_2:

```text
app/chamados/services/cobranca_folha.py
app/chamados/views_cobrar.py
app/core/censo_escritas.py
app/core/juizes.py
app/core/portas.py
app/folha/admin.py
app/folha/migrations/0014_competenciapagaforadosistema.py
app/folha/models.py
app/folha/services/competencia_paga.py
app/ponto/services/fechamento.py
app/ponto/management/commands/materializar_turnos.py
app/templates/chamados/painel_gestao.html
```

A confirmação independente da lista contra `b83ca672` está [nao verificado].

A alteração adicional de inventário está presente na cópia, cobrindo os dois motivos livres. `bin/sombra_regras_pessoais.py:107`.

## 2. B1 a B4

| Bloqueio anterior | Caminho atual | Resultado |
|---|---|---|
| B1 — Folga gravada sem correção da célula | Cartão → validação → declaração pelo K6 → `lancar_folga` → regeneração pelo K9 → fechamento da pergunta | Resolvido. `app/chamados/views.py:534`, `app/ponto/services/declarar_dia.py:116,221`, `app/escala/folgas.py:534-536`, `app/folha/export.py:732-742`, `app/chamados/services/validacao.py:598-606` |
| B2 — HE atravessando a marcação | Consumidor → `decidir_eventos` → `recusar_ponta_pequena` → composição de entrega pelo K6 | Resolvido. A marca deixou de ser condição da decisão. `app/chamados/reconciliador.py:1718`, `app/ponto/portas/he.py:386-397`, `app/chamados/services/vigia_fio.py:852-861` |
| B3 — Regeneração após conclusão da marca | Signal de vigência → regeneração → competências exportadas → K9 → escrita da célula | Resolvido. A marca deixou de integrar `_exp`. `app/escala/signals.py:69-75`, `app/ponto/management/commands/gerar_celulas.py:182`, `app/ponto/portas/celula.py:254,354-375` |
| B4 — Evento consumido sem oportunidade de decisão após desfazer | Ponta pequena → K6 → decisão → baixa do evento | Resolvido. A marca deixou de provocar o descarte da oportunidade. `app/ponto/services/ponta_pequena.py:58-59,94-106`, `app/chamados/reconciliador.py:1718,1732` |

Os demais caminhos conferidos também recuperaram a fronteira da entrega:

- Cartório, fábrica e emissão de perguntas leem a composição K6. `app/ponto/services/cartorio.py:1431`, `app/chamados/services/fabrica_da_celula.py:233`, `app/chamados/services/disputa_emissao.py:1231,2150`.
- Abandono provisório consulta K6. `app/ponto/management/commands/marcar_abandono_provisorio.py:99`.
- Retrato da HE anterior consulta K6, compartilhado pela central, pelo cadastro e pela pauta de folga. `app/ponto/services/he_pendente_lavrado.py:344`, `app/ponto/services/gestao_he.py:477`, `app/escala/services/cadastro_realidade.py:633`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:96`.
- Tarefa administrativa consulta K6 com as exportações carregadas. `app/chamados/services/tarefa_do_dia.py:612-639,743`.

## 3. Competência sem marca

`empresas_exportadas_no_escopo` conserva as quatro populações de consulta, inclusive conjuntos explícitos vazios, e retorna empresas pelo campo `exportada`. `app/ponto/services/fechamento.py:1880-1902`.

| Sítio | Resultado |
|---|---|
| Cobrança em massa | Preserva exclusão por TXT vigente e ausência de data. `app/chamados/services/cobranca_folha.py:65-82` |
| Cobrança individual | Passa a excluir TXT vigente. Sem data continua podendo cobrar. Diferença prevista pela integração da cobrança. `app/chamados/views_cobrar.py:36-52` |
| `anotar_vigencia` | O modo padrão conserva a consulta ao acervo e o desempate por `(gerado_em, pk)`. O modo completo usa as mesmas linhas entregues ao K6. `app/folha/models.py:233-259` |
| Marcos | TXT sozinho passa a indicar pagamento. Holerite sozinho permanece evidência individual. `app/ponto/services/fechamento.py:1926-1937` |
| Materialização | Reproduz os impedimentos anteriores por TXT e holerite publicado. `app/ponto/management/commands/materializar_turnos.py:37-48` |
| Censo de escritas | Reconhece gravações de ModelAdmin e preserva a inferência anterior das demais escritas. `app/core/censo_escritas.py:465-468,589-627` |

A 09 conserva a guarda condicionada à exportação, com reconfirmação antes da escrita. A 10 continua fora dela. `app/ponto/services/fechamento.py:39-53,1124-1148,1959-1963`.

Os controles da 10 marcada exigem recálculo efetivo e mudança das horas gravadas de 123 para zero. `app/folha/tests/test_competencia_paga_lote2.py:106-117`.

## 4. Marca ativa sem TXT e desfazimento

A cobrança individual retorna recusa com motivo `paga_fora` e destino DP antes do push. O lote exclui o chamado antes de formar o conjunto de colaboradores a cobrar. `app/chamados/views_cobrar.py:34-41,100-112`.

O marco devolve `paga=True`, `exportada=False` e `fonte_pagamento='paga_fora_do_sistema'`. `app/ponto/services/fechamento.py:1920-1937`.

Desfazer preserva a linha histórica, inativa a marca e restaura a elegibilidade da cobrança, sujeita às condições ordinárias. Os três testes HTTP verificam prévia, massa e individual após desfazer. `app/folha/services/competencia_paga.py:116-137`, `app/folha/tests/test_consumidores_competencia_paga.py:717-758`.

**FILA 1 — Marco visual parcialmente integrado.** A prévia identifica pagamento externo, e o admin apresenta o cadastro. O censo encontrou o marco consolidado sendo exibido pelo comando `pre_fechamento`, sem consumidor identificado nas telas de relatórios. A distinção visual completa entre paga e exportada permanece por demonstrar. `app/templates/chamados/painel_gestao.html:69-74`, `app/folha/admin.py:14-18`, `app/folha/management/commands/pre_fechamento.py:74-76`.

## 5. K10 individual e lote

O individual delega integralmente ao lote de uma tripla. `_tripla` normaliza objeto Empresa, identificador numérico e texto numérico. `app/folha/services/competencia_paga.py:23-27,66-68`.

| Caso | Fonte |
|---|---|
| Empresa `None` ou inexistente | `None` |
| TXT vigente | `exportacao` |
| TXT revogado, sem marca ativa | `None` |
| Marca ativa sem TXT vigente | `paga_fora_do_sistema` |
| Marca inativa sem TXT vigente | `None` |
| TXT vigente e marca ativa | `exportacao` |

As respostas decorrem de `app/folha/services/competencia_paga.py:38-63` e `app/folha/export.py:694-708`.

**FILA 2 — Corrida na cobrança.** Há uma resposta composta de duas consultas. Considere TXT vigente e ausência de marca na primeira consulta. Entre consultas, registra-se a marca e revoga-se o TXT. O K10 pode responder competência aberta, embora sempre tenha existido uma das evidências de pagamento. Além disso, uma marcação posterior à seleção pode deixar passar um push já selecionado. Os produtores são as duas portas de cobrança. `app/folha/services/competencia_paga.py:46-62`, `app/chamados/views_cobrar.py:36-63,100-146`.

O teste de substituição concorrente de TXT cobre a eleição sobre o acervo já lido. A alternância concorrente entre as duas fontes de pagamento permanece sem prova de teste. `app/folha/tests/test_competencia_ja_paga.py:86-106,150-156`.

## 6. Migration

- A reversão de estado preserva fisicamente tabela e histórico. A reaplicação verifica colunas, índice parcial válido e chaves estrangeiras. `app/folha/migrations/0014_competenciapagaforadosistema.py:10-49`.
- A restrição única parcial garante uma marca ativa por empresa, mês e ano. `app/folha/migrations/0014_competenciapagaforadosistema.py:88-92`.
- A criação é de tabela nova. Existem referências à Empresa e ao usuário. Duração e bloqueios efetivos em produção [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:59-83`.
- A dependência aponta para a 0013 presente na cópia e para o modelo de usuário configurado. Compatibilidade independente com o hash da main [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:53-56`.

Há testes da ida, volta, reaplicação e rejeição de estrutura incompleta. `app/folha/tests/test_competencia_ja_paga.py:444-532`, `app/folha/tests/test_competencia_paga_lote2.py:117-141`.

## 7. Admin e trilha

- Permissão de alteração exige permissão do ModelAdmin e marca ativa. `app/folha/admin.py:34-35`.
- Motivo obrigatório no formulário e novamente na porta. `app/folha/admin.py:8-9`, `app/folha/services/competencia_paga.py:71-75`.
- Exclusão pela tela recusada. Campos históricos protegidos contra alteração direta. `app/folha/admin.py:19-38`.
- Outro administrador autorizado pode desfazer a marca. O teste faz precisamente esse ato e verifica que os campos de empresa, mês e ano enviados indevidamente são ignorados. `app/folha/tests/test_competencia_ja_paga.py:253-279`.
- Marcação e desfazimento são transacionais, serializados pela Empresa, com auditoria estrita e fotografia do antes/depois. `app/folha/services/competencia_paga.py:93-137`, `app/core/observ.py:98-110,152`.

A falha simulada da auditoria exige rollback integral de ambos os atos. `app/folha/tests/test_competencia_ja_paga.py:426-440`.

## 8. Testes e mutantes [nao verificado]

Os dois dublês corrigidos preservam suas provas:

- **E4 backfill.** A assinatura aceita `exportacoes=` e repassa ao K6 real. Permanecem as asserções de entrega visível após reversão, recusa integral e preservação do TXT, mensal e estado. `app/chamados/tests/test_e4_backfill.py:214-219,250-270`.
- **Feriado C11N.** O dublê repassa `exportacoes=` e continua registrando a resposta do K6. As asserções exigem consulta antes do update e ausência de update quando entregue. `app/ponto/tests/test_feriado_guarda_c11n.py:221-239`.

**FILA 3 — Asserção antiga perdeu força.** `test_MORDE_a_maquina_em_ordem_nao_tem_violacao` passou a esperar `marco='paga'` mesmo depois de trancar. Isso é coerente com a nova precedência, mas deixou de provar que `m['trancada']` efetivamente passou a verdadeiro na competência exportada. O produtor é a composição dos marcos. `app/ponto/tests/test_marco_da_competencia.py:53-61`, `app/ponto/services/fechamento.py:1927-1930`.

### Mutantes

O x_5 relata 12 mutantes mortos. A execução independente está [nao verificado]. As asserções correspondentes existem:

| Mutante | Testemunha da mordida |
|---|---|
| M1 — K9 lê marca | `app/folha/tests/test_competencia_ja_paga.py:196-200` |
| M2 — Composição compartilhada | `app/folha/tests/test_consumidores_competencia_paga.py:608,760-798` |
| M3 — Ponta pequena | `app/folha/tests/test_consumidores_competencia_paga.py:200,290` |
| M4 — Porta HE | `app/folha/tests/test_consumidores_competencia_paga.py:223-252` |
| M5 — Abandono | `app/folha/tests/test_consumidores_competencia_paga.py:332-354` |
| M6 — Materialização | `app/folha/tests/test_consumidores_competencia_paga.py:644-675` |
| M7 — Retrato HE | `app/folha/tests/test_consumidores_competencia_paga.py:135-190` |
| M8 — Tarefa do dia | `app/folha/tests/test_consumidores_competencia_paga.py:799-831` |
| M9 — Cobrança | `app/folha/tests/test_consumidores_competencia_paga.py:707-758` |
| M10 — Marco visual | `app/ponto/tests/test_marco_da_competencia.py:84-95` |
| M11 — K10 individual separado | `app/folha/tests/test_competencia_ja_paga.py:103-148` |
| M12 — K10 individual ignora marca | `app/folha/tests/test_competencia_ja_paga.py:282-306` |

M2 e M4 também registraram erros, acompanhados de falhas de asserção pertinentes. A causa exata dos erros e a correspondência de cada traceback estão [nao verificado].

O material apresentado ainda não demonstra testes de permissões com funcionários comuns, transações concorrentes reais de marcação/desfazimento e renderização da lista de exclusões em navegador. [nao verificado] [nao verificado]

## 9. Prévia da cobrança

- O escape está correto pelo caminho `hxConfirm` → `hxConfirmar` → `textContent`. `app/templates/chamados/painel_gestao.html:75`, `app/templates/core/_dialogo.html:190,223-226`.
- Zero excluídos produz lista vazia, sem cabeçalho adicional. `app/templates/chamados/painel_gestao.html:70-74`.
- Centenas de exclusões têm texto rolável com altura máxima de `60vh` e quebra de palavras. `app/templates/chamados/painel_gestao.html:39`.

**Smoke de clique necessário**, incluindo celular, zero exclusões, centenas de exclusões e cancelamento. Comportamento efetivo no navegador [nao verificado].

## 10. Órfãos, mapas e corte da 10

**FILA 4 — Mapa detalhado e prosa desatualizados.** K10 está corretamente registrado e consta dos mapas gerais de juízes. O mapa detalhado da bolha folha ainda omite sua inscrição. Há também comentário atribuindo o marco `paga` ao holerite, e o retorno documentado de `marcos_da_competencia` omite os dois campos novos. `app/core/juizes.py:189,364-367`, `app/docs/MAPA-JUIZES.md:130`, `app/docs/MAPA/folha.md:5-18`, `app/ponto/management/commands/passivo_disputa_retro.py:37`, `app/ponto/services/fechamento.py:1906`.

A função `marco_da_competencia` permanece sem chamador de produção identificado no censo. Sua utilização nos testes continua presente. `app/ponto/services/fechamento.py:1946-1948`, `app/ponto/tests/test_marco_da_competencia.py:58`.

O registro literal do nascimento do K10 já consta em CORTES. `app/docs/CORTES.md:697`.

**FILA 5 — Diferença devido × pago externo.** O corte da 10 determina o destino DP. O produtor existente da pauta comparativa exclui competências sem TXT vigente. Os valores efetivamente pagos externamente e outro produtor dessa lista estão [nao verificado]. `app/docs/PROMPTS.md:2967`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-137`.

## Próximo

Conforme os dados fornecidos, a inteira_k1r6 terminou com 21.608 testes e zero vermelhos, o recorte teve zero mutantes vivos e o inventário passou após a inclusão dos dois campos. A execução independente e o resultado final da inteira_k1r7 estão [nao verificado]. [nao verificado]

Restam a certificação da junção que pousa, a sombra antes/depois/desfazimento, a comparação com 1.134 chamados e 620 colaboradores, a integridade da 09 e os selos de host. [nao verificado]

Parecer entregue em somente leitura, sem criação de `r.md`.

## 23/12 14:30 · sessao 19aed042076c · JUSTIFICATIVA-PAGA-O-PERIODO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda em 4 partes e medir a classe | onde: app/ponto/services/dia_pago.py:386-421

## 1. O que o código paga hoje

**O corte de 14/11 continua válido. O fechamento não aplica a conta da justificativa aprovada.** A condição para abonar permanece ligada ao tipo `ausencia`, enquanto a justificativa conserva o tipo `trabalho`. (`app/docs/CORTES.md:693`, `app/escala/utils.py:1386-1391`, `app/ponto/services/dia_pago.py:408-421`)

### Caminho do cadastro ao pagamento

| Etapa | Comportamento atual | Fonte |
|---|---|---|
| Aprovação | Com entrada vinculada e saída informada, pode criar a batida de saída. Nos demais casos, aprova a justificativa e invalida o fechamento. | `app/ponto/services/justificativa.py:385-455` |
| Grade | Dispensa os marcos faltantes e marca o dia como justificado, conservando `tipo_dia='trabalho'`. | `app/escala/utils.py:1386-1391` |
| Ata | Carimba os marcos dispensados por justificativa. | `app/ponto/services/cartorio.py:881-894` |
| Efeito da ausência | Inclui todas as justificativas aprovadas em `justificadas`. O crédito parcial soma somente registros de `Ausencia`. | `app/ponto/services/efeito_ausencia.py:40-65` |
| Fechamento | Monta seu próprio conjunto `datas_justificadas` e o entrega ao motor. | `app/ponto/services/fechamento.py:913-978` |
| Motor | Abona o previsto inteiro quando o dia obrigatório justificado carece de período normal trabalhado. Com período normal, o abono é zero. | `app/ponto/motor_calculo_v2.py:3023-3050` |
| DSR | Exclui as datas justificadas da lista de faltas injustificadas. | `app/ponto/motor_calculo_v2.py:3028-3036,3918-3924` |
| Fechamento financeiro | Chama `por_dia_da_grade` e soma seu mapa de abono. | `app/ponto/services/fechamento.py:1338-1342` |
| DiaPago | Recebe o mesmo mapa de abono do fechamento, em minutos. | `app/ponto/services/fechamento.py:1470-1496`, `app/ponto/services/dia_pago.py:303-310` |
| Espelho | Inicialmente lê o abono do motor. Depois aplica os totais do fechamento ou da lavratura, quando disponíveis. | `app/ponto/services/espelho.py:1353-1379`, `app/relatorios/cartao_pela_celula.py:354-386` |

### As três situações

Para dia de trabalho com justificativa aprovada, sem ausência abonada coexistente:

| Realizado | Motor, considerando seus períodos normais | Fechamento e DiaPago | Lei de 14/11 |
|---|---:|---:|---:|
| Zero | Previsto inteiro, se obrigatório e sem período normal | 0 | Previsto inteiro |
| 300 de 480 | 0, havendo período normal | 0 | 180 |
| 480 ou mais de 480 | 0, havendo período normal | 0 | 0 |

Fontes da tabela: `app/ponto/motor_calculo_v2.py:3023-3050`, `app/ponto/services/dia_pago.py:408-421`, `app/docs/CORTES.md:693`.

A distinção entre realizado da grade e períodos normais do motor importa. A divergência entre essas duas entradas em batida aberta já consta como K2. (`app/docs/BACKLOG.md:3508`)

**Descontos:** a falta financeira tem autoridade própria em `minutos_de_falta_por_dia`. A justificativa, isoladamente, também não entra na guarda que zera a pontualidade por ausência de dia inteiro. Podem coexistir atraso ou saída antecipada. (`app/folha/export.py:125-143`, `app/ponto/services/fechamento.py:1279-1288`, `app/ponto/motor_calculo_v2.py:1244-1266`)

### Controle col1004, 27/10

O HJ-093 registra a JUST 3331, `esqueci_saida`, sem saída informada, realizado zero e três marcos dispensados. (`app/docs/BACKLOG.md:816`)

- Pela lei, deve receber o previsto inteiro. (`app/docs/CORTES.md:693`)
- Se a ata conserva `tipo_dia='trabalho'`, recebe zero abono pelo fechamento. (`app/ponto/services/dia_pago.py:408-421`)
- Valor exato do previsto, abono lavrado e entrega dessa competência: [nao verificado].

### Existe corte posterior que mudou a conta?

Não encontrei alteração posterior da fórmula nos quatro documentos solicitados.

- Em 14/11, às 21:4x, o aval reafirma `max(0, previsto - trabalhado)` e a porta de HE existente. (`app/docs/PROMPTS.md:2312`)
- Em 15/11, há aval de desenho, com declaração de nenhuma lei nova. (`app/docs/PROMPTS.md:2315`)
- Em 16/11, a obra reabre pela medição. (`app/docs/CORTES.md:709`)
- O BACKLOG conserva a fórmula e exige a medição pela função real antes do pedido de `!`. (`app/docs/BACKLOG.md:791,2570`)
- A lei permanece registrada em `app/docs/LEIS.md:442`.

## 2. Sonda

A sonda usa uma chamada de `autoridade_do_periodo` por colaborador e competência, aproveitando suas células na grade. O abono vem da função que alimenta o fechamento, `por_dia_da_grade`. O trabalhado vem do realizado bruto da grade, pois o mapa financeiro limita o realizado ao previsto. (`app/ponto/services/espelho.py:1262-1264`, `app/escala/services/leitor_celula.py:494-518`, `app/ponto/services/dia_pago.py:386-421`)

O realizado da grade soma os turnos do dia, inclusive os pares fechados de turno aberto. (`app/ponto/turnos.py:690-754`, `app/escala/utils.py:2233-2249`)

A comparação diária mede o abono que o código calcula hoje e apresenta também as rubricas lavradas em `DiaPago`, quando existentes. A competência entregue é julgada por `competencia_entregue`. (`app/ponto/services/dia_pago.py:303-310`, `app/folha/export.py:670-708`)

```python
import signal
from collections import Counter, defaultdict
from datetime import date, timedelta

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.services.leitor_celula import grade_da_celula
from folha.export import (
    competencia_entregue,
    minutos_de_falta_por_dia,
)
from ponto.models import DiaPago, Justificativa
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import janela_fechamento, periodo_apuracao
from ponto.services.credito_parcial import (
    abater_no_proprio_dia,
    atraso_por_dia,
    creditos_por_dia,
)
from ponto.services.dia_pago import por_dia_da_grade
from ponto.services.espelho import autoridade_do_periodo


PARTE = 0
ANO = 2026
MESES = (10, 11, 12)
CONTROLE = (1004, date(2026, 10, 27))
PRAZO = 60

assert PARTE in range(4)


class PrazoExcedido(BaseException):
    pass


def prazo(signum, frame):
    raise PrazoExcedido()


cont = defaultdict(Counter)
pessoas = defaultdict(set)
afetados = defaultdict(set)
afetados_entregues = defaultdict(set)
pessoas_nao_sei = defaultdict(set)
pendentes = {}
grupos = defaultdict(lambda: defaultdict(list))
janelas = {}
entregues = {}

universo_pronto = False
controle_encontrado = False
incompleta = False


def emitir_nao_sei(chave, motivo):
    mes, cid, dia = chave
    dados = pendentes.pop(chave)
    cont[mes]["dias_nao_sei"] += 1
    pessoas_nao_sei[mes].add(cid)

    rotulo = "CONTROLE NAO_SEI" if (cid, dia) == CONTROLE else "NAO_SEI"
    print(rotulo, dados, "motivo", motivo, flush=True)


signal.signal(signal.SIGALRM, prazo)
signal.alarm(PRAZO)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as c:
                c.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                c.execute("SET LOCAL statement_timeout = '12000ms'")

            # Envelope máximo dos cortes de empresa (janelas.py:22-33).
            ini0 = periodo_apuracao(10, ANO, 2)[0]
            fim0 = periodo_apuracao(12, ANO, 28)[1]

            # Somente Justificativa aprovada. Uma carga inicial.
            linhas = [
                (cid, dia, tipo, saida is not None)
                for cid, dia, tipo, saida in
                Justificativa.objects.filter(
                    status="aprovada",
                    data_turno__range=(ini0, fim0),
                ).order_by().values_list(
                    "colaborador_id",
                    "data_turno",
                    "tipo",
                    "saida_informada",
                )
                if cid % 4 == PARTE
            ]

            ids = {cid for cid, _, _, _ in linhas}
            colabs = {
                col.pk: col
                for col in Colaborador.objects.filter(
                    pk__in=ids
                ).select_related("empresa")
            }

            # Competência pela empresa, nunca pelo mês civil do dia.
            for cid, dia, tipo, tem_saida in linhas:
                col = colabs[cid]

                for mes in MESES:
                    k = (col.empresa_id, mes)
                    if k not in janelas:
                        janelas[k] = janela_fechamento(
                            mes, ANO, col.empresa
                        )

                    ini, fim = janelas[k]
                    if not ini <= dia <= fim:
                        continue

                    grupos[cid, mes][dia].append((tipo, tem_saida))
                    cont[mes]["justificativas_lidas"] += 1
                    pessoas[mes].add(cid)

            for (cid, mes), dias in grupos.items():
                col = colabs[cid]
                for dia, justs in dias.items():
                    chave = (mes, cid, dia)
                    pendentes[chave] = dict(
                        comp=f"{mes:02d}/{ANO}",
                        col=cid,
                        empresa=col.empresa_id,
                        dia=dia.isoformat(),
                        justificativas=tuple(sorted(justs)),
                        situacao=col.situacao,
                        entregue="NAO_SEI",
                    )
                    cont[mes]["dias_universo"] += 1
                    if (cid, dia) == CONTROLE:
                        controle_encontrado = True

            universo_pronto = True

            print("PARTE", PARTE, "PESSOAS",
                  len({cid for cid, _ in grupos}), flush=True)

            for mes in MESES:
                if not pessoas[mes]:
                    cont[mes]["universo_nao_sei"] += 1
                    print("NAO_SEI", mes, "universo_vazio_na_parte",
                          flush=True)

            for (cid, mes), justs in sorted(grupos.items()):
                col = colabs[cid]
                k = (col.empresa_id, mes)
                ini, fim = janelas[k]

                try:
                    # Savepoint para recuperar erro de leitura isolado.
                    with transaction.atomic():
                        if k not in entregues:
                            entregues[k] = competencia_entregue(
                                col.empresa_id, mes, ANO
                            )

                        estado = "ENTREGUE" if entregues[k] else "ABERTA"
                        for dia in justs:
                            pendentes[mes, cid, dia]["entregue"] = estado

                        # Uma apuração real por colaborador/competência.
                        aut = autoridade_do_periodo(
                            col, ini, fim, competencia=(ANO, mes)
                        )
                        r = aut.resultado

                        # Reutiliza as células carregadas pela autoridade.
                        # leitor_celula.py:494-518.
                        cels = {
                            d: cel for (_, d), cel in aut.celulas.items()
                        }
                        grade = grade_da_celula(
                            col, ini, fim, celulas=cels
                        )
                        gd = {d["data"]: d for d in grade["dias"]}

                        # Função real usada pelo mensal e pela lavratura.
                        # dia_pago.py:386-421.
                        ab, prev_exigivel, real_limitado = por_dia_da_grade(
                            grade
                        )

                        # Descontos que o escritor do fechamento consome.
                        # fechamento.py:1181-1183,1279-1288.
                        faltas = minutos_de_falta_por_dia(col, ini, fim)
                        atrasos = atraso_por_dia(
                            r.periodos, r.dia_da_jornada
                        )
                        creditos = creditos_por_dia(col, ini, fim)

                        antecipadas = defaultdict(float)
                        trabalho_motor = defaultdict(float)

                        for p in r.periodos:
                            if p.entrada is None:
                                continue
                            d = r.dia_da_jornada[id(p)]
                            antecipadas[d] += p.minutos_saida_antecipada or 0

                        for p in periodos_do_resultado(r):
                            if p.entrada is None:
                                continue
                            d = r.dia_da_jornada[id(p)]
                            trabalho_motor[d] += p.minutos_trabalhados or 0

                        # Foto diária existente, uma consulta no recorte.
                        # Campos do modelo: ponto/models.py:328-356.
                        lavrados = {
                            x.data: x
                            for x in DiaPago.objects.filter(
                                colaborador_id=cid,
                                ano=ANO,
                                mes=mes,
                                versao="motor",
                                tipo=DiaPago.TIPO_DIA,
                                data__in=justs.keys(),
                            )
                        }

                        # A lista real de faltas do motor decide o DSR.
                        # motor_calculo_v2.py:3023-3083.
                        furos = set(r.datas_falta)
                        furos_justificados = furos.intersection(justs)
                        semanas = {
                            d - timedelta(days=d.weekday())
                            for d in furos_justificados
                        }

                        cont[mes]["semanas_dsr_total_motor"] += (
                            r.semanas_dsr_perdido
                        )
                        cont[mes]["semanas_dsr_com_furo_justificado"] += (
                            len(semanas)
                        )

                        print(
                            "DSR", mes, cid, col.empresa_id, estado,
                            "perdidas_total", r.semanas_dsr_perdido,
                            "com_furo_justificado", len(semanas),
                            "datas", sorted(furos_justificados),
                            "abono_motor_mes_min", r.horas_abono * 60,
                            flush=True,
                        )

                        for dia in sorted(justs):
                            chave = (mes, cid, dia)
                            g = gd.get(dia)
                            cel = cels.get(dia)
                            ata = (cel.ata or {}) if cel is not None else {}

                            if (
                                g is None
                                or g.get("tipo_dia") in (
                                    "sem_celula", "indefinido"
                                )
                            ):
                                emitir_nao_sei(chave, "grade_sem_resposta")
                                continue

                            tipo_dia = g.get("tipo_dia")

                            # O leitor usa or 0 para realizado ausente.
                            # Exigir fato declarado, salvo fora_vinculo,
                            # que é resposta expressa da grade.
                            if (
                                tipo_dia != "fora_vinculo"
                                and ata.get("minutos_realizados") is None
                            ):
                                emitir_nao_sei(
                                    chave, "realizado_nao_lavrado"
                                )
                                continue

                            pv = g.get("minutos_previstos")
                            real = g.get("minutos_realizados")
                            if pv is None or real is None:
                                emitir_nao_sei(
                                    chave, "minutos_sem_resposta"
                                )
                                continue

                            hoje = ab.get(dia, 0)
                            regra = max(0, pv - real)

                            atraso, _ = abater_no_proprio_dia(
                                {dia: atrasos.get(dia, 0)}, creditos
                            )
                            falta = faltas.get(dia, 0)
                            antecipada = antecipadas.get(dia, 0)

                            menos = max(0, regra - hoje)
                            mais = max(0, hoje - regra)

                            diverge = menos > 0 or mais > 0
                            desconto = falta > 0 or atraso > 0 or antecipada > 0
                            furo = dia in furos

                            cont[mes]["dias_divergentes" if diverge
                                      else "dias_iguais"] += 1

                            if diverge:
                                afetados[mes].add(cid)
                                if entregues[k]:
                                    afetados_entregues[mes].add(cid)
                                    cont[mes]["dias_divergentes_entregues"] += 1
                                cont[mes]["minutos_a_menos"] += menos
                                cont[mes]["minutos_a_mais"] += mais

                            if desconto:
                                cont[mes]["dias_com_desconto"] += 1
                            if furo:
                                cont[mes]["dias_com_furo_motor"] += 1
                            if real > pv:
                                cont[mes]["dias_com_excedente"] += 1
                                cont[mes]["minutos_excedentes"] += real - pv

                            lavra = lavrados.get(dia)
                            foto = None
                            lavra_diverge = False

                            if lavra is None:
                                cont[mes]["dias_sem_lavratura"] += 1
                            else:
                                foto = dict(
                                    abono=lavra.minutos_abonados,
                                    previsto=lavra.minutos_previstos,
                                    realizado_limitado=lavra.minutos_realizados,
                                    falta=lavra.horas_falta * 60,
                                    atraso=lavra.horas_atraso * 60,
                                    antecipada=lavra.horas_saida_antecipada * 60,
                                    furo=lavra.furo_apurado,
                                )
                                lavra_diverge = (
                                    lavra.minutos_abonados != regra
                                )
                                if lavra_diverge:
                                    cont[mes]["dias_lavrados_divergentes"] += 1

                            nominal = (cid, dia) == CONTROLE
                            if (
                                nominal or diverge or desconto or furo
                                or lavra_diverge or lavra is None
                            ):
                                dados = pendentes[chave]
                                dados.update(
                                    tipo_dia=tipo_dia,
                                    efeito_ausencia=g.get("ausencia_efeito"),
                                    isento=col.isento_ponto,
                                    marcos_dispensados_justificativa=sum(
                                        x.get("dispensada") == "justificativa"
                                        for x in ata.get("lampadas", [])
                                        if isinstance(x, dict)
                                    ),
                                    previsto=pv,
                                    previsto_exigivel=prev_exigivel.get(dia),
                                    trabalhado=real,
         

[truncado em 20000 de 28296 caracteres]

## 23/12 14:29 · sessao 6017c3575a77 · ENTRADA-LOTE2-2312 · leitura · origem=Code

RESUMO: achado | proximo: REJULGAR-61-COBPARC — medir o saldo das 61 atas e separar a lista que exige ! | onde: app/docs/BACKLOG.md:947

## Critério da entrada

A lei vigente exige medida pela função real, estratificação por causa, aproveitamento das saídas existentes, identificação da obra dona e teto escrito de voltas. Abaixo de 10 colaboradores, sem dinheiro errado exportado, cabe lista ao DP ou cadastro. (CLAUDE.md:255-288, app/docs/CORTES.md:979, app/docs/LEIS.md:124)

Os tetos abaixo são propostas de contrato. A medida atual de produção e a identidade Git da cópia estão [nao verificado].

Para as sondas de dinheiro, a porta existente é `recalcular_fechamento_mes`, com `somente_leitura=True`, `lavrar_dias_pagos=False` e `calcular_devido=True`, confrontando gravado e devido. (app/ponto/services/fechamento.py:654-682,801-806)

## 1. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

**(0) Viva como aviso.** A entrada de 13/12 classificou como saída simples. Os dois impedimentos registrados pousaram em 14/12 às 23:17. (app/docs/BACKLOG.md:833,2531,2709)

**(1) Faz parcialmente.** A criação e a edição consultam `ausencias_sobrepostas` e o juiz de precedência. As mensagens ainda omitem parte dos fatos da outra ausência, especialmente status e documento, e as ações disponíveis ao administrador. (app/ponto/turnos.py:2946-2978, app/ponto/precedencia.py:166, app/ponto/services/ausencia.py:575-605,622-644,793-824)

**(2) Medida.** Caso col298, #5209 e #5210, registrado no backlog. Sonda pelas funções acima, contando colaboradores e dias de interseção das recusas por competência. A persistência das tentativas recusadas está [nao verificado]. Colaboradores, dias e minutos afetados na frota [nao medido]. (app/docs/BACKLOG.md:833)

**(3) Saída existente.** Completar o aviso que as três portas já devolvem ao administrador através de `str(e)`, seguindo L-002. (app/ponto/views.py:2603,2852,3046, app/docs/LEIS.md:60, app/docs/CORTES.md:616)

**(4) Dependência.** O juiz de sobreposição existente responde à pergunta. Dependência funcional das seis obras vivas [nao verificado].

**(5) Apetite.** Uma volta de apresentação em `ponto/services/ausencia.py`, `ponto/views.py`, templates e teste. Sem alteração proposta no motor, gravado exportado, escala ou vínculo. (CLAUDE.md:193-195,270-281)

## 2. O148-EDITAR

**(0) Viva como complemento.** A O148 principal consta como pousada. O corte de 20/11 13:30 resolveu expressamente a edição por versão com vigência, mantendo a exigência de aval próprio de construção. (app/docs/BACKLOG.md:1614, app/docs/CORTES.md:753, app/docs/PROMPTS.md:2698)

**(1) Faz parcialmente.**

- A edição atual grava a definição no lugar e sincroniza as folgas futuras. (app/escala/folgas.py:799-899)
- O calendário ainda carece de versão com vigência e `FolgaDia` utiliza `SET_NULL` para a origem. (app/escala/models.py:1692-1720,1748)
- A lista já apresenta quantidade de usuários e quem utiliza o calendário. A caixa do vínculo apresenta somente o nome. (app/escala/views.py:519-546, app/templates/escala/folga_calendarios_lista.html:33-44, app/templates/colaboradores/partials/painel_vinculo.html:204-209)

**(2) Medida.** Em 16/11, 62 calendários tinham somente a grade de 31 dias, dos quais 32 em uso, abrangendo 37 vínculos. Essa é a medida da grade incompleta. Impacto específico da edição por versão [nao medido]. (app/docs/BACKLOG.md:839)

Sonda por `vinculos_com_calendario_no_mes`, `datas_que_o_calendario_manda` e `divergencia_foto_x_calendario`, confrontando dias materializados e minutos de DiaPago por competência. (app/escala/folgas.py:43,59,169)

**(3) Saída existente.** Aproveitar a lista de uso, a validação de cadastro e o componente de busca já utilizado em `/escala/tipos/`. Versionamento e arquivamento permanecem como saldo estrutural. (app/templates/escala/tipos_lista.html:71, app/docs/BACKLOG.md:838,3367)

**(4) Dependência.** A sincronização de calendário consome a entrada de célula e vínculo tratada por ORDEM-CADASTRO-CELULA e O121. O saldo deve entrar na fatia de calendário da O121, preservando o corte próprio da O148. (app/escala/folgas.py:833-899, app/docs/BACKLOG.md:1415-1416,2232)

**(5) Apetite.** Duas voltas propostas, versão/arquivamento e UI/busca. `escala/models.py`, migração, `folgas.py`, `views.py`, URLs, templates e testes. Exige aval próprio de construção e ! para intervenção em dados de escala ou vínculo. (app/docs/CORTES.md:753, CLAUDE.md:193-195)

## 3. CHAMADO-PRESO-CLASSE-PORTAS-2611

**(0) Viva como fatia de ESCRITOR-UNICO-DE-CHAMADO.** A dona foi reaberta para a classe de chamado preso na regeneração. (app/docs/BACKLOG.md:854-855, app/docs/PROMPTS.md:3023)

**(1) O código atual já possui caminhos de correção.** Corrigir chama validar e condiciona o sucesso ao retorno da validação. Validar relê sob trava e materializa. Resolver dia simula a operação antes de registrar as batidas. A reincidência atual dos quatro defeitos registrados em 26/11 está [nao verificado]. (app/chamados/services/acoes_disputa.py:451-476, app/chamados/services/validacao.py:708-780,872-954, app/ponto/services/veredito_celula.py:494-616)

**(2) Medidas.**

- 24/11, 11:1x — seis chamados, com Resolver dia oferecido em 1/6. (app/docs/RELATO.md:16429-16430,16437)
- 20/12 — classe de órfãs da regeneração com 54 perguntas, nove colaboradores e zero em exportada. Essa medida é da classe, separadamente dos seis casos nominais. (app/docs/BACKLOG.md:2936)

Sonda pelas funções `resolver_dia_oferecido_nas_datas`, `simular_trabalhou`, `pergunta_viva` e `estado_aplicacao_pergunta`, confrontando batidas efetivas, dia do fato e DiaPago. Minutos por competência [nao medido]. (app/colaboradores/services/calendario.py:293, app/ponto/services/veredito_celula.py:388, app/chamados/juizes.py:936, app/chamados/services/materializacao.py:983)

**(3) Saída existente.** #36687 pela decisão do administrador, #37336, #35243 e #34070 pela mesa de validação, #40589 e #40588 pela classe de regeneração. Reconfirmar as portas antes de encaminhar. (app/docs/RELATO.md:16429,16437, app/docs/BACKLOG.md:855)

**(4) Dependência.** FOLGA-TRABALHADA-RESOLVE compartilha a porta Resolver dia. ORDEM-CADASTRO-CELULA e O121 afetam regeneração e guarda de competência. (app/docs/BACKLOG.md:854,1165,1415,2232)

**(5) Apetite.** Zero voltas para a lista. Uma volta proposta dentro da dona, somente para saldo estrutural demonstrado, em `contexto.py`, `reconciliador.py`, `materializacao.py`, `validacao.py` ou `veredito_celula.py`, e selos correspondentes. Incide ! caso envolva gravado exportado ou intervenção em escala/vínculo. (app/docs/LEIS.md:65,124,143, CLAUDE.md:193-195,270-281)

## 4. FECHO-NAO-PROTESTA-UMA-UNIDADE

**(0) Absorvida e pousada.** DST-L2-JZ1 C6 e C7 pousaram em 19/11. (app/docs/BACKLOG.md:2454,2516-2517, app/docs/RELATO.md:18232)

**(1) Já faz o núcleo pedido.** Os dois fechos do cartório utilizam `rejeitar_justificativas_dos_chamados`, assim como a retratação pelo reconciliador. O escritor busca pendentes pela origem ou pelo ponteiro, respeitando a aprovação em curso. (app/ponto/services/cartorio.py:1146-1155,1877-1885, app/chamados/reconciliador.py:647-669, app/ponto/services/justificativa.py:501-532,575-620)

**(2) Medida.** Em 19/11, 37 pares medidos, com D4a/D4b igual a zero. Ensaio C3 com dinheiro zero. (app/docs/RELATO-ARQUIVO.md:44691,44648)

Sonda atual pelo cartório em leitura, `pendentes_do_vinculo` e contador D4, agrupando por competência. Colaboradores, dias e minutos atuais [nao medido]. (app/ponto/services/cartorio.py:1015, app/ponto/services/justificativa.py:501,640-660)

**(3) Saída existente.** A própria porta unificada e os selos cobrem o contrato. (app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:149,157,244,299,394)

**(4) Dependência.** O núcleo do fecho já pousou. JUSTIFICATIVA-PAGA-O-PERIODO permanece dona do efeito financeiro da justificativa. (app/docs/BACKLOG.md:2454,2570)

**(5) Apetite.** Zero voltas. Fechar esta entrada por absorção.

## 5. AUSENCIA-EFEITO-PELO-ESTADO

**(0) Fechada.** No ar em 16/11, merge `44e0be955`, com smoke aprovado em 17/11 07:3x. (app/docs/BACKLOG.md:864)

**(1) Já faz.** O veredito da ausência considera o estado do registro. Rejeitada resulta em SEM EFEITO. Coluna, filtros e contadores consultam a autoridade do veredito. (app/ponto/dia_decidido.py:84,512-540, app/ponto/views.py:2250-2309,2340-2341, app/templates/ponto/ausencias.html:161)

**(2) Medida.** Em 16/11, 201 de 404 ausências rejeitadas abonariam pelo tipo. São registros, com colaboradores, dias e minutos [nao medido]. (app/docs/BACKLOG.md:879)

Sonda de regressão pelo universo de ausências, confrontando `veredito_de`, filtro, chip e contador, agrupando os dias cobertos por competência. (app/ponto/dia_decidido.py:512-540, app/ponto/turnos.py:2927)

**(3) Saída existente.** A própria lista corrigida, conforme L-002. (app/docs/LEIS.md:60, app/ponto/views.py:2195,2340)

**(4) Dependência.** JUSTIFICATIVA-PAGA-O-PERIODO trata outro saldo, o pagamento do período. Esta entrada trata a apresentação do estado. (app/docs/BACKLOG.md:864,2570)

**(5) Apetite.** Zero voltas. JA FAZ.

## 6. LAUDO-[nome]-COL94-1610

**(0) Laudo entregue.** O aval V2 substituiu o anterior e encaminhou as classes 8 e 9 para PERGUNTA-SEM-SELO, que consta como pousada em 11/12. O saldo dessas classes precisa ser relido individualmente. (app/docs/CORTES.md:576, app/docs/BACKLOG.md:824)

**(1) Situação atual.**

- A guarda `_vizinha_mesmo_tipo` continua lendo o tipo gravado. (app/chamados/services/materializacao.py:96-128)
- A regularização busca a entrada pelo tipo gravado antes de consultar o dia do turno. (app/ponto/services/regularizacao.py:45-63)
- A correção passou pela porta `anotar`, que ainda admite alteração de timestamp. (app/ponto/services/regularizacao_ext.py:145-169, app/ponto/registro_batida.py:304-351)
- A causa do FECHAR3 associada à #6984 foi tratada em 28/10. A retratação humana dispõe de porta na tela. (app/docs/RELATO-ARQUIVO.md:49351-49354, app/ponto/views.py:3510)

**(2) Medida.** O laudo de 27/10 registrou 592 perguntas vivas, 157 barradas e quatro divergentes por tipo gravado. O col94 ficou fora dessas quatro. A hipótese nominal envolvendo a batida #129417 foi refutada pela leitura. (app/docs/RELATO-ARQUIVO.md:49730-49740)

Sonda por `pergunta_viva`, `_vizinha_mesmo_tipo`, `turnos_do_colab`, `dia_do_turno_da_batida` e acervo de alterações da batida. Colaboradores, dias e minutos atuais [nao medido]. (app/chamados/juizes.py:936, app/chamados/services/materializacao.py:96, app/ponto/turnos.py:1864,3084)

**(3) Saída existente.** Lista ao administrador para decisão documental sobre a batida. O corte proíbe escolher entre 18:54 e 19:01 pelo sistema. (app/docs/CORTES.md:576)

**(4) Dependência.** Saldo estrutural dos leitores do tipo deve ser confrontado com a entrada do juiz do dia e com PIRAMIDE-DOS-JUIZES. A autoridade do par já tem lei, L-087. (app/docs/LEIS.md:121, app/docs/BACKLOG.md:1943,2421)

**(5) Apetite.** Zero voltas para o laudo. Eventual residual comprovado tem proposta de uma volta por classe, nos leitores e escritores citados. Qualquer intervenção em gravado exportado exige !. (CLAUDE.md:193-195,277-281)

## 7. FOLHA-ENTRA-COM-DISPUTA-ABERTA

**(0) Viva, sem aval de construção.** Os cortes de 17/11 decidiram o predicado e autorizaram o juiz `pessoa_segura_a_folha_por_pergunta`. A construção depende de aval que cite a entrega do pré-desenho. (app/docs/BACKLOG.md:905, app/docs/CORTES.md:727-728)

**(1) O corte novo ainda falta no código.** `classificar_export` consulta os motivos de retenção associados à célula. A regra aprovada exige pergunta viva com ação de pessoa no dia da janela, mantendo a exceção da L-033. O PDF ainda tem sua guarda de disputa aberta. (app/folha/export.py:881,1098-1104,1334-1488, app/relatorios/pdf_espelho.py:812-826,851, app/docs/LEIS.md:83)

**(2) Medida.**

- 17/11 — 49 colaboradores entravam no TXT da comp11 com disputa dentro da janela, 39/8/2 por empresa. (app/docs/RELATO-ARQUIVO.md:45242)
- Medida intermediária pelo critério de perguntas identificou 70 pessoas que segurariam a comp11, 58/9/3 por empresa. O alcance pelo corte final [nao medido]. (app/docs/RELATO-ARQUIVO.md:45227)

Sonda por `janela_competencia`, `competencia_entregue`, `pergunta_viva`, dia da pergunta, tarefa C19 e `nao_retem_pela_pausa`, confrontando o retorno de `classificar_export` e os minutos das rubricas que sairiam no TXT. Dias e minutos atuais [nao medido]. (app/folha/export.py:47,670,881,1334, app/chamados/juizes.py:346,936, app/chamados/services/tarefa_do_dia.py:1274-1280)

**(3) Saída existente.** A conferência dos retidos possui lista e ações em `fora_da_folha`. O saldo é aplicar o predicado na porta do TXT. (app/folha/fora_da_folha.py:191,318, app/docs/CORTES.md:728)

**(4) Dependência.** FATIA DE O121, pelos leitores K2/K6 e pela semântica do TXT vigente. A tarefa C19 também consome a fila afetada pela ORDEM-CADASTRO-CELULA. (app/docs/CORTES.md:727-728,996-1010,1486, app/chamados/services/tarefa_do_dia.py:498)

**(5) Apetite.** Duas voltas propostas, juiz e RED, depois leitores TXT/PDF e selo. `chamados/juizes.py`, `tarefa_do_dia.py`, `folha/export.py`, `pdf_espelho.py` e testes. O corte alcança competência aberta. Alterar gravado exportado exige ! próprio. (app/docs/CORTES.md:727-728, CLAUDE.md:193-195)

## 8. SILENCIO-VENCIDO-VOLTA

**(0) Viva, interrompida.** A especificação está registrada para pouso conjunto com QUARENTENA-DO-COLAB. (app/docs/BACKLOG.md:928-929)

**(1) Ainda diverge.** `qs_na_fila` inclui o vencido. `particionar_verbos` pode classificá-lo em HISTORICO e a lista o omite. A janela do colaborador também possui filtro próprio de silêncio. (app/chamados/services/painel.py:158-190,312-332, app/chamados/services/verbos.py:45-51, app/chamados/services/janela_colab.py:69-72)

**(2) Medida.** Em 28/10 às 07:22, total da lista 2.957 contra 2.935 ativos, diferença líquida de 22. Eram 12 vencidos omitidos e 34 silenciados exibidos, com divergência em 13 de 34 recortes. Dos 12 vencidos, oito correspondiam a isentos. (app/docs/BACKLOG.md:928, app/docs/RELATO-ARQUIVO.md:49276-49278)

Sonda comparando os conjuntos de `qs_na_fila`, `particionar_verbos` e janela do colaborador no mesmo instante, estratificando vencidos, isentos e silenciados sem verbo. Agrupar pelo dia do fato. Colaboradores distintos, dias e minutos por competência [nao medido]. (app/chamados/juizes.py:177, app/chamados/services/painel.py:158, app/chamados/services/verbos.py:30)

**(3) Saída existente.** A fila, seus contadores e a lista do colaborador são os leitores a alinhar pela autoridade existente. (app/docs/CORTES.md:613, app/docs/LEIS.md:60,98)

**(4) Dependência.** FATIA DE QUARENTENA-DO-COLAB. O corte posterior contempla quarentena por período. Reconfirmar o alcance depois da K1 da ORDEM-CADASTRO-CELULA, que altera cobrança. (app/docs/CORTES.md:624-626,1486, app/docs/BACKLOG.md:929,2232)

**(5) Apetite.** Uma volta proposta junto da dona, em `verbos.py`, `painel.py`, `janela_colab.py` e selos. Sem intervenção proposta no motor, gravado exportado ou dados de escala/vínculo.

## 9. ATA-DEFASADA-COMP09

**(0) Refutada.** A hipótese original de 16 atas defasadas caiu em 01/11. O controle sem forçar identificou a classe COBPARC-ATA-DEFASADA-09, da qual saiu PAR-NAO-ADJACENTE. Esta foi encerrada em 23/12. (app/docs/BACKLOG.md:932,936,1378, app/docs/RELATO-ARQUIVO.md:47282-47284)

**(1) O gravado do caso estrutural está correto.** Col211, 03/09, tem 660 minutos gravados, conforme a regra. O recálculo atual produz 599. (app/docs/BACKLOG.md:1378)

**(2) Medidas.**

- 01/11 — diferença de 61 minutos no col211, ESTRUTURA. Col926, 60 minutos ligados ao bump, BATIDA. Três casos deixaram de reproduzir. (app/docs/RELATO-ARQUIVO.md:55043-55044)
- 23/12 às 08:34 — sete dias de seis pessoas em aberta, com diferença zero de minutos. Um dia exportado com gravado correto. (app/docs/BACKLOG.md:1378)

Sonda pelo recálculo somente leitura, sem forçar a impressão da ata, comparando gravado, devido e `InsumosDoDono.dono` por competência. (app/ponto/services/fechamento.py:654-682, app/ponto/management/commands/e6_oraculo.py:195-212)

**(3) Saída existente.** Lista ao DP e caso da V3-BATERIA, já encaminhados. (app/docs/BACKLOG.md:1378,1779)

**(4) Dependência.** V3-BATERIA recebe o caso pela regra L-110. (app/docs/LEIS.md:138, app/docs/BACKLOG.md:1779)

**(5) Apetite.** Zero voltas de construção. Fechar a linha original.

## 10. RECONCILIAR-SEM-GATILHO

**(0) Viva como saldo a medir.** O dono do disparo ainda precisa ser identificado pela causa. (app/docs/BACKLOG.md:943, app/docs/PROMPTS.md:3165)

**(1) O sistema já possui gatilhos e vigia.** Há reação à batida, à morte de filho e consumidor do outbox. A porta `reconciliaria` permite consultar a elegibilidade. (app/ponto/signals.py:245-255, app/chamados/signals.py:383-403, app/chamados/models.py:712-747, app/chamados/management/commands/reconciliar_chamados.py:6-14,46-102)

**(2) Medida.** Em 27/11 às 17:22 foi registrado o número de 112 chamados. Às 19:49, a sonda dos três vigias pela função real encontrou zero na empresa 2, comp11. O universo original dos 112 ficou desconhecido. (app/docs/RELATO-ARQUIVO.md:56771,56824)

Sonda pela mesma elegibilidade dos vigias e pelo `reconciliaria`, cruzando estado, premissa, evento e dia do fato. Colaboradores, dias e minutos atuais na frota [nao medido]. (app/chamados/reconciliador.py:1848-1930, app/chamados/models.py:712-716)

**(3) Saída existente.** Aproveitar o evento e o vigia existentes. A lista ao DP cabe quando a causa for decisão humana ou dado. (app/docs/PROMPTS.md:1875, app/docs/LEIS.md:97,124)

**(4) Dependência.** Se a causa remanescente for competência paga ou cobrança, integra ORDEM-CADASTRO-CELULA. A incidência dessa classe nos 112 está [nao verificado]. (app/docs/BACKLOG.md:2232,943)

**(5) Apetite.** Uma volta de leitura para nomear o dono e medir. Construção somente após apetite definido pela causa, nos sinais, reconciliador ou consumidor existente. (CLAUDE.md:262-281)

## 11. REJULGAR-61-COBPARC

**(0) Viva, espera !.** Obra própria reservada pelo aval de 08/11. (app/docs/BACKLOG.md:947, app/docs/RELATO-ARQUIVO.md:47373-47380)

**(1) O juiz atual existe.** `ausencia_explica_o_dia_inteiro` é utilizado pela materialização. O cartório preserva atas antigas pela impressão e pelo horizonte da regra. O saldo é o acervo anterior ao carimbo `sem_periodo`. (app/ponto/turnos.py:2807-2828, app/chamados/services/materializacao.py:77-87, app/ponto/services/cartorio.py:1657-1694, app/docs/LEIS.md:147)

**(2) Medida.** Em 08/11 às 11:04, 61 atas:

| Situação | Atas | Competências |
|---|---:|---|
| Entregue | 55 | Emp2 08/09 e emp3/4 09 de 2026 |
| Trancada | 6 | Emp3/4 08 de 2026 |

Fonte: app/docs/BACKLOG.md:947, app/docs/RELATO-ARQUIVO.md:47380. Colaboradores distintos, dias distintos e minutos [nao medido].

Sonda mínima, ler as atas sem carimbo, confrontar o juiz de ausência com o veredito gravado, classificar K6/K4 e calcular a diferença devida em minutos por competência, integralmente em leitura. (app/ponto/turnos.py:2807, app/folha/export.py:670, app/ponto/services/fechamento.py:654-682,1857)

**(3) Saída existente.** Lista nominal à Pauta DP, com os dois números. A porta de competência exportada já existe. (app/ponto/services/regen_exportada.py:79-90,186-203, app/docs/LEIS.md:160-161)

**(4) Dependência.** O121 e ORDEM-CADASTRO-CELULA alteram entradas relacionadas à entrega e cobrança. A medida deve distinguir esses efeitos do rejulgamento das atas antigas. (app/docs/BACKLOG.md:1414-1416,2232)

**(5) Apetite.** Uma volta de leitura para apresentar a lista ao Ronald. Eventual correção de acervo terá teto próprio. Toca potencialmente gravado exportado, portanto exige !. (app/docs/BACKLOG.md:947, CLAUDE.md:193-195,277-281)

## 12. CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA

**(0) Fechada sem obra.** Decisão registrada em 13/12 às 23:02. (app/docs/BACKLOG.md:954, app/docs/RELATO.md:10050)

**(1) 

[truncado em 20000 de 23887 caracteres]

_6842 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
