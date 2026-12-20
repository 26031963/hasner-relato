# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 14:44** · publicado em **20/12/2026 14:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 14:44 · sessao 191e54ca8a78 · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: RED concorrente pela porta do emissor e pela reavaliacao existente | onde: app/chamados/services/disputa_emissao.py:743

**DECIDIDO PELA LEI L-001, L-002 e L-123: redesenhar a prevenção na origem.** A primeira fatia deve recuperar a autoridade histórica do pareamento e impedir que a emissão aproveite uma denúncia cuja entrada já foi fechada. O bloqueio restante é a garantia concorrente desse resultado, particularmente para perguntas sem célula. `app/docs/LEIS.md:59-60,146`, `app/docs/BACKLOG.md:3448`, `app/ponto/registro_batida.py:222-229`.

A obra permanece justificada pelos 26 colaboradores e 43 perguntas registrados em 17/12. O impacto atualizado está [nao verificado]. `app/docs/BACKLOG.md:3448`.

## 1. MAPA — por onde nasce a cobrança

| Porta | Pareador ou autoridade que consulta hoje | Achado |
|---|---|---|
| Detector compartilhado | `batidas_apuraveis` seguido de `parear_turnos` sem alimentação histórica dos marcos. | Fonte direta da divergência geométrica. `app/ponto/utils_turno_orfao.py:19-42` |
| Detector de anomalias | Consome o helper anterior, aplica bloqueio e justificativa pendente, escolhe entrada e monta contexto com PKs. | Transforma a divergência em `orfao_14h`. `app/chamados/detector_anomalias.py:29-53` |
| Duas APIs de batida | Consultam o detector antes do registro. Também possuem ramos específicos de S sem E e E precedida de turno aberto, consultando `turno_aberto_de` e o classificador legal. | A premissa pode envelhecer inclusive durante o registro da própria batida da requisição. `app/api/views.py:439-440,608-650,735-760`, `app/api/views_core.py:423-424,597-639,725-749` |
| Emissor principal | Consome motivos e contexto recebidos, agrega a disputa e chama `gerar_perguntas_disputa`. | Deduplica a identidade, mas o caminho não confirma que o PK denunciado continua aberto. `app/chamados/services/disputa_emissao.py:743-783,358-477` |
| Emissão pelos demais dias pendentes | `perguntar_entradas_pendentes` recolhe PKs do contexto persistido, obtém o dia pelo juiz e consulta `classificar_falta`. | Uma segunda via de emissão pode aproveitar denúncia anterior. `app/chamados/services/disputa_emissao.py:261-308` |
| Web de batida | Pareador cru alimentado com os marcos do vínculo de hoje para julgar todo o histórico. | Produz lista de entradas abertas, bloqueio indicativo e chamado `entrada_bloqueada_turno_aberto`. `app/ponto/services/triagem_batida.py:129-204`, `app/ponto/views.py:294-333` |
| Repasse de chamados órfãos | Mapa de categoria para motivo, classificador do dia e guarda específica de par noturno. | Converte chamados de turno aberto, batida ausente e outras categorias em perguntas. `app/chamados/models.py:4624-4640`, `app/chamados/services/disputa_emissao.py:786-812,850-951` |
| Fábrica da célula | Motivos da ata e identidade do fato. | Pode emitir legitimamente `orfao_14h` com contexto contendo somente o dia. `app/chamados/services/fabrica_da_celula.py:139-176` |
| Declaração textual | Instância de marco e motivo, passando pela porta `PerguntaDisputa.abrir`. | Outro produtor legítimo da família MARCO. `app/chamados/services/declaracao_texto.py:45,403,709` |

O ramo web de saída sem entrada já utiliza `turno_aberto_de` e emite o motivo canônico `saida_sem_entrada`. As APIs ainda utilizam também `orfao_14h` como motivo guarda-chuva dessa ocorrência. Essa distinção precisa ser preservada na cura. `app/ponto/services/triagem_batida.py:643-672,739-754`, `app/api/views.py:608-632`.

### Autoridade histórica existente

A porta que responde pela geometria necessária à obra é:

`turnos_do_colab(colaborador, None, None, ate=agora)`

Ela julga o histórico apurável, carregando células, vínculos e DNA históricos. Cada turno traz sua geometria e seu dia. O parâmetro `ate` delimita o instante da consulta. `app/ponto/turnos.py:1864-1880,3140-3246`.

As autoridades complementares já existem.

- Universo de batidas apuráveis, excluindo retratadas — `app/ponto/turnos.py:2992-3021`.
- Dia do turno de determinada batida — `app/ponto/turnos.py:3070-3094`.
- Classificação do marco faltante — `app/escala/servico_jornada.py:280-492`.
- Lâmpada do marco da célula — `app/chamados/juizes.py:996-1043`.
- Identidade da pergunta datada — `app/chamados/models.py:3424-3437`.

## 2. NÚCLEO PREVENTIVO

### Menor conjunto de mudanças

| Sítio | Contrato da mudança |
|---|---|
| `app/ponto/utils_turno_orfao.py:19-42` | Consultar as entradas abertas pela autoridade histórica. Preservar os filtros temporais e de regularização existentes. |
| `app/chamados/detector_anomalias.py:29-53` | Derivar a denúncia e seu dia das entradas efetivamente abertas pelo juiz. |
| `app/chamados/services/disputa_emissao.py:743-757` | Sob a guarda existente da emissão, conferir a premissa particular antes de agregar motivos e criar a disputa. |
| `app/chamados/services/disputa_emissao.py:261-308,769-783` | Alimentar as duas vias de nascimento com a evidência válida do ato corrente. O envelope transitório já existe em `:310-326`. |
| `app/api/views.py:756-760,803-814` e `app/api/views_core.py:745-749,793-803` | Fazer a resposta e os avisos refletirem os motivos efetivamente admitidos pela emissão. |
| `app/ponto/services/triagem_batida.py:129-204` | Migrar a derivação histórica da web à mesma autoridade, abrangendo o chamado produzido em `app/ponto/views.py:294-333`. |

O contexto corrente já fornece os PKs de `entradas_pendentes` e, no ramo de entrada consecutiva, `entrada_id`. Esses elementos permitem verificar a denúncia antes do nascimento. A fábrica da célula e os restantes produtores de marco mantêm suas autoridades próprias. `app/chamados/detector_anomalias.py:34-53`, `app/api/views.py:640-650`, `app/chamados/services/fabrica_da_celula.py:139-176`.

### O contraexemplo concorrente permanece

A intercalação possível na main é:

1. Emissor toma Colaborador e lê a entrada A aberta. `app/chamados/services/disputa_emissao.py:704-715,743-757`.
2. Outra conexão insere e confirma a saída de A. O INSERT da batida pode avançar sem aquela trava de Colaborador. `app/ponto/registro_batida.py:222-229`.
3. Emissor retoma sua execução e cria a pergunta a partir da informação anterior. `app/chamados/services/disputa_emissao.py:769-783`.

Uma releitura imediatamente anterior a `PerguntaDisputa.abrir` reduz essa janela. A confirmação da saída ainda pode ocorrer depois da última leitura. `app/chamados/services/disputa_emissao.py:459-477`, `app/ponto/registro_batida.py:222-229`.

**Não está demonstrado um fechamento estrito dessa corrida na origem que preserve a batida de chão.** A lei exige que a batida siga disponível em runtime. `CLAUDE.md:118-121`.

### Porta existente para a reavaliação

A saída dispara `_reconciliador_post_save_batida`, depois da recomposição do núcleo e do julgamento do cartório. A função chama `reconciliar_chamados_colab`. `app/ponto/signals.py:245-257`.

Esse caminho já utiliza:

- Absolvição de perguntas pela célula. `app/chamados/reconciliador.py:680-788`.
- Reatamento de perguntas órfãs. `app/chamados/reconciliador.py:1975-2091`.
- Retratação de chamados com premissa morta. `app/chamados/reconciliador.py:1848-1923`.
- Encerramento de perguntas órfãs pela lâmpada no evento da célula. `app/chamados/reconciliador.py:1372-1500`.

**A cobertura concorrente integral ainda falta.** A absolvição realiza uma consulta de existência antes de tomar Colaborador. Uma pergunta ainda invisível pode escapar dessa passada. O sinal da batida também pode executar antes de a transação emissora confirmar. `app/chamados/reconciliador.py:726-738`, `app/ponto/signals.py:245-257`.

O menor caminho pós-fato a conferir é a reavaliação pela porta existente após a confirmação dos atos relevantes, aproveitando a forma pós-commit já usada pelo fechamento por evento. A prova precisa demonstrar que o último ato confirmado consegue alcançar a pergunta. `app/ponto/registro_batida.py:230-241,267-277`.

Para perguntas sem célula, permanece a limitação da autoridade descrita no próximo item. A solução concorrente completa por essa composição está [nao verificado].

## 3. PASSIVO — tratamento por grupo

| Grupo | Porta existente e destino |
|---|---|
| Com célula, lâmpada acesa, sem resposta, viva pelo C6 e dia encerrado | `encerrar_orfas_pela_lampada`. Releitura, carimbo, trilha e eventual fechamento da disputa pela porta existente. `app/chamados/reconciliador.py:1372-1500` |
| Com célula, elegível à absolvição | `retratar_perguntas_absolvidas_por_celula`, com suas guardas. `app/chamados/reconciliador.py:680-788` |
| Com célula, dia ainda em curso ou veredito inconclusivo | Aguarda julgamento segundo o teto temporal existente. O vigia permite localizar o saldo. `app/chamados/reconciliador.py:1395-1418,1515-1531` |
| Sem célula, com destino histórico inequivocamente identificável | Porta de reatamento e julgamento do fato. `app/chamados/reconciliador.py:1975-2091` |
| Sem célula, já considerada morta pelo C6 | Pode alcançar a via `lavrar_sem_turno_aberto`, respeitadas as guardas. `app/chamados/reconciliador.py:343-418` |
| Sem célula, viva, sem destino e sem associação individual demonstrada | Lista nominal ao DP. A lâmpada devolve `None` e a via sem turno aberto exige morte pelo C6. `app/chamados/juizes.py:1004-1033,1646-1679`, `app/chamados/reconciliador.py:343-418` |

O caso do pai `gps_mock` sem célula e sem chamado-destino continua especialmente importante. A identidade da pergunta MARCO é por motivo e dia, e o campo `batida_origem` tem contrato da família BATIDA. A existência de associação individual para todo esse passivo está [nao verificado]. `app/chamados/catalogo/motivos.py:34`, `app/chamados/models.py:3038-3045,3424-3437`.

### A retirada automática é necessária?

**A retirada automática geral pode sair do escopo da obra.** O PRONTO registrado é o emissor ler o pareador e o par deixar de gerar pergunta. A ENTRADA-DE-OBRA item 3 e a MENOS-E-MAIS permitem a composição de prevenção na origem, porta existente para os casos elegíveis e lista ao DP para o saldo. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:175-181,233-238`, `app/docs/LEIS.md:124,147`.

A quantidade das 43 perguntas que cada porta efetivamente resolve está [nao verificado]. Também permanece [nao verificado] se o vigia atual sozinho permitiria esgotar todo o passivo com célula.

O passivo anterior e a corrida das **novas emissões** exigem provas distintas. A lista ao DP trata o primeiro. A segunda integra o PRONTO preventivo. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:163-168`.

## 4. ORDEM DE TRAVA NA FOLGA — bloqueio C

**Confirmado por leitura na main.** A inversão existe independentemente da retratação introduzida na or8. `app/chamados/services/validacao.py:756-760`, `app/ponto/services/fechamento.py:2311-2329`, `app/ponto/portas/celula.py:267-279`.

Intercalação completa, para o mesmo colaborador e empresa, com cobrança viva alcançada pela regeneração:

| Passo | A — declaração de folga | B — evento de batida |
|---|---|---|
| 1 | `validar_pergunta` abre o ato e toma Colaborador por `travar_o_ato_do_plantio`. | |
| 2 | Mantém Colaborador. | Registra a batida e agenda fechamento com `serializar=True`. |
| 3 | | `_colaborador_do_evento_travado` toma Empresa e espera Colaborador. |
| 4 | Aceita a folga, escreve sua foto e chama a regeneração. | Mantém Empresa enquanto espera. |
| 5 | A regeneração encontra cobrança viva e solicita Empresa. | Continua esperando Colaborador. |

Referências da sequência:

- Passo 1 — `app/chamados/services/validacao.py:756-760`, `app/chamados/services/materializacao.py:2347-2356`.
- Passo 2 — `app/ponto/registro_batida.py:222-229,267-277`.
- Passo 3 — `app/ponto/services/fechamento.py:2243-2258,2311-2329`.
- Passo 4 — `app/chamados/services/validacao.py:589-597,799-800`, `app/ponto/services/declarar_dia.py:188-209`, `app/escala/folgas.py:353-359`.
- Passo 5 — `app/escala/folgas.py:307-311`, `app/ponto/portas/celula.py:267-279`.

As duas travas são `SELECT FOR NO KEY UPDATE`. Forma-se o ciclo Colaborador → Empresa e Empresa → Colaborador. `app/chamados/models.py:3300-3305`, `app/folha/export.py:599-619`.

A declaração direta também pode tomar Colaborador antes de alcançar a regeneração. `app/ponto/services/declarar_dia.py:188-193`.

### Destino

**Achado estrutural independente do recorte preventivo.** Deve passar pela ENTRADA-DE-OBRA e pela dona da ordem global de travas. Há uma obra registrada `MAPA-TRAVAS`, embora a inclusão desse ciclo específico no seu escopo esteja [nao verificado]. `CLAUDE.md:159-173,233-238`, `app/docs/BACKLOG.md:2215`.

A necessidade de corrigir C dentro da BUG-ORFAO-COM-PAR retornaria caso seu redesenho introduzisse um novo ato participante do ciclo. `CLAUDE.md:163-168`.

Deadlock ocorrido em produção, quantidade de colaboradores e incidência de folgas nessa composição estão [nao verificado].

## 5. CENSO DE ESCRITORES E LEITORES

### Escritores e produtores

A porta de nascimento de pergunta datada é `PerguntaDisputa.abrir`, que passa por `_sob_contrato` e `_nascer`. A identidade e o dedup são responsabilidade dessa porta. `app/chamados/models.py:3424-3488`.

| Família de produtores | Sítios |
|---|---|
| Detector e API | `app/chamados/detector_anomalias.py:29-53`, `app/api/views.py:627-650,757`, `app/api/views_core.py:616-639,746` |
| Emissão principal e multipendentes | `app/chamados/services/disputa_emissao.py:261-308,310-477,720-783,1434` |
| Repasse e âncora | `app/chamados/services/disputa_emissao.py:850-951,1148-1258`, `app/chamados/services/acoes_disputa.py:229`, `app/chamados/services/pergunta_no_app.py:289`, `app/chamados/services/cobrar_dia.py:49` |
| Fábrica, cartório e declaração | `app/chamados/services/fabrica_da_celula.py:139-176`, `app/ponto/services/cartorio.py:850`, `app/chamados/services/declaracao_texto.py:45,403,709` |
| Classificação de motivos | `app/escala/servico_jornada.py:468-492`, `app/ponto/marcos.py:81,97`, `app/chamados/models.py:4624-4640` |
| Varreduras e repasses | `app/ponto/management/commands/processar_alertas_turno.py:375-385`, `app/ponto/management/commands/detectar_ausencias.py:808-830`, `app/ponto/management/commands/processar_alertas_avancados.py:182-192` |
| Emissão retroativa de chamados de turno | `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:68-88,152-180` |

A reabertura administrativa também oferece `orfao_14h` como opção explícita. O encadeamento integral dessa opção até seus escritores está [nao verificado]. `app/templates/chamados/partials/modal_fio.html:431-438`.

### Leitores

| Família | Sítios |
|---|---|
| Catálogo, texto, premissa e identidade | `app/chamados/catalogo/motivos.py:34`, `app/chamados/catalogo/perguntas.py:48`, `app/chamados/catalogo/premissa.py:50-51`, `app/chamados/models.py:4617-4660` |
| Completude, materialização e lâmpada | `app/chamados/juizes.py:438,758,848,998`, `app/chamados/services/materializacao.py:722,2215` |
| Vitalidade, costura e encerramento | `app/chamados/reconciliador.py:335,998-1013,1352-1362,1975-2091`, `app/chamados/signals.py:373` |
| Grade e auditoria | `app/ponto/management/commands/reconciliar_grade.py:375`, `app/chamados/management/commands/auditar_disputas.py:50`, `app/chamados/management/commands/reconciliar_chamados.py:20`, `app/ponto/management/commands/reconciliar_perguntas_orfas.py:21` |
| Migração histórica | `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:54,169-170` |
| Apresentação | `app/chamados/services/verbos.py:69`, `app/colaboradores/services/drawer.py:122`, `app/chamados/templatetags/chamados_extras.py:7-8`, `app/templates/chamados/partials/_card_atendimento.html:274-302`, `app/api/views.py:45`, `app/api/views_core.py:42` |

O inventário textual do motivo e os principais encadeamentos foram conferidos. O fechamento semântico de todos os consumidores indiretos de famílias, mapas e reabertura está [nao verificado].

### Os três escritores de contexto de x_1 A

| Escritor | Chamador real na main |
|---|---|
| `anotar_contexto` — `app/chamados/models.py:2577` | Escalonamento N3 e correção web. `app/ponto/management/commands/escalonar_chamados_supervisao.py:158`, `app/chamados/views.py:1394` |
| `renovar_contexto` — `app/chamados/models.py:2610` | Alerta de disputas pendentes. `app/ponto/management/commands/alertar_disputas_pendentes.py:48` |
| `aparar_motivo_respondido` — `app/chamados/models.py:2422` | Recepção de foto. `app/api/foto_recebida.py:117-129` |

**O bloqueio A perde sua dependência específica nesta obra** quando a prevenção consome somente o envelope corrente e dispensa a evidência agregada para futura retratação. Os escritores continuam pertencendo ao sistema de contexto existente. `app/chamados/services/disputa_emissao.py:310-326,743-783`.

A integridade concorrente geral desse JSON e seu impacto independente permanecem [nao verificado].

## 6. MATRIZ DE CASOS E REDs

Todos os REDs abaixo são especificações para construção. Execução [nao verificado].

| Caso | Resposta pela regra | RED |
|---|---|---|
| Par noturno 19h–07h | Entrada fechada pela geometria histórica. | Reproduzir o caso registrado da pergunta 52340. Detector, emissão e triagem web deixam de cobrar o turno fechado. Mutante com pareador cru volta a cobrar. `app/docs/BACKLOG.md:3448`, `app/ponto/turnos.py:1864-1880` |
| Duas entradas no mesmo dia | A fechada e B aberta conservam suas identidades. B permanece elegível segundo as guardas. | Emitir denúncia de A+B, fechar A e conferir que somente B sustenta a cobrança. `app/chamados/services/disputa_emissao.py:261-308`, `app/ponto/utils_turno_orfao.py:31-64` |
| Saída confirmada antes do nascimento | A premissa deixou de existir. | Duas conexões. Pausar emissor depois da leitura de A, confirmar S e demonstrar sua visibilidade, liberar emissão. Exigir prevenção ou convergência pela porta autorizada. Cobrir com e sem célula. `app/ponto/registro_batida.py:222-229`, `app/chamados/services/disputa_emissao.py:743-783` |
| Saída confirmada depois do nascimento | O evento reavalia a cobrança pela ata, vitalidade e veredito. | Nascer pergunta legítima, registrar S pela porta real, exigir desfecho correspondente à lâmpada e conferir trilha. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1372-1500` |
| Entrada retratada | Sai do universo de apuração. | Denunciar A, retratá-la antes da emissão e exigir ausência de cobrança sustentada por A. `app/ponto/turnos.py:2992-3021`, `app/docs/LEIS.md:76` |
| Pergunta sem célula | A ausência de célula não demonstra morte do fato. O passivo identificável vai à lista quando a porta existente não resolve. | Pai com outro motivo, pergunta MARCO viva e sem destino. Exigir preservação de perguntas cuja associação individual não foi demonstrada. `app/chamados/juizes.py:1004-1033`, `app/chamados/reconciliador.py:343-418` |
| Competência exportada | A prevenção da cobrança falsa e a leitura do passivo não produzem alteração. | Isolar a denúncia falsa e comparar pergunta, disputa, chamado, célula, decisões e gravado antes/depois. Exigir zero escrita por esse ato. `CLAUDE.md:162-172`, `app/chamados/juizes.py:1599-1613` |

O RED da exportada incide sobre a cura da cobrança indevida. A lei L-113 continua disciplinando os efeitos de fatos novos legítimos e a conservação da fotografia do TXT. `app/docs/LEIS.md:160`.

## 7. CONTRATO DE CONSTRUÇÃO — primeira fatia

**Padrão:** juiz único, conforme o registro da obra e L-123. `app/docs/BACKLOG.md:3448`, `app/docs/LEIS.md:146`.

### ARQUIVOS

| Arquivo | Responsabilidade |
|---|---|
| `app/ponto/utils_turno_orfao.py:9-64` | Detector pela geometria histórica. |
| `app/chamados/detector_anomalias.py:29-53` | Denúncia corrente e dia do turno. |
| `app/chamados/services/disputa_emissao.py:261-326,720-783` | Prevenção no emissor e nas duas vias de geração. |
| `app/api/views.py:756-760,803-814` | Resultado efetivo da emissão. |
| `app/api/views_core.py:745-749,793-803` | Paridade da segunda API. |
| `app/ponto/services/triagem_batida.py:129-204` | Leitor web da mesma autoridade

[truncado em 20000 de 26870 caracteres]

## 20/12 14:44 · sessao bf3c12048185 · - · - · origem=Ronald (tmux)

- B1 pode ser medida pela chamada pura `par_do_intervalo(disputa, p)`, com as duas perguntas vivas e respondidas pela composta, deduplicando o par por PK. O estado `aplicavel` fornece confirmação adicional pelos juízes da tela. `app/chamados/services/materializacao.py:186–252,948–1047`.
- B2 deve partir de `perguntas_prontas_da_disputa` e reconferir o carimbo composto. K6, divergência de data, ausência de anuência e espera são guardas consultáveis antes da escrita. Para `data_hora`, o parser e a guarda da âncora também são consultáveis. `app/chamados/services/materializacao.py:2401–2409,2518–2521,877–895,1475–1502,1782–1813`.
- Recusas de paridade com marco aceso podem encerrar a pergunta. A sonda precisa contabilizá-las separadamente das recusas que permaneceriam pendentes. `app/chamados/services/materializacao.py:1661–1686`.
- A quantidade de avisos efetivamente repetidos e as reprovações posteriores à escrita permanecem [nao verificado]. `app/chamados/services/materializacao.py:2210–2288`.
- A tranca da competência pode ser consultada por `dia_da_pergunta_trancado(colaborador=c,dia=dia)` e a tranca efetiva da pergunta por `dia_da_pergunta_trancado(p)`. `app/chamados/juizes.py:1096–1117`.

## 20/12 14:44 · sessao 9aa8cae09e73 · - · - · origem=Ronald (tmux)

- A trilha `val_perg_disp` associa o ato registrado à pergunta por PK, sem identificar a porta. Inline, lote, detalhe e fio usam a mesma autoridade. Contar por competência atual do fato, com linhas de outros formatos e perguntas sem dia apuradas separadamente. `app/chamados/services/validacao.py:898–913`, `app/chamados/views_cobrar.py:233,291,417`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`.
- `validou_lote_tela` registra as contagens declaradas pelo clique da prévia, sem referências das perguntas. Permite contagem por mês civil do ato. Competência e quantidade real de validações distintas [nao verificado]. `app/chamados/views_cobrar.py:419–421`.
- Pergunta 25092: consultar `p.estado`, `DecisaoPergunta.composta(p)`, carimbos persistidos e `Batida.pergunta_origem_id`. Para reaproveitamento, usar `_decisao_materializacao_de_fato` e `RAMOS_COM_BATIDA`. `app/chamados/models.py:3703–3723,5150–5163`, `app/ponto/models.py:45–49`, `app/chamados/juizes.py:752–755,807–889`.
- Consultar tranca K4 pela função `competencia_trancada`, entrega K6 por `competencia_entregue`, veto F6 pela função `janelas.competencia_fechada`, considerando o slot real e dia do turno. `app/ponto/services/fechamento.py:1844–1852`, `app/folha/export.py:668–706`, `app/ponto/janelas.py:87–103`, `app/chamados/juizes.py:346,367`.
- A cópia não dispõe do repositório Git. Disponibilidade dos símbolos na main e resultados produtivos [nao verificado].

## 20/12 14:43 · sessao 38efaf9df979 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar teste e mutante | onde: app/chamados/tests/test_saida_noturna_c45_sem_banco.py:253

- **D1 cumprida.** O teste extrai `avisar_regularizacao` da fonte via `funcao(...)`, fornece `logger` e `motivos` e injeta a função real no ambiente de `acao_regularizar_disputa`. (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:253`)
- **D2 cumprida.** Os dois dublês existentes passam a ter referências no `setUp`, permitindo conferir exatamente uma chamada de cada push. (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:84`, `:136`, `:262`)
- **D3 cumprida.** Todos os asserts anteriores foram preservados. O diff contém somente o arquivo autorizado. (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:258`)

Sintaxe conferida com `python3 -m py_compile`, rc 0. `git diff --check` passou. [nao verificado]

**Mutante RED-CERTO**

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -212 +211,0 @@
-    avisar_regularizacao(ch, d, resultado)
```

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`, rc 0.

Falha esperada do mutante no `assert_called_once()` do primeiro push (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:262`), por ausência da chamada ao aviso.

Suite e morte efetiva do mutante [nao verificado]. Certificação a cargo do Code e do opus verificador. [nao verificado]

## 20/12 14:43 · sessao 16dc464e071e · - · - · origem=Ronald (tmux)

- **N1 — bloqueia enquanto houver dúvida.** A mensagem de reprovação afirma criação e rollback inclusive no reaproveitamento de batida. O motivo pode persistir no registro e no fio. `app/chamados/services/materializacao.py:609–610,1778,1867–1868,2215–2226,2287–2288,1926–1940`. O teste força a reprovação e conserva a batida preexistente. Alcance natural [nao verificado]. `app/chamados/tests/test_validar_diz_o_desfecho.py:383–402`, `CLAUDE.md:162–167`.
- **N3 — bloqueia enquanto houver dúvida.** A página carregada conserva seu handler, e a nova interpreta item sem `desfecho` como falta de gravação. `app/templates/chamados/partials/_lista_chamados.html:149–153,168–177`. O HUP permite workers anteriores drenando. `bin/deploy.sh:331–348`. Formato efetivo do recibo antigo e coexistência em produção [nao verificado]. `CLAUDE.md:162–167`.

## 20/12 14:43 · sessao 284fb777a9f0 · DIA-FILA-ABANDONO-COMPETENCIA · sonda · origem=Code

RESUMO: continuar | proximo: recusar o lote se o tipo falta admitir fim indeterminado | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:36

## 1. O bloqueio procede?

**Sim, no código.** A guarda reduz o fim indeterminado ao próprio dia, tanto na criação quanto na reabertura. O consumidor de cobertura interpreta essa mesma ausência como vigente nos dias posteriores. `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120-139`; `app/ponto/turnos.py:2922-2938`

O dado raspado informa:

| Indicador | Produção |
|---|---:|
| Fim vigente de `falta` | `por_lei` |
| Faltas com `data_fim` nulo | 848 |
| Colaboradores envolvidos | 201 |
| Aguardando decisão | 86 |
| Aprovadas | 560 |
| Rejeitadas | 202 |
| Edições auditadas de efeito de tipo | 3 |

Fonte: dado raspado fornecido. Confirmação independente [nao verificado].

As 848 linhas têm fim nulo gravado. Pelo catálogo vigente fornecido, sua cobertura é de um único dia. Na reabertura, o modelo pode derivar um fim maior quando `dias_corridos > 1`. A distribuição desse campo nas 848 linhas permanece [nao verificado]. `app/ponto/turnos.py:2927-2933`; `app/ponto/models.py:917-923`

Uma edição para `indeterminado` poderia alterar a interpretação desse acervo inteiro. O alcance efetivo sobre competências entregues e dinheiro permanece [nao verificado]. `app/ponto/turnos.py:2619-2623,2929-2930`

## 2. PRINCIPIO (7b) — existe produtor?

**Bug com produtor em porta de produção demonstrado estaticamente.**

- A rota de edição existe e exige autenticação e permissão de edição de ausências. `app/ponto/urls.py:86`; `app/ponto/views_tipos_ausencia.py:19-20,55-60`
- O POST aceita expressamente `indeterminado`, inclusive para o cadastro existente de código `falta`. `app/ponto/views_tipos_ausencia.py:76-86`
- A porta de escrita atribui os campos recebidos e salva o tipo. `app/ponto/services/ausencia.py:1989-2002`
- O catálogo vigente incorpora esse valor e inclui o tipo no conjunto de ausências em aberto. `app/ponto/catalogo/ausencias.py:249-251,430-435`

Uma configuração indeterminada é, portanto, alcançável pela porta real. O PRINCIPIO determina que reprodução por porta de produção constitui prova para o portão e que a dúvida bloqueia. `CLAUDE.md:162-167`

As três edições auditadas são da ação `tipo_ausencia_efeito`. Alteração histórica de `fim`, autoria, datas e execução do abandono sob configuração indeterminada permanecem [nao verificado].

## 3. Mesma classe dos bloqueios da ab2?

| Bloqueio anterior | Comparação com ab3 |
|---|---|
| **ab2, bloqueio 1.** “A porta pode reabrir uma ausência preexistente cujo intervalo é maior que esse dia.” | **Sim.** A ab3 ainda pode autorizar pela competência de um intervalo menor que o efetivamente escrito. Agora o intervalo pode ser indeterminado, inclusive na criação. `app/ponto/services/ausencia.py:576,1547-1557`; `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120` |
| **ab2, bloqueio 2.** “A instância de `Colaborador` é carregada antes das travas de empresa e permanece na lista `abandonos`.” | **Não.** Era autorização pela empresa desatualizada. A ab3 releu a empresa sob trava e excluiu quem mudou para empresa ainda não travada. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-105` |

Trechos dos laudos fornecidos, x_2 seção 1 e x_1 seção 1.

A condição literal de LACO por laudos consecutivos não disparou: o arquivo do `onde:` coincide, porém a contagem caiu de dois para um. Repetição de falhas da suite inteira [nao verificado]. `CLAUDE.md:212-218` [nao verificado]

## 4. Caminho escolhido

**CONTINUAR**, com uma recusa simples na origem do lançamento automático. A proteção de competência entregue permanece obrigatória. `CLAUDE.md:162-167,175-180,233-238`; `app/docs/BACKLOG.md:1931`

**CADASTRO** tem fundamento parcial escrito:

- O corte HX-FIM-SEPARADO declara as categorias de duração e manda classificar os 17 tipos. `app/docs/TICKETS.md:511`
- A migration correspondente declara expressamente `'falta': 'por_lei'`. `app/ponto/migrations/0062_fim_dos_17_tipos.py:26`
- O catálogo congelado repete a declaração. `app/ponto/catalogo/ausencias.py:88`

Pesa contra transformar essa classificação em proibição permanente de edição: o próprio código define o catálogo congelado como semente e a tabela como autoridade vigente. Uma regra escrita que proíba especificamente reclassificar `falta` para `indeterminado` fica [nao verificado]. `app/ponto/catalogo/ausencias.py:234-244`; `app/ponto/models.py:567-575`

**REDUZIR** deixaria uma porta demonstrada capaz de alcançar competência entregue. O destino de saldo previsto no PRINCIPIO exige ausência demonstrada de produtor para essa hipótese. `CLAUDE.md:162-170`

A recusa local atende ao MENOS-E-MAIS preservando a autoridade do cadastro e restringindo o comando ao intervalo finito que consegue proteger. Seu custo é recusar o lote inteiro nessa configuração, inclusive quando as competências atualmente envolvidas estiverem abertas. `CLAUDE.md:175-180`; `app/ponto/services/fechamento.py:1973-1988`

## 5. Menor cura

| Arquivo:linha | Mudança |
|---|---|
| `app/ponto/management/commands/marcar_abandono_provisorio.py:36-45` | Antes da criação do bot, conferir pela autoridade existente `em_aberto_permitido('falta')`. Se verdadeiro, recusar a execução com mensagem indicando o cadastro incompatível com o lote. |
| `app/ponto/catalogo/ausencias.py:198,257-281` | Reutilizar a consulta e a invalidação de cache existentes. Como a edição de tipos pode ocorrer independentemente das travas atuais, proteger a leitura com trava da linha de `TipoAusencia` durante a transação do comando. |
| `app/ponto/tests/test_abandono_nucleo.py:249-333` | Acrescentar os dois REDs abaixo, configurando o tipo pela porta existente. |

A trava da linha e a atualização do cache são necessárias para que uma edição concorrente não desminta a conferência durante o lote. A porta de edição salva essa mesma linha e o catálogo possui TTL de 60 segundos. `app/ponto/services/ausencia.py:1997-2002`; `app/ponto/catalogo/ausencias.py:257-281`. Prova concorrente [nao verificado].

**Leitores afetados:** a criação e reabertura pelo comando, a cobertura de ausência e os consumidores textuais do lote. `app/ponto/management/commands/marcar_abandono_provisorio.py:131-159`; `app/ponto/turnos.py:2611-2623`; `app/ponto/tests/test_lost_update_ausencia_c5.py:392-406`; `app/ponto/tests/test_lost_update_ausencia_c7.py:91-93`

**RED de criação:** tipo alterado pela porta para `indeterminado`, turno aberto em 19/10, competência 10 aberta, 11 entregue, execução em 24/10. Exigir zero ausências criadas, zero chamadas à porta e recusa explícita. Na ab3, a guarda permite a criação de 20/10. `app/ponto/tests/test_abandono_nucleo.py:99-115`; `app/ponto/management/commands/marcar_abandono_provisorio.py:120-139`

**RED de reabertura:** mesma fotografia, com rejeitada de 20/10 e `data_fim=None`. Exigir linha e trilha intactas, status rejeitado e zero chamadas à porta. Na ab3, o fim vira o próprio dia e a reabertura é permitida. `app/ponto/tests/test_abandono_nucleo.py:264-310`; `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120-139`; `app/ponto/services/ausencia.py:1542-1557`

Vermelhos deduzidos pela leitura. Execução [nao verificado].

## 6. As cinco filas

| Fila | Obrigatória antes do pouso? | Motivo | [nao verificado]
|---|---|---|
| 1 — Fotografia temporal | Não | Comportamento preexistente, sem escape da guarda de entrega demonstrado por esse achado. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-82` |
| 2 — Lacunas dos selos | **Somente os selos do bloqueio atual** | Os demais casos têm proteção existente ou constituem saldo de cobertura. `app/ponto/tests/test_abandono_nucleo.py:418-442`; `app/folha/tests/test_k6_competencia_entregue.py:65-78` |
| 3 — Chamado de origem | Não | Associação incorreta possível em comportamento preexistente. Ocorrência e mistura efetiva de dados [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:109-113` |
| 4 — Impasse de travas | Não | Segundo x_1, preexistente à ab3. Execução concorrente e regressão causada pela volta [nao verificado]. `app/escala/services/cadastro_tipo.py:342-356`; `app/ponto/portas/celula.py:267-279` |
| 5 — Maior fim conservador | Não | Decisão expressa D1 do brief, selada por T1c. `app/ponto/tests/test_abandono_nucleo.py:313-318` |

O saldo segue o destino previsto no PRINCIPIO. O pouso depende da cura do bloqueio atual e dos demais portões já estabelecidos. `CLAUDE.md:168-174` [nao verificado]

Relatório exclusivamente por leitura. Confirmação independente do hash, execução de testes e alterações efetivas em produção [nao verificado]. [nao verificado]

## 20/12 14:41 · sessao 00273a024d09 · Q-VIVAS-LEITORES-SEM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code encaminhar a incompatibilidade D5 e certificar os REDs | onde: app/chamados/services/carga_pergunta_viva.py:143

## 1. Entrega

D1, D2, D3 e D8 implementadas nos quatro arquivos autorizados. D4 permanece bloqueada pela incompatibilidade prevista em D5.

A sintaxe Python dos quatro arquivos passou na compilação em memória. O `git diff --check` passou. Suíte, REDs executados e mutantes executados [nao verificado]. [nao verificado]

## 2. Conferência dos bloqueios

| Bloqueio | Constatação | Resultado da construção |
|---|---|---|
| 1 | A seleção inicial excluía conversas sem destino, apesar da âncora existente em `fio.py:117-118`. | Curado em `janela_colab.py:74-94`. |
| 2 | O caminho de correção perdia o parâmetro `hoje`. | Curado em `models.py:2700-2706`, `fio.py:226-237` e `janela_colab.py:103`. |
| 3 | A falta e a materialização ainda recorriam a consultas avulsas. | Confirmado em `juizes.py:1667-1687` e `escala/servico_jornada.py:349-351`. Parada D5. |

## 3. Impedimento de D5

A carga existente representa a tranca por `(colaborador_id, data_evento)`. O juiz avulso distingue dois significados de `data_evento`.

| Pergunta sem resposta e sem carimbo | C6 avulso | C6 com carga, estando o dia trancado |
|---|---|---|
| Pergunta de fato | Morta | Morta |
| Conversa do mesmo colaborador, na mesma data civil | Viva | Morta |

Fundamento:

- `app/chamados/models.py:3443-3452` grava a data civil da conversa.
- `app/chamados/juizes.py:346-350,1111-1114` exclui a conversa da tranca do dia de turno.
- `app/chamados/services/carga_pergunta_viva.py:88,143-144` consulta a mesma chave para ambas.
- `app/chamados/services/competencia_trancada.py:140-143` confirma expressamente a exclusão da conversa pela autoridade existente.

A retirada dessa chave da carga também alteraria o resultado da pergunta de fato. O selo existente `test_RED_tranca_nao_le_o_dia_civil_da_conversa`, em `app/chamados/tests/test_e1_v9.py:421`, já documenta essa distinção.

Há ainda o contrato de instante obrigatório da carga em `app/escala/servico_jornada.py:291-293` e `app/chamados/juizes.py:949-963`.

Conforme D5, a integração integral da carga, a comparação D6 e o novo teste D7(e) ficam pendentes. [nao verificado]

## 4. Decisões e implementação

| Decisão | Arquivo:linha | Estado |
|---|---|---|
| D1 | [janela_colab.py:84](app/chamados/services/janela_colab.py:84) | Perguntas agrupadas pela âncora canônica `chamado_que_lista`. |
| D2 | [janela_colab.py:74](app/chamados/services/janela_colab.py:74) | Exceção delimitada por `q_vivas` com destino explícito. |
| D3 | [models.py:2700](app/chamados/models.py:2700), [fio.py:226](app/chamados/services/fio.py:226) | Propagação de `hoje` até o C6 da correção. |
| D4 | `janela_colab.py:86-103` | Perguntas, decisões e tranca compartilhadas. Carga integral bloqueada. |
| D5 | `carga_pergunta_viva.py:143-144` | Parada aplicada. | [nao verificado]
| D6 | `carga_pergunta_viva.py:143-144` | Pendente pelo impedimento demonstrado. |
| D7 | [test_c1_janela_colab.py:230](app/chamados/tests/test_c1_janela_colab.py:230) | Casos (a) a (d) escritos. Caso (e) pendente. |
| D8 | [janela_colab.py:1](app/chamados/services/janela_colab.py:1) | Docstring corrigido. |

## 5. Testes e motivo do RED [nao verificado]

Todos em `app/chamados/tests/test_c1_janela_colab.py`.

| Linha | Regra provada |
|---|---|
| 49 | Janela conforme configuração da empresa. |
| 58 | Chamado antigo sem candidata fica fora. |
| 67 | Arquivado dentro da janela fica fora. |
| 74 | Isolamento por colaborador. |
| 126 | Encerrado com pergunta morta vai para Arquivados. |
| 139 | Pergunta viva preserva a inclusão e recebe `hoje`. |
| 151 | Chamado antigo aberto permanece. |
| 158 | Correção disponível, limite de reaberturas, eleição e universo da disputa. |
| 188 | Chamado dentro da janela dispensa o C6. |
| 196 | Igualdade de consultas nos lotes existentes de dois e dez chamados. |
| **262** | **D7(a).** Conversa viva do container preserva o chamado fechado. |
| **272** | **D7(b).** Conversa morta, com disputa fechada, deixa o chamado sair. |
| **292** | **D7(c).** Conversa sem destino, sozinha, não cria uma candidata. |
| **306** | **D7(d).** Correção varia com o `hoje` recebido. |

O teste D7(a) percorre `acao_reabrir_disputa_admin`, com a recusa real da reabertura por premissa regularizada, e confere a conversa criada no cartão. Também verifica a inclusão com o limite de correções esgotado. Na base, a primeira inclusão da linha 266 falha porque a conversa não participa da triagem e impede a correção. [nao verificado]

O D7(d) congela o relógio em 20/12/2026 e passa 20/01/2027 ao seletor. A asserção da linha 333 deve falhar na base porque o caminho da correção volta a julgar pela data do relógio.

Esses são os motivos esperados por inspeção. A execução permanece [nao verificado].

## 6. Mutantes propostos

As referências de testes abaixo são de `test_c1_janela_colab.py`. Todas as mordidas são esperadas por inspeção [nao verificado]. [nao verificado]

| Arquivo e linha | Troca literal | Teste que deve matar | [nao verificado]
|---|---|---|
| `janela_colab.py:79` | `if status in ENCERRADOS:` → `if False:` | 126 |
| `janela_colab.py:94` | `if fio_vivo(ps, hoje=hoje)` → `if False` | 139 |
| `janela_colab.py:79` | `if status in ENCERRADOS:` → `if True:` | 151 |
| `janela_colab.py:103` | `d.permite_correcao_no_cartao(por_chamado[pk], hoje=hoje)` → `False` | 158 |
| `janela_colab.py:103` | A mesma chamada → `True` | 172 |
| `janela_colab.py:74` | `chamados.exclude(janela).filter` → `chamados.filter` | 188 |
| `janela_colab.py:90` | Remover `.prefetch_related('decisoes')` | 228 |
| `janela_colab.py:94` | `fio_vivo(ps, hoje=hoje)` → `fio_vivo(ps)` | 149 |
| `janela_colab.py:100` | `disputas_do_chamado_em_lote(sem_acao, abertas_por_container=abertas_por_container)` → `{pk: por_chamado[pk][0].disputa for pk in sem_acao}` | 176 |
| `janela_colab.py:86` | `list(perguntas.filter(` → `list(perguntas.filter(PerguntaDisputa.q_vivas(),` | 186 |
| `janela_colab.py:88` | `Q(chamado_destino__isnull=True, disputa__chamado_id__in=encerrados)` → `Q(pk__in=[])` | 269 |
| `janela_colab.py:94` | `if fio_vivo(ps, hoje=hoje)` → `if fio_vivo(ps, hoje=hoje) or any(p.conversa for p in ps)` | 289 |
| `janela_colab.py:103` | Remover `, hoje=hoje` | 333 |
| `models.py:2706` | Remover `, hoje=hoje` da chamada de `aguarda_o_colaborador` | 333 |
| `fio.py:237` | Remover `, hoje=hoje` da chamada de `fio_vivo` | 333 |

**Mutante da ampliação indevida de candidatas, D2.** Em `janela_colab.py:74-75`, substituir

```python
candidatas = chamados.exclude(janela).filter(pk__in=perguntas.filter(
    PerguntaDisputa.q_vivas()).values('chamado_destino_id'))
```

por

```python
candidatas = chamados.exclude(janela).filter(
    Q(pk__in=perguntas.filter(PerguntaDisputa.q_vivas()).values('chamado_destino_id')) |
    Q(pk__in=perguntas.filter(
        PerguntaDisputa.q_vivas(), chamado_destino__isnull=True
    ).values('disputa__chamado_id')))
```

Deve morrer na asserção da linha 303.

## 7. Contagem de consultas

Estimativa estática, com empresa carregada, competência única sem tranca e uma avaliação do queryset devolvido.

| Caso | Consultas esperadas |
|---|---:|
| Nenhuma candidata | 2 |
| Candidatas somente em chamados não encerrados | 2 |
| Encerrado com pergunta viva, degrau barato | 5 |
| Encerrado morto, disputa fechada | 7 |
| Encerrado corrigível por disputa própria | 6 |
| D7(a), conversa viva | 5 |
| D7(b), conversa morta e disputa fechada | 7 |
| D7(c), sem candidata explícita | 2 |
| D7(d), janeiro | 6 |
| Lote existente de dois chamados | 7 |
| Lote existente de dez chamados | 7 |

Fundamento em `janela_colab.py:74-105`, `juizes.py:1197-1218`, `fio.py:140-182` e `models.py:5038`. Uma FK de empresa fria pode acrescentar uma consulta.

No caso pendente D7(e), permanece o custo avulso da falta. Dois versus dez chamados, todos alcançando esse degrau, implicam pelo menos duas versus dez consultas de ausência, além das consultas de vínculo e turnos. `escala/servico_jornada.py:349-405`.

Contagens executadas e custo das rotas completas [nao verificado].

## 8. Leitores

| Leitor | Efeito |
|---|---|
| `api/views.py:995` | Recebe o seletor com a proteção da conversa ancorada. |
| `fio.py:462` | Preserva na lista do colaborador o chamado do contraexemplo. |
| `views.py:233-240` | Preserva a porta de resposta no detalhe. |
| `views_arquivar.py:207-209` | Arquivados continua sendo o complemento da lista. |
| `auditar_invariantes_chamados.py:527-548` | Conserva a exigência de destino explícito para o I6. |
| `relatorios_disputa.py:28` | Continua usando o parâmetro temporal padrão. |
| `fio.py:602` | Continua usando o parâmetro temporal padrão. |
| `api/views.py:2461` | Lê `consulta_do_app`, conforme a correção do docstring. |

Ocorrência dos contraexemplos na produção e impacto quantitativo [nao verificado].

`LEI-AKITA: origem=app/chamados/services/janela_colab.py:74, testemunha=chamados.juizes.pergunta_viva, RED=app/chamados/tests/test_c1_janela_colab.py:262, quem-mais-le=api/views.py, services/fio.py, views.py, views_arquivar.py, auditar_invariantes_chamados.py e relatorios_disputa.py, juizes novos=0, padrao=juiz unico`

A certificação do Code e do opus permanece pendente.

## 20/12 14:40 · sessao f51cffe932ba · - · - · origem=Ronald (tmux)

**A janela concorrente continua aberta na main.** A emissão toma Colaborador antes de agregar a disputa e gerar perguntas, mas a criação da Batida não toma essa trava antes do INSERT. Uma releitura imediatamente anterior à pergunta apenas reduz a janela. `app/chamados/services/disputa_emissao.py:704-775`, `app/ponto/registro_batida.py:222-229`.

A cura preventiva precisa passar o envelope corrente às duas vias da emissão. `perguntar_entradas_pendentes` atualmente recolhe PKs do contexto agregado, inclusive antigos, converte-os em dias, consulta `classificar_falta` e gera perguntas. `gerar_perguntas_disputa` já aceita envelope transitório. A prevenção deve preservar a distinção entre a entrada denunciada e outros fatos legítimos do mesmo motivo e dia. `app/chamados/services/disputa_emissao.py:261-306`, `:310-326`, `:358-457`.

O registro de chão dispara a reavaliação depois dos receivers do núcleo e cartório. Ela tenta absolvição pela célula, reata órfãs e retrata chamados de premissa morta. Contudo, a absolvição faz uma consulta de existência antes de adquirir Colaborador. Uma pergunta ainda não nascida pode escapar dessa passada. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:726-738`, `:1848-1878`.

O evento da célula também encerra órfãs pelo próprio marco, C6 e teto temporal. Sem célula, o juiz da lâmpada devolve `None`. A via `sem_turno_aberto` exige que a pergunta já esteja morta pelo C6. A cobertura automática universal da corrida e do passivo sem célula permanece [nao verificado]. `app/chamados/reconciliador.py:343-419`, `:1372-1418`, `:1426-1436`, `:1456-1512`, `app/chamados/juizes.py:1004-1033`, `:1650-1679`.

REDs para a construção, ainda sem execução [nao verificado]:

| Caso | Resultado exigido |
|---|---|
| Par noturno | A entrada fechada pela autoridade histórica não gera cobrança de órfão. `CLAUDE.md:133-140` |
| Duas entradas no dia | A fechada não suprime B legitimamente aberta. `app/ponto/utils_turno_orfao.py:31-42` |
| Saída antes do nascimento | Pausar emissão após leitura, confirmar saída em outra conexão, exigir prevenção ou convergência pela porta existente. A garantia integral está [nao verificado]. `app/ponto/registro_batida.py:222-229`, `app/chamados/reconciliador.py:726-738` |
| Saída depois do nascimento | Exigir reavaliação pela ata e decisão correspondente da autoridade. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1372-1418` |
| Entrada retratada | Excluir do universo de apuração. `CLAUDE.md:133-140` |
| Pergunta sem célula | Preservar pergunta cuja premissa particular segue sem testemunha e encaminhar passivo identificado ao DP. `app/chamados/juizes.py:1004-1033`, `:1678-1679` |
| Competência exportada | Comparar pergunta, disputa, chamado, célula e decisões antes/depois. A tranca retira vitalidade pela leitura, sem absolver ou plantar batida. `app/chamados/juizes.py:1599-1613`, `CLAUDE.md:162-172` |

Leitura integralmente sem escrita, dentro da quota de 19 comandos.

## 20/12 14:40 · sessao e57208d0b439 · O38 · leitura · origem=Code

RESUMO: continuar | proximo: medir o impacto por classe e corrigir o resultado por pergunta relida | onde: app/chamados/views_cobrar.py:211

## 1. B1 e B2 — procedem?

### B1 — CONFIRMADO

O inline conta iterações bem-sucedidas, embora uma iteração possa validar duas perguntas.

- O emissor produz as duas metades do intervalo. `app/chamados/services/disputa_emissao.py:1287–1307`.
- A primeira validação carimba a irmã e exige que ambas sejam materializadas antes de concluir o savepoint. `app/chamados/services/validacao.py:684–689`.
- O inline incrementa a contagem uma vez. Quando chega à segunda metade, o C6 já a considera morta e o inline pula a iteração. `app/chamados/views_cobrar.py:230–235`, `app/chamados/juizes.py:1603–1606`.

Resultado demonstrável pelo código.

| Testemunha | Quantidade |
|---|---:|
| Perguntas validadas | 2 |
| Batidas criadas no contraexemplo | 2 |
| `validadas` no JSON | 1 |
| `pendentes` no JSON | 0 |

`app/chamados/tests/test_bug_par_projetado.py:108–117`, `app/chamados/views_cobrar.py:234–244`.

O defeito demonstrado está na resposta. As duas validações e as duas batidas são sustentadas pelos escritores existentes. `app/chamados/services/validacao.py:684–689`.

Também procede o subcaso concorrente. Uma validação contabilizada pode ser desfeita entre iterações, enquanto `pendentes` é calculado posteriormente. A resposta passa a reunir estados de momentos diferentes. `app/chamados/views_cobrar.py:221–242`, `app/chamados/services/disputa_emissao.py:1801`.

### B2 — CONFIRMADO

O materializador percorre as irmãs validadas e ainda não materializadas a cada chamada. A mesma irmã recusada pode, portanto, retornar nas duas validações principais. `app/chamados/services/materializacao.py:2401–2409`, `app/chamados/services/materializacao.py:2493–2521`.

A casca concatena o aviso das irmãs à mensagem própria de cada principal. O JavaScript deduplica a frase inteira, conservando frases diferentes que contêm o mesmo aviso. `app/chamados/services/acoes_disputa.py:52–54`, `app/templates/chamados/partials/_lista_chamados.html:174–175`.

O erro demonstrado é de apresentação. A repetição do mesmo motivo de recusa não duplica sua gravação nem a ocorrência no fio, pois o escritor verifica se o motivo mudou. `app/chamados/services/materializacao.py:1926–1940`.

Ocorrências concretas de B1 e B2 em produção e eventuais consequências financeiras indiretas [nao verificado].

## 2. Comparação com a base e bloqueio do pouso [nao verificado]

A main e a base `afcf9e23b0fead32de0f988c0e1dfd233012b2e2` não estão disponíveis para comparação Git nesta cópia. A atribuição exata do nascimento de cada defeito à O38 fica [nao verificado].

| Achado | Comparação possível | Decisão pelo PRINCÍPIO |
|---|---|---|
| B1 | A dz2 já contabilizava por resultado de cada ação. A dz4 passou a ler a validação composta, conservando a unidade errada da contagem. | **Bloqueia.** Contagem incorreta no caminho da própria entrega. | [nao verificado]
| B2 | A dz2 omitia o aviso no sucesso. A dz4 passou a mostrá-lo, podendo repeti-lo. O comportamento anterior à obra permanece [nao verificado]. | **Bloqueia.** Apresentação incorreta no caminho da própria entrega. | [nao verificado]

Anexo x_2, seção 6, e `app/chamados/views_cobrar.py:230–244`, `app/templates/chamados/partials/_lista_chamados.html:168–177`.

A O38 é **VALIDACAO-QUE-NAO-GRAVA-DIZ-O-MOTIVO**. Sua entrega inclui motivo verdadeiro e unificação dos toasts com contagem. `app/docs/BACKLOG.md:1499`.

Mesmo que a main tenha os mesmos defeitos, ambos permanecem bloqueantes pelo bug provado no caminho da fatia e pela entrega obrigatória incompleta. Essas são condições expressas do PRINCÍPIO, além da regressão criada pela volta. A dúvida também bloqueia. `CLAUDE.md:162–167`.

## 3. QUANTO AFETA

O impacto depende das situações alcançáveis pelas funções reais. `app/docs/CORTES.md:736,743`.

| Classe | Contagem de leitura necessária |
|---|---|
| B1 — Par | Colaboradores, competências e pares de perguntas vivas respondidas para os quais `par_do_intervalo` admite a validação conjunta. Medir a diferença entre perguntas validadas e perguntas contabilizadas. |
| B1 — Concorrência | Perguntas inicialmente contabilizadas cuja validação vigente mudou antes da resposta final. |
| B2 — Aviso | Disputas com múltiplas validações no mesmo clique e uma mesma irmã validada, não materializada, sujeita à recusa repetida. Contar avisos excedentes por PK dona da recusa. |

Fontes das condições de seleção e pertencimento às classes — `app/chamados/services/materializacao.py:186–252,2401–2409`, `app/chamados/views_cobrar.py:179–244`, `app/chamados/services/validacao.py:126–141`.

A medida deve apresentar colaboradores distintos, dias e minutos por competência e por causa, conferindo os falsos positivos e negativos no universo da competência e na anterior. `app/docs/CORTES.md:736,743`.

O efeito direto demonstrado desses dois erros de apresentação sobre os minutos gravados é zero. O número de colaboradores afetados, a frequência dos cliques, as corridas efetivamente ocorridas e o impacto indireto estão [nao verificado].

O censo histórico de 105 perguntas, das quais 52 eram alvo do materializador e 53 estavam fora do alvo, não mede esses dois contraexemplos. `app/docs/BACKLOG.md:1499`.

**Não há prova de estar abaixo do limite de dez colaboradores.** A aplicação desse limite permanece [nao verificado]. `CLAUDE.md:233–238`, `app/docs/CORTES.md:736`.

## 4. Mesma classe dos bloqueios da dz2?

**Sim, para ambos.**

| Dz4 | Dz2 | Classe comum |
|---|---|---|
| B1 — «O inline deixa de contar uma metade do intervalo validada» | B2 — «O inline conta uma validação efetiva como pendente» | Contagem da resposta divergente da validação efetivamente vigente. |
| B2 — «A mesma irmã recusada pode aparecer duas vezes no aviso» | B3 — «A interface inline perdeu o aviso da irmã recusada» | Perda de fidelidade na apresentação do resultado das irmãs. |

Trechos dos anexos x_1, seção 1, e x_2, seção 6. A correspondência está em `app/chamados/views_cobrar.py:230–244` e `app/templates/chamados/partials/_lista_chamados.html:168–177`.

O subcaso concorrente do novo B1 também pertence à classe do B1 da dz2 — «O fallback pode afirmar uma validação que já foi desfeita». A correção passou a existir dentro do serviço individual, mas a agregação ainda reúne leituras de instantes distintos. Anexo x_2, seção 3, `app/chamados/services/validacao.py:883–892`, `app/chamados/views_cobrar.py:221–244`.

Pela redação de PARADA 3, o arquivo do `onde` se repetiu, mas os bloqueios caíram de três para dois. O critério original de disparo pelo placar não se completou. `CLAUDE.md:212–218`. Repetição dos mesmos vermelhos na suíte inteira [nao verificado]. [nao verificado]

O corte **ENTRADA-E-LACO-POR-CLASSE-1912-1600** não foi localizado nesta cópia do CORTES.md. Sua redação e eventual alteração desse critério estão [nao verificado].

## 5. Caminho — CONTINUAR

**DECIDIDO PELA LEI — PRINCÍPIO 7b e MENOS-E-MAIS: continuar | contestável**, condicionado à medida de impacto e à conferência do caso de origem antes de abrir outra volta. `CLAUDE.md:162–180`, `app/docs/CORTES.md:736,747`.

- **Contra reduzir:** retirar a correção da contagem e dos avisos compromete a entrega expressa da O38. O limite que autorizaria redução a aviso ou lista ao DP permanece sem medida. `app/docs/BACKLOG.md:1499`, `CLAUDE.md:235–238`.
- **Contra redesenhar:** já existem o mapa de desfechos por PK, a leitura composta e o identificador do dono do erro. O defeito está em como essas testemunhas são consumidas. `app/chamados/services/validacao.py:126–141,882–884`, `app/chamados/models.py:5150–5163`.
- **Contra continuar:** a repetição da classe mostra que as correções individuais deixaram aberta a agregação. Outra volta restrita aos dois exemplos do inline deixaria os consumidores irmãos expostos. `app/chamados/views_cobrar.py:211–244`, `app/chamados/services/validacao.py:1232–1283`.

A O38 também exige reconferir o caso original da pergunta 25092, com competência trancada e aberta, examinando a mensagem, o carimbo e a Batida. A execução dessa sonda na dz4 está [nao verificado]. `app/docs/BACKLOG.md:1499`, `app/docs/CORTES.md:747`.

## 6. Menor conjunto de mudanças

### Correção comum na origem

| Sítio | Mudança proposta |
|---|---|
| `app/chamados/services/validacao.py:684–706,882–970` | Preservar, no retorno, o mapa de desfechos por PK já recolhido; incluir a validação indireta do par e distinguir o que ficou por outro ato. |
| `app/chamados/services/validacao.py:126–141,973–988` | Reunir recusas pelo dono identificado por `dono_do_erro`. Apresentar as causas próprias de cada irmã uma vez, conservando erros sem dono. |
| `app/chamados/services/acoes_disputa.py:34–54` | Entregar separadamente mensagem própria e avisos identificados por pergunta. Preservar os retornos HTTP do detalhe e do fio. |
| `app/chamados/views_cobrar.py:144–148,211–244` | Conservar as PKs da seleção inicial e os desfechos recolhidos. Ao fim, reler o conjunto sob a trava existente e calcular a contagem pela validação composta vigente de cada pergunta. Recalcular pendências pela C6 e L-130 na mesma leitura final. |
| `app/chamados/services/validacao.py:1230–1283` | Aplicar a mesma unidade ao lote, respeitando sua seleção por classe A e as reconferências sob trava. |
| `app/templates/chamados/partials/_lista_chamados.html:168–177` | Consumir os avisos já consolidados por pergunta. |

A contagem final precisa distinguir a validação que permaneceu da validação desfeita ou realizada por outro ato. Uma pergunta validada sem plantio pode legitimamente aparecer em `validadas` e `nao_gravados`, mas sua validação vigente a retira de `pendentes`. `app/chamados/models.py:5150–5163`, `app/chamados/juizes.py:1603–1606`, `app/chamados/services/validacao.py:928–934`.

Essa correção cabe nas autoridades existentes, conforme L-130 e MENOS-E-MAIS. `app/docs/LEIS.md:153`, `CLAUDE.md:175–180`.

### Outros casos encontrados da mesma classe

| Porta | Achado |
|---|---|
| Inline | A reabertura entre iterações pode tornar inconsistente a contagem acumulada. `app/chamados/views_cobrar.py:221–242`. |
| Lote | Uma irmã selecionada e validada indiretamente pode aparecer como recusada por «Ja validada», enquanto somente a primeira metade entra na contagem. A execução com as duas referências efetivamente elegíveis à classe A está [nao verificado]. `app/chamados/services/validacao.py:1256–1281,1383–1401`. |
| Lote | A recusa da irmã desaparece do resultado quando a principal cria batida. O teste existente comprova a recusa e espera as duas listas vazias. `app/chamados/tests/test_validar_diz_o_desfecho.py:202–213`. |
| Lote | Quando várias principais recebem mensagens compostas, a mesma irmã pode constar de vários motivos. `app/chamados/services/validacao.py:1275–1281`, `app/chamados/services/acoes_disputa.py:52–54`. |
| Detalhe e fio | Os ramos `nao_gravou` e `ok=False` deixam de apresentar irmãs presentes no retorno. `app/chamados/services/acoes_disputa.py:47–54`, `app/chamados/services/validacao.py:889–891,928–934`. |
| Todas as cascas | `aviso_das_irmas` reúne os IDs de todas as recusadas, mas traduz exclusivamente `irmas[0]`. Irmãs com causas distintas podem receber uma explicação comum incorreta. `app/chamados/services/validacao.py:978–988`. |

### Outros leitores a preservar ou adaptar

- Detalhe e fio/modal. `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`.
- Lote JSON, preview e Copiloto. `app/chamados/views_cobrar.py:291–297,417–421`, `app/templates/chamados/partials/_lote_preview.html:6–9`, `app/templates/core/_copiloto.html:254–256`.
- Resposta e trilha do lote pela IA. `app/core/views_ia.py:181–203`.
- Correção administrativa, declaração de texto, grade, API de foto e comando de classe A, consumidores diretos de `validar_pergunta`. `app/chamados/services/acoes_disputa.py:458`, `app/chamados/services/declaracao_texto.py:747`, `app/ponto/services/veredito_celula.py:310`, `app/api/foto_recebida.py:96`, `app/chamados/management/commands/validar_classe_a.py:132`.

### REDs que devem morder a dz4

1. **Par pelo POST inline:** aproveitar o cenário existente do intervalo, exigindo duas validações, duas batidas, `validadas=2` e `pendentes=0`. A contagem atual devolve um. `app/chamados/tests/test_bug_par_projetado.py:138–153`, `app/chamados/views_cobrar.py:230–235`.
2. **Par pelo lote:** demonstrar as duas referências em classe A antes do POST e exigir duas validações, sem recusa indevida da segunda. `app/chamados/services/validacao.py:1256–1281`.
3. **Aviso repetido:** ampliar o teste existente para duas principais aceitas e uma mesma irmã recusada. Exigir uma ocorrência da PK e da causa no recibo e no toast executado pelo JavaScript real. `app/chamados/tests/test_validar_diz_o_desfecho.py:330–381`.
4. **Reabertura entre itens:** exigir que a pergunta cuja validação foi desfeita saia de `validadas` e de `nao_gravados`, acompanhando sua situação final pelo C6 e L-130. `app/chamados/views_cobrar.py:221–244`.
5. **Recusas com causas diferentes:** exigir a causa correspondente a cada irmã e sua apresentação quando a principal grava ou recusa, também no lote. `app/chamados/services/validacao.py:973–988`, `app/chamados/tests/test_validar_diz_o_desfecho.py:202–213`.

São REDs propostos para os contraexemplos demonstrados. Execução e resultado efetivo [nao verificado].

## 7. Filas N1 a N4

| Fila | Obrigatoriedade antes do pouso | [nao verificado]
|---|---|
| **N1 — Frase da reprovação** | **Resolver a dúvida.** A frase afirma criação desfeita mesmo quando houve reaproveitamento. Além do aviso, pode persistir como `recusa_motivo`. O RED força a reprovação do juiz, e a produção natural desse estado está [nao verificado]. `app/chamados/services/materializacao.py:609–610,2226,2287–2288`, `app/chamados/tests/test_validar_diz_o_desfecho.py:383–402`. |
| **N2 — Selo com lacuna** | O código vigente lê corretamente a composta. O fechamento dessa lacuna de cobertura não é bloqueio autônomo demonstrado. A correção de B1 deve conservar essa leitura. `app/chamados/views_cobrar.py:144–148`, `app/chamados/tests/test_contract_leitores_vitalidade.py:300–301,366–368`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:17–29`. |
| **N3 — Deploy** | **Resolver a dúvida.** A página previamente carregada conserva seu handler, e a página nova pode receber um recibo antigo sem `desfecho`. A coexistência efetiva durante o deploy está [nao verificado]. `app/templates/chamados/partials/_lista_chamados.html:149,168–177`, `app/docs/LEIS.md:135`. |
| **N4 — Dublês** | Limitação de cobertura. Nenhum defeito adicional de produção foi demonstrado por esses dublês. `app/chamados/tests/test_dia_batida_c1.py:317–351`, `app/chamados/tests/test_e4_backfill_porta_c3.py:661–667`. |

N1 e N3 exigem esclarecer a alcançabilidade e a consequência para a entrega antes do pouso. A classificação como fila, por si só, não afasta a regra de bloqueio na dúvida. `CLAUDE.md:162–170`. [nao verificado]

**Conclusão:** os dois bloqueios procedem e repetem classes já encontradas na dz2. A correção deve alcançar a unidade de contagem e apresentação nas portas irmãs, aproveitando as autoridades existentes. A decisão de nova volta depende da medida por classe e da conferência do caso original. `CLAUDE.md:162–180`, `app/docs/CORTES.md:736,743,747`, `app/docs/BACKLOG.md:1499`.

## 20/12 14:40 · sessao f39bd047ad6e · - · - · origem=Ronald (tmux)

**MAPA e censo da main**

- Detector compartilhado, utilizado pelas duas APIs, deriva as entradas abertas com `parear_turnos(batidas_apuraveis(colaborador))`, sem alimentação histórica de marcos. O detector transforma essa lista em `orfao_14h`, levando os PKs e o dia atribuído à entrada. `app/ponto/utils_turno_orfao.py:19-64`, `app/chamados/detector_anomalias.py:29-53`, `app/api/views.py:440`, `app/api/views_core.py:424`.
- A autoridade histórica é `turnos_do_colab(colab, None, None, ate=agora)`, que alimenta o pareamento com papel da ata, vínculos históricos, DNA e marcas apuráveis. `app/ponto/turnos.py:1864-1963`.
- As APIs também emitem `orfao_14h` nas hipóteses de saída sem entrada e entrada consecutiva, utilizando `turno_aberto_de` e `motivo_da_lei`. A última hipótese fornece `entrada_id`. Cada hipótese precisa preservar sua identidade. `app/api/views.py:608-650`, `app/api/views_core.py:597-639`.
- A web deriva a lista histórica pelo pareador cru com marcos do vínculo de hoje, produzindo sinal, chamado e push de entrada bloqueada por turno aberto. O ramo de saída sem entrada utiliza a autoridade `turno_aberto_de` e emite `saida_sem_entrada`. `app/ponto/services/triagem_batida.py:135-204`, `:643-672`, `:739-754`, `app/ponto/views.py:294-333`.
- A emissão agrega a disputa e chama `gerar_perguntas_disputa` com envelope transitório do ato. A emissão adicional `perguntar_entradas_pendentes` consulta o contexto persistido, resolve dia pelos PKs e pergunta a `classificar_falta`. A prevenção precisa alcançar ambas. `app/chamados/services/disputa_emissao.py:261-308`, `:310-327`, `:707-783`.
- A fábrica da célula emite pela ata, com envelope contendo o dia. O repasse de chamados tem sua própria guarda histórica de par noturno e delega ao classificador da jornada. Essas origens também compartilham o motivo. `app/chamados/services/fabrica_da_celula.py:139-176`, `app/chamados/services/disputa_emissao.py:786-812`, `:850-951`.

**Contexto**

Os três métodos do anexo existem na main. `app/chamados/models.py:2422,2577,2610`.

- `renovar_contexto` no alerta diário. `app/ponto/management/commands/alertar_disputas_pendentes.py:48`.
- `anotar_contexto` na escalada e correção web. `app/ponto/management/commands/escalonar_chamados_supervisao.py:158`, `app/chamados/views.py:1394`.
- `aparar_motivo_respondido` na recepção da foto. `app/api/foto_recebida.py:127`.

Retirada da dependência do novo contexto elimina a necessidade desses escritores para a cura específica A. Integridade concorrente geral do contexto e impacto independente [nao verificado].

**Limite da prova**

Censo literal de `orfao_14h` fornecido ao coordenador. Fechamento de todos os usos indiretos pelos mapas e famílias [nao verificado]. Duas janelas de leitura excederam inadvertidamente o limite de 120 linhas. Nenhum arquivo foi escrito.

## 20/12 14:40 · sessao 93e4b7a9ee01 · - · - · origem=Ronald (tmux)

**Passivo.** Perguntas com célula e lâmpada acesa têm a porta `encerrar_orfas_pela_lampada`, condicionada à vitalidade, ausência de resposta e encerramento temporal do dia. Sem célula, o juiz devolve `None`. A porta C1 também exige que o juiz já considere a pergunta morta. A retirada automática das perguntas sem célula vivas permanece [nao verificado]. `app/chamados/reconciliador.py:343-418`, `:1372-1500`, `app/chamados/juizes.py:1004-1023`.

O escopo registrado exige prevenir a emissão falsa. Para o passivo residual, a lista nominal ao DP é compatível com a ENTRADA-DE-OBRA e a MENOS-E-MAIS. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:175-181`, `:233-238`.

**Travas.** A inversão existe na main. A declaração adquire Colaborador, a lavra mensal concorrente adquire Empresa e espera Colaborador, a declaração escreve a folga e alcança a regeneração, que solicita Empresa quando encontra cobrança viva. Forma-se o ciclo. `app/chamados/services/validacao.py:756-760`, `app/ponto/services/declarar_dia.py:188-209`, `app/ponto/services/fechamento.py:2311-2329`, `app/escala/folgas.py:353-359`, `app/ponto/portas/celula.py:267-279`.

No redesenho exclusivamente preventivo, a inversão segue como achado estrutural independente, sujeito à medição e ao critério de entrada de obra. Ocorrência efetiva e impacto em produção [nao verificado]. `CLAUDE.md:159-173`, `:233-238`.

## 20/12 14:39 · sessao bc66d81a1566 · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a leitura da auditoria e repetir a sonda | onde: app/docs/CORTES.md:744

## 1. A sonda rodou completa? [nao verificado]

**Não.** A saída fornecida registra:

- `completa=0`, `interrupcao=2`, duração de 11,52 segundos.
- 2.999 erros na etapa `auditoria`.
- `cobertura_colabs_por_etapa={}`, sem comprovação de cobertura dos 1.016 colaboradores.
- Todos os erros agrupados na chave `0`, sem atribuição individual demonstrada.

Fonte: `envelope:3` (linha JSON do DADO RASPADO).

A causa dos erros e o significado específico da interrupção permanecem [nao verificado].

**Nenhum acumulador zerado permite concluir ausência de impacto produtivo.** O corte exige impacto efetivamente medido. `app/docs/CORTES.md:744`.

## 2. Impacto por competência

Cada célula apresenta **colaboradores / dias / minutos previstos / registros sem dia forte**. NV significa [nao verificado].

| Item | 10/2026 | 11/2026 | 12/2026 |
|---|---|---|---|
| D1 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D2 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D3 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D4 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D5 | 0 efeito direto | 0 efeito direto | 0 efeito direto |
| D6 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D7 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |

Fonte: `envelope:3`, campos `medidas`, `completa` e `cobertura_colabs_por_etapa`. D5 corresponde à correção da prova de teste descrita no anexo. [nao verificado]

### Universo potencial efetivamente informado

| Universo | 10/2026 | 11/2026 | 12/2026 |
|---|---:|---:|---:|
| Colaboradores existentes | 1.016 | 1.016 | 1.016 |
| Colaborador-dias calendário | 30.480 | 31.496 | 30.480 |
| D4 — flag incompleta com login | 12 | 12 | 12 |
| D4 — colaborador-dias da coorte | 360 | 372 | 360 |

Fonte: `envelope:3`, campo `universo_limite_superior`.

### Efeito real e exposição

| Item | Efeito a medir | Universo exposto |
|---|---|---|
| D1 | Atos parciais persistidos [nao verificado] | Células, atos auditados e viradas com guarda mista. `app/ponto/services/veredito_celula.py:478-535` |
| D2 | Push enviado para chamado desfeito [nao verificado] | Chamados persistidos. `app/ponto/management/commands/detectar_ausencias.py:749-799` |
| D3 | Avisos indevidos efetivamente enviados [nao verificado] | Disputas, perguntas e órfãos regularizáveis. `app/chamados/services/disputa_emissao.py:1457-1459,2054-2086` |
| D4 | Instância alterada sobrevivendo ao rollback [nao verificado] | Os 12 colaboradores elegíveis ao sinal. `app/colaboradores/signals.py:86-102` |
| D5 | Zero efeito produtivo direto | Prova do produtor real. `app/chamados/services/fabrica_da_celula.py:180-222` |
| D6 | Mudança concreta de veto ou resposta F6 [nao verificado] | Acervo de perguntas de hora, especialmente sem dia forte. `app/chamados/services/materializacao.py:913-934` |
| D7 | Mudança de resposta do reconciliador [nao verificado] | Turnos abertos e dias submetidos ao veto posicional. `app/chamados/reconciliador.py:84-116` |

Exportações comprovadamente erradas e minutos efetivamente corrigidos permanecem [nao verificado] nas três competências. Os minutos previstos representam jornada prevista. `app/escala/utils.py:2395`.

## 3. Decisão por item

| Item | Destino |
|---|---|
| D1 | **Pendente da medida.** Preservar a atomicidade prometida pela jan3 enquanto ela integrar o contrato. `app/ponto/services/veredito_celula.py:490-535` |
| D2 | **Condição da jan3.** Impedir push de ato desfeito pelo rollback ampliado. O passivo preexistente tem obra registrada. `app/docs/BACKLOG.md:2248` |
| D3 | **Condição da jan3.** Mesma proteção para WebPush e FCM. `app/chamados/services/disputa_emissao.py:2054-2086` |
| D4 | **Condição da jan3.** Restaurar a instância nos dois caminhos de rollback. `app/ponto/services/veredito_celula.py:511-522` |
| D5 | **Sai da jan4 como item de impacto.** Permanece como prova obrigatória da jan3. `app/chamados/services/fabrica_da_celula.py:180-222` |
| D6 | **Pendente da medida.** A prova do ramo novo por tentativa é condição da jan3. `app/chamados/services/materializacao.py:926-934` |
| D7 | **Conferência estrutural obrigatória** da baixa introduzida pela jan3. Impacto produtivo independente pendente. `app/docs/CORTES.md:780-784` |

D1 e D6 continuam sem decisão quantitativa. O corte de menos de 10 colaboradores exige também ausência de exportação errada, ainda [nao verificado]. `app/docs/CORTES.md:744`.

## 4. Escopo da jan4

**Nenhum item produtivo independente aprovado pelo corte até esta rodada.** O fechamento do escopo depende da repetição da sonda. `app/docs/CORTES.md:744`.

Condições da jan3, com RED e testes propostos: [nao verificado]

- **D1 —** primeiro marco grava, segundo é recusado. RED se sobreviver qualquer escrita do dia recusado. Testar também independência dos dias do lote, ampliando `app/ponto/tests/test_veredito_view.py:194`.
- **D2 —** chamado criado seguido de rollback externo. RED se a supervisão receber seu endereço. Testar rollback e commit efetivo. `app/ponto/management/commands/detectar_ausencias.py:790-799`.
- **D3 —** repasse seguido de rollback. RED se disparar qualquer transporte. Testar commit e preservação do silenciamento. `app/chamados/services/disputa_emissao.py:2042-2086`.
- **D4 —** materialização altera onboarding, depois sofre rollback. RED se banco e instância divergirem antes do próximo dia do lote. Testar ambos os retornos. `app/colaboradores/signals.py:86-102`, `app/ponto/services/veredito_celula.py:511-522`.
- **D5 —** produtor real em dia julgado. RED se o teste passar sem alcançar a fábrica. `app/chamados/services/fabrica_da_celula.py:180-222`.
- **D6 —** pergunta legada sem dia forte, tentativa noturna na borda da competência. RED se a testemunha divergir da guarda do escritor. Ampliar `app/chamados/tests/test_dia_batida_c1.py:407`.
- **D7 —** turno noturno atravessando meia-noite. RED se o coletor atribuir marca pelo dia civil e alterar indevidamente o veto. `app/ponto/propositor.py:341-369`.

### Catraca D7

A medida estrutural retornou **47 derivações, 9 pareadores e uma ocorrência no coletor alvo**. A baixa esperada é 47 → 46, mantendo os 9 pareadores e a identidade dos sítios restantes. Conferir pelo censo real e pelo selo `app/core/tests/test_medida_turno_do_par.py:518-548`. Resultado pós-jan3 [nao verificado].

### Espera da INTERVALO

Construção antecipada somente nos arquivos sem conflito com a INTERVALO. Os arquivos comuns e o pouso da DIA esperam seu pouso. A relação exata dos arquivos comuns permanece [nao verificado]. `app/docs/CORTES.md:845`.

**Fecho:** a rodada falhou antes de entregar a medida exigida. A decisão da jan4 permanece bloqueada. `app/docs/CORTES.md:744`.

## 20/12 14:37 · sessao 73cbf7ab3e61 · DIA-FILA-ABANDONO-COMPETENCIA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: proteger o intervalo efetivo da falta sem fim | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:120

## 1. Ainda existe caminho que mexe em competência entregue?

**Sim. A falta com duração indeterminada escapa da guarda.** A proteção das faltas com intervalo fechado foi corrigida. `app/ponto/management/commands/marcar_abandono_provisorio.py:17-25,120-139`

### BLOQUEIO 1 — Falta sem fim que alcança competência entregue

O catálogo congelado declara `falta` com duração definida. Entretanto, o catálogo vigente lê o campo `fim` do cadastro, que pode receber `indeterminado` pela porta de edição de tipos de ausência. `app/ponto/catalogo/ausencias.py:88,240-251,430-435`, `app/ponto/views_tipos_ausencia.py:67-86`

**Reprodução estática pela porta real:**

1. Gravar `fim='indeterminado'` no tipo `falta`, utilizando o endpoint de cadastro existente. Esse valor é aceito e persistido. `app/ponto/urls.py:86`, `app/ponto/views_tipos_ausencia.py:76-86`, `app/ponto/services/ausencia.py:1989-2001`
2. Empresa com corte 21, competência 10 aberta e competência 11 entregue. Colaborador com turno aberto desde 19/10. Executar o comando em 24/10. O primeiro dia candidato será 20/10. `app/ponto/janelas.py:36-45`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,116-119`
3. Sem rejeitada anterior, `fim = dia`. K6 responde pela competência 10 e permite chamar `_garantir_ausencia`. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-139`
4. A porta deriva `data_fim=None`, pois o tipo está no conjunto vigente de tipos em aberto. O modelo conserva esse fim nulo. `app/ponto/services/ausencia.py:245-257,428,626-630`, `app/ponto/models.py:917-923`
5. O juiz de cobertura reconhece essa ausência como vigente também em 21/10 e nos dias posteriores. A competência 11 entregue foi alcançada pela criação autorizada exclusivamente pela competência 10. `app/ponto/turnos.py:2599-2623,2922-2938`

**O mesmo escape acontece pela reabertura.** Havendo uma rejeitada sem fim em 20/10, o ajudante transforma o retorno `None` de `derivar_data_fim` em `data`. A porta reabre a linha, cujo intervalo continua indeterminado. `app/ponto/management/commands/marcar_abandono_provisorio.py:23-25`, `app/ponto/services/ausencia.py:576-577,1542-1557`

O sinal de salvamento também alcança os dias cobertos pela ausência e solicita seu julgamento. O efeito imediato comprovável pelo código é a alteração da cobertura da cobrança em competência entregue. Alteração monetária efetiva e presença dessa configuração na produção [nao verificado]. `app/ponto/signals.py:151-164,179-183`, `app/ponto/turnos.py:2599-2607`

O bloqueio é único, com duas manifestações, criação e reabertura. Ele resulta da redução de um intervalo indeterminado a um dia na guarda do comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120`

### Demais fronteiras

| Situação | Resultado |
|---|---|
| Corte personalizado da empresa | Respeitado pela autoridade da janela, inclusive na virada dezembro/janeiro. `app/ponto/janelas.py:22-75` |
| Virada durante a execução | O limite das datas candidatas usa o `hoje` capturado inicialmente. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-43,116-119` |
| Período administrativamente reaberto, TXT vigente | K6 continua verdadeiro. `app/ponto/services/fechamento.py:1803-1823`, `app/folha/export.py:700-706` |
| TXT invalidado sem substituta | K6 responde falso. `app/folha/export.py:700-706` |
| TXT substituído por outro vigente | K6 responde pela versão mais recente. `app/folha/models.py:203-226` |
| Ausência viva sobreposta | A porta devolve a existente sem salvá-la nesse caminho. `app/ponto/services/ausencia.py:589-599` |
| Rejeitada com fim definido atravessando competências | Protegida quando qualquer competência do intervalo estiver entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:24-25,120-128` |
| Rejeitada sem fim, duração definida superior a um dia | Protegida pela derivação do fim. `app/ponto/services/ausencia.py:245-257`, `app/ponto/models.py:917-922` |
| Ausência indeterminada | Bloqueio 1. `app/ponto/turnos.py:2929-2930` |

## 2. O cache `entregues` pode envelhecer?

**A resposta de K6 está protegida contra os escritores regulares de TXT encontrados.**

- A geração pela tela trava a empresa antes de registrar a exportação. `app/folha/views.py:125-127,156-157,300-303`
- A regeneração trava a empresa antes de registrar a substituta e invalidar a anterior. `app/folha/management/commands/regerar_txt_dominio.py:64-75,123-129`
- A trava permanece durante a transação integral do comando. `app/folha/export.py:599-618`, `app/ponto/management/commands/marcar_abandono_provisorio.py:36-37`
- A edição do corte cadastral escreve a mesma linha de Empresa travada pelo comando. `app/colaboradores/views.py:575-578`, `app/colaboradores/services/estrutura.py:18-22`

A releitura do colaborador resolve o segundo bloqueio de x_8.

| Mudança entre seleção e trava | Resposta |
|---|---|
| Empresa nova fora do conjunto | Adia o colaborador e informa a mudança. `app/ponto/management/commands/marcar_abandono_provisorio.py:100-105` |
| Empresa nova já travada | Usa a empresa relida e seu corte. `app/ponto/management/commands/marcar_abandono_provisorio.py:93-97,121-125` |
| Colaborador deixa de ser elegível | Excluído pela reutilização de `ativos`. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93-99` |
| Transferência após a trava do colaborador | A transferência disputa a mesma linha, pela porta `salvar_inteiro`. `app/colaboradores/views.py:1514-1517`, `app/colaboradores/services/colaborador.py:84-91,152-161` |

Há um insumo diferente que pode envelhecer dentro do comando, o catálogo de tipos de ausência. Seu cache tem TTL de 60 segundos, e a alteração de `TipoAusencia` usa uma porta independente das travas de empresa e colaborador. Isso reforça o bloqueio 1 quando muda o significado do fim nulo. `app/ponto/catalogo/ausencias.py:257-281`, `app/ponto/services/ausencia.py:1989-2002`

Escritores externos às portas encontradas [nao verificado].

## 3. Quem escreve e quem lê

Censo dos campos alterados ou consumidos pelo caminho da obra e pelas autoridades diretamente envolvidas.

| Campo ou valor | Escritor ou derivador | Leitor |
|---|---|---|
| `Batida.timestamp`, `tipo` | `app/ponto/registro_batida.py:223-225` | Juiz do turno e corte de 72h. `app/ponto/turnos.py:292-331`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-72` |
| `Turno.data_turno`, `aberto`, `entrada` | `app/ponto/turnos.py:319-331` | Seleção e intervalo candidato. `app/ponto/management/commands/marcar_abandono_provisorio.py:65-82` |
| `Colaborador.empresa_id` | Cadastro e transferência. `app/colaboradores/views.py:1432,1516-1517` | Travas, K6, folha. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-105,121`, `app/folha/export.py:904` |
| `situacao` | Porta do desligamento. `app/colaboradores/services/desligamento.py:230` | Seleção e releitura. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93` |
| `usuario`, `onboarding_completo` | Cadastro, conclusão e reset de onboarding. `app/colaboradores/models.py:351,420-426`, `app/core/credenciais.py:150-166` | Elegibilidade. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93` |
| `nome`, `matricula_hasner` | Cadastro e numeração pelo modelo. `app/colaboradores/views.py:1430`, `app/colaboradores/models.py:427-439` | Identificação nas mensagens. `app/ponto/management/commands/marcar_abandono_provisorio.py:102,144` |
| `Empresa.dia_inicio_competencia` | `app/colaboradores/services/estrutura.py:18-22` | Autoridade de janela. `app/ponto/janelas.py:48-75` |
| `TipoAusencia.fim` | `app/ponto/views_tipos_ausencia.py:76-86`, `app/ponto/services/ausencia.py:1989-2002` | Catálogo vigente, derivação, modelo e cobertura. `app/ponto/catalogo/ausencias.py:249-251,430-435`, `app/ponto/services/ausencia.py:249`, `app/ponto/models.py:917`, `app/ponto/turnos.py:2929` |
| `Ausencia.colaborador`, `tipo`, `data`, `data_fim`, `dias_corridos` | Porta de criação, edição e modelo. `app/ponto/services/ausencia.py:627-629,783-811`, `app/ponto/models.py:909-923` | Ajudante novo, seleção da rejeitada, cobertura e sobreposição. `app/ponto/management/commands/marcar_abandono_provisorio.py:20-25`, `app/ponto/services/ausencia.py:516-547`, `app/ponto/turnos.py:2611-2623,2963-2972` |
| `Ausencia.status` | Estado inicial e `mudar_estado`. `app/ponto/services/ausencia.py:618-630,1087-1105,1160-1175` | Seleção das rejeitadas, cobertura da cobrança e folha. `app/ponto/management/commands/marcar_abandono_provisorio.py:21`, `app/ponto/turnos.py:2599-2607` |
| `minutos` | Comando fornece zero, modelo deriva minutos previstos na aprovação. `app/ponto/management/commands/marcar_abandono_provisorio.py:135`, `app/ponto/models.py:892-902` | Insumo da folha. `app/ponto/services/ausencia.py:166-186` |
| `descricao` e marcador `[ABANDONO_PROVISORIO]` | Comando fornece, porta grava ou acrescenta. `app/ponto/management/commands/marcar_abandono_provisorio.py:136`, `app/ponto/services/ausencia.py:629,1547-1549` | Auditoria e identificação das faltas nos testes. `app/ponto/services/ausencia.py:732-740`, `app/ponto/tests/test_abandono_nucleo.py:80-83` |
| `chamado_origem` | Emissores de turno aberto e seleção do comando. `app/ponto/management/commands/processar_alertas_avancados.py:131-136`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:152-155`, `app/ponto/management/commands/marcar_abandono_provisorio.py:109-113` | Porta de ausência e trilha. `app/ponto/services/ausencia.py:637-638,738` |
| `registrado_por`, bot | Comando obtém o usuário, porta grava sua autoria. `app/ponto/management/commands/marcar_abandono_provisorio.py:45-50,138`, `app/ponto/services/ausencia.py:630,732-740` | Trilha da criação e reabertura. `app/ponto/services/ausencia.py:1182-1185,1550-1552` |
| `(mes, ano)` | `competencias_do_fato` delega à janela canônica. `app/ponto/services/fechamento.py:1983-1988`, `app/ponto/services/dia_pago.py:748-765` | K6, pela competência do fim da janela. `app/ponto/management/commands/marcar_abandono_provisorio.py:121-125` |
| `ExportacaoDominio.empresa`, `mes`, `ano`, `gerado_em`, `pk` | `app/folha/models.py:174-188` | Vigência e K6. `app/folha/models.py:203-226`, `app/folha/export.py:693-706` |
| `invalidada_em`, `invalidada_motivo`, `substituida_por` | `app/folha/models.py:143-170` | K6 e histórico de exportação. `app/folha/export.py:703-706` |
| Registro de trava de empresa | `app/folha/export.py:599-618` | Porta da ausência e verificação de precedência. `app/ponto/services/ausencia.py:89-94`, `app/folha/export.py:621-642` |
| Registro de trava de colaborador | `app/chamados/models.py:3301-3306` | Portas reentrantes e testes. `app/chamados/services/trava_do_colaborador.py:55-84`, `app/ponto/services/ausencia.py:89-94` |
| `fins_rejeitadas`, `entregues`, `relidos` | Comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:17-26,93-107,120-125` | Guarda imediatamente anterior à porta. `app/ponto/management/commands/marcar_abandono_provisorio.py:126-131` |

### Contratos dos contadores

| Texto | Significado efetivo |
|---|---|
| `Candidatos` | Colaboradores encontrados com entrada suficientemente antiga, inclusive os posteriormente excluídos. `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,97-105` |
| `Ausencias criadas` / `Ausencias seriam criadas` | Linhas novas. Reabertura devolve `_criada=False`. `app/ponto/services/ausencia.py:745,754-763,1556`, `app/ponto/management/commands/marcar_abandono_provisorio.py:140-159` |
| `Dias em competencia entregue ignorados` | Pedidos por colaborador-dia recusados porque alguma competência do intervalo estimado está entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-128,148` |
| `cadastro mudou; fica para a proxima execucao` | Candidato adiado por falta da trava da empresa relida. `app/ponto/management/commands/marcar_abandono_provisorio.py:100-105` |

Os leitores textuais anteriores de C5 e C7 conservam suas expectativas de criação e candidatura. O contador renomeado é lido pelos testes de abandono. `app/ponto/tests/test_lost_update_ausencia_c5.py:392-406`, `app/ponto/tests/test_lost_update_ausencia_c7.py:91-93`, `app/ponto/tests/test_abandono_nucleo.py:127-128,158-159`

**Campo com dois significados confirmado:** `data_fim=None` pode representar dia único ou intervalo indeterminado. O juiz de cobertura distingue os casos pelo catálogo vigente. O ajudante novo colapsa ambos em um dia, produzindo o bloqueio 1. `app/ponto/turnos.py:2922-2938`, `app/ponto/management/commands/marcar_abandono_provisorio.py:24`

Censo exaustivo de todos os consumidores indiretos desses modelos [nao verificado].

## 4. Retirar `alcancado_antes` muda datas abertas?

Com fotografia estável e todas as competências envolvidas abertas, as datas candidatas e os argumentos da porta permanecem iguais. O diff remove a exceção que dispensava a consulta de entrega. `x_1_diff.patch`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,116-139`

| Caso | Resposta |
|---|---|
| Entrada diurna 19/10 às 07h, execução em 23/10 | 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:240-247` |
| Entrada 20/10 às 00h50, pertencente ao turno noturno de 19/10 | Usa 19/10 como dia do turno. `app/ponto/turnos.py:292-331`, `app/ponto/tests/test_abandono_nucleo.py:89-91` |
| Após 71h59 | Nenhuma falta. `app/ponto/tests/test_abandono_nucleo.py:85-93` |
| Exatamente 72h, caso noturno | 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:94-97` |
| Exatamente 72h, com diferença civil de apenas três dias | Ainda aguarda o requisito de quatro dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:71-80` |
| Saída para intervalo | O turno pode continuar aberto. `app/ponto/tests/test_abandono_nucleo.py:31-41` |
| Saída definitiva | O comando não cria falta. `app/ponto/tests/test_abandono_nucleo.py:43-53` |

Em intervalos mistos, preservar uma rejeitada que alcança competência entregue pode permitir criações isoladas nos dias abertos seguintes, pois o juiz de sobreposição exclui rejeitadas. Essa consequência decorre da proteção solicitada. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-139`, `app/ponto/turnos.py:2963-2972`

**Fila 1 — Fotografia temporal do candidato.** O comando lê `agora` e `hoje` separadamente, seleciona o turno antes das travas e conserva `data_e` e `dias_ausente` da seleção original. Uma saída registrada nesse intervalo pode tornar o abandono obsoleto. Trata-se de caminho preexistente, com ocorrência em produção [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-43,65-82,96-97`, `app/ponto/turnos.py:1864-1879`

## 5. Dry-run e `--apply`

**Sim, quanto à decisão e aos contadores dentro da transação, para a mesma fotografia inicial.** Ambos percorrem a mesma guarda e a mesma porta. O dry-run executa rollback ao final. `app/ponto/management/commands/marcar_abandono_provisorio.py:36,120-159`

Os consumidores registrados em `on_commit` executam após a confirmação do apply. O teste C5 verifica preservação do acervo, do bot e das trilhas no dry-run e no apply interrompido. `app/ponto/signals.py:289-318`, `app/ponto/tests/test_lost_update_ausencia_c5.py:379-411`

O bloqueio 1 existe nos dois modos. O apply consolida a alteração proibida. `app/ponto/management/commands/marcar_abandono_provisorio.py:131-159`

## 6. Os testes mordem? [nao verificado]

### Asserções modificadas

| Asserção | Veredicto |
|---|---|
| `_entregar`: competência verdadeira | Preservada, generalizada para empresa e ano. `app/ponto/tests/test_abandono_nucleo.py:99-108` |
| `_rodar_abandono`: igualdade das datas | Preservada. `app/ponto/tests/test_abandono_nucleo.py:110-115` |
| R5, competência 10 entregue em 23/10 | Preservados 21 e 22, um ignorado. Comparação textual mais estrita. `app/ponto/tests/test_abandono_nucleo.py:125-127` |
| Mesmo R5 em 24/10 | Preservados 21, 22 e 23, um ignorado. Comparação textual mais estrita. `app/ponto/tests/test_abandono_nucleo.py:126-128` |
| R5, competências 10 e 11 entregues em 23/10 | Preservados zero faltas e três ignorados. `app/ponto/tests/test_abandono_nucleo.py:149-158` |
| Mesmo R5 em 24/10 | Endureceu para zero faltas e quatro ignorados. `app/ponto/tests/test_abandono_nucleo.py:156-159` |
| Consultas sob trava | Preservadas e acrescidas de cardinalidade exata por competência. `app/ponto/tests/test_abandono_nucleo.py:153-157` |
| Duas empresas | Preservadas as datas, a ordem e a precedência. Acrescentada exigência da chamada coletiva de colaboradores. `app/ponto/tests/test_abandono_nucleo.py:226-237` |

Nenhuma dessas asserções afrouxou. A troca para `splitlines()` impede que a expectativa de `1` aceite `10`. `app/ponto/tests/test_abandono_nucleo.py:127-128,158-159`

### Selos novos

- T1 e T1b exigem igualdade completa das ausências e trilhas, zero chamadas à porta, cardinalidade de consulta e contador exato. Mordem a reabertura proibida de intervalo fechado e de fim derivado. `app/ponto/tests/test_abandono_nucleo.py:264-310`
- T1c exige proteção pelo maior fim entre rejeitadas. `app/ponto/tests/test_abandono_nucleo.py:313-318`
- T2 exige reabertura na linha original e somente duas novas faltas. `app/ponto/tests/test_abandono_nucleo.py:321-333`
- T3, T4 e T5 exigem a resposta correta após mudança cadastral pela porta real. A interposição acontece no mesmo processo e transação de teste, portanto a espera concorrente de duas conexões permanece [nao verificado]. `app/ponto/tests/test_abandono_nucleo.py:342-427`
- T6 protege corte personalizado e ano da competência. `app/ponto/tests/test_abandono_nucleo.py:430-442`

### Mutantes

O placar fornecido informa morte de M1–M8, M10, M12, M13 e M14, totalizando 12 mutantes. Informa também 38 testes verdes no controle e sete falhas no RED2. `x_4_placar.txt:1-15` [nao verificado]

Pela leitura, os três mutantes propostos que ficaram sem resultado no placar encontrariam estas asserções:

| Mutante | Asserção esperada |
|---|---|
| M9, consultar rejeitadas por dia | Uma única consulta. `app/ponto/tests/test_abandono_nucleo.py:293` |
| M11, multiplicar contador por dez | Comparação da linha inteira. `app/ponto/tests/test_abandono_nucleo.py:127-128` |
| M15, fixar corte 21 | Datas da virada com corte 3. `app/ponto/tests/test_abandono_nucleo.py:430-442` |

Execução desses três mutantes [nao verificado].

**Fila 2 — Lacunas do selo.**

- Sobrevive por inspeção o mutante que conserva `situacao='ativo'` na releitura, porém omite somente `usuario__isnull=False` ou `onboarding_completo=True`. A simulação de perda de elegibilidade cobre exclusivamente o desligamento. Execução do mutante [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93`, `app/ponto/tests/test_abandono_nucleo.py:418-427`
- TXT invalidado e competência reaberta continuam sem teste específico no comando. A autoridade K6 tem selos próprios de vigência, revogação e substituição. `app/ponto/tests/test_abandono_nucleo.py:99-442`, `app/folha/tests/test_k6_competencia_entregue.py:65-78`
- O caso de falta indeterminada permanece descoberto, já contabilizado no bloqueio 1. `app/ponto/tests/test_abandono_nucleo.py:249-333`

O anexo x_5 registra 21.003 testes verdes e ruff zero para o hash informado. Confirmação independente e execução própria [nao verificado]. `x_5_volta.txt:1` [nao verificado]

## 7. Leis e cortes

| Lei | Veredicto |
|---|---|
| L-007 | Cumpre a manutenção da porta de escrita e da autoria da ausência. `app/docs/LEIS.md:65`, `app/ponto/management/commands/marcar_abandono_provisorio.py:131-139`, `app/ponto/services/ausencia.py:732-740,1182-1185` |
| L-026 | Cumpre a janela pelo corte da empresa relida. `app/docs/LEIS.md:77`, `app/ponto/services/fechamento.py:1983-1988` |
| L-090 | Cumpre a competênc

[truncado em 20000 de 28931 caracteres]

## 20/12 14:37 · sessao bc0dda6c4706 · - · - · origem=Ronald (tmux)

- **Base:** a cópia não contém metadados Git acessíveis. A comparação direta com a main e com o hash informado em x_3 está [nao verificado]. O laudo dz2 comprova que a contagem por ação já existia naquela volta, sem demonstrar o comportamento do par na main. Quanto a B2, a dz2 omitia os avisos no sucesso e a dz4 pode repeti-los. (x_2, §6; `app/chamados/views_cobrar.py:230–244`).
- **Bloqueio:** ambos impedem o pouso pela prova de defeito no caminho da fatia e pelo descumprimento da entrega de motivo e contagem correta. (`CLAUDE.md:162–167`, `app/docs/BACKLOG.md:1499`).
- **Impacto:** medir colaboradores e competências distintos, pares conjuntamente validados cuja contagem diverge das PKs relidas e irmãs recusadas repetidamente no mesmo clique. A elegibilidade vem dos juízes existentes. (`app/chamados/views_cobrar.py:177–179`, `:230–244`, `app/chamados/models.py:3026`, `app/docs/CORTES.md:736`, `:743`). Sem dados de cliques e estados históricos, frequência, minutos e quantidade afetada [nao verificado]. As 105 perguntas censadas no BACKLOG não medem B1 ou B2. (`app/docs/BACKLOG.md:1499`).
- O corte `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foi localizado na cópia. Seu conteúdo está [nao verificado].

## 20/12 14:37 · sessao 4cedd1d8b5ae · - · - · origem=Ronald (tmux)

**CONTINUAR**, precedido da medida de impacto por classe causal. A contagem 3→2 não dispara o critério original do laço, embora a repetição das classes justifique esta leitura. `CLAUDE.md:212–218`

- B1 e B2 bloqueiam enquanto defeitos provados no caminho e na entrega obrigatória da O38, independentemente de preexistirem na main. A O38 exige motivo verdadeiro e toast único com contagem. `CLAUDE.md:162–167`, `app/docs/BACKLOG.md:1499`.
- Reduzir retirando a correção do inline compromete essa entrega. A solução localizada na origem atende MENOS-E-MAIS. `CLAUDE.md:175–180`.
- A medida exige colabs e minutos por competência, com estratificação pelo atributo causal e validação no universo da competência e na anterior. Os 105 registros históricos da O38 não medem os dois defeitos atuais. `app/docs/CORTES.md:736`, `app/docs/CORTES.md:743`, `app/docs/BACKLOG.md:1499`.
- O corte ENTRADA-E-LACO-POR-CLASSE-1912-1600 indicado no pedido não foi encontrado na cópia [nao verificado].
- N2 e N4 são limitações das provas descritas. N1 e N3 exigem determinar se existe bug alcançável pela porta pertinente que compromete a entrega da O38. A ocorrência natural e as condições efetivas de deploy permanecem [nao verificado]. A regra julga individualmente, exige prova pela porta ou dado real e bloqueia na dúvida. `CLAUDE.md:162–170`. [nao verificado]
- A entrega ainda compreende o RED do caso 25092 em sombra, competência trancada e aberta, com conferência da Batida e do carimbo, e smoke nas duas cascas. `app/docs/BACKLOG.md:1499`. Execução [nao verificado].

## 20/12 14:37 · sessao b0ea3ac7e0ac · - · - · origem=Ronald (tmux)

- **B1 também afeta o lote.** A validação indireta da segunda metade pode fazê-la aparecer como recusada por “Ja validada”, enquanto somente a primeira incrementa a contagem. A classificação admite perguntas de intervalo na classe A. A execução com ambas as referências permanece [nao verificado]. `app/chamados/services/validacao.py:1230–1283`, `app/chamados/tests/test_fila_validar_lote.py:90–91`.
- **B2 também afeta o lote.** Os avisos das irmãs desaparecem quando a principal grava. O teste comprova a recusa da irmã e um resultado de lote sem informações sobre essa recusa. `app/chamados/tests/test_validar_diz_o_desfecho.py:202–213`, `app/chamados/services/validacao.py:1274–1283`.
- **Detalhe e fio:** o aviso traduz a causa da primeira irmã para todos os IDs, podendo atribuir a mesma causa a recusas diferentes. Os retornos `nao_gravou` e `ok=False` omitem o campo `irmas`. `app/chamados/services/validacao.py:973–988`, `app/chamados/services/acoes_disputa.py:47–54`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`.

**Correção mínima proposta:** expor o mapa de desfechos por PK já recolhido pelo serviço, separar mensagem própria e avisos por dono do erro, acumular recibos por PK e realizar uma releitura final coerente pela composta e pelos juízes existentes. Aplicar a mesma unidade ao lote, preservando as guardas e o contrato das respostas HTTP. `app/chamados/services/validacao.py:130–140,882–969,1230–1283`, `app/chamados/views_cobrar.py:211–244`.

**Leitores:** inline, lote JSON, preview, Copiloto, resposta e trilha da IA, detalhe e fio. `app/templates/chamados/partials/_lista_chamados.html:149–177`, `app/chamados/views_cobrar.py:291–297,417–421`, `app/templates/chamados/partials/_lote_preview.html:6–9`, `app/templates/core/_copiloto.html:256`, `app/core/views_ia.py:181–203`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`.

**REDs:** estender a prova do par para POST inline e lote, com duas validações, duas batidas e nenhuma recusa indevida. Estender a prova de apresentação para duas principais e uma irmã recusada, exigindo uma ocorrência do aviso por PK no JSON e no toast real. Acrescentar ao teste do lote a apresentação da recusa da irmã. `app/chamados/tests/test_bug_par_projetado.py:138–153`, `app/chamados/tests/test_validar_diz_o_desfecho.py:202–213,331–381`. Execução dos REDs [nao verificado].

## 20/12 14:37 · sessao 1ea2920edfe8 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a medicao do aval e reconferir | onde: CLAUDE.md:29

## 1. Conferência das seis divergências da V1

| Nº | Divergência de x_4 | Resolvida pela V2? | Prova em x_1 |
|---|---|---|---|
| 1 | Ordem das travas atribuída à E1 | **Sim** | “Colaborador antes de Disputa, Chamado e Pergunta, por transacao, com os donos em ordem de PK” |
| 2 | Aval E4B substituído | **Sim** | “PACOTE-0612-1205 item 3 e LIBERA-E4B-0612-1550” |
| 3 | Proibição generalizada de `on_commit` | **Sim** | “nos fluxos sujeitos ao contrato do outbox” e “respeitar os usos de on_commit previstos nos desenhos aprovados” |
| 4 | Modelo de brief sem localização provada | **Sim** | “bloco CODEX item 5(a) da skill cura-e-selos, pelo rito da petrea” |
| 5 | Contagem de verificadores | **Não — DIVERGÊNCIA** | Permanece “48 verificadores, 30 com bloqueio”. |
| 6 | Definição da medida do PRONTO | **Não — NOTA** | Permanece a redação da V1. A fórmula e a janela permitem o cumprimento, com os detalhes técnicos definidos pela sessão. |

## 2. Conferência das fontes

| Referência | Vigência e fidelidade da V2 | Fonte conferida |
|---|---|---|
| E1-ORDEM-POR-TRANSACAO | **Viva. Correta.** Colaborador primeiro, ordem por transação e PK crescente. | `app/chamados/tests/test_e1_v13_ordem.py:3-7`, `app/chamados/models.py:3241-3249,3277-3306`. |
| LEIS-MADRUGADA-2711-0825, item 4 | **Viva. Correta.** O chamador adquire a trava da Empresa antes do dono, e a porta confere. | `app/docs/PROMPTS.md:3122`, `app/folha/export.py:599-618,650-665`, `app/chamados/tests/test_e4c_f5_c4_red.py:1128-1149`. |
| PACOTE-0612-1205, item 3 | **Vigente no escopo citado.** Objetivo de evitar veto silencioso e proibição de travar toda Empresa em toda regen. A escolha do mecanismo foi delegada ao Code. | x_2 `PROMPTS.md:3574`. |
| LIBERA-E4B-0612-1550 | **Correta.** Aprovou a solução técnica do outbox. O consumidor executa o recálculo em transação própria, com tratamento do veto. | `app/docs/PROMPTS.md:3591`, x_2 `RELATO.md:529`, `app/chamados/reconciliador.py:1744-1770`. |
| O-OUTBOX-CONTRATO-DE-ENTRADA | **Vivo. Correto.** Evento durável no mesmo atomic da lavra, processamento posterior pelo consumidor. | `app/docs/CORTES.md:565`, x_2 `CORTES.md:567`, `app/ponto/portas/celula.py:1557-1566`, `app/chamados/reconciliador.py:1655-1666`. |
| ATOMICIDADE-DA-PORTA | **Viva. Correta.** Transação, selo AST e prova por `TransactionTestCase`. | `app/docs/PROMPTS.md:1327`, `bin/tests/test_atomicidade_da_porta.sh:2-14,90-106`. |
| PORTA-CONFERE-TRAVA | **Viva como conduta implementada.** Obra fechada como feita. A guarda confirma a trava do dono. | x_2 `BACKLOG.md:2140`, `app/docs/CORTES.md:710`, `app/chamados/services/trava_do_colaborador.py:92-112`. |

A ressalva sobre `on_commit` é necessária e correta. Há usos expressamente previstos no FECHAMENTO-ONLINE, no E2 e no próprio registro das travas. (`app/ponto/services/fechamento.py:2184-2200,2282-2284`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:1-9`, `app/chamados/services/trava_do_colaborador.py:78-84`.)

**Nota de precisão:** O-OUTBOX-CONTRATO-DE-ENTRADA consta formalmente entre os cortes classificados como atos em `app/docs/LEIS.md:212,391`. Sua utilização como referência de desenho aprovado está correta.

## 3. Recontagem de x_3

Critério adotado: uma colheita direta de `verif_*/r.rc` por resultado, entre 19/12 às 19h e 20/12 às 14h. Referências a lançamentos, verificadores futuros e repetições narrativas foram excluídas.

| Resultado | Quantidade | Linhas do x_3 |
|---|---:|---|
| Com bloqueio | 24 | 649, 668, 673, 702, 714, 739, 900, 992, 1021, 1025, 1040, 1067, 1109, 1131, 1219, 1225, 1233, 1306, 1333, 1339, 1341, 1376, 1384, 1401 |
| Sem bloqueio | 19 | 631, 632, 675, 781, 786, 855, 859, 877, 919, 922, 923, 972, 987, 1058, 1080, 1108, 1182, 1362, 1444 |
| RC 0 sem veredito informado | 1 | 1164 |
| Não abertos | 7 | 621, 704, 910, 1013, 1135, 1291, 1313 |
| Superado, RC 9 | 1 | 1300 |
| **Total** | **52** | |

O registro adicional da pr3 confirma uma colheita às 08:14 com sete bloqueios (x_3 `RELATO:21`). Incluindo-o, temos:

- **53** retornos registrados.
- **44** laudos com veredito conhecido.
- **25 com bloqueio e 19 sem bloqueio**, respectivamente 56,8% e 43,2%.

A origem dos 48/30 no RELATO integral permanece [nao verificado].

A recorrência da escrita concorrente está demonstrada por exemplos de savepoint, releitura sob trava, inversão da ordem e efeito anterior ao commit (x_3 `RELATO:649,702,1131,1225,1306,1376`). A proporção “perto de metade” permanece [nao verificado]. [nao verificado]

**Classificação — DIVERGÊNCIA.** A cifra é apresentada como medida factual que fundamenta a conduta. Embora nenhuma condição do PRONTO dependa de atingir determinado percentual, a LEI-AKITA 8 exige correspondência entre o rótulo, a conta e o universo medido (`CLAUDE.md:29-30`, `app/docs/LEIS.md:61`). A cifra precisa ser corrigida ou retirada antes do registro.

## 4. Viabilidade do PRONTO

**Cumprível com os mecanismos de registro existentes.** A existência integral dos registros necessários para a janela histórica permanece [nao verificado].

A V2 fixa em x_1:

- Unidade de rendimento — verificadores sem bloqueio sobre o total.
- Janela — 24 horas anteriores e 24 posteriores à entrada em vigor da conduta.
- Unidade complementar — bloqueios que citam cada lei.

A sessão pode definir, pela PARADA 5, o instante de referência, as fronteiras das janelas, a identificação de chamadas distintas, o tratamento de retornos sem laudo e a contagem de citações por achado. (`.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

Existem fontes apropriadas para essa decisão técnica:

- `chamadas.log`, com identificação das chamadas e seus resultados (`bin/codex_limite_estado.py:49-79`).
- Laudos com contagem explícita de bloqueios (`.claude/skills/codex-e-agentes/SKILL.md:61-69`).
- Registro de triagem por chamada (`bin/disjuntor.py:1678-1682,1701-1728`).

**NOTA:** Recomendo contar os laudos concluídos de todas as voltas, preservando a mesma unidade nos dois períodos. O contador existente de chamadas inclui qualquer RC (`bin/codex_limite_estado.py:71-79`). As exclusões precisam constar da medida, conforme o contrato de entrada de métricas da skill (`.claude/skills/cura-e-selos/SKILL.md:16`).

## 5. Local, rito e selos

**O local existe.** O CODEX 5(a) já exige leis dos sítios tocados e conferência da ordem das travas (`.claude/skills/cura-e-selos/SKILL.md:38-45`).

**Aplica-se o rito da pétrea.** Para esta conduta, posterior ao corte de 12/12, o Codex constrói na cópia e o opus realiza a conferência final completa, com `APROVA-DIFF` antes do merge. (`CLAUDE.md:293-306`.)

**Há um detalhe de referência a observar.** O selo das regras preservadas:

- Congela as linhas existentes de CLAUDE.md e das skills em `claude_md_linhas.ref` (`bin/tests/test_claude_md_regras_preservadas.sh:116-121`).
- Mecanicamente, acusa linhas antigas que desapareceram. Uma inserção aditiva preserva essa condição (`bin/tests/test_claude_md_regras_preservadas.sh:125-128`).
- Prescreve regravar a referência no mesmo commit quando houver mudança legítima do texto por aval (`bin/tests/test_claude_md_regras_preservadas.sh:120-121`).

A atualização estritamente aditiva da referência, pelo rito existente, é compatível com a proibição de alterar selo ou teto. Preserva os critérios do próprio selo. (`bin/tests/test_claude_md_regras_preservadas.sh:116-128`.)

## 6. Confronto com os cortes vivos

- **Moratória de ferramenta.** A condição de encerramento foi satisfeita pelos pousos do comboio. O BACKLOG registra expressamente a queda da trava. (`app/docs/BACKLOG.md:1198,1530,2561,3376`.)
- **CONSTRUTOR-COM-RECORTE-1912-1620.** A independência do verificador continua exigida. A inclusão da conferência explícita das leis é compatível com esse corte e com a conferência já prevista no CODEX 5(a). (`app/docs/CORTES.md:860`, `.claude/skills/cura-e-selos/SKILL.md:38-45`.)
- **Lei nova.** A conduta aplica referências preexistentes, conforme a LEI-AKITA 4 e o objetivo de x_1. (`CLAUDE.md:21-23`.)

## DIVERGÊNCIA

**D1 — Medição afirmada sem correspondência demonstrada na fonte fornecida.** A V2 conserva os números 48/30 e a proporção aproximada por classe, apesar da divergência demonstrada na recontagem de x_3. (`CLAUDE.md:29-30`.)

**Frase corrigida:**

> Na amostra fornecida do RELATO de 19/12 19h a 20/12 14h, 25 dos 44 laudos com veredito conhecido apresentam bloqueio. Há casos comprovados de escrita concorrente, ordem de travas e efeitos fora da transação. A contagem integral e a distribuição por classe serão conferidas na fonte.

## NOTAS

- O item 6 da V1 pode ser resolvido pela PARADA 5, sem novo aval de mérito.
- A guarda `exigir_colaboradores_travados` confirma a trava. A releitura está em `donos_relidos_sob_a_trava` (`app/chamados/services/trava_do_colaborador.py:92-112`).
- Existe também `exigir_entrega_travada`, inclusive com conferência da ordem (`app/folha/export.py:650-665`).
- A execução dos selos, a autorização do atalho e o conteúdo integral dos dois laudos mencionados em x_1 permanecem [nao verificado].

Nenhuma outra divergência material identificada nas fontes examinadas.

## Parágrafo exato para a skill

> Todo brief de construtor cujo diff toca porta de escrita cita, com arquivo:linha, as leis e cortes aplicaveis: ATOMICIDADE-DA-PORTA, E1-ORDEM-POR-TRANSACAO, PORTA-CONFERE-TRAVA, LEIS-MADRUGADA-2711-0825 item 4, O-OUTBOX-CONTRATO-DE-ENTRADA e PACOTE-0612-1205 item 3 com LIBERA-E4B-0612-1550. Usa as guardas existentes onde cabem e pergunta: o cadastro usado na decisao e relido sob a trava? Respeita os usos de on_commit previstos nos desenhos aprovados. O verificador confere o diff independentemente e nomeia a lei ou corte violado nos bloqueios correspondentes.

## 20/12 14:36 · sessao 90af1b5129bd · BECO-FATIA-3-EXPORT-FORA · sonda · origem=Code

RESUMO: achado | proximo: abrir contrato e completar envelope das comps 11/12 antes do pouso | onde: app/folha/export.py:1426

## 1. Integridade da sonda

| Competência | Universo | Varridos | Erros |
|---|---:|---:|---|
| 10/2026 | 1.016 | 1.016 | Zero |
| 11/2026 | 1.016 | 1.016 | [nao verificado] |
| 12/2026 | [nao verificado] | [nao verificado] | [nao verificado] |

O envelope termina no meio de `pos_demissao_cura` da competência 11. A execução completa, o código de saída e eventual prazo excedido estão [nao verificado].

Os números abaixo são os fornecidos pelo envelope. A conferência independente do script `sonda.py` está [nao verificado]. As referências identificam os sítios correspondentes no código.

## 2. Efeito por competência e sítio

P/R = minutos previstos/realizados lavrados nos dias apontados.

| Comp. | Sítio e causa | Colabs | Dias | Minutos P/R |
|---|---|---:|---:|---:|
| 10 | Retenção acrescenta | 2 | 2 | 1.248/300 |
| 10 | Raio-X acrescenta | 2 | 2 | 1.248/300 |
| 10 | Informativo rescisão retira | 19 | 19 | 9.795/0 |
| 10 | Informativo rescisão acrescenta | 1 | 1 | 720/0 |
| 10 | Borda dispensa indevida | 10 | 10 | 5.300/2.800 |
| 10 | Prontidão — recorte inclui fora | 34 | 34 | 11.303/0 |
| 10 | Prontidão — recorte perde dentro | 6 | 79 | 56.112/53.749 |
| 11 | Informativo rescisão retira | 8 | 8 | 3.680/0 |
| 11 | Borda dispensa indevida | 8 | 8 | 4.660/1.326 |
| 11 | Demais contadores | [nao verificado] | [nao verificado] | [nao verificado] |
| 12 | Todos os sítios | [nao verificado] | [nao verificado] | [nao verificado] |

Referências dos sítios: `app/folha/export.py:1350`, `:1389`, `:1472`, `:1257`, `app/folha/fora_da_folha.py:119`, `app/folha/views.py:632`.

### IDs — competência 10

- **Retenção e Raio-X:** 866 (29/09), 993 (15/10). Mesmos dois casos. `app/folha/fora_da_folha.py:125`.
- **Borda:** 104, 408, 441, 457, 746, 929, 939, 954, 963, 977. `app/folha/export.py:1472`.
- **Informativo acrescenta:** 741 (04/10). `app/folha/export.py:1389`.
- **Informativo retira:** 228, 325, 370, 400, 417, 576, 643, 666, 667, 782, 786, 840, 863, 931, 946, 951, 955, 970, 997. `app/folha/export.py:1389`.
- **Recorte inclui fora:** 126, 138, 228, 325, 338, 367, 370, 388, 400, 417, 422, 432, 443, 576, 643, 666, 667, 698, 744, 782, 786, 840, 855, 863, 890, 931, 942, 943, 946, 951, 955, 959, 970, 997. `app/folha/export.py:1263`.
- **Recorte perde dentro:** 60, 97, 639, 741, 866, 993. `app/folha/export.py:1268`.

A mudança efetiva do percentual de prontidão permanece [nao verificado]. A função utiliza valores materializados quando disponíveis e limita o percentual a 100%. `app/folha/export.py:1222`, `:1254`, `:1281`.

### IDs — competência 11

- **Borda:** 79, 343, 518, 769, 884, 912, 981, 984. `app/folha/export.py:1472`.
- **Informativo retira:** 292, 318, 373, 427, 569, 967, 1033, 1043. `app/folha/export.py:1389`.

### Pós-demissão

| Comp. | Classe | Colabs | Dias | Minutos P/R |
|---|---|---:|---:|---:|
| 10 | Cura | 347 | 9.886 | 22.260/0 |
| 10 | DP | 11 | 310 | 19.650/6.727 |
| 11 | Cura | 400 | 11.589 | 18.900/0 |
| 11 | DP | [nao verificado] | [nao verificado] | [nao verificado] |
| 12 | Ambas | [nao verificado] | [nao verificado] | [nao verificado] |

Os 347 e 400 representam o universo classificado como cura pela sonda. O efeito individual no TXT ou na prontidão desses universos está [nao verificado]. O leitor já classifica os dias fora do vínculo. `app/escala/services/leitor_celula.py:45`, `:517`.

IDs DP da 10: **41, 279, 457, 510, 676, 681, 743, 746, 851, 890, 904**. IDs de cura constam integralmente nos respectivos campos `pos_demissao_cura.ids` do envelope.

### TXT

| Comp. | Colabs com TXT alterado, gravado | Colabs com TXT alterado, lido | Linhas retiradas/acrescentadas | TXT já entregues afetados |
|---|---|---|---|---|
| 10 | 2 — 866, 993 | 2 — mesmos IDs | 4/0 em cada leitura | [nao verificado] |
| 11 | 1 — 993 | 1 — mesmo ID | [nao verificado] | [nao verificado] |
| 12 | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |

Os casos visíveis passam de `entra` a `fora`. A montagem exclui esses colaboradores em `app/folha/export.py:829` e `:840`.

A prova de alteração de TXT já entregue exigiria a comparação com o registro vigente por empresa e competência. `app/folha/export.py:668`, `:743`, `:785`. O envelope não fornece essa prova [nao verificado].

## 3. ENTRADA-DE-OBRA

**Passa.** Somente na competência 10 há 22 colaboradores distintos com alteração efetiva na retenção ou no informativo rescisão, sendo dois na retenção e vinte no informativo. Incluindo a dispensa indevida de borda, são 32 distintos. Contagem derivada dos IDs fornecidos. `app/folha/export.py:1350`, `:1389`, `:1472`.

Dinheiro errado já exportado permanece [nao verificado]. A entrada pelo critério quantitativo está satisfeita.

## 4. Contrato da obra

| Sítio | Contrato |
|---|---|
| Retenção e informativo | `_dias_sem_decisao` consulta o juiz T4.2 `_fora` pela ata e data, conservando a lista única dos dois consumidores. `app/folha/export.py:1426`, `app/escala/services/leitor_celula.py:38` |
| Borda da demissão | Respeitar `DENTRO`, `FORA_NA_BORDA`, `POS_DEMISSAO_CURA` e `POS_DEMISSAO_DP`, inclusive o fato lavrado e a lâmpada dispensada. `app/escala/services/leitor_celula.py:15`, `:60` |
| Raio-X | Consumir a mesma classificação e os mesmos dias publicados pela retenção. `app/folha/fora_da_folha.py:119`, `app/folha/views.py:632` |
| Prontidão | Usar o vínculo julgado e os mapas de minutos da grade da célula, incluindo abonos, limite diário e denominador zero. `app/folha/export.py:1257`, `app/ponto/services/dia_pago.py:399` |

**Casos RED exigidos**

- 866 em 29/09 e 993 em 15/10 — retenção, Raio-X, classificação e linhas TXT concordam. `app/folha/export.py:1096`, `app/folha/fora_da_folha.py:125`.
- 104 em 24/09 — fato lavrado na borda conserva o dia dentro. Testar também a borda com ausência abonada e lâmpada dispensada. `app/escala/services/leitor_celula.py:60`.
- 228 em 15/10 e 741 em 04/10 — retirada e acréscimo no informativo, sem retenção do desligado. `app/folha/export.py:1380`, `:1389`.
- Pós-demissão sem batida apurável recebe cura. Com batida apurável recebe tratamento DP e conserva a ocorrência para investigação. `app/escala/services/leitor_celula.py:45`, `app/ponto/services/cartorio.py:1750`.
- 60 e 97 — prontidão conserva os dias de trabalho do recorte, com paridade entre leitura e materialização. `app/ponto/services/dia_pago.py:399`, `app/ponto/services/fechamento.py:1319`.

**Dependências de pouso** [nao verificado]

- **INTERVALO:** repetir o RED de pausa isolada e o comparativo monetário após o pouso da autoridade do intervalo. `app/folha/export.py:1286`, `:1332`.
- **COMPETENCIA:** integrar a guarda unificada da competência paga antes de liberar qualquer escrita. `app/folha/export.py:668`, `app/docs/BACKLOG.md:2546`.

**Vedação absoluta:** nenhuma regravação de competência exportada. Divergências históricas seguem para conferência do DP, usando comparação de leitura com o TXT vigente. `app/folha/export.py:743`, `:802`.

O contrato pode avançar pelo critério quantitativo demonstrado. A cobertura integral das competências 11 e 12 e o impacto sobre TXT entregues continuam [nao verificado].

## 20/12 14:34 · sessao 206aa2628603 · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: redesenhar | proximo: retirar a dependencia do contexto agregado e devolver a cura ao emissor e as portas de escrita | onde: app/chamados/services/disputa_emissao.py:758

**DECIDIDO PELA LEI CLAUDE.md:159-181 e L-123: redesenhar | contestavel.**

Os três bloqueios da or8 procedem por leitura. Dois retomam classes já encontradas na or7. O terceiro expõe uma janela que a segunda transação diminuiu, mas deixou aberta. A obra tem impacto suficiente para continuar existindo. O desenho atual necessita de revisão antes de outra volta de construção. `app/chamados/models.py:2602-2625`, `app/chamados/reconciliador.py:1885-1923`, `app/ponto/portas/celula.py:267-279`, `app/docs/BACKLOG.md:3448`.

A conferência usou exclusivamente os quatro anexos e a cópia or8. Execução independente dos contraexemplos, certificação do hash e comparação direta com a main [nao verificado].

## 1. Os três bloqueios

### A. Sobrescrita concorrente do contexto — CONFIRMADO

A trava do agregador protege contra outros agregadores. Os escritores externos podem chegar com uma instância antiga da disputa e gravar o JSON inteiro. `app/chamados/services/disputa_emissao.py:579-634`, `app/chamados/models.py:2577-2625`.

**Intercalação:**

1. O alerta carrega a disputa aberta por `gps_mock`. Nenhuma trava explícita protege essa leitura até a escrita posterior. `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48`.
2. Uma emissão toma Colaborador e Disputa, agrega as entradas A e B e cria as perguntas correspondentes. Confirma a transação. `app/chamados/services/disputa_emissao.py:579-634`, `:811-827`.
3. A saída fecha A. Outra emissão toma as mesmas travas, apresenta somente B e conserva A no histórico `entradas_denunciadas`. `app/ponto/registro_batida.py:222-229`, `app/chamados/services/disputa_emissao.py:599-634`.
4. O alerta retoma sua instância antiga. Seu `UPDATE` pode até esperar pela linha da Disputa, mas, ao executá-lo, continua utilizando o JSON antigo. Desaparecem as evidências acrescentadas nas emissões. `app/chamados/models.py:2620-2625`.
5. O callback toma Colaborador e relê as perguntas. Sem a evidência de A, a descoberta retorna vazia ou encontra somente B aberta. A continua viva no cenário sem célula e sem chamado-destino, com pai de `gps_mock`. `app/chamados/reconciliador.py:1859-1887`, `app/chamados/catalogo/premissa.py:46-68`.

O cenário permanece possível se o escritor externo ocorrer antes da segunda descoberta da or8. Adquirir Empresa e Colaborador novamente não recupera informação já sobrescrita. `app/chamados/reconciliador.py:1982-1992`.

### B. Nova entrada depois da leitura das abertas — CONFIRMADO

A trava de Colaborador usada na emissão e na retratação ainda permite que a batida de chão seja inserida por outra conexão. O teste concorrente existente comprova a visibilidade da batida enquanto seu callback espera a trava do colaborador. `app/ponto/registro_batida.py:222-229`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:494-503`.

**Intercalação:**

1. O primeiro ato encontra A fechada e uma pergunta candidata à retratação. Libera Colaborador. `app/chamados/reconciliador.py:1967-1973`.
2. O segundo ato toma Empresa e Colaborador. Captura o relógio e relê as abertas, obtendo conjunto vazio. `app/chamados/reconciliador.py:1982-1992`, `:1885-1887`.
3. Outra conexão insere B retroativa, posterior à saída de A, pertencente ao mesmo dia D e anterior ao relógio capturado. O INSERT não exige aquelas duas travas. A API admite retroatividade de até 48 horas. `app/api/hora_do_aparelho.py:63`, `:141-146`, `app/ponto/registro_batida.py:222-229`.
4. A consulta seguinte recebe os PKs denunciados e o conjunto anteriormente lido das abertas. B ainda está ausente dos parâmetros, mesmo que sua batida já esteja no histórico. D permanece candidato. `app/chamados/reconciliador.py:1888-1893`.
5. A retratação toma Disputa, Chamado e Pergunta, consulta C6, resposta, materialização e a cerca. A condição sobre entradas abertas não é conferida novamente. Grava a via terminal. `app/chamados/reconciliador.py:1910-1923`, `app/chamados/models.py:3950-3983`.

A geometria de uma primeira entrada fechada e uma segunda aberta no mesmo dia já aparece na fixture. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:260-274`.

### C. Inversão de travas na declaração de folga — CONFIRMADO

Há um detalhe adicional ao laudo x_2. A validação já adquire Colaborador antes de chegar ao ramo que aceita folga. Corrigir somente `_escrever_folga` seria tarde demais para esse produtor. `app/chamados/services/validacao.py:756-760`, `:799-800`.

| Passo | Retratação | Declaração de folga |
|---|---|---|
| 1 | Primeira descoberta sob Colaborador, seguida de liberação. | |
| 2 | | Adquire Colaborador na validação. |
| 3 | Adquire Empresa e espera Colaborador. | Mantém Colaborador. |
| 4 | Continua esperando. | Escreve a folga e alcança a regeneração das células. |
| 5 | Mantém Empresa. | A regeneração, encontrando cobrança viva, solicita Empresa. |

Referências da sequência: `app/chamados/reconciliador.py:1967-1985`, `app/chamados/services/validacao.py:589-597`, `:756-760`, `app/ponto/services/declarar_dia.py:179-193`, `app/escala/folgas.py:308`, `:353-359`, `app/ponto/portas/celula.py:267-279`.

As duas conexões formam um ciclo de espera entre travas de linha reais, adquiridas por `SELECT FOR NO KEY UPDATE`. `app/folha/export.py:612-614`, `app/chamados/models.py:3301-3306`.

A eventual vítima pode ser a retratação, que registra o erro e abandona a tentativa, ou a declaração, que pode retornar recusada. `app/chamados/reconciliador.py:1997-1998`, `app/ponto/services/declarar_dia.py:164-173`.

## 2. Origem dos defeitos e regra de bloqueio

O PRINCIPIO distingue o rito pelo caminho e o bloqueio pelo achado. Bug provado no caminho da fatia, regressão da volta, corrupção silenciosa e escrita em exportada são critérios de bloqueio. Dúvida bloqueia. `CLAUDE.md:159-168`.

| Bloqueio | Preexistência e crescimento | Critério do PRINCIPIO |
|---|---|---|
| A | A escrita integral de contexto é preexistente. A or8 acrescenta informação da qual depende a retratação, ampliando a consequência da sobrescrita. `app/chamados/models.py:2577-2625`, `app/chamados/services/disputa_emissao.py:599-634`. | **Corrupção silenciosa de dado** e bug no caminho da fatia. |
| B | A janela pertence à retratação introduzida pela obra e já estava na or7. A segunda descoberta da or8 conserva a separação entre a leitura das abertas e a escrita. `app/chamados/reconciliador.py:1885-1923`. | **Bug no caminho da fatia**, com gravação de uma retratação cuja premissa pode ser falsa. |
| C | A inversão da folga é anterior à or8. A or8 acrescenta outro participante Empresa → Colaborador e outra oportunidade de formar o ciclo. `app/ponto/portas/celula.py:267-279`, `app/chamados/reconciliador.py:1982-1985`. | **Regressão da volta**, pelo novo caminho de retratação que pode sofrer ou provocar o deadlock, além da dúvida quanto ao alcance da inversão preexistente. |

**Ressalva importante sobre C.** O mesmo gesto de registrar uma batida já possui um caminho independente que adquire Empresa e Colaborador para o mensal. `registrar_batida` aciona `_fechamento_por_evento`, que passa `serializar=True`. O mensal adquire as duas travas antes de julgar a competência. Portanto, a declaração de folga já encontra um participante capaz de fechar o ciclo nesse caminho da cópia. `app/ponto/registro_batida.py:228-229`, `:267-277`, `app/ponto/services/fechamento.py:2258-2268`, `:2334-2341`.

O delta x_4 confirma a introdução do participante específico da retratação na or8. A presença dos mesmos trechos, com as mesmas condições de execução, na main está [nao verificado].

Em particular, não atribuo à obra a invenção da inversão da folga. A regressão demonstrada pela or8 está na composição nova com a retratação. `app/ponto/services/declarar_dia.py:188-193`, `app/chamados/reconciliador.py:1982-1998`.

Dinheiro errado, alteração efetiva em competência exportada, deadlock efetivamente ocorrido e incidência desses três entrelaçamentos na frota [nao verificado].

A corrida direta da exportação apontada na or7 fica protegida no desenho da or8 pela aquisição de Empresa antes da cerca. Essa proteção precisa continuar valendo em qualquer desenho que preserve a retratação. `app/chamados/reconciliador.py:1982-1995`, `app/chamados/services/fio.py:1711-1765`.

## 3. QUANTO AFETA

### Impacto da obra original

O registro de 17/12 contém:

- **26 colaboradores** com o problema.
- **43 perguntas vivas com par noturno**.
- Um caso individual documentado, pergunta 52340, do dia 31/10, com o par 142873 → 143189.

`app/docs/BACKLOG.md:3448`.

O laudo x_3 também relata diferenças de pertencimento entre os pareadores, com 1.705 entradas exclusivas do cru e 697 exclusivas da autoridade histórica. A distribuição por colaborador e dia está [nao verificado].

As 43 perguntas não permitem determinar quantos pares distintos de colaborador e dia existem. Quantidade exata de dias, minutos por competência e impacto atualizado em 20/12 [nao verificado].

Também não há prova de que as 43 seriam automaticamente retiradas pela or8. A retratação exige evidência de PK, elegibilidade da pergunta e passagem pela cerca. `app/chamados/reconciliador.py:1861-1893`, `:1916-1924`.

A medida registrada de 26 pessoas supera o limite de dez da ENTRADA-DE-OBRA. Existe fundamento para a obra de prevenção da cobrança indevida. `CLAUDE.md:233-238`, `app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:3448`.

O identificador exato `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foi localizado nos quatro documentos vivos pesquisados. Seu texto específico está [nao verificado]. Aplico o LACO-MEDE-IMPACTO localizado em `app/docs/CORTES.md:736` e a cura por classe da L-123 em `app/docs/LEIS.md:146`.

### Contagens de leitura para as três janelas

| Janela | Contagem de exposição pela autoridade existente |
|---|---|
| A — contexto | Disputas abertas alcançadas pelos escritores de alerta, N3, correção e foto, contendo perguntas `orfao_14h` vivas e evidência compartilhada. Contar disputas, colaboradores e dias, destacando perguntas sem célula e sem chamado-destino. `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48`, `app/chamados/reconciliador.py:1861-1887`. |
| B — nova entrada | Colaborador-dia com pergunta `orfao_14h`, entrada denunciada fechada e outra entrada aberta no mesmo dia pela autoridade histórica. Examinar também perguntas com decisão `entrada_fechada` e entrada aberta posterior. `app/chamados/reconciliador.py:1885-1893`, `:1921-1923`, `app/ponto/utils_turno_orfao.py:9-16`. |
| C — travas | Colaboradores que simultaneamente pertencem ao universo de candidatas à retratação e possuem declaração de folga capaz de provocar relavra com cobrança viva de batida. Contar colaboradores, empresas e dias. `app/chamados/reconciliador.py:1861-1893`, `app/ponto/services/declarar_dia.py:188-193`, `app/ponto/services/cartorio.py:133-156`. |

Essas contagens mediriam exposição. O número de sobrescritas já consumadas, a ordem efetiva de commits e a quantidade de deadlocks não podem ser demonstrados por uma fotografia atual dos registros. Resultados dessas medições [nao verificado]. A lei manda medir pela função real, conforme `CLAUDE.md:25-27` e `app/docs/LEIS.md:61`.

### Em B, a pergunta se perde para sempre?

**Não.** A via `motivo_retratado` exclui a pergunta antiga do domínio da identidade do fato, permitindo que outra pergunta nasça pelo mesmo motivo e dia. Essa exclusão também existe no dedup da emissão e no índice da identidade. `app/chamados/models.py:2988-2992`, `:3394-3404`, `:4434-4440`, `app/chamados/services/disputa_emissao.py:438-450`.

Uma emissão posterior volta a gerar perguntas mesmo quando o motivo já existe na disputa. Se B for denunciada e passar pelas guardas, uma nova pergunta pode nascer. `app/chamados/services/disputa_emissao.py:758-785`, `:811-827`.

Há condições para isso. A entrada precisa alcançar o universo da detecção e não ser silenciada pelas demais guardas, entre elas a faixa de horas e a justificativa pendente. `app/ponto/utils_turno_orfao.py:31-64`, `app/chamados/detector_anomalias.py:29-53`.

Portanto, a perda definitiva da possibilidade de cobrança não procede. O carimbo indevido da pergunta antiga continua sendo uma alteração incorreta. A ocorrência garantida de uma próxima emissão apta está [nao verificado].

## 4. Comparação com os bloqueios da or7

| or8 | Mesma classe da or7? | Trecho determinante |
|---|---|---|
| A | **Sim.** Perda da associação necessária à retratação. | x_3 B1: “Outra emissão pode substituí-la antes dessa leitura”. x_1 A1: “Uma anotação concorrente pode apagar a evidência preservada pela or8”. `app/chamados/services/disputa_emissao.py:599-634`, `app/chamados/models.py:2620-2625`. |
| B | **Não, como causa imediata.** É outra janela da mesma família de concorrência. | x_3 B1 descreve perda de testemunha por atualização do contexto. x_1 A2 coloca a mudança do fato real depois da leitura das abertas. `app/chamados/reconciliador.py:1872-1893`. |
| C | **Sim, como classe de ordem e alcance das travas.** | x_3 B2: “A retratação nova pode atravessar a entrega da competência”. x_2 B-OR8-1: “A declaração de folga conserva a ordem inversa”. `app/chamados/services/fio.py:1733-1737`, `app/chamados/reconciliador.py:1982-1985`, `app/ponto/portas/celula.py:267-279`. |

A or8 resolveu a substituição de evidência pelo próprio agregador e introduziu a serialização direta com a entrega. Os bloqueios sobreviventes mostram que as curas alcançaram participantes específicos, enquanto outros escritores e outras composições ficaram fora. `app/chamados/services/disputa_emissao.py:595-634`, `app/chamados/models.py:2602-2625`, `app/chamados/reconciliador.py:1982-1992`.

## 5. Escolha do caminho

### CONTINUAR com a or9 sobre o desenho atual

Seria necessário corrigir os escritores de contexto, fechar a concorrência com a inserção de Batida, preservar a associação individual da evidência e corrigir a aquisição invertida de travas. A correção de qualquer um desses pontos isoladamente deixa os demais contraexemplos. `app/chamados/models.py:2422-2438`, `:2577-2625`, `app/chamados/reconciliador.py:1872-1923`, `app/ponto/registro_batida.py:222-229`, `app/ponto/portas/celula.py:267-279`.

Pesa ainda o crescimento indefinido de `entradas_denunciadas`, cuja evidência antiga pode atingir uma pergunta posterior da fábrica pelo simples compartilhamento de dia. `app/chamados/services/disputa_emissao.py:599-634`, `app/chamados/services/fabrica_da_celula.py:139-175`, `app/chamados/reconciliador.py:1872-1893`.

**Descarto continuar por remendos nesse desenho**, pela exigência de cura na origem e por classe. `CLAUDE.md:11-24`, `app/docs/LEIS.md:146`.

### REDUZIR à prevenção da emissão

Há um recorte reconhecível que corresponde diretamente ao registro da obra:

- Detector consulta a geometria histórica.
- Emissor descarta evidência que já perdeu sua premissa.
- As APIs devolvem os motivos efetivamente emitidos.
- A classe da pergunta falsa é prevenida na origem.

`app/docs/BACKLOG.md:3448`, `app/ponto/utils_turno_orfao.py:9-42`, `app/chamados/services/disputa_emissao.py:758-835`, `app/api/views.py:759-814`, `app/api/views_core.py:748-803`.

Esse recorte pode dispensar `entradas_denunciadas`, a retratação nova e seus dois atos. Pesa contra a redução imediata o contraexemplo em que o emissor lê A aberta e a saída é confirmada antes de a pergunta nascer. O teste existente foi construído precisamente para essa concorrência. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470-516`.

Reduzir ao caso comum e declarar a classe curada deixaria esse caso no próprio emissor. O PRINCIPIO exige que o bug provado no caminho da fatia seja enfrentado. `CLAUDE.md:163-168`.

### REDESENHAR — escolha

O primeiro objetivo do redesenho deve ser recuperar a simplicidade do recorte preventivo, com a proteção concorrente na origem. A parte que pretende retirar automaticamente perguntas persistidas deve usar a identidade e a autoridade reais de cada pergunta. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:11-24`, `app/docs/LEIS.md:65`.

**Um desenho sem contexto histórico agregado e sem segunda descoberta é sustentável como direção, com as seguintes condições.**

1. A emissão continua lendo a autoridade histórica sob sua guarda existente. A janela entre essa leitura e o nascimento precisa ser enfrentada na origem da mudança do fato. `app/chamados/services/disputa_emissao.py:707-734`, `:758-796`, `app/ponto/registro_batida.py:222-229`.
2. A retirada de uma pergunta persistida pela ata utiliza as autoridades já existentes de lâmpada, vitalidade e veredito. `app/chamados/reconciliador.py:344-418`, `:1372-1418`.
3. A pergunta sem célula exige prova de associação ao fato particular. O motivo `orfao_14h` também é utilizado pela fábrica e para saída sem entrada. A ausência genérica de entrada aberta no dia não basta para retratar todas essas perguntas. `app/api/views.py:627-650`, `app/chamados/services/fabrica_da_celula.py:139-176`, `app/chamados/reconciliador.py:371-404`.
4. Se permanecer necessária uma retirada automática sob Empresa e Colaborador, usar um único ato pós-commit, relendo a empresa sob as travas na ordem existente, como faz `_colaborador_do_evento_travado`. Isso elimina a primeira descoberta transacional da or8. `app/ponto/services/fechamento.py:2323-2341`.

O quarto ponto, isoladamente, não resolve a corrida da inserção. Para obter serialização real, todas as mutações pertinentes do fato teriam de participar da proteção. A criação de Batida constitui a exceção demonstrada, e a lei preserva o registro de chão. `app/ponto/registro_batida.py:222-241`, `CLAUDE.md:120-121`.

Não está demonstrada uma associação individual já disponível para toda pergunta da família MARCO. O campo `batida_origem` tem semântica reservada à família BATIDA. Apropriá-lo para guardar a testemunha de `orfao_14h` exige revisão de contrato. `app/chamados/catalogo/motivos.py:34`, `app/chamados/models.py:3038-3045`.

A proposta de redesenho, portanto, mantém a prevenção como núcleo. A retirada automática do passivo sem célula fica condicionada à prova da associação e da concorrência pela porta real. Os casos medidos permanecem na lista nominal de tratamento do DP enquanto essa retirada não estiver certificada, conforme o tratamento por dono e horizonte. `app/docs/LEIS.md:124`, `:147`, `app/docs/BACKLOG.md:3448`.

Comprovação integral de um desenho que simultaneamente dispense a evidência agregada, preserve toda retirada automática sem célula e feche a concorrência sem comprometer a batida de chão [nao verificado].

## 6. Menores curas na origem e REDs

Estes são os conjuntos mínimos identificados caso a respectiva operação permaneça na fatia. Todos os REDs abaixo são especificações de testes cuja falha é prevista pela leitura. Execução [nao verificado]. [nao verificado]

### A. Escrita concorrente do contexto

**Cura da classe:** fazer os escritores releem o estado corrente dentro de um atomic sob a guarda existente Colaborador → Disputa, preservando a semântica de primeira anotação, renovação e retirada de motivo.

| Sítio | Mudança |
|---|---|
| `app/chamados/models.py:2577-2607` | `anotar_contexto` decide e grava sobre o contexto relido. |
| `app/chamados/models.py:2620-2625` | `renovar_contexto` decide e grava sobre o contexto relido. |
| `app/chamados/models.py:2422-2438` | `aparar_motivo_respondido` relê motivos e contexto antes de retirar a chave. |
| `app/api/foto_recebida.py:117-129` | Confere novamente a vitalidade das perguntas de foto sob a mesma proteção que a retirada. |

Guarda existente: `app/chamados/models.py:3240-3308`.

**Chamadores da classe encontrados:**

- Alerta diário — `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48`.
- Escalonamento N3 — `app/ponto/management/commands/escalonar_chamados_supervisao.py:132-162`.
- Correção web — `app/chamados/views.py:1365-1392`, `app/cha

[truncado em 20000 de 30740 caracteres]

## 20/12 14:34 · sessao ef1e49e9facb · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: continuar | proximo: medir o impacto e fechar a filiacao empresarial sob trava | onde: app/escala/services/cadastro_realidade.py:545

## 1. O bloqueio da m5 procede?

**SIM.** A m5 protege o cadastro da empresa, mas deixa a filiação empresarial do colaborador mudar entre duas consultas do predicado do beco. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–121`, `app/escala/services/cadastro_realidade.py:538–552`)

### Intercalação

Considere A com corte 21 e outubro pago exclusivamente por marca, B com corte 15 e novembro aberto, e C com um beco válido em 18/10.

| Passo | Pauta | Escritor cadastral |
|---|---|---|
| 1 | Trava A com `FOR NO KEY UPDATE`, relê Empresa e consulta K10 para outubro. | |
| 2 | Seleciona a célula de C enquanto ele pertence a A. Conserva PK, dia e janela. | |
| 3 | Continua segurando A. | `salvar_inteiro` trava C, altera `empresa_id` para B e confirma a transação. |
| 4 | Carrega C exclusivamente pelo PK. Recebe C pertencente a B. | |
| 5 | A tarefa do dia consulta a competência pela empresa atual de C. A janela do beco continua sendo a de A. | |
| 6 | Se o restante do predicado permanecer verdadeiro, escreve a pauta ancorada em A/outubro. | |

Travas e leituras de cada lado:

- Passos 1–2: `app/folha/export.py:599–618`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–121`, `app/escala/services/cadastro_realidade.py:538–542`.
- Passo 3: `app/colaboradores/views.py:1432`, `:1457–1464`, `app/colaboradores/services/colaborador.py:72–91`, `:152–160`.
- Passos 4–5: `app/escala/services/cadastro_realidade.py:545–560`, `app/chamados/services/tarefa_do_dia.py:608–624`.
- Passo 6: `app/escala/services/cadastro_realidade.py:579–608`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125–158`.

A trava de A protege alterações na própria linha de Empresa. A transferência modifica a linha de C e pode confirmar enquanto A permanece travada. (`app/folha/export.py:611–618`, `app/colaboradores/services/colaborador.py:84–91`, `:152–160`)

### O que sai errado?

| Objeto | Efeito |
|---|---|
| Pauta | Cabeça e filha contendo colaborador e dia atribuídos à empresa e competência indevidas. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:131–158` |
| Dinheiro | Nenhuma escrita monetária direta por esse gesto. `app/pautas/services.py:175–212` |
| Exportada | Nenhuma alteração direta do TXT. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149–160` |
| Célula | O predicado consulta a célula e suas autoridades. `app/escala/services/cadastro_realidade.py:538–608` |
| Efeito financeiro posterior por atuação do DP | [nao verificado] |

**A pauta errada permanece.** A reexecução encontra a cabeça existente pela âncora e considera o ato idempotente, inclusive quando a pauta já foi feita. A reversão explícita cancela as pautas registradas no manifesto, preservando a trilha, e pula as já feitas pelo destinatário. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:55–73`, `:140–148`, `app/pautas/services.py:303–321`)

A reprodução concorrente integral permanece [nao verificado].

## 2. Origem e classificação pelo PRINCÍPIO (7b)

**O alcance cresce com a obra.**

O laudo m4 e sua leitura comparada registram a existência anterior da pauta de folga para competências exportadas. A obra amplia essa entrada mediante K10, incluindo competências exclusivamente marcadas como pagas fora do sistema. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:108–121`, `app/folha/services/competencia_paga.py:52–68`, anexo x_3, seção 2)

Há duas situações:

- A com TXT vigente. O mecanismo é compatível com uma janela preexistente. A identidade exata dessa intercalação na main está [nao verificado].
- A somente marcada. O caminho da pauta passa a alcançar esse universo pela obra. (`app/folha/services/competencia_paga.py:64–68`)

**BLOQUEIA pelo PRINCÍPIO (7b)** por mistura silenciosa de dados e defeito no caminho da fatia com escritor cadastral de produção identificado. Mesmo uma confirmação posterior de que parte da janela existia na main manteria aplicável esse ramo do portão. (`CLAUDE.md:162–167`, `app/colaboradores/views.py:1432`, `:1461`)

## 3. QUANTO AFETA — LACO-MEDE-IMPACTO

A ocorrência depende da combinação de cinco condições.

- A competência de origem estar paga.
- Existir célula candidata ao beco.
- Ocorrer transferência empresarial no intervalo das leituras.
- O predicado continuar verdadeiro com o cadastro relido.
- Ainda existir possibilidade de escrever a pauta daquela âncora.

(`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:108–148`, `app/escala/services/cadastro_realidade.py:538–597`)

A medida somente de leitura deve percorrer as competências pela janela existente, consultar K10 e executar `dias_folga_nao_definida_sem_porta` ou o próprio comando em modo seco. (`app/ponto/janelas.py:48–72`, `app/folha/services/competencia_paga.py:23–35`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:120–150`)

| Medida por empresa e competência | Resultado disponível |
|---|---|
| Colaboradores distintos com beco nas competências pagas por TXT | [nao verificado] |
| Colaboradores distintos com beco nas competências somente marcadas | [nao verificado] |
| Pares colaborador-dia nos dois universos | [nao verificado] |
| Pautas existentes com filiação empresarial divergente | [nao verificado] |
| Transferências ocorridas durante a janela crítica | [nao verificado] |
| Minutos efetivamente afetados | [nao verificado] |

O predicado entrega colaboradores e dias. A escrita da pauta não altera minutos gravados diretamente. A medida de minutos associados aos dias exigiria consultar a lavratura existente. (`app/escala/services/cadastro_realidade.py:597–608`, `app/pautas/services.py:175–212`, `app/docs/LEIS.md:115`)

Uma contagem cadastral atual mede exposição. A incidência histórica da corrida depende de evidência temporal da transferência e da execução da pauta, indisponível neste pedido. [nao verificado]

Os números 1.134 e 620 mencionados no aval pertencem à medida prevista para a obra. A quantificação deste defeito específico continua [nao verificado]. (`app/docs/CORTES.md:636`)

O limite de redução exige menos de dez colaboradores e nenhuma exportada errada. Essa condição permanece sem prova. (`app/docs/CORTES.md:736`, `CLAUDE.md:233–238`)

## 4. Mesma classe dos bloqueios da m4?

**SIM.** A classe comum é a alimentação cadastral da decisão de escrita sem garantir sua consistência sob as travas pertinentes. (`app/docs/LEIS.md:146`)

| Laudo | Trecho determinante |
|---|---|
| m4, B1 | “O consumidor usa o zero anteriormente carregado, pula a HE e baixa o evento.” `app/chamados/reconciliador.py:1721` na m4, conforme x_2 |
| m4, B2 | “A consulta K10 e a criação da ausência continuam usando essa instância.” `app/ponto/management/commands/marcar_abandono_provisorio.py:99–105` |
| m4, B3 | “A pauta toma a trava e utiliza o corte antigo.” `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–117` na m4, conforme x_2 |
| m5, bloqueio novo | “A segunda consulta carrega C já pertencente a B. A janela conservada continua sendo a de A.” `app/escala/services/cadastro_realidade.py:545–552` |

B1 e B3 foram tratados na m5. O bloqueio novo é especialmente próximo de B2, pois ambos misturam a competência de uma empresa com a filiação atual do colaborador em outra. (`app/chamados/reconciliador.py:1722–1730`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–121`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99–105`)

O gatilho literal da PARADA 3(c) presente nesta cópia usa repetição do arquivo sem queda dos bloqueios ou repetição dos testes vermelhos. Os anexos mostram arquivos diferentes e queda de três para um bloqueio. O corte `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foi localizado nesta cópia, portanto seu teor literal está [nao verificado]. (`CLAUDE.md:212–219`, anexos x_1 e x_2) [nao verificado]

## 5. Caminho

**DECIDIDO PELA LEI L-001, L-002 e L-123 — CONTINUAR | contestável, condicionado à medida do impacto.** (`app/docs/LEIS.md:59–60`, `:146`, `app/docs/CORTES.md:736`)

A origem do defeito é identificável. Já existem a autoridade de pagamento, a autoridade da janela e as portas de trava e releitura necessárias à cura. (`app/folha/services/competencia_paga.py:23–68`, `app/ponto/janelas.py:48–72`, `app/chamados/services/trava_do_colaborador.py:103–123`)

A próxima intervenção deve fechar a classe inteira nos consumidores alcançados pela obra, incorporando o censo abaixo à junção e aos lotes restantes. O BACKLOG exige a migração integral no pouso. (`app/docs/BACKLOG.md:2546`)

**O que pesa contra continuar**

- A repetição da classe após duas curas pontuais. (`app/escala/services/cadastro_realidade.py:538–552`, `app/ponto/management/commands/marcar_abandono_provisorio.py:72–105`)
- O custo de manter a precedência de travas nas operações em lote. (`app/folha/export.py:650–665`)
- A existência de consumidores reservados para outros lotes e obras. (anexo x_4, D8, `app/docs/BACKLOG.md:2546`)
- Impacto produtivo ainda [nao verificado].

Se a medida exigida demonstrar o enquadramento abaixo do limite, a saída prevista pela lei é reduzir os casos residuais a cadastro, aviso ou lista ao DP. (`app/docs/CORTES.md:736`, `CLAUDE.md:233–238`)

## 6. Menor cura na origem

### Mudanças necessárias

1. Em `app/escala/services/cadastro_realidade.py:538–545`, conservar a empresa esperada de cada célula na primeira carga. A segunda carga deve conferir filiação e atividade. Em lote multiempresa, a comparação precisa ser por célula e empresa esperada.

2. No caminho de escrita da pauta, adquirir as travas dos colaboradores candidatos em ordem crescente, depois da trava da Empresa e antes da carga definitiva. Reutilizar `PerguntaDisputa.trava_na_ordem` e `donos_relidos_sob_a_trava`. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–121`, `app/chamados/models.py:3239`, `:3301–3306`, `app/chamados/services/trava_do_colaborador.py:103–123`)

3. Excluir os colaboradores que já tenham mudado de empresa ou deixado de estar ativos antes da aquisição. Manter as travas dos restantes até a confirmação das pautas. A guarda de precedência já existe em `app/folha/export.py:650–665`.

Filtrar somente a segunda consulta elimina a intercalação exata denunciada. Ainda seria possível transferir o colaborador após aquela consulta e antes da escrita. A trava dos donos fecha também essa variante. (`app/escala/services/cadastro_realidade.py:545–552`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121–158`)

### Quem mais lê o mesmo predicado

| Consumidor | Consequência |
|---|---|
| Pauta DP | Filiação confirmada sob trava até a escrita. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121–158` |
| Lista C11 do admin | Beneficia-se da conferência de filiação na segunda carga. Continua sendo leitura. `app/escala/services/cadastro_realidade.py:612–641`, `:1099–1105` |
| Reatar beco ao limbo | Beneficia-se da mesma conferência, mas precisa reconferir filiação e competência na fronteira de sua própria escrita. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–118` |

### RED proposto — T6d

Ampliar `PautaFolgaCadastroConcorrenteTest`, reutilizando as duas conexões e a confirmação de PIDs da testemunha existente. (`app/folha/tests/test_consumidores_competencia_paga.py:60–78`, `:584–605`)

- A, corte 21, outubro pago somente por marca.
- B, corte 15, novembro aberto.
- C em A com beco válido em 18/10, confirmado primeiro pelo predicado real.
- Intercalar o escritor cadastral **imediatamente depois da materialização das células em 538–542 e antes da carga dos colaboradores em 545**.
- Confirmar a transferência A→B na segunda conexão.
- Executar o comando real e exigir zero cabeça, zero filha e nenhum manifesto de reversão produzido nesse caso.
- Controle com B/novembro pago, exigindo a pauta na competência correta.

A asserção de ausência da pauta de A é a mordida sobre `app/escala/services/cadastro_realidade.py:545–552` e `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149–158`.

Uma segunda variante deve tentar transferir C depois de sua releitura protegida e antes da escrita da pauta, comprovando que o escritor espera a liberação da trava de C. (`app/colaboradores/services/colaborador.py:84–91`)

Execução do RED e produção integral do beco pelas portas reais [nao verificado].

## 7. Censo dos sítios ainda descobertos pela m5 e pelo brief m6

### Escritas e decisões anteriores à trava

| Sítio | Achado |
|---|---|
| **Abandono B2** | C anterior à trava determina K10 e a falta. Reservado à junção e explicitamente fora de m6. `app/ponto/management/commands/marcar_abandono_provisorio.py:42–78`, `:96–112` |
| **Pauta de folga** | Novo bloqueio confirmado. `app/escala/services/cadastro_realidade.py:538–552` |
| **Reatar beco ao limbo** | Seleciona o beco nas competências abertas e depois trava C e Chamado, reconferindo somente o pai na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–118` |
| Lavrador de HE | Seleciona competência e cadastro antes da apuração. Janela, limite e candidatos antecedem as travas de decisão e retrato. `app/ponto/management/commands/lavrar_he_pendente.py:31–38`, `app/ponto/services/he_pendente_lavrado.py:192–235`, `:268–283` |
| Revogação de recusa automática | Recebe limite e minutos externos, trava o dono e utiliza os valores recebidos. `app/ponto/portas/he.py:517–563` |
| Relavra parcial de HE | Utiliza empresa e janela recebidas antes da trava do retrato. `app/ponto/services/he_pendente_lavrado.py:286–301` |
| Cartório | Escolhe E pelo C recebido, toma E→C e relê células. Consultas posteriores utilizam a empresa da instância anterior. D8 reserva esse arquivo. `app/ponto/services/cartorio.py:1055–1113`, `:1296–1313`, `:1409–1417` |
| Encerramento humano de chamado | Consulta competência antes da trava de C na escrita de estado. D8 reserva esse arquivo. `app/chamados/models.py:180–203`, `:325–337`, `:397–416` |
| Reuso do fio | Veto anterior à aquisição da trava pela porta de escrita. D8 reserva esse arquivo. `app/chamados/services/fio.py:1339–1345`, `:1391–1414` |

Os sítios do cartório e do fio precisam entrar na conferência da junção. O próprio corte da competência paga condiciona o pouso à passagem da espinha por `chamados/models.py` e `fio.py`. (`app/docs/CORTES.md:636`, `app/docs/BACKLOG.md:2546`)

### Sítios adjacentes identificados

| Sítio | Achado |
|---|---|
| Selo de leitores de HE | Examina ativação antes da trava E e conserva a instância anterior na apuração e lavra. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–60` |
| Pauta pago versus devido | Fotografa empresa e competência antes da trava C. A conferência posterior protege o gravado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102–137`, `:163–168`, `:198–208` |
| Vigia seco da ponta pequena | Carrega empresa, limite e colaboradores antes da consulta seca. `app/ponto/management/commands/recusar_ponta_pequena.py:56–100` |
| Aplicação COL900 | Prepara a reversão pela resposta de K9 antes do ato. A m6 reconfere a escrita da célula, mas a intercalação exata da preparação permanece [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:56–89` |
| Outras guardas do fio | Memoizam empresa e veredito no escopo. Precedência das travas em todos os chamadores [nao verificado]. `app/chamados/services/fio.py:1702–1736`, `:1810–1825` |

A cobrança, a central de HE e a seleção de competências ainda apresentam leituras cadastrais sujeitas a mudanças concorrentes. São leitores ou seletores de operações posteriores. (`app/chamados/services/cobranca_folha.py:62–70`, `app/ponto/services/gestao_he.py:469–494`, `app/ponto/services/he_pendente_lavrado.py:330–346`)

O m6 declara cobertura da regeneração, edição e reversão de célula, universo de competências protegidas, exportação pela tela e fechamento em lote. A cura efetiva desses caminhos permanece [nao verificado], pois o anexo x_4 descreve construção em voo.

Exaustividade para além dos consumidores localizados [nao verificado].

## 8. FILAS 8, 9 e 10

| Fila | Obrigatória antes do pouso? | [nao verificado]
|---|---|
| **8 — aquisição tardia de Empresa** | Permanece em fila pela evidência disponível. A porta admite inversão sob atomic ancestral, mas os chamadores de produção identificados chegam pelo consumidor ordinário ou efeito pós-commit. Chamador produtivo com C previamente travado [nao verificado]. `app/ponto/services/fechamento.py:2261–2343`, `app/chamados/management/commands/consumir_eventos_celula.py:17–31` |
| **9 — espera de empresas com limite zero** | Obrigatória a conferência da regressão antes do pouso. A aquisição adicional é comprovada e necessária à cura de B1. A degradação efetiva da drenagem permanece [nao verificado]. Os contadores existentes permitem medir pendentes, idade e mortos. `app/chamados/reconciliador.py:1544–1576`, `:1696`, `:1725`, `:1749`, `app/chamados/management/commands/consumir_eventos_celula.py:32–38` |
| **10 — dublês residuais** | **Sim, quanto aos resíduos comprovadamente órfãos da volta.** O PRINCÍPIO determina sua retirada no mesmo marco. Preservar as asserções e os dublês que ainda tenham uso. `CLAUDE.md:168`, `app/chamados/tests/test_os6_relogio_memoria.py:749–750`, `app/ponto/tests/test_e4b_c5_sem_banco.py:243–248`, `app/ponto/tests/test_os6_turno_aberto_saida.py:468`, `:520` |

Caso a junção introduza um chamador real que concretize a FILA 8, ela passa ao portão de bloqueio. A FILA 9 exige a mesma classificação se for demonstrada regressão de drenagem. (`CLAUDE.md:162–174`)

**Conclusão:** manter o bloqueio da m5, medir o alcance, fechar a filiação empresarial na origem e levar os demais sítios da classe à certificação da obra inteira. (`CLAUDE.md:162–174`, `app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:2546`)

Leitura exclusivamente estática, sem alterações de arquivos. Hash independente, execução dos testes e impacto em produção [nao verificado]. Um dos explorers excedeu a janela de 120 linhas numa leitura de `app/escala/services/cadastro_realidade.py:492–642`, sem justificativa prévia, em desacordo com a dieta solicitada.

_5679 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
