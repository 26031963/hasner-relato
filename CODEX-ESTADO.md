# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 20:50** · publicado em **27/12/2026 20:50** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 20:50 · sessao d1b38a0d52cc · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: Code conferir suite e mutantes e sessao resolver teto | onde: app/colaboradores/services/estrutura.py:14

**Decisões**

- D-1. Import localizado em `get_postos_visiveis`. `estrutura.py` restaurado byte a byte conforme o commit indicado, com identidade de blob conferida. [mixins.py:207](app/colaboradores/mixins.py:207), [estrutura.py:14](app/colaboradores/services/estrutura.py:14).
- D-2. Seleção da seção pelo atributo correspondente, preservando a conferência e a mensagem de erro. `app/templates/core/partials/_supervisores_script.html:727`.
- D-3. Teste das quatro portas com 403 nos dois sentidos, conferindo células, cartas, fotos e trilha. Preservado o teste de visibilidade com ANA, perfil `colaborador` e permissões individuais, cujo alcance é somente ela própria. `app/ponto/tests/test_o10d_troca_na_tela.py:499`, `:524`, `app/colaboradores/mixins.py:263`, `:322`.

**R-1 — Mutante da escala**

Em `app/colaboradores/mixins.py:332`, antes:

```python
    permitidas = alvo & user.get_all_permissions()
    if 'colaboradores.rbac_editar_escalas' in permitidas and recortado_por_posto(user):
        permitidas.remove('colaboradores.rbac_editar_escalas')
    return bool(permitidas)
```

Depois:

```python
    permitidas = alvo & user.get_all_permissions()
    return bool(permitidas)
```

RED esperado em `test_P04_supervisor_de_posto_nao_troca_nem_desfaz`, na comparação com 403. `app/ponto/tests/test_o10d_troca_na_tela.py:510`. [não verificado por execução]

**R-2 — Mutante da gaveta**

Em `app/templates/core/partials/_supervisores_script.html:727`, antes:

```javascript
const nova = new DOMParser().parseFromString(html, 'text/html').querySelector(manterFormulario ? '[data-painel-campo-historico]' : '[data-painel-campo-dia]');
if (!nova?.matches(manterFormulario ? '[data-painel-campo-historico]' : '[data-painel-campo-dia]'))
  throw new Error('a atividade voltou diferente');
```

Depois:

```javascript
const nova = new DOMParser().parseFromString(html, 'text/html').querySelector('section');
if (!nova)
  throw new Error('a atividade voltou diferente');
```

Nenhum teste de navegador identificado que mate esse mutante. Os casos de falha examinados simulam HTTP 500. `app/core/tests/test_smoke_supervisao_campo.py:1273`, `:1520`, `:1524`. [não verificado por execução]

**Linhas que entram**

| Arquivo | Produção | Teste | [nao verificado]
|---|---:|---:|
| `colaboradores/mixins.py:207` | 1 | 0 |
| `colaboradores/services/estrutura.py:14` | 6 | 0 |
| `templates/core/partials/_supervisores_script.html:727` | 1 | 0 |
| `ponto/tests/test_o10d_troca_na_tela.py:499` | 0 | 24 |
| **Total** | **8** | **24** |

**Achado de teto.** A restauração literal exigida por D-1 contabiliza seis entradas no diff. Com os demais ajustes, são oito entradas de produção frente ao teto de três. Preservei a restauração expressa. `app/colaboradores/services/estrutura.py:14`.

**Conferência.** AST dos três arquivos Python e `git diff --check` passaram. Carga Django, suíte, navegador e execução dos mutantes [não verificado], conforme o rito solicitado. [nao verificado]

LEI-AKITA: juizes novos=0 | padrao=Single Source of Truth. `app/colaboradores/mixins.py:322`, `app/ponto/services/troca_de_plantao.py:32`.

## 27/12 20:50 · sessao 4791d7b3c55a · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | acoes 64 | sem citacao 10 | proximo: Ronald decidir o destino das 10 linhas sem citacao e construir sobre a F4 | onde: app/docs/CORTES.md:2931
**Critério da comparação**
- Contagem por ação distinta oferecida em cada tela, incluindo links para fluxos de gravação, alterações de estado e efeitos de gravação ao abrir uma gaveta. A gaveta `modal_fio.html` pertence à Central, que a abre em `app/templates/chamados/painel_gestao.html:563`.
- A conta inclui os links para outras telas de trabalho uma vez por entrada. Os atos internos dessas outras telas estão identificados nas respectivas linhas.
- Nas tabelas, os caminhos começam em `app/`. As referências x_1, x_2 e x_3 correspondem aos anexos fornecidos e aos cortes registrados em `app/docs/CORTES.md:2927`, `:2059` e `:2079`, respectivamente.
- **Gestor** significa staff ou integrante dos grupos gestores, conforme `chamados/views.py:31,42`. **Área** significa a autorização contextual do departamento responsável, incluindo gestor geral e a compatibilidade legada prevista em `chamados/utils.py:37-80`.
- A Resolver exige também `ver_saude_sistema`, conforme `chamados/views_resolver.py:40`.
**1. TABELA 1 — Ações que gravam, enviam ou levam a um ato**
| Ação | Tela e arquivo:linha | Rota, view e escritor | Permissão da porta | Resolver hoje | Destino |
|---|---|---|---|---|---|
| C01. Validar em lote as N coerentes / Validar estas | Central, `templates/chamados/painel_gestao.html:17`, `partials/_lote_preview.html:21,27` | `chamados/urls.py:45-47`, `views_cobrar.py:410` → `services/validacao.py:1206` | Login, gerir_chamados e supervisão, `views_cobrar.py:370` | FALTA | x_1(2), x_2(2) |
| C02. Cobrar TODOS | Central, `templates/chamados/painel_gestao.html:60-85,102` | `chamados/urls.py:41`, `views_cobrar.py:69` → push e nota `:137-149` | Login, gerir_chamados e área de cada chamado, `:72,100` | FALTA | x_1(3,6) |
| C03. Validar respostas pendentes deste chamado | Central, `templates/chamados/partials/_lista_chamados.html:82-83,152` | `chamados/urls.py:43`, `views_cobrar.py:159` → `acao_validar_pergunta`, `:239` | Login, gerir_chamados e área, `:164-175` | Parcial. Confirma uma pergunta, `services/resolver_caso.py:114-119` | **SEM CITACAO** para validar todas as respostas do chamado num clique |
| C04. Enviar push de cobrança | Central, `templates/chamados/partials/_lista_chamados.html:85`, `_js_cobranca.html:51` | `chamados/urls.py:35`, `views_cobrar.py:24` → push e nota `:50-65` | Login, gerir_chamados e área, `:25-33` | `services/resolver_caso.py:361-366` | x_1(3,6) |
| C05. Resgatar | Central, `templates/chamados/partials/_lista_chamados.html:86,127` | `chamados/urls.py:37`, `views_arquivar.py:57-102` → reabrir, levantar arquivo e nota | Login, gerir_chamados e área, `:59-66` | FALTA | FICA NA CENTRAL, x_1 EMENDA |
| C06. Nova solicitação | Central, `templates/chamados/painel_gestao.html:17` | `chamados/urls.py:12`, `views.py:151-223` → abertura local ou para colaborador, `:76-145,198` | Login, gerir_chamados para terceiro, `views.py:88` | FALTA | FICA NA CENTRAL, x_1 QUEM, x_2(5) |
| C07. Comunicados | Central, `templates/chamados/painel_gestao.html:104-105` | `comunicados/urls.py:8-13`, `views.py:105,139-207` → criar, encerrar, grupos e sininho | `_staff`, `comunicados/views.py:88` | FALTA | FICA NA CENTRAL, x_1 QUEM, x_2(5) |
| C08. HE / Gestão de HE | Central, `templates/chamados/painel_gestao.html:116-125`, `partials/_he_da_central.html:19` | `ponto/urls.py:18,20,22,25-26` → `ponto/portas/he.py:178,254`, autorização de período em `ponto/views.py:736` | Ver folha para consultar e autorizar_he para decidir, `chamados/views.py:846-858`, `ponto/views.py:508,556` | `chamados/views_resolver.py:428`, `services/resolver_he.py:91` | x_2(1,4), x_3(3). Autorizar período continua na Gestão de HE |
| C09. Abrir fio, marcando mensagens lidas | Central, `templates/chamados/partials/_lista_chamados.html:43`, `_lista_resumo.html:54,61`, `painel_gestao.html:563` | `chamados/urls.py:49`, `views.py:971-982` → `nota.marcar_lidas`, `services/nota.py:126` | Gestor, `views.py:975` | Conversa existe em `services/resolver_caso.py:345-355`. FALTA o carimbo de leitura pelo DP | **SEM CITACAO** para esse carimbo específico |
| C10. Escolher praça no Painel Situacional | Central, `templates/colaboradores/partials/botao_painel_situacional.html:3,30` | `colaboradores/urls.py:81`, `views.py:2865,2879-2883` → `PreferenciaUI.set_pref`, `models.py:212-217` | `ver_painel_situacional`, `views.py:2871` | FALTA a persistência dessa preferência | **SEM CITACAO** |
| C11. Painel Situacional, entrada para diagnóstico e regularização | Central, `templates/chamados/painel_gestao.html:17`, `templates/colaboradores/partials/_drawer_diagnostico.html:20-25` | `colaboradores/urls.py:81,86-87`, `views.py:2865,3242,3255` → `criar_regularizacao_externa`, `chamados/services/regularizacao_ext.py:234` | Ver painel, abrir calendário, pessoa visível e regularizar_batida nas respectivas portas | Espelho compartilhado em `chamados/views_resolver.py:353`. FALTA esse fluxo situacional | **SEM CITACAO**. x_1(5) nomeia outra entrada, `regularizacao_painel` |
| M01. Aplicar escala | Gaveta Central, `templates/chamados/partials/modal_fio.html:50-56` | `chamados/urls.py:49`, `views.py:1049` → `services/fio.py:881` → `proposta_no_fio.py:124` | Gestor e editar_escalas | `services/resolver_caso.py:292` | x_2(3), x_3(6) |
| M02. Recusar proposta de escala | Gaveta Central, `modal_fio.html:57-66` | Mesma rota → `services/proposta_no_fio.py:158` | Gestor e editar_escalas | `services/resolver_caso.py:293` | x_2(3), x_3(6) |
| M03. Confirmar a troca | Gaveta Central, `modal_fio.html:94`, `templates/ponto/partials/_troca_de_plantao_conferencia.html:8` | `ponto/urls.py:62`, `views_troca_de_plantao.py:92` → `services/troca_de_plantao.py:107` | Editar escalas, editar ausências e pessoas visíveis, `views_troca_de_plantao.py:38-49` | `templates/chamados/partials/_resolver_pessoa.html:153` | x_2(1), x_3(6) |
| M04. Desfazer a troca | Gaveta Central, `modal_fio.html:94`, `templates/ponto/partials/_troca_de_plantao.html:12-19` | `ponto/urls.py:63`, `views_troca_de_plantao.py:114` → `portas/celula.py:1407` | Mesma porta de permissão da troca | `templates/chamados/partials/_resolver_pessoa.html:153` | x_2(1), x_3(6) |
| M05. Aplicar HH:MM e validar | Gaveta Central, `modal_fio.html:141-147` | `chamados/urls.py:49`, `services/fio.py:952` → `acoes_disputa.py:13` → `declaracao_texto.py:670` | Gestor e área | FALTA | x_1(4) |
| M06. Conferir data | Gaveta Central, `modal_fio.html:178-183` | `chamados/urls.py:21`, `views.py:1398` → `services/validacao.py:1125` | Login e gerir_chamados | FALTA | x_1(4) |
| M07. Validar assim mesmo | Gaveta Central, `modal_fio.html:302-313` | `chamados/urls.py:49`, `services/fio.py:972-1021` → `acoes_disputa.py:19` | Gestor, área, justificativa | `services/resolver_caso.py:114-117` | x_2(1), x_3(5) |
| M08. Validar resposta, com rótulo conforme caso | Gaveta Central, `modal_fio.html:322-328` | Mesma rota → `services/acoes_disputa.py:19` | Gestor e área | `services/resolver_caso.py:119` | x_2(1), x_3(5) |
| M09. Rejeitar resposta | Gaveta Central, `modal_fio.html:335-344` | `chamados/urls.py:49`, `services/fio.py:1027-1046` → `acoes_disputa.py:84` | Gestor, área, motivo | `services/resolver_caso.py:125-127` | x_2(1), x_3(5) |
| M10. Corrigir resposta | Gaveta Central, `modal_fio.html:346-358` | Mesma rota → `services/acoes_disputa.py:368` | Gestor, área, hora e motivo | `services/resolver_caso.py:122` | x_2(1), x_3(5) |
| M11. Cobrar resposta | Gaveta Central, `modal_fio.html:394-396` | `chamados/urls.py:35`, `views_cobrar.py:24-65` | Login, gerir_chamados e área | `services/resolver_caso.py:362` | x_1(3,6) |
| M12. Regularizar disputa e fechar | Gaveta Central, `modal_fio.html:398-405` | `chamados/urls.py:49`, `services/fio.py:1050-1104` → `materializar_perguntas_validadas_da_disputa` | Gestor e área | FALTA botão | x_1(4) |
| M13. Reabrir questionário | Gaveta Central, `modal_fio.html:413-421` | `chamados/urls.py:23`, `views.py:1489-1596` → reabrir para correção ou recobrar | Gestor e gerir_chamados OU área, `:1510-1529` | FALTA | x_1(4) |
| M14. Confirmar reabertura | Gaveta Central, `modal_fio.html:437-462` | `chamados/urls.py:49`, `services/fio.py:937-970` → `acoes_disputa.py:265` → `models.py:2637` | Staff ou admin_ti, além da guarda contextual do fio | FALTA | x_1(4) |
| M15. Aceitar a batida | Gaveta Central, `modal_fio.html:551-561` | `chamados/urls.py:49`, `services/fio.py:905-925` → `acoes_chamado.py:221` | Gestor e área | `services/resolver_caso.py:184-194` | x_2(1), x_3(4) |
| M16. Aceitar com advertência | Gaveta Central, `modal_fio.html:562-572` | Mesma rota → `acoes_chamado.py:238-259` | Gestor e área | `services/resolver_caso.py:194-195` | x_2(3), x_3(4) |
| M17. Recusar a batida | Gaveta Central, `modal_fio.html:573-584` | Mesma rota → `acoes_chamado.py:301-340` | Gestor, área, batida pertencente e motivo | `services/resolver_caso.py:196-198` | x_2(3), x_3(4) |
| M18. Aceitar folga | Gaveta Central, `modal_fio.html:596-603` | `chamados/urls.py:16`, `views.py:447-452` → `services/limbo_folgas.py:66` | Gestor e área | `services/resolver_caso.py:270` | x_2(3), x_3(6) |
| M19. Confirmar cadastro errado | Gaveta Central, `modal_fio.html:612-619` | `chamados/urls.py:16`, `views.py:456-464` → `escala/regua_defesa.py:648` | Gestor e área | `services/resolver_caso.py:276` | x_2(3), x_3(6) |
| M20. Realocar para o destino sugerido | Gaveta Central, `modal_fio.html:621-628` | `chamados/urls.py:16`, `views.py:476-480` → `escala/regua_defesa.py:324` | Gestor, área e destino aceito pela porta | `services/resolver_caso.py:280` | x_2(3), x_3(6) |
| M21. Aprovar exceção e registrar batida | Gaveta Central, `modal_fio.html:644-651` | `chamados/urls.py:16`, `views.py:443-444` → `services/acoes_chamado.py:56` | Staff, gestor ou admin_ti, mais área, `views.py:48-52,435` | `services/resolver_caso.py:338-341` | x_2(3), x_3(5) |
| M22. Perguntar ao colaborador | Gaveta Central, `modal_fio.html:673-680` | `chamados/urls.py:49`, `services/fio.py:928` → `acoes_disputa.py:241` → `disputa_emissao.py:1148` | Gestor na porta atual | FALTA | x_1(4) |
| M23. Pedir confirmação ao colaborador, âncora | Gaveta Central, `modal_fio.html:689-694` | `chamados/urls.py:49`, `services/fio.py:893` → `acoes_disputa.py:209,228` | Gestor, chamado do colaborador e condições da âncora | FALTA | FICA NA CENTRAL até resolver os dois casos legados, x_2(4) |
| M24. Enviar | Gaveta Central, `modal_fio.html:702-725` | `chamados/urls.py:49`, `services/fio.py:1106-1173` → nota e push | Gestor e área | `services/resolver_caso.py:200-202` | x_1(6), x_3(7), comunicação permanece na Central por x_2(5) |
| M25. Mover para | Gaveta Central, `modal_fio.html:712-721` | Mesma rota → `services/fio.py:1152-1155`, `transicionar_com_pauta` | Gestor e área | Responder e encerrar, `services/resolver_caso.py:200-202` | FICA NA CENTRAL até etapa 3, x_2(4) |
| F01. Liberar | Fio, `templates/chamados/fio_colaborador.html:216-219` | `chamados/urls.py:51`, `views.py:1113` → `services/vinculos.py:139` | Gestor e área | FALTA | FICA NA CENTRAL até etapa 3, x_2(4), retirada prevista por baixo uso |
| F02. Assumir | Fio, `fio_colaborador.html:224-227` | Mesma rota → `services/vinculos.py:121` | Gestor e área | FALTA | FICA NA CENTRAL até etapa 3, x_2(4) |
| F03. Enviar | Fio, `fio_colaborador.html:261-282` | `chamados/urls.py:24`, `views.py:750-766` → `services/fio.py:1106-1173` | Gestor e área | `services/resolver_caso.py:200-202` | x_1(6), x_3(7) |
| F04. Assumir a apuração / Encerrar / Encerrar e arquivar | Fio, `fio_colaborador.html:270-277`, `services/verbos.py:132-146` | Mesma rota → `services/fio.py:1152-1155` | Gestor e área | Encerrar, `services/resolver_caso.py:202` | FICA NA CENTRAL até etapa 3, x_2(4) |
| F05. Disputas → Encerrar perguntas marcadas com motivo | Fio, `fio_colaborador.html:13`, `templates/chamados/disputa_admin.html:16,35` | `chamados/urls.py:25-26`, `views_disputa_admin.py:63` → `models.py:2418` | Staff ou admin_ti, `views_disputa_admin.py:38-40` | FALTA | x_1(4) |
| F06. Regularizar batidas | Fio, `fio_colaborador.html:19` | `chamados/urls.py:58-64`, `views_regularizacao.py:26,42` → `services/regularizacao_ext.py:313,351` | Gestor e supervisão, `views_regularizacao.py:21-22` | FALTA | x_1(5), entra em Mais |
| D01. Confirmar a troca | Detalhe local, `templates/chamados/detalhe_local.html:45` | `ponto/urls.py:62`, `views_troca_de_plantao.py:92` → `services/troca_de_plantao.py:107` | Editar escalas, editar ausências e pessoas visíveis | `templates/chamados/partials/_resolver_pessoa.html:153` | x_2(1), x_3(6) |
| D02. Desfazer a troca | Detalhe local, `detalhe_local.html:45` | `ponto/urls.py:63`, `views_troca_de_plantao.py:114` → `portas/celula.py:1407` | Mesma guarda da troca | `templates/chamados/partials/_resolver_pessoa.html:153` | x_2(1), x_3(6) |
| D03. Responder em Meu Atendimento | Detalhe local, `detalhe_local.html:58` | `chamados/views.py:227-244` → `urls.py:20`, `views.py:1337-1394` → `responder_pergunta_disputa_core` | Titular da pergunta viva, vínculo e formato válido | FALTA, ato do titular | FICA NO DETALHE DO COLABORADOR, x_2(7) |
| D04. Sim, confirmo a escala | Detalhe local, `detalhe_local.html:144-146` | `chamados/urls.py:16`, `views.py:490-491` → `services/acoes_chamado.py:177-220` | Titular, chamado aberto de aceite de escala | FALTA, ato do titular | FICA NO DETALHE, x_2(7) |
| D05. Não, recuso a escala | Detalhe local, `detalhe_local.html:150-152` | Mesma porta → reversão do vínculo, `colaboradores/services/vinculo.py:1103` | Titular, aceite de escala pendente | FALTA | FICA NO DETALHE, x_2(7) |
| D06. Sim, aceito a agenda | Detalhe local, `detalhe_local.html:181-186` | `chamados/urls.py:16`, `views.py:487-488` → `services/acoes_chamado.py:134` → `escala/services/agenda.py:39` | Titular da agenda proposta | FALTA | FICA NO DETALHE, x_2(7) |
| D07. Não, recuso a agenda | Detalhe local, `detalhe_local.html:190-195` | Mesma porta → `escala/services/agenda.py:45` | Titular da agenda proposta | FALTA | FICA NO DETALHE, x_2(7) |
| D08. Abrir registro e validar | Detalhe local, `detalhe_local.html:214-216` | GET `chamados/urls.py:54`, `views.py:1630-1654` → `chamado.analisar`, `models.py:893-902`, nota | `ver_ausencias` | Aprovar/rejeitar ausência existe em `services/resolver_caso.py:244-256`. Ciência automática no chamado [nao verificado] | **SEM CITACAO** para a ciência gravada pelo GET |
| D09. Aprovar exceção e registrar batida | Detalhe local, `detalhe_local.html:235-242` | `chamados/urls.py:16`, `views.py:443-444` → `services/acoes_chamado.py:56-133` | Staff, gestor ou admin_ti e área | `services/resolver_caso.py:338-341` | x_2(3), x_3(5) |
| D10. Autorizar sem advertência | Detalhe local, `detalhe_local.html:266` | `chamados/urls.py:16`, `views.py:565-566` → `services/acoes_chamado.py:221-285` | Gestor e área | `services/resolver_caso.py:184-194` | x_2(1), x_3(4). Batida sem localização permanece acessível na Central |
| D11. Autorizar e emitir advertência | Detalhe local, `detalhe_local.html:267` | Mesma porta, `acoes_chamado.py:238-259` | Gestor e área | `services/resolver_caso.py:194-195` | x_2(3), x_3(4) |
| D12. Recusar a batida | Detalhe local, `detalhe_local.html:268` | `chamados/urls.py:16`, `views.py:568-569` → `services/acoes_chamado.py:301` | Gestor, área e motivo | `services/resolver_caso.py:196-198` | x_2(3), x_3(4) |
| D13. Validar assim mesmo | Detalhe local, `templates/chamados/partials/_pergunta_card.html:81-91` | `chamados/urls.py:16`, `views.py:506-523` → `services/acoes_disputa.py:19` | Gestor, área, pergunta do cartão e motivo | `services/resolver_caso.py:114-117` | x_2(1), x_3(5) |
| D14. Validar resposta / atraso / saída antecipada | Detalhe local, `_pergunta_card.html:110-115`, `chamados/rotulos.py:140,161,167` | Mesma porta → `services/validacao.py:708` | Gestor, área e pergunta do cartão | `services/resolver_caso.py:119` | x_2(1), x_3(5) |
| D15. Rejeitar | Detalhe local, `_pergunta_card.html:129-137` | `chamados/urls.py:16`, `views.py:525-545` → `services/acoes_disputa.py:84` | Gestor, área, pergunta do cartão e motivo | `services/resolver_caso.py:125-127` | x_2(1), x_3(5) |
| D16. Regularizar disputa e tirar colaborador do limbo | Detalhe local, `detalhe_local.html:296-308` | `chamados/urls.py:16`, `views.py:494-500` → `services/acoes_disputa.py:161` | Gestor, área, disputa aberta do chamado e resolução escrita | FALTA | x_1(4) |
| D17. Reabrir questionário para o colaborador | Detalhe local, `detalhe_local.html:326-334` | `chamados/urls.py:23`, `views.py:1489-1595` | Gestor e gerir_chamados OU área | FALTA | x_1(4) |
| D18. Gerar e anexar espelho | Detalhe local, `detalhe_local.html:348-366` | `relatorios/urls.py:25-26`, `views.py:1029-1074` → `services.py:51-98` | `ver_relatorios`, `relatorios/views.py:22-25` | FALTA anexar | FICA NA CENTRAL, x_1 QUEM, x_2(5) |
| D19. Responder / Enviar | Detalhe local, `detalhe_local.html:385-408` | `chamados/urls.py:16`, `views.py:571-572` → `services/acoes_chamado.py:342-391` | Gestor e área ou titular | `services/resolver_caso.py:200-202`, pela porta do fio | x_2(1), emendado por x_3(7) |
| D20. Alterar status ao enviar | Detalhe local, `detalhe_local.html:385-408` | Mesma rota → `services/acoes_chamado.py:370-388` | Gestor e área | Encerrar em `services/resolver_caso.py:202` | FICA NA CENTRAL até etapa 3, x_2(4) |
| G01. Responder em Meu Atendimento | Detalhe GLPI, `templates/chamados/detalhe.html:50` | `chamados/urls.py:20`, `views.py:1337-1394` → resposta tipada | Titular | FALTA, ato do titular | FICA NO DETALHE, x_2(7) |
| G02. Responder / Enviar no GLPI | Detalhe GLPI, `detalhe.html:127-147`, alcançado pelo fio em `fio_colaborador.html:291-293` e pela gaveta em `modal_fio.html:735` | `chamados/urls.py:14`, `views.py:301-334` → `glpi_client.py:219-230`, POST de followup ao GLPI | Login, gestor ou titular autorizado | FALTA a porta GLPI. Responder da Resolver usa a porta local | **SEM CITACAO** para o escritor GLPI |
**Fechamento da conta da Tabela 1**
| Tela | Linhas | Total |
|---|---|---:|
| Central, controles próprios e entradas de trabalho | C01–C11 | 11 |
| Central, gaveta do fio | M01–M25 | 25 |
| Fio completo | F01–F06 | 6 |
| Detalhe local e parciais | D01–D20 | 20 |
| Detalhe GLPI | G01–G02 | 2 |
| **Total** | | **64** |
Dois controles adicionais não entram nas 64 ações porque não têm escritor. **Aplicar correção sugerida** e **Apagar a pergunta cega**, em `templates/chamados/partials/modal_fio.html:193-206`, caem em “Nada a fazer”, `chamados/services/fio.py:1174`. Ficam até a retirada prevista em x_2(4), `docs/CORTES.md:2065`.
A entrada C11 alcança também estes atos do calendário situacional compartilhado. **Validar hora**, **Trabalhou**, **Faltou**, **Justificado** e suas variantes em lote passam por `ponto/views.py:3580-3674` e `ponto/services/veredito_celula.py:261,494`. **Cobrar este dia** passa por `chamados/views_cobrar.py:340`. **Inverter tipo**, **Retratar** e **Desfazer retratação** passam por `ponto/views.py:3493,3510,3522`. **Trocar/desfazer plantão** passa por `ponto/urls.py:60-63`. **Tornar dia de trabalho** passa por `ponto/views.py:3700-3741`. A Resolver já utiliza o calendário compartilhado em `chamados/views_resolver.py:343-353`, conforme x_3(8). O atalho adicional **DP**, para abrir Pauta, aparece fora da gaveta em `templates/colaboradores/partials/_calendario_grade.html:161`. A necessidade de reproduzir o atalho situacional inteiro na Resolver está sem citação, registrada em C11.
**2. TABELA 2 — Leituras e controles da Central sem equivalente integral na Resolver**
| Ação | Tela e arquivo:linha | Rota, view e leitor | Permissão | Resolver hoje | Destino |
|---|---|---|---|---|---|
| L01. Inconsistências por posto | `templates/chamados/painel_gestao.html:17` | `colaboradores/urls.py:84`, `views.py:3326-3343` | `ver_inconsisten

[truncado em 20000 de 45573 caracteres]

## 27/12 20:48 · sessao 2026e10e1688 · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | itens 173 | sem citacao 16 | proximo: incorporar leituras omitidas e conferir as condições dos atos antes de construir | onde: app/docs/CORTES.md:2960
**TABELA 1 — Comparação das telas**
Referências da tabela: x1 = aval da etapa 3, em `app/docs/CORTES.md:2948-2964`; x2 = aval da etapa 2 fornecido; x3 = aval da etapa 1 fornecido. Os nomes abreviados de templates abaixo são relativos a `app/templates/`. Os caminhos de módulos Python e JavaScript são relativos a `app/`.
**Convenções:** L = leitura; P = leitura que pode gravar a preferência de empresa existente; G = gravação no servidor; PL = gravação de preferência no navegador. O destino FALTA significa que a funcionalidade específica ainda não está na nova.
A preferência P usa `_recorte_da_barra`, `folha/views_retrato.py:159-165`, e `PreferenciaUI.set_pref`, `colaboradores/models.py:212-216`. O retrato exige `ver_folha`, conforme `folha/views_retrato.py:296-305`. A nova usa o mesmo recorte, conforme `folha/views_gestao.py:142-145`.
**Retrato — 75 itens**
| Nº e nome na tela | Tela e arquivo:linha | Visibilidade | Leitura/gravação | Onde está na nova | Destino |
|---|---|---|---|---|---|
| R01 Competência anterior | folha/_retrato_barra.html:15 | Visível | P | folha/_gestao_barra.html:3 | x3(2) |
| R02 Competência atual | folha/_retrato_barra.html:17 | Visível | L | folha/_gestao_barra.html:4 | x3(2) |
| R03 Competência seguinte | folha/_retrato_barra.html:18 | Visível | P | folha/_gestao_barra.html:5 | x3(2) |
| R04 Atualizado | folha/_retrato_barra.html:23 | Se há atualização e não há aviso | L | folha/_gestao_barra.html:6 | x3(2) |
| R05 Aviso de retrato desatualizado | folha/_retrato_barra.html:23 | Se frescor_aviso | L | folha/_gestao_barra.html:6 | x1(4), x3(2) |
| R06 PDF | folha/_retrato_barra.html:51 | Se há href | P, retrato_pdf, folha/urls.py:37, views_retrato.py:374-402 | folha/_gestao_barra.html:7 | x3(5) |
| R07 Raio-X | folha/_retrato_barra.html:72-75 | Se há href | P, retrato_raiox, folha/urls.py:41, views_retrato.py:522-551 | folha/_gestao_barra.html:8-11 | x2(A2) |
| R08 Tela anterior | folha/_retrato_barra.html:93-95 | Visível | L | FALTA | x1(5) |
| R09 Folha — total | folha/retrato_folha.py:1017-1019 | Visível, moldura | L | folha/retrato_folha.py:1099 | x3(3) |
| R10 Entram | folha/retrato_folha.py:998-1004 | Visível inclusive zero | P | folha/retrato_folha.py:1090-1093 | x3(3) |
| R11 Bloqueados | folha/retrato_folha.py:998-1004 | Visível inclusive zero | P | Falta resolver, folha/retrato_folha.py:1091 | x3(3) |
| R12 Rescisão | folha/retrato_folha.py:1000-1004 | Visível inclusive zero | P | folha/retrato_folha.py:1093 | x3(3) |
| R13 Admin | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | folha/retrato_folha.py:1097-1098 | x3(3) |
| R14 Colab | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | Colaborador, folha/retrato_folha.py:1049,1097 | x3(3) |
| R15 Hoje | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | folha/retrato_folha.py:1097-1098, se positivo ou ativo | x3(3) |
| R16 Sem ação disponível | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | folha/retrato_folha.py:1097-1098, se positivo ou ativo | x3(3) |
| R17 Sem leitura (sistema) | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | folha/retrato_folha.py:1097-1098, se positivo ou ativo | x3(3) |
| R18 1 dia | folha/retrato_folha.py:312-313,1022-1031 | Só com Bloqueados | P | folha/retrato_folha.py:1103-1107 | x2(A2) |
| R19 2 a 5 | folha/retrato_folha.py:312-313,1022-1031 | Só com Bloqueados | P | folha/retrato_folha.py:1103-1107 | x2(A2) |
| R20 6 ou mais | folha/retrato_folha.py:312-313,1022-1031 | Só com Bloqueados | P | folha/retrato_folha.py:1103-1107 | x2(A2) |
| R21 Cadastro | folha/retrato_folha.py:312-313,1022-1031 | Só com Bloqueados | P | folha/retrato_folha.py:1103-1107 | x2(A2) |
| R22 Tipo | folha/retrato_folha.py:692-707 | Filtro por endereço, oculto na barra por GRUPOS_BARRA | P | Motivo, folha/retrato_folha.py:1035-1044,1080-1089 | x3(3) |
| R23 Legenda das cores | folha/_retrato_barra.html:132; folha/retrato_folha.py:350-359 | Visível | L | folha/_gestao_barra.html:14 | x2(A2) |
| R24 Empresa / Todas as empresas | folha/retrato_folha.html:39-47 | Visível | P | folha/_gestao_empresa.html:1-6 | x3(2) |
| R25 Dias que seguram, de | core/_filtro_campos.html:33-49 | Visível | P | folha/gestao.html:22, mesmo parcial | x3(2) |
| R26 Dias que seguram, até | core/_filtro_campos.html:50-54 | Visível | P | folha/gestao.html:22 | x3(2) |
| R27 Nomes de A a Z, de | core/_filtro_campos.html:57-69 | Visível | P | folha/gestao.html:22 | x3(2) |
| R28 Nomes de A a Z, até | core/_filtro_campos.html:66-73 | Visível | P | folha/gestao.html:22 | x3(2) |
| R29 Praça | core/_filtro_campos.html:75-83 | Visível | P | folha/gestao.html:22 | x3(2) |
| R30 Posto | core/_filtro_campos.html:85-93 | Visível | P | folha/gestao.html:22 | x3(2) |
| R31 Escala | core/_filtro_campos.html:95-103 | Visível | P | folha/gestao.html:22 | x3(2) |
| R32 Nome ou CPF | core/_filtro_campos.html:105-111 | Visível | P | folha/gestao.html:22 | x3(2) |
| R33 Número do total filtrado | core/_filtro_ativos.html:11 | Visível | L | folha/gestao.html:22 | x3(2) |
| R34 Filtro ativo e × | core/_filtro_ativos.html:12-19 | Se há filtro | P | folha/gestao.html:22 | x3(2) |
| R35 Sem filtro | core/_filtro_ativos.html:20-22 | Se não há filtro | L | folha/gestao.html:22 | x3(2) |
| R36 Limpar filtros | core/_filtro_ativos.html:24-29 | Se há filtro | P | folha/gestao.html:22 | x3(2) |
| R37 Sem retrato lavrado | folha/_retrato_lista.html:17-21 | Se não há retrato | L | folha/_gestao_lista.html:1-2 | x3(2) |
| R38 Coluna LED | folha/_retrato_lista.html:26,47 | Visível | L | folha/_gestao_lista.html:38 | x3(4), x2(A2) |
| R39 Clique no LED que filtra pelo dono ou balde | folha/_retrato_lista.html:47; folha/retrato_folha.py:676-683 | Visível quando há href | P | FALTA, folha/views_gestao.py:36 e folha/_gestao_lista.html:38 | **SEM CITACAO** |
| R40 Colaborador | folha/_retrato_lista.html:27,60-62 | Visível | L | folha/_gestao_lista.html:25,34 | x3(4) |
| R41 Nome abre gaveta | folha/_retrato_lista.html:60-62 | Visível; porta exige ver_cadastro | L, colaboradores/urls.py:48, views.py:1144-1147 | folha/_gestao_lista.html:34, somente se ver_cadastro | x3(4) |
| R42 Posto | folha/_retrato_lista.html:28,63 | Visível | L | folha/_gestao_lista.html:35 | x3(4) |
| R43 Escala | folha/_retrato_lista.html:29,64 | Visível | L | folha/_gestao_lista.html:36 | x2(A2) |
| R44 Por quê | folha/_retrato_lista.html:30,65 | Visível | L | folha/_gestao_lista.html:37,49 | x2(A1) |
| R45 Dias que seguram | folha/_retrato_lista.html:31,66 | Visível | L | folha/_gestao_lista.html:39 | x3(4) |
| R46 Nenhuma pessoa no recorte | folha/_retrato_lista.html:69 | Recorte vazio | L | folha/_gestao_lista.html:3-4,53 | x3(2) |
| R47 Ordem por balde, saldo e desempate | folha/retrato_folha.py:868-887; folha/views_retrato.py:239 | Ordem inicial | L | folha/views_gestao.py:76-83 | x2(A1) |
| R48 Total no Raio-X | folha/_retrato_raiox.html:28-29 | Gaveta aberta | L | Mesmo parcial, folha/views_gestao.py:178 | x2(A2) |
| R49 Ontem × hoje | folha/_retrato_raiox.html:31-33 | Gaveta aberta | L | Mesmo parcial | x2(A2) |
| R50 Enviadas hoje | folha/_retrato_raiox.html:41 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R51 Enviadas 7d | folha/_retrato_raiox.html:41 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R52 Abertas hoje | folha/_retrato_raiox.html:42 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R53 Abertas 7d | folha/_retrato_raiox.html:42 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R54 Respondidas hoje | folha/_retrato_raiox.html:43 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R55 Respondidas 7d | folha/_retrato_raiox.html:43 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R56 Tipo e quantidade | folha/_retrato_raiox.html:54-55 | Se há grupo | L | Mesmo parcial | x2(A2) |
| R57 LED do Raio-X | folha/_retrato_raiox.html:67 | Se há linha | L | Mesmo parcial | x2(A2) |
| R58 Nome abre gaveta | folha/_retrato_raiox.html:68-72 | Se há linha | L | Mesmo parcial | x2(A2) |
| R59 Motivo e detalhe | folha/_retrato_raiox.html:74 | Se há linha | L | Mesmo parcial | x2(A2) |
| R60 Dias | folha/_retrato_raiox.html:74 | Se há dias | L | Mesmo parcial | x2(A2) |
| R61 Nenhuma pessoa | folha/_retrato_raiox.html:79-80 | Se não há grupos | L | Mesmo parcial | x2(A2) |
| R62 O que fazer · folha, competência | folha/_retrato_o_que_fazer.html:28 | Bloco da pessoa | L | Mesma gaveta, folha/_gestao_lista.html:34 | x3(4) |
| R63 Por quê | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1326 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R64 Depende de | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1332 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R65 O que destrava | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1334 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R66 Tipo | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1336 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R67 Dias | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1338 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R68 Datas | folha/_retrato_o_que_fazer.html:44-50 | Se há datas | L | Mesma gaveta | x3(4) |
| R69 Sem porta | folha/_retrato_o_que_fazer.html:47 | Se há dia sem porta | L | Mesma gaveta | x3(4) |
| R70 Sem leitura | folha/_retrato_o_que_fazer.html:47 | Se há dia sem leitura | L | Mesma gaveta | x3(4) |
| R71 Sem batida (rescisão) | folha/_retrato_o_que_fazer.html:57-61 | Se há informativo | L | Mesma gaveta | x3(4) |
| R72 Links por dia, data e motivo | folha/_retrato_o_que_fazer.html:67-87 | Se há porta e acesso, colaboradores/views.py:1117-1140 | L | Mesma gaveta | x3(4) |
| R73 Estado do dia e rótulo | folha/_retrato_o_que_fazer.html:92-94 | Se há rótulo | L | Mesma gaveta | x3(4) |
| R74 Legenda da gaveta | folha/_retrato_o_que_fazer.html:102 | Bloco da pessoa | L | Mesma gaveta | x2(A2) |
| R75 Folha/Exportação do menu preservando o recorte | folha/retrato_folha.html:28-29; base.html:259,346-356 | Menu, conforme acesso | L | Menu existe, FALTA transmitir o recorte de gestao-form, folha/gestao.html:1-25 | **SEM CITACAO** |
As sete entradas da legenda R23/R74 são Entram, Rescisão, Admin, Colab, Hoje, Sem ação disponível e Sem leitura (sistema). Constituem uma legenda de leitura sem interação própria, conforme `app/folha/retrato_folha.py:350-359,1343-1359` e `app/templates/folha/_retrato_legenda.html:25-29`.
Os controles gerais da gaveta, incluindo Dados, Espelho, Mensagens, Férias, Perfil, Editar, Reativar e Vincular, continuam no painel comum das duas telas, em `app/templates/colaboradores/partials/painel_colaborador.html:26-46,147-174`. As linhas R62–R74 contabilizam o bloco particular do retrato.
**Tela anterior — 98 itens**
| Nº e nome na tela | Tela e arquivo:linha | Visibilidade | Leitura/gravação | Onde está na nova | Destino |
|---|---|---|---|---|---|
| A01 Fechamento Mensal | ponto/fechamento.html:36 | Visível | L | folha/gestao.html:9, Folha | x3(1) |
| A02 Voltar | ponto/fechamento.html:8-10 | Com contexto e sem app | L | folha/gestao.html:8, mesmo mecanismo, rótulo diferente | **SEM CITACAO** |
| A03 Painel de Gestão | ponto/fechamento.html:11-12 | Sem contexto | L | folha/gestao.html:8, fallback diferente | **SEM CITACAO** |
| A04 Competência anterior | ponto/fechamento.html:37-45 | Visível | L | folha/_gestao_barra.html:3 | x3(2) |
| A05 Mês/ano atual | ponto/fechamento.html:46 | Visível | L | folha/_gestao_barra.html:4 | x3(2) |
| A06 Competência seguinte | ponto/fechamento.html:47-48 | Visível | L | folha/_gestao_barra.html:5 | x3(2) |
| A07 Empresa / Todas as empresas | ponto/fechamento.html:50-58 | Visível | L | folha/_gestao_empresa.html:1-5 | x3(2) |
| A08 Filtrar | ponto/fechamento.html:59 | Visível | L | folha/_gestao_empresa.html:1, automático | x3(2) |
| A09 Total, clique limpa filtro | ponto/fechamento.html:69,118-134 | Visível | L | FALTA total do universo anterior | **SEM CITACAO** |
| A10 Aprovados | ponto/fechamento.html:70 | Visível inclusive zero | L | FALTA | x1(2) |
| A11 Turno aberto | ponto/fechamento.html:77 | Visível inclusive zero | L | FALTA | x1(2) |
| A12 Sem ancora | ponto/fechamento.html:78 | Se positivo e empresa escolhida | L | FALTA | x1(2) |
| A13 Sem escala | ponto/fechamento.html:79 | Se positivo | L | FALTA situação | x1(2) |
| A14 † Rescisao | ponto/fechamento.html:80 | Se positivo | L | Balde da nova, folha/retrato_folha.py:1093 | x3(3) |
| A15 Sem calculo | ponto/fechamento.html:81 | Se positivo | L | FALTA | x1(2) |
| A16 Folha / Exportar | ponto/fechamento.html:88 | Visível | L | FALTA link para página | x1(5) |
| A17 Raio-X da competencia | ponto/fechamento.html:89 | Empresa escolhida | L | FALTA raiox_export | x1(5) |
| A18 Quem cobrar | ponto/fechamento.html:90 | Empresa escolhida | L | FALTA | x1(5) |
| A19 Reavaliar vazios | ponto/fechamento.html:91-98 | Visível, confirmação | G, POST ponto/urls.py:36, reavaliar_vazios, ponto/views.py:1411,1420, editar_folha | FALTA | x1(5), pela Tela anterior |
| A20 Recalcular | ponto/fechamento.html:102-111 | Visível, confirmação | G, POST ponto/urls.py:32, recalcular_fechamento, ponto/views.py:1254-1257, editar_folha | FALTA | x1(5), pela Tela anterior |
| A21 Total, card | ponto/fechamento.html:170-173 | Oculto por display:none:167 | L | FALTA total do universo anterior | **SEM CITACAO** |
| A22 Ativos | ponto/fechamento.html:171 | Oculto:167 | L | FALTA | **SEM CITACAO** |
| A23 Deslig. na janela | ponto/fechamento.html:171 | Oculto:167, se positivo | L | FALTA esta partição | **SEM CITACAO** |
| A24 Afast./ferias | ponto/fechamento.html:171 | Oculto:167, se positivo | L | FALTA | **SEM CITACAO** |
| A25 Aprovados, card | ponto/fechamento.html:174-177 | Oculto:167 | L | FALTA | x1(2) |
| A26 Pendentes, card | ponto/fechamento.html:178-181 | Oculto:167 | L | FALTA, contador antigo tem outra definição | x1(2), pela etiqueta |
| A27 Buscar... | ponto/fechamento.html:185-187 | Oculto:167 | L | Busca universal, folha/gestao.html:22,29 | NAO VEM — busca antiga, x1(6) |
| A28 Todos | ponto/fechamento.html:189 | Oculto:167 | L | FALTA lista completa daquele universo | x1(1)-(2) |
| A29 Pendente | ponto/fechamento.html:190 | Oculto:167 | L | FALTA | x1(2) |
| A30 T. Aberto | ponto/fechamento.html:191 | Oculto:167 | L | FALTA | x1(2) |
| A31 Aprovado | ponto/fechamento.html:192 | Oculto:167 | L | FALTA | x1(2) |
| A32 Com Inc. | ponto/fechamento.html:193,339-347 | Oculto:167 | L | FALTA | NAO VEM — filtro inconsistência, x1(6) |
| A33 <50% | ponto/fechamento.html:196 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A34 50–79 | ponto/fechamento.html:197 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A35 80–99 | ponto/fechamento.html:198 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A36 ✓ 100% | ponto/fechamento.html:199 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A37 Cego | ponto/fechamento.html:200 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A38 Recalcular, duplicado | ponto/fechamento.html:204-213 | Oculto:167 | G, POST ponto/urls.py:32, recalcular_fechamento, ponto/views.py:1254-1257, editar_folha | FALTA | x1(5), pela Tela anterior |
| A39 ⚠ Sem cálculo | ponto/fechamento.html:215-217 | Oculto:167, se positivo | L | FALTA | x1(2) |
| A40 ⚠ Sem escala | ponto/fechamento.html:218-220 | Oculto:167, se positivo | L | FALTA | x1(2) |
| A41 Fechar período | ponto/fechamento.html:223-234 | Oculto:167; empresa, pode_aprovar e sem tranca | G, POST ponto/urls.py:33, aprovar_fechamento, ponto/views.py:1285-1288, editar_folha | FALTA | NAO VEM — fechar mês, x1(6) |
| A42 Período fechado | ponto/fechamento.html:236-237 | Oculto:167, se trancado | L | FALTA | NAO VEM — bloco fechar/reabrir mês, x1(6) |
| A43 Motivo (obrigatório) | ponto/fechamento.html:244-245 | Oculto:167, se trancado | Campo do POST A44 | FALTA | NAO VEM — reabrir mês, x1(6) |
| A44 Reabrir período | ponto/fechamento.html:238-248 | Oculto:167, se trancado | G, POST ponto/urls.py:37, reabrir_periodo, ponto/views.py:1548-1565, reabrir_periodo | FALTA | NAO VEM — reabrir mês, x1(6) |
| A45 Mensagens e avisos do ato | ponto/fechamento.html:251-255 | Se há mensagem | L | base.html:338, retorno dos atos ainda FALTA | x1(4) |
| A46 Colaborador, nome e clique na linha | ponto/fechamento.html:263; ponto/_fech_linha.html:2-4 | Visível | L | folha/_gestao_lista.html:25,29-34 | x3(4), x2(A1) |
| A47 Caixa de seleção | ponto/_fech_linha.html:4 | Fechamento aberto | L, seleção local | FALTA | NAO VEM — aprovar selecionados, x1(6) |
| A48 † Data do desligamento | ponto/_fech_linha.html:4 | Se rescisão | L | FALTA selo e data na linha | **SEM CITACAO** |
| A49 Prontidao, %, barra e horas previstas/apuradas | ponto/fechamento.html:264; ponto/_fech_linha.html:5-13,28 | Valor quando medido; estados alternativos | L | FALTA | x1(1),(3) |
| A50 ✓ entra, espelho, sem cod, cód. inválido, rescisao, não medido | ponto/_fech_linha.html:14-26 | Conforme veredito | L | FALTA coluna do veredito | x1(1) |
| A51 Link HE sem decisão, dia e minutos | ponto/_fech_linha.html:29-32 | Se HE retida | L | FALTA link direto no detalhe, folha/_gestao_lista.html:49 | **SEM CITACAO** |
| A52 Posto | ponto/fechamento.html:265; ponto/_fech_linha.html:34 | Visível | L | folha/_gestao_lista.html:35 | x3(4) |
| A53 Escala e A definir | ponto/fechamento.html:266; ponto/_fech_linha.html:40-46 | Visível | L | folha/_gestao_lista.html:36 | x2(A2) |
| A54 Causa provavel, com evidência | ponto/fechamento.html:267; ponto/_fech_linha.html:35-39 | Valor quando há causa | L | FALTA | x1(1),(3) |
| A55 Trabalhadas | ponto/fechamento.html:268; ponto/_fech_linha.html:49 | Visível | L | folha/_gestao_lista.html:44, na pessoa aberta | x1(1), x2(A2) |
| A56 Noturnas | ponto/fechamento.html:269; ponto/_fech_linha.html:50 | Visível | L | folha/_gestao_lista.html:45, na pessoa aberta | x1(1), x2(A2) |
| A57 Extras | ponto/fechamento.html:270; ponto/_fech_linha.html:51 | Visível | L | folha/_gestao_lista.html:46, na pessoa aberta | x1(1), x2(A2) |
| A58 DSR | ponto/fechamento.html:271; ponto/_fech_linha.html:52 | Visível | L | folha/_gestao_lista.html:47, na pessoa aberta | x1(1), x2(A2) |
| A59 T.Ab. | ponto/fechamento.html:272; ponto/_fech_linha.html:53-57 | Visível | L | FALTA | x1(1) |
| A60 Status — Aprovado, T. Aberto, Pendente, Sem dados | ponto/fechamento.html:273; ponto/_fech_linha.html:58-76 | Visível | L | FALTA | x1(1),(3) |
| A61 Reabrir pessoa | ponto/_fech_linha.html:61-68 | Aprovado e sem periodo_fechado no contexto | G, POST ponto/urls.py:35, reabrir_colaborador, ponto/views.py:1462-1468, editar_folha | FALTA | x1(4) |
| A62 Nenhum colaborador | ponto/fechamento.html:278-280 | Lista vazia | L | folha/_gestao_lista.html:3-6,53 | x2(A1) |
| A63 Carregando mais N | ponto/fechamento.html:281; ponto/_fech_lote.html:9 | Se há próximo lote | L, ponto/urls.py:30 | folha/_gestao_lista.html:55-60, paginação manual | x1(1), x2(A1) |
| A64 Ordem pior para melhor | ponto/services/fechamento_lista.py:138-143 | Ordem inicial | L | FALTA visão em colunas | x1(1) |
| A65 Ordenar pelas 11 colunas | ponto/fechamento.html:263-273; static/js/hasner-table.js:192-219 | Clique no cabeçalho | PL, localStorage:46-50,73-85, sem rota | FALTA | x1(1) |
| A66 Redimensionar coluna e ajuste por duplo clique | static/js/hasner-table.js:131-190 | Cabeçalhos sem data-fixed | PL, localStorage:46-50, sem rota | FALTA alças nos cabeçalhos novos | **SEM CITACAO** |
| A67 ← Página | static/js/hasner-table.js:318-319 | Se mais de uma página | L | folha/_gestao_lista.html:58 | x2(A1) |
| A68 Página N de N, N registros | static/js/hasner-table.js:320 | Se mais de uma página | L | folha/_gestao_lista.html:59 | x2(A1) |
| A69 → Página | stati

[truncado em 20000 de 50221 caracteres]

## 27/12 20:47 · sessao 5451cae25a04 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: A e B construídas na cópia da base `18015247e5ecd22d23f2297ad891266997065820`. REDs preparados. Certificação pendente [nao verificado].

# A — Correções do passo 2

## Decisões

- A1. O titular gestor recebe e carimba as próprias mensagens, inclusive no detalhe GLPI. A autorização reutiliza `chamados_do_colab` e o escritor `nota.marcar_lidas`. `app/chamados/views.py:248,291,586`
- A2. A abertura e ambas as gavetas compartilham `url_detalhe_chamado`. Os links das gavetas passam pelo `next_para`. `app/chamados/utils.py:4`, `app/chamados/views.py:220`, `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/templates/chamados/partials/_busca_arquivados.html:42`

## REDs e mutantes independentes

Os motivos de queda abaixo são esperados por inspeção. Execução e morte dos mutantes [nao verificado].

**A-R1 — Titular gestor pelas duas rotas**

Teste `test_gaveta_abre_local_e_ticket_com_origem`. Na BASE, o titular gestor abre o detalhe local e o carimbo permanece nulo. No GLPI, também falta a mensagem local no HTML. `app/chamados/tests/test_chamado_interno_colab.py:282`

Mutante 1, em `app/chamados/views.py:249`.

```diff
-    if request.method == 'GET' and resposta.status_code == 200 and colaborador and chamado:
+    if request.method == 'GET' and resposta.status_code == 200 and colaborador and chamado and not _is_gestor(request.user):
```

Mutante 2, em `app/chamados/views.py:291`.

```diff
-    followups_locais = []
-    if local and colaborador and (
-        not gestor or chamados_do_colab(colaborador).filter(pk=local.pk).exists()
-    ):
-        followups_locais = list(local.followups.select_related('autor_user').order_by('criado_em'))
+    followups_locais = [] if gestor else list(local.followups.select_related('autor_user').order_by('criado_em'))
```

O primeiro deve cair na conferência do carimbo. O segundo, na presença da mensagem no HTML.

**A-R2 — Guardas de leitura**

Teste `test_so_get_do_titular_autorizado_carimba`. Exercita os seis internos, gestores, POST isolado, exceção durante a renderização e resposta 503. A queda esperada na BASE é a leitura positiva pelo titular gestor ao final do teste. `app/chamados/tests/test_chamado_interno_colab.py:448`

Mutantes independentes em `app/chamados/views.py:249-253`.

```diff
-            chamado__in=chamados_do_colab(colaborador).filter(pk=chamado.pk), autor_tipo='dp_rh')
+            chamado=chamado, autor_tipo='dp_rh')
```

```diff
-    if request.method == 'GET' and resposta.status_code == 200 and colaborador and chamado:
+    if resposta.status_code == 200 and colaborador and chamado:
```

```diff
-    if request.method == 'GET' and resposta.status_code == 200 and colaborador and chamado:
+    if request.method == 'GET' and colaborador and chamado:
```

Devem cair respectivamente nos carimbos proibidos de internos/alheios, POST e resposta 503.

**A-R3 — Chegada concorrente**

Teste `test_detalhes_carimbam_apenas_fotografia_inclusive_com_chegada_concorrente`. Exercita os dois detalhes com titular comum e titular gestor. Na BASE, o escritor deixa de ser chamado no caso gestor. `app/chamados/tests/test_chamado_interno_colab.py:405`

Mutante em `app/chamados/views.py:251`.

```diff
-            lado='colaborador', pk__in=[fu.pk for fu in followups],
+            lado='colaborador',
```

Deve cair porque a segunda mensagem, criada imediatamente antes do escritor, recebe carimbo indevido.

**A-R4 — Redirecionamento da abertura GLPI**

Testes `test_glpi_ok_carimba_ticket` e `test_glpi_morto_chamado_vive`. O primeiro deve cair na BASE ao abrir o destino 404, inclusive com colisão entre ticket e PK local. O segundo é o controle do detalhe local sem GLPI. `app/chamados/tests/test_abrir_chamado_caracterizacao.py:107,118`

Mutante em `app/chamados/views.py:220`.

```diff
-        return resposta_acao(request, ok=True, msg=_registrado(local), redirect_url=url_detalhe_chamado(local.pk, local.ticket_id_glpi))
+        from django.urls import reverse
+        return resposta_acao(request, ok=True, msg=_registrado(local), redirect_url=reverse('chamados:detalhe_local', args=[local.pk]))
```

**A-R5 — Arquivados administrativo**

Teste `test_portas_dos_partials_de_chamados_preservam_a_origem`, ampliado para os dois tipos de chamado nas duas gavetas. Na BASE, o link administrativo do ticket aponta para o detalhe local. `app/core/tests/test_selo_volta_ao_contexto.py:504`

Mutante em `app/templates/chamados/partials/_busca_arquivados.html:44`.

```diff
-{% next_para detalhe herdar=True da_pagina_pai=True origem=origem_arquivo %}
+{% next_para 'chamados:detalhe_local' c.pk herdar=True da_pagina_pai=True origem=origem_arquivo %}
```

# B — Confirmação da fotografia entregue

## Decisões

- B1/B7. O GET nativo reutiliza os followups pré-carregados, recolhe os IDs DP/RH serializados e chama o escritor depois de construir a resposta. `novo` e `nao_lidos` descrevem a fotografia entregue. `app/api/views.py:1009,1117,1178`
- B2/B3. As duas portas exigem POST e compartilham a interpretação de `followup_ids`, com valores separados por vírgula ou repetidos. A unitária também restringe pelo chamado da URL. `app/chamados/views.py:1242-1270`
- B4/B5/B6. Cada caixa de mensagem nova publica seu ID. O navegador abre a aba antes do POST e retira o identificador somente após confirmação HTTP e JSON. `app/templates/chamados/partials/_card_atendimento.html:62`, `app/templates/chamados/meu_atendimento.html:156-191`

## REDs e mutantes independentes

**B-R1 — GET entrega M1**

Teste `test_get_app_carimba_so_fotografia_sem_desfazer_carimbos`. Na BASE, a leitura global anterior à serialização perde a novidade de M1 e carimba mensagens ausentes da resposta. `app/chamados/tests/test_chamado_interno_fatia2.py:210`

Mutante em `app/api/views.py:1034,1182`.

Retirar o escritor posterior:

```python
_nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colab),
                  pk__in=followup_ids, autor_tipo='dp_rh')
```

Restaurar antes da serialização:

```python
_nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colab), autor_tipo='dp_rh')
```

**B-R2 — Falha e concorrência no GET**

Teste `test_get_app_falha_na_resposta_e_chegada_concorrente`. Na BASE, uma falha na construção da resposta ocorre depois do carimbo global. `app/chamados/tests/test_chamado_interno_fatia2.py:230`

Mutante 1, em `app/api/views.py:1182`.

```diff
-    _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colab),
-                      pk__in=followup_ids, autor_tipo='dp_rh')
+    _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colab),
+                      autor_tipo='dp_rh')
```

Mutante 2, mover a chamada original do escritor para imediatamente antes de `resposta = Response({` em `app/api/views.py:1178`.

Devem cair respectivamente pelo carimbo concorrente e pelo carimbo após falha de montagem.

**B-R3 — Unitária**

Testes `test_lido_unitario_interno_404_comuns_carimbados_e_carimbos_antigos_preservados` e `test_17_marcar_lido`. Na BASE, GET responde 200 onde a regra exige 405. `app/chamados/tests/test_chamado_interno_fatia2.py:162`, `app/chamados/tests/test_views.py:210`

Mutantes independentes em `app/chamados/views.py:1248,1255`.

```diff
-@require_POST
```

```diff
-    _nota.marcar_lidas(lado='colaborador', chamado=chamado,
-                      pk__in=_followup_ids_entregues(request), autor_tipo='dp_rh')
+    _nota.marcar_lidas(lado='colaborador', chamado=chamado, autor_tipo='dp_rh')
```

O primeiro deve cair pelo GET 405 e o segundo pelas mensagens omitidas indevidamente carimbadas.

**B-R4 — Lote misto e idempotência**

Teste `test_lido_lote_misto_conta_so_comuns_preserva_internos_e_carimbos_antigos`. Na BASE, o POST com `followup_ids` devolve `n=0`, quando deve devolver `n=3`. `app/chamados/tests/test_chamado_interno_fatia2.py:179`

Mutantes independentes em `app/chamados/views.py:1266`.

```diff
-    n = _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colaborador),
-                          pk__in=_followup_ids_entregues(request), autor_tipo='dp_rh')
+    n = _nota.marcar_lidas(lado='colaborador',
+                          pk__in=_followup_ids_entregues(request), autor_tipo='dp_rh')
```

```diff
-    n = _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colaborador),
-                          pk__in=_followup_ids_entregues(request), autor_tipo='dp_rh')
+    n = _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colaborador),
+                          autor_tipo='dp_rh')
```

Mutante do escritor canônico em `app/chamados/services/nota.py:138`, somente para a sessão verificar.

```diff
-    return FollowupChamado.objects.filter(**filtro, **{campo + '__isnull': True}).update(
+    return FollowupChamado.objects.filter(**filtro).update(
```

Devem cair pela quantidade alterada, pelas notas externas à fotografia ou pela alteração dos carimbos anteriores.

**B-R5 — Fotografia vazia e chave legada**

Teste `test_fotografia_vazia_ou_ids_legados_nao_carimbam_mesmo_com_pks_iguais`. Na BASE, a unitária sem fotografia carimba a mensagem. `app/chamados/tests/test_chamado_interno_fatia2.py:199`

Mutante em `app/chamados/views.py:1243`.

```diff
-    return [int(valor) for campo in request.POST.getlist('followup_ids')
+    return [int(valor) for campo in (request.POST.getlist('followup_ids') or request.POST.getlist('ids'))
```

Deve cair porque um PK legado de chamado coincide com o PK da mensagem.

**B-R6 — Navegador, segunda mensagem e repetição**

Teste `test_leitura_por_fotografia_recarrega_e_repete_apos_falha`. Na BASE, o navegador publica IDs de chamados e conserva a deduplicação por chamado em `chamLidos`. O esperado é confirmar M1, depois M2 no mesmo cartão, repetindo após falha HTTP, de transporte, de JSON e recusa. `app/core/tests/test_tela_do_colab_navegador_chromium.py:266`

Mutante 1, reintroduzir independentemente a deduplicação persistente por chamado, em `app/templates/chamados/meu_atendimento.html:173`.

```diff
-      var ids = [];
+      var vistos = JSON.parse(localStorage.getItem('chamLidos') || '[]');
+      caixas = Array.prototype.filter.call(caixas, function(el) {
+        return vistos.indexOf(el.closest('[data-chamado-id]').dataset.chamadoId) === -1;
+      });
+      var ids = [];
```

E na confirmação:

```diff
-              caixas.forEach(function(el) { el.removeAttribute('data-followup-id'); });
+              caixas.forEach(function(el) {
+                vistos.push(el.closest('[data-chamado-id]').dataset.chamadoId); [nao verificado]
+                el.removeAttribute('data-followup-id');
+              });
+              localStorage.setItem('chamLidos', JSON.stringify(vistos));
```

Deve cair porque M2 deixa de gerar POST.

Mutante 2, mover `caixas.forEach(function(el) { el.removeAttribute('data-followup-id'); });` de dentro da confirmação para antes de `fetch`. Deve cair na repetição após erro de transporte ou HTTP.

Mutante 3, em `app/templates/chamados/meu_atendimento.html:172`.

```diff
-      var caixas = document.querySelectorAll('#aba-' + aba + ' [data-followup-id]');
+      var caixas = document.querySelectorAll('[data-followup-id]');
```

Deve cair pelo envio de mensagens da aba fechada.

Mutantes adicionais de confirmação, independentes, em `app/templates/chamados/meu_atendimento.html:182,184`.

```diff
-            if (r.ok) return r.json();
+            return r.json();
```

```diff
-            if (dados && dados.status === 'ok') {
+            if (dados) {
```

Devem cair respectivamente no HTTP recusado e no JSON com status de erro.

# Testes vizinhos alterados de propósito [nao verificado]

| Teste | Frase do aval que autoriza a alteração | [nao verificado]
|---|---|
| Detalhes e gaveta do gestor titular | “abrir a conversa marca como lida”. `app/chamados/tests/test_chamado_interno_colab.py:282,405,448` |
| Abertura GLPI e origem de Voltar | “chamado com ticket e chamado encerrado, se contam e onde abrem”. `app/chamados/tests/test_abrir_chamado_caracterizacao.py:107,118`, `app/core/tests/test_selo_volta_ao_contexto.py:504` |
| Unitária, lote e navegador | “mensagem nova em chamado ja visto na lista tambem marca”. `app/chamados/tests/test_chamado_interno_fatia2.py:162,179,199`, `app/chamados/tests/test_views.py:210`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:266` |
| GET nativo | “o carimbo do GET do app valer so para o que ele entregou”. `app/chamados/tests/test_chamado_interno_fatia2.py:210,230` |

A fixture do serializador passou a devolver diretamente os followups em memória, acompanhando a reutilização da carga prévia. A prova da disputa alheia continua presente. `app/folha/tests/test_os6_botao_do_dia_c6.py:313-326`

# Apetite

Contagem medida pelo `git diff --numstat`, separando os hunks de A e B.

| Parte | Produção entra | Produção sai | Testes entram | Testes saem | [nao verificado]
|---|---:|---:|---:|---:|
| A | 27 / 45 | 12 | 81 / 110 | 42 |
| B | 47 / 160 | 36 | 162 / 270 | 14 |
| Total | 74 | 48 | 243 | 56 |

A e B cabem nos tetos de linhas introduzidas. Os arquivos e seus sítios estão discriminados nas seções anteriores.

`git diff --check` passou. RED-CERTO, mutantes, navegador, tetos de consultas, volta intermediária, suíte inteira e efeitos em produção [nao verificado]. A certificação cabe à sessão e ao verificador. [nao verificado]

**LEI-AKITA:** origem=`app/chamados/views.py:248`, `app/api/views.py:1032`, `app/templates/chamados/meu_atendimento.html:156`; testemunha=`chamados_do_colab`, `nota.marcar_lidas`; RED=A-R1–A-R5 e B-R1–B-R6; quem-mais-le=gavetas, detalhes, GET nativo e abas de Meu Atendimento; juízes novos=0; padrão=Single Source of Truth e Single Writer Principle. `app/chamados/services/janela_colab.py:49`, `app/chamados/services/nota.py:132`

**Perguntas de lei: 0.** `app/docs/CORTES.md:2279-2281`

## 27/12 20:46 · sessao b58d8e2f13a7 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 13 | proximo: tabela da comparacao so leitura | onde: CLAUDE.md:263-269 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde | ENTRADA-DE-OBRA (2) verde (app/docs/CORTES.md:2948-2964; CLAUDE.md:263-269).

**DIVERGENCIA**

Nenhuma. As três correções resolvem D1, D2 e D3 (CLAUDE.md:213-242,263-269).

**OBSERVACAO**

- Correção 1 verde. O cálculo disparado pelo clique respeita o escopo autorizado (app/docs/CORTES.md:2953-2955; CLAUDE.md:213-215).
- Correção 2 verde. Preserva a guarda por competência e empresa (.claude/skills/dinheiro-e-exportacao/SKILL.md:36-45; app/ponto/services/fechamento.py:1951-1963).
- Correção 3 verde. A função citada é efetivamente a autoridade do universo da tela anterior (app/ponto/views.py:1137-1141,1163-1179).
- 12/2026: 609 colaboradores, 30 dias, 0 minutos alterados no pouso (x_6_texto_corrigido.txt:10-12). [nao verificado]
- 11/2026: 661 colaboradores, 31 dias, 0 minutos alterados no pouso (x_6_texto_corrigido.txt:11-12). [nao verificado]
- As duas somas por empresa fecham. A população afetada corresponde ao universo integral do juiz, com medição também na competência anterior. O limite de dez colaboradores foi superado (x_6_texto_corrigido.txt:9-14; CLAUDE.md:263-269).
- Nenhuma divergência nova. As 13 observações da x_7 seguem integralmente para o dossiê e o contrato (.claude/skills/fila-e-dossie/SKILL.md:32-35).
- Tetos de 3 e 1 voltas preservados (app/docs/CORTES.md:2960; CLAUDE.md:277-283).

**NAO VERIFICADO**

- Execução independente da sonda, cortes efetivos por empresa e identificação das três empresas do portão de entrega, diante das quatro empresas da medição [nao verificado].
- Permanecem os pontos de produção e as provas futuras indicados na x_7 e na x_8 [nao verificado].

## 27/12 20:45 · sessao 9512b711f741 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · construtor · origem=Code

RESUMO: achado | proximo: Code executar recorte, REDs e mutantes | onde: app/core/runner_quarentena.py:92

### Decisões

- **D-1.** Subteste vermelho transportado com identificação, descrição, mensagem e parâmetros preservados. `app/core/runner_quarentena.py:72`
- **D-2.** Falhas de serialização continuam propagadas. `app/core/runner_quarentena.py:96`
- **D-3.** Sete sondas reutilizam o prazo da página calculado pela sonda de referência. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:26`
- **D-4.** Driver aguarda a saída do Chromium por até dois segundos. `app/core/tests/smoke_feriado_chromium.js:69`
- **D-5.** A espera termina com o evento `exit`. Impacto no tempo dos testes verdes [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:72`
- **D-6.** Guarda do zumbi com outra thread viva preservada. `app/core/tests/test_smoke_processo_prazo.py:272`

### RED-CERTO

**R-1 — Enviar o subteste original.**

Antes:
```python
            subtest = SubtesteRemoto(subtest)
```

Mutante:
```python
            subtest = subtest
```

**R-1 — Engolir a falha.**

Antes:
```python
        super().addSubTest(test, subtest, err)
```

Mutante:
```python
        super().addSubTest(test, subtest, None)
```

Ambos cobrados por `test_subteste_com_mock_conserva_vermelho_no_paralelo`. `app/core/tests/test_contract_tblib_no_paralelo.py:51`

**R-2 — Restaurar as 300 voltas.**

Antes:
```javascript
    while (performance.now() < __PRAZO_ETAPA_MS__) {
```

Mutante:
```javascript
    for (let i = 0; i < 300; i++) {
```

Cobrado por `test_resposta_lenta_e_resposta_que_nao_chega`. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:79`

**R-3 — Sair imediatamente.**

Antes:
```javascript
    process.stderr.write('', () => process.stdout.write(JSON.stringify(veredito), () => saida.then(() => process.exit(0))));
```

Mutante:
```javascript
    process.stderr.write('', () => process.stdout.write(JSON.stringify(veredito), () => process.exit(0)));
```

**R-3 — Esperar indefinidamente.**

Antes:
```javascript
      const limite = setTimeout(resolve, 2000);
      navegador.once('exit', () => { clearTimeout(limite); resolve(); });
```

Mutante:
```javascript
      navegador.once('exit', resolve);
```

Ambos cobrados por `test_dom_aguarda_saida_do_chromium_com_limite`. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:530`

### Recorte para o Code

- `core.tests.test_contract_tblib_no_paralelo`
- `core.tests.test_quarentena`
- `core.tests.test_smoke_gaveta_carrega_uma_vez`
- `core.tests.test_smoke_resolver`
- `core.tests.test_smoke_resolver_portas`
- `core.tests.test_smoke_gaveta_do_posto`
- `core.tests.test_smoke_supervisao_campo`
- `core.tests.test_smoke_painel_campo`
- `chamados.tests.test_atalho_he_na_central`
- `colaboradores.tests.test_ui_vinculo_mostra_calendario`
- `core.tests.test_smoke_feriado_chromium_encerramento`
- `core.tests.test_smoke_processo_prazo`

**Contagem medida por `git diff --numstat`** — 160 linhas entram, 17 saem, 11 arquivos autorizados.

**Conferência estática** — `git diff --check` e análise sintática dos arquivos Python concluídos. Execução dos REDs, mutantes, suíte e sintaxe JavaScript [nao verificado], pendentes do Code. Node indisponível no ambiente da cópia. [nao verificado]

LEI-AKITA: origem=runner_quarentena.py:92; testemunha=test_smoke_resolver_portas.py:51,91; RED=test_contract_tblib_no_paralelo.py:51,test_smoke_gaveta_carrega_uma_vez.py:79,test_smoke_feriado_chromium_encerramento.py:530; quem-mais-le=sete sondas do censo; juizes novos=0; padrao=n/a (instrumento).

## 27/12 20:45 · sessao 607a149ab32b · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: registrar a reconferencia e seguir a VEZ | onde: CLAUDE.md:47 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | QUEM E COMO verde | VEZ verde | Proibido verde | Pronto verde. `x_8_segunda_conferencia.md:2`, `CLAUDE.md:46-49`. [nao verificado]

**DIVERGENCIA**

Nenhuma. `x_7_texto_corrigido.txt:12`, `CLAUDE.md:46-49`.

**OBSERVACAO**

1. **Correção 4 — verde.** A inclusão de “em 27/12/2026, comp nenhuma” satisfaz integralmente a exigência `<pessoa, dia, comp>` e preserva a data e a competência declaradas no aval. Fecha a divergência da x_9 sem alterar a decisão do Ronald. `app/docs/CORTES.md:2868-2869`, `CLAUDE.md:47`.
2. A inclusão não cria divergência nova com o aval nem com as correções 1 a 3. Permanecem os verdes anteriores e as 12 observações da x_6. `x_7_texto_corrigido.txt:3-15`, `x_9_terceira_conferencia.md:12`.

**NAO VERIFICADO**

- Medições efetivas de produção, entrega da competência 12/2026, conclusão das quatro precedências e recibo válido da reconferência [nao verificado].



## 27/12 20:45 · sessao 294ab9497361 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 15 | proximo: devolver o item (3) ao Ronald | onde: app/core/views.py:29-40
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) verde | (10) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde. [nao verificado]

### DIVERGENCIA

**D2 — Item (3), ainda aberta.** A correção 2 preserva o escritor oficial, cumprindo a LEI-AKITA 7. Entretanto, condiciona a entrega ao diário à próxima chamada daquela sessão. x_5_texto_corrigido.txt:6-12; CLAUDE.md:26-28.

Contraexemplo: a mensageria cai, a pendência fica na sessão e o administrador entra novamente. O sistema apaga a sessão anterior. A queda fica somente no log do core, contrariando «e o diario grava que caiu» e a LEI-AKITA 9. app/core/views.py:29-40; app/core/tests/test_sessao_unica.py:24-31; app/docs/CORTES.md:2895; CLAUDE.md:30-32.

**Correção mínima:** garantir a conservação e entrega da pendência independentemente do encerramento da sessão. Mantido o desenho proposto, falta a palavra de Ronald: «Aceito que a queda sem entrega confirmada, quando a sessão terminar ou nunca voltar a chamar, fique somente no log do core.» CLAUDE.md:238-243.

### OBSERVACAO

- A correção 1 continua aprovada. D1 permanece encerrada, inclusive na EMENDA. app/docs/CORTES.md:2268,2892,2901.
- Nenhuma divergência adicional identificada decorrente das correções. Permanece D2. CLAUDE.md:26-32.
- As doze observações de x_6 entram integralmente no contrato. x_6_primeira_conferencia.md:11-22.
- **13. Diário:** provar confirmação de escrita efetiva, reenvio sem duplicação após perda da confirmação e conservação da hora original. O escritor atual é best-effort e o campo temporal usa `auto_now_add`. mensageria/nucleo/diario.py:128-147; mensageria/nucleo/models.py:217.
- **14. Deploy:** o script atual recarrega as três cascas juntas. A precedência da mensageria exige prova, mantendo a compatibilidade nas duas ordens. bin/deploy.sh:335-351.
- **15. VEZ:** dois cortes posteriores acrescentam a CENTRAL-DE-ACAO-LISTA-F5 e a FOLHA-GESTAO-ETAPA-3 antes da construção do Haiku. Atualizar o rito conforme essas emendas expressas. app/docs/CORTES.md:2931,2940,2952,2961.

### NAO VERIFICADO

- Execução e resultados da medida informada, conteúdo da referência guardada, estado dos pousos e vagas, RETOMA-VAGA integral, notas e selos futuros [nao verificado].

## 27/12 20:44 · sessao bd63e2fee8ef · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 13 | proximo: seguir a comparacao so leitura e pedir dispensa literal da pergunta (2) ao Ronald | onde: CLAUDE.md:263
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde | ENTRADA-DE-OBRA (2) vermelho (CLAUDE.md:263-269). [nao verificado]

**DIVERGENCIA**

- **D3 permanece.** A correção afirma que a pergunta (2) «se registra e nao barra». A lei determina «Vale para toda abertura, LACO e BO» (CLAUDE.md:263-269). O corte literal autoriza o produto, mas não contém essa dispensa (app/docs/CORTES.md:2948-2967).
- Falta Ronald dizer expressamente: **«A pergunta (2) da ENTRADA-DE-OBRA se registra e nao barra: e pedido meu de produto.»** Há precedente literal em app/docs/CORTES.md:2751.

**OBSERVACAO**

- Correção 1 **verde**. O cálculo disparado pelo clique decorre do escopo literal autorizado. A abertura permanece lendo o retrato gravado (CLAUDE.md:213-216, app/docs/CORTES.md:2953-2955).
- Correção 2 **verde**. Preserva a proteção da competência guardada, conforme DINHEIRO item 2 e L-113. Existe função própria para consultar essa guarda por empresa, `empresas_com_competencia_guardada` (.claude/skills/dinheiro-e-exportacao/SKILL.md:36-45, app/docs/LEIS.md:161, app/ponto/services/fechamento.py:1950-1963).
- Nenhuma divergência nova nas três correções. A terceira conserva D3 (CLAUDE.md:263-269).
- As 13 observações da x_7 seguem integralmente para o dossiê e o contrato, conforme o rito de entrada (.claude/skills/fila-e-dossie/SKILL.md:32-35).

**NAO VERIFICADO**

- O alegado verde da correção 3 de CONTAS-E-SETORES. O corte foi localizado em app/docs/CORTES.md:2866, mas essa reconferência permanece [nao verificado].
- Medições de produção, entrega de 12/2026, desempenho e provas dos pousos [nao verificado].

## 27/12 20:44 · sessao f1a5ebcec691 · - · - · origem=Ronald (tmux)

Central inventariada e resultado enviado ao agente principal. Contagem de 11 entradas de gravação, envio ou acesso direto a workflow de gravação, incluindo dois efeitos implícitos de GET. Os atos internos do diagnóstico situacional e respectivos caminhos compartilhados com o espelho da Resolver foram identificados em separado. Nenhum arquivo alterado. Testes identificados por arquivo e linha, sem execução. [nao verificado]

## 27/12 20:44 · sessao 8af69292f322 · - · - · origem=Ronald (tmux)

Fio completo: 6 linhas, sendo Liberar, Assumir, Enviar, alterar status, Encerrar perguntas marcadas e Regularizar batidas. Gaveta `modal_fio` da Central: 28 linhas, contando os dois botões cegos, os dois atos da janela de troca e o efeito de marcar mensagens como lidas. O link telefônico do cabeçalho abre o discador externo, sem gravação no sistema demonstrada (`app/templates/colaboradores/partials/_cabecalho_ficha.html:9`). Inventário, permissões, sete portas, consumidores da auditoria e testes enviados ao agente principal. Nenhum arquivo alterado.

## 27/12 20:43 · sessao 0507cf8ef304 · - · - · origem=Ronald (tmux)

Inventário concluído e enviado ao agente principal. São 19 ações de `detalhe_local.html` e seus parciais, mais 2 de `detalhe.html`, contando a alteração de status na mesma submissão de resposta.
Achado relevante: a resposta no detalhe GLPI usa uma porta específica, `app/chamados/views.py:301-334` → `app/chamados/glpi_client.py:219-230`, ausente da Resolver e sem menção expressa nos avals.
A abertura do registro de ausência também grava ciência, por GET, em `app/chamados/views.py:1630-1654` e `app/chamados/models.py:893-902`.
As demais portas, permissões, destinos, recusas e testes foram encaminhados com suas referências. Nenhum arquivo foi alterado. [nao verificado]

## 27/12 20:42 · sessao 5ddf7cc2e4ec · - · - · origem=Ronald (tmux)

Inventário da tela anterior enviado ao agente principal: 96 linhas, 11 sem citação, incluindo redimensionamento com preferência local (`app/static/js/hasner-table.js:46–50,131–190`). As seis ações de gravação e suas rotas, os elementos ocultos, as diferenças de colunas e os arquivos de testes foram identificados. Nenhum arquivo foi modificado.

## 27/12 20:41 · sessao 3a77f17d8fb6 · - · - · origem=Ronald (tmux)

Retrato inventariado em 74 linhas, conforme tabela enviada ao agente principal.

Achado de leitura sem citação expressa no aval: o LED clicável que filtra pelo dono ou balde perdeu o link na nova tela. `app/templates/folha/_retrato_lista.html:47`, `app/folha/retrato_folha.py:676-683`, `app/folha/views_gestao.py:36`, `app/templates/folha/_gestao_lista.html:38`.

A preferência de empresa já tem autorização no aval da etapa 1 e escritor compartilhado em `app/folha/views_retrato.py:162-166`. Os controles da gaveta continuam no painel comum, pela mesma rota e pelas permissões existentes em `app/colaboradores/views.py:1104-1114,1143-1147,1201-1228`.

## 27/12 20:41 · sessao 91da48f3ae57 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | cabe no teto: sim | proximo: construir | onde: app/chamados/models.py:3939

## 1. Os quatro vermelhos

**a) `test_carimbo_de_acervo_pelo_ato_pedido` — defeito do teste.** [nao verificado]

Percurso das recusas, na ordem da porta:

- FORA_DO_FATO: a pergunta nasce com via vazia. `app/chamados/models.py:3206,3880`.
- SEM_LASTRO: `via_pelo_fato` não devolve `VIA_FATO_OCUPADO`. Essa recusa não se aplica. `app/chamados/juizes.py:2031-2083`, `app/chamados/models.py:3887-3891`.
- **C6: esta é a recusa.** O carimbo acrescenta o instante à resposta de acervo, ainda sem validação. O juiz passa a ler a resposta composta como respondida. `app/chamados/models.py:3916-3939`.
- A resposta é `07:00`, mas `orfao_14h` cobra a saída, cuja luz na fixture é `17:00`. A diferença excede a tolerância de cinco minutos. A pergunta continua viva. `app/chamados/tests/test_avisos_resolver_chamados.py:240-242`, `app/chamados/tests/_celula_absolve.py:7-22`, `app/chamados/juizes.py:1651-1656,2145-2160`.
- PAR_ATO_COLUNA e RETIDA ficam depois dessa devolução. `app/chamados/models.py:3945-3956`.

A mesma recusa vale para o carimbo real do ramo sem credor. Seu chamador respeita o False. A resposta humana pela porta de resposta tem outro percurso, pois grava a declaração para decisão posterior. `app/chamados/services/disputa_emissao.py:2410-2423,1700-1740`.

O teste deve comprovar a recusa com `07:00` e depois obter sucesso com `17:00`. O valor efetivamente registrado em `recusa_do_carimbo` durante a pista está [nao verificado]. [nao verificado]

**b) `test_r11_resposta_e_correcao_composta` — defeito do teste.** [nao verificado]

- O crédito das perguntas distingue respondidas e ainda não respondidas, incluindo as de conversa. `app/chamados/services/raiox.py:72-85,160-184`.
- Resposta aguardando validação tem precedência sobre cobrança ao colaborador. `app/chamados/catalogo/natureza.py:44-64`.
- O verbo `validar` pertence ao lado `resolver`. `app/chamados/services/verbos.py:22,30-49`, `app/chamados/services/resolver.py:32-47`.

**A tabela está certa.** Na primeira resposta, passa de `('cobrar', 'cobrar')` para `('validar', 'resolver')`. Na correção da conversa, permanece nesse lado. A referência e o instante da última resposta de fato continuam vazios, pela exclusão das conversas desse leitor. `app/chamados/services/resolver.py:204-235`.

O teste deve cobrar mudança na primeira resposta, estabilidade na correção e igualdade com a lista viva nas duas. `app/chamados/tests/test_avisos_resolver_chamados.py:208-231,45-58`.

**c) `test_RED_callback_real_de_retomada_desfaz` — defeito da montagem do teste.** [nao verificado]

- Segundo x_6, a volta acrescentou ao objeto sintético `colaborador_id`, `chamado_id` e `_agora_do_fecho`. Os três já estão presentes. `app/chamados/tests/test_e4b_c4_orm.py:228-230`.
- O receiver emite aviso 9 e agenda `_retomar`. Sua alteração nesta volta não consta da relação de arquivos modificados de x_6. `app/chamados/signals.py:133-164`. Comparação direta com a BASE 3a087f1cc [nao verificado].
- Como `chamado_id=None`, nasce um aviso de pessoa sem dia. A execução sintética não produz a alteração de negócio que daria alcance ao aviso. `app/chamados/models.py:1887-1894`, `app/chamados/tests/test_e4b_c4_orm.py:226-232`.
- A fotografia atribui alcance vazio ao aviso sem testemunha de negócio. A cerca registra `indeterminada` e o comando publica a primeira recusa, antes da recusa do callback. `app/chamados/services/foto_e4b.py:169-199,324-343`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:547-565`.

O callback continua sendo cobrado. Complete a tentativa sintética com uma escrita na célula do dia-alvo, de alcance conhecido, e cobre também seu desfazimento e o do aviso. `app/chamados/tests/test_e4b_c4_orm.py:218-239`.

**d) `test_RED_s143_coluna_gravada_e_a_projecao_da_validacao_vigente` — defeito do teste.** [nao verificado]

O nome ausente é `avisar_pessoas_resolver`. A função real `registrar` é executada no ambiente `env` montado pelo teste. `app/chamados/tests/test_os6_relogio_memoria.py:112-115`, `app/chamados/models.py:5385`.

O censo encontrou outros ambientes que precisam de adequação:

| Arquivo e linha | Conserto |
|---|---|
| `app/chamados/tests/test_os6_relogio_memoria.py:112` | Dublê do aviso, compartilhado pelos testes de :423-430 e pelo selo. |
| `app/chamados/tests/test_e4_expand.py:413-449` | Dublê do aviso, constantes e valor padrão de `ato_motivo` na classe DP instrumentada. |
| `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:37,56` | Dublê de `registrar` recebe `tipo_aviso`. |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:193-207` | Dublê de `registrar` recebe `tipo_aviso`. |
| `app/chamados/tests/test_e4_backfill_porta_c3.py:601,620-625` | Ambiente da porta de estado recebe `avisar_resolver`, com instante disponível no objeto sintético. |

Os executores de `carimbar` com `Mock()` em `registrar` já aceitam o argumento novo. `app/chamados/tests/test_os6_relogio_memoria.py:204,442-467`.

A âncora do mutante S143 já corresponde à chamada atual. `app/chamados/tests/test_e4c_f5_volta3_selos.py:79-84`, `app/chamados/models.py:3966-3967`.

## 2. Vizinhos para a prova

Além dos cinco módulos do censo, incluir os leitores e executores diretos identificados:

- `app/chamados/tests/test_e4c_f5_instante_c1.py:180,328`, `app/chamados/tests/test_e4c_f5_c4_red.py:116,764`, `app/chamados/tests/test_e4c_f5_voltaFINAL.py:14`.
- `app/chamados/tests/test_porta_confere_trava.py:63`, `app/chamados/tests/test_o261e_f2_fila.py:197`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:903`.
- `app/chamados/tests/test_e4c_f5_voltaB_lotes.py:124`, `app/chamados/tests/test_e4c_f5_voltaC_lotes.py:174`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:242`.
- `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:406`, `app/chamados/tests/test_e4c_f5_volta3_ausencia.py:173`.
- `app/chamados/tests/test_lista_resolver_lavrada.py:294`, `app/core/tests/test_engolir_loud.py:31`, `app/chamados/tests/test_dia_batida_c1.py:330`.
- Os dois selos C12, `app/chamados/tests/test_e4b_c12_selo.py:22`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`.

A composição nominal das baterias anteriores não veio em x_5. Quais desses módulos já rodaram está [nao verificado].

## 3. Conta das linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `test_avisos_resolver_chamados.py:208,233` | 0 | 15 |
| `test_e4b_c4_orm.py:218` | 0 | 7 |
| `test_os6_relogio_memoria.py:112` | 0 | 1 |
| `test_e4_expand.py:12,417,435` | 0 | 7 |
| `test_carimbo_colisao_d2_sem_banco.py:37` | 0 | 1 |
| `test_os6_turno_aberto_saida.py:193` | 0 | 1 |
| `test_e4_backfill_porta_c3.py:601,620` | 0 | 3 |
| **Total proposto** | **0/62** | **35/48** |

Sobram 62 linhas de produto e 13 de teste. Contagem da edição efetivamente construída [nao verificado]. [nao verificado]

## 4. PEDIDO DO CONSERTO

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2 de 4, conclusão da mesma volta.

APETITE: 1 passada, saldo de 62 linhas de produto e 48 de teste, contando somente as que entram. Proposta de 35 linhas de teste. Bloqueio na leitura devolve a obra ao Ronald. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: a pessoa valida uma resposta antiga, o aviso identifica o ato pedido, a tabela pronta acompanha a lista viva e os contratos vizinhos conservam suas cobranças. `app/chamados/tests/test_avisos_resolver_chamados.py:233-264`.

ARQUIVOS: exclusivamente os sete arquivos de teste da conta acima. [nao verificado]

leitores:
- `app/chamados/juizes.py:1619-1656` — C6 e concordância da resposta.
- `app/chamados/services/raiox.py:160-184` — crédito da resposta.
- `app/chamados/catalogo/natureza.py:44-64` — dono e verbo.
- `app/chamados/services/resolver.py:204-235` — última resposta de fato.
- `app/chamados/services/foto_e4b.py:169-199,324-343` — alcance e cerca.

escritores:
- `app/chamados/models.py:3837-3967` — carimbo.
- `app/chamados/models.py:5340-5386` — registro e aviso pelo ato pedido.
- `app/chamados/signals.py:133-164` — aviso e retomada.
- `app/chamados/services/lista_resolver_lavrada.py:370-402` — emissão.

decisoes:
- D-1. Conservar `07:00` no caso validar. No caso responder, cobrar False e `RECUSA_C6` com `07:00`, ajustar a resposta para `17:00` pela fixture, reler e cobrar sucesso, com diagnóstico da recusa. Preservar todas as cobranças dos atos e avisos. `app/chamados/tests/test_avisos_resolver_chamados.py:233-264`.
- D-2. Cobrar inicialmente `cobrar/cobrar`. Usar `mudou=not respondida` e cobrar `validar/resolver` após cada resposta, referência e instante vazios para conversa e igualdade integral na correção. Preservar as cobranças da pergunta de fato. `app/chamados/tests/test_avisos_resolver_chamados.py:208-231`.
- D-3. Dentro da tentativa sintética, alterar a ata da célula do dia com uma chave de teste. Cobrar sua ausência após rollback e a restauração da contagem de avisos, além das três cobranças existentes do callback, fila e estado. `app/chamados/tests/test_e4b_c4_orm.py:218-239`.
- D-4. Fornecer `avisar_pessoas_resolver=Mock()` ao ambiente do S143. `app/chamados/tests/test_os6_relogio_memoria.py:112`.
- D-5. Completar DP com as constantes dos atos, `MOTIVO_PROJECAO_SEM_LINHA`, `ato_motivo=''` e o Mock do aviso. Cobrar sua chamada no registro bem-sucedido. Conservar atomicidade, evento e rollback. `app/chamados/tests/test_e4_expand.py:413-449`.
- D-6. Acrescentar `tipo_aviso=None` às assinaturas dos dois dublês. Conservar seus corpos. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:37`, `app/ponto/tests/test_os6_turno_aberto_saida.py:193`.
- D-7. Completar os dois ambientes de `_gravar_estado` com o dublê do aviso e o instante do objeto sintético. `app/chamados/tests/test_e4_backfill_porta_c3.py:590-625`.

RED:
- R-1. Resposta discordante recusada pelo C6, concordante aceita com aviso 11, validação com aviso 12. Plantar classificação incondicional ou retirada da recusa. `app/chamados/tests/test_avisos_resolver_chamados.py:233`.
- R-2. Conversa muda de lado na primeira resposta e conserva o lado na correção. Plantar retirada do aviso ou da precedência de validar. `app/chamados/tests/test_avisos_resolver_chamados.py:208`.
- R-3. Callback real nomeado e tentativa integralmente desfeita. Plantar sua transferência para os callbacks permitidos. `app/chamados/services/foto_e4b.py:65`, `app/chamados/tests/test_e4b_c4_orm.py:218`.
- R-4. S143 executa a porta real e conserva a projeção da validação vigente. Plantar o mutante histórico pela âncora existente. `app/chamados/tests/test_e4c_f5_volta3_selos.py:79,120`.
- R-5. Todos os vizinhos do censo conservam as cobranças de origem. `app/chamados/tests/test_e4_expand.py:413-449`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:117`, `app/ponto/tests/test_os6_turno_aberto_saida.py:103`, `app/chamados/tests/test_e4_backfill_porta_c3.py:708`.

perguntas de lei: 0

PROIBIDO: alterar produto, alterar os selos C12, afrouxar a cerca, introduzir juiz, retirar cobrança, afrouxar, apagar ou pular teste, `except` que engula erro, relógio solto, `py_compile`, criar `__pycache__`, rodar suíte ou migrate, commit e arquivo fora de ARQUIVOS. [nao verificado]

ENTREGA: quatro vermelhos e adequações dos vizinhos, cada um com arquivo:linha, mutantes com trechos literais antes e depois, conta de inclusões por arquivo e pendências explicitadas. A sessão prova o código certo, os vizinhos e mutantes antes da leitura do verificador. Bloqueio devolve ao Ronald.

LEI-AKITA: origem=app/chamados/models.py:3966, testemunha=app/chamados/catalogo/natureza.py:44, juizes novos=0, padrao=Single Source of Truth.

## 27/12 20:41 · sessao 248d92c9ce5e · - · - · origem=Ronald (tmux)

Itens (4), (5), (7) e (8) enviados ao agente principal, com referências de arquivo e linha. Dois achados para o item (4): a tranca mensal está no molde, inclusive com ausência desse contexto nos lotes subsequentes, e reabrir não atualiza `atualizado_em`, usado pelo juiz de frescor (`app/templates/ponto/_fech_linha.html:61`, `app/ponto/views.py:1111-1118,1472-1475`, `app/ponto/services/fechamento.py:1694-1700`, `app/folha/retrato_folha.py:1648-1654`).

## 27/12 20:40 · sessao 222cf69dd3c1 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 12 | proximo: executar a medida (7) e devolver o item (3) ao Ronald | onde: app/docs/CORTES.md:2895
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) verde | (10) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde. x_6_primeira_conferencia.md:2; app/docs/CORTES.md:2268,2895.

### DIVERGENCIA

**D2 — Item (3).** Ronald determinou «e o diario grava que caiu». A correção substitui esse registro pelo log do core quando a mensageria estiver antiga ou inacessível. app/docs/CORTES.md:2895; x_5_texto_corrigido.txt:7.

A LEI-AKITA 7 determina «1 escritor canonico». Ela resolve quem escreve, mas não autoriza dispensar o registro exigido. A substituição contraria o escopo literal do aval, LEI-AKITA 9. CLAUDE.md:26-32.

O diário grava uma linha de `ConversaDoChat` com o motivo. O log do core é outro registro. mensageria/nucleo/diario.py:128-146; app/core/views_ia.py:939.

**Correção mínima, dependente da palavra de Ronald:** «Aceito que, com mensageria antiga ou inacessível, a queda fique somente no log do core, dispensado o registro no diário.» CLAUDE.md:238-243.

### OBSERVACAO

- **Correção 1 aprovada.** O ULTIMA-VOLTA autoriza expressamente a diferença decorrente de mudança cadastral entre resposta e arquivo. Fecha D1, inclusive na EMENDA, preservando a referência temporal. app/docs/CORTES.md:2268,2892,2898.
- **Correção 2 parcialmente aprovada.** Preserva o escritor oficial, mas introduz uma dispensa sem autorização. A divergência permanece restrita ao item (3). CLAUDE.md:26-32; mensageria/nucleo/copiloto.py:624-640.
- Nenhuma divergência adicional identificada nos demais itens em consequência das correções. As doze observações de x_6 devem entrar integralmente no contrato. x_6_primeira_conferencia.md:11-22.
- CONTAS-E-SETORES foi localizado nesta cópia. A precedência específica da fatia da chave está expressamente definida. app/docs/CORTES.md:2866,2903.
- A medida (7) pode seguir independentemente da divergência restante. app/docs/CORTES.md:2899,2906.

### NAO VERIFICADO

- Conteúdo da referência guardada, RETOMA-VAGA integral, estado das vagas e pousos, modelo efetivo, latência, notas, execução e selos futuros [nao verificado].

## 27/12 20:39 · sessao 307058c31575 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 11 | proximo: comparacao e dossie antes do construtor | onde: CLAUDE.md:255 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | EMENDA verde | VEZ verde no trecho verificavel | Proibido verde | Pronto verde. [nao verificado]

### DIVERGENCIA

Nenhuma comprovada entre o aval fornecido e as regras vigentes. As emendas expressas respeitam a autoridade do corte Ronald (CLAUDE.md:212-215).

### OBSERVACAO

**O1 — Link.** Usar a guarda completa da Resolver: `_is_gestor` E `ver_saude_sistema`. Numero somente do mesmo universo da lista. A espera visivel ja esta prevista (app/chamados/views_resolver.py:40, app/docs/LEIS-UI.md:12, app/docs/BACKLOG.md:3063).

**O2 — Validar varias.** A Central exige `gerir_chamados` e permissao para supervisao. Gestor geral passa, assim como usuario sem departamento declarado pela excecao legada. DP exclusivamente DP, sem essas excecoes, recebe recusa (app/chamados/views_cobrar.py:370, app/chamados/utils.py:47-81).
A guarda do POST confirma o aval. Usar essa mesma guarda para exibir o botao. O lote recebe IDs e reclassifica sob trava, portanto o contrato precisa vincular tambem a resposta efetivamente mostrada (app/chamados/services/validacao.py:1206-1269).

**O3 — Cobrar todos e Cobrar um.**
- Massa: filtra vivos, verbo Cobrar, area, competencia ainda devida, exclui sem data e deduplica por pessoa e dia (app/chamados/views_cobrar.py:76-155, app/chamados/services/cobranca_folha.py:39-80).
- Individual: exige `gerir_chamados` e area, recusa exportada/paga fora, mas admite sem data e nao exige verbo Cobrar nem estado vivo (app/chamados/views_cobrar.py:24-65). Preservar essa diferenca.
- Compartilhar a selecao da massa e corrigir a concorrencia cabe no aval. O individual tem autorizacao expressa para a cura da duplicidade, apesar da restricao anterior (app/docs/BACKLOG.md:1304,3063).
- A trava cabe sem migration: usar `PerguntaDisputa.trava_do_colaborador`, comum aos dois envios, serializando por pessoa (app/chamados/models.py:3237). A chave atual do followup distingue chamado e tipo, e nasce depois do push (app/chamados/services/nota.py:65-100).
- Para reenvio apos resultado incerto, a trava sozinha e insuficiente. Cabe reserva persistida por pessoa/dia na auditoria existente, usando sua porta estrita e a trava do dono. O contrato deve provar o comportamento quando o push sai e a resposta se perde (app/core/observ.py:94, app/core/models.py:349, app/chamados/fcm_utils.py:85-98).
- Comparar a previa pelo universo elegivel ao envio. A Resolver exclui entregues antes da lista, enquanto a Central informa tambem essas exclusoes (app/chamados/services/resolver.py:168-178, app/chamados/views_cobrar.py:108-129).

**O4 — Sete portas vivas.** Todas permitem adaptar a devolutiva, preservando as guardas abaixo.

| Ato | Porta e permissao |
|---|---|
| Reenviar questionario | `reabrir_disputa_supervisao`: gestor e (`gerir_chamados` ou area). Devolutiva em `_responder` (app/chamados/views.py:1489-1526). |
| Reabrir pela TI | `acao_reabrir_disputa_admin`: staff/admin_ti, mais guarda de area do fio (app/chamados/services/acoes_disputa.py:265, app/chamados/services/fio.py:937-970). |
| Perguntar ao colaborador | `acao_iniciar_disputa_orfaos`: gestor pela casca do fio. Agrupa orfaos da pessoa (app/chamados/views.py:971, app/chamados/services/fio.py:927-933, app/chamados/services/acoes_disputa.py:241). |
| Regularizar disputa | `processar_post_fio`: gestor e area; exige resolucao e anuencia (app/chamados/services/fio.py:937-950,1050-1099). |
| Conferir data | `conferir_data_pergunta`: `gerir_chamados`, POST, justificativa (app/chamados/views.py:1398-1427). |
| Aplicar hora da conversa | `acao_aplicar_declaracao_texto`: gestor e area pela porta do fio (app/chamados/services/acoes_disputa.py:13, app/chamados/services/fio.py:937-954). |
| Encerrar disputa | `encerrar_disputa_admin`: staff/admin_ti, motivo e perguntas escolhidas (app/chamados/views_disputa_admin.py:39-78, app/chamados/models.py:2418). |

Atencao ao alcance dos atos coletivos. Perguntar varre os orfaos da pessoa, regularizar materializa as validadas da disputa. A previa deve revelar o universo real e respeitar o filtro da gaveta (app/chamados/services/acoes_disputa.py:241-260, app/chamados/services/materializacao.py:2504, app/docs/LEIS-UI.md:12).
Regularizar e aplicar hora podem gravar batida pelas portas existentes. O proprio aval autoriza esses atos. Isso cabe no Proibido de ponto novo (app/chamados/services/materializacao.py:2504-2519, app/chamados/services/declaracao_texto.py:670-754).

**O5 — Regularizar batidas.** Porta existente, limitada a gestor com permissao de supervisao. Medir lotes de `RegularizacaoExterna.criada_em` em 90 dias (app/chamados/views_regularizacao.py:19-37, app/chamados/models.py:5472,5492).

**O6 — Auditoria.** Sim: `canal.py` interpreta toda linha `responder/ChamadoColaborador` como resposta, inclusive as do DP ja gravadas pelo detalhe. Usar `responder_admin` para o ato novo e acrescenta-lo ao leitor existente de atos de gestao. Preservar a trilha inteira da massa, inclusive ja cobrados, sem app e falhas (app/chamados/canal.py:19-50, app/chamados/services/acoes_chamado.py:354, app/core/atos_de_gestao.py:350, app/docs/CORTES.md:2061).

**O7 — Frescor.** Cabe na F4: gravar avisos, invalidar imediatamente as linhas atingidas, baixar pela fotografia reconhecida e reconstruir pelo escritor unico fora do clique. A estrutura ja existe na copia (app/chamados/models.py:5695, app/chamados/services/lista_resolver_lavrada.py:217, app/docs/BACKLOG.md:3062).

**O8 — EMENDA.** Mapa (2): recusa continua pela classe A, sem reabrir PREVIEW-REOFERECE-RECUSADA. (3): arquivados ficam. (4): regularizar disputa expressamente autorizada; regularizar batidas sem uso fica ate a etapa 3. (8): condicao expressamente emendada. Raio-X permanece ao lado da pilula antecipada, com sua retirada futura condicionada. O numero da pilula continua subordinado ao universo correto (app/docs/CORTES.md:2053-2064,2236, app/docs/LEIS.md:637, app/docs/BACKLOG.md:3063).

**O9 — VEZ.** Compativel com a precedencia literal da F4. A semana de uma porta segura o pouso do orquestrador, exigindo que as voltas passem pelo registro, e permite produto em paralelo (app/docs/BACKLOG.md:3062, app/docs/CORTES.md:2238-2245).

**O10 — ENTRADA-DE-OBRA.** (1) e (3) respondidos: faltam acoes na Resolver, pelas portas existentes. (2) a medida de atos precisa ser completada no dossie. (4) a dependencia da tabela fica dentro da mesma obra, sobre a F4. (5) teto escrito e destino apos esgotamento conformes. MENOS-E-MAIS e TRAVA JUIZ-NOVO atendidos pelo reaproveitamento das autoridades existentes (CLAUDE.md:179-183,255-279,74-76).

**O11 — Pronto e rito.** Conforme o rito informado. Incluir checador de import tardio antes da reserva da VM, feedback de acao lenta e o registro da obra no BACKLOG antes de abrir construtor (app/docs/LEIS.md:776, app/docs/LEIS-UI.md:54, .claude/skills/fila-e-dossie/SKILL.md:16-35).

### NAO VERIFICADO

- Numero dos lotes de 90 dias, pessoas e dias distintos afetados, uso humano recente do Cobrar todos. Os totais fornecidos sao de atos; ainda falta a resposta completa da ENTRADA item (2) e do PORT-11 [nao verificado].
- CONTAS-E-SETORES-2712-1925 e FOLHA-IGUAL-A-ANTIGA-2712-2015 nao localizados na copia. Preservar as precedencias mencionadas no pedido ao fechar o encaixe da VEZ [nao verificado].
- Implementacao e provas da futura F4, equivalencia das previas e comportamento concorrente apos a cura [nao verificado].

## 27/12 20:39 · sessao f9fd451cf4dd · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 3 | proximo: repor a data no PRONTO e reconferir | onde: CLAUDE.md:47
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | QUEM E COMO verde | VEZ verde | Proibido verde | Pronto vermelho. `x_8_segunda_conferencia.md:2`, `CLAUDE.md:47`. [nao verificado]

**DIVERGENCIA**

- **Correção 4 — falta residual.** A ressalva resolve a divergência material da x_8, mas a linha do PRONTO ainda omite a data original de 27/12/2026, cuja conservação foi expressamente pedida pela x_8. A LEI-AKITA 13 exige `<pessoa, dia, comp>`. Correção mínima: substituir “conta JSP06, comum” por “conta JSP06, em 27/12/2026, comp nenhuma, comum”. `x_7_texto_corrigido.txt:12`, `x_8_segunda_conferencia.md:6`, `app/docs/CORTES.md:2868-2869`, `CLAUDE.md:47`.

**OBSERVACAO**

1. **Ressalva verde.** Folha pode ser emprestada ou alcançada por cobertura autorizada, respeitando o nível Faz e o prazo da cobertura. Contas da equipe não se emprestam, nem são concedidas pela cobertura da Gerência. `app/docs/CORTES.md:2873-2876`.
2. A prova na sombra deve simular a regra da virada. Em produção, permanece a preservação dos acessos anteriores, ressalvada a fatia da chave. `app/docs/CORTES.md:2879-2883`.
3. A ressalva não cria divergência com as correções 1 a 3. Permanecem os verdes da x_8 e as 12 observações da x_6, conforme solicitado. `x_7_texto_corrigido.txt:3-14`, `x_8_segunda_conferencia.md:2`.

**NAO VERIFICADO**

- Medições efetivas de produção, entrega da competência 12/2026, conclusão das quatro precedências e recibo válido da reconferência [nao verificado].

## 27/12 20:38 · sessao a6867ce68732 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | observacoes 13 | proximo: devolver tres ajustes de texto ao Ronald e seguir a comparacao somente leitura | onde: CLAUDE.md:255
ITENS: (1) vermelho | (2) verde | (3) vermelho | (4) vermelho | (5) verde | (6) verde | (7) verde | EMENDA vermelho | VEZ verde | Proibido verde | Pronto verde. [nao verificado]

**DIVERGENCIA**

- **D1 — (1), (3) e EMENDA.** O aval autoriza a leitura de `montar_resumos` no clique, mas conserva o Proibido do x_3, «calcular no request». Essa função executa `prontidao` e `classificar_export`, inclusive cálculo de prontidão quando o previsto está invalidado. A emenda do x_3 menciona somente permissão e menu. Regra: app/docs/CORTES.md:2007. Código: app/ponto/services/fechamento_lista.py:92-100 e app/folha/export.py:1272-1284.
  - Correção mínima: «Emenda também calcular no request, exclusivamente nas leituras dos itens (1), (2) e (3), disparadas pelo clique. A abertura continua lendo o retrato gravado.»

- **D2 — (4).** «Pelas mesmas portas» deixa aberta a alteração do FechamentoMensal guardado de 09/2026. Ambas escrevem sem consultar a GUARDA_COMPETENCIA. A regra exige `!` e porta própria para tocar esse gravado (CLAUDE.md:193-195, .claude/skills/dinheiro-e-exportacao/SKILL.md:36-45, app/ponto/services/fechamento.py:39-45,1658-1700). O próprio BACKLOG registra essa deficiência como saldo (app/docs/BACKLOG.md:1553).
  - Correção mínima: «Aprovar e reabrir pela Folha ficam fora da competência protegida pela GUARDA_COMPETENCIA. Qualquer alteração nela volta ao Ronald.»

- **D3 — ENTRADA-DE-OBRA (2).** «IMPACTO: 0 colabs, 0 min, comp nenhuma no pouso» descreve efeito financeiro, mas não responde quantos colaboradores e dias são afetados pelo produto. A regra exige medição pela função real e, abaixo de dez colaboradores sem dinheiro errado exportado, determina outra saída (CLAUDE.md:263-269). [nao verificado]
  - Correção mínima: «A pergunta (2) da ENTRADA-DE-OBRA se registra e não barra, porque é pedido meu de produto.» Existe precedente literal em app/docs/CORTES.md:2745.

**OBSERVACAO**

1. **(1) e (3) — duas fontes.** As colunas antigas usam o FechamentoMensal gravado, assim como as horas da pessoa aberta na Folha. O painel lateral antigo usa `fechamento_lido`, que deriva pelos fatos do período fora da guarda. Trabalhadas, noturnas, extras, DSR, turnos abertos, inconsistências e saldo podem divergir entre gravado e lido. A divergência concreta em produção é [nao verificado]. Código: app/ponto/views.py:1015-1019, app/templates/ponto/_fech_linha.html:49-55, app/folha/views_gestao.py:95-97, app/ponto/services/fechamento.py:2277-2285.

2. **(1) e (3) — mesma leitura.** Reutilizar `montar_resumos` com o mesmo mensal gravado preserva horas, causa e turnos. O percentual pode usar a grade atual e o veredito do TXT consulta dados atuais. Não se deve prometer identidade temporal com o retrato lavrado anteriormente (app/ponto/services/fechamento_lista.py:85-136, app/folha/export.py:1220-1284).

3. **(2) — seis situações.** Aprovados: status gravado. Pendentes: mensal aberto sem turno aberto. Turno aberto: `turnos_abertos > 0`. Sem escala: ausência em `_esc_lbl`. Sem cálculo: ausência de mensal. Sem âncora: abertos cuja primeira trava é `sem_ancora_12x36`. Todas possuem fonte existente, sem necessidade demonstrada de juiz novo (app/ponto/views.py:1185-1240, app/ponto/services/fechamento_lista.py:83-118).

4. **(2) — Pendentes e precedência.** O contador antigo escondido é `len(resumos) - total_aprovados`, incluindo quem não tem cálculo. A etiqueta Pendente também alcança eventual status `exportado`, permitido pelo modelo. O aval escolhe expressamente outro recorte. O Pronto precisa conferir as etiquetas desse recorte, distinguindo-o do contador escondido (app/ponto/views.py:1224, app/templates/ponto/_fech_linha.html:58-76, app/ponto/models.py:404-415).

5. **(2) — universo e custo.** Usar `universo_da_competencia` permite incluir pessoas ausentes do retrato. Sem âncora depende do juiz executado em `montar_resumos`, que também calcula prontidão. Em Todas as empresas, essas duas leituras não rodam hoje. Contador e filtro devem consumir o mesmo recorte (app/ponto/views.py:1137,1197-1206, app/ponto/services/fechamento_lista.py:52-59,85-118, app/docs/LEIS-UI.md:12-24).

6. **(4) — permissão e trilha.** Ambas as portas exigem POST e `editar_folha`. Reabrir registra `reabrir_fech_colab`, com ator e descrição da transição, sem motivo obrigatório ou campos estruturados antes/depois. Aprovar carimba usuário e instante, sem chamada explícita a `registrar_log`. O24/O39 permanecem expressamente fora deste aval (app/ponto/views.py:1462-1545, app/core/auditoria.py:8-20, app/docs/BACKLOG.md:1502,1517).

7. **(4) — condições.** Aprovar consulta `classificar_export` sobre `fechamento_lido`: recusa turno aberto e sem âncora, dispensa conta vazia no modo individual. Reabrir exige status aprovado, mas a recusa por mês trancado foi retirada do servidor pela O44. Ela existe no template antigo. A nova tela deve preservar essa condição de apresentação e as permissões, sem inventar trava no backend (app/ponto/views.py:36,1472-1482,1508-1544, app/templates/ponto/_fech_linha.html:59-68, app/docs/LEIS-UI.md:23-45).

8. **(4) — exportada.** Entrega e tranca são fatos distintos. A aprovação em competência entregue usa `save()` integral, enquanto reabrir altera três campos do carimbo. Fora da guarda, aplica-se L-113. Na guardada, vale D2. O corte de 21/12 preserva expressamente essa proteção (app/ponto/services/fechamento.py:1658-1700,1856-1862, app/docs/LEIS.md:127,160-161, app/docs/CORTES.md:1084-1093).

9. **(4) — frescor.** Acende quando `MAX(FechamentoMensal.atualizado_em) > RetratoFolha.lavrado_em`, nas competências atual e anterior de cada empresa. Aprovar atualiza o carimbo. Reabrir usa `update_fields` sem `atualizado_em`, portanto não acende necessariamente o aviso. O retrato pode continuar marcado como atualizado após uma reabertura (app/folha/retrato_folha.py:1602-1658, app/ponto/services/fechamento.py:1665-1699, app/ponto/models.py:484, app/folha/views_retrato.py:219-221).

10. **(5), (6) e EMENDA.** Quem cobrar, a decisão sobre Recalcular/Reavaliar e fechar/reabrir o mês estão expressamente resolvidos. Recalcular alcança exportada fora da guarda. As exclusões do item (6) são autorizadas pelo próprio corte. A etapa 2 já reservava essas decisões para a etapa 3 (app/docs/CORTES.md:2230, app/ponto/views.py:1276-1285, app/docs/LEIS.md:161, app/templates/ponto/fechamento.html:167-240).

11. **(7) — juiz e acesso.** `competencia_entregue(empresa_id, mes, ano)` existe e exige TXT vigente, não invalidado, por empresa. Retirar `ver_saude_sistema` amplia o acesso à Folha e seus fragmentos, histórico e rescisões para quem tem somente `ver_folha`. As telas antigas equivalentes já cobram `ver_folha`; as escritas continuam cobrando `editar_folha`. A ampliação da entrada está expressamente autorizada no item (7) (app/folha/export.py:670-707, app/folha/views_gestao.py:26-29,189-223, app/folha/views.py:646-660, app/folha/views_rescisao.py:61-77, app/ponto/views.py:1468,1492).

12. **VEZ.** O corte pode alterar a ordem pelos seus limites literais. A semana de uma porta segura o pouso do orquestrador, e não esta obra; toda volta deve usar o registro durante a semana. O x_4 preservava a chave das Contas como pré-requisito do Haiku, convém explicitá-la no encaixe da nova VEZ (CLAUDE.md:213-216, app/docs/CORTES.md:2241-2247, app/docs/BACKLOG.md:3029).

13. **ENTRADA, MENOS-E-MAIS e rito.** Os itens (1) e (3) se sustentam pelo objetivo de substituir a tela e reutilizar portas, condicionado à tabela de comparação. O (4) exige fechar o censo de dependências no dossiê. O (5) está atendido pelos tetos de 3 e 1, com encerramento ou redução ao excedê-los. O rito de mão única informado atende às exigências, incluindo a prova nas duas cascas para o menu. O clique do Ronald está expressamente dispensado como portão (CLAUDE.md:162-184,255-286, .claude/skills/fila-e-dossie/SKILL.md:32-35, .claude/skills/front-ui/SKILL.md:15-17).

**NAO VERIFICADO**

- Os cortes CONTAS-E-SETORES-2712-1925, RESOLVER-NADA-FALTA-2712-2020 e a ordem viva posterior ao commit, incluindo F5, não foram encontrados na cópia. Eventual conflito adicional de VEZ: [nao verificado]. [nao verificado]
- Zero cliques em Recalcular/Reavaliar, impacto real, existência de linhas com status exportado, permissões efetivas dos usuários e entrega de 12/2026 nas três empresas: [nao verificado].
- Dossiê, medições, testes, desempenho e prontidão dos dois pousos: [nao verificado]. Esta conferência antecede a construção. [nao verificado]

_7638 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
