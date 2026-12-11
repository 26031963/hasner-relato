# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 15:27** · publicado em **11/12/2026 15:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 15:27 · sessao e38ea83ead66 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: testar a PK legada e o fechamento duplo | onde: app/chamados/services/fabrica_da_celula.py:466

**1. Terceira aquisição com TXT vigente — coberta.** O teste exige A → C → B, uma consulta a K6 em `(B, 12, 2026)`, baixa do evento, preservação de `(2, 'erro anterior')`, zero falhas e nenhuma emissão. O teste irmão exige uma pauta de 60 min com B aberta. Rodei a fábrica da candidata em memória, com dublês. Com `range(limite - 1)`, a sequência foi `[1, 3]` e K6 ficou sem chamada. Mantendo a chamada a K6 e removendo seu veto, a fábrica emitiu uma pauta com TXT vigente. Cada mutação viola uma asserção do teste. Concorrência real em PostgreSQL [nao verificado]. `app/chamados/services/fabrica_da_celula.py:438` `app/chamados/services/fabrica_da_celula.py:456` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:564` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:578` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:588`

**2. Unidade da pauta — correta para cabeças emitidas pela c10, com dois contraexemplos.** A chave usa a âncora do colaborador, a PK do vínculo e o piso. Dia, competência e minutos cadastrados ficam no corpo. Os testes cobrem dois dias elegíveis com a mesma chave, replay, mudança de competência, troca de vínculo e pisos de 15 e 60 no mesmo vínculo. Para uma cabeça com um só carimbo de fechamento, a candidata reabre a mesma PK somente em dia civil posterior. Às 02h30 UTC de 09/11 ainda é 08/11 em São Paulo. O teste de pauta feita cobre dia anterior, igual e posterior, além do replay. O de cancelada cobre o dia posterior e o replay. `app/chamados/services/fabrica_da_celula.py:464` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:224` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:242` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:252` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:265` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:280` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:300` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:315` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:30`

- **PK legada.** O texto anterior começa com `[vínculo #8, competência …]`. A c10 exige `[vínculo #8]`. Com uma cabeça anterior na PK 42, a fábrica em memória emitiu a PK 43 para o mesmo vínculo e piso, sem chamar o reacendimento da 42. Existência dessas pautas em produção [nao verificado]. `x_diff_c8_c10.patch:40` `app/chamados/services/fabrica_da_celula.py:466` `app/chamados/services/fabrica_da_celula.py:473`
- **Cancelada e depois feita.** A porta `feita` aceita a PK de uma cancelada, e `marcar_feita` permite ao destinatário gravar `feito_em` nessa linha. Reproduzi com os serviços em memória: cancelamento local em 08/11, gravada como feita em 10/11, fato em 09/11. A c10 usa o carimbo de cancelamento e reabre a PK com um fato anterior ao último fechamento gravado. Ocorrência em produção [nao verificado]. `app/pautas/views.py:99` `app/pautas/services.py:256` `app/pautas/services.py:307` `app/pautas/services.py:323`

**3. Chamador, trilha e contador.** O único chamador de produção localizado para `reacender_pelo_sistema` é a fábrica de intervalo. Os demais usos são os testes diretos. Os outros chamadores de `_trilha` mantêm o padrão `estrito=False`. No reacendimento, a trava da linha, a atualização da mesma PK, a trilha estrita e a relavra estão no mesmo `atomic`. Motivo, dia e os carimbos antes e depois ficam todos em `valor_depois`. `valor_antes` fica nulo. `usuario` recebe o autor original da pauta, que pode ser o superusuário escolhido para assinar a emissão. Na execução via `manage.py`, `ator` identifica o comando do sistema. A tela genérica de auditoria exibe `usuario`. São essas as ressalvas de autoria e de representação do antes/depois para a LEI-AKITA 7. `app/chamados/services/fabrica_da_celula.py:475` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:34` `app/pautas/services.py:72` `app/pautas/services.py:303` `app/pautas/services.py:422` `app/core/observ.py:22` `app/core/observ.py:112` `app/core/observ.py:138` `app/templates/core/log_auditoria.html:58` `CLAUDE.md:26`

`lavrar` é o escritor canônico do contador. Reconta pautas vivas não lidas e atrasadas. Como `marcar_feita` também grava `lido_em` e o reacendimento preserva esse campo, uma pauta feita volta à lista de vivas com a leitura anterior. O `0 → 1` do teste é o caso de uma cancelada ainda não lida. O teste de falha na trilha exige a propagação do erro e a preservação do cancelamento e do contador. `app/pautas/services.py:269` `app/pautas/services.py:312` `app/pautas/services.py:397` `app/pautas/tests/test_contract_um_escritor.py:19` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:30` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:47`

**4. m6 — o FAIL mata pelo motivo certo.** Com as duas guardas alteradas, a segunda rodada alcança o serviço com a pauta já viva. O mutante grava outra trilha de reacendimento para a mesma PK. O `2 != 1` é a contagem dessas trilhas. Reproduzi em memória o teste de cancelamento da candidata com o serviço mutado. As duas chamadas também gravaram duas trilhas, e o `.get()` do teste levantou `MultipleObjectsReturned`. Esse é um efeito do mutante. O traceback exato do ERROR no recorte [nao verificado]. O `ValueError` de hora também consta na execução verde e é esperado pelos testes de cadastro malformado. `x_recorte_c10.txt:10` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:190` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:323` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:405` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:34` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:40`

**Mutante sobrevivente.** Em `app/pautas/services.py:308`, troque a guarda por esta. A mudança reabre canceladas no próprio dia local de cancelamento. Os dois testes de `pautas` passaram em memória, e o caso adicional reproduziu a reabertura indevida. Os casos de data igual ou anterior do módulo `chamados` usam uma pauta feita, para a qual a guarda mutada mantém o resultado. Execução do mutante nos 27 testes Django [nao verificado]. `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:21` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:30` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:47` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:300`

```diff
-    if fechamento is None or dia <= timezone.localdate(fechamento):
+    if (fechamento is None or dia < timezone.localdate(fechamento)
+            or (dia == timezone.localdate(fechamento) and pauta.cancelado_em is None)):
```

**5. Escopo.** O diff implementa o ramo (b), sem ramo SDF por empresa ou texto. O molde 157, com 720 min e pausa zero, exige 60 min de intrajornada indenizada no motor existente e pauta ao DP. O caminho novo consulta o K6 da empresa relida antes de ler o previsto ou criar/reacender pauta. Com TXT vigente, a baixa é da fila. O teste de lote misto conserva `tentativas` e `erro` do evento exportado. O diff fornecido preserva `GUARDA_COMPETENCIA`, a porta financeira da REGEN e o catálogo de juízes. A competência impressa na pauta é a da primeira emissão, e o K6 do reacendimento julga o dia que disparou a reabertura. `x_aval_0912.txt:1` `x_diff_base_c10.patch:1` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:136` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:383` `app/chamados/services/fabrica_da_celula.py:391` `app/chamados/services/fabrica_da_celula.py:456` `app/chamados/services/fabrica_da_celula.py:479` `app/core/juizes.py:352`

O leitor estrito propaga cadastro malformado. O `ValidationError` capturado é a resposta do validador de piso. Na borda, o consumidor registra traceback, deixa os eventos da data pendentes, incrementa a tentativa e contabiliza a falha no resumo. A emissão inicial usa `escrever`, cuja trilha preexistente é best-effort. Nesse caminho, a falha da auditoria pode ser registrada sem impedir a baixa do evento. O reacendimento usa trilha estrita. `app/ponto/juiz_batida.py:158` `app/chamados/services/fabrica_da_celula.py:412` `app/escala/models.py:592` `app/chamados/reconciliador.py:1615` `app/chamados/reconciliador.py:1630` `app/pautas/services.py:203` `app/pautas/services.py:313` `app/pautas/services.py:422` `app/core/observ.py:94`

**6. Quem mais lê.** O cron chama o comando que mostra falhas, adiamentos, pendentes e mortos. A aba do DP, o badge da navbar e a API do copiloto leem a pauta ou o contador. A foto E4B lê pautas ancoradas e o contador do DP. O juiz da batida, o motor v2, o calculador e `diff_calculador` continuam chamando `intervalo_cadastrado` no modo padrão. A fábrica de intervalo é a única chamada de produção localizada que pede a leitura estrita. `app/config/crons.py:394` `app/chamados/management/commands/consumir_eventos_celula.py:31` `app/pautas/views.py:29` `app/pautas/context_processors.py:23` `app/api/views_mensageria.py:1329` `app/chamados/services/foto_e4b.py:302` `app/ponto/juiz_batida.py:374` `app/ponto/juiz_batida.py:416` `app/ponto/motor_calculo_v2.py:935` `app/ponto/calculador/periodo.py:514` `app/ponto/calculador/alimentacao.py:471` `app/ponto/calculador/alimentacao.py:579` `app/ponto/management/commands/diff_calculador.py:170` `app/chamados/services/fabrica_da_celula.py:412`

Os dez blobs da cópia conferem com os índices do diff fornecido. Os 27 testes OK são do recorte anexado. Minha execução foi em memória, com dublês. Identidade do commit inteiro e competência, TXT, pauta e pagamento efetivos da pk 590 em produção [nao verificado]. `x_diff_base_c10.patch:1` `x_recorte_c10.txt:1` `x_aval_0912.txt:1` [nao verificado]

## 11/12 15:27 · sessao fd8edc14da11 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: subir ao Ronald as duas opcoes de atribuicao da lacuna 15 | onde: app/ponto/motor_calculo_v2.py:2009

**Nenhuma das regras lidas escolhe o período que recebe o déficit.** Para o caso 15, a matriz fixa **T 480, HE50/100 0/0, dobra 0 e I 60/30** no dia. São 510 minutos entre as pontas, 30 gozados e 30 suprimidos dos 60 devidos. O aval remete à INTERVALO a escolha do destinatário, que segue em aberto. [x_matriz_r.md:44] [x_aval_1525.txt:1] [x_laco_p7_r.md:10–12]

### 1. Leis e cortes candidatos

| Candidata | Leitura |
|---|---|
| CLT art. 71, § 4º | **Não responde porque** fixa a indenização do tempo suprimido, com acréscimo de 50%, sem definir em qual objeto `PeriodoCalculo` lançar o valor. Leitura pela regra reproduzida na cópia. [app/docs/LEIS.md:79] [app/ponto/tests/test_o280_bateria_da_lei.py:1393–1402] |
| L-031 | **Não responde porque** a flag decide a exigibilidade e limita a indenização ao suprimido. A lei não escolhe o bloco destinatário. [app/docs/LEIS.md:79] [app/docs/PROMPTS.md:3419] |
| L-032 | **Não responde porque** manda descontar o intervalo cadastrado e reconhecer a batida dentro do envelope como pausa. A regra não distribui o déficit entre blocos. [app/docs/LEIS.md:80] |
| Célula soberana, L-020 e L-085 | **Não respondem porque** o DNA congelado fixa os marcos e o juiz fixa o dia da jornada. Os dois vãos podem pertencer ao mesmo dia sem que se saiba qual período recebe a indenização. [app/docs/LEIS.md:71,117] [CLAUDE.md:125–132] [app/docs/CORTES.md:665] |
| L-088, L-091 e L-115 | **Não respondem porque** tratam, respectivamente, de falta e furo, do regime definido pela geometria e do papel posicional da última batida. [app/docs/LEIS.md:120,124,153] |
| Juiz único e L-002 | **Não respondem porque** o corte dá a `calcular_periodo` a pergunta sobre o valor do par e manda ler o dia pelo `data_turno`. Unificar a autoridade não define a imputação entre pares. [app/docs/LEIS.md:60] [app/docs/CORTES.md:403] [.claude/skills/estrutural/SKILL.md:11–14] |
| Escritor único, L-007 e L-095 | **Não respondem porque** exigem uma escrita canônica e uma lavra financeira por dia, consumida pelos leitores. O período em que o escritor lança a intra segue em aberto. [app/docs/LEIS.md:65,113] [CLAUDE.md:26–28] |
| Lâmpada 4a, L-061 e corte do miolo | **Não respondem porque** a ata publica os marcos de saída e retorno, aciona a pergunta e dá consequência à validação do dia. Isso resolve o reconhecimento da pausa, sem escolher o período que recebe o déficit. [app/docs/LEIS.md:95] [app/docs/CORTES.md:424] [.claude/skills/crons-e-tabuleiro/SKILL.md:11–15] |
| Contrato V2 da INTERVALO, complemento 0912 e O114/O119/O177 | **Não respondem porque** tratam do desconto, do intervalo batido curto, do mínimo diário, da flag, da pendência ao DP e da leitura das duas pausas. Nenhum desses critérios atribui o déficit a um bloco. [app/docs/BACKLOG.md:1395,1406,1616,2863] [app/docs/PROMPTS.md:3651] [x_laco_p7_r.md:10–12] |
| L-086, L-097, cortes de dobra e K1 | **Não respondem porque** definem quando dobra, como o suprimido já apurado sai da HE100 e, no K1, o resultado de **440 de dobra + 30 de intra** daquela figura. Não definem onde lançar os 30 quando há dois vãos. [app/docs/LEIS.md:115,118] [app/docs/BACKLOG.md:2128,2337] [app/docs/PROMPTS.md:2956,3016] |
| L-110, L-117 e rito do despacho | **Não respondem porque** a regra escrita é a referência, e uma lacuna real sobe com duas opções e seus custos. O comportamento atual do motor não encerra a escolha. [app/docs/LEIS.md:136,138] [CLAUDE.md:174–184,199–202] |

### 2–3. As duas opções do anexo

Os três blocos de trabalho são **08–12, 12:15–14 e 14:15–16:30**, com **T 240/105/135**. Na figura sem feriado, ambas as opções mantêm **HE50/100 0/0 e dobra 0 em cada bloco**. A comparação distribui os **30 minutos indenizados**. Os **60 devidos** são o total do dia. [x_matriz_r.md:44] [x_laco_p7_r.md:10–12]

| Opção | Lançamento e custo |
|---|---|
| **A. Lançar cada déficit no período que sucede sua janela** | **I indenizado por bloco 0/15/15.** A apuração precisa transportar a identidade de cada janela até o escritor. A releitura precisa consumir a atribuição publicada, pois hoje reescreve I. Os leitores da dobra por período recebem a partição em dois blocos. O risco é perder a associação janela–bloco ou aplicar o mínimo diário inteiro a cada vão. Na variante com os mesmos três blocos diurnos sujeitos à dobra, a função atual daria **HE100 de feriado 240/90/120**. [x_laco_p7_r.md:10–12] [app/ponto/calculador/periodo.py:747–771] [app/ponto/motor_calculo_v2.py:793–812,1994–2015,3268–3293] | [nao verificado]
| **B. Lançar todo o déficit no período que sucede o último vão** | **I indenizado por bloco 0/0/30.** O escritor precisa identificar o último vão reconhecido, e a releitura precisa preservar o lançamento único. Os leitores da dobra por período passam a receber os 30 em um bloco. O custo é conferir a HE100 de feriado e sua parcela noturna por bloco, pois a dedução pode atingir outro trecho. Na mesma variante diurna, a função atual daria **HE100 de feriado 240/105/105**. [x_laco_p7_r.md:10–12] [app/ponto/calculador/periodo.py:747–771] [app/ponto/motor_calculo_v2.py:793–812,1994–2015] |

A HE comum do Comercial mensal usa a **soma** do suprimido por dia. `DiaPago`, o fechamento mensal e o TXT também somam ou leem a intra agregada. Mover os mesmos 30 minutos entre blocos do mesmo dia preserva esses totais. A dobra do motor, a promoção da folga-feriado e o vigia do export recebem I por período. Na variante diurna acima, a partição muda e a dobra soma **450** nas duas opções. Impacto em produção e censo completo dos leitores [nao verificado]. [app/ponto/motor_calculo_v2.py:1994–2015,2038–2056,3700–3715] [app/ponto/services/dia_pago.py:139–156,197–210] [app/ponto/services/fechamento.py:1200–1210,1243] [app/folha/porta_export.py:344–366] [app/folha/export.py:462]

### 4. O que faz o código da cópia

- **Marcos — `975–985`.** Se o **template** tem quatro marcos internos, a guarda pula o mapa de DNA na consulta do juiz. A montagem Comercial repete a guarda, embora a ata ainda possa fornecer os papéis e as duas pausas. Quando o template diverge do DNA congelado e comanda o pareamento, há divergência da L-020. Os marcos vivos do template do caso 15 estão [nao verificado]. [app/ponto/motor_calculo_v2.py:515–554,717–769,975–985] [app/ponto/turnos.py:1513–1523] [app/docs/LEIS.md:71]
- **Intra no Comercial.** Se a montagem entregar **um** período `08–16:30` com as duas pausas internas, o ramo desconta **30**, calcula **T 480** e, com mínimo de **60**, grava **I indenizado 30 nesse único período**. Ele calcula por par e grava sem ler `intervalo_indenizavel`. Com a flag verdadeira do caso 15, essa omissão não muda os 30 nessa leitura condicional. Com a flag falsa do controle do caso 12, a matriz registra **30 em vez de 0**. O lançamento no sucessor que existe no Partido usa o mínimo diário dentro do laço dos vãos. É comportamento daquele ramo, sem corte que o torne resposta geral. [app/ponto/adaptador_motor.py:79–82] [app/ponto/motor_calculo_v2.py:925–935,2058–2084,3268–3293,3525–3551] [x_matriz_r.md:44,61,64]
- **Dobra — `774–812` e `1994–2015`.** O escritor lê a base e o suprimido já gravado de cada período. A função tira primeiro do diurno do próprio período, depois do diurno dos demais e por fim do noturno. Isso executa a dedução da dobra, mas deixa a escolha do destinatário a cargo de quem escreveu I antes. [app/docs/PROMPTS.md:2956] [app/ponto/motor_calculo_v2.py:774–812,1994–2015]

O resultado mensal do caso 15 pela porta normal, a identidade da cópia com o hash informado e os efeitos em produção seguem [nao verificado]. [x_matriz_r.md:64]

## 11/12 15:27 · sessao bde82703d719 · - · - · origem=Ronald (tmux)

Nenhuma candidata lida escolhe o `PeriodoCalculo` destinatário do déficit. L-031/L-032 e o §4 fixam exigibilidade, desconto e indenização do suprimido. O contrato V2 e o complemento 0912 fixam o tratamento do intervalo curto. L-020 e L-085 fixam o DNA e o dia. O juiz único define a autoridade pelo par. L-007/L-095 fixam publicação e lavra. A lâmpada 4a fixa a fonte dos fatos e sua leitura. O corte de feriado fixa a prioridade de abatimento, e K1 fixa `440 + 30` para a própria figura. [app/docs/LEIS.md:65,71,79–80,110,113,115] [app/docs/CORTES.md:403,424,658,665] [app/docs/BACKLOG.md:2128,2337,2863] [app/docs/PROMPTS.md:2956,3419,3651,3667] [CLAUDE.md:126–132] [.claude/skills/crons-e-tabuleiro/SKILL.md:11–15] [x_laco_p7_r.md:10–12]

As duas opções do anexo, aplicadas aos três blocos físicos `240/105/135`, distribuem I indenizado `0/15/15` ou `0/0/30`. O Comercial soma I no limite diário, enquanto a dobra lê I de cada par. Em controle hipotético de três períodos diurnos com dobra, seguem `240/90/120` e `240/105/105`, ambos somando 450. A primeira opção requer a identidade de cada janela até a escrita e corre risco de associação ou contagem incorreta. A segunda requer provar os efeitos de concentrar I na HE e na dobra de cada bloco. A rubrica diária I conserva os 30 se só mudar sua distribuição. [x_matriz_r.md:44] [x_laco_p7_r.md:10–12] [app/ponto/motor_calculo_v2.py:793–812,2002–2015,2038–2056,3700–3715] [app/ponto/services/dia_pago.py:197–210] [nao verificado]

A cópia escolhe marcos do template quando o template declara intervalo 2, e o mapa alternativo transporta só quatro marcos apesar de o DNA congelar os dois pares. O114 identifica esse contorno e registra sua retirada em outra fatia. A rotina de dobra consome a intra já escrita por par, e o Comercial grava a diferença no objeto que contém as pausas reconhecidas. A flag segue sem leitura nesse cálculo, de modo que acertar o total com `True` não prova a regra do cadastro. O resultado mensal do caso 15 permanece [nao verificado]. [app/ponto/motor_calculo_v2.py:925–935,975–985,1994–2015,3530–3550] [app/escala/utils.py:85–109,112–147] [app/ponto/management/commands/gerar_celulas.py:89–103] [app/docs/PROMPTS.md:343] [x_matriz_r.md:64]

## 11/12 15:26 · sessao 0996fecde4a3 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Corrigi as duas fixtures da F9. A escala agora tem `descricao`, e o retrato usa o instante fixo `_ts(D, 21)` em `lavrado_em`. [Teste da lavra](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/ponto/tests/test_contract_competencia_lavrada.py:118) · [Teste da fila](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/chamados/tests/test_competencia_paga_f7_fila.py:114) [nao verificado]

As sondas com dublês rejeitaram os cinco sobreviventes nas asserções existentes. **M1b** duplica a consulta, **M2b** troca `barrados_lavra`, **M2** sobrescreve a fonte da trilha, **mx13** oferece o link ao usuário recusado pelo GET e **mx6** suprime a fonte na mensagem final. [Resultados por asserção](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:9)

O `r.md` reúne o comando com os 12 labels e os 20 patches da F8, todos conferidos com `git apply --check`. Os 43 testes auxiliares passaram. O recorte Django ficou **[nao verificado]** porque a execução local parou ao importar `django.core`. A certificação no CI fica com o Code e o opus. [Entrega](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:17) [nao verificado]

## 11/12 15:26 · sessao c8cd82c1661a · - · - · origem=Ronald (tmux)

Não há destinatário geral escrito para o déficit. A L-031 decide se indeniza e limita ao suprimido. A L-032 decide desconto e natureza da pausa. A L-020 e a L-085 fixam DNA e dia julgado. A L-086 e a L-097 classificam HE e dobra. A L-002, a L-007 e a L-095 fixam autoridade, escritor e leitores. A lâmpada 4a publica o fato do marco. Nenhuma dessas regras escolhe o `PeriodoCalculo` que recebe o déficit. `app/docs/LEIS.md:60,65,71,79–80,113,115,117–118` · `.claude/skills/estrutural/SKILL.md:11–14` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`

O corte do miolo disciplina pergunta e validação da pausa. O contrato V2 disciplina desconto e indenização do intervalo curto. O 0912, conforme o anexo, disciplina mínimo, flag e pauta ao DP. O114, O119 e O177 determinam capturar e somar as duas pausas, sem indicar o destinatário. O corte de dobra disciplina a dedução do suprimido previamente apurado, e K1 resolve os valores do seu caso específico. `app/docs/CORTES.md:424` · `app/docs/BACKLOG.md:1395,1406,1616,2128,2337,2863,2884` · `app/docs/PROMPTS.md:2956,3016` · `x_laco_p7_r.md:10–12`

As duas opções do anexo são sucessor de cada janela, com 15/15 nos blocos seguintes, ou sucessor do último vão, com 0/30. Os 30 minutos diários permanecem na rubrica de intra. A dobra existente lê o suprimido de cada período e pode mudar a partição da HE100 e seu recorte noturno. A HE diária que soma o suprimido enxerga o mesmo total. `x_matriz_r.md:44` · `x_laco_p7_r.md:10–12` · `app/ponto/motor_calculo_v2.py:774–812,1994–2015,2038–2056` · `app/ponto/services/dia_pago.py:139–156,197–210` · `app/folha/export.py:462`

O motor usa template, sem consultar o mapa de DNA, quando `marcos_do_template` obtém quatro marcos internos. Isso contraria a soberania do DNA se os marcos vivos e congelados divergirem. Os marcos vivos e a execução mensal da figura fornecida seguem [nao verificado]. O Comercial calcula e escreve no período apurado sem ler a flag, divergência de implementação com a L-031 sem delta demonstrado no caso 15, cuja flag é verdadeira. O Partido lança no sucessor de cada vão usando o mínimo diário em cada iteração. Esse comportamento de outra classe não resolve a regra geral. `app/ponto/motor_calculo_v2.py:515–522,925–937,975–985,3268–3293,3530–3549` · `app/docs/LEIS.md:71,79` · `x_matriz_r.md:44,64`

## 11/12 15:22 · sessao 3ce812084b3a · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Entreguei a c11 do carimbo D2. Em autocommit, a cauda da validação direta recebe o total antes do callback do beco. `DisputaSupervisao.fechar` segue como escritor único da resolução. O lote soma os retornos do próprio plantio, incluindo a irmã quando o par grava. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:1)

**73 testes sem banco passaram.** Os três mutantes falharam por asserção, com zero erros. [RED-CERTO](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:9) [nao verificado]

- **M1** executa o beco antes da cauda e grava `HX-BECO` em vez da resolução com total `1`. [Patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:45)
- **M2** conta a materialização de terceiro e retorna `1` com zero chamadas de plantio. [Patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:62)
- **M3** remove a exclusão por PK e tenta duas vezes a âncora recusada por `DATA_EM_DISPUTA`. [Patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:77)

O selo Django em autocommit real, a reprodução com duas conexões e a suíte completa ficam **[nao verificado]**. O comando para o Code e a mensagem de commit estão no relatório. [Verificação Django](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:27) [nao verificado]

## 11/12 15:20 · sessao 108b41bc05b1 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 5 | proximo: fixar o RED de teto C9, cauda do Partido e vespera em folga | onde: app/ponto/turnos.py:1453

## 1. Mapa curto

- **Universo e par.** `batidas_apuraveis` exclui retratadas. `parear_turnos` ordena as marcas, usa o papel da ata quando disponível e decide as pontas, a pausa e os estados aberto e órfão. `turnos_do_colab` alimenta o pareador com vínculo, ata e DNA. A cópia entregue veio sem metadados Git. Identidade do hash [nao verificado]. `app/ponto/turnos.py:1177–1204,1864–1879,1910–1912,1956–1968,3001–3033`
- **Dia do turno.** `_data_do_turno` é o juiz, inclusive da saída sem entrada. `_vespera` fornece os marcos e `_mk` grava a resposta em `Turno.data_turno`. O DNA é congelado por `montar_dna`. Se o mapa inteiro for vazio, a cópia volta aos marcos do template. `app/ponto/turnos.py:292–325,1283–1290` · `app/ponto/management/commands/gerar_celulas.py:73–109`
- **Motor.** `_turnos_do_juiz` lê a geometria via `turnos_de_batidas` e `_dia_do_turno` projeta o dia por instante. `turnos_via_autoridade` chama o mesmo pareador com parâmetros de classe e pode receber papéis da ata. `MotorBase.calcular_mes` monta os períodos, ainda aplica data civil e herança em caminhos próprios, recorta a competência e publica `resultado.dia_da_jornada`. `app/ponto/motor_calculo_v2.py:501–559,970–998,2594–2609,2629–2638,2659–2716,3011`
- **Fechamento e lavra.** `apurar_por_fatia` filtra o lote e chama o motor por vigência. `recalcular_fechamento_mes` lê o resultado e passa períodos, rubricas e mapa a `dia_pago.lavrar`. `_dia_de` lê o mapa e ainda usa a data da entrada quando falta a chave. `lavrar` agrega e grava `DiaPago`. `app/ponto/services/fechamento.py:252–256,397–418,1187–1208,1424–1441` · `app/ponto/services/dia_pago.py:126–132,197–210,372–395`

| Guarda | Sítio e proteção | Voltas documentadas |
|---|---|---|
| **Envelope de 26 h** | Limite físico de fecho preservado no V6. Acima dele, a saída fica órfã e a entrada aberta. `app/ponto/turnos.py:389–390,1437–1463` · `app/docs/PROMPTS.md:2852` | p1 discutiu fecho posicional e prova da virada. Bloqueio autônomo do limite de 26 h [nao verificado]. `x_verif_p1_r.md:1` |
| **Teto do dia** | Bordas previstas +4 h. A cópia separa e carimba o par que cabia nas 26 h. O V6 manda fechar e sinalizar C9. A L-084 afasta o teto quando as duas pontas estão longe. `app/ponto/turnos.py:73–89,1437–1463` · `app/docs/PROMPTS.md:2852` | p1–p2, escolha do par, DNA parcial e Plantão. p3 relata resolução dessas figuras. p7 achou negativo de igualdade no marco ainda sem prova. `x_verif_p1_r.md:1` · `x_verif_p2_r.md:1` · `x_verif_p3_r.md:7–9` · `x_verif_p7_r.md:7` |
| **`len(mi)>2` e separador por classe** | Segundo intervalo mantém o template porque o mapa DNA lido ali tem quatro posições. O outro caminho passa os separadores Base 3 h, Partido 0 e Plantão 8 h. `app/ponto/motor_calculo_v2.py:519–529,552–555,975–985,3171–3173,3805–3806` · `app/ponto/turnos.py:1942–1967` | p2 bloqueou por DNA parcial e Plantão de **1.080 → 0 min**. p3 relata resolução. Um bloqueio específico de `len(mi)>2` [nao verificado]. `x_verif_p2_r.md:1` · `x_verif_p3_r.md:7–9` |
| **`preservar_cauda`** | Na cópia, a guarda equivalente exige `com_base_da_he`, flag da classe e travessia. Conserva trabalho/noturno e mede a base até o marco. Partido chama sem a opção. `app/ponto/motor_calculo_v2.py:1935–1973,3195–3208` | p5 bloqueou D1 **0 × 11**. p7 e laço p9 bloquearam a travessia **240 × 283**. p12 relata mutante e prova em memória na candidata. `x_verif_p5_r.md:10` · `x_verif_p7_r.md:5` · `x_laco_p9_r.md:1–5` · `x_r_construtor_p12.md:15–24` |
| **Janela de HE** | `janela_he` recorta pontas e desconta a extra declarada da sobra. O motor lê marco, empresa e decisão. A cópia ainda transforma falhas de leitura em janela ausente ou consulta indisponível. `app/ponto/janela_he.py:85–138,150–200` · `app/ponto/motor_calculo_v2.py:1544–1595,1715–1737` | p1–p3, p5 e p7 bloquearam por base/banco, autorização, falha silenciosa ou desacordo de leitores. `x_verif_p1_r.md:1` · `x_verif_p2_r.md:1` · `x_verif_p3_r.md:1` · `x_verif_p5_r.md:8–9` · `x_verif_p7_r.md:4–7` |
| **Intra mínima** | `_intra_minima` combina previsto, cadastro e piso. A cópia escreve o déficit nos motores. O comboio condiciona indenização à flag e reserva a valoração à INTERVALO. `app/ponto/motor_calculo_v2.py:2058–2084,3075–3092,3274–3293,3533–3549` · `x_aval_2130.txt:1` | p1–p3, p5 e p7 bloquearam por perda ou reescrita da intra, valor com flag falsa ou dia incorreto na consulta. `x_verif_p1_r.md:1` · `x_verif_p3_r.md:1` · `x_verif_p5_r.md:7` · `x_verif_p7_r.md:3` |
| **C9** | A cópia publica a **separação** em `pares_separados_pelo_teto`. O contrato pede o par fechado sinalizado pelo juiz e um escritor de `PeriodoCalculo.c9`, com HE automática zero no C9 retido. `app/ponto/turnos.py:172–219,1453–1463` · `app/docs/PROMPTS.md:2852,3618,3658,3667` · `x_aval_2130.txt:1` | p1–p2, origem, perda do par e destino; p3/p5/p7, efeitos em HE, feriado, intra e leitores. A atribuição descrita nos laudos é da tentativa. `x_verif_p1_r.md:1` · `x_verif_p2_r.md:1` · `x_verif_p3_r.md:1` · `x_verif_p5_r.md:7–9` · `x_verif_p7_r.md:3–7` |
| **Selos SHA e tripwires** | Os dois SHA dos corpos Partido conferem na cópia. Protegem os bytes. Os tripwires protegem o universo sem retratadas e registram os sítios de projeção civil. `app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79` · `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:194–219` · `app/ponto/tests/test_tripwire_bocais_apuracao.py:6–36` · `app/ponto/tests/test_contract_no_batida_date.py:466–485` | SHA apontado em p1, voltando como item de certificação no laço p9 e em p11/p12. Retratada bloqueou p1 e foi dada por resolvida em p2. Uma quebra nominal de tripwire [nao verificado]. `x_verif_p1_r.md:1` · `x_verif_p2_r.md:1` · `x_laco_p9_r.md:38–42` · `x_decisao_p11_r.md:19` · `x_r_construtor_p12.md:1–7` |

- **Volume e rubricas.** O alcance funcional inclui Comercial, contínuo noturno, 12×36, Partido, Partido Noturno, Plantão e Intermitente. Os separadores e as exceções de cauda e feriado continuam por classe e ciclo. Podem mudar trabalhado, noturno legal, HE50/100 e seus recortes noturnos, dobra de feriado, folga trabalhada, atraso/antecipada, falta e DSR quando o dia muda. A PAR entrega a geometria da pausa. A valoração de devido, desconto e indenização fica na INTERVALO. O banco semanal sem C9 é controle do corte. `app/ponto/motor_calculo_v2.py:1950–1958,2864–2907,3805–3885,3939–3996` · `app/ponto/services/dia_pago.py:197–210,249–283,380–386` · `app/docs/PROMPTS.md:2852,3667` · `x_laco_p7_r.md:9–12`
- **Contagem.** Vínculos distintos por classe e ciclo, dias afetados e delta por rubrica [nao verificado]. Para medir o recorte do teto, `teto_na_lista.medir` já retorna vínculo, template e dia. Para medir toda a PAR, a unidade é vínculo vigente × dia julgado, agrupada pela classe de `get_motor_cct` e pelo ciclo, com antes/depois por rubrica via `apurar_por_fatia` na sombra. Bloqueios específicos das voltas sem laudo correspondente [nao verificado]. `app/ponto/services/teto_na_lista.py:41–99` · `app/core/regua_cct.py:428` · `app/escala/alimentacao.py:240` · `app/ponto/services/fechamento.py:167,397–420` · `app/docs/LEIS.md:154` · `x_aval_1515.txt:1`

## 2. Matriz pela lei viva

Figuras de teste escolhidas para esta leitura. **D** é o dia previsto, `+1` é o seguinte. Salvo indicação, CLT, régua de excedente por relógio, janela ativa com piso zero, sem autorização, sem feriado e DNA com os marcos indicados. **T** = trabalhado, **N** = noturno relógio/legal, **I** = devido/indenizado, **F/A** = falta/atraso. Tudo em minutos. **Aberto** indica que a regra manda publicar a pendência sem fechar o total do dia. A coluna de lei fundamenta os números. `CLAUDE.md:39–49` · `app/docs/LEIS.md:71,79–83,110–118,136` · `app/docs/CORTES.md:429,529`

| Nº e tipo | Cadastro, marcos e DNA | Batidas locais | Dia | Rubricas esperadas | Lei |
|---|---|---|---|---|---|
| 1. Diurno simples | Comercial 5×2, `08–12` | `08E 12S` | D | T **240**, HE50/100 **0/0**, N **0/0**, I **0/0**, F/A **0/0** | CLT art. 71, piso até 4 h registrado em `app/escala/models.py:6–21` · L-085/088/097 `app/docs/LEIS.md:110,115,117` |
| 2. Noturno que cruza | Contínuo 6×1, `22–02` | `22E +1 02S` | D | T **240**, HE **0/0**, N **240 / 1920÷7**, I **0/0**, F/A **0/0** | CLT art. 73 §§1º–2º, L-035 `app/docs/LEIS.md:83` · CLT art. 71 `app/escala/models.py:6–21` · L-085/088/097 `app/docs/LEIS.md:110,115,117` |
| 3. Partido diurno | Partido 6×1, `08–19`, vão `12–15` | `08E 12S 15E 19S` | D, dois blocos | T **480**, HE **0/0**, N **0/0**, I **180/0**, F/A **0/0** | L-031/032/085/088/091/097 `app/docs/LEIS.md:79–80,110,115,117,124` · V6 `app/docs/PROMPTS.md:2852` |
| 4. Partido noturno | Partido 6×1, `19–07`, vão `00–03`, previsto compensado **540** | `19E +1 00S 03E 07S` | D, dois blocos | T **540**, HE **0/0**, N **360 / 2880÷7**, I **180/0**, F/A **0/0** | L-031/032/035/085/088/097 `app/docs/LEIS.md:79–83,110,115,117` · V6 `app/docs/PROMPTS.md:2852` |
| 5. 12×36 | CLT, `19–07`, pausa `01–02`, plantão previsto | `19E +1 01S 02E 07S` | D | T **660**, HE **0/0**, N **360 / 2880÷7**, I **60/0**, F/A **0/0** | CLT arts. 59-A, 71 e 73, L-031/032/035/085/088/097 `app/docs/LEIS.md:79–83,110,115,117` |
| 6. Saída órfã, véspera de trabalho | 12×36, D−1 `18–06`, DNA com marcos, sem outra marca | D `06:00:29 S` | **D−1**, dentro do envelope da véspera | **Aberto**, nenhum par fechado. T, HE, N, I e F/A sem total de dia | L-020/085/088 `app/docs/LEIS.md:71,110,117` · corte da órfã `app/docs/PROMPTS.md:1492` · O195 ramo B `app/ponto/turnos.py:288–305` |
| 7. Saída órfã, véspera de folga | 12×36, D−1 folga sem marcos. Controle A com DNA de D. Controle B com ambas as células em folga e mapa vazio | D `06:00:29 S` | **D** nos dois controles | **Aberto**, nenhum par fechado. T, HE, N, I e F/A sem total de dia | L-020/085/088 `app/docs/LEIS.md:71,110,117` · cortes do dia e da órfã `app/docs/CORTES.md:665` · `app/docs/PROMPTS.md:1492` |
| 8. Par <1 min | Comercial, `08–12` | `08:00:00 E 08:00:30 S` | D | **0** min creditáveis desse par. Dia **aberto**, sem totais de rubrica | O316, B13/B14 `app/docs/PROMPTS.md:1259` · L-088 `app/docs/LEIS.md:110` |
| 9. Par em feriado | Comercial 6×1, escala certa, template `07–15`, folga causada pelo feriado, DNA sem marcos, consulta vazia confirmada | `07E 11S` | D | T **240**, HE50 **0**, HE100 **240 de feriado**, N **0/0**, I **0/0**, F/A **0/0** | CLT art. 71 `app/escala/models.py:6–21` · L-085/086/088/093/097 `app/docs/LEIS.md:110–118` · BO-B(3) `app/docs/PROMPTS.md:1370` |
| 10. Partido atravessa o marco | Cadastro do caso 4 | `19E +1 00S 03E 07:43S` | D, dois blocos | T **583** = 300+283, HE **0/0**, N **403 / 3224÷7**, I **180/0**, F/A **0/0**. Base **240** no segundo bloco, **43** pendentes | L-031/032/035/085/088/097(b) `app/docs/LEIS.md:79–83,110,115,117` · corte da cauda `app/docs/PROMPTS.md:2869,3667` |
| 11. Extra declarada | Comercial `08–17`, pausa `12–13`, DNA declara **60 depois**, previsto **480** | `08E 12S 13E 18S` | D | T **540**, HE **60/0**, N **0/0**, I **60/0**, F/A **0/0** | O146, extra autorizada pela escala `app/docs/PROMPTS.md:1103` · CLT art. 59 §1º · L-031/032/085/088/097 `app/docs/LEIS.md:79–80,110,115,117` |
| 12. Intervalo abaixo do mínimo | Comercial `08–16:30`, cadastro e pausa batida `12–12:30`. Controle com cada valor da flag | `08E 12S 12:30E 16:30S` | D | T **480**, HE **0/0**, N **0/0**, I **60/0** com flag falsa ou **60/30** com verdadeira, F/A **0/0**. Pendência DP pelo cadastro | CLT art. 71 e L-031/032/085/088 `app/escala/models.py:6–21` · `app/docs/LEIS.md:79–80,110,117` · `x_aval_2130.txt:1` · corte 0912 transcrito em `x_laco_p5_r.md:10` |
| 13. Tolerância art. 58 §1º | Comercial `08–12`, tolerância legal **5 por marca/10 no dia** | `08:09E 12S` | D | T **231**, HE **0/0**, N **0/0**, I **0/0**, F/A **0/9** | CLT art. 58 §1º `app/docs/CORTES.md:529` · L-088/093 `app/docs/LEIS.md:110–111` |
| 14. Acima do teto diário, dentro de 26 h | Contínuo noturno 6×1, `20–00`, previsto **240**, sem pausa batida, flag falsa | `20E +1 05S` | **D**, par fechado | T **540**, HE **0/0**, N **420/480**, I **60/0**, F/A **0/0**. C9 **540/480**, cauda de **300** para conferência | V6 e cauda `app/docs/PROMPTS.md:2852,3667` · CLT arts. 71 e 73, L-031/035/085/088/097 `app/escala/models.py:6–21` · `app/docs/LEIS.md:79,83,110,115,117` |
| 15. Déficit com dois vãos | Comercial `08–16:30`, DNA com pausas `12–12:30` e `14–14:30`, flag verdadeira | `08E 12S 12:15E 14S 14:15E 16:30S` | D | T **480**, HE do dia **0/0**, N **0/0**, I do dia **60/30**, F/A **0/0**. **LACUNA: qual período recebe o déficit quando a atribuição altera HE ou dobra por período** | CLT art. 71, L-031/032/085/088 `app/escala/models.py:6–21` · `app/docs/LEIS.md:79–80,110,117` · `app/docs/CORTES.md:424` · `x_laco_p7_r.md:10–12` |

**Resultado na cópia.** As sondas executaram o pareador e o motor em memória, com cadastro, fuso e consultas alimentados por dublês. A execução em Django, a persistência e a produção seguem [nao verificado]. `app/ponto/motor_calculo_v2.py:2518–2555,2594–2609` · `app/ponto/services/dia_pago.py:391–395`

| Nº | Main hoje e comparação |
|---|---|
| 1 | **BATE.** `MotorComercial.calcular_mes`, D, **240**, demais rubricas medidas zero. `app/ponto/motor_calculo_v2.py:3500–3555,3602–3618` |
| 2 | **BATE.** `Motor12x36ComEscala.calcular_periodo` pelo mensal, D, **240**, N **240 / 274,285714** e HE zero. O ciclo da figura é 6×1. `app/ponto/motor_calculo_v2.py:3044–3098,3845–3856,3959–3960` |
| 3 | **BATE.** `MotorTurnoPartido.calcular_mes`, **240+240** em D, HE e indenização zero. O devido de **180** sai da régua de intervalo, sem rubrica própria de devido na linha. `app/ponto/motor_calculo_v2.py:2058–2084,3211–3220,3250–3293` · `app/ponto/services/dia_pago.py:34–46` |
| 4 | **BATE.** `MotorTurnoPartidoNoturno` herda o mensal do Partido. **300+240** em D, N **360 / 411,428571**, HE e indenização zero. `app/ponto/motor_calculo_v2.py:3211–3220,3241–3293,3859–3866` |
| 5 | **BATE.** `Motor12x36ComEscala` publica **660**, **60** descontados, N **360 / 411,428571**, HE e indenização zero, em D. `app/ponto/motor_calculo_v2.py:3053–3098,3845–3856` |
| 6 | **BATE** no dia e na geometria. `parear_turnos` publica órfã em **D−1** e `periodos_de_turnos` só leva anomalia. Falta e retenção no fechamento [nao verificado]. `app/ponto/turnos.py:292–305,1500–1504` · `app/ponto/adaptador_motor.py:60–70` |
| 7 | **BATE** com mapa não vazio sem a véspera. **DIVERGE** com mapa vazio: **D−1 em vez de D**. O carregador também reduz `{}` a `None`. Nenhum par fecha. `app/ponto/turnos.py:1283–1290,1500–1504,3230–3237` |
| 8 | **BATE** no par. `parear_turnos` publica uma entrada aberta e uma órfã, **0 par fechado**. Fechamento do dia [nao verificado]. `app/ponto/turnos.py:124–138,1488–1504` |
| 9 | **BATE** nos minutos do par com certeza e consulta vazia alimentadas. O mensal conserva **240** e a classificação da folga-feriado leva **240** à dobra. A asserção escrita da lavra cobra **4 h** na rubrica de feriado. Execução ORM [nao verificado]. `app/ponto/motor_calculo_v2.py:1637–1654` · `app/ponto/calculador/regras.py:424–450` · `app/ponto/services/dia_pago.py:261–274` · `app/ponto/tests/test_feriado_um_juiz_porta.py:601–607` |
| 10 | **DIVERGE.** `MotorTurnoPartidoNoturno` publica **540 em vez de 583**, N **360/411,428571 em vez de 403/460,571429**. No segundo bloco são **240 em vez de 283**, com **43 fora da janela** e base implícita de 240. HE continua zero. `app/ponto/motor_calculo_v2.py:1944–1973,3195–3208,3859–3866` |
| 11 | **BATE.** `MotorComercial.calcular_mes` publica **540**, HE **60/0**, desconto **60** e indenização zero. `app/ponto/janela_he.py:191–200` · `app/ponto/motor_calculo_v2.py:3509–3555,3697–3716` |
| 12 | **DIVERGE** com flag falsa: `MotorComercial.calcular_periodo` escreve **30 em vez de 0**. Com flag verdadeira, escreve os **30** esperados. T **480** nos dois. Pendência DP [nao verificado]. `app/ponto/motor_calculo_v2.py:925–937,3530–3551` |
| 13 | **DIVERGE.** T **231**, atraso **0 em vez de 9**. `aplicar_tolerancia` só lança atraso acima da constante atual de **10** por marcação. `app/ponto/motor_calculo_v2.py:58–61,2259–2263,2468–2476,3592–3600` |
| 14 | **DIVERGE.** `parear_turnos` separa a entrada em D da saída órfã em D+1. O mensal entrega período aberto de **0 em vez de 540** e **nenhum par fechado sinalizado**. `app/ponto/turnos.py:1437–1463` · `app/ponto/adaptador_motor.py:60–73` · `app/ponto/motor_calculo_v2.py:3044–3049` |
| 15 | **[nao verificado]** pela porta mensal com duplo intervalo. A cópia escolhe o template no guarda de segundo intervalo, e a dobra consome o suprimido por período. `app/ponto/motor_calculo_v2.py:975–985,774–812,1994–2015` |

**DIVERGE** — **7** dia da órfã com mapa vazio, **10** trabalho e noturno da cauda, **12** intra com flag falsa, **13** atraso e **14** fecho e C9. **LACUNA** — **15**, período destinatário do déficit quando a escolha muda HE ou dobra por período. `app/ponto/turnos.py:1283–1290,1453–1463` · `app/ponto/motor_calculo_v2.py:2259–2263,3195–3208,3538–3549` · `x_laco_p7_r.md:10–12`

**RED da próxima PAR** — **6/7** juntos, cobrindo véspera prevista, folga com mapa não vazio e mapa vazio. **10** junto de D1, que deve publicar **11 trabalhados, base zero e 11 pendentes**. **14** com negativos de teto exato, acima de 26 h e saída retratada. Usar o RED7 de 05/11 como controle de integração: com DNA válido em D, a sonda da cópia entregou **295+746 = 1.041 min** ao mapa, com HE zero. Com mapa vazio, entregou **746**. A sonda também devolveu **60 de intra** no plantão sem pausa batida, o mesmo defeito de flag do caso 12. Manter **12/15** na INTERVALO e **13** na TOLERÂNCIA. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:113–121,291–302` · `app/ponto/turnos.py:1283–1290,1453–1463,3020–3026` · `app/ponto/motor_calculo_v2.py:2713–2716,3075–3092` · `x_laco_p5_r.md:27–37` · `x_aval_0740.txt:1` · `x_aval_2130.txt:1`

## 11/12 15:15 · sessao 32c07c54991c · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: incluir c34 e c35 no censo de escrita para substituir o censo antigo | onde: app/ponto/tests/test_oraculo_r1_c34.py:11

O Contrato B ficou parcial. `c34` e `c35` estão fora do censo de escrita, importam o executor de `c37` e exigem que ele descubra chamadas fora dos sítios nomeados. Em memória, simulei o inventário vazio que esses exemplos teriam no recorte fechado. Três testes produziram sete falhas de subteste, todas por `AssertionError not raised`. A substituição da catraca ficou pendente. `app/ponto/tests/test_oraculo_r1_c34.py:11` · `app/ponto/tests/test_oraculo_r1_c34.py:16` · `app/ponto/tests/test_oraculo_r1_c35.py:5` · `app/ponto/tests/test_oraculo_r1_c35.py:9` · `app/ponto/tests/test_oraculo_r1_c37.py:28`

O diff ficou restrito a `test_oraculo_r1_c39.py`, com `juizes novos=0` e `git diff --check` limpo. A fixture fixa a pausa do template em 10 e varia o DNA de 20 a 40. As asserções conferem 460 → 440 no comparador e nas linhas comparadas do CSV, com 460 no comparador quando o DNA é 20 e o espelho está vazio ou vale 123. Aos 361 minutos, o teste exige aplicado e devido de 60 nos dois estados do switch. Os exercícios de M1–M7, precedências, empates e controles 35, 45 e 20 → 30 seguem no módulo. `app/ponto/tests/test_oraculo_r1_c39.py:103` · `app/ponto/tests/test_oraculo_r1_c39.py:265` · `app/ponto/tests/test_oraculo_r1_c39.py:375` · `app/ponto/tests/test_oraculo_r1_c39.py:398` · `app/ponto/tests/test_oraculo_r1_c39.py:431`

### Execução

- **29 testes sem Django passaram** no comando abaixo, incluindo o selo de independência. `app/ponto/tests/test_oraculo_r1_c34.py:15` · `app/ponto/tests/test_oraculo_r1_independencia.py:180`
- **Os dez testes ORM da c39 não executaram.** O carregamento parou em `ModuleNotFoundError: No module named 'django.db'`. A ocupação posicional e a bateria também tiveram erro de importação, em `django.utils`. Verde integrado, CSV e REDs no ORM [nao verificado]. `app/ponto/tests/test_oraculo_r1_c39.py:13` · `app/ponto/tests/test_oraculo_r1_c33.py:466` · `app/ponto/turnos.py:39`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_oraculo_r1_c34.SeloDoPisoC34Test \
  ponto.tests.test_oraculo_r1_c{35,36,37,38} \
  ponto.tests.test_oraculo_r1_independencia
```

Label exato do recorte alterado, para a sessão executar a partir da raiz da cópia. `bin/suite.sh:26` · `app/ponto/tests/test_oraculo_r1_c39.py:80`

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" --only "ponto.tests.test_oraculo_r1_c39"
```

Relação nominal de `ponto.tests.test_oraculo_r1_c39.PisoNoE6Test`:

```text
test_leitor_devolve_300_e_a_autoridade_recebe_previsto_em_vez_de_bruto_480                 :265
test_celula_sem_geradora_nem_vinculo_publica_piso_devido_e_aplicado_sobre_bruto_480       :278
test_praca_vigente_so_no_dia_trabalhado_vence_empresa                                   :299
test_vinculo_do_dia_trabalhado_fornece_praca_quando_o_posto_muda_no_fechamento           :327
test_praca_com_vigencia_futura_cede_para_convencao_da_empresa_no_dia                     :344
test_convencao_inativa_da_praca_cede_para_convencao_ativa_da_empresa                     :360
test_quatro_bordas_do_art71_nos_dois_estados_do_switch                                  :375
test_r1_entregue_ao_comparador_e_publicado_no_csv_depende_do_cadastro                    :398
test_precedencia_dos_valores_e_empate_de_aplicacoes_cct                                  :431
test_retorno_da_autoridade_muda_piso_devido_e_pode_mudar_o_vencedor                       :456
```

### RED-CERTO

As sondas em memória executaram os trechos de cálculo da cópia com dados sintéticos. Observaram R1 `460/440 → 470/470` e aplicado/devido `60/60 → 15/60` aos 361. Os blocos abaixo descrevem os mutantes isolados. Nenhum patch de mutante foi escrito em produção. `app/ponto/oraculo_r1_dados.py:80` · `app/ponto/oraculo_r1.py:500` · `app/ponto/motor_calculo_v2.py:2084` · `app/core/regua_cct.py:189`

```text
M8 — ler a duração do template vigente.
Asserções: comparador [(460, 123)] e [(440, 123)], CSV {'460'} e {'440'}.
Contraprova: comparador [(470, 123)] nos dois casos, CSV {'470'} nos dois.
R1 470/470 observado em memória. Comparador e CSV pelo comando ORM [nao verificado].
app/ponto/tests/test_oraculo_r1_c39.py:405 e :411
```

```diff
--- a/app/ponto/oraculo_r1_dados.py
+++ b/app/ponto/oraculo_r1_dados.py
@@ -79,3 +79,3 @@
         hi, hf, pausas = _marcos_dna(dna.get('marcos') or {})
-        duracao = dna.get('intervalo_duracao_min')
+        duracao = template.intervalo_duracao_min
         if livre is None:
```

```text
M9 — consultar 360 apenas no aplicado quando o previsto for 361. [nao verificado]
Asserção: aplicado {'60'} no CSV com switch 0 e 1, devido 60 em ambos. [nao verificado]
Contraprova: aplicado {'15'} com devido 60. [nao verificado]
O par aplicado/devido 15/60 foi observado em memória. Switches e CSV no ORM [nao verificado]. [nao verificado]
app/ponto/tests/test_oraculo_r1_c39.py:375 e :384
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2083,2 +2083,2 @@
             return self._intra_do_perfil
-        return max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))
+        return max(self.intrajornada_cadastrada, piso_intervalo_art71(360 if previsto == 361 else previsto))
```

```text
M10 — entregar ao comparador o realizado do espelho, contraprova preservada.
Asserção: [(460, 123)] com DNA 20 e espelho 123. Contraprova: [(123, 123)].
Execução pelo comando ORM [nao verificado].
app/ponto/tests/test_oraculo_r1_c39.py:420
```

```diff
--- a/app/ponto/management/commands/e6_oraculo.py
+++ b/app/ponto/management/commands/e6_oraculo.py
@@ -395,3 +395,6 @@
                     observado = observados.get(dia.isoformat())
-                    estado, diferenca = comparar_dia(resposta, observado)
+                    from dataclasses import replace
+                    entregue = (replace(resposta, minutos=observado["minutos_realizados"])
+                                if observado is not None else resposta)
+                    estado, diferenca = comparar_dia(entregue, observado)
                     contagem[estado] += 1
```

### Mensagem para o `r.md`

O conteúdo segue nesta resposta porque o censo fechado só autoriza os arquivos de teste enumerados no brief. `x_laco_c49_r.md:1` · `app/ponto/tests/test_oraculo_r1_c39.py:375`

```text
Reforça as provas do DNA e do piso aplicado aos 361 minutos [nao verificado]

OBRA: ORACULO-E6-43-DEFEITOS
quem-mais-le: carregar_periodo (app/ponto/oraculo_r1_dados.py:223 e :247), comparador e CSV do E6 (app/ponto/management/commands/e6_oraculo.py:396 e :421)
LEI-AKITA: testemunha=app/ponto/tests/test_oraculo_r1_c39.py:375 e :398, juizes novos=0, padrao=fitness function
```

## 11/12 15:14 · sessao dff401949cfc · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c58 entregue em [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:1).** A cópia preserva o PK na leitura do crédito parcial, passa o alias explícito pelo mensal e pelo espelho e recupera `premissa ch=<pk>` no erro persistido da fila. `app/ponto/services/credito_parcial.py:16` · `app/ponto/services/fechamento.py:1306` · `app/ponto/services/espelho.py:1108` · `app/chamados/reconciliador.py:2019`

Os **74 testes sem banco passaram**. O relato registra os REDs, os 16 diffs de mutação e as asserções correspondentes, incluindo perda de alias, quebra de savepoint, leitura E2 fora da trava, falha da nota, carimbo parcial e ausência de contenção ou baixa. [REDs e mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:17) · [Comandos e resultados](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:314) [nao verificado]

**Pendente para o Code:** recorte ORM, REDs e mutantes em PostgreSQL, 23 selos de dois aliases e selo de contenção pela rota (c) [nao verificado]. O teto do motor e a chamada legada do calculador usam `default`. O custo da consulta adicional do espelho ficou [nao verificado]. [Rota (c)](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:328) · [Limites](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:11)

## 11/12 15:12 · sessao 332203f31e77 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: preservar o total na quitação em autocommit e contar só as materializações do próprio lote | onde: app/chamados/services/materializacao.py:2525

**1. A perda de contagem apontada na c9 foi corrigida na cauda granular.** O bloqueio original reproduziu com os selos da c10 sobre a fonte da c9: `hora` avulsa e par confirmado chegavam com `0`, em vez de `1` e `2`. Na c10, `hora` e `data_hora` passam `int(materializou)`, o par passa `2` após o savepoint confirmar as duas perguntas e a sentinela de competência pula o avulso com contribuição zero. A fila exclui as materializadas e pula por PK a âncora já tentada. O lote soma seus sucessos e usa o mesmo total no recibo e na cauda. Os selos cobrem `1` para `hora` e âncora sem colisão, `2` para par e âncora mais lote, e `0` para âncora recusada com devolução e espelho preservado. (`app/chamados/services/validacao.py:685–711`, `app/chamados/services/validacao.py:841–874`, `app/chamados/services/materializacao.py:2388–2401`, `app/chamados/services/materializacao.py:2477–2528`, `app/chamados/tests/test_a27_recusa_com_dono.py:228–241`, `app/chamados/tests/test_a27_recusa_com_dono.py:250–325`, `app/chamados/tests/test_bug_par_projetado.py:137–150`)

- **Bloqueio 1, o beco pode gravar a resolução antes de receber a contagem.** Sem transação externa, o `on_commit` da validação direta pode rodar antes da chamada ao lote. Com o pai resolvido e C7 liberando, o beco fecha com texto fixo. A cauda relê a disputa fechada e pula a gravação do total. Na sonda em memória, a mesma contribuição `1` apareceu no recibo nos dois caminhos. Com o beco primeiro, ficou gravada a resolução `HX-BECO`, sem o total. Os selos positivos de `hora` e âncora criam disputas sem pai. O selo em autocommit com pai resolvido cobre a colisão recusada e o total `0`. A reprodução desse sucesso em Django fica [nao verificado]. (`app/chamados/services/validacao.py:766`, `app/chamados/services/validacao.py:874`, `app/chamados/signals.py:242–252`, `app/chamados/services/becos.py:18–35`, `app/chamados/services/becos.py:56–61`, `app/chamados/services/materializacao.py:2304–2323`, `app/chamados/services/materializacao.py:2522–2531`, `app/chamados/tests/test_a27_recusa_com_dono.py:253–279`, `app/chamados/tests/test_a27_recusa_com_dono.py:340–394`)
- **Bloqueio 2, o lote pode contar a escrita de outra transação.** A fila é lida antes da trava de cada pergunta. Na releitura, qualquer `materializada_em` preenchido soma `1`, inclusive numa pergunta avulsa que outra transação materializou nesse intervalo. A sonda em memória simulou essa ordem e devolveu `materializadas=1` com zero chamadas de plantio pelo lote. O ramo já existia na c9. A reprodução com duas conexões fica [nao verificado]. (`app/chamados/services/materializacao.py:2332–2335`, `app/chamados/services/materializacao.py:2364–2383`, `app/chamados/services/materializacao.py:2487–2516`, `diff_c10_so.patch:1`)

**2. O contrato do carimbo está cumprido nos casos selados.** A recusa relê a célula e chama `carimbar` com autor. A porta exige `is True` para a lâmpada do próprio marco e rejeita a via de identidade. Se o escritor devolve `False`, o motivo ainda pode ser atualizado e a ocorrência só é solicitada se ele mudou. O A8 repete a chamada e exige uma única ocorrência com autor. A lavra estrita relança a falha. Os seis testes do par exigem a mesma exceção, restauração da instância e rollback de perguntas, atos, ocorrências e batidas, com a colisão injetada no registrador. (`app/chamados/models.py:3683–3697`, `app/chamados/models.py:3768–3781`, `app/chamados/models.py:3810`, `app/chamados/services/materializacao.py:1914–1947`, `app/chamados/services/materializacao.py:2262–2282`, `app/chamados/veredito_lavrado.py:273–282`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:111–193`, `app/chamados/tests/test_selo_a8_autor.py:59–79`, `app/chamados/tests/test_bug_par_projetado.py:1087–1114`)

**3. O delta produtivo da c10 se limita à passagem da contagem.** A comparação integral das cópias nomeadas confirmou que o acumulado deixa D1, leitores D2, D3, `vigia_fio` e `app/docs` fora do delta. O acumulado também antecipa o plantio de toda âncora `data_hora` ainda sem carimbo, inclusive sem colisão, e move a lavra comum para dentro do `atomic` do escritor. Não encontrei juiz novo, derivação paralela ou fallback novo. O tratamento de exceção marcado relança e a lavra estrita sai antes do fallback legado. Os nove blobs alterados conferem com o diff. A identidade Git integral fica [nao verificado]. (`diff_c10.patch:1`, `diff_c10_so.patch:1`, `app/chamados/services/validacao.py:841–859`, `app/chamados/models.py:3768–3780`, `app/chamados/services/materializacao.py:2262–2282`, `app/chamados/veredito_lavrado.py:273–282`)

**4. O zero padrão é adequado aos chamadores diretos do lote.** Regularizar, Fio e backfill entram sem plantio avulso próprio. `models.py` reexporta a porta. A validação direta fornece a contribuição anterior. O Resolver usa `somente_pergunta=True` e passa sua própria contagem à cauda, assim como o passivo passa seu total por disputa. Não encontrei consumidor produtivo da opção removida `ancora_materializada`. Os dois bloqueios acima acontecem depois da seleção do valor inicial. (`app/chamados/services/acoes_disputa.py:146–150`, `app/chamados/services/fio.py:941–945`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:233–235`, `app/chamados/models.py:5422`, `app/chamados/services/validacao.py:841–874`, `app/ponto/services/veredito_celula.py:310–314`, `app/chamados/services/passivo_validado.py:476–483`)

**5. M1–M5 morreram nas asserções esperadas.** Nos 46 testes que rodei sem banco, a candidata passou. M1 perdeu o avulso, M2 perdeu o par, M3 levou `1` à cauda da âncora recusada, M4 perdeu a soma e M5 reduziu o par a `1`. Todos falharam por asserção, com zero erros. O recorte com banco registra **155 OK** na candidata e **6/2/2/2/2 falhas** nos mutantes. As asserções individuais dessa execução, a suíte inteira e a incidência em produção ficam [nao verificado]. (`app/chamados/tests/e4_catracas.py:4–9`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:535–541`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:646–670`, `x_red_c10.txt:1–7`, `CLAUDE.md:158–159`)

**Sobrevivente relevante:** retirar `excluir_pergunta_id` da validação direta passou nos mesmos 46 testes. Na sonda em memória de âncora recusada por motivo diferente de colisão, a validação permaneceu e o mutante tentou o mesmo PK duas vezes. A candidata tentou uma. O selo atual de colisão já retira a pergunta da fila pela devolução, por isso não distingue o mutante. (`app/chamados/services/validacao.py:294–300`, `app/chamados/services/validacao.py:848–851`, `app/chamados/services/materializacao.py:2393–2401`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:493–502`)

## 11/12 15:08 · sessao 259d126ae618 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a cura de `_vespera`, a atualização do selo SHA e as provas da p12 em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1).

Na sonda em memória, os nove métodos passaram na candidata. O RED7 entregou os pares de **295 e 746 min** ao `DiaPago` em **05/11**, com **17,35 h** e **HE zero**. A régua `legais` publicou **0** e **75/7 min de HE50** às 18:19 e 18:15. Em `HEAD~1`, publicou **107/7** e **135/7 min**, respectivamente. [RED7](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_turno_que_cruza.py:305) [Régua legais](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_c2_base_da_he.py:395)

Os quatro mutantes falharam por asserção de negócio. **m1/P8-3** cortou o Partido de 283 para 240 min, com base implícita, e preservou o D1 em **11/0/11**. **m2** incluiu o ganho noturno da cauda na base da HE. **m3** repôs os marcos do template na folga e retirou do RED7 o par de 295 min. **m4** tratou o mapa vazio como chamada sem mapa e deslocou o par para a véspera. [Diffs e asserções](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:23)

A sonda usou persistência em memória. O `manage.py test` parou no import de `django.core`. O recorte em Django e a certificação pelo Code e pelo Opus ficam **[nao verificado]**. [Registro da execução](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:14)

## 11/12 15:07 · sessao d3ab12c8dc98 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: conferir a liberação e registrar o LAÇO #9 com o contrato reduzido | onde: CLAUDE.md:193

**DECIDIDO PELA LEI CLAUDE.md 7b PARADA 3, LEI-PELO-CODEX (c), e L-123: (B) REDUZIR ESCOPO | contestável.** c47 `:119` → c49 `:350`, mesmo `test_oraculo_r1_c33.py`, **3 → 3**. O #8 trocou o perfil por AST, e a c49 passou nos controles nomeados, mas o laudo voltou a bloquear por novas formas de ligação. Fechar o universo do selo é decisão técnica da PARADA 5. O precedente da seção 4 declara a fronteira documental e fixa uma catraca. A L-123 exige cobrir a classe dentro da fronteira declarada. A L-110 e a L-114 mantêm a prova do cálculo pela regra, em banco de teste. A obra segue na raia SOBRA. `x_verif_c47_r.md:1` · `x_verif_c49_r.md:1` · `x_verif_c49_r.md:5` · `x_laco_c47_r.md:7` · `CLAUDE.md:133` · `CLAUDE.md:193` · `.claude/skills/paradas-e-avais/SKILL.md:40` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:144` · `app/docs/LEIS.md:154` · `app/docs/CORTES.md:391` · `app/docs/CORTES.md:462` · `app/docs/BACKLOG.md:9`

### Contrato B

1. **Bloqueio 1 — construtor.** Fixar por arquivo e nome qualificado as **11 chamadas em 7 sítios**, por multiplicidade `1+1+1+1+1+5+1`: `_validar_intervalo_piso_legal`, `Regua.minimo_de_intervalo`, `piso_art71`, `MotorBase._intra_minima`, `_piso_intrajornada`, `test_a_tabela` e `test_ESC_15_quatro_horas_e_saida_antecipada`. Fixar também as três ligações da composição, uma em `_regua_legal`, `regua_para` e `get_motor_cct`. `x_contrato_v2.md:35` · `x_verif_c49_r.md:3` · `app/escala/tests/test_w6x1_horario_por_dia.py:29` · `app/ponto/tests/test_inventario_escala.py:473`
2. **Catraca.** Conferir por AST local o vínculo explícito e a multiplicidade de cada chamada nomeada. Original verde. Remover, duplicar, deslocar uma chamada mantendo o total ou trocar um vínculo por delegação opaca dá RED no sítio afetado. Formatação e alteração fora da fronteira ficam verdes. A lista e as multiplicidades ficam fixas no aceite desta volta. `CLAUDE.md:133` · `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:215` · `x_contrato_v2.md:35`
3. **`NAO VARRE` documental.** Sai a obrigação de descobrir leitores em toda a árvore e reconstruir ligações indiretas. Argumento padrão, decorador, subscrição de `_Opaco`, reexportação e callback de executor ficam fora como classes de descoberta. Se uma dessas formas substituir um vínculo nomeado, a catraca acusa a mudança naquele sítio. A origem de uma publicação opaca fora da fronteira fica sem prova mecânica. Assim, o próximo escape genérico tem destino definido pelo contrato, sem reabrir o bloqueio 1. `CLAUDE.md:136` · `x_laco_c47_r.md:8` · `x_verif_c49_r.md:5`
4. **Bloqueio 2 — construtor, os dois mutantes desta volta.** **DNA:** template fixo em `10`, DNA `20 → 40`, batidas `08:00–16:00`. Exigir R1 `460 → 440` no comparador e nas linhas comparadas do CSV. Com DNA `20`, espelho vazio ou `123` mantém `460` no comparador. O mutante do template dá `470/470` e o que entrega o valor do espelho dá `123`. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` · `x_verif_c49_r.md:13` · `x_verif_c49_r.md:17`
5. **Bloqueio 2 — construtor, bordas e regressão.** Aos `361`, exigir aplicado e devido `60` nos dois estados do switch. O mutante que consulta `360` só no aplicado dá `15`, com devido `60`. Preservar M1–M7, ocupação posicional, independência, as quatro bordas devidas `0/15/15/60`, aplicado `15` aos `241` e `360`, precedências, empates e controles `35`, `45` e `20 → 30`. Manter os casos ORM de previsto `300` com bruto `480`, previsto `0` com consulta `480` e CSV `60`, e perda da praça `30 → 100` com motivo e contador. `app/escala/models.py:17` · `app/ponto/motor_calculo_v2.py:2084` · `x_laco_c47_r.md:10` · `x_verif_c49_r.md:7` · `x_verif_c49_r.md:17` · `x_verif_c49_r.md:19`
6. **Pronto do construtor.** Diff só de testes, `juizes novos=0`, `padrao=fitness function`. Entregar casos e comandos reproduzíveis, com original verde e cada mutante isolado vermelho na asserção esperada. A sessão responde pelos registros em `app/docs/` e pelos recibos da pista. `CLAUDE.md:22` · `CLAUDE.md:58` · `app/docs/PLANO-PADROES.md:57` · `x_laco_c47_r.md:11` · `x_verif_c49_r.md:11`
7. **Bloqueio 2 — sessão, recibo focal.** O recorte c49 comprova `7678136d0`, `rc=0`, `Ran 82`, `skipped=1`. Para fechar, juntar SHA completo, Python, argv e labels efetivos, relação nominal dos 82, ID, condição e razão do skip, e verificar se ele deixou alguma prova de fora. Juntar os REDs iniciais de M6/M7 e, por caso e switch aplicável, original verde e mutante isolado vermelho no ORM real, com asserção, esperado e observado. Quitação desses itens e sobrevivência dos dois mutantes na inteira [nao verificado]. `x_recorte_c49.txt:2` · `x_verif_c49_r.md:9` · `x_verif_c49_r.md:17` · `app/core/tests/test_ambiente_do_run.py:52` · `app/core/tests/test_ambiente_do_run.py:57` · `app/core/runner_quarentena.py:89` · `bin/suite.sh:554`
8. **Bloqueio 3 — sessão, antes do despacho.** Conferir o literal no vivo, registrar `DESENHO ORACULO-E6-43-DEFEITOS` com lei aceita pelo B3, resposta, sítio e ID do aval, e baixar o congelamento e a pergunta como `RESPONDIDA`. Apresentar os registros dos LAÇOS #4–#8, registrar o #9 e conferir `AVAL-CONFERIDO` se exigível. A cópia ainda mostra o congelamento e a pergunta abertos. Registros no vivo e recibo de conferência [nao verificado]. `app/docs/RELATO.md:1` · `app/docs/RELATO.md:24` · `x_verif_c49_r.md:11` · `CLAUDE.md:197` · `CLAUDE.md:204` · `.claude/skills/paradas-e-avais/SKILL.md:35` · `bin/disjuntor.py:155` · `bin/disjuntor.py:1015`
9. **Bloqueio 3 — sessão, pouso.** Comprovar primeiro o pouso do comboio exigido por `COMBOIO-PELA-REGRA-1012-2130`. Depois, exigir a inteira certificada no SHA de pouso do ORACULO, opus final novo e `LEI-AKITA` no corpo do commit efetivo. O texto integral do corte 2130, o pouso prévio do comboio, o vínculo Git da candidata e os recibos de pouso [nao verificado]. `app/docs/BACKLOG.md:1996` · `app/docs/PROMPTS.md:3638` · `x_verif_c49_r.md:11` · `bin/pista_certifica.sh:6` · `CLAUDE.md:58`
10. **Corte a conferir.** A redução do selo cabe na lei existente. Para descongelar, o corte necessário é o que levanta expressamente o QUATRO item 3 e decide que o R1 entrega ao comparador o valor calculado por **batidas + cadastro + regra**. O laudo atribui essa resposta a `TUDO-ANDA-1012-1745`. Literal integral e conferência no vivo [nao verificado]. Se o corte faltar no vivo, a sessão mantém a obra congelada, sobe a pergunta específica no topo do RELATO e segue a fila independente, pela PARADA 3 e pela L-117. `app/docs/PROMPTS.md:3658` · `app/docs/RELATO.md:1255` · `x_laco_c47_r.md:18` · `x_verif_c49_r.md:11` · `CLAUDE.md:174` · `app/docs/LEIS.md:138`

## 11/12 15:02 · sessao dac4f1417b79 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: verde | proximo: comprovar a chamada real e o recibo antes de abrir construtor | onde: CLAUDE.md:204 [nao verificado]

O texto corrigido de **HOOK-STOP-V4-1012-2056** confere com o aval literal e com o código da cópia. A C5.6 resolve os dois divergentes do v10. Nenhum novo divergente foi identificado nas referências verificáveis. `x_aval.txt:1`, `x_confere_v10_r.md:7–8`, `x_contrato_c5.md:63–76`, `CLAUDE.md:29–32,193–207`

### Âncoras e identidade

- **C5.6 confere.** A primitiva `_linhas_brutas` e o adaptador `_linhas` estão em `:493–511`. `agentes_sem_entrega` chama o cursor em `:533`. O intervalo `:541–569` cobre o tratamento da parcial, o sentinela, as regex e a máquina de agentes. Contando do `RESUMO` do anexo, `:43` é a inclusão do wrapper na C2, `:22–29` cobre o Contrato C e seu parágrafo de RELATO, e `:60` é a regra de censo da C4.3. `bin/disjuntor.py:493–511,527–569`, `x_contrato_c5.md:20–29,43,60,69,71,73,76`
- **C5.1 coincide com a main fornecida.** `_b3_codigo()` abre o próprio `disjuntor.py` em `rb` e calcula `hashlib.sha256(fh.read()).hexdigest()[:16]`. A cópia hoje delega a `_codigo()`, que concatena os bytes de `disjuntor.py` e `orcamento_contexto.py`. A C5.1 fixa o insumo da main e concentra a interpretação dos resumos persistidos no arquivo identificado. As âncoras de C5.2 conferem para a forma do resumo, a comparação na retomada, a gravação e o SHA do recibo do wrapper. `x_main_b3_codigo.txt:829–833`, `x_contrato_c5.md:63–65`, `bin/disjuntor.py:479–490,818–833,920–922,930–949,972–973,1036–1039,1089–1095`, `bin/orcamento_contexto.py:260–340`, `bin/codex_pergunta.sh:1170–1181`
- **Os endereços históricos do aval estão mapeados.** Na cópia, a retomada B3 está em `:967–997,1051–1055`, a identidade em `:479–490,920–922` e `_cache_do_dia` em `:4457–4475`. Conferem também as âncoras corrigidas da porta do laudo, do ESTADO, do CLI do piso e do filtro de ID real. `x_aval.txt:1`, `x_contrato_c5.md:35–41,51,58`, `bin/disjuntor.py:479–490,920–922,967–997,1051–1055,2745–2761,2798–2815,4306,4457–4475,4551–4573,4750–4769`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536`

### Escopo e aceite

- **C5.3 aplica o universo literal.** O censo cobre sessão Claude e subagentes, incluindo B3, B1, laudo, fala, modelo, cache, agentes, contexto, piso e relato. Cobre também o conteúdo das sessões Codex lido pelos caminhos semanais, pelo ESTADO e por `codex_estado.sh`. O wrapper lê `thread_id` e eventos de erro do `codex exec --json` pelo descritor já preso ao inode. Esses caminhos entram no grep e na prova por chamador. Os exemplos de registros operacionais e consultas de metadados conferem com o código citado. `x_aval.txt:1`, `x_contrato_c5.md:67–71`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/disjuntor.py:641–652,808–820,1496–1506,2891–2904,4042–4047,4159–4163,4321–4325,4457–4475,4750–4769`, `bin/orcamento_contexto.py:114–174,265–340,377–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76,99`, `bin/codex_limite_estado.py:21–55,99–169,185–213`, `bin/gerar_estado.py:278–279,295–299`, `bin/disjuntor.py:4551–4559`, `bin/codex_estado.sh:15,24–27,54–55,69–76`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355`
- **C5.4 prova a passagem pela porta única.** Exige a cadeia real de cada entrada até a primitiva, com teto de linha, orçamento total de bytes e limite de memória retida, inclusive para chamadas que percorrem vários arquivos. A prova do prefixo inteiro, o reinício em truncamento ou troca de inode, o ganho no append e a pendência diante de leitura insuficiente preservam a retomada incremental e os juízes existentes. Conferem as âncoras da leitura, do modelo, do PreToolUse, do `/clear` e do piso. `x_contrato_c5.md:73`, `x_aval.txt:1`, `bin/disjuntor.py:496–511,864–927,967–997,1007–1033,4153–4172,4304–4325,4457–4475`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/PROMPTS.md:3604`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32`
- **C2 a C5 preservam as condições do aval.** O aceite mantém os achados 5–8 na mesma volta, a próxima vaga Opus à frente da PAREI-ESTACIONA, `prlimit` e cerca até o pouso, e o Opus final com zero leitor de transcript sem teto. O RELATO atribui o `python3 -` ao Bash da própria sessão, via `agentes_sem_entrega`. A atribuição em produção e a execução das condições de aceite ficam **[nao verificado]**. Aplicam-se L-004, L-081 e L-117. `x_aval.txt:1`, `x_contrato_c5.md:27,44,55,65–73`, `app/docs/RELATO.md:1236`, `app/docs/LEIS.md:62,108,138`

### Quesitos 3–6

- **Q3 confere.** `juiz unico` consta de `B3_LEIS`. O B3 guarda o merge de mão única da obra e a fila pendente gera aviso no Stop. O registro e o efeito da liberação desta obra ficam **[nao verificado]**. `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato cobra os seis campos da LEI-AKITA, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. A realização no diff e o recibo do commit ficam **[nao verificado]**. `x_contrato_c5.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49,53–62`
- **Q5 confere, 39 selos.** A recontagem dos `bin/tests/test_*.sh`, pelas fronteiras do JUIZ-FECHADA, deu 37 para os seis arquivos-base e dois exclusivos do wrapper, `test_acorda.sh` e `test_codex_sonda.sh`. O censo deve ser recalculado pelo diff da candidata. A bateria host e a suíte inteira verde precedem o Opus final. Resultados **[nao verificado]**. `x_contrato_c5.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói em `wt-*` o diff inteiro que toca a pétrea, incluindo os módulos comuns desse diff. O Opus final completo carimba. `x_contrato_c5.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

**Trabalho devido do construtor.** Os laços de leitura da cópia estão em `:496–511` e `:1007–1033`. `:895–912` contém a decodificação e a guarda de cauda. `_cache_do_dia` está em `:4457–4475` e `:4314` é a saída antecipada do PreToolUse. As três varreduras de sessão em `codex_limite_estado.py` seguem sem teto de leitura. A unificação e as provas de aceite na candidata ficam **[nao verificado]**. `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `x_contrato_c5.md:73`

**Limites da conferência.** A comparação com a main usa o trecho fornecido. O vínculo Git da cópia com o hash informado, os trechos dos anexos v8 e v9, o registro do disparo, a chamada comprovada pelo wrapper e o recibo ficam **[nao verificado]**. O verde é do texto. Onde o AVAL-CONFERIDO for exigível, a abertura do construtor depende da prova da chamada real e do recibo de `--grava-confere`, ou de dispensa literal do Ronald. `x_main_b3_codigo.txt:829–833`, `x_contrato_c5.md:65,67,73,75`, `CLAUDE.md:193–207`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`

## 11/12 15:01 · sessao ccf4532285ba · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir o censo estático, fechar o recibo focal e comprovar a liberação | onde: app/ponto/tests/test_oraculo_r1_c33.py:350

1. **Censo do piso, bloqueio 1 da c47 — faltando.** A troca para AST foi feita. O inventário nominal passou com 11 chamadas em sete sítios e três chamadores da composição. Os dois escapes de finalização da c47 viraram controles estáticos com RED no início da delegação. Também passaram os controles nomeados de reimportação, tupla indexada, reexportação, `__all__` importado e estrela externa. A observação do perfil até o `join` ficou fora do escopo pelo Contrato C. `x_laco_c47_r.md:7` · `x_laco_c47_r.md:8` · `app/ponto/tests/test_oraculo_r1_c33.py:26` · `app/ponto/tests/test_oraculo_r1_c33.py:486` · `app/ponto/tests/test_oraculo_r1_c38.py:78` · `app/ponto/tests/test_oraculo_r1_c38.py:114` · `app/ponto/tests/test_oraculo_r1_c38.py:139`
   
   **Acréscimo exato.** Resolver argumentos padrão e decoradores antes de vincular o nome da nova função. Em memória, após importar o piso como `oficial`, `def oficial(valor=oficial(300))` deu inventário vazio tanto no módulo quanto dentro de função. A chamada adicional também passou pelo inventário da cópia inteira, que permaneceu em 11 + 3. Exigir uma chamada no sítio do argumento padrão e zero com o import neutro. Preservar a origem da publicação ao subscrever um `_Opaco`: `ponte = {"piso": oficial}` seguido de `ponte["piso"](300)` deu RED na linha 3, quando a publicação está na linha 2. Cobrir também `run_in_executor(None, escolher(oficial), 300)`, que deu inventário vazio. Exigir RED no sítio da delegação e verde com callback neutro. `app/ponto/tests/test_oraculo_r1_c33.py:276` · `app/ponto/tests/test_oraculo_r1_c33.py:310` · `app/ponto/tests/test_oraculo_r1_c33.py:350` · `app/ponto/tests/test_oraculo_r1_c33.py:415` · `app/ponto/tests/test_oraculo_r1_c33.py:488` · `app/ponto/tests/test_oraculo_r1_c36.py:44`

2. **Bateria e recibo focal, bloqueio 2 da c47 — feito no código, faltando no recibo.** A c39 mantém M1–M7, previsto `300` com bruto `480`, previsto `0` com consulta de `480` e CSV `60`, e perda da praça com `30 → 100`, motivo e contador. Preserva precedências, empates e controles `35`, `45` e `20 → 30`. Aos `241` e `360`, exige aplicado `15` nos dois switches e verifica os mutantes que dão `0` e `60`, respectivamente, com devido `15`. `app/ponto/tests/test_oraculo_r1_c39.py:265` · `app/ponto/tests/test_oraculo_r1_c39.py:278` · `app/ponto/tests/test_oraculo_r1_c39.py:299` · `app/ponto/tests/test_oraculo_r1_c39.py:359` · `app/ponto/tests/test_oraculo_r1_c39.py:374` · `app/ponto/tests/test_oraculo_r1_c39.py:415` · `app/ponto/tests/test_oraculo_r1_c39.py:438`
   
   **Acréscimo exato da sessão.** O recorte mostra `7678136d0`, `rc=0`, `Ran 82` e `skipped=1`. Os dez módulos propostos declaram 59 métodos. Anexar SHA completo, Python, labels efetivos, relação nominal dos 82, ID do skip e a condição e razão exatas que o acionaram. Anexar os REDs iniciais de M6/M7 e, por caso e switch aplicável, original verde e mutante isolado vermelho no ORM real, com asserção, esperado e observado. **Qual teste pulou, se o skip é legítimo e se omite uma prova** ficam [nao verificado]. O runner remove a quarentena antes da execução e a registra como `QUARENTENA-PODADO`. O comando proposto com `-- --verbosity 2` encaminha a execução à VM na cópia, portanto também falta o argv efetivo da pista. `x_red_c49.txt:1` · `x_laco_c47_r.md:15` · `app/core/tests/test_ambiente_do_run.py:52` · `app/core/tests/test_ambiente_do_run.py:56` · `app/core/runner_quarentena.py:65` · `app/core/runner_quarentena.py:89` · `bin/suite.sh:551`

3. **Liberação e ordem de pouso, bloqueio 3 da c47 — fora do escopo do construtor, pendente da sessão.** O literal fornecido descongela a construção e decide a fonte do R1. O topo e a pergunta de desenho seguem abertos na cópia. **Acréscimo exato da sessão:** apresentar a conferência do literal no vivo, o registro `DESENHO ORACULO-E6-43-DEFEITOS` com lei, resposta, sítio e ID do aval, a baixa `RESPONDIDA`, os laços #4–#8 e `AVAL-CONFERIDO` se exigível. Para pousar, comprovar também o pouso prévio do comboio e a `LEI-AKITA` no corpo do commit efetivo, além da inteira certificada no SHA de pouso e do opus final novo. Os cinco blobs coincidem com as pós-imagens do patch. O vínculo Git ao SHA completo, o corpo do commit e os recibos de pouso ficam [nao verificado]. `x_tudo_anda.txt:1` · `x_laco_c47_r.md:16` · `app/docs/RELATO.md:1` · `app/docs/RELATO.md:24` · `diff_c47_c49.patch:1` · `CLAUDE.md:58` · `bin/pista_certifica.sh:6`

**Origem do R1 e TUDO-ANDA (1).** A testemunha exigida foi implementada. Com batidas `08:00–16:00` e pausa cadastrada `20`, o comparador recebe R1 `460` com espelho vazio e com espelho sintético `123`. Com o espelho fixo em `123`, a pausa `40` leva o R1 a `440`. O teste observa o comparador real, confere `460/440` nas linhas comparadas do CSV e exige RED se o argumento do comparador passar de `460` a `123`. No caso vazio, o teste confere `460` no comparador e batidas e pausa no CSV. O delta injeta a resposta do espelho e usa o caminho real `Command.handle → carregar_periodo → CSV`. `x_laco_c47_r.md:9` · `x_tudo_anda.txt:1` · `app/ponto/tests/test_oraculo_r1_c39.py:169` · `app/ponto/tests/test_oraculo_r1_c39.py:202` · `app/ponto/tests/test_oraculo_r1_c39.py:395` · `app/ponto/management/commands/e6_oraculo.py:363` · `app/ponto/management/commands/e6_oraculo.py:396`

**Esperados e mutante sobrevivente.** Os valores diários vêm de `480 − 20/40` pela L-032, em linha com o caso de pausa por duração da bateria. As bordas `0/15/15/60` vêm do art. 71. A L-034/O211 sustenta a seleção da aplicação e o empate entre aplicações. `30/100` são valores cadastrados na fixture e `35/45/20` são estímulos controlados. A fonte escrita separada para todos os desempates de rótulo entre pisos iguais fica [nao verificado]. `app/docs/LEIS.md:80` · `app/docs/LEIS.md:82` · `app/docs/LEIS.md:136` · `app/docs/PROMPTS.md:1074` · `app/docs/PROMPTS.md:1221` · `app/escala/models.py:6` · `app/ponto/tests/test_oraculo_r1_bateria.py:132` · `app/ponto/tests/test_oraculo_r1_c39.py:41` · `app/ponto/tests/test_oraculo_r1_c39.py:418` · `app/ponto/tests/test_oraculo_r1_c39.py:440`

O mutante que lê a duração do template vigente no lugar da duração congelada no DNA passa pela testemunha atual porque a fixture grava o mesmo valor nos dois. Para fazê-lo morrer em `test_r1_entregue_ao_comparador_e_publicado_no_csv_depende_do_cadastro`, fixar a pausa do template em `10` e variar só o DNA entre `20` e `40`. Na sonda em memória, os esperados `460/440` viraram `470/470` no mutante. Outra lacuna é o aplicado aos `361`: arredondar só essa consulta para `360` dá aplicado `15` com devido `60`. `test_quatro_bordas_do_art71_nos_dois_estados_do_switch` deveria exigir aplicado `60` aos `361` nos dois switches. Sobrevivência na inteira [nao verificado]. `app/docs/LEIS.md:71` · `app/ponto/oraculo_r1_dados.py:80` · `app/ponto/tests/test_oraculo_r1_c39.py:111` · `app/ponto/tests/test_oraculo_r1_c39.py:129` · `app/ponto/tests/test_oraculo_r1_c39.py:383` · `app/ponto/tests/test_oraculo_r1_c39.py:395` · `app/ponto/motor_calculo_v2.py:2084`

**Asserções anteriores.** Sim, o delta retira as provas por execução de erro, perfil, `join`, retorno da fixture e repetição da mesma expressão. A nova multiplicidade conta duas expressões no fonte. A c39 também perde a asserção dinâmica e o mutante de alias pré-capturado no ramo da praça. O inventário estático cobre esse sítio, e o RED do alias consta do relato do construtor. A ocupação posicional e o selo de independência foram preservados. A história anterior à base c47 fica [nao verificado]. `diff_c47_c49.patch:1` · `app/ponto/tests/test_oraculo_r1_c36.py:26` · `app/ponto/tests/test_oraculo_r1_c37.py:75` · `app/ponto/tests/test_oraculo_r1_c38.py:93` · `app/ponto/tests/test_oraculo_r1_c38.py:173` · `app/ponto/tests/test_oraculo_r1_c39.py:309` · `app/ponto/tests/test_oraculo_r1_c33.py:466` · `app/ponto/tests/test_oraculo_r1_independencia.py:190` · `x_c49_r.md:1`

**Isolamento.** A c39 usa instante fixo, fixtures próprias no banco de teste e CSV em memória. As threads aparecem em texto analisado pelo AST. O delta é restrito a cinco arquivos de teste, com zero `except` novos que engulam erros e zero fallbacks novos de cálculo. `_mutar` exige uma ocorrência do trecho e restaura o código em `finally`. `app/ponto/tests/test_oraculo_r1_c23.py:16` · `app/ponto/tests/test_oraculo_r1_c39.py:51` · `app/ponto/tests/test_oraculo_r1_c39.py:82` · `app/ponto/tests/test_oraculo_r1_c39.py:147` · `app/ponto/tests/test_oraculo_r1_c39.py:199` · `app/ponto/tests/test_oraculo_r1_c38.py:93` · `diff_c47_c49.patch:1`

## 11/12 15:01 · sessao a0cdda338811 · - · - · origem=Ronald (tmux)

- A testemunha de origem R1 existe. Mantém as batidas `08:00–16:00`, exige `460` no comparador com espelho vazio e com `123`, depois exige `440` com cadastro `40` e espelho `123`. O mutante troca `460` por `123` no comparador e a asserção exige o RED. O espelho fornece respostas sintéticas por mock. O CSV confere o R1 nas linhas comparadas e confere batidas e pausa também com espelho vazio. A execução nominal no ORM permanece [nao verificado]. `app/ponto/tests/test_oraculo_r1_c39.py:96`, `:169`, `:202`, `:223`, `:395`, `:413`
- A testemunha permite uma troca indevida da fonte de cadastro. Em sonda em memória, ler a duração do template atual no lugar do DNA congelado produziu os mesmos `460/440`, pois a fixture grava a mesma duração nos dois. Com template fixo em `10` e DNA `20→40`, o original deu `460→440` e o mutante deu `470→470`. Acrescentar esse contraste à própria testemunha da origem. A sobrevivência na suíte inteira permanece [nao verificado]. `app/docs/LEIS.md:71`, `app/ponto/oraculo_r1_dados.py:80`, `app/ponto/tests/test_oraculo_r1_c39.py:111`, `:129`, `:395`
- O censo perdeu uma autoridade em função chamada na inicialização antes de reimportar o neutro. A sonda em memória observou zero para reimportação anterior e posterior à invocação porque o corpo resolve nomes depois de todo o módulo. Acrescentar controle com chamada local direta antes e depois do reimport, exigindo um sítio na função apenas quando o reimport vier depois. `app/ponto/tests/test_oraculo_r1_c33.py:60`, `:298`, `:415`, `app/ponto/tests/test_oraculo_r1_c38.py:143`
- O censo também devolveu zero para `ThreadPoolExecutor` usado por `with`, com `pool.submit(identidade(oficial), 300)`. Acrescentar a delegação com origem na linha da submissão e manter inventário vazio com callback neutro. `app/ponto/tests/test_oraculo_r1_c33.py:40`, `:312`, `:393`
- O recibo de `82` ainda precisa de 23 IDs além dos 59 nominais e da identidade e razão do skip [nao verificado]. A quarentena poda antes da execução e tem contagem própria. O comando proposto tem `--verbosity 2` após `--`, combinação que o roteador da cópia encaminha à VM, de modo que o argv e a rota efetivos também precisam do recibo. `x_red_c49.txt:1`, `app/core/runner_quarentena.py:75`, `bin/suite.sh:554`, `app/core/tests/test_ambiente_do_run.py:50`

## 11/12 15:01 · sessao ee882ea17c09 · - · - · origem=Ronald (tmux)

**Censo do piso — faltando.** Reproduzi um falso verde no inventário integral da cópia. Acrescentei em memória `from escala.models import piso_intervalo_art71 as _extra` seguido de `def _extra(minutos=_extra(300))`. Python avalia o default enquanto `_extra` ainda aponta para a autoridade. O censo publica a nova função primeiro e perde a chamada. O original e o mutante passaram com os mesmos 14 registros. Acréscimo exato: percorrer defaults e decoradores com os vínculos vigentes antes de publicar o nome, e exigir chamada adicional em controles no módulo e na função, com um controle neutro. `app/ponto/tests/test_oraculo_r1_c33.py:350` · `app/ponto/tests/test_oraculo_r1_c33.py:486`

**Opacidade — faltando.** Em sonda, `asyncio.get_running_loop().run_in_executor(None, escolher(oficial), 300)` devolveu inventário vazio. O ponto de delegação pertence à cadeia do piso e `escolher(oficial)` é opaco. Em outra sonda, `ponte = {"piso": oficial}` seguido de `ponte["piso"](300)` reportou a chamada, `leitor.py:3`, como origem da opacidade, embora a publicação esteja em `leitor.py:2`. Acréscimo exato: registrar a delegação ao executor, preservar a origem de uma base já opaca ao subscrever e adicionar controles com autoridade e neutro. `app/ponto/tests/test_oraculo_r1_c33.py:276` · `app/ponto/tests/test_oraculo_r1_c33.py:310` · `app/ponto/tests/test_oraculo_r1_c33.py:415`

**Mutante do aplicado.** Aos `361`, `MotorBase._intra_minima` pode devolver `15` só no aplicado, deixando devido `60` e mantendo a expressão do piso e seu sítio. A matriz focal exige aplicado só em `241` e `360`. `test_quatro_bordas_do_art71_nos_dois_estados_do_switch` deveria cair ao exigir `{'60'}` aos `361` em ambos os switches. Sobrevivência na inteira [nao verificado]. `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/tests/test_oraculo_r1_c39.py:374`

**Asserções retiradas pelo redesenho.** A multiplicidade de execução, o erro de inicialização, a interrupção do perfil, os testes de término de threads, o retorno executado dos controles de estrelas e o recibo em runtime da chamada extra na praça saíram no delta. O censo estático cobre a multiplicidade no fonte e os dois escapes de finalização como delegações opacas. `app/ponto/tests/test_oraculo_r1_c36.py:17` · `app/ponto/tests/test_oraculo_r1_c37.py:66` · `app/ponto/tests/test_oraculo_r1_c38.py:78` · `app/ponto/tests/test_oraculo_r1_c38.py:173` · `app/ponto/tests/test_oraculo_r1_c39.py:307`

**Recibo.** Os cinco blobs correspondem às pós-imagens do patch. Vínculo ao commit [nao verificado]. A quarentena remove testes antes de executar e os publica separadamente como `QUARENTENA-PODADO`. O `skipped=1` agregado deixa ID, condição e legitimidade [nao verificado]. `diff_c47_c49.patch` · `app/core/runner_quarentena.py:65` · `app/core/runner_quarentena.py:89`

## 11/12 15:00 · sessao eb0c7b49b3c0 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Apliquei a c10 do D2. A validação passa `1` para o plantio avulso bem-sucedido, `2` para o par confirmado e `0` para a âncora recusada. O lote soma seus plantios e usa o mesmo total no retorno e na resolução. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:841) · [materializacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:2525) [nao verificado]

Na c9, os selos de `hora` avulsa e do par falharam com total `0`. Na c10, **53 testes locais passaram**. Os cinco mutantes falharam nas asserções esperadas ao descartar a contribuição avulsa, descartar a do par, forçar `1` na recusa, substituir a soma por `n_mat = 1` ou reduzir o total inicial a um booleano. O [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:9) contém os diffs aplicáveis, o comando Django e a mensagem de commit. [nao verificado]

Um teste auxiliar parou no import de `django.db.models.Prefetch`. A bateria Django, a suíte inteira, a certificação pelo Code e pelo opus e os resultados de produção ficam [nao verificado]. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:103) [nao verificado]

## 11/12 14:59 · sessao b6aa65ed93ea · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Entreguei a F8 em [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1), com o selo comportamental da lavra, a decisão compartilhada da fila, a conferência do TXT no FURO4 e o registro de `competencia_ja_paga`. O relatório inclui o comando do CI, 20 patches de mutação e a mensagem de commit. [nao verificado]

Passaram 43 testes sem banco. Os 20 patches passaram em `git apply --check` e foram rejeitados em sondas com dublês. O RED-CERTO pelas portas Django e a persistência seguem **[nao verificado]**. A cópia parou ao importar `django.core`, antes de carregar a suíte. [Execução](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:14) · [manage.py](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/manage.py:11) [nao verificado]

O POST do app retorna HTTP 409 se a empresa do colaborador mudar enquanto aguarda a trava. [api/views.py](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/api/views.py:2612)

## 11/12 14:58 · sessao b72c22a63fa4 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: corrigir a atribuicao da vespera e certificar o RED7 | onde: app/ponto/turnos.py:1266

**DECIDIDO PELA LEI L-020 e L-085: opção (2), erro de atribuição | contestável.** Na fixture, 04/11 é folga com `CelulaDia` gravada e sem marcos. O par `01:04–05:59` começa em 05/11 e fica nesse dia pelo próprio juiz. O gabarito de **17,35 h** está certo para essa fixture. [app/docs/LEIS.md:71,117] [CLAUDE.md:125–132] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:68–76,113–121,193–196] [app/ponto/turnos.py:253–256] [app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:42–45]

A chave de 04/11 falta no **mapa de marcos** porque o leitor só inclui dias com `dna.marcos`. O gerador também deixa `marcos=None` na folga, portanto a opção (3) reproduziria a mesma entrada do pareador. Em `_vespera`, o `.get(ontem, _bm_all)` fornece um plantão fictício de 04/11. O motor recebe esse dia e corta o par antes da apuração porque a fixture pede a janela a partir de 05/11. A opção (1) cristalizaria esse descarte no teste. [app/escala/utils.py:85–109] [app/ponto/management/commands/gerar_celulas.py:73–109] [app/ponto/turnos.py:1220–1223,1266–1267] [app/ponto/motor_calculo_v2.py:2724–2731,2784–2792] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:202–212] [app/docs/LEIS.md:136] [app/docs/CORTES.md:391] [nao verificado]

### Conta pela regra

| Dia julgado | Cadastro e batidas | Resultado esperado |
|---|---|---|
| 04/11 | Folga, sem marcos e sem batida na fixture. | **0 min atribuídos**. [app/ponto/tests/test_ramo2b_turno_que_cruza.py:68–76,117–121,193–196] |
| 05/11, par da madrugada | `01:04 E → 05:59 S`. Para o turno cadastrado de 05/11, os marcos são 05/11 às 18:00 e 06/11 às 06:00. As duas pontas do par distam mais de 3 h dos respectivos marcos. | **295 min trabalhados**, dos quais **236 min noturnos de relógio** até 05:00. A L-084 mantém o par integral. [app/docs/LEIS.md:116–117] [app/ponto/janela_he.py:41–61] [app/ponto/motor_calculo_v2.py:1796–1808] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:113–121] |
| 05/11, plantão 12x36 | `17:58 E → 06:26 S` de 06/11. Janela ativa, piso zero, sem autorização de HE. | **746 min trabalhados** = 720 até 06:00 + 26 de cauda. **2 min** ficam fora na entrada, **26 min** ficam pendentes na saída e a **base de HE do plantão é 720 min**, com **420 min noturnos de relógio**. [app/docs/LEIS.md:115] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:113–121,175–179] [app/ponto/motor_calculo_v2.py:2020–2038,3129–3139] |

Em 05/11, a lavratura deve somar **(295 + 746) / 60 = 17,35 h**, com **656 min noturnos de relógio** nos dois pares e **HE50 + HE100 = 0** pela régua 12x36 da fixture. Os **746 / 60 = 12,4333 h** do recorte correspondem só ao plantão. A correção da guarda foi sondada em memória: os dias dos pares passaram de `04, 05` para `05, 05`. Com véspera prevista ou chamada sem mapa, permaneceram `04, 05`. Lavratura pós-cura em Django e valores de produção [nao verificado]. [app/ponto/motor_calculo_v2.py:3172–3182,3227–3248] [app/ponto/services/dia_pago.py:207–216] [app/ponto/turnos.py:253–276,1266–1267] [x_r_construtor_p11.md:5–9]

### Brief p12

1. **Cauda do Partido.** Manter a opção (a) da p9. Certificar `03:00–07:43` com **283 trabalhados, base 240, 43 pendentes na Gestão e HE zero**. No D1, provar **11 trabalhados, base zero e 11 pendentes**, com as pontas e o dia julgado. Rodar o mutante P8-3, que deve derrubar o primeiro caso para **240 trabalhados com base implícita**, preservando D1. [app/docs/LEIS.md:115] [app/ponto/tests/test_par_pelo_turno_p5.py:10–65] [x_laco_p9_r.md:32,40]
2. **Selo SHA.** Depois de conferir o corpo autorizado no diff, atualizar o esperado de `MotorTurnoPartido` para `259e12eae06c492624a82875d9c504d6d4addd787d7f8dbe3fe0c91f869273b8`, medido nesta cópia com o recorte usado pelo selo. O corpo de `MotorTurnoPartidoNoturno` produz o SHA já esperado. O item segue como previsto na p11. [app/ponto/tests/test_ramo2b_c2u_escopo.py:73–81] [app/ponto/motor_calculo_v2.py:3252,3956–3963] [x_aval_2130.txt:1]
3. **RED numérico da régua `legais`.** Trocar a chamada privada da linha 401 por prova nos resultados públicos de `calcular_mes`. Manter P2 com **240 trabalhados e noturnos de relógio**, **1920/7 legais**, **base 180 às 04:00**, **60 pendentes** e **intra zero**. Com P1 de 221 min, `221 + 180 + 180/7 − 420 = 47/7`, dentro dos 10 min, portanto **HE50 zero**. Se o ganho da cauda entrar na base, a conta passa a **107/7 min de HE50**. Acrescentar o controle com entrada às 18:15, P1 de 225 min e **75/7 min de HE50** esperados. Registrar a divergência numérica real no `HEAD~1` e o verde na candidata. O `AttributeError` fornecido deixa essa prova pendente. O item segue independente do RED7. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:63–64,99–103,382–410] [app/ponto/motor_calculo_v2.py:3517–3540] [x_recorte_p10.txt:10–18] [nao verificado]
4. **Atribuição do RED7.** Em `parear_turnos::_vespera`, linha **1266**, restaurar o contrato da linha 1223: com mapa fornecido, consultar `marcos_por_dia.get(ontem)`; na chamada sem mapa (`None`), usar `_bm_all`. `_data_do_turno` continua julgando o início. Levar a cura em mão única à fatia **MOTOR-LE-O-TURNO-DIA-DO-PAR**, que já tem `_vespera` como sítio. Na p12, provar o dia e os minutos de **cada par** no mapa entregue ao `DiaPago`, manter **17,35 h** e **HE zero**, e rodar os controles de véspera prevista, véspera em folga e chamada sem mapa. [app/ponto/turnos.py:253–276,1220–1223,1262–1267] [app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:25–45] [app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:160–176] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:296–307] [app/docs/BACKLOG.md:2118]

O item 4 atua no juiz existente e aplica a zona inviolável da **grade e célula soberanas**. O `!` PAR do COMBOIO cobre `motor_calculo_v2.py` dentro do escopo da PAR. A cura de `_vespera` segue pelo dono registrado, com DIFF por rubrica na sombra. Para certificar o comboio, conferir os quatro invariantes, um escritor de `PeriodoCalculo.c9`, a bateria dos 45 labels e os 29 casos V6 com negativos, DIFF sombra e Opus final. `GUARDA_COMPETENCIA`, o gravado da exportada e a porta do export ficam protegidos. Identidade Git da cópia, RED numérico no `HEAD~1`, bateria pós-cura, mutante, DIFF e Opus [nao verificado]. [CLAUDE.md:118–132,154–160,170–184] [app/docs/BACKLOG.md:1996,2118,2150,2863] [x_aval_2130.txt:1] [x_laco_p9_r.md:41–42]

## CENSO

- **leitores:** `_vespera` lê o mapa de marcos. `turnos_de_batidas` e a porta de `turnos_do_colab` usam o pareador. O motor lê `Turno.data_turno`, recorta pelo dia julgado e publica `resultado.dia_da_jornada`. `dia_pago.lavrar` lê esse mapa e soma os minutos. A Gestão lê as pontas publicadas por dia julgado. [app/ponto/turnos.py:1266,1584–1586,1906–1921,2004–2010] [app/ponto/motor_calculo_v2.py:2724–2731,2789–2792,3087] [app/ponto/services/dia_pago.py:128–132,207–216] [app/ponto/janela_he.py:202–229] [nao verificado]
- **escritores:** `montar_dna` produz os marcos congelados. `_mk` materializa `Turno.data_turno` pela resposta de `_data_do_turno`. `calcular_mes` publica o mapa do motor e atribui `PeriodoCalculo.c9` a partir do par julgado. `dia_pago.lavrar` grava as linhas de `DiaPago`. [app/ponto/management/commands/gerar_celulas.py:73–109] [app/ponto/turnos.py:280–292] [app/ponto/motor_calculo_v2.py:2823–2825,3087] [app/ponto/services/dia_pago.py:387–405]
- **DECISOES:** opção (2) pela L-020 e L-085. A L-084 resolve a medida do par da madrugada e a L-097(b) resolve a cauda do plantão. O V6 conserva o separador por classe. O registro R1 V3 manda julgar pelas batidas vigentes e mantém `_vespera` com o dono já registrado. Nenhuma lei nova pela L-117. [app/docs/LEIS.md:71,115–117,138] [app/docs/BACKLOG.md:2118,2150] [CLAUDE.md:174–184]
- **perguntas de lei: 0.** [CLAUDE.md:174–184]

## 11/12 14:57 · sessao becd5544f4d5 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o recorte c58 e executar os 23 selos de dois aliases | onde: x_recorte_c57.log:2053

Os dois bloqueios são o recorte vermelho e a prova de dois aliases pendente. O recorte descobriu 231 testes, com 20 `ERROR`, 9 `FAIL` e 23 `skipped`. A execução dos mesmos labels em `fe593083e` fica [nao verificado]. A comparação abaixo usa os arquivos dos dois commits e o anexo raspado. Entrego o `r.md` nesta resposta, em modo somente leitura. `x_recorte_c57.log:2,2051–2053` · `x_comando_recorte.txt:3`

## 1. Os 20 ERROR e 9 FAIL

### 19 ERROR por quebra do contrato do crédito parcial

**Regressão de `fe593083e..fc9c0bec1`.** O mensal e o espelho entregam o colaborador à apuração por fatia. A fatia passa `colab.id` ao motor, que encaminha esse inteiro a `parciais_com_ponta_por_dia`. O diff passou a exigir uma instância no serviço de crédito. A exceção ocorre na leitura de `_state`, antes da consulta de ausências, inclusive em dias sem parcial. Na base, a mesma chamada por PK chegava ao filtro ORM `colaborador=colab`. Isso prova a origem nova desse `AttributeError`. O resultado completo dos testes na base fica [nao verificado]. `app/ponto/services/fechamento.py:413–418,1030` · `app/ponto/services/espelho.py:1199–1203` · `app/ponto/motor_calculo_v2.py:1283–1284,1363–1373,2533` · `fe593083e:app/ponto/services/credito_parcial.py:23–31` · `fe593083e:app/ponto/turnos.py:2618–2630` · `x_recorte_c57.log:942–950`

Trecho causal do diff em `app/ponto/services/credito_parcial.py:23–31`:

```diff
-    parciais = parciais_vigentes()
+    using = colab._state.db
+    parciais = parciais_vigentes(using=using)
+    pagos = abonam_vigentes(using=using)
```

Na tabela, `C2` é `app/ponto/tests/test_folha_online_defasagem_c2.py` e `Folha` é `app/ponto/tests/test_folha_online_defasagem.py`. As linhas de código indicam onde cada teste chamou a lavra inicial. `C2:50–53` · `Folha:905–911`

| ERROR | Código | `x_recorte_c57.log` |
|---|---|---|
| `test_mover_feriado_passado_preserva_as_duas_competencias` | `C2:101` | `:909,950` |
| `test_reativar_aplicacao_relavra_e_repetir_preserva_a_foto` | `C2:146` | `:953,991` |
| `test_regime_relavra_aberta_e_a_via_generica_relavra_exportada_liberada` | `C2:170` | `:994,1032` |
| `test_aprovar_atestado_preserva_mensal_e_diario_exportados_na_guarda` | `Folha:1635` | `:1035,1076` |
| `test_atestado_parcial_aprovado_e_movido_relavra_origem_e_destino` | `Folha:1026` | `:1079,1120` |
| `test_cadastrar_aplicacao_de_convencao_relavra_o_adicional_noturno` | `Folha:1599` | `:1123,1161` |
| `test_cadastrar_feriado_futuro_regenera_e_emite_pedido` | `Folha:1214` | `:1164,1205` |
| `test_cadastrar_feriado_hoje_e_passado_preserva_foto_e_celula` | `Folha:1152` | `:1208,1249` |
| `test_cadastrar_feriado_passado_encerra_falta_espuria_com_trilha_sem_pedido` | `Folha:1194` | `:1252,1293` |
| `test_desativar_aplicacao_de_convencao_relavra_o_adicional_noturno` | `Folha:1616` | `:1296,1334` |
| `test_desfazer_retratacao_recompoe_o_turno_que_cruza_a_competencia` | `Folha:956` | `:1337,1375` |
| `test_edicao_mista_futuro_para_passado_entre_competencias` | `Folha:1250,1315` | `:1378,1422` |
| `test_edicao_mista_futuro_para_passado_na_mesma_competencia` | `Folha:1250,1309` | `:1425,1469` |
| `test_edicao_mista_passado_para_futuro_entre_competencias` | `Folha:1250,1312` | `:1472,1516` |
| `test_edicao_mista_passado_para_futuro_na_mesma_competencia` | `Folha:1250,1306` | `:1519,1563` |
| `test_editar_regime_da_empresa_relavra_o_adicional_noturno` | `Folha:1567` | `:1566,1604` |
| `test_editar_regua_sindical_relavra_o_adicional_noturno` | `Folha:1580` | `:1607,1645` |
| `test_excluir_feriado_passado_preserva_foto_e_celula` | `Folha:1165` | `:1648,1689` |
| `test_mover_feriado_futuro_para_hoje_ou_passado_regenera_sem_pedido`, destino **10/11** | `Folha:1173–1181` | `:1692,1729` |

### 1 ERROR em cascata na fixture de feriado

`test_mover_feriado_futuro_para_hoje_ou_passado_regenera_sem_pedido`, destino **09/11**. O primeiro `subTest` insere o feriado nacional de 11/11, quebra na lavra e deixa de chegar ao `delete` no fim do corpo. O segundo `subTest` tenta inserir a mesma chave e toma `IntegrityError` antes do POST de edição. **Defeito de isolamento de teste preexistente, exposto pela regressão.** Na base, a fixture já reutilizava a chave e só limpava no fim. A duplicidade numa execução da base fica [nao verificado]. `Folha:1173–1190` · `app/core/models.py:12–15,24–28` · `fe593083e:app/ponto/tests/test_folha_online_defasagem.py:367–384` · `x_recorte_c57.log:1692–1732,1801–1802`

### 5 FAIL explicados pelo rollback da etapa de célula

**Regressão de execução causada pela combinação dos diffs.** A base encerrava o `atomic` da reconciliação e somava seus resultados antes de abrir outro `atomic` para a fábrica e a ponta pequena. Em c57, `decidir_eventos` ficou no mesmo `atomic` dos efeitos e da baixa. Quando o crédito parcial recebe o inteiro, a exceção desfaz carimbos e retratações e interrompe a publicação dos contadores. Os dois testes de órfã chegaram à asserção após a porta real devolver sucesso e preencher a instância. A releitura trouxe via vazia. Os cinco traces da ponta pequena chegam ao mesmo `_state`. A associação individual de cada trace a um teste, no log paralelo, fica [nao verificado]. `fe593083e:app/chamados/reconciliador.py:1634–1653` · `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:332–355,426–433` · `app/chamados/tests/test_c20_juiz3_outbox.py:250–311` · `app/ponto/services/ponta_pequena.py:49–62,94–118` · `x_recorte_c57.log:382–426,428–472,569–613,689–733,735–779`

Trecho causal do diff em `app/chamados/reconciliador.py:1684–1706,1874–1884`. Estas linhas entram no `atomic` que já executou `_processar_eventos_do_colaborador`:

```diff
+                                if not falhas:
+                                    perguntar_por_eventos(colab, eventos_de_celula, agora)
+                                    efeitos['ponta_pequena'] += decidir_eventos(colab, eventos_de_celula, agora)
```

Na tabela, `Guarda` é `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py` e `C20` é `app/chamados/tests/test_c20_juiz3_outbox.py`.

| FAIL | Efeito observado e código | `x_recorte_c57.log` |
|---|---|---|
| `test_A2_evento_orfa_entrega_coluna_nula_e_resposta_none` | Via persistida vazia em vez de `fantasma`. `Guarda:345–355,458–459` | `:1831,1857` |
| `test_A2_evento_orfa_usa_foto_anterior_a_validacao` | Via persistida vazia depois do retorno bem-sucedido da porta. `Guarda:345–355,461–463` | `:1862,1888` |
| `test_MORDE_consumir_2x_e_1_retratacao` | Primeira passagem devolve `premissa=0`; o teste espera 1. `C20:299–311` | `:1959,1979` | [nao verificado]
| `test_RED_turno_fechado_pelo_recompute_o_consumidor_retrata_o_pai_e_o_furo_espera_a_celula` | Pai segue `aberto` depois do consumo. `C20:270–284` | `:2003,2024` |
| `test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo` | Furo segue `em_analise` depois do rejulgamento e do consumo. `C20:286–297` | `:2027,2048` |

### 4 FAIL restantes

| FAIL | Causa e classificação | `x_recorte_c57.log` |
|---|---|---|
| `test_A2_evento_celula_absolveu_exclui_validada_apos_selecao` | **Instrumentação de teste preexistente invalidada pelo diff.** A chamada mudou de `trava_do_colaborador(_cid)` para `trava_do_colaborador(colab)`. O espião compara o argumento bruto com um PK inteiro, então a validação interposta fica sem executar e a candidata permanece na seleção. A chamada da base correspondia à comparação do espião. `fe593083e:app/chamados/reconciliador.py:732` · `app/chamados/reconciliador.py:734–744` · `app/chamados/models.py:3151–3157,3186,3207` · `Guarda:54–69,323–344,375–378` | `:1805,1828` |
| `test_RED_prefetch_velho_esconde_validacao_so_na_sequencia` | **Mesmo defeito de instrumentação.** `interposta=[]` encerra o teste antes da asserção que mede se o C6 leu a validação vigente. Os mutantes de E2 também estão presos às grafias antigas de `atomic()` e da chamada com `_cid`. `fe593083e:app/chamados/reconciliador.py:732` · `app/chamados/reconciliador.py:734–744` · `Guarda:54–114,385–414` | `:1893,1919–1926` |
| `test_15_atomicidade_chamado_followup` | **Injeção de teste preexistente invalidada pelo diff.** A base usava `FollowupChamado.objects.create`, o alvo do patch. O diff cria `notas = FollowupChamado.objects.using(using)` e chama `notas.create`, inclusive no alias `default`. A exceção injetada fica fora desse caminho. O receiver abrange status e nota no mesmo `atomic`. O log mostra `resolvido` onde se esperava `aberto`; a asserção para antes da contagem de notas. O teste 11 usa o mesmo patch e seu `ok` fica sem prova da injeção. `fe593083e:app/chamados/services/nota.py:102–107` · `app/chamados/services/nota.py:88–90,105–112` · `app/chamados/signals.py:42–58` · `app/chamados/tests/test_signals.py:203–223,277–301` | `:550–551,1929,1953–1956` |
| `test_MORDE_falha_na_premissa_deixa_o_evento_do_colab_pendente` | **Regressão no diagnóstico persistido.** A base acrescentava `premissa ch=<pk> <classe>: <mensagem>`. O diff ativa `etapa_da_celula(...)` e acrescenta `if frota_mensal_estrita(...) or pai_pertence_a_etapa(...): raise` antes dessa anotação. O tratamento externo carimba apenas classe e mensagem. O teste passou pelas asserções de falha e pendência e encontrou uma tentativa com `RuntimeError: juiz da premissa`, sem o chamado. `fe593083e:app/chamados/reconciliador.py:1950–1953` · `app/chamados/reconciliador.py:1693,1704–1714,2017–2022` · `app/ponto/services/frota_mensal.py:49–60` · `C20:313–333` | `:646–665,1982–2000` |

**Recorte de base para o executor autorizado.** Os defeitos de fixture e instrumentação acima já têm suas origens localizadas. A ocorrência dos vereditos observados na base é [nao verificado]. Use uma worktree limpa em `fe593083e`, os mesmos 20 labels e o mesmo `-v 2` do anexo, que seleciona a rota VM. O c48 com 296 verdes usou outro conjunto de labels, conforme o enunciado; sua lista exata e seu log estão [nao verificado]. `x_comando_recorte.txt:2–3` · `bin/suite.sh:551–555,886–896`

```bash
bash /home/ronald/saas-hasner/bin/suite.sh --dir "$WT_BASE_FE593083E" --only "\ [nao verificado]
ponto.tests.test_folha_online_defasagem ponto.tests.test_folha_online_defasagem_c2 \
ponto.tests.test_folha_online_defasagem_c27_fila ponto.tests.test_feriado_recorte_sem_banco \
ponto.tests.test_feriado_guarda_c11n chamados.tests.test_selo_rejuncao_celula \
chamados.tests.test_e4c_f5_guarda_reconciliador core.tests.test_contract_feriado_fonte \
chamados.tests.test_o66_cartorio_desligado ponto.tests.test_c3_ordem_dos_receivers_da_batida \
chamados.tests.test_reg_externa_disputa_beco chamados.tests.test_reg_externa_corrigir_remover \
ponto.tests.test_f4e_ordem_batida chamados.tests.test_varredura_becos_evento_pergunta \
chamados.tests.test_signals chamados.tests.test_e4c_f5_guarda_par_s143 \
chamados.tests.test_e4c_f5_guarda_plantio_s144 chamados.tests.test_c20_juiz3_outbox \
ponto.tests.test_nucleo_chokepoint ponto.tests.test_cadastro_futuro_sem_banco" -- -v 2
```

## 2. Os 23 pulados e a rota da suíte [nao verificado]

**23 de 23 são selos de dois aliases.** São 22 da `FolhaOnlineAliasesC56Test` e um da `TravaEntregaAliasesC56Test`. A condição efetiva do `skipUnless` é a presença de `calendario` em `settings.DATABASES`. A flag está na mensagem do skip e seleciona o ramo de dois bancos em `ci_tenants.py`. Esse ramo herda `ci`, cria dois bancos de teste com schema `public` e usa `MIGRATE=False` em `calendario`. O `ci` atual declara só `default`. A suíte fixa `--settings=config.settings.ci`, rejeita `--settings` nas opções extras e o `-v 2` do anexo leva o recorte à VM. `Folha:45–51,766–770` · `app/config/settings/ci.py:6–19` · `app/config/settings/ci_tenants.py:8–34` · `bin/suite.sh:232–253,551–555,860–861,890–896` · `x_recorte_c57.log:1,336–357,669,2053`

| Caminho | Como funciona e quanto custa |
|---|---|
| **(a) Rodar dentro da inteira sob `ci`. Recomendado para integração permanente.** | Declarar `calendario` no próprio `ci`, com a mesma definição de teste reutilizada pelo ramo C56, nome derivado de `REGUA_DB` com sufixo `_ato`, banco distinto e `MIGRATE=False` para o alias extra. As classes devem exigir ambos os aliases sob CI, de modo que a ausência da infraestrutura apareça como erro de configuração. A inteira e o pre-push passam a pagar preparação e descarte do segundo banco, criação das tabelas, possíveis clones por worker, conexões e execução dos 23 corpos. Há também testes com `databases='__all__'`. O custo incremental em tempo e recursos está [nao verificado]. `app/config/settings/ci.py:6–19` · `app/config/settings/ci_tenants.py:8–18` · `Folha:49–51,766–770` · `app/chamados/tests/test_painel_colab_lixo.py:7–8` · `bin/pre-push.sh:184–188` · `x_recorte_c57.log:331–334` |
| **(b) Rota explícita de settings na suíte.** | Se a medição tornar indesejável pagar o segundo banco em toda inteira, criar um perfil fechado na própria suíte, antes de `--`, com settings e flag determinados pelo perfil. Para valer nas pistas, o perfil precisa seguir do pedido ao lançador e aparecer na prova do run. Hoje o pedido leva SHA, paralelismo e labels. O custo de execução fica no perfil acionado, com custo de implementação e selos de rota na VM e nas pistas. É instrumento em `bin/` comum, com contrato e pouso próprios. `bin/suite.sh:196–212,232–253,665–669,886–896` · `CLAUDE.md:225–227` · `.claude/skills/fila-e-dossie/SKILL.md:31–36` · `.claude/skills/raias-e-pouso/SKILL.md:46–49,67–72` |
| **(c) Recorte PostgreSQL separado. Recomendado para colher a prova focal antes da integração.** | O executor autorizado pode rodar as duas classes, no mesmo SHA, no container de teste e sob a trava canônica. Dentro dele, a chamada é `C56_DOIS_ALIASES=1 python manage.py test ponto.tests.test_folha_online_defasagem.FolhaOnlineAliasesC56Test ponto.tests.test_folha_online_defasagem.TravaEntregaAliasesC56Test --settings=config.settings.ci_tenants --parallel 1 --noinput -v 2`. Custa uma execução adicional de dois bancos, com log e rc próprios. A suíte já tem precedente de settings em execução separada para o control-plane. A prova focal complementa a inteira certificada. `bin/trava_teste.sh:14–21,35–42` · `app/config/settings/ci_tenants.py:8–18` · `.claude/skills/suite-e-pistas/SKILL.md:38–45` · `bin/pre-push.sh:186–199` |

**O que a obra pode certificar até lá.** Hoje o anexo prova os resultados individuais exibidos e o veredito vermelho do recorte. As sondas do construtor têm o alcance da execução em memória que ele relatou. A LEI-AKITA 5 exige RED pelo motivo certo e a 8 exige medir pela função real. Mesmo uma futura inteira verde que ainda pule os 23 deixa a prova de dois aliases pendente: o certificador da pista confere labels, `Found`, `Ran`, rc e OOM, e exclui settings de seus critérios. Isolamento ORM, contenção PostgreSQL, inteira verde, L-114, DIFF em sombra, reversão, hashes do gravado e do TXT e efeitos em produção estão [nao verificado]. `CLAUDE.md:22–30,153–161` · `bin/pista_certifica.sh:5–13,103–115` · `app/docs/LEIS.md:154` · `x_recorte_c57.log:336–357,669,2051–2053` · `x_r_construtor_c57.md:105–112`

## 3. Brief fechado do construtor c58

A cura deve conservar a atomicidade da etapa e usar os tratamentos de erro existentes. Zero `except` novo que absorva erro e zero fallback. Registrar o RED de cada correção antes da cura e o mutante que reprova pela asserção correspondente. `CLAUDE.md:11–13,22–30` · `app/chamados/reconciliador.py:1684–1714,2017–2022`

1. **Transportar a identidade do ato até o crédito parcial.** Corrigir a fronteira entre `app/ponto/services/fechamento.py`, `app/ponto/services/espelho.py`, `app/ponto/services/credito_parcial.py` e `app/ponto/turnos.py`. Preservar o contrato de PK onde ele é usado como identificador e transportar o colaborador ou o alias explícito até a leitura de ausências e dos dois conjuntos do catálogo. Qualquer edição de `app/ponto/motor_calculo_v2.py` exige o aval literal. O RED pela porta real do mensal e do espelho deve primeiro reproduzir o erro de tipo. O adversarial põe o mesmo PK nos dois bancos, com parcial com horário e catálogos divergentes, e deve reprovar pelo abatimento errado se o alias se perder. O selo atual de `creditos_por_dia` entra por instância e mede crédito sem horário. No consumidor real, manter a ponta pequena habilitada e cobrar os cinco resultados de órfã, pai e furo da seção 1, com baixa, trilha e idempotência. **Frase final** — “Mensal e espelho leem o crédito no alias do ato, e o consumidor confirma uma única vez os efeitos da célula.” `app/ponto/services/fechamento.py:413–418` · `app/ponto/services/espelho.py:1199–1203` · `app/ponto/services/credito_parcial.py:23–31,36–51,63–70` · `app/ponto/turnos.py:2620–2635` · `app/ponto/motor_calculo_v2.py:1363–1373,2533` · `Folha:131–176` · `Guarda:345–366` · `C20:270–311` · `CLAUDE.md:118–119`

2. **Isolar os dois destinos do feriado.** Em `Folha:1173–1190`, dar a cada cenário sua própria fixture e fronteira de rollback, por exemplo em dois métodos de teste com o mesmo corpo de negócio. O RED de isolamento deve mostrar que uma falha deliberada no primeiro cenário permite ao segundo criar seu feriado e chegar ao POST. Os dois testes devem continuar conferindo a célula futura regenerada e a ausência de pedido financeiro para hoje ou passado. **Frase final** — “Cada destino prova sua edição com calendário e fotos próprios.” `Folha:1134–1148,1173–1190` · `x_recorte_c57.log:1692–1732,1801–1802` [nao verificado]

3. **Restaurar os REDs da guarda E2.** Em `Guarda:54–114`, comparar o PK no espião e encaminhar à trava real a instância recebida. Atualizar as âncoras AST para o `atomic` com escopo e a chamada atual. Os três mutantes devem reprovar pela leitura antes da trava, pela validação vigente ausente no C6 e pelo SQL que aborta a transação chamadora ao sair do savepoint, respectivamente. **Frase final** — “A validação interposta chega à releitura sob a trava do colaborador do ato.” `Guarda:54–114,335–366,385–414,435–456` · `app/chamados/reconciliador.py:734–744` · `x_recorte_c57.log:1805,1828,1893,1919–1926`

4. **Fazer a falha da nota Defesa 1 atingir a gravação real.** Em `app/chamados/tests/test_signals.py`, corrigir os testes 11 e 15 para injetar em `FollowupChamado.save`, restringir à nota daquele pai e verificar que a injeção foi acionada. O RED do mutante sem o `atomic` deve acusar status resolvido após a falha da nota. O controle de sucesso deve persistir status, nota e autor no alias do ato. **Frase final** — “Status do pai e nota da Defesa 1 gravam juntos, e a falha da nota reverte o status.” `app/chamados/tests/test_signals.py:203–223,277–301` · `app/chamados/signals.py:42–58` · `app/chamados/services/nota.py:88–110` · `Folha:339–361` · `x_recorte_c57.log:550–551,1929–1956`

5. **Recuperar o identificador do chamado no erro da fila.** Em `app/chamados/reconciliador.py`, levar `premissa ch=<pk>` ao carimbo pelo tratamento existente, mantendo a exceção original e o rollback. O RED C20 deve reprovar especificamente pela falta do contexto. O selo com dois eventos deve exigir uma tentativa por evento, ambos pendentes, pai e filho preservados após a falha e uma baixa por evento com autoria no retry. **Frase final** — “A falha identifica o chamado, preserva os dois eventos e o retry conclui a etapa.” `app/chamados/reconciliador.py:1693–1714,1998–2022` · `C20:313–333` · `Folha:529–585` · `x_recorte_c57.log:646–665,1982–2000`

6. **Fechar a prova dos aliases.** Colher o recorte focal pela rota (c) e medir o custo da integração (a). Na integração, os 23 devem executar com `default` e `calendario` reais. Nos REDs, a troca de alias deve reprovar por escrita, consulta ou autoria no homônimo errado. Na contenção, a retirada da trava deve reprovar porque a segunda transação do ato deixa de esperar, enquanto o homônimo de `default` continua respondendo a `NOWAIT`. O selo de contenção chama o consumidor real e substitui o recálculo no ponto em que observa

[truncado em 20000 de 20403 caracteres]

_11965 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
