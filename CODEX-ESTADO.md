# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 17:52** · publicado em **22/12/2026 17:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 17:52 · sessao 5ad95cc77ee0 · TELA-DO-COLAB-NAVEGADOR-V2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: corrigir o retorno do primeiro acesso quando a conclusão falha | onde: app/templates/core/onboarding.html:324

## 1. Cumprimento do aval

| Item | Código conferido | Teste | [nao verificado]
|---|---|---|
| (1) Retirar Confirmar Batidas | `app/templates/core/dashboard_colaborador_v2.html:53-65`, `app/templates/core/dashboard_colaborador.html:109-121` | `app/core/tests/test_tela_do_colab_navegador.py:35-55` |
| (2) Travar resposta e liberar no histórico | `app/templates/chamados/meu_atendimento.html:505-542` | `app/core/tests/test_tela_do_colab_navegador_chromium.py:93-206` |
| (3) Retornar ao Bater ponto | Atendido no caminho de sucesso. Falha no caminho de erro descrita abaixo. `app/ponto/views.py:263-265`, `app/core/views.py:444-465`, `app/templates/core/onboarding.html:125-129,324-328` | `app/core/tests/test_tela_do_colab_navegador.py:57-94`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:245-305` |
| (4) RED e VERDE | Asserções presentes para os quatro comportamentos. `app/core/tests/test_tela_do_colab_navegador.py:35-94`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:192-243,299-305` | Execução antes e depois [nao verificado]. |

A confirmação legítima continua disponível no Meu Atendimento, pela consulta dos lotes pendentes e pelos formulários de confirmação e recusa. `app/chamados/views.py:656-659`, `app/templates/chamados/meu_atendimento.html:6-32`

**PROIBIDOS.** O diff fornecido é compatível com a preservação das seguintes portas.

- Câmera, selfie e GPS. `app/templates/core/onboarding.html:160,226,274`
- Service worker e envio da batida. `app/static/sw.js:33-36`, `app/static/pwa.js:153`, `app/templates/ponto/bater_ponto_v2.html:366`
- Escritor da resposta. `app/chamados/views.py:1318`, `app/chamados/services/disputa_emissao.py:1733-1740`
- Permissão da supervisão. `app/chamados/views_regularizacao.py:19-30`

A cópia não contém metadados Git. A comparação independente entre os dois hashes e a integridade integral do diff ficam [nao verificado].

## 2. Outra tela com o link de 404

Para o colaborador comum, a outra ocorrência no fio exige previamente perfil de gestor. A tela de edição também exige a guarda da supervisão. `app/templates/chamados/fio_colaborador.html:19`, `app/chamados/views.py:38-41,693-699`, `app/chamados/views_regularizacao.py:64-68`

**FILA 1 — Defeito anterior à obra.** Um gestor com competência exclusivamente de DP consegue abrir o fio e encontra o link que pode devolver 404 por falta de competência de supervisão. Produtor real identificado no fio. Sua preservação está expressamente contemplada no aval. `app/templates/chamados/fio_colaborador.html:19`, `app/chamados/views.py:696-698`, `app/chamados/utils.py:52-65`, `app/chamados/views_regularizacao.py:19-30`

## 3. Caminhos da trava

| Caminho | Resultado por leitura |
|---|---|
| Submit nativo | Trava no listener do formulário. `app/templates/chamados/meu_atendimento.html:527-529` |
| `requestSubmit()` | Chega ao mesmo listener após as confirmações. `app/templates/chamados/meu_atendimento.html:269,494,527-529` |
| `f.submit()` | Passa pela função substituída, que impede a segunda chamada. `app/templates/chamados/meu_atendimento.html:530-538` |
| Diálogo de escape | O primeiro submit é cancelado. O aceite chama `f.submit()`. `app/templates/core/_dialogo.html:240-243` |
| Hora por extenso | Interceptação na captura, antes da trava. `app/templates/chamados/meu_atendimento.html:254-271` |
| Hora implausível | Duas confirmações antes da submissão definitiva. `app/templates/chamados/meu_atendimento.html:477-497` |

A validação nativa anterior ao evento submit e o cancelamento das confirmações deixam o botão habilitado. O caminho programático que lança exceção libera a trava pelo `catch`. `app/templates/chamados/meu_atendimento.html:266-271,487-497,527-538`

**FILA 2 — Recuperação incompleta da trava.** Se o navegador interromper a navegação mantendo o documento atual, ou um listener posterior cancelar o evento, a trava permanece. O código libera apenas por exceção síncrona de `f.submit()` ou pelo tratamento de `pageshow`. O formulário nativo é o produtor real. Uma ocorrência concreta desses cancelamentos no aparelho está [nao verificado]. `app/templates/chamados/meu_atendimento.html:511-542`

Uma resposta CSRF 403 possui página de erro própria para navegação, com saída para a tela inicial. O comportamento após erro de rede e retorno pelo histórico depende do navegador. `app/core/views.py:1220-1230`, `app/templates/core/csrf_failure.html:22`

**FILA 3 — Limite anterior à obra.** A trava é individual por formulário. Uma pergunta de hora pode oferecer o formulário principal e vários formulários de escape, todos com o mesmo destino. Enviar por formulários diferentes continua possível enquanto o documento permanece aberto. A mesma resposta repetida pelo mesmo botão fica protegida. `app/templates/chamados/partials/_card_atendimento.html:80,169-179`, `app/templates/chamados/meu_atendimento.html:505-516`

## 4. Conteúdo do POST e Safari

Os botões afetados não possuem `name` nem `value`. Os campos `resposta`, `resposta_tocou` e CSRF são elementos separados. A trava altera somente `disabled` e o texto do botão. Por leitura, o escritor continua recebendo os campos que consome. `app/templates/chamados/partials/_card_atendimento.html:80-85,115,140-165,174-178`, `app/templates/chamados/meu_atendimento.html:511-516`, `app/chamados/views.py:1299-1318`

A sonda Chromium verifica a serialização de `resposta` durante `formdata`, incluindo o caminho programático. `app/core/tests/test_tela_do_colab_navegador_chromium.py:127-133,192-205`

O envio efetivo no Safari do iPhone, com o botão desabilitado durante o submit, somente fica comprovado pelo smoke no aparelho. [nao verificado]

## 5. Histórico e recarga

- **BFCache.** Com `persisted=true`, a trava é liberada, o texto original retorna e os dois marcadores são removidos. As próximas confirmações voltam a ser exigidas. `app/templates/chamados/meu_atendimento.html:260,479,519-542`
- **Página recarregada.** O HTML nasce com botão habilitado, inclusive para corrigir resposta anterior. `app/templates/chamados/partials/_card_atendimento.html:165-178`
- **Primeiro `pageshow`.** Durante um envio em curso, `persisted=false` preserva a trava. `app/templates/chamados/meu_atendimento.html:539-542`

**FILA 4 — Limitação anterior à obra sem JavaScript.** As abas Pendências e Solicitações nascem ocultas e dependem do script para aparecer. Além disso, a resposta de hora exige o marcador de interação produzido pelo JavaScript. A ausência total de script continua impedindo o uso normal dessas portas. `app/templates/chamados/meu_atendimento.html:65-72,116,133,340-346`, `app/chamados/views.py:1308-1313`

## 6. Destino do primeiro acesso

Considerando o valor já recebido em `request.GET`:

| Destino | Resultado |
|---|---|
| Ausente | `/`. `app/core/respostas.py:80-95` |
| Externo | Recusado pela validação de host. `app/core/respostas.py:64-70,89-92` |
| `//externo.invalid/` | Recusado. `app/core/respostas.py:54-61` |
| `/%2fexterno.invalid/` | Recusado após decodificação. `app/core/respostas.py:54-61` |
| Duplamente codificado | A função decodifica uma vez. Pode aceitar o caminho ainda codificado. Interpretação final pelo navegador [nao verificado]. `app/core/respostas.py:54-63` |
| `javascript:` | Recusado. `app/core/respostas.py:62-70` |
| Muito longo | A função não estabelece limite de comprimento. Limites do proxy e navegador [nao verificado]. `app/core/respostas.py:51-70,80-95` |

**BLOQUEIA 1 — Regresso ao primeiro acesso após falha na conclusão normal.**

Produtor real e sequência demonstrada pelo código:

1. Bater ponto encaminha o colaborador incompleto ao onboarding com `next`. `app/ponto/views.py:263-265`
2. Após o aceite dos termos, a conclusão faz outro `fetch` e ignora seu status HTTP. `app/templates/core/onboarding.html:318-326`
3. Se esse POST receber 403 ou 500 antes da gravação, o JavaScript ainda apresenta a última etapa e navega para Bater ponto. `app/templates/core/onboarding.html:327-328`
4. Como `onboarding_completo` continua falso, Bater ponto encaminha novamente ao primeiro acesso. `app/core/views.py:487-488`, `app/ponto/views.py:264-265`

A falsa indicação de sucesso já existia na base. O retorno imediato ao primeiro acesso é introduzido pelo diff fornecido. Trata-se de um ciclo repetível pelo colaborador, cujo caminho real exige corrigir a conclusão normal antes do próximo envio. `app/templates/core/onboarding.html:324-328`, `app/ponto/views.py:264-265`

**FILA 5 — Destino local mais amplo que o necessário.** O juiz existente admite outros caminhos internos e URLs absolutas do próprio host. Por exemplo, `next=/logout/` pode terminar na porta que encerra a sessão. Os produtores de tela encontrados encaminham exclusivamente as rotas de bater ponto ou abrem o onboarding sem `next`. Um produtor de tela que forneça outro destino está [nao verificado]. `app/core/respostas.py:62-70`, `app/core/views.py:79-84,444-447`, `app/ponto/views.py:265`, `app/templates/core/dashboard_colaborador_v2.html:120`

## 7. Configurar depois

| Resultado da requisição | Comportamento |
|---|---|
| HTTP 2xx | Navega para o destino validado. |
| HTTP de erro | Recarrega o onboarding. |
| Erro de rede | Recarrega o onboarding. |

`app/templates/core/onboarding.html:125-129`

Se a gravação ocorreu antes da perda da resposta, a recarga encontra o onboarding completo e redireciona ao destino. Se continua incompleto, renderiza novamente o cadastro. `app/core/views.py:446-465,487-488`

## 8. Outros leitores e produtores

- As duas rotas compartilham a mesma view. `app/ponto/urls.py:11-12`
- A regularização de retorno possui duas saídas para Bater ponto, que passam pela nova regra. `app/ponto/views.py:3416-3419,3458-3460`
- O comunicado de ciência continua podendo interceptar a chegada ao ponto depois do onboarding. `app/ponto/views.py:272-276`
- O middleware de plataforma pode devolver 403 antes da view. O perfil de configuração `prod` retira esse middleware. `app/core/middleware.py:253-288`, `app/config/settings/prod.py:40-46`
- O app instalado usa o dashboard como endereço inicial. A API de batida possui porta própria. `app/static/manifest.json:5-6`, `app/api/urls.py:67`
- A WebView carimbada preserva seu modo pela sessão ou cookie. O fallback exclusivamente por `?app=1` perde o parâmetro porque o novo redirecionamento guarda `request.path`. A perda do parâmetro já acontecia no redirecionamento da base. `app/core/utils.py:45-75`, `app/ponto/views.py:265`

## 9. Formulário sem botão

**FILA 6 — Fragilidade da inicialização.** Um formulário marcado sem botão produz `null` na consulta e lança exceção ao ler `textContent`, interrompendo a instalação nos formulários seguintes. Um formulário inserido após a inicialização também fica sem trava. `app/templates/chamados/meu_atendimento.html:505-509`

Os dois produtores atuais do atributo possuem botão incondicional. Um produtor real de formulário marcado sem botão ou inserido dinamicamente está [nao verificado]. `app/templates/chamados/partials/_card_atendimento.html:80,165-178`

## 10. Qualidade dos testes [nao verificado]

**FILA 7 — Limites das provas automatizadas.**

- O teste Django congela o relógio na data do caso de origem e realiza requisições às views. A casca clássica é renderizada diretamente. `app/core/tests/test_tela_do_colab_navegador.py:13,35-69`
- A sonda Chromium usa os templates reais do cartão e diálogo, mas substitui a casca por HTML mínimo, altera o destino para `about:blank` e conta serializações. A chegada ao escritor real e a gravação de uma única resposta permanecem [nao verificado]. `app/core/tests/test_tela_do_colab_navegador_chromium.py:77-91,127-133`
- O teste de histórico dispara `pageshow` sintético. O teste de recarga e script ausente troca documentos em um iframe e abre artificialmente a aba oculta. `app/core/tests/test_tela_do_colab_navegador_chromium.py:161-168,208-243`
- O teste das duas conclusões simula exclusivamente respostas de sucesso. A regressão do BLOQUEIA 1 passa despercebida. `app/core/tests/test_tela_do_colab_navegador_chromium.py:269-305`

RED executado, VERDE executado, mutantes executados, deploy e smoke Safari/computador [nao verificado]. [nao verificado]

**Próxima volta:** corrigir a conclusão normal para respeitar a resposta do servidor antes de declarar sucesso e navegar. Acrescentar a prova de erro HTTP com onboarding ainda incompleto. `app/templates/core/onboarding.html:324-328`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:282-305`

## 22/12 17:49 · sessao 1e973024d1f8 · PORTA-MEDE-A-QUE-VAI-SAIR · censo · origem=Code

RESUMO: recomendo C, gravar pela autoridade existente a conta que o TXT efetivamente leva, com retenção individual pelas testemunhas reais | proximo: conferir o desenho e avalizar a fatia | onde: app/folha/views.py:203-260, app/ponto/services/fechamento.py:654

O aval confere com a ordem de leitura registrada em `app/docs/CORTES.md:1232-1240` e `app/docs/RELATO.md:16`. Entrego o dossiê no chat, conforme a instrução expressa de somente leitura.

## CASOS:

Dados das sondas fornecidas. As previsões dos candidatos decorrem dos caminhos de leitura e escrita em `app/folha/porta_export.py:693-780` e `app/folha/views.py:179-260`. Confirmação independente em produção [nao verificado].

| Competência | Empresa | Último valor / contador | A — regravar na medida | B — alarme | C — gravar na emissão |
|---|---|---|---|---|---|
| 09/2026 | 1 | Sem TXT, sem carimbo | Excluir do alcance desta obra | Sem efeito sobre o histórico | Excluir do alcance desta obra |
| 09/2026 | 2, 3, 4 | TXT vigente, sem carimbo | Respeitar guarda | Respeitar guarda | Respeitar guarda |
| 10/2026 | 1, 2, 3 | Sem TXT, sem carimbo | Pode regravar mensal antigo ao medir | Medição sem escrita financeira | Escrita se houver emissão expressa |
| 10/2026 | 4 | 12 / 6, de 22/11 | Regrava os nomes encontrados numa medida nova | Retira a defasagem da recusa | Atualiza os elegíveis da emissão |
| 11/2026 | 1–4 | 0 / 0, de 22/12 | Nenhuma cura pelo contador | Nenhuma defasagem a alarmar | Consolida a conta da emissão |
| 12/2026 | 1–4 | 0 / 0, de 21/12 | Nova medida necessária | Nova medida necessária | Nova medida necessária |
| 01/2027 | 1 | Sem carimbo | Medição pendente | Medição pendente | Medição pendente |
| 01/2027 | 2 | 6 / 6 | Regrava e mede novamente | Libera a parcela referente à defasagem | Emite com a conta atual e consolida o gravado |
| 01/2027 | 3, 4 | 5 / 5 cada | Idem | Idem | Idem |

**O caso vivo é janeiro.** Os números 6, 5 e 5 são resultados de um contador de competência executado em momentos distintos. Somá-los como 16 pessoas seria incorreto. O selo conserva o maior resultado de cada competência. `app/folha/porta_export.py:770-780`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:292-304`.

**Novembro já tem a cura pontual.** Seis pessoas regravadas às 17:30, zero divergentes entre 326 elegíveis. Ainda existem 163 dias em aberto, em 56 pessoas, segundo o anexo 4. A confirmação está em `app/docs/CORTES.md:421`. A identidade dos divergentes de janeiro [nao verificado].

**Outubro merece atenção específica.** O carimbo de 12 falhas contém somente seis na parcela `cartao_x_txt`, com as cinco outras parcelas informadas como zero. Existe tratamento para carimbo antigo que incluía HE na soma, porém essa causa no carimbo em questão está [nao verificado]. `app/folha/porta_export.py:1356-1364`.

## INVARIANTE:

1. A conta emitida, a classificação dos elegíveis e as linhas montadas devem usar a mesma derivação. `app/folha/views.py:203-260`.
2. O primeiro TXT estabelece uma fotografia que precisa ser recuperável. A correção posterior pode mudar a conta da pessoa, preservando o arquivo anterior e produzindo aviso ao DP. `app/docs/LEIS.md:160-161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-43`.
3. O gravado mensal e a lavratura diária precisam ter procedência coerente. A L-095 exige autoridade única do dinheiro. `app/docs/LEIS.md:115`.
4. Carimbo, resultado da tentativa e veredito do selo devem concordar. Medição ausente ou incompleta continua sendo falha. `app/folha/porta_export.py:1237-1284`.
5. A guarda de setembro deve ser respeitada. A existência de TXT é avaliada por empresa e competência. `app/ponto/services/fechamento.py:779-814`, `app/docs/LEIS.md:161`.

## SITIOS:

### O achado decisivo

Já existem três números com significados distintos.

| Número | Autoridade |
|---|---|
| Conta atual entregue ao montador do TXT | `app/folha/views.py:203-208` |
| Mensal persistido | `app/ponto/services/fechamento.py:1398-1448` |
| Conteúdo efetivamente entregue e seu hash | `app/folha/models.py:174-185` |

A aprovação em lote altera `status`, `aprovado_por` e `aprovado_em`. Os valores financeiros da linha permanecem aqueles da última lavratura. Portanto, retirar somente o bloqueio permite aprovar um gravado anterior ao número enviado no arquivo. `app/folha/views.py:235-243`, `app/ponto/services/fechamento.py:1635-1646`.

### A — regravar durante a medida

- `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50-76` fornece a lista de IDs e diferenças.
- `app/folha/porta_export.py:693-718` seria o ponto de chamada da cura e da nova medição.
- `app/ponto/services/fechamento.py:654-684` é o escritor a reutilizar.
- `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:292-304` exige cuidado com a execução compartilhada por competência.

A trava atual da medição é advisory lock por empresa e competência. O contador percorre empresas ativas da competência inteira. A trava existente, isoladamente, permite que duas medições de empresas diferentes tentem regravar a mesma pessoa. `app/folha/porta_export.py:949-1005`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50-70`.

### B — contador como alarme

- `app/folha/porta_export.py:713-780`, `:793-806`, `:1237-1255` concentram a composição da falha, o carimbo e o resultado.
- `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:336-399` precisa acompanhar a mudança do significado da parcela impeditiva.
- `app/folha/porta_export.py:1367-1462` é a autoridade da liberação consumida pela tela e pelo POST.

O contador pode continuar publicando diferenças úteis para Code. O defeito restante é financeiro e documental no momento da emissão, conforme o achado sobre `aprovar_lote`.

### C — gravar a conta da emissão

- `app/folha/views.py:162-317` concentra a entrega, classificação, aprovação, montagem, validação e registro do arquivo.
- `app/ponto/services/fechamento.py:654-684`, `:1385-1576` contém a derivação e persistência que precisam compartilhar o resultado do mesmo ato.
- `app/folha/export.py:802-853`, `:879-967` concentra montagem e classificação.
- `app/folha/fora_da_folha.py:129-151` e `app/folha/views.py:395-447` alimentam a lista visível.
- `app/folha/services/vigia_txt.py:207-244` confere posteriormente a fotografia contra o gravado.

O objeto destacado retornado pela leitura contém o mensal calculado. A persistência completa exige também os insumos da lavratura diária presentes no escritor. `app/ponto/services/fechamento.py:662-684`, `:1463-1546`.

## CONTRA-EXEMPLOS:

**A.** A empresa 4 pede a conferência de janeiro. O contador atravessa outras empresas e encontra pessoas pertencentes à empresa 2. Regravar a lista inteira transforma uma medição da empresa 4 em escrita financeira sobre outras empresas. Restringir a escrita à empresa 4 deixa as divergências externas continuarem recusando sua porta. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50-76`, `app/folha/porta_export.py:770-780`.

**B.** Considere o estado de novembro às 15:44, antes da cura das seis pessoas. A conta atual de col43 e col924 excedia o gravado em HE100. Com B, o arquivo pode sair com a conta atual enquanto a aprovação carimba o número anterior. Uma correção posterior pode então produzir uma Pauta DP cujo lado chamado pago parte desse gravado anterior. `app/docs/RELATO.md:14`, `app/folha/views.py:235-260`, `app/chamados/services/passivo_validado.py:189-215`.

**C.** Uma implementação direta que grave antes da validação do layout pode atualizar o dinheiro e depois retornar a resposta de erro sem gerar arquivo. Hoje a aprovação antecede essa validação, e os retornos de recusa são normais dentro do `atomic`. A escrita financeira precisa ser subordinada ao sucesso integral da entrega. `app/folha/views.py:235-278`.

Outro caso concreto de C é a falha do oráculo. O escritor admite sua falha como aditiva no caminho habitual. A emissão que promete consolidar toda a lavratura precisa tratar essa condição explicitamente. `app/ponto/services/fechamento.py:1547-1565`.

## ACEITE:

Proposta de prova para a construção futura, fundamentada nos testes existentes. [nao verificado]

| Prova | Resultado exigido | Teste de partida | [nao verificado]
|---|---|---|
| Gravado atrasado em janeiro | TXT sai com os elegíveis, apesar do alarme | `app/folha/tests/test_porta_do_export.py:59` |
| Primeira entrega | Rubricas emitidas conferem com o gravado da pessoa | `app/ponto/tests/test_o48_fechamento_lido.py:129` |
| Divergência real em uma pessoa | Pessoa aparece pelo nome e os demais elegíveis saem | `app/folha/tests/test_he_retem_so_o_colab.py:172-221` |
| Aprovação | Carimbo sobre a conta consolidada, respeitando as travas vigentes | `app/folha/tests/test_o48_passo3_ranking_le_online.py:132` |
| Falha no meio da emissão | Zero arquivo novo e zero alteração financeira parcial | `app/ponto/tests/test_dia_pago_soma.py`, `app/folha/views.py:257-300` |
| Correção depois do TXT | Pauta DP contém os dois números corretos | `app/ponto/tests/test_razao_sobra_fechamento.py:162-183` |
| Carimbo antigo ou medida incompleta | Veredito coerente e justificativa preservada | `app/folha/tests/test_porta_sem_beco_item2.py:101-138` |
| Setembro protegido | Hash do acervo anterior e registros financeiros iguais | `app/ponto/services/fechamento.py:779-814` |

**Medida de tempo.** A porta inteira levou 373 segundos na empresa 3 e 210 segundos na empresa 4, segundo o dado fornecido. A repetição integral em A acrescentaria aproximadamente outra duração dessa ordem, caso se repetisse o custo observado. O custo incremental efetivo [nao verificado].

O clique tem uma restrição já documentada de 30 segundos. C precisa aproveitar a derivação que já realiza e medir separadamente a persistência, a espera das travas e o tempo total. `app/folha/porta_export.py:1448-1454`.

## TABELA:

### Candidato × consumidor

As células descrevem o efeito previsto de cada desenho. Nenhum candidato foi executado.

| Consumidor | A | B | C |
|---|---|---|---|
| **Pauta DP**, DINHEIRO item 2 | Usa o gravado da última medida. Pode atrasar entre medida e emissão. | Pode usar número anterior ao TXT. | Primeira correção parte da conta consolidada na emissão. |
| **Aprovar em lote** | Carimba o mensal regravado pelo job, sujeito a alterações posteriores. | Carimba o mensal que já existia. | Carimba a conta consolidada, respeitando `travas_aprovacao`. |
| **Vigia do TXT vigente** | Pode detectar diferença ocorrida após a medida. | Pode alarmar logo após a geração. | Deve conferir a fotografia recém-entregue com o mesmo universo consolidado. |
| **Veredito do selo** | Conserva a soma atual após nova medição. | Exige revisão da composição impeditiva. | Exige revisão da composição impeditiva e prova da escrita. |
| **PODE-EMITIR** | Espera regravação e medida verde. | Pode liberar com gravado atrasado. | Libera a emissão cuja conta pode ser consolidada integralmente. | [nao verificado]
| **Recusa crítica do ESTADO** | Continua registrando tentativas divergentes. | Defasagem isolada deixa de provocar recusa crítica. | Registra falha efetiva de medida ou entrega, preservando a evidência das retenções. |
| **Carimbo** | Conserva o contador atual após a cura. | Separa alarme de falha impeditiva. | Registra a evidência da emissão e a defasagem encontrada. |
| **Placar** | Continua indicando a diferença residual. | Continua indicando a defasagem. | Mostra a diferença antes da emissão e o resultado posterior. |
| **Gate de cobrança** | Item 3 continua exigindo zero. | Continua vermelho enquanto houver defasagem. | Pode continuar vermelho por pessoas fora da emissão ou por outra empresa. |
| **Alcance** | Competência inteira, salvo recorte explícito. | Leitura da competência inteira. | Escrita circunscrita à empresa e competência do clique. |
| **Escritor** | Executado durante o job de medição. | Sem escrita financeira adicional. | Executado como parte da entrega humana. |

Autoridades da tabela:

- Aviso DP e aprovação, `app/ponto/services/fechamento.py:619-629`, `:1635-1646`, `app/chamados/services/passivo_validado.py:168-215`.
- Vigia, `app/folha/export.py:743-795`, `app/folha/services/vigia_txt.py:231-244`. O coletor está encadeado em `app/config/crons.py:1734-1776`.
- Selo e PODE-EMITIR, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:373-399`, `app/docs/RELATO.md:21-24`, `app/docs/CORTES.md:1216`.
- Recusa crítica, `app/folha/porta_export.py:1073-1084`, `:1257-1284`, `bin/recusa_estado.py:60-75`.
- Placar e cobrança, `bin/placar_code.sh:330-332`, `app/core/gate_cobranca.py:76-77`.

**O gate de cobrança ainda tem a função e os testes.** A busca na cópia encontrou o comentário que remete a `bin/gate_cobranca.sh`, porém nenhum coletor correspondente vivo. Execução atual do gate [nao verificado]. `app/core/gate_cobranca.py:95-96`, `app/core/tests/test_gate_cobranca.py:69-75`.

### O que o escritor leva junto

| Componente | Evidência |
|---|---|
| Mensal, campos derivados e carimbo `derivado_em` | `app/ponto/services/fechamento.py:1398-1448` |
| `DiaPago` versão motor, régua por dia e evento de origem | `app/ponto/services/fechamento.py:1463-1500` |
| `DiaPago` versão oráculo | `app/ponto/services/fechamento.py:1527-1546` |
| Substituição das linhas diárias da versão lavrada | `app/ponto/services/dia_pago.py:367-395` |
| Pauta DP automática quando o escopo já tem TXT e sofre movimento | `app/ponto/services/fechamento.py:1200-1208`, `:1561-1572` |

Na competência aberta, a projeção recebe `derivado_em` e o dia pago registra a origem da lavratura. A pauta automática do caminho exportado depende de `_exportadas`. A trilha adicional da emissão já existe sob `export_txt`, ligada ao arquivo registrado. `app/ponto/services/fechamento.py:1398-1448`, `:1493-1500`, `app/folha/views.py:282-301`.

O escritor usa tanto `save()` quanto `update()`. A lista completa dos efeitos indiretos por sinais e respectivos consumidores [nao verificado]. `app/ponto/services/fechamento.py:1399-1419`.

### Travas e falha parcial

- **A:** a medição pode falhar depois que colaboradores anteriores já foram regravados, pois o escritor usa transação por colaborador. `app/ponto/services/fechamento.py:1114-1120`, `:1573-1580`.
- **B:** conserva o fluxo de medição em segundo plano, com a composição do resultado alterada. `app/folha/porta_export.py:1257-1284`, `:1448-1462`.
- **C:** deve aproveitar a trava Empresa → Colaborador já existente, envolver mensal, dia pago, aprovação e registro do TXT no mesmo compromisso transacional e propagar as falhas. A trava de entrega está no clique, mas a sua cobertura sobre todos os escritores concorrentes em competências abertas ainda precisa ser provada. `app/folha/export.py:599-620`, `app/folha/views.py:162-175`, `app/ponto/services/fechamento.py:682`, `:1573-1578`.

## RECOMENDADO:

**C. Consolidar a conta da primeira emissão pelo escritor existente.**

A sustentação está na L-113, na L-095 e no DINHEIRO item 3. A folha é online, o TXT é fotografia e o dinheiro possui autoridade de lavratura. `app/docs/LEIS.md:115`, `:160-161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-43`.

O desenho tem cinco condições.

1. A comparação atual entre conta e gravado continua servindo como alarme de projeção atrasada.
2. A classificação recebe a conta atual e as testemunhas reais referentes à empresa e competência que serão emitidas.
3. O escritor persiste a derivação usada pelos elegíveis, incluindo sua lavratura diária. O montador usa o mesmo resultado.
4. A aprovação segue os critérios existentes, com os turnos abertos da lavratura consolidada.
5. A validação do arquivo, a escrita financeira, a aprovação e o registro da entrega têm sucesso conjunto.

Essas condições decorrem de `app/relatorios/cartao_pela_celula.py:244-268`, `app/folha/export.py:879-967`, `app/folha/views.py:203-301` e `app/ponto/services/fechamento.py:1385-1576`.

### O nome de quem diverge

A lista já existe em dois lugares.

- O comando guarda `fora[colab.pk] = dif`. A opção `--ids` imprime o colaborador, a rubrica e os dois números. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:23`, `:68-76`.
- As testemunhas próprias guardam listas com ID, campo, valores e, quando aplicável, dia. `app/folha/porta_export.py:554-591`.

A porta atualmente extrai apenas o escalar do comando. A apresentação pode aproveitar os IDs das evidências e os nomes que `classificar_export` já retorna para a prévia. `app/folha/porta_export.py:693-698`, `app/folha/export.py:953-967`, `app/folha/views.py:432-447`.

### O que passa a ser divergência real

Para o TXT, a divergência real é a contradição entre a conta destinada à emissão e uma testemunha pertinente àquela pessoa.

- Tela × PDF.
- Topo × soma da coluna.
- Colaborador ainda dependente do builder.
- Minuto ocupado em duas rubricas.
- Diferença efetiva entre a rubrica do cartão e a rubrica destinada ao arquivo.

Essas perguntas já possuem implementação em `app/folha/porta_export.py:532-591` e `app/relatorios/cartao_pela_celula.py:244-268`. A chave histórica `calendario_x_espelho` permanece vazia por migração do leitor para a lavratura. `app/folha/porta_export.py:635-648`.

A comparação monetária preserva as tolerâncias existentes e a composição da rubrica 8069. O segundo lado precisa corresponder à conta destinada à emissão. Comparar duas vezes o mesmo objeto, sem preservar as testemunhas independentes, produziria zero por construção. `app/relatorios/cartao_pela_celula.py:210-268`.

A classificação continua sendo a autoridade que decide a entrada e publica os motivos. Já existe o precedente de HE retida individualmente. O mesmo mecanismo de lista deve receber a evidência estrutural individual, mediante emenda do corte. `app/folha/export.py:879-894`, `:1100-1153`.

### Carimbo e selo no desenho C

Proponho conservar duas informações no próprio resultado da medição.

- `cartao_x_txt`, com o significado diagnóstico atual de diferença entre conta e projeção.
- `falhas`, com significado impeditivo referente ao universo que efetivamente será publicado. [nao verificado]

A identidade `falhas = proprias + competencia` continua obrigatória. A igualdade atual entre `falhas_da_competencia` e o contador diagnóstico precisa ser emendada, porque a diferença de projeção de outra empresa deixa de ser impeditiva. O selo e a porta precisam ler a mesma composição nova. `app/folha/porta_export.py:713-780`, `:1237-1255`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:373-399`.

Os carimbos antigos conservam seu significado original. Uma medição nova, identificada inequivocamente como tal, publica o resultado com a nova composição. Existe precedente de reconhecimento de composição antiga em `app/folha/porta_export.py:1356-1405`.

### Limite da garantia ao DP

C resolve a igualdade no instante da primeira entrega. Depois dela, uma correção autorizada pode alterar o gravado. A Pauta DP automática compara o gravado imediatamente anterior com o posterior, enquanto o vigia continua comparando contra o arquivo vigente. A segunda correção, antes de uma reexportação, já pode ter como lado anterior o gravado da primeira correção. Essa distinção existe hoje. `app/ponto/services/fechamento.py:619-629`, `app/chamados/services/passivo_validado.py:189-215`, `app/folha/export.py:743-795`.

**A** compromete a medição com escrita de competência inteira e ainda deixa uma distância temporal até o clique. **B** preserva a possibilidade de aprovação de número atrasado. C enfrenta diretamente o defeito no momento em que ele se torna relevante para os consumidores. `app/folha/porta_export.py:693-780`, `app/folha/views.py:235-260`.

## EMENDA:

| Corte | A | B | C recomendado |
|---|---|---|---|
| **O1 COERENCIA-PORTAO, item 4** | Conserva a recusa global após tentar curar. | Altera o significado de `cartao_x_txt > 0`. | A recusa estrutural passa a reter a pessoa identificada; falha de medição continua impedindo em

[truncado em 20000 de 26277 caracteres]

## 22/12 17:47 · sessao 10ab76f170e4 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: confirmar o bloqueio pela sessao conforme x_3 | onde: app/chamados/services/fio.py:480

## 1. Bloqueios da volta anterior

| Achado | Veredito nesta volta |
|---|---|
| B1 — Troca entre hora e folga | **Corrigido.** A intenção do formulário é comparada com a resposta relida sob trava. `app/chamados/services/fio.py:986,997-1009` |
| B2 — Pergunta morta decide o dia | **Corrigido na escrita pelo modal.** Permanece uma divergência entre oferta e execução, descrita abaixo. `app/chamados/services/fio.py:433-443,480-494,1002-1003` |
| B3 — Publicação ou tranca concorrente | **FILA.** A última volta restringe a entrada e conserva a fronteira de escrita. `app/chamados/services/fio.py:986-1009` |
| B4 — Folga preexistente sob férias | **FILA.** Continua o desvio de `checar_declaracao` quando `ja_folga=True`. `app/chamados/services/validacao.py:591,615,631` |
| B5 — Cartões vizinhos desatualizados | **Corrigido.** O detalhe perde o aceite coletivo e o modal atualiza o fio completo. `app/chamados/templatetags/chamados_tags.py:314`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:866-870` |

### B6 — BLOQUEIA. O modal pode oferecer aceite de folga que o próprio POST recusa

**Produtor real:** a aprovação do fechamento pode criar uma tranca sem exigir TXT. O encerramento das disputas pode ocorrer posteriormente, em processo próprio, ou conservar uma disputa com outras perguntas vivas. `app/ponto/views.py:1300-1393`, `app/ponto/services/fechamento.py:1773-1802`, `app/chamados/services/competencia_trancada.py:165-184,305-334`.

Caminho demonstrado pelo código:

1. O colaborador responde `FOLGA_CONTESTA` enquanto a pergunta está viva. `app/chamados/services/disputa_emissao.py:1688-1740`.
2. A competência é trancada, sem TXT nem holerite publicado. O C6 passa a considerar morta a pergunta cujo dia não recebeu toque administrativo posterior. `app/chamados/juizes.py:1092-1115,1603-1606`.
3. Enquanto a disputa permanece aberta, o modal continua carregando essa pergunta. A filtragem pelo C6 ocorre somente nas disputas fechadas. `app/chamados/services/fio.py:433-443`.
4. A guarda da O121 consulta a tranca somente quando há entrega no ato. Sem TXT e sem holerite, a testemunha chega ao estado `invalida` por ser resposta de escape. `app/ponto/services/fechamento.py:2059-2074`, `app/chamados/services/materializacao.py:707-715,1035-1040`.
5. A guarda visual permite a folga inválida e renderiza **Aceitar folga do dia**. `app/chamados/services/fio.py:488-493`, `app/templates/chamados/partials/modal_fio.html:285-326`.
6. O POST recém-alterado pergunta ao C6 e responde **Pergunta invalida.** `app/chamados/services/fio.py:1002-1003`.

O botão pode continuar aparecendo após a recusa, pois a resposta renderiza novamente o mesmo universo do modal. `app/chamados/services/fio.py:866-870,433-443`.

A regressão é da oferta de folga introduzida pela obra, combinada com a nova guarda da última volta. O caso sem TXT tem relevância própria, pois a base O121 possui testes que exigem a possibilidade de declaração e validação avulsas nessa condição. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:567-581,663-676`.

Ocorrência efetiva em produção [nao verificado].

## 2. Recorte autorizado

| Item de x_4 | Conferência |
|---|---|
| 1. Retorno de `views.py` à chamada da base | O trecho chama `acao_validar_pergunta` sem `ato_humano`. `app/chamados/views.py:534` |
| 2. Guarda do cartão exclui folga | Construído conforme pedido. `app/chamados/templatetags/chamados_tags.py:310-314` |
| 3. Formulário envia a intenção | Construído conforme pedido. `app/templates/chamados/partials/modal_fio.html:325` |
| 4. Leitura e conferência da intenção sob trava | Construído conforme pedido. `app/chamados/services/fio.py:986-1006` |
| 5. Consulta ao C6 também na disputa aberta | Construído conforme pedido, com a divergência visual B6. `app/chamados/services/fio.py:976,1002-1003` |

Os cinco pontos estão presentes. A identidade integral de `views.py` com a base, a contagem exata do delta e a ausência de outras alterações nesta volta estão [nao verificado]. A cópia não disponibiliza metadados Git.

## 3. Matriz do formulário

Considerando pergunta pertencente ao cartão, disputa no mesmo estado e demais guardas satisfeitas:

| Campo enviado | Resposta relida | Resultado |
|---|---|---|
| Ausente | Hora | Validação ordinária de horário. |
| `1` | Hora | Recusa por mudança da resposta. |
| Ausente | Folga | Recusa por mudança da resposta. |
| `1` | Folga viva | Entra no aceite individual. |
| `1` | Folga morta | Pergunta inválida. |
| Valor diferente de `1` | Hora | Validação ordinária de horário. |
| Valor diferente de `1` | Folga | Recusa por mudança da resposta. |

A matriz decorre da comparação literal do campo, da consulta ao C6 e da conferência anterior à chamada da validação. `app/chamados/services/fio.py:986-1009`.

Uma tela anterior ao deploy, cujo formulário omita o campo, segue a primeira ou a terceira linha da matriz conforme a resposta encontrada. `app/chamados/services/fio.py:986,1004-1006`.

O detalhe ignora esse campo e entra pela validação genérica, que recusa folga antes dos carimbos. `app/chamados/views.py:534`, `app/chamados/services/validacao.py:818-823`.

## 4. Escrita antes da recusa e ordem das travas

Com campo ausente e resposta transformada em folga, a porta toma a trava do colaborador, relê a pergunta e recusa antes de chamar `acao_validar_pergunta`. Portanto, preserva a validação, as decisões das irmãs e a declaração do dia. `app/chamados/services/fio.py:986-1009`.

Existe uma escrita anterior ao processamento do POST. A entrada do modal marca as notas do colaborador como lidas pelo DP. Esse comportamento já pertence à casca. `app/chamados/views.py:914-916`, `app/chamados/services/nota.py:126-133`.

Para a folga autorizada, a ordem observada é Empresa → Colaborador → Disputas → Chamados → Perguntas. As chamadas posteriores retomam as travas da mesma Empresa e do mesmo colaborador. `app/chamados/services/fio.py:992-1009`, `app/chamados/services/validacao.py:831-845,599-603`, `app/chamados/models.py:3239-3256`, `app/folha/export.py:599-618`.

## 5. Vitalidade da pergunta

Uma resposta ordinária de folga, respondida e ainda pendente, conserva a vitalidade pelo C6 enquanto estiver fora dos vetos de identidade, validação, tranca e decisão humana. A comparação com a luz do marco também conserva a resposta sem horário comparável. `app/chamados/juizes.py:1595-1639,1546-1557`.

O problema demonstrado em B6 é justamente a diferença entre essa autoridade e a guarda que desenha o botão das perguntas de disputa aberta.

O RED da pergunta retratada constrói diretamente a identidade terminal. Ele comprova o comportamento pretendido do POST sobre esse acervo. A produção específica da mesma retratação pelos chamadores de `remover_motivo` citados no laudo anterior permanece [nao verificado]. `app/chamados/tests/test_o199_botao_da_folga.py:268-297`.

## 6. Telas

| Tela | O supervisor encontra | Comportamento |
|---|---|---|
| Modal do fio | Resposta, frase sobre decisão do dia e botão **Aceitar folga do dia** quando permitido. | Aceite individual, com re-render do fio inteiro. Ressalva B6. `app/chamados/templatetags/chamados_tags.py:212-214`, `app/templates/chamados/partials/modal_fio.html:285-326`, `app/chamados/services/fio.py:866-870` |
| Detalhe | Resposta com indicação de validação pendente e possibilidade de rejeição. | O aceite foi retirado conforme o recorte. POST direto recebe recusa. `app/templates/chamados/partials/_pergunta_card.html:27-54,126-139`, `app/chamados/templatetags/chamados_tags.py:314`, `app/chamados/services/validacao.py:821-823` |
| Central | Destino para o cartão quando a pergunta está viva e possui formulário. | Abre o modal e posiciona a pergunta. O lote genérico recusa folga e conserva os pendentes. `app/chamados/services/fio.py:539-553`, `app/chamados/services/tarefa_do_dia.py:1054-1073`, `app/templates/chamados/painel_gestao.html:474-484,555-569`, `app/chamados/views_cobrar.py:226-235` |
| Drawer do calendário, Resolver dia | A resposta pode aparecer sob o rótulo de hora declarada, acompanhada do motivo da impossibilidade de validação. | O estado `invalida` impede a ação `validar_hora`. O aceite de folga fica no fio. `app/colaboradores/services/calendario.py:119-135`, `app/templates/ponto/partials/_veredito_dia.html:9-32` |

O detalhe fica sem instrução específica para abrir o aceite no fio. Isso decorre do recorte autorizado que retirou o botão daquele cartão. `app/templates/chamados/partials/_pergunta_card.html:27-55,126-139`.

## 7. Quem mais lê as guardas

- `pode_validar_no_cartao` é lida pelo partial do detalhe, tanto na carga da página quanto na devolução HTMX do cartão. `app/templates/chamados/partials/_pergunta_card.html:54`, `app/templates/chamados/detalhe_local.html:290`, `app/chamados/views.py:439`.
- `pode_validar_pergunta_no_fio` alimenta o filtro do modal, a guarda do cartão, a consulta de destinos da Central e o Resolver dia. `app/chamados/templatetags/chamados_tags.py:296-314`, `app/chamados/services/fio.py:550-552`, `app/colaboradores/services/calendario.py:110,129`.
- Central e Resolver dia filtram vitalidade antes de oferecer suas ações. O modal conserva o universo histórico das disputas abertas, origem da divergência B6. `app/chamados/services/fio.py:433-443,539-542`, `app/colaboradores/services/calendario.py:700-704`.

## 8. Testes [nao verificado]

- Os dois REDs de troca de resposta exercitam o escritor da resposta do colaborador, conferem a tela inicialmente apresentada e comparam as fotografias após a recusa. São capazes de detectar a volta da autorização pelo conteúdo encontrado no POST. `app/chamados/tests/test_o199_botao_da_folga.py:226-266`.
- O RED da pergunta morta comprova a recusa e preservação das decisões, porém verifica a oferta visual somente **antes** da retratação. Por isso não detecta o botão que continua aparecendo depois da morte. `app/chamados/tests/test_o199_botao_da_folga.py:268-297`.
- Os testes de tranca sempre semeiam TXT. Falta cobertura da divergência B6, que depende justamente da ausência de TXT. `app/chamados/tests/test_o199_botao_da_folga.py:584-614`.
- A inversão dos casos do detalhe é coerente com o corte. Os testes continuam exigindo o aceite, o encerramento das irmãs e o rollback pelo modal, acrescidos da recusa no detalhe. `app/chamados/tests/test_o199_botao_da_folga.py:179-224,305-330,362-373,414-438`.
- A exclusão de `lido_dp_em` da fotografia das notas corresponde à escrita real da entrada do modal. `app/chamados/tests/test_o199_botao_da_folga.py:129-134`, `app/chamados/views.py:914-916`.

Os três mutantes pedidos nos itens 2, 4 e 5 têm testes candidatos para matá-los. A execução vermelha dos mutantes, o RED contra a implementação anterior e os resultados da suíte inteira estão [nao verificado]. [nao verificado]

## 9. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | O reconhecimento da folga, C6 e guarda da competência continuam reutilizando suas autoridades. `app/chamados/services/validacao.py:518-520,585,604`, `app/chamados/services/fio.py:1002` |
| Segundo escritor | A validação, reabertura, silêncio e declaração continuam pelas portas existentes. `app/chamados/services/validacao.py:523-548,625-669` |
| Relógio fora da borda | Os instantes dos carimbos e do silêncio são obtidos dentro do ato travado. `app/chamados/services/validacao.py:172,542,593-626` |
| Derivação paralela | **B6.** A oferta visual deixa de reconhecer uma parte da recusa da escrita. `app/chamados/services/fio.py:480-494,1002-1003` |
| Ordem das travas | A ordem individual permanece preservada, com a concorrência externa de B3 em fila. `app/chamados/services/validacao.py:831-845,599-603` |
| Campo com dois significados | `aceite_de_folga` expressa a intenção do formulário. O código persistido comprova a natureza da resposta. `app/chamados/services/fio.py:986,1004-1006` |

A seleção das irmãs exclui conversas. As portas examinadas de emissão de conversa usam escolhas próprias ou data e hora, e a emissão de perguntas de horário sem dia do turno é recusada. `app/ponto/services/veredito_celula.py:170-180`, `app/chamados/services/acoes_disputa.py:302-308`, `app/chamados/services/disputa_emissao.py:453-469,1547-1553`.

## 10. Fila consolidada

- **FILA 1 — B3.** Publicação concorrente do holerite e tranca concorrente. Produtores reais nas portas de publicação e aprovação. A última volta restringe o aceite, sem ampliar o intercalamento anterior. `app/holerite/management/commands/processar_lote_holerite.py:124-145`, `app/ponto/views.py:1393`, `app/chamados/services/validacao.py:585-667`. Dona indicada em `app/docs/BACKLOG.md:1414`.
- **FILA 2 — B4.** Folga suprimida por férias. O produtor real é o agendamento de férias, que preserva a folga anteriormente lançada. O aceite de folga preexistente continua pulando a conferência da declaração. Defeito da base conforme o recorte, sem agravamento identificado pela última volta. `app/ferias/models.py:432-449`, `app/ponto/precedencia.py:558-580`, `app/chamados/services/validacao.py:591,615-667`.
- **FILA 3 — Oferta da principal com impedimento de irmã.** A materialização produz pendência administrativa, e o clique de folga consulta todas as irmãs vivas. A Central consulta a pergunta selecionada. A recusa preserva o ato inteiro. `app/chamados/services/materializacao.py:1609-1610`, `app/chamados/services/validacao.py:604-614`, `app/chamados/services/fio.py:539-553`.
- **FILA 4 — Recálculo ordinário após commit.** O aceite utiliza a porta de declaração que agenda o efeito mensal. Falha efetiva em produção [nao verificado]. `app/escala/folgas.py:466-467`, `app/ponto/portas/celula.py:1449-1462`, `app/ponto/services/fechamento.py:2385-2399`.
- **FILA 5 — Consultas do detalhe por cartão.** Cada cartão chama a testemunha sem compartilhar o memo usado pelo modal e pela Central. `app/templates/chamados/partials/_pergunta_card.html:47`, `app/chamados/templatetags/chamados_tags.py:161-166`, `app/chamados/services/fio.py:533,583,710-711`.
- **FILA 6 — Aviso do lote misto.** A porta retorna os avisos, porém a interface prioriza a contagem quando houve algum sucesso. `app/chamados/views_cobrar.py:226-235`, `app/templates/chamados/partials/_lista_chamados.html:156-167`.

## 11. Aval x_3

| Exigência | Resultado |
|---|---|
| (1) Última volta limitada ao recorte | Cinco alterações presentes. B6 permanece. `app/chamados/services/fio.py:480-494,986-1009`, `app/chamados/views.py:534`, `app/chamados/templatetags/chamados_tags.py:314`, `app/templates/chamados/partials/modal_fio.html:325` |
| (2) Construção sobre a árvore da O121 e pouso posterior | Compatível com a dependência técnica da O121 e com a regra de ordem de pouso. Ancestralidade e pouso efetivo [nao verificado]. `app/docs/PROMPTS.md:3677,4179` |
| (3) TELA-DO-COLAB-NAVEGADOR-V2 pode construir em paralelo | Despacho efetivo [nao verificado]. |
| RED e mutantes | Cobertura estática dos três novos casos conferida. Execução [nao verificado]. |
| Um verificador, inteira e Opus final | Este é o laudo desta volta. Demais execuções [nao verificado]. |
| Preservação da competência entregue | O código distingue ato individual autorizado pela O121 de validação genérica e consulta os vetos existentes. Preservação efetiva do TXT e dos valores de produção [nao verificado]. `app/chamados/services/validacao.py:818-834`, `app/ponto/services/fechamento.py:2059-2074` |
| Job do construtor, DESPACHO no RELATO e ausência de cancelamentos | [nao verificado]. |

A lei de bloqueio e a regra de encerramento por teto constam em `CLAUDE.md:169-177,222-237`. O aval original resumido consta em `app/docs/PROMPTS.md:4184`. A conferência integral do novo aval contra seu registro em CORTES permanece [nao verificado].

**Conclusão:** B1, o caminho de escrita de B2 e B5 foram corrigidos. B6 requer confirmação pela sessão, conforme a condição de encerramento prevista em x_3. `app/chamados/services/fio.py:433-443,480-494,986-1009`, `app/chamados/views.py:534`.

Verificação exclusivamente estática. Hash, resultados dos ensaios, contagens de produção e recontagem após o aceite [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

## 22/12 17:45 · sessao 4d013d38bcca · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | proximo: despachar dossie ao Codex papel censo | onde: app/docs/CORTES.md:1077

**1. Compatibilidade.** Nenhum impedimento à leitura identificado. O V2 reserva expressamente conferência e censo ao Codex. A recomendação do dossiê volta ao chat. As decisões formais de ENTRADA-DE-OBRA, LACO e lei cabem ao Opus. A prioridade está autorizada pelo corte atual, preservando os trabalhos em voo. `CORTES.md:1077-1078,1232-1236`; `CLAUDE.md:273-276`.

**2. Citações conferidas.**

| Referência | Resultado |
|---|---|
| O1, item (4) | Procede. TXT recusa com lista se os comparadores divergirem. `BACKLOG.md:1441` |
| PORTA-MEDE-O-MES | Procede. Preserva veredito e carimbo. `CORTES.md:1039-1045` |
| GERAR-TXT-NAO-FECHA | Procede. Geração é fotografia, tranca é ato próprio. `CORTES.md:960-968` |
| HE-RETEM-SO-O-COLAB | Procede. Emenda o item **2** da L-097. O índice que diz item 1 está incorreto. `CORTES.md:781`; `LEIS.md:117,615` |
| DINHEIRO 2 | Procede. Aviso ao DP com os dois números. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-36` |

Os quatro do OMITI procedem. O OITO V2 permanece vigente, o anterior foi substituído, TXT-TELA preserva o contrato da tela e FOCO teve sua condição cumprida. `CORTES.md:1129-1137,1049`; `BACKLOG.md:2544`.

O dossiê deverá considerar também o TETO-PAUSA item (6), cuja exceção alcança somente as seis pessoas autorizadas. Isso permite a leitura e condiciona eventual construção. `CORTES.md:990,1224-1226`.

**3. Pronto.** Cabe integralmente em leitura. O Codex devolve o texto pelo wrapper e a sessão registra PROXIMO e RELATO. Construção exige novo aval. `.claude/skills/codex-e-agentes/SKILL.md:16-20,34-35`; `CORTES.md:1234-1236`.

O conteúdo literal das DECISÕES 1 e 2 do mapa anterior permanece [nao verificado]. O registro de sua devolução consta em `app/docs/RELATO.md:1023`.

## 22/12 17:26 · sessao 7ab140aab463 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | proximo: executar roteiro avalizado | onde: x_5_roteiro.txt:26 [nao verificado]

**Brecha fechada.** A linha 26 exige a foto e recusa qualquer `AVISO`. Sem isso, a linha 28 encerra com `rc=12`, impedindo o verde da linha 29 (x_5_roteiro.txt:26-29; app/ponto/management/commands/recalcular_fechamento.py:141-151).

Execução em produção [nao verificado].

## 22/12 17:25 · sessao f8da8bdefc02 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar filtro de falhas do apply | onde: x_5_roteiro.txt:26

1. **Parcialmente fechado.** Ausência de leitura, mensal ou dia derruba o comparador, e o verde exige `VEREDITO dentro` (x_8_compara.txt:13, x_5_roteiro.txt:28). [nao verificado]
2. **Fechado.** As três provas posteriores rodam mesmo com falha, e seus retornos condicionam o verde (x_5_roteiro.txt:23-28). [nao verificado]
3. **Fechado.** Retorno ruim da sonda gera `rc=1`. A sonda informa aptos, retidos e motivos (x_6_porta.txt:9-11,25-32).
4. **Brecha restante.** O apply pode emitir `AVISO: a foto NAO foi gravada` e continuar. O filtro atual aceita esse aviso. Incluir essa falha no bloqueio do verde (app/ponto/management/commands/recalcular_fechamento.py:148-151, x_5_roteiro.txt:26).

Ocorrência em produção [nao verificado].

## 22/12 17:22 · sessao b3157516c191 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: vermelho | proximo: fechar as brechas de falso verde antes do apply | onde: x_8_compara.txt:34 [nao verificado]

1. **Reconferência:** encadeamento das quatro empresas e trava de largada dupla fechados. Apply parcial ainda pode passar verde: uma leitura `None` é comparada com `{}`, e a expressão de erro ignora `falha tecnica` do oráculo, que pode manter `processados=6`. (`x_5_roteiro.txt:4,26-30`; `x_8_compara.txt:34`; `app/ponto/services/fechamento.py:1555-1565`).

2. **Escopo:** as seis pessoas, competência 11, foto conferida, juiz de entrega e hash da 09 estão corretos. O selo por empresa cabe no aval. A condição de sucesso aceita, porém, `VEREDITO CONFERIR` mesmo quando o comparador acusa mudanças fora do alvo. (`x_5_roteiro.txt:13-28`; `x_8_compara.txt:29-36`; `app/ponto/services/fechamento.py:755-765`; `x_1_aval.txt:2`).

3. **Prova e reversão:** falha no apply permite a prova posterior, mas falha no estado ou comparador interrompe as provas restantes. A sonda final da porta também tem seu retorno ignorado. A foto permite restaurar mensal e lavras diárias. (`x_5_roteiro.txt:22-26`; `x_6_porta.txt:9-11`; `bin/restore_o263_comp10.py:140-168`).

4. **Pronto:** há dados para minutos, turnos, hash e lista de divergentes. Falta confirmar se `porta11.py` fornece quantidades de emissão e retenção por motivo, exigidas pelo formato do PODE-EMITIR. Seu conteúdo está [nao verificado]. (`x_7_estado.txt:19-30`; `x_9_ids_e_confere.txt:10-13`; `app/docs/RELATO.md:21-24`).

O aval em si segue verde. Os bloqueios estão na detecção de falha do roteiro. (`x_1_aval.txt:2-4`). [nao verificado]

## 22/12 17:19 · sessao 079342c0aee5 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: vermelho | proximo: completar a prova e a medicao das quatro empresas antes de liberar o apply | onde: x_5_roteiro.txt:26

**1. Aval de fundo — verde.** A emenda fecha a divergência do teto. O V3 também está expressamente emendado. Não encontrei outro corte vivo que proíba a regravação dessas seis pessoas, condicionada à ausência de TXT vigente. (app/docs/CORTES.md:790,991,1101-1109,1212; app/docs/LEIS.md:160-161).

**2. Correções — completas no aval.** Os 917,4 min conferem. Entraram a medição por empresa e a atualização da lista do DP. (x_1_aval.txt:2; x_4_previsto.txt:1-6; app/docs/RELATO.md:1016).

**3. Homologação — coerente.** Os quatro deltas da 8069 são −2,4, −313,8, −102,6 e −6,6 min. O rótulo permanece autorizado. A diferença efetiva contra cada holerite continua [nao verificado]. (app/docs/CORTES.md:976; x_1_aval.txt:2; x_4_previsto.txt:2-6).

**4. Roteiro — vermelho.**

- O apply restringe a escrita aos seis IDs da comp. 11. A foto tem escopo nominal e nenhuma exportação é chamada. (x_5_roteiro.txt:12-21; app/ponto/services/fechamento.py:755-763).
- **Bloqueio principal:** o roteiro termina verde pelo contador e hash da 09, sem medir as quatro empresas com `selo_leitores_no_mesmo_numero`. Zero no contador ainda admite falhas próprias por empresa. (x_5_roteiro.txt:24-26; app/folha/porta_export.py:769-780; app/docs/CORTES.md:1214).
- A linha 16 ignora o RC da sonda da foto. A linha 21 também pode retornar sucesso parcial, pois o serviço captura exceções por colaborador. (app/ponto/services/fechamento.py:1573-1583).
- A trava de repetição funciona sequencialmente. Falta exclusão atômica contra duas largadas simultâneas. (x_5_roteiro.txt:4-6,21).
- Faltam no roteiro a publicação do Pronto, a lista atualizada do DP e a trilha em PENDENTES. O conteúdo dos auxiliares `estado.py`, `compara.py` e `ids.py` está [nao verificado]. (app/docs/CORTES.md:1212-1214; .claude/skills/dinheiro-e-exportacao/SKILL.md:20-24).

**5. Paradas e citações.** Nenhum `!` adicional é necessário para o escopo autorizado. TXT vigente, contador positivo ou porta divergente/em falha exigem as paradas previstas. O roteiro incompleto deve ser corrigido antes do verde. (CLAUDE.md:193-215; app/docs/CORTES.md:1212-1214).

**Erros de citação:** o teto está na linha 991, HOMOLOGA na 976 e COMP11-SEM-TRAVA na 790. Os minutos anteriores estão em app/docs/RELATO.md:21 e os atuais na 1016. São erros de referência, sem divergência de fundo residual no aval.

## 22/12 17:14 · sessao ddf19431e26b · TELA-DO-COLAB-NAVEGADOR-V2 · construtor · origem=Code

RESUMO: verde | proximo: Code confirmar zero falhas na suite | onde: app/templates/chamados/partials/_card_atendimento.html:80

- **P1:** atributo `data-resposta-pergunta` movido para depois de `action`, exclusivamente nas linhas 80 e 174 do template.
- **P2:** a busca encontrou dependência da ordem somente em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:337`. Os seletores de `meu_atendimento.html:505` e `test_tela_do_colab_navegador_chromium.py:127,225` independem da ordem.
- **P3:** o diff contra `1069bf8a` apresentou somente esses dois formulários com atributo inserido antes de `method`. Ambos corrigidos.

**RED:** conferência isolada da regex existente encontrou 0 formulários antes e 2 depois, preservando os atributos. Resultado da suite completa [nao verificado]. [nao verificado]

**Mutantes:** nenhum novo, conforme o brief.

LEI-AKITA: origem=_card_atendimento.html:80,174, testemunha=meu_atendimento.html:505, RED=test_rotulo_do_estado_um_nome.py:337, quem-mais-le=test_tela_do_colab_navegador_chromium.py:127,225, juizes novos=0, padrao=Policy Enforcement Point (app/docs/GLOSSARIO.md:33).

## 22/12 17:10 · sessao a7550758abbd · PORTA-MEDE-A-QUE-VAI-SAIR · censo · origem=Code

RESUMO: a comp 11 tem gravado atrasado por alcance dos recálculos e cortes explícitos de pouso | proximo: medir a comp 11 após o apply já avalizado | onde: app/docs/RELATO.md:14

## DOSSIE — PORTA-MEDE-A-QUE-VAI-SAIR

**Motivos distintos: 4**, pelos critérios de `gerar_celulas`, `recalcular_por_evento`, `invalidar_fechamento` e pelos cortes específicos de pouso, detalhados abaixo. [nao verificado]

### Leis lidas

- **L-121:** “o pouso de cura de juiz inclui reconstruir pela PORTA as projecoes da competencia NAO exportada”. O ADR registra a armadilha de reconstruir sem conhecer a versão refletida pela projeção. `app/docs/LEIS.md:144`, `app/docs/PLANO-PADROES.md:28-34`.
- **L-124:** “horizonte para frente, backfill unico no fim”. O passado conserva a foto até fato novo, que rejulga pela regra daquela competência. `app/docs/LEIS.md:147`, `app/docs/PLANO-PADROES.md:70-77`.
- **Morte do comparador:** “Quando o passo 5 virar, os dois lados voltam a ser um e esta funcao morre pela L-111”. A condição escrita já ocorreu na emissão do TXT. `app/relatorios/cartao_pela_celula.py:225-233`, `app/folha/views.py:203-208`, `app/docs/LEIS.md:139`.

## (a) Por que a 12 acompanha a conta

| Motivo | Regra e alcance |
|---|---|
| 1. Geração corrente | O cron `gerar_celulas` das 05:50 alcança a competência corrente e agenda o mensal dos colaboradores cujas células escreveu. `app/config/crons.py:467`, `app/ponto/management/commands/gerar_celulas.py:290-354`, `app/ponto/portas/celula.py:1493`. |
| 2. Regravação por evento | Recalcula a pessoa na competência do fato. Depende de evento efetivo, inclusive lavra de célula. `app/ponto/services/fechamento.py:2221-2301`. |
| 3. Invalidação sem recálculo | Certas alterações de autoridade invalidam `derivado_em`, aguardando rederivação posterior. É uma escolha documentada de custo. `app/ponto/services/fechamento.py:2036-2083`. |
| 4. Alcance do apply de pouso | Em 22/12 houve ordem expressa de recalcular somente a 12 na cura do teto. Na cura do último dia, a ordem foi aguardar evento nas competências 10 e 11. `app/docs/CORTES.md:991`, `app/docs/CORTES.md:1102`. |

**Fato.** A distinção decisiva de 22/12 está escrita nos cortes. O pouso do teto regravou nove pessoas da 12, com redução de 1.454,08 minutos na 8069. O pouso do último dia, às 12:14, deixou a regravação para os eventos individuais. `app/docs/RELATO.md:1204`, `app/docs/RELATO.md:1092`.

**Horizonte.** A declaração efetiva `REGRA_VERSOES` tem versões 5 e 6 a partir de 11/2026. `versao_para` escolhe a maior versão aplicável pela competência do dia. Portanto, 11 e 12 estão ambas na versão 6 do cartório. A versão participa da impressão dos insumos da célula e pode provocar rejulgamento quando a impressão muda. `app/ponto/services/cartorio.py:162-166`, `:288-307`, `:1413`, `:1495-1507`.

**Lacuna de cobertura.** Uma cura exclusiva da conta mensal pode alterar a leitura sem provocar mudança na impressão da célula. O cartório tem caminhos que pulam impressões iguais. A ordem de pouso pode ainda dispensar o apply da competência anterior. Essa combinação permite que uma competência sem TXT vigente conserve valores anteriores à cura. `app/ponto/services/cartorio.py:1665-1681`, `app/docs/CORTES.md:1102`.

O corte COMP11-SEM-TRAVA autoriza o recálculo da 11 por evento. A ausência de TXT vigente permite a regravação, mas não constitui por si um disparo. `app/docs/CORTES.md:790`, `app/ponto/services/fechamento.py:2221-2301`.

### SITIOS — escritores e disparos

| Caminho | Competência alcançada e critério |
|---|---|
| Escritor central | `app/ponto/services/fechamento.py:654`, `:1398-1448`. Grava os campos calculados e `derivado_em`, no universo da competência e empresa. |
| Botão Recalcular | `app/ponto/views.py:1252-1278`. Competência pedida, default corrente da empresa. |
| Comando `recalcular_fechamento` | `app/ponto/management/commands/recalcular_fechamento.py:77-132`. Mês/ano obrigatórios, empresa e pessoas opcionais, escrita mediante `--apply`. Sem cron próprio (`app/config/crons.py:1239`). |
| Batida, edição e exclusão | `app/ponto/registro_batida.py:267-276`, `:387`, `:419`, `:446`. Competências dos dias afetados. |
| Decisões humanas | HE e revogação em `app/ponto/portas/he.py:250`, `:549`. Folga aceita e disputa em `app/chamados/services/validacao.py:636`, `:853`. |
| Célula, regeneração, cartório | `app/ponto/portas/celula.py:572`, `:1400-1411`, `:1557-1577`. O cartório diário percorre células passadas, inclusive de competências anteriores, segundo os insumos e o horizonte. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:51-70`. |
| Consumidor de pedidos de regeneração | Cron de minuto em `app/config/crons.py:429`. Competência do evento, por pessoa, em `app/chamados/reconciliador.py:1743-1768`. |
| Atos especiais | E4B e revisão de batida em `app/ponto/services/fechamento.py:2304-2320`, `:2348-2371`. Correção de folgas em `app/escala/folgas.py:828-848`. REGEN em `app/ponto/portas/regen_exportada.py:286`. |
| Comandos de frota e correções | `recalcular_fechamento_frota` em `app/ponto/services/fechamento.py:575`. Chamadores especiais em `app/ponto/management/commands/celula_veredito_velho.py:176`, `aplicar_09_corte_b.py:230`, `diff_reclassificar_partido.py:256`, `aplicar_janela_he_total.py:145`. |
| Deploy | `bin/deploy.sh:295-318` executa migration quando necessária e reload. O recálculo financeiro é um ato de pouso comandado à parte, como documentado em `app/docs/RELATO.md:1402`. |

Os comandos de ensaio `folga_que_sumiu`, `desvio_o68b`, `plano_b_no_dinheiro` e `medir_p95_juiz_unico` executam o escritor com rollback. `app/ponto/management/commands/folga_que_sumiu.py:70`, `desvio_o68b.py:94`, `plano_b_no_dinheiro.py:110`, `medir_p95_juiz_unico.py:62`. O `simular_folha --recalcular` também chama o escritor na competência corrente. `app/folha/management/commands/simular_folha.py:118-130`.

Outras escritas do mensal incluem aprovação, reabertura, restauração e invalidação de carimbos. Estas operações explicam por que uma data de atualização, isoladamente, é insuficiente como prova de frescor financeiro. `app/ponto/services/fechamento.py:1635-1688`, `:1712-1764`, `:1822-1825`, `:2021-2083`.

### O que `projecoes_vencidas` cobre

Conta linhas com `derivado_em IS NULL`. Por default, examina a competência corrente de cada empresa. Aceita competência explícita e somente alarma. O comentário declara a exclusão das competências passadas do default como escolha deliberada. `app/ponto/services/fechamento.py:2097-2150`, `bin/placar_code.sh:253-255`.

O contador acusa invalidações conhecidas. Um mensal com carimbo preenchido que ficou atrás por mudança de código pode escapar dele. `app/ponto/services/fechamento.py:2121-2129`.

## (b) O que muda comparando com a leitura do TXT

**O TXT já sai da leitura atual.** `gerar_dominio_txt` chama `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True)`, entrega os objetos à classificação e à montagem das linhas. A existência do mensal e os turnos abertos gravados ainda participam do ato. `app/folha/views.py:179-208`, `:260`, `app/folha/export.py:830-853`.

O cartão também recebe essa conta por `folha_manda → _ler_folha → fechamento_lido`. Já `divergencia` busca explicitamente o `FechamentoMensal` gravado e aplica o mesmo mapeamento de rubricas. `app/relatorios/cartao_pela_celula.py:55-92`, `:244-268`, `:355-381`, `app/ponto/services/fechamento.py:2180-2188`.

**No ramo normal da competência aberta, trocar o segundo lado pela leitura tornaria o comparador tautológico.** É precisamente o comportamento histórico registrado no seu próprio docstring, com 221 colaboradores e zero divergentes em 11/10. `app/relatorios/cartao_pela_celula.py:210-233`.

Também há ramos de ausência de mensal e lavratura diária. O universo do comando continua vindo de `classificar_export` sem injetar os fechamentos lidos, portanto sua equivalência integral com o universo da emissão merece distinção. `app/relatorios/cartao_pela_celula.py:61-69`, `:371-381`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50-70`, `app/folha/export.py:904-908`.

A troca retiraria a detecção de diferenças monetárias entre conta e mensal dentro das rubricas comparadas. As seis pessoas da medida de 15:44 são testemunhas desse efeito. `app/docs/RELATO.md:14`, `app/relatorios/cartao_pela_celula.py:244-268`.

### SITIOS — leitores do número

| Leitor | Efeito |
|---|---|
| Comando | Conta pessoas distintas, em todas as empresas ativas, incluindo elegíveis retidos somente por HE. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:20-76`. |
| Porta | Lê o escalar e soma às cinco testemunhas próprias da empresa. `app/folha/porta_export.py:693-718`, `:779-780`. |
| Carimbo | Guarda o escalar no detalhe. `app/folha/porta_export.py:793-806`. |
| Veredito e recusa | Positivo gera divergência. A tela e o POST consomem o estado do carimbo. `app/folha/porta_export.py:1243-1254`, `:1379-1407`, `:1420-1462`, `app/folha/views.py:161-165`, `:323`, `:395`. |
| Selo e cron | `selo_leitores_no_mesmo_numero` conta o número por competência, sem multiplicá-lo por empresa. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:141-148`, `:336-355`, `app/config/crons.py:1933`. |
| Placar | `bin/placar_code.sh:330-332`. O default do comando é a última competência lavrada pela certificação. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:36-43`. |
| Estruturais | Item 3 do gate de cobrança, esperado zero, em `app/core/gate_cobranca.py:76-77`. Registro do R4 em `app/core/placar_estrutural.py:215-222`. |
| Recusa crítica | Uma linha por tentativa ruim, consumida no ESTADO. `app/folha/porta_export.py:1073-1084`, `app/core/recusa_critica.py:133-139`, `bin/recusa_estado.py:60-75`. |

Os sinais e eventos examinados alimentam a regravação do mensal. Consumidor direto adicional de `cartao_x_txt_divergentes` em signals [nao verificado].

**Testes que sustentam o significado atual:** [nao verificado]

- `app/relatorios/tests/test_cartao_pela_celula.py:193-231` — divergência por rubrica, incluindo a 8069.
- `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:176-186`, `:315-327` — contagem por competência.
- `app/folha/tests/test_porta_sem_beco_item2.py:129-138`, `:191` — falha de medição e consistência do resultado.
- `app/core/tests/test_gate_cobranca.py:72` — gate com contador positivo.

**Custo medido.** O recálculo de um colaborador teve p50 de 122 ms e p95 de 243 ms em 12 amostras de setembro. Uma derivação de frota em outubro custou 117 s, ante 0,039–0,066 s de leitura gravada. `app/ponto/services/fechamento.py:2214`, `:2049-2051`. A medida de 22/12 na comp 11 levou 9,6 min na empresa 2 e aproximadamente 21 min somadas as quatro empresas. `app/docs/RELATO.md:19`. Custo incremental da troca específica [nao verificado].

## (c) CASOS — carimbos e eventos

**sem medida possivel** — o carimbo guarda a quantidade `cartao_x_txt` e a recusa crítica registra `colab=None`. Falta a identidade histórica de quem divergiu para relacionar cada divergência com seu evento posterior. `app/folha/porta_export.py:803`, `:1081-1084`.

O que se consegue contar na sonda fornecida é **65 carimbos, 47 positivos e 18 zero**. As 65 tentativas concluídas distribuem-se em 48 de cron, cinco de clique e 12 manuais. Os dados individuais estão [nao verificado] fora da sonda fornecida.

### Carimbos positivos

Cada célula mostra `falhas / cartao_x_txt`. Fonte de toda a tabela: sonda fornecida, confirmação no banco [nao verificado].

| Dia | Comp. | Emp. 2 | Emp. 3 | Emp. 4 |
|---|---|---:|---:|---:|
| 01/12 | 12 | 93/1 | 29/1 | 3/1 |
| 02/12 | 12 | 114/1 | 29/1 | 3/1 |
| 03/12 | 12 | 124/1 | 30/1 | 4/1 |
| 04/12 | 12 | 134/2 | 24/1 | 4/1 |
| 05/12 | 12 | 143/2 | 25/2 | 5/2 |
| 12/12 | 12 | 133/0 | 34/0 | 4/0 |
| 13/12 | 12 | 127/0 | 34/0 | 2/0 |
| 14/12 | 12 | 123/0 | 37/0 | 2/0 |
| 14/12 | 11 | 4/0 | 6/0 | 8/0 |
| 15/12 | 12 | 127/0 | 39/0 | 2/0 |
| 15/12 | 11 | 4/0 | — | — |
| 16/12 | 12 | 126/0 | 43/0 | 2/0 |
| 16/12 | 11 | 4/0 | — | — |
| 17/12 | 12 | 125/0 | 45/0 | 2/0 |
| 18/12 | 12 | 135/0 | 16/0 | 4/0 |
| 21/12 | 01/27 | 292/0 | 44/0 | 12/0 |
| 22/12 | 01/27 | 6/6 | 5/5 | 5/5 |

São **18 carimbos com `cartao_x_txt > 0`**, sendo 15 da comp 12 e três da comp 01/2027. A unidade é empresa × dia × competência. A quantidade de pessoas distintas é [nao verificado], pois o mesmo contador de competência alimenta empresas diferentes.

- De 01 a 04/12, o dia seguinte conservou contador positivo nas três empresas. Em 05/12 faltam os carimbos do dia seguinte. O primeiro zero subsequente documentado é 12/12. Para 22/12 falta o dia seguinte. Quantidade de casos atribuíveis a evento [nao verificado].
- Os carimbos totalizando falhas positivas com todas as parcelas exibidas em zero apresentam uma diferença histórica de composição. O código reconhece carimbos anteriores que incluíam HE na soma. A confirmação dessa causa para cada carimbo raspado é [nao verificado]. `app/folha/porta_export.py:1357-1364`.

### Casos de regravação e mudança de regra

| Dia | Empresa | Comp. | Número |
|---|---|---|---|
| 21/12 | Frota | 11 | 614 regravados, 131 modificados. |
| 21/12 | Frota | 12 | 594 regravados, 145 modificados. |
| 21/12 23:43 | 1–4 | 11 e 12 | Selo verde, porta pronta. | [nao verificado]
| 22/12 00:34 | 1–4 | 11 | Porta pronta, zero. |
| 22/12 07:26 | Frota atingida | 12 | 9 pessoas regravadas pela cura do teto. |
| 22/12 15:44 | 2 | 11 | 6/326 divergentes na medida atual. |
| 22/12 15:56 | 2, sombra | 11 | 6 → 0 após evento real. |

Fontes da tabela: `app/docs/RELATO.md:1402`, `:1397`, `:19`, `:1204`, `:14`, `:1023`.

As seis pessoas são col43, col282, col522, col924, col932 e col934. O ensaio documentado prova uma ocorrência na sombra, envolvendo seis pessoas. Sua frequência histórica em produção é [nao verificado]. `app/docs/CORTES.md:1211`, `app/docs/RELATO.md:1023`.

## INVARIANTE

Hoje o código garante que o escritor mensal usa a mesma derivação disponibilizada na leitura, respeitado o escopo e a guarda. A escrita bem-sucedida carimba a derivação. A leitura pode avançar antes da próxima escrita, e as falhas de eventos são registradas sem desfazer o fato original. `app/ponto/services/fechamento.py:654-680`, `:1419-1448`, `:2287-2301`.

A igualdade permanente entre gravado e conta aberta é [nao verificado] e possui contraexemplo documentado em `app/docs/RELATO.md:14`.

## CONTRA-EXEMPLOS

- A 11 pode acompanhar a conta. Em 21/12, houve regravação de frota das duas competências e ambas ficaram verdes. `app/docs/RELATO.md:1402`, `:1397`.
- A 12 também pode atrasar. Teve divergências nos cinco primeiros dias de dezembro. A sonda ainda mostra 16 registros com última gravação anterior a 21/12, contra 11 da comp 11. Identidade e elegibilidade desses resíduos [nao verificado].
- A 11 recebeu cinco gravações em 22/12, conforme a sonda. O cartório também alcança competências passadas quando há insumos mudados. `app/ponto/management/commands/processar_cartorio.py:51-70`.
- Na cópia, o selo `--rollout` já seleciona a anterior imediata sem TXT vigente, antes da corrente. Em 22/12, sendo 01/2027 a corrente, a anterior imediata é 12. A 11 fica fora desse recorte. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:84-94`, `app/ponto/services/he_pendente_lavrado.py:330-346`. Vigência desse código em produção [nao verificado].

## ACEITE

Na comp 11 sem TXT vigente, universo elegível declarado, medir **zero pessoas com diferenças entre gravado e conta atual**, após o pouso e nas medições seguintes, inclusive antes de novo evento individual. Medir também ausência de divergência nos turnos abertos gravados. `app/relatorios/cartao_pela_celula.py:244-268`, `app/relatorios/cartao_pela_celula.py:48-69`.

## DECISOES

1. O alcance geral da L-121 deve abranger toda competência anterior ainda sem TXT vigente? O caso concreto é a 11, com seis divergentes de 326 após pouso. `app/docs/LEIS.md:144`, `app/docs/RELATO.md:14`.
2. Com o passo 5 já efetivado, a condição de morte do comparador foi atingida. Qual o significado desejado para a contagem de seis divergentes que continua impedindo a porta? `app/relatorios/cartao_pela_celula.py:225-233`, `app/folha/views.py:203-208`, `app/docs/RELATO.md:14`.



## 22/12 17:04 · sessao fe7edb266042 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: vermelho | proximo: explicitar a emenda do TETO-PAUSA-BATIDA | onde: app/docs/CORTES.md:990

1. **Escopo correto.** `--colabs` restringe o universo aos seis IDs na competência 11. Grava `FechamentoMensal` e substitui `DiaPago` nas versões motor e oráculo. Sem TXT vigente, não escreve célula, pauta, chamado, notificação ou exportação. `--empresa 2` é facultativo. (`app/ponto/services/fechamento.py:755-765,1200-1214,1419-1562`; `app/ponto/services/dia_pago.py:394-395`).

2. **Reversão suficiente para os valores.** O snapshot aceita novembro e `--colabs`. Guarda todos os campos do mensal e as lavras diárias, exceto seus IDs. A restauração renova `atualizado_em` e recria IDs diários. Não fotografa células, pautas ou carimbos da porta. (`bin/snapshot_o263_comp10.py:23-35,97-109,124-169`; `bin/restore_o263_comp10.py:122-168`).

3. **Juiz correto.** `competencia_entregue(2,11,2026)` pergunta pelo TXT vigente. Só carimbo de porta resulta em `False`, como no anexo 2. Repetir a consulta antes do apply. (`app/folha/export.py:668-704`).

4. **Divergência de fundo.** A L-113 permite recalcular a 11 e somente a 09 consta da guarda. Contudo, o TETO-PAUSA-BATIDA de 22/12 restringiu o recálculo manual após seu pouso à 12, pela homologação da 11. Seu alcance está circunscrito àquela obra, mas o novo recálculo incorpora seus efeitos. Convém emendá-lo expressamente. A emenda do V3 fecha. A HOMOLOGA permanece coerente se a lista do DP for atualizada contra os holerites. (`app/docs/LEIS.md:160`; `app/ponto/services/fechamento.py:39`; `app/docs/CORTES.md:789,975,990,1101`; `app/docs/RELATO.md:1367`).

5. **Medição.** Rodar `selo_leitores_no_mesmo_numero --mes 11 --ano 2026 --empresa N`, para N de 1 a 4. Grava carimbo e tentativa, sem emitir TXT. Cabe no aval. Também pode atualizar o retrato de HE e encerrar tentativas mortas do schema. `medir()` isolada apenas devolve os números. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:36-99,119,253-257`; `app/folha/porta_export.py:374,784,1257-1283,1341`).

6. **Pronto alcançável, condicionado à medida.** O contador atravessa todas as empresas ativas e considera elegíveis e retidos por HE. O anexo 2 apresenta também divergências em 789 e 985, fora dos seis contados naquele instante. Sua elegibilidade posterior é [nao verificado]. O zero na sombra não garante as cinco testemunhas próprias das quatro empresas em produção. (`app/relatorios/management/commands/cartao_x_txt_divergentes.py:52-76`; `app/folha/porta_export.py:713-780`).

7. **Aval e correções.**

   - Nenhum `!` adicional para o recálculo nominal sem TXT vigente, cumprida a prova de frota, reversão, hashes e trilha em PENDENTES. TXT vigente exige a parada mandada pelo aval. (`CLAUDE.md:193-215`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24,30-39`).
   - O mapa precisa preservar a advertência da própria função `divergencia`: trocar o gravado pela mesma leitura online pode tornar o comparador tautológico. O TXT já usa essa leitura. (`app/relatorios/cartao_pela_celula.py:207-234`; `app/folha/views.py:203-210`). Frequência histórica das recusas [nao verificado].
   - **Erro de contagem:** os seis deltas raspados somam 917,4 minutos absolutos, sem duplicar HE 100 nas chaves agregadas. Os 932 misturam a diferença anterior de 328 minutos do col522 com a atual de 313,8 (anexo 2, `app/docs/RELATO.md:20`).

Volta ao chat a omissão do corte do teto, para explicitar o alcance da regravação durante a homologação. O restante é executável pela porta existente, sob as condições acima.

## 22/12 16:52 · sessao 9495773ac092 · TELA-DO-COLAB-NAVEGADOR-V2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os dois testes, RED e mutantes com Django e Chromium | onde: app/core/tests/test_tela_do_colab_navegador_chromium.py:39

### F1 — Fixture corrigida

Alterado exclusivamente o [teste Chromium](core/tests/test_tela_do_colab_navegador_chromium.py:39), preservando as seis perguntas.

Inventário dos argumentos de filtro do cartão cuja ausência pode levantar `VariableDoesNotExist`:

| Leitura | Referência | Tratamento |
|---|---|---|
| `chamado.titulo` | `_card_atendimento.html:17` | Acrescentado |
| `fu.autor_user.username` | `_card_atendimento.html:52` | Followup do DP com autor completo |
| `p.resposta_colab` | `_card_atendimento.html:108,145,188` | Presente nas seis perguntas |
| `pj.resposta_colab` | `_card_atendimento.html:397` | Presente nas mesmas perguntas |

Os ramos das linhas 188 e 397 ficam inativos nesta fixture de perguntas vivas.

Também foram preenchidos `resposta_display`, `respondida_em`, `aguarda_resposta_do_titular`, `disputa_obj.pk`, `disputa_obj.aberta` e `cor_disputas_map`, conforme os leitores em `_card_atendimento.html:10,15,108`, `chamados_tags.py:58,73,135` e `chamados/rotulos.py:45`.

Os identificadores exigidos pelas URLs estão presentes na fixture (`_card_atendimento.html:80,174,432`, `meu_atendimento.html:18,24`). O include de férias fica inativo (`_meu_atendimento_ferias.html:1`).

### F2 — Conferência estática dos seletores

| Pergunta | Caminho | Correspondência no cartão |
|---|---|---|
| 10 | Nativo | Primeiro formulário, radio — linha 115 |
| 11 | Escape | Segundo formulário — linhas 174–178 |
| 12 | Extenso | `input[type=datetime-local]` — linha 152 |
| 13 | Freio | `[data-rel-h]`, `[data-rel-m]` — linhas 126,130 |
| 14 | Extenso com `requestSubmit` | Linha 152 |
| 15 | Freio com `requestSubmit` | Linhas 126,130 |

As URLs correspondem a `app/chamados/urls.py:18,57`. Os identificadores do diálogo correspondem a `app/templates/core/_dialogo.html:119,130,134`. A regularização selecionada corresponde ao formulário Confirmar em `meu_atendimento.html:18`.

A segunda sonda passou a expor explicitamente a aba Pendências antes dos cliques (`test_tela_do_colab_navegador_chromium.py:224`). Correspondência em HTML efetivamente renderizado no Chromium [nao verificado]. [nao verificado]

### F3 — Ordem dos eventos

A sonda começa em outra tarefa, sinalizada por `MessageChannel`, após o despacho completo do `pageshow` inicial. As confirmações e cancelamentos aguardam as microtarefas do diálogo por `Promise.resolve()` (`test_tela_do_colab_navegador_chromium.py:98–150`, `_dialogo.html:223–242`).

### F4 — Achados na produção

- A confirmação da regularização referencia `opt.rotulo` e `p.data_evento` fora do contexto dessas variáveis (`meu_atendimento.html:10,19`).
- Com ausência total de JavaScript, a aba Pendências inicia escondida e seu controle de abertura depende de `trocarAba` (`meu_atendimento.html:65,116,152`). A sonda expõe o painel para exercitar o envio nativo.

### RED e mutantes para o Code

Aplicar individualmente em `app/templates/chamados/meu_atendimento.html`.

| Mutante | Remoção exata | Morte esperada |
|---|---|---|
| Trava programática | Linha 531, `if(!travar()) return;` | `programatico == 1`, teste linha 202 | [nao verificado]
| Liberação no `pageshow` | Linha 541, `if(e.persisted \|\| !enviando) liberar();` | Estado restaurado, teste linha 204 | [nao verificado]
| Trava no evento `submit` | Bloco das linhas 527–529 | Estado enviado, teste linha 200 | [nao verificado]

Na base `1069bf8a6`, a expectativa é de dois envios após os dois toques, com falha nas asserções da trava (`test_tela_do_colab_navegador_chromium.py:200–205`). RED e mortes dos mutantes [nao verificado].

### Verificação local

- AST Python válida. Asserções e `subTest` preservados.
- Fixture inspecionada nos estados inicial e respondido (`test_tela_do_colab_navegador_chromium.py:39–91`).
- `git diff --check` passou, com somente o arquivo autorizado no diff. [nao verificado]

A importação de `django.template` falhou por dependência ausente. Chromium também está ausente do PATH. Execução dos testes, montagem real e certificação [nao verificado]. [nao verificado]

LEI-AKITA juizes novos=0 padrao=n/a (instrumento) — `app/docs/LEIS.md:59,62,139,149`.

## 22/12 16:50 · sessao a9bee5ca4c4a · O199-DEVOLVE-O-BOTAO-DA-FOLGA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar suite e os tres mutantes da volta | onde: app/chamados/tests/test_o199_botao_da_folga.py:129

- **T1:** auxiliar único exclui somente `lido_dp_em`, nome do campo nesta cópia. Preserva todos os demais campos, quantidade e ordem das notas. (`app/chamados/services/nota.py:59`, `app/chamados/tests/test_o199_botao_da_folga.py:129`)
- **T2:** comparação integral da pergunta morta preservada. A fixture cria diretamente as perguntas, sem emitir nota de resposta. (`app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:99`, `app/chamados/tests/test_o199_botao_da_folga.py:295`)
- **T3:** revisão integral concluída. A comparação dos POSTs tardios ocorre após o aceite e a repetição do POST. A classe usa relógio congelado, com dois casos que exercitam explicitamente instantes atrasados e adiantados. Nenhum outro ajuste identificado. (`app/chamados/tests/test_o199_botao_da_folga.py:31`, `:385`, `:457`, `:494`)

**RED-CERTO:** os dois testes continuam exigindo a recusa antes da comparação das notas (`app/chamados/tests/test_o199_botao_da_folga.py:173`). RED na base anterior [nao verificado].

Mutantes novos = 0. Permanecem os três da volta, relativos ao aceite pelo detalhe, à intenção enviada pelo modal e à guarda da pergunta morta (`app/chamados/views.py:534`, `app/chamados/services/fio.py:986`, `:1002`). Execução [nao verificado].

Compilação em memória e verificação isolada do auxiliar passaram. Diff restrito ao arquivo autorizado. Suite Django [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0 e padrao=n/a (instrumento).

## 22/12 16:43 · sessao 7f763952c72a · TELA-DO-COLAB-NAVEGADOR-V2 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED, VERDE e mutantes | onde: app/templates/chamados/meu_atendimento.html:505

## Cura construída

- **D1:** retirada de Confirmar Batidas nas duas telas iniciais, com ajuste do espaçamento. `app/templates/core/dashboard_colaborador.html:109`, `app/templates/core/dashboard_colaborador_v2.html:55`
- **D2:** trava por formulário após as confirmações, incluindo `f.submit()`. O botão exibe Enviando e recupera seu estado no `pageshow`. A intervenção alcança `_dialogo.html` pela instância do formulário. `app/templates/chamados/meu_atendimento.html:505-543`, `app/templates/core/_dialogo.html:228-243`
- **D3:** as duas rotas de bater ponto transportam o destino. O onboarding usa `destino_volta` para validá-lo nas duas conclusões. `app/ponto/views.py:263`, `app/core/views.py:445`, `app/templates/core/onboarding.html:127,328`

LEI-AKITA: origem=app/ponto/views.py:263, testemunha=app/core/respostas.py:32-95, RED=app/core/tests/test_tela_do_colab_navegador.py:35 e app/core/tests/test_tela_do_colab_navegador_chromium.py:77, quem-mais-le=app/core/views.py:269 e app/chamados/views.py:593, juizes novos=0, padrao=Policy Enforcement Point (o gate que APLICA a decisao; o juiz e o Policy Decision Point) (app/docs/GLOSSARIO.md:33)

## RED-CERTO

| Decisão | Vermelho esperado na base |
|---|---|
| D1 | Presença do link que devolve 404. `app/core/tests/test_tela_do_colab_navegador.py:35` |
| D2 | Segundo envio permitido e botão sem feedback. `app/core/tests/test_tela_do_colab_navegador_chromium.py:77` |
| D3 | Origem perdida e conclusões voltando ao dashboard. `app/core/tests/test_tela_do_colab_navegador.py:57,71`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:219` |

Controles escritos para cancelamento, histórico, correção após recarga, ausência de script, acesso direto e destino externo. A prova Chromium observa as cargas POST pelo evento `formdata`, conforme o molde existente, simula o evento de restauração `pageshow` e emprega documentos renderizados novamente para a recarga. `app/core/tests/test_tela_do_colab_navegador_chromium.py:77,184,219`

**Verificação estática:** AST, compilação Python em memória, sintaxe JavaScript em V8 e `git diff --check` passaram nos arquivos alterados. RED executado, VERDE executado, mutantes executados e smoke [nao verificado]. [nao verificado]

## Mutantes para o Code

Patches independentes sobre a cura, com três linhas de contexto.

### M1 — D1, recolocar o link indevido nas duas cascas

Deve morrer em `app/core/tests/test_tela_do_colab_navegador.py:35`.

```diff
--- a/app/templates/core/dashboard_colaborador.html
+++ b/app/templates/core/dashboard_colaborador.html
@@ -118,6 +118,7 @@
       <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#1a1a2e" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="opacity:.3;flex-shrink:0;"><path d="M9 5l7 7-7 7"/></svg>
     </a>
 
+    <a href="{% url 'chamados:regularizacao_painel' colaborador.id %}">Confirmar Batidas</a>
   </div>
 
   <!-- Container Financeiro -->
--- a/app/templates/core/dashboard_colaborador_v2.html
+++ b/app/templates/core/dashboard_colaborador_v2.html
@@ -62,6 +62,7 @@
           <p style="font-size:14px;font-weight:700;color:#1a1a2e;margin:8px 0 0;">Escala</p>
         </a>
       </div>
+      <a href="{% url 'chamados:regularizacao_painel' colaborador.id %}">Confirmar Batidas</a>
     </div>
 
     <!-- Container Solicitacoes -->
```

### M2 — D2, retirar a trava do envio programático

Deve morrer em `app/core/tests/test_tela_do_colab_navegador_chromium.py:77`.

```diff
--- a/app/templates/chamados/meu_atendimento.html
+++ b/app/templates/chamados/meu_atendimento.html
@@ -528,7 +528,6 @@
       if(!e.defaultPrevented && !travar()) e.preventDefault();
     });
     f.submit = function(){
-      if(!travar()) return;
       try {
         enviar.call(f);
       } catch(erro) {
```

### M3 — D2, retirar a liberação no histórico

Deve morrer em `app/core/tests/test_tela_do_colab_navegador_chromium.py:77`.

```diff
--- a/app/templates/chamados/meu_atendimento.html
+++ b/app/templates/chamados/meu_atendimento.html
@@ -538,7 +538,6 @@
     };
     window.addEventListener('pageshow', function(e){
       // A primeira exibicao tambem emite pageshow; pode haver um envio em curso.
-      if(e.persisted || !enviando) liberar();
     });
   });
 })();
```

### M4 — D3, retirar o transporte e o consumo do destino

Deve morrer em `app/core/tests/test_tela_do_colab_navegador.py:57,71` e `app/core/tests/test_tela_do_colab_navegador_chromium.py:219`.

```diff
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -441,10 +441,8 @@
         colaborador = request.user.colaborador
     except Exception:
         return redirect('core:dashboard')
-    from core.respostas import destino_volta
-    destino = destino_volta(request)
     if colaborador.onboarding_completo:
-        return redirect(destino)
+        return redirect('core:dashboard')
 
     # verificar se precisa calibrar escala
     precisa_ancora = False
@@ -462,7 +460,6 @@
         'precisa_ancora': precisa_ancora,
         'termo_versao': TERMO_ATIVO_VERSAO,
         'termo_texto': TERMO_ATIVO_TEXTO,
-        'destino_volta': destino,
     })
 
 
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -11,8 +11,6 @@
 import datetime
 from django.views.decorators.http import require_POST
 from django import forms
-from django.urls import reverse
-from urllib.parse import urlencode
 
 
 # F2.1-B1 — gemeo local periodo_apuracao (corte hardcoded 21) MORTO.
@@ -262,7 +260,7 @@
 @login_required
 def bater_ponto(request, ui_v2=False):
     if hasattr(request.user, "colaborador") and not request.user.colaborador.onboarding_completo:
-        return redirect(f"{reverse('core:onboarding')}?{urlencode({'next': request.path})}")
+        return redirect("core:onboarding")
     try:
         colaborador = request.user.colaborador
     except Exception:
--- a/app/templates/core/onboarding.html
+++ b/app/templates/core/onboarding.html
@@ -114,7 +114,6 @@
 
 <script>
 const csrfToken = '{{ csrf_token }}';
-const destinoVolta = '{{ destino_volta|escapejs }}';
 let stream = null;
 let fotoBlob = null;
 let stepAtual = 1;
@@ -122,12 +121,7 @@
   var b=document.createElement('button');
   b.textContent='Configurar depois';
   b.style.cssText='margin:14px auto 0;display:block;background:none;border:none;color:var(--hx-slate-500);text-decoration:underline;cursor:pointer';
-  b.onclick=function(){
-    fetch('/onboarding/concluir/',{method:'POST',headers:{'X-CSRFToken':csrfToken}}).then(function(r){
-      if(r.ok) window.location.href = destinoVolta;
-      else location.reload();
-    }, function(){location.reload();});
-  };
+  b.onclick=function(){fetch('/onboarding/concluir/',{method:'POST',headers:{'X-CSRFToken':csrfToken}}).finally(function(){location.reload();});};
   document.body.appendChild(b);
 });
 
@@ -325,7 +319,7 @@
         method: 'POST', headers: { 'X-CSRFToken': csrfToken }
       });
       irPara(6);
-      setTimeout(() => window.location.href = destinoVolta, 1500);
+      setTimeout(() => window.location.href = '/', 1500);
     } else {
       mostrarErro(5, j.erro || 'Erro ao aceitar');
     }
```

## 22/12 16:40 · sessao fdbaccf542ce · O199-DEVOLVE-O-BOTAO-DA-FOLGA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suite inteira | onde: app/chamados/services/fio.py:986

LEI-AKITA: origem=POST do fio, testemunha=_e_aceite_de_folga e pergunta_viva, RED=test_o199_botao_da_folga.py:255-261, quem-mais-le=modal e detalhe, juizes novos=0, padrao=juiz unico

## Entrega

- D1 — `app/chamados/views.py:534` restaurado byte a byte ao conteúdo de `1069bf8a6`.
- D2 — `app/chamados/templatetags/chamados_tags.py:314` impede o aceite pelo detalhe.
- D3 — `app/templates/chamados/partials/modal_fio.html:325` envia `aceite_de_folga=1` exclusivamente no formulário da folga.
- D4 — `app/chamados/services/fio.py:986` lê a intenção do POST. A conferência sob trava permanece em `:1004-1006`.
- D5 — `app/chamados/services/fio.py:1002` consulta a vitalidade também para folga em disputa aberta.

Seis linhas adicionadas nos três arquivos de produção, além da restauração do `views.py`.

**Confirmar implausível:** a classificação da folga devolve `impl=None`, conforme `app/chamados/templatetags/chamados_tags.py:212-214`. O modal usa sua própria tag em `app/templates/chamados/partials/modal_fio.html:285`.

## RED-CERTO

| Caso | Teste em `app/chamados/tests/test_o199_botao_da_folga.py` | Motivo esperado do RED |
|---|---|---|
| Hora → folga | :255 | A base aceita a resposta modificada. |
| Folga → hora | :258 | A base interpreta o clique como validação de horário. |
| Pergunta morta, disputa aberta | :261 | A base deixa o ato alcançar a validação. |
| Detalhe | :210 | A base oferece o botão e autoriza o aceite. |

Os testes das trocas utilizam a porta real de resposta do colaborador em `app/chamados/tests/test_o199_botao_da_folga.py:219`. A pergunta morta é preparada como acervo terminal em `:261`, com ocorrência em produção [nao verificado].

## D6 — testes adaptados [nao verificado]

Todos os POSTs de folga pelo modal passam pelo helper em `app/chamados/tests/test_o199_botao_da_folga.py:46`.

Casos anteriormente exercitados pelo detalhe, agora com recusa e fotografia preservada, no mesmo arquivo.

- Botão e destino da Central — `:210`.
- Recusa da declaração — `:292`.
- TXT vigente — `:298`.
- Quatro folgas — `:355`.
- Rollback das irmãs — `:407`.
- Sem dia do fato — `:551`.
- Tranca, folga nova e preexistente — `:603`, `:606`.
- Holerite, folga nova e preexistente — `:609`, `:612`.
- Guarda, folga nova e preexistente — `:615`, `:618`.
- Pendência da principal — `:750`.
- Pendência da irmã — `:763`.
- Data em disputa — `:776`.

Demais casos de POST pelo fio adaptados pelo helper em `:46`.

- Encerramento do dia — `:325`.
- Irmã com carimbo anterior — `:368`.
- POSTs tardios — `:433`.
- Folga declarada previamente — `:459`.
- Ordem RECUSA/SILENCIO — `:483`.
- Reabertura incompleta — `:497`.
- Folga preexistente com TXT livre — `:522`.
- Relavratura com TXT — `:802`.
- Relavratura barrada — `:820`.
- Falha mensal — `:833`.
- Célula editada — `:842`.

Nos dois casos de tranca, a recusa antecipada pelo C6 passa a ser exigida. A asserção do motivo específico continua exercitada pela porta de validação em `app/chamados/tests/test_o199_botao_da_folga.py:584-598`.

CASO-DE-ORIGEM: clique individual encerra as perguntas do dia e declara uma folga, conforme teste em `app/chamados/tests/test_o199_botao_da_folga.py:325`.

## Mutantes

**D2** — deve morrer no teste do detalhe em `test_o199_botao_da_folga.py:210`. [nao verificado]

```diff
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -311,7 +311,7 @@
     from chamados.services.fio import pode_validar_pergunta_no_fio
     from chamados.services.validacao import _e_aceite_de_folga
 
-    return not _e_aceite_de_folga(pergunta) and pode_validar_pergunta_no_fio(pergunta, resposta, ap)
+    return pode_validar_pergunta_no_fio(pergunta, resposta, ap)
 
 
 @register.filter
```

**D4** — deve morrer nos dois testes de troca em `test_o199_botao_da_folga.py:255` e `:258`. [nao verificado]

```diff
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -983,7 +983,7 @@
             from chamados.services.acoes_disputa import acao_validar_pergunta
             from chamados.services.validacao import _e_aceite_de_folga
             from django.db import transaction as _tx_v5
-            folga_avulsa = request.POST.get('aceite_de_folga') == '1'
+            folga_avulsa = _e_aceite_de_folga(_p)
             empresa_id = _p.disputa.colaborador.empresa_id if folga_avulsa else None
             with _tx_v5.atomic():
                 # F5 v5 achado 3 (fechada no fio, CONTRATO-V2 (1)): a listagem, o dono, o estado da disputa (fechada x
```

**D5** — deve morrer no teste da pergunta morta em `test_o199_botao_da_folga.py:261`. [nao verificado]

```diff
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -999,7 +999,7 @@
                 if (_p is None or chamado_que_lista(_p) != ch.pk or _p.disputa.colaborador_id != colaborador.pk
                         or (_p.disputa.fechada_em is not None) != _fechada_na_porta):
                     return _resp_parcial('erro', 'Pergunta invalida.')
-                if (_fechada_na_porta or folga_avulsa) and not pergunta_viva(_p):
+                if _fechada_na_porta and not pergunta_viva(_p):
                     return _resp_parcial('erro', 'Pergunta invalida.')
                 if (_e_aceite_de_folga(_p) != folga_avulsa
                         or (folga_avulsa and _p.disputa.colaborador.empresa_id != empresa_id)):
```

## Conferência

- AST e compilação em memória OK para os cinco arquivos Python autorizados, inclusive `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:144`, cujos testes chamam diretamente a porta e dispensaram alteração.
- Os três mutantes têm alvo único e compilam.
- `git diff --check` limpo. Cinco arquivos modificados, todos dentro do recorte autorizado.
- Aval original localizado em `app/docs/PROMPTS.md:4184`. Registro literal da última volta em `CORTES.md` [nao verificado].

**Execução RED/verde, morte dos mutantes e suíte inteira [nao verificado].** Certificação pendente do Code e do opus final. [nao verificado]

## 22/12 16:31 · sessao 9ae57f5b3729 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: verde | proximo: despachar a ultima volta curta | onde: app/docs/RELATO.md:4

1. **Recorte autorizado.** Os cinco itens restringem o aceite e reutilizam os juízes existentes. Permanecem obrigatórias as recusas de competência entregue, POST direto e demais respostas inválidas. `app/docs/BACKLOG.md:2949`; `app/chamados/juizes.py:936`.

2. **Teto e ordem conferem.** A exceção tem precedente literal na DIA ga/gb. O TUDO-ANDA autoriza construção antecipada em cópia própria. A restrição posterior da DIA-POR-CAUSA-V3 é específica da DIA. `app/docs/PROMPTS.md:4178`, `:3677`; `app/docs/CORTES.md:1191`.

3. **TELA-DO-COLAB:** a emenda é coerente com a ordem original e preserva seu escopo. `app/docs/PROMPTS.md:4185`.

4. **Pronto e opção (b) alcançáveis.** A terceira verificação procedente ou a primeira reprovação final dispara B3. Encerrar sem pouso respeita esse bloqueio. Eventual rejunção exige certificar a árvore resultante. `bin/disjuntor.py:151-152`; `.claude/skills/paradas-e-avais/SKILL.md:20-28`; `.claude/skills/raias-e-pouso/SKILL.md:40-43`.

5. **Nenhum novo `!` necessário para o recorte.** A guarda de competência entregue continua sendo condição de pouso. B3 e B4 estão registrados na fatia 2/3 da O121. A eficácia das guardas na futura árvore permanece [nao verificado]. `CLAUDE.md:193-196`; `app/docs/BACKLOG.md:1414`.

6. **Volta ao chat:** nenhuma divergência de fundo demonstrada. **Correção de referência:** os quatro avais citados constam em `app/docs/PROMPTS.md:3677`, `:4178`, `:4184-4185`. As linhas do `fio.py` do laudo pertencem a outra árvore. Na cópia atual, a validação está em `app/chamados/services/fio.py:943-981`. O diff exato da árvore citada permanece [nao verificado].

## 22/12 15:03 · sessao 9fd4d56dd69b · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: reduzir a entrega conforme o teto de duas voltas e submeter os bloqueios ao Ronald | onde: app/chamados/services/validacao.py:818

## Bloqueios

### B1 — BLOQUEIA. O clique pode decidir uma resposta diferente da exibida

Os formulários de horário e de folga enviam a mesma ação, `validar_pergunta`, e o mesmo identificador de pergunta. A distinção entre os atos é feita pela resposta encontrada no banco durante o POST. `app/templates/chamados/partials/_pergunta_card.html:109-115`, `app/templates/chamados/partials/modal_fio.html:320-326`, `app/chamados/views.py:534-538`.

**Produtor real:** o colaborador pode corrigir sua resposta pela API ou pelo atendimento web enquanto a pergunta estiver viva. `app/api/views.py:2586-2595`, `app/chamados/views.py:1303-1326`, `app/chamados/services/disputa_emissao.py:1688-1740`.

Caminho reproduzível por leitura:

1. O supervisor abre uma pergunta com horário respondido.
2. O colaborador troca a resposta por `FOLGA_CONTESTA`.
3. O supervisor clica no botão anteriormente exibido para validar o horário.
4. O POST identifica a resposta atual como folga e autoriza a declaração do dia, incluindo o encerramento das irmãs. `app/chamados/services/fio.py:986-1009`, `app/chamados/services/validacao.py:624-668`.

A conferência sob trava compara duas leituras realizadas durante o POST. O conteúdo exibido ao supervisor fica fora dessa conferência. A direção inversa também permite que um botão de aceite de folga termine validando um horário. Fere a exigência de aceite individual consciente do aval. `app/chamados/services/validacao.py:818-859`, `app/chamados/services/validacao.py:876-907`.

### B2 — BLOQUEIA. Pergunta retratada pode autorizar a decisão do dia

Na disputa aberta, as duas entradas conferem a listagem da pergunta. A validação confere resposta e validação anterior, mas pode alcançar `_aceitar_a_folga` sem consultar a vitalidade da principal. `app/chamados/views.py:523-538`, `app/chamados/services/fio.py:973-1009`, `app/chamados/services/validacao.py:860-907`.

**Produtor real:** `DisputaSupervisao.remover_motivo` retrata perguntas preservando suas respostas e pode manter a disputa aberta quando existem outros motivos. `app/chamados/models.py:2533-2569`.

A retratação conserva o texto e os instantes de resposta. O C6 considera terminal a identidade retratada. Um POST atrasado pode, entretanto, carimbar essa pergunta, declarar folga e encerrar outras respostas do dia. O retorno negativo de `fechar_por_admin` da principal é ignorado. `app/chamados/models.py:3969-3973`, `app/chamados/models.py:5006-5007`, `app/chamados/juizes.py:1612-1613`, `app/chamados/services/validacao.py:625-676`.

O alcance novo da regressão é a decisão coletiva do dia por uma pergunta que perdeu sua autoridade.

### B3 — BLOQUEIA. A publicação do holerite pode passar entre o veto e a conclusão

A folga individual toma as travas de Empresa e Colaborador. O escritor do holerite publica o lote sob trava da linha de `LoteHolerite`. São autoridades de serialização distintas. `app/chamados/services/validacao.py:830-844`, `app/folha/export.py:599-618`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`.

**Produtor real:** o processamento do lote cria os holerites e, posteriormente, publica o lote. `app/holerite/motor.py:504-511`, `app/holerite/management/commands/processar_lote_holerite.py:127-131`.

No ramo de folga preexistente com célula já em folga:

1. O aceite consulta o veto e encontra o holerite ainda não publicado. [nao verificado]
2. O processamento concorrente publica o lote.
3. O aceite grava as validações e os encerramentos sem uma nova conferência do veto. `app/chamados/services/validacao.py:585-591`, `app/chamados/services/validacao.py:624-667`.

A tranca também possui escritor que altera `PeriodoFechado` sem adquirir `travar_entrega`. `app/ponto/views.py:1388-1393`, `app/ponto/services/fechamento.py:1773-1802`.

A possibilidade de intercalamento está demonstrada pelo código. Ocorrência concorrente em produção [nao verificado].

### B4 — BLOQUEIA. Folga lançada pode ser aceita quando o fato prevalecente é férias

`o_dia_ja_e_folga` verifica a existência de uma linha de folga válida para o vínculo. A precedência de férias sobre folga é uma questão diferente, expressamente prevista no código. `app/ponto/services/declarar_dia.py:61-95`, `app/ponto/precedencia.py:244-271`, `app/ponto/precedencia.py:558-580`.

**Produtor real:** o agendamento de férias admite sobreposição às folgas existentes, preservando as linhas suprimidas. `app/ferias/models.py:432-449`, `app/ponto/precedencia.py:558-580`.

Quando `ja_folga=True`, o aceite pula `checar_declaracao` e, portanto, o veto de precedência. A pergunta de folga e as demais respostas vivas podem ser encerradas como se o dia tivesse sido decidido por folga. `app/chamados/services/validacao.py:591-668`, `app/ponto/services/declarar_dia.py:128-132`.

Além disso, a cura da volta 2 verifica `CelulaDia.trabalha`, sem exigir que o dia tenha deixado de acusar. O contador específico de Cadastro x Realidade continua exigindo `estado == VALIDADA`, enquanto a pergunta validada e materializada retorna `RESOLVIDA`. O item 4 do aval permanece sem garantia nesse ramo. `app/chamados/services/validacao.py:636-649`, `app/chamados/models.py:3714-3716`, `app/chamados/services/vigia_fio.py:271-272`.

Quantidade afetada [nao verificado].

### B5 — BLOQUEIA. O detalhe mantém os cartões das irmãs desatualizados

**Produtor real:** o botão individual do detalhe utiliza HTMX com substituição exclusiva do cartão clicado. A resposta renderiza somente aquela pergunta. `app/templates/chamados/partials/_pergunta_card.html:109-115`, `app/chamados/views.py:407-447`.

O aceite agora encerra várias perguntas. Os cartões vizinhos permanecem exibindo as respostas e os botões anteriores, embora tenham sido encerrados pelo primeiro clique. É uma regressão visual decorrente da ampliação do alcance do ato. `app/chamados/services/validacao.py:523-548`, `app/chamados/services/validacao.py:624-626`.

O modal já renderiza novamente o fio completo. `app/chamados/services/fio.py:866-870`.

## Fila

- **F1 — FILA.** A Central pode oferecer o aceite da principal quando outra pergunta viva do dia tem pendência administrativa ou divergência de data. A porta recusa corretamente o ato inteiro e informa o motivo. A oferta continua baseada na pergunta individual. `app/chamados/services/fio.py:480-494`, `app/chamados/services/validacao.py:604-614`.

- **F2 — FILA.** O recálculo de folga em competência sem TXT permanece sujeito ao processamento após commit. Uma falha nesse processamento pode deixar o fechamento desatualizado após o sucesso do aceite. Esse comportamento vem da porta de fechamento utilizada pela O121. Falha efetiva em produção [nao verificado]. `app/escala/folgas.py:466-467`, `app/ponto/portas/celula.py:1450-1462`, `app/ponto/services/fechamento.py:2319-2352`, `app/ponto/services/fechamento.py:2385-2399`.

- **F3 — FILA.** O memo introduzido na volta 2 atende Central e modal. O detalhe continua consultando a testemunha individualmente por cartão, sem compartilhar o memo. `app/chamados/services/fio.py:533-551`, `app/chamados/services/fio.py:710-711`, `app/chamados/templatetags/chamados_tags.py:161-166`.

- **F4 — FILA.** O lote misto de horário e folga devolve os avisos no JSON, mas a interface apresenta somente a contagem quando alguma validação teve sucesso. O motivo específico do aceite individual fica omitido nesse resultado misto. `app/chamados/views_cobrar.py:227-235`, `app/templates/chamados/partials/_lista_chamados.html:154-168`.

## 1. Escritores, leitores e significados

| Campo | Escritores e leitores conferidos |
|---|---|
| `resposta_colab`, `respondida_em` | Resposta humana, resposta automática, recuperação pela trilha e reabertura. A leitura composta alimenta a tela e o C6. `app/chamados/services/disputa_emissao.py:1700-1740`, `:1834-1892`, `:1934-1975`, `app/chamados/models.py:5150-5163`. |
| `FOLGA_CONTESTA` | Opção das perguntas de horário de entrada, saída e intervalo. O reconhecimento compara o código gravado. `app/chamados/catalogo/perguntas.py:47-61`, `:123-137`, `app/chamados/services/validacao.py:518-520`. |
| `validada_em`, `validada_por` | `_carimbar_validacao` grava o aceite e sua linha `VALIDACAO`. Nova resposta, devolução e reabertura podem desfazê-lo. C6, estado e apresentação leem a composta. `app/chamados/services/validacao.py:164-180`, `:314`, `app/chamados/services/disputa_emissao.py:1713-1715`, `:1834`, `app/chamados/juizes.py:1599-1602`. |
| `materializada_em`, `materializada_por`, `via_resolucao` | `_escrever_carimbo`, pelas portas do modelo. `admin_decidiu` representa encerramento administrativo, inclusive sem batida. `app/chamados/models.py:3724-3742`, `:3796-3800`, `:3950-3984`. |
| `pendencia_admin`, `recusa_motivo` | Materialização de horário inconclusiva e resposta de escape. A guarda visual e a escrita de folga agora consultam a pendência. `app/chamados/services/materializacao.py:1607-1609`, `app/chamados/services/disputa_emissao.py:1719-1732`, `app/chamados/services/validacao.py:604-610`. |
| `data_evento`, `conversa`, `data_conferida_em` | Nascimento, reapontamento e rechaveamento passam pela escrita do dia do fato. A conferência administrativa autoriza a divergência. `app/chamados/models.py:3432-3463`, `app/chamados/services/fio.py:1186-1193`, `:1486`, `app/chamados/services/validacao.py:1254-1260`. |
| `FolgaDia` | Escritores manual e de calendário. O juiz da precedência distingue folga da pessoa e folga vinculada ao calendário. `app/escala/folgas.py:333-336`, `:540-545`, `app/ponto/precedencia.py:244-271`. |
| `CelulaDia.trabalha`, DNA e carimbos de regeneração | A porta de regeneração é a escritora. O aceite verifica se resta célula em trabalho. `app/ponto/portas/celula.py:359-375`, `app/chamados/services/validacao.py:636-649`. |
| Competência, TXT, tranca e holerite | A competência vem da janela do fato. K6 lê a exportação vigente e K9 agrega o holerite publicado da pessoa. `app/ponto/services/fechamento.py:1993-2000`, `:2026-2074`, `app/folha/export.py:700-739`. |

Os carimbos são instantes. `data_evento` representa o dia do turno nas perguntas de fato e o dia civil da emissão nas conversas. A seleção das irmãs exclui conversas, mas a principal ainda é interpretada diretamente por `data_evento`. Produtor de conversa com resposta legal `FOLGA_CONTESTA` [nao verificado]. `app/chamados/juizes.py:346-350`, `app/ponto/services/veredito_celula.py:170-180`, `app/chamados/services/validacao.py:588-597`.

## 2. Demais leitores da guarda e da testemunha

| Leitor | Efeito |
|---|---|
| Modal e detalhe | Oferecem o rótulo **Aceitar folga do dia**. `app/chamados/templatetags/chamados_tags.py:212-214`, `:296-313`. |
| Central | Pode publicar destino `com_botao` para a folga. `app/chamados/services/fio.py:547-554`, `app/chamados/services/tarefa_do_dia.py:1054-1073`. |
| Resolver dia | Exige `aplicavel` ou `ja_satisfeita`. A folga permanece fora da validação de horário. `app/colaboradores/services/calendario.py:126-133`. |
| Contador BUG-PAR | Continua utilizando a testemunha genérica e suas categorias K6. `app/chamados/services/materializacao.py:373-386`. |
| Explicador | Usa os estados de recusa para explicar se houve efeito. `app/chamados/services/explicador.py:121-131`. |
| Guarda de espera e plantio | Consulta o derivador de horário compartilhado. `app/chamados/services/materializacao.py:843-866`. |

## 3. Matriz tela × porta

| Estado | Resultado |
|---|---|
| Aplicável | Guarda permite. A declaração efetiva permanece sujeita à porta do dia. `app/chamados/services/fio.py:494`, `app/chamados/services/validacao.py:615-623`. |
| Inválida | Folga liberada. Horário inválido barrado. `app/chamados/services/fio.py:488-493`. |
| Espera | Guarda esconde. A resposta de folga retorna do derivador antes da lógica de espera de horário. `app/chamados/services/fio.py:485-487`, `app/chamados/services/materializacao.py:711-715`. |
| Indisponível | Guarda esconde. Falha efetiva desse leitor durante um POST de folga [nao verificado]. `app/chamados/services/fio.py:470-487`. |
| Competência entregue | A entrada genérica recusa. A individual aplica a autorização da O121. `app/chamados/services/validacao.py:820-823`, `app/docs/PROMPTS.md:4179`. |
| Sem dia do fato | Recusa antes do carimbo. `app/chamados/services/materializacao.py:902-904`. |
| Pendência administrativa | Principal e irmãs vivas vetam a escrita. Divergência visual residual em F1. `app/chamados/services/validacao.py:604-610`. |
| Já folga | Aceita sem criar outra `FolgaDia`. Relavra quando encontra trabalho. `app/chamados/services/validacao.py:631-667`. |
| Férias | Folga nova consulta a precedência. Folga preexistente apresenta B4. `app/ponto/services/declarar_dia.py:128-132`, `app/chamados/services/validacao.py:615-623`. |
| Holerite publicado | Veto no estado consultado. Corrida demonstrada em B3. `app/ponto/services/fechamento.py:2067-2068`. |
| TXT gerado | Individual permitido quando ausentes os vetos da O121. Tranca e GUARDA_COMPETENCIA com TXT impedem o ato. `app/ponto/services/fechamento.py:2059-2074`. |

## 4. Outras perguntas e atomicidade

- **Mesma folga, viva e respondida:** recebe `VALIDACAO` com autor e fechamento administrativo. `app/chamados/services/validacao.py:529-534`.
- **Hora ou resposta divergente, viva e respondida:** recebe `RECUSA` com o texto anterior e autor, depois `SILENCIO`. A resposta vigente é limpa. `app/chamados/services/validacao.py:537-547`, `app/chamados/services/disputa_emissao.py:1834-1892`.
- **Muda:** segue pela porta de encerramento do dia, com SILENCIO quando ainda estiver viva no momento do fechamento. `app/ponto/services/veredito_celula.py:217-232`.
- **Outro dia, conversa ou pergunta morta:** fica fora da seleção das irmãs. `app/ponto/services/veredito_celula.py:170-180`, `app/chamados/services/validacao.py:596-604`.

A hora recusada permanece no histórico, sem plantio de batida. O último SILENCIO produz `silencio_decidido`, sem ação de responder novamente. O ajudante utiliza diretamente a reabertura, evitando a porta que envia o aviso de resposta recusada. `app/chamados/services/tarefa_do_dia.py:180-194`, `app/chamados/services/validacao.py:537-547`, `:1180-1195`.

Recusa da reabertura, falha da relavratura e recusa da declaração desfazem os carimbos e atos das irmãs pelo rollback. A auditoria geral admite falha de registro, e o recálculo ordinário apresenta a ressalva F2. `app/chamados/services/validacao.py:626-655`, `:683-690`, `app/core/auditoria.py:17-27`.

## 5. Ordem das travas e concorrência

| Concorrência | Resultado |
|---|---|
| Dois cliques individuais | Empresa → Colaborador → Disputas → Chamados → Perguntas. A segunda validação relê o estado vigente. `app/chamados/services/validacao.py:830-882`, `:599-603`, `app/chamados/models.py:3239-3256`. |
| Clique × resposta do colaborador | Compartilham a trava do colaborador. A resposta posterior ao encerramento é recusada pelo C6. Permanece B1 para a resposta alterada antes do POST. `app/chamados/services/disputa_emissao.py:1656-1691`. |
| Clique × geração do TXT | Compartilham a trava de Empresa. A antiga validação coletiva de folga sai antes da escrita. `app/folha/views.py:163`, `app/chamados/services/validacao.py:820-834`. |
| Clique × publicação/tranca | B3. |
| Clique × foto automática do calendário | A variante aditiva trava Empresa e Colaborador. A variante comum começa pela trava do vínculo. Serialização integral com o aceite [nao verificado]. `app/escala/folgas.py:251-284`. |

## 6. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | Reconhecimento da folga, C6 e K6 reutilizados. `app/chamados/services/validacao.py:518-520`, `:585`, `:604`. |
| Segundo escritor | Reutiliza as portas de validação, reabertura, carimbo e declaração. `app/chamados/services/validacao.py:523-548`, `:668-669`. |
| Relógio fora da borda | A compensação RECUSA/SILENCIO utiliza os instantes sob trava e o juiz do último ato. `app/chamados/services/disputa_emissao.py:1855`, `app/chamados/models.py:5219-5264`. |
| Derivação paralela | A testemunha ainda deriva o estado de horário para uma decisão de folga. A divergência de alcance permanece em F1 e B4. `app/chamados/services/materializacao.py:1035-1041`. |
| Teste que não morde | Os testes das demais guardas injetam estados e o teste de desempenho restringe sua captura às fontes K9. `app/chamados/tests/test_o199_botao_da_folga.py:567-574`, `:754-796`. |
| Ordem de trava | Ordem individual corrigida. Pendência B3. |
| Campo com dois significados | Dia civil e dia do turno discriminados por `conversa`. `app/chamados/juizes.py:346-350`. |
| Pouso antes do pré-requisito | Dependência da O121 demonstrada. Ancestralidade e pouso efetivo [nao verificado]. `app/chamados/services/materializacao.py:905-909`, `app/escala/folgas.py:422-470`. |

## 7. Aval x_3

| Item | Veredito |
|---|---|
| (1) | **Parcial.** Guarda de folga recuperada e demais vetos visuais preservados. Pendência da principal e das irmãs conferida na escrita. Permanecem B2 e B3. `app/chamados/services/fio.py:480-494`, `app/chamados/services/validacao.py:604-614`. |
| (2) | **Parcial.** Rótulo correto e tradução da recusa pelo service. B1 e B5 permanecem. `app/chamados/templatetags/chamados_tags.py:212-214`, `app/chamados/services/acoes_disputa.py:68-74`. |
| (3) | **Implementado no caminho ordinário.** Há testes de clique único, fechamento das irmãs, rollback e rejeição de horário inválido. Execução RED/verde [nao verificado]. `app/chamados/tests/test_o199_botao_da_folga.py:196-270`, `:319-341`, `:539-565`. |
| (4) | **Incompleto.** Relavratura acrescentada, porém permanece B4. `app/chamados/services/validacao.py:631-655`, `app/chamados/services/vigia_fio.py:271-272`. |
| (5) | **Parcial.** Validação coletiva de folga barrada. A medida e lista das escalas antigas infratoras entre as 291 respostas estão [nao verificado]. A obra dona consta em `app/docs/BACKLOG.md:2993`. |

Deploy, smoke real e recontagem após o aceite [nao verificado]. [nao verificado]

## 8. Desenho x_4

O desenho (iii) está implementado quanto ao ajudante único, utilização nos dois ramos, seleção do mesmo dia, sequência RECUSA/SILENCIO e rollback. `app/chamados/services/validacao.py:523-548`, `:593-690`.

As diferenças relevantes são a autorização da folga pelo conteúdo encontrado durante o POST, o tratamento especial da folga preexistente com relavratura e a persistência do cartão desatualizado no detalhe. B1, B4 e B5. `app/chamados/services/validacao.py:818-859`, `:631-655`, `app/chamados/views.py:416-447`.

Os REDs descritos no desenho têm cobertura estática dos casos principais. Execução dos onze REDs e dos mutantes propostos [nao verificado].

## 9. Consultas adicionais

Com Empresa carregada, o primeiro acesso às fontes da guarda, por pessoa e competência, tem o seguinte custo estrutural.

| Situação | Consultas da guarda |
|---|---:|
| Sem registro de TXT | 2 |
| TXT vigente fora da guarda fixa | 4 |
| TXT vigente na guarda fixa, sem veto anterior | 9 |

Fontes do cálculo em `app/folha/export.py:700-739`, `app/folha/models.py:203-226`, `app/ponto/services/fechamento.py:1894-1917`, `:2049-2074`.

Na volta 2, a Central e o modal compartilham essas leituras pelo memo. Para as demais perguntas da mesma pessoa e competência, o acréscimo dessas fontes é **zero consultas**. O detalhe continua pagando por cartão. `app/chamados/services/fio.py:533-551`, `:710-711`, `app/ponto/services/fechamento.py:2054-2074`, `app/chamados/templatetags/chamados_tags.py:166`.

O total efetivo das páginas, incluindo carregamentos de relações e outros juízes, permanece [nao verificado]. O teto declarado do modal é 1238 consultas. `app/chamados/tests/test_selo_teto_modal.py:187`.

## 10. Achados da volta 1

| Achado x_5 | Situação neste hash |
|---|---|
| B1 — Aceite coletivo | **Corrigido.** Recusa explícita s

[truncado em 20000 de 24160 caracteres]

## 22/12 14:44 · sessao 35345c43f164 · O121 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: garantir a estabilidade dos insumos entre os ensaios | onde: app/ponto/services/veredito_celula.py:477

## 1. BLOQUEIA — a grade reaproveitada pode ficar desatualizada

O histórico de batidas é carregado uma vez, mas cada grade consulta novamente outros insumos, inclusive células, escalas, DNA, folgas e justificativas. A condição `not flips` garante igualdade dos tipos candidatos, sem garantir igualdade desses insumos. (`app/ponto/services/veredito_celula.py:403-409`, `app/escala/utils.py:1439-1444`, `app/escala/utils.py:1566-1586`, `app/escala/utils.py:1322-1324`)

**Contraexemplo pelo código, com produtor real.**

1. Dia de trabalho com todos os marcos preenchidos, uma batida órfã adicional e batidas manuais. A primeira grade é imperfeita, sem faltantes e sem flips. (`app/escala/utils.py:1990-2015`, `app/ponto/services/simular_dia.py:12-24`, `app/ponto/services/veredito_celula.py:428-434`)
2. Entre os ensaios, o DP aprova uma justificativa pendente. Existe produtor real que aprova mesmo sem materializar saída. (`app/ponto/services/justificativa.py:385-445`)
3. Antes do diff, a segunda grade encontraria a justificativa aprovada, limparia as órfãs e devolveria sucesso sem novas batidas. (`app/escala/utils.py:1322-1324`, `app/escala/utils.py:1386-1391`, `app/ponto/services/veredito_celula.py:478-479`, conforme o fluxo anterior fornecido)
4. Depois do diff, a grade inicial é reaproveitada. Como não há faltantes, nenhuma batida candidata nasce, não há terceiro ensaio e o resultado é `dia ambiguo`. (`app/ponto/services/veredito_celula.py:477-489`)
5. O GET publica essa recusa e esconde Trabalhou. O produtor pode intercalar com a leitura do calendário, que chama o ensaio sem adquirir a trava do colaborador. (`app/colaboradores/views.py:2131-2146`, `app/colaboradores/services/calendario.py:203-227`, `app/templates/ponto/partials/_veredito_dia.html:54-58`)

**Classificação:** regressão de resultado demonstrável pelo fluxo do código. Ocorrência dessa intercalação em produção [nao verificado].

## 2. Produtores, leitores e significado

| Valor | Produtor | Leitor e significado |
|---|---|---|
| `marcos`, `pausas` | `montar_dna` congela o cadastro. `_marcos_do_dia` extrai o DNA ou consulta a escala vigente. | O decisor de flip recebe quatro posições. O preenchimento recebe todas as pausas. `app/ponto/management/commands/gerar_celulas.py:88-109`, `app/ponto/services/veredito_celula.py:27-54` |
| `marcos0` e `m1` | Construtor da régua da grade. | `dia_perfeito` verifica os tipos e `_faltantes_e_ocupantes` identifica os marcos pelos pares tipo/hora. `app/escala/utils.py:1944`, `app/ponto/services/simular_dia.py:12-24`, `app/ponto/services/veredito_celula.py:437-449` |
| `dd0` e `dd1` | Alinhamento, conservação das órfãs e aplicação das coberturas. | O ensaio lê `tipo_dia`, `celulas`, `orfas`, `missing`, `tipo_real` e ocupantes. `app/escala/utils.py:1939-2030`, `app/ponto/services/veredito_celula.py:411-415`, `app/ponto/services/simular_dia.py:12-24` |
| `_ocupantes_ensaio` | A grade registra as instâncias efetivamente casadas aos marcos. | `_novas` utiliza o horário e tipo do ocupante para completar a pausa. `app/escala/utils.py:1881-1884`, `app/escala/utils.py:2227-2228`, `app/ponto/services/veredito_celula.py:447-463` |
| `flips`, `base` e `novas` | `decidir_tipo_estrito`, `com_flips` e `_novas`. | O próprio juiz julga os candidatos. Tela e POST consomem o vencedor. `app/ponto/services/veredito_celula.py:427-491`, `app/ponto/services/simular_dia.py:27-36` |
| Batidas reais | `registrar_batida` cria. `anotar` altera campos. `flip_tipo` encaminha a inversão a essa porta. | `batidas_apuraveis` exclui retratadas. O ensaio ordena e recorta o histórico. `app/ponto/registro_batida.py:223-225`, `app/ponto/registro_batida.py:343-380`, `app/ponto/services/flip_batida.py:75-83`, `app/ponto/turnos.py:3019-3029` |

Os significados da régua publicada e da cadeia de marcos cadastrados são distintos e continuam explícitos no consumidor. (`app/ponto/services/veredito_celula.py:419-449`)

## 3. Equivalência entre os ensaios

| Situação | Resultado da verificação |
|---|---|
| Sem flips, insumos estáveis | Equivalente. A lista candidata preserva as mesmas instâncias e ordem. `app/ponto/services/simular_dia.py:27-36` |
| Dia inicialmente perfeito | Equivalente. O retorno antecipado acontece antes da alteração. `app/ponto/services/veredito_celula.py:414-415` |
| Eco de flush | Equivalente com histórico estável. O produtor recalcula `_eco_flush` a cada pareamento. Havendo flips, inclusive o candidato vazio continua sendo julgado. `app/ponto/turnos.py:362-382`, `app/ponto/turnos.py:1906-1907`, `app/ponto/services/veredito_celula.py:472-477` |
| Carimbos de intrajornada e papel da ata | O pareador escreve esses atributos nas cópias utilizadas por segmento. `app/ponto/turnos.py:1304-1314`, `app/ponto/turnos.py:1950-1965` |
| Relógio | O mesmo `agora` chega às grades. O dia civil deriva desse instante. `app/ponto/services/veredito_celula.py:407-409`, `app/escala/utils.py:2535-2544`, `app/chamados/veredito_lavrado.py:95-104` |
| Memo | O memo dos fechamentos pertence à oferta. O ensaio não o recebe. O cache das razões das órfãs é local à montagem e essas razões não participam de `dia_perfeito`. `app/colaboradores/services/calendario.py:201-216`, `app/escala/utils.py:1036-1058`, `app/ponto/services/simular_dia.py:12-24` |
| Lavra intercalada | A grade produz uma ata em cópia da célula e consulta novamente as atas gravadas. O escritor real da ata é `lavrar_veredito`. Divergência adicional causada especificamente por uma lavra concorrente [nao verificado]. `app/escala/utils.py:2060-2078`, `app/ponto/portas/celula.py:1743-1752` |

## 4. Tela, POST e isolamento dos resultados

Há dois chamadores de produção de `simular_trabalhou` encontrados.

- Calendário, com histórico previamente carregado pela tela. (`app/colaboradores/services/calendario.py:205-211`, `app/colaboradores/services/calendario.py:440-444`)
- `veredito_celula`, que lê sob a trava e recebe o POST avulso ou em lote. (`app/ponto/services/veredito_celula.py:514-547`, `app/ponto/views.py:3630-3633`)

A decisão geométrica continua compartilhada. A equivalência com insumos estáveis permanece coberta pelo teste de integração que compara os candidatos da oferta e da escrita. (`app/ponto/tests/test_veredito_view.py:391-427`)

Os retornos contêm listas mutáveis, referências às batidas reais nos flips e objetos sintéticos nas novas marcas. O GET consulta esses valores, enquanto o POST pode modificar a instância real por `flip_tipo`. Cada chamada produz seu próprio resultado. Contaminação do outro resultado pelos consumidores atuais [nao verificado]. (`app/ponto/services/veredito_celula.py:467-491`, `app/colaboradores/services/calendario.py:212-227`, `app/ponto/services/flip_batida.py:32-35`, `app/ponto/registro_batida.py:363-380`)

## 5. Selo de custo

**O selo morde.**

- Mede o GET autenticado da rota real, envolvendo `simular_trabalhou` com `wraps`. (`app/core/tests/test_selo_performance.py:343-349`, `app/core/tests/test_selo_performance.py:467-481`)
- Confere exatamente quais dias foram ensaiados. Se a oferta parar de ensaiar, a comparação falha. (`app/core/tests/test_selo_performance.py:479-480`)
- Cobra os dois acessos e a inclinação entre eles. Com os números declarados, o cálculo é `max(0, 5, 15, 20) = 20`. (`app/core/tests/test_selo_performance.py:260`, `app/core/tests/test_selo_performance.py:483-493`)
- A retirada de uma grade redundante confere com o fluxo alterado. As contagens efetivas de 60 e 100 consultas permanecem [nao verificado]. (`app/ponto/services/veredito_celula.py:477`, `app/core/tests/test_selo_performance.py:283-288`, `PLANO_PISCADA.md:145`)

Os novos testes de contagem e eco mordem alterações no controle dos ensaios, mas utilizam uma grade substituta. A equivalência sob alteração concorrente do banco permanece descoberta. (`app/ponto/tests/test_resolver_passa_na_frente.py:442-454`, `app/ponto/tests/test_resolver_f1a.py:865-952`)

## 6. FILA — derivação paralela preexistente

`_abs_marcos` encadeia os instantes e resolve a virada da meia-noite por conta própria. Já existe uma autoridade para esse encadeamento, `encadear_marcos`, consumida por `cadeia_do_dia`. As duas implementações estão no caminho real do ensaio. Divergência de resultado entre elas [nao verificado]. (`app/ponto/services/veredito_celula.py:57-80`, `app/ponto/services/veredito_celula.py:419`, `app/escala/utils.py:331-364`, `app/escala/utils.py:1791-1792`)

A duplicação é anterior ao corte apresentado, portanto fica em FILA.

## 7. Demais classes de reprovação

- **Segundo juiz:** nenhum introduzido. O ensaio continua consultando `grade_dia` e `dia_perfeito`. (`app/ponto/services/veredito_celula.py:406-415`)
- **Segundo escritor:** nenhum introduzido. A materialização continua pelas portas existentes. (`app/ponto/services/veredito_celula.py:572-594`)
- **Ordem de trava:** preservada no ato humano, entrega antes do colaborador. (`app/ponto/services/veredito_celula.py:514-524`)
- **Campo com dois significados:** nenhuma alteração de contrato introduzida no retorno da grade. (`app/ponto/services/simular_dia.py:5-24`)
- **Dinheiro errado, alteração indevida de competência exportada ou corrupção persistida:** [nao verificado].

A prioridade é fechar a regressão de releitura demonstrada no item 1 e selá-la pelo produtor real. (`app/ponto/services/veredito_celula.py:477`, `app/ponto/services/justificativa.py:442-445`)

Autenticação do hash contra o Git, execução dos testes e dados de produção [nao verificado]. A revisão foi exclusivamente por leitura da cópia e do diff fornecido. [nao verificado]

## 22/12 14:10 · sessao cbf1865b3367 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · construtor · origem=Code

RESUMO: achado | proximo: sessao executar RED-CERTO, suite inteira e verificacao final | onde: app/chamados/services/validacao.py:818

## Construção

| Decisão | Alteração |
|---|---|
| D1 | Folga exige aceite individual, com recusa anterior às travas da porta. A Central reconta as respostas ainda vivas. `app/chamados/services/validacao.py:818`, `app/chamados/views_cobrar.py:231` |
| D2 | Pendência administrativa e data em disputa impedem o aceite antes do carimbo. `app/chamados/services/validacao.py:603`, `app/chamados/services/fio.py:488` |
| D3 | Folga preexistente com célula de trabalho aciona a relavra compartilhada com `lancar_folga`. Recusa ou falha desfaz o ato. `app/chamados/services/validacao.py:630`, `app/escala/folgas.py:491` |
| D4 | Alvo `u163_pula_k6` atualizado. Outros dois alvos já quebrados na base foram corrigidos. `app/chamados/tests/bug_par_mutantes.py:116`, `:153`, `:158` |
| D5 | Ocultação da mensagem de escape no modal de folga. `app/templates/chamados/partials/modal_fio.html:241`, `:265` |
| D6 | Memo de competência compartilhado durante cada leitura do fio e da lista. `app/chamados/services/fio.py:533`, `:586`, `app/chamados/services/materializacao.py:906` |

## Chamadores

| Chamador | Tratamento |
|---|---|
| `app/chamados/services/fio.py:1008` | Clique individual, já informa `ato_humano=True` para folga. |
| `app/chamados/views.py:537` | Clique individual, já informa `ato_humano=True` para folga. |
| `app/chamados/services/acoes_disputa.py:27` | Encaminha a opção e traduz a recusa em aviso. |
| `app/chamados/services/acoes_disputa.py:466` | Correção de horário. |
| `app/ponto/services/veredito_celula.py:343` | Ato restrito à pergunta de horário. |
| `app/api/foto_recebida.py:96` | Validação automática sujeita à recusa. |
| `app/chamados/views_cobrar.py:226` | Lote sujeito à recusa. |
| `app/chamados/management/commands/validar_classe_a.py:132` | Comando sujeito à recusa. |
| `app/chamados/services/declaracao_texto.py:747` | Aplicação de declaração sujeita à recusa. |
| `app/chamados/services/validacao.py:1353` | Lote classe A sujeito à recusa. |
| `app/chamados/services/vigia_fio.py:271` | Leitor do estado da pergunta. |

## RED-CERTO

Foram acrescentados 13 testes. A tabela indica o motivo esperado do RED. Execução com banco e morte dos mutantes [nao verificado]. [nao verificado]

| Decisão | RED em `app/chamados/tests/test_o199_botao_da_folga.py` |
|---|---|
| D1 | `:576` aceite sem autorização chega à escrita; `:594` lote aceita folgas indevidamente; `:625` contagem inclui resposta encerrada. |
| D2 | `:648` pendência principal ignorada; `:661` pendência da irmã ignorada; `:674` divergência de data permite clique. |
| D3 | `:700` célula continua trabalho e folha antiga; `:718` relavra barrada permite aceite; `:731` falha mensal não impede aceite; `:740` célula editada permanece trabalho. |
| D4 | `:800` alvo literal ausente ou ambíguo. |
| D5 | `:745` modal exibe mensagem de escape. |
| D6 | `:754` quatro perguntas repetem consultas das fontes de competência. |

### D7

Testes antigos ajustados para declarar o ato humano, com suas asserções preservadas em `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py`.

- Aceite decide o dia — `:149`.
- Aceite fecha o chamado — `:164`.
- Quatro irmãs e repetição dos aceites — `:192`, `:201`.
- Recusa do juiz — `:224`.
- Casca apresenta recusa e sucesso — `:301`, `:312`.

Os dois testes de recusa genérica com TXT passam a exigir o novo estado e a mensagem de aceite individual. A asserção do K6 da testemunha foi preservada. `app/chamados/tests/test_o199_botao_da_folga.py:211`, `:449`.

**Pendências fora de ARQUIVOS:**

- `app/chamados/tests/test_implausivel_exige_motivo.py:216` precisa informar `ato_humano=True` para conservar o cenário de aceite.
- `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1647` exige a antiga mensagem de recusa por competência entregue. A nova recusa anterior ao K6 exige adequação da expectativa em `:1649`.

Esses arquivos permanecem sem edição por determinação expressa do brief. A consequência prevista é falha desses testes na inteira [nao verificado]. [nao verificado]

## Dia que ainda acusa

A relavra corrige a célula de trabalho e encaminha o efeito mensal pela rotina existente. Em competência com TXT, a lavra mensal ocorre dentro do ato e propaga falhas. `app/escala/folgas.py:438`, `app/ponto/services/fechamento.py:2318`.

Ainda pode haver acusação por fato independente, como trabalho em dia coberto por ausência aprovada. `app/ponto/supra_juiz.py:486`.

A classificação especial de folga contestada do vigia exige `VALIDADA`. A pergunta aceita e materializada fica `RESOLVIDA`. Assim, eventual acusação restante depende dos destinos existentes de Cadastro x Realidade e Pauta DP. Sem destino reconhecido, pode alcançar o contador `fio_morto`. `app/chamados/models.py:3714`, `app/chamados/services/vigia_fio.py:271`, `:273`, `:438`. Ocorrência em produção [nao verificado].

## Conferência estática

- AST e compilação dos nove arquivos Python alterados concluídas.
- Os 44 alvos de `bug_par_mutantes.py` ocorrem exatamente uma vez, dentro das funções indicadas, e suas fontes mutadas compilam. `app/chamados/tests/test_o199_botao_da_folga.py:800`.
- Os seis patches abaixo compilam em memória nos respectivos arquivos Python.
- `git diff --check` concluído. RED, verde, teto de consultas e inteira [nao verificado]. [nao verificado]

LEI-AKITA origem=app/chamados/services/validacao.py:818, testemunha=app/chamados/services/fio.py:478, RED=app/chamados/tests/test_o199_botao_da_folga.py:576, quem-mais-le=app/chamados/services/acoes_disputa.py:27, juizes novos=0, padrao=Single Writer Principle

## Mutantes

Patches da cura para a versão mutada, com três linhas de contexto. Execução pela sessão [nao verificado].

### D1 — Retirar a exigência individual e restaurar a contagem antiga

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -816,10 +816,6 @@
     par = None
     folga_avulsa = ato_humano and not somente_pergunta
     resposta_de_folga = _e_aceite_de_folga(perg)
-    if resposta_de_folga and not ato_humano:
-        return {'ok': False, 'estado': 'folga_exige_aceite_individual',
-                'msg': 'Aceite a folga do dia no chamado, com um clique por dia.',
-                'erros': []}
     if folga_avulsa and not resposta_de_folga:
         return {'ok': False, 'estado': 'resposta_mudou',
                 'msg': 'A resposta de folga mudou. Recarregue a pergunta.', 'erros': []}
--- a/app/chamados/views_cobrar.py
+++ b/app/chamados/views_cobrar.py
@@ -228,11 +228,8 @@
             validadas += 1
         elif resultado.get('tipo') == 'aviso':
             avisos.append(resultado['msg'])
-    ids_pendentes = {p.pk for p in pendentes}
-    ainda_pendentes = sum(p.pk in ids_pendentes and _pergunta_respondida(DecisaoPergunta.composta(p))
-                          for p in _vivas_de(d))
     return JsonResponse({'ok': validadas > 0, 'validadas': validadas,
-                         'avisos': avisos, 'pendentes': ainda_pendentes})
+                         'avisos': avisos, 'pendentes': len(pendentes) - validadas})
 
 
 # A SEGUNDA COPIA DO MOTIVO SAIU DAQUI (02/10). Havia DUAS strings `MOTIVO_FORA_DE_A` com textos
```

### D2 — Retirar as guardas administrativa e de divergência de data

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -601,16 +601,6 @@
                 p.disputa.chamado_id, p.chamado_destino_id, *(p.chamados_relacionados_ids or ()))],
             abertas_do_colaborador=True, perguntas=[p.pk for p in perguntas])
         vivas = [p for p in candidatas if pergunta_viva(p)]
-        for p in [perg, *vivas]:
-            if p.pendencia_admin:
-                return {'ok': False, 'estado': 'folga_recusada',
-                        'msg': ('Nao aceitei a folga em %s: resolva a pendencia do admin da pergunta #%s (%s) '
-                                'no chamado.' % (dia_br, p.pk, p.recusa_motivo or p.get_pendencia_admin_display())),
-                        'erros': []}
-            motivo = _data_em_disputa(p)
-            if motivo:
-                return {'ok': False, 'estado': 'folga_recusada',
-                        'msg': 'Nao aceitei a folga em %s: %s.' % (dia_br, motivo), 'erros': []}
         if not ja_folga:
             pre = checar_declaracao(colaborador=colab, dias=[dia], tipo='folga', ato_humano=ato_humano)
             if not pre['aceitos']:
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -485,7 +485,7 @@
     if estado in {'espera_declarado_x_gravado', 'indisponivel',
                   'bloqueada_competencia_entregue', 'bloqueada_sem_dia_do_fato'}:
         return False
-    if estado in ('invalida', 'bloqueada_competencia', 'bloqueada_data'):
+    if estado in ('invalida', 'bloqueada_competencia'):
         from chamados.services.validacao import _e_aceite_de_folga
 
         # F6 continua permitindo o toque de horário. Para a folga, o estado
```

### D3 — Pular a relavra da folga preexistente

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -633,7 +633,7 @@
             from escala.servico_jornada import escala_vigente
 
             trabalho = CelulaDia.objects.filter(colaborador=colab, data=dia, trabalha=True)
-            relavrada = trabalho.exists()
+            relavrada = False
             if relavrada:
                 try:
                     ec = escala_vigente(colab, dia)
```

### D4 — Restaurar o alvo inexistente

```diff
--- a/app/chamados/tests/bug_par_mutantes.py
+++ b/app/chamados/tests/bug_par_mutantes.py
@@ -113,8 +113,8 @@
                              V + 'test_matriz_linha1_entregue_fora163_recusa_estado_proprio_esconde_validar'),
     # E4C-F4 (CORTE-U163-NO-K6): o antigo `f1_testemunha_sem_irma` virou mutante EQUIVALENTE (a guarda consulta toda
     # metade; a irma nao e mais procurada) e saiu (L-111). Em seu lugar, um mutante por sitio da cura.
-    'u163_pula_k6': (MAT, 'k6_consulta_a_pergunta', 'if p is None or p.motivo in _PAR_DO_INTERVALO:\n        return p is not None',
-                     'if p is None or p.motivo in _PAR_DO_INTERVALO:\n        return p is not None and not no_universo_163(p)',
+    'u163_pula_k6': (MAT, 'k6_consulta_a_pergunta', 'return p is not None and p.motivo in _PAR_DO_INTERVALO',
+                     'return p is not None and p.motivo in _PAR_DO_INTERVALO and not no_universo_163(p)',
                      K163 + 'test_RED_u163_par_entregue_l1_nada_grava'),
     'u163_l1_no_pendente': (MAT, 'respostas_intervalo_recusadas_paridade',
                             "        if e['estado'] in (BLOQUEADA_COMPETENCIA_ENTREGUE, BLOQUEADA_SEM_DIA_DO_FATO):",
```

### D5 — Restaurar a mensagem de escape

```diff
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -238,7 +238,7 @@
             <div style="border:1px solid #dc2626;background:#fef2f2;border-radius:5px;padding:6px 8px;margin-top:4px;">
               <div style="font-size:10px;color:#991b1b;font-weight:700;">&#9888; {{ perg.estado_aplicacao.detalhe }}</div>
             </div>
-            {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'invalida' and not perg|e_aceite_de_folga %}
+            {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'invalida' %}
             <div role="status" style="font-size:10px;color:#991b1b;margin-top:4px;">{{ perg.estado_aplicacao.detalhe }}</div>
             {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'ja_satisfeita' %}
             <div style="border:1px solid #0ea5e9;background:#f0f9ff;border-radius:5px;padding:6px 8px;margin-top:4px;">
@@ -262,7 +262,7 @@
             <div style="border:1px solid #dc2626;background:#fef2f2;border-radius:5px;padding:6px 8px;margin-top:4px;">
               <div style="font-size:10px;color:#991b1b;font-weight:700;">&#9888; {{ perg.estado_aplicacao.detalhe }}</div>
             </div>
-            {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'invalida' and not perg|e_aceite_de_folga %}
+            {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'invalida' %}
             <div role="status" style="font-size:10px;color:#991b1b;margin-top:4px;">{{ perg.estado_aplicacao.detalhe }}</div>
             {% elif perg.estado_aplicacao and perg.estado_aplicacao.estado == 'ja_satisfeita' %}
             <div style="border:1px solid #0ea5e9;background:#f0f9ff;border-radius:5px;padding:6px 8px;margin-top:4px;">
```

### D6 — Descartar o memo na consulta da autoridade

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -903,8 +903,7 @@
             if p.data_evento is None:
                 return BLOQUEADA_SEM_DIA_DO_FATO, 'Pergunta #%s sem dia do fato; nada gravado' % p.pk
             from ponto.services.fechamento import motivo_que_barra_ato_humano
-            motivo = motivo_que_barra_ato_humano(colaborador, p.data_evento,
-                                                **({'memo': memo} if memo is not None else {}))
+            motivo = motivo_que_barra_ato_humano(colaborador, p.data_evento)
             if motivo:
                 return 'bloqueada_competencia', motivo
             continue
```

A cura está na cópia de construção. Certificação RED-CERTO e APROVA-DIFF [nao verificado].

## 22/12 14:03 · sessao 5d8679ba53b2 · O121 · construtor · origem=Code

RESUMO: verde | proximo: Code medir D3 e certificar RED/mutantes | onde: app/core/tests/test_selo_performance.py:287

**D1 cumprida.** O reuso depende da lista inteira `flips` estar vazia. Entre as contas há somente leituras e preparação dos candidatos. O pareador reinicia `_eco_flush` a cada passagem. (`app/ponto/services/veredito_celula.py:411`, `app/ponto/turnos.py:365`, `:2491`).

**D2 executada.** 44 testes passaram no recorte local (`app/ponto/tests/test_resolver_f1a.py:62`).

| Caso | Grade antes | Depois |
|---|---:|---:|
| Preenchimento sem flip (`:865`) | 3 | 2 |
| Dia perfeito (`:879`) | 1 | 1 |
| Flip sem solução (`:890`) | 4 | 4 |
| Flip incompleto com eco (`:893`) | 3 | 3 |

RED observado pela contagem `3 != 2`. Os quatro casos conferem também o resultado do simulador. Os três últimos caracterizam comportamento preservado (`app/ponto/tests/test_resolver_f1a.py:865`).

**D3 construída.** O selo cobra as consultas por pendência e verifica os dias efetivamente ensaiados no GET medido. Teto original 55, constante nova 0. (`app/core/tests/test_selo_performance.py:260`, `:287`, `:444`). Contagens reais em banco [nao verificado].

### Mutante A

Reusar a grade inicial inclusive no candidato com flip. Morre pela contagem do caso sem solução e pela resposta divergente do flip incompleto (`app/ponto/tests/test_resolver_f1a.py:946`, `:948`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -474,7 +474,7 @@
         # Sem flips, a grade inicial ja julgou este candidato. Com flips,
         # ate o candidato vazio precisa rejulgar: o ensaio anterior pode
         # ter remarcado ecos de flush nas instancias compartilhadas.
-        m1, dd1 = _grade(base) if flips else (marcos0, dd0)
+        m1, dd1 = marcos0, dd0
         if _perfeito(m1, dd1):
             vencedor = (fl, []); break
         falt, ocupantes = _faltantes_e_ocupantes(m1, dd1)
```

### Mutante B

Repetir sempre a conta. Morre com `3 != 2` (`app/ponto/tests/test_resolver_f1a.py:877`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -474,7 +474,7 @@
         # Sem flips, a grade inicial ja julgou este candidato. Com flips,
         # ate o candidato vazio precisa rejulgar: o ensaio anterior pode
         # ter remarcado ecos de flush nas instancias compartilhadas.
-        m1, dd1 = _grade(base) if flips else (marcos0, dd0)
+        m1, dd1 = _grade(base)
         if _perfeito(m1, dd1):
             vencedor = (fl, []); break
         falt, ocupantes = _faltantes_e_ocupantes(m1, dd1)
```

AST e compile em memória passaram nos três arquivos autorizados. Medição D3, inteira e certificação final pendentes [nao verificado].

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:477, testemunha=app/ponto/services/simular_dia.py:5, RED=app/ponto/tests/test_resolver_f1a.py:877, quem-mais-le=app/colaboradores/services/calendario.py:207/:210; app/ponto/services/veredito_celula.py:547; app/chamados/tests/e3_lu3_apoio.py:156, juizes novos=0, padrao=fitness function / selo

_6525 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
