# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 00:11** · publicado em **01/01/2027 00:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 00:11 · sessao 78fe69bde776 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: cabe | proximo: recompor P3, atualizar declarações e rodar RED | onde: app/docs/CORTES.md:4701

**Saldo das 17 ligações:** sete têm caminho demonstrado, oito conservam corte e duas ficaram inconclusivas. Ocorrência efetiva em produção [nao verificado]. A estimativa de tamanho cabe no teto, conforme item 6.

## 1. As quatro que seguraram

**1. `tarefa_do_dia → aplicar_tolerancia` — SIM. Declarada.**

- Porta: `app/config/urls.py:28` → `app/colaboradores/urls.py:34` → `app/colaboradores/views.py:2264` → `app/colaboradores/services/calendario.py:1085,275` → `app/chamados/services/tarefa_do_dia.py:1328,787`.
- Dia anterior sem rota → calendário → resumo de abertos → motor comercial → tolerância. `app/colaboradores/services/calendario.py:369,833`, `app/ponto/services/espelho.py:399,1257`, `app/core/regua_cct.py:517`, `app/ponto/services/fechamento.py:419`, `app/ponto/motor_calculo_v2.py:3793,2914,2642`.
- O corte continua depois da apuração, em `resumo_abertos_do_periodo`. `app/ponto/services/espelho.py:393,407`.

**2. `reconciliar_por_ausencia → motivo_do_veto` — SIM. Declarada.**

- Sinal da ausência, depois do commit → reconciliação por ausência aprovada → callback → gravação do estado → sinal síncrono do chamado → cartório → impressão do veto. `app/ponto/signals.py:305,318`, `app/chamados/services/silencio_ausencia.py:105,131`, `app/chamados/services/fecho_runtime.py:158`, `app/chamados/models.py:708,338`, `app/chamados/signals.py:233`, `app/ponto/services/cartorio.py:2510,1130,1657,1580`.

**3. `reconciliar_por_ausencia → fio_vivo` — SIM. Declarada.**

- Mesmo caminho da anterior. Havendo outro chamado vivo no dia, o cartório consulta o fio. `app/ponto/services/cartorio.py:1645,1648`, `app/chamados/juizes.py:1734`.
- Nas duas ligações, `_pular_lavra_em_competencia_fechada` protege agora a lavra fora do vínculo. O caminho dentro do vínculo permanece. `app/ponto/services/cartorio.py:1313-1329`. Data exata dessa alteração [nao verificado].

**4. `ChamadoColaborador.abrir → competencia_entregue` — SIM. Declarada.**

- Sinal da batida → reconciliador → reatar pergunta órfã → reemissão C2 → reabertura → save → sinal do chamado → cartório → guarda da entrega. `app/ponto/signals.py:245,254`, `app/chamados/reconciliador.py:1877,1996,2091,1209`, `app/chamados/models.py:1022,1122,1552,338`, `app/chamados/signals.py:233`, `app/ponto/services/cartorio.py:2510,1130,1674,1426`, `app/chamados/services/vigia_fio.py:861`, `app/folha/export.py:731`.
- Ata anterior sem marca e ponta sem par recém-detectada permitem `exigir_trava=False`. A proteção da ordem inversa conserva esse caminho. `app/ponto/services/cartorio.py:1066,1679,2455-2473`.

## 2. As outras treze

| Ligação | Caminho | Corte ou prova na main | Lista |
|---|---|---|---|
| Órfã → `periodos_do_dia` | Não | `fortes=True`. `app/escala/services/regeneracao.py:138,151`, `app/chamados/juizes.py:133` | Limite |
| Órfã → `vinculo_do_dia` | Não | Mesmo retorno. `app/chamados/juizes.py:133` | Limite |
| Órfã → `turno_cruza_meia_noite` | Não | Mesmo retorno. `app/chamados/juizes.py:133` | Limite |
| Tarefa → `decidir_tipo_estrito` | Não | Simulação desligada. `app/colaboradores/services/calendario.py:369,404,1085` | Limite |
| Tarefa → `competencia_fechada` | Não | `conferir_f6=False`. `app/chamados/services/tarefa_do_dia.py:635`, `app/ponto/services/fechamento.py:2049,2097` | Limite |
| Tarefa → `eventos_do_fechamento` | Não | `somente_abertos=True` pula `_ler_folha`. `app/ponto/services/espelho.py:407`, `app/relatorios/cartao_pela_celula.py:363-367` | Limite |
| Tarefa → `dia_encerrado` | Não | Mesmo corte da leitura mensal. `app/relatorios/cartao_pela_celula.py:363`, `app/ponto/services/fechamento.py:494-506` | Limite |
| Reconciliar → `dia_da_pergunta_trancado` | **Sim** | Sinal S143 → S128. `app/chamados/signals.py:99,127`, `app/chamados/services/disputa_emissao.py:2323,2352` | Declarada |
| CSF → `dia_da_pergunta_trancado` | Não | `ignorar_tranca=True`. `app/ponto/supra_juiz.py:759`, `app/chamados/models.py:2150` | Limite |
| Abrir → `dia_da_pergunta_trancado` | **Sim** | Sinal → cartório → E2. `app/chamados/signals.py:233`, `app/ponto/services/cartorio.py:2254-2258`, `app/chamados/reconciliador.py:855` | Declarada |
| Abrir → `pode_agir_chamado` | Não deu para dizer lendo | Reabertura automática sem autor ou motivo. `app/chamados/models.py:1122,1483`, `app/chamados/services/trilha_reabertura.py:35` | Limite provisório |
| Abrir → `periodo_trancado` | **Sim** | E2 abre consulta com perguntas frescas. `app/chamados/reconciliador.py:748`, `app/chamados/juizes.py:1355,1228` | Declarada |
| Reconciliar → `pode_agir_chamado` | Não deu para dizer lendo | Callback retorna antes da transição humana. `app/chamados/services/fecho_runtime.py:158-173` | Limite provisório |

**Três ligações adicionais saem do limite por caminhos que a leitura de 24/12 deixou passar.**

- S143 recebe o fecho por ausência com pergunta validada ainda sem materialização. Ela passa pelo filtro do S128, C6 responde falso e a tranca é consultada diretamente. `app/chamados/models.py:2149`, `app/chamados/services/disputa_emissao.py:2224,2348,2352`.
- Uma reabertura pode acordar o cartório enquanto outra cobrança do mesmo dia foi absolvida. O E2 consulta perguntas do colaborador inteiro e alcança tanto a tranca da pergunta quanto a do período. `app/ponto/services/cartorio.py:1854,1862,2254`, `app/chamados/reconciliador.py:748,804,855`.

## 3. Volta do patch

Cinco arquivos conservam exatamente o hash da base do anexo. O registro mudou. A aplicação integral do patch [nao verificado].

| Arquivo | Situação e resolução |
|---|---|
| `app/core/juizes.py:1524` | Hash diferente. Contexto final preservado, quatro linhas adiante. Reaproveitar a inserção sobre o registro atual. |
| `app/core/management/commands/gerar_diagrama.py:435` | Hash igual. Reaproveitar. |
| `app/core/mapa/contrato.py:157` | Hash igual. Reaproveitar leitura do valor de `JUIZES`. |
| `app/core/tests/test_piramide_dos_juizes.py` | Arquivo novo do anexo, ausente na cópia. |
| `app/core/tests/test_selo_mapa_contrato.py:34` | Hash igual. Reaproveitar. |
| `bin/tests/test_juiz_novo_tem_corte.sh:28` | Hash igual. Reaproveitar a leitura corrigida e a base somente conferida. |
| `bin/tests/juizes_antes_da_trava.txt:38` | Hash igual. Entram as duas autoridades históricas do motor. |

O conflito previsto é de conteúdo. O registro ganhou quatro perguntas e baixou dois pendentes. O teste guardado ainda exige ligações reais no limite. Atualizar essas expectativas e as coordenadas das provas. `app/core/juizes.py:217,769,772,825,833,1350`, `app/docs/CORTES.md:4702`.

## 4. Ligações novas, por família

| Família e dona | Achado | Destino |
|---|---|---|
| Turno, O280 | Novo `vao_da_jornada`. `app/core/juizes.py:217`, `app/ponto/turnos.py:393` | Camada 1 |
| Tela, FOLGA-NO-RESOLVER-DIA | Novo `abono_oferecido_no_dia`. `app/core/juizes.py:769`, `app/colaboradores/services/calendario.py:115` | Camada 2 |
| Tela, UNIFORMES | Novo `dias_uteis_decorridos`. `app/core/juizes.py:772`, `app/colaboradores/services/uniformes.py:215` | Camada 1 |
| Escala, ESCALA-BOTAO-ADMIN | Novo `escala_descreve_a_pessoa`. `app/core/juizes.py:1350`, `app/escala/services/escala_descreve.py:19` | Camada 2 |

- **Motor O280:** o V3 consome vínculo, marcos, períodos e pausa pelas autoridades existentes. Leituras certas de consumidor. `app/ponto/calculador/dia_e_pares.py:31,38,100`, `app/ponto/calculador/cadastro.py:40,68`, `app/ponto/calculador/pausa_janela.py:39,56`.
- **Limites novos do motor:** `turnos_do_colab`, `turno_aberto_de` e `classificar_export` alcançam estaticamente `vao_da_jornada`. O argumento `jornada_v3=False` corta esses percursos. Dona O280, limite ESMERIL-V2. `app/ponto/turnos.py:1193,1341,1582,2092,2444`, `app/folha/export.py:587,995`.
- **Resolver:** abono → janela, vínculo, K9, K4 e F6. Certas, declarar. `app/colaboradores/services/calendario.py:128,134,142`, `app/ponto/services/fechamento.py:2076,2083,2110`. Tarefa → abono fica no limite pelos parâmetros padrão. `app/colaboradores/services/calendario.py:404,1052,1075`.
- **Folha, AUSENCIA-UMA-VIGENTE:** `classificar_export` → janela e cobertura de ausência. `status_do_dia_lavrado` → janela. Certas, declarar. `app/folha/export.py:1179,1258,139,168`, `app/ponto/turnos.py:2963`, `app/ponto/status_dia.py:328`.
- **Escala:** `escala_descreve_a_pessoa` → vínculo. Certa, declarar. `app/escala/services/escala_descreve.py:38`, `app/core/feriados.py:159`.
- **Central:** novos consumidores de pergunta respondida, entrega e mensagem não lida. `app/chamados/services/resolver_lavrado.py:110`, `app/chamados/views_resolver.py:251`, `app/chamados/services/fio.py:677`.
- **Folha gestão:** consumidores de prontidão, tranca e classificação. `app/folha/services/gestao_fechamento.py:114,125,144`.
- **Contas, ESCOPO-POR-BASE:** novos leitores de desligamento e permissões. `app/core/views_contas_setores.py:193,269`, `app/colaboradores/services/estrutura.py:252,354`.

Os três últimos são consumidores. A guarda de composições trabalha entre autoridades. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:21,27-35`.

Nenhuma nova ligação proibida foi demonstrada nesses casos. Saldo completo de dívidas, ciclos e incertezas da primeira rodada [nao verificado].

## 5. Tempo

- O custo maior é ler e analisar a árvore, resolver os imports e percorrer auxiliares até cada autoridade. A base já permite indexação por arquivo. `app/core/management/commands/gerar_diagrama.py:435,520,610,723`.
- No guardado, o selo de recálculo analisa novamente os Python e a enumeração de ciclos percorre caminhos repetidos. Reutilizar fontes, AST, índice e grafo entre os quatro selos. Referência de encaixe `app/core/management/commands/gerar_diagrama.py:579`.
- Medir o recorte isolado nas duas máquinas. O teto é 60 segundos em cada uma. `app/docs/CORTES.md:4705`. Tempo efetivo na pista e VM [nao verificado].

## 6. Tamanho e ordem

Estimativa além do guardado, sem contar declarações [nao verificado].

| Trabalho | Guarda | Testes | [nao verificado]
|---|---:|---:|
| Dívidas nominais, catraca e mensagem de erro | 21 | 28 |
| Reclassificação das ligações e expectativas | 0 | 26 |
| Reutilização das leituras e procura de ciclos | 27 | 22 |
| Conferência das novas perguntas e regressões | 0 | 24 |
| **Total estimado** | **48/60** | **100/120** |

Ordem: reaplicar, reconciliar as sete ligações e os limites, classificar o registro atual, apurar o saldo estático, inscrever dívidas com dona, RED, defeitos plantados, medir os 60 segundos, verificador, suíte, bateria e leitura final. `app/docs/CORTES.md:4701-4714`.

A vez obedece às esperas registradas, incluindo as posteriores da gaveta e dos colaboradores. `app/docs/CORTES.md:4829,4860,5038`.

PERGUNTAS DE LEI: 0

## 01/01 00:10 · sessao 1012fc37a629 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 6 | proximo: suite do comboio | onde: app/templates/colaboradores/lista.html:18

**1. Bloqueio anterior curado a 480, 600 e 768px.** A mesma regra atende às três larguras. `app/templates/colaboradores/lista.html:18-23`.

Sejam Tₙ a largura do texto normal de n pixels e Eₙ o espaço em branco entre texto e marca.

| Marca | Antes da peça | Agora |
|---|---|---|
| senha | T₉ + 8 + 4 + E₁₁ | T₉ + 8 + 4 + E₁₁ |
| rev | T₉ + 8 + 2 + E₁₂ | T₉ + 8 + 2 + E₁₁ |
| A definir | T₁₁ + 12 | T₁₁ + 12 |

Fonte da conta: anexo x_2, `app/templates/colaboradores/partials/_lista_tabela.html:19-34`, `app/templates/colaboradores/lista.html:19-22`, `app/static/css/hasner-ponto.css:434-456`.
A borda soma zero, o nome começa a 6px e o espaço entre nome e marca não cresce. As larguras absolutas e a visibilidade integral de todas as marcas [nao verificado]. `app/colaboradores/tests/test_lista_no_modelo.py:33-35`.

**2. Escopo.** Somente nome e posto dentro de `#col-tabela`. Situação, Férias, gaveta e outras telas ficam fora dos seletores. `app/templates/colaboradores/lista.html:18-23,70`, `app/templates/colaboradores/partials/_lista_tabela.html:37-44`, `app/templates/core/_drawer_generico.html:4`.
Chrome desde 104 e Safari desde 16.4 aceitam essa sintaxe [nao verificado]. Navegador antigo sem esse suporte ignora o bloco estreito e volta às marcas maiores da volta 1. `app/static/css/hasner-ponto.css:498-506`.

**3. A partir de 769px, igual à volta 1.** Flex, intervalo de 4px e proteção das marcas preservados. `app/templates/colaboradores/lista.html:24-28`.

**4. Nenhuma regressão nova identificada.** O anexo x_5 registra cinco execuções verdes e onze mutantes derrubados. A nova prova cobre as três larguras nas duas cascas. `app/colaboradores/tests/test_lista_no_modelo.py:31-35,76-83`.
Consultas antes/depois iguais: 14/14 na lista e página 2, 13/13 em Postos. Fotos conferidas pela sessão. `x_8_medidas.txt:1-2` (anexo fornecido).

**5. Teto respeitado.** Produto 42/50. Teste 90/90 (87 + 2 + 1), contando as adições do x_2. `app/templates/colaboradores/lista.html:18`, `app/colaboradores/tests/test_lista_no_modelo.py:87`, `app/core/tests/test_modelo_da_casa.py:22,37`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167`.

**Fila de teste:** permanecem os seis pontos anteriores, inclusive a cobrança automatizada da igualdade de consultas, agora medida pela sessão. `x_3_leitura_anterior.md` (anexo), `app/core/tests/test_selo_performance.py:157`.
RED cronologicamente anterior à cura [nao verificado].

## 01/01 00:09 · sessao 67d66f0dd92d · - · - · origem=Ronald (tmux)

**Novas perguntas.** Quatro inclusões no registro comparado ao anexo de 24/12:

- `vao_da_jornada`, camada 1, O280. `app/core/juizes.py:217`, `app/ponto/turnos.py:393`, `app/docs/CORTES.md:3928`.
- `abono_oferecido_no_dia`, camada 2, FOLGA-NO-RESOLVER-DIA. `app/core/juizes.py:769`, `app/colaboradores/services/calendario.py:115`, `app/docs/CORTES.md:3424`.
- `dias_uteis_decorridos`, camada 1, UNIFORMES. `app/core/juizes.py:772`, `app/colaboradores/services/uniformes.py:215`, `app/docs/CORTES.md:3864`.
- `escala_descreve_a_pessoa`, camada 2, ESCALA-BOTAO-ADMIN. `app/core/juizes.py:1350`, `app/escala/services/escala_descreve.py:19`, `app/docs/CORTES.md:3730`.

Não identifiquei pergunta antiga retirada. Trocas de referência antigas [nao verificado].

**Composições novas certas**

- Abono → `janela_atual`, `vinculo_do_dia`, K9, K4 e F6. `app/colaboradores/services/calendario.py:128`, `:134`, `:142`, `app/folha/export.py:139`, `app/ponto/services/veredito_celula.py:45`, `app/ponto/services/fechamento.py:2079`, `:2086`, `:2112`. TT11 também entrega sua resposta ao abono pelo dicionário (`calendario.py:131`, `:1067`), leitura que o detector AST guardado pode omitir.
- Folha: `classificar_export` → `janela_atual` e `cobertura_ausencia_periodo`. `app/folha/export.py:1179`, `:1258`, `:245`, `:241`, `:162`, `:139`, `:168`, `app/ponto/turnos.py:2963`. Dona AUSENCIA-UMA-VIGENTE, `app/docs/CORTES.md:3377-3385`.
- `status_do_dia_lavrado` → `janela_atual`, mesma dona. `app/ponto/status_dia.py:221`, `:328`, `app/folha/export.py:144-146`, `:139`.
- `escala_descreve_a_pessoa` → `vinculo_do_dia`, `app/escala/services/escala_descreve.py:38`, `app/core/feriados.py:159`. Lê também turnos da carga em `escala_descreve.py:40`; resolução estática [nao verificado].

**Limites novos**

- `turnos_do_colab`, `turno_aberto_de`, `classificar_export` → `vao_da_jornada`. Os auxiliares alcançam o pareador (`app/ponto/turnos.py:2009`, `:3367`, `:2092`, `:2485`, `:2444`, `app/folha/export.py:995`, `:587`, `app/ponto/turnos.py:3194`), mas `jornada_v3=False` corta a leitura (`turnos.py:1193`, `:1320`, `:1568`). Ativação exclusiva pelo motor novo `app/ponto/calculador/dia_e_pares.py:38`. Dívida de duplicação tem dona O280, fatia 13 (`app/docs/CORTES.md:3928`). Limite do leitor, ESMERIL-V2.
- `tarefa_do_dia` → `abono_oferecido_no_dia`. `app/chamados/services/tarefa_do_dia.py:795` alcança `app/colaboradores/services/calendario.py:369`, mas os parâmetros padrão `:404-405` conservam `com_abono=False` em `:1052`, impedindo `:1075-1077`.

**Novos consumidores**

- Motor O280: vínculo e marcos (`app/ponto/calculador/dia_e_pares.py:31-38`, `:100`, `cadastro.py:40`, `:68`), períodos e pausa (`pausa_janela.py:39`, `:56`), leituras autorizadas em `app/docs/CORTES.md:3928-3932`.
- Central: `pergunta_respondida` (`app/chamados/services/resolver_lavrado.py:110`), `competencia_entregue` (`app/chamados/views_resolver.py:251`), `mensagem_nao_lida` (`app/chamados/services/fio.py:677`). Baixas de passivo registradas em `app/core/juizes.py:825-826`, `:833-835`.
- Folha-GESTAO-ETAPA-4 lê `prontidao`, `periodo_trancado`, `classificar_export` em `app/folha/services/gestao_fechamento.py:114`, `:125`, `:144`. Dona em `app/docs/CORTES.md:3826`.
- Contas, ESCOPO-POR-BASE: lê `esta_desligado` em `app/core/views_contas_setores.py:269` e `app/colaboradores/services/estrutura.py:252`, `:354`. Direitos por `tem_acao`, `views_contas_setores.py:193`, `app/colaboradores/mixins.py:348`. C4 segue por competências do usuário e setor ativo (`app/chamados/utils.py:63-80`, `mixins.py:115-139`). Nenhuma composição nova de C4 demonstrada.

A guarda de composições opera entre autoridades, portanto consumidores novos isolados não geram arestas entre juízes (`app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:21`, `:27-35`, `:68`). Saldo completo e incertezas novas [nao verificado].

## 01/01 00:08 · sessao 43e126aeaa41 · - · - · origem=Ronald (tmux)

| Ligação | Caminho | Lista | Prova |
|---|---|---|---|
| Órfã → períodos | Não | Limite | `app/escala/services/regeneracao.py:138,151`; `app/chamados/juizes.py:133` |
| Órfã → vínculo | Não | Limite | Mesmo corte `fortes=True`, `app/chamados/juizes.py:133` |
| Órfã → virada | Não | Limite | Mesmo corte `fortes=True`, `app/chamados/juizes.py:133` |
| Tarefa → decidir tipo | Não | Limite | `app/colaboradores/services/calendario.py:369,404,1085`; `app/ponto/services/veredito_celula.py:434` |
| Tarefa → F6 | Não | Limite | `app/chamados/services/tarefa_do_dia.py:635`; `app/colaboradores/services/calendario.py:993,1052,1075`; `app/ponto/services/fechamento.py:2049,2097` |
| Tarefa → eventos | Não | Limite | `app/ponto/services/espelho.py:407`; `app/relatorios/cartao_pela_celula.py:363–367` |
| Tarefa → dia encerrado | Não | Limite | Mesmo corte da leitura mensal. `app/relatorios/cartao_pela_celula.py:363–367`; `app/ponto/services/fechamento.py:494–506` |
| Reconciliar → tranca da pergunta | **Sim** | Declarada | Signal S143 em `app/chamados/signals.py:99–127`; `app/chamados/services/disputa_emissao.py:2323,2352` |
| CSF → tranca da pergunta | Não | Limite | `app/ponto/supra_juiz.py:714,759`; `app/chamados/models.py:2150` |
| Abrir → tranca da pergunta | **Sim** | Declarada | `app/chamados/models.py:1552,338`; `app/chamados/signals.py:233`; `app/ponto/services/cartorio.py:2254–2258`; `app/chamados/reconciliador.py:748,855` |
| Abrir → período trancado | **Sim** | Declarada | Mesmo sinal e E2; `app/chamados/reconciliador.py:748`; `app/chamados/juizes.py:1355–1356,1228` |
| Abrir → permissão | Não deu para dizer lendo | Limite provisório | `app/chamados/models.py:1122,1483`; `app/chamados/services/trilha_reabertura.py:35–38` |
| Reconciliar → permissão | Não deu para dizer lendo | Limite provisório | `app/chamados/services/silencio_ausencia.py:105`; `app/chamados/services/fecho_runtime.py:158–173`; `app/chamados/services/disputa_emissao.py:2175,2385` |

Ocorrência dos caminhos em produção [nao verificado].

## 01/01 00:08 · sessao 97cd6cde7541 · - · - · origem=Ronald (tmux)

**As quatro ligações continuam alcançáveis.**

- `tarefa_do_dia → aplicar_tolerancia`: calendário do colaborador (`app/colaboradores/urls.py:34`, `app/colaboradores/views.py:2264`) → `_ligar_resolver_f1a` (`app/colaboradores/services/calendario.py:1085`, `:275`) → tarefa sem rota (`app/chamados/services/tarefa_do_dia.py:1328`, `:787`) → calendário de competência anterior (`app/colaboradores/services/calendario.py:369`, `:833`) → apuração antes de `somente_abertos` (`app/ponto/services/espelho.py:399`, `:407`, `:1257`) → motor antigo (`app/core/regua_cct.py:517`, `app/ponto/services/fechamento.py:419`) → motor comercial (`app/ponto/motor_calculo_v2.py:3793`, `:2914`, `:3784`, `:2642`). Também alcançável pelo corpo do juiz no cron da Folha que lavra a competência anterior (`app/config/crons.py:1801`, `app/folha/management/commands/lavrar_retrato_folha.py:172`, `app/folha/retrato_folha.py:1473`, `:1645`, `app/folha/fora_da_folha.py:263`, `:76`). A otimização da competência corrente permanece (`app/colaboradores/services/calendario.py:349-359`).
- `reconciliar_por_ausencia → motivo_do_veto` e `→ fio_vivo`: sinal de ausência, depois do commit (`app/ponto/signals.py:305-318`) → reconciliação de chamado vivo, ausência aprovada, premissa morta e sem conversa pendente (`app/chamados/services/silencio_ausencia.py:95-106`, `:125-131`) → callback (`app/chamados/services/fecho_runtime.py:158-173`) → reconciliar e salvar (`app/chamados/models.py:704-710`, `:338`) → sinal síncrono do chamado (`app/chamados/signals.py:205-238`) → cartório (`app/ponto/services/cartorio.py:2510`, `:1130`) → `fio_vivo` quando resta chamado vivo (`:1648`), e veto da impressão (`:1657`, `:1580`). A proteção O66 do cartório só corta a lavra fora do vínculo em competência fechada (`:1313-1329`).
- `ChamadoColaborador.abrir → competencia_entregue`: sinal da batida, depois do próprio cartório (`app/ponto/signals.py:245-254`) → reconciliador (`app/chamados/reconciliador.py:1877`, `:1996`, `:2091`) → reemissão C2 (`:1209`) → renascimento do chamado encerrado (`app/chamados/models.py:1022`, `:1122`, `:1552`, `:338`) → mesmo sinal de chamado → cartório (`app/ponto/services/cartorio.py:2510`, `:1130`, `:1674-1679`) → consulta da entrega (`:1426-1434`, `app/chamados/services/vigia_fio.py:853-861`, `app/folha/export.py:731`). A ata anterior sem marca de ponta e uma ponta agora descoberta permitem `exigir_trava=False`, inclusive em ordem inversa (`app/ponto/services/cartorio.py:1066-1073`, `:2473`). Outra porta, pelo nascimento, é a justificativa do colaborador (`app/ponto/urls.py:38`, `app/ponto/views.py:1665`, `app/ponto/services/justificativa.py:77-107`). Uma entrada selecionável ainda sem saída pode já estar expirada pelo relógio (`app/ponto/turnos.py:2100-2133`).

**Limite adicional que tem caminho:** `reconciliar_por_ausencia → dia_da_pergunta_trancado`. O sinal S143 do fecho chama S128 (`app/chamados/signals.py:99-127`, `app/chamados/services/disputa_emissao.py:2189-2210`). Pergunta validada ainda sem materialização pertence à carga (`:2224-2229`), não prende CSF (`app/chamados/models.py:2149`), nem a guarda de viva (`app/chamados/juizes.py:1627-1629`, `app/chamados/models.py:470-474`). No S128, C6 responde falso pela validação e a linha seguinte consulta diretamente a tranca (`app/chamados/services/disputa_emissao.py:2348-2352`). Declarada.

`reconciliar_por_ausencia → pode_agir_chamado` e `abrir → pode_agir_chamado` permanecem limite pelos percursos examinados. O callback encerra sem transição humana (`app/chamados/services/fecho_runtime.py:158-173`). As reaberturas do renascimento e do S143 não fornecem autor nem motivo (`app/chamados/models.py:1122`, `app/chamados/services/disputa_emissao.py:2174`, `:2385`). O retorno antecede a permissão (`app/chamados/services/trilha_reabertura.py:34-38`).

Ocorrência efetiva em produção e data exata de introdução das proteções atuais [nao verificado].

## 31/12 23:59 · sessao 3f1b0b39a785 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes | onde: app/chamados/tests/test_central_supervisor.py:70

- **T-1 — linha 70.** Cada combinação de rota e supervisor aquece o cache antes da medição. As exigências originais permanecem na linha 72.
- **T-2 — linhas 81–83.** Espaço abre o seletor após Tab. O adaptador DevTools fornece o texto da tecla em `app/core/tests/test_smoke_supervisao_campo.py:145`. Home, setas e Enter completam a escolha.
- **T-3 — linhas 81–92.** Ramo do mouse e conferências preservados, inclusive console sem erros.

**Mutantes para o Code:** remover o aquecimento da linha 70 reproduz a queda da contagem. Remover a abertura por Espaço da linha 81 reproduz a navegação que cancela pedidos.

**Teto:** 93 → 93 linhas. Somente o arquivo autorizado foi alterado. Sintaxe Python e `git diff --check` conferidos.

Resultado no Chromium e na suíte: [nao verificado]. [nao verificado]

## 31/12 23:54 · sessao 2284e415c806 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED e mutantes | onde: app/colaboradores/tests/test_lista_no_modelo.py:31

**Cura entregue na cópia.**

- **C-1:** restauradas as medidas anteriores abaixo de 769px. `app/templates/colaboradores/lista.html:18-23`
- **C-2:** proteção e letra de 11px preservadas no desktop. `app/templates/colaboradores/lista.html:24-28`
- **C-3:** borda zerada e margens restauradas. `app/templates/colaboradores/lista.html:19-21`
- **C-4:** prova das três marcas e do nome curto a 480, 600 e 768px. `app/colaboradores/tests/test_lista_no_modelo.py:31-35,67,76`
- **C-5:** diff restrito aos dois arquivos autorizados. `app/templates/colaboradores/lista.html:18` e `app/colaboradores/tests/test_lista_no_modelo.py:31`

### Teto

| Arquivo | Adições | Remoções |
|---|---:|---:|
| Produto | 6 | 0 |
| Teste | 7 | 7 | [nao verificado]

Produto **6/8**. Teste **87/87 linhas**. `git diff --numstat` conferido. [nao verificado]

### Conta da largura a 480px

T representa a largura do texto na fonte e no peso indicados. Valores incluem padding e margem esquerda.

| Marca | Antes da volta 1 | BASE atual | Após a cura |
|---|---|---|---|
| senha | T₉ + 12px | T₁₁ seminegrito + 16px | T₉ + 12px |
| rev | T₉ + 10px | T₁₁ seminegrito + 16px | T₉ + 10px |
| A definir | T₁₁ + 12px | T₁₁ seminegrito + 16px | T₁₁ + 12px |

`app/templates/colaboradores/lista.html:19-22`, `app/static/css/hasner-ponto.css:498-506` e anexo `x_2_volta1.patch`. Larguras efetivas no navegador [nao verificado].

### Dois defeitos para plantar

| Trecho literal | Troca |
|---|---|
| `font-size:9px` | `font-size:11px` |
| `border:0` | `border:1px solid transparent` |

Ambos em `app/templates/colaboradores/lista.html:19`. A falha esperada é `senha medida`, pela prova em `app/colaboradores/tests/test_lista_no_modelo.py:34`.

Sintaxe Python e `git diff --check` conferidos. RED, mutantes e execução no navegador [nao verificado].

## 31/12 23:50 · sessao 55c94db709ab · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: guardar a peça, encaminhar lista ao DP e emitir AVISO | onde: app/ponto/services/intervalo_admin.py:73

**Os bloqueios desta volta**

- **1. Dinheiro sem explicação.** Col592, 29/12, perdeu 3,60 h trabalhadas, desaparecendo também rubricas de HE, embora `ficou_aberto=False`. O vão confirmado era de 63 minutos. A guarda compara jornadas vizinhas e abertura de turnos, mas admite essa redução dentro do próprio dia. O I-7 não explica esse caso. A correção do valor resultante permanece [nao verificado]. `x_8_ensaio.md:26` (anexo), `app/ponto/services/intervalo_admin.py:72`.
- **2. Regressão na porta antiga do GPS.** A nova F6 lança `Recusa` ao retratar uma ponta confirmada em competência aprovada sem TXT. A Resolver captura `ValueError`, mas o detalhe antigo, fio e modal deixam a exceção escapar. A transação volta, porém a resposta de recusa prevista não chega. `app/ponto/registro_batida.py:384`, `:393`, `app/chamados/services/acoes_chamado.py:424`, `app/chamados/views_resolver.py:708`, `app/chamados/views.py:607`, `:802`, `:1142`.

**Conferência dos cinco pontos anteriores**

1. **B1 — Ordem das travas curada.** Resolver adquire Posto → Empresa → Colaborador e reconfere empresa e posto. As portas antigas adquirem Empresa → Colaborador, sem adquirir Posto nesse caminho. Os demais chamadores preservam os argumentos anteriores. `app/chamados/services/acoes_chamado.py:55`, `:395`, `app/chamados/services/fio.py:1026`, `:1337`, `app/chamados/views_resolver.py:648`, `:667`.
2. **B2 — Alcance curado.** A busca HTTP restringe a pessoa, o serviço repete a conferência sob trava e ambas as pontas pertencem ao mesmo colaborador. O teste contém recusa entre empresas e controle positivo. `app/ponto/views.py:3535`, `app/ponto/services/intervalo_admin.py:134`, `app/ponto/services/par_relampago_na_lista.py:189`, `app/colaboradores/tests/test_intervalo_admin_calendario.py:38`.
3. **B3 — Guarda compartilhada curada.** K10 e F6 alcançam a jornada e os instantes das duas pontas, inclusive a competência seguinte. Confirmar, desfazer e passada usam a mesma função. `app/ponto/registro_batida.py:374`, `:392`, `app/ponto/services/intervalo_admin.py:136`, `:177`, `app/ponto/tests/test_intervalo_admin.py:125`.
4. A passada registra a Pauta uma vez por confirmação e batida interveniente. Continua consultando o impedimento a cada minuto, sem repetir a gravação enquanto ele persistir. A oferta ficou apenas com K10, conforme permitido pelo contrato. `app/ponto/services/intervalo_admin.py:88`, `:177`, `:181`.
5. **B4 — Lote curado.** A captura exclusiva de `Recusa` envolve externamente o atomic. Contagens zeradas, motivo em `erros`, itens e batidas revertidos. Web, duas APIs e retomada consomem o resultado estruturado. `app/chamados/services/regularizacao_ext.py:105`, `:223`, `:240`, `app/chamados/views_regularizacao.py:222`, `app/api/views.py:3007`, `app/api/views_core.py:1312`.
6. **B5 — Prova sintética entregue.** 07:00–13:19 = 379 min, mais 14:19–15:20 = 61 min. Total trabalhado de 440 min. Previsto às 21:00 = 500−60 = 440. Às 20:00 = 440−60 = 380. Realizado limitado ao previsto. `app/ponto/tests/test_intervalo_admin.py:31`, `:74`, `:80`, `app/ponto/services/dia_pago.py:410`.
7. Com previsto de 380, a indenização anterior amplia o limite de HE para 440. Confirmado o intervalo, o limite volta a 380 e surgem 60 min de HE. Desfazer restaura a conta. `app/ponto/motor_calculo_v2.py:2126`, `:2164`, `:3894`.
8. No caso parcial, 20:30–21:30 contém 30 min dentro da base. Restam 60−30 = 30 min indenizáveis, acima da tolerância de dez minutos. L-031, L-097 e art. 71 §4 conforme a regra registrada. `app/ponto/tests/test_intervalo_admin.py:200`, `app/ponto/motor_calculo_v2.py:3717`, `app/docs/LEIS.md:80`.
9. O teste compara dia, soma da competência e fechamento mensal nas três etapas. Os valores esperados são independentes do resultado calculado. `app/ponto/tests/test_intervalo_admin.py:64`.

**O dia que não fecha**

- A guarda nova recusa a passagem de todos os turnos fechados para algum aberto. O teste ESEE comprova a permanência do turno aberto, mas não a existência de uma cobrança viva. `app/ponto/services/intervalo_admin.py:75`, `app/ponto/tests/test_intervalo_admin.py:169`, `:212`.
- O mecanismo do recuo nas horas é identificável. Marcar a pausa desativa a borda posicional da L-115. O motor passa a creditar somente os pares fechados que reconhece. `app/ponto/turnos.py:635`, `:671`, `app/ponto/motor_calculo_v2.py:2960`.
- Col468 recupera o trabalhado ao acertar a saída. Col243 recupera até mais que o anterior. Isso é compatível com a exceção da última entrada, condicionada à pendência viva. `x_8_ensaio.md:4` (anexo), `:15`, `app/docs/RELATO.md:348`.
- A confirmação mostra o par, o vão, o motivo e depois “Intervalo atualizado”. Não informa a redução de trabalhado. `app/templates/colaboradores/partials/_calendario_grade.html:145`, `app/ponto/views.py:3540`.
- A pendência pode aparecer no calendário, no chamado e na Resolver. Col243 merece atenção especial: tem previsto zero no ensaio, enquanto a cobrança parcial exige condições de previsão. O TXT consulta o veredito da célula para decidir retenção. Pendência efetivamente viva e retenção nesses oito dias [nao verificado]. `app/ponto/supra_juiz.py:373`, `:519`, `app/ponto/services/cartorio.py:2158`, `app/folha/export.py:1574`, `app/templates/colaboradores/partials/_calendario_grade.html:117`.
- O ensaio relata 30 confirmações, 30 reversões e nenhum vizinho alterado. Isso comprova reversibilidade no dado fornecido, deixando a correção financeira do caso col592 pendente. `x_8_ensaio.md:35` (anexo).

**Comboio, provas e teto**

- **Mudança de casa.** Os nomes têm uma definição no registrador e são importados pelo serviço. Não há dependência inversa encontrada. Comboio compatível estaticamente. `app/ponto/registro_batida.py:341`, `app/ponto/services/intervalo_admin.py:18`. Implantação efetiva [nao verificado].
- **Regressão de chão.** O registrador não consulta confirmação de intervalo na criação. Alterações de batidas comuns não acionam a derrubada. `app/ponto/registro_batida.py:175`, `:455`, `:478`, `:554`.
- **Mutantes anteriores.** O placar registra m1–m12 mortos pelas conferências correspondentes de união, dupla, limites, entrega, queda, lavra, permissão, Resolver e consultas. `x_7_placar.txt:13` (anexo), `app/ponto/tests/test_intervalo_admin.py:63`, `:95`, `:102`, `:140`, `:160`, `:177`, `app/ponto/tests/test_intervalo_admin_eventos.py:27`, `:64`.
- **Curas.** m13–m16 e m14b reproduzem os defeitos anteriores. m17 comprova a necessidade de relavrar, função que já existia antes desta volta. `x_7_placar.txt:25`, `x_2_so_a_volta.patch` (anexos). RED executado integralmente sobre a versão anterior [nao verificado].
- **Teto.** Recontagem das adições informadas: **390/390 produto, 340/340 teste**. Os quatro arquivos novos conferem com 205, 213, 68 e 47 linhas. Numstat independente [nao verificado], pois a cópia não contém metadados Git. `x_3_construtor.md` (anexo). [nao verificado]
- **Proibido.** Os diffs fornecidos preservam motor, turnos, escala, folha, crons, migrations e documentação. Sem juiz novo, exceção nominal ou afrouxamento identificado de teste. Proteção K10 presente e nenhuma barreira de chão acrescentada. `x_1_peca.patch`, `x_2_so_a_volta.patch` (anexos), `app/ponto/registro_batida.py:175`, `:374`. Rito completo do PROXIMO [nao verificado].

**Fila — seis itens**

- F1. Trava adicional de Empresa também na recusa GPS comum e no lote comum, já introduzida na peça anterior. `app/chamados/services/acoes_chamado.py:395`, `app/chamados/services/regularizacao_ext.py:115`.
- F2. Concorrência com aprovação mensal sem serialização pela empresa. `app/ponto/services/fechamento.py:1647`, `:1659`.
- F3. Cobertura da porta real do celular, calendário anterior à peça e todas as rubricas do vizinho. `app/ponto/tests/test_intervalo_admin.py:82`, `app/ponto/tests/test_intervalo_admin_eventos.py:21`, `app/colaboradores/tests/test_intervalo_admin_calendario.py:18`.
- F4. Resultados dos mutantes `n` citados não constam no placar fornecido [nao verificado].
- F5. Dois `except Exception` permanecem da primeira peça. A última volta acrescentou somente a captura específica do lote. `app/ponto/services/intervalo_admin.py:204`, `app/ponto/views.py:3541`, `app/chamados/services/regularizacao_ext.py:109`.
- F6. Motivo de recusa pode ser sobrescrito por outra dupla examinada. `app/ponto/services/intervalo_admin.py:61`.



## 31/12 23:49 · sessao ad704f98a413 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/he_diaria.py:127

Diff entregue na cópia, com o teto exato de **255/255 linhas de produto e 218/218 de teste**, medido por `git diff --numstat HEAD^`. [nao verificado]

### Entrega

| Ponto | Alteração |
|---|---|
| W-0 | Restaurada a dúvida integral pela volta da pausa. `app/ponto/calculador/noturno.py:69` |
| W-1 | Pendência pelo saldo autorizável, considerando tolerância, minutos legais e possível alteração da devolução. Cotas conhecidas preservadas. `app/ponto/calculador/he_diaria.py:127` |
| W-2 | Descanso entre blocos exige o piso de 15 minutos e identidade da jornada. `app/ponto/calculador/pontualidade.py:110` |
| W-3 | Abono integral preservado nas três guardas. `app/ponto/calculador/pontualidade.py:97` |
| W-4 | Recusa integral alcança indenizado zero. Causa da consulta preservada na guarda mista. `app/ponto/calculador/noturno.py:78` |
| W-5 | Retirado conforme W-0. `app/ponto/calculador/noturno.py:69` |
| W-6 | Comparação das duas hipóteses de pausa devida, considerando cadastro e ajuste individual. `app/ponto/calculador/intrajornada.py:29` |

### RED e defeitos plantáveis

Motivos do vermelho identificados por leitura. Execução na BASE e morte dos mutantes [nao verificado].

**W-1** — `test_B05_B08_tolerancia_ponta_e_classe`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:58`.

- RED esperado: pendência 20 em vez de 10.
- Mutante em `app/ponto/calculador/he_diaria.py:137`.
- Trocar `max(0,total-extra)` por `fora`.

**W-2** — `test_H13_saida_no_almoco`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:113`.

- RED esperado: o vão de dez minutos libera indevidamente a antecipada.
- Mutante em `app/ponto/calculador/pontualidade.py:115`.
- Trocar `not descanso` por `not any(r.fonte=='batida' for r in rs)`.

**W-3** — `test_B14_dia_misto_com_classificacao`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:138`.

- RED esperado: T8 apaga os zeros do abono integral.
- Mutante em `app/ponto/calculador/pontualidade.py:143`.
- Trocar a atribuição por `resposta[dia] = pendente._replace(causa=causa)`.

**W-4** — `test_V4_alcance_das_duvidas`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:150`.

- RED esperado: indenizado zero e recusa integral devolvem HE indeterminada.
- Mutante em `app/ponto/calculador/noturno.py:79`.
- Acrescentar `and getattr(intrajornada.get(dia),'indenizado',None) != 0` à condição.

**W-6** — `test_B11_B12_curta_e_folga`, `app/ponto/tests/test_v3_intrajornada_julgada.py:126`.

- RED esperado: consulta falhada devolve devido zero onde deveria existir dúvida.
- Mutante em `app/ponto/calculador/intrajornada.py:29`.
- Substituir a construção das duas hipóteses por `pisos = {piso}`.

### Ressalvas para a verificação

- O caso de origem usa janela desligada no teste. Com janela ativa, a exclusão da entrada antecipada permanece regida por `app/ponto/calculador/pausa_janela.py:124`. A resposta de trabalho nesse cenário [nao verificado].
- O teto permitiu um RED por ponto. Os casos adicionais de conversão legal, devolução incerta e equivalência da pausa efetiva ainda precisam de confirmação [nao verificado].
- AST dos seis arquivos alterados e `git diff --check` passaram. Suíte, bateria anterior, mutantes e igualdade do dinheiro [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 31/12 23:47 · sessao 39d3be9599d4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: proteger as marcas a 480 e repetir a prova | onde: app/templates/colaboradores/lista.html:18-22

### 1. Pronto, item por item

- **L-1 — Entregue.** Título `h1` com total. `app/templates/colaboradores/lista.html:29`.
- **L-2 — Entregue.** Quatro campos do modelo, sem lupas. `app/templates/colaboradores/lista.html:41-57`, `app/templates/core/_filtro_praca.html:3-7`.
- **L-3 — Entregue.** Sete colunas, letra 11, altura 28, chaves e valores preservados. `app/templates/colaboradores/partials/_lista_tabela.html:2-46`.
- **L-4 — Parcial.** Marcas corretas, porém falta proteção contra corte no celular. `app/templates/colaboradores/lista.html:18-22`.
- **L-5 — Entregue.** Três botões com medidas da casa. `app/templates/colaboradores/lista.html:30,58-59`.
- **L-6 — Entregue.** `data-nome` na linha. `app/templates/colaboradores/partials/_lista_tabela.html:16`.
- **L-7 — Entregue.** Nome e paginadores são botões nativos. `app/templates/colaboradores/partials/_lista_tabela.html:21,59,63`.
- **L-8 — Entregue.** Pelo patch fornecido, nenhuma mudança de view, permissão ou JavaScript de produto. `app/colaboradores/views.py:1256-1325`.
- **L-9 — Parcial.** Quebra dos filtros e rolagem preservadas. Proteção das marcas incompleta. `app/templates/colaboradores/lista.html:10,18-22,40`.
- **L-10 — Parcial.** Prova de navegador construída e verde no placar fornecido, com lacunas abaixo. `app/colaboradores/tests/test_lista_no_modelo.py:12-87`.
- **L-11 — Entregue.** Entrada na guarda e cobrança explícita do título. `app/core/tests/test_modelo_da_casa.py:22,37`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167`.
- Fotografias, RED anterior à cura e AVISO AO RONALD [nao verificado].

### 2. Informação e celular

**Bloqueio 1.** A proteção das marcas por flex só funciona a partir de 769px. A 480px, `senha` e `rev` disputam espaço com o texto, dentro de células com `overflow:hidden`. As marcas cresceram de 9 para 11px e ganharam padding. Há larguras de coluna em que a marca antiga cabia e a nova fica cortada. `app/templates/colaboradores/lista.html:15-22`, `app/static/css/hasner-ponto.css:442-456,512-519`.
- A prova de 480 termina após conferir quebra e rolagem. A ocorrência visual exata do corte nessa execução [nao verificado]. `app/colaboradores/tests/test_lista_no_modelo.py:32-33`.
- Nome, cargo, empresa, posto, situação e admissão continuam presentes. O posto conserva o truncamento anterior de 30 caracteres. `app/templates/colaboradores/partials/_lista_tabela.html:18-46`.

### 3. Gesto e nome na gaveta

- Clique no nome, clique na linha e Enter no nome chegam ao mesmo `onclick` da linha. O botão não possui segundo manipulador e seu `type="button"` impede submissão nativa. `app/templates/colaboradores/partials/_lista_tabela.html:16-21`.
- Paginadores preservam `page`, `q`, `situacao`, `empresa`, `praca`, `order` e `hx-push-url`. `app/templates/colaboradores/partials/_lista_tabela.html:59-63`.
- Aspas, apóstrofo e sinal de menor passam pelo escape normal do Django. O leitor usa `getAttribute` e o título usa `textContent`. `app/templates/colaboradores/partials/_lista_tabela.html:16,19`, `app/templates/core/_drawer_generico.html:18,118-128`.
- A prova cobra título exato e uma abertura por gesto. `app/colaboradores/tests/test_lista_no_modelo.py:24-27`.

### 4. Filtro comum e CSS

Nas nove inclusões, a mudança de praça é a mesma: borda nova e retirada da lupa. Permanecem largura de 150px, fonte, padding, canto, escolha, lista suspensa e sombra de foco. `app/templates/core/_filtro_praca.html:3-35`, `app/static/css/hasner-ponto.css:308-348`.

- Colaboradores e Postos. `app/templates/colaboradores/lista.html:57`, `app/templates/colaboradores/postos.html:36`.
- Afastados, Atestados e Absenteísmo. `app/templates/relatorios/afastados.html:18`, `app/templates/relatorios/atestados.html:22`, `app/templates/relatorios/absenteismo.html:20`.
- Benefícios, Horas do mês, Inconsistências e Férias vencendo. `app/templates/relatorios/beneficios_consolidado.html:30`, `app/templates/relatorios/horas_mes.html:26`, `app/templates/relatorios/inconsistencias.html:20`, `app/templates/relatorios/ferias_vencendo.html:24`.

O CSS novo mora no template da lista. Seus seletores correspondem aos elementos da tabela e não encontrei correspondência na gaveta. `app/templates/colaboradores/lista.html:15-22`, `app/templates/colaboradores/partials/_lista_tabela.html:20-31,59-63`.

### 5. Provas e fila

O placar fornecido registra cinco execuções da cura verdes e oito mutantes derrubados. Os totais esperados são escritos à mão, mas há seis pontos de fila. `app/colaboradores/tests/test_lista_no_modelo.py:34-85`.

1. Registrar Férias sem cor, conforme o aval. `app/templates/colaboradores/partials/_lista_tabela.html:42`.
2. IDs esperados saem da própria view testada. Uma ordenação errada comum aos dois caminhos pode passar. `app/colaboradores/tests/test_lista_no_modelo.py:69-71`.
3. Cobrar todos os filtros no endereço e nos campos após paginar. Hoje a prova confere página e IDs. `app/colaboradores/tests/test_lista_no_modelo.py:28-30`.
4. Cobrar cor computada e visibilidade integral das marcas, inclusive a 480. `app/colaboradores/tests/test_lista_no_modelo.py:32-33,43-44`.
5. Cobrar também clique direto na linha e nome com sinal de menor. `app/colaboradores/tests/test_lista_no_modelo.py:24-27,63`.
6. Medir igualdade das consultas antes e depois. O teto existente de 14 não prova igualdade. `app/core/tests/test_selo_performance.py:157,422-424`.

### 6. Teto e proibidos

Pelo patch fornecido, **36/50 linhas de produto e 90/90 de teste**. Nenhum caminho proibido alterado. `app/templates/colaboradores/lista.html:15`, `app/templates/colaboradores/partials/_lista_tabela.html:16`, `app/templates/core/_filtro_praca.html:3`, `app/colaboradores/tests/test_lista_no_modelo.py:87`.

Numstat contra o pai [nao verificado]. A cópia não contém o repositório Git.

## 31/12 23:44 · sessao 607949d310d1 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/chamados/tests/test_central_supervisor.py:33

Cura e testes entregues na cópia. HEAD confirmado em `8019f049256b34c875ebc0bcc15e4a710c12f1c3`, sem commit.

### Decisões

| Decisão | Implementação |
|---|---|
| S-1 | Conta única por `donos_dos_postos`, com postos efetivos ordenados e subconsulta de colaboradores. `app/colaboradores/services/estrutura.py:260` |
| S-2 | Consulta comum e validações de Equipe usam o mesmo recorte. `app/chamados/services/painel.py:135`, `:293` |
| S-3 | ETag incorpora o supervisor e seus postos efetivos. `app/chamados/views.py:994`, `:998` |
| S-4 | Campo opcional entre Praça e Urgência, com `autocomplete="off"`. `app/templates/core/_filtro_campos.html:33` |
| S-5 | Opções vindas da Gestão de campo, carregadas depois do retorno HTMX. `app/chamados/views.py:874`, `:878` |
| S-6 | Valor fora da lista preservado, com recorte vazio. `app/chamados/views.py:879`, `app/colaboradores/services/estrutura.py:265` |
| S-7 | Resolver guarda o supervisor atual na volta. O destino recebe lado, empresa, busca e praça. `app/templates/chamados/painel_gestao.html:590`, `:598` |
| S-8 | Memória e contador de Mensagens incorporam o supervisor. `app/templates/chamados/painel_gestao.html:202`, `:205` |
| S-9 | Provas escritas para origem, contraexemplos, navegador, Equipe, cobrança, lote e consultas. `app/chamados/tests/test_central_supervisor.py:33`, `:50`, `:63`, `:75`, `app/chamados/tests/test_e5b_cobrar_massa.py:96` |

### Censo A

| Leitor | Situação e referência |
|---|---|
| Entrada da Central | Feito. `app/chamados/views.py:864` |
| Consulta comum | Feito. `app/chamados/services/painel.py:135` |
| Universo vivo | Feito. `app/chamados/services/painel.py:157` |
| Fila | Feito. `app/chamados/services/painel.py:192` |
| Lista por pessoa | Feito. `app/chamados/services/painel.py:369`, `:551` |
| Detalhada | Feito. `app/chamados/services/painel.py:371`, `:467` |
| Contadores de estados | Herdam a consulta recortada. `app/chamados/services/painel.py:224` |
| Pílulas | Herdam a partição recortada. `app/chamados/services/painel.py:244` |
| Mensagens | Herdam a partição recortada. `app/chamados/services/painel.py:245` |
| Equipe, resoluções humanas e automáticas | Herdam a consulta comum. `app/chamados/services/painel.py:269`, `:279`, `:303` |
| Equipe, validações | Feito expressamente. `app/chamados/services/painel.py:293` |
| Placar vivo, navegador | Feito. `app/templates/chamados/painel_gestao.html:260` |
| Placar vivo, servidor | Feito. `app/chamados/views.py:994`, `:1036` |
| ETag | Feito. `app/chamados/views.py:998` |
| Gravado, página | Leitura condicionada à ausência de supervisor. `app/chamados/services/painel.py:254` |
| Gravado, placar | Feito pela tupla cumulativa. `app/chamados/views.py:1017` |
| Paginação por pessoa | Feito nos dois sentidos. `app/templates/chamados/partials/_lista_resumo.html:12`, `:17` |
| Paginação Detalhada | Feito nos dois sentidos. `app/templates/chamados/partials/_paginacao_chamados.html:6`, `:11` |
| Recorte efetivo | Feito nos dois modos. `app/templates/chamados/partials/_lista_resumo.html:2`, `app/templates/chamados/partials/_lista_chamados.html:2` |
| Volta de contexto | Herda o recorte publicado. `app/templates/core/_posicao_volta.html:66` |
| Memória de Mensagens | Feito. `app/templates/chamados/painel_gestao.html:202` |
| Pessoas retidas | A interseção existente usa os grupos recortados. `app/chamados/services/painel.py:361`, `:519` |
| Contador ao abrir fio | Feito. `app/templates/chamados/painel_gestao.html:476`, `app/chamados/views.py:1074` |
| Cobrar TODOS, navegador | Feito. `app/templates/chamados/painel_gestao.html:62` |
| Cobrar TODOS, servidor | Feito na consulta e no recorte assinado. `app/chamados/views_cobrar.py:164`, `:174`, `:236` |
| Arquivar em lote | Feito. `app/chamados/views_arquivar.py:141` |
| Busca e pedidos da lista | Incluem o nono campo pelo `hx_include` canônico. `app/chamados/views.py:889`, `app/templates/core/_filtro_busca.html:9` |
| Troca de modo, etiqueta e Limpar | Herdam `filtrosDaTela` e `pedirLista`. `app/templates/chamados/painel_gestao.html:348`, `:364`, `:624`, `:630` |

### S-10 e S-11

- **S-10:** conferência ampliada para qualquer marca com `hx-include`, independentemente de maiúsculas e minúsculas. Conferi isoladamente a expressão com as duas plantas fornecidas. As cinco afirmações permanecem no contrato. A execução do teste está [nao verificado]. `app/chamados/tests/test_contract_filtros_painel.py:29–80`
- **S-11:** `lavrado_em` passou a ser a hora fixa da cena mais uma hora, posterior à leitura inicial. `app/chamados/tests/test_central_filtro.py:100`

### Teto

Contagem obtida por `git diff --numstat HEAD`, somada ao arquivo novo.

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produto | 70 | 70 |
| Testes existentes | 38 | | [nao verificado]
| Novo `test_central_supervisor.py` | 93 | |
| Exceção S-10 | −1 | |
| **Total de testes** | **130** | **130** | [nao verificado]

A linha adicional de formatação da expressão de S-10 foi computada dentro do teto. Incluí a atualização da prova preexistente dos cinco campos no Modelo da Casa, conforme o item F do dossiê. `app/core/tests/test_modelo_da_casa.py:90`

A análise sintática dos Python, o limite de 160 colunas nas linhas acrescentadas e `git diff --check` passaram.

### Doze defeitos para plantar

Os testes indicados são candidatos à conferência da sessão. A queda efetiva de cada mutante está [nao verificado]. [nao verificado]

| Nº | Trecho literal → troca | Teste esperado vermelho | [nao verificado]
|---:|---|---|
| 1 | Remover `posto__ativo=True,` do filtro de vínculos. `app/colaboradores/services/estrutura.py:251` | `test_origem_e_combinacoes`, `app/chamados/tests/test_central_supervisor.py:33` |
| 2 | `donos.setdefault(vinculo.posto_id, vinculo.supervisor)` → `donos[vinculo.posto_id] = vinculo.supervisor`. `app/colaboradores/services/estrutura.py:256` | `test_origem_e_combinacoes`, `:33` |
| 3 | `aplicar = Colaborador.objects.exclude if valor == 'sem' else Colaborador.objects.filter` → `aplicar = Colaborador.objects.filter`. `app/colaboradores/services/estrutura.py:269` | `test_origem_e_combinacoes`, `:33` |
| 4 | `if f_supervisor not in ('', None):` → `if f_supervisor == 'sem' or str(f_supervisor).isdigit():`. `app/chamados/services/painel.py:133` | `test_origem_e_combinacoes`, `:33` |
| 5 | `_valid_base = _valid_base.filter(disputa__colaborador_id__in=recorte[1])` → `_valid_base = _valid_base.all()`. `app/chamados/services/painel.py:293` | `test_equipe_e_etag_por_dono`, `:50` |
| 6 | Remover `f_supervisor` da tupla em `not any(...)`. `app/chamados/services/painel.py:254` | `test_equipe_e_etag_por_dono`, `:50` |
| 7 | `recorte[0] if recorte else ()` → `()`. `app/chamados/views.py:998` | `test_equipe_e_etag_por_dono`, `:50` |
| 8 | `filtros.append(request.POST.get('supervisor_id', ''))` → `filtros.append('')`. `app/chamados/views_cobrar.py:164` | `test_filtro_colab_respeitado`, `app/chamados/tests/test_e5b_cobrar_massa.py:96` |
| 9 | `request.POST.get('supervisor_id', ''),` → `'',`. `app/chamados/views_arquivar.py:141` | `test_consultas_e_lote`, `app/chamados/tests/test_central_supervisor.py:63` |
| 10 | `'praca_id','supervisor_id','colab_id'` → `'praca_id','colab_id'` em `chaveLista`. `app/templates/chamados/painel_gestao.html:202` | `test_origem_no_navegador`, `app/chamados/tests/test_central_supervisor.py:75` |
| 11 | Remover `'f-supervisor',` da lista de campos de `abrirResolver`. `app/templates/chamados/painel_gestao.html:590` | `test_abre_com_filtros_da_tela_mesmo_sem_resposta`, `app/chamados/tests/test_smoke_central_abre_resolver.py:46` |
| 12 | Inserir `<button type="button" hx-get="?modo=lista" hx-include="#busca">Prova</button>` após o include dos campos. Repetir com tag e atributos em maiúsculas. `app/templates/chamados/painel_gestao.html:160` | `test_01_todo_hx_include_carrega_o_conjunto_completo`, `app/chamados/tests/test_contract_filtros_painel.py:29` |

### Provas pendentes

- RED nos testes sobre a base, queda dos doze mutantes e suíte [nao verificado]. [nao verificado]
- Geometria a 1920 e 1366, números 6/9, 3/4 e 5/7, e consultas constantes em execução [nao verificado]. `app/chamados/tests/test_central_supervisor.py:33`, `:63`, `:75`
- O ramo de mouse abre o seletor por clique real e usa teclas nativas para escolher a opção. A seleção diretamente no menu nativo apenas pelo mouse está [nao verificado]. `app/chamados/tests/test_central_supervisor.py:80`
- Identidade byte a byte dos demais consumidores [nao verificado]. `app/chamados/tests/test_central_filtro.py:38`

**LEI-AKITA:** origem `app/colaboradores/services/estrutura.py:260`, testemunha `app/chamados/services/painel.py:114`, RED `app/chamados/tests/test_central_supervisor.py:33`, demais leitores no Censo A, juízes novos = 0, padrão Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 23:37 · sessao 74eaff7bdfbd · SMOKE-SUPERVISAO-CAMPO-FOCO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e 12 rodadas | onde: app/core/tests/test_smoke_supervisao_campo.py:53

Cura aplicada na cópia, sem commit. [nao verificado]

- **F-1.** A contagem permanece ativa até a resolução de `text()` e a próxima tarefa do navegador, após a troca do quadro. (`test_smoke_supervisao_campo.py:53-59`, `_supervisores_script.html:254-259`)
- **F-2.** Respostas 2xx e 409 chegam a `text()` nas linhas 254, 599 e 667 do script. Redirecionamento e HTTP 500 são rejeitados nas linhas 165-166. Expiração e cancelamento rejeitam a promessa antes de criar a resposta. (`test_smoke_supervisao_campo.py:44-59`)
- **F-3.** O `text()` da resposta presa é preservado pelo `bind`. (`test_smoke_supervisao_campo.py:52-56`)
- **F-4.** Prazo e conferência estrita do foco preservados. (`test_smoke_supervisao_campo.py:84,103,308`)

**Teto:** 5 inserções, 0 remoções, 1 arquivo, zero alterações de produto, conforme `git diff --numstat HEAD`. Sintaxe Python e `git diff --check` aprovados.

**RED para plantar**

Substituir temporariamente a linha 52 pelo trecho abaixo, imediatamente antes da cura. O atraso incide sobre o quinto pedido, correspondente à releitura após a recusa.

```javascript
    if (resposta.presa) retorno.text = async () => resposta.corpo;
    if (leituraPagina && resposta === respostas[4]) {
      const ler = retorno.text.bind(retorno);
      retorno.text = async () => {
        await new Promise(resolve => setTimeout(resolve, 200));
        return ler();
      };
    }
```

- **Mutante:** retirar as cinco linhas da cura, mantendo o atraso plantado.
- **RED esperado:** `Foco perdido quando o posto saiu da lista`. (`test_smoke_supervisao_campo.py:308`) [nao verificado]
- **Verde esperado:** a conferência acontece após a devolução do foco. (`_supervisores_script.html:289,325`) [nao verificado] [nao verificado]

Suíte, banco e 12/12 rodadas [nao verificado], conforme a restrição de execução. [nao verificado]

## 31/12 23:37 · sessao fdb33edcec24 · O280 · leitura · origem=Code

RESUMO: redução possível, W-1 precisa de correção | proximo: volta 3 | onde: CLAUDE.md:277–282

C = `app/ponto/calculador/`. T = `app/ponto/tests/`. Anexos conforme o texto fornecido. Numstat independente contra o pai [nao verificado].

**1. REGRA**

- O aval determina guardar quando “Passou disso, ou acabaram as voltas”. Hoje nenhuma dessas condições ocorreu. `x_3_aval_e_contratos.md:21`. [nao verificado]
- A ENTRADA-DE-OBRA diz literalmente “Dentro do teto, o LACO decide pela lei viva entre continuar, reduzir escopo ou redesenhar.” `CLAUDE.md:278–279`.
- Os achados impedem o pouso. Nenhuma linha examinada obriga a guardar antes da terceira volta. `CLAUDE.md:166–172,230–234`. [nao verificado]

**2. W-0 CONFIRMADO**

- Retirar `volta_incerta`, restaurar `if causas:` e retirar as linhas 78–93 devolve o retorno anterior à volta 2, com números indeterminados e causa escrita por rubrica. Igualdade com o pai original [nao verificado]. `C/noturno.py:69–93`.
- Saem 17 linhas de produto e quatro de teste. `T/test_v3_he_diaria_dos_julgados.py:149–152`.
- Nenhuma resposta expressa do dono exige V-4(b). A entrega retirada nasceu no contrato da sessão. `x_3_aval_e_contratos.md:6–11`.
- Alcance fornecido: 34 dias de 27.333. O alcance posterior à redução [nao verificado]. `x_5_alcance.txt:9–31`.

**3. CURAS E CONTRAEXEMPLOS**

**W-1 — A fórmula literal é insuficiente.** Uma substituição, incremento zero no numstat estimado. `C/he_diaria.py:131`.

- Base 470 + ponta 20 − previsto 480 = pendência 10. Com declarada de 10, base 480 e ponta 20, pendência 10, decidida 10, autorizada 20. `C/he_diaria.py:117–136`.
- B09 exige teto efetivo 480 e desconto do excedente legal já decidido. 617,142857 − 480 = 137,142857 decididos, pendência zero. Mais 30 minutos noturnos na saída produzem 34,285714 legais pendentes. `C/he_diaria.py:122–131`.
- Contraexemplo: escala 08–13, pausa 10–11, marcas 08:30/10/10:30/15. Base 240, fora 120, devolução atual zero. Autorizado, trabalho 360, devolução 30, HE 90. W-1 daria 120. `C/intrajornada.py:25–38,79–85`.
- A entrada excluída pode faltar nos trechos de trabalho. A conversão legal precisa considerar isso. `C/pausa_janela.py:119–130`.
- Preservar B05: cinco minutos tolerados dão zero, seis dão seis. Aplicar a tolerância também ao total autorizável. `C/he_diaria.py:129–130`; `T/test_v3_he_diaria_dos_julgados.py:38–44`.
- Redução corrigida: calcular o número quando demonstrável. Quando a autorização puder mudar a devolução ou faltar a medida legal da ponta, publicar pendência indeterminada com causa, preservando cotas decididas. Orçamento de nove linhas adicionais de produto e uma de teste [nao verificado]. [nao verificado]

**W-2 — Até seis linhas adicionais de produto.** Importar o piso e exigir pausa interna batida ou vão de pelo menos 15 minutos entre blocos da mesma identidade. `app/ponto/turnos.py:496,541–543`; `C/pausa_janela.py:82–107`.

- Vão de 45 minutos: antecipada 285. Vão de dez minutos: antecipada indeterminada com causa F5-S. Vão entre jornadas distintas também não resolve. `C/pontualidade.py:108–109,154–158`.
- Parametrizar o teste existente permite recuperar uma linha [nao verificado]. `T/test_v3_he_diaria_dos_julgados.py:111–119`.

**W-3 — Até quatro linhas adicionais de produto.** Reutilizar a base de abono nas três guardas, conservando cada causa. `C/pontualidade.py:95–96,113,125–141`.

- Previsto indisponível ou duas pausas batidas para uma cadastrada: desconto zero, teto e tolerância indeterminados, causa dupla. Sem abono, permanece a dúvida. `app/escala/utils.py:559–560`; `C/pontualidade.py:135–141`.
- Parametrização das três guardas: três linhas adicionais de teste, estimadas. `T/test_v3_he_diaria_dos_julgados.py:137–138`.

**W-4 — Até duas linhas adicionais de produto.** A recusa integral deve independer de `indenizado != 0`. Preservar também a causa da consulta falhada. `C/noturno.py:95–104`.

- Trabalho 1.140, noturno 300, HE zero se ambas recusadas. Uma recusa e silêncio deixam dúvida. `T/test_v3_he_diaria_dos_julgados.py:140–148`.
- Contraexemplo sintético: indenizado zero e duas jornadas classificadas como normais também podem alcançar a guarda de dúvida. Ocorrência pela porta real [nao verificado]. `C/noturno.py:95–103`.

**W-6 — Seis linhas adicionais de produto, estimadas.** Comparar obrigação efetiva pela base e pelo trabalho real, considerando cadastro e ajuste individual. `C/intrajornada.py:25–38`.

- Base 240, trabalho 390: devido zero ou 60; falha deixa dúvida com causa. Base 375, trabalho 390: devido 60 em ambas.
- Contraexemplo da comparação dos pisos brutos: base 300, trabalho 390, cadastro e ajuste comprovado de 30. Devido 30 em ambas. `C/intrajornada.py:28–38`.
- B04 conserva a declarada. A nova indeterminação da devolução também exige preservar sua cota antes do retorno antecipado. `C/he_diaria.py:109–146`; `T/test_v3_he_diaria_dos_julgados.py:30–36`.
- Três linhas adicionais de teste, estimadas. `T/test_v3_intrajornada_julgada.py:125–128`.

**4. SOMA**

- Produto: **255** = 245 − 17 + 9 + 6 + 4 + 2 + 6.
- Teste: **218** = 216 − 4 + 1 − 1 + 3 + 0 + 3. [nao verificado]
- São orçamentos da tentativa reduzida. Cobertura completa dos novos contraexemplos, mínimo efetivo e numstat comprovado [nao verificado].

**5. DECISÃO — `volta 3`**, pela autorização de reduzir dentro do teto. `CLAUDE.md:278–279`.

Contrato final:

- W-0. Restaurar a dúvida integral com causa da volta da pausa. Enfileirar antes da fatia 12. `C/noturno.py:67–93`.
- W-1. Conservar pendência mais decidida igual à autorizável, considerada a régua, devolução e tolerância. Onde a conservação não puder ser demonstrada, dúvida com causa e fila antes da troca. `C/he_diaria.py:117–146`.
- W-2. Exigir descanso real de pelo menos 15 minutos, da mesma jornada. `C/pontualidade.py:108–109`.
- W-3. Garantir desconto zero nas três guardas de abono integral. `C/pontualidade.py:123–141`.
- W-4. Recusa integral zera a dobra quando o dia passa pela guarda inicial. Preservar causas específicas. `C/noturno.py:95–104`.
- W-5. Sai com W-0. `C/noturno.py:78–93`.
- W-6. Comparar obrigação efetiva nas duas hipóteses e preservar B04. `C/intrajornada.py:25–38`; `T/test_v3_he_diaria_dos_julgados.py:30–36`.
- RED, defeitos plantados, bateria, suite inteira e prova de dinheiro igual continuam exigidos. `app/docs/CORTES.md:3913–3914`; `x_3_aval_e_contratos.md:25`.
- **Passou de 255/218 ou a leitura da volta 3 segurou, guarda sem nova pergunta.** `x_3_aval_e_contratos.md:21`. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 23:34 · sessao e7e3d8131264 · - · - · origem=Ronald (tmux)

W-1 funciona em relógio quando a devolução não muda. A substituição da linha 131 não aumenta o numstat informado. `he_diaria.py:117–136`.

- Base 470, fora 20, previsto 480: pendência 10.
- Base 480, fora 20, declarada 10: pendência 10, decidida 10, autorizada 20.
- Trabalho 530, devolução 30, previsto 480: pendência 20.
- B09: 617,142857 legais, teto 480, HE decidida 137,142857, pendência zero. A fórmula precisa descontar essa HE decidida e usar o teto efetivo. `test_v3_he_diaria_dos_julgados.py:63–69`.
- B09 com saída às 10:30: pendência 34,285714 legais. Os 30 minutos de relógio exigem conversão. `he_diaria.py:122–128`.
- Contraexemplo em relógio: escala 08–13, pausa 10–11, marcas 08:30/10/10:30/15. Sem autorização, base 240 e devolução zero. Autorizada, trabalho 360 e devolução 30. HE 90, enquanto W-1 retorna 120. `intrajornada.py:25–38,79–85`.
- A entrada excluída pode faltar em `trabalho`, impedindo recuperar toda a medida legal pela diferença entre trabalho e base. `pausa_janela.py:119–130`.
- B05 preserva 5 minutos tolerados e paga 6 quando ultrapassa a tolerância. `he_diaria.py:129–130`, `test_v3_he_diaria_dos_julgados.py:38–44`.

Uma projeção integralmente autorizada, reaproveitando o produtor atual, poderia resolver a conservação incluindo devolução e régua legal. Estimativa de 12–16 linhas de produto e pelo menos 4 de teste, integração e numstat [nao verificado]. Sem tal projeção, a redução precisa declarar como tratar os casos em que não consegue demonstrar o valor pendente. [nao verificado]

## 31/12 23:34 · sessao 4df59be6deff · SMOKE-SUPERVISAO-CAMPO-FOCO · leitura · origem=Code

RESUMO: corrida na espera da sonda | proximo: curar o teste | onde: app/core/tests/test_smoke_supervisao_campo.py:54

**1. Linha do tempo**

- O anexo registra cinco pedidos e somente `so_a_releitura` concluída. A queda ocorre no segundo `dar`. (x_1_queda.txt:1-2, anexo fornecido; arquivo local ausente)
- A primeira gravação funciona, a releitura falha com 500 e `relerDaGaveta()` recupera a lista. (test_smoke_supervisao_campo.py:1491-1494)
- O segundo clique põe foco no botão `+`. O POST recebe 409 porque Norte já pertence a Bruno. (test_smoke_supervisao_campo.py:302,1495-1498)
- A tela publica a recusa e inicia o GET, mantendo o quadro antigo enquanto aguarda o HTML. (_supervisores_script.html:363-389)
- A sonda decrementa `lendoPagina` assim que entrega o `Response`, antes de terminar `response.text()`. (test_smoke_supervisao_campo.py:51-54)
- **Passa:** GET → leitura do corpo → troca do quadro → devolução do foco → `gravou` → conferência.
- **Cai:** GET → `lendoPagina = 0` → `gravou` → conferência prematura → leitura do corpo ainda pendente. (test_smoke_supervisao_campo.py:98,303; _supervisores_script.html:254-259)
- O elemento efetivamente focado durante as duas quedas [nao verificado].

**2. É o teste.** [nao verificado]

A conferência exige foco no quadro enquanto o botão antigo ainda pode existir. A tela guarda o foco, substitui o HTML, redesenha e devolve o foco ao quadro se o botão desapareceu, tudo sincronamente. (_supervisores_script.html:278-289,297-326)

Uma pessoa usando teclado recebe esse foco ao terminar a releitura. A existência de perda permanente nessa corrida [nao verificado].

**3. Cura na origem**

Em `test_smoke_supervisao_campo.py:52-54`, inserir cinco linhas antes de `return retorno;`:

```javascript
    if (leituraPagina && (retorno.ok || retorno.status === 409)) {
      const ler = retorno.text.bind(retorno);
      lendoPagina++;
      retorno.text = () => ler().finally(() => setTimeout(() => lendoPagina--, 0));
    }
```

O contador passa a cobrir a leitura do corpo até a próxima tarefa do navegador. A conferência estrita do foco continua em `test_smoke_supervisao_campo.py:303`.

**4. Como provar**

Prender `Response.text()` do quinto pedido. Liberar o corpo somente na tarefa seguinte à primeira avaliação de `gravou` com o aviso de recusa. Hoje a conferência dispara antes da troca. Com a cura, espera a troca e confere o foco. (test_smoke_supervisao_campo.py:51-54,78-98,303)

Ensaio determinístico proposto, execução [nao verificado].

**5. Outro teste** [nao verificado]

`test_historico_espera_a_gravacao_e_a_releitura_mesmo_quando_falha` tem a mesma janela ao abrir o histórico imediatamente após `gravou` na recusa. (test_smoke_supervisao_campo.py:886-888,904-906) Queda efetiva nesse teste [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 23:34 · sessao 7112c30f5b94 · - · - · origem=Ronald (tmux)

W-2: cura localizada na pontualidade, até +6 adições contra o pai, estimadas. Pausa interna batida já tem piso de 15 minutos. Vão entre blocos precisa atingir o mesmo piso e pertencer à mesma jornada. `turnos.py:496,541–543`; `pausa_janela.py:82–107`; `pontualidade.py:108–109`.

- 08–11|11:45–12: trabalho 195, antecipada 285.
- 08–10|10:10–12: trabalho 230, antecipada e teto indeterminados, causa F5-S.
- Pausas entre jornadas distintas não liberam desconto.
- Teste parametrizado em `test_v3_he_diaria_dos_julgados.py:111–119`, preservando a checagem da HE, cabe em oito linhas contra nove atuais. [nao verificado]

W-3: mover `base` para depois da criação de `zeros`, reutilizá-la nas três guardas e preservar a causa individual. Até +4 adições contra o pai, estimadas. `pontualidade.py:95–96,113,125–141`.

- Previsto zero ativa a guarda de marcos/previsto.
- Duas pausas batidas para uma cadastrada ativam T8. `escala/utils.py:559–560`.
- Em ambas, abono integral implica descontos zero, teto e tolerância `None`, causa `('ausência integral', causa original)`.
- Parametrizar o teste existente em `test_v3_he_diaria_dos_julgados.py:137–138` para as três guardas custa +4 linhas com `subTest`. [nao verificado]

Juntos, W-2 e W-3 têm estimativa conservadora de +10 produto e +3 testes. Numstat efetivo contra o pai [nao verificado]. [nao verificado]

## 31/12 23:33 · sessao 82bf133ba177 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, oito mutantes e suíte | onde: app/colaboradores/tests/test_lista_no_modelo.py:85

Peça 1 construída na cópia, dentro dos dois tetos. A certificação permanece pendente. [nao verificado]

### Entrega L-1 a L-11

| Item | Entrega | Evidência |
|---|---|---|
| L-1 | Título `h1` com total | `app/templates/colaboradores/lista.html:29` |
| L-2 | Campos do modelo e retirada das lupas | `app/templates/colaboradores/lista.html:41-51`, `app/templates/core/_filtro_praca.html:3-7` |
| L-3 | Sete colunas com tipografia herdada e chaves preservadas | `app/templates/colaboradores/partials/_lista_tabela.html:2-46` |
| L-4 | Três marcas `badge-warn`, com espaço reservado junto a textos compridos | `app/templates/colaboradores/partials/_lista_tabela.html:22,31,34`, `app/templates/colaboradores/lista.html:18-22` |
| L-5 | Admitir, Filtrar e Limpar pelas classes da casa | `app/templates/colaboradores/lista.html:30,58-59` |
| L-6 | Nome entregue em `data-nome` | `app/templates/colaboradores/partials/_lista_tabela.html:16` |
| L-7 | Nome e paginadores ativáveis por teclado, com foco visível | `app/templates/colaboradores/lista.html:15-17`, `app/templates/colaboradores/partials/_lista_tabela.html:21,59,63` |
| L-8 | Reutilização da abertura existente e da consulta original | `app/templates/core/_drawer_generico.html:109-134`, `app/colaboradores/views.py:1256-1325` |
| L-9 | Quebra dos filtros e rolagem interna, com prova prevista a 480px | `app/templates/colaboradores/lista.html:10,40`, `app/colaboradores/tests/test_lista_no_modelo.py:32-33` |
| L-10 | Prova das 60 pessoas, duas cascas, dimensões, gestos, filtros, paginação, nomes e largura restaurada | `app/colaboradores/tests/test_lista_no_modelo.py:12-87` |
| L-11 | Entrada na guarda do modelo e expectativa explícita do título no smoke atrasado | `app/core/tests/test_modelo_da_casa.py:22,37`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167` |

### Teto

Contagem das linhas que entram, pelo `git diff --numstat HEAD` acrescido do arquivo novo.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/templates/colaboradores/lista.html` | 17 | |
| `app/templates/colaboradores/partials/_lista_tabela.html` | 17 | |
| `app/templates/core/_filtro_praca.html` | 2 | |
| `app/colaboradores/tests/test_lista_no_modelo.py` | | 87 |
| `app/core/tests/test_modelo_da_casa.py` | | 2 |
| `app/core/tests/test_smoke_drawer_resposta_atrasada.py` | | 1 |
| **Total** | **36/50** | **90/90** |

A análise sintática dos três arquivos Python passou. A maior linha da prova nova tem 159 colunas (`app/colaboradores/tests/test_lista_no_modelo.py:35`).

### RED esperado e oito defeitos para plantar

Na base, a prova nova deve cair na cobrança do `h1`. O smoke atrasado deve cair na expectativa explícita do nome. [nao verificado]

Cada mutante abaixo deve ser plantado isoladamente após a cura.

| Nº | Arquivo e trecho literal | Troca | Cobrança que deve cair |
|---:|---|---|---|
| 1 | `lista.html:29` — `<h1>` | Restaurar `<span>` e fechamento correspondente | Título da casa, `test_lista_no_modelo.py:34` |
| 2 | `lista.html:44` — `class="hx-campo-filtro"` | Retirar a classe do campo situação | Medidas do campo, `test_lista_no_modelo.py:35-36` |
| 3 | `_lista_tabela.html:21` — `<strong>{{ c.nome }}</strong>` | Acrescentar `style="font-size:12px;"` ao `strong` | Letra 11, `test_lista_no_modelo.py:42` |
| 4 | `_lista_tabela.html:31` — `<span class="badge badge-warn">rev</span>` | Restaurar o selo rosa com `background:#fce7f3` e retirar `badge-warn` | Marca da casa, `test_lista_no_modelo.py:43-44` |
| 5 | `_lista_tabela.html:16` — `data-nome="{{ c.nome }}"` | Retirar o atributo | Nome escapado, `test_lista_no_modelo.py:25`, e smoke atrasado |
| 6 | `_lista_tabela.html:21` — `<button type="button" class="col-nome">` | Trocar o elemento completo por `span`, conservando o texto | Abertura pelo nome, `test_lista_no_modelo.py:20-27` |
| 7 | `_lista_tabela.html:63` — `<button type="button" ...>Próximo →</button>` | Restaurar a âncora sem `href`, conservando os atributos HTMX | Paginador nativo, `test_lista_no_modelo.py:29` |
| 8 | `_lista_tabela.html:2` — `data-key="colaboradores"` | Trocar por `data-key="colaboradores-mutante"` | Persistência da largura, `test_lista_no_modelo.py:53-55` |

Resultado dos oito mutantes [nao verificado].

### Pendências de comprovação

- Número exato de consultas antes e depois. A sessão precisa medir, conforme `app/colaboradores/views.py:1256-1325`. [nao verificado]
- RED executado, geometria efetiva nas duas cascas, mutantes, suíte e fotografias. [nao verificado] [nao verificado]
- Registro solicitado para a fila própria: Férias conserva `badge-info` em `app/templates/colaboradores/partials/_lista_tabela.html:42`.

**LEI-AKITA:** origem=`_lista_tabela.html:16`; testemunha=`hasner-ponto.css:448-524`; RED=`test_lista_no_modelo.py:85`; juízes novos=0; padrão=Single Source of Truth.

## 31/12 23:33 · sessao f644619ec9eb · - · - · origem=Ronald (tmux)

W-6 exige 6 linhas novas estimadas em `intrajornada.py:29–30`. Calcular o piso autorizado por `sum(r.minutos_reais for r in rs)`, considerar o ajuste individual comprovado e comparar o devido efetivo, incluindo o intervalo cadastrado (`pausa_janela.py:119–130,148–150`).

- Base 240, trabalho 390 → devido 0 ou 60. Com falha, devido e indenizado `None`, causa `decisão indisponível`.
- Base 375, trabalho 390 → devido 60 nas duas hipóteses.
- Contraexemplo da comparação dos pisos brutos: base 300, trabalho 390, mínimo e cadastro 30, ajuste comprovado → devido 30 em ambas (`intrajornada.py:28–38`).
- B04 existente conserva seus 60 minutos declarados (`test_v3_he_diaria_dos_julgados.py:30–36`). Para preservar declaradas também quando W-6 torna a devolução incerta, são necessárias substituições nas linhas 109, 128–131 e 146 de `he_diaria.py`, já comunicadas.
- Teste de falha em H-15 requer 3 linhas, mais 2 para provar diretamente a obrigação invariável (`test_v3_intrajornada_julgada.py:125–128`). [nao verificado]

Numstat contra o pai e execução dos testes [nao verificado]. [nao verificado]

## 31/12 23:29 · sessao 8dd27dbd1de5 · O280 · leitura · origem=Code

RESUMO: 6 achados sustentados, alcance desigual | proximo: guardar | onde: app/ponto/calculador/he_diaria.py:131

C = `app/ponto/calculador/`; T = `app/ponto/tests/`. Os cinco anexos não estão na cópia. Usei o texto raspado fornecido. O pai do commit e a contagem independente do diff estão [nao verificado]. [nao verificado]

**1. Os seis achados**

- **1 — Verdadeiro. Número errado.** Trabalho autorizado de 490 − 480 = 10. Sem autorização, base 470 e ponta 20. A pendência deveria ser 10, mas sai 20. O defeito já existia na volta 1, cujo `max(20,0)` também dava 20. C/he_diaria.py:117–131.
- Produção confirma 672, 125, 783 e 432 dias, respectivamente, em 222, 65, 239 e 168 pessoas por competência. São 2.012 dias e 71.772 minutos excedentes de pendência. x_5_alcance.txt:11,17,25,31.
- Ressalva sobre o exemplo raspado: 06:53:59–15:54:06 menos exatamente 59 minutos dá 481min07s. A duração precisa da pausa que explica os 444 minutos publicados está [nao verificado]. A divergência agregada permanece. [nao verificado]
- **2 — Verdadeiro. Número onde há dúvida.** 120+110=230 trabalhados. Desconto bruto 300, limitado a 480−230=250. O vão de dez minutos não comprova almoço. A volta 2 introduziu a exceção excessiva pela `fonte`. C/pontualidade.py:109,154–158.
- A porta produz blocos distintos da mesma identidade e considera qualquer vão positivo descanso. C/dia_e_pares.py:30–51; C/pausa_janela.py:82–107. O x_5 não apresenta ocorrência positiva do filtro 2. Alcance efetivo [nao verificado].
- **3 — Verdadeiro. Dúvida onde há número.** Ausência integral aprovada implica desconto zero. Duas pausas batidas para uma cadastrada levam `_alinhar_por_papel` a devolver `None`, e T8 perde o abono. C/pontualidade.py:137–141,160–164; app/escala/utils.py:559–560.
- Uma ocorrência real em novembro, exatamente com causa T8. As duas pausas desse dia não estão demonstradas. A regressão em relação à BASE é relatada em x_1, mas o pai está [nao verificado]. x_5_alcance.txt:18,21.
- **4 — Verdadeiro. Dúvida onde há número.** 720+420=1.140 trabalhados, 300 noturnos, HE recusada=0. Com volta incerta, o retorno da linha 92 impede exercer a recusa da linha 96. Defeito residual de V-4. C/noturno.py:78–98; T/test_v3_he_diaria_dos_julgados.py:140–148.
- A porta permite feriado, recusa integral e volta incerta. Recusa em uma jornada e silêncio em outra é atualmente caso sintético, pois a decisão carregada é por dia. C/dia_e_pares.py:85–91; C/pausa_janela.py:59–61. Nenhum positivo do ponto 4 foi apresentado em x_5.
- **5 — Verdadeiro. Dúvida onde há número.** Sem prorrogação, 22–05=420 minutos. As duas variações, 20:50–21:00 e 06:00–06:10, ficam fora dessa janela. A faixa única atravessa toda a noite. Nasceu na volta 2. C/noturno.py:84–89.
- O cadastro aceita duas pausas e o dia misto pode tornar a pontualidade indeterminada. app/escala/models.py:349,1436; C/pontualidade.py:121–127. O x_5 mostra cinco dias com noturno em dúvida, um com duas pausas. Quantos são efetivamente indevidos está [nao verificado]. x_5_alcance.txt:12,19,26.
- **6 — Verdadeiro. Número onde há dúvida.** 08–14:30=390 minutos. Base limitada a 240 dá devido zero. Autorização integral dá devido 60. Consulta falha não permite escolher. C/intrajornada.py:10,25–38; app/escala/models.py:10–23.
- O `except` da consulta é produtor real da condição. C/dia_e_pares.py:85–91; C/pausa_janela.py:61. Zero falhas nas quatro competências. A alteração perante a BASE está [nao verificado].

**2. Mesma classe? SIM.** Os quatro eixos anteriores reaparecem.

- x_2/1, `max` subcontava; x_1/1, a soma ignora o déficit da base. Mesma conservação incompleta. C/he_diaria.py:117–131.
- x_2/2, almoço bloqueava saída legítima; x_1/2, qualquer fonte batida libera desconto. C/pontualidade.py:109.
- x_2/3, classificação mista apagava abono; x_1/3, T8 apaga abono. C/pontualidade.py:123–141.
- x_2/4, guarda mista apagava valores certos; x_1/4–6, retornos antecipados, faixa excessiva e aviso de consulta apagam certezas ou dúvidas. C/noturno.py:78–104; C/intrajornada.py:10,28.
- O desenho menor é preservar as decisões já conhecidas por rubrica em todas as guardas, reaproveitar `_pontas` para a correspondência dos marcos e calcular a pendência pelo excedente autorizável. C/pontualidade.py:47–80; C/he_diaria.py:127–131.

**3. O que segura**

- 1 segura pelo dado real e V-1; 2 pela regressão da volta e F5-S; 3 pelo dado real e abono obrigatório; 4 pela entrega incompleta de V-4(a); 5 pela regressão e V-4(b); 6 pela porta de falha existente e dúvida indevidamente zerada. CLAUDE.md:166–172.
- Nenhum dos seis tem prova de dinheiro já pago errado ou alteração exportada. O aval mantém o pagador atual. LACO-MEDE-IMPACTO preserva os bloqueios vigentes mesmo abaixo de dez pessoas. CLAUDE.md:250–253.
- A fila anterior permanece: n03, variantes de folga, cadastro do degrau, compensação semanal, abono em jornada aberta, competência e F7-O. C/noturno.py:23,32,110; C/he_diaria.py:79–102; app/docs/BACKLOG.md:1056,1787,3468; app/ponto/services/fechamento.py:1022.

**4. Cura localizada e orçamento**

Rascunho das trocas, sem execução. Contagem pelo crescimento líquido das linhas atuais. A contagem contra o pai está [nao verificado].

```python
# 1. he_diaria.py:131 — substituir, +2
pendencia = 0
if not negada and not autorizada:
    pendencia = fora if legais else max(0, medida(base)+fora-previsto-intra.devolucao-conhecido)

# 2. pontualidade.py:15,107–109 — importar PISO_INTERVALO_SEGUNDOS de ponto.turnos
ids = julgado.jornadas_por_bloco or {}
pausa_real = any(r.fonte=='batida' and r.pausas for r in rs) or any(
    a.envelope[1] and b.envelope[0] and (b.envelope[0]-a.envelope[1]).total_seconds() >= PISO_INTERVALO_SEGUNDOS
    and ids.get((dia,a.envelope[0])) is not None and ids.get((dia,a.envelope[0]))==ids.get((dia,b.envelope[0]))
    for a,b in zip(rs,rs[1:]))
# linha 109: trocar "not any(...)" por "not pausa_real". Total +6.

# 3. pontualidade.py:96 — mover a atribuição de base de 113 para cá; retirar 125
base = zeros if dia in ausencias_inteiras_por_dia else pendente
# 136 e 140 — cada guarda usa sua causa literal original:
causa = 'marcos sem ocupação julgada (T8)'
resposta[dia] = base._replace(teto=None, causa=('ausência integral',causa) if base is zeros else causa)
# Aplicar também com 'marcos ou previsto indisponíveis'. Total +1.

# 4. noturno.py:78 — antes da guarda
recusa = len(grupos)>1 and c.feriados and c.cct.feriado_em_dobra and all(r.decisao=='nao' for r in rs)
# 92 — substituir:
if 'decisão indisponível' in pendencias_he:
    duvidas.update(dict.fromkeys(RUBRICAS,(*causas,'decisão indisponível')))
if recusa:
    resposta[dia] = Noturno(None,n,legais,0,0,0,0,{k:v for k,v in duvidas.items() if k not in RUBRICAS},0,0,0,0,0)
else:
    resposta[dia] = Noturno(None,n,legais,*([None]*4),duvidas)
# 96: trocar condição por "if recusa"; antes de 103 acrescentar:
if 'decisão indisponível' in pendencias_he:
    causa = (causa,'decisão indisponível')
# Total +8.

# 5. noturno.py:85–87 — importar _pontas de pontualidade; manter extremos
pares = sorted({(a,z) for a,z,d in julgado.pares if d==dia and z is not None
                and any(r.envelope[0]<=a<z<=r.envelope[1] for r in blocos)})
pontas = _pontas(dia,pares,cadeia_do_dia(dia,c.marcos,c.pausas),c) if pares else None
correspondencias = [(m,m+timedelta(minutes=d)) for m,d in pontas[0] if m in internos] if pontas else []
if {b for _,b in correspondencias} != voltas or {a for a,_ in correspondencias} != internos:
    correspondencias = [(min(extremos),max(extremos))]
faixas = [tuple(sorted((a,z))) for a,z in correspondencias if a!=z]
if any(a<=faixa[1] and faixa[0]<z for faixa in faixas
       for a,z in _janela(_unir((*t,faixa)),c.cct.prorrogacao_pos5h)):
    # conservar corpo original. Total +8.

# 6. intrajornada.py:28 — acrescentar
fora = sum(r.fora_entrada+r.fora_saida+r.fora_dia for r in rs)
limite = piso_intervalo_art71(segundos/60+fora)
if (any('decisão indisponível' in r.pendencias for r in rs) and limite!=piso
        and (not piso or c.regua.intra_cadastrada_min < limite)):
    return p._replace(gozado=gozo/60,causa=('decisão indisponível',)), None, None
```

**Produto:** 245+30=275, acima de 255. A conservação quando a autorização também muda a devolução e as variantes de ajuste individual do ponto 6 ainda exigem prova. [nao verificado]

**Provas**, preservando os gabaritos existentes, estimativa de crescimento:

| Ponto | Extensão do teste | Linhas | [nao verificado]
|---|---|---:|
| 1 | T/test_v3_he_diaria_dos_julgados.py:56–61, acrescentar atraso compensando ponta, com e sem declarada. Gabaritos `(470,10,0,10,10)` e `(480,10,10,20,20)` | +2 |
| 2 | Mesmo arquivo:116–119, parametrizar vão de dez minutos, antecipada e teto `None`, causa F5-S | +2 |
| 3 | :137–138, cenário 08/10/10:30/12/13/17 abonado, descontos zero, teto e tolerância `None`, causa T8 preservada | +3 |
| 4 | :140–148, variar recusa integral e consulta falha, com volta incerta e sem ela, conferir HE e causas | +8 |
| 5 | :149–152, duas pausas nas extremidades da noite, segundo bloco de outra jornada, gabarito noturno `(420,480)` | +4 |
| 6 | T/test_v3_intrajornada_julgada.py:126–128, acrescentar consulta falha, trabalho 390, devido e indenização `None`, causa escrita | +3 |

**Testes:** 216+22=238, acima de 218. RED e mutantes destas extensões [nao verificado]. [nao verificado]

**5. DECISÃO**

DECIDIDO PELA LEI CLAUDE.md, seção 7b, PRINCÍPIO e ENTRADA-DE-OBRA (5): **guardar a fatia 8**. O aval, item (5), autoriza guardar quando estourado o teto. Os reparos demonstrados excedem ambos os limites e não há redução demonstrada que preserve todas as entregas obrigatórias. CLAUDE.md:230–234,278–282.

A volta 3 conservaria a dedução correta da HE diária na semanal se aprovada. Reduzir retirando as cotas diárias obrigaria a semana afetada a ficar em dúvida. Guardar impede concluir a extra semanal dependente dessa dedução, permitindo trabalhar nas partes independentes da fatia 9, inclusive descanso normal. O reflexo dependente de HE espera. x_3_aval_e_contratos.md:5,19,21.

Registrar os seis casos como dívida da fatia 8 antes da troca de pagador. A regra existente responde ao desenho e ao teto. CLAUDE.md:199–207,278–282.

PERGUNTAS DE LEI: 0

## 31/12 23:17 · sessao a42e057c5032 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: verde | proximo: Code rodar suíte e mutantes | onde: app/ponto/tests/test_intervalo_admin.py:200

### Entrega

- **N-1.** Corpo restaurado em `materializar_regularizacao_externa`, com a captura de `Recusa` por fora do bloco atômico e devolução das contagens zeradas. `app/chamados/services/regularizacao_ext.py:37`, `:109`, `:112`, `:223`.
- **N-2.** Realizado esperado de 440 e 380 minutos, conforme o fim da escala. Mantidas as comparações do dia e da competência. `app/ponto/tests/test_intervalo_admin.py:64`, `:74`.
- **N-3.** Escala diurna, janela de HE ativa, 60 minutos indenizados antes, 30 depois e um turno, conforme L-031 e L-097. `app/ponto/tests/test_intervalo_admin.py:200`.
- **N-4.** A guarda verifica todos os turnos do dia. A prova usa as quatro marcas, exige a recusa e compara a linha inteira e as flags. O teste da entrada pendente permanece. `app/ponto/services/intervalo_admin.py:75`, `app/ponto/tests/test_intervalo_admin.py:169`, `:208`.
- **N-5.** Os alvos dos mutantes foram preservados nesta volta. O m5 já chega à BASE concentrado em `if paga:`, em `app/ponto/registro_batida.py:371`. Nesse ponto, a troca continua sendo `if False:`. Execução dos mutantes [não verificado].

### Teto contra HEAD^

Primeira coluna de `git diff --numstat HEAD^`.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| app/chamados/management/commands/consumir_eventos_celula.py | 2 | |
| app/chamados/services/acoes_chamado.py | 9 | |
| app/chamados/services/fio.py | 2 | |
| app/chamados/services/regularizacao_ext.py | 15 | |
| app/chamados/tests/test_fila_validar_lote.py | | 1 |
| app/chamados/tests/test_resolver_decide.py | | 4 |
| app/colaboradores/services/calendario.py | 16 | |
| app/colaboradores/tests/test_intervalo_admin_calendario.py | | 47 |
| app/core/tests/test_selo_espelho_sinais.py | | 3 |
| app/ponto/registro_batida.py | 111 | |
| app/ponto/services/flip_batida.py | 5 | |
| app/ponto/services/intervalo_admin.py | 205 | |
| app/ponto/tests/test_feriado_um_juiz.py | | 2 |
| app/ponto/tests/test_intervalo_admin.py | | 213 |
| app/ponto/tests/test_intervalo_admin_eventos.py | | 68 |
| app/ponto/tests/test_razao_sobra_c15n_sem_banco.py | | 1 |
| app/ponto/tests/test_resolver_f1a.py | | 1 |
| app/ponto/urls.py | 1 | |
| app/ponto/views.py | 18 | |
| app/templates/colaboradores/partials/_calendario_grade.html | 6 | |
| **Total** | **390/390** | **340/340** |

### Defeitos para plantar

**N-1 — devolver o corpo à função intermediária**

Trecho em `app/chamados/services/regularizacao_ext.py:37`:

```python
def materializar_regularizacao_externa(reg, request_user):
```

Troca:

```python
def materializar_regularizacao_externa(reg, request_user):
    return _materializar_regularizacao_externa(reg, request_user)


def _materializar_regularizacao_externa(reg, request_user):
```

RED esperado em `test_regularizacao_ext_so_fecha_sem_disputa_aberta`, pela ausência da guarda dentro da função pública. `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:214`.

**N-4 — voltar a olhar somente o último turno**

Trecho em `app/ponto/services/intervalo_admin.py:75`:

```python
or (not any(t.aberto for t in turnos) and any(t.aberto for t in depois if t.data_turno == dia))):
```

Troca:

```python
or (not turnos[-1].aberto and [t for t in depois if t.data_turno == dia][-1].aberto)):
```

RED esperado em `test_janela_he_pausa_parcial_e_dia_fechado`, porque a confirmação indevida deixa de lançar `Recusa`. `app/ponto/tests/test_intervalo_admin.py:212`.

**Verificação estática concluída.** Os três arquivos compilam, o diff está no teto e respeita as 160 colunas. Suíte, RED e mutantes [não verificado]. [nao verificado]

Diff na cópia, sem commit. [nao verificado]

_2725 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
