# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 01:01** · publicado em **05/12/2026 01:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 01:01 · sessao 307205bff4f0 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

**Vermelho no B6.** Retirei a CRON-15 dos 15 casos e removi `render_mantendo_sombra_do_host`, que o COMPLEMENTO-2111-0305 vinculava ao prazo da marca. `check` e `install` passaram a usar o mesmo render. A documentação registra a sombra às **00:13** com `--dump-agora` e o noturno às **04:53**. O selo da virada passou com **10.074 s**. [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:4) [nao verificado]

As seis colisões aparecem desde `7f275efd2`, de **04/11/2026**, quando mudaram quatro durações do JSON. A marca as escondia. No pai da virada, com os 4.620 s fabricados pelo teste antigo, o render passou e o B6 acusou as mesmas seis. A alegação de causa única era falsa para o conjunto dos 15. [Histórico e reprodução](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:11)

| Colisão apontada pelo B6 | Menor mudança para zerar o par isolado | Origem |
| --- | --- | --- |
| `calcular_scores` 03:25–03:31 × reload 03:30 | Reload → **03:31** | `app/config/crons.py:420`, `app/config/crons.py:345` |
| Auditor 07:18–07:25 × `vigia_b5_ausencia` 07:22 | Vigia → **07:25** | `app/config/crons.py:561`, `app/config/crons.py:685` |
| Auditor 07:18–07:25 × `negou_fogo_diario.sh` 07:23 | Negou-fogo → **07:25** | `app/config/crons.py:561`, `app/config/crons.py:729` |
| Auditor 07:18–07:25 × `sentinela_diario.sh` 07:24 | Sentinela → **07:25** | `app/config/crons.py:561`, `app/config/crons.py:712` |
| `vigia_plantio_overnight` 07:28–07:30 × último supra encerrado 07:29 | Plantio → **07:27** | `app/config/crons.py:670`, `app/config/crons.py:624` |
| Último supra corrente 07:37–07:39 × `censo_fase_12x36` 07:38 | Censo → **07:39** | `app/config/crons.py:628`, `app/config/crons.py:662` |

Validei os mínimos com a função real do B6, par a par. A sessão ainda precisa decidir a grade completa. Já há um tripwire às 07:25 e um disparo intermediário do supra às 07:27. [Limites da verificação](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:26)

**Veredito local.** A chamada Django com os seis módulos parou por falta de `django.core`. A execução com `unittest` e substitutos locais cobriu os cinco módulos restantes, com **52 passaram, 1 falhou (B6)** e dois casos de registro Django **[nao verificado]**. O Ruff 0.17.4 passou em todo `app/` com o `ruff.toml` da raia. A versão fixada 0.16.4 ficou **[nao verificado]**. [Resultados por módulo](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:30) [nao verificado]

**RED-CERTO.** Os dois selos falharam na base, passaram com a cura e voltaram a falhar com seus mutantes. Um mutante recoloca `--crontab-do-host` no parser. O outro restaura apenas no `install` o pipe do crontab do host para `render --crontab-do-host -`. [Evidência dos mutantes](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:45)

## 05/12 01:01 · sessao 34df99c10464 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: relavrar a cobrança da folga no próprio rejulgamento e rodar o RED da porta 2ato | onde: app/ponto/services/cartorio.py:1629  
leis lidas: LEI-AKITA 1, 5 e 7 (`CLAUDE.md:11`, `:22`, `:26`), L-020, L-061, L-099 e L-123 (`app/docs/LEIS.md:71`, `:95`, `:122`, `:144`), O168-JUIZ-CSF (`app/docs/CORTES.md:522`).

1. **O teste é anterior à c7.** O relato registra o mesmo método pelo nome no recorte `4150b482` de 31/10 e registra a c7 como `21d7012bd`. A cópia veio sem `.git`, então `git log` e `git diff` ficaram indisponíveis. Se a c7 editou um teste que já existia é [nao verificado]. `app/docs/RELATO.md:8006`, `app/docs/RELATO.md:586`.

2. **Quem deve fechar no segundo ato é o cartório, via `_retratar` após `pode_executar_csf`.** O `apply` corrige o vínculo, regenera a célula e passa os dias já julgados ao pós-vínculo. A regeneração grava `trabalha=False` e `regenerada_em`, enfileira o evento e chama `julgar_celula(..., forcar=True)` no ato. O pós-vínculo pula esse segundo julgamento. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:211`, `:231`, `:238`; `app/ponto/portas/celula.py:306`, `:328`, `:481`; `app/colaboradores/services/pos_vinculo.py:67`.

   No cartório, a folga tira o chamado da lista que sustenta o protesto. A guarda da cobrança legada reescrita também o tira do fecho por marco. O bloco CSF só copia `lavra_csf` da ata anterior. Sem essa entrada, o juiz lê o veredito geral da folga, sem `cobranca_indevida`, e retorna `CSF_LAVRA_SEM_COBRANCA_INDEVIDA` antes de chegar ao `_retratar`. Quem chama `relavrar_cobranca_da_folga` antes do juiz é o consumidor do evento. O teste relê o chamado assim que o `apply` retorna. `app/ponto/services/cartorio.py:1503`, `:1581`, `:1629`, `:2154`; `app/ponto/supra_juiz.py:560`, `:595`; `app/chamados/reconciliador.py:1633`; `app/colaboradores/tests/test_contract_porta_2ato.py:154`.

3. **É defeito da obra, de classe.** A lacuna alcança cobranças legadas sem `marcos_faltantes` em folgas reescritas que passam pelo fecho síncrono do cartório. O relógio do teste é solto, mas a segunda-feira fica de 8 a 14 dias no passado por construção, e a recusa por falta da lavra vem antes da guarda temporal. Os 15 `CronNaoCabe` são da marca CRON-15, cujo prazo terminou em 04/12. Alcance em produção e resultado de eventual consumo posterior do evento [nao verificado]. `app/ponto/services/cartorio.py:2154`, `app/ponto/supra_juiz.py:595`, `:609`, `app/colaboradores/tests/test_contract_porta_2ato.py:78`, `app/core/tests/marca_cron15.py:27`, `:60`.

4. **Cura na origem.** No próprio rejulgamento do cartório, chamar `relavrar_cobranca_da_folga` antes de montar a entrada de `pode_executar_csf` e fechar pela porta `_retratar`. O RED já é `test_MORDE_derruba_a_cobranca_viva_do_dia_que_virou_folga`, que encontrou `aberto` após o `apply`. `app/ponto/services/cartorio.py:1629`, `:2163`, `app/colaboradores/tests/test_contract_porta_2ato.py:158`.

## 05/12 00:59 · sessao 0436aff4cc48 · CRON-15-PRAZO-1212 · construtor · origem=Code

A marca CRON-15 agora vale até **12/12/2026 às 23:59** e vence em **13/12/2026 às 00:00**. Atualizei o `PRAZO`, o comentário e o trecho correspondente da docstring. A comparação existente usa a data local e `hoje <= PRAZO`, o que inclui o dia 12 inteiro. [marca_cron15.py:8](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/marca_cron15.py:8) [constante:27](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/marca_cron15.py:27) [comparação:57](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/marca_cron15.py:57)

- **RED e mutantes.** Com o relógio congelado, a base falhou às 23:59 de 12/12. A alteração passou nos dois horários. Repor `date(2026, 12, 4)` repetiu o RED. O selo existente já cobre a fronteira a partir de `M.PRAZO` e foi reaproveitado: trocar `<=` por `<` falhou na linha 76, e trocar o retorno por `True` falhou na linha 77. [r.md:6](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:6) [selo:73](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/test_marca_cron15.py:73) [nao verificado]
- **Censo.** O comando `crons` consulta `no_prazo` e formata `PRAZO` para o aviso. Os dois selos leem a mesma constante. `bin/crons.sh` usa `<PRAZO>` no comentário. Fora de `app/docs`, o único `04/12` referente à marca aparece no comentário histórico da própria constante. O relatório também lista as referências textuais antigas a 13/11 e 14/11. [r.md:12](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:12)
- **Entrega.** Os dois módulos compilaram com `py_compile`, com a gravação de bytecode interceptada em memória. A suíte Django e a certificação pelo Code e pelo opus ficam pendentes [nao verificado]. A mensagem de commit e o relatório estão na cópia. [r.md:8](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:8) [msg_c1.txt:1](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/msg_c1.txt:1) [nao verificado]

## 05/12 00:57 · sessao 586a91390c0b · OS6-BOTAO-DO-DIA · leitura · origem=Code

RESUMO: achado | proximo: isolar carga e recarga no Chromium e conferir JSON e DOM de Pautas | onde: app/core/tests/smoke_feriado_chromium.js:113
leis lidas: LEI-AKITA 1 e 5 (`CLAUDE.md:11`, `CLAUDE.md:22`), prova por arquivo:linha (`CLAUDE.md:148`), L-123 (`app/docs/LEIS.md:144`), TESTE-SEM-RELOGIO (`app/core/tests/test_selo_teste_sem_relogio.py:1`), `suite-e-pistas` (`.claude/skills/suite-e-pistas/SKILL.md:18`) e `cura-e-selos` (`.claude/skills/cura-e-selos/SKILL.md:16`).

| Smoke | Classe e prova | Cura na origem |
|---|---|---|
| `test_smoke_clique_pauta_lida` | **(c) Sonda sem rótulos no DOM, causa raiz [nao verificado].** `SEM-LINHA []` em `pra_mim` e `supervisao` significa que, aos 700 ms, a sonda encontrou zero `strong` com o título esperado. Ela retornou antes do clique. O teste já havia exigido HTTP 200, mas o dado fornecido não mostra o JSON nem o conteúdo da lista naquele instante. `app/pautas/tests/test_smoke_clique_pauta_lida.py:75`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:84`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:170`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:199`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:210`. | Na sonda, esperar a renderização da **aba solicitada** e registrar os IDs do JSON e o estado da lista para localizar onde a pauta A some. `app/pautas/tests/test_smoke_clique_pauta_lida.py:84`, `app/templates/core/_copiloto.html:344`, `app/templates/core/_copiloto.html:475`. |
| `ausencia_efeito` | **(b) Driver Chromium/CDP.** No E4C-F8, o prazo interno de 30 s venceu na carga, depois de o Django confirmar `204` e a falta aprovada. Na Catraca, o traceback fornecido mostra outro ponto de falha: o clique já havia registrado tipo `falta` e data fixa `2026-03-04`, e o driver devolveu `Invalid InterceptionId.` enquanto a sonda aguardava o GET pós-clique. O ID e a requisição que dispararam a rejeição ficam [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:72`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/smoke_feriado_chromium.js:51`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:113`. | No driver CDP, rastrear a carga inicial e corrigir o ciclo das interceptações na recarga, vinculando cada resposta à requisição e à sessão que ainda a detêm. `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:78`. |
| `feriado_vira_trabalho` | **(b) Driver Chromium/CDP.** Os mutantes receberam o diagnóstico de 30 s na etapa inicial antes da comparação de geometria. Em outro caso da OS6, o Chromium saiu com código `0` e o Node retornou `1`. A data do feriado é `20/11/2026` e a classe congela o relógio Python em `27/11/2026 13:00 UTC`. `app/core/tests/smoke_feriado_chromium.js:30`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:26`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:513`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`. | No driver compartilhado, medir separadamente conexão CDP, navegação e primeiro registro da sonda para corrigir a etapa que perde a medição ou encerra o processo. `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:100`, `app/core/tests/smoke_feriado_chromium.js:123`. |
| `tipo_ausencia` | **(b) Processo Chromium.** Nos dois casos da OS6, `--dump-dom` excedeu 120 s antes de o Python ler `SEM-POST` ou o POST de edição. A fixture cadastra um tipo por código, nome e efeito, e as views da lista e do painel o selecionam por cadastro, sem recorte temporal. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:104`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:114`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:143`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:152`, `app/ponto/views_tipos_ausencia.py:28`, `app/ponto/views_tipos_ausencia.py:44`. | Centralizar o lançamento `--dump-dom` no helper Chromium e diagnosticar ali onde o subprocesso para antes de devolver o DOM. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/core/tests/test_smoke_chromium.py:104`. |
| `retrato_folha_smoke_chromium` | **(b) Processo Chromium.** Os cinco casos da OS6 passaram pelo HTTP 200 e excederam 120 s em `abre`, antes do veredito de geometria. Fixture, carimbo e GET fixam `09/2026`. A view ainda lê `timezone.now()` para frescor e recorte, mas o `mes` e o `ano` explícitos selecionam o retrato medido. `app/folha/tests/test_retrato_folha_smoke_chromium.py:125`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:246`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:258`, `app/core/tests/test_smoke_chromium.py:115`, `app/folha/views_retrato.py:179`, `app/folha/views_retrato.py:194`, `app/folha/views_retrato.py:212`, `app/folha/views_retrato.py:232`. | Corrigir o travamento no lançador `abre` ou no ambiente que ele usa, reproduzindo primeiro o mesmo HTML sob carga isolada e concorrente. `app/core/tests/test_smoke_chromium.py:104`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:262`. |

**Quem monta a lista de Pautas.** A fixture cria A e B com a competência fixa `2026-09`, ambas enviadas pela usuária de DP à Supervisão. O GET real de `pautas:aba` chama `listar_por_aba`. Em `pra_mim`, `recebidas` usa `destinatario_user` e `enviadas` usa `autor_user`, incluindo feitas e excluindo canceladas. Em `supervisao`, `recebidas` usa `destinatario_departamento`; por padrão entram as vivas, definidas por `feito_em` e `cancelado_em` nulos. A view serializa até 50 linhas por bloco, na ordem padrão de criação mais recente. `app/pautas/tests/test_smoke_clique_pauta_lida.py:144`, `app/pautas/views.py:29`, `app/pautas/views.py:61`, `app/pautas/services.py:327`, `app/pautas/services.py:345`, `app/pautas/models.py:57`, `app/pautas/models.py:134`.

A sonda injeta esse JSON no `fetch` da página. O copiloto faz o GET da aba, chama `desenhar` e insere `pautas` e `enviadas` em `#hx-pautas-lista`. **Esse caminho não filtra por data, prazo ou competência corrente.** `ancora_id` e `prazo` viajam como campos da linha. O `date.today()` da casca de holerite escolhe a competência da matriz de holerites, e o `timezone.localdate()` de `lavrar` calcula o contador de atrasadas. A consulta de Pautas é independente dessas duas leituras. `app/pautas/tests/test_smoke_clique_pauta_lida.py:57`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:153`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:167`, `app/templates/core/_copiloto.html:359`, `app/templates/core/_copiloto.html:475`, `app/pautas/views.py:39`, `app/pautas/services.py:345`, `app/pautas/services.py:378`, `app/holerite/views.py:56`.

**Virada de data no main.** Nenhuma falha observada sustenta a classe **(a)**. Em Pautas, 04→05/12 não exclui A da consulta lida. Em Ausência, março vem explícito na URL e no POST. Em Feriado, o relógio está congelado. Em Tipo de Ausência, o cadastro é lido sem data. Em Retrato, setembro vem explícito no GET. A reprodução dos erros neste hash, o valor efetivo de `--parallel` nas três rodadas e o papel causal de D-Bus ou da concorrência ficam [nao verificado]. `app/pautas/services.py:345`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:115`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:513`, `app/ponto/views_tipos_ausencia.py:28`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:258`, `bin/suite.sh:665`, `app/core/tests/smoke_feriado_chromium.js:24`.

## 05/12 00:56 · sessao 9d703859f446 · RESOLVER-F1 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter do juiz o ramo e a testemunha por ID | onde: app/chamados/juizes.py:865  
leis lidas: LEI-AKITA 2, 5, 8 e 9 (CLAUDE.md:14, :22, :29, :31), L-099, L-092, L-126, L-130 e L-113 (app/docs/LEIS.md:122, :125, :147, :151, :155).

O juiz devolve o mesmo `True` para destino encerrado e retratação com trilha. A sonda detalhada infere o ramo pelo ponto de retorno e busca candidatas em consultas suplementares. A opção nova ficou bloqueada na condição expressa do brief. [juizes.py:865](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/juizes.py:865), [medir_ramo_slot_celula.py:23](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_ramo_slot_celula.py:23), [medir_ramo_slot_celula.py:169](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_ramo_slot_celula.py:169)

O corte proposto para as duas chamadas é o `CURRENT_TIMESTAMP` da primeira foto, salvo com fuso e reaproveitado com `hoje=timezone.localdate(agora)`. O instante efetivo, a captura SQL de c11, o `Ran N` / `OK` e a atribuição dos 271 IDs na Sombra ficam [nao verificado]. [app/r.md:6](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:6)

O mutante proposto mantém o `sim` da retratação e troca seu ramo e sua testemunha pelos de destino encerrado. A asserção da linha de retratação deve falhar. Execução do mutante [nao verificado]. [app/r.md:10](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:10)

Entregues o resumo e a mensagem com `padrao=n/a (medida)`. [app/r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md), [app/msg_c11.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c11.txt)

## 05/12 00:56 · sessao 54927f91dc45 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir o RED e rodar a suite, depois opus verificar | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:28
leis lidas: LEI-AKITA (CLAUDE.md:11, CLAUDE.md:22, CLAUDE.md:58), L-123 (app/docs/LEIS.md:144), L-126 (app/docs/LEIS.md:147), Architecture Conformance Test (app/docs/GLOSSARIO.md:15), cura-e-selos (.claude/skills/cura-e-selos/SKILL.md:16), suite-e-pistas (.claude/skills/suite-e-pistas/SKILL.md:38).

Atualizei a referência de 85 para 87. O comentário identifica os dois asserts da recusa de destino de empresa sem trava. `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:28`, `app/chamados/tests/test_e4_backfill_porta_c3.py:660`, `app/chamados/tests/test_e4_backfill_porta_c3.py:661`

- **RED inicial e mutante:** voltar apenas a referência para 85 reproduziu `87 != 85 : contagem de asserts`, com `Ran 1 test in 0.087s`, `FAILED (failures=1)` e saída 1. `app/r.md:35`, `app/r.md:37`
- **Com 87 restaurado:** `sed -n '13,30p' r.md | bash`, executado em `app/`, deu `Ran 1 test in 0.091s`, `OK` e saída 0. `app/r.md:13`, `app/r.md:38`

O `manage.py` parou no import de `django.core`. A prova executou o método de contagem do próprio selo com `unittest`. A execução pelo Django e a suíte inteira ficam [nao verificado]. `app/manage.py:11`, `app/r.md:8`, `app/r.md:10`

Entregues [msg_c17.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-005500/app/msg_c17.txt:5) com a linha LEI-AKITA e [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-005500/app/r.md:1) com o resumo e a prova. [nao verificado]

## 05/12 00:53 · sessao 0de559353de3 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fixar os valores do Placar, resolver o RED de por_frente e fechar a validação do manifesto | onde: bin/placar_grade.py:648
leis lidas: LEI-AKITA 1–10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`). Íntegra do GRADE-DESCONGELA-0412-2359 [nao verificado].

### Bloqueios

1. **O Placar recalcula na raspagem.** A tomada fixa rodada, HEAD, SHA da Grade, recibo e medição `sem_obra`. Na publicação, o Placar relê a Grade privada e refaz contagens e médias. Na mesma tomada, injetei `pct = 7` só na raspagem. A média da ESPINHA-E saiu `100.0` no Placar privado e `7.0` no público, com rc 0. A testemunha comum ainda falta. (`bin/placar_grade.py:346`, `bin/placar_grade.py:627`, `bin/placar_grade.py:648`, `bin/placar_grade.py:667`, `bin/placar_grade.py:711`)
2. **O teste de `por_frente.md` passa na base.** Ele mata o mutante também na base, porque a leitura privada já existia. A lacuna de cobertura da c17 foi fechada. O requisito literal de RED na base continua pendente para esse teste novo. (`bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1098`, `app/docs/PROMPTS.md:3225`)
3. **Mutante novo vivo, 100/100.** Excluí apenas `nascentes.md` da comparação dos SHA-256. Acrescentei `Nascentes de outra rodada` ao arquivo local e ao privado, preservando os manifestos. O controle deu `DIVERGE: nascentes.md` e reteve a publicação. O mutante deu rc 0 no `--check` e publicou a nascente adulterada junto dos outros quatro arquivos idênticos aos da emissão A. Os testes atuais adulteram `espinha_v0.md` na cópia privada. (`bin/gerar_inventario.py:511`, `bin/gerar_inventario.py:517`, `bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1093`)
4. **O reaproveitamento aceita manifesto inválido.** Depois de emitir A, troquei só `emissao.sha256.json` por `{}`. `--check` deu rc 75. Com o mesmo deploy, `--se-novo-deploy` deu rc 0, deixou `{}` e o `--check` continuou em rc 75. Ao remover o manifesto na fixture, a mesma geração o refez. A guarda verifica a existência do arquivo. (`bin/gerar_inventario.py:505`, `bin/gerar_inventario.py:621`, `bin/gerar_inventario.py:634`, `bin/gerar_inventario.py:677`)

### Curas da c17 e provas

| Bloqueio da c17 | Resultado na origem | Repetição na base reconstruída |
|---|---|---|
| `--check` recalculava | Confere os bytes gravados antes de ler o deploy ou derivar a ESPINHA-E. (`bin/gerar_inventario.py:505`, `bin/gerar_inventario.py:677`) | `AssertionError`, rc 1 contra 0, com divergência em `espinha_v0.json` e `lista.md`. (`bin/tests/test_grade_publicada.py:1069`) |
| Publicação dependia do par local | Confere a cópia privada. Depois de o gerador avulso gravar B, a publicação ainda entrega A. (`bin/gerar_inventario.py:516`, `bin/relato.sh:174`) | `AssertionError`, `ESPINHA-E divergente da emissão da Grade` contra rc 0. (`bin/tests/test_grade_publicada.py:1085`) |
| Mutante de `por_frente.md` vivo | Agora cai na igualdade de bytes quando a frente local é alterada. (`bin/tests/test_grade_publicada.py:1103`, `bin/tests/test_grade_publicada.py:1106`) | Passou na base intacta. Caiu por `AssertionError` com a leitura local restaurada. (`bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1106`) |

Os quatro blobs atuais e os quatro reconstruídos em memória bateram com os prefixos do delta. A base deu **2 falhas de asserção, 1 passou, 0 erros**. Na c18, as **21 variantes reconstruídas** do relato morreram por asserção, com zero erros nos alvos. Os patches exatos do construtor e o vínculo dos blobs aos hashes de commit [nao verificado]. (`bin/gerar_inventario.py:505`, `bin/tests/test_grade_publicada.py:905`, `bin/tests/test_grade_publicada.py:1016`, `bin/tests/test_grade_publicada.py:1058`)

A comparação por AST preservou os **97 métodos anteriores e as 400 expressões de asserção**. O caso da Grade inválida mantém a recusa nas duas formas de gerar. A expectativa para `--check` mudou deliberadamente para aceitar a emissão anterior válida. O delta acrescenta zero `try/except`, e `bash -n` passou. (`bin/tests/test_grade_fonte_em_dados.py:834`, `bin/tests/test_grade_publicada.py:816`, `bin/gerar_inventario.py:505`, `bin/relato.sh:184`)

### Testemunhas, padrão e escopo

- **Inventário, RELATO e `--check`.** O Inventário grava os mesmos cinco arquivos e o mesmo manifesto na rodada local e na privada. A etapa do RELATO raspa `lista.md`, `nascentes.md` e `por_frente.md` dessa cópia. A ESPINHA-E pública usa o JSON privado e renderiza novamente o par após raspar. Depois de B, o `--check` avulso aceitou B e só a chamada com `--copia-da-rodada A` comparou contra A. O texto `RELATO.md` segue uma entrada separada. (`bin/gerar_inventario.py:520`, `bin/gerar_inventario.py:634`, `bin/gerar_inventario.py:677`, `bin/relato.sh:174`, `bin/relato.sh:238`)
- **LEI-AKITA.** `projecao reconstruivel` existe no plano e é realizado no par ESPINHA-E. O Markdown sai do mesmo objeto raspado que é serializado no JSON. (`app/docs/PLANO-PADROES.md:57`, `bin/gerar_inventario.py:486`, `bin/gerar_inventario.py:528`)
- **Mão dupla pelo escopo, pouso bloqueado pela evidência.** O classificador retornou mão dupla para os quatro caminhos, todos em `bin/` ou `bin/tests/`. Zero alterações em `ponto/`, `folha/` de produção, célula, export ou holerite. O DIFF DP entra como agregado na tabela. O juiz do wrapper liberou os quatro caminhos, incluindo o conteúdo atual e anterior dos dois selos. (`bin/mao_unica.py:220`, `bin/codex_pergunta.sh:278`, `bin/gerar_inventario.py:296`, `bin/gerar_inventario.py:543`, `CLAUDE.md:249`)
- **Bateria local.** Passaram 59 testes de publicação, 37 de Placar e 4 de Inventário, com Git simulado e datas de prova fixadas em `[nao verificado]`. A Grade da cópia deu 469 obras, zero recusas e Markdown igual à projeção. A ESPINHA-E leu 77 e emitiu 56. (`bin/tests/test_grade_publicada.py:43`, `bin/tests/test_grade_publicada.py:91`, `bin/tests/test_grade_fonte_em_dados.py:801`, `bin/tests/test_placar_grade.sh:8`, `bin/gerar_inventario.py:466`)

Suíte integral do repositório, troca em disco nesta verificação, pouso, banco, logs e efeito em produção [nao verificado]. [nao verificado]

## 05/12 00:50 · sessao f150b673004c · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: colher o retorno e a testemunha do juiz por ID nos dois lados | onde: app/chamados/management/commands/medir_ramo_slot_celula.py:103  
leis lidas: LEI-AKITA 2 e 8 (CLAUDE.md:14, CLAUDE.md:29), L-099 (app/docs/LEIS.md:122), L-092 (app/docs/LEIS.md:125), L-113 (app/docs/LEIS.md:155), L-130 (app/docs/LEIS.md:151).

## 1. Passivo

| Veredito base → obra | Com célula | Sem célula |
|---|---:|---:|
| `sim → nao` | **118** | 0 |
| `nao → sim` | **153** | 0 |
| **Total** | **271** | **0** |

A contagem por direção bate com as **271 linhas de pergunta alteradas** no diff. Contei cada ID uma vez, inclusive `27394`, dividido entre dois blocos do diff. Excluí o marcador `LADO_TEM_RECORTE` e as linhas `NoneType: None`. A sonda chama o juiz real no universo carimbado `hora/data_hora`, com ou sem célula. O total de **41.853 por lado** foi informado no enunciado. A conferência dos TSVs integrais fica [nao verificado]. `diff_passivo_limpo.txt:1–1050` · [medir_passivo_slot_celula.py:62](/home/ronald/codex_ws/264d63693f0ce6dd54c828e0251c5808de08a9f8/app/chamados/management/commands/medir_passivo_slot_celula.py:62)

## 2. Ramo do juiz e dono L-099

- **118 `sim → nao`, com célula.** A perda é a **cura pedida**, de dono **ESTRUTURA**, se o `sim` anterior vinha de uma vinculada que deixou o marco cobrado sem prova. No ramo sem `SLOT` da obra, a vinculada precisa estar viva e coincidir em tipo e minuto civil com a luz de cada marco cobrado. Sem essa prova, o juiz ainda verifica destino encerrado fora da janela viva ou retratação com trilha. Há outro caminho possível. Para intervalo com célula, uma resposta vigente pode mudar o `SLOT` do marco fixo para o declarado ou cair em `PLANTIO_SEM_TS` por divergência de tipo. Se a mudança descarta uma testemunha que efetivamente provava o marco, é regressão de **ESTRUTURA**. A distribuição das 118 entre esses caminhos fica [nao verificado]. `app/chamados/juizes.py:417–427, 809–865` · `app/chamados/services/materializacao.py:702–725` · `app/docs/LEIS.md:122`
- **153 `nao → sim`, com célula.** O ganho é cura de **ESTRUTURA** se o novo `SLOT` encontra a batida do fato declarado ou se o ramo sem `SLOT` reconhece a vinculada que acendeu o marco devido. O juiz pode aprovar pelo vínculo na janela, por uma batida viva na janela do `SLOT` ou pela prova da luz no ramo sem `SLOT`. Aprovar um fato diferente do cobrado seria regressão. A direção do diff não distingue essas situações nem demonstra defeito de **CADASTRO** ou **BATIDA**. O ramo e o dono por ID ficam [nao verificado]. `app/chamados/juizes.py:255–284, 809–883, 999–1049` · `app/docs/LEIS.md:122`

| Grupo | ID | O que o dado e o código sustentam |
|---|---:|---|
| `nao → sim` | **25844** | A fixture nominal demonstra `PLANTIO_SEM_TS` com `True` quando a vinculada coincide com a luz da volta em **21:00/E**, e `False` com minuto ou tipo diferente. A execução desse ramo na Sombra fica [nao verificado]. `diff_passivo_limpo.txt:394–396` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:60–81, 171–181` |
| `nao → sim` | **26882** | Destino **22718**, o mesmo da `26883`, que mudou no sentido oposto. O ID do destino sozinho não identifica a prova. O ramo fica [nao verificado]. `diff_passivo_limpo.txt:418–422` · `app/chamados/juizes.py:809–883` |
| `nao → sim` | **27394** | O pareamento por ID confirma a troca apesar do `a` seguido de `c` no diff. A testemunha aceita pela obra fica [nao verificado]. `diff_passivo_limpo.txt:482–488` · `app/chamados/juizes.py:809–883` |
| `sim → nao` | **27212** | A fixture nominal demonstra `PLANTIO_SEM_TS` com `False` quando a vinculada das **12:00** acende a entrada e a saída do intervalo das **16:00** segue apagada. É o mecanismo da cura pedida. A execução desse ramo na Sombra fica [nao verificado]. `diff_passivo_limpo.txt:445–447` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:183–207` |
| `sim → nao` | **4518** | O destino é vazio dos dois lados, o que exclui a aprovação por destino encerrado na árvore lida. Um selo cita historicamente a pergunta como hora declarada sem batida no `SLOT`. O que sustentava o `sim` da base fica [nao verificado]. `diff_passivo_limpo.txt:34–36` · `app/chamados/juizes.py:854–865` · `app/chamados/tests/test_selo_escape_nao_e_declaracao.py:22–25` |
| `sim → nao` | **26883** | Destino **22718**, compartilhado com a `26882`. A troca oposta está provada. A via, o `SLOT` e as batidas da pergunta ficam [nao verificado]. `diff_passivo_limpo.txt:418–422` · `app/chamados/juizes.py:809–883` |

Os grupos sem célula têm zero trocas e zero IDs para amostrar. `diff_passivo_limpo.txt:5–1050`

## 3. Leitores das 118 perdas de lastro

| Leitor | Efeito sustentado pelo código |
|---|---|
| `vigia_carimbo` | Das 118, cada uma que tiver `validada_em` preenchido passa de `com_registro` para uma das três classes sem gravação. O acréscimo atribuível ao grupo é de **0 a 118**. Total efetivo e abertura por classe [nao verificado]. `app/chamados/services/vigia_carimbo.py:65–79, 111–141` |
| `passivo_validado` | Cada integrante que entrar no vigia como sem gravação soma no `alvo`. `slot_nao_derivavel` e `plantio_fora_do_slot` entram em `fora_do_escopo`. `sem_plantio_nenhum` segue para os filtros do reparo e a releitura antes do ato. Quantos entram ou seriam plantados [nao verificado]. `app/chamados/services/passivo_validado.py:58–65, 336–372, 457–468` |
| **C6** | No degrau 6, `sim → nao` no lastro vira `morta → viva`. Validação, tranca, resposta, via, luz, veredito da célula e lei do dia podem decidir antes. Quantas das 118 chegam ao degrau e voltam a ficar vivas [nao verificado]. `app/chamados/juizes.py:1535–1625` |
| **S143** | **0 das 118** entram no laço direto de carimbo na foto medida, pois ele exige `materializada_em IS NULL`. Nas pendentes elegíveis, a guarda pula as respondidas sem lastro. Entre as já carimbadas, pode haver efeito indireto pelo C6 na reabertura do credor ou no fecho da disputa. Quantas [nao verificado]. `app/chamados/services/disputa_emissao.py:1941–1955, 2050–2054, 2084–2135, 2227–2238` |
| **S144** | **0 das 118** entram no laço direto de carimbo na foto medida, pelo mesmo filtro de carimbo nulo. Nas pendentes elegíveis, o juiz `False` faz o S144 pular a pergunta antes da porta de carimbo. Efeito em futuros fechamentos [nao verificado]. `app/chamados/services/materializacao.py:2407–2422` |
| **Auditor I6** | A linha pode entrar se a disputa estiver fechada, sem recusa, e a pergunta não tiver simultaneamente vitalidade e porta visível. A via e, em certos casos, a data do carimbo determinam piso ou violação. Até **118** candidatas vindas deste grupo. Contagem efetiva [nao verificado]. `app/chamados/management/commands/auditar_invariantes_chamados.py:455–488, 525–548` |
| **Auditor S6** | Entre as 300 carimbadas sorteadas, uma integrante com lavra fresca `sim` passa a acusar deriva se o juiz der `nao`. Com lavra fresca `nao`, a troca pode retirar uma deriva. Amostra, lavras e saldo [nao verificado]. `app/chamados/management/commands/auditar_invariantes_chamados.py:1179–1205` |
| **`veredito_lavrado` / backfill** | Uma nova lavra que reproduza o `False` resulta em `nao`. A troca de código, por si, não é gatilho de `esta_stale`. O backfill compara o juiz com o campo gravado e só persiste divergências com `--apply`. Quantas das 118 têm lavra `sim` ou entrariam no backfill [nao verificado]. `app/chamados/veredito_lavrado.py:213–234, 254–277` · `app/chamados/management/commands/backfill_veredito_lavrado.py:100–146` |

## 4. Dinheiro

O delta é **minutos da hora declarada menos minutos do marco S139**, com ajuste de virada do turno. A sonda conta perguntas de intervalo `hora`, com célula, resposta vigente e pergunta viva, ainda sem validação pelo ato. As linhas citadas a seguir são as do bloco tabular de `dinheiro_obra.tsv`, com o cabeçalho na linha 1. `app/chamados/management/commands/medir_passivo_slot_celula.py:26–46, 95–129`

| Competência aberta | Empresa 2, divergentes / min | Empresa 3, divergentes / min | Empresa 4, divergentes / min | Total, divergentes / min | Sem comparação | Fonte |
|---|---:|---:|---:|---:|---:|---|
| 2026-10 | 37 / −4.669 | 11 / −226 | 1 / −12 | **49 / −4.907** | 58 | `dinheiro_obra.tsv:9–11` |
| 2026-11 | 106 / −9.214 | 37 / +588 | 3 / +253 | **146 / −8.373** | 162 | `dinheiro_obra.tsv:12–14` |
| 2026-12 | 39 / +144 | 9 / −33 | 7 / +245 | **55 / +356** | 88 | `dinheiro_obra.tsv:15–17` |
| **Total** | | | | **250 / −12.924** | **308** | `dinheiro_obra.tsv:9–17` |

**Exportadas intactas por hash: sim, nos 7 TXT vigentes da medida**, exportações `16`, `17`, `14`, `19`, `27`, `24` e `25`, pela igualdade base × obra informada. O comando calcula SHA-256 sobre o conteúdo de cada TXT vigente. A comparação independente com a saída da base e o efeito de eventual reprocessamento ficam [nao verificado]. `dinheiro_obra.tsv:2–8` · `app/chamados/management/commands/medir_passivo_slot_celula.py:82–93` · `app/folha/export.py:568–579, 685–699`

## 5. Veredito

**O passivo tem dono para tudo? Não.** Falta atribuição comprovada por ID para as **118 perdas** e os **153 ganhos**. O bloqueio é de evidência: o TSV traz o booleano e omite o ramo executado, o `SLOT`, a via, a ata, a batida e a trilha. As fixtures demonstram os mecanismos, mas a atribuição desses mecanismos às linhas da Sombra fica [nao verificado]. O próximo passo é colher os retornos e testemunhas dos 271 IDs em ambos os lados e conferir que reproduzem o diff. A sonda detalhada passa `agora` explicitamente, enquanto o c10 chama o juiz sem esse argumento. O corte precisa ser conferido na comparação. `app/docs/LEIS.md:122` · `app/chamados/management/commands/medir_passivo_slot_celula.py:62–73` · `app/chamados/management/commands/medir_ramo_slot_celula.py:103–110, 193–226`

Entreguei o conteúdo do `r.md` nesta resposta, em leitura pura. O teor independente do handback citado fica [nao verificado].

## 05/12 00:45 · sessao 8117b5bf3b85 · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: vermelho 5 | proximo: sincronizar o selo com os 87 asserts e comparar os quatro smokes na base e na obra | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:24  
leis lidas: LEI-AKITA (origem e RED, `CLAUDE.md:11`, `CLAUDE.md:22`), PADRAO-NA-CURA (L-123, `app/docs/LEIS.md:144`), `suite-e-pistas` (`.claude/skills/suite-e-pistas/SKILL.md:38`) e `cura-e-selos` (`.claude/skills/cura-e-selos/SKILL.md:13`).

Entrego o conteúdo de `r.md` nesta resposta. A cópia é somente leitura. Para o diff, consultei apenas os objetos Git dos hashes informados. `bin/codex_pergunta.sh:860`, `bin/codex_pergunta.sh:864`

### 1. Ausência — salvar atestado como falta

**Ambiente/infra do Chromium na medição.** O traceback mostra `Chromium sem medição concluída na etapa "carregando o documento no Chromium"` e registra `Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`. O instrumento devolve essa mensagem ao vencer o prazo de 30 s. O POST do cliente Django já havia passado pelas verificações de `204` e de persistência da falta aprovada. A falha veio antes dos asserts de efeito, chips e painel. D-Bus como causa do prazo vencido e reprodução na base [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/smoke_feriado_chromium.js:119`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:140`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:143`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:177`

### 2. Feriado — painel recortado na ficha real

**Ambiente/infra do Chromium na medição.** O subteste de `base.html`, página, feriado, largura 1366 esperava uma falha com `'fichaReal': True,.*'painelNaViewport': True, 'painelSemRecorte': False`. Recebeu a mesma mensagem de prazo vencido durante a carga do documento. O `assertRaisesRegex` falhou porque a sonda parou antes da comparação de geometria. D-Bus como causa deste bloco e reprodução na base [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:585`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:600`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766`, `app/core/tests/smoke_feriado_chromium.js:119`

### 3. Pautas — remetente abre a própria pauta

**Ambiente/infra da sonda é hipótese.** Em `pra_mim`, o traceback traz `SEM-LINHA []`. A sonda chegou à busca no DOM, encontrou zero rótulos com o título esperado e retornou antes do clique. Os asserts sobre POST e `lido_em` ficaram depois desse ponto. A causa de a lista estar sem os rótulos, o papel do temporizador e a reprodução na base estão [nao verificado]. `app/pautas/tests/test_smoke_clique_pauta_lida.py:85`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:199`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:205`

### 4. Pautas — clicar no texto

**Ambiente/infra da sonda é hipótese.** Em `supervisao`, com `no_texto=True`, o traceback também traz `SEM-LINHA []`. A sonda retornou antes da linha que escolhe o texto como alvo. O assert de zero POSTs ficou depois desse ponto. A causa de a lista estar sem os rótulos e a reprodução na base estão [nao verificado]. `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:91`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:210`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:211`

O diff `889952d54..91c8a538e` preserva os arquivos dos quatro smokes, o instrumento Chromium compartilhado e o template do copiloto. Essa igualdade é de código. O resultado dos smokes em `889952d54` está [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766`, `app/core/tests/smoke_feriado_chromium.js:119`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`, `app/templates/core/_copiloto.html:359`

### 5. Chamados — contagem de asserts

**Diff da obra, confirmado.** O traceback mostra `87 != 85`. O teste leu `test_e4_backfill_porta_c3.py` do mesmo diretório, contou **87** pela AST e comparou com **85** da tabela `ASSERTS_MAIN`. A obra adicionou o arquivo contado e a entrada da tabela. Ambos estavam ausentes em `889952d54` e em `c3a691007`. Em `a4e445bf1`, a contagem era 85. `d8c3bcde7` acrescentou os dois `self.assert*` das linhas 660 e 661 e deixou a tabela em 85. A recontagem da cópia deu 87. `app/chamados/tests/test_e4c_f5_duble_conforme.py:24`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:31`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:52`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:83`, `app/chamados/tests/test_e4_backfill_porta_c3.py:660`, `app/chamados/tests/test_e4_backfill_porta_c3.py:661`

**Linha a curar:** atualizar `ASSERTS_MAIN['test_e4_backfill_porta_c3']` de 85 para **87** na linha 24 e registrar no comentário os dois asserts da recusa de destino de empresa sem trava. O padrão é **Architecture Conformance Test**. O selo da obra exige igualdade exata entre a contagem AST e a referência declarada. A cura preserva a igualdade, o contador e os asserts de comportamento. `app/docs/GLOSSARIO.md:15`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:24`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:52`, `app/chamados/tests/test_e4_backfill_porta_c3.py:655`

| Teste | Causa | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel` | Ambiente/infra — prazo da medição Chromium | `app/core/tests/test_smoke_clique_ausencia_efeito.py:168` |
| `test_MORDE_painel_recortado_na_ficha_real` | Ambiente/infra — prazo da medição Chromium antes da geometria | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766` |
| `test_MORDE_a_remetente_abre_a_propria_pauta_e_ela_nao_vira_lida` | `SEM-LINHA []` antes do clique. Ambiente/infra é hipótese [nao verificado] | `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:199` |
| `test_MORDE_clicar_o_texto_e_nao_o_rotulo_nao_posta` | `SEM-LINHA []` antes do clique. Ambiente/infra é hipótese [nao verificado] | `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:210` |
| `test_contagem_dos_asserts_igual_ao_main` | Diff da obra — 87 medidos, 85 declarados | `app/chamados/tests/test_e4c_f5_duble_conforme.py:24`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:52` |

**Contador == 5.**

## 05/12 00:45 · sessao f121f731d0cf · OS6-BOTAO-DO-DIA · leitura · origem=Code

RESUMO: vermelho | proximo: obter o diff da base e conferir o JSON e o DOM de Pra mim | onde: app/pautas/tests/test_smoke_clique_pauta_lida.py:174
leis lidas: LEI-AKITA 1 e 5 (`CLAUDE.md:11`, `CLAUDE.md:22`), prova por arquivo:linha (`CLAUDE.md:151`), L-123 (`app/docs/PLANO-PADROES.md:61`), `suite-e-pistas` (`.claude/skills/suite-e-pistas/SKILL.md:38`) e `cura-e-selos` (`.claude/skills/cura-e-selos/SKILL.md:16`).

A cópia de leitura é um `git archive` e o `git diff 0a1b59ab1..8c2a8e296` retornou `not a git repository`. Entrego o conteúdo de `r.md` nesta resposta porque a cópia é somente leitura. A atribuição ao diff e a existência de falhas já na base ficam [nao verificado]. `bin/codex_pergunta.sh:775`, `bin/codex_pergunta.sh:987`.

### Prova textual do anexo

- **T — 7 erros de execução do Chromium.** O traceback termina em `subprocess.TimeoutExpired` e `timed out after 120 seconds` enquanto o subprocesso executava `chromium --dump-dom` sobre `file://`. Em Tipo de Ausência, a exceção ocorre antes da leitura do veredito e das verificações de POST e gravação. Em Folha, ocorre após o HTTP 200, antes de o navegador devolver as medidas de geometria. A falha imediata é do instrumento. A origem do travamento no navegador, no host ou no conteúdo carregado fica [nao verificado]. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:104`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:145`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:154`, `app/core/tests/test_smoke_chromium.py:115`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:261`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:265`.
- **M — 4 falhas de medição no smoke de feriado.** Os quatro blocos trazem `Chromium sem medição concluída na etapa "carregando o documento no Chromium"` e `errosConsole: []`. Essa é a etapa inicial do driver, que devolve a mensagem ao expirar a espera de 30 s sem avanço registrado. O assert de `motivo` falha antes da comparação das medidas. Por isso o `assertRaisesRegex` recebe o diagnóstico do instrumento em cada mutante. A causa da falta de medição fica [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:30`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/smoke_feriado_chromium.js:119`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766`.
- **E — 1 falha no processo do smoke de feriado.** O Python acusa `1 != 0` no retorno do Node. O stderr traz `Error: Chromium encerrou (0)`, produzido pelo callback de saída do Chromium, e `Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`. A falha observada é do processo do instrumento, antes de o Python validar o resultado da medição. O papel causal do D-Bus e o motivo do encerramento ficam [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/smoke_feriado_chromium.js:24`, `app/core/tests/smoke_feriado_chromium.js:41`.
- **P — 1 falha antes do clique em Pautas, com causa [nao verificado].** A sonda devolveu `SEM-LINHA []`. Ela encontrou a raiz e a subaba, mas, na checagem agendada para 700 ms, coletou zero rótulos com o seletor esperado. O teste parou no assert que exigia um dicionário, antes de reenviar o POST e verificar `lido_em`. O teste verifica HTTP 200 no GET, mas o anexo não traz o corpo da resposta. O primeiro ponto a conferir é se a pauta A veio em `enviadas` e se `desenhar` chegou a inserir seu rótulo. A origem da ausência entre resposta, renderização e temporização fica [nao verificado]. `app/pautas/tests/test_smoke_clique_pauta_lida.py:75`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:84`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:170`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:203`, `app/pautas/views.py:66`, `app/templates/core/_copiloto.html:359`, `app/templates/core/_copiloto.html:492`.

**Linha a curar e padrão quebrado pela obra** ficam [nao verificado] para os 13 blocos. O próximo passo é ler o diff da base indicada. Para Pautas, a evidência que falta é o `enviadas` do GET e o estado de `#hx-pautas-lista` na hora da sonda. `CLAUDE.md:22`, `app/docs/PLANO-PADROES.md:62`, `app/pautas/views.py:66`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:86`.

| Teste | Causa observada | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_MORDE_o_clique_na_linha_salva_na_porta_de_editar_e_o_codigo_nao_muda` | Ambiente/instrumento (T). Chromium excedeu 120 s na edição. | `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:152`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97` |
| `test_MORDE_sem_nome_o_navegador_nao_posta_e_nada_grava` | Ambiente/instrumento (T). Chromium excedeu 120 s antes do veredito `SEM-POST`. | `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:143`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97` |
| `test_1366x768_com_o_badge_bloqueado_ACESO_os_tres_eixos_cabem` | Ambiente/instrumento (T). Chromium excedeu 120 s a 1366×768 com o badge aceso. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:286`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_1366x768_o_atalho_Tela_anterior_NAO_custa_fileira` | Ambiente/instrumento (T). Chromium excedeu 120 s na medição do atalho a 1366×768. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:413`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_1920_a_barra_nao_transborda_e_o_console_esta_limpo` | Ambiente/instrumento (T). Chromium excedeu 120 s antes de medir barra e console a 1920×768. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:272`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_1920_com_o_badge_bloqueado_ACESO_os_tres_eixos_cabem` | Ambiente/instrumento (T). Chromium excedeu 120 s a 1920×768 com o badge aceso. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:283`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_1920_o_atalho_Tela_anterior_NAO_custa_fileira` | Ambiente/instrumento (T). Chromium excedeu 120 s na medição do atalho a 1920×768. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:410`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_MORDE_gatilho_ausente` | Ambiente/instrumento (M). O prazo expirou na etapa inicial e o mutante esperava `Gatilho ausente no calendário`. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:607`, `app/core/tests/smoke_feriado_chromium.js:119` |
| `test_MORDE_painel_recortado_na_ficha_real` | Ambiente/instrumento (M). O prazo expirou na etapa inicial e o mutante esperava `'painelSemRecorte': False`. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:600`, `app/core/tests/smoke_feriado_chromium.js:119` |
| `test_MORDE_painel_sobre_o_gatilho` | Ambiente/instrumento (M). O prazo expirou na etapa inicial e o mutante esperava `'distancia': 0, 'painelEncostado': False`. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:625`, `app/core/tests/smoke_feriado_chromium.js:119` |
| `test_MORDE_viewport_do_host` | Ambiente/instrumento (M). O prazo expirou na etapa inicial e o mutante esperava `'larguraViewport': 1365`. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:604`, `app/core/tests/smoke_feriado_chromium.js:119` |
| `test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas` | Ambiente/instrumento (E). Node retornou 1 com `Chromium encerrou (0)` no subteste `base.html`, página, 1366. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/smoke_feriado_chromium.js:41` |
| `test_MORDE_a_remetente_abre_a_propria_pauta_e_ela_nao_vira_lida` | Causa [nao verificado] (P). A sonda retornou `SEM-LINHA []` antes do clique. | `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174` |

**Contador == 13** no anexo e na tabela. São **7 ERROR** (T) e **6 FAIL** (4 M + 1 E + 1 P). `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`.

## 05/12 00:43 · sessao accd71df4cc2 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

**c18 implementada e verde nos testes locais.** O `--check` confere os cinco arquivos pelo manifesto SHA-256 gravado na emissão. O RELATO raspa e valida a cópia privada de A mesmo depois que uma geração avulsa grava B no inventário local. [gerar_inventario.py](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/gerar_inventario.py:505) · [relato.sh](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/relato.sh:174) [nao verificado]

- **RED 1.** Na base fornecida, adiantar só o histórico fez `--check` divergir em `espinha_v0.json` e `lista.md`. O mutante que volta a ler o deploy e rederivar a ESPINHA-E reproduziu a falha por `AssertionError`. [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1058) [nao verificado]
- **RED 2.** Na base, gerar B fez a publicação de A falhar por `AssertionError` com `ESPINHA-E divergente da emissão da Grade`. O mutante que volta a comparar A com o par local B reproduziu a recusa. Também morreram os mutantes que ignoram a cópia privada explícita no `--check` e que pulam a conferência dos bytes privados. [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1075) [nao verificado]
- **Bloqueio 3.** O teste passou na base, que já lia `por_frente.md` da cópia privada. Redirecionar só esse arquivo para o inventário local fez o teste falhar por `AssertionError` na comparação dos bytes, com `Frente de outra rodada` na saída. [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1098) [nao verificado]

**Resultados locais:** publicação **59/59**, Grade em dados **41/41**, Placar **37/37**, Inventário **4/4** e `bash -n bin/relato.sh` com rc **0**. As **16 variantes reconstruídas** do laudo e as **5 da c18** morreram por `AssertionError`, com zero erros nos alvos. Os patches exatos anteriores [nao verificado]. [Resultados e mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:22)

Entregues [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:1) e [msg_c18.txt](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/msg_c18.txt:1). Suíte integral, certificação pelo Code e pelo verificador, e efeito em produção [nao verificado]. [nao verificado]

## 05/12 00:42 · sessao 2cbd2bcb55f1 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code confere os REDs e Opus alinha a bateria Bash | onde: bin/tests/test_suite_rota_pista.sh:257
leis lidas: CLAUDE.md:11, :14, :17, :22, :26, :29, :31, :33, :58, :243; app/docs/PROMPTS.md:3258, :3265, :3515.

A suíte Python inteira passou na cópia com **rc 0, `Ran 93 tests`, `OK`**. Na base `29e9f5cef`, os seis REDs deram **rc 1, `Ran 6 tests`, `FAILED (failures=22)`**, com as falhas dos subcasos registradas. Os nove mutantes deram rc 1 e `FAILED`. [Saída local](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:22)

| Item | Regra removida pelos mutantes |
| --- | --- |
| 1. IFS | Retirar o IFS explícito do split de `LABELS` e voltar a unir as chaves do recibo remoto com o IFS ambiente. `app/r.md:93` |
| 2. Escritor | Pular a guarda de destinos do wrapper, permitindo sobrescrever o TSV por um alias. `app/r.md:95` |
| 3. Pre-opus | Aceitar `--only` e extras, ou dispensar `Found − podados = Ran`. `app/r.md:96` |
| 4. Escopo | Usar o argv pedido quando a prova falta e aceitar a última linha quando a prova se repete. `app/r.md:98` |
| 5. Legado | Exigir `Ran` para contar a inteira registrada em cinco campos. `app/r.md:99` |
| 6. Coleta | Remover o NUL depois de SSH retornar 0, ou gravar a hora local no campo `fim` remoto. `app/r.md:100` |

**Bloqueio de integração.** O selo Bash protegido ainda exige que `pre-opus -- --failfast` chegue à trava. A c5 recusa extras antes da rota, conforme pedido. A bateria Bash completa, o primeiro efeito em produção e eventual truncamento silencioso no servidor ficam [nao verificado]. `bin/tests/test_suite_rota_pista.sh:257`, `bin/suite.sh:257`, `app/r.md:20`.

Entrega na cópia, sem commit. [msg_c5.txt](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c5.txt:3) contém a linha `LEI-AKITA` com `padrao=n/a (instrumento)`. [r.md](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:1) reúne a cura, as saídas e o bloqueio para conferência. [nao verificado]

## 05/12 00:42 · sessao f7eae7b03943 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 13 | proximo: obter os 13 tracebacks completos e o diff 0a1b59ab1..8c2a8e296 | onde: app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764  
leis lidas: LEI-AKITA 1 e 5, `CLAUDE.md:11` e `CLAUDE.md:22`; PADRAO-NA-CURA, `CLAUDE.md:60`; LER ANTES DE AFIRMAR, `CLAUDE.md:151`; L-071 e L-072, `app/docs/LEIS.md:98` e `app/docs/LEIS.md:99`.

O anexo reproduzido contém **7 cabeçalhos `ERROR` e 6 `FAIL`**. Faltam os quadros do traceback, a exceção final e o `stderr` de cada caso. A consulta Git retornou `not a git repository`, deixando o diff e o estado dos testes na base sem verificação. A classificação entre obra, base e ambiente fica **[nao verificado] em 13/13**. [nao verificado]

Nos cinco FAILs de feriado, o cabeçalho aponta o cenário `base.html`, página, feriado, 1366. O código registra esse cenário em `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:703` e `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:728`. O lançador registra `Chromium encerrou (...)` quando recebe o evento `exit` em `app/core/tests/smoke_feriado_chromium.js:41`. O teste verifica o retorno do processo e a presença de saída antes de conferir as medições em `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574` e `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764`. A mensagem relatada para a `inteira_c11` é compatível com esse caminho. Sua ocorrência na `inteira_c11b` e a origem do encerramento ficam [nao verificado].

Nos sete ERRORs, Ponto chama o Chromium diretamente e Folha usa `abre()` depois do GET da tela. O tipo da exceção e o ponto em que ocorreu ficam [nao verificado]. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:260` e `app/core/tests/test_smoke_chromium.py:115`.

A linha a curar e o padrão quebrado pela obra ficam [nao verificado] para os 13 casos. A coluna final aponta o caminho no código da cópia. A prova da causa na execução fica [nao verificado].

| Teste | Causa | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_MORDE_o_clique_na_linha_salva_na_porta_de_editar_e_o_codigo_nao_muda` | `ERROR` · [nao verificado] | Clique, POST na porta de edição e código preservado. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:152`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:155`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:158` |
| `test_MORDE_sem_nome_o_navegador_nao_posta_e_nada_grava` | `ERROR` · [nao verificado] | Espera `SEM-POST` e ausência de gravação. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:145`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:148` |
| `test_1366x768_com_o_badge_bloqueado_ACESO_os_tres_eixos_cabem` | `ERROR` · [nao verificado] | Mede a barra acesa a 1366 px, com 12 pílulas e uma fileira esperadas. `app/folha/tests/test_retrato_folha_smoke_chromium.py:285` |
| `test_1366x768_o_atalho_Tela_anterior_NAO_custa_fileira` | `ERROR` · [nao verificado] | Compara altura e fileiras com e sem o atalho a 1366 px. `app/folha/tests/test_retrato_folha_smoke_chromium.py:401`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:405`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:412` |
| `test_1920_a_barra_nao_transborda_e_o_console_esta_limpo` | `ERROR` · [nao verificado] | Mede a barra a 1920 px e confere o console. `app/folha/tests/test_retrato_folha_smoke_chromium.py:271`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:443`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:472` |
| `test_1920_com_o_badge_bloqueado_ACESO_os_tres_eixos_cabem` | `ERROR` · [nao verificado] | Mede a barra acesa a 1920 px, com 12 pílulas e uma fileira esperadas. `app/folha/tests/test_retrato_folha_smoke_chromium.py:282` |
| `test_1920_o_atalho_Tela_anterior_NAO_custa_fileira` | `ERROR` · [nao verificado] | Compara altura e fileiras com e sem o atalho a 1920 px. `app/folha/tests/test_retrato_folha_smoke_chromium.py:401`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:405`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:409` |
| `test_MORDE_gatilho_ausente` | `FAIL` · [nao verificado] | O controle espera `Gatilho ausente no calendário` depois da medição. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764` |
| `test_MORDE_painel_recortado_na_ficha_real` | `FAIL` · [nao verificado] | O controle espera detectar recorte do painel na ficha real. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:597` |
| `test_MORDE_painel_sobre_o_gatilho` | `FAIL` · [nao verificado] | O controle espera distância zero e `painelEncostado` falso. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:622` |
| `test_MORDE_viewport_do_host` | `FAIL` · [nao verificado] | O controle força 1365 px e espera essa largura na medição. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:565`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:603` |
| `test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas` | `FAIL` · [nao verificado] | O cenário confere a medição e o console depois de executar o navegador. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:588`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:585`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:769` |
| `test_MORDE_a_remetente_abre_a_propria_pauta_e_ela_nao_vira_lida` | `FAIL` · [nao verificado] | Confere a sonda do clique, o POST 204 e o estado de leitura. `app/pautas/tests/test_smoke_clique_pauta_lida.py:173`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:198`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:204`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:205` |

**Contador da tabela = 13**. O conteúdo de `r.md` foi entregue nesta resposta em respeito à restrição de leitura pura. [nao verificado]

## 05/12 00:40 · sessao 685dd2ebc1e6 · UI-RESCISAO · construtor · origem=Code

Implementei a c1d na cópia. O atalho **Rescisão** em `/folha/` abre o drawer com busca por CPF ou nome completo, lista de desligamentos, posição individual, prévia PDF pelo Card 4 e histórico paginado. Cada prévia grava o PDF sem hash. O histórico abre o arquivo daquela emissão. [Atalho](/home/ronald/wt-codex-ui-rescisao-001531/app/templates/folha/index.html:14) · [Emissão e histórico](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/views_rescisao.py:56)

**Validação parcial.** Os dois testes do período falharam antes da cura e depois passaram com `Ran 2 tests` e `OK`. Dois mutantes produziram `FAILED`: trocar a data de desligamento pelo fim da competência e ignorar o corte cadastrado da empresa. [RED e mutantes](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:51) [nao verificado]

A execução Django parou no import de `django.core`. Os sete testes de integração, a medição do CHECK-DE-TELA para 10 e 200 desligados e o smoke no navegador seguem **[nao verificado]**. O roteiro de clique para Fernando está no relato. [Bloqueio](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:44) · [Roteiro](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:85) [nao verificado]

A tela lê o aviso home office da ausência aprovada. A fonte estruturada para distinguir trabalhado de indenizado ficou **[nao verificado]**. O TXT segue pendente da decisão sobre a porta. [Aviso](/home/ronald/wt-codex-ui-rescisao-001531/app/templates/folha/_rescisao_posicao.html:86) · [Corte da c2](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:94)

[r.md](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:1) · [msg_c1d.txt](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1d.txt:7)

## 05/12 00:37 · sessao 094500b26e9f · RESOLVER-F1 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a integração e a sessão medir base × obra na SOMBRA | onde: app/r.md:16  
leis lidas: L-099 e L-126 (`app/docs/LEIS.md:122`, `app/docs/LEIS.md:147`), LEI-AKITA (`CLAUDE.md:8`), DINHEIRO item 1 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20`) e RED-CERTO (`.claude/skills/codex-e-agentes/SKILL.md:22`).

O instrumento está na cópia. `--c10 passivo` emite o TSV das carimbadas `hora` e `data_hora`, com e sem célula, ordenado por ID e com o veredito do juiz real. `--c10 dinheiro` mede o delta assinado **hora declarada − marco S139** por empresa e competência e calcula o SHA-256 do conteúdo dos TXT vigentes. `app/chamados/management/commands/medir_passivo_slot_celula.py:62`, `app/chamados/management/commands/medir_passivo_slot_celula.py:75`.

A sonda local com dublês deu `Ran 2 tests` e `OK`. Cada mutante deu `FAILED (failures=1)`. Recolocar `celula_id__isnull=False` no passivo removeu a pergunta sem célula. Trocar o SHA-256 calculado por `registro.hash_sha256` fez falhar a comparação com o conteúdo vigente. `app/r.md:11`, `app/chamados/tests/test_medir_passivo_slot_celula.py:154`, `app/chamados/tests/test_medir_passivo_slot_celula.py:208`.

A integração parou antes da coleta por falta de `django.core`. A captura efetiva de SQL, os totais e a igualdade dos hashes na SOMBRA ficam [nao verificado]. `app/manage.py:11`, `app/chamados/tests/test_medir_passivo_slot_celula.py:107`, `app/r.md:31`.

Entregues [msg_c10.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c10.txt:3) com `padrao=n/a (medida)` e [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:16) com os comandos para a régua e a SOMBRA.

## 05/12 00:32 · sessao b4656545b51c · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: vincular o --check à emissão fixada, conferir a publicação pela cópia privada e matar o mutante de por_frente.md | onde: bin/gerar_inventario.py:506
leis lidas: LEI-AKITA 1–10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`). Íntegra do aval GRADE-DESCONGELA-0412-2359 [nao verificado].

### Bloqueios

1. **O `--check` avulso recalcula com as fontes correntes.** Em memória, gerei a emissão A com deploy `.000000` e alterei só o histórico para `.000001`. A publicação retornou `0` e entregou os cinco arquivos de A, byte a byte. O `--check` retornou `1` com `DIVERGE: espinha_v0.json` e `DIVERGE: lista.md`. Instrumentei uma chamada a `ler_deploy` e uma a `dados_da_espinha` no `--check`, e zero de ambas na publicação. (`bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:599`, `bin/gerar_inventario.py:617`, `bin/gerar_inventario.py:663`)
2. **A publicação ainda depende do par local depois de fixar a emissão.** Na mesma sonda, rodei o gerador avulso com `.000001`. Ele gravou B no inventário local e a cópia privada de A ficou intacta. Publicar A passou a devolver `ESPINHA-E divergente da emissão da Grade`. O gerador libera a trava ao sair. A etapa seguinte adquire a trava compartilhada e compara o JSON privado de A com o par local, que já pode ser B. (`bin/gerar_inventario.py:491`, `bin/gerar_inventario.py:503`, `bin/gerar_inventario.py:623`, `bin/gerar_inventario.py:659`, `bin/relato.sh:175`, `bin/relato.sh:185`)
3. **Mutante novo vivo, 97/97.** Fiz só `por_frente.md` voltar a ser lido do inventário local. Após emitir A, acrescentei `Frente de outra rodada` apenas àquele arquivo local. O controle publicou os cinco arquivos de A. O mutante também retornou `0` e publicou a frente alterada junto dos outros quatro arquivos de A. O RED existente altera apenas `lista.md`, e o conferidor testa presença para `por_frente.md`. (`bin/relato.sh:179`, `bin/gerar_inventario.py:487`, `bin/tests/test_grade_publicada.py:1033`, `bin/tests/test_grade_publicada.py:1044`)

### Curas do c16b e provas

- **Delta isolado, curado na origem.** Com deploy e Grade iguais, a rodada do RELATO sai do reaproveitamento antecipado, renderiza o delta `1 → 2`, preserva a `hora` registrada e usa os mesmos bytes para o inventário local e a cópia privada. O teste confirma a lista atualizada e o par ESPINHA-E idêntico entre as rodadas. (`bin/gerar_inventario.py:601`, `bin/gerar_inventario.py:605`, `bin/gerar_inventario.py:610`, `bin/gerar_inventario.py:623`, `bin/tests/test_grade_publicada.py:1011`)
- **Segunda leitura do deploy e segunda derivação da ESPINHA-E, removidas da publicação.** O gerador fixa carimbo, SHA e contagem. A publicação lê o JSON privado, raspa seus valores e projeta os dois formatos. A troca isolada no histórico passou. A troca do par local ainda aciona o bloqueio 2. (`bin/gerar_inventario.py:463`, `bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:512`, `bin/tests/test_grade_publicada.py:1033`)
- **Os três mutantes do c16b morreram.** Retirar o tipo inteiro de `estados` aceitou `true` e `1.0`. Ignorar só `emissao.deploy` aceitou o carimbo adulterado. Recontar na CLI escreveu **2** sob injeção de **13**. Cada variante falhou por asserção, com zero erros nos alvos. (`bin/gerar_inventario.py:491`, `bin/gerar_inventario.py:497`, `bin/tests/test_grade_publicada.py:656`, `bin/tests/test_grade_publicada.py:924`)

Os quatro blobs da cópia e os quatro reconstruídos em memória conferiram com os prefixos do `delta.diff`. Com o código-base reconstruído e os testes da c17, os dois REDs produziram **2 `AssertionError`, 0 erros**. O primeiro acusou `DIVERGE: lista.md`. O segundo recebeu `ESPINHA-E divergente da emissão da Grade` em vez de `0`. O controle c17 passou **56 de publicação, 37 de Placar e 4 de Inventário**, com Git simulado e datas de prova fixadas em `[nao verificado]`. (`bin/tests/test_grade_publicada.py:91`, `bin/tests/test_grade_publicada.py:817`, `bin/tests/test_grade_publicada.py:1026`, `bin/tests/test_grade_publicada.py:1046`, `bin/tests/test_grade_fonte_em_dados.py:801`)

**16/16 variantes reproduzidas em memória morreram por `AssertionError`, com zero erros nos alvos.** Além dos três acima, os nove anteriores foram confiar no JSON recebido, aceitar booleano em `obras_lidas`, restaurar `groupby` contíguo, mascarar após serializar, fixar o UUID, substituir `&&` por `;`, publicar a rodada privada, ignorar o SHA e restaurar a lista JSON avulsa. Os quatro da c17 foram reaproveitar pelo par, reler o deploy, rederivar a ESPINHA-E e raspar a lista local posterior. Usei variantes reconstruídas das descrições. Os patches exatos do construtor [nao verificado]. (`bin/tests/test_grade_publicada.py:841`, `bin/tests/test_grade_publicada.py:900`, `bin/tests/test_grade_publicada.py:936`, `bin/tests/test_grade_publicada.py:949`, `bin/tests/test_grade_publicada.py:961`, `bin/tests/test_grade_publicada.py:996`, `bin/tests/test_grade_publicada.py:1011`, `bin/tests/test_grade_publicada.py:1033`, `bin/tests/test_grade_fonte_em_dados.py:826`)

**Asserções anteriores preservadas.** A comparação por AST manteve os 95 métodos anteriores e todas as expressões de asserção. A testemunha do JSON ganhou a guarda de tipo `dict` antes de `['obras']` e manteve as quatro verificações de estado. Os novos mocks retiram a datação real da cobertura dessas sondas. O delta acrescenta zero `try/except`, e `bash -n` passou. (`bin/tests/test_grade_fonte_em_dados.py:799`, `bin/tests/test_grade_fonte_em_dados.py:824`, `bin/tests/test_grade_publicada.py:815`, `bin/gerar_inventario.py:502`, `bin/relato.sh:184`)

### Testemunhas, padrão e escopo

- **A emissão é compartilhada em parte.** O RELATO encaminha a tomada privada da Grade ao Inventário e raspa `lista.md`, `nascentes.md` e `por_frente.md` da cópia emitida. A ESPINHA-E pública usa o JSON dessa cópia, sujeito à comparação com o par local. O Placar usa a Grade privada e vincula rodada, HEAD e SHA, mas sua raspagem relê a Grade e refaz a projeção. O `--check` avulso deriva das fontes correntes. Portanto, a exigência de todos lerem uma emissão fixada sem recalcular fica pendente. (`bin/relato.sh:95`, `bin/relato.sh:171`, `bin/relato.sh:179`, `bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:603`, `bin/placar_grade.py:346`, `bin/placar_grade.py:627`, `bin/placar_grade.py:648`)
- **A linha LEI-AKITA nomeia um padrão realizado.** `projecao reconstruivel` consta no plano e aparece no diff: o Markdown público da ESPINHA-E sai dos mesmos dados raspados que geram o JSON. A Grade da cópia conferiu com **469 obras e zero recusas**. A ESPINHA-E leu **77** e emitiu **56** na sonda. (`app/docs/PLANO-PADROES.md:57`, `bin/gerar_inventario.py:463`, `bin/gerar_inventario.py:483`, `bin/gerar_inventario.py:512`, `bin/placar_grade.py:535`)
- **Mão dupla quanto ao escopo, pouso bloqueado pela evidência.** O delta c17 anexado tem **quatro** caminhos, todos em `bin/` ou `bin/tests/`. O classificador deu mão dupla e o juiz da lista fechada liberou os quatro, considerando também as versões anteriores dos dois selos. O delta tem zero alterações em `ponto/`, `folha/` de produção, célula, export ou holerite. O DIFF DP é lido como agregado para a tabela do Inventário. (`bin/mao_unica.py:220`, `bin/codex_pergunta.sh:278`, `bin/gerar_inventario.py:293`, `bin/gerar_inventario.py:534`, `CLAUDE.md:249`)

HEAD Git, suíte integral, banco, logs e efeito em produção [nao verificado]. [nao verificado]

## 05/12 00:32 · sessao 8479bf617325 · TELA-LINK-CALENDARIO · leitura · origem=Code

RESUMO: vermelho | proximo: encurtar e remedir a sombra pela fonte | onde: app/core/tests/marca_cron15.py:63
leis lidas: cura na origem e escritor único (`CLAUDE.md:11`, `CLAUDE.md:26`), prazo, tripwire e item de fila (`.claude/skills/cura-e-selos/SKILL.md:20`).

1. **O gatilho.** O `import config.crons` funciona. `RAW` guarda a lambda da sombra, e `_SchedDerivado.__getitem__` só a chama quando alguém lê `e['sched']`. No traceback, `_pares()` faz essa leitura antes de excluir o estágio `infra`. A lambda chama `inicio_derivado`, que levanta `CronNaoCabe` se o início calculado cair antes do piso. (`app/config/crons.py:94`, `app/config/crons.py:109`, `app/config/crons.py:350`, `app/config/crons.py:271`, `app/chamados/tests/test_contract_crons.py:94`)

2. **As entradas e o vizinho.** `DUR_MAX_S['sombra.sh']` recebe **5.188 s** do `dur_s` no JSON ao lado do módulo. O vizinho é **`pre_fechamento --apply`**, declarado como `25 5 * * *`, diariamente às **05:25**, com `depende=()`. O piso é **04:05** e a tolerância é **120 s**. O cálculo usa esses valores sem consultar relógio, dia da semana, variáveis de ambiente, `logs/`, `placar.jsonl` ou `logs/fim/`. O placar vivo é entrada do gerador do JSON, em outra etapa. (`app/config/crons.py:150`, `app/config/crons.py:154`, `app/config/crons.py:160`, `app/config/crons_duracao.json:78`, `app/config/crons.py:182`, `app/config/crons.py:183`, `app/config/crons.py:219`, `app/config/crons.py:266`, `app/config/crons.py:406`, `bin/crons_duracao.py:61`)

3. **A conta e o resultado no main.** `ceil(5.188 / 60) = 87 min`. `05:25 − 2 min = 05:23`. `05:23 − 87 min = 03:56`, **9 min antes do piso**. Na árvore fornecida para `9b7c10805`, confirmei em memória que o import passa e a leitura do `sched` levanta a mesma exceção do anexo. **O agendamento é vermelho determinístico com esse JSON. O resultado dos 15 testes depende da data local em que a marca foi importada.** (`app/config/crons_duracao.json:78`, `app/config/crons.py:94`, `app/config/crons.py:266`, `app/config/crons.py:271`, `app/core/tests/marca_cron15.py:52`, `app/core/tests/marca_cron15.py:60`)

4. **Por que apareceu neste run.** O relógio está na **marca de teste CRON-15**. Ela captura a data local do processo uma vez, com `datetime.date.fromtimestamp(time.time())`, e aplica `unittest.expectedFailure` aos 15 testes até **04/12/2026 inclusive**. A partir de **05/12**, devolve os testes sem essa marca e a mesma exceção aparece como `ERROR`. Confirmei a transição em memória com as duas datas. O horário exato do import, o fuso efetivo do runner e as datas das outras suítes são [nao verificado]. (`app/core/tests/marca_cron15.py:27`, `app/core/tests/marca_cron15.py:32`, `app/core/tests/marca_cron15.py:52`, `app/core/tests/marca_cron15.py:57`, `app/core/tests/marca_cron15.py:63`)

A correção na origem, com a janela atual, é encurtar o ensaio e obter uma medição real de **até 4.680 s já com a folga de 1,5**, pelo gerador do JSON. Para remedir enquanto o derivado ainda recusa, a referência para validar a amostra é o horário efetivamente instalado. O filtro atual volta a ler `e['sched']` e pode levantar a mesma exceção antes de gravar a nova medida. O horário instalado e uma nova medição são [nao verificado]. (`app/core/tests/marca_cron15.py:29`, `bin/crons_duracao.py:73`, `bin/crons_duracao.py:76`, `bin/crons_duracao.py:97`, `app/config/crons.py:2354`)

A sonda usou a árvore fornecida em modo somente leitura. A identidade dos commits e o delta de 36 arquivos ficam [nao verificado] de forma independente. [nao verificado]

## 05/12 00:23 · sessao 6aedc316aab3 · UI-RESCISAO · construtor · origem=Code

**UI-RESCISÃO c1c bloqueada no item 3.** A porta existente recebe empresa, mês e ano. O H12 classifica o desligamento na janela como `fora / rescisao_modulo_proprio`, e o montador do TXT mensal só inclui itens `entra`. Uma porta existente para emitir o TXT individual até a data da demissão ficou [nao verificado]. [folha/views.py:105](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/views.py:105) · [folha/export.py:819](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/export.py:819) · [folha/export.py:974](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/export.py:974)

O ensaio H12 existente rodou em memória com `Ran 4 tests` e `OK`. O mutante removeu o ramo `if sai_pela_rescisao(...)` e fez três casos retornarem `entra` no lugar de `fora`, com `FAILED (failures=3)`. A implementação parou antes do drawer e do registro O58. REDs novos, CHECK-DE-TELA de 10 × 200 e smoke [nao verificado]. [r.md:16](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:16) [nao verificado]

Entreguei o [relatório da parada e do corte da c2](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:1) e a [mensagem de commit com a linha LEI-AKITA](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1c.txt:1). [nao verificado]

## 05/12 00:18 · sessao 88d1b9dc544e · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 6 | proximo: refazer o RED para IFS, escrita, prova da inteira, métrica e coleta | onde: bin/suite.sh:315
leis lidas: CLAUDE.md:11 (origem), CLAUDE.md:17 (risco), CLAUDE.md:22 (RED primeiro), CLAUDE.md:26 (escritor único), CLAUDE.md:30 (contador igual ao universo), CLAUDE.md:31 (escopo do aval).

1. **A c4 fecha o `read` do relógio. A classe de IFS ainda está aberta.** Os três `read` de campos do escritor fixam seus separadores para tempo, medição e argv. A coleta remota usa `IFS=` para preservar o texto, e o leitor Python separa por tab explícito. No entanto, `_escopo_do_argv` divide `$LABELS` e `$ONLY` pelo IFS ambiente. Em memória, com `LABELS='core demo'` e argv `core demo`, o resultado mudou de `inteira` para `recorte`. Uma seleção de dois módulos também virou `recorte`. No leitor do recibo remoto, o `read` fixa o separador, mas `${campos[*]}` usa o IFS ambiente na checagem seguinte. O mesmo bloco `rc=0 rc=1 sha=abc oom=0` retornou 71 com IFS normal e 0 com IFS vazio. (bin/suite.sh:289–294,315–329,597,649–679; bin/suite_impacto_estado.py:44–53)

2. **Há um formatador canônico. A proteção do arquivo falha no chamador.** `_grava_recibo` é o ponto encontrado que escreve o TSV de nove campos, sob `flock`, no caminho da viva. O `rg` encontrou um leitor direto de produção, `suite_impacto_estado.py`, que aceita nove campos e normaliza o legado de cinco. `gerar_estado.py` delega a leitura. O selo também lê o TSV diretamente e escreve fixtures. As referências a `trava_teste.sh` e `pista_estado.py` no RELATO são históricas. A guarda de alias de `VOLTA_PORQUE` está dentro de `suite.sh`, mas `volta_intermediaria.sh` já truncou `"$OUT.porque"` antes de chamá-lo. Se esse caminho for um alias de `suites.log`, a recusa chega depois do truncamento. (bin/recursos.sh:106; bin/suite.sh:257–265,335–338,572–574,1177; bin/suite_impacto_estado.py:37–53; bin/gerar_estado.py:323–324; bin/tests/test_suite_impacto.py:830–836,1057,1270,1309–1311; app/docs/RELATO.md:7500; bin/volta_intermediaria.sh:39–45)

3. **O aval tem guarda na escolha. Falta prova da inteira no retorno do pre-opus.** O wrapper com motivo final roda os selos e chama a inteira sem `--volta`. Na chamada direta com `--volta` e motivo final válido, a decisão é `INTEIRA` antes de consultar o mapa, e a porta recusa `--only` ou extras junto de `--volta`. No pouso certificável, exige-se a porta da própria cópia e `cert_rc=0`. Já na pista de pre-opus, reproduzi em memória um pedido com `LABELS='core demo'` cujo log devolve `AMBIENTE argv=core --noinput`, `Ran 7` e `OK`. A rota retorna 0 e o recibo classifica `recorte`. A entrada direta também aceita um recorte explícito com motivo pre-opus, como o próprio selo confirma. Uso de um desses verdes como aprovação de pre-opus real [nao verificado]. (app/docs/PROMPTS.md:3515; bin/volta_intermediaria.sh:13–16,39–50; bin/suite.sh:250–255,402–409,985–1019,1024–1042; bin/pista_certifica.sh:86–115; bin/tests/test_suite_impacto.py:1109–1130)

4. **O recibo ganhou um juiz paralelo de escopo.** `_escopo_do_argv` relê opções e labels por conta própria. Na ausência de `AMBIENTE argv=`, `_grava_recibo` usa o argv pedido. Se houver duas linhas `AMBIENTE argv=`, usa a última. Assim, um log com `Ran` e sem prova de argv pode virar `inteira` no TSV pelo pedido original. O certificador exige uma linha única e confere `Found − podados = Ran`. O ESTADO soma pelo escopo e pelo `Ran` gravados, inclusive quando a certificação recusou a rodada. (CLAUDE.md:14–16,29–30; bin/suite.sh:269–297,317–329,865–866,994–1003; bin/pista_certifica.sh:41–45,86–111; bin/suite_impacto_estado.py:25–32,63–70,83–88)

5. **O antes/depois perde inteiras do legado, e o fixture principal encobre a mudança.** A base contava o escopo dos recibos de cinco campos. Na c4, uma linha válida `200000<TAB>vm<TAB>1<TAB>inteira<TAB>0`, com um pouso na janela, rendeu `0 inteiras / 1 pousos` no ensaio em memória. O leitor preenche a medição com `-` e retira a rodada do numerador. O fixture que preserva as asserções antigas acrescenta `16` testes e `2.0` segundos a todas as linhas que chama de legado. O caso de legado de cinco campos passa a afirmar expressamente sua exclusão. O total do TSV conta linhas físicas e a janela deduplica por `(executor, job)`. (delta.diff, hunk de `bin/suite_impacto_estado.py:13`; bin/suite_impacto_estado.py:16–32,48–70,83–88; bin/tests/test_suite_impacto.py:1255–1278,1296–1308)

6. **A coleta nova pode truncar o log com rc 0 ou travar antes do recibo.** `_rp_coleta_texto` usa NUL como delimitador, espera o produtor e só então fecha o descritor. Com `antes<NUL>depois`, o ensaio devolveu `antes` e rc 0. Com uma cauda de 1 MiB, o produtor ficou bloqueado no pipe e o ensaio atingiu o timeout externo. A função está no caminho de `espera` e `log` da pista fora do pouso certificável. Ocorrência em produção [nao verificado]. (bin/suite.sh:590–602,920–926,962–969)

**Relógio, exceções e selo.** O `fim` novo é o `date` local na gravação, após a coleta remota. O código já lê o `fim=` remoto para estimar a fila. Um job terminado antes do marco e coletado depois pode cair na janela posterior. `linha()` conserva o relógio injetável, mas o selo novo do escritor depende da hora real e o golden de IFS confere o ID com um único app, sem conferir escopo ou medição. O delta fornecido não acrescenta `try/except` nem registro em `core/juizes.py`. Falhas de abertura, lock e decodificação podem propagar ao publicador. (bin/suite.sh:315–323,721–724,994,1040; bin/suite_impacto_estado.py:35–46; bin/gerar_estado.py:323–324; bin/tests/test_suite_impacto.py:95,830–840,857–867,1066–1069; CLAUDE.md:70–72)

O placar fornecido registra cura 0, base 1 e sete mutantes com rc 1. A conferência usou o delta anexado, a cópia e ensaios em memória. A identidade Git da cópia, a ordem temporal do RED, o primeiro efeito numa volta real e os recibos de produção ficam [nao verificado]. (red_placar.txt:1–3; app/docs/PROMPTS.md:3515)

## 05/12 00:17 · sessao 22e1532fa42b · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c17 está implementada na cópia. O RELATO e o `--check` usam a mesma renderização para `lista.md` e o par da ESPINHA-E. A publicação lê a emissão privada da rodada, com o carimbo fixado na geração. Com o mesmo deploy, a lista preserva a `hora` registrada. [gerar_inventario.py:502](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/gerar_inventario.py:502) · [gerar_inventario.py:610](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/gerar_inventario.py:610) [nao verificado]

Os dois REDs falharam na base fornecida por `AssertionError`, com zero erros de execução. Um acusou `DIVERGE: lista.md` após a mudança isolada do delta. O outro reteve a publicação após a troca do carimbo. Ambos passaram na c17. [test_grade_publicada.py:1011](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1011) · [test_grade_publicada.py:1033](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1033)

**16 mutantes mortos por `AssertionError` nos testes-alvo.** [nao verificado]

- Os três do laudo retiram o tipo inteiro de `estados`, ignoram apenas `emissao.deploy` ou recontam `obras_lidas` pelo tamanho do balde, produzindo 2 sob injeção de 13. [r.md:23](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:23) [nao verificado]
- Os nove do controle anterior confiam no JSON recebido, retiram o tipo de `obras_lidas`, restauram o `groupby` por balde contíguo, mascaram após serializar, fixam o UUID privado, trocam `&&` por `;` após a raspagem, publicam a rodada privada, ignoram `grade_sha256` ou restauram a lista JSON avulsa. [r.md:14](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:14)
- Os quatro da c17 reaproveitam a lista olhando só o par, releem o deploy, recalculam a ESPINHA-E na publicação ou raspam a lista local posterior à emissão. [r.md:26](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:26) [nao verificado]

**Verificação local** — publicação **56/56**, fonte em dados **41/41**, Placar **37/37**, Inventário **4/4** e `bash -n bin/relato.sh` com **rc 0**. A Grade conferiu com **469 obras e zero recusas**. [r.md:33](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:33)

Entregues [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:1) e [msg_c17.txt](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/msg_c17.txt:1). Os seis caminhos foram classificados como mão dupla na cópia. Suíte inteira, verificador, HEAD Git e produção [nao verificado]. [r.md:45](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:45) [nao verificado]

_10531 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
