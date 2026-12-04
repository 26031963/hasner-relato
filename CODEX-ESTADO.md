# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 05:18** · publicado em **04/12/2026 05:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 05:18 · sessao 2f65fc582f62 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: aguardar o pouso de DIA-DA-BATIDA-JUIZ-UNICO e reconferir o diff | onde: app/docs/RELATO.md:451

**Dossiê EXPIRACAO-DA-ABERTA-COPIA-ANTIGA** · HEAD `282e28a7886b6bd7d4f90c03886a9738d5ac7dd1` · MÃO ÚNICA pelo toque em `ponto/`. A inspeção usou `git grep -w` e AST dos 3.683 Python de `app/`, com resolução de apelidos de importação. Os casos de prazo foram conferidos em memória com as funções do HEAD e dublês de ORM. Impacto na frota [nao verificado]. `app/docs/BACKLOG.md:1216` · `CLAUDE.md:157` · `app/ponto/selecao_periodo.py:256` · `app/ponto/turnos.py:2013`

**(a) Mapa e mudança de valor**

- A cópia existe. Para cada colaborador, `turnos_em_turno_stored` devolve o registro aberto mais recente **entre os que passam** por dois limites: entrada real + jornada + margem e fim previsto gravado + margem, quando existe. O juiz usa um limite único: fim previsto pela escala na `data_turno` + margem. Ambos aceitam o instante exato do limite. `app/ponto/selecao_periodo.py:270` · `app/ponto/selecao_periodo.py:281` · `app/ponto/turnos.py:2019` · `app/ponto/turnos.py:2029`
- Único caminho de produção: `colabs_em_turno_stored` → `dashboard_dados` → campo JSON `em_turno`. A chamada JavaScript encontrada usa `feed_html`. O dashboard inicial e a lista de turnos abertos do próprio endpoint já consultam `turno_aberto_de`. Os crons de ausência e alertas têm chamadas próprias. `app/ponto/selecao_periodo.py:251` · `app/core/urls.py:19` · `app/core/views.py:206` · `app/core/views.py:1167` · `app/core/views.py:1184` · `app/core/views.py:1212` · `app/templates/core/dashboard2.html:171` · `app/config/crons.py:362` · `app/ponto/management/commands/detectar_ausencias.py:313`
- Ao delegar a expiração com os mesmos registros candidatos, o contador pode **subir** se o teto pela entrada ou o fim gravado vencer antes do juiz, e **cair** se o fim gravado estiver mais tarde ou nulo e o juiz já tiver vencido. Trocar a fonte para batidas também mudaria casos de entrada ainda sem materialização e saída já batida com registro ainda aberto. `app/ponto/selecao_periodo.py:270` · `app/ponto/selecao_periodo.py:287` · `app/ponto/turnos.py:2023` · `app/core/tests/test_dash_em_turno_pelo_juiz.py:80`

**(b) Censo de regras e leitores**

- **Expiração.** Um corpo de autoridade, `expiracao_da_aberta`, e dois leitores diretos, `turno_aberto_vivo` e `_dia_encerrado_motivo_puro`. `turno_aberto_vivo` também chega ao juiz público pelo pareamento de `_turno_aberto_puro`. Uma cópia de expiração em produção, com dois limites, em `turnos_em_turno_stored`. `app/ponto/turnos.py:2023` · `app/ponto/turnos.py:2043` · `app/ponto/turnos.py:2132` · `app/ponto/turnos.py:2315` · `app/ponto/selecao_periodo.py:288`
- **Janela, 8 chamadas de produção.** Expiração e núcleo (`app/ponto/turnos.py:2040`, `app/ponto/nucleo.py:37`), TV e painel operacional (`app/core/views.py:827`, `app/core/services/painel_op.py:189`), triagem e ausência (`app/ponto/services/triagem_batida.py:421`, `app/ponto/management/commands/detectar_ausencias.py:313`), lembretes e alertas avançados (`app/ponto/management/commands/processar_alertas_turno.py:109`, `app/ponto/management/commands/processar_alertas_avancados.py:71`).
- **Escrita do fim previsto.** `recompute_turnos` grava `dt_fim_previsto` pela janela oficial. Leitores executáveis do campo: seleção gravada, cron de lembretes e `verificar_nucleo`. O prazo em si é calculado na leitura. `app/core/portas.py:118` · `app/ponto/nucleo.py:31` · `app/ponto/nucleo.py:55` · `app/ponto/selecao_periodo.py:290` · `app/ponto/management/commands/processar_alertas_turno.py:100` · `app/ponto/management/commands/verificar_nucleo.py:28` · `app/ponto/models.py:1211`
- **Composição inline da janela.** `janela_turno_de` tem a composição repetida nos ramos com e sem `ec`. Fora dela, `etiquetas_pela_celula` recompõe as duas pontas para o flip. O motor recompõe marcos para pontualidade, com âncora pela batida em `_julgar_pontualidade` e pelo dia da jornada em `_prev`. O calculador também compõe as pontas de pontualidade com `marco_no_dia` e `_cruza`. `app/ponto/selecao_periodo.py:144` · `app/ponto/selecao_periodo.py:164` · `app/ponto/services/flip_auto.py:223` · `app/ponto/motor_calculo_v2.py:2291` · `app/ponto/motor_calculo_v2.py:2387` · `app/ponto/motor_calculo_v2.py:3243` · `app/ponto/calculador/alimentacao.py:290`
- **Composições vizinhas.** `marcos_turno` encadeia todos os marcos e alimenta `fim_turno`. Lâmpadas, vencimento de marco e HE compõem instantes para seus próprios contratos. `previsto_agora_por_hora` compara horas puras. `turno_previsto_em` consta como removido pela L-111. `app/escala/servico_jornada.py:69` · `app/escala/servico_jornada.py:97` · `app/ponto/management/commands/gerar_celulas.py:55` · `app/ponto/marcos.py:101` · `app/ponto/janela_he.py:41` · `app/ponto/selecao_periodo.py:173` · `app/ponto/selecao_periodo.py:209`
- **Somas vizinhas.** Jornada prevista + 4 h delimita pareamento, inclusive resgate de saída e pausa sem volta. Previsto + 240 min também marca turno longo. Fim + 30 min muda rótulo na TV e no painel, fim + 2 h procura batida de cobertura, e fim + 2 tetos recorta o vigia. A triagem usa tolerância de bloqueio, o flip usa `teto` em minutos e os dois crons de alerta leem os juízes de lembrete e de escalada. `app/ponto/turnos.py:66` · `app/ponto/turnos.py:230` · `app/ponto/turnos.py:731` · `app/ponto/turnos.py:768` · `app/ponto/turnos.py:1086` · `app/ponto/turnos.py:1177` · `app/ponto/turnos.py:1434` · `app/core/views.py:831` · `app/core/services/painel_op.py:190` · `app/ponto/services/cobertura.py:212` · `app/ponto/services/cobertura.py:301` · `app/ponto/services/vigia_de_hora.py:61` · `app/ponto/services/triagem_batida.py:429` · `app/ponto/services/flip_auto.py:225` · `app/ponto/management/commands/processar_alertas_turno.py:118` · `app/ponto/management/commands/processar_alertas_avancados.py:72`

**(c) Leis herdadas**

- LEI-AKITA 1/2 manda curar na origem e fazer a testemunha ler. L-020 rege DNA da célula, L-073 rege teto por instante ou fato encerrado, L-110 dá o gabarito pela regra e L-011 exige corte para registrar juiz novo. `core/juizes.py` registra `turno_aberto_de`, marcos do dia, cruzamento e dia encerrado. A autoridade do **instante de expiração** está no corpo de ORFAS #6, sem entrada própria na tabela. `CLAUDE.md:11` · `app/docs/LEIS.md:69` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:100` · `app/docs/LEIS.md:136` · `app/core/juizes.py:215` · `app/core/juizes.py:243` · `app/ponto/turnos.py:2029`
- CORTES fixa fato encerrado em `CHAMADO-X-JUIZ-CORRIGIDO`, cálculo do motor por **par** em `JUIZ-CALCULAR-PERIODO-NASCE`, vínculo do dia pela juíza e `TurnoMaterializado` para **horas desde a entrada** em QUATRO-PRAZOS. O último corte rege a escada de alertas. `app/docs/CORTES.md:62` · `app/docs/CORTES.md:63` · `app/docs/CORTES.md:433` · `app/docs/CORTES.md:434` · `app/core/juizes.py:250`
- ORFAS #6 usa o mesmo prazo no turno vivo e no motivo do dia. No consumidor, só a barreira de relógio adia o evento sem consumir tentativa. Aberta sem prazo ou dia sem previsto deixa a pergunta viva. O contrato posterior **ORFAS-FOLHA-E-ALARME** trata de impacto por empresa no TXT 11 em sombra, publicação do vigia e 17 casos sem porta na RAIZ. Para a exportada vale a L-092, Pauta DP para a diferença. `app/chamados/reconciliador.py:1211` · `app/chamados/reconciliador.py:1235` · `app/docs/PROMPTS.md:3141` · `app/docs/PROMPTS.md:3194` · `app/docs/PROMPTS.md:1595` · `app/docs/LEIS.md:125`

**(d) Contrato de entrada**

- Recorte da obra: `TurnoMaterializado` aberto, chave de saída `colaborador_id`, `data_turno` como dia de início, entrada obrigatória no leitor e filtro opcional de IDs. Sem filtro, consulta o estoque aberto todo, sem recorte de data ou situação do colaborador. A jornada legada vem de `ativa=True`; se houver duplicidade, o `setdefault` com ordem crescente conserva o primeiro vínculo, apesar do comentário. Jornada em minutos, margem em horas, instantes com fuso. `app/docs/BACKLOG.md:1216` · `app/ponto/models.py:1216` · `app/ponto/selecao_periodo.py:269` · `app/ponto/selecao_periodo.py:278` · `app/ponto/selecao_periodo.py:284`
- O núcleo grava geometria vinda de `turnos_do_colab`, com retratadas excluídas. `batidas_apuraveis` também exclui retratadas, inclui pendentes de DP e admite limites inclusivos opcionais. A consulta ao vivo carrega hoje e os dois dias civis anteriores e usa a escala vigente em hoje; no turno gravado, o contrato do fim consulta a escala na `data_turno`. Para identificar o vínculo do dia, a célula pode nomear a geradora; sem célula, vale a vigência. `app/ponto/nucleo.py:31` · `app/ponto/nucleo.py:47` · `app/ponto/turnos.py:1868` · `app/ponto/turnos.py:2252` · `app/ponto/turnos.py:2941` · `app/escala/alimentacao.py:273`
- `expiracao_da_aberta` recebe o tipo de escala e compõe a janela pelo template vivo, sem `ec`. O fechamento do dia pode exigir também o fim congelado via `ec`. Banco UTC, apresentação UTC−3 (`America/Sao_Paulo`), comparação por instante. `app/ponto/turnos.py:2037` · `app/ponto/turnos.py:2071` · `app/ponto/turnos.py:2135` · `CLAUDE.md:122` · `app/config/settings/base.py:94`

**(e) Matriz de REDs descritos** · Horários locais. Cada linha fixa um colaborador e um registro aberto com entrada. `app/ponto/selecao_periodo.py:270` · `CLAUDE.md:122`

| RED | Gravado hoje → resposta pela autoridade |
|---|---|
| Dentro e na borda. Entrada 09:00, fim 17:00 em ambas as fontes, observar 20:00 e 21:00. | Conta → conta nos dois instantes. `app/ponto/selecao_periodo.py:288` · `app/ponto/turnos.py:2024` |
| Vencida. Mesmo caso, 21:00:01. | Fora → fora. `app/ponto/selecao_periodo.py:290` · `app/ponto/turnos.py:2024` |
| Vencida só pela entrada. Entrada 08:00, jornada 480 min, fim 17:00, agora 20:30. | Fora desde depois de 20:00 → conta até 21:00. `app/ponto/selecao_periodo.py:287` · `app/ponto/turnos.py:2043` |
| Vencida só pelo fim gravado. Entrada 09:00, fim gravado 16:00, fim do juiz 17:00, agora 20:30. | Fora → conta. `app/ponto/selecao_periodo.py:290` · `app/ponto/turnos.py:2040` |
| Vencida só pelo juiz. Entrada 10:00, fim gravado 18:00 ou nulo, fim do juiz 17:00, agora 21:30. | Conta → fora. `app/ponto/selecao_periodo.py:287` · `app/ponto/turnos.py:2024` |
| Noturno 19:00 D a 07:00 D+1, jornada 720 min. | Às 11:00 D+1 conta → conta. Às 11:00:01 sai em ambos. `app/ponto/selecao_periodo.py:145` · `app/ponto/tests/test_colabs_em_turno_stored.py:24` · `app/chamados/tests/test_orfas_pelo_evento.py:412` |
| Sem escala ou fim, sem célula e sem vínculo. Entrada D 08:00, fim nulo, agora D+1 13:00. | Fora após 28 h → aberta segue viva enquanto candidata, `expira=None`. Sem célula, **com** vínculo vigente e fim, aplica-se o prazo normal. `app/ponto/selecao_periodo.py:269` · `app/ponto/turnos.py:2023` · `app/ponto/turnos.py:2037` · `app/escala/alimentacao.py:289` |
| Guarda estrutural. Mutante copia `janela_turno_de` inline com aritmética idêntica, inclusive sob apelidos. | O teste AST deve falhar mesmo com resultado numérico igual. O selo atual morde troca de prazo; os regex atuais cobrem última batida e comparação `hi`/`hf`. `app/docs/BACKLOG.md:1216` · `app/chamados/tests/test_orfas_pelo_evento.py:428` · `app/core/juizes.py:1471` |

**(f) Padrão.** `padrao=fonte unica` (*Single Source of Truth*), `juizes novos=0`. `app/docs/GLOSSARIO.md:11` · `app/docs/LEIS.md:144` · `app/ponto/turnos.py:2032`

**(g) Arquivos × obras em voo**

- Recorte para construção: leitor em `app/ponto/selecao_periodo.py`, RED do leitor em `app/ponto/tests/test_colabs_em_turno_stored.py`, guarda AST de turno/marcos e revisão da exceção de `ativa=True` se o trecho sair. Na conferência de `git worktree list` e dos diffs das quatro obras, esses caminhos estavam livres. `app/docs/BACKLOG.md:1216` · `app/ponto/tests/test_colabs_em_turno_stored.py:46` · `app/ponto/tests/test_contract_juiz_turno.py:37` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:244` · `app/docs/RELATO.md:553`
- **DIA-DA-BATIDA** `…-035615` cruza `app/ponto/turnos.py` e `app/ponto/nucleo.py`, que fornecem a autoridade e o gravado. **E4B** `…-035507`, **SMOKE** `…-224732` e **E4C** `…-225433` ficaram sem interseção nos caminhos conferidos. `app/docs/RELATO.md:451` · `app/docs/RELATO.md:539` · `app/docs/RELATO.md:543` · `app/docs/RELATO.md:550` · `app/docs/RELATO.md:551`
- O pouso de ORFAS #6 consta no HEAD. A nota das 04:01 também diz “EXPIRACAO por ORFAS”; se ali designa a obra posterior ORFAS-FOLHA-E-ALARME, [nao verificado]. A espera nominal por DIA-DA-BATIDA está explícita. `app/docs/BACKLOG.md:811` · `app/docs/RELATO.md:8459` · `app/docs/RELATO.md:526` · `app/docs/RELATO.md:451`

**(h) Perguntas de lei — 0.** A fila delimita a cura sobre o gravado, ORFAS #6 já responde a expiração inclusive sem fim, e o vínculo do dia tem juíza. A escolha de como alimentar o juiz e escrever a guarda AST é técnica. A abertura do construtor segue a dependência acima. `app/docs/BACKLOG.md:1216` · `app/ponto/turnos.py:2029` · `app/docs/CORTES.md:433` · `CLAUDE.md:183` · `.claude/skills/fila-e-dossie/SKILL.md:35`

## 04/12 05:11 · sessao 92ade263e4dc · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

**C2 aplicado na cópia. Veredito dos quatro módulos [nao verificado].** O `manage.py test` recebeu apenas o recorte pedido e saiu com `rc=1` ao importar `django.core`, antes de carregar os testes. A compilação em memória e o `git diff --check` passaram. [manage.py](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/manage.py:11) · [Veredito](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/r.md:39) [nao verificado]

O [ponto/r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/r.md:1) classifica os oito tracebacks. Corrigi as cinco fixtures com `FieldError`, ajustei os casos de batida tardia e recusa do gate e fiz a decisão de ausência parcial publicar estado e período no mesmo `save`. Os oito métodos foram adicionados no C1. A porta que fechou a cobrança prematuramente no RED 4 daquela execução permanece [nao verificado]. [Autópsia](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/r.md:5) · [Escritor da ausência](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/services/ausencia.py:1083)

O relatório descreve os mutantes e a asserção esperada para cada caso. Eles incluem restaurar a publicação da aprovação antes do período, remover a entrega do CSF ou suas guardas e retirar `intervalo_pendente` do fechador por evento. A execução dos mutantes permanece [nao verificado]. [Matriz RED-CERTO](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/r.md:18)

## 04/12 05:10 · sessao 9309e3d82d19 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: executar GREEN e MUT_SEM_KILL na pista3 e registrar o commit c7 | onde: app/core/tests/test_smoke_feriado_chromium_encerramento.py:23

OBRA: SMOKE-CHROMIUM-ENCERRA-0

- As duas chamadas do driver com o dublê agora passam pelo mesmo `subprocess.run` com limite de **60 s por execução**. O teste sem URL de recarga exige o JSON publicado e, em seguida, a saída real do filho por `SIGTERM`. O diff ficou restrito ao teste e acrescentou zero `try`, `except` ou `catch`. [app/core/tests/test_smoke_feriado_chromium_encerramento.py:15](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:15) [app/core/tests/test_smoke_feriado_chromium_encerramento.py:133](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:133) [nao verificado]
- **MUT_SEM_KILL** troca `eventos.once('fim', () => navegador.kill());` por `eventos.once('fim', () => {});`. O veredito sai, mas o filho continua aguardando no pipe. O RED esperado no teste focal é `TimeoutExpired` ao atingir **60 s**. Com um subprocesso Python controlado, o teste passou com `SIGTERM` e deu o erro esperado em **60,065 s** com o filho ativo. O ambiente não tem `node`, então o GREEN e o RED com o driver real seguem pendentes. [app/core/tests/smoke_feriado_chromium.js:37](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:37) [app/core/tests/chromium_cdp_de_teste.py:91](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/chromium_cdp_de_teste.py:91) [app/core/tests/test_smoke_feriado_chromium_encerramento.py:23](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:23) [nao verificado]
- O commit c7 ficou pendente porque seus metadados Git ficam fora das raízes graváveis. Primeira linha proposta `SMOKE-CHROMIUM-ENCERRA-0 c7: limita a espera pela saída do dublê`. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:37, testemunha=app/core/tests/test_smoke_feriado_chromium_encerramento.py:133, RED=TimeoutExpired em 60 s com MUT_SEM_KILL [nao verificado], quem-mais-le=Code e Opus verificador, juizes novos=0, padrao=escritor unico.

## 04/12 04:49 · sessao 48f162f9db4e · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os selos com Django e repetir o isolamento de HE em PostgreSQL | onde: app/ponto/tests/test_atomicidade_porta_he.py:107

**F841.** A F4k passava o `timestamp` ao fechamento. A base `2882df2e0` passava `dia_do_evento` nos dois ramos. O merge deixou a variável sem uso ao mover a escolha da data para dentro do helper. Restaurei o repasse nos dois ramos. O leitor é `recalcular_por_evento`, que recebe `quando` e a união do dia informado com os dias julgados por `dias_do_salvamento`. (`ec20533bf:app/ponto/registro_batida.py:176,182`; `2882df2e0:app/ponto/registro_batida.py:177,183`; `ca750418f:app/ponto/registro_batida.py:167,217`; `app/ponto/registro_batida.py:179,186,212–219`)

**HE.** O diff da obra troca a primeira trava do colaborador para `select_for_update(no_key=True)`. A decisão humana e a ponta pequena passam por essa trava. O teste substitui o recálculo por um mock, e o caminho da corrida até a espera de 5 s passa pela porta de HE e pela trava do colaborador. O observador original só procurava `FOR UPDATE`, então deixava passar `FOR NO KEY UPDATE`. Corrigi o observador para reconhecer as duas formas e preservei a espera, as asserções de ordem e a verificação da decisão gravada. (`app/chamados/models.py:3123`, `app/ponto/portas/he.py:151–167,214–215,371–372`, `app/ponto/tests/test_atomicidade_porta_he.py:117–151`)

| Execução | RC e últimas linhas |
|---|---|
| Ruff nos arquivos tocados e no `app/`, com o `ruff.toml` da cópia | `0` · `All checks passed!` em ambas. Usei o Ruff local `0.17.4`. A versão fixada `0.16.4` ficou [nao verificado]. (`app/ruff.toml:4`, `app/requirements.txt:34`) |
| `test_e5_evento_mantem_o_gravado` | Direta `1` · `No module named 'django.test'` · `FAILED (errors=1)`. Com as fixtures em memória do selo e `unittest.TestCase` no lugar de `SimpleTestCase`, `0` · `Ran 6 tests` · `OK`. (`app/ponto/tests/test_e5_evento_mantem_o_gravado.py:35`, `app/ponto/tests/test_juiz_unico_eventos.py:117`) |
| Selo `test_juiz_unico_eventos` | Completo `1` · `Ran 31 tests` · `FAILED (errors=1)` por falta de `django.db`. Os outros 30 casos rodaram juntos com `0` · `Ran 30 tests` · `OK`. (`app/ponto/tests/test_juiz_unico_eventos.py:389`) |
| HE isolado, cópia antes da cura | Rodadas **1 / 2 / 3** com RC **1 / 1 / 1** · `No module named 'django.contrib'` · `FAILED (errors=1)`. (`app/ponto/tests/test_atomicidade_porta_he.py:23`) |
| HE isolado, base `2882df2e0` por `git archive` | Rodadas **1 / 2 / 3** com RC **1 / 1 / 1** · mesmo erro de importação. (`2882df2e0:app/ponto/tests/test_atomicidade_porta_he.py:23`) |
| `test_atomicidade_porta_he` após a cura | `1` · `No module named 'django.contrib'` · `FAILED (errors=1)`. A corrida em PostgreSQL segue [nao verificado]. (`app/ponto/tests/test_atomicidade_porta_he.py:23,107,140`) |

**RED e mutantes.** Trocar `dia_do_evento` por `timestamp` nas duas chamadas restaurou o F841 no Ruff (`rc=1`) e fez o caso manual do E5 falhar em memória (`rc=1`). Os dois mutantes herdados da união também falharam por asserção (`rc=1` cada): excluir o dia informado perdeu outubro, e excluir os dias julgados perdeu novembro. (`app/ponto/registro_batida.py:167,179,186,218`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:115`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:124–127`, `app/ponto/tests/test_juiz_unico_eventos.py:710`)

Na sonda sem banco, o observador original sinalizou com `FOR UPDATE` da base e perdeu `FOR NO KEY UPDATE` da cópia. O observador corrigido passou os quatro casos (`rc=0`). Remover só o reconhecimento de `FOR NO KEY UPDATE` reproduziu a perda do sinal (`rc=1`). As seis tentativas pararam antes da corrida, então a classificação como flake permanece [nao verificado]. (`2882df2e0:app/chamados/models.py:3123`, `app/chamados/models.py:3123`, `app/ponto/tests/test_atomicidade_porta_he.py:117–122,140`)

## 04/12 04:09 · sessao bacc2fede8f5 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Implementei a cura e os selos 1–8 na cópia. O consumidor entrega o CSF lavrado à retratação canônica, com as guardas de conversa, reescrita e competência entregue. O [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/r.md:1) registra os alvos do RED e a linha `LEI-AKITA` para integração. As alterações ficaram no diretório de trabalho, conforme a proibição de commit. [Consumidor](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/chamados/reconciliador.py:1584) · [Unidade de retratação](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/chamados/reconciliador.py:558) [nao verificado]

**Bloqueio da suíte.** As tentativas na base e na cura pararam no import de `django.core`, antes das fixtures. A compilação dos 11 arquivos Python e o `git diff --check` passaram. As falhas ORM do RED, os resultados dos módulos vizinhos e o aceite em produção seguem **[nao verificado]**. [Import de entrada](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/manage.py:11) · [Registro da verificação](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/r.md:17) [nao verificado]

- **CSF.** Em memória, retirar a entrega derrubou a asserção `resolvido`. Aceitar protesto desconhecido, ignorar marco pendente ou ignorar conversa sem veredito derrubou a asserção de chamado vivo. [Selos do 36424](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/tests/test_o_outbox_celula.py:860)
- **Reescrita e decisão administrativa.** Omitir a emissão de cada porta ou voltar a oferecer o fecho antes da lavra derrubou as checagens estruturais. Retirar a folga reescrita da consulta derrubou `resolvido` em memória. [Reescrita](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/chamados/tests/test_e2_celula_regenerada_reavalia.py:271) · [Decisão administrativa](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/tests/test_veredito_celula.py:160)
- **Lastro e nascimento.** Em memória, restaurar o filtro de `batida_ausente` derrubou o fecho do intervalo. Tratar dispensa como batida, aceitar um único marco, casar só pela hora ou anotar sucesso após recusa derrubou os respectivos controles. Voltar ao receiver da base derrubou a entrega no nascimento. Remover o retorno da deduplicação ou o veto de turno de cada porta derrubou as checagens estruturais. [Lastro](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:355) · [Nascimento e veto](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-035507/app/ponto/tests/test_o_outbox_celula.py:402)

## 04/12 04:06 · sessao 9cc147944833 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Integrei o candidato nos arquivos da cópia e resolvi os três conflitos. O fechamento recebe o dia informado pelo chamador junto dos dias julgados, e a carga histórica respeita o corte inclusivo. O [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:10) registra a resolução por arquivo e as mudanças nos selos.

A proibição de `git merge` e `git commit` manteve o `HEAD` em `2882df2e00b71ef3032bbb9100f0b82110282175`. A árvore integrada, calculada em memória, tem hash `baf7d644df9639079b83dd81f7340f5a4a46569b`. [r.md:7](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:7)

**Validação local** — 202 testes passaram nos recortes sem banco, incluindo E5 e a catraca. A suíte padrão parou na importação de `django.core`. Outbox, PostgreSQL, impacto e p95 ficam **[nao verificado]**. [r.md:24](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:24) [nao verificado]

**RED observado** — retirar o corte da reapresentação fechou o turno um segundo antes da saída. Retirar o dia informado deixou só novembro no recálculo. Retirar os dias julgados deixou só outubro. Os três mutantes falharam por asserção. [r.md:33](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:33)

## 04/12 04:05 · sessao 0f2da3015d27 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: apos o pouso de DIA-DA-BATIDA-JUIZ-UNICO, abrir o construtor com RED D1–D3 | onde: app/docs/RELATO.md:460

**SAIDA-NOTURNA-NO-DIA-CERTO · dossiê antes do construtor · MÃO ÚNICA** — `CLAUDE.md:155–164`, `.claude/skills/fila-e-dossie/SKILL.md:32–35`

- **D1 — Emissor.** Reutilizar a célula já lida por `abrir/_nascer`, derivar o dia civil do marco por `_abs_marcos` e gravar o texto na emissão. Reemitir pendentes elegíveis pelo mesmo formador, inclusive em D3. O corte posterior escolheu A, sem elevar o teto de consultas. `app/docs/RELATO.md:5856`, `app/docs/RELATO.md:5772`, `app/docs/PROMPTS.md:2178`
- **D2 — Lâmpada do próprio marco.** `fato_ocupado` sai de `VIAS_DE_IDENTIDADE`. A recusa só ganha essa via se `fato_do_marco_no_espelho(p) is True`. Colisão com o marco cobrado apagado deixa pendência com motivo. `app/docs/RELATO.md:5856`, `app/chamados/services/materializacao.py:1802–1826`
- **D3 — Reabertura corretiva.** A relavra consulta a lâmpada diretamente sob trava e chama `reabrir_para_correcao` no mesmo `atomic`. A validação legada já encerra no primeiro degrau do C6. O corte posterior escolheu a consulta na porta de desfazer. `app/docs/PROMPTS.md:2178`, `app/docs/RELATO.md:5772`, `app/chamados/juizes.py:1514–1519`

### A · Defeito na cópia

- **Os dois defeitos persistem.** O molde de `orfao_14h` diz “saída no dia {data}” e o emissor interpola `data_evento` do turno. `_carimbar_recusa` testa carimbo ausente e código `COLISAO`, então chama `carimbar_identidade` sem ler a lâmpada. O juiz que faltou chamar reconhece `orfao_14h` como `S/hf` e lê `hora`, `tipo` e `acesa` no DNA/ata. `app/chamados/catalogo/perguntas.py:49`, `app/chamados/services/disputa_emissao.py:1217–1228`, `app/chamados/services/materializacao.py:1808–1822`, `app/chamados/models.py:2960`, `app/chamados/juizes.py:979–1028`
- **C6 e efeito na tela.** Validação vigente encerra no degrau 0. A resposta pode decidir antes do degrau 2. Quando alcançado, o degrau 2 encerra pela identidade antes da lâmpada. O juiz de lastro também absolve por identidade, e o explicador pode devolver “Nada a fazer”. A versão D2 registrada em outra árvore segue ausente deste código. `app/chamados/juizes.py:737–750`, `app/chamados/juizes.py:1514–1565`, `app/chamados/services/explicador.py:122–134`, `app/docs/RELATO.md:5827`
- **Dado raspado.** #51467, col999, chamado #35697, turno de 28/10/2026, texto com 28/10, resposta 19:00, colisão com entrada 18:55 e saída apagada. #56641 tinha resposta 19:00 para escala 19:00–07:00 e estava sem materialização na sonda. Desfecho atual, estado das disputas, competência e reprodução literal pelo caminho atual [nao verificado]. `app/docs/BACKLOG.md:2503`, `app/docs/PROMPTS.md:2161`

### B · Censo fechado na árvore fornecida

- Método `git grep --no-index -n -w` por campo, classe, via, literal e acessores, com conferência de aliases, templates e reflexão. SHA pelo Git, índice, aval em `logs/` e cinco `PROXIMO.md` [nao verificado]. O contrato consta em `app/docs/BACKLOG.md:2503` e `app/docs/PROMPTS.md:2161`.
- **Escrita de produto, 1 persistência, 7 entradas do texto.** Campo e inserção em `app/chamados/models.py:2872,3476–3479`. Entradas em `app/chamados/services/disputa_emissao.py:449,456,854,1388`, `app/chamados/services/declaracao_texto.py:404,702`, `app/chamados/services/acoes_disputa.py:274`. O reuso retorna a linha existente com a costura feita em `app/chamados/models.py:3420–3470`.
- **8 interpolações.** `app/chamados/catalogo/query.py:64,66` recebe contexto ou dia da grade por `app/chamados/services/disputa_emissao.py:354,363`. Os demais pontos estão em `app/chamados/services/disputa_emissao.py:893,1165,1222,1260` e `app/chamados/services/declaracao_texto.py:402,700`.
- **21 leituras diretas do campo**, incluindo comandos e as duas cópias de trilha. App web em `app/templates/chamados/partials/_card_atendimento.html:93,184`. Central e gestão em `app/templates/chamados/partials/_pergunta_card.html:32`, `app/templates/chamados/partials/_lote_preview.html:24`, `app/templates/chamados/disputa_admin.html:27`, `app/templates/colaboradores/partials/painel_colaborador.html:197`, `app/chamados/views_cobrar.py:309`.
- Modal em `app/templates/chamados/partials/modal_fio.html:162`, `app/chamados/templatetags/chamados_extras.py:11`, `app/chamados/services/explicador.py:101`, com repasse em `app/templates/chamados/partials/modal_fio.html:480`. API, incluindo app nativo, em `app/api/views.py:1165,2587`, `app/api/views_mensageria.py:566`. Serviços e representação em `app/chamados/canal.py:82`, `app/ponto/services/dia_do_colab.py:69`, `app/chamados/models.py:4238`.
- Comandos em `app/chamados/management/commands/smoke_chamados.py:108`, `app/chamados/management/commands/auditar_disputas.py:74`, `app/chamados/management/commands/curar_perguntas_em_limbo.py:33`. Cópias de trilha em `app/chamados/services/disputa_emissao.py:1609`, `app/chamados/services/validacao.py:1026`. PDF lê a cópia em `FollowupChamado.conteudo`. `app/relatorios/pdf_chamados.py:135–149`
- Instrumentos por reflexão: foto E4B lê todos os campos, máscara da sombra lê e pode reescrever o texto na cópia. `app/chamados/services/foto_e4b.py:247–251,272`, `bin/sombra_regras_pessoais.py:85`, `bin/sombra_mascara_pessoal.py:44–64`, `bin/sombra_selo_pessoal.py:74`
- **`VIA_FATO_OCUPADO`.** Definição, identidade, choices e lista sem testemunha em `app/chamados/models.py:2937,2960,2984,4429`. Única origem produtiva da gravação em `app/chamados/services/materializacao.py:1812–1819`, pela porta e atribuidor de `app/chamados/models.py:3577–3581,3729–3745`. Recibo e consumidores em `app/chamados/services/materializacao.py:884–912`, `app/chamados/services/explicador.py:123–134`, `app/chamados/services/fio.py:476`, `app/chamados/templatetags/chamados_tags.py:136–138`. Comparação literal na Central em `app/templates/chamados/partials/_card_atendimento.html:195`.
- **`VIAS_DE_IDENTIDADE`.** Uma definição. `vias_de_identidade` alimenta `carimbar_identidade`. `vias_que_encerram_por_identidade` alimenta `carimbar`, `_IDENT` do SQL `q_vivas`, `_ABSOLVEM_SEMPRE` e `_ENCERRA_POR_IDENTIDADE` do C6. Leitura direta pela relavra e pela auditoria `_PD` → `_IDENT`. `app/chamados/models.py:2960,3558–3566,3612,3729,3987–3995`, `app/chamados/juizes.py:747–750,1556–1558`, `app/chamados/services/relavra_via.py:181`, `app/chamados/management/commands/auditar_invariantes_chamados.py:195–209`
- A elegibilidade da relavra chega à fábrica, ao vigia e à migração do dia do turno. Os selos atuais incluem autor, fonte única, porta e colisão alheia terminal. `app/chamados/services/fabrica_da_celula.py:148–156`, `app/chamados/services/vigia_fio.py:811–825`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:478–493`, `app/chamados/tests/test_selo_a8_autor.py:56`, `app/chamados/tests/test_o261e_f2_fila.py:142–148`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:573`, `app/chamados/tests/test_bug_par_projetado.py:946–958`

### C–D · Leis e contrato de entrada

- **4a / L-061** dão soberania à célula/ata por marco. **L-002** exige autoridade única, com C6 registrado. **L-007 / L-130** dão à reabertura um escritor com trilha e exigem limpar texto e instante da resposta juntos. **L-085** conserva a jornada no dia de início. **L-110 / L-117** dão o esperado pela regra e reservam lei nova a corte literal. `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`, `app/core/juizes.py:298`, `app/docs/LEIS.md:60,65,95,117,136,138,151`, `app/chamados/services/disputa_emissao.py:1632–1720`
- **Cortes aplicáveis.** A lâmpada governa o fio. Tranca e disputa fechada preservam seus caminhos de admin. Ressuscitação genérica conserva o corte de dono e de trilha. D3 é a reabertura corretiva delimitada pelo aval. Para o passivo entregue ou pago fora, lista ao DP e proteção do gravado. `app/docs/CORTES.md:402,476,513,594–596`, `app/docs/PROMPTS.md:2178,2472`, `app/docs/LEIS.md:125`
- **Fonte, unidade e universo.** Uma `PerguntaDisputa` do fato, datada em D pelo `_T1`, com motivo que identifica o marco da célula do colaborador. Selecionar quando a cadeia da escala/DNA atribui ao marco cobrado a data civil D+1. A saída final é `orfao_14h` → `S/hf`. A data civil entra no texto, e D segue como chave do turno. `app/chamados/models.py:3234–3248,3355–3371,3475–3479`, `app/chamados/juizes.py:979–984`, `app/ponto/services/veredito_celula.py:22–71`
- **Exclusões.** Conversa, âncora `data_hora`, escolha sem marco, marco no próprio D, identidade fora do fato e geometria que não prova D+1. Preservar dedup por episódio, vetos de data em disputa, tranca e competência. Quantidade atual de candidatas [nao verificado]. `app/chamados/models.py:2843,3234–3260`, `app/chamados/services/disputa_emissao.py:1383–1392`, `app/chamados/services/materializacao.py:2002–2029`, `app/chamados/juizes.py:1520–1530`, `app/ponto/services/veredito_celula.py:47–71`

### E · Matriz de transições e RED pela regra

| Caso e estado | Juiz → operação | Persistido → retorno → prova |
|---|---|---|
| **D1 RED** · nova ou pendente elegível, turno 28/10, saída 29/10 | `_abs_marcos` sobre a célula de D → emissão única, com reuso da célula | `data_evento=28/10`, texto “Confirme o horário da saída na manhã de 29/10/2026, do plantão iniciado em 28/10/2026” → mesmo texto no app, Central, modal e API. Provar no nascimento e na reemissão do mesmo PK. Guardas: texto histórico respondido/validado preservado até reabertura, turno diurno, duas pausas e teto de consultas. `app/docs/RELATO.md:5772,5856`, `app/chamados/models.py:3355–3359,3470–3479`, `app/ponto/services/veredito_celula.py:47–71`, `app/chamados/templatetags/chamados_extras.py:6–11` |
| **D2 RED** · 19:00 × entrada 18:55, saída apagada, cenário #51467 e variante #56641 | Colisão do chokepoint + lâmpada `False` ou `None` → ramo de motivo de `_carimbar_recusa` → devolução pelo escritor da validação | Sem batida nova nem carimbo terminal. Motivo `COLISAO` e ocorrência quando há destino. Resposta preservada, validação devolvida, `nao_gravou/devolvida`, ação do admin. Provar que o dia oferece ação e que a E permanece. Fixture deve alcançar a colisão real, com janela de 300 s e fora do marco próprio. No lote pré-validado, cobrir a mesma devolução sob trava antes da quitação. `app/ponto/registro_batida.py:21–49,105–115,164–172`, `app/chamados/services/materializacao.py:1812–1826,2298–2324`, `app/chamados/services/validacao.py:294–319,828–842,879–885`, `app/chamados/services/tarefa_do_dia.py:178–181` |
| **D2 controle** · resposta 07:00, S real 07:01, `hf` aceso | S137 → reuso no fluxo normal. Exercitar também `COLISAO` com lâmpada `True` → `carimbar` normal, sob a transação da tentativa, com motivo e respeito ao retorno da porta | Fluxo normal terminal, `ja_no_espelho`, uma S. No ramo de colisão, terminal com `fato_ocupado`, sem S adicional. Mutantes que aceitam qualquer colisão ou proíbem toda colisão terminal devem cair. Tirar o passe de `VIAS_SEM_TESTEMUNHA` e exigir a mesma prova no lastro e no recibo. `app/chamados/juizes.py:240–252,737–763`, `app/chamados/models.py:3583–3616,3668–3693,4424–4429`, `app/chamados/services/materializacao.py:884–912,1491–1504`, `app/chamados/services/validacao.py:892–896` |
| **D3 RED** · #51467 sintética, validada e indevidamente carimbada, disputa aberta e dia elegível | Julgamento → `perguntar_pela_celula` → relavra. No `atomic` por PK, travar C→D→P, reler linha/célula e consultar a lâmpada diretamente para a via de colisão. Delegar a limpeza conjunta e a trilha ao escritor único, com reemissão D1 antes do commit | Mesmo PK, carimbo/via e par resposta/validação limpos, motivo preservado, uma `REABERTURA` com foto e texto novo. Volta pendente pelo app quando elegível. Segunda passagem retorna 0. Validar sem resposta nova retorna `sem_resposta`. Injetar falha após a reabertura para provar rollback e matar o mutante que só tira o carimbo. `app/chamados/services/fabrica_da_celula.py:148–156,191–209`, `app/chamados/services/relavra_via.py:219–263`, `app/chamados/services/disputa_emissao.py:1665–1720`, `app/chamados/models.py:3844–3846`, `app/chamados/services/pergunta_no_app.py:101–113`, `app/chamados/services/validacao.py:770–773` |

- **Guardas e aceite.** D3 preserva o carimbo com `True`, respeita o veto de disputa fechada no gancho e encaminha passivo entregue ao DP. DRY por `colNN/#pk` antes do passivo. Na sequência nominal elegível, nova resposta e validação gravam a S em 29/10 e fecham o plantão de 28/10. RED/GREEN, mutantes e prova na tela [nao verificado]. `app/chamados/services/relavra_via.py:233–243`, `app/chamados/services/materializacao.py:703–721,2249–2258`, `app/docs/CORTES.md:476,596`, `app/docs/BACKLOG.md:2503`
- **Fitness.** Vigia existente conta `via=fato_ocupado` com lâmpada `is not True`, esperado 0, com `False` e `None` discriminados. O contador atual de carimbo vivo filtra disputa aberta e C6, portanto mede outro universo. Valor atual [nao verificado]. `app/docs/RELATO.md:5857`, `app/chamados/services/vigia_fio.py:799–827,856–860`

### F–H · Padrão, encaixe e perguntas de lei

- **Padrão** — *juiz único / Single Writer Principle* e *projeção reconstruível / CQRS*. `app/docs/GLOSSARIO.md:12`, `app/docs/PLANO-PADROES.md:53–59`
- **Arquivos previstos.** D1 em `app/chamados/models.py:3355–3479`, `app/chamados/catalogo/query.py:45–66`, `app/chamados/services/disputa_emissao.py:353–363`, `app/chamados/services/declaracao_texto.py:402–404`, reutilizando `app/ponto/services/veredito_celula.py:47–71`. D2/D3 em `app/chamados/juizes.py:720–750`, `app/chamados/services/materializacao.py:1802–1826`, `app/chamados/services/relavra_via.py:219–263`, `app/chamados/services/disputa_emissao.py:1632–1720`. Validar encaixe do lote e dos leitores do recibo pelos pontos da matriz.
- **E4B-SCA-25-COBRANCA-INDEVIDA.** C1 despachada. Interseção de domínio em absolvição/cobrança. O recorte acima deixa o reconciliador com a E4B. `app/docs/RELATO.md:459,521`, `app/chamados/reconciliador.py:1136–1171`
- **DIA-DA-BATIDA-JUIZ-UNICO.** F4l em integração no registro. Dependência de pouso da SAÍDA após PAR-PELO-TURNO. Conferir D1 sobre a árvore que pousar, mantendo D e lendo a geometria disponível. `app/docs/RELATO.md:460,523`, `app/docs/BACKLOG.md:1889`, `app/ponto/services/veredito_celula.py:47–71`
- **E4C-F5-82-FALTA.** Recomposição c26e. Conferir `models.py`, contrato de validação e consumidores de app/fio/API na base de construção. A E3 original consta como absorvida. `app/docs/RELATO.md:442,453,622–623`, `app/docs/BACKLOG.md:2155,2464`
- **PERGUNTA-DUPLICATA-1110.** Espera a E4C-F5-82 recomposta. Interseção em identidade e reuso de `models.py`/`fio.py`. Preservar `VIAS_FORA_DO_FATO`, a canônica e a precedência do episódio. `app/docs/RELATO.md:461`, `app/docs/BACKLOG.md:2574`, `app/chamados/models.py:3355–3389`
- **COMPETENCIA-PAGA-UM-JUIZ.** Espera E4C-F5-82 e PERGUNTA-DUPLICATA. Interseção na cerca e no dia do fato em `fio.py` e leitores de competência. D2/D3 devem consumir a autoridade vigente na base de construção. `app/docs/RELATO.md:457`, `app/docs/BACKLOG.md:2432`, `app/chamados/services/vigia_fio.py:831–850`
- **0 perguntas de lei.** 4a/L-061 e o corte D2 respondem pela lâmpada. L-085 e TETO-C8-1512(A) respondem pelo texto no emissor. L-007/L-130 e TETO-C8-1512(A) respondem pela reabertura. L-092 e os cortes de dono respondem pelo passivo. A abertura é liberada quanto à lei e aguarda a dependência de fila indicada no resumo. `CLAUDE.md:177–187`, `app/docs/LEIS.md:65,95,117,125,151`, `app/docs/PROMPTS.md:2178`, `app/docs/CORTES.md:476,594–596`, `app/docs/RELATO.md:460`

## 04/12 04:05 · sessao 3b05140ba34c · - · - · origem=Ronald (tmux)

**D1 — emissor.** A decisão anterior permanece sustentada pelo censo da cópia. O texto deve ser produzido com a célula já resolvida na porta `_nascer`, pela cadeia `_abs_marcos`, e reemitido na correção. `data_evento` continua sendo o dia do turno. A leitura dos atos e o PDF conservam a pergunta histórica pela ocorrência. `app/docs/RELATO.md:5772`, `app/docs/RELATO.md:5856`, `app/docs/PROMPTS.md:2178`, `app/chamados/models.py:3241`, `app/ponto/services/veredito_celula.py:47`, `app/relatorios/pdf_chamados.py:145`.

**Censo fechado no snapshot.** `git grep --no-index -n -w` funciona na cópia sem `.git`. Apelidos revisados `_PD`, `PD`, `_PD_inf` e `_PD_ordem`. Validação do hash pelo Git [não verificado].

- Oito interpolações de data em `app/chamados/catalogo/query.py:64,66`, `app/chamados/services/disputa_emissao.py:893,1165,1222,1260` e `app/chamados/services/declaracao_texto.py:402,700`. O gerador genérico chama o catálogo com contexto ou grade em `app/chamados/services/disputa_emissao.py:354,363`.
- Uma persistência operacional em `app/chamados/models.py:3476–3479`. Entradas em `app/chamados/services/disputa_emissao.py:449,456,854,1388`, `app/chamados/services/declaracao_texto.py:404,702`, `app/chamados/services/acoes_disputa.py:274`. Reuso devolve a linha sem regravar o enunciado em `app/chamados/models.py:3456–3470`.
- 21 leituras explícitas. App `app/templates/chamados/partials/_card_atendimento.html:93,184`. Gestão `app/templates/chamados/partials/_pergunta_card.html:32`, `app/templates/chamados/partials/_lote_preview.html:24`, `app/templates/chamados/disputa_admin.html:27`, `app/templates/colaboradores/partials/painel_colaborador.html:197`, `app/chamados/views_cobrar.py:309`. Modal `app/templates/chamados/partials/modal_fio.html:162`, `app/chamados/templatetags/chamados_extras.py:11`, `app/chamados/services/explicador.py:101`. APIs `app/api/views.py:1165,2587`, `app/api/views_mensageria.py:566`. Demais `app/chamados/canal.py:82`, `app/ponto/services/dia_do_colab.py:69`, `app/chamados/models.py:4238`, `app/chamados/management/commands/smoke_chamados.py:108`, `app/chamados/management/commands/auditar_disputas.py:74`, `app/chamados/management/commands/curar_perguntas_em_limbo.py:33`. As duas leituras de trilha incluídas na contagem são `app/chamados/services/disputa_emissao.py:1609` e `app/chamados/services/validacao.py:1026`.
- Repasses `app/templates/chamados/partials/modal_fio.html:480`, `app/chamados/views_cobrar.py:190`, `mensageria/nucleo/ferramentas.py:107,119` e PDF `app/relatorios/pdf_chamados.py:135,145`. Leitura dinâmica da foto E4B em `app/chamados/services/foto_e4b.py:247–252,272`. Leitura e reescrita dinâmica exclusivas da base sombra em `bin/sombra_regras_pessoais.py:85` e `bin/sombra_mascara_pessoal.py:10,44–64`.

**Matriz.** Para D2, colisão de outro marco devolve a validação ao admin com a resposta preservada e motivo. Já a saída real 07:01 com resposta 07:00 tem reuso S137 e encerra sem nova batida. O ramo explícito de colisão com lâmpada verdadeira merece RED separado. `app/chamados/services/validacao.py:292,315,828,840,879`, `app/chamados/juizes.py:240`, `app/chamados/services/materializacao.py:1493,1812,2118,2134`.

**D3.** O julgamento coleta carimbos de disputa aberta. A porta de desfazer deve reler o carimbo e consultar a lâmpada sob a trava. Para a via indevida, `reabrir_para_correcao` já fotografa a resposta e limpa carimbo, validação e resposta na mesma operação. A seleção pelo pk ainda carimbado evita repetição no próximo julgamento. `app/chamados/services/fabrica_da_celula.py:148,206`, `app/chamados/services/relavra_via.py:219,238`, `app/chamados/services/disputa_emissao.py:1699,1718`, `app/chamados/models.py:3844`. Situação atual de disputa e competência de #51467 [não verificado].

## 04/12 04:03 · sessao e55a33ed5f08 · - · - · origem=Ronald (tmux)

A cópia não contém metadados Git nem `logs/`. O hash, o censo literal por `git grep -w` e os cinco `PROXIMO.md` ficam [nao verificado]. O contrato e a dependência original da E3 constam em `app/docs/BACKLOG.md:2503`, com atualização da E3 absorvida em `app/docs/BACKLOG.md:2464`.

- Lei 4a define célula/ata por marco como fonte e exige que os consumidores leiam a lâmpada. O C6 está registrado em `app/core/juizes.py:298` e `fato_do_marco_no_espelho` lê o marco do motivo no DNA e na ata, com retorno `True|False|None`. `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`, `app/chamados/juizes.py:979–1028`.
- L-002 mesma autoridade, L-007 escritor e trilha, L-061 consumidor, L-085 jornada no dia de início, L-110 esperado pela regra, L-117 lei nova só por corte, L-129 ação do colaborador e L-130 reabertura limpa a resposta com trilha. `app/docs/LEIS.md:60,65,95,117,136,138,149,151`.
- CORTES aplica a lâmpada ao fio sem juiz novo e distingue ressuscitação genérica de reabertura corretiva. A primeira tem ato marcado e conserva sua regra de dono. A segunda usa `reabrir_para_correcao`, que fotografa e limpa os campos na mesma transação. `app/docs/CORTES.md:402,594–596`, `app/chamados/services/disputa_emissao.py:1632–1720`.
- Padrão adotado pelo aval, juiz único e projeção reconstruível/CQRS. `app/docs/BACKLOG.md:2503`, `app/docs/GLOSSARIO.md:12`, `app/docs/PLANO-PADROES.md:53–59`.
- D2 precisa de guarda explícita da lâmpada, da remoção de `fato_ocupado` da identidade e da revisão da absolvição residual em `VIAS_SEM_TESTEMUNHA`. Sem luz, a porta existente grava motivo e devolve a validação ao admin, preservando a resposta. O controle S 07:01 é reuso de mesmo tipo para declaração 07:00 e encerra sem criar batida. `app/chamados/models.py:2960,4424–4429`, `app/chamados/juizes.py:240–252,737–763`, `app/chamados/services/materializacao.py:1491–1505,1802–1826`, `app/chamados/services/validacao.py:249–268,828–842,879–882`.
- D3 exige uma projeção contrafactual sem carimbo nem par antes de consultar o C6, pois a validação legada sai no primeiro degrau. A releitura travada na relavra deve anteceder a chamada única à reabertura, que limpa o carimbo e a resposta com uma `REABERTURA`. O corte de disputa fechada permanece relevante ao encaixe; o estado de #51467 na disputa [nao verificado]. `app/chamados/juizes.py:1515–1519`, `app/chamados/models.py:1578–1601`, `app/chamados/services/relavra_via.py:219–247`, `app/chamados/services/disputa_emissao.py:1665–1720`, `app/docs/CORTES.md:476`, `app/chamados/services/fabrica_da_celula.py:150,209`.
- E4B-SCA converge em `chamados/reconciliador.py` e na vida da cobrança. DIA-DA-BATIDA cobre data do turno e uso civil de exibição. E4C-F5-82-FALTA cruza `fio.py`, `api/views.py`, `chamados/views.py` e a porta `reabrir_por_colab`. PERGUNTA-DUPLICATA preserva identidade com episódio e `VIAS_FORA_DO_FATO`. COMPETENCIA-PAGA cruza `fio.py`, tem dependência declarada de F5-82 e de passagem da espinha por `models.py`. `app/docs/BACKLOG.md:1889,1964,1978,2155,2432,2491,2574`.
- Perguntas de lei **0**. As decisões decorrem do aval e das leis citadas. Os metadados e o encaixe vivo são verificações técnicas. `CLAUDE.md:177–187`, `app/docs/BACKLOG.md:2503`.

## 04/12 04:03 · sessao 82f906a237ed · - · - · origem=Ronald (tmux)

- O defeito permanece na cópia. `_carimbar_recusa` testa somente ausência de carimbo e código `COLISAO` antes de gravar por identidade. C6 encerra pela validação vigente no degrau 0 ou pela identidade no degrau 2, conforme a precedência da resposta. A lâmpada do próprio marco vem depois. `app/chamados/services/materializacao.py:1802–1826`, `app/chamados/juizes.py:1514–1565`.
- Censo produtivo das vias. `VIA_FATO_OCUPADO` é declarada em `app/chamados/models.py:2937`, usada na tupla, nas escolhas e em `VIAS_SEM_TESTEMUNHA` em `app/chamados/models.py:2960`, `app/chamados/models.py:2984` e `app/chamados/models.py:4429`. A única chamada produtiva que grava essa via liga `_carimbar_recusa` à porta e ao atribuidor do trio. `app/chamados/services/materializacao.py:1818`, `app/chamados/models.py:3577`, `app/chamados/models.py:3729–3745`. Leitores incluem mapa de recibo e estados, explicador e branch literal da Central. `app/chamados/services/materializacao.py:884–893`, `app/chamados/services/materializacao.py:906–912`, `app/chamados/services/explicador.py:123–133`, `app/templates/chamados/partials/_card_atendimento.html:195`.
- `VIAS_DE_IDENTIDADE` tem uma declaração e os acessores `vias_de_identidade` e `vias_que_encerram_por_identidade`. Pela via dos acessores é consumida pelas portas, pelo espelho SQL `_IDENT`, pelo C6 `_ENCERRA_POR_IDENTIDADE` e pelo juiz de lastro `_ABSOLVEM_SEMPRE`. O filtro de descarimbo e o comando de auditoria a leem diretamente, o comando por `_PD`/`_IDENT`. `app/chamados/models.py:2960`, `app/chamados/models.py:3558–3566`, `app/chamados/models.py:3612`, `app/chamados/models.py:3729`, `app/chamados/models.py:3987–3995`, `app/chamados/juizes.py:737–750`, `app/chamados/juizes.py:1556–1558`, `app/chamados/services/relavra_via.py:181`, `app/chamados/management/commands/auditar_invariantes_chamados.py:197–209`.
- D2. Colisão com marco próprio apagado ou sem prova → lâmpada `is not True` → escritor da recusa grava motivo e followup, sem via terminal ou nova batida → na validação individual, escritor da validação desfaz validação com `DEVOLUCAO`, mantém resposta e devolve `nao_gravou` com ação para admin. Lote e passivo usam a mesma unidade e precisam cobrir devolução ou ação sob trava pelo escritor existente, pois hoje o laço não a chama. Colisão com lâmpada comprovada → `carimbar` com C6, fora da identidade, preservando motivo e `RETIDA`. Os consumidores de lastro e recibo precisam da mesma prova. `app/chamados/juizes.py:987–1028`, `app/chamados/services/materializacao.py:1802–1826`, `app/chamados/services/validacao.py:294–319`, `app/chamados/services/validacao.py:828–842`, `app/chamados/services/validacao.py:870–885`, `app/chamados/services/materializacao.py:2298–2322`, `app/chamados/services/passivo_validado.py:574–593`, `app/chamados/models.py:3668–3686`.
- RED D2. Para 19:00 × entrada 18:55 e marco de saída apagado, esperar sem carimbo, motivo `COLISAO` e ação para admin. Para 07:00 × saída real 07:01 com lâmpada acesa, esperar terminal e uma saída no espelho. A entrada normal pode terminar por reuso S137 antes do chokepoint, então acrescente RED unitário da recusa por colisão com lâmpada acesa para provar que `fato_ocupado` permanece alcançável. `app/chamados/catalogo/recusa.py:85–89`, `app/chamados/services/materializacao.py:1491–1505`, `app/chamados/juizes.py:240–252`, `app/docs/RELATO.md:5856`. Execução [nao verificado].
- D3. O corte posterior decidiu consulta direta à lâmpada em `desfazer_carimbo_sem_lastro`, sem mudar a precedência de validada no C6. Sob o `atomic` da porta, com C→D→P e releitura, `fato_ocupado` indevido da célula noturna delega a limpeza do carimbo **e** do par ao escritor único `reabrir_para_correcao`. Um `REABERTURA` com foto anterior e o outbox acompanham a escrita, preservando o motivo. O julgamento normal só toca disputa aberta. Para fechada, somente a passagem explícita do passivo autorizado, com `reabrir_sistema` e guardas do recorte. `app/docs/PROMPTS.md:2178`, `app/docs/RELATO.md:5772`, `app/chamados/services/fabrica_da_celula.py:148–156`, `app/chamados/services/fabrica_da_celula.py:207–209`, `app/chamados/services/relavra_via.py:219–263`, `app/chamados/services/disputa_emissao.py:1665–1720`, `app/chamados/models.py:3844–3846`.
- RED D3. Fixture #51467 carimbada e validada com saída apagada → rejuízo pela porta → mesmo PK pendente no app, resposta e validação antigas na trilha, nenhum plantio. Segunda passagem retorna zero e não duplica trilha. Nova resposta e validação são necessárias antes que volte ao plantio. A guarda de disputa aberta no app e a rota sem reabertura em disputa fechada são explícitas. `app/chamados/services/relavra_via.py:181`, `app/chamados/services/disputa_emissao.py:1707–1720`, `app/chamados/services/pergunta_no_app.py:101–113`, `app/chamados/services/materializacao.py:2249–2258`, `app/docs/CORTES.md:476`. Execução e estado atual dos registros reais [nao verificado].
- D1 e D3 têm decisões posteriores em `app/docs/PROMPTS.md:2178` e `app/docs/RELATO.md:5772`. A cópia atual ainda contém o defeito, embora `app/docs/RELATO.md:5827` registre D2 em uma cópia de trabalho anterior. A fila registrada aguarda o pouso de DIA-DA-BATIDA-JUIZ-UNICO após PAR-PELO-TURNO. `app/docs/RELATO.md:460`. Metadados Git e `git grep -w` [nao verificado]. O censo foi refeito com busca de palavras na cópia, incluindo arquivos ignorados e o template literal citado.

## 04/12 03:55 · sessao d037391cd57b · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

Corrigi os itens 2 e 3 na cópia. O retry de Chromium agora é decidido por teste, pelo AST do SHA executado. O selo confirma que `oom_duplo` e `oom_sumiu` exercitam pouso e exigem `ERRO-INFRA`, rc 71 e zero travas. [suite.sh](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/suite.sh:477) · [test_suite_pista_c16.sh](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/tests/test_suite_pista_c16.sh:243) [nao verificado]

Os casos **(a)** e **(d)** foram vermelhos na base `46b5d3240` e verdes com a cura. O mutante `chromium_por_modulo` volta a procurar chamadas ao helper no módulo inteiro e reproduz o pedido indevido na pista 2. Os mutantes que ignoram o método ou o setup também caíram pelos motivos esperados. [r.md](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:9)

O c16 inteiro, o selo de pouso e `test_suite_sh.sh` retornaram rc 0. A execução integral do selo da rota ficou bloqueada porque a fixture escreve `.git*` e cria um commit. ShellCheck e Ruff retornaram rc 127. [r.md](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:23) [nao verificado]

A entrega ficou no diff da cópia, pois o brief proíbe `git commit`. O texto `LEI-AKITA` está no relatório para o Code. [r.md](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:37) [nao verificado]

## 04/12 03:05 · sessao db010d0be750 · ORDEM-VIVA-0303-0950 · leitura · origem=Code

RESUMO: achado 1 | proximo: nenhuma | onde: [app/docs/BACKLOG.md:9](/home/ronald/codex_ws/c053a0aecebbe582d398e65f211b59bb970411a2/app/docs/BACKLOG.md:9)  
E2-PAI-FECHADO-COM-DISPUTA-VIVA | ESPERA, dossiê colhido | travada por: lei (4 perguntas abertas) e serialização em `chamados/models.py` | Codex leitura da seção 7 do dossiê quando as respostas estiverem registradas. `app/docs/BACKLOG.md:2286`, `app/docs/RELATO.md:17929`, `app/docs/RELATO.md:18530`, `app/docs/RELATO.md:1270`  
FERIADO-L097-HERANCA-D1 | ESPERA, aval v2 registrado e FERIADO-L097-MOTOR já pousado | travada por: pré-requisito (pouso da RAMO2-HERANCA-VAO, parada em desenho) | Após o pouso, Codex leitura do dossiê indicado e dos dois `expectedFailure` para a volta com construtor opus. `app/docs/BACKLOG.md:2272`, `app/docs/BACKLOG.md:2273`, `app/docs/RELATO.md:454`, `app/docs/RELATO.md:489`, `app/docs/RELATO.md:16715`, `app/docs/RELATO.md:16716`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1250`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1277`  
PERGUNTA-DUPLICATA-1110 | ESPERA, dossiê rc 0, questão C6 respondida e FIO-DUP pousada depois do anexo | travada por: pré-requisito (pouso da E4C-F5-82-FALTA recomposta) | Após o pouso, Codex construtor em cópia nova do main, pelo dossiê da D8 e dos 6 RED. `app/docs/BACKLOG.md:2574`, `app/docs/RELATO.md:57`, `app/docs/RELATO.md:461`, `app/docs/RELATO.md:599`, `app/docs/RELATO.md:904`  
ORFAS-FOLHA-E-ALARME | sem linha própria no BACKLOG, citada na ordem e nas linhas das obras dos itens 2 e 3 | travada por: pré-requisito (registro próprio para puxar este ID) | Codex leitura pelo VIGIA-ORFAS-NO-ESTADO com o dossiê `l3`, seção 2, e pelo registro de pouso da RAIZ-DA-DISPUTA-17-SEM-PORTA para o item 3. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2119`, `app/docs/BACKLOG.md:2132`, `app/docs/RELATO.md:16370`, `app/docs/RELATO.md:18780`  
EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | ESPERA, cálculo duplicado ainda presente na cópia | travada por: pré-requisito (pouso de DIA-DA-BATIDA-JUIZ-UNICO após PAR-PELO-TURNO) | Após o pouso, Codex censo dos leitores de `turnos_em_turno_stored` e `expiracao_da_aberta`, a partir do achado da ORFAS #6. `app/docs/BACKLOG.md:1216`, `app/docs/RELATO.md:449`, `app/ponto/selecao_periodo.py:256`, `app/ponto/selecao_periodo.py:281`, `app/ponto/turnos.py:2029`  
[nome]-NA-IMPRESSAO | ESPERA, pré-desenho registrado e FIO-DUP pousada | travada por: pré-requisito (simulação do item 1 de CURA-CHEGA-A-FROTA, conclusão [nao verificado]) | Após a simulação e com vaga, Codex construtor pelo pré-desenho, pelo horizonte de 2026-11 e pelo RED do dia PULADO. `app/docs/BACKLOG.md:2787`, `app/docs/RELATO.md:463`, `app/docs/RELATO.md:599`, `app/docs/RELATO.md:4075`, `app/docs/RELATO.md:18867`

## 04/12 02:49 · sessao f8356e190397 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED Django e a suite, colher o parecer do opus e registrar o commit na copia | onde: bin/codex_pergunta.sh:809

O checklist e a captura usam `filtro_colaborador_teste`. Em `juliani`, a captura classifica todos os colaboradores antes da máscara, em transação somente leitura, e grava apenas pares `[pk, bool]` em arquivo privado. O carimbo registra `SOMBRA_DUMP_SHA256` sobre o fluxo entregue ao `pg_restore`. Se a captura falha, `refazer()` imprime `CAPTURA-TESTE: ausente <motivo>` e segue para a máscara. `app/ponto/management/commands/checklist_golive.py:14,105` · `bin/sombra.sh:236,255,262,352,374,391,428`

Após gravar `OK`, `bloco()` publica por rename atômico o JSON com o SHA-256 dos bytes finais do carimbo. O caminho no host é `$RAIZ/logs/sombra/teste_pre_mascara.json`, visível no container como `/sombra/teste_pre_mascara.json`. O vínculo com `/diff_frota` e a classificação real do `950` estão [nao verificado]. `bin/sombra.sh:81,190,291,311,530`

**RED-CERTO**

- **Django.** O teste consulta `Colaborador` sem prefixo e `Batida` com `colaborador__`, usando `Cadastro Teste Interno` e um controle negativo. O mutante remove `filtro_colaborador_teste` e restaura o lookup inline, deixando o import do teste sem o símbolo. Confirmei a ausência do símbolo na base e validei o retorno da função isolada nos dois modos. Execução do ORM e RED Django [nao verificado], pois `django.test` está indisponível no Python da cópia. `app/ponto/tests/test_checklist_golive_filtro.py:6,11,23` · `app/ponto/management/commands/checklist_golive.py:14,105`
- **Host.** O selo passou com a cura e falhou na base. Também falhou ao mover a captura para depois da máscara, acrescentar uma terceira coluna à consulta ou ao JSON, remover a validação de dois campos e apagar a chamada de publicação após `OK`. Uma simulação com comandos substituídos confirmou o SHA do fluxo e a continuidade da máscara quando a captura falha. `bin/tests/test_sombra_captura_teste.sh:30,36,46,69,81` · `bin/sombra.sh:352,374`

O diff ficou na cópia. A regra do construtor proíbe `git commit`. A linha para o commit do Code usa `fonte unica`, termo do Glossário. `bin/codex_pergunta.sh:809` · `app/docs/GLOSSARIO.md:11`

```text
LEI-AKITA: origem=checklist_golive.py:101, testemunha=filtro_colaborador_teste, RED=test_checklist_golive_filtro.py + test_sombra_captura_teste.sh, quem-mais-le=checklist_golive.py + bin/sombra.sh (predicado) / intervalo_dia_coleta.py (leitor previsto do JSON), juizes novos=0, padrao=fonte unica
```

## 04/12 02:48 · sessao 1e34ad0d9366 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED-CERTO com Node | onde: app/core/tests/test_smoke_feriado_chromium_encerramento.py:123

- **Prazo.** Aos 30 s, o driver publica um único JSON com motivo de infraestrutura, mesmo com `Page.navigate` pendente e com ou sem `pronto`. `publica()` emite o único `fim`, que aciona `kill()`. `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/smoke_feriado_chromium.js:133`
- **Pipe.** A cura ficou no driver porque ele arbitrava por leitura. Agora o primeiro quadro que determina o resultado encerra a decisão. Um erro Fetch seguido de `pronto` conserva o diagnóstico do primeiro erro e `pronto: false`, em uma ou duas leituras. O dublê faz duas escritas e o teste força duas entregas ao driver. `app/core/tests/smoke_feriado_chromium.js:56`, `app/core/tests/chromium_cdp_de_teste.py:73`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:75`

**RED e mutantes.**

- **Prazo com navegação pendente.** O teste exige um JSON, um `fim` e a saída por `SIGTERM` dentro de 10 s. Em memória, a base e o mutante que reinsere `if (!navegacaoConcluida) return;` no timer só publicaram após o resgate do dublê, com motivo de saída em vez de prazo. A cura passou com e sem `pronto`. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:68`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:129`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:162`
- **Divisão das leituras.** O mutante agenda `falha()` em microtarefa e troca o `return` por `continue` no quadro de erro. Em memória, a base e o mutante falharam na leitura única, com um e dois erros. A cura publicou o mesmo diagnóstico nas duas divisões. `app/core/tests/smoke_feriado_chromium.js:66`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:177`

O diff acrescenta zero `try/except` e zero `try/catch`. A suíte parou ao tentar iniciar `node`, ausente na cópia. Pipes e sinais reais, RED-CERTO e certificação pelo Code e pelo Opus [nao verificado]. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:123`

As alterações ficaram na cópia sem commit, conforme a proibição explícita do brief. Assunto preparado `SMOKE-CHROMIUM-ENCERRA-0 c6: publica no prazo e arbitra por quadro CDP`. `app/core/tests/smoke_feriado_chromium.js:39`

LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:39, testemunha=app/core/tests/test_smoke_feriado_chromium_encerramento.py:162 e :177, RED=reproduzido em memória e certificação [nao verificado], quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:581 e app/core/tests/test_smoke_clique_ausencia_efeito.py:167, juizes novos=0, padrao=escritor unico.

## 04/12 02:39 · sessao 0a5cad9f0c5d · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fazer o prazo publicar com Page.navigate pendente e tornar os testes independentes da divisão das leituras do pipe | onde: app/core/tests/smoke_feriado_chromium.js:129

### 1. PRONTO do brief

O brief anexado enumera as decisões e o RED proposto. Uma seção literal `PRONTO` está [nao verificado]. Conferi os critérios operacionais do anexo contra o código.

- **Feito no código.** O driver testa a corrida sem `urlRecarga` com um `Fetch.fulfillRequest` pendente. As asserções cobram retorno `0`, um único JSON, preservação de `Gatilho ausente no calendário`, falha em saída prematura e falha por erro CDP. Os dois leitores reais também reprovam quando o JSON traz erro, mesmo com retorno `0`. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:13`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:77`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`.
- **Bloqueio 1 — prazo sem veredito.** Se o filho continuar vivo e `Page.navigate` ficar pendente, aos 30 s o timer retorna cedo quando já há `pronto`. Sem `pronto`, ele monta o diagnóstico, mas `publica()` o barra por falta da confirmação de navegação. Executei os dois caminhos em memória, com o relógio controlado: zero JSON, zero `fim`, zero `kill`. Nos leitores reais, esse caminho pode chegar ao timeout externo de 120 s. O delta manteve o literal de 30 s e não acrescentou retry nem skip. `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/smoke_feriado_chromium.js:40`, `app/core/tests/smoke_feriado_chromium.js:129`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`.
- **Evidência pendente.** A execução do RED original sobre `995bbfbbe` antes da cura, o resultado da `inteira_c5` e o nexo entre a corrida reproduzida e a ocorrência real do c4b estão [nao verificado]. O relato registra retorno 1 e stderr de D-Bus, sem mostrar a ordem entre JSON, rejeição de Fetch e saída do filho. `app/docs/RELATO.md:431`.

### 2. Origem e censo Chromium

A cura da rejeição pendente está na origem. `publica()` marca `encerrando`, escreve o JSON e emite o único `fim` que aciona `kill()`. Cada `Fetch.requestPaused` instala o mesmo `.catch(falha)` imediatamente, tanto para `Fetch.failRequest` quanto para `Fetch.fulfillRequest`, qualquer que seja a URL. A supressão usa o estado `encerrando` e abrange também erros tardios de transporte. A guarda não distingue a causa de cada erro tardio. `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:57`, `app/core/tests/smoke_feriado_chromium.js:76`, `app/core/tests/smoke_feriado_chromium.js:94`.

Na busca textual da cópia, **Efeito da ausência** é o único outro smoke com o mesmo caminho CDP. Importa `CHROMIUM_JS` de **Feriado vira trabalho** e passa `urlRecarga`. Feriado pode passar respostas HTMX e omite `urlRecarga`. O teste de encerramento também executa o mesmo JS, usando o dublê. Os caminhos de `abre()`, do formulário de feriado e os demais lançamentos diretos encontrados não passam pelo driver Node com Fetch pendente. `app/core/tests/test_smoke_clique_ausencia_efeito.py:18`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:162`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:34`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:69`, `app/core/tests/test_smoke_chromium.py:114`, `app/core/tests/test_smoke_clique_feriado_form.py:75`.

### 3. REDs, mutantes e fidelidade do dublê

O recibo fornecido registra GREEN `0` e quedas `6 / 1 / 1 / 9`. Os cenários são coerentes com os mecanismos abaixo. A linha da asserção que caiu em cada execução, o patch efetivamente aplicado a cada mutante e a exclusão de falhas de fixture ou de tempo estão [nao verificado] no placar, que traz nomes e contagens. `red_placar.txt:1`, `red_placar.txt:2`, `red_placar.txt:9`, `red_placar.txt:11`, `red_placar.txt:13`. [nao verificado]

| Mutante | O que o teste cobra | [nao verificado]
|---|---|
| `FIM_POR_FALHA` | Emitir `fim` direto em `falha()` contorna o escritor do JSON e pode disparar o kill antes de publicar o motivo. O teste exige retorno, JSON e ordem dos eventos. `c4c5_r.md:13`, `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:98` |
| `MUT_SEM_NAVEGACAO` | O segundo Fetch confirma que o driver leu `pronto` antes do erro e da resposta de navegação. A retirada da espera produziu `motivo: null` na simulação em memória, onde o teste exige o erro CDP. `app/core/tests/chromium_cdp_de_teste.py:62`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:89` |
| `MUT_ULTIMO_ERRO_VENCE` | Com os dois erros Fetch no mesmo callback, retirar a guarda fez o segundo motivo sobrescrever o primeiro na simulação em memória. A igualdade do JSON cobra o primeiro. `app/core/tests/smoke_feriado_chromium.js:52`, `app/core/tests/chromium_cdp_de_teste.py:71`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:104` |
| `MUT_SEM_GUARDA_FETCH` | O dublê deixa uma promessa pendente até o `SIGTERM`. O `exit` rejeita a promessa, e o teste roda com `--unhandled-rejections=strict` e exige retorno `0`. Essa é a mordida esperada também quando o JSON já saiu. `app/core/tests/chromium_cdp_de_teste.py:82`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:69`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:80` |

O dublê usa filho e pipes reais com quadros delimitados por NUL. O código `7`, os erros Fetch e a ordem de `pronto` são injetados. Isso exercita o contrato do driver sob as ordens escolhidas. A ocorrência dessas ordens no Chromium real, inclusive a confirmação tardia de `Page.navigate`, está [nao verificado]. `app/core/tests/chromium_cdp_de_teste.py:32`, `app/core/tests/chromium_cdp_de_teste.py:46`, `app/core/tests/chromium_cdp_de_teste.py:57`, `app/core/tests/chromium_cdp_de_teste.py:89`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:57`.

### 4. Contraexemplos e estabilidade

- **Fetch pendente depois de `fim`, sem `urlRecarga`.** O `exit` limpa as promessas e preserva o JSON já escrito. O teste exige `fim` seguido de `exit` por `SIGTERM`. O driver tem um único listener de kill e um único listener de `exit`. Confirmei um JSON e um kill com `exit` duplicado em memória. Dois `SIGTERM` reais estão [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/smoke_feriado_chromium.js:43`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:77`.
- **Saída antes do veredito e erro CDP durante a medição.** O controle exige `exit(7)` antes de um único `fim` com motivo de infraestrutura. Um erro Fetch processado antes da publicação reprova. A precedência é pela primeira chamada a `falha()`. Na simulação, um erro de `Page.navigate` apareceu primeiro no lote e um erro Fetch posterior ganhou, porque a rejeição de navegação passa pelo `await` antes de chegar a `falha()`. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:87`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:98`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:64`, `app/core/tests/smoke_feriado_chromium.js:141`.
- **Bloqueio 2 — a asserção depende da divisão do pipe.** O dublê escreve erro e `pronto` juntos, mas o driver arbitra por callback `data`. Se a primeira leitura terminar após o erro completo, a publicação ocorre com `pronto: false` e a leitura seguinte é descartada. Reproduzi essa divisão em memória. O teste exige `pronto: true`. A mesma dependência afeta `dois-erros-cdp` e a mordida do mutante quando as rejeições chegam em callbacks diferentes. O teste usa troca de mensagens, sem `sleep`, e um limite externo de 10 s. A ocorrência dessa divisão na pista está [nao verificado]. `app/core/tests/chromium_cdp_de_teste.py:33`, `app/core/tests/chromium_cdp_de_teste.py:69`, `app/core/tests/chromium_cdp_de_teste.py:76`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:60`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:74`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:87`.

### 5. `try/except` e `try/catch`

**Zero** blocos novos de `try/except` em Python e **zero** de `try/catch` em JS. O delta integral adiciona **dois** handlers de Promise `.catch()` e remove o `.catch()` condicional antigo. Os dois novos encaminham a rejeição a `falha()`, que registra o primeiro erro em aberto e suprime a republicação após o fechamento. `app/core/tests/chromium_cdp_de_teste.py:32`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:13`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:77`, `app/core/tests/smoke_feriado_chromium.js:147`.

### 6. LEI-AKITA

`escritor unico` existe no vocabulário e descreve o delta. `publica()` é o único escritor do veredito em stdout e o único emissor de `fim`. `n/a (instrumento)` também é aceito para o recorte em `tests/`. A linha no corpo do commit informado está [nao verificado]. A cópia permitiu conferir os três blobs do anexo, mas veio sem metadados Git. `app/docs/GLOSSARIO.md:12`, `app/docs/PLANO-PADROES.md:56`, `app/core/tests/smoke_feriado_chromium.js:40`, `bin/tests/test_lei_akita.sh:151`, `CLAUDE.md:57`.

### 7. Mão dupla

Executei `bin/mao_unica.py::mao_unica` sobre os três caminhos do delta fornecido, com o registro da cópia. Retornou **mão dupla**. O recorte não toca dinheiro, célula, export, fechamento ou arquivos de produção apagados. Ao passar o hash como `arvore`, o juiz retornou `NAO SEI = mao unica` porque a consulta Git não pôde ler a árvore. A classificação do merge pelo hash está [nao verificado]. `bin/mao_unica.py:23`, `bin/mao_unica.py:152`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`.

## 04/12 02:34 · sessao 37f684c33baf · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: capturar pk e booleano antes da mascara e publicar com o carimbo final | onde: bin/sombra.sh:266

**(a) Existe o ponto de inserção. Nenhum passo ali lê o cadastro hoje.** `refazer()` restaura `public` e depois `juliani`. Em seguida, conta erros nos logs e já chama a máscara. O ponto é entre `:264` e `:266`. A máscara consulta `pk` e `usuario_id` em `juliani` e depois sobrescreve `nome` com `COLABORADOR %05d`, preservando o `pk`. `bin/sombra.sh:236–267`, `bin/sombra_mascara.py:51–73`

**(b) Diff mínimo proposto, em dois arquivos.**

- **`app/ponto/management/commands/checklist_golive.py:14,98–105`** — Extrair o lookup da linha `:101` para uma função de módulo `filtro_colaborador_teste(prefixo="")`, que retorna `{f"{prefixo}nome__icontains": "teste"}`. O checklist passa a chamar `Batida.objects.filter(**filtro_colaborador_teste("colaborador__")).count()`. A extração importa a mesma função com prefixo vazio e consulta `Colaborador`, incluindo candidatos sem batidas. `app/ponto/management/commands/checklist_golive.py:98–105`
- **`bin/sombra.sh:259–266`** — Na rodada solicitada, calcular o SHA-256 dos mesmos bytes de `$dj` entregues ao restore. Depois de validar o restore e antes da máscara, usar o `container()` existente para consultar `sombra_db/sombra`, schema `juliani`, em transação somente leitura. Usar `Case/When` com o lookup importado e projetar `values_list("pk", "teste")`. Gravar em temporário privado somente `[[pk, bool], …]`, para exatamente os IDs dos deltas mais `950`. Exigir todas as chaves e `950=true`. O nome fica no predicado do banco. Se a captura falhar, deixar a máscara e o selo rodarem e barrar a publicação. `bin/sombra.sh:182–191,257–277`, `intervalo_dia_coleta.py:21–50,487–509` (anexo e diff)
- **`bin/sombra.sh:302–305,400–406`** — Registrar o digest do dump em `SOMBRA_DUMP_SHA256` no carimbo de `refazer()`. Depois de `bloco()` gravar `OK`, conferir o digest contra o da captura, calcular `carimbo_sha256` sobre os bytes finais do carimbo e publicar por renomeação atômica o JSON com `schema: "juliani"`, `carimbo_sha256` e `classificacao`. Manter a mesma trava da captura à publicação. O `container()` atual monta `$SAIDA` em `/sombra`. O caminho no host que a coleta monta como `/diff_frota` está **[nao verificado]**. `bin/sombra.sh:82,89–98,182–191,302–305,400–406,436–456`, `bin/sombra_trava.sh:21–38`, `intervalo_dia_coleta.py:21–50,455–463` (diff)
- **JUIZ-FECHADA: não para os dois arquivos.** A lista literal não inclui `bin/sombra.sh` nem `checklist_golive.py`. A extensão da regra vale para selos sob `bin/tests/`. `bin/codex_pergunta.sh:278–287`

**(c) `pg_restore` para stdout, direto em `pk + bool`: não.** A saída SQL/COPY carrega os valores brutos das colunas restauradas. Mesmo um recorte por tabela ainda contém `nome` e `cpf`. O caminho sem tocar `sombra.sh` é restaurar os arquivos exatos em uma instância isolada, aplicar o lookup importado no banco e emitir somente `pk` e booleano. Para reaproveitar um carimbo já existente, é preciso comprovar por outra evidência que o arquivo restaurado foi o mesmo. Hoje `SOMBRA_DUMP` guarda a **data**, e a sonda calcula `hashlib.sha256(texto).hexdigest()` sobre os bytes de `/sombra_stamp` e compara com o argumento `carimbo`. A origem do argumento no lançador e o vínculo com os bytes do dump de 03/12 estão **[nao verificado]**. `scripts/backup_tenant.sh:9–12`, `app/colaboradores/models.py:319–320`, `bin/sombra.sh:239–267,302–305,400–406`, `intervalo_dia_coleta.py:455–463` (anexo)

**(d) Censo dos leitores.**

| Insumo | Leitores encontrados |
|---|---|
| `/diff_frota` | A sonda passa o diretório a `C.referencia()` e, no diff proposto, abre `teste_pre_mascara.json` dali. Outros leitores diretos e os arquivos internos que `C.referencia()` abre estão **[nao verificado]**. `intervalo_dia_coleta.py:455–463,501–506` (anexo e diff) |
| `/sombra_stamp` e `carimbo_sha256` | A sonda lê os bytes, compara o SHA, exige `SOMBRA_STATUS=OK` e aplica a cobertura. O diff de `compara.py` confere o carimbo nos dois resultados e emite o atual e o original. `intervalo_dia_coleta.py:455–458,487–525` (anexo), `compara.py:242–269,276–279` (diff) |
| `.sombra_stamp` no host | Leituras diretas em `sombra.sh` (`carimbar`, incremental, cobertura, bloco e conferência) e `placar_code.sh` (`SOMBRA_INCOMPLETA`). A cobertura interpreta o texto em `core.sombra_cobertura`. `bin/sombra.sh:89–98,198–230,328–330,400–418`, `bin/placar_code.sh:160`, `app/core/sombra_cobertura.py:15–22,32–49` |
| Carimbo via `--conferir` ou cobertura | `bin/deploy.sh:163–164`, `bin/trava.sh:52`, `bin/placar_code.sh:155`, `bin/simular_folha.sh:68–70`, `bin/diff_janela_he_total.sh:19–22`, `fatias_agendadas/o135-teto20/esteira.sh:81`, `fatias_agendadas/abono-no-ar/esteira.sh:30` |

A classificação real, inclusive o booleano do `950`, e a execução da proposta estão **[nao verificado]**. Nenhum arquivo foi alterado.

## 04/12 02:31 · sessao c3de7b8f0e1e · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter a classificacao por ID do dump exato antes da mascara | onde: bin/sombra.sh:302

### 1. Autoridade do produto

**A única autoridade individual é o nome.** `checklist_golive.Command.handle()` conta batidas pelo filtro `colaborador__nome__icontains='teste'`. Os campos de rollout e os recortes de colaboradores tratam de operação, uso e situação cadastral. Uma autoridade individual equivalente por ID ou flag está **[nao verificado]**. (`app/ponto/management/commands/checklist_golive.py:22–30,98–105`, `app/colaboradores/models.py:302–325,369–371`, `app/colaboradores/queries.py:15–65`.)

`empresas_visiveis()` define o universo de empresas da tela de fechamento mensal. Ela retorna empresas ativas e exclui CNPJs com prefixo `11222333`. A classificação individual de teste continua dependendo do filtro do checklist. (`app/colaboradores/queries.py:78–87`, `app/ponto/views.py:1127–1134`, `app/ponto/management/commands/checklist_golive.py:98–105`.)

A máscara preserva `pk`, `empresa_id` e `usuario_id` e grava `COLABORADOR %05d` no nome. O `pk` permite juntar a classificação calculada antes da máscara ao cadastro mascarado. A fonte anterior à máscara é o dump de `juliani` que `sombra.sh` seleciona e restaura. As escritas do carimbo registram metadados da sombra e contagens operacionais, sem lista de colaboradores de teste. A classificação dos candidatos no carimbo de 03/12 está **[nao verificado]**. (`bin/sombra_mascara.py:51–73`, `bin/sombra.sh:213–215,236–267,302–305,400–406`.)

### 2. Diff unificado

O diff exige um insumo externo em `/diff_frota/teste_pre_mascara.json`, com `schema`, `carimbo_sha256` e `classificacao` no formato `[[pk, booleano], …]`. Cada booleano deve vir do lookup `nome__icontains='teste'` aplicado ao cadastro do **mesmo dump**, antes da máscara. O SHA-256 identifica o carimbo conferido pela coleta. A origem dos booleanos no dump exato precisa ser estabelecida na extração. Esse insumo para 03/12 está **[nao verificado]**. (`app/ponto/management/commands/checklist_golive.py:98–105`, `bin/sombra.sh:236–267,302–305`, `intervalo_dia_coleta.py:21–50,455–463` no diff.)

O universo de classificação é o conjunto de IDs com delta, acrescido do `950`. A igualdade das chaves exige uma classificação por ID, inclusive quando dois conjuntos diferentes têm a mesma contagem. O `950` precisa retornar `true` antes da exclusão por empresa. Para cada lado, o comparador também exige que os pares medidos e os barrados por entrega componham exatamente o plano. (`intervalo_dia_coleta.py:40–69,503–509`, `compara.py:245–269` no diff.)

```diff
--- a/intervalo_dia_coleta.py
+++ b/intervalo_dia_coleta.py
@@ -7,10 +7,8 @@
 import sys
 from collections import defaultdict
 from contextlib import redirect_stderr, redirect_stdout
-from io import StringIO
 from pathlib import Path
 from textwrap import dedent
-from types import SimpleNamespace
 from unittest.mock import patch
 
 import compara as C
@@ -20,52 +18,54 @@
     return C.dec(horas) * 60
 
 
-def JUIZ_DIFF(Colaborador, ids):
-    from colaboradores.models import Empresa
-    from config.crons import EMPRESAS
-    from ponto.management.commands.checklist_golive import Command
-
-    # app/config/crons.py:17–18; app/docs/BACKLOG.md:1685,2667
-    empresas = set(Empresa.objects.values_list("pk", flat=True))
-    sinteticas = empresas - set(EMPRESAS)
-    if sinteticas != {1}:
-        C.falha(f"empresas fora do universo do tenant: {sorted(sinteticas)}")
-
-    # 950 testemunha o filtro individual, antes da uniao com empresa 1.
-    candidatos = Colaborador.objects.filter(pk__in=ids | {950})
+def ler_teste_por_id(caminho, carimbo, universo):
+    if not caminho.is_file():
+        C.falha("insumo de teste individual pre-mascara ausente") [nao verificado]
+    prova = C.ler(caminho)
+    if not isinstance(prova, dict) or (
+        prova.get("schema"), prova.get("carimbo_sha256")
+    ) != ("juliani", carimbo):
+        C.falha("proveniencia da classificacao individual divergiu do carimbo da sombra")
+
+    linhas = prova.get("classificacao")
+    if not isinstance(linhas, list):
+        C.falha("classificacao individual fora do formato")
+    for linha in linhas:
+        if (
+            not isinstance(linha, list) or len(linha) != 2
+            or type(linha[0]) is not int or type(linha[1]) is not bool
+        ):
+            C.falha("esperado [colaborador_id, teste_booleano]")
+
+    por_id = C.indice(linhas, lambda linha: linha[0])
+    if 950 not in por_id or not por_id[950][1]:
+        C.falha("testemunha 950 sem classificacao individual positiva de teste") [nao verificado]
+    if por_id.keys() != universo:
+        faltantes = sorted(universo - por_id.keys())
+        extras = sorted(por_id.keys() - universo)
+        C.falha(
+            f"classificados={len(por_id)} universo={len(universo)} "
+            f"faltantes={faltantes} extras={extras}"
+        )
+    return {cid for cid, (_, teste) in por_id.items() if teste} [nao verificado]
+
+
+def JUIZ_DIFF(Colaborador, ids, caminho, carimbo):
+    from colaboradores.queries import empresas_visiveis
+
+    visiveis = set(empresas_visiveis().values_list("pk", flat=True))
+    universo = ids | {950}
+    candidatos = Colaborador.objects.filter(pk__in=universo)
     empresas_por_id = dict(candidatos.values_list("pk", "empresa_id"))
-    faltantes = (ids | {950}) - empresas_por_id.keys()
+    faltantes = universo - empresas_por_id.keys()
     if faltantes:
         C.falha(f"IDs de colaborador ausentes na sombra: {sorted(faltantes)}")
 
-    filtrados = []
-
-    # app/ponto/management/commands/checklist_golive.py:98–105
-    # O comando entrega o lookup. O adaptador troca a raiz Batida pela
-    # relacao Colaborador e conserva o sufixo e o valor recebidos.
-    def filtrar_batidas(*args, **filtros):
-        if args or not filtros or any(not k.startswith("colaborador__") for k in filtros):
-            C.falha("formato do filtro de teste do checklist mudou") [nao verificado]
-        qs = candidatos.filter(**{
-            k.removeprefix("colaborador__"): v for k, v in filtros.items()
-        })
-        filtrados.append(set(qs.values_list("pk", flat=True)))
-        return qs
-
-    batida = SimpleNamespace(objects=SimpleNamespace(count=lambda: 0, filter=filtrar_batidas))
-    comando = Command(stdout=StringIO(), stderr=StringIO())
-    with (
-        patch("ponto.models.Batida", batida),
-        patch.object(comando, "_universo", return_value=(Colaborador.objects.none(), "sonda")),
-    ):
-        comando.handle(modo="min", detalhe=False)
-
-    if len(filtrados) != 1 or 950 not in filtrados[0] or empresas_por_id[950] not in sinteticas:
-        C.falha("testemunha 950 divergiu no filtro individual ou na empresa")
-    excluidos = filtrados[0] | {
-        cid for cid, empresa in empresas_por_id.items() if empresa in sinteticas
+    teste_ids = ler_teste_por_id(caminho, carimbo, universo)
+    excluidos = teste_ids | {
+        cid for cid, empresa in empresas_por_id.items() if empresa not in visiveis
     }
-    return empresas_por_id, excluidos
+    return empresas_por_id, teste_ids, excluidos
 
 
 class Rastro:
@@ -459,7 +459,8 @@
     agora = dt.datetime.fromisoformat(instante)
     if agora.utcoffset() is None:
         C.falha("instante sem fuso")
-    ref = C.referencia("/diff_frota", sha_antes, sha_obra)
+    diretorio_ref = Path("/diff_frota")
+    ref = C.referencia(diretorio_ref, sha_antes, sha_obra)
     if (lado, sha) not in (("antes", sha_antes), ("obra", sha_obra)):
         C.falha("lado e sha divergentes")
 
@@ -500,7 +501,9 @@
             if selo.get("SOMBRA_STATUS") != "OK":
                 C.falha("carimbo sem OK")
             ids = {par[1] for par in ref["deltas"]}
-            empresas_por_id, excluidos = JUIZ_DIFF(Colaborador, ids)
+            empresas_por_id, teste_ids, excluidos = JUIZ_DIFF(
+                Colaborador, ids, diretorio_ref / "teste_pre_mascara.json", carimbo,
+            )
             for par in sorted(ref["deltas"]):
                 emp, cid, _, _ = par
                 if empresas_por_id[cid] != emp:
@@ -530,7 +533,7 @@
 
     return {
         "lado": lado, "sha": sha, "carimbo": carimbo, "instante": instante,
-        "plano": plano, "excluidos": sorted(excluidos),
+        "plano": plano, "teste_ids": sorted(teste_ids), "excluidos": sorted(excluidos),
         "entregues": entregues, "medidas": medidas,
     }
 
--- a/compara.py
+++ b/compara.py
@@ -242,10 +242,18 @@
             lado, sha, carimbo, instante,
         ):
             falha(f"proveniencia da coleta divergiu no lado {lado}")
+        testes = set(obj["teste_ids"]) [nao verificado]
+        if 950 not in testes: [nao verificado]
+            falha(f"testemunha 950 sem classificacao individual de teste no lado {lado}") [nao verificado]
+        if testes - set(obj["excluidos"]): [nao verificado]
+            falha(f"colaborador de teste fora das exclusoes no lado {lado}") [nao verificado]
+
+    if a["teste_ids"] != o["teste_ids"]:
+        falha("classificacao individual de teste divergiu entre arvores") [nao verificado]
 
     if a["excluidos"] != o["excluidos"]:
         diferenca = set(a["excluidos"]) ^ set(o["excluidos"])
-        falha(f"classificacao de teste divergiu entre arvores: {sorted(diferenca)}") [nao verificado]
+        falha(f"exclusoes divergiram entre arvores: {sorted(diferenca)}")
     plano = preparar(ref["deltas"], set(a["excluidos"]))
     if a["plano"] != o["plano"] or emitir_plano(plano) != a["plano"]:
         falha("amostra coletada divergiu da referencia preparada")
@@ -268,6 +276,7 @@
         "carimbo_sha256": carimbo, "instante": instante,
         "carimbo_original_sha256": ref["carimbo"], "instante_original": ref["instante"],
         "residuo_referencia": 28, "excluidos_ids": a["excluidos"],
+        "teste_ids": a["teste_ids"],
         "entregues_barradas": {"antes": sorted(ea), "obra": sorted(eo)},
     })
 
```

### 3. Contraexemplos

- **Testemunha excluída só pela empresa.** Com `[950, false]` e a empresa do `950` fora de `empresas_visiveis()`, a coleta aborta antes de montar o plano. Com `[950, true]` e empresa visível, o `950` entra em `teste_ids` e é excluído pelo filtro individual. Conferi os dois casos em memória. (`intervalo_dia_coleta.py:40–42,56–68` no diff.)
- **Contagem igual com universo trocado.** Se o universo esperado for `{504, 826, 950, 1023}` e o insumo trocar `826` por `999`, a coleta aborta com `classificados=4 universo=4 faltantes=[826] extras=[999]`. A igualdade é por ID. (`intervalo_dia_coleta.py:43–49` no diff.)
- **Limite do diff.** Um arquivo extraído de outro dump e rotulado com o hash esperado pode passar se tiver as mesmas chaves e trouxer `950=true`. A validação confere o vínculo declarado com o carimbo. A extração pré-máscara é a evidência da classe de cada ID. Em 03/12, a classificação individual e o resultado da nova rodada estão **[nao verificado]**. (`intervalo_dia_coleta.py:21–50` no diff, `bin/sombra.sh:236–267,302–305`, `app/docs/RELATO.md:484`.)

## 04/12 02:29 · sessao 2e66cd8ce09b · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: rodar o RED-CERTO na sessão | onde: app/core/tests/test_smoke_feriado_chromium_encerramento.py:90

O cenário `dois-erros-cdp` espera pelos dois comandos Fetch e envia as duas rejeições distintas no mesmo lote. O subteste exige o motivo `Fetch rejeitado pelo CDP` no JSON e em um único evento `fim`, seguido do `exit` por `SIGTERM`. [chromium_cdp_de_teste.py:71](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/chromium_cdp_de_teste.py:71), [test_smoke_feriado_chromium_encerramento.py:90](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:90), [assertivas:104](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:104)

**RED esperado.** `MUT_ULTIMO_ERRO_VENCE` troca `if (encerrando || motivoFalha !== undefined) return;` por `if (encerrando) return;`. As duas rejeições agendam suas chamadas a `falha` antes de `publica`. Com a guarda atual, prevalece o primeiro erro. Com o mutante, `Segunda resposta Fetch recusada pelo CDP` sobrescreve o motivo e derruba a igualdade do JSON. A conferência foi por leitura. [guarda:49](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:49), [processamento CDP:64](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:64), [assertiva:104](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:104)

Conferi em Python a ordem e o lote dos dois erros. O diff tem **0** adições de `try`, `except`, `catch` ou `timezone.now`. GREEN e RED-CERTO estão [nao verificado] nesta cópia, onde `node` estava ausente do `PATH`. [duplo CDP:71](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/chromium_cdp_de_teste.py:71), [subteste:90](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:90)

```text
SMOKE-CHROMIUM-ENCERRA-0 c5: cobre a precedência do primeiro erro CDP

LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:52, testemunha=JSON e fim único em app/core/tests/test_smoke_feriado_chromium_encerramento.py:104, RED=dois-erros-cdp contra MUT_ULTIMO_ERRO_VENCE [nao verificado], quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582, juizes novos=0, padrao=n/a (instrumento)
```

## 04/12 02:24 · sessao 2eb3f4d651e9 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter a classificacao individual de teste por ID para o mesmo carimbo | onde: bin/sombra_mascara.py:66

### 1. Por que a sonda parou

**O universo foi mal derivado pelo guarda.** `JUIZ_DIFF` consulta todos os PKs de `Empresa` no schema `juliani`, subtrai `config.crons.EMPRESAS = (2, 3, 4)` e só aceita o resto exato `{1}`. O resto observado foi `{1, 20, 21, 29}`. A tupla é o recorte dos crons por empresa. A ocorrência de `compara.py:25` aponta para o `raise` de `C.falha`, chamado pelo coletor ainda na fase `antes`, antes de medir qualquer par. (`app/config/crons.py:10–18,29–33`, `intervalo_dia_coleta.py:23–32,489–503,509–528`, `compara.py:24–34`, `err.txt:1–3`.)

**A autoridade para visibilidade é `empresas_visiveis()`**, usada pela tela de fechamento mensal. Ela consulta as empresas ativas e exclui os CNPJs de diagnóstico. O isolamento do tenant vem do schema `juliani`, conferido na própria sessão. A classificação de visibilidade das quatro empresas no carimbo de 03/12 está **[nao verificado]**. (`app/colaboradores/queries.py:78–87`, `app/ponto/views.py:1127–1134`, `app/config/settings/saas.py:34–38`, `intervalo_dia_coleta.py:489–497`, `err.txt:1–3`.)

**O coletor mede as empresas dos pares do plano.** O comparador lê os dois dumps, exige a mesma empresa para cada colaborador e competência e retém os pares com delta. O coletor confere a empresa atual, monta a amostra e chama o motor em leitura para a empresa e o colaborador de cada par cuja competência não foi entregue. A lista do erro veio da consulta de cadastro, antes dessa seleção. As empresas efetivamente presentes no plano daquela rodada estão **[nao verificado]**. (`compara.py:104–132,137–184`, `intervalo_dia_coleta.py:29–32,261–265,502–528`.)

### 2. Correção do guarda de empresas

O diff usa a autoridade de visibilidade e mantém a validação individual do `checklist_golive`. O comparador continua exigindo, em cada lado, que os pares medidos mais os barrados por entrega correspondam exatamente ao plano. Para cada par medido, a soma diária conciliada tem de ser exatamente igual ao total do motor nos quatro campos. (`app/colaboradores/queries.py:78–87`, `app/ponto/management/commands/checklist_golive.py:98–105`, `compara.py:8–12,212–233,246–261`.)

```diff
--- a/logs/INTERVALO-PRE-ASSINALADO-CONTRATO/dia3_sombra/intervalo_dia_coleta.py
+++ b/logs/INTERVALO-PRE-ASSINALADO-CONTRATO/dia3_sombra/intervalo_dia_coleta.py
@@ -21,17 +21,12 @@
 
 
 def JUIZ_DIFF(Colaborador, ids):
-    from colaboradores.models import Empresa
-    from config.crons import EMPRESAS
+    from colaboradores.queries import empresas_visiveis
     from ponto.management.commands.checklist_golive import Command
 
-    # app/config/crons.py:17–18; app/docs/BACKLOG.md:1685,2667
-    empresas = set(Empresa.objects.values_list("pk", flat=True))
-    sinteticas = empresas - set(EMPRESAS)
-    if sinteticas != {1}:
-        C.falha(f"empresas fora do universo do tenant: {sorted(sinteticas)}")
+    visiveis = set(empresas_visiveis().values_list("pk", flat=True))
 
-    # 950 testemunha o filtro individual, antes da uniao com empresa 1.
+    # A testemunha valida o filtro individual, qualquer que seja a empresa.
     candidatos = Colaborador.objects.filter(pk__in=ids | {950})
     empresas_por_id = dict(candidatos.values_list("pk", "empresa_id"))
     faltantes = (ids | {950}) - empresas_por_id.keys()
@@ -60,10 +55,10 @@
     ):
         comando.handle(modo="min", detalhe=False)
 
-    if len(filtrados) != 1 or 950 not in filtrados[0] or empresas_por_id[950] not in sinteticas:
-        C.falha("testemunha 950 divergiu no filtro individual ou na empresa")
+    if len(filtrados) != 1 or 950 not in filtrados[0]:
+        C.falha("checklist_golive nao confirmou a testemunha de teste 950") [nao verificado]
     excluidos = filtrados[0] | {
-        cid for cid, empresa in empresas_por_id.items() if empresa in sinteticas
+        cid for cid, empresa in empresas_por_id.items() if empresa not in visiveis
     }
     return empresas_por_id, excluidos
 
```

**A rodada completa segue bloqueada pela evidência individual.** A construção da sombra completa troca os nomes por `COLABORADOR <id>`, e o checklist procura `teste` no nome. Se a testemunha `col950` estiver com o nome produzido pela máscara, o guarda individual falha antes do plano. O anexo registra a falha anterior, portanto o resultado desse segundo guarda em 03/12 está **[nao verificado]**. (`bin/sombra.sh:255–267`, `bin/sombra_mascara.py:51–68`, `app/ponto/management/commands/checklist_golive.py:98–105`, `intervalo_dia_coleta.py:43–68,502–509`, `err.txt:1–3`.)

### 3. Contraexemplo

**Empresa ou colaborador real indevidamente incluído ou excluído em 03/12: [nao verificado].** O caso concreto que impede relaxar o guarda é `col950`, a testemunha de teste. Se a empresa dele for visível, o nome estiver mascarado e ele tiver um delta elegível nos dumps, a visibilidade sozinha deixa esse candidato passar para a seleção. A combinação dessas condições no carimbo da rodada está **[nao verificado]**. (`intervalo_dia_coleta.py:34–39,43–68`, `bin/sombra_mascara.py:63–68`, `compara.py:112–132,169–180`.)

## 04/12 02:16 · sessao f4b0faf37175 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: tratar EIO na validação da nascente da ETIQUETA e distinguir tabela auxiliar de retomada da grade | onde: bin/gerar_inventario.py:234, bin/placar_grade.py:103

Os dois casos exatos do ver_c3 passaram nas sondas em memória. Suíte, DIFF DP, lista, `nascentes.md`, grade e foto de ensaio deram **75**, com diagnóstico da fonte e retenção simulada de bytes e mtimes, tanto para `EIO` em `stat` quanto para `ENOENT` em `stat` seguido de `EIO` em `lstat`. Links quebrados simulados também deram 75. Na grade da cópia usada como grade atual e como foto, linha em branco e texto avulso antes de `TIPO-NA-FONTE` deram **75**, com rejeito na linha 104. O gerador usa o mesmo `ler_linhas` do PLACAR para ambas as entradas. [bin/gerar_inventario.py:100] [bin/gerar_inventario.py:131] [bin/gerar_inventario.py:144] [bin/gerar_inventario.py:314] [bin/gerar_inventario.py:424] [bin/placar_grade.py:69] [bin/tests/test_inventario_gerador.sh:386] [app/docs/GRADE-MESTRA.md:104] [nao verificado]

1. **Uma fonte obrigatória ainda escapa do rc 75.** Injetei `EIO` em `stat` de `app/ponto/janelas.py`, referenciado por uma ETIQUETA da cópia. A chamada real de `ler_casos` saiu com **rc 1 e traceback**. A pré-checagem em `resolve()`/`is_file()` antecede `ler_texto`, por onde passaria o tratamento de metadados. A falha ocorre antes da promoção. [app/folha/tests/test_inventario_folha.py:294] [bin/gerar_inventario.py:234] [bin/gerar_inventario.py:552] [bin/gerar_inventario.py:574]
2. **Tabela auxiliar legítima gera falso rejeito.** Duas seções com cabeçalho de obras repetido e EOF sem linha em branco deram **2 obras e zero rejeitos**. Mantive essas duas seções e acrescentei, após uma linha em branco, a tabela válida `| métrica | valor |`, `|---|---|`, `| linhas | 1 |`, também sem linha em branco no EOF. A c3 leu as duas obras com zero rejeitos. A c4 emitiu `métrica: tabela interrompida`, e o inventário devolveu **75** tanto na grade quanto na foto. O primeiro cabeçalho auxiliar é confundido com uma retomada da tabela de obras. [bin/placar_grade.py:81] [bin/placar_grade.py:91] [bin/placar_grade.py:103] [bin/gerar_inventario.py:314] [bin/gerar_inventario.py:424]

**Compatibilidade em bytes.** Comparei em memória a c4 com a c3 reconstruída pela reversão do delta fornecido, fixando hora e SHA. Todos os pares tiveram rc 0, stderr vazio e igualdade byte a byte. Rodei também as asserções Bash do selo do PLACAR com as fixtures em memória. As 16 chamadas da CLI e os 17 arquivos de ensaio coincidiram entre as versões. [app/docs/GRADE-MESTRA.md:12] [bin/placar_grade.py:251] [bin/placar_grade.py:259] [bin/tests/test_placar_grade.sh:23] [bin/tests/test_placar_grade.sh:207] [nao verificado]

| Chamada | Arquivo comparado | Stdout comparado |
|---|---|---|
| `--placar` e `relato.sh:112` | 5.090 B, SHA-256 `290c97de92cf3c754c6343bc33f7b5aa226a417bf89ca0605752c16d31379da2` | 55 B. [bin/placar_grade.py:291] [bin/relato.sh:112] |
| `--cabecalho` | 285.572 B, idêntico à grade original, SHA-256 `c83037945c60e95dff165d71e97be63dcfda24d9261c7316bf8f106b77306342` | 58 B. [bin/placar_grade.py:213] |
| `--conferir` | Mesmos 285.572 B da grade original | 103 B. [bin/placar_grade.py:230] |
| `test_placar_grade.sh` | 17 arquivos de ensaio idênticos | 502 B, SHA-256 `1d60b403a296a0fd6687ad8cefd774ccf413cea49648b4b8a6a1fbbe5cf6b6fa`. [bin/tests/test_placar_grade.sh:220] |

**Mutantes e LEI-AKITA.** Os dois mutantes caíram pelo comportamento, em ensaios isolados. Tratar `modo is None` como ausência e remover o `nao.append` produziram, cada um, **`(0, False)`** diante da asserção **`(75, True)`**. O delta fornecido acrescenta **zero cláusulas `except`** e três usos de `suppress`. A linha do corpo traz os seis campos exigidos, e `padrao=n/a (instrumento)` passou no predicado do selo para os três caminhos do delta. [bin/gerar_inventario.py:104] [bin/placar_grade.py:103] [bin/tests/test_inventario_gerador.sh:144] [bin/tests/test_inventario_gerador.sh:386] [bin/tests/test_inventario_gerador.sh:400] [corpo.txt:5] [CLAUDE.md:57] [bin/tests/test_lei_akita.sh:337] [nao verificado]

Vínculo da cópia com os objetos Git, foto oficial de 17/11, produção e reexecução integral do selo do INVENTARIO-GERADOR nesta verificação [nao verificado].

_10136 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
