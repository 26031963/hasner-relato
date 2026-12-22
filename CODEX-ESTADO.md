# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 03:28** · publicado em **22/12/2026 03:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 22/12 02:07 · sessao f81608269de5 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, rodar suite Django e DIFF 11/12 na sombra, depois opus final | onde: app/ponto/motor_calculo_v2.py:1153

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:1153 e app/ponto/calculador/periodo.py:630, testemunha=app/escala/alimentacao.py:282 e app/ponto/juiz_batida.py:153, RED=app/ponto/tests/test_teto_pausa_batida.py:264,355,363,449, quem-mais-le=app/ponto/calculador/regras.py:235 e app/ponto/calculador/alimentacao.py:332, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)

## 1. Cura

- **D1 — Cauda.** Retiradas as duas guardas de cauda. A elegibilidade continua exigindo pausa batida e descontada. `app/ponto/motor_calculo_v2.py:1162`.
- **D2 — Geradora.** A geradora nula aceita o vínculo vigente recebido pelo motor. A geradora preenchida e diferente continua recusada. O teste consulta o juiz existente para resolver o vínculo vigente. `app/ponto/motor_calculo_v2.py:1188`, `app/ponto/tests/test_teto_pausa_batida.py:449`.
- **D3 — Releitura.** O trabalhado original fica guardado no período antes da primeira reescrita. As releituras seguintes usam esse valor no teto. `app/ponto/calculador/periodo.py:634,833`.

## 2. RED primeiro e resultado posterior

Valores em minutos, medidos em memória pelas funções reais de cálculo.

T = `app/ponto/tests/test_teto_pausa_batida.py`.

| Caso | Antes | Depois | Dedução | Teste | [nao verificado]
|---|---:|---:|---:|---|
| Cauda batida, 19:40–07:20 | 40 | 20 | 60 | T:355 |
| Molde medido, 19:29–07:54 | 29 | 0 | 60 | T:363 |
| Cauda sem pausa batida, com atraso | 20 | 20 | 0 | T:370 |
| Geradora nula | 30 | 10 | 60 | T:449 |
| Geradora de outro vínculo | 30 | 30 | 0 | T:463 |
| Caso 14, segunda releitura | 390 | 330 | 0 | T:264 |

No caso 14, ambas as releituras passaram a devolver 330. T:189,264.

### Rubricas dos dias de cauda

Valores iguais antes e depois da correção, na base da cópia e no ensaio com as três portas. T:195.

| Caso | 0243 | 0025 | HE |
|---|---:|---:|---:|
| Cauda batida | 0 | 411,428571 | 0 |
| Molde medido, CCT | 0 | 359 | 0 |
| Cauda sem pausa batida | 60 | 480 | 0 |

Identidade com a main de produção [nao verificado].

## 3. Mutantes

Todos os mutantes abaixo produziram falhas numéricas no ensaio em memória.

| Mutante | Teste que morde | Mutado → esperado | [nao verificado]
|---|---|---|
| Repor as duas exclusões de cauda no motor:1162 | T:355 e :363 | 40 → 20 e 29 → 0 |
| Exigir geradora igual a `ec.pk` no motor:1188 | T:449 | 30 → 10 |
| Aceitar geradora de outro vínculo no motor:1188 | T:463 | 10 → 30 |
| Ler `p.minutos_trabalhados` reescrito em periodo.py:639 | T:264 | 390 → 330 |
| Retirar as exigências de desconto positivo e de intervalos reconhecidos no motor:1162 | T:370 | 0 → 20 |

Mutantes executados em memória. Certificação RED-CERTO pelo Code [nao verificado].

## 4. Execução

- **89 testes verdes em memória**, sendo 14 do predicado, quatro da matriz focal e 71 unidades ou selos anteriores. A matriz focal recebeu objetos sintéticos no lugar do cadastro ORM e executou o cálculo real do período, `rubricas_por_dia` e `reler`. T:152,390. [nao verificado]
- AST dos três arquivos e `git diff --check` sem erros. Confirmada identidade textual do motor fora de `_pausa_duracao_para_teto`. `app/ponto/motor_calculo_v2.py:1153`.
- Runner Django tentado antes e depois da cura. Falhou no import de `django.core`, antes da coleta dos testes. `app/manage.py:11`.

A suíte Django, a contagem de queries, a execução mensal integrada e o portão das competências 11/12 permanecem [nao verificado]. [nao verificado]

## 5. Escopo da entrega

Somente os três arquivos autorizados foram editados.

- `app/ponto/motor_calculo_v2.py:1153`
- `app/ponto/calculador/periodo.py:630`
- `app/ponto/tests/test_teto_pausa_batida.py:152`

PROCUREI: `_pausa_duracao_para_teto`, `_pontas_parcial`, `vinculo_do_dia`, `_trab_teto_motor` e os leitores da dedução.

OMITI: execução integrada por indisponibilidade de Django e DIFF por ausência de acesso autorizado ao banco [nao verificado].

ATALHO: nenhum na cura. Medições locais com infraestrutura substituída em memória, sujeitas à certificação do Code e do opus.

## 22/12 02:05 · sessao d202e2a51cf2 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: substituir o lançador atual por x_6 | onde: x_6_lancador_novo.sh.txt:7,13,18,36 [nao verificado]

- **Carga — resolvido.** A autorização e o registro usam a mesma leitura de `CARGA`, feita depois da aquisição da trava. `x_4_vm_so_minha.sh.txt:11-15; x_6_lancador_novo.sh.txt:13,18`
- **Encerramento — resolvido.** O trap antecede a remoção do `r.rc`. Somente a gravação bem-sucedida do novo veredito ativa `FEITO=1`. Saídas interceptadas sem veredito gravam rc 9. `x_6_lancador_novo.sh.txt:7,36`
- **Regressões — nenhuma identificada.** Identidade da árvore, classificação dos retornos, terceira queda por selo, espera e exigência do marcador verde continuam corretas. `x_6_lancador_novo.sh.txt:18-36` [nao verificado]

Execução em produção, exclusividade entre relances, RELATO, PAREI ! e pouso [nao verificado]. [nao verificado]

## 22/12 02:03 · sessao 3a80615854de · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: vermelho | proximo: usar a mesma leitura de carga para autorizar e registrar a largada, e fechar a abertura do r.rc | onde: x_6_lancador_novo.sh.txt:6-7,13,18

**1. Desvios de x_8, seção 2**

- **Carga na largada — pendente.** `vazia` lê `/proc/loadavg` pelo `awk`; `bateria` faz outra leitura pelo `cut`. A primeira pode autorizar carga abaixo de 5 e a segunda registrar carga igual ou superior a 5. `x_6_lancador_novo.sh.txt:13,18`
- **Identidade da árvore — resolvido.** `igual` é chamado antes de cada rodada e retorna 70 se a conferência falhar. `x_6_lancador_novo.sh.txt:9,18,35`
- **RELATO e PAREI ! — conduta.** Os registros necessários são produzidos pelo lançador. Cumprimento pela sessão [nao verificado]. `x_6_lancador_novo.sh.txt:31-36`
- **Exclusividade entre relances — conduta.** Cumprimento pela sessão [nao verificado]. `x_4_vm_so_minha.sh.txt:19; x_1_aval.txt:6`
- **Demais itens — verdes.** Classificação dos tempos, parada por mktemp, rc 1 e terceira queda do mesmo selo preservadas. `x_6_lancador_novo.sh.txt:28-32; bin/suite_impacto_host.sh:37-60`

**2. Segurança do encerramento**

- **Verde falso dos selos:** nenhum caminho novo identificado. O marcador verde e a identidade final continuam exigidos. `x_6_lancador_novo.sh.txt:35-36` [nao verificado]
- **Laço sem espera:** nenhum identificado. As esperas de 10 s permanecem. A espera indefinida pela VM é autorizada. `x_6_lancador_novo.sh.txt:21-23; x_1_aval.txt:3`
- **Saída sem r.rc:** o `cd` agora está protegido. Ainda existe uma janela entre mover o veredito antigo e instalar o trap. Se o `mv` falhar, o trap também pode aceitar o veredito antigo. `x_6_lancador_novo.sh.txt:6-8`

Execução efetiva e pouso [nao verificado]. [nao verificado]

## 22/12 02:02 · sessao 5cd3aa89631a · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o registro da largada e da parada, garantir a exclusividade entre relances e reconferir | onde: x_6_lancador_novo.sh.txt:21

## 1. Aval V2 — verde [nao verificado]

- Resolve a abertura do tempo 3 na segunda queda. `x_1_aval.txt:6; app/docs/PROMPTS.md:4199`
- Resolve o aceite dos tempos censurados, autorizando expressamente o teto atingido como medida. `x_1_aval.txt:5`
- Nenhuma contradição identificada com as leis consultadas. O corte literal autoriza as duas emendas, preservando as demais restrições. `CLAUDE.md:207-211; app/docs/LEIS.md:62,140; app/docs/CORTES.md:778,943,948`

## 2. Cumprimento pelo lançador

| Exigência | Conferência |
|---|---|
| Relançar selo que atingiu o teto | Verde. `x_6_lancador_novo.sh.txt:25-30` | [nao verificado]
| Relançar MUNDO que esgotou o teto | Verde. `x_6_lancador_novo.sh.txt:25-30` | [nao verificado]
| mktemp para | Verde. `bin/suite_impacto_host.sh:41-43,379; x_6_lancador_novo.sh.txt:25-26` |
| Conferir VM depois da trava | Verde. `x_4_vm_so_minha.sh.txt:11-15; x_6_lancador_novo.sh.txt:11,15` | [nao verificado]
| rc 1 para | Verde. `x_6_lancador_novo.sh.txt:26` | [nao verificado]
| Terceira queda do mesmo selo para | Verde. Contador por selo. `x_6_lancador_novo.sh.txt:28-29` | [nao verificado]
| Registro das três quedas | Parcial. A carga registrada é coletada antes da conferência efetiva da largada. `x_4_vm_so_minha.sh.txt:14-15; x_6_lancador_novo.sh.txt:15,21,28` |
| Tetos, selos e arquivos de bin/ preservados | O lançador não contém alterações nesses arquivos. A identidade da árvore é conferida somente no fim. `x_6_lancador_novo.sh.txt:7,15,32; bin/suite_impacto_host.sh:18-26` |

**Desvios restantes:**

- O `PAREI !` e a linha por relance no RELATO não são produzidos pelo lançador. Ele grava `queda_$k.rc`, `rodadas.txt` e `r.rc`. A integração externa permanece [nao verificado]. `x_1_aval.txt:5,8; x_6_lancador_novo.sh.txt:23,29-33`
- O porteiro libera a trava entre rodadas. A proibição de novas largadas nesse intervalo depende da sessão. Seu cumprimento permanece [nao verificado]. `x_1_aval.txt:6; x_4_vm_so_minha.sh.txt:5,19; x_6_lancador_novo.sh.txt:17-19`

## 3. Segurança do encerramento

- **Relançar para sempre:** com identidade correta do selo e universo fixo, a terceira queda limita os relances. Entretanto, a espera pelas condições de largada e os retornos 75 podem se repetir indefinidamente. `x_6_lancador_novo.sh.txt:17-20,28-29`
- **Sair sem `r.rc`:** pode. O `cd` falho encerra antes da instalação do trap. O trap também aceita um `r.rc` anterior. `x_6_lancador_novo.sh.txt:5-6`
- **Dar `rc=0` no novo `r.rc` sem `SELOS HOST: N verde`:** não, pelo caminho normal. A ausência do marcador converte zero em 72. `x_6_lancador_novo.sh.txt:32-33` [nao verificado]

Execução efetiva da host_cb1c e pouso [nao verificado]. [nao verificado]

## 22/12 01:59 · sessao 9bcf9a0a8ace · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: retirar as duas guardas de cauda e ajustar o teste antes do portao (4) | onde: app/ponto/motor_calculo_v2.py:1167-1168

1. **Sim, contradiz x_1.** O item (1) autoriza toda pausa por duração batida e descontada. O item (2) não exclui cauda. Pelo dado de x_7, a exclusão deixaria col255 com 29,28 minutos indevidos, reduzindo o alcance para 8 pessoas e 57 dias, descumprindo o PRONTO. Retirá-la restaura o alcance original do `!`. `app/docs/CORTES.md:951-955,962`, `x_7_correcao_da_cauda.md:4`.

2. **Sim, a conta é 20 minutos.** A saída efetiva inclui a cauda, `_liq` mede o par integral e `intra_real` é subtraída antes de gravar `minutos_trabalhados`. `app/ponto/motor_calculo_v2.py:2013-2015,3187-3231`.

   - Previsto líquido = 720 − 60 = 660.
   - Trabalhado líquido = 700 − 60 = 640.
   - Teto = 660 − 640 = **20 minutos**. `app/docs/LEIS.md:82,113,117`.

   Nenhuma geometria elegível produz perdão indevido por causa da cauda. O déficit legal é a obrigação contratual líquida menos o trabalho real líquido, inclusive a cauda. A lei de 01/10 determina expressamente essa base. `app/docs/PROMPTS.md:14`, `app/ponto/motor_calculo_v2.py:1388-1406`.

   O teste existente dessa geometria exige 40 minutos e dedução zero. Deve passar a exigir 20 minutos e dedução 60. `app/ponto/tests/test_teto_pausa_batida.py:351-356`.

3. **Sim, basta a guarda `intra_descontada > 0`**, considerando os quatro dias com pausa batida zero informados em x_7. O campo nasce zerado e recebe a soma da pausa descontada. A pré-assinalação também possui guarda própria de exclusão. `app/ponto/motor_calculo_v2.py:263-267,1162-1166,3217-3218,3674-3675`. Os carimbos individuais dos quatro dias estão [nao verificado].

4. **Cabe na mesma volta, sem texto novo do Ronald.** A LEI-AKITA 6 manda curar o bug provado no caminho. A LEI-AKITA 9 exige o alcance literal do aval, e o PRINCIPIO bloqueia PRONTO descumprido. `CLAUDE.md:24-25,31-32,162-165`. A correção antecede o portão (4), cuja execução está [nao verificado]. Se o DIFF ultrapassar o universo autorizado, vale a parada sem segunda volta. `app/docs/CORTES.md:957,961`.

## 22/12 01:57 · sessao 9556e6933e65 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: restringir a releitura e corrigir as guardas excedentes do predicado | onde: app/ponto/calculador/periodo.py:633

## 1. Bloqueios

**B1 — O predicado exclui dias elegíveis por exigir condições cadastrais adicionais.**

O exemplo mais forte é a exigência de `cel.escala_geradora_id == ec.pk`. A célula admite geradora nula, e o juiz do vínculo expressamente resolve essa situação pelo vínculo vigente. Portanto, pode existir célula, vínculo válido, cadastro conhecido e pausa batida descontada, mesmo com geradora nula. A cura devolveria zero de dedução. `app/ponto/motor_calculo_v2.py:1188-1190`, `app/escala/models.py:1850-1854`, `app/escala/alimentacao.py:282-299`.

Contraexemplo sintético — comercial 08–17, duração 60, batidas 08:30 / 12:00 / 12:40 / 17:00, célula com DNA livre e vínculo vigente, geradora nula. A regra manda 10 minutos de 8069. A guarda adicional conserva 30. `app/ponto/tests/test_teto_pausa_batida.py:212-214`, `app/ponto/motor_calculo_v2.py:1188-1190`. Ocorrência em produção [nao verificado].

**B2 — A mudança em `reler` alcança indiscriminadamente períodos julgados pelo motor.**

O cálculo captura o trabalhado original de qualquer período com `_pontas_parcial`. Esse carimbo é escrito pelo teto para todos os períodos normais que ele percorreu, inclusive os excluídos desta cura. `app/ponto/calculador/periodo.py:633-634`, `app/ponto/motor_calculo_v2.py:1419-1422`.

Contraexemplo fora dos 33 casos:

- Cadastro 12x36, 07–19, pausa fixa 12–13.
- Batidas 09:20 / 12:00 / 13:00 / 15:00.
- Previsto 660, trabalhado original 340, pausa descontada pelo motor zero, pois o turno durou menos de 360 minutos.
- Releitura desconta 60 e obtém 280 trabalhados. Teto anterior da releitura = 380. Teto novo = 320. A diferença é de 60 minutos, em dia excluído da BATIDA.

Conta estática pela geometria correspondente ao caso 14. `app/ponto/motor_calculo_v2.py:3210-3235`, `app/ponto/calculador/periodo.py:756-784`, `app/ponto/calculador/periodo.py:828`. Execução [nao verificado].

A paridade literal dos 33 casos fundamenta levar os 330 do motor ao leitor no caso 14. O aval contém autorização específica para o O73 no caso 22. A substituição geral da base de trabalhado excede esse alcance, considerando x_3 itens 1 e 3 e x_7 D4. `app/ponto/calculador/periodo.py:633-634`, `app/docs/CORTES.md:955-957`.

Há ainda uma consequência na segunda releitura do próprio caso 14. A primeira usa os 330 originais e reescreve o trabalhado para 270. A segunda captura esses 270 como se fossem o trabalhado original, podendo voltar aos 390 de pontualidade. `app/ponto/calculador/periodo.py:633-634`, `:779-784`, `:828`. Execução [nao verificado].

## 2. Matriz A — casos 1 a 33

**T** = `app/ponto/tests/test_teto_pausa_batida.py`. Todos os valores abaixo são minutos de 8069, conforme x_6 A e a correção x_3 item 1.

| Caso | Cadastro | Batidas E/S | Regra corrigida / teste | Prova | [nao verificado]
|---:|---|---|---:|---|
| 1 | Comercial 08–17, duração 60 | 08:30, 12, 12:40, 17 | 10 / 10 | T:212 |
| 2 | Comercial 08–17, duração 60 | 07:40, 12, 13, 16:40 | 0 / 0 | T:216 |
| 3 | Comercial 08–17, fixa 12–13 | 07:40, 12, 13, 16:40 | 0 / 0 | T:220 |
| 4 | Comercial 08–17, duração 60 | 08:30, 12, 12:50, 17 | 20 / 20 | T:224 |
| 5 | Comercial 08–17, duração 60 | 08, 12, 13:30, 17 | 0 / 0 | T:228 |
| 6 | Comercial 08–17, duração 60 | 08:30, 11, 11:30, 14, 14:30, 17:30 | 0 / 0 | T:232 |
| 7 | Comercial 08–19, duas fixas | 08, 12, 13, 16, 16:15, 19 | 0 / 0 | T:236 |
| 8 | 12x36 07–19, duração 60 | 07:30, 11:30, 12:30, 19:30 | 0 / 0 | T:240 |
| 9 | 12x36 07–19, duração 60 | 07:20, 12, 13, 19 | 20 / 20 | T:244 |
| 10 | 12x36 19–07, fixa 01–02 | 19:20, 01, 02, 07 | 20 / 20 | T:247 |
| 11 | 12x36 19–07, duração 60, CCT | 19:30, 23:30, 00:30, 07:30 | 0 / 0 | T:250 |
| 12 | 12x36 07–19, duração 60 | 07, 11, 11:49, 19 | 0 / 0 | T:254 |
| 13 | 6x1 07–13, duração 15 | 07:20, 10, 10:15, 13 | 20 / 20 | T:257 |
| 14 | 12x36 07–19, fixa 12–13 | 09:30, 12, 13, 15 | 330 / 330 | T:261 |
| 15 | 12x36 07–19, fixa pré-assinalada 11–12 | 07:30, 19 | 30 / 30 | T:267 |
| 16 | 12x36 07–19, fixa 11–12, indenizável | 07, 19 | 0 / 0 | T:270 |
| 17 | 12x36 07–19, duração 60, marcada | 07:30, 19 | 30 / 30 | T:273 |
| 18 | 6x1 sábado 07–11, duração padrão 60 | 07, 10:40 | 20 / 20 | T:277 |
| 19 | 12x36 07–19, duração 60 | 07, 11 | 480 / 480 | T:281 |
| 20 | 6x1 07–13, duração 15 | 07, 13 | 0 / 0 | T:285 |
| 21 | 12x36 07–19, duração 60, aberto | 07, 11, 12 | 0 / 0 | T:290 |
| 22 | 12x36 07–19, duração 60, dois turnos | 07, 08, 18, 19 | 0 / 0 | T:293 |
| 23 | 12x36 07–19, duração 60 | 07, 12, 12:02, 19 | 0 / 0 | T:297 |
| 24 | 12x36, fixa 11–12, parcial 07–07:15 | 07:30, 19 | 15 / 15 | T:300 |
| 25 | 12x36 19–07, duração marcada, cauda | 19, 08 | 0 / 0 | T:304 |
| 26 | Comercial 08–17, fixa 12–13, FT | 08, 12, 13, 17 | 0 / 0 | T:307 |
| 27 | Comercial 08–17, fixa 12–13, feriado em FT | 08, 12, 13, 17 | 0 / 0 | T:311 |
| 28 | 12x36 07–19, fixa 12–13, feriado previsto | 07, 12, 13, 19 | 0 / 0 | T:315 |
| 29 | Comercial, fixa, CLT | 08:05, 12, 13, 16:55 | 0 / 0 | T:318 |
| 30 | Comercial, fixa, CCT | 08:10, 12, 13, 16:50 | 0 / 0 | T:321 |
| 31 | Comercial, fixa, CLT | 08:06, 12, 13, 16:55 | 0 / 0 | T:325 |
| 32 | 12x36 07–19, fixa, HE permitida | 07, 12, 13, 19:10 | 0 / 0 | T:329 |
| 33 | 12x36 07–19, fixa, HE permitida | 07, 12, 13, 19:11 | 0 / 0 | T:332 |

**Os 33 esperados coincidem com o gabarito corrigido.** As caracterizações de 14, 17, 19, 20 e 31 foram expressamente autorizadas por x_3 item 1. Nenhum esperado da tabela depende de calcular dinamicamente o resultado pelo código sob teste. T:152-209, T:212-334. [nao verificado]

Os seis REDs também exigem os valores corretos das outras rubricas.

| Caso | 0243 | 0025 | HE | Prova |
|---:|---:|---:|---:|---|
| 1 | 20 | 0 | 0 | T:213-214 |
| 2 | 0 | 0 | 0 | T:217-218 |
| 4 | 0 | 0 | 0 | T:225-226 |
| 6 | 0 | 0 | 0 | T:233-234 |
| 8 | 0 | 0 | 0 | T:241-242 |
| 11 | 0 | 360 | 0 | T:251-252 |

### Geometria

Nenhum horário de batida foi trocado em relação à tabela A. O teste 18 usa corretamente o override de sábado. O 11 cadastra a CCT e desativa a janela. T:54-100, T:250-252, T:277-279. [nao verificado]

A ata, entretanto, é montada manualmente por posição em todos os casos. Isso merece atenção especial no 14, que acende as pontas externas apesar das distâncias de 150 e 240 minutos dos marcos. A ata pode determinar o período quando todas as batidas estão explicadas. A equivalência com a ata produzida normalmente está [nao verificado]. T:111-134, `app/ponto/motor_calculo_v2.py:690-737`.

Nos casos 21, 26 e 27, o teste trata expressamente a ausência de rubrica do calculador e exige zero na pontualidade do motor e de `reler`. T:166-192. [nao verificado]

## 3. Predicado contra x_5 seção 3 e x_3 item 2

**M** = `app/ponto/motor_calculo_v2.py`.

| Condição autorizada | Implementação | Parecer |
|---|---|---|
| Previsto conhecido | M:1376-1378 | Confere |
| Previsto > 240 | M:1159 | Confere |
| Dia de trabalho | M:1189-1190 | Confere |
| Sem FT no dia | M:1159,1163,1242 | Confere |
| Sem feriado | M:1179 | Confere, com guarda adicional |
| Cadastro por duração | M:1188-1189 | Confere pelo DNA |
| Sem pausa fixa efetiva, inclusive override | M:1192 | Confere |
| Duração cadastrada pelo juiz | M:1195 | Confere |
| 0 < D < previsto | M:1200 | Confere |
| Exatamente um turno e um período correspondente | M:1159,1170-1176 | Confere |
| Período completo e encerrado | M:1163-1165,1174 | Confere |
| Sem pré-assinalação | M:1166 | Confere |
| Pausa reconhecida e desconto positivo correspondente | M:1162,1167,1176 | Confere |
| Ausência dos dois campos de cauda | M:1168-1169 | Confere |
| Independência da marca indenizável | M:1159-1200 | Confere |
| Dedução única, cadastrada | M:1379-1383,1399 | Confere |

**Nenhuma condição expressa do predicado está ausente.** Há três restrições adicionais de interesse material.

Todas as hipóteses abaixo usam o cadastro e as batidas do caso 1, cuja cura vale 30 → 10. T:212-214.

| Restrição adicional | Dia plausível excluído | Prova |
|---|---|---|
| Calendário precisa ser injetado | Motor com célula e vínculo alimentados, dia comum confirmado pelo juiz de feriado via fallback | M:903-906,1080-1091,1179 |
| `dna.marcos` precisa ser preenchido | Célula de trabalho com modo duração conhecido, marcos ausentes no DNA e horário disponível no vínculo | M:1188-1189, `app/escala/models.py:1245-1279` |
| Geradora precisa coincidir com `_ec.pk` | Célula com geradora nula e vínculo vigente resolvido pela autoridade existente | M:1189-1190, `app/escala/alimentacao.py:282-299` |

A restrição do calendário poupa consultas, conforme exigido pelo brief. O fechamento e o espelho normalmente alimentam os feriados. A disponibilidade desse insumo em todas as portas reais está [nao verificado]. `app/ponto/services/fechamento.py:973-987`, `app/ponto/services/espelho.py:1173-1191`.

A exigência de um modo de intervalo conhecido é legítima. O juiz já identifica DNA sem essa informação como cadastro de modo indeterminado. `app/ponto/juiz_batida.py:420-428`.

## 4. Escopo do `!` e mudanças no calculador

**Motor — confere o escopo textual do diff x_1.** Os sítios modificados estão no campo novo, no ajudante e no teto autorizado. M:270,1153-1200,1242-1243,1379-1383,1399-1412. Correspondência do histórico Git com a main [nao verificado].

**O73 — autorizado por x_3 item 3.** O calculador recebe o par final gravado pelo motor e evita reaplicar a parcial e o teto. `app/ponto/calculador/alimentacao.py:332-337`, `app/ponto/calculador/regras.py:235-237,290-302`.

A alteração alcança outros dias da mesma classe O73. Exemplo sintético: 12x36 07–19, duração 60, batidas 07 / 08 / 18 / 18:30, dois turnos fechados. Trabalhado 90. A conta anterior do calculador pode resultar em 630 de pontualidade. O O73 conserva somente os 30 da antecipada externa. M:3120-3144, `app/ponto/calculador/regras.py:289-302`. Execução [nao verificado].

Essa extensão é coerente com a autorização para consumir a decisão do O73. Seu impacto na lavratura do oráculo precisa integrar a comparação por dia, pois o fechamento escreve essa versão separadamente. `app/ponto/services/fechamento.py:1492-1532`. Impacto efetivo nos 95 dias excluídos [nao verificado].

**Trabalhado em `reler` — bloqueio B2.** A abrangência da modificação é maior que a necessária para transportar a dedução ou atender à exceção O73. O próprio módulo identifica `reler` como porta de ensaio. A extensão ainda compromete a capacidade de detectar divergências de releitura. `app/ponto/calculador/periodo.py:541-546,633-634,828`.

## 5. Censo dos campos e das tuplas

### Campos

| Campo | Leitores e escritores diretos localizados |
|---|---|
| `pausa_duracao_teto_min` | M:270,1380-1383; `app/ponto/calculador/alimentacao.py:337`; `app/ponto/calculador/regras.py:168,171,182,299`; T:204,381,424,483; `app/ponto/tests/test_fronteira_pontualidade_completa.py:85` |
| `_pontas_parcial` | M:1346,1422; `app/ponto/calculador/alimentacao.py:332`; `app/ponto/calculador/periodo.py:634`; `app/ponto/calculador/regras.py:167` |
| `minutos_trabalhados` para o novo teto da releitura | `app/ponto/calculador/periodo.py:633,779,828` |

### Tuplas de seis para oito posições

| Local | Operação |
|---|---|
| `app/ponto/calculador/alimentacao.py:335-337` | Constrói oito posições |
| `app/ponto/calculador/alimentacao.py:352` | Transporta o mapa |
| `app/ponto/calculador/alimentacao.py:619-620` | Preserva a cauda `*_p0[6:]` |
| `app/ponto/calculador/periodo.py:470` | Preserva a cauda `*_p0[6:]` |
| `app/ponto/calculador/periodo.py:610` | Recebe o mapa na releitura |
| `app/ponto/calculador/regras.py:237` | Desempacota seis posições e `*_decisao` |
| `app/ponto/calculador/regras.py:235-236,293` | Consulta a oitava posição e desempacota o par financeiro |
| `app/ponto/calculador/regras.py:299` | Consulta a sétima posição |
| `app/ponto/calculador/regras.py:988` | Encaminha a sequência ao juiz comum |
| `app/ponto/management/commands/diff_calculador.py:476-477` | Reconstrói a primeira tupla com seis posições |
| `app/ponto/management/commands/diff_calculador.py:488-499` | Lê por índices de 0 a 5 |
| `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:670-677` | Encaminha as tuplas ao calculador |
| `app/ponto/tests/test_o280_bateria_da_lei.py:3107` | Conta tuplas |
| T:181 | Encaminha as tuplas do turno aberto |

O único desempacotamento posicional integral localizado na busca foi o de `regras.py:237`, já adaptado para receber ambas as aridades. Cobertura de acessos indiretos por reflexão [nao verificado].

O crédito parcial continua consumindo o atraso efetivamente julgado e limita o abatimento ao próprio dia. `app/ponto/services/credito_parcial.py:80-101`. A composição preserva os objetos `PeriodoCalculo` por concatenação. `app/ponto/services/fechamento.py:120-123`.

## 6. Fila

1. **Diagnóstico perde o carimbo.** O `diff_calculador` remove as duas posições novas da primeira tupla. O número efetivamente comparado vem de `_rub_do_dia`. Atualizar a testemunha e a descrição de `do_dia`, ainda documentada com seis posições. `app/ponto/management/commands/diff_calculador.py:476-514`, `app/ponto/calculador/regras.py:716-718`.

2. **Prova da geometria.** A matriz usa atas construídas manualmente e exige geometria numérica explicitamente nos seis REDs. Nos demais casos, a certificação da geometria pela porta real e da declaração de supressão dos casos 16 e 20 permanece [nao verificado]. T:111-134, T:207-209, T:270, T:285.

3. **Duração histórica.** O DNA congela o modo e os marcos, enquanto a duração é lida do tipo de escala vivo. Uma divergência histórica permanece [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:105-112`, `app/ponto/juiz_batida.py:153-156`.

**Veredito:** os gabaritos e o sítio da cura conferem. Os dois bloqueios decorrem das exclusões adicionais do predicado e da ampliação do cálculo de pontualidade em `reler`. M:1179-1190, `app/ponto/calculador/periodo.py:633-634,828`.

RED, mutantes, execução Django, DIFF nas competências 11/12 e inclusão efetiva dos 58 dias [nao verificado].

## 22/12 01:55 · sessao bb557f703779 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: vermelho | proximo: resolver a abertura do tempo 3 na segunda queda e confirmar o aceite dos tempos censurados | onde: app/docs/PROMPTS.md:4199

**1. Referências do aval**

- REGRA-DO-TETO-CB1B confere literalmente. `app/docs/CORTES.md:947`
- Executor confere, incluindo os tetos de 300 e 420 s e o retorno 71 por estouro. `bin/suite_impacto_host.sh:19,26,51-52`
- CENSO-420-JA proíbe expressamente aumentar o teto e excepcionar rc 124. `app/docs/CORTES.md:942`
- SELOS-LENTOS-JA proíbe aumentar teto e retirar selo. A proibição específica da exceção de rc 124 consta no CENSO-420-JA. `app/docs/CORTES.md:777,942`

**2. Compatibilidade com as leis**

- SELOS-LENTOS-JA restringe o relance da n9. `app/docs/CORTES.md:777`
- CENSO-420-JA restringe o relance da volta_a16c e uma quarta cura do selo. Ambas as restrições têm escopo diferente da host_cb1c. `app/docs/CORTES.md:942`
- A alteração da repetição única pelo corte literal de Ronald é admitida. `CLAUDE.md:207-211`
- **Divergência:** PARALELO-ABRE-NO-COMBOIO libera o tempo 3 na segunda queda com VM vazia. Abrir LOTE, RESOLVER-F1, PIRAMIDE, O199 e TELA-DO-COLAB com agentes na VM pode impedir o próximo relance. É necessário compatibilizar essa abertura com a nova condição de parada. `app/docs/PROMPTS.md:4199; app/docs/RELATO.md:73-74,77,79-80; app/docs/CORTES.md:947,976`

**3. Classificação dos retornos 71**

| Caso | Relançar por tempo? |
|---|---|
| Selo atingiu o teto | Sim. `bin/suite_impacto_host.sh:49-52` |
| Leitura do MUNDO esgotou o teto | Sim, integra o orçamento temporal do selo. `bin/suite_impacto_host.sh:28-39` |
| mktemp falhou | Não. É falha de infraestrutura anterior à execução do selo. `bin/suite_impacto_host.sh:41-48` |

O lançador atual reconhece somente o primeiro caso. `x_3_lancador_atual.sh.txt:19`

**4. Encaixe**

É o lançador existente com a repetição emendada, dentro do escopo autorizado. `x_1_aval.txt:1-6; x_3_lancador_atual.sh.txt:13-21`

Há uma ressalva técnica. A carga abaixo de 5 é conferida antes do porteiro, que pode esperar pela trava. A condição precisa ser confirmada na largada efetiva de cada rodada. `x_3_lancador_atual.sh.txt:10,14-16; x_4_vm_so_minha.sh.txt:9-15`

**5. Três tempos medidos**

O executor prova o atingimento do teto, fornecendo um limite inferior (`>= teto`). O lançador mede a duração da rodada inteira. O tempo exato individual do selo morto permanece **[nao verificado]**. `bin/suite_impacto_host.sh:47-52; x_3_lancador_atual.sh.txt:15-17`

O aceite dos três limites inferiores como cumprimento literal do item 3 precisa ser confirmado. `x_1_aval.txt:5`

## 22/12 01:52 · sessao dc96c6cb8439 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda na sombra | onde: app/ponto/services/fechamento.py:1377

A sonda usa a frota do mensal existente, conforme x_3, e força a derivação corrente inclusive nas empresas guardadas. `app/ponto/models.py:490`, `app/ponto/services/fechamento.py:648-676`.

Convenções da contagem:

- `2.3-2.1`, `2.3-2.2` e `2.3-outros` identificam exclusivamente casos em que a atribuição da herança foi efetivamente executada. `app/ponto/motor_calculo_v2.py:2756`.
- `1.4` e `3.1` são populações sobrepostas. A segunda exige confirmação pelos marcos da célula. `app/ponto/motor_calculo_v2.py:631-669`.
- `6.1-6.2` usa o juiz de pontualidade que empresta o próprio teto do motor, com os marcos ancorados no dia julgado. `app/ponto/calculador/regras.py:90-130,177-291`.
- A competência segue a janela do fechamento apurado. O detalhe conserva as datas civis e os dias julgados. `app/ponto/services/fechamento.py:859-871`.

**Sonda integral, não executada.** Funcionamento em produção e correspondência dos números `colNN` com as PKs reais [nao verificado].

```python
import sys

sys.dont_write_bytecode = True

import io
import logging

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime, timedelta
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from core.feriados import feriados_do_colab
from escala.models import CelulaDia
from escala.servico_jornada import (
    escala_vigente,
    marcos_turno,
    turno_cruza_meia_noite,
)
from escala.utils import (
    intervalo_declarado_do_dia,
    minutos_previstos_do_dia,
)
from ponto.calculador.regras import pontualidade_do_dia
from ponto.juiz_batida import (
    intervalo_cadastrado,
    periodos_do_dia,
)
from ponto.models import FechamentoMensal
from ponto.motor_calculo_v2 import (
    MotorBase,
    MotorTurnoPartido,
    localizar,
)
from ponto.services import fechamento
from ponto.services.credito_parcial import (
    abater_no_proprio_dia,
    creditos_por_dia,
    parciais_com_ponta_por_dia,
)
from ponto.turnos import dia_das_batidas, turnos_do_colab


ANO = 2026
MESES = (11, 12)
AGORA = datetime.fromisoformat("2026-12-22T02:00:00-03:00")
DIA = timedelta(days=1)

FORMAS = (
    "1.4",
    "3.1",
    "2.3-2.1",
    "2.3-2.2",
    "2.3-outros",
    "5.2",
    "6.0",
    "6.1-6.2",
    "6.4",
    "sem_dia",
)


# Dado fornecido, x_1, secoes 0 e 4.
def chave_nominal(cid, data):
    return cid, date.fromisoformat(data)


NOMEADOS_21 = {
    chave_nominal(174, "2026-11-15"),
    chave_nominal(382, "2026-12-18"),
    chave_nominal(382, "2026-12-19"),
    chave_nominal(382, "2026-12-20"),
    chave_nominal(474, "2026-12-18"),
    chave_nominal(474, "2026-12-19"),
    chave_nominal(1069, "2026-12-09"),
    chave_nominal(1102, "2026-12-19"),
}

NOMEADOS_22 = {
    chave_nominal(922, "2026-10-26"),
    chave_nominal(922, "2026-10-28"),
    chave_nominal(922, "2026-12-16"),
    chave_nominal(627, "2026-12-18"),
    chave_nominal(220, "2026-12-20"),
}


class ErroSonda(RuntimeError):
    pass


def par(p):
    return localizar(p.entrada), localizar(p.saida)


def horas(e, s):
    return f"{e.isoformat()}/{s.isoformat()}"


def minuto(x):
    return localizar(x).replace(second=0, microsecond=0)


def numero(x):
    return f"{float(x):.2f}"


def trabalho(p):
    return float(p.minutos_trabalhados or 0)


def fechado(p):
    return (
        p.entrada is not None
        and p.saida is not None
        and localizar(p.saida) > localizar(p.entrada)
        and not p.turno_aberto
    )


def apurar(mes, cid):
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    pontualidade_original = MotorBase._julgar_pontualidade

    captura = {}
    contextos = {}
    batidas = {}
    julgados = set()
    partido_p1 = set()
    partido_intra = set()

    # Captura pelo mesmo portao do molde x_3.
    # app/ponto/services/fechamento.py:1377,2159
    def colher(objeto, retornar_objeto):
        frame = sys._getframe(1)

        if frame.f_code is recalcular.__code__:
            x = frame.f_locals

            if x.get("fechamento") is objeto:
                r = x["resultado"]
                publicados = [ [nao verificado]
                    (p, r.dia_da_jornada[id(p)])
                    for p in r.periodos + r.periodos_ft
                ]

                # Inclui os periodos do motor orfao efetivamente
                # aproveitados na soma do mensal.
                # fechamento.py:1034-1082
                if x["_dias_orfaos"]:
                    ro = x["_r_orfa"]
                    alvos = set(x["_dias_orfaos"])

                    publicados.extend( [nao verificado]
                        (p, localizar(p.entrada).date())
                        for p in ro.periodos + ro.periodos_ft
                        if localizar(p.entrada).date() in alvos
                    )

                captura.update(
                    colab=x["colab"],
                    janela=(x["_data_ini"], x["_data_fim"]),
                    publicados=publicados, [nao verificado]
                    normais={id(p) for p in r.periodos},
                    atrasos=dict(x["_atrasos_dia"]),
                    creditos=dict(x["_creditos_dia"]),
                    ausencias=dict(x["_dias_aus_inteira"]),
                )

                for b in x["batidas"]:
                    batidas[b.pk] = b

        return forma_original(objeto, retornar_objeto)

    # Registra que o periodo passou pela pontualidade objeto [nao verificado]
    # da construcao 7.
    # motor_calculo_v2.py:2330,3671,3936
    def colher_pontualidade(motor, periodo, entrada, saida, e):
        julgados.add(id(periodo))
        return pontualidade_original(
            motor, periodo, entrada, saida, e
        )

    codigo_base = MotorBase.calcular_mes.__code__
    codigo_partido = MotorTurnoPartido.calcular_mes.__code__

    # Observacao adicional da EXPRESSAO executada.
    # A atribuicao da heranca nao possui uma funcao propria.
    # motor_calculo_v2.py:2728,2756,2809,3354,3433
    def selecionar(frame, event, arg):
        if event != "call":
            return None

        if frame.f_code is codigo_base:
            anterior_herdado = None

            for b in frame.f_locals["batidas"]:
                batidas[b.pk] = b

            def observar_base(frame, event, arg):
                nonlocal anterior_herdado

                if event != "line":
                    return observar_base

                x = frame.f_locals
                linha = frame.f_lineno

                if linha == 2728:
                    anterior_herdado = None

                elif linha == 2756:
                    anterior_herdado = (
                        x["_prev_par"],
                        x["_prev_dj"],
                    )

                elif linha == 2809:
                    p = x["periodo"]

                    contextos[id(p)] = (
                        p,
                        x["self"],
                        anterior_herdado,
                    )

                return observar_base

            return observar_base

        if frame.f_code is codigo_partido:

            def observar_partido(frame, event, arg):
                if event != "line":
                    return observar_partido

                x = frame.f_locals

                if frame.f_lineno == 3354:
                    partido_intra.add(id(x["p_atual"]))

                elif frame.f_lineno == 3433 and x["_im"] == 0:
                    primeiro = x["_periodo_do_marco"].get(0)
                    if primeiro is not None:
                        partido_p1.add(id(primeiro))

                return observar_partido

            return observar_partido

        return None

    trace_anterior = sys.gettrace()

    with (
        patch.object(fechamento, "_forma_da_leitura", new=colher),
        patch.object(
            MotorBase,
            "_julgar_pontualidade",
            new=colher_pontualidade,
        ),
    ):
        try:
            sys.settrace(selecionar)

            leitura = recalcular(
                mes,
                ANO,
                colaborador_ids=[cid],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=AGORA,
            )
        finally:
            sys.settrace(trace_anterior)

    if cid not in leitura or not captura:
        raise ErroSonda("sem apuracao corrente")

    if captura["colab"].pk != cid:
        raise ErroSonda("captura de outro colaborador")

    captura.update(
        contextos=contextos,
        batidas=batidas,
        julgados=julgados,
        partido_p1=partido_p1,
        partido_intra=partido_intra,
    )

    return captura


def medir(mes, captura):
    colab = captura["colab"]
    cid = colab.pk
    ini, fim = captura["janela"]
    publicados = captura["publicados"] [nao verificado]

    casos = {}
    inconclusivo = False

    def incluir(forma, dia, identidade, minutos, detalhe):
        chave = forma, dia, identidade
        registro = (forma, cid, mes, dia, float(minutos), detalhe)

        if chave in casos and casos[chave] != registro:
            raise ErroSonda("periodo publicado em duplicidade divergente") [nao verificado]

        casos[chave] = registro

    # Juiz publico por PK, com margem para as duas bordas.
    # app/ponto/turnos.py:3027-3054,3105-3114
    mapa = dia_das_batidas(colab, ini - DIA, fim + DIA)
    turnos = turnos_do_colab(colab, ini - DIA, fim + DIA)

    batidas = dict(captura["batidas"])
    papeis = defaultdict(set)
    cabecas = {}
    turnos_por_dia = defaultdict(list)

    # Le os papeis lavrados pelo proprio pareador.
    # app/ponto/turnos.py:873-895,1304,1940-1960
    for t in turnos:
        for b in t.batidas:
            batidas[b.pk] = b

            papel = getattr(b, "_papel_ata", None)
            if papel in ("E", "S"):
                papeis[b.pk].add(papel)

        if t.entrada is not None:
            papeis[t.entrada.pk].add("E")
            turnos_por_dia[t.data_turno].append(t)

        if t.saida is not None:
            papeis[t.saida.pk].add("S")

    for dia, ts in turnos_por_dia.items():
        primeiro = min(ts, key=lambda t: localizar(t.entrada.timestamp))
        cabecas[primeiro.entrada.pk] = primeiro

    por_instante = defaultdict(dict)

    for pk, b in batidas.items():
        por_instante[localizar(b.timestamp)][pk] = b

    def identificar(instante, papel):
        nonlocal inconclusivo

        candidatos = por_instante.get(localizar(instante), {})

        if len(candidatos) == 1:
            return next(iter(candidatos))

        # Colisao: exige papel inequivoco em todas as PKs
        # concorrentes. Nunca escolhe a primeira pelo timestamp.
        compativeis = [
            pk for pk in candidatos
            if papeis[pk] == {papel}
        ]

        if (
            len(compativeis) == 1
            and all(len(papeis[pk]) == 1 for pk in candidatos)
        ):
            return compativeis[0]

        inconclusivo = True
        return None

    # Juizes reais de vinculo, previsto, intervalo e virada.
    # escala/servico_jornada.py:15-67,69-111
    # escala/utils.py:2362-2438
    @lru_cache(maxsize=None)
    def vinculo(dia):
        return escala_vigente(colab, dia)

    @lru_cache(maxsize=None)
    def previsto(dia):
        return minutos_previstos_do_dia(colab, dia)

    @lru_cache(maxsize=None)
    def intervalo(dia):
        return intervalo_declarado_do_dia(colab, dia)

    @lru_cache(maxsize=None)
    def marcos(dia):
        ec = vinculo(dia)
        if ec is None:
            return None
        return ec.marcos_do_dia(dia)

    def cruza(dia):
        m = marcos(dia)
        return bool(m and turno_cruza_meia_noite(m[0], m[1]))

    feriados = feriados_do_colab(
        colab, ini - DIA, fim + DIA
    )

    por_dia_motor = defaultdict(list)
    por_dia_juiz = defaultdict(list)
    entrada_pk = {}

    # Periodos efetivamente aproveitados pelo mensal.
    # motor_calculo_v2.py:208-275,2807-2809
    for p, publicado in publicados: [nao verificado]
        if not ini <= publicado <= fim: [nao verificado]
            raise ErroSonda("periodo fora da competencia")

        por_dia_motor[publicado].append(p) [nao verificado]

        if not fechado(p) and trabalho(p) <= 0:
            continue

        e, s = par(p)
        pk = identificar(e, "E")

        if pk is None:
            continue

        entrada_pk[id(p)] = pk
        d = mapa.get(pk)

        if d is None:
            if trabalho(p) > 0:
                incluir(
                    "sem_dia", publicado, (pk, s), [nao verificado]
                    trabalho(p),
                    f"pk_entrada={pk},par={horas(e, s)}",
                )
            continue

        por_dia_juiz[d].append(p)

    for p, publicado in publicados: [nao verificado]
        if not fechado(p):
            continue

        e, s = par(p)
        pk = entrada_pk.get(id(p))

        if pk is None:
            continue

        d = mapa.get(pk)
        t = cabecas.get(pk)
        contexto = captura["contextos"].get(id(p))

        # 1.4, 3.1, 5.2 e 6.1/6.2:
        # primeira entrada reconhecida pelo juiz, em D+1.
        if (
            d is not None
            and t is not None
            and t.saida is not None
            and t.data_turno == d
            and e.date() == d + DIA
            and cruza(d)
        ):
            detalhe = (
                f"par={horas(e, s)},"
                f"juiz={d},motor={publicado}" [nao verificado]
            )

            # 1.4: tipo gravado divergente do papel da ata.
            if (
                batidas[pk].tipo == "S"
                and getattr(t.entrada, "_papel_ata", None) == "E"
            ):
                incluir(
                    "1.4", d, (pk, s), trabalho(p),
                    detalhe + f",pk_entrada={pk},gravado=S,ata=E",
                )

                # 3.1: exige a ata da propria celula de D.
                # juiz_batida.py:225-304
                cel = CelulaDia.objects.filter(
                    colaborador_id=cid, data=d
                ).first()

                if cel is not None and (cel.dna or {}).get("marcos"):
                    resposta = periodos_do_dia(
                        cel, None, com_intervalo=False
                    )
                    ent = resposta.get("entrada")

                    if (
                        ent is not None
                        and not resposta.get("desalinhado")
                        and not resposta.get("em_aberto")
                        and minuto(ent) == minuto(e)
                    ):
                        incluir(
                            "3.1", d, (pk, s), trabalho(p),
                            detalhe + f",pk_entrada={pk},ata_dia={d}",
                        )

            # 5.2: compara respostas dos dois dias reais.
            p0, p1 = previsto(d), previsto(d + DIA)
            i0, i1 = intervalo(d), intervalo(d + DIA)

            if p0 != p1 or i0 != i1:
                incluir(
                    "5.2", d, (pk, s), trabalho(p),
                    detalhe + (
                        f",P_D={p0},P_D1={p1},"
                        f"I_D={i0},I_D1={i1}"
                    ),
                )

            # 6.1/6.2: zero na pontualidade do motor
            # e zero na rubrica diaria depois do credito.
            # fechamento.py:1265-1269
            atraso_publicado, _ = abater_no_proprio_dia(
                {e.date(): captura["atrasos"].get(e.date(), 0)},
                captura["creditos"],
            )

            if (
                id(p) in captura["julgados"]
                and not p.minutos_atraso
                and atraso_publicado == 0
                and p0 > 0
            ):
                ec = vinculo(d)
                md = marcos(d)

                absolutos = marcos_turno(
                    ec.tipo_escala, d, ec=ec
                )

                # Conserva a cabeca e a ultima ponta do turno.
                # O teto recebe o trabalho ja apurado e o
                # trabalho fora da janela de HE.
                # motor_calculo_v2.py:1335-1345
                ps = por_dia_juiz[d]
                saida_turno = localizar(t.saida.timestamp)

                # Para a forma 6.1/6.2 o turno deve estar
                # integralmente representado na apuracao.
                if (
                    len(turnos_por_dia[d]) != 1
                    or any(not fechado(q) for q in ps)
                    or min(par(q)[0] for q in ps) != e
                    or max(par(q)[1] for q in ps) != saida_turno
                    or not absolutos
                ):
                    inconclusivo = True
                else:
                    trab = sum(trabalho(q) for q in ps)
                    fora = sum(
                        float(q.minutos_fora_janela or 0)
                        for q in ps
                    )

                    # Pergunta pelas pontas externas do plantao.
                    # A funcao empresta tolerancia, L-084 e
                    # L-093 do motor, sem duplicar essas regras.
                    # calculador/regras.py:177-291
                    atraso, antecipada, cxr = pontualidade_do_dia(
                        d,
                        [
                            (
                                e,
                                saida_turno,
                                absolutos[0][1],
                                absolutos[-1][1],
                                trab,
                                fora,
                            )
                        ],
                        previsto_min=p0,
                        intervalo_marcos=md[2:4],
                        ausencia_inteira=captura["ausencias"].get(d),
                        parciais=parciais_com_ponta_por_dia(
                            colab, d, d
                        ).get(d, ()),
                    )

                    liquido, usado = abater_no_proprio_dia(
                        {d: atraso},
                        creditos_por_dia(colab, d, d),
                    )

                    if atraso > 0 and not cxr:
                        incluir(
                            "6.1-6.2", d, (pk, s), atraso,
                            detalhe + (
                                f",P={p0},T={numero(trab + fora)},"
                                f"antecipada={numero(antecipada)},"
                                f"credito_usado={numero(usado)},"
                                f"atraso_liquido={numero(liquido)}"
                            ),
                        )

        # 2.3: somente quando executou a heranca da linha 2756.
        # motor_calculo_v2.py:2730-2772
        if contexto is not None and contexto[2] is not None:
            _, _, herdado = contexto
            (e0, s0), dia_herdado = herdado

            if s0 is not None and e0 < s0 <= e:
                vao = (e - s0).total_seconds() / 60

                if 0 <= vao < 360:
                    k0 = identificar(e0, "E")
                    k1 = identificar(s0, "S")
                    k2 = identificar(s, "S")

                    if None not in (k0, k1, k2):
                        d0 = mapa.get(k0)
                        d1 = mapa.get(pk)

                        if (
                            d0 is not None
                            and d1 == d0 + DIA
                            and mapa.get(k1) == d0
                            and mapa.get(k2) == d1
                            and e.date() == d1
                            and publicado == dia_herdado == d0 [nao verificado]
                           

[truncado em 20000 de 29740 caracteres]

## 22/12 01:50 · sessao ec424375c4c7 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**Cura construída na cópia.** Relatório completo em [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-220112/app/r.md:1).

- Os seis REDs reproduziram as reduções previstas. A matriz de 33 casos concordou em memória entre motor e calculador. `r.md:17`
- Caso 22, o calculador passou de 600 para 0 minutos, consumindo a decisão O73 do motor. `r.md:12` [nao verificado]
- Caso 14, preservei os 330 minutos do motor e corrigi exclusivamente a alimentação do teto em `reler`. `r.md:61`

**Evidência local:** 52 testes novos e 71 anteriores verdes em memória. Escrevi também o teste de zero consultas adicionais, cuja execução depende do Django. `r.md:129` [nao verificado]

**Mutantes exercitados em memória**

| Mutante | Teste | [nao verificado]
|---|---|
| Deduzir a pausa batida | T:224 |
| Deduzir sem batida | T:430 |
| Deduzir na pausa fixa | T:347 |
| Deduzir com dois turnos | T:452 |
| Deduzir em folga | T:464 |
| Deduzir com cauda | T:351 |
| Deduzir em dobro na segunda passagem | T:364 |
| Calculador ignorar a dedução | T:212 |
| Ignorar o override | T:475 |

T = [test_teto_pausa_batida.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-220112/app/ponto/tests/test_teto_pausa_batida.py). Os 20 mutantes estão detalhados em `r.md:100`.

**Portão pendente:** o runner Django falhou na importação de `django.core` (`app/manage.py:11`). Suíte oficial, certificação RED-CERTO e DIFF das competências 11 e 12 permanecem **[nao verificado]**, para o Code e o opus.

## 22/12 01:23 · sessao 998a43bcae10 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado 2 | proximo: executar sonda SELECT para distinguir bloqueio de HE de perda de pareamento | onde: app/ponto/motor_calculo_v2.py:1653, app/ponto/turnos.py:1155

## 1. Caminhos que produzem os três resultados

**Existe uma hipótese no pareador capaz de explicar simultaneamente os três valores**, inclusive a perda exclusiva do segundo período do colaborador 924. Sua ocorrência em produção depende dos marcos de intervalo e das batidas posteriores ao dia 20. `app/ponto/turnos.py:1091-1174`

### Caminho comum do fechamento

1. O fechamento escolhe o vínculo responsável por cada dia, respeitando a escala geradora da célula dentro da sua vigência. `app/escala/alimentacao.py:281-298`
2. Apura as batidas por fatia de vínculo, com margem nas extremidades da competência. `app/ponto/services/fechamento.py:278-333,393-418`
3. O motor monta os períodos, atribui o dia da jornada, julga a folga, calcula o período e aplica a L-097. `app/ponto/motor_calculo_v2.py:2657-2815`
4. Os períodos de folga entram em `periodos_ft`. O fechamento separa feriado, folga comum e horas normais. `app/ponto/motor_calculo_v2.py:2817-2843`, `app/ponto/calculador/regras.py:398-455`
5. A parcela de feriado alimenta `DiaPago` e o mensal. O oráculo recebe a geometria produzida pelo mesmo cálculo. A concordância entre motor e oráculo também pode reproduzir uma perda anterior à lavratura. `app/ponto/services/fechamento.py:1222-1242,1441-1532`

### A — 43, dia 02/11, 4,08838 h

| Caminho possível | Dado discriminante | Código |
|---|---|---|
| Feriado em folga certa, consulta HE bem-sucedida e sem recusa | Decisões vazias ou ausência de recusa efetiva | `app/ponto/motor_calculo_v2.py:1649-1655` |
| HE autorizada | `estado='autorizado'` vigente | `app/ponto/motor_calculo_v2.py:1629-1630` |
| Empresa fora da vigência da janela HE | Janela ativa e data inicial | `app/ponto/motor_calculo_v2.py:1621-1625` |
| Previsto diferente de zero ou desconhecido | Resultado de `_previsto_do_dia` | `app/ponto/motor_calculo_v2.py:1626-1627` |
| Folga com escala considerada incerta | LIMBO, A2 ou A8 | `app/ponto/motor_calculo_v2.py:1641-1643`, `app/ponto/calculador/regras.py:370-376` |
| Período comum em feriado com dobra, caso o motor tenha julgado trabalho previsto | Dia e classificação efetivamente publicados | `app/ponto/motor_calculo_v2.py:1018-1038,2794-2843` |

Em todos esses caminhos, o período precisa chegar ao cálculo com duração positiva e ser classificado como feriado em dobra. O fechamento promove a folga-feriado e soma sua parcela. `app/ponto/services/fechamento.py:1222-1242`

O valor informado é compatível com a duração integral do par 06:57–11:02. Os segundos exatos das batidas estão [nao verificado].

### A — 43, dia 20/11, zero

Há quatro famílias de causas.

| Causa | Condição necessária | Código |
|---|---|---|
| Recusa de HE | Janela vigente, previsto zero, escala certa e recusa administrativa vigente ou recusa de sistema, inclusive revogada | `app/ponto/motor_calculo_v2.py:1570-1593,1621-1676` |
| Falha da consulta de HE | Mesmas condições, porém `_he_decisoes is None` | `app/ponto/motor_calculo_v2.py:1592-1593,1649-1676` |
| Período aberto | Saída absorvida como intervalo ou pareamento incapaz de fechar o turno | `app/ponto/turnos.py:1363-1383`, `app/ponto/motor_calculo_v2.py:3568-3573` |
| Perda ou deslocamento anterior ao cálculo | Batidas eliminadas da geometria, atribuídas a outra jornada ou fora da fatia válida | `app/ponto/motor_calculo_v2.py:2663-2779`, `app/ponto/services/fechamento.py:393-418` |

O quarto caminho exige explicar também a existência da linha DiaPago vazia. Um período de folga com duração zero já basta para produzir essa linha. `app/ponto/services/dia_pago.py:191-195,249-283`

Uma simples mudança da classificação de feriado para folga comum, mantendo o período positivo, produziria `horas_folga_trabalhada` ou `horas_trabalhadas`. Isso é incompatível com a linha integralmente zerada informada no anexo. `app/ponto/calculador/regras.py:370-376`

### B — 924, dia 20/11, 3,11577 h

| Caminho possível | Dado discriminante | Código |
|---|---|---|
| Primeiro par fechado e segundo aberto | Saída ausente no segundo período do motor | `app/ponto/motor_calculo_v2.py:3568-3573` |
| Segundo par eliminado no pareamento | Turnos retornados e marcas efetivamente consumidas | `app/ponto/motor_calculo_v2.py:506-559,2663-2669` |
| Segundo par atribuído a outro dia ou excluído da fatia | `dia_da_jornada` e resultado de cada fatia | `app/ponto/motor_calculo_v2.py:2730-2779`, `app/ponto/services/fechamento.py:393-418` |
| Segundo par submetido a outra condição de janela ou classificação | Dia, vínculo, previsto e decisão efetivos daquele par | `app/ponto/motor_calculo_v2.py:1595-1676` |
| Duração reduzida por intervalo ou base da dobra | Intervalos julgados, minutos trabalhados e intrajornada indenizada | `app/ponto/motor_calculo_v2.py:779-817`, `app/ponto/services/dia_pago.py:139-157` |

Uma única decisão de HE do dia 20, aplicada aos dois períodos com o mesmo vínculo e condições de folga, bloqueia ambos ou libera ambos. `app/ponto/models.py:1339-1342`, `app/ponto/motor_calculo_v2.py:1629-1676`

A sobreposição 1415/1416 também é insuficiente para explicar a perda seletiva. Pelas datas informadas, a célula aponta para 1416, que cobre 20/11. A seleção do vínculo é por dia. `app/escala/alimentacao.py:281-298`, `app/ponto/services/fechamento.py:393-418`

## 2. O achado que une A e B

O pareador possui um caminho particularmente compatível com os resultados.

- Uma saída próxima do marco cadastrado de intervalo pode ser absorvida como pausa, inclusive com `is_intervalo=False`. `app/ponto/turnos.py:1363-1383`
- A recuperação dessa saída exige uma batida posterior, capaz de demonstrar que a pausa terminou sem retorno. `app/ponto/turnos.py:1155-1173`
- O motor entrega ao pareador as batidas do seu recorte. O juiz de turnos também dispõe do conhecimento da última batida apurável do histórico. `app/ponto/motor_calculo_v2.py:556-559`, `app/ponto/turnos.py:1958-1961`
- Com corte 21, a competência 11 termina em 20/11 e a carga alcança 21/11. O corte efetivo das empresas dos dois colaboradores está [nao verificado]. `app/ponto/janelas.py:9-33,48-69`
- O motor possui recuperação de pares fechados dentro de turnos abertos, mas percorre exclusivamente `resultado.periodos`. Os períodos de folga estão em `resultado.periodos_ft`. `app/ponto/motor_calculo_v2.py:2841-2865`

Isso produz a seguinte hipótese testável.

| Dia | Hipótese [nao verificado] |
|---|---|
| 43 — 02/11 | Saída 11:02 recuperada porque existe batida posterior dentro do recorte. |
| 43 — 20/11 | Saída 11:01 absorvida como pausa, sem batida posterior dentro do recorte. Período aberto, zero. |
| 924 — 20/11 | Primeiro período fecha. Saída 18:27 absorvida como pausa, deixando o segundo período aberto. |

O fato de a ata registrar `folga_trabalhada` é compatível com essa hipótese. O juiz do realizado consegue encontrar uma saída que encerra um par mesmo dentro de um turno aberto. `app/ponto/turnos.py:592-605,717-754`

**Este é o primeiro caminho que eu investigaria.** Ele explica inclusive por que o primeiro período de B permanece pago. `app/ponto/motor_calculo_v2.py:2841-2865`

## 3. Quanto deveria entrar na rubrica 200

A L-086 foi corrigida para que o feriado siga a regra do ciclo. A L-097 recebeu a exceção de 27/11 para pagamento direto do feriado elegível e, em 29/11, a preservação das recusas de sistema. `app/docs/LEIS.md:117,120`

O ciclo 6x1 conserva a dobra. O cadastro CCT pode conceder dobra ao 12x36, sem suprimi-la do 6x1. `app/core/regua_cct.py:473-479`

Considerando feriado aplicável, períodos efetivamente fechados e ausência de recusa que bloqueie o pagamento:

| Colaborador | Dia | Trabalhado informado | HE100 feriado devida | Gravado informado |
|---|---|---:|---:|---:|
| 43 | 02/11 | 4h05 aproximadamente | **4,09 h** | 4,09 h |
| 43 | 20/11 | 3h56 aproximadamente | **3,93 h** | 0 |
| 924 | 20/11 | 3h07 + 4h16 = 7h23 aproximadamente | **7,38 h** | 3,12 h |

Os valores são calculados sobre as batidas fornecidas. Os centésimos exatos dos períodos ausentes dependem dos segundos [nao verificado]. A pausa pré-assinalada de cadastro fica excluída da folga sem previsão. A dobra desconta eventual intervalo suprimido pago na rubrica própria. `app/ponto/motor_calculo_v2.py:779-817,2094-2107`

**Diferença potencial aproximada de 8,20 horas nos dois dias 20/11.** [nao verificado] quanto à existência de recusa e aos segundos.

A recusa efetiva muda a resposta. O código atual preserva o bloqueio inclusive após a revogação da recusa automática, comportamento expressamente cobrado pelos testes da L-097. `app/ponto/tests/test_feriado_l097_c11.py:166-221`

A emissão da parcela depende também do cadastro de rubricas da empresa. `app/folha/export.py:437-460,1154-1161`

O corte de 17/12 sobre HE pendente trata da elegibilidade do colaborador para o TXT. `app/docs/CORTES.md:763`

## 4. É defeito do código atual?

| Resultado | Conclusão |
|---|---|
| 43 — 02/11 | Compatível com a regra e com o período integral. `app/docs/LEIS.md:117,120` |
| 43 — 20/11 | Pode ser bloqueio previsto pelo código ou perda de período fechado. Causa individual [nao verificado]. `app/ponto/motor_calculo_v2.py:1653-1676,2841-2865` |
| 924 — 20/11 | Forte candidato a perda de pareamento ou atribuição. A causa individual permanece [nao verificado]. `app/ponto/turnos.py:1155-1173`, `app/ponto/motor_calculo_v2.py:2841-2865` |

**O defeito estrutural potencial localizado é a exclusão de `periodos_ft` da recuperação de pares fechados em turno aberto**, combinada com a diferença de conhecimento da última batida entre motor e juiz. `app/ponto/motor_calculo_v2.py:556-559,2841-2865`, `app/ponto/turnos.py:1958-1961`

### Dados que fecham o diagnóstico

| Tabela/modelo | Campo e filtro | Interpretação |
|---|---|---|
| `ponto.DecisaoHE` | IDs 43/924, datas 02/11 e 20/11. `estado`, `origem`, `revogada_em`, `minutos_na_decisao`, `atualizada_em` | `nao` vigente bloqueia. `nao` de sistema revogada também bloqueia. Recusa administrativa revogada fica fora. `app/ponto/motor_calculo_v2.py:1570-1593` |
| `colaboradores.Empresa` | Empresa dos IDs. `janela_he_ativa`, `janela_he_desde`, `dia_inicio_competencia` | Determina incidência da janela e recorte de competência. `app/colaboradores/models.py:46-121` |
| `escala.TipoEscala` | Tipos dos EC 1411, 1415, 1416. `tipo_base`, horários de intervalo 1 e 2, duração | Permite provar absorção da saída como pausa. `app/escala/models.py:51-54,109` |
| `escala.CelulaDia` | IDs e dias vizinhos. `dna`, `trabalha`, `escala_geradora_id`, `ata`, `regenerada_em` | Determina marcos congelados, dono e possível reivindicação das marcas pela jornada vizinha. `app/escala/models.py:1843-1888,1930-1938` |
| `ponto.Batida` | IDs, janela da competência com margem e primeira batida posterior. `timestamp`, `tipo`, `sequencia`, `is_intervalo`, `retratada_em` | Confirma o universo do pareador e a condição de recuperação O95. `app/ponto/turnos.py:1091-1174,2992-3024` |
| `escala.EscalaColaborador` | Vínculos que cobrem o dia. `regua_classe`, `tipo_escala_id`, `posto_id` | Distingue certeza de escala, ciclo e alcance do feriado. `app/escala/services/escala_certa.py:19-51` |
| `core.Feriado` | Datas 02/11 e 20/11. `abrangencia`, `uf`, `municipio` | Confirma feriado aplicável ao posto do vínculo daquele dia. `app/core/feriados.py:57-83,124-167` |
| `ponto.DiaPago` | IDs, competências 11/12, ambas as versões, dias examinados e vizinhos. `versao_motor`, `detalhe`, `evento_origem`, `lavrado_em` | Distingue promoção FT, deslocamento e divergência temporal da lavra. `app/ponto/models.py:320-394` |

Uma consulta bem-sucedida hoje não demonstra que a consulta original também teve sucesso. Essa condição histórica permanece [nao verificado].

## 5. Sonda de leitura

A sonda abaixo usa o próprio fechamento em modo de derivação em memória, captura a partição dos períodos e instrumenta o pareador e o bloqueio L-097. Nenhuma lavratura é solicitada. `app/ponto/services/fechamento.py:648-672,744-746,1441-1442`

O denominador do censo é o tempo trabalhado reconhecido pelo juiz de turnos, medido com os timestamps completos. `DiaPago.minutos_realizados` não serve para esse denominador em folga, pois o mapa de realizado da lavratura é restrito pela grade. `app/ponto/turnos.py:690-778`, `app/ponto/services/dia_pago.py:399-434`

A contagem agrupa combinações de causas, de maneira que cada dia-colaborador deficitário conte uma vez. A ausência de DiaPago e as falhas de apuração recebem contadores próprios. A sonda foi preparada por leitura estática e sua execução está [nao verificado].

```python
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, timedelta
from unittest.mock import patch
import logging
import re

from django.db import connections
from django.db.models import Q
from django.utils import timezone

from core.feriados import feriados_do_colab
from core.models import Feriado
from escala.models import CelulaDia, EscalaColaborador
from escala.servico_jornada import escala_vigente
from escala.services.escala_certa import motivo_escala_errada
from ponto import motor_calculo_v2 as m
from ponto import turnos as t
from ponto.calculador import regras
from ponto.janelas import (
    janela_fechamento, limites_das_batidas_da_apuracao,
)
from ponto.models import Batida, DecisaoHE, DiaPago
from ponto.services import fechamento as f
from ponto.services.dia_pago import dobra_da_folga_feriado


ANO = 2026
ALVOS = {43, 924}
DATAS_ALVO = {date(2026, 11, 2), date(2026, 11, 20)}
EPS = 0.01  # segundos, apenas tolerância numérica


class EscritaProibida(BaseException):
    pass


def somente_select(execute, sql, params, many, context):
    texto = sql.lstrip().upper()
    if not texto.startswith("SELECT ") or re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO KEY UPDATE|KEY SHARE)\b",
        texto,
    ):
        raise EscritaProibida("SQL fora da sonda SELECT")
    return execute(sql, params, many, context)


def instante(ts):
    return timezone.localtime(ts).isoformat() if ts else None


def segundos(a, b):
    return max(0, (b - a).total_seconds())


def realizado_exato(c, d, turnos, ec):
    # Mesma geometria de realizado_dos_turnos,
    # preservando segundos para comparar com DiaPago.
    # ponto/turnos.py:690-754
    do_dia = [x for x in turnos if x.data_turno == d]
    pos = t._borda_posicional(do_dia)

    if pos:
        x, fim, (a, z) = pos
        return segundos(x.entrada.timestamp, fim.timestamp) - segundos(
            a.timestamp, z.timestamp
        )

    intervalo = ec.intervalo_do_dia(d) if ec else None
    livre = bool(ec and ec.tipo_escala._intervalo_livre())
    total = 0.0

    for x in do_dia:
        fim = t._fim_fechado(x)
        if x.entrada is None or fim is None:
            continue

        a, z = x.entrada.timestamp, fim.timestamp
        pausas = t.intervalos_do_turno(x)

        if pausas:
            desconto = sum(
                segundos(i, j) for i, j in pausas if j <= z
            )
        elif not livre and intervalo:
            marco = timezone.localtime(a).replace(second=0, microsecond=0)
            janela = t._janela_declarada(marco, intervalo)
            desconto = (
                segundos(max(a, janela[0]), min(z, janela[1]))
                if janela else 0
            )
        else:
            desconto = 0

        total += max(0, segundos(a, z) - desconto)

    return total


def main():
    contagem = defaultdict(Counter)
    grupos = defaultdict(list)

    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)  # evita saída nominal dos serviços

    try:
        with ExitStack() as guardas:
            for alias in connections:
                guardas.enter_context(
                    connections[alias].execute_wrapper(somente_select)
                )

            # Envelope possível dos cortes 2..28, comps 11 e 12.
            feriados = Feriado.objects.filter(
                data__range=(date(ANO, 10, 2), date(ANO, 12, 27))
            ).values_list("data", flat=True)

            celulas = CelulaDia.objects.filter(
                Q(trabalha=False, data__in=feriados)
                | Q(colaborador_id__in=ALVOS, data__in=DATAS_ALVO)
            ).select_related("colaborador__empresa").order_by(
                "colaborador_id", "data"
            )

            for cel in celulas.iterator():
                c = cel.colaborador
                for mes in (11, 12):
                    ini, fim = janela_fechamento(mes, ANO, c.empresa)
                    if ini <= cel.data <= fim:
                        grupos[c.pk, mes].append(cel)

            for (cid, mes), dias in grupos.items():
                c = dias[0].colaborador
                ini, fim = janela_fechamento(mes, ANO, c.empresa)
                lo, hi = limites_das_batidas_da_apuracao(ini, fim)
                fer = feriados_do_colab(c, ini, fim)
                ts = t.turnos_do_colab(c, ini, fim)
                ultima = t.batidas_apuraveis(c).order_by(
                    "-timestamp"
                ).values_list("timestamp", flat=True).first()

                apuracoes = {}
                particoes = {}
                bloqueios = []
                geometria = []

                ap_real = f.apurar_por_fatia
                part_real = regras.particionar_ft
                gate_real = m.MotorBase._dia_sem_previsto_fora_da_janela
                turn_real = m.turnos_via_autoridade

                def ap(colab, *args, **kw):
                    a = ap_real(colab, *args, **kw)
                    apuracoes[colab.pk] = a
                    return a

                def part(colab, resultado, *args, **kw):
                    p = part_real(colab, resultado, *args, **kw)
                    particoes[colab.pk] = p
                    return p

                def gate(self, d, entrada, p):
                    antes = p.minutos_trabalhados
                    gate_real(self, d, entrada, p)
                    mapa = getattr(self, "_he_decisoes", None)
                    bloqueios.append({
                        "dia": d,
                        "entrada": p.entrada,
                        "saida": p.saida,
                        "antes": antes,
                        "depois": p.minutos_trabalhados,
                        "fora": p.minutos_fora_janela,
                        "consultada": getattr(
                            self, "_he_decisoes_lidas", False
                        ),
                        "falha_consulta": mapa is None,
                        "estado": (mapa or {}).get(d),
                        "previsto": self._previsto_min.get(d),
                        "ec": getattr(getattr(self, "_ec", None), "pk", None),
                    })

                def turn(motor, batidas):
                    saida = turn_real(motor, batidas)
                    limite = max(
                        (b.timestamp for b in batidas), default=None
                    )

                    for x in saida:
                        last = x.batidas[-1] if x.batidas else None
                        geometria.append({
                            "dia": x.data_turno,
                            "ec": getattr(
                                getattr(motor, "_ec", None), "pk", None
                            ),
                            "entrada": (
                                x.entrada.timestamp if x.entrada else None
                            ),
                            "saida": (
                                x.saida.timestamp if x.saida else None
                            ),
                            "ultima_no_turno": last.timestamp if last else None,
                            "ultima_tipo": last.tipo if last else None,
                            "absorvida": bool(
                                last and getattr(last, "_intra_dur",

[truncado em 20000 de 34219 caracteres]

## 22/12 01:20 · sessao 9bc59ec1222a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | proximo: concluir as curas da 12 e certificar a entrada unica do juiz antes de retirar a heranca | onde: app/docs/CORTES.md:934
CONTAGEM: lugares 14 | construcoes 7 | perguntas de lei 1 | conflitos 2

## 1. Conferência do alcance

Os 14 lugares continuam inscritos como dívida J. A segunda ocorrência de `entrada_local.date()` em `calcular_mes`, na linha 2736, já está classificada P, assim como `_prev_fim.date()` na linha seguinte. A contagem correta permanece 14. `app/ponto/tests/test_contract_no_batida_date.py:299-310`.

O corte MOTOR-14-VOLTA estabelece a seguinte ordem:

1. Classes externas ao motor.
2. Entrada única do juiz e portão com os casos herdados da MOTOR.
3. Fallback de `calcular_mes`, sozinho.
4. Herança de `calcular_mes`, sozinha.
5. Os outros 12 lugares, agrupados por função.
6. D7, por último.

Cada fatia que toca o motor tem teto de uma volta, DIFF das competências 10, 11 e 12, baixa efetiva de J e certificação própria. `app/docs/CORTES.md:934`.

As quatro invariantes continuam vigentes: juiz único, ausência de default civil para dia desconhecido, respeito às regras de intervalo e tolerância, DIFF em sombra e opus final. `app/docs/CORTES.md:856,862-863`, `app/docs/PROMPTS.md:3700`.

### Convenções

As referências abreviadas usadas abaixo correspondem aos seguintes arquivos.

| Sigla | Arquivo |
|---|---|
| M | `app/ponto/motor_calculo_v2.py` |
| T | `app/ponto/turnos.py` |
| L | `app/docs/LEIS.md` |
| C | `app/docs/CORTES.md` |
| F | `app/ponto/services/fechamento.py` |
| E | `app/ponto/services/espelho.py` |
| DP | `app/ponto/services/dia_pago.py` |
| A | `app/ponto/calculador/alimentacao.py` |
| B | `app/ponto/tests/test_o280_bateria_da_lei.py` |
| J | `app/ponto/tests/test_contract_no_batida_date.py` |

Nos casos sintéticos, **D** representa o dia de início da jornada. Os valores são em minutos. P = previsto, T = trabalhado, G = intervalo gozado, A = atraso e antecipada, H = HE, N = noturno e I = intra indenizada. Os números são gabaritos pela regra, com autorização de HE quando expressamente indicada. `L:79-86,113,117-122,138`.

### Contrato comum que resolve a falta de resposta

O juiz público `dia_das_batidas` devolve o mapa por **PK da batida**. Uma marca viva reclamada por turno recebe `data_turno`. Uma marca viva sem turno reclamante recebe do próprio juiz o dia físico. `T:3027-3054,3105-3114`.

O mapa interno do motor ainda possui outro alcance. Guarda por timestamp as marcas gravadas como E, provenientes de uma montagem sem os papéis da ata. `M:971-999`.

Consequentemente, há três situações que precisam ser distinguidas em todos os lugares.

| Situação | Resposta exigida |
|---|---|
| Batida reclamada por jornada | Consumir o dia daquela jornada. L-085 e L-087. `L:119,121`. |
| Batida viva sem turno reclamante | Consumir o dia que o próprio T1 respondeu. Preservar o furo ou a pergunta cabível. `T:3030-3054`, `L:122`. |
| Identidade perdida, mapa incompleto ou fato insuficiente | Declarar desconhecimento, encaminhar o caso à lista e preservar a integridade da apuração. O corte proíbe que essa situação retenha TXT ou derrube o mensal. `C:934`, `L:115,124`. |

O mecanismo operacional completo de tratamento de um período positivo sem resposta no mapa, sem produzir novo dinheiro indevido, permanece [nao verificado].

---

## 2. Os 14 lugares

### M01 — `M:631`, `_periodos_pelo_marco`

**Decisão atual.** Seleciona as datas das células cujas atas serão consultadas. Uma jornada cujas quatro marcas ocorreram na madrugada de D+1 pode deixar a ata de D fora da seleção. O efeito alcança o pareamento, a pausa, o dinheiro e os alertas. `M:611-631,664-669`.

**Juiz.** O mapa já está disponível na instância durante `montar_periodos`, mas essa seleção ainda deriva o dia de cada marca. Deve receber a resposta por PK da entrada comum. `M:2664-2674`, `T:3027-3054`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 CLT, D23:50–D+1 11:50, pausa fixa 04–05 | E00:20 S04 E05 S11:50, todas em D+1 | D. P660, T630, G60, A30, H0, N251,43, I0. L-020/024/031/032/035/085. `L:71,75,79-85,119`. |
| Mesmo cadastro, CCT vigilantes com hora reduzida afastada | Mesmas batidas | D. T630 e N220. L-036, cláusula 38-d. `L:86,693`. |
| Diurno 08–17, pausa12–13, D+1 efetivamente trabalhado | E08 S12 E13 S17 | D+1, P=T480, A=H=N=I=0. `L:82,119`. |

**Vizinhos e ausência.** Conservar as guardas de ata desalinhada, aberta, órfã e a cobertura própria do Partido. Uma marca sem identificação suficiente precisa aparecer como cobertura desconhecida. `M:611-629,685-728`, `C:934`.

**Leitores.** `periodos_do_dia`, substituição dos períodos em M02, intervalos em M03 e apuração mensal. `M:664-669,738-774,2807-2810`.

**Conflito.** DIA/jga6, texto na catraca `J:299` e significado na alimentação do calculador `A:89-97,150-153`. O121, dependência de recálculo em `F:2207-2228`.

**Desde o laudo.** Linha 626 → 631. A seleção civil continua presente. O mapa entregue posteriormente à função continua sem ser utilizado neste lugar. `M:631,739-740`. Diff histórico do corpo da função [nao verificado].

**Veredito.** Trocar a seleção das atas pela resposta do juiz.

---

### M02 — `M:739`, `_periodos_pelo_marco`

**Decisão atual.** Decide quais períodos geométricos retirar quando uma ata legível fornece a jornada. Consulta `_dia_juiz_para_marco` e usa a data civil da entrada quando falta sua chave. Pode retirar uma cauda legítima de D ao substituir a ata de D+1. `M:729-741`.

**Juiz.** O mapa chega ao lugar. Falha quando a entrada real foi gravada S, quando a identidade se perdeu na representação do período ou quando a montagem interna diverge do juiz público. `M:988-999,2664-2674`, `T:3043-3054`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| Plantão D21–05, retorno após pausa | E03:15 S05 de D+1, com ata confirmando retorno de D | O trecho de 105 min pertence a D. O valor integral do dia depende das demais pontas. L-085. `L:119`. |
| Plantão seguinte D+1, independente | E20:59 de D+1 S05 de D+2 | D+1. Span481; líquido conforme cadastro. L-085. `L:119`. |
| Entrada de madrugada gravada S, reconhecida E pela ata | Caso M01 | D, T630. L-087. `L:121`. |

**Vizinhos.** Preservar a substituição de um período por sua ata uma única vez e o controle do col218 em que uma cauda da véspera sobrevive ao processamento do dia seguinte. `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:59-74`.

Esse teste ainda caracteriza a degradação civil quando falta o mapa. Essa caracterização exige revisão pelo corte vigente. `C:934`. [nao verificado]

**Leitores.** Lista de períodos consumida pelo laço mensal e pelo cálculo individual. `M:2725-2728,2807-2810`.

**Conflito.** DIA/jga6, catraca `J:300` e mapa de períodos utilizado em `A:89-97`. O121, significado em `F:991-1002`.

**Desde o laudo.** 734 → 739. A consulta do mapa e o default civil continuam ativos. `M:739`.

**Veredito.** Trocar a leitura, na mesma construção de M01 e M03.

---

### M03 — `M:740`, `_periodos_pelo_marco`

**Decisão atual.** Remove do dicionário os intervalos considerados pertencentes ao dia da ata substituta. Usa o mesmo mapa incompleto de M02. Pode conservar uma pausa duplicada ou perder a pausa do período que sobreviveu. `M:738-751`.

**Juiz.** A origem da chave de intervalo precisa acompanhar a identidade do período ao qual aquele intervalo pertence. O dia da chave deve concordar com M02. `M:739-740`, `T:3043-3054`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 D19–07, F00–01, CLT | E19 S00 E01 S07 | D, P=T660, G60, N411,43, A=H=I=0. `L:79-85,119`. |
| Comercial08–19, duas pausas12–13 e16–16:15 | Seis marcas nos marcos | D, P=T585, G75, A=H=I=0. L-032 e L-131. `L:82,154`. |
| Pausa de 49, devido60 | Jornada integral de 12h | T671, G49, I11, observadas as condições cadastrais. L-031 complemento. `L:80`. |

**Vizinhos.** Preservar todas as pausas reconhecidas, inclusive múltiplas, e os segundos das marcas originais. `M:649-662,742-774`, `app/ponto/tests/test_o119_intra_de_todas_as_pausas.py:13`.

**Leitores.** `intervalos_por_entrada`, `calcular_periodo`, `_pausa_pre_assinalada`, cálculo noturno e HE. `M:2807-2809,3126-3169,3593-3626`.

**Conflito.** DIA/jga6, catraca `J:301` e alimentação de pausas `A:150-153,616-619`. O121, resultado recebido em `F:991-1002`.

**Desde o laudo.** 735 → 740. A chave civil de contingência continua presente. A INTERVALO acrescentou consumidores financeiros da informação sobre pausa efetivamente descontada. `M:740,3126-3169,3593-3626`.

**Veredito.** Trocar junto com M01 e M02. A construção precisa provar que período e seus intervalos conservam a mesma identidade.

---

### M04 — `M:1055`, `MotorBase._dia_do_turno_do_par`

**Decisão atual.** Retorna o dia do par e a resposta original do mapa. Na ausência de chave usa `_ent.date()`. Decide principalmente o dia dos marcos da janela de HE. `M:1040-1055,1720-1738`.

**Juiz.** A entrada crua chega ao helper. O mapa está na instância no caminho mensal, mas contém apenas E por timestamp. O cálculo avulso pode chegar sem mapa. `M:988-999,1040-1055`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 D23:50–11:50, F04–05 | E00:20 S04 E05 S11:50 | D, P660, T630, A30, N251,43, H=I=0, CLT. Janela ancorada nos marcos de D. `L:85,113,117,119`. |
| Plantão previsto termina num domingo ou feriado | E19 S07, pausa fixa60 | Dia inicial, T660; sem dobra pelo simples fato de a saída cair no feriado. L-085/086. `L:119-120`. |
| Nova jornada reconhecida em D+1 | E08 S12 E13 S17 | D+1, T480 no cadastro correspondente. `L:119`. |

**Vizinhos.** Preservar as pontas físicas da janela e a classificação de HE autorizada ou pendente. `app/ponto/janela_he.py:20-61`, `L:117`.

**Ausência.** A transmissão de `None` para a montagem da janela precisa ser examinada, pois os leitores de marco possuem contingências próprias. O corte exige desconhecimento declarado. `M:1720-1738`, `C:934`.

**Leitores.** `_janela_do_dia`, `_janela_do_par` e classificação avulsa de feriado. `M:1720-1738,1951,3175,3630`.

**Conflito.** DIA/jga6, catraca `J:302` e geometria de segmentos `A:89-97,315-325`. O121, significado em `F:2207-2254`.

**Desde o laudo.** 1054 → 1055. Mudança importante no alcance atual: no mensal, o feriado já recebe `dia_jornada` quando disponível. A janela e o cálculo avulso ainda dependem deste helper. `M:3175,3630`.

**Veredito.** Trocar a leitura em fatia própria, preservando os dois componentes da resposta e a janela real.

---

### M05 — `M:1400`, `MotorBase._previsto_do_dia`

**Decisão atual.** Converte datetime em data para indexar o memo e consultar o previsto. O previsto alimenta o piso do intervalo, limite de HE e teto de pontualidade. `M:1376-1446,2079,1319`.

**Juiz.** Para datas já julgadas, a função recebe a chave adequada. Para datetimes, há chamadas que recebem a entrada efetiva após o recorte da janela e, no Partido, até a saída de um período. O timestamp passado pode ter deixado de identificar a batida original. `M:3144,3214-3219,3354,3611,3649-3650`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| D com P660, D+1 folga P0 | Caso noturno de M01 | Consultar P660 de D; T630, A30. L-024/085/093. `L:75,113,119`. |
| Comercial08–17, duração60, pausa batida40 | E08:30 S12 E12:40 S17 | D, P480, T470, A10, I20. L-031/032/093. `L:80,82,113`. |
| Folga genuína | E08 S12 | P0; 240 min de fato trabalhado, pontualidade zero; pagamento conforme decisão aplicável. `L:113,117-120`. |

O segundo caso também é RED da cura do teto. A mudança de base contratual dessa cura tem autorização própria. `C:934,942`.

**Ausência.** Preservar a distinção entre previsto zero, que constitui resposta, e previsto desconhecido. `M:1390-1433`, `L:113`.

**Leitores.** `_jornada_do_dia`, `_intra_minima`, `_aplicar_teto_pontualidade`, falta e HE diária. O calculador possui receptor próprio do previsto por dia. `M:1435-1446,2059-2079,1319,3481,3750`, `app/ponto/calculador/regras.py:129-136`.

**Conflito.** DIA/jga6, catraca `J:303`, alimentar previsto em `A:616-619` e contrato dos memos em `app/ponto/calculador/nucleo.py:424-431`. O121, resultado apurado em `F:991`.

**Desde o laudo.** 1399 → 1400. A consulta por dia continua dependente do datetime recebido. Já existem caminhos que entregam a data julgada explicitamente. `M:1319,1626,1400`.

**Veredito.** Trocar os chamadores que ainda transportam datetime pela data julgada do período. Manter a autoridade de previsto existente.

---

### M06 — `M:1486`, `MotorBase._intervalo_descontado_no_dia`

**Decisão atual.** Escolhe o dia consultado em `intervalo_declarado_do_dia`. Sua resposta limita quanto da intra indenizada pode ser devolvido ao limite de HE, evitando pagar duas vezes a mesma supressão. `M:1480-1505,2047-2057`.

**Juiz.** Mesmo problema de identidade de M05. O instante pode ser efetivo, enquanto a pergunta é sobre o cadastro da jornada original. `M:3214-3219,3649-3650`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 CLT D23:50–11:50, F04–05, indenização declarada, D+1 folga | E00:20 S12:20, sem pausa | D, P660, T720, I60, H0 pelo limite660+60, A0. N320. `L:79-80,85,113,119`. |
| 12x36 D19–07, F01–02 pré-assinalada | E19 S07 | D, P=T660, G60, N411,43, H=I=0. `L:79,82,85`. |
| Duas pausas fixas, total75 | Batidas completas nos seis marcos | Preservar o previsto líquido e a soma do gozo. `L:82,154`. |

**Achado adjacente.** `intervalo_declarado_do_dia` conhece o primeiro par declarado, enquanto o previsto soma janelas fixas. A eventual divergência de múltiplas pausas exige tratamento de sua própria regra e medida. `app/escala/utils.py:2362-2393,2470-2485`, `C:934`.

**Ausência.** O retorno atual de zero para indisponibilidade cadastral precisa ser distinguido da ausência de dia do juiz. `M:1480-1505`, `C:934`.

**Leitores.** `_limite_com_suprimido`, cálculo de HE nos períodos e na soma diária. `M:2019-2057,3214-3219,3649-3650,3747-3754`.

**Conflito.** DIA/jga6, `J:304`, `A:616-619`, `app/ponto/calculador/nucleo.py:424-431`. O121, significado em `F:991`.

**Desde o laudo.** 1485 → 1486. O mesmo leitor civil continua ativo, inclusive nas chamadas das rotinas de intervalo atuais. `M:1486,2057`.

**Veredito.** Trocar a chave do dia em fatia própria, preservando o limite de devolução do intervalo efetivamente retirado do previsto.

---

### M07 — `M:2371`, `MotorBase._julgar_pontualidade`

**Decisão atual.** Escolhe o DNA e os marcos mediante `e.date()`. `e` pode ser a entrada efetiva depois da janela de HE. A seleção incorreta afeta distância das pontas, acusação CADASTRO × REALIDADE e cobrança. `M:2330-2371,2315-2328`.

**Juiz.** O mensal entrega `dia_jornada` a `calcular_periodo`. Comercial e 12x36 ainda chegam a `_julgar_pontualidade` sem transportar esse argumento. `M:2807-2809,3671,3925-3936`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| D23:50–11:50, F04–05, CLT; DNA diferente em D+1 | E00:20 S04 E05 S11:50 | Consultar DNA de D. P660, T630, A30, N251,43. `L:71,85,113,119`. |
| Comercial diurno08–17 | E08 S12 E13 S17 | D, T480, A0. `L:75,82,113`. |
| Dia sem marco previsto | Par reconhecido pelo juiz | Trabalho real preservado; pontualidade zero quando previsto0. L-084/093. `L:113,118`. |

**Ausência.** O marco deve permanecer desconhecido quando a identidade do período falhar, sem escolher a célula vizinha. `C:934`.

**Leitores.** Marcos de entrada/saída dos lugares M08–M12, cálculo de pontualidade, alertas e CxR. `M:2315-2328,2411,2436,2490-2551`.

**Conflito.** DIA/jga6, texto `J:305` e significado `A:285-325`. O121, pontas consumidas em `F:1265-1269`.

**Desde o laudo.** 2306 → 2371. O predicado civil continua presente. Existe precedente de leitura por dia julgado no calculador. `A:315-325`.

**Veredito.** Trocar pela leitura do dia associado à entrada crua, conjuntamente com os outros cinco lugares da função.

---

### M08 — `M:2411`, `MotorBase._julgar_pontualidade`

**Decisão atual.** Usa `datetime.combine(e.date(), hora_prev)` para ancorar a entrada prevista. Uma madrugada pertencente a D pode receber entrada prevista em D+1, alterando a direção e a magnitude da diferença de pontualidade. `M:2411-2436`.

**Juiz.** A data precisa vir do mesmo período usado em M07. O instante efetivo continua sendo a grandeza comparada ao marco. `M:2330-2411`, `L:119`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 D19–07, pausa23–00 pré-assinalada | E00:30 S07 de D+1 | D, P660, T390, A270 pelo teto. `L:82,113,119`. |
| Mesmo cadastro | E02:30 S07 | D, T270, A390. `L:113,119`. |
| 12x36 diurno07–19, pausa12–13 | E07:20 S12 E13 S19 | D, T640, A20. `L:82,113`. |

Os dois primeiros gabaritos já estão representados na bateria I27. `B:4244-4269`.

**Ausência.** Falta de identidade suficiente impede afirmar o marco daquele par; o tratamento de furo continua pela L-088. `L:122`, `C:934`.

**Leitores.** Distância de entrada, classificação CxR, atraso, O73 e teto aritmético. `M:2315-2328,2411-2436,2535-2551,3022-3077`.

**Conflito.** DIA/jga6, `J:305`, `A:315-325`. O121, `F:1265-1269`.

**Desde o laudo.** 2346 → 2411. A ancoragem pela data de `e` permanece.

**Veredito.** Trocar a data de ancoragem. O RED deve conferir o marco absoluto e o dinheiro, pois o teto pode esconder uma distância bruta errada. `M:1335-1345`.

---

### M09 — `M:2436`, `MotorBase._julgar_pontualidade`

**Decisão atual.** Entrega a data civil ao alinhamento que reconhece a volta do intervalo. Um retorno legítimo da madrugada pode ser avaliado contra os marcos do plantão seguinte. `M:2436`, `app/escala/regua_defesa.py:454-490`.

**Juiz.** O par, seus papéis e a data da jornada precisam chegar conjuntamente. L-087 atribui os papéis à autoridade da ata contra o DNA. `L:121`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| Partido D21–07, blocos21–00 e03–07 | E21 S00 E03 S07 | D, T420, A0. A entrada03 é início do segundo bloco. `L:118-119,121`. |
| Mesmo cadastro, entrada21:30 | E21:30 S00 E03 S07 | D, T390, A30. `L:113,118-119`. |
| Plantão com pausa fixa04–05 | Caso M01 | D, T630, A30 somente pela ponta externa. `L:80,82,113,119`. |

Controles I27d/e já constam da bateria. `B:4286-4309`.

**Vizinhos e ausência.** Conservar a identificação pela autoridade da volta e a cobrança de uma ponta externa legítima. Um retorno sem papel comprovado exige conferência da batida. `app/escala/regua_defesa.py:454-490`, `L:121,124`.

**Leitores.** Atraso do período, O73, teto do dia e lavratura de pontualidade. `M:2535-2551,3022-3077`, `DP:291-298`.

**Conflito.** DIA/jga6, `J:305`, `A:285-325` e precedente `app/ponto/calculador/regras.py:251-262`. O121, `F:1265-1269`.

**Desde o laudo.** 2371 → 2436. A função ainda recebe `e.date()`. O calculador já possui o equivalente usando `dia`. `app/ponto/calculador/regras.py:251-262`.

**Veredito.** Transportar o dia julgado ao alinhamento existente.

---

### M10 — `M:2516`, `MotorBase._julgar_pontualidade`

**Decisão atual.** Quando o horário previsto cruza a meia-noite e a entrada crua precede o horário de saída, escolhe a véspera como início previsto. `M:2490-2519`.

**Juiz.** A existência de uma jornada da véspera precisa vir do julgamento da marca. O horário isolado de uma E deixa essa pergunta incompleta. `T:255-316,3027-3054`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| Noturno18:59–07, turno anterior encerrado, nova jornada confirmada | E05:52 S18 de D | D, span728. Ambas as pontas distantes exigem L-084; líquido e rubricas dependem do cadastro efetivo. `L:118-119`. |
| Plantão D23:50–11:50, F04–05 | E00:20 S04 E05 S11:50 | D, T630, A30; saída prevista em D+1 11:50. `L:82,113,119`. |

O primeiro cenário está documentado na geometria do juiz, a propósito do col616. `T:258-284`.

**Vizinhos.** A geometria que acrescenta um dia ao marco de saída de turno noturno permanece necessária. `M:2519`, `app/escala/servico_jornada.py:104-111`.

**Leitores.** Saída prevista, distância da saída, L-084, anteci

[truncado em 20000 de 64146 caracteres]

## 22/12 01:20 · sessao 971477bd489a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor com x_1 + x_5, antes de 02:15 | onde: app/docs/CORTES.md:958

## 1. Conferência das seis correções

| Correção | Veredito pela lei escrita |
|---|---|
| 1. Gabarito restrito à BATIDA | **Confere.** A L-032 e a L-093 fundamentam a cura. As caracterizações dos demais casos cumprem a preservação expressamente exigida pelo aval. `app/docs/LEIS.md:82,113,138`; `app/docs/CORTES.md:954-955`. |
| 2. Predicado inteiro | **Confere.** Delimita a classe autorizada, preserva os dias curtos e consome as autoridades cadastrais existentes. `app/docs/CORTES.md:768,816,954-955`; `app/ponto/juiz_batida.py:153-160`. |
| 3. Caso 22 | **Confere.** A paridade dos 33 casos já é obrigação literal. Consumir as pontas decididas pelo motor cumpre a L-002 e a LEI-AKITA 2. `app/docs/CORTES.md:956`; `app/docs/LEIS.md:60`; `CLAUDE.md:14-16`. |
| 4. Leitores e testes adicionais | **Confere.** A LEI-AKITA 5 exige conferir quem mais lê o dado alterado. O próprio aval admite prova de integridade. `CLAUDE.md:22-23`; `app/docs/CORTES.md:956`. |
| 5. DIFF por pessoa e dia | **Confere.** É necessário para comprovar a exclusão dos 95 dias em dúvida, inclusive dentro das nove pessoas autorizadas. `app/docs/CORTES.md:955,957`. |
| 6. Competência 11 | **Confere.** Delimita os atos desta obra conforme a L-113 vigente. A foto acrescenta prova de impacto. `app/docs/LEIS.md:160-161`; `app/docs/CORTES.md:959`. |

Nenhuma correção amplia o `!` do motor ou contradiz o alcance do aval. A autorização continua restrita à função do teto e à alimentação do calculador. `app/docs/CORTES.md:951,954-961`; `CLAUDE.md:31-32,189-192`.

Um cuidado na correção 2 é que `pausas=()` representa ausência de janela, enquanto `pausas=None` solicita a duração cadastrada. O construtor deve respeitar essa distinção e o modo efetivo do dia. `app/ponto/juiz_batida.py:153-160`; `app/escala/models.py:1313-1355`.

## 2. A correção 3 é executável?

**Sim, pela leitura estática.** A O73 já escreve diretamente `minutos_atraso = 0.0` e `minutos_saida_antecipada = 0.0` nas pontas internas dos períodos, antes de chamar o teto. `app/ponto/motor_calculo_v2.py:3064-3077`.

Os dois caminhos têm acesso aos próprios objetos do motor:

| Caminho | Transporte existente |
|---|---|
| Comum | `periodos_do_resultado` devolve os objetos originais. `pontualidade_por_dia` percorre cada `p`, tendo acesso às pontas financeiras já julgadas. `app/ponto/calculador/nucleo.py:397-405`; `app/ponto/calculador/alimentacao.py:264-285`. |
| `do_dia` | `pontualidade_por_dia` → `insumos_do_calculador` → `rubricas_por_dia` → `pontualidade_do_dia`. `app/ponto/calculador/alimentacao.py:339-342,599-641`; `app/ponto/calculador/regras.py:967-972`. |
| `reler` | `pontualidade_por_dia` → `pontualidade_no_dia` → `pontualidade_do_dia`. `app/ponto/calculador/periodo.py:603-610,821-826,466-475`. |

Hoje a alimentação transmite as batidas cruas e os marcos, descartando as pontas financeiras. `regras.py` volta a julgá-las pela tolerância. A cura pode transportar a decisão financeira existente pelos três arquivos autorizados. `app/ponto/calculador/alimentacao.py:315-326`; `app/ponto/calculador/regras.py:274-284`.

O construtor precisa preservar esse dado ao substituir a primeira tupla pelos totais do dia e evitar reaplicar abatimentos sobre pontas já julgadas. `app/ponto/calculador/alimentacao.py:605-608`; `app/ponto/calculador/periodo.py:469-474`; `app/ponto/calculador/regras.py:194-196`.

Paridade efetivamente executada no caso 22 [nao verificado].

## 3. Competência 11

**Correção 6 conforme.**

- A L-113 altera a L-092 e permite o recálculo genérico fora da guarda, preservando o TXT anterior, a trilha e o aviso ao DP com os dois números. `app/docs/LEIS.md:127,160-161`.
- A `GUARDA_COMPETENCIA` contém somente setembro/2026 e depende de exportação efetiva. Novembro está fora dela. `app/ponto/services/fechamento.py:39-53,1920-1932`.
- Criar proteção específica para a homologação exigiria corte próprio. `CLAUDE.md:175-179`.

O **DIFF na sombra** é o ato autorizado que ainda calcula a competência 11, em memória. A chamada deve usar `somente_leitura=True` e `lavrar_dias_pagos=False`. `app/docs/CORTES.md:957`; `app/ponto/services/fechamento.py:648-672,745-746`.

Em produção, estão vedados o recálculo explícito da 11 e qualquer apply da obra que a alcance. Os eventos ordinários continuam podendo chegar ao escritor mensal conforme a competência do fato. `app/docs/CORTES.md:959`; `app/ponto/services/fechamento.py:2253-2264`. Ocorrência efetiva desses eventos [nao verificado].

## 4. Impedimentos e medidas do construtor

**Nenhum impedimento adicional identificado para a abertura.** O construtor deve medir:

- Os 33 casos, com paridade motor, `do_dia` e `reler`, incluindo o zero do caso 22. `app/docs/CORTES.md:954-956`.
- Elegibilidade real da BATIDA, duração cadastrada, pausa retirada, minutos fora da janela, créditos parciais, rateio e idempotência. `app/ponto/motor_calculo_v2.py:1335-1345,3140-3151`; `app/docs/LEIS.md:138`.
- DIFF integral das comps 11 e 12 na sombra. Na 12, exclusivamente redução da 8069 nas nove pessoas e nos 58 dias autorizados, com alvo de 2.267 → 797 minutos. `app/docs/CORTES.md:953,957,962`.
- Foto da competência 11 antes e depois do pouso, com diferenças encaminhadas ao DP. `app/docs/LEIS.md:161`.

Resultados dessas medições [nao verificado].

Uma volta, testes nas pistas, DIFF antes do opus final e pouso próprio depois do cb1. Qualquer condição do aval que falhe implica `PAREI !` com os números. `app/docs/CORTES.md:957-962`; `CLAUDE.md:31-32`.

## 22/12 01:20 · sessao d754c3759299 · - · - · origem=Ronald (tmux)

A sonda pode usar `autoridade_do_periodo` para reproduzir a apuração em memória, incluindo suas fatias, e `turnos_do_colab` para obter o relógio independente do histórico inteiro. `particionar_ft` e `_rubricas_da_particao_ft` calculam a promoção para HE de feriado sem lavrar registros. [espelho.py:1031–1257](app/ponto/services/espelho.py), [turnos.py:1864](app/ponto/turnos.py), [regras.py:398](app/ponto/calculador/regras.py), [alimentacao.py:379](app/ponto/calculador/alimentacao.py).

O caminho adicional importante é a saída absorvida como intervalo pelo template. O fechamento limita a entrada do motor à competência e às suas bordas, enquanto o pareamento que conhece todo o histórico considera a última batida efetiva do colaborador. Isso pode deixar o segundo par aberto no motor e fechado na testemunha. O resgate dos pares fechados de turno aberto percorre `resultado.periodos`, excluindo `periodos_ft`. [fechamento.py:309](app/ponto/services/fechamento.py), [motor_calculo_v2.py:506](app/ponto/motor_calculo_v2.py), [turnos.py:1091](app/ponto/turnos.py), [turnos.py:1356](app/ponto/turnos.py), [motor_calculo_v2.py:2838](app/ponto/motor_calculo_v2.py).

Os discriminantes são os marcos de intervalo do template, DNA, batidas posteriores à saída absorvida, fatia efetivamente atribuída, decisão HE inclusive recusa revogada do sistema, cadastro da janela HE e certeza da escala por competência. [escala/models.py:51](app/escala/models.py), [motor_calculo_v2.py:1570](app/ponto/motor_calculo_v2.py), [motor_calculo_v2.py:1545](app/ponto/motor_calculo_v2.py), [escala_certa.py:19](app/escala/services/escala_certa.py).

Enviei ao agente principal o algoritmo do censo, os campos e filtros dos modelos, os pontos de instrumentação e a classificação das causas. Nenhum arquivo foi alterado.

## 22/12 01:19 · sessao b02b715fb3a5 · - · - · origem=Ronald (tmux)

O fechamento compõe o resultado por vínculo dono da célula, usando o dia como unidade de seleção. A sobreposição 1415/1416 não explica, isoladamente, a perda de um par dentro do mesmo dia. `app/ponto/services/fechamento.py:237-241,278-311,393-444`.

O bloqueio de feriado depende da combinação de janela vigente, previsto zero, escala certa e decisão:

- Sem decisão, consulta bem-sucedida, feriado 6x1: libera.
- Autorizado: libera.
- Recusa administrativa vigente ou recusa do sistema, inclusive revogada: bloqueia.
- Consulta de decisões indisponível: bloqueia.
- Folga sem escala certa: escapa do bloqueio, podendo receber dobra na classificação da competência 11.

`app/ponto/motor_calculo_v2.py:1545-1676`, `app/ponto/calculador/regras.py:370-376,398-455`, `app/ponto/tests/test_feriado_l097_c11.py:166-221`.

A recusa vigente que mantém o bloqueio está expressamente prevista no corte de 28/11, e a recusa automática revogada no complemento de 29/11. `app/docs/PROMPTS.md:3251,3302-3303`, `app/docs/LEIS.md:117`.

O mesmo resultado alimenta mensal, DiaPago motor e oráculo. A concordância entre os dois DiaPago pode reproduzir a perda anterior à lavratura. `app/ponto/services/fechamento.py:1215-1251,1441-1532`, `app/ponto/services/dia_pago.py:197-283`.

A sonda deve capturar `apurar_por_fatia` e `particionar_ft` durante `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)`, com guarda SQL de SELECT. Essa execução deriva mensal em memória e não executa a lavratura. `app/ponto/services/fechamento.py:648-672,744-746,1104,1166-1184,1371-1377,1441-1442,1606-1609`.

Para a frota, a comparação do trabalhado deve usar a ata da célula ou o juiz de turnos, pois a grade do DiaPago exclui a folga do mapa de realizado. `app/ponto/services/cartorio.py:770-787`, `app/ponto/turnos.py:690-778`, `app/ponto/services/dia_pago.py:414-434`. Contagens e causas individuais de produção [nao verificado].

## 22/12 01:19 · sessao 644cea7111a5 · - · - · origem=Ronald (tmux)

**Achado principal.** A combinação entre absorção da última saída como intrajornada e limite da janela de batidas explica precisamente a forma dos três resultados, condicionada aos horários de pausa e batidas posteriores ainda [nao verificado].

- `app/ponto/turnos.py:1363–1383` absorve a saída próxima do marco de pausa mesmo com `is_intervalo=False`. O pós-processamento só fecha essa saída se houver outra batida posterior no universo consultado (`turnos.py:1155–1173`). O motor passa apenas o recorte de batidas (`motor_calculo_v2.py:556–559`), enquanto a autoridade em `turnos.py:1958–1961` recebe também o provedor da última batida.
- Se o corte da empresa for 21, a competência 11 termina em 20/11, com margem até 21/11. Consultar a batida posterior dentro desse recorte e os marcos de pausa do vínculo e DNA distingue A em 02/11 de A em 20/11, e pode explicar a perda exclusivamente do segundo par de B. `ponto/janelas.py:9–33,48–69`, `ponto/services/fechamento.py:317–318,394–418`, `escala/utils.py:85–109`.
- Período aberto vale zero (`motor_calculo_v2.py:3568–3573`). O resgate dos pares fechados de turno aberto percorre exclusivamente `resultado.periodos` (`motor_calculo_v2.py:2862–2865`), ficando os períodos de folga fora desse resgate (`motor_calculo_v2.py:2817–2843`). O juiz de realizado encontra a última S após E inclusive em turno aberto (`turnos.py:592–605,717–754`), explicando a coexistência de fato completo com pagamento inferior.
- Ausência de decisão HE, por si, deixa passar o feriado de folga certa em ciclo 6x1. Estado `nao` vigente ou de origem sistema, mesmo revogado, e falha na consulta de decisões permitem bloqueio integral se as demais condições da janela existirem. `motor_calculo_v2.py:1570–1676`. A decisão do mesmo dia não explica perda seletiva de um dos dois pares.
- A sobreposição de vínculos não divide duas batidas do mesmo dia entre vínculos. Domina o carimbo da célula dentro da vigência (`escala/alimentacao.py:281–298`), portanto 1416 no fato anexado. A classificação de folga consulta `CelulaDia.trabalha` (`escala/models.py:1234–1243`).
- A folga em feriado do 6x1 entra na rubrica de feriado pela partição e soma do fechamento (`calculador/regras.py:370–376,424–455`, `services/fechamento.py:1222–1242`). Escala incerta também preserva a dobra de feriado do ciclo, segundo a partição desta versão. A pausa pré-assinalada fica excluída na folga (`motor_calculo_v2.py:2094–2107`).
- A regra da dobra deduz somente o intervalo suprimido indenizado (`motor_calculo_v2.py:779–817`). Considerando os horários fornecidos e a pausa efetivamente batida, os valores de referência são 4,09 h, aproximadamente 3,93 h e aproximadamente 7,38 h. Os segundos exatos dos dois últimos resultados permanecem [nao verificado].

O registro `DiaPago.versao_motor`, `detalhe` e `lavrado_em` pode distinguir diferença de versão/lavratura (`ponto/models.py:378–385`). O realizado da ata ou do juiz de turnos é a referência para a frota, pois `DiaPago.minutos_realizados` tem teto pelo previsto (`ponto/models.py:350–356`).

## 22/12 01:17 · sessao 2d5a960c6080 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: reconferir a cl1 sobre a geometria atual e fechar a fronteira do DiaPago antes do credito parcial | onde: app/ponto/services/fechamento.py:253,1224,1487

CONTAGEM: lugares 12 | construcoes 10 | perguntas de lei 1 | conflitos 5

# 1. Censo conferido

A contagem correta é **30 lugares registrados, sendo 14 no motor e 16 fora dele**. Dos 16 externos, quatro possuem construção em outra cópia, deixando 12 pendentes. Portanto, faltam 26 lugares no conjunto da obra. A correção da contagem de 23 para 26 já consta no RELATO. (`app/ponto/tests/test_contract_no_batida_date.py:173-345`, `app/docs/RELATO.md:14`)

## Lugares em cópia

| Lugar | Conferência na cópia examinada | Dependência das pendências |
|---|---|---|
| `disputa_emissao.py:810` | Expressão civil ainda presente. Construção jga6 em outra cópia. | Grade e cartório precisam conservar a mesma identidade do turno. |
| `disputa_emissao.py:811` | Expressão civil ainda presente. Construção jga6 em outra cópia. | Mesma dependência. |
| `calculador/nucleo.py:141` | Fallback civil ainda presente. Construção jga6 em outra cópia. As linhas 80, 123 e 125 são comentários. | A APOSENTA precisa preservar o ramo de pares já julgados. |
| `folha/export.py:518` | Conversão civil ainda presente, com endereço da jornada publicado separadamente em 527-530. Construção gd. | As guardas físicas de JANELAS podem aproveitar a mesma distinção entre ocorrência e jornada. |

Fontes da situação das cópias: `app/docs/RELATO.md:14,966,970,1476,1532`. O conteúdo efetivo dos commits 686c64af0 e 9a3d7bc21 está [nao verificado].

## A lista está completa?

**Como reprodução das entradas J da catraca, sim. Como censo semântico de todos os possíveis segundos juízes, há dois achados adicionais.**

| Achado | Situação |
|---|---|
| `app/ponto/services/adesao.py:39-45`, `data_de_adesao` | Responde pela data civil da primeira batida viva. Fora do registro J. Busca textual encontrou somente chamadores de teste. Cabe retirada pela L-111, após conferir leitores dinâmicos. |
| `app/escala/utils.py:843`, `montar_grade_prevista` | Segundo destino civil de sobra, classificado E na catraca. O builder permanece acessível pelo caminho legacy em 1112 e 2249-2255. Sua classificação como mera exibição precisa ser provada. |

A flag `GRADE_POR_TURNO` tem default verdadeiro, mas o valor efetivo em produção está [nao verificado]. (`app/config/settings/base.py:160-166`, `app/ponto/tests/test_contract_no_batida_date.py:233`, `app/docs/LEIS.md:139`)

Há ainda dois pontos que devem acompanhar a construção da grade:

- As sobras alinhadas são publicadas em `app/escala/utils.py:1904`. A reconciliação posterior procura a saída pela aritmética da véspera/dia seguinte em 2114-2127.
- O vigia procura a sobra na linha civil em `app/ponto/services/vigia_pareador_celula.py:84-89,111`. A junção jga6 deliberadamente devolveu esse trecho à origem porque a grade continuava civil. (`app/docs/RELATO.md:970`)

A abertura intermitente também utiliza indexação civil. O corte autoriza a primeira marca livre sem âncora a abrir jornada com protesto. A equivalência integral desse caminho com o mapa do juiz permanece [nao verificado]. (`app/escala/utils.py:1664,1685-1719`, `app/docs/CORTES.md:747`)

A ausência desses achados no contador principal decorre do alcance lexical da catraca. Ela reconhece formas determinadas de conversão e lookup, além de expressões legadas explicitamente cadastradas. (`app/ponto/tests/test_contract_no_batida_date.py:48-83,110-142`)

# 2. Autoridades e regras comuns

Usarei **T1** como referência ao juiz existente `dia_das_batidas`, conforme o contrato em `app/ponto/turnos.py:3027-3054`.

| Situação | Resposta escrita |
|---|---|
| Batida reclamada por turno | Dia daquele turno. L-085. (`app/docs/LEIS.md:119`) |
| Batida viva sem reclamante | Dia físico, por decisão do próprio T1. (`app/ponto/turnos.py:3030-3034`, `app/docs/CORTES.md:418`) |
| Batida retratada | Excluída da apuração. L-025. (`app/docs/LEIS.md:76`) |
| PK sem resposta | Desconhecimento declarado. L-001, L-002 e L-085. (`app/docs/LEIS.md:59-60,119`) |
| Período com dia publicado | Leitura por identidade do período. (`app/ponto/motor_calculo_v2.py:318,3076`) |
| Dia conhecido sem par | Zero declarado para a apuração, com a palavra cabível na apresentação. L-102 e L-103. (`app/docs/LEIS.md:130-131`) |
| Competência exportada | Proteção expressa desta obra. (`app/docs/CORTES.md:934`) |

As tabelas seguintes expressam minutos de trabalho ou desconto, conforme a pergunta de cada lugar. Nos exemplos de jornada sem pausa, considero cadastro que admite esse expediente. Adicional noturno, HE, intervalo e demais rubricas seguem o cadastro e a régua aplicável. L-031, L-032, L-034, L-086 e L-097. (`app/docs/LEIS.md:79-84,117,120`)

# 3. Os 12 lugares pendentes

## 3.1. ESCALA — destino da sobra

**Local:** `app/escala/utils.py:1969`, `montar_grade_prevista_periodo_por_turno`.

**Decisão atual e efeito.** A marca ainda não consumida recebe uma linha pela data civil. Pode preencher slot de intervalo, ser publicada como órfã ou ficar fora da grade. Isso alcança tela, ata e cobrança. (`app/escala/utils.py:1962-2001,2033-2049`)

**Juiz.** A montagem já dispõe de turnos na pré-passagem e faz julgamento posterior com a ata corrente. Deve conservar o mapa por PK da passagem correspondente. A PK sem cobertura precisa ficar identificada como desconhecida, preservando sua existência. (`app/escala/utils.py:1582-1604,2013-2049`, `app/ponto/turnos.py:3027-3054,3220-3235`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| D 23:50–07:50. E00:02/S07:50 de D+1, ambas reclamadas por D. | D recebe 468 min de trabalho bruto e D+1 recebe zero desse turno. L-085. (`app/docs/LEIS.md:119`) |
| D 19:00–07:00, E19:00/S06:55, com E06:54 espúria sem reclamante. | Preservar o par de 715 min brutos em D. Publicar a sobra em D+1, sem fabricar intervalo. L-025, L-031 e L-085. (`app/docs/LEIS.md:76,79-82,119`, `app/docs/CORTES.md:418`) |
| S09:00 de D+1 genuinamente órfã. | D+1, zero de trabalho pareado e marca conservada. L-102/L-103. (`app/docs/LEIS.md:130-131`) |
| Duas ocorrências coincidentes. | Conservar ambas as identidades e o dia que T1 der a cada uma. (`app/ponto/turnos.py:3043-3054`) |
| S na borda inicial de ausência parcial. | Preservar a direção da marca e o dia julgado, sem transformar saída em entrada. (`app/docs/LEIS.md:121`, `app/ponto/turnos.py:2737-2765`) |

**Leitores:** cartório `app/ponto/services/cartorio.py:1388,1629`; razões da sobra `app/escala/utils.py:1028-1059,2234-2235`; vigia `app/ponto/services/vigia_pareador_celula.py:86-111`; apresentação `app/escala/services/leitor_celula.py:314-327`.

**Desde os laudos:** a cópia continua com o destino civil. As provas PK72/83 descritas em x_7/x_9 pertencem às construções anteriores. O teste atual em `app/escala/tests/test_razao_sobra_fonte.py:101-125,142-162` tem outros controles. Permanecem as expectativas antigas das duas famílias de tela em `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246` e `app/ponto/tests/test_parcial_borda_v2_direcao.py:263-278`.

**Conflito:** O121, por significado, nos leitores de ata, cartório e calendário. O vigia precisa acompanhar a mudança da grade. (`app/docs/RELATO.md:970`, `app/ponto/services/cartorio.py:1388`)

**Veredito:** trocar a leitura em construção própria, levando sobras alinhadas, livres, reconciliação e vigia. Recensear o caminho legacy na mesma construção. O teto anterior da ga4 foi consumido. (`app/docs/CORTES.md:933-934`, `app/docs/RELATO.md:68,970`)

---

## 3.2. ORÁCULO — agrupamento por sequência

**Local:** `app/ponto/calculador/nucleo.py:241`, `minutos_do_oraculo`.

**Decisão atual e efeito.** O agrupador próprio escolhe o dia pelo primeiro timestamp, depois soma pares, pausas, envelope e horas. Alimenta diagnóstico e listas administrativas. (`app/ponto/calculador/nucleo.py:163-258`)

**Juiz.** A entrada desse ramo contém somente timestamps. O carregador tem o colaborador e poderia conservar as PKs antes de consultar T1. Para um grupo legado com marcas atribuídas a jornadas diferentes, trocar somente sua chave seria insuficiente. (`app/ponto/management/commands/e6_oraculo.py:155-163`, `app/ponto/turnos.py:3027-3062`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| Dois plantões 23:50–07:50. E/S00:02–07:50 e 00:10–07:50 nas madrugadas seguintes. | D=468, D+1=460, D+2=0 desse trabalho. L-085. (`app/docs/LEIS.md:119`) |
| Jornada 12:38–21:00, terceira marca intermediária às 17:00, com as pontas julgadas pelo marco. | 502 min do par julgado. L-087. (`app/docs/LEIS.md:121`) |
| Jornada D 18:53–07:00, pausa 01:00–02:00. | 667 min de trabalho e 60 de pausa em D. L-085, CLT art. 71 e L-031/L-032. (`app/docs/LEIS.md:79-82,119`) |
| Par fechado seguido de entrada solta. | Manter o trabalho fechado e declarar a abertura. L-088. (`app/docs/LEIS.md:122`) |
| PK desconhecida ou retratada. | Desconhecida declarada; retratada excluída. L-002/L-025. (`app/docs/LEIS.md:60,76`) |

**Leitores:** `app/ponto/management/commands/e6_oraculo.py:155-212`; `app/ponto/management/commands/diff_calculador.py:331-365,448`; `app/escala/services/cadastro_realidade.py:240,592,1390`; `app/ponto/services/teto_na_lista.py:72`; `app/ponto/services/cxr_na_lista.py:99`; `app/ferias/management/commands/listar_ferias_com_batida.py:53`.

**Desde x_4:** o oráculo de `InsumosDoDono` passou a ser propriedade cached e existe um caminho de dados batidos já atribuídos para determinados casos de cadastro. O ramo por sequência continua vivo nos demais usos. (`app/ponto/management/commands/e6_oraculo.py:133-163,197-212`)

**Conflito:** junção jga6 no mesmo arquivo e na catraca. Preservar o ramo de pares julgados em construção.

**Veredito:** esperar **APOSENTA-ORACULO** e migrar os leitores sobreviventes da L-099. A retirada do comando isoladamente deixaria o agrupador vivo. A dependência registrada atualmente é INTERVALO e TOLERANCIA. (`app/docs/BACKLOG.md:2948`, `app/docs/LEIS.md:124,139`)

---

## 3.3. JANELAS — competência fechada

**Local:** `app/ponto/janelas.py:96`, `competencia_fechada`.

**Decisão atual e efeito.** Verifica a competência física e, quando informado, o dia do turno. Sem `data_turno`, a autorização de escrita depende apenas da competência civil. (`app/ponto/janelas.py:87-104`)

**Juiz.** O flip já entrega T1. O escritor de batida dispõe de instante, tipo e colaborador e pode consultar a tentativa pelo próprio T1. Datas administrativas precisam de entrada explícita própria. (`app/ponto/services/flip_batida.py:38-45`, `app/ponto/registro_batida.py:185-210`, `app/ponto/turnos.py:3070-3096`)

| Cadastro e fato | Resposta pela regra |
|---|---|
| Corte 21. Turno 20/11 19:00–21/11 02:00. Novembro fechado. | Recusar ajuste. Jornada de 420 min brutos em 20/11. L-085/L-090. (`app/docs/LEIS.md:119,125`, `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`) |
| Mesmo turno, dezembro fechado. | Recusar igualmente, pela guarda física. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`) |
| Ambas abertas. | Guarda permite. O dia continua 20/11. Mesmo fundamento. |
| Ajuste sem dia julgado. | Desconhecimento declarado e ajuste sem autorização civil automática. L-001/L-002. (`app/docs/LEIS.md:59-60`) |
| Batida de chão. | Registrar o fato segundo L-030. (`app/docs/LEIS.md:78`) |
| Folga administrativa nas pontas da competência. | Consultar as competências das datas declaradas. L-090. (`app/docs/LEIS.md:125`) |

**Leitores:** `app/ponto/registro_batida.py:202-210`; `app/ponto/services/flip_batida.py:38-45`; `app/chamados/services/materializacao.py:913-931,1683-1693`; `app/escala/management/commands/lavrar_foto_folgas.py:85-98`.

**Desde x_5:** o contrato central persiste. As portas atuais de justificativa e veredito já tratam determinadas recusas de materialização. Ainda existem ajustes que chegam sem dia explícito. (`app/ponto/services/justificativa.py:371-387,701-717`, `app/ponto/services/veredito_celula.py:493-500`, `app/chamados/services/acoes_chamado.py:36-68`)

**Conflito:** O121 e LOTE, por significado, na igualdade entre testemunha e materialização. Sobreposição textual específica em `materializacao.py` [nao verificado].

**Veredito:** reclassificar J→P após separar a guarda de marca da guarda administrativa e tornar obrigatório o dia julgado da primeira. Preservar integralmente a guarda dupla.

---

## 3.4. PROPOSITOR — completude posicional

**Local:** `app/ponto/propositor.py:364`, `dia_posicional_completo`.

**Decisão atual e efeito.** Seleciona marcas pela data civil e consulta os marcos do template vigente. A resposta pode vetar a representação de turno aberto e, consequentemente, uma cobrança. (`app/ponto/propositor.py:341-368`)

**Juiz.** T1 entrega a seleção por PK. `primeiro_furo_posicional` recebe as marcas ordenadas. A substituição isolada do coletor ainda precisa respeitar o novo contrato D7, especialmente o DNA e a jornada observada. (`app/ponto/propositor.py:277-338`, `app/docs/CORTES.md:747,934`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| D−1 18:00–02:00, D 09:00–13:00, quatro pontas presentes. | D−1=480, D=240 min brutos. O dia D possui suas duas pontas. L-085. (`app/docs/LEIS.md:119`) |
| Mesmo cadastro sem S13:00. | D permanece aberto. Nenhum minuto de saída inventado. L-088. (`app/docs/LEIS.md:122`) |
| Tipos gravados invertidos, posição inequívoca. | Preservar os pares julgados pelos marcos. L-087. (`app/docs/LEIS.md:121`) |
| Marca retratada. | Excluir da apuração posicional. L-025. (`app/docs/LEIS.md:76`) |
| Ausência de resposta T1 ou posição ambígua. | Ausência de prova de completude. L-002. (`app/docs/LEIS.md:60`) |

**Leitor direto:** `app/chamados/reconciliador.py:113-115`, com efeitos nas portas de representação e retratação em 119-142 e 562-607.

**Desde x_3/x_6:** os rascunhos prop4/dna1 ainda não aparecem no coletor desta cópia. Houve mudança expressa de ordem, pois D7 passou a ser o último sítio da DIA. (`app/ponto/propositor.py:341-368`, `app/docs/CORTES.md:934`)

**Conflito:** nenhum arquivo direto no x_2, além da catraca compartilhada. Dependência expressa das fatias do motor.

**Veredito:** esperar D7. Construir depois dos 14 lugares do motor, conforme o aval vigente.

---

## 3.5. CARTÓRIO — piso de adesão

**Local:** `app/ponto/services/cartorio.py:1437`, `_julgar_colab_corpo`.

**Decisão atual e efeito.** A primeira batida viva da vida define o piso pela data civil. O supra-juiz usa esse piso para decidir pré-adoção. (`app/ponto/services/cartorio.py:1435-1437,1749`, `app/ponto/supra_juiz.py:344,398-416`)

**Juiz.** T1 pode devolver o histórico inteiro. Deve-se utilizar a resposta da primeira PK apurável em ordem cronológica. O menor dia existente no mapa pode corresponder a outra marca. (`app/ponto/turnos.py:3158-3160,3230-3235`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| Primeira jornada D 23:50–07:50. E00:02/S07:50 de D+1. | Piso D, jornada de 468 min brutos. L-085. (`app/docs/LEIS.md:119`) |
| Primeira marca retratada, primeira viva D+2. | Piso dado por T1 para a primeira viva; D sem fato permanece pré-adoção quando cabível. L-025. (`app/docs/LEIS.md:76`) |
| Primeira PK recebe D+1, uma PK posterior recebe D. | Piso D+1 conforme a primeira ocorrência. Controle existente. (`app/ponto/tests/test_pisos_adesao_f5.py:292-305`) |
| Nenhuma marca viva. | Ramo nunca bateu, sem fabricar piso. (`app/ponto/services/cartorio.py:1438-1515`) |
| Falha do julgamento histórico. | Desconhecimento, distinto de histórico vazio. L-002. (`app/docs/LEIS.md:60`) |

**Leitores:** `app/ponto/supra_juiz.py:344,398-416,535`; lavratura e emissão em `app/ponto/services/cartorio.py:2119-2227`.

**Desde x_6/x_8:** o recuo para a origem é confirmado. O piso continua civil, agora em 1437. O efeito financeiro ou de cobrança do caso de primeira jornada completa continua [nao verificado], pois pré-adoção depende dos demais fatos da célula.

**Conflito:** O121 altera exatamente `_julgar_colab_corpo` nos trechos próximos de 1433-1435, conforme x_2. Conflito de texto e significado.

**Veredito:** trocar a leitura após resolver O121. Incluir a retirada de `adesao.data_de_adesao` se confirmado o saldo de zero chamadores produtivos, pela L-111. (`app/ponto/services/adesao.py:39-45`, `app/docs/LEIS.md:139`)

---

## 3.6. CRÉDITO PARCIAL — dia do atraso

**Local:** `app/ponto/services/credito_parcial.py:77`, `dia_do_periodo`.

**Decisão atual e efeito.** Agrupa o atraso pela entrada civil e abate créditos declarados no mesmo dia. O resultado reduz diretamente o atraso mensal e alimenta a lavratura diária. (`app/ponto/services/credito_parcial.py:73-102`, `app/ponto/services/fechamento.py:1265-1268`)

**Juiz.** O chamador já dispõe de `resultado.dia_da_jornada[id(p)]`. Um período isolado sem mapa não possui identidade suficiente para recuperar inequivocamente suas marcas. (`app/ponto/motor_calculo_v2.py:208-267,318`, `app/ponto/services/fechamento.py:1265-1268`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| D 23:50–07:50, E00:20/S07:50 em D+1; atraso apurado de 30 min; crédito de 30 em D. | D=450 min brutos, atraso líquido zero. L-085/L-093 e CREDITO-NO-PROPRIO-DIA. (`app/docs/LEIS.md:113,119`, `app/docs/TICKETS.md:1108`) |
| Mesmo período, crédito em D+1. | D conserva os 30 min de atraso. Mesmo fundamento. |
| Crédito de 60 para atraso de 30, ambos em D. | Usar 30 min. Excedente sem transferência. (`app/docs/TICKETS.md:1108`) |
| Período sem dia, atraso positivo e crédito potencialmente aplicável. | Dia desconhecido. Quantia financeira sem solução escrita completa, questão 1 abaixo. |
| Período sem atraso. | Zero de alteração pelo abatimento. (`app/docs/LEIS.md:113`) |

**Leitores:** `app/ponto/services/fechamento.py:1265-1268,1454-1466`; `app/ponto/services/dia_pago.py:293-298`.

**Desde x_6:** o chamador permanece com o mapa disponível e continua chamando o agrupador civil. O corte posterior manda o crédito esperar o fechamento. (`app/docs/CORTES.md:937`)

**Conflito:** O121 no arquivo consumidor `fechamento.py`, por significado.

**Veredito:** trocar a leitura depois da fronteira de fechamento e do tratamento de dia desconhecido. Retirar o helper civil quando perder a finalidade.

---

## 3.7. DIA-PAGO — fallback do dia do período

**Local:** `app/ponto/services/dia_pago.py:132`, `_dia_de`.

**Decisão atual e efeito.** Lê o mapa quando disponível, retornando à entrada civil se a identidade estiver ausente. A chave afeta linhas diárias, agrupamento de dobra de feriado e testemunhas do TXT. (`app/ponto/services/dia_pago.py:109-157,198,250,262,276`)

**Juiz.** O mapa chega aos chamadores produtivos encontrados. Falta de identidade nele deve declarar cobertura incompleta. O período isolado não transporta PKs suficientes para outro casamento. (`app/ponto/motor_calculo_v2.py:208-267,318`, `app/ponto/services/fechamento.py:1231,1454-1466`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| 12x36, D 23:50–07:50 e folga D+1. E00:02/S07:50. | 468 min brutos em D. Nenhuma folga trabalhada fabricada em D+1. L-085/L-086. (`app/docs/LEIS.md:119-120`) |
| Véspera de feriado, turno 18:00–22:00 e 03:00–07:00 reconhecido como uma jornada. | 480 min de trabalho na véspera, sem dobra causada pela madrugada civil. L-085/L-086. |
| Mesmo turno, mapa incompleto, mensal já validamente apurado. | Preservar mensal e lavra anterior; declarar falta de cobertura diária. (`app/docs/CORTES.md:934`, `app/docs/LEIS.md:60,115`) |
| FT sem dia indispensável à classificação da própria rubrica mensal. | Questão 1. |
| Ausência real de período, com furo ou ajuste já identificado por dia. | Preservar a lavra do fato conhecido. L-088/L-095. (`app/docs/LEIS.md:115,122`) |

**Leitores:** `app/ponto/services/dia_pago.py:151,198,250,262,276`; `app/ponto/calculador/alimentacao.py:387,390,401,412`; `app/folha/porta_export.py:108,346`; `app/ponto/services/fechamento.py:1231,1454-1491`.

**Desde x_4/x_8:** duas constatações i

[truncado em 20000 de 67711 caracteres]

## 22/12 01:16 · sessao f7ae140f5fb5 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir os itens (3) e (6) do aval antes do construtor | onde: app/ponto/services/fechamento.py:39-54

A cura aritmética está fundamentada. Há dois impedimentos ao cumprimento literal do aval. A competência 11 continua alcançável por recálculo automático e o caso 22 já apresenta uma divergência entre motor e calculador que a alteração exclusiva do teto não resolve. `app/ponto/services/fechamento.py:2256-2264`, `app/ponto/motor_calculo_v2.py:3055-3077`, `app/ponto/calculador/regras.py:224-284`.

A identidade do HEAD está [nao verificado]. A cópia disponibilizada não permite consultar o histórico Git.

## 1. Conferência das premissas

| Premissa | Resultado | Prova |
|---|---|---|
| Sítio da cura | Confere. A função começa na linha 1150. A operação a corrigir está na linha 1337 | `app/ponto/motor_calculo_v2.py:1150,1335-1337` |
| Previsto bruto na duração | Confere | `app/escala/models.py:335-354`, `app/escala/utils.py:2434-2485` |
| Pausa batida retirada do trabalhado | Confere, quando passa pelo gatilho do respectivo motor | `app/ponto/motor_calculo_v2.py:3137-3162,3599-3622` |
| Teto compartilhado | Confere | `app/ponto/calculador/regras.py:115,281` |
| Apenas 8069 muda | Possível pelo isolamento da operação aritmética. Resultado efetivo [nao verificado] | `app/ponto/motor_calculo_v2.py:1335-1355` |
| Impacto de 9 pessoas, 58 dias, 1.470 min | Informado em x₂ D.1 e registrado no BACKLOG. Confirmação independente [nao verificado] | `app/docs/BACKLOG.md:1774` |
| Ordem e autorização do motor | Conferem com o corte mais recente | `app/docs/CORTES.md:951-963` |

### Chamadores e leitores

Os três chamadores internos estão corretos.

- `MotorBase.calcular_mes` — `app/ponto/motor_calculo_v2.py:3077`.
- `MotorTurnoPartido.calcular_mes` — `app/ponto/motor_calculo_v2.py:3548`.
- `MotorComercial.calcular_mes` — `app/ponto/motor_calculo_v2.py:3882`.

Os quatro arquivos do item (3) também conferem.

| Arquivo | Papel |
|---|---|
| `app/ponto/calculador/regras.py:115-176,281` | Empresta o método e constrói sua fronteira |
| `app/ponto/calculador/alimentacao.py:249-341,599-649` | Alimenta `do_dia` |
| `app/ponto/calculador/periodo.py:432-475,821-849` | Alimenta `reler` |
| `app/ponto/services/credito_parcial.py:80-101` | Consome o atraso depois do teto |

**Faltam no item (3)** as seguintes autoridades e leitores que precisam ser conferidos pelo DIFF ou pela prova de integridade.

- Cadastro efetivo e julgamento da pausa — `app/ponto/juiz_batida.py:136-188`, `app/escala/models.py:1313-1359`, `app/ponto/turnos.py:485-530`.
- Composição das fatias e fechamento — `app/ponto/services/fechamento.py:120-130,422-435,1261-1269`.
- Lavratura, espelho, exportação e cartão — `app/ponto/services/dia_pago.py:200-210`, `app/ponto/services/espelho.py:117-118`, `app/folha/export.py:400-417`, `app/relatorios/cartao_pela_celula.py:264-265`.
- Medição do calculador — `app/ponto/management/commands/diff_calculador.py:292-293`.

### Testes [nao verificado]

Os sete módulos nomeados no aval existem.

| Módulo | Referência de teste | [nao verificado]
|---|---|
| `test_l093_trabalhado_real.py` | `app/ponto/tests/test_l093_trabalhado_real.py:92,110` |
| `test_abono_parcial_abate_a_ponta.py` | `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:188,281` |
| `test_fronteira_pontualidade_completa.py` | `app/ponto/tests/test_fronteira_pontualidade_completa.py:68,92` |
| `test_o271_pontualidade_no_comercial.py` | `app/ponto/tests/test_o271_pontualidade_no_comercial.py:65,89` |
| `test_o280_bateria_da_lei.py` | `app/ponto/tests/test_o280_bateria_da_lei.py:4070,6058` |
| `test_pontualidade_em_turno_aberto.py` | `app/ponto/tests/test_pontualidade_em_turno_aberto.py:78,143` |
| `test_s5b_regra_pontualidade.py` | `app/ponto/tests/test_s5b_regra_pontualidade.py:174,185` |

Acrescentar expressamente aos testes do aval: [nao verificado]

- `test_l093_teto_pontualidade.py` — `app/ponto/tests/test_l093_teto_pontualidade.py:90-115`.
- `test_intervalo_pre_assinalado_contrato.py` — `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:617-733`.
- `test_par_relampago_nao_se_julga.py` — `app/ponto/tests/test_par_relampago_nao_se_julga.py:54-96`.
- `test_s5b_porta_unica.py` — `app/ponto/tests/test_s5b_porta_unica.py:49,73,103`.
- `test_intervalo_piso_art71_cadastro.py` — `app/escala/tests/test_intervalo_piso_art71_cadastro.py:105,227`.

Execução dos testes [nao verificado]. [nao verificado]

## 2. Lei viva e divergências da tabela

**DECIDIDO PELA LEI L-032 e L-093: regra (1) correta | contestável.** A obrigação contratual usada pelo teto deve considerar a pausa cadastrada. A pausa efetivamente descontada determina a aplicação desta fatia. `app/docs/LEIS.md:82,113,138`.

A lista de preservação do item (2) é compatível com o corte específico para jornada curta e com a tolerância vigente da intrajornada. `app/docs/CORTES.md:768,942,956`.

Há correções necessárias na leitura do gabarito.

| Caso | Correção do texto |
|---|---|
| 14 | A conta contratual hipotética resulta em 390 min. O comportamento preservado nesta cura é 330 min, considerando o trabalhado atual integral de 330 e previsto 660. Execução [nao verificado]. `app/ponto/motor_calculo_v2.py:3137-3155,1335-1337` |
| 17, 20, 25 | A valoração da pausa por duração sem batida pertence à outra fatia. Preservar as pontas atuais. `app/docs/CORTES.md:955-956`, `app/ponto/motor_calculo_v2.py:2133-2149,3599-3622` |
| 19 | Preservar 480 min. O caso G5 da bateria fixa expressamente esse resultado para 240 min realizados, sem pausa batida. `app/ponto/tests/test_o280_bateria_da_lei.py:6058-6098` |
| 22 | O motor zera as pontas internas pelo O73. O calculador ainda pode julgá-las. Há divergência concreta, detalhada abaixo. `app/ponto/motor_calculo_v2.py:3055-3077`, `app/ponto/calculador/regras.py:224-284` |
| 31 | Preservar os atuais 0 min. A alteração para 11 min alcançaria a tolerância, expressamente excluída. `app/ponto/motor_calculo_v2.py:60-61,2324-2328`, `app/docs/CORTES.md:956` |

**Texto corrigido para o item (1)**

> Vale o gabarito da 8069 dos casos BATIDA. Nos demais casos, preservam-se os números atuais do motor nesta fatia, incluindo as caracterizações antigas cujo defeito pertence a outra obra.

Fundamento em `app/docs/CORTES.md:955-957` e `CLAUDE.md:31,39-44`.

O novo `!` permite a operação aritmética no teto. A decisão sobre cadastro e reconhecimento da pausa continua pertencendo às autoridades existentes. `app/docs/CORTES.md:816,951`.

A cura irmã perde a prioridade indicada anteriormente no BACKLOG pelo corte mais recente das 01:10. `app/docs/BACKLOG.md:2940`, `app/docs/CORTES.md:960`.

## 3. Predicado exato

Convenções nesta seção e na tabela abaixo:

- **M** = `app/ponto/motor_calculo_v2.py`.
- **J** = `app/ponto/juiz_batida.py`.
- **T** = `app/ponto/turnos.py`.
- **E** = `app/escala/models.py`.
- **U** = `app/escala/utils.py`.

`intra_descontada > 0` isoladamente é insuficiente. O campo também recebe descontos pré-assinalados. `M:250-267,3141-3151`.

O predicado conservador para o corte autorizado deve exigir a conjunção destas condições.

| Condição | Origem |
|---|---|
| Previsto conhecido, superior a 240 min | `M:1376-1433`, `app/docs/CORTES.md:768` |
| Dia contratual de trabalho, sem FT e sem feriado | `M:1077-1086,2796-2839`, `U:2395-2434` |
| Cadastro efetivo por duração, sem janela fixa no dia | `E:241-259,1313-1359` |
| Duração cadastrada `D`, com `0 < D < previsto` | `J:136-188` |
| Exatamente um turno fechado reconhecido pelo juiz e um período normal correspondente | `M:2721,2807-2809`, `app/ponto/adaptador_motor.py:61-82` |
| `p.turno_aberto == False`, entrada e saída completas | `M:1233-1271` |
| `p.pausa_pre_assinalada_min is None` | `M:265-267` |
| `p.intervalos_do_motor` contém a pausa reconhecida | `M:2160`, `T:485-530` |
| `p.intra_descontada > 0` e corresponde à soma dessas janelas efetivamente descontadas | `M:3130-3151,3595-3608` |
| `p.saida_da_base_da_he is None` e `p.minutos_base_da_he is None` | `M:1977-1994` |

A última condição preserva a classe de cauda fora da base, cuja inclusão permanece pendente de conferência, conforme x₂ D.2 [nao verificado].

A conta, exclusivamente para o teto, fica:

```text
P_teto = P - D, quando o predicado responde verdadeiro
P_teto = P, nos demais casos

T_real = soma(trabalhado + minutos_fora_janela)
teto   = max(0, P_teto - T_real)
8069   = min(pontas após abatimento da parcial, teto)
```

Preservam-se a ordem das guardas, o abatimento da parcial e o rateio proporcional. `M:1188-1319,1320-1355`, `app/docs/LEIS.md:113`.

### Cadastro, override e duração batida

- Template com duração e horário fixo simultaneamente declarados deriva modo fixo. O predicado responde falso. `E:241-250,928`.
- Override semanal manda nos horários daquele dia. Se declara pausa fixa, ela fica fora desta cura. Override que suprime a pausa de um template fixo também fica fora. `E:290-317,344-354`.
- Há um cuidado adicional. O ramo comum de `intervalo_cadastrado` pode retornar o primeiro par escalar do template quando existe apenas uma pausa no override. Deve-se consumir a pausa efetiva do dia pela autoridade `EscalaColaborador.pausas_do_dia`, usando o ramo `cadastro=True` do juiz. `J:153-188`, `E:1313-1359`.
- O DNA congela marcos e modo livre, mas o escritor atual não congela `intervalo_duracao_min` nesse registro. Duração histórica divergente do template atual permanece [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:89-112`.
- Quando a pausa batida difere da cadastrada, subtrai-se **D** do previsto. A pausa efetivamente gozada já está em `T_real`. `app/docs/LEIS.md:80,82,113`, `M:3141-3151`.

### Os 33 casos

Valores em minutos de 8069, antes e depois da cura estreita. São os valores sintéticos de x₂ submetidos à leitura estática. A execução integrada de cada caso está [nao verificado].

| Caso | Predicado | 8069 antes → depois | Prova |
|---:|:---:|---:|---|
| 1 | Sim | 30 → 10 | `M:1335-1345,3605-3608` |
| 2 | Sim | 20 → 0 | `M:1335-1345,3605-3608` |
| 3 | Não | 0 → 0 | `U:2469-2485` |
| 4 | Sim | 30 → 20 | `M:1335-1345,3605-3615` |
| 5 | Sim | 0 → 0 | `M:1320-1324,3605-3608` |
| 6 | Sim, se ambas reconhecidas no mesmo turno | 30 → 0 | `T:393-440,527-530`, `M:3605-3608` |
| 7 | Não | 0 → 0 | `U:2469-2485` |
| 8 | Sim | 30 → 0 | `M:3137-3162,1335-1345` |
| 9 | Sim | 20 → 20 | `M:1335-1340` |
| 10 | Não | 20 → 20 | `U:2469-2485` |
| 11 | Sim, com a janela autorizada/desativada da hipótese de x₂ | 30 → 0 | `M:1927-1949,3137-3162` |
| 12 | Sim | 0 → 0 | `M:1320-1324,3141-3155` |
| 13 | Sim, no ramo Comercial | 20 → 20 | `M:3602-3608,1335-1340` |
| 14 | Não | 330 → 330, condicionado à geometria | `M:3137-3151,1335-1337` |
| 15 | Não | 30 → 30 | `M:2147,3137-3151` |
| 16 | Não | 0 → 0 | `M:3137-3162` |
| 17 | Não | 30 → 30 | `M:1320-1337,3141-3151` |
| 18 | Não | 20 → 20 | `app/docs/CORTES.md:768` |
| 19 | Não | 480 → 480 | `app/ponto/tests/test_o280_bateria_da_lei.py:6058-6098` |
| 20 | Não | 0 → 0 | `M:3599-3622` |
| 21 | Não | 0 → 0 | `M:1233-1271` |
| 22 | Não | Motor 0 → 0 | `M:3055-3077` |
| 23 | Não | 0 → 0 | `T:482,527-530`, `M:3141-3151` |
| 24 | Não | 15 → 15 | `M:1272-1319` |
| 25 | Não | 0 → 0 | `M:1946-1949,3137-3162` |
| 26 | Não | 0 → 0 | `M:2796-2839` |
| 27 | Não | 0 → 0 | `M:1018-1040` |
| 28 | Não | 0 → 0 | `M:3189` |
| 29 | Não | 0 → 0 | `M:60-61,2324-2328` |
| 30 | Não | 0 → 0 | `M:60-61,2324-2328` |
| 31 | Não | 0 → 0 | `M:60-61,2324-2328` |
| 32 | Não | 0 → 0 | `M:3218-3228` |
| 33 | Não | 0 → 0 | `M:3218-3228` |

No caso 11, se a janela produzir uma cauda registrada separadamente, o predicado conservador responde falso. A condição da autorização de HE deve estar explícita no teste desse caso. `M:1927-1949,1988-1994`. [nao verificado]

### Bloqueio concreto no caso 22

Com os dois períodos verdadeiros do gabarito, 07–08 e 18–19:

- O motor elimina a antecipada do primeiro bloco e o atraso do segundo pelo O73. Resultado esperado de 8069 igual a zero. `M:3055-3077`.
- O calculador entrega ambos os períodos contra os marcos externos 07–19. A primeira saída pode produzir 660 min de antecipada, limitada pelo teto a `720 − 120 = 600 min`. `app/ponto/calculador/alimentacao.py:315-327`, `app/ponto/calculador/regras.py:224-284`, `M:2290-2328,1335-1340`.

Resultado da execução integrada [nao verificado].

Para exigir igualdade literal nos 33 casos, o item (3) precisa autorizar o calculador a consumir também a decisão existente do O73. A alternativa é certificar, nos casos exteriores à BATIDA, a preservação de cada caminho e registrar a divergência anterior. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:956-957`.

## 4. Os 95 dias em dúvida

O dado fornecido permite conferir a aritmética da seleção. A identificação dos fatos de cada período permanece [nao verificado].

| Classe de x₂ D.2 | Dias | Resposta do predicado |
|---|---:|---|
| MARCADA residual | 73 | Falso se ausência de pausa batida descontada. Classificação individual [nao verificado] |
| MULTIPLOS_TURNOS | 15 | Falso se confirmados os múltiplos turnos pelo juiz. [nao verificado] |
| CAUDA_FORA_DA_BASE | 4 | Falso se confirmado o carimbo de cauda. [nao verificado] |
| Realizado curto, sem o cadastro 504 | 3 | Falso se confirmado que nenhuma pausa foi retirada. [nao verificado] |
| **Total** | **95** | **Exclusão individual [nao verificado]** |

As condições correspondem a `M:263-267,1977-1994,2721,3137-3151,3599-3608`.

Os outros quatro dias residuais são os três de previsto até 240 min e o cadastro 504, conforme x₂ D.2 [nao verificado].

O DIFF na sombra precisa conferir a elegibilidade por **pessoa e dia**, inclusive quando uma mesma pessoa tiver dias BATIDA e dias de outra classe. O portão por pessoa sozinho é insuficiente para demonstrar o item (2). `app/docs/CORTES.md:956,958`.

Os 797,02 minutos são a estimativa aritmética fornecida. O valor efetivo da rubrica após crédito parcial, rateio e arredondamento permanece [nao verificado]. `app/ponto/services/fechamento.py:1261-1269`, `M:1342-1345`.

## 5. Transporte do mesmo dado ao calculador

O caminho existente comporta a cura, desde que o motor grave a decisão uma vez e os dois leitores a transportem. `app/ponto/calculador/alimentacao.py:330-341`, `app/ponto/calculador/periodo.py:603-610`.

Proposta de contrato mínimo, usando nomes de campos novos apenas para especificar a interface.

| Campo proposto | Escritor | Leitor |
|---|---|---|
| `_pausa_duracao_teto_min` | `_aplicar_teto_pontualidade`, no período normal elegível | `alimentacao.pontualidade_por_dia` |
| `previsto_teto_min` | Alimentação do `_ContextoPontualidade`, com a decisão do motor | Teto compartilhado |
| `_pausa_duracao_teto_min` em `_PeriodoPontualidade` | Construtor alimentado pelo carimbo original | Teto e selo da fronteira |

Fundamento da interface existente em `M:1150-1355`, `app/ponto/calculador/regras.py:117-176,278-281`.

É suficiente transportar a duração elegível, com `None` para os casos excluídos, e aplicar a subtração uma única vez. A decisão deve sobreviver às chamadas sucessivas do teto. `M:1181-1184,3077,3548,3882`.

Os caminhos são:

- **do_dia** — período do motor → `pontualidade_por_dia` → `rubricas_por_dia` → `regras.do_dia` → `pontualidade_do_dia` → contexto e período mínimo. `app/ponto/calculador/alimentacao.py:249-341,599-649`, `app/ponto/calculador/regras.py:968-972`.
- **reler** — período do motor → `pontualidade_por_dia` → `pontualidade_no_dia` → `pontualidade_do_dia` → contexto e período mínimo. `app/ponto/calculador/periodo.py:472-475,603-610,821-826`.

A alimentação precisa preservar o carimbo quando substitui os valores da primeira tupla pelos totais do dia. `app/ponto/calculador/alimentacao.py:605-607`, `app/ponto/calculador/periodo.py:467-474`.

Preferível carregar o dado no período, pois a composição das fatias já concatena esses objetos. Um campo adicional em `ResultadoMes` exigiria ampliar o contrato de composição. `app/ponto/services/fechamento.py:120-130,422-435`.

O selo AST da fronteira deve conferir todos os campos novos lidos pelo teto. O caso de rateio também deve conferir a soma dos centésimos após o arredondamento individual. `app/ponto/tests/test_fronteira_pontualidade_completa.py:68-95`, `M:1342-1345`, `app/docs/LEIS.md:138`.

Implementação e paridade efetiva [nao verificado].

## 6. A competência 11 pode recalcular sozinha?

**Sim.** Existem caminhos automáticos capazes de alcançar a competência 11.

| Caminho | Prova |
|---|---|
| Cron `processar_cartorio --apply` | `app/config/crons.py:671` |
| O cartório percorre células passadas sem limite de competência | `app/ponto/management/commands/processar_cartorio.py:48-70` |
| Lavra do cartório aciona o recálculo mensal pela porta da célula | `app/ponto/services/cartorio.py:2206-2239`, `app/ponto/portas/celula.py:1837,1567-1577` |
| Cron `consumir_eventos_celula`, a cada minuto | `app/config/crons.py:429` |
| Pedido financeiro de regeneração pendente recalcula a competência do próprio evento | `app/chamados/reconciliador.py:1700-1701,1744-1765` |
| Sinais de batida, ausência e justificativa acordam o julgamento | `app/ponto/signals.py:97-114,167-208` |
| Recálculo por evento chega ao escritor mensal | `app/ponto/services/fechamento.py:2256-2264,2279-2286` |

A ocorrência efetiva de eventos pendentes da competência 11 em produção está [nao verificado].

`gerar_celulas` utiliza por padrão a competência corrente. Para 22/12, o recorte normal informado alcança a competência 12. Os cortes efetivos de todas as empresas estão [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:291-300,337-350`.

### A guarda existente não protege novembro

`GUARDA_COMPETENCIA` contém somente setembro de 2026. A proteção depende também de exportação efetiva. `app/ponto/services/fechamento.py:39-54,1920-1931`.

A L-113 permite o recálculo por evento fora dessa guarda e determina a preservação do TXT anterior. `app/docs/LEIS.md:160-161`.

**Para cumprir literalmente o item (6)**, o aval precisa determinar uma proteção temporária da escrita da competência 11, abrangendo inclusive eventos e pedidos financeiros pendentes, antes do pouso. A proteção deve ser aplicada no escritor existente e comprovada contra `FechamentoMensal` e `DiaPago`. Acrescentar novembro à lista atual depende da condição de exportação, que permanece [nao verificado]. `app/ponto/services/fechamento.py:745-795,855-857,1920-1931`.

A outra redação possível, pela L-113 vigente, é restringir a proibição ao recálculo de frota do pouso, admitindo relavraturas decorrentes de fatos novos. Isso exige aceitar expressamente esse alcance. `app/docs/LEIS.md:147,160-161`.

## Fecho

Os itens (1) e (2) admitem uma cura estreita. Os itens (3) e (6) precisam das correções indicadas para garantir igualdade nos 33 casos e preservar a homologação da competência 11. `app/docs/CORTES.md:955-959`.

O construtor deve aguardar essa resolução. `CLAUDE.md:31-32,224-226`.

Leitura encerrada sem criar, editar ou apagar arquivos.

## 22/12 01:13 · sessao 79582806cc7f · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: reduzir ao grupo (b) pelo LACO e certificar o saldo | onde: app/chamados/services/disputa_emissao.py:819

## 1. Bloqueio novo — dois turnos no mesmo dia julgado

A correção da disputa pode retirar da fábrica um chamado legítimo de turno aberto quando outro turno do mesmo dia julgado fechou na madrugada. A proteção da linha 806 contempla somente `saida_sem_entrada`. (`app/chamados/services/disputa_emissao.py:806-821`)

**Contraexemplo reproduzido em memória**, utilizando os corpos reais do pareador, de `dia_do_fato` e da fábrica, com a alimentação existente dos testes: [nao verificado]

- Escala prevista de 23:50 a 07:50.
- Batidas em 21/11: E 00:02, S 01:00, E 03:00.
- Chamado `turno_aberto_24h` cobrando a terceira batida, com `data_turno=20/11`.

| Resposta | Resultado |
|---|---|
| Primeiro turno | 20/11, fechado, cruzou a virada |
| Segundo turno | 20/11, aberto |
| Fábrica pela regra da origem de x_1 | Regularizável |
| Fábrica nesta junção | `turno_fechado_na_virada`, regularizável=False |

Referências da reprodução: `app/ponto/tests/dia_batida_c1_apoio.py:115`, `app/chamados/tests/e4_apoio.py:14`, `app/ponto/turnos.py:319`, `app/chamados/juizes.py:90`, `app/chamados/services/disputa_emissao.py:819,889,903`.

Existe produtor de produção para esse chamado. O emissor percorre os turnos abertos e grava tanto o dia julgado quanto o instante da entrada. O repasse descarta o chamado quando a fábrica devolve a recusa. (`app/ponto/management/commands/emitir_turno_aberto_retroativo.py:89-105,128,151-156`; `app/chamados/services/disputa_emissao.py:1228-1229`)

A própria casa já protege essa classe de erro no fechamento automático de chamados, preservando a cobrança quando sobra outro turno aberto no mesmo dia. (`app/ponto/services/triagem_batida.py:562-583`)

**Bloqueia pela regressão criada nesta fatia**, conforme `CLAUDE.md:165-170`. Ocorrência efetiva em produção e impacto monetário [nao verificado].

## 2. Destino dos laudos anteriores

| Achado anterior | Destino nesta árvore |
|---|---|
| x_2 — bloqueio do vigia | Resolvido. O vigia novamente procura a órfã na data civil e conserva a testemunha original. `app/ponto/services/vigia_pareador_celula.py:84,111`; `app/ponto/tests/test_vigia_pareador_celula.py:77-85`. |
| x_2 — fila da grade | Permanece. A sobra ainda é publicada na data civil. `app/escala/utils.py:1969-1984`. |
| x_3 — fila da cobertura do DIFF | Permanece. O DIFF pode excluir períodos antes de alcançar a guarda nova. `app/ponto/management/commands/diff_calculador.py:267-299`. |

A grade, o vigia, a lavratura motor, a porta de exportação e o piso de adesão estão fora do diff x_1. As restaurações anteriores da grade e dos arquivos do grupo (b) constam em `app/docs/RELATO.md:11317,11343`.

A comparação byte a byte contra `55ca14235a9fb6ab60ae113814ac0cef6dfa51d7` fica [nao verificado], pois a cópia não possui histórico Git. Os registros das catracas conferem integralmente com os sítios presentes.

## 3. Autoridades do dia

- **Disputa:** lê `t.data_turno` e `t.cross_meianoite`, produzidos pelo juiz de turno. Permanece uma comparação física com a janela civil exclusivamente para `saida_sem_entrada`, compatível com o significado legado desse chamado. (`app/ponto/turnos.py:319-331`; `app/chamados/services/disputa_emissao.py:804-821`)
- **Núcleo por pares:** exige o terceiro elemento e agrupa exclusivamente pelo dia recebido. (`app/ponto/calculador/nucleo.py:112-120`)
- **Núcleo por sequência:** conserva a derivação civil da primeira batida, contabilizada como dívida J. (`app/ponto/calculador/nucleo.py:220`; `app/ponto/tests/test_contract_no_batida_date.py:250`)
- **Motor:** conserva a atribuição por calendário na ausência de resposta e a herança por vão de seis horas. Portanto, o dia entregue ao núcleo ainda pode divergir do julgamento geométrico. (`app/ponto/motor_calculo_v2.py:2727-2753`; `app/docs/JUIZES.md:30-31`)

## 4. Catracas e testes [nao verificado]

Executei os dois censos estáticos existentes, em somente leitura. **Os registros conferem.** [nao verificado]

| Medida | Origem, conforme x_1/x_2 | Junção medida |
|---|---:|---:|
| J | 30 | 27 |
| A1 | 6 | 6 |
| B1 | 44 | 43 |
| Derivações | 47 | 46 |
| Ocorrências de derivação | 99 | 96 |
| Pareadores | 9 | 9 |

O contrato encontrou 165 sítios, distribuídos em J=27, P=83 e E=55, com zero ausentes e zero obsoletos. Identidades, contagens e composição do segundo censo também coincidiram. (`app/ponto/tests/test_contract_no_batida_date.py:386-432`; `app/core/tests/test_medida_turno_do_par.py:134-135,524-548`)

O J=25 projetado em x_2 foi superado pela redução de escopo do grupo (b). A disputa elimina duas ocorrências J e o núcleo elimina uma. (`x_1_diff.patch`; `app/ponto/tests/test_contract_no_batida_date.py:246-250`)

**Nenhum afrouxamento identificado nas asserções do diff.** As fixtures passaram a entregar o dia obrigatório. Os testes que aceitavam pares incompletos agora exigem recusa. As testemunhas de 667 minutos, pausa de 60 minutos e turno aberto permanecem. (`app/ponto/tests/test_calculador_regras.py:171-190`; `app/ponto/tests/test_feriado_um_juiz.py:918,937-939`; `app/ponto/tests/test_e6_oraculo_julga_impar.py:160-214`)

## 5. Escritores, leitores e significados

| Valor | Escritor e leitores |
|---|---|
| `Batida.timestamp` | Instante gravado por `ponto/registro_batida.py:171,223-224`. Localização em `America/Sao_Paulo`, com suporte a fuso. `app/config/settings/base.py:94-96`. |
| `Turno.data_turno`, `entrada`, `saida`, `aberto`, `cross_meianoite` | Produzidos por `_mk`, consumidos pela disputa e pelo mapa por PK. `app/ponto/turnos.py:319-331,3105-3114`. |
| Dia do chamado | A autoridade lê célula, contexto, batida e disputa. Os emissores atuais gravam o dia julgado. `app/chamados/juizes.py:90-138`; `app/ponto/services/triagem_batida.py:742-754`. |
| `resultado.dia_da_jornada` | Motor publica o mapa por identidade do período. O fechamento mescla os mapas das fatias. `app/ponto/motor_calculo_v2.py:2809,3076`; `app/ponto/services/fechamento.py:425-435`. |
| Pares efetivos e dia | Alimentação transporta o mapa para os segmentos integrais e da base da HE. O núcleo consome as tuplas. `app/ponto/calculador/alimentacao.py:89-102,154,173-183`; `app/ponto/calculador/nucleo.py:115-134`. |
| `sem_dia_da_jornada` | Escrito por `segmentos_do_motor`, lido pela guarda das rubricas e pelos contadores do DIFF. `app/ponto/calculador/alimentacao.py:95-98,449-450`; `app/ponto/management/commands/diff_calculador.py:357-358`. |

A incompatibilidade residual de significado continua na lavratura com atribuição civil, suas duas testemunhas de exportação, a adesão do cartório e o crédito parcial. (`app/ponto/services/dia_pago.py:132`; `app/folha/porta_export.py:108,346`; `app/ponto/services/cartorio.py:1437`; `app/ponto/services/credito_parcial.py:73`)

## 6. Destino da recusa por cobertura incompleta

| Chamador | Efeito |
|---|---|
| Fechamento | Registra colaborador, competência e motivo, incrementa `recusas_oraculo` e preserva mensal e lavratura motor pelo savepoint. A versão anterior do oráculo pode permanecer gravada. `app/ponto/services/fechamento.py:1499-1555`. |
| `diff_calculador` | A recusa escapa do comando, pois a chamada das rubricas está depois do `try` da alimentação. `app/ponto/management/commands/diff_calculador.py:344-350,448-460`. |
| `e6_oraculo` | Usa o ramo por sequência. A guarda nova das rubricas fica fora desse caminho. `app/ponto/management/commands/e6_oraculo.py:163`. |
| `periodo.py` | O ensaio por período passa dia explícito e contabiliza os períodos sem resposta antes do cálculo. `app/ponto/calculador/periodo.py:352,615-619`. |

**Fila 2:** o DIFF ainda pode comparar uma parcela do universo e declarar delta zero. A exclusão é contabilizada por `periodos_motor_sem_dia` e `minutos_trabalhados_motor_sem_dia`, inclusive em testemunha existente. (`app/ponto/management/commands/diff_calculador.py:273-299,586`; `app/ponto/tests/test_instrumentos_dia_do_turno.py:149-167`)

## 7. Junção, mutantes e dinheiro

A junção é aditiva nas catracas. Nenhuma interação funcional nova entre os dois grupos foi identificada. O bloqueio acima pertence à mudança da disputa. (`app/chamados/services/disputa_emissao.py:819`; `app/ponto/calculador/alimentacao.py:449`; `app/ponto/calculador/nucleo.py:115-120`)

Os quatro mutantes morrem pelas razões esperadas, segundo o placar fornecido:

| Mutante | Falhas | Motivo |
|---|---:|---|
| Disputa | 3 | Dia de cobrança incorreto. `app/chamados/tests/test_cross_meianoite_nucleo.py:59,87,101`. |
| Núcleo civil | 2 | Minutos e classificação de turno ímpar no dia errado. `app/ponto/tests/test_e6_oraculo_julga_impar.py:151,207`. |
| Núcleo sem dia | 2 | Aceitação indevida de entrada incompleta. `app/ponto/tests/test_e6_oraculo_julga_impar.py:172,182`. |
| Alimentação | 1 | Aceitação de cobertura parcial. `app/ponto/tests/test_e6_oraculo_julga_impar.py:188`. |

Fonte do placar: `x_4_placar.txt:3-6`. O mutante da disputa ainda passaria no contraexemplo adicional apresentado na seção 1, pois recupera a decisão da origem.

A guarda da alimentação protege contra uma lavratura incompleta do oráculo. Por exemplo, dois períodos de 240 minutos no mesmo dia, um deles sem dia atribuído, poderiam produzir rubricas parciais e substituir os valores daquele dia. (`app/ponto/calculador/alimentacao.py:95-98`; `app/ponto/services/dia_pago.py:341-360,394-395`)

O motor atribui o dia antes de inserir cada período nas listas de trabalho e FT. Produtor efetivo de período sem mapa [nao verificado]. (`app/ponto/motor_calculo_v2.py:2809,2841-2843,3076`)

Movimento financeiro efetivo, alteração de competência exportada e registros de produção afetados [nao verificado].

**Destino final:** pelo teto de voltas, cabe retirar o saldo bloqueado do grupo (a) e certificar o grupo (b), conforme `CLAUDE.md:231-233` e `app/docs/CORTES.md:928`. A volta inteira da junção estava rodando no momento do anexo. Seu resultado permanece [nao verificado]. (`x_5_volta.txt:1`)

_6364 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
