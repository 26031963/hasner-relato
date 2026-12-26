# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 00:55** · publicado em **26/12/2026 00:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 00:55 · sessao c5f0141195a8 · PISTA-PESO · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: medir a espera evitavel antes de abrir o pouso B | onde: bin/suite.sh:514

## 1. Escolha da pista hoje

O cliente `_rp_estima` funciona assim:

- Consulta `ping` e `estado`, cada um com prazo de 30 segundos. `bin/suite.sh:496-505`
- Conta pedidos rodando e na fila. Se a soma for menor que dois, declara vaga imediata. `bin/suite.sh:506-517`
- Caso contrário, calcula a espera pela fórmula `(restante em voo + fila × duração máxima) / 2`. Usa até cinco recibos terminados. `bin/suite.sh:519-547`
- Prefere `pista3`, depois `pista`. Sem vaga imediata, escolhe a menor estimativa admissível. `bin/suite.sh:551-606`

**O erro do F3 é procedente.** O servidor novo admite por peso, enquanto o cliente continua contando dois pedidos como capacidade. `bin/pista.sh:178-186`, `bin/suite.sh:514-517`, `x_1_laudo_pouso.md:41`

Exemplo deduzido da regra:

| Pista | Núcleos | Peso em voo | Novo pedido | Cabe? |
|---|---:|---:|---:|---|
| pista3 | 10 | 8 | 8 | Não |
| pista 2 | 16 | 0 | 8 | Sim |

Hoje o cliente pode escolher a pista3 e esperar pela inteira anterior. O servidor impede que o peso ultrapasse dez núcleos. `bin/suite.sh:514-517,595-599`, `bin/pista.sh:178-186`

## 2. Menor mudança no cliente e G1

### Cliente

O servidor já publica os campos necessários no `ping`. `bin/pista.sh:310-315`

```text
nucleos=N peso_voo=V peso_fila=F
```

Proposta de mudança em `_rp_estima`:

- Peso do pedido = `${PARALELO_DADO:-8}`. O default remoto é oito, embora o default local seja quatro. `bin/suite.sh:191,204,665`, `bin/pista.sh:135-141`
- Pista elegível quando `peso <= nucleos`. `bin/pista.sh:149-150`
- Vaga imediata quando `peso_fila == 0` e `peso_voo + peso <= nucleos`. A fila tem precedência pela ordem de chegada. `bin/pista.sh:178-186`
- Campos ausentes, inválidos ou duplicados exigem diagnóstico de leitura inconclusiva. Proposta baseada no formato de `bin/pista.sh:313-314`.
- Aplicar a mesma conta na primeira escolha e na tentativa da outra pista. `bin/suite.sh:596,641`

Para duas pistas ocupadas, proponho conservar o histórico de duração e estimar:

\[
T=\frac{V\times R+F\times D}{N}
\]

`R` seria o maior tempo restante estimado dos pedidos em voo e `D` a duração máxima histórica já calculada. É uma aproximação para ordenar pistas. O `estado` não informa o peso individual dos pedidos, portanto uma previsão exata da admissão FIFO exigiria informação adicional. `bin/suite.sh:519-547`, `bin/pista.sh:189-216`

### Dependência encontrada

O BACKLOG determina que B nasça sobre a fatia SEM-TRANSBORDO-VM. Entretanto, nesta cópia, a ausência de estimativa admissível ainda encaminha pedidos à VM. `app/docs/BACKLOG.md:2949`, `bin/suite.sh:547,606`

O corte dessa fatia determina que recortes e pre-opus esperem na pista viva, inclusive com fila cheia ou sem medida. `app/docs/PROMPTS.md:4070`, `app/docs/RELATO.md:940-945`

A incorporação da fatia deve ser conferida antes da construção de B. Sua situação fora desta cópia é [nao verificado].

### G1

Em `le()`, tratar também `ProcessLookupError` resolve o caso descrito pelo laudo d717. Uma leitura de `/proc/<pid>/stat` pode perder o processo durante a leitura. `bin/pista.sh:44-48,57-66`

Hoje a exceção pode derrubar o diagnóstico inteiro com rc 71. `bin/pista.sh:201-204,336-338`

A resposta correta é dono ausente, mantendo a reserva contabilizada.

**O cliente por peso pode pousar sem ação do Ronald. O G1 em produção exige nova instalação de `pista.sh` nas duas pistas.** Essa necessidade já está registrada na decisão de 24/12. `app/docs/RELATO.md:2237`

O fecho integral da obra depende dessa instalação. `app/docs/BACKLOG.md:2949`

## 3. Painéis

O contrato dos dois painéis exige:

- Consultar `pista3` e `pista` simultaneamente.
- Aplicar prazo independente à consulta de cada pista.
- Mostrar `sem resposta` para timeout, falha ou leitura inconclusiva.
- Mostrar zero somente quando a própria pista responder com zero.
- Se exibirem ocupação, usar peso em voo, capacidade e peso da fila. `app/docs/BACKLOG.md:2949`, `bin/pista.sh:310-315`

A construção pertence ao Code da sessão, com cópia da versão anterior de cada painel. `x_3_medida.txt:16483`

O `vercodex.py` já recebeu uma versão com consultas simultâneas e prazo de 35 segundos em 18/12. `x_3_medida.txt:16516`

Estado atual dos dois arquivos, implementação do NOC e permanência dessa cura no vercodex: [nao verificado].

## 4. Fecho de arquivos e pétrea

A classificação é literal pelo `JUIZ-FECHADA`, inclusive para selos que mencionem algum dos doze arquivos da lista. `bin/codex_pergunta.sh:338-359`

| Arquivo | Pétrea | Construtor |
|---|---|---|
| `bin/suite.sh` | Não | Codex |
| `bin/pista.sh` | Não | Codex |
| `bin/tests/test_pista_admissao.sh` | Não | Codex |
| `bin/tests/test_suite_rota_pista.sh` | Sim | Codex |
| `bin/tests/test_acorda.sh` | Sim | Codex |
| `bin/tests/test_suite_pouso_na_pista.sh` | Não | Codex |
| `bin/tests/test_suite_pista_c16.sh` | Não | Codex |
| `bin/pista_certifica.sh` | Sim | Codex, se necessário |
| `.claude/skills/suite-e-pistas/SKILL.md` | Sim | Codex |
| `bin/tests/claude_md_linhas.ref` | Não | Codex |

Fundamento: `CLAUDE.md:344-358`, `bin/codex_pergunta.sh:345-358`, `bin/tests/test_suite_rota_pista.sh:44`, `bin/tests/test_acorda.sh:60-61`, `bin/tests/test_suite_pouso_na_pista.sh:111`, `bin/tests/test_suite_pista_c16.sh:16`.

O certificador já é independente do host e recebe o log e o recibo colhidos pelo cliente. Pode ficar fora do diff. `bin/pista_certifica.sh:2-25`, `bin/suite.sh:792`

### Selos atingidos

| Selo | Ponto atingido |
|---|---|
| `test_suite_rota_pista.sh` | Dois pings antigos e cenários de duas vagas. Linhas 59, 477-488, 655-663. |
| `test_suite_pouso_na_pista.sh` | Ping antigo e cálculo de fila. Linhas 229-244, 710-733. |
| `test_suite_pista_c16.sh` | Ping antigo, amostras históricas e fronteira de tempo. Linhas 89-107, 213-231. |
| `test_acorda.sh` | Ping simulado antigo. Linha 386. |
| `test_pista_admissao.sh` | Chamada direta de `_rp_estima` e casos 17 e 24. Linhas 845-869, 1079-1108. |
| `test_claude_md_regras_preservadas.sh` | Alteração da documentação operativa, caso incorporada a SEM-TRANSBORDO-VM. Linhas 118-138. |

Os quatro primeiros simulam pings sem os campos de peso. Precisam representar estados fisicamente coerentes com o servidor novo.

O diff que tocar a pétrea exige MÃO ÚNICA e opus final com `APROVA-DIFF`. `CLAUDE.md:352-358`

Execução e resultado efetivo dos selos: [nao verificado].

## 5. RED e mutantes propostos

Casos a escrever antes da cura, derivados da regra de admissão de `bin/pista.sh:178-186` e da escolha de `bin/suite.sh:496-606`.

| RED | Resposta certa | Mutante |
|---|---|---|
| Pista3 com 8/10, pedido 8, pista 2 vazia | Escolhe pista 2 | Restaurar contagem de dois pedidos |
| Pista3 com 8/10, pedido 2 | Escolhe pista3 | Usar sempre peso 8 |
| Pista3 com 3 pedidos de peso 2, novo peso 2 | Há vaga | Contar quantidade de pedidos |
| Peso em voo mais pedido igual à capacidade | Há vaga, sem fila anterior | Trocar `<=` por `<` |
| Pedido anterior na fila | Respeitar a fila | Ignorar `peso_fila` |
| Peso pedido superior à capacidade | Pista inelegível | Omitir a comparação de capacidade |
| Ping sem peso, inválido ou duplicado | Leitura inconclusiva | Converter peso ausente em zero |
| Duas pistas ocupadas | Menor estimativa ponderada | Restaurar divisor fixo 2 |
| Pedido sem `--parallel` | Estimar peso 8 | Usar default local 4 |
| Primeira pista recusa pedido sem id | Reavaliar outra pista por peso | Restaurar estimativa antiga na segunda tentativa |

Controles de regressão obrigatórios:

- Pouso certificado e vermelho real sem repetição. `bin/suite.sh:791-805`
- Recibo ambíguo descartado na estimação. `bin/suite.sh:522-539`
- Recusa de rota do pouso continua rc 71. `bin/suite.sh:401-409`
- Quando incorporada a SEM-TRANSBORDO-VM, recorte com pista viva e fila cheia espera na pista. `app/docs/PROMPTS.md:4070`

**G1 RED.** Injetar `ProcessLookupError` somente na leitura do `stat` de um executor. O diagnóstico deve retornar dono ausente, sem publicar rc nem liberar peso. Controle com executor vivo deve reconhecê-lo como vivo. Mutante remove o tratamento de `ProcessLookupError`. `bin/pista.sh:44-66,99-101,201-206`, modelo de injeção em `bin/tests/test_pista_admissao.sh:1079-1108`.

**Painéis RED.** Uma pista responde e a outra excede o prazo. A primeira aparece com seus números e a segunda como `sem resposta`. Mutantes serializam as consultas, compartilham o prazo ou substituem a falha por zero. `app/docs/BACKLOG.md:2949`

## 6. ENTRADA-DE-OBRA

Pelo rito de `CLAUDE.md:255-283`:

1. **Já faz?** A admissão por peso já existe. A seleção do cliente ainda usa a regra antiga. `bin/pista.sh:178-186`, `bin/suite.sh:514-517`
2. **Quanto afeta?** É perda de tempo de fábrica. Quantidade de pedidos mal direcionados e minutos perdidos em produção: [nao verificado].
3. **Cabe em saída existente?** Sim. Se a perda for pequena, registrar no RELATO e fechar a entrada de B como construção adicional. `CLAUDE.md:270-272,282-283`
4. **Depende de juiz em obra?** O B depende da fatia SEM-TRANSBORDO-VM, da própria PISTA-PESO. `app/docs/BACKLOG.md:2949`
5. **Apetite.** Proponho uma volta de construção e uma volta de cura, teto de **duas voltas**. A proposta segue o mecanismo de teto de `CLAUDE.md:277-283`.

### Medir a perda antes de construir

Para cada pedido após 24/12, recuperar:

- Peso e ordem gravados na pasta do pedido. `bin/pista.sh:160-165`
- Hora do início da reserva. `bin/pista.sh:186`
- Hora de publicação do término e rc. `bin/pista.sh:123-129`
- Host escolhido, id e sha da linha `ROTA PISTA`. `bin/suite.sh:678`

Calcular a espera entre chegada e início. Cruzar a chegada com os intervalos de ocupação da outra pista e verificar se ela tinha capacidade e fila compatíveis com o pedido.

O id pode avançar segundos em caso de colisão. A ordem usa `time_ns`, com incremento para manter monotonicidade. Logo, a hora codificada no id isoladamente é uma aproximação. `bin/pista.sh:151-165`

Registrar número de escolhas erradas, espera evitável total, média e máximo em minutos. O histórico está distribuído entre `runs` e `runs_antigos`. `bin/pista.sh:20-21,78-82,113-120`

**Perda atual medida: [nao verificado].** Os anexos não fornecem os registros individuais necessários.

Como critério técnico proposto, se a amostra carregada mostrar perda desprezível diante do custo de outra volta, registrar e fechar o escopo adicional do cliente. Os itens expressos do corte ficam sujeitos ao seu PRONTO. `CLAUDE.md:270-283`, `app/docs/BACKLOG.md:2949`

## 7. Medida de duas horas

O registro de 24/12 aponta:

- 120 pings e 39 sondas por pista.
- Zero falhas e zero OOM.
- Pistas vazias de 12:00 a 13:14.

`app/docs/RELATO.md:2281`

A medida iniciou às 11:19:46, com ping por minuto e carga e memória a cada dez minutos. `app/docs/RELATO.md:2249`

A repetição deve utilizar o coletor original de `logs/PISTA-PESO/medida_2h_2412`, em nova janela de duas horas com demanda nas duas pistas. O comando literal daquele coletor está [nao verificado]. O texto fornecido e a cópia registram sua execução, mas não trazem a linha de lançamento. `app/docs/RELATO.md:2249,2281`

Cabe à sessão recuperar o comando original e repetir a coleta, preservando os resultados anteriores.

A janela começa a valer quando as duas pistas estiverem efetivamente sob carga representativa. A hora concreta é [nao verificado].

O fecho deve comparar, por pista, suites/hora, duração média, tempo de `estado`, carga, memória e OOM. `app/docs/BACKLOG.md:2949`, `app/docs/RELATO.md:2281`

---

## Pedido ao construtor

**ARQUIVOS**

`bin/suite.sh`, `bin/pista.sh`, `bin/tests/test_pista_admissao.sh`, `bin/tests/test_suite_rota_pista.sh`, `bin/tests/test_suite_pouso_na_pista.sh`, `bin/tests/test_suite_pista_c16.sh`, `bin/tests/test_acorda.sh`. Se incorporada a SEM-TRANSBORDO-VM, incluir a skill `suite-e-pistas` e sua referência de linhas. Fundamento em `bin/suite.sh:496-606,641`, `bin/pista.sh:44-48`, `app/docs/BACKLOG.md:2949`.

**DECISOES**

- Usar os pesos publicados pelo servidor. [nao verificado]
- Conservar a admissão FIFO como autoridade.
- Conferir a dependência SEM-TRANSBORDO-VM.
- Curar G1 no servidor versionado e entregar o bloco de instalação ao Ronald.
- Teto proposto de duas voltas.

`bin/pista.sh:178-186,310-315`, `app/docs/PROMPTS.md:4070`, `app/docs/RELATO.md:2237`, `CLAUDE.md:277-283`

**LEITORES**

`_rp_estima`, `_rota_pista`, `_rp_executa`, `pista_certifica.sh`, selos de rota, ACORDA e os dois painéis. `bin/suite.sh:496,551,660,792`, `bin/tests/test_acorda.sh:386`, `app/docs/BACKLOG.md:2949`

**ESCRITORES**

- `pista.sh` grava peso, ordem e início e publica a medida. `bin/pista.sh:160-165,178-186,310-315`
- `pista_roda.sh` publica resumo e término pelo escritor compartilhado. `bin/pista_roda.sh:135-140`
- Codex constrói os arquivos autorizados da cópia. Code mantém os painéis. Ronald instala a porta corrigida. `CLAUDE.md:329-358`, `x_3_medida.txt:16483`, `app/docs/RELATO.md:2237`

**PERGUNTAS DE LEI**

Nenhuma lacuna de lei identificada. A fórmula de estimativa e o teto proposto são decisões técnicas registráveis pela PARADA 5. `CLAUDE.md:203-205,235-239`

**CASO-DE-ORIGEM**

`pista3, F3 do laudo de 23/12, inteira de peso 8 em voo sobre 10 núcleos, novo pedido de peso 8 e pista 2 livre -> cliente escolhe pista 2.` `x_1_laudo_pouso.md:41`, `bin/pista.sh:178-186`, `bin/suite.sh:514-517`

Nenhum arquivo foi alterado. Nenhum selo, suite, SSH ou sonda foi executado. [nao verificado]

## 26/12 00:55 · sessao 5a0fedf1cc60 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: colher Haiku e respeitar precedencia da PISTA-PESO | onde: app/docs/BACKLOG.md:2949

## DIVERGENCIA

Nenhuma confirmada. O aval contém cortes expressos de conduta e limita DIA e PILHA à investigação, preservando a decisão posterior sobre construção. (`CLAUDE.md:209-214`, `app/docs/CORTES.md:1614-1615`).

## OBSERVACAO

**1. Itens (1) e (2) — retorno do Codex.**

Compatíveis com as dispensas encontradas.

- O CODEX-NO-FIM-V2-2412-0205 determina no item (5) que, com o Codex de volta, leitura e verificação retornam a ele no mesmo turno, preservando os laudos entregues pelo opus. (`app/docs/CORTES.md:1707`)
- O PAINEL-GESTAO-DE-CAMPO permite aproveitar no pouso o que foi certificado dentro do prazo. O novo aval amplia expressamente essa condição para as provas em curso das três obras nomeadas. (`app/docs/CORTES.md:1761-1762`)
- FOLHA-GESTAO, SUPERVISORES e CHEGOU-E-VIU realmente herdaram essas dispensas. (`app/docs/CORTES.md:1959`, `:1980`, `:1998`)
- Registrar também a linha do retorno bem-sucedido no RELATO, exigida pelo aval anterior. (`app/docs/CORTES.md:1709`)

**2. Item (3) — ordem e vagas.**

Cabe na ordem vigente. O marcador continua sendo ORDEM-VIVA-1912-1012, com os três tempos registrados em `app/docs/BACKLOG.md:8-9`.

A **PISTA-PESO tem precedência sobre a DIA**. Sua linha registra trabalho restante no pouso B, no G1 e nos painéis, esperando o retorno do Codex. (`app/docs/BACKLOG.md:2949`)

A precedência também consta do corte original, que manda essas obras pegarem a primeira vaga com passo andável. (`app/docs/CORTES.md:937`)

A disposição do aval deve ser executada depois das prioridades vigentes, preservando as vagas das obras em voo e a exclusividade da VM durante baterias de host. A dispensa dessa exclusividade caducou. (`app/docs/CORTES.md:1453`, `app/docs/PROMPTS.md:4193`, `.claude/skills/fila-e-dossie/SKILL.md:35`)

O dial da cópia registra **2 vagas construtoras**. (`bin/codex_vagas.conf:1`)

**3. Item (4) — contrato da DIA.**

Cabe nas regras, sob o escopo literal da medida.

- A origem da cura deve ser o juiz existente. O DIA-TABELA já autorizava calcular minutos em memória, sem gravação, em cópia descartável. (`app/docs/CORTES.md:1606-1607`)
- A porta de sonda admite código de uma cópia com banco e permissões de leitura preservados. (`bin/sonda_leitura.sh:225-237`)
- Continuam valendo a restrição do motor e a proibição de juiz novo. (`CLAUDE.md:74-76`, `:123`, `app/docs/CORTES.md:1614`)
- O contrato deve responder também à estratificação por causa, com falsos positivos e negativos zerados, conforme FOLHA-ESTRATIFICA. Essa regra permanece viva. (`CLAUDE.md:264-269`, `app/docs/CORTES.md:858`)
- Os 14 casos de juiz errado correspondem a **5 pessoas**, segundo o RELATO. A aplicação do limite de 10 exige medir também os demais casos pertinentes e verificar se houve dinheiro errado exportado. (`app/docs/RELATO.md:2215-2222`, `app/docs/CORTES.md:851`)

**4. Item (5) — medida da PILHA.**

O commit real no banco lateral é compatível com uma medida isolada da função real. O cálculo mensal atualmente usa `on_commit`, justamente o comportamento que precisa ser medido. (`app/ponto/services/fechamento.py:2428-2430`, `app/docs/BACKLOG.md:826`)

Cuidados obrigatórios:

- Banco descartável `juliani_ref_*`, dentro de `sombra_db`, separado do banco do ensaio diário.
- Contagem antes e depois, começando por um caso.
- Settings de sombra, isolamento de rede e vCPU de teste 4–7. [nao verificado]

(`CLAUDE.md:158-159`, `.claude/skills/infra-operacional/SKILL.md:14-16`)

A medida pode chamar a função real diretamente. Caso utilize smoke HTTP, permanece a exigência de `atomic()` com `raise`. Para realizar commits reais especificamente nesse smoke, é necessária dispensa expressa dessa condição. (`app/docs/LEIS.md:106`)

**5. Item (6) — disponibilidade da sombra.**

A fonte da disponibilidade é o `flock` de `logs/sombra.lock`, pela função `trancar_sombra`. (`bin/sombra_trava.sh:4-37`)

O carimbo verde do ensaio diário é conferido por `bin/sombra.sh --conferir`. (`bin/sombra.sh:12`, `bin/deploy.sh:224-237`)

São duas condições distintas. A sessão deve conferir também os pousos armados e seus respectivos portões antes de liberar a medida. Há precedente registrado de pouso armado esperando o carimbo. (`app/docs/RELATO.md:1336`)

**6. IMPACTO.**

Os três números citados conferem literalmente:

| Competência | Pessoas com minuto alterado |
|---|---:|
| 10 | 31 |
| 11 | 46 |
| 12 | 59 |

Fonte: `app/docs/BACKLOG.md:1945`, corroborada por `app/docs/RELATO.md:2222`.

Os 0 colaboradores e 0 minutos são coerentes com o escopo autorizado de leitura e ensaio isolado. O resultado efetivo ainda depende da execução. (`CLAUDE.md:158-159`)

**7. Proibido, Pronto e cortes adicionais.**

O escopo é compatível com as restrições da DIA e com o teto da PILHA. (`app/docs/CORTES.md:1614-1615`, `app/docs/BACKLOG.md:826`)

Permanecem aplicáveis os cortes que o aval não cita:

- **LEITURA-VOLTA-AO-CODEX-2312-2335** e **ESCALADA-OPUS-SUSPENSA-2412-0009**, vigentes até 30/12 às 18:00. (`app/docs/CORTES.md:1652-1667`)
- **DIA-POR-CAUSA-V3-2212-1300**, preservando os limites do motor e os donos dos três lugares retirados da DIA. (`app/docs/CORTES.md:1261-1278`)
- **CENTRAL-DE-ACAO-MAPA-DA-TROCA-2512-2325**, que exige aval próprio antes da construção da etapa 2 e validação dos botões antes da etapa 3. A elaboração do dossiê cabe nessa condição. (`app/docs/CORTES.md:2017-2020`)
- **V3-BATERIA-DE-CASOS-PELA-REGRA**, cujo saldo espera o Codex e segue certificado pela regra. (`app/docs/BACKLOG.md:1781`, `app/docs/LEIS.md:138`)

A omissão de RECONCILIAR-SEM-GATILHO está justificada. A obra consta encerrada sem obra nova em 24/12. (`app/docs/BACKLOG.md:943`)

## NAO VERIFICADO

| Dado | Conferência |
|---|---|
| 14 de 346 casos | Confirmado em `app/docs/RELATO.md:2215`. O BACKLOG registra somente os 14 casos. |
| 13 de 162 dias | Total de 162 e saldo de 13 confirmados em `app/docs/RELATO.md:2217` e `:2222`. |
| 4 motor, 5 nenhum, 4 misto | [nao verificado] |
| Retorno efetivo do Codex e agendamento do Haiku | [nao verificado] |
| SUPERVISORES-UMA-LINHA-2612-0020 e CENTRAL-DE-ACAO-GAVETA | [nao verificado] |
| Provas em curso das telas em 26/12 | [nao verificado] |
| Sombra atualmente livre e existência de pousos esperando ensaio | [nao verificado] |

Os fatos ainda não verificados não constituem divergência com regra viva. Os itens independentes seguem após a condição do item (1).

## 26/12 00:51 · sessao e9847df9f9c0 · HAIKU-OPERADOR · verificador · origem=Code

RESUMO: vermelho | divergencias 6 | observacoes 11 | proximo: devolver o aval ao chat para emenda | onde: CLAUDE.md:268

## DIVERGENCIA

### D1 — ENTRADA-DE-OBRA sem dispensa do item (2)

**Aval:** “IMPACTO: 0 colabs, 0 min, comp nenhuma”.

**Regra viva:** “Abaixo de 10 colabs e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra.” — `CLAUDE.md:268-269`.

Existe precedente de dispensa expressa para produto novo, na GESTAO-DE-CAMPO-ESQUELETO-2212-1930 — `app/docs/CORTES.md:1349`.

**Saída:** declarar a mesma exceção para a HAIKU-OPERADOR, com o custo e o teto já escolhido.

### D2 — O universo de Ausências é diferente do universo prometido

**Aval, itens (2), (3), (9) e Pronto:** uso de `ausencias_do_dp`, universo igual ao da tela e rejeitadas excluídas.

**Regra viva:** “O numero exibido sai do MESMO queryset que produz a lista e a acao.” — `app/docs/LEIS-UI.md:12-15`.

O próprio leitor documenta a divergência. `ausencias_do_dp` exclui férias e rejeitadas. A tela usa `ausencias_vigentes` e dispõe de filtro específico para rejeitadas. Além disso, o histórico distingue um lançamento de suas linhas filhas. — `app/ponto/turnos.py:3473-3497`, `app/ponto/views.py:2219-2261`, `app/ponto/services/dia_decidido.py:625-651`.

**Saída:** declarar explicitamente o universo do catálogo como a mesa do DP, com os recortes previstos no aval, e definir a unidade de contagem de lançamentos conforme a autoridade existente.

### D3 — Lista fixa de tipos de atestado

**Aval, item (2):** “Atestado e o tipo atestado e o atestado do INSS; declaracao so entra se pedirem”.

**Corte vivo:** PARAMETROS-SEM-EFEITO-16-CAMPOS, O124 — “o alerta e o relatorio de atestados LEEM o campo e a lista fixa `TIPOS_ATESTADO` morre”. — `app/docs/BACKLOG.md:1425`, `app/docs/PROMPTS.md:358`.

O Gerador de atestados consulta `TIPOS_MEDICOS`, derivado do cadastro. A regra contempla tipos médicos cadastrados pelo administrador. — `app/relatorios/views.py:287-291`, `app/ponto/catalogo/ausencias.py:371-392`.

**Saídas:** consumir o catálogo médico vigente ou declarar expressamente a exceção de universo para esta consulta, preservando o significado dos relatórios existentes.

### D4 — Dependência do juiz do turno ainda em obra

**Aval, itens (2), (7) e QUANDO:** oferece diagnóstico e conselho de escala antes do 20/20.

**Regra viva:** se a obra consome juiz ou entrada de juiz que outra obra viva está unificando, “nao abre: vira fatia k/N da dona”. — `CLAUDE.md:273-276`.

`diagnostico_escala` consome `parear_turnos`. O propositor consome `turnos_de_batidas`. A DIA-DA-BATIDA-JUIZ-UNICO está justamente investigando divergências entre os pareamentos e o dia do juiz. — `app/ponto/services/diagnostico_escala.py:127-145`, `app/escala/services/propositor.py:106-117`, `app/docs/CORTES.md:1606-1615`, `app/docs/BACKLOG.md:1945`.

**Saídas:** condicionar o conselho de escala à autoridade estabilizada ou dispensar expressamente a ENTRADA-DE-OBRA (4) para este consumo.

### D5 — Precedência das perguntas de procedimento

**Aval, item (4):** o catálogo atende quando a frase traz pessoa, período ou pedido de lista em um dos quatro assuntos.

**Corte vivo registrado no código:** “quando o assunto esta nomeado, o procedimento vem PRIMEIRO”. — `mensageria/nucleo/ferramentas.py:2164-2180`.

O golden `proc_vincular_escala` contém exatamente uma pergunta sobre escala de pessoa cujo destino obrigatório é o procedimento. — `eval/golden.py:72-74`.

**Saída:** explicitar a precedência dos procedimentos existentes e das intenções de ação, mantendo a precedência especial do catálogo para pedidos genuínos de relatório.

### D6 — Rito de construção fora das raízes permitidas

**Aval, itens (10), (11) e Pronto:** alteração do diário e do golden pelo rito normal com o Codex.

**Regra viva:** a escrita do construtor fica restrita a `app/`, `bin/`, `.claude/` e `CLAUDE.md`. O inventário recusa os demais caminhos. — `.claude/skills/codex-e-agentes/SKILL.md:38-44`, `bin/codex_pergunta.sh:335`.

O diário reside em `mensageria/nucleo/diario.py:128` e a definição dos casos em `eval/golden.py:5`.

**Saída:** declarar quem constrói os arquivos externos à guarda do wrapper, mantendo o verificador independente.

## OBSERVACAO

### O1 — A emenda da vez é válida

A espera específica vinha do HAIKU-OPERADOR-1812-1735, registrado literalmente nos dois formatos e no BACKLOG. — `app/docs/CORTES.md:904`, `app/docs/CORTES.json:2843`, `app/docs/BACKLOG.md:2947`.

O Ronald pode emendar essa ordem por corte literal. A moratória L-117 regula o nascimento de leis novas e a prioridade estrutural nas vagas continua exigida. — `CLAUDE.md:212-215`, `app/docs/LEIS.md:140`, `.claude/skills/paradas-e-avais/SKILL.md:54-56`.

### O2 — Existência e alcance dos leitores

| Assunto | Leitor existente | Alcance efetivo |
|---|---|---|
| Ausência | `ausencias_do_dp` | Janela e uma pessoa opcional. Devolve queryset filtrável. `app/ponto/turnos.py:3473-3522` |
| Férias | `ferias_na_janela` | Janela e múltiplos IDs. Exclui canceladas. `app/ferias/services.py:49-56` |
| Saldo de férias | `situacao_de_ferias` | Uma pessoa e data de referência. O saldo é o atual. `app/ferias/situacao.py:138-171`, `:299-305` |
| Escala | `diagnostico_escala` | Uma pessoa, início e fim opcionais, janela padrão de 28 dias. `app/ponto/services/diagnostico_escala.py:115-145` |
| Vínculo | `vinculo_do_dia` | Autoridade de vínculo por pessoa e dia. `app/escala/alimentacao.py:240` |
| Cadastro | `_COLS_COLAB` | Gerador com filtros de empresa, praça e múltiplos postos. Cadastro atual, sem histórico temporal. `app/relatorios/views.py:1392-1403`, `:1492-1520` |

Os leitores existem, mas a afirmação de que são todos os mesmos das telas precisa de ajuste. A tela de férias tem lentes e filtros próprios. O drawer de diagnóstico chama `contexto_drawer`, enquanto a API do Haiku chama `diagnostico_escala`. — `app/ferias/views.py:24-103`, `app/colaboradores/views.py:3220-3228`, `app/api/views_mensageria.py:2021-2025`.

### O3 — Permissões

`core/ia_acoes.py` é o sítio único da declaração ferramenta → ação. A autoridade que julga a permissão é `tem_acao`. — `app/core/ia_acoes.py:1-19`, `app/colaboradores/mixins.py:322-332`.

| Assunto | Ação existente |
|---|---|
| Ausência | `ver_ausencias` — `app/ponto/views.py:2075` |
| Férias | `ver_ferias` — `app/ferias/views.py:25` |
| Escala | `ver_escalas` no mapa atual — `app/core/ia_acoes.py:34-37` |
| Cadastro | `ver_cadastro` no mapa atual — `app/core/ia_acoes.py:47-50` |
| Gerador | `ver_relatorios` — `app/relatorios/views.py:21-24` |
| Atestados Lote | `ver_relatorios`, `ver_folha` **e** `ver_ausencias` — `app/relatorios/views.py:349-354` |

A equivalência com as telas requer escolher a porta correspondente a cada consulta. `tem_acao` com argumentos múltiplos significa **OU**. O lote exige três permissões cumulativas. O recorte por usuário também precisa passar pela autoridade de visibilidade de pessoas. — `app/colaboradores/mixins.py:238-266`, `:322-332`.

Há ainda a ação singular `ver_escala` usada em Cadastro x Realidade, cuja correspondência com o catálogo precisa ser conferida antes de adotá-la. — `app/escala/views.py:23`, `:758`.

Nenhuma ação nova é evidentemente necessária para os quatro assuntos. A ação ausente exige nomeação do Ronald, conforme `app/core/ia_acoes.py:11-17`.

### O4 — Dados pessoais, saúde e auditoria

| Exposição atual | Evidência |
|---|---|
| CPF e telefone no Gerador | `app/relatorios/views.py:1395`, `:1402` |
| Descrição livre e objeto completo da ausência | `app/ponto/services/dia_decidido.py:678-685` |
| Documento original nos downloads | `app/ponto/services/atestados_lote.py:135-167` |
| Minutos no CSV de atestados | `app/ponto/services/atestados_lote.py:119-129` |
| Documento no registro principal | `app/templates/ponto/ausencias.html:171-174` |

A inclusão futura de médico, CRM e CID está registrada no ATESTADO-DADOS-NO-FORM. — `app/docs/BACKLOG.md:1505`, `:2712`, `app/docs/PROMPTS.md:2180`.

O catálogo precisa projetar somente as colunas autorizadas antes da serialização. O Gerador atual, quando recebe seleção vazia ou inválida, volta a todas as colunas. — `app/relatorios/views.py:1497-1500`.

A auditoria tem escritor único, `core.observ.evento`, e campos suficientes para usuário, ação, descrição e instante. A opção `estrito=True` permite exigir a gravação. — `app/core/observ.py:94-152`, `app/core/models.py:285-309`.

### O5 — Perguntas antigas ameaçadas pelo roteamento do item (4)

| Golden atual | Destino a preservar ou conferir |
|---|---|
| `proc_vincular_escala` | Procedimento — `eval/golden.py:72-74` |
| `ficha_escala_posto` | Ficha da pessoa — `eval/golden.py:176-178` |
| `copiloto_homonimo` | Escolha de pessoa — `eval/golden.py:309-310` |
| `argumenta_troca_de_ritmo` | Diagnóstico — `eval/golden.py:318-319` |
| `argumenta_sem_folga` | Diagnóstico e Plano de Folgas — `eval/golden.py:322-325` |
| `argumenta_turno_diferente` | Dia individual — `eval/golden.py:320-321` |
| `ferias_pode_dia_20` | Avisos, com decisão humana — `eval/golden.py:208-211` |
| `he_12x36` | HE, mesmo contendo a palavra escala — `eval/golden.py:285-287` |

O contexto atual combina blocos gerais com blocos escolhidos por palavras. Ponto, folga, batida, HE e pausa também disparam diagnóstico de escala. — `mensageria/nucleo/ferramentas.py:372-434`, `:1014-1083`.

Os chamadores são as duas portas do chat, o harness e o investigador. — `mensageria/nucleo/views.py:100-102`, `:145-147`, `eval/harness.py:35-38`, `eval/investigador.py:32-35`.

### O6 — Pessoa, período e estado da conversa

Há lugar existente para o pedido em andamento sem migration no core. A sessão Django usa banco e já guarda `intake_ia` e `proposta_ia`. — `app/config/settings/base.py:143`, `app/core/views_ia.py:93`, `:225-233`.

A busca existente resolve nome parcial e CPF, mas admite também matrícula e possui apenas empresa como filtro opcional. O recorte autorizado precisa preceder a escolha de candidatos. — `app/core/busca.py:116-149`, `CLAUDE.md:126`.

O próximo dia para férias já tem autoridade em `proximo_dia`. A faixa retrospectiva sem mês precisa do recorte declarado no aval. — `app/core/intake.py:280-325`.

### O7 — Arquivos

O Gerador existente produz CSV e PDF como attachment. O título e o nome do PDF estão fixados em colaboradores. Cabe parametrizá-los reutilizando o mesmo gerador. — `app/relatorios/views.py:1428`, `:1474-1488`, `:1535-1561`.

O PRONTO deve comparar o mesmo recorte, unidade e conjunto de linhas entre conversa e arquivo. — `app/docs/LEIS-UI.md:12-15`.

A regra do botão PDF e a conferência da permissão também permanecem aplicáveis. — `app/docs/LEIS-UI.md:39-47`, `:95-115`.

### O8 — Conselhos de escala e férias

**Escala:** o propositor já devolve `casa_hoje`, `casaria`, `dias_batidos`, vínculo e motivo. Aceita uma pessoa ou várias. A recusa cala a mesma assinatura durante 30 dias. — `app/escala/services/propositor.py:308-377`, `:382-441`, `:539-590`, `:653`.

A proposta pode permanecer representada pela assinatura na sessão. O preview e o sim já recalculam a proposta viva, cumprindo a L-042. — `app/core/views_ia.py:579-601`, `:637-654`, `app/docs/LEIS.md:92`.

**Férias:**

- Saldo — `PeriodoAquisitivo.dias_saldo`, `app/ferias/models.py:219-220`.
- Aviso prévio — `DIAS_AVISO_PREVIO`, `app/ferias/situacao.py:56`.
- Limite de concessão — `data_limite_concessao`, `app/ferias/models.py:124`.
- Padrões da ação atual — período mais antigo com saldo e até 30 dias, `app/core/views_ia.py:502-521`.
- Avisos por data — `avisos_de_agendamento`, `app/ferias/situacao.py:309-355`.

A ordenação por colegas fora é agregação nova expressamente pedida. Precisa contar pessoas distintas lendo férias e ausências pelas autoridades existentes. A viabilidade da confirmação continua sendo julgada pelo dry-run da porta de férias. — `app/ferias/services.py:337-357`, `app/ferias/views.py:246-277`.

### O9 — Diário e madrugada

O diário tem escritor único em `diario.gravar`, chamado por `copiloto.responder`. Grava ferramentas, pergunta mascarada e texto da resposta. — `mensageria/nucleo/diario.py:128-149`, `mensageria/nucleo/copiloto.py:637-639`.

Registrar o assunto elimina a classificação de falta de ferramenta. Permanecem os demais critérios legítimos de falha. — `mensageria/nucleo/diario.py:105-125`.

O cron roda `eval/noturno.py`, que chama o harness. O harness atualmente consulta oráculo, endpoint e contexto real. Portanto, os quatro casos de interpretação precisarão de um percurso específico que termine no pedido estruturado. — `app/config/crons.py:640`, `eval/noturno.py:36`, `eval/harness.py:64-86`.

### O10 — MEDIDA, PROCUREI e OMITI

| Registro | Conferência |
|---|---|
| HAIKU-OPERADOR | Confere — `app/docs/CORTES.md:904` |
| IA-DOMINIO-POR-FERRAMENTA | Continua pós-20/20 — `app/docs/CORTES.md:615`, `app/docs/BACKLOG.md:832` |
| HAIKU-INSUMO-WKGOV-V2 | Registro localizado — `app/docs/PROMPTS.md:4069` |
| ESMERIL-V2 | Registrada para o 20/20 — `app/docs/BACKLOG.md:1961` |
| O-HAIKU-INVESTIGA | Encerrada em 11/12 — `app/docs/BACKLOG.md:1298` |
| BUILDER-POR-POSTO | Fechada — `app/docs/BACKLOG.md:1909` |
| POSICAO-FERIAS-ATE-A-DATA | Fechada, e trata de outra pergunta — `app/docs/BACKLOG.md:1218` |

A IA-DOMINIO pode continuar esperando se o catálogo novo tiver a decisão de permissão no core e a migração das ferramentas antigas ficar no escopo daquela obra. O mapa compartilhado exige coordenação. — `app/core/ia_acoes.py:9-19`, `app/docs/BACKLOG.md:832`.

O corte O124 e a obra CONTADOR-ELEGIVEIS-DA-11 deveriam constar da conferência de antecedentes. — `app/docs/BACKLOG.md:1425`, `:2451`.

### O11 — Cruzamento de ARQUIVO

Além das quatro esperas declaradas, há dois cruzamentos identificáveis pelo registro:

- **CONTADOR-ELEGIVEIS-DA-11**, aberta, com alteração explícita em `eval/golden.py`. — `app/docs/BACKLOG.md:2451`.
- **IA-DOMINIO-POR-FERRAMENTA**, viva, cujo problema e mapa ficam em `core/ia_acoes.py`. — `app/docs/BACKLOG.md:832`.

A O30-F3-CONSTRUIR também consta aberta e trabalha sobre o relatório de atestados. Deve entrar no censo de arquivos antes de alterar `relatorios/views.py`. — `app/docs/BACKLOG.md:2712`, `app/relatorios/views.py:349-403`.

A regra de raias exige conferir arquivo em comum antes de construir em paralelo. — `.claude/skills/raias-e-pouso/SKILL.md:36-40`.

## CONFERENCIA ITEM POR ITEM

| Item | Veredito | Fundamento |
|---|---|---|
| (1) Catálogo | Conforme, condicionado à D4 | Fonte única e juiz antes do sítio. `CLAUDE.md:14-16`, `.claude/skills/paradas-e-avais/SKILL.md:61-63` |
| (2) Assuntos | Diverge | D2, D3 e D4. |
| (3) Quem faz o quê | Diverge quanto ao universo | D2. Permissões conforme O3. |
| (4) Quem responde | Diverge | D5. |
| (5) Pessoa e período | Conforme, com observação | O6. `app/core/views_ia.py:313-346` |
| (6) Resposta e arquivo | Conforme, com observação | O7. `app/docs/LEIS-UI.md:12-15` |
| (7) Escala | Diverge quanto à dependência | D4. |
| (8) Férias | Conforme como sugestão | O8. `app/ferias/situacao.py:309-315` |
| (9) Saúde | Conforme na restrição de dados | D2 para o universo. O4 para a auditoria. |
| (10) Diário | Condicionado ao rito | D6 e O9. |
| (11) Quem e como | Diverge quanto à construção externa | D6. RED e revisão independente conformes a `CLAUDE.md:22-23`, `:175-178`. |
| QUANDO | Emenda válida, com dependência pendente | O1 e D4. |
| Proibido | Conforme | Escritor único, escopo literal e dado de colaborador como dado. `CLAUDE.md:26-32`, `app/docs/CORTES.md:904`. |
| Pronto | Condicionado às divergências | Suite verde, mesmas fontes e preservação dos casos existentes. `CLAUDE.md:166-178`, `app/docs/LEIS-UI.md:12-15`. |

Se houver alteração do copiloto nas cascas, o smoke de front exigido pela casa também integra o rito. — `.claude/skills/front-ui/SKILL.md:15-17`.

## ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| (1) Já faz ou é produção? | Produto novo sobre leitores existentes. O catálogo combinável e a resposta determinística pedida não fazem parte do fluxo atual. `mensageria/nucleo/ferramentas.py:372-434` |
| (2) Quanto afeta? | A alteração proposta é de leitura, sem mudança de cálculo solicitada. Impacto real em produção [nao verificado]. **Falta a dispensa expressa indicada na D1.** `CLAUDE.md:263-269` |
| (3) Cabe em saída existente? | Parcialmente. Existem Gerador, propositor, histórico de ausências e ações do chat. A composição conversacional é entrega nova. `app/relatorios/views.py:1492`, `app/core/views_ia.py:579-654`, `app/ponto/services/dia_decidido.py:625` |
| (4) Depende de juiz em obra? | Sim, para o conselho de escala. D4. `app/docs/CORTES.md:1606-1615` |
| (5) Apetite | Duas voltas depois da primeira leitura, conforme o anexo. Atende à exigência de teto escrito. `CLAUDE.md:277-281` |

O encerramento ao atingir o teto está expressamente definido no aval. A dispensa do LAÇO está limitada à HAIKU-OPERADOR e consta do item (11).

## NAO VERIFICADO

- As 1.256 conversas, as 117 perguntas automáticas e as três humanas. [nao verificado]
- Impacto de zero colaboradores e zero minutos em produção. [nao verificado]
- O registro do CENTRAL-DE-ACAO-GAVETA-RESOLVE-2512-2355, citado no anexo, e seu estado atual. [nao verificado]
- O conteúdo do pacote Haiku_WK_GOV_v1_2. [nao verificado]
- Presença ou quantidade de CID e texto médico nos documentos reais. [nao verificado]
- Estado das cópias em voo e lista definitiva de arquivos que cada obra escreverá. [nao verificado]

**Destino:** devolver ao Ronald as seis divergências antes da abertura do construtor, conforme a condição expressa de conferência do aval e a ENTRADA-DE-OBRA em `CLAUDE.md:255-283`.

## 24/12 06:58 -- HISTORICO (mais de 24 h) · sessao 8af9bc09728d · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 86 de 86 | proximo: confrontar as respostas pela regra com os resultados dos sistemas | onde: app/docs/LEIS.md:119

**Critérios da leitura**

- A jornada pertence ao dia de início, inclusive quando atravessa a meia-noite ou alcança feriado. L-085 — LEIS.md:119.
- O dia e os marcos da célula são dados declarados. O papel da batida decorre dos marcos e do instante. L-020 e L-087 — LEIS.md:71,121.
- Folga trabalhada é reconhecida pela lei. A inversão recorrente dos plantões constitui divergência de cadastro a esclarecer. CORTES.md:807; LEIS.md:124.
- A falta exclusiva de intervalo permite reconhecer a jornada com entrada e saída batidas. L-033 — LEIS.md:83.
- As horas abaixo reproduzem os minutos da ficha fornecida, identificada pelo número de cada caso. A confirmação independente dos dados de produção está [nao verificado].

As referências abreviadas a LEIS.md e CORTES.md correspondem aos arquivos em `app/docs/`. Quando aparecem duas datas alternativas na coluna jornada, a atribuição das batidas permanece [nao verificado].

| n | batidas que decidem (DD/MM HH:MM) | jornada: DIA → batidas dela | dia certo entre as datas em questão | lei (L-NNN ou corte, arquivo:linha) | balde | o que falta |
|---:|---|---|---|---|---|---|
| 1 | 03/10 18:55, 03/10 22:00, 03/10 23:00, 04/10 08:59 | 03/10: 18:55 22:00 23:00 08:59 | 03/10 | L-085, L-097 (LEIS.md:119,117) | DECIDIDO | — |
| 2 | 06/10 02:00 S, 06/10 03:00 E, 06/10 07:01 S | 05/10 ou 06/10: 02:00 03:00 07:01 | 05/10 ou 06/10 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 3 | 10/10 02:00 S, 10/10 03:00 E, 10/10 07:01 S | 09/10 ou 10/10: 02:00 03:00 07:01 | 09/10 ou 10/10 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 4 | 15/11 02:00 S, 15/11 03:00 E, 15/11 07:01 S | 14/11 ou 15/11: 02:00 03:00 07:01 | 14/11 ou 15/11 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 5 | 15/12 02:00 S, 15/12 03:00 E, 15/12 07:01 S | 14/12 ou 15/12: 02:00 03:00 07:01 | 14/12 ou 15/12 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 6 | 21/09 07:00 S retroativa | 20/09 ou 21/09: 07:00 | 20/09 ou 21/09 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada e marcas intermediárias |
| 7 | 03/10 18:55, 04/10 08:39 | 03/10: 18:55 08:39 | 03/10 | L-085, L-097 (LEIS.md:119,117) | DECIDIDO | — |
| 8 | 11/11 15:58, 11/11 18:36, 11/11 19:37, 12/11 00:00 S, 12/11 00:05 E, 12/11 16:05 S, 12/11 18:45 E, 12/11 19:46 S, 13/11 00:00 E | 11/11: 15:58 18:36 19:37 00:00; 12/11: sequência 00:05 16:05 18:45 19:46 00:00 com atribuição pendente | 11/11 ou 12/11 para a sequência anômala | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Identificar a extra de 00:05 e os papéis das demais marcas |
| 9 | 05/12 15:57, 05/12 18:39, 05/12 19:43, 06/12 00:02; 06/12 15:58, 06/12 18:45, 06/12 19:46, 07/12 00:00 | 05/12: 15:57 18:39 19:43 00:02; 06/12: 15:58 18:45 19:46 00:00 | 05/12 para a folga trabalhada; 06/12 para a jornada seguinte | L-085 (LEIS.md:119); NOTURNO-FOLGA-E-ENTRADA (CORTES.md:807) | DECIDIDO | — |
| 10 | 12/12 15:55, 12/12 18:34, 12/12 19:35, 13/12 00:04; 13/12 15:56, 13/12 18:35, 13/12 19:37, 14/12 00:01 | 12/12: 15:55 18:34 19:35 00:04; 13/12: 15:56 18:35 19:37 00:01 | 12/12 e 13/12, respectivos inícios | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 11 | 19/12 15:55, 19/12 18:34, 19/12 19:35, 20/12 00:01 | 19/12: 15:55 18:34 19:35 00:01 | 19/12 | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 12 | 10/12 06:00 E retratada, 10/12 06:00 S apurável | 09/12 ou 10/12: 06:00 S | 09/12 ou 10/12 | L-025, L-085, L-099 (LEIS.md:76,119,124) | BATIDA | Entrada inicial apurável |
| 13 | 28/10 18:54 E, 28/10 19:01 S, 29/10 07:00 S | 28/10: 18:54 19:01 07:00 com uma marca excedente ou saída órfã | 28/10 para o possível plantão; 29/10 se a saída for avulsa | L-087, L-085 (LEIS.md:121,119); CORTES.md:463 | BATIDA | Identificar a marca indevida e confirmar a saída efetiva |
| 14 | 10/10 18:59, 11/10 01:00, 11/10 02:00, 11/10 06:55; 11/10 18:55, 12/10 01:00, 12/10 02:00, 12/10 06:55 | 10/10: 18:59 01:00 02:00 06:55; 11/10: 18:55 01:00 02:00 06:55 | 10/10 e 11/10, respectivos plantões | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 15 | 22/10 17:56, 23/10 05:58 | 22/10: 17:56 05:58 | 22/10 | L-020, L-085, L-099 (LEIS.md:71,119,124) | CADASTRO | Paridade do vínculo regenerado |
| 16 | 03/11 18:07 E, 04/11 00:35 S, 04/11 06:09 E | 03/11: 18:07 00:35; 06:09 com atribuição pendente | 03/11 ou 04/11 para a última marca | L-087, L-085, L-099 (LEIS.md:121,119,124) | BATIDA | Papel e pertencimento de 06:09 |
| 17 | 10/11 18:55, 10/11 23:01, 11/11 00:07, 11/11 06:52 | 10/11: 18:55 23:01 00:07 06:52 | 10/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase declarada do 12x36 |
| 18 | 12/11 18:56, 13/11 06:52; 13/11 19:02, 13/11 23:00, 14/11 00:03 | 12/11: 18:56 06:52; 13/11: 19:02 23:00 00:03, aberta | 12/11 para o par fechado; 13/11 para a aberta | L-085, L-033, L-099 (LEIS.md:119,83,124) | BATIDA | Saída final da jornada de 13/11; fase da escala também divergente |
| 19 | 14/11 18:54, 14/11 23:00, 15/11 00:01, 15/11 06:55 | 14/11: 18:54 23:00 00:01 06:55 | 14/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 20 | 16/11 18:56, 17/11 06:55 | 16/11: 18:56 06:55 | 16/11 | L-085, L-033, L-099 (LEIS.md:119,83,124) | CADASTRO | Fase do 12x36 |
| 21 | 18/11 18:56, 18/11 23:00, 19/11 00:01, 19/11 06:53 | 18/11: 18:56 23:00 00:01 06:53 | 18/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 22 | 20/11 19:01, 20/11 23:02, 21/11 00:01, 21/11 06:51 | 20/11: 19:01 23:02 00:01 06:51 | 20/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 23 | 20/11 19:01, 20/11 23:02, 21/11 00:01, 21/11 06:51 | 20/11: 19:01 23:02 00:01 06:51 | 20/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 24 | 22/11 18:55, 22/11 23:00, 23/11 00:00, 23/11 06:48 | 22/11: 18:55 23:00 00:00 06:48 | 22/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 25 | 24/11 18:54, 24/11 23:04, 25/11 00:10, 25/11 06:51 | 24/11: 18:54 23:04 00:10 06:51 | 24/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 26 | 28/11 18:57, 29/11 07:10; 29/11 18:58, 30/11 01:10, 30/11 02:01, 30/11 07:03 | 28/11: 18:57 07:10; 29/11: 18:58 01:10 02:01 07:03 | 28/11 e 29/11, respectivos inícios | L-085, L-033 (LEIS.md:119,83); CORTES.md:807 | DECIDIDO | — |
| 27 | 21/11 21:00, 22/11 02:02, 22/11 03:01, 22/11 05:00; 22/11 21:00, 23/11 02:00, 23/11 03:00, 23/11 05:00 | 21/11: 21:00 02:02 03:01 05:00; 22/11: 21:00 02:00 03:00 05:00 | 21/11 e 22/11, respectivos inícios | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Ciclo e horário efetivos |
| 28 | 23/11 20:59, 24/11 02:00, 24/11 03:00, 24/11 05:00; 24/11 21:00, 25/11 02:00, 25/11 03:00, 25/11 05:00 | 23/11: 20:59 02:00 03:00 05:00; 24/11: 21:00 02:00 03:00 05:00 | 23/11 e 24/11 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Ciclo e horário efetivos |
| 29 | 25/11 21:00, 26/11 02:02, 26/11 03:03, 26/11 05:00 | 25/11: 21:00 02:02 03:03 05:00 | 25/11 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Ciclo e horário efetivos |
| 30 | 27/11 21:00, 28/11 03:00 E, 28/11 05:03 S; 28/11 21:00, 29/11 02:00, 29/11 03:08, 29/11 05:00 | 27/11: 21:00 03:00 05:03, furo de pausa; 28/11: 21:00 02:00 03:08 05:00 | 27/11 e 28/11 | L-085, L-033, L-099 (LEIS.md:119,83,124) | CADASTRO | Ciclo e horário efetivos |
| 31 | 01/12 21:00, 02/12 02:00, 02/12 03:00, 02/12 05:00; 02/12 21:00, 03/12 02:00, 03/12 03:00, 03/12 05:00 | 01/12: 21:00 02:00 03:00 05:00; 02/12: 21:00 02:00 03:00 05:00 | 01/12 e 02/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Ciclo e horário efetivos |
| 32 | 05/12 21:14, 06/12 02:00, 06/12 03:00, 06/12 05:00; 06/12 21:00, 07/12 02:04, 07/12 05:01 | 05/12: 21:14 02:00 03:00 05:00; 06/12: 21:00 02:04 05:01, furo de pausa | 05/12 e 06/12 | L-085, L-033, L-099 (LEIS.md:119,83,124) | CADASTRO | Ciclo e horário efetivos |
| 33 | 09/12 21:00, 10/12 02:01, 10/12 03:00, 10/12 05:00, 10/12 06:11 E | 09/12: 21:00 02:01 03:00 05:00; 06:11 sem par confirmado | 09/12 para a fechada; 09/12 ou 10/12 para 06:11 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Saída correspondente ou validade da entrada 06:11 |
| 34 | 12/12 19:13, 13/12 01:00, 13/12 02:00, 13/12 07:00, 13/12 11:00 E | 12/12: 19:13 01:00 02:00 07:00; 11:00 sem par confirmado | 12/12 para a fechada; 12/12 ou 13/12 para 11:00 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Saída correspondente ou validade de 11:00 |
| 35 | 23/11 18:49, 24/11 06:55, 24/11 18:50 E retroativa | 23/11: 18:49 06:55; 24/11: 18:50, aberta | 23/11 para a fechada; 24/11 para a aberta | L-085, L-099 (LEIS.md:119,124) | BATIDA | Saída do dia 24 e confirmação da entrada retroativa |
| 36 | 24/11 18:50 E retroativa, 25/11 18:52 E, 26/11 07:01 S | 25/11: 18:52 07:01; 24/11: 18:50 sem fechamento | 25/11 para o par; 24/11 permanece aberto | L-085, L-099 (LEIS.md:119,124); CORTES.md:1506 | BATIDA | Saída da entrada retroativa ou sua validade |
| 37 | 27/11 18:48, 28/11 07:01 | 27/11: 18:48 07:01 | 27/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Paridade do 12x36 |
| 38 | 29/11 18:56, 30/11 06:55 | 29/11: 18:56 06:55 | 29/11 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 39 | 01/12 18:53, 02/12 06:58 | 01/12: 18:53 06:58 | 01/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 40 | 03/12 19:00, 04/12 07:00 | 03/12: 19:00 07:00 | 03/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 41 | 05/12 18:53, 06/12 07:00 | 05/12: 18:53 07:00 | 05/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 42 | 07/12 18:53, 08/12 07:02 | 07/12: 18:53 07:02 | 07/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 43 | 09/12 18:55, 10/12 07:02 | 09/12: 18:55 07:02 | 09/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 44 | 13/12 18:55, 14/12 07:02 | 13/12: 18:55 07:02 | 13/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 45 | 15/12 18:56, 16/12 06:59 | 15/12: 18:56 06:59 | 15/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 46 | 17/12 18:57, 18/12 06:57 | 17/12: 18:57 06:57 | 17/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 47 | 19/12 18:51, 20/12 06:59 | 19/12: 18:51 06:59 | 19/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 48 | 08/12 18:04, 08/12 23:54, 09/12 01:05, 09/12 05:58 | 08/12: 18:04 23:54 01:05 05:58 | 08/12 | L-084, L-085 (LEIS.md:118,119) | CADASTRO | Horário declarado das duas pontas |
| 49 | 20/12 20:29, 20/12 21:29, 20/12 22:30, 21/12 02:01 | 20/12: 20:29 21:29 22:30 02:01 | 20/12 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Confirmar plantão excepcional na folga ou alteração da escala de 21/12 |
| 50 | 17/12 18:57, 18/12 03:01, 18/12 04:01, 18/12 07:00 | 17/12: 18:57 03:01 04:01 07:00 | 17/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Fase do 12x36 |
| 51 | 19/12 18:57, 20/12 02:15, 20/12 07:13 | 19/12: 18:57 02:15 07:13, furo de pausa | 19/12 | L-085, L-033, L-099 (LEIS.md:119,83,124) | CADASTRO | Fase do 12x36 |
| 52 | 13/11 01:59 S retratada, 13/11 02:55 E retratada, 13/11 07:00 S apurável | 12/11 ou 13/11: 07:00 S | 12/11 ou 13/11 | L-025, L-085, L-099 (LEIS.md:76,119,124) | BATIDA | Entrada inicial apurável |
| 53 | 18/12 10:35, 18/12 10:41; 18/12 18:56, 19/12 00:00, 19/12 01:00, 19/12 06:55 | 18/12: par 10:35 10:41; sequência noturna 18:56 00:00 01:00 06:55 | 18/12 | L-084, L-085 (LEIS.md:118,119) | CADASTRO | Horário real do plantão e natureza do par curto |
| 54 | 18/12 10:40 E, 18/12 18:55 S, 18/12 23:05 E, 19/12 00:05 E, 19/12 06:54 S | 18/12: 10:40 18:55; sequência 23:05 00:05 06:54 com atribuição pendente | 18/12 ou 19/12 para a sequência noturna | L-087, L-085, L-099 (LEIS.md:121,119,124) | BATIDA | Determinar entrada e pausa efetivas |
| 55 | 20/12 18:54, 20/12 23:21, 21/12 00:22, 21/12 06:55 | 20/12: 18:54 23:21 00:22 06:55 | 20/12 | L-085 (LEIS.md:119) | DECIDIDO | — |
| 56 | 17/12 17:50, 18/12 02:00, 18/12 02:35, 18/12 02:59 S, 18/12 05:59 S, 18/12 17:57 E | 17/12: 17:50 02:00 02:35 02:59/05:59; 18/12: 17:57, aberta | 17/12 para o plantão iniciado; 18/12 para a entrada seguinte | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Identificar saída final, marca excedente e saída da jornada de 18/12 |
| 57 | 17/12 19:02, 18/12 06:59 | 17/12: 19:02 06:59 | 17/12 | L-085, L-112, L-099 (LEIS.md:119,162,124) | CADASTRO | Admissão/vigência anterior ao início batido |
| 58 | 18/12 10:40 E, 18/12 19:16 S, 19/12 00:55 E, 19/12 01:58 S, 19/12 07:08 S | 18/12: 10:40 19:16; 18/12 ou 19/12: 00:55 01:58 07:08 | 18/12 ou 19/12 para o trecho da madrugada | L-085, L-087, L-099 (LEIS.md:119,121,124); CORTES.md:810 | BATIDA | Saída/retorno efetivos; confirmar trabalho anterior à admissão |
| 59 | 20/12 19:15 E, 21/12 00:18 E, 21/12 01:18 S, 21/12 06:53 S | 20/12: 19:15 00:18 01:18 06:53, papéis pendentes | 20/12 ou 21/12 para o trecho contestado | L-087, L-085, L-099 (LEIS.md:121,119,124) | BATIDA | Confirmar marcas invertidas; célula de início sem marcos por folga |
| 60 | 31/10 02:00 S, 31/10 03:00 E, 31/10 07:02 S, todas retroativas | 30/10 ou 31/10: 02:00 03:00 07:02 | 30/10 ou 31/10 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 61 | 02/11 02:01 S, 02/11 03:00 E, 02/11 07:01 S, todas retroativas | 01/11 ou 02/11: 02:01 03:00 07:01 | 01/11 ou 02/11 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 62 | 06/10 18:50, 07/10 10:03 | 06/10: 18:50 10:03 | 06/10 | L-084, L-085, L-097 (LEIS.md:118,119,117) | DECIDIDO | — |
| 63 | 31/10 21:34, 01/11 06:34; 01/11 17:30, 02/11 06:30 | 31/10: 21:34 06:34; 01/11: 17:30 06:30 se separada; alternativa de reunião em 31/10 | 31/10 ou 01/11 para o segundo par | L-085, L-132 (LEIS.md:119,155); CORTES.md:810,813 | LEI NAO RESPONDE | Alcance do corte de 11 h diante de dois plantões completos e do teto de 26 h |
| 64 | 04/12 21:34, 05/12 06:34; 05/12 21:31, 06/12 06:31 | 04/12: 21:34 06:34; 05/12: 21:31 06:31 | 04/12 e 05/12 | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 65 | 06/12 17:34, 07/12 06:34; 07/12 21:32, 08/12 06:32 | 06/12: 17:34 06:34; 07/12: 21:32 06:32 | 06/12 e 07/12 | L-085 (LEIS.md:119); CORTES.md:807,810 | DECIDIDO | — |
| 66 | 12/12 21:33, 13/12 06:33; 13/12 17:30, 14/12 06:32; 14/12 21:33, 15/12 06:33 | 13/12: 17:30 06:32 se separada; alternativa de reunião em 12/12; 14/12: 21:33 06:33 | 13/12 ou 12/12 para o primeiro trecho, sendo 12/12 fora das datas propostas; 14/12 para o seguinte | L-085 (LEIS.md:119); CORTES.md:810,813 | LEI NAO RESPONDE | Alcance do corte de 11 h diante de dois plantões completos e do teto de 26 h |
| 67 | 29/10 18:56 E, 30/10 00:33 E, 30/10 01:31 S, 30/10 07:06 E | 29/10: 18:56; 00:33 01:31 07:06 com papéis pendentes | 29/10 ou 30/10 para as marcas da madrugada | L-032, L-087, L-115 (LEIS.md:82,121,158) | BATIDA | Identificar a pausa e a saída com tipos invertidos e marcas afastadas |
| 68 | 12/12 21:26, 13/12 08:02; 13/12 18:26, 14/12 06:26 | 12/12: 21:26 08:02; 13/12: 18:26 06:26 se separada; alternativa de reunião em 12/12 | 12/12 ou 13/12 para o segundo par | L-085 (LEIS.md:119); CORTES.md:810,813 | LEI NAO RESPONDE | Alcance do corte de 11 h diante de dois plantões completos e do teto de 26 h |
| 69 | 05/12 18:45 E, 08/12 06:56 E | 07/12 ou 08/12: 06:56 com papel pendente | 07/12 ou 08/12 | L-087, L-085, L-099 (LEIS.md:121,119,124) | BATIDA | Entrada e saída efetivas do plantão de 07/12 |
| 70 | 17/10 18:53, 18/10 03:36, 18/10 04:35, 18/10 06:55; 18/10 18:53, 19/10 03:37, 19/10 04:37, 19/10 06:55 | 17/10: 18:53 03:36 04:35 06:55; 18/10: 18:53 03:37 04:37 06:55 | 17/10 e 18/10 | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 71 | 29/09 18:58, 30/09 02:02, 30/09 02:59, 30/09 07:06 | 29/09: 18:58 02:02 02:59 07:06 | 29/09 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Paridade do vínculo iniciado em 28/09 |
| 72 | 01/10 18:58, 02/10 01:09, 02/10 02:02, 02/10 07:05 | 01/10: 18:58 01:09 02:02 07:05 | 01/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 73 | 03/10 18:56, 04/10 01:14, 04/10 02:03, 04/10 07:11 | 03/10: 18:56 01:14 02:03 07:11 | 03/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 74 | 05/10 19:05, 06/10 01:01, 06/10 01:50, 06/10 07:04 | 05/10: 19:05 01:01 01:50 07:04 | 05/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 75 | 07/10 18:58, 08/10 02:01, 08/10 03:00, 08/10 07:02 | 07/10: 18:58 02:01 03:00 07:02 | 07/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 76 | 09/10 18:58, 10/10 01:56, 10/10 02:55, 10/10 07:01 | 09/10: 18:58 01:56 02:55 07:01 | 09/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 77 | 11/10 18:57, 12/10 02:09, 12/10 03:05, 12/10 07:05 | 11/10: 18:57 02:09 03:05 07:05 | 11/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 78 | 13/10 18:47, 14/10 02:06, 14/10 03:04, 14/10 06:58 | 13/10: 18:47 02:06 03:04 06:58 | 13/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 79 | 03/10 19:26, 04/10 07:30; 04/10 19:24, 05/10 07:32 | 03/10: 19:26 07:30; 04/10: 19:24 07:32 | 03/10 e 04/10 | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 80 | 26/09 06:02 S retroativa | 25/09 ou 26/09: 06:02 | 25/09 ou 26/09 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 81 | 24/09 02:32 E, 24/09 03:24 S, 24/09 05:00 S | 23/09 ou 24/09: 02:32 03:24 05:00 | 23/09 ou 24/09 | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Entrada inicial e papel das três marcas |
| 82 | 24/10 03:00 S, 24/10 04:00 S, 24/10 05:12 E; 25/10 02:32 E, 25/10 03:31 S, 25/10 04:57 S | 23/10: início 21:12, cauda pendente; 24/10 ou 25/10: 02:32 03:31 04:57 | 24/10 ou 25/10 | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Entrada inicial e marcas invertidas das duas sequências |
| 83 | 25/10 02:32 E, 25/10 03:31 S, 25/10 04:57 S, 26/10 02:27 E | 25/10 ou 26/10: 02:27 isolada; sequência de 25/10 com abertura pendente | 25/10 ou 26/10 | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Aberturas, saída e papéis das marcas |
| 84 | 26/10 02:27 E, 27/10 02:39 E, 27/10 03:40 S, 27/10 05:01 S; 27/10 21:08, 28/10 02:40, 28/10 03:43, 28/10 05:00 | 26/10 ou 27/10: 02:39 03:40 05:01; 27/10: 21:08 02:40 03:43 05:00 | 26/10 ou 27/10 para a madrugada; 27/10 para a noite | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Entrada inicial da primeira sequência e destino de 02:27 |
| 85 | 31/10 20:58 E, 31/10 21:00 E, 01/11 02:59 S, 01/11 04:01 S, 01/11 05:08 E; 02/11 02:47 E, 02/11 03:47 S, 02/11 05:09 S | 31/10: abertura duplicada e cauda de papéis pendentes; 01/11 ou 02/11: 02:47 03:47 05:09; 02/11: nova entrada às 21:15 | 01/11 ou 02/11 para a madrugada de 02/11 | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Entrada inicial de 01/11 e identificação das duplicadas/invertidas |
| 86 | 14/11 18:31, 15/11 04:30, 15/11 05:30, 15/11 06:33 | 14/11: 18:31 04:30 05:30 06:33 | 14/11 | L-085, L-084 (LEIS.md:119,118); CORTES.md:813 | DECIDIDO | — |

### Contagem por balde

| Balde | Casos |
|---|---:|
| DECIDIDO | 14 |
| BATIDA | 29 |
| CADASTRO | 40 |
| LEI NAO RESPONDE | 3 |
| **Total** | **86** |

Contagem da tabela, incluindo as ocorrências repetidas em competências diferentes.

### Perguntas de lei distintas

1. Quando dois plantões noturnos completos estão separados por descanso inferior a 11 horas, e sua reunião ultrapassaria 26 horas desde o primeiro início, prevalece o corte de separação pelo descanso ou o teto de duração? A L-085 depende da identificação da jornada. O corte de 26 horas está escrito, mas seu alcance nessa reunião de dois plantões permanece [nao verificado]. **Casos 63, 66 e 68 — 2 pessoas.** LEIS.md:119; CORTES.md:810,813.

**Nota de execução.** Uma janela de 165 linhas em LEIS.md ultrapassou o limite de leitura solicitado. A resposta utili

[truncado em 20000 de 20093 caracteres]

## 24/12 06:56 -- HISTORICO (mais de 24 h) · sessao f34f7f196651 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 69 de 69 | proximo: parte 3 de 5 | onde: app/docs/LEIS.md:119

**DIA-DA-BATIDA-JUIZ-UNICO — Item (2), parte 2 de 5**

Fonte dos fatos: anexo `x_1_ficha.md`, identificado pelo número de cada caso. Numeração das linhas do anexo [nao verificado]. As referências a `LEIS.md` e `CORTES.md` correspondem aos arquivos em `app/docs/`.

A folga trabalhada pode constituir jornada própria. A divergência comprovada de cadastro recebe o balde CADASTRO. O tipo gravado da batida cede ao papel identificado pelos marcos declarados. (CORTES.md:807, CORTES.md:733, LEIS.md:124, LEIS.md:121)

| n | batidas que decidem (DD/MM HH:MM) | jornada: DIA -> batidas dela | dia certo entre as datas em questão | lei (L-NNN ou corte, arquivo:linha) | balde | o que falta |
|---|---|---|---|---|---|---|
| 87 | 27/11 18:20, 28/11 01:00, 02:00, 06:28 | 27/11: 18:20 01:00 02:00 06:28; 28/11: nenhuma | 27/11 | L-085 LEIS.md:119; L-087 LEIS.md:121 | DECIDIDO | |
| 88 | 08/11 18:57, 09/11 06:58 | 08/11: 18:57 06:58; 09/11: nenhuma | 08/11 | L-085 LEIS.md:119; CORTES.md:807 | DECIDIDO | |
| 89 | 30/10 02:00, 03:00, 06:00 | 29/10 ou 30/10: 02:00 03:00 06:00, início indeterminado | 29/10 ou 30/10; marcos favorecem 29/10 | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada de 29/10 |
| 90 | 03/11 02:00 S, 02:00 E, 03:02 S, 06:00 S, 22:00 E; 04/11 02:00, 03:00, 06:00 | 02/11 ou 03/11: grupo da madrugada pendente; 03/11: 22:00 02:00 03:00 06:00 | 02/11 ou 03/11 para madrugada; 03/11 para turno das 22:00 | L-085 LEIS.md:119; L-087 LEIS.md:121; L-088 LEIS.md:122 | BATIDA | Entrada inicial e confirmação das marcas das 02:00 |
| 91 | 24/10 15:22, 20:02, 21:02; 25/10 02:55, 14:50, 20:00, 21:00; 26/10 02:50 | 24/10: 15:22 20:02 21:02 02:55; 25/10: 14:50 20:00 21:00 02:50 | 24/10 para primeira jornada; 25/10 para segunda | L-085 LEIS.md:119; CORTES.md:807 | DECIDIDO | |
| 92 | 16/10 02:15, 03:15, 05:00, 20:59; 17/10 02:15, 03:15, 05:00 | 15/10 ou 16/10: primeira madrugada sem início; 16/10: 20:59 02:15 03:15 05:00 | 15/10 ou 16/10 para primeira madrugada | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada de 15/10 |
| 93 | 22/11 02:22, 03:22, 05:00 | 21/11 ou 22/11: 02:22 03:22 05:00, início pendente | 21/11 ou 22/11; marcos favorecem 21/11 | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada de 21/11 |
| 94 | 01/12 02:29, 03:29, 05:00, 20:59; 02/12 02:20, 05:00 | 30/11 ou 01/12: 02:29 03:29 05:00; 01/12: 20:59 02:20 05:00, intervalo incompleto | 30/11 ou 01/12 para primeira madrugada | L-085 LEIS.md:119; L-088 LEIS.md:122; L-033 LEIS.md:83 | BATIDA | Entrada de 30/11 |
| 95 | 13/11 19:07; 14/11 02:00, 04:11, 05:11, 07:03, 07:04 | 13/11: 19:07 02:00, demais marcas pendentes; 14/11: jornada própria indeterminada | 13/11 para início; 13/11 ou 14/11 para marcas excedentes | L-085 LEIS.md:119; L-087 LEIS.md:121 | BATIDA | Identificar retorno, saída e marcas excedentes |
| 96 | 10/11 21:54; 11/11 03:35, 04:31, 06:00 | 10/11: 21:54 03:35 04:31 06:00; 11/11: nenhuma | 10/11 | L-085 LEIS.md:119; L-087 LEIS.md:121; L-032 LEIS.md:82 | DECIDIDO | |
| 97 | 19/12 03:01, 04:00, 07:00, 21:30; 20/12 03:08, 04:30, 07:00 | 18/12 ou 19/12: primeira madrugada; 19/12: 21:30 03:08 04:30 07:00 | 18/12 ou 19/12 para primeira madrugada | L-085 LEIS.md:119; L-087 LEIS.md:121; L-088 LEIS.md:122 | BATIDA | Entrada de 18/12 |
| 98 | 19/12 21:30; 20/12 03:08, 04:30, 07:00, 22:13; 21/12 03:00, 04:32, 07:00 | 19/12: 21:30 03:08 04:30 07:00; 20/12: 22:13 03:00 04:32 07:00 | 19/12 para primeira jornada; 20/12 para segunda | L-085 LEIS.md:119; L-087 LEIS.md:121; L-032 LEIS.md:82 | DECIDIDO | |
| 99 | 17/12 18:50; 18/12 00:00, 01:00, 07:00 | 17/12: 18:50 00:00 01:00 07:00; 18/12: nenhuma | 17/12 | L-085 LEIS.md:119; L-089 LEIS.md:123; CORTES.md:807 | DECIDIDO | |
| 100 | 04/12 21:04; 05/12 00:00, 01:00, 05:01, 21:02; 06/12 00:06, 01:00, 05:00 | 04/12: 21:04 00:00 01:00 05:01; 05/12: 21:02 00:06 01:00 05:00 | 04/12 para folga trabalhada; 05/12 para jornada seguinte | L-085 LEIS.md:119; END-L2 CORTES.md:733; L-099 LEIS.md:124 | CADASTRO | Folga materializada de 04/12 |
| 101 | 11/12 21:02; 12/12 00:00, 01:00, 05:00, 21:01; 13/12 00:05, 01:00, 05:00 | 11/12: 21:02 00:00 01:00 05:00; 12/12: 21:01 00:05 01:00 05:00 | 11/12 para folga trabalhada; 12/12 para jornada seguinte | L-085 LEIS.md:119; END-L2 CORTES.md:733; L-099 LEIS.md:124 | CADASTRO | Folga materializada de 11/12 |
| 102 | 18/12 20:26; 19/12 00:01, 01:02, 05:27, 20:20; 20/12 00:00, 01:01, 05:25 | 18/12: 20:26 00:01 01:02 05:27; 19/12: 20:20 00:00 01:01 05:25 | 18/12 para folga trabalhada; 19/12 para jornada seguinte | L-085 LEIS.md:119; END-L2 CORTES.md:733; L-099 LEIS.md:124 | CADASTRO | Folga materializada de 18/12 |
| 103 | 20/12 20:42; 21/12 00:00, 01:00, 05:24, 20:28; 22/12 00:00, 01:00, 05:25 | 20/12: 20:42 00:00 01:00 05:24; 21/12: 20:28 00:00 01:00 05:25 | 20/12 para folga trabalhada; 21/12 para jornada seguinte | L-085 LEIS.md:119; END-L2 CORTES.md:733; L-099 LEIS.md:124 | CADASTRO | Folga declarada de 20/12 |
| 104 | 16/12 18:53, 22:00; 17/12 06:57 | 16/12: 18:53 22:00 06:57, retorno do intervalo ausente; 17/12: nenhuma | 16/12 | L-085 LEIS.md:119; L-033 LEIS.md:83 | DECIDIDO | |
| 105 | 09/11 18:46; 10/11 06:46, 18:57; 11/11 06:57 | 09/11: 18:46 06:46; 10/11: 18:57 06:57 | 09/11 para primeira jornada; 10/11 para segunda | L-085 LEIS.md:119; CORTES.md:807 | DECIDIDO | |
| 106 | 22/09 01:00 S | 21/09 ou 22/09: marca isolada 01:00 | 21/09 ou 22/09 | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada e demais marcos da jornada |
| 107 | 06/11 18:00; 07/11 01:00, 02:00, 06:01, 08:00 | 06/11: 18:00 01:00 02:00 06:01; 07/11: 08:00 espúria, jornada anterior completa | 06/11 para jornada; 07/11 para espúria | L-085 LEIS.md:119; RESPOSTA-LEI-A-TELA CORTES.md:778; CORTES.md:463 | DECIDIDO | |
| 108 | 14/12 18:00; 15/12 01:00, 02:00, 05:59 | 14/12: 18:00 01:00 02:00 05:59; 15/12: nenhuma | 14/12 | L-085 LEIS.md:119; L-087 LEIS.md:121 | DECIDIDO | |
| 109 | 18/12 18:00; 19/12 01:00, 01:59, 06:00, 08:00 | 18/12: 18:00 01:00 01:59 06:00; 19/12: 08:00 espúria, jornada anterior completa | 18/12 para jornada; 19/12 para espúria | L-085 LEIS.md:119; RESPOSTA-LEI-A-TELA CORTES.md:778; CORTES.md:463 | DECIDIDO | |
| 110 | 03/10 18:31, 23:02; 04/10 00:00, 08:04 | 03/10: 18:31 23:02 00:00 08:04; 04/10: nenhuma | 03/10 | L-085 LEIS.md:119; PAR-PELO-TURNO-V2 CORTES.md:773; CORTES.md:813 | DECIDIDO | |
| 111 | 31/10 18:40, 22:32; 01/11 00:00, 06:37 | 31/10: 18:40 22:32 00:00 06:37; 01/11: nenhuma | 31/10 | L-085 LEIS.md:119; PAR-PELO-TURNO-V2 CORTES.md:773 | DECIDIDO | |
| 112 | 04/12 00:42, 01:37, 05:54 | 03/12 ou 04/12: 00:42 01:37 05:54, início pendente | 03/12 ou 04/12; marcos favorecem 03/12 | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada de 03/12 |
| 113 | 10/12 00:22 E, 01:21 S, 05:57 S | 09/12 ou 10/12: 00:22 01:21 05:57, início pendente | 09/12 ou 10/12 | L-085 LEIS.md:119; L-087 LEIS.md:121; L-088 LEIS.md:122 | BATIDA | Entrada inicial e confirmação dos marcos |
| 114 | 02/10 18:30; 03/10 01:01, 02:32, 06:34, 06:56 | 02/10: 18:30 01:01 02:32 06:34; 06:56 sem atribuição conclusiva | 02/10 para jornada; 02/10 ou 03/10 para 06:56 | L-085 LEIS.md:119; L-088 LEIS.md:122; CORTES.md:778 | BATIDA | Confirmar finalidade da marca 06:56 |
| 115 | 18/10 18:30; 19/10 01:01, 02:02, 06:32, 06:56 | 18/10: 18:30 01:01 02:02 06:32; 19/10: 06:56 espúria, jornada anterior completa | 18/10 para jornada; 19/10 para espúria | L-085 LEIS.md:119; RESPOSTA-LEI-A-TELA CORTES.md:778; CORTES.md:463 | DECIDIDO | |
| 116 | 08/11 18:55; 09/11 06:58, 18:57; 10/11 07:02 | 08/11: 18:55 06:58; 09/11: 18:57 07:02 | 08/11 para primeira jornada; 09/11 para segunda | L-085 LEIS.md:119; CORTES.md:807 | DECIDIDO | |
| 117 | 14/12 18:59; 15/12 06:56, 18:56; 16/12 07:00 | 14/12: 18:59 06:56; 15/12: 18:56 07:00 | 14/12 para primeira jornada; 15/12 para segunda | L-085 LEIS.md:119; CORTES.md:807 | DECIDIDO | |
| 118 | 02/10 19:09; 03/10 07:00, 19:01; 04/10 00:02, 01:10, 07:00 | 02/10: 19:09 07:00; 03/10: 19:01 00:02 01:10 07:00 | 02/10 para primeira jornada; 03/10 para segunda | L-085 LEIS.md:119; CORTES.md:807 | DECIDIDO | |
| 119 | 01/11 18:59; 02/11 07:03, 19:00; 03/11 00:09, 01:09, 06:59 | 01/11: 18:59 07:03; 02/11: 19:00 00:09 01:09 06:59 | 01/11 para primeira jornada; 02/11 para segunda | L-085 LEIS.md:119; CORTES.md:807 | DECIDIDO | |
| 120 | 03/11 00:15 E, 01:29 E, 07:00 S | 02/11 ou 03/11: 00:15 01:29 07:00, início pendente | 02/11 ou 03/11 | L-085 LEIS.md:119; L-087 LEIS.md:121; L-088 LEIS.md:122 | BATIDA | Entrada de 02/11 e confirmação da pausa |
| 121 | 08/12 18:57; 09/12 00:00, 01:10, 06:59 | 08/12: 18:57 00:00 01:10 06:59; 09/12: nenhuma | 08/12 | L-085 LEIS.md:119; L-087 LEIS.md:121; L-032 LEIS.md:82 | DECIDIDO | |
| 122 | 20/09 22:56 E; 21/09 02:26 E, 03:26 S, 06:56 E, 23:15 S; 22/09 01:56 E, 02:56 S | 20/09 ou 21/09: 22:56 02:26 03:26 06:56, papéis pendentes; 21/09: 23:15 01:56 02:56, jornada incompleta | 20/09 ou 21/09 para primeiro grupo | L-020 LEIS.md:71; L-087 LEIS.md:121; L-085 LEIS.md:119 | LEI NAO RESPONDE | Papel das marcas em folga sem marcos na troca de vínculo |
| 123 | 20/09 22:56; 21/09 02:26, 03:26, 06:56; 22/09 23:28; 23/09 02:06, 03:06, 09:28 | 20/09: grupo 22:56 02:26 03:26 06:56 com papéis pendentes; 22/09: 23:28 02:06 03:06 09:28 | 22/09 para segunda jornada; atribuição do primeiro grupo indeterminada | L-020 LEIS.md:71; L-087 LEIS.md:121; L-085 LEIS.md:119 | LEI NAO RESPONDE | Atribuição das marcas sem marcos no vínculo anterior |
| 124 | 22/09 23:28; 23/09 02:06, 03:06, 09:28, 23:00; 24/09 07:01 | 22/09: 23:28 02:06 03:06 09:28; 23/09: 23:00 07:01, intervalo sem batidas | 22/09 para primeira jornada; 23/09 para segunda | L-085 LEIS.md:119; L-087 LEIS.md:121; L-033 LEIS.md:83 | DECIDIDO | |
| 125 | 30/09 00:24, 02:01, 03:01, 09:30, 23:09; 01/10 01:09, 02:09, 07:00 | 29/09: 00:24 02:01 03:01 09:30; 30/09: 23:09 01:09 02:09 07:00 | 29/09 para entrada atrasada após meia-noite; 30/09 para segunda jornada | COL200-DIA-DO-TURNO CORTES.md:464; L-085 LEIS.md:119; L-087 LEIS.md:121 | DECIDIDO | |
| 126 | 20/11 02:09, 03:09, 07:00 | 19/11 ou 20/11: 02:09 03:09 07:00, início pendente | 19/11 ou 20/11; marcos favorecem 19/11 | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada de 19/11 |
| 127 | 07/12 22:51; 08/12 02:05, 03:05, 23:30; 09/12 02:00, 03:01 | 07/12: 22:51 02:05, 03:05 provável retorno; 08/12: 23:30 02:00 03:01, saída ausente | 07/12 para primeiro início; 08/12 para segundo; final da primeira jornada indeterminado | L-085 LEIS.md:119; L-088 LEIS.md:122; CORTES.md:807 | BATIDA | Saídas finais das duas jornadas |
| 128 | 14/12 22:54; 15/12 01:07, 02:06, 06:56, 23:41; 16/12 02:00, 03:01, 08:59 | 14/12: 22:54 01:07 02:06 06:56; 15/12: 23:41 02:00 03:01 08:59 | 14/12 para folga trabalhada; 15/12 para segunda jornada | L-085 LEIS.md:119; END-L2 CORTES.md:733; L-099 LEIS.md:124 | CADASTRO | Folga materializada de 14/12 |
| 129 | 22/09 18:00; 23/09 06:00 | 22/09: 18:00 06:00; 23/09: nenhuma | 22/09 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 após mudança de vínculo |
| 130 | 24/09 18:00; 25/09 06:00 | 24/09: 18:00 06:00; 25/09: nenhuma | 24/09 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 regenerada |
| 131 | 15/11 05:54 E, 18:21 E; 16/11 06:01 S | 14/11 ou 15/11: 05:54 sem par confirmado; 15/11: 18:21 06:01; 16/11: nenhuma confirmada | 15/11 para jornada noturna; marca 05:54 pendente | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Confirmar origem e par da marca 05:54 |
| 132 | 21/11 01:04, 01:50, 06:00 | 20/11 ou 21/11: 01:04 01:50 06:00, início pendente | 20/11 ou 21/11; marcos favorecem 20/11 | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada de 20/11 |
| 133 | 21/11 01:04, 01:50, 06:00 | 20/11 ou 21/11: 01:04 01:50 06:00, início pendente | 20/11 ou 21/11; marcos favorecem 20/11 | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada de 20/11 |
| 134 | 04/12 16:20, 20:06, 21:08; 05/12 00:00, 15:06, 18:48, 19:48, 23:00 | 04/12: 16:20 20:06 21:08 00:00; 05/12: 15:06 18:48 19:48 23:00 | 04/12 para folga trabalhada; 05/12 para segunda jornada | L-085 LEIS.md:119; CORTES.md:807 | DECIDIDO | |
| 135 | 11/12 15:55, 20:01, 21:00; 12/12 00:04, 15:19, 19:08, 20:08 | 11/12: 15:55 20:01 21:00 00:04; 12/12: 15:19 19:08 20:08, jornada aberta | 11/12 para saída 00:04; 12/12 para novo início | L-085 LEIS.md:119; L-088 LEIS.md:122 | DECIDIDO | |
| 136 | 21/09 05:31 E | 20/09 ou 21/09: marca isolada 05:31 | 20/09 ou 21/09 | L-085 LEIS.md:119; L-087 LEIS.md:121; CORTES.md:693 | BATIDA | Entrada real e papel da marca 05:31 |
| 137 | 05/10 00:07 S, 07:19 S | 04/10 ou 05/10: 00:07 07:19, início pendente | 04/10 ou 05/10 | L-085 LEIS.md:119; L-088 LEIS.md:122 | BATIDA | Entrada inicial e retorno do intervalo |
| 138 | 24/10 18:40; 25/10 08:50 | 24/10: 18:40 08:50, intervalo sem batidas; 25/10: nenhuma | 24/10 | L-085 LEIS.md:119; L-033 LEIS.md:83; CORTES.md:813 | DECIDIDO | |
| 139 | 07/11 18:28; 08/11 06:30 | 07/11: 18:28 06:30, intervalo sem batidas; 08/11: nenhuma | 07/11 | L-085 LEIS.md:119; L-033 LEIS.md:83 | DECIDIDO | |
| 140 | 11/11 19:10; 12/11 07:04 | 11/11: 19:10 07:04, intervalo sem batidas; 12/11: nenhuma | 11/11 | L-085 LEIS.md:119; L-033 LEIS.md:83 | DECIDIDO | |
| 141 | 08/12 06:20 E, 06:26 S | 07/12 ou 08/12: 06:20 06:26, natureza do par indeterminada | 07/12 ou 08/12 | L-085 LEIS.md:119; L-087 LEIS.md:121; L-088 LEIS.md:122 | BATIDA | Entrada de 07/12 ou confirmação de trabalho curto em 08/12 |
| 142 | 23/09 06:59, 11:08, 12:00, 16:02; 24/09 07:01, 11:27, 12:30, 16:00 | 23/09: 06:59 11:08 12:00 16:02; 24/09: 07:01 11:27 12:30 16:00 | 23/09 para saída 16:02; 24/09 para entrada 07:01 | L-087 LEIS.md:121; L-020 LEIS.md:71; L-085 LEIS.md:119 | DECIDIDO | |
| 143 | 24/09 07:01, 11:27, 12:30, 16:00; 25/09 07:01, 11:20, 12:22, 16:04 | 24/09: 07:01 11:27 12:30 16:00; 25/09: 07:01 11:20 12:22 16:04 | 24/09 para primeira jornada comercial; 25/09 para segunda | L-087 LEIS.md:121; L-020 LEIS.md:71; L-085 LEIS.md:119 | DECIDIDO | |
| 144 | 03/10 19:00; 04/10 02:00, 03:00, 07:00 | 03/10: 19:00 02:00 03:00 07:00; 04/10: nenhuma | 03/10 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 145 | 07/10 19:00; 08/10 02:00, 03:00, 07:00 | 07/10: 19:00 02:00 03:00 07:00; 08/10: nenhuma | 07/10 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 146 | 11/10 19:00; 12/10 02:00, 03:00, 07:00 | 11/10: 19:00 02:00 03:00 07:00; 12/10: nenhuma | 11/10 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 147 | 13/10 19:00; 14/10 02:00, 03:00, 07:00 | 13/10: 19:00 02:00 03:00 07:00; 14/10: nenhuma | 13/10 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 148 | 19/10 19:00; 20/10 02:00, 03:00, 07:00 | 19/10: 19:00 02:00 03:00 07:00; 20/10: nenhuma | 19/10 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 149 | 27/10 19:00; 28/10 02:00, 03:00, 07:00 | 27/10: 19:00 02:00 03:00 07:00; 28/10: nenhuma | 27/10 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 150 | 29/10 19:00; 30/10 02:00, 03:00, 07:00 | 29/10: 19:00 02:00 03:00 07:00; 30/10: nenhuma | 29/10 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 151 | 02/11 19:00; 03/11 02:00, 03:00, 07:00 | 02/11: 19:00 02:00 03:00 07:00; 03/11: nenhuma | 02/11 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 152 | 04/11 19:00; 05/11 02:00, 03:00, 07:00 | 04/11: 19:00 02:00 03:00 07:00; 05/11: nenhuma | 04/11 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 153 | 08/11 19:00; 09/11 02:00, 03:00, 07:00 | 08/11: 19:00 02:00 03:00 07:00; 09/11: nenhuma | 08/11 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 154 | 18/11 19:09; 19/11 02:00, 03:00, 07:00 | 18/11: 19:09 02:00 03:00 07:00; 19/11: nenhuma | 18/11 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |
| 155 | 24/11 19:00; 25/11 02:00, 03:00, 07:00 | 24/11: 19:00 02:00 03:00 07:00; 25/11: nenhuma | 24/11 | L-085 LEIS.md:119; L-020 LEIS.md:71; L-099 LEIS.md:124 | CADASTRO | Fase do 12x36 |

### Contagem por balde

Contagem das linhas desta tabela.

| Balde | Casos |
|---|---:|
| DECIDIDO | 28 |
| BATIDA | 20 |
| CADASTRO | 19 |
| LEI NAO RESPONDE | 2 |
| **Total** | **69** |

### Perguntas de lei

1. Como determinar os papéis e o dia de um conjunto de batidas com tipos incompatíveis, iniciado em folga sem marcos declarados, na fronteira entre dois vínculos? Casos **122 e 123**, **1 pessoa**. L-020, L-085 e L-087 (LEIS.md:71, LEIS.md:119, LEIS.md:121).

Resposta entregue no chat, respeitando a instrução de somente leitura. Nenhum arquivo criado ou alterado.

## 24/12 06:55 -- HISTORICO (mais de 24 h) · sessao c0b36118d988 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 75 de 75 | proximo: consolidar partes 1 a 5 | onde: app/docs/LEIS.md:155

**Parte 3 de 5 — DIA-DA-BATIDA-JUIZ-UNICO**

Foto de 24/12/2026. Os fatos de cada linha correspondem ao respectivo caso do anexo `x_1_ficha.md`, fornecido sem numeração de linhas. Verificação independente em produção [nao verificado].

Referências da tabela:

- `LEIS.md` = `app/docs/LEIS.md`.
- `CORTES.md` = `app/docs/CORTES.md`.

A L-033 permite decidir o dia quando estão identificadas as pontas da jornada e falta somente batida de intervalo (LEIS.md:83). O símbolo `?` indica pertencimento ou papel de uma batida ainda indeterminado [nao verificado].

| n | Batidas que decidem (DD/MM HH:MM) | Jornada: DIA → batidas dela | Dia certo entre as datas em questão | Lei | Balde | O que falta |
|---:|---|---|---|---|---|---|
| 156 | 21/09 00:00, 03:56, 05:18, 07:51, 23:45; 22/09 04:02, 05:24, 07:50 | 20/09: 00:00 03:56 05:18 07:51; 21/09: 23:45 04:02 05:24 07:50 | 20/09 para o primeiro turno; 21/09 para o segundo | L-085, LEIS.md:119; COL200, CORTES.md:464 | DECIDIDO | |
| 157 | 01/10 01:01, 03:55, 04:40, 07:50 | 30/09: 01:01 03:55 04:40 07:50; 01/10: nenhuma | 30/09, marco de entrada 23:50 mais próximo | L-085, LEIS.md:119; COL200, CORTES.md:464 | DECIDIDO | |
| 158 | 11/11 00:02, 04:10, 05:01, 07:51, 23:49; 12/11 03:59, 04:43, 07:50 | 10/11: 00:02 04:10 05:01 07:51; 11/11: 23:49 03:59 04:43 07:50 | 10/11 e 11/11, respectivamente | L-085, LEIS.md:119; COL200, CORTES.md:464 | DECIDIDO | |
| 159 | 01/12 23:46; 02/12 03:52, 07:50, 23:53; 03/12 04:53, 07:50 | 01/12: 23:46 03:52 07:50; 02/12: 23:53 04:53 07:50 | 01/12, folga trabalhada; 02/12, jornada seguinte. Furos de intervalo | L-033, L-085, L-086, LEIS.md:83,119-120 | DECIDIDO | |
| 160 | 08/12 23:53; 09/12 03:51, 07:50, 23:54; 10/12 04:48, 05:41, 07:52 | 08/12: 23:53 03:51 07:50; 09/12: 23:54 04:48 05:41 07:52 | 08/12, folga trabalhada; 09/12, jornada seguinte | L-033, L-085, L-086, LEIS.md:83,119-120 | DECIDIDO | |
| 161 | 15/12 23:46; 16/12 07:48 | 15/12: 23:46 07:48; 16/12: nenhuma | 15/12, folga trabalhada | L-085, L-086, LEIS.md:119-120 | DECIDIDO | |
| 162 | 17/12 19:24; 18/12 00:07, 00:58, 04:58, 19:25; 19/12 00:47, 01:27, 05:03 | 17/12: 19:24 00:07 00:58 04:58; 18/12: 19:25 00:47 01:27 05:03 | 17/12 e 18/12, respectivamente | L-085, L-086, LEIS.md:119-120 | DECIDIDO | |
| 163 | 18/12 19:25; 19/12 00:47, 01:27, 05:03, 19:25; 20/12 01:37, 03:01, 05:01 | 18/12: 19:25 00:47 01:27 05:03; 19/12: 19:25 01:37 03:01 05:01 | 18/12 e 19/12 | L-084, L-085, LEIS.md:118-119 | DECIDIDO | |
| 164 | 19/12 19:25; 20/12 01:37, 03:01, 05:01, 19:20; 21/12 00:57, 01:49, 04:53 | 19/12: 19:25 01:37 03:01 05:01; 20/12: 19:20 00:57 01:49 04:53 | 19/12 e 20/12 | L-084, L-085, LEIS.md:118-119 | DECIDIDO | |
| 165 | 20/12 19:20; 21/12 00:57, 01:49, 04:53 | 20/12: 19:20 00:57 01:49 04:53; 21/12: nenhuma | 20/12 | L-085, LEIS.md:119 | DECIDIDO | |
| 166 | 23/10 07:00, 19:00; 24/10 07:00 | 23/10: 19:00 07:00; 24/10: nenhuma; 23/10 07:00 solta | 23/10 para o par completo; saída anterior indeterminada | L-085, L-087, L-099, LEIS.md:119,121,124 | BATIDA | Origem da saída retroativa de 23/10 07:00 |
| 167 | 30/10 07:00 S | 29/10: entrada? 07:00; 30/10: possível batida avulsa | 29/10 pelo marco de saída; início real indeterminado entre 29/10 e 30/10 | L-020, L-087, LEIS.md:71,121 | BATIDA | Entrada efetiva |
| 168 | 20/11 08:10 E, 19:27 E; 21/11 06:50 S | 20/11: 19:27 06:50; 08:10?; 21/11: nenhuma jornada confirmada | 20/11 para o par noturno; pertencimento da primeira entrada incerto | L-087, L-099, LEIS.md:121,124; CORTES.md:1506 | BATIDA | Papel da entrada 08:10 e eventual saída intermediária |
| 169 | 21/12 06:54 E, 20:01 E | 20/12: 06:54?; 21/12: 06:54? 20:01? | 20/12 ou 21/12 | L-085, L-087, L-099, LEIS.md:119,121,124 | BATIDA | Entrada do dia 20, saídas e papel da marca 06:54 |
| 170 | 10/10 09:00, 16:00, 18:57, 21:00; 11/10 02:22, 03:43, 07:28 | 10/10: 09:00 16:00 18:57 21:00; 11/10: 02:22 03:43? 07:28? | 10/10 para o trecho diurno; 10/10 ou 11/10 para a madrugada | L-085, L-087, LEIS.md:119,121; PAR-PELO-TURNO, CORTES.md:773 | BATIDA | Confirmação das marcas manuais e do turno noturno |
| 171 | 19/09 18:59; 20/09 19:00; 21/09 07:00, 19:00; 22/09 07:00 | 20/09: 19:00 07:00; 21/09: 19:00 07:00; entrada de 19/09 aberta | 20/09 e 21/09 para os respectivos pares | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Célula de 20/09 vinculada a V1 fora da vigência informada |
| 172 | 23/09 07:00, 18:58; 24/09 06:45 | 23/09: 18:58 06:45; 24/09: nenhuma; 23/09 07:00 solta | 23/09 para o par completo | L-085, L-087, L-099, LEIS.md:119,121,124 | BATIDA | Entrada correspondente à saída retroativa 07:00 |
| 173 | 25/09 07:02, 19:00; 26/09 06:45 | 25/09: 19:00 06:45; 26/09: nenhuma; 25/09 07:02 solta | 25/09 para o par completo | L-085, L-087, L-099, LEIS.md:119,121,124 | BATIDA | Origem da saída retroativa 07:02 |
| 174 | 27/09 07:01, 18:57; 28/09 07:00 | 27/09: 18:57 07:00; 28/09: nenhuma; 27/09 07:01 solta | 27/09 para o par completo | L-085, L-087, LEIS.md:119,121 | BATIDA | Entrada correspondente à primeira saída |
| 175 | 08/10 19:06; 09/10 06:52; 10/10 07:00 S | 08/10: 19:06 06:52; 09/10: entrada? 07:00 | 08/10 para o par real; 09/10 para o marco de saída retroativo | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Conferir fase declarada e entrada de 09/10 |
| 176 | 10/10 19:10; 11/10 06:56; 12/10 07:00 S | 10/10: 19:10 06:56; 11/10: entrada? 07:00 | 10/10 para o par real | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase do 12x36 e entrada de 11/10 |
| 177 | 12/10 18:51; 13/10 06:59; 14/10 07:00 S | 12/10: 18:51 06:59; 13/10: entrada? 07:00 | 12/10 para o par do feriado | L-085, L-086, L-099, LEIS.md:119-120,124 | CADASTRO | Fase declarada e entrada de 13/10 |
| 178 | 13/10 06:59 S; 14/10 07:00 S | 13/10: entrada? 07:00 de 14/10; 14/10: pertencimento real indeterminado | 13/10 ou 14/10 para a saída retroativa | L-020, L-087, L-099, LEIS.md:71,121,124 | BATIDA | Entrada correspondente à saída de 14/10 |
| 179 | 16/10 18:48; 17/10 06:50; 18/10 07:00 S | 16/10: 18:48 06:50; 17/10: entrada? 07:00 | 16/10 para o par real | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase declarada e entrada de 17/10 |
| 180 | 18/10 18:59; 19/10 06:52; 20/10 07:00 S | 18/10: 18:59 06:52; 19/10: entrada? 07:00 | 18/10 para o par real | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase declarada e entrada de 19/10 |
| 181 | 20/10 18:53; 21/10 06:55; 22/10 07:00 S | 20/10: 18:53 06:55; 21/10: entrada? 07:00 | 20/10 para o par real | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase declarada e entrada de 21/10 |
| 182 | 20/10 18:53; 21/10 06:55; 22/10 07:00 S | 20/10: 18:53 06:55; 21/10: entrada? 07:00 | 20/10 para o par real | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase declarada e entrada de 21/10 |
| 183 | 24/10 19:11; 25/10 06:58; 26/10 07:00 S | 24/10: 19:11 06:58; 25/10: entrada? 07:00 | 24/10 para o par real | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase declarada e entrada de 25/10 |
| 184 | 26/10 19:03; 27/10 06:46; 28/10 07:00 S | 26/10: 19:03 06:46; 27/10: entrada? 07:00 | 26/10 para o par real | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase declarada e entrada de 27/10 |
| 185 | 28/10 18:55; 29/10 06:58, 19:00; 30/10 07:00 | Par 18:55–06:58 atravessa a troca V1→V2; 29/10: 19:00 07:00 | 28/10 pela L-085; alcance da L-132 sobre o primeiro par indeterminado | L-085, L-132, LEIS.md:119,155 | LEI NAO RESPONDE | Alcance da proibição de atravessar vínculo sobre um par contínuo |
| 186 | 29/10 19:00; 30/10 07:00 | 29/10: 19:00 07:00; 30/10: nenhuma | 29/10 | L-085, L-087, LEIS.md:119,121 | DECIDIDO | |
| 187 | 01/11 18:53; 02/11 06:59, 19:00; 03/11 07:00 | 01/11: 18:53 06:59; 02/11: 19:00 07:00 | 01/11 e 02/11 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Conferir fase e trabalho nas folgas intercaladas |
| 188 | 03/11 18:57; 04/11 06:59, 19:00; 05/11 07:00 | 03/11: 18:57 06:59; 04/11: 19:00 07:00 | 03/11 e 04/11 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Conferir fase e trabalho nas folgas intercaladas |
| 189 | 05/11 18:52; 06/11 07:02, 19:00; 07/11 07:00 | 05/11: 18:52 07:02; 06/11: 19:00 07:00 | 05/11 e 06/11 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Conferir fase e trabalho nas folgas intercaladas |
| 190 | 07/11 19:07; 08/11 06:48, 19:00; 09/11 07:00 | 07/11: 19:07 06:48; 08/11: 19:00 07:00 | 07/11 e 08/11 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Conferir fase e trabalho nas folgas intercaladas |
| 191 | 09/11 19:00; 10/11 06:59, 19:00; 11/11 18:58 E | 09/11: 19:00 06:59; 10/11: 19:00 sem saída | 09/11 para o par fechado; 10/11 para a entrada aberta | L-085, L-088, LEIS.md:119,122 | BATIDA | Saída da jornada de 10/11 |
| 192 | 11/11 18:58; 12/11 07:02, 19:00; 13/11 19:01 E | 11/11: 18:58 07:02; 12/11: 19:00 sem saída | 11/11 para o par fechado; 12/11 para a entrada aberta | L-085, L-088, LEIS.md:119,122 | BATIDA | Saída da jornada de 12/11 |
| 193 | 13/11 19:01; 14/11 07:01, 19:00; 15/11 07:00 | 13/11: 19:01 07:01; 14/11: 19:00 07:00 | 13/11 e 14/11 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Conferir fase e trabalho na folga |
| 194 | 27/11 19:04; 28/11 07:00 | 27/11: 19:04 07:00; 28/11: nenhuma | 27/11 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase do 12x36, sequência de plantões reais em folgas |
| 195 | 29/11 18:53; 30/11 06:58 | 29/11: 18:53 06:58; 30/11: nenhuma | 29/11 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase do 12x36 |
| 196 | 05/12 19:24; 06/12 07:01 | 05/12: 19:24 07:01; 06/12: nenhuma | 05/12 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase do 12x36 |
| 197 | 07/12 18:57; 08/12 07:00 | 07/12: 18:57 07:00; 08/12: nenhuma | 07/12 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase do 12x36 |
| 198 | 09/12 19:01; 10/12 06:59 | 09/12: 19:01 06:59; 10/12: nenhuma | 09/12, inclusive a saída no dia civil do feriado | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase do 12x36 |
| 199 | 11/12 18:58; 12/12 07:00 | 11/12: 18:58 07:00; 12/12: nenhuma | 11/12 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase do 12x36 |
| 200 | 15/12 19:08; 16/12 07:00 | 15/12: 19:08 07:00; 16/12: nenhuma | 15/12 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Fase do 12x36 |
| 201 | 25/11 05:27 E, 05:30 S | 24/11: 05:27? 05:30?; 25/11: possível par curto | 24/11 ou 25/11 | L-087, L-099, LEIS.md:121,124; CORTES.md:1506 | BATIDA | Entrada noturna e papel do par de menos de três minutos |
| 202 | 24/10 10:11 S, 18:24 E; 25/10 10:10 S, 18:14 E, 18:20 S | 24/10: 18:24 10:10; 25/10: 18:14 18:20?; 24/10 10:11 solta | 24/10 para o par noturno; 24/10 ou 25/10 para o par curto, se válido | L-085, L-087, LEIS.md:119,121; CORTES.md:773,1506 | BATIDA | Origem da saída 10:11 e validade do par curto |
| 203 | 17/12 19:35; 18/12 00:00, 01:00, 05:00, 19:34; 19/12 00:00, 01:00, 05:00 | 17/12: 19:35 00:00 01:00 05:00; 18/12: 19:34 00:00 01:00 05:00 | 17/12 e 18/12 | L-084, L-085, LEIS.md:118-119 | DECIDIDO | |
| 204 | 18/12 19:34; 19/12 00:00, 01:00, 05:00, 19:31; 20/12 00:00, 01:00, 05:00 | 18/12: 19:34 00:00 01:00 05:00; 19/12: 19:31 00:00 01:00 05:00 | 18/12 e 19/12, este último folga trabalhada | L-085, L-086, LEIS.md:119-120 | DECIDIDO | |
| 205 | 19/12 19:31; 20/12 00:00, 01:00, 05:00, 19:34; 21/12 00:00, 01:00, 05:00 | 19/12: 19:31 00:00 01:00 05:00; 20/12: 19:34 00:00 01:00 05:00 | 19/12 e 20/12 | L-085, L-086, LEIS.md:119-120 | DECIDIDO | |
| 206 | 20/12 19:34; 21/12 00:00, 01:00, 05:00, 19:34; 22/12 00:00, 01:00, 05:00 | 20/12: 19:34 00:00 01:00 05:00; 21/12: 19:34 00:00 01:00 05:00 | 20/12 e 21/12 | L-084, L-085, LEIS.md:118-119 | DECIDIDO | |
| 207 | 20/12 19:34; 21/12 00:00, 01:00, 05:00, 19:34; 22/12 00:00, 01:00, 05:00 | 20/12: 19:34 00:00 01:00 05:00; 21/12: 19:34 00:00 01:00 05:00 | 20/12 e 21/12 | L-084, L-085, LEIS.md:118-119 | DECIDIDO | |
| 208 | 25/09 18:57 E, 19:04 E; 26/09 06:56 S | 25/09: 18:57 ou 19:04 → 06:56; 26/09: nenhuma | 25/09 para qualquer das entradas candidatas | L-085, L-087, L-099, LEIS.md:119,121,124 | BATIDA | Qual entrada é válida |
| 209 | 29/09 08:13 E, 18:55 S; 30/09 06:55 E | 29/09: 08:13 18:55 ou 18:55 06:55; 30/09: 06:55? | 29/09 ou 30/09 para a última batida | L-087, L-099, LEIS.md:121,124 | BATIDA | Papéis reais das três marcas e conteúdo da justificativa aprovada |
| 210 | 03/10 18:57; 04/10 09:35 | 03/10: 18:57 09:35; 04/10: nenhuma | 03/10 | L-084, L-085, LEIS.md:118-119; CORTES.md:773 | DECIDIDO | |
| 211 | 13/12 06:57 E | 12/12: entrada? 06:57?; 13/12: 06:57? | 12/12 ou 13/12 | L-087, L-099, LEIS.md:121,124 | BATIDA | Papel de 06:57 e batida complementar |
| 212 | 02/10 22:00; 03/10 02:00, 03:00, 06:00 | 02/10: 22:00 02:00 03:00 06:00; 03/10: nenhuma | 02/10 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Conferir fase e trabalho na folga anterior à troca de escala |
| 213 | 09/11 16:01, 20:00, 21:00; 10/11 00:00 | 09/11: 16:01 20:00 21:00 00:00; 10/11: nenhuma | 09/11 | L-020, L-085, L-099, LEIS.md:71,119,124 | CADASTRO | Folga declarada em 09/11 e jornada prevista de 10/11 |
| 214 | 14/12 22:00; 15/12 02:00, 03:00, 06:00 | 14/12: 22:00 02:00 03:00 06:00; 15/12: nenhuma | 14/12, folga trabalhada. A cauda pertence ao dia anterior ao atestado | L-085, L-086, L-089, LEIS.md:119-120,123 | DECIDIDO | |
| 215 | 24/10 19:24; 25/10 03:14, 04:13, 09:09 | 24/10: 19:24 03:14 04:13 09:09; 25/10: nenhuma | 24/10 | L-085, L-115, LEIS.md:119,158 | DECIDIDO | |
| 216 | 25/10 22:50; 26/10 02:02, 03:02, 06:50, 22:52; 27/10 02:00, 03:00, 06:50 | 25/10: 22:50 02:02 03:02 06:50; 26/10: 22:52 02:00 03:00 06:50 | 25/10, folga trabalhada; 26/10, jornada seguinte | L-085, L-086, LEIS.md:119-120 | DECIDIDO | |
| 217 | 01/12 22:50; 02/12 02:00, 03:00, 06:50, 22:50; 03/12 02:00, 03:00, 06:50 | 01/12: 22:50 02:00 03:00 06:50; 02/12: 22:50 02:00 03:00 06:50 | 01/12 e 02/12 | L-085, L-086, LEIS.md:119-120 | DECIDIDO | |
| 218 | 08/12 22:50; 09/12 02:00, 03:00, 06:50, 22:50; 10/12 02:00, 03:00, 06:50 | 08/12: 22:50 02:00 03:00 06:50; 09/12: 22:50 02:00 03:00 06:50 | 08/12 e 09/12 | L-085, L-086, LEIS.md:119-120 | DECIDIDO | |
| 219 | 15/12 22:50; 16/12 02:00, 03:00, 06:50 | 15/12: 22:50 02:00 03:00 06:50; 16/12: nenhuma | 15/12, folga trabalhada | L-085, L-086, LEIS.md:119-120 | DECIDIDO | |
| 220 | 19/12 21:30; 20/12 01:58, 03:00, 06:50, 21:30; 21/12 21:30 E | 19/12: 21:30 01:58 03:00 06:50; 20/12: 21:30 sem saída | 19/12 para o turno fechado; 20/12 para a entrada aberta | L-085, L-088, LEIS.md:119,122 | BATIDA | Saída da jornada de 20/12 |
| 221 | 11/10 06:59 S | 10/10: entrada? 06:59; 11/10: possível batida avulsa | 10/10 pelo marco previsto; início real 10/10 ou 11/10 | L-020, L-087, LEIS.md:71,121 | BATIDA | Entrada efetiva |
| 222 | 19/10 07:00 S | 18/10: entrada? 07:00; 19/10: possível batida avulsa | 18/10 pelo marco previsto; início real 18/10 ou 19/10 | L-020, L-087, LEIS.md:71,121 | BATIDA | Entrada efetiva da saída retroativa |
| 223 | 03/10 18:55; 04/10 09:49 | 03/10: 18:55 09:49; 04/10: nenhuma | 03/10, com intervalo não batido | L-033, L-085, LEIS.md:83,119; CORTES.md:773 | DECIDIDO | |
| 224 | 10/10 02:00 S, 02:59 E, 07:03 S | 09/10: entrada? 02:00 02:59 07:03; 10/10: possível jornada própria do segundo par | 09/10 pelos marcos; 09/10 ou 10/10 quanto ao início real | L-020, L-085, L-087, LEIS.md:71,119,121 | BATIDA | Entrada anterior à primeira saída |
| 225 | 12/10 01:50 S, 03:00 E, 07:05 S | 11/10: entrada? 01:50 03:00 07:05; 12/10: possível jornada própria do segundo par | 11/10 ou 12/10 | L-020, L-085, L-087, LEIS.md:71,119,121 | BATIDA | Entrada efetiva antes de 01:50 |
| 226 | 27/10 18:52; 28/10 01:50, 02:48, 07:01, 07:10 E | 27/10: 18:52 01:50 02:48 07:01; 28/10: 07:10 como sobra após jornada completa | 27/10 para o turno; 28/10 para a sobra | L-085, L-087, LEIS.md:119,121; CORTES.md:463,778 | DECIDIDO | |
| 227 | 07/12 01:51 S, 02:50 E, 06:59 S | 06/12: entrada? 01:51 02:50 06:59; 07/12: possível jornada própria do segundo par | 06/12 ou 07/12 | L-020, L-085, L-087, LEIS.md:71,119,121 | BATIDA | Entrada anterior a 01:51 |
| 228 | 22/09 19:06, 22:14; 23/09 01:00, 07:04 S, 07:04 E | 22/09: 19:06 22:14 01:00 07:04 S; 23/09: 07:04 E solta? | 22/09 para os pares fechados; 22/09 ou 23/09 para a última marca | L-085, L-087, L-115, LEIS.md:119,121,158 | BATIDA | Papel da marca 07:04:42 e eventual saída correspondente |
| 229 | 29/11 18:52, 22:57 S; 30/11 06:59 S | 29/11: 18:52 22:57 06:59; 30/11: nenhuma | 29/11, com retorno do intervalo ausente | L-033, L-085, LEIS.md:83,119 | DECIDIDO | |
| 230 | 09/12 18:54; 10/12 00:12 | 09/12: 18:54 00:12, retorno? saída final?; 10/12: nenhuma jornada identificada | 09/12 para o par conhecido | L-085, L-088, LEIS.md:119,122; CONTRATO-20, CORTES.md:577 | BATIDA | Saber se saiu definitivamente à meia-noite ou deixou de bater o retorno e a saída |

### Contagem por balde

Contagem derivada das 75 linhas acima.

| Balde | Casos |
|---|---:|
| DECIDIDO | 26 |
| BATIDA | 24 |
| CADASTRO | 24 |
| LEI NAO RESPONDE | 1 |
| **Total** | **75** |

### Perguntas de lei distintas

- Quando um único par começa antes da troca de vínculo e termina depois dela, como conciliar a atribuição integral ao dia de início da L-085 com a proibição de atravessar a troca da L-132, cujo exemplo trata de dois pares separados? **Caso 185 — 1 pessoa.** (LEIS.md:119,155).

## 24/12 06:55 -- HISTORICO (mais de 24 h) · sessao d975547fb58e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 73 de 73 | proximo: parte 5 | onde: app/docs/LEIS.md:119

**DIA-DA-BATIDA-JUIZ-UNICO — item (2), parte 4 de 5**

Referências abreviadas na tabela: `LEIS.md` e `CORTES.md` correspondem aos documentos em `app/docs/`.

As batidas e os cadastros são os da ficha x_1, identificados pelo número do caso, sem confirmação independente de produção [nao verificado].

A classificação considera que uma folga efetivamente trabalhada pode ter jornada própria, conforme L-085, L-086 e CORTES.md:807. O balde CADASTRO identifica incompatibilidades da escala, fase, vínculo ou ausência com o trabalho observado. A falta exclusivamente de intervalo permite decidir o dia quando entrada e saída estão identificadas (LEIS.md:83).

| n | batidas que decidem (DD/MM HH:MM) | jornada: DIA -> batidas dela | dia certo entre as datas em questão | lei (arquivo:linha) | balde | o que falta |
|---:|---|---|---|---|---|---|
| 231 | 27/10 06:51, 18:50; 28/10 07:01 | 27/10: 18:50 07:01; 06:51 avulsa em 27/10 | 27/10 para o par fechado | L-085, L-088, LEIS.md:119,122 | BATIDA | Par ou identificação da marca 06:51 |
| 232 | 29/11 04:03 | 28/11: 04:03 se pertence ao plantão previsto; 29/11: 04:03 se entrada autônoma | 28/11 ou 29/11 | L-020, L-085, L-087, LEIS.md:71,119,121 | BATIDA | Entrada ou saída que confirme o plantão |
| 233 | 02/12 06:57 | 01/12: 06:57, compatível com saída prevista; 02/12: início próprio não demonstrado | 01/12 pelo marco declarado; início efetivo [nao verificado] | L-020, L-085, L-087, LEIS.md:71,119,121 | BATIDA | Entrada de 01/12 |
| 234 | 12/12 18:55; 13/12 01:00, 02:01, 06:55, 20:16; 14/12 00:00, 01:00, 06:55 | 12/12: 18:55 01:00 02:01 06:55; 13/12: 20:16 00:00 01:00 06:55 | 12/12 e 13/12, jornadas distintas | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 235 | 23/11 00:25, 02:01, 03:00, 11:00 | 22/11: 00:25 02:01 03:00 11:00; 23/11: sem outro plantão | 22/11, marco de início previsto às 23:00 | COL200-DIA-DO-TURNO, CORTES.md:464; L-085, LEIS.md:119 | DECIDIDO | |
| 236 | 03/12 22:50; 04/12 02:05, 03:06, 22:54; 05/12 02:02, 03:00, 10:50 | 03/12: 22:50 02:05 03:06, incompleta; 04/12: 22:54 02:02 03:00 10:50 | 03/12 para a jornada incompleta; 04/12 para a seguinte | L-085, L-088, LEIS.md:119,122 | BATIDA | Saída final da jornada de 03/12 |
| 237 | 29/10 06:49 | 28/10: 06:49 se saída do plantão; 29/10: 06:49 se entrada própria | 28/10 ou 29/10 | L-020, L-087, LEIS.md:71,121 | BATIDA | Marcas complementares e papel da marca retroativa |
| 238 | 21/10 18:55; 22/10 02:00, 03:00, 07:00, 18:55; 23/10 02:00, 03:01, 07:00 | 21/10: 18:55 02:00 03:00 07:00; 22/10: 18:55 02:00 03:01 07:00 | 21/10 e 22/10, jornadas distintas | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 239 | 17/12 18:56; 18/12 02:00, 03:00, 06:56, 07:06, 13:03, 14:03, 19:00 | Possibilidade A, 17/12: todas as oito marcas; possibilidade B, 17/12: 18:56 02:00 03:00 06:56; 18/12: 07:06 13:03 14:03 19:00 | 17/12 ou 17/12 e 18/12 | PAR-PELO-TURNO-V2, CORTES.md:773; L-085, LEIS.md:119 | LEI NAO RESPONDE | Limite cadastrado e regra para dois blocos acima do limite com vão inferior a 11 h |
| 240 | 27/10 14:59, 20:07, 21:01; 28/10 03:22, 15:00; 29/10 03:00 | 27/10: 14:59 20:07 21:01 03:22; 28/10: 15:00 03:00 | 27/10 e 28/10, jornadas distintas | L-085, L-033, LEIS.md:119,83 | DECIDIDO | |
| 241 | 21/10 18:04; 22/10 07:38 | 21/10: 18:04 07:38; 22/10: sem início | 21/10 | L-085, LEIS.md:119 | DECIDIDO | |
| 242 | 15/12 06:53 | 14/12: 06:53 se saída esquecida e marcada como E; 15/12: 06:53 se entrada própria | 14/12 ou 15/12 | L-087, L-088, LEIS.md:121,122 | BATIDA | Marca complementar e papel de 06:53 |
| 243 | 11/11 01:00, 02:00, 07:07 | 10/11: 01:00 02:00 07:07, conforme marcos declarados; 11/11: sem início próprio comprovado | 10/11 pelos marcos; início efetivo [nao verificado] | L-020, L-085, L-088, LEIS.md:71,119,122 | BATIDA | Entrada de 10/11 |
| 244 | 03/12 06:57 | 02/12: 06:57 se saída; 03/12: 06:57 se entrada | 02/12 ou 03/12 | L-087, L-088, LEIS.md:121,122 | BATIDA | Par e papel da marca |
| 245 | 24/09 23:11; 25/09 04:40, 05:26, 07:05, 21:55; 26/09 03:54, 04:53, 06:00 | 25/09: 07:05 21:55, par possível; 04:40 05:26 e marcas de 26/09 com pertencimento incerto | 25/09 ou 26/09 para as marcas incertas | L-087, L-099, LEIS.md:121,124 | BATIDA | Sequência real de entradas e saídas |
| 246 | 05/10 20:14, 21:22; 06/10 00:11, 19:35, 20:40; 07/10 18:20 | 05/10: 20:14 21:22, possível 00:11; 06/10: 19:35 20:40, incompleta | 05/10 ou 06/10 para 00:11 | L-020, L-088, LEIS.md:71,122 | BATIDA | Saídas faltantes e papel de 00:11 |
| 247 | 28/10 19:06, 23:28; 29/10 00:43, 18:24, 19:07, 22:01 | 28/10: 19:06 23:28; 29/10: 19:07 22:01; 00:43 e 18:24 sem associação segura | 28/10 ou 29/10 para o bloco duvidoso | L-088, L-099, LEIS.md:122,124; CORTES.md:1506 | BATIDA | Saída após 00:43 ou entrada antes de 18:24 |
| 248 | 03/11 16:53, 21:20; 04/11 00:32; 05/11 06:14 | 03/11: 16:53 21:20, possível 00:32; 04/11: jornada sem fechamento comprovado | 03/11 ou 04/11 para 00:32 | L-085, L-088, LEIS.md:119,122 | BATIDA | Saída e identificação de 00:32 |
| 249 | 20/09 12:55, 17:00, 18:00, 22:00; 21/09 01:01, 05:00 | 20/09: 12:55 17:00 18:00, com três saídas candidatas; 21/09: sem entrada própria comprovada | 20/09 para o início; 20/09 ou 21/09 para saídas excedentes | L-087, L-099, LEIS.md:121,124 | BATIDA | Qual saída encerrou o segundo bloco |
| 250 | 01/12 19:04; 02/12 03:01, 04:01, 19:03; 03/12 03:01, 04:03, 07:07 | 01/12: 19:04 03:01 04:01, incompleta; 02/12: 19:03 03:01 04:03 07:07 | 01/12 e 02/12 para os respectivos inícios | L-085, L-088, LEIS.md:119,122 | BATIDA | Saída final de 01/12 |
| 251 | 19/12 19:02; 20/12 07:03, 19:00; 21/12 03:06, 07:04 | 19/12: 19:02 07:03; 20/12: 19:00 03:06 07:04 | 19/12 e 20/12 | L-085, L-033, LEIS.md:119,83 | DECIDIDO | |
| 252 | 10/10 18:56; 11/10 01:00, 02:00, 07:03, 18:57; 12/10 01:01, 02:00, 07:00 | 10/10: 18:56 01:00 02:00 07:03; 11/10: 18:57 01:01 02:00 07:00 | 10/10 e 11/10 | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 253 | 29/11 18:57; 30/11 01:00, 02:00, 07:00, 19:01; 01/12 01:00, 02:00, 07:00 | 29/11: 18:57 01:00 02:00 07:00; 30/11: 19:01 01:00 02:00 07:00 | 29/11 e 30/11 | L-085, LEIS.md:119; TROCA-DE-PLANTAO, CORTES.md:465 | DECIDIDO | |
| 254 | 05/12 18:59; 06/12 01:00, 07:02, 19:00; 07/12 01:02, 02:00, 07:01 | 05/12: 18:59 01:00 07:02; 06/12: 19:00 01:02 02:00 07:01 | 05/12 e 06/12 | L-085, L-033, LEIS.md:119,83 | DECIDIDO | |
| 255 | 07/12 18:57; 08/12 01:00, 02:00, 07:00, 19:03; 09/12 01:00, 02:00, 07:00 | 07/12: 18:57 01:00 02:00 07:00; 08/12: 19:03 01:00 02:00 07:00 | 07/12 e 08/12 | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 256 | 11/12 19:00; 12/12 01:00, 02:00, 07:00, 18:58; 13/12 01:02, 02:00, 07:00 | 11/12: 19:00 01:00 02:00 07:00; 12/12: 18:58 01:02 02:00 07:00 | 11/12 e 12/12 | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 257 | 30/09 06:54, 19:01; 01/10 02:00, 02:50, 07:06 | 30/09: 19:01 02:00 02:50 07:06; 06:54 avulsa | 30/09 para a jornada fechada | L-085, L-088, LEIS.md:119,122 | BATIDA | Identificação da marca 06:54 |
| 258 | 14/10 11:59, 18:51; 15/10 01:49, 02:32, 06:54 | 14/10: 18:51 01:49 02:32 06:54; 11:59 sem par comprovado | 14/10 para a jornada fechada | L-085, L-088, LEIS.md:119,122; CORTES.md:463 | BATIDA | Origem e par da saída retroativa 11:59 |
| 259 | 17/10 18:51; 18/10 06:53, 18:48; 19/10 02:22, 03:09, 06:54 | 17/10: 18:51 06:53; 18/10: 18:48 02:22 03:09 06:54 | 17/10 e 18/10 | L-085, L-087, L-033, LEIS.md:119,121,83 | DECIDIDO | |
| 260 | 20/10 11:00, 18:46, 21:44, 22:41; 21/10 07:04 | 20/10: 18:46 21:44 22:41 07:04; 11:00 sem par comprovado | 20/10 para a jornada fechada | L-085, L-088, LEIS.md:119,122 | BATIDA | Par da saída retroativa 11:00 |
| 261 | 13/11 18:52; 14/11 05:02, 06:53, 07:05 | 13/11: 18:52 05:02 06:53 07:05; 14/11: sem novo início | 13/11 | L-032, L-085, LEIS.md:82,119 | DECIDIDO | |
| 262 | 15/11 18:48; 16/11 03:53, 06:51 | 15/11: 18:48 03:53, possível retorno 06:51; 16/11: início autônomo não comprovado | 15/11 para o par confirmado; 15/11 ou 16/11 para 06:51 | L-085, L-088, L-115, LEIS.md:119,122,158 | BATIDA | Saída final ou identificação de 06:51 como saída com retorno faltante |
| 263 | 22/11 18:50, 22:52, 23:50; 23/11 06:57, 18:51; 24/11 02:14, 03:07, 06:54 | 22/11: 18:50 22:52 23:50 06:57; 23/11: 18:51 02:14 03:07 06:54 | 22/11 e 23/11 | L-085, LEIS.md:119 | DECIDIDO | |
| 264 | 07/11 18:56; 08/11 03:00, 04:03, 07:01, 18:57; 09/11 03:00, 04:00, 07:23 | 07/11: 18:56 03:00 04:03 07:01; 08/11: 18:57 03:00 04:00 07:23 | 07/11 e 08/11 | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 265 | 25/11 18:58; 26/11 03:08, 04:08, 07:01, 18:57; 27/11 03:00, 04:00, 07:00 | 25/11: 18:58 03:08 04:08 07:01; 26/11: 18:57 03:00 04:00 07:00 | 25/11 e 26/11 | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 266 | 03/12 18:55; 04/12 03:00, 04:00, 06:58, 18:55; 05/12 03:00, 04:00, 07:01 | 03/12: 18:55 03:00 04:00 06:58; 04/12: 18:55 03:00 04:00 07:01 | 03/12 e 04/12 | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 267 | 05/12 18:57; 06/12 03:01, 04:01, 07:02, 18:59; 07/12 03:00, 04:00, 07:01 | 05/12: 18:57 03:01 04:01 07:02; 06/12: 18:59 03:00 04:00 07:01 | 05/12 e 06/12 | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 268 | 09/12 18:56; 10/12 03:00, 04:00, 07:04, 18:55; 11/12 03:17, 04:17, 07:00 | 09/12: 18:56 03:00 04:00 07:04; 10/12: 18:55 03:17 04:17 07:00 | 09/12 e 10/12 | L-085, L-086, LEIS.md:119,120 | DECIDIDO | |
| 269 | 16/12 01:00, 01:55, 06:57 | 15/12: 01:00 01:55 06:57 pelos marcos declarados; 16/12: sem início próprio comprovado | 15/12 pelos marcos; início efetivo [nao verificado] | L-020, L-085, L-088, LEIS.md:71,119,122 | BATIDA | Entrada de 15/12 |
| 270 | 18/12 18:57; 19/12 01:00, 01:55, 06:58 | 18/12: 18:57 01:00 01:55 06:58; 19/12: sem novo início | 18/12 | L-085, LEIS.md:119; TROCA-DE-PLANTAO, CORTES.md:465 | CADASTRO | Decisão sobre a troca de plantão pendente |
| 271 | 04/10 18:54, 19:01; 05/10 06:52 | 04/10: 19:01 06:52 pelos marcos mais próximos; 18:54 excedente; 05/10: sem novo início | 04/10 | L-087, LEIS.md:121; RESPOSTAS-1711-1950, CORTES.md:737 | BATIDA | Identificação da entrada duplicada |
| 272 | 29/11 00:57, 07:00 | 28/11: 00:57 07:00, compatíveis com jornada prevista; 29/11: possível trabalho próprio | 28/11 ou 29/11 | L-020, L-085, L-087, LEIS.md:71,119,121 | BATIDA | Entrada do plantão e papel de 00:57 |
| 273 | 06/12 00:59, 02:01, 06:57 | 05/12: 00:59 02:01 06:57 pelos marcos; 06/12: sem início próprio comprovado | 05/12 pelos marcos; início efetivo [nao verificado] | L-020, L-085, L-088, LEIS.md:71,119,122 | BATIDA | Entrada de 05/12 |
| 274 | 10/12 00:50, 01:50, 07:09, 20:55; 11/12 01:02, 01:50, 07:06 | 09/12: 00:50 01:50 07:09, entrada ausente; 10/12: 20:55 01:02 01:50 07:06 | 09/12 pelos marcos da madrugada; 10/12 para o turno seguinte | L-020, L-085, L-088, LEIS.md:71,119,122 | BATIDA | Entrada de 09/12 |
| 275 | 11/12 20:55; 12/12 01:09, 01:50, 07:00; 13/12 06:57 | 11/12: 20:55 01:09 01:50 07:00; 12/12: possível 06:57 de 13/12, sem par | 11/12 decidido; 12/12 condicionado à marca de 13/12 | L-085, L-088, LEIS.md:119,122 | BATIDA | Entrada de 12/12 ou confirmação de trabalho em 13/12 |
| 276 | 13/12 06:57 | 12/12: 06:57 se saída esquecida; 13/12: 06:57 se entrada própria | 12/12 ou 13/12 | L-087, L-088, LEIS.md:121,122 | BATIDA | Par e papel de 06:57 |
| 277 | 27/09 21:00; 28/09 00:00, 01:00, 05:00, 21:00; 29/09 00:00, 01:00, 05:00 | 27/09: 21:00 00:00 01:00 05:00; 28/09: 21:00 00:00 01:00 05:00 | 27/09 e 28/09 | L-085, LEIS.md:119; END-L2-1800, CORTES.md:733 | CADASTRO | Folga semanal desmentida pelas batidas |
| 278 | 08/11 19:00; 09/11 07:00 | 08/11: 19:00 07:00; 09/11: sem novo início | 08/11 | L-085, L-099, LEIS.md:119,124 | CADASTRO | Fase do plantão, com recorrência em 10/11 |
| 279 | 10/11 19:00; 11/11 07:00 | 10/11: 19:00 07:00; 11/11: sem novo início | 10/11 | L-085, L-099, LEIS.md:119,124 | CADASTRO | Fase da escala e folga materializada diante do plantão real |
| 280 | 14/12 18:55; 15/12 07:35 | 14/12: 18:55 07:35; 15/12: sem início | 14/12 | L-033, L-085, LEIS.md:83,119 | DECIDIDO | |
| 281 | 04/12 18:57; 05/12 06:58 | 04/12: 18:57 06:58; 05/12: sem início | 04/12 | L-033, L-085, LEIS.md:83,119 | DECIDIDO | |
| 282 | 08/12 19:00; 09/12 06:59 | 08/12: 19:00 06:59; 09/12: sem início | 08/12 | L-033, L-085, LEIS.md:83,119 | DECIDIDO | |
| 283 | 10/12 18:41; 11/12 06:41 | 10/12: 18:41 06:41; 11/12: sem início | 10/12 | L-033, L-085, LEIS.md:83,119 | DECIDIDO | |
| 284 | 12/12 18:49; 13/12 06:49 | 12/12: 18:49 06:49; 13/12: sem início | 12/12 | L-033, L-085, LEIS.md:83,119 | DECIDIDO | |
| 285 | 14/12 18:38; 15/12 06:43 | 14/12: 18:38 06:43; 15/12: sem início | 14/12 | L-033, L-085, LEIS.md:83,119 | DECIDIDO | |
| 286 | 27/09 19:55, 23:00; 28/09 00:00, 05:03 | 27/09: 19:55 23:00 00:00 05:03; 28/09: sem novo início | 27/09 | L-085, LEIS.md:119; END-L2-1800, CORTES.md:733 | CADASTRO | Folga semanal declarada em 27/09, com jornada em seu lugar |
| 287 | 05/10 22:50; 06/10 03:29, 04:29, 07:03 | 05/10: 22:50 03:29 04:29 07:03; 06/10: sem novo início | 05/10 | L-084, L-085, LEIS.md:118,119 | DECIDIDO | |
| 288 | 07/10 22:51; 08/10 02:05, 03:05, 06:51, 22:49; 09/10 01:49, 02:49, 07:03 | 07/10: 22:51 02:05 03:05 06:51; 08/10: 22:49 01:49 02:49 07:03 | 07/10 e 08/10 | L-084, L-085, LEIS.md:118,119 | CADASTRO | Folga materializada e horário noturno efetivo de 08/10 |
| 289 | 08/10 22:49; 09/10 01:49, 02:49, 07:03, 22:50; 10/10 02:01, 03:01, 07:02 | 08/10: 22:49 01:49 02:49 07:03; 09/10: 22:50 02:01 03:01 07:02 | 08/10 e 09/10 | L-084, L-085, LEIS.md:118,119 | CADASTRO | Horário efetivo noturno, divergente nas duas pontas |
| 290 | 09/10 22:50; 10/10 02:01, 03:01, 07:02, 22:55; 11/10 02:06, 03:05, 07:09 | 09/10: 22:50 02:01 03:01 07:02; 10/10: 22:55 02:06 03:05 07:09 | 09/10 e 10/10 | L-084, L-085, LEIS.md:118,119 | CADASTRO | Horário efetivo noturno dos dois dias |
| 291 | 10/10 22:55; 11/10 02:06, 03:05, 07:09, 23:24; 12/10 02:02, 03:02, 07:41 | 10/10: 22:55 02:06 03:05 07:09; 11/10: 23:24 02:02 03:02 07:41 | 10/10 e 11/10 | L-084, L-085, LEIS.md:118,119 | CADASTRO | Horários dos dois plantões noturnos |
| 292 | 11/10 23:24; 12/10 02:02, 03:02, 07:41, 22:50; 13/10 02:07, 03:07, 07:04 | 11/10: 23:24 02:02 03:02 07:41; 12/10: 22:50 02:07 03:07 07:04 | 11/10 e 12/10; madrugada do feriado pertence a 11/10 | L-084, L-085, LEIS.md:118,119 | CADASTRO | Horário efetivo de 11/10 |
| 293 | 12/10 22:50; 13/10 02:07, 03:07, 07:04 | 12/10: 22:50 02:07 03:07 07:04; 13/10: sem novo início | 12/10 | L-084, L-085, LEIS.md:118,119 | DECIDIDO | |
| 294 | 08/11 19:51, 23:04; 09/11 00:04, 05:11, 19:52; 10/11 00:57, 01:57, 05:10 | 08/11: 19:51 23:04, possível 00:04 05:11; 09/11: associação das demais marcas incerta | 08/11 ou 09/11 para as marcas sem papel seguro | L-087, L-099, LEIS.md:121,124 | BATIDA | Papel de 05:11 e 19:52 e sequência real de saídas |
| 295 | 13/12 19:51, 23:56; 14/12 00:56, 05:24, 20:00; 15/12 00:34, 01:34, 05:25 | 13/12: início 19:51, demais marcas sem fechamento seguro; 14/12: possível início 20:00, marcas seguintes de papel incerto | 13/12 ou 14/12 | L-087, L-088, L-099, LEIS.md:121,122,124 | BATIDA | Identificação das entradas e saídas invertidas |
| 296 | 05/10 19:01; 06/10 01:50, 02:50, 07:00, todas E | 05/10: possível 19:01 01:50 02:50 07:00; 06/10: sem sequência própria comprovada | 05/10 ou 06/10 para as três marcas da madrugada | L-087, L-099, LEIS.md:121,124; CORTES.md:1506 | BATIDA | Papéis das quatro marcas e confirmação do plantão em folga |
| 297 | 07/10 19:00; 08/10 02:04, 03:00, 06:50 | 07/10: 19:00 02:04 03:00 06:50; 08/10: sem novo início | 07/10 | L-085, L-099, LEIS.md:119,124 | CADASTRO | Fase invertida da escala declarada |
| 298 | 11/10 19:01; 12/10 02:10, 03:05, 06:57 | 11/10: 19:01 02:10 03:05 06:57; 12/10: sem novo início | 11/10, inclusive a madrugada do feriado | L-085, L-099, LEIS.md:119,124 | CADASTRO | Fase invertida da escala declarada |
| 299 | 13/10 19:05; 14/10 02:01, 02:53, 06:54 | 13/10: possível 19:05 02:01 02:53 06:54; 14/10: pertencimento da madrugada condicionado ao papel das marcas | 13/10 ou 14/10 | L-087, L-099, LEIS.md:121,124 | BATIDA | Papel de 02:01 e confirmação do plantão em folga |
| 300 | 15/10 19:09; 16/10 01:52, 02:49, 06:53 | 15/10: 19:09 01:52 02:49 06:53; 16/10: sem novo início | 15/10 | L-085, L-099, LEIS.md:119,124 | CADASTRO | Fase efetiva do plantão |
| 301 | 17/10 18:59; 18/10 02:15, 03:15, 06:55 | 17/10: possível 18:59 02:15 03:15 06:55; 18/10: pertencimento da madrugada incerto | 17/10 ou 18/10 | L-087, L-099, LEIS.md:121,124 | BATIDA | Papel de 02:15 e confirmação do plantão em folga |
| 302 | 19/10 19:11; 20/10 01:45, 02:52, 06:55 | 19/10: possível 19:11 01:45; 20/10: 02:52 06:55, par posterior à troca de vínculo | 19/10 para o primeiro par, se confirmado; 20/10 para o segundo | L-085, L-132, LEIS.md:119,155 | CADASTRO | Célula de 20/10 vinculada a V1 fora da vigência; papel de 01:45 |
| 303 | 24/11 19:06; 25/11 03:30, 04:33, 08:04 | 24/11: 19:06 03:30 04:33 08:04; 25/11: sem novo início | 24/11 | L-084, L-085, LEIS.md:118,119 | DECIDIDO | |

## Contagem por balde

Contagem das classificações da tabela acima, sobre os 73 casos fornecidos.

| Balde | Casos |
|---|---:|
| DECIDIDO | 28 |
| BATIDA | 30 |
| CADASTRO | 14 |
| LEI NAO RESPONDE | 1 |
| **Total** | **73** |

## Perguntas de lei distintas

- **Caso 239 — 1 pessoa (col627).** Quando dois blocos completos têm descanso inferior a 11 horas e, juntos, ultrapassam o limite de jornada contínua, a qual dia pertence o segundo bloco? O corte PAR-PELO-TURNO-V2 estabelece as condições de união e separação, mas essa combinação permanece sem resposta. CORTES.md:773.

## 24/12 06:55 -- HISTORICO (mais de 24 h) · sessao 7a11f7ad1d18 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 43 de 43 | proximo: consolidar as cinco partes | onde: app/docs/LEIS.md:119

**DIA-DA-BATIDA-JUIZ-UNICO — Parte 5/5**

Fonte dos fatos: anexo `x_1_ficha.md`, localizado pelo número de cada caso. Numeração das linhas do anexo e confirmação independente em produção [nao verificado].

Na coluna jornada, `?` indica atribuição que depende de confirmação. As horas depois da meia-noite seguem o dia de início quando a jornada está identificada (L-085, `app/docs/LEIS.md:119`). Batidas retratadas são excluídas pela L-025 (`app/docs/LEIS.md:76`).

| n | Batidas que decidem (DD/MM HH:MM) | Jornada: DIA -> batidas dela | Dia certo entre as datas em questão | Lei (arquivo:linha) | Balde | O que falta |
|---:|---|---|---|---|---|---|
| 304 | 31/10 07:41, 18:55; 01/11 02:00, 03:00, 07:05 | 31/10: 18:55 02:00 03:00 07:05; 07:41 isolada | 31/10 para a jornada completa | L-085, L-088, `app/docs/LEIS.md:119`, `:122` | BATIDA | Identificar a entrada isolada de 07:41 |
| 305 | 09/11 03:00, 18:58; 10/11 02:00, 03:00, 06:55 | 08/11: marcas retratadas excluídas; 09/11: 18:58 02:00 03:00 06:55; 03:00 de 09/11 isolada | 08/11 ou 09/11 para a marca isolada; 09/11 para a jornada completa | L-025, L-085, L-132, `app/docs/LEIS.md:76`, `:119`, `:155` | BATIDA | Confirmar a origem da marca de 03:00 e o início da jornada correspondente |
| 306 | 18/12 06:56 | 17/12: sem par; 18/12: 06:56 isolada | 17/12 ou 18/12 | L-085, L-087, L-088, `app/docs/LEIS.md:119`, `:121`, `:122` | BATIDA | Entrada anterior ou confirmação do papel da marca de 06:56 |
| 307 | 27/09 22:58; 28/09 07:01, 22:00; 29/09 05:51 | 27/09: 22:58 07:01; 28/09: 22:00 05:51 | 27/09 para a saída de 28/09 | L-033, L-085, `app/docs/LEIS.md:83`, `:119` | DECIDIDO | |
| 308 | 16/10 19:55; 17/10 00:00, 01:00, 05:00, 08:00; 18/10 05:27 | 16/10: 19:55 00:00 01:00 05:00; 16/10 ou 17/10?: 08:00 05:27 | 16/10 para a jornada expressamente decidida no corte; a identificação do bloco adicional permanece pendente | L-085, `app/docs/LEIS.md:119`; MOTOR-879-AO-DP, `app/docs/CORTES.md:869`; `:1506` | BATIDA | Confirmar o bloco adicional de 21h27 e sua correspondência com o caso do corte |
| 309 | 07/10 19:01; 08/10 01:05 | 07/10: 19:01 01:05; 08/10: sem início observado | 07/10, início em folga trabalhada | L-085, L-086, `app/docs/LEIS.md:119`, `:120`; `app/docs/CORTES.md:807` | DECIDIDO | |
| 310 | 09/12 06:47 | 08/12: sem par; 09/12: 06:47 isolada | 08/12 ou 09/12 | L-085, L-087, L-088, `app/docs/LEIS.md:119`, `:121`, `:122` | BATIDA | Entrada de 08/12 ou confirmação de entrada em 09/12 |
| 311 | 18/12 12:35, 18:27, 19:25; 19/12 00:28 | 18/12: 12:35 18:27 19:25 00:28; 19/12: sem início | 18/12 | L-085, L-089, `app/docs/LEIS.md:119`, `:123` | DECIDIDO | |
| 312 | 25/10 19:00; 26/10 01:00, 02:00, 07:01, 19:01; 27/10 01:00, 02:04, 07:02 | 25/10: 19:00 01:00 02:00 07:01; 26/10: 19:01 01:00 02:04 07:02 | 25/10 para as marcas da madrugada de 26/10 | L-085, L-086, `app/docs/LEIS.md:119`, `:120` | DECIDIDO | |
| 313 | 05/12 19:00; 06/12 01:00 | 05/12: 19:00 01:00; 06/12: sem início observado | 05/12 para o trecho observado | L-085, L-088, `app/docs/LEIS.md:119`, `:122`; `app/docs/CORTES.md:577` | BATIDA | Confirmar saída antecipada ou retorno e saída esquecidos |
| 314 | 26/09 23:09; 27/09 07:00, 12:09 | 26/09: 23:09 07:00; 27/09: 12:09 sem par | 26/09 para o par fechado; 26/09 ou 27/09 para 12:09 | L-085, L-088, `app/docs/LEIS.md:119`, `:122`; `app/docs/CORTES.md:773` | BATIDA | Saída correspondente à marca de 12:09 |
| 315 | 24/10 23:08; 25/10 07:13, 23:06; 26/10 03:20 | 24/10: 23:08 07:13; 25/10: 23:06 03:20, jornada incompleta | 24/10 para a saída de 25/10 | L-085, L-086, `app/docs/LEIS.md:119`, `:120` | DECIDIDO | |
| 316 | 25/10 23:06; 26/10 03:20, 07:00, 23:10; 27/10 03:35, 04:40 | 25/10: 23:06 03:20; 26/10 07:00 e 23:10 com atribuição incerta; 27/10 03:35 04:40 sem início confirmado | 25/10 ou 26/10 para 07:00 | L-085, L-087, `app/docs/LEIS.md:119`, `:121`; `app/docs/CORTES.md:1506` | BATIDA | Papel de 07:00 e 23:10; par aparente superior a 16h |
| 317 | 25/10 23:06; 26/10 03:20, 07:00, 23:10; 27/10 03:35, 04:40, 23:07; 28/10 03:51 | 25/10: 23:06 03:20; 27/10: 23:07 03:51; bloco intermediário incerto | 25/10 e 27/10 têm inícios distintos; atribuição do bloco intermediário indeterminada, inclusive quanto a 26/10 | L-085, L-087, L-088, `app/docs/LEIS.md:119`, `:121`, `:122`; `app/docs/CORTES.md:1506` | BATIDA | Confirmar a sequência real entre 26/10 e 27/10 |
| 318 | 27/10 23:07; 28/10 03:51, 07:02, 23:06; 29/10 04:07, 07:02 | 27/10: 23:07 03:51; 28/10: 07:02 23:06?; 29/10: 04:07 07:02 com dia de início incerto | 27/10 ou 28/10 para 07:02 | L-085, L-087, `app/docs/LEIS.md:119`, `:121`; `app/docs/CORTES.md:1506` | BATIDA | Papel de 07:02 e 23:06; par aparente superior a 16h |
| 319 | 27/10 23:07; 28/10 03:51, 07:02, 23:06; 29/10 04:07, 07:02, 23:02; 30/10 02:02, 03:18, 07:00 | 27/10: 23:07 03:51; 29/10: 23:02 02:02 03:18 07:00; bloco intermediário incerto | 27/10 e 29/10 têm inícios distintos; atribuição do bloco intermediário indeterminada, inclusive quanto a 28/10 | L-085, L-087, L-088, `app/docs/LEIS.md:119`, `:121`, `:122` | BATIDA | Confirmar o início e o encerramento do bloco intermediário |
| 320 | 31/10 23:04; 01/11 03:02, 07:00, 22:01, 23:09; 02/11 07:10 | 31/10: 23:04 03:02; 01/11: 23:09 07:10; bloco 07:00–22:01 incerto | 31/10 ou 01/11 para o bloco das 07:00 | L-085, L-087, `app/docs/LEIS.md:119`, `:121`; PAR-PELO-TURNO-V2, `app/docs/CORTES.md:773` | BATIDA | Confirmar se 07:00 encerra o plantão ou inicia outro |
| 321 | 01/11 23:09; 02/11 07:10, 23:02; 03/11 03:44, 07:01 | 01/11: 23:09 07:10; 02/11: 23:02 03:44 07:01 | 01/11 para a saída de 02/11; 02/11 para o plantão seguinte | L-033, L-085, L-132, `app/docs/LEIS.md:83`, `:119`, `:155` | DECIDIDO | |
| 322 | 25/11 04:00, 07:02, 23:04; 26/11 04:00, 07:02 | 24/11: 04:00 07:02 de 25/11?; 25/11: 23:04 04:00 07:02 com início posicional possível | 24/11 ou 25/11 para o primeiro par | L-085, L-087, L-088, `app/docs/LEIS.md:119`, `:121`, `:122` | BATIDA | Entrada noturna de 24/11 e confirmação do papel de 23:04 |
| 323 | 10/12 23:09; 11/12 04:46, 05:51 | 10/12: 23:09 04:46 05:51, jornada incompleta; 11/12: sem início noturno observado | 10/12 para o plantão iniciado na folga | L-085, L-088, L-089, `app/docs/LEIS.md:119`, `:122`, `:123` | BATIDA | Saída após 05:51 ou confirmação de marca indevida |
| 324 | 15/12 23:11; 16/12 05:12, 07:09, 23:39; 17/12 05:48, 07:02 | 15/12: 23:11 05:12; 16/12: 07:09 23:39?; madrugada de 17/12 sem início confirmado | 15/12 ou 16/12 para 07:09 | L-085, L-087, `app/docs/LEIS.md:119`, `:121`; `app/docs/CORTES.md:1506` | BATIDA | Papel de 07:09 e 23:39; par aparente superior a 16h |
| 325 | 18/12 23:51; 19/12 05:16, 06:16, 09:23 | 18/12: 23:51 05:16 06:16 09:23; 19/12: sem início noturno observado | 18/12 | L-085, L-097, `app/docs/LEIS.md:119`, `:117` | DECIDIDO | |
| 326 | 20/12 23:36; 21/12 06:05, 07:05, 09:21 | 20/12: 23:36 06:05 07:05 09:21; 21/12: sem início | 20/12 | L-085, L-097, `app/docs/LEIS.md:119`, `:117` | DECIDIDO | |
| 327 | 14/10 23:33; 15/10 04:06, 05:14, 07:30, 09:33, 23:29; 16/10 04:06, 05:04, 09:30 | 14/10: 23:33 04:06 05:14, saída 07:30 ou 09:33; 15/10: 23:29 04:06 05:04 09:30 | 14/10 para a madrugada de 15/10 | L-085, L-115, `app/docs/LEIS.md:119`, `:158` | BATIDA | Confirmar a saída real diante das duas marcas após a pausa |
| 328 | 13/11 18:50; 14/11 00:00, 01:00, 06:50, 18:50; 15/11 00:00, 01:00, 06:50 | 13/11: 18:50 00:00 01:00 06:50; 14/11: 18:50 00:00 01:00 06:50 | 13/11 para a primeira jornada | L-085, L-086, `app/docs/LEIS.md:119`, `:120` | DECIDIDO | |
| 329 | 18/11 18:50, 21:30; 19/11 06:50 | 18/11: 18:50 21:30 06:50, sequência incompleta; 19/11: sem início | 18/11 para o plantão observado | L-085, L-088, `app/docs/LEIS.md:119`, `:122` | BATIDA | Confirmar retorno de pausa ou qual saída é efetiva |
| 330 | 11/10 17:56; 12/10 00:02, 01:00, 05:59, 17:56; 13/10 00:34, 06:00 | 11/10: 17:56 00:02 01:00 05:59; 12/10: 17:56 00:34 06:00 | 11/10 para a primeira jornada, mesmo atravessando o feriado | L-033, L-085, L-086, `app/docs/LEIS.md:83`, `:119`, `:120` | DECIDIDO | |
| 331 | 16/10 18:00; 17/10 00:26, 01:32, 06:00 | 16/10: 18:00 00:26 01:32 06:00; 17/10: sem novo início observado | 16/10 pela sequência noturna, divergente do horário diurno declarado | L-025, L-084, L-085, L-115, `app/docs/LEIS.md:76`, `:118`, `:119`, `:158` | CADASTRO | Confirmar o horário noturno efetivo frente à célula diurna |
| 332 | 08/12 18:55; 09/12 07:32 | 08/12: 18:55 07:32; 09/12: sem início | 08/12 | L-033, L-085, `app/docs/LEIS.md:83`, `:119` | DECIDIDO | |
| 333 | 15/12 20:58; 16/12 04:55, 21:00 | 15/12: 20:58 04:55; 16/12: 21:00, aberta | 15/12 para o par fechado em folga; 16/12 para a entrada seguinte | L-085, L-086, `app/docs/LEIS.md:119`, `:120`; `app/docs/CORTES.md:773` | DECIDIDO | |
| 334 | 08/10 06:55, 07:00 | 07/10: 06:55 07:00?; 08/10: 06:55 07:00? | 07/10 ou 08/10 | L-085, L-087, L-088, `app/docs/LEIS.md:119`, `:121`, `:122` | BATIDA | Confirmar entrada anterior ou trabalho efetivo de cinco minutos |
| 335 | 25/10 15:57, 22:11, 23:02; 26/10 05:58 | 25/10: 15:57 22:11 23:02 05:58; 26/10: sem início | 25/10 | L-085, L-087, `app/docs/LEIS.md:119`, `:121` | DECIDIDO | |
| 336 | 18/12 05:56, 17:56; 19/12 05:57 | 18/12: 17:56 05:57; 05:56 de 18/12 isolada | 18/12 para o par completo | L-085, L-088, `app/docs/LEIS.md:119`, `:122` | BATIDA | Identificar a saída isolada da manhã de 18/12 |
| 337 | 16/10 10:52, 18:57, 18:59; 17/10 02:00, 03:00, 06:56 | 16/10: bloco 10:52 18:57 e bloco 18:59 02:00 03:00 06:56; 17/10: sem início | 16/10 para ambos os blocos | L-025, L-085, `app/docs/LEIS.md:76`, `:119` | DECIDIDO | |
| 338 | 21/11 22:50; 22/11 03:00, 04:00, 07:00, 22:51; 23/11 03:00, 04:00, 06:56 | 21/11: 22:50 03:00 04:00 07:00; 22/11: 22:51 03:00 04:00 06:56 | 21/11 para o plantão em folga | L-085, L-086, `app/docs/LEIS.md:119`, `:120` | DECIDIDO | |
| 339 | 28/11 23:04; 29/11 02:00, 03:00, 07:00, 22:55; 30/11 03:00, 04:00, 07:00 | 28/11: 23:04 02:00 03:00 07:00; 29/11: 22:55 03:00 04:00 07:00 | 28/11 para o plantão em folga | L-085, L-086, `app/docs/LEIS.md:119`, `:120` | DECIDIDO | |
| 340 | 05/12 22:52; 06/12 03:00, 04:00, 07:00, 23:01; 07/12 03:00, 04:00, 06:55 | 05/12: 22:52 03:00 04:00 07:00; 06/12: 23:01 03:00 04:00 06:55 | 05/12 para a primeira jornada | L-020, L-084, L-085, `app/docs/LEIS.md:71`, `:118`, `:119` | CADASTRO | Célula 17:00–01:00 divergente nas duas pontas em mais de 3h |
| 341 | 12/12 22:50; 13/12 03:00, 04:00, 06:55 | 12/12: 22:50 03:00 04:00 06:55; 13/12: sem início noturno observado | 12/12 | L-020, L-084, L-085, `app/docs/LEIS.md:71`, `:118`, `:119` | CADASTRO | Célula 17:00–01:00 divergente nas duas pontas em mais de 3h |
| 342 | 17/12 19:36; 18/12 00:00, 01:02, 03:00, 05:00, 19:36; 19/12 01:00, 02:00, 05:00 | 17/12: 19:36 00:00 01:02 03:00? 05:00; 18/12: 19:36 01:00 02:00? 05:00 | 17/12 para a primeira jornada; 18/12 para a seguinte | L-085, L-087, L-115, `app/docs/LEIS.md:119`, `:121`, `:158` | BATIDA | Confirmar as saídas excedentes e eventual retorno faltante |
| 343 | 19/12 19:36; 20/12 01:00, 02:00, 05:00, 19:36; 21/12 02:00, 03:01, 05:00 | 19/12: 19:36 01:00 02:00 05:00; 20/12: 19:36 02:00 03:01 05:00 | 19/12 para a primeira jornada | L-084, L-085, `app/docs/LEIS.md:118`, `:119` | DECIDIDO | |
| 344 | 22/10 12:00; 23/10 00:00 | 22/10: 12:00 00:00; 23/10: sem início | 22/10 | L-084, L-085, `app/docs/LEIS.md:118`, `:119` | CADASTRO | Confirmar horário trabalhado 12:00–00:00 frente ao declarado 07:00–19:00 |
| 345 | 09/11 17:01; 10/11 07:56, 11:05, 12:02, 16:56 | 09/11: 17:01 isolada; 10/11: 07:56 11:05 12:02 16:56 pelos marcos | 10/11 para as quatro marcas diurnas; atribuição do par aparente de 09/11–10/11 pendente | L-020, L-087, L-088, L-115, `app/docs/LEIS.md:71`, `:121`, `:122`, `:158` | BATIDA | Confirmar o papel de 17:01 e eventual entrada ausente em 09/11 |
| 346 | 10/11 07:56, 11:05, 12:02, 16:56; 11/11 07:51, 10:59, 12:11, 17:03 | 10/11: 07:56 11:05 12:02 16:56; 11/11: 07:51 10:59 12:11 17:03 | 10/11 e 11/11, cada jornada no próprio dia | L-020, L-085, L-087, L-115, `app/docs/LEIS.md:71`, `:119`, `:121`, `:158` | DECIDIDO | |

### Contagem por balde

| Balde | Casos |
|---|---:|
| DECIDIDO | 18 |
| BATIDA | 21 |
| CADASTRO | 4 |
| LEI NAO RESPONDE | 0 |
| **Total** | **43** |
| Não respondidos | 0 |

Contagem derivada das 43 linhas acima e dos fatos fornecidos no anexo.

### Perguntas de lei

Nenhuma lacuna de lei autônoma demonstrada nesta parte. Os casos pendentes dependem da confirmação das batidas ou do cadastro indicado em cada linha (L-088, L-099 e L-117, `app/docs/LEIS.md:122`, `:124`, `:140`).

**Registro da leitura:** houve uma janela de 164 linhas em `app/docs/LEIS.md`, acima do limite solicitado. A entrega está no chat, conforme a restrição de somente leitura.

## 24/12 06:27 -- HISTORICO (mais de 24 h) · sessao 6084a1a50dc0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde | proximo: medir com a lista de casos | onde: app/ponto/turnos.py:3041

```python
# Executar a partir de app/, com DJANGO_SETTINGS_MODULE da copia:
# python -B - --schema ESQUEMA_DA_COPIA --casos casos.json
#
# Sonda entregue sem execucao. Resultados e tempo: [nao verificado].
#
# Escopo conferido: CLAUDE.md:31-33,325-336;
# app/docs/CORTES.md:1112-1119,1232-1234,1484.
# Literal do aval fornecido em x_0; seu registro na copia [nao verificado].
#
# FOLGA: dois dias antes e um depois da janela de exibicao.
# Da menor data do caso menos quatro ate a maior mais tres.
# E a vizinhanca declarada pelo juiz em app/ponto/turnos.py:1848-1861.
# A copia atual julga o historico apuravel inteiro e depois
# recorta a resposta: app/ponto/turnos.py:3199-3246.
# A folga amplia os turnos apresentados pelo juiz.
#
# ESTAVEL compara, por PK de cada batida das datas solicitadas,
# dia_juiz e conjunto de dias_turno, contra a janela curta de x_2.
# Sem batidas nessas datas, a igualdade e vazia.
# Desempenho da carga historica nesta sonda [nao verificado].

import sys

sys.dont_write_bytecode = True

import argparse
import calendar
import datetime as dt
import json
import logging
import re
from collections import defaultdict
from contextlib import contextmanager
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, connections, transaction
from django.utils import timezone


NV = "[nao verificado]"
DIA = dt.timedelta(days=1)


def emitir(texto):
    print(texto, flush=True)


def col(cid):
    return f"col{cid:03d}"


def local(ts):
    return timezone.localtime(ts) if timezone.is_aware(ts) else ts


def instante(ts):
    return local(ts).isoformat(timespec="seconds") if ts is not None else "-"


def valor(v):
    if isinstance(v, dt.datetime):
        return instante(v)
    return str(v)


def linha(rotulo, **campos):
    return rotulo + " " + " ".join(
        f"{k}={valor(v)}" for k, v in campos.items()
    )


def datas_texto(datas):
    return ",".join(sorted(str(d) for d in set(datas) if d is not None)) or "-"


def data_iso(v):
    if not isinstance(v, str):
        return None
    if not re.fullmatch(r"[0-9]{4}-[0-9]{2}-[0-9]{2}", v):
        return None
    a, m, d = map(int, v.split("-"))
    if not 1 <= a <= 9999 or not 1 <= m <= 12:
        return None
    if not 1 <= d <= calendar.monthrange(a, m)[1]:
        return None
    return dt.date(a, m, d)


def ler_casos(caminho):
    with open(caminho, encoding="utf-8") as arquivo:
        bruto = json.load(arquivo)

    if not isinstance(bruto, list) or len(bruto) > 400:
        raise ValueError("universo invalido")

    casos = []
    for i, item in enumerate(bruto):
        n = item["n"]
        pessoa = item["pessoa"]
        comp = item["comp"]
        datas = item["datas"]

        if type(n) is not int:
            raise ValueError("numero invalido")
        if not isinstance(pessoa, str) or not re.fullmatch(
            r"col[0-9]{3,}", pessoa
        ):
            raise ValueError("pessoa invalida")

        cid = int(pessoa[3:])
        if cid <= 0 or pessoa != col(cid):
            raise ValueError("identificador invalido")
        if not isinstance(comp, str) or not data_iso(comp + "-01"):
            raise ValueError("competencia invalida")
        if not isinstance(datas, list) or not datas:
            raise ValueError("datas ausentes")

        datas = [data_iso(d) for d in datas]
        if any(d is None for d in datas) or datas != sorted(datas):
            raise ValueError("datas invalidas")

        casos.append({
            "i": i,
            "n": n,
            "cid": cid,
            "comp": comp,
            "datas": datas,
            "ini": min(datas) - 2 * DIA,
            "fim": max(datas) + 2 * DIA,
        })

    return casos


def limites(ini, fim):
    return (
        timezone.make_aware(dt.datetime.combine(ini, dt.time.min)),
        timezone.make_aware(dt.datetime.combine(fim + DIA, dt.time.min)),
    )


@contextmanager
def foto_em_leitura(schema):
    # app/config/settings/saas.py:83-93
    # bin/sonda_leitura.sh:42
    if connection.vendor != "postgresql":
        raise RuntimeError("backend invalido")
    if not hasattr(connection, "set_schema"):
        raise RuntimeError("backend sem selecao de esquema")
    if not re.fullmatch(r"[a-zA-Z_][a-zA-Z_0-9]*", schema):
        raise ValueError("esquema invalido")

    connection.set_schema(schema)

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SET LOCAL statement_timeout = '90s'")
            cursor.execute("""
                SELECT current_user, session_user, current_schema(),
                       current_setting('transaction_read_only'),
                       statement_timestamp()
            """)
            usuario, sessao, esquema, leitura, foto = cursor.fetchone()

            if (usuario, sessao, esquema, leitura) != (
                "leitor", "leitor", schema, "on"
            ):
                raise RuntimeError("guarda de leitura recusou")

        try:
            yield foto
        finally:
            transaction.set_rollback(True)


def contagens():
    from escala.models import CelulaDia
    from ponto.models import Batida, FechamentoMensal

    return {
        "batida": Batida.objects.count(),
        "celula": CelulaDia.objects.count(),
        "fechamento": FechamentoMensal.objects.count(),
    }


def membros(t):
    # app/ponto/turnos.py:43
    # Mesma associacao por PK de x_2.
    return {
        b.pk for b in (*t.batidas, t.entrada, t.saida)
        if b is not None
    }


def linha_turno(t):
    ent = instante(t.entrada.timestamp) if t.entrada else "-"
    sai = instante(t.saida.timestamp) if t.saida else "-"
    return (
        f"T dia={t.data_turno} entrada={ent} "
        f"saida={sai} aberto={int(t.aberto)}"
    )


def carregar(cid, ini, fim):
    from colaboradores.models import Colaborador
    from ponto.turnos import batidas_apuraveis

    # Uma carga das batidas de exibicao por pessoa.
    c = Colaborador.objects.only(
        Colaborador._meta.pk.name
    ).get(pk=cid)

    lo, hi = limites(ini, fim)

    bs = list(
        batidas_apuraveis(c, lo)
        .filter(timestamp__lt=hi)
        .order_by("timestamp", "pk")
    )

    # Cache das respostas por janela exata, dentro da mesma foto.
    return c, bs, {}


def consultar_juiz(c, ini, fim, cache):
    from ponto.turnos import dia_das_batidas, turnos_do_colab

    chave = (ini, fim)

    if chave not in cache:
        # As duas portas reais, chamadas como em x_2.
        # app/ponto/turnos.py:1864,3041
        turnos = turnos_do_colab(c, ini, fim)
        dias = dia_das_batidas(c, ini, fim)

        reclamantes = defaultdict(set)

        for t in turnos:
            for pk in membros(t):
                reclamantes[pk].add(t.data_turno)

        cache[chave] = (turnos, dias, reclamantes)

    return cache[chave]


def resposta(pk, consulta):
    _, dias, reclamantes = consulta
    return dias.get(pk), frozenset(reclamantes.get(pk, ()))


def apurar_casos(caso, carga):
    from ponto.turnos import janela_com_pad

    c, bs, cache = carga
    ini, fim = caso["ini"], caso["fim"]

    # Janela de consulta ampliada pela vizinhanca canonica.
    # app/ponto/turnos.py:1848-1861
    ini_juiz, fim_juiz = janela_com_pad(ini, fim)

    larga = consultar_juiz(c, ini_juiz, fim_juiz, cache)
    juiz, dias, reclamantes = larga

    bs_caso = [
        b for b in bs
        if ini <= local(b.timestamp).date() <= fim
    ]

    out = [
        f"CASO {caso['n']} {col(c.pk)} {caso['comp']} "
        f"datas={datas_texto(caso['datas'])}",
        linha("JANELA", inicio=ini, fim=fim),
    ]

    for b in bs_caso:
        tipo = b.tipo if b.tipo in {"E", "S", "D"} else "outro"

        out.append(
            f"B {local(b.timestamp):%d/%m %H:%M:%S} "
            f"tipo={tipo} "
            f"dia_juiz={dias.get(b.pk, '-')} "
            f"dias_turno={datas_texto(reclamantes.get(b.pk, ()))}"
        )

    # Exibicao restrita aos dias de turno da janela do caso.
    # As bordas continuam com os instantes devolvidos pelo juiz.
    # app/ponto/turnos.py:1864-1867,3242
    out.extend(
        linha_turno(t)
        for t in juiz
        if ini <= t.data_turno <= fim
    )

    por_data = defaultdict(list)
    for b in bs_caso:
        por_data[local(b.timestamp).date()].append(b)

    estavel = True

    for d in sorted(set(caso["datas"])):
        # Janela curta literal de x_2 para esta data.
        curta = consultar_juiz(c, d - 2 * DIA, d + DIA, cache)

        for b in por_data.get(d, ()):
            if resposta(b.pk, larga) != resposta(b.pk, curta):
                estavel = False

    out.append("ESTAVEL " + ("sim" if estavel else "nao"))
    return out


[nome] = """
CASO.n entrada --casos [nao verificado]
CASO.pessoa app/colaboradores/models.py:283
CASO.comp entrada --casos [nao verificado]
CASO.datas entrada --casos [nao verificado]
JANELA entrada --casos [nao verificado]
B.universo app/ponto/turnos.py:2997-3030
B.timestamp app/ponto/models.py:28
B.tipo app/ponto/models.py:29
B.dia_juiz app/ponto/turnos.py:3041-3066,3119-3127
B.dias_turno app/ponto/turnos.py:43,1864-1885
T.dia app/ponto/turnos.py:43
T.entrada app/ponto/turnos.py:43; app/ponto/models.py:28
T.saida app/ponto/turnos.py:43; app/ponto/models.py:28
T.aberto app/ponto/turnos.py:43
FOLGA app/ponto/turnos.py:1848-1861
HISTORICO app/ponto/turnos.py:3154-3246
ESTAVEL app/ponto/turnos.py:1864,3041; comparacao por PK
ESTAVEL.janela_curta x_2 fornecido [nao verificado]
FOTO_CONSULTA_LOCAL app/config/settings/base.py:94
LINHAS_ANTES.batida app/ponto/models.py:12
LINHAS_ANTES.celula app/escala/models.py:1793
LINHAS_ANTES.fechamento app/ponto/models.py:403
LINHAS_DEPOIS.batida app/ponto/models.py:12
LINHAS_DEPOIS.celula app/escala/models.py:1793
LINHAS_DEPOIS.fechamento app/ponto/models.py:403
ERRO classe Python da excecao por caso [nao verificado]
SEM_FICHA casos sem conclusao nesta execucao [nao verificado]
CONCLUIU contagem da entrada e dos erros [nao verificado]
"""


def medir(args, casos, estado):
    import django

    estado["etapa"] = "guarda_configuracao"

    if settings.DATABASES["default"]["USER"] != "leitor":
        raise RuntimeError("usuario recusado")

    # Guarda reaproveitada de x_1.
    # app/config/settings/saas.py:138,162
    settings.LOGGING_CONFIG = None
    settings.CACHES = {
        alias: {
            "BACKEND": "django.core.cache.backends.locmem.LocMemCache",
            "LOCATION": alias,
        }
        for alias in settings.CACHES
    }

    logging.disable(logging.CRITICAL)
    django.setup()
    timezone.activate(ZoneInfo(settings.TIME_ZONE))
    connections.close_all()

    grupos = defaultdict(list)
    for caso in casos:
        grupos[caso["cid"]].append(caso)

    estado["etapa"] = "guarda_transacao"
    blocos = {}

    with foto_em_leitura(args.schema) as foto:
        emitir(linha("FOTO_CONSULTA_LOCAL", instante=foto))

        estado["etapa"] = "contagens_antes"
        antes = contagens()
        emitir(linha("LINHAS_ANTES", **antes))

        try:
            estado["etapa"] = "casos"

            for cid, grupo in grupos.items():
                ini = min(c["ini"] for c in grupo)
                fim = max(c["fim"] for c in grupo)
                carga = None

                for caso in grupo:
                    try:
                        with transaction.atomic():
                            if carga is None:
                                carga = carregar(cid, ini, fim)

                            bloco = apurar_casos(caso, carga)

                        blocos[caso["i"]] = bloco

                    except Exception as erro:
                        emitir(
                            f"ERRO caso={caso['n']} {col(cid)} "
                            f"classe={type(erro).__name__} {NV}"
                        )

            # Preserva a ordem da entrada, inclusive numeros repetidos.
            for caso in casos:
                bloco = blocos.get(caso["i"])
                if bloco is not None:
                    for texto in bloco:
                        emitir(texto)
                    estado["concluidos"].add(caso["i"])

        finally:
            estado["etapa"] = "contagens_depois"
            depois = contagens()
            emitir(linha("LINHAS_DEPOIS", **depois))

        estado["etapa"] = "rollback"

    return (
        antes == depois
        and len(estado["concluidos"]) == len(casos)
    )


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--schema", required=True)
    parser.add_argument("--casos", required=True)

    casos = []
    estado = {"concluidos": set(), "etapa": "entrada"}
    ok = False

    sys.excepthook = lambda *_: None

    try:
        args = parser.parse_args()
        casos = ler_casos(args.casos)
        ok = medir(args, casos, estado)

    finally:
        connections.close_all()

        for fonte in [nome].strip().splitlines():
            emitir("FONTE " + fonte)

        faltantes = [
            c for c in casos if c["i"] not in estado["concluidos"]
        ]

        emitir("SEM_FICHA " + (
            " ".join(
                f"{c['n']}:{col(c['cid'])}" for c in faltantes
            ) or "-"
        ))

        if not ok:
            emitir(f"INCOMPLETA etapa={estado['etapa']} {NV}")

        emitir(f"CONCLUIU universo={len(casos)} erros={len(faltantes)}")

    raise SystemExit(0 if ok else 1)
```

## 24/12 06:13 -- HISTORICO (mais de 24 h) · sessao 1d7aaa314720 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde | proximo: colher as fichas em leitura | onde: app/escala/models.py:1793

```python
# Executar a partir de app/, com DJANGO_SETTINGS_MODULE da copia:
# python -B - --schema ESQUEMA_DA_COPIA --casos casos.json
#
# Sonda nao executada. Dados e comportamento em execucao: [nao verificado].
# Guarda: x_1_sonda_a2.py.txt e bin/sonda_leitura.sh:42.
# Proximidade da admissao/desligamento: mais dois dias de cada lado da janela.
# Os vinculos sao apresentados pelas vigencias gravadas e pela FK da celula.
# Nenhum desempate entre vinculos e efetuado.
# CLAUDE.md:31; app/docs/CORTES.md:1484; x_0_aval.txt.

import sys
sys.dont_write_bytecode = True

import argparse
import calendar
import datetime as dt
import json
import logging
import re
import unicodedata
from collections import defaultdict
from contextlib import contextmanager
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, connections, transaction
from django.db.models import Q
from django.utils import timezone


NV = "[nao verificado]"
DIA = dt.timedelta(days=1)
CHAVES_MARCOS = ("hi", "hii", "hfi", "hii2", "hfi2", "hf")


def emitir(texto):
    print(texto, flush=True)


def col(cid):
    return f"col{cid:03d}"


def valor(v):
    if v is None:
        return "nulo"
    if isinstance(v, bool):
        return "sim" if v else "nao"
    if isinstance(v, dt.datetime):
        if timezone.is_aware(v):
            v = timezone.localtime(v)
        return v.isoformat(timespec="seconds")
    if isinstance(v, dt.time):
        return v.isoformat(timespec="seconds")
    if isinstance(v, dt.date):
        return v.isoformat()
    if v == "":
        return "vazio"
    return str(v)


def linha(rotulo, **campos):
    return rotulo + " " + " ".join(
        f"{k}={valor(v)}" for k, v in campos.items()
    )


def codigo(modelo, campo, v):
    if v is None or v == "":
        return v
    permitidos = dict(modelo._meta.get_field(campo).flatchoices)
    return v if v in permitidos else NV


def data_iso(v):
    if not isinstance(v, str):
        return None
    if not re.fullmatch(r"[0-9]{4}-[0-9]{2}-[0-9]{2}", v):
        return None
    a, m, d = map(int, v.split("-"))
    if not 1 <= a <= 9999 or not 1 <= m <= 12:
        return None
    if not 1 <= d <= calendar.monthrange(a, m)[1]:
        return None
    return dt.date(a, m, d)


def marco(v):
    if v is None:
        return None
    if not isinstance(v, str):
        return NV
    if not re.fullmatch(
        r"(?:[01][0-9]|2[0-3]):[0-5][0-9](?::[0-5][0-9])?", v
    ):
        return NV
    return dt.time.fromisoformat(v)


def dia_local(v):
    if v is None:
        return None
    return timezone.localtime(v).date() if timezone.is_aware(v) else v.date()


def dentro(d, ini, fim):
    return d is not None and ini <= d <= fim


def intercepta(inicio, termino, ini, fim):
    return inicio is not None and inicio <= fim and (
        termino is None or termino >= ini
    )


def limites(ini, fim):
    return (
        timezone.make_aware(dt.datetime.combine(ini, dt.time.min)),
        timezone.make_aware(dt.datetime.combine(fim + DIA, dt.time.min)),
    )


def datas_texto(datas):
    return ",".join(str(d) for d in sorted(set(datas))) or "-"


def norm(s):
    s = unicodedata.normalize("NFKD", (s or "").strip())
    return "".join(c for c in s if not unicodedata.combining(c)).lower()


def ler_casos(caminho):
    with open(caminho, encoding="utf-8") as arquivo:
        bruto = json.load(arquivo)

    if not isinstance(bruto, list) or len(bruto) > 400:
        raise ValueError("universo invalido")

    casos = []
    for i, item in enumerate(bruto):
        n = item["n"]
        pessoa = item["pessoa"]
        comp = item["comp"]
        datas = item["datas"]

        if type(n) is not int:
            raise ValueError("numero invalido")
        if not isinstance(pessoa, str) or not re.fullmatch(r"col[0-9]{3,}", pessoa):
            raise ValueError("pessoa invalida")
        cid = int(pessoa[3:])
        if cid <= 0 or pessoa != col(cid):
            raise ValueError("identificador invalido")
        if not isinstance(comp, str) or not data_iso(comp + "-01"):
            raise ValueError("competencia invalida")
        if not isinstance(datas, list) or not datas:
            raise ValueError("datas ausentes")

        datas = [data_iso(d) for d in datas]
        if any(d is None for d in datas) or datas != sorted(datas):
            raise ValueError("datas invalidas")

        casos.append({
            "i": i, "n": n, "cid": cid, "comp": comp, "datas": datas,
            "ini": min(datas) - 2 * DIA,
            "fim": max(datas) + 2 * DIA,
        })
    return casos


@contextmanager
def foto_em_leitura(schema):
    # app/config/settings/saas.py:83-93; bin/sonda_leitura.sh:42.
    if connection.vendor != "postgresql":
        raise RuntimeError("backend invalido")
    if not hasattr(connection, "set_schema"):
        raise RuntimeError("backend sem selecao de esquema")
    if not re.fullmatch(r"[a-zA-Z_][a-zA-Z_0-9]*", schema):
        raise ValueError("esquema invalido")

    connection.set_schema(schema)

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SET LOCAL statement_timeout = '90s'")
            cursor.execute("""
                SELECT current_user, session_user, current_schema(),
                       current_setting('transaction_read_only'),
                       statement_timestamp()
            """)
            usuario, sessao, esquema, leitura, foto = cursor.fetchone()

            if (usuario, sessao, esquema, leitura) != (
                "leitor", "leitor", schema, "on"
            ):
                raise RuntimeError("guarda de leitura recusou")

        try:
            yield foto
        finally:
            transaction.set_rollback(True)


def contagens():
    from escala.models import CelulaDia
    from ponto.models import Batida, FechamentoMensal

    return {
        "batida": Batida.objects.count(),
        "celula": CelulaDia.objects.count(),
        "fechamento": FechamentoMensal.objects.count(),
    }


def carregar(cid, ini, fim):
    from colaboradores.models import Colaborador
    from escala.models import CelulaDia, EscalaColaborador, FolgaDia
    from ponto.models import Batida, Ausencia, Justificativa
    from ferias.models import AgendamentoFerias, SolicitacaoFerias, Afastamento
    from chamados.models import (
        ChamadoColaborador, PerguntaDisputa, RegularizacaoItemBatida,
    )

    lo, hi = limites(ini, fim)

    colaborador = Colaborador.objects.values(
        "data_admissao", "data_demissao", "empresa__regime_trabalhista",
    ).get(pk=cid)

    batidas = list(Batida.objects.filter(
        colaborador_id=cid, timestamp__gte=lo, timestamp__lt=hi,
    ).order_by("timestamp", "pk").values(
        "pk", "timestamp", "tipo", "origem", "canal", "is_intervalo",
        "aprovada", "retratada_em", "criado_em",
    ))

    celulas = list(CelulaDia.objects.filter(
        colaborador_id=cid, data__range=(ini, fim),
    ).order_by("data", "pk").values(
        "data", "trabalha", "origem", "dna", "escala_geradora_id",
        "regenerada_em", "regeneracoes",
    ))

    geradoras = {
        c["escala_geradora_id"] for c in celulas
        if c["escala_geradora_id"] is not None
    }

    # Inclui geradoras nomeadas mesmo quando sua vigencia gravada
    # nao intercepta a janela.
    vinculos = list(EscalaColaborador.objects.filter(
        Q(colaborador_id=cid) | Q(pk__in=geradoras)
    ).order_by("data_inicio", "pk").values(
        "pk", "colaborador_id", "data_inicio", "data_fim", "ativa",
        "tipo_escala__tipo_ciclo", "tipo_escala__tipo_base",
        "trabalha_em_feriado",
        "posto__municipio__uf", "posto__municipio__nome",
    ))

    folgas = list(FolgaDia.objects.filter(
        escala_colaborador_id__in=[v["pk"] for v in vinculos],
        data__range=(ini, fim),
    ).order_by("data", "pk").values(
        "escala_colaborador_id", "data", "tipo",
    ))

    ausencias = list(Ausencia.objects.filter(
        colaborador_id=cid, data__lte=fim,
    ).filter(
        Q(data_fim__gte=ini) | Q(data_fim__isnull=True)
    ).order_by("data", "pk").values(
        "tipo", "data", "data_fim", "status", "hora_ini", "hora_fim",
        "chamado_origem_id",
    ))

    ferias = list(AgendamentoFerias.objects.filter(
        periodo_aquisitivo__colaborador_id=cid,
        data_inicio__lte=fim, data_fim__gte=ini,
    ).order_by("data_inicio", "pk").values(
        "data_inicio", "data_fim", "status",
    ))

    solicitacoes = list(SolicitacaoFerias.objects.filter(
        colaborador_id=cid,
        data_inicio_desejada__lte=fim, data_fim_desejada__gte=ini,
    ).order_by("data_inicio_desejada", "pk").values(
        "data_inicio_desejada", "data_fim_desejada", "status",
    ))

    afastamentos = list(Afastamento.objects.filter(
        colaborador_id=cid, data_inicio__lte=fim,
    ).filter(
        Q(data_retorno_real__gte=ini) | Q(data_retorno_real__isnull=True)
    ).order_by("data_inicio", "pk").values(
        "motivo", "data_inicio", "data_retorno_real",
        "data_retorno_estimada",
    ))

    justificativas = list(Justificativa.objects.filter(
        colaborador_id=cid,
    ).order_by("data_turno", "pk").values(
        "pk", "tipo", "status", "data_turno", "chamado_origem_id",
        "batida_entrada__timestamp", "batida_gerada__timestamp",
        "saida_informada",
    ))

    chamados = list(ChamadoColaborador.objects.filter(
        colaborador_id=cid,
    ).order_by("criado_em", "pk").values(
        "pk", "modulo_origem", "status_local", "contexto_json",
        "celula__data", "criado_em",
        "justificativa_relacionada__status",
        "justificativa_relacionada__data_turno",
    ))

    perguntas = list(PerguntaDisputa.objects.filter(
        colaborador_id=cid,
    ).order_by("pk").values(
        "disputa__chamado_id", "chamado_destino_id", "data_evento",
        "celula__data", "batida_origem__timestamp",
    ))

    regularizacoes = list(RegularizacaoItemBatida.objects.filter(
        regularizacao__colaborador_id=cid,
        data__range=(ini, fim),
    ).order_by("data", "pk").values(
        "regularizacao__chamado_id", "data",
    ))

    return {
        "colaborador": colaborador,
        "batidas": batidas,
        "celulas": celulas,
        "vinculos": vinculos,
        "folgas": folgas,
        "ausencias": ausencias,
        "ferias": ferias,
        "solicitacoes": solicitacoes,
        "afastamentos": afastamentos,
        "justificativas": justificativas,
        "chamados": chamados,
        "perguntas": perguntas,
        "regularizacoes": regularizacoes,
    }


def ausencia_toca(a, ini, fim, tipos):
    if a["data_fim"] is not None:
        return intercepta(a["data"], a["data_fim"], ini, fim)

    # TipoAusencia.fim: app/ponto/models.py:606.
    # Data final desconhecida permanece desconhecida.
    if tipos.get(a["tipo"]) == "dia_unico":
        return dentro(a["data"], ini, fim)

    return a["data"] <= fim


def ficha_chamados(carga, ini, fim, ausencias):
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.modulos import MOTIVOS, MOTIVOS_APOSENTADOS
    from ponto.models import Justificativa

    catalogo = {**MOTIVOS_APOSENTADOS, **MOTIVOS}
    alvos = defaultdict(set)
    aprovacoes = defaultdict(set)
    ligados = set()
    batidas = {b["pk"]: b["timestamp"] for b in carga["batidas"]}
    saida = []

    def acrescentar(ch, fonte, data):
        if ch is not None and data is not None:
            alvos[ch].add((fonte, data))
            if dentro(data, ini, fim):
                ligados.add(ch)

    for a in ausencias:
        ch = a["chamado_origem_id"]
        if ch is not None:
            ligados.add(ch)
            acrescentar(ch, "ausencia_inicio", a["data"])
            acrescentar(ch, "ausencia_fim", a["data_fim"])

    for j in carga["justificativas"]:
        ch = j["chamado_origem_id"]
        data = j["data_turno"]
        aprovado = j["status"] == "aprovada"

        acrescentar(ch, "justificativa_origem", data)
        if ch is not None:
            aprovacoes[ch].add(aprovado)

        toca = dentro(data, ini, fim) or any(
            dentro(dia_local(j[campo]), ini, fim)
            for campo in (
                "batida_entrada__timestamp",
                "batida_gerada__timestamp",
                "saida_informada",
            )
        )
        if toca:
            if ch is not None:
                ligados.add(ch)
            saida.append(linha(
                "JUSTIFICATIVA",
                tipo=codigo(Justificativa, "tipo", j["tipo"]),
                situacao=codigo(Justificativa, "status", j["status"]),
                data_alvo=data,
                aprovada=aprovado,
            ))

    for p in carga["perguntas"]:
        for ch in {p["disputa__chamado_id"], p["chamado_destino_id"]}:
            acrescentar(ch, "pergunta_data_evento", p["data_evento"])
            acrescentar(ch, "pergunta_celula", p["celula__data"])
            acrescentar(
                ch, "pergunta_batida",
                dia_local(p["batida_origem__timestamp"]),
            )

    for r in carga["regularizacoes"]:
        acrescentar(
            r["regularizacao__chamado_id"], "regularizacao_data", r["data"]
        )

    sem_alvo = 0

    for ch in carga["chamados"]:
        pk = ch["pk"]
        modulo = ch["modulo_origem"]
        ctx = ch["contexto_json"]
        ctx = ctx if isinstance(ctx, dict) else {}

        acrescentar(pk, "celula", ch["celula__data"])
        acrescentar(
            pk, "justificativa_relacionada",
            ch["justificativa_relacionada__data_turno"],
        )

        status_just = ch["justificativa_relacionada__status"]
        if status_just is not None:
            aprovacoes[pk].add(status_just == "aprovada")

        # Somente campos de data estruturados.
        chave = catalogo.get(modulo, {}).get("chave_data")
        chaves = {
            "data", "data_turno", "data_inicio", "data_fim",
            "data_demissao", "data_exemplo",
        }
        if chave:
            chaves.add(chave)

        for k in chaves:
            acrescentar(pk, "contexto." + k, data_iso(ctx.get(k)))

        inicio = data_iso(ctx.get("data_inicio"))
        termino = data_iso(ctx.get("data_fim"))
        if inicio is not None and termino is not None:
            if intercepta(inicio, termino, ini, fim):
                ligados.add(pk)

        # Identificador interno usado exclusivamente para associacao.
        bid = ctx.get("batida_id")
        if isinstance(bid, str) and re.fullmatch(r"[0-9]+", bid):
            bid = int(bid)
        if type(bid) is int and bid in batidas:
            acrescentar(pk, "batida_referenciada", dia_local(batidas[bid]))

        if not alvos[pk]:
            sem_alvo += 1
            # Chamado sem alvo conhecido, mas criado dentro da janela.
            if dentro(dia_local(ch["criado_em"]), ini, fim):
                ligados.add(pk)

        if pk not in ligados:
            continue

        alvo = ",".join(
            f"{fonte}/{data}" for fonte, data in sorted(alvos[pk])
        ) or NV
        aprovado = ",".join(
            valor(a) for a in sorted(aprovacoes[pk])
        ) or NV

        saida.append(linha(
            "CHAMADO",
            tipo=modulo if modulo in catalogo else NV,
            situacao=codigo(
                ChamadoColaborador, "status_local", ch["status_local"]
            ),
            data_alvo=alvo,
            aprovada_justificativa=aprovado,
            criado_em=ch["criado_em"],
        ))

    saida.append(linha(
        "CHAMADOS_SEM_ALVO_IDENTIFICADO",
        quantidade=sem_alvo,
        alcance_na_janela=NV,
    ))
    return saida


def ficha(caso, carga, feriados, tipos):
    from colaboradores.models import Empresa
    from escala.models import CelulaDia, TipoEscala, FolgaDia
    from ponto.models import Batida, Ausencia
    from ferias.models import AgendamentoFerias, SolicitacaoFerias, Afastamento
    from core.models import Feriado

    ini, fim = caso["ini"], caso["fim"]
    cid = caso["cid"]

    out = [
        f"CASO {caso['n']} {col(cid)} {caso['comp']} "
        f"datas={datas_texto(caso['datas'])}",
        linha("JANELA", inicio=ini, fim=fim),
    ]

    for b in carga["batidas"]:
        if dentro(dia_local(b["timestamp"]), ini, fim):
            out.append(linha(
                "BATIDA",
                timestamp=b["timestamp"],
                tipo_gravado=codigo(Batida, "tipo", b["tipo"]),
                origem=codigo(Batida, "origem", b["origem"]),
                canal=codigo(Batida, "canal", b["canal"]),
                intervalo_gravado=b["is_intervalo"],
                aprovada=b["aprovada"],
                retratada=b["retratada_em"] is not None,
                retratada_em=b["retratada_em"],
                criado_em=b["criado_em"],
            ))

    celulas = {
        c["data"]: c for c in carga["celulas"]
        if dentro(c["data"], ini, fim)
    }
    geradoras = defaultdict(list)
    for data, c in celulas.items():
        if c["escala_geradora_id"] is not None:
            geradoras[c["escala_geradora_id"]].append(data)

    vinculos = [
        v for v in carga["vinculos"]
        if v["pk"] in geradoras or (
            v["colaborador_id"] == cid and
            intercepta(v["data_inicio"], v["data_fim"], ini, fim)
        )
    ]
    # Referencias locais da ficha. Nenhuma PK de vinculo e emitida.
    refs = {v["pk"]: f"V{i}" for i, v in enumerate(vinculos, 1)}

    d = ini
    while d <= fim:
        c = celulas.get(d)
        if c is None:
            out.append(f"CELULA dia={d} sem celula")
        else:
            dna = c["dna"] if isinstance(c["dna"], dict) else {}
            marcos = dna.get("marcos")
            campo_marcos = {}

            if isinstance(marcos, dict):
                campo_marcos = {k: marco(marcos.get(k)) for k in CHAVES_MARCOS}

            out.append(linha(
                "CELULA",
                dia=d,
                trabalha=c["trabalha"],
                origem=codigo(CelulaDia, "origem", c["origem"]),
                regenerada=bool(c["regenerada_em"] or c["regeneracoes"]),
                regenerada_em=c["regenerada_em"],
                regeneracoes=c["regeneracoes"],
                geradora=refs.get(c["escala_geradora_id"], NV)
                if c["escala_geradora_id"] is not None else None,
                dna_tipo_ciclo=codigo(
                    TipoEscala, "tipo_ciclo", dna.get("tipo_ciclo")
                ),
                marcos_gravados=isinstance(marcos, dict),
                **campo_marcos,
            ))
        d += DIA

    c = carga["colaborador"]
    out.append(linha(
        "CADASTRO",
        regime=codigo(
            Empresa, "regime_trabalhista", c["empresa__regime_trabalhista"]
        ),
    ))

    if not vinculos:
        out.append("VINCULO sem linha na janela")

    for v in vinculos:
        out.append(linha(
            "VINCULO",
            ref=refs[v["pk"]],
            mesma_pessoa=v["colaborador_id"] == cid,
            inicio=v["data_inicio"],
            fim=v["data_fim"],
            ativa=v["ativa"],
            tipo_ciclo=codigo(
                TipoEscala, "tipo_ciclo", v["tipo_escala__tipo_ciclo"]
            ),
            tipo_base=codigo(
                TipoEscala, "tipo_base", v["tipo_escala__tipo_base"]
            ),
            trabalha_em_feriado=v["trabalha_em_feriado"],
            geradora_em=datas_texto(geradoras[v["pk"]]),
            municipio_cadastrado=bool(v["posto__municipio__nome"]),
        ))

    for campo in ("data_admissao", "data_demissao"):
        data = c[campo]
        if data is None or dentro(data, ini -

[truncado em 20000 de 33411 caracteres]

## 24/12 05:44 -- HISTORICO (mais de 24 h) · sessao 08b03482640c · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: acrescentar a contraprova do col428 sem aprovação na fila | onde: app/ponto/tests/test_v3_justificativa_ate_previsto.py:114

1. **O bloqueio de S2 sumiu.** O arquivo está ausente da árvore candidata. Os hashes dos três arquivos conferem com os de x_1. Na leitura, não sobrou import, criador, nome ou frase exclusiva de S2. Os quatro auxiliares compartilhados continuam em uso nos casos mantidos. `x_1_diff.patch:3`, `:131`, `:247` · `x_2_laudo_anterior.md:3` · `app/ponto/tests/test_v3_pausa_l084.py:25`, `:90` · `app/ponto/tests/test_v3_par_nao_adjacente.py:18`, `:45` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:19`, `:60`

2. **A mensagem fecha o item 1 da fila.** Ela descreve os quatro casos nos três arquivos de teste, a retirada de S2 pela fronteira da competência 10 e os três pinos. No col789, distingue os **440 min do mensal gravado**, os **0 min do dia gravado** e os **0 min do mensal recalculado na montagem**. Também limita MA, MB e MC ao col1023 e seus controles, conforme a medição relatada no laudo anterior. `x_4_mensagem_do_commit.txt:1`, `:3`, `:6`, `:12` · `x_3_dados_reais.md:67`, `:68` · `x_2_laudo_anterior.md:29`, `:33` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:109` · `app/ponto/services/fechamento.py:1532` · `app/folha/export.py:385`

3. **A contraprova do col428 segue em fila.** O caso usa a aprovação persistida da foto e passa pelo fechamento real. A lacuna é que os 71 min também poderiam passar com uma implementação que abonasse qualquer déficit. Repetir a montagem com as mesmas batidas, sem aprovação e com abono esperado de zero, distinguiria esse comportamento. A lacuna de cobertura não demonstra regressão nem descumprimento da entrega obrigatória pelo PRINCÍPIO. `x_3_dados_reais.md:80` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:34`, `:52`, `:84`, `:114`, `:120` · `app/ponto/services/fechamento.py:913` · `app/docs/CORTES.md:693` · `CLAUDE.md:166`, `:169`, `:174`

Comparação direta com os commits `5df75c50c` e `d82a1d0a9`, reexecução dos mutantes, suíte inteira e recálculo do mês real completo do col789: [nao verificado].

## 24/12 05:41 -- HISTORICO (mais de 24 h) · sessao bcd94eeddfb5 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: alinhar S2 à fronteira de produção ou retirar o caso do lote | onde: app/ponto/tests/test_v3_intra_dia_misto.py:58

**Bloqueio — S2 exercita uma chamada que o fechamento da competência 10 não faz.** O teste entra depois da classificação, como declara, mas monta `ResultadoMes` e passa `particao_ft=([folga], [], [])`. Na competência 10, o fechamento chama o calculador com `particao_ft=None` e `feriado_classificado=False`. A partição só chega a essa porta a partir da competência 11. Com o vínculo e a célula da fixture, os dois períodos atribuídos a 06/10 consultariam o mesmo `trabalha=True` e seriam classificados como normais. A existência de um dia misto real com outro cadastro está [nao verificado]. O contraexemplo ao teste é uma correção que faça a competência 10 pagar os 60/100 pela chamada que ela usa em produção e deixe o pino vermelho. É uma entrega obrigatória de fronteira, nos termos do PRINCÍPIO. `app/ponto/tests/test_v3_intra_dia_misto.py:30`, `:50`, `:58` · `app/ponto/services/fechamento.py:753`, `:1528` · `app/folha/export.py:385` · `app/ponto/motor_calculo_v2.py:2864`, `:2887` · `app/escala/models.py:1234` · `CLAUDE.md:166`

### Contas pela regra

| Caso | Conta refeita | Resultado de hoje |
|---|---|---|
| **S2**, 06/10 | Na composição declarada, a pausa normal integral suprime `60 − 60 = 0`. A pausa de 20 suprime `60 − 20 = 40`, acima da tolerância de 10. Na parcela de folga trabalhada de 15h a 22h, os 60 min sem gozo indenizam. Totais **60** e **100**. `app/docs/LEIS.md:80` · `app/docs/PROMPTS.md:299` · `app/ponto/tests/test_v3_intra_dia_misto.py:35` | Pinos em 60 e 100, gêmeos em **0** na chamada sintética. `app/ponto/tests/test_v3_intra_dia_misto.py:66` · `x_6_recorte.txt:9` |
| **col1023**, 06/11 | De 10:00:07.385 a 18:20:57.797 são **500 min inteiros**. As distâncias a 14:40 e 23:00 são aproximadamente **279 min 53 s** e **279 min 2 s**. As duas superam 180 min, então o desconto cadastral é **zero** pelo aval nominal. No controle, 14:40–23:00 dá `500 − 60 = 440`, com um desconto. `x_2_dados_reais.md:8`, `:12` · `app/docs/LEIS.md:118`, `:82` · `app/docs/PROMPTS.md:3996` · `app/ponto/tests/test_v3_pausa_l084.py:125`, `:136` | Verde no recorte, janela ligada e desligada. A asserção é sobre `horas_trabalhadas` do `DiaPago`. A foto traz 500,84 nessa rubrica, **480** na ata e **440** em `DiaPago.minutos_realizados`. `x_6_recorte.txt:2` · `x_2_dados_reais.md:13`, `:16` · `app/ponto/tests/test_v3_pausa_l084.py:128` |
| **col211**, 03/09 | Na escala 15h–03h, a marca 21:01 gravada como `E` cumpre o papel de ida à pausa. A volta é 22:00. Com as bordas reduzidas ao minuto, 14:51–21:01 dá **370** e 22:00–02:50 dá **290**, ambos no dia de início. Total **660 realizados na ata**. Sobram 20:00 e 21:02. `x_2_dados_reais.md:23`, `:35`, `:36` · `app/docs/LEIS.md:119`, `:121` · `app/docs/BACKLOG.md:1378` · `app/ponto/turnos.py:588`, `:739` | Pino em **660**, gêmeo em **599**. A ida às 20:00 deixa `309 + 290 = 599`. `app/ponto/tests/test_v3_par_nao_adjacente.py:98` · `app/escala/utils.py:478` · `x_6_recorte.txt:13` |
| **col789**, 11/10 | `10:00–18:20 − 60 = 440` previstos. A única entrada, às 11:00, fica sem saída. Com **0** realizado e justificativa aprovada, cabe `max(0, 440 − 0) = 440` de abono diário. Na fixture, a soma diária e o mensal devem dar os mesmos **440**. `x_2_dados_reais.md:56`, `:63`, `:65` · `app/docs/CORTES.md:693` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:103` | Pino em **440**, gêmeo em **0** no dia, na soma dos dias e no mensal recalculado da fixture. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:105` · `x_6_recorte.txt:17` |
| **col428**, 25/09 | `07:00–19:00 − 60 = 660` previstos. Pelos minutos da ata, `08:11–12:00 = 229` e `13:00–19:00 = 360`. São **589** realizados. A justificativa aprovada cobre `660 − 589 = 71`, e `589 + 71 = 660`. `x_2_dados_reais.md:73`, `:79`, `:81` · `app/docs/CORTES.md:693` · `app/ponto/turnos.py:588`, `:739` | Pino em **71**, gêmeo em **0**. O teste cobra abono e o total do dia. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114` · `x_6_recorte.txt:15` |

Os gabaritos normativos acima saem da L-110 aplicada às batidas e ao cadastro. Os **0** e **599** caracterizam a execução atual. `app/docs/LEIS.md:138` · `app/ponto/tests/test_o280_bateria_da_lei.py:50` · `x_6_recorte.txt:8`

### Motivos dos laudos anteriores e portas

- **S2.** A competência 09 fora da vigência foi corrigida para 06/10, já na competência 10 pelo corte 21. A injeção manual dos dois tipos de período continua. Agora está explícita a fronteira pós-classificação, mas a chamada atribuída ao fechamento de outubro continua incorreta, pelo bloqueio acima. `app/ponto/tests/test_v3_intra_dia_misto.py:1`, `:38`, `:50` · `app/ponto/janelas.py:22` · `app/docs/PROMPTS.md:299` · `app/ponto/services/fechamento.py:1532`
- **col1023.** Saiu a cobrança anterior de desconto parcial em dia L-084. Entraram as batidas reais com segundos, o cadastro do dia, as duas posições da janela de HE e o controle de desconto único. A montagem chama cartório, motor CCT e `lavrar`, e relê o `DiaPago`. A justificativa rejeitada da foto ficou fora da fixture. O docstring delimita o caso a trabalhado e desconto de pausa. `app/docs/PROMPTS.md:3990`, `:3996` · `x_2_dados_reais.md:8`, `:14` · `app/ponto/tests/test_v3_pausa_l084.py:1`, `:75`, `:90`, `:115`, `:136`
- **col211.** Saíram a geometria 19h–07h, a omissão da marca das 20h e a montagem em que a deduplicação podia remover a batida sob teste. Entraram as seis marcas reais, com o `E` de 21:01 entre os dois `S`, o controle de que todas chegam livres ao alinhamento e o pino em 660 com gêmeo em 599. O docstring cita a falha de adjacência e descreve uma batida solta, que é o que a fixture exerce. A cobertura de uma pausa interna inteira pertence a outro caso. `app/ponto/tests/test_v3_par_nao_adjacente.py:1`, `:24`, `:65`, `:75`, `:98` · `app/escala/utils.py:480`, `:1478` · `app/docs/PROMPTS.md:2003`
- **Ata de partida do col211.** As lâmpadas e órfãs condicionam os papéis e o primeiro pareamento. O cartório volta a alinhar as batidas, monta novas lâmpadas e calcula o realizado com o novo pareamento. A fixture começa sem `minutos_realizados` e confere a ata relida com `julgada_em` novo. Ela prova a releitura a partir da ata gravada de x₂. O resultado de uma primeira lavra sem essa ata está [nao verificado]. `app/ponto/tests/test_v3_par_nao_adjacente.py:49`, `:85` · `app/escala/utils.py:1624`, `:2066`, `:2078`, `:2233` · `app/ponto/services/cartorio.py:780`
- **col789 e col428.** As fixtures carregam a aprovação como fato já decidido. A porta de aprovação pode produzir esse estado sem gerar batida quando falta `saida_informada`. O teste chama cartório, leitor da grade e fechamento, e confere previsto e realizado até o `DiaPago` persistido. `app/ponto/services/justificativa.py:385`, `:443` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:30`, `:44`, `:52`

### Gêmeos, RED e mutantes

Os gêmeos passam pelas mesmas montagens dos pinos. S2 confere os três segmentos e as duas parcelas de trabalho antes de ler a intra. Col211 exige turno fechado, par da pausa, seis batidas livres e ata relavrada. Os abonos conferem ata, grade e linha financeira. Col789 ainda exige três dispensas por justificativa. Assim, um zero vindo de resultado vazio ou linha ausente derruba as verificações compartilhadas. A lacuna específica do col428 está na fila abaixo. `app/ponto/tests/test_v3_intra_dia_misto.py:55` · `app/ponto/tests/test_v3_par_nao_adjacente.py:65`, `:85` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:40`, `:52`, `:77`

Uma falha qualquer no corpo pode ser absorvida por `expectedFailure`. Um erro na montagem compartilhada derruba o gêmeo. O pino só dá `unexpected success` quando todas as suas asserções passam. No RED fornecido, os cinco caíram nos valores, inclusive col789 depois de conferir a igualdade da soma com o mensal. Na cura provisória, os cinco pinos inverteram e os cinco gêmeos caíram. MA fez col1023 cair para **440** nas duas configurações, MB para **220** com janela ligada, e MC fez os controles caírem para **380** nas duas. A cura é evidência de sensibilidade dos testes. Seu ramo de abono também cobre indiscriminadamente `tipo_dia == 'trabalho'`, por isso o recorte não demonstra que ele distingue dias com aprovação. `app/ponto/tests/test_o280_bateria_da_lei.py:50` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:106` · `x_6_recorte.txt:3`, `:4`, `:5`, `:6`, `:7`, `:8`

### Fila

1. **Precisar a mensagem sobre o col789 e o alcance das provas.** O docstring dá a conta devida, e o nome do gêmeo diz “recalculados em zero”. A mensagem do commit lista o valor da regra e a existência do gêmeo, mas deixa implícita a distinção: o **mensal gravado tinha 440**, o **dia gravado tinha 0**, e o **mensal recalculado na fixture deu 0**. O recálculo do mês real completo está [nao verificado]. A mensagem também pode explicitar que MA, MB e MC atingiram os casos do col1023 e seus controles. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:1`, `:109` · `x_2_dados_reais.md:67`, `:68` · `x_6_recorte.txt:4`, `:5`, `:6`, `:17` · `mensagem do commit d82a1d0a9:3`, `:10`
2. **Dar ao col428 uma contraprova da aprovação.** O gêmeo demonstra que chegou ao abono zero com 589 realizados. Como as quatro lâmpadas já têm batidas, suas asserções também podem passar se o fechamento deixar de consumir a aprovação persistida. Um controle sem aprovação distinguiria a regra de abonar qualquer déficit, que a cura provisória consegue fazer passar. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:40`, `:84`, `:114`, `:120` · `app/ponto/services/cartorio.py:881` · `app/ponto/services/fechamento.py:913` · `x_6_recorte.txt:7`

### Selos

| Selo | Veredito por leitura |
|---|---|
| **Relógio** | Os quatro têm `freeze_time`, que o varredor reconhece antes de procurar chamadas ao relógio real. `app/core/tests/test_selo_teste_sem_relogio.py:28`, `:48`, `:67` · `app/ponto/tests/test_v3_intra_dia_misto.py:25` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:27` · `app/ponto/tests/test_v3_par_nao_adjacente.py:41` · `app/ponto/tests/test_v3_pausa_l084.py:87` |
| **Nome e CPF** | O selo varre o Git do repositório **público**, usando a lista do banco e um padrão de CPF. A aprovação dos literais contra o universo publicado e a correspondência com pessoas reais estão [nao verificado]. `bin/tests/test_publicacao_sem_nome.sh:24`, `:37`, `:64` · `bin/nome_no_texto.py:41`, `:222` |
| **Cadastro** | O gate de escrita usa o censo de produção, que exclui `tests/` e `test_*.py`. As criações das fixtures ficam fora do censo. `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52` · `app/core/censo_escritas.py:78`, `:788` |
| **Inventário pessoal e inventário de casos** | O pessoal percorre modelos de tenant, sem efeito pelos quatro arquivos. O de casos busca módulos fixos e `test_inventario_*.py`. Os quatro `test_v3_*.py` ficam fora da exigência de `ETIQUETA`, que derrubou o primeiro lote. `bin/inventario_pessoal_dos_modelos.py:46`, `:65` · `app/folha/tests/_inventario_bateria.py:8` · `bin/gerar_inventario.py:232`, `:253` |
| **Proporção** | Os quatro caminhos satisfazem o critério de teste da classe B. A classificação de mão única para mudanças em `ponto/` segue o PRINCÍPIO. `bin/selo_proporcao.py:110`, `:126` · `CLAUDE.md:163` |
| **Importações e descoberta** | Os nomes importados existem. Os três consumidores importam funções. A descoberta coleta classes `TestCase`, então importar esses criadores não roda `PausaL084Test` duas vezes. Os quatro módulos também declaram casos próprios, como exige o selo de arquivo de teste. `app/core/tests/test_contract_import_local_resolve.py:59`, `:81` · `app/ponto/tests/test_v3_pausa_l084.py:25`, `:89`, `:130` · `app/ponto/tests/test_v3_intra_dia_misto.py:18`, `:67` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:19`, `:103` · `app/ponto/tests/test_v3_par_nao_adjacente.py:18`, `:98` · `/usr/lib/python3.12/unittest/loader.py:97` · `bin/tests/test_selo_nao_nasce_vazio.sh:40` |

O recorte fornecido registra **246 testes**, com **18 falhas esperadas**. A execução dos selos e o resultado da suíte inteira estão [nao verificado]. `x_6_recorte.txt:2` [nao verificado]

## 24/12 05:32 -- HISTORICO (mais de 24 h) · sessao 1ec0cc9ec3b1 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: registrar a nova decisão do LAÇO no RELATO | onde: CLAUDE.md:219 [nao verificado]

**B1 fechado.** O estado que falhava era a decisão apoiada em um zero agregado, sem universo por competência. O x_4 identifica a foto da sombra de 24/12 às 04:00, com pessoas com fechamento em quatro empresas. Os universos são **704 na comp. 10, 660 na 11 e 608 na 12**. Em cada uma, a s7 afeta **0 colaboradores, 0 dias e 0 minutos**. A estratificação por causa fica vazia. O x_5 apresenta essa resposta na seção 2, antes de decidir «reduzir escopo» na seção 3. `CLAUDE.md:228-229,250-269` `x_4_medida_por_competencia.txt:20-25` `x_5_decisao_do_laco.md:10-28`

**Conferência na cópia.** Os hashes recalculados de `app/` e das cinco subpastas coincidem com os valores que x_4 declara para s7 e main. Os hashes dos quatro arquivos alterados coincidem com os do diff fornecido. A busca em `app/`, fora de `app/docs/`, encontrou zero referências aos quatro arquivos. A comparação com a main usa os hashes do anexo. A repetição do `git diff` contra a main e a execução da sonda b ficam [nao verificado]. A s7 tem zero efeito atribuível sobre o gravado e o TXT. Quais competências já haviam sido exportadas e se havia erro anterior ficam [nao verificado]. `x_4_medida_por_competencia.txt:3-25` `x_5_decisao_do_laco.md:20-24`

**Diff x_1 — nenhum outro bloqueio ou item novo de fila pelo 7b.** Mantenho os itens conferidos em x_3. A skill entrega a regra do aval, preserva as guardas de lease e recusa, e o selo cobre o texto vigente. A equivalência de títulos com outra formatação Markdown já está registrada como saldo do Code. `CLAUDE.md:166-178` `x_2_aval.txt:1` `.claude/skills/raias-e-pouso/SKILL.md:74-76` `bin/codex_pergunta.sh:1203-1214` `bin/tests/test_copias_por_obra.sh:4-7,41-61` `app/docs/RELATO.md:3955`

A pétrea exige opus final com `APROVA-DIFF` antes do merge. O recibo, a suite inteira e a bateria de selos ficam [nao verificado]. O primeiro efeito da regra na origem e o teto de duas cópias por obra viva também ficam [nao verificado]. O total de 521 cópias não traz a distribuição por obra. `CLAUDE.md:175-178,344-355` `.claude/skills/raias-e-pouso/SKILL.md:67-75` `x_4_medida_por_competencia.txt:27` `app/docs/BACKLOG.md:3022`

## 24/12 05:31 -- HISTORICO (mais de 24 h) · sessao 92c11916a816 · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: medir os gêmeos, confirmar os REDs sem pino e rodar os mutantes na sessão | onde: app/ponto/tests/test_v3_intra_dia_misto.py:67

| Caso | Teste | Resposta da regra | Lei | Espera hoje | Gêmeo | Mutante que o caso pega | [nao verificado]
|---|---|---|---|---|---|---|
| S2 · pausa normal integral | `app/ponto/tests/test_v3_intra_dia_misto.py:67` | 0 + 60 = **60 min de intra** | `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` | Vermelho pinado. A partição deixa a intra da folga fora da soma. `app/ponto/calculador/alimentacao.py:394` | **0 min**, com 360 min normais e 420 de folga trabalhada na mesma data. `app/ponto/tests/test_v3_intra_dia_misto.py:58`, `:71` | Descartar a intra do período de folga ao compor a rubrica do dia. |
| S2 · pausa normal de 20 min | `app/ponto/tests/test_v3_intra_dia_misto.py:75` | (60 − 20) + 60 = **100 min de intra** | `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` | Vermelho pinado. A conta atual absorve também o vão entre os turnos. `app/ponto/calculador/nucleo.py:133`, `app/ponto/calculador/regras.py:891` | **0 min**, com 400 min normais e 420 de folga trabalhada. `app/ponto/tests/test_v3_intra_dia_misto.py:58`, `:79` | Sobrescrever os 40 min do normal pelos 60 min da folga. |
| col1023 · janela ligada e desligada | `app/ponto/tests/test_v3_pausa_l084.py:130`, `:133` | Pontas a mais de 180 min dos marcos, **0 de desconto e 500 min inteiros trabalhados no `DiaPago`** | `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996` | Verde sem pino. O crédito do par fechado pode compor o trabalhado de um turno em aberto. `app/ponto/motor_calculo_v2.py:2916`, `:2974` | Controle na linha seguinte, nas duas configurações. | Aplicar o recorte cadastral de 18h até a saída ao par creditado mesmo quando as duas pontas disparam a L-084. |
| Controle L-084 · pontas nos marcos | `app/ponto/tests/test_v3_pausa_l084.py:144`, `:147` | 500 − 60 = **440 min trabalhados**, com um desconto | `app/docs/PROMPTS.md:3990`, `:3996` | Verde sem pino. `app/ponto/motor_calculo_v2.py:3671` | Controle positivo do desconto, com janela ligada e desligada. | Descontar a mesma pausa no período e descontá-la de novo na soma ou na publicação. |
| col211 · par não adjacente | `app/ponto/tests/test_v3_par_nao_adjacente.py:98` | 370 + 290 = **660 min realizados na ata** | `app/docs/LEIS.md:119`, `:121`, `app/docs/BACKLOG.md:1378` | Vermelho pinado pela exigência de adjacência. `app/escala/utils.py:480` | **599 min na ata relida**, com as seis batidas presentes no alinhamento. `app/ponto/tests/test_v3_par_nao_adjacente.py:84`, `:108` | Reintroduzir `_iz == _i + 1` e perder o par de 21h01 a 22h por causa da solta de 21h02. |
| col789 · só entrada | `app/ponto/tests/test_v3_justificativa_ate_previsto.py:103` | 440 − 0 = **440 min abonados no dia**, com soma diária igual ao mensal | `app/docs/CORTES.md:693` | Vermelho pinado. O fechamento recalculado soma o mesmo mapa que alimenta o diário. `app/ponto/services/fechamento.py:1338`, `:1481` | **0 diário e 0 mensal previstos na fixture**, com entrada relida e três marcos dispensados. A foto fornecida traz 440 no mensal gravado. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:77`, `:109` | Excluir do mapa de abono o dia `trabalho` com justificativa aprovada e realizado zero. |
| col428 · trabalho parcial | `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114` | 660 − 589 = **71 min abonados** e 589 + 71 = 660 | `app/docs/CORTES.md:693` | Vermelho pinado. O mapa atual abona a classe `ausencia`. `app/ponto/services/dia_pago.py:412` | **0 min de abono**, com 589 realizados na ata relida e no dia pago. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:51`, `:120` | Exigir realizado zero para conceder abono e descartar o saldo de um dia parcialmente trabalhado. |

A conferência estática passou nos quatro arquivos da tabela. São 14 testes, com cinco pinos e cinco gêmeos. Os resultados em execução, os motivos do RED e a detecção dos mutantes estão [nao verificado]. [nao verificado]

Col879 ficou fora porque o dado fornecido não permite derivar os 747 min, e o dia do par pertence à DIA-DA-BATIDA-JUIZ-UNICO. `app/docs/CORTES.md:869`, `:907`. Col507 ficou fora porque o brief atribui ao DP a decisão sobre a falta e a justificativa no mesmo dia. A resolução desse caso está [nao verificado].

## 24/12 05:30 -- HISTORICO (mais de 24 h) · sessao 7586a17b3396 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: verde | proximo: registrar a medida do LAÇO e seguir os portões da s7 | onde: CLAUDE.md:219 [nao verificado]

### 1. Os bloqueios são da mesma classe?

**Sim.** Ambos bloqueiam a certificação do LAÇO por falta de comprovação do **QUANTO AFETA** antes da decisão. O x_2 aponta a falta da medida e o x_1 especifica o que o agregado ainda deixava sem prova. O gatilho por classe vale mesmo quando o `onde:` aponta para arquivos diferentes. `CLAUDE.md:222-229`

- **x_2, s6:** “x_6 escolhe reduzir escopo e registra a medição exigida como [nao verificado].” `anexo:x_2_laudo_s6.md:46-54`
- **x_1, s7:** “O dado fornecido não mostra a medição pela função real por competência, o universo e a estratificação usados, nem a situação das exportadas.” `anexo:x_1_laudo_s7.md:19-23`

### 2. Quanto afeta, antes da decisão?

O universo informado pelo x_4 é o de pessoas com fechamento em quatro empresas, na foto da sombra de 24/12 às 04:00. Os zeros são o efeito atribuível à s7. `anexo:x_4_medida_por_competencia.txt:20-23`

| Competência | Universo | Colaboradores afetados | Dias afetados | Minutos afetados | Fonte |
|---|---:|---:|---:|---:|---|
| 10 | 704 | 0 | 0 | 0 | `anexo:x_4_medida_por_competencia.txt:21` |
| 11 | 660 | 0 | 0 | 0 | `anexo:x_4_medida_por_competencia.txt:22` |
| 12 | 608 | 0 | 0 | 0 | `anexo:x_4_medida_por_competencia.txt:23` |

**A comparação basta para demonstrar o zero da s7 neste escopo.** Recalculei os hashes das árvores das duas cópias. `app/` e as cinco subpastas conferem com o x_4. O diff se limita à skill, ao selo e aos dois `.ref`. A busca em `app/`, fora da documentação, não encontrou leitores desses arquivos. A sonda fornece o universo e o diff demonstra a ausência de alteração na função de folha. `anexo:x_4_medida_por_competencia.txt:3-23`

**Exportadas.** O x_4 demonstra zero alteração atribuível à s7 nos caminhos de gravação e exportação. Quais empresas e competências já exportaram, e se havia erro anterior no gravado ou no TXT, ficam **[nao verificado]**. Uma medição direta nas duas versões, sobre a mesma foto, usaria `universo_da_competencia` e `recalcular_fechamento_mes` em leitura para conferir o universo e o cálculo. `empresas_exportadas_no_escopo` identificaria as exportadas, e `porta_export.medir` poderia mostrar divergências preexistentes nas duas versões. `anexo:x_4_medida_por_competencia.txt:17-25` `app/ponto/services/fechamento.py:511,654-676,1880-1903` `app/folha/porta_export.py:378-380,518-531,729-745`

**Estratificação.** A obrigação de responder vale para o LAÇO. Com zero afetados pela s7, o conjunto a estratificar por causa é vazio. `CLAUDE.md:263-269` `anexo:x_4_medida_por_competencia.txt:20-23`

### 3. Decisão

**DECIDIDO PELA LEI, `CLAUDE.md:166-171,179-184,228-233,250-253` — REDUZIR ESCOPO | contestável.** A s7 segue como está, com a regra na skill e o selo limitado à garantia textual que já oferece. Essa é a redução do x_3 e preserva a entrega literal do aval. `anexo:x_3_decisao_anterior.md:17-23` `anexo:x_5_aval.txt:1` `.claude/skills/raias-e-pouso/SKILL.md:74-76` `bin/tests/test_copias_por_obra.sh:4-7,41-61`

Neste caso, a lista ao DP é vazia. O aviso é operacional, no RELATO existente, com as cópias, a ocupação e o recibo da limpeza. O x_4 registra **521 cópias e `/` em 71%**. O RELATO já registra o ato de 22/12 com **48,7 GiB liberados e `/` de 81% para 65%**. O PRONTO integral segue pendente de comprovação do limite por obra viva. Opus final com `APROVA-DIFF`, suite integral e primeiro efeito da regra na origem ficam **[nao verificado]**. `CLAUDE.md:166-176,270-272,354-355` `.claude/skills/raias-e-pouso/SKILL.md:67-72` `anexo:x_4_medida_por_competencia.txt:27` `anexo:x_5_aval.txt:1` `app/docs/RELATO.md:1891,9252` `anexo:x_1_laudo_s7.md:39`

### 4. Teto do contrato

**O contrato fornecido não fixa apetite em fatias ou voltas.** Nesse sentido, teto gasto fica **[nao verificado]**. O limite escrito de **duas cópias por obra viva** é um critério do PRONTO. O total de 521 cópias não informa a distribuição por obra, então o cumprimento atual desse limite também fica **[nao verificado]**. `CLAUDE.md:277-289` `anexo:x_5_aval.txt:1` `app/docs/BACKLOG.md:3022` `anexo:x_4_medida_por_competencia.txt:27`

## 24/12 05:26 -- HISTORICO (mais de 24 h) · sessao 0d41c559378c · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: comprovar a medida do LAÇO por competência | onde: CLAUDE.md:250

### 1. Recomposição da s6

A skill inteira e o selo inteiro são idênticos byte a byte nas cópias s6 e s7. A entrada `LIMPEZA-3-ORIGEM-1212-2010` também é idêntica no `.ref` de regras. Ela está na linha 122 da s6 e na 131 da s7. Frente à main `5df75c50c`, é a única entrada acrescentada nesse `.ref`. `app/docs/RELATO.md:3964` `.claude/skills/raias-e-pouso/SKILL.md:74-77` `bin/tests/test_copias_por_obra.sh:1-168` `bin/tests/claude_md_regras.ref:131`

Recalculei em memória o inventário pelo algoritmo do selo. A main tem 934 hashes e a s7 tem 937, ambos idênticos ao inventário recalculado. Cada hash novo aparece uma vez. A linha 74 da skill gera o hash da linha 688 do `.ref`, a 75 gera o da 826 e a 76 gera o da 337. A linha vazia 77 fica fora do inventário. `bin/tests/test_claude_md_regras_preservadas.sh:93-97,122-129` `.claude/skills/raias-e-pouso/SKILL.md:74-77` `bin/tests/claude_md_linhas.ref:337,688,826`

### 2. Compatibilidade com a main

A skill `raias-e-pouso` da main difere da s6 só pela ausência da seção nova. A skill `codex-e-agentes`, o wrapper e o disjuntor são idênticos nas duas cópias. O `CLAUDE.md` ganhou texto sobre caso de origem, LAÇO e entrada de obra. Nos trechos comparados, nenhuma dessas mudanças contradiz ou duplica a regra de cópias. O histórico de commits desde o ancestral da s6 está [nao verificado]. `.claude/skills/raias-e-pouso/SKILL.md:67-79` `.claude/skills/codex-e-agentes/SKILL.md:43-47` `bin/codex_pergunta.sh:1193-1214` `bin/disjuntor.py:4196-4223` `CLAUDE.md:46-49,219-235,250-289`

| Frase da seção nova | Correspondência na lei e no código vigentes |
|---|---|
| `LEASE_PERDIDA` impede remover a cópia. `raias-e-pouso/SKILL.md:76` | O wrapper prevê perda antes do `GO`, no inventário final e no fechamento. No fechamento, o motivo final pode virar `LEASE_PERDIDA` depois do inventário. `bin/codex_pergunta.sh:579-584,1151-1152,1203-1207` |
| Recusa do inventário final com `rc 3` segue a `.recusa`. `raias-e-pouso/SKILL.md:76` | Com a lease confirmada e inventário recusado, a `.recusa` traz o comando específico com `flock -n` e `--force`. Esse é o descarte excepcional previsto no CODEX item 1. A limpeza ordinária usa `worktree remove` sem `--force`. `.claude/skills/codex-e-agentes/SKILL.md:44-47` `bin/codex_pergunta.sh:1205-1214` `.claude/skills/raias-e-pouso/SKILL.md:75` |
| Recusa antes do início com `rc 2` segue a regra ordinária. `raias-e-pouso/SKILL.md:75-76` | Cópia suja, chamada já admitida na mesma cópia e falha de revalidação podem dar `rc 2`. O código de saída por si só não torna a cópia elegível à remoção. `bin/codex_pergunta.sh:761,796-801,1108-1118` |

### 3. B1 — bloqueia a certificação do LAÇO

**Estado que falha:** x_5 informa zero colaboradores, zero dias de folha e zero minutos em agregado. Também informa 403 cópias, disco a 67% e 159,85 GiB liberados em cinco atos. O dado fornecido não mostra a medição pela função real por competência, o universo e a estratificação usados, nem a situação das exportadas. A fonte primária citada como `x_4_medida.txt` está [nao verificado]. `x_5_medida_do_laco.md:5-19`

A lei pede que toda decisão do LAÇO responda **antes da escolha**, pela função real, com colaboradores e minutos por competência. O item (2) inclui dias e estratificação. A saída reduzida exige menos de 10 colaboradores e ausência de dinheiro errado já exportado. A cópia do RELATO registra a decisão como fechada, mas o registro traz os totais e o inventário de disco, sem demonstrar a medição exigida. Mantive B1 pelo PRINCÍPIO 7b. `CLAUDE.md:166-171,228-229,250-268` `app/docs/CORTES.md:809,816` `app/docs/RELATO.md:1259,3978-3979`

### 4. Leitores e corredores de host

O selo novo e o de instrumento leem a skill diretamente. Conferi em memória o juiz textual novo e o juiz do instrumento. Ambos aceitaram a s7, e o segundo continuou rejeitando a remoção da própria seção. O selo de preservação lê os dois `.ref` e o texto composto. Nenhum nome congelado falta, e os 25 nomes informativos fora do `.ref` já estavam fora na main. Os outros leitores inspecionados procuram âncoras específicas de agentes, segredo, comando da suite ou teto de construtores. A seção nova fica fora desses trechos. `bin/tests/test_copias_por_obra.sh:12-62` `bin/tests/test_instrumento_so_com_efeito.sh:11-37` `bin/tests/test_claude_md_regras_preservadas.sh:44-68,93-150` `bin/tests/test_agente_no_modelo.sh:357-367,433-440` `bin/tests/test_segredo_fora_do_argv.sh:34-40` `bin/tests/test_suite_sh.sh:20-35` `bin/tests/test_teto_construtores_fonte_unica.sh:14-19,47-51`

O wrapper e o disjuntor tratam os caminhos pelo inventário e pelo juiz da pétrea. Os hooks inspecionados delegam às portas existentes. O selo entra automaticamente em `bin/regua.sh` e na bateria da candidata por `test_*.sh`. A volta seleciona a bateria porque o diff toca `bin/` e `.claude/`. Nenhuma lista de inscrição precisa mudar. `bin/codex_pergunta.sh:342-358,1193-1201` `bin/disjuntor.py:4196-4223` `bin/hooks.sh:72-92` `.claude/settings.json:62-68` `bin/regua.sh:138-145` `bin/suite_impacto_host.sh:20-55,450-456` `bin/suite_impacto.py:199-216,296-305`

### 5. Aval e destino

O diff confere com a **regra na origem** do aval. Preserva a limpeza no mesmo ato da criação, as duas cópias mais novas, a limpeza no pouso, a ref prévia, a remoção ordinária sem `--force` e as seis proibições. A segunda linha explicita as guardas vigentes de lease e recusa. A comparação integral com a main encontrou só a seção, as duas referências e o selo novo. `bin/retencao_disco.py` é idêntico nas duas árvores. `x_2_aval.txt:1` `.claude/skills/raias-e-pouso/SKILL.md:74-77` `.claude/skills/codex-e-agentes/SKILL.md:43-47` `bin/tests/test_copias_por_obra.sh:4-7,22-29` `bin/retencao_disco.py:6-17`

**Fila 0.** A divergência de atribuição do laudo s6 está sanada no BACKLOG, que nomeia o Codex construtor. O toque em `.claude/` exige mão única e opus final com `APROVA-DIFF`. A execução da bateria de host, dos 20 MORDE e da suite inteira, o `APROVA-DIFF`, o PROXIMO vivo, o primeiro efeito da regra na origem e o teto efetivo por obra estão [nao verificado]. O x_7 registra saídas alegadas. `app/docs/BACKLOG.md:3022` `CLAUDE.md:344-358` `.claude/skills/raias-e-pouso/SKILL.md:67-72` `x_7_selos.txt:1-26`

## 24/12 05:20 -- HISTORICO (mais de 24 h) · sessao 0109701f5231 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: verde | proximo: recibo da conferência e depois o mesmo construtor | onde: CLAUDE.md:239 [nao verificado]

1. **Sim.** A trilha registra `2026-12-23 21:26:35 REARMA B3 V3-BATERIA-DE-CASOS-PELA-REGRA por ronald`, com motivo `aval V3-LIBERA-B3-2312-2108`, cujo texto diz `opcao (a), pousa junto da trava do Enter` (anexo:x_2_estado.md:27948, anexo:x_3_avais_citados.md:2). A saída de terminal `rearmado` é relatada por Ronald (anexo:x_1_aval.txt:1). A saída efetiva fica [nao verificado].

2. **Sim.** Depois de gravar o estado, o rearme procura no início da linha limpa do bloco do topo o padrão `r'PAREI:\s*!\s*' + re.escape(obra) + r'\s+B3\b'`. Exige o ID literal e `B3` imediatamente após um ou mais espaços em branco, com maiúsculas e fronteira de palavra. Aceita sufixo, inclusive `| espera <quem>`. Ao casar, grava `RESPONDIDA por REARMA B3` (bin/disjuntor.py:2233, :2240, :2244, :2300, bin/hook_stop_fila1.py:582, CLAUDE.md:191).

3. **Sim, conforme o registro.** O rearme contou `0 PAREI marcado RESPONDIDA no topo`. Às 21:36, a linha consta como `RESPONDIDA por Ronald` e diz `conferido em logs/sessao/disjuntor.log`. O diário atribui o zero a `"libera B3" em vez de "B3"` (anexo:x_2_estado.md:27948, :23, :1920).

4. **Sem divergência bloqueante.** A leitura de fila é pôr `B3` logo após o ID no pedido do topo, como já aceita o rearme. O corte preserva `A liberacao segue so pela mao dele`, e a skill diz que o rearme `marca o PAREI dela RESPONDIDA no mesmo ato`. Pelo escopo literal, `Daqui para frente escreve esse pedido` é instrução de conduta. O texto não pede mudança de código, hook, portão, skill ou CLAUDE.md (app/docs/CORTES.md:764, .claude/skills/paradas-e-avais/SKILL.md:27, app/docs/LEIS.md:62, CLAUDE.md:206, anexo:x_3_avais_citados.md:7).

## 24/12 02:28 -- HISTORICO (mais de 24 h) · sessao 215a54cb6c09 · GESTAO-DE-CAMPO · leitura · origem=Code

RESUMO: achado | classe igual: sim | decisao: encerrar | proximo: registrar o encerramento no RELATO e no BACKLOG com aviso simples | onde: app/colaboradores/services/estrutura.py:292

**1. Mesma classe? Sim.** O x_1 diz que a atribuição “grava o vínculo de B ativo, registra `A → sem supervisor`” (`x_1_laudo_volta_2.md:3`). O x_2, bloqueio 3, diz “Desfazer reativa vínculo de desligado em silêncio” (`x_2_laudo_volta_1.md:5`). Nos dois, o desligamento separa o vínculo ativo do dono que a tela reconhece, com efeito no Desfazer. No x_2, A já estava desligado. No x_1, o desligamento fica visível durante o ato. `app/colaboradores/services/estrutura.py:150–155,246–254`

**2. Conferência de x_5.** A sequência confere por leitura, com uma correção de linha. A trava explícita é só a dos postos, em ordem de PK, e a checagem de B em `219` é uma leitura simples. `289` grava e `291` cria. A releitura do dono é em **`292`**. A retirada da trava do colaborador foi pedida em E-2 para cortar o ciclo com feriado. `app/colaboradores/services/estrutura.py:205–223,288–308`, `x_3_contrato.md:74`, `app/colaboradores/services/feriado_do_posto.py:364–372`

- Se o desligamento de B já estiver visível na releitura, a porta deixa o vínculo de B com `ativo=True`, registra `A → sem supervisor` e responde “Posto atribuído.” Se ficar visível só depois do ato, registra `A → B`. O quadro relido mostra o posto solto nos dois casos. O Desfazer pode restaurar A no primeiro, se A continuar elegível e o evento for o último, e recusa no segundo. A restauração também tem uma janela entre validar A e gravar. `app/colaboradores/services/estrutura.py:150–155,246–254,272–308`, `app/colaboradores/services/desligamento.py:230–232`, `app/core/views_supervisao_campo.py:49–54,175–187`
- **Leitores.** Página, gaveta, busca de posto e a própria porta leem o dono. O ranking agrega furos já gravados, sem emitir cobrança. O Desfazer lê a trilha e grava vínculo e novo evento. A Auditoria do sistema lista os eventos. `app/core/views_supervisao_campo.py:23–37,90–95,137–153`, `app/escala/services/furos_diarios.py:122–166`, `app/colaboradores/services/estrutura.py:189–200,215–236,246–254`, `app/core/views.py:704–740`
- **Leitura indireta.** `supervisor_posto` lê o `ativo` bruto para definir acesso a postos e colaboradores. Esse escopo pode autorizar a emissão de PDF de rescisão e a revisão de batida, que gravam registros próprios. Nos caminhos lidos, o vínculo decide **quem pode acessar o ato**. Nenhum leitor identificado usa o vínculo ou a trilha para calcular, cobrar ou pagar valores. `app/colaboradores/mixins.py:221–226,258–260`, `app/folha/views_rescisao.py:87–102`, `app/relatorios/pdf_base.py:92–95`, `app/ponto/services/par_relampago_na_lista.py:413–435,509–539`

**3. PRINCÍPIO, item a item.** `CLAUDE.md:166–174`

- **Dinheiro errado.** Nenhuma escrita de valores no ato. A revisão indireta de batida tem autorização e guardas próprias. `app/colaboradores/services/estrutura.py:232–236,288–308`, `app/ponto/services/par_relampago_na_lista.py:327–346,519–539`
- **Competência exportada.** A atribuição grava vínculo e auditoria. A revisão indireta consulta o impedimento da competência antes de agir. `app/colaboradores/services/estrutura.py:288–308`, `app/ponto/services/par_relampago_na_lista.py:327–346,360–366`
- **Dado corrompido ou misturado em silêncio.** O vínculo ativo de um desligado também existe no desligamento posterior normal. A perda silenciosa aqui está na trilha, que omite B do ato que o vinculou. `app/colaboradores/services/desligamento.py:230–232`, `app/colaboradores/services/estrutura.py:278–308`
- **Sem volta.** A porta conserva as linhas. A recusa do Desfazer é real no segundo intercalamento, mas o administrador pode atribuir A de novo se ele estiver ativo. `app/colaboradores/services/estrutura.py:218–223,246–254,272–291`
- **Regressão da volta.** A retirada da trava abriu essa janela na atribuição. O laudo anterior descrevia a atribuição serializada com o desligamento e já apontava janelas em tirar e desfazer. `x_2_laudo_volta_1.md:10`, `x_3_contrato.md:74`, `app/colaboradores/services/estrutura.py:205–223`
- **Bug provado no caminho.** [nao verificado] Falta reproduzir o intercalamento pelas portas ou observá-lo em dado real. A sonda de 23/12 informa zero vínculos e zero usuários `supervisor_posto`. Ela não mede o efeito da corrida em colaboradores, dias ou minutos por competência. `x_5_conferencia_da_sessao.md:6–7`, `CLAUDE.md:169–170,263–269`
- **Entrega do aval. Decide o bloqueio.** O item (5) exige a trilha de antes e depois. A atribuição bem-sucedida pode gravar B e perder sua identidade no evento. Se o posto já estava solto, o próprio evento de atribuição pode dizer `sem supervisor → sem supervisor`. Isso deixa incompleta a trilha obrigatória do ato. `x_4_aval.txt:7`, `app/colaboradores/services/estrutura.py:272–308`
- **Dúvida.** A ocorrência em produção segue [nao verificado]. O item do aval decide pela leitura do que a porta grava. A dúvida também impede tratar o achado como saldo elegível. `CLAUDE.md:167–174`

**4. Decisão do LAÇO.** Encerrar a fatia pelo item (3), com aviso simples do impedimento e registro no RELATO e no BACKLOG. O aval trata a entrega como produto novo e dá duas voltas, ambas usadas. Reduzir a uma tela de consulta retiraria atribuição avulsa e em lote, retirada, transferência e Desfazer. O restante deixaria de cumprir os itens (4) e (5). `x_4_aval.txt:1–2,6–7`, `x_5_conferencia_da_sessao.md:8`, `CLAUDE.md:270–283`

**5. MENOS-E-MAIS.** A decisão permanece. O aviso simples cabe como saída do encerramento. A exigência de trilha continua sendo parte do aval. `CLAUDE.md:168,179–183,270–272`, `x_4_aval.txt:7`

## 24/12 02:24 -- HISTORICO (mais de 24 h) · sessao e8ce304ad99c · GESTAO-DE-CAMPO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: conferir e sanar a corrida nas pistas, suíte da junção, pouso e cinco cliques de Ronald | onde: app/colaboradores/services/estrutura.py:219

**Bloqueio — desligamento no meio do ato.** Se B passa na leitura de `ativo` e o desligamento fica visível antes da releitura final, a atribuição grava o vínculo de B ativo, registra `A → sem supervisor` e responde “Posto atribuído”. O quadro atualizado mostra o posto solto. Se B é desligado um segundo depois do ato, a trilha registra `A → B` e o quadro também acaba mostrando posto solto. O mesmo **Desfazer** pode restaurar A no primeiro caso e recusa no segundo, pois compara o dono visível com o `depois` da trilha. A janela também existe ao restaurar A, entre a guarda de desligamento e a escrita. Reprodução em duas conexões [nao verificado]. `app/colaboradores/services/estrutura.py:215–236,246–254,272–294`, `app/colaboradores/services/desligamento.py:230`, `app/core/views_supervisao_campo.py:175–187`, `CLAUDE.md:166–171`.

- **Tela.** O defeito de montagem foi curado nas duas cascas. O smoke percorre busca, pôr, lote, tirar e desfazer com HTML real das rotas, gravado antes pelo cliente Django. No Chromium a sonda intercepta `fetch` e confere URL, método e corpo. A transferência usa o mesmo POST avulso e fica fora desse smoke. A abertura encontrada é por link normal, os fragmentos trocam só partes do DOM e o PWA recarrega no retorno pelo cache de navegação. HTTP real no navegador [nao verificado]. `app/templates/base.html:402–416`, `app/templates/base_app.html:142–154`, `app/templates/core/config/hub.html:15`, `app/templates/core/config/supervisao_campo.html:67–72,153–194`, `app/static/pwa.js:430–431`, `app/core/tests/test_smoke_supervisao_campo.py:20–31,79–90,138–185`.
- **Trava e desfazer.** O ciclo com feriado foi cortado. Nas portas lidas, a supervisão segura postos em ordem de PK com `NO KEY UPDATE`, compatível com a trava de FK usada pelos outros caminhos. Fora da corrida acima, desfazer restaura o dono visível anterior. Se um destino já está desligado na validação, recusa tudo e deixa vínculo e trilha intactos, conforme E-3. O lote da tela começa só com postos soltos, portanto esse caso de destino anterior desligado é exercitado pela porta no teste. A linha antiga do desligado permanece inativa. O leitor bruto de escopo é preexistente. Os bloqueios 4 e 6 saem pelo PRINCÍPIO, dada a medição informada de 24/12 e a permissão expressa no aval. `app/colaboradores/services/estrutura.py:141–155,205–222,246–291`, `app/colaboradores/services/feriado_do_posto.py:321–326,364–372`, `app/colaboradores/views.py:1563–1578`, `app/ponto/registro_batida.py:228–236`, `app/colaboradores/tests/test_porta_posto_supervisor.py:166–189`, `app/colaboradores/mixins.py:221–226`, `app/core/views_config.py:12–13,31–36`, `x_4_aval.txt:4`.
- **Ranking, lote e consultas.** O ranking também muda para posto inativo, que vai a “sem supervisor”, e para dois vínculos ativos, em que só o maior PK elegível recebe os totais. A sonda de 23/12 mediu zero vínculos. Só encontrei chamada desse eixo no teste. O lote confere praça sob trava e continua recusando posto inativo, inexistente ou com dono. Praça inválida ou divergente fala primeiro. O avulso da gaveta dispensa praça. Afastados aparecem sem marcar “Mostrar também” e a contagem de ativos continua própria. Página, gaveta, busca, ranking e lote consultam em conjunto, com trilha por posto. `app/escala/services/furos_diarios.py:139–156`, `app/colaboradores/services/estrutura.py:150–155,205–223,264–308`, `app/core/views_supervisao_campo.py:23–31,108–127,137–178`, `app/core/busca.py:128`, `app/colaboradores/tests/test_porta_posto_supervisor.py:247–280`, `x_4_aval.txt:3`.
- **Provas e fila.** N1 morde na busca, N2 na contagem de travas e no deadlock, N3–N6 em recusa, totais ou HTML, N7 na trava e na espera, N8 na recusa. O RED agregado também tem erros de assinatura do lote. **Fila nas pistas:** cobertura direta de ID inexistente no lote e dos casos adicionais do ranking. Patches integrais dos mutantes e verde da junção [nao verificado]. Pelo delta fornecido, não achei alteração fora do escopo nem leitor órfão de `vinculo_ativo`. `x_3_provas.txt:3–13,19–72,88–105`, `app/colaboradores/tests/test_porta_posto_supervisor.py:100–116,259–281`, `app/colaboradores/services/estrutura.py:240–254,270–308`.

## 24/12 02:04 -- HISTORICO (mais de 24 h) · sessao ac397c60cf15 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergência no despacho da tabela da DIA | onde: CLAUDE.md:299

1. **Alcance do item (2).** Para as duas entregas, até 26/12 às 18:58, o texto afasta o trecho “nao abre agente opus novo” do LEITURA (2), os itens (1) e (5) e a proibição de substituir o verificador de volta do CODEX-SO-CONSTROI-V2, e o `CODEX_PAPEL=verificador` da cura-e-selos 5(a). Ainda vale o “O resto segue”. O CODEX item 2 mantém “CODEX (primeiro, sempre)” e limita a exceção de leitura ao Sonnet. No estado medido, “nenhum rc LIMITE vivo”. `anexo:x_1_aval.txt:3–4` · `anexo:x_2_avais_citados.txt:41–46,60` · `.claude/skills/cura-e-selos/SKILL.md:38–41` · `CLAUDE.md:325–338` · `anexo:x_3_estado.md:5`

2. **Tabela da DIA.** A RAIAS 3 diz “Leitura, censo, sonda e espera em subagente sao recusadas” e remete ao CODEX item 2. Para a verificação da volta da GESTAO, cabe `subagent_type: verificador`, `PAPEL: verificar`, obra no pedido e modelo da sessão ou herdado. Para a tabela, o aval pede “a leitura da tabela”. O rótulo pode passar pela guarda, que extrai o papel do pedido, mas a conduta exige trabalho de verificação de fato. A dispensa do LEITURA (2) deixa essa divergência viva. `CLAUDE.md:293–300,335–337` · `bin/disjuntor.py:4167–4195` · `anexo:x_1_aval.txt:3–4` · `app/docs/LEIS.md:62`

3. **B3.** Convive. A sessão confere os achados e registra classe, motivo, destino e linha no RELATO. **Fila de redação:** “contador do B3” se lê como o contador de *voltas Codex procedentes*. Ele exige recibo da chamada, com papel de verificador e SHA da resposta. A triagem do Opus no RELATO fica fora dessa contagem. O B3 também conta reprovações de leitura final em separado. `anexo:x_1_aval.txt:4` · `.claude/skills/cura-e-selos/SKILL.md:42–50` · `bin/disjuntor.py:1701–1708,1952–1966`

4. **Troca de conta e V1.** Sim. O LEITURA (4) diz “Uma linha no topo do RELATO me pede a troca da conta”. O V2 retira o item inteiro, distribui a espera e a retomada nos itens (1), (3) e (5) e diz “Substitui o CODEX-NO-FIM-OPUS-VERIFICA-2412-0148 inteiro”. Nenhum item do V1 segue vigente por si. O inventário literal do V1 está [nao verificado]. `anexo:x_2_avais_citados.txt:62` · `anexo:x_1_aval.txt:1,3–7`

5. **OMITI.** Os dois motivos conferem. O QUEIMA consta como “encerrado 23/12 23:33” no anexo, e o 0750 como “substituido inteiro”. A ESCALADA suspende a regra das três voltas e preserva um agente para o mapa da causa A “so se a causa A for abrir”. Isso deixa intacta a divergência da tabela, que esperava medição na sombra. A abertura da causa A está [nao verificado]. `anexo:x_1_aval.txt:12` · `anexo:x_2_avais_citados.txt:3,22,73–76` · `anexo:x_3_estado.md:4` · `app/docs/CORTES.md:1231`

6. **Alterações.** Nenhum item pede mudança de código, hook, portão, skill ou `CLAUDE.md`. O texto é “Conduta, sem obra e sem mudar codigo, hook, portao ou dial”. **Fila de redação:** a conferência pelo Opus cabe como parecer textual. Onde o AVAL-CONFERIDO for exigível, vale “prova da chamada real do Codex pelo wrapper e recibo valido” ou “dispensa literal do Ronald”. `anexo:x_1_aval.txt:1,8–10` · `CLAUDE.md:239–242`

_6984 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
