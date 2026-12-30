# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 19:24** · publicado em **30/12/2026 19:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 19:24 · sessao 81269cf06485 · RETRATO-POR-EVENTO · leitura · origem=Code

RESUMO: achado | desenho que cabe: nenhum | fatos sem registro: 3 | proximo: devolver custo e lacunas ao Ronald | onde: app/folha/export.py:1060

Os anexos são citados pela numeração do texto raspado fornecido. Os três achados contam famílias de atos, cuja frequência em produção é [nao verificado].

## 1. Fatos

E = EventoCelula, A = AvisoResolver, F = mudança em FechamentoMensal.atualizado_em. Cada registro guarda pessoa e hora, mas F conserva somente a última atualização. `?` significa condicional. (app/escala/models.py:2129-2152, app/chamados/models.py:5772-5785, app/ponto/models.py:484)

| Ato | E | A | F | Onde |
|---|---|---|---|---|
| Decidir na Resolver | ? | Sim | ? | app/chamados/services/validacao.py:859-873,1094 |
| Decidir na Central | ? | Não | ? | app/chamados/views.py:799,1110 |
| Decidir no fio | ? | ? | ? | app/chamados/services/fio.py:1018-1151 |
| Resposta da pessoa | ? | Não | ? | app/chamados/models.py:5330-5389 |
| Criar ausência | ? | ? | ? | app/ponto/signals.py:179-190 |
| Aprovar ausência | ? | ? | ? | app/ponto/services/ausencia.py:1333-1376 |
| Recusar ausência | ? | ? | ? | app/ponto/services/ausencia.py:235-276 |
| Folga aceita | ? | ? | Sim | app/chamados/services/validacao.py:641-642, app/ponto/portas/celula.py:827-839 |
| Permuta | ? | ? | Sim, ambos | app/ponto/portas/celula.py:1395-1397,1474-1476 |
| Feriado individual | ? | ? | Sim | app/ponto/views.py:3763, app/ponto/portas/celula.py:827-839 |
| Feriado geral | ? | Não | ? | app/ponto/services/cadastro_futuro.py:70-96 |
| Registrar batida | ? | ? | Sim | app/ponto/registro_batida.py:228-236 |
| Retratar batida | ? | ? | Sim | app/ponto/services/flip_batida.py:80-112 |
| Corrigir batida | ? | ? | Sim | app/ponto/registro_batida.py:383-408 |
| Decidir HE | Não direto | Sim na Resolver | Sim | app/ponto/portas/he.py:237-260, app/chamados/services/resolver_he.py:134,168 |
| Vínculo e escala | ? | ? | ? | app/ponto/portas/celula.py:405-447,536-611 |
| **Cadastro: código Domínio** | **Não** | **Não** | **Não** | app/colaboradores/views.py:1619,1633, app/folha/export.py:1060-1068 |
| **Rubrica/homologação** | **Não** | **Não** | **Não** | app/folha/rubricas.py:18-41, app/folha/export.py:1224-1250 |
| **Cadastro: isenção de ponto** | **Não** | **Não** | **Não** | app/chamados/signals.py:304-316, app/folha/export.py:1450-1456 |
| Aprovar individualmente | Não | Não | Sim | app/ponto/services/fechamento.py:1647-1702 |
| Aprovar lote, reabrir lote, reabrir individualmente | Não | Não | Não | app/ponto/services/fechamento.py:1647-1702 |
| Recalcular | Não direto | Não | Sim | app/ponto/services/fechamento.py:1412-1425 |

Aprovação e reabertura mudam o estado do fechamento, mas esse estado não decide a pertença à lista por motivo. (app/folha/export.py:1038-1042)

Há lacunas adicionais condicionais: resposta sem célula, ausência sem mudança de insumo e conferência de data na Central. Sua incidência na lista é [nao verificado]. (app/chamados/models.py:4038-4040,5330-5389, app/chamados/services/validacao.py:1189-1198)

**Avisos.** O código aceita atos de decidir, validar, cobrar, conversar, ausência, veredito, batida, permuta, feriado e disputa quando identificados como originários da Resolver. (app/chamados/services/lista_resolver_lavrada.py:300-333,367-384)

Chamam a emissão diretamente HE, folga, recusa, régua, notas e descarimbo de perguntas. Os sinais cobrem ainda chamados, disputas, batidas, ausências, células, escala e propostas. (app/chamados/services/resolver_he.py:134,168, app/chamados/services/limbo_folgas.py:130, app/chamados/services/validacao.py:1094, app/chamados/views.py:505, app/chamados/views_resolver.py:612, app/chamados/views_cobrar.py:132, app/chamados/services/fio.py:1242, app/chamados/models.py:4134-4138, app/chamados/signals.py:415-489)

Central sem origem Resolver, resposta simples da pessoa, cadastro, homologação, aprovação/reabertura e recálculo isolado ficam fora dessa emissão. Em produção apareceram somente 19 avisos de HE. (app/chamados/services/lista_resolver_lavrada.py:300-326, x_4_medidas.txt:20)

## 2. Conta antes da foto

- Batida, permuta, folga, validação aplicável e HE disparam recálculo pela porta, normalmente após confirmar a transação. Há tratamento de falha. (app/ponto/services/fechamento.py:2323-2440)
- Ausência pode somente invalidar a conta gravada. Vínculo e escala podem pedir recálculo ao consumidor de cada minuto. Prazo máximo de conclusão [nao verificado]. (app/ponto/services/fechamento.py:2138-2185, app/chamados/reconciliador.py:1743-1768, app/config/crons.py:454)
- Produção, 752 comparações com o último fato: 484 refeitas em até 15 minutos, 167 depois, 97 fechamentos mais velhos e quatro inexistentes. (x_4_medidas.txt:35-37)
- O universo vem de FechamentoMensal. O furo de espelho consulta célula, veredito e vínculo vivos. Pode soltar a pessoa antes do recálculo. (app/folha/export.py:858-861,1567-1573)
- Cadastro zero, horas e rubricas dependem também da conta gravada. HE depende da foto mensal de HE e da decisão atual. A saída antes do recálculo não é garantida. (app/folha/export.py:1098-1257)

## 3. Somente linhas afetadas

`classificar_export` já aceita fechamentos recortados. Falta propagar o conjunto de pessoas por `dias_que_seguram`, `fora_da_folha` e `montar_linhas`. Estimativa de 12–20 linhas [nao verificado]. (app/folha/export.py:953-981, app/folha/fora_da_folha.py:129,191, app/folha/retrato_folha.py:1394)

Dependências a preservar:

- Ordem do universo pelo banco, catálogo, rubricas, feriados, competência e leitura da foto de HE da empresa. (app/folha/export.py:858-861,977-981,1180-1265)
- Carga em lote de férias e batidas. O turno de férias de outra pessoa pode ampliar a janela comum. (app/folha/export.py:532-587, app/folha/fora_da_folha.py:228-242)
- Fila de tarefas que depende do universo inteiro, além dos caches por pessoa e dia. (app/chamados/juizes.py:1829-1875, app/chamados/services/tarefa_do_dia.py:557-613,775-792)
- Totais e ordenação são derivados das linhas. A paginação de 50 é posterior, na tela. (app/folha/retrato_folha.py:126-159,1431-1487, app/folha/views_gestao.py:103,183)

Igualdade exata do recorte ainda precisa ser demonstrada [nao verificado]. Uma foto parcial com hora nova diria que todas as linhas foram atualizadas naquele instante. Poderia ainda apagar indevidamente o aviso de desatualizada. (app/folha/management/commands/lavrar_retrato_folha.py:75-79, app/folha/retrato_folha.py:1652-1674, app/templates/folha/_gestao_barra.html:6)

## 4. Custo diário

Foto inteira da empresa 2 em janeiro: 43,7 s para 478 pessoas. Todas as oito fotos: 104,7 s. (x_4_medidas.txt:4-12)

| Desenho | Conta em minutos de máquina | Teto de 20 |
|---|---|---|
| **a** Todos os fatos | Dia 28: `(93×43,7 + 23×43,1 + 71×6 + 5×9,3 + 25×1 + 7×1,6)/60 = 92,73`. Dias 27/29/30: 84,19 / 88,86 / 67,51. (x_4_medidas.txt:21-22) | Estoura |
| **b** Véspera ou antes | Dia 28: `(74×43,7 + 23×43,1 + 42×6 + 5×9,3 + 12×1 + 7×1,6)/60 = 75,78`. Dias 29/30: 68,83 / 57,59. Só células. (x_4_medidas.txt:49-51) | Estoura |
| **c** Situação mudou | `(6×43,7 + 1×9,3 + 3×6)/60 = 4,83`. Incluindo motivo: 5,55. (x_4_medidas.txt:65-84) | Passa somente na estimativa |
| **d** Situação ou dias mudaram | `(41×43,7 + 1×9,3 + 21×6)/60 = 32,12`. (x_4_medidas.txt:70,77,84) | Estoura |
| **e** Linhas afetadas | `44/478 = 0,092 s/linha`. Dia 28: `(2211+1474)×0,092/60 = 5,65`. Dias 29/30: até 6,42 / 5,49 na mesma hipótese, somando todos os 1.188 fechamentos e 19 avisos a cada dia. (x_4_medidas.txt:18-20,42-44) | Passa somente na estimativa |

Mesmo o corte de dia encerrado custa 45,72 / 35,70 / 20,39 minutos nos dias 28–30. Faltam a distribuição por empresa/competência dos outros dias e a idade dos fatos de fechamento. (x_4_medidas.txt:52-54)

Em **c/d** foram medidas diferenças entre duas fotos, sem observar mudanças intermediárias nem o custo de descobrir a mudança. Falta também a comparação das empresas 1 e 4. (x_4_medidas.txt:58-85)

Em **e**, a divisão ignora os custos fixos e a fila global. O tempo unitário real é [nao verificado]. (app/chamados/juizes.py:1829-1875, app/folha/export.py:977-981)

**Prova de lacuna em produção:** uma pessoa da empresa 2, janeiro, mudou de situação sem fato de célula nem fechamento novo. Os avisos daquele dia foram de outra empresa/competência. O ato causador é [nao verificado]. (x_4_medidas.txt:26,65-70)

## 5. Não se perde

`lavrado_em` guarda o início, mas um fato pode receber sua hora antes desse instante e confirmar a transação depois da leitura. Uma fronteira exclusivamente temporal pode perdê-lo. (app/ponto/portas/celula.py:1726-1738, app/folha/management/commands/lavrar_retrato_folha.py:74-79)

Há armazenamento existente em `ParametroSistema.valor`, por empresa e chave. Candidato a guardar por competência os identificadores e versões já observados, confirmados na mesma transação da foto. Viabilidade e tamanho [nao verificado]. (app/core/models.py:251-274, app/chamados/management/commands/marcar_corte_sla.py:30)

A trava existente do consumidor é por esquema. A manhã tem outra trava. A unicidade de RetratoFolha impede duplicar registros físicos, mas permite duas lavras sobrescreverem-se. A checagem dos fatos e a publicação precisariam compartilhar a trava do escritor. (app/chamados/reconciliador.py:1545-1577, bin/encadeado.sh:82-86, app/folha/models.py:467-471)

Eventos processados e avisos confirmados são purgados após sete dias. (app/chamados/reconciliador.py:1543,1740, app/chamados/services/lista_resolver_lavrada.py:407-418)

## 6. Manhã

A chamada direta ao mesmo comando pelo consumidor preservaria o carimbo operacional da manhã. O envelope grava por rotina, empresa e dia. A corrente espera esse arquivo e alarma sua ausência. (bin/cron_run.sh:22-35, bin/encadeado.sh:89-105)

Cadeia: `vigiar_txt_dominio` → `lavrar_retrato_folha` → `vigiar_pausa_export` → `vigiar_retido_calado`. (app/config/crons.py:1760,1800,1824,1831)

O frescor poderá indicar atualização por fato mesmo se a manhã falhar. Ele compara a foto com o fechamento, enquanto o alarme operacional continua pela corrente. A manhã deve efetivamente concluir sua lavra antes de retornar sucesso. (app/folha/retrato_folha.py:1652-1674, bin/cron_run.sh:22-35)

O consumidor tem orçamento de 45 s, quase o tempo de uma foto da empresa 2. (app/chamados/reconciliador.py:1544, x_4_medidas.txt:7)

## 7. Censo de leitores e escritores

- **Escritor único:** app/folha/management/commands/lavrar_retrato_folha.py:77.
- **Leitores diretos:** app/folha/views_retrato.py:202, app/folha/retrato_folha.py:1653, app/folha/vigia_retido_calado.py:59, app/colaboradores/views.py:1142, app/escala/services/cadastro_realidade.py:660.
- **Indiretos:** tela, PDF e raio-X (app/folha/views_retrato.py:306,418,552), Gestão (app/folha/views_gestao.py:261,353,360,367), gaveta (app/colaboradores/views.py:1235), sonda (app/folha/management/commands/sondar_botoes_do_retrato.py:43), cadastro A11 (app/escala/services/cadastro_realidade.py:1112).
- **Hora:** a tela usa a menor hora das empresas selecionadas. O frescor lê `lavrado_em` por empresa/competência. (app/folha/views_retrato.py:211-222, app/folha/retrato_folha.py:1665)
- **Testes:** três consultas constantes (app/folha/tests/test_frescor_do_retrato.py:165), recorte sem consultas extras (app/folha/tests/test_retrato_folha_periodo.py:439), tela sem cálculo (app/folha/tests/test_gestao_folha.py:475,904), escritor único (app/folha/tests/test_retrato_folha_um_derivador.py:60), instante único (app/chamados/tests/test_e3_r3_c15_sem_banco.py:101,231), competência (app/chamados/tests/test_e3_r3_c16_sem_banco.py:96), consumidor (app/ponto/tests/test_o_outbox_celula.py:481,534,565, app/ponto/tests/test_os6_turno_aberto_saida.py:107,125), horários (app/core/tests/test_contract_crons_duracao_horario.py:16,42,75).

## 8. Teto de linhas

Nenhum desenho satisfaz integralmente o aval. Para **e**, estimativa de produto [nao verificado]:

- Recorte e equivalência da janela, 17–40 linhas (app/folha/export.py:953, app/folha/fora_da_folha.py:191, app/folha/retrato_folha.py:1394).
- Fusão ordenada das linhas, 15–25 (app/folha/management/commands/lavrar_retrato_folha.py:67).
- Leitura dos fatos, marca persistente, agrupamento e trava compartilhada, 50–90 (app/chamados/reconciliador.py:1640, app/chamados/management/commands/consumir_eventos_celula.py:18, app/folha/management/commands/lavrar_retrato_folha.py:48).

Total estimado: **82–155 de produto, 180–260 de teste** [nao verificado]. A hora única continua sendo impedimento mesmo no limite inferior. (x_1_aval.txt:14-16, app/folha/management/commands/lavrar_retrato_folha.py:75)

## 9. Perguntas de lei

**0.** O aval já manda retornar ao Ronald quando falta fato importante ou o custo excede 20 minutos. A construção fica parada nesse corte. (x_1_aval.txt:9, CLAUDE.md:274-281, .claude/skills/fila-e-dossie/SKILL.md:32-34)

## 30/12 19:23 · sessao 9f6fc7c7c854 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: revisão da cobrança do recibo | onde: bin/commit_msg.sh [nao verificado]

Nenhum arquivo foi alterado. Testes e defeitos plantados permanecem [nao verificado]. [nao verificado]

## 30/12 19:23 · sessao dc57763d7653 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code | onde: app/chamados/services/resolver_caso.py:176

**T-1 concluída.** Ambos os desvios e comentários foram retirados.

**T-2 confirmada por leitura estática.** `ChamadosConfig.ready()` importa `signals`, que importa `lista_resolver_lavrada`, que carrega `resolver` e `resolver_caso`. Ambos os consumidores também importam `resolver` no topo.

- `app/chamados/apps.py:10`
- `app/chamados/signals.py:16`
- `app/chamados/services/lista_resolver_lavrada.py:23`
- `app/chamados/services/resolver_caso.py:25`
- `app/chamados/services/resolver_lavrado.py:15`

Nenhum carregamento incompatível encontrado. Processos em produção [nao verificado].

**RED estrutural:** `grep -c hasattr` caiu de 1 para 0 em cada arquivo. O mutante que restaura os desvios volta a produzir 1.

**Numstat:** 2 adições, 6 remoções, redução líquida de 4 linhas de produto e zero de teste (`resolver_caso.py:176`, `resolver_lavrado.py:175`). [nao verificado]

Diff entregue na cópia, sem commit e sem execução da suíte. [nao verificado]

## 30/12 19:22 · sessao e4a97beddc2d · - · - · origem=Ronald (tmux)

**5. Persistência e concorrência.** `lavrado_em` guarda o início da rodada, mas um fato pode receber hora antes desse início e confirmar sua transação depois da leitura. A comparação por hora ou pelo maior identificador não garante sua descoberta. Um local persistente existente é `ParametroSistema.valor`, por empresa e chave, armazenando os identificadores e versões observados, confirmados na mesma transação da publicação. Viabilidade e custo ainda estimados. `app/folha/models.py:461`, `app/ponto/portas/celula.py:1726`, `app/chamados/services/lista_resolver_lavrada.py:367`, `app/ponto/models.py:484`, `app/core/models.py:251`.

EventoCelula processado é apagado após sete dias, e AvisoResolver confirmado também. As baixas pertencem aos consumidores atuais. `app/chamados/reconciliador.py:1543,1740`, `app/chamados/services/lista_resolver_lavrada.py:407–418`.

A trava existente é `pg_try_advisory_lock` por esquema, tomada pelo comando consumidor. A manhã usa outro `flock`. O escritor possui unicidade por empresa/competência, mas duas lavras podem sobrescrever-se. A trava compartilhada precisa cobrir leitura, montagem e gravação. O consumidor tem teto de 45 segundos. `app/chamados/reconciliador.py:1544–1577`, `app/chamados/management/commands/consumir_eventos_celula.py:18–23`, `bin/encadeado.sh:82–86`, `app/folha/models.py:467–471`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`.

**6. Manhã.** Chamada interna ao escritor mantém o carimbo e alarme da manhã, desde que não passe pelo envelope do lavrador nem simule sucesso da manhã quando a trava estiver ocupada. O consumidor roda cada minuto. A cadeia lê `vigiar_txt_dominio` → `lavrar_retrato_folha` → `vigiar_pausa_export` → `vigiar_retido_calado`. Carimbo por nome, empresa e dia, somente saídas 0/2, falta de carimbo alarma. `app/config/crons.py:454,1760,1800,1824,1831`, `bin/cron_run.sh:22–35`, `bin/encadeado.sh:89–105`. Frescor pode declarar atualizado após a rodada por fato mesmo com falha matinal, pois mede exclusivamente os carimbos da foto e do fechamento. `app/folha/retrato_folha.py:1652–1674`.

**7. Censo de produção.**

- Escritor único `app/folha/management/commands/lavrar_retrato_folha.py:77`.
- Leitores diretos `app/folha/views_retrato.py:202`, `app/folha/retrato_folha.py:1653`, `app/folha/vigia_retido_calado.py:59`, `app/colaboradores/views.py:1142`, `app/escala/services/cadastro_realidade.py:660`.
- Leitores indiretos tela, PDF, raio-X `app/folha/views_retrato.py:306,418,552`. Gestão da folha `app/folha/views_gestao.py:261,353,360,367`. Gaveta `app/colaboradores/views.py:1235`. Sonda `app/folha/management/commands/sondar_botoes_do_retrato.py:43`. Cadastro A11 `app/escala/services/cadastro_realidade.py:1112`. Vigia retido calado `app/folha/management/commands/vigiar_retido_calado.py:33`. Contador de frescor `app/folha/retrato_folha.py:1694`, sem chamador de produção encontrado.
- Hora exibida é menor hora das empresas selecionadas, sinal constante para todas as pessoas de uma competência. Misturar linhas tornaria essa afirmação incorreta e poderia apagar aviso de desatualização de pessoa não relavrada. `app/folha/views_retrato.py:211–213`, `app/folha/views_gestao.py:324–338`, `app/templates/folha/_gestao_barra.html:6`, `app/folha/retrato_folha.py:1665`.
- Testes `app/folha/tests/test_frescor_do_retrato.py:165` (3 consultas), `test_retrato_folha_periodo.py:439` (sem consultas extras), `test_gestao_folha.py:475,481,904` (leitura sem cálculos, consultas constantes), `test_retrato_folha_um_derivador.py:60–96` (escritor único), `app/chamados/tests/test_e3_r3_c15_sem_banco.py:101,231,238` (instante), `test_e3_r3_c16_sem_banco.py:96` (competência), `app/ponto/tests/test_o_outbox_celula.py:163,209,250,481,505,513,534,565` (baixa, falhas, trava, lote, prazo), `test_os6_turno_aberto_saida.py:107,125` (corte e falha), `app/chamados/tests/test_contract_crons.py:112,238,280,288,340,474,548,614,639`, `app/core/tests/test_contract_crons_duracao_horario.py:16,42,75`.

## 30/12 19:22 · sessao f6fdbbb4e7b3 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: verificação do Code e integração do seletor | onde: bin/suite_impacto_host.sh:471

Diff entregue na cópia, sem commit. [nao verificado]

### Decisões

| Decisão | Implementação |
|---|---|
| H-1 | Ocasião `--pouso` explícita e encaminhada por `--motivo pouso`. `bin/volta_intermediaria.sh:30,76` |
| H-2 | Plano da candidata. Falha ou ausência do seletor executa todos os selos e termina com 71. `bin/suite_impacto_host.sh:411,498` |
| H-3 | Acumula vermelhos e infraestruturas, preservando os tetos. Vermelho vence infra de outro selo. `bin/suite_impacto_host.sh:23,482` |
| H-4 | Cada selo roda isoladamente. O executor externo recolhe seu rc e chama `grava`. Recusa da gravação devolve 71. `bin/suite_impacto_host.sh:487,496` |
| H-5 | Diagnóstico agregado reconhecido pela volta. `bin/suite_impacto_host.sh:499`, `bin/volta_intermediaria.sh:24` |
| H-6 | Contagem de verdes e soma dos rodados e dispensados. `bin/suite_impacto_host.sh:501` |
| H-8 | Deixada fora pelo teto de ferramenta. `bin/volta_intermediaria.sh:61` |

### Teto

Contagem de acréscimos e exclusões pelo `git diff --numstat` contra a BASE.

| Arquivo | + | − | Total |
|---|---:|---:|---:|
| `bin/suite_impacto_host.sh:22` | 45 | 5 | 50 |
| `bin/volta_intermediaria.sh:6` | 4 | 4 | 8 |
| **Ferramenta** | **49** | **9** | **58/58** |
| `bin/tests/test_suite_impacto.py:123` | 55 | 1 | 56 |
| `bin/tests/test_volta_intermediaria_rc.sh:94` | 2 | 2 | 4 |
| **Testes** | **57** | **3** | **60/60** | [nao verificado]

### RED e execução local

- `bin/tests/test_suite_impacto.py` — **93 testes passaram**, incluindo os três novos casos a partir da linha 1086.
- `bin/tests/test_volta_intermediaria_rc.sh` — passou. A asserção da linha 94 agora exige `--pouso` para o motivo correspondente e preserva o contrato do pre-opus.
- Na BASE, os três novos testes e a asserção do motivo pouso falharam pela ausência da nova ocasião. `bin/tests/test_suite_impacto.py:1083`, `bin/tests/test_volta_intermediaria_rc.sh:94`.

### Cinco defeitos plantados

Todos produziram RED em cópias descartáveis durante o ensaio local.

| Defeito | Caso que o detectou |
|---|---|
| Parar no primeiro vermelho | Segundo vermelho ausente. `bin/tests/test_suite_impacto.py:1092` |
| Parar no primeiro timeout | Selos seguintes ausentes. `bin/tests/test_suite_impacto.py:1110` |
| Ignorar a dispensa | Selo dispensado executado. `bin/tests/test_suite_impacto.py:1117` |
| Devolver verde com plano falho | Rc 0 em vez de 71. `bin/tests/test_suite_impacto.py:1121` |
| Recolher rc da saída livre | Resultado forjado no recibo. `bin/tests/test_suite_impacto.py:1093` |

A integração com o seletor e o recibo reais, o tempo da nova bateria e a certificação do Code e do opus permanecem **[nao verificado]**. A bateria completa não foi executada.

## 30/12 19:21 · sessao 46f80c7f13fa · - · - · origem=Ronald (tmux)

O desenho **e** aceita recorte por pessoas com cerca de 12–20 linhas de propagação do filtro [nao verificado]. A equivalência exige preservar a ordem, a fila global, as configurações da empresa e a janela ampliada por férias de outra pessoa. A foto parcial também contraria a hora única da rodada. `app/folha/export.py:858,953,974,1180`; `app/folha/fora_da_folha.py:151,218,242`; `app/chamados/juizes.py:1840`; `app/folha/management/commands/lavrar_retrato_folha.py:75`.

A retenção por espelho lê veredito, célula e vínculo atuais, ignorando os antigos campos do fechamento. Pode liberar antes do recálculo mensal. Cadastro zero, homologação das rubricas e tipo da retenção ainda dependem de campos mensais gravados. `app/folha/export.py:1098,1166,1234,1495,1567`; `app/folha/retrato_folha.py:1362`.

O custo proporcional de 0,092 s por pessoa produziria aproximadamente 4,7–6,4 min/dia pelos fatos brutos de 27–30/12 [nao verificado]. A divisão ignora custos fixos da fila, catálogo e cargas em lote. `app/chamados/juizes.py:1829`; `app/folha/export.py:977`.

A hora única informa a atualização de todas as linhas e participa do aviso de frescor. Avançá-la com linhas antigas pode apagar o aviso indevidamente. `app/folha/views_retrato.py:211`; `app/folha/views_gestao.py:320`; `app/folha/retrato_folha.py:1652`.

## 30/12 19:21 · sessao 1b24b9cb395d · - · - · origem=Ronald (tmux)

Matriz encaminhada ao agente principal, incluindo três famílias comprovadas de lacunas de pertença — código Domínio, rubrica/homologação e isenção de ponto — e os três atos de aprovação/reabertura que não atualizam o carimbo. As lacunas condicionais e a ausência de garantia de recálculo anterior à foto também foram documentadas com referências.

## 30/12 19:20 · sessao b03bfe0a52ea · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação opus | onde: bin/tests/test_selos_pouso.sh:108

Entregues os três arquivos solicitados, sem commit. [nao verificado]

### S-1 a S-9

| Decisão | Implementação |
|---|---|
| S-1 | Base do deploy e diff integral, incluindo renomeações e exclusões. `bin/selos_pouso.py:11-47` |
| S-2 | Dependências exatas, pastas, selo novo e impressão digital. `bin/selos_pouso.py:59-75` |
| S-3 | Alteração nas cinco peças obriga execução inteira. `bin/selos_pouso.py:6,45` |
| S-4 | Envelhecimento da inteira verde após sete dias. `bin/selos_pouso.py:53-56` |
| S-5 | Vermelho em anotação torna o selo obrigatório até revisão da impressão. `bin/selos_pouso.py:66-69` |
| S-6 | Conferência dos resultados, topo, limpeza e gravação atômica. `bin/selos_pouso.py:78-102` |
| S-7 | Cobrança por árvore, elo, base e precedência do vermelho mais recente. `bin/selos_pouso.py:104-114` |
| S-8 | 61 registros com `anota: true`, incluindo os oito sem prova histórica. `bin/tests/test_selos_pouso.sh:105-107` |
| S-9 | Biblioteca padrão e tratamento conservador de erros de leitura. `bin/selos_pouso.py:2-8,124-125` |

### Teto

| Arquivo | Linhas novas | Teto |
|---|---:|---:|
| `bin/selos_pouso.py` | 125 | 125 |
| `bin/tests/test_selos_pouso.sh` | 109 | 110 |
| `bin/selos_pouso.json` | 760 | Isento |

Contagem feita com `git diff --no-index --numstat /dev/null <arquivo>`, pois os três arquivos ainda estão sem registro no índice.

### Mapa de dependências

Oito selos ficaram vigiando `bin/` inteira.

- `test_fonte_unica_antes_do_uso.sh` — `bin/selos_pouso.json:225`
- `test_git_b3_direto.sh` — `bin/selos_pouso.json:233`
- `test_grep_q_sem_sigpipe.sh` — `bin/selos_pouso.json:241`
- `test_hook_stop_borda.sh` — `bin/selos_pouso.json:371`
- `test_orcamento_contexto.sh` — `bin/selos_pouso.json:433`
- `test_parei_estaciona_so_a_obra.sh` — `bin/selos_pouso.json:449`
- `test_raia_declarada_no_estado.sh` — `bin/selos_pouso.json:515`
- `test_verificador_grava_so_laudo.sh` — `bin/selos_pouso.json:724`

Nenhum dos 61 candidatos ficou fora do mapa. `bin/tests/test_selos_pouso.sh:105`

As impressões foram geradas com `PYTHONDONTWRITEBYTECODE=1 python3 -`, usando:

```python
for nome, reg in v['selos'].items():
    reg['impressao'] = hashlib.sha256(
        (Path('bin/tests') / nome).read_bytes()
    ).hexdigest()
```

### Teste local [nao verificado]

O RED inicial apresentou `ModuleNotFoundError: No module named 'selos_pouso'`. Após a construção, a execução terminou com rc 0 e 121 linhas `OK`. `bin/tests/test_selos_pouso.sh:8-108`

```text
OK: mapa real test_vigia_logins_sem_sobreposicao.sh
OK: mapa real test_vigia_sem_veredito.sh
OK: mapa real test_volta_intermediaria_rc.sh
test_selos_pouso: OK
```

[Saída completa do teste](/tmp/tmp.2RXqNMinoh/saida_selos_pouso.txt) [nao verificado]

### Oito defeitos plantados

Cada alteração isolada, executada numa cópia temporária da ferramenta, retornou rc 1.

| Defeito | Caso que apresentou RED |
|---|---|
| Trocar `--no-renames` por `--find-renames` | Duas pontas e apagado — `bin/tests/test_selos_pouso.sh:66` |
| Ignorar impressão divergente | Impressão velha no comboio seguinte — `:68` |
| Retirar a obrigação por mudança de porta | Mudou executor — `:94` |
| Trocar `>` por `>=` no prazo | Idade inteira de sete dias — `:58` |
| Aceitar resultado repetido | Resultado repetido — `:72` |
| Ignorar a árvore na cobrança | Outra árvore — `:77` |
| Aceitar recibo vermelho | Vermelho mais novo vence verde — `:87` | [nao verificado]
| Retirar a guarda do vermelho em anotação | Vermelho que dispensaria fica obrigatório — `:88` |

A certificação oficial, a integração com a parte 2 e a medição dos dois pousos continuam **[nao verificado]**.

## 30/12 19:16 · sessao 5a022b038bb6 · ACABAMENTO-DO-LAUDO-3012 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: dossie apos RETRATO-POR-EVENTO | onde: CLAUDE.md:255 [nao verificado]

- **(1) Busca junto — verde.** A emenda respeita o corte anterior e os filtros aceitos pela Resolver (app/docs/CORTES.md:3832; app/chamados/views_resolver.py:122).
- **(2) Vazio — verde.** Reutiliza o caminho existente de ver todos (app/chamados/views_resolver.py:465).
- **(3) None — verde.** Preservar a marca dispensada na fonte respeita L-001 e L-002 (app/escala/utils.py:1377; app/escala/utils.py:1207).
- **(4) Palavras — verde.** A formatação na apresentação preserva a foto gravada (app/docs/CORTES.md:712).
- **Entrada e rito — verde.** Teto, RED, mão única, verificação final e deploy compatíveis (CLAUDE.md:163,277; .claude/skills/raias-e-pouso/SKILL.md:19).

**Observações**

1. A referência do botão Resolver nesta cópia é app/templates/chamados/painel_gestao.html:613.
2. Provar o vazio também após troca dinâmica de filtros (app/templates/chamados/partials/_js_resolver.html:155).
3. A causa no caso real do laudo e sua ocorrência nos demais leitores seguem [nao verificado].
4. Cobrar e Abrir também têm rótulos em app/folha/retrato_folha.py:1154.
5. O brief deve fechar o censo e os selos de tela devem cobrir ambas as cascas (.claude/skills/fila-e-dossie/SKILL.md:34; .claude/skills/front-ui/SKILL.md:16).
6. Arquivo literal separado, registro da obra no BACKLOG e situação do c60 [nao verificado].

## 30/12 19:15 · sessao 153b9839e0f4 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: dossie Codex | onde: .claude/skills/fila-e-dossie/SKILL.md:34

1. Gatilho por fato e consumidor existente respeitam a proibição de cron periódico de relavra. app/docs/BACKLOG.md:1716; app/config/crons.py:454
2. Escritor único, competência e empresa respeitam o desenho vigente. app/folha/management/commands/lavrar_retrato_folha.py:77
3. Preservar a corrente da manhã e seus alarmes atende à regra de encadeamento. bin/cron_run.sh:22
4. Hora e aviso são compatíveis com a apresentação aprovada em 29/12. app/docs/CORTES.md:3776
5. As quatro emendas resolvem os conflitos anteriores. app/docs/PROMPTS.md:1341,2014,2025; app/docs/CORTES.md:3052
6. Dossiê, teto, ordem e divisão Codex/opus respeitam as regras vigentes. CLAUDE.md:255,277,331
7. Rito de verificação, comboio, certificação e pouso compatível. app/docs/CORTES.md:4066; .claude/skills/cura-e-selos/SKILL.md:50; app/docs/LEIS.md:135
8. Observação 1. Aval lido pelo anexo. Arquivo literal na cópia [nao verificado]. Há registro histórico do censo anterior. app/docs/RELATO-ARQUIVO.md:47173
9. Observação 2. Os 603 colaboradores informados ainda precisam de estratificação conforme a regra de entrada. CLAUDE.md:264
10. Observação 3. EventoCelula não guarda empresa nem competência. O dossiê precisa fechar esse recorte e a cobertura dos avisos. app/escala/models.py:2141; app/chamados/services/lista_resolver_lavrada.py:367
11. Observação 4. A trava precisa cobrir também a concorrência com a rodada da manhã. app/folha/management/commands/lavrar_retrato_folha.py:77
12. Observação 5. O consumidor já tem teto de 45 segundos. Custo atual, volume diário e cumprimento dos 15 minutos [nao verificado]. app/chamados/reconciliador.py:1544
13. Observação 6. A ordem entre recálculo gravado e nova foto precisa ser provada no dossiê. app/chamados/reconciliador.py:1700; app/folha/retrato_folha.py:1665

## 30/12 19:10 · sessao 7f7a2d5df50e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code e Opus | onde: app/chamados/services/acoes_chamado.py:63

**RED — BASE (rc 1)**

```text
select_for_update: total=95 sob_atomic=93 arquivos=39 VIOLACAO=2
  VIOLA chamados/services/acoes_chamado.py:351::_quadro_gps
  VIOLA chamados/services/acoes_chamado.py:62::reler_chamado_vivo
```

**Depois (rc 0)**

```text
select_for_update: total=95 sob_atomic=95 arquivos=39 VIOLACAO=0
```

Verificador executado nos dois estados (`bin/atomicidade_da_porta.py:97`).

- Posto travado dentro do `atomic` (`app/chamados/services/acoes_chamado.py:63`).
- Alertas materializados dentro do `atomic` (`app/chamados/services/acoes_chamado.py:354`).
- Transação externa do ato preservada (`app/chamados/views_resolver.py:697`). Duração efetiva das travas em banco [nao verificado].

**Mutante:** remover os dois blocos `atomic`, mantendo suas leituras. A BASE demonstra o RED correspondente.

**Conta do diff:** 7 adições + 2 remoções = **9 linhas de produto, 0 de teste** (`app/chamados/services/acoes_chamado.py:62` e `:353`). Diff entregue na cópia, sem commit.

## 30/12 19:06 · sessao 26695a7f6261 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: achado | bloqueia 3 | proximo: completar as medidas das viradas | onde: x_5_cliente.py:39-43, x_5_ensaio.sh:64-67,144-158

**CAMINHO, EM ORDEM**

1. Montagem por ID com builder clássico e bibliotecas da imagem de três meses atrás: funcionamento [nao verificado]. x_5_ensaio.sh:47,99-104.
2. O healthcheck do Postgres pode passar durante a inicialização temporária pelo socket local, antes de aceitar TCP. x_5_ensaio.sh:110-112.
3. A criação do cliente prevê criação automática do schema e suas migrations. Os limites são 832 MiB para a semente e 640 MiB para o banco. Duração e consumo real [nao verificado]. app/tenants/models.py:21, app/tenants/test_isolamento.py:20, x_5_ensaio.sh:110-112.
4. Os campos da semente conferem, inclusive a senha sem troca obrigatória e o login textual. app/colaboradores/models.py:265-267,353-355,1034-1074, app/core/identifiers.py:81-94.
5. O login do aplicativo aceita os campos enviados e retorna `tokens.access`. app/api/views_core.py:199-245.
6. A batida de 45 horas atrás cabe na janela de 48 horas. Os seis minutos entre pedidos superam a trava de repetição. app/api/hora_do_aparelho.py:138-146, app/api/views_core.py:534-548, app/ponto/registro_batida.py:56-62.
7. `/health/` devolve o schema esperado. A versão é carimbada pelo middleware do ensaio. app/core/views.py:1303-1306, x_5_semente.py:4-9.
8. Caddy em `:80` com `auto_https off`, DNS interno e cópia dos estáticos por tar: funcionamento efetivo [nao verificado]. x_5_ensaio.sh:107-108,118-128.
9. O comando longo pode terminar enquanto B ainda está subindo. Nesse caso a linha 141 encerra o ensaio antes da troca. x_5_ensaio.sh:138-143.
10. Apenas A roda migrations. Uma B com migrations pendentes pode passar pelo portão sem ter seu banco preparado. x_5_ensaio.sh:112-113,140, x_5_semente.py:15-20.

**OS TRÊS BLOQUEIOS DA MEDIDA**

- **1. Medidas das viradas.** Falhas e misturas são somadas pelo ensaio inteiro. Memória e disco também têm um pico geral. Os segundos incluem preparação, recarga e confirmação. Faltam os números separados de ida e volta. x_5_cliente.py:39-43, x_5_ensaio.sh:31,65-67,139-146.
- **2. Estáticos.** Só A é conferida depois de sair. O manifesto ainda contém referências sem versão que escapam da expressão de captura da página. app/static/manifest.json:12,18, x_5_cliente.py:47-49, x_5_ensaio.sh:144-146.
- **3. Resultado interrompido.** Falha em `probe`, `ack`, `wait` ou timeout encerra pelo `set -e`. O resultado recebe o código e a etapa, mas perde a consolidação dos pedidos já feitos. x_5_ensaio.sh:2,16-37,60,141-157.

O contador de mistura aceita A ou B durante a transição, evitando falso positivo pela chegada de uma resposta iniciada antes da troca. Contudo, também aceita tela servida por A e batida por B durante toda essa janela. Divergências entre os dois cabeçalhos e o marcador HTML são detectadas. x_5_cliente.py:56-63.

Os três defeitos plantados têm as recusas previstas por leitura, códigos 32, 33 e 31. Resultado efetivo [nao verificado]. x_5_semente.py:12-20, x_5_ensaio.sh:148-154.

**TROCAS PONTUAIS**

- x_5_ensaio.sh:111 — `again docker exec pele-db pg_isready -U pele -d pele` → `again docker exec pele-db pg_isready -h pele-db -U pele -d pele`. Confere prontidão TCP.
- x_5_ensaio.sh:138 — `time.sleep(90); assert` → `time.sleep(90); exec("while not Path(\"/tmp/trocou\").exists(): time.sleep(1)"); assert`. Mantém o comando longo vivo até a troca.
- x_5_ensaio.sh:141 — `route b reload; phase b "$vb"` → `route b reload; docker exec pele-core-a touch /tmp/trocou; phase b "$vb"`. Libera o comando após a recarga.
- x_5_ensaio.sh:140 — `probe pele-ui-b:8000 pele-core-b:8000 "$vb" >/dev/null` → `probe pele-ui-b:8000 pele-core-b:8000 "$vb" > "$d/estaticos-b"`. Guarda os estáticos da página B.
- x_5_ensaio.sh:146 — após `heavy docker stop -t 40 pele-core-b pele-ui-b`, inserir `docker exec -i pele-cliente python cliente.py old < "$d/estaticos-b" || bad=1`. Confere a retenção na volta.
- x_5_ensaio.sh:113 — antes de `exec gunicorn` na casca core, inserir `python manage.py migrate_schemas --tenant --check;`. Barra candidata com migration pendente, conforme a porta existente em bin/deploy.sh:166.

**TEMPO E TETO**

- Há pelo menos 98 segundos de esperas explícitas, além das duas montagens, migrations, inicializações e requisições. Duração total [nao verificado]. x_5_ensaio.sh:104,112,135,138.
- O corte é de 23 minutos e inclui as montagens. Pode interromper antes das medidas finais. x_5_ensaio.sh:64,71.
- Com os dois pares de cascas ativos, o teto conjunto é **4.288 MiB**, incluídos banco, Caddy e cliente. Consumo efetivo [nao verificado]. x_5_ensaio.sh:110,113,128-129.
- Os anexos somam 261 linhas. Restam nove até o teto autorizado. As trocas pontuais ajudam, mas ainda é preciso resolver os três bloqueios de medição. x_5_ensaio.sh:158, x_5_cliente.py:64, x_5_semente.py:39, x_7_aval_novo.txt.

## 30/12 19:06 · sessao 6e6749c4c967 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: revisão do contrato de execução e recibos | onde: bin/suite_impacto_host.sh:49

Nenhum arquivo foi alterado e nenhum teste foi executado. A implementação e a certificação de H-1 a H-9 permanecem pendentes [nao verificado]. [nao verificado]

## 30/12 19:06 · sessao 6ae7d8b3f5ea · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: revisar a implementação autorizada | onde: bin/suite_impacto_host.sh:49-68

Nenhuma alteração foi realizada. Implementação, RED, testes e contagem do diff permanecem [nao verificado]. [nao verificado]

## 30/12 19:06 · sessao 435ff246e81d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/chamados/tests/test_resolver_texto_em_portugues.py:12

**Construção entregue na cópia, sem commit.** [nao verificado]

### X-1 a X-5

- **X-1.** Fonte única para os dois textos autorizados nas quatro apresentações, preservando o texto da disputa. `resolver.py:270,288`, `resolver_caso.py:177`, `resolver_lavrado.py:176`.
- **X-2.** Aviso restrito ao crivo do relógio, com menção a Outro horário condicionada ao ato disponível. `resolver_caso.py:131-136`.
- **X-3.** `resolver.py` não pede nomes novos. `resolver_caso.py` e `resolver_lavrado.py` consultam opcionalmente `resolver.texto_do_chamado`, preservando o fallback caso o módulo carregado seja da versão anterior. `resolver_caso.py:25,177`, `resolver_lavrado.py:176`.
- **X-4.** `subcategoria` incluída na consulta existente. `resolver_lavrado.py:70`.
- **X-5.** Testes com `Cena`, cobrindo as quatro apresentações, disputa, acervo, 07:00, 00:00, disputa fechada e outros avisos. `test_resolver_texto_em_portugues.py:12,53`. [nao verificado]

### Conta de linhas

| Arquivo | Entram | Saem |
|---|---:|---:|
| `resolver.py:270` | 11 | 1 |
| `resolver_caso.py:131` | 11 | 4 |
| `resolver_lavrado.py:70` | 4 | 2 |
| `test_resolver_texto_em_portugues.py:1` | 80 | 0 |

**Produto: 26/40. Testes: 80/90.** Arquivo novo contabilizado com `git diff --no-index --numstat`. [nao verificado]

### RED e cinco mutantes para o Code

| Defeito a plantar | Asserção que deve cair |
|---|---|
| Apagar a tradução de `nunca_bateu` | Teste das quatro apresentações, linhas 36, 40 e 45 | [nao verificado]
| Apagar a tradução de `turno_aberto_24h` | Mesmo teste, linhas 36, 40 e 45 | [nao verificado]
| Retirar `subcategoria` da consulta | Teste do campo diferido, linha 50 | [nao verificado]
| Apagar a tradução do crivo | Comparação do aviso, linha 70 |
| Mencionar Outro horário incondicionalmente | Comparação do aviso com disputa fechada, linha 70 |

Na BASE, os RED esperados são as comparações das frases antigas com as autorizadas e do detalhe técnico com o aviso em português. `test_resolver_texto_em_portugues.py:36,40,45,70`.

Sintaxe dos quatro arquivos conferida por AST. RED, mutantes e suíte **[nao verificado]**, conforme o rito. [nao verificado]

## 30/12 19:05 · sessao 15c87fc9c8e6 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: achado | bloqueia 4 | proximo: corrigir e reconferir | onde: x_5_ensaio.sh:52-70

### Conferência dos comandos Docker

| x_5_ensaio.sh | Comando | Veredito |
|---|---|---|
| :13-14 | `ps`, `container inspect`, `image ls` | Seguro, somente leitura. A fotografia das imagens perde as etiquetas. |
| :23,25 | `inspect` | Seguro, confere o proprietário. |
| :26 | `container rm -f` | Protegido pela etiqueta, mas consulta e remoção são operações separadas. |
| :26 | `image rm --no-prune` | Preserva imagens-pai e camadas compartilhadas referenciadas pela casa. |
| :26 | `network rm`, `volume rm` | Protegidos pela etiqueta; mesma ressalva de concorrência. |
| :42,44 | `info`, `container inspect` | Somente leitura. |
| :45 | `ps`, `image ls`, `network ls`, `volume ls` | Somente leitura; detecta nomes anteriores. |
| :47-50 | `image inspect` | Preserva as três imagens de origem; falha de inspeção pode passar nas linhas 49-50. |
| :55 | `inspect` | Verifica ausência, mas não reserva o nome. |
| :57 | `run` | Nome próprio, etiqueta, sem download, sem porta publicada. Depende da propriedade da rede e dos volumes. | [nao verificado]
| :65-66 | `ps`, `stats` | Somente leitura, limitado pela etiqueta. |
| :101 | `build` | Etiquetas `pele/a` e `pele/b`; pode sobrescrever etiqueta concorrente. Rede do RUN desabilitada. |
| :102 | `image inspect` | Somente leitura. |
| :107-108 | `network create`, `inspect` | Criação própria pretendida. `Internal` sozinho não comprova isolamento do host. |
| :109 | `volume create` | **Risco.** Docker pode devolver volume preexistente com o mesmo nome. |
| :111,114-117 | `exec` | Alvos do ensaio, sujeitos à propriedade dos nomes. |
| :118 | `exec`, `cp`, `cp` | Cópia de estáticos entre contêineres do ensaio. |
| :122-125 | `cp`, `exec`, `exec`, `exec` | Configuração e recarga exclusivamente no `pele-caddy`, se próprio. |
| :130,132,135 | `exec` | Inicialização, cliente e morte de worker dentro do ensaio. |
| :138-139,141-142 | `exec` | Comando longo e verificações dentro do ensaio. |
| :143 | `stop` | Para os dois nomes A, sem conferir novamente a propriedade. |
| :144 | `exec` | Cliente do ensaio. |
| :145 | `start` | Religa os dois nomes A, sem conferir novamente a propriedade. |
| :146 | `stop` | Para os dois nomes B, mesma ressalva. |
| :148,150-151,153 | `exec` | Defeitos plantados dentro dos contêineres próprios, condicionados à propriedade. |
| :154 | `cp`, `cp` | Copia arquivos da área do ensaio. |
| :155-157 | `exec`, `exec`, `exec` | Encerramento e contagem dentro do ensaio. |

### Quatro bloqueantes

1. **Propriedade e interrupção.** Os nomes diferem dos da produção e variáveis vazias são barradas em parte por `set -u` e `reg`. Porém, a trava é por diretório, os nomes são fixos e existe intervalo entre inspeção e criação. SIGKILL ou queda pode deixar recursos e operações do daemon em andamento. A próxima rodada recusa os nomes restantes. A limpeza pode devolver 75 mesmo com erro. (x_5_ensaio.sh:2,6,19-40,45-57,101,107-109)
2. **Isolamento e credenciais.** Os containers recebem senhas inventadas, sem bind da casa. O banco publicado da produção está no loopback, mas o Caddy publica 80/443 no host. Alcance pelo gateway da rede interna [nao verificado]. O cliente Docker pode ler sua configuração habitual, inclusive proxies. A imagem-base usa `COPY . .` e seu ambiente e conteúdo reais [nao verificado]. O `.dockerignore` de `app/` não governa o contexto `$p`. (x_4_compose.txt:16-17,60-62; x_5_ensaio.sh:10-11,73-77,99-109; app/Dockerfile:40; app/.dockerignore:11-22) [nao verificado]
3. **Prioridade da máquina.** O monitor pede saída 75 quando encontra ocupação. `pgrep` não casa normalmente com o próprio roteiro, mas pode casar com o lançador local de uma suíte remota. Pode perder chamadas locais por outro caminho. A casa já identifica ocupação por trava, inclusive fila. A reserva `vm_reservada` e a coordenação com todos os lançadores [nao verificado]. Falta garantir a entrega da máquina após a limpeza. (x_5_ensaio.sh:52-69; bin/trava_teste.sh:11-22,235-275; bin/suite.sh:827,888; bin/sombra_trava.sh:2-14; bin/suite_impacto_host.sh:16-55; eval/noturno.py:56-83)
4. **Recursos.** Os limites simultâneos dos contêineres somam **4.288 MiB**, nos processadores 4-7, corretamente separados de 0-3. Trabalho do host e daemon pode consumir outros processadores. O disco raspado mostra 241G usados e 74G disponíveis: a fórmula considera 315G, permitindo aproximadamente 11G adicionais, contra 21G pelo total bruto de 328G. É conservadora pelo total bruto e a reserva inicial de 8 GiB cabe. Porém, é previsão sem teto de escrita. O intervalo de amostragem e uma operação longa permitem ultrapassar 80%. (x_2_maquina.txt:39-45,53-56; bin/recursos.sh:39-41; x_5_ensaio.sh:53-70,101,110-149)

### TROCAS

- **x_5_ensaio.sh:5** — antigo `cd "$(dirname "$0")"` → novo `cd -P -- "$(dirname "$0")"; [[ $PWD == /home/ronald/saas-hasner/logs/CONSTRUTOR-FORA-DA-VPS/pele ]] || exit 2`. Evita rodar em outra pasta e perder a exclusão mútua.
- **x_5_ensaio.sh:11** — antigo `unset DOCKER_CONTEXT` → novo `unset DOCKER_CONTEXT DOCKER_TLS_VERIFY DOCKER_CERT_PATH; mkdir -m 700 "$d/docker"; export DOCKER_CONFIG="$d/docker"`. Evita usar configuração Docker habitual.
- **x_5_ensaio.sh:14** — antigo `snapi() { docker image ls -aq --no-trunc | sort -u; }` → novo `snapi() { docker image ls -a --no-trunc --format '{{.Repository}}:{{.Tag}} {{.ID}}' | sort -u; }`. Detecta perda ou troca de etiqueta.
- **x_5_ensaio.sh:13** — antigo `{{.Id}} {{.Name}} {{.State.StartedAt}}` → novo `{{.Id}} {{.Name}} {{.Image}} {{.State.Status}} {{.State.StartedAt}}`. Detecta parada e troca de imagem.
- **x_5_ensaio.sh:49** — antigo `[[ -z $(docker image inspect "$base" --format '{{range $k,$v := .Config.Volumes}}{{$k}}{{end}}') ]]` → novo `vols=$(docker image inspect "$base" --format '{{range $k,$v := .Config.Volumes}}{{$k}}{{end}}'); [[ -z $vols ]]`. Impede aceitar inspeção que falhou.
- **x_5_ensaio.sh:109** — antigo `docker volume create --label "$owner" "$n"` → novo `docker volume create --label "$owner" "$n"; [[ $(docker volume inspect "$n" --format '{{index .Labels "pele.run"}}') == "${d##*/}" ]]`. Recusa reutilização de volume alheio.
- **x_5_ensaio.sh:34** — antigo `if ((erro && rc!=75));` → novo `if ((erro));`. Impede apresentar limpeza defeituosa como saída normal 75.
- **x_5_ensaio.sh:35** — antigo `rm -rf -- "$d"` → novo `((erro)) || rm -rf -- "$d"`. Preserva o inventário para recuperação.
- **x_5_ensaio.sh:70** — antigo `guard 8388608` → novo `taskset -pc 4-7 "$$" >/dev/null; guard 8388608`. Restringe o trabalho do lançador e seus filhos; o daemon permanece separado.

As trocas reduzem o risco, mas ainda é necessário fechar a propriedade por identidade, a recuperação após queda, o isolamento do host, a prioridade da fábrica e o limite de disco. **Ensaio ainda sem verde.** (x_5_ensaio.sh:16-70,99-109) [nao verificado]

## 30/12 19:05 · sessao b81562477e9b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: encaminhar a implementação dos controles de pouso para revisão autorizada | onde: bin/suite_impacto_host.sh:68

Posso ajudar a especificar e revisar os contratos de execução, contagem e recibo. Nesta rodada, nenhuma alteração foi aplicada aos scripts ou testes [nao verificado]. [nao verificado]

H-1 a H-9 permanecem pendentes. Não executei testes nem alterei a cópia. [nao verificado]

## 30/12 19:04 · sessao 601423e51a81 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: construir e verificar os tres arquivos | onde: bin/selos_pouso.py [nao verificado]

A construção e os testes permanecem pendentes. Nenhuma alteração foi realizada. [nao verificado]

## 30/12 19:04 · sessao 3a338d97c71c · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e opus verificar | onde: app/chamados/services/acoes_chamado.py:35

Cura escrita na cópia, sem commit. Execução da suíte e dos mutantes [nao verificado]. [nao verificado]

## G-1 a G-6

- **G-1.** Assinatura única do quadro inteiro, construída com os objetos apresentados na gaveta. `app/chamados/services/acoes_chamado.py:341`, `app/chamados/services/resolver_caso.py:425`.
- **G-2.** Posto, colaborador e alertas protegidos até a decisão. Uma transferência durante a espera exige nova abertura. `app/chamados/services/acoes_chamado.py:55`, `app/chamados/services/fio.py:978`.
- **G-3.** Frase histórica compartilhada pela tela, nota e duas auditorias. `app/chamados/services/acoes_chamado.py:335`, `app/chamados/services/acoes_chamado.py:405`.
- **G-4.** Sem batidas de pé, sobra Responder e encerrar. Aceite direto é recusado e o encerramento reconfere a ausência. `app/chamados/services/resolver_caso.py:439`, `app/chamados/services/fio.py:989`, `app/chamados/services/fio.py:1294`.
- **G-5.** `resolver_caso` e `fio` acessam `_quadro_gps` pelo módulo já importado. Os demais imports usam símbolos existentes de `colaboradores.models` e `ponto.services.geofence`. `app/chamados/services/acoes_chamado.py:60`, `app/chamados/services/acoes_chamado.py:343`.
- **G-6.** Testes escritos com controle do quadro intacto, relógio fixo e segunda conexão. `app/chamados/tests/test_resolver_atos.py:225`, `app/chamados/tests/test_resolver_atos.py:529`.

## Ordem das travas

Posto → Colaborador → Disputa → Chamado → Alertas por PK → Batida na recusa.

A porta global reserva também a etapa Pergunta quando solicitada. `app/chamados/models.py:3264`, `app/chamados/services/acoes_chamado.py:62`, `app/chamados/services/acoes_chamado.py:351`, `app/ponto/registro_batida.py:354`.

Nos escritores examinados, a edição do posto precede a atuação sobre o colaborador, e a edição da batida trava primeiro o colaborador. O reconciliador de alertas escreve somente o carimbo do alerta. A ordem interna das linhas do seu UPDATE em lote permanece [nao verificado]. `app/colaboradores/services/feriado_do_posto.py:348`, `app/ponto/services/flip_batida.py:30`, `app/ponto/management/commands/reconciliar_alertas_geofence.py:52`.

## Seis defeitos a plantar

| Mutante | Teste e RED esperado | [nao verificado]
|---|---|
| 1. Voltar à assinatura dos IDs de pé | `test_resolver_atos.py:225` — o ato sobre quadro alterado retorna sucesso. |
| 2. Omitir a frase histórica na tela ou na trilha | `test_resolver_atos.py:305` — falha a conferência da frase. |
| 3. Oferecer aceite com zero batidas | `test_resolver_decide.py:619` — falha a lista de atos esperados. |
| 4. Remover a guarda do aceite direto | `test_resolver_atos.py:246` — o POST vazio retorna sucesso. |
| 5. Remover a reconferência ao encerrar | `test_resolver_atos.py:246` — encerra após a devolução da batida. |
| 6. Retirar a trava do posto ou do alerta | `test_resolver_atos.py:529` — a segunda conexão consegue alterar a linha. |

## Apetite

Contagem conferida por `git diff --numstat` contra `03d1f1b5b8bbbac66e43c0db2fc2432d75bb15b2`.

| | Entradas | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 156 | 165 | 9 |
| Testes | 220 | 220 | 0 | [nao verificado]

`git diff --check` e análise sintática dos cinco arquivos Python passaram. Certificação funcional pelo Code e pelo opus [nao verificado].

**PERGUNTAS DE LEI: 0**

## 30/12 19:02 · sessao bd5cab36f1c1 · RESOLVER-CONFIRMAR-DIZ-QUANTAS · leitura · origem=Code

RESUMO: verde | proximo: construir aviso das outras respostas prontas | onde: app/chamados/services/resolver_caso.py:124

**1. MEDIDA — produção, 30/12**

- 85 de 2.033 perguntas com Confirmar em caso aberto (4,18%), distribuídas por 52 chamados, 11 disputas e 11 colaboradores. Denominador de chamados distintos [nao verificado].
- Respostas adicionais por clique: 24 levam 1, 25 levam 2, 14 levam 3, 8 levam 4 e 14 levam 13. Fonte: `CONTA` da sonda anexada.
- Motivos do Confirmar: `orfao_14h` 27, `batida_fora_escala_grave` 18, `intervalo_saida` 16, `saida_sem_entrada` 13, `intervalo_volta` 11. Fonte: linhas `LEVA` anexadas.
- As outras respostas estão validadas há 21–110 dias: órfão 50–110, saída sem entrada 83–93, intervalo 84–93, foto ausente 46–48, batida fora da escala 21–37. Fonte: sonda anexada. Tentativas anteriores de gravação [nao verificado].
- Há ainda 28 de 822 Confirmar fora de caso aberto. A sonda terminou com ERROS 0.
- O resultado é compatível com `perguntas_prontas_da_disputa` (app/chamados/services/materializacao.py:2450). O fonte `s.py` não está na cópia. Sua chamada efetiva [nao verificado].
- A sonda mede candidatas, sem demonstrar gravações realizadas, efeitos do par ou do fecho. Nas linhas com total 13, somente 12 outras aparecem discriminadas.

**2. CONJUNTO**

- O Confirmar da gaveta chama a validação integral da disputa (app/chamados/services/fio.py:1112; app/chamados/services/acoes_disputa.py:37; app/chamados/services/validacao.py:914).
- A fila canônica contém perguntas da mesma disputa, respondidas com ou sem texto, validadas e ainda sem materialização (app/chamados/services/materializacao.py:2445–2458).
- Para horários, a principal passa primeiro pela porta. `_validar_o_par` pode validar e gravar a outra metade ainda não validada, atomicamente (app/chamados/services/validacao.py:682–709,884–890).
- As irmãs confirmadas são a eleição reconferida sob trava, usada pelo plantio (app/chamados/services/materializacao.py:2421–2442,221–223).
- Uma pronta pode sofrer recusa, bloqueio de competência ou já ter sido gravada pela irmã durante o laço (app/chamados/services/materializacao.py:2197–2250,2558–2565).
- Ao final, a disputa pode fechar e alcançar outras pendências aprovadas pelo juiz (app/chamados/services/materializacao.py:2360–2381,2578–2594).
- Frase proposta: **“Confirmar também pode tentar gravar 2 respostas já validadas desta disputa: 21/12 e 23/12.”** O “pode” é necessário. A fila pode mudar entre tela e escrita (app/chamados/services/validacao.py:858–914).
- Excluir a pergunta principal pelo PK. Contar perguntas; apresentar dias distintos. Usar `_dia_de_turno_da_pergunta`, que devolve `None` inclusive para conversa (app/chamados/juizes.py:373–377).

**3. ONDE**

- Inserir dentro do `if pode_validar_pergunta_no_fio`, imediatamente após os dois ramos, antes da linha 124. Acrescentar ao `aviso` existente (app/chamados/services/resolver_caso.py:112–124).
- Excluir eventual aceite de folga pela guarda existente: esse ramo retorna antes do plantio coletivo (app/chamados/services/validacao.py:515–517,817–819).
- A gaveta já renderiza `aberto.aviso` antes dos botões (app/templates/chamados/partials/_resolver_pessoa.html:138).
- Regularizar disputa já informa quantidade e dias, usando o mesmo inventário de prontas (app/chamados/services/resolver_caso.py:383–390; app/templates/chamados/partials/_resolver_pessoa.html:201).
- Aplicar hora da conversa também chega à validação coletiva, mas mostra apenas a proposta (app/chamados/services/declaracao_texto.py:770; app/templates/chamados/partials/_resolver_pessoa.html:202).
- Confirmar todas as respostas apresentadas já traz aviso genérico sobre gravações adicionais (app/templates/chamados/partials/_resolver_pessoa.html:163–164).

**4. LEITORES E TESTES** [nao verificado]

- `_da_pergunta` tem um chamador, `do_caso`, na abertura da gaveta (app/chamados/services/resolver_caso.py:426; app/chamados/views_resolver.py:544).
- A lista lavrada persiste `frase_calculada` e referências, sem o `aviso` da gaveta (app/chamados/services/lista_resolver_lavrada.py:158–181).
- `test_selo_performance` não mede essa gaveta. Uma consulta adicional constante afeta a leitura da pergunta escolhida. Conferir igualdade 1×9 casos e teto de 75 consultas (app/chamados/tests/test_resolver.py:629–652; app/chamados/tests/test_resolver_decide.py:458–478). Contagem executada [nao verificado].
- Textos atuais protegidos: aviso sem resposta, rótulo Confirmar e confirmação implausível (app/chamados/tests/test_resolver_decide.py:554,581,602–604). Frases compartilhadas de horário (app/chamados/tests/test_ui_resposta_diz_o_que_e.py:130–186).
- A quantidade da regularização já tem teste próprio (app/chamados/tests/test_resolver_mais_fio.py:119–134).

**5. ENTRADA-DE-OBRA**

- A escrita já existe. Falta o aviso, que cabe na saída existente e reutiliza o seletor canônico. Nenhum juiz novo necessário (CLAUDE.md:260–275; app/chamados/services/materializacao.py:2450–2458).
- Cabe no teto de 20 linhas de produto, 40 de teste e uma volta, por estimativa. Implementação [nao verificado]. [nao verificado]

**6. CASOS DE TESTE PROPOSTOS** (app/chamados/services/materializacao.py:2450–2458; app/chamados/services/resolver_caso.py:112–124)

- Nenhuma outra: aviso atual.
- Uma: “Confirmar também pode tentar gravar 1 resposta já validada desta disputa: 21/12.”
- Duas em dias diferentes: “Confirmar também pode tentar gravar 2 respostas já validadas desta disputa: 21/12 e 23/12.”
- Duas no mesmo dia: mesma frase, terminando em “21/12.”
- Uma sem dia: frase singular, terminando em “sem dia identificado.”
- Outra disputa da mesma pessoa: aviso atual.
- Outra já materializada: aviso atual.
- Repetir com Confirmar assim mesmo e verificar ausência do acréscimo quando não há formulário de validação.

**7. PERGUNTAS DE LEI: 0.** O aviso descreve as candidatas presentes na leitura, conforme o seletor existente (app/chamados/services/materializacao.py:2450–2458). Nenhuma alteração de escrita requerida.

_8938 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
