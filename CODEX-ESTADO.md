# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 16:09** · publicado em **03/12/2026 16:10** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 16:09 · sessao d237883c01fd · TELA-VOLTA-AO-CONTEXTO · censo · origem=Code

RESUMO: 75 views conferidas na cópia, 70 com perda de contexto. A c1 proposta migra 12 para `resposta_acao`, cobre as 11 do anexo com validação insuficiente e deixa 58 com pendência de contexto. `app/docs/RELATO.md:287` · `app/core/respostas.py:63` · `app/ponto/views.py:3596`

# Brief de construtor — TELA-VOLTA-AO-CONTEXTO

O censo fecha sobre as **75 views nominais do anexo**, correspondentes a **76 rotas**, porque criar e editar calendário de folgas chamam a mesma função. Nos corpos das views e nas respostas delegadas, **59** têm ao menos um redirect HTTP e **16** devolvem fragmento, render ou JSON sem redirect próprio. A contagem inclui guardas explícitas da view e deixa os redirects de autenticação dos decoradores sob seu contrato próprio. Encontrei a ida no código para **71 das 75**. Os quatro emissores pendentes estão marcados nas tabelas. A identidade Git da cópia com `7fdaec9a3`, os fluxos em execução e o uso em produção ficam [nao verificado]. `app/escala/urls.py:37` · `app/chamados/views_cobrar.py:145` · `app/core/portas_da_tela.py:103` · `app/docs/RELATO.md:287`

## Portas existentes e chamadores

| Âncora | O que faz hoje | Chamadores |
|---|---|---|
| `app/core/portas_da_tela.py:103` | `portas_do_codigo` enumera rotas que aparentam aceitar POST e coleta guarda, trilha declarada e smoke. `_e_post` usa indícios do fonte. A função serve ao inventário. | **2 chamadas de código**, `censo` e `mapa_cobertura`, e **2 chamadas em testes**. `app/core/portas_da_tela.py:53`, `app/core/portas_da_tela.py:138`, `app/core/management/commands/gerar_diagrama.py:804`, `app/core/tests/test_contract_portas.py:49`, `app/core/tests/test_selo_diagrama_do_codigo.py:310` |
| `app/core/respostas.py:20`, `app/core/respostas.py:63` | `resposta_acao` registra recusas conforme o contrato, pode reexibir um formulário recusado e devolve **204 + `HX-Trigger`** em HTMX. No clássico, emite **302** com `redirect_url`, `HTTP_REFERER` ou `/`, nessa ordem, sem validação comum nem transporte de posição. | **135 chamadas em 52 das 75 views**, incluindo aliases e callbacks locais. Na cópia inteira, **292 chamadas diretas de código de aplicação**, incluindo aliases, e **4 em testes**. Chamados 50, colaboradores 56, core 11, escala 11, férias 28, folha 19, holerite 4 e ponto 113. `app/chamados/views.py:422`, `app/chamados/views_cobrar.py:344`, `app/chamados/views_regularizacao.py:55`, `app/colaboradores/views.py:394`, `app/colaboradores/mixins.py:312`, `app/core/views.py:312`, `app/core/views_config.py:52`, `app/core/views_usuarios.py:81`, `app/escala/views.py:363`, `app/escala/views_wizard.py:111`, `app/ferias/views.py:227`, `app/folha/views.py:50`, `app/holerite/views.py:1206`, `app/ponto/views.py:3451`, `app/ponto/views_motivos_retratacao.py:54`, `app/ponto/views_tipos_ausencia.py:63`, `app/core/tests/test_resposta_acao_contrato.py:22`, `app/colaboradores/tests/test_bug109_form_nao_descarta.py:108` |
| `app/core/templatetags/nav_extras.py:37`, `app/core/templatetags/nav_extras.py:50` | `voltar` lê GET `next`/`voltar` e testa prefixo. `next_para` codifica `get_full_path()` como `next`, levando a query e o encadeamento anterior. A posição do navegador fica fora desse valor. | **6 invocações de `voltar`** e **1 de `next_para`** em templates. `app/templates/ferias/agendar_lote.html:7`, `app/templates/ferias/cancelar_admin_massa.html:7`, `app/templates/ponto/fechamento.html:5`, `app/templates/colaboradores/editar.html:13`, `app/templates/colaboradores/vincular.html:21`, `app/templates/colaboradores/detalhe.html:9`, `app/templates/relatorios/ranking_furos.html:69` |

`_safe_next` tem **1 view chamadora**, o detalhe local. `_volta_segura` do feriado tem **2 chamadas na mesma view** e já usa host e HTTPS do request. Há precedentes fora das 75 no bridge WebView e em ciência de comunicados, esta com **2 chamadores** de `_next_seguro`. `app/chamados/views.py:56` · `app/chamados/views.py:420` · `app/ponto/views.py:3602` · `app/ponto/views.py:3610` · `app/ponto/views.py:3621` · `app/core/views.py:1274` · `app/comunicados/views.py:13` · `app/comunicados/views.py:47` · `app/comunicados/views.py:65`

## ESCRITORES E LEITORES DA IDA

Na coluna de volta, números isolados referem-se ao arquivo Python da primeira coluna. Ela inclui montagem, emissão e ramos de guarda. A coluna de ida aponta o formulário, link ou JS que entrega o ato e os campos de navegação que já aparecem no caminho. `app/core/respostas.py:63` · `app/core/portas_da_tela.py:119`

### Chamados — 14

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/chamados/views.py:359` detalhe local | 420 lê `next_url` ou monta detalhe; 422, 424, 425 emitem. Cartão HX em 409–417. As ações recebem o callback em 436, 466, 470, 473, 482, 509, 526, 544, 549, 552, 555. | Chamado no path, pergunta no formulário e alvo HX `#pergunta-…`. `app/templates/chamados/detalhe_local.html:136`, `:142`, `:173`, `:182`, `:229`, `:257`, `:290`, `:379` · `app/templates/chamados/partials/_pergunta_card.html:80`, `:105`, `:124` · `app/templates/chamados/partials/modal_fio.html:588`, `:604`, `:613`, `:636`. Links para o detalhe em `app/templates/colaboradores/partials/_calendario_grade.html:114`, `app/templates/chamados/partials/_meus_arquivados.html:27`, `app/templates/chamados/partials/_busca_arquivados.html:41`. |
| `app/chamados/views.py:667` fio completo | 679/681 montam e emitem para o fio do colaborador. 698/713 entregam GET `next`/`voltar` ao link Voltar. O POST delegado também pode devolver fragmento. `app/chamados/services/fio.py:645` | `app/templates/chamados/painel_gestao.html:490` monta o fio com path e query da Central. `app/templates/chamados/fio_colaborador.html:10`, `:260` leem a volta e postam no próprio fio. `app/templates/chamados/disputa_admin.html:6` e `app/templates/chamados/regularizacao_painel.html:45` ligam ao fio. |
| `app/chamados/views.py:877` modal do fio | 935/945/959 devolvem fragmento e leem GET `modo`. Foco explícito no próximo chamado. `app/templates/chamados/partials/modal_fio.html:69`, `:543` | Colaborador no path, painel em `#fio-conteudo`. `app/templates/chamados/painel_gestao.html:495`, `:528`, `:537` · `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119` · `app/templates/chamados/partials/modal_fio.html:49`, `:56`, `:139`, `:190`, `:197`, `:298`, `:314`, `:327`, `:338`, `:390`, `:429`, `:543`, `:554`, `:565`, `:665`, `:681`, `:694`. |
| `app/chamados/views.py:1295` conferir data | 1312/1314/1317 deixam o clássico escolher Referer ou `/`. | Pergunta no path, HX sem swap. `app/templates/chamados/partials/modal_fio.html:175` |
| `app/chamados/views.py:1375` reabrir | 1396 e 1401–1402 voltam ao detalhe; 1403 devolve o modal. | `app/templates/chamados/detalhe_local.html:320` · `app/templates/chamados/partials/modal_fio.html:405`, `:410`. O modal envia `next_url`; o retorno usa o chamado do path. `app/chamados/views.py:1397` |
| `app/chamados/views_disputa_admin.py:63` encerrar | Render do resultado em 110. | Colaborador no path e `app=1` na query quando presente. `app/templates/chamados/disputa_admin.html:16` |
| `app/chamados/views_cobrar.py:145` validar inline | 150/152 redirecionam guardas ao dashboard. JSON operacional em 231, com aviso e refresh condicional no cliente. | Chamado no `data-url`. `app/templates/chamados/partials/_lista_chamados.html:82`, `:145`, `:163` |
| `app/chamados/views_cobrar.py:250` validar lote | 283 devolve JSON, e o chat insere o resultado e rola. | `refs` no JSON de ida. `app/templates/core/_copiloto.html:16`, `:166`, `:247` |
| `app/chamados/views_cobrar.py:324` cobrar dia | 332/336/341 deixam usar Referer. 342 lê POST `volta` ou monta a ficha; 344 emite. | `colab`, data e `volta` no mesmo formulário que resolve o dia, com `formaction` próprio. `app/templates/ponto/partials/_veredito_dia.html:19`, `:25` |
| `app/chamados/views_cobrar.py:390` validar lote da prévia | 396/404 devolvem fragmento no alvo da prévia. | `app/templates/chamados/partials/_lote_preview.html:21` |
| `app/chamados/views_regularizacao.py:42` criar lote | 50/51 voltam ao painel do colaborador; 55/56 abrem o editor do lote. | `app/templates/chamados/fio_colaborador.html:18` · `app/templates/chamados/regularizacao_painel.html:14`, `:38` |
| `app/chamados/views_regularizacao.py:74` mexer em item | Editor em 81/82, 89/90, 100/101, 112/113, 115/116, 118/119, 121/122, 131/132. | Lote no path e data do ato no form. `app/templates/chamados/regularizacao_editar.html:45` |
| `app/chamados/views_regularizacao.py:137` remover item | Editor em 144/145 e 148/149. | Item no path. `app/templates/chamados/regularizacao_editar.html:30` |
| `app/chamados/views_regularizacao.py:154` enviar lote | Editor em 161/162 e 164/165; painel do colaborador em 182/183. | Lote no path. `app/templates/chamados/regularizacao_editar.html:63`, `:74` |

### Colaboradores — 7

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/colaboradores/views.py:218` vincular folga | 257–264 dão aviso HX ou JSON no mesmo painel. | Colaborador no path, `hx-swap="none"`. `app/templates/colaboradores/partials/painel_vinculo.html:191` |
| `app/colaboradores/views.py:328` vincular posto | 331/333 guardas; 378/394 voltam a Vínculos no clássico. Render HX da linha em 392. | Colaborador no path e linha como alvo. `app/templates/colaboradores/partials/painel_vinculo.html:112` |
| `app/colaboradores/views.py:398` vincular escala | 410/471/478 voltam a Vínculos. 443/451/467/474 recompõem a linha. | `app/templates/colaboradores/partials/painel_vinculo.html:136`, `:176` |
| `app/colaboradores/views.py:2338` criar bloco | JSON em 2381. Cliente busca de novo o editor do dia. | `cid` e data no path. `app/templates/colaboradores/partials/agenda_edit_dia.html:176`, `:218`, `:259` |
| `app/colaboradores/views.py:2392` apagar bloco | JSON em 2412. Cliente busca de novo o editor do dia. | `cid` e bloco no path, data guardada no cliente. `app/templates/colaboradores/partials/agenda_edit_dia.html:197`, `:200`, `:218`, `:266` |
| `app/colaboradores/views.py:2417` enviar agenda | JSON em 2469; o cliente fecha o modal. | Colaborador no path. A navegação do modal usa `semana`. `app/templates/colaboradores/partials/agenda_modal.html:201`, `:204`, `:257` · `app/templates/colaboradores/vincular.html:174` |
| `app/colaboradores/views.py:3025` regularizar | 3063 volta ao Painel Situacional sem query. | Form com `cid` no path dentro do diagnóstico. O painel lê `periodo`, `plataforma`, `praca_id`, `empresa_id`, `q`. `app/templates/colaboradores/partials/_form_regularizar.html:2` · `app/templates/colaboradores/partials/_drawer_diagnostico.html:22` · `app/colaboradores/views.py:2643` |

### Ponto — 32

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/ponto/views.py:515` decidir HE | 540 monta por `voltar` ou Gestão de HE; 546/553/561 emitem. | Dia e colab do ato. `get_full_path` para a volta. `app/templates/ponto/gestao_he.html:260`, `:262`, `:422` |
| `app/ponto/views.py:565` ciência/recusa HE em lote | 588 monta; 600/615/644–645 emitem. | Lote geral ou por colab; `empresa`, `mes`, `ano`, `q` e `voltar`. `app/templates/ponto/gestao_he.html:72`, `:76`, `:143`, `:150`, `:349`, `:359` |
| `app/ponto/views.py:744` autorizar HE do período | 667/692/757 leem e retransmitem `voltar`; 759/766/773/784 emitem. A prévia também emite 721/724/730 e repassa o valor em 732. | `app/templates/ponto/gestao_he.html:170`, `:177`, `:381` · `app/templates/ponto/gestao_he_periodo_previa.html:79`, `:86`, `:96`, `:111`. A mesma origem atravessa a prévia e a confirmação. |
| `app/ponto/views.py:1258` recalcular fechamento | 1261 guarda; 1272–1274 montam `mes`, `ano`, `empresa`; 1285 emite. | `app/templates/ponto/fechamento.html:87`, `:189` · `app/templates/ponto/partials/painel_fechamento.html:116` |
| `app/ponto/views.py:1289` aprovar fechamento em lote | 1292 guarda; 1297–1299, 1353–1355, 1364–1366, 1411 montam e emitem. | `app/templates/ponto/fechamento.html:143`, `:209` |
| `app/ponto/views.py:1415` reavaliar vazios | 1425 guarda; 1429–1430, 1449–1451, 1460–1462 voltam ao fechamento. | `app/templates/ponto/fechamento.html:76` |
| `app/ponto/views.py:1466` reabrir colab | 1472 guarda; 1480–1481 e 1487–1489 voltam ao fechamento. | `app/templates/ponto/_fech_linha.html:55` |
| `app/ponto/views.py:1493` aprovar colab | 1497 guarda; 1517/1545/1548 voltam ao fechamento. | `app/templates/ponto/partials/painel_fechamento.html:86` |
| `app/ponto/views.py:1552` reabrir competência | 1555/1558 guardas; 1564–1566, 1569, 1580 voltam ao fechamento. | `app/templates/ponto/fechamento.html:223`. A tela lê `empresa`, `mes`, `ano`. `app/ponto/views.py:1133`, `:1139` |
| `app/ponto/views.py:1795` aprovar justificativas em lote | 1799/1803/1888 voltam à fila. | `app/templates/ponto/fila_justificativas.html:176` |
| `app/ponto/views.py:1891` rejeitar justificativas em lote | 1895/1900/1940 voltam à fila. | `app/templates/ponto/fila_justificativas.html:188` |
| `app/ponto/views.py:1943` aprovar justificativa | 1946/1950–1951 voltam à fila. | `jid` no path. `app/templates/ponto/partials/painel_justificativa.html:51` |
| `app/ponto/views.py:1955` rejeitar justificativa | 1958/1962–1963 voltam à fila. | `jid` no path. `app/templates/ponto/partials/painel_justificativa.html:58`. A fila lê `status`, `empresa`, `q`. `app/ponto/views.py:1732` |
| `app/ponto/views.py:3289` materializar saída | 3302 vai à fila, 3317/3319/3326 ao form, 3331/3333 escolhem e 3334 emite. | Form na URL da justificativa. `app/templates/ponto/materializar_saida_retroativa.html:7`, `:38` |
| `app/ponto/views.py:2169` anexar documento | 2182/2190/2191 voltam à lista. | Registro no path. `app/templates/ponto/partials/painel_ausencia.html:90` |
| `app/ponto/views.py:2384` aprovar ausências em lote | JSON em 2420; reload em JS. | IDs no JSON. `app/templates/ponto/ausencias.html:308`, `:312` |
| `app/ponto/views.py:2425` rejeitar ausências em lote | JSON em 2456; reload em JS. | IDs e motivo no JSON. `app/templates/ponto/ausencias.html:321`, `:325` |
| `app/ponto/views.py:2461` cancelar ausências em lote | JSON em 2500; reload em JS. | IDs no JSON. `app/templates/ponto/ausencias.html:278`, `:282` |
| `app/ponto/views.py:2505` lançar ausência | 2508 guarda; 2539/2632 voltam ao form. Recusas também renderizam em 2548/2607/2609. | Link da lista e form na própria URL. `app/templates/ponto/ausencias.html:43` · `app/templates/ponto/lancar_ausencia.html:12` |
| `app/ponto/views.py:2744` reverter rejeição | 2754 guarda; 2756 lê POST `volta` ou monta lista; 2762/2764/2768 emitem. | Form envia `volta_url`, ausente no contexto da view do painel. `app/templates/ponto/partials/painel_ausencia.html:294`, `:296` · `app/ponto/views.py:2111` |
| `app/ponto/views.py:2774` aprovar ausência | 2779/2786/2812/2832/2835/2838 voltam à lista. | Registro raiz no path. `app/templates/ponto/partials/painel_ausencia.html:323` |
| `app/ponto/views.py:2840` editar período parcial | 2844 guarda; 2846 monta lista; 2853/2854 emitem. | Registro no path. `app/templates/ponto/partials/painel_ausencia.html:311` |
| `app/ponto/views.py:2858` rejeitar ausência | 2863/2893/2896/2899 voltam à lista. | Registro raiz no path. `app/templates/ponto/partials/painel_ausencia.html:344` |
| `app/ponto/views.py:2901` cancelar ausência individual | 2907, 2911/2912, 2923/2925, 2927/2928, 2930 voltam à lista. | Rota em `app/ponto/urls.py:77`. Emissor individual [nao verificado]. |
| `app/ponto/views.py:2934` editar ausência | 2942/2946/2998–3000/3002–3007 têm retorno clássico à lista. O cliente HX salva estado do registro e recarrega a URL. | `app/templates/ponto/partials/painel_ausencia.html:148` · `app/templates/ponto/ausencias.html:201`, `:257`, `:267`, `:268`. A lista lê `mes`, `ano`, `colaborador`, `tipo`, `status`, `registro`, `de`, `ate`, `efeito`. `app/ponto/views.py:2216`, `:2231`, `:2265` |
| `app/ponto/views.py:3220` designar cobertura | 3231 delega ao JSON de `app/ponto/services/cobertura.py:189`. Cliente fecha o modal e faz refresh HX ou reload. | Titular, substituto, posto, escala e janela no JSON. `app/templates/core/painel_operacional.html:410`, `:414`, `:432`, `:433` |
| `app/ponto/views.py:3443` inverter batida | 3447 usa a saída implícita do helper; 3450 lê `volta` ou monta espelho com `colab`; 3451 emite. | Batida no path; grade usa ficha e fila de flip inclui `dias`. `app/templates/colaboradores/partials/_calendario_grade.html:134` · `app/templates/ponto/flip_fila.html:16` |
| `app/ponto/views.py:3457` retratar | 3461 usa saída implícita; 3465/3466 montam e emitem. | `app/templates/colaboradores/partials/_calendario_grade.html:134` |
| `app/ponto/views.py:3469` desfazer retratação | 3473 usa saída implícita; 3476/3477 montam e emitem. | `app/templates/colaboradores/partials/_calendario_grade.html:134` |
| `app/ponto/views.py:3482` decidir par-relâmpago | 3489 monta Cadastro × Realidade; 3499/3503 emitem. | Snapshot no path. `app/templates/escala/cadastro_x_realidade.html:35` |
| `app/ponto/views.py:3521` resolver dia/lote | 3525/3534/3536/3539 usam saída implícita. 3541 lê `volta` ou monta espelho com `colab`, `mes`, `ano`; 3572/3579 emitem. | `colab`, dia ou `datas` e `volta`. `app/templates/ponto/partials/_veredito_dia.html:17`, `:19` · `app/templates/ponto/partials/_veredito_lote_barra.html:2`, `:4` · `app/templates/colaboradores/calendario_partial.html:68` · `app/templates/colaboradores/partials/_drawer_diagnostico.html:36` |
| `app/ponto/views.py:3596` feriado vira trabalho | 3602–3607 validam/montam; 3610/3621 escolhem; 3612/3616/3624/3633/3639/3646 emitem. | `colab`, dia e `volta`. `app/templates/ponto/partials/_feriado_vira_trabalho.html:7`, `:9`. A ficha e o diagnóstico hoje fornecem a URL da ficha sem o recorte da grade. `app/colaboradores/views.py:2032`, `:2037` · `app/colaboradores/services/drawer.py:162` |

### Escala — 8

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/escala/views.py:259` desvincular colab | JSON em 282. | Lê `colab_id` em 265. Rota em `app/escala/urls.py:33`. Emissor [nao verificado]. |
| `app/escala/views.py:319` criar/editar calendário | 326/363 voltam a `request.path`; 364 volta à lista. | Links para as duas rotas e POST na URL do editor. `app/templates/escala/folga_calendarios_lista.html:8`, `:16`, `:28` · `app/templates/escala/folga_calendario_editar.html:9` · `app/templates/colaboradores/partials/painel_vinculo.html:208`, `:215` |
| `app/escala/views.py:379` aplicar calendário ao tipo | JSON em 425. | Rota em `app/escala/urls.py:39`. Emissor [nao verificado]. |
| `app/escala/views.py:459` corroborar régua | 462 delega a 451/455, que voltam a Cadastro × Realidade. | Vínculo no path. `app/templates/escala/cadastro_x_realidade.html:31` |
| `app/escala/views.py:466` realocar régua | 475 delega aos mesmos 451/455. | Vínculo no path. `app/templates/escala/cadastro_x_realidade.html:31` |
| `app/escala/views.py:479` aplicar proposta | 493/504/511 voltam à lista. | Colab no path. `app/templates/escala/cadastro_x_realidade.html:51` |
| `app/escala/views_plano_folgas.py:103` alterar célula | JSON em 156; JS repinta a própria célula. | Vínculo, `dia`, `mes`, `ano`, `tipo`. `app/templates/escala/plano_folgas.html:144`, `:147`, `:150`, `:156` |
| `app/escala/views_plano_folgas.py:161` aplicar lote | JSON em 207; JS repinta as células aceitas. | `ano`, `mes` e mudanças por vínculo/dia. `app/templates/escala/plano_folgas.html:194`, `:203`, `:205`, `:212` |

### Férias — 14

A volta clássica individual costuma apontar ao saldo pelo colab. O caminho HX recompõe `#ferias-secao`. O lançamento de período aquisitivo também tem uma **ida intermediária obrigatória** para o agendamento preenchido, com `data_inicio` e `dias`. `app/ferias/views.py:227` · `app/ferias/views.py:864` · `app/ferias/views.py:871` · `app/ferias/test_hj090_um_juiz.py:454`

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/ferias/views.py:132` criar período | 13

[truncado em 20000 de 37724 caracteres]

## 03/12 16:07 · sessao 1ba0dda2ee66 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: o glob do lançador deixa `saida` indefinida | proximo: relancar com o lanca corrigido se a leitura padrão da lavra estiver autorizada. `dia_c1/lanca_sombra.sh:57–58` · `bin/sombra.sh:136–167,489`

1. **Comando, linha e mensagem.** `antes_saida=$(rodar "$antes" abono_dia1_dump.py)`, na linha 78, chama o `docker run` que executa `python -c "$leitor" /sombra/abono_dia1_dump.py`. Na linha 57, o Bash interpreta `[1]` como classe de caracteres no padrão de substituição. O padrão deixa de casar com `sys.argv[1]` e a atribuição a `saida` fica fora do código gerado. Com um dump simulado que retorna normalmente, reproduzi `NameError: name 'saida' is not defined` na linha 19 de `<string>`, em `for linha in saida.splitlines():`, com `rc=1` e stdout vazio. `dia_c1/lanca_sombra.sh:54–58,60–79`

2. **É um defeito do lançador.** Os dois HEADs conferiram e o `git diff --quiet HEAD -- app` passou nas duas worktrees. O erro reproduzido está no Python montado pelo shell. Na execução original, `2>/dev/null` descartou o traceback e a linha 79 gravou `dump antes falhou [nao verificado]`. O erro interno daquela execução específica permanece **[nao verificado]**. `dia_c1/lanca_sombra.sh:11–22,57–58,75–79` · `dia_c1/sonda.err:1` · `dia_c1/sonda.rc:1`

3. **Lançador corrigido.** Usa `bin/sombra.sh --rodar` para as duas fases sob a mesma trava. Prepara cópias temporárias para que o carimbo e a lavra esperada cheguem pelo volume `/sombra`. Exige um marcador de fim em cada fase porque o `echo` final de `--rodar` pode devolver sucesso após uma falha no Python. Validei a sintaxe com `bash -n`. A execução integrada permanece **[nao verificado]**. `bin/sombra_trava.sh:21–39` · `bin/sombra.sh:182–191,483–493` · `logs/sombra/abono_dia1_dump.py:61–76` · `logs/sombra/abono_dia1_obra.py:113–139`

A porta oficial **lê a lavra em produção** a cada `--rodar` e grava a cópia no banco sombra. O lançador abaixo pressupõe que essa leitura padrão está autorizada. Se “nada em prod” inclui leitura, o relançamento depende de um modo oficial que use a lavra local. `bin/sombra.sh:136–167,487–492` · `app/config/settings/sombra.py:47–51`

```bash
#!/usr/bin/env bash
set -euo pipefail
export TZ=America/Sao_Paulo

base=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd -P)
raiz=$(cd -- "$base/../../.." && pwd -P)
cd -- "$raiz"
antes="$(dirname -- "$raiz")/wt-codex-heranca-antes-123245"
obra="$(dirname -- "$raiz")/wt-codex-abono-pouso-144436" [nao verificado]
montagem="$raiz/logs/sombra"
comparador="$base/compara_dia.py"

falha() { printf '%s\n' "$*" >&2; exit 1; }

confere_wt() {
  local wt=$1 sha=$2
  [[ $(git --no-optional-locks -C "$wt" rev-parse HEAD) == "$sha" ]] ||
    falha "HEAD divergente para $sha"
  git --no-optional-locks -C "$wt" diff --quiet HEAD -- app ||
    falha "app divergente para $sha"
  [[ -d "$wt/app/logs" && -d "$wt/app/media" ]] ||
    falha "faltam pontos de montagem no app para $sha"
}

confere_wt "$antes" a7db5c67ac0a0f274417c9dfbe2fd4d4997529d4
confere_wt "$obra" a558b47409f02b04fca7c3d0719c6e77584ac018
for arquivo in "$comparador" "$montagem/abono_dia1_dump.py" "$montagem/abono_dia1_obra.py"; do
  [[ -r "$arquivo" ]] || falha "arquivo ilegivel: ${arquivo##*/}"
done

unset SOMBRA_TRAVA_HERDADA SOMBRA_TRAVA_ID SOMBRA_TRAVA_RAIZ
export SOMBRA_TRAVA_TIMEOUT=7200
source "$raiz/bin/sombra_trava.sh"
trancar_sombra ABONO-DIA-C1 || falha "trava da sombra nao veio"

dia=$(date +%Y%m%d)
grep -Fxq "SOMBRA_DIA=$dia" .sombra_stamp &&
  grep -Fxq 'SOMBRA_STATUS=OK' .sombra_stamp ||
  falha "carimbo da sombra fora do dia ou sem status OK"

tmp=$(mktemp -d -- "$montagem/abono_dia1.XXXXXXXX")
pasta=${tmp##*/}
entrada=
limpa() {
  if [[ -n "$entrada" ]]; then rm -f -- "$entrada"; fi
  rm -f -- "$tmp"/{carimbo,antes.py,obra.py,lavra,antes.out,obra.out}
  rmdir -- "$tmp"
}
trap limpa EXIT
entrada=$(mktemp -- "$montagem/abono_dia1.XXXXXXXX.py")

cp -- .sombra_stamp "$tmp/carimbo"
sed "s|/sombra_stamp|/sombra/$pasta/carimbo|" \
  "$montagem/abono_dia1_dump.py" > "$tmp/antes.py"
sed "s|/sombra/abono_dia1_dump.py|/sombra/$pasta/antes.py|" \
  "$montagem/abono_dia1_obra.py" > "$tmp/obra.py"

confere_carimbo() {
  [[ $(date +%Y%m%d) == "$dia" ]] &&
    cmp -s -- .sombra_stamp "$tmp/carimbo" ||
    falha "dia ou carimbo da sombra mudou"
}

rodar() {
  local fase=$1 wt=$2 rc=0
  local saida="$tmp/$fase.out"
  cat > "$entrada" <<PY
import os
from pathlib import Path
from runpy import run_path

fase = "$fase"
pasta = Path("/sombra/$pasta")
if fase == "obra":
    os.environ["ABONO_DIA_LAVRA"] = (pasta / "lavra").read_text(encoding="utf-8").strip()
run_path(str(pasta / (fase + ".py")), run_name="__main__")
print("ABONO_DIA_FIM " + fase, flush=True)
PY
  SOMBRA_ARVORE="$wt/app" bash bin/sombra.sh --rodar "${entrada##*/}" \
    "ABONO-X-SAIDA-ANTECIPADA/dia_c1/rodar_$fase" > "$saida" 2>&1 </dev/null || rc=$?
  if [[ $rc -ne 0 ]] ||
      ! grep -Fq 'lavra_de_prod=OK ' "$saida" ||
      ! grep -Fxq "ABONO_DIA_FIM $fase" "$saida"; then
    sed '/^ABONO_DIA /d' "$saida" >&2
    falha "sonda $fase sem confirmacao de execucao (rc da porta=$rc)"
  fi
}

rodar antes "$antes"
python3 -B "$comparador" --validar "$tmp/antes.out" > "$tmp/lavra"
confere_carimbo
rodar obra "$obra"
confere_carimbo
python3 -B "$comparador" "$tmp/antes.out" "$tmp/obra.out"
```

## 03/12 16:06 · sessao e8ffeecedbfb · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

ROTA-PISTA-PRIMEIRO c3 recomposta sobre `8591adb0b`. O ACORDA recusa a cópia suja antes do filtro de resíduos e aplica `flock`, geração e pausa ao host escolhido. Com as duas pistas acima do limite, encerra em `rc 71` antes da trava da VM. [bin/suite.sh:382](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/suite.sh:382) · [bin/suite.sh:556](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/suite.sh:556) · [bin/suite.sh:803](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/suite.sh:803)

| Selo | rc | Contagem |
|---|---:|---|
| [test_suite_rota_pista.sh](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:686) | 0 | 45 acusações para 38 mutantes distintos. São 43 acusações herdadas e 2 novas. |
| [test_suite_sh.sh](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_sh.sh:164) | 0 | 3 casos de remedição, cada um com RED pelo mutante correspondente. |
| [test_acorda.sh](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_acorda.sh:569) | 0 | 15 de 15 casos passaram. |

**RED dos dois mutantes novos**

- `acorda_pista2_sem_flock` pula o `flock` só para `pista`. O pedido chega à pista 2, mas o dublê consegue adquirir a trava durante o `pede`. O caso exige que ela já esteja ocupada. [Dublê SSH](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:450) · [Caso e mutante](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:686)
- `acorda_cai_na_vm` apaga a guarda final de `rc 71`. Com as duas pistas cheias, a trava da VM é chamada e o caso dá RED. [Caso](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:565) · [Mutante](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:690)

A sonda adicional deu RED ao mover a recusa da cópia suja para depois do filtro. Na remedição, os três mutantes retiraram os alvos do argv, aceitaram resíduos fora da montagem e esconderam uma alteração rastreada. [Guarda da cópia](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/suite.sh:556) · [Asserções da remedição](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_sh.sh:164) [nao verificado]

A execução usou dublês locais e temporários sob `app/`. Adaptei em memória a preparação do Git de teste da rota e o diretório temporário do selo ACORDA. Produção e certificação da volta ficam [nao verificado]. [nao verificado]

A entrega ficou no diff dos três arquivos autorizados. O commit e o `r.md` ficaram pendentes pelas proibições de commit e de arquivo novo no brief. [nao verificado] [nao verificado]

## 03/12 16:05 · sessao 3a0eccf5dab4 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: A=3 B=0 C=0 | proximo: c20 construtor

O diff acumulado da obra até `b4c160f9` explica as três falhas. A c19 introduziu a divergência na contagem de assertos. Os outros dois casos vieram da c18. A comparação com a main `7fdaec9a3` foi feita por leitura do código e, para o censo, por contagem estática da AST. [suite.log:8113](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/inteira_c19/suite.log:8113) [c19/r.md:1](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c19/r.md:1) [c18/r.md:6](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c18/r.md:6) [c18/r.md:10](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c18/r.md:10)

1. **A, c18 — `test_calendario_abre_mes_ano_recebidos`.** A c18 extraiu `_instante_do_calendario`, mas o teste compila só o prólogo de `contexto_calendario`. A chamada ao helper dá `NameError`. Na main, a escolha do instante é inline e o ramo mensal chega a 1–30/09/2026. **Cura no teste.** Compilar o helper real no mesmo ambiente do prólogo, mantendo o corte antes da carga e o asserto exato das duas datas. [Diff c18, calendario.py:188](/home/ronald/wt-codex-razao-da-sobra-121013/app/colaboradores/services/calendario.py:188) [Teste:64](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_r3_c11_sem_banco.py:64) [Main, calendario.py:192](/home/ronald/saas-hasner/app/colaboradores/services/calendario.py:192) [Main, calendario.py:239](/home/ronald/saas-hasner/app/colaboradores/services/calendario.py:239) [suite.log:8053](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/inteira_c19/suite.log:8053)

2. **A, c19 — `test_contagem_dos_asserts_igual_ao_main`.** A reescrita do teste do relógio acrescentou um `self.assert*` líquido. O censo da c19 mede **135** e espera **134**. Na main, o mesmo módulo mede **136** e espera **136**. **Cura no teste.** Atualizar só a entrada de `test_e3_degrau_dono_e_porta` para `135` na árvore da c19, preservando a igualdade exata e todas as verificações do relógio. [Diff c19, test_e3_degrau_dono_e_porta.py:659](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_degrau_dono_e_porta.py:659) [Diff c19, test_e3_degrau_dono_e_porta.py:668](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_degrau_dono_e_porta.py:668) [Censo c19:19](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e4c_f5_duble_conforme.py:19) [Asserto:49](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e4c_f5_duble_conforme.py:49) [Censo main:20](/home/ronald/saas-hasner/app/chamados/tests/test_e4c_f5_duble_conforme.py:20) [suite.log:8075](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/inteira_c19/suite.log:8075)

3. **A, c18 — `test_carregar_batidas_uma_vez_sem_executar_pareador`.** A c18 moveu a leitura para `_batidas_de`, alcançada via `_parear` em `turnos()`. Com o turno já em cache, o teste observa **zero** leituras. Na main, `turnos()` chama `_carregar_batidas()` antes de consultar o cache. A primeira chamada lê o lote e a segunda reutiliza a carga. **Cura em produção e na fixture.** Repor `_carregar_batidas()` antes da consulta ao cache e preencher `_pad_ini_carga` com `pad_ini` no dublê. Manter os assertos de uma leitura, retorno do turno já pareado e identidade da batida. [Diff c18, turnos.py:3142](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/turnos.py:3142) [Carga c18, turnos.py:3108](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/turnos.py:3108) [Main, turnos.py:3100](/home/ronald/saas-hasner/app/ponto/turnos.py:3100) [Main, turnos.py:3116](/home/ronald/saas-hasner/app/ponto/turnos.py:3116) [Fixture e assertos:537](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_c8b_sem_banco.py:537) [suite.log:8098](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/inteira_c19/suite.log:8098)

## 03/12 16:04 · sessao e37961966209 · INSTRUMENTO-SO-COM-EFEITO · leitura · origem=Code

RESUMO: ambiente | rodar o módulo isolado na pista3

1. **Relação com o diff.** O `git show --stat c22c45b26` lista três arquivos. A mudança acrescenta uma regra à skill, uma entrada à referência e um teste shell que confere o texto da regra. A árvore `app/` tem o mesmo hash no commit e no pai. A triagem aponta para a execução do smoke no Chromium. [.claude/skills/raias-e-pouso/SKILL.md:67](/home/ronald/wt-instrumento-so-com-efeito-151429/.claude/skills/raias-e-pouso/SKILL.md:67) [bin/tests/claude_md_regras.ref:71](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/tests/claude_md_regras.ref:71) [bin/tests/test_instrumento_so_com_efeito.sh:21](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/tests/test_instrumento_so_com_efeito.sh:21) [suite.log:7931](/home/ronald/saas-hasner/logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso/suite.log:7931)

2. **Traceback.** O Node retornou `1` na checagem de `_mede`. A linha 7931 registra `Error: Chromium encerrou (0)`, disparado em `smoke_feriado_chromium.js:41:49`. A linha 7897 registra o socket D-Bus ausente. `Invalid InterceptionId.` aparece no smoke de ausência de outra obra. A causa raiz da saída do Chromium segue [nao verificado]. [suite.log:7889](/home/ronald/saas-hasner/logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso/suite.log:7889) [suite.log:7897](/home/ronald/saas-hasner/logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso/suite.log:7897) [suite.log:7931](/home/ronald/saas-hasner/logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso/suite.log:7931) [ABONO-X-SAIDA-ANTECIPADA/suite.log:7852](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/inteira_v22/suite.log:7852) [ABONO-X-SAIDA-ANTECIPADA/suite.log:7875](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/inteira_v22/suite.log:7875)

3. **Recorrência em 03/12.** O mesmo `test_MORDE_excecao_na_medicao` falhou no mesmo subcaso em `E4C-F5-82-FALTA/inteira14` e `RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c3`. Ambas registram `Chromium encerrou (0)`. [E4C-F5-82-FALTA/suite.log:7876](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/inteira14/suite.log:7876) [suite.log:7929](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/inteira14/suite.log:7929) [RAMO2-B-EM-TURNO-QUE-CRUZA/suite.log:7854](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c3/suite.log:7854) [suite.log:7907](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c3/suite.log:7907)

4. **Próximo passo.** Rodar o módulo isolado com o label completo em `--only`. Depois de `--`, o script só aceita flags da lista. Confirmar `ROTA PISTA: job=...` na saída. A triagem ficou em leitura, pois o comando grava uma ref e enfileira o job. [bin/suite.sh:219](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh:219) [bin/suite.sh:360](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh:360) [bin/suite.sh:459](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh:459) [bin/suite.sh:471](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh:471) [nao verificado]

   ```bash
   /home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh \ [nao verificado]
     --dir /home/ronald/wt-instrumento-so-com-efeito-151429 \
     --only core.tests.test_smoke_clique_feriado_vira_trabalho
   ```

## 03/12 16:02 · sessao 26a968a375f1 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 16:01 · sessao eb94e3efb2de · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

**C8 aplicada na cópia sobre `c0b36e571`.** O juiz da tarefa preserva a porta exigível do colaborador, do chamado e do modal de validação. A Folha lê desse mesmo juiz o destino cadastral e o dono para compor o balde e o botão. O C11, a reata e a Pauta DP continuam usando a porta exigível para selecionar o dia. No C5, `nunca_bateu` deixou de atribuir uma porta automática aos dias sem dono. `app/chamados/services/tarefa_do_dia.py:774`, `app/chamados/services/tarefa_do_dia.py:888`, `app/folha/fora_da_folha.py:222`, `app/escala/services/cadastro_realidade.py:491`, `app/escala/services/cadastro_realidade.py:557`, `app/folha/portas_retencao.py:58`, `app/chamados/services/vigia_fio.py:682`.

Vinculei `dia` no lambda, completei o dublê do C6 e ajustei a fixture do C13 que usa `__new__`. O construtor real já inicializa `_cels`. `app/folha/tests/test_os6_fio_unico_sem_banco.py:132`, `app/chamados/tests/test_e3_c8b_sem_banco.py:235`, `app/chamados/tests/test_e4c_f6f7_c13_caso_pela_regra.py:40`, `app/ponto/turnos.py:3071`.

- **Testes locais sem banco:** rc 0, 58 executados, incluindo 2 dos 32 da triagem. A sondagem ampliada teve rc 1 em 92 testes, com 16 erros no import de `django.db.transaction`. Reproduzi esse erro na c7 em um caso. [Resultados locais](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-155051/app/r.md:11). [nao verificado]
- **Recorte `--only --seco`:** rc 0, 32 selecionados, 0 executados. Os outros 30, incluindo Ruff, seguem **[nao verificado]**. A execução real exige pista remota ou Docker com banco de teste, operações vedadas pelo brief. A certificação do Code e do verificador segue **[nao verificado]**. [Tabela caso a caso](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-155051/app/r.md:22). `bin/suite.sh:321`, `bin/suite.sh:586`.
- **Commit pendente.** O patch ficou na cópia porque o brief veda `git commit` e o ambiente protege os metadados do Git contra escrita. A mensagem com `OBRA:` e `LEI-AKITA` está no relatório. [Mensagem preparada](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-155051/app/r.md:73). [nao verificado]

O caso OS6 e o caso do modal C6 ficaram vermelhos por asserção na c7. Na c8, cada mutante abaixo deu rc 1 por asserção em memória, sem erro de execução. Os resultados dos selos com banco seguem **[nao verificado]**. [Motivos de cada RED](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-155051/app/r.md:61).

```json MUTANTES
[
  {
    "id": "M1",
    "arquivo": "app/chamados/services/tarefa_do_dia.py",
    "ancora": "            if tarefa['rota'] is not None and tarefa.get('acao') != 'resolver_dia':\n                return tarefa\n",
    "troca": "",
    "teste_da_tabela": "test_carga_da_tarefa_pergunta_ao_c6_avulso_lote_e_idempotencia",
    "prova": "app/chamados/tests/test_e3_c8b_sem_banco.py:275"
  },
  {
    "id": "M2",
    "arquivo": "app/chamados/services/tarefa_do_dia.py",
    "ancora": "return dict(tarefa, porta_cadastral=porta_dp)",
    "troca": "return dict(tarefa, **porta_dp)",
    "teste_da_tabela": "test_RED_dia_da_competencia_aberta_vai_a_lista_com_dono_CADASTRO",
    "prova": "app/escala/tests/test_f3_beco1_folga_na_lista.py:147"
  },
  {
    "id": "M3",
    "arquivo": "app/chamados/services/tarefa_do_dia.py",
    "ancora": "    if para_retencao and tarefa.get('porta_cadastral'):\n        tarefa = dict(tarefa, **tarefa['porta_cadastral'])\n",
    "troca": "",
    "teste_da_tabela": "test_RED_dia_da_competencia_aberta_vai_a_lista_com_dono_CADASTRO",
    "prova": "app/escala/tests/test_f3_beco1_folga_na_lista.py:150"
  },
  {
    "id": "M4",
    "arquivo": "app/folha/fora_da_folha.py",
    "ancora": "porta_da_tarefa(carga.tarefa(colab, dia), para_retencao=True)",
    "troca": "porta_da_tarefa(carga.tarefa(colab, dia))",
    "teste_da_tabela": "test_RED_dia_da_competencia_aberta_vai_a_lista_com_dono_CADASTRO",
    "prova": "app/escala/tests/test_f3_beco1_folga_na_lista.py:150"
  },
  {
    "id": "M5",
    "arquivo": "app/folha/portas_retencao.py",
    "ancora": "'espelho_nunca_bateu': (True, (",
    "troca": "'espelho_nunca_bateu': ('c5', (",
    "teste_da_tabela": "test_MORDE_dia_C5_sem_dono_fica_no_alarme_como_e",
    "prova": "app/escala/tests/test_classe_d_c5_por_dia.py:285"
  }
]
```

## 03/12 15:55 · sessao dfd922b6b22f · TURNO-ABERTO-CLASSE · sonda · origem=Code

RESUMO: 0/5 canonicos | fora: 5 | exportada: nao | proximo: DINHEIRO

A saída raspada fornecida classifica quatro toques como fora do escritor canônico. O quinto tem classificação `[nao verificado]` e entra na contagem de fora pela regra da v13. A competência 10/2026 aparece aberta e sem exportação nas empresas `2` e `3`. Nova execução em PROD `[nao verificado]`. [app/ponto/services/fechamento.py:1238](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/ponto/services/fechamento.py:1238), [app/ponto/services/fechamento.py:1591](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/ponto/services/fechamento.py:1591), [app/folha/export.py:693](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/folha/export.py:693)

| Empresa / colaborador / fechamento | Toque em 03/12/2026, UTC−3 | Classificação | Escritor (`arquivo:função`) e autor do toque | Trilha exibida na saída, UTC−3 |
|---|---|---|---|---|
| `2` / `493` / `5181` | `10:14:18.717026` | Fora | `[nao verificado]` | `LogAuditoria` `1047842`, chamado `27595`, usuário `666`, às `10:13:09.594590`. `EventoCelula` `102888` e `102889` com `processado_em` às `10:15:05.839714`. |
| `2` / `259` / `5297` | `10:15:30.431219` | Fora | `[nao verificado]` | `LogAuditoria` `1047902`, edição da ausência `4603`, usuário `657`, às `10:15:30.426382`. Eventos `102907`–`102909` com `processado_em` às `10:16:03.336463`. |
| `2` / `298` / `5559` | `10:15:59.529346` | Fora | `[nao verificado]` | `LogAuditoria` `1047904`, edição da ausência `4555`, usuário `657`, às `10:15:59.474637`. Eventos `102910`–`102913` com `processado_em` às `10:16:03.336463`. |
| `2` / `843` / `5049` | `10:16:18.269894` | Fora | `[nao verificado]` | `LogAuditoria` `1047907`, disputa `6078`, usuário `666`, às `10:16:17.988543`, e `1047909`, edição da ausência `4674`, usuário `657`, às `10:16:18.187360`. Eventos `102914`–`102916` com `processado_em` às `10:17:02.504287`. |
| `3` / `137` / `5117` | `09:36:54.872198` | `[nao verificado]` | `[nao verificado]` | `LogAuditoria` `1047433`, chamado `42837`, usuário `657`, às `09:34:18.063239`. `HistoricoVinculo` `2978`, usuário `657`, às `09:36:56.694011`. |

Os quatro primeiros registros estão com `derivado_em` nulo. O `5117` conserva `derivado_em` de `25/11/2026` às `21:04:28.455000` UTC−3. O escritor canônico `recalcular_fechamento_mes` grava um `derivado_em` novo nos dois ramos de escrita. [app/ponto/models.py:456](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/ponto/models.py:456), [app/ponto/services/fechamento.py:528](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/ponto/services/fechamento.py:528), [app/ponto/services/fechamento.py:1244](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/ponto/services/fechamento.py:1244), [app/ponto/services/fechamento.py:1290](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/ponto/services/fechamento.py:1290)

Os registros exibidos na tabela identificam atos nos respectivos objetos. O vínculo desses atos com a escrita de cada mensal, o agendamento e a execução de `on_commit` para cada toque, e a execução efetiva dos crons previstos ficam `[nao verificado]`. [app/core/models.py:295](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/core/models.py:295), [app/chamados/reconciliador.py:1547](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/chamados/reconciliador.py:1547), [app/colaboradores/models.py:570](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/colaboradores/models.py:570), [app/ponto/services/fechamento.py:1984](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/ponto/services/fechamento.py:1984), [app/config/crons.py:1905](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/app/config/crons.py:1905), [bin/cron_run.sh:13](/home/ronald/codex_ws/01987fb8b4f3e9acc391936a64e4951666e2d113/bin/cron_run.sh:13)

## 03/12 15:43 · sessao 25fd652e3cb4 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: 0/5 canonicos | fora: 5 | exportada: [nao verificado] | proximo: DINHEIRO

Os cinco entram em `fora` pela regra do `q.md` para casos sem prova. Para os rótulos 493, 259, 298, 843 e 137, o escritor, o autor e a trilha causal estão [nao verificado].

**Diagnóstico do `rc 4`**

- **A falha mais provável está na consulta de auditoria.** Em `sonda.py`, `trilhas()` usa `valor_depois__regularizacao_pk__in=regs.order_by().values("pk")`. O lado esquerdo é uma chave extraída como `jsonb` e o direito é uma subconsulta de PKs `bigint`. Ao avaliar `logs`, o PostgreSQL pode rejeitar a comparação com `operator does not exist: jsonb = bigint`. A correção extrai a chave como texto com `KT` e converte a PK da subconsulta para texto. O erro efetivo em PROD está [nao verificado]. [app/core/models.py:301](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/core/models.py:301) · [app/chamados/migrations/0021_regularizacaoexterna_regularizacaoitembatida_and_more.py:21](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/chamados/migrations/0021_regularizacaoexterna_regularizacaoitembatida_and_more.py:21)
- **O `4` vem do chamador.** `bin/codex_pergunta.sh` devolve `4` para qualquer retorno não zero do envelope nessa etapa. O envelope devolve o status do `docker run` após o filtro de saída, e o chamador remove o temporário no `EXIT`. `FIM-DA-SONDA` é um requisito da entrega. O caminho da mensagem reportada decide pelo status do processo. [bin/codex_pergunta.sh:793](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/codex_pergunta.sh:793) · [bin/codex_pergunta.sh:741](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/codex_pergunta.sh:741) · [bin/sonda_leitura.sh:235–251](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:235)
- **Settings, schema e permissões.** O caminho padrão fornece `config.settings.saas`, banco `saas_hasner`, host `saas_db`, schema `juliani` e papel `leitor`. O `tenant_command` já seleciona o tenant. A sonda corrigida confere banco, schema e papel pela própria conexão e faz as consultas em uma transação `READ ONLY`. Falha real de bootstrap, import, conexão, migration ou permissão está [nao verificado]. [bin/sonda_leitura.sh:38–46](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:38) · [bin/sonda_leitura.sh:93–97](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:93) · [bin/sonda_leitura.sh:128–142](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:128) · [bin/sonda_leitura.sh:235–240](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:235) · [app/config/settings/saas.py:83–95](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/config/settings/saas.py:83)

A sonda confere o ID pelo carimbo exato, consulta a exportação vigente das empresas 2 e 3 e imprime os IDs e horários das trilhas. Nas duas vias de escrita canônica, o recálculo preenche `derivado_em`. Um carimbo exato com `derivado_em` nulo é incompatível com essas vias na cópia, e o escritor específico segue [nao verificado]. Um ajuste de `DiaPago` identifica a origem da lavra. A autoria do carimbo mensal exige um vínculo com aquele toque, que as trilhas consultadas podem deixar [nao verificado]. A grade mostra horários previstos, e o registro de execução do cron fica no placar do host. Validei a sintaxe em memória e o formato da saída com dados simulados. Execução em PROD [nao verificado]. [app/ponto/models.py:456–490](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/ponto/models.py:456) · [app/ponto/services/fechamento.py:1238–1298](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/ponto/services/fechamento.py:1238) · [app/ponto/services/fechamento.py:1752–1758](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/ponto/services/fechamento.py:1752) · [app/ponto/services/dia_pago.py:367–395](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/ponto/services/dia_pago.py:367) · [app/folha/export.py:661–699](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/folha/export.py:661) · [bin/cron_run.sh:5–13](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/cron_run.sh:5)

```python SONDA
import json
from datetime import datetime, timedelta

from django.db import connection, transaction
from django.db.models import Case, CharField, F, Func, Q, TextField, Value, When
from django.db.models.fields.json import KT
from django.db.models.functions import Cast

from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, FollowupChamado,
    PerguntaDisputa, RegularizacaoExterna, RegularizacaoItemBatida,
)
from colaboradores.models import Colaborador, HistoricoVinculo
from config import crons
from core.models import LogAuditoria
from escala.models import CelulaDia, EscalaColaborador, EventoCelula
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, Justificativa, PeriodoFechado,
)
from ponto.services.fechamento import competencia_trancada

NV = "[nao verificado]"
MES, ANO = 10, 2026
RECIBO = datetime.fromisoformat("2026-12-03T08:11:00-03:00")
TOQUES = (
    (2, 493, "10:14:18.717026"),
    (2, 259, "10:15:30.431219"),
    (2, 298, "10:15:59.529346"),
    (2, 843, "10:16:18.269894"),
    (3, 137, "09:36:54.872198"),
)
LIMITE = 6
MENSAL = "app/ponto/models.py:456-490"
SERVICO = "app/ponto/services/fechamento.py"
CANONICO = SERVICO + ":recalcular_fechamento_mes"
CRON = "app/config/crons.py:1905-1935"
AUDITORIA = "app/core/models.py:295-307"
COMP = f"{MES:02d}/{ANO}"
ATORES = {"sistema:" + crons.nome_do_cron(e) for e in crons.todas_as_entradas()}
ATORES.add("sistema:recalcular_fechamento")
ACOES = {
    "reabrir_fech_colab": "app/ponto/views.py:1482-1486",
    "reavaliar_vazios": "app/ponto/views.py:1452-1459",
    "regen_em_exportada": "app/ponto/portas/regen_exportada.py:174-217",
    "recalculo_barrado_guarda": SERVICO + ":1410-1426",
    "aprovacao_por_geracao": "app/folha/views.py:254-264",
    "export_txt": "app/folha/views.py:294-308",
    "apurar_furo_da_exportada": "app/ponto/services/dia_pago.py:678-713",
    "corrigir_batida": "app/chamados/services/regularizacao_ext.py:150-165",
    "remover_batida": "app/chamados/services/regularizacao_ext.py:132-141",
}
ACOES.update({acao: AUDITORIA for acao in ("criar", "editar", "aprovar")})


def serializar(valor):
    if isinstance(valor, datetime):
        return valor.astimezone(RECIBO.tzinfo).isoformat()
    return valor.isoformat()


def emitir(tag, dados):
    print(tag, json.dumps(dados, default=serializar, separators=(",", ":")), flush=True)


def amostra(qs):
    linhas = list(qs[:LIMITE + 1])
    return {"linhas": linhas[:LIMITE], "mais": len(linhas) > LIMITE}


def ocupa(expr, valor):
    return any(parte == "*" or
               (parte.startswith("*/") and valor % int(parte[2:]) == 0) or
               (parte.isdigit() and int(parte) == valor)
               for parte in expr.split(","))


def horarios(emp, de, ate):
    inicio = de.replace(second=0, microsecond=0)
    saida = []
    for entrada in crons.CRONS:
        expr = dict.get(entrada, "sched")  # app/config/crons.py:57-99,350,594
        if not isinstance(expr, str):
            continue
        empresas = crons.EMPRESAS if entrada.get("por_empresa") else (None,)
        for indice, escopo in enumerate(empresas):
            if escopo not in (None, emp):
                continue
            campos = crons._minuto_mais(expr, indice * entrada.get("passo", 0)).split()
            minuto = inicio
            while minuto <= ate:
                valores = (minuto.minute, minuto.hour, minuto.day, minuto.month,
                           minuto.isoweekday() % 7)
                if de <= minuto and all(ocupa(c, v) for c, v in zip(campos, valores)):
                    saida.append((crons.nome_do_cron(entrada), escopo, minuto))
                minuto += timedelta(minutes=1)
    return {"previstos": saida, "execucao": NV, "fonte": CRON}


def competencia(emp):
    exports = list(ExportacaoDominio.objects.filter(empresa_id=emp, mes=MES, ano=ANO)
                   .only("pk", "empresa_id", "mes", "ano", "gerado_em", "gerado_por_id",
                         "invalidada_em", "substituida_por_id").order_by("-gerado_em", "-pk"))
    vigente = competencia_entregue(emp, MES, ANO, registro=True,
                                    exportacoes=anotar_vigencia(exports))
    periodos = PeriodoFechado.objects.filter(empresa_id=emp, mes=MES, ano=ANO)
    return {
        "empresa_id": emp,
        "trancada": competencia_trancada(emp, MES, ANO),
        "periodos": list(periodos.values(
            "pk", "fechado_em", "fechado_por_id", "reaberto_em", "reaberto_por_id")),
        "exportada": vigente is not None,
        "exportacao_vigente_id": vigente.pk if vigente else None,
        "exportacoes": amostra(ExportacaoDominio.objects.filter(
            empresa_id=emp, mes=MES, ano=ANO).order_by("-gerado_em", "-pk").values(
                "pk", "gerado_em", "gerado_por_id", "invalidada_em", "substituida_por_id")),
        "fonte": SERVICO + ":1591-1607; app/folha/export.py:661-699",
    }


def por_objeto(qs, modelo=None):
    return Q(modelo=modelo or qs.model._meta.object_name,
             objeto_id__in=qs.order_by().values("pk"))


def auditoria(pk, cid, empresas, de, ate, fontes, regs, batidas, chamados):
    reg_pks = regs.order_by().annotate(pk_texto=Cast("pk", TextField())).values("pk_texto")
    alvos = Q(modelo="FechamentoMensal", objeto_id=pk) & ~Q(acao="regen_em_exportada")
    alvos |= Q(modelo="FechamentoMensal", objeto_id=cid, acao="regen_em_exportada",
               descricao__startswith=f"REGEN-EM-EXPORTADA competencia {COMP},")
    alvos |= Q(modelo="FechamentoMensal", acao="recalculo_barrado_guarda",
               descricao__startswith=f"{COMP} ", valor_depois__colaboradores__contains=[cid])
    for emp in empresas:
        alvos |= Q(modelo="FechamentoMensal", objeto_id=0, acao="reavaliar_vazios",
                   descricao__startswith=f"Reavaliacao {COMP} empresa {emp}:")
        alvos |= Q(modelo="FechamentoMensal", objeto_id=0, acao="aprovacao_por_geracao",
                   descricao__startswith=f"Competencia {COMP} empresa {emp}:")
    alvos |= Q(modelo="ExportacaoDominio", objeto_id=0, acao="export_txt",
               valor_depois__empresa__in=empresas, valor_depois__mes=MES,
               valor_depois__ano=ANO)
    alvos |= Q(modelo="DiaPago", objeto_id=cid, acao="apurar_furo_da_exportada",
               descricao__startswith=f"O140 backfill de furo_apurado em {COMP} ")
    alvos |= Q(modelo="Batida") & (Q(valor_depois__colaborador_id=cid)
                                  | Q(reg_pk_texto__in=reg_pks))
    alvos |= por_objeto(chamados, "Chamado") | por_objeto(batidas, "ParRelampago")
    modelos = {"FechamentoMensal", "DiaPago", "Chamado", "ParRelampago"}
    for qs in fontes:
        alvos |= por_objeto(qs)
        modelos.add(qs.model._meta.object_name)

    logs = LogAuditoria.objects.alias(reg_pk_texto=KT("valor_depois__regularizacao_pk"))
    logs = logs.filter(alvos, criado_em__range=(de, ate)).annotate(
        reg_pk=F("valor_depois__regularizacao_pk"),
        pks=Func(F("descricao"), Value(r"\(pks ([0-9,]+(?:\.\.\.)?)\)\.$"),
                 function="substring", output_field=CharField()),
    ).order_by("criado_em", "pk").values(
        "pk", "acao", "modelo", "objeto_id", "usuario_id", "ator", "criado_em", "reg_pk", "pks")
    dados = amostra(logs)
    for log in dados["linhas"]:
        pks = log.pop("pks")
        fonte = ACOES.get(log["acao"])
        if log["acao"] == "reavaliar_vazios" and pks:
            lista = pks.removesuffix("...").split(",")
            log["fechamento_listado"] = (True if str(pk) in lista
                                          else NV if pks.endswith("...") else False)
        log["fonte"] = fonte or AUDITORIA
        log["acao"] = log["acao"] if fonte else NV
        log["modelo"] = log["modelo"] if log["modelo"] in modelos else NV
        log["ator"] = log["ator"] if log["ator"] in ATORES else NV
        log["reg_pk"] = log["reg_pk"] if type(log["reg_pk"]) is int else None
    return dados


def trilhas(f, emp, t, de, ate):
    pk, cid = f["pk"], f["colaborador_id"]
    empresas = {emp, f["colaborador__empresa_id"]} - {None}
    batidas = Batida.objects.filter(colaborador_id=cid)
    regs = RegularizacaoExterna.objects.filter(colaborador_id=cid)
    itens = RegularizacaoItemBatida.objects.filter(regularizacao__colaborador_id=cid)
    disputas = DisputaSupervisao.objects.filter(colaborador_id=cid)
    perguntas = PerguntaDisputa.objects.filter(
        Q(colaborador_id=cid) | Q(disputa__colaborador_id=cid))
    chamados = ChamadoColaborador.objects.filter(
        Q(colaborador_id=cid) | Q(pk__in=regs.order_by().values("chamado_id"))
        | Q(pk__in=disputas.order_by().values("chamado_id"))
        | Q(pk__in=perguntas.order_by().values("chamado_destino_id")))
    escopo = dict(empresa_id__in=empresas, mes=MES, ano=ANO)
    por_colab = dict(colaborador_id=cid)
    vinculos = HistoricoVinculo.objects.filter(**por_colab).annotate(
        transferencia=Case(When(motivo="transferencia", then=Value(True)), default=Value(False)),
        mudou_empresa=Case(When(motivo="transferencia", obs__contains=" [CNPJ mudou: ",
                                 then=Value(True)), default=Value(False)),
    )
    fontes = (
        (batidas, "app/ponto/models.py:65-82", ("timestamp", "pergunta_origem_id"),
         ("criado_em",), ("retratada_em",), ("aprovada_em", "aprovada_por_id")),
        (regs, "app/chamados/models.py:5211-5230", ("chamado_id",),
         ("confirmada_em",), ("materializada_em", "materializada_por_id")),
        (itens, "app/chamados/models.py:5256-5287",
         ("regularizacao_id", "batida_alvo_id", "batida_entrada_id", "batida_saida_id"), ("aplicada_em",)), [nao verificado]
        (disputas, "app/chamados/models.py:1930-1952", ("chamado_id",),
         ("aberta_em",), ("fechada_em", "fechada_por_id")),
        (perguntas, "app/chamados/models.py:4034-4059", ("disputa_id", "chamado_destino_id"),
         ("validada_em", "validada_por_id"), ("materializada_em", "materializada_por_id")),
        (DecisaoPergunta.objects.filter(pergunta_id__in=perguntas.order_by().values("pk")),
         "app/chamados/models.py:4591-4594", ("pergunta_id",), ("ato_em", "ato_por_id")),
        (chamados, "app/chamados/models.py:64-80", ("celula_id",),
         ("criado_em",), ("resolvido_em", "respondido_por_id")),
        (FollowupChamado.objects.filter(chamado_id__in=chamados.order_by().values("pk")),
         "app/chamados/models.py:1841-1847", ("chamado_id",), ("criado_em", "autor_user_id")),
        (EventoCelula.objects.filter(**por_colab), "app/chamados/reconciliador.py:1547-1565",
         ("celula_id", "tentativas"), ("criado_em",), ("processado_em",)),
        (CelulaDia.objects.filter(**por_colab), "app/escala/models.py:1743-1746",
         ("data",), ("editada_em", "editada_por_id")),
        (DecisaoHE.objects.filter(**por_colab), "app/ponto/models.py:1329-1356",
         ("data",), ("decidida_em", "decidida_por_id"), ("revogada_em",)),
        (Justificativa.objects.filter(**por_colab), "app/ponto/models.py:162-183",
         ("batida_gerada_id", "chamado_origem_id"), ("aprovada_em", "aprovada_por_id")),
        (Ausencia.objects.filter(**por_colab), "app/ponto/models.py:814-827",
         ("agendamento_ferias_id",), ("criado_em", "registrado_por_id"), ("aprovada_em", "aprovado_por_id")),
        (vinculos, "app/colaboradores/views.py:1435-1458",
         ("posto_id", "posto__empresa_id", "transferencia", "mudou_empresa"),
         ("criado_em", "registrado_por_id")),
        (Colaborador.objects.filter(pk=cid), "app/colaboradores/models.py:380-381",
         ("empresa_id",), ("atualizado_em",)),
        (PeriodoFechado.objects.filter(**escopo), SERVICO + ":1559-1579",
         ("empresa_id",), ("reaberto_em", "reaberto_por_id")),
    )
    marcas = []
    for qs, fonte, extras, *campos in fontes:
        for campo, *autor in campos:
            dados = amostra(qs.filter(**{campo + "__range": (de, ate)})
                            .order_by(campo, "pk").values_list("pk", campo, *autor, *extras))
            if dados["linhas"]:
                marcas.append(dict(dados, modelo=qs.model._meta.object_name, fonte=fonte,
                                   colunas=("pk", campo, *autor, *extras)))
    modelos = [qs for qs, *_ in fontes]
    modelos.extend((ExportacaoDominio.objects.filter(**escopo),
                    EscalaColaborador.objects.filter(**por_colab)))
    dp = DiaPago.objects.filter(**por_colab, mes=MES, ano=ANO, tipo=DiaPago.TIPO_AJUSTE,
                                versao="motor", lavrado_em__range=(de, ate))
    ajustes = amostra(dp.order_by("lavrado_em", "pk")
                       .values("pk", "lavrado_em", "evento_origem"))
    origens = {"recalcular_fechamento_mes", "backfill", "retrato"}
    for linha in ajustes["linhas"]:
        if linha["evento_origem"] not in origens:
            linha["evento_origem"] = NV
    derivado = f["derivado_em"]
    ajustes_coerentes = [
        a["pk"] for a in ajustes["linhas"]
        if a["evento_origem"] == "recalcular_fechamento_mes" and derivado is not None
        and de <= derivado <= a["lavrado_em"] and t <= a["lavrado_em"]
    ]
    outros = FechamentoMensal.objects.filter(
        colaborador_id=cid, atualizado_em=t, previsto_em__isnull=True,
    ).exclude(pk=pk).order_by("pk").values_list("pk", "mes", "ano")
    return {
        "mensal": f, "fonte_mensal": MENSAL, "carimbos": marcas,
        "auditoria": auditoria(pk, cid, empresas, de, ate, modelos, regs, batidas, chamados),
        "ajustes": ajustes, "fonte_ajustes": SERVICO + ":1238-1298,1326-1342",
        "ajustes_coerentes": ajustes_coerentes,
        "escritor_indicado_pela_lavra": CANONICO if ajustes_coerentes else NV,
        "outros_mensais_mesmo_carimbo_sem_previsto": amostra(outros),
        "fonte_previsto": SERVICO + ":1752-1758",
    }


def sondar_toque(emp, rotulo, hora):
    t = datetime.fromisoformat(f"2026-12-03T{hora}-03:00")
    de = max(RECIBO, t - timedelta(minutes=3))
    ate = t + timedelta(minutes=1)
    candidatos = list(FechamentoMensal.objects.filter(mes=MES, ano=ANO).filter(
        Q(pk=rotulo) | Q(colaborador_id=rotulo)
    ).order_by("pk").values("pk", "colaborador_id", "colaborador__empresa_id",
                            "criado_em", "atualizado_em", "derivado_em", "previsto_em",
                            "aprovado_em", "aprovado_por_id"))
    exatos = [f for f in candidatos if f["atualizado_em"] == t]
    f = exatos[0] if len(exatos) == 1 else None
    identificador = NV
    if f:
        identificador = ("ambos" if f["pk"] == f["colaborador_id"]
                         else "fechamento_id" if f["pk"] == rotulo else "colaborador_id")
    # Estes campos registram a versao atual. O ajuste prova a origem da lavra,
    # e seu carimbo pode sobreviver a outro toque no mensal.
    classe = "fora" if f is not None and f["derivado_em"] is None else NV
    return {
        "empresa_v12_id": emp, "rotulo_v12": rotulo, "toque": t, "janela": (de, ate),
        "fechamento_id": f["pk"] if f else NV,
        "colaborador_id": f["colaborador_id"] if f else NV, "tipo_id_v12": identificador,
        "classificacao": classe, "escritor_do_toque": NV, "autor_id": NV,
        "fonte_classificacao": SERVICO + ":1238-1298" if classe == "fora" else NV,
        "candidatos": [trilhas(c, emp, t, de, ate) for c in exatos or candidatos],
        "cron": horarios(emp, de, ate),
    }


def sondar():
    if connection.vendor != "postgresql" or not connection

[truncado em 20000 de 22005 caracteres]

## 03/12 15:42 · sessao 4e3ac24668c2 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

**A=32 B=0 C=0. Próximo passo — construtor c8 sobre a `main` `7fdaec9a3`, com 29 falhas de comportamento para corrigir na origem e 3 ajustes de teste.** `app/chamados/services/tarefa_do_dia.py:774`, `app/folha/portas_retencao.py:85`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:120`, `.git/refs/heads/main:1`.

| Teste | Classe | Prova na c7 | [nao verificado]
|---|---|---|
| `test_ruff_zero` | A · teste | Os dois B023 vêm do mesmo `lambda` que captura `dia` no laço. `app/core/tests/test_contract_esmeril.py:24`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:120`. |
| `test_tres_leitores_duas_cargas_e_ordens` | A · teste | A fixture usa `__new__` e omite `_cels`. O hunk passou a ler esse atributo. `app/chamados/tests/test_e4c_f6f7_c13_caso_pela_regra.py:40`, `app/chamados/services/tarefa_do_dia.py:778`. |
| `test_carga_da_tarefa_pergunta_ao_c6_avulso_lote_e_idempotencia` | A · teste | O dublê de `folha.export` só fornece `competencia_entregue`. O hunk passou a importar `motivo_do_veredito_retido`, que existe no módulo real. `app/chamados/tests/test_e3_c8b_sem_banco.py:234`, `app/folha/portas_retencao.py:85`, `app/folha/export.py:1367`. |
| `test_RED_terminal_no_C11_apply_reata_ao_pai_na_fila_e_sai_do_beco` | A · produção | A falha é na premissa, com C11 vazio antes do apply. `plano_folgas` vira porta e exclui o dia. `app/chamados/tests/test_f3_beco1_reata_limbo.py:59`, `app/chamados/services/tarefa_do_dia.py:781`, `app/escala/services/cadastro_realidade.py:557`. |
| `test_RED_pai_silenciado_fora_da_fila_nao_recebe_reata` | A · produção | O comando recebe zero dias e perde o caso «pai fora da fila». `app/chamados/tests/test_f3_beco1_reata_limbo.py:129`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_pai_silenciado_DEPOIS_da_selecao_nao_recebe_reata` | A · produção | Cai na premissa do C11, antes de exercitar a releitura do pai sob trava. `app/chamados/tests/test_f3_beco1_reata_limbo.py:146`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:103`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_sem_pai_fica_na_lista_e_nenhum_pai_nasce` | A · produção | Com o dia excluído do C11, o comando fica sem item para contar em `sem_pai`. `app/chamados/tests/test_f3_beco1_reata_limbo.py:93`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:72`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_pai_cujo_silencio_ja_venceu_volta_a_fila_e_reata` | A · produção | O C11 já vem vazio antes de testar a reata após o fim do silêncio. `app/chamados/tests/test_f3_beco1_reata_limbo.py:170`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_dry_nao_escreve` · chamados | A · produção | A primeira falha é o C11 vazio na premissa do dry. `app/chamados/tests/test_f3_beco1_reata_limbo.py:80`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_m1_usa_instante_do_ato_no_horizonte` | A · produção | A resposta anterior ao horizonte passa na premissa. A porta nova exclui o dia antes da regra M1. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:268`, `app/escala/services/cadastro_realidade.py:557`, `app/escala/services/cadastro_realidade.py:583`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_k1_c11_porta_do_beco` | A · produção | A asserção compara as perguntas devolvidas pelo C11. O lote da fixture usa âncora terminal e passa pelo filtro que exclui `plano_folgas`. O valor observado foi truncado no anexo. `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:223`, `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:230`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_k2_c11_vivas_do_beco` | A · produção | Mesmo caminho de K1, pela mesma comparação de perguntas. O valor observado foi truncado no anexo. `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:230`, `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:237`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F6_C9_lavrado_divergente_nao_tira_o_dia_CADASTRO_da_mesa` | A · produção | O hunk retira C11. Com apenas o C9 lavrado como `BATIDA`, `um_dono_por_dia` segue sem a divergência que acionaria a conciliação. `app/escala/tests/test_f3_beco1_folga_na_lista.py:341`, `app/escala/services/cadastro_realidade.py:1210`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F1_lista_le_o_instante_de_quem_chama` | A · produção | A lista passa o `agora` recebido. O dia some no filtro de porta do C11. `app/escala/tests/test_f3_beco1_folga_na_lista.py:295`, `app/escala/services/cadastro_realidade.py:638`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_dia_da_competencia_aberta_vai_a_lista_com_dono_CADASTRO` | A · produção | A tarefa esperada sem porta passa a publicar `admin/porta_acao/plano_folgas`. `app/escala/tests/test_f3_beco1_folga_na_lista.py:146`, `app/folha/portas_retencao.py:29`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_contraex2_ancora_viva_fora_da_fila_nao_e_porta` | A · produção | A tarefa já publicava `validar` com modal. O hunk troca a ação por `plano_folgas`. `app/escala/tests/test_f3_beco1_folga_na_lista.py:280`, `app/chamados/services/tarefa_do_dia.py:814`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_contraex1_chamado_da_celula_na_fila_sem_pergunta_NAO_e_porta` | A · produção | O hunk sobrescreve `porta_fila/decidir` com `porta_acao/plano_folgas` e esvazia `fila`. `app/escala/tests/test_f3_beco1_folga_na_lista.py:246`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_F5_queries_nao_crescem_com_os_dias` | A · produção | A premissa dá 0/0 dias em vez de 1/5. A asserção de custo fica depois dessa premissa. `app/escala/tests/test_f3_beco1_folga_na_lista.py:402`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_competencia_anterior_NAO_exportada_vai` | A · produção | O dia da competência anterior aberta entra na janela e é excluído pelo filtro de porta. `app/escala/tests/test_f3_beco1_folga_na_lista.py:174`, `app/escala/services/cadastro_realidade.py:632`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_ancora_terminal_sem_modal_vai_ao_C11_com_dono_CADASTRO` | A · produção | A tarefa recebe `plano_folgas` apesar da premissa de âncora terminal sem modal. `app/escala/tests/test_f3_beco1_folga_na_lista.py:74`, `app/folha/portas_retencao.py:29`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_premissa_o_dia_C5_esta_retido_e_sem_porta` | A · produção | `nunca_bateu` ganha ação `c5` pelo mapa novo e cai em `porta_acao`. `app/escala/tests/test_classe_d_c5_por_dia.py:272`, `app/folha/portas_retencao.py:58`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_dia_C5_de_dono_CADASTRO_e_fio_do_admin` | A · produção | O vigia classifica `porta_acao` e sai do laço daquele dia antes de chegar ao ramo `fio_do_admin`. `app/escala/tests/test_classe_d_c5_por_dia.py:278`, `app/chamados/services/vigia_fio.py:636`, `app/chamados/services/vigia_fio.py:647`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_dia_C5_sem_dono_fica_no_alarme_como_e` | A · produção | A porta automática toma o lugar do caso `sem_porta/e/dia_na_lista_dono_nenhum`. `app/escala/tests/test_classe_d_c5_por_dia.py:285`, `app/chamados/services/vigia_fio.py:647`, `app/folha/portas_retencao.py:58`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_exportada_gera_uma_cabeca_idempotente_e_nao_toca_o_gravado` | A · produção | A Pauta DP recebe zero dias do predicado que compartilha com o C11 e pula a criação. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:51`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_dry_nao_escreve` · pautas | A · produção | O dry reporta zero candidatos após o filtro comum. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:88`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F3_queda_entre_cabeca_e_filhas_nao_deixa_meia_pauta` | A · produção | Sem candidato, o comando pula a escrita da filha onde o teste injeta a queda. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:153`, `app/pautas/tests/test_f3_beco1_pauta_exportada.py:158`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_F3_nao_toca_fechamento_chamado_nem_pergunta` | A · produção | A premissa encontra zero cabeças, antes da comparação do gravado. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:180`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F3_cabeca_feita_pelo_dp_nao_gera_segunda` | A · produção | O `DoesNotExist` vem da busca pela primeira cabeça, que o comando pulou ao receber zero dias. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:102`, `app/pautas/tests/test_f3_beco1_pauta_exportada.py:113`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F3_reverter_nao_estoura_em_pauta_feita` | A · produção | A mesma busca falha antes de chamar `--reverter`. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:102`, `app/pautas/tests/test_f3_beco1_pauta_exportada.py:124`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_C11_le_a_lista_lavrada_e_nao_chama_o_motor` | A · produção | A fixture falha em `plano_folgas` antes de preparar a lavra com o dia. `app/ponto/tests/test_cxr_tela_le_o_motor.py:386`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:410`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_C11_lavra_que_cobre_sem_dia_e_lista_vazia_sem_motor` | A · produção | A mesma fixture falha antes de preparar a lavra coberta e vazia. `app/ponto/tests/test_cxr_tela_le_o_motor.py:386`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:423`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_C11_fora_da_lavra_fica_sem_resposta_e_nao_chama_o_motor` | A · produção | A mesma fixture falha antes da leitura do caso sem cobertura da lavra. `app/ponto/tests/test_cxr_tela_le_o_motor.py:386`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:430`, `app/chamados/services/tarefa_do_dia.py:781`. |

### Escopo do construtor c8

- **Produção.** Corrigir a precedência no juiz da tarefa. Preservar a porta exigível do colaborador, do chamado ou do modal de validação. Publicar a ação cadastral do DP com seu dono pelo mesmo juiz, preservando a elegibilidade ao C11, à reata e à Pauta DP, e o alarme C5 quando o dia segue sem dono. O corte da OS6 exige coerência entre balde e botão. L-002 e PLANO-PADROES mantêm os leitores na mesma autoridade. L-129, LU-01 e LU-03 protegem as portas já exigíveis. L-040 e L-099 regem a lista e o dono do dia. L-092, com a emenda L-113, rege a preservação do TXT anterior. Manter os selos de horizonte, lote e leitura da lavra. `main:app/docs/PROMPTS.md:3400`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:88`, `app/docs/LEIS.md:122`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:149`, `app/docs/LEIS.md:155`, `app/docs/CORTES.md:534`, `app/docs/CORTES.md:535`, `app/docs/CORTES.md:537`, `app/docs/PLANO-PADROES.md:55`, `app/docs/PLANO-PADROES.md:101`, `app/escala/services/cadastro_realidade.py:489`, `app/escala/services/cadastro_realidade.py:517`, `app/escala/services/cadastro_realidade.py:591`.
- **Testes.** Vincular `dia` no `lambda` do Ruff, inicializar `_cels` no dublê do C13 e completar o dublê do C6 para fornecer o helper de retenção com os insumos da fixture. L-001 manda corrigir na origem. O selo do Ruff aponta para o arquivo infrator e a carga real inicializa `_cels` no construtor. `app/docs/LEIS.md:59`, `app/core/tests/test_contract_esmeril.py:24`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:120`, `app/ponto/turnos.py:3071`, `app/chamados/tests/test_e3_c8b_sem_banco.py:234`.

### Recomposição

**Sim, antes da próxima inteira.** A `main` local está 104 commits à frente de `8cca5719b`. `git log 8cca5719b..main -- <os 31 arquivos do diff>` retornou vazio, e o `git merge-tree` em modo de leitura mostrou zero marcas de conflito. O risco de integração está nas dependências vizinhas. O commit `57796e460` alterou o fechamento de disputa e a passagem de `agora` em `fio_vivo`. A base e a `main` ainda devolvem a tarefa sem a sobreposição da c7. Nenhum commit de cura desses 32 achados foi identificado. Passagem dos testes na base, na `main` ou na recomposição `[nao verificado]`. `.git/refs/heads/main:1`, `main:app/chamados/models.py:2350`, `main:app/chamados/juizes.py:1617`, `8cca5719b:app/chamados/services/tarefa_do_dia.py:773`, `main:app/chamados/services/tarefa_do_dia.py:773`.

## 03/12 15:38 · sessao b53f7e4b9d40 · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

**RESUMO** A suite agora escolhe a pista por vaga, certifica o pouso no host do aceite e refaz na pista 2 somente o vermelho exclusivo do smoke Chromium. `test_suite_sh.sh` saiu com rc 0. Os seis casos propostos passaram com dublês locais, e os seis mutantes deram rc 1. `bin/suite.sh:463–610,622–760` · `bin/tests/test_suite_sh.sh:146–175`

O **rc 0 do selo vigente ficou pendente**. O arquivo intocado exige a linha de aceite sem `host=` e usa `pista3` literal na âncora de um mutante. A execução integral também chama `git commit` na fixture, operação vedada para esta volta. A prova local dos casos novos usou dublês de SSH, Git e trava com o certificador real. Recibos, camadas e logs das pistas em produção [nao verificado]. `bin/tests/test_suite_rota_pista.sh:149–156,177,504–508` · `bin/pista_certifica.sh:41–72,79–108`

| Item | Sítio | Correção | rc observado com dublês |
|---|---|---|---|
| a | `bin/suite.sh:463–515,559–571` | Prioriza vaga na `pista3`, depois na `pista`. Compara as estimativas de cada host e usa a VM quando nenhuma cabe no limite. | 0 na pista e na trava dublada |
| b | `bin/suite.sh:601–610,738–744,763–774` | Envia a inteira de pouso com as `LABELS` da régua e exige certificação. | 0 |
| c | `bin/suite.sh:83–95,119–169,537–539,577–590` | Rota, foto e remedição usam os destinos da porta de montagem e o mesmo filtro de resíduos. Mudanças rastreadas contam como fonte. | 0 com resíduos cobertos e 3 na remedição com mudança rastreada |
| d | `bin/suite.sh:622–631,641–719` | Aceita ID válido com SSH 255. `espera` e `log` usam o host do aceite. | 0 com ID válido e 71 após esgotar a coleta |
| e | `bin/suite.sh:738–744` · `bin/pista_certifica.sh:41–72,79–108` | Aplica o mesmo certificador às provas das duas pistas. A recusa encerra a execução com infra. | 0 com provas válidas e 71 com camadas divergentes |
| f | `bin/suite.sh:440–462,601–608,746–760` · `app/core/tests/test_smoke_chromium.py:128` | Confere todos os cabeçalhos `FAIL` e `ERROR` e seus totais. Abre novo pedido com o mesmo SHA e seleção quando todas as falhas são de `SmokeChromiumTest`. | 0 após repetição verde e 1 no vermelho misto |

Os REDs observaram a perda da vaga ou da menor estimativa, o desvio do pouso, a perda do HEAD limpo, a coleta no host errado, a aceitação de camadas divergentes e a inversão dos dois resultados de Chromium. Três mutações complementares também deram rc 1 nos respectivos casos. Remover o limite fez a rota pedir com as duas pistas acima do teto. Remover o filtro da foto levou resíduos junto com a fonte nova. Remover o filtro da remedição fez `--na-vez` recusar os resíduos da montagem. `bin/suite.sh:155,440–462,514,537–539,559–571,583–589,643,738–755` · `bin/tests/test_suite_sh.sh:158–173`

```text SELO
# No selo vigente, alinhar as asserções de aceite e o carimbo do mutante:
#   ROTA PISTA: job=  →  ROTA PISTA: host=pista3 job=
# Em coleta_espera, atualizar a âncora de `pista3 espera "$id"` para `"$host" espera "$id"`.
# Inserir o bloco abaixo antes de _arvore "$T/vivo". Usa _arvore, _roda, _n, _trava e _falha.

_par_ssh() {
  local a="$1"
  cp "$R/bin/arvore_do_push.sh" "$a/bin/arvore_do_push.sh" || return
  mkdir -p "$a/app/staticfiles" || return
  printf 'fixture\n' > "$a/app/staticfiles/dado"
  cat > "$a/fakebin/ssh" <<'SSH'
#!/usr/bin/env bash
set -uo pipefail
B=$(dirname "$(dirname "$0")")
while [ "${1:-}" = -o ]; do shift 2; done
host="$1"; shift
case "$host" in
  pista3) modo=${SELO_3:-livre}; n=1126120003; amostra=1126090003_cccccccc; minuto=20 ;;
  pista) modo=${SELO_2:-livre}; n=1126120002; amostra=1126090002_dddddddd; minuto=10 ;;
  *) exit 2 ;;
esac
printf '%s %s\n' "$host" "$*" >> "$B/ssh.chamadas"
case "$1" in
  ping)
    [ "$modo" != fora ] || exit 255
    printf 'pista ok %s nucleos=8 2026-11-26 12:00:00\n' "$host" ;;
  estado)
    if [[ "$modo" == cheia* ]]; then
      printf '%s fim rc=0\n' "$amostra"
      printf '%s rodando desde 2026-11-26 11:59:00\n' 1126115900_aaaaaaaa 1126115901_bbbbbbbb
      if [ "$modo" = cheia_longa ]; then
        printf '%s na fila\n' 1126115902_aaaaaaaa 1126115903_bbbbbbbb 1126115904_cccccccc 1126115905_dddddddd 1126115906_eeeeeeee
      fi
    fi ;;
  pede)
    s="$2"; shift 3
    git -C "$B" ls-tree -r --name-only "refs/pista/$s" > "$B/pede.arvore" || exit 2
    printf '%s\n%s\n' "$s" "$*" > "$B/pede.$host"
    printf '%s_%s\n' "$n" "${s:0:8}"
    if [ "$modo" = aceita255 ]; then exit 255; fi ;;
  espera|log)
    if [ "$1:$2" = "espera:$amostra" ]; then
      printf 'id=%s rc=0 inicio=2026-11-26 09:00:00 fim=2026-11-26 09:%s:00\n' "$amostra" "$minuto"
      exit 0
    fi
    [ -s "$B/pede.$host" ] || exit 2
    { read -r s; read -r labels; } < "$B/pede.$host"
    [ "$2" = "${n}_${s:0:8}" ] || exit 2
    rc=0; total=0; camadas=sha256:camadas-duble
    case "$modo" in chromium) rc=1; total=1 ;; misto) rc=1; total=2 ;; sem_prova) camadas=sha256:outras ;; esgota_log) [ "$1" != log ] || exit 255 ;; esac
    if [ "$1" = espera ]; then
      printf 'id=%s sha=%s rc=%s inicio=2026-11-26 12:00:01 fim=2026-11-26 12:01:00\nimagem=duble oom=0\n' "$2" "$s" "$rc"
      exit "$rc"
    fi
    [ "$3" = 1000000 ] || exit 2
    printf 'AMBIENTE job=%s\nAMBIENTE sha=%s\nAMBIENTE imagem_camadas=%s\nAMBIENTE argv=%s\nFound 2 test(s).\n' "$2" "$s" "$camadas" "$labels"
    if [ "$total" -gt 0 ]; then
      printf 'FAIL: test_sem_erro_de_console_nas_DUAS_cascas (core.tests.test_smoke_chromium.SmokeChromiumTest.test_sem_erro_de_console_nas_DUAS_cascas)\n'
    fi
    if [ "$total" = 2 ]; then printf 'FAIL: test_a (appA.tests.test_x.T.test_a)\n'; fi
    printf 'Ran 2 tests in 0.5s\n'
    if [ "$rc" = 0 ]; then echo OK; else printf 'FAILED (failures=%s)\n' "$total"; fi ;;
  *) exit 2 ;;
esac
SSH
  chmod +x "$a/fakebin/ssh"
}
_par_pouso() {
  SELO_3="$2" SELO_2="$3" _roda "$1" --dir "$1"_copia --motivo "pouso SELO" "${@:4}" [nao verificado]
}
_par_prova() {
  local a="$1" host="$2" n="$3" sha="$4" id
  id="${n}_${sha:0:8}"
  grep -qxF "$host pede $sha --only appA appB" "$a/ssh.chamadas" &&
  grep -qxF "$host espera $id" "$a/ssh.chamadas" &&
  grep -qxF "$host log $id 1000000" "$a/ssh.chamadas" &&
  grep -qxF "ROTA PISTA: host=$host job=$id sha=$sha" "$a/out" &&
  grep -qxF "ROTA PISTA: fim job=$id sha=$sha rc=0 certifica_rc=0" "$a/out" &&
  grep -q "^CERTIFICA sha=$sha " "$a/out" && [ "$(cat "$a/rc")" = 0 ] && [ "$(_trava "$a")" = 0 ]
}
_par_casos() {
  local a="$1" c="$1"_copia sha d foto
  sha=$(git -C "$c" rev-parse HEAD) || return 1

  _par_pouso "$a" livre livre
  _par_prova "$a" pista3 1126120003 "$sha" && [ "$(_n ' pede ' "$a/ssh.chamadas")" = 1 ] \
    || _falha 'pouso: esperava um pedido certificado na pista3' [nao verificado]

  for d in .ruff_cache .hypothesis .mypy_cache staticfiles logs media __pycache__; do
    mkdir -p "$c/app/$d"
    printf 'fixture\n' | tee "$c/app/$d/residuo.log" > "$c/app/$d/residuo.dat"
  done
  _par_pouso "$a" livre livre
  _par_prova "$a" pista3 1126120003 "$sha" && [ "$(_n ' pede ' "$a/ssh.chamadas")" = 1 ] \
    || _falha 'cache: o pouso perdeu o HEAD certificado' [nao verificado]
  printf 'x = 2\n' > "$c/app/appA/novo.py"
  SELO_3=livre SELO_2=livre _roda "$a" --dir "$c" --only appA
  foto=$(sed -n '1p' "$a/pede.pista3")
  [ "$(cat "$a/rc")" = 0 ] && [ "$foto" != "$sha" ] &&
    grep -qxF 'app/appA/novo.py' "$a/pede.arvore" && ! grep -q '/residuo\.' "$a/pede.arvore" \
    || _falha 'cache: a foto perdeu a fonte nova ou incluiu resíduo'
  rm -- "$c/app/appA/novo.py"

  SELO_3=cheia_longa SELO_2=cheia_longa _roda "$a" --dir "$c" --only appA
  [ "$(cat "$a/rc")" = 0 ] && grep -q '^ROTA VM:' "$a/out" &&
    [ "$(_trava "$a")" = 1 ] && [ "$(_n ' pede ' "$a/ssh.chamadas")" = 0 ] \
    || _falha 'pistas cheias: esperava VM uma vez sem pedido'
  _par_pouso "$a" cheia cheia
  _par_prova "$a" pista 1126120002 "$sha" || _falha 'pistas cheias: perdeu a menor estimativa'

  _par_pouso "$a" cheia aceita255
  _par_prova "$a" pista 1126120002 "$sha" && [ "$(_n ' pede ' "$a/ssh.chamadas")" = 1 ] \
    || _falha 'pista3 cheia: esperava vaga, aceite e provas da pista 2'
  _par_pouso "$a" cheia sem_prova
  [ "$(cat "$a/rc")" = 71 ] && grep -q 'certificador rc=1' "$a/out" && [ "$(_trava "$a")" = 0 ] \
    || _falha 'pista 2: camadas divergentes passaram ou caíram na VM'
  _par_pouso "$a" cheia esgota_log
  [ "$(cat "$a/rc")" = 71 ] && [ "$(_n '^pista log ' "$a/ssh.chamadas")" = 3 ] && [ "$(_trava "$a")" = 0 ] \
    || _falha 'pista 2: transporte pós-aceite perdeu o host ou o rc 71'

  _par_pouso "$a" chromium livre
  _par_prova "$a" pista 1126120002 "$sha" &&
    [ "$(awk '$2 == "pede" || $2 == "log" { print $1, $2 }' "$a/ssh.chamadas")" = \
      "$(printf '%s\n' 'pista3 pede' 'pista3 log' 'pista pede' 'pista log')" ] \
    || _falha 'Chromium só: esperava novo pedido na pista 2 após o log da pista3'

  _par_pouso "$a" misto livre
  [ "$(cat "$a/rc")" = 1 ] && grep -qxF 'FAILED (failures=2)' "$a/out" &&
    [ "$(_trava "$a")" = 0 ] && [ "$(_n '^pista3 pede ' "$a/ssh.chamadas")" = 1 ] &&
    [ "$(_n '^pista pede ' "$a/ssh.chamadas")" = 0 ] \
    || _falha 'Chromium misto: esperava vermelho sem repetição'
}
_arvore "$T/duas" "$R/bin/suite.sh" && _par_ssh "$T/duas" && _par_casos "$T/duas" \ [nao verificado]
  || _falha 'fixture de duas pistas'
```

O texto abaixo substitui o parágrafo da rota e a linha de certificação da skill. `.claude/skills/suite-e-pistas/SKILL.md:15–19,45` · `bin/suite.sh:537–571,622–631,738–760`

```text SKILL
A rota de suite com `--dir` atende recortes `--only` e `--volta` e inteiras [nao verificado]
`--motivo "pre-opus <OBRA>"` e `--motivo "pouso <OBRA>"`. Escolhe `pista3` [nao verificado]
com vaga, depois a pista 2 (`pista`) com vaga. Com as duas cheias, escolhe
a menor estimativa dentro do limite de 30 minutos ou de `--espera`, quando
menor. Na decisão por capacidade, a VM entra pela trava quando nenhuma
pista está disponível dentro do limite. A rota lê os resíduos pela mesma
fonte do `--na-vez`. No aceite sai `ROTA PISTA: host=<h> job=<id> sha=<40>`.
`espera` e `log` usam esse host. Falha de transporte após o aceite sai
`ERRO-INFRA PISTA` rc 71. Vermelho exclusivo do smoke Chromium na pista3
abre um novo pedido na pista 2 com o mesmo SHA e seleção depois de
encerrado o primeiro job.

PISTA 2 (`ssh pista`) e pista3 certificam o pouso inteiro com [nao verificado]
`bin/pista_certifica.sh <sha> <log> <saida-do-espera>` rc 0. Colha log e
recibo do mesmo job no host do aceite. As provas são camadas da imagem
iguais às da VM, `AMBIENTE sha=` igual ao SHA do pouso e execução inteira [nao verificado]
com todas as `LABELS` uma vez, `Ran = Found − QUARENTENA-PODADO`, `rc=0`
e `oom=0` no recibo. Recusa da certificação encerra a rota com rc 71.
```

```json
{
  "mutantes": [
    {
      "nome": "primeira_estimativa_serve",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "      melhor=$estimativa",
      "depois": "      melhor=$estimativa\n      break"
    },
    {
      "nome": "pouso_inteiro_na_vm",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "then _RP_POUSO=1; fi",
      "depois": "then _RP_POUSO=0; fi"
    },
    {
      "nome": "remover_filtro_da_rota",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "st=$(_status_sem_residuos \"$st\" \"${alvos[@]}\")\n  ign=",
      "depois": "st=$st\n  ign="
    },
    {
      "nome": "espera_pouso_no_host_fixo",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "\"$host\" espera \"$id\" > \"$_RP_PROVAS/espera\"",
      "depois": "pista3 espera \"$id\" > \"$_RP_PROVAS/espera\""
    },
    {
      "nome": "certificador_rc_ignorado",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "[ \"$cert_rc\" = 0 ] || { _rota_infra",
      "depois": "true || { _rota_infra"
    },
    {
      "nome": "inverter_condicao_chromium",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "        _rp_so_chromium \"$lg\" \"$ver_l\"; then",
      "depois": "        ! _rp_so_chromium \"$lg\" \"$ver_l\"; then"
    }
  ]
}
```

```text
OBRA: ROTA-PISTA-PRIMEIRO

Escolhe a pista de suite por vaga e vincula as provas ao host do aceite. [nao verificado]

LEI-AKITA: origem=bin/suite.sh::_rota_pista, testemunha=bin/tests/test_suite_sh.sh:146 e bloco SELO, RED=base e seis mutantes rc 1 com dublês; selo vigente pendente em bin/tests/test_suite_rota_pista.sh:177, quem-mais-le=bin/volta_intermediaria.sh:32 e bin/pista_certifica.sh:22, juizes novos=0, padrao=n/a (instrumento).
```

## 03/12 15:35 · sessao 39d9710bf913 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

RESUMO. O juiz trata o `.rc` com recibo `LANCADO` e primeiro token `rc=0` ou `0` como colhido. A regra vale para as três listas e para `--filtra-encadeados`. `bin/rc_sem_colher.py:137`, `:152`, `:156`, `:403`, `:501`.

| Item | Sítio | Correção | rc observado |
|---|---|---|---|
| (a) rc zero | `bin/rc_sem_colher.py:152`, `bin/tests/test_rc_sem_colher.sh:895` | `rc=1` com recibo continua listado. O mutante elimina a exigência de zero. | `3` |
| (a) `LANCADO` | `bin/rc_sem_colher.py:147`, `:501`, `bin/tests/test_rc_sem_colher.sh:878` | O zero com recibo sai das três listas. O zero fora da trilha continua listado, inclusive com trilha ausente ou vazia. O mutante elimina a exigência de recibo. | `3` |
| (b) `RESERVADO` | `bin/rc_sem_colher.py:147`, `bin/tests/test_rc_sem_colher.sh:900` | A reserva sem lançamento mantém o rc na lista. O mutante aceita a reserva como recibo. | `3` |
| (b) trilha incompleta | `bin/rc_sem_colher.py:144`, `:485`, `bin/tests/test_rc_sem_colher.sh:905` | Linha sem quebra final, coluna vazia ou total diferente de sete gera diagnóstico. O mutante desativa a validação. | `1` em ambos os modos |
| (c) filtro | `bin/rc_sem_colher.py:156`, `:488`, `bin/tests/test_rc_sem_colher.sh:920` | Lê caminhos relativos e absolutos e devolve os três pendentes na ordem e na grafia da entrada. O mutante repassa toda a entrada. | `0` |

**RED local.** Na base, os cinco casos novos retornaram `1`. O juiz listava o intermediário, aceitava a trilha de seis colunas e rejeitava a flag como desconhecida. Com a correção, os cinco casos retornaram `0` e cada mutante fez seu caso retornar `1`. `bin/tests/test_rc_sem_colher.sh:878`, `:895`, `:900`, `:905`, `:920`, `:1085`.

A execução adaptada usou um `HEAD` simulado nas fixtures e aplicou as mutações em memória. Passaram 109 controles e caíram 95 mutantes. Ficaram de fora 11 controles e 30 mutantes vigentes. O `rc 0` do selo integral fica **[não verificado]** porque o selo cria commits nas fixtures, copia arquivos da lista fechada e exercita a gravação de bytecode. `bin/tests/test_rc_sem_colher.sh:70`, `:79`, `:446`, `:937`, `:1071`.

Na cópia, `python3 bin/rc_sem_colher.py --raiz <wt>` retornou `1` com `logs/ ausente`, sem traceback. `bin/rc_sem_colher.py:491`. Certificação pelo Code e pelo opus, disparo real e medidas das 22h **[não verificado]**.

```json
{
  "mutantes": [
    {
      "nome": "encadeado-sem-rc-zero",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "return rc_rel in lancados and txt.split()[:1] in (['rc=0'], ['0'])",
      "depois": "return rc_rel in lancados"
    },
    {
      "nome": "encadeado-sem-lancado",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "return rc_rel in lancados and txt.split()[:1] in (['rc=0'], ['0'])",
      "depois": "return txt.split()[:1] in (['rc=0'], ['0'])"
    },
    {
      "nome": "encadeado-aceita-reservado",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "if campos[1] == 'LANCADO':",
      "depois": "if campos[1] in ('LANCADO', 'RESERVADO'):"
    },
    {
      "nome": "encadeado-aceita-trilha-invalida",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "if not linha.endswith('\\n') or len(campos) != 7 or not all(campos):",
      "depois": "if False:"
    },
    {
      "nome": "encadeado-sem-filtro",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "        _filtra_encadeados(raiz, lancados)",
      "depois": "        print(sys.stdin.read(), end='')"
    }
  ]
}
```

```text
OBRA: CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA

LEI-AKITA: origem=bin/rc_sem_colher.py, testemunha=logs/acorda/disparos.tsv, RED=bin/tests/test_rc_sem_colher.sh:878 e :1085, quem-mais-le=ESPERA_UNICA (bin/disjuntor.py:2772) e vercodex (bin/rc_sem_colher.py:4), juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 15:35 · sessao 15b7938af191 · RAZAO-DA-SOBRA · construtor · origem=Code

A c19 corrige o teste para executar o helper real junto com o prólogo do calendário. Com `agora=AGORA`, o teste verifica zero leituras de `now` e `localtime(AGORA)`. Sem `agora`, verifica uma leitura e o repasse do instante devolvido. A guarda AST cobre as chamadas diretas a `now` após a atribuição de `hoje`. [Teste corrigido](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_degrau_dono_e_porta.py:647) [nao verificado]

**Verificação local.** Reproduzi o `0 != 1` na base. Com a cura, os 12 testes do recorte passaram. O módulo completo teve 72 sucessos e um erro de importação de `django.utils`, também reproduzido na base. O mutante em memória produziu uma falha de asserção e zero erros (`rc 1`), pois `now` foi chamado mesmo com `agora=AGORA`. Usei a âncora abaixo porque o executor histórico ainda aponta para a expressão anterior à c18. [Resultados](/home/ronald/wt-codex-razao-da-sobra-121013/app/r.md:3) [Executor histórico](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/e3_degrau_mutantes.py:127) [nao verificado]

O commit ficou pendente porque os metadados Git da cópia ficam fora dos diretórios autorizados para escrita. O `r.md` tem o resumo na primeira linha e as linhas `LEI-AKITA` e `OBRA` para uso com `-F`. Certificação pelo Code e pelo Opus [nao verificado]. [r.md](/home/ronald/wt-codex-razao-da-sobra-121013/app/r.md:1) [nao verificado]

```json MUTANTES
[
  {
    "arquivo": "app/colaboradores/services/calendario.py",
    "ancora": "    return agora if agora is not None else timezone.now()",
    "troca": "    return timezone.now()"
  }
]
```

## 03/12 15:34 · sessao 4ba32d32e51c · RAMO2-HERANCA-VAO · leitura · origem=Code

**RESUMO** — Rascunho para `r.md` com a foto de reversão de 11/2026 de todas as empresas de `juliani`, o lançamento destacado com SHA-256 e a comparação do TXT vigente antes e depois do apply. [bin/sonda_leitura.sh:239] [app/docs/RELATO.md:344] [app/folha/export.py:677]

O model usado pelo recálculo é `FechamentoMensal`. A sonda lê os 24 campos numéricos de `RUBRICAS` diretamente do gravado. Na linha `EMPRESA`, `periodo_fechado_id` identifica o registro do período, quando existe, e `status` é o marco da competência. Cada linha `COLAB` traz o ID do colaborador e o seu fechamento mensal, com `fechamento_id=null` se ainda não houver registro. [app/ponto/models.py:401] [app/ponto/models.py:923] [app/ponto/models.py:952] [app/ponto/services/fechamento.py:1648] [app/ponto/management/commands/recalcular_fechamento.py:54]

- `horas_trabalhadas`, `horas_noturnas`, `horas_extras`, `horas_extras_50`, `horas_extras_50_noturna`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_extras_100_noturna`, `horas_folga_trabalhada`, `horas_atraso`, `horas_saida_antecipada`, `horas_falta`, `horas_intra_indenizada`. [app/ponto/models.py:415–431] [app/ponto/services/fechamento.py:1263–1275]
- `turnos_abertos`, `minutos_previstos`, `dias_incertos`, `minutos_abonados`, `minutos_realizados`, `dias_previstos`. [app/ponto/models.py:432–449] [app/ponto/services/fechamento.py:1276–1286]
- `semanas_dsr_ok`, `semanas_dsr_perdido`, `horas_reflexo_dsr`, `saldo_banco_horas`, `inconsistencias`. [app/ponto/models.py:468–472] [app/ponto/services/fechamento.py:1277–1281]

`logs/RAMO2-HERANCA-VAO/reversao/snap.py` usa o schema selecionado pelo wrapper e faz a foto em uma transação `REPEATABLE READ, READ ONLY`. A consulta percorre todos os IDs de empresa e de colaborador em ordem crescente. Os `Decimal` saem como texto, preservando as casas decimais. [bin/sonda_leitura.sh:239] [app/chamados/tests/cef_c3_sonda.py:21] [app/colaboradores/models.py:40] [app/colaboradores/models.py:321] [app/ponto/models.py:415]

```python SNAP
import json

from django.db import connection, transaction
from django.db.models import F

from colaboradores.models import Colaborador, Empresa
from folha.export import competencia_entregue, hash_do_txt
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.models import FechamentoMensal, PeriodoFechado
from ponto.services.fechamento import marcos_da_competencia


MES = 11
ANO = 2026


def emitir(tipo, **dados):
    print(tipo, json.dumps(dados, sort_keys=True, default=str))


if connection.schema_name != "juliani" or connection.settings_dict["NAME"] != "saas_hasner":
    raise RuntimeError("A sonda exige o schema juliani no banco saas_hasner.")

with transaction.atomic(), connection.cursor() as cursor:
    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    emitir("SNAP", schema="juliani", mes=MES, ano=ANO)

    empresas = Empresa.objects.order_by("pk").values_list("pk", flat=True)
    for empresa_id in empresas:
        periodo_id = (
            PeriodoFechado.objects.filter(empresa_id=empresa_id, mes=MES, ano=ANO)
            .values_list("pk", flat=True)
            .first()
        )
        marcos = marcos_da_competencia(empresa_id, MES, ANO)
        vigente = competencia_entregue(empresa_id, MES, ANO, registro=True)

        emitir(
            "EMPRESA",
            empresa_id=empresa_id,
            periodo_fechado_id=periodo_id,
            status=marcos["marco"],
            trancada=marcos["trancada"],
        )
        emitir(
            "TXT",
            empresa_id=empresa_id,
            exportada="sim" if vigente is not None else "nao",
            exportacao_id=vigente.pk if vigente is not None else None,
            hash_sha256=vigente.hash_sha256 if vigente is not None else None,
            sha256_conteudo=hash_do_txt(vigente.conteudo) if vigente is not None else None,
        )

        fechamentos = FechamentoMensal.objects.filter(
            colaborador__empresa_id=empresa_id, mes=MES, ano=ANO
        ).order_by("colaborador_id").values(
            "colaborador_id", "status", *RUBRICAS, fechamento_id=F("pk")
        )
        por_colaborador = {linha["colaborador_id"]: linha for linha in fechamentos}

        colaboradores = (
            Colaborador.objects.filter(empresa_id=empresa_id)
            .order_by("pk")
            .values_list("pk", flat=True)
        )
        for colaborador_id in colaboradores:
            linha = por_colaborador.get(colaborador_id)
            if linha is None:
                linha = {
                    "colaborador_id": colaborador_id,
                    "fechamento_id": None,
                    "status": None,
                }
            emitir("COLAB", empresa_id=empresa_id, **linha)

print("FIM-DA-SONDA")
```

**Lançamento antes do pouso.** A partir da raiz do repo, com `snap.py` no caminho indicado, o bloco destaca a captura e publica `r.rc` ao terminar. `rc=0` passa pela captura, pela conferência da última linha e por `sha256sum -c`. O SHA publicado preserva a foto de referência contra relançamento. Antes do apply, valide novamente com `(cd logs/RAMO2-HERANCA-VAO/reversao && sha256sum -c comp11_antes.sha256)`. [app/docs/RELATO.md:344] [.claude/skills/dinheiro-e-exportacao/SKILL.md:20] [.claude/skills/raias-e-pouso/SKILL.md:59] [bin/tests/test_acorda.sh:75]

```bash LANCA
(
    umask 077
    R="$PWD/logs/RAMO2-HERANCA-VAO/reversao"
    setsid -f bash -euo pipefail -c '
        R=$1
        exec 9<"$R"
        flock -n 9
        if [[ -e "$R/comp11_antes.sha256" ]]; then
            printf "%s\n" "A foto anterior ja tem SHA publicado." >&2 [nao verificado]
            exit 1
        fi

        gravar_rc() {
            rc=$?
            printf "rc=%s %s\n" "$rc" "$(date +%T)" >"$R/r.rc.novo"
            mv -T -- "$R/r.rc.novo" "$R/r.rc"
        }
        trap gravar_rc EXIT

        bash bin/sonda_leitura.sh "$R/snap.py" >"$R/comp11_antes.out"
        test "$(tail -n 1 "$R/comp11_antes.out")" = FIM-DA-SONDA

        cd "$R"
        sha256sum comp11_antes.out >comp11_antes.sha256.novo
        sha256sum -c comp11_antes.sha256.novo
        mv -T -- comp11_antes.sha256.novo comp11_antes.sha256
    ' bash "$R" </dev/null >>"$R/lanca.out" 2>&1
)
```

**Prova depois do apply.** Rode o mesmo `snap.py` pelo wrapper e capture `comp11_depois.out`. Com as duas capturas bem-sucedidas e terminadas em `FIM-DA-SONDA`, compare todas as linhas `^TXT ` de `comp11_antes.out` e `comp11_depois.out` por `empresa_id`. Para cada empresa exportada, a linha deve manter `exportada="sim"`, o mesmo `exportacao_id` e os mesmos dois hashes. Em cada captura, `hash_sha256` deve ser igual a `sha256_conteudo`. Isso verifica a identidade do registro vigente e o conteúdo guardado do TXT. Se todas as linhas trouxerem `exportada="nao"` nos dois lados, o resultado é ausência de TXT vigente nas duas fotos de 11/2026. [bin/sonda_leitura.sh:239–243] [app/folha/export.py:677–699] [app/folha/models.py:83–86] [app/folha/models.py:174–186] [app/folha/export.py:568–579]

A entrega é o rascunho acima. A execução, o estado atual por empresa e o resultado pós-apply estão [nao verificado].

## 03/12 15:34 · sessao 938aa7538940 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 15:31 · sessao 5327f6320301 · INSTRUMENTO-SO-COM-EFEITO · leitura · origem=Code

RESUMO — 20 linhas auditadas: **9 COM EFEITO**, **8 NO AR SEM EFEITO**, **2 SEM CHAMADOR**, **1 [nao verificado]**. Completude do censo [nao verificado]. `anexo2.txt §§1–3`

| obra | pouso | arquivo | chamador | efeito (arquivo:linha hora) | veredito | [nao verificado]
|---|---|---|---|---|---|
| PAR-RELAMPAGO-A-LISTA-DO-ADMIN — cron | `e216b756a`, 26/11 12:49 pelo RELATO. `app/docs/RELATO.md:973` | `app/config/crons.py:605`, `app/ponto/management/commands/detectar_par_relampago.py:214` | **Nenhum para a forma pousada.** O crontab das 06:26 ainda passa `--retratar`, opção retirada do comando. `anexo2.txt §2`, `app/docs/RELATO.md:973`, `app/ponto/management/commands/detectar_par_relampago.py:214` | A execução válida imprime `APPLY` na linha 277. `logs/par_relampago.log` tem 248 linhas e mtime 03/12 06:26. Execução válida e primeira/última entrada [nao verificado]. `anexo2.txt §3` | **SEM CHAMADOR** |
| CODEX-3-JA | `f69a1cebf`, 26/11, já no main às 16:26. Hora Git [nao verificado]. `app/docs/PROMPTS.md:3058`, `app/docs/RELATO.md:869`, `app/docs/RELATO.md:895` | `bin/codex_vagas.conf`, `bin/codex_admissao.py:54`, `bin/codex_pergunta.sh:542` | Sessão via `app/docs/MODO-CHAT-CODEX.md:24`; wrapper lê a configuração e chama a admissão em `bin/codex_pergunta.sh:542`, `:609`. O teto atual é 4. `bin/codex_vagas.conf:1` | Vaga 3 em uso em 26/11 17:48; três admissões observadas em 29/11 17:37. `app/docs/RELATO.md:841`, `:18009`. Escrita em `logs/codex/vagas.log` e `logs/vagas/vaga.k.json` em `bin/codex_pergunta.sh:587`, `:662`, `:664`. Extremos [nao verificado], agregados no `anexo2.txt §3`. | **COM EFEITO** |
| CLEAR-NAO-PARA-A-NOITE v4b | `b4798cbf4`, 26/11 18:54. `anexo2.txt §1` | `bin/hook_stop_fila1.py:1370`, `bin/orcamento_contexto.py:95` | Stop. `.claude/settings.json:9`, `anexo2.txt §2` | `CLEAR-NOITE` é escrito em `logs/sessao/orcamento.log`. `bin/hook_stop_fila1.py:1131`, `:1396`, `:1403`. Aviso observado em 28/11 16:18 e sessão seguindo a fila em 02/12 18:05. `app/docs/RELATO.md:687`, `:68`. Último carimbo geral 03/12 15:21:57; extremos de `CLEAR-NOITE` [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| VIGIA-DISCO v3 | `c335fc504`, 26/11 18:55. `anexo2.txt §1` | `bin/disco_estado.py`, `bin/retencao_disco.py`, `bin/relato.sh:44` | `hasner-relato.timer` → serviço → `bin/relato.sh:44` e `:46`. `anexo2.txt §2`, `bin/hasner-relato.service:15` | Em 03/12, mtime 15:19 de `logs/disco/df.tsv` (1.319 linhas), `retencao.tsv` (1.386) e `linha.md`; `consumidores.tsv` às 14:26. Escritores `bin/disco_estado.py:216`, `:254`, `:352`, `bin/retencao_disco.py:490`. Primeira/última hora de entrada e volume removido [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| SUITE-ROTEIA-PARA-PISTA | `b0cf0c2cd`, 26/11 19:35. `anexo2.txt §1`, `app/docs/RELATO.md:15027` | `bin/suite.sh:459` | `bin/volta_intermediaria.sh:33` chama `--volta`. | Pedido e recibo de suite em `bin/suite.sh:464`, `:471`, `:514`; saída capturada em `$OUT.log` por `bin/volta_intermediaria.sh:48`. Sem efeito elegível demonstrado além das rodadas de teste. Primeira/última entrada do arquivo do chamador [nao verificado]. `anexo2.txt §3` | **NO AR SEM EFEITO** |
| AGENTE-NO-MODELO-NA-FONTE v6 | `78cb8aee4`, 26/11 20:29. `anexo2.txt §1`, `app/docs/RELATO.md:15037` | `bin/disjuntor.py:2739`, `CLAUDE.md`. `app/docs/RELATO.md:816` | PreToolUse. `.claude/settings.json:68`, `anexo2.txt §2` | `logs/sessao/disjuntor.log` recebe `NEGOU`. `bin/disjuntor.py:213`, `:3178`. Cópia raspada de `NEGOU POLLING` em 26/11 21:38:10 e 03/12 15:09:15. `app/docs/RELATO.md:12359`, `:11733`. O último horário coincide com o último carimbo geral do anexo; linhas privadas [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| SUITE-ROTEIA-F2 | `a6e4ed534`, 26/11 20:59. `anexo2.txt §1`, `app/docs/RELATO.md:15058` | `bin/suite.sh:519` | Sessão, inteira com `--dir` e motivo `pre-opus`. `.claude/skills/suite-e-pistas/SKILL.md:12`, `bin/suite.sh:521`, `app/docs/RELATO.md:17811` | Recibo de teste via stdout em `bin/suite.sh:513`. Rodada posterior documentada em 29/11 12:31. `app/docs/RELATO.md:17840`. Sem efeito elegível demonstrado; primeira/última entrada de trilha [nao verificado]. `anexo2.txt §3` | **NO AR SEM EFEITO** |
| V6-LISTA-ORFAS | `123713978`, 26/11 21:45 pelo RELATO. `app/docs/RELATO.md:15095`, `app/docs/BACKLOG.md:2328` | `bin/rc_sem_colher.py`, `bin/disjuntor.py:2772` | Espera única da sessão. `bin/disjuntor.py:2772`, `app/docs/RELATO.md:15062` | Sem trilha persistente própria. O juiz imprime `RC SEM COLHER` e devolve o status à espera. `bin/rc_sem_colher.py:454`, `:463`, `bin/disjuntor.py:2772` | **NO AR SEM EFEITO** |
| CODEX-CONSTROI-MOTOR — guarda `p_teste` | `279aac944`, 28/11 00:25 pelo RELATO. `app/docs/BACKLOG.md:2330`, `app/docs/RELATO.md:16053` | `bin/codex_pergunta.sh`, `bin/disjuntor.py`, `CLAUDE.md`. `app/docs/RELATO.md:15948` | **Nenhum para `p_teste` no HEAD.** A fase 1 do wrapper retirou a guarda. `bin/disjuntor.py:2766`, `:2834` | Efeito isolado de 28/11 00:25 até a substituição às 23:33 [nao verificado]. As trilhas atuais do wrapper são partilhadas. `app/docs/RELATO.md:16849`, `bin/codex_pergunta.sh:709`, `anexo2.txt §3` | **SEM CHAMADOR** |
| CUSTO-DE-COORDENACAO F1 v8 | `824500282`, 28/11, entre o rearme às 15:26:20 e a conferência às 15:47. Hora Git [nao verificado]. `app/docs/RELATO.md:744`, `:16533` | `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, `bin/mao_unica.py`. `app/docs/BACKLOG.md:2336`, `app/docs/RELATO.md:16533` | PreToolUse, Stop e guarda de merge. `.claude/settings.json:9`, `:68`, `bin/commit_msg.sh:39`, `bin/disjuntor.py:1885` | Negativas de CENSO em 28/11 16:43:28 e 03/12 15:07:00 na cópia raspada. `app/docs/RELATO.md:12149`, `:11737`. Escrita em `logs/sessao/disjuntor.log` por `bin/disjuntor.py:213`, `:3178`, `:3603`. Extremos privados [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| PISTA3-NA-ESTEIRA — ROTA-PISTA3, host fixo | `b836e7d63` associado à rota viva; troca registrada em 28/11 16:29. Hora Git [nao verificado]. `app/docs/RELATO.md:77`, `:16555` | `bin/suite.sh:360`, `:397`, `:478` | `bin/volta_intermediaria.sh:33` e sessão. `app/docs/RELATO.md:102` | Três pedidos encaminhados à pista3 em 03/12 14:47, todos de suite ou mutantes. `app/docs/RELATO.md:102`. `bin/suite.sh:471` imprime a rota. Sem efeito elegível demonstrado; extremos do arquivo do chamador [nao verificado]. `anexo2.txt §3` | **NO AR SEM EFEITO** |
| clear_auto — CUSTO F5(d) | Host, em uso documentado em 28/11 21:23. Commit e hora Git do script/timer [nao verificado]. `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:687` | `~/clear_auto.py`, `clear-auto.timer`, `clear-auto.service`. `app/docs/PROMPTS.md:3275`, `anexo2.txt §2` | Timer → serviço, último acionamento em 03/12 15:22:12. `ExecStart` instalado [nao verificado]. `anexo2.txt §2` | Clears atribuídos ao automático em 28/11 21:23 e 03/12 04:59 no RELATO. `app/docs/RELATO.md:687`, `:47`. `logs/sessao/ultimo_clear.json` tem carimbo 03/12 15:21:22 e é gravado pelo SessionStart de `clear` ou `compact`. Escritor e extremos da trilha do serviço externo [nao verificado]. `.claude/settings.json:44`, `:57`, `bin/marco_de_clear.py:59`, `anexo2.txt §3` | **[nao verificado]** |
| CODEX-FAZ-TUDO-WRAPPER fase 1 | `c833c0c83`, 28/11 23:33 pelo RELATO. `app/docs/RELATO.md:16849` | `bin/codex_pergunta.sh`, `bin/disjuntor.py`. `app/docs/RELATO.md:16676` | Sessão via `lanca.sh` da obra. `app/docs/MODO-CHAT-CODEX.md:24` | Abertura do construtor em obra real às 01:03 de 29/11 e nova volta de construção às 01:19. `app/docs/RELATO.md:16863`, `:16869`. `logs/codex/chamadas.log` recebe início e fim em `bin/codex_pergunta.sh:729`, `:772`. Extremos [nao verificado], agregado no `anexo2.txt §3`. | **COM EFEITO** |
| CODEX-FAZ-TUDO-WRAPPER-2 | `c8fe9d364`, 29/11 14:13 pelo kit. `app/docs/KIT-EMERGENCIA.md:32` | `bin/codex_pergunta.sh:282`, `bin/disjuntor.py:2029`, `bin/commit_msg.sh:39` | Sessão via `lanca.sh` e hook de merge. `app/docs/MODO-CHAT-CODEX.md:24`, `bin/hooks.sh:73`, `bin/commit_msg.sh:39` | Recusa de merge por APROVA-DIFF às 14:21 de 29/11 e recusa de construção por JUIZ-FECHADA às 14:39, repetida noutra obra em 30/11 00:41. `app/docs/RELATO.md:17903`, `:17919`, `:17227`. O wrapper grava `.inventario` e `.recusa` em `bin/codex_pergunta.sh:1019`, `:1024`. Linhas e extremos dos arquivos por obra [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| N-PELA-MEDIDA | `4c9321cdc`, 30/11 00:35 pelo kit; deploy registrado às 00:36. `app/docs/KIT-EMERGENCIA.md:35`, `app/docs/RELATO.md:17221` | `bin/codex_pergunta.sh:636`, `bin/codex_health.sh`, `bin/codex_admissao.py`, `bin/codex_vagas.conf:1` | Wrapper chama a admissão e a sonda de saúde. `bin/codex_pergunta.sh:609`, `:636`, `bin/codex_health.sh:11` | Recusa pela nova comparação de latência em 30/11 00:36; primeira rajada com vaga 4 às 00:40 e 4/4 às 00:41. `app/docs/RELATO.md:17220`, `:17224`, `:17226`. Escrita de `logs/codex/vagas.log` e `logs/vagas/vaga.k.json` em `bin/codex_pergunta.sh:662`, `:664`. Extremos [nao verificado], agregados no `anexo2.txt §3`. | **COM EFEITO** |
| CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA c6 | `fd34afb9d`, 30/11 00:48. `anexo2.txt §1`, `app/docs/RELATO.md:17233` | `bin/rc_sem_colher.py`, `bin/hook_stop_fila1.py`. `app/docs/RELATO.md:17130`, `app/docs/BACKLOG.md:2334` | Espera única e Stop. `bin/disjuntor.py:2772`, `.claude/settings.json:9` | `OBRA OCIOSA` chegou à sessão por stdout, com ocorrência documentada em 30/11 02:14. `bin/rc_sem_colher.py:460`, `app/docs/RELATO.md:17343`. Sem trilha própria do despertar. O Stop escreve trilha compartilhada; ocorrências específicas da prova de PID [nao verificado]. `bin/hook_stop_fila1.py:47`, `:1827`, `anexo2.txt §3` | **NO AR SEM EFEITO** |
| CLAUDE-MD-ENXUTO-2 | `f10f329c0`, 02/12 21:50 pelo RELATO; marco documental `b83e72304` às 21:51. `app/docs/RELATO.md:474`, `app/docs/TICKETS.md:801` | `CLAUDE.md`, `.claude/skills/*/SKILL.md`, selos de preservação. `app/docs/RELATO.md:508`, `CLAUDE.md:114`, `bin/tests/test_claude_md_regras_preservadas.sh:26` | `hasner-relato.service` chama o publicador que lê `CLAUDE.md`. Carregamento efetivo das skills por sessão [nao verificado]. `bin/hasner-relato.service:15`, `bin/relato.sh:142`, `anexo2.txt §2` | Sem trilha própria de carregamento ou consumo. O publicador usa o repositório de destino e o anexo registra `logs/codex_estado/relato.lock` vazio às 15:16. Publicação da revisão e medida posterior de consumo [nao verificado]. `bin/relato.sh:27`, `:156`, `:158`, `anexo2.txt §3` | **NO AR SEM EFEITO** |
| B3-SOLTA | `ba5074c67`, 02/12, no main às 22:37; deploy verde às 23:46:57. Hora Git [nao verificado]. `app/docs/RELATO.md:444`, `:446`, `:410` | `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, `.claude/skills/paradas-e-avais/SKILL.md`. `app/docs/RELATO.md:465`, `:449` | PreToolUse, Stop e guarda de merge; rearme pelo terminal. `.claude/settings.json:9`, `:68`, `bin/commit_msg.sh:39`, `bin/disjuntor.py:3662` | Rearmes manuais documentados em 03/12 00:55. `app/docs/RELATO.md:53`. Escritor de `REARMA` em `bin/disjuntor.py:1691`, com atualização do RELATO em `:1639`. Primeira/última linha em `logs/sessao/disjuntor.log` e liberação automática `LIBERA (erro-bobo)` [nao verificado]. `bin/disjuntor.py:1412`, `anexo2.txt §3` | **COM EFEITO** |
| DASHBOARD-V2-ROTULO-A-MAO | `cd4f90648`, 03/12 02:33, revertido por `f5381f8e2`; re-pouso `cf4ddbd76` com deploy 02:45. Hora Git do re-pouso [nao verificado]. `app/docs/RELATO.md:18193`, `:18198`, `:18218`, `app/docs/BACKLOG.md:1971` | `app/core/views.py:253`, `app/templates/core/dashboard_colaborador_v2.html:79` | Rota HTTP do dashboard. `app/core/urls.py:17`, `app/core/views.py:274` | A view entrega o rótulo ao template na resposta HTTP. Sem trilha própria de render; smoke após o deploy [nao verificado]. O histórico de deploy registra a publicação. `app/core/views.py:255`, `:271`, `app/templates/core/dashboard_colaborador_v2.html:80`, `bin/deploy.sh:442`, `app/docs/RELATO.md:42` | **NO AR SEM EFEITO** |
| CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA — fatia 2 | `01987fb8b`, 03/12 14:56 pelo RELATO. `app/docs/RELATO.md:91`, `app/docs/BACKLOG.md:2338` | `bin/acorda.py:45`, `bin/pausar.sh:34` | A sessão chamou `--uma-vez` antes da espera, com rc 0, registrado às 15:20. A espera em código ainda chama apenas `rc_sem_colher.py`; o cron de `~/despertador/acorda_code.sh` é outro instrumento. `app/docs/RELATO.md:87`, `bin/disjuntor.py:2772`, `app/docs/BACKLOG.md:2359` | **Sem disparo.** `logs/acorda/disparos.tsv` tem 0 linhas, mtime 03/12 15:18. O código abre a trilha na linha 62 e grava `RESERVADO` e `LANCADO` nas linhas 84 e 90. Primeira e última entradas inexistentes na captura. `bin/acorda.py:47`, `anexo2.txt §3` | **NO AR SEM EFEITO** |

### Sem efeito — fatia na própria obra

- **PAR-RELAMPAGO-A-LISTA-DO-ADMIN** — acertar a chamada do cron das 06:26 e registrar a primeira execução válida da lavra. `app/config/crons.py:605`, `app/docs/RELATO.md:973`
- **SUITE-ROTEIA-PARA-PISTA**, **SUITE-ROTEIA-F2** e **PISTA3-NA-ESTEIRA / ROTA-PISTA3** — colher o recibo do encaminhamento de uma obra real, com arquivo, linha e hora. A fatia ROTA-PISTA-PRIMEIRO já pede recibo da próxima inteira de pouso. `bin/suite.sh:471`, `bin/volta_intermediaria.sh:48`, `app/docs/BACKLOG.md:2272`
- **V6-LISTA-ORFAS** e **ACORDA c6** — registrar na própria espera um despertar real com obra, motivo e hora, seguindo a prova que o juiz já devolve à sessão. `bin/disjuntor.py:2772`, `bin/rc_sem_colher.py:454`, `:460`, `app/docs/BACKLOG.md:2274`
- **CLAUDE-MD-ENXUTO-2** — fechar a medida de consumo pós-pouso da própria cura. A base anterior está registrada. `app/docs/RELATO.md:542`, `:17631`
- **DASHBOARD-V2-ROTULO-A-MAO** — colher o smoke do cartão após o re-pouso e registrar a observação do rótulo na rota viva. `app/docs/RELATO.md:42`, `:18218`, `app/templates/core/dashboard_colaborador_v2.html:80`
- **ACORDA fatia 2** — **ACORDA-LIGA**, já registrada. A sessão chamou o script e armou quatro planos; falta a primeira linha de lançamento de obra real em `logs/acorda/disparos.tsv`. `app/docs/BACKLOG.md:2273`, `app/docs/RELATO.md:87`, `:89`, `anexo2.txt §3`

As horas estão em UTC−3. Onde o anexo §1 tem cabeçalho de commit, usei sua hora; nas demais linhas, identifiquei a hora documental. A cópia não tem `.git`, `logs/` ou o arquivo da r1 [nao verificado diretamente no host]. A seção 1 perdeu cabeçalhos de vários blocos, e a seção 3 agrega `logs/codex`, `logs/fim` e `logs/vagas`. Por isso, os totais cobrem as linhas acima e os extremos privados marcados ficam em aberto. `anexo2.txt §§1–3`

O pouso do restante de **PISTA3-NA-ESTEIRA**, de **PISTA3-CHROMIUM-SAI**, de **CUSTO F4** e de **CRON-NAO-CABE-SOMBRA-87-MIN** está [nao verificado]; os registros disponíveis ainda mostram rodadas de pouso, verificação, cópia ou lançamento recusado. Os marcos `25e4a4475` e `bd55d2d1f` são rotulados como docs no anexo, e `2bdf699ce` e `93e305860` estão documentados como alterações de selo. Os blocos sem cabeçalho deixam [nao verificado] o vínculo de alterações adicionais em `bin/`, `.claude/` e `app/config/crons.py` com outros pousos. `app/docs/RELATO.md:83`, `:18324`, `:16387`, `:18315`, `:15018`, `:16061`, `anexo2.txt §1`

## 03/12 15:30 · sessao 47a59a51d800 · - · - · origem=Ronald (tmux)

- **CODEX-3-JA** — `f69a1cebf`, 26/11 entre 14:30 e 16:26, hora Git [nao verificado]. O wrapper lê a configuração e chama `codex_admissao.py`. A vaga 3 foi ocupada às 17:48, com registro em `app/docs/RELATO.md:841`. A trilha de vagas é agregada no anexo §3. **COM EFEITO.** `app/docs/PROMPTS.md:3058`, `app/docs/RELATO.md:895`, `bin/codex_pergunta.sh:362-366,542-549,662-664`.

- **AGENTE-NO-MODELO-NA-FONTE v6** — `78cb8aee4`, 26/11 20:29 pelo anexo §1. PreToolUse ativo. A projeção automática registra POLLING de 26/11 21:38:10 a 03/12 15:09:15 e MODELO de 27/11 10:14:28 a 30/11 04:29:10. O último POLLING coincide com o carimbo final de `logs/sessao/disjuntor.log` no anexo §3. Linhas na trilha privada [nao verificado]. **COM EFEITO.** `.claude/settings.json:68`, `bin/disjuntor.py:128,209-215,272-314,3178-3181`, `app/docs/RELATO.md:11733,11893,12321,12359`.

- **PAR-RELAMPAGO-A-LISTA-DO-ADMIN** — `e216b756a`, 26/11 12:49 no RELATO. O cron vivo da sonda conserva `--retratar`, opção retirada do comando na cópia. A saída normal da lavra vai para `logs/par_relampago.log`, mtime 03/12 06:26, 248 linhas e sem carimbos no anexo §3. O conteúdo do log e a existência de outra execução da nova lavra ficam [nao verificado]. **NO AR SEM EFEITO** pelo chamador apresentado. `app/docs/RELATO.md:973`, `app/config/crons.py:605`, `app/ponto/management/commands/detectar_par_relampago.py:214-220,274-277`.

- **CODEX-CONSTROI-MOTOR** — `279aac944`, 28/11 00:25. `bin/codex_pergunta.sh`, `bin/disjuntor.py`. O RELATO documenta a trava de testes da CCM Opção A em uso. A escrita de motor/models continuou bloqueada antes do próximo pouso, segundo o RELATO. Primeira/última linha atribuível à trava de teste particular da CCM [nao verificado]. `app/docs/BACKLOG.md:2330`, `app/docs/RELATO.md:15948,16053,16592-16593,16677-16679`.

- **CUSTO-DE-COORDENACAO F1 v8** — `824500282`, 28/11 após 15:26:20 e até 15:47, hora Git [nao verificado]. PreToolUse, Stop, commit-msg e `codex_pergunta.sh --censo`. A recusa de merge da C7 pelo B3 aparece às 18:03 no RELATO do dia 28. O CENSO do VIGIA-ORFAS foi fechado e a obra relançada às 14:28 de 29/11. Linhas na trilha privada [nao verificado]. **COM EFEITO.** `app/docs/RELATO.md:695,744,16533,17912`, `.claude/settings.json:9,68`, `bin/commit_msg.sh:39`, `bin/codex_pergunta.sh:584`, `bin/disjuntor.py:209-215,2687-2690,3054-3058,3594-3607`. F4 ficou em cópia segundo `app/docs/RELATO.md:16303,16387`.

- **CODEX-FAZ-TUDO-WRAPPER fase 1** — `c833c0c83`, 28/11 23:33. Chamador operacional `lanca.sh` por obra, descrito em `app/docs/MODO-CHAT-CODEX.md:24-30`. Em 29/11, o construtor de E4D c5 abriu às 01:03 e concluiu às 01:10 com 11 testes, tipo de escrita liberado na fase 1. O anexo §3 agrega o log de chamadas. **COM EFEITO.** `app/docs/RELATO.md:16849,16863,16866`, `bin/codex_pergunta.sh:259-263,729-735,976-978,1023-1026`.

- **CODEX-FAZ-TUDO-WRAPPER-2** — `c8fe9d364`, 29/11 14:13. Chamadores `lanca.sh` e `bin/commit_msg.sh:39`. O primeiro efeito identificado foi a recusa APROVA-DIFF às 14:21 de 29/11. A lista fechada barrou o construtor às 14:39 de 29/11 e 00:41 de 30/11, último exemplo localizado. Arquivos/linhas privadas [nao verificado]. **COM EFEITO.** `app/docs/KIT-EMERGENCIA.md:32`, `app/docs/RELATO.md:17903,17919,17227`, `bin/disjuntor.py:2029-2069`, `bin/codex_pergunta.sh:1019,1023-1026,1038`. CODEX-ALIVIA-1 foi absorvida neste pouso. `app/docs/RELATO.md:17283`.

- **N-PELA-MEDIDA** — `4c9321cdc`, 30/11 00:35 pelo KIT, pouso/deploy relatado às 00:36. `bin/codex_pergunta.sh:545,609,636` chama `codex_admissao.py` e `codex_health.sh`. A primeira recusa documentada pelo novo p95 foi às 00:36. A quarta vaga abriu às 00:40 e houve 4/4 ocupadas às 00:41. Trilhas `logs/codex/vagas.log` e `logs/vagas/vaga.k.json`, agregadas no anexo §3. **COM EFEITO.** `app/docs/KIT-EMERGENCIA.md:35`, `app/docs/RELATO.md:17220-17226`, `bin/codex_admissao.py:54,97`, `bin/codex_vagas.conf:1`, `bin/codex_pergunta.sh:362-366,443,500,587,662-664`, `bin/codex_health.sh:11-13`.

- **B3-SOLTA** — `ba5074c67`, 02/12 entre 22:34 e 22:37 no `main`, deploy às 23:46:57, hora Git [nao verificado]. Stop, PreToolUse e commit-msg. O RELATO documenta três rearmes por Ronald em 03/12 00:55. `logs/sessao/disjuntor.log` vai até 15:09:15 e o estado tem mtime 15:22, anexo §3. O evento `LIBERA B3 (erro-bobo)` automático e a atribuição do `orcamento.log` ao PreToolUse ficam [nao verificado]. `app/docs/RELATO.md:53,410,444-446`, `.claude/settings.json:9,68`, `bin/hook_stop_fila1.py:1567,1625`, `bin/commit_msg.sh:39`, `bin/disjuntor.py:386-388,1407-1413,1450-1453,1635-1639,1687-1694,3154,3183`.

## 03/12 15:29 · sessao b8cb20542586 · - · - · origem=Ronald (tmux)

- ACORDA fatia 2 pousou em `01987fb8b`, 03/12 14:56. A primeira chamada operacional documentada foi pela sessão antes da espera única, registrada às 15:20 com rc 0 e sem disparo. `logs/acorda/disparos.tsv` tinha 0 linhas às 15:23, com mtime 15:18. **NO AR SEM EFEITO** se a chamada comprovada pela sessão conta como chamador. A chamada automática em código permanece [nao verificado]. `app/docs/RELATO.md:87`, `app/docs/RELATO.md:91`, `bin/acorda.py:47`, `bin/acorda.py:62`, `bin/disjuntor.py:2772`, anexo §3.
- B3-SOLTA entrou em `ba5074c67` em 02/12, registrada no main às 22:37 e com deploy verde às 23:46. O evento automático exige `LIBERA ... (erro-bobo)` na trilha compartilhada. O anexo dá o último carimbo global, 03/12 15:09:15, e omite a ocorrência específica [nao verificado]. O rearme manual é outro ramo, com evidência documentada às 09:55 do dia 03/12. `app/docs/RELATO.md:444`, `app/docs/RELATO.md:410`, `app/docs/RELATO.md:286`, `bin/disjuntor.py:1412`, `bin/disjuntor.py:1453`, `bin/disjuntor.py:1689`, `.claude/settings.json:68`, `bin/commit_msg.sh:39`, anexo §3.
- CLAUDE-MD-ENXUTO-2 `f10f329c0` em 02/12 21:50. O marco documental `b83e72304` registra o pouso às 21:51. Alterações descritas como redistribuição do texto a skills e selos. Escritor operacional da fatia [nao verificado]. `app/docs/RELATO.md:474`, `app/docs/TICKETS.md:801`, `CLAUDE.md:114`, `bin/tests/test_claude_md_regras_preservadas.sh:26`.
- DASHBOARD-V2-ROTULO-A-MAO `cd4f90648` 03/12 02:33, revertido em `f5381f8e2`. Re-pouso `cf4ddbd76` com deploy verde 02:45. Hora do commit do re-pouso [nao verificado]. A view e o template geram resposta HTTP. Escrita própria em `logs/` e smoke real [nao verificado]. `app/docs/RELATO.md:18193`, `app/docs/RELATO.md:18197`, `app/docs/RELATO.md:18218`, `app/docs/BACKLOG.md:1971`, `app/core/urls.py:17`, `app/core/views.py:253`, `app/core/views.py:275`, `app/templates/core/dashboard_colaborador_v2.html:80`.
- ROTA-PISTA3 `b836e7d63`, aval 28/11 16:25 e mudança registrada 16:29. Hora de git [nao verificado]. Uso operacional documentado em 03/12 14:47. `bin/suite.sh` imprime o recibo no stdout, e `bin/volta_intermediaria.sh` tem redirecionamento para o arquivo do chamador. Primeira e última entradas em arquivo de `logs/` [nao verificado]. As demais fatias PISTA3-NA-ESTEIRA, PISTA3-CHROMIUM-SAI e PISTA3-CACHE-NAO-E-FONTE figuram em cópia, na rodada de pouso ou aguardando pré-requisito. Pouso no main [nao verificado]. `app/docs/PROMPTS.md:3253`, `app/docs/RELATO.md:77`, `app/docs/RELATO.md:16555`, `app/docs/RELATO.md:102`, `app/docs/RELATO.md:11`, `app/docs/RELATO.md:15`, `app/docs/RELATO.md:73`, `bin/suite.sh:471`, `bin/suite.sh:513`, `bin/volta_intermediaria.sh:33`, `bin/volta_intermediaria.sh:48`.
- `clear_auto` rodava conforme o aval de 28/11 21:25, pelo `~/clear_auto.py` e pelo timer do host. O marco do push3 tinha `e619a68f3` publicado às 21:19. Commit do script, `ExecStart` instalado e escritor da trilha do próprio timer [nao verificado]. O RELATO atribui clears ao timer, incluindo 28/11 21:23 e 03/12 04:59. `logs/sessao/ultimo_clear.json` é escrito pelo hook `SessionStart` em `clear` ou `compact`, e o anexo registra 03/12 15:21:22 sem o campo de origem. `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:16788`, `app/docs/RELATO.md:687`, `app/docs/RELATO.md:47`, `.claude/settings.json:44`, `.claude/settings.json:57`, `bin/marco_de_clear.py:32`, `bin/marco_de_clear.py:59`, anexo §§2–3.
- Pousos complementares recuperados da documentação. V6-LISTA-ORFAS `123713978` 26/11 21:45, `app/docs/RELATO.md:15095`. CODEX-CONSTROI-MOTOR `279aac944` 28/11 00:25, `app/docs/BACKLOG.md:2330`. CUSTO F1 v8 `824500282` 28/11 entre 15:26:20 e 15:47, hora de git [nao verificado], `app/docs/RELATO.md:744`, `app/docs/RELATO.md:16533`. CODEX-FAZ-TUDO-WRAPPER fase 1 `c833c0c83` 28/11 23:33, `app/docs/RELATO.md:16849`. Fase 2 `c8fe9d364` 29/11 14:13, `app/docs/KIT-EMERGENCIA.md:32`. N-PELA-MEDIDA `4c9321cdc` 30/11 00:35, com primeira rajada de 4 vagas documentada às 00:40 e trilhas individuais [nao verificado], `app/docs/KIT-EMERGENCIA.md:35`, `app/docs/RELATO.md:17224`, `bin/codex_pergunta.sh:709`.
- A execução de `git --no-optional-locks log --merges --since=2026-11-26 main` retornou ausência de `.git`. O anexo §1 perdeu cabeçalhos de vários blocos, então a completude do censo permanece [nao verificado].

## 03/12 15:28 · sessao e7d30fc7daa3 · - · - · origem=Ronald (tmux)

- **VIGIA-DISCO v3 — COM EFEITO.** `c335fc504`, 26/11 18:55 UTC−3. `hasner-relato.timer` aciona o serviço listado no `anexo2.txt §2`, cujo `ExecStart` chega a `bin/relato.sh:44-46` por `bin/hasner-relato.service:15`. `logs/disco/df.tsv` e `logs/disco/retencao.tsv` tiveram mtime 03/12 15:19. A foto `logs/disco/linha.md` teve mtime 03/12 15:19 e `consumidores.tsv`, 14:26. A primeira entrada pós-pouso e as horas das entradas estão [nao verificado]. `anexo2.txt §1, §3`, `app/docs/RELATO.md:15017`, `bin/disco_estado.py:210-217,244-255,345-352`, `bin/retencao_disco.py:486-491`.
- **CLEAR-NAO-PARA-A-NOITE v4b — COM EFEITO.** `b4798cbf4`, 26/11 18:54 UTC−3. O Stop chama `bin/hook_stop_fila1.py`, que consulta `janela_ausente` e grava `CLEAR-NOITE` em `logs/sessao/orcamento.log`. O RELATO confirma aviso em 28/11 às 16:18 e atuação do hook em 02/12 às 18:05. A trilha geral tem 1.816 linhas e último carimbo de 03/12 às 15:21:57. Primeira e última linha do tipo `CLEAR-NOITE` [nao verificado]. `anexo2.txt §1-3`, `.claude/settings.json:9`, `bin/orcamento_contexto.py:95`, `bin/hook_stop_fila1.py:1131-1133,1370-1405,1804`, `app/docs/RELATO.md:68,687,714,15016`.
- **clear_auto — [nao verificado] na métrica de trilha.** `~/clear_auto.py` é declarado no aval de 28/11 21:25. O último acionamento de `clear-auto.timer → clear-auto.service` foi em 03/12 às 15:22:12. O RELATO registra clears automáticos em 28/11 às 21:23, 30/11 às 14:43, 02/12 às 21:41 e 03/12 às 04:59. `logs/sessao/ultimo_clear.json` tem carimbo de 03/12 às 15:21:22, mas `marco_de_clear.py` atende tanto `compact` quanto `clear`. Faltam `ExecStart`, código do escritor externo, origem do último marco e SHA/hora Git. `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:47,64,604,687,18268`, `anexo2.txt §2-3`, `.claude/settings.json:44,57`, `bin/marco_de_clear.py:44,55-61`.
- **SUITE-ROTEIA-PARA-PISTA — NO AR SEM EFEITO pelo critério de trilha elegível.** `b0cf0c2cd`, 26/11 19:35 UTC−3. `bin/volta_intermediaria.sh:33` chama `bin/suite.sh --volta`. O mecanismo grava Git refs para a suite, envia o pedido e transmite o recibo e o log via stdout. `anexo2.txt §1`, `app/docs/RELATO.md:15027`, `bin/suite.sh:459-471,513-516,521-525`.
- **SUITE-ROTEIA-F2 — NO AR SEM EFEITO se a sessão conta como chamador.** `a6e4ed534`, 26/11 20:59 UTC−3. O comando de sessão `--motivo "pre-opus"` consta na skill e o RELATO documenta uma rodada pós-pouso. A chamada automática específica da inteira com `--dir` ficou [nao verificado]. A rota tem as mesmas saídas de teste da F1. `anexo2.txt §1`, `app/docs/RELATO.md:15058,17811,17840`, `.claude/skills/suite-e-pistas/SKILL.md:12-16`, `bin/suite.sh:459-471,513-525`.
- **ROTA-PISTA3-2811-1625, fatia de host fixo da PISTA3-NA-ESTEIRA — NO AR SEM EFEITO pelo critério de trilha elegível.** `b836e7d63` está associado ao código vivo. Aval de 28/11 às 16:25 e nota de aplicação às 16:29. Hora Git [nao verificado]. Usa os chamadores e saídas da SUITE-ROTEIA. A rota para a inteira de pouso, a escolha de pista por vaga e PISTA3-CHROMIUM-SAI ainda constam em preparação ou verificação. `app/docs/PROMPTS.md:3253,3426`, `app/docs/RELATO.md:77,80,83,145,16555,18324`, `app/docs/BACKLOG.md:2271-2272,2766`, `bin/suite.sh:360,397,401,478,500,519-525`.
- **V6-LISTA-ORFAS — NO AR SEM EFEITO pelo critério de trilha elegível.** `123713978`, 26/11 21:45 pela documentação, hora Git [nao verificado]. A espera de sessão chama `bin/rc_sem_colher.py` via `bin/disjuntor.py:2772-2774`. O juiz lê arquivos e informa à sessão em stdout. `app/docs/BACKLOG.md:2328`, `app/docs/RELATO.md:15061-15065,15095`, `bin/rc_sem_colher.py:442-465`.
- **Cron.** `CRON-15-PRAZO-0412` (`93e305860`, 28/11 00:56 na documentação) alterou a marca de teste em `app/core/tests/marca_cron15.py:27,60`, fora dos instrumentos operacionais pedidos. `CRON-NAO-CABE-SOMBRA-87-MIN` teve lançamento de pouso recusado no registro disponível. `app/docs/RELATO.md:16060-16063,18315`.

## 03/12 15:28 · sessao ea0aec8201f4 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO — causa **c18** | sítio `app/colaboradores/services/calendario.py:188–197` | cura: testar o comportamento do relógio na borda em `app/chamados/tests/test_e3_degrau_dono_e_porta.py:647–663`.

1. **Na base `1702efa66`, o teste passa por leitura.** Ele conta chamadas diretas a `timezone.now()` na AST de `contexto_calendario`. A base tem exatamente uma, no ramo `agora is None`. Quando o teste passa `AGORA`, esse ramo fica sem execução e o prólogo devolve `AGORA.date()`. O hunk `@@ -185,12 +185,16 @@` da c18 extrai a expressão para `_instante_do_calendario`, uma função separada. A contagem dentro de `contexto_calendario` cai de `1` para `0`, o `0 != 1` do anexo, antes de o teste executar o prólogo. `app/colaboradores/services/calendario.py:188–193` (base), `:188–197` (c18) e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:650–663`.

2. **A c18 preserva a regra.** O contrato de *Clock Injection* manda ler o relógio uma vez na borda e repassar o instante. No calendário, `agora` recebido dá `hoje` e segue para a grade. Quando `agora` é `None`, o helper lê o relógio uma vez. O detalhe fixado pelo teste é a posição sintática de `timezone.now()` dentro de `contexto_calendario`. A extração aparece também na adaptação da fixture, que carrega o helper real. `app/docs/PLANO-PADROES.md:98–103`, `app/colaboradores/services/calendario.py:188–197` e `:360` (c18), `app/chamados/tests/test_e3_degrau_dono_e_porta.py:653–655` e `app/chamados/tests/e3_lu3_apoio.py:67–68` (c18).

3. **Cura mínima no teste.** Carregar `_instante_do_calendario` real no mesmo ambiente do prólogo e trocar `len(nows) == 1` por duas verificações: com `agora=AGORA`, `localtime` recebe `AGORA` e `now` tem zero chamadas. Sem `agora`, `now` tem uma chamada e `localtime` recebe o instante devolvido. O teste pode manter a guarda AST contra chamadas diretas a `now` depois da atribuição de `hoje`. Trocar só a contagem para zero deixaria o helper ausente do ambiente de execução. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:653–663` e `app/chamados/tests/e3_lu3_apoio.py:67–68` (c18).

_9966 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
