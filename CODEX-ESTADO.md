# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 01:23** · publicado em **12/12/2026 01:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 01:23 · sessao fb32419a5462 · - · - · origem=Ronald (tmux)

São 19 chamadas em 14 funções, de 12 arquivos. A varredura reconhece `atomic` na própria função ou em um `with` que contém a chamada. Os caminhos externos via chamador, o contexto condicional de fechamento e a avaliação de queryset não entram na análise. O anexo prova falha estática. Erro em produção, colaboradores/dias afetados e dinheiro exportado incorretamente ficam [nao verificado]. `bin/atomicidade_da_porta.py:28-35,67-80`, `CLAUDE.md:220-225`.

| Origem | Cobertura observada e cura |
|---|---|
| `app/chamados/models.py:3150::PerguntaDisputa.trava_na_ordem` | Cinco chamadas, em `:3178`, `:3194`, `:3203`, `:3216`, `:3220`. `atomic` na função, mantendo o requisito de transação externa, o retrato de HE primeiro e a ordem C → D → Ch → P. A trava e o registro precisam sobreviver até o commit do ato. Não redistribuir as consultas, pois a catraca exige o sítio único. `app/chamados/models.py:3152-3173`, `app/chamados/services/trava_do_colaborador.py:16-24`, `app/chamados/tests/test_e1_v7_catracas.py:385-396`. |
| `app/colaboradores/services/feriado_do_posto.py:298::aplicar_marca` | A chamada em `:325` configura queryset preguiçoso. Os três `.get()` já ocorrem dentro dos atomics em `:326-327`, `:348-349`, `:366-367`. Colocar `select_for_update(no_key=True).get(...)` dentro de cada trecho existente, preservando a transação por etapa. |
| `app/escala/views_plano_folgas.py:115::_travar_correcao` | `atomic` local na sequência Empresa → Colaborador → Vínculo (`:119-123`). As duas portas abrangem leitura e escrita em seus atomics, em `:133-134` e `:180-181`, com consumo em `:153` e `:213`. |
| `app/ferias/services.py:471::_travar_ciclos_do_colaborador`, `:489::_travar_periodo`, `:629::_travar_agendamento` | `atomic` local cobrindo `:485`, `:495`, `:636` e `:639`, mantendo o escopo do escritor até gravar. Preservar advisory lock e ordem por PK nos ciclos (`:472-486`) e Agendamento → Período → Ausência na alteração (`:630-641`). Exemplos de transação externa em `:423-430`, `:519-520`, `:651-657`. |
| `app/folha/export.py:599::travar_entrega` | `atomic` local em `:607-611`, mantendo a transação externa exigida pelo contrato (`:600-604`) e o registro de vigência até o commit (`:582-586`). A geração do TXT abre esse escopo em `app/folha/views.py:104-105,133-136`. |
| `app/folha/porta_export.py:1162::_linha_do_dia_travada` | `atomic` local na consulta que executa em `.first()` (`:1165-1167`), mantendo a decisão e releitura no atomic existente de `_cunhar` (`:1191-1208`). |
| `app/pautas/services.py:367::travar_contador` | `atomic` local unindo `get_or_create` e aquisição (`:373-375`), com o escopo externo abrangendo contador → âncoras → escrita de pauta (`app/chamados/services/fecho_runtime.py:130-143`). |
| `app/ponto/services/ausencia.py:1672::vincular_ausencias_ferias._travar` | Incorporar a compreensão em `:1673` na única chamada, `:1678`, já no `with transaction.atomic()` em `:1671`. Preservar Agendamento → Período → Ausência e releitura (`:1644-1650`, `:1678-1686`). |
| `app/ponto/services/cadastro_futuro.py:8::alcance_celulas_geradas` | `:21` cria queryset preguiçoso que sai em `:25`. Receber os filtros já usados e materializar as datas dentro de um `atomic` explícito no ramo de trava. Manter consulta preguiçosa para leitura e transação externa nos dois consumidores que travam e extraem datas para escrever (`:43-59`, `app/escala/folgas.py:667-675`). |
| `app/ponto/services/fechamento.py:627::recalcular_fechamento_mes` | `:1165-1169` roda no ramo de escrita. `grava` é verdadeiro nesse ramo (`:720`, `:1139-1169`), de modo que o `with transacao` já é atômico (`:1077-1078`). Tornar explícito o `atomic` da aquisição e avaliação no ramo que grava, preservando escopo por colaborador e modo leitura. |
| `app/ponto/services/justificativa.py:283::pendentes_do_vinculo` | Manter os filtros e ordenação no mesmo juiz. Materializar `_qs.select_for_update()` dentro de `atomic` quando `travar=True` (`:300-310`) e conservar o atomic do fecho até rejeitar (`:327-330`, `:358-370`). As duas consumidoras têm catraca que proíbe consulta própria. `app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:84-115,128-131`. |
| `app/ponto/services/par_relampago_na_lista.py:172::travar_batidas_do_sinal` | `atomic` local na cadeia Empresa por PK → Colaborador → Batida por PK (`:173-187`). As portas que validam e gravam mantêm seus atomics externos (`:219-237`, `:460-464`, `:481-485`, `:510-514`, `app/ponto/management/commands/lavrar_estoque_par_relampago.py:18-19,44-45`). |

Abrir `atomic` dentro de um helper de trava tem de preservar a transação do ato e a exigência de chamador com transação para helpers que emprestam locks. `savepoint=False` é padrão existente de junção sem SQL adicional de savepoint, com efeito deliberado de abortar a transação do chamador em caso de erro. Aplicar apenas onde essa semântica coincide com o ato. O teto do caminho de batida já registra o caso de uma transação externa que recupera erros e precisa do savepoint existente. `app/chamados/models.py:1156-1161`, `app/folha/export.py:599-611`, `app/ponto/tests/test_selo_chokepoint_escrita.py:218`.

O classificador deu mão única para os dois `folha/` e cinco `ponto/`, e mão dupla para os outros cinco caminhos isolados. Nenhum dos 19 está nas zonas nomeadas. `registro_batida.py` tem seus dois locks sob `atomic` e aparece só em (b). Seu teste de PostgreSQL em `TransactionTestCase` já chama `apagar`, verifica erro propagado e volta ao autocommit, mas usa `from ponto import registro_batida`, que a busca textual não vê. Reaproveitar essa prova com import pontilhado real no teste, sem tocar a zona. `CLAUDE.md:118-121,154-160`, `bin/mao_unica.py:22-25,199-217`, `app/ponto/registro_batida.py:331-333,418-420`, `app/ponto/tests/test_f4e_ordem_batida.py:30,151-155,449-477`, `bin/tests/test_atomicidade_da_porta.sh:113-118`.

Para (b), `ferias` tem `TransactionTestCase` real na raiz do app, fora do diretório `tests/` buscado pelo selo. Testa vender, aprovar, agendar e realinhar sem transação externa. Reaproveitar cobertura funcional onde ela já existe e acrescentar caso da rota real para as demais portas que precisam pagar a dívida, com o mesmo molde de HE. Mantendo cinco como teto, o placar 17 exige regularizar pelo menos 12 arquivos. `app/ferias/test_hj090_um_juiz.py:502-535`, `app/ferias/test_hj090_volta7.py:260-272`, `app/ponto/tests/test_atomicidade_porta_he.py:24-32,44-73`, `bin/tests/test_atomicidade_da_porta.sh:99-125`.

## 12/12 01:23 · sessao 988e913f3bf9 · - · - · origem=Ronald (tmux)

A cópia reproduz as duas causas do vermelho. Executei o varredor AST em leitura e repliquei a busca do item (b) em memória. Saíram as mesmas 19 chamadas em 14 funções e 12 arquivos, entre 55 chamadas em 27 arquivos, e os mesmos 17 arquivos sem teste que cite o módulo, ante o teto 5. [bin/atomicidade_da_porta.py:58–81,92–103; bin/tests/test_atomicidade_da_porta.sh:106–126]

O vermelho mais antigo documentado foi medido na main em **30/10 às 18:0x**, por 7 > 5. Em 08/11 já havia 6 violações no origin e dívida 8 > 5. Em 15/11, `2e5fc126f` tinha 14 > 5. Em 27/11, `59600163c` tinha 16 violações e 14 > 5. [app/docs/BACKLOG.md:1189,2532,2515,2638; app/docs/RELATO-ARQUIVO.md:56057]

O verde histórico identificado é do AST pós-cura de HE em 22/10, com 16/16 em 9 arquivos e zero violações. A cópia associa o código curado a `d01210d2` e registra que o instrumento pousaria depois. O comentário atual do selo já declara 5, e o registro preliminar de 7 sem teste descreve outro censo, sem evidência de que 7 foi teto. O SHA do último verde integral, o primeiro vermelho, o commit de criação e eventuais mudanças de contagem ficam [nao verificado]. `git log` falha na cópia sem `.git`, distribuída por `git archive`. [app/docs/RELATO-ARQUIVO.md:52523–52526,51584–51586; bin/tests/test_atomicidade_da_porta.sh:2,102–106; app/docs/PROMPTS.md:1327; bin/codex_pergunta.sh:860–868]

Origens recuperadas por registros da cópia, com hash de raia ou pouso quando nomeado: [nao verificado]

- A quinta trava de `chamados/models.py::trava_na_ordem`, `retrato_he`, está documentada na raia `70c3f1fc0`, FERIADO-L097-MOTOR c9, que depois pousou em `b81fa076e`. Quatro chamadas da função já estavam acusadas em 08/11. [app/chamados/models.py:3170–3178; app/docs/RELATO-ARQUIVO.md:58758,57960; app/docs/BACKLOG.md:2532]
- `pautas/services.py::travar_contador` foi entregue em `a9d310392`, E4B c9, com pouso da E4B `087fe758a`, em 12/11. [app/pautas/services.py:367–375; app/docs/RELATO-ARQUIVO.md:55659,46638–46641]
- `escala/folgas.py` e `ponto/services/cadastro_futuro.py` têm novos sítios registrados pelo RESIDUO, pousado em `d54160999` em 18/11. [app/docs/RELATO-ARQUIVO.md:44907,44935,44990]
- `ponto/services/justificativa.py::pendentes_do_vinculo` é DST-L2-JZ1 c6, pouso `c5ea4e5d7` de 19/11. O arquivo já constava entre os nomeados por teste na linha de base do item (b). [app/ponto/services/justificativa.py:283–306; app/docs/RELATO-ARQUIVO.md:44577–44578; bin/tests/test_atomicidade_da_porta.sh:102–105]
- `colaboradores/services/feriado_do_posto.py::aplicar_marca` é a porta FERIADO-POR-POSTO, pouso reportado `df7cd9d29` em 22/11. `par_relampago_na_lista.py` tem dois sítios de trava citados após o PAR, levando `e216b756a` à main em 26/11. [app/colaboradores/services/feriado_do_posto.py:298–326; app/docs/BACKLOG.md:2103; app/docs/RELATO.md:4277,4299]
- Entre os arquivos do item (b), `pautas/management/commands/pauta_pago_x_devido_exportada.py` traz a trava da volta de 06/11 e é citado no merge `5a3f8d0e`. `ponto/management/commands/rederivar_minutos_h06_comp11.py` pertence à raia H12H06-B `97754f8d`, pouso de 06/11. `ferias/management/commands/realinhar_concedidos_ferias.py` é HJ-090, pouso `149d43e86` em 14/11. `ponto/services/ausencia.py::_travar` é do backfill HJ-091, pouso `8376da7aa` em 14/11. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:1,179–186; app/docs/RELATO-ARQUIVO.md:47566,47585–47587,47685–47687,48636–48638,46180–46181,46086; app/ponto/management/commands/rederivar_minutos_h06_comp11.py:2–7; app/ferias/management/commands/realinhar_concedidos_ferias.py:1,123–126; app/ponto/services/ausencia.py:1645–1651,1671–1679]

A genealogia integral dos sítios e dos 17 arquivos desde o último SHA verde, sem objetos do Git ou um anexo com o histórico, fica [nao verificado]. [nao verificado]

## 12/12 01:21 · sessao b87e872bb069 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar as perguntas (1) e (3) | onde: app/docs/BACKLOG.md:1834
TOLERANCIA-SEM-LEITOR	216	218	293	1306	nao-medido	OBRA	Saída fornecida: 661 dias em 10 e 645 em 11, com 293 colabs distintos no conjunto, acima do corte de 10 (x_aval.txt:2, anexo colado). O cenário apontou 3053.31 e 3047.46 min na rubrica 8069 (app/folha/export.py:401). Dinheiro efetivamente exportado e comentário da primeira linha do script [nao verificado].

## 12/12 01:18 · sessao 3ee333cc5db6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**Volta c81 entregue com status vermelho.** O [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:1) registra as 99 entradas do anexo, as curas e a mensagem de commit. Passaram 309 testes em memória na candidata e 99 na bateria de comparação da base. [Conferências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:119) [nao verificado]

Os cinco mutantes produziram os REDs esperados em memória. [Testemunhas e asserções](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:133)

- **01** força toda lavra a publicar como frota ou unidade e derruba a prova da lavra avulsa.
- **02** volta a esconder a origem da trava em `eventos_pendentes` e derruba a catraca.
- **03** repõe as listas locais com `editada_em` e faz o selo contar leitores como escritores.
- **04** tira `_entregar_relavra` da operação declarada e deixa o `fila.create()` sem operação.
- **05** retira a coleta da retenção para célula fora da unidade e faz desaparecer a tentativa de INSERT esperada pelo OS6.

A âncora C7 foi atualizada e o mutante existente voltou a produzir “Coleta revertida virou Pauta”. As nove capturas B023 foram vinculadas por argumento default. [C7](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:131) · [B023](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:107)

A inteira ORM, Ruff, os tetos 254/318 e a certificação pelo Code e pelo opus ficam **[nao verificado]**. JV3 ainda precisa do diagnóstico da fila, e a atribuição das oito quedas F1/F2 precisa da comparação ORM com a base. [Pendências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:7)

## 12/12 01:14 · sessao 4b766f00672a · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar a pergunta (3) CABE NA ORIGEM | onde: app/docs/BACKLOG.md:1512
O58	100	31	131	3961	nao-medido	OBRA	ID pelo nome exibido no cabeçalho (bin/sonda_leitura.sh:221) e pelo BACKLOG (app/docs/BACKLOG.md:1512). A saída fornecida reporta 100 colabs e 3000 dias na 10, 31 colabs e 961 dias na 11, e 131 colabs e 3961 dias no consolidado. O total supera o corte de 10 colabs (x_aval.txt:2). Comentário da primeira linha, lógica de deduplicação e dinheiro errado exportado [nao verificado].

## 12/12 01:13 · sessao 7239bb418163 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a p31 em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1).

- **B1.** Retirei o `expectedFailure` do F7c direto e preservei as asserções de 270 min trabalhados e 60 descontados. [Teste F7c](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:2071) [nao verificado]
- **B2.** A V3 repassa à F0 a resposta de `regua_para(colaborador, dia)`. Os testes cobrem 10/20 com convenção cadastrada e 5/10 devolvido pelo juiz sem convenção. [Transporte da régua](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/calculador/periodo.py:511) · [Testes p31](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p31.py:37) [nao verificado]
- **RED.** O mutante substitui a consulta ao juiz por `REGUA_LEGAL`. O caso cadastrado passou a cobrar 10 min em cada ponta e o caso sem convenção detectou zero chamadas ao juiz. Os dois falharam por asserção na base e no mutante. [Patch](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p31/01-v3-ignora-regua-para.patch:3) · [Resultados](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:9) [nao verificado]

Passaram **62 testes em memória**. A suíte integrada parou no import de `django.core` e fica [nao verificado]. A primeira execução do mutante gerou um temporário que o comando removeu. Repeti a execução inteiramente em memória e conferi o censo final. [Verificação](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:18) [nao verificado]

## 12/12 01:05 · sessao b554888a7776 · SELO-ALARME-NO-BWRAP-1212-0058 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a bateria na VM com acesso ao crontab e ao bwrap | onde: app/mutantes_c1/bateria-bwrap-real.txt:1

A bateria agora lê o crontab antes do `bwrap` e entrega o texto ao selo em um arquivo somente leitura. O selo distingue falha de leitura, com rc e stderr reais, de linha ausente. [Cura e arquivos mudados](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:3)

O ensaio ficou **RED no HEAD (rc 1)** pelo falso diagnóstico de linha ausente e **verde com a cura (rc 0)**. Os dois mutantes falharam com rc 1. O primeiro descartou stderr e ignorou o rc. O segundo retirou a montagem e a variável que indica o arquivo ao selo. [RED e verde](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:10) · [Mutantes](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:15) [nao verificado]

O verde da bateria real ficou **[nao verificado]**. Nesta sessão, o crontab do host retornou `Permission denied`. Com crontab falso, o `bwrap` real recusou a criação do namespace. [Saídas das duas tentativas](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:20) [nao verificado]

O censo registra que `selo_reciclagem.sh` tem o mesmo defeito de diagnóstico e é chamado pelo `deploy.sh`, fora do conjunto de selos da bateria. O relatório inclui os leitores, os chamadores e a mensagem de commit. [Censo e mensagem de commit](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:25) [nao verificado]

## 12/12 01:05 · sessao 5cfa852c0b9e · - · - · origem=Ronald (tmux)

- E4B passou os 60 testes em memória com os ajustes de dublês enviados. A ordem CSF → absolvição genérica continua coberta com dois eventos admitidos. A contagem de um pedido financeiro distingue o pedido dos metadados da lavra. `ponto/tests/test_e4b_c5_sem_banco.py:330–358`, `:1323–1328`.
- OS6 passou os oito testes em memória ao restaurar a chamada a `reter_se_vetada(p)` na não admissão de célula fora da unidade, somente no caminho estrito. O mutante que apaga essa chamada derruba `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` em `[] != [23]`. A chamada reutiliza a guarda e alimenta o coletor em memória. `chamados/reconciliador.py:845–852`, `chamados/services/fio.py:1817–1832`, `ponto/tests/test_os6_turno_aberto_saida.py:119–120`, `:617–620`.
- Mudanças experimentadas sobre fontes em memória. Integração ORM e certificação pelo Code [nao verificado].

## 12/12 01:04 · sessao 9a548f7fed2e · - · - · origem=Ronald (tmux)

Classifiquei como A as quedas dos dublês de C5, C5d, C5e, C1, C4, C4v7 e OutboxRelógio. A execução em memória com os blobs de `3a19d37ec` passou 27 testes. C14 e C18 exercitam APIs introduzidas na obra. `ponto/tests/test_cadastro_futuro_c5.py:100`, `ponto/tests/test_dia_batida_c1.py:145`, `ponto/tests/test_dia_batida_reconciliacao_c4.py:35`, `chamados/tests/test_e4b_c4v7_memoria.py:115`, `chamados/tests/test_os6_relogio_memoria.py:611`.

Na candidata, passaram 24 testes focados em cadastro, 22 no módulo C4v7 e 45 nos módulos relacionados a dia da batida, recálculo e conversa. A proposta para OutboxRelógio e a adaptação da fixture da guarda também passaram em memória isolada. `ponto/tests/test_folha_online_defasagem_c14.py:113`, `ponto/tests/test_folha_online_defasagem_c18.py:127`, `ponto/tests/test_razao_sobra_c15n_sem_banco.py:277`, `ponto/tests/test_contract_competencia_lavrada.py:120`. ORM e Ruff [nao verificado].

## 12/12 01:02 · sessao 66ae7286a9cd · - · - · origem=Ronald (tmux)

A base passou nos três selos estruturais em memória. O HEAD falhou na raiz da trava, na classificação de leitores como escritores e na declaração da operação de relavra. A cópia corrigida voltou a passar. [Catraca](chamados/tests/test_e1_v7_catracas.py:387), [escritores](escala/tests/test_d3_guarda_da_linha_celula.py:199), [operações](ponto/tests/test_chokepoint_celula_gate.py:70).

A prova focal em memória confirmou que o E2 direto aceita a lavra avulsa e que a publicação de frota continua exigindo admissão na unidade. Repor `publicacao=True` na emissão restaura o bloqueio do E2 avulso. [Emissão](ponto/portas/celula.py:1318), [admissão](chamados/reconciliador.py:72).

A redução de disputas F1/F2 é compatível com esse bloqueio, pois a próxima batida reutiliza a disputa que permaneceu aberta. A execução ORM de F1/F2, a causa interna de JV3 e os tetos de queries seguem [nao verificado]. [Reuso](chamados/services/disputa_emissao.py:540), [JV3](chamados/tests/test_jv3_reconciliar_vira_vigia.py:147).

## 12/12 01:02 · sessao 20b4ce5e42ec · PAR-PELO-TURNO · construtor · origem=Code

**PAR-PELO-TURNO p30 entregue com 2 bloqueios de censo.** O relatório reúne as contas do B1, o cadastro N12 do B2, a tabela NOVAS/AINDA e a mensagem de commit. [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) [nao verificado]

1. A cura do F7c fez o teste passar com 270 min trabalhados e 60 descontados. O `expectedFailure` agora produz sucesso inesperado. Retirar o decorador exige aval. [test_o280_bateria_da_lei.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:2071) [nao verificado]
2. A F0 passou a ler a régua efetiva do contexto. A produção fornece a régua cadastrada e a V3 usa o 5/10 na bateria. Transportar uma convenção específica pela V3 exige ampliar o censo em `Regua` e `regua_do_dia`. [regras.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/calculador/regras.py:273) · [periodo.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/calculador/periodo.py:509) [nao verificado]

**RED-CERTO.** Os sete mutantes derrubaram suas testemunhas por asserção. Eles retiram a régua da volta, exigem acendimento lavrado para a falta histórica, descontam duração sem janela, usam a janela inteira, ignoram pausa batida em par curto, omitem as bordas do dia previsto ou deixam essas bordas alcançar a folga vizinha. [Relato dos mutantes](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:52)

A sonda em memória passou **69/69**, incluindo os oito métodos novos, s5b e c2u. A suíte integrada parou no import de `django.core`. DIFF na sombra e certificação Code/Opus [nao verificado]. [Verificação](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:66) · [manage.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) [nao verificado]

## 12/12 01:00 · sessao 684f4756b4a6 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: listar os 4 candidatos para o DP | onde: app/docs/GRADE-MESTRA.md:73
O54	4	0	4	5	nao	SAIDA-SIMPLES	Saída fornecida 329d84828484977c — 10 `candidatos 4 5 sem_txt 4`, 11 `candidatos 0 0 sem_txt 0`, total `4 5`, diferenças `{}` nos dois meses. Interpretei `sem_txt 4` como os 4 candidatos sem TXT no recorte (app/folha/export.py:772). Comentário de O54.py:1 e cobertura de exportações históricas [nao verificado].

## 12/12 00:58 · sessao 20cbdeb0d621 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a cura em [app/r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1). O Cartório passou a usar o mapa por PK do mesmo save para obter o piso da adesão, eliminando a releitura de batidas apuráveis, células e vínculos nesse caminho. [cartorio.py:1414](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1414) [nao verificado]

Passaram **60 testes em memória**, incluindo os oito da OS6. O mutante restaura `data_de_adesao(c)` sem o mapa e derruba a asserção da sonda ao passar de uma para duas chamadas por carregador. [r.md:11](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:11) · [mutante:9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_18/m01_cartorio_rele_adesao.patch:9) [nao verificado]

O RED anexado foi **236 consultas para o teto de 224**. A contagem após a cura e a morte do mutante no selo ficam **[nao verificado]**. A suíte parou no import de `django.core` e o executável `ruff` estava ausente. [selo:534](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_selo_chokepoint_escrita.py:534) · [r.md:13](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:13) [nao verificado]

## 12/12 00:57 · sessao 15c793ac199b · - · - · origem=Ronald (tmux)

A candidata passou 69 testes em sonda sem banco, incluindo os oito métodos novos, s5b, c2u e c19. T41 passou 17 testes com fixtures em memória. As duas vias de lavra também passaram nas sondas p25 e p18. `app/ponto/tests/test_par_pelo_turno_p30.py:11` · `app/escala/tests/test_t41_leitor_celula.py:7` · `app/ponto/tests/test_par_pelo_turno_p25.py:14` · `app/ponto/tests/test_par_pelo_turno_p18.py:112`

Os sete patches foram aplicados em memória. Cada um derrubou sua testemunha por asserção, sem erro de execução. O comando Django parou no import de `django.core.management`. A suíte integrada fica [nao verificado]. `app/mutantes_p30/01-volta-sem-regua.patch:1` · `app/mutantes_p30/07-bordas-na-folga-vizinha.patch:1` · `app/manage.py:11`

## 12/12 00:57 · sessao 5af29bb1df72 · - · - · origem=Ronald (tmux)

Na sonda sem banco, a candidata preservou o C9 de F11b, A6 e A6b. A folga longa manteve 1.020 minutos sem C9 após a correção do mapa. I27a/b/c e P4a ficaram no dia julgado com Censo.cxr vazio. B4 publicou 540 minutos e uma ocorrência no censo. `app/ponto/turnos.py:1543` · `app/ponto/turnos.py:1581` · `app/ponto/tests/test_o280_bateria_da_lei.py:4072` · `app/ponto/tests/test_o280_bateria_da_lei.py:5517`

O decorador de F7c gerou `unexpectedSuccess` com a candidata. A mesma asserção registrou `expectedFailure` no HEAD anterior. O caso passou de 330 para 270 minutos após descontar 60 minutos de pausa batida. A retirada do decorador precisa de aval. `app/ponto/tests/test_o280_bateria_da_lei.py:2071` · `app/ponto/motor_calculo_v2.py:3140`

A tolerância sindical na porta de ensaio V3 depende de transportar a régua pelos dois pontos atualmente fora do censo. A produção já entrega a régua de cadastro pelo alimentador. `app/ponto/calculador/periodo.py:185` · `app/ponto/calculador/periodo.py:509` · `app/ponto/calculador/alimentacao.py:643`

Execução integrada com Django, DIFF na sombra e certificação Code/Opus [nao verificado].

## 12/12 00:56 · sessao 7f8c0415fad6 · VOLTA-DO-MEIO-1212-0032 · leitura · origem=Code

RESUMO: achado 1 | proximo: confirmar rc e stderr do crontab dentro do bwrap | onde: bin/suite_impacto_host.sh:47

**O selo acusa ausência do agendamento quando falha em ler o crontab.** Ele descarta o `stderr` de `crontab -l`, ignora o status do comando e procura `alarme_sessao_ociosa` no texto capturado. Uma consulta que falha com `stdout` vazio dá o mesmo RED que uma consulta bem-sucedida sem a linha. A linha fornecida com `cron_run.sh alarme_sessao_ociosa.py` satisfaz o padrão e explica o verde direto informado. `bin/tests/test_alarme_vigia_a_sessao.sh:6,30–38,66–69`

1. **Quem chama.** Sem motivo, `volta_intermediaria.sh` define `VOLTA_PORQUE="$OUT.porque"` e chama `suite.sh --dir "$WT" --volta "$BASE"`. A suite chama `vizinhos_da_volta.py` com `SUITE_IMPACTO_VOLTA=1`. O Python delega a `suite_impacto.executar(..., host=True)`, que chama `bash suite_impacto_host.sh <candidata>` uma vez, mesmo após diagnosticar mapa ausente ou ilegível. O gate executa os `bin/tests/test_*.sh` da candidata e para no primeiro vermelho. `bin/volta_intermediaria.sh:39–43` · `bin/suite.sh:255–277` · `bin/vizinhos_da_volta.py:27–33` · `bin/suite_impacto.py:267–284` · `bin/suite_impacto_host.sh:5–17`

2. **Ambiente.** A chamada Python herda ambiente e diretório, pois passa apenas `stdout` ao `subprocess.run`. Se `/home/ronald/saas-hasner` existe, o gate roda no host sob Bubblewrap, com `cwd` na candidata, raiz em bind somente leitura, a candidata montada também no caminho da árvore viva, `/tmp` e `/run` próprios e isolamento de rede e PID. O gate fixa `TMPDIR=/tmp` e o executor do selo fixa `PYTHONDONTWRITEBYTECODE=1`. `HOME`, `USER` e `PATH` vêm do ambiente herdado, sem limpeza ou troca explícita de usuário nessa cadeia. Se a árvore viva estiver ausente, o gate faz `cd` para a candidata e executa no ambiente do chamador. O Docker do Ruff é um passo anterior e separado, e o Docker da suite fica depois da saída por falha desse gate. `bin/suite_impacto.py:275–279` · `bin/suite_impacto_host.sh:13,26–58` · `bin/volta_intermediaria.sh:28–42` · `bin/suite.sh:277,886–896`

3. **O que aconteceu com `crontab -l`.** O anexo prova que o texto capturado não continha o nome do alarme. O ponto de investigação é a leitura da tabela instalada sob Bubblewrap. O ramo efetivo no c80, o caminho resolvido para `crontab`, o UID/GID efetivo, o status e o erro da consulta são [nao verificado]. Falha de permissão no spool, inclusive se a leitura depender de `setgid`, e binário indisponível no `PATH` são hipóteses [nao verificado]. O `--tmpfs /run` consta no código, mas sua relação com a falha do cron é [nao verificado]. `anexo_volta_c80.log:19–21` · `bin/suite_impacto_host.sh:36–58` · `bin/tests/test_alarme_vigia_a_sessao.sh:30–38`

4. **Por que aparece duas vezes.** A linha 19 vem do `cat "$_porq" >&2` que a suite faz ao receber a falha. A linha 25 vem do `cat "$OUT.porque"` que a volta faz depois que a suite retorna. É a mesma saída gravada, com uma execução do selo. `anexo_volta_c80.log:18–28` · `bin/suite.sh:273–277` · `bin/volta_intermediaria.sh:39–43,53–55`

**Origem da cura.** É um defeito de integração entre o gate e o selo. O gate define o ambiente isolado e o selo transforma falha de consulta em ausência de agendamento. O sítio da cura é `bin/suite_impacto_host.sh:36–49` em conjunto com `bin/tests/test_alarme_vigia_a_sessao.sh:30–38`: fazer a verificação obrigatória do crontab instalado no lado host do gate, antes do `bwrap`, com diagnósticos distintos para falha de leitura e linha ausente, mantendo os testes da candidata no isolamento.

## 12/12 00:50 · sessao f9e9be24d0d2 · - · - · origem=Ronald (tmux)

A sonda executou os motores e a releitura das duas revisões com os pares da bateria, previsto fornecido e janela efetiva sem recorte. A bateria integrada ficou [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:1234`

- **A — F10d/e e F7f.** O trabalhado passou de 660 na base a 600 na p28. A pausa pré-assinalada foi introduzida pela obra. O N12 com a flag do B2 restabelece 660. `50a0afb51:app/ponto/motor_calculo_v2.py:3068` · `app/ponto/motor_calculo_v2.py:2074` · `app/ponto/tests/test_o280_bateria_da_lei.py:1126`
- **A — F10h e FN2 medido.** O N12 com `intervalo_indenizavel=True` volta a publicar, respectivamente, 60 e 420 min indenizados. No FN2 isso restabelece HE100 total/noturna de 110/50. `app/ponto/motor_calculo_v2.py:2024` · `app/ponto/motor_calculo_v2.py:2061` · `app/ponto/motor_calculo_v2.py:2087` · `app/ponto/tests/test_o280_bateria_da_lei.py:5965`
- **A — F7c na V3.** Na base, o motor entregava 330, mas a releitura recuperava a pausa e publicava 270/60. Na p28 a releitura preserva 330/0. O F7b publicou 270/60 nas duas revisões. Para curar F7c na origem, o desconto do 12x36 deve ler a pausa batida também em pares de até 360 minutos, mantendo o gatilho da indenização. `50a0afb51:app/ponto/calculador/periodo.py:747` · `app/ponto/calculador/periodo.py:742` · `app/ponto/motor_calculo_v2.py:3128`
- **A — I26 A1/A4/A6/A7 e I27f.** Base → p28 em minutos trabalhados: 680→620, 600→540, 730→670, 731→671 e 1440/1410→1380/1350. O modo duração mede o intervalo pelas batidas, e seu mínimo cadastrado não é uma janela pré-assinalada. `app/escala/models.py:94` · `app/escala/models.py:110` · `app/ponto/juiz_batida.py:173`
- **A — I26 B4.** O comercial passou de 540 para 465, pois debitou 75 min da janela 12:00–13:15 em um par 14:00–23:00. A janela declarada pode ser ancorada pelo juiz do turno e recortada ao par pela função existente do motor. `app/ponto/tests/test_o280_bateria_da_lei.py:1193` · `app/ponto/tests/test_o280_bateria_da_lei.py:5516` · `app/ponto/turnos.py:570` · `app/ponto/motor_calculo_v2.py:2107`

## 12/12 00:50 · sessao 19eda1ab4e58 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entrega parcial em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1).

- Corrigi a captura de `distante` que causava B023. Passaram 52 testes em memória. O mutante restaura `lambda _: distante` e derrubou a asserção local de AST. Ruff e o selo oficial [nao verificado]. [Correção](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:441) · [Mutante](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_17/m01_captura_distante_no_laco.patch:9) [nao verificado]
- O chokepoint ficou bloqueado pelo censo. O repasse do mapa do mesmo `save` funcionou na sonda em memória após ajustar os dois dublês da OS6, nas linhas 389 e 511. A releitura histórica de adesão continua no Cartório. O RED fornecido foi 236 consultas para o teto de 224. A contagem após a cura [nao verificado]. [Sítios fora do censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:15) · [Releitura](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1413) · [Selo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_selo_chokepoint_escrita.py:534)

## 12/12 00:38 · sessao 73b932e71ac1 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: confirmar quais semanais são SDF e conferir o TXT exportado | onde: app/docs/BACKLOG.md:1747
O277	63	113	125	281	nao-medido	OBRA	Saída fornecida de O277.py: `semanal_sem_flag_sdf` concentra os 125 colabs distintos e 281 dias de colaborador (63 em 10 + 218 em 11). `sdf` e `intermitente` zerados. OBRA pelo corte da pergunta (2) sobre o total medido (x_aval.txt:2, anexo fornecido). O enquadramento dos semanais no escopo da O277 e o comentário da primeira linha do script estão [nao verificado]. `sem_txt_comparavel` nas duas competências deixa o dinheiro exportado [nao verificado].

## 12/12 00:38 · sessao 645de8eb9d98 · PAR-PELO-TURNO · construtor · origem=Code

**p29 bloqueada por dois conflitos entre a bateria e a regra escrita.** Entreguei o diagnóstico e a tabela NOVAS/AINDA em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1).

- **Tolerância.** F9 exige abonar 7 minutos pelo limite antigo de 10 por marcação. O corte vigente manda aplicar 5 por marcação e 10 no dia quando o sindicato não fornece valor. [F9](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:3244) · [Corte de 07/12](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/PROMPTS.md:3635)
- **Intervalo.** FN1, FS5 e F10h exigem 60 minutos indenizados no N12, cujo cadastro deixa a flag em `False`. A L-031 condiciona a indenização à flag. [Diagnóstico do N12](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:6) · [L-031](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/LEIS.md:79)

Os dois s5b e o selo c2u são **A**. Passaram em `50a0afb51` e falharam na p28 na conferência isolada. Dez casos CURADAS passaram na sonda com Django dublado. O recorte integrado fica **[nao verificado]**. A cura e os mutantes ficam pendentes pela regra de parada do brief. [Provas e pendências](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:33)

_12382 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
