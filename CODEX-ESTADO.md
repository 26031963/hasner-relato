# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 14:57** · publicado em **11/12/2026 14:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 11/12 14:57 · sessao 08a305e39ea2 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Implementei uma pauta por colaborador, vínculo e piso. A competência aparece no texto da primeira emissão. Se o cadastro continuar abaixo do mínimo em dia posterior ao fechamento local, a mesma PK volta a ficar viva, com trilha e contador relavrado. [fabrica_da_celula.py](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/chamados/services/fabrica_da_celula.py:464) · [services.py](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/pautas/services.py:304)

**Validação bloqueada na pista Django.** O comando dos dois módulos parou no import de `django.core`. A execução isolada com dublês registrou três falhas esperadas na c9 e oito verificações passando com a cura. A suíte Django e os dados de produção ficam [nao verificado]. Os resultados, os diffs dos mutantes e a mensagem de commit estão no [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/r.md:1). [manage.py](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/manage.py:11) [nao verificado]

**m1** recoloca a competência no prefixo. O teste contou 2 cabeças e esperava 1. [teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:272) [nao verificado]

```diff
-            prefixo = f'{motivo} [vínculo #{vinculo.pk}]'
+            prefixo = f'{motivo} [vínculo #{vinculo.pk}, competência {mes:02d}/{ano}]'
```

**m2** deixa a cabeça fechada seguir para a primeira emissão. O teste contou 2 cabeças e esperava 1. [teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:287) [nao verificado]

```diff
-            if fechada is not None:
-                reacender_pelo_sistema(fechada, motivo=motivo, dia=atual.data)
-                return
```

**m3** remove a guarda da data civil. `vivas().exists()` devolveu `True` quando o teste esperava `False`. [teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:309) [nao verificado]

```diff
-    if fechamento is None or dia <= timezone.localdate(fechamento):
+    if fechamento is None:
```

## 11/12 14:55 · sessao c5290593a44a · - · - · origem=Ronald (tmux)

- Os 23 skips são dos selos de dois aliases. `FolhaOnlineAliasesC56Test` tem 22 e `TravaEntregaAliasesC56Test` tem 1. A condição real é a presença de `calendario` em `settings.DATABASES`. A flag no texto do skip ativa esse alias quando `ci_tenants` é carregado. A CI canônica declara apenas `default`. `x_recorte_c57.log:336–357,669,2053`; `app/ponto/tests/test_folha_online_defasagem.py:45–51,766–770`; `app/config/settings/ci.py:6–19`; `app/config/settings/ci_tenants.py:8–18`.

- **(a) Integração recomendada.** Declarar os dois bancos PostgreSQL no próprio `config.settings.ci`, com nome do alias de teste derivado do `REGUA_DB` e sufixo distinto. Manter `MIGRATE=False` no alias de fixtures e fazer as classes exigirem os dois aliases. O custo inclui provisionar, clonar e descartar o banco extra e executar os 23 corpos na inteira e no pre-push. Há teste com `databases = '__all__'`, então recortes sem os selos também podem provisionar o alias. Tempo e espaço reais [nao verificado]. `app/config/settings/ci.py:6–19`; `app/config/settings/ci_tenants.py:11–18`; `app/chamados/tests/test_painel_colab_lixo.py:7–8`; `bin/regua.sh:168–169`; `bin/pre-push.sh:186–188`; `x_recorte_c57.log:331–334`.

- **(b) Perfil explícito na porta.** Declarar uma opção fechada no parser do `bin/suite.sh` e repassá-la ao executor da VM e aos lançadores das duas pistas, com identificação no log. Hoje `--settings` é recusado nas extras, `-v 2` desvia à VM, a VM fixa CI e a pista recebe SHA, paralelismo e labels. A obra seria de instrumento e pousaria por conta própria. `bin/suite.sh` é `bin/` comum. `bin/pista_certifica.sh`, caso tocado, é cláusula pétrea. Custo de transporte, selos de host, operação e um job adicional se a íntegra mantiver um alias. `bin/suite.sh:196–212,232–253,554–555,665–669,890–896`; `bin/codex_pergunta.sh:293–302`; `CLAUDE.md:225–227,239–245`; `.claude/skills/raias-e-pouso/SKILL.md:46–49,67–72`; `.claude/skills/fila-e-dossie/SKILL.md:36`.

- **(c) Prova focal antes da integração.** Para executor autorizado, usar o mesmo checkout, ambiente PostgreSQL isolado e a trava canônica, com `C56_DOIS_ALIASES=1 python manage.py test ponto.tests.test_folha_online_defasagem.FolhaOnlineAliasesC56Test ponto.tests.test_folha_online_defasagem.TravaEntregaAliasesC56Test --settings=config.settings.ci_tenants --parallel 1 --noinput -v 2`. Colher RED por asserção de negócio no mutante, verde e recibo do recorte. O custo é um job de dois bancos e 23 casos por revisão sob prova. Há precedente de settings separados para control-plane e de runner com settings alternativo sob a trava. A certificação de pouso exige a inteira. `app/config/settings/ci_tenants.py:8–18`; `bin/trava_teste.sh:14–19,35–42`; `bin/regua_relogio.sh:43–55`; `bin/pre-push.sh:186–199`; `.claude/skills/suite-e-pistas/SKILL.md:44–45`; `CLAUDE.md:22–30`.

- O log comprova recorte vermelho. O certificado mecânico da inteira usa `Ran = Found − podados` e rc do processo, sem exigir a execução das asserções de um caso skipped. Até a prova em dois aliases, ficam [nao verificado] o isolamento real, a contenção, a inteira, L‑114, sombra/DIFF, reversão, hashes e produção. `x_recorte_c57.log:1–2,336–357,669,2051–2053`; `bin/pista_certifica.sh:8–13,107–115`; `x_r_construtor_c57.md:101,105–112`.

## 11/12 14:54 · sessao 28e605ebe3e0 · - · - · origem=Ronald (tmux)

Dos quatro FAIL de `GuardaReconciliadorTest`, dois são regressões no apoio de testes preexistentes e dois exibem perda de uma escrita feita pelo consumidor. `x_recorte_c57.log:1805`, `:1831`, `:1862`, `:1893`. [nao verificado]

- **`test_A2_evento_celula_absolveu_exclui_validada_apos_selecao` e `test_RED_prefetch_velho_esconde_validacao_so_na_sequencia`.** O diff mudou `trava_do_colaborador(_cid)` para `trava_do_colaborador(colab)`. A trava aceita ambos e deriva o alias da instância. O espião do teste compara o argumento bruto com um PK, então a validação interposta jamais roda. Isso explica a candidata ainda selecionada e `interposta=[]`, respectivamente. A chamada antiga casava com o espião por leitura. Execução na base [nao verificado]. `fe593083e:app/chamados/reconciliador.py:732`, `app/chamados/reconciliador.py:734`, `:740`, `app/chamados/models.py:3151`, `:3186`, `:3207`, `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:54`, `:344`, `:404`, `x_recorte_c57.log:1828`, `:1919`.
- **`test_A2_evento_orfa_entrega_coluna_nula_e_resposta_none` e `test_A2_evento_orfa_usa_foto_anterior_a_validacao`.** Alcançar a asserção em `:355` prova que a porta real retornou `True`, recebeu `None` na resposta e deixou a instância materializada. A releitura no banco trouxe via vazia. O diff deslocou fábrica e ponta pequena do segundo `atomic` para o mesmo `atomic` em que a órfã recebe o carimbo. A fixture tem o turno encerrado e usa o limite positivo padrão. Os dois traces do mesmo colaborador terminam em `_state` sobre o inteiro do motor, falha capaz de desfazer o carimbo pela fronteira transacional nova. A associação individual de cada traceback a um dos testes paralelos fica [nao verificado]. A base isolava a etapa de reconciliação antes da ponta e aceitava PK no crédito. Resultado da base [nao verificado]. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:146`, `:332`, `:345`, `:355`, `:426`, `:458`, `app/colaboradores/models.py:82`, `app/chamados/reconciliador.py:1684`, `:1697`, `:1883`, `app/ponto/services/ponta_pequena.py:49`, `:98`, `app/ponto/services/credito_parcial.py:26`, `fe593083e:app/chamados/reconciliador.py:1634`, `:1644`, `:1650`, `x_recorte_c57.log:382`, `:426`, `:428`, `:472`, `:1857`, `:1888`.

Para c58, normalize o argumento só na comparação do espião e encaminhe-o intacto à trava real. Ajuste as âncoras AST que esperam literalmente `transaction.atomic()` e `trava_do_colaborador(_cid)` e mantenha o RED de ordem SQL, releitura da validação e savepoint com erros de asserção de negócio. **Frase final:** “A validação interposta chega à releitura sob a trava do colaborador do ato.” `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:54`, `:72`, `:86`, `:94`, `:102`, `:338`, `:404`, `:448`, `app/chamados/tests/cortes_f2_f9_apoio.py:96`.

Para o consumidor, corrija a perda de contexto do crédito parcial e mantenha o `atomic` que envolve os efeitos e a baixa. O catálogo e o queryset de ausências devem receber o mesmo alias. A entrada de fechamento já tem o colaborador. A API do motor usa seu PK em outros leitores e a alteração direta do motor exige aval explícito. Rode os selos da órfã com o caminho real até `decidir_eventos`, com controle de falha posterior que preserve pendência e permita retry. **Frase final:** “O carimbo, a trilha e a baixa são confirmados juntos quando a etapa conclui.” `app/ponto/services/fechamento.py:413`, `app/ponto/services/espelho.py:1200`, `app/ponto/services/credito_parcial.py:26`, `app/ponto/turnos.py:2629`, `app/ponto/motor_calculo_v2.py:1372`, `:1412`, `:1495`, `:2533`, `app/chamados/reconciliador.py:1684`, `:1701`, `:1714`, `CLAUDE.md:118`.

## 11/12 14:54 · sessao 9f987d255390 · - · - · origem=Ronald (tmux)

**Três FAIL de C20 seguem a regressão do crédito parcial.** O consumidor passou a chamar `decidir_eventos` dentro do mesmo `atomic` da reconciliação. O `AttributeError` vindo do PK inteiro desfaz as retratações e impede a publicação dos contadores. Na base, o crédito aceitava PK e a ponta pequena rodava em outro `atomic`, depois da reconciliação. A fixture cria jornada 12×36 com entrada e saída e herda limite de HE de 15 minutos. Os três traces da ponta pequena se alinham à sequência da classe, mas a associação de cada PK a um teste não aparece no log paralelo. `app/chamados/reconciliador.py:1684-1706` · `fe593083e:app/chamados/reconciliador.py:1634-1653` · `app/ponto/motor_calculo_v2.py:1372` · `app/ponto/services/credito_parcial.py:26` · `fe593083e:app/ponto/services/credito_parcial.py:23-31` · `app/chamados/tests/test_c20_juiz3_outbox.py:40,48-64,250-263` · `app/colaboradores/models.py:82-84` · `x_recorte_c57.log:569-613,689-733,735-779`.

| FAIL | Teste | Log | [nao verificado]
|---|---|---|
| `test_MORDE_consumir_2x_e_1_retratacao` | `app/chamados/tests/test_c20_juiz3_outbox.py:304` | `x_recorte_c57.log:1959,1979` |
| `test_RED_turno_fechado_pelo_recompute_o_consumidor_retrata_o_pai_e_o_furo_espera_a_celula` | `app/chamados/tests/test_c20_juiz3_outbox.py:280` | `x_recorte_c57.log:2003,2024` |
| `test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo` | `app/chamados/tests/test_c20_juiz3_outbox.py:297` | `x_recorte_c57.log:2027,2048` |

**`test_MORDE_falha_na_premissa_deixa_o_evento_do_colab_pendente` é regressão de diagnóstico.** O teste permaneceu igual. A base anotava `premissa ch=<pk> <classe>: <mensagem>` no coletor. O c57 envolve o lote em `etapa_da_celula` e relança a exceção original antes da anotação. O consumidor registra apenas `RuntimeError: juiz da premissa`. O log comprova que o evento ficou pendente com uma tentativa. Restaurar o contexto no tratamento já existente e manter o relançamento. O RED deve verificar o identificador do chamado, erro original, rollback de pai e filho e baixa dos dois eventos após retry. **Frase final:** “A falha identifica o chamado, preserva os dois eventos e o retry conclui a etapa.” `fe593083e:app/chamados/reconciliador.py:1950-1953` · `app/chamados/reconciliador.py:1693,1704-1714,2017-2022` · `app/chamados/tests/test_c20_juiz3_outbox.py:313-333` · `app/ponto/tests/test_folha_online_defasagem.py:529-585` · `x_recorte_c57.log:646-665,1982-2000`.

**`test_15_atomicidade_chamado_followup` tem injeção herdada invalidada pelo diff.** A base escrevia pelo gerente que o teste substitui. O c57 escreve pelo `QuerySet` produzido por `.using(using)`, inclusive em `default`. O receiver conserva o `atomic` abrangendo transição e nota. A asserção para no status antes da consulta que contaria as notas. Corrigir a injeção em `FollowupChamado.save` nos testes 11 e 15 e provar que atingiu a nota Defesa 1. Tirar o `atomic` no mutante deve deixar o pai resolvido e fazer o teste 15 reprovar. Preservar o selo positivo de autoria no alias. **Frase final:** “Status do pai e nota da Defesa 1 são gravados juntos, e a falha da nota reverte o status.” `fe593083e:app/chamados/services/nota.py:102-107` · `app/chamados/services/nota.py:88-90,105-112` · `app/chamados/signals.py:47-55` · `app/chamados/tests/test_signals.py:203-223,277-301` · `app/ponto/tests/test_folha_online_defasagem.py:339-361` · `x_recorte_c57.log:550-551,1929-1956`.

Para os três REDs do crédito, manter ponta pequena habilitada e chamar o consumidor real. Conferir uma retratação do pai, manutenção do furo até a lavra permitir o fecho e idempotência. O motor exige aval explícito para edição. **Frase final:** “O cálculo carrega o crédito parcial no alias do ato e a fila confirma uma única retratação.” `app/chamados/tests/test_c20_juiz3_outbox.py:270-311` · `CLAUDE.md:118-119,170-173`.

## 11/12 14:54 · sessao 31208949ffe4 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir as referencias da C5 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:541

**O método, o universo e o aceite de C2 a C5 conferem com o aval literal. O vermelho é de ancoragem.** Os quatro pontos da conferência anterior estão resolvidos no texto. A candidata ainda deve demonstrar a implementação e as provas de aceite. `x_aval.txt:1`, `x_contrato_c5.md:63–75`, `x_confere_v9_r.md:3`, `CLAUDE.md:29–32,193–207`

### 1. Âncoras contra a cópia

- **aval nao confere: a C5.3 rotula `bin/disjuntor.py:541–569` como «primitiva».** Esse intervalo contém o sentinela de parcial, as regex e a máquina de `agentes_sem_entrega`. A primitiva desse caminho e seu adaptador estão em `:493–511`. O próprio censo já cita o chamador em `:527–546`. `x_contrato_c5.md:69`, `bin/disjuntor.py:493–511,527–569`
- **aval nao confere: as referências internas de C5.3 e C5.4 ainda rotulam C2 e Contrato C como C4.** Contando do `RESUMO` do anexo, `:43` é a inclusão do wrapper na **C2**, referência que sustenta o ponto citado. `:22–29` contém os itens do **Contrato C** e o parágrafo sobre o RELATO. A C4 está em `:57–60`. Corrigir os rótulos e usar `:60` onde a remissão for à regra de censo da C4. `x_contrato_c5.md:20–29,33–44,57–60,71,73`
- **Aval literal, C2 e C4.1.** Os três endereços históricos do aval têm correspondência na cópia. B3 incremental está em `:967–997,1051–1055`, `_b3_codigo()` em `:920–922` delega a `_codigo()` em `:479–490` e `_cache_do_dia` está em `:4457–4475`. Conferem também a porta do laudo, o ESTADO, o CLI do piso e o filtro de ID real. `x_aval.txt:1`, `bin/disjuntor.py:463,479–490,920–922,967–997,1051–1055,2745–2761,2798–2815,3936,4306,4457–4475,4551–4573,4750–4769`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536`
- **C5.1 e C5.2.** A C5.1 coincide com a main fornecida. `_b3_codigo()` abre o próprio `disjuntor.py` em `rb`, calcula SHA-256 de todos os bytes e usa os primeiros 16 dígitos hexadecimais. A cópia concatena os bytes de dois arquivos. As âncoras corrigidas localizam essa implementação, a guarda e a forma do resumo, o redutor do piso, a comparação na retomada, a gravação e o recibo do wrapper. Conferem as referências às regras de origem, escopo, decisão técnica e prova. `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:479–490,818–833,920–922,930–949,972–973,1036–1039,1089–1095`, `bin/orcamento_contexto.py:260–340`, `bin/codex_pergunta.sh:1170–1181`, `app/docs/LEIS.md:59–62`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `CLAUDE.md:22–32`
- **C5.3, caminhos Claude.** Conferem B3 integral e incremental, laudo, B1, agentes, fala e modelo, cache, placar de agentes, contexto, início, piso e relato. `bin/disjuntor.py:527–546,641–652,808–820,1051–1055,1496–1506,2745–2761,2811–2815,2891–2904,4042–4047,4159–4163,4306,4321–4325,4457–4475,4750–4769`, `bin/orcamento_contexto.py:114–174,265–340,377–386,398–418,426–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76,99`
- **C5.3, caminhos Codex e wrapper.** Conferem as leituras semanais, o caminho indireto pelo ESTADO, as duas entradas de `codex_estado.sh`, o descritor dos eventos, as buscas de `thread_id` e de erro e os exemplos de registros operacionais e metadados. `bin/codex_limite_estado.py:21–22,27–55,99–124,127–169,185–213`, `bin/gerar_estado.py:295–299`, `bin/disjuntor.py:4551–4559`, `bin/codex_estado.sh:15,24–27,54–55,69–76`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355`
- **C5.4, âncoras da cópia.** Conferem os laços, o desvio do cache, a interpretação B3, a entrada de modelo, o PreToolUse, o `/clear`, o piso e as leis de prova e cura restritiva. `bin/disjuntor.py:496–511,864–927,1007–1033,4153–4172,4304–4325,4457–4475`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32`

O vínculo Git da cópia com o hash informado e as linhas `16–19` de `x_confere_v8_r.md` ficam **[nao verificado]**. A comparação com a main usa o trecho fornecido. `x_main_b3_codigo.txt:829–833`, `x_confere_v9_r.md:3`

### 2. Escopo literal e quatro divergentes

1. **Objeto do SHA resolvido.** C5.1 fixa o arquivo único da main como entrada, exige a mesma identidade na gravação e retomada e manda reiniciar no byte zero quando o valor faltar ou divergir. `x_aval.txt:1`, `x_contrato_c5.md:63`, `x_main_b3_codigo.txt:829–833`
2. **Prova de identidade resolvida.** C5.2 amplia o grep a Python e shell em `bin/` fora dos testes, segue aliases e delegações e exige o caminho de gravação e retomada por consumidor. O aceite inclui comparar o valor ao SHA dos bytes e provar o descarte do resumo anterior. `x_contrato_c5.md:65`, `bin/disjuntor.py:972–973,1036–1039,1089–1095`
3. **Universo resolvido.** C5.3 inclui sessões Claude, sessões Codex e eventos `codex exec --json` do wrapper, inclusive leitores indiretos e chamadores que escapam ao grep. As consultas só a metadados e os registros operacionais sem conteúdo de sessão ficam identificados no censo. Esse alcance aplica o «por onde passam todos» do aval. `x_aval.txt:1`, `x_contrato_c5.md:67–71`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/codex_limite_estado.py:99–124,185–213`, `bin/codex_pergunta.sh:1085–1088,1142–1150`
4. **Prova por chamador resolvida.** C5.4 exige a cadeia real até a mesma porta e primitiva, com teto de linha, orçamento total da chamada inclusive para vários arquivos e limite de memória retida. A anotação sozinha é insuficiente. A prova do prefixo inteiro, o reinício, o ganho no append e a decisão pendente quando faltar leitura preservam a retomada e o mesmo juiz. `x_aval.txt:1`, `x_contrato_c5.md:73`, `app/docs/PROMPTS.md:3604`, `CLAUDE.md:11–32`

**Trabalho devido do construtor.** Os laços de leitura da cópia estão em `:496–511` e `:1007–1033`. `:895–912` contém decodificação e guarda. `_cache_do_dia` está em `:4457–4475` e `:4314` é a saída antecipada do PreToolUse. As varreduras de sessões em `codex_limite_estado.py` seguem sem teto de leitura. A implementação candidata, a prova no Opus final, a morte do mutante `b`, a prova da regex e do B1 parcial, a ordem executada e a contenção carregada em produção ficam **[nao verificado]**. O RELATO atribui o `python3 -` ao Bash da sessão via `agentes_sem_entrega`. O contrato mantém os quatro achados na mesma volta, a prioridade da próxima vaga Opus sobre PAREI-ESTACIONA e `prlimit` e cerca até o pouso. `x_aval.txt:1`, `x_contrato_c5.md:44,55`, `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `app/docs/RELATO.md:1236`

### 3. Quesitos 3–6

- **Q3 confere.** `juiz unico` consta de `B3_LEIS`. O B3 guarda o merge de mão única da obra e a fila pendente gera aviso no Stop. O registro e o efeito da liberação desta obra ficam **[nao verificado]**. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato exige os seis campos da LEI-AKITA, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. A realização no diff e o recibo do commit ficam **[nao verificado]**. `x_contrato_c5.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49,53–62`
- **Q5 confere, 39 selos.** A busca por nome de arquivo ou módulo nos `bin/tests/test_*.sh`, com as fronteiras do JUIZ-FECHADA, deu 37 para os seis nomes e acrescentou `test_acorda.sh` e `test_codex_sonda.sh` pelo wrapper. Recalcular pelo diff da candidata. Bateria host e suíte inteira verde precedem o Opus final. Resultados **[nao verificado]**. `x_contrato_c5.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói em `wt-*` o diff inteiro que toca a pétrea, incluindo os módulos comuns do mesmo diff. Opus final completo carimba. `x_contrato_c5.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A correção é de referência sob as leis existentes, L-004, L-081 e L-117. Antes de abrir construtor, vale a reconferência verde com prova da chamada real pelo wrapper e recibo do escritor existente, ou dispensa literal do Ronald. Registro do disparo, chamada e recibo **[nao verificado]**. `app/docs/LEIS.md:62,108,138`, `CLAUDE.md:193–213`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`

## 11/12 14:51 · sessao ce942273747d · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: Code confere e registra CONTINUAR, depois abre c10 para completar a contagem anterior ao lote | onde: app/chamados/services/validacao.py:849

**DECIDIDO PELA LEI L-001 e LEI-AKITA 6: CONTINUAR | contestavel.** O laço disparou porque os dois laudos apontam `validacao.py` e a contagem ficou em `1 → 1`. A c9 ligou `data_hora` à contagem do lote. O bloqueio restante está na mesma passagem do resultado para o lote e é **ESTRUTURA** pela L-099. Ele fica com D2 da própria SAIDA. O Code confere a decisão e registra uma linha no RELATO antes de abrir c10. (`x_verif_c8_r.md:1` · `x_verif_c9_r.md:1` · `CLAUDE.md:24` · `CLAUDE.md:192–200` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:122` · `app/docs/BACKLOG.md:2581`)

### Delta exato da c10

- **Na validação**, em `validacao.py:848–850`, passar `materializadas_antes_do_lote=int(materializou)` logo após a chamada avulsa a `_materializar_uma`, tanto para `hora` quanto para `data_hora`. Manter `excluir_pergunta_id` para `data_hora` como na c9. Para `hora`, a fila já retira a pergunta materializada e preserva a seleção atual quando a tentativa falha. No ramo em que `_validar_o_par` devolve a irmã, passar `2` pela mesma chave. A irmã é da mesma disputa e só é devolvida após a confirmação das duas materializações no savepoint. A sentinela de recusa por competência segue com zero e sem tentativa avulsa. Preservar a devolução sob trava, o veto K6 e a saída própria de `somente_pergunta`. (`app/chamados/services/validacao.py:685–711` · `app/chamados/services/validacao.py:841–871` · `app/chamados/services/materializacao.py:140–153` · `app/chamados/services/materializacao.py:2388–2401` · `app/docs/CORTES.md:572` · `app/docs/CORTES.md:582`)
- **No lote**, em `materializacao.py:2447–2449` e `:2477`, substituir o booleano `ancora_materializada` pelo inteiro `materializadas_antes_do_lote=0`. Inicializar `n_mat` com esse valor, conservar os incrementos do lote e entregar o mesmo total no retorno e à cauda. É cura na origem porque aproveita o desfecho da escrita onde ele já foi observado, antes de a fila excluir as perguntas materializadas. O lote agrega, a cauda usa o total e `DisputaSupervisao.fechar` segue como escritor da resolução. Isso resolve o encaixe pela PARADA 5 e pela LEI-AKITA 7, com os juízes existentes. (`app/chamados/services/materializacao.py:2123–2126` · `app/chamados/services/materializacao.py:2506–2528` · `app/chamados/services/materializacao.py:2318–2323` · `app/chamados/models.py:2323–2334` · `app/docs/LEIS.md:59–60` · `app/docs/LEIS.md:65` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`)

### Selos para aceitar a c10

| Caso | O que o selo deve exigir |
|---|---|
| `hora` direta sem par | RED na c9 com total `0`. Pela porta real, exigir `validada`, uma tentativa, uma única batida vinculada à pergunta e resolução gravada com total **1**. Cobrir também o par confirmado da mesma disputa, com total **2** quando a cauda fechar. (`app/chamados/services/validacao.py:841–871` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:599–605` · `app/chamados/tests/test_bug_par_projetado.py:137–152`) |
| Âncora recusada sem lastro | Exigir **0** no retorno do lote ou na entrada da cauda, mesmo se a disputa ficar aberta. Conferir `nao_gravou`, devolução, resposta preservada e espelho igual. Mata `ancora_materializada=True` sempre, ou o equivalente na c10 que força a contribuição inicial a `1`. (`app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:494–528` · `app/chamados/tests/test_a27_recusa_com_dono.py:191–238`) |
| Âncora bem-sucedida mais uma pergunta do lote | Exigir uma materialização por PK, total **2** no retorno do lote e **2** na resolução gravada pela cauda. Mata a troca de `n_mat += 1` por `n_mat = 1`. (`app/chamados/services/materializacao.py:2514–2528` · `app/chamados/tests/test_a27_recusa_com_dono.py:240–258` · `app/docs/LEIS.md:97`) |

Na sonda em memória, com plantio e sucesso do par simulados, a c9 entregou **0** à cauda nos dois caminhos de `hora`. O delta proposto entregou **1** no avulso e **2** no par. Nos dois selos de fronteira, a âncora recusada passou de **0** a **1** com o mutante, e âncora mais lote caiu de **2** a **1** com o outro. Execução Django desses selos, suíte inteira e identidade Git integral da cópia [nao verificado]. (`app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:530–605` · `app/chamados/tests/e4_catracas.py:4–9` · `CLAUDE.md:153–161`)

A decisão anterior segue delimitando a fatia do carimbo D2. O fechamento da obra completa segue com D1, leitores D2, D3 e vigia esperado em **0**. Para D3, vale a dependência do juiz de pagamento e o destino do corte para o DP. Aceite em produção de `#51467` e `#56641` e valor atual do vigia [nao verificado]. **Perguntas de lei: 0.** (`x_decisao_0957_r.md:5` · `app/docs/BACKLOG.md:2504` · `app/docs/BACKLOG.md:2581` · `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/docs/LEIS.md:138`)

## 11/12 14:51 · sessao 38a3812a898d · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o recorte com Django e ORM de teste | onde: app/ponto/tests/test_oraculo_r1_c39.py:13

O diff da c49 contém apenas [test_oraculo_r1_c36.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c36.py:17). A c36 usa o mesmo resolvedor estático da c48. Agora confere a inicialização transitiva a partir da entrada, a origem da publicação opaca e o ponto de delegação assíncrona. O controle com callback neutro exige inventário vazio. A asserção da fronteira `NAO VARRE` continua ativa. `juizes novos=0`. `app/ponto/tests/test_oraculo_r1_c37.py:23` · `app/ponto/tests/test_oraculo_r1_c36.py:17` · `app/ponto/tests/test_oraculo_r1_c36.py:26` · `app/ponto/tests/test_oraculo_r1_c36.py:44` · `app/ponto/tests/test_oraculo_r1_c36.py:57`

Retirei o caso que esperava duas contagens pela execução repetida de uma única expressão. A unidade do censo estático é a expressão no fonte. A c38 exige multiplicidade 2 quando duas expressões compartilham a mesma linha. Na base `b4ba79e3ea600f65e17741a02d7d4943c035e475`, reproduzi os três REDs da c36, todos com `AssertionError not raised`. `app/ponto/tests/test_oraculo_r1_c36.py:26`, `:37` e `:53` na base · `app/ponto/tests/test_oraculo_r1_c33.py:305` · `app/ponto/tests/test_oraculo_r1_c38.py:173`

## Execução local

- **30 testes passaram** em `python3 -B -m unittest` com Python 3.12.3 e `PYTHONDONTWRITEBYTECODE=1`. O recorte incluiu o inventário da cópia, os selos estáticos c34–c38 e os quatro testes de independência. O inventário conferiu 11 chamadas do piso em sete sítios e três chamadores da composição. `app/ponto/tests/test_oraculo_r1_c33.py:24` · `app/ponto/tests/test_oraculo_r1_c33.py:486` · `app/ponto/tests/test_oraculo_r1_c34.py:15` · `app/ponto/tests/test_oraculo_r1_c35.py:8` · `app/ponto/tests/test_oraculo_r1_c36.py:16` · `app/ponto/tests/test_oraculo_r1_c37.py:46` · `app/ponto/tests/test_oraculo_r1_c38.py:77` · `app/ponto/tests/test_oraculo_r1_independencia.py:180`
- **18 testes adicionais passaram em sondas em memória**, com dublês das interfaces de Django. Foram a ocupação posicional da c33, o CSV da c34, os 14 da bateria e os dois testes de `argv`. A execução direta esbarrou em `django.utils` e `django.db`. `app/ponto/tests/test_oraculo_r1_c33.py:466` · `app/ponto/tests/test_oraculo_r1_c34.py:43` · `app/ponto/tests/test_oraculo_r1_bateria.py:41` · `app/ponto/turnos.py:39` · `app/core/tests/test_ambiente_do_run.py:62`
- **Pendem os 10 testes da c39 e o recibo de ambiente com PostgreSQL.** O carregamento direto de ambos os módulos parou com `ModuleNotFoundError: No module named 'django.db'`. A contagem efetiva, os skips e o resultado do recorte com Django e ORM ficam [nao verificado]. `app/ponto/tests/test_oraculo_r1_c39.py:13` · `app/core/tests/test_ambiente_do_run.py:26` · `app/core/tests/test_ambiente_do_run.py:44`

## RED-CERTO da c36

Cada alteração abaixo foi aplicada isoladamente em memória. Os caminhos `segundo.py`, `primeiro.py` e `leitor.py` são nomes das fontes da fixture. `app/ponto/tests/test_oraculo_r1_c36.py:17`

```text
T1 — Ignorar os imports simples em importar, iterando sobre () em vez de no.names.
app/ponto/tests/test_oraculo_r1_c33.py:177 · app/ponto/tests/test_oraculo_r1_c36.py:24
Inventário em segundo.py:2 <module>, esperado 1, observado 0.

T2 — Passar todos os módulos da fixture a contar em _censo_fontes.
app/ponto/tests/test_oraculo_r1_c33.py:426 · app/ponto/tests/test_oraculo_r1_c36.py:24
Inventário em fora_da_entrada.py:2 <module>, esperado 0, observado 1.

P1 — Diagnosticar a publicação opaca no consumidor, usando self.origem(escopo, no).
app/ponto/tests/test_oraculo_r1_c33.py:308 · app/ponto/tests/test_oraculo_r1_c36.py:27
assertRaisesRegex esperava "publicação opaca: segundo.py:2",
observou "publicação opaca: primeiro.py:2".

O1 — Suprimir a rejeição do alvo opaco em chamar.
app/ponto/tests/test_oraculo_r1_c33.py:308 · app/ponto/tests/test_oraculo_r1_c36.py:27
assertRaisesRegex esperava "publicação opaca: segundo.py:2",
observou "AssertionError not raised".

COMP — Excluir _REGUA do reconhecimento de _Autoridade em bloco.
app/ponto/tests/test_oraculo_r1_c33.py:353 · app/ponto/tests/test_oraculo_r1_c36.py:35
Inventário em core/regua_cct.py:2 <module>, esperado 1, observado 0.

A1 — Retirar asyncio.to_thread de _DELEGADORES.
D1 — Substituir a condição de opacidade em contar por False.
app/ponto/tests/test_oraculo_r1_c33.py:41 e :421 · app/ponto/tests/test_oraculo_r1_c36.py:51
Cada mutante deu "AssertionError not raised" onde assertRaisesRegex
esperava "delegação assíncrona opaca: leitor.py:6".

A2 — Usar callback.origem no diagnóstico em contar.
app/ponto/tests/test_oraculo_r1_c33.py:422 · app/ponto/tests/test_oraculo_r1_c36.py:51
assertRaisesRegex esperava "delegação assíncrona opaca: leitor.py:6",
observou "delegação assíncrona opaca: leitor.py:5".

D2 — Substituir a condição de opacidade em contar por True.
app/ponto/tests/test_oraculo_r1_c33.py:421 · app/ponto/tests/test_oraculo_r1_c36.py:53
Controle neutro esperava inventário vazio, recebeu
"delegação assíncrona opaca: leitor.py:6" antes de conferir o inventário.

DOC — Remover "publicação por execução" da docstring da c33.
app/ponto/tests/test_oraculo_r1_c33.py:3 · app/ponto/tests/test_oraculo_r1_c36.py:58
assertEqual esperava os seis limites, observou a lista sem esse item.
```

## Mutantes do contrato

Reexecutei os mutantes estáticos da c48, um por vez em memória. As referências indicam os testes que registraram os REDs. `app/ponto/tests/test_oraculo_r1_c33.py:453` · `app/ponto/tests/test_oraculo_r1_c38.py:77`

```text
D1 — Desligar a checagem de delegação em contar.
app/ponto/tests/test_oraculo_r1_c38.py:83 e :110
assertRaisesRegex, origem esperada leitor.py:13 nos dois finalizadores
e entrada.py:5 no callback embrulhado → AssertionError not raised nos três.

D2 — Reprovar toda delegação em contar.
app/ponto/tests/test_oraculo_r1_c38.py:102 e :107
Inventário esperado de uma chamada nos dois alvos resolvidos e zero no neutro
→ rejeição em entrada.py:5 nos dois alvos e leitor.py:12 no neutro.

U1 — Mover todos os imports para o início de cada bloco.
app/ponto/tests/test_oraculo_r1_c38.py:160 e :204
Inventário da reimportação posterior, leitor.py:2 no módulo e :3 na função, 1 → 0.
assertRaisesRegex, publicação opaca em ponte.py:3 → AssertionError not raised nos dois.

U2 — Ignorar o import do neutro.
app/ponto/tests/test_oraculo_r1_c38.py:160 e :207
Inventário da reimportação anterior, leitor.py:3 no módulo e :4 na função, 0 → 1.
Controle da ponte anterior, inventário vazio → publicação opaca em ponte.py:3 nos dois.

I1 — Devolver _AUSENTE para índice literal em resolver.
app/ponto/tests/test_oraculo_r1_c38.py:167
Inventário em leitor.py:2, índices 0 e -1, 1 → 0.

I2 — Excluir aliases de módulo dos nomes públicos em estrela.
app/ponto/tests/test_oraculo_r1_c38.py:167
Inventário em leitor.py:2, atributo direto e índices 0 e -1, 1 → 0.

I3 — Transformar a sequência literal importada em _Opaco.
app/ponto/tests/test_oraculo_r1_c38.py:122
Inventário esperado de uma chamada em leitor.py:2 nas quatro formas de __all__
→ publicação opaca em ponte.py:2 em todas.

I4 — Reprovar estrela de módulo externo.
app/ponto/tests/test_oraculo_r1_c38.py:137
Inventário vazio esperado → estrela externa: externo.

I5 — Suprimir a gravação no atributo de módulo em gravar.
app/ponto/tests/test_oraculo_r1_c38.py:181
A chamada capturada em leitor.py:6 permaneceu 1. A de leitor.py:7 foi de 0 → 1.

O1 — Suprimir a rejeição do alvo opaco em chamar.
app/ponto/tests/test_oraculo_r1_c38.py:222 e :230
assertRaisesRegex esperava ponte.py:2 no alias, leitor.py:2 nos dois casos
locais e ponte.py:3 ou :2 nas estrelas → AssertionError not raised nos cinco.

O2 — Aceitar um nome ausente de __all__ em estrela.
app/ponto/tests/test_oraculo_r1_c38.py:240
assertRaisesRegex esperava publicação inválida em ponte.py, nome 'ausente'
→ AssertionError not raised.

C1 — Atribuir 1 ao contador por sítio em chamar em vez de acumular.
app/ponto/tests/test_oraculo_r1_c38.py:178
Duas expressões em leitor.py:2, 2 → 1.

Alias extra — Importar piso_intervalo_art71 como _piso_capturado e chamá-lo
na linha 395 de core/regua_cct.py, somente na fonte em memória.
app/ponto/tests/test_oraculo_r1_c33.py:488
Inventário em core/regua_cct.py:395, regua_para, 0 → 1.
```

Os resultados abaixo são os relatados pela sonda em memória da c48 e correspondem às asserções da c39. Na c49, original e mutantes da c39 pelo ORM ficam [nao verificado]. `x_c48_r.md` fornecido · `app/ponto/tests/test_oraculo_r1_c39.py:51` · `app/ponto/tests/test_oraculo_r1_c39.py:231`

```text
M1 — Usar bruto no devido, switches 0 e 1. app/ponto/tests/test_oraculo_r1_c39.py:276
Jornada entregue à autoridade de piso devido, [300] → [480].

M2 — Usar previsto zero diretamente no devido, switches 0 e 1.
app/ponto/tests/test_oraculo_r1_c39.py:290
Jornada entregue à autoridade de piso devido, [480] → [0].

M3 — Passar praça None. M4 — Consultar a régua no fechamento. Switch 1.
app/ponto/tests/test_oraculo_r1_c39.py:317 e :325
Cada mutante: par devido/motivo (30, CCT da praça) → (100, CCT da empresa).
Contador {'CCT da praça': 1} → {'CCT da empresa': 1}.

M5 — Substituir a autoridade por tabela via map com apelido, switches 0 e 1.
app/ponto/tests/test_oraculo_r1_c39.py:460
Com retorno 35 ou 45, devido 35 ou 45 → 30. Motivo vazio no switch 0
ou legal (empresa sem regime declarado: Empresa E6) no switch 1
→ duracao declarada. Contador {} ou {motivo legal: 1}
→ {'duracao declarada': 1}. O controle 20 → 30 consta em :440.

M6 — Retirar ativo=True. Switch 1. app/ponto/tests/test_oraculo_r1_c39.py:371
Aplicação selecionada, empresa → praça. Em :372, par devido/motivo
(100, CCT da empresa) → (30, CCT da praça), com a mesma troca no contador.

M7 — Suprimir previsto = int(bruto_min) no aplicado, switches 0 e 1. [nao verificado]
app/ponto/tests/test_oraculo_r1_c39.py:297
Piso aplicado no CSV, {'60'} → {'0'}. Devido permaneceu 60. [nao verificado]

Vínculo — Consultar o vínculo no fechamento. Switch 1.
app/ponto/tests/test_oraculo_r1_c39.py:340 e :342
Praça consultada, praça do dia → praça do fechamento. Par e contador como M3.

Vigência — Retirar o limite inicial da convenção. Switch 1.
app/ponto/tests/test_oraculo_r1_c39.py:357
Par devido/motivo e contador como M6.

Bordas — Consultar 240 aos 241 e 361 aos 360 só no aplicado, isoladamente, [nao verificado]
nos dois switches. app/ponto/tests/test_oraculo_r1_c39.py:393
Piso aplicado no CSV, {'15'} → {'0'} aos 241 e {'15'} → {'60'} aos 360. [nao verificado]
Devido permaneceu 15.

Independência — Entregar ao comparador o valor do espelho no lugar do R1.
app/ponto/tests/test_oraculo_r1_c39.py:413
R1 e espelho entregues ao comparador, [(460, 123)] → [(123, 123)].
```

## Recorte para o Code

A lista contém 59 métodos nominais. O comando é o recorte da cópia para a pista. `bin/suite.sh:26` · `app/ponto/tests/test_oraculo_r1_c36.py:16` · `app/core/tests/test_ambiente_do_run.py:43`

```bash
bin/suite.sh --dir /home/ronald/wt-codex-oraculo-e6-43-defeitos-174316 --only "ponto.tests.test_oraculo_r1_c33 ponto.tests.test_oraculo_r1_c34 ponto.tests.test_oraculo_r1_c35 ponto.tests.test_oraculo_r1_c36 ponto.tests.test_oraculo_r1_c37 ponto.tests.test_oraculo_r1_c38 ponto.tests.test_oraculo_r1_c39 ponto.tests.test_oraculo_r1_bateria ponto.tests.test_oraculo_r1_independencia core.tests.test_ambiente_do_run" -- --verbosity 2
```

A partir de `app/`, o comando local para a c36 é `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest -v ponto.tests.test_oraculo_r1_c36`. Para selecionar uma asserção do RED, use o ID completo do método abaixo com a substituição indicada para o mutante. `app/ponto/tests/test_oraculo_r1_c36.py:16`

```text
app/ponto/tests/test_oraculo_r1_c33.py:465 — RegraC33Test
  test_ocupacao_posicional_preserva_o_menor_custo_e_abstem_no_empate
  test_piso_legal_e_precedencia_passam_pela_regua_comum

app/ponto/tests/test_oraculo_r1_c34.py:15 — SeloDoPisoC34Test
  test_selo_rejeita_precedencia_por_apelido_atribuido
app/ponto/tests/test_oraculo_r1_c34.py:31 — SerieDoE6C34Test
  test_csv_publica_560_com_carimbo_distinto_do_historico

app/ponto/tests/test_oraculo_r1_c35.py:8 — SeloDoPisoC35Test
  test_rejeita_apelido_atribuido_na_dependencia_transitiva
  test_rejeita_leitura_adicional_nos_leitores_exercitados

app/ponto/tests/test_oraculo_r1_c36.py:16 — SeloDoPisoC36Test
  test_resolve_inicializacao_transitiva_a_partir_da_entrada
  test_incompletude_na_inicializacao_sobe_com_a_origem
  test_resolve_a_autoridade_e_a_composicao_na_propria_inicializacao
  test_delegacao_opaca_so_reprova_com_vinculo_ao_piso
  test_docstring_declara_o_que_o_selo_nao_varre

app/ponto/tests/test_oraculo_r1_c37.py:46 — SeloDoPisoC37Test
  test_descobre_e_conta_chamadas_por_import_estrela
  test_import_estrela_respeita_ocultacao

app/ponto/tests/test_oraculo_r1_c38.py:77 — SeloDoPisoC38Test
  test_delegacao_opaca_na_finalizacao_aponta_o_inicio_da_thread
  test_fugas_do_censo_estatico_apontam_o_consumidor
  test_delegacao_com_alvo_resolvido_conta_o_sitio_sem_executar
  test_delegacao_opaca_sem_vinculo_com_o_piso_fica_fora_do_censo
  test_callback_opaco_de_leitor_aponta_a_delegacao
  test_estrela_com_all_literal_importado
  test_estrela_externa_e_ciclo_sem_vinculo_preservam_o_neutro
  test_reimportacao_anterior_ou_posterior_no_modulo_e_na_funcao
  test_apelido_de_modulo_reexportado_e_tupla_indexada
  test_conta_duas_expressoes_na_mesma_linha
  test_from_captura_o_nome_e_atributo_le_o_vinculo_atual
  test_reimportacao_anterior_ou_posterior_a_publicacao_opaca
  test_publicacao_opaca_consumida_aponta_a_origem
  test_estrela_consumida_com_publicacao_opaca_aponta_a_origem
  test_estrela_com_publicacao_invalida_identifica_o_modulo

app/ponto/tests/test_oraculo_r1_c39.py:80 — PisoNoE6Test
  test_leitor_devolve_300_e_a_autoridade_recebe_previsto_em_vez_de_bruto_480
  test_celula_sem_geradora_nem_vinculo_publica_piso_devido_e_aplicado_sobre_bruto_480
  test_praca_vigente_so_no_dia_trabalhado_vence_empresa
  test_vinculo_do_dia_trabalhado_fornece_praca_quando_o_posto_muda_no_fechamento
  test_praca_com_vigencia_futura_cede_para_convencao_da_empresa_no_dia
  test_convencao_inativa_da_praca_cede_para_convencao_ativa_da_empresa
  test_quatro_bordas_do_art71_nos_dois_estados_do_switch
  test_r1_entregue_ao_comparador_e_publicado_no_csv_depende_do_cadastro
  test_precedencia_dos_valores_e_empate_de_aplicacoes_cct
  test_retorno_da_autoridade_muda_piso_devido_e_pode_mudar_o_vencedor

app/ponto/tests/test_oraculo_r1_bateria.py:41 — BateriaR1
  test_madrugada_na_borda_da_competencia
  test_madrugada_sem_entrada_e_com_volta
  test_pareamento_l115_posicao_e_controle_bug144
  test_vao_c9_e_duas_pontas_do_cadastro
  test_pausa_fixa_individual_e_recortada
  test_pausa_por_duracao_e_fixo_sem_janela
  test_abstem_no_residuo_sem_bordas
  test_pausa_livre_no_noturno_da_faixa_sem_numero_pontual
  test_comparador_expoe_mudanca_e_pago_sozinho_fica_sem_numero
  test_intermitente_sem_marcos_preserva_os_instantes_sem_atribuir_a_vespera
  test_pausa_mista_col114_do_cru
  test_l073_espera_o_instante_final_do_plantao
  test_celula_congelada_com_geradora_fora_da_vigencia
  test_projecao_crua_retratacao_e_fuso_no_corte

app/ponto/tests/test_oraculo_r1_independencia.py:180 — SeloR1
  test_fronteira_do_valor_e_dos_dados
  test_a_porta_do_piso_protege_a_mesma_leitura_e_a_mesma_instancia
  test_a_leitura_do_piso_exige_o_dia_e_o_bruto_da_consulta
  test_a_leitura_do_piso_proibe_a_substituicao

app/core/tests/test_ambiente_do_run.py:43 — AmbienteDoRunTest
  test_imprime_o_ambiente_do_run
  test_argv_do_test_e_o_que_vem_depois_de_test
  test_argv_que_nao_cabe_numa_palavra_nao_se_representa
```

## Mensagem de commit para `r.md` [nao verificado]

O laudo está nesta resposta, conforme o censo fechado de escrita do brief e o formato da c48. `app/ponto/tests/test_oraculo_r1_c36.py:17`

```text
Alinhar os selos da c36 ao censo estático do piso

OBRA: ORACULO-E6-43-DEFEITOS

quem-mais-le: app/ponto/tests/test_oraculo_r1_c34.py:22, app/ponto/tests/test_oraculo_r1_c35.py:12, app/ponto/tests/test_oraculo_r1_c37.py:28 e app/ponto/tests/test_oraculo_r1_c38.py:86 usam o mesmo censo por ponto de uso.

LEI-AKITA: origem=app/ponto/tests/test_oraculo_r1_c33.py:415, testemunha=app/ponto/tests/test_oraculo_r1_c36.py:17, RED=app/ponto/tests/test_oraculo_r1_c36.py:27 e app/ponto/tests/test_oraculo_r1_c36.py:51, quem-mais-le=app/ponto/tests/test_oraculo_r1_c37.py:28, juizes novos=0, padrao=fitness function
```

## 11/12 14:50 · sessao 2539ab7bc7c1 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: decidir o tratamento da vespera de folga no RED7 do 12x36 | onde: app/ponto/turnos.py:1266

O RED7 usa o **12x36**. O juiz atribui o par de **295 min** da madrugada a 04/11 pelos marcos do template. Como o cálculo começa em 05/11, o motor exclui esse par antes de calcular o período. A sonda em memória reproduziu esse caminho. [Fixture](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_turno_que_cruza.py:118) · [Juiz](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/turnos.py:1266) · [Recorte do motor](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:2789)

Pelo dia julgado, a conta de 05/11 é **(720 + 26) / 60 = 12,4333 h**, com os 26 minutos após o marco já incluídos e HE automática zero. O gabarito de **17,35 h** soma também o par atribuído a 04/11. [L-097(b)](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/LEIS.md:115) · [Lavratura](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/services/dia_pago.py:207) · [Asserção](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_turno_que_cruza.py:306)

Parei no achado fora do escopo Partido e entreguei o relato com a mensagem de commit proposta. Os três labels pararam antes da descoberta por falta de `django.core`. Selo, RED numérico do item 3 e mutante seguem pendentes. [r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) · [Entrada do Django](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) [nao verificado]

## 11/12 14:50 · sessao d91507b8c119 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir as ancoras da C5 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:829

**Os quatro divergentes do v8 estão resolvidos no texto.** O vermelho desta reconferência é de ancoragem. A C5 cita na cópia o endereço da função da main e aponta trechos alheios a alguns leitores do censo. O vínculo Git da cópia com `bcb93dbcdabbf9c44ffe395d3705e63faf3e5166` fica [nao verificado]. `x_confere_v8_r.md:16–19`, `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:829–833,920–922,4395–4405,4551–4559`

### Q1 — Âncoras contra a cópia

| Trecho | Conferência |
|---|---|
| **Aval literal, C2 e C4.1** | A retomada B3 está em `bin/disjuntor.py:967–997,1051–1055`. A antiga `:463` está vazia. A identidade da cópia está em `bin/disjuntor.py:920–922`, delegando a `:479–490`. A antiga `:3936` trata de abertura de Agent e `_cache_do_dia` está em `bin/disjuntor.py:4457–4475`. Conferem a porta do laudo em `bin/disjuntor.py:2745–2761,2798–2815,4306`, o ESTADO em `bin/gerar_estado.py:295–299` e `bin/disjuntor.py:4551–4573,4750–4769`, o CLI do piso em `bin/orcamento_contexto.py:398–418,504–513`, o filtro de ID em `bin/hook_stop_fila1.py:1531–1536` e o RELATO em `bin/relato.sh:57` → `bin/gerar_sessao.py:45–76,99`. `x_aval.txt:1` |
| **C5.1** | **aval nao confere: `bin/disjuntor.py:829–833` é o endereço da main citado como endereço da cópia.** Na cópia, esse trecho contém o comentário da retomada e as constantes de guarda. A função viva está em `bin/disjuntor.py:920–922,479–490`. `bin/disjuntor.py:930–949` cobre a guarda da cabeça e a forma do resumo. `bin/orcamento_contexto.py:260–340` cobre o redutor do piso, com o filtro e a validação em `:341–351`. As referências à lei e à decisão técnica conferem. `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:829–833,930–949`, `app/docs/LEIS.md:59–62`, `.claude/skills/paradas-e-avais/SKILL.md:40–46` |
| **C5.2** | `bin/disjuntor.py:818–833,939–942` documenta a leitura integral, a retomada e a forma do resumo. Para localizar a identidade no caminho real, acrescentar `bin/disjuntor.py:972–973,1036–1039,1089–1095`. Conferem o recibo do wrapper e as referências ao RED e à medição na fonte. `bin/codex_pergunta.sh:1170–1181`, `x_confere_v8_r.md:16–17`, `CLAUDE.md:22–32` |
| **C5.3, Claude Code** | **aval nao confere: o censo cita trechos de RELATO, merge, conferência de aval, PreToolUse e censo operacional como âncoras de leitores Claude.** `bin/disjuntor.py:1343–1353,2592–2608,3889–3893,4394–4416,4595–4614`. Usar `bin/disjuntor.py:808–820,1051–1055,1496–1506` para B3, `:2745–2761,2811–2815,4306` para laudo, `:641–652,4321–4325` para B1, `:527–546` para agentes, `:2891–2904,4042–4047,4159–4163` para fala e modelo, `:4457–4475` para cache e `:4750–4769` para `_agentes_24h`. Conferem a primitiva e os caminhos de contexto, início, piso e relato. `bin/disjuntor.py:493–511,541–569`, `bin/orcamento_contexto.py:114–174,265–340,377–386,398–418,426–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76` |
| **C5.3, Codex e wrapper** | **aval nao confere: `bin/disjuntor.py:4395–4405` aponta a saída e o tratamento de erro do PreToolUse.** O caminho é `bin/gerar_estado.py:295–299` → `bin/disjuntor.py:4551–4559` → `bin/codex_limite_estado.py:165–169,185–213`. Conferem `ler_semanal`, os dois caminhos de publicação, o descritor e as duas buscas de `thread_id` mais a busca de erros. Conferem também as referências a registros operacionais e consultas de metadados. `bin/codex_limite_estado.py:22,27–55,99–124,127–169`, `bin/codex_estado.sh:15,24–27,69–70`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355` |
| **C5.4** | Os trechos locais sustentam a interpretação B3, a entrada de modelo, o PreToolUse, o `/clear`, o piso e as regras de prova. Os laços atuais ficam em `bin/disjuntor.py:496–511,1007–1033`, e o desvio do cache em `:4457–4475`. `bin/disjuntor.py:864–927,4153–4172,4304–4325`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32`, `x_confere_v8_r.md:19` |

As referências ao arquivo separado `x_contrato_c4.md:43` e `:22–29` ficam [nao verificado]. A C4 reproduzida no material fornecido permite conferir o conteúdo da correção.

### Q2 — Escopo literal e os quatro divergentes do v8

1. **Objeto do SHA resolvido pela C5.1.** O método coincide com `_b3_codigo()` no anexo da main. Abre o próprio `disjuntor.py` em `rb`, calcula o SHA-256 de todos os bytes e usa os primeiros 16 dígitos hexadecimais. A C5 exige esse valor na gravação e retomada, com reinício no byte zero para valor ausente ou diferente. A concatenação de dois arquivos é a implementação atual a corrigir. `x_aval.txt:1`, `x_main_b3_codigo.txt:829–833`, `x_confere_v8_r.md:16`, `bin/disjuntor.py:479–490,920–922,967–980,1036–1039`
2. **Prova de identidade resolvida pela C5.2.** O grep abrange os Python e shell de `bin/` fora dos testes, segue imports, aliases e delegações, e cruza gravação e retomada com o censo. O aceite exige conferir o SHA do arquivo e demonstrar o descarte do resumo anterior. Guarda, selo da entrada e recibo do wrapper têm usos identificáveis. `x_aval.txt:1`, `x_confere_v8_r.md:17`, `bin/disjuntor.py:909–922,972–973,1036–1039`, `bin/codex_pergunta.sh:1170–1181`
3. **Universo resolvido pela C5.3.** Sessões Claude e Codex fornecem conteúdo de sessão. O JSONL do wrapper recebe `codex exec --json` e é lido para `thread_id` e erros. A C5 cobre as três fontes pela mesma porta e exige seguir os chamadores que escaparem ao grep. A exclusão fica restrita a registros operacionais sem conteúdo de sessão e consultas de metadados. Isso preserva o alcance de «por onde passam todos». `x_aval.txt:1`, `x_confere_v8_r.md:18`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/codex_limite_estado.py:99–124,131–169,185–213`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`
4. **Prova de passagem resolvida pela C5.4.** O aceite exige a cadeia chamador → porta única → primitiva, com teto de linha, orçamento total por chamada, inclusive com vários arquivos, e limite de memória retida. A prova do prefixo inteiro, o reinício, o ganho no append e a pendência diante de leitura insuficiente preservam a retomada incremental e os juízes existentes. `x_aval.txt:1`, `x_confere_v8_r.md:19`, `app/docs/PROMPTS.md:3604`, `bin/disjuntor.py:967–997,1007–1066,4457–4475`, `CLAUDE.md:11–32`

**A divergência nova é de referência no texto.** Pelo critério literal da LEI-AKITA 9, o método, o universo e o aceite da C5 ficam dentro do aval. A construção ainda deve unificar os laços, passar `_cache_do_dia` pela porta e limitar as leituras de `codex_limite_estado.py`. Na cópia, `:895–912` trata de decodificação e guarda e `:4314` é um retorno antecipado do PreToolUse. A implementação e a prova da candidata ficam [nao verificado]. `x_aval.txt:1`, `app/docs/LEIS.md:62,108`, `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`

Seguem devidos na mesma volta o mutante `b`, a regex do `nao-sei`, o B1 parcial e a atribuição do `python3 -`. O RELATO atribui a chamada ao Bash da própria sessão, via `agentes_sem_entrega`. Seguem devidas a próxima vaga Opus à frente da PAREI-ESTACIONA e a preservação de `prlimit` e da cerca até o pouso. Provas da candidata, ordem executada e configuração carregada em produção ficam [nao verificado]. `x_aval.txt:1`, `app/docs/RELATO.md:1236`, `app/docs/PROMPTS.md:3663`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`

### Q3–Q6

- **Q3 confere.** `juiz unico` pertence a `B3_LEIS`. O B3 guarda o merge de mão única da obra, e o Stop trata a fila pendente como aviso. O registro e o efeito da liberação desta obra ficam [nao verificado]. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato exige os seis campos no commit, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. O recibo e sua realização no diff ficam [nao verificado]. `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49`, `app/docs/GLOSSARIO.md:11`
- **Q5 confere, 39 selos.** A busca nos `bin/tests/test_*.sh` pela fronteira de nome de arquivo ou módulo do JUIZ-FECHADA deu 37 para os seis nomes da C2. O wrapper acrescenta exatamente `test_acorda.sh` e `test_codex_sonda.sh`. Recalcular pelo diff da candidata. A bateria host e a suíte inteira verde precedem o Opus final. Resultados [nao verificado]. `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói o diff inteiro que toca a pétrea em `wt-*`, inclusive os módulos comuns do mesmo diff. Opus final completo carimba. `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A obra volta ao chat para corrigir as âncoras. Quando exigível, a abertura do construtor depende de reconferência verde com prova da chamada real pelo wrapper e recibo do escritor existente, ou dispensa literal do Ronald. O registro do disparo e o recibo ficam [nao verificado]. A correção cabe na lei escrita, sob L-004, L-081 e L-117. `x_aval.txt:1`, `x_preverif_v4_r.md:1`, `CLAUDE.md:193–213`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`, `app/docs/LEIS.md:62,108,138`

## 11/12 14:44 · sessao d3c77df5596c · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | proximo: registrar a decisão e reconferir C5 pelo wrapper antes de abrir construtor | onde: bin/disjuntor.py:892

**DECIDIDO PELA LEI L-004, L-081 e CLAUDE.md 7b(c): CONTINUAR com a corrigenda C5 | contestavel.** O `onde:` dos dois laudos aponta para `bin/disjuntor.py`, e a contagem das divergências descritas sobe de três no v7 para quatro no v8. O laço exige conferir, aplicar e registrar a decisão antes de abrir outro construtor. A fila independente segue. `x_confere_v7_r.md:1,8,17–18` `x_confere_v8_r.md:1,16–19` `CLAUDE.md:193–213` `app/docs/LEIS.md:62,108`

O aval fixa o SHA do B3 e uma porta com teto para todos os leitores. O BACKLOG confirma a retomada por arquivo com o mesmo juiz e o teto em todo leitor de transcript de `bin/`. Tirar leitores do pouso deixaria essa condição em aberto. O corte SIMPLIFICA-V3 mantém o B3 no merge da obra e a fila pendente como aviso no Stop. L-001, L-002 e PADRAO-NA-CURA dão base à porta única. O alcance do aval e a direção da cura já estão escritos. A PARADA 5 resolve o encaixe e a prova, e a L-117 reserva lei nova a corte literal. A condição de suspender a execução enquanto houver divergência continua valendo. Para esta divergência respondida pela lei escrita, o rito manda corrigir, registrar e reconferir sem devolver a decisão ao chat. `x_aval.txt:1` `app/docs/BACKLOG.md:2371,2898` `app/docs/CORTES.md:462,635–638` `app/docs/LEIS.md:59–62,108,138` `CLAUDE.md:174–207` `.claude/skills/paradas-e-avais/SKILL.md:40–46`

### Texto da corrigenda C5

**C5.1 — Identidade do código.** Usar uma única autoridade, `bin/disjuntor.py::_b3_codigo()`. O literal «sha do arquivo» significa `hashlib.sha256(fh.read()).hexdigest()[:16]`, com `fh` aberto em `rb` sobre o próprio `bin/disjuntor.py` da versão em execução. A entrada do hash são exclusivamente todos os bytes brutos desse arquivo. Todo resumo persistido de transcript grava e confere esse valor. Valor ausente ou diferente invalida o resumo e reinicia a leitura no byte zero pela porta comum. Concentrar em `disjuntor.py` a interpretação que determina a validade e o conteúdo dos resumos persistidos, inclusive o redutor do piso se ele persistir resumo. Assim, uma mudança nessa interpretação muda os bytes que o B3 já identifica. `x_aval.txt:1` `x_main_b3_codigo.txt:829–833` `bin/disjuntor.py:829–833,930–949` `bin/orcamento_contexto.py:260–340` `app/docs/LEIS.md:59–62` `.claude/skills/paradas-e-avais/SKILL.md:40–46`

**C5.2 — Prova de identidade.** No laudo da candidata, anexar a saída literal de `grep -rnE '_b3_codigo|_B3_COD|hashlib|hexdigest|sha[0-9]+(sum)?|openssl[[:space:]]+dgst' bin --include='*.py' --include='*.sh' --exclude-dir=tests`. Seguir os imports, aliases e delegações encontrados e cruzar a busca com o censo da C5.3. Para cada consumidor que grave ou confira resumo, apontar `arquivo:linha` do caminho até `_b3_codigo()` na gravação e na retomada. Classificar os demais hashes pelo uso, inclusive guardas, selo da entrada e recibo do wrapper. Conferir o valor da função contra o SHA dos bytes do próprio arquivo e demonstrar que resumo gravado com a identidade anterior é descartado após mudança de código. `x_aval.txt:1` `x_confere_v8_r.md:16–17` `bin/disjuntor.py:818–833,939–942` `bin/codex_pergunta.sh:1170–1181` `CLAUDE.md:22–32`

**C5.3 — Universo da porta.** Incluir toda leitura de conteúdo de transcript de sessão alcançável pelas entradas de `bin/`, inclusive arquivos selecionados por argumento, ambiente, alias ou descritor. O laudo traz a saída literal de `grep -rnE '\.jsonl|transcript|CODEX_SESSIONS(_DIR)?|\.claude/projects|\.codex/sessions' bin --include='*.py' --include='*.sh' --exclude-dir=tests` e segue também os chamadores que a busca não encontrou. O censo cobre os seguintes caminhos e os adicionais que a candidata revelar. `x_aval.txt:1` `app/docs/BACKLOG.md:2898` `app/docs/PROMPTS.md:3663` `x_confere_v8_r.md:18–19`

- **Claude Code, sessão principal e `subagents/`:** B3 com e sem resumo, porta do laudo, B1, `agentes_sem_entrega`, última fala e modelo da sessão, `_cache_do_dia`, `_agentes_24h`, medição de contexto, início do transcript, piso no hook e no CLI, e `relato.sh → gerar_sessao.py::acoes`. `bin/disjuntor.py:494–510,541–577,1343–1353,2592–2608,2741–2777,3889–3893,4304–4325,4394–4416,4595–4614` `bin/orcamento_contexto.py:114–174,265–340,426–441` `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720` `bin/relato.sh:57` `bin/gerar_sessao.py:45–76`
- **Codex, `~/.codex/sessions` e diretórios equivalentes:** `ler_semanal`, `leituras_semanais` via `orcamento_do_dia`, `tokens_por_papel` via ESTADO e `gerar_codex_estado.py::respostas` via ambos os caminhos de `codex_estado.sh`. **O literal «nenhum leitor sem teto no grep» já os cobre.** Eles leem conteúdo de sessão, e o aval proíbe leitor de transcript sem teto. A fonte Codex e a passagem indireta pelo ESTADO são fatos do censo, cobertos pelo mesmo escopo. `x_aval.txt:1` `app/docs/BACKLOG.md:2898` `bin/codex_limite_estado.py:99–124,127–169,185–213` `bin/gerar_estado.py:295–299` `bin/disjuntor.py:4395–4405` `bin/codex_estado.sh:15,24–27,69–70` `bin/gerar_codex_estado.py:77–104,162–171`
- **Eventos do wrapper:** incluir as leituras de `codex exec --json` para `thread_id` e eventos de erro. Usar a mesma porta com cursor transitório sobre o descritor já preso ao inode. O laudo identifica, com o ponto de uso, os registros operacionais sem conteúdo de sessão e as consultas apenas a nome, tamanho ou `mtime`. `x_contrato_c4.md:43` `app/docs/PROMPTS.md:3663` `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169` `bin/codex_limite_estado.py:22,27–55` `bin/alarme_sessao_ociosa.py:49–64` `bin/retencao_disco.py:343–355`

**C5.4 — Prova de passagem por chamador.** Para cada entrada real, o laudo aponta `arquivo:linha` da cadeia **chamador → porta única do cursor → primitiva de leitura**, a fonte, o teto de linha, o orçamento total de bytes da chamada e o limite de memória retida. Demonstrar os limites na entrada real, incluindo chamadas que percorrem vários arquivos. Uma anotação `le_com_cursor` ou `_linhas_brutas` só vale acompanhada do caminho demonstrado até a mesma porta. Um laço próprio com teto de linha, como o `_cache_do_dia` descrito no v8, reprova a unificação. O cursor só reutiliza resumo com prova de todo o prefixo. Troca de inode, truncamento ou falta dessa prova reiniciam o cursor. Leitura insuficiente mantém a decisão pendente, com placar parcial explícito. Demonstrar reescrita no meio com mesmo inode e tamanho, ganho de I/O no append, cauda provisória, linha acima de 64 MiB, trava ocupada e JSON escapado nos caminhos reais que decidem B3, B1, `/clear`, piso e laudo. `x_aval.txt:1` `x_contrato_c4.md:22–29` `x_confere_v8_r.md:19` `bin/disjuntor.py:864–927,4153–4172,4304–4325` `bin/hook_stop_fila1.py:1275–1285,1419–1427` `app/docs/LEIS.md:97,108` `CLAUDE.md:11–32`

### Reconferência

| Divergência do v8 | Resultado da leitura |
|---|---|
| C4.2 muda o objeto do SHA | **Resolvida no texto.** C5.1 coincide com a definição da cópia e do anexo da main: SHA-256 dos bytes do próprio `disjuntor.py`, com 16 dígitos hexadecimais. A concatenação pertence à candidata descrita pelo v8. `bin/disjuntor.py:829–833` `x_main_b3_codigo.txt:829–833` `x_confere_v8_r.md:16` |
| C4.2(a) reduz a prova | **Resolvida no texto.** C5.2 busca em todo `bin/` de produção e exige o caminho de gravação e conferência por consumidor. Na cópia, a retomada B3 confere o SHA em `:939–942`; o SHA do wrapper em `:1177` carimba a resposta promovida. `bin/disjuntor.py:939–942` `bin/codex_pergunta.sh:1170–1181` `x_confere_v8_r.md:17` |
| C4.3 exclui sessões Codex | **Resolvida no texto; aberta no código da cópia.** Os três caminhos de `codex_limite_estado.py` iteram sem teto de linha, e `respostas` lê o arquivo inteiro. C5.3 inclui os quatro e suas entradas indiretas. `bin/codex_limite_estado.py:99–124,131–162,185–213` `bin/gerar_codex_estado.py:77–104` `bin/gerar_estado.py:295–299` `bin/codex_estado.sh:24–27,69–70` |
| C4.3 aceita anotação como prova | **Resolvida no texto; aberta no código da cópia.** O B3 tem laço próprio em `:895–912`, e `_cache_do_dia` abre e itera separadamente em `:4314–4315`. A C5.4 reprova esses caminhos enquanto forem portas distintas. `bin/disjuntor.py:892–927,4304–4325` `x_confere_v8_r.md:19` |

O aceite final exige, na mesma volta, prova de morte dos mutantes `b` e `encolhe`, regex do `nao-sei`, B1 parcial e autoria do `python3 -`; medição dos dois hooks com transcript de pelo menos 1,7 GB; preservação de `prlimit` e cerca até o pouso; e próxima vaga Opus à frente de PAREI-ESTACIONA. O censo de selos deve ser recalculado pelo diff, com bateria host e suíte inteira verdes antes do Opus final. O RELATO atribui o `python3 -` ao Bash da sessão chamando `agentes_sem_entrega`. A execução em produção, o OOM das 03:00, a contenção carregada e os resultados na candidata ficam **[nao verificado]**. `x_aval.txt:1` `x_contrato_c4.md:26–29,54–55` `app/docs/RELATO.md:1236` `app/docs/BACKLOG.md:2898` `bin/codex_pergunta.sh:293–302` `.claude/skills/cura-e-selos/SKILL.md:38–51`

A reconferência acima é documental e estática. O vínculo Git da cópia com o hash declarado, a linha de aplicação do laço no RELATO, a chamada real de reconferência do C5 pelo wrapper e o recibo ficam **[nao verificado]**. A liberação do construtor depende da conferência e do registro pelo Code e, quando exigível, de verde com prova da chamada real e recibo de `bin/disjuntor.py --grava-confere`, ou dispensa literal. `CLAUDE.md:193–209` `bin/disjuntor.py:3530–3537,3561–3572,3735–3743`

## 11/12 14:43 · sessao 038fc4a5d145 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a contagem na validação direta de hora e selar a quitação | onde: app/chamados/services/validacao.py:849

**1. O bloqueio da c8 foi resolvido para `data_hora`. A validação direta de `hora` ainda perde a contagem.** Para a âncora, o retorno de `_materializar_uma` inicia `n_mat`, o lote pula o PK já tentado e a cauda usa esse total na resolução gravada por `DisputaSupervisao.fechar`. O selo sem colisão exige uma tentativa, uma única batida `E` de origem `disputa_ancora` e resolução com total `1`. Na colisão sem lastro, o POST exige devolução sob a mesma trava, resposta preservada e espelho intacto. `app/chamados/services/validacao.py:841–858` · `app/chamados/services/materializacao.py:2477–2489` · `app/chamados/services/materializacao.py:2524–2528` · `app/chamados/services/materializacao.py:2318–2323` · `app/chamados/models.py:2323–2334` · `app/chamados/tests/test_a27_recusa_com_dono.py:228–258`

Para `hora`, o sucesso da tentativa avulsa fica fora de `opcoes_do_lote` e a fila já exclui a pergunta materializada. Na sonda sem banco, a validação retornou `validada`, fez uma tentativa e simulou uma batida. A cauda fechou com **`0` em vez de `1`**. É a mesma perda de contagem apontada na c8, agora demonstrada no caminho de `hora` sem par. A ocorrência desse caso em produção fica [nao verificado]. `diff_c9_so.patch:30` · `app/chamados/services/validacao.py:843–850` · `app/chamados/services/validacao.py:871` · `app/chamados/services/materializacao.py:2388–2401` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:601–605`

**2. O contrato do carimbo está cumprido nos casos selados.** A porta relê a célula, exige `is True` e chama `carimbar` com autor e lavra estrita. A porta de identidade rejeita a via. O `False` do escritor impede o carimbo e só gera ocorrência se o motivo mudou. O A8 repete a chamada e exige uma entrada no escritor e uma ocorrência com autor. Nas seis injeções do par, o selo exige a mesma exceção, a instância restaurada e as fotos anteriores de perguntas, atos e ocorrências, sem batida nova. O retorno de colisão do registrador é simulado nesse selo. `app/chamados/models.py:3683–3697` · `app/chamados/models.py:3810` · `app/chamados/services/materializacao.py:1914–1947` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:111–193` · `app/chamados/tests/test_selo_a8_autor.py:59–79` · `app/chamados/tests/test_bug_par_projetado.py:1084–1111`

**3. Escopo.** O diff acumulado fornecido deixa fora a projeção D1, as alterações dos leitores D2, a relavra D3 e `vigia_fio`. Além do carimbo, o recorte muda a devolução e a quitação e antecipa toda validação direta `data_hora` sem carimbo, inclusive o sucesso sem colisão. Reusa a lâmpada, o C6 e a porta de fechamento. O tratamento de exceções relança a falha marcada da colisão e mantém o tratamento legado para as demais. A lavra estrita relança antes do fallback legado. Escrita em `app/docs` [nao verificado], pois o diff fornecido exclui esse diretório. `diff_c9.patch:1` · `app/chamados/services/validacao.py:294–322` · `app/chamados/services/validacao.py:841–858` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/services/materializacao.py:2514–2532` · `app/chamados/veredito_lavrado.py:273–282`

**4. Chamadores.** Regularizar, Fio e o backfill entram direto no lote. Para os três, o padrão `False` está correto. `models.py` reexporta a função e o passivo chama a cauda com seu próprio total. `opcoes_do_lote` nasce, recebe o retorno e é expandido dentro de `validar_pergunta`. O único caminho encontrado que perde um sucesso anterior ao lote é a validação direta de `hora` do item 1. O Resolver usa `somente_pergunta=True` e chama a cauda com contagem própria. `app/chamados/services/acoes_disputa.py:146` · `app/chamados/services/fio.py:941` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:233–235` · `app/chamados/models.py:5422` · `app/chamados/services/passivo_validado.py:476–481` · `app/chamados/services/validacao.py:765` · `app/chamados/services/validacao.py:848–871` · `app/ponto/services/veredito_celula.py:310–314`

**5. Mutantes.** Rodei 43 testes locais sem banco, todos verdes. Em memória, `m1` e `m2` deram uma falha cada nos 24 testes D2, zero erros, ambos na asserção da resolução com `0` em vez de `1`. A pista registra 217 verdes e duas falhas em cada mutante e na base. As asserções individuais com banco e a suíte inteira ficam [nao verificado]. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:601–605` · `app/chamados/tests/test_dia_batida_c1.py:33` · `x_red_c9.txt:1–4`

Dois mutantes sobreviveram aos 24 testes locais. Passar `ancora_materializada=True` sempre escapa porque o selo direto de colisão não confere o total. Trocar o incremento do lote por `n_mat = 1` também escapa porque o selo positivo tem só a âncora. Faltam asserções de total `0` para a âncora recusada e `2` para a âncora mais uma pergunta materializada pelo lote. Esses mutantes com banco ficam [nao verificado]. `app/chamados/services/validacao.py:850` · `app/chamados/services/materializacao.py:2515–2516` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:494–500` · `app/chamados/tests/test_a27_recusa_com_dono.py:228–258`

Os nove blobs da cópia conferem com o diff fornecido. A identidade Git integral e o estado em produção ficam [nao verificado]. `diff_c9.patch:1`

## 11/12 14:43 · sessao cf2be05ec28d · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**C57 — bloqueia 1.** Entreguei o relato com os 49 caminhos do checkpoint, zero reversões por falta de amparo no censo, os 20 labels do recorte e a mensagem de commit. [app/r.md:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:1) [nao verificado]

Corrigi a perda de alias nas folgas do vínculo, na decisão humana e nas trilhas da regeneração, e no carimbo das órfãs. Corrigi também o `NameError` que substituía a falha original na cascata do pai. [app/r.md:57](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:57)

**74 testes sem banco passaram.** Seis sondas falharam por asserção de negócio na base e nos mutantes testados em memória, e passaram na cópia corrigida. Os mutantes voltam a ler ou gravar no alias padrão, ou deixam de propagar a falha do pai. A matriz também descreve as retiradas ainda pendentes em ORM para rejunção, S143, guarda da regeneração, coletor, crédito parcial, baixa, retratação e trava da entrega. [app/r.md:83](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:83) [nao verificado]

**[nao verificado]** A regra desta volta veda acesso a banco. Ficam para a pista os REDs e mutantes ORM, a contenção PostgreSQL e a certificação. Também seguem pendentes o cenário dedicado de HX e a prova conjunta das duas fotos financeiras com o despacho do fato independente. [app/r.md:101](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:101)

## 11/12 14:39 · sessao eb122a31d854 · PAR-PELO-TURNO · construtor · origem=Code

A p10 está na cópia. No Partido e no Partido Noturno, a régua `legais` limita o ganho noturno à base gravada. A prova de 07:43 apurou **283 trabalhados, base 240, 43 pendentes na Gestão e HE automática 0**. [Motor](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:3298) · [Prova p5](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p5.py:20)

A sonda em memória deu `Ran 16 tests` / `OK`, com cadastro e células simulados nos três métodos que dependem do ORM. O mutante **P8-3** repôs a exclusão só no par que atravessa o marco. A asserção `(300, 283, 240, 0)` o derrubou ao receber `(300, 240, None, 0)`. O caso D1 passou. [Recibo dos testes e mutantes](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:32) [nao verificado]

**Dois bloqueios.** O Django parou antes da descoberta por falta de `django.core`. A lista integral dos 45 labels e a execução em Django ficam [nao verificado]. O selo de escopo original falhou no hash de `MotorTurnoPartido`. [Entrada do Django](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) · [Asserção do selo](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_c2u_escopo.py:81)

A tabela de gabaritos e a mensagem de commit proposta estão no [r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1). [nao verificado]

## 11/12 14:37 · sessao ccb3c2d23f75 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte Django e conferir os REDs | onde: app/manage.py:11

O diff cobre a terceira aquisição na sequência A → C → B. Com TXT vigente, o teste exige uma única consulta a K6 em `(B, 12, 2026)`, baixa com `processado_em`, preservação de `(2, 'erro anterior')` e zero pautas. Com B aberta, exige uma pauta de 60 min e a baixa. O caso de três divergências agora confere as três aquisições antes de verificar a mensagem de erro. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:494` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:504` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:540`

**RED-CERTO.** Na c8, os três testes de releitura passaram em memória com `range(limite - 1)`. Após a edição, rodei os mutantes em memória antes da execução com o laço original. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:368` `app/chamados/services/fabrica_da_celula.py:451`

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -450,3 +450,3 @@
     limite = 3
-    for _ in range(limite):
+    for _ in range(limite - 1):
         with transaction.atomic():
```

- **TXT vigente:** `self.assertEqual(self.aquisicoes, [1, 3, 2])` recebeu `[1, 3]`. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:497`
- **Competência aberta:** `self.assertEqual(self.aquisicoes, [1, 3, 2])` recebeu `[1, 3]`. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:507`
- **Três divergências:** `self.assertEqual(self.aquisicoes, [1, 2, 3])` recebeu `[1, 2]`. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:540`

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -450,3 +450,3 @@
     limite = 3
-    for _ in range(limite):
+    for _ in range(limite + 1):
         with transaction.atomic():
```

- **Três divergências:** `self.assertEqual(self.aquisicoes, [1, 2, 3])` recebeu `[1, 2, 3, 4]`. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:540`

Com o laço original, os cinco testes de `IntervaloReleituraTravadaTest` passaram em memória, com dublês para Django e ORM. O comando `PYTHONDONTWRITEBYTECODE=1 python3 manage.py test chamados.tests.test_intervalo_cadastrado_abaixo_do_minimo --settings=config.settings.ci` saiu com código 1 no import de `django.core`, antes de executar testes. Suíte Django [nao verificado]. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:368` `app/manage.py:11`

```text
Testa o limite de três aquisições na pauta de intervalo

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
quem-mais-le: consumidor da fila (app/chamados/reconciliador.py:1623), comando de consumo (app/chamados/management/commands/consumir_eventos_celula.py:31) e aba do DP (app/pautas/views.py:33).
LEI-AKITA: origem=app/chamados/services/fabrica_da_celula.py:421, testemunha=app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:219, RED=app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:497+app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:507+app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:540, padrao=idempotencia pela chave do fato
```

## 11/12 14:36 · sessao 29e974e3e1eb · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: redesenhar o selo por comportamento e integrar os leitores na f8 | onde: app/ponto/tests/test_contract_competencia_lavrada.py:219

**DECIDIDO PELA LEI L-001/L-002: (iii) REDESENHAR o selo da lavra, com o escopo integral da obra | contestavel.** O item (c) disparou porque F6 e F7 apontam para o mesmo arquivo e a contagem ficou em **3 → 3**. O Code confere a decisão, aplica e registra uma linha no RELATO antes de abrir a F8. Fechamento, D3-cartório, fila e FURO4 ficam na obra. Podem entrar em commits de integração da mesma obra, pois o BACKLOG diz expressamente «meia migracao nao pousa». `x_verif_f6_r.md:1` · `x_verif_f7_r.md:1` · `CLAUDE.md:193` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `app/docs/BACKLOG.md:2504` · `app/docs/PROMPTS.md:3341`

**Sim, o selo deve provar a origem pelo comportamento.** A LEI-AKITA 1/2 exige que a derivação more na fonte e que as testemunhas leiam o resultado. A técnica de prova é decisão técnica. Na F8, o aceite deve observar **uma chamada real por bloqueio exercitado e o valor efetivamente publicado**. Na regeneração, trilha e `barrados` recebem o mesmo retorno. Na edição barrada, `barrados` recebe o retorno da mesma autoridade. A F7 aceitou tanto a interpolação que zera a precisão da fonte quanto uma segunda chave `texto` que sobrescreve a primeira. Esses dois casos mudam a saída enquanto preservam a forma que o AST inspeciona. L-117 mantém a decisão nas leis existentes. `CLAUDE.md:11` · `CLAUDE.md:14` · `CLAUDE.md:199` · `app/docs/LEIS.md:138` · `app/ponto/management/commands/gerar_celulas.py:217` · `app/ponto/portas/celula.py:434` · `app/ponto/portas/celula.py:459` · `app/ponto/portas/celula.py:697` · `x_verif_f7_r.md:1`

**TRAVA JUIZ-NOVO.** A busca literal na cópia deu **zero ocorrências em CORTES.md**. `corte Ronald: juiz competencia_ja_paga nasce` consta em `PROMPTS.md:2328`, também reproduzido no anexo. A integração deve registrar esse corte já dado em CORTES.md, declarar o juiz em `core/juizes.py`, atualizar matriz e mapa e passar os selos. `app/docs/PROMPTS.md:2328` · `app/docs/PROMPTS.md:3555` · `app/docs/LEIS.md:69` · `app/core/juizes.py:352` · `app/core/contratos_estruturais.py:358` · `app/docs/MAPA-JUIZES.md:122` · `bin/tests/test_juiz_novo_tem_corte.sh:39` · `bin/tests/test_mapa_juizes.sh:45`

### Delta do contrato para a F8

1. **Lavra, regeneração.** Em `test_contract_competencia_lavrada.py`, montar 1 dia barrado e 1 alterado. Espionar a autoridade com delegação ao corpo real. Asserir 1 chamada com empresa, colaborador e janela esperados, e conferir o retorno integral na descrição da trilha, em `barrados_lavra` e no `barrados[0]['texto']` final. `app/ponto/tests/test_contract_competencia_lavrada.py:219` · `app/ponto/portas/celula.py:420` · `app/ponto/portas/celula.py:429` · `app/ponto/portas/celula.py:459`
2. **Lavra, edição.** Exercitar 1 dia barrado pela porta real. Asserir retorno `barrada`, 1 chamada e o valor integral no texto final. M1 e a segunda chamada por alias de atribuição ou `getattr` caem na contagem. M2, M3, `%.0s` e a segunda chave `texto` caem na asserção da saída publicada. `app/ponto/portas/celula.py:686` · `app/ponto/portas/celula.py:697` · `x_red_f7.txt:4` · `x_verif_f7_r.md:1`
3. **Fila, destino.** Fazer tarefa e partição consumirem a mesma decisão. Testar silêncio decidido em aberta sem âncora e com âncora terminal fora da fila, ambos sem oferta do Resolver. Esperar 1 destinatário admin e 0 pendências, badge e cobranças automáticas do colaborador. Entregue ou paga fora gera 1 linha `pk`/`colNN` para o DP. Ressuscitada sem ato conserva a fila da F2. M4 e o mutante que devolve silêncio decidido ao app caem nas asserções da partição e dos seus leitores. `app/chamados/services/pergunta_no_app.py:106` · `app/chamados/services/tarefa_do_dia.py:197` · `app/chamados/services/cobranca.py:45` · `app/api/views.py:2485` · `app/docs/CORTES.md:598` · `app/docs/PROMPTS.md:2472`
4. **Fila, acesso.** Exercitar o endereço publicado na tarefa e na gaveta, o GET da pergunta e o POST com efeito pela porta real. Cobrir `staff`, `admin_ti` e usuário sem permissão. Conferir a possibilidade de resolver ou cobrar caso a caso e a guarda do POST do colaborador. M5 cai no destino publicado. O mutante que libera o link a usuário recusado pela view cai na asserção que compara a oferta com a permissão efetiva. `app/colaboradores/views.py:953` · `app/colaboradores/views.py:1047` · `app/chamados/views_disputa_admin.py:38` · `app/chamados/views_disputa_admin.py:63` · `app/docs/CORTES.md:598`
5. **FURO4.** Pelas portas de criação e aprovação, testar TXT íntegro com 1 falta congelada e apurado diferente, matrícula sem número, TXT legado vazio e TXT inconferível. Conferir ato persistido e 1 pauta com o apurado e o entregue, indicando «indeterminado» e a causa quando couber. Na guardada, testar também que a emissão lê a falta congelada. M6/M7 e o mutante que volta a propagar a falha de conferência devem cair na asserção de conclusão e persistência. Capturar a exceção esperada no teste, fora do ato, antes de consultar o gravado. O recibo F7 traz `errors=2` para cada M6/M7. `app/docs/LEIS.md:155` · `app/docs/PROMPTS.md:3341` · `app/ponto/services/ausencia.py:262` · `app/ponto/services/ausencia.py:1058` · `x_red_f7.txt:9` · `x_red_f7.txt:10`
6. **Fechamento.** Em `test_marco_da_competencia.py`, passar pelo marco real e pelo recálculo. Em 10/2026, marca isolada dá `paga=True`, `exportada=False` e o cenário muda o gravado. Desfazer a marca dá `paga=False` com K6 falso. Holerite isolado dá `paga=False` no marco e mantém a lavra individual em K9. TXT vigente dá `paga=True` e `exportada=True`. Restaurar o filtro de holerite em `paga` cai na asserção do marco. A 09 guardada tem zero regravações pelo caminho genérico. `app/ponto/services/fechamento.py:1845` · `app/ponto/tests/test_marco_da_competencia.py:69` · `app/ponto/tests/test_guarda_10_b.py:163` · `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192` · `app/docs/CORTES.md:427` · `app/docs/PROMPTS.md:2967`
7. **D3-cartório.** Entrar por `julgar_colab` em `test_o261_julgamento_desfaz_carimbo.py`. Observar as travas reais na ordem Empresa → Colaborador → Disputa → Pergunta e o veto depois de C6, antes do descarimbo. Esperar 0 descarimbos em entregue ou paga fora e 1 no controle aberto elegível. Inverter a ordem deve cair na asserção de ordem ou do resultado do ato, com eventual erro de trava capturado no teste. Retirar o veto deve cair na asserção de 0 descarimbos. `app/ponto/services/cartorio.py:1006` · `app/ponto/services/cartorio.py:1091` · `app/ponto/services/cartorio.py:1159` · `app/chamados/services/relavra_via.py:230` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:142` · `x_verif_f7_r.md:1`
8. **Contagem.** Sai **1** pelo selo comportamental. Sai **1** quando os quatro caminhos de leitores estiverem integrados e o juiz registrado. Sai **1** pela certificação de pouso abaixo. Para cada cura, juntar RED na base pela asserção esperada, verde na candidata e mutante caindo na asserção indicada. Os 297 verdes focais do recibo F7 documentam aquele recorte. Suíte inteira, RED-CERTO de cada caso da F8 e validação final da árvore integrada [nao verificado]. `app/docs/PROMPTS.md:3225` · `x_red_f7.txt:3` · `.claude/skills/cura-e-selos/SKILL.md:44` · `app/docs/BACKLOG.md:2504`

### Pouso e pós-deploy [nao verificado]

- **Antes do pouso.** Comprovar, na árvore que vai pousar, a passagem da espinha pelos dois pontos do corte e a vaga na ordem viva. A cópia mostra a leitura pela sequência de atos em `models.py:364`. A linha histórica `fio.py:815` caiu em outro trecho, então a prova do segundo ponto precisa identificar o caminho correspondente. Passagem pelos dois pontos na árvore de pouso e vaga efetiva [nao verificado]. `app/docs/CORTES.md:581` · `app/docs/BACKLOG.md:1996` · `app/chamados/models.py:364` · `app/chamados/services/fio.py:815`
- **Antes do pouso.** Apresentar o DRY histórico com mês inicial e triplas por empresa até 08/2026. Na sombra com cadastro real, publicar quantos chamados saem da cobrança e seus destinos, quais colaboradores mudam de estado, a lista do DP por `pk`/`colNN`, o novo estoque do admin por colaborador, dia e empresa e o DIFF da 10 por colaborador e rubrica. **1.134 chamados e 620 colaboradores** são referências do corte. Surpresa nessa comparação exige **PAREI com a tabela**. O estoque do admin é informativo. Execução e números reais [nao verificado]. `app/docs/PROMPTS.md:2416` · `app/docs/PROMPTS.md:2970` · `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `x_verif_f7_r.md:1`
- **09/2026 protegida.** Preservar a entrada em `GUARDA_COMPETENCIA`, o gravado e o TXT. A sombra deve comprovar, por leitura, igualdade dos hashes antes/depois do gravado e do conteúdo do TXT. A anotação antiga do BACKLOG sobre retirar a linha de 09 cede ao corte posterior que mantém a 09 e retira a 10. Hashes reais e texto do ato `EC141-PA9-PA10-1112-1250` [nao verificado]. `app/docs/BACKLOG.md:2504` · `app/docs/PROMPTS.md:2967` · `app/docs/LEIS.md:156` · `app/docs/CORTES.md:581` · `app/ponto/services/fechamento.py:39`
- **Pós-deploy.** Ronald marca 10/2026 das empresas **2, 3 e 4** pela tela, com trilha e desfazimento pela mesma tela. O DIFF apresenta o devido apurado ao DP. O valor pago fora fica [nao verificado]. `app/docs/CORTES.md:581` · `app/docs/BACKLOG.md:2504` · `app/docs/PROMPTS.md:2970`

A cópia contém o selo por contagem textual em `:219` e uma fixture em `:50`. O selo AST da F7 em `:50` e seus resultados vêm dos anexos. Identidade Git da cópia e parentesco com `173d658ae` [nao verificado]. `app/ponto/tests/test_contract_competencia_lavrada.py:50` · `app/ponto/tests/test_contract_competencia_lavrada.py:219` · `x_verif_f7_r.md:1` · `x_red_f7.txt:3`

## 11/12 14:35 · sessao bfc7d7cc94b2 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

RESUMO: vermelho | proximo: alinhar os três selos c36 ao censo estático e rodar o recorte ORM | onde: app/ponto/tests/test_oraculo_r1_c36.py:25

O diff da c48 abrange quatro arquivos de teste. O censo estático encontrou **11 chamadas do piso em sete sítios** e **três chamadores da composição**. A mesma resolução conta as chamadas e identifica a origem das publicações e delegações opacas. `juizes novos=0`. [Inventário](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:24) · [Resolução](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:415) [nao verificado]

**Execução local.** Na base `76d8d147981773eef4b520a76d0a16c6d4938734`, com Python 3.12.3, passaram 24 testes de censo e independência. Em memória também passaram a ocupação posicional, os dois testes da c34, os 14 da bateria R1 e os dez da c39. Na c39, a sonda usou `Command.handle`, `carregar_periodo`, o leitor de previsto, a régua e `_intra_minima` reais, com consultas e vínculos em memória. A execução com Django e ORM reais fica **[nao verificado]**. O carregamento direto da c39 parou em `ModuleNotFoundError: No module named 'django.db'`. `app/ponto/tests/test_oraculo_r1_c33.py:466` · `app/ponto/tests/test_oraculo_r1_independencia.py:190` · `app/ponto/tests/test_oraculo_r1_bateria.py:41` · `app/ponto/tests/test_oraculo_r1_c39.py:13`

**Vermelho fora do recorte.** Rodei os seis testes da c36. Três ainda exigem observação em execução: propagar um `RuntimeError` da inicialização, observar duas execuções de uma única expressão e detectar `sys.setprofile(None)`. Nos três casos, a asserção recebeu `AssertionError not raised`. A c36 fica fora do censo fechado de escrita. `app/ponto/tests/test_oraculo_r1_c36.py:25` · `app/ponto/tests/test_oraculo_r1_c36.py:32` · `app/ponto/tests/test_oraculo_r1_c36.py:52`

## RED-CERTO

Os dois escapes da c47 falharam na base antes da troca do censo. Nos dois, faltou a rejeição esperada em `leitor.py:13`. Os demais resultados abaixo são de mutações isoladas em memória. `app/ponto/tests/test_oraculo_r1_c38.py:78`

```text
CENSO — mutante | asserção | esperado → observado

D1 — Ignorar a opacidade em contar.
c38:78 e c38:109, assertRaisesRegex.
Delegação opaca em leitor.py:13 nos dois finalizadores e em entrada.py:5
no callback embrulhado → AssertionError not raised nos três casos.

D2 — Reprovar toda delegação em contar.
c38:93 e c38:104, inventário.
Uma chamada para cada alvo resolvido e zero para a finalização sem vínculo
→ delegação opaca indevida em entrada.py:5 e leitor.py:12, respectivamente.

U1 — Processar todos os imports no começo de bloco.
c38:143 e c38:189, inventário e assertRaisesRegex.
Reimportação posterior, módulo leitor.py:2 e função leitor.py:3, 1 → 0.
Ponte opaca, módulo e função, publicação opaca: ponte.py:3 → nenhum erro.

U2 — Descartar a reimportação do neutro em importar.
c38:143 e c38:189, inventário e controle sem chamadas.
Reimportação anterior, módulo leitor.py:3 e função leitor.py:4, 0 → 1.
Controle da ponte anterior, zero chamadas e nenhum erro → publicação opaca: ponte.py:3.

I1 — Devolver _AUSENTE para índice literal em resolver.
c38:163, inventário. leitor.py:2, índices 0 e -1, 1 → 0.

I2 — Excluir aliases de módulo dos nomes publicados em estrela. [nao verificado]
c38:163, inventário. leitor.py:2, atributo direto e dois índices, 1 → 0.

I3 — Substituir as sequências literais importadas por _Opaco em importar.
c38:117, inventário. leitor.py:2, quatro formas de declarar __all__, 1
→ publicação opaca: ponte.py:2.

I4 — Reprovar módulo externo em estrela.
c38:129, inventário. Zero chamadas → estrela externa: externo.

I5 — Suprimir a gravação de atributo do módulo em gravar.
c38:180, inventário. A chamada capturada continua em leitor.py:6.
A leitura do atributo atualizado em leitor.py:7, 0 → 1.

O1 — Suprimir a rejeição do alvo opaco em chamar.
c38:209 e c38:227, assertRaisesRegex.
Publicação opaca em ponte.py:2 no alias, leitor.py:2 nos dois casos locais
e ponte.py:3 ou ponte.py:2 nas estrelas → AssertionError not raised.

O2 — Aceitar nome ausente de __all__ em estrela.
c38:239, assertRaisesRegex.
Publicação inválida em ponte.py, nome 'ausente' → AssertionError not raised.

C1 — Atribuir 1 ao contador em vez de acumular em chamar.
c38:173, inventário. Duas expressões em leitor.py:2, 2 → 1.

Alias extra — Capturar piso_intervalo_art71 como _piso_capturado e acrescentar
a chamada no ramo da praça na cópia em memória de regua_cct.py.
c33:453, inventário. core/regua_cct.py:395, regua_para, 0 → 1.
```

Na sonda da c39, o comparador recebeu `460` com espelho vazio e com espelho em `123`. Com o espelho fixo em `123`, alterar a pausa cadastrada de `20` para `40` levou o R1 a `440`. No CSV, o caso vazio publicou batidas e pausa. O campo `piso_min` recebeu `460` e `440` nas duas linhas divergentes. Nos dois switches, o devido nas quatro bordas foi `0/15/15/60`, com aplicado `15` em `241` e `360`. `app/ponto/tests/test_oraculo_r1_c39.py:374` · `app/ponto/tests/test_oraculo_r1_c39.py:395` · `app/ponto/management/commands/e6_oraculo.py:395`

```text
BATERIA — mutante | asserção | esperado → observado na sonda em memória

M1 — Usar bruto no piso devido. c39:265, switches 0 e 1.
Jornada entregue à autoridade [300] → [480].

M2 — Usar previsto zero diretamente no piso devido. c39:278, switches 0 e 1.
Jornada entregue à autoridade [480] → [0].
No original, o leitor devolveu 0 e o CSV publicou devido e aplicado 60. [nao verificado]

M3 — Passar praca=None. M4 — Consultar a régua na data de fechamento.
c39:299, switch 1. Cada mutante isolado.
CSV (30, CCT da praça) → (100, CCT da empresa).
Contador {'CCT da praça': 1} → {'CCT da empresa': 1}.

M5 — Substituir a autoridade por tabela via map com apelido. c39:438.
Switch 0, retornos controlados 35 e 45: CSV (35 ou 45, motivo vazio)
→ (30, duracao declarada). Contador {} → {'duracao declarada': 1}.
Switch 1, mesmos retornos: CSV (35 ou 45, legal (empresa sem regime
declarado: Empresa E6)) → (30, duracao declarada). O contador troca
a chave legal por 'duracao declarada', mantendo 1.
Controle 20 → 30, com devido e aplicado 30 e motivo 'duracao declarada'. [nao verificado]

M6 — Retirar ativo=True da consulta. c39:359, switch 1.
O RED isolado ocorreu em 'aplicação selecionada', empresa → praça.
CSV (100, CCT da empresa) → (30, CCT da praça).
Contador {'CCT da empresa': 1} → {'CCT da praça': 1}.

M7 — Apagar previsto = int(bruto_min) no aplicado. c39:278, switches 0 e 1. [nao verificado]
'Piso aplicado no CSV' {'60'} → {'0'}. O devido permaneceu 60. [nao verificado]

Vínculo — Consultar o vínculo na data de fechamento. c39:327, switch 1.
Praça do dia → praça do fechamento. CSV e contador repetem o RED de M3.

Vigência — Remover o limite inicial da convenção. c39:344, switch 1.
CSV e contador repetem o RED de M6.

Bordas — Consultar 240 só no aplicado aos 241 e 361 só no aplicado aos 360. [nao verificado]
c39:374, cada mutante isolado nos switches 0 e 1.
'Piso aplicado no CSV' {'15'} → {'0'} aos 241 e {'15'} → {'60'} aos 360. [nao verificado]
O devido permaneceu 15 em todos os casos.

Independência — Trocar resposta.minutos pelo realizado do espelho somente
no argumento do comparador. c39:395.
'R1 e espelho entregues ao comparador' [(460, 123)] → [(123, 123)].
```

## Reprodução e relação nominal

A c39 instala e restaura cada mutante em memória durante o próprio teste. Para repetir os mutantes do censo, faça uma substituição por vez no método indicado e rode o ID da asserção com `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest <ID>`, a partir de `app/`. O exemplo `ponto.tests.test_oraculo_r1_c38.SeloDoPisoC38Test.test_delegacao_opaca_na_finalizacao_aponta_o_inicio_da_thread`, com a condição de opacidade em `contar` substituída por `False`, reproduz os dois REDs de D1. `app/ponto/tests/test_oraculo_r1_c33.py:415` · `app/ponto/tests/test_oraculo_r1_c38.py:78` · `app/ponto/tests/test_oraculo_r1_c39.py:51`

O recorte proposto tem **54 métodos nominais**, incluindo os três do recibo de ambiente. Os arquivos selecionados não declaram skip. A contagem efetiva e um eventual skip da pista ficam **[nao verificado]**. `app/core/tests/test_ambiente_do_run.py:43` · `app/ponto/tests/test_oraculo_r1_c38.py:77` · `app/ponto/tests/test_oraculo_r1_c39.py:80`

```bash
bin/suite.sh --dir /home/ronald/wt-codex-oraculo-e6-43-defeitos-174316 --only "ponto.tests.test_oraculo_r1_c33 ponto.tests.test_oraculo_r1_c34 ponto.tests.test_oraculo_r1_c35 ponto.tests.test_oraculo_r1_c37 ponto.tests.test_oraculo_r1_c38 ponto.tests.test_oraculo_r1_c39 ponto.tests.test_oraculo_r1_bateria ponto.tests.test_oraculo_r1_independencia core.tests.test_ambiente_do_run" -- --verbosity 2
```

`RegraC33Test` · `app/ponto/tests/test_oraculo_r1_c33.py:465`

```text
test_ocupacao_posicional_preserva_o_menor_custo_e_abstem_no_empate
test_piso_legal_e_precedencia_passam_pela_regua_comum
```

`SeloDoPisoC34Test` e `SerieDoE6C34Test`, respectivamente · `app/ponto/tests/test_oraculo_r1_c34.py:15` · `app/ponto/tests/test_oraculo_r1_c34.py:31`

```text
test_selo_rejeita_precedencia_por_apelido_atribuido
test_csv_publica_560_com_carimbo_distinto_do_historico
```

`SeloDoPisoC35Test` · `app/ponto/tests/test_oraculo_r1_c35.py:8`

```text
test_rejeita_apelido_atribuido_na_dependencia_transitiva
test_rejeita_leitura_adicional_nos_leitores_exercitados
```

`SeloDoPisoC37Test` · `app/ponto/tests/test_oraculo_r1_c37.py:46`

```text
test_descobre_e_conta_chamadas_por_import_estrela
test_import_estrela_respeita_ocultacao
```

`SeloDoPisoC38Test` · `app/ponto/tests/test_oraculo_r1_c38.py:77`

```text
test_delegacao_opaca_na_finalizacao_aponta_o_inicio_da_thread
test_fugas_do_censo_estatico_apontam_o_consumidor
test_delegacao_com_alvo_resolvido_conta_o_sitio_sem_executar
test_delegacao_opaca_sem_vinculo_com_o_piso_fica_fora_do_censo
test_callback_opaco_de_leitor_aponta_a_delegacao
test_estrela_com_all_literal_importado
test_estrela_externa_e_ciclo_sem_vinculo_preservam_o_neutro
test_reimportacao_anterior_ou_posterior_no_modulo_e_na_funcao
test_apelido_de_modulo_reexportado_e_tupla_indexada
test_conta_duas_expressoes_na_mesma_linha
test_from_captura_o_nome_e_atributo_le_o_vinculo_atual
test_reimportacao_anterior_ou_posterior_a_publicacao_opaca
test_publicacao_opaca_consumida_aponta_a_origem
test_estrela_consumida_com_publicacao_opaca_aponta_a_origem
test_estrela_com_publicacao_invalida_identifica_o_modulo
```

`PisoNoE6Test` · `app/ponto/tests/test_oraculo_r1_c39.py:80`

```text
test_leitor_devolve_300_e_a_autoridade_recebe_previsto_em_vez_de_bruto_480
test_celula_sem_geradora_nem_vinculo_publica_piso_devido_e_aplicado_sobre_bruto_480
test_praca_vigente_so_no_dia_trabalhado_vence_empresa
test_vinculo_do_dia_trabalhado_fornece_praca_quando_o_posto_muda_no_fechamento
test_praca_com_vigencia_futura_cede_para_convencao_da_empresa_no_dia
test_convencao_inativa_da_praca_cede_para_convencao_ativa_da_empresa
test_quatro_bordas_do_art71_nos_dois_estados_do_switch
test_r1_entregue_ao_comparador_e_publicado_no_csv_depende_do_cadastro
test_precedencia_dos_valores_e_empate_de_aplicacoes_cct
test_retorno_da_autoridade_muda_piso_devido_e_pode_mudar_o_vencedor
```

`BateriaR1` · `app/ponto/tests/test_oraculo_r1_bateria.py:41`

```text
test_madrugada_na_borda_da_competencia
test_madrugada_sem_entrada_e_com_volta
test_pareamento_l115_posicao_e_controle_bug144
test_vao_c9_e_duas_pontas_do_cadastro
test_pausa_fixa_individual_e_recortada
test_pausa_por_duracao_e_fixo_sem_janela
test_abstem_no_residuo_sem_bordas
test_pausa_livre_no_noturno_da_faixa_sem_numero_pontual
test_comparador_expoe_mudanca_e_pago_sozinho_fica_sem_numero
test_intermitente_sem_marcos_preserva_os_instantes_sem_atribuir_a_vespera
test_pausa_mista_col114_do_cru
test_l073_espera_o_instante_final_do_plantao
test_celula_congelada_com_geradora_fora_da_vigencia
test_projecao_crua_retratacao_e_fuso_no_corte
```

`SeloR1` · `app/ponto/tests/test_oraculo_r1_independencia.py:180`

```text
test_fronteira_do_valor_e_dos_dados
test_a_porta_do_piso_protege_a_mesma_leitura_e_a_mesma_instancia
test_a_leitura_do_piso_exige_o_dia_e_o_bruto_da_consulta
test_a_leitura_do_piso_proibe_a_substituicao
```

`AmbienteDoRunTest` · `app/core/tests/test_ambiente_do_run.py:43`

```text
test_imprime_o_ambiente_do_run
test_argv_do_test_e_o_que_vem_depois_de_test
test_argv_que_nao_cabe_numa_palavra_nao_se_representa
```

## Mensagem de commit para `r.md` [nao verificado]

O conteúdo do `r.md` segue nesta resposta. A lista fechada de escrita do brief autoriza os arquivos de teste. [nao verificado]

```text
Redesenhar o censo do piso e provar a origem do valor do R1

OBRA: ORACULO-E6-43-DEFEITOS

quem-mais-le: escala/models.py:594, core/regua_cct.py:189, ponto/calculador/periodo.py:208, ponto/calculador/regras.py:676, ponto/motor_calculo_v2.py:2084, escala/tests/test_w6x1_horario_por_dia.py:30, ponto/tests/test_inventario_escala.py:486. A composição tem chamadores em core/regua_cct.py:228, core/regua_cct.py:400 e core/regua_cct.py:478. O comparador recebe o R1 em ponto/management/commands/e6_oraculo.py:396.

LEI-AKITA: origem=app/ponto/tests/test_oraculo_r1_c33.py:415, testemunha=app/escala/models.py:6 e app/ponto/oraculo_r1_dados.py:239, RED=app/ponto/tests/test_oraculo_r1_c38.py:78 e app/ponto/tests/test_oraculo_r1_c39.py:374 e app/ponto/tests/test_oraculo_r1_c39.py:395, quem-mais-le=app/ponto/tests/test_oraculo_r1_c33.py:24, juizes novos=0, padrao=fitness function
```

## 11/12 14:35 · sessao c8081dcb3cd2 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir C4.2 e C4.3 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:482

### Q1 — Âncoras do aval

| Âncora | Conferência na cópia |
|---|---|
| `:965–991` | Confere por função. `_b3_retoma` valida identidade, inode, tamanho e guardas. A leitura incremental usa essa retomada e reinicia no byte zero quando ela falha. `x_aval.txt:1`, `bin/disjuntor.py:967–997,1007–1010,1051–1055` |
| `:463` | C4.1 corrige a referência de C3.1. A linha `:463` está vazia. `_b3_codigo` está em `:920–922` e delega a `_codigo`. `_COD` está em `:479` e a definição de `_codigo` começa em `:482`. A definição anterior em `:829–833` consta no anexo da main. `x_contrato_c4.md:51,58`, `bin/disjuntor.py:463,479–490,920–922`, `x_main_b3_codigo.txt:829–833` |
| `:3936` | Confere por função. `_cache_do_dia` está em `:4457–4475` e pode devolver a soma acumulada após erro. A antiga `:3936` cai no censo de aberturas na cópia. `x_aval.txt:1`, `bin/disjuntor.py:3931–3939,4457–4475` |
| `bin/gerar_sessao.py` | Confere. `acoes` percorre o transcript com iteração de texto sem limite de linha. `main` chama `acoes`, e o RELATO chama o gerador. `x_aval.txt:1`, `bin/gerar_sessao.py:34,45–76,85–99`, `bin/relato.sh:57` |

As correções de C2 também apontam para os caminhos certos da porta do laudo, do ESTADO, do CLI do piso e do filtro de ID do Stop. A origem histórica das numerações e a vinculação Git da cópia ao hash declarado ficam [nao verificado]. `bin/disjuntor.py:2745–2761,2798–2815,4306,4551–4573,4750–4769`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536`

### Q2 e divergências anteriores — Escopo e prova

- **aval nao confere: C4.2 mantém uma identidade única, mas muda o que “sha do arquivo” identifica.** O anexo da main calcula o SHA-256 dos bytes do próprio `disjuntor.py`, com 16 dígitos hexadecimais. A cópia calcula um SHA-256 sobre a concatenação dos bytes de `disjuntor.py` e `orcamento_contexto.py`. Assim, uma alteração só em `orcamento_contexto.py` também invalida o resumo B3. C4.2 elimina a condicional da C3 e fixa o cálculo da v4, mas a equivalência ao método literal segue sem fechar pela LEI-AKITA 9. A referência às máquinas do cursor também está deslocada. A máquina do piso está em `:313–343` e sua chamada ao cursor em `:377–386`. `:398–418` é a semeadura, e `:504` abre o CLI. `x_aval.txt:1`, `x_contrato_c4.md:52,59`, `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:479–490,920–922,972–973,1036–1039`, `bin/orcamento_contexto.py:313–343,377–386,398–418,504–513`, `CLAUDE.md:31–32`, `app/docs/LEIS.md:62`
- **aval nao confere: C4.2(a) reduz a prova de identidade.** O `grep` literal nos quatro arquivos confirma um único cálculo de identidade nesse recorte. Os hashes da guarda e do selo têm funções próprias. O comando retira o wrapper que C3.2 explicitava e deixa de fora os dois módulos de leitura de sessões Codex. O SHA do wrapper na cópia é o da resposta promovida, usado no recibo da chamada. A prova de regra única precisa cobrir todos os leitores do censo que gravem ou confiram resumo. `x_contrato_c4.md:43,52,59`, `bin/disjuntor.py:482–490,909–922`, `bin/codex_pergunta.sh:1170–1181`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `bin/gerar_codex_estado.py:77–104`
- **aval nao confere: C4.3 amplia a busca de arquivos, mas reduz o universo que precisa passar pelo cursor.** O `grep` literal encontrou os dois módulos antes omitidos. A classe (1), porém, admite só sessões Claude, e a classe (2) exige que o JSONL esteja fora de uma sessão. `codex_limite_estado.py` lê sessões de `~/.codex/sessions` sem limite de linha, inclusive pelo caminho do ESTADO. `gerar_codex_estado.py` lê arquivos da mesma fonte inteiros e extrai as respostas finais. Esses leitores ficam sem classe aplicável. Os eventos do wrapper são outra fonte: saem de `codex exec --json`, são gravados em `logs/codex` por padrão e seguem no inventário exigido por C2. O `grep` serve para descoberta, e a prova precisa seguir os chamadores. Por exemplo, `bin/codex_estado.sh` chama o gerador e fica fora da saída desse padrão. `x_aval.txt:1`, `x_contrato_c4.md:9,22,43,51,53,60`, `bin/codex_limite_estado.py:99–124,127–162,185–213`, `bin/disjuntor.py:4551–4567`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_estado.sh:15,24–27,69–70`, `bin/codex_pergunta.sh:167,995–1005,1085–1088,1142–1150,1169`
- **aval nao confere: C4.3 aceita a anotação `le_com_cursor`/`_linhas_brutas` sem exigir prova de passagem pela porta comum.** Na cópia, `_cache_do_dia` já chama `_linhas_brutas` diretamente, com teto de linha e laço próprio. O cursor usa outro laço de leitura. Marcar os dois caminhos como equivalentes deixaria passar a duplicação que o aval e o contrato C mandam curar. O aceite deve demonstrar, por chamador, a passagem pela porta única, o teto efetivo e o orçamento da chamada. `x_aval.txt:1`, `x_contrato_c4.md:12,22–25,60`, `bin/disjuntor.py:493–511,1000–1027,1058–1066,4457–4475`, `CLAUDE.md:11–16,22–32`

Dos pontos retomados pela v7, a âncora de `_b3_codigo` está corrigida e a condicional saiu. A identidade literal e a cobertura do aceite seguem divergentes. A comparação integral com `x_confere_v6_r.md` fica [nao verificado], pois o seu texto não está no material fornecido. `x_confere_v7_r.md:1`, `x_contrato_c4.md:49–60`

C3.5 confere como obrigação do laudo final. Seguem devidos na mesma volta o mutante `b`, a regex do `nao-sei`, o B1 parcial e a atribuição do `python3 -`, além da ordem da próxima vaga Opus à frente da PAREI-ESTACIONA e da preservação de `prlimit` e cerca até o pouso. O RELATO atribui o `python3 -` ao Bash da própria sessão chamando `agentes_sem_entrega`. Os resultados da candidata, a execução em produção, a ordem executada e a contenção efetivamente carregada ficam [nao verificado]. `x_aval.txt:1`, `x_contrato_c4.md:44,55`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`, `app/docs/RELATO.md:1236`, `app/docs/PROMPTS.md:3663`

### Q3–Q6

- **Q3 confere no texto.** `juiz unico` faz parte de `B3_LEIS`. O B3 guarda o merge de mão única da obra, e a fila pendente gera aviso no Stop. O registro da liberação desta obra no topo e seu efeito ficam [nao verificado]. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere no texto.** O contrato exige os seis campos LEI-AKITA no commit, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. O recibo e a realização do padrão no diff ficam [nao verificado]. `x_contrato_c4.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49,53–62`
- **Q5 confere, 39 selos no recorte declarado.** Apliquei a fronteira de nome de arquivo ou módulo do JUIZ-FECHADA aos `bin/tests/test_*.sh`. Os seis nomes da C2 dão 37. Acrescentar o wrapper traz exatamente `test_acorda.sh` e `test_codex_sonda.sh`. O diff da candidata determina o recálculo, e a bateria host inteira e a suíte inteira verde seguem devidas antes do Opus final. Resultados [nao verificado]. `x_contrato_c4.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** O Opus constrói em `wt-*` o diff inteiro que toca a pétrea, inclusive os módulos comuns do mesmo diff. O Opus final completo carimba. `x_contrato_c4.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A obra volta ao chat antes de abrir construtor. O rito, quando exigível, pede reconferência verde com prova da chamada real pelo wrapper e recibo do escritor existente, ou dispensa literal. A aplicação registrada do disparo de 2 para 4 e o recibo ficam [nao verificado]. As correções de escopo e prova se resolvem pela lei escrita, sob L-004, L-081 e L-117. `x_aval.txt:1`, `x_contrato_c4.md:3`, `x_preverif_v4_r.md:1`, `CLAUDE.md:185–209`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`, `app/docs/LEIS.md:62,108,138`

## 11/12 14:33 · sessao d8dfa640b8a0 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: achado | proximo: testar a terceira aquisição com TXT vigente na empresa de destino | onde: app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:504

**1. Bloqueio da c7 resolvido.** Se a leitura inicial aponta A e a releitura sob a trava do colaborador aponta B, a c8 manda desfazer a transação da tentativa e recomeça por B. Com B estável, confere a trava, passa o colaborador relido ao `competencia_do_fato` para obter o corte de B e consulta o K6 existente. TXT vigente encerra a etapa antes do previsto, da leitura do intervalo e da escrita da pauta. O teste exige K6 em `(B, 12, 2026)`, preservação de `(tentativas, erro)` e baixa do evento. Com B aberta, exige uma pauta de 60 min. Concorrência real em PostgreSQL [nao verificado]. `app/chamados/services/fabrica_da_celula.py:449` `app/chamados/services/fabrica_da_celula.py:462` `app/ponto/services/fechamento.py:1922` `app/core/juizes.py:352` `app/folha/export.py:693` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:460`

**2. m1 e a base caem pelo motivo certo na transferência.** A asserção da linha 464 é de negócio. O evento deveria preservar `(2, 'erro anterior')`, mas ficou com três tentativas e erro de trava, tanto com B vigente quanto com B aberta. Reproduzi as duas falhas em memória com m1 e com a fábrica c7 reconstruída, cujo blob confere com o índice do delta. O `MaybeEncodingError` ocorreu ao serializar essas falhas no runner paralelo, conforme o recorte. A asserção da linha 504, isolada, verifica texto. As asserções seguintes verificam a falha observável do evento e zero chamadas a K6, mas deixam passar uma implementação que desiste após duas aquisições e escreve “3 tentativas”. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:464` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:491` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:504` `x_diff_c7_c8.patch:2` `x_recorte_c8.txt:7`

**3. Escopo do aval atendido na etapa nova.** Para o molde da pk 590, código 157, 720 min e intervalo zero, o teste exige 60 min de intrajornada indenizada e uma pauta de cadastro ao DP. A etapa usa o piso e os juízes existentes. O diff traz zero ramos SDF, zero alterações na `GUARDA_COMPETENCIA` ou na porta financeira da REGEN e zero juízes novos em `core/juizes.py`. Em competência entregue, a etapa para em K6. A baixa em `processado_em` é escrita na fila. `x_aval_0912.txt:1` `x_diff_base_c8.patch:1` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:79` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:113` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:381` `app/chamados/services/fabrica_da_celula.py:413` `app/chamados/services/fabrica_da_celula.py:468` `app/chamados/reconciliador.py:1643`

O leitor estrito propaga cadastro malformado. O `ValidationError` do validador de piso sinaliza a insuficiência prevista pelo ramo (b). Após três divergências, o laço levanta `EntregaNaoTravada` ao consumidor, que registra traceback, mantém pendentes os eventos daquela data, incrementa `tentativas` uma vez e devolve a falha ao comando no resumo da rodada. `app/ponto/juiz_batida.py:158` `app/escala/models.py:592` `app/chamados/services/fabrica_da_celula.py:450` `app/chamados/services/fabrica_da_celula.py:479` `app/chamados/reconciliador.py:1615` `app/chamados/reconciliador.py:1630` `app/chamados/reconciliador.py:1644` `app/chamados/management/commands/consumir_eventos_celula.py:31`

**4. Ordem de travas e contraexemplos.** A etapa roda após o `atomic` da fábrica anterior e da HE e toma Empresa → Colaborador, a mesma ordem do fechamento. Se já houver trava de colaborador, exige a precedência da empresa. Há teste para a ordem inversa. A porta de transferência troca a empresa do cadastro e grava sob a mesma trava de colaborador, o que situa a corrida antes da aquisição dessa trava pela pauta. `app/chamados/reconciliador.py:1607` `app/chamados/services/fabrica_da_celula.py:449` `app/folha/export.py:643` `app/ponto/services/fechamento.py:2253` `app/colaboradores/views.py:1469` `app/colaboradores/services/colaborador.py:84` `app/colaboradores/services/colaborador.py:152` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:357`

- **Aberto e exportado no mesmo lote.** O teste exige que só o dia aberto chegue ao previsto e ao cadastro. Ele fica pendente com o erro. O exportado conserva `tentativas` e `erro` e recebe `processado_em`. A marcação de falha da pauta filtra pela data. `app/chamados/reconciliador.py:1630` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:301`
- **Duas rodadas.** Dois eventos novos do mesmo dia de 720 min deixam uma única cabeça de 60 min. A consulta que antecede a escrita inclui cabeças concluídas, e o teste de replay confirma que a pauta fechada permanece fechada. A decisão sobre a unidade da pauta continua com Ronald. `app/chamados/services/fabrica_da_celula.py:421` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:219` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:245` `x_verif_c7_r.md:27`

**5. Quem mais lê.** O reconciliador é o único chamador de produção localizado para a etapa. O cron aciona o comando que expõe falhas, adiamentos, pendentes e mortos. A aba do DP lê a pauta e seu contador. No diff contra a main, o juiz da batida, o motor v2, o calculador e `diff_calculador` usam o modo padrão de `intervalo_cadastrado`. A pauta é quem opta pela leitura estrita. `app/chamados/reconciliador.py:1623` `app/config/crons.py:394` `app/chamados/management/commands/consumir_eventos_celula.py:31` `app/pautas/services.py:203` `app/pautas/views.py:29` `app/ponto/juiz_batida.py:374` `app/ponto/juiz_batida.py:416` `app/ponto/motor_calculo_v2.py:935` `app/ponto/calculador/periodo.py:514` `app/ponto/calculador/alimentacao.py:471` `app/ponto/calculador/alimentacao.py:579` `app/ponto/management/commands/diff_calculador.py:170` `app/chamados/services/fabrica_da_celula.py:413`

**6. Mutante sobrevivente.** Troquei em memória `range(limite)` por `range(limite - 1)`, mantendo `limite = 3`. Os três testes novos passaram com dublês. Em A → C → B, com B estável e TXT vigente, a c8 adquiriu A, C e B, consultou K6 em B e deu baixa preservando `(2, 'erro anterior')`. O mutante adquiriu só A e C, fez zero chamadas a K6 e deixou o evento pendente com `tentativas=3` e a mensagem “mudou nas 3 tentativas”. Sobrevivência nos 443 testes [nao verificado]. `app/chamados/services/fabrica_da_celula.py:450` `app/chamados/services/fabrica_da_celula.py:479` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:378` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:491`

O recorte registra 443 testes OK na candidata. Os oito blobs da cópia conferem com os índices fornecidos. Identidade do commit inteiro, competência efetiva, TXT, pauta e pagamento da pk 590 em produção [nao verificado]. `x_recorte_c8.txt:1` `x_diff_base_c8.patch:1` `x_aval_0912.txt:1` [nao verificado]

## 11/12 14:30 · sessao c4c45951a0bd · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o selo, alinhar os leitores e certificar a sombra antes do pouso | onde: app/ponto/tests/test_contract_competencia_lavrada.py:50

Os oito arquivos alterados conferem com os identificadores de blob do diff fornecido. A identidade Git da árvore inteira e o parentesco do commit ficam [nao verificado]. `diff_f7.patch:1` [nao verificado]

## 1. Os três bloqueios da F6

| Bloqueio | Veredito e prova |
|---|---|
| Selo da lavra | **Curado com desvio.** As duas portas guardam o retorno da autoridade em uma variável e a F7 elimina a inicialização redundante. O selo novo mata M1–M3, mas ainda aceita uma segunda derivação que muda o texto efetivamente publicado. `app/ponto/portas/celula.py:417` · `app/ponto/portas/celula.py:683` · `app/ponto/tests/test_contract_competencia_lavrada.py:50` |
| Leitores | **Curado com desvio.** A ressuscitada paga sai da fila do colaborador na origem da partição. O silêncio em aberta ganha alvo administrativo sem âncora, mas continua pendente no app. O aviso de ausência trata as duas entradas legadas reportadas, mas um TXT inconferível ainda pode abortar o ato. Fechamento e D3-cartório seguem abertos. `app/chamados/services/pergunta_no_app.py:129` · `app/chamados/services/tarefa_do_dia.py:197` · `app/chamados/services/tarefa_do_dia.py:842` · `app/folha/export.py:795` · `app/ponto/services/ausencia.py:585` · `app/ponto/services/fechamento.py:1847` · `app/chamados/services/relavra_via.py:232` |
| Sombra e ordem de pouso | **Não curado.** O corte exige cadastro real na sombra e passagem da espinha pelos dois pontos. A cópia mostra a leitura da sequência em `models.py`. A linha histórica `fio.py:815` hoje é uma ação de geofence. Passagem na árvore de pouso, vaga, contagens reais e hashes da 09 ficam [nao verificado]. `app/docs/CORTES.md:581` · `app/chamados/models.py:364` · `app/chamados/services/fio.py:815` |

## 2. O que o AST pega e o que passa

Rodei o selo real em memória. A candidata passou. Uma segunda chamada pelo alias do `from … import` e uma segunda por `modulo.autoridade_da_lavra` com o módulo importado falharam com `2 != 1`. Uma segunda chamada via alias criado por atribuição ou via `getattr` passou. O teste compara a grafia de `Call.func` com os nomes resolvidos dos imports. `app/ponto/tests/test_contract_competencia_lavrada.py:35` · `app/ponto/tests/test_contract_competencia_lavrada.py:50`

**Contraprova de publicação.** O selo também passou quando `barrados` passou a exibir uma fonte derivada de `_exp`, com `_fonte_barr` ainda presente na tupla, mas formatada com precisão zero. Passou igualmente com uma segunda chave `texto` no dicionário, que prevalece sobre o texto selado. A presença da variável na tupla e do nó no dicionário deixa a origem efetiva sem prova. **LEI-AKITA 1 segue aberta.** `app/ponto/portas/celula.py:453` · `app/ponto/tests/test_contract_competencia_lavrada.py:58` · `CLAUDE.md:11`

## 3. Escritor único, derivações e quem mais lê

- **LEI-AKITA 7, curado no código inspecionado.** A porta declarada concentra `create` em `marcar` e `save` em `desfazer`, com transação, trava de Empresa e trilha estrita de ator, motivo e antes/depois. Admin e carga delegam à porta. Repeti os nove testes estruturais de Folha com o censo real e `unittest.TestCase`. Os nove passaram. O filtro do selo descarta escritas de entidade indeterminada. Escritores em produção [nao verificado]. `app/core/portas.py:510` · `app/folha/services/competencia_paga.py:83` · `app/folha/services/competencia_paga.py:104` · `app/folha/admin.py:49` · `app/folha/management/commands/carregar_competencias_pagas.py:88` · `app/folha/management/commands/carregar_competencias_pagas.py:113` · `app/folha/tests/test_chokepoint_folha_gate.py:36`
- **Fila e badge.** App e tarefa compartilham o destino pago, pela janela da empresa e pelo juiz em lote. Ainda há duas respostas sobre **quem deve agir**. Em sonda sintética, o silêncio ressuscitado sem âncora ficou `decidir/admin` na tarefa e em `pendentes` no app. Com âncora terminal fora da fila e sem oferta do Resolver, ficou `fio='nada'` e sem alvo. O RED cobre o endereço sem âncora. No Retrato, `disputas_admin` cai na permissão padrão da gaveta, enquanto a view exige `staff` ou `admin_ti`. A gaveta pode oferecer um link que a view recusa. `app/chamados/services/tarefa_do_dia.py:197` · `app/chamados/services/tarefa_do_dia.py:394` · `app/chamados/services/tarefa_do_dia.py:842` · `app/chamados/services/pergunta_no_app.py:129` · `app/chamados/tests/test_competencia_paga_f7_fila.py:49` · `app/colaboradores/views.py:953` · `app/colaboradores/views.py:1047` · `app/chamados/views_disputa_admin.py:38`
- **Avisos e fechamento.** A pauta consulta K6, lê a foto por `faltas_do_txt` e conta o apurado pela rotina da folha. A matrícula endereça a linha do TXT para o colaborador que já vem identificado pelo ato. O marco empresarial `paga` ainda tem derivação própria por holerite de lote publicado. Marca externa isolada dá falso no marco e verdadeiro no juiz. Holerite isolado dá verdadeiro no marco e falso no juiz. K9 mantém a leitura de holerite individual para a lavra da célula. `app/ponto/services/ausencia.py:270` · `app/folha/export.py:811` · `app/ponto/services/fechamento.py:1847` · `app/folha/services/competencia_paga.py:44` · `app/folha/export.py:723`
- **Quem mais lê.** O RED verifica projeção, badge, cobrança em DRY e lista do DP por PK. O aviso de texto livre, os dois `/me/`, o GET de questionário e a gaveta também consomem a partição ou a projeção. O caso novo fica sem prova nessas bordas e no POST de resposta, cuja guarda sob trava consulta C6. Reversão de célula, vigência impossível, correção retroativa e tripwire recebem as janelas de K9. Cobertura específica da marca isolada nesses consumidores [nao verificado]. `app/chamados/tests/test_competencia_paga_f7_fila.py:28` · `app/chamados/services/aviso_pendencia.py:7` · `app/api/views.py:322` · `app/api/views_core.py:308` · `app/api/views.py:2485` · `app/core/views.py:249` · `app/chamados/services/disputa_emissao.py:1550` · `app/ponto/portas/celula.py:909` · `app/escala/services/vigencia_impossivel.py:42` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82` · `app/ponto/management/commands/tripwire_celulas.py:321`

## 4. REDs, mutantes e dublês

- **Base e M1–M3.** O recibo registra 297 OK na candidata e, na base, 52 executados com quatro falhas e quatro erros. Reproduzi M1–M3 no AST. Caíram, respectivamente, na contagem de chamadas, na contagem de escritas e na leitura da fonte pela edição. Na reconstrução das duas portas da base pelo diff, o selo caiu por duas escritas na regeneração e zero no nome exigido na edição. Isso prova a forma do selo, sem demonstrar por si só erro de saída na base. A atribuição das oito ocorrências da base e da segunda falha de M3 fica [nao verificado]. `x_red_f7.txt:3` · `x_red_f7.txt:11` · `app/ponto/tests/test_contract_competencia_lavrada.py:51` · `app/ponto/tests/test_contract_competencia_lavrada.py:54` · `app/ponto/tests/test_contract_competencia_lavrada.py:64`
- **M4–M5.** Os patches atingem as regras que os testes cobram. M4 recoloca a ressuscitada paga em pendentes. M5 retira o caminho que torna `decidir/admin` alcançável sem âncora. A fixture injeta o ato compensador e usa a oferta real do Resolver. A prova termina no endereço montado. GET, permissão da gaveta e POST administrativo ficam fora do teste. Tracebacks do Code [nao verificado]. `x_red_f7.txt:7` · `x_red_f7.txt:8` · `app/chamados/tests/test_competencia_paga_f7_fila.py:17` · `app/chamados/tests/test_competencia_paga_f7_fila.py:43` · `app/chamados/tests/test_competencia_paga_f7_fila.py:49` · `app/chamados/tests/test_e2_tarefa_do_dia.py:120`
- **M6–M7.** Morrem pelo defeito de negócio que reintroduzem. M6 levanta por matrícula sem número. M7 deixa o TXT legado vazio chegar ao leitor estrito, que levanta por falta de conteúdo. A exceção vem de dentro do ato e provoca rollback. São **erros do teste antes das asserções de persistência e pauta**, com causa prevista pelos patches. Pelo critério literal de RED-CERTO, falta a queda na asserção esperada. `x_red_f7.txt:9` · `x_red_f7.txt:10` · `app/folha/export.py:799` · `app/folha/export.py:815` · `app/ponto/services/ausencia.py:585` · `app/ponto/services/ausencia.py:1103` · `app/folha/tests/test_competencia_ja_paga.py:269` · `app/docs/PROMPTS.md:3225`
- **Alcance dos verdes.** Os testes de ausência usam as portas e consultam a `Pauta` gravada, com `calado()` isolando a reentrada do cartório. O teste de ordem de D3 chama a porta diretamente e seu observador delega à trava real. O golden da F2 ainda compara a tarefa inteira e o CSF, com expectativa ajustada para o destino DP. Já o teste da 10 prova recálculo e mudança de valor, mas consulta `paga` direto no juiz, deixando passar o marco divergente. `app/folha/tests/test_competencia_ja_paga.py:134` · `app/folha/tests/test_competencia_ja_paga.py:269` · `app/ponto/services/cartorio.py:122` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:142` · `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:150` · `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:160`

## 5. O que segura o pouso [nao verificado]

- **Fechamento e D3-cartório seguram esta obra.** Podem entrar em outro commit de integração da mesma obra. O BACKLOG veda meia migração. Em fechamento, falta provar pelo marco real que 10/2026 com marca isolada é paga, continua sem exportação e recalcula. No cartório, a lavra ordinária em ordem inversa pode chegar à fábrica com Colaborador travado e Empresa livre. D3 levanta `EntregaNaoTravada`. O adiamento da lavra captura `LavraRequerTravaDaEntrega`. A prova precisa entrar pelo cartório. `app/docs/BACKLOG.md:2504` · `app/ponto/services/fechamento.py:1847` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/cartorio.py:1081` · `app/ponto/services/cartorio.py:1171` · `app/chamados/services/fabrica_da_celula.py:209` · `app/chamados/services/relavra_via.py:232` · `app/folha/export.py:652` · `app/ponto/services/cartorio.py:2494`
- **Selo, fila e FURO4 também seguram.** Fechar a prova do texto efetivamente publicado e a fila do silêncio até a tela autorizada. O aviso segue dentro das transações de criação e aprovação. Um layout inconferível ainda levanta e transforma o aviso em condição do ato, vedada pela L-113. Ao registrar o juiz em `core/juizes.py`, levar a `CORTES.md` o literal **`corte Ronald: juiz competencia_ja_paga nasce`**, hoje em `PROMPTS.md`, e atualizar matriz e mapa. `app/ponto/tests/test_contract_competencia_lavrada.py:64` · `app/chamados/services/pergunta_no_app.py:129` · `app/folha/export.py:805` · `app/ponto/services/ausencia.py:587` · `app/ponto/services/ausencia.py:1151` · `app/docs/LEIS.md:155` · `app/docs/PROMPTS.md:2328` · `app/core/juizes.py:352` · `app/docs/MAPA-JUIZES.md:122` · `bin/tests/test_juiz_novo_tem_corte.sh:39`
- **Sombra é condição do pouso.** Faltam o DRY histórico com mês inicial e triplas até 08/2026, a sombra com cadastro real e destinos dos chamados, os colaboradores que mudam de estado, a lista por PK e `colNN`, o estoque novo do admin e o DIFF da 10 por colaborador e rubrica. **1.134 chamados e 620 colaboradores são referências do corte. Surpresa exige PAREI com a tabela.** A marcação da 10 para as empresas 2, 3 e 4 é pela tela após o deploy. **09/2026 fica protegida.** Os hashes antes/depois do gravado e do TXT devem ser conferidos em leitura. Sombra executada, hashes reais e suíte inteira [nao verificado]. `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/folha/management/commands/carregar_competencias_pagas.py:55` · `app/docs/PROMPTS.md:2970` · `app/ponto/services/fechamento.py:39` · `x_red_f7.txt:3`

_11946 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
