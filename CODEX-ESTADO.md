# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 21:26** · publicado em **29/12/2026 21:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 21:26 · sessao 1d6f22ac4c88 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: a limpeza depende da nova porta, dos botões pendentes e de uma saída para GPS sem localização | linhas 52 | pousos 3 | perguntas 4 | proximo: conferencia | onde: app/docs/BACKLOG.md:3074

## 1. Tabela da limpeza

**Referências abreviadas** — arquivos em `app/templates/chamados/`, salvo indicação.

- **C** = painel_gestao.html · **L** = partials/_lista_chamados.html · **M** = partials/modal_fio.html.
- **D** = detalhe_local.html · **F** = fio_colaborador.html · **P** = partials/_pergunta_card.html.
- **R** = `app/chamados/services/resolver_caso.py` · **H** = `app/chamados/services/resolver_he.py` · **T** = resolver.html.
- **Mapa** = CENTRAL-DE-ACAO-MAPA-DA-TROCA, `app/docs/CORTES.md:2111–2118`. **Tarde** = TARDE-TRES-ITENS, `app/docs/CORTES.md:2291`. **Nada falta** = RESOLVER-NADA-FALTA, `app/docs/CORTES.md:2983–2985`.
- **Caso** = Resolver na pessoa, chamado e dia. A gaveta já aceita esses elementos (`app/chamados/views_resolver.py:411–433`).

**Condição geral:** todos os cortes esperam a validação dos botões pelo dono e a abertura da Resolver para quem abre a Central. A porta atual ainda exige `ver_saude_sistema` (`app/colaboradores/mixins.py:368`, aval x_1, itens 1–4). Cumprida na tabela significa que o substituto existe na cópia. Sua validação em produção está [nao verificado].

| O que sai | Onde está hoje | Equivalente na Resolver | Condição do corte | Cumprimento | Destino |
|---|---|---|---|---|---|
| 1. Inconsistências por posto (link) | C:17 | Filtro Posto, T:50 | Mapa 4, filtro disponível | cumprida | Resolver, Batida por posto |
| 2. Página Inconsistências por posto | app/templates/colaboradores/painel_inconsistencias_posto.html:5 | Filtro Posto, T:50 | Mapa 4, cobertura dos casos | nao da para saber pela copia | Resolver, Batida por posto |
| 3. Validar em lote (botão) | C:17 | nenhum | Mapa 2 | nao cumprida | depende dos botoes que ainda vao subir |
| 4. Página de prévia do lote | partials/_lote_preview.html:21 | nenhum | Mapa 2 | nao cumprida | depende dos botoes que ainda vao subir |
| 5. Validar estas respostas | partials/_lote_preview.html:27 | nenhum | Mapa 2 | nao cumprida | depende dos botoes que ainda vao subir |
| 6. Validar pelo ✓ da lista | L:83 | Confirmar, R:111, uma pergunta por vez | Mapa 1–2, lote equivalente | nao cumprida | depende dos botoes que ainda vao subir |
| 7. Cobrar pelo sino da lista | L:85 | Cobrar, R:362 | Mapa 1 | cumprida | Caso, lado Cobrar |
| 8. Cobrar resposta no fio | M:394 | Cobrar, R:362 | Mapa 1 | cumprida | Caso, lado Cobrar |
| 9. Cobrar TODOS | C:104 | nenhum | Mapa 1, Nada falta 3, filtros e prévia | nao cumprida | depende dos botoes que ainda vao subir |
| 10. Pílula HE | C:120 | Motivo HE, H:79 | Mapa 4 | cumprida | Resolver, HE |
| 11. Link alternativo Gestão de HE | C:125 | Motivo HE, H:79 | Mapa 4 | cumprida | Resolver, HE |
| 12. Gaveta HE por competência e empresa | app/chamados/views.py:885 | Calendário HE, H:73 | Mapa 4 | cumprida | Resolver, HE |
| 13. Abrir Gestão de HE da gaveta | partials/_he_da_central.html:19 | Autorizar/Dar ciência, H:79–86 | Mapa 1 e 4 | cumprida | Resolver, HE |
| 14. Botão Raio-X | C:254 | Lista e filtros, T:35–98 | Mapa 4, Tarde 4, aceite e Equipe | nao cumprida | Pílula Resolver |
| 15. Página/gaveta Raio-X | app/chamados/urls.py:28, partials/_raiox_lente.html:11 | Lista Resolver, T:74, sem substituto pronto para o placar | Tarde 4, aceite nas pílulas e placar em Equipe | nao cumprida | Resolver e Equipe |
| 16. Clique nas pessoas do Raio-X | partials/_raiox_lente.html:47 | Abrir pessoa, T:87 | Mapa 4 e 7 | cumprida | Caso |
| 17. Filtro de empresa do Raio-X | partials/_raiox_lente.html:5 | Empresa, T:42 | Mapa 4, Tarde 4 | cumprida | Resolver com empresa |
| 18. Validar resposta | M:327, P:115 | Confirmar, R:111–119 | Mapa 1 | cumprida | Caso |
| 19. Validar assim mesmo | M:312, P:91 | Confirmar assim mesmo, R:115 | Mapa 1 | cumprida | Caso |
| 20. Rejeitar resposta | M:343, P:137 | Não aceitar, R:125 | Mapa 1 | cumprida | Caso |
| 21. Corrigir resposta | M:357 | Outro horário, R:122 | Mapa 1 | cumprida | Caso |
| 22. Conferir data | M:182 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 23. Aplicar hora escrita na conversa | M:146 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 24. Reabrir questionário | M:419, D:331 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 25. Reabertura administrativa | M:436–461 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 26. Perguntar ao colaborador | M:677 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 27. Regularizar disputa | M:404, D:306 | nenhum | Mapa 4, preservar materialização de validadas sem gravação | nao cumprida | depende dos botoes que ainda vao subir |
| 28. Link Disputas | F:13 | nenhum | Mapa 3, encerrar disputa pela TI | nao cumprida | depende dos botoes que ainda vao subir |
| 29. Página Disputas | disputa_admin.html:13 | nenhum | Mapa 3, seleção de perguntas e motivo | nao cumprida | depende dos botoes que ainda vao subir |
| 30. Encerrar perguntas marcadas | disputa_admin.html:35 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 31. Aceitar GPS | M:559, D:266 | Aceitar a batida, R:190 | Mapa 1 | cumprida | Caso, GPS |
| 32. Aceitar GPS com advertência | M:570, D:267 | Aceitar com advertência, R:191 | Mapa 3 | cumprida | Caso, GPS |
| 33. Recusar batida GPS | M:582, D:268 | Recusar a batida, R:195 | Mapa 3 | cumprida | Caso, GPS |
| 34. Aprovar exceção | M:649, D:241 | Aprovar a batida, R:340 | Mapa 3 | cumprida | Caso |
| 35. Aplicar proposta de escala | M:55 | Aplicar, R:292 | Mapa 3, inclusive proposta que só corrige cadastro (M:48) | nao cumprida | Caso, ressalva na pergunta 3 |
| 36. Recusar proposta de escala | M:65 | Recusar, R:293 | Mapa 3, mesma ressalva | nao cumprida | Caso, ressalva na pergunta 3 |
| 37. Aceitar folga | M:601 | Aceitar folga, R:270 | Mapa 3 | cumprida | Caso |
| 38. Confirmar cadastro errado | M:617 | Confirmar, R:276 | Mapa 3 | cumprida | Caso |
| 39. Realocar pela régua | M:626 | Realocar, R:280 | Mapa 3 | cumprida | Caso |
| 40. Troca de plantão | M:94, D:45 | Mesma janela, partials/_resolver_pessoa.html:166 | Mapa 1 | cumprida | Caso, Escala |
| 41. Abrir registro e validar ausência | D:214 | Aprovar/Rejeitar, R:252–256 | Mapa 1 | cumprida | Caso, Ausência |
| 42. Mover para / Alterar status | M:713, F:269, D:393 | nenhum para a mudança livre de status | Mapa 4, fechamento pelo ato | cumprida | Caso |
| 43. Enviar encerrando pedido | M:723, F:279, D:406 | Responder e encerrar, R:200–202 | Mapa 1 e 4 | cumprida | Caso, Pedido |
| 44. Assumir chamado | F:226 | nenhum | Mapa 4, uso em 30 dias não superior a 2 | cumprida segundo o corte | Ficha de consulta |
| 45. Liberar chamado | F:218 | nenhum | Mapa 4, mesma medida | cumprida segundo o corte | Ficha de consulta |
| 46. Pedir confirmação de âncora legada | M:693 | nenhum | Mapa 4, resolver os dois chamados vivos | nao da para saber pela copia | Vincular → Escala (M:688) |
| 47. Aplicar correção sugerida da pergunta cega | M:198 | nenhum | Mapa 4, botão sem tratador | cumprida segundo o corte | Retirar botão |
| 48. Apagar pergunta cega | M:205 | nenhum | Mapa 4, botão sem tratador | cumprida segundo o corte | Retirar botão |
| 49. Link Regularizar batidas | F:19 | nenhum | Mapa 4, medir lotes em 90 dias | nao da para saber pela copia | Mais, se houver uso |
| 50. Página Regularizar batidas | regularizacao_painel.html:38 | nenhum | Mapa 4, Nada falta 5 | nao da para saber pela copia | Mesma página por Mais se houver uso |
| 51. Autorizar batida sem localização | D:255–266 | Aceitar a batida, R:190, inacessível pela fila normal | DUAS-RESPOSTAS 1 | nao cumprida | Pergunta 1 |
| 52. Autorizar sem localização com advertência | D:267 | Aceitar com advertência, R:191, inacessível pela fila normal | DUAS-RESPOSTAS 1 | nao cumprida | Pergunta 1 |

A regularização de disputa materializa respostas já validadas (`app/chamados/services/acoes_disputa.py:183`). O saldo dessas respostas, dos lotes de regularização em 90 dias e das duas âncoras antigas está [nao verificado].

## 2. O que fica

Cara, lista, busca, conversa, Painel Situacional, Nova solicitação, Lista detalhada, Colunas, Equipe, Comunicados e Histórico (C:10–17, 106–109, 131–151, 220–266, 288); responder sem encerrar, anexar espelho, PDF, resgatar arquivados, ficha e detalhe de consulta, aceite de escala e agenda pelo colaborador (M:705, D:133–199, 342–407, L:86, F:6; Mapa 7 e emenda Nada falta).

## 3. Batida sem localização

- Hoje é decidida no detalhe, autorizando com ou sem advertência (D:255–268).
- A Resolver possui ambos os botões, mas o teste exclui esse tipo da fila GPS (`app/chamados/tests/test_resolver_decide.py:623`, `app/chamados/tests/test_resolver_lista.py:362`).
- Saídas possíveis: manter excepcionalmente os dois botões no detalhe ou abrir o registro diretamente na Resolver, fora da fila e dos totais (`app/docs/CORTES.md:2284`).

## 4. Quem chega por fora

| Origem atual | Destino após a troca |
|---|---|
| Barra do sistema e sino da Central (`app/templates/base.html:171`) | Central |
| Alertas do painel inicial (`app/templates/core/_d2_alertas.html:13`, `_painel_card.html:45`, `_painel_card.html:70`) | Central para acompanhar, Resolver quando o clique for para decidir |
| Folha, Validar/Decidir no fio (`app/chamados/services/tarefa_do_dia.py:919`, `:944`) | Caso |
| Folha, Cobrar/Abrir no fio (`app/folha/retrato_folha.py:1154`, `app/templates/folha/_retrato_o_que_fazer.html:72`) | Caso |
| Folha, célula por colaborador (`app/folha/views.py:787`) | Resolver na pessoa e dia |
| Espelho (`app/templates/ponto/espelho.html:251`) | Caso |
| Calendário (`app/templates/colaboradores/partials/_calendario_grade.html:121`) | Caso |
| Cadastro x Realidade (`app/escala/services/cadastro_realidade.py:857`, `:893`) | Caso |
| Assistente e pautas (`app/templates/core/_copiloto.html:555`, `app/pautas/semanal.py:137`) | Resolver para decidir |
| Assistente, validação direta em lote (`app/templates/core/_copiloto.html:77`, `:200`) | Pergunta 4 |
| Justificativa (`app/templates/ponto/partials/painel_justificativa.html:86`) | Caso |
| Painel do turno (`app/templates/chamados/partials/painel_chamado_turno.html:69`, `:92`) | Caso para decidir, conversa para consultar |
| Fila de benefícios (`app/templates/colaboradores/fila_solicitacoes_beneficio.html:119`) | Conversa na Central, decisão no caso |
| Diagnóstico da ficha (`app/colaboradores/services/drawer.py:147`) | Caso |
| Aviso de reabertura (`app/chamados/services/acoes_disputa.py:323`) | Caso |
| Push de nova solicitação pelo celular (`app/api/views.py:2155`, `:2162`) | Caso para a equipe |
| Alertas de cobrança (`app/chamados/services/cobranca.py:275`, `:282`) | Resolver, Cobrar |
| Avisos e Atendimento do colaborador no celular (`app/templates/core/dashboard_colaborador_v2.html:74`, `:80`) | Permanecem nas telas do colaborador |
| Relatórios, retorno após anexar espelho (`app/relatorios/views.py:1046`, `:1074`) | Detalhe de consulta |
| Histórico de arquivados (partials/_busca_arquivados.html:44) | Detalhe de consulta |
| Mesa de atendimento, endereço adicional independente | [nao verificado] |

O Raio-X da Folha permanece e continua usando `placar_aceite` (`app/folha/views_retrato.py:580`). Os endereços externos já enviados precisam continuar funcionando (Mapa 7).

## 5. Em quantos pousos cabe

Estimativa de linhas tocadas, incluindo remoções, com teto proposto [nao verificado].

| Pouso | O que leva | Produto / teste (teto) | Precisa estar no ar antes | [nao verificado]
|---|---|---|---|
| 1 | Aceite nas pílulas e Equipe usando o Histórico existente | 180 / 200 (250 / 300) | Chegou e viu, registrado no ar em `app/docs/BACKLOG.md:3087`; Tarde 4 |
| 2 | Saída para GPS sem localização e propostas sem caso, conforme as respostas abaixo | 120 / 150 (180 / 220) | Nova porta e botões da Resolver, `app/docs/BACKLOG.md:3098` |
| 3 | Retirar os botões, atalhos e páginas autorizados e trocar os links externos no mesmo pouso | 550 / 300 (750 / 450) | Pousos 1 e 2, medidas pendentes, validação e novo aval, Mapa 7–8 | [nao verificado]

A cobrança de permissões antecede a limpeza pelo aval x_1. A retirada simultânea da Central, fio, detalhe e troca dos links decorre do Mapa 7 (`app/docs/CORTES.md:2117`).

## 6. Perguntas que só o dono responde

1. **Onde decidir a batida sem localização?** DUAS-RESPOSTAS 1 manda preservar a decisão, sem escolher a saída definitiva (`app/docs/CORTES.md:2284`). **A)** Manter os dois botões excepcionalmente no detalhe, custo pequeno. **B)** Abrir diretamente na Resolver, fora da fila, custo médio.
2. **Quem pode abrir Equipe?** Tarde 4 deixa essa decisão aberta (`app/docs/CORTES.md:2291`). Hoje o Histórico pede `ver_gestao_de_campo`, equivalente a `gerir_usuarios` na cópia (`app/core/views_painel_campo.py:90`, `app/colaboradores/mixins.py:330`). **A)** Quem abre a Central, custo pequeno a médio. **B)** Quem tem direito de Gestão de campo, custo pequeno.
3. **Onde aplicar ou recusar uma proposta de escala que só corrige cadastro?** Mapa 3 manda levar os atos à Resolver, mas o fio aceita proposta sem pergunta resolvida (M:48) e a Resolver exige um chamado associado (R:282). **A)** Manter essa exceção no fio, custo pequeno. **B)** Oferecer a proposta na Resolver fora da fila, custo médio.
4. **O botão Validar em lote do assistente também sai?** Mapa 2 e 7 tratam do lote da Central e dos links externos. O assistente já possui comando próprio de validação (`app/templates/core/_copiloto.html:77`, `:200`). **A)** Mantê-lo, custo zero. **B)** Levar o clique para a Resolver, custo pequeno.

Os custos das quatro opções são estimativas [nao verificado]. A identificação independente do hash também está [nao verificado], pois a cópia não possui metadados Git.

## 29/12 21:23 · sessao b72e592a71fa · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/chamados/views_resolver.py:494

Junção concluída na cópia, sem commit. Medição por `git diff --numstat` contra a BASE: **24/25 linhas de produto e 32/60 de teste**. `git diff --check` sem apontamentos. [nao verificado]

### Os oito trechos

1. `app/chamados/urls.py:32` — rota do aviso ADMIN e duas rotas dos botões.
2. `app/chamados/views_resolver.py:13` — `Http404`, `HttpResponse` e `JsonResponse`.
3. `app/chamados/views_resolver.py:30` — permissões do ar e funções de cobrança e validação dos botões.
4. `app/chamados/views_resolver.py:37` — resposta de ação e descrição da escala preservadas.
5. `app/chamados/views_resolver.py:47` — guarda canônica do ar.
6. `app/chamados/views_resolver.py:491` — contexto do aviso ADMIN e dos dois botões.
7. `app/templates/chamados/partials/_js_resolver.html:707` — mensagem “Abrindo conversa…” com o argumento `coletivo`.
8. `app/templates/chamados/resolver.html:41` — datas digitáveis do ar preservadas.

### Itens 2, 3 e 4

- **F5-51:** juiz único em `app/colaboradores/mixins.py:368`, usado também na origem dos atos em `app/chamados/views.py:58`.
- **F5-50:** imports recompostos e chamadas ligadas às portas existentes de cobrança e validação. `app/chamados/views_resolver.py:31`, `app/chamados/views_cobrar.py:153` e `:495`.
- **F5-52:** campos e endereços do link antigo retirados da Central, da lista e da gaveta. A seta Central permanece. Nenhum botão depende exclusivamente daquele campo. `app/chamados/views.py:873`, `app/chamados/views_resolver.py:464`, `:553`, `app/templates/chamados/resolver.html:26` e `app/templates/chamados/partials/_resolver_pessoa.html:197`.

### Testes [nao verificado]

Nos cinco arquivos autorizados, **107 → 109 métodos de teste**. Dois novos e um reforçado, sem retirada dos anteriores. [nao verificado]

| Selo | Mutante que deve fazê-lo falhar |
|---|---|
| `test_resolver_mais_portas.py:326` | Restaurar o juiz duplicado ou ignorar o juiz canônico na guarda. |
| `test_resolver_mais_portas.py:338` | Restaurar a propagação do envelope antigo nos endereços da Resolver. |
| `test_resolver_conversa.py:239` | Retirar a mensagem específica de abertura da conversa. |

**[nao verificado]** RED executado, morte dos mutantes, suíte e caso de origem no navegador. A certificação permanece com o Code e o opus verificador. [nao verificado]

Juízes novos: **0**.

## 29/12 21:20 · sessao 337b5cd906cd · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: leituras dos itens (2) e (4) | onde: app/colaboradores/mixins.py:368

**DIVERGENCIA**

Nenhuma encontrada. As emendas expressas autorizam a abertura da Resolver e preservam as portas dos atos existentes. app/docs/CORTES.md:2031,2134,2980.

**ENTRADA-DE-OBRA**

- (a) Ainda não faz. A Central exige `_is_gestor`, enquanto a Resolver exige também `ver_saude_sistema`. app/chamados/views.py:836; app/colaboradores/mixins.py:368.
- (b) Nenhum cálculo de folha, ponto ou batida precisa mudar. app/chamados/views_resolver.py:485,520.
- (c) Cadastro ou aviso não resolvem a diferença de acesso entre as telas. app/colaboradores/mixins.py:368.
- (d) A virada mantém as perguntas a `tem_acao` e altera sua fonte. A obra pode consumir essa função existente. app/docs/CORTES.md:2921.
- (e) Teto explícito no aval fornecido, 40 linhas de produto, 150 de teste, uma volta. Lista com uma leitura e uma conferência. CLAUDE.md:277. [nao verificado]

**OBSERVACAO**

1. Item (1) — A Central usa grupos e `is_staff`. A integração deve preservar essa pergunta, inclusive perante a futura virada das contas. app/chamados/views.py:36,47.
2. Item (1) — Conta Campo permanece sem login próprio. Supervisor de posto mantém seu recorte de escala e a recusa de edição. app/docs/CORTES.md:3573,2890; app/api/login_helpers.py:156.
3. Item (1) — O fio já permite ao gestor consultar pessoas sem recorte. A Resolver acrescenta previsto, batidas e respostas do dia. Documento de ausência, HE e espelho conservam suas travas particulares. app/chamados/views.py:772,805,878; app/chamados/services/resolver.py:360; app/chamados/services/resolver_caso.py:224; app/chamados/views_resolver.py:435.
4. Item (2) — Encerrar e reabrir disputa aceitam `is_staff` além do grupo TI. É matéria do AVISO determinado pelo aval. app/chamados/views_disputa_admin.py:38; app/chamados/services/acoes_disputa.py:275.
5. Item (2) — Tela e servidor devem compartilhar a pergunta de permissão de cada ato, inclusive área responsável e alcance. app/docs/LEIS-UI.md:23,39; app/chamados/utils.py:76.
6. Item (4) — Batida sem localização continua decidida no detalhe até existir destino para a limpeza. Preservar também as condições do Raio-X e do aceite das cobranças. app/docs/CORTES.md:2284,2291.
7. Item (4) e REGISTRAR — Inventariar fio, detalhe, páginas e links, mantendo a limpeza condicionada a outro aval. app/docs/CORTES.md:2114,2118,2987.
8. EMENDA, VEZ e QUEM E COMO — Compatíveis com a ordem das contas e o rito de mão única. Registrar censo dos consumidores e triagem dos achados. app/docs/CORTES.md:3460,3581; .claude/skills/cura-e-selos/SKILL.md:32,38.

**PLANO DA SESSAO**

- 1 e 2 — Compatíveis com a entrada e a comparação prévia das permissões. CLAUDE.md:255; app/docs/CORTES.md:2134.
- 3 e 4 — Lista em leitura e construção posterior em cópia, dentro da autorização. CLAUDE.md:33; app/docs/CORTES.md:2119.
- 5 — Rito correto, incluindo volta intermediária, certificação e leitura final. CLAUDE.md:150; .claude/skills/suite-e-pistas/SKILL.md:46.
- 6 e 7 — Compatíveis com a espera expressa no aval e a prioridade das contas. app/docs/CORTES.md:3460,3581.
- 8 e Proibido — Compatíveis. A mudança autorizada é de acesso à Resolver e igualdade das guardas, preservando os escritores e as regras de decisão. app/core/portas.py:254; app/chamados/views_resolver.py:485.

**NAO VERIFICADO**

- Hash Git, registro dos dois cortes das 21h, código reunido dos demais botões, condição efetiva de produção e quantidade de contas para o AVISO. [nao verificado]

**5. Os quatro lugares do ADMIN**

- Calendário — app/colaboradores/views.py:2309.
- Rota do botão — app/chamados/views_resolver.py:70.
- Pessoa na página — app/chamados/views_resolver.py:316.
- Quadro na gaveta — app/chamados/views_resolver.py:399.
- Nenhum quinto consumidor ADMIN encontrado. O futuro botão da Central será consumidor da porta geral, conforme o anexo. app/chamados/views_resolver.py:42; [nao verificado] na cópia futura.

**6. O QUE SEGURA O POUSO** [nao verificado]

- Qualquer ato permitido na Resolver e negado pela Central. app/docs/LEIS-UI.md:23.
- ADMIN acessível a quem não tem a permissão exigida. app/colaboradores/mixins.py:368.
- Outros botões no ar e autorização expressa após o teste do titular. [nao verificado] [nao verificado]
- Tabela completa, caso de origem com quatro contas, RED e defeitos plantados, volta intermediária verde, suíte certificada, bateria e APROVA-DIFF. CLAUDE.md:22,46,150,177; .claude/skills/suite-e-pistas/SKILL.md:46.
- Merge e deploy no mesmo ato. .claude/skills/raias-e-pouso/SKILL.md:19.

## 29/12 21:15 · sessao 00735546682b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, mutantes e suíte | onde: app/templates/chamados/painel_gestao.html:254

Construído na cópia, sem commit. [nao verificado]

- Botão Resolver entre Colunas e Raio-X, com navegação imediata. `app/templates/chamados/painel_gestao.html:254,679`
- Permissão consultada uma vez na página cheia. `app/chamados/views.py:858`
- Registro da etapa 3 conforme o aval x_1. `app/docs/BACKLOG.md:3074`

**Teto medido pelo diff**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 26 | 30 |
| Testes | 80 | 80 | [nao verificado]
| Registro BACKLOG | 1 | |

Produto mais registro totalizam 27 linhas. O teste novo foi contado com `git diff --no-index`. [nao verificado]

**Leitores do endereço**

| Parâmetros | Leitor |
|---|---|
| `status`, `urgencia`, `q`, `empresa_id`, `praca_id`, `verbo`, `modo` | `app/chamados/views.py:842-852` |
| `colab_id`, `pagina` | `app/chamados/views.py:845-848` |
| `chamado_id`, `pergunta_id`, `foco`, `_abrir_volta` | `app/templates/chamados/painel_gestao.html:490-500` |
| `lado`, `empresa` | `app/chamados/views_resolver.py:120-121` |
| Período inicial | `app/chamados/views_resolver.py:125-140` |

**Cinco mutantes a plantar**

| Defeito | Teste que deve derrubá-lo | [nao verificado]
|---|---|
| Ler a empresa do endereço antigo | R2, `test_smoke_central_abre_resolver.py:65` |
| Inverter o lado | R2/R3, mesmo teste, linha 65 | [nao verificado]
| Liberar botão sem permissão | R1, `test_resolver.py:154` |
| Suprimir `history.replaceState` | R2, `test_smoke_central_abre_resolver.py:69` |
| Desabilitar o botão no clique | R3, mesmo teste, linha 72 | [nao verificado]

**Pendente:** execução dos REDs, mutantes, suíte, retorno real pelo navegador, fotografia da barra e APROVA-DIFF. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/templates/chamados/painel_gestao.html:679, testemunha=campos da própria Central, RED=R1 a R3, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth.

## 29/12 21:12 · sessao c4a09be149b7 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suíte e mutantes | onde: app/ponto/tests/test_o280_bateria_da_lei.py:1583

**Entrega**

- R1 — 150 minutos de HE comum, 300 de dobra, cinco dias trabalhados e 60 de reflexo. `app/ponto/tests/test_o280_bateria_da_lei.py:1575`
- R2 — mesmas batidas, sexta-feira sem feriado e reflexo de 60 minutos. `app/ponto/tests/test_o280_bateria_da_lei.py:1602`
- Casos F12 e F12b registrados na matriz. `app/ponto/tests/test_o280_bateria_da_lei.py:213`

**Teto conferido pelo git diff --numstat**

| Categoria | Consumo | Teto |
|---|---:|---:|
| Testes | 158 (+63 nesta volta) | 180 | [nao verificado]
| Produto | 0 | 0 |

Restam 22 linhas. `git diff --check` passou. [nao verificado]

**Mutantes propostos em memória**

1. Remover `- p.minutos_extra_100_feriado` em `app/ponto/motor_calculo_v2.py:3975`. R1 deve cair com reflexo de 180 em vez de 60 minutos.
2. Substituir `max(0, len(dias_periodo) - dias_trab)` por `1` em `app/ponto/motor_calculo_v2.py:3988`. R2 e R1 devem cair com 30 em vez de 60 minutos.

Para plantar cada defeito, obter o fonte de `MotorComercial.calcular_mes` com `inspect.getsource`, substituir o trecho em memória e aplicar o `__code__` resultante temporariamente com `patch.object`, preservando a closure original.

Verde previsto pela leitura do motor, sem pino. Suíte, compilação e morte dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 29/12 21:09 · sessao acee56e71521 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: abrir construtor na vaga prevista | onde: app/ponto/motor_calculo_v2.py:3099

**DIVERGENCIA:** nenhuma encontrada.

**OBSERVACAO**

1. As duas contas excluem `minutos_extra_100_feriado` da base do reflexo. O conserto está datado de 16/05/2026 nos comentários. app/ponto/motor_calculo_v2.py:3096-3118 e :3944-3988.
2. Nenhuma disposição contrária localizada nas leis, cortes e convenções registradas. O regime SDF tem condição própria de pagamento da dobra. app/docs/LEIS.md:120,889,924,979.
3. Item 1 — Conforme. O aval resolve a regra 51 dentro da fatia já autorizada. x_1_aval.txt:1; x_3_fatia1.txt:1.
4. Item 2 — Conforme. Cópia própria, somente testes, saldo declarado de 85 linhas e zero de produto. CLAUDE.md:31-34; x_4_brief.md:7. [nao verificado]
5. Item 3 — Conforme. Motor preservado e eventual pino com gêmeo medido. app/ponto/tests/test_o280_bateria_da_lei.py:50-65.
6. Item 4 — Conforme. Mutantes, volta intermediária, verificador, inteira certificada, leitura final e pouso conjunto respeitam o rito. CLAUDE.md:150-153; .claude/skills/cura-e-selos/SKILL.md:38-57; .claude/skills/raias-e-pouso/SKILL.md:41-49.
7. Item 5 — Conforme. Outra fatia depende de novo aval. x_3_fatia1.txt:1.
8. Caso de origem correto. 150 ÷ 5 × 2 = **60 minutos (1,00 h)**. A dobra conserva seus 300 minutos. O feriado deve integrar os cinco dias em `resultado.periodos`, com DSR preservado. app/ponto/motor_calculo_v2.py:2120,3101-3118,3972-3988.
9. O arquivo em `ponto/` exige leitura final por mão única. O recibo APROVA-DIFF guardado depende dos caminhos efetivos do comboio. CLAUDE.md:163-177; bin/disjuntor.py:2587-2605.

**NAO VERIFICADO**

- Registro dos avais de 29/12, pergunta literal de lei e medida das competências 11 e 12. [nao verificado]
- Caso F4d na cópia do construtor, consumo das 95 linhas, hash Git e cumprimento das precedências da fila. [nao verificado]
- Íntegra das convenções originais e execução dos casos R1/R2. [nao verificado]

## 29/12 21:08 · sessao ac1ebddb5e91 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir construtor na vez aprovada | onde: CLAUDE.md:255 [nao verificado]

**DIVERGENCIA**

Nenhuma contra as regras vivas encontradas, consideradas as emendas expressas do aval.

**1. ENTRADA-DE-OBRA**

- (a) Falta o botão. O teste atual inclusive proíbe o endereço da Resolver na Central. app/chamados/tests/test_resolver.py:147.
- (b) Zero alteração em folha, ponto ou batida. Exceção expressa à entrada por impacto. x_1_aval.txt:3,11.
- (c) Nenhuma saída existente atende à navegação pedida. CLAUDE.md:271, app/templates/chamados/painel_gestao.html:665.
- (d) Nenhum juiz em unificação é alterado pelo botão. A permissão já tem função própria. app/colaboradores/mixins.py:368.
- (e) Teto escrito de 30 linhas de produto, 80 de teste e uma volta. x_1_aval.txt:14, CLAUDE.md:277. [nao verificado]

**2. CONFERÊNCIA DO AVAL**

- (1) Local previsto existe. Ícone existente atende à L10 de UI. app/templates/chamados/painel_gestao.html:227-258, app/docs/LEIS-UI.md:120.
- (2) O Raio-X já lê os controles diretamente. Lado e empresa têm contrato próprio na Resolver. app/templates/chamados/painel_gestao.html:665-669, app/chamados/views_resolver.py:114-122.
- (3) Preservar os filtros pelo endereço atende ao contrato existente e à L6. app/chamados/views.py:841-851, app/docs/LEIS-UI.md:68.
- (4) A permissão única atende às L2 e L4. app/colaboradores/mixins.py:368, app/chamados/views_resolver.py:42-45, app/docs/LEIS-UI.md:23,39.
- REGISTRAR e EMENDA conferem com mapa, etapa 3 e exceção anterior para o botão. app/docs/CORTES.md:2108-2119,2291,2980-2981, app/docs/BACKLOG.md:3074.
- VEZ e QUEM E COMO conferem. F4 consta no ar. app/docs/BACKLOG.md:3073,1784,2957, app/docs/CORTES.md:1753-1759.

**3. PLANO DA SESSÃO E OBSERVAÇÃO**

- Plano 1 e 2 conferem quanto à entrada, teto, cópia e RED. CLAUDE.md:175,255-280.
- Plano 3 é compatível com a substituição do link. Existência dele na outra cópia [nao verificado]. x_1_aval.txt:10.
- Plano 4 confere quanto ao rito, volta, certificação e deploy. CLAUDE.md:151, .claude/skills/suite-e-pistas/SKILL.md:46, .claude/skills/raias-e-pouso/SKILL.md:47.
- Planos 5, 6 e 7 conferem com a vez, registro e limites. x_1_aval.txt:9,12,15.
- O1. Plano 4 precisa explicitar a prova das duas trocas rápidas de empresa e a prova sem rede. x_1_aval.txt:16.
- O2. O aval pede APROVA-DIFF na leitura final. O plano condiciona o recibo à porta. Cumprir o aval literal. x_1_aval.txt:13.
- O3. Falta explicitar a linha de aviso ao solicitante após o pouso. x_1_aval.txt:16. [nao verificado]
- O4. A retirada dos parâmetros de pessoa e chamado deve abranger também os nomes alternativos de abertura do fio. app/templates/chamados/painel_gestao.html:483-493.
- O5. Conferir a junção dos documentos no marco e respeitar o limite de espera do comboio. .claude/skills/raias-e-pouso/SKILL.md:41-54.

**4. PROIBIDO E NÃO VERIFICADO**

- O Proibido é compatível com os quatro itens. x_1_aval.txt:5-8,15.
- Regras específicas sobre botão que navega e filtro no endereço [nao verificado]. A cópia contém L1 a L11. app/docs/LEIS-UI.md:12-200.
- Encerramento do link às 02:34, estado das outras cópias e disponibilidade efetiva do comboio [nao verificado].

**5. NOMES NO ENDEREÇO**

- Central: `verbo`, `status`, `urgencia`, `empresa_id`, `praca_id`, `q`, `modo`. app/chamados/views.py:841-851.
- Pessoa e chamado: `colab_id`, `chamado_id`; também `_abrir_volta`, `foco` e `pergunta_id`. app/templates/chamados/painel_gestao.html:481-493.
- Resolver: `lado=resolver|cobrar`, `empresa` (vazio para todas). app/chamados/views_resolver.py:114-122, app/chamados/services/resolver.py:27-31.

**6. SEGURAM O POUSO** [nao verificado]

- Empresa diferente da escolhida. x_1_aval.txt:14.
- Lado diferente do escolhido. x_1_aval.txt:14.
- Botão visível sem permissão. x_1_aval.txt:14.
- Qualquer alteração indevida na Central, inclusive perda dos filtros na volta. x_1_aval.txt:7,14.
- Pronto obrigatório ou portão do rito pendente, inclusive as provas de navegador. CLAUDE.md:167-168,175, x_1_aval.txt:16.

## 29/12 21:05 · sessao 902140b282c7 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: bateria | onde: app/chamados/services/resolver_lavrado.py:148

**1. Busca, filtros, números e ordem**

- O catálogo usa posto e praça, pelos campos `pk` e `nome`. Ambos permanecem disponíveis. `app/chamados/services/resolver.py:111-142`
- O recorte usa `empresa_id`, `dia`, nome, CPF e identificadores dos locais. O caso leve contém todos. `app/chamados/services/resolver.py:99-103`, `app/core/filtro.py:153-157,181-218`
- A separação das folhas entregues usa `folha_paga` e `lado`. As pílulas acrescentam `motivo`. `app/chamados/services/resolver.py:185-189`, `app/chamados/views_resolver.py:234-297`
- O principal e a ordem dependem de `dia`, `abertura`, chamado, PK do chamado, nome e PK da pessoa. Todos preservados. `app/chamados/services/resolver.py:192-208`
- A paginação e os marcadores usam PKs, busca e geração. O corte acontece antes da montagem completa. `app/chamados/views_resolver.py:330-355`
- `contados` percorre todos os vivos. `chave_contada` usa chamado, chave, competência HE, empresa e PK da pessoa. Nenhum campo falta. `app/chamados/views_resolver.py:364-370`, `app/chamados/services/resolver.py:228-232`

**2. Fotografia e referência desaparecida**

- A porta de produção abre uma transação `REPEATABLE READ, READ ONLY` envolvendo as duas adaptações e a renderização. `app/chamados/urls.py:31`, `app/chamados/views_resolver.py:303-311`
- O ramo `in_atomic_block` herda a transação existente. As configurações examinadas não ativam `ATOMIC_REQUESTS`. `app/config/settings/prod.py:9-18`, `app/config/settings/saas.py:83-92`
- Os testes novos usam `TransactionTestCase` e GET real. A comparação direta também abre `REPEATABLE READ`. Os testes comuns com `TestCase` herdam sua transação. `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:22`, `app/chamados/tests/test_resolver_lavrado.py:97-111`, `app/chamados/tests/test_resolver.py:35,100-103`
- Referência ausente na primeira adaptação provoca leitura viva. **Fila 1:** se a segunda devolver `None`, `zip` lança `TypeError`. Não encontrei porta de produção exposta a essa corrida, pela transação única. `app/chamados/services/resolver_lavrado.py:75-77,134-149`, `app/chamados/views_resolver.py:303-329`

**3. Respostas**

- Permanecem a conferência da pergunta, o carimbo, o juiz da resposta e o corte histórico. A conferência antecede lado, motivo e página. `app/chamados/services/resolver_lavrado.py:94-111,137-141`
- O texto nasce posteriormente, usando a resposta já conferida e as mesmas funções de apresentação. Nenhuma mudança de julgamento identificada. `app/chamados/services/resolver_lavrado.py:148-155`, `app/chamados/services/resolver.py:221-225,260-269`

**4. Outros leitores**

- A tela é o único chamador de produção da fila lavrada e de `apresentar`. A comparação dos testes também chama `apresentar` para todos os casos. `app/chamados/views_resolver.py:324,349`, `app/chamados/tests/test_resolver_lavrado.py:53-62`
- Cobrança usa casos da fonte viva. A reconciliação dos avisos usa `fonte_lista_resolver`, que monta seus próprios casos completos. `app/chamados/views_cobrar.py:55-63`, `app/chamados/services/lista_resolver_lavrada.py:138-156`

**5. Consultas**

- São oito consultas nas adaptações de uma página de chamados com as quatro referências presentes, contra quatro anteriormente. Para 500 pessoas, continuam oito por página, com 80 ao percorrer as dez páginas. Contagem derivada do código. `app/chamados/services/resolver_lavrado.py:59-72,134,148`
- **Fila 2:** posto e praça são carregados novamente sem mudança dos campos. O custo total do GET varia com avisos, HE e apresentação, inclusive consultas de respostas dropdown. O teste mede somente as adaptações com 52 pessoas. `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:57-82`, `app/chamados/models.py:4488-4511`

**6. Provas**

- M1–M4, M6, M8 e M10 têm falhas coerentes com as expectativas. M5, M7 e M9 também caíram. A causa exata dos erros de execução dos mutantes carece dos respectivos tracebacks. `x_4_prova.txt:2-12` [nao verificado]
- Falta testar especificamente o desaparecimento de referência entre as duas adaptações. O teste existente planta a ausência antes do GET. Incluído na fila 1. `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:183-199`

**7. Merge e recarga**

- As linhas entregues ao template voltam a conter os campos completos antes da renderização. Os formatos dos marcadores e tokens permanecem compatíveis. `app/chamados/views_resolver.py:146-185,348-370`, `app/templates/chamados/resolver.html:85-110`
- A recarga real dos processos está [nao verificado].

**8. Sobras e fechamento**

- **Fila 3:** a documentação do módulo ainda anuncia o contrato do leitor vivo, embora `fila` agora devolva casos leves. O argumento `empresas` continua sem uso, já presente na base. `app/chamados/services/resolver_lavrado.py:1-6,114-141`
- Tetos cumpridos pelo diff fornecido: 37 linhas adicionadas e 18 removidas de produto, 199 de teste. `x_1_diff.patch:1`, `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:199`
- Igualdade informada: 223 páginas, 5.593 pessoas, zero diferenças. Suite informada: 23.364 testes, OK. `x_8_igualdade.txt:1-11`, `x_9_suite.txt:1` [nao verificado]
- Hash independente, cobertura integral dos campos na sonda de sombra e tempos de clique em produção [nao verificado]. A cópia examinada não contém `.git` [nao verificado].

## 29/12 21:01 · sessao 98cb3a1aff0d · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/chamados/services/resolver_lavrado.py:142

**Junção entregue na cópia.** O teste de x_2 é idêntico ao original, confirmado pelo hash do arquivo. [nao verificado]

- `_adaptar` preserva `pessoas`, `universo` e os vínculos da base, incorporando a montagem leve de x_2. `app/chamados/services/resolver_lavrado.py:59`
- A construção do caso conserva posto e praça da base e os campos condicionais de x_2. `app/chamados/services/resolver_lavrado.py:79`
- `fila` conserva o recorte da Meu dia e ativa a montagem leve exclusivamente na Resolver. `app/chamados/services/resolver_lavrado.py:142`
- `_respostas` conserva a conferência restrita e o escritor da base. `apresentar` completa as respostas da Resolver conforme x_2. `app/chamados/services/resolver_lavrado.py:97,152`

**Teto:** 40/80 linhas de produto e 199/200 de teste, apuradas por `git diff --numstat` e `git diff --no-index --numstat` para o teste ainda não rastreado. [nao verificado]

**FL2-2:** nenhum teste adicional necessário. `test_Meu_dia_R15_R19_fotografia_e_lote` exige igualdade integral entre os casos lavrados e vivos em `app/core/tests/test_gestao_campo.py:640,669`.

**Três defeitos a plantar**

| Mutação literal | Teste que deve falhar | [nao verificado]
|---|---|
| `leve=universo is None` → `leve=True` | `test_Meu_dia_R15_R19_fotografia_e_lote`, igualdade dos casos na linha 640. |
| `leve=universo is None` → `leve=False` | `test_objetos_completos_somente_dos_principais_da_pagina`, contagem de instâncias nas linhas 73–74. |
| `if vigente.respondida_em != linha.resposta_em or not pergunta_respondida(vigente):` → `if restrito and (vigente.respondida_em != linha.resposta_em or not pergunta_respondida(vigente)):` | `test_resposta_recusada_fora_da_pagina_invalida_fotografia`, exigência de leitura viva na linha 177. |

Mutantes e resultados da suíte: [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/resolver_lavrado.py, testemunha=CasoResolverLavrado, RED=testes de x_2 e Meu dia, quem-mais-le=Resolver e Meu dia, juizes novos=0, padrao=Single Source of Truth. [nao verificado]

## 29/12 20:59 · sessao 4777e0d1a41d · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão medir R1–R3 e mutantes em memória | onde: app/ponto/tests/test_o280_bateria_da_lei.py:4446

**Entrega na cópia:** 95/180 linhas de teste, 0 de produto. Caso F4d registrado em `MATRIZ` e `CASOS` (linhas 206 e 307). [nao verificado]

| RED | Resultado exigido em minutos | Linha |
|---|---|---|
| R1 — lei pinada | 720, 660, 60, 540, 60 | 4446 |
| R2 — gêmeo | 720, 660, 60, 540, 0 | 4463 |
| R3 — sem prorrogação | 720, 660, 60, 360, 0 | 4478 |

**Gêmeo:** 0 minutos de HE50 noturna, pela leitura do motor, na asserção de `app/ponto/tests/test_o280_bateria_da_lei.py:4475`. Medição [nao verificado].

### Mutantes em memória

- **R1 e R2** — `app/ponto/motor_calculo_v2.py:474`. Substituir `minutos_extra_not = minutos_noturnos(inicio_extra, fim, prorrogacao=prorrogacao)` por `minutos_extra_not = total_extra if prorrogacao else 0.0`. R1 deve produzir sucesso inesperado e R2 deve falhar.
- **R2** — `app/ponto/motor_calculo_v2.py:110`. Substituir `if prorrogacao and inter_s1_ini < s1_fim and fim > s1_fim:` por `if False:`. Deve derrubar a asserção dos 540 minutos na linha 4474.
- **R3** — `app/core/regua_cct.py:518`. Substituir `kwargs['prorrogacao_noturna_pos5h'] = r['prorrogacao_noturna_pos5h']` por `kwargs['prorrogacao_noturna_pos5h'] = True`. Deve derrubar a asserção dos 360 minutos na linha 4488.

Mutantes descritos, testes e compilação não executados. Certificação pela sessão [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_o280_bateria_da_lei.py:4446, testemunha=L-035/L-036 (app/docs/LEIS.md:85-86), RED=R1–R3, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth.

## 29/12 20:51 · sessao 4afb095788e2 · UI-RESCISAO-V2 · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar RED, mutantes e suíte | onde: app/colaboradores/services/desligamento.py:213

**Cura entregue na cópia.**

- Campo `confirmado` inicialmente vazio, preenchido pela função que monta o aviso. (`app/templates/colaboradores/_desligar_form.html:8`, `app/templates/core/_dialogo.html:231`)
- Divergências recusadas antes do executor, com a mensagem solicitada. Pedidos sem o campo conservam a compatibilidade. (`app/colaboradores/services/desligamento.py:211-217`)
- HTMX coleta os valores depois de `htmx:confirm`. (`app/core/tests/vendor/htmx-1.9.10.min.js:1`)

**Teto medido contra `bb36bf3a7c69ca6116cb9c9835428e50b9d724b2`**

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 139 | 140 |
| Teste | 320 | 320 | [nao verificado]

Uma linha documental anterior consta separadamente em `app/docs/MAPA.md:252`.

**Defeitos a plantar**

| Mutante literal | RED esperado |
|---|---|
| Apagar o `if` e seu `return False` em `desligamento.py:213-215` | R3 — pedido divergente aceito |
| Trocar `'confirmado' in request.POST` por `request.POST.get('confirmado')` | R3 — campo vazio aceito |
| Apagar `<input type="hidden" name="confirmado" value="">` | R6 — campo ausente |
| Trocar `value=""` por `value="preenchido"` no campo escondido | R6 — campo nasce preenchido |
| Apagar `form.elements.confirmado.value = [dados.hoje, data, motivo].join('|');` | R6 — confirmação enviada vazia |
| Trocar `[dados.hoje, data, motivo]` por `[dados.hoje, dia, motivo]` | R6 — data vazia do cadastro vira hoje |

R3 cobre as quatro divergências nas duas portas (`app/folha/tests/test_rescisao_ato_unico.py:163-166`). R6 verifica inclusive o conteúdo efetivamente enviado (`app/folha/tests/test_rescisao_ato_unico.py:228-257`).

RED, mutantes e suíte executados [nao verificado]. [nao verificado]

**AVISO AO RONALD:** Se o aviso divergir da data ou do motivo enviado, o desligamento será recusado e o DP deverá reabrir a pessoa e conferir os dados. (`app/colaboradores/services/desligamento.py:215`)

LEI-AKITA: origem=app/colaboradores/services/desligamento.py:210, testemunha=o que o aviso anunciou, RED=R3 e R6, quem-mais-le=2, juizes novos=0, padrao=Single Source of Truth.

## 29/12 20:41 · sessao e03581b8dbfb · UI-RESCISAO-V2 · leitura · origem=Code

RESUMO: achado | segura o pouso sim | proximo: corrigir os dois bloqueios na volta autorizada | onde: app/templates/colaboradores/_desligar_form.html:1

## Bloqueio 1 — Gravação sem confirmação

1. **Já existia no cadastro.** A peça melhora a proteção contra falhas do JavaScript, mas conserva o problema quando ele está desligado e o estende à rescisão. (x_4_formulario_de_hoje.txt:13, `app/templates/colaboradores/_desligar_form.html:6`)

2. **Há caminho de produção.** A gaveta da Gestão depende de JavaScript, mas a página de exportação oferece um link HTML para a rescisão. (`app/folha/views_gestao.py:257`, `app/templates/folha/index.html:15`)
   - O cadastro permite salvar dados sem JavaScript. A validação no servidor continua funcionando. (`app/templates/colaboradores/editar.html:25`, `app/colaboradores/views.py:1560`)
   - Possibilidade de desativar JavaScript no aplicativo nativo [nao verificado].

3. **O aval exige literalmente confirmação antes de gravar** e inclui desligamento sem confirmação entre os bloqueios expressos. (x_2_aval.txt:7,15)

4. Pelo PRINCIPIO (`CLAUDE.md:166`):
   - Dinheiro errado ou competência exportada atingida [nao verificado].
   - Corrupção ou mistura silenciosa de dados [nao verificado].
   - Existe reativação, mas ela exige revincular a escala. A reversão integral da cascata [nao verificado]. (`app/colaboradores/services/desligamento.py:355`)
   - Regressão na nova porta e entrega obrigatória descumprida. (`app/folha/urls.py:19`, x_2_aval.txt:15)

5. Dos 367 desligamentos, quantos ocorreram sem JavaScript ou confirmação [nao verificado]. (x_5_producao.txt:3)

6. **SEGURA O POUSO — SIM.** A lei manda bloquear quando há “entrega obrigatoria ou o PRONTO da fatia nao cumpridos”. (`CLAUDE.md:168`) [nao verificado]

7. Conserto mínimo nesta peça. Botão inicialmente desabilitado, liberado somente com a confirmação instalada nas duas telas. Estimativa de 6–10 linhas de produto e 8–14 de teste [nao verificado]. (`app/templates/colaboradores/_desligar_form.html:10`, `app/folha/tests/test_rescisao_ato_unico.py:211`)

## Bloqueio 2 — Data envelhecida

1. **Achado novo.** O aviso anterior não informava data e sempre anunciava bloqueio imediato. A peça melhora o aviso ordinário, mas introduz divergência após a virada do dia. (x_4_formulario_de_hoje.txt:14, `app/templates/core/_dialogo.html:228`)

2. O caminho existe nas duas telas. O aviso usa o dia da abertura, enquanto o servidor usa o dia do pedido. (`app/templates/colaboradores/_desligar_form.html:1`, `app/colaboradores/views.py:1749`, `app/folha/views_rescisao.py:214`). Reprodução executada [nao verificado].

3. O aval pede a data de hoje vinda do servidor. A peça cumpre essa origem na abertura, mas pode apresentar informação incorreta no momento da confirmação. (x_2_aval.txt:7)

4. Pelo PRINCIPIO (`CLAUDE.md:166`):
   - Dinheiro errado e competência exportada atingida [nao verificado].
   - Divergência entre o anunciado e o gravado demonstrada pelo código. (`app/colaboradores/services/desligamento.py:65,102`)
   - A pessoa vê a data efetivada após gravar. (`app/templates/colaboradores/editar.html:281`, `app/templates/folha/_rescisao_posicao.html:10`)
   - Pode reativar e refazer, com recuperação parcial dos efeitos. (`app/colaboradores/services/desligamento.py:355`)
   - Regressão no aviso novo e entrega obrigatória comprometida. (x_2_aval.txt:7)

5. **0 de 367** desligamentos entre 23h e 0h59. Quantos ocorreram com página aberta no dia anterior [nao verificado]. (x_5_producao.txt:3,6)

6. **SEGURA O POUSO — SIM.** “Bloqueiam a regressao criada pela volta” e “Duvida bloqueia”. (`CLAUDE.md:167,171`) [nao verificado]

7. Conserto mínimo nesta peça. Conferir no servidor o dia usado no aviso e, se mudou, pedir nova confirmação com a data atualizada. Estimativa de 5–9 linhas de produto e 10–18 de teste [nao verificado]. (`app/colaboradores/services/desligamento.py:210`)

## Os sete itens de fila

| Item | Decisão |
|---|---|
| 1 | Fila. Recusa fora do executor [nao verificado]. |
| 2 | **Bloqueio por dúvida real.** Os campos continuam editáveis durante a confirmação. `app/templates/core/_dialogo.html:159,251` |
| 3 | Fila de verificação. O executor já possui trava e releitura. `app/colaboradores/services/desligamento.py:163` |
| 4 | Lista. Comportamento anterior do cadastro, fora da ampliação autorizada para a gaveta. `app/colaboradores/views.py:1747` |
| 5 | Fila. Divergência concreta de HE [nao verificado]. |
| 6 | **Portão obrigatório pendente.** O navegador intercepta a gravação. Falta comprovar o caso de origem completo. `app/folha/tests/test_rescisao_ato_unico.py:224` |
| 7 | Conferência antes do pouso. Suíte verde no hash correto [nao verificado]. `CLAUDE.md:176` | [nao verificado]

**Teto:** restam 5 linhas de produto e 2 de teste. É preciso recortar a implementação para caber na única volta autorizada. Se ultrapassar o teto, devolver ao dono com a contagem. (x_2_aval.txt:14, `CLAUDE.md:278`) [nao verificado]

Leitura somente. Nenhum arquivo alterado. Hash da cópia [nao verificado].

## 29/12 20:37 · sessao 43a09e9d5ea3 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: encerrar sem pouso | onde: app/chamados/reconciliador.py:1688-1724

**1. O que corre ao lado da batida**

- O consumidor de eventos já existe no A. No D, ganha trabalho financeiro mesmo com a chave desligada. (`app/chamados/management/commands/consumir_eventos_celula.py:18-37`)
- O D procura pedidos de recálculo antes de cada grupo de eventos comuns e procura batidas financeiras cujo pedido desapareceu. (`app/chamados/reconciliador.py:1688-1724`)
- Essa recuperação executa duas consultas por chamada, examinando batidas, eventos e auditorias. Serve para recuperar obrigações financeiras anteriores. (`app/ponto/registro_batida.py:354-402`)
- Com a fila comum vazia, pode repetir a busca a cada meio segundo, durante 45 segundos. (`app/chamados/reconciliador.py:1545,1688-1707`)
- A última volta retirou a trava de Empresa das etapas comuns, preservando a do colaborador. O trabalho adicional continua. (`app/ponto/services/fechamento.py:2519-2542`)

**2. De onde vêm os 31 segundos**

- Comprovado pela medida nova: aumento de 40,2 s no total, sendo 8,9 s em travas entre batidas e 31,3 s fora das travas detectadas. Zero espera atribuída ao consumidor. (`x_1_medida_nova.txt:1-122`)
- Aproximadamente 27,8 desses 31,3 s concentram-se nas primeiras sete batidas de cada rajada. (`x_1_medida_nova.txt:3-9,33-39,63-69,93-99`)
- A sonda observa esperas PostgreSQL do tipo `Lock`. CPU, disco, outras esperas do banco e tempo de execução das consultas ficam misturados no restante. (`x_3_roteiro_da_medida.py:51-143`)
- A disputa por CPU e pelo banco é uma hipótese forte. A busca repetida de obrigações financeiras é uma candidata concreta. Quanto cada uma custa [nao verificado].
- O roteiro mede CPU e consultas individualmente, mas o retorno antecipado das rodadas A/D descarta esses números. (`x_3_roteiro_da_medida.py:760-1080`)
- A medida anterior tinha somente 2,3 s adicionais fora de trava, com 21,2 s de espera pelo consumidor e uma ressalva de erro. (`x_2_medida_anterior.txt:1-121`)

**3. Produção versus ensaio**

- No ensaio, batidas e consumidor são threads do mesmo processo Python, limitado a uma CPU, nos núcleos lógicos 4–7. O banco da sombra ocupa esses mesmos núcleos. (`x_3_roteiro_da_medida.py`, função `host`, argumentos do Docker)
- Em produção, o consumidor é disparado a cada minuto, em processo próprio dentro do `saas_core`. (`app/config/crons.py:450-451,2039-2056`)
- A batida é atendida pelo Gunicorn, com dois processos de quatro threads cada. (`app/gunicorn.core.conf.py:1-6,23-29`)
- Aplicação e banco de produção compartilham os núcleos lógicos 0–3. (`bin/recursos.sh:4-11,29-44`)
- O comando do consumidor não estabelece prioridade diferenciada. Prioridade efetiva em produção [nao verificado]. (`bin/cron_run.sh:5-13`)
- O ensaio pode exagerar a disputa pelo interpretador Python e pela cota de CPU. Pode também esconder a concorrência das demais empresas, serviços e rotinas. A magnitude real em produção [nao verificado].

**4. A própria batida ficou maior?**

- Sim. Para a batida do aplicativo, há **uma consulta adicional** de existência do parâmetro `batida_recalculo_na_fila`, mais a preparação dos argumentos e a decisão do caminho. (`app/ponto/registro_batida.py:171-191`)
- Desligada a chave, permanece o recálculo inline, sem criação do pedido financeiro. (`app/ponto/registro_batida.py:248-258,295-311`)
- O teste compara as consultas, respostas e callbacks, descontando exatamente uma leitura da chave. (`app/ponto/tests/test_selo_chokepoint_escrita.py:588-633`)
- A contagem efetivamente executada nos 58 pares e o tempo gasto nessa leitura [nao verificado].

**5. Consertos possíveis**

Estimativas de linhas de produto/teste e de retorno de desempenho [nao verificado]. [nao verificado]

| Conserto | Produto/teste | Risco | [nao verificado]
|---|---:|---|
| Reduzir prioridade do consumidor | 1–3 / 10–20 | Baixo. Atenua disputa por CPU, mantém trabalho no banco. |
| Suprimir buscas financeiras quando seguramente desnecessárias | 10–25 / 40–80 | Médio. Deve preservar pedidos aceitos antes de desligar a chave. |
| Reduzir consultas repetidas e espaçar buscas vazias | 15–50 / 40–100 | Médio. Pode atrasar uma conta recém-enfileirada. |
| Adiar trabalho comum durante rajadas | 30–70 / 60–120 | Alto. Pode atrasar chamados e eventos continuamente. |

- A segunda opção elimina trabalho desnecessário na origem. A terceira reduz seu custo. As demais deslocam ou atenuam a disputa. (`app/chamados/reconciliador.py:1688-1724`)
- Desligar o consumidor inteiro prejudicaria o processamento dos eventos comuns e a recuperação de obrigações anteriores. (`app/chamados/reconciliador.py:1746-1755,1817-1837`)

**6. O que se perde sem subir**

- Fica adiada a resposta antecipada da batida, o recálculo posterior e o tratamento das contas pendentes. (`app/docs/CORTES.md:2286`)
- A gestão de campo pelo celular tem dependência registrada da obra. (`app/docs/BACKLOG.md:3062`)
- A página do campo, a lista de ação e a primeira parte da Folha já constam como entregues. (`app/docs/BACKLOG.md:827,3078,3084`)
- A correção dos eventos presos por conversa já está no ar. (`app/docs/BACKLOG.md:3098`)

**7. Recomendação ao dono**

Encerrar sem pouso, guardar a peça e seguir as demais obras, pois o empate exigido falhou, a volta autorizada foi consumida e o LACO limita a decisão ao teto concedido. (`x_5_aval_e_parada.txt:1-4`; `CLAUDE.md:231-242,250-281`) [nao verificado]

## 29/12 20:37 · sessao 221190465a3f · - · - · origem=Ronald (tmux)

- D desligado acrescenta **uma consulta `exists()` por batida do app**, a montagem das opções e o encaminhamento ao escritor já existente. Segue com `fila=False`, sem emitir pedido de recálculo. `app/ponto/registro_batida.py:171-191,248-258,295-311`.
- O mensal continua no `on_commit`, serializado pela empresa e colaborador. `app/ponto/services/fechamento.py:2437-2464,2490-2495,2522-2545`.
- O selo exige uma leitura da chave e igualdade de SQL, resposta, callbacks e mensal nas três portas com chave ausente ou zero. Compara funções dentro da cópia. `app/ponto/tests/test_selo_chokepoint_escrita.py:588-633`. A contagem efetiva A/D em x1 é [nao verificado].
- Não subir adia a ativação da fila, os controles de aprovação, TXT e marcas de conta chegando. A ativação já estava proibida antes da entrega do TXT da 12. `app/docs/LEIS.md:765,767`.
- GESTAO-DE-CAMPO-CELULAR-F1 depende expressamente da PILHA. A correção da foto ausente também espera a cura da lentidão da batida. `app/docs/BACKLOG.md:3062,947`.
- O-OUTBOX e EVENTO-PRESO-PELA-CONVERSA já estavam no ar, esta última tendo reduzido a fila de 699 para 162 conforme registro. Central, página do Campo e Folha etapa 2 também já estavam no ar. `app/docs/BACKLOG.md:826,3098,3068,3084,3078`.

## 29/12 20:37 · sessao 1dfd3e80f116 · - · - · origem=Ronald (tmux)

- A e D têm consumidor ordinário desde 28/10. O adicional de D consiste na busca de pedidos financeiros prioritários entre grupos ordinários e na recuperação de obrigações excepcionais, executada mesmo com a chave desligada. `app/escala/models.py:2129`, `app/chamados/reconciliador.py:1688–1724`.
- A recuperação executa duas consultas por chamada. Uma procura batidas `FILA` sem pedido ou quitação, outra procura exclusões sem quitação. Ambas verificam tentativas esgotadas. `app/ponto/registro_batida.py:354–402`.
- Sem trabalho, D repete três consultas por iteração, dormindo até 0,5 s, dentro do prazo de 45 s. A quantidade efetivamente executada e seu custo estão [nao verificado]. `app/chamados/reconciliador.py:1545,1688–1707`.
- Desligar todo o consumidor pararia chamados e perguntas, além dos pedidos da regeneração, que também existem com a chave desligada. `app/chamados/reconciliador.py:1746–1755,1840–1872`, `app/docs/RELATO.md:27219`.
- Menor correção proposta: evitar exclusivamente as buscas financeiras desnecessárias, com garantia de recuperação dos pedidos aceitos antes de desligar a chave. Estimativa 10–25 linhas de produto, 30–70 de teste. Atrasar exclusivamente a recuperação excepcional ou indexar o filtro pode reduzir trabalho, mas o ganho é [nao verificado]. `app/ponto/tests/test_batida_recalculo_fila.py:149–172,189–211`, `app/ponto/tests/test_o_outbox_celula.py:505–522`.
- O patch testa isolamento de colaboradores e preservação da ordem de travamento. Esses testes são funcionais e não demonstram empate de latência. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:66–122`.

## 29/12 20:37 · sessao 5d339ef9bbc6 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: bateria de selos, leitura final APROVA-DIFF e install --seco | onde: app/config/crons.py:415

## 1. Minutos do aval

Todas as posições expressamente determinadas conferem.

- Badge → posição 1. `app/config/crons.py:436`
- Detectar ausências e escalonar supervisão → posição 2. `app/config/crons.py:420,425`
- Pautas e perguntas stale → posição 3. `app/config/crons.py:442,450`
- Placar situacional → posição 4. `app/config/crons.py:430`
- Vigia de hora → 8, 18, 28, 38, 48, 58. `app/config/crons.py:423`

As sete escolhas da sessão conferem, item por item.

- Reconciliar fantasmas → 3,18,33,48. `app/config/crons.py:452`
- Reconciliar chamados → 7,22,37,52. `app/config/crons.py:455`
- Alertas avançados → 13,43. `app/config/crons.py:419`
- Reavaliar ausências → 12,42. `app/config/crons.py:456`
- Fechar chamados de ausência → 19,49. `app/config/crons.py:457`
- Alertar SLA → 9. `app/config/crons.py:458`
- Fechar cobrança com lastro → 39. `app/config/crons.py:807`

Pelos pesos de x_2 e x_5, a distribuição segue a posição menos carregada dentre as permitidas. As três leves têm p95 estimado em 20, 44 e 36 segundos. `app/config/crons_duracao.json:4,30,31` e `bin/crons_duracao.py:101`

Badge isolada das demais rotinas periódicas, reconciliadores separados e nenhuma das pesadas na posição 4, conforme os números fornecidos. `app/config/crons.py:418-458`

## 2. Frequência

- As 17 rotinas contínuas permanecem presentes, com frequência e passo preservados. As duas por empresa conservam passo zero. `app/config/crons.py:418-458,807`
- Pelo diff fornecido, nenhuma diária, encadeada ou rotina do host sofreu alteração. Comparação independente com a base indisponível, pois a cópia veio sem `.git`. [nao verificado]
- Teto respeitado pelo patch fornecido, com 17 linhas adicionadas de produto e 49 de teste, além da documentação. [nao verificado] [nao verificado]

## 3. O minuto muda o resultado?

- **Lembrete de fim de turno preservado.** Continua no `*/5`, com a mesma tolerância de 240 segundos. `app/config/crons.py:418` e `app/ponto/turnos.py:3585-3593`
- Detector de ausências julga pelo instante e grava prazo de cobrança a partir da emissão. Uma emissão deslocada dois minutos pode deslocar seu SLA igualmente. `app/ponto/management/commands/detectar_ausencias.py:475,605,716` e `app/chamados/catalogo/motor.py:48-51`
- Escalonamento usa idade, prazo, janela comercial e marcas de envio anteriores. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24,88-110,169-190`
- Alertas avançados examinam ontem e os limites de turno aberto. Vigia de hora examina marcos vencidos de hoje e ontem. `app/ponto/management/commands/processar_alertas_avancados.py:20-22,63-90` e `app/ponto/services/vigia_de_hora.py:144-183`
- Placar situacional e badge fotografam o estado corrente. Pautas e perguntas stale passam a perceber a virada do dia no minuto 3. `app/core/management/commands/lavrar_placar_situacional.py:48-55`, `app/core/management/commands/lavrar_badge_navbar.py:40,93`, `app/pautas/services.py:407-413`, `app/chamados/services/raiox.py:39-45`
- Os dois reconciliadores examinam premissas e fatos correntes. `app/ponto/management/commands/reconciliar_fantasmas.py:174-240` e `app/chamados/management/commands/reconciliar_chamados.py:78-101`
- Reavaliar ausências, fechar ausências e fechar lastro conservam seus predicados e o modo alarme. `app/ponto/management/commands/reavaliar_ausencias_lancadas.py:23-48`, `app/ponto/management/commands/fechar_chamados_ausencia.py:24-39`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:49-83`
- Alerta SLA conserva o vencimento e desloca a conferência para o minuto 9. `app/chamados/management/commands/alertar_chamados_sla.py:25-39`

As diferenças de instante acima decorrem do espalhamento autorizado. Impacto efetivo sobre colaboradores [nao verificado].

## 4. Quem lê a agenda

- Placar e vigia de atraso reconhecem listas de minutos e mantêm a tolerância de 30 minutos. `app/core/management/commands/pipeline_placar.py:16-53,124-130`
- Medidor continua aceitando horários recorrentes como livres. `app/config/crons.py:1645-1652,2504-2510`
- Render conserva as listas literalmente. As entradas por empresa têm passo zero. `app/config/crons.py:1655-1659,2050-2059`
- MAPA e desenho tratam horários fixos diários. As contínuas continuam fora desse bloco. `app/core/management/commands/gerar_diagrama.py:164-194,882`
- Telas mostram a idade real da lavra. Alarmes mantêm o teto de 15 minutos. `app/core/context_processors.py:130-133` e `app/chamados/management/commands/auditar_invariantes_chamados.py:1239,1280`

## 5. O selo

- O contrato protege o minuto cheio, as frequências atuais, o lembrete e a separação da badge e dos reconciliadores. `app/chamados/tests/test_contract_crons.py:630-651`
- **Fila 1:** qualquer rotina nova, mesmo bem posicionada, exige atualizar a tabela fechada. O selo também examina somente uma data e ignora os deslocamentos por empresa. `app/chamados/tests/test_contract_crons.py:609-627,641`
- Os anexos informam 40 testes verdes, oito mutantes rejeitados e suíte inteira verde com 23.385 testes. Execução independente [nao verificado]. [nao verificado]

## 6. A virada

- **Fila 2:** troca entre o disparo antigo e o novo pode juntar duas rodadas. Badge às 10:00 e 10:01, por exemplo, pode sobrepor execuções. O envelope executa sem trava de exclusão. `bin/cron_run.sh:7-13`
- Também pode haver intervalo ampliado. Alertas avançados até 43 minutos, SLA até 69 e lastro até 119 se a troca ocorrer entre :39 e :40. `app/config/crons.py:419,458,807`
- A troca após :59 e antes de :00 evita as duplicações curtas previstas pela grade. Instante efetivo da troca [nao verificado].
- **Fila 3:** x_3 afirma que a medição das passadas da badge está em x_4. O anexo recebido contém somente os resultados dos testes. A medição, a amostra de espera do banco e a conferência de 24 horas estão [nao verificado]. [nao verificado]

## 7. Documentação

- Os 14 horários alterados conferem com o código. `app/docs/CRONS.md:21-36`
- **Fila 4:** falta documentar `consumir_eventos_celula`, omissão anterior à fatia. O teste da documentação também ignora as novas listas de minutos. `app/config/crons.py:454`, `app/docs/CRONS.md:21-38` e `app/core/tests/test_crons_na_documentacao.py:64-85`

Bateria, leitura final, render efetivo, instalação e check posterior seguem pendentes. [nao verificado]

## 29/12 20:37 · sessao 7d66d1d49e98 · - · - · origem=Ronald (tmux)

**Produção:** O consumidor roda a cada minuto em `saas_core`, por `docker exec ... tenant_command`, sem prioridade reduzida declarada. A batida usa o mesmo contêiner, com Gunicorn de dois processos e quatro threads cada. PostgreSQL e demais serviços de produção compartilham as vCPUs 0–3, equivalentes a dois núcleos físicos. `app/config/crons.py:21,450–451,1627–1630,2039–2056`, `app/gunicorn.core.conf.py:1–6,23–29`, `bin/recursos.sh:4–11,29–44`.

O ensaio concentra o consumidor e 29 threads de batida em um processo Python, com cota agregada de uma CPU, e inicia o cron junto da rajada. O banco também compartilha as vCPUs 4–7. A medida pode exagerar concorrência pelo GIL e pela cota, mas omite a concorrência com outros serviços e requisições de produção. `x_3_roteiro_da_medida.py`, funções `worker` e `host`. Prioridades efetivas e tamanho da regressão em produção [nao verificado].

**Custo de adiar:** A chave só poderia ser ligada depois da entrega do TXT da competência 12 e por decisão do dono. Adiar a obra adia a resposta antecipada, o recálculo pela fila e os leitores de conta pendente. `app/docs/CORTES.md:2286`.

A cobertura de postos da GESTAO-DE-CAMPO-CELULAR-F1 espera esta obra pela mesma porta de batida, mas uma obra parada no dono ou encerrada não segura sua vez. `app/docs/CORTES.md:3074`. A correção de foto ausente também espera a cura da batida lenta. `app/docs/BACKLOG.md:947`.

Já estão registrados como no ar a página de Gestão de Campo, Folha etapa 2 A, tabela da Resolver F2 e F4 e a baixa de eventos presos por conversa respondida. `app/docs/BACKLOG.md:827,3070,3072,3078,3084,3098`.

## 29/12 20:36 · sessao ebaa4f66ed80 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: corrigir os bloqueios, bateria de selos e leitura final | onde: app/templates/colaboradores/_desligar_form.html:1

## 1. Aval, item por item

- **1. Cumprido.** Estado elegível, data vazia e obrigatória, inclusive no servidor. `app/folha/views_rescisao.py:176`, `:211`
- **2. Cumprido no fluxo ordinário.** Executor compartilhado, recusa de conta protegida e retorno à gaveta. `app/colaboradores/services/desligamento.py:210`, `app/folha/views_rescisao.py:221`
- **3. Bloqueado.** Confirmação dispensável sem JavaScript e data do aviso sujeita a envelhecer. `app/templates/colaboradores/_desligar_form.html:1`
- **4. Cumprido.** Posição relida, motivos existentes e link condicionado à permissão. `app/folha/views_rescisao.py:218`, `app/templates/folha/_rescisao_previa.html:30`
- **5. Cumprido na gaveta.** Permissões independentes e recorte de visibilidade. `app/folha/views_rescisao.py:184`, `:210`, `:297`
- **6. Cumprido.** Sem TXT calculado em lote pela saída vigente. `app/folha/services/rescisao.py:49`
- **7. Preservado.** Nenhuma construção adicional desses três assuntos no diff fornecido. [nao verificado]

## 2. O mesmo ato

- Ambas as telas chamam o mesmo executor, que conserva cadastro, acesso, vínculos, chamados, histórico e trilha. `app/colaboradores/services/desligamento.py:210`, `:265`, `:288`, `:301`
- Com o mesmo usuário e permissões estáveis, a autoria coincide. A gaveta relê o ator e atualiza também `request.user`. `app/folha/views_rescisao.py:200`, `app/colaboradores/services/desligamento.py:166`
- A conta de gestão conserva suas proteções e recebe o ator relido na trilha. O aviso ao DP permanece agendado após o commit. `app/core/credenciais.py:422`, `app/colaboradores/services/desligamento.py:307`
- **Fila 1.** O decorador antigo abrangia toda a view. A captura atual abrange o executor. Uma recusa externa a ele perdeu essa cobertura. Ocorrência concreta fora do executor [nao verificado]. `app/colaboradores/views.py:1501`, `:1742`, `app/colaboradores/services/desligamento.py:210`

## 3. Sem confirmar

- **Bloqueio 1.** Com JavaScript desativado, ambos os formulários permitem submissão nativa. O servidor aceita o ato sem comprovação da confirmação. Isso contraria diretamente o item 3. `app/templates/colaboradores/_desligar_form.html:2`, `:6`, `app/colaboradores/services/desligamento.py:212`
- Com JavaScript atual, clique e Enter passam pelo formulário. Função ausente impede o envio. Caixa removida resulta em cancelamento. `app/templates/colaboradores/_desligar_form.html:6`, `app/templates/core/_dialogo.html:184`, `:272`
- Uma gaveta nova dentro de página com script antigo fica impedida de enviar até a recarga. `app/templates/colaboradores/_desligar_form.html:6`
- **Fila 2.** Os campos continuam editáveis após a montagem do aviso e a caixa não contém trava de foco por Tab. Conferir alteração dos valores durante a confirmação. `app/templates/core/_dialogo.html:149`, `:190`, `:251`, `:276`

## 4. Duplo clique e concorrência

- Efetivação repetida encontra o estado desligado sob a trava e recebe recusa. `app/colaboradores/services/desligamento.py:63`, `:163`, `:176`
- Agendamento idêntico responde sucesso sem nova gravação. Data ou motivo diferente podem alterar a intenção e registrar novo histórico, conforme o comportamento anterior. `app/colaboradores/services/desligamento.py:227`, `:236`
- **Fila 3.** R5 testa pedidos sequenciais. Dois usuários concorrentes e revogação de visibilidade ou de `ver_folha` durante o ato ainda precisam de prova específica. `app/folha/tests/test_rescisao_ato_unico.py:167`, `:195`

## 5. Quem pode

- Na gaveta, as três verificações ocorrem antes do executor e novamente sob a trava, com usuário relido. `app/folha/views_rescisao.py:184`, `:199`, `:207`
- As frases de permissão aparecem e o TXT continua exigindo `editar_folha`. `app/templates/folha/_rescisao_posicao.html:105`, `app/templates/folha/_rescisao_previa.html:55`, `app/folha/views_rescisao.py:297`
- **Fila 4.** O cadastro conserva a busca por PK sem recorte de visibilidade, comportamento anterior à obra. A gaveta aplica o recorte exigido pelo aval. `app/colaboradores/views.py:1747`, `app/folha/views_rescisao.py:187`

## 6. Caixa de confirmação da casa

- As alterações específicas do desligamento dependem de `data-desligamento`. Os demais chamadores conservam suas chamadas. `app/templates/core/_dialogo.html:248`, `:271`
- Caixa desconectada passa a cancelar ações comuns. Bater ponto mantém a exceção `naoBloquear:true` e o tratamento de falha. `app/templates/core/_dialogo.html:184`, `app/templates/ponto/bater_ponto_v2.html:359`

## 7. Aviso

- As frases correspondem ao aval, com acentuação, data brasileira, motivo, tratamento de posto ausente e botões previstos. A interpolação por atributos e `textContent` protege apóstrofos e sinais de menor. `app/templates/colaboradores/_desligar_form.html:3`, `app/templates/core/_dialogo.html:130`, `:190`, `:228`
- **Bloqueio 2.** O dia mostrado fica congelado na abertura do formulário. Depois da meia-noite, o cadastro com data vazia pode gravar o dia seguinte ao anunciado. A gaveta pode anunciar agendamento quando o servidor já efetiva. `app/templates/colaboradores/_desligar_form.html:1`, `app/templates/core/_dialogo.html:229`, `app/colaboradores/views.py:1749`, `app/folha/views_rescisao.py:214`
- O fuso configurado é America/Sao_Paulo. `app/config/settings/base.py:95`

## 8. Lista e veredito

- Sem TXT exige estado desligado, início configurado, saída a partir do início e ausência de participante vigente da mesma saída. Empresa carregada junto e participantes consultados em lote. `app/folha/services/rescisao.py:55`, `:58`, `:80`
- O predicado novo do veredito equivale ao anterior. Preserva a seleção por data, a alternativa por competência e o tratamento da repetição. `app/folha/services/rescisao_veredito.py:112`, `:144`, `:156`
- **Fila 5.** A correção de HE mantém o critério anterior, mas participantes de competências diferentes podem disputar a mesma chave pessoa/dia sem ordenação explícita. Resultado concreto divergente [nao verificado]. `app/folha/services/rescisao.py:64`, `app/folha/models.py:285`

## 9. Entre merge e recarga

- Templates novos com código velho têm proteção por rota opcional, variáveis ausentes e formulário condicionado. O cadastro conserva sua rota existente e usa o aviso do template novo. `app/templates/folha/_rescisao_posicao.html:102`, `app/templates/folha/_rescisao_lista.html:12`, `app/templates/colaboradores/editar.html:274`
- A combinação completa em execução [nao verificado].

## 10. Testes [nao verificado]

- R1–R8 cobrem os principais contratos. O c4 possui também testes próprios da conta protegida no cadastro. `app/folha/tests/test_rescisao_ato_unico.py:86`, `app/core/tests/test_chave_contas.py:453`
- **Fila 6.** R2 compara as gravações nas três datas. R6 testa as duas larguras e as duas telas, mas intercepta os envios. Falta provar o percurso real no navegador até o banco e a emissão do TXT, além dos dois bloqueios identificados. `app/folha/tests/test_rescisao_ato_unico.py:126`, `:144`, `:224`, `:262`
- **Fila 7.** X_4 apresenta 35 identificadores distintos de defeitos, embora anuncie 34. As saídas indicam os testes atingidos, mas os defeitos plantados integrais e seus motivos exatos estão [nao verificado]. X_9 informa suíte verde em outro hash, cuja correspondência está [nao verificado]. [nao verificado]

## 11. Volta atrás

- Pelo diff fornecido, a reversão restaura a implementação anterior sem migration. Desligamentos já efetuados permanecem gravados pelo executor. `app/colaboradores/services/desligamento.py:265`
- A cópia não permitiu confirmar o hash pelo Git. Reversão isolada, bateria e leitura final [nao verificado].
- Conferência feita somente em leitura. Duas janelas auxiliares excederam o limite solicitado. [nao verificado]

## 29/12 20:35 · sessao 25e298bf7924 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: bateria de selos, smoke nas duas cascas e leitura final | onde: app/core/tests/test_smoke_chromium.py:278

## 1. Aval, item por item

- **1 — Cumprido.** Miolo do ícone idêntico ao aval, letra por letra, inclusive as cores. `app/templates/base.html:143`
- **2 — Cumprido.** Menu antigo retirado, Mais conserva os três atalhos autorizados e o Painel encaminha à Folha nova. `app/templates/base.html:236`, `app/folha/views_gestao.py:278`, `app/colaboradores/views.py:2893`
- **3 — Cumprido.** As três voltas apontam para a Folha nova, respeitando a decisão sobre Rubricas. `app/templates/folha/rubricas_quadro.html:4`, `app/templates/folha/integracoes_lista.html:4`, `app/folha/views.py:660`
- **4 — Cumprido.** Manual com o acesso novo e sem o pré-requisito anterior. `app/templates/core/manual.html:186`
- **5 — Atendido pelo diff apresentado.** Reversão isolada do commit [nao verificado]. [nao verificado]
- **Complemento dos textos — Cumprido.** DP e Ausências. `app/templates/base.html:239`, `app/templates/base.html:242`
- **Complemento da permissão — Cumprido.** Folha e Holerites usam `tem_acao` com `ver_folha`. `app/core/context_processors.py:42`, `app/templates/base.html:137`, `app/templates/base.html:247`

## 2. Sobras do menu antigo

- Nenhum consumidor dos blocos removidos foi encontrado. O script permanece necessário para Exportar e Raio-X no Fechamento. `app/templates/base.html:336`, `app/templates/ponto/fechamento.html:86-87`
- O quadro Mais continua funcional e seu botão desaparece quando vazio. `app/folha/views_gestao.py:287`, `app/templates/folha/_gestao_barra.html:17`
- O atalho antigo dentro do Retrato pertence à tela preservada. `app/templates/folha/_retrato_barra.html:95`

## 3. Quem pode

- Supervisão pura fica sem os atalhos. DP e superusuário continuam vendo. `app/colaboradores/mixins.py:348`, `app/colaboradores/mixins.py:395`, `app/folha/tests/test_gestao_atalhos.py:114`
- Folha e Holerites consultam a mesma permissão exigida pelas respectivas telas. `app/folha/views_gestao.py:31`, `app/holerite/views.py:52`
- Quem somente edita consegue abrir Rubricas, mas não recebe o Voltar para a Folha. `app/folha/views.py:38`, `app/templates/folha/rubricas_quadro.html:4`
- As 26 contas editoras também possuem direito de leitura, conforme o dado fornecido. `x_3_decidido_pela_lei.md:3`

## 4. Toda página

- A consulta é preguiçosa. O colaborador comum fica fora do ramo do menu e os parciais HTMX não precisam avaliar essa variável. `app/core/context_processors.py:46`, `app/templates/base.html:125`, `app/templates/folha/_gestao_parcial.html:1`
- A casca do aplicativo já dispensa esse menu. `app/templates/base_app.html:85`
- **Fila 1.** Sem o processador, a condição ausente oculta os itens. Um caminho real de erro ou e-mail que prejudique usuário autorizado [nao verificado].

## 5. Becos sem saída

- As três telas antigas seguem acessíveis pelos endereços e pelas permissões anteriores. `app/folha/urls.py:7`, `app/folha/urls.py:29`, `app/ponto/urls.py:29`, `app/folha/views.py:122`, `app/ponto/views.py:1123`
- Exportar volta para Rubricas, com o mesmo direito de edição. Integrações e Histórico exigem leitura e voltam para a Folha. `app/templates/folha/exportar.html:6`, `app/folha/views.py:38`, `app/folha/views.py:595`, `app/folha/views.py:654`
- O retorno do Painel foi coberto pelo teste de navegação. `app/folha/tests/test_gestao_atalhos.py:148`

## 6. Texto

- As duas alterações de texto no menu correspondem ao complemento autorizado. O manual reproduz a orientação pedida. `app/templates/base.html:239-242`, `app/templates/core/manual.html:186`

## 7. Testes [nao verificado]

- Fechamento conserva as provas de recorte, competência, troca de empresa e retorno. `app/folha/tests/test_fechamento_para_folha.py:219-311`
- Os atalhos restantes, as trocas HTMX e as travas do TXT continuam cobertos. `app/folha/tests/test_gestao_atalhos.py:41-102`, `app/folha/tests/test_gestao_folha.py:247`
- A volta da tela anterior e a caracterização da barra continuam provadas. `app/folha/tests/test_gestao_volta1.py:271`, `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:242-262`
- Defeitos f1 a f5 atingem os testes de remoção e retorno. `x_4_prova.txt:10-14` [nao verificado]
- f6 e f7 atingem o teste do ícone. f8 a f11 atingem permissões e avaliação preguiçosa. `x_4_prova.txt:3-4`, `x_4_prova.txt:15-18` [nao verificado]
- f12 a f16 atingem Mais e o atalho do Painel. `x_4_prova.txt:5-9`
- A segunda prova registra 68 testes verdes e f3 vermelho pelo motivo esperado. A suíte fornecida registra 23.385 testes com resultado OK. `x_4_prova.txt:21-22`, `x_9_suite.txt:3` [nao verificado]
- A abertura das cinco funções de janeiro de 2027 está coberta. A fotografia e a conferência visual nas duas resoluções [nao verificado]. `app/folha/tests/test_gestao_atalhos.py:172`

## 8. Volta atrás

- O diff apresentado concentra as alterações de navegação, apresentação e testes, sem alteração identificada de conta, cálculo ou TXT. `app/folha/views_gestao.py:255-292`
- **Fila 2.** A cópia não possui metadados Git acessíveis. Identidade exata da revisão, teto de linhas e reversão isolada [nao verificado].

## 29/12 20:28 · sessao 853f8fd9c37f · FOLHA-GESTAO-ETAPA-4 · leitura · origem=Code

RESUMO: achado | proximo: medir com resultados anonimizados da gaveta viva | onde: app/chamados/views_resolver.py:407

## 1. Caminho real

**Folha**

- `linhas_do_retrato` entrega as linhas da foto gravada. `recortar` seleciona `f=bloqueado` e `dono=admin`. [app/folha/retrato_folha.py:135](app/folha/retrato_folha.py:135), [app/folha/retrato_folha.py:751](app/folha/retrato_folha.py:751)
- `motivo_da_gestao` entrega o motivo de cada linha. A pessoa com vários motivos conta no de maior precedência do retrato. [app/folha/retrato_folha.py:1044](app/folha/retrato_folha.py:1044), [app/folha/retrato_folha.py:1062](app/folha/retrato_folha.py:1062)
- `quadros_da_gestao` entrega os números das seis pílulas usando `recortar`. [app/folha/retrato_folha.py:1068](app/folha/retrato_folha.py:1068)

**Resolver**

- A rota `chamados:resolver_pessoa` aponta para `pessoa`, que chama `resolver.da_pessoa`. O primeiro elemento do retorno contém os casos da gaveta. [app/chamados/urls.py:33](app/chamados/urls.py:33), [app/chamados/views_resolver.py:407](app/chamados/views_resolver.py:407)
- O período entra por `de_data` e `ate_data`. Para 12/2026 deve vir de `janela_fechamento(12, 2026, empresa)`, respeitando o corte próprio da empresa. [app/chamados/views_resolver.py:114](app/chamados/views_resolver.py:114), [app/ponto/janelas.py:66](app/ponto/janelas.py:66)
- A gaveta consulta casos vivos. A página principal pode consultar a tabela lavrada. [app/chamados/services/resolver.py:292](app/chamados/services/resolver.py:292), [app/chamados/views_resolver.py:324](app/chamados/views_resolver.py:324)

## 2. Cuidados com a sonda

- `_recorte_da_barra` pode gravar a preferência de empresa do usuário. [app/folha/views_retrato.py:165](app/folha/views_retrato.py:165)
- `bin/sonda_leitura.sh` exige um arquivo pertencente ao chamador, recusa argumentos extras e executa Python no schema `juliani`. [bin/sonda_leitura.sh:68](bin/sonda_leitura.sh:68), [bin/sonda_leitura.sh:87](bin/sonda_leitura.sh:87), [bin/sonda_leitura.sh:239](bin/sonda_leitura.sh:239)
- A sonda configura a role de leitura do banco e mantém arquivos próprios de credencial e trilha. [bin/sonda_leitura.sh:132](bin/sonda_leitura.sh:132), [bin/sonda_leitura.sh:141](bin/sonda_leitura.sh:141), [bin/sonda_leitura.sh:249](bin/sonda_leitura.sh:249)

## 3. Roteiro de contagem

A função `montar_casos` permite leitura coletiva, mas a equivalência integral com a gaveta individual ainda precisa ser comprovada, inclusive na HE, que tem caminhos distintos de leitura. [app/chamados/services/resolver.py:145](app/chamados/services/resolver.py:145), [app/chamados/services/resolver.py:79](app/chamados/services/resolver.py:79)

O código abaixo consolida dados previamente anonimizados obtidos pela sessão autorizada. Usa as funções reais de recorte e contagem. A aquisição automatizada dos dados de produção por superusuário e o tempo dessa aquisição ficam pendentes. [nao verificado]

```python
from datetime import datetime
from time import monotonic
from types import SimpleNamespace

from django.utils import timezone

from folha.retrato_folha import (
    MOTIVOS_DA_GESTAO,
    linhas_do_retrato,
    quadros_da_gestao,
    recortar,
)
from chamados.services import resolver
from ponto.janelas import janela_fechamento

# Preencher com resultados anonimizados da leitura autorizada.
#
# Cada empresa deve conter:
# corte: dia de inicio da competencia
# foto_em: carimbo ISO da foto
# leitura_em: carimbo ISO da leitura dos casos
# linhas: linhas originais do retrato com colab anonimizado
# casos: mapa colab anonimizado -> casos da gaveta
#
# Cada caso conserva somente dia, lado e motivo.
# Cada pessoa examinada deve constar no mapa,
# inclusive quando sua lista de casos for vazia.

DADOS = []

if not DADOS:
    raise SystemExit("Sem dados para medir")

inicio = monotonic()
preparados = []
total_pessoas = set()
total_com_caso = set()

grupos = {"f": ["bloqueado"], "dono": ["admin"]}

for numero, dado in enumerate(DADOS, 1):
    leitura = datetime.fromisoformat(dado["leitura_em"])
    hoje = timezone.localtime(leitura).date()

    # app/ponto/janelas.py:66
    empresa = SimpleNamespace(
        dia_inicio_competencia=dado["corte"]
    )
    de, ate = janela_fechamento(12, 2026, empresa)

    # app/folha/retrato_folha.py:135,751,1068
    retrato = SimpleNamespace(linhas=dado["linhas"])
    universo = linhas_do_retrato(retrato)
    admin = recortar(universo, grupos, hoje=hoje)
    quadros = quadros_da_gestao(
        universo, grupos, competencia="12/2026",
        hoje=hoje
    )

    pessoas = {str(linha["colab"]) for linha in admin}

    if pessoas - set(dado["casos"]):
        raise SystemExit(
            f"Empresa {numero}: "
            f"faltam {len(pessoas - set(dado['casos']))} leituras"
        )

    preparados.append(
        (numero, dado, de, ate, hoje, admin, quadros, pessoas)
    )

total = sum(len(item[-1]) for item in preparados)
lidos = 0

for numero, dado, de, ate, hoje, admin, quadros, pessoas in preparados:
    com_caso = set()
    entradas = {
        "de_data": de.isoformat(),
        "ate_data": ate.isoformat(),
    }

    for pessoa in pessoas:
        if monotonic() - inicio >= 1200:
            print(f"PARADA: faltam {total - lidos} pessoas")
            raise SystemExit(2)

        # app/chamados/services/resolver.py:99,106
        casos = resolver.no_recorte(
            dado["casos"][pessoa], entradas
        )
        casos = resolver.do_quadro(
            casos, resolver.RESOLVER, ""
        )

        if casos:
            com_caso.add(pessoa)

        lidos += 1

        if lidos % 50 == 0:
            print(
                f"Lidas {lidos}/{total} "
                f"em {monotonic() - inicio:.1f}s"
            )

    print(f"\nEmpresa {numero}")
    print("Foto", dado["foto_em"])
    print("Leitura", dado["leitura_em"])
    print("Periodo", de, ate)
    print("Tabela Resolver: gaveta viva")

    soma = 0
    print("Motivo | Admin | Com caso | Zero caso")

    for nome, tipos in MOTIVOS_DA_GESTAO:
        linhas = recortar(
            admin, {"tipo": tipos}, hoje=hoje
        )
        n = len(linhas)
        com = sum(
            str(linha["colab"]) in com_caso
            for linha in linhas
        )
        soma += n
        print(f"{nome} | {n} | {com} | {n - com}")

    falta = quadros[0]["itens"][0]["numero"]

    if soma != falta:
        print(f"DIVERGE motivos={soma} Falta resolver={falta}")

    print(
        f"Total sem repetir: {len(pessoas)} | "
        f"{len(com_caso)} | {len(pessoas - com_caso)}"
    )

    total_pessoas.update(pessoas)
    total_com_caso.update(com_caso)

print(
    f"\nGeral sem repetir: {len(total_pessoas)} | "
    f"{len(total_com_caso)} | "
    f"{len(total_pessoas - total_com_caso)}"
)

print("FIM")
```

O roteiro de consolidação está sem teste executado e depende da aquisição dos resultados da gaveta pela sessão. [nao verificado] [nao verificado]

## 4. Limite da medida

Uma pessoa bloqueada na foto da manhã pode já ter sido resolvida quando a gaveta for consultada. Portanto, zero caso mede a diferença observada entre a foto e a gaveta naquele instante. [app/folha/views_retrato.py:213](app/folha/views_retrato.py:213), [app/chamados/views_resolver.py:402](app/chamados/views_resolver.py:402)

Os seis números do aval somam 336. A quantidade de pessoas com zero caso permanece **[nao verificado]**.

_8536 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
