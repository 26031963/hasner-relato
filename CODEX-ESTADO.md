# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 04:02** · publicado em **22/12/2026 04:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 22/12 03:45 · sessao 49ce94d76923 · - · - · origem=Ronald (tmux)

**4. DIA-DA-BATIDA-JUIZ-UNICO.** O anexo x_4 está vazio, portanto o efeito do diff em voo está [nao verificado]. Na cópia, o motor ainda omite `ultima_batida`, enquanto `turnos_do_colab` entrega esse parâmetro. `app/ponto/motor_calculo_v2.py:556-559`, `app/ponto/turnos.py:1958-1961`.

A cura pertence à DIA, que recebeu MOTOR-LE-O-TURNO como fatia k/N. O corte identifica expressamente a borda da competência como problema de alimentação do juiz. A entrada única precede os 14 sítios do motor. `app/docs/CORTES.md:868-875`, `app/docs/BACKLOG.md:1936,2565`.

O aval vigente cobre os 14 sítios sob quatro invariantes, com teto de uma volta por fatia. A inclusão de uma alteração adicional precisa respeitar seu escopo literal. `app/docs/CORTES.md:863,941`, `CLAUDE.md:28-29`.

**5. ENTRADA-DE-OBRA**

1. **Já faz ou é produção?** Erro de alimentação do pareador pelo motor. `app/ponto/motor_calculo_v2.py:556-559`, `app/ponto/turnos.py:1120-1173,1958-1961`.
2. **Quanto afeta?** x_1 demonstra dois casos individuais somando 492,192883 minutos perdidos na comp. 11. Seu censo conta quatro dias com essa combinação de causas no universo restrito de feriados em folga. Demais competências, pessoas distintas e exportação [nao verificado]. A regra exige censo por causa na frota, validação na competência anterior e limiar de dez colaboradores ou dinheiro errado exportado. `CLAUDE.md:264-270`.
3. **Cabe em saída existente?** Lista ao DP para os casos pendentes de correção e bateria de casos pela regra. A lista comporta o destino dos casos quando aplicável o limiar. `CLAUDE.md:271-273`, `app/docs/CORTES.md:872`.
4. **Depende de juiz em obra?** Sim. Fatia da DIA, conforme corte explícito. `CLAUDE.md:274-276`, `app/docs/CORTES.md:868-875`.
5. **Apetite proposto:** uma fatia, uma volta. Se excedido, reduzir ao que cabe ou encaminhar os casos à saída existente. `CLAUDE.md:277-283`, `app/docs/CORTES.md:941`.

`CASO-DE-ORIGEM: col43, 20/11/2026, comp 11 -> 3,9383475 h HE100 feriado; col924, 20/11/2026, comp 11 -> 7,380639444444445 h HE100 feriado.`

Valores derivados do x_1 fornecido, sob as condições de feriado aplicável e ausência de recusa, conforme `app/docs/LEIS.md:117,120`, `app/ponto/motor_calculo_v2.py:1649-1655`, `app/ponto/services/fechamento.py:1222-1242`. A linha é exigida pelo `CLAUDE.md:46-49`.

Nenhum arquivo foi alterado.

## 22/12 03:44 · sessao ad8557dbfe6c · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes, suite e ruff | onde: app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:79

**PORTA-MEDE-A-QUE-VAI-SAIR — parte (1) construída.**

- Seleção por `competencias_a_lavrar`, com data única e ordem global das anteriores antes das correntes. `selo_leitores_no_mesmo_numero.py:87-95`
- Os dois seletores de competência corrente leem a mesma autoridade de janela. `he_pendente_lavrado.py:341`, `gestao_he.py:455`
- Diagnósticos identificados por empresa e competência, universo publicado por competência e agregação das divergências preservada. `selo_leitores_no_mesmo_numero.py:292-406` [nao verificado]

## Mutantes para a sessão

| Mutação | Teste que deve derrubá-la | [nao verificado]
|---|---|
| Intercalar anterior e corrente por empresa | `test_porta_sem_beco.py:340,449` |
| Inverter para `correntes + anteriores` | `test_porta_sem_beco.py:308` |
| Incluir a anterior incondicionalmente | `test_porta_sem_beco.py:308` |
| Trocar K6 pela existência de registro de exportação | `test_porta_sem_beco.py:325` |
| Indexar `falharam` somente por empresa | `test_porta_sem_beco.py:403` |
| Indexar `texto` somente pela chave do diagnóstico | `test_selo_leitores_no_mesmo_numero.py:279` |
| Ler a data dentro do laço de empresas | `test_porta_sem_beco.py:355` |

## Verificação

Sintaxe Python dos quatro arquivos e `git diff --check` passaram. A execução dos REDs na base e na cura parou na importação de `django.core` (`app/manage.py:11`). Ruff indisponível no ambiente. RED-CERTO e mutantes [nao verificado].

## Mensagem para o commit da sessão [nao verificado]

```text
PORTA-MEDE-A-QUE-VAI-SAIR: medir anteriores pendentes no rollout

LEI-AKITA: origem=selo_leitores_no_mesmo_numero.py::_alvos,
testemunha=competencia_entregue e janelas,
RED=test_porta_sem_beco.py e test_selo_leitores_no_mesmo_numero.py,
quem-mais-le=cron, porta, tela, recusa critica e placar,
juizes novos=0, padrao=Single Source of Truth
```

Commit reservado à sessão conforme `bin/codex_pergunta.sh:962-965`. Certificação e medição em sombra [nao verificado].

## 22/12 03:41 · sessao a103dd2e47c6 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: vermelho | proximo: encaixar como fatia da O121 e fechar o brief pela ENTRADA-DE-OBRA | onde: CLAUDE.md:273

## A. Reconferência do aval

**A correção das 13:21 é fiel ao literal e à lei escrita.** A abertura independente encontra agora o impedimento da quarta pergunta da ENTRADA-DE-OBRA. `app/docs/BACKLOG.md:2946`, `CLAUDE.md:273-276`.

Os três defeitos permanecem na cópia atual.

- A guarda exclui toda resposta `invalida`. `app/chamados/services/fio.py:476-482`.
- A testemunha consulta K6, mas seu predicado abrange somente metades de intervalo. A folga chega ao derivador como resposta inválida. `app/chamados/services/materializacao.py:872-894,987-999`.
- A porta desvia para `_aceitar_a_folga` antes de consultar K6, inclusive quando o dia já é folga. `app/chamados/services/validacao.py:555-579,807-813`.

**DECIDIDO PELA LEI L-001, L-002 e L-004** — a testemunha e a porta devem consultar `competencia_do_fato`, reutilizando a autoridade existente antes de qualquer aceite ou carimbo. `app/docs/LEIS.md:59-62`, `app/chamados/services/materializacao.py:856-869`.

O PODE-EMITIR das três empresas e o pouso do cb1 estão registrados. A espera do FOCO terminou. `app/docs/RELATO.md:6-8,994`.

Os trechos centrais citados na primeira conferência continuam reproduzindo o defeito. A comparação histórica integral entre hashes permanece [nao verificado].

## B. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **1. Já faz ou é produção?** | Defeito estrutural de produto. A porta de aceite existe, porém a guarda impede seu uso normal. `app/chamados/services/fio.py:476-482`, `app/chamados/services/validacao.py:514-645`. |
| **2. Quanto afeta?** | 291 respostas de 51 pessoas, conforme o aval registrado. Dias distintos, minutos, quantidade efetivamente liberável e recontagem [nao verificado]. `app/docs/PROMPTS.md:4184`. |
| **3. Cabe em saída existente?** | Sim. Cartões do fio e declaração de folga existente. As recusas já têm apresentação própria. `app/chamados/services/declarar_dia.py:153-211`, `app/chamados/services/acoes_disputa.py:65-73`. |
| **4. Depende de juiz em obra?** | Sim. A O121 está modificando a declaração avulsa de folga, os leitores de competência entregue e a Central. A O199 consome essas autoridades. `app/docs/PROMPTS.md:4179`, `app/docs/RELATO.md:35,41,11452`. |
| **5. Apetite** | Proponho **uma fatia, até duas voltas de verificador**, abrangendo os oito RED e os leitores compartilhados. Estourado o teto, aplica-se a redução ou encerramento prevista na lei. `CLAUDE.md:277-282`. |

### Funções reais para refazer a medida

- Universo respondido e vivo — `perguntas_respondidas_a_validar`. `app/chamados/juizes.py:1971-1976`.
- Identificação da folga — `_e_aceite_de_folga`. `app/chamados/services/validacao.py:509-511`.
- Estado e disponibilidade — `estado_aplicacao_pergunta` e `pode_validar_pergunta_no_fio`. `app/chamados/services/materializacao.py:948-976`, `app/chamados/services/fio.py:476-482`.
- Estratificação pelos impedimentos reais — `competencia_do_fato`, `o_dia_ja_e_folga` e `checar_declaracao`. `app/chamados/services/materializacao.py:856-869`, `app/ponto/services/declarar_dia.py:78-150`.

A incidência da escala antiga infratora exige medida específica. O achado registrado refere-se à folga fixa pelo template. A O199 utiliza folga avulsa. Quantas das 291 sofrem essa recusa [nao verificado]. `app/docs/BACKLOG.md:2993`, `app/chamados/services/limbo_folgas.py:66-84`, `app/ponto/services/declarar_dia.py:179-193`.

### Dependência da DIA-DA-BATIDA-JUIZ-UNICO

A O199 consome `data_evento`, alimentada pela emissão de perguntas, cuja unificação permanece viva na DIA. O aceite deve reutilizar o dia do fato já estabelecido e coordenar a entrada com essa obra. A dona imediata da fatia é a O121, pela declaração da folga e pela competência. `app/chamados/services/disputa_emissao.py:287,478,1363`, `app/docs/RELATO.md:1020`, `app/chamados/services/materializacao.py:864-869`.

**Linha proposta para o PRONTO**

`CASO-DE-ORIGEM: col951, 24/09, comp [nao verificado] -> um aceite declara a folga uma única vez, encerra as perguntas do dia e registra a trilha.` `app/docs/BACKLOG.md:1659`, `CLAUDE.md:46-49`.

## C. Censo para o brief

### Guarda, testemunha e porta

| Autoridade | Leitores e escritores |
|---|---|
| Guarda | `fio.py:476-482`. Quatro leitores diretos em `chamados_tags.py:294,301`, `fio.py:537`, `calendario.py:129`. |
| Testemunha | `materializacao.py:948,978`. Leitores em `fio.py:463`, `calendario.py:126`, `explicador.py:129` e no próprio `materializacao.py:360,837`. Anexação ao cartão em `fio.py:695`. |
| Porta | `validacao.py:705,808`. Chamadores em `acoes_disputa.py:27,463`, `declaracao_texto.py:747`, `validar_classe_a.py:132`, `foto_recebida.py:96`, `veredito_celula.py:310`. |
| Escrita da decisão | `validacao.py:165-180` carimba pela sequência canônica. `declarar_dia.py:191` chama `escala/folgas.py:318-361`. `veredito_celula.py:218` encerra pela porta `models.py:3724`. |

Os arquivos da tabela pertencem a `app/chamados/services/`, `app/chamados/templatetags/`, `app/chamados/management/commands/`, `app/colaboradores/services/`, `app/ponto/services/`, `app/api/` e `app/chamados/`, conforme seus respectivos módulos.

A Central consome a disponibilidade do fio e publica o destino para os leitores da folha. O Resolver possui veto adicional por aplicabilidade e ação específica de horário. `app/chamados/services/tarefa_do_dia.py:918,1035-1059`, `app/folha/fora_da_folha.py:70-77`, `app/colaboradores/services/calendario.py:127-134`.

### Menor conjunto candidato de produção

| Arquivo | Alteração |
|---|---|
| `app/chamados/services/fio.py:476` | Exceção exclusiva de folga na guarda. |
| `app/chamados/services/materializacao.py:872` | Consulta à autoridade de competência antes da invalidez. |
| `app/chamados/services/validacao.py:514,808` | Veto antes de aceitar, inclusive no ramo idempotente. |
| `app/chamados/templatetags/chamados_tags.py:194` | Publicar o rótulo compartilhado **Aceitar folga do dia**. |

Os dois cartões já consomem `fr.acao_rotulo`, permitindo a alteração compartilhada do rótulo. `app/templates/chamados/partials/modal_fio.html:325`, `app/templates/chamados/partials/_pergunta_card.html:114`.

O fechamento num clique pode exigir correção na porta compartilhada de encerramento. O teste atual valida as quatro perguntas separadamente, e C6 pode manter uma resposta viva mesmo depois do carimbo de encerramento. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:171-199`, `app/chamados/juizes.py:1615-1640`.

**Interseção com O121**

- `app/escala/folgas.py:318-361` e `app/ponto/services/declarar_dia.py:179-211` — declaração e relavra da folga.
- `app/ponto/services/veredito_celula.py:174-246` — fechamento do dia.
- `app/chamados/services/fio.py:501-541`, `app/chamados/services/tarefa_do_dia.py:1035-1059` e `app/folha/fora_da_folha.py:67-77` — Central e destinos publicados.

A interseção exata com o diff da t9 permanece [nao verificado]. A dependência funcional consta em `app/docs/RELATO.md:35,41,1024,11452`.

### RED do aval

1. Folga respondida oferece **Aceitar folga do dia** e o clique decide o dia uma vez. `app/chamados/services/fio.py:476-482`.
2. Recusa preserva o dia e a pergunta, mostrando seu motivo. `app/chamados/services/validacao.py:580-628`.
3. Hora no marco oposto continua sem botão. `app/chamados/services/materializacao.py:747-755`.

### Cinco RED da correção

4. Competência entregue bloqueia a folga, inclusive quando já declarada.
5. Ausência do dia do fato bloqueia o aceite.
6. POST direto recusa os dois impedimentos.
7. Um único clique fecha todas as irmãs do dia, pela autoridade de vitalidade.
8. Demais inválidas continuam sem botão.

Contrato registrado em `app/docs/BACKLOG.md:2946`. Sitios de prova em `app/chamados/services/materializacao.py:856-894`, `app/chamados/services/validacao.py:555-579,807-813`, `app/chamados/juizes.py:1615-1640`.

### Mutantes propostos

- Liberar toda resposta inválida.
- Suprimir os vetos de entrega ou ausência de dia na testemunha.
- Suprimir o veto na porta ou deslocá-lo para depois do carimbo.
- Duplicar a declaração ao repetir o clique.
- Suprimir o encerramento das irmãs.
- Restaurar o rótulo genérico ou a promessa de gravar batida.
- Aceitar a folga automaticamente na resposta do colaborador.

Alvos em `app/chamados/services/fio.py:476`, `app/chamados/services/materializacao.py:856-894`, `app/chamados/services/validacao.py:514-645`, `app/chamados/templatetags/chamados_tags.py:194`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:234-253`. Execução dos RED e mutantes [nao verificado].

**Destino:** incorporar o contrato corrigido à O121, respeitando o teto proposto e a entrada do juiz da DIA. A lei vigente determina esse encaixe quando existe dependência de autoridade em unificação. `CLAUDE.md:273-282`.

## 22/12 03:40 · sessao da89fba5fcdc · TELA-DO-COLAB-NAVEGADOR-V2 · verificador · origem=Code

RESUMO: verde | proximo: registrar o teto e aguardar o pouso da O199 | onde: app/docs/BACKLOG.md:2722

## A. Reconferência do aval

Os três defeitos continuam presentes na cópia. A cura cabe no escopo autorizado e na lei vigente. (`x_1_aval.txt:3-7`, `CLAUDE.md:10-28`)

- **Confirmar Batidas:** os dois dashboards apontam para a tela da supervisão, cuja guarda devolve 404 ao colaborador sem permissão. (`app/templates/core/dashboard_colaborador_v2.html:66`, `app/templates/core/dashboard_colaborador.html:121`, `app/chamados/views_regularizacao.py:19-30`)
- **Resposta repetida:** o formulário continua aceitando submissões sucessivas. O escritor atual renova o instante da resposta e grava outro ato. A decisão de negócio sobre repetição permanece aberta, portanto a cura autorizada é pela tela. (`app/templates/chamados/partials/_card_atendimento.html:165-179`, `app/chamados/services/disputa_emissao.py:1700-1741`, `app/core/contratos_estruturais.py:566-570`)
- **Primeiro acesso:** o redirecionamento perde a origem e ambos os caminhos de conclusão devolvem ao dashboard. (`app/ponto/views.py:262-263`, `app/core/views.py:444-445`, `app/templates/core/onboarding.html:124,318-323`)

**Ordem confirmada.** PODE-EMITIR registrado, comboio cb1 no ar e O199 à frente desta obra. Pouso da O199 [nao verificado]. (`app/docs/RELATO.md:6-8,994`, `app/docs/BACKLOG.md:2946`)

A conferência anterior tem registro no RELATO. O recibo formal, quando exigível, requer chamada pelo papel verificador e pelo escritor existente. (`app/docs/RELATO.md:1644`, `CLAUDE.md:239-241`, `bin/disjuntor.py:3595-3633`)

## B. ENTRADA-DE-OBRA

| Pergunta vigente | Resposta |
|---|---|
| **1. Já faz ou é produção?** | Defeito estrutural de navegação e interação nos três casos. (`app/ponto/views.py:263`, `app/templates/core/dashboard_colaborador_v2.html:66`, `app/templates/chamados/partials/_card_atendimento.html:165`) |
| **2. Quanto afeta?** | 11 pessoas/43 toques, 77 pessoas/163 perguntas com três ou mais respostas iguais, 2 pessoas no primeiro acesso. Período de 14 a 21/12. (`x_1_aval.txt:2`) |
| **3. Cabe em saída que já existe?** | A confirmação já dispõe de porta própria. A retirada do atalho, a trava da resposta e o retorno do onboarding exigem correções nas próprias telas. (`app/chamados/views_regularizacao.py:192-225`, `app/templates/chamados/partials/_card_atendimento.html:165`, `app/core/views.py:444-445`) |
| **4. Depende de juiz em obra?** | O destino tem juiz existente, `destino_volta`, e sua obra consta como fechada. A fatia pertence à APP-MENSAGENS e deve suceder a O199. (`app/core/juizes.py:763-764`, `app/docs/BACKLOG.md:2921,2722,2946`) |
| **5. Apetite** | **Proposta: uma fatia, teto de duas voltas de construção.** Uma entrega dos três itens e uma volta para eventual correção. Esgotado o teto, aplica-se a decisão de redução ou encerramento prevista na lei. (`CLAUDE.md:277-282`) |

O item (3) do aval afeta duas pessoas e cabe dentro da fatia já registrada. Isoladamente, fica abaixo do limiar de dez colaboradores. (`CLAUDE.md:263-275`, `app/docs/BACKLOG.md:2722`, `x_1_aval.txt:2`)

Sobreposição das populações, colab-dias, minutos por competência, estratificação no universo completo e dinheiro exportado [nao verificado].

**CASO-DE-ORIGEM: col1076, 14/12 às 13:11, comp [nao verificado] → concluir primeiro acesso e chegar à tela de bater ponto, inclusive pelo Configurar depois.** (`x_1_aval.txt:2,5`, `CLAUDE.md:46-48`)

## C. CENSO para o brief

### 1. Confirmar Batidas

**Arquivos de intervenção**

- `app/templates/core/dashboard_colaborador_v2.html:66-72`
- `app/templates/core/dashboard_colaborador.html:121-131`

**Leitores e escritores**

- Dashboard ativo renderizado pelo `core.dashboard`. (`app/core/views.py:269-270`)
- Rota indevida e guarda da supervisão. (`app/chamados/urls.py:51`, `app/chamados/views_regularizacao.py:19-30`)
- Confirmação legítima lida pelo Meu Atendimento. (`app/chamados/views.py:656-659`, `app/templates/chamados/meu_atendimento.html:7-29`)
- Escritores existentes `confirmar_e_materializar` e `recusar_regularizacao_externa`. (`app/chamados/services/regularizacao_ext.py:265,359`)
- Outros consumidores da rota de supervisão no fio e na edição dos lotes. (`app/templates/chamados/fio_colaborador.html:19`, `app/templates/chamados/regularizacao_editar.html:74`)

### 2. Trava da resposta

**Arquivos de intervenção**

- `app/templates/chamados/partials/_card_atendimento.html:79-179`
- `app/templates/chamados/meu_atendimento.html:254-271,390-406,477-497`

**Leitores**

- `meu_atendimento` chama `montar_chamados_fio`, que prepara `resposta_enviada`. (`app/chamados/views.py:593-602`, `app/chamados/services/fio.py:673-691`)
- As abas Pendências e Solicitações incluem o mesmo cartão. (`app/templates/chamados/meu_atendimento.html:127,144`)

**Escritores**

- POST web → `responder_pergunta_disputa` → entrada canônica → escritor da resposta e trilha. (`app/chamados/views.py:1268-1322`, `app/chamados/models.py:5601`, `app/chamados/services/disputa_emissao.py:1791-1798,1733-1761`)
- A API também consome essa entrada. (`app/api/views.py:2593-2594`)

**Quem chama `f.submit()`**

| Chamador | Caminho |
|---|---|
| `app/templates/core/_dialogo.html:228-243` | Confirmação das opções de escape após o usuário aceitar. |
| `app/templates/chamados/meu_atendimento.html:254-271` | Confirmação da hora por extenso, alternativa a `requestSubmit()`. |
| `app/templates/chamados/meu_atendimento.html:477-497` | Dupla confirmação de hora implausível, alternativa a `requestSubmit()`. |

A trava proposta precisa alcançar os três caminhos de envio efetivo, inclusive o programático, e atuar depois das confirmações. No histórico, restaurar botão, texto e marcadores de confirmação. O cartão deve nascer habilitado. (`app/templates/core/_dialogo.html:241`, `app/templates/chamados/meu_atendimento.html:260-269,406,494`, `app/templates/chamados/partials/_card_atendimento.html:165-179`)

O diálogo é compartilhado pelas duas cascas. Proponho manter a intervenção limitada aos formulários de resposta. (`app/templates/base.html:405`, `app/templates/base_app.html:145`)

### 3. Destino do primeiro acesso

**Arquivos de intervenção**

- `app/ponto/views.py:261-263`
- `app/core/views.py:439-485`
- `app/templates/core/onboarding.html:120-125,309-323`

**Percurso atual do destino**

| Etapa | Código |
|---|---|
| Bater ponto nas duas cascas | `app/templates/core/dashboard_colaborador.html:39`, `app/templates/core/dashboard_colaborador_v2.html:31` |
| Rotas clássica e v2 | `app/ponto/urls.py:11-12` |
| Redirecionamento perde o destino | `app/ponto/views.py:262-263` |
| Render sem contexto de retorno | `app/core/views.py:458-463` |
| Conclusão normal fixa `/` | `app/templates/core/onboarding.html:318-323` |
| Configurar depois recarrega a página | `app/templates/core/onboarding.html:124` |
| Onboarding completo retorna ao dashboard | `app/core/views.py:444-445` |

**Percurso proposto:** origem no GET do onboarding, resolução pelo `destino_volta`, destino validado entregue ao template e consumido nas duas conclusões. Aceitar as duas rotas de bater ponto, com dashboard como padrão. (`app/core/respostas.py:32-95`, `app/docs/CORTES.md:753`, `app/ponto/urls.py:11-12`)

**Escritor existente:** `concluir_onboarding` grava os indicadores de conclusão pela porta de colaborador. (`app/core/views.py:468-485`, `app/colaboradores/services/colaborador.py:126-136`)

### RED do item (4)

| Caso | Prova proposta | Teste existente mais próximo | [nao verificado]
|---|---|---|
| Ícone que leva ao 404 | Renderizar ambas as cascas como colaborador e exigir ausência da rota indevida. | `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37-57` |
| Dois toques, um envio | Exercitar clique repetido no navegador, inclusive confirmação de escape e envio programático. Contar um POST. | `app/core/tests/test_volta_ao_contexto_chromium.py:13-83` e `app/chamados/tests/test_porta_resposta_pergunta.py:196-223` |
| Correção após recarga | Enviar, recarregar, corrigir e confirmar a segunda resposta válida. Controle adicional de cancelamento, histórico e script ausente. | `app/chamados/tests/test_hx_simetria_toque.py:72-84`, `app/chamados/tests/test_porta_resposta_pergunta.py:225-238` |
| Primeiro acesso volta a bater ponto | Testar as duas rotas, ambas as conclusões, acesso direto ao onboarding e destino externo recusado. | `app/ponto/tests/test_bater_nao_bloqueia.py:18-25`, `app/core/tests/test_volta_ao_contexto.py:37-89` |

O caso da correção após recarga funciona como controle de regressão do novo bloqueio. (`app/templates/chamados/partials/_card_atendimento.html:102-109,165-168`)

### Arquivos em comum com a O199

- **Interseção dos arquivos de intervenção propostos: zero.** A O199 trata a guarda do fio, a testemunha de materialização, a validação e o botão da gestão. (`app/docs/BACKLOG.md:2946`, `app/templates/chamados/partials/modal_fio.html:285-302`)
- **Dependência de leitura compartilhada:** `app/chamados/services/fio.py:458-486,673-691` e, indiretamente, `app/chamados/services/materializacao.py:948,987-999`. Reconferir esses leitores sobre a árvore posterior ao pouso da O199.

**Classificação: mão única**, pela intervenção em `ponto/views.py`. Aplicam-se o rito proporcional e o PRONTO literal de deploy com smoke no iPhone/Safari e computador. (`CLAUDE.md:163-178`, `x_1_aval.txt:8`)

RED executado, VERDE executado, recibo formal, deploy e smoke [nao verificado]. Hash confirmado independentemente por Git [nao verificado]. [nao verificado]

## 22/12 03:40 · sessao 6c9dd2bdb0eb · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir D28–D30 e D32 | onde: app/escala/folgas.py:155

[**r.md completo**](/tmp/tmp.UyCruRCAsi/r.md), com as tabelas D22, o comando do recorte, LEI-AKITA e os 17 mutantes M77–M93 em diffs isolados.

**Entregue parcialmente**

- D28 — calendário preserva os dias fechados e devolve as recusas por data. `app/escala/folgas.py:155`
- D29 — rejulgamento dos dias cujo mês saiu do defeito. `app/escala/folgas.py:383`
- D30 — listas administrativas consultam os fechos por pessoa e competência. `app/chamados/services/tarefa_do_dia.py:611`
- D32 — corrigida a dispensa da F6 nas portas anteriormente migradas. `app/ponto/services/fechamento.py:2038`

**Verificação local:** 25 testes do Resolver passaram. Os mutantes M87–M91 produziram falhas de asserção. `app/ponto/tests/test_resolver_f1a.py:754`

**Pendentes:** D31 aguarda autorização para ajustar a fixture fora de ARQUIVOS. As três portas D22 permanecem pendentes. `app/ponto/tests/test_resolver_passa_na_frente.py:204`, `app/chamados/services/acoes_disputa.py:19`, `app/colaboradores/services/vinculo.py:358`, `app/chamados/services/cobrar_dia.py:41`.

Suite ORM, certificação RED-CERTO e Opus [nao verificado]. [nao verificado]

## 22/12 03:35 · sessao 3519e6334ad5 · RESOLVER-F1 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir mutante sobrevivente e rodar inteira | onde: app/ponto/tests/test_resolver_passa_na_frente.py:197

**Encaixe concluído.**

- D1. Dublê executa a função real `batidas_apuraveis`, preservando o filtro de retratadas e o argumento `batidas=` (`app/ponto/tests/test_resolver_passa_na_frente.py:197`, `app/ponto/turnos.py:3019`).
- D2. Ambiente AST recebe `historico_ensaio=None` (`app/escala/tests/test_dia_batida_c1.py:129`).
- D3. Apenas os dois arquivos autorizados foram modificados, sem alterar asserções. `git diff --check` passou. [nao verificado]

**Execução local**

```text
Base: 26 testes, FAILED (errors=15) [nao verificado]
Cura: 26 testes, OK [nao verificado]
```

Comando nas duas execuções:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_resolver_passa_na_frente \
  escala.tests.test_dia_batida_c1
```

**D5. Mutante sobrevivente.** Removi, em memória, os filtros de retratada dos dois caminhos de `batidas_apuraveis` (`app/ponto/turnos.py:3019-3022`). Os 26 testes continuaram verdes. Uma sonda isolada confirmou o contrato do dublê corrigido.

Suite inteira e certificação [nao verificado]. [nao verificado]

Commit pendente por proibição expressa do wrapper. Mensagem para a sessão: [nao verificado]

```text
Encaixar dublês no contrato do Resolver F1

OBRA: RESOLVER-F1
LEI-AKITA: origem=app/ponto/tests/test_resolver_passa_na_frente.py:197 e app/escala/tests/test_dia_batida_c1.py:129, testemunha=app/ponto/turnos.py:2997 e app/escala/utils.py:1458, RED=os 15 de x_1, quem-mais-le=app/ponto/services/veredito_celula.py:359 e app/ponto/tests/dia_batida_c1_apoio.py:37, juizes novos=0, padrao=Single Source of Truth / Aggregate Root
```

## 22/12 03:34 · sessao 5335550a965c · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | proximo: completar o brief e abrir construtor da parte (1) | onde: app/docs/CORTES.md:1010

**A parte (1) pode abrir.** Separar a parte (2) respeita expressamente o item (3) do aval. `app/docs/CORTES.md:1012`

## Conferência de x_4

| Item | Parecer |
|---|---|
| 1. Ordem | **Confere.** O comando percorre os alvos serialmente. Todas as anteriores pendentes devem preceder a primeira corrente. `selo_leitores_no_mesmo_numero.py:176` |
| 2. Seleção | **Confere.** K6 é o juiz de TXT vigente e também responde pelo indicador `exportada`. `folha/export.py:668`, `ponto/services/fechamento.py:1899`. O molde de seleção já existe em `he_pendente_lavrado.py:330-348`. |
| 3. Diagnóstico | **Confere, com complemento.** Além das falhas, compartilhadas e declarações, identificar por tripla as flags, os textos de diagnóstico e o universo publicado. Hoje há valores sobrescritos pela última medição. `selo_leitores_no_mesmo_numero.py:167-174,280-282,314-356` | [nao verificado]
| 4. Custo | **Confere quanto ao encadeamento.** O selo é o último elo. A contenda efetiva precisa entrar na medição de sombra. `app/config/crons.py:1933-1936` |
| 5. Carimbo | **Confere.** Vale o dia de início da tentativa. A invalidação por mudanças no mesmo dia tem registro próprio. `folha/porta_export.py:1378-1407`, `app/docs/CORTES.md:947`, `app/docs/BACKLOG.md:2539`. |
| 6. Alcance | **Confere.** A anterior imediata vem de `janela_anterior`. Competências mais antigas continuam acessíveis pelo clique com competência explícita. `ponto/janelas.py:78`, `folha/porta_export.py:1480-1482` |

A ampliação é compatível com L-003 e L-007, empregando as autoridades e os escritores existentes. Deve preservar também L-097 e o regime das exportadas da L-092/L-113. `app/docs/LEIS.md:61,65,117,127,160-161`

## Ressalva sobre o corredor

Os 1.170 s de x_5 são aceitos como dado fornecido. A cópia contém 934 s. A origem produtiva do anexo está [nao verificado]. `app/config/crons_duracao.json:87`

Recalculando o orçamento com **todas as durações de x_5**, pela fórmula existente:

| Marco | Horário orçado |
|---|---:|
| Fim do `vigiar_fio_morto` | 08:47:25 |
| Início do selo | 09:17:25 |
| Fim do selo atual | 09:36:55 |
| Fim com acréscimo nominal de 21 min | 09:57:55 |

Base do cálculo: `app/config/crons.py:671,1650-1936`, `app/config/orcamento_cron.py:32-50` e x_5 fornecido.

**Achado adicional:** com x_5, o orçamento do `vigiar_fio_morto` já ultrapassa em 445 s o placar das 08:40. O contrato correspondente ficaria vermelho com esses valores, independentemente da ampliação do selo final. `app/chamados/tests/test_contract_crons.py:324-338`

Isso deve constar no brief e na prova do corredor antes do pouso. O acréscimo de 21 minutos é uma projeção nominal. O orçamento definitivo vem do medidor, que aplica p95 × 1,5. `bin/crons_duracao.py:94-101`

## O que falta ao brief

**Leitores e escritores**

- Fixar uma data de referência para selecionar as janelas, respeitando o corte de cada empresa. Preservar os caminhos manual e clique, inclusive `--tentativa`. `selo_leitores_no_mesmo_numero.py:65-91`, `ponto/services/gestao_he.py:451-456`.
- Preservar `medir`, `assumir`, `concluir`, `lavrar`, a trava por tripla e o vigia de tentativas. `folha/porta_export.py:374,784,949,1206,1257,1341`.
- Incluir a relavratura de HE no censo de escritores, especialmente sua proteção K6 sob trava de entrega. `selo_leitores_no_mesmo_numero.py:29-61`.
- Incluir os consumidores da tela, da recusa crítica, do placar e da duração. `folha/views.py:161,323,395`, `core/recusa_critica.py:133`, `bin/recusa_estado.py:60`, `core/management/commands/pipeline_placar.py:112`, `bin/cron_run.sh:13,25`.
- Preservar a soma das falhas próprias e o máximo por competência, somado entre competências. Rotular corretamente o universo agregado de colaboradores por competência. `selo_leitores_no_mesmo_numero.py:277-293,332-333`.

**RED**

- Seleção real com vários rollouts, cortes distintos, virada de ano, TXT vigente, TXT invalidado e anterior mais antiga fora do recorte. Provar a ordem global anterior → corrente, inclusive quando a mesma competência é anterior para uma empresa e corrente para outra. Partir de `app/folha/tests/test_porta_sem_beco.py:292` e `app/ponto/tests/test_tela_gestao_he_filtros.py:318`.
- Agregação com dois alvos da mesma empresa, falha num alvo, compartilhamento no outro, declarações distintas e preservação dos vereditos. Adaptar o dublê atualmente indexado somente por empresa. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:121-144,171-274`.
- Coexistência dos dois carimbos, concorrência com o clique, interrupção e isolamento de falhas entre alvos. `app/folha/tests/test_porta_sem_beco.py:233-289,378`, `app/folha/tests/test_porta_do_export.py:581-627`.
- Preservar o contrato de saída do comando, inclusive o teste que cobra literalmente `SELO SEM VEREDITO`. `app/folha/tests/test_porta_estado_na_tela.py:250-259`.
- Preservar a retenção individual por HE e a corrida com entrega concorrente. `app/folha/tests/test_he_retem_so_o_colab.py:172,426`.
- Medir o corredor e confrontar os contratos existentes. `app/folha/tests/test_porta_sem_beco_cron.py:24-35`, `app/chamados/tests/test_contract_crons.py:324-374`.

## `app/config/crons.py` muda?

**A declaração executável dispensa alteração.** O mesmo `--rollout --origem cron` já chega ao seletor que será ampliado. `app/config/crons.py:1933`, `selo_leitores_no_mesmo_numero.py:77-91`.

Há um comentário que passará a descrever um recorte antigo em `app/config/crons.py:1928-1929`. Sua atualização textual cabe ao Opus, conforme `CLAUDE.md:331`. A duração é atualizada pelo escritor existente em `bin/crons_duracao.py:121-126`.

**Pronto para abrir construtor, com apetite de duas voltas.** Pouso depois do cb1, condicionado à prova em sombra, duração registrada e tempo do clique antes/depois. Acima de 20 s, volta ao chat. `app/docs/CORTES.md:1016`

Execução dos RED, custo efetivo em sombra, quantidade de colaboradores e dias atingidos, e conclusão do cb1 estão [nao verificado].

## 22/12 03:32 · sessao 07d1bf7cdafc · RESOLVER-F1 · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor_f3 na vaga PRODUTO | onde: app/docs/RELATO.md:82

**(a) Correções de x_9**

- Aplicadas às nove esperas do topo e ao marcador RAIAS em 21/12 às 19:02. A substituição pelo V2 está registrada. (`app/docs/RELATO.md:11323`, `app/docs/PROMPTS.md:4193`)
- A espera da RESOLVER-F1 foi atualizada pelos dois cortes posteriores e consta como RESPONDIDA às 03:27. O marcador acompanha a condição nova de abertura do tempo 3. (`app/docs/RELATO.md:82`, `app/docs/BACKLOG.md:9-10`)

**(b) Liberação da RESOLVER-F1**

Zero divergências impeditivas de ordem. O cb1 pousou às 03:26, rc 0, merge `241107949`. O tempo 3 está aberto independentemente dos pousos da PROVA-POR-ENTRADA e do a16c. (`app/docs/RELATO.md:988`, `app/docs/CORTES.md:1001`)

A espera ainda presente no HANDOFF é anterior ao pouso, pois foi gerada às 00:10. A parada correspondente já foi respondida no RELATO. (`app/docs/HANDOFF-SESSAO.md:3,25`, `app/docs/RELATO.md:82`)

**(c) Brief f3**

Cabe no aval RESOLVER-E-INTERVALO-2112-1025, dentro do apetite de três voltas. (`app/docs/PROMPTS.md:4169`, `app/docs/BACKLOG.md:2577`)

- D1 procede. O módulo simulado carece de `batidas_apuraveis`. O contrato real exclui retratadas e aceita o argumento `batidas=`. (`app/ponto/tests/test_resolver_passa_na_frente.py:194`, `app/ponto/turnos.py:2992-3024`)
- D2 é compatível com o ambiente explícito do recorte AST. (`app/escala/tests/test_dia_batida_c1.py:123,145`, `app/ponto/tests/dia_batida_c1_apoio.py:37`)
- D3–D6 preservam o escopo da cura, as asserções e a exigência de prova adversarial. (`x_10_brief_f3.md:19-22`, `CLAUDE.md:22-23,63-64`)

**Limite da conferência.** O registro confirma a construção da f2 e seu recorte verde com seis mutantes mortos. (`app/docs/RELATO.md:1562,1590`) A base `64d03ade`, os 15 erros individuais e a atribuição de `historico_ensaio` na cópia da f2 permanecem [nao verificado].

O brief está autorizado para construção. A aprovação da cura continua condicionada às provas da volta e ao verificador. (`app/docs/RELATO.md:1563`, `CLAUDE.md:358`)

## 22/12 03:28 · sessao 258a0b73fab7 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: vermelho | proximo: devolver os itens (1) e (2) para acertar custo, ordem e equivalencia temporal | onde: app/docs/CORTES.md:1010

## 1. Conferência do aval

**O defeito de origem confere. Há divergências nas condições de execução.**

| Referência | Conferência |
|---|---|
| Cron mede somente a corrente | Confere. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:84` |
| Cartão x TXT mede a competência inteira | Confere. `app/folha/porta_export.py:693`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50` |
| Obra de origem 2811-1315 | Registro confere. `app/docs/PROMPTS.md:3238`, `app/docs/BACKLOG.md:2541` |
| Aval 2112-1120 e divisão em fatias | Confere. `app/docs/PROMPTS.md:4176`, `app/docs/BACKLOG.md:2541` |
| Aval atual | Confere com o literal fornecido. `app/docs/CORTES.md:1008-1020` |
| Quatro arquivos de teste | Todos existem. `app/folha/tests/test_porta_sem_beco_cron.py:13`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:22`, `app/chamados/tests/test_contract_crons.py:17`, `app/folha/tests/test_porta_do_export.py:26` |
| PROXIMO de 21/12 14:47 e laudos de pouso | [nao verificado] | [nao verificado]
| Referência ao apetite em CORTES:927 | Linha desatualizada no BACKLOG. O corte está em `app/docs/CORTES.md:940` |

Os dois avais de origem estão corroborados pelos registros. Seus arquivos literais em `logs/` estão [nao verificado].

**Leis aplicáveis**

- A medição vale pelo dia em que começa. O aval PORTA-11-REPETE-EM-22 confirma expressamente essa regra. `app/docs/CORTES.md:947`, `app/folha/porta_export.py:1378`.
- L-003 exige a medição pela autoridade existente. L-007 exige escritor único. A reutilização de `medir`, `concluir` e `lavrar` é compatível com ambas. `app/docs/LEIS.md:61,65`.
- L-097, emendada em 17/12, determina a retenção individual por HE. A ampliação do cron precisa preservar esse veredito. `app/docs/LEIS.md:117`.
- L-092 deve ser lida com L-113 e seu complemento de 25/11. A exclusão da anterior entregue é o recorte deste cron. A regra geral de recálculo das exportadas continua regida pela L-113. `app/docs/LEIS.md:127,160-161`.
- A dependência do grupo (b) está expressamente resolvida pelo item (3). A parte (1) pode preparar seu recorte independentemente. `app/docs/CORTES.md:1012`.
- A equivalência exigida no item (2) carece de demonstração temporal. A implementação atual admite medições diferentes ao longo da rodada. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:285`.

## 2. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| Já faz? | Parcialmente. Mede a corrente e dispara a conferência da anterior quando solicitada pelo DP. Falta antecipá-la pelo cron. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:84`, `app/folha/porta_export.py:1448` |
| Quanto afeta? | Quatro empresas, 21 minutos de espera agregada e 9,6 minutos na empresa 2, conforme a medida declarada no aval. `app/docs/CORTES.md:1009`. Quantidade de colaboradores e dias afetados [nao verificado]. |
| Cabe na origem? | Sim. É ampliação do recorte de um cron existente e está registrada como fatia da PORTA-DO-EXPORT-SEM-BECO. `app/docs/BACKLOG.md:2541` |
| Depende de juiz em obra? | A parte (2) depende da liberação do arquivo da porta. `app/docs/CORTES.md:1012` |
| Apetite | Duas voltas expressamente autorizadas. `app/docs/CORTES.md:1016` |

A entrada tem pertinência funcional. Falta fechar a medida de impacto prevista em `CLAUDE.md:233-239` e o custo anterior à construção exigido pela origem em `app/docs/BACKLOG.md:2541`.

## 3. Item (1) — Juízes e consumidores

### Autoridades existentes

- **TXT vigente:** `folha.export.competencia_entregue`, juiz K6. Consulta a tripla empresa/mês/ano, considera a vigência e exclui o TXT invalidado sem substituição. `app/folha/export.py:668-704`.
- É também a autoridade do indicador `exportada` usado pelo fechamento. `app/ponto/services/fechamento.py:1899`.
- **Competência anterior:** `ponto.janelas.janela_anterior(hoje, empresa)`. Respeita o corte cadastrado e a virada do ano. `app/ponto/janelas.py:78`.
- Já existe exatamente a seleção corrente + anterior enquanto sem TXT vigente em `competencias_a_lavrar`. Sua ordem atual é corrente primeiro. `app/ponto/services/he_pendente_lavrado.py:330-348`.

### Censo dos consumidores

Abrevio `S` como `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py` e `P` como `app/folha/porta_export.py`.

| Consumidor | Efeito da segunda competência |
|---|---|
| `_alvos` | É a origem do recorte. Deve produzir triplas distintas. `S:77-91` |
| `competencias` | Já suporta várias competências. O conjunto ordenado serve à apresentação. `S:117,332` |
| Vigia de abertos | Já percorre todas as tentativas abertas, inclusive de outros dias e competências. `P:1341-1353` |
| Tentativa | UUID próprio por alvo. O UUID recebido pelo clique continua vinculado à sua tripla. `S:176-200` |
| Trava | Já distingue schema, empresa e competência. `P:949-970` |
| Unicidade diária | A chave contém competência e a restrição inclui chave, escopo, empresa e dia. As duas competências coexistem. `P:795-796,938-945`, `app/inteligencia/models.py:101-105` |
| Contadores | Os próprios somam por alvo. Os da competência usam máximo por competência e depois somam competências. `S:277-293` |
| Diagnóstico agregado | Listas de falhas e compartilhadas armazenam somente `emp.pk`. Flags guardam o último valor e declarações guardam IDs de empresas. A segunda competência exige identificação inequívoca do alvo. `S:171-174,264-312,361-385` |
| `supra_juiz` | Tem seleção independente da anterior/corrente. Depende de `apurar_furos_diarios`. `app/ponto/management/commands/supra_juiz.py:80-91`, `app/config/crons.py:651,655` |
| Tela | Consulta empresa/mês/ano explicitamente. `P:1428-1432` |
| Placar | Mede a execução do cron pelo nome e escopo global `-`. `app/core/management/commands/pipeline_placar.py:112-140` |

**Anterior primeiro:** é necessário ordenar todos os alvos anteriores antes dos correntes. Intercalar anterior/corrente por empresa permite que a corrente da primeira empresa consuma o tempo disponível antes da anterior das demais. O laço executa serialmente a ordem recebida. `S:176-254`.

Uma interrupção depois de concluídas as anteriores preserva seus carimbos, pois cada conclusão é atômica e individual. Se a interrupção ocorrer antes, inexiste garantia de que todas amanheçam medidas. `P:1257-1283`.

Há ainda uma limitação de alcance. Em 22/12, com a corrente em 01/2027, a anterior é 12/2026. A competência 11/2026 ainda pendente de TXT fica fora dessa seleção. `app/docs/CORTES.md:947`, `app/ponto/janelas.py:78`.

## 4. Validade do carimbo durante o dia

**O carimbo verde da manhã continua formalmente válido até a meia-noite, mesmo que seus insumos tenham mudado.** O leitor verifica dia, tripla, tentativa e resultado. `P:1382-1407`. [nao verificado]

| Evento | Consequência |
|---|---|
| Virada do dia | Expira a medição anterior. `P:1382-1385` |
| Novo pedido ou tentativa vigente | O verde anterior perde a autoridade. `P:1095-1123,1390-1398` | [nao verificado]
| Batida registrada ou excluída | Aciona recálculo por evento. Invalidação geral do carimbo ausente no caminho localizado. `app/ponto/registro_batida.py:267-276,446` |
| Decisão de HE | Aciona recálculo por evento e pode liberar colaborador depois da conferência. `app/ponto/portas/he.py:250`, `P:533` |
| Recálculo | Pode alterar a lavratura usada na comparação. A porta continua julgando a fotografia diária. `app/ponto/services/fechamento.py:2228`, `P:1382-1407` |
| Restauração de par-relâmpago | Invalidação explícita. Reabre a tentativa, encerra a antiga em curso e dispara medição após o commit. `app/ponto/services/par_relampago_na_lista.py:434-453,506` |
| Deploy | Carimbo concluído segue elegível pela regra diária. Um processo morto pode produzir FALHA enquanto em curso. `P:1313-1329,1382-1407`, `bin/deploy.sh:103-117` |

A lacuna de invalidar a foto após mudança no mesmo dia já possui registro próprio, PORTA-EXPORT-FOTO-NAO-INVALIDA. `app/docs/BACKLOG.md:2539`.

Portanto, a parte (1) cumpre o objetivo de antecipar a medição quando esta termina e permanece válida pelo contrato atual. A atualidade dos números no instante do clique permanece sujeita à lacuna registrada. `P:1448-1462`, `app/docs/BACKLOG.md:2539`.

## 5. Item (2) — Uma execução por competência

**A interface disponível de `medir` não permite fornecer o resultado compartilhado.** O comando chama `medir(emp, mes, ano)`, que internamente executa o contador integral. `S:254`, `P:374,693`.

A mudança limpa requer uma entrada explícita para compartilhar a medição ou outra composição da autoridade existente. Isso alcança `porta_export.py` e, consequentemente, espera o grupo (b). `app/docs/CORTES.md:1012`.

Existem duas dificuldades para preservar o veredito literal.

1. **Instante.** Cada chamada de `medir` captura seu próprio `agora`, empregado no espelho e no cartão x TXT. Compartilhar um resultado entre chamadas altera o instante observado pelas empresas posteriores. `P:379,540,547,693`.
2. **Falhas transitórias.** Hoje, uma empresa pode receber `None` no contador e a seguinte obter zero. O código transforma `None` em FALHOU e segue para a próxima empresa. Compartilhar a primeira resposta propagaria a falha. Compartilhar zero poderia suprimir uma falha que hoje apareceria depois. `P:691-713,779-780,1243-1246`, `S:271-274`.

A agregação atual usa especificamente o **maior** valor observado para cada competência, contemplando variação entre instantes. Uma execução única só garante igualdade entre os consumidores do resultado compartilhado. A equivalência com as várias observações atuais permanece por demonstrar. `S:285-291`.

O corte precisa definir o instante da rodada e a política de falha compartilhada antes da construção. `app/docs/CORTES.md:1011,1013`.

## 6. Corredor da manhã

Há três divergências entre a pergunta e a cópia.

- O selo é o **último elo** da corrente declarada. `app/config/crons.py:1933-1936`.
- A duração gravada é **934 s**, em arquivo datado de 12/12. O valor de 1170 s está [nao verificado]. `app/config/crons_duracao.json:87,127`.
- O orçamento regula o prazo para aguardar o carimbo do gatilho. O executor chama `cron_run.sh`, cujo comando roda diretamente. Timeout próprio de 1170 s está [nao verificado]. `app/config/orcamento_cron.py:45-50`, `bin/encadeado.sh:89-108`, `bin/cron_run.sh:11`.

### Orçamento calculado pela cópia

Cálculo estático com a última empresa do cartório às 07:22, duração de 87 s, folga de 300 s e soma dos elos declarados. `app/config/crons.py:671`, `app/config/crons_duracao.json:66`, `app/config/orcamento_cron.py:8,32-50`.

| Elo ou marco | Duração orçada | Término orçado |
|---|---:|---:|
| Último cartório + folga | 387 s | 07:28:27 |
| `lavrar_he_pendente` | 3284 s | 08:27:20 |
| `vigiar_fio_morto` | 375 s | 08:38:33 |
| `vigia_pareador_celula` | 30 s | 08:40:45 |
| `lavrar_cxr_do_motor` | 1053 s | 08:58:18 |
| `selo_leitores_no_mesmo_numero` | 934 s | 09:13:52 |
| Selo com acréscimo integral de 21 min | 2194 s | **09:34:52** |

Fontes dos elos e durações: `app/config/crons.py:1647-1936`, `app/config/crons_duracao.json:9-123`.

**Resultado:** o acréscimo excede em 1260 s o orçamento atual do próprio selo. Elos posteriores afetados diretamente pelo encadeamento são zero. A sobreposição com os disparos de 09:05 e, nas segundas-feiras, 09:06 já aparece no orçamento original. `app/config/crons.py:698,795`.

O contrato que exige o término de `vigiar_fio_morto` antes do placar das 08:40 permanece satisfeito se o aumento ocorrer somente no selo final. O teste geral de sobreposição examina disparos de horário fixo. `app/chamados/tests/test_contract_crons.py:324-374`, `app/config/orcamento_cron.py:67-81`.

A referência à corrente das 06:28 está no aval anterior, mas a declaração viva é 06:27, 07:10 e 07:22. `app/docs/CORTES.md:947`, `app/config/crons.py:671`.

Trava de 05:20 a 07:30 [nao verificado]. A guarda de horário localizada para Codex é de 06:00 a 07:30. `bin/codex_pergunta.sh:777`.

O custo real após o cb1, a economia da parte (2) e a contenda efetiva do corredor estão [nao verificado].

## 7. Censo para o brief e RED

### Leitores e escritores

| Parte | Sítio | Papel |
|---|---|---|
| 1 | `S:77-91` | Seleção dos alvos |
| 1 | `app/folha/export.py:668` | Juiz de TXT vigente |
| 1 | `app/ponto/janelas.py:72-84` | Juiz das janelas |
| 1 | `P:1095,1206,1257` | Escritores da tentativa |
| 1 | `P:784` | Escritor do carimbo |
| 1 | `S:31-61` | Escrita do retrato de HE, protegida pelo K6 |
| 1 | `P:824,1367,1448` | Leitores da porta |
| 1 | `app/folha/views.py:161,323,395` | Consumidores da tela e do clique |
| 1 | `bin/cron_run.sh:13,25` | Escritores da duração e conclusão do cron |
| 1 | `app/core/recusa_critica.py:133`, `bin/recusa_estado.py:60` | Leitores das falhas da porta |
| 2 | `P:374,693,779` | Medição e composição do resultado |
| 2 | `app/relatorios/management/commands/cartao_x_txt_divergentes.py:26-76` | Contador da competência |
| 2 | `app/folha/export.py:879` | Classificação da elegibilidade |
| 2 | `app/relatorios/pdf_espelho.py:314` | Leitor do cartão |
| 2 | `app/relatorios/cartao_pela_celula.py:207` | Comparador |
| 2 | `bin/placar_code.sh:330` | Consumidor independente do contador |

### Casos RED

**`test_porta_sem_beco_cron.py:24-35`**

- Preservar um único elo, universo por `em_rollout`, estágio e dependências.
- Estender o teste de seleção efetiva em `app/folha/tests/test_porta_sem_beco.py:292` para anterior sem TXT, anterior com TXT vigente, TXT invalidado, virada de ano, cortes diferentes e empresa fora do rollout.
- Provar todas as anteriores concluídas antes da primeira corrente e preservação após interrupção.

**`test_selo_leitores_no_mesmo_numero.py:171-241`**

- Duas competências para a mesma empresa, soma das falhas próprias e contagem única das falhas de cada competência.
- Compartilhada em uma competência e medida na outra.
- Resultado zero, divergente e `None`, inclusive quando o resultado muda entre duas observações da mesma competência.
- Contagem das chamadas reais e prova da política temporal autorizada. O dublê atual devolve resultados por empresa, em `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:130`.

**`test_contract_crons.py:324-374`**

- Orçamento real do corredor com as duas competências.
- Preservação dos prazos existentes e comprovação da conclusão do selo dentro do orçamento medido.

**`test_porta_do_export.py:581-627`**

- Dois carimbos válidos coexistentes em uma empresa.
- Carimbo ausente, de ontem, de outra competência ou com medição falha continua recusando o TXT.
- A view continua conferindo antes de montar o TXT.
- A medição mantém sua autoridade única.

Execução dos testes, tempo antes/depois do clique e prova em sombra [nao verificado]. [nao verificado]

**Parecer final:** cabe na obra de origem. A abertura técnica fica pendente da confirmação do corredor e da resolução da equivalência temporal do item (2). O item (1) tem autoridades suficientes para um brief próprio, sujeito ao custo medido antes da construção. `app/docs/BACKLOG.md:2541`, `app/docs/CORTES.md:1012-1016`.

## 22/12 02:12 · sessao 35127ec9d5c7 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: resolver a geradora nula pelo vínculo do dia | onde: app/ponto/motor_calculo_v2.py:1188

### 1. Bloqueios anteriores

- **Segunda releitura — curado.** O trabalhado original é guardado antes da primeira reescrita e reutilizado nas seguintes. `app/ponto/calculador/periodo.py:635-639,833`.
- **Cauda — curado.** A exclusão foi retirada. O dia medido do col255, com dedução de 60, passa a ter teto `max(0, 720 − 60 − 683,62) = 0`. `x_4_correcao.md:4`, `app/ponto/motor_calculo_v2.py:1400`.
- **Geradora nula — parcialmente curado.** A célula é aceita, mas ainda falta garantir a identidade do vínculo usado na dedução. `app/ponto/motor_calculo_v2.py:1181-1196`.

### 2. Cauda e janela

Todas as exclusões do aval continuam protegidas.

| Exclusão | Guarda |
|---|---|
| Pausa fixa | `app/ponto/motor_calculo_v2.py:1187,1193` |
| Sem batida descontada | `app/ponto/motor_calculo_v2.py:1164,1168,1176` |
| Aberto | `app/ponto/motor_calculo_v2.py:1165,1174` |
| Dois turnos | `app/ponto/motor_calculo_v2.py:1161,1171` |
| Previsto até 240 min | `app/ponto/motor_calculo_v2.py:1161` |
| Folga ou feriado | `app/ponto/motor_calculo_v2.py:1165,1179,1189` |

**Exemplo diurno**, calculado estaticamente. Comercial 08–17, duração cadastrada de 60 minutos, janela de saída ativa sem autorização. Batidas 08:40 / 12:00 / 13:00 / 17:20.

- Saída efetiva às 17:00, com 20 minutos fora da janela. `app/ponto/motor_calculo_v2.py:2017`.
- Trabalhado = 500 − 60 = 440 minutos. `app/ponto/motor_calculo_v2.py:3650,3675,3689`.
- Teto = 540 − 60 − (440 + 20) = **20 minutos de 8069**. `app/ponto/motor_calculo_v2.py:3692,1398-1400`.

A conta segue correta. Os campos da base de HE ficam nulos nesse recorte diurno. `app/ponto/motor_calculo_v2.py:2056-2061`.

### 3. Bloqueio — identidade do vínculo

`self._ec` recebe diretamente o vínculo da fatia. O fechamento só preenche `_dono_do_dia` para células com geradora identificada. Na ausência de dias julgados, a fatia pode abranger toda a vigência, inclusive uma sobreposição. `app/ponto/motor_calculo_v2.py:2695`, `app/ponto/services/fechamento.py:237-241,330-332,413-418`.

**Contraexemplo estático:**

- Vínculo A, encerrado em 12/12, duração 90.
- Vínculo B, ativo desde 10/12, duração 60.
- Célula de 11/12 com geradora nula e DNA livre. O juiz escolhe B. `app/escala/alimentacao.py:297-298`.
- Se A apurar esse dia, com cadastro 08–17 e batidas 08:30 / 12:00 / 12:40 / 17:00, o teto usará a duração de A. Resultado **0**, quando deveria ser **10**. `app/ponto/motor_calculo_v2.py:1196,1400`.

O erro alcança a soma financeira do fechamento. `app/ponto/motor_calculo_v2.py:376-377`, `app/ponto/services/fechamento.py:1268`. Ocorrência nas competências medidas [nao verificado].

### 4. Fila — vida útil do atributo

`_trabalhado_teto_motor` sobrevive ao `deepcopy`. O `dataclasses.replace` aplicado ao próprio período perde o atributo dinâmico. Se o mesmo objeto receber novo trabalhado, o `hasattr` conserva o valor antigo. `app/ponto/motor_calculo_v2.py:207-274`, `app/ponto/calculador/periodo.py:637-639`.

O recálculo mensal normal cria períodos novos. `app/ponto/motor_calculo_v2.py:2655,3178,3637`. Reaproveitamento de período relido no motor [nao verificado].

### 5. Testes novos [nao verificado]

Os esperados são independentes do resultado calculado.

- Cauda batida, molde medido e cauda sem pausa esperam respectivamente 20, 0 e 20. `app/ponto/tests/test_teto_pausa_batida.py:355-375`.
- Segunda releitura exige 330 nas duas passagens. `app/ponto/tests/test_teto_pausa_batida.py:189-194,264-269`.
- Geradora nula exige 10 e geradora diferente exige 30. O primeiro teste entrega ao juiz somente um candidato, deixando o bloqueio acima descoberto. `app/ponto/tests/test_teto_pausa_batida.py:449-467`.

Confirmação integrada do PRONTO de 9 pessoas e 58 dias [nao verificado].

_6382 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
