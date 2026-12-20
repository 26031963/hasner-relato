# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 11:50** · publicado em **20/12/2026 11:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 11:50 · sessao d3cb7108dc06 · AVISO-ABONO-EM-DIA-TRABALHADO · leitura · origem=Code

RESUMO: continuar | proximo: fechar o retorno JSON das três ações pelo tratador existente | onde: app/templates/ponto/ausencias.html:314

## 1. Bloqueio da g3

**B3 confirmado. Deve bloquear o pouso.** (`CLAUDE.md:162-167`) [nao verificado]

| Gesto | Comportamento confirmado |
|---|---|
| Usuário autorizado a visualizar, sem permissão de edição, seleciona e pede aprovação | A porta devolve 403 com `erro`; o middleware acrescenta `mensagem`; a tela lê exclusivamente `msg`. `app/ponto/views.py:2360-2362`, `app/core/middleware.py:18-41`, `app/templates/ponto/ausencias.html:314-317` |
| O mesmo usuário pede cancelamento | A tela descarta o JSON e recarrega silenciosamente. `app/templates/ponto/ausencias.html:284-293` |
| DP seleciona A válida e B já rejeitada e confirma cancelamento | A é cancelada, B conta como falha e a mensagem do resultado parcial é descartada. `app/ponto/views.py:2460-2487`, `app/templates/ponto/ausencias.html:292` |

**A main já apresenta os dois defeitos.** Nos anexos x_5 e x_6, aprovação e rejeição leem somente `d.msg`, enquanto cancelamento descarta a resposta inteira. O delta x_3 acrescenta tratamento de promessa rejeitada. B3 antecede a g3 e permanece funcionalmente equivalente nas situações demonstradas. (`app/templates/ponto/ausencias.html:292`, `:314-345`)

Há produtores em portas reais. As permissões são distintas, podem ser administradas pelo quadro e a lista oferece seleção e ações a quem possui somente visualização. (`app/colaboradores/migrations/0038_acoes_classe2_residuais.py:8-9`, `app/core/views_quadro.py:43-45`, `app/ponto/views.py:2185-2189`, `app/templates/ponto/ausencias.html:117-124`, `:151`)

Ocorrências efetivas, usuários atingidos e frequência em produção são [nao verificado].

O PRINCIPIO estabelece dois critérios independentes, regressão criada pela volta e bug provado no caminho da fatia. B3 satisfaz o segundo. A cadeia de resposta das ações é precisamente a que D2 modificou. A LEI-AKITA 6 manda curar o bug provado nesse caminho, e a emenda vigente admite prova pela porta de produção. (`CLAUDE.md:24-25`, `:162-168`, `app/docs/BACKLOG.md:3376`)

## 2. Comparação com a g2

As causas imediatas são distintas.

- **B1 da g2:** perda da recusa crítica anterior. A g3 preserva o motivo original antes de acrescentar o aviso de abono. (`app/ponto/views.py:2616-2624`, `app/core/respostas.py:158-160`)
- **B2 da g2:** exceção técnica interrompe o lote e rejeita a promessa antes de chegar ao toast. A g3 acrescenta a recuperação. (`app/ponto/views.py:2385-2398`, `app/templates/ponto/ausencias.html:320-332`)
- **B3 da g3:** a promessa resolve com JSON, mas o consumidor perde seu conteúdo. (`app/templates/ponto/ausencias.html:292`, `:314-317`)

B2 e B3 convergem no mesmo tratador da tela, o que favorece uma única correção localizada. (`app/templates/ponto/ausencias.html:314-345`)

Pelos resumos fornecidos, o disparo automático da PARADA 3(c) sequer ocorreu. Os bloqueios caíram de dois para um e o arquivo do `onde:` mudou. Repetição de vermelhos na inteira [nao verificado]. (`CLAUDE.md:212-217`)

## 3. Caminho

**DECIDIDO PELA LEI LEI-AKITA 6 e PRINCIPIO 7b: CONTINUAR | contestavel.** (`CLAUDE.md:24-25`, `:162-168`)

A entrega de aviso permanece no escopo registrado da fatia 2. O conserto restante cabe no tratamento da resposta da tela, preservando as decisões e contagens das portas existentes. (`app/docs/BACKLOG.md:2920`, `app/ponto/views.py:2385-2411`, `:2427-2487`)

As três ações devem passar pelo `toastLoteERecarregar`, que já existe e concentra toast, histórico e recarga. A casa também possui `showToast`, com o adaptador `hxToast`, e tratamento global de erros HTMX. Os lotes usam `fetch`, portanto os eventos HTMX não recebem suas respostas. (`app/templates/ponto/ausencias.html:314-345`, `app/templates/core/_dialogo.html:26-87`, `:245`)

**O que pesa contra continuar:** B3 é anterior à obra, e D2 delimita a recuperação originalmente pedida a HTML e rede, preservando o sucesso do cancelamento. Isso restringe a cura ao consumidor compartilhado. (`app/docs/LEIS.md:59-62`, `app/templates/ponto/ausencias.html:292`)

O corte de medição do impacto também merece registro. O dossiê original menciona 14 colaboradores para o aviso de abono. O impacto específico de B3 em colaboradores, dias e minutos é [nao verificado]. (`app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:2920`)

## 4. Menor conjunto de mudanças

Dois arquivos bastam pela leitura.

| Arquivo | Mudança |
|---|---|
| `app/templates/ponto/ausencias.html:314-322` | Consumir os campos existentes do contrato JSON, `msg`, `mensagem` e `erro`. Usar o mesmo texto no toast imediato e no histórico, respeitando `ok`. |
| `app/templates/ponto/ausencias.html:284-293` | Encaminhar a resposta do cancelamento ao tratador comum. Preservar a recarga imediata no sucesso e apresentar o resultado quando houver falha. |
| `app/ponto/tests/test_aviso_abono_portas_f2.py:468-580` | Ampliar o smoke existente para transportar status HTTP real e múltiplos IDs. Hoje o arranjo admite um ID e fabrica a resposta JSON com status 200. |

A origem da deficiência está no consumidor. As portas já fornecem os motivos e os contadores, e o middleware já fornece `mensagem` para as recusas. (`app/ponto/views.py:2360-2362`, `:2410-2411`, `:2480-2487`, `app/core/middleware.py:18-41`)

### REDs que faltam

**RED 1 — Recusa de permissão.** Com usuário que tenha `ver_ausencias` sem `editar_ausencias`, abrir a lista, selecionar uma ausência e confirmar Aprovar ou Cancelar. Para rejeição, chamar a função pelo arranjo existente do smoke, pois a barra oferece somente Aprovar e Cancelar. (`app/templates/ponto/ausencias.html:117-124`, `:336`, `app/ponto/tests/test_aviso_abono_portas_f2.py:550-552`)

Exigir a resposta real 403, toast de erro com `Acesso negado.`, uma recarga, o mesmo texto no documento recarregado e consumo de `ausenciaLote`. Hoje a aprovação perde o texto e o cancelamento descarta a resposta. (`app/ponto/views.py:2360-2362`, `:2415-2418`, `:2455-2457`, `app/templates/ponto/ausencias.html:212-216`, `:292`, `:314-317`)

**RED 2 — Cancelamento parcial.** Lançar A e B por portas reais, abrir a lista, cancelar B por outra operação, selecionar A+B no documento anterior e confirmar Cancelar. Exigir A cancelada, B preservada, `ok=false`, `canceladas=1`, `falhas=1` e apresentação do `msg` real antes e depois da recarga. Hoje o texto é descartado. (`app/ponto/views.py:2562-2569`, `:2460-2487`, `app/templates/ponto/ausencias.html:292`)

São vermelhos previstos por inspeção. Execução efetiva [nao verificado].

Depois da cura, seguir os portões de mão única, com prova dos REDs, mutantes, censo, verificação Codex, inteira da junção e opus final. (`CLAUDE.md:146-150`, `:158-174`)

## 5. Fila de x_1

**Nenhum dos dois itens demonstrou obrigação adicional antes do pouso.** [nao verificado]

- **FILA 1 → ESMERIL.** O problema de exceções dentro do próprio tratador existe na cadeia da promessa. Porém, as três portas devolvem objetos JSON. Produtor real de `null` ou falha efetiva de `history.replaceState` [nao verificado]. (`app/ponto/views.py:2410`, `:2444`, `:2486`, `app/templates/ponto/ausencias.html:314-345`)
- **FILA 2 → ESMERIL.** A tentativa de recarga está implementada. Sessão invalidada ou indisponibilidade total da rede podem impedir o GET atualizado. A violação demonstrada do contrato D2 nesses cenários permanece [nao verificado]. (`app/templates/ponto/ausencias.html:317-321`, `app/core/signals.py:46-53`, `app/static/sw.js:28-49`)

A destinação segue o PRINCIPIO vigente para os achados restantes. (`CLAUDE.md:166-170`)

Identidade dos HEADs por Git, execução dos testes e ocorrência dos contraexemplos em produção permanecem [nao verificado]. [nao verificado]

## 20/12 11:49 · sessao 389bad8b57a6 · - · - · origem=Ronald (tmux)

**B3 confirmado pelo código; recomendo manter o bloqueio e continuar com correção pontual.** O PRINCIPIO bloqueia bug provado no caminho da fatia, independentemente de ser anterior à volta (CLAUDE.md:162-167). B3 atinge diretamente as respostas das três ações alteradas pela g3 (app/templates/ponto/ausencias.html:292,314-345).

- O perfil com visualização e sem edição é possível pelas permissões distintas e pelo quadro administrativo. A lista só exige visualização e exibe seleção, Aprovar e Cancelar (app/colaboradores/migrations/0038_acoes_classe2_residuais.py:8-9, app/colaboradores/mixins.py:322-330, app/core/views_quadro.py:43-45, app/ponto/views.py:2065-2070,2185-2189, app/templates/ponto/ausencias.html:117-124,151).
- As três portas retornam 403 com `erro`. O middleware acrescenta `mensagem`, enquanto o tratador lê `msg` e o consumidor posterior exige texto (app/ponto/views.py:2360-2362,2415-2418,2455-2457, app/core/middleware.py:19-43, app/config/settings/base.py:62, app/templates/ponto/ausencias.html:212-216,314-317).
- Cancelamento parcial é reproduzível sem concorrência. Lance A e B, cancele B, mantenha a lista sem filtro de status, selecione ambas e confirme Cancelar. A recebe a decisão, B conta como falha e o texto retornado é descartado pela tela (app/ponto/views.py:2248-2262,2461-2487, app/ponto/turnos.py:3474-3497, app/templates/ponto/ausencias.html:147-151,292).
- Main já contém ambas as falhas, conforme os hunks de x_5 e x_6. O delta x_3 acrescenta recuperação de promessas rejeitadas, sem corrigir o consumo de JSON válido. Portanto B3 não nasce nem cresce funcionalmente na g3. Ocorrência concreta em produção [nao verificado].
- B2 g2 e B3 g3 atingem o retorno da tela, com causas imediatas diferentes. B2 envolve exceção técnica e promessa rejeitada. B3 envolve promessa resolvida cujo resultado é lido incorretamente ou descartado (app/ponto/views.py:2385-2398, app/templates/ponto/ausencias.html:292,314-345).
- O RED mínimo usa requisições reais Django, com permissão efetivamente limitada e com cancelamento parcial por registros produzidos pelas portas. Reutiliza o smoke existente e exige texto exato imediato, texto uma vez após GET, estado consumido, um POST e uma recarga. O arranjo precisaria transportar status HTTP e aceitar múltiplos IDs (app/ponto/tests/test_aviso_abono_portas_f2.py:468-569). Rejeição é acionada diretamente pelo smoke porque a barra só oferece Aprovar e Cancelar (app/templates/ponto/ausencias.html:117-124,336, app/ponto/tests/test_aviso_abono_portas_f2.py:550-552). Execução do RED [nao verificado].

O gatilho formal de laço também merece registro. Os laudos g2 e g3 apresentam arquivos diferentes no `onde:` e redução de dois bloqueios para um, sem suites consecutivas vermelhas informadas. A condição automática da PARADA 3(c) não está satisfeita (CLAUDE.md:212-217). A comparação solicitada pode ser decidida pela lei viva.

## 20/12 11:49 · sessao 1d483f425b08 · - · - · origem=Ronald (tmux)

**O tratador existente basta.** O ponto comum é `toastLoteERecarregar`, que já concentra apresentação, persistência no histórico e recarga. Aprovar e rejeitar passam por ele, cancelar descarta o JSON válido. (`app/templates/ponto/ausencias.html:292`, `:314-345`)

- O componente compartilhado `hxToast` adapta o `showToast` único. O tratador global de erros acompanha eventos HTMX, enquanto os lotes usam `fetch`. (`app/templates/core/_dialogo.html:26-87`, `:245`)
- O middleware já normaliza as recusas HTTP acrescentando `mensagem`. O reparo mínimo seria consumir `msg`, `mensagem` e `erro` no tratador local, persistindo o mesmo texto mostrado, e fazer as três ações passarem por ele. (`app/core/middleware.py:19-44`, `app/templates/ponto/ausencias.html:314-345`)
- Preservar a recarga imediata do cancelamento bem-sucedido, conforme D2 do brief fornecido. O erro do cancelamento deve ter a mesma recuperação das outras ações. (`app/templates/ponto/ausencias.html:292`)

**RED por gesto real**

1. Usuário autorizado a visualizar, sem permissão de edição, abre a lista e tenta cada ação. Capture a resposta HTTP 403 da própria porta. Verifique o texto exato da recusa no toast imediato e após a recarga, com consumo da chave. (`app/colaboradores/mixins.py:322-331`, `app/ponto/views.py:2360-2362`, `:2415-2418`, `:2455-2457`)
2. Abra a lista com duas ausências aprovadas, selecione ambas, cancele B por outra operação e envie o lote A+B. Deve aparecer a mensagem real de resultado parcial, com uma cancelada e uma falha. (`app/ponto/views.py:2460-2487`)
3. Estenda o smoke existente para transportar o status HTTP real e selecionar múltiplos IDs. A sonda hoje fabrica uma resposta HTTP 200 para o JSON e admite somente um ID. (`app/ponto/tests/test_aviso_abono_portas_f2.py:510-546`). Vermelho efetivamente executado [nao verificado].

O PRINCIPIO distingue regressão criada de bug provado no caminho da fatia. B3 pertence ao caminho de tratamento diretamente tocado pelo D2, embora seja anterior. Recomendo continuar com esse conserto localizado. (`CLAUDE.md:162-170`, `app/templates/ponto/ausencias.html:292`, `:332`, `:345`)

Os dois itens de fila permanecem fora do bloqueio. JSON `null` e falha de `history.replaceState` não têm ocorrência demonstrada [nao verificado]. A recuperação diante de indisponibilidade completa da navegação depende de conectividade e sessão, com ocorrência concreta [nao verificado]. (`app/templates/ponto/ausencias.html:314-321`, `app/static/sw.js:28-49`). O impacto em colaboradores e dias também é [nao verificado].

## 20/12 11:49 · sessao f6b05b8225b1 · - · - · origem=Ronald (tmux)

**CONTINUAR**, pelo critério do PRINCIPIO 7b. O tratamento do retorno do lote é parte da cadeia modificada pela fatia. Bug provado nesse caminho bloqueia independentemente de constituir regressão. A prova por porta de produção dispensa comprovação de ocorrência histórica em produção. CLAUDE.md:24-25, CLAUDE.md:162-170.

Pesa contra continuar a literalidade do D2, que trata especificamente HTML e rede, preservando o sucesso do cancelamento. A correção deve limitar-se ao retorno da tela e conservar esse caminho de sucesso. LEIS.md:59-62.

O disparo automático do LACO não ocorreu pelos resumos fornecidos, pois o arquivo mudou e os bloqueios caíram de dois para um. CLAUDE.md:211-218. A comparação expressamente pedida continua cabível.

O corte de medição do impacto consta em CORTES.md:736, com registro ainda aberto em BACKLOG.md:2964. O dossiê original indica 14 colaboradores, mas a quantidade atingida pelo B3 é [nao verificado]. BACKLOG.md:2920.

Os itens de fila sem produtor demonstrado ou fora da entrega obrigatória seguem ao ESMERIL. O pouso exige volta, revisão Codex, inteira, mutantes, censo, opus final e linha LEI-AKITA, conforme CLAUDE.md:58-60, CLAUDE.md:146-150 e CLAUDE.md:158-174. [nao verificado]

## 20/12 11:47 · sessao d8465808cea4 · O38 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: corrigir a testemunha do inline e o desfecho sem plantio | onde: app/chamados/views_cobrar.py:227

## 1. Censo das portas

Censo dos chamadores de produção na cópia examinada.

| Autoridade chamada | Chamador | Consumo do retorno |
|---|---|---|
| `validar_pergunta` | app/chamados/services/acoes_disputa.py:21 | Lê `estado`, `ok`, `msg`, `irmas`. |
| Idem | app/chamados/services/acoes_disputa.py:460 | Correção administrativa lê `ok`, `erros`, `msg`. |
| Idem | app/chamados/services/declaracao_texto.py:747 | Propaga `ok`, `estado`, `msg`, `erros`, `desfecho`. |
| Idem | app/ponto/services/veredito_celula.py:310 | Converte para a tupla própria da grade. |
| Idem | app/api/foto_recebida.py:96 | Conta `ok`. |
| Idem | app/chamados/management/commands/validar_classe_a.py:132 | Conta `ok` e `estado`. |
| `acao_validar_pergunta` | app/chamados/views.py:534 | Recebe a resposta HTTP. |
| Idem | app/chamados/services/fio.py:891 | Recebe a resposta HTTP. |
| Idem | app/chamados/views_cobrar.py:226 | Recebe o dicionário. |
| Idem | app/chamados/services/validacao.py:1253 | Recebe o dicionário. |
| `materializar_perguntas_validadas_da_disputa` | app/chamados/services/validacao.py:878 | Consome erros, reusos e desfechos. |
| Idem | app/chamados/services/fio.py:952 | Consome contadores e erros. |
| Idem | app/chamados/services/acoes_disputa.py:166 | Consome contadores e erros. |
| Idem | app/chamados/management/commands/backfill_fio_morto_e4b.py:235 | Descarta o retorno. |
| `_materializar_uma` | app/chamados/services/validacao.py:686 | Confere os carimbos do par e recolhe o mapa. |
| Idem | app/chamados/services/validacao.py:856 | Recolhe o mapa. |
| Idem | app/chamados/services/materializacao.py:1977 | Testa valor booleano e recolhe o mapa. |
| Idem | app/chamados/services/materializacao.py:2513 | Testa valor booleano e agrega o mapa. |
| Idem | app/chamados/services/passivo_validado.py:633 | Testa valor booleano. |

São 19 sítios de chamada. O reexport pelo módulo `models` também permanece disponível em app/chamados/models.py:5590.

Nenhum desses consumidores exige identidade com `True` ou `False`, desempacota diretamente o novo `Resultado(int)` ou o serializa. As comparações booleanas continuam funcionando. A casca tem deliberadamente dois tipos de retorno, definidos pelo retorno do callback injetado. app/chamados/services/acoes_disputa.py:34; app/chamados/services/materializacao.py:2128.

A correção da grade desempacota a tupla de **outra função**, `acao_corrigir_resposta`, cujo contrato permanece preservado. app/ponto/services/veredito_celula.py:305.

## 2. Correspondência entre desfecho e escrita

| Entrada | Resultado efetivo |
|---|---|
| Par do intervalo gravado pela irmã | O laço conserva o desfecho anteriormente recolhido e pula a pergunta já materializada. app/chamados/services/materializacao.py:2505 |
| Irmã puxada pela principal | O mapa da irmã é incorporado após o savepoint bem-sucedido. app/chamados/services/materializacao.py:1977,1993 |
| Savepoint desfeito | `_validar_o_par` descarta o resultado e os relatos locais. A recusa por competência recebe desfecho próprio. app/chamados/services/validacao.py:683 |
| Batida encontrada durante a corrida | O escritor devolve a existente sem a marca de criação. O materializador registra reaproveitamento. app/ponto/registro_batida.py:193; app/chamados/services/materializacao.py:1692,1735 |
| `data_hora` | Classifica criação ou reaproveitamento pela marca do escritor. Continua sujeito à aprovação pelo juiz do lastro. app/chamados/services/materializacao.py:1867,2213 |
| `escolha` | Pode resolver a pergunta sem criar batida. app/chamados/services/materializacao.py:1871 |
| `declara_falta` | Pode criar ausência pelo escritor próprio. Resposta sem correspondência no mapa resolve sem criar ausência. app/chamados/services/materializacao.py:1065 |
| Aceite de folga | Folga nova e folga existente retornam `resolvida_sem_batida`. A recusa anterior ou durante a escrita retorna `recusada`. app/chamados/services/validacao.py:543,577,595,625,642 |
| Competência aprovada | F6 recusa a criação administrativa. Para uma declaração de hora sem resolução terminal, a validação pode ser devolvida. app/ponto/registro_batida.py:205; app/chamados/services/validacao.py:296 |
| Competência entregue | K6 continua sendo consultado nas metades do intervalo, inclusive na reconferência posterior ao ato. app/chamados/services/validacao.py:815,859 |
| Espera do aval 163 | A espera antecipada recusa antes do carimbo. A espera tardia desfaz o plantio e preserva o motivo que sustenta a espera. app/chamados/services/validacao.py:796; app/chamados/services/materializacao.py:2191,2286 |
| Disputa fechada | O detalhe recusa. O fio admite a pergunta viva, reconferida sob trava, com `sem_reabrir=True`. A grade também transmite esse parâmetro. app/chamados/views.py:527; app/chamados/services/fio.py:871; app/ponto/services/veredito_celula.py:314 |

Nenhuma alteração nova no escritor de batidas ou no veto de competência aparece no delta fornecido. A integridade financeira efetiva da produção permanece [nao verificado].

**FILA F1 — A âncora reaproveitada ainda produz trilha de criação.** Uma âncora `data_hora` confirmada no instante de uma entrada já existente pode receber `batida_reaproveitada`, enquanto a ocorrência anexada ao chamado afirma que a batida foi criada. O produtor de âncoras existe em produção. app/chamados/services/disputa_emissao.py:1546; app/ponto/registro_batida.py:193; app/chamados/services/materializacao.py:1833,1867.

## 3. `sem_plantio`

O valor é o fallback quando a pergunta não aparece em nenhum mapa de desfechos e seu carimbo de materialização estava vazio na fotografia anterior à validação. app/chamados/services/validacao.py:822,881.

Pode surgir quando:

- Outro ato materializa a pergunta antes de ela ser selecionada pelo laço. app/chamados/services/materializacao.py:2392,2505.
- A pergunta deixa de ter validação vigente antes da reconferência do laço. app/chamados/services/materializacao.py:2510.
- O escopo do plantio muda, provocando a saída da iteração sem publicação de desfecho. Nesse caso há um erro associado. app/chamados/services/materializacao.py:2497.

**BLOQUEIA B1 — O fallback pode afirmar uma validação que já foi desfeita.**

Contraexemplo pelo código:

1. O detalhe valida uma pergunta de escolha. O primeiro `atomic` registra a validação, e o plantio da escolha fica para o laço posterior. app/chamados/services/validacao.py:824,852,878.
2. Entre os dois atos, a supervisão reabre o questionário. Uma pergunta respondida com `materializada_em=None` continua corrigível. A reabertura retira resposta e validação. app/chamados/views.py:1467; app/chamados/juizes.py:1698,1966; app/chamados/services/disputa_emissao.py:1832,1891.
3. O laço da primeira requisição já não seleciona a pergunta. O desfecho cai em `sem_plantio`. A releitura de `validada_em` ocorre, mas o resultado final pode continuar `ok=True`, com “Pergunta validada.” app/chamados/services/materializacao.py:2397; app/chamados/services/validacao.py:882,883,951.

A janela concorrente está demonstrada pela separação das transações. Sua ocorrência concreta em produção está [nao verificado].

## 4. Mudança da condição de recusa

Há uma regressão possível no outro sentido, incluída em B1.

Considere uma escolha respondida e uma irmã cuja competência aprovada impede o plantio. Entre a validação da escolha e o início do laço, outro ato da disputa materializa a escolha. O primeiro ato encontra somente a irmã recusada. Pela condição anterior, o carimbo final da escolha tornava falso o último termo da recusa. Pela nova condição, `sem_plantio` com erros verdadeiros devolve `nao_gravou`, podendo atribuir à escolha o erro da irmã. app/chamados/services/validacao.py:878–924; x_7_delta.patch.

Uma pergunta adicional ainda viva pode manter a disputa aberta durante essa sequência. app/chamados/models.py:2137.

O caminho inverso, com desfecho de sucesso preservado e carimbo posteriormente retirado, depende da intervenção concorrente efetivamente admissível naquele estado [nao verificado].

## 5. Mensagem de reuso

- A descoberta inicial de batida existente conserva a mensagem. A descoberta pelo dedup do escritor passa também a produzi-la. app/chamados/services/materializacao.py:1570,1735.
- A recusa pelo escritor, incluindo competência ou colisão, sai antes da mensagem. Para disputa administrativa, o escritor devolve `None` com o conflito. app/ponto/registro_batida.py:210,220; app/chamados/services/materializacao.py:1698–1734.
- Uma batida devolvida por chave exata pode estar retratada. A mensagem de reuso é inserida antes dessa verificação. app/ponto/registro_batida.py:200; app/chamados/services/materializacao.py:1735–1743.
- A reprovação posterior pelo juiz ou pelo carimbo desfaz a escrita, mas a lista Python de avisos não participa do rollback. app/chamados/services/materializacao.py:2213,2258,2277.

**FILA F2 — Reuso prematuro.** Uma batida reaproveitada posteriormente reprovada pode deixar uma mensagem afirmando que a pendência foi encerrada. O `finally` transfere o aviso para `reusos` mesmo quando `_materializou` é falso. Uma validação bem-sucedida de outra pergunta da disputa pode propagar esse aviso contraditório. app/chamados/services/materializacao.py:2275–2292; app/chamados/services/validacao.py:954.

O consumidor do prefixo `__REUSO__` é `_materializar_uma`. Os consumidores subsequentes recebem o texto sem o prefixo, pela lista `reusos`. app/chamados/services/materializacao.py:2277–2281.

## 6. Lote, inline e consumidores de tela

O lote continua contando pela validação composta efetivamente existente. O inline passou a contar pelo `ok` retornado. Ambos usam `desfecho` para identificar ausência de criação de batida. app/chamados/services/validacao.py:1260; app/chamados/views_cobrar.py:227.

**BLOQUEIA B2 — O inline conta uma validação efetiva como pendente.**

Uma âncora `data_hora` em competência aprovada pode conservar sua validação e receber `ok=False`, `desfecho='recusada'`. O inline seleciona perguntas vivas respondidas sem restringir o tipo a `hora`. Depois do ato, incrementa `pendentes` por diferença aritmética, embora a validação tenha ficado e o C6 retire a pergunta da fila de validação. app/chamados/services/disputa_emissao.py:1546; app/chamados/services/validacao.py:196,910,924; app/chamados/views_cobrar.py:174,227–234; app/chamados/juizes.py:1605.

**BLOQUEIA B3 — A interface inline perdeu o aviso da irmã recusada.**

O novo RED do inline exige simultaneamente uma validação bem-sucedida e a presença do aviso da irmã. O JSON satisfaz essa exigência. O JavaScript, ao receber `ok=True`, apresenta somente `validadas` e `pendentes`, descartando todos os avisos. Antes, o retorno `aviso` levava o leitor ao ramo que mostrava o motivo. A cura regrediu a testemunha visível nesse cenário. app/chamados/tests/test_validar_diz_o_desfecho.py:193; app/chamados/views_cobrar.py:227–234; app/templates/chamados/partials/_lista_chamados.html:156,167; x_7_delta.patch.

| Leitor do front | Campos efetivamente consumidos |
|---|---|
| Preview do lote | `validadas`, `recusados`, `nao_gravados`, incluindo motivo. app/templates/chamados/partials/_lote_preview.html:6–9 |
| Inline | `validadas`, `pendentes`, `avisos` apenas no ramo de falha. Não apresenta `nao_gravados`. app/templates/chamados/partials/_lista_chamados.html:150–168 |
| Copiloto | `validadas`, `recusados`. Recebe `nao_gravados` da API, sem apresentá-lo. app/chamados/views_cobrar.py:285; app/templates/core/_copiloto.html:254–256 |

**FILA F3 — O título mistura resultados distintos.** “Validadas sem gravar o ponto” é literalmente aplicável à ausência de batida nova naquele toque, mas reúne recusa, reaproveitamento e resolução legítima sem batida. A pergunta já materializada pode inclusive ter sido absorvida por ausência. app/templates/chamados/partials/_lote_preview.html:9; app/chamados/services/validacao.py:946–949; app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:575.

A premissa sobre escolha no lote precisa de ressalva. `classe_do_lote` exclui escolhas da classe A. Elas podem chegar ao `nao_gravados` do inline, mas não ao lote normal por essa classificação. app/chamados/services/validacao.py:1250,1365–1371.

## 7. Permissões de aplicar declaração pelo fio

| Guarda | Detalhe | Fio/modal |
|---|---|---|
| Gestor | `_is_gestor` | `_is_gestor` |
| Departamento dono | `pode_agir_chamado` | `pode_agir_chamado` |
| Identidade do chamado | PK de chamado local | PK e colaborador do fio |
| Disputa aberta | A aplicação de texto não exige | A aplicação de texto não exige |

Referências: app/chamados/views.py:389,443,511,693,903; app/chamados/services/fio.py:824–836; app/chamados/utils.py:68.

As duas portas chegam à mesma aplicação, que reconfere sob trava a proposta, o fato e o followup. app/chamados/services/acoes_disputa.py:57; app/chamados/services/declaracao_texto.py:680–701.

O detalhe possui adicionalmente `ticket_id_glpi__isnull=True`, ausente do fio. Um chamado GLPI de módulo elegível, com a proposta aceita, seria alcançável pelo fio e recusado pelo detalhe. A existência desse produtor específico está [nao verificado]. app/chamados/views.py:393; app/chamados/services/fio.py:830.

## 8. Escape, dados pessoais e deploy [nao verificado]

Os novos textos de template usam interpolação Django normal. O toast utiliza `textContent`. Não encontrei inserção HTML crua nos trechos alterados. app/templates/chamados/partials/_lote_preview.html:9; app/templates/chamados/partials/modal_fio.html:493; app/templates/core/_dialogo.html:37.

**FILA F4 — O motivo pode expor conteúdo cru e traduzir incorretamente a causa.** O catálogo preserva texto desconhecido integralmente. O materializador inclui conteúdo da exceção na lista de erros, e a nova apresentação do lote imprime o motivo. Uma exceção contendo dado pessoal poderia aparecer na tela. Ocorrência concreta com dado pessoal [nao verificado]. app/chamados/catalogo/recusa.py:95–105; app/chamados/services/materializacao.py:2270; app/templates/chamados/partials/_lote_preview.html:9.

A mesma regra de catálogo contém outro contraexemplo preciso. A recusa genérica de uma pergunta `hora` por reprovação do juiz contém `nao gerou batida`. O catálogo casa essa expressão com `NAO_GERA_BATIDA` e explica que a resposta escolhe posto. A grade e a aplicação de texto passam a receber essa tradução. app/chamados/services/materializacao.py:2220; app/chamados/catalogo/recusa.py:60; app/ponto/services/veredito_celula.py:317; app/chamados/services/declaracao_texto.py:750. A reprodução existente força a reprovação por dublê do juiz. app/chamados/tests/test_hx_materializa_depois_julga.py:28.

Compatibilidade durante o deploy: [nao verificado]

- Template novo com processo antigo pode exibir `falta validar:  (PK)`, pois o contexto antigo não contém `marco`. app/templates/chamados/partials/modal_fio.html:493; x_7_delta.patch.
- Processo novo com template antigo conserva a frase antiga e omite a apresentação detalhada do motivo do lote. x_7_delta.patch.
- Formulário novo do modal com processo antigo envia uma ação que cai em “Nada a fazer.” app/chamados/services/fio.py:1028; x_7_delta.patch.

A estratégia real de publicação simultânea dos arquivos está [nao verificado].

## 9. RED, mutantes, voltaB e h4

### Força dos testes adaptados [nao verificado]

- **voltaB:** mantém a prova de que a resposta composta chega à casca correta. O dublê ganhou o retorno exigido pelo inline. O teste nunca provava a escrita efetiva da batida. app/chamados/tests/test_e4c_f5_voltaB_sitios.py:176.
- **h4:** conserva a prova do horário corrigido, da validação composta, do ato de absorção e da trilha. A frase nova é compatível com a existência anterior do carimbo de absorção. app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:560–590.

**FILA F5 — Estados artificiais em dois componentes dos REDs.**

| Teste | Conferência do estado | [nao verificado]
|---|---|
| Hora grava / escolha aceita | Tipos e motivos admissíveis pelo catálogo. app/chamados/catalogo/perguntas.py:88; app/chamados/tests/test_validar_diz_o_desfecho.py:106 |
| Reuso da irmã | Produção admite disputa agregada e batida existente. O teste comprova também o vínculo da origem. app/chamados/services/disputa_emissao.py:580; app/chamados/tests/test_validar_diz_o_desfecho.py:124 |
| Lote / inline | O cenário de irmã validada e recusada é compatível com C7. Entretanto, a âncora do segundo cenário nasce artificialmente com data do fato e chamado de categoria `Ausencia`. A porta real exige `ancora_limbo` e cria conversa com a data da emissão. app/chamados/tests/test_validar_diz_o_desfecho.py:57,181; app/chamados/services/disputa_emissao.py:1483,1547; app/chamados/models.py:3443 |
| Competência / declaração | A recusa F6 e a devolução da validação são caminhos reais. app/ponto/registro_batida.py:205; app/chamados/services/validacao.py:296 |
| Modal aplica declaração | Há produtor de texto livre pelo app e produtor de chamado anterior ao repasse para a disputa. app/api/views.py:970; app/ponto/management/commands/detectar_ausencias.py:705,818 |
| Modal lista duas PKs | A terceira pergunta usa `sem_posto` como `escolha/Confirma`. O catálogo produz `posto_dropdown`, cuja resposta exige ID entre as opções. app/chamados/tests/test_validar_diz_o_desfecho.py:285; app/chamados/catalogo/perguntas.py:36; app/chamados/services/disputa_emissao.py:1626 |

Assim, a prova da âncora da classe A nas condições exatas da porta real e a prova do terceiro estado do último teste têm lacunas. [nao verificado]

O fechamento após o primeiro lote obedece ao C7 existente. Uma pergunta que conserva validação deixa de ser viva mesmo quando não materializada. A recusa de `responder_automaticamente` em disputa fechada também preexistia à O38. app/chamados/models.py:2137; app/chamados/juizes.py:1605; app/chamados/services/disputa_emissao.py:1929; x_7_delta.patch.

### Placar fornecido

| Mutante | Falha registrada | Avaliação |
|---|---|---|
| M1 | Hora/escolha e controle h4 | Coerente com regressão das frases. |
| M2 | Reuso da irmã | Coerente com apropriação indevida da mensagem. |
| M3 | Lote e inline | Coerente com contagem pelo tipo do aviso. |
| M4 | Competência/declaração | Coerente com tradução da recusa. |
| M5 | Modal aplica declaração | Coerente com regressão da porta. |
| M6 | Lista das duas PKs | Coerente com regressão do conteúdo apresentado. |
| M7 | Reuso e controle das três portas | Coerente com regressão de reuso. |
| M8 | Competência/declaração | Coerente com regressão dessa mensagem. |
| M9 | Modal aplica declaração | Coerente com regressão do formulário ou da porta. |

Fonte das falhas: x_4_placar.txt:3–11. Correspondência exata de cada mudança mutante com a asserção que falhou [nao verificado].

**FILA F6 — Certificação dos mutantes incompleta para conferência independente.** O mutante denominado M7 pelo construtor da dz2 restaura a exigência de disputa no template. Entretanto, no placar, M7 derruba os testes de reuso e M9 derruba o teste do modal. Os patches efetivamente executados e as mensagens de falha não foram fornecidos. x_2_construtor.md; x_4_placar.txt:9–11. [nao verificado]

O placar informa controle verde de 277 testes, RED com oito falhas e todos os nove mutantes mortos. A volta informa 20.989 testes, zero vermelhos, zero fora da catraca e Ruff verde. x_4_placar.txt:1–11; x_5_volta.txt:1. Execuções e causas exatas das falhas [nao verificado]. [nao verificado]

## 10. Juízes e desenho do retorno

- **Segundo juiz:** o mapa registra o resultado da execução do escritor existente, sem redefinir K6, F6, C6 ou C7. app/chamados/services/materializacao.py:1692,2213,2258.
- **Derivação paralela:** a distinção criação/reaproveitamento usa `criada_neste_toque`, emitida pelo chokepoint. app/ponto/registro_batida.py:226; app/chamados/services/materializacao.py:1692.
- **Dois significados:** `ok` a

[truncado em 20000 de 25117 caracteres]

## 20/12 11:46 · sessao f0c9c057fb28 · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: tratar as respostas JSON de erro e preservar o retorno do lote | onde: app/templates/ponto/ausencias.html:314

## 1. Os bloqueios de x_8

**B1 — RESOLVIDO.** Refiz o contraexemplo do terceiro atestado da competência.

- Sem batida, o terceiro lançamento produz o alerta médico e uma linha de recusa do tipo `aviso`.
- Com batida apurável, produz o mesmo alerta médico, acrescenta o aviso de abono à tela e grava exatamente uma linha com o motivo anterior.
- O motivo é capturado antes de acrescentar o aviso de abono. O envelope respeita a lista explícita de recusas.

(`app/ponto/views.py:2605-2624`, `app/core/respostas.py:158-160`)

**B2 — RESOLVIDO no cenário definido pelo brief.** Refiz o contraexemplo do lote A, B, C.

1. A é aprovada e sua transação termina.
2. B é aprovada dentro do atomic, mas a consulta do aviso levanta `RuntimeError`. B sofre rollback.
3. C permanece pendente, pois a exceção interrompe o lote.
4. Recebendo HTTP 500 em HTML, o JavaScript entra no tratador de falha, apresenta o aviso de possível gravação parcial e solicita a recarga.

(`app/ponto/views.py:2385-2398`, `app/templates/ponto/ausencias.html:314-332`, `app/ponto/tests/test_aviso_abono_portas_f2.py:311-329`)

A ocorrência dessa exceção técnica em produção é [nao verificado].

## 2. As quatro combinações de `lancar_ausencia`

Para a tabela, S significa `Ausencia lancada para <nome>.`, A representa o conjunto dos alertas anteriores e B representa o texto informativo do abono.

| Alerta anterior | Aviso de abono | Main | Código novo | Linhas de recusa main → novo |
|---|---|---|---|---|
| Não | Não | Sucesso, S | Sucesso, S | 0 → 0 |
| Não | Sim | Sucesso, S | Sucesso, S + B | 0 → 0 |
| Sim | Não | Aviso, S + A | Aviso, S + A | 1 → 1, motivo S + A |
| Sim | Sim | Aviso, S + A | Aviso, S + A + B | 1 → 1, motivo S + A |

Comparação com a main pelo hunk fornecido de `app/ponto/views.py:2601` e código novo em `app/ponto/views.py:2616-2624`. A semântica das recusas está em `app/core/respostas.py:154-160`.

Mesmo quando existem dois alertas anteriores, a lista explícita contém uma única recusa, com os dois motivos concatenados, preservando o comportamento da main. (`app/ponto/views.py:2598-2624`)

Para os leitores das linhas:

- Porta, usuário, objeto, tipo e motivo têm a mesma origem. `colab` e `dia` continuam ausentes neste lançamento específico. (`app/core/recusa_critica.py:70-85`)
- O parser continua recebendo o mesmo formato. A contagem por usuário, porta e data local da linha permanece equivalente. (`app/core/recusa_critica.py:45-49`, `:108-123`)
- O consumidor específico do Resolver continua filtrando sua própria porta. (`app/core/recusa_critica.py:126-130`, `app/api/views_mensageria.py:1886`)

A igualdade dos registros efetivamente produzidos em produção é [nao verificado].

## 3. Respostas das três ações em lote

### Comportamento da tela

| Resultado do pedido | Aprovar | Rejeitar | Cancelar |
|---|---|---|---|
| HTTP 500 HTML | Toast de falha, recarga em 900 ms | Igual | Igual |
| HTTP 403 HTML | Toast de falha, recarga em 900 ms | Igual | Igual |
| HTTP 403 JSON da própria view | Toast de erro sem o texto da recusa, recarga | Igual | Recarga imediata, sem mensagem |
| Redirecionamento ao login com HTML | Toast de falha, tentativa de recarga | Igual | Igual |
| POST interrompido pela rede | Toast de falha, tentativa de recarga | Igual | Igual |
| JSON normal com `ok=false` | Toast de erro com `msg`, recarga | Igual | Recarga imediata, sem mensagem |
| JSON normal com `ok=true` | Toast de sucesso com `msg`, recarga | Igual | Recarga imediata |

Fontes: `app/ponto/views.py:2359-2487`, `app/templates/ponto/ausencias.html:284-345`, `app/templates/core/_dialogo.html:26-45`, `:245`.

A barra da tela possui botões de aprovação e cancelamento. O RED chama diretamente a função de rejeição, que existe nesse template. (`app/templates/ponto/ausencias.html:117-124`, `:336`, `app/ponto/tests/test_aviso_abono_portas_f2.py:550-552`)

### O que fica gravado

- **Aprovação:** cada item concluído permanece aprovado. Exceção dentro do atomic novo desfaz o item corrente. (`app/ponto/views.py:2385-2398`)
- **Rejeição:** cada item concluído permanece rejeitado, com o motivo acrescentado à descrição quando fornecido. A decisão é atômica por item. (`app/ponto/views.py:2427-2439`, `app/ponto/services/ausencia.py:1235-1282`)
- **Cancelamento:** cada item concluído fica rejeitado, preservando o documento, com descrição e carimbos da decisão. Uma exceção posterior ao término de `decidir` pode encontrar o item corrente já gravado. (`app/ponto/views.py:2461-2479`, `app/ponto/services/ausencia.py:1285-1328`)
- **403 produzido pelo gate de permissão, CSRF recusado ou autenticação interceptada antes da view:** nenhum item do pedido é decidido. (`app/ponto/views.py:2360-2364`, `:2415-2418`, `:2455-2457`, `app/core/views.py:1210-1219`, `app/config/settings/base.py:59-60`)
- **Falha de rede ou HTTP 500 genérico:** o código da tela desconhece quantos itens chegaram a ser processados. A mensagem de possível gravação parcial é adequada a essa incerteza. (`app/templates/ponto/ausencias.html:320-321`)

### B3 — BLOQUEIA — Respostas JSON de erro ficam sem comunicação utilizável

Há produtor real de um JSON que o tratador não sabe apresentar.

**Contraexemplo 1:** usuário com `ver_ausencias`, sem `editar_ausencias`, abre a lista, seleciona uma ausência e pede aprovação. A lista possui gate de visualização separado e oferece checkbox e botão de aprovação. (`app/ponto/views.py:2065-2070`, `:2185-2189`, `app/templates/ponto/ausencias.html:117-124`, `:151`)

A view devolve HTTP 403 com:

```json
{"ok": false, "erro": "Acesso negado."}
```

(`app/ponto/views.py:2360-2362`)

O middleware acrescenta `mensagem`, enquanto o tratador lê exclusivamente `msg`. O toast recebe `undefined` e o estado persistido também fica sem texto utilizável. Após a recarga, a condição `lote.msg` impede sua exibição. (`app/core/middleware.py:18-41`, `app/templates/ponto/ausencias.html:314-317`, `:212-216`)

A mesma resposta é produzida pelas portas de rejeição e cancelamento. As permissões podem ser alteradas pela porta administrativa real. (`app/ponto/views.py:2415-2418`, `:2455-2457`, `app/core/views_quadro.py:43-45`)

**Contraexemplo 2:** selecionar A e B para cancelamento, com A válida e B já rejeitada por outra operação. A é cancelada e o servidor devolve `ok=false`, `canceladas=1`, `falhas=1`. O texto explica a falha parcial, mas o JavaScript descarta a resposta inteira e recarrega silenciosamente. (`app/ponto/views.py:2460-2487`, `app/templates/ponto/ausencias.html:292`)

Os dois caminhos já apresentavam essa deficiência na main, conforme os hunks de `app/templates/ponto/ausencias.html:283` e `:313` em x_1. Classifico o conjunto como um bloqueio novo no laudo pelo critério de bug demonstrável com produtor em porta real. O brief específico de B2 cobre HTML e falha de rede. A ocorrência concreta dessas recusas em produção é [nao verificado].

### FILA 1 — O tratador de falha não cobre exceções do próprio tratador de sucesso

O segundo argumento de `.then(toastLoteERecarregar, falhaLoteERecarregar)` trata a rejeição da promessa anterior. Uma exceção levantada dentro de `toastLoteERecarregar` produz outra promessa rejeitada, sem tratamento posterior. (`app/templates/ponto/ausencias.html:314-332`, `:345`)

**Contraexemplo:** receber JSON válido contendo `null`. A leitura de `d.msg` levanta antes do agendamento da recarga. Uma exceção de `history.replaceState` também interromperia o caminho antes de `setTimeout`. As três views normais devolvem objetos JSON, de modo que produtor real de `null` ou ocorrência da exceção do navegador em produção é [nao verificado]. (`app/ponto/views.py:2410`, `:2444`, `:2486`, `app/templates/ponto/ausencias.html:314-317`)

### FILA 2 — A mensagem genérica pressupõe que o GET seguinte será utilizável

**Contraexemplo:** uma sessão de staff é invalidada por outro login. O POST pode receber HTML de login ou uma recusa CSRF. O toast genérico aparece, mas a recarga da lista pode levar ao dashboard e depois ao login. Nesse caso, o lote foi barrado antes de decidir qualquer item e a lista ainda não está disponível para conferência. (`app/core/signals.py:46-53`, `app/ponto/views.py:2185-2189`, `app/core/views.py:137-138`, `:1210-1219`, `app/templates/ponto/ausencias.html:320-321`)

Com a rede inteiramente indisponível, o service worker tenta a navegação pela rede e recorre ao cache ou a um erro de rede. Portanto, chamar `location.reload()` não garante uma lista atualizada. (`app/static/sw.js:28-49`)

O texto genérico atende ao D2 do brief, mas sua instrução de conferir a lista depende de autenticação e conectividade. A apresentação efetiva nesses cenários é [nao verificado].

## 4. Recarga e histórico

No caminho normal de aprovação, rejeição e falha tratada:

1. O toast imediato é apresentado.
2. `history.replaceState` grava `ausenciaLote` na entrada corrente.
3. O GET posterior carrega o template.
4. O `DOMContentLoaded` apaga a chave antes de apresentar o toast recuperado.

Assim, há duas apresentações durante o fluxo completo, uma imediata e uma após a recarga. A apresentação recuperada acontece uma vez por estado consumido. (`app/templates/ponto/ausencias.html:204-216`, `:314-321`)

O estado `ausenciaEditada` é consumido separadamente, e o deep-link `_abrir_volta` continua sendo interpretado. (`app/templates/ponto/ausencias.html:205-221`)

`replaceState` opera na entrada corrente do histórico. Depois do consumo, voltar a uma entrada já processada não encontra `ausenciaLote` para reapresentar. Para documentos restaurados pelo BFCache, existe ainda o `pageshow` que solicita nova recarga. (`app/templates/ponto/ausencias.html:214-216`, `app/static/pwa.js:431`, `app/templates/base.html:20`)

O smoke testa a chave consumida e a recarga. Ele desabilita `pwa.js` e não executa uma navegação de ida e volta pelo histórico. Restauração efetiva pelo navegador, inclusive após redirecionamento ao login, [nao verificado]. (`app/ponto/tests/test_aviso_abono_portas_f2.py:468-487`, `:551-569`)

## 5. Escritores, origens e leitores

### Dados persistidos

| Campo ou valor | Escritor ou origem | Leitores relevantes |
|---|---|---|
| `status` | `criar_ausencia` e `mudar_estado` | Gate, decisões, aviso. `app/ponto/services/ausencia.py:627-631`, `:1158-1177`, `:262` |
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Criação, edição e derivação do modelo | Cobertura, aviso, folha e auditoria. `app/ponto/services/ausencia.py:627`, `:803-824`, `:275`, `app/ponto/models.py:883-929` |
| `efeito`, `fim`, `medico` | Cadastro de `TipoAusencia` | Catálogo vigente, aviso e alerta médico. `app/ponto/views_tipos_ausencia.py:72-86`, `app/ponto/services/ausencia.py:1987`, `:268`, `app/ponto/models.py:855`, `app/ponto/services/alertas_ausencia.py:48` |
| `colaborador`, `colaborador_id`, `nome` | Criação da ausência e cadastro do colaborador | Consulta de batidas, agrupamento por colaborador, texto. `app/ponto/services/ausencia.py:627`, `:276`, `app/colaboradores/services/colaborador.py:126`, `app/ponto/views.py:2390`, `:2409` |
| `timestamp`, `tipo`, `aprovada`, `retratada_em` da batida | `registrar_batida`, triagem e retratação | Universo apurável e pareamento. `app/ponto/registro_batida.py:221`, `:398`, `app/ponto/services/triagem_batida.py:725`, `app/ponto/turnos.py:2992-3025` |
| `data_turno` | Geometria do turno | `batidas_do_dia_turno`. `app/ponto/turnos.py:330`, `:1177`, `:3436` |
| `situacao` | Porta de cadastro do colaborador | Lançamento INSS. `app/colaboradores/services/colaborador.py:126`, `app/ponto/views.py:2579`, `:2601` |
| `documento`, `documento_referencia` | Criação, anexação, reabertura e vínculo legado | Gate, limpeza e grupo de irmãos. `app/ponto/services/ausencia.py:635`, `:1190`, `:1525`, `:921`, `app/ponto/views.py:2589`, `:2797-2800` |
| `hora_ini`, `hora_fim`, `aprovado_por`, `aprovada_em`, `descricao` | `decidir` e `_decidir_no_ato` | Período aprovado, trilha, fechamento. `app/ponto/services/ausencia.py:1278-1328` |
| `_antes_do_ato` | Escritor edita ou cancela | Auditoria da view. `app/ponto/services/ausencia.py:803`, `:1272`, `app/ponto/views.py:2476`, `:3015` |

### Valores transitórios

| Valor | Produtor | Consumidor |
|---|---|---|
| `ids`, `motivo` | Seleção da tela e pergunta de rejeição | Views dos lotes. `app/templates/ponto/ausencias.html:310-345`, `app/ponto/views.py:2366`, `:2421-2422`, `:2459` |
| `ok`, contadores, `msg` | Views dos lotes | Tratadores JavaScript. `app/ponto/views.py:2410`, `:2444`, `:2486`, `app/templates/ponto/ausencias.html:314` |
| `_avisos`, `_recusas`, `tipo` | Lançamento | Envelope e logger. `app/ponto/views.py:2616-2624`, `app/core/respostas.py:158-160` |
| `datas_aviso_abono` | Serviço do veredito | Agregação da view. `app/ponto/services/veredito_celula.py:540-546`, `app/ponto/views.py:3615`, `:3643` |
| `ausenciaLote` | Tratador JavaScript | Consumidor no DOMContentLoaded. `app/templates/ponto/ausencias.html:316`, `:212-216` |

Todos os retornos antecipados do serviço do Resolver sem a chave nova possuem `ok=False`. A view acessa a chave dentro do ramo de sucesso. O outro consumidor localizado, `_escrever_falta`, lê `ok` e `erros`. (`app/ponto/services/veredito_celula.py:364`, `:376`, `:383`, `:403`, `:409`, `:470`, `:480`, `:505`, `:515`, `:523`, `:545`, `app/ponto/views.py:3613-3615`, `app/ponto/services/declarar_dia.py:213-218`)

### Significado de dia

Existem três eixos distintos, preservados no código.

- **Aviso de abono:** dia da jornada. Entrada em D às 19h e saída em D+1 às 07h identificam o mesmo turno de D. (`app/ponto/services/ausencia.py:275-276`, `app/ponto/turnos.py:3416-3444`, `app/ponto/tests/test_aviso_abono_portas_f2.py:163-174`)
- **Alerta médico:** datas da cobertura da ausência dentro da competência da empresa. (`app/ponto/services/alertas_ausencia.py:36-54`, `app/ponto/janelas.py:72-75`)
- **Contador de recusas:** data local da linha de log, representando o dia da tentativa. (`app/core/recusa_critica.py:108-123`)

Não identifiquei troca desses significados pela fatia.

## 6. REDs e mutantes

### Estados montados pelos REDs

| RED em `app/ponto/tests/test_aviso_abono_portas_f2.py` | Conferência do produtor |
|---|---|
| `:116` — pendentes, retratadas e reabertura | Batida pendente tem produtor real na triagem. A fixture de retratação possui a limitação já registrada na FILA 3 de x_8. `app/ponto/services/triagem_batida.py:725`, `app/ponto/registro_batida.py:398` |
| `:138` — coexistência médico/abono | O terceiro atestado aprovado pode nascer pelo lançamento administrativo. `app/ponto/views.py:2562-2569` |
| `:163` — turno noturno | O escritor recebe os timestamps de entrada e saída, e o juiz os atribui ao turno. `app/ponto/registro_batida.py:221`, `app/ponto/turnos.py:3416` |
| `:176` — fim aberto ou fechado | A duração do tipo é configurável pela porta real do cadastro. `app/ponto/views_tipos_ausencia.py:72-86` |
| `:196` — rollback com anexo | POST real de lançamento. O mock injeta falha após a persistência inicial. `app/ponto/views.py:2562-2589` |
| `:219`, `:239` — irmãos e rollback | Porta real de aprovação com grupo legado montado por ORM, limitação registrada na FILA 3 de x_8. `app/ponto/views.py:2797-2814` |
| `:261`, `:311` — lote e rollback corrente | POST real com pendências artificiais, abrangidas pela FILA 3 de x_8. `app/ponto/services/ausencia.py:1096-1104` |
| `:338`, `:354`, `:364` — edição | Porta real modifica tipo, período e minutos, e inclui trilha no atomic. `app/ponto/views.py:3004-3022` |
| `:389`, `:399` — período parcial | Ausência aprovada por minutos tem produtor administrativo. `app/ponto/views.py:2562-2569`, `:2860-2865` |
| `:430`, `:443` — Resolver | O cenário usa células que o gerador pode produzir, POST real, deduplicação e recusa pela porta de ausências. `app/ponto/portas/celula.py:1468`, `app/ponto/views.py:3610-3618`, `app/ponto/services/veredito_celula.py:506-515` |
| `:475` — sobrevivência do toast | GET e POST reais do cliente Django. O Chromium recebe a resposta do POST por interceptação. `app/ponto/tests/test_aviso_abono_portas_f2.py:475-487`, `:547` |
| `:489`, `:492` — HTTP 500 e rede | HTML 500 fabricado e POST efetivamente recusado pela interceptação Chromium. O GET posterior é servido com HTML fornecido pelo teste. `app/ponto/tests/test_aviso_abono_portas_f2.py:541-546`, `:575-579`, `app/core/tests/smoke_feriado_chromium.js:181-203` |

O teste de composição adicional simula o resultado do juiz e verifica a união das datas e a ausência de recusas. Sua finalidade é testar a composição do retorno. (`app/ponto/tests/test_resolver_passa_na_frente.py:548-560`)

Os REDs novos de navegador provam a recuperação diante de falha do POST, com GET posterior disponível. Falha simultânea do POST e do GET, sessão expirada, 403 JSON e restauração pelo histórico são [nao verificado].

### Mordida dos mutantes de g3

Avaliei os patches fornecidos em x_2 contra as asserções e os resultados de x_4.

| Mutante | Motivo da morte esperado pela leitura | Placar |
|---|---|---|
| M1 | Com batida, muda o tipo para sucesso e viola `self.toast(..., tipo='aviso')`. A recusa explícita ainda existe nesse mutante. `app/ponto/tests/test_aviso_abono_portas_f2.py:151` | 1 falha, `x_4_placar.txt:3` |
| M2 | O motivo vazio recai no `msg` completo, contaminando a linha com B. A comparação exata do logger detecta. `app/core/respostas.py:159`, `app/ponto/tests/test_aviso_abono_portas_f2.py:156-160` | 1 falha, `x_4_placar.txt:4` |
| M3 | Abono isolado cria recusa explícita indevida. O mock exige zero chamadas. `app/ponto/tests/test_aviso_abono_portas_f2.py:124-127` | 1 falha, `x_4_placar.txt:5` |
| M4 | Retira a recuperação de aprovação. Os dois cenários perdem toast e recarga. `app/ponto/tests/test_aviso_abono_portas_f2.py:495-508` | 2 falhas, `x_4_placar.txt:6` |
| M5 | Mesmo defeito na rejeição. `app/ponto/tests/test_aviso_abono_portas_f2.py:498-508` | 2 falhas, `x_4_placar.txt:7` |
| M6 | Mesmo defeito no cancelamento. `app/ponto/tests/test_aviso_abono_portas_f2.py:498-508` | 2 falhas, `x_4_placar.txt:8` |
| M7 | Preserva apenas o toast imediato. Falha a exigência do documento recarregado nas três ações e nos dois cenários. `app/ponto/tests/test_aviso_abono_portas_f2.py:502-508` | 6 falhas, `x_4_placar.txt:9` |

As quantidades e nomes das falhas correspondem às mordidas esperadas. A asserção ou erro exato atingido em cada execução é [nao verificado], pois o placar não contém tracebacks.

O controle registra 61 testes verdes. O RED registra sete falhas nos cenários médico e de navegador. (`x_4_placar.txt:1-2`) [nao verificado]

## 7. Classes de reprovação anteriores

| Classe | Resultado |
|---|---|
| Segundo juiz | O diff chama o juiz existente de abono com batidas, que consulta o catálogo e a geometria de turno. `app/ponto/services/ausencia.py:260-276` |
| Segundo escritor | As decisões continuam passando por `decidir` e `mudar_estado`. A edição continua passando por `editar_ausencia_registro`. `app/ponto/views.py:86-90`, `:3004`, `app/ponto/services/ausencia.py:1132`, `:1236` |
| Relógio fora da borda | O teto de ausência aberta continua dependente de `timezone.localdate()` no juiz existente. Um lote atravessando a meia-noite pode consultar tetos distintos. Consequência concreta em produção [nao verificado]. `app/ponto/services/ausencia.py:273` |
| Derivação paralela | A view agrega as datas já decididas pelo juiz. O conjunto do Resolver e o agrupamento por colaborador do lote não refazem o julgamento. `app/ponto/views.py:2388-2394`, `:3615`, `:3643` |
| Selo sem mordida | Os sete mutantes apresentam resultado diferencial compatível. Permanecem as limitações de fixtures e a falta de traceback descritas acima. `x_4_placar.txt:3-9` |
| Ordem de trava | Os atomics novos envolvem as portas anteriores. `_abrir_ato` conserva a aquisição dos donos e a releitura da ausência sob

[truncado em 20000 de 21633 caracteres]

## 20/12 11:45 · sessao b213a5b53650 · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: redesenhar | proximo: unificar a gravacao e a confirmacao da praca, completar a volta | onde: app/templates/colaboradores/partials/painel_situacional.html:185

**DECIDIDO PELA LEI CLAUDE.md:162-178 e app/docs/CORTES.md:854-859: redesenhar | contestavel.**

O laço dispara pela classe dos defeitos. A contagem caiu de sete para quatro, mas persistem as falhas de preferência e de volta. O corte de 19/12 prevê expressamente essa situação. `app/docs/CORTES.md:856-857`.

Impacto em colaboradores e minutos por competência, exigido pelo corte de medição do laço, [nao verificado]. `app/docs/CORTES.md:744`.

## 1. Julgamento dos quatro bloqueios

### B1 — Praça apresentada sem gravação confirmada

**Confirma. Fica.**

A pr4 inicia a gravação de B pela `filaPraca`. Se houve digitação durante o debounce, inicia também uma consulta independente. O tratamento do resultado passa a acompanhar exclusivamente essa segunda requisição. A falha da gravação pode desaparecer no `catch` vazio. `app/templates/colaboradores/partials/painel_situacional.html:174-217`.

Na main, a digitação filtrava localmente. Trocar um select disparava um GET e uma falha podia ficar silenciosa, conforme x_5. A confirmação de B por uma segunda consulta independente nasce na pr4. O escritor da view da main [nao verificado]. O escritor incondicional da pr3 consta no delta x_3, em `app/colaboradores/views.py:2733-2738`.

**PRINCÍPIO 7b:** regressão da volta e bug no caminho da fatia. A preferência persistida pode divergir silenciosamente da praça apresentada. `CLAUDE.md:162-167`.

### B2 — Fechar e reabrir perde a escolha

**Confirma. Fica.**

Na main, o timer procurava a raiz existente quando disparava. Fechar e reabrir podia fazê-lo encontrar os valores da nova abertura, conforme x_5. Na pr4, a intenção fica associada à raiz antiga e é abandonada quando esta se desconecta. `app/templates/colaboradores/partials/painel_situacional.html:174-179`.

Existe ainda a corrida entre a gravação em andamento e a leitura da reabertura. Os dois caminhos de abertura operam independentemente dessa gravação. `app/templates/core/dashboard2.html:13-28`, `app/templates/colaboradores/partials/botao_painel_situacional.html:38-46`.

O modal também conserva os filtros do retorno durante toda a vida da página, podendo reaplicar A depois da escolha de B. `app/templates/core/_posicao_volta.html:41,106-109`.

**PRINCÍPIO 7b:** bug no caminho da fatia, com novo mecanismo de perda da escolha introduzido pela pr4. `CLAUDE.md:163-167`.

### B3 — Volta pela aba Pendências

**Confirma. Fica.**

O clique de Pendências conserva a URL da main, sem o recorte situacional, conforme x_5. A pr3 tornou a busca um recorte HTTP. A pr4 transportou esse recorte pelo clique de Saúde e deixou Pendências com o caminho anterior. `app/templates/colaboradores/partials/pendencias_disputa.html:9-10`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7`.

**PRINCÍPIO 7b:** bug no caminho da fatia e entrega incompleta da volta decidida em x_4. `CLAUDE.md:163-164`.

### B4 — Destino após regularização sem contexto

**Confirma. Fica.**

A main gravava pela mesma função canônica e redirecionava diretamente ao situacional. `x_6_regularizacao_da_main.txt:3128-3160`.

A pr4 passou a escolher o dashboard como destino padrão. O dashboard de gestão exige uma permissão distinta da regularização e da visualização do situacional. `app/colaboradores/views.py:3125,3151-3158`, `app/core/views.py:179,224-270`.

**PRINCÍPIO 7b:** regressão de destino introduzida pela pr4, alcançável por uma combinação válida de permissões. `app/colaboradores/mixins.py:322-331`, `CLAUDE.md:163-167`.

A pr5 acrescentou o registro das quatro recusas explícitas. A origem dos quatro bloqueios acima está nas fatias anteriores. `app/colaboradores/views.py:3121-3158`.

## 2. São as mesmas causas?

| Bloqueio atual | Relação com a pr3 |
|---|---|
| B1 | B2 e B3 anteriores. Falha de consulta e persistência da preferência, agora com duas requisições independentes. |
| B2 | B1, B3 e fila 2 anteriores. A intenção mais recente perde-se no ciclo de substituição e abertura. |
| B3 | B7 anterior, parcialmente corrigido. |
| B4 | B7 anterior, com um defeito novo produzido pela escolha do destino padrão. |

`app/templates/colaboradores/partials/painel_situacional.html:174-217`, `app/templates/colaboradores/partials/pendencias_disputa.html:10`, `app/colaboradores/views.py:3157-3158`.

A mistura entre leitura do recorte e gravação da preferência é a origem histórica comum de B1 e B2. A falha atual resulta da tentativa de administrar essa mistura com uma fila paralela de gravações, uma consulta independente e aberturas que não aguardam a confirmação. `app/colaboradores/views.py:2733-2738`, `app/templates/colaboradores/partials/painel_situacional.html:157-195`.

**Há uma só origem de correção para os dois bloqueios de praça.**

## 3. Desenho sustentado pela lei

A decisão anterior de reduzir foi adequada para retirar live-cell. A decisão atual deve redesenhar a operação de escolha da praça, preservando a busca SQL, o juiz de busca e os lotes. `app/docs/LEIS.md:59-62,65`, `app/colaboradores/services/situacional.py:16-26`.

A saída mais simples é uma operação única por escolha explícita:

1. A mudança da praça envia imediatamente a gravação ao servidor.
2. Enquanto aguarda confirmação, impede novas alterações concorrentes dos filtros e a reabertura.
3. O servidor valida a praça, grava pelo `PreferenciaUI.set_pref` existente e devolve o recorte correspondente.
4. O navegador aplica a lista após receber uma resposta válida.
5. Em falha, apresenta aviso e recupera a preferência efetiva antes de confirmar outra praça.
6. Digitação, lotes e volta permanecem consultas.

`app/templates/colaboradores/partials/painel_situacional.html:157-218`, `app/colaboradores/views.py:2733-2738,2853-2859`, `app/colaboradores/models.py:205-216`.

É possível aproveitar a mesma URL com POST para a escolha explícita e GET para as consultas. Isso elimina a capacidade de escrita dos envelopes de retorno, usando o escritor existente. `app/colaboradores/views.py:2733-2738`, `app/colaboradores/urls.py:81`.

**O que pesa contra:**

- A espera temporária pela confirmação impede interações concorrentes. A montagem filtrada calcula o universo vivo antes de devolver as primeiras 30 linhas. `app/colaboradores/views.py:2831-2837`.
- Uma falha de rede depois da gravação pode deixar o resultado incerto. A recuperação precisa consultar a preferência efetivamente persistida. `app/colaboradores/models.py:205-216`.
- A mudança para POST exige migrar o contrato de escrita por GET exercitado pelos testes atuais. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:51-65`.
- A concorrência entre abas continua possível. A preferência é um JSON por usuário, alterado por leitura seguida de salvamento. `app/colaboradores/models.py:212-216`.

Latência e incidência dessas situações em produção [nao verificado].

## 4. Menor cura e RED por bloqueio

Os REDs seguintes são determinados pela leitura das portas existentes. Execução no navegador e execução dos testes [nao verificado]. [nao verificado]

### B1 — Confirmar a gravação

**Mudanças:**

- Eliminar `filaPraca` e `pracaPendente`. A escolha explícita inicia uma única operação cuja resposta governa tanto a confirmação quanto a lista. `app/templates/colaboradores/partials/painel_situacional.html:157-218`.
- Validar a escolha antes do escritor, usando a fonte das praças ofertadas pelo próprio painel. `app/colaboradores/views.py:2733-2738,2881`, `app/colaboradores/queries.py:90-94`.

**RED:** preferência A, escolher B, falhar exclusivamente a gravação antes de alcançar o servidor e tentar digitar `silva`. Exigir que B não apareça como aplicada, que o aviso permaneça e que a preferência continue A. Repetir a escolha com resposta válida e exigir B na lista e na preferência. [nao verificado]

O smoke atual testa uma gravação bem-sucedida e reexecuta as URLs posteriormente. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:434-459`.

### B2 — Coordenar abertura e encerramento

**Mudanças:**

- Retirar a gravação do debounce e impedir reabertura que dispute com uma seleção ainda sem confirmação. `app/templates/colaboradores/partials/painel_situacional.html:168-195`.
- Coordenar as duas portas existentes de abertura e fechamento. Consumir os filtros do retorno na primeira abertura correspondente. `app/templates/core/dashboard2.html:13-28`, `app/templates/colaboradores/partials/botao_painel_situacional.html:38-50`, `app/templates/core/_posicao_volta.html:41,106-109`.

**RED:** escolher B e fechar/reabrir antes dos 250 ms. Repetir segurando a resposta da gravação enquanto se tenta reabrir. Após confirmação, exigir B persistida e B apresentada. Repetir numa página recebida por volta contextual com praça A.

### B3 — Transportar o recorte pelo clique de Pendências

**Mudanças:**

- Usar no clique de Pendências o mesmo recorte aplicado e marcador que Saúde envia. `app/templates/colaboradores/partials/pendencias_disputa.html:9-10`, `app/templates/colaboradores/partials/_ps_linha.html:4`.
- Corrigir a contenção HTML da raiz. Há três fechamentos excedentes antes das abas. Sem essa correção, copiar `closest('[data-ps-root]')` para Pendências pode encontrar nenhuma raiz. `app/templates/colaboradores/partials/painel_situacional.html:2,341-356`.
- Reutilizar o envelope e o mecanismo de reabertura existentes. `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7`, `app/templates/core/_posicao_volta.html:145-164`.

**RED:** aplicar `silva`, abrir Pendências, clicar numa pessoa com disputa, clicar em **abrir chamado** e depois **Voltar**. Exigir a busca, praça, empresa, período e diagnóstico restaurados. Exercitar também uma pessoa presente somente em Pendências.

O teste atual percorre a linha de Saúde. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:482-543`.

### B4 — Destino acessível

**Mudanças:**

- Trocar o padrão de `resposta_acao` para `reverse('core:painel_operacional')`. `app/colaboradores/views.py:3157-3158`.
- Fazer o botão comum consumir a permissão situacional existente, atualmente guardado por `is_staff` ou `is_superuser`. Aproveitar o marcador de retorno para abrir o modal independentemente de uma abertura anterior guardada em localStorage. `app/templates/colaboradores/partials/botao_painel_situacional.html:2,38-50`, `app/templates/core/_posicao_volta.html:145-164`.

**RED:** usuário com `regularizar_batida` e `ver_painel_situacional`, sem `ver_dashboard_gestao`, executar:

```http
POST /colaboradores/colab/<cid>/regularizar/
```

Enviar categoria `falha_sistema`, um item válido de data e horários, sem `contexto_volta`. Exigir exatamente uma regularização, redirecionamento à casca operacional e possibilidade de abrir o situacional. Repetir sem permissão situacional e conferir o encaminhamento existente ao dashboard. `app/colaboradores/urls.py:87`, `app/colaboradores/views.py:3125,3151-3158`, `app/core/views.py:619-620`.

O teste atual emprega superuser e exige dashboard como padrão. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:23-24,96-116`.

### Conferência das quatro hospedeiras

| Hospedeira | Porta conferida |
|---|---|
| Dashboard | Fetch próprio. `app/templates/core/dashboard2.html:13-26`. |
| Painel operacional | Modal comum. `app/templates/core/painel_operacional.html:139`. |
| Central de Chamados | Modal comum. `app/templates/chamados/painel_gestao.html:17`. |
| Vínculos | Modal comum. `app/templates/colaboradores/vincular.html:27`. |

Os três modais convergem em `app/templates/colaboradores/partials/botao_painel_situacional.html:29-50`. Os quatro REDs devem alcançar essas portas, aproveitando os smokes existentes.

## 5. Qual destino os juízes existentes respondem?

**A origem válida do envelope, quando existir. Na ausência dela, o painel operacional.**

O juiz `destino_volta` já decide a validade do destino e recompõe os filtros. `resposta_acao` já o consome. `app/core/respostas.py:80-120,174-178`, `app/docs/CORTES.md:727`.

O painel operacional resolve a autorização pela permissão `ver_painel_situacional`. Quando autorizada, entrega uma página completa com o modal. Quando recusada, encaminha ao dashboard. `app/core/views.py:617-620,675-677`, `app/templates/core/painel_operacional.html:1,139`.

A própria regularização avulsa possui produtor de URL sem envelope em Cadastro x Realidade. `app/escala/services/cadastro_realidade.py:891-900`, `app/templates/escala/cadastro_x_realidade.html:31`.

### Papéis semeados no código

| Papel | Regularizar | Dashboard de gestão |
|---|---|---|
| Supervisão | Sim | Sim |
| TI | Sim | Sim |
| DP | Não | Sim |
| Superuser | Sim | Sim |

`app/colaboradores/mixins.py:322-331,354-387`.

**Nenhum papel semeado possui regularização sem dashboard de gestão.** Entretanto, o Quadro de Setores permite revogar individualmente a permissão de dashboard, conservando as demais. O contraexemplo do laudo é alcançável pela configuração existente. `app/core/views_quadro.py:13-29,40-55`.

Distribuição efetiva dessas permissões em produção [nao verificado].

## 6. Fila da pr5 obrigatória antes do pouso [nao verificado]

| Fila | Decisão |
|---|---|
| F1 — Exceções e recusas adicionais | ESMERIL. Caminhos anteriores às quatro recusas explícitas. `app/colaboradores/views.py:3107-3156`. |
| F2 — Inicialização pela imagem | ESMERIL. Falha efetiva da inicialização e CSP de produção [nao verificado]. `app/templates/colaboradores/partials/painel_situacional.html:245,259`. |
| F3 — Continuidade dos lotes | **Obrigatória parcialmente**, quanto à praça efetivamente aplicada. `app/colaboradores/views.py:2858,2887-2893,2923-2924`. |
| F4 — Envelope escritor | **Obrigatória**, integra a cura da persistência. `app/colaboradores/views.py:2733-2738,3100-3103`. |
| F5 — Mordida dos testes | **Obrigatória quanto aos bloqueios mantidos**. A ampliação geral dos selos segue ao ESMERIL. `CLAUDE.md:163-174`. | [nao verificado]
| F6 — Live-cell | ESMERIL, conforme x_4. `app/static/js/live-cell.js:48-51,58-82`. |
| F7 — Plataforma | ESMERIL. Derivações anteriores à volta. `app/colaboradores/services/situacional.py:39-44,171-185`. |

Há duas curas adicionais diretamente necessárias:

- **F3:** fixar a praça aplicada, inclusive vazia, na URL da sentinela. RED HTTP: abrir A com mais de 30 pessoas, gravar B e solicitar a URL do lote original. O lote deve continuar trazendo exclusivamente A. `app/colaboradores/views.py:2858,2887-2893,2923-2938`.
- **F4:** `praca_id=²` passa por `isdigit()`, pode ser persistido e depois falha em `int()`. RED HTTP: gravar A, enviar essa escolha inválida, exigir recusa e conferir que a abertura seguinte recupera A. Repetir com envelope adulterado contendo praça B sem `somente_recorte=1`, exigindo ausência de escrita pela volta. `app/colaboradores/views.py:2733-2738`, `app/colaboradores/services/situacional.py:22-23`.

O saldo de paginação por offset, placar lavrado e plataforma pode seguir pelo ESMERIL. `CLAUDE.md:168-170`.

**Destino final da decisão:** redesenhar somente a operação da praça, completar as duas portas de retorno e fechar as partes obrigatórias das filas 3, 4 e 5. A busca central permanece aproveitável. `app/docs/LEIS.md:59-62`, `app/colaboradores/services/situacional.py:16-26`.

Nenhum arquivo foi criado, editado ou apagado. Reprodução efetiva dos REDs, impacto financeiro e ocorrência dos casos em produção [nao verificado].

## 20/12 11:43 · sessao c0f99f4d5233 · - · - · origem=Ronald (tmux)

- **B3 confirma.** A URL de Pendências é idêntica à main fornecida, com perda do recorte ampliada pela busca HTTP da pr3 e correção incompleta na pr4. É saldo do B7 anterior, alcançável pela interface de produção. `app/templates/colaboradores/partials/pendencias_disputa.html:9-10`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `CLAUDE.md:163-167`.

- **Cura mínima de B3.** Corrigir a contenção da raiz do situacional, remover os três fechamentos excedentes antes das abas e transportar pelo clique de Pendências os mesmos parâmetros já transportados pela Saúde. A barra incluída é balanceada. `app/templates/colaboradores/partials/painel_situacional.html:2,341-356`, `app/templates/core/_barra_gestao.html:62-71`, `app/templates/colaboradores/partials/pendencias_disputa.html:10`. RED nas quatro hospedeiras: aplicar `q=silva`, abrir Pendências, clicar pessoa com disputa, abrir chamado e voltar. Exigir recorte e diagnóstico restaurados pelo mecanismo existente, inclusive pessoa que só figure em Pendências. `app/templates/core/_posicao_volta.html:145-164`. Execução [nao verificado].

- **B4 confirma como regressão de destino da pr4.** A main redirecionava ao partial situacional após gravar. A pr4 escolhe o dashboard, cuja casca de gestão depende de outra permissão e ainda possui ramo específico de supervisor. `x_6_regularizacao_da_main.txt:3128,3160`, `app/colaboradores/views.py:3157-3158`, `app/core/views.py:179,224-227,269-270`.

- **Destino sustentado pelos juízes existentes:** conservar a origem válida por `resposta_acao` e usar `core:painel_operacional` como padrão. A própria porta operacional permite `ver_painel_situacional`, entrega casca com modal e encaminha ao dashboard se faltar essa permissão. `app/core/respostas.py:80-120,174-178`, `app/core/views.py:617-620,675-677`, `app/templates/core/painel_operacional.html:1,139`. O padrão de retorno é o da `app/docs/CORTES.md:727` e `app/docs/BACKLOG.md:2907`.

- Para abranger usuários autorizados sem `is_staff`, o botão comum precisa consumir a permissão existente, atualmente guardado por `is_staff or is_superuser`. Também deve abrir quando o envelope traz o marcador de volta, pois hoje depende do estado anterior em `localStorage`. `app/templates/colaboradores/partials/botao_painel_situacional.html:2,38-50`, `app/templates/core/_posicao_volta.html:41-42,145-164`.

- **Nenhum papel semeado tem `regularizar_batida` sem `ver_dashboard_gestao`.** Supervisão e TI têm ambas, DP tem dashboard sem regularização, superuser passa em todas. `app/colaboradores/mixins.py:322-331,354-387`, `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:20-27`, `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:14-21`. A combinação do laudo é legítima por configuração existente, inclusive pela revogação isolada de dashboard no Quadro de Setores. `app/core/views_quadro.py:13-29,40-55`. Distribuição em produção [nao verificado].

- **RED B4:** usuário staff com as duas ações regularizar e situacional, sem dashboard, POST válido sem `contexto_volta` para `/colaboradores/colab/<cid>/regularizar/`. Exigir uma única regularização gravada e `Location` da casca operacional, com acesso ao modal pelo navegador. Repetir sem permissão situacional, seguindo o redirect existente ao dashboard. `app/colaboradores/urls.py:87`, `app/colaboradores/views.py:3125,3151-3158`, `app/core/views.py:619-620`. O teste presente usa superuser e prescreve dashboard como padrão. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:23-24,96-116`. Execução [nao verificado].

- **Porta real avulsa:** Cadastro x Realidade fornece link direto quando o dono lavrado é BATIDA, sem envelope; a view da lista exige `ver_escala`, singular. O superuser passa nessa porta, e a existência desse direito singular em outros usuários [nao verificado]. `app/escala/services/cadastro_realidade.py:22,891-900`, `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/views.py:23,758-766`. A API Mensageria também publica a URL avulsa. `app/api/views_mensageria.py:1995-2027`, `app/ponto/services/diagnostico_escala.py:220-224`.

- **Quatro hospedeiras:** dashboard por fetch `app/templates/core/dashboard2.html:13-26`, operacional, Chamados e Vínculos pelo modal comum `app/templates/core/painel_operacional.html:139`, `app/templates/chamados/painel_gestao.html:17`, `app/templates/colaboradores/vincular.html:27`. A captura do POST nativo já usa a raiz global pelo marcador da gaveta, logo o B3 específico está nos links do diagnóstico. `app/templates/core/_posicao_volta.html:72-78,98-109`.

Nenhum arquivo foi alterado.

## 20/12 11:43 · sessao 75618ed13ecd · - · - · origem=Ronald (tmux)

A comparação dispara pela classe comum dos defeitos, mesmo com a queda de sete para quatro bloqueios. O corte de 19/12 passou a exigir essa comparação entre verificadores consecutivos com bloqueio. `app/docs/CORTES.md:854-859`. Impacto em colaboradores e minutos por competência [nao verificado], exigido por `app/docs/CORTES.md:744`.

**Itens da fila obrigatórios antes do pouso** [nao verificado]

- **F3, parcialmente.** Fixar a praça efetivamente aplicada nas URLs dos lotes. A abertura sem praça explícita lê A, mas o lote pode reler B se a preferência mudar nesse intervalo. É mistura silenciosa da lista, alcançável pela própria porta de produção. `app/colaboradores/views.py:2858,2887-2893,2923-2924,2936-2956`, `app/templates/colaboradores/partials/painel_situacional.html:336`. RED HTTP: obter primeira página de A com mais de 30 colaboradores, gravar B, executar a URL da sentinela original e exigir exclusivamente os restantes de A. Paginação por offset e total lavrado seguem como saldo anterior.
- **F4.** Incorporar à correção da praça. O novo transporte do diagnóstico aceita filtros que podem chegar à abertura sem `somente_recorte=1`. `app/colaboradores/views.py:3100-3103`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7`, `app/templates/core/dashboard2.html:19-21`. O valor `²` pode ser gravado antes de a conversão falhar, contaminando aberturas posteriores. `app/colaboradores/views.py:2733-2738`, `app/colaboradores/services/situacional.py:22-23`. Validar a escolha antes da gravação e garantir que a volta seja somente leitura.
- **F5, parcialmente.** Acrescentar a prova dos quatro bloqueios mantidos pelas portas reais e conferir a mordida dos mutantes pertinentes à concorrência. `CLAUDE.md:163-174`. A ampliação genérica dos selos fica como saldo.

**Demais itens**

- F1. As quatro recusas explícitas são registradas. As exceções 404, parsing e autenticação são caminhos preexistentes, além dos ramos definidos pelo contrato examinado. `app/colaboradores/views.py:3107-3156`, `app/core/tests/test_contrato_recusa_critica.py:9-17`.
- F2. O risco do formulário `inert` é novo, mas a falha efetiva da inicialização e a CSP de produção [nao verificado]. `app/templates/colaboradores/partials/painel_situacional.html:245,259`.
- F6. Live-cell permanece no ESMERIL pela decisão anterior. `app/static/js/live-cell.js:48-51,58-82`. O atributo `data-nome` tem um consumidor como segunda opção no mapa GPS, que primeiro consulta `data-cnome`. `app/static/js/geo-colab-map.js:32,86`. Sua condição de órfão [nao verificado]. Órfão efetivamente produzido pela volta sai conforme `CLAUDE.md:168`, `app/docs/LEIS.md:139`.
- F7. As duas derivações de plataforma são preexistentes. `app/colaboradores/services/situacional.py:39-44,171-185`. Seguem ao ESMERIL.

A gravação explícita pode aproveitar a mesma view e o escritor existente `PreferenciaUI.set_pref`, validando a praça com a fonte do dropdown. `app/colaboradores/queries.py:90-94`, `app/colaboradores/models.py:212-216`. A mudança exige atualizar a expectativa de escrita por GET em `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:51-65` e o replay do smoke em `app/core/tests/test_smoke_clique_painel_situacional_busca.py:451-459`.

Execução dos REDs e incidência em produção [nao verificado].

## 20/12 11:42 · sessao 5f8918b19334 · - · - · origem=Ronald (tmux)

**B1 e B2 confirmados, ambos permanecem bloqueantes.**

- B1 nasce na pr4. A gravação da praça B pode falhar enquanto a consulta independente confirma visualmente B, mantendo A persistida. O erro da gravação é absorvido pela fila. Regressão e divergência silenciosa da preferência. `app/templates/colaboradores/partials/painel_situacional.html:174-217`, `app/colaboradores/views.py:2733-2738`.
- B2 tem antecedente na main, cujo timer procura a raiz quando dispara. A reabertura podia fazê-lo ler outra seleção. Na pr4, ele explicitamente abandona a escolha quando encontra a raiz desconectada. A abertura também pode ler A antes de concluir a gravação de B. Regressão e bug no caminho da fatia. `x_5_telas_da_main.txt`, `app/templates/colaboradores/partials/painel_situacional.html:174-195`, `app/templates/core/dashboard2.html:13-28`, `app/templates/colaboradores/partials/botao_painel_situacional.html:38-46`.

A origem comum é a gestão da preferência acoplada à consulta, agora repartida em duas requisições e desacoplada da reabertura. B2 também envolve a reaplicação dos filtros de retorno capturados uma vez. `app/colaboradores/views.py:2733-2738`, `app/templates/core/_posicao_volta.html:41,106-109`.

**Redesenhar a escrita da praça.** Uma escolha explícita dispara imediatamente uma gravação pela porta existente. Enquanto aguarda confirmação, impede outra alteração e reabertura concorrente. Após resposta válida, aplica o recorte confirmado e libera consultas. Em falha, mantém o aviso e recupera a preferência antes de confirmar o valor. Consome o retorno contextual uma vez. Elimina `filaPraca` e `pracaPendente`. `app/templates/colaboradores/partials/painel_situacional.html:157-218`, `app/colaboradores/views.py:2733-2738`, `app/templates/core/_posicao_volta.html:106-109`.

Pesam contra a espera temporária, a ambiguidade de falha após commit e alterações feitas por outras abas. A preferência é um JSON por usuário e sua alteração usa leitura seguida de salvamento. `app/colaboradores/models.py:197-216`. Latência e incidência em produção [nao verificado].

**REDs:** interceptar somente a gravação de B, digitar antes de 250 ms e exigir que B nunca apareça confirmada sem escrita. Escolher B, fechar e reabrir antes do debounce e durante a resposta pendente, exigindo convergência da tela e preferência confirmada. Repetir nas quatro hospedeiras. A prova atual exercita uma gravação e reexecuta URLs posteriormente. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:134-167,439-459`.

**Fila obrigatória:** F4 integra a própria cura da escrita. `praca_id=²` pode ser persistido antes da conversão inválida e comprometer as aberturas posteriores. Validar antes de gravar e garantir que a volta seja consulta. `app/colaboradores/views.py:2733-2738`, `app/colaboradores/services/situacional.py:22-23`, `app/colaboradores/queries.py:90-94`.

A parte da F3 relativa à praça omitida também permite mistura silenciosa concreta entre tela A e lote B. Fixar a praça efetivamente aplicada, inclusive vazia, na query dos lotes. `app/colaboradores/views.py:2858,2887-2893,2923-2924`, `app/templates/colaboradores/partials/painel_situacional.html:336`.

Impacto em colaboradores e minutos por competência [nao verificado], conforme exigência de `app/docs/CORTES.md:744`. Execução dos REDs [nao verificado].

## 20/12 11:39 · sessao 4f22cd0d4291 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 7 | proximo: corrigir a persistencia e o ciclo de abertura da praca e completar a volta do diagnostico | onde: app/templates/colaboradores/partials/painel_situacional.html:185

## 0. PR5 — Registro das recusas

**Confere nas quatro recusas explícitas previstas pelo brief.**

| Recusa | HTTP | Colaborador passado ao registrador | Código |
|---|---:|---|---|
| Sem permissão | 403 | `cid` | `app/colaboradores/views.py:3126` |
| Categoria inválida | 400 | `colab` | `app/colaboradores/views.py:3132` |
| Nenhum item | 400 | `colab` | `app/colaboradores/views.py:3150` |
| Vínculo encerrado | 400 | `colab` | `app/colaboradores/views.py:3156` |

Todas passam uma vez pela função interna `recusar`, que entrega o mesmo motivo ao registrador e à resposta HTTP. O registrador produz um único `warning`, identificando usuário, colaborador, porta e motivo. Status, textos e ordem das checagens foram preservados. `app/colaboradores/views.py:3121-3156`, `app/core/recusa_critica.py:70-86`.

O sucesso usa `ok=True`, portanto não registra recusa. O GET autorizado renderiza o formulário sem passar pelo registrador. `app/colaboradores/views.py:3157-3163`, `app/core/respostas.py:154-160`.

O teste exige exatamente um registro, com conteúdo integral, status, corpo HTTP e quantidade de regularizações preservada. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:118-148`.

A configuração encaminha o logger ao arquivo `ponto.log`. Persistência efetiva em produção [nao verificado]. `app/config/settings/saas.py:160-181`.

**FILA 1 — Exceções e saídas anteriores ao registrador.**

Contraexemplos:

- Usuário autorizado solicita um `cid` inexistente. O `get_object_or_404` produz 404 sem passar por `recusar`.
- POST com categoria válida e `item_data=2026-02-31`. O `strptime` levanta `ValueError`, sem registro canônico da recusa.
- Requisição sem autenticação é interceptada pelo decorator anterior à função.

São caminhos anteriores à pr5, além das quatro recusas explícitas nela tratadas. `app/colaboradores/views.py:3107,3127,3138-3147`.

## 1. Saldo dos bloqueios da pr3

As quatro hospedeiras convergem no mesmo formulário situacional. O dashboard abre por fetch e as outras três usam o modal HTMX comum. `app/templates/core/dashboard2.html:13-26`, `app/templates/core/painel_operacional.html:139`, `app/templates/chamados/painel_gestao.html:17`, `app/templates/colaboradores/vincular.html:27`.

| Bloqueio | Veredito no código atual | Evidência |
|---|---|---|
| B1 — Perda da seleção | Fechado durante a busca na mesma montagem. O contador avança imediatamente no evento. | `painel_situacional.html:168-176,194-205` |
| B2 — Erro de busca | Fechado para a consulta de recorte. Valida HTTP e raiz e apresenta aviso. Falha da gravação paralela permanece aberta. | `painel_situacional.html:180-217` |
| B3 — Preferência de praça | Parcial. Consultas deixam de escrever. Persistência da escolha ainda pode falhar silenciosamente. | `app/colaboradores/views.py:2733-2738`, `painel_situacional.html:185-193` |
| B4 — Total antigo | Fechado quando executada a inicialização da nova montagem. | `painel_situacional.html:245` |
| B6 — Enter | Fechado pelo `preventDefault()` do formulário comum. | `painel_situacional.html:259` |
| B7 — Volta | Parcial. A linha de Saúde transporta o recorte. Outras situações permanecem abertas. | `_ps_linha.html:4`, `pendencias_disputa.html:10`, `app/colaboradores/views.py:3157` |

Os caminhos abreviados da tabela pertencem a `app/templates/colaboradores/partials/`.

B5 permanece encaminhado ao ESMERIL pela decisão fornecida em x_11.

A cura de B1, B4 e B6 existe no código executado pelas quatro hospedeiras. A cobertura individual das quatro telas permanece [nao verificado], pois os cenários específicos utilizam principalmente o dashboard e Vínculos. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:398-480`.

## 2. Praça, concorrência, falhas e fechamento

**BLOQUEIA 1 — A tela pode confirmar uma praça cuja gravação falhou.**

Contraexemplo:

1. A preferência gravada é A.
2. Escolher B e digitar antes dos 250 ms.
3. O navegador dispara a gravação de B e uma consulta independente com B e `somente_recorte=1`.
4. A gravação falha antes de alcançar o servidor.
5. A consulta independente succeeds e apresenta B.
6. A preferência continua A, sem aviso de falha.

A promessa da gravação fica com o `catch` vazio da fila. A variável `resposta` passa a representar exclusivamente a consulta. O tratamento de falha visível acompanha esta última. `app/templates/colaboradores/partials/painel_situacional.html:174-217`, `app/colaboradores/views.py:2733-2738`.

Existe outra variante. Se a escolha isolada falhar, aparece o aviso. Digitar novamente dispara uma consulta somente leitura, que pode retirar o aviso e apresentar B sem recuperar a gravação perdida. `app/templates/colaboradores/partials/painel_situacional.html:178-217`.

**Ordenação.** Duas gravações concluídas normalmente são serializadas pela cadeia de promessas. Uma rejeição libera a próxima. Uma promessa que permaneça pendente segura todas as gravações posteriores, pois não existe prazo nem cancelamento nessa cadeia. A falha de rede também pode liberar a próxima gravação enquanto o servidor ainda processa a anterior. Ordem efetiva em produção [nao verificado]. `app/templates/colaboradores/partials/painel_situacional.html:159,185-192`, `app/colaboradores/models.py:212-216`.

**BLOQUEIA 2 — Fechar e reabrir pode perder a última escolha ou apresentar praça diferente da gravada.**

Contraexemplo:

1. Com preferência A, escolher B.
2. Fechar e reabrir antes do debounce.
3. A nova abertura lê A e substitui a raiz anterior.
4. O timer encontra `root.isConnected=false` e termina antes de encaminhar a gravação de B.

Outra sequência possível é a gravação de B já estar em andamento, a reabertura ler A e a confirmação de B chegar depois da substituição da raiz. A preferência termina B, enquanto a tela permanece A. `app/templates/colaboradores/partials/painel_situacional.html:174-195`, `app/templates/colaboradores/partials/botao_painel_situacional.html:38-46`, `app/templates/core/dashboard2.html:13-28`.

Nos modais, uma abertura por retorno também captura `_filtros_painel_volta` uma única vez. Mesmo após escolher B, fechar e reabrir pode reaplicar A, contida no envelope inicial. `app/templates/core/_posicao_volta.html:41,106-109`.

## 3. Inicialização do formulário `inert`

| Caminho | Resultado |
|---|---|
| Primeira abertura | Depende do `onerror` da imagem instalar a função e executar o filtro. |
| Substituição por busca | `replaceChildren` insere o fragmento e o próprio código remove `inert`. |
| Substituição de uma live-cell | Troca somente a linha. O formulário existente conserva seu estado. |
| Reabrir ou voltar | O formulário novo nasce `inert` e depende novamente da imagem. |

`app/templates/colaboradores/partials/painel_situacional.html:196-209,245,259`, `app/static/js/live-cell.js:46-51`.

`replaceChildren` insere a imagem no documento. O evento da imagem pode inicializar o painel após essa inserção. O `<script type="text/plain">` é fonte de texto para o script criado explicitamente pelo `onerror`. O comportamento esperado em Chromium tem evidência indireta no placar verde do controle, que exige novo total, linhas filtradas e foco após a troca. `app/templates/colaboradores/partials/painel_situacional.html:23-25,196-209,245`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:114-116,461-471`, `x_4_placar.txt:2`.

**FILA 2 — Inicialização dependente da imagem.**

Contraexemplo condicional: primeira abertura com política CSP que permita a abertura da casca, mas impeça o manipulador inline da imagem ou o script que ele cria. O formulário permanece `inert`, sem caminho alternativo de inicialização. Com a imagem de uma remontagem sem disparar, o caminho de busca libera o formulário, mas pode conservar total e filtragem desatualizados. `app/templates/colaboradores/partials/painel_situacional.html:204-209,245,259`.

A CSP do smoke permite scripts inline e imagens `data:`. CSP efetiva em produção e falha real do evento da imagem [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:35-40`.

## 4. `somente_recorte=1`, volta e lotes

A cadeia está coerente quanto à finalidade do parâmetro.

- A raiz publica `somente_recorte=1` junto dos filtros aplicados. `app/templates/colaboradores/partials/painel_situacional.html:2`.
- O diagnóstico e a captura dos formulários transportam esse valor dentro do envelope. `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/core/_posicao_volta.html:77`.
- Dashboard e modal o reenviam à view. `app/templates/core/dashboard2.html:19-21`, `app/templates/core/_posicao_volta.html:106-109`.
- A view usa o marcador exclusivamente para decidir se chama `set_pref`. `app/colaboradores/views.py:2733-2738`.
- Os lotes propagam a query string, mas aplicam os filtros pelo mesmo `filtrar_recorte`, independentemente do marcador. `app/colaboradores/views.py:2887-2893,2921-2938,2960-2964`.

Em condições estáveis, o marcador sozinho não modifica o conjunto de colaboradores. `app/colaboradores/services/situacional.py:16-26`.

**FILA 3 — Continuidade dos lotes e da abertura coberta.**

Contraexemplo: a primeira abertura usa preferência A omitida na URL. Antes do lote, a preferência muda para B. O lote volta a consultar a preferência e pode entregar B a partir do offset 30.

A abertura voltada pelo envelope agora leva praça explícita e período. Isso fecha a omissão nesse caminho, mas também conduz à soma viva. Com placar lavrado de 30 e universo vivo de 31, a abertura coberta pode omitir a sentinela e a volta apresentar a 31ª pessoa. `app/colaboradores/views.py:2803-2837,2857-2859,2887-2893,2923-2924`.

## 5. Parâmetros recebidos pelo diagnóstico

Os dois parâmetros são lidos como texto e incorporados aos filtros do envelope. O destino é decidido pelo juiz existente, que valida host, esquema, barras e caracteres de controle. `app/colaboradores/views.py:3093-3103`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7`, `app/core/templatetags/nav_extras.py:60-87`, `app/core/respostas.py:51-120`.

O marcador de reabertura passa por `CSS.escape` antes de compor o seletor. Um marcador adulterado pode apontar para outra linha existente, cuja abertura continua sujeita à autorização do diagnóstico por `get_colaboradores_visiveis`. `app/templates/core/_posicao_volta.html:145-151`, `app/colaboradores/views.py:3095-3098`.

Acesso à preferência de outro usuário pelo envelope não aparece nesse caminho. A preferência sempre usa `request.user`. Injeção executável ou redirecionamento externo por esses dois parâmetros [nao verificado]. `app/colaboradores/views.py:2736-2738`, `app/colaboradores/models.py:205-216`.

**FILA 4 — Envelope permite reenviar uma consulta escritora.**

Contraexemplo: fornecer manualmente `_filtros_painel_volta=praca_id=²` sem `somente_recorte=1`. A volta pode gravar a preferência inválida antes de `int()` falhar, prejudicando também aberturas seguintes. O defeito do GET legado permanece e ganhou o transporte pelo envelope. `app/colaboradores/views.py:2733-2738`, `app/colaboradores/services/situacional.py:22-23`, `app/templates/core/dashboard2.html:20-21`.

## 6. Regularização e volta

A permissão continua decidida exclusivamente por `tem_acao(..., 'regularizar_batida')`. A criação continua pela função canônica, que reúne chamado, regularização e itens numa transação. `app/colaboradores/views.py:3125-3127,3151-3153`, `app/chamados/services/regularizacao_ext.py:234-262`.

**BLOQUEIA 3 — A aba Pendências continua perdendo o recorte na volta.**

Contraexemplo: buscar `silva`, aguardar aplicação, abrir a aba Pendências, clicar numa pessoa com disputa, abrir o chamado e voltar.

A linha de Pendências chama o diagnóstico pela URL antiga, sem `_filtros_painel_volta` e `_abrir_volta`. O diagnóstico entra no ramo de envelope sem os filtros situacionais. Essa aba é carregada normalmente pelo próprio painel nas quatro hospedeiras. `app/templates/colaboradores/partials/painel_situacional.html:287,351-354`, `app/templates/colaboradores/partials/pendencias_disputa.html:9-10`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7`.

A linha de Saúde e a pílula do calendário possuem a cadeia correta quando recebem o envelope. `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/_calendario_grade.html:120`.

**BLOQUEIA 4 — Destino padrão insuficiente para todas as combinações de permissões.**

Contraexemplo: usuário com `regularizar_batida` e `ver_painel_situacional`, mas sem `ver_dashboard_gestao`, realiza regularização válida sem contexto. A porta permite a gravação e redireciona ao dashboard, que entrega o dashboard de colaborador em vez do situacional.

As permissões são independentes no juiz RBAC. Existe ainda o ramo `supervisor_posto`, que redireciona ao dashboard próprio. `app/colaboradores/mixins.py:322-331`, `app/colaboradores/views.py:3125,3157-3158`, `app/core/views.py:179,224-270`.

Distribuição dessas combinações de permissões em produção [nao verificado].

## 7. RED, mutantes e mordida

### PR4

| Execução | Conferência do motivo indicado pelo placar |
|---|---|
| RED | 13 falhas compatíveis com os seis bloqueios e cenários parametrizados. `x_4_placar.txt:3` |
| M1 | Corridas de digitação e seleção. `x_4_placar.txt:4` |
| M2a e M2b | Preservação do recorte e recuperação de falhas. `x_4_placar.txt:5-6` |
| M3a | Consulta antiga sobrescrevendo preferência. `x_4_placar.txt:7` |
| M3b e M3c | Escolha explícita seguida de digitação. `x_4_placar.txt:8-9` |
| M4 | Total do novo recorte. `x_4_placar.txt:10` |
| M5 | Enter nativo na hospedeira. `x_4_placar.txt:11` |
| M6 | Retorno do chamado. `x_4_placar.txt:12` |
| M7a e M7b | Redirect e transporte do envelope. `x_4_placar.txt:13-14` |

Os nomes das falhas correspondem aos comportamentos esperados. Os patches efetivamente executados de cada mutante da pr4 e as asserções específicas que falharam [nao verificado].

### PR5

| Execução | Motivo compatível com o patch fornecido |
|---|---|
| RED | Censo e quatro registros ausentes. `x_4_placar.txt:17` |
| M1 | Registro ausente na recusa por permissão. `x_4_placar.txt:18` |
| M2 | Registro ausente na categoria inválida. `x_4_placar.txt:19` |
| M3 | Registro ausente quando não há itens. `x_4_placar.txt:20` |
| M4 | Registro ausente no vínculo encerrado. `x_4_placar.txt:21` |

Os quatro mutantes descritos têm mordida independente, porque cada teste exige exatamente um registro com o motivo correspondente. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:118-148`.

A asserção efetivamente responsável por cada falha [nao verificado].

**FILA 5 — Os selos ainda aceitam regras quebradas.**

- Retirar a serialização entre gravações de praças distintas pode sobreviver ao cenário da praça, que produz uma única escrita. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:155-167,453-459`.
- A falha exclusiva da gravação paralela pode sobreviver. O cenário de erros exercita digitação e recuperação, sem escolha de praça. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:134-152`.
- A volta pela aba Pendências, pelo modal de Chamados e a submissão nativa do formulário de regularização não são exercitadas pelos testes de volta examinados. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:195-226,482-543`, `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:96-116`.
- O selo AST aceita uma função contendo qualquer chamada ao registrador, mesmo se outra saída deixar de registrar. Os quatro testes HTTP específicos compensam essa limitação para as quatro recusas conhecidas. `app/core/tests/test_contrato_recusa_critica.py:83-95`.

O placar fornecido informa 20.995 testes verdes e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

## 8. Órfãos, juízes e escritores

O juiz da busca continua sendo `qs_colaborador`, consumido pelo mesmo `filtrar_recorte` na tela e nos lotes. O censo permanece com oito ocorrências de `nome__icontains` em `colaboradores/views.py`. `app/core/busca.py:117-152`, `app/colaboradores/services/situacional.py:16-26`, `app/colaboradores/views.py:46,49,683,1160,1831,1833,1840,1842,2760,2937`.

O escritor da preferência continua único na view. Existe agora uma fila de chamadas a esse escritor, com os defeitos dos BLOQUEIOS 1 e 2. `app/colaboradores/views.py:2736`, `app/templates/colaboradores/partials/painel_situacional.html:157-193`.

**FILA 6 — Live-cell, conforme a retirada de B5.**

A substituição independente de uma linha pode furar a visibilidade definida pelo filtro e paginador. Os timers também podem sobreviver em árvores desconectadas, porque consultam `parentNode`. `app/static/js/live-cell.js:48-51,58-82`, `app/templates/colaboradores/partials/painel_situacional.html:124-139,204,357`.

Além disso, `data-nome` continua publicado nas linhas após a retirada da comparação local de busca. Outro consumidor específico dessas linhas [nao verificado]. `app/templates/colaboradores/partials/_ps_linha.html:1`, `app/templates/colaboradores/partials/painel_situacional.html:42-57`.

**FILA 7 — Derivações de plataforma continuam diferentes.**

Contraexemplo: colaborador com device ativo `apk` e token mais recente `app`. O recorte HTTP pode admiti-lo como APK, enquanto a linha e o filtro local utilizam APP. A pr4 passou a transportar a plataforma HTTP no formulário, preservando a restrição, mas as duas derivações continuam. `app/colaboradores/services/situacional.py:29-44,171-185`, `app/templates/colaboradores/partials/painel_situacional.html:55,278`.

## Veredito

A pr5 cumpre o brief das quatro recusas explícitas. Os quatro bloqueios restantes estão na integração de praça e volta introduzida pelas fatias anteriores. `app/colaboradores/views.py:3121-3158`, `app/templates/colaboradores/partials/painel_situacional.html:174-217`, `app/templates/colaboradores/partials/pendencias_disputa.html:10`.

Gravação de dinheiro errado, alteração de competência exportada e ocorrência efetiva dos contraexemplos em produção [nao verificado].

Nenhum arquivo foi criado, editado ou apagado. O laudo foi entregue nesta resposta.

## 20/12 11:35 · sessao 24935d3db2b0 · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/api/views.py:1006

# r.md — BO-ROTULO-FILA-DO-VERIF-RF2 — i7

Cura implementada na cópia da base `0b47af4c609db0b0a42680bb84547a47e8bc83fb`, com fotografia compartilhada para lista, rótulo e disponibilidade de correção. `app/api/views.py:1006-1018,1095-1122`.

## 1. Decisões

| Decisão | Implementação |
|---|---|
| D1 | União das perguntas do fio com o universo da consulta do app. A eleição pelo destino também aproveita a carga. `app/chamados/services/fio.py:347-360,380` |
| D2 | Parâmetros opcionais, consultas originais preservadas nos caminhos sem fotografia e retorno de cinco elementos. `app/chamados/services/fio.py:361-381`, `app/chamados/services/pergunta_no_app.py:45-83` |
| D3 | O serializador recebe diretamente as instâncias compartilhadas, eliminando `perguntas_julgadas` e a substituição por PK. `app/api/views.py:1006-1018,1095` |
| D4 | C6 em lote sobre toda a união. Correção avaliada antes da espera do rótulo. `app/chamados/services/pergunta_no_app.py:64-67`, `app/api/views.py:1095-1096,1122` |
| D5 | Preservados o recorte do fio, a ordem, a partição e o predicado de correção. Paridade em execução [nao verificado]. `app/chamados/services/fio.py:365-381`, `app/chamados/services/pergunta_no_app.py:64-83,110`, `app/chamados/models.py:2700-2706` |
| D6 | Alterações restritas aos quatro arquivos autorizados, conforme `git status`. `app/api/views.py:1006`, `app/chamados/services/fio.py:306`, `app/chamados/services/pergunta_no_app.py:45`, `app/api/tests/test_rotulo_da_espera_no_app.py:204` |

**Limite da fotografia:** cartões O318 também possuem uma leitura por domínio de fatos para a projeção dos marcos. Essa leitura continua em `app/api/views.py:1066` e `app/chamados/services/declaracao_texto.py:612-621`. A contagem global de leituras nesses cartões está [nao verificado].

## 2. RED-CERTO

| Teste | Asserção e motivo esperado do RED | [nao verificado]
|---|---|
| T1 — resposta concorrente | O POST ocorre imediatamente após a primeira carga. O GET em curso conserva a pergunta pendente, a espera e a correção indisponível. O seguinte mostra a resposta e libera a correção. A base mistura as fotografias. `app/api/tests/test_rotulo_da_espera_no_app.py:265-309` |
| T1 — nascimento | A reabertura administrativa real cria uma pergunta. Lista e cobrança passam a mostrá-la juntas no GET seguinte. A base pode anunciar a espera com lista vazia. `app/api/tests/test_rotulo_da_espera_no_app.py:311-335` |
| T2 | Cada pergunta recebe um julgamento frio por GET. A reabertura real da competência produz a mudança conjunta dos três campos no GET seguinte. A base julga novamente a morta. `app/api/tests/test_rotulo_da_espera_no_app.py:337-378` |
| T3 | Igualdade de consultas entre uma e cinco perguntas datadas, nos cenários de vivas e mortas. Também exige correção avaliada antes do rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:204-263` |
| T4 | Fotografia coerente após pedido de correção pela porta real. `app/api/tests/test_rotulo_da_espera_no_app.py:396-417` |
| T5 | Caracterização dos leitores tradicionais. Espera 3 consultas para o fio com container, 4 com eleição adicional pelo destino e 2 para a consulta do app. Os números são derivados por leitura da base, com medição em execução [nao verificado]. `app/api/tests/test_rotulo_da_espera_no_app.py:380-394` |

### Asserção trocada em T4

A asserção anterior exigia `resposta_colab == 'Confirmo.'`. Agora exige `resposta_colab == ''`, `respondida_em is None`, rótulo de espera e correção indisponível. A correção pedida antes da carga já devolveu a pergunta à fila quando a fotografia é obtida. `app/api/tests/test_rotulo_da_espera_no_app.py:396-417`.

R1–R9, titular gestor e OS6 foram preservados. `app/api/tests/test_rotulo_da_espera_no_app.py:103-188,419`, `app/folha/tests/test_os6_botao_do_dia_c6.py:300-326`.

## 3. LEI-AKITA

- **Origem:** `app/chamados/services/fio.py:306`.
- **Testemunha:** `app/chamados/juizes.py:936`.
- **RED:** `app/api/tests/test_rotulo_da_espera_no_app.py:285,311,337`.
- **Demais leitores:** `app/chamados/views.py:235`, `app/chamados/models.py:2725`, `app/chamados/services/fio.py:453,503`, `app/chamados/juizes.py:1886`, `app/colaboradores/services/ficha.py:166`, `app/api/views.py:2467`, `app/chamados/services/aviso_pendencia.py:9`, `app/chamados/services/cobranca.py:48`.
- **Juízes novos:** 0. `app/chamados/services/pergunta_no_app.py:65-67`.
- **Padrão:** Single Source of Truth. `app/api/views.py:1006-1010`.

## 4. Comando dos testes para o Code [nao verificado]

A partir de `app/`:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  api.tests.test_rotulo_da_espera_no_app \
  chamados.tests.test_contract_pergunta_viva \
  chamados.tests.test_e3_degrau_dono_e_porta \
  folha.tests.test_os6_botao_do_dia \
  folha.tests.test_os6_botao_do_dia_c2 \
  folha.tests.test_os6_botao_do_dia_c3 \
  folha.tests.test_os6_botao_do_dia_c4 \
  folha.tests.test_os6_botao_do_dia_c5 \
  folha.tests.test_os6_botao_do_dia_c6
```

Suite, motivos observados dos REDs e morte dos mutantes [nao verificado]. [nao verificado]

## 5. Mutantes

Os quatro blocos passaram individualmente por `git apply --check --recount --unidiff-zero` contra a árvore entregue.

### M1 — Restaurar duas cargas

Volta a consultar o app antes da carga do fio. T1 e T4 devem detectar a incoerência. `app/api/tests/test_rotulo_da_espera_no_app.py:285-335,396-417`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -990,0 +991 @@
+    consulta = consulta_do_app(colab)
@@ -1010 +1010,0 @@
-    consulta = consulta_do_app(colab, perguntas_carregadas=perguntas_carregadas)
```

### M2 — Julgar a morta novamente

Descarta o memo das perguntas julgadas mortas, provocando novo julgamento frio quando a correção ou a espera as consulta. T2 e T3 devem falhar. `app/api/tests/test_rotulo_da_espera_no_app.py:252-263,337-378`.

```diff
diff --git a/app/chamados/services/pergunta_no_app.py b/app/chamados/services/pergunta_no_app.py
--- a/app/chamados/services/pergunta_no_app.py
+++ b/app/chamados/services/pergunta_no_app.py
@@ -66,0 +67,3 @@
+    for p in perguntas:
+        if p not in vivas:
+            p.__dict__.pop('_pv_memo', None)
```

### M3 — Retirar as perguntas de disputa não eleita

Suprime a inclusão do universo do app na união. R9 deve falhar pela ausência da pergunta não eleita no payload. `app/api/tests/test_rotulo_da_espera_no_app.py:179-188`.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -348 +347,0 @@
-        _alvo_q |= Q(disputa__colaborador_id=colaborador_id) & PerguntaDisputa.q_vivas()
```

### M4 — Retirar as mortas da eleita

Aplica indevidamente o pré-filtro de vitalidade ao universo completo do fio. R6 deve falhar porque a morta excluída pelo SQL deixa de passar pelo C6. `app/api/tests/test_rotulo_da_espera_no_app.py:144-157`.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -347,0 +348 @@
+        _alvo_q &= PerguntaDisputa.q_vivas()
```

## 6. Verificação local e entrega

- `python3 -m py_compile`: código de saída 0 nos quatro arquivos alterados, com cache direcionado ao diretório temporário e removido em seguida.
- `git diff --check`: código de saída 0.
- `git status`: somente os quatro arquivos autorizados.
- Busca por bytecode em `app/api/` e `app/chamados/`: resultado vazio.
- Desvio de procedimento: houve janelas de leitura ligeiramente superiores à dieta, inclusive `app/api/views.py:1041-1170` e `app/chamados/services/fio.py:220-350`. Uma chamada auxiliar que importava apenas `sys` também ocorreu sem a variável de ambiente solicitada.

**Construção entregue. Certificação pelo Code e pelo opus verificador pendente** [nao verificado].

## 20/12 11:22 · sessao 75087bcd73bc · ABSOLVIDA-PELA-FOLGA · leitura · origem=Code

RESUMO: achado | proximo: selar a origem do dia na emissao das perguntas, depois da jan3 | onde: app/chamados/services/disputa_emissao.py:1317,1394,451

## 1. Rastro dos sete casos

Há uma limitação importante na prova. A sonda recupera o instante do log `pergunta_emitida`, mas lê o destino, a célula, a data e o contexto **atuais**. O próprio log contém o dia e o destino no nascimento, campos que a sonda deixou de extrair. Assim, é possível identificar os caminhos compatíveis com cada nascimento, mas a atribuição individual ao produtor permanece parcialmente inferida. `x_2_sonda.md:39-57`, `app/chamados/models.py:3693-3696`

Todas as datas abaixo são de dezembro de 2026.

| Pergunta | Produtor e caminho mais compatível | Campo que fornece o dia | Dia correto do turno aberto |
|---|---|---|---|
| **70089** | Nascimento às 05:30:39, compatível com o julgamento periódico da célula, seguido de `fabrica_da_celula.perguntar` e `gerar_perguntas_disputa`. Sem destino atual. Produtor individual [nao verificado]. | `cel.data`, transportado para `contexto[motivo]['data']`. `app/chamados/services/fabrica_da_celula.py:174,221` | **10/12**, caso a pergunta cobre a entrada 178135, de 10/12 às 06:11, ainda presente entre as pendentes. `x_1_rastro.txt:3` |
| **70672** | Nascimento às 07:32:38, compatível com o `vigia_de_hora` julgando o fim do plantão. Destino `batida_ausente` já existente desde 12/12 às 19:30, cobrando entrada. Também compatível com o repasse pela ata. Produtor individual [nao verificado]. | Data da célula ou `contexto_json['data_turno']` do chamado 44798. `app/chamados/services/disputa_emissao.py:1333-1340` | **11/12**, se cobra a saída da entrada 179679, de 11/12 às 18:55. Ela consta nas pendentes. `x_1_rastro.txt:4` |
| **71130** | Nascimento às 06:31:28, cinco segundos após o `batida_ausente` 45048. Forte compatibilidade com criação do chamado → sinal do cartório → fábrica da célula, ou repasse imediato pela ata. `app/chamados/signals.py:203-241` | `data_turno=13/12`, com saída prevista em 14/12 às 00:00. `x_1_rastro.txt:5` | **13/12 para o marco explicitamente identificado pelo destino.** Outro turno que a pergunta efetivamente cobrasse [nao verificado]. |
| **71586** | Nascimento às 07:32:32. Destino `batida_ausente` 45189, aberto na noite anterior para cobrar entrada. Caminho compatível com julgamento periódico da célula ou repasse pela ata. Produtor individual [nao verificado]. | `data_turno=14/12` do destino ou `cel.data`. `app/chamados/services/disputa_emissao.py:1333-1340`, `app/chamados/services/fabrica_da_celula.py:174` | **13/12**, se cobra a saída da entrada 181221, de 13/12 às 19:01. Identidade do turno cobrado [nao verificado]. `x_1_rastro.txt:6` |
| **72496** | Nascimento às 00:30:56, sem destino atual. Compatível com a fábrica acionada pelo julgamento periódico da célula. Produtor individual [nao verificado]. | `cel.data` ou data fornecida ao gerador da disputa. `app/chamados/services/disputa_emissao.py:392-398,451-478` | **15/12**, se cobra a saída da entrada 183125, de 15/12 às 19:05. Identidade do turno cobrado [nao verificado]. `x_1_rastro.txt:7` |
| **73151** | Nascimento às 06:20:41, três segundos após o chamado `turno_aberto` 45913. Caminho compatível com `processar_alertas_turno._abrir_chamado_critico`, sinal e repasse. `app/ponto/management/commands/processar_alertas_turno.py:324-385` | `TurnoMaterializado.data_turno` ou dia julgado da entrada do episódio. | **17/12**, exatamente o dia gravado. A entrada declarada corresponde à batida 184968 e a saída 185320 também pertence a 17/12. `x_1_rastro.txt:8` |
| **73899** | Nascimento às 07:32:21. Mesmo padrão de 71586, inclusive a mesma disputa 7664. Destino `batida_ausente` 46110, existente desde 18/12 às 19:31. Compatível com julgamento periódico ou repasse pela ata. Produtor individual [nao verificado]. | `data_turno=18/12` do destino ou `cel.data`. `app/chamados/services/disputa_emissao.py:1333-1340` | **17/12**, se cobra a saída da entrada 185056, de 17/12 às 19:07. Identidade do turno cobrado [nao verificado]. `x_1_rastro.txt:9` |

### O que os horários demonstram

O `vigia_de_hora` roda a cada dez minutos, seleciona as células de hoje e ontem e chama `julgar_celula` com a data da célula. O `processar_alertas_turno` roda a cada cinco minutos e o `processar_alertas_avancados` a cada trinta. Os horários dos sete nascimentos são compatíveis com mais de um desses caminhos. `app/config/crons.py:397-402`, `app/ponto/services/vigia_de_hora.py:158-183`

Os contextos `qtd`, `ultima_em`, `hora_abertura` e `entradas_pendentes` indicam disputas que acumularam ocorrências. O contexto é fundido a cada atualização, inclusive depois do nascimento da pergunta. Seu campo `data` atual não demonstra qual valor entrou na emissão original. `app/chamados/services/disputa_emissao.py:592-619`, `app/chamados/detector_anomalias.py:35-53`

## 2. Classes pelo produtor

O código permite distinguir três caminhos de alimentação do escritor único.

**A. Fábrica da célula**

`julgar_celula` → `perguntar_pela_celula` → `perguntar` → `criar_ou_atualizar_disputa` → `gerar_perguntas_disputa`.

O dia vem de `cel.data`. É o caminho provável de 70089 e 72496 e também pode produzir as quatro perguntas com destino `batida_ausente`. `app/ponto/services/cartorio.py:1178-1183`, `app/chamados/services/fabrica_da_celula.py:174,221`

**B. Repasse pela ata do chamado**

`criar_disputa_a_partir_de_chamados_orfaos` → `_por_ata` → `_complementar_marcos_faltantes` → `_criar_pergunta_se_couber`.

O dia vem do campo declarado pelo catálogo do chamado. Para `batida_ausente`, é `data_turno`. É o outro caminho compatível com 70672, 71130, 71586 e 73899. `app/chamados/catalogo/modulos.py:105,219-225`, `app/chamados/services/disputa_emissao.py:1317-1342,978-987`

**C. Repasse de turno aberto identificado pela batida**

`processar_alertas_turno` → chamado `turno_aberto` → repasse agrupado por batida → T1 → emissão.

É compatível com 73151, cuja data está correta. `app/ponto/management/commands/processar_alertas_turno.py:335-385`, `app/chamados/services/disputa_emissao.py:1347-1378`

Há ainda o fallback `sem_origem`, que lê `data_evento_do_contexto`. Ele merece a mesma fatia porque pode transformar `entrada_timestamp` ou `horario_previsto` diretamente em uma data, sem julgamento do turno. Sua participação nos sete casos é [nao verificado]. `app/chamados/services/disputa_emissao.py:1393-1409`, `app/chamados/data_evento.py:7-39`

### Por que o escritor único permite o erro

`orfao_14h` pertence à família MARCO. A porta recebe uma chave de dia e, nessa família, `dia_do_turno_da_linha` chama `dia_do_turno_da_celula(d)`. Esta função declara o dia recebido como dia do turno. Portanto, uma chave errada fornecida pelo produtor pode atravessar o contrato de saída e selecionar a célula errada. `app/chamados/catalogo/motivos.py:34`, `app/chamados/services/fio.py:2160-2170`, `app/ponto/turnos.py:3099-3103`, `app/chamados/models.py:3534-3555`

O ponto único de escrita continua sendo `gravar_dia_do_fato`. `app/chamados/models.py:3673-3685`, `app/chamados/services/fio.py:1072-1082`

## 3. Alcance da jan3

**A jan3 não cura diretamente nenhum desses produtores de `data_evento`.** [x_4_jan3.patch, alterações em `app/ponto/registro_batida.py:205`, `app/ponto/propositor.py:345` e `app/chamados/services/materializacao.py:924`]

Ela corrige dois consumidores relevantes:

- F6 passa a exigir o dia julgado na guarda de competência da batida administrativa. `app/ponto/janelas.py:87` (diff x_4).
- `dia_posicional_completo` passa a consumir o mapa de dias do juiz, corrigindo o veto posicional usado em `turnos_abertos_de`. `app/ponto/propositor.py:345` (diff x_4), `app/chamados/reconciliador.py:107-116`.

Continuam fora da jan3 a alimentação da fábrica pela célula, o repasse pela ata e o fallback por contexto. `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/disputa_emissao.py:1333,1394`

## 4. O caminho que escapou em 73899

A f21 entrou no ar às 03:31:33 de 19/12. A pergunta 73899 nasceu às 07:32:21. `app/docs/RELATO.md:1119`, `x_1_rastro.txt:9`

O caminho que continua aberto na cópia é o da **pergunta de marco datada pela célula ou pelo chamado**. A data declarada pelo destino passa como fonte forte em `dia_do_fato`, e o escritor de MARCO aceita essa chave. A resolução do dia pela batida só ocorre quando há episódio identificado. `app/chamados/juizes.py:102-132`, `app/chamados/services/fio.py:2163-2170`

No caso 73899, o destino declara 18/12 e a entrada anterior observada pertence a 17/12. Se a cobrança efetivamente se destina à saída dessa entrada, esse é o caminho que escapou. A identificação desse episódio no instante do nascimento permanece [nao verificado]. `x_1_rastro.txt:9`

## 5. CONTRATO — fatia posterior à jan3

**Lei:** L-085. O dia da pergunta sobre a saída de um turno identificado é o dia de início desse turno. `app/docs/LEIS.md:119`

**Padrão:** escritor único e juiz único. `app/chamados/services/fio.py:2138-2158`

### Arquivos

| Arquivo | Papel na fatia |
|---|---|
| `app/chamados/services/disputa_emissao.py:310,1317,1393` | Alimentação do dia nos caminhos da emissão. |
| `app/chamados/services/fabrica_da_celula.py:160-176` | Preservação da origem do dia no ato da célula. |
| `app/chamados/data_evento.py:16-39` | Leitor de contexto com fallbacks civis. |
| `app/chamados/juizes.py:90-174,2529` | Validação do dia do chamado e da resolvedora. |
| `app/chamados/models.py:3476-3555` | Porta de nascimento. |
| `app/chamados/services/fio.py:1072,2138` | Escritor único e contrato do dia. |
| `app/chamados/tests/test_pergunta_no_app.py`, `app/chamados/tests/test_plantio_noturno_mais1.py` | Módulos existentes para os REDs da emissão. `:167`, `:3` |

### Leitores

- `dia_do_fato`, `_derivar_chamado_destino` e `resolvedora_valida`. `app/chamados/juizes.py:90,2529`, `app/chamados/services/disputa_emissao.py:170`.
- O C6 lê o dia gravado da pergunta. O reconciliador seleciona a célula vinculada e pergunta ao C6 antes do carimbo de absolvição. `app/chamados/juizes.py:346-350`, `app/chamados/reconciliador.py:798-862`.
- O plantio também consome o dia da pergunta. `app/chamados/services/materializacao.py:440-443`.

### Escritores

- Nascimento → `PerguntaDisputa.abrir` → `_nascer` → `gravar_dia_do_fato`. `app/chamados/models.py:3424,3476,3676`.
- Costura → `reapontar_resolvedora`. `app/chamados/services/fio.py:1114`.
- Acervo → `rechavear_data_evento`, com as guardas existentes. `app/chamados/services/fio.py:1316-1384`.

### DECISÕES

1. **D1 — Turno identificado.** O produtor que conhece a entrada consulta `ponto.turnos.dia_do_turno_da_batida(colaborador, entrada)`. Já existe a fachada `escala.servico_jornada.resolver_data_evento` para essa operação. Juízes novos = 0. `app/ponto/turnos.py:3070-3096`, `app/escala/servico_jornada.py:495-509`.

2. **D2 — Marco nominal da célula.** A data continua sendo a do marco da própria célula quando essa é a fonte do fato. Uma saída nominal faltante também pode existir em dia sem entrada registrada. `app/ponto/turnos.py:3099-3103`, `app/chamados/services/disputa_emissao.py:954-987`.

3. **D3 — Divergência de fontes.** Quando há entrada identificada e dia declarado pelo chamado, conferir ambos antes da criação. Se o T1 responder outro dia, a emissão deve usar a fonte julgada e passar pela validação existente da resolvedora. Caso o destino ainda fale de outro turno, a porta recusa a associação. `app/chamados/models.py:3534-3549`, `app/chamados/juizes.py:2529`.

4. **D4 — Fallback civil.** O ramo `sem_origem` deve consumir o leitor existente do dia do chamado e, quando houver instante e tipo do episódio, a resposta de T1. A leitura de `[:10]` de um timestamp não pode sustentar sozinha uma pergunta sobre turno identificado. `app/chamados/services/disputa_emissao.py:1394`, `app/chamados/data_evento.py:7-39`, `app/chamados/juizes.py:144-174`.

5. **D5 — Proveniência do ato.** A chamada complementar da fábrica em `gerar_perguntas_disputa(d, [motivo])` deve conservar o envelope explícito do dia julgado, como a chamada que já usa `contexto_emissao`. Hoje ela volta a ler o contexto agregado. Seu efeito nos sete casos é [nao verificado]. `app/chamados/services/fabrica_da_celula.py:174-176`, `app/chamados/services/disputa_emissao.py:318-326,769-775`.

6. **D6 — Fonte desconhecida.** Sem episódio identificado ou marco nominal determinado, aplica-se a abstenção existente de pergunta de hora sem dia. `app/chamados/services/disputa_emissao.py:451-457`.

### REDs com datas fixas

São casos propostos para execução pelo construtor. A reprodução e o resultado RED ainda são [nao verificado].

| RED | Dado de entrada pelos produtores reais | Resultado exigido |
|---|---|---|
| R1 — absolvida pela folga | Entrada 10/12/2026 às 06:11, saída faltante, célula de 11/12 de folga, julgamento às 05:30 de 12/12. | Se a pergunta cobra essa entrada, `data_evento=10/12`, célula de 10/12. A folga de 11/12 não a absolve. Âncora 70089. `x_1_rastro.txt:3` |
| R2 — destino de entrada antigo | Entrada 11/12 às 18:55, chamado `batida_ausente` de 12/12 às 19:30 com marco E faltante, emissão às 07:32 de 13/12. | Separar as duas cobranças pela origem do fato. Saída da entrada de 11/12 pertence a 11/12. Âncora 70672. `x_1_rastro.txt:4` |
| R3 — recorrência depois da cura | Entrada 17/12 às 19:07, chamado de entrada de 18/12 às 19:31, disputa anterior reutilizada, emissão às 07:32 de 19/12. | Se emitida para a entrada real, dia 17/12. Segunda passagem conserva a identidade. Âncora 73899. `x_1_rastro.txt:9` |
| R4 — marco nominal legítimo | Turno de 18/12 às 19:00 até 19/12 às 07:00, ausência de ambas as marcas e ata acusando ambas. | As duas perguntas nominais pertencem a 18/12, mesmo havendo entrada órfã de outro turno anterior. `app/chamados/services/disputa_emissao.py:954-987` |
| R5 — saída à meia-noite | Chamado `batida_ausente`, `data_turno=13/12`, `horario_previsto=14/12T00:00:00-03:00`, motivo `orfao_14h`. | Preservar 13/12. Âncora 71130. `x_1_rastro.txt:5` |
| R6 — turno explicitamente identificado | Entrada 17/12 às 18:52:58, chamado `turno_aberto` às 06:20 de 18/12, saída às 06:57 de 18/12. | Pergunta de 17/12, célula de 17/12, fechamento pelo fato correto. Âncora 73151. `x_1_rastro.txt:8` |

### Mutantes — trocas literais

Proposta de mutação, com execução [nao verificado].

| Mutante | Troca literal | Caso que deve matar |
|---|---|---|
| Repasse volta ao contexto | `data_evento = dia_do_turno_da_batida(colaborador, batida_origem)` → `data_evento = _ddc(canonico.contexto_json)` | R1/R3, com contexto civil divergente. `app/chamados/services/disputa_emissao.py:1363` |
| Emissão ignora envelope | `contexto_emissao=contexto or {}` → `contexto_emissao=None` | R3, com contexto anterior divergente do ato corrente. `app/chamados/services/disputa_emissao.py:770` |
| Marco passa ao dia seguinte | `data_evento=_dtc_g(_dia_p)` → `data_evento=_dtc_g(_dia_p + __import__('datetime').timedelta(days=1))` | R5/R6. `app/chamados/services/disputa_emissao.py:478` |
| Validação aceita divergência | Na validação proposta em D3, `if dia_julgado is None or dia_julgado != dia_pedido:` → `if dia_julgado is None:` | R1/R3. Sítio novo proposto. [nao verificado] |

A fatia só deve ser considerada demonstrada quando os casos produzirem a pergunta pela porta real, com a data, a FK da célula, o destino e a decisão do C6 conferidos. O contrato já possui os pontos para fazer essas verificações. `app/chamados/models.py:3534-3555`, `app/chamados/reconciliador.py:829-862`

## 6. Falsos positivos da sonda

**73151 é o contraexemplo demonstrado.** O chamado identifica a entrada de 17/12 e a própria sonda devolve 17/12 como dia do turno tanto da entrada quanto da saída. A pergunta tem esse mesmo dia. Sua emissão respeita L-085. `x_1_rastro.txt:8`, `app/docs/LEIS.md:119`

**71130 também apresenta coerência documental.** O destino cobra uma saída prevista à meia-noite de 14/12, pertencente ao dia de turno 13/12. A existência de outra entrada órfã no histórico não demonstra identidade com essa cobrança. `x_1_rastro.txt:5`, `app/ponto/turnos.py:3099-3103`

Para 70672, 71586 e 73899, os chamados de entrada ausente podem corresponder a um dia nominal que posteriormente passou a cobrar também a saída. A ata histórica é necessária para distingui-los de uma saída indevidamente atribuída ao dia seguinte. `app/chamados/services/disputa_emissao.py:954-987`

O classificador `_fonte_viva` identifica candidatos pela coincidência entre o dia da saída esperada de um turno anterior e `data_evento`. Essa coincidência precisa ser confrontada com a identidade da cobrança nominal. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:109-120`

**Resultado da leitura:** há caminhos de emissão ainda capazes de entregar uma data declarada sem conferência com uma entrada identificada. A contagem de sete nascimentos defeituosos e a atribuição exata de cada nascimento ao cron correspondente permanecem [nao verificado]. A fatia deve levar os REDs acima e a conferência da fonte, incluindo o controle positivo de 73151.

Leitura concluída. Nenhum arquivo criado, editado ou apagado.

## 20/12 11:14 · sessao ce736e85a442 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: continuar | proximo: fechar a atomicidade dos efeitos do Resolver na origem da emissao e completar os RED | onde: app/ponto/management/commands/detectar_ausencias.py:790

## 1. Classe dos dois bloqueios

Sim. A classe é **violação da atomicidade do ato composto**. A jan3 generalizou o rollback das escritas no banco, mas deixou escapar efeitos externos do mesmo ato. `app/ponto/services/veredito_celula.py:490-528`, `app/ponto/management/commands/detectar_ausencias.py:790-799`.

**DECIDIDO PELA LEI — CONTINUAR | contestavel.** A LEI-AKITA 1, 5 e 6 exige cura na origem, RED e tratamento do bug no caminho. A L-123 exige fechar a classe. Existe mecanismo transacional já utilizado no código para essa finalidade. `CLAUDE.md:10-24`, `app/docs/LEIS.md:146`, `app/colaboradores/services/desligamento.py:267`.

Há uma ressalva quanto ao rito. O corte LACO-MEDE-IMPACTO exige medir colaboradores e minutos por competência. Os anexos não fornecem essa medida, e o próprio BACKLOG registra ausência de trilha dos pushes de atos desfeitos. Impacto quantitativo [nao verificado]. A decisão técnica de continuar está fundamentada na regressão e no portão obrigatório da fatia. A conferência quantitativa do rito permanece pendente. `app/docs/CORTES.md:736,770-776`, `app/docs/BACKLOG.md:2248`, `CLAUDE.md:162-167`.

## 2. Main versus jan3

**O push síncrono já existe na main. A jan3 cria uma manifestação regressiva específica desse defeito, pois agora pode desaparecer o chamado cuja URL já foi enviada.** As duas conclusões decorrem da comparação do mesmo percurso, invertendo o x_4 fornecido. `app/ponto/management/commands/detectar_ausencias.py:790-799`, `app/ponto/services/veredito_celula.py:512-528`.

### Alcançabilidade pela produção

O contraexemplo deve ter estas condições, além das duas competências indicadas no laudo.

1. Colaborador ativo, com adesão anterior por batidas apuráveis, escala semanal trabalhando em 19 e 20/11/2026 e célula de 19/11 ainda sem cobrança. O cartório considera o histórico de adesão, e a escala semanal permite trabalho nos dois dias consecutivos. `app/ponto/services/cartorio.py:1426-1435`, `app/escala/models.py:966-970`.
2. Em 21/11/2026, às 12h locais, o DP usa Resolver para declarar trabalhado o plantão de 20/11, 19h–07h. A URL, a view e a porta produtiva existem. `app/ponto/urls.py:58`, `app/ponto/views.py:3601-3617,3653-3665`.
3. A porta entra no `atomic`, trava o colaborador, simula e materializa a entrada de 20/11. A entrada pertence à competência aberta. `app/ponto/services/veredito_celula.py:365-385,428-470,490-497`, `app/ponto/janelas.py:108-116`.
4. O `post_save` da batida alcança o cartório e inclui o julgamento da véspera. `app/ponto/registro_batida.py:225-234`, `app/ponto/signals.py:97-139,167-172`.
5. **O julgamento pode ocorrer dentro da transação do Resolver.** Existe um ramo que posterga julgamento por ordem de trava, mas a primeira lavra ordinária, sem a condição de inversão, segue pela transação aninhada síncrona. O RED deve demonstrar expressamente que entrou nesse ramo. `app/ponto/services/cartorio.py:1081-1086,2430-2456,2488-2494`.
6. A célula de 19/11 pode receber `FURO_SEM_COBRANCA`. O cartório admite dia passado dentro do horizonte de emissão. O emissor também aceita data anterior ao dia corrente, observadas suas demais guardas. `app/ponto/supra_juiz.py:364-422`, `app/ponto/services/cartorio.py:2055-2128,2406-2429`, `app/ponto/management/commands/detectar_ausencias.py:681-726`.
7. A escala semanal entra no ramo de envio à supervisão. O chamado nasce pela porta produtiva e seu PK entra na URL entregue ao push. `app/ponto/management/commands/detectar_ausencias.py:590-605,705-726,749-752,790-799`.
8. A saída de 21/11 encontra dezembro exportado e recebe a recusa da F6. `app/ponto/janelas.py:108-116`, `app/ponto/services/veredito_celula.py:490-499`.

### Resultado comparado

| Estado | Main, pela inversão do x_4 | Jan3 |
|---|---|---|
| Entrada de 20/11 | Gravada | Desfeita |
| Saída de 21/11 | Recusada | Recusada |
| Chamado nascido em 19/11 | A criação sobrevive ao ato | Criação desfeita |
| Envio externo síncrono | Pode ocorrer | Pode ocorrer |
| Fechamento administrativo de 20/11 | Prossegue | Interrompido pela recusa |

Fonte da comparação. `app/ponto/services/veredito_celula.py:490-540`, `app/ponto/management/commands/detectar_ausencias.py:790-799`, `app/chamados/push_utils.py:39-47`, lado anterior do x_4 fornecido.

A main já possui outros caminhos de rollback capazes de expor a deficiência do push síncrono. A ocorrência específica acima decorre do rollback acrescentado pela jan3. `app/ponto/services/veredito_celula.py:365,520-528`, `app/docs/BACKLOG.md:2248`.

Execução do contraexemplo, destinatários e entrega efetiva em produção [nao verificado].

## 3. Censo dos efeitos externos

### 3.1. Alcançados pelo Resolver

O censo encontra um segundo percurso de push que precisa entrar na cura. [nao verificado]

| Efeito | Sítio | Fronteira |
|---|---|---|
| WebPush à supervisão | `app/ponto/management/commands/detectar_ausencias.py:790-799` | Síncrono |
| WebPush ao colaborador pelo repasse de órfãos | `app/ponto/management/commands/detectar_ausencias.py:804-831`, `app/chamados/services/disputa_emissao.py:1148,1174,1457-1458,2074-2082` | Síncrono |
| FCM ao colaborador pelo mesmo repasse | `app/chamados/services/disputa_emissao.py:2082`, `app/chamados/fcm_utils.py:85` | Síncrono |
| Notificação PostgreSQL da batida | `app/ponto/signals.py:51-57`, `app/ponto/realtime.py:24-43` | Pela conexão da transação |
| Consumidor de ausência | `app/ponto/signals.py:290-311` | `on_commit` |
| Recalcular fechamento | `app/ponto/services/fechamento.py:2294-2296` | `on_commit` |
| Julgamento postergado por ordem de trava | `app/ponto/services/cartorio.py:2430-2456` | `on_commit`, no ramo específico |

A fábrica ordinária da célula silencia WebPush e FCM de disputa. O repasse direto do detector pode chamar a emissão com `notificar=True`. Portanto, existem dois sítios emissores a proteger na fatia. `app/chamados/services/fabrica_da_celula.py:180-222`, `app/chamados/services/disputa_emissao.py:1148,1457-1458,2054-2086`.

O `pg_notify` usa a conexão do ato. Sua entrega está subordinada à transação PostgreSQL. Execução dessa propriedade na cópia [nao verificado]. `app/ponto/realtime.py:35-43`.

Quanto aos outros tipos:

- **Arquivo:** o Resolver não fornece foto nem documento aos escritores que chama. `app/ponto/services/veredito_celula.py:492-508`.
- **E-mail e HTTP além dos transportes de push:** caminho alcançável pelo Resolver [nao verificado]. [nao verificado]
- **Notas, auditoria, chamados, perguntas, eventos e outbox:** são escritas do ato no banco. `app/ponto/services/veredito_celula.py:224-243`, `app/ponto/nucleo.py:59-68`.

### 3.2. Demais efeitos comprovadamente dentro de atos transacionais

| Efeito | Sítio | Proteção |
|---|---|---|
| Push ao DP em regularização | `app/ponto/utils.py:9-77,81-157` | Síncrono dentro de `atomic` |
| Emissão de disputa nova ou agregada | `app/chamados/services/disputa_emissao.py:718-782` | WebPush e FCM síncronos |
| Repasse e âncora | `app/chamados/services/disputa_emissao.py:1174,1458,1492,1560,2074-2082` | WebPush e FCM síncronos |
| Recobrança | `app/chamados/views.py:1468-1486`, `app/chamados/services/disputa_emissao.py:2023-2034` | FCM síncrono |
| Envio de holerite | `app/holerite/servicos.py:38-51,107-155` | Push síncrono, com recibo |
| Foto de batida | `app/ponto/registro_batida.py:350-384,457-472` | Escrita em storage dentro do ato |
| Documento de ausência | `app/ponto/services/ausencia.py:318-356,475-492,688-721` | Compensação da falha do ato próprio |
| Carta de permuta | `app/ponto/portas/carta_permuta.py:27-40` | Compensação por exceção |
| Arquivos de holerite | `app/holerite/motor.py:406-409,427,481-507` | Storage síncrono, com possibilidade de orfandade registrada no código |
| Arquivo de reversão de vínculos de ausência | `app/ponto/services/ausencia.py:1897-1929` | Escrita e compensação explícita |

O rollback exterior de um ato que já terminou seu `atomic` interno merece prova própria nos caminhos com compensação de storage. Essa garantia [nao verificado]. `app/ponto/services/ausencia.py:475-492`.

### 3.3. Censo nominal dos chamadores de `chamados/push_utils.py`

Legenda:

- **C** — agendado por `on_commit`.
- **S** — chamada síncrona. A existência de transação exterior depende do caminho chamador.
- **A** — chamada síncrona dentro de transação confirmada acima.

#### `push_supervisao` [nao verificado]

| Chamador | Forma |
|---|---|
| `app/chamados/views.py:1399` | S |
| `app/chamados/services/acoes_disputa.py:296` | S, após atomic próprio |
| `app/chamados/services/abertura.py:77` | S |
| `app/api/views.py:2158` | S |
| `app/ponto/views.py:3287` | S |
| `app/ponto/services/geofence.py:333` | S |
| `app/ponto/services/triagem_batida.py:386` | S, após atomic próprio |
| `app/ponto/management/commands/processar_alertas_turno.py:361` | S |
| `app/ponto/management/commands/alertar_disputas_pendentes.py:103` | S |
| `app/ponto/management/commands/detectar_ausencias.py:792` | **A pelo Resolver**, S no cron quando em autocommit |

#### `push_dp` e `push_colaborador` [nao verificado]

| Arquivo e chamadas | Forma |
|---|---|
| `app/chamados/views_regularizacao.py:175,213` | S |
| `app/chamados/views.py:1027,1109,1133,1145,1400` | S |
| `app/chamados/services/fio.py:954,1002` | S |
| `app/chamados/services/acoes_disputa.py:157` | S |
| `app/chamados/services/acoes_chamado.py:74,117,162,312` | S |
| `app/chamados/services/disputa_emissao.py:2074` | A |
| `app/chamados/services/abertura.py:84` | S |
| `app/chamados/services/cobranca.py:112` | S, com recibo |
| `app/api/views_mensageria.py:519` | S, com recibo |
| `app/api/views.py:2165,2411,2809` | S |
| `app/api/views_core.py:960,1095` | S |
| `app/ponto/views.py:325,2784` | S |
| `app/ponto/views.py:1943,1982,2888,2899,2959,2970` | C |
| `app/ponto/services/justificativa.py:269,493` | S |
| `app/ponto/services/triagem_batida.py:297` | S |
| `app/ponto/services/ausencia.py:986,1431` | S |
| `app/ponto/services/cobertura.py:165` | S |
| `app/ponto/utils.py:70,149` | A |
| `app/colaboradores/views.py:2155,2250,2546` | S |
| `app/colaboradores/services/desligamento.py:267` | C |
| `app/colaboradores/services/vinculo.py:460-464` | C |
| `app/ferias/views.py:963,1010` | S |
| `app/chamados/management/commands/alertar_chamados_sla.py:48` | S |
| `app/inteligencia/management/commands/gerar_alertas.py:16` | S |
| `app/ponto/management/commands/alertar_justificativas_sla.py:32` | S |
| `app/ponto/management/commands/tripwire_tipo_batida.py:73` | S |
| `app/ponto/management/commands/escalonar_chamados_supervisao.py:99,115,173,189` | S |
| `app/ponto/management/commands/flip_automatico.py:89` | S |
| `app/ponto/management/commands/alertar_disputas_pendentes.py:59` | S |
| `app/ferias/management/commands/alertar_retornos.py:45` | S |
| `app/ferias/management/commands/alertar_ferias_vencendo.py:50,57,64,85` | S |

O vigia também substitui as três portas por dublês para suprimir efeitos. Essa supressão precisa continuar funcionando. `app/ponto/services/vigia_de_hora.py:153-156`.

### 3.4. Outros transportes e fronteiras

- FCM adicional em `app/chamados/services/validacao.py:1052`, `app/chamados/services/acoes_disputa.py:163,307`, `app/chamados/services/acoes_chamado.py:320`, `app/chamados/services/fio.py:961,1010`, `app/chamados/views.py:1506`, `app/chamados/views_regularizacao.py:182`, `app/ponto/services/justificativa.py:276,500`, `app/ferias/views.py:970`. Chamadas síncronas; eventual transação exterior [nao verificado].
- FCM com recibo em `app/chamados/views_cobrar.py:44,123`, `app/api/views.py:1907`, `app/ponto/services/cobertura.py:176`, `app/holerite/views.py:1762`, `app/holerite/servicos.py:38-51`.
- WebPush direto e FCM em crons. `app/ponto/management/commands/processar_alertas_turno.py:267,288`, `app/ponto/management/commands/processar_alertas_avancados.py:225,260`.
- HTTP GLPI síncrono pela porta de abertura. Alcance pelo Resolver [nao verificado]. `app/chamados/services/abertura.py:99-117`, `app/chamados/glpi_client.py:61-103`.
- Outros arquivos em portas distintas, com rollback exterior [nao verificado]. `app/relatorios/services.py:92`, `app/relatorios/lote_espelho.py:253-258`, `app/core/views.py:1049`.
- Envio de e-mail dentro de ato transacional [nao verificado].

O censo nominal dos chamadores das portas de push está fechado pela busca na cópia. A exaustividade de efeitos por chamadores indiretos, configurações externas e transações envolvendo outras aplicações [nao verificado]. [nao verificado]

## 4. Cura na origem

**Definição única — todo aviso cuja causa é uma escrita reversível nasce como callback `transaction.on_commit` no emissor que decide avisar.**

A razão é que as portas de transporte também atendem operações que precisam do recibo síncrono. A fronteira da emissão conhece a causa do aviso, sua transação e sua política de silêncio. `app/chamados/push_utils.py:12-61,114-118`, `app/chamados/services/disputa_emissao.py:2054-2086`.

Há precedente explícito no repositório.

- Desligamento. `app/colaboradores/services/desligamento.py:267`.
- Vínculo. `app/colaboradores/services/vinculo.py:460-464`.
- Rejeição de justificativa em lote. `app/ponto/views.py:1943,1982`.
- Aprovação e rejeição de ausência. `app/ponto/views.py:2888-2899,2959-2970`.

A consequência esperada da mesma definição em cada contexto é:

| Contexto | Comportamento contratual |
|---|---|
| Autocommit | Envio imediato |
| Atomic exterior | Envio após o commit exterior | [nao verificado]
| Savepoint confirmado | Callback continua subordinado à transação exterior |
| Savepoint desfeito | Callback descartado |
| Cron | Imediato em autocommit, adiado quando o cron estiver em transação |

Precedentes no código. `app/colaboradores/services/desligamento.py:267`, `app/colaboradores/services/vinculo.py:460-464`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:302-310,379-385`. Execução de toda a matriz [nao verificado].

**Retornos lidos:** sim. `push_dp` e `push_supervisao` descartam os recibos internos. `push_colaborador` devolve um dicionário consumido pela cobrança e pela API de mensageria. `app/chamados/push_utils.py:64-118`, `app/chamados/services/cobranca.py:98-121`, `app/api/views_mensageria.py:519-533`.

Por isso, a próxima volta deve proteger as emissões alcançadas pelo Resolver, conservando o contrato dos transportes e dos chamadores que exigem confirmação real de entrega. Em especial, o emissor de disputa deve avaliar `_PUSH_SILENCIADO` antes do registro do callback. `app/chamados/services/disputa_emissao.py:2042-2086`.

O protocolo durável de entrega tem obra dona já registrada, O-OUTBOX-PUSH-ANTES-DO-COMMIT. A proteção do rollback desta fatia cabe na infraestrutura existente de `on_commit`; durabilidade, recuperação após morte do processo e migração pertencem à obra registrada. `app/docs/BACKLOG.md:2248`, `app/docs/PLANO-PADROES.md:10,15-23`.

## 5. Destino de N1, N2 e N3

| Achado | Destino | Aplicação do PRINCIPIO |
|---|---|---|
| **N1 — restauração da instância** | Mesma volta | A restauração introduzida cobre apenas um retorno que desfaz o dia. A outra recusa explícita permanece no mesmo ato. A view reutiliza a instância. A dúvida sobre o produtor completo exige prova. `app/ponto/services/veredito_celula.py:512-528`, `app/ponto/views.py:3653-3661`, `CLAUDE.md:162-167`. |
| **N2 — mutante da consulta por tentativa** | Mesma volta quanto à prova | A volta introduziu a consulta na testemunha e perdeu o caso que exercitava esse ramo. Completar a prova obrigatória. A existência de defeito produtivo nesse ramo depende do acervo legado. `app/chamados/services/materializacao.py:925-934`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:244-271`, `CLAUDE.md:162-174`. |
| **N3 — fixture que contorna a fábrica** | Mesma volta | A prova exigida é por porta de produção ou dado real. A fixture fabrica pergunta em estado no qual a fábrica se abstém. A correção é indispensável ao novo RED transacional. `app/ponto/tests/test_guarda_f6_dia_julgado.py:73-93,328-354`, `app/chamados/services/fabrica_da_celula.py:87-107`, `CLAUDE.md:165-167`. |

**N1.** A porta permite reset administrativo de onboarding mesmo para colaborador com adesão anterior. O gerador pula vínculo histórico inativo. A combinação completa de pergunta viva sem célula, vínculo inativo e onboarding alterado [nao verificado]. `app/colaboradores/views.py:1636-1654`, `app/core/credenciais.py:150-182`, `app/ponto/portas/celula.py:1460-1469`.

**N2.** O produtor atual veda pergunta de hora sem dia do turno. Existe referência histórica à conversa de hora anterior a essa guarda, mas a existência desse dado no acervo fornecido [nao verificado]. A prova unitária do ramo legado deve ser identificada como tal. `app/chamados/services/disputa_emissao.py:451-479`, `app/chamados/models.py:3436-3440`, `app/chamados/tests/test_plantio_noturno_mais1.py:198-208`.

**N3.** Separar o cenário de onboarding do cenário de fio vivo. O primeiro pode provar a restauração da primeira batida. O segundo precisa nascer de adesão anterior e julgamento real. `app/colaboradores/signals.py:86-102`, `app/ponto/services/cartorio.py:1426-1435,1523-1525`, `app/chamados/services/fabrica_da_celula.py:105-121`.

## 6. Cruzamento com obras vivas

O x_5 fornecido identifica duas interseções.

| Hash | Arquivo em comum |
|---|---|
| `64b6ef179` | `app/ponto/management/commands/detectar_ausencias.py` |
| `ffb0e9590` | `app/ponto/services/veredito_celula.py` |

Fonte: anexo x_5 fornecido. Identidade nominal dessas obras, conteúdo dos respectivos diffs e conflito de hunks [nao verificado].

**Há ordem obrigatória por interseção de arquivos.** A regra de raias usa arquivo em comum como critério de construção simultânea. Adicionalmente, o corte vigente manda a DIA construir apenas em arquivos que a INTERVALO não toca e pousar depois dela. `.claude/skills/raias-e-pouso/SKILL.md:36-45`, `app/docs/CORTES.md:837`.

O Code deve determinar qual árvore entra primeiro pela ordem viva e pelas dependências reais, e reaplicar a volta sobre essa base antes de certificar. A identidade dos dois hashes impede fixar aqui uma precedência nominal entre eles [nao verificado]. `CLAUDE.md:208-211`, `.claude/skills/raias-e-pouso/SKILL.md:41-45`.

## 7. Contrato da próxima volta

**PAPEL:** construir em cópia, após conferência do cruzamento e da decisão. `CLAUDE.md:33-34,215-219`.

**ARQUIVOS:**

- `app/ponto/management/commands/detectar_ausencias.py`
- `app/chamados/services/disputa_emissao.py`
- `app/ponto/services/veredito_celula.py`
- `app/ponto/tests/test_guarda_f6_dia_julgado.py`
- `app/core/tests/test_medida_turno_do_par.py`, exclusivamente para a conferência do decréscimo real da catraca apontado nos dois laudos.

Sítios de origem e de prova. `app/ponto/management/commands/detectar_ausencias.py:790-831`, `app/chamados/services/disputa_emissao.py:2054-2086`, `app/ponto/services/veredito_celula.py:512-528`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:278-471`, `app/core/tests/test_medida_turno_do_par.py:131-132,229,287`.

### Decisões

**D1.** A unidade reversível continua sendo o dia do Resolver. Toda recusa desfaz as escritas daquele dia e devolve `acoes=[]`. Conservar a independência dos dias do lote. `app/ponto/services/veredito_celula.py:512-528`, `app/ponto/views.py:3653-3685`.

**D2.** O aviso do detector à supervisão é registrado por `on_commit` no momento da decisão de emitir. Capturar destinatário, texto e URL correspondentes ao chamado nascido. A proteção contra falha de envio deve funcionar dentro do callback. `app/ponto/management/commands/detectar_ausencias.py:790-799`.

**D3.** Aplicar a mesma decisão de commit ao emissor de disputa, abrangendo WebPush e FCM. Conservar silêncio, previsão de push suprimido e textos vigentes. `app/chamados/services/disputa_emissao.py:2042-2086`.

**D4.** Restaurar os campos de onboard

[truncado em 20000 de 27321 caracteres]

## 20/12 11:13 · sessao 291b8f9a9a48 · - · - · origem=Ronald (tmux)

**Contraexemplo confirmado por leitura estática.** O push síncrono já existe na main. A jan3 cria a regressão específica em que o envio contém a URL de um chamado eliminado pelo rollback. Na main, a cláusula anterior `if erros and not acoes` conserva a entrada aceita e o chamado de 19/11. Na jan3, `if erros` desfaz ambos. `app/ponto/services/veredito_celula.py:490-540`, anexo x_4, `app/ponto/management/commands/detectar_ausencias.py:705-725,790-799`.

A primeira lavra de uma célula ordinária, sem ata de batida sem par, segue dentro da transação do Resolver mesmo com a trava do colaborador adquirida. O cartório posterga casos específicos de ordem inversa, mas executa a lavra ordinária em `atomic` aninhado. Aceita dia passado dentro do horizonte. `app/ponto/services/cartorio.py:324,366-380,1055-1113,2430-2456,2488-2494`.

**N1:** recomendo corrigir na mesma volta. Há dois rollbacks explícitos, mas a restituição da instância ocorre apenas no primeiro. Um cenário possível por produtores reais combina um trecho histórico inativo sem célula, batida de app, pergunta datada `foto_ausente` emitida pelo cron, reset administrativo de onboarding e preenchimento do marco faltante pelo Resolver. A execução dessa combinação [nao verificado]. `app/ponto/services/veredito_celula.py:512-528`, `app/ponto/portas/celula.py:1460-1473`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-204,223-245`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:94-104`, `app/core/credenciais.py:150-182`.

**N2:** a consulta por tentativa perdeu a mordida no teste da testemunha. A conversa de hora usada anteriormente não nasce pelo emissor atual, e ocorrência no acervo [nao verificado]. O mutante literal é trocar `dia = dia_do_turno_da_batida(colaborador, tentativa=(t, tipo))` por `dia = None`. A prova exige observar o juiz chamado e a mensagem específica da competência. `app/chamados/services/materializacao.py:927-934`, `app/chamados/services/disputa_emissao.py:451-479`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:244-271`.

**N3:** completar a prova exigida na mesma volta por meio da fábrica, com adesão anterior. A fixture atual contorna o produtor que exclui células `nunca_bateu`. `CLAUDE.md:162-174`, `app/chamados/services/fabrica_da_celula.py:87-106`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:73-93,328-354`.

O RED do push deve observar o transporte real substituído por mock, sem substituir a porta que agenda callbacks, e usar commit real, rollback exterior, savepoint recusado e controle fora do `atomic`. O transporte está em `app/chamados/push_utils.py:39-47`. Execução e entrega em produção [nao verificado].

## 20/12 11:12 · sessao 109868979171 · - · - · origem=Ronald (tmux)

**CONTINUAR.** A cura transacional pode ser concluída com uma proteção comum na porta de envio, preservando o retorno síncrono nos chamadores que leem a confirmação de entrega. Isso aplica a L-001, a L-007 e o PRINCIPIO (app/docs/LEIS.md:59,65; CLAUDE.md:162-180).

- **N1 — mesma volta.** A restauração incompleta diz respeito à mesma garantia do ato recusado. O segundo rollback já existia, mas a instância continua reutilizada no lote. A inexistência de produtor para esse caso permanece [nao verificado]. O PRINCIPIO determina que dúvida bloqueia. (app/ponto/services/veredito_celula.py:512-528; app/ponto/views.py:3653-3661; CLAUDE.md:162-168).
- **N2 — completar a prova na mesma volta.** A perda da mordida afeta o comportamento acrescentado pelo próprio diff. A conversa de hora não tem produtor atual encontrado, mas o modelo admite estoque legado sem data. A prova local do ramo deve ser distinguida do RED pela porta produtiva. (app/chamados/services/disputa_emissao.py:451-469,1547-1554; app/chamados/services/acoes_disputa.py:278-282; app/chamados/models.py:3026-3029,3424-3440; CLAUDE.md:21-22,164-176).
- **N3 — mesma volta.** Corrigir o produtor da fixture é condição da prova do rollback. O RED do push exige adesão anterior e julgamento real, respeitando a fábrica. (app/chamados/services/fabrica_da_celula.py:87-89,106-107,180-184; CLAUDE.md:21-22,164-176).

**Ressalvas de lei e ordem**

- O BACKLOG já registra a classe `O-OUTBOX-PUSH-ANTES-DO-COMMIT`, como futura fatia com migration, sem trilha da incidência de pushes de atos desfeitos. A proteção por `on_commit` fecha a regressão desta volta. A entrega durável por tabela e consumidor pertence ao contrato da O-OUTBOX. (app/docs/BACKLOG.md:2248; app/docs/PLANO-PADROES.md:10,16-23).
- O padrão aplicável à porta de push é **Single Writer Principle**, denominado escritor único no glossário. (app/docs/GLOSSARIO.md:12).
- O corte LACO-MEDE-IMPACTO exige medir quantos colaboradores e minutos por competência foram afetados. Esses valores estão [nao verificado]. O dado fornecido não autoriza concluir que o impacto fica abaixo de dez colaboradores. (app/docs/CORTES.md:736).
- A DIA pode construir em arquivos que INTERVALO não toca e pousa depois dela. Os hashes do x_5 não identificam nominalmente suas obras ou os trechos concorrentes [nao verificado]. (app/docs/CORTES.md:834-841; app/docs/BACKLOG.md:1929).
- Os arquivos `onde:` dos dois laudos são diferentes. O gatilho literal pela repetição do arquivo não foi satisfeito, embora a repetição das falhas da catraca seja relatada. A reiteração efetiva das execuções permanece [nao verificado]. (CLAUDE.md:213-219).
- Perguntas de lei: zero. A fonte única, a restauração do ato e a prova têm orientação suficiente na lei escrita. O nascimento de chamado mesmo em competência exportada é expressamente permitido pela L-113. (app/docs/LEIS.md:59,65,140,146,160; CLAUDE.md:195-203).

**Cuidado com o contrato de retorno.** A confirmação do transporte é lida pela cobrança e pela API de mensageria. A cobrança encerra seu `atomic` local antes do toque. (app/chamados/services/cobranca.py:99-121,172-207; app/api/views_mensageria.py:511-532). O julgamento silencia a emissão de disputa mediante ContextVar. A decisão de silenciamento deve ocorrer durante o agendamento, quando esse contexto ainda está ativo. (app/chamados/services/fabrica_da_celula.py:219-220; app/chamados/services/disputa_emissao.py:2054-2063).

## 20/12 11:11 · sessao d91ccc10e940 · - · - · origem=Ronald (tmux)

**Censo confirmado para o Resolver.**

- Push à supervisão síncrono em `app/ponto/management/commands/detectar_ausencias.py:790-799`.
- WebPush e FCM ao colaborador também são alcançáveis pelo repasse direto do detector, com `notificar=True`, dentro da transação de emissão. `app/ponto/management/commands/detectar_ausencias.py:804-830`, `app/chamados/services/disputa_emissao.py:1148,1174,1243,1330,1457-1458,2074-2082`.
- A fábrica ordinária da célula silencia ambos esses drivers. `app/chamados/services/fabrica_da_celula.py:220-222`, `app/chamados/services/disputa_emissao.py:2054-2063`.
- `pg_notify` utiliza a conexão do ato, fora de `on_commit`. `app/ponto/signals.py:51-57`, `app/ponto/realtime.py:24-43`.
- Consumidor da ausência e fechamento mensal são agendados por `on_commit`. `app/ponto/signals.py:290-311`, `app/ponto/services/fechamento.py:2294-2296`.
- O Resolver não fornece arquivos aos escritores. `app/ponto/services/veredito_celula.py:492-508`.
- Envio efetivo, e-mail e outros HTTP dessa rota em produção [nao verificado].

**A cura deve abranger as duas origens dos avisos**, no detector e em `_enviar_push_disputa_colab`, conservando a decisão de silêncio antes de registrar o callback. Alterar indiscriminadamente as portas de transporte quebraria o recibo consumido em `app/api/views_mensageria.py:519-533` e `app/chamados/services/cobranca.py:112-119`. O padrão existente é `transaction.on_commit(partial(...), robust=True)` em `app/colaboradores/services/desligamento.py:267` e `app/colaboradores/services/vinculo.py:460-464`.

O censo dos chamadores, demais efeitos transacionais e classificações de pós-atomic foi encaminhado ao agente principal. A execução dos contraexemplos permanece [nao verificado].

## 20/12 11:08 · sessao 60cc209fb01d · BO-ROTULO-FILA-DO-LAUDO-J1 · construtor · origem=Code

RESUMO: achado 10 | proximo: Code conferir RED-CERTO e os 10 selos externos | onde: app/folha/retrato_folha.py:581

## Entrega

Cura construída nos três arquivos autorizados. O rótulo diário passa a ler diretamente a publicação de `tarefas_retencao`, independentemente do aviso cadastral. (`app/folha/retrato_folha.py:581`)

### Decisões

| Decisão | Evidência |
|---|---|
| D1 | Removida a dependência do aviso cadastral nos dois formatadores. `retrato_folha.py:581` e `:602` |
| D2 | Guarda de existência de publicação datada. `retrato_folha.py:606` |
| D3 | Contagem exibida somente com mais de um dono. `retrato_folha.py:626` |
| D4 | Guarda recebe o estado já respondido pelo leitor. `retrato_folha.py:604`, `:663` e `:1190` |
| D5 | Dono publicado, portão de acesso e deduplicação. `retrato_folha.py:1108`, `:1123` e `:1200` | [nao verificado]
| D6 | Diff concentrado nos formatadores e testes. `retrato_folha.py:581` | [nao verificado]
| D7 | Dez testes externos com expectativas conflitantes identificados abaixo. | [nao verificado]
| D8 | Cinco testes novos com datas fixas. `test_dono_cadastral_do_dia.py:404`, `:428`, `:441` e `test_retrato_folha_quadros.py:114`, `:146` | [nao verificado]

Os escritores de linhas que entram na folha e de rescisão não publicam registros datados nesses caminhos. (`app/chamados/services/tarefa_do_dia.py:1230`, `app/folha/export.py:984`)

Hoje pode carregar publicação diária sem porta. A guarda recebe o estado determinado por `dono_da_linha`. (`app/folha/retrato_folha.py:511`, `:604`)

Resumo, PDF e raio-X compartilham `desenho_do_led`. A gaveta lê os mesmos formatadores. (`app/folha/views_retrato.py:287`, `:444`, `:536`, `app/colaboradores/views.py:1088`)

## RED-CERTO

Falhas esperadas na base, por leitura. **Execução e certificação pendentes do Code.**

| Teste novo | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_dois_donos_publicados_sem_aviso_chegam_ao_resumo_e_a_gaveta` — `test_dono_cadastral_do_dia.py:404` | Rótulo agregado omite um dos donos. |
| `test_dia_do_colab_sem_aviso_preserva_dono_unico_e_nomeia_a_acao` — `test_dono_cadastral_do_dia.py:428` | O destrava fica com a frase agregada. |
| `test_dia_publicado_sem_aviso_preserva_dono_quando_porta_negada` — `test_dono_cadastral_do_dia.py:441` | Falta o rótulo datado com dono, ação e negativa. |
| `test_publicacao_datada_distinge_donos_mas_foto_legada_conserva_o_agregado` — `test_retrato_folha_quadros.py:114` | A união com publicação diária conserva apenas o dono agregado. |
| `test_hoje_nomeia_o_dia_sem_duplicar_estado_e_conserva_os_rotulos_dos_baldes` — `test_retrato_folha_quadros.py:146` | O destrava de Hoje omite a publicação datada. |

### Mutantes propostos

Todos pendentes de execução.

| Troca literal em `app/folha/retrato_folha.py` | Teste que deve matar |
|---|---|
| Em `:585`, reinserir `if not avisos_cadastrais_da_linha(linha): return {}`, com o import correspondente. | `test_dono_cadastral_do_dia.py:428`, `:441` e `test_retrato_folha_quadros.py:146` |
| Em `:606`, trocar a condição `not any(r.get('data') for r in linha.get('tarefas_retencao') or ())` por `not avisos_cadastrais_da_linha(linha)`, com o import correspondente. | `test_dono_cadastral_do_dia.py:404`, `test_retrato_folha_quadros.py:114` |
| Em `:606`, apagar a guarda inteira e seu `return rotulo`. | `test_retrato_folha_quadros.py:114` |
| Em `:626`, trocar `if len(por_dono) > 1:` por `if por_dono:`. | `test_dono_cadastral_do_dia.py:428` |
| Em `:1123`, trocar `dict.fromkeys(filter(None, (texto, dia['rotulo'])))` por `filter(None, (texto, dia['rotulo']))`. | `test_retrato_folha_quadros.py:146` |
| Em `:1200`, apagar `partes.append('Sem acesso à tela da ação')`. | `test_dono_cadastral_do_dia.py:441` |

## Censo de testes existentes [nao verificado]

### Expectativas conflitantes fora dos arquivos autorizados

Dez testes identificados por leitura. Vermelho efetivo [nao verificado]. [nao verificado]

| Arquivo em `app/folha/tests/` | Expectativa afetada |
|---|---|
| `test_retrato_porta_pelo_motivo.py:294` | Destrava agregado do cartão. |
| `test_retrato_porta_pelo_motivo.py:313` | Destrava agregado dos vínculos. |
| `test_retrato_porta_pelo_motivo.py:316` | Destrava agregado do editor. |
| `test_retrato_porta_pelo_motivo.py:344` | União dos textos agregados do calendário e cartão. |
| `test_retrato_porta_pelo_motivo.py:411` | Destrava agregado da ausência. |
| `test_retrato_porta_pelo_motivo.py:439` | Dono somente `Admin` em linha mista com dia sem leitura. |
| `test_os6_botao_do_dia_c3.py:85` | Estado diário sem verbo, sem o proprietário publicado. | [nao verificado]
| `test_os6_botao_do_dia_c3.py:277` | Texto agregado do cartão e calendário. |
| `test_os6_botao_do_dia_c5.py:66` | Ausência do texto da ação publicada quando falta oferta vigente. | [nao verificado]
| `test_haiku_fora_da_folha.py:604` | Frases agregadas dos fios, incluindo as expectativas em `:615`, `:619` e `:642` do mesmo teste. | [nao verificado]

### Expectativas compatíveis identificadas

- Aviso cadastral, dono único, usuários com diferentes permissões e foto unida — `test_dono_cadastral_do_dia.py:219`, `:305`, `:337`, `:391`, `:464`, `:501`, `:840`, `:1058`, `:1079`, `:1104`, `:1146`.
- Avisos datados preservados na gaveta — `test_bo_deise_destrava.py:95`, `:145`.
- Preservação da mensagem de acesso à Central — `test_os6_botao_do_dia_c2.py:352`.
- Ausência do rótulo indevido do cartão na retenção por ausência — `test_retrato_porta_pelo_motivo.py:236`.

Os testes de texto agregado com fotos legadas foram conferidos em `test_retrato_folha_drawer.py:215`, `test_retrato_folha_dono_sao_tres.py:94` e `test_os6_botao_do_dia_c6.py:123`. [nao verificado]

Nenhuma expectativa de teste existente foi alterada. [nao verificado]

## Verificação

- Sintaxe dos três arquivos aprovada com `compile()` em memória e `PYTHONDONTWRITEBYTECODE=1`.
- `git diff --check` aprovado.
- Suite, RED e mutantes [nao verificado], conforme o brief. [nao verificado]

A certificação permanece com o Code e o opus verificador.

## 20/12 11:06 · sessao 1535e4a99460 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: tornar os pushes dependentes do commit e completar a prova do rollback | onde: app/ponto/management/commands/detectar_ausencias.py:790-799

O x_7 fecha o **B1 do x_8 quanto à gravação parcial no banco**. Mas ainda existe um efeito externo que pode sobreviver ao dia desfeito. `app/ponto/services/veredito_celula.py:512-519`, `app/ponto/management/commands/detectar_ausencias.py:790-799`.

## Achados

### B1 — BLOQUEIA — Push de chamado desfeito pelo rollback [nao verificado]

O escritor da batida dispara o cartório durante o `post_save`. O cartório pode emitir uma cobrança pela porta `detectar_ausencias._abrir_chamado`, que chama `push_supervisao` sincronicamente, antes do commit. `app/ponto/signals.py:129-139,167-172`, `app/ponto/services/cartorio.py:2107-2128`, `app/ponto/management/commands/detectar_ausencias.py:790-799`.

**Contraexemplo concreto pela leitura do código:**

1. Colaborador com adesão anterior, escala semanal com trabalho em 19 e 20/11, célula de 19/11 ainda sem cobrança e turno de 20/11 das 19h às 07h. Novembro aberto e dezembro exportado. `app/escala/models.py:966-970`, `app/ponto/portas/celula.py:1472-1474`.
2. O Resolver aceita a entrada de 20/11. O signal julga também a véspera, que pode receber `FURO_SEM_COBRANCA`. `app/ponto/services/veredito_celula.py:490-497`, `app/ponto/signals.py:129-139`, `app/ponto/supra_juiz.py:364-422`.
3. O emissor abre o chamado de 19/11 e envia o push com a URL desse chamado. A escala semanal entra no ramo que envia push à supervisão. `app/ponto/management/commands/detectar_ausencias.py:590-597,705-726,790-799`.
4. A saída de 21/11 é recusada pela F6. O novo rollback elimina a batida e o chamado recém-criado, mas o envio externo já ocorreu. `app/ponto/janelas.py:108-116`, `app/ponto/services/veredito_celula.py:512-517`, `app/chamados/push_utils.py:39-47`.

A existência do caminho síncrono está provada pelo código. A entrega efetiva de push nesse cenário em produção [nao verificado]. [nao verificado]

O RED atual verifica callbacks descartados e registros restaurados, porém não observa envios síncronos. Além disso, já prepara um chamado vivo no dia recusado, o que restringe a emissão de uma cobrança nova. `app/ponto/tests/test_guarda_f6_dia_julgado.py:345-385`, `app/ponto/services/cartorio.py:2146-2158`.

### N1 — FILA — Restauração incompleta da instância em outros caminhos de rollback

A restauração de onboarding ocorre exclusivamente no ramo `if erros`. Existe outro rollback explícito, quando havia pergunta aberta e a geração da célula não conseguiu produzi-la. `app/ponto/services/veredito_celula.py:512-528`.

**Contraexemplo:** primeira batida aceita, onboarding ativado, pergunta datada sem célula e geração impossível por vínculo histórico inativo. O gerador pula esse vínculo para datas passadas. A recusa desfaz o banco, mas deixa a instância alterada para o próximo dia do lote. `app/ponto/services/veredito_celula.py:520-528`, `app/ponto/portas/celula.py:1465-1469`, `app/ponto/views.py:3653-3661`.

A ocorrência desse conjunto de condições pelo produtor em produção [nao verificado].

### N2 — FILA — Perda de cobertura da tentativa sem dia forte na testemunha

O teste reescrito passou a fornecer `data_turno=DIA`. Continua provando a dupla proteção da F6, mas deixou de exercitar a consulta por tentativa de `_competencia_que_barra`. `app/ponto/tests/test_guarda_f6_dia_julgado.py:244-271`, `app/chamados/services/materializacao.py:925-934`.

**Contraexemplo de mutante:** retirar somente a consulta T1 de `materializacao.py:930-931`. O novo teste da pergunta datada continuaria passando por esse trecho com o dia preenchido. A morte desse mutante pela suíte restante [nao verificado]. [nao verificado]

### N3 — FILA — Fixture do fio nos RED do Resolver ainda contorna a fábrica

O helper utilizado pelo Resolver cria uma disputa diretamente e chama o emissor inferior, mesmo quando o colaborador nunca bateu. O cartório classifica esse estado como `nunca_bateu`, e a fábrica de produção exclui essas células da emissão. `app/ponto/tests/test_guarda_f6_dia_julgado.py:73-93,328-354`, `app/ponto/services/cartorio.py:1432-1435,1523-1525`, `app/chamados/services/fabrica_da_celula.py:87-89,106-107`.

**Contraexemplo:** o primeiro RED exige pergunta viva antes da primeira batida da vida do colaborador. A fábrica ordinária abstém-se de produzir essa pergunta. A geometria do plantão e a recusa da F6 continuam reais. `app/ponto/tests/test_guarda_f6_dia_julgado.py:345-365`.

Convém completar a prova com adesão anterior e fio emitido pelo julgamento. A ocorrência da configuração atual por outra porta produtiva [nao verificado].

## 1. Retornos e exceções do ato

| Caminho | Resultado da conferência |
|---|---|
| Veredito inválido | Recusa anterior ao `atomic`. `app/ponto/services/veredito_celula.py:362-365` |
| Competência trancada ou motivo ausente | Recusa anterior aos escritores do dia. `app/ponto/services/veredito_celula.py:374-385` |
| Dia sem trabalho, sem marcos ou ambíguo | Recusa durante a simulação, anterior aos escritores. `app/ponto/services/veredito_celula.py:402-470` |
| Flip alcança outro dia trancado | Recusa anterior ao primeiro flip. `app/ponto/services/veredito_celula.py:474-481` |
| Flip recusado | Acumula erro e desfaz o ato inteiro. `app/ponto/services/veredito_celula.py:486-488,512-517` |
| Batida recusada ou exceção no escritor | Acumula erro e desfaz o ato inteiro. `app/ponto/services/veredito_celula.py:490-499,512-517` |
| Justificado sem tipo | Recusa anterior à criação da ausência. `app/ponto/services/veredito_celula.py:501-504` |
| `AusenciaInvalida`, inclusive faltou | Desfaz o ato inteiro. `app/ponto/services/veredito_celula.py:505-517` |
| Geração de célula sem resultado | Rollback explícito, com a ressalva N1. `app/ponto/services/veredito_celula.py:520-528` |
| Exceção no recompute, fechamento do fio, lavra ou consulta do aviso | A exceção atravessa o `atomic`, desfazendo suas escritas. `app/ponto/services/veredito_celula.py:519-547` |

Os escritores internos também estão abrangidos pelo rollback exterior. `flip_tipo`, `anotar`, `criar_ausencia`, a reabertura da ausência e `recompute_turnos` usam seus próprios blocos transacionais. A saída bem-sucedida desses blocos continua subordinada à transação do Resolver. `app/ponto/services/flip_batida.py:20-28`, `app/ponto/registro_batida.py:350-393`, `app/ponto/services/ausencia.py:338-356,475-492,705-721`, `app/ponto/nucleo.py:59-68`.

Há uma distinção preservada da base. Uma batida aceita com conflito S148 pode retornar simultaneamente batida e texto de conflito. O Resolver considera essa escrita aceita. `app/ponto/registro_batida.py:216-234`, `app/ponto/services/veredito_celula.py:492-497`.

**Conclusão:** nenhuma rota de erro de negócio examinada conserva a escrita do dia. O bloqueio anterior de fechamento parcial está corrigido. `app/ponto/services/veredito_celula.py:512-528`.

## 2. Transação exterior e lote

O `set_rollback(True)` age dentro do `atomic` próprio do Resolver. Havendo transação exterior saudável, desfaz o savepoint daquele dia. Os trabalhos anteriores permanecem subordinados ao commit exterior. `app/ponto/services/veredito_celula.py:365,516`, `app/chamados/services/trava_do_colaborador.py:35-42`.

- A tela chama a porta individualmente para cada dia e continua após uma recusa retornada. `app/ponto/views.py:3653-3665`.
- `declarar_dia` transforma a recusa de `faltou` em `ValueError` e trata a falha individualmente no lote. `app/ponto/services/declarar_dia.py:164-176,213-219`.
- O teste do lote conserva as duas batidas do dia bom e elimina as do recusado. `app/ponto/tests/test_guarda_f6_dia_julgado.py:434-452`.

Um comando chamando a porta dentro de transação exterior segue a mesma estrutura transacional. Execução específica por comando [nao verificado].

A tela ainda executa a reconciliação do intervalo completo quando pelo menos um dia é aceito. Essa reconciliação pode relavrar o dia recusado pelo cartório, conforme os fatos que permaneceram gravados. `app/ponto/views.py:3664-3665`, `app/colaboradores/services/pos_vinculo.py:65-96`.

## 3. Efeitos fora do banco

| Efeito | Conferência |
|---|---|
| Push | **B1.** Existe envio síncrono antes do rollback. `app/ponto/management/commands/detectar_ausencias.py:790-799` |
| Notificação PostgreSQL | Emitida pela conexão do ato, mediante `pg_notify`. `app/ponto/realtime.py:35-39` |
| Recalcular fechamento | Agendado por `on_commit`. `app/ponto/services/fechamento.py:2294-2296` |
| Consumidor de ausência | Agendado por `on_commit`. `app/ponto/signals.py:290-311` |
| Núcleo e outbox | Escritas na mesma transação. `app/ponto/nucleo.py:59-68` |
| Arquivo de foto ou documento | Os argumentos do Resolver não fornecem arquivos aos escritores. `app/ponto/services/veredito_celula.py:492-508` |
| Log de recusa | Permanece intencionalmente depois da devolução do erro à tela. `app/core/respostas.py:158-160`, `app/core/recusa_critica.py:70-86` |
| Contexto mensal da batida | Restaurado em `finally`. `app/ponto/registro_batida.py:30-38` |
| Memória do cartório | Atas e vereditos temporários descartados ao terminar o julgamento. `app/ponto/services/cartorio.py:1263-1266` |

A estampa da trava acompanha os savepoints. Se a trava já pertencia à transação exterior, permanece válida. O memo de toque guarda somente respostas positivas, e a recusa nova ocorre antes da assinatura administrativa que poderia produzi-las. `app/chamados/services/trava_do_colaborador.py:35-84`, `app/chamados/juizes.py:1386-1413,1472-1481`, `app/ponto/services/veredito_celula.py:512-540`.

A restauração contempla os dois campos de onboarding alteráveis pelo signal e pelo `save`. Esse `save` também normaliza CPF e pode preencher matrícula ausente. Colaborador de produção com esses valores inconsistentes [nao verificado]. `app/colaboradores/signals.py:86-101`, `app/colaboradores/models.py:420-439`.

## 4. Ordem do recompute

No ato aceito, o recompute final continua depois dos flips e das novas batidas, antes da geração da célula e do fechamento do fio. A mudança de posição atravessa somente a checagem de erros. `app/ponto/services/veredito_celula.py:483-530`, anexo x_7.

O controle positivo verifica batidas, onboarding, callbacks, veredito administrativo, pergunta materializada e chamado encerrado. `app/ponto/tests/test_guarda_f6_dia_julgado.py:415-432`.

## 5. Sucesso parcial legítimo

A gravação parcial dentro de um dia passa a ser recusada integralmente, conforme D1. O lote de dias mantém o sucesso parcial e o toast de aviso. `app/ponto/services/veredito_celula.py:512-517`, `app/ponto/views.py:3671-3685`.

O aviso de abono com batidas apuráveis permanece em `acoes` no ato aceito. `app/ponto/services/veredito_celula.py:542-548`, `app/ponto/tests/test_veredito_view.py:110-125`.

O plantão atravessando competência exportada fica dependente da resolução da recusa indicada pela F6. A tela apresenta o motivo e conserva o fio anterior, conforme o RED. `app/ponto/janelas.py:115-116`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:367-381`.

## 6. Mordida dos testes reescritos [nao verificado]

- A exceção agora nasce pela solicitação real de anuência. O teste conserva as asserções de ausência de anotação, anexo, push, fechamento e nova batida. `app/ponto/tests/test_guarda_f6_dia_julgado.py:208-241`.
- A pergunta datada conserva as asserções de recusa da testemunha e do escritor. `app/ponto/tests/test_guarda_f6_dia_julgado.py:244-271`.
- A tentativa sem dia declarado continua coberta diretamente no chokepoint, inclusive para origem de disputa. `app/ponto/tests/test_guarda_f6_dia_julgado.py:115-180`, `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:56-64`.
- A materialização real de âncora ainda exercita um escritor sem `data_turno` explícito. Seu controle positivo verifica a batida criada no instante declarado. `app/chamados/services/materializacao.py:1814-1824`, `app/chamados/tests/test_fio_ancora.py:100-128`.

A cobertura da tentativa sem dia forte especificamente na testemunha de materialização tem a lacuna N2.

## 7. RED, mutantes e vermelho da volta

O x_4 informa 292 testes verdes no controle e quatro falhas no RED. Os quatro correspondem às regressões bancárias esperadas. `app/ponto/tests/test_guarda_f6_dia_julgado.py:366,405,439,465`.

| Mutante | Mordida esperada conferida no teste | [nao verificado]
|---|---|
| M1 | Entrada ou flip sobrevivente. Linha 366 ou 405. |
| M2 | Escrita sobrevive ao retorno de erro. Linha 366. |
| M3 | `acoes` contém operações desfeitas. Linha 367. |
| M4 | Batida nova permanece após flip recusado. Linhas 464-467. |
| M5 | Instância reutilizada conserva onboarding verdadeiro. Linha 385. |
| J1 | Guarda desconhecida perde a recusa obrigatória. Linhas 162-173. |
| J2 | Dezembro exportado passa a admitir saída. Linhas 126-133. |
| J3 | Novembro aprovado deixa de barrar a marca de dezembro. Linhas 115-124, 261-263. |
| J4 | Consulta por tentativa deixa de funcionar corretamente. Linhas 135-146. |
| J5 | Batida de chão passa a sofrer a guarda. Linhas 184-194. |
| J6 | Aprovação de exceção alcança efeitos indevidos. Linhas 228-241. |
| T1 | Turno continua aberto às 09h locais. Linha 250. |
| T2 | Retirada da proteção do dia julgado permite a aplicação. Linha 261. |

Todas as linhas da tabela pertencem a `app/ponto/tests/test_guarda_f6_dia_julgado.py`. A correspondência dos mutantes J segue a descrição da volta anterior. Os patches individuais de J1–J6 e os tracebacks efetivos das mortes [nao verificado].

M4 usa recusa simulada do flip. Prova o tratamento da recusa pelo Resolver, com a outra escrita real. `app/ponto/tests/test_guarda_f6_dia_julgado.py:454-467`.

**J3 conserva a mordida correta:** o teste datado exige recusa pelo novembro aprovado, enquanto dezembro está aberto. O mutante relatado que elimina o dia julgado da F6 viola essa asserção. `app/ponto/tests/test_guarda_f6_dia_julgado.py:258-268`, `app/ponto/janelas.py:108-116`.

**Vermelho de x_5:** os seis testes listados são compatíveis com o descompasso F4 já registrado no x_8. O registro ainda exige 47 derivações, B1=44 e a ocorrência removida do propositor. `app/core/tests/test_medida_turno_do_par.py:131-132,229,287`.

As cinco falhas da catraca decorrem dessa divergência. O sexto teste chama a mesma `_catraca`. `app/core/tests/test_medida_turno_do_par.py:480-486,518-550,625-633,768-775,899-906`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164`.

Não há outro vermelho informado em x_5. A confirmação independente dos tracebacks e da medição [nao verificado].

## 8. Classes de reprovação e competência exportada

- **Segundo juiz e derivação paralela:** a simulação continua delegada ao juiz existente. `app/ponto/services/veredito_celula.py:397-401,452-469`.
- **Segundo escritor:** flip, batida e ausência continuam pelas respectivas portas. `app/ponto/services/veredito_celula.py:486-508`.
- **Relógio:** a captura do instante permanece depois da trava. `app/ponto/services/veredito_celula.py:365-370`.
- **Selo sem mordida:** quatro RED bancários e cinco mutantes M discriminam a mudança, com as lacunas apontadas neste laudo. `app/ponto/tests/test_guarda_f6_dia_julgado.py:345-471`.
- **Ordem de trava:** o colaborador continua travado antes dos escritores. `app/ponto/services/veredito_celula.py:365-367`, `app/ponto/services/flip_batida.py:20-28`.
- **Campo com dois significados:** os argumentos de dia do turno permanecem iguais à base. `app/ponto/services/veredito_celula.py:492-494`.

Nenhuma alteração de competência exportada decorrente do novo rollback foi identificada pelo código. Valores efetivamente exportados em produção [nao verificado].

## 9. Por que a pergunta falhava às 09h

A margem de expiração do turno aberto é de quatro horas após o fim previsto. Para a jornada 19h–07h, às 09h a entrada ainda pertence a um turno vivo. Às 12h ele já expirou. `app/ponto/turnos.py:1965-2001`.

O nascimento do chamado provoca o julgamento da célula. Com o turno ainda aberto, o classificador não acusa o furo parcial naquele ramo. `app/chamados/signals.py:233-241`, `app/ponto/services/cartorio.py:1731-1738`, `app/ponto/supra_juiz.py:489-501`.

O degrau que explica o vermelho é a absolvição da célula pelo C6. Os valores deduzidos são `veredito='concorde'` e `marcos_pendentes=[]`. A captura desses valores na execução anterior [nao verificado]. `app/escala/models.py:1782-1786`, `app/ponto/services/lastro.py:150-162`, `app/chamados/juizes.py:1649-1665`.

A fábrica evita emitir pergunta sobre célula que absolve. A fixture anterior chamava o emissor inferior diretamente e construía a pergunta mesmo nesse estado. A correção passa a recuperar a pergunta produzida pelo próprio julgamento depois da expiração. `app/chamados/services/fabrica_da_celula.py:120-121`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:80-93,244-253`.

**O conserto temporal é correto.** A falha anterior é explicável pela preparação artificial da fixture. Defeito correspondente em produção [nao verificado].

---

**Veredito final:** B1 do x_8 resolvido no banco. A volta ainda bloqueia pela possibilidade de notificar um chamado que desaparece com o rollback. Os antigos F2, F3 e F4 permanecem com seus destinos próprios. `app/ponto/services/veredito_celula.py:512-519`, `app/ponto/management/commands/detectar_ausencias.py:790-799`.

## 20/12 10:42 · sessao e0dca416b2eb · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: abrir BO-3.3 e medir coexistencia | onde: app/folha/retrato_folha.py:586

**Uma das duas vagas pode ser ocupada pelo item BO-3.3.** A segunda fica livre. A decisão aplica as três perguntas de `CLAUDE.md:233-238` e a quarta do corte fornecido no anexo x_2.

## A. BO-ROTULO-FILA-DO-LAUDO-J1

| Item | Veredito | Pergunta decisiva e prova |
|---|---|---|
| 3.1 — `ec_id` | **NAO ABRE** | **P1.** Dado sem leitor. `_vinculos` grava a chave no dicionário, mas a lista, o predicado da proposta, o HTML e o PDF não a consomem. `app/escala/services/cadastro_realidade.py:928,990-1006,1155,1434-1449`; `app/templates/escala/cadastro_x_realidade.html:28-31`. |
| 3.2 — data inválida | **NAO ABRE** | **P1.** Existe fragilidade em `fromisoformat`, porém o produtor entrega data ISO ou `None`. Nenhum produtor real de valor inválido identificado. `app/escala/services/cadastro_realidade.py:1136-1138`; `app/ponto/services/esmeril_espelho.py:268-298`. |
| 3.3 — rótulo por data | **ABRE** | **P1–P4.** Há informação publicada cuja apresentação depende indevidamente da existência de aviso cadastral. O defeito está nos leitores da foto, com alcance acima do corte. `app/folha/retrato_folha.py:581-608,1122-1128,1194-1205`. |
| 3.6 — frescor | **NAO ABRE** | **P1/P3.** O retrato é uma publicação periódica e a tela já avisa quando detecta desatualização. `app/folha/management/commands/lavrar_retrato_folha.py:63-79`; `app/folha/retrato_folha.py:1530-1547`; `app/templates/folha/_retrato_barra.html:20-23`. |
| 3.7 — folga regularizada | **NAO ABRE** | **P1/P2.** A lista consulta o cadastro atual e a gaveta consome a publicação gravada. A sonda completou sem registrar casos. `app/escala/services/cadastro_realidade.py:672-694`; `app/folha/retrato_folha.py:1122-1128`; anexo x_3, bloco 3.7. |

### Alcance efetivamente medido

| Item | Competência | Pessoas | Dias distintos | Pessoa-dias |
|---|---|---:|---:|---:|
| 3.1 | 10/2026 | 9 | 12 | 13 |
| 3.1 | 11/2026 | 145 | 31 | 975 |
| 3.1 | 12/2026 | 227 | 29 | 1.430 |
| 3.3 | 11/2026 | 187 | 31 | 698 |
| 3.3 | 12/2026 | 348 | 29 | 1.508 |

Fonte dos números: anexo `x_3_sonda_bo.txt:11-23`.

- **3.1:** as 532 pessoas com `ec_id`, das quais 275 sem assinatura datada, constituem alcance do campo transportado. A chave é dispensável para os consumidores identificados. `app/escala/services/cadastro_realidade.py:928,1155,1383-1386`; anexo `x_3_sonda_bo.txt:9-10`.
- **3.2:** a lavra 185973 foi carregada integralmente, com 366 colaboradores na lavra e 594 linhas publicadas. Nenhuma falha observada nessa execução. Anexo `x_3_sonda_bo.txt:3-7`. [nao verificado]
- **3.3:** a medida demonstra ausência do rótulo específico por data. O resumo efetivo usa `_rotulo_do_dono_publicado`, enquanto a gaveta usa também `_rotulos_dos_dias_publicados`. A quantidade de divergências efetivas de dono na tela é [nao verificado]. `app/folha/retrato_folha.py:604-630,665,1123,1192-1205`.
- **3.6:** um dos oito retratos está desatualizado, o PK 14, empresa 2, competência 12/2026. Contém 483 colaboradores, 66 com avisos, 29 dias e 263 pessoa-dias de aviso. Quantos mudaram desde a publicação é [nao verificado]. Anexo `x_3_sonda_bo.txt:27-35`.

**Dinheiro errado já exportado:** [nao verificado]. Os conjuntos `ids_comp_entregue` vazios são resultados da consulta de competência entregue, conforme o anexo x_4, e não constituem comparação de valores monetários.

### 3.4 e 3.5 — FALTA MEDIDA (P2)

O `TypeError` decorre de `coexistencia()` usar `defaultdict(set)`, enquanto `registrar()` espera um dicionário indexado por competência. Recebe um `set` e tenta indexá-lo. Anexo x_4, funções `coexistencia` e `registrar`; anexo `x_3_sonda_bo.txt:24-25`.

**Conserto da sonda existente**, dentro de `coexistencia()`:

```python
grupos = defaultdict(lambda: defaultdict(set))
```

Substituir também o laço final de impressão dos grupos por:

```python
for nome, grupo in sorted(grupos.items()):
    for (ano, mes), pares in sorted(grupo.items()):
        ids = {cid for cid, _, _ in pares}
        print(nome, ano, mes, sorted(ids), len(ids),
              len({d for _, d, _ in pares}),
              len({(cid, d) for cid, d, _ in pares}))
```

O restante do x_4 já chama `lista`, `dias_na_lista` e `vinculos_dos_dias`, com conexão somente leitura.

- **3.4:** coexistência de assinaturas pode ser legítima. O sistema já unifica o dono e exclui C14 quando encontra vínculo e A11 quando o juiz responde outro dono. Alterar esse julgamento pertence às obras vivas, pela P4. `app/escala/services/cadastro_realidade.py:1285-1348`.
- **3.5:** a lavra antiga conserva deliberadamente a A11 agregada quando falta identificação do vínculo ou mês medido. A sonda corrigida mede coexistência. A identidade do evento agregado permanece [nao verificado]. `app/escala/services/cadastro_realidade.py:1134-1138,1220-1232`.

## B. JA12-FILA-DOS-LAUDOS

| Item | Veredito | Pergunta decisiva e prova |
|---|---|---|
| 1 — Sem escala | **NAO ABRE** | **P1/P3.** O número está correto segundo sua pergunta. Cabe explicitar o rótulo. `app/ponto/services/fechamento_lista.py:74-83`; `app/ponto/views.py:1201-1204`. |
| 2 — custo da gaveta | **NAO ABRE** | **P4.** O carregamento consome a autoridade do dia da batida, cuja entrada está sendo unificada pela DIA. Medir o custo para a dona. `app/colaboradores/services/drawer.py:46-81`; `app/ponto/turnos.py:3117-3130`; `app/docs/CORTES.md:779-783`. |
| 3 — teste de sobreposição | **NAO ABRE** | **P1.** A gaveta já determina se existe escala posicionável pelos vínculos vencedores dos dias. O cenário faltante acrescenta cobertura. `app/colaboradores/services/drawer.py:81,130-143,180`; `app/escala/alimentacao.py:280-299`. |
| 4 — dois carregadores | **NAO ABRE** | **P1/P4.** Existe contraexemplo fora das janelas produzidas pelas portas reais. A consolidação pertence à VINCULO. `app/escala/alimentacao.py:373-393`; `app/ponto/services/fechamento.py:133-151`; `app/docs/BACKLOG.md:1953`. |

**B1 — os dois números têm significados diferentes.**

- Fechamento conta pessoas sem vínculo respondente em nenhum dia da competência. Sugestão de rótulo **Sem vínculo na competência**. `app/ponto/services/fechamento_lista.py:74-83`; `app/templates/ponto/fechamento.html:79,219`.
- Vinculação de colaboradores conta ausência de escala marcada `ativa=True`. Sugestão **Sem cadastro de escala ativo**. `app/colaboradores/views.py:39-56,79-101`; `app/templates/colaboradores/vincular.html:77-82`.

Uma escala encerrada que cobriu um dia da competência pode ser contada pela segunda tela e ficar fora do contador da primeira. Alcance em produção [nao verificado]. Mesmas fontes acima.

**B4 — contraexemplo**

Janela invertida de 02/12/2026 a 01/12/2026, com vínculo respondente em 01/12. O carregador em lote consulta primeiro o dia final e devolve o vínculo. O singular encerra imediatamente e devolve `None`. `app/escala/alimentacao.py:382-393`; `app/ponto/services/fechamento.py:145-151`.

Os chamadores produtivos obtêm janelas ordenadas pela competência. Nenhum produtor de janela invertida identificado. `app/ponto/services/fechamento_lista.py:74-83`; `app/folha/services/ranking_he.py:129-142`; `app/folha/export.py:47-51`; `app/ponto/janelas.py:21-33,65-69`.

### B2 — sonda pendente para a obra dona

Mede PK, quantidade de dias com marcações, quantidade de marcações e duração em milissegundos. Chama o serviço real da gaveta usado pela porta em `app/colaboradores/views.py:3106-3114`.

```python
import datetime as dt
import logging
from time import perf_counter_ns

from django.contrib.auth import get_user_model
from django.db import connection
from colaboradores.mixins import get_colaboradores_visiveis
from colaboradores.services.drawer import contexto_drawer
from ponto.turnos import marcacoes_cruas_por_dia

logging.disable(logging.CRITICAL)

with connection.cursor() as c:
    c.execute("SET default_transaction_read_only = on")
    c.execute("SET statement_timeout = '30s'")

u = get_user_model().objects.filter(
    is_active=True, is_superuser=True
).first()

for colab in get_colaboradores_visiveis(u).iterator(chunk_size=100):
    try:
        t = perf_counter_ns()
        contexto_drawer(colab, u)
        ms = (perf_counter_ns() - t) // 1_000_000
        dias = marcacoes_cruas_por_dia(
            colab, dt.date.min + dt.timedelta(days=2),
            dt.date.max - dt.timedelta(days=1),
        )
        print(colab.pk, len(dias), sum(map(len, dias.values())), ms)
    except Exception:
        print("falha", colab.pk, 1)
```

Quantidade de colaboradores afetados e latência na produção [nao verificado].

## C. ORFAS-FILA-DO-VERIFICADOR

**2 — NAO ABRE (P1).** Nenhum produtor real identificado da falha alegada. A resolução da autoria antecede o savepoint, mas as portas examinadas já resolvem o usuário anteriormente. Cron e shell usam o ator do processo, sem consulta de autenticação. `app/core/observ.py:17-32,110-152`; `app/api/views.py:392-398`; `app/core/views.py:42-68`.

**3 — NAO ABRE (P1).** Nenhum produtor real desprotegido identificado. A foto de exceção exige pergunta recém-criada. Os produtores `criar_ou_atualizar_disputa` e `criar_disputa_a_partir_de_chamados_orfaos` mantêm transação externa e trava pelo PK do colaborador. `app/chamados/services/disputa_emissao.py:490-510,704-720,769-775,1173-1183,1434-1436`; `app/chamados/models.py:3287-3306`.

A fábrica da célula também está protegida pelos caminhos do cartório, reconciliador e backfill. `app/chamados/services/fabrica_da_celula.py:160-176`; `app/ponto/services/cartorio.py:1073-1102,1180`; `app/chamados/reconciliador.py:1713-1718`; `app/chamados/management/commands/backfill_fio_morto_e4b.py:467-475`.

Incidência em produção, pessoas, dias e dinheiro dos dois itens [nao verificado].

## Contrato da obra que abre — BO-3.3

**Origem do defeito.** Os formatadores de dono e ação por data condicionam sua resposta à existência de um aviso cadastral, embora a publicação já contenha fio, dono, ação e data. `app/folha/retrato_folha.py:581-630`; `app/folha/portas_retencao.py:405-415`.

**ENTRADA-DE-OBRA**

1. A apresentação omite informação já publicada. `app/folha/retrato_folha.py:586-587,1194-1205`.
2. Alcance de 187 e 348 pessoas nas respectivas competências. Anexo `x_3_sonda_bo.txt:18-22`.
3. Validação cadastral ou aviso na origem não resolve a condição indevida do leitor. `app/folha/retrato_folha.py:586,608`.
4. A cura cabe exclusivamente na formatação da publicação gravada. Os dados necessários estão disponíveis sem nova consulta ao juiz C19, ao motor ou ao juiz da competência. `app/folha/retrato_folha.py:589-601`; `app/folha/portas_retencao.py:477-480`. Escopo específico da fatia BO ap4 [nao verificado].

**Censo de leitores**

- Resumo web, PDF e raio-X por `desenho_do_led`. `app/folha/views_retrato.py:287,444,536`.
- Gaveta por `portas_e_dias_da_linha` e `o_que_fazer`. `app/colaboradores/views.py:1088-1093`.
- Apresentação dos rótulos datados. `app/templates/folha/_retrato_o_que_fazer.html:92-96`.

**Censo de escritores**

- Publicação por `publicacao_da_retencao`. `app/folha/portas_retencao.py:365-415`.
- Composição das linhas do retrato. `app/folha/retrato_folha.py:1318-1355`.
- Gravação por `lavrar_retrato_folha`. `app/folha/management/commands/lavrar_retrato_folha.py:77-79`.

**Arquivos previstos para a construção**

- `app/folha/retrato_folha.py`
- `app/folha/tests/test_dono_cadastral_do_dia.py`
- `app/folha/tests/test_retrato_folha_quadros.py`

**RED pela regra vigente**

| Caso | Resposta exigida |
|---|---|
| Dois dias publicados, com donos distintos, sem aviso cadastral | Resumo apresenta ambos os donos e suas contagens; gaveta apresenta as ações dos respectivos dias. | [nao verificado]
| Dia publicado pertencente ao colaborador, sem aviso | Rótulo datado de Colab e resposta no app. | [nao verificado]
| Foto legada, sem publicação datada | Conserva a informação agregada disponível. |
| Usuário sem acesso à porta publicada | Conserva a indicação de dono e respeita a autorização do destino. | [nao verificado]

Fundamento dos RED: `app/docs/LEIS.md:60`; `app/docs/CORTES.md:809`; `app/folha/retrato_folha.py:1101-1128`.

**Padrão:** Single Source of Truth, fonte única. `app/docs/GLOSSARIO.md:11`.

**Rito:** mão única, por tocar `folha/`. `CLAUDE.md:159-160`.

**Perguntas de lei:** 0. O corte existente já determina a leitura da mesma resposta publicada. `app/docs/CORTES.md:809`.

---

Leitura concluída sem alterações de arquivo. A identidade Git da cópia é [nao verificado], pois o diretório do hash informado não contém metadados Git acessíveis.

_5604 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
