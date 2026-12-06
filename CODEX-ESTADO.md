# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 21:22** · publicado em **05/12/2026 21:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 21:22 · sessao 2e22ca23dddc · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 2 | proximo: obter os 75 PKs faltantes do c68/11 e os insumos de classificação dos 41 pares pendentes | onde: app/chamados/services/furo_sem_canal.py:105, app/docs/PROMPTS.md:3551  
leis lidas: O66-CURA-0512-1945 e GRADE-E-O66-LEI-0512-2045 item 2 (app/docs/PROMPTS.md:3550–3551), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO (app/docs/PROMPTS.md:2219, :2222).

`sonda.jsonl` referencia o trecho JSON fornecido, com `borda` na linha 1. As linhas dos dois anexos são contadas a partir de `RESUMO`.

## 1. Diferença c68 → c71

**A 9ª célula da emp. 2 na comp. 12 é `154650`.** Ela integrava o c68, ficou fora na c70 com `veredito=null` e está de volta no numerador da c71. A causa da mudança de veredito está [nao verificado]. `c68_r.md:55` · `dossie_r.md:48` · `sonda.jsonl:82`

| Célula | Colaborador | Dia | Veredito agora | Razão | Rota | `no_numerador` agora | Fonte |
|---:|---:|---|---|---|---|---|---|
| 154650 | 719 | 05/12/2026 | `cobrado` | `""` | `null` | `true` | `sonda.jsonl:82` |

- **Comp. 12.** Entradas `∅`, saídas `∅` nas três empresas. Na emp. 2, os nove PKs são `147016`, `147018`, `147020`, `147022`, `147024`, `147026`, `147028`, `148396` e `154650`. A emp. 3 tem zero nas duas fotos. Os dez PKs da emp. 4 coincidem. `c68_r.md:13–14`, `:20`, `:34–36`, `:55` · `sonda.jsonl:81–100`
- **Comp. 11.** Os totais seguem em **52 / 5 / 21** nas emps. 2 / 3 / 4. Dos 78 pares, o anexo c68 identifica três por PK nessa competência, todos presentes agora: `135376`, `133670` e `140949`. Para fechar a diferença, faltam os **75 PKs históricos restantes** (49 da emp. 2, 5 da emp. 3 e 21 da emp. 4). Entradas e saídas desse trecho [nao verificado]. `c68_r.md:30–33`, `:39`, `:53` · `sonda.jsonl:2–80`

## 2. Classes pelo aval de 20:45

O item 2 usa `esta_desligado` e exige que o dia da célula seja posterior à demissão. **A** é desligado sem batida apurável desde o início civil do dia seguinte à demissão, sem teto de competência. O dia é inexigível e entra na cura. **B** satisfaz o mesmo corte e tem ao menos uma batida apurável posterior, com encaminhamento ao DP. **C** reúne os demais casos, inclusive o próprio dia da demissão. `app/docs/PROMPTS.md:3551` · `app/colaboradores/services/desligamento.py:25` · `app/ponto/turnos.py:2908`, `:2933–2939` · `dossie_r.md:28`, `:45`

| Comp. | Empresa | A | B | C | Classe [nao verificado] | Total | Fonte |
|---|---:|---:|---:|---:|---:|---:|---|
| 11 | 2 | 15 | 0 | 2 | 35 | 52 | `sonda.jsonl:2–53` · `app/docs/PROMPTS.md:3551` · `c68_r.md:39` |
| 11 | 3 | 0 | 0 | 0 | 5 | 5 | `sonda.jsonl:54–58` |
| 11 | 4 | 0 | 20 | 0 | 1 | 21 | `sonda.jsonl:59–79`, `:101` · `app/docs/PROMPTS.md:3551` |
| 12 | 2 | 7 | 0 | 2 | 0 | 9 | `sonda.jsonl:81–89` · `app/docs/PROMPTS.md:3551` |
| 12 | 3 | 0 | 0 | 0 | 0 | 0 | `sonda.jsonl:100` |
| 12 | 4 | 0 | 10 | 0 | 0 | 10 | `sonda.jsonl:90–99`, `:102` · `app/docs/PROMPTS.md:3551` |
| **Total** | | **22** | **30** | **4** | **41** | **97** | `sonda.jsonl:2–102` |

- **A, col970.** Na 11, `126998` a `127026` de 2 em 2. Na 12, `147016` a `147028` de 2 em 2. O aval registra zero batidas depois de 18/10/2026. `sonda.jsonl:21–35`, `:83–89` · `c68_r.md:13` · `app/docs/PROMPTS.md:3551`
- **B, col510.** Todas as 20 células dele na 11 e as 10 na 12. O aval registra **237** batidas posteriores à demissão de 06/02/2026. A c70 mediu **236** apuráveis em 63 dias civis. A causa da diferença está [nao verificado]. `sonda.jsonl:60–79`, `:90–99`, `:101–102` · `app/docs/PROMPTS.md:3551` · `dossie_r.md:44`
- **C.** `135376` cai no próprio dia da demissão segundo o c68. Para `133670`, `148396` e `154650`, a razão vazia permite excluir o corte pós-demissão pelo código da cópia: todo dia posterior à demissão sai da tarefa com `fora_vinculo`. O rótulo B de `148396` no c68 descrevia o caso O317 da pergunta `65287`. `c68_r.md:20`, `:39` · `sonda.jsonl:9–10`, `:81–82` · `app/escala/services/leitor_celula.py:385–393` · `app/chamados/services/tarefa_do_dia.py:224–229`, `:725–733`
- **Demais 41 pares, todos na comp. 11.** A razão `fora_vinculo` também cobre pré-admissão e o próprio dia da demissão. Para fechar as classes faltam, por colaborador, `esta_desligado`, `data_demissao` e, quando o dia for posterior, a existência de batida apurável após o corte. A c70 publicou **15/0/37**, **0/0/5** e **0/20/1** em A/B/C para as emps. 2/3/4. A correspondência desses agregados com os 41 PKs pendentes da c71 está [nao verificado]. `sonda.jsonl:2–79` · `app/escala/services/leitor_celula.py:385–393` · `dossie_r.md:32` · `app/docs/RELATO.md:194`

## 3. TXT vigente do col510

A sonda encontrou **0 exportações vigentes** da emp. 4 nas duas competências. A exclusão das horas do col510 de um TXT vigente está [nao verificado]. Os campos de rubricas e datas vieram `null` nas duas leituras. `sonda.jsonl:101–102` · `app/folha/export.py:693–699`

| Comp. | `txt_vigente` | `exportacao_id` | `leitura_limpa` | `matricula_presente` | `rubricas_valor_cru` | `datas_falta` | Fonte |
|---|---|---|---|---|---|---|---|
| 11/2026 | `false` | `null` | `false` | `false` | `null` | `null` | `sonda.jsonl:101` |
| 12/2026 | `false` | `null` | `false` | `false` | `null` | `null` | `sonda.jsonl:102` |

## 05/12 21:12 · sessao b7c76b2ed1d8 · UI-RESCISAO · construtor · origem=Code

Mutante combinado c1z5 instalado, com as assinaturas preservadas. O relatório ficou fora do índice, em [bin/r.md](/home/ronald/wt-codex-ui-rescisao-210800/bin/r.md:1).

- **m1** ignora `hoje` e usa a consulta antiga do turno vivo. A asserção deve receber duas marcas onde espera uma. O teste do dia injetado usa uma data que coincide com o recálculo, por isso falta um caso com datas divergentes. [turnos.py:2218](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/turnos.py:2218) · [r.md:7](/home/ronald/wt-codex-ui-rescisao-210800/bin/r.md:7) [nao verificado]
- **m2** agrupa o cru pela data civil. A saída das 07h deve aparecer em 25/10, onde o teste espera que ela pertença a 24/10. [turnos.py:3020](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/turnos.py:3020) · [teste:102](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:102) [nao verificado]
- **m3** ignora `batidas_exibicao`. Isolado, deve fazer a marca retratada sumir da exibição. No combinado, m2 mascara essa falha. [turnos.py:3044](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/turnos.py:3044) · [r.md:19](/home/ronald/wt-codex-ui-rescisao-210800/bin/r.md:19)

Sintaxe, assinaturas e censo AST conferidos em memória. RED Django [nao verificado]. [r.md:24](/home/ronald/wt-codex-ui-rescisao-210800/bin/r.md:24)

## 05/12 21:09 · sessao 1ebcb872b596 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 51 | proximo: c25 corrigir o vigia e destravar o RED 36424 | onde: app/chamados/management/commands/reconciliar_chamados.py:48  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:239`), JUIZ-FECHADA e inventário (`bin/codex_pergunta.sh:283`, `bin/codex_pergunta.sh:293`), E4B-CONTRATO-UNICO-0512-1930 (`app/docs/PROMPTS.md:3549`), O168/FIO-DUP (`app/docs/JUIZES.md:118`), estampa só como chave de memo (`app/docs/PROMPTS.md:3062`) e cron de varredura como vigia (`.claude/skills/crons-e-tabuleiro/SKILL.md:11`).

O anexo fecha em **27 erros e 24 falhas**, sem casos sobrando. Os 15 erros de UTC caem no mesmo carimbo do vigia. Os sete erros de `test_supra_juiz_executor` pertencem ao grupo `turno_encerrado`. O recibo informa 15.454 testes. A reprodução da suíte e qualquer efeito em produção ficam **[nao verificado]**. `app/chamados/management/commands/reconciliar_chamados.py:131`, `app/ponto/tests/test_supra_juiz_executor.py:63`.

**Git.** `git log --oneline d7b42e7ce..1992f7a41` retorna um commit, `1992f7a41 E4B: recompoe a obra sobre a main d7b42e7ce (base velha derrubava o RED no selo de host)`. O diff tem 55 arquivos, +3.742/−420 linhas. Consultei só os objetos desses hashes no repositório local e conferi os 4.897 blobs rastreados do HEAD contra os bytes da cópia, sem divergências. `git log` e `git diff --shortstat d7b42e7ce..1992f7a41`.

## Erros

| Grupo | Linha que derruba e atribuição | Cura na origem para c25 |
|---|---|---|
| **15 `timezone.utc`** | **Defeito da obra.** A base usava `datetime.timezone` no carimbo. A obra importou `django.utils.timezone` com o mesmo nome dentro de `handle`, para chamar `.now()`. O import local sombreia o da biblioteca padrão e derruba o carimbo. O pin Django é idêntico na base. `d7b42e7ce:app/chamados/management/commands/reconciliar_chamados.py:31` e `:117`, `app/chamados/management/commands/reconciliar_chamados.py:48`, `:78` e `:131`, `app/requirements.txt:13`. | Em `app/chamados/management/commands/reconciliar_chamados.py:48`, dê um alias ao timezone Django para `.now()` e deixe o carimbo usar `datetime.timezone.utc`. |
| **8 `turno_encerrado`** | **Migração incompleta de testes da obra.** A base expunha `pode_executar_csf(ch)`. O HEAD exige célula, instante e janelas e aceita `motivo_dia_encerrado`. Os dois arquivos de teste foram editados no diff e passaram um kwarg que a assinatura rejeita. Chamadores de produção já usam o contrato novo. `d7b42e7ce:app/ponto/supra_juiz.py:579`, `app/ponto/supra_juiz.py:622` e `:723`, `app/ponto/tests/test_supra_juiz_executor.py:63`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339`, `app/ponto/management/commands/supra_juiz.py:218`. | Migre os dois testes para `motivo_dia_encerrado=lambda d: None`, que representa dia encerrado. `app/ponto/tests/test_supra_juiz_executor.py:63`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339`, `app/ponto/supra_juiz.py:622`. |
| **1 `ImportError`** | **Dublê incompatível com a obra.** `perguntas_que_seguram_csf` existe nos dois hashes. O cartório passou a importá-la, e o dublê inalterado de `ponto.supra_juiz` só fornece `classificar_dia`. `d7b42e7ce:app/ponto/supra_juiz.py:561`, `d7b42e7ce:app/ponto/services/cartorio.py:990`, `app/ponto/supra_juiz.py:701`, `app/ponto/services/cartorio.py:985`, `app/chamados/tests/test_e4b_c4_tranca_memoria.py:134`. | Complete o dublê e preserve o `RuntimeError` deliberado e a asserção de restauração do colaborador. `app/chamados/tests/test_e4b_c4_tranca_memoria.py:134`, `:138` e `:148`. |
| **1 `SimpleNamespace` sem `colaborador_id`** | **Dublê incompatível com a obra.** A base entregava o fecho diretamente. O cartório passou a ler a conversa em lote antes do fecho, e essa leitura exige `colaborador_id` no dublê inalterado do teste de ordenação. `d7b42e7ce:app/ponto/services/cartorio.py:1035`, `app/ponto/services/cartorio.py:1027`, `app/ponto/supra_juiz.py:713`, `app/chamados/tests/test_o261e_f1_codex_v5.py:170`. | No teste de ordenação, isole a consulta da conversa com retorno `[]` e exija as duas datas na segunda passada, na ordem esperada. `app/chamados/tests/test_o261e_f1_codex_v5.py:179` e `:184`. |
| **2 `IndexError`, C12** | **Selo de forma desatualizado pela obra.** O verificador compara o texto literal e indexa uma lista vazia. S17 é o primeiro, pois a chamada ganhou `agora=`. Também perderam a identidade S33/S34/S35/S37/S38/S42/S44, por kwargs ou delegação. O censo estático da base localizou 55/55 sítios na porta, com zero violações. `app/chamados/tests/e4b_c12_verificar.py:84` e `:151`, `app/chamados/tests/e4b_c12_sitios.json:132`, `:263`, `:337` e `:353`, `app/chamados/services/silencio_ausencia.py:105`, `app/ponto/services/cartorio.py:1197`. | Atualize `e4b_c12_sitios.json`, `e4b_c12_verificar.py` e `e4b_c12_ast.py` em `app/chamados/tests/`, preservando IDs, base congelada e mutantes. Resolva também S36 pela entrada pública `retratar` e as cinco âncoras de `_gravar_estado` deslocadas. `app/chamados/tests/e4b_c12_ast.py:14`, `:24` e `:247`, `app/ponto/services/cartorio.py:1200`. |

## Falhas

| Grupo | Linha que derruba e atribuição | Cura na origem para c25 |
|---|---|---|
| **9 cerca de retratação** | **Defeito da obra.** O `continue` novo em `reconciliar_fantasmas` pula o caminho cercado do caso retido pelo BUG 31. O caso funcional encontra zero trilhas onde espera uma. O controle e sete mutantes repetem o mesmo desvio. O arquivo de teste é idêntico na base. `app/ponto/management/commands/reconciliar_fantasmas.py:276` e `:285`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:270`, `:408`, `:594` e `:624`. | Em `reconciliar_fantasmas.py`, mantenha a retenção do chamado e encaminhe o caso retido ao resolver já cercado, que registra a recusa e devolve o motivo usado pelo contador. `app/ponto/management/commands/reconciliar_fantasmas.py:292`, `app/chamados/services/disputa_emissao.py:2020`. |
| **4 `PRESERVA_fio_dup`** | **Defeito da obra.** O helper novo intercepta C8/C9 antes da porta que a base chamava diretamente. Somem as tentativas e a trilha do pai de disputa, e a ausência que deveria fechar fica viva. Os quatro testes são idênticos na base. `d7b42e7ce:app/ponto/services/cartorio.py:1707` e `:1722`, `app/ponto/services/cartorio.py:1193`, `:1752` e `:1769`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:472`, `:486`, `:519` e `:544`. | Em `app/ponto/services/cartorio.py:1752` e `:1769`, devolva C8/C9 à porta `transicionar_com_pauta(..., ato=...reconciliar)`. O gate O168 do pai registra a recusa, e o CSF conserva sua própria guarda. `app/chamados/models.py:727`, `app/ponto/supra_juiz.py:630`. |
| **5 outbox 36424** | **Pré-condição da fixture nova da obra, exposta por comparação herdada.** Quatro casos param em `_premissa_viva=False` e um em `turno_do_chamado_aberto=None`, todos antes do consumo. A fixture serializa a entrada recém-criada em hora local. A comparação, idêntica na base, corta o offset e compara a hora de parede com a entrada relida. Isso explica a divergência local/UTC sob a configuração de CI. Os valores efetivamente retornados no job ficam **[nao verificado]**. `app/ponto/tests/test_o_outbox_celula.py:808`, `:851`, `:861`, `:907`, `:956` e `:985`, `app/chamados/reconciliador.py:146` e `:287`, `app/config/settings/base.py:94`, `app/config/settings/ci.py:8`. | Em `app/ponto/tests/test_o_outbox_celula.py:851`, serialize a entrada relida do banco, mantendo o turno aberto e a premissa viva. Em seguida, prove a baixa real, a trilha única e o reprocessamento pelas asserções já escritas. `app/ponto/tests/test_o_outbox_celula.py:915`, `:926` e `:964`. |
| **2 fechos D2** | **Selo de forma desatualizado pela obra.** A base contou seis chamadas e esperava seis. O HEAD espera cinco caminhos e encontra só duas chamadas literais, pois quatro sítios passaram pelo helper e o antigo `_rec` passou ao CSF. O mutante recebe `2 != 5` antes de chegar à asserção que deveria mordê-lo. `d7b42e7ce:app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:459`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:425`, `:460`, `:473` e `:495`, `app/ponto/services/cartorio.py:1193` e `:1208`. | Em `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:425`, reconheça os cinco caminhos na forma final do cartório. Preserve a rejeição local exclusiva de `_fech` e `_porm` e exija que ambos os mutantes sejam executados. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:420`, `:463`, `:470` e `:483`. |
| **2 diagrama e mapa** | **Gerados desatualizados pela obra.** Recompus o MMD em memória. O da base bate integralmente. O HEAD sobe de sete para nove chamadores da S128, com cartório e lastro. O MAPA conserva a pergunta da base, alterada no registro do HEAD. A paridade integral do MAPA na base fica **[nao verificado]**. Caem a igualdade inicial e a igualdade depois de restaurar o mutante. `app/docs/ARQUITETURA.mmd:191`, `:197`, `app/ponto/services/cartorio.py:1200`, `app/ponto/services/lastro.py:414`, `app/docs/MAPA.md:185`, `app/core/juizes.py:316`, `app/core/tests/test_selo_diagrama_do_codigo.py:46` e `:98`. | Regere `app/docs/ARQUITETURA.mmd` e `app/docs/MAPA.md` na cópia isolada da c25 com `manage.py gerar_diagrama`, depois de estabilizar código e selos. O atalho de host aponta para `saas_core`. `app/core/management/commands/gerar_diagrama.py:911` e `:931`, `bin/gerar_diagrama.py:15`. |
| **1 estampa** | **Selo arquitetural violado pela obra.** O teste inalterado exige que só `chamados/juizes.py` chame a estampa bruta. O HEAD acrescenta um leitor em `supra_juiz.py`, que usa a estampa como chave do memo. `app/chamados/tests/test_estampa_nao_decide.py:151`, `app/chamados/juizes.py:1225`, `app/ponto/supra_juiz.py:717`. | Encapsule a seleção do memo em `app/chamados/juizes.py:1225` e consuma-a de `app/ponto/supra_juiz.py:709` após a trava. Mantenha o selo de exclusividade e cubra a função que seleciona o memo. `app/chamados/tests/test_estampa_nao_decide.py:35` e `:83`. |
| **1 Ruff** | **Selo de higiene que detecta código novo defeituoso.** `F401/F811` vêm do mesmo sombreamento do UTC. `B023` vem do callback novo que captura `ch` do laço. Os três diagnósticos apontam para o comando alterado. `app/core/tests/test_contract_esmeril.py:22`, `app/chamados/management/commands/reconciliar_chamados.py:31`, `:48` e `:90`. | No mesmo patch do UTC, vincule `ch.colaborador_id` ao criar o callback. A correção fica no comando. `app/chamados/management/commands/reconciliar_chamados.py:80` e `:90`. |

**Escopo das curas.** Todos os alvos propostos ficam em `app/`. Nenhum toca a pétrea, a lista fechada, `crons.py` ou um pacote `models/`. O gerador lê `crons.py` como entrada. A volta dispensa `try/except` novo. `CLAUDE.md:239`, `bin/codex_pergunta.sh:283` e `:293`, `app/core/management/commands/gerar_diagrama.py:161` e `:931`.

## Uma volta c25

1. **Primeiro, liberar os testes que param antes da regra.** Corrigir UTC/Ruff juntos, migrar o kwarg e os dois dublês, e acertar a fixture 36424. Rodar a classe 36424 assim que a pré-condição passar. A baixa da pergunta ancorada ainda está **[nao verificado]**. O trajeto estático mostra por que ela é a próxima prova: `cobranca_indevida` ainda conta como acusação no C6, e S128 tenta fechar o chamado antes de resolver as perguntas. Se a recusa aparecer, cure no ato cercado de `app/chamados/reconciliador.py`, usando a lavra aprovada pelo CSF para a pergunta ancorada sem resposta e preservando a guarda geral. `app/escala/models.py:1780`, `app/chamados/juizes.py:1618`, `app/chamados/models.py:446`, `app/chamados/reconciliador.py:595`, `:609`, `:619` e `:1683`, `app/ponto/tests/test_o_outbox_celula.py:964`.
2. **Depois, corrigir o comportamento.** Resolver cerca, C8/C9 e encapsulamento da estampa. Ajustar C12 e D2 sobre a forma final dos fechos, e regenerar os dois documentos por último. `app/ponto/management/commands/reconciliar_fantasmas.py:278`, `app/ponto/services/cartorio.py:1752` e `:1769`, `app/ponto/supra_juiz.py:717`, `app/chamados/tests/e4b_c12_verificar.py:84`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:458`, `app/core/management/commands/gerar_diagrama.py:931`.
3. **Provar no recorte focado e repetir `--only "chamados core escala ponto"` na mesma imagem.** O focado deve rodar os mutantes C12/D2 e os controles de preservação. Os testes do diagrama escrevem temporariamente nos gerados, então essa prova pertence à cópia isolada da c25. Zero erros e zero falhas no recorte ficam **[nao verificado]** até a execução. `bin/suite.sh:25`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:470`, `app/core/tests/test_selo_diagrama_do_codigo.py:49` e `:85`.

**Labels do RED focado**

- **Vigia e esmeril** — `chamados.tests.test_selo_universo_reconciliador.UniversoDoCronTest.test_MORDE_carimbo_utc_do_instante_da_emissao` e `core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero`. `app/chamados/tests/test_selo_universo_reconciliador.py:101`, `app/core/tests/test_contract_esmeril.py:22`.
- **Contrato CSF e dublês** — `ponto.tests.test_supra_juiz_executor.ExecutorCsfTest`, `chamados.tests.test_o168_pai_com_conversa_no_gate.PaiComConversaNoGateTest.test_RED_dia_trancado_CSF_e_retratacao_dao_a_MESMA_resposta`, `chamados.tests.test_e4b_c4_tranca_memoria.TrancaMemoriaTest.test_RED_julgamento_publica_e_restaura_colaborador_tambem_no_erro` e `chamados.tests.test_o261e_f1_codex_v5.V5Achado5SegundaPassadaEmOrdemTest`. `app/ponto/tests/test_supra_juiz_executor.py:51`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:317`, `app/chamados/tests/test_e4b_c4_tranca_memoria.py:124`, `app/chamados/tests/test_o261e_f1_codex_v5.py:164`.
- **Comportamento** — `ponto.tests.test_o_outbox_celula.CobrancaIndevida36424Test`, `chamados.tests.test_e4c_b2_cerca_retratar.CercaRetratarTest.test_r_retencao_nao_contorna`, `chamados.tests.test_e4c_b2_cerca_retratar.CercaMordeTest`, `ponto.tests.test_fechar3_troca_escala_gate.TrocaDeEscalaNaoPrendeOChamadoTest` e `ponto.tests.test_e4b_c12_conversa.ConversaEmCobrancaTest`. `app/ponto/tests/test_o_outbox_celula.py:808`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:408` e `:562`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:463`, `app/ponto/tests/test_e4b_c12_conversa.py:149` e `:215`.
- **Selos** — `chamados.tests.test_e4b_c12_selo.SeloEscritorUnicoTest`, `chamados.tests.test_e4b_c12_base_sitio_mudou.BaseDaIdentidadeATodoSitioTest`, `ponto.tests.test_dst_l2_jz1_rejeita_justificativa.SeloD2FechosNomeadosTest`, `chamados.tests.test_estampa_nao_decide` e `core.tests.test_selo_diagrama_do_codigo.DiagramaSaiDoCodigoTest`. `app/chamados/tests/test_e4b_c12_selo.py:21`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:414`, `app/chamados/tests/test_estampa_nao_decide.py:121`, `app/core/tests/test_selo_diagrama_do_codigo.py:42`.

## 05/12 21:08 · sessao 5ed03196efe8 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 2 | proximo: nomear a celula faltante da comp 12 emp 2 e provar a relavra de 147016 pelo O66 | onde: app/chamados/services/furo_sem_canal.py:105, app/ponto/services/cartorio.py:1506
leis lidas: O66-CURA-0512-1945 e GRADE-E-O66-LEI-0512-2045 item 2 (app/docs/PROMPTS.md:3550 e :3551), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO (app/docs/PROMPTS.md:2219 e :2222), L-002, L-020, L-021, L-061, L-085, L-090, L-092, L-099, L-113, L-117, L-121 e L-124 (app/docs/LEIS.md:60, :71, :72, :95, :117, :123, :125, :122, :155, :138, :142 e :145), PARADA e LEI-SO-QUANDO-NOVA-2611 (CLAUDE.md:170 e :180), DINHEIRO itens 1 e 2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20 e :30).

## 1. Mapa

- **Emissão já consulta o juiz.** O cartório lê `esta_desligado(c)` nos portões de furo e furo parcial, depois da classificação. **O julgamento normal ainda carece desse insumo.** Com geradora vigente, o carregador devolve os insumos de vínculo sem aplicar a demissão. Se havia trabalho previsto, o turno encerrou e faltou batida, `classificar_dia` pode devolver `FURO_SEM_COBRANCA`, que a lavra traduz em `furo`. `app/escala/alimentacao.py:281` · `app/ponto/supra_juiz.py:194, :206, :326, :380` · `app/ponto/services/cartorio.py:1506, :1803, :1869, :1912` · `app/escala/models.py:1622`
- **Travessia do beco.** O cartório monta a grade de julgamento com batidas apuráveis e grava o veredito. O O66 seleciona a célula pelo veredito gravado. Na outra ponta, `grade_da_celula` põe o dia posterior à demissão em `fora_vinculo`, e a tarefa sai sem instâncias. A carga ainda consulta a ação DP de retenção. Se a porta publicada ficar sem `rota`, a célula entra no numerador. `app/ponto/services/cartorio.py:1201, :1934` · `app/escala/services/leitor_celula.py:385` · `app/chamados/services/tarefa_do_dia.py:224, :779, :879` · `app/chamados/services/furo_sem_canal.py:82, :96, :105`
- **Uso estático.** `classificar_dia` tem **4 chamadas diretas de produção**: cartório normal, ramo `nunca_bateu`, emissor retroativo e placar do comando `supra_juiz`. O emissor retroativo usa o código para abrir chamado. O comando `supra_juiz` usa a classificação para o placar e a lavra para decidir a retratação. `_julgar_colab_corpo` tem **3 chamadas diretas**, todas em `julgar_colab`: passada inicial, segunda passada forçada dos reconciliados e releitura pós-emissão por impressão. O lote e o avulso convergem em `julgar_colab`. O cron do lote está declarado às 06:27, por empresa. Volume real de chamadas [nao verificado]. `app/ponto/services/cartorio.py:1017, :1050, :1108, :1301, :1506, :2117` · `app/ponto/management/commands/emitir_furo_retroativo.py:101, :154` · `app/ponto/management/commands/supra_juiz.py:223, :246` · `app/ponto/management/commands/processar_cartorio.py:65` · `app/ponto/signals.py:97` · `app/config/crons.py:616`

## 2. Censo de escrita, leitura e impressão

| Sitio | Caminho |
|---|---|
| **Escritor do veredito** | `CelulaDia.lavrar_veredito` delega à porta. O cartório normal deriva `furo` pelos códigos ou promove a `cobrado` quando há fio vivo que ainda protesta. As três passadas usam a mesma lavra. O administrativo chama a porta com `via='admin'`, que prevalece. `nunca_bateu` tem entrada própria na mesma porta. O completador de status reapresenta a palavra vigente. A limpeza de futura regenerada pode anular o julgamento automático pela porta. `app/escala/models.py:1832` · `app/ponto/services/cartorio.py:954, :1324, :1545, :1912` · `app/ponto/services/veredito_celula.py:527` · `app/ponto/portas/celula.py:1024, :1144, :1178, :1219` |
| **Quem relavra** | Lote e avulso chegam ao mesmo corpo. Sinais de batida, ausência e justificativa acionam o avulso. Vigia de hora, toque manual e relavras dirigidas reutilizam a entrada existente. O `supra_juiz` e o emissor retroativo escrevem no fio pelos caminhos próprios. `app/ponto/management/commands/processar_cartorio.py:59` · `app/ponto/services/cartorio.py:2117` · `app/ponto/signals.py:105, :158, :170, :188` · `app/ponto/services/vigia_de_hora.py:183` · `app/chamados/services/cobrar_dia.py:41` · `app/ponto/services/furos_sem_cobranca.py:128` · `app/ponto/management/commands/supra_juiz.py:246, :257` · `app/ponto/management/commands/emitir_furo_retroativo.py:151` |
| **Quem lê a lavra** | O66 lê o par literal `furo`/`cobrado`. Furos sem cobrança, vetados, defesa da régua e diagnóstico cadastral consultam `furo`. Fábrica, gates e reconciliador do fio, vigia do fio e folha leem o conjunto `VEREDITOS_ACUSAM`, que contém ambos. O comando `supra_juiz` lê veredito e protestos. A grade transporta o gravado, a decisão do dia o expõe, e o relatório de furos lê o status lavrado e a ata. `app/chamados/services/furo_sem_canal.py:41, :82` · `app/ponto/services/furos_sem_cobranca.py:61` · `app/ponto/services/furos_vetados.py:64` · `app/escala/regua_defesa.py:691` · `app/escala/services/cadastro_realidade.py:684` · `app/escala/models.py:1780` · `app/chamados/services/fabrica_da_celula.py:120` · `app/chamados/juizes.py:1618` · `app/chamados/reconciliador.py:1170` · `app/chamados/services/vigia_fio.py:365` · `app/folha/export.py:1426` · `app/folha/portas_retencao.py:77` · `app/ponto/management/commands/supra_juiz.py:164` · `app/escala/services/leitor_celula.py:424` · `app/ponto/services/veredito_celula.py:87` · `app/relatorios/furos.py:129` |
| **Quem lê antes do save** | Premissa e ressuscitação leem a projeção do ato via `celula_deste_julgamento`. O cartório calcula essa projeção com a mesma função da lavra. A fábrica roda após o julgamento dos dias do ato. `app/chamados/juizes.py:471` · `app/ponto/services/cartorio.py:1058, :1550` |
| **Quem imprime e quem pula** | Os ramos normal e `nunca_bateu` chamam `impressao_insumos`; `carimbar` persiste `impressao` e `julgada_em`. O hash reúne batidas da janela curta, cobertura, chamados, DNA e os insumos condicionais de veto, teto, versão, turno em curso, fio, parcial, isenção e adesão. Ambos pulam com carimbo, veredito e impressão iguais quando `forcar=False`. No normal, um veredito anterior `nunca_bateu` força a passagem pela fila. O completador usa a igualdade para completar apenas status. `app/ponto/services/cartorio.py:491, :511, :519, :529, :544, :552, :557, :570, :1288, :1295, :1392, :1433, :1444` · `app/ponto/portas/celula.py:1235` |

## 3. Leis herdadas

- **Desligamento.** A LEI-DESLIGADO-NAO-TRAVA tira o desligado da retenção por célula e encaminha os dias sem decisão ao informativo da rescisão. DESLIGAR-LIQUIDA-TUDO rege a cascata do desligamento. A porta atual grava situação e demissão, fecha vínculos elegíveis e trata o fio. A guarda de vigência preserva vínculo cujo início é posterior ao fim pedido, com recusa de cadastro. O item 2 resolve a exigibilidade mesmo quando sobra geradora vigente. `app/docs/BACKLOG.md:732, :733, :1495` · `app/folha/export.py:1330, :1339` · `app/colaboradores/services/desligamento.py:148, :167, :207` · `app/colaboradores/services/vinculo.py:858` · `app/docs/PROMPTS.md:3551`
- **Célula soberana e escritor único.** Dia e marcos são dado com DNA irretroativo. Reescrita por cadastro tem porta própria e trilha em `regenerada_em`, `regeneracoes` e `dna_anterior`. A relavra O66 usa a projeção de julgamento da mesma célula, preservando esses campos. L-002/L-061 mandam os consumidores lerem a lavra, e L-121/L-124 dão o caminho para reconstrução dirigida em competência aberta. `app/docs/LEIS.md:60, :71, :95, :142, :145` · `app/ponto/portas/celula.py:263, :308` · `app/ponto/services/cartorio.py:971`
- **Batidas e competência.** `batidas_apuraveis` inclui as pendentes de DP e exclui as retratadas. A `GUARDA_COMPETENCIA` tem a linha 09/2026 e protege o gravado mensal quando há entrega. Para a célula, K9 consulta TXT vigente ou holerite publicado do colaborador. A O66 tem veto expresso ao gravado de exportada, inclusive fora da guarda mensal. O lote genérico do cartório seleciona todo o passado do colaborador, por isso a relavra dirigida precisa aplicar o recorte de competência na entrada. `app/ponto/turnos.py:2908, :2933` · `app/ponto/services/fechamento.py:38, :700` · `app/folha/export.py:702, :723` · `app/docs/LEIS.md:156` · `app/docs/PROMPTS.md:3550` · `app/ponto/management/commands/processar_cartorio.py:49, :61`

## 4. Contrato de entrada e escala

A unidade é **uma célula por colaborador e dia**, identificada pelo PK. A classe A exige `esta_desligado(colab)`, `data_demissao` preenchida, `celula.data > data_demissao` e zero `batidas_apuraveis` **desde a meia-noite civil local do dia seguinte, inclusive, sem teto de competência**. A data civil corta a consulta de existência. O dia-turno continua sendo a unidade da apuração. **B** satisfaz as mesmas condições cadastrais e tem ao menos uma batida apurável posterior, com linha para o DP. **C** reúne os demais casos e fica fora da cura. Universo de aplicação: empresas 2/3/4, competências 11/12 de 2026 pela janela de cada empresa, competência sem exportação vigente e célula elegível pela guarda K9. `app/colaboradores/services/desligamento.py:25` · `app/ponto/turnos.py:2908, :2933` · `app/docs/LEIS.md:117, :123` · `app/ponto/janelas.py:65` · `app/folha/export.py:661, :702` · `app/docs/PROMPTS.md:3550, :3551`

| Comp. | Emp. 2 A/B/C | Emp. 3 A/B/C | Emp. 4 A/B/C | Sombra c70 / base c68 |
|---|---:|---:|---:|---|
| 11 | 15/0/37 | 0/0/5 | 0/20/1 | **78/78**. Anexo raspado `JSON:43–49` · `app/docs/RELATO.md:189` |
| 12 | 7/0/1 | 0/0/0 | 0/10/0 | **18/19**. Anexo raspado `JSON:100–103` · `app/docs/RELATO.md:189` |

São **22 células A identificadas**. Mantidos os demais resultados da mesma foto, retirar A deixa **63** na comp. 11 e **11** nas 18 observadas da comp. 12. O zero nas seis combinações segue como aceite geral do aval. O efeito da cura A no contador real e a elegibilidade de cada célula no momento do apply ficam [nao verificado]. Anexo raspado `JSON:43–49, :100–103` · `app/chamados/services/furo_sem_canal.py:105` · `app/docs/PROMPTS.md:3550, :3551` · `app/folha/export.py:702`

**Encaixe técnico.** Ler a condição uma vez por colaborador na rodada, aplicá-la por célula elegível do ramo normal e usá-la antes da comparação de impressão. O mesmo insumo precisa chegar ao portão do furo sem batida e à promoção a `cobrado`. O hash precisa acusar também a retirada da condição A, inclusive quando a batida está fora da janela curta do dia. Preservar os demais protestos, a decisão humana e os outros chamadores do classificador. Para o passivo, usar a porta existente com recorte explícito e preservar o contexto de turno da lista julgada. `app/ponto/services/cartorio.py:977, :1392, :1433, :1444, :1506, :1545` · `app/ponto/supra_juiz.py:326, :346` · `app/ponto/portas/celula.py:1024` · `app/docs/PROMPTS.md:3550, :3551`

## 5. Matriz de transições

| RED | Antes → aceite |
|---|---|
| **RED-147016-A** | Col970, emp. 2, dia 21/11/2026, comp. 12. A sombra mostrou `furo`, classe A, `no_denominador=true`, `no_numerador=true`. Após relavra, o dia é inexigível. Na célula com apenas `FURO_SEM_COBRANCA` e sem fio, a derivação existente dá `concorde`, e ambos os indicadores devem dar `false`. Pós-cura [nao verificado]. Anexo raspado `JSON:82–88, :104–110` · `app/docs/RELATO.md:189` · `app/escala/models.py:1635` · `app/chamados/services/furo_sem_canal.py:82, :105` |
| **RED-510-B-COBRADO** | Uma célula do col510 montada com `cobrado` e fio que protesta deve continuar `cobrado`, com encaminhamento ao DP e zero efeito da cura A. O anexo mediu 236 batidas apuráveis em 63 dias civis, com 20/10 células B nas comps. 11/12. O aval registra 237. A causa da diferença e o veredito literal de cada PK B ficam [nao verificado]. A prévia raspada tem zero linhas e horas exportáveis para 510 nas duas comps. TXT vigente em produção [nao verificado]. Anexo raspado `JSON:59–60, :114–115` · `app/docs/PROMPTS.md:3551` · `app/ponto/services/cartorio.py:1545` · `app/ponto/services/fechamento.py:550` · `app/folha/export.py:54, :974` |
| **RED-DIA-DA-DEMISSÃO** | Com `celula.data == data_demissao`, a O66 conserva a decisão da base, com ou sem batida no próprio dia. A nova condição só vale a partir do dia seguinte. `app/docs/PROMPTS.md:3551` · `app/ponto/supra_juiz.py:206` |
| **RED-A-VIRA-B** | Relavrar uma A já carimbada após entrar a primeira batida apurável posterior, inclusive fora de `dia±1`. A impressão deve divergir sem `forcar`, e o dia volta à regra ordinária, com destino DP. Provar também B→A ao retratar a última batida posterior, se o colaborador seguir no ramo normal. O sinal de batida revisita os dias associados e suas vésperas. A revisita de uma célula mais antiga precisa ser provada no lote ou na relavra dirigida. `app/ponto/services/cartorio.py:1242, :1392, :1433, :1444` · `app/ponto/signals.py:120, :158` · `app/ponto/management/commands/processar_cartorio.py:61` · `app/ponto/turnos.py:2933` · `app/docs/PROMPTS.md:3551` |
| **RED-09-FOTO** | Diante de uma candidata A na 09/2026 entregue, preservar a foto da célula, a impressão e o gravado financeiro. Provar hash antes/depois. Resultado da prova [nao verificado]. `app/docs/PROMPTS.md:3550` · `app/ponto/services/fechamento.py:38` · `app/folha/export.py:702` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20` |
| **RED-154650-NULO** | Na c70, `veredito=null`, classe `null`, `no_denominador=false`, `no_numerador=false`. Preservar esse controle fora do censo. O c68 registrava `cobrado`. A causa da diferença entre as fotos está [nao verificado]. Anexo raspado `JSON:111` · `app/docs/RELATO.md:169` · `app/chamados/services/furo_sem_canal.py:41, :82, :105` |

## 6. Padrão

**`projecao reconstruivel / CQRS`**, com **`Single Writer Principle`**. A cura muda o insumo da projeção de julgamento e reconstrói a lavra pela porta existente. O contador lê o resultado persistido. `app/docs/PLANO-PADROES.md:57` · `app/docs/GLOSSARIO.md:12` · `app/docs/LEIS.md:142` · `app/ponto/services/cartorio.py:1550, :1912` · `app/chamados/services/furo_sem_canal.py:82`

## 7. Arquivos tocados × obras em voo

- **`app/ponto/services/cartorio.py` e `app/ponto/supra_juiz.py` são os sítios propostos.** A interseção com a **E4B-SCA-25-COBRANCA-INDEVIDA** está documentada nos dois arquivos. A E4B mexe em chamadas a `classificar_dia`, no insumo `cobrancas_vivas` e no caminho da lavra de cobrança indevida. A O66 mexe na entrada normal do mesmo classificador, na impressão e no candidato a `cobrado`. É conflito de arquivo e de contrato de julgamento. A leitura pode seguir, e a construção deve ser serializada com a E4B pela regra de arquivo em comum. `app/ponto/services/cartorio.py:1433, :1506, :1545` · `app/ponto/supra_juiz.py:326` · `app/docs/RELATO.md:33, :96, :139, :143, :166, :207` · `app/docs/PROMPTS.md:3549` · `.claude/skills/raias-e-pouso/SKILL.md:36`
- **Outras interseções documentadas.** [nome]-NA-IMPRESSAO tem sítio previsto no mesmo hash de julgamento. O RELATO também registra `cartorio.py` em comum com RAZAO-DA-SOBRA e anota o pouso da c33. O Git local devolveu `not a git repository`. Confirmação do hash por `HEAD`, histórico recente, conflito textual de merge e conjunto completo de diffs em voo [nao verificado]. `app/docs/BACKLOG.md:2814` · `app/docs/RELATO.md:133, :1577, :19551`

## 8. A célula faltante da comp. 12, emp. 2

A c70 fecha **8 = 7 A + 0 B + 1 C** com `fecha=true`, pois compara as classes com o numerador **da própria rodada**. O canônico deu 18, com zero fora das empresas do recorte. A divergência está entre o **9 do c68** e o **8 do c70**, sem evidência de descarte posterior na classificação A/B/C. Para sair, o PK deixa de satisfazer a seleção `furo`/`cobrado` na janela da empresa ativa, ou ganha `rota` e cai no filtro da linha 105. `nao_sei` é contado à parte. PK, classe e critério que de fato mudou [nao verificado]. Anexo raspado `JSON:100–103` · `app/docs/RELATO.md:189` · `app/chamados/services/furo_sem_canal.py:64, :82, :96, :105`

Na próxima sonda, capturar **todos os PKs do numerador** por empresa e competência pela porta real e fazer a diferença com a lista completa do c68. Para o PK que sair, emitir `celula`, `colaborador`, `dia`, `veredito`, janela, `no_denominador`, `rota`, `razao` e `no_numerador` em cada foto disponível. O retorno público trunca a amostra a 20. Com apenas o total antigo, a sonda atual pode nomear o estado de um candidato conhecido, e a identidade histórica da nona célula segue [nao verificado]. `app/chamados/services/furo_sem_canal.py:82, :96, :105, :120` · `app/chamados/services/tarefa_do_dia.py:224, :879`

## 9. Perguntas de lei

**0 = abre no quesito lei.** A pergunta anterior, demissão ou vigência da geradora, foi respondida pelo item 2. Na triagem registrada, L-002/L-061 **nao responde porque** fixa a autoridade que o consumidor lê, L-020 **nao responde porque** rege a reescrita do DNA, L-021 **nao responde porque** rege a validade da vigência e L-099 **nao responde porque** atribui o dono do erro. O corte de 20:45 resolve a precedência para a O66: demissão lida pelo juiz, A inexigível, B no DP. A identidade da célula faltante é evidência pendente. A forma da impressão e o encaixe da relavra são definições técnicas. `app/docs/RELATO.md:3, :177` · `app/docs/LEIS.md:60, :71, :72, :95, :122` · `app/docs/PROMPTS.md:3551` · `CLAUDE.md:174, :180`

## 10. Reversão

Antes do apply em competência não exportada, guardar por **PK da célula, colaborador, empresa, data e competência** a foto dos 13 campos de `CAMPOS_DO_JULGAMENTO`, preservando `null` e os JSONs integrais. `app/ponto/portas/celula.py:1162` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20`

- **Lavra:** `veredito`, `veredito_via`, `veredito_em`, `protestos`, `ata`, `status_dia`, `status_rotulo`. A `ata` inclui a chave `precedencia` quando o avulso a carimba. `app/ponto/portas/celula.py:1144, :1166, :1259` · `app/ponto/services/cartorio.py:2125`
- **Carimbo de insumos:** `julgada_em`, `impressao`, `ausencia_id` como valor da FK `ausencia`, `tem_entrada`, `tem_saida`, `insumos_em`. A impressão anterior integra a reversão do estado de fila. `app/ponto/portas/celula.py:1166, :1170, :1244` · `app/ponto/services/cartorio.py:1444`

O aval desta obra põe **reversão antes**. O registro deve cobrir as células efetivamente alcançadas e a prova deve comparar o hash da exportada e medir a frota depois. A porta pode emitir `EventoCelula` ao salvar a ata ou o veredito, e o cartório pode alcançar a fábrica e o fio. Efeitos fora da célula e delta financeiro da O66 [nao verificado]. Opus final na sequência de mão única. `app/docs/RELATO.md:145, :151` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20` · `app/ponto/portas/celula.py:998, :1011` · `app/ponto/services/cartorio.py:1058` · `CLAUDE.md:156, :160`

## 05/12 21:07 · sessao ce7d8ef637bd · - · - · origem=Ronald (tmux)

- **C12, 2 erros da obra no selo.** O manifesto exige igualdade literal e indexa a lista vazia em `app/chamados/tests/e4b_c12_verificar.py:84–92`, chamado em `:151`. S17 é o primeiro, seguido de S33, S34, S35, S37, S38, S42 e S44. A base tem 55/55 sítios na porta e zero violações no mesmo censo estático. No HEAD, a correção do manifesto também revela S36 sem porta por resolução equivocada do alias em `app/chamados/tests/e4b_c12_ast.py:14`, além de cinco âncoras de `_gravar_estado` deslocadas uma linha em `:24–28`. Cura em `e4b_c12_sitios.json`, `e4b_c12_verificar.py` e `e4b_c12_ast.py`, preservando IDs, base congelada e mutantes e seguindo o helper interno até a porta. Prova em `chamados.tests.test_e4b_c12_selo` e `chamados.tests.test_e4b_c12_base_sitio_mudou`. `app/chamados/tests/test_e4b_c12_selo.py:21–32`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19–59`.

- **D2, 2 falhas da obra no selo.** A extração AST deu 6 chamadas e mapa completo na base, 2 chamadas físicas e mapa apenas de `_fech` no HEAD. Quatro sítios lógicos passam pelo mesmo helper, e o CSF trocou `_rec` por `_fechar_csf`. O selo falha em `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:460`, e o mutante em `:495` recebe esse erro antes de acusar o desvio que introduziu. O mutante de ausência em `_porm` pula em `:473`. Cura no próprio teste, contando os cinco caminhos lógicos, mantendo a exclusividade da rejeição em `_fech` e `_porm` e executando ambos os mutantes. Faça depois de estabilizar FIO-DUP, pois restaurar tentativas ali pode mudar a forma do selo. Prova em `ponto.tests.test_dst_l2_jz1_rejeita_justificativa.SeloD2FechosNomeadosTest`. `app/ponto/services/cartorio.py:1193–1208`, `:1638`, `:1664`, `:1752`, `:1769`.

- **Estampa, 1 falha da obra no selo arquitetural.** A base só usa a estampa bruta em produção por `chamados/juizes.py`; o HEAD acrescenta `app/ponto/supra_juiz.py:717` como chave de memo, rompendo a exclusividade em `app/chamados/tests/test_estampa_nao_decide.py:151`. Encapsule a seleção do memo em `app/chamados/juizes.py`, usando o accessor existente `:1225–1236`, e consuma a seleção em `app/ponto/supra_juiz.py` após a trava. Preserve a exclusividade de módulo e a regra de que a estampa só escolhe o cache. Prove com `chamados.tests.test_estampa_nao_decide` e o teste de conversa em lote. `app/ponto/supra_juiz.py:709–720`, `app/chamados/tests/test_estampa_nao_decide.py:192–234`.

- **Diagrama, 2 falhas da obra nos gerados.** O AST do próprio gerador dá S128 com 7 leitores na base, igual ao arquivo, e 9 no HEAD, pelos novos chamadores de Cartório e Lastro. O texto da pergunta em MAPA também coincide com a base e ficou obsoleto no HEAD. A paridade integral do gerador na base fica `[nao verificado]`. Regere só `app/docs/ARQUITETURA.mmd` e `app/docs/MAPA.md`, depois da cura de código, pelo `manage.py gerar_diagrama` no ambiente de teste isolado da c25. Prove com `core.tests.test_selo_diagrama_do_codigo.DiagramaSaiDoCodigoTest`, cujos mutantes escrevem temporariamente nos dois arquivos. `app/docs/ARQUITETURA.mmd:191`, `app/docs/MAPA.md:185`, `app/ponto/services/cartorio.py:1200`, `app/ponto/services/lastro.py:414`, `app/core/juizes.py:316`, `app/core/management/commands/gerar_diagrama.py:911–934`, `app/core/tests/test_selo_diagrama_do_codigo.py:44–60`, `:85–98`.

Os alvos acima ficam fora da pétrea e de `crons.py` e `models/`. `CLAUDE.md:239–248`, `bin/codex_pergunta.sh:283–302`.

## 05/12 21:06 · sessao 7f9d5713d058 · - · - · origem=Ronald (tmux)

- **Cerca, 9 falhas da obra.** O `continue` novo em `app/ponto/management/commands/reconciliar_fantasmas.py:276-279` pula o fallback cercado de `:285-298` e perde a trilha. O teste inalterado cai em `app/chamados/tests/test_e4c_b2_cerca_retratar.py:270`. O controle e os sete mutantes reproduzem o mesmo desvio em `:594,624`. Cura no comando, encaminhando o caso retido ao resolver cercado, cuja porta já registra e devolve a recusa em `app/chamados/services/disputa_emissao.py:2020-2033`.
- **FIO-DUP, 4 falhas da obra.** O helper novo interrompe C8/C9 antes de chamar a porta em `app/ponto/services/cartorio.py:1193-1197,1752,1769`. A base chamava a porta em `d7b42e7ce:app/ponto/services/cartorio.py:1707,1722`. O teste inalterado exige fechamento da ausência e tentativa registrada para o pai de disputa em `app/ponto/tests/test_fechar3_troca_escala_gate.py:472,486,519,544`. Cura no cartório, restaurando a passagem de C8/C9 pela porta. A guarda O168 e sua trilha pertencem ao pai de disputa em `app/chamados/models.py:714-745`, conforme `app/docs/JUIZES.md:118`.
- **Outbox 36424, 5 falhas de pré-condição da fixture da obra.** A classe foi introduzida pela obra em `app/ponto/tests/test_o_outbox_celula.py:808`. As cinco falham antes do consumo em `:907,956,985`. A fixture grava o instante da entrada da instância recém-criada em hora local em `:851-861`. A comparação do turno corta os offsets em `app/chamados/reconciliador.py:146-155`, idêntica na base. A diferença de representação local para UTC explica o `None` e seus quatro desdobramentos, com os valores efetivamente lidos [nao verificado]. Cura imediata na fixture, recarregando a entrada persistida antes da serialização. Em seguida, provar a baixa ancorada em `app/ponto/tests/test_o_outbox_celula.py:964-978`. O C6 atualmente preserva a pergunta de célula acusadora (`app/chamados/juizes.py:1618-1622`) e o S128 pode recusar a transição (`app/chamados/models.py:413-420,446-458`). Esse resultado após a correção da fixture está [nao verificado].

Os REDs diretamente correspondentes são `chamados.tests.test_e4c_b2_cerca_retratar`, `ponto.tests.test_fechar3_troca_escala_gate.TrocaDeEscalaNaoPrendeOChamadoTest` e `ponto.tests.test_o_outbox_celula.CobrancaIndevida36424Test`. Os arquivos de cura imediata ficam fora da pétrea, de `crons.py` e de `models/`, conforme `bin/codex_pergunta.sh:275-303,895`.

## 05/12 21:05 · sessao 66b698079419 · - · - · origem=Ronald (tmux)

- **8 TypeErrors, obra.** A base chamava `pode_executar_csf(ch)`. O HEAD exige célula, instante e janelas, e usa `motivo_dia_encerrado` com `None` para turno encerrado. Só os dois testes ainda passam `turno_encerrado`. Migrar ambos para `motivo_dia_encerrado=lambda d: None`, preservando os sete casos do executor e a comparação com a retratação para pai e destino. `d7b42e7ce:app/ponto/supra_juiz.py:579`, `app/ponto/supra_juiz.py:622`, `app/ponto/supra_juiz.py:723`, `app/ponto/tests/test_supra_juiz_executor.py:63`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339`.
- **1 ImportError, obra.** `julgar_colab` ganhou o import de uma função que já existia na base. O teste sem banco substitui o módulo por um dublê que só expõe `classificar_dia`. Completar o dublê mantendo a exceção deliberada do corpo e a asserção de restauração do colaborador. `d7b42e7ce:app/ponto/supra_juiz.py:561`, `d7b42e7ce:app/ponto/services/cartorio.py:990`, `app/ponto/services/cartorio.py:985`, `app/chamados/tests/test_e4b_c4_tranca_memoria.py:134`.
- **1 SimpleNamespace, obra.** A base fechava diretamente. O HEAD lê a conversa em lote antes do fecho, e o dublê de ordenação ficou sem `colaborador_id`. Isolar `ponto.supra_juiz.perguntas_que_seguram_csf` no teste, devolvendo `[]`, e exigir a segunda passada com as duas datas esperadas em ordem. `d7b42e7ce:app/ponto/services/cartorio.py:1035`, `app/ponto/services/cartorio.py:1027`, `app/ponto/supra_juiz.py:713`, `app/chamados/tests/test_o261e_f1_codex_v5.py:170`, `app/chamados/tests/test_o261e_f1_codex_v5.py:179`.
- **15 erros UTC e 1 falha Ruff, obra.** A base usava `datetime.timezone.utc`. O novo import Django local em `handle` o sombreia e explica `F401/F811`; o `lambda` introduzido no laço explica `B023`. No comando, dar nome distinto ao timezone Django usado para `.now()` e vincular `ch.colaborador_id` na criação do callback. `d7b42e7ce:app/chamados/management/commands/reconciliar_chamados.py:31`, `d7b42e7ce:app/chamados/management/commands/reconciliar_chamados.py:117`, `app/chamados/management/commands/reconciliar_chamados.py:48`, `app/chamados/management/commands/reconciliar_chamados.py:78`, `app/chamados/management/commands/reconciliar_chamados.py:90`, `app/chamados/management/commands/reconciliar_chamados.py:131`.

As curas acima ficam em testes ou no comando de gerenciamento, fora da pétrea, de `crons.py` e de `models/`. A volta de documentação tem uma restrição separada para o papel Codex construtor, pois o wrapper também veda caminhos fora de `app/` e `bin/`. `CLAUDE.md:226`, `CLAUDE.md:239`, `bin/codex_pergunta.sh:293`, `bin/codex_pergunta.sh:895`.

## 05/12 20:59 · sessao 6fb6d6965ed9 · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: sessão registrar somente a deleção no índice e no commit | onde: app/r.md:1  
leis lidas: LEI-AKITA 5 e selo de conduta (CLAUDE.md:22, CLAUDE.md:58), RED-CERTO (CLAUDE.md:224, CLAUDE.md:245), L-126 (app/docs/LEIS.md:147), WRAPPER-JA-2811-1840 (app/docs/PROMPTS.md:3265).

Removi `app/r.md` da cópia. O Git mostrou apenas essa deleção, sem alterações preparadas no índice, e `git diff --check` passou. O arquivo ainda consta no índice da base porque `git rm` e o commit escreveriam em `.git`, fora da permissão desta volta. (app/r.md:1, CLAUDE.md:226)

O `git ls-tree` confirmou a ausência em `main`. O `git grep` encontrou zero leitores de `app/r.md` no código de `app/`. As menções encontradas são registros em documentação ou referências a outros relatórios em comentários e docstrings. (app/docs/RELATO.md:88, app/folha/tests/test_retrato_por_que_por_dia.py:1589, app/ponto/tests/test_ramo2b_turno_que_cruza.py:3)

Mensagem para a sessão usar no commit. (CLAUDE.md:58) [nao verificado]

```text
OBRA UI-RESCISAO c1z4

LEI-AKITA: origem=app/r.md (artefato de volta no indice), testemunha=n/a, RED=n/a (remocao de artefato), quem-mais-le=0 leitores (grep r.md em app/), juizes novos=0, padrao=n/a (instrumento)

DELECAO: app/r.md nao existe em main e nenhum codigo o le.
```

RED e mutante não se aplicam à remoção do artefato. O RED Django de `turnos.py` segue com a sessão. (logs/UI-RESCISAO/final/laudo_c1z3.md:7, logs/UI-RESCISAO/final/laudo_c1z3.md:8)

## 05/12 20:59 · sessao 148d3f778158 · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 1 | proximo: conciliar a diferenca de 1 celula na comp 12, empresa 2 | onde: app/chamados/services/furo_sem_canal.py:105  
leis lidas: O66-CURA-0512-1945 (`app/docs/PROMPTS.md:3550`), GRADE-E-O66-LEI-0512-2045 item 2 (`app/docs/PROMPTS.md:3551`), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO (`app/docs/PROMPTS.md:2219` e `:2222`), H12 (`app/folha/export.py:54`).

### Censo A/B/C

Borda da sombra **2026-12-05T20:56:11.896558-03:00**. As referências `JSON:n` contam a partir do primeiro registro JSON fornecido. A é desligado sem batida apurável após a demissão, com cura pela porta `esta_desligado`. B é desligado com batida apurável após a demissão, caso para o DP. C reúne os demais casos do censo. `JSON:1` · `app/docs/PROMPTS.md:3551` · `app/colaboradores/services/desligamento.py:25`.

| Comp. | Empresa | A | B | C | Sombra | c68 | Faltam | Fonte |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 11 | 2 | 15 | 0 | 37 | 52 | 52 | 0 | `JSON:43` |
| 11 | 3 | 0 | 0 | 5 | 5 | 5 | 0 | `JSON:46` |
| 11 | 4 | 0 | 20 | 1 | 21 | 21 | 0 | `JSON:48` |
| **11** | **Total** | **15** | **20** | **43** | **78** | **78** | **0** | `JSON:43–49` |
| 12 | 2 | 7 | 0 | 1 | 8 | 9 | **1** | `JSON:100` |
| 12 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | `JSON:101` |
| 12 | 4 | 0 | 10 | 0 | 10 | 10 | 0 | `JSON:102` |
| **12** | **Total** | **7** | **10** | **1** | **18** | **19** | **1** | `JSON:100–103` |

Na comp. 12, o `fecha=true` da empresa 2 acompanha a soma interna `7 + 0 + 1 = 8`, com `universo=8` e `anexo=9`. O canônico confirma 18 e registra zero sem canal fora do recorte. O PK, a classe e a causa da diferença de uma célula, inclusive possível defasagem da sombra, ficam **[nao verificado]**. `JSON:100–103` · `app/chamados/services/furo_sem_canal.py:105`.

### Controles e TXT

- **RED col970, comp. 12.** As sete células de `147016` a `147028` são classe **A**, com zero batidas apuráveis após a demissão. Todas têm veredito `furo`, `no_denominador=true` e `no_numerador=true` na borda informada. `JSON:82–88` · `JSON:104–110` · `app/chamados/services/furo_sem_canal.py:82` e `:105`.
- **col510, empresa 4.** A sonda mediu **236 batidas apuráveis em 63 dias civis distintos** após **06/02/2026**. Na janela da comp. 11 foram **26 batidas em 7 dias** e, na comp. 12, **0 em 0 dias**. As **20** e **10** células classe B são contagens do O66. O aval registra 237 batidas. A causa da diferença de uma batida fica **[nao verificado]**. `JSON:60` · `JSON:115` · `app/ponto/turnos.py:2908` · `app/docs/PROMPTS.md:3551`.
- **TXT mensal do col510.** Na sombra, ambas as competências retornaram `txt_vigente=false` e `exportacao_id=null`. A prévia tem zero linhas e zero horas exportáveis para o PK nas duas. O universo do fechamento exclui o desligado com demissão anterior ao início da janela, o que explica `sem_fechamento_lido`. Se houvesse fechamento para classificar, `sai_pela_rescisao=true` o excluiria do TXT mensal. O TXT vigente em produção fica **[nao verificado]**. `JSON:59–60` · `JSON:114–115` · `app/ponto/services/fechamento.py:552` e `:676` · `app/folha/export.py:60`, `:821` e `:974`.
- **Controle 154650, comp. 12.** Sem classe (`null`), fora do censo A/B/C. A sonda encontrou a célula com `veredito=null` e ambos os indicadores `false`. O denominador exige `furo` ou `cobrado` na janela, e o numerador é um subconjunto desse denominador. A causa do `veredito=null` fica **[nao verificado]**. `JSON:111` · `app/chamados/services/furo_sem_canal.py:41`, `:82` e `:105`.

A implementação de `sonda.py` e o laudo `c69_ler/r.md` ficaram **[nao verificado]** na cópia.

## 05/12 20:57 · sessao a7a13dce5142 · RAZAO-DA-SOBRA · construtor · origem=Code

O MORDE agora retira somente o PK de B2 que a célula de Y nomeia em D, antes da primeira leitura histórica. Nas duas janelas, o teste comprova que B2 estava presente e saiu, e exige divergência nos turnos de Y. O antigo `mais=` deixou de atingir o histórico quando ele passou a ler `_vinculos`. [Teste](/home/ronald/wt-codex-razao-da-sobra-183024/app/ponto/tests/test_e4_carga_paridade.py:153) [nao verificado]

- **Regra intacta:** os três testes do módulo passaram no diagnóstico em memória. [Saída](/home/ronald/wt-codex-razao-da-sobra-183024/app/c35-red.txt:35) [nao verificado]
- **Mutante sem B2:** `test_regra` falhou no lote de Y. Nas duas janelas, Y perdeu o intervalo de 00:00–01:00 e a saída das 00:00 fechou o turno. X e Z deram o mesmo resultado na casca e no lote. [Saída](/home/ronald/wt-codex-razao-da-sobra-183024/app/c35-red.txt:47)
- **Contra-mutante com PK errado:** B2 permaneceu na carga e as duas janelas falharam em `assertNotIn`, com «o mutante precisa retirar B2». [Saída](/home/ronald/wt-codex-razao-da-sobra-183024/app/c35-red.txt:102)

O recorte Django parou na importação de `django.test`. A execução com ORM segue [nao verificado]. O diagnóstico usou dublês de Django e dos modelos, com carga, casca e pareador reais. [Registro e roteiro](/home/ronald/wt-codex-razao-da-sobra-183024/app/c35-red.txt:14)

O commit ficou pendente porque o wrapper rejeita mudança de HEAD durante a volta do construtor. O índice está sem alterações. A mensagem para `-F` e o relato estão prontos. [Guarda do wrapper](/home/ronald/wt-codex-razao-da-sobra-183024/bin/codex_pergunta.sh:353) · [msg_c35.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c35.txt:1) · [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:1) [nao verificado]

## 05/12 20:53 · sessao 673dace39957 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 2 | proximo: rodar o censo A/B/C e provar a relavra de 147016 com o O66 antes e depois | onde: app/ponto/services/cartorio.py:1506, app/ponto/supra_juiz.py:326  
leis lidas: LEI-DESLIGADO-NAO-TRAVA, DESLIGAR-LIQUIDA-TUDO, GRADE-E-O66-LEI-0512-2045 item 2, O66-CURA-0512-1945, L-002, L-020, L-021, L-061, L-085, L-092, L-099, L-113, L-121 e PARADA item 2. [app/docs/PROMPTS.md:2219] [app/docs/PROMPTS.md:2222] [app/docs/PROMPTS.md:3550] [app/docs/PROMPTS.md:3551] [app/docs/LEIS.md:60] [app/docs/LEIS.md:71] [app/docs/LEIS.md:72] [app/docs/LEIS.md:95] [app/docs/LEIS.md:117] [app/docs/LEIS.md:125] [app/docs/LEIS.md:122] [app/docs/LEIS.md:155] [app/docs/LEIS.md:142] [CLAUDE.md:170]

## 1. Juiz e leitores

`core/juizes.py` declara `colaboradores.services.desligamento.esta_desligado(colaborador=None, *, lote=None, filtro=False, relacao='')`. O predicado é `situacao == 'desligado'` sobre o estado cadastral lido. Por objeto, devolve `bool`. Por mapa de chave para situação, devolve o conjunto de chaves. Por lote de PKs, consulta `Colaborador` e devolve o conjunto de PKs. Por `QuerySet`, devolve o conjunto filtrado como `QuerySet`. `filtro=True` devolve um `Q`, com prefixo `relacao` se fornecido. O universo é o cadastro de colaboradores, inclusive o estado de um objeto em memória. A assinatura não recebe dia. Para aplicar o aval a um dia, a condição é juiz verdadeiro **e** `dia > data_demissao`, com data de demissão preenchida. O próprio dia da demissão fica fora desse recorte. [app/core/juizes.py:280] [app/colaboradores/services/desligamento.py:25] [app/docs/PROMPTS.md:3551]

No caminho direto do O66, `medir` seleciona `furo` e `cobrado` na janela de cada empresa ativa e consulta a porta real de `CargaDaTarefa.tarefa`. A tarefa lê `grade_da_celula`, que toma `fora_vinculo` após a data de demissão pela comparação de datas. O corpo da tarefa sai desse ramo sem instâncias. A carga ainda pode oferecer uma ação DP de retenção a partir da célula, e o O66 só considera que existe canal quando a porta devolve `rota`. Nenhum desses pontos consulta `esta_desligado` diretamente. [app/chamados/services/furo_sem_canal.py:41] [app/chamados/services/furo_sem_canal.py:64] [app/chamados/services/furo_sem_canal.py:82] [app/chamados/services/furo_sem_canal.py:96] [app/escala/services/leitor_celula.py:389] [app/chamados/services/tarefa_do_dia.py:224] [app/chamados/services/tarefa_do_dia.py:691] [app/chamados/services/tarefa_do_dia.py:725] [app/chamados/services/tarefa_do_dia.py:779] [app/folha/portas_retencao.py:77]

O cartório já consulta o juiz nas duas guardas de **emissão**, a de furo e a de furo parcial. Na folha, `motivos_retencao_celula` e `informativo_rescisao` já o consultam para decidir se o dia pertence à retenção ou ao informativo da rescisão. [app/ponto/services/cartorio.py:1803] [app/ponto/services/cartorio.py:1869] [app/folha/export.py:1329] [app/folha/export.py:1347]

## 2. Origem, porta da cura e RED

**O furo nasce no julgamento normal do cartório.** `_julgar_colab_corpo` monta a grade de julgamento com as batidas apuráveis. Nessa grade, a geradora ainda responde pelo dia se sua vigência o cobre. O carregador `cadastro_do_dia` só considera a demissão no ramo em que o vínculo é `None`. Com geradora vigente, dia de trabalho previsto, turno encerrado e ausência de batida, o julgamento pode produzir `FURO_SEM_COBRANCA` sem consultar `esta_desligado`. A lavra deriva `furo` desse código e o persiste. A guarda de emissão do desligado atua depois da classificação e deixa o código de furo chegar à lavra. Assim, o O66 recebe uma célula acusadora enquanto a tarefa recebe `fora_vinculo`. [app/ponto/services/cartorio.py:1201] [app/escala/utils.py:1349] [app/escala/utils.py:2138] [app/escala/alimentacao.py:281] [app/ponto/supra_juiz.py:194] [app/ponto/supra_juiz.py:326] [app/ponto/supra_juiz.py:380] [app/ponto/services/cartorio.py:1506] [app/ponto/services/cartorio.py:1803] [app/ponto/services/cartorio.py:1912] [app/escala/models.py:1622] [app/ponto/portas/celula.py:1235]

**Sítio da cura.** No ramo normal de `_julgar_colab_corpo`, alimentar o portão de furo sem batida em `classificar_dia` com a condição do aval, usando o juiz existente, a data estritamente posterior e a inexistência de qualquer `batidas_apuraveis` desde a meia-noite local seguinte à demissão. Usar a mesma condição no caminho que promove a `cobrado` quando há fio vivo, para a classe A também sair desse ramo se ele ocorrer. A projeção do veredito em curso e a persistência seguem pela mesma porta, `julgar_celula` → `CelulaDia.lavrar_veredito` → `ponto.portas.celula.lavrar_veredito`. Para uma célula de cartório cujo único protesto é `FURO_SEM_COBRANCA` e sem fio de cobrança, a saída esperada pela derivação existente é `concorde`. [app/docs/PROMPTS.md:3551] [app/ponto/turnos.py:2908] [app/ponto/supra_juiz.py:326] [app/ponto/services/cartorio.py:1506] [app/ponto/services/cartorio.py:1545] [app/ponto/services/cartorio.py:2082] [app/escala/models.py:1635] [app/escala/models.py:1832] [app/ponto/portas/celula.py:1024]

O escopo é a exigibilidade na lavra normal da classe A em competência aberta, sob a guarda de célula que lê entrega vigente e holerite publicado. A relavra do passivo precisa ser dirigida aos dias elegíveis, pois a impressão igual pode pular a célula. Para o caminho recorrente, o insumo da cura tem de participar da impressão de julgamento, inclusive quando uma batida posterior muda A para B ou uma retratação muda B para A. O aval reserva vínculo e demissão ao DP e preserva batidas, exportadas, o ramo `nunca_bateu`, o julgamento de `discordante` e o residual `cobrar`. [app/folha/export.py:702] [app/ponto/services/cartorio.py:491] [app/ponto/services/cartorio.py:531] [app/ponto/services/cartorio.py:1444] [app/ponto/services/cartorio.py:1242] [app/ponto/supra_juiz.py:513] [app/chamados/services/tarefa_do_dia.py:832] [app/docs/PROMPTS.md:3550] [app/docs/PROMPTS.md:3551] [CLAUDE.md:170] [nao verificado]

**Quem mais lê.** O mesmo corpo do cartório é chamado pelo lote `processar_cartorio` e pelo julgamento avulso que os sinais acionam. `classificar_dia` também é chamado pelo ramo `nunca_bateu`, por `emitir_furo_retroativo` e pelo comando `supra_juiz`. Este último usa a classificação para o placar e lê o veredito lavrado para a escrita. A fábrica de perguntas lê o veredito da célula, e a premissa e a ressuscitação leem a projeção do julgamento em curso. São leitores a conferir no RED junto com o O66. [app/ponto/management/commands/processar_cartorio.py:65] [app/ponto/signals.py:97] [app/ponto/services/cartorio.py:1301] [app/ponto/management/commands/emitir_furo_retroativo.py:101] [app/ponto/management/commands/supra_juiz.py:223] [app/ponto/management/commands/supra_juiz.py:239] [app/chamados/services/fabrica_da_celula.py:120] [app/chamados/juizes.py:471]

**RED de 970.** Usar a célula **147016**, de **21/11/2026**, empresa **2**, na janela real da empresa. O anexo relata geradora **1444** vigente, demissão em **18/10/2026**, `furo` com `FURO_SEM_COBRANCA` e tarefa sem rota para o caso. O aval informa zero batidas após a demissão. **Antes**, exigir `no_denominador=true`, `no_numerador=true` e classe A na captura do `medir` real. **Depois**, exigir `no_denominador=false` e `no_numerador=false` para o mesmo dia, por saída de `furo`/`cobrado` na célula. A sonda imprime os sete IDs do anexo e o controle **154650**, observado na comp. 12 com `cobrado`, sem rota e dentro do numerador. A execução da nova sonda, o resultado pós-cura e o delta financeiro estão [nao verificado]. [app/docs/PROMPTS.md:3551] [app/chamados/services/furo_sem_canal.py:82] [app/chamados/services/furo_sem_canal.py:105] [Anexo raspado `dia_alvo_a` e `controle_154650`]

## 3. Base disponível e prova do TXT

| Comp. de 2026 | Sem canal por empresa 2 / 3 / 4 | Sem canal / universo do contador |
|---|---:|---:|
| 11 | 52 / 5 / 21 | 78 / 1.368 |
| 12 | 9 / 0 / 10 | 19 / 893 |

Os totais são os da c68. As classes daquela sonda usavam outros critérios. O A/B/C pedido aqui, o total de batidas **apuráveis** de 510 e a quantidade de dias distintos dessas batidas estão [nao verificado]. O aval informa **237 batidas** após **06/02** para **510**, empresa **4**, e destina o caso ao DP para tratar a readmissão. A sonda conta os dias das marcações em data civil local e lê as horas lavradas no eixo do dia do turno. [Anexo raspado `conferencia_empresa` e `conferencia_competencia`] [app/docs/PROMPTS.md:3551] [app/ponto/turnos.py:2908] [app/ponto/models.py:318] [app/docs/LEIS.md:117]

**TXT mensal de 510.** Com o estado desligado e a demissão em **06/02/2026** informados no aval, o universo do fechamento lido exclui 510 nas duas competências, porque a demissão antecede o início das duas janelas. Se houver fechamento disponível para classificação, `sai_pela_rescisao` dá `fora / rescisao_modulo_proprio` porque a data antecede o fim da janela. Pelas duas portas, a previsão é zero linhas e zero horas de 510 no TXT mensal atual. O anexo informa zero exportações vigentes nos seis pares. O conteúdo de eventual TXT histórico e o que saiu pelo módulo de rescisão estão [nao verificado]. [app/docs/PROMPTS.md:3551] [app/ponto/janelas.py:21] [app/ponto/services/fechamento.py:550] [app/folha/export.py:54] [app/folha/export.py:974] [Anexo raspado `exportacao_guarda`]

A sonda usa `recalcular_fechamento_mes(somente_leitura=True)`, `folha.export.classificar_export` e `folha.export.montar_linhas_export`, a sequência do gerador mensal. Para o arquivo entregue, lê `competencia_entregue(registro=True).conteudo` por `vigia_txt._desmontar`, que chama `folha.export.partes_da_linha`. A data explícita no TXT é de falta. As horas são rubricas mensais, então uma linha mensal presente deixa a atribuição das horas a um dia como `null`. A consulta ao vigente é pela matrícula atual quando ela é válida e única, sem imprimi-la. A sonda foi conferida sintaticamente em memória. Execução com ORM e dados de produção [nao verificado]. [app/folha/views.py:215] [app/folha/views.py:276] [app/ponto/services/fechamento.py:605] [app/ponto/services/fechamento.py:672] [app/folha/export.py:224] [app/folha/export.py:661] [app/folha/models.py:86] [app/folha/services/vigia_txt.py:53] [bin/codex_pergunta.sh:872] [bin/sonda_leitura.sh:235]

```python
import json
import logging
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta
from functools import lru_cache
from unittest.mock import patch

from django.db import connection
from django.utils import timezone

from chamados.services import furo_sem_canal
from chamados.services import tarefa_do_dia as servico_tarefa
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from colaboradores.services.desligamento import esta_desligado
from escala.models import CelulaDia
from folha import export
from folha.models import EmpresaIntegracao
from folha.services.vigia_txt import _desmontar
from ponto.models import DiaPago
from ponto.services.fechamento import GUARDA_COMPETENCIA, recalcular_fechamento_mes
from ponto.turnos import batidas_apuraveis


ANO = 2026
MESES = (11, 12)
EMPRESAS = (2, 3, 4)
BASE = {11: (52, 5, 21), 12: (9, 0, 10)}
RED_970 = (147016, 147018, 147020, 147022, 147024, 147026, 147028)
CONTROLE_154650 = 154650


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), sort_keys=True))


def numero_dia(dia):
    return int(dia.strftime("%Y%m%d")) if dia is not None else None


@lru_cache(maxsize=None)
def batidas_pos_demissao(cid, demissao):
    # ponto/turnos.py:2908,2933. Eixo civil local, sem teto de competencia.
    inicio = timezone.make_aware(datetime.combine(demissao + timedelta(days=1), time.min))
    instantes = batidas_apuraveis(cid, ini=inicio).values_list("timestamp", flat=True)
    return Counter(timezone.localdate(ts) for ts in instantes.iterator())


def medir_com_tarefas(mes, agora):
    lidas, sem_canal = set(), {}
    porta_real = servico_tarefa.porta_da_tarefa

    def observar(tarefa):
        porta = porta_real(tarefa)
        par = tarefa["colaborador_id"], tarefa["dia_do_turno"]
        if par in lidas:
            raise RuntimeError("O66 repetiu colaborador-dia.")
        lidas.add(par)
        if not (porta or {}).get("rota"):
            sem_canal[par] = tarefa
        return porta

    # chamados/services/furo_sem_canal.py:51,96,105. O import acontece em medir.
    with patch.object(servico_tarefa, "porta_da_tarefa", observar):
        oficial = furo_sem_canal.medir(mes, ANO, agora=agora)
    if (len(lidas), len(sem_canal)) != (oficial.get("universo", 0), oficial["total"]):
        raise RuntimeError("Captura e contador O66 divergiram.")
    return lidas, sem_canal, oficial


def censo(mes, agora, controles):
    lidas, sem_canal, oficial = medir_com_tarefas(mes, agora)
    empresas = dict(Colaborador.objects.filter(pk__in={cid for cid, _ in lidas})
                    .values_list("pk", "empresa_id"))
    cobraveis = Counter(empresas[cid] for cid, _ in lidas)
    tarefas = {par: t for par, t in sem_canal.items() if empresas[par[0]] in EMPRESAS}
    celulas = {}
    if tarefas:
        datas = [dia for _, dia in tarefas]
        celulas = {
            (cel.colaborador_id, cel.data): cel
            for cel in CelulaDia.objects.select_related("colaborador").filter(
                colaborador_id__in={cid for cid, _ in tarefas},
                data__range=(min(datas), max(datas)),
                veredito__in=furo_sem_canal.VEREDITOS_QUE_COBRAM,
            )
            if (cel.colaborador_id, cel.data) in tarefas
        }
    if celulas.keys() != tarefas.keys():
        raise RuntimeError("Celulas do numerador O66 divergiram da captura.")

    classes = {eid: Counter(A=0, B=0, C=0) for eid in EMPRESAS}
    assinaturas = {eid: defaultdict(list) for eid in EMPRESAS}
    dias_b = defaultdict(set)
    por_pk = {}
    for par, cel in sorted(celulas.items(), key=lambda item: item[1].pk):
        col = cel.colaborador
        razao = tarefas[par]["razao"]
        demissao = col.data_demissao
        classe = "C"
        if esta_desligado(col) and demissao is not None and cel.data > demissao:
            batidas = batidas_pos_demissao(col.pk, demissao)
            classe = "B" if batidas else "A"
            if classe == "B":
                dias_b[(col.empresa_id, col.pk)].add(cel.data)
            emitir("item", ano=ANO, competencia=mes, empresa=col.empresa_id,
                   colaborador=col.pk, celula=cel.pk, dia=numero_dia(cel.data),
                   classe=classe, tarefa_razao=razao,
                   batidas_pos_demissao=sum(batidas.values()), dias_pos_demissao=len(batidas),
                   batidas_no_dia_civil=batidas[cel.data],
                   minutos_realizados_ata=(cel.ata or {}).get("minutos_realizados"))
        if classe == "C":
            assinatura = (razao, cel.origem, cel.veredito, tuple(sorted(cel.protestos or ())))
            assinaturas[col.empresa_id][assinatura].append(cel.pk)
        classes[col.empresa_id][classe] += 1
        por_pk[cel.pk] = classe

    universo = Counter(empresas[cid] for cid, _ in tarefas)
    for eid, base in zip(EMPRESAS, BASE[mes]):
        for (razao, origem, veredito, protestos), ids in sorted(assinaturas[eid].items()):
            emitir("assinatura_C", ano=ANO, competencia=mes, empresa=eid, tarefa_razao=razao,
                   origem=origem, veredito=veredito, protestos=protestos, total=len(ids), celulas=ids)
        totals = classes[eid]
        fecha = sum(totals.values()) == universo[eid]
        emitir("conferencia", ano=ANO, competencia=mes, empresa=eid,
               universo=universo[eid], universo_cobravel=cobraveis[eid], anexo=base,
               fecha=fecha, **totals)
        if not fecha:
            raise RuntimeError("A+B+C divergiu do numerador da empresa.")
    emitir("canonico", ano=ANO, competencia=mes, total=oficial["total"],
           universo_cobravel=oficial.get("universo", 0), universo_recorte=len(tarefas),
           sem_canal_fora_do_recorte=oficial["total"] - len(tarefas))

    ids = RED_970 + ((CONTROLE_154650,) if mes == 12 else ())
    for pk in ids:
        cel = controles.get(pk)
        par = (cel.colaborador_id, cel.data) if cel is not None else None
        emitir("controle", ano=ANO, competencia=mes, celula=pk, encontrada=cel is not None,
               colaborador=None if cel is None else cel.colaborador_id,
               veredito=None if cel is None else cel.veredito,
               no_denominador=par in lidas, no_numerador=pk in por_pk, classe=por_pk.get(pk))
    return dias_b


def ler_linhas(linhas, matricula):
    valores, datas, desconhecidas, sem_dono = _desmontar(linhas)
    if desconhecidas or sem_dono:
        return None
    rubricas = {int(rub): valor for (mat, rub), valor in valores.items() if mat == matricula}
    faltas = {int(d) for (mat, _), dias in datas.items() if mat == matricula for d in dias}
    return rubricas, faltas


def ler_dia_no_txt(leitura, dia):
    if leitura is None:
        return None
    rubricas, faltas = leitura
    return dict(data_de_falta=dia in faltas, horas_do_dia=None if rubricas else False)


def diagnosticar_txt(mes, empresa, colabs, dias_b, agora, entregue):
    # folha/views.py:215,220,276. Mesmo leitor e mesmo montador, com escopo de PKs.
    fechamentos = recalcular_fechamento_mes(
        mes, ANO, empresa_id=empresa.pk, colaborador_ids=sorted(colabs),
        somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True,
        propagar_falha=True, agora=agora,
    )
    itens = {
        item["colaborador_id"]: item
        for item in export.classificar_export(empresa, mes, ANO, fechamentos=list(fechamentos.values()))
    }
    integrado = EmpresaIntegracao.objects.filter(empresa=empresa, sistema="dominio", ativo=True).exists()
    matriculas = Counter((codigo or "").strip().zfill(10) for codigo in
                         Colaborador.objects.filter(empresa=empresa).values_list("codigo_dominio", flat=True))
    inicio, fim = export.janela_competencia(empresa, mes, ANO)
    for cid, col in sorted(colabs.items()):
        item = itens.get(cid)
        previa, vigente = None, None
        codigo = (col.codigo_dominio or "").strip()
        mat = codigo.zfill(10)
        if integrado:
            linhas, _ = export.montar_linhas_export(
                empresa, mes, ANO, itens=[item] if item is not None else [],
                fechamentos=[fechamentos[cid]] if cid in fechamentos else [],
            )
            previa = ler_linhas(linhas, mat)
        if (entregue is not None and (entregue.conteudo or not entregue.total_linhas)
                and codigo_dominio_e_numerico(codigo) and len(mat) == 10 and matriculas[mat] == 1):
            vigente = ler_linhas(entregue.conteudo.splitlines(), mat)

        demissao = col.data_demissao
        pos = batidas_pos_demissao(cid, demissao) if demissao is not None else None
        na_janela = {dia: n for dia, n in (pos or {}).items() if inicio <= dia <= fim}
        dias = set(na_janela) | dias_b.get((empresa.pk, cid), set())
        pagos = {
            linha.data: linha for linha in DiaPago.objects.filter(
                colaborador_id=cid, ano=ANO, mes=mes, tipo=DiaPago.TIPO_DIA,
                versao="motor", data__in=dias,
            )
        }
        emitir("DP_TXT", ano=ANO, competencia=mes, empresa=empresa.pk, colaborador=cid,
               esta_desligado=esta_desligado(col), demissao=numero_dia(demissao),
               batidas_pos_demissao=None if pos is None else sum(pos.values()),
               dias_pos_demissao=None if pos is None else len(pos),
               batidas_civis_na_janela=sum(na_janela.values()), dias_civis_na_janela=len(na_janela),
               dias_O66_B=len(dias_b.get((empresa.pk, cid), ())),
               status_export_lido="sem_fechamento_lido" if item is None else item["status"],
               motivo_export_lido=None i

[truncado em 20000 de 22267 caracteres]

## 05/12 20:52 · sessao f0d4cd22b244 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: vermelho 2 | proximo: fazer o MORDE retirar B2 de `_vinculos` no lote | onde: app/ponto/tests/test_e4_carga_paridade.py:152  
leis lidas: LEI-AKITA 1, 2, 5 e 7 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:26`), RED-CERTO (`bin/codex_pergunta.sh:897`).

**1. Por que o mutante perdeu o dente.** A casca é calculada antes do patch. Durante `_lote`, o mock intercepta `escala.alimentacao.escalas_do_periodo_por_colab` e chama a função real descartando `mais`. O patch ainda alcança a montagem de `_cand` e passa pelo `m.called`. O vermelho do anexo ocorre no assert seguinte, com `div == []` nas duas janelas. [test_e4_carga_paridade.py:152–167](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/tests/test_e4_carga_paridade.py:152) [turnos.py:3180–3186](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/turnos.py:3180)

No lado `main` do diff fornecido, `_carregar_dias_das_batidas` buscava os `candidatos` com `mais=` mesmo quando recebia `_ata`. O mock atingia também essa busca histórica, que alimentava a escolha do dono do dia. Na obra, o lote passa `_vinculos` com e sem `ate`. Uma consulta por colaborador, sem filtro de atividade ou vigência, já põe B2 nesse mapa. Com o mapa fornecido, o histórico pula a busca por período e usa o mesmo lote para os candidatos e para a ata. A célula de Y continua nomeando B2, e a juíza o encontra pelo PK. [Diff fornecido, `app/ponto/turnos.py:3063` e `:3182` no lado `main`.] [turnos.py:3077–3088](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/turnos.py:3077) [turnos.py:3182–3186](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/turnos.py:3182) [turnos.py:3204–3219](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/turnos.py:3204) [alimentacao.py:281–298](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/escala/alimentacao.py:281)

**2. Classificação (c) para turnos.** O `mais=` do construtor ficou redundante **para o histórico do lote**. `_vinculos` é a alimentação única desse julgamento no lote. A autoridade segue sendo `CelulaDia.escala_geradora_id`, lida por `vinculo_do_dia`. A consulta só carrega registros, sem criar outro derivador ou escritor de estado. O `mais=` continua funcional para `CargaDaJanela.vinculo()`, que lê `_cand`, e a casca continua usando o `mais=` do carregador histórico. O anexo mostra paridade nas duas janelas da fixture sob o mutante antigo. Paridade fora desse recorte e efeito em produção [nao verificado]. [turnos.py:1862–1877](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/turnos.py:1862) [turnos.py:1927–1937](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/turnos.py:1927) [turnos.py:3248–3261](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/turnos.py:3248)

**3. Cura mínima e RED.** Mudar o alvo do MORDE em `app/ponto/tests/test_e4_carga_paridade.py:152–167`. No teste, chamar o construtor real e retirar **só** o PK que a célula de Y nomeia em D de `carga._vinculos[y.pk]`, antes da primeira leitura histórica. Confirmar que o mutante de fato retirou B2 e manter o `assertIn(('COLAB E4C Y', 'turnos'), ...)` nas duas janelas. O RED-CERTO é o `test_regra` cair no lado lote com essa retirada. Y deve ficar aberto porque a saída de 00:00 cai no intervalo de B2. Com B2 ausente, o resultado esperado do mutante é perder esse intervalo e fechar o turno. X e Z servem de controles. Execução do mutante proposto [nao verificado]. [test_e4_carga_paridade.py:74–96](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/tests/test_e4_carga_paridade.py:74) [test_e4_carga_paridade.py:129–167](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/tests/test_e4_carga_paridade.py:129) [turnos.py:1954–1966](/home/ronald/codex_ws/b6f8fbef49ebca6ef5a54f59010c988fb5c5f648/app/ponto/turnos.py:1954)

`LEI-AKITA: origem=app/ponto/turnos.py:3182, testemunha=app/escala/alimentacao.py:281, RED=app/ponto/tests/test_e4_carga_paridade.py:129, quem-mais-le=turnos.py:3226 (grade) / :3237 (encerramento) / :3243 (mapa por PK) / escala/utils.py:1063 e :1422 (vínculos da grade) / colaboradores/services/calendario.py:440, juizes novos=0, padrao=fitness function / selo (app/docs/PLANO-PADROES.md:55)`

## 05/12 20:50 · sessao 6d428b3869d8 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

O B6 agora expande cada hora de `8,18` com minuto fixo. O MORDE falhou na base às 08:00 e às 18:00 por `AssertionError not raised`. Com a cura, passou nos dois horários e no controle das 08:05. O mutante trocou `all(hora.isdigit() for hora in horas)` por `h.isdigit()`, voltou a descartar listas e fez os dois subcasos falharem pelo mesmo motivo. [Cura](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-200941/app/config/orcamento_cron.py:37) · [RED e mutante](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-200941/app/r.md:10) [nao verificado]

O único vermelho do recorte local foi `test_sem_sobreposicao_no_bloco_diario`. Na grade da cópia, `alertar_disputas_pendentes` começa às 08:00 e ocupa até 08:01:12, enquanto `gerar_alertas` também começa às 08:00, todos os dias. Esse foi o único par novo que o B6 acusou. [Log da cura](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-200941/app/cron-87-c7z-cura.txt:18)

O `r.md` reúne os comandos, logs e a mensagem `LEI-AKITA`. A porta aceitou o recorte em modo seco. A suíte oficial ficou pendente porque a execução usa rede ou Docker, e o commit ficou pendente pela vedação de escrita em `.git*`. [Comandos e logs](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-200941/app/r.md:23) · [Mensagem para o Code](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-200941/app/r.md:83) [nao verificado]

## 05/12 20:29 · sessao ec171ac721bf · RAZAO-DA-SOBRA · construtor · origem=Code

Apliquei as 11 curas da c34 e deixei o relato e a mensagem de commit na cópia, com o índice sem alterações. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:4) · [msg_c34.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c34.txt:1) [nao verificado]

**213 testes sem banco passaram.** Reproduzi os 39 blocos de `ponto` na c32 e confirmei que os 18 casos comuns passam com os fontes e testes da main. O contrato AST passou com 88 asserts. O Ruff 0.17.4 disponível localmente passou na c34 e reproduziu o F401 da base. [Verificação local](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:16) · [Ruff](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:12) [nao verificado]

**RED em memória.** Voltar a consultar as células ou os vínculos em cada julgamento derrubou as contagens do calendário. Descartar a ata montada devolveu o turno da ata gravada e falhou na comparação. Inverter as travas Empresa → Colaborador, omitir `motivo_exportada` ou passar `serializar=False` também derrubou os respectivos selos. [Calendário](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:14) · [Eventos](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:9)

O teto permanece em **55 consultas**. O SQL final da rota, a inteira e os três casos locais que exigem Django ficam **[nao verificado]** nesta volta. [Selo de performance](/home/ronald/wt-codex-razao-da-sobra-183024/app/core/tests/test_selo_performance.py:257) · [Limites da verificação](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:22)

## 05/12 20:27 · sessao 85a35fc1a2bb · UI-RESCISAO · construtor · origem=Code

Corrigi o dublê para recusar a mesma batida por PK no `QuerySet` e na lista. O teste continua exigindo exatamente uma batida no pareador e a ausência da recusada. [folha/tests/test_rescisao.py:729](/home/ronald/wt-codex-ui-rescisao-195157/app/folha/tests/test_rescisao.py:729) [nao verificado]

Em memória, reproduzi o `AttributeError` da base e executei o método corrigido com sucesso. O mutante trocou `batidas_apuraveis(colaborador)` pela consulta crua a `Batida.objects` no carregador do turno vivo. O pareador recebeu duas batidas e o teste falhou na asserção esperada, `2 != 1`. [r.md:11](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:11) [nao verificado]

Passaram 3 testes de período e 61 verificações auxiliares. O recorte Django parou na importação de `django.core`. A execução com ORM e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [r.md:13](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:13) [nao verificado]

A mensagem com `LEI-AKITA` ficou pronta para a porta. O HEAD segue na base e o índice está sem alterações preparadas. [msg_c1z3.txt:8](/home/ronald/wt-codex-ui-rescisao-195157/app/msg_c1z3.txt:8) · [r.md:20](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:20)

## 05/12 20:22 · sessao eb7a12083e01 · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 2 | proximo: confirmar o cadastro dos vinculos 1444 e 737, encaminhar 65287 ao DP e usar o O66 como RED nas comps 11 e 12 | onde: app/escala/services/leitor_celula.py:389, app/chamados/services/passivo_validado.py:342  
leis lidas: L-002, L-020, L-021, L-061, L-088, L-092, L-094, L-099, L-113, L-117, L-121, L-130 (app/docs/LEIS.md:60, :71, :72, :95, :120, :125, :112, :122, :155, :138, :142, :151), PARADA itens 2 e 3 (CLAUDE.md:170 e :174), O66 e O317 (app/docs/BACKLOG.md:1521 e :1783).  
lei: Se o DP confirmar como corretas **as duas datas de desligamento e as duas vigências**, qual fato manda na **exigibilidade** dos 17 dias posteriores ao desligamento? L-002/L-061 mandam os leitores usarem a mesma autoridade, L-020 rege a reescrita da célula, L-021 rege a vigência do vínculo e L-099 separa estrutura de dado. Elas não escolhem qual dos dois cadastros prevalece nesse conflito. O corte E1 resolve a vigência da geradora, e o O50 trata o evento de desligamento. A confirmação cadastral e as demais classes seguem pela fila. [app/docs/LEIS.md:60] [app/docs/LEIS.md:71] [app/docs/LEIS.md:95] [app/docs/LEIS.md:122] [app/escala/alimentacao.py:281] [app/docs/BACKLOG.md:1495] [CLAUDE.md:174]

Os valores abaixo vêm das seções do anexo raspado. A identidade do script com o `c68_ler/r.md` e a reprodução em produção ficam [nao verificado]. A leitura foi feita sem gravação. [nao verificado]

## 1. Classe A — ramo (b) nos dois vínculos

As seções `vinculo_alvo` e `dia_alvo_a` mostram os mesmos valores de cadastro em todas as datas de cada linha. As datas são de 2026. A referência ao dado é o anexo raspado, cuja reprodução fica [nao verificado].

| Empresa / colaborador | Dia → célula | `geradora` | `geradora_cobre` / `vinculo_do_dia` | Admissão / demissão | `tipo_dia_leitor` |
|---|---|---|---|---|---|
| 2 / 970 | 21/11 → 147016, 23/11 → 147018, 25/11 → 147020, 27/11 → 147022, 29/11 → 147024, 01/12 → 147026, 03/12 → 147028 | 1444, ativa, início 20/10, fim `null`, vigência declarada | `true` / 1444 | 05/10 / 18/10 | `fora_vinculo` |
| 4 / 510 | 23/11 → 158198, 24/11 → 158199, 25/11 → 158200, 26/11 → 158201, 27/11 → 158202, 30/11 → 158205, 01/12 → 158206, 02/12 → 158207, 03/12 → 158208, 04/12 → 158209 | 737, ativa, início 22/05, fim `null`, vigência declarada | `true` / 737 | 27/04 / 06/02 | `fora_vinculo` |

Nos 17 dias, `identidade_confere=true`, `vinculo_alvo_cobre=true`, `trabalha=true`, `celula_no_leitor=null`, a ata tem 0 minutos realizados e 4/4 marcos apagados, e a célula está lavrada como `furo` com `FURO_SEM_COBRANCA`. Em todos, **o dia é posterior à demissão registrada**. A condição `_cur > _dem` em `grade_da_celula` toma o ramo `fora_vinculo` antes de publicar a célula ou sua ata. A tarefa lê esse resultado e retorna sem instâncias. Isso confirma **(b)**. O juiz de vínculo, por sua vez, devolve a geradora dentro da vigência dela. [Anexo `dia_alvo_a`, reprodução nao verificada] [app/escala/services/leitor_celula.py:365] [app/escala/services/leitor_celula.py:385] [app/escala/alimentacao.py:281] [app/chamados/services/tarefa_do_dia.py:224]

## 2. Classe B — pergunta 65287

Em `o317_dry`, para 354, empresa 2, célula 148396, dia 01/12/2026, motivo `intervalo_saida`, saiu `elegivel_ao_lote_dry=false`, `classe_vigia=slot_nao_derivavel`, `slot=PLANTIO_SEM_TS`, `tipo_slot=null` e `slot_hora_do_ato={derivavel:false,tipo:"S"}`. A anuência é `true`, a pergunta está validada e carimbada via `declaracao`, e `fato_no_espelho=false`. K6 foi consultado, retornou `[12,2026,false]` e `k6_veto=null`. O marco `int_ida` aparece apagado como `validada_sem_efeito`. [Anexo `o317_dry` e `celula_furo_sem_canal`, reprodução nao verificada] [app/chamados/services/materializacao.py:807] [app/chamados/services/tarefa_do_dia.py:182]

**O O317 não cura esse caso.** O juiz devolve `PLANTIO_SEM_TS` quando há resposta vigente e o derivador não obtém timestamp. O vigia converte esse resultado em `slot_nao_derivavel`. `reparar` encontra a classe em `FORA_DO_ESCOPO`, soma a exclusão e faz `continue` antes de montar o grupo ou chamar o plantio. O dry mostra `alvo=1`, `com_registro=0`, `plantada=0`, `fora_do_escopo={"slot_nao_derivavel":1}` e `competencias=[]`. A recusa específica dentro do derivador para 65287 fica [nao verificado]. [app/chamados/juizes.py:418] [app/chamados/services/vigia_carimbo.py:65] [app/chamados/services/passivo_validado.py:57] [app/chamados/services/passivo_validado.py:336]

## 3. Censo O66

`Universo` é o numerador classificado na sonda. O contador canônico seleciona células com veredito `furo` ou `cobrado` na janela de cada empresa e conta as que não têm rota publicada pela tarefa. As linhas por empresa trazem `universo_cobravel`. `total_canonico` e `universo_canonico` vêm nas linhas por competência. [app/chamados/services/furo_sem_canal.py:41] [app/chamados/services/furo_sem_canal.py:64] [app/chamados/services/furo_sem_canal.py:82] [app/chamados/services/furo_sem_canal.py:90] [nao verificado]

| Comp. | Empresa | Universo | A | B | OUTRA | `fecha` | Universo cobrável / canônico | `total_canonico` |
|---|---|---:|---:|---:|---:|---|---:|---:|
| 11 | 2 | 52 | 13 | 0 | 39 | `true` | 1.087 | |
| 11 | 3 | 5 | 0 | 0 | 5 | `true` | 244 | |
| 11 | 4 | 21 | 5 | 0 | 16 | `true` | 37 | |
| **11** | **Total** | **78** | **18** | **0** | **60** | **`true`** | **1.368** | **78** |
| 12 | 2 | 9 | 7 | 1 | 1 | `true` | 754 | |
| 12 | 3 | 0 | 0 | 0 | 0 | `true` | 105 | |
| 12 | 4 | 10 | 10 | 0 | 0 | `true` | 31 | |
| **12** | **Total** | **19** | **17** | **1** | **1** | **`true`** | **893** | **19** |

Fonte da tabela: anexo `conferencia_empresa`, `conferencia_competencia` e `fim` [nao verificado fora do anexo]. Nos dois meses, `sem_canal_fora_do_recorte=0`. A soma dos denominadores por empresa na 12 dá **890**, ante **893** no canônico. A origem dos três registros de diferença está [nao verificado]. Os numeradores fecham em **97 = 35 A + 1 B + 61 OUTRA**. Na comp. 11, os 18 A incluem, além de 970 e 510, a célula 135376 de 270, no próprio dia da demissão. [Anexo `conferencia_competencia`, `fim` e `celula_furo_sem_canal`, reprodução nao verificada]

**OUTRA por assinatura**, nas linhas `celula_furo_sem_canal` do anexo [nao verificado fora do anexo].

| `tarefa_razao` | `origem` | `veredito` | `protestos` | Comp. 11 emp. 2 / 3 / 4 | Comp. 12 emp. 2 / 3 / 4 |
|---|---|---|---|---:|---:|
| `fora_vinculo` | `gerada` | `furo` | `FURO_COM_COBRANCA_MORTA` | 16 / 4 / 10 | 0 / 0 / 0 |
| `fora_vinculo` | `gerada` | `cobrado` | `[]` | 5 / 1 / 0 | 0 / 0 / 0 |
| `fora_vinculo` | `gerada` | `furo` | `FURO_PARCIAL` | 0 / 0 / 6 | 0 / 0 / 0 |
| `fora_vinculo` | `gerada` | `furo` | `FURO_PARCIAL`, `BATIDA_ORFA_FORA_TOLERANCIA` | 1 / 0 / 0 | 0 / 0 / 0 |
| `fora_vinculo` | `gerada` | `furo` | `FURO_PRE_ADOCAO` | 16 / 0 / 0 | 0 / 0 / 0 |
| `""` | `gerada` | `furo` | `FURO_PARCIAL` | 1 / 0 / 0 | 0 / 0 / 0 |
| `""` | `gerada` | `cobrado` | `[]` | 0 / 0 / 0 | 1 / 0 / 0 |

O parcial com razão vazia na 11 é **133670**, com `fio=nao_sei`, pergunta 51727 em `passivo_sem_linha` e `fim` aceso. O parcial com órfã é **140949**. Os seis parciais `fora_vinculo` da empresa 4 são de 510 e têm **282 a 306 minutos realizados** na ata. Todos os grupos da tabela têm `rota=null`. [Anexo `celula_furo_sem_canal`, reprodução nao verificada]

**Controle 154650:** `no_numerador=true`, emp. 2, comp. 12, colaborador 719, `cobrado`, dois marcos acesos, zero apagados, 722 minutos realizados, `protestos=[]`, `rota=null` e residual `43312 → cobrar`. A inclusão é compatível com o código: o contador lê o veredito `cobrado` e a ausência de rota, mesmo com as lâmpadas acesas. O residual `cobrar` por si só não publica rota. A causa da permanência do veredito está [nao verificado]. [Anexo `controle_154650` e `celula_furo_sem_canal`, reprodução nao verificada] [app/chamados/services/furo_sem_canal.py:82] [app/chamados/services/furo_sem_canal.py:96] [app/chamados/services/tarefa_do_dia.py:832]

## 4. Exportação e guarda

**Nenhum dos seis pares** `(2,11)`, `(3,11)`, `(4,11)`, `(2,12)`, `(3,12)`, `(4,12)` tem exportação vigente ou linha na guarda. Em todos, `exportacao_id=null`, `exportacao_vigente=false` e `linha_guarda=false`. O juiz K6 lê exportação vigente por empresa e competência. Na cópia, a única chave do cadastro `GUARDA_COMPETENCIA` é `(9,2026)`. [Anexo `exportacao_guarda`, reprodução nao verificada] [app/folha/export.py:661] [app/ponto/services/fechamento.py:38]

## 5. Portas existentes e risco de dinheiro

- **A — cadastro confirmado pelo DP, depois a porta correspondente.** Se houver erro de vigência ou escala, o ato é pela porta de vínculo, seguido de `regenerar_celulas_vinculo` no trecho corrigido, com **`!`** pela PARADA item 2. Encerrar 1444 e 737 nas demissões atuais produziria `data_fim < data_inicio`, que a guarda de vigência recusa. Se a demissão do colaborador for o dado errado, é esse cadastro que precisa de correção humana. A sonda não estabelece a data correta, a situação contratual ou eventual recontratação [nao verificado]. O sítio de uma eventual cura estrutural é `grade_da_celula:389`, usando a autoridade cuja precedência esteja estabelecida. O teste existente já exige o corte pós-demissão com geradora presente. Mudar esse resultado para os 17 dias mantendo os dois cadastros exige resolver a pergunta de lei acima. **Risco:** a regeneração pode mover `trabalha`, `escala_geradora`, `dna` e sua trilha, relavrar a célula e recalcular `DiaPago` e `FechamentoMensal`, com exposição em `minutos_previstos`, `dias_previstos`, `horas_falta`, `minutos_realizados`, horas trabalhadas, noturno, HE e DSR/banco. Delta por pessoa, campo e competência [nao verificado]. [app/colaboradores/services/vinculo.py:551] [app/colaboradores/services/vinculo.py:858] [app/colaboradores/services/vinculo.py:991] [app/ponto/portas/celula.py:112] [app/ponto/portas/celula.py:297] [app/ponto/portas/celula.py:468] [app/escala/tests/test_grade_alimentada.py:44] [app/ponto/management/commands/aplicar_09_corte_b.py:71] [CLAUDE.md:170] [nao verificado]
- **B — Pauta DP do dia e do marco, pela porta `pautas.services.escrever`.** O corte do O317 já dá ao DP o caso sem slot derivável. Cabe ao Code montar esse encaminhamento pela porta existente, sem regra nova nem `!` de vínculo. A porta grava a pauta e sua trilha, sem efeito financeiro direto. A eventual regularização do fato, quando houver slot admissível, passa pela materialização oficial e por `registrar_batida`, podendo mover timestamp/tipo da batida, vínculo à pergunta, carimbo de materialização, ata, minutos realizados, horas trabalhadas, noturno, HE, intrajornada, atraso e saída antecipada. Esses deltas estão [nao verificado]. A Pauta DP entrega o caso ao dono. Para sair do O66, ainda é preciso que a porta da tarefa publique rota ou que o veredito saia do universo do contador. [app/docs/BACKLOG.md:1783] [app/pautas/services.py:176] [app/chamados/services/passivo_validado.py:67] [app/chamados/services/materializacao.py:1629] [app/chamados/services/materializacao.py:1688] [app/ponto/registro_batida.py:197] [app/ponto/management/commands/aplicar_09_corte_b.py:71] [app/chamados/services/furo_sem_canal.py:96]
- **OUTRA — a assinatura aponta a próxima porta, e a cura individual ainda está [nao verificado].** Para 133670, há porta de backfill para `passivo_sem_linha`, que registra a decisão na sequência pela `DecisaoPergunta.registrar`. O resultado desse ato para 51727 está [nao verificado]. Para os casos `fora_vinculo`, o dia da demissão, os dias pré-admissão e os dias pós-demissão precisam de seus fatos conferidos antes de qualquer `!` cadastral. `FURO_PRE_ADOCAO` tem tratamento escrito de triagem humana. Para 154650, a porta existente para conferir e, se couber, relavrar o veredito é `cartorio.julgar_celula`, sujeita ao teto do turno. Essas portas podem mover decisões, ata, veredito e protestos. Se o ato materializar batida ou corrigir cadastro, pode alcançar os campos de fechamento acima. O anexo não demonstra uma cura única nem um delta financeiro para OUTRA [nao verificado]. [app/chamados/management/commands/backfill_fio_morto_e4b.py:101] [app/chamados/management/commands/backfill_fio_morto_e4b.py:227] [app/escala/services/leitor_celula.py:385] [app/ponto/supra_juiz.py:326] [app/ponto/services/cartorio.py:2082] [CLAUDE.md:170]

O RED é o próprio `furo_sem_canal.medir`, com a linha de base **78/1.368 na 11** e **19/893 na 12**, e alvo **zero** nos pares do aval. A sonda mede essa linha de base. A contagem depois da cura e o DIFF financeiro estão [nao verificado]. [app/chamados/services/furo_sem_canal.py:44] [app/chamados/services/furo_sem_canal.py:105] [app/docs/PROMPTS.md:3550]

## 05/12 20:13 · sessao d9e029115b72 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o RED Django do 36424 e conferir a recusa S128 | onde: app/ponto/tests/test_o_outbox_celula.py:934, app/chamados/models.py:449  
leis lidas: LEI-AKITA em `CLAUDE.md:8` e `:58`, L-061 e L-130 em `app/docs/LEIS.md:95` e `:151`, RED-CERTO em `app/docs/PROMPTS.md:3224` e O168 em `app/docs/CORTES.md:522`.

**Placar corrigido.** O comando importa `COBRANCA_ORFA_REGENERACAO` do juiz e conta cada cobrança órfã a partir do motivo devolvido. A guarda permanece no juiz. O teste de escala está byte a byte igual ao de `6621b90a6`. Em memória, os dois selos falharam na base, passaram com a alteração e voltaram a falhar com o mutante que retira a nomeação pública. `app/ponto/supra_juiz.py:592`, `app/ponto/supra_juiz.py:628`, `app/ponto/management/commands/supra_juiz.py:74`, `app/ponto/management/commands/supra_juiz.py:232`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:181`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:190`.

**Achado no 36424.** A variante de col246, célula 136215, usa uma pergunta de saída sem resposta, ancorada no chamado, e exige que o painel mostre `cobrar`. Em memória, o CSF devolveu `[]` e o S128 recusou com `pergunta_viva_na_competencia_aberta` porque a pergunta continuava viva e faltava um destino legítimo para reata. O teste Django ficou marcado como RED e mostra a trilha de recusa se a baixa falhar. A execução Django e o mutante que remove a tentativa de CSF nessa variante ficam [nao verificado]. `app/ponto/tests/test_o_outbox_celula.py:934`, `app/ponto/tests/test_o_outbox_celula.py:952`, `app/ponto/tests/test_o_outbox_celula.py:964`, `app/chamados/models.py:417`, `app/chamados/models.py:449`.

**60 testes sem banco passaram.** Os mutantes abaixo foram exercitados em memória. `app/ponto/tests/test_e4b_c5_sem_banco.py:1`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:13`, `app/ponto/tests/test_os6_turno_aberto_saida.py:97`.

| Mutante | Resultado observado |
|---|---|
| Apagar a linha de órfãs do placar ou contar uma por dia | A asserção que espera duas órfãs recebeu, respectivamente, motivo ausente ou contagem `1`. `app/ponto/tests/test_e4b_c5_sem_banco.py:610` |
| Voltar a excluir respostas de dia trancado ou acordar só o dia da pergunta | A guarda do pai liberou dois casos protegidos. Na sonda do escritor de eventos, só `02/12` foi acordado, com `03/12` ausente. A devolução Django fica [nao verificado]. `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:60`, `app/chamados/models.py:3818`, `app/ponto/tests/test_e4b_c12_conversa.py:197` |
| Fechar antes de persistir, incluir legada fora da fila, retirar o veto admin ou aceitar ID ou carimbo alheio | As asserções detectaram fechamento antes da lavra, inclusão indevida na fila ou autorização indevida do juiz. `app/ponto/tests/test_e4b_c5_sem_banco.py:489`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1114`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1164`, `app/ponto/supra_juiz.py:568`, `app/ponto/supra_juiz.py:737` |
| Liberar sem célula ou lavra, com veredito ou via inválidos, código desconhecido, marco pendente, conversa sem veredito, dia de hoje, turno aberto ou orfandade | As asserções detectaram a perda do motivo esperado ou uma tentativa indevida de retratação. `app/ponto/supra_juiz.py:601`, `app/ponto/tests/test_e4b_c5_sem_banco.py:426`, `app/ponto/tests/test_e4b_c5_sem_banco.py:589` |

A mensagem para o encadeamento está fora do índice, com `OBRA:` e `LEI-AKITA` usando `Single Writer Principle`. O HEAD segue em `8465a741d`. `app/msg_c24c.txt:1`, `app/docs/GLOSSARIO.md:12`.

## 05/12 20:13 · sessao 591327c12267 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: vermelho | proximo: reconciliar os dublês e medir o SQL do calendário por origem | onde: app/ponto/tests/test_razao_sobra_fechamento.py:79  
leis lidas: LEI-AKITA e zonas invioláveis (`CLAUDE.md:8`, `CLAUDE.md:118`), L-085, L-087, L-095, L-113 e guarda (`app/docs/LEIS.md:117`, `:119`, `:113`, `:155`, `:156`), sobras, aberto publicado e ESPELHO-ONLINE (`app/docs/CORTES.md:658`, `:659`, `:662`), C8 (`PLANO_PISCADA.md:10`).

Dos **42 blocos**, 39 são de testes sem banco de `ponto`, um é da contagem de asserts de `chamados`, um é do Ruff e um é do teto do calendário. A foto `32e6c9ab` é filha de `3072d895d` e só acrescenta `app/msg_c32.txt`. Os 39 blocos de `ponto` foram reproduzidos localmente em memória. Os 18 casos que também existem na main, 17 do Juiz Único e um do Resolver, passaram na cópia da main. Vermelho igual na main ou causa de ambiente da pista para os 42 blocos [nao verificado]. `app/docs/RELATO.md:154` na main `f0df50f71`, `bin/suite.sh:607`, `app/msg_c32.txt:1`, `app/ponto/tests/test_juiz_unico_eventos.py:87`, `app/ponto/tests/test_resolver_passa_na_frente.py:438`.

## 17 ERROR

1. **9 · `tuple/list.select_related` — integração da obra.** O dublê compartilhado devolve uma sequência em `app/ponto/tests/test_razao_sobra_fechamento.py:79`. O escritor já recebia um QuerySet com `select_related('escala_geradora')` na main, em `app/ponto/services/fechamento.py:768`. A incompatibilidade já existia na recomposição `02a6a983c` e o conflito de `fechamento.py` preservou a consulta em `3072d895d`, linha 812. **Cura:** devolver no dublê um QuerySet em memória, com `select_related` e as mesmas células. Cobre os quatro mensais nas linhas 129, 142, 150 e 165, os três C15N em `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:169`, `:180`, `:211`, o veto sem foto em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:511` e a trilha de reversão em `app/ponto/tests/test_reverter_exportada_sem_banco.py:316`.

2. **3 · `_proteger_fechamento_por_evento` — integração da obra no conflito de `registro_batida.py`.** A proteção existe em `app/ponto/registro_batida.py:231` e a chamada está na linha 242. A extração do C15N omite a função e o extrator remove decoradores. **Cura:** carregar a proteção real com `contextmanager`, alimentar os dias julgados pela fronteira de `dias_do_salvamento` e usar o mesmo dublê de travas do grupo de publicação abaixo. Os três casos passaram com essa montagem em memória, inclusive o que exige uma publicação em novembro e outra em dezembro. `app/chamados/tests/e4_apoio.py:8`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:98`, `:194`, `:203`, `:241`, `:243`, `app/ponto/turnos.py:3139`.

3. **4 · `ImportError: batidas_apuraveis` — dublê da obra.** Os quatro casos C11 substituem `ponto.turnos` por um objeto que só fornece `intervalos_do_turno`. A main já exigia `batidas_apuraveis` no adaptador, e a função existe na c32. **Cura:** fazer os quatro casos compartilharem um dublê de módulo que exponha a função real de apuração em memória. O conflito listado em `turnos.py` coincide com o módulo substituído pelo teste. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:603`, `:623`, `:648`, `:831`, `app/ponto/adaptador_motor.py:28`, `app/ponto/turnos.py:2908`.

4. **1 · `_carregar_dias_das_batidas` — integração da obra no conflito de `turnos.py`.** O C11 extrai só `CargaDaJanela` e ainda espera o filtro de data antes do pareamento. A c32 conserva a delegação da main ao carregador histórico e recorta a resposta depois do julgamento. **Cura:** executar a classe com o carregador real e dublar suas consultas. O selo deve cobrar uma leitura de marcas, o recorte da resposta e as duas atas, gravada e montada. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:114`, `:127`, `:134`, `:144`, `app/ponto/turnos.py:3010`, `:3085`, `:3210`, `:3224`, `app/r.md:20`.

## 25 FAIL

5. **4 · C15N sem publicação — integração da obra no conflito de `fechamento.py`.** O `setUp` procura o antigo `_recalcular_abertas_por_evento` e deixa de carregar `_colaborador_do_evento_travado`. O callback falha antes do escritor e a proteção existente registra a falha. **Cura:** carregar o context manager real com os dublês de Empresa e Colaborador já montados e aplicar a cura do QuerySet do grupo 1. Os quatro passaram com esses dois ajustes em memória. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:64`, `:74`, `:259`, `:282`, `:303`, `:312`, `app/ponto/services/fechamento.py:2145`, `:2165`, `:2203`.

6. **14 · Juiz Único com zero chamadas — integração da obra nos conflitos de `registro_batida.py` e `fechamento.py`.** O teste executa o callback, mas o `setUp` antigo deixa sem dublê a consulta de Colaborador e a trava de Empresa exigidas por `serializar=True`. **Cura:** montar essas fronteiras como no selo E5, verificar a ordem Empresa → Colaborador e conferir os argumentos do escritor sem perder as asserções de dias, competências e quantidade. Os 14 passaram com essa montagem em memória. A exceção interna exata na pista [nao verificado]. `app/ponto/registro_batida.py:248`, `:418`, `app/ponto/services/fechamento.py:2145`, `:2210`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:163`, `:183`, `app/ponto/tests/test_juiz_unico_eventos.py:90`, `:118`, `:160`, `:328`, `:366`, `:407`, `:414`, `:435`, `:490`, `:523`, `:758`, `:766`, `:779`, `:793`, `:810`, `:823`, `:985`, `:995`.

7. **3 · Juiz Único com `motivo_exportada` a mais — contrato de teste desatualizado pelo conflito de `fechamento.py`.** O escritor é chamado e a c32 encaminha o motivo nos caminhos pós-commit e no mesmo atomic. **Cura:** conferir literalmente os motivos `teste` e `revogar HE` nas expectativas, preservando os dois retries, o registro de zero processados e o recálculo com relavra dentro do ato. `app/ponto/tests/test_juiz_unico_eventos.py:610`, `:621`, `:632`, `app/ponto/services/fechamento.py:2125`, `:2156`, `app/docs/LEIS.md:155`.

8. **1 · Resolver após meia-noite — dublê desatualizado pelo conflito de `registro_batida.py`.** O dublê rejeita `serializar=True` antes de anotar os dias. A proteção existente captura o `TypeError`, reproduzido localmente. **Cura:** aceitar e verificar `serializar` na assinatura do dublê, mantendo os dois conjuntos de dias já cobrados pelo teste. `app/ponto/tests/test_resolver_passa_na_frente.py:458`, `:471`, `app/ponto/registro_batida.py:231`, `:248`.

9. **1 · Ruff F401 — resíduo direto do conflito de `fechamento.py`.** O import ficou sem uso local quando saiu o cálculo antigo da margem, mas `registro_batida.py` ainda importa o alias para agrupar lavras de célula. **Cura:** fazer o consumidor importar `MARGEM_BATIDAS_APURACAO` diretamente de `ponto.janelas`, retirar o alias de `fechamento.py` e limpar as injeções correspondentes nos dublês. Remover só o import quebra o consumidor. `app/core/tests/test_contract_esmeril.py:24`, `app/ponto/services/fechamento.py:17`, `app/ponto/registro_batida.py:42`, `:44`, `app/ponto/janelas.py:9`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:97`, `app/ponto/tests/test_razao_sobra_fechamento.py:98`.

10. **1 · Chamados, 88 contra 86 — efeito direto do conflito em `test_e3_c8b_sem_banco.py`.** A contagem AST dá 86 na main e no pai da c32, 88 na c32. Os dois asserts novos cobrem o PK da batida sem turno e o retorno do juiz com as atas fornecidas. **Cura:** registrar 88 e documentar as duas provas na entrada do contrato, preservando os asserts. `app/chamados/tests/test_e3_c8b_sem_banco.py:550`, `:569`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:18`, `:22`, `:37`, `:89`.

11. **1 · Calendário, 59 consultas para teto 55 — regressão provável nos conflitos de `calendario.py` e `turnos.py`.** Para batida sem foto, o calendário abre a grade viva. O juiz recebe as atas gravadas e depois as montadas. A carga compartilha as batidas, mas cada passagem volta a consultar células e vínculos históricos. São quatro consultas candidatas. A atribuição exata das quatro e o A/B na mesma pista [nao verificado]. A última árvore com o mesmo código da base registrou inteira verde. **Cura:** compartilhar na `CargaDaJanela` o lote histórico de células e vínculos, cobrindo o envelope e as geradoras das duas atas, e manter os dois julgamentos em memória com teto 55. `app/colaboradores/services/calendario.py:447`, `app/escala/services/leitor_celula.py:258`, `app/escala/utils.py:1696`, `:2029`, `app/ponto/turnos.py:3020`, `:3063`, `:3071`, `:3219`, `app/core/tests/test_selo_performance.py:257`, `:345`, `:413`, `app/docs/RELATO.md:67`, `PLANO_PISCADA.md:10`.

Os quatro conflitos restantes são `test_espelho_app_fonte_e_geometria.py`, `e3_lu3_apoio.py`, `test_e5_evento_mantem_o_gravado.py` e `test_os6_turno_aberto_saida.py`. Vínculo causal com algum dos 42 blocos [nao verificado]. O E5 fornece a montagem de referência para validar a ordem das travas. `app/r.md:6`, `:7`, `:12`, `:13`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:163`.

## 05/12 20:12 · sessao d49cf9f1ef77 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 2 | proximo: rodar a sonda de leitura | onde: app/escala/services/leitor_celula.py:389, app/chamados/services/passivo_validado.py:381
leis lidas: L-001, L-002, L-003, L-007, L-021, L-061, L-099, L-117, L-130 e L-113. `app/docs/LEIS.md:59–65`, `:72`, `:95`, `:122`, `:138`, `:151`, `:155–156`.

### 1. Classe A — origem e porta

**O juiz de cobertura é `vinculo_cobre_a_data(ec, dia)`**. Ele exige início até o dia, fim inclusivo quando declarado e vigência declarada. O juiz de **qual vínculo responde pelo dia** é `vinculo_do_dia`. Com geradora nomeada, ele testa os limites de data dessa geradora e devolve `None` fora deles, sem escolher outro vínculo. Sem geradora, usa `vinculo_cobre_a_data` para eleger entre os candidatos. A sonda imprime as duas respostas, pois os dois caminhos têm predicados distintos. `app/core/juizes.py:1329–1338`, `app/escala/alimentacao.py:197–224`, `:281–298`.

| Caminho | O que lê |
|---|---|
| Geração e regeneração | `gerar_celulas_periodo` e `regenerar_celulas_vinculo` chamam `vinculo_cobre_a_data` antes de gerar para a data. `app/ponto/portas/celula.py:225–229`, `:284–297`, `:952–970`. |
| Cartório | Para vencer marcos e escolher o vínculo de emissão, consulta `escala_vigente`, que alimenta `vinculo_do_dia`. É esse também o caminho de `vinculo_do_emissor` usado no anexo. `app/ponto/services/cartorio.py:885–899`, `:1821–1849`, `app/ponto/services/furos_vetados.py:21–27`, `app/escala/servico_jornada.py:38–66`. |
| Leitor e tarefa | `grade_da_celula` deriva `fora_vinculo` de `data_admissao`, `data_demissao` e dos fatos na ata. Depois da demissão o corte é direto. No dia da demissão ou antes da admissão, depende da falta de fato. O ramo devolve o dia sem transportar a célula e a tarefa retorna sem instâncias. `app/escala/services/leitor_celula.py:365–398`, `app/chamados/services/tarefa_do_dia.py:224–229`, `:691–699`. |

O anexo dá vínculo **1444** ao emissor nos sete dias de 970 e **737** nos dez de 510, enquanto o leitor devolve `fora_vinculo`. Isso localiza o corte observado no leitor. As datas do cadastro, a geradora efetivamente gravada e a cobertura dos 17 dias pela geradora ficam **[nao verificado]**. O achado também deixa **[nao verificado]** se a célula nasceu fora da vigência ou sobreviveu a uma alteração posterior. `c67_sonda/r.md:10–11` (anexo fornecido), `app/ponto/services/furos_vetados.py:21–27`, `app/escala/services/leitor_celula.py:365–398`.

- **Se a geradora estiver fora da vigência**, E1 dá o dia a **CADASTRO**. A porta existente é a correção do vínculo seguida de `regenerar_celulas_vinculo`. A mudança de vigência já aciona a regeneração. Para célula passada, gerada, do próprio vínculo e sem sucessor nem lavra protegida, a porta desliga `trabalha` e refaz o DNA sem marcos. Se faltar vigência declarada, a porta recusa até o cadastro ser corrigido. É o ato `!` do Ronald nesta leitura. `app/escala/alimentacao.py:281–295`, `app/escala/signals.py:54–83`, `app/ponto/portas/celula.py:112–135`, `:147–162`, `:272–282`.
- **Se a geradora cobrir o dia e o juiz a devolver**, o corte está na regra de admissão e demissão de `grade_da_celula`. A origem da correção é o cadastro se as datas estiverem erradas, ou o próprio leitor se ele estiver suprimindo um dia devido com os dados corretos. Para um dia confirmado devido, a porta de emissão existente é `cartorio.julgar_celula`, sujeita ao horizonte e às demais guardas de emissão. A guarda que impediu a emissão em cada dia fica **[nao verificado]**. `CLAUDE.md:11–16`, `app/escala/services/leitor_celula.py:365–398`, `app/ponto/services/cartorio.py:1783–1814`, `:1818–1849`, `:2082–2119`.

### 2. Classe B — pergunta 65287

**O O317 é a porta candidata para o carimbo existente. A elegibilidade da 65287 fica [nao verificado].** O lote seleciona hora ou data-hora com `validada_em` na coluna. `sem_plantio_nenhum` entra no grupo do dry. `com_registro` sai como atendida. `plantio_fora_do_slot` e `slot_nao_derivavel` ficam fora do escopo. O carimbo de materialização e `parcial_so_lista` permitem essa triagem. `app/chamados/services/vigia_carimbo.py:65–79`, `:111–126`, `app/chamados/services/passivo_validado.py:55–65`, `:336–386`, `app/chamados/services/fabrica_da_celula.py:122–125`.

| Guarda | Veredito com o dado fornecido |
|---|---|
| Slot e lastro | O anexo vê `fato_no_espelho=false`, que é a leitura da lâmpada. Tipo de resposta, validação na coluna, slot derivável e eventual batida viva da pergunta em outro slot ficam **[nao verificado]**. O vigia consulta o juiz de materialização e o slot real. `c67_sonda/r.md:12` (anexo fornecido), `app/chamados/juizes.py:831–847`, `:1029–1049`, `app/chamados/services/vigia_carimbo.py:65–79`, `:113–120`. |
| Anuência | **Passa na leitura composta do anexo** (`respondida=true`). A guarda do ato exige instante e texto na leitura composta corrente. A sonda repete essa chamada sem o argumento `agora`, como faz a guarda. `c67_sonda/r.md:12` (anexo fornecido), `app/chamados/juizes.py:1713–1722`, `app/chamados/models.py:4922–4935`, `app/chamados/services/materializacao.py:1437–1446`. |
| K6 do intervalo | **Incide** sobre `intervalo_saida`. Barra por falta de `data_evento` ou por TXT vigente na competência do fato. Para o fato em 01/12 mostrado no anexo, a janela informada é a comp. 12 da emp2. O campo `data_evento` da pergunta e o resultado do K6 ficam **[nao verificado]**. A unidade consulta essa guarda antes dos ramos de materialização. `c67_sonda/r.md:12–14` (anexo fornecido), `app/chamados/services/materializacao.py:137`, `:807–847`, `:2039–2044`. |

`reparar(apply=False)` confirma entrada no lote e registra a competência e seu estado de exportação. A elegibilidade no dry deixa a execução da unidade, inclusive seu resultado de paridade e plantio, **[nao verificado]**. A sonda lê o slot, a anuência e o K6 pelas funções usadas pelo ato. `app/chamados/services/passivo_validado.py:372–386`, `:575–593`, `app/chamados/services/materializacao.py:1494–1507`, `:2039–2044`, `:2080–2121`.

### 3. Censo e sonda

O anexo mede **78 + 19 = 97** células sem canal no recorte, incluindo **154650/719** na comp. 12. A distribuição completa entre A, B e OUTRA fica **[nao verificado]**. Na cópia, as seis combinações de emp × comp 11/12 estão sem linha na `GUARDA_COMPETENCIA`. A exportação vigente de cada uma fica **[nao verificado]** e é consultada pelo K6. `c67_sonda/r.md:29–40` (anexo fornecido), `app/ponto/services/fechamento.py:38–52`, `:1748–1760`, `app/folha/export.py:661–699`.

A sonda observa em memória a porta real chamada por `medir`, preserva seu retorno e confere o numerador observado contra o canônico. Ela usa assinatura A para furo lavrado em dia de trabalho que a grade e a tarefa cortam como `fora_vinculo`. Usa B para `parcial_so_lista` com a instância `validada_sem_efeito`, pergunta validada e carimbada, e lâmpada sem efeito. `OUTRA` indica ausência dessas assinaturas completas. No dry do O317, o recorte por PK restringe as linhas entregues pelo classificador real. `app/chamados/services/furo_sem_canal.py:82–122`, `app/escala/services/leitor_celula.py:385–398`, `app/chamados/services/tarefa_do_dia.py:182–189`, `:224–229`, `app/ponto/services/cartorio.py:417–448`, `app/chamados/services/passivo_validado.py:336–386`.

Sintaxe e fluxo conferidos em memória com dublês. A execução com Django e dados reais pelo envelope da c67 fica **[nao verificado]**. `bin/codex_pergunta.sh:872–884`, `bin/sonda_leitura.sh:232–241`.

```python
from collections import Counter
from unittest.mock import patch
import json
import logging

from django.db import connection
from django.utils import timezone

from chamados.juizes import _slot_esperado, fato_do_marco_no_espelho, pergunta_respondida
from chamados.models import DecisaoPergunta, PerguntaDisputa
from chamados.services import materializacao, passivo_validado
from chamados.services import tarefa_do_dia as servico_tarefa
from chamados.services.furo_sem_canal import CHAVE, VEREDITOS_QUE_COBRAM, medir
from chamados.services.vigia_carimbo import classificar
from colaboradores.models import Colaborador
from escala.alimentacao import tem_vigencia_declarada, vinculo_cobre_a_data, vinculos_dos_dias
from escala.models import CelulaDia, EscalaColaborador
from escala.services.leitor_celula import grade_da_celula
from folha.export import competencia_entregue
from ponto.services.cartorio import parcial_so_lista
from ponto.services.fechamento import GUARDA_COMPETENCIA
from ponto.services.lastro import marcos_apagados


ANO = 2026
EMPRESAS = (2, 3, 4)
BASE = {11: (52, 5, 21), 12: (9, 0, 10)}
ALVOS = {
    (2, 970, 1444): (147016, 147018, 147020, 147022, 147024, 147026, 147028),
    (4, 510, 737): (158198, 158199, 158200, 158201, 158202,
                    158205, 158206, 158207, 158208, 158209),
}


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), default=str, sort_keys=True))


def dados_do_vinculo(ec):
    if ec is None:
        return None
    return dict(vinculo=ec.pk, colaborador=ec.colaborador_id, inicio=ec.data_inicio,
                fim=ec.data_fim, ativa=ec.ativa, vigencia_declarada=tem_vigencia_declarada(ec))


def leitura_celula(cel, dono):
    col, dia = cel.colaborador, cel.data
    grade = grade_da_celula(col, dia, dia, celulas={dia: cel})["dias"][0]
    geradora = cel.escala_geradora
    ata = cel.ata or {}
    return dict(
        colaborador=col.pk, empresa=col.empresa_id, celula=cel.pk, data=dia,
        admissao=col.data_admissao, demissao=col.data_demissao,
        origem=cel.origem, trabalha=cel.trabalha, veredito=cel.veredito,
        via_lavra=cel.veredito_via, protestos=cel.protestos or [],
        n_apagados=len(marcos_apagados(cel)), n_celulas_ata=ata.get("n_celulas"),
        n_missing_ata=ata.get("n_missing"), minutos_realizados_ata=ata.get("minutos_realizados"),
        geradora=dados_do_vinculo(geradora),
        geradora_cobre=None if geradora is None else vinculo_cobre_a_data(geradora, dia),
        vinculo_do_dia=getattr(dono, "pk", None),
        tipo_dia_leitor=grade["tipo_dia"], celula_no_leitor=grade.get("celula_id"),
    )


def alvos_a():
    vinculos = EscalaColaborador.objects.in_bulk(v for _, _, v in ALVOS)
    celulas = CelulaDia.objects.select_related(
        "colaborador__empresa", "escala_geradora",
    ).in_bulk(pk for ids in ALVOS.values() for pk in ids)
    donos = vinculos_dos_dias((c.colaborador_id, c.data) for c in celulas.values())
    for (empresa, colaborador, vinculo), ids in ALVOS.items():
        ec = vinculos.get(vinculo)
        emitir("vinculo_alvo", empresa=empresa, colaborador=colaborador,
               vinculo=vinculo, cadastro=dados_do_vinculo(ec))
        for pk in ids:
            cel = celulas.get(pk)
            if cel is None:
                emitir("dia_alvo_a", celula=pk, encontrada=False, vinculo_alvo=vinculo)
                continue
            emitir(
                "dia_alvo_a", encontrada=True, vinculo_alvo=vinculo,
                vinculo_alvo_cobre=None if ec is None else vinculo_cobre_a_data(ec, cel.data),
                identidade_confere=(cel.colaborador_id, cel.colaborador.empresa_id)
                == (colaborador, empresa),
                **leitura_celula(cel, donos[(cel.colaborador_id, cel.data)]),
            )


def dados_da_pergunta(p):
    ato = DecisaoPergunta.composta(p)
    return dict(
        pergunta=p.pk, celula_da_pergunta=p.celula_id, motivo=p.motivo, via=ato.via_resolucao,
        validada=ato.validada_em is not None, validada_coluna=p.validada_em is not None,
        carimbada=ato.materializada_em is not None, anuencia=pergunta_respondida(ato),
        fato_no_espelho=fato_do_marco_no_espelho(p),
    )


def alvo_o317(hoje):
    p = PerguntaDisputa.objects.select_related(
        "disputa__colaborador__empresa", "celula", "chamado_destino",
    ).prefetch_related("decisoes").filter(pk=65287).first()
    if p is None:
        emitir("o317_dry", pergunta=65287, encontrada=False)
        return
    col = p.disputa.colaborador
    classes = []

    def somente_65287(empresas=None):
        recorte = None if p.celula_id is None else (p.celula_id,)
        for linha in classificar(empresas, celulas=recorte):
            if linha[0].pk == p.pk:
                classes.append(linha[1])
                yield linha

    # app/chamados/services/passivo_validado.py:336,381. Recorte do iterador real por PK.
    with patch.object(passivo_validado, "classificar", somente_65287):
        dry = passivo_validado.reparar(empresas=(col.empresa_id,), apply=False, hoje=hoje)

    slot = _slot_esperado(p)
    barra = materializacao._k6_que_barra(col, (p,))
    slot_do_ato = None
    if p.tipo_resposta == "hora":
        ts, tipo = materializacao._ts_tipo_do_plantio(p.disputa, p, [], pendencia=[])
        slot_do_ato = dict(derivavel=ts is not None, tipo=tipo)
    emitir(
        "o317_dry", encontrada=True, empresa=col.empresa_id, colaborador=col.pk,
        tipo_resposta=p.tipo_resposta, data_evento=p.data_evento,
        classe_vigia=next(iter(classes), None), slot=slot.motivo, tipo_slot=slot.tipo,
        slot_hora_do_ato=slot_do_ato, k6_consulta=materializacao.k6_consulta_a_pergunta(p),
        k6_fato=materializacao.competencia_do_fato(p, col.empresa),
        k6_veto=barra[0] if barra else None,
        elegivel_ao_lote_dry=dry["alvo"] == 1 and bool(dry["competencias"]),
        **{k: dry[k] for k in ("apply", "universo", "com_registro", "alvo",
                               "fora_do_escopo", "competencias", "plantada")},
        **dados_da_pergunta(p),
    )


def medir_com_tarefas(mes, agora):
    lidas, sem_rota = set(), {}
    porta_real = servico_tarefa.porta_da_tarefa

    def observar(tarefa):
        porta = porta_real(tarefa)
        par = (tarefa["colaborador_id"], tarefa["dia_do_turno"])
        if par in lidas:
            raise RuntimeError("O66 repetiu colaborador-dia.")
        lidas.add(par)
        if not (porta or {}).get("rota"):
            sem_rota[par] = tarefa
        return porta

    # app/chamados/services/furo_sem_canal.py:82,98,105. A funcao real conserva a resposta.
    with patch.object(servico_tarefa, "porta_da_tarefa", observar):
        oficial = medir(mes, ANO, agora=agora)
    if (len(lidas), len(sem_rota)) != (oficial.get("universo", 0), oficial["total"]):
        raise RuntimeError("A captura divergiu do contador canonico.")
    return lidas, sem_rota, oficial


def censo(mes, agora):
    lidas, sem_rota, oficial = medir_com_tarefas(mes, agora)
    empresa_de = dict(Colaborador.objects.filter(pk__in={cid for cid, _ in lidas})
                      .values_list("pk", "empresa_id"))
    universo_cobravel = Counter(empresa_de[cid] for cid, _ in lidas)
    tarefas = {par: t for par, t in sem_rota.items() if empresa_de[par[0]] in EMPRESAS}
    celulas = {}
    if tarefas:
        datas = [dia for _, dia in tarefas]
        celulas = {
            (c.colaborador_id, c.data): c
            for c in CelulaDia.objects.select_related("colaborador__empresa", "escala_geradora")
            .filter(colaborador_id__in={cid for cid, _ in tarefas},
                    data__range=(min(datas), max(datas)), veredito__in=VEREDITOS_QUE_COBRAM)
            if (c.colaborador_id, c.data) in tarefas
        }
    if celulas.keys() != tarefas.keys():
        raise RuntimeError("O66 sem CelulaDia correspondente para todo o recorte.")

    perguntas = PerguntaDisputa.objects.select_related("celula").prefetch_related("decisoes").in_bulk({
        i["pergunta_id"] for t in tarefas.values() for i in t["instancias"]
        if i["pergunta_id"] is not None and i["razao"] == "validada_sem_efeito"
    })
    donos = vinculos_dos_dias(celulas)
    classes = {eid: Counter(A=0, B=0, OUTRA=0) for eid in EMPRESAS}
    for par, cel in sorted(celulas.items(), key=lambda item: item[1].pk):
        t = tarefas[par]
        dados = leitura_celula(cel, donos[par])
        parcial = parcial_so_lista(cel.colaborador_id, cel.data, cel.ata, cel.julgada_em, agora)
        ps = [
            dados_da_pergunta(perguntas[i["pergunta_id"]])
            for i in t["instancias"]
            if i["razao"] == "validada_sem_efeito" and i["pergunta_id"] in perguntas
        ]
        if (dados["trabalha"] is True and "FURO_SEM_COBRANCA" in dados["protestos"]
                and dados["tipo_dia_leitor"] == t["razao"] == "fora_vinculo"
                and not t["instancias"]):
            classe = "A"
        elif parcial and any(p["validada"] and p["carimbada"] and p["fato_no_espelho"] is False
                             for p in ps):
            classe = "B"
        else:
            classe = "OUTRA"
        classes[dados["empresa"]][classe] += 1
        emitir(
            CHAVE, ano=ANO, competencia=mes, classe=classe, rota=None,
            tarefa_razao=t["razao"], celula_na_tarefa=t["celula_id"], fio=t["fio"],
            nao_sei=t["nao_sei"], verbos=t["verbos"], parcial_so_lista=parcial,
            instancias=[(i["instancia"], i["lampada"], i["pergunta_id"], i["razao"])
                        for i in t["instancias"]],
            perguntas_sem_efeito=ps, **dados,
        )

    por_empresa = Counter(empresa_de[cid] for cid, _ in tarefas)
    for empresa, esperado in zip(EMPRESAS, BASE[mes]):
        universo = por_empresa[empresa]
        n = sum(classes[empresa].values())
        emitir("conferencia_empresa", empresa=empresa, ano=ANO, competencia=mes,
               universo_cobravel=universo_cobravel[empresa], universo=universo,
               classificados=n, classes=classes[empresa], anexo=esperado, fecha=n == universo)
    n = sum(sum(c.values()) for c in classes.values())
    emitir("conferencia_competencia", ano=ANO, competencia=mes,
           universo=len(tarefas), classificados=n, fecha=n == len(tarefas),
           anexo=sum(BASE[mes]), total_canonico=oficial["total"],
           universo_canonico=oficial.get("universo", 0),
           sem_canal_fora_do_recorte=oficial["total"] - len(tarefas))
    if mes == 12:
        emitir("controle_154650", competencia=mes, celula=154650, colaborador=719,
               no_numerador=any(c.pk == 154650 for c in celulas.values()))
    return len(tarefas), n


if connection.schema_name != "juliani" or not connection.get_autocommit():
    raise RuntimeError("A sonda requer schema juliani em autocommit.")

logging.disable(logging.CRITICAL)
agora = timezone.now()
hoje = timezone.localdate(agora)
emitir("borda", ano=ANO, agora=timezone.localtime(agora), hoje=hoje)
alvos_a()
alvo_o317(hoje)
totais = [censo(mes, agora) for mes in BASE]

for mes in BASE:
    for empresa in EMPRESAS:
        registro = competencia_entregue(empresa, mes, ANO, registro=True)
        emitir("exportacao_guarda", empresa=empresa, ano=ANO, competencia=mes,
               exportacao_vigente=registro is not None, exportacao_id=getattr(registro, "pk", None),
               linha_guarda=(mes, ANO) in GUARDA_COMPETENCIA)

universo = sum(u for u, _ in totais)
classificados = sum(n for _, n in totais)
emitir("fim", universo=universo, classificados=classificados,
       fecha=classificados == universo, anexo=sum(sum(base) for base in BASE.values()))
```

## 05/12 20:12 · sessao 64cb777a829f · - · - · origem=Ronald (tmux)

Confirmei 25 blocos ligados à recomposição. Os 17 testes de `JuizUnicoEventosTest` e o caso noturno do Resolver passaram na cópia da main. Na c32, os mesmos 18 reproduziram as falhas do anexo. `app/ponto/tests/test_juiz_unico_eventos.py:86`, `app/ponto/tests/test_resolver_passa_na_frente.py:438`

| Blocos | Origem e correção mínima |
|---|---|
| 3 erros c15n de batida | O extrator do teste omite `_proteger_fechamento_por_evento`, presente no módulo real. Carregar o context manager real e alimentar os dias de jornada na fronteira `dias_do_salvamento`. Com esses ajustes e os dois abaixo, os três passaram em memória. Conflito `registro_batida.py`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:78`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:98`, `app/ponto/registro_batida.py:230`, `app/ponto/turnos.py:3146` |
| 4 falhas c15n de publicação | O extrator procura o helper anterior e deixa o callback sem `_colaborador_do_evento_travado`. Carregar o context manager real expõe o segundo erro compartilhado, `.select_related` em uma tupla. Alimentar ambos na fixture fez os quatro passarem em memória. Conflito `fechamento.py`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:69`, `app/ponto/services/fechamento.py:2145`, `app/ponto/services/fechamento.py:2203`, `app/ponto/tests/test_razao_sobra_fechamento.py:79` |
| 14 falhas de Juiz Único sem escrita | O teste roda o callback, mas seu dublê não cobre a releitura e as travas de Empresa e Colaborador exigidas pelo evento serializado. Fornecer essas fronteiras e verificar os novos kwargs preservou todas as expectativas originais de dias, competências e número de chamadas nos 14 testes em memória. Conflitos `registro_batida.py` e `fechamento.py`. `app/ponto/tests/test_juiz_unico_eventos.py:90`, `app/ponto/tests/test_juiz_unico_eventos.py:810`, `app/ponto/registro_batida.py:248`, `app/ponto/services/fechamento.py:2203` |
| 3 falhas de Juiz Único por kwargs | O escritor recebe `motivo_exportada` para a trilha. Atualizar as expectativas específicas de repetição, zero processados e revogação no mesmo atomic. Conflito `fechamento.py`. `app/ponto/services/fechamento.py:2125`, `app/ponto/services/fechamento.py:2156`, `app/ponto/tests/test_juiz_unico_eventos.py:610`, `app/ponto/tests/test_juiz_unico_eventos.py:621`, `app/ponto/tests/test_juiz_unico_eventos.py:632`, `app/docs/LEIS.md:155` |
| 1 falha do Resolver | O dublê não aceita `serializar`, e a proteção existente captura o `TypeError` antes do corpo do dublê. Aceitar e verificar a opção, preservando a asserção dos dias do turno. Conflito `registro_batida.py`. `app/ponto/tests/test_resolver_passa_na_frente.py:458`, `app/ponto/tests/test_resolver_passa_na_frente.py:471`, `app/ponto/registro_batida.py:230`, `app/ponto/registro_batida.py:248` |

Para o F401, importar `MARGEM_BATIDAS_APURACAO` diretamente de `ponto.janelas` no consumidor e remover o alias privado do fechamento. O alias ainda é consumido pelo registro. `app/ponto/janelas.py:9`, `app/ponto/registro_batida.py:42`, `app/ponto/services/fechamento.py:17`

_10765 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
