# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 00:43** · publicado em **23/12/2026 00:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 00:43 · sessao 48fb16290e11 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver as divergencias ao chat | onde: app/docs/CORTES.md:1329

As referências aos anexos usam a numeração das linhas dentro de cada texto transcrito. A autenticidade dos arquivos originais em `logs/` está [nao verificado].

## 1. Conferência do texto emendado

- **TXT-ECONOMIA-PRODUTO-V2**, itens (i) a (iv). Conferem os quatro trechos literais: “largar so com carga de 1 min < 5”, “durante a bateria a sessao nao lanca nada na VM, nem Codex”, “repetir UMA vez com a VM vazia” e “caiu de novo com a VM vazia [...] PAREI !”. O registro corresponde ao anexo (`app/docs/PROMPTS.md:4193`, x_2, TXT, linhas 11–14).
- **UMA-BATERIA**, itens (5) e (6). Conferem “Bateria larga com carga de 1 min abaixo de 8” e a proibição de o construtor Codex rodar os quatro selos lentos ou a bateria (`app/docs/PROMPTS.md:4163`, x_2, UMA-BATERIA, linhas 6–7).
- **PARALELO-ABRE-NO-COMBOIO**, item (3). **Fila de redação.** “na bateria de host nada larga na VM” é literal no resumo do PROMPTS. O aval transcrito diz “DURANTE UMA BATERIA DE HOST vale a REGRA DO TETO inteira: nada novo larga na VM, nem Codex” (`app/docs/PROMPTS.md:4199`, x_2, PARALELO, linha 4).
- **FATIA-B-CONSTROI-JA**. O Proibido confere literalmente. O item (1) também contém “com bateria de host rodando ou na fila, nao larga” (`app/docs/CORTES.md:1329,1334`).
- **CANARIO**, itens (1), (2) e (3). Conferem no anexo: “LEITURA primeiro, no Codex”, “duas baterias de host ao mesmo tempo [...] 3 rodadas” e “RESULTADO no RELATO, em tabela”. A supressão de (2) e (3) deixa a leitura de (1) exigível. Registro independente do CANARIO na cópia [nao verificado].

## 2. Restrições que sobram

**Vermelho.** O próprio item (3) do PARALELO contém outra determinação: “O passo de Codex do PRODUTO fica escrito e pronto durante a bateria e larga no mesmo turno em que ela gravar o rc”. O x_1 emenda a frase geral, mas preserva essa determinação expressa sobre a largada do PRODUTO (x_2, PARALELO, linha 4, `app/docs/PROMPTS.md:4199`, x_1, linha 3).

**Vermelho.** O FATIA-B mantém no item (1) a vedação “com bateria de host rodando ou na fila, nao larga”. O x_1 nomeia expressamente o Proibido. O BACKLOG registra que o contrato da fatia b já foi escrito, o que limita o efeito imediato desse conflito (`app/docs/CORTES.md:1329,1334`, `app/docs/BACKLOG.md:3017`, x_1, linha 3).

Quanto aos três cortes omitidos:

- ESMERIL-VOLTA-SOZINHA-V2: “cumprido 18:09: bateria de host da a11 verde (143 selos), trava solta”. A redação do item (1) é mais ampla, “A VM fica so da ESMERIL enquanto a bateria de selos de host dela roda”. O registro dá o corte como cumprido (`app/docs/CORTES.md:909`).
- TEMPO-NAO-PARA-O-CB1-V2: “vale ate o pouso do cb1”. O pouso consta registrado às 03:26 (`app/docs/CORTES.md:1044`, `app/docs/RELATO.md:1605`).
- REGRA-DO-TETO-CB1B: “Ate a bateria terminar: nao abrir nada novo na VM”. Seu alcance é a host_cb1b (`app/docs/CORTES.md:998`).

Nas três skills solicitadas, a restrição permanente relevante é a preservação do rito e dos portões. Não encontrei outra vedação geral à coexistência de Codex e bateria (`.claude/skills/codex-e-agentes/SKILL.md:47`, `.claude/skills/suite-e-pistas/SKILL.md:20–24`, `.claude/skills/raias-e-pouso/SKILL.md:42–49`).

## 3. Pouso do PRODUTO [nao verificado]

**Continua valendo.** “Pouso: um por vez; o do PRODUTO nao larga com bateria no ar”. O x_1 limita a emenda à concorrência da primeira rodada da bateria (x_2, PARALELO, linha 4, x_1, linhas 1 e 3). [nao verificado]

## 4. Repetição da bateria vermelha

- **VOLTA DO MEIO — vermelho para o caso integrado.** O CLAUDE.md determina “vermelho volta ao construtor sem gastar verificador”. O código encerra a volta com `VOLTA_VERMELHA` e rc 1 quando o selo reprova. A segunda bateria verde, isoladamente, não completa o recorte que deixou de rodar (`CLAUDE.md:150–154`, `bin/suite_impacto.py:302–306`, `bin/suite.sh:277`, `bin/volta_intermediaria.sh:88–91`).
- **CINCO, item 5 — compatível.** A vedação incide sobre repetição de teste vermelho na pista do aceite: “vermelho de teste real sai rc 1, sem repetir”. O item (2) do x_1 trata da bateria de host (`.claude/skills/suite-e-pistas/SKILL.md:18,46`).
- **LACO-SUITE — compatível para bateria avulsa.** O gatilho exige “os mesmos testes falharem na suite inteira em duas voltas seguidas da mesma obra” (`CLAUDE.md:217–221`). [nao verificado]
- **Teto (iii) e (iv) — emenda expressa.** A regra anterior repetia por teto. O x_1 amplia deliberadamente a repetição ao vermelho comum compartilhado. O segundo resultado vermelho continua impedindo o pouso (x_2, TXT, linhas 13–14, x_1, linhas 4 e 10). [nao verificado]
- **B3 — compatível.** “A VOLTA e a chamada (obra+hash+pid+fim)”. A contagem utiliza verificadores Codex triados como procedentes e reprovações finais. As duas tentativas da bateria não incrementam mecanicamente esse contador (`bin/disjuntor.py:1679–1681,1701–1708,1809–1820`).

## 5. Comboio e APROVA-DIFF

A montagem antes da suite inteira cabe no rito: “UMA copia main + as duas, UMA suite”. Continuam aplicáveis o limite de 30 minutos, a separação por vermelho ou conflito e o pouso próprio de instrumento (`.claude/skills/raias-e-pouso/SKILL.md:42–49`, `app/docs/LEIS.md:133`).

O “um pouso” do UMA-BATERIA pertence ao comboio especificado naquele aval (x_2, UMA-BATERIA, linha 4). [nao verificado]

**Vermelho se “uma leitura final” significar um único verificador para todas as obras.** O código exige “CADA obra declarada precisa do proprio recibo do digest que pousa”. Uma etapa final conjunta pode conter os recibos de cada obra, todos relativos ao diff efetivamente pousado (`bin/disjuntor.py:2587–2592,2654–2681`, `.claude/skills/codex-e-agentes/SKILL.md:29–33`).

A exceção a16c antes da fatia b confere com a ordem expressa (`app/docs/CORTES.md:1331,1333`).

## 6. UM RUN POR BANCO

A lei diz “UM run por vez no juliani_db_test - push conta como run” (`CLAUDE.md:146–149`). [nao verificado]

Compartilhar CPU da VM com Codex, sombra ou sonda é compatível com essa lei enquanto não houver dois runs disputando esse banco. A sombra usa `sombra_db` e a sonda seleciona `saas_db` ou `sombra_db` (`bin/sombra.sh:60,73`, `bin/sonda_leitura.sh:34–39`). A suite da VM passa pela trava (`bin/suite.sh:887–895`).

A ausência de disputa de banco, container ou porta entre todos os selos está [nao verificado]. O item (1) do CANARIO continua sendo a condição para autorizar duas baterias simultâneas (x_1, linha 6).

## 7. Retorno automático da regra antiga

**Fila de precisão com efeito operacional.** A expressão “2 das 3 primeiras cairem dividindo a VM e passarem na segunda rodada” permite entender três baterias distintas, cada qual com até duas rodadas. O texto deixa indeterminados o tratamento de três quedas recuperadas em três baterias e a seleção das três primeiras caso haja largadas simultâneas. Também não explicita o tratamento de uma quarta bateria já iniciada quando a condição for conhecida (x_1, linha 8).

## 8. Lançador em `logs/`

**Compatível dentro do escopo declarado.** A sessão já utiliza “setsid + lanca.sh + rc em arquivo logs/<OBRA>/<etapa>/*.rc” (`.claude/skills/raias-e-pouso/SKILL.md:58–64`).

O CONTRATO-DE-INSTRUMENTO exige contrato para “instrumento, hook, wrapper, cron ou regra de pista novos”. A moratória veda obra nova que toque `bin/`, `.claude/` ou `CLAUDE.md`. A L-117 diz que lei nova “so nasce de corte LITERAL do Ronald” (`.claude/skills/fila-e-dossie/SKILL.md:36`, `app/docs/BACKLOG.md:3382`, `app/docs/LEIS.md:140`).

O ajuste declarado de lançador existente cabe nesses limites. Seu conteúdo efetivo está [nao verificado].

## 9. Demais divergências e referências

- **Fila.** O OMITI atribui ao REGRA-DO-TETO-CB1B vigência até o pouso do cb1. O prazo literal é até a bateria terminar (`app/docs/CORTES.md:998`).
- **Fila.** A remissão ao CODEX-SO-CONSTROI-V2 confere, inclusive a validade até 26/12 às 18:58 (`app/docs/CORTES.md:1094–1100`).
- A meta de todos os selos em até 200 s com a VM vazia confere (`app/docs/PROMPTS.md:4193`).
- O pouso_dois consta montado e condicionado a bateria verde e laudo aprovado (`app/docs/RELATO.md:1174`). Sua conclusão efetiva em produção está [nao verificado].
- O intervalo de ociosidade de 21:20 a 22:55 e os cinco bloqueios curados pelo leitor independente estão [nao verificado].

**Conclusão — vermelho.** Permanecem a restrição expressa de largada do Codex do PRODUTO, a vedação específica do dossiê da fatia b e a incompatibilidade do descarte de vermelho com a volta do meio integrada. O comboio também precisa satisfazer a exigência vigente de certificação por obra (x_2, PARALELO, linha 4, `app/docs/CORTES.md:1329`, `CLAUDE.md:154`, `bin/disjuntor.py:2655–2656`).

## 22/12 23:54 · sessao b8c1b5105cb6 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: devolver os achados ao chat pelo teto de uma volta | onde: app/ponto/services/fechamento.py:401

# Laudo — causa D e fecho D3

## 1. Gabarito pela regra

Gabarito estabelecido a partir dos cadastros e das marcações do dossiê, antes da conferência das asserções.

| Caso | Resposta pela regra |
|---|---|
| D2 | A recebe 468 minutos em D. B recebe zero. Um único par. L-020 e L-085. |
| D7 | 468 minutos em D. Nenhum dia órfão decorrente da saída física em D+1. L-085. |
| D10 | 948 minutos. 468 da fatia e 240 de cada órfão verdadeiro. O plantão coberto fica fora da apropriação O85. L-085 e L-110. |
| D14 | PK desconhecida fica fora da apropriação, com ausência de resposta declarada, conforme D5 do brief. L-002 e L-103. |
| D15 | Os 240 minutos do FT com dia publicado entram como trabalhados crus no O85. Os 90 minutos sem dia exigem declaração da ausência de resposta. L-085 e L-095. | [nao verificado]

Fontes da regra: `app/docs/LEIS.md:60,71,115,119,131,138,155`. A condição específica de exclusão de PK desconhecida consta do brief x_4.

### Conferência contra código e testes [nao verificado]

| Caso | Código e asserção | Julgamento |
|---|---|---|
| D2 | `app/ponto/services/fechamento.py:403-407` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:282-321` | Concordam. O teste cobra também 468/0 por fatia. |
| D7 | `app/ponto/services/fechamento.py:1060-1064` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:361-367` | Concordam. |
| D10 | `app/ponto/services/fechamento.py:1113-1125` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:409-428` | Concordam quanto à apropriação. A publicação do motor órfão é injetada pelo teste. |
| D14 | `app/ponto/services/fechamento.py:263-266,405,1061-1063` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:455-482` | Concordam com D5 do brief. |
| D15 | `app/ponto/services/fechamento.py:1113-1124` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:484-507` | Concordam. O período sem publicação é produzido artificialmente pelo teste. |

## 2. Achados que bloqueiam

### BLOQUEIA 1 — A borda admite a mesma jornada em dois vínculos

A seleção admite uma PK cujo dia julgado pertence à fatia vizinha. O motor recebe essa marca como contexto e volta a determinar o dia do período. Sua guarda final verifica o intervalo da fatia pelo dia que ele próprio calculou. `app/ponto/services/fechamento.py:403-407,437-442` e `app/ponto/motor_calculo_v2.py:2798,2847-2850`.

**Contraprova pela porta de produção:**

- Empresa com corte 2, admitido por `app/ponto/janelas.py:23-31`.
- A termina em 01/12, com plantão 23:50–07:50. B começa em 02/12, com jornada diurna 00:02–07:50.
- E02/12 00:02 e S02/12 07:50. Pela L-085, os 468 minutos pertencem ao plantão de A.
- O juiz histórico dispõe da célula da véspera. Pode atribuir as duas PKs a 01/12. A fatia de B, entretanto, também admite ambas, pois 01/12 é sua borda julgada. `app/ponto/turnos.py:255-317,3209-3245` e `app/ponto/services/fechamento.py:403-407`.
- Na competência de B, a carga mensal de células começa em 02/12. O motor de B fica sem o DNA de 01/12. O espelho também entrega ao motor células restritas ao período pedido. `app/ponto/services/fechamento.py:840-862,1016` e `app/ponto/services/espelho.py:1108-1110,1192`.
- Com essa carga, o julgamento interno pode publicar 02/12 e admitir novamente o mesmo par. Os dois juízos da virada sequer são acionados com apenas duas marcas. `app/ponto/motor_calculo_v2.py:976-1006,2798,2847-2850` e `app/ponto/services/fechamento.py:359-366`.

Produtores reais: cadastro de vínculo por `app/colaboradores/services/vinculo.py:317`, registro da marca por `app/ponto/registro_batida.py:223` e apuração pelas duas portas.

A contraprova é deduzida estaticamente. Execução e quantidade de minutos efetivamente duplicados [nao verificado].

O controle D6 conserva um vínculo através do corte. Portanto, ele não certifica a combinação corte de competência, troca de vínculo e perda do DNA da véspera. `app/ponto/tests/test_o85_buraco_de_vinculo.py:336-342`.

### BLOQUEIA 2 — D3 mistura duas fotografias das marcas

No calendário com veredito, a leitura histórica é alimentada pelo lote cru obtido anteriormente. Depois, a autoridade consulta novamente as marcas para calcular. O mapa fornecido faz a autoridade dispensar sua consulta histórica. `app/colaboradores/services/calendario.py:432-446,784-789` e `app/ponto/services/espelho.py:1081-1082,1231-1236`.

Existe um caminho concreto de produção:

1. O calendário carrega uma entrada.
2. O colaborador registra a saída pela API.
3. A autoridade carrega entrada e saída.
4. O mapa antecipado contém somente a entrada.
5. A saída é excluída da fatia, com aviso em log.

Produtor da saída: `app/api/views.py:659`, por `app/ponto/registro_batida.py:223`. Consumidor do mapa incompleto: `app/ponto/services/fechamento.py:263-266,403-407`.

O mesmo problema de identidade temporal existe na consulta fresca do O85. Uma saída gravada depois do mapa, de um dia órfão já descoberto, passa a ser retirada antes do pareamento. `app/ponto/services/fechamento.py:898,1060-1091`.

O D5 do brief determina a exclusão diante de resposta ausente. O P3 do fecho D3 exige equivalência para **todas** as marcas da apuração. A composição das duas cargas não garante essa condição.

Ocorrência efetiva em produção e eventual minuto perdido no gravado [nao verificado].

### BLOQUEIA 3 — Asserções preservam resposta incompatível com L-132

O dublê declara que o segundo par, 06:00–11:00, pertence à jornada nova. A asserção exige que seus 300 minutos sejam publicados no vínculo anterior, inclusive na janela conjunta. `app/ponto/tests/test_ramo2_heranca_vao.py:451-483,544-549`.

Pela L-132, pontas 22:00–02:00 e 06:00–11:00 após a troca valem 240 minutos no vínculo anterior e 300 no seguinte. `app/docs/LEIS.md:155`.

O produtor real da divergência é a herança existente em `app/ponto/motor_calculo_v2.py:2800-2828`. A herança foi devolvida à VAO pelo aval x_2. Todavia, T3 do brief dos dublês determinava interromper a certificação ao encontrar uma asserção cujo valor contrariasse a regra.

A resposta anterior permanece congelada pelo teste. A certificação desse caso pela L-110 e pela L-132 fica reprovada. `app/docs/LEIS.md:138,155`.

---

## 3. Fatia — cobertura e exclusividade

A fatia pode receber a mesma marca que outra fatia quando seu dia julgado coincide com a borda. A composição concatena períodos das fatias sem conferir exclusividade por PK ou por período publicado. O filtro posterior por `_dias_da_fatia` aplica-se às anomalias. `app/ponto/services/fechamento.py:403-407,443-457`.

O bloqueio 1 demonstra por que a guarda temporal do motor é insuficiente como prova geral de exclusividade.

**FILA 1 — Limites físicos e cobertura herdada.**

Uma marca julgada dentro da fatia continua excluída se seu instante físico estiver além do pad. O dia pode já estar em `_dias_cobertos`, de modo que O85 não o recupera. Tampouco haverá aviso de PK desconhecida quando o mapa tiver respondido. `app/ponto/services/fechamento.py:263-266,340-342,403-407,1061-1063`.

Existe cadastro de ciclo 24x48 e o pareador admite envelope de 26 horas. Uma saída física em D+2 constitui contraprova relevante para uma fatia encerrada em D. `app/escala/models.py:27,38` e `app/ponto/turnos.py:390,1437-1465`.

Também permanece o caso de vigências sobrepostas sem célula. Na ausência de `_julgados`, cada vínculo recebe a faixa inteira. Trata-se de cobertura herdada da base apresentada em x_1. `app/ponto/services/fechamento.py:289-342`.

Ocorrência e impacto desses casos em produção [nao verificado]. O brief D2 preservava expressamente o recorte físico.

## 4. Marca sem resposta

Para um conjunto estável de marcas, a ausência de reclamante é respondida pela própria autoridade. O mapa começa com todas as PKs vivas e seus dias físicos, sobre os quais são aplicadas as reivindicações dos turnos. `app/ponto/turnos.py:3119-3128,3199,3238-3245`.

Portanto, uma marca viva sem turno reclamante e uma PK ausente do mapa representam situações distintas. `app/ponto/turnos.py:3041-3068`.

Os produtores alcançáveis de ausência efetiva são as diferenças entre consultas descritas no bloqueio 2. A restauração e a retratação também modificam o universo consultado. `app/ponto/registro_batida.py:392-424` e `app/ponto/turnos.py:3019-3028`.

O aviso possui destino configurado no log do ponto. A busca textual pelo identificador `dia_da_batida_sem_resposta` encontrou apenas seus dois emissores de produção e asserções de testes. Leitor operacional específico, lista para o DP e acompanhamento humano [nao verificado]. `app/config/settings/saas.py:160-181` e `app/ponto/services/fechamento.py:265,1089`.

O calendário já possui um contrato explícito para pergunta sem resposta, publicando desconhecimento mediante `_perguntou=False`. A exclusão de PKs não aciona esse contrato. `app/colaboradores/services/calendario.py:795-803`. A identificação de outra lei específica sobre leituras desconhecidas [nao verificado].

## 5. Janela do mapa e censo dos chamadores

A busca da apuração abrange fisicamente `[ini-1, fim+1]`. O juiz histórico apresenta PKs em `[ini-2, fim+1]`, além das PKs dos turnos do recorte. Portanto, numa fotografia estável, o mapa cobre a busca física das duas portas. `app/ponto/janelas.py:12-19` e `app/ponto/turnos.py:1848-1861,3241-3245`.

**Censo confirmado por AST e texto:**

| Chamador de produção de `apurar_por_fatia` | Entrada do mapa |
|---|---|
| `app/ponto/services/fechamento.py:1020` | `_dias_das_batidas`, carregado na janela da competência. |
| `app/ponto/services/espelho.py:1233` | Mapa recebido ou carregado para `ini, fim`. |

Nenhum dos dois omite o argumento. Ambos os caminhos de produção passam apenas uma lista de marcas, utilizando essa mesma lista para a geometria. `app/ponto/services/fechamento.py:257-262,1020-1023` e `app/ponto/services/espelho.py:1233-1236`.

As chamadas de teste que omitem o argumento caem na carga interna com `ini, fim` recebidos pela função, inclusive quando somente a geometria contém marcas. `app/ponto/services/fechamento.py:257-262`.

Esses caminhos aparecem, entre outros, em:

- `app/ponto/tests/test_composicao_de_fatias_e_total.py:89,107,130,168,200,296`
- `app/ponto/tests/test_premarcacao_sem_marcos.py:73,283,318,362,408,438`
- `app/ponto/tests/test_feriado_um_juiz.py:1259`
- `app/ponto/tests/test_feriado_um_juiz_porta.py:413,824,855,884,1009,1088,1189`
- `app/ponto/tests/test_ultimo_dia_da_competencia.py:179`

As diferenças causadas por fixtures, janelas menores ou respostas injetadas pertencem aos seus respectivos contratos de teste. Equivalência de chamadores dinâmicos [nao verificado]. [nao verificado]

## 6. O85 e a publicação do dinheiro

A descoberta lê os dias julgados, subtrai a cobertura e restringe à competência. A apropriação lê o mapa do próprio resultado órfão, incluindo FT. `_min_orfaos` sai da soma do mapa diário. `app/ponto/services/fechamento.py:1060-1064,1113-1125`.

O mesmo mapa chega ao mensal e às duas lavraturas. `app/ponto/services/fechamento.py:1289-1293,1497,1560`. O DiaPago incorpora os minutos como horas trabalhadas. `app/ponto/services/dia_pago.py:300-303`.

**FILA 2 — Certificação integral das duas lavras.**

O oráculo ainda pode substituir rubricas pela sua própria publicação. D10 fiscaliza o mapa entregue às duas chamadas de `lavrar`. A igualdade dos valores finalmente publicados pelo oráculo e pelo mensal permanece [nao verificado]. `app/ponto/services/dia_pago.py:348-361` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:424-428`.

Quanto ao período positivo sem dia, o motor registra a chave antes de acrescentar o período à lista e publica o mapa ao concluir. `app/ponto/motor_calculo_v2.py:2876-2879,2911-2913,3146`. Produtor real de período órfão positivo sem chave [nao verificado]. D15 retira deliberadamente a chave de um resultado artificial. `app/ponto/tests/test_o85_buraco_de_vinculo.py:493-497`.

A consulta fresca preserva a proteção contra reutilização de instâncias anteriormente modificadas. Sua coerência temporal com o mapa continua sujeita ao bloqueio 2. `app/ponto/services/fechamento.py:1066-1091`.

## 7. Memo dos papéis

A chave incorpora teto, identidades dos vínculos, datas e identidades das células e ordem das marcas. Os objetos das células e das marcas permanecem referenciados no valor do memo. Os vínculos permanecem na lista `escalas` durante a execução. Assim, a reutilização de `id()` por objeto destruído fica impedida nessa vida do memo. `app/ponto/services/fechamento.py:288,421-431`.

Os leitores examinados consultam os papéis e as recusas. `atas_no_ato` cria um conjunto imutável das células recusadas. `app/ponto/turnos.py:888,1585-1590` e `app/ponto/juiz_batida.py:201-208`.

Mutação posterior do mapa devolvido por consumidor de produção [nao verificado]. Não encontrei atribuição a ele na busca textual.

## 8. Custo

Uma consulta histórica fria custa estruturalmente três consultas, podendo chegar a quatro:

- Marcas históricas. `app/ponto/turnos.py:3165-3176`.
- Células históricas. `app/ponto/turnos.py:3214-3218`.
- Vínculos e eventual complemento das geradoras. `app/escala/alimentacao.py:148-162`.

No mensal, essa carga substitui a consulta que a base fazia ao montar as sobras. No percurso completo com marcas, o saldo nominal é zero consultas adicionais do juiz histórico. Percursos anteriormente encerrados antes das sobras podem pagar a carga antecipada. `app/ponto/services/fechamento.py:898,611-631,1317-1321`, comparado ao x_1.

No espelho com vínculos e marcas, a consulta nova custa três ou quatro consultas por colaborador. `app/ponto/services/espelho.py:1231-1236`.

**FILA 3 — Espelho pergunta duas vezes.**

A tela chama a autoridade em `app/ponto/services/espelho.py:1312`. Sua montagem de dias pergunta novamente pelo mapa em `app/ponto/services/espelho.py:485`. Esse é o caso expressamente deixado para relato pelo P5 do brief D3.

O teto do calendário permanece 55. `app/core/tests/test_selo_performance.py:260,439`. O resultado da rodada fornecida em x_6 é verde para esse selo. Custo total na frota [nao verificado].

## 9. Competência exportada

A guarda da competência protegida continua interceptando a escrita antes da apuração e entregando o gravado nas leituras correspondentes. `app/ponto/services/fechamento.py:813-830,877-879`.

A ressalva é que exportação e guarda têm contratos distintos na árvore. A porta de produção existente pode recalcular uma competência exportada que não esteja guardada, atualizar o mensal e lavrar DiaPago. `app/ponto/services/fechamento.py:775-795,1422-1451,1485-1497`.

Consequentemente, uma chamada autorizada dessa porta poderá persistir números decorrentes da causa D. A tela também possui percursos de cálculo vivo. `app/ponto/services/fechamento.py:2289-2297` e `app/relatorios/cartao_pela_celula.py:55-70`.

Não há escrita adicional introduzida pelo diff fornecido. Identidade dos gravados exportados e dos valores apresentados depois da cura [nao verificado]. O DIFF das competências 10, 11 e 12 continua devido.

## 10. Dublês, mutantes e contagem

Os dublês diurnos de `test_feriado_um_juiz.py:408-420` e os casos com turnos distintos de `:1081-1116` recebem mapas compatíveis com suas marcações declaradas. O teste do vínculo único ainda distingue o dia do juiz da herança publicada pelo cálculo. [nao verificado]

A exceção material é o bloqueio 3.

As mudanças de asserções apresentadas em x_1 nos testes D3b e D3c acrescentam o valor do mapa ao contrato da chamada. Exemplos em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:79,104,412` e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:792-798`.

O adaptador de mutantes preserva os argumentos aceitos pela assinatura histórica. `app/ponto/tests/feriado_um_juiz_mutantes.py:855-860`. Execução independente da bateria histórica desse arquivo [nao verificado].

### Lacunas dos treze mutantes

O conjunto fornecido em x_5 não certifica:

- Exclusividade do período quando a PK é admitida pelas duas bordas. `app/ponto/services/fechamento.py:403-407`.
- Perda do DNA da véspera numa troca simultânea de competência e vínculo. `app/ponto/services/espelho.py:1108-1110`.
- Intercalação de registro entre a carga histórica e a consulta fresca. `app/ponto/services/fechamento.py:1081-1091`.
- Igualdade do dinheiro efetivamente lavrado pelo oráculo. `app/ponto/services/dia_pago.py:348-361`.

**FILA 4 — Alerta de interjornada.** D5 cobra os períodos e quatro horas de descanso, mas não a emissão do alerta. O produtor do alerta segue registrado como obra pendente. `app/ponto/tests/test_premarcacao_sem_marcos.py:295-324` e `app/docs/BACKLOG.md:2195`.

### Catraca conferida na árvore

Executei os medidores AST existentes em memória, em modo somente leitura. [nao verificado]

| Contador | Resultado |
|---|---:|
| Sítios J | 25 |
| Sítios novos sem registro | 0 |
| Registros obsoletos | 0 |
| B1 | 44 |
| Derivações de dia | 47 |
| Ocorrências das derivações | 95 |

Os registros de ocorrências também conferem. Fontes dos medidores em `app/ponto/tests/test_contract_no_batida_date.py:387-433`, `app/core/medida_turno_do_par.py:335,447` e `app/core/tests/test_medida_turno_do_par.py:140-141,538-555`.

A queda 28→25 é compatível com as três retiradas do diff fornecido. A cópia não possui metadados Git. Conferência independente do hash e da base [nao verificado].

## 11. Fecho D3 — equivalência dos mapas

Com fatos estáveis, a janela maior contém fisicamente todas as marcas da janela menor. O juiz calcula o histórico antes de recortar a apresentação. `app/ponto/turnos.py:3199-3207,3238-3245`.

Há uma diferença de alimentação dos vínculos. `CargaDaJanela` fornece todos os vínculos daquele colaborador, enquanto a porta singular carrega os candidatos históricos e acrescenta as geradoras das células. `app/ponto/turnos.py:3333-3340,3376-3379,3228-3239`.

A autoridade de vigência resolve ambas as alimentações pela célula ou pela vigência. O cadastro possui unicidade por colaborador e data inicial. `app/escala/alimentacao.py:283-299` e `app/escala/models.py:1150-1151`. Isso sustenta a equivalência para a marca de outro vínculo do mesmo colaborador, sob a condição de fatos estáveis.

O bloqueio 2 impede estender essa prova para todas as marcas carregadas durante o ato real.

**Demais leitores:**

| Leitor | Mapa |
|---|---|
| `app/colaboradores/services/calendario.py:784` | Passa o mapa histórico. |
| `app/ponto/services/espelho.py:396` | Repassa o argumento recebido. |
| `app/ponto/services/espelho.py:1312` | Omite. |
| `app/folha/porta_export.py:77` | Omite. |
| `app/ponto/services/autorizacao_he_periodo.py:96` | Omite. |
| `app/ponto/management/commands/aplicar_09_he_intra.py:87` | Omite. |
| `app/ponto/management/commands/diff_calculador.py:150` | Omite. |
| `app/ponto/management/commands/diff_janela_he.py:59` | Omite. |

Quem omite recebe a consulta singular, conforme `app/ponto/services/espelho.py:1231-1232`.

O calendário usa o mesmo colaborador na construção da carga, na extração do mapa e na chamada da autoridade. `app/colaboradores/services/calendario.py:429,784-789`. Caminho que entrega mapa de outro colaborador [nao verificado]. O caminho que entrega `{}` enquanto surgem marcas na consulta seguinte está compreendido no bloqueio 2.

O RED novo cobre a saída existente com instante posterior a agora e cobra uma carga histórica. Ele não intercala um registro entre as duas consultas. `app/colaboradores/tests/test_calendario_le_dia_pago.py:255-326`.

## 12. Classes de reprovação

| Classe | Julgamento |
|---|---|
| Segundo juiz | Nenhum algoritmo de julgamento novo no diff. Persistem respostas divergentes entre cargas histórica e explícita. Bloqueio 1. `app/ponto/services/fechamento.py:403-432` |
| Segundo escritor | Nenhuma porta de persistência nova identificada. `app/ponto/services/fechamento.py:1422-1451,1494-1497` |
| Relógio | Corte de agora preservado na apresentação. A apuração usa histórico integral. `app/colaborado

[truncado em 20000 de 21232 caracteres]

## 22/12 23:42 · sessao b57e2275b003 · TELA-DO-COLAB-NAVEGADOR-V2 · leitura · origem=Code

RESUMO: vermelho | perguntas de lei 0 | proximo: aval de reparo do passo 10, teto de 1 volta | onde: app/templates/chamados/meu_atendimento.html:505-542

## A. Entrada de obra

Aplicando os cinco itens de `CLAUDE.md:260-282`:

| Item do smoke | Já funciona? | Impacto comprovado | Destino |
|---|---|---|---|
| Passos 1–3 | Smoke pendente. O código contempla a retirada do ícone e a volta do primeiro acesso. | Originalmente 11 pessoas com 43 toques no ícone e 2 pessoas no primeiro acesso. Impacto atual [nao verificado]. | Completar o smoke existente. `app/core/tests/test_tela_do_colab_navegador.py:35-90` |
| Passo 4 | OK nas duas modalidades segundo x_2. O roteiro individual desse passo [nao verificado]. | Um colaborador no smoke. | Smoke existente. |
| Passo 5 | Trava implementada por formulário. | Classe original de 163 perguntas, 77 pessoas, conforme x_1. | Preservar a cura. `app/templates/chamados/meu_atendimento.html:505-538` |
| Passo 6 | Reenvio após recarga permitido. | Um colaborador no smoke. | Preservar a correção voluntária. `app/chamados/views.py:1316-1324` |
| Passo 7 | Os dois diálogos antecedem o envio. | Um colaborador no smoke. | Preservar os diálogos. `app/templates/chamados/meu_atendimento.html:477-497` |
| Passo 8 | Envio funcionando, apresentação duplicada. | Um colaborador observado. Universo [nao verificado]. | Usar o componente de aviso existente. `app/templates/chamados/meu_atendimento.html:52-56` |
| Passo 9 | Inconclusivo. Existe liberação por `pageshow`. | [nao verificado]. | Repetir com pendência preparada. `app/templates/chamados/meu_atendimento.html:539-542` |
| Passo 10 | **Reprovado.** O envio nativo permite abandonar a tela quando a rede falha. | Um colaborador, em Safari e no atalho, segundo x_2. Universo [nao verificado]. | Reparar a entrega obrigatória. `app/templates/chamados/meu_atendimento.html:530-542` |
| Rodapé | Sobrepõe conteúdo por posicionamento fixo. | Todas as páginas que usam as respectivas cascas. Número de pessoas [nao verificado]. | Correção visual sujeita à entrada. `app/templates/base.html:411-415`; `app/templates/base_app.html:146-153` |
| Número cortado | Existe uma insuficiência de espaço na navbar estreita. | Usuários da navbar correspondente. Número de pessoas [nao verificado]. | Correção responsiva. `app/static/css/hasner-ponto.css:238-256,501-505` |
| Espaço branco | O aviso é inserido antes do espaçador da navbar. | Usuários elegíveis ao convite de notificações no navegador instalado. Número [nao verificado]. | Corrigir a posição do aviso. `app/static/pwa.js:332-365` |
| Envio adicional | Existe registro de gravação de `12:00`. A origem do toque [nao verificado]. | Uma pergunta. | Esclarecimento pela trilha existente, conforme seção F. `app/chamados/views.py:1316-1324` |

### Entregas originais

- **Confirmar Batidas.** Ambos os dashboards passaram a oferecer os demais atalhos, sem o link para os lotes. A porta da supervisão continua protegida por `_gate`, devolvendo 404 quando necessário. A confirmação do colaborador permanece no Meu Atendimento. `app/templates/core/dashboard_colaborador_v2.html:54-99`; `app/templates/core/dashboard_colaborador.html:34-103`; `app/chamados/views_regularizacao.py:18-34`; `app/templates/chamados/meu_atendimento.html:6-30`.
- **Primeiro acesso.** As duas rotas de bater ponto levam ao onboarding com `next`. O onboarding valida o destino e a conclusão normal exige resposta JSON positiva. `Configurar depois` ainda confere somente o status HTTP, portanto um login que termine em HTML 200 pode ser interpretado como conclusão. `app/ponto/urls.py:11-12`; `app/ponto/views.py:263-265`; `app/core/views.py:439-465`; `app/templates/core/onboarding.html:126-129,318-338`.

**O passo 10 pertence à entrega da obra.** A F1 foi deixada expressamente para decisão pelo smoke. A reprovação impede o PRONTO, conforme o princípio que bloqueia bug comprovado no caminho e entrega obrigatória pendente. `app/docs/RELATO.md:1207`; `CLAUDE.md:168-174`.

Quanto aos demais itens da entrada:

- A cura da tela pode consumir as respostas HTTP e os avisos existentes. Cadastro ou lista ao DP não recuperam uma página perdida durante envio. `app/core/respostas.py:176-192`.
- MSG-1..4 permanece registrada, sem construção. A TRIAGEM-OFFLINE-SEM-CAMERA consta como revertida. A O199 foi encerrada sem pouso. A cura proposta dispensa modificar os respectivos juízes. `app/docs/BACKLOG.md:2727-2730,2954`.
- O teto original de duas voltas foi consumido. A volta 2 foi expressamente a última. Cabe propor um corte curto para reparar o smoke, nos termos do item 5 da entrada. `app/docs/RELATO.md:1208-1209,1221`; `CLAUDE.md:277-282`.

**Proveniência histórica.** A cópia não contém `.git`, cuja exclusão está documentada em `CLAUDE.md:350`. A origem por `git log/blame` do aviso dobrado, rodapé, corte do número e espaço branco permanece [nao verificado]. Há registros anteriores da unificação dos diálogos e da pílula do usuário em `app/docs/TICKETS.md:337,864`. Nenhum dos quatro pode ser classificado documentalmente como regressão desta obra sem o diff histórico.

## B. Caminho exato do envio

### Formulários de pergunta

Todos os formulários identificados por `data-resposta-pergunta` apontam para `chamados:responder_pergunta_disputa`. `app/templates/chamados/partials/_card_atendimento.html:80,174`; `app/chamados/urls.py:18`.

| Resposta | Caminho |
|---|---|
| Hora | Relógio da casa alimenta o input `resposta`. A guarda verifica interação. Hora implausível passa por dois diálogos antes da submissão. `app/templates/chamados/partials/_card_atendimento.html:119-145`; `app/templates/chamados/meu_atendimento.html:333-346,477-497` |
| Data e hora | Input `datetime-local`, confirmação por extenso quando aplicável e nova submissão. `app/templates/chamados/partials/_card_atendimento.html:148-154`; `app/templates/chamados/meu_atendimento.html:254-271` |
| Escolha | Radio obrigatório, submit normal. Inclui também as escolhas de posto e escala por dropdown. `app/templates/chamados/partials/_card_atendimento.html:112-117,155-167` |
| Não trabalhou | Formulários irmãos da pergunta de hora, com resposta oculta e `hxConfirmSubmit`. `app/templates/chamados/partials/_card_atendimento.html:169-179` |
| Folga e atestado | Quando oferecidos como opção da pergunta, seguem os mesmos formulários de escape acima. `app/chamados/models.py:4524-4536`; `app/templates/chamados/partials/_card_atendimento.html:174-179` |

Existem duas entradas na trava atual:

1. O evento `submit` do navegador.
2. O método `form.submit()` interceptado por formulário. Esse caminho é usado após confirmações, inclusive por `hxConfirmSubmit`, que chama diretamente `submit()`. `app/templates/chamados/meu_atendimento.html:505-538`; `app/templates/core/_dialogo.html:228-243`.

Ambos terminam em **submissão nativa**. A trava escreve `Enviando`, desabilita o botão e acompanha exceções síncronas. A falha posterior da requisição HTTP fica fora desse tratamento. A liberação restante depende de `pageshow`. `app/templates/chamados/meu_atendimento.html:519-542`.

Com rede, o servidor chama o core e devolve a resposta de ação, normalmente 302 para Meu Atendimento. `app/chamados/views.py:1320-1324`; `app/core/respostas.py:184-192`.

Sem rede, a própria navegação falha. Isso explica o mecanismo do erro observado no Safari. A aparência preta específica do atalho é comprovada somente pelo relato x_2, sua implementação no iPhone [nao verificado].

### Outros formulários da tela

| Formulário | Caminho com JavaScript ativo |
|---|---|
| Declaração de hora sem pergunta viva | `form-declara-hora`, `fetch` com `FormData`, tratamento JSON. `app/templates/chamados/partials/_card_atendimento.html:231-239`; `app/templates/chamados/meu_atendimento.html:407-434` |
| Folga/atestado pelo formulário de escape | `form-escape`, `fetch`, endpoint `responder_colaborador`. `app/templates/chamados/partials/_card_atendimento.html:410-425`; `app/templates/chamados/meu_atendimento.html:435-460` |
| Anexo | Seleção de arquivo dispara `fetch` multipart. O código testa `r.ok` e recarrega. `app/templates/chamados/partials/_card_atendimento.html:67-72` |
| Campo livre “Responder...” | `form-resposta-inline`, `fetch` com `FormData`, sem tratamento adequado de falha de rede e sem confirmar o resultado HTTP antes de atualizar a conversa. `app/templates/chamados/partials/_card_atendimento.html:432-437`; `app/templates/chamados/meu_atendimento.html:221-236` |

Os três formulários de texto/declaração/escape podem voltar à submissão nativa na ausência do JavaScript. O anexo depende do `onchange`. Os formulários de regularização, férias e pedido de correção também existem na tela e têm outras portas. `app/templates/chamados/meu_atendimento.html:18-29`; `app/templates/ferias/_meu_atendimento_ferias.html:8-15`; `app/templates/chamados/partials/_card_atendimento.html:202-206`.

### Service worker

O worker está registrado pelo código PWA carregado pelas cascas. Entretanto, ele **ignora todos os métodos diferentes de GET**, inclusive POST nativo e POST por `fetch`.

- O GET posterior ao redirect pode passar pelo worker.
- Navegação GET usa rede primeiro e tenta cache quando falha.
- Sem cópia em cache, o worker devolve `Response.error()`.

`app/static/pwa.js:11-14`; `app/static/sw.js:29-50,82-85`.

O estado efetivo do worker instalado no aparelho do teste está [nao verificado]. A cura do POST pode ser feita inteiramente na tela. [nao verificado]

## C. Menor cura para o passo 10

| Situação | Consultar `navigator.onLine` | Enviar por `fetch` protegido |
|---|---|---|
| Já sem rede | Pode impedir o envio quando detecta offline. | Falha capturada, formulário preservado. |
| Rede cai depois da consulta | A submissão nativa continua sujeita à página de erro. | Captura a falha assíncrona. |
| Servidor grava e resposta se perde | Resultado desconhecido. A navegação pode falhar. | Resultado desconhecido, com possibilidade de avisar e consultar antes de reenviar. |
| Sessão vencida | Segue redirect de autenticação. | Detecta redirect/login, inclusive HTML 200. |
| CSRF 403 | Abre resposta de erro. | Trata 403 e apresenta a indicação correspondente. |
| Recusa do servidor | Preserva o redirect normal com mensagem. | Deve preservar mensagem, tipo e retorno da recusa. |
| Anexo | Só verifica conectividade inicial. | Preserva multipart com `FormData` e verifica o resultado JSON. |
| HTMX e diálogos | Mantém comportamento atual. | Precisa entrar depois das confirmações e respeitar os contratos HTTP existentes. |
| Voltar | Continua dependente de `pageshow`. | Mantém a página em falha e restaura a trava no histórico. |
| Duplo toque | Continua sujeito à trava atual por formulário. | Pode travar todos os formulários da mesma pergunta durante a requisição. |

Fundamentos no código atual: `app/templates/chamados/meu_atendimento.html:221-236,477-542`; `app/core/views.py:1220-1230`; `app/core/respostas.py:176-192`; `app/templates/chamados/partials/_card_atendimento.html:72,80,174`.

**Recomendo a segunda opção**, aproveitando o contrato HTTP de HTMX que o servidor já oferece.

A view `responder_pergunta_disputa` usa `resposta_acao` em todos os ramos de POST autenticado. Com `HX-Request: true`, essa função devolve 204 e `HX-Trigger` contendo `showToast`, mensagem e tipo. Isso permite conhecer sucesso ou recusa antes de atualizar a tela. `app/chamados/views.py:1275-1288,1310-1324`; `app/core/respostas.py:176-181`.

A implementação proposta deve:

- Passar os dois caminhos de submissão pela mesma função de envio, depois da validação e dos diálogos.
- Preservar `FormData`, CSRF, a URL do formulário e a submissão nativa quando o script estiver indisponível.
- Reconhecer 204 com `HX-Trigger` válido, tratar login, 403, timeout e falha de transporte.
- Obter a tela atualizada por GET protegido e só substituir o documento depois de receber o HTML completo.
- Se o POST foi confirmado e apenas o GET falhou, informar que a resposta foi registrada e permitir atualizar a tela.
- Se o resultado do POST é incerto, pedir conferência da resposta antes de outro envio, sem repetir automaticamente.

A origem do feedback já existe em `app/templates/core/_dialogo.html:26-88`. Os eventos HTMX desses handlers precisam ser reproduzidos pelo consumidor do `fetch` quando aplicável.

Um `fetch` convencional que segue o 302 exige cuidado adicional: o GET final pode consumir a mensagem Django. Fazer depois `location.href = response.url` significa outro GET, sujeito à perda do aviso e a nova falha de rede. `app/core/respostas.py:184-192`; `app/templates/base.html:338`; `app/templates/chamados/meu_atendimento.html:52-56`.

### Resposta repetida é segura no servidor?

**Não há garantia de idempotência da gravação.**

- A view calcula `ja_respondida` e chama o core novamente. `app/chamados/views.py:1316-1324`.
- Enquanto a pergunta estiver viva, o core admite nova resposta, atualiza o instante e o ato, podendo desfazer validação anterior. `app/chamados/services/disputa_emissao.py:1644-1691,1700-1740`.
- A auditoria de gravação é chamada novamente. A deduplicação da nota do fio tem alcance próprio. `app/chamados/services/disputa_emissao.py:1756-1785`.
- A pergunta respondida pode continuar viva segundo o juiz existente. `app/core/juizes.py:1599-1631`.

Logo, a trava da tela reduz a repetição concorrente, mas uma nova requisição depois de resultado perdido pode produzir outra gravação.

A F3 merece correção no mesmo transporte: travar por pergunta, pois hora e Não trabalhou são formulários distintos com o mesmo destino. `app/templates/chamados/partials/_card_atendimento.html:80,174`; `app/templates/chamados/meu_atendimento.html:505-525`.

A F2 também procede estruturalmente. O campo livre possui seu próprio fluxo e exige avaliação de escopo para sua cura. `app/templates/chamados/meu_atendimento.html:221-236`.

## D. Aviso dobrado

O servidor produz uma mensagem `Resposta registrada.`. Existem duas apresentações dessa mesma mensagem:

1. A casca transforma `messages` em marcadores consumidos por `_dialogo.html`, que desenha o toast.
2. Meu Atendimento percorre novamente `messages` e desenha alertas locais.

`app/chamados/views.py:1324`; `app/core/respostas.py:184-192`; `app/templates/base.html:338`; `app/templates/base_app.html:92`; `app/templates/core/_dialogo.html:47-54`; `app/templates/chamados/meu_atendimento.html:52-56`.

Outras telas acessíveis ao colaborador apresentam a mesma duplicação estrutural:

| Tela | Segunda apresentação |
|---|---|
| Abrir chamado | `app/templates/chamados/form_abertura.html:12-15` |
| Detalhe do chamado | `app/templates/chamados/detalhe.html:14-18` |
| Detalhe local | `app/templates/chamados/detalhe_local.html:16-20` |
| Justificar | `app/templates/ponto/justificativa_form.html:13-15` |
| Submeter ausência | `app/templates/ponto/submeter_ausencia.html:12-14` |
| Regularizar retorno | `app/templates/ponto/regularizar_retorno.html:12-14` |
| Solicitar benefício | `app/templates/colaboradores/solicitar_beneficio.html:11-13` |
| Trocar senha | `app/templates/core/trocar_senha.html:32-33` |

A duplicação efetivamente observada em produção nessas outras telas está [nao verificado].

**Origem única a manter:** a apresentação central das cascas com `_dialogo.html`. Convém garantir que sua mensagem continue legível se o JavaScript falhar, pois atualmente os marcadores são ocultos. `app/templates/base.html:338`; `app/templates/base_app.html:92`; `app/templates/core/_dialogo.html:47-54`.

## E. Visual

| Defeito | Causa | Menor cura |
|---|---|---|
| Rodapé por cima dos botões | `position:fixed`, `bottom:4px`, `right:8px`, sem reserva correspondente de espaço no conteúdo. `app/templates/base.html:411-415`; `app/templates/base_app.html:146-153`; `app/static/css/hasner-ponto.css:275-285` | Colocar o rodapé no fluxo normal após o conteúdo, preservando os links. |
| Número cortado no topo | A marca e o lado direito da navbar resistem ao encolhimento. A regra mobile não acomoda adequadamente a largura da pílula. `app/static/css/hasner-ponto.css:70-86,238-256,501-505` | Liberar espaço da marca em tela estreita e assegurar largura suficiente para o número e as ações da pílula. |
| Branco abaixo do aviso | `pwa.js` insere o convite no começo do `body`, antes da navbar fixa e de seu espaçador. A casca `base_app` também possui espaçador apesar de não desenhar essa navbar. `app/static/pwa.js:352-365`; `app/templates/base.html:113-120,335`; `app/templates/base_app.html:83-95` | Inserir o aviso depois do espaçador da navbar real. Renderizar espaçador somente onde exista barra correspondente. |

O número da navbar é `user.username`, normalmente criado com o CPF sem formatação. Há também a matrícula na faixa azul do dashboard, sujeita a ellipsis. Sem imagem do smoke, qual dos dois números Ronald viu cortado está [nao verificado]. `app/templates/base.html:320`; `app/colaboradores/views.py:1333-1344`; `app/templates/core/dashboard_colaborador_v2.html:16`.

Rodapé e navbar são compartilhados por diversas telas, inclusive Espelho, Escala, Holerites e Meu Atendimento. O convite depende da condição de instalação e das permissões verificadas em `app/static/pwa.js:332-343`. A contagem de pessoas atingidas permanece [nao verificado].

**Distinção importante das cascas:** Safari e atalho PWA podem usar ambos `base.html`. A seleção de `base_app.html` decorre do modo app/WebView ou parâmetro correspondente. O smoke no ícone, por si só, não comprova a segunda casca. `app/core/utils.py:67-75`; `app/core/context_processors.py:195-210`.

## F. O envio de 23:09:49

O x_3 permite estabelecer:

| Horário | Evidência |
|---|---|
| 23:04:43 | GET no endereço de resposta, 302, seguido de GET Meu Atendimento. |
| 23:05:36 | Mesmo comportamento. |
| 23:09:49 | POST, 302, auditoria de `12:00` e GET Meu Atendimento no segundo seguinte. |
| 23:13:46 | POST, 302, sem linha correspondente de auditoria fornecida. |

Os dois GETs caem no retorno antecipado da view. Nenhuma resposta é lida ou gravada por esse ramo. `app/chamados/views.py:1273-1274`.

O POST das 23:09:49 comprova chegada ao servidor e gravação auditada. O campo `resposta_tocou` é apenas um valor submetido, preenchido pelo JavaScript durante a interação. Não distingue toque novo de uma eventual repetição do corpo da requisição. `app/templates/chamados/meu_atendimento.html:340-346`; `app/chamados/views.py:1310-1320`.

**Foi toque do testador ou reenvio do navegador? [nao verificado].** O IP variável e o GET posterior não resolvem essa distinção.

### POST das 23:13:46

O código permite vários retornos 302:

- Usuário sem vínculo.
- Pergunta inexistente para o colaborador ou disputa fora da condição admitida.
- Ausência de interação exigida para relógio.
- Recusa pelo core.
- Sucesso com falha no registro da auditoria.

`app/chamados/views.py:1275-1288,1310-1324`; `app/chamados/services/disputa_emissao.py:1644-1691,1756-1764`; `app/core/auditoria.py:17-27`.

**O ramo efetivo está [nao verificado].** A ausência de auditoria fornecida sequer prova, isoladamente, que houve recusa. Seriam necessários o corpo submetido, a mensagem devolvida ou outra evidência correspondente.

## G. Contrato proposto para o construtor

1. Fatia 1/2 — concluir o passo 10 da obra original. `CLAUDE.md:168-174`.
2. Arquivos: `chamados/meu_atendimento.html:505-542`, `chamados/partials/_card_atendimento.html:80-179` sob `app/templates/`, e teste Chromium existente.
3. Transporte único por pergunta, `fetch`, `FormData`, CSRF, confirmações preservadas e resultado HTTP explícito. `app/core/respostas.py:176-181`.
4. Atualização protegida da tela após resposta válida, com aviso único e possibilidade de nova correção.
5. RED `offline_antes`: página HTTP aberta, rede cortada, confirmar envio; hoje perde a tela, depois mantém valores, aviso, botão livre e zero POST. Mata submit nativo.
6. RED `rede_cai_durante`: iniciar online e cortar durante POST; hoje navegação falha, depois tela preservada. Mata solução exclusiva por `onLine`.
7. RED 

[truncado em 20000 de 22802 caracteres]

## 22/12 23:41 · sessao 6f81c38561f2 · - · - · origem=Ronald (tmux)

**Passo 10 vermelho.** As perguntas vivas enviam por navegação POST nativa e a trava só trata erro síncrono de JavaScript ou `pageshow`. A queda de rede provoca falha de navegação fora desse tratamento. Tanto o Safari como o ícone registram o service worker, que ignora POST. `app/templates/chamados/meu_atendimento.html:505-542`, `app/static/pwa.js:11-14`, `app/static/sw.js:29-50`.

### B. Caminhos

- Hora, data/hora, escolha e dropdown de posto/escala usam o mesmo formulário `data-resposta-pergunta` com CSRF e action `responder_pergunta_disputa`. Hora oculta montada pelo relógio de 24h passa diretamente pela guarda de confirmação por extenso, enquanto input visível pede confirmação. Hora implausível pede dois diálogos. Os callbacks usam `requestSubmit()` ou `submit()`. `app/templates/chamados/partials/_card_atendimento.html:80-168`, `app/templates/chamados/meu_atendimento.html:254-271`, `:291-329`, `:477-497`.
- Cada botão de “Não trabalhou” constitui outro formulário para a mesma action, com resposta oculta. `hxConfirmSubmit` cancela o submit inicial e chama diretamente `f.submit()` após confirmação. A trava atual envolve esse método. Folga, atestado e falta pertencem à lista de opções de hora. `app/templates/chamados/partials/_card_atendimento.html:169-179`, `app/templates/core/_dialogo.html:228-243`, `app/templates/chamados/meu_atendimento.html:527-538`, `app/chamados/models.py:4524-4536`.
- Declaração de hora sem pergunta viva e dropdown de motivos, incluindo folga e atestado, usam `responder_colaborador` via `fetch` com FormData, JSON, desabilitação de botão e tratamento de erro. `app/templates/chamados/partials/_card_atendimento.html:231-239`, `:384-425`, `app/templates/chamados/meu_atendimento.html:407-460`, `app/chamados/services/declaracao_texto.py:169-187`, `app/chamados/views.py:1102-1142`.
- Anexo usa `onchange` com `fetch` multipart e CSRF, reabilita em falha e recarrega em `r.ok`. Deve validar resposta JSON, pois depende de confirmação do servidor. `app/templates/chamados/partials/_card_atendimento.html:67-72`, `app/api/views.py:3031-3069`, `:3074-3111`.
- “Responder...” usa `fetch` POST com FormData, mas não trava, não trata rejeição de rede e interpreta toda resolução da promessa como sucesso, inclusive HTTP 403. `app/templates/chamados/partials/_card_atendimento.html:432-439`, `app/templates/chamados/meu_atendimento.html:221-236`, `app/chamados/views.py:1143-1166`.
- POST nativo ou fetch não sofre interceptação do service worker. GET posterior a redirect ou recarga está sujeito às regras de rede/cache do SW, que retorna `Response.error()` sem cópia. `app/static/sw.js:29-50`, `:82-85`.

### C. Cura

O teste antecipado por `navigator.onLine` ajuda somente quando a indisponibilidade é detectada antes do envio. Não trata perda durante POST ou resposta posterior, nem impede que o navegador abandone a tela após a perda. O comportamento preciso do Safari em cada corte é [nao verificado]. [nao verificado]

Recomendo fetch nos dois pontos terminais do envio, com trava por ação/pergunta e preservação dos diálogos. A porta existente já aceita `HX-Request: true`, devolvendo **204 + HX-Trigger com mensagem e tipo** tanto no sucesso quanto na recusa, sem flash/redirect. Todos os ramos POST autenticados de `responder_pergunta_disputa` usam esse envelope. Há precedente de leitura por fetch. `app/core/respostas.py:160-192`, `app/chamados/views.py:1275-1288`, `:1310-1324`, `app/templates/ponto/ausencias.html:267-278`.

Exigir status, envelope e resposta coerentes. Em sucesso ou recusa confirmados, mostrar a mensagem e obter a atualização da tela por GET protegido, usando apenas HTML recebido integralmente. Se GET falhar após sucesso confirmado, conservar a tela com indicação para atualizar, vedando reenvio automático. Uma resposta POST perdida deixa resultado ambíguo. Recomenda-se conferir a resposta armazenada antes de oferecer nova tentativa. `app/core/respostas.py:176-192`, `app/chamados/services/disputa_emissao.py:1700-1764`.

A alternativa clássica de fetch seguindo 302 também pode funcionar, consumindo e renderizando o HTML já recebido. Executar `location.href` depois perde o flash do primeiro GET e reabre a possibilidade de erro de rede. Há precedente de substituição de documento por HTML recebido. `app/core/respostas.py:183-192`, `app/templates/base.html:338`, `app/templates/base_app.html:92`, `app/templates/core/_dialogo.html:47-54`, `app/templates/ponto/bater_ponto.html:538-539`.

Sessão vencida pode redirecionar para login HTML 200, exigindo verificação de destino e envelope. CSRF 403 pode ser JSON mediante header AJAX ou HTML. FormData preserva campos e token. `app/config/settings/base.py:59`, `:107`, `:139`, `app/core/views.py:42-48`, `:76`, `:1220-1230`. Fetch manual precisa chamar explicitamente o feedback que o HTMX normalmente desenha, pois os ouvintes são eventos HTMX. `app/templates/core/_dialogo.html:61-88`.

Manter `pageshow` e limpeza das duas flags dos diálogos, limitar trava ao envio efetivo, liberar em cancelamento/falha confirmada, manter entrada nativa se a instalação do transporte falhar. O fallback integral sem JS para hora atualmente leva hidden `resposta_tocou` vazio à recusa do servidor. `app/templates/chamados/meu_atendimento.html:519-542`, `app/templates/chamados/partials/_card_atendimento.html:85`, `:140-142`, `app/chamados/views.py:1310-1315`. O teste sem JS atual cobre escolha. `app/core/tests/test_tela_do_colab_navegador_chromium.py:208-243`.

**Repetição após gravação não é idempotente.** A pergunta respondida pode continuar viva. A view calcula `ja_respondida`, mas não rejeita valores repetidos. O core relê sob trava e, autorizada a resposta, grava novo instante e ato, potencialmente desfaz validação, registra auditoria e aciona os efeitos do escape. A fusão de nota idêntica não elimina nova resposta. `app/chamados/juizes.py:1599-1631`, `app/chamados/views.py:1316-1324`, `app/chamados/services/disputa_emissao.py:1654-1691`, `:1700-1788`, `app/chamados/services/nota.py:95-109`.

### F. Linha do tempo

O dado x_3 registra POST 302 às 23:09:49, auditoria de `12:00` e GET do atendimento às 23:09:50. Isso demonstra resposta gravada, sem identificar se a origem foi toque humano ou reenvio. O campo `resposta_tocou` é transmitido pelo formulário e pode integrar o mesmo corpo reenviado. `app/chamados/views.py:1301-1324`, `app/templates/chamados/meu_atendimento.html:340-346`.

Os GET às 23:04:43 e 23:05:36 apenas redirecionam para atendimento antes de escritas. `app/chamados/views.py:1273-1274`. A origem desses GETs é [nao verificado].

O POST de 23:13:46 sem auditoria não identifica ramo recusante. Pode corresponder a pergunta indisponível, ausência de interação, valor inválido, vínculo encerrado, absorção ou mudança de vitalidade. O log também pode falhar depois da gravação. `app/chamados/views.py:1275-1288`, `:1310-1323`, `app/chamados/services/disputa_emissao.py:1644-1649`, `:1662-1691`, `:1756-1764`, `app/core/auditoria.py:17-27`. A causa individual é [nao verificado].

### Testemunha para contrato

O Chromium atual executa navegador real, porém mede `formdata` com destino `about:blank` em iframe e evento sintético de histórico. Não mede HTTP realmente cortado nem queda após commit. `app/core/tests/test_tela_do_colab_navegador_chromium.py:22-37`, `:121-135`, `:159-165`. Acrescentar servidor HTTP local e corte efetivo após carregar a tela, corte após aceitar o POST, confirmação com `submit()` e `requestSubmit()`, irmãos concorrentes, recusa, login, CSRF, preservação dos dados e correção posterior. [nao verificado] quanto ao resultado futuro.

## 22/12 23:40 · sessao 397da5f98395 · - · - · origem=Ronald (tmux)

D. A duplicidade corresponde a uma mensagem do servidor (`app/chamados/views.py:1324`, `app/core/respostas.py:184-192`) que as cascas encaminham ao toast global e Meu Atendimento também imprime como alerta (`app/templates/base.html:338`, `app/templates/base_app.html:92`, `app/templates/core/_dialogo.html:47-54`, `app/templates/chamados/meu_atendimento.html:52-56`). Manter o componente único da casa, preservando uma apresentação alternativa quando o JavaScript falha.

E. Os três defeitos têm causas distintas.

- Rodapé fixo sobre o conteúdo em ambas as cascas. Colocá-lo no fluxo normal após o conteúdo (`app/templates/base.html:411-415`, `app/templates/base_app.html:146-153`).
- Número da navbar vem de `user.username`, cadastrado normalmente como CPF (`app/templates/base.html:320`, `app/colaboradores/views.py:1333-1344`). Marca e lado direito da navbar não encolhem, e a regra responsiva não acomoda a largura necessária (`app/static/css/hasner-ponto.css:70-86,238-256,501-505`).
- Convite de notificações inserido antes da navbar e seu espaçador (`app/static/pwa.js:352-360`, `app/templates/base.html:335`). Inserir depois do espaçador. A casca sem navbar também contém um espaçador desnecessário (`app/templates/base_app.html:89`).

A origem temporal exata dessas linhas permanece [nao verificado]. O Git não existe nesta cópia, conforme a exclusão documentada em `CLAUDE.md:350`. Há registros anteriores da unificação do diálogo e da pílula do usuário em `app/docs/TICKETS.md:337,864`.

Duas janelas de leitura ultrapassaram 120 linhas sem justificativa prévia. Nenhum arquivo foi criado, editado ou apagado.

## 22/12 23:40 · sessao 69e5f89bc008 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: suite completa pela sessao e verificacao | onde: app/chamados/tests/test_e3_degrau_dono_e_porta.py:792

### Q1 — corrigida

A asserção passou a exigir `dias_das_batidas=cal.carga.dia_das_batidas(cal.colab)`, preservando todos os argumentos anteriores. O dublê fornece `{}` para o turno fechado e `{1: dia}` para o aberto. (`app/chamados/tests/test_e3_degrau_dono_e_porta.py:795`, `app/chamados/tests/e3_lu3_apoio.py:112`)

### Q2 — varredura

Asserções que já cobram `dias_das_batidas`:

| Arquivo:linha | Valor exigido |
|---|---|
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:79` | `{}` |
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:104` | `None`, explicitamente |
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:412` | `{1: DIA}` |

O mapa entregue à apuração também é conferido em `app/colaboradores/tests/test_calendario_le_dia_pago.py:317` e `:327`.

Asserções sem cobrança do mapa:

- `app/chamados/tests/test_e3_degrau_dono_e_porta.py:792` — assinatura antiga, corrigida nesta volta.
- `app/chamados/tests/test_e3_degrau_dono_e_porta.py:893` — exige ausência da chamada.
- `app/relatorios/tests/test_ramo2_c15_pdf.py:112` — exige ausência da chamada.
- `app/colaboradores/tests/test_calendario_le_dia_pago.py:249` — exige a presença da chamada por análise estática.

A busca por nomes, apelidos, patches e atributos dos dublês encontrou somente a asserção de `:792` com a assinatura desatualizada.

### Execuções locais

- **BASE:** dois FAIL pela ausência do argumento na expectativa (`:792`).
- **Corrigido:** ambos os subcasos verdes (`:792`).
- **Mutante:** fonte de `0b0a46221` carregada em memória por `FONTES_MUTADAS`, suprimindo o repasse de `dias_das_batidas` em `app/colaboradores/services/calendario.py:789`. Dois FAIL na asserção `:792`, pelo argumento ausente.
- **Recorte complementar:** 14 testes verdes. [nao verificado]
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:412` — [nao verificado] por ausência de `django.db` durante a preparação do caso.
- Suite completa após a alteração — [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/calendario.py:789, testemunha=app/chamados/tests/test_e3_degrau_dono_e_porta.py:792, juizes novos=0, padrao=Single Source of Truth.

Diff restrito a uma linha da asserção em `app/chamados/tests/test_e3_degrau_dono_e_porta.py:795`. Certificação pendente pelo Code e pelo opus verificador.

## 22/12 23:40 · sessao 01e5b35143e0 · - · - · origem=Ronald (tmux)

**Teto esgotado.** O RELATO registra duas voltas consumidas e F1 condicionada ao smoke (`app/docs/RELATO.md:1207-1209,1221,1256`). Uma volta adicional requer corte explícito do Ronald, conforme `CLAUDE.md:277-282`. A exceção da O199 exemplifica esse procedimento (`app/docs/CORTES.md:1223-1225`). Perguntas de lei novas: **0**.

A O199 foi encerrada sem pouso, o PODE-EMITIR da comp. 11 foi registrado e a tela está no ar aguardando smoke (`app/docs/BACKLOG.md:2549,2730,2954`). MSG-1..4 continua registrada sem construção (`:2729`).

**Limitação do teste atual:** o Chromium é real, mas o documento é carregado por `file://`, o POST passa para `about:blank` e o teste observa `formdata`. O erro de rede do onboarding é simulado por um `fetch` substituto. A volta pelo histórico é simulada por evento (`app/core/tests/test_tela_do_colab_navegador_chromium.py:22-36,128-135,163-171,352-357`). O RED de rede deve usar HTTP real e cortar a conexão com o documento aberto.

**Casos propostos para o contrato:**

- `rede_cortada_antes_de_enviar` — navegador carregado, rede realmente desligada, toque confirmado. Hoje perde a tela; depois mantém valores, mostra aviso, libera botão e registra zero POST. Mata submissão nativa.
- `rede_cai_durante_post` — rede disponível inicialmente e cortada durante envio. Mata solução exclusiva por `navigator.onLine`.
- `resposta_perdida_apos_commit` — servidor grava e conexão cai antes da resposta. Exibe resultado incerto, sem repetição automática. Mata reenvio automático e falsa certeza de que nada foi registrado.
- `recusa_csrf_sessao` — 403, sessão vencida com HTML 200 e recusa legítima. Preserva mensagem/tipo do servidor, sem falso sucesso. Mata verificação exclusiva de `response.ok`.
- `duplo_toque_irmaos` — hora e escape da mesma pergunta, caminhos `requestSubmit` e `submit()`, cancelamento e Voltar real. Mata trava por formulário e ausência de cobertura programática.
- `mensagem_unica` — sucesso e recusa nas duas cascas. Mata renderização duplicada.
- Preservar os RED anteriores de correção após recarga, envio sem script, dashboard e onboarding (`app/core/tests/test_tela_do_colab_navegador_chromium.py:208-243`, `app/core/tests/test_tela_do_colab_navegador.py:35-90`).

Há resposta estruturada já disponível em `core/respostas.py:176-195`: enviar `HX-Request: true` produz 204 com `HX-Trigger` contendo mensagem e tipo. O fetch convencional que segue o 302 pode consumir o aviso Django e perdê-lo em uma segunda navegação. A cura deve preservar o feedback e evitar novo POST.

Fatia 1/2 proposta para o passo 10, com uma volta excepcional autorizada. Fatia visual 2/2 sujeita à entrada e ao impacto comprovado. `CLAUDE.md:168-174,255-282`. Smoke final em Safari, atalho do iPhone e computador (`app/docs/PENDENTES_RONALD.json:3221`).

Histórico Git indisponível nesta cópia: `git log` retorna que o diretório não é repositório. Proveniência histórica dos itens visuais **[nao verificado]**.

## 22/12 23:25 · sessao 6e8fc72e9fca · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED e opus verificar | onde: bin/tests/test_registro_job.sh:1137

**Selo inteiro:** 31/31 passaram, rc=0. `bash -n` passou. As asserções de R1–R24 e C1–C4 foram preservadas (`bin/tests/test_registro_job.sh:1279`).

### RED dos quatro mutantes de x_2

| Mutante | Regra removida | Falha observada |
|---|---|---|
| m2 | Trava local na recolha | C5b, rc=1, `recolha atravessou a trava local` (`bin/tests/test_registro_job.sh:1175`) |
| m3 | Trava local na abertura | C5a, rc=1, `abertura atravessou a trava local` (`bin/tests/test_registro_job.sh:1149`) |
| m7 | Exigência de morte comprovada | C6, rc=1, vida incerta publicada como `terminado` (`bin/tests/test_registro_job.sh:1237`) |
| m8 | Validação de UID e permissões | C7, rc=1, ambas as pastas inseguras aceitas e com fato criado (`bin/tests/test_registro_job.sh:1276`) |

C5c passou para os retornos 0 e 1 da porta herdada, com aviso `PrazoExcedido` e sem criação parcial (`bin/tests/test_registro_job.sh:1197`).

A contenção foi observada mediante `flock` real, processo vivo e estado da pasta (`bin/tests/test_registro_job.sh:1107`).

### Limites da verificação

- Os quatro mutantes foram executados em cópias temporárias. O diretório redirecionado ficou vazio ao final (`bin/tests/test_registro_job.sh:7`).
- A alteração ficou restrita ao selo. `bin/registro_job.py` permaneceu intacto (`bin/registro_job.py:462`).
- Execução literal com escrita direta em `/tmp`, demais mutantes históricos e dados de produção [nao verificado].

A certificação permanece com o Code e o opus verificador.

## 22/12 23:17 · sessao 7c97619e8f76 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code repetir o selo literal com /tmp gravavel e verificar os REDs | onde: bin/tests/test_registro_job.sh:496

Cura implementada nos dois arquivos autorizados.

- **28/28 casos passaram** com as pastas descartáveis redirecionadas. (`bin/tests/test_registro_job.sh:1092`)
- C1 e C2 reproduziram os defeitos na base. C3 e C4 nasceram verdes. Os quatro casos falharam com seus respectivos mutantes.
- O selo literal parou em R12 pela restrição de escrita em `/tmp`. A autorização para executar fora do sandbox falhou.

**Entrega completa** em [r.md](/tmp/tmp.hrXmNiqyAw/r.md), com resultados, mutantes, contraexemplos e pendências.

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

_6577 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
