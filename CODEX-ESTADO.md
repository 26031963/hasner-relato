# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 15:33** · publicado em **12/12/2026 15:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 15:33 · sessao 94179281347a · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code rodar o RED-CERTO e a sessão operadora rodar o DIFF c89 | onde: app/ponto/tests/test_projecao_lavrada_db_default.py:8, app/scripts/folha_c21_sessao.sh:125

**A. DEFAULT no banco.** O model e a própria 0079 declaram `db_default=False`. As declarações do campo coincidem na comparação por AST. `makemigrations --check --dry-run` parou no import de `django.core`. O INSERT, o catálogo PostgreSQL e a morte dos mutantes ficam [nao verificado]. `app/ponto/models.py:469`, `app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:13`, `app/manage.py:11`.

`padrao=Parallel Change / Expand-Contract (EXPAND)`. `app/docs/GLOSSARIO.md:19`.

**B. Sonda c89.** O relatório inclui 11/2026 para as empresas 2, 3 e 4 e acrescenta as competências alcançadas pelos eventos. Traz GRAVADO, HOJE e NOVO por empresa, PK de colaborador e rubrica, com contagem de colaboradores que mudam e total em horas. Evento morto, fila sem progresso, pedido previsto ausente ou falha de colaborador encerram a sonda com RC diferente de zero. `app/ponto/tests/folha_c89_sonda.py:173`, `app/ponto/tests/folha_c89_sonda.py:232`, `app/ponto/tests/folha_c89_juntar_diff.py:30`, `app/scripts/folha_c21_sessao.sh:97`.

| Ato | Função efetivamente chamada |
|---|---|
| Municipal e nacional | `Feriado.objects.create`, a mesma chamada da tela. `app/core/views_config.py:83`, `app/ponto/tests/folha_c89_sonda.py:334` |
| Template | `salvar_tipo`. `app/escala/views_wizard.py:109`, `app/escala/services/cadastro_tipo.py:141`, `app/ponto/tests/folha_c89_sonda.py:350` |
| Regime | `atualizar_empresa`. `app/colaboradores/views.py:547`, `app/colaboradores/services/estrutura.py:19`, `app/ponto/tests/folha_c89_sonda.py:364` |
| Régua sindical | `_salvar_sindicato_e_enfileirar`. `app/core/views_config.py:260`, `app/core/views_config.py:339`, `app/ponto/tests/folha_c89_sonda.py:369` |
| Convenção | `desativar`. `app/core/views_config.py:433`, `app/core/services/aplicacao_convencao.py:146`, `app/ponto/tests/folha_c89_sonda.py:376` |

A migração temporária cobre **ponto 0079 e escala 0046**. A sonda chama `consumir_eventos_celula` até esvaziar a fila, usa `hash_do_gravado` por colaborador na 09/2026 e confere a reversão de cada ato e o catálogo após o rollback externo. O DIFF, os hashes e a reversão na sombra ficam [nao verificado]. `app/ponto/tests/folha_c89_sonda.py:32`, `app/ponto/tests/folha_c89_sonda.py:48`, `app/ponto/tests/folha_c89_sonda.py:100`, `app/ponto/tests/folha_c89_sonda.py:214`, `app/ponto/tests/folha_c89_sonda.py:442`.

**Arquivos entregues**

- `app/ponto/models.py:469` e `app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:13` — DEFAULT persistente.
- `app/ponto/tests/test_projecao_lavrada_db_default.py:8` — INSERT e catálogo.
- `app/scripts/folha_c21_sessao.sh:9` — SHA de HOJE por argumento e saída `diff_frota_c89`.
- `app/ponto/tests/folha_c89_sonda.py:173` e `app/ponto/tests/folha_c89_juntar_diff.py:117` — execução e relatórios.
- `app/ponto/tests/folha_c20_custo_e_diff.py:492` — permite importar a previsão do template sem disparar a sonda anterior.

**Labels de `manage.py test`**

- `ponto.tests.test_projecao_lavrada_db_default.ProjecaoLavradaDbDefaultTest.test_insert_da_main_sem_a_coluna_grava_false` — `app/ponto/tests/test_projecao_lavrada_db_default.py:9`.
- `ponto.tests.test_projecao_lavrada_db_default.ProjecaoLavradaDbDefaultTest.test_o_default_mora_no_catalogo_do_banco` — `app/ponto/tests/test_projecao_lavrada_db_default.py:28`.

Os labels `ponto.tests.test_folha_online_defasagem_c13`, `ponto.tests.test_folha_online_defasagem_c21`, `ponto.tests.test_folha_online_defasagem_c26`, `ponto.tests.test_folha_online_defasagem_c27_sonda` e `ponto.tests.test_folha_online_defasagem_c28` somaram **41 testes locais OK** por `unittest`. Também conferi a montagem do DIFF com dados sintéticos e o dreno com dublês. `app/ponto/tests/test_folha_online_defasagem_c21.py:12`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:20`, `app/ponto/tests/folha_c89_juntar_diff.py:71`, `app/ponto/tests/folha_c89_sonda.py:173`.

**Mutantes de A**

Os dois blocos passaram em `git apply --check` na raiz. O mutante da **0079** apaga o DEFAULT do banco. O RED esperado é a violação de `NOT NULL` no INSERT que omite a coluna, após criar a linha de origem com valor explícito. O teste do catálogo também deve falhar. `app/ponto/tests/test_projecao_lavrada_db_default.py:14`, `app/ponto/tests/test_projecao_lavrada_db_default.py:24`, `app/ponto/tests/test_projecao_lavrada_db_default.py:32`.

```diff
diff --git a/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py b/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py
--- a/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py
+++ b/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py
@@ -12,3 +12,3 @@
             name='projecao_lavrada',
-            field=models.BooleanField(default=False, db_default=False, editable=False),
+            field=models.BooleanField(default=False, editable=False),
         ),
```

O mutante do **model** apaga o `db_default` declarado no campo. A asserção de paridade com o catálogo deve falhar em `app/ponto/tests/test_projecao_lavrada_db_default.py:34`.

```diff
diff --git a/app/ponto/models.py b/app/ponto/models.py
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -469,3 +469,3 @@
     # db_default: o codigo velho (entre o migrate e o reload da cadeia, ou depois de um desfazer) insere sem a coluna.
-    projecao_lavrada = models.BooleanField(default=False, db_default=False, editable=False)
+    projecao_lavrada = models.BooleanField(default=False, editable=False)
     semanas_dsr_ok = models.IntegerField(default=0, verbose_name="Semanas DSR OK")
```

**Comando exato para a sessão operadora** (`app/scripts/folha_c21_sessao.sh:7`)

```bash
bash /home/ronald/wt-codex-folha-online-defasagem-do-gravado-151858/app/scripts/folha_c21_sessao.sh /home/ronald/saas-hasner /home/ronald/wt-codex-folha-online-defasagem-do-gravado-151858 f6b306adc647f089622df62eaee818a5cba07670
```

## 12/12 15:33 · sessao 2c02297d7445 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: construir os REDs e ligar a versao da HE ao mensal, ao espelho e a Pauta | onde: app/ponto/services/cartorio.py:162

### 1. Bloqueio do 1505

**O 1530 responde por inteiro.** A vigência normal começa na competência **11/2026 de cada empresa**, resolvida por `versao_para` com o dia inicial julgado da jornada. Abaixo de 11, fato novo segue pela porta normal e usa a regra anterior da HE. Na 09 com TXT vigente, a Pauta pede explicitamente a versão nova em memória com `calcular_devido=True`, enquanto a leitura comum devolve o gravado e a guarda veta a escrita. O argumento `calcular_devido` já abre a leitura em memória. A seleção explícita da versão é a ligação que falta construir. [he_12x36_1212_1530.txt:1] [app/ponto/services/cartorio.py:284–303] [app/ponto/janelas.py:36–75] [app/ponto/services/fechamento.py:638–662,758–790,1877–1889,2188–2206]

A referência `LEIS.md:145` identifica a L-124 **na p37**. No recorte vivo anexado, ela está em **`app/docs/LEIS.md:147`**. O texto pertinente conserva o horizonte para frente, a foto anterior até fato novo e o backfill único. [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:145 (p37)] [app/docs/LEIS.md:147 (vivo, x_vivo.md)]

### 2. Versões, impressão e cron

**A versão 5 da RAZAO-DA-SOBRA já tem horizonte `2026-11`.** A lista também tem três versões com o mesmo horizonte `2026-10`. O validador confere cada par no import e `versao_para` escolhe o maior número elegível. Com uma entrada simples `(6, '2026-11')`, o retorno em 11+ passaria de 5 para 6. A razão da sobra continuaria habilitada pelo `>= 5`, inclusive no contador de atas com sobra. [app/ponto/services/cartorio.py:161–166,269–303,1229–1240,1608–1612]

**Com essa entrada simples, mudariam o hash e a fila de rejulgamento.** A versão entra como `regra:<n>` nas impressões do ramo comum e do ramo sem adesão. A impressão diferente derruba o atalho que pula a ata em dia. No próximo julgamento, as células passadas elegíveis de 11 em diante com carimbo antigo seriam rejulgadas e recarimbadas, inclusive as alheias à HE. As guardas da própria lavra continuam valendo. A declaração por si só deixa a conta mensal da HE como está, pois o motor ainda recebe o dia julgado sem receber a versão da HE. [app/ponto/services/cartorio.py:522–529,1478–1493,1635–1672,2186–2217] [app/ponto/portas/celula.py:1374–1395] [app/ponto/services/fechamento.py:946–978] [app/ponto/motor_calculo_v2.py:2871–2876,3274–3293]

**Custo do bump simples.** Uma rodada normal de `processar_cartorio --apply` cobre a fila de células passadas, com **três execuções configuradas**, uma por empresa, às **06h27, 06h29 e 06h31**. A primeira passagem que alcançar cada célula com carimbo antigo absorve o rejulgamento. Dentro da execução, a segunda passada B5.3b continua condicionada às células reconciliadas, e a releitura O222 tem seu próprio gatilho. A vigia de hora também pode alcançar candidatas de hoje e ontem pela mesma porta. Quantidade efetiva de células, repasses e duração em produção [nao verificado]. A L-124 permite o alcance em 11+, mas o ADR descarta o bump global como desenho para uma mudança que dispensa relavrar a frota. [app/config/crons.py:17,29–33,367,614–616,1936–1945] [app/ponto/management/commands/processar_cartorio.py:45–70] [app/ponto/services/cartorio.py:1117–1158,1181–1217] [app/ponto/services/vigia_de_hora.py:158–183] [app/docs/LEIS.md:147 (vivo)] [app/docs/PLANO-PADROES.md:70–76]

**Desenho para construir.** Declarar a v6 da HE com `2026-11` em `REGRA_VERSOES` e dar a `versao_para` uma seleção por finalidade, sobre a mesma declaração e o mesmo `janela_atual`. Os leitores de ata, impressão e contador continuam recebendo a versão aplicável à célula, hoje v5 em 11+. O motor passa a ler a versão da HE pelo início já julgado e pela empresa do cálculo. A Pauta informa explicitamente a versão em modo de leitura. São **zero passadas extras de cron e zero rejulgamentos de ata provocados pela versão da HE** nesse desenho. O mesmo seletor serve os dois usos, com um único horizonte declarado para a HE. [he_12x36_1212_1530.txt:1] [app/ponto/services/cartorio.py:161–166,284–303,1229–1240,1397–1400,1478–1480,1608–1612,1635–1641] [app/ponto/services/fechamento.py:410–419,638–662] [app/ponto/services/espelho.py:1203–1224]

### 3. Pauta e impacto por rubrica

**Dá para medir pela mesma conta.** Por colaborador e rubrica, colher `G` do gravado, `A` do devido com a regra anterior e `N` do devido com a nova. Na 09 com TXT vigente, **as duas** chamadas de devido precisam de `somente_leitura=True`, `lavrar_dias_pagos=False` e `calcular_devido=True`, com a mesma alimentação e o mesmo instante de referência. `N − A` é a cura, `A − G` é a diferença de outra origem e `N − G` é a diferença total. Essa decomposição já existe em `diff_frota.somar`. O `diff_frota.medir` atual ainda chama a leitura comum nos dois lados, portanto na 09 guardada precisa receber a leitura explícita do devido para servir a este ato. [app/ponto/services/diff_frota.py:7–22,84–88,101–126] [app/ponto/portas/regen_exportada.py:77–84] [app/ponto/services/fechamento.py:638–662,731,777–790,1366–1372]

O leitor a mudar é **`Command._medir`**. A seleção de campos deve considerar os dois deltas, inclusive quando se anulam. Por exemplo, `G=5 h`, `A=4 h`, `N=5 h` tem **−1 h de outra origem e +1 h da cura**, com total zero. O formato atual, que seleciona só `pago × devido`, esconderia a rubrica. `_escrever` deve levar a atribuição às filhas e à reversão pelo fluxo existente, que confere o hash do mensal, trava a linha e deduplica a Pauta. O hash do comando cobre `FechamentoMensal`. O RED deve conferir também `DiaPago` e o TXT vigente. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–167,178–220,229–245] [app/pautas/services.py:113–126] [app/ponto/portas/regen_exportada.py:56–74] [app/ponto/services/fechamento.py:1427–1436] [app/folha/export.py:661–679]

### 4. Conferência com a lei e o contrato

**Zero divergências impeditivas no texto do 1530.** A L-124 governa a versão e a L-113 governa o recálculo por fato novo fora da guarda. Com linha na guarda e TXT vigente, vale o veto da 09, e a Pauta leva pago e devido ao DP. O adendo conserva os casos **7, 10 e 14** e as nove travas **1–6, 8, 9 e 11**. O consumo único usa a jornada do V6, preservando o separador por classe, o C9 e o fecho em 26 h. A troca de vínculo separa as jornadas pela L-132. A pausa indenizada segue L-031/L-032/L-131 e a elegibilidade de HE segue L-097. [he_12x36_1212_1505.txt:1] [he_12x36_1212_1530.txt:1] [app/docs/PROMPTS.md:2852,3755 (3755 no vivo)] [app/docs/LEIS.md:117,119,127,147,154–155,160–161 (vivo)] [app/docs/LEIS.md:79–80 (p37)]

O dado raspado prova **exposição** de **11 colaboradores e 25 dias-colaborador na 09**, e **9 colaboradores e 12 dias-colaborador na 11**. Na 08 e 10 o registro diz “sem linha”. Cobertura integral, zero explícito, cortes reais das empresas, valores por rubrica e efeito nas demais competências [nao verificado]. O pouso exige publicar no RELATO o DIFF da função real por colaborador e rubrica na 09 e na 11. Movimento além delas volta ao chat antes do pouso. A matriz e a bateria certificam a conta pela regra. [app/docs/RELATO.md:3550,3564 (vivo)] [he_12x36_1212_1505.txt:1] [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:138,159 (vivo)] [nao verificado]

### 5. Brief para o construtor

**Censo fechado das referências estáticas diretas no caminho da fatia.** Despacho dinâmico e execução em produção [nao verificado].

| Dado | Leitores e escritores |
|---|---|
| Vigência e ata | `REGRA_VERSOES` tem uma declaração, um validador de import e um seletor. As duas chamadas diretas de `versao_para` no caminho de produção são o contador de sobras e `_regra_do_dia`. Este alimenta as duas impressões e a inclusão da razão na ata. `carimbar` persiste a impressão junto da lavra. [app/ponto/services/cartorio.py:161–166,273–303,1229–1240,1397–1400,1478–1480,1520,1609–1612,1635–1641,2186–2217] [app/ponto/portas/celula.py:1374–1395] |
| Jornada e motor | O pareamento fornece o `Turno` às pontas. `MotorBase.calcular_mes` resolve o dia e a virada, passa o par à conta e publica `dia_da_jornada`. Os dois chamadores de `apurar_por_fatia` são mensal e espelho. O mensal tem releitura de órfãs sem escala, e o espelho tem caminho sem fatia. Os outros chamadores diretos do mensal do motor são o esmeril e os comandos de diagnóstico indicados. [app/ponto/services/fechamento.py:414–419,976–978,1040–1052] [app/ponto/services/espelho.py:1203–1224] [app/ponto/motor_calculo_v2.py:2673–2689,2759–2819,2871–2876,3138–3143] [app/ponto/services/esmeril_espelho.py:172–176] [app/relatorios/management/commands/diff_extrato_parcial.py:68] [app/ponto/management/commands/diff_espelho_alimentacao.py:58] [app/ponto/management/commands/vigiar_motor_autoridade.py:58] |
| Mensal, DiaPago e TXT | Batida e decisão de HE chamam o recálculo por evento. O fechamento deriva os campos, salva o mensal e chama `DiaPago.lavrar` com os mesmos períodos e o reflexo. DiaPago agrega pelo dia publicado e grava no escritor existente. Cartão e tela leem pela porta do fechamento, PDF e app delegam ao espelho, e o TXT lê os campos do fechamento pela montagem de exportação. [app/ponto/registro_batida.py:256–262] [app/ponto/portas/he.py:249–250] [app/ponto/services/fechamento.py:1198–1204,1357–1380,1427–1452,2114–2122,2199–2206] [app/ponto/services/dia_pago.py:204–218,390–402] [app/relatorios/cartao_pela_celula.py:56–65] [app/ponto/services/espelho.py:1283,1344–1351] [app/relatorios/pdf_espelho.py:238–241] [app/api/views.py:1305] [app/folha/export.py:823–843] [app/folha/views.py:234–266] | [nao verificado]
| Pauta | `_medir` lê entrega, gravado e devido. `_escrever` usa o escritor de Pautas para cabeça e filhas. O Plano de Folgas usa `calcular_devido` por outra porta, sem a seleção explícita desta cura. O comando da Pauta é um ato manual por competência e lista fechada. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:90–139,151–220] [app/escala/folgas.py:835–853] [app/config/crons.py:855–860] |

**Sítios exatos no motor.**

- **HE comum e agrupamento.** A subtração repetida está em `Motor12x36.calcular_periodo`. Na versão nova, fechar a conta da jornada antes do bloco de DSR de `MotorBase.calcular_mes`. Usar os pares, a continuidade e o dia que o julgamento já resolveu. A chave precisa distinguir duas jornadas que compartilham uma data e conservar a cauda que o juízo ligou à primeira. Restringir a cura ao ciclo cadastrado `12x36` pelas classes efetivas `Motor12x36` e `Motor12x36ComEscala`. Plantão chama o método diretamente e Intermitente o herda. [app/ponto/motor_calculo_v2.py:2673–2689,2759–2819,2871–2876,2914–2916,2987–2994,3269–3293,3977–4022,4081–4099,4122–4135] [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:155 (vivo)]
- **Janela e pausa suprimida.** Ler a base líquida já apurada pela janela e pelo recorte da pausa. Consumir um limite `previsto + min(suprimido elegível, pausa já descontada do previsto)`. C9, folga trabalhada, falta de previsto e dobra continuam nas portas próprias. A cauda pendente permanece no trabalhado e no noturno, e sua elegibilidade para HE continua na L-097. [app/ponto/motor_calculo_v2.py:1619–1665,1675–1699,1984–2046,2072–2092,3181–3225,3249–3279] [app/docs/LEIS.md:80 (p37),117,154 (vivo)]
- **Tolerância, noturno e DSR.** Aplicar a tolerância cadastrada sobre o excedente da jornada uma vez. Distribuir o excedente nos períodos em ordem cronológica, conservando a classificação HE50/HE100 e o escritor de HE noturna. `_escrever_noturnas` continua dono do adicional do tempo trabalhado. `_aplicar_he_noturna` recebe a HE definitiva na base elegível. O DSR soma as HE da semana pelo dia julgado, exclui a dobra e conta os dias trabalhados distintos. [app/ponto/motor_calculo_v2.py:455–497,1164–1197,2297–2306,3050–3074,3278–3293] [app/docs/PROMPTS.md:3635] [app/docs/RELATO-ARQUIVO.md:48142]

**Casos RED propostos.** Os números abaixo são gabaritos de fixture. `P` é o previsto líquido e as bases já passaram pela janela e pelas pausas da fixture. [app/docs/LEIS.md:138,159 (vivo)] [app/ponto/motor_calculo_v2.py:3181–3225]

| Caso | Conta e asserção |
|---|---|
| Dois pares da mesma jornada | `P=120`, bases `240+240` → HE `120+240=360 min`. Na p37, a subtração por par dá `120+120=240`. Com um dia trabalhado, um repouso e direito ao reflexo, **4 h → 6 h** de DSR. Conferir a HE por período usando o degrau atual. [app/docs/RELATO-ARQUIVO.md:48142] [app/docs/LEIS.md:119 (vivo)] [app/ponto/motor_calculo_v2.py:3050–3074,3274–3293] |
| Cauda após a meia-noite e folga no dia seguinte | `20h–00h` e `01h–05h`, ambos julgados em D, `P(D)=120`, `P(D+1)=0`. Com bases integrais, **360 min de HE** em D, **360 min noturnos de relógio** no total e zero crédito em D+1. Com 60 min pendentes na ponta final, bases `240+180` → **300 min de HE**, 60 pendentes, mesmos trabalhado e noturno. Ao autorizar a ponta, volta a **360 min de HE**. [app/docs/LEIS.md:117,119 (vivo)] [app/ponto/motor_calculo_v2.py:1984–2027,3181–3230] [app/ponto/tests/test_ramo2_heranca_vao.py:501–515] |
| Um par e primeiro par menor que o previsto | Um par `240`, `P=120` → **120**, nas duas versões. Bases `60+180`, `P=120` → **0+120** na nova: sobram 60 de previsto após o primeiro. A p37 dá **0+60**. [app/docs/RELATO-ARQUIVO.md:48142] [app/ponto/motor_calculo_v2.py:3274–3293] |
| Pausa suprimida e tolerância | `P=420`, bases `390+150`, supressão publicada de 60 e pausa de 60 já descontada do previsto → limite **480**, HE **60**, indenização preservada. Para tolerância cadastrada de 10, `P=120`, bases `126+4` → **0** e `126+5` → **11**. [app/docs/LEIS.md:80 (p37),154 (vivo)] [app/ponto/motor_calculo_v2.py:2072–2092,2297–2306,3277–3284] | [nao verificado]
| Jornadas distintas pelo V6 e troca de vínculo | Dois pares de 240 em turnos distintos, cada qual com `P=120` → **120+120=240**. Incluir dois turnos julgados no mesmo dia para morder agrupamento só pela data. Na fixture da L-132, conferir os **240 min em D**, os **300 min em D+1** e o alerta existente pelo descanso de 4 h. [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:155 (vivo)] [app/ponto/motor_calculo_v2.py:2673–2689,2770–2819] |
| Plantão e Intermitente | Pela fábrica e pela porta mensal, Plantão com dois blocos elegíveis de 300 e `P=480` conserva **0+0** de HE comum nas duas versões. Manter também o selo de 24 h, **120 HE50 + 840 HE100**. Intermitente com `240+240` conserva **480 trabalhados**, o noturno da fixture e **zero HE por excedente ou dobra automática**. Afirmar que o seletor da cura fica fora desse cálculo, inclusive quando a igualdade numérica sozinha passaria. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:3977–4022] [app/ponto/tests/test_plantao_he_distribuicao.py:23–32] [app/ponto/tests/test_intermitente.py:34–68] |
| Competências 10 e 11 e cortes de empresa | Repetir `P=120`, bases `240+240`, pelo mensal e pelo espelho. **10 → 240**, inclusive após fato novo. **11 → 360**. Para a mesma data inicial, **21/10**, corte 21 dá competência 11 e corte 25 dá competência 10. Incluir início em 20/10 com cauda em 21/10 para provar que a ponta civil da cauda conserva a versão do início. Conferir também a impressão da ata e a razão da sobra. [app/ponto/janelas.py:22–75] [app/ponto/services/cartorio.py:284–303,1608–1612,1635–1641] [app/ponto/services/fechamento.py:2199–2206] [app/docs/LEIS.md:119,147 (vivo)] |
| Pauta 09 com TXT vigente | Pela porta do comando, fazer a leitura comum devolver `G` e a leitura explícita devolver `A` e `N` distintos. Exemplo de HE comum `G=180`, `A=240`, `N=360 min` → **+60 de outra origem, +120 da cura, +180 total**. Morder também o cancelamento entre deltas. Conferir o dry, a escrita idempotente das filhas, o hash do mensal e a identidade de DiaPago e TXT. [app/docs/LEIS.md:127,161 (vivo)] [app/ponto/services/fechamento.py:731,758–790] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–220] [app/pautas/tests/test_pauta_pago_x_devido_exportada.py:166–196,244–259,316–343] |

A identificação da árvore como p37 vem do anexo. Confirmação independente do hash pelo Git, execução dos REDs e medição em banco [nao verificado]. Uma leitura do serviço de DIFF usou uma faixa de 140 linhas antes do filtro de saída. [logs/PAR-PELO-TURNO/PROXIMO.md:292 (anexo)] [app/ponto/services/diff_frota.py:1–140]

## 12/12 15:31 · sessao c2de81b8c35f · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: construir o adendo com os REDs pela regra e medir 09 e 11 antes do pouso | onde: he_12x36_1212_1525.txt:1 [nao verificado]

### 1. Bloqueio anterior

**Responde por inteiro.** A versão nova da HE vale da competência **11/2026 em diante**, pelo calendário de cada empresa, via `cartorio.versao_para`. Até a 10 vale a versão anterior, inclusive quando um fato novo dispara rejulgamento. A Pauta da 09 pede explicitamente a **versão nova em memória**, com `calcular_devido=True`, e compara o resultado com o gravado preservado. O aval também manda voltar ao chat antes do pouso se o impacto medido alcançar outra competência. [he_12x36_1212_1525.txt:1] [x_conferencia_1505.md:1] [app/ponto/services/cartorio.py:284–303] [app/docs/LEIS.md:147 (vivo)] [nao verificado]

### 2. Versão de HE e carimbo da ata

**Um aumento na sequência global de `REGRA_VERSOES` faria as duas coisas.** O novo inteiro entraria em `regra:<versão>` na impressão, faria a célula sair da condição de carimbo em dia e provocaria rejulgamento quando o cartório a processasse. O ramo sem adesão também usa essa impressão. Isso, por si só, deixaria a fórmula de HE como está, pois a apuração chama o motor sem selecionar uma versão de HE. [app/ponto/services/cartorio.py:162–170] [app/ponto/services/cartorio.py:522–529] [app/ponto/services/cartorio.py:1478–1488] [app/ponto/services/cartorio.py:1635–1660] [app/ponto/services/fechamento.py:410–419] [app/ponto/motor_calculo_v2.py:3274–3293]

**Desenho para o brief.** Dar à declaração de `REGRA_VERSOES` uma entrada identificada para **HE 12×36** e fazer `versao_para` selecionar por regra, com a sequência atual do cartório como padrão. A declaração da HE contém o único corte `2026-11`. O seletor continua usando `janela_atual(dia, empresa)`. A apuração fornece a empresa cadastrada e consulta pelo **dia inicial publicado para a jornada**, depois da resolução da virada. A escolha acompanha cada jornada, inclusive num espelho que atravessa competências. O carimbo das atas continua consumindo a seleção padrão. [he_12x36_1212_1525.txt:1] [app/ponto/services/cartorio.py:162–166] [app/ponto/services/cartorio.py:284–303] [app/ponto/services/cartorio.py:1397–1400] [app/ponto/janelas.py:36–75] [app/ponto/services/fechamento.py:335–343] [app/ponto/services/espelho.py:1203–1208] [app/ponto/motor_calculo_v2.py:2770–2816] [nao verificado]

O fechamento propaga a seleção normal pela apuração por fatia. A Pauta e a medição podem pedir, **só na leitura em memória**, uma das duas versões já declaradas. `calcular_devido=True` abre a leitura da guardada. A versão explícita escolhe a fórmula. A porta de evento continua escolhendo a competência do fato e chegando ao mesmo fechamento com vigência normal. A autorização excepcional da 09 fica no ato da Pauta e da medição, sem `if` por mês no motor, sem segundo juiz e sem outra declaração de horizonte. [he_12x36_1212_1525.txt:1] [app/ponto/services/fechamento.py:638–662] [app/ponto/services/fechamento.py:731–790] [app/ponto/services/fechamento.py:976–978] [app/ponto/services/fechamento.py:1930–1938] [app/ponto/services/fechamento.py:2188–2206] [app/docs/PLANO-PADROES.md:70–76]

### 3. Pauta da 09 por rubrica

**Dá para atribuir a diferença pela mesma função.** Por colaborador e rubrica, colher `G` do gravado e calcular `A` e `N` pelo `recalcular_fechamento_mes`, em memória, com os mesmos insumos e instante. Nas duas leituras usar `somente_leitura=True`, `calcular_devido=True` e `lavrar_dias_pagos=False`. Variar apenas a versão da HE. **Cura = `N − A`**, **outras origens em conjunto = `A − G`**, **diferença total = `N − G`**. Exemplo de gabarito em horas para uma rubrica com `G=3`, `A=4` e `N=6` → `+2` da cura, `+1` do restante, `+3` no total. A decomposição também precisa aparecer quando os componentes se compensam. O restante é residual agregado. A causa individual dentro dele está [nao verificado]. [he_12x36_1212_1525.txt:1] [app/ponto/portas/regen_exportada.py:77–84] [app/ponto/services/fechamento.py:638–662] [app/ponto/services/fechamento.py:1366–1373] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–139]

O leitor que muda é **`Command._medir`**, na chamada da linha 126. Hoje, em estado estável, o comando lê o gravado como pago e recebe o gravado de novo como devido na 09 guardada. O plano passa a carregar os três valores e os dois deltas. A cabeça, as filhas, o dry e a comparação com Pauta existente precisam refletir a atribuição. A cabeça atual declara expressamente que o ato não atribui causa. O comando já tem lista fechada, reversão, trava e conferência de hash do mensal. Para códigos de rubrica do TXT, usar a projeção existente da folha. DSR e os recortes de HE noturna continuam identificados nos campos de apuração, pois o exportador trata DSR como reflexo e HE noturna como subconjunto. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54–58] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87–94] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–139] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151–220] [app/ponto/services/fechamento.py:777–790] [app/folha/export.py:388–397] [app/folha/export.py:438–474] [app/folha/export.py:1100–1107]

### 4. Compatibilidade com lei e contrato

- **L-124 e L-113.** O 1525 fixa a vigência da cura, preserva o rejulgamento por fato novo na versão da competência e deixa a 10 recalculável pela porta existente. Para a 09, a linha da guarda e o TXT vigente da empresa mantêm o veto à escrita. A execução em memória para a Pauta é compatível com L-092 e com a precedência da guarda na lei viva. [he_12x36_1212_1525.txt:1] [app/docs/LEIS.md:127,147,160–161 (vivo)] [app/ponto/services/fechamento.py:39–53] [app/ponto/services/fechamento.py:758–790] [app/ponto/services/fechamento.py:1877–1889]
- **Contrato da PAR.** O `!` herdado acrescenta HE-12X36-DOIS-PARES aos casos **7, 10 e 14**. Os nove casos **1–6, 8, 9 e 11** continuam como trava. O V6 continua decidindo a geometria, inclusive pelo separador da classe e pela pausa da ata. A L-132 separa a troca de vínculo. O corte V3-HE-ÂNCORA de **31/10** e a L-085 regem o consumo cronológico do previsto dentro da jornada já julgada. L-097 governa a base elegível. L-031, L-032 e L-131 continuam governando a pausa e sua indenização. [he_12x36_1212_1505.txt:1] [he_12x36_1212_1525.txt:1] [app/docs/PROMPTS.md:2852,3755 (3755 vivo)] [app/docs/RELATO-ARQUIVO.md:48142 (vivo)] [app/docs/LEIS.md:80–82,117,119,154–155 (vivo)]
- **Pouso.** Publicar no RELATO o impacto da função real por colaborador e rubrica na 09 e na 11. A certificação segue pela matriz e pela bateria L-114, sem `SKIP`. O recorte registra **11 colaboradores e 25 dias-colaborador na 09** e **9 colaboradores e 12 dias-colaborador na 11**. Em 08 e 10 consta “sem linha”. Valor, lista por rubrica, cobertura que prove zero em 08 ou 10 e pagamento efetivo estão [nao verificado]. [he_12x36_1212_1505.txt:1] [he_12x36_1212_1525.txt:1] [app/docs/LEIS.md:138,159 (vivo)] [app/docs/RELATO.md:3550,3564 (vivo)] [nao verificado]

### 5. CENSO FECHADO da fatia

| Superfície | Leitores e escritores na p37 |
|---|---|
| **Vigência, ata e geometria** | `versao_para` lê `REGRA_VERSOES` e `janela_atual`. O cartório consulta a versão para as razões e para a impressão, nos ramos sem adesão e comum. `carimbar` persiste a impressão e os campos lavrados. O motor lê os `Turno` julgados, associa cada par e publica `dia_da_jornada` no resultado. [app/ponto/services/cartorio.py:162–166,284–303,1232,1397–1400,1478–1488,1545,1609,1635–1646,2215] [app/ponto/portas/celula.py:1374–1395] [app/ponto/motor_calculo_v2.py:2673–2711,2871–2877,3139–3143] |
| **Apuração e folha** | Entradas da apuração por fatia: `recalcular_fechamento_mes` e `autoridade_do_periodo`. A porta de fatia monta o motor CCT e chama `calcular_mes`. As passadas de órfãos do mensal e sem vigência do espelho também chamam o motor e devem respeitar a exigência de ciclo cadastrado. A leitura normal de folha passa por `fechamento_lido`. A escrita canônica grava `FechamentoMensal` e alimenta `DiaPago.lavrar` pelo mesmo resultado. A lavratura diária soma HE por dia julgado e registra o reflexo separadamente. [app/core/regua_cct.py:439–470] [app/ponto/services/fechamento.py:335–343,410–419,946–978,1040–1052,1366–1427,1435–1449,2114–2122] [app/ponto/services/dia_pago.py:204–215,390–402] [app/ponto/services/espelho.py:1139–1155,1203–1227] |
| **Espelho e demais portas de leitura** | Autoridade do espelho em `espelho.py:395` e `:1283`, com totais de folha em `:1346–1353`. Entradas de tela, app, PDF, relatório e ficha em `app/ponto/views.py:162`, `app/api/views.py:1305`, `app/relatorios/pdf_espelho.py:238–243`, `app/relatorios/views.py:568` e `app/colaboradores/services/ficha.py:201`. Gestão de HE e confronto com a folha também consomem a autoridade. O esmeril tem chamada direta ao motor e lê `minutos_extra` para A6. As chamadas diretas de diagnóstico passam pelo mesmo cálculo mensal e devem usar a seleção normal quando tiverem empresa e ciclo. [app/ponto/services/espelho.py:395,1283,1346–1353] [app/ponto/services/autorizacao_he_periodo.py:94–96] [app/folha/porta_export.py:71–77,539] [app/ponto/services/esmeril_espelho.py:172–191] [app/ponto/management/commands/diff_espelho_alimentacao.py:49–58] [app/ponto/management/commands/vigiar_motor_autoridade.py:57–58] [app/relatorios/management/commands/diff_extrato_parcial.py:68] |
| **Pauta, evento e TXT** | `_medir` lê vigência, gravado e devido. `_escrever` usa a porta existente de Pauta para cabeça e filhas e atualiza o arquivo de reversão. Fora da guarda, o mensal tem a porta de aviso ao DP quando a escrita altera uma exportada. A decisão de HE dispara a porta de evento. A montagem do TXT consome eventos do fechamento e o registro da exportação persiste conteúdo e hash. O retrato avulso de `DiaPago` também consulta a guarda. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–220] [app/ponto/services/fechamento.py:624–635,1532–1537] [app/ponto/portas/he.py:250] [app/ponto/services/dia_pago.py:488–500] [app/folha/export.py:661–693,825–836] [app/folha/views.py:265–266] [app/folha/models.py:174–187] |

#### Sítios exatos da conta

| Ramo | Encaixe |
|---|---|
| **HE comum** | O desconto repetido está em `calcular_periodo`, **3274–3293**. No caminho novo, resolver a HE comum dos pares fechados no mensal, entre a publicação/classificação dos períodos e a leitura do DSR. Reusar o `Turno` que já liga os blocos e a resolução de virada existente. Data sozinha é insuficiente como chave de jornada. A guarda da cura exige ciclo cadastrado `12x36` e classe efetiva `Motor12x36` ou `Motor12x36ComEscala`. Plantão delega ao mesmo método e Intermitente o herda. [app/ponto/motor_calculo_v2.py:2673–2711,2770–2816,2871–2916,2987–3000,3274–3293,3977–3995,4007–4022,4067–4135] |
| **Janela, C9 e folga** | Colher a base elegível em **3181–3225**, pela janela existente e pelos campos de base. Usar as pendências e os ramos especiais em **1984–2027** e **2879–2916**. Preservar a retenção/autorização C9 em **1619–1665** e os caminhos de dobra e FT. A base comum exclui a ponta pendente mesmo quando ela continua no trabalhado e no noturno. [app/ponto/motor_calculo_v2.py:306,1619–1665,1984–2046,2879–2916,3181–3225,3249–3268] [app/docs/LEIS.md:117 (vivo)] |
| **Pausa suprimida e tolerância** | A pausa entra pela publicação existente em **3203–3219**. Calcular o limite da jornada uma vez com `_limite_com_suprimido`, que devolve ao previsto líquido só o que o cadastro já descontou. Consumir esse limite nos minutos elegíveis em ordem cronológica. Aplicar a régua diária existente ao excedente da jornada e distribuir as faixas de HE sobre os trechos resultantes. [app/ponto/motor_calculo_v2.py:2072–2092,2297,3203–3219,3274–3291] [app/docs/LEIS.md:82 (vivo)] [app/docs/RELATO-ARQUIVO.md:48142 (vivo)] |
| **Noturno e DSR** | O adicional noturno segue no escritor **1164–1175**. Os subconjuntos de HE noturna seguem no escritor **1177–1197**, com os minutos de HE já atribuídos ao período e o fim da base de HE respeitado. Fechar a HE comum antes de **2987–3077**. O DSR já soma HE50/100, deduz a dobra de feriado e conta dias julgados distintos. O mensal e a lavra consomem esses resultados. [app/ponto/motor_calculo_v2.py:455–498,1164–1197,2987–3077,3230] [app/ponto/services/fechamento.py:1198–1204,1357–1359,1435–1449] |

#### REDs pela regra

`B` indica minutos elegíveis após janela e pausa. `P` é o previsto líquido da GRADE. Os números abaixo são gabaritos de teste, com tolerância de 10 min onde indicada. Conferir a identidade dos pares, o dia publicado e os valores por período antes de conferir os totais. [app/docs/LEIS.md:75,136] [app/ponto/motor_calculo_v2.py:1425–1459,2871–2877,3181–3225,3281–3293] [nao verificado]

| Caso | Conta e asserção |
|---|---|
| **Dois pares da mesma jornada** | `B=240+240`, `P=120`. A p37 desconta `120` em cada par e dá `120+120=240` min. Gabarito: `120+240=360` min, com `120` HE50 e `240` HE100 no total. Com direito ao DSR, um dia trabalhado e um repouso, `360/60 ÷ 1 × 1 = 6 h`. [app/ponto/motor_calculo_v2.py:3050–3074,3274–3293] [app/folha/export.py:453–457] [app/docs/RELATO-ARQUIVO.md:48142 (vivo)] |
| **Cauda após meia-noite** | `20h–00h / 01h–05h`, um turno julgado, `P=120`. Com base integral, `480` trabalhados, `360` noturnos de relógio e `360` de HE, todos esses minutos de HE em faixa noturna. Na variante com saída de HE às `04h` e `60` min de ponta pendente, `B=240+180`, HE `=300`, trabalhado `=480` e noturno de relógio `=360`. Fixar um único dia da jornada e um único crédito da cauda. [app/docs/LEIS.md:117,119 (vivo)] [app/ponto/motor_calculo_v2.py:1153–1197,1984–2027,3181–3230] [app/ponto/tests/test_ramo2_heranca_vao.py:501–515] |
| **Folga no dia seguinte** | Na cauda anterior, declarar `P(D)=120` e folga em `D+1`, com `P(D+1)=0`. Com base integral, a jornada de `D` conserva `360` min de HE. A saída e o segundo bloco conservam o dia publicado de `D`, sem crédito de folga trabalhada ou presença em `D+1`. [app/docs/LEIS.md:119 (vivo)] [app/ponto/motor_calculo_v2.py:2780–2816,2832–2867,2890–2916,3057–3074] | [nao verificado]
| **Um par só** | `B=690`, `P=660`, suprimido `0`. A HE50 fica em `30` min nas duas versões. Conferir também as bordas `B=670 → 0` e `B=671 → 11` com tolerância de `10`. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:3274–3293] |
| **Pares de jornadas distintas pelo V6** | Com dois turnos separados pelo juiz, `B=240` e `P=120` em cada um, o total é `120+120=240` min. Cobrir duas jornadas no mesmo dia civil para morder agrupamento só por data. Na virada L-132 com bases `240/300` e previsto `120` em cada vínculo, as HE são `120/180`, total `300`, um limite por jornada. [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:155 (vivo)] [app/ponto/motor_calculo_v2.py:2684–2711,2780–2816,3274–3293] |
| **Primeiro par menor que o previsto** | `B=300+480`, `P=660`. Depois do primeiro par restam `360` de previsto. O segundo gera `120` min de HE50 e o primeiro gera `0`. Com as mesmas bases e `30` min de supressão de intervalo já deduzido do previsto, limite `=690`, HE `=90`; a indenização continua na sua rubrica. Para morder tolerância por par, incluir `P=660`, `B=330+341` → `11` min de HE. [app/docs/LEIS.md:80–82,154 (vivo)] [app/docs/RELATO-ARQUIVO.md:48142 (vivo)] [app/ponto/motor_calculo_v2.py:2072–2092,3274–3293] |
| **Plantão** | Pela fábrica e pelo mensal, usar dois pares comuns com `B=540+660`, limite legado `480` por par e supressão `0`. Preservar `60+180=240` min de HE, distribuídos em `180` HE50 e `60` HE100. Manter também o selo existente de um par de 24 h, `120` HE50 e `840` HE100. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:3274–3293,3951–3980,4034–4039] [app/ponto/tests/test_plantao_he_distribuicao.py:23–32] |
| **Intermitente** | Pela fábrica e pelo mensal, com os pares `20h–00h / 01h–05h` e sem previsto, preservar `480` min trabalhados, `360` min noturnos de relógio, HE por excedente `0` e dobra automática de feriado `0`, conforme a régua atual do intermitente. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:1153–1175,4007–4022,4088–4091] [app/ponto/tests/test_intermitente.py:34–38,54–68] |
| **10 anterior e 11 nova** | Empresa com corte `21`, mesma fixture `B=240+240`, `P=120`. Jornada começada em **20/10** → competência 10, `240` min de HE mesmo com cauda em 21/10. Jornada começada em **21/10** → competência 11, `360` min. Passar também pelo evento na 10 e conferir que reapura na versão anterior. Conferir a impressão da célula byte a byte ao mudar apenas a declaração de HE. [he_12x36_1212_1525.txt:1] [app/ponto/janelas.py:22–45] [app/ponto/services/cartorio.py:284–303,522–529] [app/ponto/services/fechamento.py:2199–2206] |
| **Calendários de empresa diferentes** | Na mesma data, **18/10**, corte `21` resolve competência 10 e `240` min. Corte `16` resolve competência 11 e `360` min. Conferir mensal e espelho pela mesma seleção. [he_12x36_1212_1525.txt:1] [app/ponto/janelas.py:36–75] [app/ponto/services/cartorio.py:299–303] [app/ponto/services/fechamento.py:976–978] [app/ponto/services/espelho.py:1203–1208] |
| **Pauta da 09 com TXT vigente** | Pela porta real do comando e uma lista fechada, usar uma rubrica com `G=3 h`, `A=4 h`, `N=6 h`. A leitura normal devolve `3 h`. A Pauta exibe `3 → 6 h`, com `+2 h` da cura e `+1 h` de outras origens. Acrescentar rubrica com `A=N≠G` e rubrica com componentes de sinais opostos. Conferir dry, repetição/deduplicação, reversão, `FechamentoMensal`, `DiaPago` e conteúdo/hash do TXT vigente. [he_12x36_1212_1525.txt:1] [app/docs/LEIS.md:127,161 (vivo)] [app/ponto/services/fechamento.py:731–790] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87–94,121–139,151–220] [app/folha/models.py:174–187] |

O verde é da conferência do aval. A identificação da cópia como p37 vem do anexo. A confirmação independente do hash pelo Git, a execução dos REDs e o DIFF monetário estão [nao verificado]. [logs/PAR-PELO-TURNO/PROXIMO.md:292 (anexo)] [he_12x36_1212_1525.txt:1]

## 12/12 15:30 · sessao afb5647afebf · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: verde | proximo: registrar a conferencia do 1525 e despachar as curas em copia | onde: cron_pousa_1212_1525.txt:1 [nao verificado]

### 1. Os dois bloqueios do 1510

| Bloqueio anterior | Conferência do 1525 |
|---|---|
| Alcance dos avais antigos | **Responde.** O aval de 05/12 decidiu a medição do cartório por nome e empresa e manteve então os 900 s. O de 06/12 trocou esse teto pela conta da grade do cartório. O **corte de 12/12** estende o prazo absoluto a todos os elos, inclusive folha e export. `x_conferencia_1510.md:17`, `app/docs/PROMPTS.md:3527,3560` (vivo), `cron_pousa_1212_1525.txt:1`. |
| Fórmula do prazo | **Responde.** Na c22, o cartório dispara às 06:27, 07:10 e 07:22 para as empresas 2, 3 e 4. A primeira conta é **06:27 + 55 min + 87 s + 5 min = 07:28:27**. A função emite o prazo de `apurar_furos_diarios` e soma os **81 s** desse elo para obter **07:29:48** para `disparar_perguntas_competencia`. `app/config/crons.py:17,669–672,1646–1659`, `app/config/crons_duracao.json:10,67`, `app/config/orcamento_cron.py:8,40–50`. |

**O aval continua valendo se a nova amostra mudar o prazo derivado.** O 1525 identifica 07:28:27 como o resultado **na c22** e herda a autorização para a remontagem certificada. O medidor continua calculando p95 da janela de sete dias × 1,5, arredondado, com piso de 30 s. Sem amostra elegível para uma chave, conserva a medida anterior. A remontagem precisa passar pela grade e pelos selos com os números que efetivamente usar. Se a nova medida exigir horário fora da grade autorizada ou a grade deixar de caber, aplica-se a parada da L-004. Amostras e números após as curas [nao verificado]. `cron_pousa_1212_1525.txt:1`, `cron_pousa_1212_1510.txt:1`, `bin/crons_duracao.py:29–36,69–101,115–124`, `app/config/crons.py:269–299`, `app/chamados/tests/test_contract_crons.py:324–352`, `app/docs/LEIS.md:62` (vivo).

### 2. Compatibilidade e condição de pouso [nao verificado]

As duas mudanças do 1525 fecham os pontos da recusa. O restante do 1510 segue compatível com o PROXIMO fornecido e com a lei viva. A palavra de Ronald cobre os horários nomeados e o `--dias 2 --apply` no cron. O dry único do rito é a leitura pré-instalação, sem `--apply`, com a contagem no RELATO. O retroativo de 27/11 a 10/12 fica no BACKLOG. `cron_pousa_1212_1525.txt:1`, `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:27–35` (vivo), `app/config/crons.py:657,757`, `app/ponto/management/commands/detectar_par_relampago.py:214–228,274–278`, `app/ponto/services/par_relampago_na_lista.py:220–254`, `app/docs/LEIS.md:112,133,135` (vivo).

**Nenhum bloqueio adicional ao aval ficou demonstrado.** Há um detalhe operacional que a conferência anterior deixou passar. `install` pode devolver `0` mesmo se `crontab -` falhar. O `check` verde exigido pelo aval é a confirmação de que o host ficou igual ao render. As duas entradas que motivaram a recusa da c16 aparecem na grade da c22. O diff atual do host e a execução do `check` [nao verificado]. `bin/crons.sh:18–30`, `app/config/crons.py:342–348`, `app/docs/RELATO.md:3359` (vivo), `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:62` (vivo).

A inteira verde registrada é da c22. Para o pouso valem os RED e mutantes das curas, nova inteira verde, integral dos três selos e opus final com EFEITO e `APROVA-DIFF` da árvore que pousa. Na vez da obra, em pouso próprio, a sessão guarda `crontab -l` na pasta da obra, faz **merge → commit → deploy** no mesmo ato, registra o smoke da L-083 e segue **`install --seco` → dry único com contagem no RELATO → `install` → `check` verde**. O recibo `confere.rc` do 1525, a vez na fila e as provas desta remontagem [nao verificado]. `CLAUDE.md:22–25`, `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:27–30` (vivo), `app/docs/RELATO.md:3503,3563,3581,3648` (vivo), `app/docs/LEIS.md:112,133,135,149` (vivo), `bin/disjuntor.py:3371–3408,3564–3574`.

### 3. Brief das curas

| Cura e arquivo-alvo | Censo fechado da mudança | RED e resposta da regra |
|---|---|---|
| **Ensaio FALHOU** · `bin/sombra.sh:526–539` | `bloco` grava o estado por `carimbar`. O cron chama `--refazer && --bloco`, e o envelope grava `exit` no JSONL e emite o carimbo de fim para `0` e `2`. Medidor, A5 e vigia de cron quebrado leem o JSONL. `--conferir` lê o carimbo para deploy, trava, placar do Code e as duas rotinas de simulação/diff. O selo de captura lê a ordem de publicação. `bin/sombra.sh:89–97,526–565`, `app/config/crons.py:386–388`, `bin/cron_run.sh:11–38`, `bin/crons_duracao.py:92–100`, `app/core/management/commands/pipeline_placar.py:63–83`, `app/core/services/crons_quebrados.py:20–47`, `bin/deploy.sh:132–149`, `bin/trava.sh:40–53`, `bin/placar_code.sh:155–160`, `bin/simular_folha.sh:68`, `bin/diff_janela_he_total.sh:19`, `bin/tests/test_sombra_captura_teste.sh:46–50`. | Forçar erro de comando ou divergência no bloco. Deve gravar `FALHOU`, devolver **1**, chegar ao A5 como `ERRO` e ficar fora da amostra e do carimbo de fim. O `2` conta como alarme de negócio e, por isso, não serve para esta cura. Com `OK`, o bloco continua devolvendo `0` e publicando a captura após o carimbo. `cron_pousa_1212_1510.txt:1`, `bin/sombra.sh:526–539`, `bin/cron_run.sh:19–33`, `bin/crons_duracao.py:31–36,92–100`, `app/core/management/commands/pipeline_placar.py:78–83,119–134`. |
| **Dia semanal do medidor** · `app/config/crons.py:2448–2480` | A grade declara o dia. `bin/crons.sh` instala o render. O medidor lê os cinco campos do crontab instalado e chama `corrida_no_horario` sobre essa grade. `cron_run.sh` escreve o início local e `crons_duracao.py` é o escritor do JSON de duração. A configuração carrega o JSON, e o orçamento o consome. Já há um leitor do campo semanal no cálculo de sobreposições. `app/config/crons.py:154–169,644,2012–2029,2092–2093`, `bin/crons.sh:14–30`, `bin/cron_run.sh:7–13`, `bin/crons_duracao.py:43–64,98–124`, `app/config/orcamento_cron.py:17–24,84–105`. | `vigiar_motor_autoridade` às 08:35 no **domingo** é elegível, se a saída também for elegível. À mesma hora na **segunda**, fica fora. Cobrir o crontab instalado e preservar a tolerância de zero a dois minutos no disparo correto. `cron_pousa_1212_1510.txt:1`, `app/config/crons.py:644,2448–2480`, `bin/crons_duracao.py:43–64,92–100`, `app/core/tests/test_contract_crons_duracao_horario.py:31–40,134–150`. |
| **Cartório por empresa no A5** · `app/core/management/commands/pipeline_placar.py:112–139` | A grade declara empresas e dependências. O envelope escreve `(nome, emp)` no JSONL. `esperados` e `medidos` montam as chaves, `placar` julga a dependência e `handle --alarme` publica o resultado. A espera operacional por carimbo tem seu próprio leitor em `encadeado.sh`. `app/config/crons.py:17,534,661–672,1994–2001`, `bin/cron_run.sh:5–25`, `app/core/management/commands/pipeline_placar.py:13–14,40–83,112–165`, `bin/encadeado.sh:88–100`. | Consumidor global com cartório **2, 3 e 4** concluídos fica `OK` quanto a essa dependência. Retirar uma empresa ou pôr erro nela deve dar `DEPENDENCIA_QUEBRADA`. Consumidor por empresa consulta a sua chave quando o produtor é por empresa. `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:30` (vivo), `app/config/crons.py:17,534,661–672`, `app/core/management/commands/pipeline_placar.py:40–53,73–83,128–134`. |
| **L-083 e consulta às 04:16** · `app/docs/LEIS.md:110` na cópia, `:112` no vivo, e `app/docs/CRONS.md:39` | A sessão registra na L-083 o ajuste autorizado. A grade já escreve **04:16** no render e a consulta já publica a hora. O teste de documentação coteja consulta e render. O selo de índice lê `LEIS.md` e `CORTES.json`. O deploy lê o modo agendado, e o selo de reciclagem verifica a presença do comando no host. `cron_pousa_1212_1510.txt:1`, `app/config/crons.py:356–361,2012–2019`, `app/docs/CRONS.md:7–11,39`, `app/core/tests/test_crons_na_documentacao.py:40–51,64–85`, `bin/tests/test_leis_indice.sh:4–8,17–18`, `bin/deploy.sh:132–149`, `bin/selo_reciclagem.sh:70–75`. | Lei ou consulta dizendo **03:30** deve reprovar. As duas devem publicar **04:16**, com a grade como fonte da hora. O escopo é a rede de segurança agendada da L-083, que também exige smoke após o deploy. `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:112` (vivo), `app/config/crons.py:356–361`, `app/docs/CRONS.md:39`. |
| **`vigiar_retido_calado` em série** · `app/docs/CRONS.md:61–62` | A grade declara os dois elos com o mesmo gatilho, e `corrente` os emite em ordem de declaração. O orçamento soma a duração de cada elo. `crons corrente` imprime a sequência e o wrapper espera a chamada de cada elo terminar antes de chamar o próximo. A consulta é a edição do patch. `app/config/crons.py:1794–1803,1857–1859,1982–2002`, `app/config/orcamento_cron.py:47–50`, `app/core/management/commands/crons.py:41–48`, `bin/encadeado.sh:54–68`, `app/docs/CRONS.md:7–11,61–62`. | A descrição «em paralelo» deve reprovar. A ordem publicada é `vigiar_pausa_export`, `vigiar_retido_calado`, `vigiar_fio_morto`. Os dois últimos conservam o mesmo gatilho e os **30 s** do retido entram no prazo do fio morto. `cron_pousa_1212_1510.txt:1`, `app/config/crons.py:1794–1803,1857–1859,1982–2002`, `app/config/crons_duracao.json:123`, `app/config/orcamento_cron.py:47–50`, `bin/encadeado.sh:54–68`. |

Dos arquivos-alvo das curas, **`app/config/crons.py` é vedado ao construtor Codex** e vai ao opus. `bin/sombra.sh` é `bin/` comum. O patch do placar e a consulta cabem ao Codex em cópia, e a sessão registra o ajuste do texto da L-083. Para esta obra, a vedação também cobre os 12 arquivos da lista fechada e os selos que os nomeiam, `CLAUDE.md` e `.claude/`. `bin/deploy.sh` está na lista fechada e entra no rito de pouso. `CLAUDE.md:267–275,285–297`, `bin/codex_pergunta.sh:273–302,355–357`, `.claude/skills/codex-e-agentes/SKILL.md:24–39`, `cron_pousa_1212_1510.txt:1`.

## 12/12 15:26 · sessao feee2c2841eb · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs e os mutantes | onde: app/chamados/tests/test_a27_recusa_com_dono.py:212

## O que saiu e o que ficou

| Arquivo | Resultado |
|---|---|
| `app/chamados/services/becos.py`, `app/chamados/services/fio.py`, `app/chamados/services/passivo_validado.py`, `app/ponto/registro_batida.py` | Voltaram byte a byte a `f02977b26`. Saíram o veto no beco, a seleção repetida no Fio, a devolução genérica no passivo e a extração usada para antecipar o S148. `app/chamados/services/becos.py:35` · `app/chamados/services/fio.py:866` · `app/chamados/services/passivo_validado.py:617` · `app/ponto/registro_batida.py:171` |
| `app/chamados/models.py` | Saiu o veto geral no fecho. D1 formata o texto no nascimento pelo instante civil do marco quando a leitura fornece uma data única. D2 reserva `fato_ocupado` ao escritor que exige a lâmpada `is True`. `app/chamados/models.py:2077` · `app/chamados/models.py:3550` · `app/chamados/models.py:3704` · `app/chamados/models.py:3784` |
| `app/chamados/services/materializacao.py` | Saíram a antecipação por PK, o commit separado, as opções de contagem, a devolução genérica e a política ampla de exceções. Na recusa do S148, a célula é relida e carimbo, motivo e ocorrência compõem o mesmo ato. Na cauda automática, uma irmã ainda pronta conserva a entrada pelo Regularizar após `fato_ocupado`. `app/chamados/services/materializacao.py:1901` · `app/chamados/services/materializacao.py:2265` · `app/chamados/services/materializacao.py:2303` · `app/chamados/services/materializacao.py:2455` |
| `app/chamados/services/validacao.py` | Voltaram o `atomic` da ação inteira por item e a reconferência da classe sob trava. A validação ainda reutiliza uma instância, então descarta o memo após a releitura e exige `DATA_EM_DISPUTA` antes do carimbo. `app/chamados/services/validacao.py:765` · `app/chamados/services/validacao.py:794` · `app/chamados/services/validacao.py:1196` |
| `app/chamados/signals.py` | O callback disparado pelo carimbo `fato_ocupado` consulta o inventário de prontas antes de chamar o beco. `app/chamados/signals.py:247` |
| `app/chamados/juizes.py` | D3 admite na correção do questionário aberto a resposta com `fato_ocupado` sem lâmpada `True`, respeitando a tranca. O POST existente chama `reabrir_para_correcao`, que registra a foto da resposta e da validação antes de limpar a projeção. `app/chamados/juizes.py:1980` · `app/chamados/views.py:1433` · `app/chamados/services/disputa_emissao.py:1730` |
| `app/chamados/veredito_lavrado.py`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py` | A falha de lavra sobe no carimbo D2. O comando e o recibo da materialização usam o retorno efetivo de `fechar`. `app/chamados/veredito_lavrado.py:263` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/chamados/services/materializacao.py:2321` |

O plantio continua entregando ao registrador o instante da batida e o dia do turno em campos distintos. App e Fio exibem o texto gravado. `app/chamados/services/materializacao.py:785` · `app/chamados/services/materializacao.py:1706` · `app/ponto/registro_batida.py:221` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163`

**`git diff --stat f02977b26` de produção**, com o recorte de caminhos. A candidata tinha 8 arquivos e `+455/-189`.

```text
 app/chamados/juizes.py                             |  9 ++-
 .../commands/encerrar_perguntas_com_fato.py        |  4 +-
 app/chamados/models.py                             | 33 +++++++--
 app/chamados/services/materializacao.py            | 78 ++++++++++++++--------
 app/chamados/services/validacao.py                 |  9 ++-
 app/chamados/signals.py                            |  4 ++
 app/chamados/veredito_lavrado.py                   |  5 +-
 7 files changed, 102 insertions(+), 40 deletions(-)
```

**`git diff --stat f02977b26` de testes**

```text
 app/chamados/tests/test_a27_recusa_com_dono.py     | 347 ++++++++++++++++++++-
 app/chamados/tests/test_bug_par_projetado.py       |  10 +-
 .../tests/test_carimbo_colisao_d2_sem_banco.py     | 218 +++++++++++++
 .../tests/test_contract_leitores_vitalidade.py     |   2 +
 app/chamados/tests/test_o261e_f2_porta_carimbo.py  |   7 +-
 app/chamados/tests/test_selo_a8_autor.py           |  47 ++-
 6 files changed, 619 insertions(+), 12 deletions(-)
```

## Testes retirados e preservados [nao verificado]

As referências `c27` identificam os testes na revisão anterior ao recorte. [nao verificado]

| Testes retirados ou reformulados | Motivo | [nao verificado]
|---|---|
| A27, `colisao_tipo_oposto_sem_lampada`, os dois `s148_na_saida_da_manha` e `regularizar_hora_com_lampada_apagada` | A prova de D2 passou ao caso parametrizado `False`/`None`/`True` e ao contrato das 17h. Saíram as expectativas de devolução genérica. A asserção de terminal que já existia na base ganhou uma lâmpada acesa na fixture. `c27:app/chamados/tests/test_a27_recusa_com_dono.py:58,79,82,229` · `app/chamados/tests/test_a27_recusa_com_dono.py:68,241,299` |
| A27, `regularizacao_e_callback`, `regularizar_ancora_sem_marco`, `o317_devolve` e `post_de_validacao_da_ancora_devolve` | Exercitavam a política de devolução retirada dos caminhos granular, passivo e `data_hora`. `c27:app/chamados/tests/test_a27_recusa_com_dono.py:261,308,318,334` |
| A27, `falha_ao_gravar_recusa_da_irma_sem_destino` e as seis falhas da irmã no BUG-PAR | Exigiam propagar a exceção por todo o plantio ou pelo par. Ficam as provas da falha dentro da recusa, incluindo a ocorrência já escrita e a lavra já escrita. As asserções anteriores do BUG-PAR sobre o recibo de terminal foram preservadas com a testemunha na fixture. `c27:app/chamados/tests/test_a27_recusa_com_dono.py:150` · `c27:app/chamados/tests/test_bug_par_projetado.py:982,985,988,991,994,997` · `app/chamados/tests/test_bug_par_projetado.py:959` · `app/chamados/tests/test_a27_recusa_com_dono.py:278` · `app/chamados/tests/test_selo_a8_autor.py:96` |
| A27, os dois `validacao_direta_*`, `hora_pronta_anterior`, `lote_real_deixa_aberta` e as duas falhas que exigiam preservar o commit anterior | Exercitavam a contagem especial, a ordem de antecipação ou a sobrevivência da saída ao rollback da âncora. O caso da irmã distante foi refeito pelo lote, callback e Regularizar. `c27:app/chamados/tests/test_a27_recusa_com_dono.py:396,442,478,499,562,565,617` · `app/chamados/tests/test_a27_recusa_com_dono.py:391` |
| Sem banco, falhas da irmã em `219,222,225,228,231,234,489,599,1218` e devoluções em `463,466,469,472,475,486` | Saíram as expectativas de propagação ampla e de devolução genérica. Ficam a exceção da lavra D2 e o rollback do ato da recusa. `c27:app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:219,463,489,599,1218` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:193,203` |
| Sem banco, antecipação em `492,495,498,501,504,551,625,628,1141,1144,1215,1299` | Saíram os contratos de commit antecipado, releitura em ciclos, classificação após commit e soma de tentativas. Os contratos de rollback por item e mudança de data foram reescritos para o fluxo restaurado. `c27:app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:492,551,625,1141,1215,1299` · `app/chamados/tests/test_a27_recusa_com_dono.py:316,423` |
| Sem banco, quitação e proteção em `1147,1150,1153,1156,1159,1162,1166,1170,1228` | Saíram o veto geral, o classificador de véspera usado na antecipação e as variantes de quitação que dependiam deles. Ficam a colisão real no noturno e a mesma distância no diurno, além da irmã acessível pelo Regularizar. `c27:app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1147,1162,1170,1228` · `app/chamados/tests/test_a27_recusa_com_dono.py:241,299,391` |
| `test_dedup_retratada_c2.py`, `test_resolver_f1a.py` e ajustes de selos e dublês de c27 | Saiu o teste da extração `batida_reutilizavel` e saíram os dois testes de quitação específicos do Resolver. Voltaram à base os dublês de mensal, C7, backfill, F5 e guarda de classe. Os selos que mudaram com D2 conservam a checagem da porta de identidade e registram o acesso ao inventário da cauda. `c27:app/ponto/tests/test_dedup_retratada_c2.py:190` · `c27:app/ponto/tests/test_resolver_f1a.py:295,308` · `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:752` · `app/chamados/tests/test_o261e_f2_porta_carimbo.py:901` · `app/chamados/tests/test_contract_leitores_vitalidade.py:115` |

## REDs e mutantes

| RED | Falha esperada com o mutante |
|---|---|
| 1 | O emissor grava `28/10/2026` no texto da saída de 29/10. A prova também confere `data_evento` e a batida pelo registrador real. `app/chamados/tests/test_a27_recusa_com_dono.py:212` |
| 2 | `False`, `None` e `1` passam a carimbar. As variações de frescor, autoria, lavra, relógio, ocorrência e rollback estão no bloco D2 abaixo. `app/chamados/tests/test_a27_recusa_com_dono.py:241,278` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:107` |
| 3 | A colisão das 17h grava `DEVOLUCAO` no lote ou no passivo. `app/chamados/tests/test_a27_recusa_com_dono.py:299` |
| 4 | A exceção do segundo item escapa com a validação, a projeção ou a batida daquele item ainda gravada. `app/chamados/tests/test_a27_recusa_com_dono.py:316` |
| 5 | O veto impede carimbar a muda no desligamento, ou o comando declara duas fechadas quando só uma fechou. `app/chamados/tests/test_a27_recusa_com_dono.py:346,372` |
| 6 | O fecho automático tira a disputa aberta do Fio antes que o Regularizar alcance a irmã adiada. `app/chamados/tests/test_a27_recusa_com_dono.py:391` |
| 7 | A leitura reaproveita o dia antigo. O espião detecta `_carimbar_validacao` quando deveria sair `DATA_EM_DISPUTA`. `app/chamados/tests/test_a27_recusa_com_dono.py:423` |
| 8 | A resposta validada com terminal falso fica fora da correção e a reabertura perde a trilha esperada. `app/chamados/tests/test_a27_recusa_com_dono.py:441` |

Patches propostos, independentes entre si.

```diff
# RED 1 — app/chamados/models.py, _nascer
-                        p.pergunta = p.pergunta.replace(dia_no_texto, datas.pop(), 1)
+                        pass

# RED 2 — app/chamados/models.py, carimbar
-            if fato_do_marco_no_espelho(self) is not True:
+            if False:

# RED 3a — app/chamados/services/materializacao.py, lote granular, após _materializar_uma
+                elif erros and 'colisao tipo-oposto' in erros[-1]:
+                    from chamados.services.validacao import devolver_validacao_recusada
+                    devolver_validacao_recusada(p, request_user, reabrir=False)

# RED 3b — app/chamados/services/passivo_validado.py, _plantar_o_dia, ramo da recusa
+                    if erros and traduzir_recusa(erros[-1])[0] == 'COLISAO':
+                        from chamados.services.validacao import devolver_validacao_recusada
+                        devolver_validacao_recusada(p, user, reabrir=False)

# RED 4 — app/chamados/services/validacao.py, validar_lote_classe_a
-            acao_validar_pergunta(request, perg.disputa, _resp)
+        acao_validar_pergunta(request, perg.disputa, _resp)

# RED 5a — app/chamados/models.py, DisputaSupervisao.fechar, antes de carimbar as mudas
+            if motivo == self.FECHOU_DESLIGAMENTO and self.perguntas.filter(
+                    via_resolucao=PerguntaDisputa.VIA_FATO_OCUPADO).exists():
+                return False

# RED 5b — app/chamados/management/commands/encerrar_perguntas_com_fato.py
-                fechadas += int(bool(fechou))
+                fechadas += 1

# RED 6a — app/chamados/services/materializacao.py, _fechar_disputa_se_quitada
-        if (disputa.perguntas.filter(via_resolucao=PerguntaDisputa.VIA_FATO_OCUPADO,
-                                    materializada_em__isnull=False).exists()
-                and perguntas_prontas_da_disputa(disputa).exists()):
-            return pendentes, False

# RED 6b — app/chamados/signals.py, _becos_post_save_pergunta
-                if perguntas_prontas_da_disputa(instance.disputa).exists():
-                    return

# RED 7 — app/chamados/services/validacao.py, validar_pergunta
-        perg.__dict__.pop('_dfd_memo', None)

# RED 8 — app/chamados/juizes.py, perguntas_corrigiveis
-    ids = [p.pk for p in perguntas if pergunta_sem_lastro_ou_viva(p) or (
-        p.via_resolucao == PerguntaDisputa.VIA_FATO_OCUPADO
-        and not dia_da_pergunta_trancado(p)
-        and fato_do_marco_no_espelho(p) is not True
-    )]
+    ids = [p.pk for p in perguntas if pergunta_sem_lastro_ou_viva(p)]
```

As provas complementares de D2 prendem, respectivamente, a releitura da célula, o motivo, a autoria, a ocorrência quando só o carimbo mudou, o mesmo instante na lavra, o veto à porta de identidade, a propagação da falha do julgador e o rollback da escrita. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116,132,150,158,173,187,193,203` · `app/chamados/tests/test_selo_a8_autor.py:96` · `app/chamados/tests/test_a27_recusa_com_dono.py:278`

```diff
# D2 frescor — app/chamados/services/materializacao.py, _carimbar_recusa
-        if codigo == 'COLISAO':
-            campos.append('celula')

# D2 motivo com terminal — mesmo arquivo e função
-        if _muda_motivo:
+        if _muda_motivo and carimbou is not True:

# D2 autoria — mesmo arquivo e função
-                    and p.carimbar(PerguntaDisputa.VIA_FATO_OCUPADO, request_user,
+                    and p.carimbar(PerguntaDisputa.VIA_FATO_OCUPADO, None,

# D2 ocorrência quando chega o terminal — mesmo arquivo e função
-        if (carimbou is True or _muda_motivo) and p.chamado_destino_id:
+        if _muda_motivo and p.chamado_destino_id:

# D2 ocorrência quando o escritor recusa e o motivo é o mesmo — mesmo arquivo e função
-        if (carimbou is True or _muda_motivo) and p.chamado_destino_id:
+        if (codigo == 'COLISAO' or _muda_motivo) and p.chamado_destino_id:

# D2 relógio — app/chamados/models.py, carimbar
+                if colisao:
+                    corte['agora'] = _tz.now()
                 _vl.lavrar(self, salvar=False, **corte)

# D2 porta de identidade — app/chamados/models.py, carimbar_identidade
-        if via == self.VIA_FATO_OCUPADO or via not in self.vias_de_identidade():
+        if via not in self.vias_de_identidade():

# D2 falha do julgador — app/chamados/veredito_lavrado.py, lavrar
-        if estrito:
-            raise

# D2 falha após escrita da ocorrência ou da lavra — app/chamados/services/materializacao.py, _carimbar_recusa
-            recusa.enter_context(transaction.atomic())
```

## O que ficou sem prova

- Conferi sintaxe em memória, `git diff --check` e a igualdade byte a byte dos quatro arquivos restaurados. Execução da suíte, dos REDs e dos mutantes, contador do Vigia e desfecho de col999 e #56641 em produção ficam [nao verificado]. [nao verificado]
- D3 foi ligado à correção do questionário **aberto**. Para recuperar automaticamente o legado ainda validado seriam necessários três sítios: admitir a via no seletor da Relavra, encaminhar o terminal inválido ao escritor que também retira a validação e medir essa mesma elegibilidade no Vigia. Hoje a Relavra preserva a validação, e o C6 encerra a leitura por ela. A rota automática ficou fora do recorte. `app/chamados/services/relavra_via.py:171,217,244` · `app/chamados/juizes.py:1617` · `app/chamados/services/vigia_fio.py:821,830`
- A prova da irmã cobre a cauda do lote e o callback do carimbo. O comando independente de becos segue pelo classificador da base. O alcance após uma execução desse comando fica [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:391` · `app/chamados/management/commands/fechar_becos_disputa.py:39`
- D1 usa os instantes que o leitor devolve. Emissão sem instante legível ou com pontas cobradas em datas civis diferentes ficou sem comprovação. `app/chamados/models.py:3554` · `app/chamados/juizes.py:1071,1099`

```text
Recorta a saída noturna ao marco cobrado e à recusa do S148

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/docs/PROMPTS.md:2161, testemunha=app/chamados/juizes.py:1039, RED=app/chamados/tests/test_a27_recusa_com_dono.py:212, quem-mais-le=app/api/views.py:1138 e app/templates/chamados/partials/modal_fio.html:163, juizes novos=0, padrao=Single Writer Principle
```

## 12/12 15:13 · sessao 26a096fa9d86 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fixar o horizonte da HE e a selecao da versao para o devido da 09 antes de construir | onde: app/ponto/services/cartorio.py:284

### 1. Os três pontos da conferência de 14:40

| Ponto | Resposta do aval de 15:05 |
|---|---|
| **Lei citada** | **Responde.** O V3-HE-ANCORA de 31/10 põe a HE depois de cumprido o previsto. A L-085 atribui o previsto ao dia de início. O V6 decide se os pares pertencem à mesma jornada pelo separador da classe e pela pausa da ata. O consumo do previsto segue a ordem cronológica, sobre a base elegível pela L-097. [he_12x36_1212_1505.txt:1] [app/docs/RELATO-ARQUIVO.md:48142] [app/docs/LEIS.md:75,115,117] [app/docs/PROMPTS.md:2852] |
| **Alcance por competência** | **Responde em parte.** O aval substitui “só aberta, 11 em diante” pela L-124 e pela guarda existente. Ainda falta fechar qual versão o mensal vai usar em cada competência e como o devido da 09 vai rodar com a cura quando a vigência normal começar depois da 09. A troca de `calcular_devido` resolve a leitura do gravado, mas hoje não seleciona versão. [he_12x36_1212_1505.txt:1] [app/docs/LEIS.md:145,156] [app/ponto/services/cartorio.py:284–303] [app/ponto/services/fechamento.py:658–662,777–790,946–977] |
| **Matriz fechada** | **Responde.** O `!` nomeia o motor e põe HE-12X36-DOIS-PARES como adendo da PAR. Os casos 7, 10 e 14 continuam no contrato e os nove casos 1–6, 8, 9 e 11 continuam como trava de regressão. O despacho vivo confirma o adendo e condiciona a construção à conferência verde. [he_12x36_1212_1505.txt:1] [app/docs/PROMPTS.md:3755,3836 (vivo)] [app/docs/RELATO.md:3647 (vivo)] | [nao verificado]

### 2. Alcance pelo mecanismo existente

**É viável sem `if` por mês. Na p37, `versao_para` ainda não chega à conta mensal de HE.** Ele resolve a competência pelo calendário da empresa e devolve a maior versão vigente. O cartório usa essa resposta na impressão da célula. Já o mensal monta o motor por `get_motor_cct`, passa pela apuração por fatia e entrega ao cálculo o dia julgado, sem alimentar uma versão da regra de HE. Um aumento global em `REGRA_VERSOES`, sozinho, altera a impressão das células no horizonte e deixa a conta mensal como está. [app/ponto/services/cartorio.py:162–166,284–303,522–529,1397–1400,1635–1646] [app/ponto/services/fechamento.py:343–349,410–415,946–978] [app/ponto/motor_calculo_v2.py:2871–2876,3274–3293]

O desenho é declarar a vigência da **regra de HE** no seletor existente, preservando a versão que carimba as atas, e fazer a apuração consumir essa resposta pelo **dia inicial julgado e pela empresa**. A seleção precisa valer também no espelho, que tem caminho próprio até o motor. Antes do horizonte, fato novo continua pela porta de evento e é apurado pela versão daquela competência. Para a 09 guardada, a medição e a Pauta da lista fechada selecionam explicitamente a versão da cura em memória, pela mesma conta. `calcular_devido=True` abre essa leitura, enquanto a `GUARDA_COMPETENCIA` segue decidindo a escrita. [app/docs/PLANO-PADROES.md:70–76] [app/ponto/services/cartorio.py:284–303,522–529] [app/ponto/services/fechamento.py:658–662,839–844,2188–2206] [app/ponto/services/espelho.py:1203–1224] [he_12x36_1212_1505.txt:1]

**Com horizonte normal em 11/2026**, o desenho fica assim. É o resultado do default “corrente + anterior” se a corrente do calendário for 12, como no precedente registrado no cartório. Se a corrente tomada para o corte for 11, o mesmo default começa em 10. O calendário é por empresa, e o estado de entrega por TXT é uma pergunta separada. O horizonte efetivo desta fatia e os cortes das empresas do recorte estão [nao verificado]. [app/docs/PROMPTS.md:1082] [app/ponto/janelas.py:22–45,48–84] [app/ponto/services/cartorio.py:269–271,284–303] [app/folha/export.py:661–679]

| Competência | Efeito com horizonte em 11 |
|---|---|
| **08** | A cura fica fora da vigência normal. A 08 está fora da guarda, então a entrega por si só não barra recálculo. Fato novo usa a versão da 08. [app/ponto/services/fechamento.py:39–53,1877–1889,2199–2206] [app/docs/PLANO-PADROES.md:70–76] |
| **09** | Com TXT vigente para a empresa, a leitura normal devolve o gravado e a guarda barra a escrita mensal e a lavra diária. A medição e a Pauta leem o devido com a versão da cura em memória. Uma empresa sem TXT vigente nessa competência segue a vigência normal. [app/ponto/services/fechamento.py:758–790,839–844,1877–1889] [app/ponto/services/dia_pago.py:488–500] [he_12x36_1212_1505.txt:1] |
| **10** | A 10 fica na versão anterior nesse desenho e segue recalculável pela L-113. Se o horizonte adotado for 10, a cura pode aparecer na leitura online e chegar ao mensal e ao `DiaPago`. O TXT vigente da 10 no momento do aval está [nao verificado]. [app/ponto/services/fechamento.py:46–52,1372–1384,1427–1452,2114–2122] [app/docs/BACKLOG.md:2147 (vivo)] |
| **11** | A cura entra nos caminhos normais de leitura e recálculo. O pouso exige impacto pela função real, por colaborador e rubrica, na 11 e na 09, publicado no RELATO. [app/ponto/services/fechamento.py:976–978,1198–1204,1357–1359,1372–1384,1427–1452] [he_12x36_1212_1505.txt:1] | [nao verificado]
| **Competência entregue depois** | Continua na versão vigente pelo horizonte. A entrega, sozinha, não cria linha na `GUARDA_COMPETENCIA`. Fora da guarda, o caminho genérico pode recalcular e publica Pauta DP quando o gravado da exportada muda. Se houver linha de guarda e TXT vigente, prevalece o veto existente. [app/ponto/services/cartorio.py:284–303] [app/ponto/services/fechamento.py:624–635,1532–1537,1877–1889] [app/docs/LEIS.md:155–156] |

### 3. O que a sonda demonstra

O recorte registra **11 colaboradores e 25 dias-colaborador na 09**: empresa 2 com 9/21, empresa 3 com 2/4 e empresa 4 com zero. Na **11**, registra **9 colaboradores e 12 dias-colaborador**. A sonda conta pares fechados distintos por colaborador e dia julgado, em fatias de ciclo 12x36 com previsto positivo. Isso mede exposição. O antes × depois após janela, pausa e tolerância, a lista nominal por rubrica e o pagamento efetivo estão [nao verificado]. [app/docs/RELATO.md:3550,3564 (vivo)] [app/docs/BACKLOG.md:2424 (vivo)] [x_entrada_dsr.md, seção 3] [app/docs/LEIS.md:136,154]

Para **08 e 10**, o registro diz **“sem linha”**. Universo consultado, cobertura por empresa e zero explícito para essas competências estão [nao verificado]. Se aparecer um caso, a regra de HE e o `!` do adendo continuam escritos. O efeito daquele caso depende da vigência. Abaixo do horizonte, ele não entra na aplicação normal da cura. Dentro do horizonte, precisa entrar no DIFF antes do pouso. Se o DIFF mostrar movimento além do alcance confirmado no aval, a divergência volta ao chat antes de executar a fatia nesse alcance. [app/docs/RELATO.md:3564,3647 (vivo)] [app/docs/LEIS.md:136,145] [he_12x36_1212_1505.txt:1] [nao verificado]

### 4. Plantão e Intermitente

- **Plantão** vem de `tipo_base='plantao'` para `MotorPlantao`, que chama `Motor12x36.calcular_periodo(self, ...)` diretamente. O selo existente do plantão de 24 h espera **120 min de HE50 + 840 min de HE100**. A contraprova da fatia precisa passar pela fábrica e pelo mensal com dois pares, conferindo que o Plantão continua no cálculo atual. [app/ponto/motor_calculo_v2.py:3951–3980,4034–4039,4132–4146] [app/ponto/tests/test_plantao_he_distribuicao.py:23–32]
- **Intermitente** é escolhido pelo ciclo ou pela base `intermitente` e herda `calcular_periodo`. O selo existente exige zero HE por estouro do previsto e zero dobra automática no feriado. A contraprova mensal precisa cobrir dois pares e preservar trabalhado, noturno e HE. `isinstance(self, Motor12x36)` inclui o Intermitente. A fábrica também usa a geometria 12x36 para alguns outros ciclos e para o caso sem escala. Por isso, a seleção única da cura deve exigir **ciclo cadastrado `12x36` e caminho efetivo `Motor12x36` ou `Motor12x36ComEscala`**, aplicada à jornada que o juiz publicou. [app/ponto/motor_calculo_v2.py:3274–3283,3985–3995,4007–4022,4050–4056,4067–4099,4122–4133] [app/ponto/tests/test_intermitente.py:34–38,54–68] [nao verificado]

### 5. Pauta DP da guardada

**Sim, o comportamento está na lei viva.** A L-092 manda levar ao DP o gravado e o devido do motor. Na guardada, o ajuste literal para `calcular_devido=True` vem do aval de 15:05. O Plano de Folgas já usa essa opção junto de `somente_leitura=True`. Na p37, o comando genérico ainda usa apenas `somente_leitura=True` e, em estado estável, compara o gravado com ele mesmo na guardada. [app/docs/LEIS.md:127,161 (vivo)] [he_12x36_1212_1505.txt:1] [app/escala/folgas.py:835–849] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–132] [app/ponto/services/fechamento.py:777–790]

O leitor a alterar é `_medir`. O novo resultado alimenta os baldes de diferença, a saída do dry, as filhas por campo e a detecção de pauta existente divergente ou que ficou velha. O comando compara **todos os campos numéricos** do gravado com o devido inteiro. Por isso, a lista fechada de pessoas ainda precisa ser conferida contra o antes × depois da cura por rubrica. A diferença integral da Pauta pode incluir valores de outra origem. O cadastro em `crons.py` descreve um ato manual por competência. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–176,192–227] [app/config/crons.py:855–860] [app/docs/RELATO-ARQUIVO.md:47433] [he_12x36_1212_1505.txt:1]

Os testes do comando usam **08**, fora da guarda. Os casos a revalidar são dois números pela autoridade, igualdade, dry, hash, deduplicação e convergência. Falta um RED pela porta do comando em **09 com TXT vigente**, que faça a leitura comum devolver o pago e a Pauta trazer o devido distinto, com o gravado intacto. O teste do Plano de Folgas cobre outra porta. [app/pautas/tests/test_pauta_pago_x_devido_exportada.py:57–91,99–118,130–133,166–196,316–343] [app/escala/tests/test_folga_alcanca_o_dia.py:267–293] [nao verificado]

**O comando não escreve o gravado da folha.** A chamada lê em memória, sem lavra de `DiaPago`. Com `--escrever`, o comando trava e confere o `FechamentoMensal`, grava o arquivo de reversão e escreve a cabeça e as filhas da Pauta. O hash do comando cobre `FechamentoMensal`. A preservação de `DiaPago` e TXT no RED decorre também de passar pelas portas e conferir esses estados. [app/ponto/services/fechamento.py:658–662,731,1366–1380,1427–1436] [app/ponto/portas/regen_exportada.py:56–84] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151–157,178–220] [app/pautas/tests/test_pauta_pago_x_devido_exportada.py:185–196]

### 6. Demais limites do contrato

Não encontrei outra contradição no texto. O adendo autoriza consumir o previsto uma vez dentro da jornada julgada. Aplicá-lo a dois pares que o V6 ou a L-132 separam, inclusive na troca de vínculo, violaria o contrato. A L-097 continua classificando a cauda para HE e preservando trabalhado e noturno nos ramos previstos. A indenização de pausa e sua distribuição continuam sob L-031, L-032 e L-131. O aval preserva as proibições de mexer nas batidas, duplicar a noite, mudar o separador, tocar o gravado guardado ou introduzir `SKIP`. A exigência específica de DIFF para o pouso é compatível com L-110 e L-114 e com a certificação pela matriz. [app/docs/PROMPTS.md:2852,3755 (vivo para 3755)] [app/docs/LEIS.md:79–80,115,136,154 (p37)] [app/docs/LEIS.md:80–81,154–156 (vivo)] [he_12x36_1212_1505.txt:1] [nao verificado]

### 7. Brief

O censo fechado, o mapa de sítios para alteração e a bateria completa de REDs ficam condicionados à conferência verde. O ponto a resolver é **qual versão vale para a HE nas competências normais e como essa mesma cura é selecionada, em memória, para a Pauta da 09**. A PAR segue na certificação da p37 conforme o despacho anexado. [he_12x36_1212_1505.txt:1] [app/docs/RELATO.md:3647 (vivo)] [logs/PAR-PELO-TURNO/PROXIMO.md:297–298 (anexo)]

## 12/12 15:13 · sessao 5cdf626e6d67 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 7 | proximo: corrigir os vetos, a porta e a trilha, depois rodar os selos de disco | onde: bin/retencao_disco.py:550

A cópia montada tem os trechos da c2 que conferi. A confirmação de `HEAD=1a2d56c20bd7f59483d8f4015a7ebdffa2a22179` e da base `f6b306adc` fica [nao verificado]. A cópia veio sem `.git`.

## BLOQUEIO

1. **Limpeza e ponta do Git.** A inspeção aceita um diretório chamado `__pycache__` ou `.pytest_cache` sem conferir o conteúdo. Uma `wt-alvo` antiga, registrada e na `main`, com um `app/__pycache__/dump.sql` ignorado, pode entrar no plano e chegar ao `worktree remove` sem `--force`. O veto `PROIBIDO` examina o caminho da cópia, e a exceção de cache deixa passar o `dump.sql` dentro dela. A execução desse contraexemplo fica [nao verificado]. Há também uma janela para a ponta mudar: depois da checagem, um checkout limpo de outro SHA pode manter inode e tamanho e chegar à baixa com o SHA anterior na ref de rescaldo. O selo só muda a ponta **antes** do apply. `bin/retencao_disco.py:84`, `bin/retencao_disco.py:644`, `bin/retencao_disco.py:655`, `bin/retencao_disco.py:844`, `bin/retencao_disco.py:867`, `bin/retencao_disco.py:879`, `bin/tests/test_retencao_copias.sh:279`.

2. **ORDEM VIVA, `.recusa` e `LEASE_PERDIDA`.** Se o `BACKLOG` do HEAD põe `ALVO` numa raia viva e a cópia de trabalho troca só essa raia para `OUTRA`, com o mesmo carimbo válido, `wt-alvo` pode sair. A c2 reimplementa parte do juízo de `defeito_raias()` e omite a comparação com o HEAD. Para `.recusa`, a c2 procura `<wt>/.recusa`, mas o wrapper grava `<resposta>.recusa`. Para `LEASE_PERDIDA`, a c2 veta o marcador local ou a projeção associada com esse motivo, inclusive fecho inconclusivo, mas descarta o `fim` da trilha, cujo décimo campo pode registrar `LEASE_PERDIDA`. Exemplo legado: uma cópia tem um `ini` e uma projeção fechada que casa obra, PID, hash e hora, porém a recusa ou a perda da lease só ficou no sidecar ou no `fim`. Esse sinal fica fora da decisão. O selo usa o marcador dentro da cópia e uma projeção já marcada, respectivamente. `bin/retencao_disco.py:550`, `bin/retencao_disco.py:556`, `bin/retencao_disco.py:592`, `bin/retencao_disco.py:612`, `bin/retencao_disco.py:857`, `bin/rc_sem_colher.py:828`, `bin/rc_sem_colher.py:862`, `bin/codex_pergunta.sh:796`, `bin/codex_pergunta.sh:813`, `bin/codex_pergunta.sh:1115`, `bin/codex_limite_estado.py:49`, `bin/tests/test_retencao_copias.sh:141`.

3. **Uso vivo já existente.** Um processo de outro UID com argumento `/work/sub/../wt-alvo/app` passa pelo teste textual se `/work/wt-alvo/app` é a origem conhecida e o processo não monta a cópia. O nome `wt-alvo` também não casa depois de `/`. No fallback do Docker, um bind da cópia via outro bind do host pode escapar: `inspect` devolve `/alias/wt-alvo/app`, `realpath` conserva o alias de montagem, e o código compara só com `/work/wt-alvo`. O selo cobre argumento canônico e `mountinfo` legível com origem direta, inclusive uma subpasta. Esses contraexemplos usam processos que já existiam quando a inspeção começou. `bin/retencao_disco.py:681`, `bin/retencao_disco.py:688`, `bin/retencao_disco.py:703`, `bin/retencao_disco.py:717`, `bin/retencao_disco.py:731`, `bin/tests/test_retencao_copias.sh:163`.

4. **Porta do plano.** Ausente, bloco duplicado, edição só na fonte, ID incompatível, `origin/main` sem confirmação ou commit anunciado indisponível localmente dão zero baixas `wt`. Com outra ponta já presente na hora da reconferência, o SHA muda a prova e só o item divergente fica. Um plano velho ainda vale se fonte, remoto e item conferirem. O contrato anexado não fixa validade. Já uma edição manual com ID e GiB recalculados, publicada igual dos dois lados, é aceita. O leitor também aceita linha de item repetida em bloco recalculado e só a deduplica depois de somar o tamanho. O ID verifica conteúdo, sem provar que a CLI produziu o seco. Há ainda uma divergência na publicação normal: um tamanho decimal de 11 dígitos pode casar a máscara de CPF e virar `[cpf]`, fazendo o apply recusar o plano publicado pelo próprio timer. O selo copia `RELATO.md` diretamente para o repositório bare de teste. Ocorrência dessa máscara em produção [nao verificado]. `bin/retencao_disco.py:758`, `bin/retencao_disco.py:782`, `bin/retencao_disco.py:825`, `bin/retencao_disco.py:870`, `bin/relato.sh:228`, `bin/raspar_publico.py:29`, `bin/nome_no_texto.py:41`, `bin/nome_no_texto.py:118`, `bin/tests/test_retencao_copias.sh:255`.

5. **Trilha de baixa parcial.** Se a primeira baixa termina, a CLI grava `remove-item` imediatamente. Se a segunda levanta uma exceção que sai do produtor, o `finally` ainda grava `df antes` e `df depois`, desde que o segundo `df` e a escrita concluam. O agregado de `wt` não chega a `tot` nessa falha, e `resumo()` ignora a linha individual de sete campos. Assim, a baixa fica no TSV bruto e some do ESTADO. Se a escrita de `remove-item` falhar com `OSError` após o Git remover a cópia, o `except` ainda emite `FICA` e pode seguir. O selo novo verifica três substrings numa passada concluída, com `df=lambda: None`. O R vigente injeta a falha em `codex_ws`, antes de qualquer baixa `wt`. Falta a prova de uma baixa concluída, exceção antes da segunda, linha individual e dois valores distintos de `df`. É bloqueio da c2 porque o caminho de baixa e a perda de visibilidade são novos. `bin/retencao_disco.py:880`, `bin/retencao_disco.py:901`, `bin/retencao_disco.py:916`, `bin/retencao_disco.py:1022`, `bin/retencao_disco.py:1045`, `bin/retencao_disco.py:1094`, `bin/disco_estado.py:268`, `bin/tests/test_retencao_copias.sh:244`, `bin/tests/test_retencao_copias.sh:285`, `bin/tests/test_disco_estado.sh:594`.

6. **Teto e alcance das falhas.** `wt` ordena os registros, faz as guardas de caminho e marcadores primeiro e limita cada subprocesso pelo saldo, com tolerância de `0,1 s` no `subprocess.run`. A titularidade dos 120/300 s fica incompleta: a leitura integral das trilhas, a enumeração das projeções e o escritor do RELATO podem consumir o saldo sem checagem interna. Se o saldo global acaba antes de `wt`, a passada pula o produtor sem `adiada pelo teto`. Uma falha por PID com origem de montagem desconhecida também vira `FICA` para cada candidata que chega à mesma inspeção. O `except FileNotFoundError` novo em `historico` cala tanto ausência inicial quanto caminho quebrado ou sumido durante a prova. Ausência do marcador e FD de processo que fechou são casos distintos e esperados. Há ainda um desencontro de unidade na trilha: `sem_fechamento_lista` devolve `DD/MM HH:MM`, e a associação compara com `AAAA-MM-DD HH:MM` da projeção. Uma vaga aberta já atribuída a outra cópia pode assim conservar a vizinha da mesma obra. `bin/retencao_disco.py:514`, `bin/retencao_disco.py:539`, `bin/retencao_disco.py:569`, `bin/retencao_disco.py:621`, `bin/retencao_disco.py:688`, `bin/retencao_disco.py:771`, `bin/retencao_disco.py:1022`, `bin/codex_vagas_estado.py:49`, `bin/codex_pergunta.sh:396`, `app/core/esteira_vigia.py:850`.

7. **Entrega dos selos e mutantes.** O RED anexado cai em `WT_PROC` ausente na base, antes da asserção de regra. O relatório anexo traz o agrupamento dos mutantes e seus retornos, sem a prova pedida de um mutante isolado por caso. Um mutante que **sobrevive por inspeção** é mover `_wt_rescaldo()` para depois de `worktree remove`: o selo confere a ref só após o apply. Outro é retirar o teto de 60 nos dois lados: os cenários publicam até duas candidatas. A execução desses mutantes fica [nao verificado]. `bin/tests/test_retencao_copias.sh:96`, `bin/tests/test_retencao_copias.sh:128`, `bin/tests/test_retencao_copias.sh:228`, `bin/tests/test_retencao_copias.sh:281`, `bin/retencao_disco.py:790`, `bin/retencao_disco.py:848`, `bin/retencao_disco.py:879`.

## Guardas que fecham e leitores

- **Registro, idade, caminhos e 6b.** Diretório solto fica fora da enumeração. A cópia registrada ainda precisa resolver o mesmo topo, repositório comum, HEAD e branch. Nascimento ausente, zero ou com idade de até 72 h conserva a cópia. A raiz da execução, a árvore principal, o checkout da branch `main`, `wt-vigia-tmux-132928`, o caminho barrado pelo regex, o alias por symlink e a worktree que contém outra registrada têm guardas diretas. O caminho normal usa `worktree remove` sem `--force` e tenta `branch -d`. As três decisões de 6b estão em três linhas de comentário. A brecha de trilha legada está no bloqueio 2. `bin/retencao_disco.py:529`, `bin/retencao_disco.py:655`, `bin/retencao_disco.py:812`, `bin/retencao_disco.py:836`, `bin/retencao_disco.py:844`, `bin/retencao_disco.py:860`, `bin/retencao_disco.py:880`, `bin/retencao_disco.py:890`.

- **Topo e faixa do RELATO.** O `## Plano de retencao wt` fica no fim e é separador de seção para o hook. As linhas de plano ficam fora da janela e da faixa. `esteira_vigia` insere pelo índice do painel, `rc_sem_colher` consulta o recorte do hook e suas marcas exigem `- HH:MM`, e `disco_estado` insere pelo mesmo gerador. O cabeçalho também passa pelo filtro textual de afirmação de ato. Em `relato.sh`, a incompatibilidade é com a raspagem antes do push, descrita no bloqueio 4. `bin/retencao_disco.py:775`, `bin/hook_stop_fila1.py:540`, `bin/hook_stop_fila1.py:564`, `app/core/esteira_vigia.py:869`, `bin/rc_sem_colher.py:190`, `bin/rc_sem_colher.py:766`, `bin/disco_estado.py:413`, `bin/relato_afirma_com_prova.py:36`, `bin/relato.sh:228`.

- **Campos e unidades.** `_wt_bloco` escreve ID SHA-256 do corpo, soma em GiB com três casas, aviso sobre `/proc` e linhas com basename, bytes alocados de `du -sxB1` e SHA-256 da prova. `_wt_publicado` reconstrói o bloco e `produtor_wt` compara a tupla em bytes. A CLI escreve `epoch em segundos`, `wt`, `remove-item`, `1`, `bytes`, `basename`, `HEAD` no TSV. O selo lê a presença da linha. `resumo()` só consome cinco campos e entrega ao `disco_estado` o agregado em bytes. No `df`, o campo de contagem carrega o percentual e o outro carrega bytes usados. `_wt_rescaldo` escreve e relê `refs/rescaldo/<data local>/<basename>` com o SHA do HEAD. O selo consulta as refs depois da baixa. Consumidor operacional adicional da ref [nao verificado]. `bin/retencao_disco.py:758`, `bin/retencao_disco.py:782`, `bin/retencao_disco.py:803`, `bin/retencao_disco.py:869`, `bin/retencao_disco.py:884`, `bin/retencao_disco.py:942`, `bin/retencao_disco.py:1045`, `bin/retencao_disco.py:1094`, `bin/disco_estado.py:284`, `bin/disco_estado.py:381`, `bin/tests/test_retencao_copias.sh:283`.

- **Selo vigente, timer e carimbo.** F ainda mede os tetos dos produtores antigos com o relógio injetado e esgota a passada antes de `wt`. O produtor novo também recebe o saldo de `relogio`, e a idade continua usando `agora`. G ainda mede a trava da CLI e do alarme. R mantém as provas antigas e deixa a lacuna do bloqueio 5. O caminho normal mantém a ordem dos antigos, inclusive o cache Docker, e roda `wt` depois dos medidos se houver saldo. O timer de cinco minutos chama `relato.sh`, que aplica **antes** de publicar. Sem plano, a novidade é a consulta à fonte e o diagnóstico de `wt` no primeiro ciclo elegível, sem baixa `wt`. Essa passada ainda grava o carimbo de uma hora. Um plano empurrado depois pode esperar o restante da hora. O comando explícito de publicação ignora o carimbo e roda só `wt`. O selo novo fixa `CARIMBO_S=0`, então não prova essa espera. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:594`, `bin/retencao_disco.py:950`, `bin/retencao_disco.py:973`, `bin/retencao_disco.py:1007`, `bin/retencao_disco.py:1077`, `bin/tests/test_retencao_copias.sh:245`, `bin/hasner-relato.timer:5`, `bin/hasner-relato.service:15`, `bin/relato.sh:48`, `bin/relato.sh:262`.

## FILA

- **Diferença para o aval inteiro.** A c2 entrega a fatia de registradas, limpas e contidas na `main`. Cópias soltas, sujas, fora da `main` ou elegíveis só pela via de inatividade, e patches de arquivos sujos, ficam fora dessa fatia. `codex_ws` mantém a regra antiga e fotografa as worktrees antes das baixas, então uma cópia liberada por `wt` só pode entrar numa passada seguinte. Sessões e `/tmp/claude-*` continuam medidos, sem entrega da limpeza de sete dias nem da conferência dos quatro leitores. Docker mantém o prune de cache acima de 168 h e só conta volumes órfãos, sem lista por volume, tamanho ou baixa. Por esse caminho nenhum volume de prod, `sombra_db` ou `juliani_db_test` é apagado. O dry-run e o `df` do aval inteiro em produção, bem como o ganho efetivo, ficam [nao verificado]. `bin/retencao_disco.py:73`, `bin/retencao_disco.py:529`, `bin/retencao_disco.py:655`, `bin/retencao_disco.py:803`, `bin/retencao_disco.py:924`, `bin/retencao_disco.py:971`, `bin/retencao_disco.py:1007`.

- **Teto antigo.** A medição final mantém a consulta Docker com até 60 s próprios e o `df` tem até 30 s próprios. O teto global anterior já podia ser ultrapassado nessa cauda. A c2 acrescenta as lacunas de prazo do produtor e da publicação descritas no bloqueio 6. `bin/retencao_disco.py:924`, `bin/retencao_disco.py:1019`, `bin/retencao_disco.py:1024`, `bin/disco_estado.py:82`.

**Tamanho.** Os anexos registram 457 linhas novas no produtor e 312 no selo, excedentes de 107 e 62. Montagens efetivas e reconferência por cópia têm função. Saem sem perder veto a leitura integral de `chamadas.log` só para descartá-la antes de chamar seu leitor, desde que se preserve a validação do arquivo no mesmo caminho de leitura, e a checagem local de carimbo substituída pelo juiz `defeito_raias`, sob o saldo do produtor. O excedente por si só não bloqueia a entrega. `bin/retencao_disco.py:539`, `bin/retencao_disco.py:550`, `bin/retencao_disco.py:681`, `bin/rc_sem_colher.py:862`, `bin/tests/test_retencao_copias.sh:312`.

**Estado da volta.** O relato fornecido informa `ruff 0`, os casos a–d e as seções F/G/R em rodadas separadas. A bateria geral parou no `crontab -l` de `test_alarme_vigia_a_sessao.sh`. Segundo o estado fornecido, o mesmo selo falha na main dentro da jaula e passa no host. O verde da bateria completa no hash pedido, a execução dos selos seguintes naquela rodada e a certificação em produção ficam [nao verificado]. `bin/tests/test_retencao_copias.sh:308`, `bin/tests/test_disco_estado.sh:36`, `bin/tests/test_alarme_vigia_a_sessao.sh:31`.

## 12/12 15:13 · sessao dbbe3c8f0235 · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: devolver ao chat a atribuição aos avais anteriores e a redação da fórmula dos prazos | onde: app/config/orcamento_cron.py:48

### 1. Os três pontos anteriores e os dois descompassos

| Ponto | Resposta do aval de 15:10 |
|---|---|
| Espera da corrente | **Responde em parte.** Autoriza expressamente o prazo absoluto em todos os elos, inclusive folha e export. A atribuição aos avais anteriores e a expressão «duração orçada dele» precisam de correção. `cron_pousa_1212_1510.txt:1`, `app/docs/PROMPTS.md:3527,3560` (vivo), `app/config/orcamento_cron.py:40–50`. |
| Medidor | **Responde.** Exige antes do pouso as duas curas, saída de falha do ensaio e conferência do dia da semana. Na c22, o `echo` final ainda pode devolver `0` após gravar `FALHOU`, e o filtro ainda compara só hora e minuto. `cron_pousa_1212_1510.txt:1`, `bin/sombra.sh:526–539`, `app/config/crons.py:2448–2480`. |
| Placar | **Responde.** Manda curar a consulta por empresa nesta obra, como já encaminhado no PROXIMO. A c22 ainda procura `processar_cartorio/-` para o consumidor global, embora espere `2`, `3` e `4`. `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:30,35` (vivo), `app/config/crons.py:17,534,672`, `app/core/management/commands/pipeline_placar.py:40–53,128–132`. |
| L-083 | **Responde.** Manda alinhar a lei a **04:16**. A L-083 viva ainda diz **03:30**, a grade e a consulta já dizem **04:16**, e o reload agendado conserva a isenção do portão da sombra. `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:112` (vivo), `app/config/crons.py:356–361`, `app/docs/CRONS.md:39`, `bin/deploy.sh:132–149`. |
| `vigiar_retido_calado` | **Responde.** Manda documentá-lo em série. A consulta ainda diz «em paralelo pelo mesmo gatilho». O wrapper executa um elo por vez, e os 30 s desse vigia entram no prazo do elo seguinte. `cron_pousa_1212_1510.txt:1`, `app/docs/CRONS.md:61–62`, `app/config/crons.py:1801–1803,1857–1859`, `bin/encadeado.sh:54–68`, `app/config/orcamento_cron.py:47–50`, `app/config/crons_duracao.json:123`. |

### 2. Os dois bloqueios do literal

1. **Os avais anteriores não dão o alcance que a frase lhes atribui.** `POUSA-E-RESPONDE` item 4 diz «medidor orca por nome+empresa, teto 900 do selo 0627 fica». `CRON-TETO-DA-GRADE` (b) depois troca esse teto pela conta «disparo do gatilho + maior passo […] + duracao orcada da ultima empresa […] + folga». A extensão a **todos** os elos está expressa no aval de **15:10**. `app/docs/PROMPTS.md:3527,3560` (vivo), `cron_pousa_1212_1510.txt:1`.
2. **O prazo seguinte na c22 soma a duração do elo anterior.** A função emite o prazo do elo corrente e só depois soma a duração dele. O primeiro prazo é **07:28:27**. O segundo é **07:29:48**, somando os **81 s** de `apurar_furos_diarios`. Somar os **108 s** do próprio segundo elo daria **07:30:15**. Escrever «prazo anterior + duração orçada **do elo anterior**» fecha o literal com a c22 e com o contrato escrito. `cron_pousa_1212_1510.txt:1`, `app/config/crons.py:672`, `app/config/orcamento_cron.py:40–50`, `app/config/crons_duracao.json:10,24,67`, `app/chamados/tests/test_contract_crons.py:340–352`.

### 3. Fórmula e crons de dinheiro

**As curas cabem com a fórmula intacta.** A saída do ensaio e o dia da semana determinam quais amostras chegam ao cálculo. A conta continua sendo p95 da janela de sete dias × 1,5, arredondado, com piso de 30 s. O conserto do placar atua na consulta de dependência do A5. Uma mudança nas amostras pode mudar o orçamento e, por consequência, os prazos derivados. `bin/crons_duracao.py:31–36,69–101,115–124`, `app/config/crons.py:2448–2480`, `app/config/orcamento_cron.py:17–29,40–50`, `app/core/management/commands/pipeline_placar.py:112–139`.

Pela tabela antes/depois fornecida, os comandos de dinheiro conservam os argumentos de negócio, `--apply` onde já existia e os nomes dos carimbos esperados. A c22 muda horários e espaçamentos e troca o **quarto argumento do wrapper** por `prazo_epoch`; tecnicamente, muda quando a falta do mesmo carimbo impede a corrida. O detector na c22 é `--dias 2 --apply`. As curas pedidas cabem nesses limites. A base do diff e o crontab efetivamente instalado ficam [nao verificado]. `app/config/crons.py:448,649–657,672,757,1770–1772,1929–1931,1973–2001,2020–2040`, `app/core/management/commands/crons.py:41–48`, `bin/encadeado.sh:70–107`.

### 4. Quem recebe o código de saída da sombra

| Leitor | Efeito de devolver `1` quando o bloco grava `FALHOU` |
|---|---|
| Cron e envelope | A linha roda `--refazer && --bloco`. O `cron_run.sh` registra e propaga `1`, deixa de gravar o carimbo de conclusão dessa corrida e pode abrir pauta de TI. `2` é tratado como alarme de negócio e ainda carimbaria. `app/config/crons.py:386–388,2012–2019`, `bin/cron_run.sh:5–38`. |
| Deploy e portão da raia | Chamam `--conferir`, que já exige carimbo de hoje com `OK` e resposta do banco lateral. Um `FALHOU` já fecha esses portões. O reload agendado mantém seu ramo isento. `bin/sombra.sh:542–565`, `bin/deploy.sh:125–149`, `bin/trava.sh:40–53`. |
| Carimbo e selo | `.sombra_stamp` já recebe `FALHOU`, e a captura só é publicada com `OK`. O selo de captura lê o shell e cobra essa ordem. O carimbo de conclusão em `logs/fim` é o que deixa de ser emitido para essa corrida. `bin/sombra.sh:526–539`, `bin/tests/test_sombra_captura_teste.sh:46–50`, `bin/cron_run.sh:19–25`. |
| Medidor e A5 | O medidor rejeita o `1` e preserva a medida anterior se faltar outra amostra elegível. O A5 lê o mesmo JSONL, classifica a corrida como `ERRO` e sinaliza com `--alarme`. Registros históricos já gravados com `0` seguem com esse valor no JSONL. `bin/crons_duracao.py:35–36,92–124`, `bin/cron_run.sh:11–13`, `app/core/management/commands/pipeline_placar.py:63–83,112–134,149–165`. |

### 5. Rito e recertificação

A ordem cabe no PROXIMO e na L-107. O Code guarda o `crontab -l` antes do merge, faz **merge → commit → deploy** no mesmo ato e depois faz **`install --seco` → um dry do detector sem `--apply`, com a contagem no RELATO → `install` → `check` verde**. A L-083 também exige o smoke em produção registrado no RELATO. O detector retroativo de 27/11 a 10/12 fica só no BACKLOG. O pouso é próprio, depois de SELO-SO, DIETA e PETREA. Chegada da vez, contagem do dry e estado do host [nao verificado]. `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:19,27,35` (vivo), `app/docs/LEIS.md:112,133,135,149` (vivo), `bin/crons.sh:18–30`, `app/ponto/management/commands/detectar_par_relampago.py:214–228,274–278`.

A inteira verde registrada é da **c22**. A remontagem exige RED e mutantes das curas, **nova inteira verde, integral dos três selos e novo opus final com EFEITO e `APROVA-DIFF`** para o diff da árvore que pousa. O registro vivo também confirma que o prazo da marca CRON-15 foi prorrogado para **14/12 às 23:59**, com retirada no pouso da cura. `CLAUDE.md:22–25`, `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:21,27,29–30` (vivo), `app/docs/RELATO.md:3563,3581,3648` (vivo), `.claude/skills/codex-e-agentes/SKILL.md:28–34`.

### 6. Quem escreve a documentação

**L-083 é edição do texto da lei.** A sessão do Code registra em cópia o ajuste a 04:16 autorizado por Ronald. O selo de índice lê `LEIS.md` e `CORTES.json`; o gerador ali citado escreve `CORTES.md`. **`CRONS.md` é a consulta que o responsável pelo patch atualiza a partir da grade e da corrente.** O render escreve a representação do crontab, e o teste lê a consulta para cotejá-la com a grade. Gerador de `CRONS.md` e titular exclusivo da edição desse arquivo [nao verificado]. `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:1–6,112,149` (L-083 e L-126 no vivo), `bin/tests/test_leis_indice.sh:4–8,17–18`, `app/docs/CRONS.md:7–9`, `bin/crons.sh:18–30`, `app/core/tests/test_crons_na_documentacao.py:64–85`.

### 7–8. Fecho

Além dos dois bloqueios do literal, nenhuma outra divergência apareceu no recorte pertinente entre o aval, o PROXIMO e a lei viva. A condição para entregar o brief fechado fica pendente: o aval manda devolver a divergência ao chat antes de executar. `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:62,112,133,135,149` (vivo), `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:35` (vivo).

## 12/12 15:11 · sessao cf691c11258a · PERGUNTA-DUPLICATA-1110 · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda em juliani | onde: bin/sonda_leitura.sh:239

```python
import io
import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from time import monotonic
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context


class TetoDaSonda(BaseException):
    pass


def interromper(_sinal, _quadro):
    raise TetoDaSonda()


FALHOU = object()
cobertura = Counter(dict.fromkeys((
    "grupos_com_recorte_abertas_lido",
    "membros_em_abertas",
    "grupos_com_ao_menos_duas_abertas",
    "excedentes_em_abertas",
    "grupos_batida_carregados",
    "grupos_mistos_com_dia_e_ponte_processados",
    "sem_com_ponte_lida",
    "colabs_com_consulta_app",
), 0))
triagem = Counter()
excecoes = defaultdict(Counter)
excecoes_internas = defaultdict(Counter)
sem = {}
grupos_d8 = set()
grupos_com_par_aberto = set()
saida = {
    "status": "concluida",
    "etapa": "transacao",
    "teto_segundos": 900,
    "universo": {
        "horizonte_data_evento": None,
        "grupos": None,
        "membros": None,
        "excedentes": None,
        "grupos_batida": None,
    },
    "horizontes_empresariais_divergentes": None,
}


def contar_excecao_interna(_logger, _operacao, exc, **_contexto):
    tipo = type(exc).__name__ if exc is not None else "sem_tipo"
    excecoes_internas[saida["etapa"]][tipo] += 1


def ler(etapa, funcao, *args, **kwargs):
    saida["etapa"] = etapa
    try:
        with transaction.atomic():
            try:
                return funcao(*args, **kwargs)
            except TetoDaSonda:
                connection.close()
                raise
    except Exception as exc:
        excecoes[etapa][type(exc).__name__] += 1
        return FALHOU


def medir():
    from chamados.catalogo.motivos import FAMILIA_BATIDA
    from chamados.management.commands.backfill_decisoes_pergunta import (
        _grupos_fora,
        horizonte_por_empresa,
    )
    from chamados.models import PerguntaDisputa
    from chamados.services import fio
    from chamados.services.pergunta_no_app import consulta_do_app
    from chamados.services.vigia_fio import competencia_do_dia_entregue
    from ponto.janelas import janela_atual

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    universo = saida["universo"]
    universo["horizonte_data_evento"] = PerguntaDisputa.HORIZONTE_DO_FATO.isoformat()
    grupos = ler("grupos_de_colisao", fio.grupos_de_colisao)
    if grupos is FALHOU:
        return
    saida["etapa"] = "denominador"
    universo["grupos"] = len(grupos)
    universo["membros"] = sum(len(pks) for _, _, pks in grupos)
    universo["excedentes"] = sum(len(pks) - 1 for _, _, pks in grupos)
    universo["grupos_batida"] = sum(fam == FAMILIA_BATIDA for fam, _, _ in grupos)

    grupos_por_pk = defaultdict(set)
    for indice, (_, _, pks) in enumerate(grupos):
        for pk in pks:
            grupos_por_pk[pk].add(indice)

    def carregar(pks, batida):
        qs = PerguntaDisputa.objects.select_related("disputa")
        if batida:
            qs = qs.select_related("disputa__colaborador__empresa").prefetch_related("decisoes")
        por_pk = qs.in_bulk(pks)
        return [por_pk[pk] for pk in pks]

    por_colab = defaultdict(dict)
    for indice, (familia, _, pks) in enumerate(grupos):
        batida = familia == FAMILIA_BATIDA
        membros = ler("membros", carregar, pks, batida)
        if membros is FALHOU:
            continue
        abertas = sum(p.disputa.fechada_em is None for p in membros)
        cobertura["grupos_com_recorte_abertas_lido"] += 1
        cobertura["membros_em_abertas"] += abertas
        cobertura["grupos_com_ao_menos_duas_abertas"] += abertas > 1
        cobertura["excedentes_em_abertas"] += max(0, abertas - 1)
        if not batida:
            continue
        cobertura["grupos_batida_carregados"] += 1
        com = [p for p in membros if p.batida_origem_id is not None]
        candidatas = [p for p in membros if p.batida_origem_id is None]
        if not com or not candidatas:
            triagem["grupo_sem_par_com_sem"] += 1
            continue
        if len({p.batida_origem_id for p in com}) != 1:
            triagem["grupo_com_episodios_distintos"] += 1
            continue
        referencia = com[0]
        colab = referencia.disputa.colaborador
        if any(p.colaborador_id != colab.pk or p.disputa.colaborador_id != colab.pk for p in membros):
            triagem["grupo_com_dono_divergente"] += 1
            continue
        memo = {}
        dia = ler("dia_da_com", fio.dia_do_turno_da_linha, referencia, memo=memo)
        if dia is FALHOU or dia is None:
            triagem["grupo_sem_dia_confirmado"] += 1
            continue

        com_aberta = any(p.disputa.fechada_em is None for p in com)
        for p in candidatas:
            alcance = ler("ponte_da_sem", fio._dias_alcancados_sem_dia, [p], _viz=memo)
            if alcance is FALHOU:
                continue
            cobertura["sem_com_ponte_lida"] += 1
            if alcance != {dia}:
                chave = "sem_ponte_ambigua" if len(alcance) > 1 else "sem_ponte_positiva_para_o_turno"
                triagem[chave] += 1
                continue
            aberta = p.disputa.fechada_em is None
            grupos_d8.add(indice)
            if com_aberta and aberta:
                grupos_com_par_aberto.add(indice)
            if p.pk in sem:
                continue
            registro = {
                "pk": p.pk,
                "dia": dia,
                "colab": colab,
                "aberta": aberta,
                "dias_desde_turno": (hoje - dia).days,
                "dias_desde_abertura_disputa": (agora - p.disputa.aberta_em).days,
                "data_evento": p.data_evento,
            }
            sem[p.pk] = registro
            por_colab[colab.pk][p.pk] = registro
            merito = ler("merito_da_sem", fio.merito_perdedor, [p], referencia)
            if merito is not FALHOU:
                registro["merito"] = p.pk in merito
        cobertura["grupos_mistos_com_dia_e_ponte_processados"] += 1

    def pks_pendentes(colab):
        return {p.pk for p in consulta_do_app(colab, agora=agora)["pendentes"]}

    memo_exportacao = {}
    for registros in por_colab.values():
        colab = next(iter(registros.values()))["colab"]
        pendentes = ler("consulta_do_app", pks_pendentes, colab)
        if pendentes is not FALHOU:
            cobertura["colabs_com_consulta_app"] += 1
            for pk, r in registros.items():
                r["pendente"] = pk in pendentes
        for r in registros.values():
            janela = ler("janela_do_turno", janela_atual, r["dia"], colab.empresa)
            if janela is not FALHOU:
                r["competencia"] = janela[1].isoformat()[:7]
            for campo, dia_comp in (
                ("exportada_turno", r["dia"]),
                ("exportada_data_evento", r["data_evento"]),
            ):
                exportada = ler(
                    campo, competencia_do_dia_entregue, dia_comp, colab.empresa,
                    memo=memo_exportacao,
                )
                if exportada is not FALHOU:
                    r[campo] = exportada

    horizontes = ler("horizonte_por_empresa", horizonte_por_empresa)
    if horizontes is not FALHOU:
        saida["horizontes_empresariais_divergentes"] = sum(diverge for _, _, _, diverge in horizontes)

    def no_horizonte(pks):
        return set(PerguntaDisputa.objects.filter(pk__in=pks).filter(fio.q_do_horizonte())
                   .values_list("pk", flat=True))

    def vetos(pks, empresa):
        falta = list(pks)
        vistos = set(pks)
        indices = set()
        while falta:
            for indice in grupos_por_pk[falta.pop()] - indices:
                indices.add(indice)
                novos = set(grupos[indice][2]) - vistos
                vistos.update(novos)
                falta.extend(novos)
        return _grupos_fora(
            [set(grupos[i][2]) for i in sorted(indices)],
            lambda dias: fio.veto_de_competencia(empresa, dias or [None], memo_exportacao),
        )

    for registros in por_colab.values():
        empresa = next(iter(registros.values()))["colab"].empresa
        horizonte = ler("horizonte_das_sem", no_horizonte, list(registros))
        if horizonte is not FALHOU:
            for pk, r in registros.items():
                r["no_horizonte"] = pk in horizonte
        veto = ler("veto_dos_grupos", vetos, registros, empresa)
        if veto is not FALHOU:
            exportados, _, sem_competencia = veto
            sem_competencia = set(sem_competencia)
            for pk, r in registros.items():
                r["veto_grupo"] = (
                    "exportado" if pk in exportados else
                    "indeterminado" if pk in sem_competencia else "livre"
                )
    saida["etapa"] = "fim"


def perfil(registros):
    numeros = {
        "sem": len(registros),
        "colabs": len({r["colab"].pk for r in registros}),
        "dias_turno": len({r["dia"] for r in registros}),
        "pares_colab_dia": len({(r["colab"].pk, r["dia"]) for r in registros}),
        "no_horizonte_e_grupo_livre": sum(
            r.get("no_horizonte") is True and r.get("veto_grupo") == "livre" for r in registros
        ),
    }
    for campo in ("pendente", "merito", "exportada_turno", "exportada_data_evento", "no_horizonte"):
        numeros[campo] = sum(r.get(campo) is True for r in registros)
        numeros[campo + "_indeterminado"] = sum(r.get(campo) is None for r in registros)
    numeros["veto_grupo"] = Counter(r.get("veto_grupo", "nao_medido") for r in registros)
    return numeros


def distribuir(registros, chave):
    grupos = defaultdict(list)
    for registro in registros:
        grupos[chave(registro)].append(registro)
    return {rotulo: perfil(linhas) for rotulo, linhas in grupos.items()}


inicio = monotonic()
sinal_anterior = signal.signal(signal.SIGALRM, interromper)
nivel_anterior = logging.root.manager.disable
signal.setitimer(signal.ITIMER_REAL, 885)
try:
    logging.disable(logging.CRITICAL)
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        from core import observ

        with patch.object(observ, "registrar_engolido", contar_excecao_interna):
            with schema_context("juliani"), transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '890s'")
                medir()
except TetoDaSonda:
    saida["status"] = "teto"
    excecoes[saida["etapa"]]["TetoDaSonda"] += 1
except Exception as exc:
    saida["status"] = "falha"
    excecoes[saida["etapa"]][type(exc).__name__] += 1
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, sinal_anterior)
    logging.disable(nivel_anterior)

if saida["status"] == "concluida" and (excecoes or excecoes_internas or triagem["grupo_com_dono_divergente"]):
    saida["status"] = "concluida_com_falhas"

registros = list(sem.values())
saida["cobertura"] = dict(cobertura)
saida["triagem"] = dict(triagem)
saida["excecoes"] = dict(excecoes)
saida["excecoes_internas"] = dict(excecoes_internas)
saida["d8"] = {
    "grupos_provados": len(grupos_d8),
    "grupos_com_par_aberto": len(grupos_com_par_aberto),
    "total": perfil(registros),
    "sem_em_disputa_aberta": perfil([r for r in registros if r["aberta"]]),
    "por_empresa": distribuir(registros, lambda r: str(r["colab"].empresa_id)),
    "por_competencia": distribuir(registros, lambda r: r.get("competencia", "indeterminada")),
    "dias_desde_turno": Counter(str(r["dias_desde_turno"]) for r in registros),
    "dias_desde_abertura_disputa": Counter(str(r["dias_desde_abertura_disputa"]) for r in registros),
    "exemplos": [{"pk": pk, "dia": sem[pk]["dia"].isoformat()} for pk in sorted(sem)[:15]],
}
saida["segundos"] = round(monotonic() - inicio, 2)
print(json.dumps(saida, ensure_ascii=False, sort_keys=True), flush=True)
```

- `universo` é o denominador do agrupador, com membros e Σ(n−1). `cobertura` repete a conta entre membros de disputas abertas após o fecho. `app/chamados/services/fio.py:2447`, `app/chamados/services/fio.py:2503`, `app/chamados/models.py:1931`
- `d8` conta grupos com uma origem distinta e SEM com ponte positiva para o turno da COM. Os perfis contam PKs SEM, colabs, dias e pares colab-dia distintos. `grupos_com_par_aberto` exige COM e SEM abertas. `app/chamados/services/fio.py:2156`, `app/chamados/services/fio.py:2205`, `app/chamados/models.py:1931`
- `pendente` cruza as SEM com a lista que alimenta o badge. `merito` conta as SEM que o juiz sinaliza diante da COM. O delta após a cura e o efeito do mérito após retratação ficam [nao verificado]. `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:134`, `app/chamados/services/fio.py:1567`
- `por_competencia` usa a janela da empresa pelo dia do turno. `exportada_turno` e `exportada_data_evento` contam SEM com exportação vigente pelas respectivas datas. Valor errado exportado fica [nao verificado]. `app/ponto/janelas.py:72`, `app/chamados/services/vigia_fio.py:839`, `app/folha/export.py:693`
- `no_horizonte_e_grupo_livre` estima o recorte de horizonte e competência para os grupos de colisão. O resultado da porta de escrita fica [nao verificado]. `app/chamados/services/fio.py:1914`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:275`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:389`
- As idades partem do turno e da abertura da disputa. A idade da pergunta fica [nao verificado]. `app/chamados/services/fio.py:2131`, `app/chamados/models.py:1930`, `app/docs/BACKLOG.md:1846`
- `status`, `etapa`, `cobertura` e os indeterminados delimitam a parte medida. Se o agrupador for interrompido antes de devolver a lista, o denominador sai `null`. Falhas internas registradas entram por tipo, com a resposta alternativa do app preservada. `app/chamados/services/fio.py:2517`, `app/chamados/juizes.py:1693`, `app/chamados/juizes.py:1706`, `app/core/observ.py:73`
- O caminho do app lê C6, e `em_lote=True` só alimenta a leitura da tranca. O launcher prepara a role e grava sua própria trilha fora da sonda. `app/chamados/services/pergunta_no_app.py:65`, `app/chamados/juizes.py:1144`, `bin/sonda_leitura.sh:140`, `bin/sonda_leitura.sh:249`
- Sintaxe e agregação conferidas em memória com retornos simulados. Execução, duração e contagens em produção [nao verificado].

## 12/12 15:10 · sessao e2b881d423fe · [nome]-NA-IMPRESSAO · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda no shell da sombra | onde: bin/sombra.sh:621

```python
import io
import json
import logging
import signal
import sys
from collections import Counter, defaultdict, namedtuple
from contextlib import redirect_stderr, redirect_stdout
from copy import deepcopy
from functools import cache
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.db.models import Count
from django.utils import timezone
from django_tenants.utils import schema_context


EMPRESAS = (2, 3, 4)  # app/config/crons.py:17
PISO = "2026-11"  # app/docs/BACKLOG.md:2868
TETO = 900
inicio = monotonic()
prazo = inicio + TETO - 5  # Reserva para fechar a transação e emitir o JSON.
Linha = namedtuple("Linha", "empresa colab dia competencia exportada")

grupos = {chave: [] for chave in (
    "universo", "lote_ordinario_concluido", "ordinaria_alcanca",
    "ordinaria_alcanca_com_d1_no_horizonte", "pulo_por_igualdade_no_horizonte",
    "pulo_por_igualdade_com_d1", "excluidos_com_fato_novo",
    "denominador_da_comparacao", "comparacao_concluida",
    "residuo", "residuo_ata", "residuo_ata_e_veredito",
    "residuo_so_veredito", "delta_d1_fora_de_aberta",
    "d1_barrado_pela_guarda_de_entrega",
)}
falhas = defaultdict(Counter)
pares_sem_conclusao = defaultdict(Counter)
exemplos = []
saida = {
    "empresas": EMPRESAS,
    "piso_competencia": PISO,
    "teto_segundos": TETO,
    "denominador_universo": None,
    "censo_concluido": False,
    "teto_atingido": False,
    "interrompida": False,
}


class TetoAtingido(BaseException):
    pass


class ForaDaSombra(Exception):
    pass


class ObservacaoInconsistente(Exception):
    pass


def parar_no_teto(*_):
    raise TetoAtingido()


def conferir_prazo():
    if monotonic() >= prazo:
        parar_no_teto()


def limitar_sql(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE SAVEPOINT ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    conferir_prazo()
    ms = max(1, int((prazo - monotonic()) * 1000))
    execute(f"SET LOCAL statement_timeout = {ms}", None, False, context)
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        causa = exc.__cause__
        estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        if estado == "57014" and monotonic() >= prazo - 0.05:
            parar_no_teto()
        raise


def falhou(etapa, exc, pares):
    tipo = type(exc).__name__
    falhas[etapa][tipo] += 1
    pares_sem_conclusao[etapa][tipo] += pares


def perfil(linhas):
    def contar(registros):
        exportados = [r for r in registros if r.exportada is True]
        return {
            "colabs": len({r.colab for r in registros}),
            "pares": len(registros),
            "colabs_exportados": len({r.colab for r in exportados}),
            "pares_exportados": len(exportados),
            "pares_exportacao_indeterminada": sum(r.exportada is None for r in registros),
        }

    por_empresa = defaultdict(list)
    por_competencia = defaultdict(list)
    for r in linhas:
        por_empresa[str(r.empresa)].append(r)
        por_competencia[r.competencia].append(r)
    return {
        "total": contar(linhas),
        "por_empresa": {k: contar(v) for k, v in por_empresa.items()},
        "por_competencia": {k: contar(v) for k, v in por_competencia.items()},
    }


def medir(agora):
    from colaboradores.models import Colaborador, Empresa
    from escala import utils as eu
    from escala.models import CelulaDia
    from folha.export import competencia_entregue, competencia_fechada_para_celula
    from ponto import turnos
    from ponto.janelas import janela_atual
    from ponto.services import cartorio

    hoje = agora.date()
    corpo = cartorio._julgar_colab_corpo.__code__
    casamento_real = eu._match_marcos
    protecao_real = eu._protegida_da_guarda
    grade_real = eu.montar_grade_prevista_periodo
    papel = eu._alinhar_por_papel.__code__
    construtores = {
        eu.montar_grade_prevista.__code__: 818,
        eu.montar_grade_prevista_periodo_por_turno.__code__: 1849,
    }
    afastado_real = turnos.afastado_hoje

    def afastado_no_relogio(colab, dia=None, *, para):
        return afastado_real(colab, dia=hoje if dia is None else dia, para=para)

    def passada(colab, cels, *, forcar=False, suspender=None):
        suspender = suspender or {}
        protegidos, suspensos = defaultdict(set), defaultdict(set)
        igualdades, guarda_entrega, propostas = {}, set(), {}
        contexto = []
        grade_do_ato = False

        def grade(colab, batidas, dias=10, ref=None, tol_min=90, *, agora, carga=None):
            nonlocal grade_do_ato
            anterior = grade_do_ato
            origem = sys._getframe(1)
            grade_do_ato = origem.f_code is corpo and origem.f_lineno == 1370
            try:
                return grade_real(colab, batidas, dias=dias, ref=ref, tol_min=tol_min,
                                  agora=agora, carga=carga)
            finally:
                grade_do_ato = anterior

        def casar(abs_marcos, locs, consumed, tol_min, turno=None, derivar=True, tipos_orfas=None):
            origem = sys._getframe(1)
            args = (abs_marcos, locs, consumed, tol_min, turno, derivar, tipos_orfas)
            if not grade_do_ato or construtores.get(origem.f_code) != origem.f_lineno:
                return casamento_real(*args)
            dia = origem.f_locals["d"]
            eventos = set()
            contexto.append((dia, eventos))
            try:
                celulas, orfas = casamento_real(*args)
            finally:
                contexto.pop()
            for evento in eventos:
                indice, batida, _, _ = evento
                ocupante = orfas.ocupantes.get(indice)
                if ocupante is not None and ocupante[0] == batida:
                    protegidos[dia].add(evento)
            return celulas, orfas

        def proteger(batida, marco, dona):
            resposta = protecao_real(batida, marco, dona)
            if not resposta or not contexto:
                return resposta
            origem = sys._getframe(1)
            if origem.f_code is papel:
                indice = origem.f_locals["_im"]
            elif origem.f_code is casamento_real.__code__:
                indice = origem.f_locals["_ii"]
            else:
                return resposta
            dia, eventos = contexto[-1]
            evento = (indice, batida, marco, dona)
            if evento in suspender.get(dia, ()):
                suspensos[dia].add(evento)
                return False
            eventos.add(evento)
            return resposta

        def observar_linha(frame, evento, _):
            if evento != "line":
                return observar_linha
            linha = frame.f_lineno
            if linha in (1654, 1658, 1750, 1789):
                estado = frame.f_locals
                dia = estado["data"]
                if linha == 1654:
                    guarda_entrega.add(dia)
                elif linha in (1658, 1750):
                    if estado["imp"] != estado["cel"].impressao:
                        raise ObservacaoInconsistente()
                    igualdades[dia] = estado["imp"]
                else:
                    propostas[dia] = (
                        deepcopy(cartorio.ata_deste_julgamento(colab.pk, dia)),
                        estado["_par_da_lavra"], estado["imp"],
                    )
            return observar_linha

        def observar_chamada(frame, evento, _):
            if evento == "call" and frame.f_code is corpo:
                return observar_linha
            return None

        out = cartorio.contadores()
        trace_anterior = sys.gettrace()
        with patch.object(eu, "_match_marcos", casar), \
                patch.object(eu, "_protegida_da_guarda", proteger), \
                patch.object(eu, "montar_grade_prevista_periodo", grade), \
                patch.object(turnos, "afastado_hoje", afastado_no_relogio):
            sys.settrace(observar_chamada)
            try:
                # A emissão e a lavra ficam sob apply_: cartorio.py:1489,2094,2149,2177.
                cartorio.julgar_colab(
                    colab, cels, hoje=hoje, agora=agora, apply_=False,
                    emissor=None, out=out, forcar=forcar, reler_lote=True,
                )
            finally:
                sys.settrace(trace_anterior)

        if set(propostas) != set(out.get("cods") or {}) or propostas.keys() & igualdades.keys():
            raise ObservacaoInconsistente()
        return propostas, igualdades, protegidos, suspensos, guarda_entrega

    def ata_json(ata):
        return json.loads(json.dumps(ata or {}))

    def delta_d1(gravada, atual, controle):
        # Compara a mesma chave nas três atas do ato. Chaves só da ata
        # persistida podem pertencer a outra operação (portas/celula.py:1233).
        ausente = object()
        return any(
            atual.get(k, ausente) != gravada.get(k, ausente)
            and atual.get(k, ausente) != controle.get(k, ausente)
            for k in atual.keys() | controle.keys()
        )

    universo = CelulaDia.objects.filter(colaborador__empresa_id__in=EMPRESAS, data__lt=hoje)
    saida["denominador_universo"] = universo.aggregate(
        pares=Count("pk"), colabs=Count("colaborador_id", distinct=True),
    )
    empresas = Empresa.objects.in_bulk(EMPRESAS)

    @cache
    def competencia(empresa, dia):
        return janela_atual(dia, empresas[empresa])[1]

    @cache
    def exportada(empresa, mes, ano):
        try:
            with transaction.atomic():
                return competencia_entregue(empresa, mes, ano), None
        except Exception as exc:
            falhou("consulta_exportacao", exc, 0)
            return None, type(exc).__name__

    lotes = defaultdict(dict)
    for empresa, cid, dia in universo.order_by(
            "colaborador__empresa_id", "colaborador_id", "data").values_list(
                "colaborador__empresa_id", "colaborador_id", "data"):
        conferir_prazo()
        fim = competencia(empresa, dia)
        entregue, erro = exportada(empresa, fim.month, fim.year)
        if erro is not None:
            pares_sem_conclusao["consulta_exportacao"][erro] += 1
        r = Linha(empresa, cid, dia, fim.strftime("%Y-%m"), entregue)
        grupos["universo"].append(r)
        lotes[cid][dia] = r
    saida["censo_concluido"] = True

    for cid, registros in lotes.items():
        conferir_prazo()
        try:
            with transaction.atomic():
                colab = Colaborador.objects.select_related("empresa").get(pk=cid)
                cels = list(CelulaDia.objects.filter(
                    colaborador=colab, data__lt=hoje).order_by("data"))
                if {cel.data for cel in cels} != registros.keys():
                    raise ObservacaoInconsistente()
                ordinaria, iguais, d1, _, guarda = passada(colab, cels)
        except Exception as exc:
            falhou("ordinaria", exc, len(registros))
            continue
        grupos["lote_ordinario_concluido"].extend(registros.values())
        candidatos = {}
        fechadas = {}

        for cel in cels:
            conferir_prazo()
            dia = cel.data
            r = registros[dia]
            no_horizonte = r.competencia >= PISO
            if dia in ordinaria:
                grupos["ordinaria_alcanca"].append(r)
                if no_horizonte and d1.get(dia):
                    grupos["ordinaria_alcanca_com_d1_no_horizonte"].append(r)
            if not no_horizonte:
                continue
            if dia in guarda and d1.get(dia):
                grupos["d1_barrado_pela_guarda_de_entrega"].append(r)
            if dia not in iguais:
                continue
            grupos["pulo_por_igualdade_no_horizonte"].append(r)
            if not d1.get(dia) or not cel.julgada_em or cel.veredito == "nunca_bateu":
                continue
            grupos["pulo_por_igualdade_com_d1"].append(r)
            try:
                with transaction.atomic():
                    if cartorio.houve_fato_novo(cid, dia, cel.julgada_em, ate=agora):
                        grupos["excluidos_com_fato_novo"].append(r)
                        continue
                    if r.exportada is None:
                        continue  # Já contabilizado em consulta_exportacao.
                    fim = competencia(r.empresa, dia)
                    chave = (fim.month, fim.year)
                    if chave not in fechadas:
                        fechada = r.exportada or competencia_fechada_para_celula(
                            r.empresa, *chave, colaborador_id=cid)
                        fechadas[chave] = fechada
            except Exception as exc:
                falhou("elegibilidade", exc, 1)
                continue
            candidatos[dia] = (cel, r, fechadas[chave])
            grupos["denominador_da_comparacao"].append(r)

        if not candidatos:
            continue
        try:
            with transaction.atomic():
                atuais, _, _, _, _ = passada(colab, cels, forcar=True)
        except Exception as exc:
            falhou("proposta_forcada", exc, len(candidatos))
            continue

        diferencas = {}
        for dia, (cel, r, fechada) in candidatos.items():
            conferir_prazo()
            try:
                ata, par, impressao = atuais[dia]
                if impressao != iguais[dia] or ata is None:
                    raise ObservacaoInconsistente()
                atual = ata_json(ata)
                gravada = cel.ata or {}
                if not delta_d1(gravada, atual, gravada) and par[0] == cel.veredito:
                    grupos["comparacao_concluida"].append(r)
                    continue
                diferencas[dia] = (cel, r, fechada, gravada, atual, par[0])
            except Exception as exc:
                falhou("comparacao_com_gravado", exc, 1)

        if not diferencas:
            continue
        try:
            with transaction.atomic():
                controles, _, _, suspensos, _ = passada(
                    colab, cels, forcar=True,
                    suspender={dia: d1[dia] for dia in diferencas},
                )
        except Exception as exc:
            falhou("controle_d1", exc, len(diferencas))
            continue

        for dia, (cel, r, fechada, gravada, atual, veredito) in diferencas.items():
            conferir_prazo()
            try:
                ata_sem, par_sem, _ = controles[dia]
                if not suspensos.get(dia) or ata_sem is None:
                    raise ObservacaoInconsistente()
                mudou_ata = delta_d1(gravada, atual, ata_json(ata_sem))
                mudou_veredito = veredito != cel.veredito and veredito != par_sem[0]
            except Exception as exc:
                falhou("comparacao_com_controle", exc, 1)
                continue
            grupos["comparacao_concluida"].append(r)
            if not (mudou_ata or mudou_veredito):
                continue
            if fechada:
                grupos["delta_d1_fora_de_aberta"].append(r)
                continue
            grupos["residuo"].append(r)
            if mudou_ata:
                grupos["residuo_ata"].append(r)
                if mudou_veredito:
                    grupos["residuo_ata_e_veredito"].append(r)
            else:
                grupos["residuo_so_veredito"].append(r)
            if len(exemplos) < 15:
                exemplos.append({"pk": cel.pk, "dia": dia.isoformat()})


log_anterior = logging.root.manager.disable
alarme_anterior = signal.signal(signal.SIGALRM, parar_no_teto)
try:
    signal.setitimer(signal.ITIMER_REAL, max(0.001, prazo - monotonic()))
    logging.disable(logging.CRITICAL)
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        if (settings.SETTINGS_MODULE != "config.settings.sombra"
                or connection.settings_dict["NAME"] != "sombra"
                or connection.settings_dict["HOST"] != "sombra_db"):
            raise ForaDaSombra()
        instante = timezone.now()
        agora = timezone.localtime(instante)
        saida["agora"] = agora.isoformat()
        with schema_context("juliani"), transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            with connection.execute_wrapper(limitar_sql), patch.object(timezone, "now", lambda: instante):
                with connection.cursor() as cursor:
                    cursor.execute("SELECT current_database(), current_schema()")
                    if cursor.fetchone() != ("sombra", "juliani"):
                        raise ForaDaSombra()
                medir(agora)
except TetoAtingido:
    saida["teto_atingido"] = True
    saida["interrompida"] = True
except Exception as exc:
    falhou("sonda", exc, 0)
    saida["interrompida"] = True
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, alarme_anterior)
    logging.disable(log_anterior)

saida["segundos"] = round(monotonic() - inicio, 3)
saida["grupos"] = {nome: perfil(linhas) for nome, linhas in grupos.items()}
saida["excecoes_por_tipo"] = dict(falhas)
saida["pares_sem_conclusao_por_tipo"] = dict(pares_sem_conclusao)
saida["exemplos"] = exemplos
print(json.dumps(saida, ensure_ascii=False, sort_keys=True))
```

- `denominador_universo` cobre todas as células passadas das empresas 2, 3 e 4. `lote_ordinario_concluido` e `comparacao_concluida` mostram a cobertura de cada etapa, inclusive com teto ou falhas. Cada grupo conta colaboradores distintos e pares por empresa e competência. [app/config/crons.py:17] [app/ponto/management/commands/processar_cartorio.py:46] [app/escala/models.py:1847] [app/ponto/janelas.py:72]
- `ordinaria_alcanca` conta os dias que chegam à proposta no ramo normal. `pulo_por_igualdade_com_d1` exige um dos dois pulos por igualdade e um par preservado no casamento efetivo, observado no dia do turno. [app/ponto/services/cartorio.py:1656] [app/ponto/services/cartorio.py:1743] [app/ponto/services/cartorio.py:1788] [app/escala/utils.py:818] [app/escala/utils.py:1798] [app/escala/utils.py:1849]
- `residuo` exige competência aberta, ausência de fato novo e diferença na mesma chave da ata ou no veredito, tanto diante do gravado quanto diante do controle em memória com aquele D1 suspenso. `residuo_ata_e_veredito` é a interseção. `residuo_so_veredito` completa o total com `residuo_ata`. [app/ponto/services/cartorio.py:383] [app/ponto/services/cartorio.py:1689] [app/ponto/services/cartorio.py:1788] [app/escala/utils.py:603] [app/escala/utils.py:686]
- `pares_exportados` usa a exportação vigente. `delta_d1_fora_de_aberta` conta diferenças observáveis em competências excluídas do resíduo, inclusive por holerite publicado. A guarda de entrega também pode barrar a proposta. Impacto no TXT ou no dinheiro exportado [nao verificado]. [app/folha/export.py:693] [app/folha/export.py:702] [app/ponto/services/cartorio.py:1651] [app/folha/export.py:736] [nao verificado]
- `apply_=False` mantém emissão, carimbo e lavra atrás das guardas do serviço. A ata comparada é a proposta em memória. A lavra pode acrescentar metadados depois, e o veredito usado vem da própria porta. [app/ponto/services/cartorio.py:1489] [app/ponto/services/cartorio.py:2094] [app/ponto/services/cartorio.py:2149] [app/ponto/services/cartorio.py:2177] [app/ponto/portas/celula.py:1139] [app/ponto/portas/celula.py:1233]
- Use o shell com `config.settings.sombra`. Nesta cópia, `--rodar` lê uma métrica em produção e grava logs antes ou durante a execução da sonda. Execução, contagens e vínculo da cópia com o hash informado [nao verificado]. [app/config/settings/sombra.py:4

[truncado em 20000 de 20042 caracteres]

## 12/12 15:09 · sessao 7c69721fb3ed · NASCE-EM-ENTREGUE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda via bin/sonda_leitura.sh | onde: app/chamados/services/disputa_emissao.py:1175–1196

```python
import io
import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, timedelta
from time import monotonic
from unittest.mock import patch

from django.core.exceptions import ObjectDoesNotExist
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.modulos import data_do_chamado
from chamados.catalogo.motor import VIVOS
from chamados.data_evento import data_evento_do_contexto
from chamados.juizes import celula_do_dia_agora, dia_sem_trabalho, resolvedora_valida
from chamados.models import ChamadoColaborador, PerguntaDisputa
from chamados.services import disputa_emissao as repasse
from chamados.services.declaracao_texto import _MOTIVO_POR_MARCO, instancia_do_motivo
from chamados.services.fabrica_da_celula import (
    dia_nunca_bateu_sem_adesao,
    limbo_vai_a_pauta,
    motivos_a_perguntar,
    motivos_sem_pauta_do_limbo,
    vencidos_no_instante,
)
from chamados.services.fio import universo_do_fato
from chamados.services.materializacao import _achar_batida_origem, _coberto_por_ausencia
from chamados.services.vigia_fio import competencia_do_dia_entregue
from escala.servico_jornada import classificar_falta
from ponto.janelas import janela_atual
from ponto.marcos import marco_sem_par_do_chamado
from ponto.turnos import dia_do_turno_da_batida, dia_do_turno_da_celula


class Teto(BaseException):
    pass


def interromper(_sinal, _frame):
    raise Teto()


def tipo_excecao(exc):
    return type(exc.__cause__ or exc).__name__


def alvos(ch, marcas, falhas):
    colab = ch.colaborador
    ctx = ch.contexto_json or {}
    por_ata = repasse.cobra_marcos_da_ata(ch)

    # Passagem de complemento anterior ao filtro. disputa_emissao.py:1085–1126
    if not por_ata:
        viva = (PerguntaDisputa.objects
                .filter(chamado_destino=ch, materializada_em__isnull=True)
                .select_related("disputa").first())
        if viva is not None:
            dia = data_evento_do_contexto(ctx)
            if dia is None and not viva.conversa:
                dia = viva.data_evento
            yield dia, viva.disputa, "complemento", None
            return

    disputa = repasse.colaborador_em_disputa(colab)
    # Entradas de cada ramo. disputa_emissao.py:1173–1298
    if ch.categoria == "intervalo_ausente":
        encontrou_dia = False
        for marco in ctx.get("marcos_faltantes") or ():
            if not isinstance(marco, dict):
                continue
            try:
                dia = date.fromisoformat(marco.get("data"))
            except (TypeError, ValueError) as exc:
                falhas.add(tipo_excecao(exc))
                marcas.add("sem_dia")
                continue
            encontrou_dia = True
            chave = ("int_ida", "S") if marco.get("tipo") == "S" else ("int_volta", "E")
            yield dia, disputa, "intervalo", _MOTIVO_POR_MARCO[chave]
        if not encontrou_dia:
            marcas.add("sem_dia")
    elif por_ata:
        bruto = data_do_chamado(ch.modulo_origem, ctx)
        dia = date.fromisoformat(str(bruto)[:10])
        yield dia, disputa, "ata", None
    else:
        batida = _achar_batida_origem(ch)
        if batida is not None:
            yield dia_do_turno_da_batida(colab, batida), disputa, "batida_origem", None
        else:
            yield data_evento_do_contexto(ctx), disputa, "fallback", None


def avaliar(ch, inicio, hoje, agora, memo, marcas, falhas):
    colab = ch.colaborador
    if marco_sem_par_do_chamado(ch):
        marcas.add("batida_sem_par")
        return {}
    if not repasse.chamado_orfao_e_regularizavel(ch):
        marcas.add("fora_do_repasse")
        return {}
    if repasse.dia_na_lista_do_admin(colab, ch):
        marcas.add("lista_admin")
        return {}

    resultado = {}
    for dia, disputa, ramo, motivo_direto in alvos(ch, marcas, falhas):
        if dia is None:
            marcas.add("sem_dia")
            continue
        if not inicio <= dia <= hoje:
            marcas.add("dia_fora_da_janela")
            continue
        marcas.add("na_janela")
        cel = celula_do_dia_agora(colab, dia)
        if cel is None:
            marcas.add("sem_celula")
        try:
            empresa = colab.empresa if colab.empresa_id is not None else None
        except ObjectDoesNotExist as exc:
            falhas.add(tipo_excecao(exc))
            empresa = None
        if empresa is None:
            marcas.add("sem_empresa")
        if cel is None or empresa is None:
            continue

        cel.colaborador = colab  # Reusa a instância já lida, em memória.
        if dia_nunca_bateu_sem_adesao(cel):
            marcas.add("sem_adesao")
            continue
        if _coberto_por_ausencia(colab, dia):
            marcas.add("coberto_por_ausencia")
            continue

        # Destino CADASTRO e motivos devidos. fabrica_da_celula.py:92–157,199–207
        vencidos = vencidos_no_instante(colab, cel, hoje, agora)
        if (vencidos is None and dia < hoje and colab.situacao == "ativo"
                and not dia_sem_trabalho(cel)):
            marcas.add("cadastro")
            continue
        devidos = set(motivos_a_perguntar(cel, hoje, agora, vencidos=vencidos))
        if not devidos:
            marcas.add("sem_motivo_devido")
            continue

        if ramo in ("batida_origem", "fallback"):
            if ramo == "fallback" and not repasse._tem_base(colab, dia):
                marcas.add("sem_base")
                continue
            _, motivo_direto, _ = classificar_falta(colab, dia, agora=agora)
            if motivo_direto is None:
                marcas.add("classificador_sem_motivo")
                continue

        motivos = {motivo_direto} if motivo_direto is not None else set()
        if ramo != "intervalo":
            pode, faltantes = repasse._ata_do_dia(colab, dia)
            if not pode:
                marcas.add("sem_ata")
                continue
            motivos.update(
                _MOTIVO_POR_MARCO.get((posicao, tipo))
                for dia_marco, posicao, tipo, _hora in (faltantes or ())
                if dia_marco == dia
            )

        # Os quatro motivos nominais são da família MARCO.
        # catalogo/motivos.py:34–49, services/fio.py:2156–2165
        dia_turno = dia_do_turno_da_celula(dia)
        dono_id = disputa.colaborador_id if disputa is not None else colab.pk
        for motivo in sorted(motivos & devidos):
            if disputa is not None and repasse._ja_perguntou(disputa, motivo, dia_turno):
                marcas.add("ja_perguntou")
                continue
            linha = PerguntaDisputa(
                colaborador_id=dono_id, conversa=False, motivo=motivo,
                instancia_marco=instancia_do_motivo(motivo),
            )
            valida, _ = resolvedora_valida(ch, linha, dia_do_fato=dia_turno)
            if not valida:
                marcas.add("destino_recusado")
                continue
            if universo_do_fato(dono_id, motivo, dia_turno):
                marcas.add("fato_ja_tem_pergunta")
                continue

            _, fim = janela_atual(dia, empresa)
            exportada = competencia_do_dia_entregue(dia, empresa, memo=memo)
            pauta = None
            if limbo_vai_a_pauta(cel, [motivo], memo=memo):
                pauta = ("pauta_faltante" if motivos_sem_pauta_do_limbo(cel, [motivo])
                         else "pauta_registrada")
            resultado[(colab.pk, dia, motivo)] = (
                empresa.pk, fim.strftime("%Y-%m"), exportada, pauta, ch.pk,
            )
    return resultado


GRUPOS = ("elegiveis", "exportadas", "pauta_faltante", "pauta_registrada")


def quadro():
    return {grupo: [set(), set(), 0] for grupo in GRUPOS}


def resumir(triplas):
    total = quadro()
    empresas = defaultdict(quadro)
    competencias = defaultdict(quadro)
    exemplos = {}
    for (colab, dia, _motivo), dados in triplas.items():
        empresa, competencia, exportada, pauta, pk = dados
        grupos = ["elegiveis"]
        if exportada:
            grupos.append("exportadas")
        if pauta is not None:
            grupos.append(pauta)
            if len(exemplos) < 15:
                exemplos[(pk, dia)] = {"pk": pk, "dia": dia.isoformat()}
        for recorte in (total, empresas[empresa], competencias[competencia]):
            for grupo in grupos:
                recorte[grupo][0].add(colab)
                recorte[grupo][1].add((colab, dia))
                recorte[grupo][2] += 1

    def contagens(recorte):
        return {
            grupo: {"colabs": len(colabs), "pares_colab_dia": len(pares), "triplas": n}
            for grupo, (colabs, pares, n) in recorte.items()
        }

    return {
        "total": contagens(total),
        "por_empresa_pk": {pk: contagens(q) for pk, q in empresas.items()},
        "por_competencia": {mes: contagens(q) for mes, q in competencias.items()},
        "exemplos": list(exemplos.values()),
    }


inicio_relogio = monotonic()
agora = timezone.now()
hoje = timezone.localdate(agora)
inicio = hoje - timedelta(days=29)
universo = None
registros = []
erros_globais = Counter()
memo = {}
completo = teto_atingido = False
falhas_ativas = set()


def recolher_log(_logger, registro):
    # core/observ.py:73–82 registra exceções engolidas com exc_info.
    if registro.exc_info and registro.exc_info[1] is not None:
        falhas_ativas.add(tipo_excecao(registro.exc_info[1]))


sinal_anterior = signal.signal(signal.SIGALRM, interromper)
try:
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()), \
            patch.object(logging.Logger, "callHandlers", recolher_log):
        # 25 s de margem para cancelar SQL, encerrar a transação e emitir o JSON.
        signal.setitimer(signal.ITIMER_REAL, max(0.001, 875 - (monotonic() - inicio_relogio)))
        with schema_context("juliani"), transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cursor.execute("SET LOCAL statement_timeout = '10s'")
            qs = ChamadoColaborador.objects.filter(status_local__in=VIVOS)
            universo = qs.count()
            ultimo_pk = 0
            while True:
                lote = list(qs.filter(pk__gt=ultimo_pk).select_related(
                    "colaborador", "celula"
                ).order_by("pk")[:100])
                if not lote:
                    completo = True
                    break
                for ch in lote:
                    marcas, falhas_ativas = set(), set()
                    itens = {}
                    try:
                        with transaction.atomic():  # savepoint por chamado
                            itens = avaliar(ch, inicio, hoje, agora, memo, marcas, falhas_ativas)
                            if falhas_ativas:
                                transaction.set_rollback(True)
                    except Exception as exc:
                        falhas_ativas.add(tipo_excecao(exc))
                    registros.append((ch.pk, marcas, falhas_ativas, {} if falhas_ativas else itens))
                    ultimo_pk = ch.pk
                    falhas_ativas = set()
        if falhas_ativas:
            erros_globais.update(falhas_ativas)
except Teto:
    teto_atingido = True
    erros_globais.update(falhas_ativas)
except Exception as exc:
    falhas_ativas.add(tipo_excecao(exc))
    erros_globais.update(falhas_ativas)
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, sinal_anterior)

marcas_total = Counter()
erros_por_tipo = Counter()
triplas = {}
chamados_com_erro = 0
for _, marcas, erros, itens in registros:
    marcas_total.update(marcas)
    erros_por_tipo.update(erros)
    chamados_com_erro += bool(erros)
    triplas.update(itens)

saida = resumir(triplas)
saida["cobertura"] = {
    "schema": "juliani",
    "dia_inicial": inicio.isoformat(),
    "dia_final": hoje.isoformat(),
    "universo_chamados_vivos": universo,
    "chamados_com_tentativa_encerrada": len(registros),
    "chamados_com_erro": chamados_com_erro,
    "chamados_sem_tentativa_encerrada": None if universo is None else universo - len(registros),
    "ultimo_pk_concluido": registros[-1][0] if registros else None,
    "varredura_completa": completo and not teto_atingido and not erros_globais,
    "teto_atingido": teto_atingido,
    "segundos": round(monotonic() - inicio_relogio, 2),
}
saida["marcas_por_chamado"] = dict(marcas_total)
saida["erros_por_tipo"] = dict(erros_por_tipo)
saida["erros_globais_por_tipo"] = dict(erros_globais)
print(json.dumps(saida, ensure_ascii=False, sort_keys=True))
```

- `cobertura` usa todos os chamados `VIVOS` como denominador e aplica 30 datas inclusivas ao dia do ramo. `na_janela` conta chamados com pelo menos um dia recuperado nesse recorte. `app/chamados/catalogo/motor.py:24–29` · `app/chamados/services/disputa_emissao.py:1090–1097,1181–1192,1217–1224,1247–1264,1276–1295`
- `elegiveis` conta colabs, pares e triplas distintos que passaram pelas guardas do repasse nominal e pelo juiz de motivos devidos. `app/chamados/services/disputa_emissao.py:841–855,1430–1467` · `app/chamados/services/fabrica_da_celula.py:92–157` · `app/chamados/services/fio.py:2307–2358`
- `exportadas` usa o corte da empresa e o TXT vigente no retrato. As distribuições usam o PK da empresa e o mês de fechamento da competência. `app/ponto/janelas.py:72–75` · `app/chamados/services/vigia_fio.py:839–861` · `app/folha/export.py:661–699`
- `pauta_faltante` e `pauta_registrada` repartem as triplas que `limbo_vai_a_pauta` encaminha ao DP. A guarda reconhece Pauta viva, feita ou cancelada. Os dois leitores retornam decisão e dedup por `SELECT`. `app/chamados/services/fabrica_da_celula.py:223–231,251–265`
- `marcas_por_chamado` admite sobreposição e expõe `sem_dia`, `sem_celula` e `sem_empresa`. `erros_por_tipo` conta cada tipo uma vez por chamado, inclusive exceções registradas com `exc_info`. Com teto ou erro global, `cobertura` identifica a parte encerrada. `app/chamados/juizes.py:469–474` · `app/chamados/services/vigia_fio.py:850–861` · `app/core/observ.py:73–82`
- A leitura é por chamado. O efeito da ordem do lote, da trava e da chamada final a `perguntar_entradas_pendentes` fica [nao verificado]. `app/chamados/services/disputa_emissao.py:1070–1084,1241–1246,1309–1315`
- A execução em produção, o limbo no instante dos 32 nascimentos históricos e qualquer efeito financeiro ficam [nao verificado]. `bin/sonda_leitura.sh:236–240` · `app/docs/RELATO.md:500,542`

## 12/12 15:07 · sessao 588d7adb4a82 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: REDUZIR ESCOPO ao carimbo D2 na origem da recusa | onde: app/chamados/services/materializacao.py:1901

**DECIDIDO PELA LEI L-001, L-004 e L-061: REDUZIR ESCOPO | contestavel.** O LAÇO disparou com 4 → 4 bloqueios no mesmo arquivo. A lâmpada do próprio marco já decide o D2. O corte MENOS-E-MAIS reforça a cura na origem e exige corte com custo escrito para mecanismo novo de casuísmo. O anexo registra 22 arquivos, 2.707 inserções e 228 remoções. `x_verif_c24_r.md:1` · `x_verif_c28_r.md:1` · `CLAUDE.md:193–200` · `app/docs/LEIS.md:59,62,95` · `x_aval_menos_e_mais.txt:1` · `x_diffstat.txt:23`

A verificação é estática. A comparação com `f02977b26` usa os laudos e os contratos preservados na cópia. A árvore Git dos dois hashes, a execução dos REDs, o contador e o desfecho em produção ficam [nao verificado].

## 1. Os quatro bloqueios da c28

| Bloqueio | Veredito e origem |
|---|---|
| **1. Data antiga sob a trava** | **Procede.** O seletor consulta `_data_em_disputa`, que chama `data_do_fato_de`. A função devolve `_dfd_memo` antes de consultar o chamado. O plantador faz `refresh_from_db()` na **mesma** âncora e chama o seletor de novo. A validação também reutiliza a instância na próxima iteração. O memo já existia. A brecha específica entre seleção, soltura e retomada da trava nasceu com a antecipação. `app/chamados/services/materializacao.py:176–184,2406,2588–2591` · `app/chamados/services/fio.py:68–94` · `app/chamados/services/validacao.py:770–775,842–853` · `x_verif_c28_r.md:5` |
| **2. C7 veta fechos inteiros e os chamadores seguem** | **Procede.** `fechar()` devolve `False` por colisão antes do carimbo das mudas, inclusive na porta de desligamento. O desligamento segue para os chamados. O comando incrementa `fechadas` e `remover_motivo` devolve `estado='fechada'`. A cauda já usa o booleano real. O veto geral nasceu na obra. A porta já tinha retornos `False` para situações específicas, e o laudo identifica o descompasso com chamadores que conservaram o fluxo anterior. `app/chamados/models.py:2077–2091,2177,2278–2296,2514–2515` · `app/colaboradores/services/desligamento.py:202–220` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:87–94` · `app/chamados/services/materializacao.py:2318` |
| **3. Item comum perdeu rollback** | **Procede no lote web e no chat.** A ação roda sem `atomic` externo por item. A validação grava e sai do `atomic` interno antes de chamar o lote. Uma falha técnica ao consultar as prontas deixa a validação gravada. A regressão nasceu na obra, conforme a comparação do laudo. A CLI ainda envolve a chamada em `atomic` por item. `app/chamados/services/validacao.py:859,909–921,1245–1252` · `app/chamados/services/materializacao.py:2634–2638` · `app/chamados/views_cobrar.py:279,405` · `app/core/views_ia.py:181` · `app/chamados/management/commands/validar_classe_a.py:117–132` · `x_verif_c28_r.md:9` |
| **4. Devolução fora do D2** | **Procede.** Lote granular e passivo devolvem qualquer `COLISAO` sem terminal, inclusive a das 17h exigida pelo teste. A porta limpa autor e instante, grava `DEVOLUCAO` e conserva a resposta. `reabrir=False` conserva o estado da disputa. A devolução unitária O261 já existia. As chamadas genéricas do lote e do passivo, e a extensão a `data_hora`, são da obra. O falso terminal por `fato_ocupado` é o defeito anterior que motivou o D2. `app/chamados/services/materializacao.py:2596–2600` · `app/chamados/services/passivo_validado.py:625–630` · `app/chamados/services/validacao.py:294–333,876–903` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–77` · `app/docs/BACKLOG.md:2581` |

## 2. O aval literal e o que pode sair

> PerguntaDisputa de marco do dia seguinte ao turno (saida que cruza meia-noite): censo Codex ja; matriz D1 texto / D2 fato_ocupado so com fato_do_marco_no_espelho / D3 reabertura da recusada; construtor depois do pouso E3 (juizes.py em comum); contador vigia esperado 0; RED col999 28/10 + #56641 [nao verificado]

O registro posterior muda a ordem, manda abrir a obra em cópia do main com pouso próprio e põe o rebase da E3 depois. Os três efeitos pedidos estão na matriz acima. `app/docs/PROMPTS.md:2161,2167`

Podem sair do recorte D2 o seletor e a antecipação de saídas pelo PK, o commit separado, a abertura da transação no Fio e no lote classe A, os parâmetros de contagem do lote, o veto de colisão em C7 e no beco, a devolução genérica em lote/passivo e a mudança da política de exceção para todos os plantios. O RED que exige a sobrevivência da saída após falha da âncora testa uma garantia acrescentada pela candidata. O D1 de texto e o D3 de reabertura continuam na matriz da obra. `app/chamados/services/materializacao.py:2263–2280,2463–2511,2596–2605,2635–2638` · `app/chamados/services/validacao.py:829–853,917–929,1247–1252` · `app/chamados/services/fio.py:882–894` · `app/chamados/models.py:2281–2282` · `app/chamados/services/becos.py:55–57` · `app/chamados/services/passivo_validado.py:627–630` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:837–859` · `app/docs/PROMPTS.md:2161`

## 3. Menor diff por efeito pedido

- **D1, data no texto.** Na emissão, formatar a data civil do **instante do marco cobrado**, já derivável pelo leitor dos marcos, e gravar o texto pela porta de nascimento. Hoje há emissão que formata diretamente o dia do turno. Para o caso nominal, o texto pede a saída de **29/10** e `data_evento` identifica o turno de **28/10**. Os leitores no app e no Fio já exibem o texto gravado. A rota exata que emitiu #51467 fica [nao verificado]. `app/chamados/services/disputa_emissao.py:354–355,454–461,855–864,892–901,1253–1261` · `app/ponto/juiz_batida.py:109–133` · `app/chamados/models.py:3312–3322` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` · `app/docs/BACKLOG.md:2581`
- **Plantio da saída.** A combinação já existe na cópia. `_ts_tipo_do_plantio` usa o ajuste overnight para o instante em D+1, e o registrador recebe o dia do turno separadamente. `_slot_esperado` lê o mesmo derivador. O menor recorte preserva essa cadeia e prova sua passagem pelo escritor real com o RED nominal. Para uma batida real já no espelho, a pertença vem do T1. `app/chamados/services/materializacao.py:777–795,1700–1710` · `app/chamados/juizes.py:313–355,420–424` · `app/ponto/registro_batida.py:191–201,221–232` · `app/ponto/turnos.py:3079–3105`
- **D2, destino da colisão.** Depois da recusa real do S148, manter o motivo e a ocorrência e condicionar o terminal à leitura fresca de `fato_do_marco_no_espelho(p) is True`. O ponto de entrada é `_carimbar_recusa`. O escritor é `PerguntaDisputa.carimbar`, com `DecisaoPergunta.registrar` e a lavra no ato. A recusa sem terminal usa a devolução unitária O261 onde ela já integra a validação. Isso importa porque o C6 também tira de circulação uma pergunta só por ela continuar validada. Leitores do resultado são C6 e o recibo de aplicação. `app/ponto/registro_batida.py:221–228` · `app/chamados/services/materializacao.py:1930–1946,979–985` · `app/chamados/models.py:3699–3704,3773–3781` · `app/chamados/services/validacao.py:876–903` · `app/chamados/juizes.py:1039–1074,1617–1620`
- **D3, reabertura da recusada.** A reabertura tem escritor próprio. Para o terminal legado, há trabalho separado de elegibilidade: `fato_ocupado` ainda integra as vias de identidade, e o filtro de carimbos desfazíveis o exclui tanto da Relavra quanto do Vigia. A devolução nova do lote também pula quem já está terminal. O recorte D2 impede a repetição do falso terminal. O RED de D3 precisa provar a recuperação da recusada pela porta existente, com trilha. `app/chamados/services/disputa_emissao.py:1663–1698` · `app/chamados/models.py:3038` · `app/chamados/services/relavra_via.py:171–184,236–261` · `app/chamados/services/vigia_fio.py:819–835` · `app/chamados/services/passivo_validado.py:627–630`

## 4. Destino de cada bloqueio e RED

| Bloqueio | Destino e prova |
|---|---|
| **1** | **Sai com a antecipação.** Se a guarda do caminho que ficou ainda receber instância reaproveitada, curar na entrada de `_data_em_disputa` sob a trava, com pergunta e chamado frescos para o juiz existente. **RED:** aquecer o memo com dia 28, mudar o dia do chamado para 29 antes da tomada da trava e exigir `DATA_EM_DISPUTA` antes de qualquer escrita. `app/chamados/services/materializacao.py:176–184,2158–2181,2571–2591` · `app/chamados/services/fio.py:75–94` |
| **2** | **Sai com o veto geral.** Restaurar o contrato do fecho na porta e retirar a consulta especial do beco. **REDs:** desligamento com muda e resposta já julgada; comando conta só disputa efetivamente fechada; no D2, uma irmã distante já pronta continua alcançável pelo Regularizar. Se a irmã ainda se perder no fluxo nominal, a cura fica no ato automático que a retirou da fila, com o inventário existente de prontas e o RED pela porta real. O cenário de teste do laudo já fornece o ponto de partida. `app/chamados/models.py:2281–2307,2514–2515` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89–95` · `app/chamados/services/materializacao.py:2388–2396` · `app/chamados/services/fio.py:121–134,948–959` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1162–1168` |
| **3** | **Sai ao restaurar o `atomic` por item.** A fronteira fica em `validar_lote_classe_a`, envolvendo a ação inteira e a reconferência de classe sob trava. **RED:** dois itens comuns, primeiro concluído, segundo com exceção na consulta do lote após `_carimbar_validacao`. Exigir a mesma exceção, primeiro item persistido e segundo sem ato de validação, projeção ou batida. `app/chamados/services/validacao.py:790–805,859,921,1245–1252` · `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:752–770` |
| **4** | **Sai a devolução genérica. Fica a cura do falso terminal na origem.** **REDs:** colisão diurna de 17h no lote e no passivo sem novo `DEVOLUCAO` em relação à base. Colisão do marco noturno com lâmpada `False` ou `None` conserva batida alheia e motivo, sem terminal. Com `True`, carimba com autor e lavra, sem duplicar ocorrência no reenvio. O D3 tem RED próprio sobre a recusada. `app/chamados/services/materializacao.py:1930–1946,2596–2600` · `app/chamados/services/passivo_validado.py:625–630` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–86` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:123–148` · `app/docs/PROMPTS.md:2161` |

## 5. Fronteira do `atomic`

**O D2 dispensa o commit próprio da saída.** Seu aceite é sobre a evidência do marco no momento do carimbo. A antecipação existe para plantar uma irmã antes da âncora e fazê-la sobreviver a uma falha posterior da âncora. Com a fronteira da base, o item comum volta inteiro quando uma exceção escapa da ação. Itens anteriores concluídos continuam gravados. Se houver uma saída plantada dentro do mesmo item que falhou, ela volta com esse item. `app/docs/PROMPTS.md:2161` · `app/chamados/models.py:3699–3704` · `app/chamados/services/validacao.py:842–853,859,921` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:837–859` · `x_verif_c28_r.md:9`

## 6. Pergunta de lei

**nenhuma.** L-085 resolve a pertença ao dia de início. L-061 e 4a resolvem a prova do próprio marco. L-001, L-002 e L-007 e os contratos de turno, chamado e batida apontam os juízes e escritores existentes. L-130 e a matriz D1–D3 resolvem a distinção entre devolver validação e reabrir a pergunta. L-004, o corte MENOS-E-MAIS e o item (c) dão o limite do recorte. Frescor sob trava, fronteira da transação e recibo do fecho são encaixe técnico da PARADA 5. Os pontos ainda sem prova são de execução e de acervo. `app/docs/LEIS.md:59–65,95,117,151` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15` · `app/core/contratos_estruturais.py:91–100,224–231,265–275,501–506` · `app/docs/PROMPTS.md:2161,2813` · `app/docs/CORTES.md:628` · `x_aval_menos_e_mais.txt:1` · `CLAUDE.md:175–200` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`

## Brief fechado da próxima volta

- **Sai** antecipação, commit separado, opções de contagem do lote e seleção repetida no Fio. `app/chamados/services/validacao.py:829–853,917–929` · `app/chamados/services/fio.py:882–894`
- **Sai** veto geral de colisão no fecho e no beco. Volta o `atomic` por item da classe A, com reconferência sob trava. `app/chamados/models.py:2281–2282` · `app/chamados/services/becos.py:55–57` · `app/chamados/services/validacao.py:790–805,1245–1252`
- **Sai** `DEVOLUCAO` genérica do lote/passivo e a mudança geral de exceções. `app/chamados/services/materializacao.py:2263–2280,2596–2600` · `app/chamados/services/passivo_validado.py:627–630`
- **Fica** D2 no ato da recusa S148, com motivo, ocorrência, célula relida e `fato_ocupado` somente com lâmpada `True`. `app/chamados/services/materializacao.py:1930–1946` · `app/chamados/models.py:3699–3704,3773–3781`
- **REDs** col999 28/10 e #56641, S civil em D+1 ligada a D, lâmpada `False`/`None`/`True`, diurna à mesma distância do S148, reenvio e falha técnica após escritura da ocorrência. `app/docs/PROMPTS.md:2161` · `app/chamados/tests/test_a27_recusa_com_dono.py:79–119` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:123–148,1170–1213`
- **REDs de contrato** rollback do segundo item comum, fecho com recibo verdadeiro, irmã alcançável e data trocada sob trava se a instância ainda for reutilizada. `app/chamados/services/validacao.py:859,921,1247–1252` · `app/chamados/services/materializacao.py:2318,2588–2591` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1162–1168`
- **D1 e D3** permanecem na matriz, com RED do texto no emissor e RED da reabertura da recusada pela porta com trilha. Vigia esperado 0 é critério a medir. `app/docs/PROMPTS.md:2161` · `app/chamados/services/disputa_emissao.py:892–901,1663–1698` · `app/chamados/services/vigia_fio.py:819–835`
- **leitores:** slot e C6, lâmpada do marco, recibo de aplicação, app/Fio e Relavra/Vigia no D3. `app/chamados/juizes.py:372,1039,1613` · `app/chamados/services/materializacao.py:979` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` · `app/chamados/services/relavra_via.py:171` · `app/chamados/services/vigia_fio.py:819`
- **escritores:** `PerguntaDisputa.abrir` para o texto, `registrar_batida` para a batida, `_carimbar_recusa` → `carimbar` → `DecisaoPergunta.registrar` para o D2 e `reabrir_para_correcao` para o D3. `app/chamados/models.py:3312,3662,3781` · `app/ponto/registro_batida.py:191` · `app/chamados/services/materializacao.py:1901` · `app/chamados/services/disputa_emissao.py:1663`

## 12/12 15:02 · sessao 83a43b93afc8 · PERGUNTA-DUPLICATA-1110 · leitura · origem=Code

RESUMO: vermelho | proximo: medir D8, colabs, dias e pendentes do app | onde: app/chamados/services/fio.py:1626

## 1. Já faz?

**A D8 ainda falha na cópia.** `grupos_de_colisao()` encontra o par BATIDA COM/SEM e usa o fecho do fato, que consulta o juiz do dia do turno. `canonica_do_grupo()` prefere resposta e depois menor PK, então pode eleger a SEM. Mesmo quando a COM vence, `plano_de_retratacao()` põe a SEM em `sem_episodio_intocada`. A porta grava apenas as linhas em `retrata`. [fio.py:2447](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:2447) [fio.py:1971](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:1971) [fio.py:1553](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:1553) [fio.py:1626](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:1626) [fio.py:1842](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:1842)

A E1 (`a8a692f55`) entregou a identidade e a porta. A E4d (`bd8973793`, re-pouso de 29/11) entregou o contrato de projeção. A RAZAO (`c45e9d33a`) classifica sobras e trata o turno aberto descontada a sobra. FIO-DUP trata a guarda do pai, e E4C-F5-82 elege a disputa do chamado. A preferência D8 segue pendente no eleitor e no plano. `app/docs/BACKLOG.md:2528`, `app/docs/BACKLOG.md:837`, `app/docs/RELATO.md:1753`, `app/docs/CORTES.md:659`, `app/chamados/models.py:731`, `app/docs/PROMPTS.md:3435`, `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1626`

A leitura é da cópia fornecida. Ela veio sem `.git`, então a confirmação independente do hash e da ancestralidade dos pousos fica [nao verificado].

## 2. Quanto afeta?

**Medido em 10/11, às 15:0x:** 486 grupos e 848 perguntas excedentes em disputas abertas. O `x_previo_2.md` atribui a medida à chave `(disputa_id, data_evento, motivo)`, citando `/tmp/par2.py:4` e `/tmp/par2.py:17`. O script original está [nao verificado]. O número atual de casos D8, os colabs e dias atingidos, a inflação dos contadores e dinheiro errado já exportado estão [nao verificado]. `x_backlog.txt:2671`, `app/docs/BACKLOG.md:2652`, `app/docs/PROMPTS.md:2052`, `CLAUDE.md:225`

**Menor sonda de leitura**, descrita para uma única transação `REPEATABLE READ READ ONLY`. Execução [nao verificado]. `app/docs/LEIS.md:61`, `app/chamados/services/fio.py:2447`

1. **Denominador.** Chamar `chamados.services.fio.grupos_de_colisao()` uma vez, sem argumentos. Contar grupos e `Σ(n−1)` para `n > 1`, no retorno inteiro e entre os membros com `disputa.fechada_em is None`. Aplicar o recorte de abertas depois do fecho. O agrupador exclui conversa e vias fora do fato, exige membro da chave no horizonte de **21/09/2026** e pode trazer vizinhos anteriores pelo fecho. `app/chamados/services/fio.py:1924`, `app/chamados/services/fio.py:2447`, `app/chamados/services/fio.py:2503`, `app/chamados/models.py:1931`, `app/chamados/models.py:2920`
2. **Classe D8.** Nos grupos BATIDA, usar o fecho retornado e exigir um único `batida_origem_id` distinto, dia válido por `dia_do_turno_da_linha(COM)` e prova positiva de que a SEM alcança esse mesmo dia pela ponte existente, `_dias_alcancados_sem_dia`. Dia gravado sozinho, batida retratada, origem sem dia, ponte ambígua e episódios distintos ficam fora. Contar **grupos provados, PKs SEM, colabs distintos, dias do turno e colab-dias distintos**. Sinalizar mérito com `merito_perdedor()` usando uma COM como referência. Para estimar o acervo elegível a escrita, usar `q_do_horizonte()` na SEM e os vetos do backfill por grupo para competência exportada ou indeterminada. `app/chamados/services/fio.py:1567`, `app/chamados/services/fio.py:2049`, `app/chamados/services/fio.py:2131`, `app/chamados/services/fio.py:2205`, `app/chamados/services/fio.py:2289`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:275`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:389`
3. **Contador e idade.** Por colab afetado, cruzar os PKs SEM com `consulta_do_app(colab, agora=t)['pendentes']`. A interseção mede quantas SEM entram **hoje** na contagem que alimenta o badge. O delta após a cura está [nao verificado]. Para idade, publicar dias desde o **fato** pelo juiz e tempo desde a **abertura da disputa**. Pelo O326, a idade exata da pergunta fica [nao verificado]. `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:112`, `app/chamados/services/pergunta_no_app.py:134`, `app/chamados/models.py:1930`, `app/docs/BACKLOG.md:1846`

## 3. Cabe na origem?

O nascimento já procura e reutiliza a canônica do fato. O episódio é inferido naquele ato, e o contexto da disputa pode mudar com a próxima batida. Uma validação cadastral, portanto, não resolve as duas linhas já gravadas. **Se a sonda der menos de 10 colabs e confirmar ausência de dinheiro errado já exportado, cabe uma lista simples ao DP com os pares provados.** `app/chamados/models.py:3441`, `app/chamados/models.py:3455`, `app/chamados/models.py:4231`, `CLAUDE.md:167`, `CLAUDE.md:225`

Para aplicar D8 automaticamente, o menor ponto é o par **eleição + plano** em `fio.py`, usando o fecho existente e o escritor `retratar_para_canonica()` → `retratar_duplicata()` → `carimbar_identidade()`. Uma linha só no escritor deixaria os leitores da eleição escolhendo a SEM e o plano barrando a saída. `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1591`, `app/chamados/services/fio.py:1821`, `app/chamados/services/fio.py:1861`, `app/chamados/models.py:3783`

## 4. Se a medida justificar a obra

**Origem e RED mínimo.** Persistir COM sem resposta e SEM respondida, com o mesmo fato provado. Pela porta real de acervo, exigir que a COM fique, que a SEM saia como `duplicata` com o PK da COM na trilha, que a resposta permaneça e que repetir o ato produza zero novas retratações. O teste atual já monta o fecho COM/SEM e espera `sem_episodio_intocada`. Controles do dossiê: duas SEM, dois episódios, motivo diferente e falta de prova ficam como estão. No caso respondido sem veredito, verificar a guarda O168 do pai, pois `sem_veredito_entre` deixa de contar uma linha materializada. Para mérito formal, provar também que a decisão segue efetiva no C6. `app/chamados/tests/test_e1_v15c.py:84`, `app/chamados/tests/test_e1_v9.py:232`, `app/chamados/services/fio.py:1852`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:365`, `app/chamados/models.py:2067`, `app/ponto/supra_juiz.py:723`, `app/docs/BACKLOG.md:2652`, `app/docs/RELATO.md:2074`

**Censo fechado da decisão e da porta**, em código de produção. São **19 leituras e 4 delegações de escrita**. Os sítios estão abaixo.

| Arquivo | Sítios |
|---|---|
| `app/chamados/services/fio.py` | Leituras `:1285`, `:1296`, `:1842`, `:2355`, `:2679`, `:2682`. Escrita na datação, na porta e na migração `:1232`, `:1843`, `:2704`. |
| `app/chamados/models.py` e `app/chamados/services/declaracao_texto.py` | Nascimento pelo alias `_canonica` em `models.py:3455`. Reuso e seleção em `declaracao_texto.py:255`, `:277`. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py` | Leituras `:306`, `:320`, `:427`, `:430`, `:519`, `:542`, `:546`. Escrita e evento de acervo `:365`, `:366`. |
| `app/chamados/management/commands/dedup_perguntas_fato.py` | Leituras `:59`, `:77`, `:82`. O `--apply` encaminha ao backfill em `:105`. |

O único escritor de `VIA_DUPLICATA` é `retratar_duplicata`. A via irmã `VIA_MOTIVO_RETRATADO` é gravada por `remover_motivo`, com entradas pelos dois signals e pelo reconciliador CSF. Os leitores a conferir no RED são domínio e índices, C6 e sua face SQL, guarda do pai, tarefa e contador do app, e o ramo do cartório que reconhece todas duplicatas. `app/chamados/services/fio.py:1861`, `app/chamados/models.py:2494`, `app/colaboradores/signals.py:77`, `app/escala/signals.py:174`, `app/chamados/reconciliador.py:636`, `app/chamados/models.py:3253`, `app/chamados/models.py:4264`, `app/chamados/models.py:4091`, `app/chamados/juizes.py:1630`, `app/chamados/models.py:2067`, `app/chamados/services/tarefa_do_dia.py:274`, `app/chamados/services/pergunta_no_app.py:134`, `app/ponto/services/cartorio.py:1965`

**Arquivos candidatos e cruzamentos.** O núcleo mínimo é `services/fio.py` e o RED em `test_e1_v15c.py`. Para mérito, o ponto de efeito é `chamados/juizes.py` pelo C6. `chamados/models.py` entra se o RED da guarda ou da trilha exigir ajuste na porta. O `x_proximo.md` registra o cruzamento antigo em `models.py` com DIA e RAZAO. A cópia registra a DIA **c25 como pousada em 10/12, `1bed50241`**, em divergência com o enunciado, e deixa DIA-CHAO-S148-APP em linha própria. A DIA também tinha `chamados/juizes.py` no diff registrado. `cartorio.py`, motor, `turnos.py` e `fechamento.py` ficam fora do escopo candidato, portanto sem cruzamento proposto nesses arquivos com DIA, PAR, FOLHA ou PREVISTO-ZERADO. Diff das worktrees atuais [nao verificado]. `app/chamados/services/fio.py:1591`, `app/chamados/tests/test_e1_v15c.py:84`, `app/chamados/juizes.py:1613`, `app/chamados/models.py:3783`, `app/docs/RELATO.md:214`, `app/docs/RELATO.md:3284`, `app/docs/BACKLOG.md:1913`, `app/docs/BACKLOG.md:1914`, `app/docs/BACKLOG.md:2150`, `app/docs/BACKLOG.md:1521`, `app/docs/RELATO.md:33`

## 5. Pergunta de lei?

**Zero novas.** A pergunta antiga era como manter efetivo o mérito formal da SEM depois de sua saída. A D8 escolhe a linha que fica e exige trilha. O E1-V9 preserva o mérito vetando a retratação. O168 rege a resposta sem veredito, e L-130 define resposta. Cada uma deixava em aberto o efeito do mérito já decidido após a saída. O **DESENHO-SEIS-0312-1750 (4)** respondeu em 03/12 que a decisão administrativa segue efetiva pelo C6. Fazer o código cumprir esse efeito é definição técnica. `app/docs/BACKLOG.md:2652`, `app/chamados/services/fio.py:1567`, `app/docs/BACKLOG.md:1606`, `app/docs/LEIS.md:151`, `app/docs/PROMPTS.md:3028`, `app/docs/PROMPTS.md:3435`, `app/docs/RELATO.md:2074`

**MEDIR ANTES** | A D8 falha no código e a medida de 10/11 ainda não dá os colabs, dias e pendentes da classe exigidos para decidir a entrada. `app/chamados/services/fio.py:1626`, `app/docs/BACKLOG.md:2652`, `CLAUDE.md:225`

## 12/12 15:02 · sessao 1d82d8b3890d · NASCE-EM-ENTREGUE · leitura · origem=Code

RESUMO: achado | proximo: medir colabs e dias de limbo no repasse | onde: app/chamados/services/disputa_emissao.py:1181

**1. Já faz? Em parte.** A F1C4-3-EMISSORES, no ar desde 31/10, resolveu a via da célula. `perguntar_pela_celula` chama `limbo_vai_a_pauta` e envia à Pauta DP o dia com `trabalha=None`, motivo devido e TXT vigente. O trabalho confirmado segue pela emissão de pergunta. `app/docs/BACKLOG.md:1090` · `app/chamados/services/fabrica_da_celula.py:199–231`

A ATELA cobriu o ramo próprio de `batida_sem_par`. O cartório preserva a lavra na entregue, e o repasse exige o marco lavrado e veta esse ramo quando K6 confirma a entrega. O pouso em 11/12, `effbd15e4`, veio no enunciado. A confirmação pelo histórico Git fica [nao verificado]. `app/ponto/services/cartorio.py:1648–1655` · `app/chamados/services/disputa_emissao.py:1107–1126`

**O desvio ainda existe no código.** O cartório pode chamar `_abrir_chamado`, que repassa os órfãos antes da fábrica pós-lavra. No ramo `intervalo_ausente`, o repasse usa o dia e o marco do contexto e chega a `PerguntaDisputa.abrir` após as guardas de cobertura e dedup, sem consultar `limbo_vai_a_pauta`. Os ramos nominais de ata, batida-origem e fallback também contornam essa decisão. Uma pergunta gravada nessa ordem pode retirar o próprio motivo da lista da fábrica. `app/ponto/services/cartorio.py:1155–1174,2149–2155` · `app/ponto/management/commands/detectar_ausencias.py:799–818` · `app/chamados/services/disputa_emissao.py:841–866,1175–1298` · `app/chamados/services/fabrica_da_celula.py:145–157,207–218`

**2. Quanto afeta?**

| Data | O que foi medido |
|---|---|
| **17/11, 18h0x** | **1.845 de 13.909** perguntas de fato com trilha em 30 dias estavam em competência entregue **na consulta**. Dessas, 1.804 tinham ator `sistema:processar_cartorio`. `x_backlog.txt:2901` · `app/docs/BACKLOG.md:2878` |
| **06/12, 13h12, colheita** | **32 de 12.934** nasceram em competência entregue pela reconstrução da sonda. Foram 11 com guarda e 21 sem guarda, 20 de `usuarios` e 12 de `sistema:vigia_de_hora`. Uma conversa saiu da matriz. `app/docs/RELATO.md:500,542` · `x_proximo.md:1–2` · `sonda/anexos:4–15` |

A trilha grava dia, motivo e identificadores, e o ator informa o contexto da emissão. Quantos dos 32 eram limbo no ato, qual ramo os gravou, quantos colabs e dias distintos foram afetados e se houve dinheiro errado já exportado ficam [nao verificado]. A primeira medida usa o estado da entrega na consulta. A segunda cruza `criado_em` com `ExportacaoDominio.gerado_em` e a invalidação, usando a empresa e o corte disponíveis no cadastro. `app/chamados/models.py:3546–3564` · `app/core/observ.py:112–152` · `app/folha/models.py:75–102` · `x_previo_1.md:49–55`

**Menor sonda hoje.** Em `juliani`, fazer uma passagem de leitura pelos chamados vivos elegíveis ao repasse, com dia do fato nos últimos 30 dias. Usar o dia e o motivo do ramo, confirmar o motivo devido com `motivos_a_perguntar` e chamar **`limbo_vai_a_pauta(cel, [motivo], memo=...)`**, que usa `competencia_do_dia_entregue` e K6 reais. Contar **colabs distintos, pares colab-dia e triplas colab-dia-motivo**. Contar à parte as triplas com Pauta já registrada. Excluir conversas, declarações, `batida_sem_par` da ATELA, motivos já satisfeitos ou inexigíveis, sem adesão e dias cujo destino é CADASTRO ou lista do admin. Contabilizar separadamente casos sem dia, célula ou empresa recuperável. Isso mede o estoque elegível no retrato atual. A incidência no nascimento permanece [nao verificado] quando falta a ata daquele instante. `app/chamados/services/disputa_emissao.py:737–814,1107–1126,1175–1298` · `app/chamados/services/fabrica_da_celula.py:92–157,199–245,251–267` · `app/chamados/services/vigia_fio.py:839–861`

**3. Cabe na origem?** Para dia passado sem turno previsto, já cabe em CADASTRO, uma pendência por colaborador. Para limbo com motivo devido, a origem é a decisão de destino no repasse. Reusar ali `limbo_vai_a_pauta` e `pauta_dp_do_limbo_exportado` antes de abrir pai, pergunta ou push atende ao corte. Uma linha no INSERT chegaria depois da abertura do pai e atingiria também as declarações que usam a mesma porta. O aviso simples pode mostrar o destino já cumprido no retorno de `cobrar_dia`. `CLAUDE.md:167–171` · `app/docs/PROMPTS.md:2004` · `app/chamados/services/fabrica_da_celula.py:199–218,268–285,317–373` · `app/chamados/services/disputa_emissao.py:1138–1166,1334–1336` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/cobrar_dia.py:45–62`

**4. Se passar pela entrada da obra**

- **Origem e RED mínimo.** Exercitar o repasse real com órfão nominal de intervalo, célula de limbo, marco vencido e devido, TXT vigente da empresa e nenhuma pergunta anterior. Ao fim do ato, exigir uma Pauta DP com dia e motivo, zero pergunta e zero push de questionário pelo motivo. Repetir o ato e exigir uma única Pauta. Usar a mesma montagem em aberta e com `trabalha=True` como controles. A cópia tem esses controles na via da fábrica. A execução do RED pelo repasse fica [nao verificado]. `app/chamados/services/disputa_emissao.py:1175–1196,1334–1336` · `app/chamados/tests/test_f1c4_3_emissores.py:157–225`
- **Escritores da decisão.** A fábrica já encaminha pela porta `pautas.services.escrever`. O repasse tem complemento na disputa existente, intervalo, ata, batida-origem, fallback e a chamada final a `perguntar_entradas_pendentes`, que volta ao gerador genérico. Na porta de identidade há quatro chamadas de fato e três de conversa. Elas convergem em `_nascer`, cujo INSERT emite a trilha. As entradas diretas do gerador e as declarações precisam conservar o destino próprio de cada ato. `app/chamados/services/fabrica_da_celula.py:268–285` · `app/chamados/services/disputa_emissao.py:258–299,449–460,855,1084–1104,1175–1315,1416` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/acoes_disputa.py:272` · `app/chamados/models.py:3305–3354,3546–3564`
- **Leitores da decisão.** `motivos_que_o_evento_deixou` já reconhece a Pauta e seu dedup. `contador_fio_mudo` lê os motivos antes do desvio. `pergunta_no_app.retencao` pode devolver `fabrica_nao_rodou` e alimentar tanto o avulso quanto o fallback manual. A API e a tarefa do dia consomem a projeção da pergunta. A aba DP e a mensageria consomem a Pauta. A auditoria lê a trilha. `app/chamados/services/fabrica_da_celula.py:234–265` · `app/chamados/management/commands/disparar_perguntas_competencia.py:110–119,181–191` · `app/chamados/services/pergunta_no_app.py:164–196,274–294` · `app/chamados/services/cobrar_dia.py:45–53` · `app/api/views.py:989,2485` · `app/chamados/services/tarefa_do_dia.py:667–688` · `app/pautas/views.py:29–48` · `app/api/views_mensageria.py:1329–1345` · `app/core/views.py:701–727`
- **Arquivos e cruzamentos.** O recorte proposto toca `disputa_emissao.py`, `pergunta_no_app.py`, `disparar_perguntas_competencia.py` e o teste do repasse. `fabrica_da_celula.py` fornece as portas existentes. Entre os cruzamentos pedidos, `cartorio.py` e `chamados/juizes.py` são dependências da DIA-DA-BATIDA-JUIZ-UNICO, motor e `turnos.py` são dependências da PAR-PELO-TURNO, e `fechamento.py` é comum a FOLHA e PREVISTO-ZERADO. Esses arquivos ficam fora do recorte proposto. A interseção efetiva com diffs em voo está [nao verificado]. `app/chamados/services/disputa_emissao.py:1046–1062` · `app/chamados/services/fabrica_da_celula.py:223–285` · `app/docs/BACKLOG.md:1521,1913,2150,2719` · `app/docs/RELATO.md:33,1126,1592`

**5. Perguntas de lei em aberto: 0.** L-050/O44 dá a regra geral sem fronteira de exportação. F1C4-3-EMISSORES resolve o destino específico do limbo. L-061, L-088 e o corte da ATELA definem a fonte e a cobrança do sem-par. LEI-PASSADO-SEM-MARCOS resolve o cadastro. L-092 e L-113 × DINHEIRO 2 tratam do gravado, e RESPOSTAS-1711-1750 põe o nascimento fora da cerca B2. Identificar o ramo e contar pessoas e dias são questões de prova. `app/docs/LEIS.md:91,95,120,125,155–156` · `app/docs/PROMPTS.md:1719,1727,2004,2489,3578` · `app/chamados/services/fabrica_da_celula.py:210–231`

**MEDIR ANTES** — o repasse ainda contorna o destino do limbo, e os 32 nascimentos medidos não demonstram os colabs e dias afetados que a ENTRADA-DE-OBRA exige. `app/chamados/services/disputa_emissao.py:1175–1196` · `app/docs/RELATO.md:500` · `CLAUDE.md:225–230`

## 12/12 15:02 · sessao 8463e2db661c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Corrigi a fixture. O hash manual incluía a batida de adesão de 27/10, fora da janela de 19 a 21/11 usada pelo cartório. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:5)

O teste agora usa a impressão gravada pelo próprio cartório na primeira passada, que exige uma chamada a `classificar_dia`. A segunda usa a mesma célula e os mesmos insumos e exige `(pulados, julgadas) = (1, 0)` sem chamar o classificador. [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:733) [nao verificado]

O mutante 02 remove o pulo anterior à classificação. A falha esperada é em `assert_not_called()`. A sintaxe foi conferida por AST. Recorte, RED e morte do mutante [nao verificado]. [RED-CERTO](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:9)

## 12/12 15:01 · sessao 90c4cf217c60 · - · - · origem=Ronald (tmux)

**A D8 ainda falha na cópia.** `canonica_do_grupo` dá preferência à respondida e desempata por PK. `plano_de_retratacao` impede a saída quando qualquer lado é BATIDA SEM episódio. Um teste já confirma que a SEM fica intocada mesmo dentro do fecho com a COM. A cura candidata é a eleição e o plano em `fio.py`, com prova positiva de pertencimento ao mesmo fato e dia válido do juiz. `app/chamados/services/fio.py:1553–1564`, `:1616–1629`, `:1971–1996`, `:2289–2300`, `app/chamados/tests/test_e1_v15c.py:75–88`.

**Censo da decisão e da porta confirmado em 23 sítios de produção, 19 consultas e 4 delegações de escrita.**

| Arquivo | Sítios |
|---|---|
| `app/chamados/services/fio.py` | Consulta `:1285`, `:1296`, `:1842`, `:2355`, `:2679`, `:2682`. Delega `:1232`, `:1843`, `:2704`. |
| `app/chamados/models.py` | Consulta `:3455` pelo alias `_canonica`. |
| `app/chamados/services/declaracao_texto.py` | Consulta `:255`, `:277`. |
| `app/chamados/management/commands/dedup_perguntas_fato.py` | Consulta `:59`, `:77`, `:82`. Apply encaminha ao backfill em `:105–106`. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py` | Consulta `:306`, `:320`, `:427`, `:430`, `:519`, `:542`, `:546`. Delega `:365`. |

`retratar_duplicata` é o ponto que carimba `VIA_DUPLICATA`, chama `carimbar_identidade` e põe a canônica em `recusa_motivo`. No acervo, há ainda o evento com a via anterior. A via irmã `VIA_MOTIVO_RETRATADO` tem um escritor `remover_motivo`, agora com **três** gatilhos: dois signals e o reconciliador CSF por ocorrência. `app/chamados/services/fio.py:1843–1864`, `app/chamados/models.py:3783–3816`, `:2428–2441`, `:2487–2497`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–370`, `app/colaboradores/signals.py:77`, `app/escala/signals.py:174`, `app/chamados/reconciliador.py:636`.

C6 exclui a duplicata carimbada. O RED da SEM respondida deve preservar O168, pois `sem_veredito_entre` deixa de devolver a linha materializada e o gate do pai usa esse predicado. O cartório também lê a resposta composta antes de tratar um fio só de duplicatas. `app/chamados/juizes.py:1630`, `app/chamados/models.py:2067–2074`, `:731–746`, `app/ponto/supra_juiz.py:723–730`, `app/ponto/services/cartorio.py:1950–1966`.

**A pergunta de mérito do dossiê já foi respondida.** DESENHO-SEIS-0312-1750 item 4 manda o mérito administrativo continuar efetivo no C6 após a saída da SEM. O veto atual continua sendo evidência de implementação pendente. `app/docs/PROMPTS.md:3435`, `app/docs/RELATO.md:2074`, `app/chamados/services/fio.py:1567–1576`, `:1620–1627`.

**A cópia contradiz o dado de DIA ainda em voo.** Documenta pouso c25 em 10/12 no merge `1bed50241`, e a função do juiz consta na fonte. A sobreposição histórica com `models.py` está no relato. O diretório não tem metadados Git para conferir ancestralidade [nao verificado]. `app/docs/BACKLOG.md:1913`, `app/docs/RELATO.md:1222–1223`, `:3284`, `app/ponto/turnos.py:3079`.

**MEDIR ANTES.** O corte exige colaboradores e dias medidos. Os 486 grupos e 848 excedentes são do levantamento de 10/11, anterior à sonda pela classe elegível D8. `CLAUDE.md:225–230`, `app/docs/BACKLOG.md:2652`, `app/docs/PROMPTS.md:2052`.

## 12/12 15:01 · sessao 7a10e2bfc5cf · [nome]-NA-IMPRESSAO · leitura · origem=Code

RESUMO: achado | proximo: medir o resíduo pós-RAZAO | onde: app/ponto/services/cartorio.py:1656

### 1. Já faz?

**O casador faz D1. A impressão ainda não registra essa decisão.** A [nome]-NAO-DESFAZ-O-PAPEL pousou em 18/11. Quando a guarda antiga tiraria a batida do marco que lhe coube, `_protegida_da_guarda` preserva o casamento se a batida estiver a até 90 min do próprio marco e a mais de 15 min da dona do marco vizinho. A exceção roda no alinhamento por papel e na programação dinâmica. [app/docs/RELATO-ARQUIVO.md:48533] [app/escala/utils.py:515] [app/escala/utils.py:600] [app/escala/utils.py:679] [app/escala/regua_defesa.py:387] [app/escala/orfa_classe.py:16] [nao verificado]

**A RAZAO-DA-SOBRA, `c45e9d33a`, deu à passada ordinária um motivo para relavrar o estoque anterior à versão 5.** Desde a comp 11, `versao_para` entrega `5` pela janela da empresa e `impressao_insumos` inclui `regra:5`, inclusive em dias sem D1. Quando a diferença de versão rompe a igualdade do hash e a célula passa pelas demais guardas, `julgar_colab` usa a grade atual e a porta `carimbar` grava a nova impressão junto com a lavra. A convergência desse estoque em produção está [nao verificado]. [app/docs/RELATO.md:1753] [app/ponto/services/cartorio.py:161] [app/ponto/services/cartorio.py:284] [app/ponto/services/cartorio.py:528] [app/ponto/services/cartorio.py:1604] [app/ponto/services/cartorio.py:1651] [app/ponto/services/cartorio.py:2211]

**A lacuna permanece com a versão 5 fixa.** O cartório monta a grade, monta a ata e calcula a impressão sem o resultado D1. Se o carimbo já coincide e o dia passa pelas guardas anteriores, o ramo normal conta `pulados` e sai, salvo as exceções de ponta sem par. `razoes_orfas` descreve sobras. Um par preservado pode deixar zero órfãs, como no caso das 11:31. [app/ponto/services/cartorio.py:1365] [app/ponto/services/cartorio.py:1606] [app/ponto/services/cartorio.py:1631] [app/ponto/services/cartorio.py:1656] [app/escala/utils.py:1048] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:29]

### 2. Quanto afeta?

A autópsia de **17/11** registrou **37 dias** na classe rajada/intervalo. A sombra de **18/11**, após a cura do casador, registrou **7 dias** nessa classe, de intervalo curto S→E. A medida é da classe histórica. Dias e colaboradores ainda pulados com ata ou veredito divergente após a RAZAO, e eventual dinheiro errado já exportado atribuível a esta lacuna, estão [nao verificado]. [app/docs/RELATO-ARQUIVO.md:44782] [app/docs/BACKLOG.md:2870]

**Menor sonda de leitura.** Em uma base e relógio fixos, chamar `ponto.services.cartorio.julgar_colab` com `apply_=False`, primeiro na passada ordinária e depois com `forcar=True` apenas para expor a proposta dos dias que a igualdade do hash pulou. Observar em memória `_protegida_da_guarda` no casamento efetivo de `_match_marcos`, o hash e o motivo da saída, a ata do ato e o retorno de `veredito_que_a_lavra_escreve`. Comparar com o gravado e aplicar `houve_fato_novo` desde `julgada_em`. Reportar separadamente dias que a passada ordinária já alcança, dias ainda pulados com diferença na ata D1 e, entre estes, divergências de veredito. O **0** é a meta do contador após convergência. [app/ponto/management/commands/processar_cartorio.py:25] [app/ponto/services/cartorio.py:383] [app/ponto/services/cartorio.py:1006] [app/ponto/services/cartorio.py:1642] [app/ponto/services/cartorio.py:1689] [app/ponto/services/cartorio.py:1785] [app/ponto/portas/celula.py:1139] [app/docs/BACKLOG.md:2868]

**Universo e unidade.** Empresas 2, 3 e 4, lote ordinário completo de `CelulaDia` com `data < hoje`, sem filtro de situação do colaborador. Manter a janela de batidas vizinhas do cartório. Contar uma vez por `(colaborador, data de início do turno)` e totalizar colaboradores distintos. No resíduo entram células já julgadas, sem fato novo, em competência aberta e `>= 2026-11` pela janela da empresa. Excluir células entregues ou fechadas, batidas retratadas, `nunca_bateu`, dias sem proteção D1 efetiva e o ensaio de pontas do intervalo livre. [app/config/crons.py:17] [app/config/crons.py:616] [app/ponto/management/commands/processar_cartorio.py:44] [app/ponto/services/cartorio.py:1352] [app/ponto/janelas.py:72] [app/folha/export.py:702] [app/escala/models.py:1847] [app/docs/LEIS.md:117] [app/ponto/turnos.py:3001] [app/ponto/services/cartorio.py:1425] [app/escala/utils.py:1798] [app/escala/utils.py:1849]

### 3. Cabe na origem?

**Cadastro não corrige esse carimbo.** D1 depende das batidas observadas e da ocupação dos marcos. A opção simples para resíduo abaixo de dez colaboradores, sem dinheiro errado já exportado, é a lista ao DP prevista na ENTRADA-DE-OBRA. Se a medida justificar obra, a menor mudança é expor os pares que o casador já preservou e acrescentar uma parte opcional ao hash existente, só no horizonte aprovado e só quando houver par. Uma linha em `carimbar` chega depois do `continue`. A parte opcional cabe em `impressao_insumos`, mas a grade ainda precisa entregar a decisão. [CLAUDE.md:167] [CLAUDE.md:225] [app/escala/utils.py:600] [app/escala/utils.py:698] [app/ponto/services/cartorio.py:484] [app/ponto/services/cartorio.py:1656] [app/ponto/services/cartorio.py:2211]

### 4. Se a medida justificar obra

- **Origem e RED mínimo.** A ausência está na chamada de `impressao_insumos` do ramo normal. Usar 11:31 em S11:00, com 12:23 dona de E12:00, e sem ponta sem par. Semear ata anterior ao D1 com hash válido **da versão 5**, congelar os demais insumos e chamar `julgar_colab` ordinário. Hoje o caso cai em `pulados`. Com a parte opcional, deve relavrar e acender o marco. A segunda passada deve pular. Controles mínimos são 11:29 sem D1, a mesma geometria abaixo do piso com impressão byte a byte e os cinco golden O219, sem novo bump. O RED está especificado, com execução [nao verificado]. [app/ponto/services/cartorio.py:1631] [app/ponto/services/cartorio.py:1656] [app/ponto/services/cartorio.py:2211] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:29] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:38] [app/ponto/tests/test_o219_versao_da_regra.py:100] [app/docs/BACKLOG.md:2868]
- **Censo do D1.** Uma definição e dois leitores diretos, papel e DP. Seis chamadas de produção de `_match_marcos` nesta cópia, quatro em `escala/utils.py` — consulta de marco, grade simples, ensaio de pontas e grade por turno —, uma no detector e uma na Zona 5 do motor. Preservar o contrato desses leitores. [app/escala/utils.py:515] [app/escala/utils.py:603] [app/escala/utils.py:686] [app/escala/utils.py:440] [app/escala/utils.py:818] [app/escala/utils.py:1798] [app/escala/utils.py:1849] [app/chamados/detector_anomalias.py:200] [app/ponto/motor_calculo_v2.py:3353]
- **Censo da impressão.** `impressao_insumos` produz o hash para dois leitores, `nunca_bateu` e ramo normal, que comparam e passam o valor a `carimbar`. A porta é o único gravador encontrado do hash calculado. `desfazer_julgamento_da_futura` lê para a trilha e limpa. Leitores externos encontrados são o snapshot O118, o snapshot de `celula_veredito_velho` e a foto de feriado do posto. `lavrar_status_competencia` lê indiretamente pela comparação de `julgar_colab`. A porta unitária e o comando ordinário já delegam ao mesmo serviço. [app/ponto/services/cartorio.py:500] [app/ponto/services/cartorio.py:1474] [app/ponto/services/cartorio.py:1541] [app/ponto/services/cartorio.py:1631] [app/ponto/services/cartorio.py:2211] [app/ponto/portas/celula.py:1340] [app/ponto/portas/celula.py:1358] [app/ponto/portas/celula.py:1374] [bin/snapshot_o118_col221.py:18] [app/ponto/management/commands/celula_veredito_velho.py:131] [app/colaboradores/services/feriado_do_posto.py:430] [app/ponto/management/commands/lavrar_status_competencia.py:56] [app/ponto/services/cartorio.py:2481] [app/ponto/management/commands/processar_cartorio.py:68]
- **Arquivos e cruzamentos.** O perímetro proposto é `app/escala/utils.py`, `app/ponto/services/cartorio.py` e um RED em `app/ponto/tests/`. `cartorio.py` é o cruzamento com a DIA. O BACKLOG da cópia registra **DIA c25 pousada em 10/12 às 15:54**, merge `1bed50241`. Revalidar o caso noturno nessa base. `chamados/juizes.py` fica fora do perímetro, assim como motor e `turnos.py` da PAR e `fechamento.py` da FOLHA e da PREVISTO-ZERADO. Ancestralidade Git do hash informado [nao verificado]. [app/escala/utils.py:1849] [app/ponto/services/cartorio.py:1631] [app/docs/BACKLOG.md:1913] [app/docs/RELATO.md:1232] [app/docs/RELATO.md:1256] [app/docs/RELATO.md:1126] [app/docs/BACKLOG.md:1521]

### 5. Perguntas de lei

**Zero abertas neste escopo.** A L-124 dá a regra da foto e o horizonte padrão. L-092 e L-113 tratam de exportada e fato novo. O piso específico do marcador vem do aval de **18/11 às 19:25**, que fixa `2026-11`, comp 10 FOTO e impressão byte a byte abaixo do piso. A baixa da simulação do item 1, exigida antes de construir, está [nao verificado]. [app/docs/LEIS.md:125] [app/docs/LEIS.md:145] [app/docs/LEIS.md:155] [app/docs/PROMPTS.md:2581]

O D1 das 18:00 foi substituído pelo corte das 19:50, que define o par protegido. A L-032 rege o intervalo cadastrado e a L-125 rege o fecho de cluster pela ata. A condição a imprimir vem do D1 corrigido. Como transportar o par até o hash é decisão técnica. [app/docs/CORTES.md:601] [app/docs/CORTES.md:609] [app/docs/LEIS.md:80] [app/docs/LEIS.md:146] [app/docs/BACKLOG.md:2868]

**MEDIR ANTES** | A versão 5 já aciona a relavratura elegível do estoque anterior. O resíduo que justificaria outra obra está [nao verificado]. [app/ponto/services/cartorio.py:161] [app/ponto/services/cartorio.py:1656] [CLAUDE.md:225]

## 12/12 15:01 · sessao dbcd530b4abb · - · - · origem=Ronald (tmux)

A sonda mínima chama `chamados.services.fio.grupos_de_colisao()` em uma transação de leitura. Conte grupos e `Σ(n−1)` no universo retornado e, depois do fecho, entre membros de disputas abertas. O agrupador exclui conversas e vias fora do fato, requer membro da chave no horizonte de 21/09/2026 e admite vizinhos que ficam fora da chave de índice. O agrupador mede colisão de identidade, enquanto C6 decide a vitalidade. `app/chamados/services/fio.py:1924`, `app/chamados/services/fio.py:2428`, `app/chamados/services/fio.py:2447`, `app/chamados/services/fio.py:2470`, `app/chamados/services/fio.py:2503`, `app/chamados/models.py:2920`, `app/chamados/services/pergunta_no_app.py:45`

Para medir D8, use `universo_do_grupo(pks)`, selecione fechos BATIDA COM/SEM com um único ID de episódio e confirme dia válido e comum via `dia_do_turno_da_linha`. A ausência de dia ou uma ponte ambígua fica fora da prova. Conte grupos provados e PKs SEM, sinalize mérito com `merito_perdedor(universo, uma_COM)` e preserve a distinção entre exposição e elegibilidade de escrita por horizonte e competência. Para o badge, interseccione os PKs SEM com `consulta_do_app(colab, agora=t)['pendentes']`, por colaborador afetado. É a contagem de linhas atualmente no badge, com impacto total pós-cura [nao verificado]. `app/chamados/services/fio.py:1567`, `app/chamados/services/fio.py:2049`, `app/chamados/services/fio.py:2131`, `app/chamados/services/fio.py:2428`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:275`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/pergunta_no_app.py:133`

O registro de 10/11 às 15:0x é de **486 grupos e 848 excedentes em disputas abertas**. A chave histórica `(disputa_id, data_evento, motivo)` vem do dossiê raspado que cita `/tmp/par2.py:4`, fonte ausente da cópia [nao verificado]. A idade exata da pergunta segue [nao verificado] pelo O326. A sonda pode rotular separadamente idade do fato pelo juiz e idade da disputa pela abertura. Volume D8, idades e efeito atual dos contadores [nao verificado]. `app/docs/BACKLOG.md:2652`, `app/docs/PROMPTS.md:2052`, `app/docs/BACKLOG.md:1846`, `app/chamados/models.py:1930`, `app/chamados/services/fio.py:2131`

O `dry-run` de `dedup_perguntas_fato` tem corte padrão em 24/08/2026 e total principal limitado a `plano['retrata']`. A chamada direta preserva a classe D8 ainda intocada na medida. `app/chamados/management/commands/dedup_perguntas_fato.py:42`, `app/chamados/management/commands/dedup_perguntas_fato.py:82`

A questão de mérito do dossiê já foi respondida no DESENHO-SEIS-0312-1750 (4). O C6 deve preservar o efeito da decisão administrativa quando a SEM sai. O BACKLOG da cópia também marca DIA pousada no c25 de 10/12, commit `1bed50241`, em conflito com o enunciado. O bloqueio de `models.py` aparece no relato pactual de 08:00, correspondente ao anexo. Ancestralidade Git na cópia [nao verificado]. `app/docs/RELATO.md:2074`, `app/docs/PROMPTS.md:3435`, `app/docs/BACKLOG.md:1913`, `app/docs/RELATO.md:3284`

## 12/12 15:00 · sessao 0fcb12da2233 · - · - · origem=Ronald (tmux)

A D8 segue aberta na cópia. `canonica_do_grupo` elege por resposta e PK, e `plano_de_retratacao` mantém a SEM intocada nos dois sentidos. A porta existente já trava, grava `duplicata` e referencia o PK canônico. E1 e E4d forneceram a infraestrutura. A RAZÃO pousou em `c45e9d33a` e trata de classificação de sobras e turno aberto. `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1591`, `app/chamados/services/fio.py:1821`, `app/docs/BACKLOG.md:2528`, `app/docs/BACKLOG.md:837`, `app/docs/RELATO.md:1753`, `app/docs/CORTES.md:659`

Zero perguntas de lei abertas. O dossiê histórico ainda perguntava como preservar a efetividade de `admin_decidiu` com resposta na SEM. D8 determina qual linha sai, E1-V9 protege o mérito pela recusa, O168 protege resposta sem veredito e L-130 define resposta. O corte DESENHO-SEIS-0312-1750 (4) respondeu em 03/12. A decisão administrativa segue efetiva depois da saída da SEM pelo C6. O código ainda tem o veto anterior, então este caso requer RED de efeito efetivo, além do RED da resposta comum. `app/docs/BACKLOG.md:2652`, `app/chamados/services/fio.py:1567`, `app/docs/BACKLOG.md:1606`, `app/docs/LEIS.md:151`, `app/docs/PROMPTS.md:3435`, `app/docs/RELATO.md:2074`

MEDIR ANTES. A medida de 10/11 é 486 grupos e 848 excedentes de disputas abertas pelo agrupamento histórico. A regra viva exige colabs e dias medidos, e o encaminhamento de 06/12 prescreve começar pela medida. A sonda chama `grupos_de_colisao()`, separa BATIDA COM+SEM com um episódio provado pelo dia do turno e reporta grupos, excedentes SEM, colabs e colab-dias. `consulta_do_app(colab)` mede quais PKs SEM já compõem os pendentes do badge. A data do fato dá idade do fato, e o nascimento da pergunta permanece [nao verificado]. `app/docs/PROMPTS.md:2052`, `CLAUDE.md:225`, `app/docs/PROMPTS.md:3611`, `app/chamados/services/fio.py:2447`, `app/chamados/services/fio.py:1971`, `app/chamados/services/pergunta_no_app.py:64`, `app/chamados/services/pergunta_no_app.py:133`, `app/docs/BACKLOG.md:1846`

## 12/12 14:59 · sessao 975f5e3d588c · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: renovar a leitura sob trava, preservar o contrato do fecho e do lote e recortar ao D2 | onde: app/chamados/services/materializacao.py:2589

## Bloqueios

1. **A trava é retomada, mas a data pode vir da foto anterior.** O seletor consulta `_data_em_disputa`, que chama `data_do_fato_de`. Essa função guarda `_dfd_memo` na âncora. O plantador chama `refresh_from_db()` na mesma instância e roda o seletor de novo com o memo intacto. Em memória, mudei o dia do chamado de 28 para 29 entre as leituras. A releitura continuou liberando o plantio e só acusou `DATA_EM_DISPUTA` depois que removi o memo. A brecha também alcança a próxima iteração da validação após o commit da saída. `app/chamados/services/materializacao.py:176`, `app/chamados/services/materializacao.py:2406`, `app/chamados/services/materializacao.py:2588`, `app/chamados/services/fio.py:75`, `app/chamados/services/fio.py:94`, `app/chamados/services/validacao.py:770`.

2. **O veto de C7 mudou o contrato de chamadores que ainda tratam o ato como concluído.** `fechar` agora pode devolver `False` por colisão em qualquer fecho inteiro, inclusive no desligamento, antes de carimbar as mudas. O desligamento ignora o retorno e segue para os chamados. O comando `encerrar_perguntas_com_fato` soma uma fechada mesmo com esse `False`. `remover_motivo` também devolve `estado='fechada'` sem ler o retorno. A cauda do plantio foi corrigida e usa o booleano real. `app/chamados/models.py:2281`, `app/chamados/models.py:2296`, `app/colaboradores/services/desligamento.py:201`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89`, `app/chamados/models.py:2514`, `app/chamados/services/materializacao.py:2318`.

3. **A separação do commit da saída retirou o rollback do item comum da classe A.** O `atomic` externo saiu para todos os itens. Contraexemplo por leitura: uma âncora comum é validada, o `atomic` interno termina e a consulta do lote granular falha antes do plantio. A validação já ficou gravada. No caminho anterior, o `atomic` do item ainda cobria a chamada inteira. O caso que exige preservar a saída antecipada tem a fronteira correta, mas a remoção foi mais ampla. `app/chamados/services/validacao.py:859`, `app/chamados/services/validacao.py:908`, `app/chamados/services/validacao.py:921`, `app/chamados/services/validacao.py:1247`, `app/chamados/services/materializacao.py:2634`.

4. **O diff executa devolução de validação além do D2.** O aval distingue carimbo D2 e reabertura da recusada D3. O lote granular e o passivo chamam a devolução em `COLISAO` sem terminal, inclusive em colisão diurna. A porta zera autor e instante da validação e grava `DEVOLUCAO`, conservando a resposta. `reabrir=False` evita reabrir a disputa inteira, mas a pergunta volta ao admin. O teste das 17h exige esse efeito. `app/docs/PROMPTS.md:2161`, `app/chamados/services/materializacao.py:2596`, `app/chamados/services/passivo_validado.py:626`, `app/chamados/services/validacao.py:313`, `app/chamados/services/validacao.py:330`, `app/chamados/tests/test_a27_recusa_com_dono.py:58`.

## Os quatro pontos do c24

| Ponto | Verificação na origem |
|---|---|
| Colisão sob a trava do plantio | **Parcial.** A chegada de uma E reutilizável na tomada da trava adia a S para o lote comum. O teste exige `validar → plantar saída`. Uma mudança do dia do chamado pode escapar pela leitura memorizada do bloqueio 1. `app/chamados/services/materializacao.py:2571`, `app/chamados/services/materializacao.py:2588`, `app/chamados/services/validacao.py:844`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:866`. |
| Veto único de fecho | **Presente na porta.** Chamar `fechar` diretamente com D2 e irmã pronta deixa `fechada_em` vazio. Beco e cauda consultam o mesmo critério. Faltou ajustar o contrato dos chamadores do bloqueio 2. `app/chamados/models.py:2090`, `app/chamados/models.py:2281`, `app/chamados/services/becos.py:56`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1107`. |
| Rollback pelo lote selado | **Coberto para a colisão.** O teste passa pelo POST web, grava a ocorrência da âncora e injeta a exceção. Exige a mesma exceção, a S preservada e a ocorrência e a validação revertidas. O teste web usa transações em memória. Há prova Django para serviço direto e Fio. `app/chamados/views_cobrar.py:279`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:849`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:856`, `app/chamados/tests/test_a27_recusa_com_dono.py:562`. |
| Irmã preservada | **Coberta no cenário do RED.** Com irmã distante pronta e pai resolvido, o veto mantém a disputa aberta e o `Regularizar` ainda planta a irmã. O teste também chama o fecho direto. Para carimbo `data_hora`, a preservação depende de a colisão continuar detectável no espelho, pois C7 a recalcula. `app/chamados/services/materializacao.py:2467`, `app/chamados/services/materializacao.py:2474`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1105`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1116`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1162`. |

## Os 20 do c26 e os mutantes

- **1–6.** Ajustes de dublê. O teste C7/tranca isola a colisão com veto falso. Os cinco do mensal carregam o corpo real de `batida_reutilizavel`. **7.** Mudança de produção e prova mais forte. A classe volta a ser lida a cada aquisição da trava, e o A3 roda a ação real e exige zero carimbos, motivo específico e decisões intactas. `app/chamados/tests/test_e4b_c4v14_memoria.py:40`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:99`, `app/chamados/services/validacao.py:770`, `app/chamados/services/validacao.py:790`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:752`.
- **8–10, 12–13.** Declaração de delegação ao S148, permissões pontuais no selo de vitalidade, contagem 87→88 por uma asserção adicional, vocabulário da recusa e captura de variáveis por iteração. **11.** Mudança de produção para releitura integral e decisão composta. **14–20.** Mudança nos dois consumidores da data, com os tetos e o registro por sítio preservados. `app/chamados/services/materializacao.py:2484`, `app/chamados/tests/test_contract_leitores_vitalidade.py:136`, `app/chamados/tests/test_e4_backfill_porta_c3.py:357`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:32`, `app/chamados/services/validacao.py:79`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:591`, `app/chamados/services/validacao.py:924`, `app/core/tests/test_medida_turno_do_par.py:531`, `app/ponto/tests/test_contract_no_batida_date.py:467`.
- **A inversão de `pode_fechar()` no A27** é sustentada pelo requisito de preservar a irmã. O outro teste A27 passa a executar C7 real, com `fio_vivo` dublado, para isolar o veto. `app/chamados/tests/test_a27_recusa_com_dono.py:539`, `app/chamados/tests/test_a27_recusa_com_dono.py:672`, `app/chamados/models.py:2089`.
- **m1/m2** têm asserções estruturais pertinentes à proibição de novos sítios de data civil. A morte nas catracas, por si, não prova a distinção véspera/próprio dia, que tem teste próprio com a mesma distância S148. **m3** tem asserção de negócio: a âncora que deixou a classe A jamais recebe o carimbo, mesmo transitório. **m4** tem asserção estrutural contra leitura crua, com a divergência efetiva entre ato e coluna fora dessa prova. A execução dos quatro patches originais fica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:532`, `app/ponto/tests/test_contract_no_batida_date.py:467`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:831`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1170`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:357`.
- **Mutante que sobreviveu.** Zerei `resposta_esperada` em memória após o plantio antecipado, deixando a próxima iteração aceitar um texto novo que ainda caiba na classe A. Os 47 testes D2 passaram com essa mutação. A candidata passou 58 testes sem banco nos módulos D2 e mensal. `app/chamados/services/validacao.py:796`, `app/chamados/services/validacao.py:801`, `app/chamados/services/validacao.py:852`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:628`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:171`.

## Autoridades, escopo e leitores

- **Limites civis.** O helper gera meias-noites locais e a comparação só pergunta se o instante cai no intervalo de D+1, com fim exclusivo. Para a batida real, D vem do T1. Para a resposta `hora`, D vem de `data_evento` ou do contexto declarado, a mesma origem que monta o slot. Esse ramo não consulta diretamente a célula. A lâmpada da célula é a autoridade separada que autoriza gravar `fato_ocupado`. `app/ponto/turnos.py:2220`, `app/ponto/turnos.py:3079`, `app/chamados/services/materializacao.py:635`, `app/chamados/services/materializacao.py:710`, `app/chamados/services/materializacao.py:2432`, `app/chamados/models.py:3703`, `app/chamados/juizes.py:1039`.
- **Escopo e escrita.** Há um predicado novo de elegibilidade e preservação para C7, que delega a colisão ao S148. O `except BaseException` novo relança a falha técnica em todos os ramos do plantio. A lavra estrita também relança no ramo D2. Carimbo, validação e fecho passam pelos escritores existentes. Nenhum arquivo em `app/docs` aparece nos diffs fornecidos. A identidade do commit por Git fica [nao verificado]. `app/chamados/services/materializacao.py:2267`, `app/chamados/services/materializacao.py:2399`, `app/chamados/services/materializacao.py:2463`, `app/chamados/veredito_lavrado.py:274`, `app/chamados/models.py:3703`, `app/chamados/services/validacao.py:318`, `app/chamados/models.py:2340`.
- **Quem mais lê.** C7 alcança explicador, relatório, reconciliador, competência trancada, callback e Vigia do beco. O lote classe A também atende à tela e ao chat. Os chamadores com comportamento antigo incompatível com o novo retorno estão no bloqueio 2. `app/chamados/services/explicador.py:183`, `app/chamados/relatorios_disputa.py:26`, `app/chamados/reconciliador.py:1394`, `app/chamados/services/competencia_trancada.py:227`, `app/chamados/signals.py:251`, `app/chamados/management/commands/fechar_becos_disputa.py:39`, `app/chamados/views_cobrar.py:405`, `app/core/views_ia.py:181`.
- **Fila da base.** `fato_ocupado` antigo continua classificado como identidade e fora do censo de carimbos desfazíveis que Relavra e Vigia consultam. A proteção D2 na escrita não corrige o acervo. O fallback civil interno do T1 para batida sem turno reclamante também já existia. Com esse dia devolvido, o novo teste de D+1 não reconhece a batida como saída da véspera. `app/chamados/models.py:3038`, `app/chamados/services/relavra_via.py:171`, `app/chamados/services/vigia_fio.py:821`, `app/ponto/turnos.py:3080`, `app/ponto/turnos.py:3114`, `app/chamados/services/materializacao.py:2455`.

## Folha e competência exportada

**O diff pode mudar o insumo da folha.** A ordem nova permite gravar e comitar a S antes da E da âncora. A S passa por `registrar_batida` com o dia do turno e agenda o recálculo da competência no commit. O mensal lavra `FechamentoMensal` e `DiaPago`, e o exportador lê o mensal gravado. A competência exportada guardada passa pela guarda existente. Onde a relavra é admitida, o cálculo pode mudar o gravado e publicar a diferença. O passivo também tem a porta explícita de regeneração em exportada quando houve plantio. Nenhum valor, rubrica ou alteração efetiva de competência exportada foi demonstrado para os casos do anexo. `app/chamados/services/validacao.py:842`, `app/chamados/services/materializacao.py:1702`, `app/ponto/registro_batida.py:230`, `app/ponto/services/fechamento.py:2191`, `app/ponto/services/fechamento.py:1079`, `app/ponto/services/fechamento.py:1425`, `app/ponto/services/fechamento.py:1522`, `app/folha/export.py:825`, `app/chamados/services/passivo_validado.py:529`.

A volta intermediária `x_volta_c28.txt`, o laudo original `x_verif_c24_r.md`, a inteira de 20.010, o contador em produção e o desfecho de col999 e #56641 ficam [nao verificado].

_12784 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
