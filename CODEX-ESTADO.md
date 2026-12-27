# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 01:30** · publicado em **27/12/2026 01:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 01:30 · sessao 776220f2d56e · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e medir consultas | onde: app/chamados/tests/test_resolver_lista_autoridades.py:346

Cura escrita nos três arquivos autorizados. Validação sintática por AST e `git diff --check` concluída. REDs, mutantes, suíte e tempo em produção [nao verificado]. [nao verificado]

### Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| T-1 | Recorte `q_vivas()` comum à lista, competência e gaveta. `app/chamados/juizes.py:2680` | `test_recorte_vivas_exclui_morta_e_conserva_legada_sem_dia` |
| T-2 | Um carregador mensal compartilhado. Preservada a ordem de julgamento da folha paga. `app/chamados/juizes.py:2779`, `:2805` | `test_blocos_do_mes_recebem_so_as_pessoas_e_dias_das_perguntas` |
| T-3 | Consulta de presença somente quando ambas as pontas são cobradas, reaproveitando o histórico julgado. `app/chamados/services/resolver_caso.py:366`, `:421` | `test_1_2`, `test_frase_de_uma_ponta_nao_pede_historico_de_batidas` |
| T-4 | Cobrança de consultas com 1 e 50 pessoas, em um e dois meses. `app/chamados/tests/test_resolver_lista_autoridades.py:346` | `test_custo_da_pagina_e_so_leitura` |
| T-5 | Cargas locais à consulta e teste de operações SQL somente de leitura. `app/chamados/services/resolver_caso.py:410`, `app/chamados/tests/test_resolver_lista_autoridades.py:388` | `test_custo_da_pagina_e_so_leitura` |

### Conta de consultas

Limites exigidos pelo teste em `app/chamados/tests/test_resolver_lista_autoridades.py:346`.

| Período | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Um mês | F + B | F + B |
| Dois meses | ≤ F + 2B | ≤ F + 2B |

F representa as consultas fixas da página e B as consultas da carga de um bloco. Valores absolutos [nao verificado].

**Exceção tratada:** uma batida posterior a `agora` pode faltar no histórico com corte. A última batida apurável é conferida coletivamente, e somente as pessoas que precisam passam pelo juiz avulso. `app/chamados/services/resolver_caso.py:380`, `app/ponto/turnos.py:3032`.

Perguntas legadas sem dia conservam o julgamento avulso. O limite de consultas para legadas materializadas que exigem testemunhas [nao verificado]. `app/chamados/juizes.py:2702`, `:808`.

### REDs e mutantes

Todos no arquivo `app/chamados/tests/test_resolver_lista_autoridades.py`. Motivos previstos pelo código, execução [nao verificado].

| RED | Linha | Por que falha na BASE | Mutante |
|---|---:|---|---|
| A | 243 | Uma carga reúne os três meses. | Restaurar bloco único ou carregar todas as pessoas em cada mês. |
| B | 267 | A frase de uma ponta provoca leitura avulsa de batidas. | Remover a guarda das duas pontas selecionadas. |
| C | 68 | O enriquecedor relê o histórico avulso. | Ignorar o mapa carregado ou usar a data civil da batida. |
| C, histórico ausente | 280 | O avulso recebe também quem cobra uma única ponta. | Enviar todas as pessoas ao avulso. |
| C, histórico com corte | 297 | O avulso recebe ambas as pessoas. | Suprimir a conferência da batida posterior ao corte. |
| D | 321 | A pergunta morta chega ao C6. | Retirar `q_vivas()` ou suprimir o julgamento da legada sem dia. |
| Custo | 346 | Dois meses produzem uma única carga. | Restaurar bloco único ou carregar por pessoa. |

A meta de aproximadamente 1,5 s permanece pendente de medição. [nao verificado]

## 27/12 01:29 · sessao 0f6c9aeac11f · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · leitura · origem=Code

RESUMO: verde | proximo: completar o aviso na porta que ja existe | onde: app/ponto/services/ausencia.py:638

## 1. O que a tela diz hoje

### Painel de ausências

| Porta | Recusa literal | O que falta |
|---|---|---|
| Criar | `Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` | Número, situação, documento e orientação própria para o admin. `app/ponto/services/ausencia.py:638–642` |
| Criar reabrindo uma rejeitada | `Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` | As mesmas lacunas. `app/ponto/services/ausencia.py:599–603` |
| Editar | `Nao salvou: Sobrepoe a ausencia #<número> (<tipo>, <dd/mm>). Cancele ou corrija a outra antes de salvar.` | Ano, fim, situação e documento. `app/ponto/services/ausencia.py:815–822` · `app/ponto/views.py:3046–3050` |
| Estender | A mesma mensagem da edição. | A extensão usa o campo Dias corridos da edição existente. `app/templates/ponto/partials/painel_ausencia.html:145–174` |
| Criar, duplicidade barrada pela constraint | `Ja existe <tipo> em <dd/mm/aaaa>. Procure o DP para corrigir.` | Identificação da linha existente e orientação concreta. `app/ponto/services/ausencia.py:737–751` |

A edição já mantém o formulário aberto, preserva os campos digitados e marca a data em vermelho. Essa parte está pronta. `app/templates/ponto/ausencias.html:251–280`

### Aprovação individual

A aprovação atualmente julga estado, documento e período parcial. Ela não possui veto de sobreposição. `app/ponto/services/ausencia.py:1260–1306`

| Recusa literal | Avaliação |
|---|---|
| `Anexo com tipo que desconta (<tipo>): reclassifique em Corrigir ou confirme que e falta mesmo.` | Explica motivo e saída. Falta identificação do registro e confirmação disponível na tela. `app/ponto/services/ausencia.py:943–948` |
| `<tipo> sem documento anexado: peca o arquivo ao colaborador ou confirme a aprovacao sem lastro.` | Explica motivo e saída. A confirmação depende da permissão da porta e do estado. `app/ponto/services/ausencia.py:954–961` |
| `A ausência #<número> mudou para «<situação>». Reabra o painel e confira antes de tentar novamente.` | **Pronta.** Identifica o registro, o motivo e o próximo ato. `app/ponto/services/ausencia.py:1142–1145` |
| `Periodo invalido: informe inicio e fim (HH:MM).` | **Pronta.** `app/ponto/views.py:2819` |
| `Periodo invalido: inicio e fim iguais.` | Falta orientar a corrigir os horários. `app/ponto/services/ausencia.py:1248` |
| `So ausencia PARCIAL tem periodo.` | Falta orientar a retirar os horários. `app/ponto/services/ausencia.py:1250` |

### Aprovação em lote

A mensagem é composta por estas frases:

- `<N> ausência(s) aprovada(s).` — `app/ponto/views.py:2410`
- `<N> recusada(s): <primeira recusa>` — `app/ponto/views.py:2412`
- `<N> bloqueada(s): anexo com tipo que desconta - aprovar uma a uma (Corrigir ou confirmar).` — `app/ponto/views.py:2414`
- `<N> não encontrada(s) ou já decidida(s).` — `app/ponto/views.py:2416`

**Achado:** o lote descarta o texto original do gate. Uma ausência sem documento pode receber a explicação de que tem anexo com tipo que desconta. Também perde a identificação individual das bloqueadas e das demais recusadas. `app/ponto/views.py:2388–2417`

### Gaveta da Resolver, fio e calendário

| Porta | Comportamento atual |
|---|---|
| Gaveta da Resolver | `Abrir a lista de ausências`. Encaminha à lista filtrada. A decisão acontece nas portas do painel. `app/chamados/views_resolver.py:107–123` · `app/chamados/services/resolver.py:206–216` |
| Fio do chamado de ausência | `A validacao acontece na tela de ausencias. Este chamado encerra sozinho quando voce decidir.` O botão abre o registro existente. **Pronta como encaminhamento.** `app/templates/chamados/detalhe_local.html:208–219` · `app/chamados/views.py:1630–1655` |
| Calendário, abrir ausência | O chip abre o registro existente. Usa as mesmas portas de edição e aprovação. `app/templates/colaboradores/partials/_calendario_grade.html:110` |
| Calendário, Resolver dia | `Nao foi possivel resolver -- <dd/mm>: ausencia: Ja existe <tipo> em <início>[ ate <fim>]. Procure o DP para corrigir.` Faltam número, situação, documento e ação concreta. `app/ponto/services/veredito_celula.py:620–630` · `app/ponto/views.py:3669` |
| Calendário, Resolver em lote | `Lote (<veredito>): <N> dia(s) resolvido(s), <N> recusado(s): <falhas>`. Herda o texto da criação e limita a apresentação das falhas. `app/ponto/views.py:3673–3677` |
| Estender afastamento | `Lancar ou corrigir a ausencia de afastamento`. Encaminha à lista de ausências. `app/escala/services/cadastro_realidade.py:825–828` |
| Copiloto, prévia | `Nao da para lancar assim: ja existe <tipo> em <dd/mm/aaaa>.` Faltam número, fim, situação, documento e ação. `app/ponto/services/checar_ausencia.py:36–38` · `app/core/views_ia.py:952–962` |
| Copiloto, confirmação | `Nao lancou: <texto da exceção>`. Herda a recusa da criação. `app/core/views_ia.py:1016–1021` |

O fio também tem uma materialização de declarações que usa `retornar_mesmo_tipo`. Esse contrato permite tipos diferentes no mesmo dia e deve ser preservado. `app/chamados/services/materializacao.py:1131–1139` · `app/ponto/services/ausencia.py:607–623`

## 2. De onde sai a recusa

**O juiz já entrega a outra ausência inteira.**

- `ausencias_sobrepostas` devolve as linhas não rejeitadas que intersectam o período. `app/ponto/turnos.py:2946–2977`
- A criação escolhe a linha que efetivamente veta pelo `linha_que_veta`. A absolvição de falta justificada continua valendo. `app/ponto/precedencia.py:136–178` · `app/ponto/services/ausencia.py:622–642`
- A edição usa a última linha do juiz plural, excluindo o próprio registro. `app/ponto/turnos.py:2980–2994` · `app/ponto/services/ausencia.py:815`

**Os fatos são perdidos na montagem da exceção.** `AusenciaInvalida` guarda a mensagem e o código. Não guarda a ausência que provocou o veto. `app/ponto/services/ausencia.py:59–72`

Os leitores já transportam esse texto:

- Criação reexibe a página com `str(e)`. `app/ponto/views.py:2603–2604`
- Edição acrescenta `Nao salvou:` e entrega o campo culpado. `app/ponto/views.py:3033–3050`
- Aprovação individual entrega `str(e)`. `app/ponto/views.py:2852–2854`
- O envelope apresenta a mensagem Django ou o `HX-Trigger` do toast. `app/core/respostas.py:179–205`
- Calendário acrescenta `ausencia:` à mesma exceção. `app/ponto/services/veredito_celula.py:629–630`

### Censo atualizado

**11 códigos nomeados, mais o código vazio.**

| Código | Orientação ao admin | Fonte |
|---|---|---|
| `efeito_invalido` | Ausente | `app/ponto/services/ausencia.py:80` |
| `suprime_parcial` | Ausente | `app/ponto/services/ausencia.py:82–83` |
| `tipo_invalido` | Ausente | `app/ponto/services/ausencia.py:102` |
| `tipo_sem_faixa` | Ausente | `app/ponto/precedencia.py:96–109` |
| `tipo_nao_parcial` | Presente | `app/ponto/services/ausencia.py:85–88` |
| `ferias_derivada` | Presente, encaminha à Gestão de Férias | `app/ponto/services/ausencia.py:148–176` |
| `origem_invalida` | Ausente, contrato interno de agendamento | `app/ponto/services/ausencia.py:459–460` |
| `sobreposicao` | Incompleta, varia conforme a causa | `app/ponto/services/ausencia.py:600–642,697,751,822` |
| `estado_mudou` | Presente | `app/ponto/services/ausencia.py:1142–1145` |
| `gate_aprovacao` | Presente | `app/ponto/services/ausencia.py:943–961,1289` |
| `motivo_obrigatorio` | Presente | `app/ponto/services/ausencia.py:1562` |
| Vazio | Misto | `app/ponto/services/ausencia.py:705,1246–1250,2048–2052` |

**Resultado:** quatro códigos nomeados das portas administrativas carecem inteiramente de orientação. Somando `sobreposicao` e o código vazio, seis valores têm pelo menos uma mensagem insuficiente. A incidência real dessas recusas em produção está [nao verificado].

## 3. Menor conserto

Uma função de apresentação textual que receba **a linha já escolhida pelo juiz**, usada na criação, reabertura, edição, veto de precedência e prévia do copiloto. `app/ponto/services/ausencia.py:599,638,815` · `app/ponto/precedencia.py:546` · `app/ponto/services/checar_ausencia.py:36`

Formato proposto, com valores ilustrativos:

> Sobreposição com a ausência #5209 — Atestado — DD/MM/AAAA a DD/MM/AAAA — situação: \<estado\> — documento: \<sim/não\>. Abra a ausência #5209 em Ausências, confira o documento e corrija as datas ou cancele o lançamento repetido, se for o caso.

Os valores reais de #5209 e #5210, inclusive qual registro vetou qual, estão [nao verificado].

O formatador lê número, tipo vigente, datas, situação e presença de documento próprio ou referenciado. Para fim nulo, respeita a semântica existente de dia único ou período aberto. `app/ponto/models.py:694–710,756,806` · `app/ponto/catalogo/ausencias.py:303` · `app/ponto/turnos.py:2973–2976` · `app/templates/ponto/ausencias.html:173–174`

Há duas ressalvas:

- A mesma recusa `sobreposicao` também representa folga lançada e falta em dia sem jornada. Essas causas devem conservar suas explicações próprias. `app/ponto/precedencia.py:597–628`
- A constraint pode recusar sem uma linha fornecida pelo juiz. Nesse caminho, informar a duplicidade pela chave comprovada e orientar abrir a lista. Os demais fatos ficam desconhecidos enquanto não houver identificação segura do registro. `app/ponto/services/ausencia.py:737–751`

### Ações disponíveis

| Ação pedida | Porta existente |
|---|---|
| Abrir a outra | Sim. `?registro=<pk>` já abre o registro no drawer. `app/ponto/views.py:2221–2224` · `app/templates/ponto/ausencias.html:203–221` |
| Corrigir datas | Sim. `Editar` e `Salvar alteracoes`. `app/templates/ponto/partials/painel_ausencia.html:145–174` |
| Rejeitar como repetida | Existe `Rejeitar` para ausência aberta e `Cancelar selecionadas` para cancelamento. Uma ação específica de duplicidade está [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:344–350` · `app/templates/ponto/ausencias.html:123–124` |
| Aprovar como está | O POST individual já aceita `confirmar_desconto=1`. O formulário atual carece desse botão de confirmação. A aprovação de quem aguarda documento permanece barrada pelo estado. `app/ponto/views.py:2790–2806` · `app/templates/ponto/partials/painel_ausencia.html:322–343` · `app/ponto/services/ausencia.py:1276–1289` |

Para o recorte de **só aviso**, orientar o uso dessas ações existentes pelo texto. Os leitores atuais exibem a recusa como texto simples. Tornar ações clicáveis dentro da recusa exigiria alteração adicional dos leitores. `app/templates/ponto/lancar_ausencia.html:9` · `app/templates/ponto/ausencias.html:272,318–321`

## 4. Tamanho e cruzamento

| Arquivo | Alteração estimada |
|---|---|
| `app/ponto/services/ausencia.py:599,638,815` | Formatador comum e substituição das frases. 25–40 linhas. |
| `app/ponto/precedencia.py:546` | Consumir o mesmo formatador. 5–10 linhas. |
| `app/ponto/services/checar_ausencia.py:36` | Completar a prévia. 2–4 linhas. |
| `app/ponto/views.py:2388–2417` | Preservar identificação e motivo real das recusas do lote. 10–20 linhas. |

Estimativa total de 42–74 linhas de produto, mais os testes [nao verificado]. [nao verificado]

### Testes existentes [nao verificado]

| Teste | O que cobre e deve ganhar | [nao verificado]
|---|---|
| `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43–66` | Sobreposição recusada e casos permitidos. Passar a exigir os fatos completos na mensagem. |
| `app/ponto/tests/test_aus_salvar_erro.py:43–78` | Número, data, campo culpado e formulário aberto. Acrescentar período inteiro, situação e documento. |
| `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:108–143,166–191` | Escolha da linha efetivamente vetante, reabertura e constraint. Preservar a escolha. |
| `app/ponto/tests/test_veredito_view.py:127,164,194,250` | Resolver dia e lote pelo calendário. Acrescentar recusa factual. |
| `app/ponto/tests/test_gate_anexo_desconta.py:32–38` | Aprovação com confirmação. Preservar. |
| `app/ponto/tests/test_exige_doc_colab.py:21–47` | Gate de ausência sem documento. Preservar. |
| `app/ponto/tests/test_lost_update_ausencia_c16.py:55–77` | Recusa emitida fora do atomic, rollback e mensagem. Preservar. |
| `app/ponto/tests/test_ausencia_lote_honesto.py:27–37` | Resultado de lote parcial. Acrescentar identificação e motivo real. |
| `app/ponto/tests/test_bug107_justificar_falta.py:106–113,152–157` | Orientação ao colaborador para procurar o DP. Preservar essa orientação. |

### Obras em voo

O recorte proposto não inclui nenhum dos arquivos informados como pertencentes às cinco obras em voo. A Resolver e o fio já encaminham às portas existentes. `app/chamados/views_resolver.py:107–123` · `app/chamados/views.py:1630–1655`

LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA constam como pousadas na documentação da cópia. `app/docs/RELATO.md:11751–11754`

## 5. Entrada de obra

- **Já faz?** Parcialmente. O juiz já identifica a linha. A edição já mostra seu número. `app/ponto/turnos.py:2946–2977` · `app/ponto/services/ausencia.py:815–822`
- **Cabe em aviso simples?** Sim. A entrada de 23/12 determina expressamente completar a mensagem existente, sem obra própria. `app/docs/BACKLOG.md:833`
- **Quanto afeta?** Há um caso nominal registrado. Quantidade de pessoas, dias, minutos e valores exportados afetados [nao verificado]. `app/docs/BACKLOG.md:833` · `CLAUDE.md:263–269`
- **Depende de juiz em obra?** Nenhuma alteração no juiz de sobreposição é necessária. `app/ponto/turnos.py:2946–2994`
- **Teto proposto:** uma fatia de aviso, uma volta de verificação, até 80 linhas de produto em quatro arquivos. Estourado o teto, reduzir à mensagem factual de sobreposição. `CLAUDE.md:270–285`

## 6. Pedido de construção pronto

**COMPLEMENTO DE AVISO — RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER**

Entrada autorizada pela fila de 23/12. Sem obra própria. `app/docs/BACKLOG.md:833`

**ARQUIVOS**

- `app/ponto/services/ausencia.py:599,638,815`
- `app/ponto/precedencia.py:546`
- `app/ponto/services/checar_ausencia.py:36`
- `app/ponto/views.py:2388–2417`
- Testes existentes abaixo. [nao verificado]

**DECISÕES**

1. Um formatador recebe a ausência que o juiz já selecionou.
2. Mostrar número, tipo vigente, período inteiro, situação e documento.
3. Explicar a sobreposição e orientar abrir o registro, conferir e corrigir datas ou usar a rejeição/cancelamento existente.
4. Conservar a orientação adequada ao colaborador.
5. No lote, identificar cada recusa com seu motivo real.
6. Na constraint sem linha identificada, informar a duplicidade comprovada e como conferir.
7. Preservar as recusas por folga, escala, estado, documento e férias, cada qual com sua causa.

**LEITORES:** criação, edição, aprovação, lote, calendário, fio e copiloto pelos envelopes atuais. `app/ponto/views.py:2603,2852,3046,3669`

**ESCRITORES:** `criar_ausencia`, `editar_ausencia_registro` e `decidir`. Preservar transações e escritas atuais. `app/ponto/services/ausencia.py:388,793,1260`

**RED — casos previstos por leitura, execução [nao verificado]**

| RED | Por que cai hoje | Defeito a plantar |
|---|---|---|
| Criar sobre atestado multidia | Faltam número, estado e documento. `test_p2_sobreposicao_ausencia.py:43` | Omitir situação ou fim |
| Editar/estender sobre outra ausência | Mostra somente dia/mês. `test_aus_salvar_erro.py:43` | Omitir fim ou documento |
| Falta absolvida e atestado vetante | Mensagem não identifica o número do verdadeiro veto. `test_bo_atestado_range_absolve_tudo.py:108` | Exibir a falta no lugar do atestado |
| Resolver dia pelo calendário | Herda recusa incompleta. `test_veredito_view.py:250` | Voltar a entregar texto sem fatos |
| Lote com ausência sem documento | Troca a causa por anexo com desconto. `app/ponto/views.py:2389–2414` | Descartar novamente a frase do gate |
| Prévia do copiloto | Informa apenas tipo e início. `app/ponto/services/checar_ausencia.py:36–38` | Voltar à frase antiga |

**PROIBIDO:** novo juiz, nova conta de sobreposição, novo escritor, nova rota, mudança de permissões, estados, absolvições, travas ou regras de aprovação. `app/docs/LEIS.md:59–65`

**PRONTO:** mesma decisão das portas, recusa com fatos e orientação concreta, REDs demonstrados e teto respeitado.

## 7. Pergunta de lei

**Zero.**

- L-001 e L-002 determinam cura na origem e autoridade única. `app/docs/LEIS.md:59–60`
- L-003 e L-004 determinam medição e respeito ao alcance do aval. `app/docs/LEIS.md:61–62`
- ENTRADA-DE-OBRA privilegia o aviso existente e exige teto. `CLAUDE.md:259–285`
- O aval específico manda explicar os fatos e as ações sem novo predicado. `app/docs/CORTES.md:688`

A identidade Git desta cópia com o hash informado está [nao verificado]. A leitura foi concluída sem construir ou executar testes. [nao verificado]

## 27/12 01:28 · sessao 855b3d7fb3d4 · - · - · origem=Ronald (tmux)

- **Gaveta Resolver:** somente leitura. O botão “Abrir a lista de ausências” encaminha à lista filtrada, e “Abrir o atendimento” encaminha ao fio. Não há recusa própria de criação ou aprovação. `app/chamados/views_resolver.py:107-123`, `app/chamados/services/resolver.py:206-216`, `app/templates/chamados/partials/_resolver_pessoa.html:43`.
- **Fio do chamado:** “Abrir registro e validar →”, seguido de “A validacao acontece na tela de ausencias. Este chamado encerra sozinho quando voce decidir.” O redirecionamento usa `?registro=<id>`. A publicação “Decidir ausência” também abre o painel existente, em modo somente decisão. `app/templates/chamados/detalhe_local.html:208-219`, `app/chamados/views.py:1630-1655`, `app/chamados/services/tarefa_do_dia.py:945-947`, `app/ponto/views.py:2104-2105`.
- **Calendário:** o chip abre a ausência existente. A ação “Justificado” ou “Não trabalhou (falta)” cria diretamente através de `criar_ausencia`. A recusa individual é “Nao foi possivel resolver -- `<dd/mm>`: ausencia: Ja existe `<tipo>` em `<data>`[ ate `<fim>`]. Procure o DP para corrigir.” No lote, “Lote (`<veredito>`): `<N>` dia(s) resolvido(s), `<N>` recusado(s): `<falhas>`”. Faltam número, situação, documento e orientação concreta. `app/templates/colaboradores/partials/_calendario_grade.html:110,155-159`, `app/templates/ponto/partials/_veredito_dia.html:47-60`, `app/ponto/services/veredito_celula.py:620-633`, `app/ponto/services/ausencia.py:635-642`, `app/ponto/views.py:3641-3642,3669-3677`.
- **Estender:** a edição já oferece data inicial, dias corridos e período indeterminado. A recusa é “Nao salvou: Sobrepoe a ausencia #`<pk>` (`<tipo>`, `<dd/mm>`). Cancele ou corrija a outra antes de salvar.” Faltam ano, fim, situação e documento. `app/templates/ponto/partials/painel_ausencia.html:145-174`, `app/ponto/views.py:2992-3024,3046-3050`, `app/ponto/services/ausencia.py:810-839`. Outra porta autônoma para extensão [nao verificado].
- **Copiloto:** “Nao da para lancar assim: ja existe `<tipo>` em `<dd/mm/yyyy>`.” A confirmação usa `criar_ausencia`, devolvendo “Nao lancou: `<erro>`”. Para a prévia herdar o conserto, ela deve consumir o mesmo formatador textual, com a linha que já seleciona. `app/ponto/services/checar_ausencia.py:35-48`, `app/core/views_ia.py:952-962,1007-1021`.
- **Fio por materialização da declaração:** usa `retornar_mesmo_tipo`, que preserva seu contrato sem veto pela sobreposição de tipos diferentes. Recusas eventuais atravessam catálogo e mensagens do fio; o motivo persistido tem limite de 240 caracteres. `app/chamados/services/materializacao.py:1131-1139,1170-1178,1970-1971,1997-2003`, `app/ponto/services/ausencia.py:607-623,691-699`, `app/chamados/models.py:3169`, `app/chamados/catalogo/recusa.py:92-107`.

Testes das portas indiretas: `app/chamados/tests/test_resolver.py:136,467,482`, `app/ponto/tests/test_chamado_ausencia_botao.py:40,47,53`, `app/ponto/tests/test_veredito_view.py:51,127,164,194,242,250,264`. RED novo sugerido para recusa factual em “Justificado” individual e em lote. Execução [nao verificado].

## 27/12 01:27 · sessao 3ea7739e99f9 · - · - · origem=Ronald (tmux)

- **Entrada:** `app/docs/BACKLOG.md:833` manda completar a mensagem na porta existente, sem obra independente. O aval original está em `app/docs/CORTES.md:688`.
- **Teto:** uma fatia, uma volta proposta. A lei exige teto escrito, sem número universal. `CLAUDE.md:270-285`; `app/docs/CORTES.md:1051`.
- **Permissão:** o proibido antigo sobre todo `app/ponto/` deixou de valer. Os arquivos ordinários de serviço, views e testes estão permitidos ao construtor em cópia autorizada. `CLAUDE.md:328-335`; `bin/codex_pergunta.sh:328-339,963`.
- **RED criação:** enriquecer as verificações existentes para exigir número, tipo, período inteiro, situação, documento e orientação, mantendo a ausência recusada fora da base. `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43-66`.
- **RED edição:** completar a fixture e a mensagem, preservando `X-Campo-Erro` e a interrupção do recarregamento. `app/ponto/tests/test_aus_salvar_erro.py:43-78`.
- **Preservar gate e concorrência:** `app/ponto/tests/test_exige_doc_colab.py:21-47`; `app/ponto/tests/test_gate_anexo_desconta.py:32-38`; `app/ponto/tests/test_lost_update_ausencia_c16.py:55-77`; `app/ponto/tests/test_lost_update_ausencia_c5.py:120-138`.
- **Preservar reabertura da mesma linha:** `app/ponto/tests/test_a4_estados_com_porta.py:324-366`.
- **Pergunta de lei:** nenhuma. L-001, L-002, L-003 e L-004 respondem origem, autoridade única, medição e alcance do aval. `app/docs/LEIS.md:59-62`. Impacto produtivo [nao verificado].

## 27/12 01:27 · sessao 24a22206464a · - · - · origem=Ronald (tmux)

O aviso textual pode ser completado nas portas existentes que efetivamente recusam sobreposição, preservando a escolha do registro pelo juiz atual (`app/ponto/services/ausencia.py:599`, `:638`, `:815`; `app/ponto/precedencia.py:546`).

A aprovação individual não possui veto de sobreposição. Acrescentá-lo mudaria a regra vigente (`app/ponto/services/ausencia.py:1260–1306`).

Há **11 códigos nomeados e o código vazio**. Quatro códigos nomeados têm mensagens sem orientação explícita nas portas administrativas: `efeito_invalido`, `suprime_parcial`, `tipo_invalido` e `tipo_sem_faixa`. `origem_invalida` depende de parâmetro interno de agendamento. O código `sobreposicao` traz orientação genérica ou incompleta. O código vazio apresenta mensagens distintas, algumas insuficientes (`app/ponto/services/ausencia.py:70–112`, `:458–460`, `:600–642`, `:819–822`, `:1246–1250`).

Os testes existentes mais diretamente aplicáveis são `app/ponto/tests/test_p2_sobreposicao_ausencia.py:43`, `app/ponto/tests/test_aus_salvar_erro.py:43`, `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:108` e `app/ponto/tests/test_bug107_justificar_falta.py:106`. A última prova exige preservar a orientação ao colaborador de procurar o DP.

A constraint de duplicidade conserva uma recusa própria, sem registro selecionado. A mensagem precisa reconhecer essa limitação enquanto preserva o HTTP 409 e a limpeza do anexo (`app/ponto/services/ausencia.py:735–751`; `app/ponto/tests/test_lost_update_ausencia_c5.py:247–278`).

## 27/12 01:19 · sessao 13b2ebe26ea1 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, medir consultas e despachar verificador | onde: app/folha/views_gestao.py:136

## Entrega A1

Implementação nos oito caminhos explicitamente enumerados no brief, incluindo os testes R1–R14. Conferência estática de sintaxe dos quatro módulos Python e `git diff --check` concluídas. [nao verificado]

A execução dos REDs, mutantes, suíte, consultas SQL e navegador permanece **[nao verificado]**, conforme as restrições desta chamada. [nao verificado]

## Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| D1 — Fonte única | `app/folha/views_gestao.py:138` | R1, R14 |
| D2 — Autoridade dos números | `app/folha/views_gestao.py:149` | R1, R2 |
| D3 — Cura das pílulas | `app/folha/retrato_folha.py:1077` | R6 |
| D4 — Motivos recolhidos | `app/folha/views_gestao.py:68` | R1 |
| D5 — Expansão do motivo | `app/folha/views_gestao.py:72` | R2 |
| D6 — Pessoa e detalhe individual | `app/folha/views_gestao.py:31,42,85` | R4, R9 |
| D7 — Paginação de 50 | `app/folha/views_gestao.py:83` | R7 |
| D8 — Filtros cumulativos | `app/templates/folha/gestao.html:11` | R3, R8 |
| D9 — Período | `app/folha/views_gestao.py:42` | R5 |
| D10 — Entram e Rescisão | `app/folha/views_gestao.py:66` | R6, R7 |
| D11 — Portas protegidas | `app/folha/urls.py:8–10`, `app/folha/views_gestao.py:173–191` | R9, R10 |
| D12 — Histórico e estados do retrato | `app/folha/views_gestao.py:151,169`, `app/templates/folha/gestao.html:36` | R10, R11 |
| D13 — PDF integral | `app/folha/views_gestao.py:143,166` | R12 |
| D14 — Projeção sob demanda | `app/folha/views_gestao.py:83–100` | R13, R14 |
| D15 — Duas cascas | `app/templates/folha/gestao.html:1` | R10, R15 devido |
| D16 — Lote A1 | `app/folha/tests/test_gestao_folha.py:371–793` | R1–R14 escritos |

## Portas

| Endereço GET | Nome |
|---|---|
| `/folha/gestao/` | `folha:gestao_folha` |
| `/folha/gestao/motivo/` | `folha:gestao_motivo` |
| `/folha/gestao/pessoa/<int:colab>/` | `folha:gestao_pessoa` |

Parâmetros comuns de recorte: `empresa`, `mes`, `ano`, `f`, `tipo`, `dono`, `saldo`, `de`, `ate`, `de_data`, `ate_data`, `praca`, `posto`, `escala`, `estado`, `q`, `comp`. A apresentação utiliza `aberto`, `pagina`, `pessoa`. A casca utiliza `app=1`. (`app/folha/views_gestao.py:48,136`, `app/folha/views_retrato.py:233`)

As portas de fragmento redirecionam o GET direto ao documento canônico após as guardas. O HTMX recebe o parcial e `HX-Push-Url` canônico. A restauração do histórico recebe documento inteiro. (`app/folha/views_gestao.py:151–169`)

## RED-CERTO — defeitos a plantar

Todos os testes abaixo estão em `app/folha/tests/test_gestao_folha.py`. A falha na BASE e a morte dos mutantes são previstas por leitura do código. Execução **[nao verificado]**.

| RED | Linha | Motivo do vermelho na BASE | Mutante a plantar — antes → depois |
|---|---:|---|---|
| R1 | 418 | Projeta as 14 pessoas imediatamente | `_linha` somente na página → projetar previamente todo `rec['vis']` |
| R2 | 443 | Inexiste expansão manual de cabeçalho | `recortar(rec['vis'], {'tipo': tipos})` → abrir todo o recorte |
| R3 | 457 | Limpar busca materializa toda a lista | Usar o `tipo` explícito → ampliá-lo aos tipos do motivo |
| R4 | 472 | Detalhes vêm antecipados e escala inexiste na projeção | `_detalhe` somente na pessoa aberta → montar para todas, ou trocar a linha recebida, ou preencher Dias vazio com zero |
| R5 | 500 | Inexiste porta de detalhe individual | `motivos_diarios` com limites → chamada sem os limites |
| R6 | 512 | Motivos desaparecem em Entram e Rescisão | `ligado['f'] = ['bloqueado']` → remover essa atribuição |
| R7 | 537 | Materializa toda a lista | Recortar antes de `Paginator` → paginar antes de recortar, ou repetir página 1 |
| R8 | 571 | Inexistem página e expansão manual | `_estado_url` com recorte integral → retirar praça, período ou responsável |
| R9 | 610 | Inexistem portas novas | Guarda com ambas as permissões → retirar uma delas, ou buscar a pessoa fora da página |
| R10 | 637 | GET direto com `parcial=1` retorna fragmento | `rec['url'] = reverse(...)` → conservar `request.path`, ou incluir `parcial=1` no histórico |
| R11 | 678 | Retrato velho materializa os detalhes | Incluir barra no parcial → omitir o aviso de frescor, ou chamar classificador quando ausente |
| R12 | 701 | Inexistem página 2 e detalhe individual | `pdf_recorte` integral → acrescentar `aberto`, `pagina` ou `pessoa` ao PDF |
| R13 | 727 | `_linha` e `motivos_diarios` chamados para todo o recorte | Projetar dentro de `for linha in pagina` → projetar antes do paginator |
| R14 | 747 | Inexistem portas paginadas sob a guarda | Consumir `_escala` → consultar escala individualmente, ou classificar na expansão |

## Custo

Contagens esperadas de projeção, explicitamente exigidas pelo R13 (`app/folha/tests/test_gestao_folha.py:727`).

| Estado | Linhas projetadas | Detalhes |
|---|---:|---:|
| Fechado, 5.000 pessoas | 0 | 0 |
| Motivo aberto | 50 | 0 |
| Uma pessoa aberta | 50 | 1 |
| Última página de 51 pessoas | 1 | 0 |

R14 instrumenta `CaptureQueriesContext` com preferência previamente estabelecida, discriminando consultas totais, consultas da preferência e demais consultas (`app/folha/tests/test_gestao_folha.py:760–784`).

| Recorte | Consultas com 1 pessoa | Consultas com 50 pessoas |
|---|---|---|
| Uma empresa e competência | [nao verificado] | [nao verificado] |
| Todas as empresas, mesma competência | [nao verificado] | [nao verificado] |

O mesmo teste compara tela fechada com 1 e 5.000 pessoas. As medições ficam devidas à sessão autorizada a executar os testes. [nao verificado]

## Testes existentes ajustados [nao verificado]

Em `app/folha/tests/test_gestao_folha.py`:

- Linha 118 — comparação dos três baldes com o Fechamento, usando o total integral e a união dos motivos abertos.
- Linha 144 — desligar motivo verifica 14 pessoas no recorte e nenhuma linha projetada.
- Linha 184 — preserva as asserções de posto, motivo, responsável, LED e dias mediante abertura individual.
- Linha 200 — verifica o detalhe diário e agregado da pessoa selecionada.
- Linha 250 — verifica o endereço da gaveta após abrir o motivo.
- Linha 341 — permite reutilizar `recortar` na apresentação do motivo. R14 acrescenta a guarda dinâmica da porta única.

## R15 — segunda chamada

O teste existente `SmokeGestaoFolhaTest.test_do_numero_a_pessoa_e_ao_historico` precisa adequar a fixture de `parcial=1` para enviar `HX-Request: true` e transmitir os cabeçalhos da resposta à sonda. A fixture atual solicita o parcial sem esse cabeçalho e simula respostas XHR sem cabeçalhos. (`app/folha/tests/test_smoke_gestao_folha.py:39–43,151`)

Falha prevista na atualização da barra após mudar empresa **[nao verificado]**.

A prova real das quatro combinações de casca e largura permanece devida ao R15.

**LEI-AKITA:** origem=app/folha/views_gestao.py:136, testemunha=app/folha/views_retrato.py:132, RED=R1–R14, quem-mais-le=Fechamento e PDF (`app/folha/views_retrato.py:297,375`), juizes novos=0, padrao=CQRS com projecoes reconstruiveis.

## 27/12 01:10 · sessao 3a59e0fef751 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes e suite | onde: app/templates/escala/wizard_tipo_escala.html:461

- Marcos lidos de `CelulaDia.chaves_do_turno()`, incluindo o segundo par de pausa (app/escala/services/cadastro_tipo.py:350).
- Campo `posto` inicializado com `Posto.objects.none()` (app/core/views_config.py:457).
- Caso de origem e dado estranho cobertos por `test_hpd_so_mudanca_de_marco_exige_motivo`, incluindo a trilha (app/escala/tests/test_carga_do_tipo.py:243).
- Mutante: restaurar a tupla literal. Detectores: teste novo e `test_MORDE_a_ordem_do_turno_tem_UM_dono` (app/escala/tests/test_celula_segundo_intervalo.py:209).
- Mutante: percorrer todos os campos do dia. O dado estranho dispararia indevidamente a exigência de motivo (app/escala/tests/test_carga_do_tipo.py:253).
- Mutante: restaurar `queryset=None`. Detector: `test_mypy_zero` (app/core/tests/test_contract_mypy.py:19).
- O segundo par por dia passa a influenciar a comparação e a trilha, enquanto a soma e a validação continuam lendo o primeiro par (app/escala/services/cadastro_tipo.py:392, app/escala/models.py:362,735,1041).
- **Achado:** o wizard serializa somente quatro marcos. Se houver segundo par gravado no HPD, salvar pela tela poderá removê-lo e exigir motivo. Existência desse cadastro em produção [nao verificado] (app/templates/escala/wizard_tipo_escala.html:461).
- Sintaxe dos três arquivos conferida. RED, mutantes e suite [nao verificado]. [nao verificado]
- LEI-AKITA: origem=app/escala/models.py:1928, testemunha=app/escala/services/cadastro_tipo.py:350, RED=app/escala/tests/test_carga_do_tipo.py:243, quem-mais-le=app/escala/models.py:735, juizes novos=0, padrao=fonte unica.

## 27/12 01:08 · sessao e83ca9a09a33 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED e mutante | onde: app/core/tests/test_supervisao_campo.py:218
- Criado posto em Curitiba antes do laço, preservando todas as asserções (linhas 219–231).
- Acrescentada a asserção de Londrina sem posto (linha 232).
- Mutante: retirar `if praca_id in pracas else ''` de `app/core/views_painel_campo.py:117` deve derrubar a nova asserção. Execução [nao verificado].
- Censo dos três diretórios: nenhum outro teste incorreto encontrado. O smoke já cobre intencionalmente praça inativa e `todos` (app/core/tests/test_smoke_supervisao_campo.py:579–601).
- LEI-AKITA: origem=app/core/tests/test_supervisao_campo.py:218, testemunha=app/core/views_painel_campo.py:109–117, RED=app/core/tests/test_supervisao_campo.py:232, quem-mais-le=app/core/tests/test_smoke_supervisao_campo.py:579, juizes novos=0, padrao=Single Source of Truth.

## 27/12 01:07 · sessao 936cb9439e07 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e medir nas duas pistas | onde: app/core/tests/test_smoke_chromium.py:107

Construção do lote 1 entregue. [Relatório completo r.md](/tmp/tmp.lRmGl1bDSz/r.md).

## Dúvida do aval

- Os 15 estouros têm stdout vazio e terminam, na saída fornecida, no registro de CORS de `/hora/`. (x_5)
- São 13 páginas `smoke-decidir`, uma `smoke-resolver` e uma `smoke-painel`. (x_5)
- Três nomes de teste estouraram nas duas máquinas. (x_5) [nao verificado]
- Pista teve 6/515 estouros e pista3 teve 9/959. A pista apresentou maior incidência de jobs pequenos demorados. (x_5:1-3)
- A chegada ao veredito e a causa específica das 15 paradas permanecem [nao verificado].
- A cura atua na porta compartilhada pelas duas máquinas. (`app/core/tests/test_smoke_chromium.py:107-145`)

## Decisões

| Decisão | Implementação | Prova pendente |
|---|---|---|
| S-1 | Driver CDP existente generalizado. `smoke_feriado_chromium.js:48-83` | R1 e testes existentes do protocolo | [nao verificado]
| S-2 | Assinatura e retorno de `abre` preservados. `test_smoke_chromium.py:107-145` | R8 e três obras em voo |
| S-3 | Binding `smokeRegistra` com `pronto:true`, respeitando nó provisório. `smoke_feriado_chromium.js:253-267` | R2 |
| S-4 | Janela de observação de console após veredito, com filtro anterior. `smoke_feriado_chromium.js:82`, `test_smoke_chromium.py:144` | R6 |
| S-5 | Tempo real e prazo externo de 120 s. `smoke_processo.py:12`, `smoke_feriado_chromium.js:270` | R3, R7 |
| S-6 | Perfil exclusivo e recolhimento do grupo no `finally`. `test_smoke_chromium.py:134`, `smoke_processo.py:67-75` | R1, R3, R4, R7 |
| S-7 | Rede fechada e navegação HTTP local. `smoke_feriado_chromium.js:20-29,239-250` | Testes existentes de Resolver portas e Drawer atraso | [nao verificado]
| S-8 | Janela de console condicionada ao sinal terminal. `smoke_feriado_chromium.js:76-83` | R1, R2, R3, R7 |

Todos os resultados de execução estão [nao verificado].

## Censo dos chamadores na BASE

| Publica uma vez, no fim | Arquivo e linha |
|---|---|
| Chromium | `core/tests/test_smoke_chromium.py:168,215` |
| Resolver | `core/tests/test_smoke_resolver.py:111,337` |
| Supervisão | `core/tests/test_smoke_supervisao_campo.py:349` |
| Painel | `core/tests/test_smoke_painel_campo.py:96` |
| Gaveta | `core/tests/test_smoke_gaveta_do_posto.py:204` |
| Largura | `core/tests/test_largura_cheia_campo_resolver.py:55` |
| HX | `core/tests/test_hx_nao_se_captura_no_load.py:146` |
| Toast | `core/tests/test_toast_le_o_motivo.py:93` |
| Setas | `core/tests/test_setas_voltar_origem.py:206` |
| Atalho HE | `chamados/tests/test_atalho_he_na_central.py:622` |
| Resolver decide | `chamados/tests/test_resolver_decide.py:1366,1404` |
| BO rótulo | `chamados/tests/test_bo_rotulo_encerrado.py:266` |
| Calendários | `colaboradores/tests/test_calendario_na_gaveta.py:107`, `test_calendario_sete_colunas.py:159` |
| Chip | `colaboradores/tests/test_chip_ausencia_duas_linhas.py:199` |
| Feriado | `colaboradores/tests/test_feriado_botao_cortado.py:232` |
| O122 | `colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:378` |
| Pílulas | `colaboradores/tests/test_ui_pilulas_quebram_linha.py:70` |
| Vínculo | `colaboradores/tests/test_ui_vinculo_mostra_calendario.py:407` |
| Tipos escala | `escala/tests/test_o122_etapa1_barra_em_tipos.py:122` |
| Folha | `folha/tests/test_fechamento_para_folha.py:21`, `test_retrato_folha_smoke_chromium.py:263`, `test_smoke_gestao_folha.py:146,158` |
| Ponto | `ponto/tests/test_camera_alternativa_previa.py:172`, `test_o10d_troca_no_navegador.py:150`, `test_pergunta_da_batida_repetida.py:141`, `test_smoke_gestao_he_cascata.py:201`, `test_tela_diz_o_que_o_servidor_disse.py:131` |
| HTTP | `core/tests/navegador_com_portas.py:146` |

| Troca o texto depois | Escritor BASE |
|---|---|
| Fio geofence | `core/tests/test_smoke_chromium_fio_geofence.py:58-88` |
| Círculo geometria | `core/tests/test_circulo_de_bater_geometria.py:73-76` |
| Raiz disputa | `folha/tests/test_raiz_disputa_col476.py:41-90` |

**Achado:** as três sondas que trocam texto estão fora de ARQUIVOS. A indicação explícita de fim nelas permanece pendente, conforme os escritores acima.

## Tempo real

Cada abertura passa a custar o tempo até o veredito, mais 4 s de observação e o tempo de lançamento e limpeza. (`smoke_feriado_chromium.js:76-82`)

As sondas com temporizadores, respectivos atrasos programados e referências estão discriminadas no [r.md](/tmp/tmp.lRmGl1bDSz/r.md). Durações reais por abertura [nao verificado].

## Porta pronta para o lote 2

Em `app/core/tests/test_smoke_chromium.py:120`:

```python
abre_por_veredito(
    caminho, largura=None, altura=768, *,
    http=False,
    limite_s=PRAZO_SMOKE_CHROMIUM_S,
    id_veredito='HX-VEREDITO',
    cenario=None,
    observacao_ms=4000,
)
```

Exemplo para `app/core/tests/test_smoke_clique_comunicado_criar.py:73-79`, após a própria sonda indicar conclusão:

```python
veredito, _ = abre_por_veredito(
    caminho, id_veredito=VEREDITO
)
return html.unescape(veredito)
```

## RED e mutantes

Motivos previstos pelo código. Execução [nao verificado].

| RED | Falha prevista na BASE | Mutante |
|---|---|---|
| R1 :122 | Dublê entrega DOM e permanece vivo até o prazo | Remover `process.exit(0)` ou limpeza final do grupo |
| R2 :126 | Retorna INICIO | Remover a guarda `data-smoke-pendente` |
| R3 :130 | Retorna None sem diagnóstico de prazo | Remover a exigência `ultima.pronto` |
| R4 :134 | Retorna None após saída 7 | Remover listener `exit` |
| R5 :140 | Retorna OK | Substituir o veredito recebido por OK |
| R6 :145 | Perde erro posterior | Publicar imediatamente, suprimindo a janela de console |
| R7 :152 | Retorna None sem diagnóstico de prazo | Remover a guarda `navegou` |
| R8 :161 | Navegador real envolvido pelo dublê de encerramento atinge prazo | Restaurar abertura por `--dump-dom` |

Referência dos oito testes: [test_smoke_veredito_encerra.py](/home/ronald/wt-codex-smoke-navegador-nao-fecha-005005/app/core/tests/test_smoke_veredito_encerra.py:122). [nao verificado]

O selo exige também o recolhimento final pelo mesmo callback do prazo. Mutante: apagar a chamada final de `encerra_grupo()`. (`test_selo_smoke_processo.py:2238`)

## Entrega à sessão

- AST dos quatro arquivos Python conferido.
- `git diff --check` passou. [nao verificado]
- `find . -name __pycache__` vazio.
- Sintaxe JS [nao verificado], pois Node está indisponível no ambiente.
- RED, mutantes, suíte, navegador real e medições nas duas pistas [nao verificado]. [nao verificado]

A sessão deve medir chegada do sinal terminal, equivalência dos vereditos, duração, pedidos pendentes e recolhimento de processos nas duas máquinas.

**Except/fallback novos no diff: 0.** Há um `suppress(ProcessLookupError)` exclusivamente no teardown do dublê (`test_smoke_veredito_encerra.py:102-120`).

## 27/12 01:06 · sessao 78a71165ce32 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir custo com o verificador | onde: app/chamados/juizes.py:1203

Construção do lote 1 nos cinco arquivos autorizados. Validação sintática por AST concluída. REDs, mutantes e suite [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação | RED |
|---|---|---|
| 1.1 | Apresentador comum em `app/chamados/services/resolver_caso.py:143` | 1.1, 1.7 |
| 1.2 | Âncora, pergunta padrão e presença de batida pelo juiz em `app/chamados/services/resolver_caso.py:57`, `:350` | 1.2, 1.3 |
| 1.3 | Pertencimento de GPS e ausência em `app/chamados/services/resolver_caso.py:122`, `:135` | 1.4, 1.5, 1.6 |
| 1.4 | HE utiliza o apresentador comum com os minutos do calendário em `app/chamados/services/resolver_he.py:70` | 1.7 |
| 1.5 | Seleção comum do fato e competência em `app/chamados/juizes.py:2663`, `:2669`, `:2718` | 1.8, 1.9 |
| 1.6 | Chegou e viu da pergunta selecionada em `app/chamados/services/resolver_caso.py:390`, `app/chamados/services/pergunta_no_aparelho.py:59` | 1.10, 1.11 |
| 1.7 | Carga coletiva em `app/chamados/services/resolver_caso.py:358`, com o limite de custo abaixo | Custo e só leitura |

## Contrato para o lote 2

- `enriquecer_casos(casos, *, agora, dias)` devolve os casos na mesma ordem, acrescentando `frase`, `competencia` e `no_aparelho`. `dias` recebe o mapa original de `dias_do_fato`. Na HE, fornecer `competencia_he=(mes, ano)`. `app/chamados/services/resolver_caso.py:358`
- `competencias_dos_chamados(chamados, *, agora, dias=None, vivas=None, ausencias=None)` devolve o mapa por PK com `CompetenciaDoChamado` ou `None`. `app/chamados/juizes.py:2718`

## Custo

Contas previstas pelos testes em `app/chamados/tests/test_resolver_lista_autoridades.py:224`, `:246`, `:293`.

| Massa | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Batida, mesma empresa e competência | C + 1 | C + 1 |
| Motivos misturados, duas empresas e competências | C + 1 | C + 6 |
| HE | 0 | 0 |

C representa as consultas comuns do cenário de batida. Total absoluto e execução [nao verificado].

**Achado de custo:** a carga C6 percorre as competências da janela por empresa. No cenário misto, são quatro consultas K7 contra uma no caso isolado, além das duas cargas de GPS e ausência. `app/chamados/juizes.py:1203`, `app/chamados/services/tarefa_do_dia.py:599`

Perguntas legadas sem dia conservam a leitura avulsa do C6, com potencial de crescimento por pergunta. A carga existente de testemunhas pressupõe dia datado no ramo de hora. Frequência desse cenário em produção [nao verificado]. `app/chamados/juizes.py:2706`, `app/chamados/services/carga_pergunta_viva.py:126`

## REDs e mutantes

Todos em `app/chamados/tests/test_resolver_lista_autoridades.py`. As montagens utilizam abertura, emissão e gaveta pela rota. O motivo de RED na BASE é a ausência do enriquecedor e das autoridades coletivas requeridas. Falhas efetivas e mortes dos mutantes [nao verificado].

| RED | Linha | Mutante a conferir |
|---|---:|---|
| 1.1 | 58 | Contar existência de célula como batida. |
| 1.2 | 66 | Usar dia civil ou incluir retratadas. |
| 1.3 | 87 | Agrupar pelo container ou ignorar precedência do dia. |
| 1.4 | 98 | Suprimir complemento de GPS ou aceitar batida alheia. |
| 1.5 | 109 | Retirar guarda de dono ou raiz, ou preencher o intervalo inteiro do documento. |
| 1.6 | 125 | Identificar exceção somente pelo módulo ou pela ausência de GLPI. |
| 1.7 | 152, 293 | Restaurar formatador independente ou desconsiderar minutos do calendário e competência do recorte. |
| 1.8 | 160 | Derivar competência pelo booleano pago ou julgar perguntas que não mudam esse booleano. |
| 1.9 | 171 | Usar âncora visual, pergunta morta ou mês civil no C14. |
| 1.10 | 191 | Mostrar qualquer pergunta pendente ou a chegada mais recente. |
| 1.11 | 205 | Converter falha de leitura em ausência de registro. |
| Custo | 224, 246 | Executar C14 singular ou carregar batidas individualmente dentro do laço. |

**Entrega para conferência:** cura e REDs escritos. O requisito de custo estritamente fixo permanece com o achado acima.

## 27/12 01:05 · sessao 3e0c5074e210 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir o estoque alcancavel da D3 | onde: CLAUDE.md:263

**A D3 continua faltando na main.** O terminal validado por `fato_ocupado` sem lastro permanece fora da correção, inclusive pela supervisão. O Vigia o contabiliza. Há prova do defeito no código, mas o volume atual é [nao verificado]. `app/chamados/juizes.py:1962`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434`.

## 1. O que a main faz hoje

### Conferência de cada trecho de x_2

| Trecho guardado | Situação na main |
|---|---|
| `motivo_fora_da_reabertura_de_fato_ocupado` | Não existe mais. A classificação de alcance da D3 ficou por construir. `app/chamados/juizes.py:1962` |
| `perguntas_corrigiveis` | Existe sem `pela_supervisao`. Seleciona respondidas com texto, exclui desligamento e aplica `pergunta_sem_lastro_ou_viva`. `app/chamados/juizes.py:1694`, `:1962` |
| `corrigiveis_sob_a_trava` | Existe, relê a disputa sob a trava e chama o seletor comum. `app/chamados/services/acoes_disputa.py:112` |
| `respostas_que_o_reabrir_apaga` | Existe, usa o mesmo seletor e memoriza a contagem por disputa durante a renderização. `app/chamados/templatetags/chamados_tags.py:252` |
| `fatos_ocupados_sem_lastro` | Existe. Devolve `False`, `None`, `outros` e `total`. Exclui a âncora `data_hora`. Faltam os motivos de alcance da D3. `app/chamados/services/vigia_fio.py:871` |
| `competencia_do_dia_entregue` | Existe e compõe `janela_atual` com K6. Responde `None` quando falta dia e aceita memo por competência. `app/chamados/services/vigia_fio.py:839` |
| `vigiar_fio_morto` | Imprime o estoque como informativo, expressamente remetendo a reabertura à D3. Não alarma. `app/chamados/management/commands/vigiar_fio_morto.py:236` |

Os testes também refletem a redução de escopo. [nao verificado]

| Arquivo de teste de x_2 | Contrato atual | [nao verificado]
|---|---|
| `test_a27_recusa_com_dono.py` | Mede o estoque independentemente da possibilidade de reabertura. `app/chamados/tests/test_a27_recusa_com_dono.py:603` |
| `test_saida_noturna_c45_sem_banco.py` | Preserva o terminal nas duas portas e permite corrigir resposta normal em competência entregue. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434`, `:458` |
| `test_e4a2_c5_memoria.py` | Espera a linha informativa do Vigia, sem os novos baldes. `app/chamados/tests/test_e4a2_c5_memoria.py:129`, `:157` |
| `test_ui_resposta_diz_o_que_e.py` | As duas cascas chamam o seletor sem argumento de supervisão. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:257` |
| `test_fio_mudo_placar.py` | Estoque informativo, sem esperado zero. `app/core/tests/test_fio_mudo_placar.py:34`, `:282` |

### Quem consegue reabrir hoje

| | Colaborador | Supervisão |
|---|---|---|
| Resposta normal corrigível | Sim, até duas solicitações. | Sim, sem esse limite. |
| Terminal materializado e validado por `fato_ocupado`, sem lastro | Não. | Não. |
| Seletor | `perguntas_corrigiveis` | O mesmo `perguntas_corrigiveis` |

`app/chamados/models.py:2700`, `:2730`, `app/chamados/views.py:1489`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434`.

- **Colaborador:** usa `reabrir_por_colab`, pela porta HTML ou API. Pode ver o terminal como “Encerrado — ja havia batida registrada”. O botão de solicitar correção pode aparecer mesmo sem resposta efetivamente corrigível. Nesse caso, a porta devolve “Nenhuma resposta para corrigir”, preservando o contador. `app/chamados/urls.py:22`, `app/api/urls.py:94`, `app/templates/chamados/partials/_card_atendimento.html:79`, `app/chamados/models.py:2768`, `app/chamados/views.py:1483`.
- **Supervisão:** usa o POST `reabrir_disputa_supervisao`, pelo modal ou detalhe. Vê a resposta validada e a contagem de respostas que serão apagadas. O terminal isolado anuncia zero. O POST reconfere a quantidade sob trava e preserva o terminal. `app/chamados/urls.py:23`, `app/templates/chamados/partials/modal_fio.html:209`, `:412`, `app/templates/chamados/detalhe_local.html:322`, `app/chamados/views.py:1545`.

**Brecha adicional:** um terminal anômalo materializado, com resposta composta e sem validação composta, pode entrar pelo seletor comum das duas portas. O C6 julga o degrau da resposta antes das vias de identidade. Sua incidência em produção é [nao verificado]. `app/chamados/juizes.py:1599`, `:1619`.

### O que já foi curado

- A própria SAIDA-NOTURNA, em D1+D2, cercou a produção de novos terminais de marco por `fato_ocupado` sem luz confirmada. A âncora mantém tratamento próprio. `app/chamados/models.py:3837`, `:3902`.
- A K1 da ORDEM-CADASTRO-CELULA trouxe o juiz `competencia_ja_paga`, que considera TXT vigente e pagamento externo. Seus leitores de cobrança já existem. O seletor de reabertura continua sem esse juiz. `app/folha/services/competencia_paga.py:23`, `app/chamados/services/cobranca_folha.py:78`, `app/chamados/juizes.py:1962`.

## 2. ENTRADA-DE-OBRA — PARADA 3

**(1) Já faz ou é produção?**

É um defeito estrutural de alcance. A supervisão não consegue devolver à correção o terminal validado sem lastro. Validar, Corrigir e Rejeitar também esbarram na validação existente. `app/chamados/services/validacao.py:780`, `:1031`, `app/chamados/services/acoes_disputa.py:344`.

**(2) Quanto afeta?**

Colaboradores, dias, perguntas alcançáveis e minutos por competência [nao verificado].

Os casos históricos do BACKLOG identificam a origem do defeito. Os números dos testes são de fixtures. Nenhum deles mede o estoque atual pela função real. `app/docs/BACKLOG.md:2651`, `app/chamados/tests/test_a27_recusa_com_dono.py:603`.

Menor sonda de leitura:

1. Chamar `fatos_ocupados_sem_lastro(empresas=None)`. Saída: PKs por luz e total. `app/chamados/services/vigia_fio.py:871`.
2. Carregar esses PKs com disputa, colaborador, empresa, célula e decisões. Consultar `perguntas_corrigiveis`, `dia_da_pergunta_trancado`, `q_respondida_com_texto` e `pergunta_respondida(DecisaoPergunta.composta(p))`. Saída: alcance atual e motivos de exclusão. `app/chamados/juizes.py:1092`, `:1745`, `:1777`, `:1962`.
3. Para cada dia conhecido, chamar `janela_atual(dia, empresa)` e `competencias_ja_pagas(triplas, fontes=True)`. Saída: competência aberta, TXT vigente ou pagamento externo. Agrupar por causa, empresa, competência, colaboradores distintos e dias. Conferir o universo inteiro e a competência anterior. `app/ponto/janelas.py:72`, `app/folha/services/competencia_paga.py:30`, `CLAUDE.md:263`.
4. Para investigar dinheiro já exportado, usar os colaboradores encontrados como entrada de `recalcular_fechamento_mes`, com `somente_leitura=True`, `retornar_objeto=True` e `calcular_devido=True`. Comparar devido, gravado e TXT vigente. A atribuição de eventual diferença à D3 exige prova própria. `app/ponto/services/fechamento.py:654`, `app/folha/services/vigia_txt.py:120`.

**(3) Cabe em saída existente?**

- Competência entregue ou paga fora — lista textual ao DP. `app/docs/CORTES.md:798`.
- Competência aberta — lista ao admin e tratamento pela porta existente quando alcançável. `app/docs/CORTES.md:798`, `app/colaboradores/services/calendario.py:93`.
- Para devolver especificamente o terminal validado à correção, o aviso do Vigia é insuficiente e a porta atual não o alcança. `app/chamados/management/commands/vigiar_fio_morto.py:236`, `app/chamados/juizes.py:1962`.

Abaixo de dez colaboradores e sem dinheiro errado já exportado, vale a saída simples prevista na ENTRADA-DE-OBRA. `CLAUDE.md:268`.

**(4) Cruza arquivo ou juiz de obra viva?**

| Obra | Cruzamento |
|---|---|
| CENTRAL-DE-ACAO-GAVETA | Compartilha `acoes_disputa.py`. Seu escopo atual trata Validar, Corrigir e Recusar. Reabrir pertence ao Mais posterior. `app/docs/CORTES.md:2063`, `:2074` |
| CENTRAL-DE-ACAO-LISTA | Compartilha `juizes.py`, pelo leitor `competencia_do_chamado`. `app/docs/CORTES.md:2139`, `:2148` |
| GESTAO-DE-CAMPO-PAGINA-UNICA | Trabalha as contas e portas de `estrutura.py`. `app/docs/CORTES.md:2219` |
| FOLHA-GESTAO-ETAPA-2 | Trabalha apresentação e portas existentes da folha. `app/docs/CORTES.md:2214` |
| EC141-JORNADA-42H-1012-1110 | Trabalha carga semanal e cadastro de escala. `app/docs/CORTES.md:2310` |

Há cruzamento de arquivos com GAVETA e LISTA, exigindo coordenação. Nenhum dos cinco contratos escritos unifica o seletor da D3 ou K10. Os diffs das cópias vivas são [nao verificado].

**(5) Que teto?**

Proposta, caso a medida justifique a abertura: **uma fatia, uma volta de verificador, zero juízes novos**, utilizando a porta e o escritor existentes. Estourado o teto, saída do item (3). `CLAUDE.md:277`, `app/chamados/services/disputa_emissao.py:1801`.

## 3. Competência entregue — grava alguma coisa?

**Sim, quando a pergunta é uma resposta normal corrigível.** Há inclusive teste ORM escrito para as duas portas em competência entregue. `app/chamados/tests/test_saida_noturna_c56_ancora.py:149`.

O caminho de escrita é:

1. Colaborador ou supervisão chama `reabrir_para_correcao`. `app/chamados/models.py:2807`, `app/chamados/views.py:1553`.
2. Grava `DecisaoPergunta` de reabertura com a foto da resposta anterior. `app/chamados/services/disputa_emissao.py:1871`.
3. Limpa resposta, validação e carimbo da pergunta. `app/chamados/services/disputa_emissao.py:1890`, `app/chamados/models.py:4095`.
4. Acorda a célula e pode emitir `EventoCelula`, sem pedido explícito de recálculo financeiro. `app/chamados/models.py:4042`, `app/ponto/portas/celula.py:1726`, `app/chamados/reconciliador.py:1699`.

**Gravidade:** a reabertura altera estado persistente e trilha. O escritor não altera diretamente Batida, TXT ou FechamentoMensal. Consequência financeira efetiva [nao verificado]. `app/chamados/services/disputa_emissao.py:1858`, `:1892`.

Para o terminal validado da D3, a main atualmente impede essa escrita pelo seletor comum. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:442`.

## 4. Pergunta de lei

Leis candidatas lidas:

- **L-001 a L-004, L-007, L-020 e L-061:** autoridade única, medida real, trilha e confirmação do fato. `app/docs/LEIS.md:59`, `:65`, `:71`, `:97`.
- **L-099 e L-130:** responsabilidade pelo defeito e integridade da resposta e da sua reabertura. `app/docs/LEIS.md:124`, `:153`.
- **L-050, L-092, L-113 e seu complemento:** alcance da correção, gravado, guarda e competência exportada. `app/docs/LEIS.md:93`, `:127`, `:160`.
- **CORTE-RESSUSCITAR-TEM-DONO:** pergunta ressuscitada em competência aberta tem dono admin. Entregue ou paga fora vai à lista do DP. `app/docs/CORTES.md:798`.
- **FIO-EXPORTADA-X-O44 e GERAR-TXT-NAO-FECHA-2112-1140:** o TXT não impede genericamente a correção administrativa do dia. `app/docs/CORTES.md:677`, `:1068`.
- **CORTE do juiz K10 e redução da K1:** pagamento é julgado pela autoridade única, incluindo pagamento externo. `app/docs/CORTES.md:769`, `:1558`, `app/docs/LEIS.md:647`.
- **SAIDA-NOTURNA-D3-COMPETENCIA-PAGA:** determina que a D3 leia o juiz de competência paga. `app/docs/BACKLOG.md:3367`.

**Perguntas de lei novas: zero, no recorte declarado da D3.** Adoto o corte de dono da pergunta ressuscitada para a devolução do terminal sem lastro, preservando a lei geral de correção administrativa do dia. A distinção importa porque o POST de reabertura devolve perguntas ao colaborador. `app/docs/CORTES.md:798`, `:1068`, `app/chamados/views.py:1576`.

## 5. Destino

**NAO ABRE agora.** Falta a medida exigida pela pergunta (2). Usar o Vigia existente para produzir a lista de alcance e, com o resultado, decidir pela saída simples ou pela fatia. `CLAUDE.md:263`, `:273`.

Se a medida justificar a construção, **refazer o patch 129db3b1b**, aproveitando seu desenho:

- Consultar K10 pelo dia da pergunta, preservando K6 nos seus leitores atuais. `app/docs/BACKLOG.md:3367`, `app/folha/services/competencia_paga.py:23`.
- Preservar a âncora e a exclusão de desligamento da main. Tratar explicitamente a via terminal antes do ramo comum. `app/chamados/juizes.py:1962`, `app/chamados/services/vigia_fio.py:871`.
- Serializar a conferência de pagamento e a escrita com a ordem Empresa antes de Colaborador. `app/folha/export.py:601`, `app/folha/services/competencia_paga.py:101`.
- Fazer seletor, contagem da tela, POST e Vigia concordarem sobre o mesmo universo. `app/chamados/services/acoes_disputa.py:112`, `app/chamados/templatetags/chamados_tags.py:252`.

**Linha proposta para o BACKLOG** (`app/docs/BACKLOG.md:3367`):

> 27/12 ENTRADA-DE-OBRA: NAO ABRE AGORA — D3 falta na main; medir estoque alcancavel por C6/K10, colabs/dias/minutos por comp; paga em lista DP; se medida justificar, refazer 129db3b1b, teto 1 fatia e 1 volta, zero juiz novo; coordenar GAVETA/LISTA; lei 0.

## 27/12 01:04 · sessao 894aa54ad1b8 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: achado | proximo: medir comp 12 e encaminhar casos ao DP e à V3 | onde: CLAUDE.md:263

## 1. O escopo ainda vale?

**O defeito permanece. O escopo de 17/12 precisa ser atualizado.** A INTERVALO encerrou, mas o cadastro de tolerância continua sem leitor financeiro. `app/docs/BACKLOG.md:2962`, `app/core/regua_cct.py:74`

| Sítio | Situação na árvore de hoje |
|---|---|
| Motor | Pontualidade de `:2259` para `:2394-2396`. HE de `:3156`, `:3436`, `:3464` e `:3706` para `:3294`, `:3574`, `:3602` e `:3856`. Todos continuam fixos. `app/ponto/motor_calculo_v2.py` |
| V3 | Empresta `MotorBase.aplicar_tolerancia` em `app/ponto/calculador/regras.py:115` e chama em `app/ponto/calculador/regras.py:289`. HE fixa em `app/ponto/calculador/periodo.py:416` e `app/ponto/calculador/regras.py:901`. |
| Régua CCT | Lê os dois campos em `app/core/regua_cct.py:374`, declara ambos sem efeito em `app/core/regua_cct.py:74` e os omite da fábrica em `app/core/regua_cct.py:458`. |
| Grade | Comparação fixa permanece em `app/escala/utils.py:307`, `app/escala/utils.py:689` e `app/escala/services/leitor_celula.py:122`. |
| Defesa | A volta do intervalo continua julgada com 10 minutos em `app/escala/regua_defesa.py:485-490`. |
| Calendário | O segundo corte de HE permanece em `app/colaboradores/services/calendario.py:73`. O consumidor passou de `:781` para `:881`. |
| Frase | Continua usando a constante do motor em `app/chamados/rotulos.py:133-135`. |
| Lote | Envelope fixo em `app/chamados/services/validacao.py:1311-1314`. A decisão passou de `:1316` para `:1385`. |

### O que mudou depois de 17/12

- A pausa fixa pré-assinalada ganhou tratamento financeiro próprio. `app/ponto/motor_calculo_v2.py:2157-2220`
- O dia da jornada passou a ser entregue explicitamente ao cálculo ordinário do período. `app/ponto/motor_calculo_v2.py:2877-2878`
- O teto da pausa batida passou a deduzir a duração cadastrada nos dias elegíveis. A V3 recebe essa decisão do motor. `app/ponto/motor_calculo_v2.py:1155`, `app/ponto/motor_calculo_v2.py:1410`, `app/ponto/calculador/alimentacao.py:329-337`
- O corte de 21/12 reafirmou o perdão de até 10 minutos de supressão intrajornada. Portanto, o gabarito antigo do RED 6, pausa de 50 contra 60 → intra de 10, foi superado. `app/docs/CORTES.md:1084`
- Nasceu uma caracterização explícita do defeito vizinho: 6 + 5 minutos são perdoados pelo motor atual. `app/ponto/tests/test_teto_pausa_batida.py:329-331`

**REDs de x₂:** 1, 2, 3 e 13 continuam pertinentes. O 4 precisa respeitar a janela de HE. O 5 depende do papel confirmado pelo juiz. O 6 fica como controle da INTERVALO, com o gabarito atualizado. `app/docs/RELATO.md:15229`, `app/docs/CORTES.md:1084`, `app/ponto/motor_calculo_v2.py:2394`, `app/ponto/motor_calculo_v2.py:3602`

A presença do teste histórico `test_par_pelo_turno_p31.py` na árvore atual está [nao verificado]. Sua referência permanece em `app/docs/BACKLOG.md:1867`.

## 2. ENTRADA-DE-OBRA — PARADA 3

**(1) O sistema erra para a classe? Sim.**

Há dois limites cadastrados, enquanto o motor aplica 10 por ponta para pontualidade e 10 para HE diária. A constante de conformidade diária de 20 segue órfã. `app/core/models.py:59-62`, `app/ponto/motor_calculo_v2.py:51-61`, `app/ponto/tests/test_f0_conformidade.py:175-210`

Em 25/10 ficou registrada a existência de dois sindicatos com cadastro 5/10, com vigências abrangendo as competências 09, 10 e 11. Em 07/12 foi registrado outro cadastro 5/10. O universo efetivamente utilizado na competência 12 está [nao verificado]. `app/docs/RELATO-ARQUIVO.md:49488`, `app/docs/PROMPTS.md:3636`

**(2) Quanto afeta?**

| Registro | O que permite afirmar |
|---|---|
| Comp. 11, 17/12, 14h35 | Aval destina 4 a 8 colaboradores, de 2 a 8 minutos, à lista do DP. A matriz nominal de 14/12 e sua medição pela função real estão [nao verificado]. `app/docs/CORTES.md:877`, `app/docs/BACKLOG.md:3408`, `app/docs/RELATO.md:11951` |
| Comp. 11, 11/12, 01h47 | `diff_frota.medir`, 611 de 622 comparados, deriva zero em atraso, antecipada, HE e falta contra o gravado. Era DIFF pré-cura. `app/docs/RELATO.md:818`, `app/docs/RELATO.md:7744` |
| Comp. 12, 22/12, d45c06645 | Medição do teto da pausa: 9 pessoas, 8069 de 2.267 para 813 minutos, 56 dias alterados. `app/docs/BACKLOG.md:2962`, `x_4_o_teto_da_pausa_que_subiu.txt:1` |

O impacto da **ligação ao cadastro após d45c06645** está [nao verificado]. O teto novo altera o resultado financeiro sobre o qual a tolerância incide. `app/ponto/motor_calculo_v2.py:1383-1410`

A menor sonda proposta usa o mesmo universo, fotografia e instante, em duas árvores pós-teto, base e candidata.

```python
recalcular_fechamento_mes(
    12, 2026,
    empresa_id=empresa_id,
    colaborador_ids=ids,
    somente_leitura=True,
    lavrar_dias_pagos=False,
    calcular_devido=True,
    retornar_objeto=True,
    propagar_falha=True,
    agora=instante_fixo,
)
```

- Universo por `universo_da_competencia(12, 2026, empresa_id)` e janela por `janela_fechamento`. `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`
- Porta real do cálculo e opções de leitura. `app/ponto/services/fechamento.py:654-683`, `app/ponto/services/fechamento.py:755`
- Captura diária em memória por `particionar_ft`, preservando seu resultado. `app/ponto/services/fechamento.py:1242-1244`
- Saída proposta: `colNN, empresa, dia, fonte_regua, marca_min, dia_min, rubrica, base_min, candidata_min, delta_min, estado`. Usar `eventos_do_fechamento_da_competencia` para conferir os totais de 8069 e HE por pessoa. `app/folha/export.py:388-478`

Contar pessoas e dias distintos afetados, com filtro causal conferido no universo inteiro e na competência anterior. `CLAUDE.md:263-269`

Resultado da sonda e existência de candidata atualizada [nao verificado].

**(3) Cabe em saída existente? Sim.**

- Lista ao DP da comp. 11, conforme o aval. `app/docs/CORTES.md:877`
- Validação de cadastro para impedir configuração enganosa, pela porta `full_clean`. O formulário já contém aviso de falta de efeito. A validação sozinha não corrige os cálculos divergentes. `app/core/models.py:81-84`, `app/core/views_config.py:315-324`, `app/templates/core/config/sindicato_form.html:62-69`
- Casos 1, 2, 3 e 13 na V3-BATERIA-DE-CASOS-PELA-REGRA, cuja raia admite arquivos novos de teste. `app/docs/BACKLOG.md:1781`

**(4) Depende de juiz em obra viva? Sim, para a ligação completa.**

A DIA-DA-BATIDA-JUIZ-UNICO permanece viva e tem contrato de cura do juiz do turno anterior ao motor. O desenho de x₂ consome justamente dia e papéis confirmados. Deve integrar a dona caso seja retomado. `app/docs/BACKLOG.md:1946`, `app/docs/CORTES.md:2086`, `CLAUDE.md:273-276`

**(5) Que teto?**

Teto de construção vigente [nao verificado]. Sem teto contratado, não abre. Proponho, para a saída reduzida, uma medição de alcance e um lote de casos na V3, com zero voltas de alteração do motor. `CLAUDE.md:277-283`

## 3. O que exige a palavra do Ronald

Sítios atuais de `app/ponto/motor_calculo_v2.py` que a ligação completa teria de alcançar:

| Finalidade | Linhas |
|---|---|
| Constantes, construtor e fábrica | `:51`, `:60-61`, `:851`, `:4078`, `:4158` |
| Julgamento por marca e conjunto diário | `:2339`, `:2394-2396`, `:2400`, `:2605`, `:3506` |
| Dia confirmado e crédito de turno aberto | `:1045-1061`, `:2795-2798`, `:2877-2878`, `:2973` |
| Fechamentos anteriores ao teto | `:3147`, `:3618`, `:3952` |
| HE diária, semanal e avulsa | `:3294`, `:3574`, `:3602`, `:3719`, `:3856` |
| Entradas da pontualidade comum | `:3741`, `:4006` |

Existe aval histórico de 07/12 para os consumidores das tolerâncias, ampliado em 10/12 dentro dos invariantes da obra. A delimitação atual precisa respeitar esses avais e a dependência do juiz. `app/docs/PROMPTS.md:3636`, `app/docs/PROMPTS.md:3700`, `CLAUDE.md:123`

O aval do teto de 22/12 é específico da pausa batida. `app/docs/CORTES.md:1093-1098`

**Lista ao DP, validação cadastral, aviso e inclusão de casos na V3 dispensam alterações no motor.** `CLAUDE.md:270-272`, `app/docs/BACKLOG.md:1781`

## 4. Pergunta de lei

Candidatas lidas:

| Lei ou corte | Resposta |
|---|---|
| CLT art. 58 §1 e Súm. 366 | 5 por marca, 10 no dia, integralidade ao ultrapassar o limite. `app/docs/CORTES.md:728`, `app/docs/RELATO.md:7336` |
| CCT PR000251/2026, cláusula 37 | 10/20 no regime abrangido pela cláusula. `app/docs/LEIS.md:819` |
| L-001, L-002, L-003, L-004, L-006 | Autoridade, testemunha, função real, aval literal e cadastro com leitor. `app/docs/LEIS.md:59-64` |
| L-084, L-085, L-093 | Marco válido, dia da jornada e teto do desconto. `app/docs/LEIS.md:113`, `app/docs/LEIS.md:118-119` |
| L-097 | Janela e autorização de HE. `app/docs/LEIS.md:117` |
| L-031, L-032, L-131 | Valoração e lançamento da pausa. `app/docs/LEIS.md:80-82`, `app/docs/LEIS.md:154` |
| L-099, L-110, L-114, L-117 | Dono, gabarito, casos e autoridade para lei nova. `app/docs/LEIS.md:124`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `app/docs/LEIS.md:140` |
| REAPONTA-SEM-PAR | Ligação ao cadastro e lista ao DP da comp. 11. `app/docs/CORTES.md:877` |

**Perguntas de lei abertas: zero**, para o escopo dos dois campos. A terceira tolerância, por turno, constitui outra fatia já identificada. `app/docs/BACKLOG.md:1867`, `app/docs/PROMPTS.md:3636`

## 5. Destino

**NÃO ABRE como obra independente.** Falta medida atual pela função real, existe dependência de juiz em obra viva e falta teto contratado. `CLAUDE.md:263-283`

**Linha proposta para o BACKLOG** — `app/docs/BACKLOG.md:1867`

> TOLERANCIA-SEM-LEITOR | NAO ABRE (ENTRADA 2-5): INTERVALO encerrada; medir comp 12 pós-teto; comp 11 lista DP; aviso/validacao Sindicato e casos V3; ligação ao juiz como fatia da DIA, motor sujeito a ! e teto.

Leitura somente. Três janelas do motor excederam ligeiramente o limite solicitado de aproximadamente 120 linhas (`app/ponto/motor_calculo_v2.py:2480`, `app/ponto/motor_calculo_v2.py:2760`, `app/ponto/motor_calculo_v2.py:3179`). Nenhuma sonda ou teste foi executado.

## 27/12 01:03 · sessao 499d6d4d3bec · - · - · origem=Ronald (tmux)

**Entrada da D3**

- (1) A decisão é estrutural se a reabertura de terminal sem lastro continuar inacessível à supervisão. A origem deve ser o seletor existente, nos termos da L-001 e L-002. `app/chamados/juizes.py:1962`, `app/docs/LEIS.md:59-60`.
- (2) Impacto atual da D3 [nao verificado]. A medida de 117 cartões de 68 pessoas de 23/12 pertence à REABERTURA-QUE-A-PORTA-RECUSA. Os seis reenvios em 30 dias medidos em 25/12 abrangem outra população. `app/docs/BACKLOG.md:2254`, `app/docs/CORTES.md:2039`, `CLAUDE.md:263-269`.
- (3) Lista ao DP é a saída escrita para perguntas ressuscitadas em competência entregue ou paga fora. A cobrança existente serve à pergunta pendente. `app/docs/CORTES.md:798`, `app/docs/BACKLOG.md:3348`.
- (4) GAVETA compartilha `acoes_disputa.py`, mas trabalha validar, corrigir e recusar. LISTA compartilha `juizes.py`, mas lê `competencia_do_chamado`. O reenvio/reabertura pertence ao Mais, registrado para etapa posterior. CAMPO trabalha `estrutura.py`, FOLHA-ETAPA-2 trabalha apresentação e portas do TXT existentes, EC141 trabalha carga semanal e cadastro de escala. Nenhuma unifica o seletor da D3 no escopo declarado. Diffs efetivos das cópias vivas [nao verificado]. `app/docs/CORTES.md:2042`, `:2063`, `:2066`, `:2074`, `:2139`, `:2148`, `:2214`, `:2219`, `:2310-2311`.
- (5) Proposta de teto se a medida justificar abertura: uma fatia e uma volta. Se faltar medida ou teto contratual, a entrada não abre. `CLAUDE.md:263-283`.

**Leis candidatas**

- L-001/002/003/004, L-007, L-020, L-060/061, L-099 e L-130 estabelecem origem, autoridade, medida, escopo, trilha, lâmpada, responsabilidade estrutural e integridade da resposta. `app/docs/LEIS.md:59-65`, `:71`, `:96-97`, `:124`, `:153`.
- L-050, L-092, L-113 e seu complemento orientam a edição de exportada, o gravado e a guarda. `app/docs/LEIS.md:93`, `:127`, `:160-161`.
- O44 autoriza toque humano em dia exportado. REABRIR-NAO-DESTROI preserva resposta anterior. REABRIR-QUESTIONARIO-DESTRUTIVO distingue cobrança de correção. `app/docs/BACKLOG.md:1519`, `:1262`, `:3348`.
- CORTE-RESSUSCITAR-TEM-DONO direciona ressuscitada paga ao DP, e aberta ao admin. A função de ressuscitação automática trabalha perguntas sem resposta, distintas das respondidas que a D3 pretende reabrir. `app/docs/CORTES.md:796-798`, `app/chamados/models.py:1569-1608`.
- GERAR-TXT-NAO-FECHA permite ato administrativo em dia com TXT vigente e sem tranca, preservadas a guarda e o holerite publicado. O corte não cita expressamente a reabertura de terminal sem lastro. `app/docs/CORTES.md:1068-1077`.

**Pergunta de lei residual:** o ato manual da supervisão que reabre uma pergunta respondida, terminal por fato ocupado sem lastro, pode ocorrer após a entrega/pagamento ou deve ir exclusivamente à lista DP? As duas últimas regras citadas tratam de situações diferentes, e a aplicação inequívoca de uma delas à D3 [nao verificado]. Pela PARADA 3, a pergunta deve ser acompanhada da medida específica antes de subir. `CLAUDE.md:197-206`.

O patch guardado precisaria ser revisto, pois K10 distingue TXT vigente e pagamento fora do sistema, enquanto o patch lê apenas K6. `app/folha/services/competencia_paga.py:23-63`, `app/docs/BACKLOG.md:3367`.

## 27/12 01:03 · sessao e4535ca2e5eb · - · - · origem=Ronald (tmux)

- A main preserva os terminais antigos validados nas duas portas. O colaborador não consome reabertura e a supervisão anuncia zero, preservando resposta, validação e carimbo. O Vigia continua contando o estoque. `app/chamados/juizes.py:1962-1968`, `:1599-1606`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434-456`.
- Permanece uma exceção possível quando o terminal carimbado tem resposta composta e nenhuma validação composta, pois a resposta é julgada antes das vias de identidade. Incidência real [nao verificado]. `app/chamados/juizes.py:1619-1641`.
- A reabertura normal em competência entregue funciona pelas duas portas e deixa duas decisões de reabertura no teste ORM. `app/chamados/tests/test_saida_noturna_c56_ancora.py:111-122`, `:149-191`.
- O escritor grava histórico, limpa a pergunta e emite eventos da célula. Não há escrita direta de batida, TXT ou fechamento nessa porta. O evento é emitido sem pedido financeiro explícito. `app/chamados/services/disputa_emissao.py:1834-1858`, `:1871-1892`, `app/chamados/models.py:4017-4063`, `:4095-4106`, `app/ponto/portas/celula.py:1726-1737`, `app/chamados/reconciliador.py:1698-1718`.
- A saída existente de regularizar não alcança a pergunta terminal carimbada, e Validar, Corrigir e Rejeitar recusam quando já validada. O Resolver horário tampouco devolve o terminal. `app/chamados/services/materializacao.py:2445-2458`, `app/chamados/services/validacao.py:780-790`, `:1031-1049`, `app/chamados/services/acoes_disputa.py:344-358`, `app/ponto/services/veredito_celula.py:301-312`.
- D3 merece entrada condicionada à medição do estoque efetivamente alcançável, aproveitando o desenho do patch e refazendo o seletor contra a main atual, preservando a âncora da c56, o desligamento e as respostas normais. `app/chamados/tests/test_saida_noturna_c56_ancora.py:149-191`, `app/chamados/juizes.py:1962-1968`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:458-469`. Nenhuma medida atual do estoque alcançável foi fornecida [nao verificado].

## 27/12 01:03 · sessao 8544160278ac · - · - · origem=Ronald (tmux)

- A D3 ainda falta. O seletor atual tem uma única modalidade e preserva o terminal legado validado em ambas as portas. A supervisão anuncia zero, o POST preserva a pergunta e o Vigia conta o estoque. `app/chamados/juizes.py:1962–1968`, `app/chamados/services/acoes_disputa.py:112–124`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434–456`.
- A reabertura de resposta normal em competência entregue continua possível pelas duas portas. Há foto da resposta, atualização da pergunta e potencial emissão de `EventoCelula`. O evento não solicita recálculo financeiro diretamente. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:458–469`, `app/chamados/services/disputa_emissao.py:1866–1892`, `app/ponto/portas/celula.py:1726–1738`, `app/chamados/reconciliador.py:1699–1719`. Consequência financeira concreta [nao verificado].
- O Vigia atual fornece estoque por luz, excluindo âncoras, e publica medida informativa. Falta a classificação por alcance requerida pela D3. `app/chamados/services/vigia_fio.py:871–893`, `app/chamados/management/commands/vigiar_fio_morto.py:236–240`.
- O volume real atual é [nao verificado]. A menor sonda começa por `fatos_ocupados_sem_lastro(empresas=None)` e cruza seus IDs com os juízes de resposta, tranca e competência paga e o seletor atual.
- Refazer o patch, preservando a proteção da âncora e do desligamento e usando K10, sob a ordem Empresa → Colaborador → Disputa → Chamado. `app/docs/BACKLOG.md:3367`, `app/folha/services/competencia_paga.py:23–61`, `app/folha/export.py:601–617`, `app/chamados/models.py:3238–3248`.

## 27/12 01:03 · sessao 1d2282259438 · - · - · origem=Ronald (tmux)

- O escopo dos consumidores permanece válido. A régua lê os campos e mantém ambos declarados sem efeito no cálculo; `get_motor_cct` injeta somente os outros quatro parâmetros. `app/core/regua_cct.py:45-46,74-89,374,458-477`.
- O aviso já existe nos dois campos do formulário. A validação aceita valores a partir de 5/10. `app/templates/core/config/sindicato_form.html:62-69`, `app/core/models.py:81-84`.
- A V3 mantém tolerância por marca emprestada do motor e HE fixa. `app/ponto/calculador/regras.py:115,289,901`, `app/ponto/calculador/periodo.py:416,514-521`.
- A grade, o leitor, a defesa, a frase, o lote e o calendário continuam presos ao fixo. `app/escala/utils.py:307-312,328`, `app/escala/services/leitor_celula.py:122-123`, `app/escala/regua_defesa.py:485-490`, `app/chamados/rotulos.py:133-135,154,169-170`, `app/chamados/services/validacao.py:1311-1314,1385`, `app/colaboradores/services/calendario.py:73-74,881`.
- Pós-escopo, a V3 recebeu os carimbos da pausa pré-assinalada, duração elegível para o teto e pontas julgadas pelo O73. `app/ponto/calculador/alimentacao.py:150-153,329-337,627-636`, `app/ponto/calculador/regras.py:161-182,235-236,289-302,885-887`, `app/ponto/calculador/periodo.py:634-639,769-782,831-835`.
- A cura da pausa foi parcial. Permanecem caracterizados o desconto de 50 minutos de pausa com intra zero e a duração sem batida com 720 trabalhados e 60 intra. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:256-274,515-522`.
- A regressão vizinha de 6+5 minutos perdoados está explicitamente preservada nos testes novos. A fixture passa por três portas de cálculo e cadastra CCT 10/20, mas usa `get_motor` diretamente. `app/ponto/tests/test_teto_pausa_batida.py:71,137-153,181-185,322-331`. Execução independente [nao verificado].
- O teto diário de conformidade 20 continua com selo de orfandade. `app/ponto/tests/test_f0_conformidade.py:162-210`. A existência atual do antigo teste P31 e do RED isolado 08:09 [nao verificado].
- Há ainda um literal 10 no aviso de batida fora da janela, distinto do cálculo financeiro e anterior a x2 pelo comentário de 19/10. `app/ponto/services/triagem_batida.py:407-437`. O tooltip do HE também contém literal 10. `app/templates/colaboradores/partials/_calendario_grade.html:123`.

## 27/12 01:03 · sessao eb6371ce1d2f · - · - · origem=Ronald (tmux)

**(1)** Há divergência estrutural comprovada. Em 25/10, medição cadastral em produção registrou dois sindicatos com tolerância 5/10, vigentes nas competências 09–11. Em 07/12, Ronald registrou Juliani cadastrada em 5/10. A distribuição efetiva dos sindicatos da competência 12 permanece [nao verificado]. `app/docs/RELATO-ARQUIVO.md:49488`, `app/docs/PROMPTS.md:3636`.

**(2)** Registros históricos:

- 11/12, competência 11, 01:47, `diff_frota.medir`, 611/622 comparados, deriva zero em atraso, antecipada, HE e falta contra o gravado. Medição anterior à cura, portanto insuficiente para quantificar a ligação ao cadastro. `app/docs/RELATO.md:818`, `:7744`.
- 11/12, competências 10/11, consolidação de 33 sondas às 19:32, TOLERANCIA classificada OBRA com 216/218. Função, significado dos números e minutos [nao verificado]. `app/docs/RELATO.md:8354`, `:8358`.
- Competência 11, 4–8 colaboradores de 2–8 min consta como destino decidido no aval de 17/12. A matriz de 14/12 continua explicitamente [nao verificado]. `app/docs/CORTES.md:877`, `app/docs/BACKLOG.md:1867`, `:3408`, `app/docs/RELATO.md:11951`, `:15229`.
- O resultado de d45c06645 do anexo x4 mede o teto da pausa. Impacto da tolerância após esse commit [nao verificado].

**Sonda mínima proposta**: mesma foto, mesmo instante e universo de PKs por empresa (`universo_da_competencia(12,2026,eid)`), base pós-teto e candidata. Chamar `recalcular_fechamento_mes(12,2026,empresa_id=eid,colaborador_ids=ids,somente_leitura=True,lavrar_dias_pagos=False,retornar_objeto=True,calcular_devido=True,propagar_falha=True,agora=fixo)`. Fontes `app/ponto/services/fechamento.py:511`, `:654–683`, `:755–760`, `:1390–1395`, `app/ponto/janelas.py:66`.

Usar `eventos_do_fechamento_da_competencia` para a saída por `colNN`, empresa, rubrica 8069/HE50/HE100/feriado, minutos base, candidata, delta e estado de cobertura. Contar pessoas distintas afetadas. `app/folha/export.py:388`, `:400`, `:452–466`. Para atribuição diária há precedente de captura em memória mediante `particionar_ft`. `app/ponto/management/commands/diff_calculador.py:128–145`, `app/ponto/services/fechamento.py:1242–1244`. A main sozinha fornece a base, conforme `app/docs/RELATO.md:15229`.

## 27/12 01:02 · sessao 00d502ccb3af · - · - · origem=Ronald (tmux)

- **(3)** A saída imediata cabe em lista ao DP, aviso/validação no Sindicato e caso 13 na V3. A validação previne novos cadastros enganosos, mas o erro estrutural na aplicação das tolerâncias permanece. `CLAUDE.md:270`, `app/docs/LEIS.md:64`, `app/docs/BACKLOG.md:1781`, `app/docs/CORTES.md:877`.
- **(4)** Há dependência da DIA-DA-BATIDA-JUIZ-UNICO para o desenho completo, pois o julgamento depende do dia e dos marcos que ela ainda unifica. O contrato de cura do juiz precede o motor e aguarda o TXT da comp. 12. A saída simples dispensa essa dependência. `CLAUDE.md:273`, `app/docs/CORTES.md:2086`, `app/docs/BACKLOG.md:1946`.
- **(5)** Sem teto escrito, não abre. Se a medição futura justificar retomar a construção, deve entrar como fatia da dona, com teto próprio e aval explícito para o motor. `CLAUDE.md:123`, `CLAUDE.md:277`.

**Leis candidatas lidas:** L-001/L-002 (origem/testemunha), L-003 (função real), L-004 (aval literal), L-006 (cadastro com leitor), L-031/032/131 (intervalo), L-084/085 (marcos/dia), L-093 (teto), L-097 (janela), L-099 (dono), L-110/114 (gabarito/bateria), L-117 (lei nova). `app/docs/LEIS.md:59`, `:60`, `:61`, `:62`, `:64`, `:80`, `:82`, `:154`, `:118`, `:119`, `:113`, `:117`, `:124`, `:138`, `:159`, `:140`.

Cortes específicos: CLT 5/10 em `app/docs/CORTES.md:728`; CCT 10/20 fora do 12x36 em `app/docs/LEIS.md:819`; ligação ao cadastro e lista DP da comp. 11 em `app/docs/CORTES.md:877`; tolerância da intra reafirmada em 21/12, revogando o gabarito de pausa 60/50 do escopo antigo, em `app/docs/CORTES.md:1084`; teto da pausa preserva as tolerâncias em `app/docs/CORTES.md:1097`.

**Perguntas de lei abertas no escopo dos dois campos: zero.** A terceira tolerância por turno, sem campo, é outra ampliação. `app/docs/BACKLOG.md:1867`, `app/docs/CORTES.md:877`.

**Destino: NÃO ABRE**, pela ausência de medição atualizada, dependência da DIA e ausência de teto contratado. `CLAUDE.md:263`, `:273`, `:277`.

Linha proposta para o BACKLOG:

`TOLERANCIA-SEM-LEITOR | NAO ABRE (ENTRADA 2-5): INTERVALO encerrada; medir comp 12 pela funcao real; comp 11 lista DP; aviso/validacao Sindicato e caso 13 na V3; juiz do dia pela DIA, motor so com ! e teto.`

## 27/12 00:57 · sessao 46fd55d28be4 · FOLHA-GESTAO-ETAPA-2 · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: abrir os RED da A1 na copia | onde: app/folha/retrato_folha.py:1077

<<<BRIEF
BASE: @H@
COPIA: @W@ (HEAD = BASE, limpa)
PAPEL: construir
OBRA: FOLHA-GESTAO-ETAPA-2, parte A, fatia A1 — Recolher e abrir.
APETITE: uma passada de construtor. Duas voltas depois da primeira leitura do verificador. Bloqueio na segunda encerra.

ARQUIVOS: app/folha/views_gestao.py, app/folha/retrato_folha.py, app/folha/urls.py, app/templates/folha/gestao.html, app/templates/folha/_gestao_lista.html, app/templates/folha/_gestao_parcial.html, app/templates/folha/_gestao_barra.html, app/folha/tests/test_gestao_folha.py, app/folha/tests/test_smoke_gestao_folha.py

CASO-DE-ORIGEM:

- Abro `/folha/gestao/` na competência, vejo os motivos fechados com o número de pessoas, clico em HE, vejo uma linha por pessoa, abro a seta de uma, vejo seus dias e o que falta. Clico no nome e abre a gaveta atual. A1 termina aí. (app/docs/CORTES.md:2214)
- Impacto declarado por Ronald na leitura de 25/12: 581 colaboradores, 0 minutos, nenhuma competência com dinheiro alterado pela parte A. Capacidade pedida de 5.000 pessoas. (app/docs/CORTES.md:2214)
- x_1 manda no produto. x_2, item (3), autoriza construir já em cópia da main, na vaga prevista, preservando a espera de pouso pela GAVETA, LISTA e registro do ESMERIL. A PILHA se junta por cima da FOLHA nos arquivos comuns. Registro de x_2 na árvore [nao verificado]. [nao verificado]
- Rito de mão única, RED antes, verificador, suite inteira pela sessão, mutantes e leitura final por opus. (CLAUDE.md:163, CLAUDE.md:175, app/docs/CORTES.md:2214)

decisoes:

- **D1 — Padrão.** `CQRS com projecoes reconstruiveis`, preservando a `fonte unica`. A Folha continua sendo leitora do retrato publicado. A apresentação recolhida, a paginação e a expansão são operações sobre essa projeção. Juízes novos = 0. (app/docs/GLOSSARIO.md:11, app/docs/GLOSSARIO.md:25, app/docs/LEIS.md:146)

- **D2 — Autoridade dos números.** Toda porta pergunta uma vez a `_recorte_da_barra` da requisição. Reutilizar `recortar`, `ordenar`, `MOTIVOS_DA_GESTAO` e `quadros_da_gestao`. Cabeçalho de motivo e pílula usam a mesma partição e o mesmo número, antes de paginar. Os três baldes continuam iguais aos do Fechamento para empresa, competência e filtro universal. (app/folha/views_retrato.py:132, app/folha/views_retrato.py:233, app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:881, app/folha/retrato_folha.py:1034)

- **D3 — Cura das pílulas.** Em `pilula_de_motivo`, ao construir o estado ligado de motivo inativo partindo de balde que exclui bloqueados, substituir esse `f` por `bloqueado`. O número e o endereço saem do mesmo estado. A pílula ativa conserva a semântica de desligar. Preservar a seleção explícita da URL, inclusive combinações vazias. A mudança fica em `quadros_da_gestao`. Com Entram ou Rescisão escolhido, os motivos continuam disponíveis e sua soma continua igual a Falta resolver quando inexiste seleção de motivo, responsável ou saldo. (app/folha/retrato_folha.py:542, app/folha/retrato_folha.py:899, app/folha/retrato_folha.py:1077)

- **D4 — Estado fechado.** Sem `tipo`, busca ou balde de lista direta, mostrar os cabeçalhos dos motivos aplicáveis, inicialmente recolhidos. Cada cabeçalho apresenta o número da pílula. Motivo zerado continua omitido, salvo o filtro ativo. A seleção de Falta resolver, responsável ou saldo isoladamente conserva esta apresentação agrupada. (app/docs/CORTES.md:2214, app/folha/retrato_folha.py:1066)

- **D5 — Estado motivo aberto.** A expansão de um cabeçalho é apresentação. Usar `aberto` com chave estável já pertencente a `MOTIVOS_DA_GESTAO`, por exemplo `aberto=hora_extra`. Recortar o motivo sobre o recorte corrente com os tipos do mapa e paginar antes de projetar pessoas. Um motivo manual aberto por vez. Recolher remove `aberto`, `pagina` e `pessoa`. Clicar na pílula de motivo continua sendo o filtro real `tipo`, que abre automaticamente a lista. (app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:1034, app/folha/retrato_folha.py:1077)

- **D6 — Estado pessoa fechada ou aberta.** Cada pessoa da página ganha uma linha com nome, posto, escala, responsável, LED e Dias. A escala aparece junto ao posto, consumindo `_escala`, pois a coluna própria está pedida na A2. Preservar o nome como clique independente para `colaboradores:painel_colaborador`, com `mes`, `ano` e permissão `ver_cadastro`. A seta abre apenas os detalhes da pessoa elegível na página. Uma pessoa detalhada por vez. Reutilizar `motivos_diarios`, `rotulo_do_motivo` e `detalhe_do_motivo`. Dia sem dado continua vazio na coluna. Onde não houver pares diários visíveis, mostrar o texto disponível do motivo. Quem entra sem detalhe disponível dispensa seta. (app/folha/views_gestao.py:27, app/folha/views_retrato.py:116, app/folha/retrato_folha.py:91, app/folha/retrato_folha.py:103, app/templates/folha/_gestao_lista.html:9, app/colaboradores/views.py:1144)

- **D7 — Estado página N.** Usar `Paginator(..., 50).get_page(...)`, como a Resolver, sobre as linhas ordenadas. Anterior e próxima mantêm recorte e motivo aberto, fecham o detalhe individual e mudam somente a página. O total pertence ao conjunto inteiro. Com 5.000 pessoas num motivo são 100 páginas, no máximo 50 linhas resumidas por página. (app/chamados/views_resolver.py:96, app/folha/retrato_folha.py:881)

- **D8 — Estados de filtro e busca.** Preservar empresa, mês, ano, `f`, `tipo`, `dono`, `saldo` e o filtro universal. Mudança de recorte reinicia a paginação e remove expansões manuais. Qualquer `tipo` explícito abre a lista paginada do subconjunto efetivamente selecionado, inclusive `tipo=escala` e `tipo=folga`. Com `q` preenchido, abrir diretamente as pessoas encontradas pelo filtro existente, inclusive dos demais baldes quando pertencem ao recorte. Limpar a busca volta à apresentação determinada pelos filtros restantes. Manter o campo de busca e seu foco fora da região substituída. (app/folha/retrato_folha.py:714, app/folha/tests/test_gestao_folha.py:146, app/core/filtro.py:159, app/templates/core/_filtro_campos.html:106, app/templates/core/_filtro_universal.html:5)

- **D9 — Estado período.** `de_data` e `ate_data` continuam parâmetros de contagem de dias. Reiniciar página e detalhe ao alterar a janela. Os pares exibidos respeitam a janela. A pessoa permanece no universo da competência. Com saldo explícito, conservar a combinação vigente entre o saldo recortado e os demais filtros. Sem dias na janela, a coluna fica vazia e o detalhe conserva o texto do motivo. (app/folha/views_retrato.py:223, app/folha/retrato_folha.py:103, app/folha/retrato_folha.py:1534)

- **D10 — Estados Entram e Rescisão.** Clique nas pílulas `f=entram` ou `f=modulo_proprio` abre a lista direta por pessoa, paginada. A troca de balde limpa os três eixos subordinados, pela regra de `_alterna`. Clicar novamente no balde ativo desliga-o e devolve o estado agrupado, salvo busca vigente. Endereços com vários baldes preservam a combinação aceita por `recortar` e apresentam diretamente seu recorte paginado. (app/folha/retrato_folha.py:126, app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:914)

- **D11 — Portas e endereço canônico.** Acrescentar duas portas GET em `views_gestao.py` e `urls.py`.
  - `/folha/gestao/motivo/`, nome `gestao_motivo`, com `aberto` e `pagina`.
  - `/folha/gestao/pessoa/<int:colab>/`, nome `gestao_pessoa`, com o estado do motivo e página.
  - Ambas recebem `empresa, mes, ano, f, tipo, dono, saldo, de, ate, de_data, ate_data, praca, posto, escala, estado, q, comp`, pelos leitores existentes. Conservar `app=1` quando necessário à casca.
  - Ambas usam `require_GET`, `login_required`, `never_cache` e `_exige_acesso`. Usuário autenticado sem qualquer uma das duas permissões recebe 404. Pedido de pessoa fora da página e do recorte recebe 404, ainda que o identificador exista.
  - O documento navegável continua `/folha/gestao/`, com `aberto`, `pagina` e `pessoa` como parâmetros de apresentação. GET direto das portas de fragmento redireciona ao documento correspondente, depois das guardas. Fragmentos são resposta de pedido HTMX. A rota principal com `parcial=1` aberta diretamente serve a casca inteira ou redireciona ao endereço canônico. Pedido de restauração de histórico recebe documento completo.
  - Reutilizar `_gestao_parcial.html` e o contexto comum. Os endereços dos filtros, das pílulas, das setas de competência e do PDF continuam tendo como origem a tela principal. `rec['url']` atualmente depende de `request.path`, portanto cuidar expressamente disso nas portas novas. (app/folha/views_gestao.py:21, app/folha/views_gestao.py:52, app/folha/views_retrato.py:241, app/folha/views_retrato.py:258, app/folha/urls.py:8, app/templates/folha/_gestao_parcial.html:1)

- **D12 — Voltar, avançar, recorte vazio e retrato.** Estado navegável representado no endereço canônico. Usar histórico da navegação ou `HX-Push-Url` para o endereço da tela, sem `parcial=1` nem endereço interno de fragmento. Voltar/avançar restaura filtros, motivo, página e pessoa, consultando o retrato vigente quando houver recarga. Sanitizar página pela porta do paginator. Recorte sem pessoas mostra a mensagem de lista vazia. Retrato ausente mostra o aviso próprio. Retrato velho continua mostrando exclusivamente a foto gravada, com o aviso de frescor existente. (app/folha/views_retrato.py:210, app/folha/retrato_folha.py:1606, app/templates/folha/_gestao_lista.html:1, app/templates/folha/_gestao_lista.html:16, app/templates/folha/_gestao_barra.html:6)

- **D13 — PDF integral.** `pdf_href` continua usando `qs_do_recorte(rec['bq'], rec['grupos'])`. Expansão manual, página e pessoa aberta são apresentação. O PDF sem filtros traz também Entram e Rescisão. Pílula de motivo selecionada filtra o PDF como hoje. Preservar a auditoria e o vocabulário atual nesta fatia. (app/folha/views_gestao.py:59, app/folha/views_gestao.py:68, app/folha/views_retrato.py:416, app/folha/views_retrato.py:451)

- **D14 — Custo.** Separar `_linha` em projeção resumida e montagem do detalhe individual. A tela fechada faz zero projeções de pessoa e zero chamadas a `motivos_diarios`. A abertura de motivo projeta somente a página. A pessoa aberta acrescenta somente seu detalhe. O JSON integral, cadastro em lote, filtro, período, ordenação e contadores continuam necessários. Com 5.000 pessoas, o custo de HTML inicial passa de até 5.000 linhas mais seus detalhes para os cabeçalhos de até seis motivos. O custo SQL permanece independente da quantidade de pessoas na mesma empresa e competência. (app/folha/models.py:383, app/folha/views_retrato.py:89, app/folha/views_retrato.py:201, app/folha/views_gestao.py:66)

- **D15 — Cascas e componentes.** A Folha hoje estende literalmente `base.html`. Para provar as duas cascas pela porta real, usar `base_tpl` da autoridade existente no template próprio da Folha, preservando o porteiro da tela. Ambas as cascas já incluem a gaveta genérica. Usar filtro, LED, botão PDF e padrões de carregamento da casa. (app/templates/folha/gestao.html:1, app/core/context_processors.py:194, app/templates/base.html:416, app/templates/base_app.html:154, app/docs/LEIS-UI.md:56)

- **D16 — Lote.** A1 cabe numa passada revisável, nos nove arquivos declarados. O primeiro e único lote entrega o caminho completo da tela, as portas e os testes abaixo. As duas voltas são o teto de correção da fatia, definido no aval. (app/docs/CORTES.md:2214, CLAUDE.md:277)

RED — escrever antes do código, em `app/folha/tests/test_gestao_folha.py`, salvo o smoke. Usar a montagem de `BaseGestao`, com data fixa e retratos gravados. Os resultados esperados vêm primeiro das regras D1–D16.

- **R1 — Fechada e números (D1, D2, D4).** Cadastro da `BaseGestao`: dez bloqueados, três aptos, uma rescisão e outra empresa. Abrir sem escolha. Números 10/3/1, seis motivos com 1/3/3/1/1/1, zero linhas `data-pessoa` e zero detalhes. Comparar os três baldes com o Fechamento, em cada empresa, todas e recorte de praça. Na BASE já aparecem pessoas e detalhes. Mutante: projetar `_vis` antes da expansão. (app/folha/tests/test_gestao_folha.py:34, app/folha/tests/test_gestao_folha.py:112, app/folha/views_gestao.py:66)

- **R2 — Motivo aberto e fechado (D4, D5).** Duas pessoas HE e uma de Batida. Abrir o cabeçalho HE. Duas pessoas, motivo com número 2 igual à pílula, nenhuma data desenhada, filtro `tipo` continua ausente. Recolher devolve zero pessoas. Na BASE inexiste expansão do cabeçalho. Mutante: abrir todos os motivos ou mudar `tipo` pela expansão manual. (app/folha/retrato_folha.py:1034, app/templates/folha/_gestao_lista.html:8)

- **R3 — Um tipo e busca (D8).** Escala, folga e sem escala em pessoas diferentes, mais duas pessoas cujo nome coincide, de baldes diferentes. Abrir `?tipo=folga`: somente a pessoa de folga, automaticamente visível, sem acender a pílula que representa os três tipos. Repetir com `tipo=escala` e o endereço com todos os três tipos. Buscar pelo nome: somente os achados do recorte, diretamente em linhas, detalhes fechados. Limpar volta aos grupos quando inexiste outra escolha. Na BASE o subconjunto já é correto, mas os detalhes chegam abertos e limpar materializa todas as pessoas. Mutante: ampliar `tipo=folga` ao motivo inteiro. (app/folha/tests/test_gestao_folha.py:146, app/core/filtro.py:200, app/folha/views_gestao.py:27)

- **R4 — Linha e detalhe (D6).** Pessoa com posto e escala ativa, dois pares diários de motivos diferentes; outra HE com detalhe agregado; cadastro com código inválido sem dias; rescisão. Abrir motivo, conferir nome, posto, escala, responsável e dias. Abrir uma seta: somente os pares dessa pessoa, incluindo datas e textos gravados. Fechar, abrir Cadastro e conferir o texto e código gravados, Dias vazio. Conferir HE sem pares e texto da rescisão. Na BASE há detalhes antecipados e a escala não aparece. Mutantes: montar detalhe das 50 pessoas, trocar pares de uma pessoa por outra, escrever zero quando `dias=None`. (app/folha/tests/test_gestao_folha.py:170, app/folha/tests/test_gestao_folha.py:184, app/folha/retrato_folha.py:91, app/folha/views_retrato.py:122)

- **R5 — Período (D9).** Pessoa com pendências em 02/09 e 07/09. Selecionar intervalo até 03/09, abrir a seta: mesma pessoa, Dias = 1, detalhe somente de 02/09. Intervalo sem nenhum dos dois dias: pessoa permanece, Dias vazio, texto sem datas. Remover período recupera ambos os dias. Se saldo estiver aceso, comparar seu recorte com o Fechamento. Na BASE não existe o estado de detalhe aberto sob demanda. Mutante: filtrar pessoas pelo período ou exibir dias de fora da janela. (app/folha/tests/test_gestao_folha.py:52, app/folha/retrato_folha.py:103, app/folha/retrato_folha.py:1554)

- **R6 — Baldes e cura das pílulas (D3, D10).** Montagem de R1. Clicar Entram: três linhas diretas e motivos ainda somando 10. Clicar Rescisão: uma linha direta e motivos ainda somando 10. De cada balde clicar HE: abrir exatamente a quantidade anunciada no estado de bloqueados. Desligar o motivo e o balde pelos endereços oferecidos. Na BASE as pílulas de motivo desaparecem nos dois baldes. Mutante: conservar `f=entram` ou `f=modulo_proprio` no estado ligado de HE. (app/folha/retrato_folha.py:1077, app/folha/tests/test_gestao_folha.py:123)

- **R7 — Paginação (D7).** Retrato de teste com 5.000 identificadores distintos no mesmo motivo. Abrir motivo, percorrer primeira, segunda e última página, voltar à anterior. Cada página tem os IDs esperados pelo `ordenar`, sem perda nem repetição; número integral = 5.000, 100 páginas. Conferir divisão completa dos IDs e aplicar a mesma prova a Entram, Rescisão e busca com 51 pessoas. Na BASE toda a lista é projetada. Mutante: paginar antes de recortar ou repetir a fatia da primeira página. (app/folha/views_gestao.py:66, app/chamados/views_resolver.py:96)

- **R8 — Filtros cumulativos (D2, D8).** Duas empresas, postos, praças, escalas, responsáveis, motivos e nomes distintos. Abrir motivo e página 2; alterar empresa, praça, posto, escala, responsável e busca, um por vez. As escolhas restantes persistem, página volta a 1, detalhe fecha, contador e PDF acompanham o recorte. Clicar limpar guarda competência, empresa e pílulas. Na BASE faltam página e estados de expansão. Mutante: perder praça, período ou pílula ao montar o próximo endereço. (app/folha/views_retrato.py:242, app/folha/views_retrato.py:258, app/templates/core/_filtro_ativos.html:17)

- **R9 — Permissões e pertencimento (D11).** Usuários sem permissões, com cada uma isolada, com ambas e sem login. Pedir tela e ambas as portas, direto e via HTMX. Autenticados sem as duas recebem 404; POST recebe 405; sem login segue à entrada. Com ambas, pedir detalhe de ID pertencente a outra empresa, motivo, busca ou página: 404. Com ambas e sem `ver_cadastro`, a linha e sua expansão são legíveis, o nome não oferece abertura de gaveta. Na BASE faltam as portas. Mutantes: esquecer uma permissão ou localizar pessoa globalmente pelo PK. (app/folha/tests/test_gestao_folha.py:89, app/folha/tests/test_gestao_folha.py:98, app/folha/tests/test_gestao_folha.py:235)

- **R10 — Endereço e volta (D11, D12).** Empresa e competência explícitas, motivo com 51 pessoas, página 2 e uma pessoa aberta. Abrir diretamente o endereço canônico e ambos os endereços novos; os últimos chegam ao mesmo documento inteiro. Pedir `parcial=1` sem cabeçalho HTMX e simular `HX-History-Restore-Request`: casca inteira. Pedido HTMX normal devolve apenas a região esperada e o endereço canônico de histórico. Na BASE `parcial=1` sozinho produz fragmento sem casca. Mutantes: usar `request.path` da porta de fragmento como origem ou gravar `parcial=1` no histórico. (app/folha/views_gestao.py:61, app/folha/views_retrato.py:241)

- **R11 — Vazio, velho e ausente (D12).** Retrato gravado com zero linhas, filtro que produz vazio e competência sem retrato. Conferir mensagens distintas e nenhuma pessoa projetada. Retrato velho com duas pessoas conhecidas: abrir motivo e uma pessoa, conservar seus fatos e o aviso de frescor. Na BASE o aviso existe, mas os detalhes das pessoas do retrato velho já chegam montados. Mutantes: omitir o aviso na resposta parcial ou consultar a classificação ao faltar retrato. (app/folha/tests/test_gestao_folha.py:196, app/folha/tests/test_gestao_folha.py:213, app/templates/folha/_gestao_lista.html:1)

- **R12 — PDF (D13).** Retrato com mais de 50 bloqueados, aptos e rescisões. Comparar `pdf_href` antes da expansão, na segunda página e com uma pessoa aberta: endereço e conjunto auditado de pessoas iguais para o mesmo recorte. Sem filtro, todos os baldes; com `tipo`, somente os pertencentes. Conferir o registro auditável, além do link. Na BASE inexiste página 2 ou expansão individual. Mutante: incorporar página, pessoa ou `aberto` ao filtro do PDF. (app/folha/views_retrato.py:416, app/folha/views_retrato.py:451, app/folha/tests/test_retrato_pdf.py:108)

- **R13 — Custo de projeção (D14).** Retrato com 5.000 pessoas. Instrumentar a função real de projeção de linha e os leitores de detalhe com `mock`, mantendo suas implementações reais. Abrir tela sem filtros: zero chamadas de projeção e detalhe, zero linhas de pessoa no HTML. Abrir motivo: exatamente 50 projeções, zero detalhes. Abrir uma pessoa: detalhe exatamente dessa pessoa. Repetir com 51 pessoas para provar que a última página projeta somente uma. Na BASE `_linha` é chamada para todo `_vis` e chama `motivos_diarios`. Mutante: projetar antes do paginator ou ocultar detalhes já montados por CSS. (app/folha/views_gestao.py:27, app/folha/views_gestao.py:66)

- **R14 — Custo SQL e leitura (D2, D14).** Mesma empresa, competência, usuário e preferência já estabelecida. Com `CaptureQueriesContext`, comparar abertura de motivo com uma e 50 pessoas na página, misturando postos e escalas, e repetir em todas as empresas. Exigir igualdade de consultas para a mesma quantidade de empresas e competências. Comparar também tela fechada com uma e 5.000 pessoas. Guardas existentes contra `classif

[truncado em 20000 de 29257 caracteres]

## 27/12 00:48 · sessao ffdecebbd501 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: atualizar o brief da LISTA e abrir o construtor na vaga livre | onde: app/docs/CORTES.md:1313
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA**

Nenhuma. O corte Ronald tem autoridade expressa para decidir ordem, escopo e sobre quem se refaz a cópia (CLAUDE.md:212-215).

**OBSERVACAO**

1. **Item 1 — Dependência.** TUDO-ANDA diz literalmente “construcao em paralelo em copia propria; so o POUSO respeita a ordem e o arquivo em comum” (app/docs/PROMPTS.md:3677). Responde às duas regras de fila para as três obras, sem necessidade de emenda adicional (.claude/skills/fila-e-dossie/SKILL.md:17,35).
2. **Base da LISTA.** O wrapper exige HEAD igual ao hash informado e inventário limpo (bin/codex_pergunta.sh:796,801). Não exige igualdade com a main. O precedente da O199 autoriza precisamente construir sobre árvore ainda não pousada (app/docs/CORTES.md:1313), compatibilizando o corte com a LEI-AKITA 10 (CLAUDE.md:33).
   - Na junção, reaplicar o delta próprio sobre a main atual, conferir conflitos, renovar provas afetadas, certificar a árvore resultante e obter sua aprovação final. O import tardio de obra empilhada roda duas vezes, inclusive contra o commit inferior (app/docs/CORTES.md:2348-2349; .claude/skills/raias-e-pouso/SKILL.md:42-48).
3. **Item 2 — SMOKE.** A antecipação está expressamente autorizada. A porta atual espera `executa_com_prazo` antes de extrair o veredito (app/core/tests/test_smoke_chromium.py:104-125). A investigação dos 9/15 estouros da pista 3 continua obrigatória pelo anexo x_2, linha 13.
4. **Chamadores em voo confirmados:**
   - GAVETA: app/core/tests/test_smoke_resolver.py:11,92.
   - CAMPO: app/core/tests/test_smoke_gaveta_do_posto.py:20,204; app/core/tests/test_smoke_painel_campo.py:10,96; app/core/tests/test_smoke_supervisao_campo.py:18,349.
   - FOLHA: app/folha/tests/test_smoke_gestao_folha.py:8,146.
   - Esses cruzamentos pedem compatibilidade da porta, junção e prova dos consumidores. A ordem autorizada permanece (app/docs/PROMPTS.md:3677).
5. **Item 3 — Dossiê.** O x_4 contém mapa A1/A2, censo, autoridades, contrato dos números, leis, casos RED, arquivos previstos e declaração de zero perguntas de lei. A matriz está materialmente encaminhada nas tabelas de RED. Exigência aplicável: .claude/skills/fila-e-dossie/SKILL.md:32-34.
   - Antes do construtor, nomear expressamente o padrão `CQRS com projecoes reconstruiveis`/`fonte unica`, completar a matriz com estados e transições e atualizar o cruzamento com todas as obras em voo (app/docs/GLOSSARIO.md:11,25; app/docs/LEIS.md:146).
   - Atualizar também a vez no fecho do dossiê e conferir a amostra do censo e o brief vivo (.claude/skills/fila-e-dossie/SKILL.md:34).
6. **Arquivos da FOLHA.** As listas previstas no x_4 e x_5 não apresentam interseção direta com GAVETA, LISTA ou CAMPO. Há dependência dos componentes compartilhados da gaveta e do navegador. A PILHA cruza potencialmente `app/folha/views.py::gerar_dominio_txt`, citado no seu próprio aval (app/docs/CORTES.md:2218; app/folha/views.py:128).
7. **Vez anterior da FOLHA.** Esperava LISTA, velocidade F1 e HAIKU F1. O aval novo substitui expressamente essa vez. A velocidade e o HAIKU conservam seus próprios contratos. A condição antiga de encerramento sem pouso merece ser registrada para as novas dependências da Folha (app/docs/CORTES.md:2214).
   - TXT-RESCISAO-DOMINIO continua depois da parte A, com contrato aprovado, duas fatias e teto próprio. O contrato da parte B continua devido no RELATO (app/docs/BACKLOG.md:1555; app/docs/CORTES.md:2214).
8. **Item 4 — Ordem.** LISTA, SMOKE e FOLHA nas vagas livres, preservando lote 5, cabem no corte Ronald. Permanecem as prioridades externas e a janela do registro do ESMERIL (app/docs/BACKLOG.md:8-10; app/docs/CORTES.md:2364,2412). As duas vagas estão confirmadas em bin/codex_vagas.conf:1 e a exclusividade da bateria em app/docs/CORTES.md:1483,1488.
9. **Proibido e Pronto.** Compatíveis com a abertura de construção. O Pronto deste corte registra o despacho, enquanto cada obra conserva seus portões de pouso (CLAUDE.md:326; .claude/skills/cura-e-selos/SKILL.md:38-54; app/docs/LEIS.md:133-135).

**NAO VERIFICADO**

- Existência, limpeza e conteúdo efetivo de f8b6067f2, vagas e processos vivos [nao verificado].
- Chamadas dos testes novos da GAVETA ausentes nesta cópia, diff efetivo da PILHA e interseções futuras [nao verificado]. [nao verificado]
- Auditoria de 30 dias de Reavaliar, medidas reais e provas executadas [nao verificado].
- Registro do corte de 27/12 nos arquivos vivos e demais documentos posteriores à cópia [nao verificado].

_7288 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
