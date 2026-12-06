# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 12:33** · publicado em **06/12/2026 12:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 12:33 · sessao fc2f49097321 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · censo · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a pergunta de desenho (2) na vez da obra | onde: app/docs/RELATO.md:3427
leis lidas: app/docs/LEIS.md:60,65,71,95,117,122,125,128,129,138,145,149,151,155 | app/docs/CORTES.md:403,638,649 | app/docs/PROMPTS.md:158,1184,2872,2905,2908,2940 | app/docs/RELATO.md:3405,3413,3416,3427,3468 | .claude/skills/crons-e-tabuleiro/SKILL.md:11 | CLAUDE.md:174

## 1. Mapa curto

**Hoje, na árvore disponível**, quando já existe chamado elegível de um dia só com batida sem par, `criar_disputa_a_partir_de_chamados_orfaos` pode reaproveitar ou abrir uma disputa e emitir a pergunta genérica S84b. A via por ata exige chamado `batida_ausente` de dia passado com marcos tipados. O resto segue à via genérica, que agrupa por entrada de origem ou usa a data do contexto quando não encontra origem. Ambas as saídas consultam `classificar_falta` e passam pela porta `PerguntaDisputa.abrir`. [app/chamados/services/disputa_emissao.py:736](app/chamados/services/disputa_emissao.py:736) · [app/chamados/services/disputa_emissao.py:1100](app/chamados/services/disputa_emissao.py:1100) · [app/chamados/services/disputa_emissao.py:1180](app/chamados/services/disputa_emissao.py:1180) · [app/chamados/services/disputa_emissao.py:1194](app/chamados/services/disputa_emissao.py:1194) · [app/chamados/services/disputa_emissao.py:1239](app/chamados/services/disputa_emissao.py:1239)

- **Só entrada (E)**, quando o classificador confirma falta: `orfao_14h`, “Confirme o horário da saída no dia {data}”. **Só saída (S)**: `saida_sem_entrada`, “Confirme o horário da entrada no dia {data}”. Em ambos, `tipo_resposta='hora'`, data em `DD/MM/AAAA` e opções **Falta** e **Atestado** no S84b. Havendo marcos apagados elegíveis na ata, o mesmo questionário pode ganhar perguntas complementares. [app/escala/servico_jornada.py:448](app/escala/servico_jornada.py:448) · [app/chamados/models.py:4296](app/chamados/models.py:4296) · [app/chamados/models.py:4456](app/chamados/models.py:4456) · [app/chamados/services/disputa_emissao.py:837](app/chamados/services/disputa_emissao.py:837) · [app/chamados/services/disputa_emissao.py:887](app/chamados/services/disputa_emissao.py:887)
- **Só sem par, todas as lâmpadas acesas e sem chamado anterior** é o caso que distingue a obra. O corte histórico manda o emissor do chamado ganhar o marco **batida sem par** e reter o dia com chamado. Na árvore disponível, o ramo `FURO_PARCIAL` só chama o emissor quando `_marcos_do_furo_parcial` devolve um marco apagado nomeável. Com todas acesas, esse ramo fica sem emissão. Um `turno_aberto` já vivo ainda pode alimentar o S84b. [app/docs/PROMPTS.md:2872](app/docs/PROMPTS.md:2872) · [app/docs/RELATO.md:3468](app/docs/RELATO.md:3468) · [app/ponto/services/cartorio.py:1929](app/ponto/services/cartorio.py:1929) · [app/ponto/services/cartorio.py:2054](app/ponto/services/cartorio.py:2054) · [app/chamados/models.py:4396](app/chamados/models.py:4396)

**Contrato de entrada.** Unidade `colaborador × dia do turno`. Fontes: batidas do pareador, vínculo e ata do dia, e chamado de destino. O S84b filtra elegibilidade, lista do admin, ausência e duplicidade. No fallback exige data e base real. Com escala vigente e ata ausente, o caminho se abstém. A V2C registrou historicamente 19 dias sem par, 16 com chamado vivo. Frequência atual, identidade Git do snapshot com `d572473908214d690b8a25c77c10759a3452769d` e teor integral do `verif_v2`: [nao verificado]. [app/chamados/services/disputa_emissao.py:761](app/chamados/services/disputa_emissao.py:761) · [app/chamados/services/disputa_emissao.py:823](app/chamados/services/disputa_emissao.py:823) · [app/chamados/services/disputa_emissao.py:901](app/chamados/services/disputa_emissao.py:901) · [app/chamados/services/disputa_emissao.py:1059](app/chamados/services/disputa_emissao.py:1059) · [app/docs/RELATO.md:3427](app/docs/RELATO.md:3427)

## 2. Censo de escritores e leitores

### Escritores

| Caminho | Escrita e entrada verificadas |
|---|---|
| **Chamado do dia** | Cartório chama `detectar_ausencias._abrir_chamado`, que abre `batida_ausente` pela porta `ChamadoColaborador.abrir`. O detector também chega ao mesmo escritor por execução própria. `processar_alertas_turno` abre `turno_aberto`, `processar_alertas_avancados` cria `turno_aberto_24h`, e `emitir_turno_aberto_retroativo` tem entrada avulsa para o último. `reemitir_chamado_do_dia` pode abrir e reatar o chamado quando já existe pergunta viva e as guardas permitem. [app/ponto/services/cartorio.py:1902](app/ponto/services/cartorio.py:1902) · [app/ponto/services/cartorio.py:1939](app/ponto/services/cartorio.py:1939) · [app/ponto/management/commands/detectar_ausencias.py:440](app/ponto/management/commands/detectar_ausencias.py:440) · [app/ponto/management/commands/detectar_ausencias.py:694](app/ponto/management/commands/detectar_ausencias.py:694) · [app/ponto/management/commands/processar_alertas_turno.py:324](app/ponto/management/commands/processar_alertas_turno.py:324) · [app/ponto/management/commands/processar_alertas_avancados.py:120](app/ponto/management/commands/processar_alertas_avancados.py:120) · [app/ponto/management/commands/emitir_turno_aberto_retroativo.py:151](app/ponto/management/commands/emitir_turno_aberto_retroativo.py:151) · [app/chamados/reconciliador.py:903](app/chamados/reconciliador.py:903) · [app/chamados/reconciliador.py:1052](app/chamados/reconciliador.py:1052) |
| **Pergunta S84b e chamado-pai** | Seis chamadores diretos do repasse: detector de ausências, alerta crítico, alerta avançado, **Cobrar este dia**, ação do painel **iniciar disputa de órfãos** e comando de passivo `--apply`. O repasse cria o pai `disputa_supervisao_manual` quando precisa de disputa nova. `_criar_pergunta_se_couber` passa motivo, texto, dia e destino à porta de nascimento. A identidade datada é `(colaborador, motivo, dia do turno)`. [app/ponto/management/commands/detectar_ausencias.py:803](app/ponto/management/commands/detectar_ausencias.py:803) · [app/ponto/management/commands/processar_alertas_turno.py:385](app/ponto/management/commands/processar_alertas_turno.py:385) · [app/ponto/management/commands/processar_alertas_avancados.py:159](app/ponto/management/commands/processar_alertas_avancados.py:159) · [app/chamados/services/cobrar_dia.py:49](app/chamados/services/cobrar_dia.py:49) · [app/chamados/services/acoes_disputa.py:229](app/chamados/services/acoes_disputa.py:229) · [app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:19](app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:19) · [app/chamados/services/pergunta_no_app.py:289](app/chamados/services/pergunta_no_app.py:289) · [app/chamados/services/disputa_emissao.py:1117](app/chamados/services/disputa_emissao.py:1117) · [app/chamados/services/disputa_emissao.py:851](app/chamados/services/disputa_emissao.py:851) · [app/chamados/models.py:3273](app/chamados/models.py:3273) |
| **Outras entradas para perguntas de hora do mesmo dia** | O julgamento e o consumidor de eventos chamam a fábrica da célula, que emite motivos de marcos apagados e vencidos. Os kernels de batida API e a triagem PWA podem abrir a disputa por anomalia de batida. Declaração do colaborador e aplicação pelo admin podem criar a pergunta do marco ao registrar a resposta. `disparar_perguntas_competencia` é vigia. [app/ponto/services/cartorio.py:1088](app/ponto/services/cartorio.py:1088) · [app/chamados/reconciliador.py:1545](app/chamados/reconciliador.py:1545) · [app/chamados/services/fabrica_da_celula.py:52](app/chamados/services/fabrica_da_celula.py:52) · [app/chamados/services/fabrica_da_celula.py:160](app/chamados/services/fabrica_da_celula.py:160) · [app/api/views.py:765](app/api/views.py:765) · [app/api/views_core.py:757](app/api/views_core.py:757) · [app/ponto/services/triagem_batida.py:726](app/ponto/services/triagem_batida.py:726) · [app/chamados/services/declaracao_texto.py:388](app/chamados/services/declaracao_texto.py:388) · [app/chamados/services/declaracao_texto.py:695](app/chamados/services/declaracao_texto.py:695) · [app/chamados/management/commands/disparar_perguntas_competencia.py:209](app/chamados/management/commands/disparar_perguntas_competencia.py:209) |

### Leitores

| Superfície | O que lê e publica |
|---|---|
| **A-TELA** | Calendário e gaveta leem pergunta por colaborador e dia, com vitalidade C6. **Resolver dia** usa pergunta aberta ou último recurso, dia passado e status D4. O cartão F1A ainda exige `hora`, pergunta datada de fato e motivo em `MARCO_DA_PERGUNTA`. A palavra da grade vem de `dia_decidido.do_dia`, que também recebe insumos de turno e de aberto. [app/colaboradores/services/calendario.py:96](app/colaboradores/services/calendario.py:96) · [app/colaboradores/services/calendario.py:589](app/colaboradores/services/calendario.py:589) · [app/colaboradores/services/calendario.py:828](app/colaboradores/services/calendario.py:828) · [app/colaboradores/services/calendario.py:900](app/colaboradores/services/calendario.py:900) · [app/colaboradores/services/drawer.py:110](app/colaboradores/services/drawer.py:110) |
| **App** | O questionário de pendências e os cartões de chamados v2 leem a pergunta gravada e publicam motivo, texto, tipo e opções. Pendente é a pergunta viva sem resposta em disputa aberta. As demais vivas vão ao histórico, que também tem a via de fechamento pelo Resolver. Os badges leem essa projeção. [app/chamados/services/pergunta_no_app.py:45](app/chamados/services/pergunta_no_app.py:45) · [app/chamados/services/pergunta_no_app.py:70](app/chamados/services/pergunta_no_app.py:70) · [app/api/views.py:1139](app/api/views.py:1139) · [app/api/views.py:2487](app/api/views.py:2487) · [app/api/views.py:2544](app/api/views.py:2544) · [app/api/views.py:2558](app/api/views.py:2558) · [app/api/views_core.py:307](app/api/views_core.py:307) |
| **Painel de chamados / DP** | A fila seleciona chamados. O detalhe e o modal do fio leem perguntas pelo destino ou pelo chamado-pai, aplicam a regra de vitalidade e apresentam o texto gravado. O painel operacional de presença lê o status do turno. [app/chamados/views.py:722](app/chamados/views.py:722) · [app/chamados/services/painel.py:96](app/chamados/services/painel.py:96) · [app/chamados/services/acoes_chamado.py:337](app/chamados/services/acoes_chamado.py:337) · [app/chamados/services/fio.py:323](app/chamados/services/fio.py:323) · [app/templates/chamados/partials/modal_fio.html:159](app/templates/chamados/partials/modal_fio.html:159) · [app/core/services/painel_op.py:313](app/core/services/painel_op.py:313) |
| **Folha** | Exportação lê veredito e protestos da célula. Retidos leem dono e ação publicados pela tarefa do dia. A prévia lê `PerguntaDisputa` por colaborador e data para indicar resposta, pergunta viva ou falta de material. Essa linha da prévia exige lâmpada apagada com hora. [app/folha/export.py:1298](app/folha/export.py:1298) · [app/folha/export.py:1364](app/folha/export.py:1364) · [app/folha/fora_da_folha.py:61](app/folha/fora_da_folha.py:61) · [app/folha/previa.py:63](app/folha/previa.py:63) · [app/folha/previa.py:84](app/folha/previa.py:84) · [app/folha/previa.py:139](app/folha/previa.py:139) |

## 3. Leis herdadas e cortes da A-TELA

- **Fonte e fronteiras.** Célula soberana e lâmpada 4a dão o fato. Chamado, pergunta, tela e folha o leem. A jornada pertence ao dia de início. A palavra **Sem turno pareado** da L-102 vale no universo definido por ela, enquanto a L-103 fixa zero declarado no fechamento. [app/docs/LEIS.md:71](app/docs/LEIS.md:71) · [app/docs/LEIS.md:95](app/docs/LEIS.md:95) · [app/docs/LEIS.md:117](app/docs/LEIS.md:117) · [app/docs/LEIS.md:128](app/docs/LEIS.md:128) · [app/docs/LEIS.md:129](app/docs/LEIS.md:129)
- **A-TELA, corte de fundo e item 10.** Em dia fechado, E sem par com marcos acesos ou S órfã com realizado positivo acusa `FURO_PARCIAL` no recorte do corte. Dia já cheio segue o juiz das espúrias. Texto, status e botão seguem a lavra D4. O item 10 aprovou o marco **batida sem par** no escritor do chamado e retenção com chamado. A entrega depois ganhou o corte de relavrar sem o sinal sem par e encaminhar o caso de exportada à Pauta DP, com o gravado protegido. [app/docs/CORTES.md:649](app/docs/CORTES.md:649) · [app/docs/PROMPTS.md:2872](app/docs/PROMPTS.md:2872) · [app/docs/PROMPTS.md:2940](app/docs/PROMPTS.md:2940)
- **V2C e verif_v2.** O item 1 passou pela porta existente de renascimento. A revisão nomeou `premissa_regularizada` para os dois casos que já tinham `turno_aberto` vivo. O item 2 registrou a pergunta própria **sem vez**. O relato agrupa os itens 5 e 7 do verificador no mesmo achado aberto da via genérica. A “regra 0” citada no backlog é o corte de ordem de 24/11 sobre dois pousos de produto. [app/docs/RELATO.md:3405](app/docs/RELATO.md:3405) · [app/docs/RELATO.md:3410](app/docs/RELATO.md:3410) · [app/docs/RELATO.md:3413](app/docs/RELATO.md:3413) · [app/docs/RELATO.md:3416](app/docs/RELATO.md:3416) · [app/chamados/models.py:1416](app/chamados/models.py:1416) · [app/docs/BACKLOG.md:2237](app/docs/BACKLOG.md:2237)

## 4. Matriz de transições — REDs em texto

| RED e estado inicial | Pergunta emitida hoje | Resultado exigível pela lei |
|---|---|---|
| **RED 1.** Dia de trabalho encerrado, só E, chamado genérico elegível | S84b pede **saída**, `orfao_14h`, `hora`. | O furo que a lavra acusa tem canal vivo. A suficiência da pergunta genérica depende da pergunta de lei abaixo. [app/escala/servico_jornada.py:467](app/escala/servico_jornada.py:467) · [app/chamados/services/disputa_emissao.py:1222](app/chamados/services/disputa_emissao.py:1222) · [app/docs/PROMPTS.md:158](app/docs/PROMPTS.md:158) · [app/docs/RELATO.md:3427](app/docs/RELATO.md:3427) |
| **RED 2.** Dia de trabalho encerrado, só S, chamado elegível sem entrada de origem | O fallback pede **entrada**, `saida_sem_entrada`, `hora`, se a data, a base e as guardas permitirem. | O canal acompanha o fato do dia. A pergunta própria segue em aberto também neste caso. [app/chamados/services/materializacao.py:408](app/chamados/services/materializacao.py:408) · [app/chamados/services/disputa_emissao.py:1239](app/chamados/services/disputa_emissao.py:1239) · [app/escala/servico_jornada.py:465](app/escala/servico_jornada.py:465) · [app/docs/RELATO.md:3427](app/docs/RELATO.md:3427) |
| **RED 3.** Dia aberto à cobrança, só sem par, todas as lâmpadas acesas, sem canal anterior | O ramo de emissão por `FURO_PARCIAL` fica sem marco nomeável. A fábrica da célula também fica sem motivo de marco apagado. | Aplicado o corte do item 10 ao caso, o dia retém com chamado pelo escritor existente. O RED do chamado já tem critério. O RED da pergunta própria aguarda a decisão. [app/ponto/services/cartorio.py:1929](app/ponto/services/cartorio.py:1929) · [app/ponto/services/cartorio.py:2054](app/ponto/services/cartorio.py:2054) · [app/chamados/services/fabrica_da_celula.py:52](app/chamados/services/fabrica_da_celula.py:52) · [app/docs/PROMPTS.md:2872](app/docs/PROMPTS.md:2872) · [app/docs/RELATO.md:3468](app/docs/RELATO.md:3468) |
| **RED 4.** Dia passado com sem par **e** marco apagado tipado no chamado | Via por ata pergunta pelo marco apagado. A rota genérica também pode complementar marcos quando couber. | Conservar a cobrança do marco real e sua identidade. O caso de controle falha se uma pergunta já devida pelo marco desaparecer. [app/chamados/services/disputa_emissao.py:736](app/chamados/services/disputa_emissao.py:736) · [app/chamados/services/disputa_emissao.py:1180](app/chamados/services/disputa_emissao.py:1180) · [app/chamados/models.py:3273](app/chamados/models.py:3273) · [app/docs/LEIS.md:95](app/docs/LEIS.md:95) |
| **RED 5.** Repassar o mesmo episódio vivo, inclusive com chamado antigo já resolvido por premissa regularizada | O repasse usa deduplicação. A porta pode recusar o renascimento do chamado antigo. | Preservar o canal válido existente. O RED acusa uma segunda pergunta do mesmo fato ou reabertura indevida do chamado antigo nos casos V2C. [app/chamados/services/disputa_emissao.py:1100](app/chamados/services/disputa_emissao.py:1100) · [app/chamados/services/disputa_emissao.py:1427](app/chamados/services/disputa_emissao.py:1427) · [app/chamados/models.py:1416](app/chamados/models.py:1416) · [app/docs/RELATO.md:3410](app/docs/RELATO.md:3410) |
| **RED 6.** Turno ainda em curso, pareado na virada, folga ou ausência que cobre todo o dia | O classificador genérico cala nas guardas correspondentes. Marcos vencidos de outras classes seguem a própria via. | Zero cobrança S84b sem premissa. No controle de jornada já cheia com sobra, o destino é o juiz das espúrias. [app/escala/servico_jornada.py:308](app/escala/servico_jornada.py:308) · [app/escala/servico_jornada.py:347](app/escala/servico_jornada.py:347) · [app/escala/servico_jornada.py:362](app/escala/servico_jornada.py:362) · [app/chamados/services/fabrica_da_celula.py:35](app/chamados/services/fabrica_da_celula.py:35) · [app/docs/CORTES.md:649](app/docs/CORTES.md:649) |
| **RED 7.** A competência muda para entregue ou há diferença em exportada | S84b usa suas guardas usuais, inclusive o juiz de vitalidade e tranca. | Na A-TELA, a entrega por si só dispara relavra sem o sinal sem par. Em exportada, diferença tem destino na Pauta DP e a versão guardada fica íntegra. [app/chamados/services/disputa_emissao.py:1417](app/chamados/services/disputa_emissao.py:1417) · [app/docs/PROMPTS.md:2940](app/docs/PROMPTS.md:2940) · [app/docs/LEIS.md:125](app/docs/LEIS.md:125) · [app/docs/LEIS.md:155](app/docs/LEIS.md:155) |

Execução dos REDs: [nao verificado].

## 5. Padrão e classificação da mão

**`Single Writer Principle` — juiz único / escritor único.** A porta datada `PerguntaDisputa.abrir` já concentra a identidade e o nascimento. A autoridade do fato do dia é a **célula soberana / fonte única**. [app/docs/GLOSSARIO.md:11](app/docs/GLOSSARIO.md:11) · [app/docs/GLOSSARIO.md:12](app/docs/GLOSSARIO.md:12) · [app/chamados/models.py:3273](app/chamados/models.py:3273)

Rodei `bin/mao_unica.py` com caminhos explícitos. `disputa_emissao.py` + `catalogo/perguntas.py` + `chamados/models.py` deu **mão dupla**. `ponto/services/cartorio.py` deu **mão única**. Usei o emissor S84b como recorte mínimo para comparar as raias. A classificação sobre o diff real da obra segue [nao verificado]. [bin/mao_unica.py:199](bin/mao_unica.py:199) · [bin/mao_unica.py:220](bin/mao_unica.py:220) · [bin/mao_unica.py:281](bin/mao_unica.py:281)

## 6. Arquivos × obras em voo

| Obra | Cruza? |
|---|---|
| **E4B (`fb2114e3a`)** | **Sem interseção no recorte mínimo** com os quatro caminhos informados. **Cruza** se a obra tocar `chamados/models.py` ou `chamados/juizes.py`. O RELATO identifica a árvore. A lista integral de arquivos dessa árvore e das demais obras em voo está [nao verificado]. [app/docs/RELATO.md:495](app/docs/RELATO.md:495) · [app/chamados/services/disputa_emissao.py:9](app/chamados/services/disputa_emissao.py:9) · [app/chamados/services/disputa_emissao.py:851](app/chamados/services/disputa_emissao.py:851) |
| **EXPIRACAO** | **Sem interseção nominal** com `ponto/turnos.py`, `core/views.py` e `ponto/views.py` no recorte mínimo. Há dependência funcional de `ponto/turnos.py` para o episódio e a data. [app/docs/PROMPTS.md:3570](app/docs/PROMPTS.md:3570) · [app/docs/RELATO.md:390](app/docs/RELATO.md:390) · [app/chamados/services/materializacao.py:389](app/chamados/services/materializacao.py:389) |
| **BECO** | **Sem interseção nominal** no emissor S84b. **Cruza em `ponto/services/cartorio.py`** se a obra alcançar a emissão do chamado do RED 3. O S84b já consulta a guarda de lista do admin do cartório. [app/docs/PROMPTS.md:3570](app/docs/PROMPTS.md:3570) · [app/chamados/services/disputa_emissao.py:930](app/chamados/services/disputa_emissao.py:930) · [app/ponto/services/cartorio.py:1939](app/ponto/services/cartorio.py:1939) |
| **INVENTARIO-GERADOR** | **Sem cruzamento identificado** no recorte mínimo. Os caminhos documentados são publicação por `bin/relato.sh` e bateri

[truncado em 20000 de 22935 caracteres]

## 06/12 12:33 · sessao 3e0aadafd7ec · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: confirmar qual corte rege o par de D+1 feriado herdado por D comum | onde: app/docs/PROMPTS.md:3187
leis lidas: L-097, L-085, L-086, L-092, L-110, L-113 e L-117 (`app/docs/LEIS.md:115`, `:117`, `:118`, `:125`, `:136`, `:155–156`, `:138`), FERIADO-L097-MOTOR, HERANCA-D1 v2, RECUSA, GUARDA, FERIADO-C1 (`app/docs/PROMPTS.md:3176`, `:3187`, `:3251`, `:3302–3303`, `:2956`), PAR-PELO-TURNO-V2 e RAMO2-LEI-A (`app/docs/CORTES.md:644`, `:657`), cortes de 04/12 (`app/docs/PROMPTS.md:3462`, `:3474`, `:3481`), 12x36/CCT e intermitente (`app/docs/TICKETS.md:388–389`, `app/docs/BACKLOG.md:1742`, `:2448`).

### 1. Pouso e mapa atual [nao verificado]

**FERIADO-L097-MOTOR está na `main`.** O histórico remoto confirma o merge `b81fa076e`. O BACKLOG e o RELATO registram deploy em 29/11 às 21:01 e deixam a prova de frota pós-recálculo da 10 como incompleta. O `git log` local e a ancestralidade do hash exato `d572473908214d690b8a25c77c10759a3452769d` ficaram [nao verificado]. `app/docs/BACKLOG.md:2295`, `app/docs/RELATO.md:19630`. [Commit de pouso](https://github.com/26031963/hasner-ponto/commit/b81fa076e21ae096b04f196469acd031fc2e5c04) · [Comparação com a main](https://github.com/26031963/hasner-ponto/compare/b81fa076e21ae096b04f196469acd031fc2e5c04...main)

**O motor hoje herda a data da jornada.** O laço parte do `data_turno` do juiz, indexado pelo instante da entrada, ou cai na data civil quando falta essa resposta. Com saída anterior real e `0 <= vão <= 6 h`, o par seguinte assume a data anterior, salvo cobertura confirmada pela geometria do partido ou virada de vínculo confirmada pelos dois juízos. O laço passa `data_jornada` ao cálculo, à consulta de folga e à guarda de dia sem previsto. Publica o mesmo dia em `ResultadoMes.dia_da_jornada`. `app/ponto/motor_calculo_v2.py:987–998`, `:2630–2692`, `:2707–2745`, `:3011–3014`.

**Quando só D+1 é feriado e o par cai em D comum, o caminho atual julga D comum.** A guarda de dia sem previsto lê feriado e decisão em D e publica a pendência em D. A janela de pontas com marcos tem outra entrada de data já existente, `_dia_do_turno_do_par`, que lê a geometria do turno. `particionar_ft` lê o dia publicado e o vínculo da fatia. Os endereços atuais da obra são laço `:2660–2691`, carregador `:1569–1592`, guarda e pendência `:1620–1675`, janela com marcos `:1719` e `:1825–1837`, partição `:398–455`. `app/ponto/motor_calculo_v2.py:1039–1054`, `:1569–1675`, `:1719`, `:1825–1837`, `app/ponto/calculador/regras.py:398–455`.

**Alcance verificável.** `turno_cruza_meia_noite(hi, hf)` exige os dois marcos e testa `hf <= hi`. A fábrica usa a geometria para encaminhar contínuos noturnos, e a herança roda na base comum. A folga *por causa do feriado* é prevista para `6x1`, `5x2` e `semanal` com `trabalha_em_feriado=False`. Há casos no código para `6x1` noturno e para geometria comercial, partida e `12x36`. A empresa entra pelo vínculo, pelo corte da competência e pela vigência da janela HE. O BACKLOG registra impacto do **pouso anterior** na empresa 2. Empresas, escalas e volume efetivamente atingidos pelo caso **D+1 herdado** ficam [nao verificado]. `app/escala/servico_jornada.py:104–111`, `app/escala/models.py:26–34`, `:1384–1406`, `app/ponto/motor_calculo_v2.py:1549–1567`, `:2660–2691`, `:3950–3996`, `app/ponto/tests/test_ramo2_heranca_vao.py:123–149`, `:466`, `app/docs/BACKLOG.md:2295–2296`.

### 2. Censo dos escritores e leitores

| Camada | Escritor ou fonte | Leitores |
|---|---|---|
| Cadastro e célula | `Feriado` fornece as datas. A porta de vínculo grava `trabalha_em_feriado`. Geração, regeneração e edição da célula gravam `trabalha` e DNA. O motivo da folga vem do vínculo e do calendário. `app/core/models.py:5`, `app/core/signals.py:28–40`, `app/colaboradores/services/vinculo.py:872`, `app/ponto/portas/celula.py:137`, `:318–331`, `:683–686`, `:945–1000`, `app/escala/models.py:1384–1406`. | `feriados_do_colab`, `eh_dia_trabalho`, precedência do dia, motor e partição FT. `app/core/feriados.py:135–166`, `app/escala/models.py:1080–1107`, `app/ponto/precedencia.py:372–413`, `app/ponto/motor_calculo_v2.py:2729–2745`, `app/ponto/calculador/regras.py:406–431`. |
| Motor e calculador | Motor grava data, `folga_trabalhada`, minutos de dobra e pendência. Fechamento compõe os mapas das fatias. O calculador de período também zera ou reatribui o campo em sua reapuração. `app/ponto/motor_calculo_v2.py:1655–1675`, `:1995–2012`, `:2741–2778`, `:3011–3014`, `app/ponto/services/fechamento.py:418–438`, `app/ponto/calculador/periodo.py:791–796`, `:867`. | `particionar_ft`, `segmentos_do_motor`, rubricas do oráculo, espelho, API e porta do export leem o mapa, os minutos ou a pendência. `app/ponto/calculador/regras.py:398–455`, `app/ponto/calculador/alimentacao.py:87–140`, `:370–409`, `:537–552`, `app/ponto/services/espelho.py:347–352`, `:432–435`, `app/api/views.py:1463`, `app/folha/porta_export.py:346–359`. |
| Folha e lavras | `recalcular_fechamento_mes` escreve `FechamentoMensal`; `lavrar` escreve `DiaPago`, inclusive `horas_extras_100_feriado` e `detalhe['folga_feriado_min']`. `app/ponto/services/fechamento.py:1188–1201`, `:1381–1389`, `:1423–1437`, `app/ponto/services/dia_pago.py:198–207`, `:261–274`, `:394–395`. | Espelho e calendário leem a lavra do dia. Cartão lê lavra ou mensal; ranking e API de ranking leem o recorte do mensal. `app/ponto/services/espelho.py:819–831`, `app/colaboradores/services/calendario.py:779–784`, `app/relatorios/cartao_pela_celula.py:61–89`, `:146–170`, `app/folha/services/ranking_he.py:150`, `:228`, `app/api/views_mensageria.py:1624–1637`. |
| TXT e holerite | TXT traduz o mensal em eventos, inclusive `hora_extra_feriado_diurna`, e registra o arquivo pela porta `ExportacaoDominio.registrar`. Holerite grava o PDF importado. `app/folha/export.py:388–397`, `:437–457`, `:817–843`, `app/folha/views.py:231–267`, `app/folha/models.py:174`, `app/holerite/motor.py:390`, `:483`. | Prévia e validação usam os eventos do TXT. Portal e app entregam o holerite armazenado. Para a célula, a publicação do holerite também sinaliza competência fechada. `app/folha/export.py:1016–1018`, `:1110–1118`, `app/holerite/views.py:1393`, `:1455`, `:1510`, `app/api/views.py:1180–1214`, `app/folha/export.py:706–730`. |
| Telas, PDF e Gestão HE | Espelho monta a classe, o feriado civil e a pendência publicada pelo motor. Calendário monta seu indicador civil a partir do calendário da pessoa. A porta HE grava a decisão e o serviço publica o retrato. `app/ponto/services/espelho.py:747–755`, `:874`, `app/colaboradores/services/calendario.py:460–461`, `:808–809`, `:874–883`, `app/ponto/portas/he.py:178`, `:228`, `app/ponto/services/he_pendente_lavrado.py:223`. | Espelho HTML, calendário, PDF, Gestão HE e portão de export. O PDF distingue HE100 de feriado no resumo e feriado civil na linha do dia. `app/templates/ponto/espelho.html:202–206`, `:297–298`, `app/templates/colaboradores/partials/_calendario_grade.html:97–108`, `app/relatorios/pdf_espelho.py:438–443`, `:556`, `app/ponto/views.py:786–801`, `:904–926`, `app/ponto/services/he_pendente_lavrado.py:311`, `app/folha/porta_export.py:556`, `:894`. |

### 3. Leis herdadas e contrato de entrada

- **Pertencimento, rubrica e autorização.** L-085 atribui a jornada ao início. L-086 remete a dobra de feriado ao ciclo e ao dia de início. L-097 mantém a folga comum pendente e libera o feriado elegível pelo ciclo. Consulta vazia de `DecisaoHE` permite a liberação. Falha de consulta, recusa vigente no dia julgado e recusa de sistema revogada mantêm o bloqueio aplicável. Na dobra, o suprimido indenizado sai da HE100, primeiro do diurno. `app/docs/LEIS.md:115`, `:117–118`, `app/docs/PROMPTS.md:3176`, `:3251`, `:3302–3303`, `:2956`, `app/ponto/motor_calculo_v2.py:1583–1592`, `:1647–1654`.
- **12x36, intermitente e CCT.** O 12x36 tem horas simples por padrão e fica fora da liberação automática L-097 de folga, inclusive com `feriado_em_dobra` ligado pela CCT. A cláusula cadastrada pode atuar no cálculo ordinário. No TXT anterior à competência 11 há leitura histórica do ciclo e da cláusula. A partir da 11 vale a classificação do mensal por fatia. O motor intermitente injeta calendário vazio para a dobra. `app/docs/TICKETS.md:388–389`, `app/core/regua_cct.py:473–479`, `app/ponto/motor_calculo_v2.py:1651–1654`, `:3872–3883`, `app/folha/export.py:383–397`, `:437–440`.
- **Dinheiro.** O v2 mantém a exportada fora do escopo da obra. A 09 está na `GUARDA_COMPETENCIA`. A 10 saiu da guarda e o pronto pede DIFF pela L-113 com aviso ao DP. A L-113 preserva trilha e TXT anterior. O pronto também pede lista nominal da comp. 11 J.A. e dois REDs que mordam. `app/docs/RELATO.md:18605`, `app/docs/BACKLOG.md:2296`, `:2123`, `app/docs/LEIS.md:125`, `:155–156`, `app/ponto/services/fechamento.py:38–51`.
- **Fonte, unidade e universo.** Unidade de observação é o par E/S do colaborador, com entrada e saída localizadas, data civil e data da jornada publicada. Vão mede `S anterior → E seguinte` em segundos, convertido em horas na comparação. HE100 é apurada em minutos e lavrada em horas. O lote parte de `universo_da_competencia` e `janela_fechamento`, com margem de batidas nas duas bordas. A praça do feriado vem do posto do vínculo do dia, com alcance nacional, estadual ou municipal. `app/ponto/turnos.py:2907–2939`, `app/ponto/motor_calculo_v2.py:2660–2667`, `app/ponto/services/fechamento.py:504`, `:718–723`, `:828–840`, `app/ponto/janelas.py:48–69`, `app/core/feriados.py:57–84`, `:124–166`, `app/ponto/services/dia_pago.py:261–274`.
- **Exclusões e escala.** Batida retratada fica fora. Par anterior aberto fica sem fim para herança. Par cuja jornada cai fora da fatia sai daquela apuração. No recorte de liberação automática entram janela vigente, previsto zero, folga e escala certa no dia julgado, observados ciclo e decisão HE. Para medir prevalência, o numerador é o par civil de D+1 feriado cujo `dia_da_jornada` publicado é D comum. A abertura é por empresa, ciclo e geometria, com a lista J.A. da 11 e o DIFF da 10. `app/ponto/turnos.py:2929–2939`, `app/ponto/motor_calculo_v2.py:1551–1567`, `:1612–1654`, `:2707–2716`, `app/escala/services/escala_certa.py:19–51`, `app/docs/BACKLOG.md:2296`.

### 4. Matriz de transições pela regra

Nos casos de 4 h, a entrada e a saída delimitam 240 min líquidos. Os controles de folga usam escala certa, janela vigente e ausência de decisão. A matriz descreve as asserções e os conflitos encontrados por leitura. Execução dos REDs [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:622–634`, `:1213–1257`, `app/docs/LEIS.md:136`.

| Caso | Resposta e RED |
|---|---|
| **Turno inteiro antes da meia-noite, D comum e D+1 feriado** | RED de controle com `18:00–22:00` em D de folga. Esperar 0 HE100-feriado e uma pendência de 240 min em D. O início e o fim ficam em D. `app/docs/LEIS.md:115`, `:117`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1247–1251`. |
| **Cruza para D+1 feriado, D comum e herança confirmada** | RED alvo com `18:00–22:00` em D e `03:00–07:00` em D+1, vão de 5 h. Pelo v2, esperar **4 h HE100-feriado** para o segundo par sem autorização, com a pendência do primeiro preservada. O RED atual espera **0 h HE100-feriado** e duas pendências de 240 min em D. Para um **par único** que entra em D e sai em D+1, a L-085 o atribui a D. `app/docs/PROMPTS.md:3187`, `app/docs/BACKLOG.md:2296`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1213–1238`, `:1253–1257`, `app/docs/LEIS.md:117`. |
| **D feriado, D+1 comum** | RED já descrito com os mesmos dois pares e vão de 5 h. Ambos pertencem a D. Esperar **8 h HE100-feriado**, zero pendência e os dois `periodos_ft` publicados em D. `app/docs/CORTES.md:657`, `app/docs/PROMPTS.md:3474`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1240–1245`. |
| **12x36** | RED de controle para folga real no feriado, sem decisão. Esperar 0 HE100-feriado e bloqueio L-097, inclusive com cláusula de dobra ligada. No plantão previsto, a regra ordinária do ciclo e da CCT responde. `app/ponto/tests/test_feriado_um_juiz_porta.py:641–664`, `app/ponto/motor_calculo_v2.py:1651–1675`, `app/core/regua_cct.py:473–479`. |
| **Vão de 6 h exatas** | RED de fronteira com dois turnos distintos no juiz: comparar `21.600 s` com `21.601 s`, sem troca de vínculo. O código e o selo atuais dão D no primeiro e D+1 no segundo. RAMO2-LEI-A escreve `< 6 h`. A divergência de `21.600 s` tem fatia própria, sem vez. `app/ponto/motor_calculo_v2.py:2665–2691`, `app/ponto/tests/test_ramo2_heranca_vao.py:377–395`, `app/docs/CORTES.md:657`, `app/docs/PROMPTS.md:3481`, `app/docs/TICKETS.md:1205–1206`. |

O pronto de **dois `expectedFailure`** ficou desatualizado. O caso de vínculo único agora é o RED de **zero** da linha 1253. O caso `12x36 → 6x1` já é teste comum com **4 h** e confirmação dos dois juízos de que o segundo par pertence à nova fatia em D+1. Esse caso prova a virada de vínculo. `app/docs/RELATO.md:2854`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`, `:1280–1283`, `app/ponto/motor_calculo_v2.py:2677–2691`.

### 5. Padrão e arquivos em voo

**Single Source of Truth / um juiz por pergunta**, com **Single Writer Principle** para publicar o dia do par. O motor publica `dia_da_jornada` e a pendência. O calendário da pessoa responde pelo feriado da data consultada. O ponto em aberto é **qual data a rubrica consulta** no caso do v2. `app/docs/GLOSSARIO.md:11–12`, `app/docs/PLANO-PADROES.md:53–58`, `app/ponto/motor_calculo_v2.py:3011–3014`, `app/core/feriados.py:135–166`.

| Obra em voo | Cruzamento com o perímetro do v2 |
|---|---|
| **E4B** | `fb2114e3a` é a revisão da c40 registrada. A c42 saiu dela e envolve a regen, seu recálculo e `fechamento.py`. Dependência indireta no escritor da folha. Diff integral da revisão [nao verificado]. `app/docs/PROMPTS.md:3570`, `app/docs/RELATO.md:407–408`, `:495`. |
| **EXPIRACAO** | `ponto/turnos.py` fornece geometria ao motor. O corte trata a borda do turno aberto e preserva a data de dinheiro. Houve recomposição em `turnos.py` na c9. `app/docs/PROMPTS.md:3570`, `app/docs/RELATO.md:406`, `app/ponto/motor_calculo_v2.py:970–998`. |
| **BECO** | A volta em curso trata `cartorio.py` e T4.2. Export e fechamento estão na fatia 3, com prova de dinheiro. São leitores a conferir em série se entrarem no mesmo diff. `app/docs/PROMPTS.md:3570–3571`, `:3574`. |
| **INVENTARIO** | A bateria de regra é testemunha. O gerador trabalha com etiquetas, `bin/` e testes da bateria. Sobreposição com os dois arquivos de produção do v2 [nao verificado]. `app/docs/BACKLOG.md:2327`, `:2335`, `app/docs/RELATO.md:349`, `:405`. |
| **REGEN-09** | Passa pela porta `regen_exportada.py` e pelo escritor em `fechamento.py` para os dois carimbos nominais da 09. Cruzamento indireto na lavra e na guarda. `app/docs/BACKLOG.md:1519`, `app/docs/RELATO.md:56`, `:405`, `:539`. |

O perímetro de produção do aval v2 é `app/ponto/motor_calculo_v2.py` e `app/ponto/calculador/regras.py`. Os testes de feriado, a lavra, a pendência e o TXT são pontos de verificação. A ordem vigente põe arquivo comum em série. `app/docs/PROMPTS.md:3187`, `:3575`, `app/docs/BACKLOG.md:1982`, `:2296`.

### 6. Pergunta de lei

**(0) Para D comum de folga certa e um par de 240 min em D+1 feriado que o vão de 5 h atribui a D, vale a exceção de 4 h HE100-feriado sem autorização do v2, ou vale a folga comum de D para os dois pares, como exige o RED posterior?** `app/docs/PROMPTS.md:3187`, `:3462`, `:3474`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`.

- **HERANCA-D1 v2** manda pagar as 4 h. **Não responde porque** antecede o corte de 04/12 que fez a guarda ler o dia herdado e o RED posterior exigir zero no mesmo caso. `app/docs/PROMPTS.md:3187`, `:3474`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`.
- **L-085, PAR-PELO-TURNO-V2, RAMO2-LEI-A e os avais de 04/12** sustentam a data de início. **Não respondem porque** o exemplo literal de feriado na RAMO2 é D feriado com cauda em D+1, e os avais posteriores não nomeiam a revogação da exceção específica do v2 para a direção inversa. `app/docs/LEIS.md:117`, `app/docs/CORTES.md:644`, `:657`, `app/docs/PROMPTS.md:3462`, `:3474`.
- **L-097, RECUSA, GUARDA e CCT** disciplinam liberação, recusa e ciclo. **Não respondem porque** essas condições são aplicadas depois de identificar qual data fornece o feriado da rubrica. **L-092 e L-113** também **não respondem porque** governam a gravação e a entrega do resultado. `app/docs/LEIS.md:115`, `:125`, `:155–156`, `app/docs/PROMPTS.md:3251`, `:3302–3303`, `app/core/regua_cct.py:473–479`.

Dossiê entregue em leitura. A divergência da pergunta **(0)** impede escolher o gabarito do RED alvo pelo rito DOSSIE-ANTES-DO-CONSTRUTOR. `.claude/skills/fila-e-dossie/SKILL.md:31–35`, `app/docs/LEIS.md:136`, `:138`.

## 06/12 12:31 · sessao dc06ceac54a6 · - · - · origem=Ronald (tmux)

- `padrao=Single Writer Principle` (`juiz unico / escritor unico`). O S84b delega o nascimento a `PerguntaDisputa.abrir`. [app/docs/GLOSSARIO.md:12](/home/ronald/codex_ws/d572473908214d690b8a25c77c10759a3452769d/app/docs/GLOSSARIO.md:12) · `app/chamados/services/disputa_emissao.py:837–860`.
- Classificação executada em leitura com `python3 -B bin/mao_unica.py` e caminhos explícitos. `disputa_emissao.py`, catálogo de perguntas, `chamados/models.py`, `chamados/juizes.py` e `core/views.py` deram mão dupla. `escala/servico_jornada.py`, `ponto/turnos.py`, `ponto/views.py`, cartório e `detectar_ausencias.py` deram mão única. O conjunto real ainda depende do escopo da construção. `bin/mao_unica.py:142–149,199–237,281–289`.
- **E4B:** sem interseção de arquivo no recorte S84b e catálogo frente à lista informada. Cruzamento direto se alterar modelos ou juízes de chamados, além da pressão no contrato do escritor. O hash consta no registro, árvore e lista completa [nao verificado]. `app/docs/RELATO.md:495`, `app/chamados/services/disputa_emissao.py:851`.
- **EXPIRACAO:** sem interseção de arquivo no recorte S84b e catálogo. Dependência do juiz do turno para data/pareamento e do limite antes de cobrar. Cruzamento direto se alterar `ponto/turnos.py`, `core/views.py` ou `ponto/views.py`. `app/chamados/services/disputa_emissao.py:813–820,1213–1226`, `app/escala/servico_jornada.py:362–405`, `app/docs/RELATO.md:390`, `app/docs/PROMPTS.md:3570`.
- **BECO:** sem interseção de arquivo no recorte S84b e catálogo. Cruzamento direto se mexer também no nascimento do chamado em cartório. S84b já lê `parcial_so_lista` do cartório e a emissão do cartório exige um marco apagado nomeável. `app/chamados/services/disputa_emissao.py:930–954`, `app/ponto/services/cartorio.py:1924–1942,2054–2069`, `app/docs/PROMPTS.md:3570`.
- **INVENTARIO-GERADOR:** sem interseção no recorte, com escopo documentado em gerador, integração `bin/relato.sh` e bateria de folha. `app/docs/BACKLOG.md:2335`, `bin/relato.sh:174–196`, `app/docs/RELATO.md:371`.
- **REGEN-09:** sem interseção no recorte, com escopo documentado em porta de exportada e escritor de fechamento. `app/docs/BACKLOG.md:1519`, `app/docs/PROMPTS.md:3562`, `app/docs/RELATO.md:376`.
- A candidata mais próxima, RESPOSTAS-ATELA-E-VINTE item 10, determina marco no **chamado** e retenção. Não responde porque a própria pergunta do sem par foi deixada como desenho aberto pelos itens 5/7 e registrada sem vez no V2C. `app/docs/PROMPTS.md:2872,2905`, `app/docs/RELATO.md:3413,3416,3427`, `app/docs/BACKLOG.md:2237`.
- O rito pede também fonte, unidade, universo, exclusões e escala. O contrato estático usa chamado/célula/ata por colaborador-dia de turno no universo elegível para S84b. Amplitude efetiva hoje [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:31–35`, `app/chamados/services/disputa_emissao.py:736–758,1100–1107,1194–1264`.

## 06/12 12:31 · sessao edd838fbc73c · - · - · origem=Ronald (tmux)

- **A-TELA** lê as perguntas do colaborador no dia do fato pelo C6. A oferta de Resolver dia usa pergunta aberta ou último recurso, dia passado e status D4. O formulário avulso exibe o texto gravado das perguntas de hora cujo motivo identifica um marco. O calendário e a gaveta compartilham a projeção. `app/colaboradores/services/calendario.py:93-164,589-623,900-907`; `app/colaboradores/services/drawer.py:110-127`; `app/templates/colaboradores/partials/_calendario_grade.html:145-149`.
- **App** usa `/api/disputa/perguntas/` e `/api/chamados/v2/`. O questionário publica motivo, texto, tipo e opções gravados, com pendente definido como pergunta viva C6 sem resposta em disputa aberta. A lista de chamados recorta a janela e ancora a pergunta no cartão. Os badges usam a mesma consulta. `app/api/urls.py:73,92`; `app/api/views.py:1003-1028,1143-1163,2501-2538,2558-2579`; `app/chamados/services/pergunta_no_app.py:45-79,106-136`.
- **Painel** lista `ChamadoColaborador`. O detalhe lê as perguntas vivas do container ou do chamado que as lista. O modal mostra o texto gravado no chamado-destino, com fallback para o container. Pergunta de disputa fechada só aparece no modal se C6 a julgar viva. O painel operacional à parte lê status D4 para linhas encerradas pelo dia do turno da entrada. `app/chamados/views.py:722-744,870-890`; `app/chamados/services/painel.py:96-132`; `app/chamados/services/acoes_chamado.py:337-365`; `app/chamados/services/fio.py:97-115,323-346`; `app/templates/chamados/partials/modal_fio.html:159-163`; `app/core/services/painel_op.py:313-338`.
- **Folha** decide retenção por veredito e protestos da célula, publica dono/ação/endereço pela tarefa e lê a pergunta diretamente na prévia em dias passados com vínculo e lâmpada apagada com hora. Essa prévia classifica material em resposta, pergunta viva ou nada. `app/folha/export.py:1084-1088,1298-1334,1364-1429`; `app/folha/fora_da_folha.py:61-95,119-126,225-240`; `app/folha/portas_retencao.py:272-311`; `app/folha/previa.py:63-95,139-147`.
- **Diferença entre registro histórico e árvore local.** `RELATO` registra verif_v2 itens 5 e 7 como a mesma pergunta de desenho e a resposta de mantê-la no backlog sem vez. Na cópia local, o ramo de `FURO_PARCIAL` com realizado zero exige marco apagado, e a função emissora devolve `None` sem marco nomeado. O caso puro com todas as lâmpadas acesas exige linha própria na matriz, separado do chamado órfão existente que a S84b pode converter. `app/docs/RELATO.md:3413,3416,3427,3468`; `app/ponto/supra_juiz.py:450-463`; `app/ponto/services/cartorio.py:1924-1942,2054-2064`; `app/ponto/services/lastro.py:127-135`; `app/chamados/services/disputa_emissao.py:1194-1237,1239-1266`.

## 06/12 12:31 · sessao f8f317c7cce8 · - · - · origem=Ronald (tmux)

**Uma pergunta de lei aberta.** No dia encerrado cuja única pendência é batida sem par, basta a pergunta genérica da batida faltante ou é devida uma pergunta própria? A pergunta já constava como item 2 do desenho da A-TELA. Os itens 5 e 7 do `verif_v2` remetem a ela. A RESPOSTA-ATELA-V2C registrou a obra sem vez. O artefato direto do verificador ficou [nao verificado]. `app/docs/RELATO.md:3413`, `app/docs/RELATO.md:3416`, `app/docs/RELATO.md:3427`, `app/docs/PROMPTS.md:2905`, `app/docs/BACKLOG.md:2237`.

- L-020/L-061 e célula soberana: “nao responde porque” fixa dia, marcos e lâmpada como fonte. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:95`, `CLAUDE.md:126-133`.
- L-002/L-007, juiz/escritor único: “nao responde porque” fixa autoridade, porta e trilha da escrita. `app/docs/LEIS.md:60`, `app/docs/LEIS.md:65`, `app/docs/GLOSSARIO.md:11-12`.
- L-099/L-129: “nao responde porque” fixa coerência e dono do dia quando já há resposta devida. `app/docs/LEIS.md:122`, `app/docs/LEIS.md:149`.
- L-102/L-103: “nao responde porque” fixa a palavra “Sem turno pareado” e o zero declarado na apuração. `app/docs/LEIS.md:128-129`, `app/docs/PROMPTS.md:959-964`.
- Lâmpada 4a e RESPOSTA-LEI-A-TELA-2411-0050: “nao responde porque” fixa FURO_PARCIAL, a exceção da sobra espúria no dia cheio e a leitura D4. `app/docs/CORTES.md:649`, `app/docs/PROMPTS.md:2864`.
- O261 e O66: “nao responde porque” exigem fio/canal vivo em dia elegível, com pergunta viva ou ação administrativa nomeada. `app/docs/CORTES.md:403`, `app/docs/PROMPTS.md:158`, `app/docs/PROMPTS.md:1184`.
- A-TELA item 10: “nao responde porque” fixa o marco “batida sem par” no escritor único do chamado e a retenção com chamado. `app/docs/PROMPTS.md:2872`.
- RESPOSTA-ATELA-V2C e RESPOSTAS-REVISAO-ACHADOS: “nao responde porque” o item 1 conserva a porta de renascimento, o item 2 registra sem vez e a regra 0 ordena as vagas. `app/docs/PROMPTS.md:2905`, `app/docs/PROMPTS.md:2908`, `app/docs/RELATO.md:3405`.
- L-092/L-113 e RESPOSTAS-2511-0815: “nao responde porque” regem entrega/exportação e preservação do gravado. A lavra da A-TELA rejulga a entrega sem o sinal sem par e destina exportada à Pauta DP no escopo do aval. `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/PROMPTS.md:2940`.
- Regra de dossiê e contagem: “0 = abre”, com candidatas citadas e sem numerar lei. `CLAUDE.md:174-184`, `app/docs/LEIS.md:136`, `app/docs/LEIS.md:138`, `.claude/skills/fila-e-dossie/SKILL.md:32-34`.

A matriz pode usar E isolada → `orfao_14h`, “Confirme o horário da saída no dia {data}” e S isolada → `saida_sem_entrada`, “Confirme o horário da entrada no dia {data}”, ambos `hora`, depois das guardas. O controle com marco apagado nomeado vai pela ata. Sem ata o emissor se abstém. No código visível, o cartório exige marco apagado nomeável para abrir chamado pelo ramo FURO_PARCIAL. `app/escala/servico_jornada.py:448-489`, `app/chamados/models.py:4296-4308`, `app/chamados/services/disputa_emissao.py:837-860`, `app/chamados/services/disputa_emissao.py:1180-1233`, `app/ponto/services/cartorio.py:1929-1942`, `app/ponto/services/cartorio.py:2055-2069`.

**Padrão** `Single Writer Principle`. O classificador por caminhos retornou mão dupla para emissor + teste ou emissor + `chamados/models.py`, e mão única ao incluir `ponto/services/cartorio.py`. `app/docs/GLOSSARIO.md:12`, `bin/mao_unica.py:199-237`, `bin/mao_unica.py:282-285`.

## 06/12 12:30 · sessao a8e2dc9328b4 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

A c42 grava o pedido de recálculo da regen com cobrança viva no `EventoCelula`, no mesmo `atomic` da célula. O consumidor existente executa o fechamento em transação própria, antes de adquirir a trava de Colaborador para a reconciliação. A ordem Empresa → Colaborador continua a cargo do fechamento. `app/ponto/portas/celula.py:374` · `app/escala/models.py:1859` · `app/chamados/reconciliador.py:1587` · `app/ponto/services/fechamento.py:1052`

O veto da 09/2026 grava no `LogAuditoria` o pedido, o autor, os instantes, o colaborador, a competência e o motivo. O despacho da folga cobrada passa pelo cartório e pela decisão de `pode_executar_csf`. Para a regen sem cobrança viva, preservei o recálculo ordinário por callback, conforme o selo R6, com zero pedidos financeiros no outbox. `app/ponto/services/fechamento.py:1493` · `app/core/models.py:306` · `app/ponto/portas/celula.py:340` · `app/ponto/services/cartorio.py:1197` · `app/ponto/supra_juiz.py:725` · `app/ponto/portas/celula.py:423` · `app/ponto/services/fechamento.py:2093` · `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:77`

**RED-CERTO com banco** [nao verificado]. Os três `TestCase` cobrem 240 → 480 minutos na aberta após consumo, veto nominal com gravado intacto na 09/2026 e ausência de pedido sem cobrança. No terceiro, o RED no HEAD vem do contraste obrigatório com cobrança, que deveria gravar um pedido antes do rollback. O recorte local passou 68 testes sem banco e matou 4 mutantes preexistentes. [Testes Django](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_e4b_c42_recalculo_regen.py:87) · [Comandos e resultados locais](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/red_c42_evidencia.txt:54) [nao verificado]

- **M1** apaga só a gravação do pedido financeiro. Os RED devem acusar dinheiro sem atualização, veto sem trilha nominal e ausência de pedido no contraste com cobrança. `app/ponto/portas/celula.py:380` · `app/red_c42_evidencia.txt:60`
- **M2** apaga só a escrita estrita da trilha. O veto preserva o gravado e o teste da 09/2026 deve acusar a ausência da trilha nominal. `app/ponto/services/fechamento.py:1498` · `app/red_c42_evidencia.txt:63`

O resumo e o censo estão em `r.md`. O HEAD segue em `fb2114e3a`. [Resumo](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:1) · [Quem mais lê](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:10) · [Conferência do HEAD](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/red_c42_evidencia.txt:75)

### LEI-AKITA para a sessão

```text
c42 LEI-AKITA: origem=app/ponto/portas/celula.py:374, testemunha=app/escala/models.py:1859 + app/ponto/services/fechamento.py:1498, RED=app/ponto/tests/test_e4b_c42_recalculo_regen.py:87 + :99 + :125, quem-mais-le=app/r.md:10, juizes novos=0, padrao=Transactional Outbox

fb2114e3a LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:90, testemunha=app/core/tests/test_smoke_clique_ausencia_efeito.py:184, RED=app/core/tests/test_smoke_chromium_interceptacao.py:135, quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:34, juizes novos=0, padrao=n/a (instrumento)
52455a2b9 LEI-AKITA: origem=app/ponto/management/commands/carimbo_gravado.py:39, testemunha=app/config/crons.py:909, RED=app/chamados/tests/test_contract_crons.py:220, quem-mais-le=app/config/crons.py:769, juizes novos=0, padrao=Single Source of Truth
db8e2eaa2 LEI-AKITA: origem=app/config/crons.py:769, testemunha=app/chamados/tests/test_contract_crons.py:220, RED=app/chamados/tests/test_contract_crons.py:220, quem-mais-le=app/chamados/tests/test_contract_crons.py:220, juizes novos=0, padrao=Single Source of Truth
26ff63a22 LEI-AKITA: origem=app/ponto/catalogo/vereditos.py:6, testemunha=app/ponto/supra_juiz.py:563, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:1464, quem-mais-le=app/colaboradores/services/pos_vinculo.py:68, juizes novos=0, padrao=Single Source of Truth
523eaed5a LEI-AKITA: origem=app/chamados/tests/e4_apoio.py:23 + app/chamados/tests/test_e2_celula_regenerada_reavalia.py:271, testemunha=app/ponto/supra_juiz.py:725 + app/ponto/management/commands/carimbo_gravado.py:39, RED=app/chamados/tests/test_e2_celula_regenerada_reavalia.py:271 + app/ponto/tests/test_e4b_c5_sem_banco.py:412, quem-mais-le=app/ponto/services/cartorio.py:1197 + app/chamados/reconciliador.py:1696, juizes novos=0, padrao=Single Writer Principle
5637f6735 LEI-AKITA: origem=app/ponto/tests/test_porta_celula_dia.py:276 + app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:243, testemunha=app/ponto/catalogo/vereditos.py:6 + app/ponto/portas/celula.py:1148, RED=app/colaboradores/tests/test_feriado_matriz_p1.py:152 + :158 + :161, quem-mais-le=app/colaboradores/services/pos_vinculo.py:68 + app/ponto/services/cartorio.py:1197, juizes novos=0, padrao=Single Writer Principle
d03c5af1d LEI-AKITA: origem=app/ponto/portas/celula.py:340 + :1148, testemunha=app/ponto/services/cartorio.py:1197 + app/ponto/supra_juiz.py:725, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:1284 + :1297 + :1464, quem-mais-le=app/r.md:10, juizes novos=0, padrao=Single Writer Principle
4f06df941 LEI-AKITA: origem=app/ponto/portas/celula.py:237 + :294, testemunha=app/chamados/models.py:3146 + app/escala/models.py:1832, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:1272 + app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:98, quem-mais-le=app/escala/services/cadastro_tipo.py:355 + app/ponto/services/fechamento.py:1052, juizes novos=0, padrao=Single Writer Principle
9704418a6 LEI-AKITA: origem=app/ponto/portas/celula.py:340, testemunha=app/ponto/services/cartorio.py:2205, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:1259 + :1265, quem-mais-le=app/escala/services/cadastro_tipo.py:355 + app/chamados/reconciliador.py:1696, juizes novos=0, padrao=Single Writer Principle
71185a8c4 LEI-AKITA: origem=app/ponto/portas/celula.py:340 + app/chamados/reconciliador.py:1696, testemunha=app/ponto/supra_juiz.py:725 + app/docs/ADR/0002-celula-e-o-dia.md:44, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:412 + :1259, quem-mais-le=app/ponto/services/cartorio.py:1197 + app/ponto/management/commands/supra_juiz.py:218, juizes novos=0, padrao=Single Writer Principle
5710be966 LEI-AKITA: origem=app/chamados/tests/e4b_c7_mutantes.py:344, testemunha=app/chamados/tests/e4b_c7_mutantes.py:336, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:321, quem-mais-le=app/chamados/tests/e4b_c7_mutantes.py:356, juizes novos=0, padrao=n/a (instrumento)
3f320f0f1 LEI-AKITA: origem=app/chamados/reconciliador.py:609 + app/chamados/models.py:2374, testemunha=app/chamados/models.py:686 + app/chamados/reconciliador.py:634, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:1380, quem-mais-le=app/chamados/services/validacao.py:421 + app/ponto/services/lastro.py:338, juizes novos=0, padrao=Single Writer Principle
7235b40b1 LEI-AKITA: origem=app/chamados/reconciliador.py:609 + app/ponto/services/cartorio.py:1197, testemunha=app/ponto/supra_juiz.py:725 + app/ponto/portas/celula.py:1148, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:232 + :1370 + app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:20, quem-mais-le=app/chamados/reconciliador.py:1696 + app/ponto/management/commands/supra_juiz.py:218, juizes novos=0, padrao=Single Writer Principle
1992f7a41 LEI-AKITA: origem=app/chamados/reconciliador.py:1696 + app/ponto/supra_juiz.py:563, testemunha=app/chamados/models.py:2042 + app/ponto/supra_juiz.py:725, RED=app/ponto/tests/test_e4b_c5_sem_banco.py:232 + :602 + app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:20, quem-mais-le=app/ponto/services/cartorio.py:1197 + app/ponto/services/lastro.py:338 + app/ponto/management/commands/supra_juiz.py:218, juizes novos=0, padrao=Single Writer Principle
```

## 06/12 12:27 · sessao a256dd7e780e · ORDEM-VIVA-0612-1210 · leitura · origem=Code

RESUMO: achado | proximo: ATELA-PERGUNTA-PROPRIA-SEM-PAR, FERIADO-L097-HERANCA-D1 | onde: app/docs/BACKLOG.md:2237  
leis lidas: LEI-AKITA (`CLAUDE.md:8–59`), PARADA E AUTONOMIA (`CLAUDE.md:162–184`), VAGA-NUNCA-OCIOSA e DOSSIE-ANTES-DO-CONSTRUTOR (`.claude/skills/fila-e-dossie/SKILL.md:15–35`), arquivo em comum (`.claude/skills/raias-e-pouso/SKILL.md:36–38`), L-097 e L-117 (`app/docs/LEIS.md:115`, `app/docs/LEIS.md:138`).

A GRADE agrupa obras por balde e não dá uma ordem global de despacho. Usei a ordem do bloco OBRAS, incluindo as obras que o registro anterior da ordem já identificava como penduradas. O diretório `logs/GRADE-MESTRA/` consultado continha subdiretórios vazios. `app/docs/GRADE-MESTRA.md:8–9` `bin/placar_grade.py:464–489` `app/docs/BACKLOG.md:717` `app/docs/BACKLOG.md:1982–1983` [nao verificado]

| Obra | Passo Codex e trava | Sítios e cruzamento |
|---|---|---|
| **ATELA-PERGUNTA-PROPRIA-SEM-PAR** · `app/docs/BACKLOG.md:2237` | **Censo** da emissão de pergunta para dia sem par. `travada por: nada`. Os dois pousos de produto exigidos pelo corte já ocorreram. `app/docs/RELATO.md:131` `app/docs/RELATO.md:483` `app/docs/RELATO.md:3402` | `app/chamados/services/disputa_emissao.py:736` e `app/chamados/services/disputa_emissao.py:1194`. **Cruza: não**, para o sítio indicado. `app/docs/BACKLOG.md:2237` |
| **FERIADO-L097-HERANCA-D1** · `app/docs/BACKLOG.md:2296` | **Dossiê** de mão única. `travada por: nada` para o dossiê. O `!` da v2 já existe e a FERIADO-L097-MOTOR está no ar. A construção cabe ao Opus. `app/docs/PROMPTS.md:3186–3187` `app/docs/BACKLOG.md:2295–2296` `.claude/skills/fila-e-dossie/SKILL.md:31–35` | `app/ponto/motor_calculo_v2.py:2666` e `app/ponto/calculador/regras.py:410–432`. **Cruza: não**. `app/docs/BACKLOG.md:2296` |
| **SAIDA-NOTURNA-NO-DIA-CERTO** · `app/docs/BACKLOG.md:2540` | **Construtor** para D1–D3, com dossiê pronto e DIA já pousada. `travada por: pre-requisito` se o despacho considerar a árvore inteira da E4B. `logs/SAIDA-NOTURNA-NO-DIA-CERTO/DOSSIE/r.md:1` `app/docs/RELATO.md:131` `app/docs/RELATO.md:404` | `app/chamados/juizes.py:1029`, `app/chamados/services/materializacao.py:1826` e os demais sítios do dossiê. **Cruza: sim** com a árvore `fb2114e3a` da E4B em `app/chamados/juizes.py` e `app/chamados/models.py`. **Série.** `logs/SAIDA-NOTURNA-NO-DIA-CERTO/DOSSIE/r.md:50` `logs/E4B-SCA-25-COBRANCA-INDEVIDA/c42/q.md:1` |
| **PERGUNTA-DUPLICATA-1110** · `app/docs/BACKLOG.md:2611` | **Construtor** para D8 e os seis REDs, com dossiê pronto. FIO-DUP e E4C-F5-82 pousaram e a lei de mérito foi respondida. `travada por: pre-requisito` pela árvore inteira da E4B. `logs/PERGUNTA-DUPLICATA-1110/PROXIMO.md:2–5` `app/docs/RELATO.md:804` `app/docs/RELATO.md:2013` | `app/chamados/services/fio.py:1554`, `app/chamados/services/fio.py:1592` e `app/chamados/models.py:2882`. **Cruza: sim** com a árvore `fb2114e3a` da E4B em `app/chamados/models.py`. **Série.** `logs/PERGUNTA-DUPLICATA-1110/DOSSIE/r.md:104` `logs/E4B-SCA-25-COBRANCA-INDEVIDA/c42/q.md:1` |

**Confirmei duas aberturas.** A SAIDA e a DUPLICATA passam pelo recorte declarado da *volta* c42, mas ficam em série quando se confere a árvore da obra em voo. Também pulei `FOLGA-TRAB-COMERCIAL-PREVISTO-0`, cuja bateria de escala cruza `b1578ee5d` em `app/ponto/tests/test_inventario_escala.py:327`, `COMPETENCIA-PAGA-UM-JUIZ`, que cruza E4B e REGEN em `fechamento.py`, e `[nome]-NA-IMPRESSAO`, que cruza BECO em `cartorio.py`. Uma terceira e uma quarta abertura sem sobreposição ficam [nao verificado]. `logs/E4B-SCA-25-COBRANCA-INDEVIDA/c42/q.md:1–7` `app/docs/BACKLOG.md:2317` `app/docs/BACKLOG.md:2463` `app/docs/BACKLOG.md:2826` `app/docs/RELATO.md:402` `app/docs/RELATO.md:430`

O diff direto `30ed57d31 22ebe5c66` retornou 169 arquivos. Para atribuir arquivos à EXPIRACAO, usei o delta desde o ancestral comum, que retornou 16 arquivos fora de `app/docs/`, coerente com os 14 limpos e os dois em fusão registrados no RELATO. `app/docs/RELATO.md:401–403`

## 06/12 12:22 · sessao 273396f5ad9f · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code roda a suite e confere o RED e os mutantes | onde: app/ponto/turnos.py:2263
leis lidas: LEI-AKITA 1, 2, 5, 9, 10 e 11 (`CLAUDE.md:11`), L-111, L-126 e L-128 (`app/docs/LEIS.md:137,147,150`), RED-CERTO (`app/docs/PROMPTS.md:3224–3225,3258,3265`), RAZAO-1 e RAZAO-2 (`app/docs/CORTES.md:658–659`).

Recompus os **16 arquivos**. Apliquei os 14 limpos pelos trechos do anexo e fundi os dois conflitantes. Usei a cópia anterior como fonte dos conteúdos cujos hashes batem com os do anexo, inclusive para recuperar as fixtures raspadas. Em `core/juizes.py` e no censo de vínculos, apliquei os trechos do anexo sobre o conteúdo de `main`, incluindo os registros da RAZAO-DA-SOBRA já presentes. A checagem de escrita encontrou só os 16 arquivos e zero marcadores nos editados. `app/core/juizes.py:221,787,1343`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:241,354,407`.

### Resolução por bloco

| Bloco | Lado e motivo |
|---|---|
| 1. Janela e carga da presença | **Fusão.** Entraram a janela de três dias, as meias-noites locais e a carga do painel da EXPIRACAO. A janela aceita o dia civil fornecido por `main`. `app/ponto/turnos.py:2209–2242` |
| 2. `_turno_aberto_calc` | **Fusão.** Ficou o `hoje` obrigatório de `main`. Entraram os limites por instante e o encaminhamento de `presenca`. `app/ponto/turnos.py:2245–2260` |
| 3. `_turno_aberto_puro`, janela e corte | **Fusão.** O miolo recebe o `hoje` calculado na entrada, usa a janela da EXPIRACAO e conserva o corte estrito `timestamp < ate` da sequência. `app/ponto/turnos.py:2263–2283,2461–2463` |
| 4. `_turno_aberto_puro`, veredito | **EXPIRACAO sobre o pareamento de `main`.** A ata alimenta um pareamento, que chega a `turno_aberto_vivo`. A saída solta no HF noturno exato encerra apenas a presença. A atribuição histórica conserva `t < hf`. `app/ponto/turnos.py:308,1971–2001,2309–2329` |
| 5. `turno_aberto_de` | **Fusão.** Ficou o argumento `hoje=` de `main`, usado por `folha_manda`. Entraram a consulta de desligamento e o modo presença. `app/ponto/turnos.py:2332–2351`, `app/relatorios/cartao_pela_celula.py:447–452` |
| 6. `turnos_abertos_de`, candidatos e células | **EXPIRACAO.** O lote aceita células e batidas fornecidas, conserva a resposta `None` para desligados e agrupa as células por colaborador. `app/ponto/turnos.py:2354,2378–2416` |
| 7. `turnos_abertos_de`, veredito em lote | **Fusão.** Entraram os limites civis da EXPIRACAO para cargas próprias e fornecidas. Ficaram a porta do vínculo e o repasse de `hoje` ao mesmo miolo usado pela consulta singular. `app/ponto/turnos.py:2424–2451` |
| Censo de dia em `test_medida_turno_do_par` | **Fusão.** Entrou `janela_do_turno_aberto`, onde ficou a derivação civil. Saiu a entrada do painel, que passou a consultar essa janela. Ficaram as classificações de `main`. `app/core/tests/test_medida_turno_do_par.py:355,397–404,454,466`, `app/core/services/painel_op.py:51–54` |

A pergunta por dia descontada a sobra conserva o juiz de `main`, chamado pela publicação do espelho e pelo fechamento mensal. A pergunta por presença agora passa pelas portas singular e plural da mesma autoridade. `app/ponto/juiz_dia_aberto.py:12–23`, `app/ponto/services/espelho.py:356–360`, `app/ponto/services/fechamento.py:1240–1241`, `app/ponto/turnos.py:2351,2449–2450`.

### Quem mais lê

| Teste | Leitura | [nao verificado]
|---|---|
| `test_contract_juiz_expiracao` | Varre a fonte por AST e protege `expiracao_da_aberta` contra cópias da regra de prazo. `app/ponto/tests/test_contract_juiz_expiracao.py:9,164–182` |
| `test_expiracao_aberta_leitores` | Exercita as portas singular e plural, incluindo lote próprio e fornecido. Cobre o dashboard, o supervisor, a TV, o painel operacional, o situacional e a tela de abertos. Também confere a borda histórica no HF. `app/core/tests/test_expiracao_aberta_leitores.py:45,68,135–169,171–177,194–257,259–280` |
| `test_medida_turno_do_par` | Lê a árvore por AST e confere a classificação da janela civil e a saída do painel da lista. `app/core/tests/test_medida_turno_do_par.py:466,510–515,652–654` |
| `test_tempo_aberto_pelo_juiz` | Usa a entrada retornada pela porta singular como referência para o tempo exibido no dashboard. `app/core/tests/test_tempo_aberto_pelo_juiz.py:103–141`, `app/core/views.py:117–133,1147–1148` |
| RAZAO-DA-SOBRA | O C11 dobra `turno_aberto_de` nos casos de calendário/PDF e exercita, com código real, a carga histórica preservada. O selo do gravado vigia `turnos_abertos_de` como fonte de reapuração nos leitores mensais. A regressão da rescisão observa `hoje` chegando a `_turno_aberto_calc` e `_turno_aberto_puro` e verifica a virada da meia-noite. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:119–166,275,402,429,543`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:37,48–53,68`, `app/folha/tests/test_rescisao.py:407–444` |

### Verificação e RED-CERTO

- O compilador de `py_compile` passou nos dois arquivos. Executei a lógica do módulo com a escrita interceptada para cumprir a proibição de `.pyc`. Os 62 testes estruturais passaram com `SimpleTestCase` substituído por `unittest.TestCase`. No recorte da RAZAO executado em memória, 57 passaram e dois pararam por falta de `django.template`. A suíte Django e a certificação seguem **[nao verificado]**. `app/ponto/turnos.py:2209`, `app/core/tests/test_medida_turno_do_par.py:652`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:739,749`.
- **Mutantes observados em memória.** Desligar a guarda de presença deixa a saída solta viva no HF exato. Trocar `< hf` por `<= hf` move para a véspera a entrada histórica no HF. Ignorar o `hoje` injetado inclui a batida após a meia-noite. Reintroduzir uma cópia de `dt_fim_previsto + 4h` derruba o selo AST. Omitir `janela_do_turno_aberto` de `CLASSIFICAR` derruba a catraca. `app/ponto/turnos.py:308,2254,2318–2328`, `app/folha/tests/test_rescisao.py:433–444`, `app/ponto/tests/test_contract_juiz_expiracao.py:164–166`, `app/core/tests/test_medida_turno_do_par.py:466,652–654`.
- **Mutantes de integração para o Code conferir.** Voltar os leitores ao estoque ou ao pré-filtro de 24/26 h perde a jornada de 27/30 h. Retirar a guarda de desligamento inclui o desligado. Retirar os insumos fornecidos provoca uma segunda carga. Incluir a meia-noite final no lote admite a batida do dia seguinte. Usar a última `E` para exibir o tempo troca a entrada do turno pela marca do intervalo. Remover a entrada futura da carga de exibição ou contá-la como atividade civil derruba o caso do painel. A execução desses mutantes na suíte Django está **[nao verificado]**. `app/core/tests/test_expiracao_aberta_leitores.py:30–80,157–185,239–280`, `app/core/tests/test_tempo_aberto_pelo_juiz.py:103–129`.

## 06/12 12:05 · sessao dca05ff25894 · PACOTE-0612-1205 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: conferir o diff da c82 e acertar a referência e o registro da fila 1210 | onde: app/docs/RELATO.md:417, app/docs/BACKLOG.md:1981
leis lidas: LEI-AKITA 2, 7 e 9 (CLAUDE.md:14, CLAUDE.md:26, CLAUDE.md:31), PARADAS 3, 4 e 5 (CLAUDE.md:174, .claude/skills/paradas-e-avais/SKILL.md:20, .claude/skills/paradas-e-avais/SKILL.md:35), DINHEIRO 1 e 2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20), ORDEM VIVA (.claude/skills/fila-e-dossie/SKILL.md:25) e precedência do corte mais novo no caso documentado (app/docs/PISTA.md:10).
item 1: executa -- como aval nominal do Ronald para `9ceb99b3a334`, tree do commit `50873b65d`. O c2z12 **APROVA** o merge-tree `c9a599852`, com zero diferenças fora de `app/docs/` e digest conferido. A soltura automática esbarrou na falta de `OBRA:` nos commits. O DESENHO cabe ao Ronald. Nesta cópia, o leitor recusa a linha do topo porque a referência ao laudo em `logs/` está indisponível. Soltura efetiva [nao verificado] (ui_arvore.txt:1, ui_laudo_c2z12.md:1, app/docs/RELATO.md:2, app/docs/RELATO.md:8, bin/disjuntor.py:804).
item 2: executa -- como aval nominal do Ronald para `d55026ffb088`, tree de `22ebe5c66` e a mesma que o c8 **APROVA**. O c8 implementa a opção (c), com a borda do `hf` só na presença. A reprovação era do c6. Nesta cópia, a linha do topo também referencia um laudo indisponível em `logs/`. Soltura efetiva [nao verificado] (exp_arvore.txt:1, exp_laudo_c8.md:1, app/docs/PROMPTS.md:3570, app/docs/RELATO.md:3, app/docs/RELATO.md:433, bin/disjuntor.py:804).
item 3: executa -- como decisão técnica de construção. O c31 pede cura do recálculo barrado na regen sob `atomic` externo, com cobrança viva e competência 09 na GUARDA. O desenho das 12:08 atende ao objetivo no papel: outbox durável processa fora do `atomic` da regen, veto deixa trilha e a trava de Empresa fica fora de toda regen. O item 2 trata de quem decide a reescrita, matéria da PARADA 3 já respondida pelo aval 0020: a porta perde o pré-filtro e o juiz único decide. O c31 também cobra RED com banco, hash PRE/POS e reversão da 09, e anota `quem-mais-le` da cobertura. Implementação, inteira verde e opus final NOVO dessa cura [nao verificado] (e4b_laudo_c31.md:3, app/docs/RELATO.md:1, app/docs/RELATO.md:23, app/docs/PROMPTS.md:3559).
item 4: nao executa -- `a4f99a66f` é o commit, com tree `a08274f10`, reprovada pelo c82. O laudo aponta regras antigas que **sobraram** em export/retenção do fechamento. O DESENHO autoriza K9, cartório e supra_juiz pelo T4.2 e manda export e fechamento para a fatia 3. O diff integral da c82 está [nao verificado]. Se incluir alteração de export, o pouso viola o aval. O RELATO registra a repetição da prova na c82, com zero escrita em fechada, o que não comprova a lista de arquivos (beco_laudo_c82.md:4, app/docs/RELATO.md:4, app/docs/RELATO.md:408, app/docs/RELATO.md:417, app/docs/BACKLOG.md:1529).
item 5: executa -- fechar sem pouso é coerente com o c1. O diff reprovado introduz veto de B3 em mão dupla, que já passa com aviso no código da cópia. A obra já consta como fechada sem pouso (delta_laudo_c1.md:1, bin/disjuntor.py:2163, app/docs/BACKLOG.md:1520).
item 6: nao executa -- há contradição nas referências. O 1210 diz que a 1155 segue valendo, embora o 1205 a tenha substituído inteira, e aponta para a 0145, já substituída pela 1200 e registrada como superada pela 1205. O 1210 é a instrução mais nova para a fila, seguindo o precedente escrito de “mais novo vence”. Uma regra geral fora do caso documentado em PISTA está [nao verificado]. A fila literal tem o mesmo conteúdo nos dois avais, salvo o ID. Na cópia, o marcador e as RAIAS ainda são 1205. Todas as obras nomeadas têm registro, incluindo BECO como `O66` e ACORDA F2 na linha de `ACORDA-NA-PORTA`. Faltam as entradas de ordem `ORDEM-VIVA-0612-1200` e `ORDEM-VIVA-0612-1210`. O hook exige a entrada no bloco OBRAS para aceitar o marcador (aval_1210.txt:1, app/docs/PROMPTS.md:3573, app/docs/PROMPTS.md:3574, app/docs/PISTA.md:12, app/docs/BACKLOG.md:8, app/docs/BACKLOG.md:716, app/docs/BACKLOG.md:1528, app/docs/BACKLOG.md:1981, app/docs/BACKLOG.md:2474, app/docs/BACKLOG.md:2840, bin/hook_stop_fila1.py:265).
item 7: nao executa -- as referências a acertar são a atribuição da tree `9ceb99b3a334` ao laudo da UI, o uso de `a4f99a66f` como tree do BECO e a cadeia 1155/0145 do 1210. O c31 às 03:48 confere. O `~03:50` é o registro do handback, e o RELATO já aponta o c41 das 08:06 como reprovação posterior pelo mesmo problema. A EXPIRAÇÃO bate em laudo e tree. A cópia não contém `.git` para confirmar o hash ou repetir os diffs [nao verificado] (app/docs/RELATO.md:2, app/docs/RELATO.md:417, app/docs/RELATO.md:484, app/docs/RELATO.md:563, e4b_laudo_c31.md:2, exp_arvore.txt:1, exp_laudo_c8.md:1, aval_1210.txt:1).

## 06/12 11:31 · sessao 9fcd4adc8985 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 2 | proximo: consolidar 26 candidatos de dispensa e 0 escritas genericas no recorte 09–10 | onde: app/ponto/services/cartorio.py:1488

leis lidas:

- **T4.2 / O66.** `fora_na_borda` e `pos_demissao_cura` dispensam a falta de batida. `pos_demissao_dp` mantém a falta exigível. O cartório passa essa decisão ao classificador. `FURO_COM_COBRANCA_MORTA` e `FURO_SEM_COBRANCA` são protestos que cobram. `FURO_PRE_ADOCAO` é isento. `app/escala/services/leitor_celula.py:15–31`, `app/ponto/services/cartorio.py:1586–1597`, `app/ponto/services/furos_sem_cobranca.py:35`, `app/ponto/supra_juiz.py:47–49`.
- **K9 / L-092 / REGEN.** K9 fecha por TXT vigente válido ou holerite do colaborador em lote publicado. Para as classes fora do vínculo, os dois ramos do cartório dão `continue` antes da lavra. **0 das mudanças listadas chega à escrita pelo caminho genérico**, inclusive na entrada de uma única célula, que também pula o carimbo de precedência após o veto. A guarda é específica desse recorte. A porta formal `regenerar_em_exportada` abre a guarda de regeneração com `apesar_da_lavra=motivo`. `app/folha/export.py:693–733`, `app/ponto/services/cartorio.py:1216–1233`, `:1353–1355`, `:1487–1489`, `:2197–2209`, `app/docs/LEIS.md:125`, `app/ponto/portas/regen_exportada.py:117–123`, `:180–191`. Identidade Git da cópia com `a4f99a66f` [nao verificado].

Pareei **1.470/1.470** chaves em 2026-09 e **345/345** em 2026-10, com **0 duplicatas e 0 chaves exclusivas** em cada competência. Todas as tuplas mudam porque `fato` sai de `-` em todo o recorte. O delta bruto de veredito é **187 `- → nunca_bateu`**, todos partindo de `SEM_RESPOSTA`. O total de 450 fora deste recorte [nao verificado]. As referências aos anexos numeram as linhas `CEL` a partir de 1. `main.cel:1–1815`, `obra.cel:1–1815`.

| `(veredito, protesto, fato)` main → obra | 2026-09 | 2026-10 |
|---|---:|---:|
| `(-, SEM_RESPOSTA, -) → (nunca_bateu, K9_FECHADA, fora_na_borda)` | 2 | 0 |
| `(-, SEM_RESPOSTA, -) → (nunca_bateu, K9_FECHADA, pos_demissao_cura)` | 185 | 0 |
| `(concorde, SEM_PROTESTO, -) → (concorde, SEM_PROTESTO, dentro)` | 98 | 52 |
| `(concorde, SEM_PROTESTO, -) → (concorde, K9_FECHADA, fora_na_borda)` | 110 | 59 |
| `(concorde, SEM_PROTESTO, -) → (concorde, K9_FECHADA, pos_demissao_cura)` | 947 | 201 |
| `(concorde, SEM_PROTESTO, -) → (concorde, K9_FECHADA, pos_demissao_dp)` | 93 | 18 |
| `(fato_em_ausencia, FATO_EM_AUSENCIA, -) → (fato_em_ausencia, FATO_EM_AUSENCIA, dentro)` | 2 | 0 |
| `(fato_sem_previsao, FATO_SEM_PREVISAO, -) → (fato_sem_previsao, FATO_SEM_PREVISAO, dentro)` | 5 | 0 |
| `(furo, FURO_COM_COBRANCA_MORTA, -) → (furo, K9_FECHADA, fora_na_borda)` | 16 | 9 |
| `(furo, FURO_COM_COBRANCA_MORTA, -) → (furo, K9_FECHADA, pos_demissao_cura)` | 0 | 1 |
| `(furo, FURO_COM_COBRANCA_MORTA, -) → (furo, K9_FECHADA, pos_demissao_dp)` | 3 | 0 |
| `(furo, FURO_PARCIAL, -) → (furo, FURO_PARCIAL, dentro)` | 3 | 1 |
| `(furo, BATIDA_ORFA_FORA_TOLERANCIA+FURO_PARCIAL, -) → (furo, BATIDA_ORFA_FORA_TOLERANCIA+FURO_PARCIAL, dentro)` | 0 | 1 |
| `(indefinida, PREVISTO_COM_DIA_INDEFINIDO, -) → (indefinida, K9_FECHADA, fora_na_borda)` | 5 | 2 |
| `(indefinida, PARCIAL_SEM_PERIODO, -) → (indefinida, PARCIAL_SEM_PERIODO, dentro)` | 1 | 0 |
| `(justificado, ADMIN, -) → (justificado, ADMIN, dentro)` | 0 | 1 |
| **Total pareado** (`main.cel:1–1815`, `obra.cel:1–1815`) | **1.470** | **345** |

**Correção dos 47 para 09–10.** São **26 candidatos de dispensa pela regra**: `FURO_COM_COBRANCA_MORTA` **25 na borda + 1 pós-demissão cura** (16 em setembro e 10 em outubro), `FURO_PRE_ADOCAO` **0**, `FURO_SEM_COBRANCA` **0**, `furo → concorde` **0 observado**. Há **29** trocas brutas de protesto de cobrança para `K9_FECHADA`, incluindo **3** `pos_demissao_dp`, em que a falta continua exigível. Os outros **7** `K9_FECHADA` com protesto anterior `PREVISTO_COM_DIA_INDEFINIDO` são de cadastro e mantêm `indefinida` no anexo. O veredito que sairia de um rejulgamento sem K9 [nao verificado]. `main.cel:1–1815`, `obra.cel:1–1815`, `app/escala/services/leitor_celula.py:22–27`, `app/ponto/supra_juiz.py:38–49`, `:350–388`.

**Células com troca de protesto de cobrança.** Em cada linha, `n` referencia `main.cel:n` e `obra.cel:n`. Todas têm `furo` antes e depois, com `FURO_COM_COBRANCA_MORTA → K9_FECHADA`. A lista mostra a transição de `fato`.

```text
2 2026-09 403 2026-09-10 - → fora_na_borda       n=281
2 2026-09 430 2026-09-09 - → fora_na_borda       n=323
2 2026-09 460 2026-09-10 - → fora_na_borda       n=369
2 2026-09 492 2026-09-09 - → fora_na_borda       n=411
2 2026-09 555 2026-09-10 - → fora_na_borda       n=472
2 2026-09 651 2026-09-06 - → fora_na_borda       n=641
2 2026-09 659 2026-09-09 - → fora_na_borda       n=656
2 2026-09 669 2026-09-20 - → fora_na_borda       n=668
2 2026-09 703 2026-09-01 - → fora_na_borda       n=669
2 2026-09 906 2026-09-18 - → fora_na_borda       n=1137
3 2026-09 91  2026-09-13 - → fora_na_borda       n=1483
3 2026-09 122 2026-08-26 - → fora_na_borda       n=1491
3 2026-09 515 2026-08-22 - → fora_na_borda       n=1591
3 2026-09 515 2026-08-24 - → fora_na_borda       n=1593
3 2026-09 515 2026-08-26 - → fora_na_borda       n=1595
3 2026-09 515 2026-08-28 - → fora_na_borda       n=1597
4 2026-09 510 2026-08-28 - → pos_demissao_dp    n=1792
4 2026-09 510 2026-09-15 - → pos_demissao_dp    n=1810
4 2026-09 510 2026-09-16 - → pos_demissao_dp    n=1811
2 2026-10 228 2026-10-15 - → fora_na_borda       n=1198
2 2026-10 325 2026-10-15 - → fora_na_borda       n=1204
2 2026-10 370 2026-10-19 - → fora_na_borda       n=1230
2 2026-10 576 2026-10-13 - → fora_na_borda       n=1265
2 2026-10 863 2026-10-16 - → fora_na_borda       n=1333
2 2026-10 951 2026-10-17 - → fora_na_borda       n=1388
2 2026-10 970 2026-10-18 - → fora_na_borda       n=1411
2 2026-10 970 2026-10-20 - → pos_demissao_cura  n=1413
3 2026-10 643 2026-10-09 - → fora_na_borda       n=1694
3 2026-10 946 2026-10-10 - → fora_na_borda       n=1742
```

## 06/12 11:30 · sessao b8ef8ed9d322 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado | proximo: corrigir o censo de 08 no laudo | onde: obra.cel:966  
leis lidas: K9/K6, L-052, L-092, REGEN-EM-EXPORTADA e T4.2-RETENCAO-LE-O-PROTESTO. `app/folha/export.py:702`, `app/docs/LEIS.md:93`, `app/docs/LEIS.md:125`, `app/ponto/portas/regen_exportada.py:93`, `app/ponto/supra_juiz.py:29`.

Pareamento de **2026-08** por `(emp, comp, colab, dia)` **1.009/1.009**, sem duplicatas nem chaves órfãs. As 1.009 tuplas mudam, incluindo 143 cujo único delta é `fato: - → dentro`. O artefato `SEM_RESPOSTA → nunca_bateu` soma **263** em 08. `main.cel:1–1009`, `obra.cel:1–1009`.  
**31 candidatas nas quatro classes pedidas, frente às 47 do laudo.** São **17 `FURO_COM_COBRANCA_MORTA`** (7 `fora_na_borda`, 10 `pos_demissao_dp`), **12 `FURO_PRE_ADOCAO`** e **2 `FURO_SEM_COBRANCA`** (todas `fora_na_borda`), **0 `furo → concorde`** e **0 candidatas `pos_demissao_cura`**. A regra de vínculo dispensa falta de batida em 21 dessas chaves, e pré-adoção já isenta de cobrança. Os 10 casos `pos_demissao_dp` ficam depois do corte de data do informativo de rescisão. O resultado de um rejulgamento sem a K9 e a exibição efetiva ao DP são [nao verificado]. `main.cel:1–1009`, `obra.cel:1–1009`, `app/escala/services/leitor_celula.py:21–27`, `app/ponto/services/furos_sem_cobranca.py:35`, `app/ponto/supra_juiz.py:47–49`, `app/folha/export.py:1374–1385`.  
**0 dessas mudanças são gravadas pelo caminho genérico do Cartório.** K9 consulta a competência da célula, fechada por exportação vigente ou holerite publicado do próprio colaborador. Para `fora_vinculo`, o `continue` vem antes da lavra, tanto no ramo sem adesão quanto no principal. `K9_FECHADA` é a marca do bloqueio no anexo. A retificação de exportada segue pela porta REGEN. Execução em produção [nao verificado]. `app/folha/export.py:693–733`, `app/ponto/services/cartorio.py:1216–1233`, `:1353–1355`, `:1486–1489`, `:1986–2014`, `app/ponto/portas/regen_exportada.py:113–123`, `:180–191`.

| Comp. | Tupla main → obra (`veredito, protesto, fato`) | N | Exemplo nos dois anexos |
|---|---|---:|---|
| 2026-08 | `concorde, SEM_PROTESTO, - → concorde, K9_FECHADA, fora_na_borda` | 311 | `main.cel:1`, `obra.cel:1` |
| 2026-08 | `concorde, SEM_PROTESTO, - → concorde, K9_FECHADA, pos_demissao_cura` | 179 | `main.cel:65`, `obra.cel:65` |
| 2026-08 | `concorde, SEM_PROTESTO, - → concorde, K9_FECHADA, pos_demissao_dp` | 66 | `main.cel:607`, `obra.cel:607` |
| 2026-08 | `concorde, SEM_PROTESTO, - → concorde, SEM_PROTESTO, dentro` | 137 | `main.cel:2`, `obra.cel:2` |
| 2026-08 | `-, SEM_RESPOSTA, - → nunca_bateu, K9_FECHADA, pos_demissao_cura` | 258 | `main.cel:79`, `obra.cel:79` |
| 2026-08 | `-, SEM_RESPOSTA, - → nunca_bateu, K9_FECHADA, fora_na_borda` | 5 | `main.cel:159`, `obra.cel:159` |
| 2026-08 | `furo, FURO_COM_COBRANCA_MORTA, - → furo, K9_FECHADA, fora_na_borda` | 7 | `main.cel:64`, `obra.cel:64` |
| 2026-08 | `furo, FURO_COM_COBRANCA_MORTA, - → furo, K9_FECHADA, pos_demissao_dp` | 10 | `main.cel:966`, `obra.cel:966` |
| 2026-08 | `furo, FURO_PRE_ADOCAO, - → furo, K9_FECHADA, fora_na_borda` | 12 | `main.cel:635`, `obra.cel:635` |
| 2026-08 | `furo, FURO_SEM_COBRANCA, - → furo, K9_FECHADA, fora_na_borda` | 2 | `main.cel:169`, `obra.cel:169` |
| 2026-08 | `furo, FURO_PARCIAL, - → furo, FURO_PARCIAL, dentro` | 1 | `main.cel:902`, `obra.cel:902` |
| 2026-08 | `indefinida, PREVISTO_COM_DIA_INDEFINIDO, - → indefinida, K9_FECHADA, fora_na_borda` | 10 | `main.cel:38`, `obra.cel:38` |
| 2026-08 | `indefinida, PREVISTO_COM_DIA_INDEFINIDO, - → indefinida, PREVISTO_COM_DIA_INDEFINIDO, dentro` | 3 | `main.cel:596`, `obra.cel:596` |
| 2026-08 | `fato_sem_previsao, FATO_SEM_PREVISAO, - → fato_sem_previsao, K9_FECHADA, fora_na_borda` | 1 | `main.cel:911`, `obra.cel:911` |
| 2026-08 | `faltou, ADMIN, - → faltou, ADMIN, dentro` | 2 | `main.cel:873`, `obra.cel:873` |
| 2026-08 | `trabalhou, ADMIN, - → trabalhou, K9_FECHADA, pos_demissao_dp` | 5 | `main.cel:979`, `obra.cel:979` |

**31 candidatas por chave.** Em todas, o veredito é `furo → furo` e o fato é `- →` a classe indicada na última coluna. `main.cel:64–981`, `obra.cel:64–981`.
```text
2 2026-08 223 2026-08-06 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:64 obra.cel:64
2 2026-08 448 2026-08-07 FURO_SEM_COBRANCA       → K9_FECHADA fora_na_borda    main.cel:169 obra.cel:169
2 2026-08 630 2026-08-05 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:312 obra.cel:312
2 2026-08 728 2026-08-08 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:375 obra.cel:375
2 2026-08 831 2026-08-17 FURO_SEM_COBRANCA       → K9_FECHADA fora_na_borda    main.cel:581 obra.cel:581
2 2026-08 858 2026-08-20 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:629 obra.cel:629
2 2026-08 866 2026-07-23 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:635 obra.cel:635
2 2026-08 866 2026-08-04 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:647 obra.cel:647
2 2026-08 891 2026-07-21 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:833 obra.cel:833
2 2026-08 891 2026-07-23 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:835 obra.cel:835
2 2026-08 891 2026-07-25 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:837 obra.cel:837
2 2026-08 891 2026-07-27 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:839 obra.cel:839
2 2026-08 891 2026-07-29 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:841 obra.cel:841
2 2026-08 891 2026-07-31 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:843 obra.cel:843
2 2026-08 891 2026-08-02 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:845 obra.cel:845
2 2026-08 891 2026-08-04 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:847 obra.cel:847
2 2026-08 891 2026-08-06 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:849 obra.cel:849
2 2026-08 891 2026-08-08 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:851 obra.cel:851
2 2026-08 891 2026-08-10 FURO_PRE_ADOCAO         → K9_FECHADA fora_na_borda    main.cel:853 obra.cel:853
3 2026-08 172 2026-08-12 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:892 obra.cel:892
4 2026-08 31  2026-08-19 FURO_COM_COBRANCA_MORTA → K9_FECHADA fora_na_borda    main.cel:933 obra.cel:933
4 2026-08 510 2026-07-21 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:966 obra.cel:966
4 2026-08 510 2026-07-22 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:967 obra.cel:967
4 2026-08 510 2026-07-23 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:968 obra.cel:968
4 2026-08 510 2026-07-24 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:969 obra.cel:969
4 2026-08 510 2026-07-27 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:972 obra.cel:972
4 2026-08 510 2026-07-28 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:973 obra.cel:973
4 2026-08 510 2026-07-29 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:974 obra.cel:974
4 2026-08 510 2026-07-30 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:975 obra.cel:975
4 2026-08 510 2026-07-31 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:976 obra.cel:976
4 2026-08 510 2026-08-05 FURO_COM_COBRANCA_MORTA → K9_FECHADA pos_demissao_dp main.cel:981 obra.cel:981
```

## 06/12 11:25 · sessao 0078d4ba0cd3 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: completar o anexo raspado a partir da linha cortada | onde: obra.wrapper:964

leis lidas: K9 fecha a célula por TXT vigente da empresa ou holerite publicado do colaborador (`app/folha/export.py:693–699`, `:722–733`). A L-092 registra a proteção do gravado e a porta REGEN. A L-113 altera a regra de recálculo (`app/docs/LEIS.md:125`, `:155`).

| Tupla `(veredito, protesto, fato)` main → obra | 2026-08 | 2026-09 | 2026-10 |
|---|---:|---:|---:|
| `(concorde, SEM_PROTESTO, -)` → `(concorde, SEM_PROTESTO, dentro)` | 98 | 16 | — |
| `(concorde, SEM_PROTESTO, -)` → `(concorde, K9_FECHADA, fora_na_borda)` | 275 | 16 | — |
| `(concorde, SEM_PROTESTO, -)` → `(concorde, K9_FECHADA, pos_demissao_cura)` | 170 | 58 | — |
| `(concorde, SEM_PROTESTO, -)` → `(concorde, K9_FECHADA, pos_demissao_dp)` | 19 | 0 | — |
| `(-, SEM_RESPOSTA, -)` → `(nunca_bateu, K9_FECHADA, fora_na_borda)` | 5 | 0 | — |
| `(-, SEM_RESPOSTA, -)` → `(nunca_bateu, K9_FECHADA, pos_demissao_cura)` | 258 | 13 | — |
| `(indefinida, PREVISTO_COM_DIA_INDEFINIDO, -)` → `(indefinida, PREVISTO_COM_DIA_INDEFINIDO, dentro)` | 1 | 0 | — |
| `(indefinida, PREVISTO_COM_DIA_INDEFINIDO, -)` → `(indefinida, K9_FECHADA, fora_na_borda)` | 9 | 0 | — |
| `(furo, FURO_COM_COBRANCA_MORTA, -)` → `(furo, K9_FECHADA, fora_na_borda)` | 5 | 0 | — |
| `(furo, FURO_PRE_ADOCAO, -)` → `(furo, K9_FECHADA, fora_na_borda)` | 12 | 0 | — |
| `(furo, FURO_SEM_COBRANCA, -)` → `(furo, K9_FECHADA, fora_na_borda)` | 2 | 0 | — |
| **Chaves pareadas / universo declarado** | **854 / 1.009** | **103 / 1.470** | **0 / 345** |

Contagens só das linhas completas pareadas por `(emp, comp, colab, dia)`. O zero vale para o trecho pareado. `—` indica [nao verificado]. Das 450 mudanças brutas informadas, o trecho confirma 276 saídas de `SEM_RESPOSTA` para `nunca_bateu`. As 174 restantes ficam [nao verificado]. `main.wrapper:7–1239`, `:3281–3286` · `obra.wrapper:7–964`.

**DP.** O trecho confirma **19 candidatos** nas classes pedidas, todos `fora_na_borda`: 5 `FURO_COM_COBRANCA_MORTA`, 12 `FURO_PRE_ADOCAO` e 2 `FURO_SEM_COBRANCA`. Foram observados 0 `furo → concorde` e 0 candidatos `pos_demissao_cura` nesse trecho. O total de **47** do laudo fica [nao verificado]. Os 9 `indefinida → indefinida` com troca de protesto são casos de cadastro. `obra.wrapper:44–859` · `app/escala/services/leitor_celula.py:25–27` · `app/ponto/supra_juiz.py:347–385`.

**Escrita genérica.** **0 para as células fechadas que o Cartório classifica fora do vínculo**, inclusive com `forcar=True`. A guarda roda com a ata do ato, antes da lavra, tanto no ramo sem adesão quanto no normal, e o contador da guarda também impede a escrita de precedência. Isso cobre `fora_na_borda` e `pos_demissao_cura`; células `dentro` seguem pelo julgamento normal. A retificação da exportada passa pela REGEN com motivo explícito. `app/ponto/services/cartorio.py:1216–1233`, `:1353–1355`, `:1483–1489`, `:2208–2210` · `app/escala/services/leitor_celula.py:15–27` · `app/ponto/portas/regen_exportada.py:117–123`, `:180–191`.

**Células candidatas pareadas** — `emp comp colab dia antes→depois`. Em cada linha, `furo` permanece, o fato passa de `-` a `fora_na_borda` e a seta mostra o protesto. As referências são `main.wrapper` e `obra.wrapper`.

```text
2 2026-08 223 2026-08-06 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:70 obra.wrapper:70
2 2026-08 630 2026-08-05 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:441 obra.wrapper:318
2 2026-08 728 2026-08-08 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:520 obra.wrapper:381
2 2026-08 858 2026-08-20 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:898 obra.wrapper:635
2 2026-08 866 2026-08-04 FURO_COM_COBRANCA_MORTA→K9_FECHADA main.wrapper:916 obra.wrapper:653
2 2026-08 866 2026-07-23 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:904 obra.wrapper:641
2 2026-08 891 2026-07-21 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1102 obra.wrapper:839
2 2026-08 891 2026-07-23 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1104 obra.wrapper:841
2 2026-08 891 2026-07-25 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1106 obra.wrapper:843
2 2026-08 891 2026-07-27 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1108 obra.wrapper:845
2 2026-08 891 2026-07-29 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1110 obra.wrapper:847
2 2026-08 891 2026-07-31 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1112 obra.wrapper:849
2 2026-08 891 2026-08-02 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1114 obra.wrapper:851
2 2026-08 891 2026-08-04 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1116 obra.wrapper:853
2 2026-08 891 2026-08-06 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1118 obra.wrapper:855
2 2026-08 891 2026-08-08 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1120 obra.wrapper:857
2 2026-08 891 2026-08-10 FURO_PRE_ADOCAO→K9_FECHADA main.wrapper:1122 obra.wrapper:859
2 2026-08 448 2026-08-07 FURO_SEM_COBRANCA→K9_FECHADA main.wrapper:246 obra.wrapper:175
2 2026-08 831 2026-08-17 FURO_SEM_COBRANCA→K9_FECHADA main.wrapper:850 obra.wrapper:587
```

## 06/12 10:35 · sessao c3de6969b5db · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os seis alvos com Django | onde: app/manage.py:11

leis lidas:

- O aval TRES-DA-MANHA-0612-0905, item 3, faz do T4.2 `_fora` o «juiz unico do “dia fora do vinculo”» e manda K9, dispensa O66 e supra perguntar a ele. A regra incorporada diz «a demissao manda, lida pelo juiz esta_desligado». Esse juiz lê a situação gravada. A data cadastrada, sozinha, deixa o colaborador ativo. `app/docs/PROMPTS.md:3570`, `app/docs/PROMPTS.md:3551`, `app/docs/CORTES.md:524`, `app/colaboradores/services/desligamento.py:25`
- LEI-AKITA 2/5/9/11, GRADE-SEM-VÍNCULO (b), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO. `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:31`, `app/docs/PROMPTS.md:1437`, `app/docs/BACKLOG.md:733`, `app/docs/BACKLOG.md:734`

| RED da inteira_c81 | Falhava na base `219043aa4`? | Classe e cura |
|---|---|---|
| 1. E2 `test_demitido_na_vespera_sem_fato_nao_deve_nada` | **Não, no recorte.** A data bastava para a grade responder `fora_vinculo`. A tarefa devolvia `('fora_vinculo', (False, []))`. `219043aa4:app/escala/services/leitor_celula.py:470`, `app/chamados/services/tarefa_do_dia.py:227` | **Mudança autorizada da premissa.** A fixture grava o desligamento efetivado. Continua exigindo `fora_vinculo`, sem dúvida e sem perguntas. `app/chamados/tests/test_e2_tarefa_do_dia.py:559` |
| 2. HX `test_fora_vinculo_nao_e_nao_sei` | **Não, no recorte.** O leitor antigo devolvia `('fora_vinculo', [])` com a data da fixture. `219043aa4:app/escala/services/leitor_celula.py:470`, `app/chamados/services/declaracao_texto.py:104` | **Mudança autorizada da premissa.** A fixture grava a situação `desligado`. O selo continua distinguindo `fora_vinculo` de `sem_celula`. `app/chamados/tests/test_hx_ata_nao_sabe.py:71` |
| 3. Grade alimentada | **Não, no recorte.** A grade da base devolvia `['fora_vinculo', 'fora_vinculo', 'trabalho']`. `219043aa4:app/escala/services/leitor_celula.py:470` | **Mudança autorizada da premissa.** A fixture passa de ativo com data cadastrada a desligado. Continuam valendo a sequência, a igualdade entre as duas leituras e a ausência de consultas a célula e escala no caminho alimentado. `app/escala/tests/test_grade_alimentada.py:20`, `app/escala/tests/test_grade_alimentada.py:45` |
| 4. FND `test_MORDE_dia_apos_a_demissao_nao_acusa` | **Não, no recorte.** E1 comparava só a data e suprimia `PREVISTO_COM_DIA_INDEFINIDO`. `219043aa4:app/ponto/supra_juiz.py:206` | **Mudança autorizada da premissa.** A fixture efetiva o desligamento e continua exigindo ausência da acusação. E1 lê a classe pós-demissão do T4.2. `app/ponto/tests/test_fnd_pergunta_a_juiza.py:233`, `app/ponto/supra_juiz.py:204` |
| 5. O48 `test_fora_do_vinculo_INTEIRO_e_RESPOSTA_zero_nunca_silencio` | **Não, no recorte que falhou.** A grade da base respondia `fora_vinculo` em toda a janela. O mensal exclui esses dias do filtro de silêncio e soma zero dias e zero minutos previstos. `219043aa4:app/escala/services/leitor_celula.py:470`, `app/ponto/services/fechamento.py:1279` | **Mudança autorizada da premissa.** Fixei o desligamento no primeiro dia da janela, sem fato. Assim o colaborador pertence ao universo mensal e a janela inteira exercita `fora_vinculo`. As três asserções seguem intactas. `app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:185`, `app/ponto/services/fechamento.py:550`, `app/escala/services/leitor_celula.py:60` |
| 6. O219 `test_a_regra_vem_do_helper_unico_e_nao_de_conta_propria` | **Não.** Executei o selo AST sobre o fonte da base. Os dois ramos chamavam `_regra_do_dia` em `regra=`. `219043aa4:app/ponto/services/cartorio.py:1332`, `219043aa4:app/ponto/services/cartorio.py:1479`, `app/ponto/tests/test_o219_versao_da_regra.py:234` | **Regressão da c81 no contrato AST.** O ramo normal volta a passar a chamada direta. Ata e impressão usam o mesmo cache por dia. O selo ficou intacto. `app/ponto/services/cartorio.py:1294`, `app/ponto/services/cartorio.py:1482`, `app/ponto/services/cartorio.py:1511` |

**Hunks.** Cinco fixtures registram a história do aval junto à mudança de cadastro. No Cartório, o único hunk de produção recoloca `_regra_do_dia(data)` na preparação da ata e em `regra=`. K9 e a dispensa O66 continuam lendo a mesma classe, assim como o supra. `app/chamados/tests/test_e2_tarefa_do_dia.py:561`, `app/chamados/tests/test_hx_ata_nao_sabe.py:72`, `app/escala/tests/test_grade_alimentada.py:20`, `app/ponto/tests/test_fnd_pergunta_a_juiza.py:234`, `app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:194`, `app/ponto/services/cartorio.py:1482`, `app/ponto/services/cartorio.py:1487`, `app/ponto/services/cartorio.py:1511`, `app/ponto/supra_juiz.py:210`

**RED e mutantes.** Os seis REDs constam do anexo `falhas_c81.txt` fornecido. Os recortes em memória executaram os caminhos da base e da c81 com a premissa original, e os da cópia com a premissa corrigida. Forçar `esta_desligado` a falso no ramo pós-demissão fez os cinco recortes divergirem de novo e derrubou o selo de cura em aberta. Forçá-lo a verdadeiro derrubou o caso complementar do ativo com data cadastrada. No O219, repor a variável local `regra` e passá-la em `regra=` fez o selo falhar novamente com `ast.Name`. `app/escala/services/leitor_celula.py:45`, `app/chamados/tests/test_o66_classe_c_memoria.py:189`, `app/chamados/tests/test_o66_classe_c_memoria.py:295`, `app/ponto/tests/test_o219_versao_da_regra.py:234`

**Execução.** Os 15 testes O66 em memória passaram, inclusive o congelamento K9, e `git diff --check` passou. O comando dos seis alvos na cópia parou em `ModuleNotFoundError: django.core`, antes da coleta. Execução Django na base e na cópia, certificação do Code e do opus, DINHEIRO 1 e lista de candidatas fechadas ao pouso [nao verificado]. `app/chamados/tests/test_o66_classe_c_memoria.py:40`, `app/chamados/tests/test_o66_classe_c_memoria.py:379`, `app/manage.py:11`, `app/docs/PROMPTS.md:3570`

MSG:
```text
BECO-FIO-FECHADO-CELULA-ABERTA c82: alinhar as fixtures ao desligamento efetivado e restaurar o selo O219
LEI-AKITA: origem=app/ponto/services/cartorio.py:1482, testemunha=T4.2 em app/escala/services/leitor_celula.py:38 e helper de versão em app/ponto/services/cartorio.py:1294, RED=seis falhas do anexo falhas_c81.txt, quem-mais-le=K9 e O66 em app/ponto/services/cartorio.py:1487 / E1 em app/ponto/supra_juiz.py:210 / tarefa em app/chamados/services/tarefa_do_dia.py:696 / declaração em app/chamados/services/declaracao_texto.py:104 / folha em app/folha/export.py:338, juizes novos=0, padrao=juiz unico
```

## 06/12 10:28 · sessao 694cdc30e147 · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar com Django e mypy e encaminhar ao Opus | onde: app/ponto/services/espelho.py:1306

leis lidas: LEI-AKITA, origem e RED primeiro (`CLAUDE.md:11`, `CLAUDE.md:22`), L-126 e rito RED-CERTO (`app/docs/LEIS.md:147`, `.claude/skills/codex-e-agentes/SKILL.md:21`), L-037 e L-038 (`app/docs/LEIS.md:85`, `app/docs/LEIS.md:86`) e Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

**Cura na origem, opção (a).** A c2z10 (`dfcc081aa`) tipou `resumo` como um dicionário de valores heterogêneos. Os casts dizem ao mypy que as três chaves usadas nas subtrações são numéricas. Uma anotação local `: float` sozinha ainda deixaria o lado direito com o tipo da união. O import local preserva o mesmo `cast`, que devolve o próprio valor, inclusive `None`. (`app/ponto/services/espelho.py:1282`, `app/ponto/services/espelho.py:1311`, `app/ponto/services/espelho.py:1322`, `/usr/lib/python3.12/typing.py:2154`)

A opção (b) faria os testes passarem ao fornecer o global em cada ambiente. Os dois carregadores compilam apenas as funções selecionadas, com os nomes fornecidos pelo chamador. O import local resolve a dependência no próprio corpo extraído e dispensa alterações nos carregadores. (`app/chamados/tests/e4_apoio.py:8`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:228`, `app/ponto/tests/test_feriado_l097_c11.py:21`, `app/ponto/tests/test_feriado_l097_c11.py:236`)

**Hunk** — `app/ponto/services/espelho.py:1306`, `:1311` e `:1322`. A worktree tem só esse arquivo alterado e o HEAD segue em `d9f49781d`.

```diff
+    from typing import cast
+
-    total_noturnas = typing.cast(float, resumo['total_noturnas'])
-    noturnas_relogio = typing.cast(float, resumo['noturnas_relogio'])
+    total_noturnas = cast(float, resumo['total_noturnas'])
+    noturnas_relogio = cast(float, resumo['noturnas_relogio'])
-        resumo['saldo'] = typing.cast(float, resumo['total_trabalhadas']) - horas_previstas
+        resumo['saldo'] = cast(float, resumo['total_trabalhadas']) - horas_previstas
```

**RED** — `d9f49781d:app/ponto/services/espelho.py:1309` reproduziu `NameError: name 'typing' is not defined` nos dois carregadores.

**Mutante** — Recoloquei `typing.cast` em memória, um total de cada vez. `total_noturnas` e `noturnas_relogio` devolveram o `NameError` nos dois carregadores. `total_trabalhadas` devolveu o mesmo erro no ramo `periodo_exato` exercitado por RAZAO-DA-SOBRA. (`app/ponto/services/espelho.py:1311`, `app/ponto/services/espelho.py:1312`, `app/ponto/services/espelho.py:1322`)

**Prova na worktree**

- `test_feriado_l097_c11.py` — 9 passaram na execução direta. (`app/ponto/tests/test_feriado_l097_c11.py:236`)
- `test_razao_sobra_c11_sem_banco.py` — a execução direta encontrou 37 erros de dependência do Django. Com dublês em memória para os imports do ORM e o fuso, 31 de 33 passaram. Os dois de HTML ficaram bloqueados pela ausência de `django.template`. (`app/chamados/veredito_lavrado.py:90`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:718`)
- `test_pdf_nao_calcula.py` — a execução direta parou no import de `django.test`. Os cinco testes passaram com `unittest.TestCase` no lugar de `SimpleTestCase`, em memória. (`app/relatorios/tests/test_pdf_nao_calcula.py:28`, `app/relatorios/tests/test_pdf_nao_calcula.py:89`)
- O Python local também não tem mypy. O contrato de tipagem e a suite inteira com o ambiente oficial ficam [nao verificado] para o Code. (`app/requirements.txt:36`, `app/core/tests/test_contract_mypy.py:19`)

MSG:
```text
UI-RESCISAO c2z12 — resolver os casts no corpo do espelho

LEI-AKITA: origem=app/ponto/services/espelho.py:1306, testemunha=app/ponto/services/espelho.py:464, RED=app/ponto/tests/test_razao_sobra_c11_sem_banco.py:228 e app/ponto/tests/test_feriado_l097_c11.py:273, quem-mais-le=app/ponto/views.py:162 e app/api/views.py:1322 e app/relatorios/pdf_espelho.py:244, juizes novos=0, padrao=Single Source of Truth
```

## 06/12 09:59 · sessao 37c1536fec91 · UI-RESCISAO · construtor · origem=Code

RESUMO: verde 0 | proximo: certificação pelo Code e revisão pelo Opus | onde: app/relatorios/tests/test_pdf_nao_calcula.py:47
leis lidas: L-002 e L-126 (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:147`), O9 e a regra de encolhimento (`app/relatorios/tests/test_pdf_nao_calcula.py:4`, `app/relatorios/tests/test_pdf_nao_calcula.py:45`), RED-CERTO e os dois avais (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3265`).

**Hunk** — `app/relatorios/tests/test_pdf_nao_calcula.py:47` e `app/relatorios/tests/test_pdf_nao_calcula.py:55`

```diff
-    ('pdf_espelho.py', 'minutos_previstos_do_dia'): 1,
+# 06/12, UI-RESCISAO: o PDF passou a ler as horas previstas do resumo do espelho (espelho.py:1315 -> pdf_espelho.py:244). [nao verificado]
```

**RED (c2z9)** — Reproduzi `entrada PODRE na divida` para `pdf_espelho.py / minutos_previstos_do_dia`. A c2z9 já fazia o PDF ler o resumo do espelho, e a dívida ainda registrava a chamada removida. Com o hunk, os cinco casos do selo passaram em `unittest.TestCase`, usado no lugar de `SimpleTestCase` porque `django.test` estava indisponível no Python local. Suite integral [nao verificado]. `app/ponto/services/espelho.py:1315`, `app/relatorios/pdf_espelho.py:244`, `app/relatorios/tests/test_pdf_nao_calcula.py:89`, `app/relatorios/tests/test_pdf_nao_calcula.py:109`.

**Mutantes** — Recolocar a entrada em `DIVIDA` em memória reproduziu o RED. Restaurar em memória o import e a soma local com `minutos_previstos_do_dia` no PDF, com a dívida já reduzida, derrubou o selo com `CALCULO NOVO`. `app/relatorios/tests/test_pdf_nao_calcula.py:47`, `app/relatorios/tests/test_pdf_nao_calcula.py:96`, `app/relatorios/tests/test_pdf_nao_calcula.py:109`, `app/relatorios/pdf_espelho.py:247` na base `e97c187b4`.

**Diagrama** — O `ARQUITETURA.mmd` bate byte a byte com a saída do gerador em memória. Pode ficar como está. `app/docs/ARQUITETURA.mmd:1`, `app/core/management/commands/gerar_diagrama.py:911`.

MSG:
```text
UI-RESCISAO c2z10+c2z11 — tipar os totais do espelho, atualizar o mapa e reduzir a dívida do PDF
LEI-AKITA: origem=app/ponto/services/espelho.py:1282 e app/ponto/services/espelho.py:1315 e app/docs/MAPA.md:239, testemunha=app/relatorios/cartao_pela_celula.py:383 e app/relatorios/pdf_espelho.py:244 e app/core/management/commands/gerar_diagrama.py:841, RED=app/core/tests/test_contract_mypy.py:23 e app/core/tests/test_selo_diagrama_do_codigo.py:46 e app/core/tests/test_selo_diagrama_do_codigo.py:98 e app/relatorios/tests/test_pdf_nao_calcula.py:96 e app/relatorios/tests/test_pdf_nao_calcula.py:109, quem-mais-le=app/ponto/views.py:164 e app/api/views.py:1359, juizes novos=0, padrao=Single Source of Truth
```

## 06/12 09:55 · sessao eb9f6736d6d2 · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar a exclusão da entrada obsoleta do selo PDF | onde: app/relatorios/tests/test_pdf_nao_calcula.py:49

leis lidas: LEI-AKITA e escopo literal (`CLAUDE.md:8`, `CLAUDE.md:31`), L-126 (`app/docs/LEIS.md:147`), L-037 e L-038 (`app/docs/LEIS.md:85`), RED-CERTO (`.claude/skills/codex-e-agentes/SKILL.md:22`) e padrão `fitness function / selo` (`app/docs/PLANO-PADROES.md:57`).

- **Tipagem.** `app/ponto/services/espelho.py:1282` tipa o resumo com números, indicadores, texto, listas de datas, relatos e `None`. `app/ponto/services/espelho.py:1342` tipa o dicionário que recebe os totais da folha. O RED da c2z9 foi o contrato acusar três erros em `app/core/tests/test_contract_mypy.py:23`. **Mutante:** retirar as duas anotações e restaurar a inferência da c2z9. A sintaxe e a publicação com insumos simulados passaram. Mypy [nao verificado].
- **Diagrama e mapa.** `app/docs/MAPA.md:239` passou de **198/173** para **200 portas / 175 sem trilha** pelas duas rotas POST da rescisão (`app/folha/urls.py:10`, `app/folha/urls.py:14`). `app/docs/ARQUITETURA.mmd:1` coincidiu byte a byte com a saída estática do gerador. Os dois REDs da c2z9 apontavam divergência do mapa (`app/core/tests/test_selo_diagrama_do_codigo.py:46`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`). **Mutante:** restaurar `198/173`, o que reproduziu ambas as falhas na checagem em memória com o censo de rotas calculado por diferença. Execução canônica com Django [nao verificado].
- **Dívida do PDF.** A chamada a `minutos_previstos_do_dia` caiu de **1 para 0** no PDF. O espelho publica as horas previstas em `app/ponto/services/espelho.py:1315` e o PDF lê o resumo em `app/relatorios/pdf_espelho.py:244`. O RED de `app/relatorios/tests/test_pdf_nao_calcula.py:109` é a entrada obsoleta da linha 49. A exclusão passou nos cinco casos em memória. **Mutante:** recolocar `('pdf_espelho.py', 'minutos_previstos_do_dia'): 1`, o que reproduziu o RED por entrada podre. A edição na cópia depende do aval porque o arquivo está fora da lista do brief (`CLAUDE.md:31`).

Recorte para a sessão (`bin/suite.sh:226`):

```sh
--only "core.tests.test_contract_mypy core.tests.test_selo_diagrama_do_codigo relatorios.tests.test_pdf_nao_calcula relatorios.tests.test_lavratura_parcial folha.tests.test_rescisao"
```

MSG:
```text
UI-RESCISAO c2z10 — tipar os totais do espelho e atualizar o mapa

LEI-AKITA: origem=app/ponto/services/espelho.py:1282 e app/docs/MAPA.md:239, testemunha=app/relatorios/cartao_pela_celula.py:383 e app/core/management/commands/gerar_diagrama.py:841, RED=app/core/tests/test_contract_mypy.py:23 e app/core/tests/test_selo_diagrama_do_codigo.py:46 e app/core/tests/test_selo_diagrama_do_codigo.py:98, quem-mais-le=app/ponto/views.py:164 e app/api/views.py:1359 e app/relatorios/pdf_espelho.py:244, juizes novos=0, padrao=fitness function / selo
```

## 06/12 09:42 · sessao 7119da5476bf · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

A c8 usa `Turno.data_turno` fornecido pelo pareador e o `hf` dos marcos já carregados. No ensaio em memória, o `hf` exato fechou a presença, e `hf ± 1s` e `hf ± 1µs` ficaram abertos no singular e em lote. [ponto/turnos.py:2325](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/turnos.py:2325)

Os 54 testes estáticos passaram no recorte sem Django. `derivacoes_de_dia` voltou a **71**, e o registro por sítio ficou sem diferenças. O mutante que restaura `data_local(entrada)` volta a 72 e reintroduz o sítio. [r.md:11](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:11) [nao verificado]

O RED novo cobre a consulta no dia seguinte. Ele falha ao trocar `turno.data_turno` por `hoje` ou ao apagar o bloco de presença, pois a marca solta volta a aparecer como turno aberto. [ponto/tests/test_colabs_em_turno_stored.py:204](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/tests/test_colabs_em_turno_stored.py:204)

O `r.md` reúne os rótulos `--only`, os mutantes e o bloco `MSG:` com a linha LEI-AKITA. Execução Django com banco e certificação pelo Code e pelo opus [nao verificado]. [r.md:15](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:15)

## 06/12 09:34 · sessao 15c2298afe00 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar a mesma sonda nas duas arvores e comparar o veredito por chave CEL | onde: app/docs/PROMPTS.md:3570

- **Fechamento nas duas pernas.** A c81 chama `folha.export.competencia_fechada_para_celula` com a competência do fim de `ponto.janelas.janela_atual` e o ID do colaborador. `fontes=True` devolve `exportacao`, `holerite` ou ambas. O relato registra que esse juiz já havia pousado em 24/10, por isso a sonda procura a mesma API na base. O código exato de `219043aa4` está [nao verificado]. Se a API divergir, a sonda registra `SEM-RESPOSTA` para as células afetadas. `app/ponto/services/cartorio.py:1216` · `app/ponto/janelas.py:72` · `app/folha/export.py:661` · `app/folha/export.py:702` · `app/docs/RELATO.md:10275`
- **Universo comum.** O recorte cadastral inclui toda `CelulaDia` anterior à admissão, no dia da demissão ou posterior a ela. Situação, batidas e ata ficam como insumos do julgamento. Na c81, a sonda observa a classe que `_fora` devolve ao próprio cartório com a ata da passagem. O mesmo juiz alimenta E1. O hash usa as chaves das células fechadas, inclusive as que tiverem erro de julgamento. `app/colaboradores/models.py:321` · `app/escala/models.py:1846` · `app/escala/services/leitor_celula.py:38` · `app/ponto/services/cartorio.py:1353` · `app/ponto/services/cartorio.py:1481` · `app/ponto/supra_juiz.py:155` · `app/ponto/supra_juiz.py:204`
- **Veredito.** A entrada pública é `cartorio.julgar_celula`, com `apply_=False` e `forcar=True`. A sonda observa o retorno da porta `veredito_que_a_lavra_escreve`, que incorpora a decisão do admin e o `cobrado` calculado pelo cartório. Quando K9 declara bloqueio, o veredito efetivo é o que a célula já guarda. No ramo sem adesão, o modo de leitura pode devolver apenas o contador. Esse caso sai como `SEM-RESPOSTA`. A medida cobre a passagem de leitura, e o fluxo aplicado pode ter outras passagens após reconciliar ou emitir. `app/ponto/services/cartorio.py:2163` · `app/ponto/services/cartorio.py:1227` · `app/ponto/services/cartorio.py:1371` · `app/ponto/services/cartorio.py:1601` · `app/ponto/services/cartorio.py:1631` · `app/ponto/portas/celula.py:1070` · `app/ponto/services/cartorio.py:1083` · `app/ponto/services/cartorio.py:1091`
- **Conferência do A/B.** Use o mesmo `md5` de `lavra_de_prod=OK` no terminal e confira o mesmo `universo_sha256`, `TOTAL` e contagens nas duas pernas. Nas linhas `CEL`, a chave está nos campos 2 a 5 e a troca de veredito está no campo 6. O relógio do juiz foi fixado no instante do aval para as duas pernas. O wrapper inicializa Django em `juliani`, importa a lavra na sombra antes da sonda e grava o `.out`. A transação `READ ONLY` cobre a sonda. Execução em sombra, lista de produção e DINHEIRO 1 estão [nao verificado]. `bin/sombra.sh:136` · `bin/sombra.sh:182` · `bin/sombra.sh:615` · `app/chamados/management/commands/medir_ramo_slot_celula.py:264` · `app/docs/PROMPTS.md:3570`

```python
# lista_fechadas.py — TRES-DA-MANHA-0612-0905, item 3 (app/docs/PROMPTS.md:3570).
# Entrada: tenant_command shell --schema=juliani, via bin/sombra.sh:615.
# O wrapper emite lavra_de_prod=OK antes do processo da sonda (bin/sombra.sh:164).
import io
import json
import logging
import sys
from collections import Counter
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from functools import lru_cache
from hashlib import sha256
from inspect import signature
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.db.models import F, Q
from freezegun import freeze_time

AGORA = datetime.fromisoformat("2026-12-06T09:05:00-03:00")
OPCOES = dict(agora=AGORA, apply_=False, forcar=True)
FONTES_K9 = ("exportacao", "holerite")
BLOQUEIO_K9 = "lavras_o66_bloqueadas_competencia_fechada"


class FimLeitura(Exception):
    pass


def json_estavel(valor):
    return json.dumps(valor, sort_keys=True, separators=(",", ":"))


def aceita(funcao, *args, **kwargs):
    if not callable(funcao):
        return False
    try:
        signature(funcao).bind(*args, **kwargs)
    except (TypeError, ValueError):
        return False
    return True


def consultar(funcao, *args, **kwargs):
    """Isola a falha SQL e conserva na saída só o tipo do erro."""
    tipos = set()
    saida, avisos = io.StringIO(), io.StringIO()

    def registrar(_logger, registro):
        if registro.exc_info and registro.exc_info[0] is not None:
            tipos.add(registro.exc_info[0].__name__)
        elif registro.levelno >= logging.ERROR:
            tipos.add("ErroRegistrado")

    resultado = None
    try:
        with transaction.atomic(), patch.object(logging.Logger, "callHandlers", registrar):
            with redirect_stdout(saida), redirect_stderr(avisos):
                resultado = funcao(*args, **kwargs)
    except Exception as exc:
        tipos.add(type(exc).__name__)
    if saida.getvalue() or avisos.getvalue():
        tipos.add("SaidaInterna")
    return resultado, sorted(tipos)


def observar_julgamento(julgar, cel, corpo, porta, fora, tipo_classe):
    # Observação de retorno do juiz real, como em
    # app/chamados/tests/test_cortes_f2_f9_m18.py:55.
    par = codigo_vinculo = None
    classe = "-"

    def observar(frame, evento, retorno):
        nonlocal par, codigo_vinculo, classe
        if evento != "return" or frame.f_back is None or frame.f_back.f_code is not corpo:
            return
        if frame.f_code is porta:
            par = retorno
        elif fora is not None and frame.f_code is fora and callable(retorno):
            codigo_vinculo = retorno.__code__
        elif frame.f_code is codigo_vinculo and isinstance(retorno, tipo_classe):
            classe = retorno.value

    anterior = sys.getprofile()
    sys.setprofile(observar)
    try:
        out = julgar(cel.colaborador, cel.data, **OPCOES)
    finally:
        sys.setprofile(anterior)

    if out is None:
        return "-", "-", classe, "cartorio_sem_retorno"
    if out.get(BLOQUEIO_K9):
        return cel.veredito or "sem_veredito", "K9_FECHADA", classe, None
    if par is None:
        motivo = "sem_adesao_sem_veredito_em_leitura" if out.get("nunca_bateu") else "sem_par_de_lavra"
        return "-", "-", classe, motivo

    veredito, via = par
    codigos = (out.get("cods") or {}).get(cel.data, ())
    motivo = "ADMIN" if via == "admin" else "+".join(sorted(set(codigos))) or "SEM_PROTESTO"
    return veredito or "sem_veredito", motivo, classe, None


def medir(banco, schema):
    from chamados.models import ChamadoColaborador
    from escala.models import CelulaDia
    from escala.services import leitor_celula
    from folha import export
    from ponto import janelas
    from ponto.portas import celula as porta_celula
    from ponto.services import cartorio

    def contagens():
        return {
            "CelulaDia": CelulaDia.objects.count(),
            "ata": CelulaDia.objects.filter(ata__isnull=False).exclude(ata=None).count(),
            "chamado": ChamadoColaborador.objects.count(),
        }

    janela = getattr(janelas, "janela_atual", None)
    fecha = getattr(export, "competencia_fechada_para_celula", None)
    julgar = getattr(cartorio, "julgar_celula", None)
    corpo = getattr(getattr(cartorio, "_julgar_colab_corpo", None), "__code__", None)
    porta = getattr(getattr(porta_celula, "veredito_que_a_lavra_escreve", None), "__code__", None)
    classe_tipo = getattr(leitor_celula, "ClasseVinculo", None)
    fora = getattr(getattr(leitor_celula, "_fora", None), "__code__", None) if classe_tipo else None

    tem_janela = aceita(janela, AGORA.date(), None)
    tem_fecha = aceita(fecha, 1, 11, 2026, colaborador_id=1, fontes=True)
    tem_julgar = aceita(julgar, None, AGORA.date(), **OPCOES) and corpo is not None
    arvore = "obra" if fora is not None else "base"
    print(
        f"API {arvore}: "
        f"{'ponto.janelas.janela_atual' if tem_janela else 'janela_indisponivel'} "
        f"{'folha.export.competencia_fechada_para_celula(fontes=True)' if tem_fecha else 'fechamento_indisponivel'} "
        f"{'cartorio.julgar_celula(apply_=False,forcar=True)' if tem_julgar else 'cartorio_indisponivel'} "
        f"{'porta.veredito_que_a_lavra_escreve' if porta else 'par_de_lavra_indisponivel'} "
        f"{'leitor_celula._fora' if fora else 'classe_indisponivel'}"
    )
    print(f"SONDA banco={banco} schema={schema} agora={AGORA.isoformat()}")
    antes = contagens()
    print("CONTAGENS antes=" + json_estavel(antes))

    @lru_cache(maxsize=None)
    def janela_lida(dia, empresa):
        return consultar(janela, dia, empresa)

    @lru_cache(maxsize=None)
    def fontes_lidas(empresa_id, mes, ano, colaborador_id):
        return consultar(fecha, empresa_id, mes, ano, colaborador_id=colaborador_id, fontes=True)

    candidatos = (
        CelulaDia.objects.filter(
            Q(data__lt=F("colaborador__data_admissao"))
            | Q(data__gte=F("colaborador__data_demissao"))
        )
        .select_related("colaborador__empresa")
        .defer("dna", "ata")
        .order_by("colaborador__empresa_id", "colaborador_id", "data")
    )
    fechado, pendencias = [], []
    cadastro = abertas = 0
    for cel in candidatos.iterator(chunk_size=1000):
        cadastro += 1
        col = cel.colaborador
        comp = "-"
        erros = []
        falta = None
        if not tem_janela:
            falta = "janela_indisponivel"
        else:
            janela_do_dia, erros = janela_lida(cel.data, col.empresa)
            if not erros:
                fim = janela_do_dia[1]
                comp = f"{fim.year:04d}-{fim.month:02d}"

        chave = (col.empresa_id, comp, col.pk, cel.data.isoformat())
        if not erros and falta is None:
            if not tem_fecha:
                falta = "juiz_fechamento_indisponivel"
            else:
                fontes, erros = fontes_lidas(col.empresa_id, fim.month, fim.year, col.pk)
                if not erros:
                    if not isinstance(fontes, (list, tuple)) or any(f not in FONTES_K9 for f in fontes):
                        falta = "retorno_fontes_incompativel"
                    elif fontes:
                        fechado.append((chave, cel, "+".join(sorted(set(fontes)))))
                        continue
                    else:
                        abertas += 1
                        continue
        pendencias.append((chave, falta, erros))

    n_erros = n_sem_resposta = 0
    for chave, falta, erros in sorted(pendencias):
        if erros:
            n_erros += 1
            print("ERRO", *chave, "+".join(erros))
        else:
            n_sem_resposta += 1
            print("SEM-RESPOSTA", falta, *chave)

    por_comp, erros_comp, sem_comp = Counter(), Counter(), Counter()
    universo_hash = sha256()
    for chave, cel, fonte in sorted(fechado, key=lambda item: item[0]):
        comp = chave[1]
        por_comp[comp] += 1
        universo_hash.update((" ".join(map(str, chave)) + "\n").encode("ascii"))
        if tem_julgar:
            resposta, erros = consultar(observar_julgamento, julgar, cel, corpo, porta, fora, classe_tipo)
        else:
            resposta, erros = ("-", "-", "-", "cartorio_indisponivel"), []

        if erros:
            n_erros += 1
            erros_comp[comp] += 1
            print("CEL", *chave, "-", "ERRO", "-", fonte)
            print("ERRO", *chave, "+".join(erros))
            continue
        veredito, motivo, classe, falta = resposta
        print("CEL", *chave, veredito, motivo if falta is None else "SEM_RESPOSTA", classe, fonte)
        if falta is not None:
            n_sem_resposta += 1
            sem_comp[comp] += 1
            print("SEM-RESPOSTA", falta, *chave)

    for comp in sorted(por_comp):
        ano, mes = map(int, comp.split("-"))
        print("JSONDUMP " + json_estavel({
            "banco": banco, "schema": schema, "ano": ano, "mes": mes,
            "universo": por_comp[comp], "erros": erros_comp[comp],
            "sem_resposta": sem_comp[comp],
        }))
    depois = contagens()
    print("CONTAGENS depois=" + json_estavel(depois))
    if antes != depois:
        raise RuntimeError("contagens divergentes")
    print(
        f"COBERTURA cadastro={cadastro} abertas={abertas} "
        f"fechamento_indeterminado={len(pendencias)} erros={n_erros} "
        f"sem_resposta={n_sem_resposta} universo_sha256={universo_hash.hexdigest()}"
    )
    print(f"TOTAL universo={len(fechado)} por_comp={json_estavel(dict(por_comp))}")


try:
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema, settings.SETTINGS_MODULE) != ("sombra", "juliani", "config.settings.sombra"):
            raise RuntimeError("alvo da sonda divergente")
        with freeze_time(AGORA):
            medir(banco, schema)
        raise FimLeitura
except FimLeitura:
    print("FIM-DA-SONDA")
except Exception as exc:
    print("ERRO SONDA", type(exc).__name__)
    raise SystemExit(1) from None
```

## 06/12 09:29 · sessao 8524b79a77c1 · UI-RESCISAO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO, mutantes e suite | onde: app/ponto/services/espelho.py:1336

### Hunks

- O espelho repassa à folha `lavratura_parcial` e o dia civil recebido do cartão. As horas previstas e o saldo chegam ao PDF pelo resumo do espelho. O caminho visual conserva a distinção entre dia civil e teto de exibição. app/ponto/services/espelho.py:1305, app/ponto/services/espelho.py:1336.
- A posição e a prévia da rescisão recebem os totais publicados pelo espelho. O PDF mostra `Faltas decididas` e `Abonos` com os dias e as horas disponíveis. A falta de publicação omite o contador. O selo da main e a chamada que ele verifica para o cartão comum foram preservados. app/folha/services/rescisao.py:104, app/relatorios/pdf_espelho.py:217, app/relatorios/pdf_espelho.py:237, app/relatorios/pdf_espelho.py:454, app/relatorios/tests/test_falta_um_significado.py:163.

### RED e mutantes

| Caso | RED na base `e97c187b4` | Mutante |
|---|---|---|
| Competência pedida na rescisão | O ensaio local retornou 73 h da competência em vez de 7,25 h da janela. | Remover `lavratura_parcial=lavratura_parcial` no espelho reproduziu `73 != 7.25`. Remover `hoje` no mesmo repasse fez o conversor ser chamado mesmo com a data injetada. app/relatorios/tests/test_lavratura_parcial.py:73, app/ponto/services/espelho.py:1336. |
| Horas e fonte da posição e da prévia | A base não aciona a lavratura parcial. O RED esperado é faltar a publicação do recorte efetivo ou o rótulo `sem lavratura` quando há fechamento sem linha diária. | Remover `lavratura_parcial` no espelho. app/folha/tests/test_rescisao.py:215, app/folha/tests/test_rescisao.py:233, app/folha/tests/test_rescisao.py:248, app/folha/tests/test_rescisao.py:668. Execução com banco [nao verificado]. |
| Falta decidida, furo e abono | A base não imprime `0 dia(s) Faltas decididas` com `1 dia(s) / 2,00 h Abonos`, nem imprime a falta decidida de 3,50 h separada do furo. | Remover o repasse de `lavratura_parcial` ou restaurar a leitura dos contadores do motor no PDF. app/folha/tests/test_rescisao.py:287, app/folha/tests/test_rescisao.py:322, app/relatorios/pdf_espelho.py:454. Execução com banco [nao verificado]. |
| Ausências sem publicação | A base entrega valores numéricos no resumo quando a folha fica silenciosa. O teste exige `None` nos quatro campos e ausência dos rótulos. | Restaurar os zeros iniciais do resumo da rescisão. app/folha/tests/test_rescisao.py:353, app/relatorios/pdf_espelho.py:217. Execução com banco [nao verificado]. |
| Dia civil na posição, no avulso e no lote por período livre | O RED esperado é a segunda conversão na posição e no avulso, e uma conversão extra por emissão no lote. O teste do lote atravessa a meia-noite com dois colaboradores. | Remover `hoje` no repasse espelho → folha. app/folha/tests/test_rescisao.py:407, app/folha/tests/test_rescisao.py:549, app/folha/tests/test_rescisao.py:563, app/relatorios/cartao_pela_celula.py:318. Execução com banco [nao verificado]. |
| PDF volta a chamar a folha diretamente | O selo da main já passa na base. | Reintroduzir `_folha_manda(` no coletor do PDF. O selo rejeitou o mutante em memória. app/relatorios/tests/test_falta_um_significado.py:163. |

Passaram 17 casos locais sem banco e os seis de lavratura parcial com dublês de dependências. No C11, 31 casos passaram e dois ficaram bloqueados pelo import de `django.template`. A certificação da suíte e do RED-CERTO fica com Code e opus. app/ponto/tests/test_razao_sobra_porta_pdf.py:174, app/relatorios/tests/test_lavratura_parcial.py:11, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:717, app/docs/LEIS.md:147.

### `--only` para a sessão

Recorte focal e apps dependentes, conforme bin/suite.sh:223 e bin/regua.sh:23.

```sh
--only "folha.tests.test_rescisao folha.tests.test_rescisao_periodo relatorios.tests.test_lavratura_parcial relatorios.tests.test_falta_um_significado relatorios.tests.test_ramo2_c15_pdf relatorios.tests.test_cartao_pela_celula relatorios.tests.test_fonte_dos_totais_tem_leitor relatorios.tests.test_selo_job_lote_espelho ponto.tests.test_razao_sobra_c11_sem_banco ponto.tests.test_razao_sobra_porta_pdf ponto.tests.test_razao_sobra_leitores core.tests.test_espelho_tela_le_a_folha core.tests.test_smoke_clique_rescisao"
--only "api chamados colaboradores core escala folha inteligencia ponto relatorios"
```

```text
MSG:
UI-RESCISAO c2z9 — publicar o recorte e o dia civil pelo espelho

LEI-AKITA: origem=app/ponto/services/espelho.py:1336, testemunha=app/relatorios/cartao_pela_celula.py:332 e app/ponto/services/dia_pago.py:798, RED=app/relatorios/tests/test_lavratura_parcial.py:73 e app/folha/tests/test_rescisao.py:353 e app/folha/tests/test_rescisao.py:560 e app/folha/tests/test_rescisao.py:588, quem-mais-le=app/folha/services/rescisao.py:104 e app/relatorios/pdf_espelho.py:237 e app/ponto/views.py:162, juizes novos=0, padrao=fonte unica
```

## 06/12 09:24 · sessao bf1376166bed · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

Cura c81 implementada na cópia. O T4.2 distingue CURA de DP e é consultado por K9, pela dispensa O66 e pelo supra-juiz. K9 preserva a lavra fechada nas duas classes, inclusive com batida no dia. Em aberta, DP segue sem dispensa O66. A recomposição preserva a RAZAO-DA-SOBRA. [Código do T4.2](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/escala/services/leitor_celula.py:38) · [Recomposição e censo](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:4)

**RED e testes.** A base deu `FAILED (failures=18)` na matriz. A rodada local em memória deu `Ran 71 tests` / `OK`. Os três mutantes pedidos falharam por asserção e foram revertidos. [Matriz RED](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:11) · [Vereditos](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:42) [nao verificado]

- **A** devolveu a K9 o predicado próprio de data, estado e batida. A lavra DP fechada perdeu a proteção. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:399)
- **B** fez a dispensa ignorar a classe DP. O caso com batida distante virou `concorde`. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:272)
- **C** fez o supra ler D diretamente. E1 calou para o ativo com demissão cadastrada. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:299)

**Pouso bloqueado.** A rodada com `config.settings.ci` parou no import de `django.core`, antes de executar `test_o66_cartorio_desligado`. DINHEIRO 1 e a lista de células fechadas de produção candidatas a `furo → concorde` estão **[nao verificado]**. [Bloqueios](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:66) · [Selo LEI-AKITA](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/msg_c81.txt:1) [nao verificado]

_10903 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
