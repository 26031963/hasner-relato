# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 02:17** · publicado em **19/12/2026 02:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 02:17 · sessao 2887266c0a90 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: serializar a consulta de C2 com o nascimento e selar a corrida | onde: app/chamados/reconciliador.py:1101

## BLOQUEIA 1 — Corrida na reemissão C2

A consulta nova acontece antes da aquisição da trava de nascimento. Existe um caminho de produção que chega ao C2 por callback `on_commit`, permitindo que outra cobrança nasça entre a consulta e a emissão. `app/chamados/signals.py:397-403`, `app/chamados/reconciliador.py:1779,1997,1101-1119`.

**Contraexemplo concreto:**

1. O C2 encontra uma pergunta órfã em dia cobravel, sem cobrança viva.
2. O alertador abre `turno_aberto` daquele dia e confirma sua transação.
3. O C2 entra em `ChamadoColaborador.abrir`, adquire a trava do colaborador e procura exclusivamente `batida_ausente`.
4. Nasce outra cobrança, embora já exista uma que atende ao motivo.

O alertador é produtor efetivo desse módulo. O gate de nascimento deduplica pela chave recebida, incluindo o módulo, e a célula ainda acusadora permite o nascimento. `app/ponto/management/commands/processar_alertas_turno.py:304-354`, `app/chamados/models.py:998-1005,1058-1070`, `app/chamados/reconciliador.py:1026,1119-1131,1239-1241`.

A garantia da D1 de x_5 fica incompleta sob concorrência. A leitura da existência e a decisão de nascer precisam compartilhar a trava comum. Os controles acrescentados exercitam estados previamente gravados, sem intercalar outro nascimento. `app/chamados/tests/test_emissao_reemite_c2.py:143-205`.

Ocorrência efetiva dessa corrida em produção [nao verificado].

## 1. UM ESCRITOR

**Cumprido nas duas portas autorizadas.** O POST do app e o POST web delegam para `enviar_justificativa_colaborador`. A função concentra criação, atualização, vínculo de origem, apontamento reverso e rollback. `app/api/views.py:1937-1945`, `app/ponto/views.py:1639-1648`, `app/ponto/services/justificativa.py:127-181`.

### FILA 1 — Escritores laterais de regularização

Continuam existindo portas do colaborador que gravam justificativas:

- Regularização de retorno, chamada pela web e pelas APIs. `app/ponto/services/regularizacao.py:89-104`, `app/ponto/views.py:3389`, `app/api/views.py:2829`, `app/api/views_core.py:1164`.
- Regularização de saída na tela de batida, por `update_or_create`, sem filtro de estado anterior. `app/ponto/views.py:351-354`, `app/ponto/services/triagem_batida.py:261-271`.

Contraexemplo: uma justificativa rejeitada, com entrada vinculada e sem saída informada, volta a pendente pela regularização de retorno. A triagem também pode substituir o estado decidido pela pendência. São caminhos anteriores à obra, expressamente excluídos pelo contrato x_4. `app/ponto/services/regularizacao.py:100-104`, `app/ponto/services/triagem_batida.py:261-271`.

### Recusas do app

Comparação com a versão anterior apresentada em x_1.

| Situação | Antes | Agora | Fonte |
|---|---|---|---|
| Colaborador inexistente | 404, “Colaborador não encontrado.” | Igual | `app/api/views.py:1919` |
| Campos obrigatórios | 400, “tipo, data_turno e descricao obrigatorios.” | Igual | `app/api/views.py:1929-1930` |
| Data inválida | 400, “data_turno inválida.” | Igual | `app/api/views.py:1932-1935` |
| Vínculo encerrado | 409, “Não foi possível abrir o atendimento. O vínculo foi encerrado.” | Igual | `app/ponto/services/justificativa.py:72-73`, `app/chamados/services/trilha_reabertura.py:4`, `app/api/views.py:1943` |
| Duas cobranças | 400, “Há mais de uma cobrança para esse dia.” | 200 quando C8 elege e as demais guardas passam. 400 com o mesmo texto quando C8 devolve `None`. | `app/ponto/services/justificativa.py:29-40` |
| Envelope recusado | 409, “Não foi possível abrir o atendimento para esta justificativa.” | Igual | `app/ponto/services/justificativa.py:122-123` |
| Pendente pertence a outra cobrança | Origem preservada, tentativa de apontamento e possível sucesso incoerente | 400, “A justificativa pendente já pertence a outra cobrança.” | `app/ponto/services/justificativa.py:137-139` |
| Cobrança aponta outra J | 200, retorno do apontamento ignorado | 400, “Não foi possível vincular a cobrança a esta justificativa.” | `app/ponto/services/justificativa.py:173-178` |
| Decisão intercalada | Sem recusa específica | 409, “Esta justificativa já foi decidida.” | `app/ponto/services/justificativa.py:131-136`, `app/api/views.py:1943` |
| Erro de integridade | Exceção sem tradução local | 400, “Não foi possível vincular a entrada à justificativa. Verifique as solicitações do turno.” | `app/ponto/services/justificativa.py:179-180` |

### Recusas da web

O transporte permanece HTTP 204 com `HX-Trigger` para HTMX e HTTP 302 com mensagem para a navegação comum. `app/core/respostas.py:167-178`.

| Situação | Antes → agora | Fonte |
|---|---|---|
| Entrada inválida | “A entrada selecionada não pertence a um turno aberto disponível. Escolha novamente.” permanece | `app/ponto/services/justificativa.py:83-84` |
| Dia inválido | “Informe um dia válido.” permanece | `app/ponto/views.py:1632-1637` |
| Saída inválida | “Informe uma data e hora de saída válidas.” permanece | `app/ponto/views.py:1627-1631` |
| Ambiguidade | “Há mais de uma cobrança para esse dia. Selecione a entrada do turno no formulário.” passa a ocorrer somente quando C8 não elege | `app/ponto/services/justificativa.py:29-40`, `app/ponto/views.py:1643-1646` |
| Sem cobrança com célula | “Não há uma cobrança de turno com célula vinculada para esse dia.” dá lugar ao envelope ou ao vínculo com cobrança sem célula | `app/ponto/services/justificativa.py:22-26,105-123` |
| Entrada de saída indeterminada | “Não foi possível identificar a entrada dessa saída. Selecione a entrada do turno.” permanece | `app/ponto/services/justificativa.py:91-103` |
| Origem divergente | Mesmo texto, agora também com entrada selecionada | `app/ponto/services/justificativa.py:137-139` |
| Outra entrada vinculada | As duas mensagens de conflito de entrada permanecem | `app/ponto/services/justificativa.py:140-148` |
| Apontamento recusado e integridade | Mesmos textos | `app/ponto/services/justificativa.py:173-180` |
| Vínculo encerrado, envelope recusado e J decidida | Recusas explícitas acrescentadas ao fluxo comum | `app/ponto/services/justificativa.py:72-73,122-123,134-136` |

A mudança da recusa por ausência de cobrança é autorizada pela D4 de x_4. A mudança da eleição decorre de x_7. Os testes correspondentes estão em `app/ponto/tests/test_justificativa_celula_c14.py:47-74` e `app/ponto/tests/test_justificativa_sem_pk_c15.py:83-109`.

## 2. CORRIDA

**A ordem do envio corresponde à das decisões normais do DP.** Colaborador, disputas, chamados e, depois, justificativa. A trava global permite perguntas por último e a aprovação/rejeição também trava a J após seus donos. `app/chamados/models.py:3239-3259,3301-3342`, `app/ponto/services/justificativa.py:70-71,131-133,283-303,314-318,495-506`.

Se uma rejeição ocorrer entre a primeira leitura da pendente e a trava da J, a releitura encontra zero linhas e desfaz a tentativa. Se o envio adquirir a trava primeiro, a escrita restringe-se aos campos de resposta e vínculo. `app/ponto/services/justificativa.py:127-161`.

O impasse lateral continua possível. Uma regularização pode adquirir a J primeiro e, pelo signal, solicitar as travas do atendimento enquanto o envio segura o colaborador e aguarda a J. Integra a FILA 1, por ser caminho preexistente excluído do escopo. `app/ponto/services/regularizacao.py:87-104`, `app/ponto/signals.py:197-204,97-114`, `app/ponto/services/cartorio.py:1091`, `app/ponto/services/justificativa.py:70-71,131-133`.

A execução real desse impasse [nao verificado].

## 3. DIA

Com entrada selecionada, a data vem de `turno.data_turno`. Na saída informada sem PK, a entrada é encontrada pela reapresentação da saída em memória no juiz do turno. Nenhuma batida precisa ser criada para fazer essa consulta. `app/ponto/services/justificativa.py:75-103`, `app/ponto/turnos.py:3070-3096`.

A cobrança vem de `dia_do_fato`, que prioriza a célula, depois a chave declarada pelo catálogo e `data_turno`. O envelope usa o mesmo dia recebido pelo escritor. `app/chamados/juizes.py:90-133`, `app/ponto/services/justificativa.py:22-40,105-119`.

Um plantão iniciado em 30/11 às 19h e encerrado em 01/12 às 07h conserva 30/11 quando a entrada determina o turno. A saída permanece um instante do dia seguinte. Isso corresponde à L-085. `app/ponto/services/justificativa.py:85-86,165-168`, `app/ponto/models.py:149-157`, `app/docs/LEIS.md:119`.

### FILA 2 — Data declarada sem identificação da jornada

Contraexemplo: o colaborador informa 01/12 por data simples, sem saída ou entrada identificada, embora o turno tenha começado em 30/11. O serviço aceita o dia declarado e pode abrir envelope de 01/12. A API já permitia isso e a aceitação web foi ampliada pela D4. `app/api/views.py:1932-1941`, `app/ponto/views.py:1632-1642`, `app/ponto/services/justificativa.py:88-119`.

Os degraus fracos também continuam aceitos para uma cobrança única, conforme x_7. Um carimbo histórico pode representar a ocorrência ou recepção, em vez do início da jornada. `app/chamados/juizes.py:146-174`, `app/ponto/tests/test_envio_justificativa_unico.py:283-303`.

Existência desse erro nos envios reais e impacto financeiro [nao verificado].

## 4. DUAS COBRANÇAS

A eleição obedece ao C8, inclusive o desempate por maior PK quando `criado_em` é igual. A função de envio não replica a ordenação do juiz. `app/ponto/services/justificativa.py:29-40`, `app/chamados/juizes.py:2505-2521`, `app/docs/CORTES.md:528`.

A pendente vinculada à perdedora conserva sua origem, texto e ponteiros mediante recusa e rollback. Cumpre a D4 de x_7. `app/ponto/services/justificativa.py:137-139`, `app/ponto/tests/test_envio_justificativa_unico.py:332-346`.

### FILA 3 — Becos de vínculo e identidade do turno

- A pendente da cobrança perdedora continua sem conseguir receber complemento pelas duas portas.
- Uma pendente vinculada a envelope também pode encontrar posteriormente uma cobrança viva do dia e receber a mesma recusa.
- No E7, a entrada das 06h fica vinculada à cobrança das 19h. A aprovação pode satisfazer a premissa do chamado pela J aprovada, independentemente do turno físico que ela identifica.

São consequências da eleição e da preservação de origem autorizadas em x_7. `app/ponto/services/justificativa.py:85-90,137-139`, `app/ponto/tests/test_envio_justificativa_unico.py:227-245`, `app/chamados/models.py:1367-1368`.

Dos 126 colab-dias ambíguos informados no anexo x_6, quantos possuem origem na perdedora, duas jornadas distintas ou envelope anterior [nao verificado].

### FILA 4 — A perdedora pode receber escrita indireta

A garantia de que todos os campos da perdedora permanecem idênticos depende também do cartório. O `save` da J acorda o julgamento, que pode atualizar os marcos de um `batida_ausente` vivo do dia. `app/ponto/services/justificativa.py:161-172`, `app/ponto/signals.py:197-204`, `app/ponto/services/cartorio.py:2157-2168`.

Contraexemplo condicional: `batida_ausente` mais antigo com lista de marcos desatualizada e `turno_aberto` mais novo eleito. O envio provoca o espelhamento dos marcos da perdedora, com atualização de contexto e ocorrência. O E6 fotografa a perdedora depois de uma lavra prévia do cartório. `app/ponto/management/commands/detectar_ausencias.py:548-574`, `app/ponto/tests/test_envio_justificativa_unico.py:217-224`.

A presença dessa condição nos pares medidos [nao verificado].

## 5. ENVELOPE

**A correção da identidade diária está presente.** O dia integra tanto a chave do lookup quanto o contexto gravado. O envelope de A deixa de satisfazer a busca pelo dia B. `app/ponto/services/justificativa.py:105-121`.

Dois envios concorrentes pelo escritor comum são serializados pela linha do colaborador. A unicidade da pendente constitui proteção adicional. `app/ponto/services/justificativa.py:70-71`, `app/chamados/models.py:998-1005,3301-3306`, `app/ponto/models.py:192-198`.

A aprovação encerra a origem pela porta de retratação, sujeita às guardas existentes. A rejeição grava a decisão e abre comunicação própria. O encerramento automático do envelope após rejeição [nao verificado]. `app/ponto/services/justificativa.py:201-215,379-391,608-636`.

O DP lê a J e seu chamado de origem na central de justificativas e destaca o módulo `justificativa_colab` no painel de chamados. `app/ponto/views.py:1657-1680,1693-1703`, `app/chamados/services/painel.py:385-393`.

## 6. REEMISSÃO C2

Além do bloqueio de concorrência já registrado, a consulta preserva os vetos anteriores e a costura no `batida_ausente` vivo. Uma cobrança de outro dia, encerrada ou sem motivo correspondente não impede emissão. `app/chamados/reconciliador.py:1026-1100,1101-1119`.

O C8 sozinho não alcança toda chave de data declarada pelo catálogo. A segunda busca continua necessária para encontrar, por exemplo, `ausencia_colab` sem célula, cuja chave é `data`. `app/chamados/juizes.py:2516-2521`, `app/chamados/catalogo/modulos.py:120-122`, `app/chamados/reconciliador.py:1110-1117`.

### FILA 5 — Órfã persistente

Quando já existe outra pergunta pendente do mesmo motivo, o derivador exclui aquele chamado. Antes, o C2 podia nascer e reapontar a pergunta em `batida_ausente`. Agora devolve `False` se encontra uma cobrança viva que atende ao motivo. `app/chamados/services/disputa_emissao.py:230-248`, `app/chamados/reconciliador.py:1115-1119,1163-1167`.

O novo teste fixa deliberadamente a permanência da órfã, conforme x_5. `app/chamados/tests/test_emissao_reemite_c2.py:207-218`.

Existe tentativa posterior pela batida e pelo evento de encerramento do filho. Se a ambiguidade ou a ocupação do chamado permanecer, a mesma tentativa pode continuar recusando indefinidamente. `app/ponto/signals.py:245-257`, `app/chamados/signals.py:385-403`, `app/chamados/reconciliador.py:1875-1906,1932-1934,1995-2000`.

**A trilha da ORFAS-VOLTOU permanece integrada:**

- `pergunta_emitida` registra o destino no nascimento. `app/chamados/models.py:3685-3699`.
- `pergunta_reate_na_emissao` registra retorno, falha, destino e materialização após a tentativa. Com a nova recusa, registra retorno falso e destino nulo. `app/chamados/services/disputa_emissao.py:490-520`.

Um caso adicional merece a mesma fila. O módulo `ausencia_colab` pertence ao DP e possui produtor real, mas sua categoria `ausencia` faz `motivos_atendidos` devolver todos os motivos de dia sem fechar. Assim pode cair no veto novo, mesmo quando o registro de ausência não explica o furo inteiro. `app/ponto/services/ausencia.py:929-971`, `app/chamados/models.py:4624-4661`, `app/chamados/juizes.py:2481-2492`, `app/chamados/services/materializacao.py:70-87`.

A ocorrência conjunta das condições para essa supressão no caminho real de reate [nao verificado]. O teste existente prova o comportamento do C2 diretamente. `app/chamados/tests/test_emissao_reemite_c2.py:231-240`.

## 7. DINHEIRO

O escritor novo grava pendências e vínculos. O cálculo de dias justificados continua exigindo `status='aprovada'`. A aprovação do DP continua sendo o ato que materializa a saída, quando aplicável, e invalida o fechamento. `app/ponto/services/justificativa.py:149-180,361-391`, `app/ponto/services/fechamento.py:897-901`, `app/ponto/services/efeito_ausencia.py:40-45`.

**Há efeitos indiretos a conferir.** O signal rejulga a célula e o exportador lê o veredito dela. Portanto, a igualdade de minutos e do TXT não fica demonstrada somente pela ausência de alteração no motor financeiro. `app/ponto/signals.py:197-204`, `app/folha/export.py:1096-1101,1473-1499`.

Quanto à retenção pela pendência:

- A aprovação de fechamento apresenta aviso sobre justificativas pendentes e prossegue. `app/ponto/views.py:1359-1385`.
- O chamado com J pendente possui guarda de fechamento. `app/chamados/models.py:167-174`.
- A retenção do TXT pelo espelho consulta a célula acusadora. A tupla compreende tanto `furo` quanto `cobrado`. `app/folha/export.py:1482-1486`, `app/escala/models.py:1924-1928`.

Alteração efetiva de minutos, fechamento, TXT ou competência exportada [nao verificado]. O dado fornecido não contém comparação financeira antes/depois [nao verificado].

## 8. TELAS

Os dois ícones apontam para `ponto:abrir_justificativa`. `app/templates/core/dashboard_colaborador.html:97-104`, `app/templates/core/dashboard_colaborador_v2.html:82-84`.

O formulário oferece entradas recentes e dias das cobranças vivas pelo mesmo leitor do POST, sem acrescentar outra opção de data para um dia já representado por entrada. O valor novo `esqueci` já era o default da view. `app/ponto/views.py:1600-1624`, `app/templates/ponto/justificativa_form.html:27-55`.

### FILA 6 — Percursos ainda sem dia selecionável

- Sem cobrança e sem pendente, o GET redireciona a `chamados:abrir`, inclusive se houver entrada aberta. É a condição autorizada pela D8. `app/ponto/views.py:1585-1588`.
- Com pendente, mas sem entrada recente nem cobrança viva, mostra “Nenhum turno em aberto ou dia com cobrança encontrado.” e o link “Abrir chamado”. `app/templates/ponto/justificativa_form.html:17-22`.
- A API nativa continua oferecendo somente dias com entradas abertas publicadas no espelho, na janela de 30 dias. Uma cobrança antiga sem entrada aberta pode ser acessível pelo formulário web e continuar ausente na lista nativa. `app/api/views.py:1947-1983`, `app/ponto/tests/test_envio_justificativa_unico.py:364-371`.

O formato anterior da API, com `tipo`, `data_turno` e `descricao`, continua aceito. A web aceita PK de entrada e data simples, além do novo valor `dia:AAAA-MM-DD`. `app/api/views.py:1924-1945`, `app/ponto/views.py:1617-1642`.

Funcionamento efetivo das versões nativas em cache [nao verificado].

## 9. BATIDA

O envio consulta o histórico e reapresenta a saída em memória. A materialização continua na aprovação do DP, pela porta `registrar_batida`. `app/ponto/services/justificativa.py:75-103,361-378`, `app/ponto/turnos.py:3078-3096`.

O C2 acrescenta leitura de chamados ao caminho reativo da batida. O receiver registra e trata exceções do reconciliador. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1101-1118`.

Não identifiquei escrita nova de batida nos três arquivos de produção que implementam o envio e a reemissão. Efeito em latência ou falha transacional de batidas reais [nao verificado].

## 10. SELO

O anexo x_8 informa controle verde com **306 testes**, e vereditos posteriores para todos os casos inicialmente marcados `SEM VEREDITO`. Execução independente [nao verificado]. [nao verificado]

Os selos efetivamente prendem condições relevantes:

| Regra | Prova na fonte |
|---|---|
| Decisão entre leitura e trava | Comparação integral do estado decidido, recusa e contador de uma J. `app/ponto/tests/test_envio_justificativa_unico.py:432-458` |
| Trava efetiva da J | Segunda conexão com `nowait`, SQLSTATE `55P03`, campos restritos. `app/ponto/tests/test_envio_justificativa_unico.py:460-483` |
| Envelope por dia e reutilização | Contagem, identidade dos IDs e fotografia anterior. `app/ponto/tests/test_envio_justificativa_unico.py:247-266,305-323` |
| Apontamento recusado | Rollback da J e do envelope nascente. `app/ponto/tests/test_envio_justificativa_unico.py:268-281` |
| Eleição e preservação | Fotografia da perdedora, dois ponteiros e quantidade de chamados. `app/ponto/tests/test_envio_justificativa_unico.py:137-145,208-245` |
| C2 | Casos de motivo, outro dia, encerrado, renascimento e costura. `app/chamados/tests/test_emissao_reemite_c2.py:158-240` |
| Escritor único nas views | Inspeção AST. `app/ponto/tests/test_envio_justificativa_unico.py:400-415` |

As alterações de expectativa nos testes C14, C15 e no teste sem banco da API correspondem às mudanças autorizadas de envelope e eleição. O ajuste do dublê de memória fornece `MOTIVOS` e os juízes exigidos pela consulta nova, sanando o `ImportError` relatado em x_9. `app/ponto/tests/test_justificativa_celula_c14.py:47-74`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83-109`, `a

[truncado em 20000 de 24664 caracteres]

## 19/12 02:16 · sessao a269ac08670e · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 26 | proximo: medir o saldo pela FOLHA-ESTRATIFICA | onde: app/docs/CORTES.md:724

**PENEIRA — REGISTRO-LIMPO, pedaço 2.** A classificação segue a L-099, as quatro perguntas da ENTRADA-DE-OBRA e a estratificação por causa. Nenhuma medida histórica fornecida satisfaz integralmente o critério atual de impacto. (`app/docs/LEIS.md:124,534`, `CLAUDE.md:233–237`, `app/docs/PROMPTS.md:3906`, `app/docs/CORTES.md:724`).

A primeira coluna corresponde à linha de `app/docs/BACKLOG.md`. A quarta pergunta, sobre peça padrão de mercado, está respondida na coluna **cabe na origem**.

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---:|---|---|---|---|---|---|---|---|---|
| 2745 | REVERTER-ANTES-LOG-ANTES-DO-JSON | **ESTRUTURA.** Parcial. Escrita exclusiva com fsync existe, mas a auditoria antecede a confirmação do JSON. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na ordem dos atos do comando. Padrão de publicação durável do arquivo. S1. | MEDIR | REVERTER | `app/ponto/management/commands/aplicar_col900.py:35–53,78–89,168–189` |
| 2925 | CURA-DE-FASE-REVERSAO-POR-MINUTO | **ESTRUTURA.** Não. Nome por minuto, abertura em `w` antes do NO_OP. A cura principal está fechada, o residual permanece. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, identidade exclusiva do arquivo, usando o padrão de escrita já existente em REVERTER. S1. | MEDIR | CURA-DE-FASE | `app/ponto/management/commands/censo_fase_12x36.py:372–428`, `app/ponto/management/commands/aplicar_col900.py:35–53`, `app/docs/BACKLOG.md:2919` |
| 2854 | TIPO-V5-NAO-BLOQUEANTES | **ESTRUTURA.** Parcial. Helpers consultam relógio próprio. A chave civil das órfãs tem fundamento no escritor, mas a divergência efetiva do vigia precisa ser medida. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, relógio recebido na borda e consulta à autoridade existente. Padrão injeção de relógio. S2. | MEDIR | TIPO-NA-FONTE / ESMERIL-SEMANTICA; parcela do vigia pertence à 2842 | `app/ponto/management/commands/tripwire_celulas.py:70–85,201,249,380`, `app/escala/utils.py:1958–1983`, `app/docs/BACKLOG.md:2114,2842` |
| 1701 | HE-NAO-POR-MINUTO | **ESTRUTURA.** Não. Recusa administrativa preservada pelo dia. O corte determina que minutos novos acima do limite voltam ao DP. | [nao verificado] | [nao verificado] | [nao verificado]; corte declara dinheiro zero | Sim, na Gestão de HE, confrontando a foto da decisão com os minutos atuais. Padrão decisão versionada. S3. | MEDIR | Obra registrada na linha 1701 | `app/ponto/portas/he.py:297–313,520–550`, `app/ponto/services/gestao_he.py:302–310`, `app/ponto/models.py:1356–1358`, `app/docs/CORTES.md:461` |
| 1382 | O238 | **ESTRUTURA.** Não. Carimbo continua sem testemunhar alteração de número. Auditoria identifica colaborador como FechamentoMensal. Exclusões do hash continuam duplicadas. | [nao verificado] | [nao verificado] | [nao verificado]; mudança da exportada 09/2026 relatada | Sim, testemunha única dos valores e identidade correta do objeto auditado. Padrão fonte única. S1. | MEDIR | O219, A0-b | `app/ponto/services/fechamento.py:2019–2025`, `app/ponto/portas/regen_exportada.py:35–38,62–74,295–315`, `app/ponto/management/commands/carimbo_gravado.py:29–36`. Laudo 10/10 citado em `app/docs/BACKLOG.md:1382`: 123 linhas de 125 em quatro competências, sete trilhas e um falso negativo do carimbo na 09/2026. |
| 2672 | O30-F3-ACHADO-D | **ESTRUTURA.** Parcial. Limpeza local existe. Exclusão por nome dispensa conferência de referência viva; rollback externo pode deixar órfão. | [nao verificado] | [nao verificado]; dinheiro zero declarado | [nao verificado] | Sim, na porta de ausência e na retenção existente. Padrão compensação transacional e proteção de referência. S4. | MEDIR | O30-F3 | `app/ponto/services/ausencia.py:278–317,427–454,707–710`, `app/docs/BACKLOG.md:2672` |
| 1623 | O172 | **ESTRUTURA.** Já faz a comparação dentro da própria célula. Impressões iguais de dias distintos, isoladamente, são compatíveis com esse escopo. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, explicitar o escopo da impressão. Padrão identidade composta da célula. S2. | AVISO | O172 / O142 | `app/ponto/services/cartorio.py:500–514,584–587,1631–1644`. Laudo 04/10, dois dias com impressão igual, em `app/docs/BACKLOG.md:1623`. |
| 2746 | O169-NAO-MEDIDO-ESCAPA | **ESTRUTURA.** Parcial. L-125 protege o chamado vivo sem medição. O contador dos encerrados deixa indeterminados fora do resultado. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, declarar os não medidos no retorno do próprio contador. Padrão estado trivalente. S5. | MEDIR | O169 | `app/ponto/services/cluster_espurio.py:15–39,55–78,109–152`, `app/docs/LEIS.md:148` |
| 2749 | O169-DONO-VOCABULARIO | **ESTRUTURA.** Não. Retorna `PONTO`, fora do vocabulário L-099. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, rótulo na origem do retorno. Padrão vocabulário enumerado. S5. | MEDIR | O169 | `app/ponto/services/cluster_espurio.py:150`, `app/ponto/management/commands/detectar_cluster_espurio.py:92–104`, `app/docs/LEIS.md:124` |
| 2720 | BO-0611-05-TEM-GPS-LEITORES | **ESTRUTURA.** Parcial. `tem_gps` exige coordenadas válidas; leitores próprios ainda aceitam zero. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, cada leitor consultar `tem_gps`. Padrão Single Source of Truth, já declarado. S6. | MEDIR | O254 / BO-0611-05 | `app/ponto/services/geofence.py:126–145`, `app/ponto/services/vinculo_na_lista.py:40–61`, `app/chamados/views.py:727`. Censo de 10/11, 35 de 41 leitores divergentes, citado em `app/docs/BACKLOG.md:2720`. |
| 2842 | VIGIA-PAREADOR-DIA-CIVIL | **ESTRUTURA.** Parcial. Consulta civil acompanha a localização da sobra no escritor; a acusação devolve o dia do turno. Erro de atribuição efetivo [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, conciliar chave da sobra com identidade do turno no vigia. Padrão autoridade única. S2. | MEDIR | VIGIA-PAREADOR-DIA-CIVIL | `app/ponto/services/vigia_pareador_celula.py:69–84,99–114`, `app/escala/utils.py:2115–2123`, `app/ponto/services/supra_juiz.py:560–565` |
| 2821 | E4-8-ROTULO-OK | **ESTRUTURA.** Já cobra pelas condições corretas, mas o rótulo promete todas as batidas quando o veredito significa ausência de cobrança. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, no `ROTULO_STATUS`, com a relavratura existente quando couber. Padrão mapa único de rótulos. S2. | MEDIR | E4-8 | `app/ponto/status_dia.py:30–31,151–163`, `app/relatorios/furos.py:122–150`, `app/ponto/portas/celula.py:1623–1643` |
| 1652 | O201 | **ESTRUTURA.** Parcial. Regra 2 continua lendo texto cru e há impressões que são comentários intencionais. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, no contrato existente, com reconhecimento do tipo de impressão. Padrão tokenização por linguagem; já existe `sem_comentario` para Python. S7. | MEDIR | O201 / SELO | `app/ponto/tests/test_contract_juiz_fechamento.py:58–65`, `app/core/censo_fonte.py:36–74`, `app/core/juizes.py:506`. Laudo 05/10, `app/docs/BACKLOG.md:1652`: 268 pendentes, cinco na prosa, dois comentários intencionais, 30 sítios ilegíveis ao stripper. |
| 2748 | O169-TESTE-ORM-RC2 | **ESTRUTURA.** Parcial. RC2 desse contador provado com dublê. O teste ORM existente prova outro desfecho de alarme. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, completar o teste de integração da porta existente. Padrão teste com banco real de ensaio. S5. | MEDIR | O169 | `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:100–166,388–397`, `app/ponto/tests/test_varredura_cluster_evento.py:64–84` |
| 2752 | O169-V5-SEM-TESTE-CONCORRENTE | **ESTRUTURA.** Já trava, relê e confere o universo antes de reabrir. Falta prova simultânea dos dois aplicadores. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, teste concorrente do serviço já transacional. Padrão teste de integração concorrente. S5. | MEDIR | O169 | `app/ponto/services/cluster_espurio.py:266–305`, `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:122–124,149–157,195–216` |
| 2818 | E4-8-FORA-VINCULO | **CADASTRO.** D4 lê a célula irregular lavrada, inclusive fora do vínculo declarado. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, conferência das datas do vínculo e da realidade pelo admin. Padrão validação de intervalo de vigência. S2. | LISTA AO DP | E4-8 / CADASTRO | `app/relatorios/furos.py:140–150`, `app/ponto/status_dia.py:287–289`, `app/escala/services/leitor_celula.py:38–67`, `app/docs/BACKLOG.md:2818` |
| 2820 | E4-8-FORMA | **ESTRUTURA.** A cobrança já consulta `lastro`. Homônimo residual sem chamador encontrado; calculador conta estados para preenchimento. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, ajuste de forma e referência da prova. Padrão reutilização da função existente. S2. | AVISO | E4-8 / ESMERIL-V2 | `app/relatorios/furos.py:39–50`, `app/ponto/services/lastro.py:120–145`, `app/inteligencia/calculadores.py:11–24,65–72` |
| 2815 | TOAST-B-SELO-FINO | **ESTRUTURA.** Parcial. Regra de 200 caracteres implementada. JSON curto chega cru ao toast; faltam as bordas indicadas no teste. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, no tratamento existente de erros HTTP e no seu teste. Padrão normalização de mensagens e teste de fronteira. S8. | MEDIR | TOAST-B / ESMERIL-V2 | `app/templates/core/_dialogo.html:62–73`, `app/core/tests/test_toast_le_o_motivo.py:25–45`, `app/escala/views_wizard.py:149` |
| 1803 | L7-AJUDA-DA-REGUA-CCT | **ESTRUTURA.** Já apresenta a explicação da regra. Migração da ajuda para o módulo do juiz segue pendente. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, mapa `AJUDA` no molde existente. Padrão metadados declarativos. S9. | MEDIR | O309 | `app/templates/core/config/aplicacoes.html:35–52`, `app/docs/LEIS-UI.md:78–85`, `app/holerite/matriz.py:394–416` |
| 2721 | GPS-ESTADO-NA-TELA | **ESTRUTURA.** Não integralmente. Relógio de recebimento substitui o timestamp do fix, e a sincronização omite precisão e instante. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na origem do estado GPS e do payload PWA. Padrão máquina de estados. S6. | MEDIR | BO-0611-05 | `app/templates/ponto/bater_ponto_v2.html:198–218,336–339`, `app/static/pwa.js:107–117,144–153` |
| 1548 | O67 | **ESTRUTURA**, com subclasses BATIDA/CADASTRO a separar. (1) Correção de tipo já tem juiz e guardas. (2) Existe confronto de veredito velho. (3) Cartório tem teto temporal. (4) Motor limita abono ao dia obrigatório. (5) Chip continua em linha. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, nas cinco origens existentes. Recusas legítimas por batida/cadastro vão à lista do admin. Padrão autoridade única e idempotência. S2. | MEDIR | O67 / O66 | `app/ponto/services/flip_auto.py:258–333`, `app/ponto/management/commands/celula_veredito_velho.py:94–109,140–210`, `app/ponto/services/cartorio.py:928–959,1586–1624`, `app/ponto/motor_calculo_v2.py:1451–1477,2885–2915`, `app/templates/ponto/espelho.html:206–207` |
| 2269 | ESPURIA-TELA-DECLARADA-X-LANCADA | **ESTRUTURA.** Parcial. Mostra número da disputa aberta globalmente e decisor no dia. Chip ainda omite a distinção de origem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, apresentar proveniência e disputa a partir dos dados existentes. Padrão trilha de proveniência. S4. | MEDIR | ESPURIA-TELA | `app/templates/ponto/espelho.html:14–20,206–210`, `app/ponto/models.py:791–794,816–820`, `app/ponto/services/espelho.py:333–342` |
| 2271 | ESPURIA-TELA-FERIADO-CARD | **ESTRUTURA.** Escolha declarada. A opção aprovada mantém o card atual; feriado isolado não satisfaz a condição do card. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, registrar a escolha de apresentação já aprovada. Padrão leitura do campo existente. S2. | AVISO | ESPURIA-TELA | `app/docs/BACKLOG.md:2271`, `app/templates/ponto/espelho.html:181`, `app/ponto/services/espelho.py:895` |
| 2194 | [nome]-FILA-OPUS | **ESTRUTURA.** Oferta usa o mesmo predicado no calendário e na view. Falta aviso de posto fechado; provas residuais de registro e concorrência continuam na fila. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, aviso contextual pelo posto já cadastrado e teste das portas existentes. Padrão validação contextual e concorrência transacional. S2. | MEDIR | Obra registrada na linha 2194 | `app/colaboradores/services/calendario.py:871–873`, `app/ponto/views.py:3702–3747`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:11`, `app/escala/models.py:1041–1065`, `app/docs/BACKLOG.md:2194` |
| 2256 | TRIAGEM-FILA-OPUS-V6 | **ESTRUTURA.** Backend admite batida sem selfie. Online libera; offline com câmera indisponível esconde confirmação. Demais resíduos de temporização da v6 [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, nas cascas da triagem e no selo existente. Padrão admissibilidade única e máquina de estados. S6. | MEDIR | TRIAGEM-OFFLINE-SEM-CAMERA | `app/ponto/registro_batida.py:110–121,171–231`, `app/templates/ponto/triagem/apto.html:124,150–165,243–257`, `app/scripts/check_a_lei_batida.py:13–21`, `app/docs/LEIS.md:78` |
| 1641 | O190 | **ESTRUTURA.** Não. Vigia periódico executa Django. A porta `suite_nucleo.sh` mencionada no registro não foi encontrada na cópia. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, reaproveitamento da porta de suíte registrada, quando disponível. Padrão runner compartilhado. S10. | MEDIR | SUITE-DO-NUCLEO-ENTRA-NA-REGUA | `bin/vigia_arvore.sh:72–89`. Registro de 04/10 de 515 testes verdes na raia, recomposto em `app/docs/BACKLOG.md:1339`. |

### Causas comuns e donas

- **2854 e 2842** — a parcela do vigia pareador é a mesma dívida. A dona é VIGIA-PAREADOR-DIA-CIVIL. O relógio interno permanece na TIPO-NA-FONTE. (`app/docs/BACKLOG.md:2842,2854`)
- **2746 e 2749** — defeitos do retorno do mesmo contador. Dona O169. As linhas 2748 e 2752 são lacunas de certificação dessa mesma obra. (`app/ponto/services/cluster_espurio.py:90–152,229–305`)
- **2720 e 2721** — mesma família GPS, dona BO-0611-05. O primeiro problema está nos leitores e o segundo no estado e transporte do fix. A 2256 pertence à admissibilidade da TRIAGEM-OFFLINE-SEM-CAMERA. (`app/docs/BACKLOG.md:2692,2720–2721,2256`)
- **2745 e 2925** — mesma família de reversões duráveis, com defeitos distintos de publicação e sobrescrita. Donas REVERTER e CURA-DE-FASE, respectivamente. (`app/docs/BACKLOG.md:2745,2925`)

### Sondas necessárias

**Regra comum:** universo integral da competência por empresa, obtido por `universo_da_competencia`, com as janelas reais. Rodar em 12/2026 e repetir em 11/2026 com o mesmo filtro causal. Nas classes históricas, acrescentar a competência do laudo e sua anterior. Contar colaboradores distintos, dias, minutos por rubrica e FP/FN contra o juiz real. Qualquer indeterminado impede declarar FP/FN zero. (`app/ponto/services/fechamento.py:505–568`, `app/docs/CORTES.md:724`)

Para impacto financeiro, usar o motor em **sombra**, `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True, retornar_objeto=True)`. Confrontar com o TXT vigente por `competencia_entregue`, `montar_linhas_export` e `diff_de_linhas`. (`app/ponto/services/fechamento.py:648–695`, `app/folha/export.py:668,743,802`, `app/folha/services/vigia_txt.py:120,207`)

- **S1 — 2745, 2925, 1382.** Leitura dos atos de reversão, trilhas e fechamentos da competência inteira, via `julgar_vinculo`, `carimbo_gravado.foto`, `_mudou` e `hash_do_gravado`. Filtrar reversão ausente/sobrescrita, referência de modelo errada e divergência carimbo × valor. Contar atos, colabs, minutos e alterações de exportadas. Reproduzir falha de escrita e duas corridas no mesmo minuto em sombra. Incluir 10/09 e 09/08 de 2026. (`app/ponto/management/commands/censo_fase_12x36.py:424–428`, `app/ponto/management/commands/carimbo_gravado.py:39,72`, `app/ponto/portas/regen_exportada.py:62`)
- **S2 — 2854, 1623, 2842, 2821, 2818, 2820, 1548, 2271, 2194.** Uma passagem pela frota completa de células, vínculos, turnos e batas, incluindo as bordas das janelas. Consultar `censo`, `medir_pausa_faltando`, `medir_sobra_com_tipo_trocado`, `dataset_furos`, `status_dos_dias_lavrados`, `avaliar_fila`, `marcos_vencidos`, `impressao_insumos` e o calendário. Contar divergência civil/turno, relógio, colisão efetiva de impressão, rótulo, irregular fora de vínculo, tipo recusado por motivo, veredito velho, cobrança prematura, abono em folga, chip e oferta de feriado com posto fechado. Leitura em produção e rejulgamento, motor e concorrência em sombra. O67 e O172 também em 09/08 de 2026. (`app/ponto/services/vigia_pareador_celula.py:42`, `app/ponto/management/commands/tripwire_celulas.py:70,201`, `app/relatorios/furos.py:122`, `app/ponto/status_dia.py:221–289`, `app/ponto/services/flip_auto.py:258`, `app/ponto/services/cartorio.py:500,928`, `app/colaboradores/services/calendario.py:290,871–873`)
- **S3 — 1701.** Leitura de todas as decisões administrativas vigentes de HE, confrontando `minutos_na_decisao` com `minutos_fora_por_dia` e aplicando `acima_do_limite` aos minutos novos. Contar colaboradores, dias e minutos que deveriam voltar à Gestão de HE. Alterações de composição das pontas com total idêntico ficam indeterminadas quando a foto não permite reconstruí-las. (`app/ponto/models.py:1315–1319,1356–1358`, `app/ponto/services/he_pendente_lavrado.py:60–90`, `app/ponto/portas/he.py:297–313`)
- **S4 — 2672, 2269.** Leitura de todas as ausências, referências de documentos e disputas da competência. Confrontar storage × referência viva e proveniência × informação publicada por `montar_dias`. Contar anexos órfãos, referências quebradas, ausências com origem omitida, colabs e minutos. Rollback externo e referências compartilhadas em sombra. Arquivos sem vínculo recuperável ficam indeterminados. (`app/ponto/services/ausencia.py:278–320`, `app/ponto/services/espelho.py:410,1258`, `app/ponto/models.py:791–794,816–820`)
- **S5 — 2746, 2749, 2748, 2752.** Leitura de todos os clusters encerrados por RECONCILIAR, pela função `contador_cluster_encerrado_sem_lastro`, incluindo data nula, célula ausente e ata não medida. Contar assinaturas vivas, indeterminados, donos inválidos, chamados, colabs e minutos. Provar RC2 pelo comando real com ORM e dois aplicadores simultâneos de `tratar_legado_encerrado_sem_lastro` em sombra. (`app/ponto/services/cluster_espurio.py:15,90–152,229–305`, `app/ponto/management/commands/detectar_cluster_espurio.py:46–64,92–104`)
- **S6 — 2720, 2721, 2256.** Leitura de todas as batidas, postos e chamados, filtrando discordâncias de `tem_gps` e `verificar_geofence`. Reproduzir em sombra as duas cascas e PWA com GPS parcial, zero, negado, antigo, timeout, câmera indisponível e falha de IndexedDB. Contar batidas aceitas/recusadas, avisos indevidos, colabs e minutos. Tentativas que nunca chegaram ao servidor e metadados omitidos têm impacto histórico [nao verificado]. (`app/ponto/services/geofence.py:126,254–287`, `app/ponto/registro_batida.py:171`, `app/static/pwa.js:107–153`)
- **S7 — 1652.** Leitura da árvore inteira pelos contratos de `PENDENTES`, comparando impressões cruas, tokenização e natureza efetiva do sítio. Contar falsos pendentes, comentários intencionais e fontes não analisáveis. Havendo leitor funcional atingido, medir sua classe na frota e o delta financeiro em sombra. (`app/core/juizes.py:387,506`, `app/core/censo_fonte.py:36`, `app/ponto/tests/test_contract_juiz_fechamento.py:58–65`)
- **S8 — 2815.** Ensaio nas duas cascas pela rotina HTMX existente, com 200/201 caracteres, 401, 502, JSON curto, HTML e texto vazio. Contar divergências das mensagens esperadas e operações afetadas. Frequência histórica por competência e impacto em colabs/minutos [nao verificado]

[truncado em 20000 de 21396 caracteres]

## 19/12 02:13 · sessao fb55cec87e05 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 26 | proximo: MEDIR por causa | onde: app/docs/CORTES.md:724

**Critério aplicado.** As 26 dívidas têm causa ESTRUTURA nos sítios examinados. Nenhuma dispõe de medida causal completa nos termos da FOLHA-ESTRATIFICA. A distinção entre causa de cadastro, batida e estrutura segue `app/docs/LEIS.md:124` e `app/docs/CORTES.md:724`.

A quarta pergunta está respondida na coluna **cabe na origem**, utilizando os padrões documentados em `app/docs/PLANO-PADROES.md:49-60` e `app/docs/GLOSSARIO.md:11-20`. Disponibilidade de peças comerciais prontas [nao verificado].

### Peneira

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 1917 | ESMERIL-7-ACHADOS | ESTRUTURA. Sete funções permanecem sem chamador de produção. L-111 mantém a dívida viva. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, aposentadoria no marco das famílias. Peça: análise estática de referências. | MEDIR | ESMERIL de ausência e folha | `app/ponto/services/vigia_ausencia.py:246`, `app/ponto/services/ausencia.py:1290`, `app/ponto/catalogo/ausencias.py:208`, `app/folha/export.py:201`, `app/folha/porta_export.py:873`, `app/ponto/services/fechamento.py:1927`, `app/folha/retrato_folha.py:1512`, `app/docs/LEIS.md:139` |
| 1939 | DESCARTADAS-SEM-LEITOR | ESTRUTURA. Juízo da hora existe. Contador permanece sem leitor. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, contador existente no placar ou aposentadoria pela L-111. Peça: contador de observabilidade. | MEDIR | ESMERIL-PENDENTE, batida | `app/api/hora_do_aparelho.py:124-184`, `bin/esmeril_batida_censo_de_hoje.txt:15` |
| 1954 | FICHA-LE-O-CARIMBO | ESTRUTURA. Juíza existe, ficha omite a célula. Teto atual do teste é 92. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, alimentar a juíza no leitor. Peça: fonte única. | MEDIR | CASA-ESCALA-E4 | `app/colaboradores/services/ficha.py:125-129`, `app/escala/alimentacao.py:240-298`, `app/core/tests/test_selo_performance.py:146-153` |
| 1957 | DOIS-DESTINOS-NA-LINHA | ESTRUTURA. Dois propositores ainda independentes. | 2 no smoke de 25/10, BACKLOG:1957. Frota [nao verificado] | [nao verificado] | [nao verificado] | Sim, fonte única do destino na lista existente. | MEDIR | TERMOMETRO-VIRA-LISTA | `app/escala/services/regua_na_lista.py:38`, `app/ponto/services/esmeril_espelho.py:243`, `app/escala/services/cadastro_realidade.py:1061-1088` |
| 1962 | GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA | ESTRUTURA de instrumento. Atalho fixa o container vivo e selo recomenda o atalho. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, contexto de execução da cópia. Peça: execução isolada. | MEDIR | ESMERIL-DO-MARCO | `bin/gerar_diagrama.py:15-16`, `app/core/tests/test_selo_diagrama_do_codigo.py:44-47`, `app/core/management/commands/gerar_diagrama.py:911-941` |
| 1975 | V-FASE-FILA-MIUDOS | ESTRUTURA. Fio mostra primeira proposta. Flag C10 pode envelhecer, mas a porta atualmente oferece Plano de Folgas. Substring, C9 e pré-filtro incompleto persistem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, leitores da lavra e insumos completos do juiz existente. Peça: CQRS e fonte única. | MEDIR | V-FASE-DONO-AS-OF | `app/chamados/services/proposta_no_fio.py:59-70`, `app/escala/services/cadastro_realidade.py:431-443,480-489,1098-1105`, `app/escala/tests/test_o261_v_fase_na_lista.py:205-208`, `app/ponto/management/commands/pautas_discordantes.py:86-104`. Declaração do censo em JUIZES.md [nao verificado] |
| 2055 | TRAVAS-SEM-MEMORIA | ESTRUTURA de instrumento. T1 confere formato do motivo, sem conferir PRONTO. T2 continua registrado. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, guarda existente e identidade da cópia publicada. Peça: controle de entrada de CI. | MEDIR | TRAVAS-SEM-MEMORIA | `bin/suite.sh:331-345`, `bin/tests/test_suite_motivo.sh:104`, `bin/relato.sh:232-245`, `app/docs/BACKLOG.md:2060` |
| 2074 | R1-E6PLACAR-2O-NUMERO | ESTRUTURA de publicação. Ainda publica segundo número abaixo do R1. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, publicador lê fonte única. | MEDIR | R1-REMEDE | `bin/gerar_estado.py:146,166-175`, `app/core/espelho_verdade.py:181-185` |
| 2075 | R1-ROTULOS-FILA | ESTRUTURA. Rótulo dos excluídos corrigido. Máximo da glob, PRODUCAO/SOMBRA e selo sem confronto de valores persistem. Cabeçalho VERBATIM [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, procedência e rótulo na fonte. Peça: fonte única e selo. | MEDIR | R1-REMEDE | `app/core/espelho_verdade.py:189`, `bin/gerar_estado.py:48-57`, `app/core/placar_estrutural.py:120-133`, `app/core/tests/test_r1_termometro_uma_medicao.py:48-71` |
| 2087 | BATERIA-DINHEIRO | ESTRUTURA de certificação. Bateria parcial declarada, uma família coberta. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, casos já existentes nas matrizes das famílias. Peça: testes por cenários. | MEDIR | BATERIA-DINHEIRO | `app/core/placar_estrutural.py:74-114`, `app/docs/LEIS.md:159` |
| 2100 | O169-ATA-VAZIA-FOLGA | ESTRUTURA de teste. **Já faz a regra**. Falta a combinação folga e ata vazia no teste. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, caso combinado no teste existente. Peça: teste de regressão. | MEDIR | O169 | `app/ponto/services/cluster_espurio.py:27-32`, `app/chamados/juizes.py:507-522`, `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:86-111` |
| 2102 | O169-LIMIAR-15-DUPLO | ESTRUTURA. Mesmo limiar, duas representações temporais e dois caminhos. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, fonte existente da razão da sobra. Peça: fonte única. | MEDIR | O169 / RAZAO-DA-SOBRA | `app/escala/orfa_classe.py:16-24,78-89`, `app/ponto/services/cluster_espurio.py:33-39` |
| 2110 | PAUTA-08-FILA-OPUS | ESTRUTURA. Reversão pula pauta feita individualmente. Autor criado fora do atomic. Janela pk-morto declarada. Docstring atual distingue PAGO e DEVIDO. Conflito entre as duas linhas de LEIS [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, reversão do agregado na porta existente. Peça: atomicidade transacional. | MEDIR | H12H06-B-PAUTA-08 | `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:6-12,197-198,225-228,283-293`, `app/pautas/services.py:304-319`, `app/docs/LEIS.md:125,177` |
| 2126 | PORTA-CONFERE-TRAVA-C3 | ESTRUTURA. Recusa da resposta sem veredito já existe. Pode interromper o lote antes da pauta. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na porta sob a própria trava. Peça: revalidação transacional. | MEDIR | PORTA-CONFERE-TRAVA | `app/chamados/models.py:2274-2293`, `app/chamados/services/competencia_trancada.py:221-237` |
| 2128 | A-TELA-V18-FILA | ESTRUTURA. Protestos contados em memória, semântica DRY e unidade dia-colab declaradas. `finally` pode mascarar exceção. Dedupe/K6 e mutantes faltantes [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, no cartório e testes existentes. Peça: consistência transacional e selo. | MEDIR | A-TELA-DO-DIA-LE-UM-JUIZ | `app/ponto/services/cartorio.py:1199-1224,2458-2503`, `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:342-372` |
| 2133 | RAIZ-DA-DISPUTA-REAGE-A-REGEN | ESTRUTURA. Reconciliador seleciona célula sem acusação. Juiz considera acusação do dia inteiro. | 66 perguntas, 26 na comp. 11, medida de 03/12. Colabs [nao verificado] | [nao verificado] | [nao verificado] | Sim, reavaliar fundamento do episódio pela autoridade existente após regen. Peça: reconciliação level-triggered. | MEDIR | RAIZ-DA-DISPUTA-REAGE-A-REGEN | `app/chamados/reconciliador.py:798-829`, `app/chamados/juizes.py:1684-1691`, `app/docs/BACKLOG.md:2896` |
| 2134 | FIO-E0-V4-CARTAO-DIZ-O-FATO | ESTRUTURA. Guarda identidade e motivo, porém recalcula marco esperado. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, acervo no nascimento da pergunta. Peça: snapshot imutável. | MEDIR | FIO-E0-V4 | `app/chamados/models.py:3020-3049,3674-3687`, `app/chamados/juizes.py:2128-2150,2317-2323` |
| 2138 | SEGREDO-ARGV-VIGIA | ESTRUTURA de instrumento. Reteste ainda passa senha pelo argv. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, peça já existente `teste_envfile`. | MEDIR | SEGREDO-ARGV-VIGIA | `app/core/esteira_vigia.py:750-756`, `bin/recursos.sh:105-117` |
| 2140 | VIGIA-IDS-EM-SH | ESTRUTURA de instrumento. IDs lidos do log entram em comando de shell. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, argumentos separados na chamada existente. | MEDIR | SEGREDO-ARGV-VIGIA / VIGIA-IDS-EM-SH | `app/core/esteira_vigia.py:740,750-764` |
| 2144 | A4-FILA-DO-OPUS | ESTRUTURA. ESPERA cobre estados atuais. Falta guarda contra estado novo. Histórico corrigido. API oferece anexo que a porta de férias recusa. | 12 pessoas em 21 lançamentos na medida do histórico, 17/12. Alcance restante [nao verificado] | [nao verificado] | [nao verificado] | Sim, mapa de estados e capacidade da porta na origem. Peça: máquina de estados e fonte única. | MEDIR | A4-ESPELHO-AUSENCIA-ABERTA | `app/ponto/services/dia_decidido.py:144-149,476-479,668-674`, `app/ponto/services/ausencia.py:1030,1149-1164`, `app/api/views.py:1021-1041`, `app/docs/BACKLOG.md:2145` |
| 2146 | A4-FILA-TEXTO | ESTRUTURA. Crachá usa `get_status_display`, enquanto palavra do dia lê ESPERA. Grafia permanece nas fontes. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, apresentação lê uma fonte e corrige a grafia nela. | MEDIR | A4-ESPELHO-AUSENCIA-ABERTA | `app/templates/ponto/espelho.html:206`, `app/ponto/models.py:707`, `app/ponto/services/dia_decidido.py:148,476-479` |
| 2162 | MESA-BOTOES-CEGOS-SEM-TRATADOR | ESTRUTURA. Dois botões sem despacho correspondente. Teste altera e apaga diretamente. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, despacho existente da ação. Peça: teste de integração da porta. | MEDIR | MESA-BOTOES-CEGOS-SEM-TRATADOR | `app/templates/chamados/partials/modal_fio.html:188-205`, `app/chamados/services/fio.py:818-825,1019`, `app/chamados/tests/test_corrigir_pergunta_cega.py:61,67` |
| 2171 | MATERIALIZACAO-HORA-FALTOU-APLICADA | ESTRUTURA. Testemunha da tela retorna aplicada pelo carimbo. Juiz real exige testemunha externa. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, estado de aplicação lê veredito real. Peça: fonte única. | MEDIR | MATERIALIZACAO-HORA-FALTOU-APLICADA | `app/chamados/services/materializacao.py:968-994`, `app/chamados/juizes.py:743-765`, `app/chamados/models.py:3187-3204` |
| 2173 | VIGIA-DO-TMUX | ESTRUTURA de instrumento. Empurrão fixo permanece. **Congelamento declarado**, com instalação revogada. | [nao verificado] | [nao verificado] | [nao verificado] | Conduta já declarada no corte. Peça: supervisão de processo e deduplicação. | MEDIR | VIGIA-DO-TMUX | `bin/keepalive.sh:4-8`, `app/docs/CORTES.md:676,684` |
| 2202 | WATCHDOG-NOS-LANCADORES | ESTRUTURA de instrumento. Régua e pre-push ainda lançam por caminhos próprios. Cobertura efetiva por watchdog [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, nos lançadores existentes. Peça: watchdog de processo. | MEDIR | SUITE-OOM-FAIL-FAST-V2 | `bin/regua.sh:165-169`, `bin/pre-push.sh:142-146`, `bin/suite.sh:886-920` |
| 2208 | SIMPLIFICA-FILA-OPUS | ESTRUTURA de instrumento. Certificação depende do job; lançador externo [nao verificado]. Imagem e árvore já são passadas, árvore medida duas vezes antes do run, resíduos filtrados. B3 declara escopo no merge. Certificador lê LABELS e recibo. Reprodução do rc 3 e primeira suite pós-pouso [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, fronteiras existentes da suite, certificador e B3. Peça: proveniência do artefato de CI. | MEDIR | SIMPLIFICA-V3 | `bin/suite.sh:119-179,775-792,876-892`, `app/core/tests/test_ambiente_do_run.py:44-55`, `bin/disjuntor.py:2472-2485,2573-2577`, `bin/pista_certifica.sh:73-111`, `bin/hook_stop_fila1.py:6-12` |

### Dívidas com causa comum

- **1917 e 1939** — sítios sem consumidor de produção. Dona ESMERIL, no marco da família correspondente, pela L-111. `app/docs/BACKLOG.md:1917,1939`, `app/docs/LEIS.md:139`.
- **2074 e 2075** — publicação e procedência da medida R1. Dona **R1-REMEDE**. `bin/gerar_estado.py:48-57,166-175`.
- **2138 e 2140** — mesma função de lançamento do reteste. Dona **SEGREDO-ARGV-VIGIA**, agrupando o ajuste de argumentos registrado em VIGIA-IDS-EM-SH. `app/core/esteira_vigia.py:750-764`.
- **2144 e 2146** — apresentação da ausência aberta por fontes distintas. Dona **A4-ESPELHO-AUSENCIA-ABERTA**. `app/ponto/services/dia_decidido.py:148,479`, `app/templates/ponto/espelho.html:206`.

### Sondas necessárias

Universo comum de produto — todos os colaboradores e dias das competências 12/2026 e 11/2026, pela janela da empresa e incluindo competências exportadas atingidas pelos laudos, sempre com repetição na anterior. Confrontar o filtro causal com a resposta real no universo inteiro, exigindo falso positivo e falso negativo zero. `app/folha/export.py:47,668`, `app/docs/CORTES.md:724`.

Para minutos e exportações, utilizar `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, calcular_devido=True)` na sombra e confrontar com `valores_do_gravado`, `classificar_export` e `montar_linhas_export`, por competência, colaborador e rubrica. `app/ponto/services/fechamento.py:648-675`, `app/ponto/portas/regen_exportada.py:77`, `app/folha/export.py:802,879`.

| Dívidas | Sonda |
|---|---|
| 1917, 1962, 2055, 2138, 2140, 2173, 2202, 2208 | **Instrumentos, sombra.** Censo dos sete sítios e das entradas reais de execução. Exercitar contexto da cópia, PRONTO, identidade do aval, argumentos, estados do vigia, watchdog e certificação. Contar chamadores, execuções indevidas, recusas, interrupções e divergências de identidade por período. Efeito indireto em colabs, minutos e competências [nao verificado]. `bin/gerar_diagrama.py:15`, `bin/suite.sh:331-345,886-920`, `app/core/esteira_vigia.py:750`, `bin/pista_certifica.sh:73-111`. |
| 1939 | **Batidas, leitura de produção.** Universo integral de batidas por competência, `descartadas(qs)` por colaborador, separar timestamp ausente e descarte real, contar colabs e batidas descartadas. Consequência financeira pelo motor na sombra. `app/api/hora_do_aparelho.py:124-184`. |
| 1954, 1957, 1975 | **Cadastro, vínculos e realidade, leitura de produção.** Comparar `vinculo_do_dia` com e sem célula, `sugerir_destino` com propositor da lista, propostas disponíveis com exibidas no fio, aplicabilidade lavrada com piso vigente, corte de C9 e pré-filtro de pautas com insumos completos do juiz. Contar cada divergência causal, colabs únicos e dias. Dinheiro na sombra. `app/escala/alimentacao.py:240`, `app/escala/regua_defesa.py:238`, `app/escala/services/propositor.py:382`, `app/chamados/services/proposta_no_fio.py:59`, `app/ponto/management/commands/e6_oraculo.py:53`. |
| 2074, 2075, 2087 | **R1 e bateria, sombra.** Comparar publicação com a fonte efetivamente citada, número, data, origem e classificações; rodar os cenários existentes das quatro famílias e identificar cobertura faltante. Cruzar classes estruturais descobertas com o oráculo real e medir rubricas. `bin/gerar_estado.py:32,128`, `app/core/placar_estrutural.py:74-133`, `app/ponto/management/commands/e6_oraculo.py:53`. |
| 2100, 2102 | **Clusters, leitura de produção e teste na sombra.** Aplicar `_leitura_da_celula` e `razao_da_sobra` às mesmas ocorrências de toda a competência. Filtrar folga sem ata e discrepâncias da assinatura atribuíveis ao limiar, incluindo virada e segundos. Contar chamados, dias e colabs, e apurar dinheiro caso haja alteração. `app/ponto/services/cluster_espurio.py:15-39`, `app/escala/orfa_classe.py:78-89`. |
| 2110, 2126, 2128, 2133, 2134, 2162, 2171 | **Células, perguntas, disputas e pautas, universo compartilhado.** Ler todo o acervo das competências. Filtrar filhas de cabeça feita, respostas reaparecidas sob trava, protestos/releituras inconsistentes, pergunta sobrevivente sem fundamento do episódio, marco alterado após nascimento, pergunta cega com ação sem despacho e aplicada sem testemunha. Contar colabs, perguntas, dias, pautas e indeterminados. Reversão, concorrência, regen, POST e motor exclusivamente na sombra. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-144,283-293`, `app/chamados/services/competencia_trancada.py:221-237`, `app/ponto/services/cartorio.py:1006,2397`, `app/chamados/juizes.py:756,974,1042,2176`, `app/chamados/services/materializacao.py:968`. |
| 2144, 2146 | **Ausências, leitura de produção.** Universo inteiro de colab-dia e ausências, incluindo férias e histórico. Comparar estados de ABERTAS, ESPERA, palavra do dia, crachá e capacidade de anexar. Contar falta de chave, divergência textual, duplicidade histórica e ofertas recusadas pela porta. Replay de API na sombra. `app/ponto/services/dia_decidido.py:443-479,625-687`, `app/ponto/services/ausencia.py:1149-1164`, `app/api/views.py:1017-1041`. |

### Medidas anteriores aproveitáveis

- **1957** — dois casos no smoke de 25/10. `app/docs/BACKLOG.md:1957`.
- **2133** — 66 perguntas abertas, 26 na competência 11, em 03/12 às 10h25. Fonte registrada `logs/INTERVALO-SEM-PREVISTO/fern2_sonda`. `app/docs/BACKLOG.md:2896`.
- **2144** — 21 lançamentos de 12 pessoas no item histórico, em 17/12 às 17h15. Fonte registrada `logs/FILA-LIVRE/sonda_1712s`. `app/docs/BACKLOG.md:2145`.

Para essas medidas, repetição na competência anterior, minutos, exportação errada e falsos positivos/negativos zerados permanecem [nao verificado].

### Total por destino

| Destino | Total |
|---|---:|
| CURADA | 0 |
| AVISO | 0 |
| LISTA AO DP | 0 |
| FATIA DA OBRA DONA | 0 |
| MEDIR | 26 |
| **TOTAL** | **26** |

Apliquei literalmente a regra **sem número causal admissível = MEDIR**, inclusive às dívidas de instrumentos, apresentação e cobertura de testes. As curas parciais estão identificadas na tabela. Nenhuma fatia recebe autorização por estimativa. `CLAUDE.md:233-238`, `app/docs/CORTES.md:724`.

Hash Git efetivo da cópia [nao verificado].

## 19/12 02:11 · sessao f8f3f5203af4 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: resolver o efeito da carga ampliada sobre turnos já fechados, conforme D2 | onde: app/ponto/turnos.py:459

## PAREI — D2

A ampliação da carga interfere no reconhecimento de batidas internas por `_marca_intra_duracao`, podendo alterar a saída de um turno já fechado. `app/ponto/turnos.py:459-472,1211-1212`

**Contraexemplo por leitura do código**, com vínculos A até D e B desde D+1, DNA de 01:00–00:00, sem pausa declarada e sem ata interveniente.

| Batida | Instante |
|---|---|
| E | D 23:00 |
| S1 | D+1 22:00 |
| S2 | D+2 00:30 |

O teto declarado é 1.620 minutos. O fechamento normal de jornadas previstas de 23 horas já está contemplado pelo controle de preservação da main. `app/ponto/turnos.py:85-89`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`

| Resultado do segmento A | Borda atual | Borda proposta |
|---|---|---|
| Dia | D | D |
| Saída | S1 | S2 |
| Minutos brutos | 1.380 | 1.530 |

A borda atual exclui S2. Com a ampliação, S2 fica a 30 minutos do marco de saída, enquanto S1 fica a 120 minutos. O ramo `S,S` carimba S1 como interna e S2 passa a fechar o turno, acrescentando **150 minutos**. `app/ponto/turnos.py:333-346,459-472,1387-1392,1514-1517,1986-1992`

Resultado deduzido estaticamente. Execução e incidência na frota [nao verificado]. Identidade integral com a main implantada [nao verificado].

## Conta da borda D1

Meia-noite de D+1 mais `ENVELOPE_FECHO_SEGUNDOS` resulta em D+2 às 02:00. O último microssegundo de D, acrescido de 26 horas, chega a D+2 às 01:59:59.999999. `app/ponto/turnos.py:390,1986-1992`

## D4 — redação sugerida para o cron

> Lavra os pares acima do teto do dia, separados ou fechados com aviso, para a lista Cadastro x Realidade (C9). A situação é declarada pelo pareador.

`app/config/crons.py:556-558`, `app/ponto/turnos.py:188-221`

A construção foi interrompida pela condição expressa de D2. Nenhum arquivo foi alterado. REDs e mutantes permanecem pendentes [nao verificado].

## 19/12 02:11 · sessao 2ac20ae7565a · - · - · origem=Ronald (tmux)

- **2133 — ESTRUTURA, MEDIR.** A reconciliação filtra células que não acusam, e o juiz mantém a pergunta viva pela acusação do dia inteiro. `app/chamados/reconciliador.py:798-829`, `app/chamados/juizes.py:1684-1691`. Medida de 03/12 registra 66 perguntas, 26 na competência 11, sem quantidade de colaboradores, minutos ou repetição na anterior. `app/docs/BACKLOG.md:2896`. Dona RAIZ-DA-DISPUTA-REAGE-A-REGEN.
- **2134 — ESTRUTURA, MEDIR.** O nascimento guarda identidade e texto, porém o previsto deriva novamente da escala ativa. `app/chamados/models.py:3020-3049,3674-3687`, `app/chamados/juizes.py:2128-2150,2176-2193`. Padrão snapshot imutável. Dona FIO-E0-V4.
- **2138 e 2140 — ESTRUTURA de instrumento.** Mesma função lança senha no argv e interpola IDs de log em shell. `app/core/esteira_vigia.py:740,750-764`. Padrões existentes env-file `bin/recursos.sh:105` e argumentos separados. Impacto monetário [nao verificado]. Dona SEGREDO-ARGV-VIGIA/VIGIA-IDS-EM-SH, lançador comum.
- **2144 — ESTRUTURA, MEDIR.** Mapa ESPERA coincide atualmente com ABERTAS, mas acesso direto ainda pode falhar. `app/ponto/services/dia_decidido.py:146-149,479`, `app/ponto/services/ausencia.py:1030`. Item histórico curado, 21 lançamentos de 12 pessoas registrados em 17/12. `app/docs/BACKLOG.md:2145`. API ainda oferece anexo que a porta de férias recusa. `app/api/views.py:1035`, `app/ponto/services/ausencia.py:130-136,1149-1164`. Dona A4-ESPELHO-AUSENCIA-ABERTA.
- **2146 — ESTRUTURA, MEDIR.** A frase exata do crachá é composta no template com `get_status_display`, fonte distinta de ESPERA, ambas sem acento. `app/templates/ponto/espelho.html:206`, `app/ponto/models.py:707`, `app/ponto/services/dia_decidido.py:148`. Mesma dona A4, padrão fonte única.
- **2162 — ESTRUTURA, MEDIR.** Botões acionados pelo filtro `pergunta_cega` não possuem despacho correspondente, e teste altera/apaga objeto diretamente. `app/chamados/templatetags/chamados_extras.py:6-11`, `app/templates/chamados/partials/modal_fio.html:188-205`, `app/chamados/services/fio.py:818-825,1019`, `app/chamados/tests/test_corrigir_pergunta_cega.py:61,67`. Dona MESA-BOTOES-CEGOS-SEM-TRATADOR.

Sondas agrupadas e provas adicionais enviadas ao agente principal.

## 19/12 02:11 · sessao 2868ab80ba93 · - · - · origem=Ronald (tmux)

Verifiquei as nove dívidas solicitadas. Todas têm causa ESTRUTURA pela L-099 (`app/docs/LEIS.md:124`). Nenhum laudo fornecido permite fechar a medida de impacto conforme `app/docs/CORTES.md:724`.

- **2745 e 2925:** defeitos confirmados na durabilidade das reversões. `aplicar_col900.py:78–89` e `censo_fase_12x36.py:398–423`.
- **2854 e 2842:** compartilham a divergência temporal do vigia. O armazenamento civil das órfãs é deliberado em `escala/utils.py:1958–1983`, exigindo conciliação com a classificação por turno em `supra_juiz.py:560–565`.
- **1701:** o estado administrativo vale pelo dia, embora o corte declare a recusa pelos minutos decididos. `he.py:520–522`, `gestao_he.py:302–310`, `CORTES.md:461`.
- **1382:** testemunha temporal inadequada e identificação incorreta do objeto confirmadas. `fechamento.py:2019–2025`, `regen_exportada.py:315`.
- **2672:** referência viva e rollback externo permanecem riscos estruturais. `ausencia.py:278–297,427–454`.
- **1623:** comparação pela própria célula já evita o efeito alegado entre dias diferentes. `cartorio.py:1631–1644`.
- **2746 e 2749:** mesma função e dona O169. Não medidos escapam do contador, e o vocabulário retornado contraria a L-099. `cluster_espurio.py:116–152`.

Encaminhei ao agente principal as sondas consolidadas, os padrões aplicáveis e as obras donas. Nenhuma escrita executada. Uma janela de leitura excedeu aproximadamente 120 linhas e houve repetição parcial após truncagem da saída.

## 19/12 02:10 · sessao ad70588b191e · - · - · origem=Ronald (tmux)

Conferidas as oito linhas. Destinos indicados:

- **1803 — MEDIR, ESTRUTURA.** O309. Ajuda correta em conteúdo, ainda fixada no template. Peça existente `AJUDA` da matriz. `app/templates/core/config/aplicacoes.html:35–52`, `app/docs/LEIS-UI.md:78–85`, `app/holerite/matriz.py:394–416`.
- **2721 — MEDIR, ESTRUTURA.** BO-0611-05. GPS usa relógio de recebimento e perde metadados na sincronização. Estado único e transmissão integral. `app/templates/ponto/bater_ponto_v2.html:198–218`, `app/static/pwa.js:107–117,144–153`.
- **1548 — MEDIR, ESTRUTURA**, com segregação causal das subclasses CADASTRO/BATIDA para o admin. O67/O66. Guardas e cálculo já presentes, chip inline persiste. `app/ponto/services/flip_auto.py:258–333`, `app/ponto/services/cartorio.py:928–959,1586–1624`, `app/ponto/motor_calculo_v2.py:2885–2915`, `app/templates/ponto/espelho.html:206–207`.
- **2269 — MEDIR, ESTRUTURA.** ESPURIA-TELA. Número da disputa aberta aparece; origem da ausência não aparece no chip. `app/templates/ponto/espelho.html:14–20,206–210`, `app/ponto/models.py:791–794,816–820`.
- **2271 — AVISO, ESTRUTURA.** ESPURIA-TELA. Opção atual explicitamente declarada. `app/docs/BACKLOG.md:2271`, `app/templates/ponto/espelho.html:181`, `app/ponto/services/espelho.py:895`.
- **2194 — MEDIR, ESTRUTURA.** Dona registrada na própria linha. Predicado compartilhado; falta alerta contextual de posto fechado. `app/colaboradores/services/calendario.py:871–873`, `app/ponto/views.py:3702–3747`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:11`, `app/escala/models.py:1041–1065`. Testes residuais também registrados no BACKLOG.
- **2256 — MEDIR, ESTRUTURA.** TRIAGEM-OFFLINE-SEM-CAMERA. Offline esconde confirmação quando câmera indisponível, contrariando a lei. `app/templates/ponto/triagem/apto.html:124,150–165,243–257`, `app/ponto/registro_batida.py:110–121,171–231`, `app/docs/LEIS.md:78`. Máquina de estados, admissibilidade única.
- **1641 — MEDIR, ESTRUTURA.** SUITE-DO-NUCLEO-ENTRA-NA-REGUA. Vigia só chama Django; porta ausente na cópia. `bin/vigia_arvore.sh:72–89`, `app/docs/BACKLOG.md:1339` registra 515 testes na raia. Impacto em colabs/minutos [nao verificado].

Total 7 MEDIR, 1 AVISO. Sondas detalhadas comunicadas ao agente principal. `git rev-parse HEAD` não encontrou `.git`, portanto verificação independente do hash [nao verificado].

## 19/12 02:10 · sessao 705b3a1d6e66 · - · - · origem=Ronald (tmux)

Os sete itens examinados permanecem abertos por causas de ESTRUTURA. As medidas causais de colaboradores, minutos e competências exportadas permanecem [nao verificado].

- 1917: sete definições sem chamador de produção, confirmadas nos sítios do anexo.
- 1939: contador existente sem leitor, `app/api/hora_do_aparelho.py:156` e `bin/esmeril_batida_censo_de_hoje.txt:15`.
- 1954: ficha omite célula deliberadamente, `app/colaboradores/services/ficha.py:125-129`. O teto atual é 92, `app/core/tests/test_selo_performance.py:146-153`.
- 1957: dois propositores continuam independentes, `app/escala/services/regua_na_lista.py:38` e `app/ponto/services/esmeril_espelho.py:243`.
- 1962: gerador continua apontando ao container fixo, `bin/gerar_diagrama.py:15-16`.
- 1975: primeira proposta, flag antiga e demais resíduos permanecem. A porta C10 atualmente independe da flag e oferece Plano de Folgas, `app/escala/services/cadastro_realidade.py:1098-1105`.
- 2055: a guarda verifica o formato do motivo, `bin/suite.sh:255,331-345`. T2 tem registro próprio, `app/docs/BACKLOG.md:2060`.

Sondas causais e referências adicionais foram transmitidas ao agente principal.

## 19/12 02:10 · sessao 6dd256b55352 · - · - · origem=Ronald (tmux)

| BACKLOG | Causa | Destino sugerido | Prova e obra dona |
|---|---|---|---|
| 2074 | ESTRUTURA | AVISO | Segundo número ainda publicado. Fonte única, R1-REMEDE. `bin/gerar_estado.py:146,166-175` |
| 2075 | ESTRUTURA | AVISO | Rótulo dos excluídos corrigido. Data máxima da glob, rótulo PRODUCAO e selo de caminhos permanecem. R1-REMEDE. `app/core/espelho_verdade.py:189`, `bin/gerar_estado.py:48-57`, `app/core/placar_estrutural.py:120-133`, `app/core/tests/test_r1_termometro_uma_medicao.py:48-71` |
| 2087 | ESTRUTURA | AVISO | Cobertura declarada parcial. BATERIA-DINHEIRO, testes por cenários. `app/core/placar_estrutural.py:74-114` |
| 2100 | ESTRUTURA | AVISO | Regra correta, combinação ainda ausente do teste. O169, teste de regressão. `app/ponto/services/cluster_espurio.py:27-32`, `app/chamados/juizes.py:507-522`, `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:86-111` |
| 2102 | ESTRUTURA | MEDIR | Mesmo limiar com representações temporais diferentes. O169, fonte única da razão da sobra. `app/escala/orfa_classe.py:16-24,78-89`, `app/ponto/services/cluster_espurio.py:33-39` |
| 2110 | ESTRUTURA | MEDIR | Reversão por pauta individual e autor fora do atomic. H12H06-B-PAUTA-08, atomicidade do agregado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197-198,225-228,283-293`, `app/pautas/services.py:304-319` |
| 2126 | ESTRUTURA | MEDIR | Recusa sob trava pode interromper lote antes da pauta. PORTA-CONFERE-TRAVA, revalidação transacional. `app/chamados/models.py:2274-2293`, `app/chamados/services/competencia_trancada.py:221-237` |
| 2128 | ESTRUTURA | MEDIR | Contador em objetos de memória e possibilidade de mascarar exceção. A-TELA-DO-DIA-LE-UM-JUIZ, concorrência e publicação pós-ato. `app/ponto/services/cartorio.py:1199-1224,2458-2503` |

2074 e 2075 compartilham a causa de publicação e procedência da medida, cuja dona é R1-REMEDE (`app/docs/BACKLOG.md:2073-2075`). As sondas causais e ressalvas foram encaminhadas para consolidação. Colaboradores e minutos efetivamente afetados, exportações erradas e adoção externa de padrões de mercado permanecem [nao verificado].

## 19/12 02:08 · sessao d57e7bb20d31 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code validar RED-CERTO, DIFF na sombra e opus final | onde: app/ponto/motor_calculo_v2.py:1803

## Entrega

- Os dois ramos da L-084 compartilham o publicador, com o dia do juiz e a causa `l084_do_dia`. `app/ponto/motor_calculo_v2.py:1803`, `:1843`, `:1871`.
- A publicação aguarda a pontualidade, inclusive a Zona 5 do turno partido. A posição original é preservada e cada dia recebe, no máximo, uma linha da janela. `app/ponto/motor_calculo_v2.py:1887`, `:3210`, `:3652`.
- Sem dia do juiz, o cálculo avulso conserva a recusa da janela e seu contador, sem publicar uma data civil em CADASTRO x REALIDADE. `app/ponto/motor_calculo_v2.py:1873`.
- A asserção do col1023 exige exatamente `[(dia, -280.0, 280.0)]`. `conferir_main` permanece intacto. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:231`, `:260`.

A sintaxe dos três arquivos, o `git diff --check` e a aplicabilidade dos cinco mutantes foram conferidos. A certificação da suíte, dos REDs e do DIFF na sombra permanece pendente do Code [nao verificado]. [nao verificado]

**LEI-AKITA: origem=app/ponto/motor_calculo_v2.py::_janela_do_dia (primeiro ramo L-084), testemunha=_cadastro_nao_descreve ja julgado, RED=test_col1023_duas_datas, quem-mais-le=cxr_na_lista, espelho, janela_he, e6_oraculo, juizes novos=0, padrao=juiz unico**

## REDs esperados na base

| Teste | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_col1023_duas_datas` | Lista vazia nas duas datas. `test_intervalo_nucleo_motor_f2.py:260` |
| `test_precedencia_da_pontualidade_e_janela_desligada` | Falta a publicação da janela quando a pontualidade suprime o marco de saída. `test_l084_acusa_com_dia.py:65` |
| `test_dois_pares_recusados_publicam_uma_vez_no_dia` | Os dois pares recusados pelo primeiro ramo deixam a lista vazia. `test_l084_acusa_com_dia.py:85` |
| `test_dia_do_juiz_na_madrugada_e_chamador_sem_mapa` | Falta a linha correspondente à jornada da véspera. `test_l084_acusa_com_dia.py:112` |
| `test_uma_ponta_so_longe_e_relato_sem_pendencia_de_he` | Falta a linha nova que será entregue ao leitor `pontas_do_relato`. `test_l084_acusa_com_dia.py:137` |

Os controles de pontualidade, janela desligada, ponta única e cálculo avulso estão incluídos nesses testes. Resultados de execução [nao verificado]. [nao verificado]

## Mutantes RED-CERTO

Cada bloco aplica independentemente sobre a entrega.

**M1 — Sem publicação do primeiro ramo.** Deve morrer `test_col1023_duas_datas` (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1800,8 +1800,6 @@
                         self._janela_fora_por_l084.append(dia)
                 except AttributeError:
                     self._janela_fora_por_l084 = [dia]
-                self._registrar_l084_da_janela(_dia_t, entrada, saida, _marco(entrada, hi, _dia_t),
-                                              m_saida, _dist_e, _dist_s)
                 return None
         # BO-B causa (b) -- A L-084 E DO DIA, NAO DO PAR (`!` Ronald 23/10 13:0x, LITERAL: "corte na janela
         # da escala em dia L-084"). O teste de cima julga as pontas DESTE par, e no dia de pares partidos o [nao verificado]
```

**M2 — Sem guarda da pontualidade.** Deve morrer `test_precedencia_da_pontualidade_e_janela_desligada` pela publicação excedente (`app/ponto/tests/test_l084_acusa_com_dia.py:65`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1892,8 +1892,6 @@
                              if 'causa' not in linha and 'delta_entrada_min' in linha}
         inseridos = 0
         for posicao, linha in self._l084_do_dia_pendentes:
-            if linha['dia'] in dias_pontualidade:
-                continue
             self._cadastro_x_realidade.insert(posicao + inseridos, linha)
             inseridos += 1
         self._l084_do_dia_pendentes.clear()
```

**M3 — Sem unicidade por dia.** Deve morrer `test_dois_pares_recusados_publicam_uma_vez_no_dia` pela duplicação (`app/ponto/tests/test_l084_acusa_com_dia.py:85`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1875,8 +1875,6 @@
         pendentes = getattr(self, '_l084_do_dia_pendentes', None)
         if pendentes is None:
             pendentes = self._l084_do_dia_pendentes = []
-        if any(linha['dia'] == dia for _, linha in pendentes):
-            return
         pendentes.append((len(getattr(self, '_cadastro_x_realidade', None) or ()), {
             'dia': dia, 'causa': 'l084_do_dia',
             'entrada_real': entrada.isoformat(), 'entrada_cadastrada': marco_entrada.isoformat(),
```

**M4 — Dia civil no lugar do dia do juiz.** Deve morrer `test_dia_do_juiz_na_madrugada_e_chamador_sem_mapa` pela atribuição a D+1 (`app/ponto/tests/test_l084_acusa_com_dia.py:112`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1878,7 +1878,7 @@
         if any(linha['dia'] == dia for _, linha in pendentes):
             return
         pendentes.append((len(getattr(self, '_cadastro_x_realidade', None) or ()), {
-            'dia': dia, 'causa': 'l084_do_dia',
+            'dia': entrada.date(), 'causa': 'l084_do_dia',
             'entrada_real': entrada.isoformat(), 'entrada_cadastrada': marco_entrada.isoformat(),
             'saida_real': saida.isoformat(), 'saida_cadastrada': marco_saida.isoformat(),
             'delta_entrada_min': round(de, 1), 'delta_saida_min': round(ds, 1),
```

**M5 — Causa contendo `janela de HE`.** Deve morrer `test_uma_ponta_so_longe_e_relato_sem_pendencia_de_he` pela asserção da causa (`app/ponto/tests/test_l084_acusa_com_dia.py:137`).

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1878,7 +1878,7 @@
         if any(linha['dia'] == dia for _, linha in pendentes):
             return
         pendentes.append((len(getattr(self, '_cadastro_x_realidade', None) or ()), {
-            'dia': dia, 'causa': 'l084_do_dia',
+            'dia': dia, 'causa': 'l084_do_dia janela de HE',
             'entrada_real': entrada.isoformat(), 'entrada_cadastrada': marco_entrada.isoformat(),
             'saida_real': saida.isoformat(), 'saida_cadastrada': marco_saida.isoformat(),
             'delta_entrada_min': round(de, 1), 'delta_saida_min': round(ds, 1),
```

## Vizinhanca e sonda

A asserção de `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:431` continua coerente com a regra. Nos casos da fixture, a saída fica a menos de 180 minutos do marco. A condição das duas pontas permanece intacta em `app/ponto/motor_calculo_v2.py:2293`. Execução [nao verificado].

Podem ganhar uma linha os colaboradores com janela vigente, dia identificado pelo juiz e recusa pela L-084 cujos dias ainda não tenham a publicação correspondente pela pontualidade ou pelo segundo ramo existente. `app/ponto/motor_calculo_v2.py:1764`, `:1794`, `:1887`.

A sonda na sombra deve conferir

- Col1023 em 06/11 e 12/11, incluindo igualdade financeira com a main. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260`.
- Contagem por colaborador e dia das linhas novas, dos dias já publicados pela pontualidade e das duplicações. `app/ponto/motor_calculo_v2.py:1871`, `:1887`.
- Alterações de dono, repetições e linhas fora da competência. `app/ponto/management/commands/e6_oraculo.py:110`, `app/ponto/services/cxr_na_lista.py:127`.
- Ausência de novas pendências de HE decorrentes da linha L-084. `app/ponto/janela_he.py:347`.
- Os 15 dias e 814 minutos mencionados no aval, com DIFF das competências 10, 11 e 12. `app/docs/PROMPTS.md:3996`.

Resultados da sombra [nao verificado].

## 19/12 02:07 · sessao adc045a243a5 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: reduzir escopo da n1l, curar a perda entre segmentos e medir a frota | onde: app/ponto/turnos.py:1984-2004

**DECIDIDO PELA LEI — REDUZIR ESCOPO | contestavel.** Reduzir a intervenção corretiva da n1l, preservando a classe autorizada pelo Ronald. A cura localizada é B2. B1 e B3 exigem a medida financeira antes do pouso. `CLAUDE.md:162-179`, `app/docs/CORTES.md:710`, `x_6_aval_1320.txt:2-4`.

A comparação com a main usa o lado anterior do patch x_4. A cópia não contém metadados Git para conferir a identidade integral das duas árvores. [nao verificado]

## 1. B1 — Herança financeira de seis horas

O laudo x_1 precisa de uma distinção.

| Caso | Main | Candidata |
|---|---|---|
| Entrada às 09:01, 241 min depois do fecho anterior | Período aberto, já atribuído financeiramente a D | Período fechado, com minutos atribuídos a D |
| Predecessor pendente, vão de 180 min | Predecessor aberto, `_prev_fim=None` | Predecessor materializado, habilitando a herança de D |

`app/ponto/adaptador_motor.py:71-81`, `app/ponto/motor_calculo_v2.py:2660-2707,3044-3049`, `app/ponto/turnos.py:1527-1547`.

No primeiro caso, a atribuição financeira é herdada da main. O fechamento introduz a consequência monetária. No segundo, a obra pode efetivamente mudar o dia financeiro.

A janela continua consultando o dia do turno pela entrada crua. Portanto, pode ler uma autorização de D+1 enquanto o cálculo atribui o período a D. `app/ponto/motor_calculo_v2.py:1039-1054,1825-1837,2690-2691`.

**Existe caminho de produção.** O motor recebe os períodos do pareador e aplica essa herança. A ocorrência das duas novas geometrias na frota da n1k está [nao verificado]. `app/ponto/motor_calculo_v2.py:551-579,2665-2707`.

### O que x_8 efetivamente mede

| Pares | Vão anterior informado |
|---|---:|
| 14 de 129 e 155 | 653–662 min |
| 1 de 174 e 3 de 450/451 | Sem fecho anterior demonstrado no raspado |
| 1 de 879 | 180 min |

`x_8_medida_19_pares.txt:5-107`.

Dos 18 pares que D1 permite fechar, **zero apresenta vão anterior demonstrado de até 360 minutos**. O único caso demonstrado nessa faixa é 879, que D1 conserva separado. `x_8_medida_19_pares.txt:102-107`, `app/ponto/turnos.py:1458-1466`.

**O aval x_5 alcança o mecanismo de B1.** Ronald mandou expressamente a herança de seis horas com autorização no dia seguinte para a bateria da v3. Também determinou preservar o resultado de 879 e pousar a fatia sem tocar o motor. `x_5_aval_2320.txt:1`.

A extensão dessa dispensa a uma regressão financeira adicional depende da sonda. O aval tem escopo literal e a dúvida bloqueia. `CLAUDE.md:31-32,162-167`.

## 2. B2 — Par desaparece entre vínculos

**Procede. É regressão da obra.**

`turnos_do_colab` julga o histórico e delega o pareamento por segmento a `_turnos_do_colab_puro`. `app/ponto/turnos.py:1907-1922,3263-3275`.

Contraexemplo de x_1:

- Vínculo A termina em D, vínculo B começa em D+1.
- Marcos 21:30–05:42.
- E em D às 23:00, S em D+2 às 00:30.
- Vão de 1.530 min, teto de 732 min.

`app/ponto/turnos.py:85-89,1244-1253,1441-1466`.

| Segmento | Main representada por x_4 | Candidata |
|---|---|---|
| A | Entrada aberta em D | Entrada aberta em D |
| B | Saída órfã pertencente a D+1, aproveitada na lista final | Par fechado em D, descartado pelo filtro de pertença do segmento B |

`app/ponto/turnos.py:300-316,1984-2004,1543-1547`.

A saída deixa de aparecer nos turnos e o leitor C9 perde o par. `app/ponto/turnos.py:195-221`.

### Cura mínima na origem

Em `app/ponto/turnos.py::_turnos_do_colab_puro`, ampliar a borda superior da carga do segmento para alcançar as 26 horas existentes, contadas da meia-noite seguinte a `seg_fim`. Para o segmento A do exemplo, o limite passa de D+2 00:00 para D+2 02:00.

Usar `ENVELOPE_FECHO_SEGUNDOS`, preservando o filtro por `data_turno`. A carga histórica já contém as batidas. `app/ponto/turnos.py:390,1984-2004,3201-3208,3263-3268`.

**RED pela porta ORM**, em `app/ponto/tests/test_o142_turno_invariante_na_janela.py`:

- Caso acima com dois vínculos reais e DNA, sem ata interveniente.
- Um único turno fechado em D, ambas as PKs presentes uma vez, C9 de 1.530/732 min.
- Mesmo resultado na consulta estreita e na ampla.
- Controles de 1.560 min e 1.561 min, preservando a separação acima das 26 horas.

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:182-199`, `app/ponto/turnos.py:1445-1452,1984-2004`.

O teste F existente exercita cópias de um turno fechado e deixa descoberta a carga de dois segmentos. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:104-113`.

Aplica-se literalmente o PRINCÍPIO: **“Bloqueia o achado que [...] corrompe ou mistura dado em silencio”** e **“Bloqueiam a regressao criada pela volta”**. A quantidade na frota mede impacto. A reprodução pela porta real certifica a cura. `CLAUDE.md:162-167`.

## 3. B3 — HE nova sem decisão

**X_9 responde parcialmente à ausência de produtor.**

- Quarto N9, L-084, incluindo as pontas do dia inteiro em 18 pares: zero ocorrência demonstrada no censo da n1i. `x_9_prova_sem_produtor.md:4-8`.
- Os três N9 de configuração da janela continuam sem prova de ausência no material fornecido. A janela pode estar desligada, sem vigência ou com a saída desligada. `app/colaboradores/models.py:58-75,101-120`, `app/ponto/motor_calculo_v2.py:1562-1567,1928-1948`.
- O censo declara 92.365 dias-colaborador lidos pelo pareador e 10.019 dias sem fatia julgada pelo motor. A recontagem da n1k está [nao verificado]. `x_9_prova_sem_produtor.md:2-3`.

O que falta medir são a vigência efetiva, as duas pontas da janela, piso, extra declarada, previsto líquido, decisão vigente **do dia financeiro** e HE efetivamente calculada, em ambas as árvores. `app/ponto/motor_calculo_v2.py:1544-1592,1746-1790,1825-1837,3146-3165`.

O PRONTO de frota é:

\[
\sum_{\text{colaborador,dia}}
\max(0,\ residual_{\text{candidata}}-residual_{\text{main}})=0
\]

Onde o residual é HE50 + HE100 − HE100 de feriado devido pelo ciclo, nos dias sem autorização vigente. A dobra integra HE100 e sai uma única vez. `app/ponto/motor_calculo_v2.py:345-357`, `app/docs/LEIS.md:117`, `x_6_aval_1320.txt:3`.

**O DIFF mensal sozinho é insuficiente.** O instrumento atual parte de colaboradores com `FechamentoMensal` gravado e agrega diferenças por colaborador e rubrica. Ele permite compensações entre dias e carece da chave da decisão. `app/ponto/services/diff_frota.py:61-88,101-119`.

## 4. Sonda única para a sombra

As três contagens exigem a **main efetivamente implantada**, indicada como `c4a379f9b` no anexo, e a candidata n1k. Depois da cura, repetir contra a n1l. Identidade das árvores [nao verificado]. `x_9_prova_sem_produtor.md:9`.

A sonda abaixo reutiliza o cálculo do escritor em modo de leitura e as três colunas GRAVADO/HOJE/NOVO do DIFF existente. Observa os resultados reais de `apurar_por_fatia`, inclusive sua cobertura, sem substituir a função ou inventar julgamento. `app/ponto/services/diff_frota.py:7-22`, `app/ponto/services/fechamento.py:438-444,648-676,991-998`.

Para B2, conta tanto as assinaturas desaparecidas quanto aquelas que perderam efetivamente uma PK no resultado histórico. Isso distingue a materialização autorizada da perda de dado. `app/ponto/turnos.py:1543-1547,3316-3320`.

**Execução futura**, com a mesma fotografia estável da sombra, credenciais do leitor já provisionadas e as duas árvores disponíveis. A sonda não foi executada. [nao verificado]

```python
# sonda.py
# python -B sonda.py /main/app /n1k/app 2026-12-19T02:00:00-03:00

import json
import logging
import os
import subprocess
import sys
from collections import defaultdict
from datetime import date, datetime, timedelta
from pathlib import Path
from unittest.mock import patch

ALVO = ("2026-10", "2026-11", "2026-12")
JANELAS = ("2026-09", *ALVO, "2027-01")
UM = timedelta(days=1)


def dias(ini, fim):
    while ini <= fim:
        yield ini
        ini += UM


def coletar(arvore, instante):
    # Processo separado por árvore. Sem arquivos de log ou bytecode.
    sys.dont_write_bytecode = True
    os.chdir(arvore)
    sys.path.insert(0, os.getcwd())
    os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"

    import django
    from django.conf import settings

    settings.LOGGING_CONFIG = None
    logging.disable(logging.CRITICAL)
    django.setup()

    from django.db import connection, transaction
    from django_tenants.utils import schema_context

    from colaboradores.models import Colaborador, Empresa
    from escala.alimentacao import (
        celulas_do_periodo, escalas_do_periodo, vinculo_do_dia,
    )
    from ponto.calculador.nucleo import periodos_do_resultado
    from ponto.janelas import janela_fechamento
    from ponto.models import FechamentoMensal
    from ponto.motor_calculo_v2 import localizar
    from ponto.services import fechamento
    from ponto.services.diff_frota import num
    from ponto.services.gestao_he import estado_por_dia, estado_do_dia
    from ponto.turnos import (
        batidas_apuraveis, turnos_do_colab, pares_separados_pelo_teto,
    )

    agora = datetime.fromisoformat(instante)
    assert agora.tzinfo is not None
    dados = {}

    campos_he = (
        "horas_extras_50",
        "horas_extras_100",
        "horas_extras_100_feriado",
    )

    def rubricas(linha):
        if linha is None:
            return None
        return [60 * num(linha[c]) for c in campos_he]

    def pk(b):
        return b.pk if b is not None else 0

    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cur.execute(
                "SELECT current_database(), current_schema(), current_user"
            )
            assert cur.fetchone() == ("sombra", "juliani", "leitor")

        for emp in Empresa.objects.all().order_by("pk"):
            ids = list(
                Colaborador._base_manager.filter(empresa_id=emp.pk)
                .order_by("pk").values_list("pk", flat=True)
            )
            marcas = {}

            for cid in ids:
                ts = turnos_do_colab(cid, None, None)
                avisos = [
                    [str(p["data_turno"]), p["entrada"].pk,
                     p["saida"].pk, p["vao_min"]]
                    for p in pares_separados_pelo_teto(ts)
                    if p.get("situacao") == "fechado_com_aviso"
                ]

                dados[str(cid)] = {
                    "empresa": emp.pk,
                    "turnos": [
                        [str(t.data_turno), pk(t.entrada), pk(t.saida),
                         [b.pk for b in t.batidas], int(t.aberto)]
                        for t in ts
                    ],
                    "avisos": avisos,
                    "comp": {},
                }

                # Identidade real. Timestamp usado só internamente.
                por_instante = defaultdict(set)
                for b in batidas_apuraveis(cid).only("pk", "timestamp"):
                    por_instante[localizar(b.timestamp)].add(b.pk)
                marcas[cid] = por_instante

            for comp in JANELAS:
                ano, mes = map(int, comp.split("-"))
                ini, fim = janela_fechamento(mes, ano, emp)
                universo = set(
                    fechamento.universo_da_competencia(mes, ano, emp.pk)
                    .values_list("pk", flat=True)
                )
                vivos = estado_por_dia(universo, ini, fim)
                apuracoes = {}
                apurar_real = fechamento.apurar_por_fatia

                def observar(colab, *args, **kwargs):
                    ap = apurar_real(colab, *args, **kwargs)
                    apuracoes[colab.pk] = ap
                    return ap

                with patch.object(fechamento, "apurar_por_fatia", new=observar):
                    calculado = fechamento.recalcular_fechamento_mes(
                        mes, ano, empresa_id=emp.pk,
                        colaborador_ids=sorted(universo),
                        somente_leitura=True, lavrar_dias_pagos=False,
                        calcular_devido=True, propagar_falha=True,
                        agora=agora,
                    ) if universo else {}

                gravado = {
                    x["colaborador_id"]: rubricas(x)
                    for x in FechamentoMensal.objects.filter(
                        mes=mes, ano=ano, colaborador__empresa_id=emp.pk
                    ).values("colaborador_id", *campos_he)
                }

                for cid in ids:
                    lo, hi = ini - 2 * UM, fim + 2 * UM
                    celulas = celulas_do_periodo([cid], lo, hi)
                    escalas = escalas_do_periodo(
                        cid, lo, hi,
                        mais={c.escala_geradora_id for c in celulas.values()
                              if c.escala_geradora_id},
                    )
                    donos = {
                        d: vinculo_do_dia(cid, d, escalas, celulas=celulas)
                        for d in dias(lo, hi)
                    }
                    vinculos = sorted({v.pk for v in donos.values() if v})
                    vinculos_estritos = sorted({
                        v.pk for d, v in donos.items() if ini <= d <= fim and v
                    })

                    ap = apuracoes.get(cid)
                    linha = calculado.get(cid)
                    snap = {
                        "ini": str(ini), "fim": str(fim),
                        "vinculos": vinculos,
                        "vinculos_estritos": vinculos_estritos,
                        "universo": int(cid in universo),
                        "lido": int(ap is not None and linha is not None),
                        "sem_fatia": [],
                        "periodos": [],
                        "he": {},
                        "gravado": gravado.get(cid),
                        "calculado": rubricas(linha),
                    }
                    dados[str(cid)]["comp"][comp] = snap

                    if ap is None or linha is None:
                        continue

                    snap["sem_fatia"] = [
                        str(d) for d in dias(ini, fim)
                        if d not in ap.dias_cobertos
                    ]
                    r = ap.resultado

                    def identidade(ts):
                        if ts is None:
                            return 0
                        encontrados = marcas[cid].get(localizar(ts), set())
                        return next(iter(encontrados)) if len(encontrados) == 1 else -1

                    for p in periodos_do_resultado(r):
                        d = r.dia_da_jornada[id(p)]
                        snap["periodos"].append([
                            identidade(p.entrada), identidade(p.saida),
                            str(d), p.minutos_trabalhados,
                        ])

                    # Só períodos que alimentam HE50/HE100 da folha.
                    for p in periodos_do_resultado(r, ft=False):
                        d = r.dia_da_jornada[id(p)]
                        assert ini <= d <= fim
                        estado = estado_do_dia(vivos, cid, d)
                        if estado == "autorizado":
                            continue
                        residual = (
                            p.minutos_extra_50 + p.minutos_extra_100
                            - p.minutos_extra_100_feriado
                        )
                        linha_dia = snap["he"].setdefault(str(d), [0.0, 0.0])
                        indice = 0 if estado == "sem_decisao" else 1
                        linha_dia[indice] += residual

    return dados


def assinatura(t):
    d, e, s, internas, aberto = t
    return d, e, s, tuple(internas), aberto


def mapa_periodos(colab):
    out = defaultdict(list)
    for comp in colab["comp"].values():
        for p in comp["periodos"]:
            out[p[0]].append(p)
    return out


def comparar(main, nova):
    assert main.keys() == nova.keys()
    saida = {comp: defaultdict(list) for comp in ALVO}

    for chave, n in nova.items():
        cid = int(chave)
        m = main[chave]
        emp = n["empresa"]
        assert emp == m["empresa"]

        mp, np = mapa_periodos(m), mapa_periodos(n)
        formas_n = {assinatura(t) for t in n["turnos"]}
        pks_n = {b for t in n["turnos"] for b in t[3]}
        entradas_aviso = {a[1] for a in n["avisos"]}

        for comp in ALVO:
            a, b = m["comp"][comp], n["comp"][comp]
            assert (a["ini"], a["fim"], a["universo"]) == (
                b["ini"], b["fim"], b["universo"]
            )

            out = saida[comp]
            ini, fim = b["ini"], b["fim"]

            # A: comparação do dia financeiro pela mesma entrada,
            # inclusive quando o período da main ficou aberto.
            for d, e, s, vao in n["avisos"]:
                if not ini <= d <= fim:
                    continue

                anterior = mp.get(e, [])
                atual = [p for p in np.get(e, []) if p[1] == s]

                if len(anterior) != 1 or len(atual) != 1:
                    out["a_lacuna"].append([emp, cid, d, e, s, vao])
                    continue

                velho, novo = anterior[0], atual[0]
                linha = [emp, cid, e, s, d, velho[2], novo[2],
                         velho[3], novo[3]]

                if velho[2] != novo[2]:
                    out["a"].append(linha)
                if novo[2] != d:
                    out["a_dia_financeiro_diverge_c9"].append(linha)

            # Efeito indireto nos demais períodos, inclusive os diurnos.
            for e in mp.keys() & np.keys():
                if e <= 0 or e in entradas_aviso:
                    continue
                if len(mp[e]) != 1 or len(np[e]) != 1:
                    continue
                velho, novo = mp[e][0], np[e][0]
                if ini <= velho[2] <= fim and velho[2] != novo[2]:
                    out["a_outros"].append([
                        emp, cid, e, velho[2], novo[2], velho[3], novo[3],
                    ])

            # B: assinaturas ausentes e perda efetiva na lista inteira.
            # O pad inclui a troca de vínculo na borda da competência.
            if len(a["vinculos"]) > 1:
                for t in m["turnos"]:
                    d, e, s, internas, aberto = t
                    if not ini <= d <= fim or assinatura(t) in formas_n:
                        continue
                    perdidas = sorted(set(internas) - pks_n)
                    linha = [emp, cid, d, e, s, perdidas,
                             int(len(a["vinculos_estritos"]) > 1)]
                    out["b_assinaturas"].append(linha)
                    if perdidas:
                        out["b_perda"].append(linha)

            if not a["universo"]:
                continue
            if not a["lido"] or not b["lido"]:
                out["financeiro_lacuna"].append([emp, cid, ini, fim])
                continue

            for lado, foto in enumerate((a, b)):
                for d in foto["sem_fatia"]:
                    out["sem_fatia"].append([lado, emp, cid, d])

            # C: delta positivo diário, sem compensação entre dias.
            for d in dias(date.fromisoformat(ini), date.fromisoformat(fim)):
                d = str(d)
                antes = a["he"].get(d, [0.0, 0.0])
                depois = b["he"].get(d, [0.0, 0.0])
                delta = [max(0, n - v) for v, n in zip(antes, depois)]
                if any(delta):
                    out["c"].append([emp, cid, d, antes, depois, delta])

            # Três colunas do DIFF existente, em minutos.
            if a["calculado"] != b["calculado"]:
                out["diff_he"].append([
                    emp, cid, ini, fim,
                    a["gravado"], a["calculado"], b["calculad

[truncado em 20000 de 28216 caracteres]

## 19/12 02:06 · sessao 3bf3e461aa0b · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 26 | proximo: medir por causa | onde: app/docs/CORTES.md:724

**Critério aplicado.** ESTRUTURA, CADASTRO e BATIDA pela L-099 (`app/docs/LEIS.md:124`). Nenhum laudo do lote comprova a medida causal integral em duas competências. Os AVISOS decorrem da primeira pergunta da ENTRADA-DE-OBRA, quando o comportamento correto ou a escolha declarada têm prova no código (`CLAUDE.md:233-238`). Os números de produção permanecem [nao verificado]. A quarta pergunta está incorporada à coluna *cabe na origem* (`app/docs/PROMPTS.md:3906`).

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---:|---|---|---|---|---|---|---|---|---|
| 2293 | ESMERIL-SEM-POLITICA | **ESTRUTURA.** Parcialmente. Prazo vencido retorna à fila, mas a partição mantém HISTORICO. Parâmetros de data continuam sem consumo. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, alimentar o mesmo relógio e eliminar parâmetros órfãos. Clock Injection e fonte única. | MEDIR | ESMERIL-V2 | `app/chamados/services/verbos.py:30-62`, `painel.py:158-190,324-331`, `juizes_do_dia.py:75-100`; `app/docs/BACKLOG.md:1932,2293` |
| 1371 | O261-E-F2-FILA-V2 | **ESTRUTURA.** Selos do caso, alcance e recuperação em memória presentes. Resta rótulo incorreto na fixture. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, corrigir rótulo no teste existente. Fitness function. | AVISO | O261-E-CELULA-20-UM-DONO | `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:12,197-198,266-284`; `test_o261e_f2_fila.py:184-238`; `app/chamados/models.py:3861-3864,3932-3945`; `app/docs/BACKLOG.md:1032,1371` |
| 2758 | E4A2-SELO-6G-SUBSTRING | **ESTRUTURA.** Contador real deduplica e imprime inteiro. O teste ainda aceita substring. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, igualdade do contador no selo existente. Fitness function. | AVISO | FIO-E0-V4-E4A-2 | `app/chamados/tests/test_selo_emissor_fio_mudo.py:272`; `app/chamados/management/commands/disparar_perguntas_competencia.py:77-126,192-201`; `app/docs/BACKLOG.md:2593,2758` |
| 2201 | MAPA-TRAVAS | **ESTRUTURA.** Ordem inversa Colaborador × CelulaDia permanece. | [nao verificado] | [nao verificado] | [nao verificado] | Na ordem de aquisição das travas das portas existentes. Padrão de ordenação consistente. | MEDIR | MAPA-TRAVAS | `app/colaboradores/services/vinculo.py:1053-1073`; `app/ponto/services/cadastro_futuro.py:52-66`; `app/ponto/portas/celula.py:267-279,726-737` |
| 2701 | FDS-FILA-OPUS-FINAL | **ESTRUTURA.** Permissão corrigida, endereços modernos separados e compatibilidade histórica intencional. Persiste a leitura repetida do mesmo campo de protestos. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, reaproveitar a leitura na carga existente. Projeção reconstruível. | AVISO | FDS-FERIAS-COM-BATIDA-PORTA | `app/colaboradores/views.py:994-1002`; `app/folha/portas_retencao.py:14-21,123-126,328-355,397-403`; `app/folha/tests/test_os6_fio_unico_sem_banco.py:587-597`, `test_retrato_porta_pelo_motivo.py:491-524`; `app/docs/BACKLOG.md:2361` |
| 2964 | CRON-FILA-DO-LAUDO-C26 | **ESTRUTURA.** Falha de carimbo pode retornar zero, janela fixa e divergências na interpretação da agenda permanecem. | [nao verificado] | [nao verificado] | [nao verificado] | Na captura do retorno e no leitor da agenda existentes. Shadow mode. | MEDIR | CRON-NAO-CABE-SOMBRA-87-MIN | `bin/sombra.sh:526-542`; `bin/trava.sh:25-37`; `app/config/crons.py:241,385-387,801-803`; `app/core/management/commands/pipeline_placar.py:19-37`; `app/docs/BACKLOG.md:879,2964` |
| 2292 | ESMERIL-V2-PLACAR-DADO-GERADO | **ESTRUTURA.** Papel de testemunha declarado, valores históricos continuam literais no código. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, projeção reconstruível para os dados do placar. | AVISO | ESMERIL-V2 | `app/core/espelho_verdade.py:24-33,61,94,181,200-219`; `app/docs/BACKLOG.md:2292` |
| 2703 | WRAPPER-FILA-POS-POUSO | **ESTRUTURA.** Extensões e agente misto são escolhas declaradas. Guarda sensível à caixa e ausência de hooks persistem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na guarda existente. Peça de mercado específica [nao verificado]. | MEDIR | ESMERIL-DA-FABRICA, runner | `bin/codex_pergunta.sh:329,345-356,414-416`; `CLAUDE.md:245-248`; `app/docs/BACKLOG.md:2703,2965` |
| 2754 | PLACAR-A5-RC2-SEM-ALARME | **ESTRUTURA.** ALARME individual pode coexistir com A5 OK. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, agregar a severidade no placar existente. | MEDIR | CRON-NAO-CABE-SOMBRA-87-MIN | `app/core/management/commands/pipeline_placar.py:63-84,132-150,171-176` |
| 2747 | O169-RC2-ENGOLIDO | **ESTRUTURA.** Separação entre cron morto e alarme de negócio é intencional. Falta agregação do segundo. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, mesma origem de 2754. | MEDIR | CRON-NAO-CABE-SOMBRA-87-MIN | `app/core/services/crons_quebrados.py:1-7,16,24-48`; `app/core/management/commands/pipeline_placar.py:132-150` |
| 2774 | SOMBRA-HOJE-NA-BORDA | **ESTRUTURA.** Hoje capturado antes da trava e leitor com fallback temporal. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, data capturada após trava e propagada. Clock Injection. | MEDIR | RELOGIO-FORA-DA-BORDA | `bin/sombra.sh:83,425-431,573-586`; `app/core/sombra_cobertura.py:32-49`; `app/docs/BACKLOG.md:2636,2774` |
| 2210 | QUARENTENA-VENCIDA | **ESTRUTURA.** Prazo declarado e três entradas permanecem na lista. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, cumprir a quarentena com prazo e usar vigia existente. | AVISO | QUARENTENA-VENCIDA | `app/core/testes_em_quarentena.txt:1-8`; `app/core/esteira_vigia.py:1127,1298` |
| 2679 | AMBIENTE-ROTULOS | **ESTRUTURA.** Dois leitores de argumentos permanecem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, argparse do Django e comparação dos rótulos no certificador. Fonte única. | MEDIR | AMBIENTE-ROTULOS | `app/core/tests/test_ambiente_do_run.py:30-40,56`; `bin/pista_certifica.sh:80-106` |
| 2283 | SELO-SEM-RELOGIO-JULGA-ARQUIVO | **ESTRUTURA.** Qualquer `freeze_time` encontrado libera o arquivo inteiro. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, verificar o escopo real do congelamento no selo existente. AST e Clock Injection. | MEDIR | ESMERIL-V2 | `app/core/tests/test_selo_teste_sem_relogio.py:28-35,58` |
| 1835 | EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO | **ESTRUTURA.** A recusa direta está implementada. A exceção restrita pedida continua ausente. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso operacional no contrato de deploy. Peça específica de mercado [nao verificado]. | AVISO | EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO | `bin/tests/test_import_tardio_contra_o_ar.sh:23-30`; `bin/import_tardio_contra_o_ar.py:150`; `app/docs/BACKLOG.md:1835` |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | **ESTRUTURA.** Obrigação da medida já declarada. Série integral [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, preencher a medida no pouso. Postmortem existente. | AVISO | POSTMORTEM-POR-OBRA-SUMIU | `.claude/skills/cura-e-selos/SKILL.md:58-64`; `app/docs/RELATO.md:9331` |
| 2676 | PARCIAL-BORDA-FILA-OPUS | **ESTRUTURA.** Execução utiliza o juiz da cobertura parcial. Comentários e mapa conservam referência imprecisa. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, correção documental no próximo toque. Fonte única. | AVISO | PARCIAL-BORDA-SEMIABERTA | `app/escala/utils.py:1294,1305-1313,1355-1365`; `app/chamados/juizes.py:494-504`; `app/docs/JUIZES.md:75-77`; `app/docs/BACKLOG.md:2148` |
| 2811 | F-346-FILA-OPUS | **ESTRUTURA.** Concorrência e tratamento do ValidationError corrigidos. Confirmação herdada, trilha e relógio permanecem. Acervo órfão é subcausa CADASTRO. | [nao verificado] | [nao verificado] | [nao verificado] | Cadastro órfão à lista do admin pelo dry-run existente. Demais resíduos na remarcação. Clock Injection. | MEDIR | F-346 | `app/ferias/services.py:261,381,636-658,703,711-748`; `app/ferias/views.py:741-757`; `app/ponto/services/ausencia.py:1730-1771,1825-1855`; `app/docs/BACKLOG.md:2104` |
| 1732 | O137-8932-ENTERRAR | **ESTRUTURA.** Cadeia órfã continua definida, com referências externas nos testes. L-111 determina sua retirada. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, esmeril da família existente. Fonte única. | AVISO | O137 / ESMERIL | `app/folha/export.py:165,193-205`; `app/ponto/catalogo/ausencias.py:290`; `app/docs/LEIS.md:139`; `app/docs/BACKLOG.md:1732` |
| 2634 | R3-RETRATOS-DESATUALIZADOS-ORFAO | **ESTRUTURA.** Contador órfão permanece, sustentado por testes. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, mesma aplicação da L-111. | AVISO | R3 / ESMERIL | `app/folha/retrato_folha.py:1450-1495,1512-1519`; `app/folha/tests/test_frescor_do_retrato.py:122`; `app/chamados/tests/test_e3_r3_c15_sem_banco.py:112,205`; `app/docs/LEIS.md:139` |
| 2636 | RELOGIO-FORA-DA-BORDA | **ESTRUTURA.** Regra declarada, porém os fallbacks de relógio internos permanecem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, propagar o instante da borda. Clock Injection. | MEDIR | RELOGIO-FORA-DA-BORDA / POS-20 | `app/folha/retrato_folha.py:1330`; `app/folha/export.py:1432-1439`; `app/docs/LEIS.md:152`; `app/docs/BACKLOG.md:2636` |
| 1695 | RETRATO-PDF-HORA-DA-GERACAO | **ESTRUTURA.** Retrato fornece hora da lavra, PDF apresenta hora da emissão. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, aviso usando o carimbo existente da lavra. Fonte única. | MEDIR | UI-FECHAMENTO | `app/folha/views_retrato.py:205-212,397-400,429-439,477`; `app/relatorios/pdf_base.py:145,151`; `app/docs/BACKLOG.md:1695` |
| 1834 | PAUTA-DIA-EM-ABERTO-USA-O-PACKER | **ESTRUTURA.** Empacotador paralelo permanece, apesar do canônico disponível. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, migrar o chamador para `partir_em_pautas`. Peça já existente. | MEDIR | PAUTA-DIA-EM-ABERTO-USA-O-PACKER | `app/pautas/management/commands/pauta_dia_em_aberto.py:46-61,98,106`; `app/pautas/services.py:126-169,208` |
| 2761 | PAUTA-SEM-TURNO-PREFIXO-RESERVADO | **ESTRUTURA.** Texto humano pode colidir com a identidade da pauta automática. A ausência genuína de turno é CADASTRO. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, reservar prefixo na porta humana existente. Validação no escritor. | MEDIR | Registro congelado. Dona ativa [nao verificado] | `app/pautas/views.py:72-82`; `app/pautas/services.py:176-208`; `app/chamados/services/fabrica_da_celula.py:307-355`; `app/docs/BACKLOG.md:2761-2762` |
| 1783 | O300 | **ESTRUTURA.** Feriado e marcos parcialmente alimentados. Régua da v3 ainda consulta sem receber a janela. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, passar dados já alimentados. Identity Map. | MEDIR | O280 | `app/ponto/motor_calculo_v2.py:1076-1087`; `app/escala/alimentacao.py:24-53`; `app/ponto/calculador/periodo.py:510-517,537`; `app/docs/BACKLOG.md:1762,1783` |
| 1788 | O305 | **ESTRUTURA.** Juiz existe, comentário aponta para offset obsoleto. Divergência exclusivamente documental. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, referência pelo nome da função no próximo toque. L-106. | AVISO | O280 / docs-no-marco | `app/ponto/calculador/periodo.py:663`; `app/ponto/motor_calculo_v2.py:1950-1968`; `app/docs/LEIS.md:134`; `app/docs/BACKLOG.md:1788` |

Os padrões de fonte única, projeção reconstruível, fitness functions, Clock Injection e Identity Map estão declarados na própria cópia (`app/docs/GLOSSARIO.md:11,14,20,25,31`).

**Medidas anteriores aproveitáveis**

- **1783:** laudo de 16/10 registra 48/144 queries de feriado, 24 de marcos e crescimento de 10 para 248 queries na v3, além da equivalência de resultado no ensaio. Mede desempenho, sem estratificação integral de colaboradores em competências consecutivas (`app/docs/BACKLOG.md:1783`).
- **1834:** medida de 17/12 da dívida correlata encontrou 1.581 pautas, nenhuma com 500 caracteres e nenhuma acima de 490. Falta o recorte causal do empacotador paralelo (`app/docs/BACKLOG.md:1833`).
- **2964:** orçamento até 08:38:33, placar às 08:40 e aproximadamente 1.700 linhas/dia registrados no laudo C26 (`app/docs/BACKLOG.md:2964`). Impacto na folha [nao verificado].

**Causas compartilhadas e donas**

- **2747 + 2754:** mesma omissão na agregação de alarmes de negócio. Dona CRON-NAO-CABE-SOMBRA-87-MIN, pelo residual PLACAR-A5-RC2-SEM-ALARME (`app/core/services/crons_quebrados.py:46`; `app/core/management/commands/pipeline_placar.py:132-176`).
- **2293 + 2774 + 2636 + resíduo temporal de 2811:** relógio resolvido em mais de um sítio. Dona transversal RELOGIO-FORA-DA-BORDA. Cada obra mantém seus demais resíduos (`app/docs/BACKLOG.md:2636`; `app/docs/LEIS.md:152`).
- **1732 + 2634 + parâmetros órfãos de 2293:** sobrevivência de funções ou parâmetros sem consumo de produção. Dona transversal ESMERIL-V2, pela L-111 (`app/docs/LEIS.md:139`; `app/docs/BACKLOG.md:1932,2293,2634`).

**Sondas necessárias, consolidadas por universo**

Regra comum às sondas de domínio, usar todas as empresas e `universo_da_competencia` (`app/ponto/services/fechamento.py:505`), competências 12/2026 e 11/2026, incluindo cada exportada potencialmente alcançada e sua anterior. Contar colaboradores distintos, dias e minutos por rubrica. Validar filtro causal contra o resultado do juiz no universo inteiro, exigindo FP=FN=0 e repetição sem ajuste. Conferir TXT vigente por `competencia_entregue` e `txt_vigente_x_gravado` (`app/folha/export.py:668,743`), com comparação causal dos valores devidos pela autoridade real (`app/docs/CORTES.md:724`).

1. **Chamados, retenções, retrato e pautas — 2293, 1695, 1834, 2761.** Leitura em produção de `particionar_verbos` (`app/chamados/services/verbos.py:30`), `porta_alcancavel_do_dia` (`app/chamados/juizes.py:1951`), `classificar_export` (`app/folha/export.py:879`), `frescor_dos_retratos` (`app/folha/retrato_folha.py:1450`), `passivo_da_competencia` (`app/ponto/services/dias_em_aberto.py:77`) e `pauta_cadastro_existente` (`app/chamados/services/fabrica_da_celula.py:333`), filtrando respectivamente prazo vencido, lavra anterior à alteração, perda no empacotamento e colisão de prefixo. Contar diferenças reais de veredito e seus minutos.

2. **Motor e operações concorrentes — 2201, 2811, 2636, 1783.** Na sombra, executar as portas reais de vínculo/célula, remarcação e apuração, filtrando ordem inversa das travas, confirmação herdada, virada do relógio e insumo de régua ausente. Comparar resultados de `recalcular_fechamento_mes` e `apurar_por_fatia` (`app/ponto/services/fechamento.py:648,167`), contando rollback, colaboradores, queries e deltas de rubricas. Ocorrências históricas sem evidência contemporânea [nao verificado].

3. **Cadastro de férias — subcausa de 2811.** Em produção, somente leitura com `vincular_ausencias_ferias(aplicar=False)` (`app/ponto/services/ausencia.py:1825-1855`), filtrando férias sem vínculo e classificando pelo motivo em `:1730-1771`. Cruzar com `cobertura_ausencia_periodo` (`app/ponto/turnos.py:2867-2890`). Acervo de causa CADASTRO à lista do admin, qualquer que seja o número (`app/docs/LEIS.md:124`).

4. **Crons e sombra — 2964, 2754, 2747, 2774.** Leitura das corridas registradas, quando disponíveis, durante todos os dias das competências atual e anterior, por `pipeline_placar.placar` (`app/core/management/commands/pipeline_placar.py:112`) e `cobre` (`app/core/sombra_cobertura.py:32`). Filtrar rc 2 com A5 OK, carimbo ausente apesar de retorno zero e travessia da meia-noite. Correlacionar com `contador_cluster_encerrado_sem_lastro` (`app/ponto/services/cluster_espurio.py:90-175`). Reproduzir falhas na sombra. Minutos de folha atribuíveis às ocorrências [nao verificado].

5. **Certificação e guarda — 2703, 2679, 2283.** Na sombra, confrontar todos os caminhos admitidos pelo wrapper e os rótulos realmente executados pelo certificador, usando `bin/codex_pergunta.sh:329-356`, `bin/pista_certifica.sh:80-106` e `le_relogio_solto` (`app/core/tests/test_selo_teste_sem_relogio.py:32`). Contar falsas admissões, falsas recusas e falsos verdes. Correspondência histórica com colaboradores ou minutos de folha [nao verificado].

**Total por destino**

- CURADA — 0
- AVISO — 11
- LISTA AO DP — 0
- FATIA DA OBRA DONA — 0
- MEDIR — 15

**Total: 26/26 dívidas** (`app/docs/BACKLOG.md`, linhas da tabela). O subpassivo CADASTRO de 2811 segue para o admin, sem duplicar a contagem da dívida principal.

Hash Git da cópia [nao verificado], pois faltam os metadados do repositório. Leitura realizada sem alteração de arquivos.

## 19/12 02:05 · sessao 4eaa449d6c61 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 26 | proximo: medir por causa e competencia | onde: app/docs/CORTES.md:724

As 26 dívidas têm causa **ESTRUTURA** nos respectivos sítios de código. Onde existe cadastro insuficiente como antecedente, aplica-se a lista do admin pela L-099 (`app/docs/LEIS.md:124`).

As exceções declaradas e curas parciais estão identificadas. O destino segue o critério literal **sem número = MEDIR**. Nenhuma das medidas históricas apresentadas satisfaz integralmente `app/docs/CORTES.md:724`.

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2654 | E4C-D04-D05 | ESTRUTURA. Parcial. D05 conserva estado público e exigibilidade. D04 ainda conta perguntas carimbadas em vez de atos humanos. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peças Expand-Contract e registro de atos. | MEDIR | E4C | `app/api/views.py:2532`; `app/chamados/services/tarefa_do_dia.py:522-536`; `app/chamados/services/painel.py:261-275`; `app/chamados/models.py:4815-4852`. S1. |
| 2607 | EM-DISPUTA-TRES-DERIVACOES | ESTRUTURA. Persistem critérios distintos por anomalia, disputa aberta e perguntas. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça Single Source of Truth. | MEDIR | RAIZ-DA-DISPUTA | `app/api/views_core.py:738-750`; `app/api/views.py:750-762,1320,2576`; `app/chamados/services/pergunta_no_app.py:45-79`. Smoke nativo [nao verificado]. S3. |
| 1807 | NOME-EM-COMENTARIO-DE-CODIGO | ESTRUTURA. Sítio original anonimizado. Outro comentário nominal permanece. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, anonimização do comentário na origem. Detector existente. | MEDIR | NOME-EM-COMENTARIO-DE-CODIGO | `app/chamados/juizes.py:149-163`; `app/core/regua_cct.py:348`; `bin/nome_no_texto.py:69,197-220`. S5. |
| 2738 | E4A2-RELOGIO-FIO-VIVO | ESTRUTURA. C6 aceita instante injetado, mas há chamada sem instante e leitura interna do relógio. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça Clock Injection, L-128. | MEDIR | RELOGIO-INJETADO | `app/chamados/juizes.py:654-666,974-1008,1745-1758`; `app/chamados/services/disputa_emissao.py:1544-1581`; `app/docs/BACKLOG.md:1215`. S1. |
| 2633 | R3-DIFF-SOMBRA-SEM-ACAO | ESTRUTURA. DIFF omite a ação da porta. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na projeção do DIFF existente. Peça específica n/a, instrumento. | MEDIR | E3-RESTO-R3 | `app/chamados/management/commands/diff_e3_sombra.py:46-78,127-154`. S2. |
| 2260 | C20-FIO-MUDO-FILA-OPUS | ESTRUTURA. Parcial. Migração já tem transação, trava e conferência. Relógio próprio permanece. Segurança integral da corrida e adoção [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Escritor único, ordem de travas e Clock Injection. | MEDIR | C20-FIO-MUDO, fechada em 17/12; relógio em RELOGIO-INJETADO | `app/chamados/models.py:426-503`; `app/chamados/services/fio.py:2582-2651`; `app/chamados/services/disputa_emissao.py:134-160`; `app/chamados/management/commands/disparar_perguntas_competencia.py:134-150`; `app/docs/BACKLOG.md:2258,1215`. S1/S4. |
| 2755 | PLACAR-FABRICA-UNIDADE | ESTRUTURA. Unidade mista já declarada no comando; rótulo do placar continua incompleto. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, aviso textual no placar. | MEDIR | FIO-E0-V4-E4A-2, fechada | `app/chamados/management/commands/disparar_perguntas_competencia.py:186-216`; `bin/placar_code.sh:382-384`; `app/docs/BACKLOG.md:2593`. S2. |
| 2757 | E4A2-LIMBO-EXPORTADO-COMO-ALVO | ESTRUTURA. Contador inclui motivo cujo escritor encaminha à Pauta DP. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, no contador, lendo a classificação existente `limbo_vai_a_pauta`. Peça fonte única. | MEDIR | FIO-E0-V4-E4A-2/C20-FIO-MUDO, fechadas | `app/chamados/management/commands/disparar_perguntas_competencia.py:77-126`; `app/chamados/services/fabrica_da_celula.py:216-249`; `app/docs/BACKLOG.md:2258,2593`. S2. |
| 1825 | CONTROLE-SEM-PLANTIO-SEPARA-AS-DUAS-METADES | ESTRUTURA. Ensaio continua sem braço de controle. A porta atual condiciona a regeneração ao plantio. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça ensaio pareado, usando as funções reais já existentes. | MEDIR | O317 | `app/chamados/management/commands/materializar_passivo_validado.py:49-115`; `app/chamados/services/passivo_validado.py:521-556`; `app/ponto/portas/regen_exportada.py:279-297`. S6. |
| 2276 | CLASSE-D-FILA-OPUS-2411 | ESTRUTURA. Leitura privada e universos distintos persistem. C11/C12 capturam falhas; corte temporal da lista incompleto. | [nao verificado] | [nao verificado] | [nao verificado] | Cadastro de empresa já existe. Leitores devem usar essa autoridade. Peça fonte única. | MEDIR | CLASSE-D / EMPRESAS-EM-OPERACAO-LE-CADASTRO | `app/colaboradores/models.py:45`; `app/config/crons.py:17`; `app/chamados/management/commands/vigiar_fio_morto.py:81`; `app/escala/services/cadastro_realidade.py:1034-1047,1244-1253`; `app/docs/BACKLOG.md:2529`. S1/S2. |
| 2259 | C20-FIO-MUDO-FILA-CODEX | ESTRUTURA. Reabertura já atômica. Dois produtores de reapontamento estão expressamente declarados e compartilham a persistência. Divergência residual [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peças escritor único e transação atômica, parcialmente atendidas. | MEDIR | FIO-E0-V4-E1-FILA | `app/chamados/models.py:1466-1468,3658-3666`; `app/chamados/services/fio.py:1093-1124`; `app/docs/BACKLOG.md:2557`. S4. |
| 2587 | FIO-E0-V4-FATO-A03 | ESTRUTURA. Escolha declarada. Reabertura administrativa segue fonte lida e trilha existente enquanto aguarda fato próprio. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso sobre a exceção vigente. Peças registro imutável e Expand-Contract. | MEDIR | FIO-E0-V4-E4-ESCRITORES, após E4d | `app/chamados/models.py:2629-2669`; `app/docs/PROMPTS.md:2034`; `app/docs/BACKLOG.md:2587`. S1. |
| 2589 | FIO-E0-V4-FATO-A06 | ESTRUTURA. Escolha declarada. Carimbo de identidade admite decisão própria opcional. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso sobre a exceção vigente. Peça Expand-Contract. | MEDIR | FIO-E0-V4-E4-ESCRITORES, após E4d | `app/chamados/models.py:3949-3983`; `app/chamados/services/fio.py:1854-1872`; `app/docs/PROMPTS.md:2034`. S1. |
| 2677 | RECONCILIADOR-PORTA-UNICA-DE-TRAVA | ESTRUTURA. Ordem de travas declarada e porta comum existente. Chamadores ainda compõem aquisições. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça Lock Ordering já adotada. | MEDIR | RECONCILIADOR-PORTA-UNICA-DE-TRAVA | `app/chamados/models.py:3230-3239`; `app/chamados/reconciliador.py:732-748,1347-1361`; `app/ponto/services/veredito_celula.py:193-205`; `app/docs/PROMPTS.md:2891`. S4. |
| 2566 | E1-FILA-V2-2-RESIDUOS | ESTRUTURA. Contrato de retorno `None` admite caminho que grava complemento. Custo SQL [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peças escritor único e transação atômica. | MEDIR | FIO-E0-V4-E1-FILA | `app/chamados/services/disputa_emissao.py:1078-1136,1189-1193,1218-1221`; `app/docs/BACKLOG.md:2566`. S4. |
| 2737 | E4A1-C6-X-PASSADO-SEM-TURNO | ESTRUTURA. Saída antecipada antecede o desfazer; C6 pode conservar pergunta antiga viva. | [nao verificado] | [nao verificado] | [nao verificado] | Cadastro do turno cabe ao admin. Coerência do desfazer cabe à fábrica. Peça fonte única. | MEDIR | CONTRACT E4b/E4c | `app/chamados/services/fabrica_da_celula.py:203-211`; `app/chamados/juizes.py:1688-1691`; `app/docs/BACKLOG.md:2737`. S2. |
| 2763 | PASSADO-SEM-TURNO-SEM-PAUTA-NAO-CONTADO | ESTRUTURA. Ausência da pauta pode ficar silenciosa; contador soma pautas vivas. | [nao verificado] | [nao verificado] | [nao verificado] | Validar vínculo/turno no cadastro. Contar pauta faltante na saída existente. Peça fonte única. | MEDIR | MODO-COMUM-PASSADO-SEM-TURNO, fechada | `app/chamados/services/fabrica_da_celula.py:35-61,236-247,333-367`; `app/docs/BACKLOG.md:2736`. S2. |
| 2216 | REABERTURA-QUE-A-PORTA-RECUSA | ESTRUTURA. Formulário visível em situação sem alvo reabrível pela porta. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, exibir formulário conforme a eleição existente da porta. Peça fonte única. | MEDIR | REABERTURA-QUE-A-PORTA-RECUSA, após F5 | `app/chamados/services/fio.py:185-200,241-267,495-514`; `app/templates/chamados/partials/modal_fio.html:424-431`. S1. |
| 2217 | EXPLICADOR-EM-LOTE | ESTRUTURA. Carga externa em lote parcialmente curada. Ainda há passagem de carga ausente e recarga por disputa. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça Batch Loading, aproveitando a carga existente. | MEDIR | EXPLICADOR-EM-LOTE | `app/chamados/services/fio.py:320-340,485-491,571-572`; `app/chamados/services/explicador.py:164-166`. S1. |
| 1718 | Q-VIVAS-LEITORES-SEM-JUIZ | ESTRUTURA. Escritor e cobrança já passam pelo C6. Janela conserva pré-filtro e raio-X tem confirmação opcional. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça fonte única, C6 existente. | MEDIR | VIVA-DELEGA-AO-JUIZ | `app/ponto/services/veredito_celula.py:204-218`; `app/chamados/services/cobranca.py:237-242`; `app/chamados/services/janela_colab.py:61-71`; `app/chamados/services/raiox.py:121-125`; `app/docs/BACKLOG.md:1715`. S1. |
| 1370 | O261-E-F2-FILA | ESTRUTURA. Curados tratamento da recusa, restauração em memória e parte da identidade. Restam relógio próprio, trava e avaliação C6 repetida. Léxico do teste [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Clock Injection, escritor único e atomicidade. | MEDIR | O261-E-F2; relógio em RELOGIO-INJETADO | `app/chamados/services/materializacao.py:1216-1223`; `app/chamados/models.py:3119,3801-3935,3976,4119`; `app/chamados/reconciliador.py:403`. S1/S4. |
| 2590 | FIO-E0-V4-FATO-A17 | ESTRUTURA. Escolha declarada. Pendência técnica deriva dos insumos enquanto aguarda ato próprio. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso sobre exceção vigente. Peça Expand-Contract. | MEDIR | FIO-E0-V4-E4-ESCRITORES, após E4d | `app/chamados/services/materializacao.py:968-1009,2193-2211`; `app/docs/PROMPTS.md:2034`. S1. |
| 2591 | FIO-E0-V4-FATO-A18 | ESTRUTURA. Escolha declarada. Recusa técnica conserva motivo e nota enquanto aguarda ato próprio. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso sobre exceção vigente. Peça Expand-Contract. | MEDIR | FIO-E0-V4-E4-ESCRITORES, após E4d | `app/chamados/services/materializacao.py:1907-1952`; `app/docs/PROMPTS.md:2034`. S1. |
| 2572 | E4B-D2-ANCORA-RAIOX | ESTRUTURA. Raio-X prefere destino vivo; fio devolve destino independentemente desse estado. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça fonte única da âncora. | MEDIR | E4B-D2 | `app/chamados/services/raiox.py:167-175`; `app/chamados/services/fio.py:98-117`. S1. |
| 2218 | E4C-F5-SILENCIO-ADMIN | ESTRUTURA. Regra exige ADMIN para ressuscitada na aberta. Tarefa conserva silêncio sem ação. | [nao verificado] | [nao verificado] | [nao verificado] | Não. Peça máquina de estados e registro de atos. | MEDIR | E4C-F5-SILENCIO-ADMIN | `app/docs/CORTES.md:634`; `app/chamados/services/tarefa_do_dia.py:193-194,409-415`; `app/chamados/models.py:4948-4952`. S1. |
| 2727 | PREVIEW-REOFERECE-RECUSADA | ESTRUTURA. Prévia recompõe classe A; execução reclassifica e devolve recusas, sem exclusão causal na próxima prévia. | [nao verificado] | [nao verificado] | [nao verificado] | Na prévia existente, pela classificação real. Peça de mercado específica [nao verificado]. | MEDIR | LOTE-VALIDAR-VIRA-JOB, encerrada sem dona ativa | `app/chamados/services/validacao.py:1144-1225,1308-1345,1382-1408`; `app/docs/BACKLOG.md:2294`. S4. |

### Medidas históricas aproveitáveis como casos de origem

- **1807** — um sítio medido em 18/10. Censo nominal integral [nao verificado]. `app/docs/BACKLOG.md:1807`.
- **1825** — DIFF de 19/10 nas sete exportadas. Nos quatro pares fora de 09, 17 colaboradores perderam 333,70 h de adicional noturno e oito ganharam 236,87 h. São deltas do ato inteiro, com atribuição causal à relavratura [nao verificado]. `app/docs/BACKLOG.md:1825`.
- **2737** — sonda1.r, 09/11 às 21:53, registrou zero ocorrências de `PASSADO_SEM_TURNO_nao_desfaz`, com dois casos na aberta e 187 na exportada examinados. Repetição na competência anterior [nao verificado]. `app/docs/BACKLOG.md:2737`.
- **2216** — 119 cartões incompatíveis com a porta, sonda c3c. Colaboradores distintos e competência [nao verificado]. `app/docs/BACKLOG.md:2216`.
- **1718** — 160 perguntas generosas nas competências 10 e 11, 2.963 na frota, achado de 23/10. Impacto dos leitores e escritores efetivamente divergentes [nao verificado]. `app/docs/BACKLOG.md:1718`.
- **2218** — quatro perguntas no caderno de 20/11. Censo da frota [nao verificado]. `app/docs/BACKLOG.md:2218`.
- **2727** — 29 referências reoferecidas onze vezes em 30/10, 40 quatro vezes entre 03 e 06/11, 59/59 em 11/11 às 09:20. Medida causal por colaborador e competência [nao verificado]. `app/docs/BACKLOG.md:2727`.

### Causas compartilhadas

- **2738, 2260 e 1370**, parcela do relógio. Dona transversal RELOGIO-INJETADO. `app/docs/BACKLOG.md:1215`.
- **2587, 2589, 2590 e 2591**, ausência de fato próprio com projeção por fonte lida expressamente autorizada. Dona FIO-E0-V4-E4-ESCRITORES, após E4d. `app/docs/BACKLOG.md:2583,2587-2591`.
- **2737 e 2763**, saída antecipada no passado sem turno. Dona do ramo MODO-COMUM-PASSADO-SEM-TURNO; o desfazer de 2737 está registrado no CONTRACT. `app/chamados/services/fabrica_da_celula.py:203-211`; `app/docs/BACKLOG.md:2736-2737`.
- **2260 e 2259**, parcela do reapontamento e da costura. Dona da persistência comum FIO-E0-V4-E1-FILA. `app/chamados/services/fio.py:1093-1124,2582-2651`; `app/docs/BACKLOG.md:2557`.

### Sondas necessárias

Regra comum para todas as sondas de competência: universo integral por empresa, com `janela_fechamento` (`app/ponto/janelas.py:66`) e competência do fato (`app/chamados/juizes.py:2689`). Filtro por atributo causal, confrontado com a saída da função real, FP e FN zerados, repetição na competência anterior sem ajuste. Contar colaboradores distintos, casos, dias e minutos por rubrica. Para qualquer efeito financeiro, usar na sombra `recalcular_fechamento_mes` com `somente_leitura=True` e `calcular_devido=True`, confrontando a rubrica causal com o TXT vigente pelas funções existentes (`app/ponto/services/fechamento.py:648-679`; `app/folha/export.py:668,743`; `app/ponto/services/diff_frota.py:45`). `app/docs/CORTES.md:724`.

- **S1 — Chamados, disputas, perguntas e decisões.** Leitura em prod, universo integral inclusive fechadas e sem container. C6 (`app/chamados/juizes.py:974,1745`), painel (`app/chamados/services/painel.py:198`), fio (`app/chamados/services/fio.py:448`), explicador (`app/chamados/services/explicador.py:151`), raio-X (`app/chamados/services/raiox.py:65`), tarefa (`app/chamados/services/tarefa_do_dia.py:504`) e materialização (`app/chamados/services/materializacao.py:968`): contar validações repetidas, divergência de relógio, atos próprios ausentes, formulários recusáveis, recargas, perguntas mortas que alteram saída, âncoras divergentes e ressuscitadas sem ADMIN. Para CLASSE-D, incluir universo do carimbo (`app/chamados/services/vigia_carimbo.py:130-145`).
- **S2 — Células, fábrica e vigia.** Leitura em prod de toda a competência, incluindo dia sem célula e empresa fora de operação como controle. `vencidos_no_instante`, `pauta_cadastro_existente` e `motivos_que_o_evento_deixou` (`app/chamados/services/fabrica_da_celula.py:35,236,333`), `contador_fio_mudo` (`app/chamados/management/commands/disparar_perguntas_competencia.py:77`), `q_carimbo_desfazivel` (`app/chamados/services/relavra_via.py:171`) e `censo/censo_alcance` (`app/chamados/services/vigia_fio.py:296,524`). Contar alvos indevidos, perguntas, pautas, passado sem turno com carimbo vivo ou sem pauta, divergências do universo operacional e erros C11/C12. Na sombra, conferir ação bruta das portas contra o DIFF existente (`app/chamados/management/commands/diff_e3_sombra.py:46-78`).
- **S3 — Batidas por canal.** Sombra, universo integral das batidas da competência e anterior. Reproduzir `api_bater_ponto` (`app/api/views_core.py:378`; `app/api/views.py:395`), confrontando `colaborador_em_disputa` (`app/chamados/services/disputa_emissao.py:39`) e `perguntas_do_app` (`app/chamados/services/pergunta_no_app.py:45`). Estratos SEM e COM pergunta viva, contando respostas divergentes, confirmações e colaboradores. Smoke do app compilado [nao verificado].
- **S4 — Escritores sobre o universo de S1/S2.** Sombra, reexecução e concorrência das portas `_plano_pergunta_viva`, `reabrir`, `trava_na_ordem`, `carimbar` (`app/chamados/models.py:426,1468,3239,3801`), `migrar_resolvedoras_vivas` (`app/chamados/services/fio.py:2582`), `criar_disputa_a_partir_de_chamados_orfaos` (`app/chamados/services/disputa_emissao.py:1128`), `validar_lote_classe_a` e `fila_validar_classificada` (`app/chamados/services/validacao.py:1144,1382`). Contar corrida, escrita com retorno `None`, divergência de ordem, C6 repetido, tempo SQL e referência recusada que retorna sem mudança causal.
- **S5 — Comentários e docstrings.** Leitura de `app/**/*.py`, pela função existente `universo` e `achados` (`bin/nome_no_texto.py:69,197-220`), com universo nominal autorizado em leitura. Contar sítios e pessoas distintas anonimizadas, conferindo FP/FN. Unidade de medida desta dívida é exposição em código (`app/docs/BACKLOG.md:1807`).
- **S6 — Passivo validado.** Sombra. Universo integral das competências do ensaio e respectivas anteriores. Comparar, sob rollback, o ato existente de `materializar_passivo_validado` (`app/chamados/management/commands/materializar_passivo_validado.py:49-115`) com controle de plantio zero pela porta `regenerar_em_exportada` (`app/ponto/portas/regen_exportada.py:186,279-297`). Contar colaboradores e minutos decorrentes exclusivamente da relavratura, do plantio e do efeito total, confrontando o TXT vigente.

### Total por destino

- CURADA — **0**
- AVISO — **0**
- LISTA AO DP — **0**
- FATIA DA OBRA DONA — **0**
- MEDIR — **26**

**Total: 26/26 dívidas.** A ausência de medida causal válida impede fechar o destino definitivo destas linhas, conforme `app/docs/CORTES.md:724` e `CLAUDE.md:233-240`.

## 19/12 02:03 · sessao 07bb767a4cd5 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite | onde: app/ponto/tests/test_pisos_adesao_f5.py:196

## 1. Cura e diff por arquivo

| Arquivo | Diff | Alteração |
|---|---:|---|
| `emitir_furo_retroativo.py:60-65` | +2/-2 | Piso extraído do próprio mapa histórico. |
| `supra_juiz.py:110-115` | +2/-4 | Piso e contagem extraídos do mesmo mapa. |
| `reconciliar_grade.py:104-107` | +4/-5 | Uma carga histórica em lote para todos os colaboradores selecionados. |
| `test_pisos_adesao_f5.py:89-339` | +126/-10 | Sete casos de corrida, dois de universo F20 e um controle da primeira PK. |

As asserções existentes foram preservadas. O observador do lote passou a acompanhar o retorno da autoridade utilizada pela produção. `app/ponto/tests/test_pisos_adesao_f5.py:307-339`.

### D1 — Contraexemplo confirmado

Uma S de intervalo às 00h01, seguida de E às 00h02 e S às 07h50, produz este mapa histórico, reproduzido em memória pelo juiz real.

| PK | Dia julgado |
|---|---|
| 3 | 21/11 |
| 1 | 20/11 |
| 2 | 20/11 |

A primeira PK apurável tem dia **21/11**, enquanto o menor dia é **20/11**. A marca de intervalo sem turno conserva o dia civil. O par posterior pertence à véspera. `app/ponto/turnos.py:319-331,1333-1383,3105-3114`.

Por isso, os três comandos utilizam a primeira resposta do mapa, cuja ordem é estabelecida pela carga `(timestamp, pk)` e preservada pela projeção. `app/ponto/turnos.py:3162-3163,3187,3105-3114`.

### D2 — Lote

`reconciliar_grade` entrega todos os colaboradores selecionados à carga histórica. Quem possui marca viva recebe o piso daquela carga. A ausência de histórico mantém o piso ausente. `app/ponto/management/commands/reconciliar_grade.py:104-115`.

## 2. RED-CERTO

A interposição utiliza `patch.object(..., wraps=interpor)`.

- Nos classificadores, a alteração ocorre depois da resposta histórica e antes da seleção da primeira PK existente na base. `app/ponto/tests/test_pisos_adesao_f5.py:196-237`.
- Na grade, ocorre imediatamente antes da carga histórica, quando a base já selecionou as primeiras PKs. `app/ponto/tests/test_pisos_adesao_f5.py:239-276`.
- F20 inclui retratada dentro do pad e primeira viva fora dele. `app/ponto/tests/test_pisos_adesao_f5.py:278-290`.

Execução dos REDs com banco e morte efetiva dos mutantes [nao verificado].

## 3. Mutantes de produção

Os oito blocos abaixo passaram individualmente por `git apply --check` contra a cópia construída. A certificação comportamental cabe ao Code.

### M1 — Reintroduzir a segunda consulta no emissor

Testes que devem matar o mutante: [nao verificado]

- `test_RED_B1_furo_gravada_entre_leituras`
- `test_RED_B1_furo_retratada_entre_leituras`

A primeira PK recém-gravada fica ausente do mapa, ou a primeira marca retratada desaparece da consulta posterior. O piso esperado D+2 perde-se. `app/ponto/tests/test_pisos_adesao_f5.py:196-231`.

```diff
--- a/app/ponto/management/commands/emitir_furo_retroativo.py
+++ b/app/ponto/management/commands/emitir_furo_retroativo.py
@@ -62,7 +62,8 @@
             if not contagem_por_dia:
                 continue
             # O mapa histórico preserva a ordem (timestamp, pk) das marcas apuráveis.
-            adesao = next(iter(dias_por_batida.values()))
+            _p = batidas_apuraveis(c).order_by('timestamp', 'pk').first()
+            adesao = dias_por_batida.get(_p.pk) if _p else None
             # T4.2-LEITOR (01/09): pergunta a CELULA. Enquanto montasse a grade,
             # este passe perguntava com uma fonte e o cartorio respondia com
             # outra — a mesma discordancia que o T6.1 curou no supra_juiz.
```

### M2 — Reintroduzir a segunda consulta no supra-juiz

Testes que devem matar o mutante: [nao verificado]

- `test_RED_B1_supra_gravada_entre_leituras`
- `test_RED_B1_supra_retratada_entre_leituras`

O teste exige o piso D+2 e a classificação real `FURO_PRE_ADOCAO`. `app/ponto/tests/test_pisos_adesao_f5.py:196-237`.

```diff
--- a/app/ponto/management/commands/supra_juiz.py
+++ b/app/ponto/management/commands/supra_juiz.py
@@ -112,7 +112,8 @@
             if not contagem_por_dia:
                 continue
             # A primeira marca apurável vem do mesmo histórico da contagem, em ordem (timestamp, pk).
-            adesao = next(iter(dias_por_batida.values()))
+            _p = batidas_apuraveis(c).order_by('timestamp', 'pk').first()
+            adesao = dias_por_batida.get(_p.pk) if _p else None
             # CASA-CHAMADO-C1 (lei 25/10 15:1x (a)): "o dia acabou?" e a juiza do dia encerrado, pela janela.
             from ponto.turnos import dias_encerrados
             _enc = dias_encerrados(c, ini, fim, agora=agora, motivos=True)
```

### M3 — Separar novamente identidade e julgamento na grade

| Teste | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_RED_B1_grade_gravada_entre_leituras` | Piso antigo D+2 produz duas pré-adesões. Esperada uma. |
| `test_RED_B1_grade_primeira_viva_gravada_entre_leituras` | Seleção inicial vazia perde a primeira viva de D+1. |
| `test_RED_B1_grade_retratada_entre_leituras` | PK retratada perde a resposta, apesar da S viva em D+2. Esperadas duas pré-adesões. |

`app/ponto/tests/test_pisos_adesao_f5.py:255-276`.

```diff
--- a/app/ponto/management/commands/reconciliar_grade.py
+++ b/app/ponto/management/commands/reconciliar_grade.py
@@ -101,10 +101,11 @@
         if o['limit']:
             colabs = colabs[:o['limit']]
         colabs = list(colabs)
-        from ponto.turnos import _carregar_dias_das_batidas
-        historicos = _carregar_dias_das_batidas([c.pk for c in colabs])
-        # Cada mapa histórico preserva a ordem (timestamp, pk) da mesma carga apurável.
-        piso = {cid: next(iter(dias.values())) for cid, (_, dias) in historicos.items() if dias}
+        from ponto.turnos import batidas_apuraveis, dias_das_batidas_identificadas
+        primeiras = list(batidas_apuraveis(None).filter(colaborador_id__in=[c.pk for c in colabs])
+                         .order_by('colaborador_id', 'timestamp', 'pk').distinct('colaborador_id'))
+        dias_por_batida = dias_das_batidas_identificadas(primeiras)
+        piso = {b.colaborador_id: dias_por_batida.get(b.pk) for b in primeiras}
 
         self.stdout.write('[%s] reconciliar_grade  empresa=%s  janela %s..%s  universo=%d'
                           % ('APPLY' if apply else 'SHADOW', emps, win0, ref, len(batted)))
```

### M4 — F20 no supra-juiz

Teste `test_RED_F20_supra_retratada_no_pad_primeira_viva_fora`. A consulta crua admite o colaborador indevidamente. `app/ponto/tests/test_pisos_adesao_f5.py:278-283`.

```diff
--- a/app/ponto/management/commands/supra_juiz.py
+++ b/app/ponto/management/commands/supra_juiz.py
@@ -104,7 +104,8 @@
         fim_pad = _tz.make_aware(dt.datetime.combine(pad_fim + dt.timedelta(days=1), dt.time.min))
         # A janela do mapa anterior exigia ao menos uma marca física no pad.
         # Conserva esse universo antes de pedir o mapa histórico completo.
-        marcas_na_janela = batidas_apuraveis(None).filter(
+        from ponto.models import Batida
+        marcas_na_janela = Batida.objects.filter(
             colaborador_id=OuterRef('pk'), timestamp__gte=inicio_pad, timestamp__lt=fim_pad)
         for c in Colaborador.objects.filter(empresa_id=o['empresa'], situacao='ativo').filter(Exists(marcas_na_janela)):
             dias_por_batida = dia_das_batidas(c, None, None)
```

### M5 — F20 no emissor

Teste adicional `test_RED_F20_furo_retratada_no_pad_primeira_viva_fora`, pela mesma regra do universo. `app/ponto/tests/test_pisos_adesao_f5.py:285-290`.

```diff
--- a/app/ponto/management/commands/emitir_furo_retroativo.py
+++ b/app/ponto/management/commands/emitir_furo_retroativo.py
@@ -54,7 +54,8 @@
         fim_pad = _tz.make_aware(dt.datetime.combine(pad_fim + dt.timedelta(days=1), dt.time.min))
         # A janela do mapa anterior exigia ao menos uma marca física no pad.
         # Conserva esse universo antes de pedir o mapa histórico completo.
-        marcas_na_janela = batidas_apuraveis(None).filter(
+        from ponto.models import Batida
+        marcas_na_janela = Batida.objects.filter(
             colaborador_id=OuterRef('pk'), timestamp__gte=inicio_pad, timestamp__lt=fim_pad)
         for c in Colaborador.objects.filter(empresa_id=o['empresa'], situacao='ativo').filter(Exists(marcas_na_janela)):
             dias_por_batida = dia_das_batidas(c, None, None)
```

### M6 — Menor dia no emissor

Teste `test_controle_piso_primeira_pk_com_dia_maior_que_o_minimo`. O piso esperado D+1 vira D. `app/ponto/tests/test_pisos_adesao_f5.py:292-304`.

```diff
--- a/app/ponto/management/commands/emitir_furo_retroativo.py
+++ b/app/ponto/management/commands/emitir_furo_retroativo.py
@@ -62,7 +62,7 @@
             if not contagem_por_dia:
                 continue
             # O mapa histórico preserva a ordem (timestamp, pk) das marcas apuráveis.
-            adesao = next(iter(dias_por_batida.values()))
+            adesao = min(dias_por_batida.values())
             # T4.2-LEITOR (01/09): pergunta a CELULA. Enquanto montasse a grade,
             # este passe perguntava com uma fonte e o cartorio respondia com
             # outra — a mesma discordancia que o T6.1 curou no supra_juiz.
```

### M7 — Menor dia no supra-juiz

Mesmo controle, no subteste do supra-juiz. `app/ponto/tests/test_pisos_adesao_f5.py:301-304`.

```diff
--- a/app/ponto/management/commands/supra_juiz.py
+++ b/app/ponto/management/commands/supra_juiz.py
@@ -112,7 +112,7 @@
             if not contagem_por_dia:
                 continue
             # A primeira marca apurável vem do mesmo histórico da contagem, em ordem (timestamp, pk).
-            adesao = next(iter(dias_por_batida.values()))
+            adesao = min(dias_por_batida.values())
             # CASA-CHAMADO-C1 (lei 25/10 15:1x (a)): "o dia acabou?" e a juiza do dia encerrado, pela janela.
             from ponto.turnos import dias_encerrados
             _enc = dias_encerrados(c, ini, fim, agora=agora, motivos=True)
```

### M8 — Menor dia na grade

Mesmo controle. A pré-adesão de D desaparece. `app/ponto/tests/test_pisos_adesao_f5.py:305`.

```diff
--- a/app/ponto/management/commands/reconciliar_grade.py
+++ b/app/ponto/management/commands/reconciliar_grade.py
@@ -104,7 +104,7 @@
         from ponto.turnos import _carregar_dias_das_batidas
         historicos = _carregar_dias_das_batidas([c.pk for c in colabs])
         # Cada mapa histórico preserva a ordem (timestamp, pk) da mesma carga apurável.
-        piso = {cid: next(iter(dias.values())) for cid, (_, dias) in historicos.items() if dias}
+        piso = {cid: min(dias.values()) for cid, (_, dias) in historicos.items() if dias}
 
         self.stdout.write('[%s] reconciliar_grade  empresa=%s  janela %s..%s  universo=%d'
                           % ('APPLY' if apply else 'SHADOW', emps, win0, ref, len(batted)))
```

Os controles F20 e de primeira PK protegem regras existentes na base. Seu RED é esperado sob os respectivos mutantes. `app/ponto/tests/test_pisos_adesao_f5.py:278-305`.

## 4. Catracas

Medição pelas funções reais, antes e depois da alteração.

| Medida | Antes | Depois |
|---|---:|---:|
| J | 30 | 30 |
| P | 83 | 83 |
| E | 55 | 55 |
| Pareadores | 9 | 9 |
| Derivações de dia | 47 | 47 |
| A1 | 6 | 6 |
| A2 | 15 | 15 |
| B1 | 44 | 44 |
| B2 | 165 | 165 |
| Composição | 54 | 54 |

Identidades, multiplicidades, composição e `CLASSIFICAR` iguais. Diferenças de sítios vazias. `app/ponto/tests/test_contract_no_batida_date.py:430-437`, `app/core/medida_turno_do_par.py:335-453`.

## 5. Verificação

**129 testes sem banco passaram**, distribuídos pelos seguintes selos. [nao verificado]

- `app/ponto/tests/test_e4b_c5_sem_banco.py:153`
- `app/ponto/tests/test_cadastro_futuro_sem_banco.py:318`
- `app/ponto/tests/test_os6_lastro_sem_banco.py:24`
- `app/ponto/tests/test_dia_batida_leitores_c10.py:16`
- `app/ponto/tests/test_dia_batida_reconciliacao_c4.py:19`

Os três arquivos de dublês previstos no brief dispensaram alterações.

Suíte Django, REDs com banco, morte comportamental dos mutantes e impacto financeiro [nao verificado]. [nao verificado]

## 6. LEI-AKITA

- Origem: os três comandos de piso.
- Testemunha: `app/ponto/turnos.py:3027-3061`.
- Consumidor: `app/ponto/supra_juiz.py:314,385-420`.
- Juízes novos: **0**.
- Padrão: Single Source of Truth.

**Perguntas de lei: 0.**

## 19/12 02:03 · sessao 6627bb0dfa46 · - · - · origem=Ronald (tmux)

| BACKLOG | Causa | Resultado | Obra dona | Prova |
|---|---|---|---|---|
| 2293 | ESTRUTURA | MEDIR. Prazo vencido retorna à fila, mas permanece oculto pela partição. Fonte única e Clock Injection. | ESMERIL-V2 | verbos.py:48-51; painel.py:190,324-331; tarefa_do_dia.py:833; PROMPTS.md:1918 |
| 1371 | ESTRUTURA | AVISO. Selos, recuperação em memória e autor cobertos. Resta rótulo impreciso. | O261-E | test_o261e_f2_ramo_e_i20.py:12,197-198,266; test_o261e_f2_fila.py:184-234; models.py:3861-3864,3932-3945 |
| 2758 | ESTRUTURA | AVISO. Substring no teste. Contador real deduplica os alvos. Fitness function. | FIO-E0-V4-E4A-2 | test_selo_emissor_fio_mudo.py:272; disparar_perguntas_competencia.py:77-126,200-201 | [nao verificado]
| 2201 | ESTRUTURA | MEDIR. Ordem inversa das travas permanece. | MAPA-TRAVAS | vinculo.py:1053-1073; cadastro_futuro.py:52-66; celula.py:267-279,726-737; BACKLOG.md:2829 |
| 2701 | ESTRUTURA | AVISO. Permissão curada, compatibilidade histórica intencional, repetição da leitura de protestos permanece. Projeção reconstruível. | FDS-FERIAS-COM-BATIDA-PORTA | views.py:994-1002; portas_retencao.py:14-21,123-126,397-403; test_os6_fio_unico_sem_banco.py:587-597; test_retrato_porta_pelo_motivo.py:491-524 |
| 2964 | ESTRUTURA | MEDIR. Falha de carimbo admite retorno zero, janela fixa e margem estreita. Shadow mode. | CRON-NAO-CABE-SOMBRA-87-MIN | sombra.sh:526,529-542; trava.sh:25-37; crons.py:241,385-387,801-803; pipeline_placar.py:19-37 |
| 2292 | ESTRUTURA | AVISO. Papel de medida explicitamente declarado. Projeção reconstruível. | ESMERIL-V2 | espelho_verdade.py:24-33,61,94,181,200-219 |
| 2703 | ESTRUTURA | AVISO. Guarda textual parcial; extensão e agente misto são escolhas expressas. Instrumento. | ESMERIL-DA-FABRICA | codex_pergunta.sh:329,345-356,414-416; CLAUDE.md:245-248; BACKLOG.md:2703,2965-2966 |
| 2754 | ESTRUTURA | MEDIR. Alarme de negócio visível individualmente e omitido na agregação. | CRON-NAO-CABE-SOMBRA-87-MIN | pipeline_placar.py:63-84,132-150,171-176; crons_quebrados.py:1-7,46 |

Números de produção, minutos e exportações incorretas [nao verificado]. Sondas e referências detalhadas encaminhadas à consolidação.

## 19/12 02:02 · sessao cb0dce89aee4 · - · - · origem=Ronald (tmux)

- **1732 — AVISO / ESMERIL–O137.** ESTRUTURA, cadeia órfã permanece em `app/folha/export.py:165,193–205` e `app/ponto/catalogo/ausencias.py:290`. Referências externas restritas aos testes. L-111 exige exclusão (`LEIS.md:139`). Fonte única (`GLOSSARIO.md:11`). Sem incidência funcional direta na cópia. Produção [nao verificado].
- **2634 — AVISO / R3–ESMERIL.** ESTRUTURA, contador órfão `app/folha/retrato_folha.py:1512–1519` lê `frescor_dos_retratos:1450`. Referências externas restritas aos testes (`test_frescor_do_retrato.py:122`, `test_e3_r3_c15_sem_banco.py:112,205`). Mesma causa e tratamento de 1732. Produção [nao verificado].
- **2636 — MEDIR / POS-20.** ESTRUTURA, `app/folha/retrato_folha.py:1330` aceita relógio ausente, `app/folha/export.py:1432–1439` resolve internamente. Clock Injection declarado em `LEIS.md:152`. Sonda somente leitura compara os resultados de `_dias_sem_decisao` com instante único e relógio cruzando a meia-noite, no universo das competências 12 e 11, contando colaboradores, dias, minutos e divergências exportadas. Produção [nao verificado].
- **1695 — AVISO / UI-FECHAMENTO.** ESTRUTURA de apresentação. Recorte já fornece hora da lavra e frescor (`app/folha/views_retrato.py:205–212`), PDF usa recorte (`:397–400`) e imprime hora da emissão (`app/relatorios/pdf_base.py:145,151`). Cabe aviso usando o carimbo existente. Fonte única `GLOSSARIO.md:11`. Se exigida medida, comparar `frescor_dos_retratos:1450` e `classificar_export:879` com linhas do retrato, competências 12 e 11, por causa do fechamento posterior à lavra. Produção [nao verificado].
- **1834 — MEDIR / fila registrada em BACKLOG:1834.** ESTRUTURA, empacotador duplicado (`app/pautas/management/commands/pauta_dia_em_aberto.py:46–61`), existe `partir_em_pautas` (`app/pautas/services.py:126–169`), escritor corta em `:208`. Origem no chamador. Sonda somente leitura aplica `passivo_da_competencia` (`app/ponto/services/dias_em_aberto.py:77–134`) e compara textos produzidos, perdas por classe/colaborador e minutos, competências 12 e 11. A medida de 17/12 em `BACKLOG.md:1833` encontrou 1.581 pautas, nenhuma com ≥490 caracteres, mas não satisfaz o recorte causal requerido.
- **2761 — MEDIR / registro congelado BACKLOG:2761.** ESTRUTURA, colisão de identidade por texto aceito em `app/pautas/views.py:72–82`, `app/pautas/services.py:176–208`, reconhecido por prefixo em `app/chamados/services/fabrica_da_celula.py:307–333`. Cabe reservar prefixo na porta humana, validação no escritor (`PLANO-PADROES.md:49`). Sonda somente leitura `_pautas_cadastro`, `pauta_cadastro_existente` e `contador_cadastro_sem_turno` (`:314,333,355`) por autoria humana/prefixo, todas pautas e colaboradores das competências 12 e 11. Dona ativa [nao verificado], pois a irmã está encerrada sem dona (`BACKLOG.md:2762`).
- **1783 — MEDIR / O280.** ESTRUTURA de alimentação, parcialmente resolvida. `eh_feriado` responde pelo conjunto injetado (`app/ponto/motor_calculo_v2.py:1076–1087`); marcos usam Identity Map (`app/escala/alimentacao.py:24–53`, `app/escala/models.py:1245–1280`). `regua_do_dia` ainda consulta sem janela (`app/ponto/calculador/periodo.py:510–517`). Cabe passar insumos já carregados. Sombra com `recalcular_fechamento_mes` (`app/ponto/services/fechamento.py:648`), `apurar_por_fatia:167` e `reler` (`periodo.py:537`), universo das competências 12 e 11, comparar queries por pilha e diferenças por colaborador/rubrica/minutos, exportadas somente leitura. O laudo de 16/10 (`BACKLOG.md:1783`) mede queries e declara equivalência de resultado, insuficiente para quantificar afetação causal integral.
- **1788 — AVISO / O280, docs-no-marco.** ESTRUTURA documental. Comentário em `app/ponto/calculador/periodo.py:663` cita offset obsoleto. Função atual `app/ponto/motor_calculo_v2.py:1950–1968`. Referência por símbolo declarada em `BACKLOG.md:1788`; L-106 em `LEIS.md:134`. Sem incidência de execução do comentário. Produção [nao verificado].

## 19/12 02:02 · sessao 49f5e845303a · - · - · origem=Ronald (tmux)

Todos os oito itens têm causa **ESTRUTURA** pelos sítios abaixo e pela classificação de `app/docs/LEIS.md:124`. Impacto em colaboradores, minutos por competência e exportações erradas permanece [nao verificado].

| BACKLOG | Resultado | Prova e destino |
|---|---|---|
| 2217 | Parcialmente curada | Carga externa em lote existe, mas `app/chamados/services/fio.py:485-491,571-572` ainda permite recarga em `app/chamados/services/explicador.py:164-166`. MEDIR, dona EXPLICADOR-EM-LOTE. Peça batch loading. |
| 1718 | Parcialmente curada | Escritor já consulta C6 em `app/ponto/services/veredito_celula.py:204-218`, cobrança em `app/chamados/services/cobranca.py:237-242`. Janela permanece generosa em `app/chamados/services/janela_colab.py:61-71`, raio-X possui confirmação opcional em `app/chamados/services/raiox.py:121-125`. MEDIR, dona VIVA-DELEGA-AO-JUIZ (`app/docs/BACKLOG.md:1715`). Peça SSOT. |
| 1370 | Parcialmente curada | Recusa tratada em `app/chamados/services/materializacao.py:1216-1223`, restauração em `app/chamados/models.py:3928-3935`, catálogo único em `app/chamados/models.py:3119`. Restam relógio próprio (`app/chamados/models.py:3976,4119`) e C6 duplicado (`app/chamados/reconciliador.py:403`, `app/chamados/models.py:3903`). MEDIR, dona O261-E-F2. Peças Clock Injection e escritor único. |
| 2590 | Escolha declarada | Pendência técnica pelo derivador (`app/chamados/services/materializacao.py:968-1009,2193-2211`). AVISO, exceção A17 expressamente vigente (`app/docs/PROMPTS.md:2034`). Dona FIO-E0-V4-E4-ESCRITORES, após E4d. Peça Expand-Contract. |
| 2591 | Escolha declarada | Recusa técnica por motivo e nota (`app/chamados/services/materializacao.py:1907-1952`). AVISO, exceção A18 expressamente vigente (`app/docs/PROMPTS.md:2034`). Mesma dona e peça de 2590. |
| 2572 | Critérios distintos | `app/chamados/services/fio.py:117` usa destino ou pai, `app/chamados/services/raiox.py:167-175` prefere destino vivo. MEDIR divergência efetiva de crédito, dona E4b-D2 conforme `app/docs/BACKLOG.md:2572`. Peça SSOT. |
| 2218 | Pendente | `app/docs/CORTES.md:634` exige admin em competência aberta. `app/chamados/services/tarefa_do_dia.py:193-194,409-415` conserva silêncio sem ação. MEDIR, dona E4C-F5-SILENCIO-ADMIN (`app/docs/BACKLOG.md:2218`). Peças máquina de estados e log imutável. |
| 2727 | Pendente | Prévia pela classe A e POST reclassificado não guardam exclusão da recusa anterior (`app/chamados/services/validacao.py:1144-1225,1382-1408`). MEDIR. Dona nominal LOTE-VALIDAR-VIRA-JOB encerrada em `app/docs/BACKLOG.md:2294`. Padrão específico [nao verificado]. |

Validação cadastral não resolve essas divergências de implementação, conforme os sítios de cada linha. As contagens históricas de perguntas e referências em `app/docs/BACKLOG.md:1718,2218,2727` não satisfazem a estratificação exigida em `app/docs/CORTES.md:724`.

Sondas e referências completas enviadas ao agente principal. Total sugerido de seis MEDIR e dois AVISO por exceção declarada (`app/docs/PROMPTS.md:2034`).

## 19/12 02:02 · sessao bc770617e105 · - · - · origem=Ronald (tmux)

9 dívidas examinadas, com provas e sondas encaminhadas ao agente principal.

- **2259:** reabertura atômica e dois escritores expressamente declarados, compartilhando a persistência. `app/chamados/models.py:1466–1468,3658–3666`, `app/chamados/services/fio.py:1093–1124`.
- **2587, 2589, 2677:** escolhas expressamente declaradas em `app/docs/PROMPTS.md:2034,2891`. Destino AVISO, sujeito à interpretação do requisito de medida.
- **2276, 2566, 2737, 2763, 2216:** MEDIR. Evidência estrutural atual nos respectivos sítios do código, impacto financeiro [nao verificado].
- **2737 e 2763:** consolidar a sonda de células passadas sem turno, distinguindo carimbo sem lastro e ausência de pauta. `app/chamados/services/fabrica_da_celula.py:203–211,333–367`, `app/chamados/services/relavra_via.py:171–188`.

Nenhuma medida histórica fornecida para estes nove itens demonstra integralmente a estratificação exigida em `app/docs/CORTES.md:724`.

## 19/12 02:02 · sessao 6ea1ee207caa · - · - · origem=Ronald (tmux)

As nove dívidas são ESTRUTURA nos sítios examinados. A exceção é o passivo de origem das férias, cujo cadastro sem vínculo segue para o DP, conforme `app/ponto/services/ausencia.py:1699–1705`.

- **2747 + 2754** — mesma causa na agregação de alarmes. Dona PLACAR-A5-RC2-SEM-ALARME. AVISO operacional.
- **2774** — relógio da sombra duplicado. AVISO operacional. Dona RELOGIO-FORA-DA-BORDA.
- **2210** — três entradas de quarentena persistem. AVISO operacional, dona própria.
- **2679** — dois interpretadores de argumentos. AVISO operacional, dona própria.
- **2283** — selo aceita congelamento por arquivo. AVISO operacional, dona ESMERIL-V2.
- **1835** — exceção restrita ainda ausente do selo. AVISO operacional, dona própria.
- **2478** — obrigação de medida por pouso permanece. AVISO operacional, dona própria. [nao verificado]
- **2676** — inconsistência documental, sem mudança de execução. AVISO, dona PARCIAL-BORDA-SEMIABERTA.
- **2811** — concorrência e tratamento de ValidationError já curados. Confirmação herdada e falta de trilha persistem. MEDIR, dona F-346. `app/ferias/services.py:636–658,711–748`, `app/ferias/views.py:741–757`.

Colaboradores, minutos e competências exportadas erradas [nao verificado] para todas. As sondas e referências individuais foram transmitidas ao agente principal.

## 19/12 02:02 · sessao 6c029ba74eb9 · - · - · origem=Ronald (tmux)

Nove dívidas examinadas e encaminhadas ao agente principal com os sítios atuais, classificação causal, peças existentes, donas e sondas propostas. Nenhum arquivo alterado.

Os números históricos de BACKLOG:1825 medem o ato completo. A atribuição causal da relavratura permanece [nao verificado], conforme o retorno condicionado ao plantio em `app/chamados/services/passivo_validado.py:521-556`.

A unidade mista do placar já está declarada em `app/chamados/management/commands/disparar_perguntas_competencia.py:212-216`. O rótulo pode ser corrigido diretamente em `bin/placar_code.sh:382-384`.

_4705 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
