# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 06:23** · publicado em **01/01/2027 06:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 06:23 · sessao 832cd80e6929 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | proximo: ajustar o juiz e confirmar os tamanhos enviados pelo app | onde: app/api/corpo_recebido.py:66

A queda ocorreu na primeira afirmação do teste de JSON inteiro. O resultado do JSON cortado na versão nova ainda está [nao verificado]. (Anexo x_2; `app/api/tests/test_corpo_chegou_inteiro.py:123`)

### 1. Os quatro chamadores do juiz

| Porta | Formato | Efeito da versão nova |
|---|---|---|
| `api_ausencias` | Multipart com documento. Aceita também JSON e formulário simples. | Multipart preservado. |
| `api_ausencia_documento` | Multipart com documento. | Preservado. |
| `lancar_ausencia` | Multipart do administrador. | Preservado. |
| `submeter_ausencia` | Multipart do PWA. | Preservado. |

Fontes respectivamente:

- `app/api/views.py:1768`, `app/api/views.py:1789`, `app/config/settings/base.py:33`. Formato efetivo do aplicativo nativo [nao verificado].
- `app/api/views.py:3101`, `app/templates/chamados/partials/_card_atendimento.html:72`.
- `app/ponto/views.py:2567`, `app/templates/ponto/lancar_ausencia.html:12`.
- `app/ponto/views.py:2698`, `app/templates/ponto/submeter_ausencia.html:16`.

**Existe possibilidade de regressão:** em `api_ausencias`, um formulário simples cortado ou um JSON cortado que permaneça sintaticamente válido pode passar pelo juiz quando este responder `None`. Ocorrência efetiva [nao verificado]. (`app/api/views.py:1768`, `app/api/corpo_recebido.py:70`)

JSON sintaticamente inválido continua sujeito a `ParseError`. Em `api_ausencias`, a própria porta captura a exceção e devolve 400 `corpo_ilegivel`. (Anexo x_1, `rest_framework_parsers.py:80`; `app/api/views.py:1747`)

### 2. Portas expostas ao limite de 2,5 MB

**Nenhum envio legítimo de foto, documento, assinatura desenhada ou lista acima de 2,5 MB por JSON ou formulário simples ficou demonstrado.** (`app/api/urls.py:59`, `app/api/urls_core.py:7`; tamanhos reais [nao verificado])

Campos que merecem conferência no aplicativo:

| Porta | Campo e tamanho permitido pelo código |
|---|---|
| `/api/ausencias/` | `descricao`, texto sem teto explícito na porta. `app/api/views.py:1788` |
| `/api/ponto/bater/` | `assinatura` criptográfica do APK, RSA ou EC P-256. `app/api/views.py:148`, `app/api/views_core.py:59` |
| `/api/ping-geo/` | `assinatura` do APK. Redução para 64 caracteres ocorre após a leitura do corpo. `app/api/views.py:2301`, `app/api/views_core.py:870` |
| `/api/auth/device-register/` | `public_key` do APK, sem teto explícito na entrada. `app/api/views.py:2725`, `app/api/views_core.py:1030` |
| `/api/chamados/v2/` | `conteudo`, texto livre. `app/api/views.py:988` |
| `/api/chamados/abrir/` | `descricao`, texto livre. `app/api/views.py:2102` |
| `/api/justificativas/` | `descricao`, texto livre. `app/api/views.py:1969` |
| `/api/disputa/responder/` | `resposta`, inclusive texto livre. `app/api/views.py:2622` |
| `/api/ponto/regularizar/` | `motivo_saida` e `motivo_ausencia`, mínimo de dez caracteres. `app/api/views.py:2854`, `app/ponto/services/regularizacao.py:69` |

Tamanho efetivamente enviado e eventuais reduções feitas pelo aplicativo nativo, em todos esses casos, [nao verificado].

**O que o usuário receberia:**

- Ausência: HTTP 413, com instrução para tirar foto com menos qualidade ou escolher arquivo da galeria. `app/api/views.py:1741`
- Demais portas sem tratamento específico: HTTP 400 esperado do Django. O middleware só acrescenta mensagem a respostas JSON. Texto exibido pelo aplicativo [nao verificado]. `app/core/middleware.py:55`

**Envios excluídos do risco novo:**

- Fotos de batida do PWA são arquivos multipart, com JPEG qualidade 0,7. Teto em bytes [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:318`, `app/static/pwa.js:157`
- Documentos de ausência são lidos de `request.FILES`. `app/api/views.py:1789`, `app/api/views.py:3101`
- Ciência de holerite registra a assinatura no servidor. `app/api/views.py:1320`
- Listas de ausências do site chegam a views Django diretas. `app/ponto/views.py:2412`, `app/ponto/views.py:2467`, `app/ponto/views.py:2506`

### 3. Portas Django diretas

Sim. `request.body` e formulários simples já estão sujeitos ao teto, assim como os campos não-arquivo do multipart, incluindo a selfie `foto_b64` do onboarding. (`app/ponto/views.py:2412`, `app/core/views.py:1070`, `app/api/views.py:1720`)

### 4. Outros pontos do x_1

- **Charset:** clientes web encontrados usam formatos comuns. Charset especial usado pelo aplicativo [nao verificado]. `app/static/pwa.js:284`
- **Media type longo:** cabeçalhos web encontrados são curtos. Cabeçalhos reais do aplicativo [nao verificado]. `app/templates/ponto/bater_ponto.html:374`
- **Cookie assinado:** nenhuma chamada direta encontrada na casa. Sessões usam banco. Efeito indireto das bibliotecas [nao verificado]. `app/config/settings/base.py:144`
- **Endereço absoluto:** chamadas encontradas passam endereço explicitamente. O trecho alterado trata endereço omitido. `app/core/views.py:925`, `app/api/views.py:2265`, `app/folha/retidos_pdf.py:99`

### 5. Menor acerto

- **Juiz, cerca de 5 linhas:** preservar a medição atual e, quando faltar `_pos`, comparar o comprimento do `_body` já guardado em memória com `CONTENT_LENGTH`. Preservar as demais condições de `None`. `app/api/corpo_recebido.py:53`
- **Teste, cerca de 15 linhas:** conservar as afirmações estritas de JSON inteiro e cortado, acrescentar formulário simples inteiro e cortado. `app/api/tests/test_corpo_chegou_inteiro.py:118`
- **Configuração:** manter inicialmente os 2.621.440 bytes. Uma elevação atingiria também as portas Django diretas e os campos multipart, exigindo atualização do teste que fixa esse valor. `app/api/tests/test_o19_ausencia_diz_por_que_falhou.py:97`

O acerto do juiz alcança os quatro chamadores. Pode subir **antes da troca**, em princípio valendo nas duas versões. Compatibilidade executada e preservação dos envios reais acima do teto [nao verificado].

Nenhum arquivo foi alterado. Os anexos foram considerados conforme fornecidos no enunciado.

## 01/01 06:22 · sessao a4a5850fc046 · - · - · origem=Ronald (tmux)

- `lancar_ausencia` (admin) e `submeter_ausencia` (colaborador) enviam multipart. `app/ponto/urls.py:58,71`, `app/templates/ponto/lancar_ausencia.html:12`, `app/templates/ponto/submeter_ausencia.html:16,52`.
- `/api/ausencias/` tem contrato multipart com `documento` arquivo. Formato efetivamente usado pelo aplicativo [nao verificado]. `app/docs/HANDOFF.md:86-95`, `app/api/views.py:1722-1725`.
- `/api/ausencias/<id>/documento/` recebe arquivo multipart do site. Em recusa, mostra “Nao consegui enviar. Tente de novo.” `app/templates/chamados/partials/_card_atendimento.html:72`.
- PWA envia `foto` como arquivo multipart em `/api/ponto/bater/`, inclusive na sincronização, uma batida por pedido. JPEG qualidade 0,7, sem teto comprovado em bytes. `app/static/pwa.js:153-173`, `app/templates/ponto/bater_ponto_v2.html:313-320,389-396`.
- Selfie do onboarding envia `foto_b64` como campo multipart, lido diretamente por Django. Já sujeito ao limite. `app/templates/core/onboarding.html:218-246`, `app/core/views.py:1070`.
- Listas de ausências do site são JSON em views Django diretas. `app/templates/ponto/ausencias.html:258-261,303-319`, `app/ponto/views.py:2412,2467,2506`.
- JSON do site enviado ao DRF encontrado para diagnóstico de câmera contém apenas erro, modo e user-agent. `app/templates/ponto/bater_ponto.html:372-376`.
- Código-fonte nativo do aplicativo, compressão e mensagens exibidas pelo aplicativo [nao verificado]. A foto do APK tem POST separado conforme `app/api/views.py:463-465`.

## 01/01 06:22 · sessao 6df3f0670608 · - · - · origem=Ronald (tmux)

`app/api/views.py` não contém porta que receba foto, documento ou lista grande por JSON/formulário simples. As fotos e documentos são lidos de `request.FILES` (449, 849, 1789, 3101). O Android usa multipart para ausência conforme o relato histórico `app/docs/APP-ATESTADO.md:105-119`. Implementação Android atual [nao verificado].

- Assinatura do APK em bater ponto e ping é criptográfica RSA/EC P-256 (148-196, 490-499, 2297-2314). Ping corta apenas a cópia persistida a 64 caracteres. Tamanho enviado [nao verificado].
- Pareamento recebe `public_key`, sem limite explícito de entrada (2713-2726, `app/colaboradores/services/aparelho.py:16-36`). Tamanho real [nao verificado].
- Textos potencialmente grandes do app: conteúdo do chamado (987-994), descrição de chamado (2101-2150), justificativa (1967-1987), resposta livre (2622-2632), motivos de regularização (2827-2855). Tamanhos enviados e mensagem exibida [nao verificado].
- Se ausência chegar via JSON/form acima do teto, retorna 413 `documento_grande` com instrução para enviar foto menor (1741-1746). Nas demais portas, mensagem da recusa [nao verificado]. `api_diag_cam` captura exceção de parse e responde `logged` mesmo assim (2655-2667).
- O middleware que acrescenta texto às recusas só atua sobre respostas JSON (`app/core/middleware.py:47-74`).

## 01/01 06:21 · sessao b6aa768d3d97 · - · - · origem=Ronald (tmux)

- CORE sem porta com corpo JSON/formulário acima de 2,5 MB demonstrado pelo código disponível. (app/api/urls_core.py:7-20)
- Fotos de batida chegam por arquivos multipart, pelo PWA ou em POST separado do APK. (app/api/views_core.py:424-428,442-450,821-825; app/static/pwa.js:157-172)
- Assinatura criptográfica e chave pública chegam como texto. Sem teto de bytes na entrada ou prova de tamanho superior a 2,5 MB [nao verificado]. (app/api/views_core.py:68,97-108,870,1018-1031)
- Regularização recebe motivos em JSON, com mínimo de dez caracteres e tamanho real [nao verificado]. (app/api/views_core.py:1132-1160; app/ponto/services/regularizacao.py:69-75)
- Middleware de erros apenas acrescenta mensagem em respostas JSON. Exibição da recusa no aplicativo nativo [nao verificado]. (app/core/middleware.py:51-72)
- Comunicados tem somente GET no DRF. (app/comunicados/views.py:80-85)

## 01/01 06:21 · sessao bb0a519dc355 · GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO · sonda · origem=Code

RESUMO: achado | proximo: construtor | onde: app/core/atos_de_gestao.py:325

### 1. Censo pela medida

Os números abaixo são 120 dias/30 dias, da sonda fornecida. A distribuição por conta e por valor individual das chaves não foi conferida [nao verificado].

| Modelo/ação | Medida | Escritor, natureza e decisão |
|---|---:|---|
| ChamadoColaborador/estado_chamado | 20630/2422 | Transição de estado. Efeito. app/chamados/models.py:331 |
| CelulaDia/veredito_celula | 18250/2608 | Dois escritores. Lavra é efeito. Resolver o dia, quando declara trabalho, merece frase. app/ponto/portas/celula.py:1945; app/ponto/services/veredito_celula.py:723 |
| EscalaColaborador/regenerar_celulas_vinculo | 9519/4829 | Regeneração decorrente de outros atos. Efeito, exceto Plano de Folgas já listado. app/ponto/portas/celula.py:470; app/core/atos_de_gestao.py:339 |
| PerguntaDisputa/pergunta_encerrada_com_a_disputa | 4128/1087 | Consequência do encerramento ou desligamento. Efeito. app/chamados/models.py:2385; app/colaboradores/services/desligamento.py:265 |
| Batida/materializar_batida | 3426/643 | Materialização da resposta. Efeito. app/chamados/services/materializacao.py:1821 |
| Batida/vincular_pergunta_origem | 3238/643 | Consequência da materialização. Efeito. app/chamados/services/materializacao.py:1817 |
| Pauta/pauta_escrita | 1731/307 | Escrita humana e automática pela mesma porta. A autoria humana não se prova pelas chaves medidas. Manter efeito. app/pautas/views.py:76; app/pautas/services.py:209; app/chamados/services/resposta_tardia.py:63 |
| PerguntaDisputa/pergunta_emitida | 1698/393 | Emissão decorrente do sistema. Efeito. app/chamados/models.py:3718 |
| (vazio)/pos_vinculo | 1367/302 | Reconciliação posterior. Efeito. app/colaboradores/services/pos_vinculo.py:113 |
| ChamadoColaborador/destino_retido_irma_orfa | 1234/257 | Consequência da materialização. Efeito. app/chamados/services/materializacao.py:1505 |
| ChamadoColaborador/fechamento_recusado | 1001/315 | Diagnóstico da guarda. Efeito. app/chamados/models.py:461 |
| PerguntaDisputa/val_perg_nao_gravou | 803/40 | Resultado da tentativa de validação, inclusive recusas. Efeito. app/chamados/services/validacao.py:937 |
| Pauta/pauta_feita_pelo_sistema | 774/223 | Efeito. app/pautas/services.py:316 |
| EscalaColaborador/criar | 678/135 | A mudança humana já consta no Histórico de Vínculo. Efeito. app/colaboradores/services/vinculo.py:397; app/colaboradores/services/vinculo.py:424 |
| EscalaColaborador/editar | 650/146 | Fotografias e ajustes do vínculo. Preservar as exceções existentes. app/colaboradores/services/vinculo.py:419; app/colaboradores/services/vinculo.py:575; app/core/atos_de_gestao.py:337 |
| ChamadoColaborador/nascimento_chamado | 619/166 | Nascimento pelo sistema. Efeito. app/chamados/models.py:1324 |
| ChamadoColaborador/arquivar_chamado | 588/0 | Tela e comandos compartilham a ação. Frase somente para o arquivo humano identificável. app/chamados/views_arquivar.py:43; app/chamados/views_arquivar.py:163; app/chamados/management/commands/arquivar_competencia_encerrada.py:291 |
| ChamadoColaborador/reabertura_recusada | 570/25 | Diagnóstico da recusa. Efeito. app/chamados/models.py:1506 |
| ChamadoColaborador/perguntas_ressuscitadas | 518/12 | Consequência da reabertura. Efeito. app/chamados/models.py:1819 |
| Ausencia/editar | 462/52 | Cancelamento, mudança de estado e período parcial. Frase para reversão da recusa e edição isolada do período. app/ponto/services/ausencia.py:1207; app/ponto/services/ausencia.py:1359 |
| LoteEspelho/cartao_lote_job | 414/114 | Desdobramento do clique já listado. Efeito. app/relatorios/lote_espelho.py:141; app/core/atos_de_gestao.py:391 |
| LoteEspelho/cartao_lote_resultado | 414/114 | Resultado do processamento. Efeito. app/relatorios/lote_espelho.py:257 |
| PerguntaDisputa/val_perg_irmas_travadas | 342/9 | Diagnóstico da validação. Efeito. app/chamados/services/validacao.py:950 |
| PerguntaDisputa/pergunta_encerrada_por_fato | 325/0 | Comando de saneamento. Efeito. app/chamados/management/commands/encerrar_perguntas_com_fato.py:71 |
| PerguntaDisputa/carimbo_desfeito_por_lastro | 298/119 | Decisão decorrente da relavra. Efeito. app/chamados/services/relavra_via.py:261 |
| FechamentoMensal/recalculo_barrado_guarda | 290/97 | Recusa do recálculo. Efeito. app/ponto/services/fechamento.py:1611 |
| PerguntaDisputa/resp_pergunta_gravada | 228/7 | Escrita interna da resposta. Efeito. app/chamados/services/disputa_emissao.py:1770 |
| Colaborador/editar | 211/41 | Desligamento acompanhado do Histórico de Vínculo. Efeito. app/colaboradores/services/desligamento.py:284 |
| DisputaSupervisao/disputa_fechada | 210/42 | Fechamento automático ou manual. Frase somente para `motivo_fechamento=admin_encerra`. app/chamados/models.py:2420 |
| User/toggle_ativo_adm | 203/38 | A família com motivo contém consequências do desligamento e reativação. Preservar o corte existente. app/core/credenciais.py:200; app/colaboradores/services/desligamento.py:354; app/core/atos_de_gestao.py:335 |
| PerguntaDisputa/recusar_pergunta | 159/8 | Segunda linha da mesma recusa. Efeito. app/chamados/services/validacao.py:1104 |
| PerguntaDisputa/validacao_devolvida | 151/18 | Consequência da validação recusada. Efeito. app/chamados/services/validacao.py:335 |
| ChamadoColaborador/retratacao_retida_irma_orfa | 144/0 | Guarda do reconciliador. Efeito. app/chamados/reconciliador.py:493 |
| PerguntaDisputa/validou_lote_tela | 116/3 | Resumo das validações individuais. Efeito. app/chamados/views_cobrar.py:478 |
| Batida/veredito_flip | 88/19 | Ajuste interno do Resolver o dia. Efeito. app/ponto/services/veredito_celula.py:605 |
| ChamadoColaborador/pergunta_reatada | 71/35 | Reapontamento pelo sistema. Efeito. app/chamados/models.py:493 |
| Posto/marcar_feriado_do_posto | 65/0 | A medida contém somente ator sistema. Já existe regra para o ato humano. app/colaboradores/services/feriado_do_posto.py:340; app/core/atos_de_gestao.py:346 |
| PerguntaDisputa/pergunta_reate_na_emissao | 53/53 | Consequência da emissão. Efeito. app/chamados/services/disputa_emissao.py:508 |
| Ausencia/rejeitar | 51/20 | Rejeição dos dias pelo cancelamento de férias. Efeito. app/ponto/services/ausencia.py:1788 |
| EscalaColaborador/marcar_trabalha_em_feriado | 41/0 | Escritor da ação exata não encontrado. [nao verificado] |
| EscalaColaborador/rejulgar_mes_que_saiu_do_defeito | 39/20 | Rejulgamento decorrente do ajuste. Efeito. app/ponto/portas/celula.py:427 |
| PerguntaDisputa/veto_competencia_do_fato | 34/34 | Guarda da materialização. Efeito. app/chamados/services/materializacao.py:933 |
| EscalaColaborador/troca_posto_escala | 34/34 | Consequência da troca de posto. Efeito. app/colaboradores/views.py:442; app/colaboradores/services/vinculo.py:1282 |
| Batida/flip_manual | 33/0 | Escritor da ação exata não encontrado. [nao verificado] |
| ChamadoColaborador/fechamento_por_dedup | 32/11 | Deduplicação. Efeito. app/chamados/models.py:751 |
| CelulaDia/lavra_csf | 31/31 | Lavra da cobrança. Efeito. app/ponto/portas/celula.py:1916 |
| LoteHolerite/lote_holerite_job | 23/0 | Clique de processamento. A prévia tem autoria comprovada. Na publicação, a trilha usa o autor do lote original. app/holerite/views.py:1669; app/holerite/views.py:1714; app/holerite/views.py:1730 |
| Colaborador/folga_contesta_passivo | 20/0 | Escritor não encontrado. [nao verificado] |
| Feriado/criar | 16/9 | Cadastro pela tela. Frase. app/core/views_config.py:90 |
| MetricaSnapshot/porta_export_job | 10/7 | Medição disparada pelo clique de exportação. Frase. app/folha/porta_export.py:1469; app/folha/porta_export.py:1511 |

### 2. Frases propostas

| Grupo | Frase | Origem das palavras e condição |
|---|---|---|
| ponto | Confirmou que Fulano trabalhou no dia DD/MM/AAAA | `veredito=trabalhou`, chaves `acoes` e `erros`; nome e dia da célula pelo `objeto_id`. app/ponto/services/veredito_celula.py:723; app/core/atos_de_gestao.py:458 |
| ponto | Encerrou a disputa de Fulano | `motivo_fechamento=admin_encerra`; nome da disputa. app/chamados/models.py:2423; app/core/atos_de_gestao.py:464 |
| ponto | Arquivou o atendimento de Fulano | Nome do chamado; arquivo individual ou `lote=arquivar_lote`. Excluir lotes de comandos. app/chamados/views_arquivar.py:43; app/chamados/views_arquivar.py:167 |
| ausencia | Desfez a recusa de atestado de Fulano, no dia DD/MM/AAAA | Estado anterior rejeitado e marcador da reversão explícita; tipo geral, nome e período por `_sobre_ausencia`. app/ponto/services/ausencia.py:1587; app/core/atos_de_gestao.py:177 |
| ausencia | Corrigiu o horário da ausência de Fulano, de 08:00 a 10:00 para 09:00 a 11:00 | `hora_ini` e `hora_fim` de antes/depois; nome, tipo geral e período da ausência. Somente edição isolada. app/ponto/services/ausencia.py:1359; app/core/atos_de_gestao.py:459 |
| escala | Cadastrou o feriado Natal, no dia DD/MM/AAAA | `valor_depois.nome` e `data`. app/core/views_config.py:95 |
| ponto | Iniciou a análise de holerites em lote | Ação e marcador da prévia; verbo fixo. app/holerite/views.py:1669 |
| ponto | Solicitou a conferência para exportação da folha | Ação do disparo; verbo fixo, sem reproduzir `cmd` ou `pid`. app/folha/porta_export.py:1511 |

O corte x_2, itens 4 e 5, obriga fonte única, separação pelo conteúdo gravado, português comum, nome e de-para disponíveis, tipo geral e período sem motivo de saúde, e contagem dos efeitos restantes. Aplicação corrente em app/core/atos_de_gestao.py:123,325,430,709.

Perfil e setor têm escritores identificados, mas não aparecem na medida entregue acima do corte. Ficam sem inclusão nesta volta. app/core/credenciais.py:230; app/core/views_usuarios.py:275,389,394,404; frequência [nao verificado].

### 3. F1 — Correção seguida de validação

- A correção grava `PerguntaDisputa`, `perg.pk`, com `request.user`, e logo chama `validar_pergunta` com a mesma pergunta, conta e request. A validação grava `val_perg_disp`. app/chamados/services/acoes_disputa.py:524,533; app/chamados/services/validacao.py:926.
- A medida fornecida contém 200 pares até 10 segundos, cinco acima de 10 segundos, 20 correções sem validação posterior e uma validação de outra conta. Identidade individual do clique [nao verificado].
- **(a) Menor saída.** Na leitura, classificar como efeito a validação cujo antecedente relevante é a correção da mesma pergunta, mesma conta, dentro de `MESMO_CLIQUE` (10 segundos). Preserva a frase da correção. app/core/atos_de_gestao.py:44,357,447.
- (b) `_juntar` opera depois da classificação, por conta, frase, colaborador e tipo. Não dispõe da identidade da pergunta e a última atividade não passa por ele. app/core/atos_de_gestao.py:607,736.
- (c) “Corrigiu e validou” exige provar sucesso das duas etapas. Há correções que persistem mesmo quando a validação recusa. app/chamados/services/acoes_disputa.py:535-544.
- Uma validação posterior ao prazo, de outra conta ou de outra pergunta continua sendo ato. Dentro do prazo, uma validação separada após correção sem validação é indistinguível na trilha existente. Não há identificador persistido da requisição. app/core/models.py:359-371; app/core/observ.py:138.

### 4. Leitores e números

- `_regra` escolhe a primeira condição; `_ler_atos` lê `regra>=0`; `dia_a_dia` conta `regra=-1` como efeito. F1 reduz um ato e acrescenta um efeito por par reconhecido. F2 faz o inverso por linha promovida. app/core/atos_de_gestao.py:447,578,706.
- Gaveta e PDF usam `_dia_de`; Histórico usa `dia_a_dia`, quantidade e instante do último ato. Uma conta antes invisível por ter somente efeitos pode aparecer. app/core/views_painel_campo.py:81,136,197; app/core/atos_de_gestao.py:714.
- A aba Atividades da Central também muda suas frases e contadores. app/core/atos_de_gestao.py:649; app/core/views_contas_setores.py:393.
- `ultima_atividade` pode recuar até a correção em F1 e avançar em F2, dentro do período ligado. app/core/atos_de_gestao.py:734.
- Testes vivos fixam quatro efeitos, a ausência de última atividade e o comportamento da recusa duplicada. Há tabela de frases, mas não encontrei teste que fixe o tamanho de `TRILHA`. app/core/tests/test_painel_campo.py:331,344,835.
- A paridade entre Atividades e Histórico também tem selo próprio. app/core/tests/test_contas_setores_atividades.py:89.

### 5. Custo

- A anotação correlacionada pode usar `Subquery`/`Exists`, dentro do SQL existente. Zero consultas adicionais por linha. `_alvos` conserva uma consulta por modelo. app/core/atos_de_gestao.py:483,549,567.
- A proposta acrescenta nove `When` à `TRILHA` (71 → 80), um para F1 e oito para F2. `VINCULO` permanece com dez. app/core/atos_de_gestao.py:325,430,447.
- Há teto exato de nove consultas para o Histórico parcial e testes de crescimento constante da gaveta, PDF e planilhas. Teto de tempo não encontrado. app/core/tests/test_painel_campo.py:779,803,807.

### 6. Pedido do construtor

CASO-DE-ORIGEM:
Corrigir uma resposta produz uma atividade; validar separadamente depois produz outra. Declarar trabalho no Resolver o dia produz uma frase e deixa a lavra como efeito. app/chamados/services/acoes_disputa.py:524; app/ponto/services/veredito_celula.py:723.

ARQUIVOS:
`app/core/atos_de_gestao.py`, `app/core/tests/test_painel_campo.py`.

decisoes:
F1 pela alternativa (a), condicionada ao corte temporal abaixo. O antecedente relevante deve ser a correção, consumida pela primeira validação subsequente. F2 pelas oito frases propostas, distinguindo período isolado de período lançado junto com aprovação. Preservar precedência de ator sistema. app/core/atos_de_gestao.py:331,447,567.

RED:
Provar par de correção e validação, correção sozinha, validação tardia, outra pergunta e outra conta. Provar cada frase de F2 e os respectivos efeitos automáticos. Conferir atos, efeitos, última atividade, gaveta e PDF. app/core/tests/test_painel_campo.py:331,344,835.

leitores:
`_regra`, `_ler_atos`, `dia_a_dia`, `atividades`, `ultima_atividade`, Histórico, gaveta e PDF. app/core/atos_de_gestao.py:447,578,649,687,734; app/core/views_painel_campo.py:136.

escritores:
Os identificados no censo. A correção será exclusivamente na leitura.

PROIBIDO:
Alterar escritores, trilha, permissões, migrations, ponto/, folha/ ou reabrir F4, F5, F6, F8 e N1.

TETO:
30 linhas de produto e 60 de teste, pela primeira coluna do numstat. Uma volta depois da primeira leitura. [nao verificado]

defeitos para plantar
Suprimir validação tardia ou de outra conta; suprimir duas validações por uma correção; promover lavra automática, fechamento automático, arquivo de comando ou período gravado junto com aprovação; divulgar descrição ou motivo de saúde; acrescentar consulta por linha. app/core/atos_de_gestao.py:123,331,483,578.

PERGUNTAS DE LEI: Aceita usar os 10 segundos de MESMO_CLIQUE também para F1 e para distinguir edição isolada do período, sabendo que a trilha não permite separar com certeza dois cliques independentes dentro desse intervalo?

## 01/01 06:13 · sessao dfdce019bae5 · ENTRADA-LOTE10-0101 · leitura · origem=Code

RESUMO: achado | proximo: GESTAO-DE-CAMPO-ATOS, RED dos itens F1 e F2 | onde: app/core/atos_de_gestao.py:357

**ENTRADA-DE-OBRA — 01/01/2027.** Hash da cópia [nao verificado], pois não contém metadados Git. Aplicadas as perguntas de CLAUDE.md:255-279 e as reservas de `!` de CLAUDE.md:196-199. [nao verificado]

**Calendário e arquivo**

- E4CAL: continua emitindo ERROR. Calendário lê a previsão, que deriva o tipo e incrementa contador e log, sem escrita no banco nesse trecho. Já existe aviso e contador. Em 17/11, 729 ERROR, 125 perguntas, zero respostas 500. Em 17/12, 761 diagnósticos, zero exceção na leitura da ata. Mesma classe já fechada na triagem. Teto zero. app/colaboradores/services/calendario.py:165; app/core/observ.py:73; app/docs/BACKLOG.md:1157,3435.
- Prévia do arquivo mensal: peça guardada em 30/12. A cópia atual só oferece busca de arquivados individuais. [nao medido], sonda mínima confronta texto e universo da prévia quando retomada. app/chamados/views_arquivar.py:174-209; app/docs/CORTES.md:4305.
- Devolver um: porta individual existente, mas o calendário cala o dia trancado inteiro. Foram 35 resgates em 30/12 às 11:02, número de pessoas [nao medido]. Teto autorizado 25 de produto e 20 de teste, voltas [nao verificado]. app/chamados/views_arquivar.py:60-109; app/chamados/services/tarefa_do_dia.py:241; app/docs/BACKLOG.md:3034.
- As duas peças esperam `ARQUIVO-DEVOLVER-UM-3012-1242` e `QUATRO-RESPOSTAS-3012-1720`. Registro sem prazo, libera depois da retomada e pouso do arquivo mensal. Cruzamento exato com guardadas [nao verificado]. **Autoriza retomar o arquivo mensal guardado para liberar esses dois saldos?** app/docs/CORTES.md:4122,4305; L-050 e L-052, app/docs/LEIS.md:93-95.

**GPS — cinco saldos após o c61**

Obra-mãe liberada em 30/12 às 21:58. Clique posterior nas duas cascas [nao verificado]. Última volta da mãe esgotada, teto novo zero para as saídas abaixo. app/docs/BACKLOG.md:3028; app/docs/CORTES.md:4306,4417.
1. Frase de motivo aparece para a gestão. O conteúdo digitado segue ao colaborador. Envio literal automático [nao verificado]. [nao medido], conferir conteúdo do aviso e da mensagem nas duas cascas. app/chamados/services/resolver_caso.py:459; app/chamados/services/fio.py:1288-1308.
2. Mapa recriado a cada escolha. [nao medido], contar recriações e latência. Cruza a gaveta guardada em `app/static/js/geo-colab-map.js:124`. app/docs/CORTES.md:4851,5066.
3. Três filtros repetidos. [nao medido], comparar conjuntos devolvidos. Divergência efetiva [nao verificado]. app/chamados/services/acoes_chamado.py:322,346; app/chamados/services/resolver_caso.py:436.
4. Comparação por nome do posto. [nao medido], procurar homônimos com endereço ou coordenadas diferentes. app/templates/chamados/partials/_resolver_pessoa.html:78; app/ponto/services/geofence.py:385-401.
5. Resolver guarda batida de pé, fio legado aceita sem essa guarda. Três chamados sem batida registrados em 30/12, aceites efetivos [nao medido]. Sonda dos aceites sem batida vigente no instante do ato. Cabe lista ao DP. app/chamados/services/fio.py:964,1031; app/docs/CORTES.md:4306.

**Gestão de campo — lista de atos**

Mãe fechada em 25/12 às 03:38. Saldo permanece aberto. Lei exige catálogo único de atos e distinção entre clique humano e efeito do sistema. app/docs/BACKLOG.md:3066,3070; app/docs/CORTES.md:1942-1943.
- F1. Correção chama validação e ambas ganham frase. 226 ocorrências em 120 dias, medida de 24/12. Sonda por pergunta, autor e identidade do ato. app/chamados/services/acoes_disputa.py:524-533; app/core/atos_de_gestao.py:357-362.
- F2. Veredito, encerramento, arquivo e perfil caem na classificação residual. Setor já tem regra. Cerca de 80 atos de «trabalhou» em 120 dias, em 24/12. Demais [nao medido], sonda por ação e autor humano. app/ponto/services/veredito_celula.py:723; app/core/atos_de_gestao.py:422,447-450.
- F4. Rótulo vem do cadastro. [nao medido], conferir rótulos efetivamente apresentados. app/core/atos_de_gestao.py:128-137.
- F5. Quinze frases antigas em 24/12. Nome depende do agendamento sobrevivente. Sonda dos objetos ausentes, sem presumir nomes. app/core/atos_de_gestao.py:460-461,483-501.
- F6. Histórico filtra papel atual ou ligação registrada. [nao medido], contar contas com ato histórico excluídas desse filtro. app/core/atos_de_gestao.py:679-684.
- F8. Histórico usa primeiro instante agrupado, última atividade usa máximo bruto. [nao medido], procurar atos atravessando minuto. app/core/atos_de_gestao.py:607-622,734-744.
- N1. Uma linha em 120 dias, em 24/12. Comando agora grava antes/depois. Falha atual da trilha [nao verificado]. app/ponto/management/commands/curar_ausencia_sem_fim.py:50-66.
- F1 e F2 cabem numa obra de uma volta, restrita ao catálogo de leitura. Cruzamento com as seis guardadas [nao verificado]. N1, se reaberto, cruza `app/ponto/services/ausencia.py:2033`. app/docs/CORTES.md:1948.

**Ciclo C–Cel**

Ainda há leitura sem trava das células na regeneração, embora dias com cobrança já tenham trava do colaborador. A obra ORDEM-CADASTRO-CELULA encerrou suas fatias 1 e 2 com zero de 17 travamentos, em 23/12. Este caso específico [nao medido]. Sonda mínima com duas transações concorrentes, conferindo DNA e origem final. Cruza `app/ponto/services/cartorio.py` e `app/ponto/services/cadastro_futuro.py`. Teto zero. CONGELA-O-20 mantém POS-20 até o estrutural terminar, salvo defeito provado em produção ou quebra de contrato/fio morto medida. Alterar dado de escala exige `!`. app/ponto/portas/celula.py:295-304,367,787; app/docs/BACKLOG.md:2241,2884; app/docs/CORTES.md:874.

**PWA — quinze saldos**

Mãe pousada no c58, em 30/12 às 17:03. Os quinze estão registrados sem construir e sem prazo. ESMERIL-NA-RUA-2912-0745 exige medida, contrato e palavra do Ronald. Teto novo [nao verificado]. Cruzamento de arquivos com guardadas [nao verificado]. **Autoriza reabrir o saldo com contrato medido, começando pela triagem sem câmera?** app/docs/BACKLOG.md:2836-2837; app/docs/CORTES.md:3793.
Medida individual de todos os quinze [nao medido]. As sondas mínimas propostas seguem abaixo. L-030, L-071 e L-072, app/docs/LEIS.md:78,100-101.
- 1: deduplicação por tipo e janela de cinco minutos. Sonda dois toques legítimos. app/api/views_core.py:533-549.
- 2 e 13: hora fora da janela vira chegada. Sondas de repetição após 48h e relógio adiantado. app/api/hora_do_aparelho.py:141-153.
- 3: atualização existe. Sonda abas com versões diferentes. app/static/pwa.js:11-44.
- 4: fila sem identidade e sessão atual determina colaborador. Sonda duas contas. app/static/pwa.js:107-169; app/api/views_core.py:392-395.
- 5 e 15: recusas preservadas com aviso para procurar DP. Sondas por motivo de cadastro e retorno de férias. app/static/pwa.js:178-184,220-235. Férias aguardam jurídico, app/docs/CORTES.md:4961.
- 6: câmera indisponível esconde confirmação. Sonda sem rede e câmera negada. app/templates/ponto/triagem/apto.html:242-257.
- 7: teste insuficiente da segunda casca. Sonda foto persistida nas duas. app/ponto/tests/test_fila_offline_recusa.py:113-120.
- 8 e 9: reenvio por gatilho, aviso local. Sondas de rede estável após falha e retirada em outra aba. app/static/pwa.js:184-238,356-364.
- 10: detalhe sem garantia de cache. Sonda abertura offline. app/static/sw.js:45-75.
- 11: HTTP 500 no v2 mostra erro sem enfileirar. Sonda resposta 500. app/templates/ponto/bater_ponto_v2.html:393-404.
- 12: recarga independe do envio. Sonda recarga durante POST. app/templates/ponto/bater_ponto_v2.html:369-375; app/static/pwa.js:40-44.
- 14: aviso usa hora corrigida, envio usa crua. Sonda com diferença conhecida. app/static/pwa.js:109-116,163,216-221.

**Fecho**

| BACKLOG (app/docs/BACKLOG.md) | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1029 E4CAL | Único | FECHAR | Diagnóstico já contado, sem falha de leitura medida | app/docs/BACKLOG.md:3435 |
| 3047 ARQUIVO | Prévia | ESPERA PALAVRA | Peça mensal guardada | app/docs/CORTES.md:4305 |
| 3034 ARQUIVO | Devolver | ESPERA PALAVRA | Depende do pouso mensal | app/docs/CORTES.md:4122 |
| 3028 GPS | 1 | FECHAR | Envio literal não comprovado | app/chamados/services/fio.py:1308 |
| 3028 GPS | 2 | FECHAR | Dano não medido, cruza gaveta guardada | app/docs/CORTES.md:5066 |
| 3028 GPS | 3 | FECHAR | Duplicação sem divergência demonstrada | app/chamados/services/acoes_chamado.py:322 |
| 3028 GPS | 4 | FECHAR | Caso homônimo não medido | app/templates/chamados/partials/_resolver_pessoa.html:78 |
| 3028 GPS | 5 | LISTA AO DP | Três chamados sem batida | app/docs/CORTES.md:4306 |
| 3070 ATOS | F1 | OBRA | Duplicação medida na lista | app/core/atos_de_gestao.py:357 |
| 3070 ATOS | F2 | OBRA | Cliques humanos classificados incorretamente | app/core/atos_de_gestao.py:447 |
| 3070 ATOS | F4 | FECHAR | Rótulo de cadastro corrigível na fonte | app/core/atos_de_gestao.py:128 |
| 3070 ATOS | F5 | FECHAR | Nome histórico sem fonte demonstrada | app/core/atos_de_gestao.py:483 |
| 3070 ATOS | F6 | FECHAR | Ocorrência não medida | app/core/atos_de_gestao.py:679 |
| 3070 ATOS | F8 | FECHAR | Dano da diferença não medido | app/core/atos_de_gestao.py:607 |
| 3070 ATOS | N1 | JA FAZ | Comando registra antes e depois | app/ponto/management/commands/curar_ausencia_sem_fim.py:60 |
| 2884 CICLO | Único | FECHAR | Mantém POS-20, sem ocorrência comprovada | app/docs/CORTES.md:874 |
| 2837 PWA | 1 | ESPERA PALAVRA | Deduplicação | app/api/views_core.py:533 |
| 2837 PWA | 2 | ESPERA PALAVRA | Repetição tardia | app/api/hora_do_aparelho.py:141 |
| 2837 PWA | 3 | ESPERA PALAVRA | Programa antigo | app/static/pwa.js:40 |
| 2837 PWA | 4 | ESPERA PALAVRA | Identidade guardada | app/docs/BACKLOG.md:2836 |
| 2837 PWA | 5 | ESPERA PALAVRA | Recusa já tem aviso | app/static/pwa.js:220 |
| 2837 PWA | 6 | ESPERA PALAVRA | Prioridade, câmera bloqueia batida | app/templates/ponto/triagem/apto.html:254 |
| 2837 PWA | 7 | ESPERA PALAVRA | Prova incompleta | app/ponto/tests/test_fila_offline_recusa.py:113 |
| 2837 PWA | 8 | ESPERA PALAVRA | Reenvio depende de gatilho | app/static/pwa.js:356 |
| 2837 PWA | 9 | ESPERA PALAVRA | Aviso entre abas | app/static/pwa.js:234 |
| 2837 PWA | 10 | ESPERA PALAVRA | Detalhe offline | app/static/sw.js:45 |
| 2837 PWA | 11 | ESPERA PALAVRA | Erro HTTP perde fila | app/templates/ponto/bater_ponto_v2.html:393 |
| 2837 PWA | 12 | ESPERA PALAVRA | Recarga durante envio | app/templates/ponto/bater_ponto_v2.html:369 |
| 2837 PWA | 13 | ESPERA PALAVRA | Hora futura vira chegada | app/api/hora_do_aparelho.py:141 |
| 2837 PWA | 14 | ESPERA PALAVRA | Hora exibida diverge da enviada | app/static/pwa.js:216 |
| 2837 PWA | 15 | ESPERA PALAVRA | DP e consulta jurídica | app/docs/CORTES.md:4961 |

**Pedido do construtor — GESTAO-DE-CAMPO-ATOS**

**CASO-DE-ORIGEM** — Um clique de correção aparece como dois atos. Um clique «trabalhou» aparece como efeito do sistema. app/docs/BACKLOG.md:3070.
**ARQUIVOS** — `app/core/atos_de_gestao.py` e `app/core/tests/test_painel_campo.py:127`.
**decisoes** — Classificar atos humanos pela trilha existente. Agrupar F1 somente com vínculo inequívoco entre correção e validação. Se esse vínculo faltar, entregar F2 e devolver F1 à fila. app/core/models.py:349-370.
**RED (o teste e por que cai hoje)** — Correção seguida da própria validação mostra um ato; validação independente continua visível. «Trabalhou», encerramento, arquivo e perfil humanos ganham frase própria; efeitos reais continuam contados. Hoje as regras incluem ambas as frases de F1 e omitem os demais atos. app/core/atos_de_gestao.py:357-362,447.
**leitores** — Histórico, gaveta, PDF e última atividade. app/core/views_painel_campo.py:81,174,182,197.
**escritores** — Reutilizar trilha existente, sem escrita adicional. app/core/observ.py:94.
**perguntas de lei (número)** — L-002, L-003, L-007. Catálogo único, medição na fonte e preservação da trilha. app/docs/LEIS.md:60-65.
**PROIBIDO** — Fundir por proximidade de segundos apenas, alterar auditoria histórica, permissões, motor, escala, vínculo, competência exportada, migrations ou contratos dos juízes. CLAUDE.md:196-199; app/docs/CORTES.md:1948.
**TETO** — Uma volta proposta, F1 e F2 somente. Conferir na abertura os arquivos das guardadas. Se houver colisão, aplicar CLAUDE.md:270-277.

## 01/01 06:12 · sessao 6195f3350bc5 · ENTRADA-LOTE9-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:883

A cópia não contém `x_1_linhas.md`. Usei o anexo fornecido. O hash não pôde ser confirmado pela ausência dos metadados Git. [nao verificado]

## 1. TIPOESCALA-ATO-POR-GET

- **(0)** Vivo no código. A linha continua aberta, condicionada à medida. `app/docs/BACKLOG.md:883`
- **(1)** Faz errado. As duas portas gravam sem exigir POST. A exclusão protege escalas com vínculos, histórico e filhas. `app/escala/views.py:165-179,567-594`
- **(2)** [nao medido]. Sonda mínima: contar cópias e exclusões sem abertura anterior da tela, cruzando trilha e registros HTTP desde 27/12. Disponibilidade desses registros [nao verificado].
- **(3)** Fechar a entrada independente até haver caso concreto. A própria linha indica a ESCOPO-POR-BASE como dona da eventual cura. `app/docs/BACKLOG.md:883`
- **(4)** PILULA-UMA-MEDIDA alcança a tela Tipos de escala. Arquivo comum com a cópia guardada [nao verificado]. `app/docs/CORTES.md:4389`
- **(5)** Teto proposto de uma volta se reaberta, somente nas portas e formulários. Alteração de dados de escala exige !. `app/docs/LEIS.md:67`
- **(6)** O corte CONTAS-E-SETORES-2712-1925 preservou este saldo. A condição de abertura continua sendo a medida. `app/docs/CORTES.md:3017`

## 2. FOLHA-EMPRESA-ESCONDIDA

- **(0)** Vivo e duplicado no item 2 da FOLHA-GESTAO-SALDO. A etapa 2 encerrou em 27/12. `app/docs/BACKLOG.md:3102-3104`
- **(1)** Faz errado. O seletor usa `empresas_visiveis`, mas a preferência e a escolha da empresa aceitam outra empresa existente. O Fechamento também recebe o identificador sem esse filtro. `app/folha/views_retrato.py:155-174; app/colaboradores/queries.py:78-86; app/ponto/views.py:1128-1141`
- **(2)** [nao medido]. Sonda mínima: contar preferências e acessos referentes a empresas excluídas do seletor, com pessoas e competências atingidas.
- **(3)** Fechar a entrada independente. O saldo existente exige caso concreto para abrir. `app/docs/BACKLOG.md:3103`
- **(4)** Há dependência do juiz em `app/ponto/services/fechamento.py:511`, pelo Fechamento. Cruzamento com o diff guardado do motor novo [nao verificado].
- **(5)** Uma volta proposta para eventual validação da seleção. Mão única pela área Folha. `CLAUDE.md:163-165`
- **(6)** O prazo de espera pela etapa 2 já terminou. Continua valendo a condição de caso concreto. `app/docs/BACKLOG.md:3102-3104`

## 3. CALENDARIO-NOME-REVELA

- **(0)** Absorvido pela proteção da fatia 1 da ESCOPO-POR-BASE. `app/docs/CORTES.md:2973`
- **(1)** Já faz certo para o supervisor de posto. `tem_acao` retira `editar_escalas` desse perfil. O cadastro curto exige esse direito antes de consultar nomes. `app/colaboradores/mixins.py:197-199,348-386; app/escala/views_wizard.py:168-181`
- **(2)** Zero supervisores com a permissão, em 27/12, conforme anexo. `app/docs/BACKLOG.md:884`
- **(3)** JA FAZ. Existe validação de nome único na própria porta de cadastro. `app/escala/folgas.py:813-819,926-943`
- **(4)** Arquivo comum com obra guardada [nao verificado].
- **(5)** Zero voltas. Mudar a unicidade do cadastro exigiria outro desenho e migration. `app/escala/models.py:1834`
- **(6)** O corte ESCOPO-SO-VE-2712-1740 determina expressamente a recusa de toda edição desse supervisor. `app/docs/CORTES.md:2973`

## 4. ESCOPO-POR-BASE-ISOLAMENTO-REGISTROS-LEGADOS

- **(0)** Saldo registrado da fatia 3 dos arquivos. `app/docs/RELATO.md:29998-30000`
- **(1)** A cópia examinada ainda apresenta a porta anterior, que autoriza a equipe por `is_staff`. O tratamento dos registros legados descrito no anexo pertence à fatia ainda aguardando a virada. `app/core/media_protegida.py:15-44; app/docs/CORTES.md:3793,3979`
- **(2)** Em 29/12, um cliente, 422 caminhos antigos e zero caminhos citados por dois clientes. `app/docs/BACKLOG.md:3143`
- **(3)** Fechar a entrada independente. Rever na entrada do segundo cliente, conforme o registro original. `app/docs/BACKLOG.md:3143`
- **(4)** Arquivo comum com a ESCOPO-POR-BASE: `app/core/media_protegida.py:8`. Cruzamento com as seis obras guardadas solicitadas [nao verificado].
- **(5)** Zero voltas agora. O teto da obra dona é de três fatias e três voltas. `app/docs/CORTES.md:3793`
- **(6)** ESMERIL-NA-RUA-2912-0745 condiciona o pouso dos arquivos à virada das contas, autorizada pelo Ronald. O saldo específico espera o segundo cliente. `app/docs/CORTES.md:3793; app/docs/BACKLOG.md:3143`

## 5. PUSH-DP-E-SUPERVISAO-SEM-DESTINO [nao verificado]

- **(0)** Vivo e expressamente registrado sem construir. `app/docs/BACKLOG.md:3141`
- **(1)** Faz errado. Os dois leitores de destinatários chamam `_enviar_push_usuario`, que retorna cedo quando falta ficha de colaborador. `app/chamados/push_utils.py:20-26,64-111`
- **(2)** Em 29/12, 21 contas da Supervisão e 17 do DP sem ficha. Quantidade de avisos perdidos [nao medido]. `app/docs/CORTES.md:3866`
- **(3)** Uniformes já possui aviso visual pela pílula do painel. Alcance equivalente para os demais avisos [nao verificado]. `app/colaboradores/services/uniformes.py:257-263`
- **(4)** Cruzamento possível com o motor novo se a cura alterar `app/ponto/models.py:547` ou serviços de envio. Arquivo efetivamente comum ao diff guardado [nao verificado].
- **(5)** Zero voltas agora. Uma entrega própria para contas de gestão pode exigir migration, sujeita a !. `app/ponto/models.py:547-556`
- **(6)** UNIFORMES-PARTE-1-2912-2000 manda somente registrar. A emenda posterior libera push ao colaborador na fatia 2, exclusivamente. **ESPERA PALAVRA.** `app/docs/CORTES.md:3868,3873,4371`

**Ronald, autoriza abrir a cura do push para as contas de gestão?** `app/docs/CORTES.md:3868`

## 6. RESPOSTA-0700-TOQUE-NA-HORA

- **(0)** Registrada para a próxima versão do aplicativo. `app/docs/BACKLOG.md:3046`
- **(1)** O site exige interação com o relógio. A API atual recebe a resposta e encaminha ao escritor existente sem essa exigência. `app/chamados/views.py:1475-1492; app/api/views.py:2584-2633`
- **(2)** Em 30/12, desde 01/09, 85 respostas recusadas de 34 pessoas, 29 respostas com sinal de aplicativo. Minutos por competência [nao medido]. `app/docs/BACKLOG.md:3046`
- **(3)** A validação na origem cabe na próxima versão do aplicativo, conforme a decisão já tomada. `app/docs/CORTES.md:4177`
- **(4)** Arquivo comum com obra guardada [nao verificado]. A porta atual usa o escritor de respostas existente. `app/api/views.py:2624-2626`
- **(5)** Uma volta proposta na próxima versão. Código do aplicativo e necessidade de alteração da API [nao verificado].
- **(6)** QUADRO-DAS-TELAS-3012-1506 libera o toque obrigatório na próxima versão, preservando a aceitação das respostas da versão atual. `app/docs/CORTES.md:4177`

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| TIPOESCALA-ATO-POR-GET | 1 | FECHAR | Falta medida de gravação indevida | BACKLOG.md:883 |
| FOLHA-EMPRESA-ESCONDIDA | 1 | FECHAR | Saldo duplicado, sem caso concreto | BACKLOG.md:3103 |
| CALENDARIO-NOME-REVELA | 1 | JA FAZ | Supervisor recortado tem edição recusada | mixins.py:360-361 |
| ESCOPO-POR-BASE-ISOLAMENTO-REGISTROS-LEGADOS | 1 | FECHAR | Rever quando entrar segundo cliente | BACKLOG.md:3143 |
| PUSH-DP-E-SUPERVISAO-SEM-DESTINO | 1 | ESPERA PALAVRA | Corte determina somente registro | CORTES.md:3868 | [nao verificado]
| RESPOSTA-0700-TOQUE-NA-HORA | 1 | FATIA DE PRÓXIMA VERSÃO DO APP | Versão futura já determinada pelo Ronald | CORTES.md:4177 |

**Nenhuma obra independente abre nesta entrada.** `CLAUDE.md:255-283`

## 01/01 06:09 · sessao e1197cb62f7a · - · - · origem=Ronald (tmux)

GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO segue aberto. A obra-mãe pousou em 25/12 e o saldo ficou fora das fatias posteriores. BACKLOG.md:3066,3070; CORTES.md:2095,2169. [nao verificado]

| Item | Saída | Evidência |
|---|---|---|
| F1 | FATIA DE GESTAO-DE-CAMPO | 226 ocorrências em 120 dias, 24/12. Correção seguida de validação gera dois registros classificados como atos. `chamados/services/acoes_disputa.py:524,533`; `core/atos_de_gestao.py:357–362`. |
| F2 | FATIA DE GESTAO-DE-CAMPO | Cerca de 80 atos de “trabalhou”, 24/12. Classificação omite veredito, encerramento, arquivo e perfil; setor já contemplado. `ponto/services/veredito_celula.py:723`; `chamados/views_disputa_admin.py:80`; `chamados/views_arquivar.py:43`; `core/credenciais.py:230`; `core/atos_de_gestao.py:416,447`. |
| F4 | FECHAR | [nao medido]. Rótulo vem do cadastro. `core/atos_de_gestao.py:128–137`; `ponto/catalogo/ausencias.py:249–251`. |
| F5 | FECHAR | 15 frases antigas, 24/12. Nome depende do objeto sobrevivente. Ausência de fonte não permite preencher nome. `core/atos_de_gestao.py:64–65,460–461,483–501`. |
| F6 | FECHAR | [nao medido]. Consulta usa papel atual ou ligação registrada. `core/atos_de_gestao.py:679–684`; `api/login_helpers.py:95–104`. |
| F8 | FECHAR | [nao medido]. Histórico usa primeiro instante do clique agrupado, última atividade usa máximo bruto. `core/atos_de_gestao.py:607–622,734–744`. |
| N1 | JA FAZ | Uma linha em 120 dias, 24/12. Comando agora grava evento com antes/depois. Falha residual da trilha [nao verificado]. `ponto/management/commands/curar_ausencia_sem_fim.py:50–66`; `core/observ.py:94–99,152`. |

F1 e F2 juntos numa eventual fatia da lista de atos, uma volta proposta, somente leitura de trilhas. CORTES.md:1942–1943 exige catálogo único. CORTES.md:4876 mantém atos sem frase contabilizados na Central. A dispensa original expirou em 26/12 às 18:58, conforme CORTES.md:1946. Cruzamento com obra guardada [nao verificado] se restrito a `core/atos_de_gestao.py` e `core/tests/test_painel_campo.py`. N1, se exigir atomicidade adicional, toca `ponto/services/ausencia.py:2033–2048`.

## 01/01 06:09 · sessao 6b6738a87885 · - · - · origem=Ronald (tmux)

SALDOS-C61-GAVETA-DO-GPS continua aberto após a leitura de 30/12, condicionado ao clique de Ronald ([BACKLOG.md:3028](/home/ronald/codex_ws/acee89c9431ea36106a5c653d0baec93a482f725/app/docs/BACKLOG.md:3028)). O resultado do clique é [nao verificado].

| Item | Saída | Evidência e medida |
|---|---|---|
| 1. Frase | FECHAR | Aviso da gestão em `resolver_caso.py:459`, `_resolver_pessoa.html:135`. O texto digitado pelo gestor chega ao celular por `fio.py:1288-1308`. Envio literal automático [nao verificado]. |
| 2. Mapa | FECHAR | Recriação confirmada em `geo-colab-map.js:124`; [nao medido], contar renderizações e latência por seleção. Cruza a gaveta guardada (`CORTES.md:4851,5066`). |
| 3. Filtro triplicado | FECHAR | `acoes_chamado.py:322-326,346-349`, `resolver_caso.py:435-438`. [nao medido], comparar conjuntos retornados. |
| 4. Postos homônimos | FECHAR | `_resolver_pessoa.html:78` compara nomes; [nao medido], confrontar endereço e coordenadas do contexto histórico com o cadastro atual (`geofence.py:385-401`). |
| 5. Aceite sem batida | LISTA AO DP | `fio.py:1031-1041` guarda somente a Resolver, `acoes_chamado.py:241-303` não guarda. Três chamados sem batida registrados em 30/12 (`CORTES.md:4306`); aceitações efetivas [nao medido]. |

O corte `GAVETA-GPS-SOBE-3012-2158` exige clique posterior nas duas cascas, sem prazo determinado (`CORTES.md:4417`). A última volta da obra-mãe foi autorizada em `CORTES.md:4306`. Novo teto [nao verificado]. Qualquer nova cura espera o clique, com a pergunta **Você conferiu a gaveta nas duas cascas e libera a cura dos saldos comprovados?**

## 01/01 06:09 · sessao 5789305f2aa8 · - · - · origem=Ronald (tmux)

PWA-FILA-OFFLINE-400-SALDO: os 15 itens estão registrados sem construção em 30/12. A obra-mãe pousou às 17:03, c58, somente com as curas autorizadas. BACKLOG:2836-2837. [nao verificado]

Corte ESMERIL-NA-RUA-2912-0745, CORTES:3793, itens 5–6: medir, escrever contrato e voltar ao Ronald. O aval BATIDA-SEM-REDE-A-3012-0822 autorizou exclusivamente preservar recusas, teto 74/120, uma volta, já pousada. PROMPTS:4668. A identidade ficou guardada, 54/100, sem autorização. BACKLOG:2836.

Todos os itens têm saída **ESPERA PALAVRA**. A pergunta é “Autoriza construir o saldo medido, começando pela triagem sem câmera?”

| Item | Situação atual e sonda mínima |
|---|---|
| 1 | Dedup de mesmo tipo em ±5 minutos; fila apaga `ja_registrada`. API/views_core.py:533-549; static/pwa.js:176-177. Sonda: dois toques genuínos próximos. |
| 2 | Acima de 48h grava chegada; replay pode escapar ao dedup. api/hora_do_aparelho.py:141-153. Sonda: repetição após 48h. |
| 3 | Atualização de SW existe, mas programa antigo em execução [nao verificado]. static/pwa.js:11-26; static/sw.js:9-24. Sonda: abas de duas versões. |
| 4 | Fila sem identidade; API recebe colaborador da sessão atual. static/pwa.js:107-118,146-169; api/views_core.py:392-395. Sonda: duas contas no aparelho. |
| 5 | Recusas por cadastro preservadas com aviso ao DP. static/pwa.js:178-184,220-235; api/views_core.py:403-416. Sonda: contagem pelos códigos reais. |
| 6 | Triagem oculta confirmação quando câmera falha. templates/ponto/triagem/apto.html:242-257; LEIS:78. Sonda: offline com câmera negada. |
| 7 | Teste renderiza base.html e apenas procura marcador de base_app. ponto/tests/test_fila_offline_recusa.py:113-120; LEIS:100. Sonda: provar foto nas duas cascas. |
| 8 | Reenvio depende de gatilhos. static/pwa.js:16,184-189,356-364. Sonda: erro temporário com rede estável. |
| 9 | Aviso atualiza localmente, sem propagação entre abas demonstrada. static/pwa.js:191-238,356-364. Sonda: retirar em A e observar B. |
| 10 | Link ao detalhe existe, navegação não garante cache. static/pwa.js:210; static/sw.js:45-51,63-75. Sonda: detalhe offline sem cache. |
| 11 | V2 mostra erro HTTP sem enfileirar; legado guarda. templates/ponto/bater_ponto_v2.html:393-404; bater_ponto.html:533-543. Sonda: HTTP 500. |
| 12 | Recarga por visibilidade e SW independe do envio. templates/ponto/bater_ponto_v2.html:369-375; static/pwa.js:40-44. Sonda: recarga entre POST e resposta. |
| 13 | Hora futura grava chegada. api/hora_do_aparelho.py:141-153. Sonda: relógio adiantado. |
| 14 | Aviso mostra hora corrigida, envio usa crua. static/pwa.js:109-116,163,216-221. Sonda: gap conhecido. |
| 15 | Recusa férias permanece local; DP confere. static/pwa.js:154,178-184,220-235; LEIS:78; CORTES:4961 aguarda jurídico. Sonda: férias encerradas. |

Medidas individuais [nao medido]. CORTES:2065 registra 57 usuários PWA em 30 dias, em 25/12, apenas universo de exposição. BACKLOG:2741 registra caso de campo em 10/11, cura da câmera revertida em 12/11 pelo iPhone.

Os caminhos localizados em PWA, SW e templates de ponto não demonstram arquivo comum com as seis guardadas. Se o futuro contrato mudar escritores ou juízes da batida, exige censo adicional. Teto novo [nao verificado]. O teto original de três voltas foi esgotado, com encerramento da fila nova, RELATO:30594. Motor, gravado exportado, escala/vínculo e migration devem ficar fora do pedido. CLAUDE.md:192-199.

## 01/01 06:07 · sessao fc4c384c0a4e · ENTRADA-LOTE9-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: [nao verificado]

A conferência do código deste commit, do BACKLOG e dos cortes permanece pendente. [nao verificado] [nao verificado]

| Linha do BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| TIPOESCALA-ATO-POR-GET | Cópia e exclusão | [nao verificado] | Falta conferir pouso e medir ocorrências. | app/escala/views.py:469-493 [nao verificado] |
| FOLHA-EMPRESA-ESCONDIDA | Empresa inativa | [nao verificado] | Falta conferir validação e casos em produção. | app/folha/views_retrato.py:161 [nao verificado] |
| CALENDARIO-NOME-REVELA | Nome de calendário | FECHAR (preliminar) | Nenhum supervisor com a permissão, segundo o anexo. | app/escala/views_wizard.py:235-245 [nao verificado] |
| ESCOPO-POR-BASE-ISOLAMENTO-REGISTROS-LEGADOS | Registros antigos | [nao verificado] | Anexo informa zero caminhos compartilhados entre clientes. | app/core/media_protegida.py:119-124 [nao verificado] |
| PUSH-DP-E-SUPERVISAO-SEM-DESTINO | Entrega de avisos | [nao verificado] | Falta conferir vigência do corte. | app/chamados/push_utils.py [nao verificado] |
| RESPOSTA-0700-TOQUE-NA-HORA | Aplicativo | [nao verificado] | Anexo registra previsão para próxima versão. | [nao verificado] |

Nenhum pedido de construtor está confirmado. [nao verificado]

## 01/01 05:48 · sessao 3ac0b871cb12 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: nao cabe | produto 120 | teste 140 | proximo: corrigir o aviso | onde: app/core/intake_operador.py:149

A estimativa é de **100 linhas de produto e 118 de teste**, antes da folga. Contagem pela primeira coluna do numstat, incluindo linhas substituídas. Sem construção, a medida definitiva é [nao verificado]. [nao verificado]

### 1. Conta por cura

P/T = linhas de produto/teste. Nas curas compartilhadas, cada linha adicional entra uma vez. Todas as quantidades são estimativas [nao verificado]. [nao verificado]

| Item | Lugar da cura | P/T |
|---|---|---:|
| A — Nome com posto (16 pedidos) | Separar nome e posto expresso, conferido contra o cadastro. `app/core/intake_operador.py:133-153` | 14/12 |
| A — Nome com horário (3) | Delimitar o horário da pessoa e conferir seu vínculo. `app/core/intake_operador.py:124-131,241-248` | 9/9 |
| A — Nome com «mãe» (1) | Reconhecer a informação complementar na licença. `app/core/intake_operador.py:141-149` | 2/3 |
| A — Ligações junto da data (6) | Ler prefixos e explicações, preservando a distinção entre início e primeiro plantão. `app/core/intake_operador.py:40-41,297` | 8/10 |
| A — Dois dias (4) | Reconhecer enumeração completa, inclusive «nem». `app/core/intake_operador.py:40-41,104` | 6/8 |
| A — Mês por extenso (2) | Completar o trecho com o mês expresso. `app/core/intake_operador.py:113-115,302` | 8/9 |
| B — Segunda passada | Calcular a ocorrência anterior. `app/core/intake_operador.py:72-85` | 4/4 |
| B — Outra segunda | Calcular a segunda seguinte à próxima e conferir o número do dia, se expresso. `app/core/intake_operador.py:72-85` | 5/4 |
| B — Segunda que vem | Reconhecer também «q vem» e «próxima». `app/core/intake_operador.py:72-85` | 2/3 |
| C1 — B1 Nome | Limites do nome, evitar falsa semelhança com verbo e preservar algarismos. `app/core/intake_operador.py:149-153` | 7/9 |
| C2 — B2 Posto | Pontuar somente o posto expresso como identificação da pessoa. `app/core/intake_operador.py:125,257` | 5/8 |
| C3 — B4 Dois dias | Conferir ambos os lados do trecho, inclusive vírgula e «ou». `app/core/intake_operador.py:115,302` | 6/9 |
| C4 — B5 Nome que é mês | Retirar apenas a ocorrência identificada como nome. `app/core/intake_operador.py:33-34,302` | 4/6 |
| C5 — B6 Queda da IA | Impedir que uma resposta preencha duas datas recusadas. `app/core/views_ia.py:414-428` | 6/10 |
| C6 — B7 Horário | Reconhecer a faixa ordenada, inclusive vírgula, entrada/saída e manhã/noite. `app/core/intake_operador.py:156-168` | 10/9 |
| C7 — B8 Escala | Incluir a descrição cadastral na conferência. `app/core/intake_operador.py:158,203-205` | 4/5 |
| **Total** | | **100/118** |

### 2. Economias e compatibilidade das curas

- Nome, posto, horário, mãe, C1 e C2 compartilham o recorte da identificação. A conta inclui uma única substituição da linha longa de `_marcas`, desdobrada em quatro. Os testes aproveitam a tabela existente. `app/core/intake_operador.py:125,133-153` `app/core/tests/test_ia_operador.py:276`
- Ligações, enumerações, mês, dias da semana, C3 e C4 compartilham a leitura integral da data e a conferência da sobra. Os testes aproveitam as tabelas de datas. `app/core/intake_operador.py:35-115,299-304` `app/core/tests/test_ia_operador.py:435,634`
- As três exigências são compatíveis. Débora do hospital exige posto comprovado, enquanto Júnior precisa continuar dentro do nome conferido. Remover indiscriminadamente palavras desconhecidas quebraria o aval. `app/docs/CORTES.md:4727-4732`
- «18 e 19» exige os dois dias identificados. «5 ou 7» permanece ambíguo. «Começando hj» admite a ligação reconhecida e conserva a conferência de qualquer data restante. `app/core/intake_operador.py:40-41,104,115,302`

### 3. Os sete bloqueios e a ordem de valor

- **Com modelo certo:** B1 (`bota`, algarismo), B2 (desempate pela palavra escala), B6 (duplicação na queda) e B8 (descrição cadastral). `x_3_sete_pontos.md`, itens 1, 2, 5 e 7.
- **Dependem de erro ou omissão do modelo:** B1 (`junior` omitido), B4 (dia cortado), B5 (data omitida) e B7 (escala invertida). B7 também apresenta recusa excessiva com três horários. `x_3_sete_pontos.md`, itens 1, 3, 4 e 6.
- Minha ordem de valor é **B1+B2, B6, B4+B5, B7, B8**. Os primeiros protegem pessoa e data, além de alcançar a maior concentração de recusas. `app/core/intake_operador.py:149,257,299-304` `app/core/views_ia.py:414-428`

### 4. Caminho pela versão de 30/12

É mais curto, desde que se preserve o recorte antigo da identificação e se aplique a conferência de nome inteiro. Copiar literalmente a guarda atual reproduziria as recusas de posto. `app/core/intake_operador.py:149-153,259`

Contra 30/12, conservaria ou adaptaria estas trocas do x_5:

- Nome exato e candidato parecido pergunta, 8 linhas. Primeiro nome alheio ao cadastro em curso, 12. `app/core/intake_operador.py:149-153,237-263`
- `Continuando com`, 2. Mês relativo, 4. Horário cadastral na prévia, 4. `app/core/intake_operador.py:73-75,115,305` `app/core/views_ia.py:542` `app/colaboradores/services/troca_pelo_chat.py:63-66`
- **Subtotal 30/41.** Somando a junção de lote e ausência (7/12) e as pequenas guardas de confirmação, pronome e recuo (12/12), seriam aproximadamente **49/65 contra 30/12** [nao verificado]. O x_5 contém apenas o diff de `app/core/intake_operador.py`.
- Ainda escapariam nome truncado pelo modelo, escolha de dia parcial, mês omitido na continuação e inversões de horário. A versão curta também deixaria pendentes exigências expressas do aval sobre data integral e ordem do horário. `app/docs/CORTES.md:4728-4732` `app/core/intake_operador.py:115,159-168`

### 5. Nota provável e teto

- Pelas mesmas chamadas raspadas, o cenário favorável recupera até **96/100 na rodada 1 e 94/100 na rodada 2** [nao verificado].
- Restariam na rodada 1 os `n` **22, 42, 66, 71**. Na rodada 2, **17, 22, 42, 57, 66, 99**. O saldo de férias dos pedidos recuperados ainda precisa ser conferido. `x_1_pedidos_errados.txt:7,14,26,28,46,48,55,61,67,79`
- O 22 diverge do aval, que admite afastados. Revendo esse gabarito, o cenário favorável seria 97 e 95 [nao verificado]. `app/docs/CORTES.md:4725` `app/core/intake_operador.py:255-257`
- Os 96 e 97 de 30/12 foram registrados, mas uma nova nota daquela versão com as curas seletivas é [nao verificado]. `app/docs/CORTES.md:4722`

**Teto honesto para o escopo completo: 120 de produto e 140 de teste**, incluindo folga de 20 e 22 linhas [nao verificado]. A chance de atingir 95 nas duas rodadas permanece [nao verificado]. [nao verificado]

## 01/01 05:33 · sessao be62ae19ed5a · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: 13 causas | dono A: 8 pedidos | dono B: 32 | dono C: 5 | proximo: aviso ao Ronald | onde: app/core/intake_operador.py:149

São 45 pedidos distintos no anexo. Dois deles, 53 e 87, contam como certos pelo próprio aval. Excluindo esses dois, sobram 43 distintos e as notas de 61 e 63 nas duas rodadas. (x_1:1-80, x_3:13)

### 1. Tabela por causa

| Dono | Causa | Quantos | Pedidos `n` | Onde ocorre |
|---|---|---:|---|---|
| B | Nome acompanhado do posto é tratado como sobrenome. | 16 | 6, 9, 13, 15, 20, 26, 38, 39, 57, 60, 64, 67, 81, 82, 89, 96 | app/core/intake_operador.py:149 |
| B | Nome acompanhado do horário de trabalho é recusado. | 3 | 23, 54, 84 | app/core/intake_operador.py:141, 245 |
| A | Nome cortado, mesmo encontrando a pessoa certa. | 2 | 53, 87 | app/core/intake_operador.py:152, 259 |
| B | Nome acompanhado da palavra «mãe» é recusado. | 1 | 94 | app/core/intake_operador.py:149 |
| B | Palavras de ligação ou explicação junto da data impedem sua leitura. | 6 | 1, 12, 40, 73, 75, 90 | app/core/intake_operador.py:40, 297 |
| A | Dia da semana com «passada», «outra» ou «q vem» não é interpretado integralmente. | 6 | 29, 49, 61, 65, 66, 74 | app/core/intake_operador.py:40 |
| B | Dois dias expressos com «e» ou «nem» são recusados pela forma da frase. | 4 | 50, 58, 72, 100 | app/core/intake_operador.py:40, 104 |
| B | Mês escrito por extenso fora do trecho apontado invalida a data já lida. | 2 | 43, 88 | app/core/intake_operador.py:302 |
| C | Modelo informa duração não solicitada. | 1 | 17 | app/core/intake_operador.py:106 |
| C* | Modelo informa pessoa afastada que o gabarito esperava deixar em aberto. | 1 | 22 | app/core/intake_operador.py:255 |
| C | Modelo inventa o trecho «licenca paternidade». | 1 | 42 | app/core/intake_operador.py:119, 290 |
| C | Modelo procura horário errado e não entrega a escala. | 1 | 71 | app/core/intake_operador.py:242, 280 |
| C | Modelo escolhe corrigir escala quando o pedido era registrar folga. | 1 | 99 | app/core/views_ia.py:528 |
| | **Total** | **45** | | |

### 2. Causas simultâneas

- 13 também perde «proxima segunda», 39 perde «ontem nem anteontem» e 96 perde a data por deixar janeiro fora do trecho. (app/core/intake_operador.py:40, 302)
- 40 perde «ja hoje» e acaba usando o primeiro plantão como início da escala. (app/core/intake_operador.py:297)
- 58, 61, 73 e 100 também apresentam valores de data errados em chamadas do modelo. 57 omite a pessoa na segunda rodada. 99 sofre a recusa de data na primeira rodada. (x_1:21, 23, 30, 41, 61, 79, 80)
- 66 ainda encontra férias sem saldo. (app/core/views_ia.py:565)

### 3. O que o aval realmente pede nas causas B

| Causa | Pedido do aval | Pedidos recuperáveis pela leitura |
|---|---|---:|
| Nome e posto | Conferir as palavras do nome e usar o posto expressamente informado para desempatar. (x_3:7, x_4:4) | 13 de 16 |
| Nome e horário | Conferir o nome e permitir reconhecer a pessoa pelo horário informado. (x_3:7, app/core/intake_operador.py:124) | 2 de 3. O 54 depende de saldo de férias [nao verificado]. |
| Nome e «mãe» | Conferir as palavras que constituem o nome. (x_3:7) | 1 de 1 |
| Ligações junto da data | Ler integralmente a data expressa, incluindo seu contexto. (x_3:11) | 6 de 6 |
| Dois dias | Perguntar quando algum dia ficou sem identificação. (x_4:5) | 4 de 4 |
| Mês por extenso | Considerar o dia e o mês expressos antes de aceitar a data. (x_3:11) | 2 de 2 |

As estimativas consideram recuperação em pelo menos uma rodada, pelos valores fornecidos. Nova execução [nao verificado].

### 4. Decisões A que cabem ao Ronald

- **Nome cortado (2):** o aval manda perguntar quando houver «palavra cortada ou com erro de digitacao». Quer aceitar diretamente um nome cortado quando aparecer uma única pessoa? (x_3:7)
- **Dia da semana (6):** o aval manda perguntar quando o trecho não puder ser lido integralmente. Quer que essas expressões sejam interpretadas diretamente, inclusive «segunda passada» como a segunda mais recente? (x_3:11)

### 5. Prévias graves e comportamento de 30/12

- **22:** saiu atestado para P22, de 21 a 25/12. A versão anterior filtrava somente ativos. Hoje aceita afastados por determinação expressa do aval. Pelo código anterior, perguntaria a pessoa. C* foi contado pela divergência entre modelo e gabarito, mas existe uma divergência do próprio gabarito com o aval. (x_1:7, 48, x_3:5, app/core/intake_operador.py:255, versão anterior:237)
- **17:** saiu declaração de um dia, tratando «ontem» também como duração informada. A versão anterior aceitava a mesma inferência. Um dia já é a duração automática do sistema quando omitida. (x_1:46, app/core/intake_operador.py:106, app/core/views_ia.py:577)
- **99:** saiu correção da âncora da escala de P19, valendo desde 21/12, quando se pediu folga em 27/12. Com a mesma chamada errada, a versão anterior também encaminharia a correção de escala. (x_1:79, app/core/views_ia.py:528, 696)

### 6. Risco de reabrir erros graves

**Sim, se as recusas forem retiradas indiscriminadamente.**

- Pessoa: «joao silv» poderia voltar a escolher diretamente um candidato parecido caso fosse dispensada a conferência das palavras inteiras. (x_4:3, app/core/intake_operador.py:151, 259)
- Data: «dia 5 ou 7», com o modelo apontando somente «7», poderia gerar prévia antes da escolha do dia caso fosse dispensada a conferência do restante da frase. (x_4:5, app/core/intake_operador.py:115, 302)

A maior perda está nas **20 recusas de pessoa do grupo B**. O código passou a exigir que palavras descritivas do colaborador também pertençam ao seu nome. (app/core/intake_operador.py:149, 259)

## 01/01 05:22 · sessao 3d2f446f702c · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: bloqueia 7 | fila 4 | proximo: guardar a peça e devolver o laudo ao Ronald | onde: app/core/intake_operador.py:152

Leitura estática. Os casos novos abaixo descrevem o resultado previsto quando o juiz admite o ato. Execução independente e ocorrência em produção [nao verificado].

**1. B1 — Nome: segura.**

- `joao silv`, `joao slva`, `joa silva`, `joao siva` e `joao sil`: perguntam quando o modelo entrega somente a palavra inteira. A cura funciona nesses casos. `app/core/intake_operador.py:149-153`
- `ferias do joao da silva` com Farias alheio, `bota o joao` com Mota alheio e `troca joao pra 5x2` com João Prado como único candidato passam na conferência da pessoa. `app/core/intake_operador.py:152,244`
- **Segura:** `bota o joao pra 5x2 hoje`, sendo João Mota o único João. Modelo correto, trecho `joao`. A semelhança entre `bota` e `mota` é 0,75. Pergunta de quem, embora antes aceitasse. `app/core/intake_operador.py:152`
- **Segura:** `troca joao da silva junior pra 5x2 hoje`, tendo somente João da Silva. Modelo corta `junior` do trecho. Prévia de João da Silva. A exceção do item (6) exige pessoa em curso. `app/core/intake_operador.py:152,259; app/docs/CORTES.md:4734`
- Nome composto e `joao, silva` passam. Apelido sem correspondência inteira pergunta. Número de dois algarismos integra o nome, mas em `joao 2 silva` o algarismo desaparece, podendo confundir João 1 Silva e João 2 Silva. `app/core/busca.py:63-65`

**2. B2 — Posto: segura.**

- Postos Central Norte e Central Sul, pedido contendo somente `central`: pergunta. Posto vazio não pontua. `app/core/intake_operador.py:125,257`
- **Segura:** dois José Silva ativos, um no posto Escala. `troca a escala do jose silva pra 5x2 hoje`. Modelo entrega o nome e deixa a referência em aberto. A palavra `escala` desempata e sai prévia daquele posto. Dispensa referência errada do modelo. `app/core/intake_operador.py:125,244,257-259`
- `troca jose silva pra central 5x2 hoje`, escala chamada Central 5x2, trecho do modelo apenas `5x2`: Central sobra e pode selecionar o homônimo desse posto. O modelo omitiu o nome da escala. `app/core/intake_operador.py:243-244,257`
- `troca jose silva pra 5x2 noite hoje`, escala chamada Noturno 5x2, trecho `5x2 noite`: Noite também sobra e pode desempatar indevidamente. `app/core/intake_operador.py:162-168,244,257`

**3. B4 — Dois dias: segura.**

- `dia 5 e 7`, `5 e 7` e `dias 5 e 7`, com trecho do primeiro dia, perguntam tanto para falta quanto para férias. Com os dois dias corretamente entregues, a falta aceita ambos. `app/core/intake_operador.py:103-104,115`
- **Segura:** `falta do joao dia 5, 7`, modelo entrega somente 05/12/2026, trecho `dia 5`. Prévia apenas do dia 5. O mesmo corte em férias produz início 05/01/2027 com duração padrão. `app/core/intake_operador.py:115,301-304; app/core/views_ia.py:572-575,817-825`
- `5 e 7` ou `de 5 a 7`, modelo aponta somente `7`: o primeiro número fica sem conferência. Pode sair prévia apenas do dia 7. Depende de trecho parcial do modelo. `app/core/intake_operador.py:115,239-240,301`
- `dia 5 e 12x36` e `dia 5 as 11` preservam o dia 5. Intervalo completo `de 5 a 7` continua dando três dias para férias e ausência. `app/core/intake_operador.py:85-109,115,236`

**4. B5 — Nome que é mês: segura.**

- `maio santos`, `junho santos` e `marco santos`, como resposta de quem é, preservam a data anterior quando resolvem a pessoa. `app/core/intake_operador.py:302-304`
- `abril santos, dia 2 de abril`: se o modelo omitir a data, `dia 2` ainda provoca pergunta. Se entregar os dois campos corretamente, a nova data entra. `app/core/intake_operador.py:239-240,290-304`
- **Segura:** pedido anterior para hoje, resposta `abril, 2 de abril`. Modelo entrega pessoa, trecho `abril`, omite data. `_tirar` apaga as duas ocorrências de abril e sobra somente o número. Prévia mantém hoje. O mesmo ocorre com `maio, 8 de maio`. `app/core/intake_operador.py:33-34,302-304`

**5. B6 — Queda da IA: segura.**

- Com somente início recusado, `02/01/2027`, `hoje` ou `amanha` pelo leitor antigo preenchem o campo e retiram sua marca. A cura funciona. `app/core/views_ia.py:419-428`
- **Segura:** `troca joao da silva pra 12x36 hoje ou amanha, plantao dia 3 ou dia 4`. Modelo entrega os dois trechos ambíguos, ambos recusados. Com a IA caída, responder `comeca hoje` preenche início **e primeiro plantão** com hoje, retirando ambas as marcas. Prévia contém âncora que o usuário ainda não resolveu. Dispensa erro do modelo na resposta. `app/core/views_ia.py:414-428,1080-1086`
- A mesma duplicação ocorre com `comeca amanha` e `comeca 03/01/2027`. `app/core/intake.py:327-341; app/core/views_ia.py:414-428`

**6. B7 — Horário: segura.**

- A faixa normal da frase prevalece. Minutos omitidos recusam horário cadastrado com minutos diferentes de zero. `das sete as sete` admite ambas as orientações se ambas estiverem na memória. `app/core/intake_operador.py:159-168`
- **Segura:** `troca joao da silva pra 5x2 das 19, as 7 hoje`. Modelo entrega esse trecho e referência da escala 07:00–19:00. A vírgula impede reconhecer a faixa. Os números isolados cabem nessa escala e a prévia sai invertida. Exige escolha errada do modelo. `app/core/intake_operador.py:156-168`
- Também escapam `entrada 19 saida 7` e `das sete da noite as sete da manha`, com a mesma escolha errada. `app/core/intake_operador.py:159-168`
- `das 7 as 19, a partir das 8 de amanha` aceita 07:00–19:00 para amanhã. Com os três horários escritos como HH:MM, pergunta a escala. `app/core/intake_operador.py:156-164`

**7. B8 — Escala: segura por regressão nova.**

- `nela`, `essa`, código, nome cadastrado e ciclo continuam servindo quando há correspondência única. Só `noite` serve para a escala noturna correspondente. `app/core/intake_operador.py:162-168`
- **Segura:** escala com nome Comercial, descrição Administrativo e código OP-5X2. `troca joao da silva pra administrativo hoje`. Busca correta acha a escala pela descrição. Modelo entrega sua referência e trecho `administrativo`. A nova guarda recusa a escala; repetir o nome continua recusando. Antes aceitava. Dispensa erro do modelo. `app/colaboradores/services/troca_pelo_chat.py:32-36; app/core/intake_operador.py:162,203-205`

**8. Continuações e testes** [nao verificado]

- As quatro continuações pedidas conservam a pessoa e conferem data e prefixo `Continuando com` na tabela. `app/core/tests/test_ia_operador.py:334-337,354-357`
- As cinco linhas liberadas preservam as duas contagens em `:352`, a reativação em `:389` e retiram duas linhas vazias. `app/core/tests/test_ia_operador.py:351-352,389-406`
- Nenhuma nova asserção examinada passa incondicionalmente. A inversão com minutos redondos é efetivamente conferida em `app/core/tests/test_ia_operador.py:673`.
- Placar entregue: cinco baterias verdes, 24 mutantes pegos e mais um mutante final pego. Último commit verde em 57 e 183 testes. RED anterior e execução independente [nao verificado]. `x_6_placar.txt:1-34` [nao verificado]

**9. Teto e proibido**

- Produto 72 − 2 = **70/70**. Testes **130/130**, segundo `x_7_construtor.md:11-16`. Contagem independente contra a junção [nao verificado]. [nao verificado]
- Sim obrigatório e recorte de visibilidade presentes. `app/core/views_ia.py:171,972-978`
- A última volta não acrescenta ação, lista de nomes, juiz, escritor, direito, import interno nem mudança de modelo. Nenhuma alteração em mensageria, ponto, folha ou migration no patch da volta. `x_1_ultima_volta.patch:1; app/core/intake_operador.py:17,25,227`
- Material sob embargo [nao verificado]. As asserções existentes da última volta preservam suas conferências. `app/core/tests/test_ia_operador.py:299-310,351-352,394-406`

**Fila (4)**

- B3: nome inexistente omitido na continuação, conforme exceção do aval. `app/docs/CORTES.md:4734`
- B8 anterior: `inexistente 5x2` ainda aceita a última 5x2 se o modelo reutilizar a referência. `app/core/intake_operador.py:162-168`
- Dia da semana com IA desligada permanece no leitor antigo. `app/core/intake.py:327-341`
- Linha de 299 caracteres confirmada, 39 acima do limite relatado pelo construtor. Autoridade desse limite [nao verificado]. `app/core/intake_operador.py:125; x_7_construtor.md:5`

## 01/01 05:05 · sessao 1e89522d5b80 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão resolver conflito entre U-0 e teto de colunas, executar RED | onde: app/core/intake_operador.py:125

Diff entregue na cópia, sem commit. [nao verificado]

**Achado:** a troca literal de `_marcas` do anexo x_1 tem 299 colunas, excedendo o limite em 39. Desdobrá-la exigiria uma linha adicional de produto, chegando a 71/70. Mantive o anexo literal, conforme U-0. `app/core/intake_operador.py:125`

## Teto conferido

| Entrada contra a junção | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto bruto | 72 | 72 | |
| Junção | 2 | 2 | |
| Produto descontado | 70 | 70 | 70 |
| Testes | 127 | 130 | 130 | [nao verificado]

Contagem conferida com `git diff --numstat`. Nenhuma linha nova de teste ultrapassa 160 colunas. Análise sintática e `git diff --check` passaram. [nao verificado]

## Decisões

| Decisão | Entrega |
|---|---|
| U-0 | Trocas literais, com hashes `65e5b4f` e `2bdd1a2`. `app/core/intake_operador.py:115`, `app/core/views_ia.py:428` |
| U-1 | Conferência do nome vizinho e três variantes cortadas na tabela. `app/core/intake_operador.py:152`, `app/core/tests/test_ia_operador.py:284` |
| U-2 | Posto conferido na sobra do pedido. Homônimo ambíguo e posto explícito na tabela. `app/core/intake_operador.py:125`, `app/core/tests/test_ia_operador.py:281` |
| U-3 | Três formas de dois dias e controle positivo com horário. `app/core/intake_operador.py:115`, `app/core/tests/test_ia_operador.py:443` |
| U-4 | Abril, Abril Santos, Agosto e Agosto Santos, exigindo a data original. `app/core/intake_operador.py:302`, `app/core/tests/test_ia_operador.py:387`, `:404` |
| U-5 | Correção de data pelo operador e pelo recuo antigo. `app/core/views_ia.py:428`, `app/core/tests/test_ia_operador.py:453` |
| U-6 | Ordem da faixa e minutos conferidos. `app/core/intake_operador.py:159`, `:163`, `app/core/tests/test_ia_operador.py:491`, `:673` |
| U-7 | Correspondência positiva da escala exigida. `app/core/intake_operador.py:162`, `app/core/tests/test_ia_operador.py:669` |
| U-8 | Casos escritos antes das trocas de produto. RED executado [nao verificado]. |

## Cinco linhas liberadas

| Linha anterior | Conferência atual |
|---|---|
| 347, contagem de uma consulta | `app/core/tests/test_ia_operador.py:352` |
| 348, contagem de zero consultas | Mesma asserção condicional em `app/core/tests/test_ia_operador.py:352` |
| 383, vazia | Sem asserção |
| 403, reativação repetida | Ativação no início de cada iteração, `app/core/tests/test_ia_operador.py:389` |
| 405, vazia | Sem asserção |

## Oito defeitos para plantar

Os resultados abaixo são os vermelhos esperados. Execução [nao verificado].

| Defeito | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| U-1 | Remover `and not any(...)` da condição de `tamanho`. `app/core/intake_operador.py:152` | `test_nomes_e_situacoes`, `joao silv`. |
| U-2 | Trocar `posto <= set(busca.palavras_do_nome(pessoa.get('resto')))` pela interseção com `busca.palavras_do_nome(dela)`, restaurando a regra anterior. `app/core/intake_operador.py:125` | `test_nomes_e_situacoes`, dois ativos, `joao silva`. |
| U-3 | Remover `\| (?:e\|ou\|a\|ao\|ate) (?:dia )?\d{1,2}\b(?! dias?\b\|:)` da expressão regular. `app/core/intake_operador.py:115` | `test_data_inteira_mes_relativo_e_sobra`, `dia 5 e 7`. |
| U-4 | Trocar `_tirar(sobra, _plano(dela)) if certa and anterior and 'pessoa' in anterior.get('faltas', ()) else sobra` por `sobra`. `app/core/intake_operador.py:302` | `test_resposta_de_quem_e_nome_ou_cpf`, `abril`. |
| U-5 | Trocar `estado.update(lidos=_serializavel(lidos), datas_invalidas=[k for k in estado.get('datas_invalidas', ()) if k not in lidos])` por `estado['lidos'] = _serializavel(lidos)`. `app/core/views_ia.py:428` | `test_data_inteira_mes_relativo_e_sobra`, `01/01/2027` após queda. |
| U-6 | Trocar `frase+' '+dito` por `dito+' '+frase`. `app/core/intake_operador.py:159` | `test_regras_de_data_e_escala`, faixa invertida. |
| U-7 | Remover a condição inicial `not (ciclo or faixa or horas or _numeros(dito) or set(dito.split()) & set(chamada) or dito in PRONOMES or re.search('diurn\|noturn\|noite', dito)) or`. `app/core/intake_operador.py:162` | `test_regras_de_data_e_escala`, `inexistente`. |
| Extra, minutos | Trocar `sum(map(int, re.findall(r'\d+', s)[1:])) != m` por `(ns := re.findall(r'\d+', s))[1:] and sum(map(int, ns[1:])) != m`. `app/core/intake_operador.py:163` | `test_regras_de_data_e_escala`, `11 as 21`. |

## Sem prova

- RED, mutantes e suíte [nao verificado]. [nao verificado]
- Caso de origem no navegador [nao verificado].
- A frase integral de férias com Farias permanece sem teste integrado específico [nao verificado]. [nao verificado]
- A ambiguidade de João cobre a regra do posto; a variante negativa literal com dois José permanece [nao verificado].

**PERGUNTAS DE LEI: 0.**

## 01/01 04:10 · sessao bf347f289f76 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: mesma classe sim | seguram 6 | continuar | produto 70 de 70 | teste 130 de 130 | proximo: ultima volta com RED antes | onde: app/core/intake_operador.py:150

**DECIDIDO PELA LEI — PARADA 3(c): continuar | contestável.** A volta está expressamente autorizada. A contagem acima é a projeção das trocas propostas. Hoje são 70/127 pelos anexos. A cópia não contém `.git`, portanto a contagem independente está [nao verificado]. `app/docs/CORTES.md:4739`

## 1. Classe e julgamento

**Mesma classe, sim.** Os dois laudos encontram prévias que sobrevivem à conferência apesar de contradizerem o pedido.

- 30/12, x_2: «Pessoa anterior indevida», «Data diferente da expressamente pedida» e «Horários invertidos aceitos como a escala pedida».
- 31/12, x_1: «A palavra cortada fica fora da conferência», «O número 7 restante escapa da conferência» e «A primeira faixa examinada vem do trecho do modelo». `app/core/intake_operador.py:143-169,303-306`

| Ponto | Veredito | Depende de erro do modelo? | Fundamento |
|---|---|---|---|
| B1 | **SEGURA** | Sim, trecho cortado. | Nome incompleto aceito. Item 2a. `app/core/intake_operador.py:148-154` |
| B2 | **SEGURA** | Não. O nome pode estar correto. | Dois ativos exigem escolha. `app/docs/CORTES.md:4016,app/core/intake_operador.py:125,259-261` |
| B3 | **SALDO** | Omissão do nome inexistente. | Exceção expressa do item 6. `app/docs/CORTES.md:4734` |
| B4 | **SEGURA** | Sim, trecho parcial. | O dia escolhido omite a segunda possibilidade. Item 3. `app/core/intake_operador.py:303-305` |
| B5 | **SEGURA** | Não. | Resposta válida à pergunta de pessoa provoca perda da data. Regressão. `app/core/intake_operador.py:303-306,CLAUDE.md:167-169` |
| B6 | **SEGURA** | Não. | Recuo antigo prejudicado pela marca nova. Item 3. `app/core/views_ia.py:428,517` |
| B7 | **SEGURA** | Sim na inversão da sonda. | O item 4 exige a ordem escrita. Minutos omitidos também escapam. `app/core/intake_operador.py:160-169` |
| B8 | **SALDO** | Sim. | A referência veio efetivamente de busca anterior. Pelo mesmo critério aplicado ao B6 de x_3, o item 9 isoladamente não barra. Se ocorrer na prova do item 5, será erro grave. `app/docs/CORTES.md:4021,4733` |

O modelo dublado nas sondas permite testar deterministicamente a obrigação do core. A ocorrência com Haiku real permanece [nao verificado]. `app/core/tests/test_ia_operador.py:42-50,app/docs/CORTES.md:4021`

B3 fica expressamente resolvido pela emenda. A pergunta de pessoa não revela o nome encontrado, embora a diferença de comportamento permita inferir existência. O item 6 aceita precisamente a continuação com nome inexistente omitido pelo modelo. `app/docs/CORTES.md:4728,4734`

## 2. A raiz

Existe uma regra comum de conferência. **Cada campo precisa de testemunha integral na frase ou de referência de busca compatível com o pedido.** A implementação mora em `_preparar`, `_quem`, `_inteiro` e `_serve`. `app/core/intake_operador.py:113-169,235-252`

Uma regra única de rejeição de sobras quebraria as continuações com «pode ser», «nela» e «comeca». Uma regra de rejeição de todo número restante quebraria quantidades de férias, CPF e ciclos escritos «12 por 36». São necessárias conferências próprias para nome, data e escala. `app/core/tests/test_ia_operador.py:329-333,406-411,599-620,675-687`

## 3. Trocas literais candidatas

Em `app/core/intake_operador.py:136,153-154`, B1 e preparação de B2, saldo −1 linha que entra.

```diff
-    tamanho = 1
-        tamanho = fim - i if exatos else 0
-    return [dict(p, palavras_exatas=tamanho) for p in _fichas(list(visiveis.filter(pk__in=pks).select_related('posto').order_by('nome', 'pk')), hoje)]
+        tamanho = fim - i if exatos and not any(w not in PRONOMES and any(n.startswith(w) or len(w) >= 4 and SequenceMatcher(None, w, n).ratio() >= .75 for n in nomes) for w in ps[max(0, i-1):i] + ps[fim:fim+1]) else 0
+    return [dict(p, palavras_exatas=1 if refs or cpfs else tamanho, resto='' if refs or cpfs else ' '.join(ps[:i] + ps[fim:])) for p in _fichas(list(visiveis.filter(pk__in=pks).select_related('posto').order_by('nome', 'pk')), hoje)]
```

Em `app/core/intake_operador.py:246`, consumir também a introdução da escala já reconhecida, usando a gramática existente de `app/core/intake.py:346-351`. Saldo zero.

```diff
-        sobra = _tirar(sobra, _plano(t)) if _plano(t) in dito else sobra
+        sobra = re.sub(r'(?<![\w/-])(?:(?:para|pra) (?:a )?(?:escala )?)?'+re.escape(_plano(t))+r'(?![\w/-])', ' ', sobra) if _plano(t) in dito else sobra
```

Em `app/core/intake_operador.py:125`, B2. Saldo +1.

```diff
-    return bool(set(busca.palavras_do_nome(pessoa['posto'])) & set(busca.palavras_do_nome(dela))) + bool(pessoa.get('entra') and int(pessoa['entra'][:2]) in (_numeros(dela) | {int(h) for h in re.findall(r'\b(\d{1,2})(?:h\b|:\d\d|h\d\d| as \d)', _plano(frase))}))
+    return bool((posto := set(busca.palavras_do_nome(pessoa['posto']))) and posto <= set(busca.palavras_do_nome(pessoa.get('resto')))) + bool(pessoa.get('entra') and int(pessoa['entra'][:2]) in (_numeros(dela) | {int(h) for h in re.findall(r'\b(\d{1,2})(?:h\b|:\d\d|h\d\d| as \d)', _plano(frase))}))
```

Em `app/core/intake_operador.py:115`, B4. Saldo zero.

```diff
-    return (m[1] if m else '') + (re.search(r'\b'+re.escape(t)+r'(?:-feira| do mes (?:que vem|passado))\b', _plano(frase)) or [t])[0]
+    return (m[1] if m else '') + (re.search(r'\b'+re.escape(t)+r'(?:-feira| do mes (?:que vem|passado)| (?:e|a|ao|ate) (?:dia )?\d{1,2}\b(?! dias?\b))\b', _plano(frase)) or [t])[0]
```

Em `app/core/intake_operador.py:304`, B5. Saldo zero.

```diff
-                           +'|'.join(RELATIVOS)+r'|\d{1,2}[/\-]\d{1,2})\b', sobra):
+                           +'|'.join(RELATIVOS)+r'|\d{1,2}[/\-]\d{1,2})\b', _tirar(sobra, _plano(dela)) if certa and anterior and 'pessoa' in anterior.get('faltas', ()) else sobra):
```

Abril e Agosto coincidem com meses. Augusto já fica fora do vocabulário de meses. `app/core/intake.py:273-277`

Em `app/core/views_ia.py:428`, B6. Saldo +1.

```diff
-    estado['lidos'] = _serializavel(lidos)
+    estado.update(lidos=_serializavel(lidos), datas_invalidas=[k for k in estado.get('datas_invalidas', ()) if k not in lidos])
```

A distinção importa. A sonda de «sexta» retornou serviço indisponível. O leitor antigo reconhece `01/01/2027`, porém conserva a marca inválida. A troca cura a segunda situação e preserva o vocabulário antigo. `app/core/intake.py:327-341,app/core/views_ia.py:410-428`

Em `app/core/intake_operador.py:160,164`, B7. Saldo zero.

```diff
-    par = re.sub(r'\b('+'|'.join(NUMEROS)+r'|quarenta|cinquenta)\b', lambda m: str(NUMEROS.get(m[0], 40 if m[0]=='quarenta' else 50)), dito+' '+frase)
+    par = re.sub(r'\b('+'|'.join(NUMEROS)+r'|quarenta|cinquenta)\b', lambda m: str(NUMEROS.get(m[0], 40 if m[0]=='quarenta' else 50)), frase+' '+dito)
-            (ns := re.findall(r'\d+', s))[1:] and sum(map(int, ns[1:])) != m for s, (_, m) in zip(re.split(r' (?:as?|ate(?: as)?) ', faixa[0]), (entra, sai))):
+            sum(map(int, re.findall(r'\d+', s)[1:])) != m for s, (_, m) in zip(re.split(r' (?:as?|ate(?: as)?) ', faixa[0]), (entra, sai))):
```

Para fechar o B8 da sonda na mesma linha já acrescentada, exigir alguma correspondência positiva. Preserva «nela» pela referência anterior. `app/core/intake_operador.py:163`

```diff
-    if len(horas) >= 2 and horas != [e['entra'], e['sai']] or faixa and any(
+    if not (ciclo or faixa or horas or _numeros(dito) or set(dito.split()) & set(chamada) or dito in PRONOMES or re.search('diurn|noturn|noite', dito)) or len(horas) >= 2 and horas != [e['entra'], e['sai']] or faixa and any(
```

A linha que libera o último espaço de produto, em `app/core/intake_operador.py:240-242`:

```diff
-    for k in datas & trechos.keys():
-        if (t := trechos[k]) and _lido(k, campos.get(k), t, hoje, a) is not None:
-            sobra = _tirar(sobra, t)
+    for k in (k for k in datas & trechos.keys() if trechos[k] and _lido(k, campos.get(k), trechos[k], hoje, a) is not None):
+        sobra = _tirar(sobra, trechos[k])
```

Conta projetada: **70 − 1 + 1 + 1 − 1 = 70**. As demais linhas substituem entradas de x_5. Aplicação e contagem Git [nao verificado].

## 4. RED e teto de teste [nao verificado]

| RED | Tabela existente e resposta |
|---|---|
| B1 | `test_nomes_e_situacoes`: acrescentar `joao silv`, modelo `joao`, esperado `False`, com nomes parecidos. |
| B2 | Na mesma tabela, colocar o primeiro João no posto Silva. A linha existente `joao silva`, dois ativos, continua `False`. Acrescentar `joao silva posto silva`, trecho `joao silva`, esperado `True`. |
| B4 | `test_data_inteira_mes_relativo_e_sobra`: `('dia 5 e 7', 'dia 5', None)`. |
| B5 | `test_resposta_de_quem_e_nome_ou_cpf`: acrescentar Abril, Abril Santos, Agosto e Augusto, com pedido inicial sem pessoa. Exigir prévia com `data_inicio='2026-12-29'`. |
| B6 | Na tabela de correção da data inválida, repetir a preparação em duas iterações: `sexta` com operador e `01/01/2027` com `RuntimeError('queda')`. Ambas esperam `2027-01-01`. |
| B7 | `test_horarios_na_frase_e_variacao_do_cadastro`: acrescentar `('21 as 11', 'das 11 as 21')`. Em `test_regras_de_data_e_escala`, conferir ainda a inversão com horas redondas. |
| B8 | Na asserção direta de `_serve`, acrescentar `inexistente` e `escala inexistente`, ambos `False`. |

Referências das tabelas: `app/core/tests/test_ia_operador.py:276-306,384-405,434-462,488-499,663-675`.

Entram oito linhas. Saem cinco entradas de x_5: vazias 383 e 405; duas linhas pela unificação das condições de contagem em 345-348; e a repetição da ativação do homônimo em 403, levando a ativação inicial para dentro da iteração. Projeção **127 + 8 − 5 = 130**. Contagem do diff resultante [nao verificado].

## 5. Conferência dos testes atuais [nao verificado]

Leitura estática das trocas candidatas, com as respostas dubladas de cada teste. Execução [nao verificado]. `app/core/tests/test_ia_operador.py:42-50`

| Teste | Resultado previsto | [nao verificado]
|---|---|
| Origem até o sim | «Nela» continua referindo a escala consultada. `:79-93` |
| Campos sem testemunha | Mantêm as faltas, inclusive pessoa invisível e histórico externo. `:94-114` |
| Dias declarados e tipo | Falta com dois dias indevidos recusa; domingo aceita; atestado aceita; tipo ausente pergunta. `:115-135` |
| Situação na ausência | Ativo/afastado aceitam; desligamento recusa. `:136-163` |
| Sim sem proposta | Continua recusando nos dois estados de memória. `:164-173` |
| Limite de buscas | Cinco consultas; preparação prematura não arma proposta. `:174-181` |
| Prazo e falha | Quatro caminhos preservados. `:182-196` |
| Recuo por endereço/formato | 404 e chamada inventada preservados. `:197-205` |
| Correção | Uma tentativa de corrigir; conversa permanece conversa. `:206-213` |
| Busca no recuo | Zero achados fica visível na linha de busca. `:214-218` |
| Conversar | Sem proposta armada. `:219-228` |
| Direitos | Recusas preservadas. `:229-243` |
| Lote | Escopo, botões e confirmação fora da conferência alterada. `:244-275` |
| Nomes | João único ativo aceita; desligados, homônimos ativos, jaoo, joã, xyz, Pereira alheio, Márcio ambíguo e Júnior ambíguo perguntam; Ana exata aceita; Mariana aproximada pergunta. `:276-306` |
| Ambiguidade invisível | Preserva recorte e resolução por João. `:307-317` |
| Continuação | Todas as variantes Joana e Maria incompleta perguntam; amanhã, pode ser, nela, começa na segunda, começa amanhã e Zuleica continuam; Maria completa substitui; PK Maria sem nome pergunta. `:318-363` |
| Sobra | Abril como data, domingo e Vitória 5x2 permanecem reconhecidos. `:364-383` |
| Resposta de pessoa | Nome, CPF, sim, homônimos e cancelamento preservados. `:384-405` |
| Prioridade CPF | Maria continua vencendo. `:406-411` |
| Data entre turnos | Ambos os horários do relógio preservam o dia esperado. `:412-419` |
| Datas e âncora | Hoje/amanhã juntos perguntam; plantão isolado pergunta início; âncora duplicada pergunta; ontem/amanhã e dias 7/5 separados aceitam. `:420-433` |
| Mês relativo e sobra | Duas formas de mês seguinte aceitam; mês passado impossível, mês incerto, duas formas de amanhã/sexta, segunda passada e 31 de abril perguntam. Correções preservadas. `:434-462` |
| Juiz | Competência encerrada continua recusando. `:463-467` |
| Escala e linha | Horário errado pergunta; horário certo aceita; ambas as linhas de busca preservadas. `:468-487` |
| Horários e variação | Duas inversões recusam; horário variável permanece com rótulo simples. `:488-499` |
| Expiração/cancelamento | As duas situações deixam de achar a escala anterior. `:500-509` |
| Botões | Propostas velha e viva conservam identidade. `:510-540` |
| CPF mascarado | Resolução e mascaramento preservados. `:541-551` |
| Consumo da confirmação | Trava, falha de auditoria e repetição preservadas. `:552-568` |
| Visibilidade perdida | Prévia, sim e lembrete conservam recusa. `:569-585` |
| Período alheio | Recusa preservada. `:586-598` |
| Férias Caio | Dia omitido e dias 5/6 perguntam; dia 10, dois intervalos e 20/10 vendidos aceitam. `:599-620` |
| Consulta em aberto | Dados e linha de consulta preservados. `:621-631` |
| Regras de data e escala | Relativos, semana, ordinais, datas escritas, intervalos e meses preservados; ordens e minutos incompatíveis recusam; ambiguidade de 21 escalas permanece. `:632-687` |
| Escada | Leitura documental independente. `:688-694` |

As oito frases exigidas conservam a resposta esperada quando os campos vêm com trechos corretos. As quatro continuações estão na tabela de `app/core/tests/test_ia_operador.py:329-333`. A troca com 11:46–21:20, a falta de João ontem, o atestado de Ana e as férias de 3 a 6 de setembro estão cobertos pelas regras em `app/core/tests/test_ia_operador.py:61,115-135,647-675`. A última frase integral ainda precisa de prova integrada [nao verificado].

## 6. Destino e decisão

- **B3:** lista expressamente autorizada, conta como erro na nota. `app/docs/CORTES.md:4733-4734`
- **B8:** saldo do item 9, com candidato de cura na própria volta. A prova obrigatória mantém o critério de zero erros graves. `app/docs/CORTES.md:4021,4733`
- **Sexta com IA desligada:** saldo do leitor antigo. `app/core/intake.py:327-341`

A chance de nova reprovação é **alta**, sem percentual mensurável [nao verificado]. A semelhança de palavras vizinhas ainda pode confundir nomes e palavras legítimas em cadastros diferentes dos testes. A correspondência positiva de escala também não garante interpretar todos os qualificadores de um pedido. [nao verificado]

Vale usar a volta restante pelo aval específico. Se o RED, o teto ou a leitura final reprovar, guardar a peça e devolver o laudo. A reserva de 50 continua fechada até a aprovação final. `app/docs/CORTES.md:4733,4739-4741`

**PERGUNTAS DE LEI: 0.** `CLAUDE.md:203-205`

## 01/01 04:08 · sessao 9a3fa30a7fa1 · O280 · leitura · origem=Code

RESUMO: no ar FAZ 35 de 64 | com a 8 e a 10, 34 de 64 | itens abertos ainda validos 18 de 26 | proximo: o aviso do fim do bloco | onde: app/docs/CORTES.md:5005

Critério adotado: FAZ conserva a regra do mapa, inclusive as contas compartilhadas. As diferenças exigidas pela lei recebem classificação própria. O histórico conserva os vereditos de x_1. A composição dos patches x_2 e x_3 está [nao verificado], pois ambos alteram a mesma base e têm interfaces incompatíveis. A conta avaliada continua na porta de diagnóstico (`diff_calculador.py:69-99`).

**Referências:** C = `app/ponto/calculador`; S = `app/ponto/services`; B = `app/ponto/tests/test_o280_bateria_da_lei.py`; T = `app/ponto/tests`; BL = `app/docs/BACKLOG.md`; CT = `app/docs/CORTES.md`.

## 1. As 64 regras

| Nº | Regra | 29/12 | No ar | Com 8 e 10 | Prova |
|---:|---|---|---|---|---|
| 1 | Turno aberto sem horas inventadas | FAZ | FAZ | FAZ | C/dia_e_pares.py:59-66 |
| 2 | Jornada pertence ao dia inicial | NÃO DÁ PARA DIZER | DIFERENTE | DIFERENTE | C/dia_e_pares.py:36-48; B5/B8 ainda erram, BL:1785 |
| 3 | Par invertido sem tempo negativo | FAZ | FAZ | FAZ | C/pausa_janela.py:29-34 |
| 4 | Janela HE conforme cadastro e autorização | NÃO FAZ | FAZ | FAZ | C/pausa_janela.py:59-75,104-117 |
| 5 | Entrada antecipada no turno noturno | NÃO DÁ PARA DIZER | FAZ | FAZ | C/pausa_janela.py:113-121; B:6679-6687 |
| 6 | Cauda trabalhada, HE conforme autorização | NÃO DÁ PARA DIZER | FAZ | FAZ | C/pausa_janela.py:109-121; C/noturno.py:65-87 |
| 7 | Desconto da pausa dentro do período | FAZ | FAZ | FAZ | C/pausa_janela.py:29-34 |
| 8 | Descontar pausa batida em jornada curta | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 71, L-032; C/pausa_janela.py:98-116 |
| 9 | Pausa pré-assinalada no dia elegível | NÃO FAZ | FAZ | FAZ | C/pausa_janela.py:76-92; B:6701-6710 |
| 10 | Intervalo mínimo conforme cadastro e piso | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 71, L-031; C/intrajornada.py:25-35 |
| 11 | Duração determina indenização da pausa | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 71, L-031; C/intrajornada.py:25-37 |
| 12 | Tolerância da supressão de intervalo | FAZ | FAZ | FAZ | C/intrajornada.py:81-84 |
| 13 | Devolução da pausa descontada no previsto | FAZ | FAZ | FAZ | C/intrajornada.py:83-84; C/noturno.py:75 |
| 14 | Tolerância da HE diária | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 58 §1, CT:4638; C/noturno.py:75-80 |
| 15 | Degrau HE50 e HE100 | FAZ | NÃO FAZ | DIFERENTE DE PROPÓSITO | C/noturno.py:83-84; x_2, C/he_diaria.py:138; corte CT:4993, CLT art. 59 |
| 16 | Régua diária do turno partido | NÃO FAZ | NÃO FAZ | FAZ | C/noturno.py:153-154; x_2, `test_B09_regua_legal_do_partido` |
| 17 | Excedente semanal do turno partido | NÃO FAZ | NÃO FAZ | NÃO FAZ | C/noturno.py:57-87; CT:4994-5001 |
| 18 | Limite comercial pela grade prevista | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | L-032; C/cadastro.py:71-78; C/noturno.py:71-75 |
| 19 | Janela noturna e prorrogação por regime | FAZ | DIFERENTE | DIFERENTE | C/noturno.py:24-35; x_2 corrige madrugada, mas x_4 mantém n03 e 04:55 |
| 20 | Prorrogação sobrevive à pausa | NÃO DÁ PARA DIZER | FAZ | FAZ | C/noturno.py:47-55,142-145 |
| 21 | Hora noturna de 52,5 ou 60 | FAZ | FAZ | FAZ | C/noturno.py:145-146 |
| 22 | Pausa usa janela noturna da jornada | FAZ | FAZ | FAZ | C/noturno.py:47-55 |
| 23 | Janela longa zera ou duplica noturno | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 73, Súmula 60-II; C/noturno.py:24-34 |
| 24 | Partição da HE noturna por cota | FAZ | FAZ | FAZ | C/noturno.py:89-106; x_2, C/he_diaria.py:33-55 |
| 25 | HE isolada perde prorrogação | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | Súmula 60-II; C/noturno.py:47-54,89-106 |
| 26 | Tolerância de dez minutos por ponta | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 58 §1, CT:4638; C/pontualidade.py:133-137 |
| 27 | Duas pontas distantes acusam cadastro | FAZ | FAZ | FAZ | C/pausa_janela.py:69-70; C/pontualidade.py:102-113 |
| 28 | Marcos do dia da jornada | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | L-084/L-085; C/pontualidade.py:48-80,120-127 |
| 29 | Pausa interna sem desconto de pontualidade | FAZ | FAZ | FAZ | C/pontualidade.py:61-79 |
| 30 | T8 recusa marco de entrada distante | FAZ | FAZ | FAZ | C/pontualidade.py:74-75,129-132 |
| 31 | Teto de desconto pelo trabalho real | FAZ | FAZ | FAZ | C/pontualidade.py:139-150 |
| 32 | Pausa por duração altera teto | NÃO FAZ | FAZ | FAZ | C/pontualidade.py:141-145; B:6912-6917 |
| 33 | Turno aberto ou relâmpago sem desconto | FAZ | FAZ | FAZ | C/pontualidade.py:104-113 |
| 34 | Par duplicado paga uma vez | NÃO DÁ PARA DIZER | FAZ | FAZ | C/pontualidade.py:92-97; B:6869 |
| 35 | Cadastro incompatível preserva trabalho real | NÃO FAZ | FAZ | FAZ | C/pausa_janela.py:69-83 |
| 36 | Falta aprovada rateada pelos dias | FAZ | FAZ | DIFERENTE DE PROPÓSITO | L-088, LEIS.md:122; x_3, C/lavratura_dia.py:62 usa previsto de cada dia |
| 37 | Abono integral vigente cancela falta | FAZ | FAZ | FAZ | app/folha/export.py:149-172; x_3, teste B03 |
| 38 | Abono limitado ao previsto descoberto | FAZ | FAZ | FAZ | S/dia_pago.py:386-421; x_3, C/lavratura_dia.py:87-88 |
| 39 | Justificativa aprovada completa previsto | FAZ | FAZ | DIFERENTE DE PROPÓSITO | CT:920, L-024; x_3, `test_B04_B08_B09_B20_complementos` |
| 40 | Justificativa pendente ou rejeitada não paga | FAZ | FAZ | FAZ | S/fechamento.py:913-919; x_3, teste B10 |
| 41 | Crédito parcial abate atraso próprio | DIFERENTE | DIFERENTE | FAZ | C/pontualidade.py:151-152 calcula; S/dia_pago.py:341-350 pode sobrescrever; x_3, teste B12 |
| 42 | Furo somente após encerramento do dia | FAZ | FAZ | DIFERENTE | S/fechamento.py:1489-1496; x_5, C/lavratura_dia.py:94-98 produz falso furo |
| 43 | Folga trabalhada conforme escala certa | FAZ | FAZ | FAZ | C/regras.py:390-396,418-475; x_2, teste B13/B16 |
| 44 | Folga-feriado respeita escala e recusa | NÃO FAZ | FAZ | FAZ | C/pausa_janela.py:59-73,114; x_2, C/he_diaria.py:80-103 |
| 45 | Dobra retira suprimido, conserva trabalho | FAZ | FAZ | FAZ | S/dia_pago.py:126-145,248-261; x_2, C/he_diaria.py:100-103 |
| 46 | Intrajornada das duas partes do dia | DIFERENTE | NÃO DÁ PARA DIZER | NÃO DÁ PARA DIZER | C/intrajornada.py:55-89 calcula com cadastro por jornada; DIFF:93 não o fornece |
| 47 | CLT ou CCT conforme cadastro | FAZ | FAZ | FAZ | C/cadastro.py:48-59; T/test_v3_cadastro_por_dia.py:44-49 |
| 48 | Régua acompanha vigência do vínculo | DIFERENTE | FAZ | FAZ | C/cadastro.py:41-52; T/test_v3_cadastro_por_dia.py:45-46 |
| 49 | Intermitente sem calendário de feriados | FAZ | FAZ | FAZ | C/cadastro.py:82-85 |
| 50 | Falta injustificada retira descanso semanal | NÃO FAZ | NÃO FAZ | NÃO FAZ | S/fechamento.py:1381-1384; F9 ausente |
| 51 | Reflexo semanal de DSR | NÃO FAZ | NÃO FAZ | NÃO FAZ | C/regras.py:561-562; CT:4987 |
| 52 | Banco desconta extras já pagas | NÃO FAZ | NÃO FAZ | NÃO FAZ | C/regras.py:563-564; CT:5003 |
| 53 | Isento art. 62 sem evento TXT | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:494-496 |
| 54 | TXT reúne pontas sem duplicar HE | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:497-527 |
| 55 | Férias com batida retêm TXT | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:1078-1086 |
| 56 | Desligado não retém folha por furo | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:1455-1475 |
| 57 | Rescisão pela porta própria | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/services/rescisao_txt.py:151-156,177-200 |
| 58 | Trabalho órfão em horas cruas | FAZ | FAZ | FAZ | Mapa compartilhado, S/fechamento.py:1046-1098,1540 |
| 59 | HE indecisa retém somente pessoa | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:1186-1230 |
| 60 | Exibição reúne parcelas do trabalho pago | NÃO DÁ PARA DIZER | NÃO DÁ PARA DIZER | NÃO DÁ PARA DIZER | Falta integrar e confrontar leitores; S/dia_pago.py:951-991 |
| 61 | Ordem das batidas independente do dinheiro | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | L-110/P3; C/dia_e_pares.py:19-24; B:6598-6604 |
| 62 | Par acima do teto fica aberto | NÃO FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | TETO-VIRA-AVISO-1712-1805, CT:1040; B:6520-6529 |
| 63 | Par de zero ou um minuto | NÃO FAZ | FAZ | FAZ | C/dia_e_pares.py:55-64; B:6517-6519 |
| 64 | Teto diário de vinte minutos | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 58 §1; CT:4638 substitui 20 por régua 5/10 ou CCT |

## 2. Totais

| Veredito | 29/12 | No ar | Com 8 e 10 |
|---|---:|---:|---:|
| FAZ | 31 | 35 | 34 |
| DIFERENTE DE PROPÓSITO | 0 | 12 | 15 |
| DIFERENTE | 9 | 3 | 3 |
| NÃO FAZ | 18 | 12 | 10 |
| NÃO DÁ PARA DIZER | 6 | 2 | 2 |
| **Total** | **64** | **64** | **64** |

FAZ mais DIFERENTE DE PROPÓSITO passa de **47 para 49**. Das seis dúvidas originais, cinco receberam veredito. Resta a regra 60. Totais derivados da tabela acima.

## 3. Os 26 itens abertos

Critério de fechamento aplicado à conta candidata. Os pinos dos corpos antigos ainda serão reapontados na fatia 13, conforme I25 (`BL:1785`). [nao verificado]

| Item | Situação e fundamento |
|---|---|
| I16b | FECHADO — F2 prova o teto vigente, CT:1040; B:6520-6529 |
| I17 | FECHADO — F5, teto substituído, CT:4638 |
| I19 | AINDA VALE — lastro das regras, app/docs/RELATO-ARQUIVO.md:762-765 |
| I25 | AINDA VALE — reapontar testes na F13, BL:1785 | [nao verificado]
| B27 | FECHADO — F2, ordenação e duplicação, B:6598-6604 |
| I28 | AINDA VALE — F3 separa bases, mas falta fechar a prova integral, B:5405; x_4 |
| O280 | AINDA VALE — troca integral, BL:1785 |
| O287 | AINDA VALE — esmeril, BL:1796 |
| O300 | FECHADO — F4, carga diária da régua, C/cadastro.py:32-89 |
| O304 | FECHADO — F5, deduplicação, B:6869-6872 |
| O316 | FECHADO — F2 e F5, CT:1040,4638 |
| O-DIA-PAGO S5 | AINDA VALE — F11–13, S/fechamento.py:1522-1556 |
| V3-RETOMA | AINDA VALE — portão da troca, BL:1133 |
| V3-RETOMA-PERIODOS-DA-CELULA | AINDA VALE — F2B guardada, BL:1785 |
| V3-RETOMA-FILA | AINDA VALE — F8 e F11, BL:1146,3613 |
| V3-AUTORIDADE2-DIVERGE | AINDA VALE — F11 e F12, BL:2116 |
| V3-ALIMENTACAO-VAZIA | AINDA VALE — F10 guardada, BL:2117 |
| V3-LAVRAR-ATRASO-CREDITO | AINDA VALE — F10 guardada, S/dia_pago.py:341-350 |
| V3-HE-NOTURNA-POR-PECA | FECHADO — F7, C/noturno.py:47-54,89-106 |
| V3-NOTURNO-RECORTE-LONGO | FECHADO — F7, C/noturno.py:24-34 |
| V3-BATERIA-DE-CASOS-PELA-REGRA-SALDO | AINDA VALE — F13, BL:1787 |
| O284 | AINDA VALE — parte B, consultas repetidas, BL:1793,3613 |
| GESTAO-HE-FATIA-2-LOTE-E-LIMITE | AINDA VALE — obra própria, BL:1468 |
| HE-OCORRENCIA-COMO-LINHA | AINDA VALE — obra própria, BL:1470 |
| LOTE-ATRASO-ADMITIDO | AINDA VALE — obra própria, BL:1483 |
| APOSENTA-ORACULO-1112-1645 | AINDA VALE — corte próprio, BL:2979 |

**18 ainda valem, oito fechados**, pelo critério acima.

## 4. Aviso do fim do bloco

- **Fatia 8 guardada:** produto **269/275**, testes **258/258**, pelo anexo x_4. Contra o aval disponível na cópia, de 222/190, excedeu os 15%. Autorização do teto ampliado [nao verificado]. Dois bloqueios: tolerância entre hipóteses e equivalência do abono. `BL:1785; app/docs/RELATO.md:32432`
- **Fatia 9:** zero construção, conforme dado fornecido. Tetos 175/124 e 75/66. Banco de horas excluído. `CT:5003`
- **Fatia 10 guardada:** produto **200/200**, testes **189/189**, dentro dos 15% sobre 174/165. Dois bloqueios: precisão aritmética e perda da conferência B11 do dia seguinte. `CT:5003; x_5` [nao verificado]
- **Item (4):** fora da 12x36, **54 pessoas, 117 semanas, 10.756 minutos legais**. Foram registrados 130 autorizados, 3.552 negados, 7.075 sem decisão e 1.011 semanas sem medida. As partes somam 10.757. Diferença de um minuto, apuração separada da 12x36 e desconto efetivo da HE diária [nao verificado]. `app/docs/RELATO.md:32363`
- **Contrato dos 17 lugares:** 14 tratados na rota candidata pelas F2, F4 e F5, com ressalva da F2B. Restam 334, 338 e 339 na F11. `C/dia_e_pares.py:36-54; C/cadastro.py:71-89; C/pontualidade.py:120-152; S/fechamento.py:167,654,1048-1098`

## 5. Pedido das fatias 11 e 12

- **F11:** compor fechamento por vínculo e atribuir períodos órfãos pela autoridade do dia. Estimativa do mapa, 240 linhas de produto e 150 de teste, duas voltas. Depende de 2, 4, 9 e 10. A 9 depende da 8. **A 11 não pode ser concluída com 8, 9 e 10 fora do ar.** `S/fechamento.py:167,654,1048-1098; x_1, §6.1`
- **F12:** completar DIFF por rubrica, ajustes mensais e provar fechamento, espelho, TXT e rescisão. Estimativa de 100/100, uma volta. Depende da 11. `app/ponto/management/commands/diff_calculador.py:111-154; x_1, §6.1`
- **Pedido ao Ronald:** aval para estudar ambas e construir em ordem após regularizar as dependências, inclusive a F2B antes da troca. `CT:5005-5010; BL:1785`
- Permanecem duas questões de lei expressamente reservadas no terceiro bloco, a média mensal da 12x36 e F9-11 anterior a 16/12. Os quatro bloqueios das fatias guardadas são de código ou prova. `CT:4997-4999; x_4; x_5`

Execução dos testes, integração dos patches e impacto efetivo em produção [nao verificado]. [nao verificado]

Perguntas de lei: 2

## 01/01 04:05 · sessao aa9518b00c64 · - · - · origem=Ronald (tmux)

Regras 23–25, 36–49 e 60–64 conferidas e enviadas ao agente principal, incluindo o corte vigente da regra 62, a incompatibilidade entre os patches guardados e a medida da fatia 9 registrada em `app/docs/RELATO.md:32363`. Nenhum arquivo alterado.

## 01/01 04:05 · sessao 9df4a1079880 · - · - · origem=Ronald (tmux)

- **Item (4):** 54 pessoas, 117 semanas, 10.756 minutos legais fora da 12x36. Destes, 130 autorizados, 3.552 negados e 7.075 sem decisão. Ficaram 1.011 semanas sem medida. A soma dos subtotais excede o total publicado em um minuto, cuja causa está [nao verificado]. `app/docs/RELATO.md:32363`.
- **Fatia 8:** 269/275 linhas de produto e 258/258 de teste, dois bloqueios (`x_4_leitura_da_8.md`, seção 6). Teto inicial 222/190 (`app/docs/BACKLOG.md:1785`).
- **Fatia 10:** 200/200 e 189/189, dois bloqueios (`x_5_leitura_da_10.md`, seção 5). Teto inicial 174/165 (`app/docs/CORTES.md:5003`).
- **Fatia 9:** nenhuma construção, conforme dado fornecido. Tetos 175/124 e 75/66. Banco de horas excluído (`app/docs/CORTES.md:5003`).
- **Fatias 11 e 12:** dependências do mapa §6.1 impedem concluir a 11 com 8, 9 e 10 guardadas ou ausentes. A 12 depende da 11. O aval ainda proíbe abri-las (`app/docs/CORTES.md:5005-5010`).

Regras 50–57 e 59 são **NÃO FAZ** nos três momentos. Regra 58 permanece **FAZ** pela lavratura compartilhada, cuja transferência independente depende da fatia 11 (`app/ponto/services/fechamento.py:1046-1098,1474,1540`). Fontes específicas das outras regras foram remetidas ao agente principal.

I17 está fechado pela substituição expressa do teto de 20 pela régua sindical ou 5/10 legais (`app/docs/CORTES.md:4637-4638`). O304 e O300 estão fechados na rota nova pelas fatias 5 e 4. Os dois defeitos específicos de recorte noturno foram tratados pela fatia 7 (`app/ponto/calculador/noturno.py:25-35,88-105`). Os demais detalhes e ressalvas dos abertos foram enviados ao agente principal.

Os dois patches compartilham bases e possuem interfaces incompatíveis na chamada de `noturno_dos_julgados`. Sua composição efetiva permanece [nao verificado].

## 01/01 04:04 · sessao d371921c1001 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: cabe em 110 linhas, com um cuidado obrigatório na troca ficha–GPS | proximo: brief da peca 2 | onde: app/templates/core/_drawer_generico.html:13-58

## 1. O que muda, de a) a e)

Executei os nove comandos solicitados. `x_1_aval.txt` não existe na cópia e os dois `git grep` falharam pela ausência de `.git`. Usei o aval registrado em `app/docs/CORTES.md:5016-5047` e completei as buscas com `rg -n` e `sed -n`.

O censo de `style=` confirmou **72 ocorrências** em `app/templates/colaboradores/partials/painel_colaborador.html:2-224`.

### a) Moldura

Hoje, a gaveta genérica tem 16 px de preenchimento no corpo. A presença do painel de ausência ativa três regras de exceção. [Template:4-9](app/templates/core/_drawer_generico.html#L4) e `app/static/css/hasner-ponto.css:413-419`.

Proposta para os três seletores da moldura:

```css
:has(> #drawer-geral-corpo > [data-aus-painel])
```

Passa a:

```css
:has(> #drawer-geral-corpo > :is([data-aus-painel],[data-colab-painel]))
```

O `abrirDrawer` decide pelo endereço, escreve o título e atribui a marca ao conteúdo vigente. A mesma regra entrega os cantos de 12 px e retira o preenchimento externo. Detalhamento na seção 2.

O orçamento inclui uma regra restrita à ficha para preservar a leitura do nome longo, aproveitando a regra da ausência, e cinco linhas de proteção da rolagem em janela pequena. `app/static/css/hasner-ponto.css:423-425,557`; `app/templates/colaboradores/partials/_cabecalho_drawer.html:25-27`.

**Entram 16 linhas propostas.**

| Arquivo | Linhas |
|---|---:|
| `app/templates/core/_drawer_generico.html` | 5 |
| `app/static/css/hasner-ponto.css` | 10 |
| `app/static/js/geo-colab-map.js` | 1 |

Se Ronald tiver devolvido a nova forma da ausência, esta letra inteira aguarda. A decisão posterior ao pouso está [nao verificado]. `app/docs/CORTES.md:5029`.

### b) Botões no alto

Hoje:

- O bloco de ações está dentro de `#aba-dados`, depois dos dados.
- São três colunas, com ícone acima da palavra, letra 10 e efeitos escritos individualmente.
- Reativar tem letra 11.

`app/templates/colaboradores/partials/painel_colaborador.html:145-179`.

Novo lugar:

```django
{% include 'colaboradores/partials/_cabecalho_drawer.html' ... %}
<div ...>
  <div class="colab-acoes">
    {# Perfil, Editar, Vincular, Reativar condicional #}
  </div>
  {% if retrato_linha %}{% include 'folha/_retrato_o_que_fazer.html' %}{% endif %}
  <!-- Abas -->
```

A chamada atual de cada ação permanece. Por exemplo, Perfil:

```django
<a href="javascript:void(0)"
   onclick="irComRetorno('{% url 'colaboradores:detalhe' colab.pk %}')"
   class="hx-btn">
```

Para a conta, as três propriedades do link acima podem ocupar a mesma linha, como o início do link atual. O desenho reaproveita `.hx-btn`, que já entrega alinhamento horizontal, espaçamento, borda, sombra e hover. A regra local ajusta a letra de 12,5 para os 12 px pedidos, usando `--hx-fs-sm`. `app/static/css/hasner-ponto.css:14,352-377`.

**Entram 13 linhas propostas**, sendo 10 no painel e 3 no CSS. A movimentação das linhas idênticas dos botões tem custo zero. Saem os seis atributos `style=` do bloco e os nove manipuladores de mouse usados exclusivamente no desenho dos três links. `app/templates/colaboradores/partials/painel_colaborador.html:146-175`.

### c) Um quadro branco

Hoje:

| Campo | Trecho |
|---|---|
| Empresa | Fundo cinza, rótulo acima do valor, linhas 53-56 |
| Posto | Fundo amarelo, faixa esquerda, linhas 57-65 |
| Praça | Fundo azul, faixa esquerda, linhas 66-69 |
| Escala | Fundo verde, faixa esquerda, linhas 70-78 | [nao verificado]
| Admissão e Situação | Duas caixas cinza lado a lado, linhas 79-93 |
| Status APP | Fundo azul e faixa esquerda, linhas 98-142 |

Fonte de todas as linhas da tabela: `app/templates/colaboradores/partials/painel_colaborador.html`.

Novo padrão de marcação, aplicado aos sete campos: [nao verificado]

```django
<div class="colab-dados">
  <div class="colab-linha">
    <span>Empresa</span>
    <span>{{ colab.empresa }}</span>
  </div>
  <div class="colab-linha">
    <span>Posto</span>
    <div>
      {# Condições e valores atuais de posto e revisar #}
    </div>
  </div>
  ...
</div>
```

O Status APP conserva as suas quatro informações internas. A senha inicial permanece depois de Situação e antes de Status APP. As condições Django e a ordem atual são preservadas. `app/templates/colaboradores/partials/painel_colaborador.html:59-137`.

O CSS precisa de um quadro, uma regra de linha rótulo–valor, tratamento de valor longo, rolagem, cinco cores específicas e ajustes para Status APP. Há espaço para 17 linhas de regras. As classes existentes `.hx-pilula-pequena`, `.badge-ok` e `.badge-warn` poupam a repetição de medidas e de algumas cores. `app/static/css/hasner-ponto.css:514-530`.

**Entram 66 linhas propostas**, 49 no painel e 17 no CSS.

### d) Símbolos

| Hoje | Novo | Onde |
|---|---|---|
| `⚠` | `#icon-warning` | Painel:95 |
| `✓` do Login | `#icon-check` | Painel:107 |
| `✓` de Onboarding | `#icon-check` | Painel:117 |
| `✓` de PWA/App | `#icon-check` | Painel:127 |

`app/templates/colaboradores/partials/painel_colaborador.html:95-127`; símbolos em `app/templates/includes/icons.html:3-7,210-212`.

Exemplo:

```html
<svg width="12" height="12" aria-hidden="true"><title>Concluído</title><use href="#icon-check"/></svg>
```

**Entram 4 linhas propostas**, incluindo as linhas que já recebem a classe da marca. A cor é herdada por `currentColor`. `app/docs/LEIS-UI.md:121-139`.

### e) Partes preservadas

Zero linhas de produto para o cabeçalho comum, o bloco O que fazer e o conteúdo das três outras abas.

`app/templates/colaboradores/partials/_cabecalho_drawer.html:17-50`; `app/templates/colaboradores/partials/painel_colaborador.html:26,181-225`.

### Conta do produto

| Letra | Painel | Drawer | CSS | GPS | Total |
|---|---:|---:|---:|---:|---:|
| a | 0 | 5 | 10 | 1 | 16 |
| b | 10 | 0 | 3 | 0 | 13 |
| c | 49 | 0 | 17 | 0 | 66 |
| d | 4 | 0 | 0 | 0 | 4 |
| e | 0 | 0 | 0 | 0 | 0 |
| **Total** | **63** | **5** | **30** | **1** | **99** |

Margem de 11 linhas sobre o teto. É uma conta de proposta, com linhas alteradas debitadas como novas e linhas movidas idênticas excluídas. Diff construído e medido [nao verificado]. Base do orçamento em `app/templates/colaboradores/partials/painel_colaborador.html:2-179` e `app/static/css/hasner-ponto.css:352-430,514-530`.

**Saem 52 dos 72 estilos escritos à mão.** São 46 no conteúdo de Dados e seis nas ações. Restam 20 ocorrências no painel. `app/templates/colaboradores/partials/painel_colaborador.html:51-179`.

## 2. A moldura num lugar só

A rota da ficha é `/colaboradores/<int:cid>/painel/`. `app/config/urls.py:28`; `app/colaboradores/urls.py:58`.

### Classificação proposta

Dentro de `abrirDrawer`, substituir a atribuição da linha 15 por:

```javascript
var ficha = /^\/colaboradores\/\d+\/painel\/(?:[?#]|$)/.test(url || '');
window.aberturaDrawerComMoldura = ficha || /\/ponto\/ausencias\/\d+\/painel\/(?:[?#]|$)/.test(url || '');
```

Na linha 20:

```javascript
document.getElementById('drawer-geral-titulo').textContent =
  ficha ? 'Colaborador' : titulo || 'Detalhe';
```

Na construção efetiva, manter essa atribuição em uma linha, como hoje. Após obter `corpo`, retirar a marca de ficha anterior. Após a guarda de abertura aposentada e a inserção do HTML, adicionar:

```javascript
if (ficha && corpo.firstElementChild) corpo.firstElementChild.setAttribute('data-colab-painel', '');
```

Isso dá cinco linhas de alteração no JavaScript genérico, contando a retirada da marca anterior. O marcador pertence ao filho do corpo, como no modelo da ausência. Desaparece na substituição do conteúdo. `app/templates/core/_drawer_generico.html:13-42`.

A expressão reconhece os endereços relativos usados por todas as portas identificadas, incluindo query de competência ou retorno. Também exclui `/colaboradores/vincular/<cid>/painel/` e `/colaboradores/postos/<pid>/painel/`. `app/colaboradores/urls.py:22,50,58`.

### Todas as portas identificadas

| Origem | Endereço | Título que passa hoje | Passa por `abrirDrawer` |
|---|---|---|---|
| Lista | `/colaboradores/<cid>/painel/` + eventual envelope de retorno | Nome | Sim, via `abrirPainelColab` |
| Postos | Mesmo | Nome do botão `data-nome` | Sim, via helper |
| Gestão de campo, pelo Posto | Mesmo | Nome | Sim, via helper |
| Folha, Retrato | Mesmo + `?mes=&ano=` | Nome | Sim, direto |
| Folha, Raio-X do Retrato | Mesmo + `?mes=&ano=` | Nome | Sim, direto |
| Folha, Gestão, lista | Mesmo + `?mes=&ano=` e eventual `&app=1` | Nome | Sim, direto |
| Folha, Gestão, colunas | Mesmo + competência e eventual `&app=1` | Nome | Sim, direto |
| Benefícios, duas lentes | `/colaboradores/<cid>/painel/` | `Colaborador — nome` | Sim, direto |

Referências:

- `app/templates/colaboradores/partials/_lista_tabela.html:16-21`.
- `app/templates/colaboradores/partials/painel_posto.html:61`; `app/templates/core/painel_campo.html:23`.
- `app/templates/folha/_retrato_lista.html:60-62`.
- `app/templates/folha/_retrato_raiox.html:68-71`.
- `app/templates/folha/_gestao_lista.html:36`; `app/templates/folha/_gestao_colunas.html:18`.
- `app/templates/colaboradores/beneficios_lista.html:84-86`; `app/templates/colaboradores/_tabela_beneficios.html:24,37`.
- `app/templates/core/_drawer_generico.html:4,125-144`.

Há também um ramo legado do helper, condicionado à existência de `#col-painel`, que faz `fetch` diretamente. Não encontrei hospedeiro ativo correspondente. `app/templates/core/_drawer_generico.html:135-143`; `app/docs/BACKLOG.md:3115`.

### O que acontece com a peça 1

O `data-nome` continua disponível na linha. Seu uso para definir o título perde efeito nesta ficha, porque a decisão final passa a ser de `abrirDrawer`. Preservar a chamada e o atributo evita desfazer parte da peça 1 desnecessariamente. `app/templates/colaboradores/partials/_lista_tabela.html:16-21`; `app/templates/core/_drawer_generico.html:134,144`.

O teste que cobra o nome no título é `app/colaboradores/tests/test_lista_no_modelo.py:26`. A expectativa vira `Colaborador`. As linhas 24-25 continuam cobrando nome escapado, nome no corpo e identidade da pessoa.

## 3. A gaveta seguinte na mesma página

**GPS é o caso especial.** A troca comum já possui proteção contra respostas atrasadas. O GPS escreve diretamente no DOM. `app/templates/core/_drawer_generico.html:14-18,28-36,49-58`; `app/static/js/geo-colab-map.js:33-51`.

| Sequência | Resultado exigido |
|---|---|
| Ficha → GPS | Título GPS, 600 px, 16 px de preenchimento, cantos anteriores |
| Ficha → Ausência | Título Ausência e moldura própria da ausência |
| Ficha → Conversa | Título recebido da conversa e moldura anterior |
| Ficha → Raio-X | Título Raio-X e moldura anterior |
| Qualquer dessas → Ficha | Título Colaborador e moldura nova |

Esses destinos usam `app/static/js/geo-colab-map.js:33-51`, `app/templates/ponto/ausencias.html:206`, `app/templates/folha/_retrato_o_que_fazer.html:78` e `app/templates/folha/_retrato_barra.html:75`.

A marca no primeiro filho permite recuperar a moldura automaticamente quando o corpo recebe outro HTML. Fechar também desativa a condição CSS pelo backdrop. `app/static/css/hasner-ponto.css:413-419`; `app/templates/core/_drawer_generico.html:96-102`.

**Defeito já identificável hoje:** uma resposta tardia da ficha pode cobrir o GPS, porque este só invalida a abertura pendente de uma ausência.

A linha atual:

```javascript
if (window.aberturaDrawerDeAusencia) numeroAberturaDrawer++;
```

Passa a:

```javascript
if (window.aberturaDrawerComMoldura) numeroAberturaDrawer++;
```

`app/static/js/geo-colab-map.js:35`.

O mecanismo de contagem continua o mesmo. A proteção passa a acompanhar as duas gavetas com moldura especial. Na ordem contrária, a ficha chega pelo `abrirDrawer` e substitui o conteúdo GPS. `app/templates/core/_drawer_generico.html:14-36`.

Há outros escritores diretos do corpo em páginas de Chamados. A busca não identificou uma porta real desta ficha nessas páginas. Registrar para a fila. `app/templates/chamados/fio_colaborador.html:307-318`; `app/templates/chamados/painel_gestao.html:463-469,548-559`; `app/templates/chamados/partials/_meus_arquivados.html:57-63`.

## 4. Os botões

| Botão | Endereço e método hoje | Confirmação | Volta | Direito no servidor |
|---|---|---|---|---|
| Perfil | GET `/colaboradores/<cid>/detalhe/` | Nenhuma | `irComRetorno` | `ver_cadastro` |
| Editar | GET `/colaboradores/<cid>/editar/`, formulário de destino aceita POST | Nenhuma para abrir | `irComRetorno` | `editar_cadastro` |
| Vincular | GET `/colaboradores/vincular/?q=<nome urlencode>` | Nenhuma para abrir | `irComRetorno` | `editar_cadastro` |
| Reativar | POST `/colaboradores/<cid>/reativar/` com CSRF | Confirmação existente | Redirecionamento para Editar | `editar_cadastro` |

Fontes: `app/templates/colaboradores/partials/painel_colaborador.html:147-177`; `app/colaboradores/urls.py:19,33,60,63`; `app/colaboradores/views.py:93-97,557-568,1503-1508,1706-1726`.

Os três primeiros continuam acrescentando `next` com o caminho e a query da página de origem. `app/templates/core/_drawer_generico.html:119-123`.

Reativar conserva literalmente:

> Reativar {{ colab.nome }}? Volta ao posto/empresa anteriores; a escala precisa ser revinculada.

O `hxConfirmSubmit` só envia o formulário depois da confirmação. Reativar conserva a proteção da conta e a condição `colab|esta_desligado`. `app/templates/core/_dialogo.html:237-255`; `app/templates/colaboradores/partials/painel_colaborador.html:163-169`; `app/colaboradores/views.py:1706-1726`.

A nova ordem visual é Perfil, Editar, Vincular, Reativar quando aplicável. Os símbolos podem ser reutilizados do sprite da casa:

- Perfil, `icon-user`.
- Editar, `icon-edit`.
- Vincular, `icon-pin`.
- Reativar, `icon-refresh`.

`app/templates/includes/icons.html:24,42,166,176`.

Os quatro botões ficam fora de `#aba-dados` e dos outros três corpos. O trocador de abas atua exclusivamente nos IDs dos corpos e dos botões de aba. O que fazer fica imediatamente abaixo das ações e acima das abas. `app/templates/core/_drawer_generico.html:154-178`; `app/templates/colaboradores/partials/painel_colaborador.html:9-45`.

**Achado preexistente:** Editar, Vincular e Reativar são renderizados sem a guarda visual de `editar_cadastro`, embora o servidor aplique o direito. Isso merece registro à luz da L4. A intervenção autorizada preserva as condições e os direitos atuais. `app/docs/LEIS-UI.md:39-54`; `app/templates/colaboradores/partials/painel_colaborador.html:155-177`; `app/docs/CORTES.md:5034-5042`.

## 5. As marcas

Cores de fundo e texto a preservar:

| Marca | Fundo | Texto | Fonte da condição |
|---|---|---|---|
| revisar | `#fce7f3` | `#9d174d` | `colab.posto.revisar` |
| A definir, posto | `#fef3c7` | `#92400e` | Sem posto |
| A definir, escala | `#fef3c7` | `#92400e` | Sem escala ativa |
| Ativo | `#dcfce7` | `#166534` | `situacao_exibida` |
| Afastado | `#fef3c7` | `#92400e` | `situacao_exibida` |
| Férias | `#dbeafe` | `#1d4ed8` | `situacao_exibida` |
| Desligado | `#fee2e2` | `#991b1b` | `situacao_exibida` |
| Senha inicial | `#fef9c3` | `#854d0e` | `deve_trocar_senha` |
| Login existente | `#dcfce7` | `#166534` | `colab_user` |
| Sem login | `#fee2e2` | `#991b1b` | Ausência de `colab_user` |
| Onboarding concluído | `#dcfce7` | `#166534` | `onboarding_completo` |
| Onboarding pendente | `#fef3c7` | `#92400e` | Mesmo campo |
| PWA instalado | `#dcfce7` | `#166534` | `push_sub` | [nao verificado]
| PWA não instalado | `#fee2e2` | `#991b1b` | Ausência de `push_sub` | [nao verificado]
| Último acesso | Branco | `#0078d4` | `colab_user.last_login` |

Fonte: `app/templates/colaboradores/partials/painel_colaborador.html:61-137`. O último acesso perde o fundo azul de sua caixa externa, conforme item c.

Quatro verdes aceitam `.badge-ok` e a senha aceita `.badge-warn`. Os vermelhos atuais precisam preservar `#991b1b`, pois `.badge-danger` usa `#b91c1c`. A marca amarela A definir também tem outra combinação de cores diferente da `.badge-warn`. `app/static/css/hasner-ponto.css:518-530`.

O rosa de revisar fica. A ordem para torná-lo amarelo valeu para a marca da lista, na peça 1. `app/docs/CORTES.md:5025,5031`.

**Marcas que ficam intocadas:**

- Situação no cabeçalho comum, com as próprias cores verde, amarela ou cinza. `app/templates/colaboradores/partials/_cabecalho_drawer.html:43`.
- As marcas de `rotulo_escala`, incluindo ciclo azul, pausa amarela, intervalo roxo e os demais rótulos do filtro. `app/templates/colaboradores/partials/painel_colaborador.html:73`; `app/core/templatetags/hasner_filters.py:123-195`.
- Contador da aba Mensagens e a marca de pendência do bloco No app dele agora. `app/templates/colaboradores/partials/painel_colaborador.html:40,195-196`.
- As marcas do bloco O que fazer. `app/docs/CORTES.md:5033`.

**Achado preexistente:** a view da ficha não entrega explicitamente `colab_user` e `push_sub` em seu contexto. O template tem os dois ramos. Preservá-los e renderizá-los em teste com contexto explícito, sem adicionar consultas nesta peça. O resultado servido em produção está [nao verificado]. `app/colaboradores/views.py:1232-1253`.

## 6. As provas

### Cobranças existentes que mudam

| Teste | Linha | Alteração | [nao verificado]
|---|---:|---|
| `app/colaboradores/tests/test_lista_no_modelo.py` | 26 | Título Colaborador, preservando abertura única |
| `app/ponto/tests/test_smoke_gaveta_ausencia.py` | 107 | Título novo da ficha |
| Mesmo teste | 108 | A ficha agora recebe a moldura nova | [nao verificado]
| `app/core/tests/test_smoke_drawer_resposta_atrasada.py` | 167 | `tituloB` passa a Colaborador |
| `app/folha/tests/test_smoke_gestao_folha.py` | 481 | Título novo |
| Mesmo teste | 888 | Título esperado no resultado | [nao verificado]

Preservar as cobranças de identidade do colaborador em `app/colaboradores/tests/test_lista_no_modelo.py:24-25` e `app/core/tests/test_smoke_drawer_resposta_atrasada.py:168`.

A cobrança da aparência anterior do GPS permanece em `app/ponto/tests/test_smoke_gaveta_ausencia.py:98-99`.

### Outros leitores a manter verdes

| Leitor | Conferência |
|---|---|
| `app/colaboradores/tests/test_retrato_no_drawer.py:169-201,273-318` | Presença condicional do bloco Folha, duas cascas e bloco fora das abas |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:60-72,124-139` | Conteúdo de Mensagens, rota e chamada do helper |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:194-209` | Drawer e URL nas duas cascas |
| `app/colaboradores/tests/test_selo_situacao_e_lampada.py:124-130` | Situação proveniente do juiz |
| `app/colaboradores/tests/test_volta_calendario_drawer.py:22-76` | Reabertura do Espelho e três argumentos do helper |
| `app/core/tests/test_selo_volta_ao_contexto.py:632-636` | Envelope do calendário |
| `app/chamados/tests/test_e3_r3_c14_sem_banco.py:75-86` | IDs e hospedeiro do calendário |
| `app/ponto/tests/test_drawer_ausencia_no_molde.py:79-113,194-204` | Cabeçalho comum, abas e guarda de classes da ausência |
| `app/holerite/tests/test_selo_previa_lote.py:43-51,109-117` | Processamento HTMX após inserir o conteúdo |
| `app/core/tests/test_smoke_gaveta_do_posto.py:318-330` | Troca de Posto para a ficha durante consulta pendente |
| `app/core/tests/test_pilula_uma_medida.py:61-66` | Regra comum das medidas das pílulas |

A preservação desses leitores é uma obrigação de construção. Execução verde [nao verificado]. [nao verificado]

### Prova nova proposta

Arquivo `app/colaboradores/tests/test_ficha_no_modelo.py` [nao verificado].

Reaproveitar **`chamados.tests.test_resolver.Cena`**, o relógio e a preparação dos 60 colaboradores da peça 1. Usar `NavegadorComPortas`, `sonda_resolver` e os gestos reais de mouse e teclado por CDP. `app/chamados/tests/test_resolver.py:35-64`; `app/colaboradores/tests/test_lista_no_modelo.py:7-26,60-87`.

| Bloco da prova | Orçamento |
|---|---:|
| Cena, imports e dados de teste | 24 l

[truncado em 20000 de 29927 caracteres]

_2784 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
