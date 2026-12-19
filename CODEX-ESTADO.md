# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 01:53** · publicado em **19/12/2026 01:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 01:53 · sessao cf4371994605 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: corrigir a consistência do piso de adesão da F5 e certificar a volta | onde: app/ponto/management/commands/emitir_furo_retroativo.py:59

## 1. BLOQUEIA

**B1 — F5: ausência de resposta para a primeira PK elimina silenciosamente o piso de adesão.**

`emitir_furo_retroativo` e `supra_juiz` carregam o mapa histórico, executam outras consultas e posteriormente selecionam a primeira batida apurável. Uma batida retroativa gravada nesse intervalo pode tornar-se a primeira PK sem constar no mapa anteriormente carregado. O piso passa a ser `None`. `app/ponto/management/commands/emitir_furo_retroativo.py:59-80`, `app/ponto/management/commands/supra_juiz.py:110-128`.

Contraexemplo reproduzido em memória, chamando o classificador real para um dia previsto de 480 minutos, encerrado e sem batidas:

| Piso recebido | Resultado |
|---|---|
| D+2 | `FURO_PRE_ADOCAO` |
| `None` | `FURO_SEM_COBRANCA` |

`app/ponto/supra_juiz.py:314,366-420`.

A segunda classificação pode chegar à abertura efetiva de chamado e à notificação. Existe produtor da batida concorrente pela porta de registro e existe consumidor de produção pelo emissor retroativo. A main obtinha a data diretamente da primeira marca selecionada, evitando especificamente essa perda de identidade entre consultas. `app/ponto/registro_batida.py:222-230`, `app/ponto/management/commands/emitir_furo_retroativo.py:155-160`, `app/ponto/management/commands/detectar_ausencias.py:706-726,789-792`.

O mesmo princípio merece correção nos três comandos, pois `reconciliar_grade` também separa a seleção das primeiras PKs do julgamento histórico. `app/ponto/management/commands/reconciliar_grade.py:104-108`.

Ocorrência efetiva desse intercalamento em produção [nao verificado].

## 2. Os quatro bloqueios anteriores

| Bloqueio de x_4 | Parecer |
|---|---|
| B1 — A6 contava períodos repetidos | **Curado.** O conjunto acumula dias distintos. `app/ponto/services/esmeril_espelho.py:188-207`. |
| B2 — PK sem resposta derrubava o retrato | **Curado.** A ausência de resposta incrementa `sem_dia` e exclui o período das assinaturas. `app/ponto/services/esmeril_espelho.py:191-202`. |
| B3 — alimentação histórica da completude | **Saldo autorizado pela decisão fornecida.** Permanece o pareamento com marcos fixos de `d0`. `app/ponto/management/commands/reconciliar_fantasmas.py:69-104`. |
| B4 — abandono alcançava competência entregue | **Curado quanto ao alcance adicional identificado.** Consulta K6 sob trava de entrega, preservando o recorte anteriormente alcançado pela main. `app/ponto/management/commands/marcar_abandono_provisorio.py:69-104`. |

**Dependência de `_completude`.** O único chamador de produção encontrado utiliza o resultado para montar `detalhe`. A decisão de encerramento consulta separadamente o núcleo e a premissa do catálogo. O diagnóstico integra o motivo persistido na trilha. Nenhum outro consumidor direto da alimentação histórica retirada foi localizado. `app/ponto/management/commands/reconciliar_fantasmas.py:191-192,224-239,256-296`.

## 3. Sítios, semântica e casos

| Fatia | Conferência |
|---|---|
| F1 | A1 e A6 utilizam o dia julgado. Dois períodos do mesmo dia contam uma vez por assinatura. A ausência de resposta fica declarada. A identificação pelo instante está amparada pela unicidade de colaborador e timestamp. `app/ponto/services/esmeril_espelho.py:184-207`, `app/ponto/models.py:111`. |
| F2 | Ambas as portas completam a data pelo juiz após a gravação ou retiram integralmente a hipótese sem resposta. `app/api/views.py:738-759`, `app/api/views_core.py:726-747`. |
| F3 | O desvio agrupa por dia julgado e mede minutos de relógio local desde a meia-noite desse dia. Uma volta às 02h de D+1 vale 1560 minutos em D. A seleção dos colegas é feita em lote. `app/chamados/services/desvio_escala.py:64-100,120-130`. |
| F4 | O DIFF preserva o dia publicado pelo motor e consulta o juiz na lacuna. A autópsia transporta a resposta da primeira PK de cada bloco. `app/ponto/management/commands/diff_calculador.py:215-299`, `app/ponto/management/commands/e6_piso_autopsia.py:72-106`. |
| F5 | Os três pisos consultam PK apurável, incluindo primeira marca de madrugada reclamada pela véspera. Incide B1 na consistência das consultas. `app/ponto/management/commands/emitir_furo_retroativo.py:59-80`, `app/ponto/management/commands/supra_juiz.py:110-128`, `app/ponto/management/commands/reconciliar_grade.py:104-108`. |
| F6 | Sugestão conta dias distintos com entrada apurável, inclusive nas bordas da jornada. Semana muda consulta existência física entre duas meias-noites locais, com limite superior exclusivo. `app/chamados/services/limbo_folgas.py:19-38,137-150`. |
| F7 | Singular e lote compartilham os degraus fortes. O degrau fraco consulta PK e, subsidiariamente, tentativa. O plantio vinculado compara a hora dentro da janela declarada de ±20 minutos. `app/chamados/juizes.py:90-174,177-236,256-286`. |
| F7b | A guarda exige pergunta, consulta a célula dona ou o dia declarado e projeta o instante no eixo dessa célula. Os três chamadores de produção fornecem `pergunta`. `app/chamados/services/materializacao.py:236,422-465,1012,1587`. |

### Casos de borda

- **Noturno:** a autoridade atribui a marca reclamada ao dia do turno. Uma sobra genuína conserva o dia físico. `app/ponto/turnos.py:3027-3054,3105-3113`.
- **Dois blocos:** F1 e F6 contam dias distintos. F4 conserva a limitação do agrupamento por bloco descrita na fila. `app/ponto/services/esmeril_espelho.py:188-207`, `app/chamados/services/limbo_folgas.py:29-38`, `app/ponto/management/commands/e6_piso_autopsia.py:84-106`.
- **Saída órfã:** continua disponível ao juiz. Conta como presença na semana, mas uma S isolada não fornece dia de entrada para a sugestão de folga. `app/ponto/turnos.py:3032-3034`, `app/chamados/services/limbo_folgas.py:29-31,150`.
- **Sem resposta:** F1 declara a lacuna, F2 remove a hipótese, F3 descarta a candidata e F4 declara a parcela incompleta. F5 apresenta B1. `app/ponto/services/esmeril_espelho.py:191-202`, `app/api/views.py:738-746`, `app/chamados/services/desvio_escala.py:70-74`, `app/ponto/management/commands/diff_calculador.py:271-277`.
- **Sem marcos:** o diagnóstico de desvio retorna `None`. A guarda posicional permanece armada quando não dispõe de slots. `app/chamados/services/desvio_escala.py:53-63`, `app/chamados/services/materializacao.py:440-465`.
- **Diurno:** existem controles explícitos de conservação dos dias, minutos e classificações. `app/ponto/tests/test_esmeril_espelho.py:137-182`, `app/chamados/tests/test_desvio_escala.py:117-125`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:169-182`, `app/ponto/tests/test_pisos_adesao_f5.py:163-179`, `app/chamados/tests/test_f6_limbo_jornada_presenca.py:111-119`. Execução desses controles com banco [nao verificado].

## 4. Portas e consumidores

**F2 — saída sem entrada.** Nenhum leitor da chave incompleta foi encontrado entre sua montagem e a atribuição definitiva. A gravação recebe os campos da batida, sem receber o contexto de anomalia. Colisão e reutilização retornam antes da emissão. `app/api/views.py:631-692,738-759`, `app/api/views_core.py:619-680,726-747`.

A gravação de uma marca nova precede a atribuição final. Exceções posteriores podem interromper a resposta HTTP, possibilidade já existente na main. A persistência sob todas as exceções transacionais [nao verificado]. `app/ponto/registro_batida.py:222-230`.

**F3 — abertura.** Todos os chamadores encontrados foram atualizados: um de produção e dois testes. O único chamador de produção permanece sujeito ao saldo B3. `app/ponto/management/commands/reconciliar_fantasmas.py:104`, `app/escala/tests/test_abertura_dna.py:48`, `app/escala/tests/test_ancora_retroativa.py:128`.

**F3 — abandono.** Aos 72h de uma E às 00h50 pertencente ao turno da véspera, a sequência pode começar um dia antes da main. A guarda adicional protege as competências entregues e mantém o corte instantâneo de 72h. `app/ponto/management/commands/marcar_abandono_provisorio.py:26-32,50-104`, `app/docs/LEIS.md:119`.

**F4 — saída dos instrumentos.** Os novos contadores são acrescentados ao resumo existente. Os comandos constam do catálogo de instrumentos. Nenhum consumidor automático que exija a forma antiga foi localizado. `app/ponto/management/commands/diff_calculador.py:586-591`, `app/ponto/management/commands/e6_piso_autopsia.py:136-141`, `app/config/crons.py:1129,1163`. Consumidores externos [nao verificado].

**F7 — chamados.** A mudança alcança os leitores de fila, reconciliação e arquivamento. O arquivador utiliza o dia do fato para selecionar o alcance do ato. `app/chamados/services/fila_por_causa.py:162,319,367`, `app/chamados/reconciliador.py:285-292`, `app/chamados/management/commands/arquivar_competencia_encerrada.py:102-134`.

## 5. Catracas e junção

Executei os dois medidores reais em memória, sem Django e sem gravar arquivos. [nao verificado]

### Primeira catraca

| Classe | Base do censo fornecido | Atual |
|---|---:|---:|
| J | 48 | **30** |
| P | 85 | **83** |
| E | 55 | **55** |

As diferenças entre sítios detectados e registrados são vazias nos dois sentidos. As 18 baixas J correspondem a F1=2, F2=2, F3=3, F4=2, F5=3, F6=3, F7=2 e F7b=1. As duas baixas P correspondem aos filtros civis da sugestão de folga. `app/ponto/tests/test_contract_no_batida_date.py:134-410,430-437`.

### Segunda catraca

| Medida | Base fornecida | Atual |
|---|---:|---:|
| Pareadores | 9 | **9** |
| Derivações de dia | 54 | **47** |
| A1 | 6 | **6** |
| A2 | 15 | **15** |
| B1 | 51 | **44** |
| B2 | — | **165** |
| Composição | — | **54** |

Conferiram números, identidades, multiplicidades, composição e `CLASSIFICAR`. `app/core/medida_turno_do_par.py:335-454`, `app/core/tests/test_medida_turno_do_par.py:131-437,526-558,624-630`.

As sete funções retiradas de B1 são `_dia_do_contexto_fraco`, `_plantio_na_hora_do_slot`, `medir_desvio`, os comandos de emissão retroativa, abandono e supra-juiz, e `assinaturas_do_colab`. A guarda de materialização conserva a ocorrência de projeção no eixo da célula. O supra-juiz permanece em `CLASSIFICAR` pelo critério amplo. `app/core/tests/test_medida_turno_do_par.py:191-305,306-437`.

**Junção:** as curas B1/B2/B4 anteriores sobreviveram, e os registros correspondem à árvore atual. Não encontrei reclassificação J para P/E no diff fornecido. `app/ponto/services/esmeril_espelho.py:188-207`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-104`, `app/ponto/tests/test_contract_no_batida_date.py:148-410`.

## 6. FILA — oito achados

| Nº | Achado e contraexemplo |
|---|---|
| 1 | **B3 remanescente.** Segunda diurna e terça noturna podem receber atribuição diferente quando o pareador utiliza os marcos fixos de terça para todo o histórico. O saldo está nomeado no código. Registro explícito no BACKLOG ainda pendente. `app/ponto/management/commands/reconciliar_fantasmas.py:69-104`, `app/docs/BACKLOG.md:1925`. |
| 2 | **F4 — mapa parcial.** Com dois períodos e apenas um mapeado, recuperar o segundo pelo juiz deixa `erro_dia_da_jornada` em zero. A recuperação fica invisível no resumo. `app/ponto/management/commands/diff_calculador.py:215-280`. Produtor efetivo desse mapa parcial [nao verificado]. |
| 3 | **F4 — bloco atravessa jornadas independentes.** E16–S20 em D e E03–S07h30 em D+1 podem permanecer no mesmo bloco devido ao gap de sete horas. Os 510 minutos ficam sob a primeira PK. Limitação herdada. `app/ponto/management/commands/e6_piso_autopsia.py:84-106`. |
| 4 | **F2 — hora offline.** A S efetiva às 06h50 recebida às 12h mantém `hora_tentativa=12:00`, embora o timestamp efetivo esteja preservado. Limitação herdada. `app/api/views.py:631-632,751-756`, `app/api/views_core.py:619-620,739-744`. |
| 5 | **F5 — cartório ainda responde pelo civil.** Primeira E em D+1 reclamada por D produz pisos D e D+1 conforme o consumidor. Sítio conhecido, ainda devedor da catraca e fora dos três comandos desta fatia. `app/ponto/services/cartorio.py:1417-1419,1726`, `app/ponto/management/commands/supra_juiz.py:127-128`. |
| 6 | **F7 — texto legado.** Um contexto com timestamp de `ultima_batida` válido, porém sem tipo e PK, perde o dia anteriormente devolvido, inclusive quando contém também `entrada_timestamp` válido. `app/chamados/juizes.py:148-174`, `app/chamados/tests/test_cef_c2_sem_banco.py:114-119`. Quantidade de contextos reais atingidos [nao verificado]. |
| 7 | **F7 — consultas por texto.** Chamados sem PK geram uma tentativa histórica individual. O teste de dois textos exige sete consultas, mostrando o custo crescente desse caminho. `app/chamados/juizes.py:174,233-234`, `app/chamados/tests/test_dia_do_fato_f7.py:178-189`. Volume de produção [nao verificado]. |
| 8 | **F20 — mordida isolada do universo.** Uma regressão somente no `Exists` pode admitir colaborador com retratada dentro do pad e primeira viva fora dele. Os controles atuais exercitam ausência de marcas no pad e ausência total de marca viva, porém não essa combinação. `app/ponto/management/commands/supra_juiz.py:107-113`, `app/ponto/tests/test_pisos_adesao_f5.py:175-188`. |

## 7. Dinheiro

**Impacto financeiro zero integral [nao verificado].**

- F1 consulta rubricas para diagnóstico. O leitor usado no cálculo de escala certa retorna antes das assinaturas modificadas. `app/escala/services/escala_certa.py:42`, `app/ponto/services/esmeril_espelho.py:107-112,167-207`.
- F2 conserva o caminho financeiro da gravação antes da montagem definitiva do contexto. `app/ponto/registro_batida.py:222-230,267-277`.
- F3 pode criar faltas adicionais, alterar células e modificar cobranças. A falta provisória entra na folha conforme sua posterior decisão. O caminho de escrita alcança o sinal da ausência e a projeção mensal. `app/ponto/management/commands/marcar_abandono_provisorio.py:89-109`, `app/ponto/signals.py:180-183,289-319`, `app/ponto/services/ausencia.py:164-225,714-723`.
- F4 utiliza a cópia do resultado dentro da medição. A captura do fechamento chama o recalculador em modo somente leitura, substituindo temporariamente a lavra diária. `app/ponto/management/commands/diff_calculador.py:127-145,296-302`.
- F5 altera classificação e possibilidade de emissão de chamados. F6 altera a sugestão que pode chegar ao cadastro pela aceitação humana. `app/ponto/management/commands/emitir_furo_retroativo.py:106-160`, `app/chamados/services/limbo_folgas.py:52-86`.
- F7 altera julgamentos consumidos pela materialização e pelo fio. F7b conserva os três caminhos de produção já ancorados em pergunta. `app/chamados/juizes.py:801-815`, `app/chamados/services/materializacao.py:2196,236,1012,1587`.

Nenhuma alteração efetiva de minuto pago ou TXT entregue foi demonstrada pelo dado fornecido. DIFF financeiro das competências 10, 11 e 12 [nao verificado].

## 8. Selos e F20

**F20:** os novos dublês reutilizam `batidas_apuraveis` e `janela_com_pad` reais, reproduzem os filtros temporais e o `Exists` correlacionado. Preservam a PK 17 e a alimentação do consumidor da célula. Não identifiquei remoção de asserção nos trechos F20 fornecidos. `app/ponto/tests/test_e4b_c5_sem_banco.py:118-152`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:150-203`, `app/ponto/tests/test_os6_lastro_sem_banco.py:68-118`.

A morte do mutante de consulta crua pelo teste com banco permanece [nao verificado]. O teste candidato verifica efetivamente o piso da primeira marca viva. `app/ponto/tests/test_pisos_adesao_f5.py:155-161`.

Os selos F5 e F6 observam resultados de negócio. F7 compara singular e lote, datas, vínculos e janelas temporais. F7b combina o contrato da assinatura obrigatória com o caso posicional noturno. `app/ponto/tests/test_pisos_adesao_f5.py:115-188`, `app/chamados/tests/test_f6_limbo_jornada_presenca.py:70-175`, `app/chamados/tests/test_dia_do_fato_f7.py:88-235`, `app/chamados/tests/test_bug_par_sem_banco.py:41-88`.

**Ensaios independentes:** 104 testes sem banco passaram. Uma execução inicial teve erro de diretório relativo, corrigido ao executar o caso no diretório `app/`. `app/ponto/tests/test_e4b_c5_sem_banco.py:153`, `app/ponto/tests/test_os6_lastro_sem_banco.py:23`, `app/chamados/tests/test_e3_c8c_sem_banco.py:113`, `app/chamados/tests/test_cef_c2_sem_banco.py:70`, `app/chamados/tests/test_bug_par_sem_banco.py:41`, `app/ponto/tests/test_dia_batida_leitores_c10.py:251`.

Suíte completa, REDs com banco, demais mutantes, anexos x_7 a x_9 e identidade criptográfica da cópia [nao verificado]. [nao verificado]

## 9. Lei e destino

L-001/L-002 exigem a autoridade na origem. L-025 resolve o universo apurável. L-030 protege a batida de chão. L-085 resolve a atribuição da jornada. L-026/L-090 resolvem a competência. L-110 exige o selo pela regra. L-111 fundamenta a retirada do ramo sem chamador encontrado. `app/docs/LEIS.md:59-60,76-78,119,125,138-139`.

O corte de 06/12 resolve a tentativa sem PK e a ausência de âncora forte. O corte de 18/12 determina a retirada progressiva da dívida. `app/docs/CORTES.md:701,751-757`.

**perguntas de lei: 0**

Nenhum arquivo foi criado, editado ou apagado. Verificação exclusivamente de leitura.

## 19/12 01:53 · sessao f845b832f83a · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 18 | proximo: medir as 18 pendencias estruturais e encaminhar O10-C à lista do admin | onde: app/docs/CORTES.md:724, app/docs/PROMPTS.md:1907

A peneira aplica a L-099 e a estratificação posterior da FOLHA-ESTRATIFICA. Os números históricos foram preservados, mas a medição atual exige validação causal no universo inteiro e repetição na competência anterior. (app/docs/LEIS.md:124, app/docs/CORTES.md:724)

**Hash da cópia:** [nao verificado], por ausência dos metadados Git.

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---:|---|---|---|---|---|---|---|---|---|
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | **ESTRUTURA.** Parcial. A porta da célula recebe `hoje`, mas sinais, reabertura e regeneração ainda releem o relógio. | [nao verificado] | [nao verificado] | [nao verificado] | Na borda dos atos. Clock Injection e transação atômica são as peças existentes. | MEDIR | RELOGIO-NA-BORDA | app/colaboradores/services/vinculo.py:702,768,780; app/escala/signals.py:67,119; app/escala/management/commands/corrigir_vinculo_vigencia.py:86; app/ponto/portas/celula.py:465,480; app/docs/LEIS.md:152 |
| 2832 | LASTRO-FILA-PREVERIF-C11 | **ESTRUTURA.** A exceção pode produzir trabalho, a conciliação pode pular o caso e a API pode perder a recusa. | [nao verificado] | [nao verificado] | [nao verificado] | No tratamento da recusa existente. Padrão fail-closed aplicável [nao verificado]. | MEDIR | LASTRO-FAIXA-SEM-DEFAULT; EFEITO-SEM-FALLBACK-CATALOGO para o efeito | app/escala/services/semana_do_posto.py:168-179; app/ponto/management/commands/reconciliar_grade.py:115-121; app/api/views.py:1552-1560; app/docs/BACKLOG.md:2254,2831 |
| 2236 | FERIADO-PREVISTO-EM-SEM-RECORTE | **ESTRUTURA.** A marca invalida `previsto_em` por colaborador, sem recorte da competência guardada. | [nao verificado] | [nao verificado] | Carimbo exposto. Erro no TXT [nao verificado]. | Na própria invalidação. Invalidação de cache com escopo, padrão já empregado. | MEDIR | ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO | app/colaboradores/services/vinculo.py:924-930; app/escala/signals.py:138-146; app/ponto/services/fechamento.py:2019-2025; app/docs/BACKLOG.md:1511 |
| 2840 | RELOGIO-NA-BORDA | **ESTRUTURA.** Clock Injection já existe parcialmente. Persistem leituras interiores. | [nao verificado] | [nao verificado] | [nao verificado] | Na captura única do dia na borda. Clock Injection. | MEDIR | RELOGIO-NA-BORDA | app/escala/signals.py:67,119; app/colaboradores/services/pos_vinculo.py:56-63; app/docs/PLANO-PADROES.md:97-103 |
| 1369 | PAR-NAO-ADJACENTE | **ESTRUTURA.** A adjacência exigida ainda contraria o corte da pausa externa. | Histórico 09/11: comp. 10, 3; comp. 11, 3. Impacto atual [nao verificado]. | Caso da comp. 09: 61 min de diferença. Total [nao verificado]. | Caso da 09 gravado corretamente. Restante [nao verificado]. | Em `_papeis_do_turno`, consumindo o par do juiz. Single Source of Truth. | MEDIR | PAR-NAO-ADJACENTE / COBPARC-ATA-DEFASADA-09 | app/escala/utils.py:450,468-485; app/docs/PROMPTS.md:2003; app/docs/RELATO-ARQUIVO.md:47276,47282 |
| 2311 | ABONO-LE-O-CATALOGO | **ESTRUTURA.** A ausência classificada como SUPRIME continua entrando como abono. | Histórico 15/11: 12 na comp. 11. Censo posterior: 14 na 09. Atual [nao verificado]. | Histórico: +73.380 na 11; 40.675 na 09. Atual [nao verificado]. | Histórico da 11: zero rubrica TXT alterada. Erro exportado [nao verificado]. | No consumidor do efeito vigente do catálogo. Single Source of Truth. | MEDIR | ABONO-LE-O-CATALOGO | app/ponto/services/dia_pago.py:399,422-437; app/escala/utils.py:1342-1345; app/ponto/catalogo/ausencias.py:92-93,293-295; app/docs/BACKLOG.md:2311; app/docs/RELATO-ARQUIVO.md:45743,45779-45780 |
| 1402 | BUG-8792 | **ESTRUTURA.** A folha ainda consulta `Ausencia` diretamente para determinar datas de falta. | [nao verificado] | [nao verificado] | [nao verificado] | No leitor `datas_falta_janela`, consumindo a lavra. Single Source of Truth. | MEDIR | O140 | app/folha/export.py:146-181,851,1181; app/ponto/services/dia_pago.py:305-308; app/docs/BACKLOG.md:1402; app/docs/LEIS.md:115 |
| 1593 | SITUACAO-E-LAMPADA | **ESTRUTURA residual.** Escrita e reversor estão declarados pelo corte. O relatório padrão já usa o juiz de desligamento. O filtro cru do export pertence à aprovação sem âncora. Divergência remanescente a medir. | [nao verificado] | [nao verificado] | [nao verificado] | Nos leitores restantes, conforme a pergunta julgada. Single Source of Truth. | MEDIR | O134, item 2 / DOSSIES | app/docs/BACKLOG.md:748,1593; app/folha/export.py:930; app/relatorios/services.py:124-130,190,247; app/ponto/turnos.py:2839-2864; app/folha/tests/test_contrato_export_um_juiz.py:154-164 |
| 1787 | O304 | **ESTRUTURA.** A deduplicação das rubricas existe, mas a pontualidade ainda soma tuplas repetidas. | Histórico 17/10: um par duplicado, também invertido. Impacto [nao verificado]. | [nao verificado] | [nao verificado] | Na alimentação da pontualidade, pela identidade do par. Idempotência. | MEDIR | O304 / O280 MOTOR-V3 | app/ponto/calculador/alimentacao.py:241,318; app/ponto/calculador/regras.py:278-284; app/ponto/calculador/periodo.py:739-746; app/docs/RELATO-ARQUIVO.md:1226-1232 |
| 2744 | REVERTER-IDA-TRILHA-FRACA | **ESTRUTURA.** A IDA concede exceção à lavra pelo motivo, mantém trilha insuficiente por ato e ainda pede relavra. | [nao verificado] | [nao verificado] | [nao verificado] | Na porta e no comando da IDA. Single Writer Principle e trilha por ato. | MEDIR | REVERTER-DIA-SEM-RECALCULO | app/ponto/management/commands/aplicar_col900.py:207-213,241,252; app/ponto/portas/celula.py:463-469; app/docs/RELATO-ARQUIVO.md:47065 |
| 2845 | TIPO-DNA-9-CHAVES | **ESTRUTURA.** Persistem leitura de DNA cru e gravação de instante sem fuso. | [nao verificado] | [nao verificado] | [nao verificado] | No escritor do DNA e no acessor tipado. Single Source of Truth e Expand-Contract. | MEDIR | TIPO-NA-FONTE | app/ponto/management/commands/gerar_celulas.py:33-69; app/ponto/services/lastro.py:165-177; app/docs/BACKLOG.md:2114,2839,2845 |
| 1550 | O68 | **ESTRUTURA.** O plano B pelo tipo gravado permanece, contrariando a L-087. | Histórico 27/09: 199 expostos, dos quais 27 na classe B da O83. Atual [nao verificado]. | Histórico classe B: 733,7 h. Minutos afetados atualmente [nao verificado]. | [nao verificado] | Na leitura da ata pelo motor e na declaração do dia em aberto. Single Source of Truth. | MEDIR | O68 / E3-O65 | app/ponto/motor_calculo_v2.py:582-623,665-723; app/ponto/turnos.py:1562-1574; app/docs/LEIS.md:121; app/docs/BACKLOG.md:1550 |
| 2328 | PAUSA-INTERNA-NO-PARTIDO | **ESTRUTURA.** O recorte existe, mas a duração integral continua sendo gravada. | Comp. 11, histórico 26/11 às 18:25: 0 pela escolha real do motor. Atual e anterior [nao verificado]. | [nao verificado] | [nao verificado] | No período do motor Partido. Fonte única dos segmentos. | MEDIR | PAUSA-INTERNA-NO-PARTIDO / RAMO2 | app/ponto/motor_calculo_v2.py:3199-3205; app/core/regua_cct.py:428; app/docs/BACKLOG.md:2328 |
| 2330 | PAR-RELAMPAGO-ACHADOS-OPUS-2611 | **ESTRUTURA.** Comentário residual, trava durante cálculo e reapresentação histórica singular permanecem. | [nao verificado] | [nao verificado]. Os 83 s históricos são duração de lock. | [nao verificado] | Comentário admite aviso. Reapresentação e transação exigem correção nos caminhos existentes. | MEDIR | PAR-RELAMPAGO-A-LISTA-DO-ADMIN | app/ponto/motor_calculo_v2.py:1245-1247; app/ponto/turnos.py:3127-3131,3170-3184; app/folha/export.py:599-618; app/docs/BACKLOG.md:2330,2655 |
| 2350 | E1C-LIMITE-COMERCIAL | **ESTRUTURA.** O motor ainda usa os marcos e fallback de 480 min. O previsto já tem leitor próprio. | [nao verificado] | [nao verificado] | [nao verificado] | No limite diário do Comercial, consumindo o previsto existente. Single Source of Truth. | MEDIR | E1-PREVISAO-24H | app/ponto/motor_calculo_v2.py:1375,3676-3699; app/escala/utils.py:2391; app/docs/BACKLOG.md:2350 |
| 2702 | FERIADO-L097-FILA-OPUS-FINAL | **ESTRUTURA.** Persistem predicado adicional, falha que interrompe o lote e repetição sem teto. O teste D+1 já perdeu o `expectedFailure`. | [nao verificado] | [nao verificado] | [nao verificado] | Na consulta central de decisões e no retrato lavrado. QuerySet existente e repetição limitada. | MEDIR | FERIADO-L097-MOTOR | app/ponto/motor_calculo_v2.py:1569-1588; app/ponto/models.py:1292-1321; app/ponto/services/he_pendente_lavrado.py:174-181,209-213; app/ponto/tests/test_feriado_um_juiz_porta.py:1252-1258 |
| 2235 | REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO | **ESTRUTURA.** A regeneração troca a geradora sem consultar a autoridade que preserva o vínculo válido do dia. | [nao verificado] | [nao verificado] | [nao verificado] | Validar sobreposição na origem do cadastro e respeitar o juiz na regeneração. Single Writer Principle. | MEDIR | O69 | app/ponto/portas/celula.py:349-357; app/escala/alimentacao.py:240,283-299; app/colaboradores/services/vinculo.py:533; app/docs/BACKLOG.md:1552 |
| 2788 | O10-B-FILA | **ESTRUTURA.** Guarda da lavra anterior à transação e reversão sem marca de cobranças órfãs persistem. Renovação de contexto já possui trava interna. | [nao verificado] | [nao verificado] | [nao verificado] | Na porta existente. Validação da carta de um dia, transação atômica e Single Writer Principle. | MEDIR | O10-TROCA-DE-PLANTAO-ENTRA | app/ponto/portas/celula.py:709-727,779,1393-1397; app/chamados/services/contexto.py:97-105; app/docs/BACKLOG.md:2785,2788 |
| 2837 | O10-C | **CADASTRO.** A autoridade do admin sobre a identificação do substituto já foi declarada. A porta da troca existe. | 16 registros SOLO em 01/10. Colabs distintos [nao verificado]. | [nao verificado] | [nao verificado] | Lista do admin, substituto identificado e duas cartas pela porta existente. Transação atômica. | **LISTA AO DP** | O10-TROCA-DE-PLANTAO-ENTRA | app/docs/PROMPTS.md:1907; app/docs/RELATO-ARQUIVO.md:47629,47634; app/ponto/portas/celula.py:813-842,901-929 |

Os padrões Single Source of Truth, Single Writer Principle, Expand-Contract e Clock Injection constam do vocabulário da obra. (app/docs/GLOSSARIO.md:11-20)

### Causas compartilhadas

- **2840 e 2841** são a mesma dívida de leitura interior do relógio. Dona RELOGIO-NA-BORDA, incluindo os complementos ainda pendentes. (app/docs/BACKLOG.md:2840-2841)
- **2236 e BACKLOG 1511** compartilham a invalidação de previsto sem recorte de competência. Dona ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO. (app/escala/signals.py:138-146)
- **2832 e BACKLOG 2831** compartilham o fallback indevido de efeito. Esse componente pertence a EFEITO-SEM-FALLBACK-CATALOGO. As demais recusas pertencem ao LASTRO. (app/docs/BACKLOG.md:2254,2831-2832)
- **2845 absorve BACKLOG 2839**, relativo ao instante da lâmpada. Dona TIPO-NA-FONTE. (app/docs/BACKLOG.md:2839,2845)

### Sondas necessárias

Todas as sondas usam o universo integral por empresa e competência de `universo_da_competencia` e os participantes da exportação. Devem confrontar o filtro causal com o veredito real, publicar falsos positivos e falsos negativos iguais a zero e repetir o filtro na competência anterior sem ajuste. Contadores comuns são colabs distintos, dias, minutos por rubrica e divergências de TXT atribuíveis à causa. (app/ponto/services/fechamento.py:505-568, app/docs/CORTES.md:724)

**1. Vínculos, células e atos administrativos — leitura dos insumos em produção, execução das portas na sombra.** Comps. 12/11, histórico 10/09 e anterior correspondente.

- **2840/2841** — `executar_vinculo` e `reabrir_vigencia_impossivel`, com virada de dia e falha técnica reproduzidas. Filtrar releitura que altera vigência, célula ou deixa estado parcial. (app/colaboradores/services/vinculo.py:199,702)
- **2236** — `marcar_trabalha_em_feriado` e `invalidar_previsto`, filtrando carimbo válido de competência guardada atingida pelo ato. Contar também carimbos e prontidão alterados. (app/colaboradores/services/vinculo.py:897, app/ponto/services/fechamento.py:2019, app/folha/export.py:1201)
- **2235** — `regenerar_celulas_vinculo` contra `vinculo_do_dia`, filtrando dia com vínculos sobrepostos cuja geradora válida difere do vínculo regenerado. (app/ponto/portas/celula.py:140, app/escala/alimentacao.py:240)
- **2788/2744** — executar edição, troca, reversão e IDA com as guardas reais. Filtrar mudança concorrente da lavra, carta multidiária, cobrança órfã e exceção sem trilha individual. Conferir hash e valores antes/depois. (app/ponto/portas/celula.py:663,813,1303, app/ponto/management/commands/aplicar_col900.py:241, app/ponto/portas/regen_exportada.py:62,77)
- **2837** — ler todos os registros históricos de troca sem substituto, conferir as duas cartas e identificar colabs distintos e competências pela porta existente. O encaminhamento dos SOLO já está decidido. (app/ponto/portas/celula.py:813-842, app/docs/PROMPTS.md:1907)

**2. Grade, lavratura e leitores — leitura em produção.** Comps. 12/11 e 10/09 para o passivo.

- **2832** — `fatos_do_dia`, `_fato_do_dia` e `status_dos_dias_lavrados`, filtrando exceção convertida em trabalho, recusa omitida e tipo sem faixa declarada. Falhas técnicas reproduzidas ficam na sombra. (app/ponto/precedencia.py:242, app/escala/services/semana_do_posto.py:168, app/ponto/services/status_dia.py:221)
- **1402** — `datas_falta_janela` contra `linhas_do_periodo`, filtrando falta decidida divergente da lavra e separando furo apurado de ausência. Contar datas, minutos e linhas de exportação. (app/folha/export.py:169, app/ponto/services/dia_pago.py:879)
- **1593** — `classificar_export` e `colaboradores_do_lote`, confrontados com `afastado_hoje` e `esta_desligado`. Filtrar inclusão, exclusão ou retenção indevida atribuível à situação armazenada. (app/folha/export.py:879, app/relatorios/services.py:124, app/ponto/turnos.py:2839, app/colaboradores/services/desligamento.py:27)
- **2845** — `montar_dna`, `montar_lampadas` e `marcos_acesos`, filtrando chaves de tipo incompatível e instante sem fuso que alterem julgamento. (app/ponto/management/commands/gerar_celulas.py:16,33, app/ponto/services/lastro.py:180)

**3. Cálculo — motor na sombra.** Uma passagem por competência usando `recalcular_fechamento_mes` e a seleção real de `get_motor_cct`. Medir 12/11, 11/10 e 09/08 onde houver passivo histórico. (app/ponto/services/fechamento.py:648, app/core/regua_cct.py:428)

- **1369** — `_papeis_do_turno`, filtrando par não adjacente, pausa aninhada e batida solta intermediária. (app/escala/utils.py:450)
- **2311** — `por_dia_da_grade`, filtrando efeito vigente SUPRIME que gera abono positivo. (app/ponto/services/dia_pago.py:399, app/ponto/catalogo/ausencias.py:293)
- **1550** — `_periodos_pelo_marco`, filtrando ingresso efetivo no plano B e aplicando a classificação de causa da L-099. (app/ponto/motor_calculo_v2.py:582, app/ponto/management/commands/e6_oraculo.py:53)
- **1787** — cálculo v3 por `pontualidade_por_dia` e `pontualidade_do_dia`, filtrando repetição da identidade do par e distinguindo a inversão que mascara o defeito. (app/ponto/calculador/alimentacao.py:241, app/ponto/calculador/regras.py:177)
- **2328** — escolha real do Partido/Partido Noturno com pausa interna ao período. Repetir a medida publicada da comp. 11 na 10. (app/core/regua_cct.py:428, app/ponto/motor_calculo_v2.py:3199-3205)
- **2350** — escolha real do Comercial cujo limite por marcos ou fallback diverge do previsto. (app/ponto/motor_calculo_v2.py:1375,3676-3699)
- **2702** — `_carregar_decisoes_he` e `apurar_lote`, filtrando decisões revogadas, feriado D+1 e falha do retrato que interrompe o lote. Contar também retidos. (app/ponto/motor_calculo_v2.py:1569, app/ponto/services/he_pendente_lavrado.py:186)
- **2330** — `turnos_do_colab` e `dia_do_turno_da_batida`, filtrando pares históricos cuja reapresentação conjunta altera o julgamento. Medir separadamente a duração da trava de exportação. (app/ponto/turnos.py:1864,3070, app/folha/export.py:599)

**Exportação, comum às três sondas.** Usar `competencia_entregue`, `montar_linhas_export` e `txt_vigente_x_gravado`. Confirmar erro pela regra e pelos insumos do momento da exportação. Divergência de hash sozinha comprova alteração posterior. A competência 09 está protegida pelo corte vigente. (app/folha/export.py:668,743,802, app/docs/LEIS.md:138,160, app/docs/CORTES.md:725)

### Total por destino

| Destino | Quantidade |
|---|---:|
| CURADA | 0 |
| AVISO | 0 |
| LISTA AO DP | 1 |
| FATIA DA OBRA DONA | 0 |
| MEDIR | 18 |
| **Total** | **19** |

O destino da O10-C decorre do corte expresso dos 16 SOLO. As demais dívidas ainda carecem da medida exigida pela estratificação, inclusive as que possuem números históricos. (app/docs/PROMPTS.md:1907, app/docs/CORTES.md:724)

## 19/12 01:52 · sessao 675ea026c39d · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 19 | proximo: medir 16 dividas e encaminhar 3 ao DP | onde: app/docs/CORTES.md:724

Classificação pela causa, conforme `app/docs/LEIS.md:124,534`. As medidas históricas citadas carecem de confirmação nos termos da FOLHA-ESTRATIFICA, razão pela qual o impacto atual permanece [nao verificado].

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---:|---|---|---|---|---|---|---|---|---|
| 2693 | APP-MENSAGENS-MSG-0 | ESTRUTURA. Juiz da cobrança existe. Permanecem dois escritores de justificativa. | [nao verificado]. Histórico de 18/12, 65 e 66 colabs em sondas distintas. | [nao verificado] | [nao verificado] | Unificar a gravação na porta existente. Padrão Single Writer Principle. | MEDIR | APP-MENSAGENS | `app/api/views.py:1946`, `app/ponto/views.py:1679`, `app/chamados/juizes.py:2505`, `app/docs/RELATO.md:10400,10429` |
| 2711 | BATIDA-DEDUP-RESIDUOS | ESTRUTURA. Deduplicação compartilhada já existe. Restam ramo órfão, janelas distintas e corrida entre consulta e criação. | [nao verificado] | [nao verificado] | [nao verificado] | Na porta de batida. Padrão idempotência com restrição única já existente. | MEDIR | BATIDA-DEDUP-RETRATADA | `app/api/views.py:536,739`, `app/ponto/registro_batida.py:171,199,223`, `app/ponto/models.py:111` |
| 2691 | BO-0611-05-RESTO-DA-CLASSE | ESTRUTURA. L-030 declara a guarda. Colisão ainda responde sucesso e a fila elimina a tentativa. Selfie impede batida. Existem outras barreiras de acesso. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso nas recusas, guarda compartilhada e validação de coordenadas. Coordenada cadastral incompleta pertence ao admin. Padrão Single Writer Principle. | MEDIR | MOTOR-LE-O-TURNO | `app/docs/LEIS.md:78`, `app/api/views_core.py:519,669`, `app/static/pwa.js:158`, `app/templates/ponto/bater_ponto_v2.html:330`, `app/ponto/services/vinculo_na_lista.py:49` |
| 2562 | E1-FILA-V2-3-A-6 | ESTRUTURA. V2-5 curado. V2-6 retirado. V2-4 captura relógio na borda, porém deixa de repassá-lo ao juiz. V2-3 depende de a porta entregar o dono relido. | [nao verificado] | [nao verificado] | [nao verificado] | Na entrega do dono e do relógio pela porta existente. Padrão Single Source of Truth. | MEDIR | FIO-E0-V4-E1-ENTRADAS | `app/chamados/juizes.py:654,921`, `app/chamados/management/commands/backfill_veredito_lavrado.py:94`, `app/config/crons.py:926`, `app/docs/CORTES.md:683` |
| 2725 | ABSOLVIDA-PELA-FOLGA | ESTRUTURA. Escritor deriva dia do turno. Migração exclui órfã materializada e juiz lê o dia persistido. | [nao verificado]. Histórico de 66 perguntas com dia errado. | [nao verificado] | 27 perguntas em competências exportadas 08/09. Erro no TXT [nao verificado]. | Na chave do dia pelo escritor existente. Padrão Single Writer Principle. | MEDIR | SAIDA-NOTURNA-NO-DIA-CERTO / FIO-E0-V4-E1-ENTRADAS | `app/chamados/services/fio.py:2138`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:169`, `app/chamados/juizes.py:351`, `app/docs/RELATO-ARQUIVO.md:46603` |
| 2565 | E1-FILA-V2-2-OUTRAS-PORTAS | ESTRUTURA. Ordem global e fecho transitivo existem. Algumas portas ainda travam conjuntos locais. | [nao verificado]. Acervo A3=0 em 09/11. | [nao verificado] | [nao verificado] | Aplicar fecho antes da escrita pela porta existente. Padrão Single Writer Principle. | MEDIR | FIO-E0-V4-E1-ENTRADAS | `app/chamados/models.py:324,3239`, `app/chamados/services/materializacao.py:2367`, `app/chamados/services/disputa_emissao.py:1030`, `app/docs/BACKLOG.md:2565` |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | ESTRUTURA. Retirada de episódio retratado sem turno é declarada. Motivo de horário sem dia continua descartado com logger. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe aviso na emissão quando fato vivo fica sem destino. Peça específica de mercado [nao verificado]. | MEDIR | FIO-E0-V4-E1-ENTRADAS, que absorveu BUG-PLANTIO-NOTURNO-MAIS-1 | `app/chamados/services/disputa_emissao.py:453`, `app/chamados/services/fio.py:2120`, `app/docs/BACKLOG.md:2280,2780` |
| 2606 | REGULARIZAR-TRAVA-PELO-DIA | ESTRUTURA. Disputa aberta de qualquer dia barra o lote antes da análise dos itens. | [nao verificado]. Um caso-prova no BACKLOG. | [nao verificado] | [nao verificado] | Aviso pré-lote pela UI. A guarda deve consultar a pergunta viva do dia. Padrão Aggregate Root. | MEDIR | RAIZ-DA-DISPUTA F1 | `app/chamados/services/regularizacao_ext.py:118`, `app/chamados/juizes.py:974`, `app/docs/BACKLOG.md:2606` |
| 2200 | P4-SYNC-FERIADO | ESTRUTURA. Sincronização ainda grava a partir de snapshot sem a sequência de travas exigida. | [nao verificado] | [nao verificado] | [nao verificado] | Na própria sincronização. Padrão Lock Ordering. | MEDIR | P4-SYNC-FERIADO, dependente de MAPA-TRAVAS | `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73`, `app/docs/BACKLOG.md:2200`, `app/docs/PROMPTS.md:2769` |
| 2196 | [nome]-BOTAO-EM-FOLGA-DA-ESCALA | CADASTRO. Edição humana da folga é permitida e atribui os marcos do dia. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso específico no popover sobre transformar folga da escala em trabalho. Confirmação explícita e trilha já são mecanismos disponíveis. | LISTA AO DP | Obra do botão de feriado, `BACKLOG.md:2175` | `app/colaboradores/services/calendario.py:871`, `app/ponto/portas/celula.py:728-772`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:11` |
| 2239 | FERIADO-NASCER-ACHADOS-V1 | ESTRUTURA. Precedência de cargo e marca declarada. Sync já preserva a marca no alcance definido. Persiste exclusão dos vínculos futuros. | [nao verificado] | [nao verificado] | [nao verificado] | Na propagação da marca ao vínculo. Padrão Single Writer Principle. | MEDIR | FERIADO-POR-POSTO; P4 no sync | `app/escala/models.py:1041-1064,1523-1553`, `app/colaboradores/services/feriado_do_posto.py:209-225`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:48-64` |
| 2240 | FERIADO-NASCER-ACHADOS-V2 | ESTRUTURA. Reabertura conserva chave antiga, vigia aceita trilha histórica ampla e signals consultam relógio próprio. | [nao verificado] | [nao verificado] | [nao verificado] | Na reabertura, na trilha do ato e no relógio da borda. Padrões Audit Trail e Clock Injection. | MEDIR | FERIADO-POR-POSTO; BUG-A/BUG-D; RELOGIO-NA-BORDA | `app/colaboradores/services/vinculo.py:1163-1190`, `app/escala/services/vigencia_sem_trilha.py:43-76`, `app/escala/signals.py:67,119`, `app/docs/TICKETS.md:578,582`, `app/docs/BACKLOG.md:2840-2841` |
| 2184 | CDV-D3-SAVE-INTEGRAL | ESTRUTURA. Desligamento já relê sob trava e grava campos específicos. Vincular e transferir ainda usam gravação integral de objeto carregado anteriormente. | [nao verificado] | [nao verificado] | [nao verificado] | Na porta existente, com `update_fields` ou recarga sob trava. Padrão prevenção de Lost Update. | MEDIR | CODIGO-DOMINIO-VALIDO | `app/colaboradores/views.py:348,377,1495,1516`, `app/colaboradores/services/colaborador.py:140-160`, `app/colaboradores/services/desligamento.py:137-184,230` |
| 2197 | FERIADO-VINCULO-CHAVE-PELA-TELA | CADASTRO. Escritor com trilha e regeneração existe. Escopo de edição humana aguarda corte. | [nao verificado] | [nao verificado] | [nao verificado] | Decisão cadastral no vínculo pela porta existente. Padrão Single Writer Principle e Audit Trail. | LISTA AO DP | FERIADO-POR-POSTO | `app/colaboradores/views.py:428-478`, `app/colaboradores/services/vinculo.py:897-952`, `app/docs/BACKLOG.md:2197` |
| 2198 | FERIADO-MARCA-DO-POSTO-NO-POST | CADASTRO. Porta própria exige autor, motivo e trilha. Formulário comum recusa essa escrita. | [nao verificado] | [nao verificado] | [nao verificado] | Orientação no cadastro do posto e uso da porta conforme corte. Padrão Single Writer Principle e Audit Trail. | LISTA AO DP | FERIADO-POR-POSTO | `app/colaboradores/views.py:899-932`, `app/colaboradores/services/estrutura.py:66-79`, `app/colaboradores/services/feriado_do_posto.py:271-374`, `app/docs/BACKLOG.md:2198` |
| 2695 | APP-MENSAGENS-BECO-ACEITE-AGENDA | ESTRUTURA. Aceite específico funciona no detalhe. Mensagem livre registra ocorrência. Sintoma iOS [nao verificado]. | [nao verificado]. Dois chamados históricos. | [nao verificado] | [nao verificado] | Aviso com acesso ao detalhe. Ação de aceite já existe. Peça específica de mercado [nao verificado]. | MEDIR | APP-MENSAGENS | `app/colaboradores/views.py:2500-2542`, `app/chamados/views.py:495,1079`, `app/api/views.py:956`, `app/chamados/services/acoes_chamado.py:84`, `app/escala/services/agenda.py:39` |
| 1828 | CADASTRO-DE-CCT-SEM-CARTORIO | ESTRUTURA no controle residual. Cartório já implementado. A divergência histórica de dinheiro decorreu de CADASTRO. Permanecem vigia e decisão sobre lavra existente. | [nao verificado]. Histórico 19/10, 419 colabs com carimbo anterior à régua viva, incluindo 396 da emp2. | [nao verificado] | Comp. 10 ainda aberta em 19/10. Resultado posterior [nao verificado]. | Aviso na porta de alteração da convenção. Tratamento da lavra aguarda corte. Padrão Audit Trail já aplicado. | MEDIR | APLICACAO-CONVENCAO-SEM-VIGENCIA | `app/core/services/aplicacao_convencao.py:89-156`, `app/core/regua_cct.py:297,396`, `app/folha/porta_export.py:286`, `app/docs/RELATO-ARQUIVO.md:359`, `app/docs/BACKLOG.md:1828,1839` |
| 2708 | DATA-EVENTO-CRU | ESTRUTURA. Juiz distingue conversa de fato. Validação ainda encaminha data crua ao recálculo. | [nao verificado]. Censo histórico de 190 leitores Python, 4 templates e 2 chaves JSON. | [nao verificado] | [nao verificado] | Consumidores devem ler o juiz existente. Padrão Single Source of Truth. | MEDIR | DATA-EVENTO-CRU | `app/chamados/juizes.py:351`, `app/chamados/services/validacao.py:819-821`, `app/docs/RELATO-ARQUIVO.md:46701`, `app/docs/BACKLOG.md:2708` |
| 1553 | O70 | ESTRUTURA. Gerador atribui geradora e juiz possui fallback declarado. Há esvaziamento intencional da geradora em futura sem vínculo. Folha ainda possui tratamento distinto dos dias sem carimbo. | [nao verificado]. Os 6.848 dia-colab históricos foram preenchidos em 27/09; exposição posterior carece de estratificação. | [nao verificado] | [nao verificado] | Na geração da célula e leitura do vínculo. Padrão Single Source of Truth. | MEDIR | O70, junto da autoridade O69 | `app/escala/alimentacao.py:240-298`, `app/ponto/portas/celula.py:299-356`, `app/ponto/services/fechamento.py:236-274`, `app/docs/RELATO-ARQUIVO.md:7847-7852,50563` |

## Causas compartilhadas

- **2693 e 2695** — portas do colaborador com semânticas distintas. Dona APP-MENSAGENS. Justificativa e aceite são operações diferentes (`app/docs/BACKLOG.md:2693-2695`).
- **2711 e 2691** — deduplicação e admissibilidade duplicadas entre cascas e porta de batida. Dona BATIDA-DEDUP-RETRATADA pelo resíduo de dedup, MOTOR-LE-O-TURNO pelas demais barreiras (`app/ponto/registro_batida.py:171`, `app/api/views_core.py:519,669`).
- **2562 e 2565** — entrega do dono, fecho e ordem das travas. Dona FIO-E0-V4-E1-ENTRADAS (`app/docs/BACKLOG.md:2556-2565`).
- **2725, 2780 e 2708** — família de atribuição e consumo do dia do turno, com causas específicas de chave persistida, emissão silenciosa e leitor cru. Donas já indicadas na tabela (`app/chamados/juizes.py:351`, `app/chamados/services/disputa_emissao.py:453`, `app/chamados/services/validacao.py:819`).
- **2200 e 2239(c)** — sincronização da marca. Dona P4-SYNC-FERIADO. **2239(b) e 2240(a)** — propagação da chave pela vigência do vínculo. Dona FERIADO-POR-POSTO (`app/docs/BACKLOG.md:2200,2239,2240`).
- **2196, 2197 e 2198** — atos cadastrais nos três escopos, dia, vínculo e posto. Dona FERIADO-POR-POSTO e sua porta de edição pela tela (`app/docs/BACKLOG.md:2175,2196-2198`).
- **1828 e APLICACAO-CONVENCAO-SEM-VIGENCIA** — alteração da régua durante a competência. O cartório já existe e o tratamento temporal pertence à obra de vigência. O efeito cadastral histórico segue ao DP (`app/docs/BACKLOG.md:1828,1839`).

## Sondas necessárias

**Critério comum.** Universo integral por empresa e competência, inicialmente 12/2026 e 11/2026. Aplicar `universo_da_competencia` e `janela_fechamento`, contar colaboradores distintos atingidos, dia-colab, minutos por rubrica e divergências efetivas de TXT. Conferir o filtro causal contra o resultado da função real em toda a competência, com FP=0 e FN=0, repetindo na anterior sem ajuste. Estoque e documentos em leitura na produção. Reprodução de portas, concorrência e motor na sombra, com transação desfeita (`app/docs/CORTES.md:724`, `app/ponto/janelas.py:66`, `app/ponto/services/fechamento.py:505,648`, `app/folha/export.py:668,743,879`).

- **Batidas — 2711, 2691.** Todas as tentativas e batidas dos colaboradores da competência. Estratos de colisão, janela 5min/60s, concorrência, resposta de sucesso sem gravação, selfie, turno aberto, acesso e coordenada parcial. Julgar pelas portas `registrar_batida`, `colisoes_tipo_oposto`, `selfie_ausente`, `turno_aberto_de` e `erro_situacao_login`. Reprodução na sombra. Cobertura das tentativas descartadas no aparelho [nao verificado] (`app/ponto/registro_batida.py:110,124,171`, `app/ponto/turnos.py:2327`, `app/api/login_helpers.py:114`).
- **Chamados, disputas e agenda — 2693, 2562, 2565, 2725, 2780, 2606, 2695, 2708.** Todo o grafo de atendimento, dias e turnos, justificativas, propostas e itens de regularização. Estratificar divergência de cobrança, dono/relógio, fecho de travas, absolvição pelo dia incorreto, motivo vivo descartado, regularização barrada por outro dia, aceite sem efeito e leitura crua que muda decisão. Usar `cobranca_da_justificativa`, `pergunta_viva`, `_dia_de_turno_da_pergunta`, `fecho_do_repasse`, `procedencia_fina`, `materializar_regularizacao_externa` e `acao_responder_agenda`. Para 2725 incluir as competências históricas 08/09/10 e anterior 07. Estoque em leitura, atos na sombra (`app/ponto/services/justificativa.py:16`, `app/chamados/juizes.py:351,974,2505`, `app/chamados/services/disputa_emissao.py:1030`, `app/escala/servico_jornada.py:516`, `app/chamados/services/regularizacao_ext.py:37`, `app/chamados/services/acoes_chamado.py:84`).
- **Calendário, vínculos e células — 2200, 2196, 2239, 2240, 2197, 2198, 1553.** Todo colab-dia, posto, vínculo e célula da janela. Estratificar snapshot concorrente, folga própria editada em feriado, vínculo futuro ou reaberto com marca divergente, trilha alheia ao ato, decisão administrativa comprovada sem rota e geradora ausente em dia com vínculo válido. Julgar por `feriado_vira_folga`, `vinculo_do_dia`, `apurar_por_fatia` e pelas portas existentes de edição e propagação. Distinguir futura intencionalmente sem vínculo. Para O70 incluir 09/2026 e 08/2026. Leitura do estoque, reprodução e cálculo na sombra (`app/escala/models.py:1529`, `app/escala/alimentacao.py:240`, `app/ponto/services/fechamento.py:167`, `app/ponto/portas/celula.py:299-356,663`, `app/colaboradores/services/vinculo.py:897,1157`).
- **Gravação integral — 2184.** Todo colaborador da competência e atos de cadastro, vinculação e transferência. Filtro causal de alteração concorrente de campo seguida de gravação de instância anterior, comparando `salvar_inteiro` com `salvar_campos` e a classificação real do export. Reprodução concorrente na sombra. Incidência histórica depende de trilha comprobatória [nao verificado] (`app/colaboradores/services/colaborador.py:140-160`, `app/folha/export.py:879,995`).
- **Convenção — 1828.** Todas as empresas, aplicações de convenção e lavras da competência. Estratificar mudança da aplicação entre lavraturas com alteração efetiva da régua, usando `regua_para`, `get_motor_cct`, `impressao_da_regua` e `regua_das_linhas`. Medir 12/11 e reproduzir 10/09. Conferir minutos por rubrica na sombra e TXT efetivamente entregue (`app/core/regua_cct.py:297,396,428`, `app/folha/porta_export.py:286`, `app/folha/export.py:668,743`).

## Total por destino

Conforme as 19 linhas da tabela e a precedência de CADASTRO/BATIDA da L-099 (`app/docs/LEIS.md:124`).

- CURADA — 0
- AVISO — 0
- LISTA AO DP — 3
- FATIA DA OBRA DONA — 0
- MEDIR — 16

**Total: 19 de 19.** Nenhuma medida atual completa nos termos de `app/docs/CORTES.md:724` foi verificada.

## 19/12 01:52 · sessao a9d40b0c92ee · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code rodar ruff e volta | onde: app/folha/tests/test_retrato_destinos_no_core.py:237

**Diff reaplicado**

- `test_os6_fio_unico_sem_banco.py:480` — acrescentado `posto_id=17`.
- `test_os6_fio_unico_sem_banco.py:546-550` — conferência do endereço do Plano de Folgas, incluindo `ec` e `posto`.
- `test_retrato_destinos_no_core.py:234-260` — reaplicado integralmente o x_1, com a única diferença na linha 237:

```python
def carregar_vinculos(pares, pares_pedidos=pares_pedidos, vinculos=vinculos):
```

**Conferência com x_1:** os hashes dos dois arquivos coincidem com os blobs do anexo ao desfazer exclusivamente a alteração da assinatura acima.

**D3:** `test_os6_botao_do_dia.py:81` simula vínculos nulos, mas exercita validar e decidir (`:113-128`). `test_retrato_porta_pelo_motivo.py:60,211,255-264` simula vínculo sem `posto_id` e desativa o defeito de folga, conferindo o endereço lavrado por `portas_da_linha` (`:163`). Ambos preservados.

AST e `git diff --check` passaram. Ruff indisponível localmente, suite e mutante f4m [nao verificado]. Django não executado. [nao verificado]

LEI-AKITA: origem=fixtures dos dois testes, testemunha=escala/alimentacao.py::vinculos_dos_dias, RED=volta_f4l (1 erro, 1 falha), quem-mais-le=nenhum, juizes novos=0, padrao=juiz unico. [nao verificado]

## 19/12 01:51 · sessao 36fdf98a8bad · - · - · origem=Ronald (tmux)

Os sete itens têm causa estrutural. A medida atual estratificada continua pendente.

- **1402:** rateio curado, leitor residual fora da lavratura. Dona O140. `app/folha/export.py:169`, `app/docs/RELATO-ARQUIVO.md:1539-1548`.
- **1593:** migração parcial, relatório normal já consulta o juiz de desligamento. Dona O134/DOSSIES. `app/relatorios/services.py:124-130`, `app/folha/export.py:930`.
- **1787:** duplicação permanece na pontualidade v3. Dona O280. `app/ponto/calculador/alimentacao.py:318`, `app/ponto/calculador/regras.py:278-284`.
- **2744:** trilha da VOLTA curada, IDA residual. Dona REVERTER-DIA-SEM-RECALCULO. `app/ponto/management/commands/aplicar_col900.py:207-252`.
- **2845:** DNA cru e instante sem fuso permanecem. Dona TIPO-NA-FONTE. `app/ponto/management/commands/gerar_celulas.py:68-69`, `app/ponto/services/lastro.py:165-177`.
- **1550:** plano B permanece. Dona O68. O número histórico mistura dias e chamadas de motor. `app/ponto/motor_calculo_v2.py:594-623`, `app/ponto/management/commands/plano_b_no_dinheiro.py:20-29`.
- **2328:** defeito permanece, medida histórica zero na competência 11 e decisão de somente registrar. Competência anterior e situação atual [não verificado]. `app/ponto/motor_calculo_v2.py:3199-3205`, `app/docs/RELATO.md:10929`.

Sondas detalhadas encaminhadas ao agente principal. Nenhum arquivo alterado.

## 19/12 01:51 · sessao 3340cb6e9cd4 · - · - · origem=Ronald (tmux)

Conferidas as seis dívidas.

- **MEDIR — ESTRUTURA:** 2330, 2350, 2702, 2235 e 2788. Os defeitos remanescentes têm prova no código, mas o impacto causal de frota permanece [nao verificado].
- **LISTA AO DP — CADASTRO:** 2837, por decisão expressa sobre os 16 lançamentos históricos SOLO, sem substituto identificado. `app/docs/RELATO-ARQUIVO.md:47629,47634`. A quantidade de colaboradores e minutos permanece [nao verificado].

As provas, obras donas, padrões candidatos e sondas foram encaminhados ao agente principal. Nenhum arquivo foi alterado.

## 19/12 01:50 · sessao d47a4fc08e1c · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | já faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2693 | APP-MENSAGENS-MSG-0 | ESTRUTURA. Juiz da cobrança existe, mas ambos os escritores permanecem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, escritor único. Aviso insuficiente. Padrão Single Writer Principle. | MEDIR | APP-MENSAGENS (MSG-1..4) | app/api/views.py:1946-1994, app/ponto/views.py:1679-1727, app/ponto/services/justificativa.py:16, app/chamados/juizes.py:2505, app/docs/CORTES.md:528, app/docs/BACKLOG.md:2693-2694 |
| 2562 | E1-FILA-V2-3-A-6 | ESTRUTURA. V2-3 permanece como acesso direto, efeito depende da entrega do dono pela porta. V2-4 já captura relógio único, mas não o repassa ao juiz. V2-5 curado. V2-6 retirado. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, pela entrega do dono e relógio na porta existente. Aviso insuficiente. | MEDIR | FIO-E0-V4-E1-ENTRADAS | app/chamados/juizes.py:921,654, app/chamados/management/commands/backfill_veredito_lavrado.py:94-106, app/config/crons.py:926, app/docs/CORTES.md:683, app/docs/GRADE-MESTRA.json:578 |
| 2565 | E1-FILA-V2-2-OUTRAS-PORTAS | ESTRUTURA. Ordem global e fecho transitivo existem, escritores ainda alcançam universos locais. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, fecho antes da escrita. Single Writer Principle. | MEDIR | FIO-E0-V4-E1-ENTRADAS | app/chamados/models.py:324,3239, app/chamados/services/materializacao.py:2348-2388, app/chamados/services/disputa_emissao.py:1030, app/docs/BACKLOG.md:2565, app/docs/GRADE-MESTRA.json:575 |
| 2606 | REGULARIZAR-TRAVA-PELO-DIA | ESTRUTURA. Disputa de qualquer dia barra lote antes da iteração dos itens. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso pré-lote ajuda. A guarda precisa julgar pelo dia do item. Aggregate Root. | MEDIR | RAIZ-DA-DISPUTA F1 | app/chamados/services/regularizacao_ext.py:37,118-128, app/chamados/juizes.py:974, app/docs/PROMPTS.md:2158, app/docs/BACKLOG.md:2606 |
| 2695 | APP-MENSAGENS-BECO-ACEITE-AGENDA | ESTRUTURA. Aceite específico funciona no detalhe, mas mensagem livre da API e do fio só registra ocorrência. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso com acesso ao detalhe mitiga. Ação canônica de aceite já existe. Peça de mercado específica [nao verificado]. | MEDIR | APP-MENSAGENS | app/colaboradores/views.py:2500-2542, app/chamados/views.py:495,1079-1163, app/api/views.py:956-984, app/chamados/services/acoes_chamado.py:84, app/escala/services/agenda.py:39, app/docs/BACKLOG.md:2695 |

**Medidas históricas:** 2693 registrou 579 chamados, dos quais 339 com cobrança viva em 11/11. Em 18/12, sonda de leitura encontrou 463 pendentes de 177 colabs, 126 colab-dias recusados em 65 colabs e 127 justificativas ambíguas em 66 colabs com vínculo correto. Os números carecem de estratificação por competência, minutos e repetição anterior. app/docs/BACKLOG.md:2693, app/docs/RELATO.md:10380,10400,10429.

2565 tem acervo A3=0 registrado em 09/11. 2606 e 2695 têm casos-prova individuais. app/docs/BACKLOG.md:2565,2606,2695.

**Sondas agrupadas**

- 2693/2695: universo integral de chamados, justificativas e agendas pelos dias das competências 12/2026 e 11/2026. Comparar cobrança real com C8, origem e ponteiro da justificativa, mensagens do titular, ocorrência `agenda_respondida` e proposta vinculada. Escritores somente na sombra. app/ponto/services/justificativa.py:16, app/chamados/juizes.py:2505, app/chamados/services/acoes_chamado.py:84.
- 2562/2565/2606: universo integral de colaboradores, disputas, chamados, perguntas e lotes confirmados nas mesmas competências. Comparar juiz com dono relido e relógio único, conjuntos locais com fecho transitivo, guarda de regularização com pergunta viva do dia. Ensaios concorrentes e materialização na sombra. app/chamados/juizes.py:756,974, app/chamados/services/trava_do_colaborador.py:103, app/chamados/services/disputa_emissao.py:1030, app/chamados/services/regularizacao_ext.py:37.
- Para ambas, validar filtro causal com FP/FN zero, contar colabs únicos e minutos por rubrica, repetir na competência anterior sem ajuste. Comparar devido com exportado pelo recálculo em leitura (`calcular_devido=True`) e exportadores existentes. app/docs/CORTES.md:724, app/ponto/services/fechamento.py:648, app/folha/export.py:802,879.

Causas comuns: 2693/2695, portas do colaborador com operações divergentes, dona APP-MENSAGENS. 2562 V2-6/2565, ordem das travas, dona FIO-E0-V4-E1-ENTRADAS. app/docs/BACKLOG.md:2693-2695,2562-2565, app/docs/GRADE-MESTRA.json:575,578.

Total parcial: **5 MEDIR**.

## 19/12 01:50 · sessao 3c405f987531 · - · - · origem=Ronald (tmux)

As cinco dívidas têm causa ESTRUTURA e destino MEDIR. Há evidência histórica de falhas em perguntas e de leitores duplicados, mas o impacto por competência exigido pelo corte FOLHA-ESTRATIFICA permanece [nao verificado]. `app/docs/LEIS.md:124`, `app/docs/CORTES.md:724`.

| BACKLOG linha | obra | já faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2711 | BATIDA-DEDUP-RESIDUOS | Deduplicação e resposta reutilizada existem. Persistem duplicação e corrida entre consulta e criação. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na porta de batida. Padrão Single Writer Principle e chave única. | MEDIR | BATIDA-DEDUP-RETRATADA | `app/ponto/registro_batida.py:171`, `:199`, `:223`; `app/ponto/models.py:111`; `app/api/views.py:739`; `app/docs/BACKLOG.md:2710–2711` |
| 2691 | BO-0611-05-RESTO-DA-CLASSE | L-030 declara admissibilidade. Colisão ainda devolve sucesso e elimina tentativa offline. Selfie impede batida. Dedup das cascas usa 5 min, porta 60 s. | [nao verificado] | [nao verificado] | [nao verificado] | Parcialmente, aviso na origem e guarda central. Coordenada cadastral incompleta cabe ao admin, erro `float(None)` é estrutural. Padrão Single Writer Principle. | MEDIR | MOTOR-LE-O-TURNO / BO-0611-05 | `app/docs/LEIS.md:78`; `app/api/views_core.py:519`, `:669`; `app/static/pwa.js:158`; `app/templates/ponto/bater_ponto_v2.html:330`; `app/templates/ponto/triagem/apto.html:254`; `app/ponto/views.py:262`, `:334`; `app/ponto/services/vinculo_na_lista.py:49`; `app/docs/BACKLOG.md:2691` |
| 2725 | ABSOLVIDA-PELA-FOLGA | Escritor deriva dia do turno; migração exclui `orfao_14h` materializada. | [nao verificado]; 66 perguntas históricas | [nao verificado] | 27 perguntas em competências exportadas 08/09, erro monetário [nao verificado] | Escritor do dia e tratamento do estoque; Single Writer Principle. | MEDIR | SAIDA-NOTURNA-NO-DIA-CERTO / FIO-E0-V4-E1-ENTRADAS | `app/chamados/services/fio.py:2138`; `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:169`; `app/chamados/juizes.py:351`; `app/docs/RELATO-ARQUIVO.md:46603`; `app/docs/BACKLOG.md:2725` |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | Retirada de episódio retratado sem turno é declarada. Motivo de horário sem dia ainda é descartado com `logger.info`. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso na emissão quando fato vivo fica sem destino. Peça específica de mercado [nao verificado]. | MEDIR | FIO-E0-V4-E1-ENTRADAS, que absorveu BUG-PLANTIO-NOTURNO-MAIS-1 | `app/chamados/services/disputa_emissao.py:453`; `app/ponto/turnos.py:3070`; `app/chamados/services/fio.py:2120`; `app/docs/BACKLOG.md:2280`, `:2780` |
| 2708 | DATA-EVENTO-CRU | Juiz distingue conversa de fato; validação ainda usa dia cru. | [nao verificado]; censo histórico de 190 leitores Python + 4 templates + 2 chaves JSON | [nao verificado] | [nao verificado] | Migrar consumidores para juiz existente. Single Source of Truth. | MEDIR | DATA-EVENTO-CRU | `app/chamados/juizes.py:351`; `app/chamados/services/validacao.py:819`; `app/docs/RELATO-ARQUIVO.md:46701`; `app/docs/BACKLOG.md:2708` |

**Sondas agrupadas**

- 2711 e 2691. Universo integral de colaboradores/dias/tentativas das competências 12 e 11. Julgar colisão, dedup, ausência de selfie, turno aberto, barreira de login e destino da tentativa com `colisoes_tipo_oposto`, `registrar_batida`, `selfie_ausente`, `dia_do_turno_da_batida`, `turno_aberto_de`, `erro_situacao_login`. Contar distintos e minutos por causa/rubrica. Portas em sombra, com transação desfeita. Tentativas descartadas no aparelho podem faltar ao universo retrospectivo, portanto cobertura e FP/FN zero [nao verificado]. `app/ponto/registro_batida.py:110`, `:124`, `:171`; `app/ponto/turnos.py:2327`, `:3070`; `app/api/login_helpers.py:114`.
- 2725, 2780 e 2708. Universo integral das perguntas, disputas, dias e turnos da competência 12 e anterior 11. Repetir também 08/09/10 e anterior 07 para a classe histórica. Filtros causais respectivamente `orfao_14h` sem resposta absolvida por célula no dia errado, motivo de horário sem dia apesar de fato vivo e leitura crua do dia que altera resultado do juiz. Usar `_fonte_viva`, `resolver_data_evento`, `dia_do_turno_da_batida`, `procedencia_fina`, `_dia_de_turno_da_pergunta` e `pergunta_viva`. Leitura para estoque, reprodução de atos em sombra. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95`; `app/escala/servico_jornada.py:495`, `:516`; `app/ponto/turnos.py:3070`; `app/chamados/juizes.py:351`, `:974`.
- Para ambas, aplicar `universo_da_competencia` e `recalcular_fechamento_mes`, comparar por rubrica e usar `competencia_entregue` e `txt_vigente_x_gravado` com as linhas recalculadas. Exigir FP/FN zero e repetir o filtro sem ajuste na competência anterior. `app/ponto/services/fechamento.py:505`, `:648`; `app/folha/export.py:668`, `:743`; `app/docs/CORTES.md:724`.

O laudo de 12/11 às 10:45 registra 931 perguntas históricas fechadas por `celula_absolveu`, das quais 66 com dia errado, 860 coerentes/sem turno, 4 ambíguas e 1 sem fonte. São 27 em competências exportadas e 39 nas demais. Não há contagem de colaboradores distintos ou minutos nem prova de erro no TXT. `app/docs/RELATO-ARQUIVO.md:46603`; `app/docs/BACKLOG.md:2725`.

Total do recorte atribuído: MEDIR 5.

## 19/12 01:50 · sessao 0827d7c4e789 · - · - · origem=Ronald (tmux)

Seis dívidas conferidas, todas ESTRUTURA pela L-099 (app/docs/LEIS.md:124). Destino MEDIR para as seis. As medidas históricas encontradas não demonstram todos os requisitos da estratificação (app/docs/CORTES.md:724).

- 2840 e 2841 têm a mesma causa e dona RELOGIO-NA-BORDA. Clock Injection está declarado em app/docs/PLANO-PADROES.md:97–103. Releituras persistem em app/escala/signals.py:67,119 e app/colaboradores/services/pos_vinculo.py:62. A porta da célula já recebe `hoje` em app/ponto/portas/celula.py:465,480–500.
- 2832 pertence a LASTRO-FAIXA-SEM-DEFAULT, com o fallback de efeito atribuído a EFEITO-SEM-FALLBACK-CATALOGO (app/docs/BACKLOG.md:2254,2831–2832). Fallback confirmado em app/ponto/precedencia.py:76–79, app/escala/services/semana_do_posto.py:168–179 e app/ponto/management/commands/reconciliar_grade.py:115–121.
- 2236 compartilha a causa com ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO (app/docs/BACKLOG.md:1511). A porta da marca salva o vínculo em app/colaboradores/services/vinculo.py:924–930, acionando a invalidação indiscriminada em app/escala/signals.py:138–146 e app/ponto/services/fechamento.py:2019–2025.
- 1369 continua contrariando a lei da pausa externa (app/escala/utils.py:468–485, app/docs/PROMPTS.md:2003). A medição histórica registrou sete turnos candidatos, três colaboradores na comp10 e três na comp11, sem medir aninhados (app/docs/RELATO-ARQUIVO.md:47276). Caso da comp09 já gravado corretamente, com diferença de 61 minutos perante código atual (app/docs/RELATO-ARQUIVO.md:47282).
- 2311 permanece divergente da autoridade do catálogo (app/ponto/services/dia_pago.py:399,422–437, app/ponto/catalogo/ausencias.py:92–93,293–295). Histórico de 15/11 registra 12 colaboradores e 73.380 minutos na comp11, sem diferença no TXT (app/docs/BACKLOG.md:2311, app/docs/RELATO-ARQUIVO.md:45743). O censo posterior registra comp09 14 colaboradores/40.675 minutos, comp10 191.411 minutos e comp11 53.616 gravados versus 147.576 vivos (app/docs/RELATO-ARQUIVO.md:45779–45780).

Sondas detalhadas e peças de mercado encaminhadas ao agente principal. Nenhum arquivo alterado.

## 19/12 01:50 · sessao 900c6e4c02ed · - · - · origem=Ronald (tmux)

As seis dívidas foram verificadas no código.

- **2200 — ESTRUTURA, MEDIR.** A sequência de travas exigida segue ausente. Dona P4-SYNC-FERIADO, dependente de MAPA-TRAVAS. Padrão Lock Ordering. `app/docs/BACKLOG.md:2200`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45–73`.
- **2196 — CADASTRO, LISTA AO DP.** O ato humano edita a folga da escala e atribui os marcos do dia. Cabe aviso específico no popover. `app/ponto/portas/celula.py:728–758`, `app/ponto/management/commands/gerar_celulas.py:88–110`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:11`.
- **2239 — ESTRUTURA, MEDIR.** A precedência de cargo e marca está declarada, e o sync já preserva a marca nos ciclos abrangidos. Persiste a exclusão dos vínculos futuros. Dona FERIADO-POR-POSTO. `app/escala/models.py:1041–1064`, `app/colaboradores/services/feriado_do_posto.py:209–225`, `app/docs/BACKLOG.md:2117`.
- **2240 — ESTRUTURA, MEDIR.** Persistem a reabertura com chave antiga, a amplitude histórica da trilha e o relógio relido pelos signals. Donas FERIADO-POR-POSTO, BUG-A/BUG-D e RELOGIO-NA-BORDA. `app/colaboradores/services/vinculo.py:1163–1190`, `app/escala/services/vigencia_sem_trilha.py:43–76`, `app/docs/TICKETS.md:578,582`, `app/docs/BACKLOG.md:2840–2841`.
- **2197 — CADASTRO, LISTA AO DP.** A porta de edição da chave existe. A escolha entre chave humana e derivada aguarda corte. `app/colaboradores/services/vinculo.py:897–952`, `app/docs/BACKLOG.md:2197`.
- **2198 — CADASTRO, LISTA AO DP.** A porta da marca existe, exige motivo, autor e trilha, e o formulário comum recusa essa escrita. `app/colaboradores/services/feriado_do_posto.py:271–374`, `app/colaboradores/services/estrutura.py:66–79`.

Colaboradores, minutos e exportadas erradas nas seis dívidas: [nao verificado]. A sonda integrada e as referências adicionais foram encaminhadas ao agente principal.

## 19/12 01:49 · sessao fb4aaafed1b6 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os dois testes e verificar o mutante | onde: app/folha/tests/test_os6_fio_unico_sem_banco.py:480

## Cura

- `app/folha/tests/test_os6_fio_unico_sem_banco.py:480` — vínculo simulado recebeu `posto_id=17`.
- `app/folha/tests/test_os6_fio_unico_sem_banco.py:546-550` — caso de 25/10 confere rota, empresa, mês, ano, EC e posto.
- `app/folha/tests/test_retrato_destinos_no_core.py:234-248` — simula o carregador na origem e registra os pares solicitados.
- `app/folha/tests/test_retrato_destinos_no_core.py:251-260` — preserva os oito hrefs gravados de `CASOS`, exige exatamente `(71, DATA)` para Plano de Folgas e nenhum par nos outros sete casos. O href vigente do Plano exige adicionalmente `ec=23&posto=31`.

## D3 — Outros leitores

- `app/folha/tests/test_os6_botao_do_dia.py:81` simula vínculos com valor `None`, mas seus casos exercitam validar e decidir (`:113-128`).
- A fixture compartilhada dos módulos c2 a c6 não simula o carregador (`app/folha/tests/test_os6_botao_do_dia_c2.py:52-131`). O caso Plano de Folgas da c6 verifica permissões e presença do botão, sem conferir seu endereço (`app/folha/tests/test_os6_botao_do_dia_c6.py:131-144`).
- `app/folha/tests/test_retrato_porta_pelo_motivo.py:141,211` simula vínculo sem `posto_id`. Seu leitor usa a publicação gravada (`:156-163`), conforme `app/folha/retrato_folha.py:1079-1083`. Portanto, esse caso não cobre o endereço vigente.

## RED-CERTO

O mutante substitui a consulta ao vínculo vigente pelos campos EC e posto do endereço gravado.

```diff
diff --git a/app/folha/portas_retencao.py b/app/folha/portas_retencao.py
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -282,7 +282,6 @@
     """Lê os endereços de HE lavrados e consulta o C19 para os demais verbos."""
     from datetime import date
     from chamados.services.tarefa_do_dia import carga_da_tarefa, destinos_das_datas, porta_da_tarefa
-    from escala.alimentacao import vinculos_dos_dias

     gravados = {}
     for registro in linha.get('tarefas_retencao') or ():
@@ -303,17 +302,13 @@
                for campo in ('motivos_por_dia', 'tarefas_retencao') for r in linha.get(campo) or () if r.get('data')}
     resultados = destinos_das_datas(colab, portas, datas, turnos_por_data=turnos, agora=agora, usuario=usuario,
                                     pode_abrir=pode_abrir, retidos=retidos)
-    # O endereço da oferta vigente segue o vínculo que responde pelo dia.
-    vinculos = vinculos_dos_dias(
-        (colab.pk, dia) for dia, (destinos, _, _) in resultados.items()
-        if any(d['tela'] == 'plano_folgas' for d in destinos))
     for dia, (destinos, _, _) in resultados.items():
-        ec = vinculos.get((colab.pk, dia))
-        if ec is None:
-            continue
         for destino in destinos:
             if destino['tela'] == 'plano_folgas':
-                destino['consulta'].update(ec=ec.pk, posto=ec.posto_id)
+                antigo = next((d for d in retidos.get(dia, {}).get('enderecos', ())
+                               if d['tela'] == 'plano_folgas'), {})
+                destino['consulta'].update({k: v for k, v in antigo.get('consulta', {}).items()
+                                            if k in ('ec', 'posto')})
     return {**gravados, **{dia.isoformat(): resultado for dia, resultado in resultados.items()}}


```

**Falhas esperadas do mutante [não verificado]**

- Fio único — ausência de `ec=1` e `posto=17` na consulta (`app/folha/tests/test_os6_fio_unico_sem_banco.py:548`).
- Retrato — lista vazia de pares solicitados e href vigente sem EC e posto (`app/folha/tests/test_retrato_destinos_no_core.py:256-257`).

## Entrega

Sintaxe dos dois arquivos conferida, `git diff --check` limpo e mutante validado com `git apply --check` sem aplicá-lo. Diff restrito aos dois arquivos autorizados. Nenhum Django executado nem bytecode gerado. Resultado dos testes e morte do mutante aguardam certificação pelo Code [não verificado]. [nao verificado]

LEI-AKITA — origem: fixtures acima | testemunha: `app/escala/alimentacao.py:346` | RED: volta_f4l, 1 erro e 1 falha conforme anexo | quem-mais-le: nenhum | juízes novos: 0 | padrão: juiz único.

## 19/12 01:46 · sessao 682fe3576e75 · REGISTRO-LIMPO-1812-1830 · verificador · origem=Code

RESUMO: verde | proximo: conferir a reversão, gravar as 356 marcas e registrar PAROU 356/363 | onde: app/docs/LEIS.md:62

**A. Números e referências**

- 178 + 110 + 33 + 42 = 363; somadas às 229 dívidas, totalizam 592. Os vereditos individuais e as 74 dívidas de dinheiro estão [nao verificado] independentemente do x_3.
- Confirmei 242 PENDENTES (108 tela, 123 portas, 11 feriado/prazo), contra 278 no BACKLOG. `app/core/juizes.py:495–1196`, `app/docs/BACKLOG.md:2978`.
- A classificação 105/26/111 permanece [nao verificado] integralmente. Isso impede certificar antecipadamente as 26 baixas.

**B. Escopo e correções**

- A–G e as regras finais de x_6 resolvem as divergências de medida, destino, arquivamento e baixa. Exatamente 10 colaboradores atende ao limiar, respeitada a classificação da L-099. `CLAUDE.md:233–239`, `app/docs/CORTES.md:724`, `app/docs/LEIS.md:124,137,141`.
- A interpretação sobre o construtor da baixa confere. A proibição de x_1 pertence à peneira. A emenda da L-126 permite ao Codex alterar `core/juizes.py`. `app/docs/LEIS.md:149`, `bin/codex_pergunta.sh:318`.
- Os 26 são candidatos à baixa. Cada saída exige as quatro condições da L-118. TELA-55 continua expressamente pendente. `app/core/juizes.py:898–900`, `app/docs/LEIS.md:141`.

**C. Fonte única**

Os três registros e os dois geradores existem e cumprem os papéis descritos. `bin/gerar_inventario.py:73,719–720`, `bin/gerar_backlog.py:63–148`.

Confirmei 469 obras na GRADE e o exemplo de estado desatualizado, apesar da conciliação registrada em 11/12. `app/docs/GRADE-MESTRA.json:100`, `app/docs/BACKLOG.md:934`, `app/docs/RELATO.md:2385`.

Já existe corte estabelecendo o JSON como fonte da própria GRADE. A autoridade comum aos três registros permanece decisão do contrato. A correção F respeita esse limite. `app/docs/PROMPTS.md:3495`, `bin/placar_grade.py:243–270`.

**D. H, I e PRONTO**

- **H resolve.** As 356 marcas podem ser gravadas como entrega parcial, mediante a conferência de preservação prevista em E. O ensaio, os hashes e a reversão relatada estão [nao verificado]. A reabertura de ORFAS-VOLTOU está confirmada. O PRONTO continua exigindo 363 ou novo aval aceitando o saldo de sete. `app/docs/LEIS.md:62,137`, `app/docs/BACKLOG.md:2247`.
- **I resolve.** Dez marcos comportam as 229 entradas dentro do teto. Conferir 229 dívidas únicas, as 74 de dinheiro primeiro, competência, destino, números, referência da prova e até 25 linhas físicas por marco. `app/docs/LEIS.md:157`, `app/docs/CORTES.md:724`.
- O restante do PRONTO é verificável pelas 111 conclusões individuais, pelas baixas com contador e teste que morde, e pelo contrato apresentado no chat. `app/docs/LEIS.md:141`, x_1_aval.txt:1.

**Nenhuma oposição legal restante ao plano corrigido.** A conclusão do arquivo permanece pendente pelo saldo declarado. `app/docs/LEIS.md:62`.

perguntas de lei: 0

## 19/12 01:45 · sessao 6c77076cb3ca · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED, mutante e suite | onde: app/ponto/tests/test_intervalo_nucleo_motor_f2.py:315

**D1 aplicada.** Alterados somente os dois `assertEqual` e acrescentado o comentário sobre arredondamento por período (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:315-317`).

### Conferência da fixture

| Período | Atraso bruto | Saída antecipada bruta |
|---|---:|---:|
| 03:00–04:00 | 0 | 0 |
| 09:00–10:00 | 60 | 120 |
| 14:30–16:00 | 30 | 120 |
| 20:00–21:20 | 0 | 0 |

Ordem confirmada pela fixture (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:305-314`) e pela ordenação e atribuição do motor (`app/ponto/motor_calculo_v2.py:775,2812-2817,3500-3522`).

### Prova em Python puro

Reproduzidos o fator, o arredondamento e a soma mensal (`app/ponto/motor_calculo_v2.py:1359-1389,370-383`).

```text
trabalhado=290; previsto=480; teto=190.0; soma=330.0
fator=0.5757575757575758

atraso: brutos=[0, 60, 30, 0]
por_periodo=[0.0, 34.55, 17.27, 0.0]
soma=51.81999999999999
motor=0.8636666666666666
esperado=0.8636666666666666
igualdade=True

saida_antecipada: brutos=[0, 120, 120, 0]
por_periodo=[0.0, 69.09, 69.09, 0.0]
soma=138.18
motor=2.303
esperado=2.303
igualdade=True
```

### Mutante proposto

Remover o arredondamento após a aplicação do fator em cada período. O bloco abaixo passou em `git apply --check`. [nao verificado]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1384,9 +1384,9 @@
             fator = teto / soma
             for p in ps:
                 if p.minutos_atraso:
-                    p.minutos_atraso = round(float(p.minutos_atraso) * fator, 2)
+                    p.minutos_atraso = float(p.minutos_atraso) * fator
                 if p.minutos_saida_antecipada:
-                    p.minutos_saida_antecipada = round(float(p.minutos_saida_antecipada) * fator, 2)
+                    p.minutos_saida_antecipada = float(p.minutos_saida_antecipada) * fator
                 # o ALERTA acompanha o numero: texto que afirma mais do que o campo e a testemunha
                 # mentindo (LEI-AKITA 2). Com teto ZERO o dia perde os dois alertas.
                 if not teto:
```

Saída da execução isolada, em memória, dos trechos do motor e das assertivas alteradas (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:316-317`).

```text
motor r.horas_atraso: igualdade exata OK
motor r.horas_saida_antecipada: igualdade exata OK
mutante r.horas_atraso: 0.8636363636363636 != 0.8636666666666666
mutante r.horas_saida_antecipada: 2.303030303030303 != 2.303
```

Execução integrada do teste, mutante e suite Django pendente de certificação pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_intervalo_nucleo_motor_f2.py::test_c71_b1b_pontualidade_do_partido, testemunha=motor_calculo_v2.py:1384-1389, RED=prova_f5 (51.81999999999999), quem-mais-le=nenhum, juizes novos=0, padrao=juiz unico

## 19/12 01:42 · sessao 19c94a6acadd · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a prova e confirmar o resíduo de atraso do Partido | onde: app/ponto/tests/test_intervalo_nucleo_motor_f2.py:315

### Alterações

Todas as 13 comparações autorizadas passaram a usar `assertEqual` diretamente em horas.

| Arquivo e linha | Expectativa em horas |
|---|---|
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:245 | `i / 60` — 0 ou 1 |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:246 | `t / 60` — 5,5, 7, 8,333333333333334 ou 12 |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:247 | `n / 60` — 0 ou 4 |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:302 | `300 / 60 = 5` |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:314 | `290 / 60 = 4.833333333333333` |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:315 | `round(190 * 90 / 330, 2) / 60 = 0.8636666666666667` |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:316 | `round(190 * 240 / 330, 2) / 60 = 2.303` |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:359 | `900 / 60 = 15` |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:360 | `360 / 60 = 6` |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:390 | `357 / 60 = 5.95` ou `351 / 60 = 5.85` |
| app/ponto/tests/test_intervalo_nucleo_motor_f2.py:428 | `720 / 60 = 12` |
| app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:65 | `minutos / 60` na rubrica |
| app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:66 | `minutos / 60` na lavratura |

As duas últimas comparações cobrem as expectativas abaixo, conforme `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:63` e os casos das linhas 85, 94, 101 e 113.

| Rubrica | Contas |
|---|---|
| Trabalhadas | 360/60 = 6; 662/60 = 11,033333333333333; 450/60 = 7,5; 720/60 = 12 |
| Intrajornada | 0/60 = 0; 2/60 = 0,03333333333333333 |
| Noturnas | 0/60 = 0; 360/60 = 6 |
| HE 50% | 0/60 = 0; 90/60 = 1,5 |
| HE 100% | 0/60 = 0 |

### D2 — Achado no Partido

A Zona 5 atribui atraso e antecipada aos respectivos períodos (`app/ponto/motor_calculo_v2.py:3519-3522`). O teto aplica o fator `190 / 330` e arredonda cada período individualmente (`app/ponto/motor_calculo_v2.py:1384-1389`).

| Minutos brutos | Arredondamento após o fator | Arredondamento antes e após o fator |
|---|---:|---:|
| 60 | 34,55 | 34,55 |
| 30 | 17,27 | 17,27 |
| 120 | 69,09 | 69,09 |

O arredondamento prévio dos minutos inteiros produz o mesmo resultado por período. A soma mensal apresenta um resíduo binário (`app/ponto/motor_calculo_v2.py:371`).

- Atraso entregue — `(34.55 + 17.27) / 60 = 0.8636666666666666`.
- Atraso exigido por D2 — `round(190 * 90 / 330, 2) / 60 = 0.8636666666666667`.

**Espero vermelho na linha 315**, compatível com os `51.81999999999999` observados em `x_1_falhas.txt`. Confirmação na suíte [nao verificado]. A expectativa permanece exatamente como autorizada em D2.

### D4 — Asserções posteriores às falhas

| Asserção | Previsão fundamentada |
|---|---|
| Noturno nas duas datas, motor:247 | Igual a `0 / 60`, conforme a propriedade em `app/ponto/motor_calculo_v2.py:344`. |
| Rubricas lavradas, motor:252 | Igualdade esperada. Trabalhadas = `500 / 60`, intra = `60 / 60`, demais campos zero. A lavratura usa a divisão direta em `app/ponto/services/dia_pago.py:193-210`. |
| Cadastro × realidade, motor:267 | Verdadeiro esperado nas duas datas. Ambas as pontas distam 280 minutos dos marcos. O registro é acrescentado em `app/ponto/motor_calculo_v2.py:1846-1856` e publicado na linha 3192. |
| Saída antecipada do Partido, motor:316 | Igualdade esperada quando alcançada. `(69.09 + 69.09) / 60 = 2.303`, conforme `app/ponto/motor_calculo_v2.py:383,1389`. |
| Retrato inicial, oráculo:143 | Igualdade esperada. As duas fixtures são idênticas em `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:172-173`. |
| Valores, `nao_decide` e classe, oráculo:148-150 | Igualdade esperada. A classe conservada utiliza a geometria legada em `app/ponto/calculador/alimentacao.py:615-626`, mantendo o carimbo na linha 702. |
| Detalhes, oráculo:151 | Igualdade esperada após retirar `classes_intervalo`. O acréscimo de respostas R1/R2 depende das condições em `app/ponto/calculador/alimentacao.py:705-718`. |
| Lavratura, oráculo:152 | Igualdade esperada, pois os mesmos valores alimentam o mesmo escritor em `app/ponto/services/dia_pago.py:354-362`. |
| Retrato após releitura, oráculo:157 | Igualdade esperada. A classe conservada e a referência sem decisão seguem a mesma valoração em `app/ponto/calculador/periodo.py:352-365,765-790`. |

Nenhum vermelho adicional previsto nas asserções posteriores [nao verificado].

### RED-CERTO

- D1 — restaurar `horas_trabalhadas * 60 == t` na linha 246 reproduz as quatro falhas de 500 minutos registradas em `x_1_falhas.txt`.
- D2 — o mutante que elimina o `round(..., 2)` do fator em `app/ponto/motor_calculo_v2.py:1387,1389` deve violar as expectativas arredondadas. A certificação está pendente [nao verificado].

### Entrega

Somente os dois arquivos autorizados foram alterados. AST válida, `git diff --check` limpo e zero comparações restantes com `* 60` nesses arquivos.

Suite Django e mutantes [nao verificado]. Certificação reservada ao Code e ao verificador. [nao verificado]

## 19/12 01:29 · sessao 74ad56d53fa9 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 0 | proximo: Code rodar test_ruff_zero e conferir diff | onde: app/core/tests/test_contract_esmeril.py:22

### Alterações

- `app/api/views.py:3` e `:1922` (BASE) — removidos os dois imports mortos. A busca no arquivo inteiro e nos testes confirmou ausência de referências dependentes. O import necessário ao histórico permanece em `app/api/views.py:1994`.
- `app/ponto/tests/test_envio_justificativa_unico.py:443` e `:447` — vinculadas as variáveis do laço por argumentos padrão.

### Prova da intercalação

- Cada porta cria sua própria lista `intercalou`, cuja condição impede uma segunda intercalação (`:433`, `:441`, `:445`).
- A execução isolada do callback confirmou uma chamada e um update por porta, mesmo com duas leituras-alvo (`:443`–`:449`).
- A comparação integral das ASTs confirmou a preservação das asserções, dos dados e da ordem do teste (`:451`–`:458`). [nao verificado]

### RED e mutante

Nenhum juiz novo. O RED existente é `app/core/tests/test_contract_esmeril.py:22`.

O mutante recoloca os dois imports e remove os argumentos padrão acrescentados. Deve restaurar as duas acusações F401 e as seis B023 do anexo [nao verificado].

Ruff indisponível no ambiente. Resultado final do esmeril [nao verificado].

O `git diff --check` passou. O diff contém exclusivamente os dois arquivos autorizados. [nao verificado]

## 19/12 01:17 · sessao 2f2b5c4cea08 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir REDs, mutantes, suite e DIFF na sombra | onde: app/ponto/juiz_batida.py:943

## 1. Entrega f5

Base conferida pelo Git como `4fb871ad3927357bac597cc821fef95ed27984bc`.

As duas respostas do aval foram implementadas na cópia.

| Arquivo | Alteração |
|---|---|
| `app/ponto/juiz_batida.py:262` | Distribuição escalar da duração, privilegiando base HE e diurno, com desconto residual. |
| `app/ponto/juiz_batida.py:943` | Recomposição financeira das parcelas fechadas, incluindo aquelas anteriormente pagas, com guarda de composição insegura. |
| `app/ponto/motor_calculo_v2.py:2129` | Consumo da decisão recomposta pelo escritor existente. |
| `app/ponto/motor_calculo_v2.py:2963` | Transporte e aplicação das contribuições creditadas. |
| `app/ponto/calculador/alimentacao.py:604` | Consumo da composição pelo oráculo, incluindo a régua noturna. |
| `app/ponto/calculador/periodo.py:627` | Preservação da composição definitiva na releitura. |
| `app/ponto/management/commands/diff_calculador.py:57` | Publicação raspada das projeções R1/R2 e pendências administrativas por dono, mediante `--intervalos-f5`. |
| `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:57` | 17 testes novos, com relógio congelado. |
| `app/ponto/tests/test_intervalo_nucleo_f2.py:198` e `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:269` | Expectativas atualizadas conforme as duas respostas do aval. |

**Conferência estática:** AST dos oito arquivos Python aprovado. `git diff --check` sem ocorrências.

Execução Django, motivo efetivo dos REDs, morte dos mutantes e identidade financeira integral [nao verificado].

## 2. Origem e mapa

LEI-AKITA: origem=ponto/juiz_batida.py::periodos_do_dia, testemunha=vínculo e DNA do dia, pares fechados julgados e janela vigente, RED=test_intervalo_duas_lacunas_f5.py, quem-mais-le=censo financeiro abaixo, juizes novos=0, padrao=juiz unico.

| Decisão | Base f4 | Candidata f5 |
|---|---|---|
| Duração escalar mista | Conservação em `juiz_batida.py:262` | Distribuição em `juiz_batida.py:262` |
| Crédito da jornada aberta | `motor_calculo_v2.py:2909` | `juiz_batida.py:943` |
| Desconto e déficit | `motor_calculo_v2.py:2093` | Consumidor comum em `motor_calculo_v2.py:2129` |
| Noturno creditado | Descartado em `motor_calculo_v2.py:2910-2929` | Escritor em `motor_calculo_v2.py:1121` |
| HE da parte fechada | Contribuição incompleta | Aplicação da régua existente em `motor_calculo_v2.py:3295` |
| Oráculo | Geometria do período aberto sem contribuição integral | `calculador/alimentacao.py:604` |

Os dois julgamentos financeiros migrados permanecem no juiz declarado. A distribuição escalar conserva os segmentos vazios. (`app/core/juizes.py:1220`; `app/ponto/juiz_batida.py:255-273,943-1089`)

O excedente do 12x36 utiliza a aritmética anterior, extraída para permitir a aplicação à composição fechada. Essa alteração constitui o transporte necessário da resposta R1. (`app/ponto/motor_calculo_v2.py:3023-3031,3295`)

### Quem mais lê

- Pareamento e geometria factual — `app/ponto/turnos.py:592-605,690-752,1645`.
- Chamados e Cadastro × Realidade — `app/chamados/juizes.py:1107`, `app/escala/services/cadastro_realidade.py:301`.
- DiaPago e fechamento — `app/ponto/services/dia_pago.py:198-210,344-365`, `app/ponto/services/fechamento.py:1517-1542`.
- Exportador — `app/folha/export.py:461-462,1330`.
- Espelho, aplicativo, PDF e cartão — `app/ponto/services/espelho.py:839-858`, `app/api/views.py:1480-1508`, `app/relatorios/pdf_espelho.py:538-550`, `app/relatorios/cartao_pela_celula.py:347-371`.

Conferência integral do comportamento dos consumidores [nao verificado].

## 3. REDs e guardas

Arquivo `app/ponto/tests/test_intervalo_duas_lacunas_f5.py`.

| Caso | Linha | Resposta esperada |
|---|---:|---|
| Nominal da parte fechada | 57 | T360, B360, I0 |
| Parte anteriormente paga | 62 | T360, crédito adicional zero |
| Déficit recomposto | 69 | T460, I40 uma vez |
| Entrada isolada | 75 | T0, uma abertura |
| Crédito noturno e oráculo | 81 | T360, N180, identidade financeira |
| col749 e lista admin | 105 | T351, crédito adicional zero, conflito |
| Diurno primeiro | 126 | T660, N420 |
| Base primeiro | 129 | T720, B660, C60 |
| Diurno insuficiente | 144 | T390, N390 |
| Todo noturno | 151 | T360, N360 |
| Base insuficiente | 158 | T240, B0, C240 |

Os demais testes exercitam pausa localizada, gozo batido, turno curto, ausência de autoridade, ausência de vínculo, véspera e régua CLT/CCT. (`app/ponto/tests/test_intervalo_duas_lacunas_f5.py:168-246`)

Os sete casos c71 foram preservados em `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:292,305,318,326,333,344,362`.

Os REDs principais precederam a implementação. Os reforços adversariais e de identidade foram completados durante a conferência. A mordida efetiva da bateria está [nao verificado].

**Ponto específico de conferência do Code:** a expectativa histórica do gêmeo noturno em `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:183` merece confronto com a recomposição agora autorizada. Seu resultado na candidata está [nao verificado].

## 4. Mutantes independentes f5

Cada um dos 17 blocos passou individualmente por `git apply --check` sobre a árvore candidata. A falha financeira indicada é a esperada pela regra. A execução permanece [nao verificado]. [nao verificado]

### M01 — Perder o desconto nominal da parte fechada

`test_r1_nominal_parte_fechada` e `test_r1_recompoe_par_anteriormente_pago`, linhas 57 e 62. T360 deve cair para o valor anterior T420.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -824,6 +824,8 @@
     devido = _devido_intervalo(te, bruto_cad, nominal, len(julgadas))
     for pausa in julgadas:
         pecas = (pausa['janela'],) if pausa['estado'] == 'B1' else pausa['gozo']
+        if contexto.get('evidencia_composicao') is not None and pausa['estado'] == 'B1':
+            pecas = ()
         motivo = _valorar_pausa(pausa, pecas, devido, len(julgadas), contexto)
         if motivo:
             return _conservar_intervalo(motivo, julgadas)
```

### M02 — Descartar o déficit recomposto

`test_r1_deficit_recomposto`, linha 69. I40 vira I0.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2157,7 +2157,7 @@
                 return 0.0, 0.0, ()
             creditadas = [p['decisao'] for p in decisao['parcelas'] if p['creditada']]
             valoracao = dict(desconto=sum(p['desconto'] for p in creditadas),
-                             deficit=sum(p['deficit'] for p in creditadas))
+                             deficit=0.0)
         periodo.intra_descontada = float(valoracao['desconto'])
         periodo.minutos_intrajornada_indenizada = valoracao['deficit']
         if valoracao['deficit'] > 0:
```

### M03 — Descartar o noturno creditado

`test_r1_credito_noturno_e_oraculo`, linha 81. N180 vira N0.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1130,7 +1130,7 @@
         decisao = getattr(periodo, 'decisao_intervalo', None)
         valoracao = decisao.get('valoracao', decisao) if decisao is not None else None
         if decisao is not None and decisao.get('composicao_aberta'):
-            not_rel = sum(p['decisao']['noturno_liquido'] for p in decisao['parcelas'] if p['creditada'])
+            not_rel = 0.0
             not_leg = not_rel * self.fator_hora_noturna
         elif valoracao is not None and 'noturno_liquido' in valoracao:
             not_rel = valoracao['noturno_liquido']
```

### M04 — Presumir saída

`test_r1_uma_entrada`, linha 75. Deve falhar T0.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2949,6 +2949,8 @@
                     for _t in _do_dia_a:
                         _f = _fim_fechado(_t) if _t.saida is None else None
                         if _f is None:
+                            _pares_a.append((_t.entrada.timestamp,
+                                             _t.entrada.timestamp + datetime.timedelta(hours=7), ()))
                             continue
                         _pares_a.append((_t.entrada.timestamp, _f.timestamp,
                                          tuple((_i, _z) for _i, _z in intervalos_do_turno(_t)
```

### M05 — Creditar novamente o par conflitante

`test_r1_par_pago_col749_e_admin`, linha 105. T351 e crédito adicional zero devem falhar.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2945,6 +2945,7 @@
                     else:
                         self._dia_aberto_pausa_no_par_pago += 1
                         _conflito = True
+                        _pares_a.append((_za.timestamp, _ult_a.timestamp, ()))
                 else:
                     for _t in _do_dia_a:
                         _f = _fim_fechado(_t) if _t.saida is None else None
```

### M06 — Ocultar a composição insegura

`test_r1_par_pago_col749_e_admin`, linha 105. Deve falhar a presença de `pendencias_credito`. T351 é o controle financeiro de conservação.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -1071,7 +1071,7 @@
             decisao['regua_noturna'] = (contexto_intervalo['prorrogacao_pos5h'],
                                        contexto_intervalo['hora_reduzida_afastada'])
         if decisao['conservar_main'] and decisao['classe'] != 'JORNADA_ABERTA_SEM_PAR_FECHADO':
-            decisao['pendencia_credito'] = True
+            decisao['pendencia_credito'] = False
             decisao['parcelas_referencia'] = tuple(contexto_intervalo['parcelas_fechadas'])
         return {'decisao_intervalo': decisao}
     if com_intervalo and contexto_intervalo is not None and 'valoracao_main' in contexto_intervalo:
```

### M07 — Descontar primeiro da cauda

`test_r2_base_primeiro`, linha 129. B660/C60 viram B720/C0.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -267,7 +267,7 @@
     if nominal > bruto:
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
-    pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
+    pausa.update(desconto=float(nominal), desconto_base=max(0.0, nominal - (bruto - base)),
                  desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
     return None
 
```

### M08 — Descontar primeiro do noturno

`test_r2_diurno_primeiro`, linha 126. N420 vira N360.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -268,7 +268,7 @@
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
     pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
-                 desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
+                 desconto_noturno=min(nominal, n_bruto))
     return None
 
 
```

### M09 — Perder o residual noturno

`test_r2_diurno_insuficiente`, linha 144. T390/N390 devem falhar pela perda do residual.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -268,7 +268,7 @@
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
     pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
-                 desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
+                 desconto_noturno=float(nominal) if n_bruto == bruto else 0.0)
     return None
 
 
```

### M10 — Perder a saturação da base

`test_r2_base_insuficiente`, linha 158. B0/C240 viram B20/C220.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -267,7 +267,7 @@
     if nominal > bruto:
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
-    pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
+    pausa.update(desconto=float(nominal), desconto_base=nominal if base >= nominal else 0.0,
                  desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
     return None
 
```

### M11 — Perder abatimento inteiramente noturno

`test_r2_todo_noturno`, linha 151. T360/N360 devem falhar.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -268,7 +268,7 @@
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
     pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
-                 desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
+                 desconto_noturno=0.0 if n_bruto == bruto else max(0.0, nominal - (bruto - n_bruto)))
     return None
 
 
```

### M12 — Fabricar segmento para duração

`test_r2_todo_noturno` e `test_r2_diurno_insuficiente`, linhas 151 e 144. Deve falhar a asserção de segmentos vazios. T/N constituem os controles financeiros.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -269,6 +269,8 @@
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
     pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
                  desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
+    inicio = _medidas_intervalo(contexto)[0]
+    pausa['segmentos'] = ((inicio, inicio + datetime.timedelta(minutes=nominal)),)
     return None
 
 
```

### M13 — Aplicar duração escalar a pausa real ou fixa

`test_r2_pausa_batida_e_localizada`, linha 168. Pausa fixa N360, pausa batida T662/I2/N182.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -286,6 +286,9 @@
     from ponto.motor_calculo_v2 import MotorBase, minutos_noturnos_dos_intervalos
 
     e, s, s_he, bruto, base, _ = _medidas_intervalo(contexto)
+    pausa.update(segmentos=(), deficit=0.0, desconto=0.0, desconto_base=0.0, desconto_noturno=0.0)
+    _valorar_duracao_b1(pausa, contexto)
+    return None
     recorte = MotorBase._intervalos_na_janela(e, s, pecas)
     recorte_base = MotorBase._intervalos_na_janela(e, s_he, recorte)
     desconto = MotorBase._intra_real(recorte)
```

### M14 — Descontar duração até quatro horas

`test_r2_turno_curto`, linha 178. T240 vira T180.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -261,7 +261,7 @@
 
 def _valorar_duracao_b1(pausa, contexto):
     _, _, _, bruto, base, n_bruto = _medidas_intervalo(contexto)
-    if bruto <= 240:
+    if bruto <= 0:
         return None
     nominal = pausa['nominal']
     if nominal > bruto:
```

### M15 — Herdar resposta da véspera

`test_r2_vespera`. O contexto da folga recebe indevidamente desconto de 60 minutos da véspera.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -351,8 +351,8 @@
         return _conservar_intervalo('CONTEXTO_INTERVALO_INCOMPLETO')
     if vinculo is None:
         return _conservar_intervalo('SEM_VINCULO')
-    if (contexto['dia'], contexto['colaborador_id'], contexto['vinculo_id']) != (
-            celula.data, celula.colaborador_id, vinculo.pk):
+    if (contexto['colaborador_id'], contexto['vinculo_id']) != (
+            celula.colaborador_id, vinculo.pk):
         return _conservar_intervalo('CONTEXTO_DE_OUTRA_JORNADA')
     if contexto['jornada_aberta'] is True:
         return _conservar_intervalo('CREDITO_FATIA_4')
```

### M16 — Aplicar cadastro sem autoridade do dia

`test_r2_sem_autoridade`. Os valores conservados T720/I60 passam indevidamente a T660/I0.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -839,7 +839,8 @@
     dia = contexto.get('dia')
     vinculo = contexto.get('vinculo')
     if dia is None:
-        return _conservar_intervalo('SEM_DIA_JULGADO')
+        dia = contexto['dia_pago']
+        contexto = dict(contexto, dia=dia)
     if dia != contexto['dia_pago']:
         return _conservar_intervalo('CONTEXTO_DE_OUTRA_JORNADA')
     if contexto['saida'] is None or contexto.get('jornada_aberta'):
```

### M17 — Oráculo descarta a composição

`test_r1_credito_noturno_e_oraculo`, linha 81. T360/I0/N180 e identidade das rubricas devem falhar.

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -601,8 +601,7 @@
         intervalos = tuple(_intervalos_dia.get(k, ()))
         periodos_intervalo = _periodos_intervalo.get(k, ())
         decisao = None
-        composicao = next((p.decisao_intervalo for p in periodos_intervalo
-                           if p.decisao_intervalo.get('composicao_aberta')), None)
+        composicao = None
         if composicao is not None:
             decisao = composicao
             e, s, s_he = (decisao[k] for k in ('efetivo_entrada', 'efetivo_saida', 'saida_base_he'))
```

## 5. Reancoragem da f4

Os 15 mutantes M28–M42 foram reancorados e passaram individualmente por `git apply --check`. Também foram reconferidos os mutantes x₇ M18 e M21.

[Blocos diff reancorados da f4](/tmp/tmp.R2mCgdw5dX/mutantes_f4.md).

| Mutante | Sítio atual |
|---|---|
| M28 | `app/ponto/calculador/alimentacao.py:107` |
| M29 | `app/ponto/calculador/alimentacao.py:37` |
| M30 | `app/ponto/calculador/alimentacao.py:157` |
| M31 | `app/ponto/calculador/alimentacao.py:181` |
| M32 | `app/ponto/calculador/periodo.py:354` |
| M33 | `app/ponto/calculador/regras.py:869` |
| M34 | `app/ponto/calculador/alimentacao.py:625` |
| M35 | `app/ponto/calculador/regras.py:92` |
| M36 | `app/ponto/calculador/alimentacao.py:627` |
| M37 | `app/ponto/calculador/periodo.py:774` |
| M38 | `app/ponto/calculador/periodo.py:779` |
| M39 | `app/ponto/calculador/periodo.py:802` |
| M40 | `app/ponto/calculador/alimentacao.py:701` |
| M41 | `app/ponto/calculador/regras.py:868` |
| M42 | `app/ponto/calculador/alimentacao.py:694` |

O antigo M10 de x₇ perde sua função pela decisão R2. O antigo M14 de x₇ passa a ter como sucessor o M06 de f5, que exercita a publicação da composição efetivamente insegura. (`app/ponto/juiz_batida.py:262-273,1073-1075`)

A aplicabilidade dos demais mutantes históricos de x₇ está [nao verificado].

## 6. DIFF e listas

Referência da sonda fornecida, transcrita em x₈, seção 5.1.

| Competência | R1 expostos | R1 comparáveis | R1 pendentes | R2 expostos |
|---|---:|---:|---:|---:|
| 10 | 86 | 76 | 10 | 971 |
| 11 | 103 | 92 | 11 | 1.026 |
| 12 | 176 | 170 | 6 | 856 |
| **Total** | **365** | **338** | **27** | **2.853** |

A candidata publica `ADMIN_INTERVALO` e `PROJECAO_INTERVALO`, contendo competência, empresa, colNN, dia, resposta, dono e rubricas. (`app/ponto/management/commands/diff_calculador.py:515-531`)

As 27 ocorrências individuais, a confirmação da cobertura de 338 dias e a lista de alterações efetivas para a Pauta DP estão [nao verificado].

Os dados fornecidos indicam zero exposição em competências entregues ou guardadas. A prova de identidade dos gravados na sombra permanece [nao verificado]. (`x_5_custo_e_escopo.md`, seção 4)

## 7. Saldo para certificação

- Sintaxe AST dos oito arquivos e aplicabilidade individual dos 34 mutantes conferidas.
- Suíte, sete casos c71, motivo dos REDs e morte dos mutantes [nao verificado]. [nao verificado]
- DIFF segregado das competências 10, 11 e 12, listas completas, exportada intocada por prova de hash e identidade financeira integral [nao verificado].
- Inteira e opus final com APROVA-DIFF [nao verificado].

A candidata está entregue na cópia para o rito RED-CERTO do Code.

## 19/12 01:17 · sessao 84ebbf3bb358 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/escala/services/cadastro_realidade.py:675

## 1. Diff por função

- `_folgas_retidas_publicadas` carrega todos os pares colaborador/data em lote. O vínculo do dia decide o defeito mensal, o EC e o posto. Na ausência de vínculo, conserva a A11 com os dois identificadores vazios. `app/escala/services/cadastro_realidade.py:675-693`
- `destinos_vigentes` aplica o EC e o posto resolvidos pelo mesmo carregador às ofertas vigentes do Plano de Folgas. `app/folha/portas_retencao.py:306-317`

LEI-AKITA satisfeita por composição com o juiz existente `vinculo_do_dia`. Juízes novos = 0. `app/escala/alimentacao.py:346-370`

## 2. Selos e motivos esperados do RED

Os casos de troca utilizam `julgar_vinculo` e `executar_vinculo`, incluindo a conferência da nova geradora da célula. `app/folha/tests/test_dono_cadastral_do_dia.py:614-632`

| Caso | Teste em `test_dono_cadastral_do_dia.py` | Motivo esperado do RED na base | [nao verificado]
|---|---|---|
| 1 | `test_a11_da_foto_segue_novo_vinculo_ainda_sem_folga` :634 | A folga cadastrada em A elimina indevidamente a A11 de B. |
| 2 | `test_a11_da_foto_sai_quando_novo_vinculo_tem_folga` :660 | A ausência de folga em A conserva indevidamente a A11. |
| 3 | `test_a11_da_foto_sem_vinculo_conserva_aviso_sem_endereco` :679 | A lista conserva o EC apagado e oferece seu endereço. |
| 4 | `test_gaveta_abre_plano_do_novo_vinculo_do_dia` :712 | O botão conserva EC e posto de A. |
| 6 | `test_leitores_carregam_todos_os_dias_em_lote_com_custo_constante` :737 | Na lista, o carregador recebe pares vazios. Na gaveta, falta a chamada ao carregador. |

O caso 4 utiliza a fixture da lâmpada indefinida após a troca real. O caso 3 também injeta uma oferta do C19 para exercitar a composição do endereço quando inexiste vínculo. `app/folha/tests/test_dono_cadastral_do_dia.py:700-730`

Os controles existentes foram preservados, inclusive as asserções de `self.antigo`. `app/folha/tests/test_dono_cadastral_do_dia.py:457-498`, `app/folha/tests/test_bo_deise_destrava.py:145-195`

RED, morte dos mutantes e controles verdes em execução [nao verificado].

## 3. Mutantes

Os três patches abaixo passaram individualmente em `git apply --check` contra a cópia construída. A morte de cada mutante em execução [nao verificado].

### D1 — Reintroduzir a autoridade do EC publicado [nao verificado]

Testes que devem cair nos casos 1 e 2. `app/folha/tests/test_dono_cadastral_do_dia.py:634,660`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -647,6 +647,7 @@
 
     from colaboradores.models import Empresa
     from escala.alimentacao import vinculos_dos_dias
+    from escala.models import EscalaColaborador
     from folha.export import competencia_entregue
     from folha.models import RetratoFolha
     from folha.portas_retencao import avisos_cadastrais_da_linha
@@ -675,10 +676,12 @@
     # A foto testemunha o aviso; o vínculo que responde hoje por cada dia
     # decide o defeito mensal e o endereço cadastral.
     vinculos = vinculos_dos_dias(por_dia)
+    publicados = EscalaColaborador.objects.select_related('tipo_escala').in_bulk( [nao verificado]
+        {aviso['ec_do_dia'] for aviso in por_dia.values() if aviso.get('ec_do_dia')})
     defeitos = {}
     out = {}
     for (cid, dia), aviso in sorted(por_dia.items()):
-        ec = vinculos.get((cid, dia))
+        ec = publicados.get(aviso.get('ec_do_dia'), vinculos.get((cid, dia))) [nao verificado]
         if ec is not None:
             chave = (ec.pk, dia.year, dia.month)
             if chave not in defeitos:
```

### D2 — Recuperar o endereço apagado da fotografia

Teste que deve cair no caso 3, pela asserção dos identificadores e da URL vazios. `app/folha/tests/test_dono_cadastral_do_dia.py:679-697`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -687,8 +687,8 @@
                 continue
         out.setdefault(cid, []).append({
             'codigo': 'A11', 'data': dia.isoformat(), 'dono_do_dia': aviso['dono'],
-            'ec_do_dia': ec.pk if ec else None,
-            'posto_do_dia': ec.posto_id if ec else None,
+            'ec_do_dia': ec.pk if ec else aviso.get('ec_do_dia'),
+            'posto_do_dia': ec.posto_id if ec else aviso.get('posto_do_dia'),
             'detalhe': aviso['texto'],
         })
     return out
```

### D3 — Reaplicar à oferta vigente o endereço gravado

Testes que devem cair nos casos 3, 4 e 6. `app/folha/tests/test_dono_cadastral_do_dia.py:679,712,737`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -282,7 +282,6 @@
     """Lê os endereços de HE lavrados e consulta o C19 para os demais verbos."""
     from datetime import date
     from chamados.services.tarefa_do_dia import carga_da_tarefa, destinos_das_datas, porta_da_tarefa
-    from escala.alimentacao import vinculos_dos_dias
 
     gravados = {}
     for registro in linha.get('tarefas_retencao') or ():
@@ -303,17 +302,14 @@
                for campo in ('motivos_por_dia', 'tarefas_retencao') for r in linha.get(campo) or () if r.get('data')}
     resultados = destinos_das_datas(colab, portas, datas, turnos_por_data=turnos, agora=agora, usuario=usuario,
                                     pode_abrir=pode_abrir, retidos=retidos)
-    # O endereço da oferta vigente segue o vínculo que responde pelo dia.
-    vinculos = vinculos_dos_dias(
-        (colab.pk, dia) for dia, (destinos, _, _) in resultados.items()
-        if any(d['tela'] == 'plano_folgas' for d in destinos))
+    # O Plano de Folgas que o C19 oferece conserva o endereço histórico da lavra.
+    planos = {r['data']: d['consulta'] for r in linha.get('tarefas_retencao') or ()
+              for d in r.get('enderecos') or () if d['tela'] == 'plano_folgas'}
     for dia, (destinos, _, _) in resultados.items():
-        ec = vinculos.get((colab.pk, dia))
-        if ec is None:
-            continue
         for destino in destinos:
-            if destino['tela'] == 'plano_folgas':
-                destino['consulta'].update(ec=ec.pk, posto=ec.posto_id)
+            if destino['tela'] == 'plano_folgas' and dia.isoformat() in planos:
+                consulta = planos[dia.isoformat()]
+                destino['consulta'].update({k: consulta[k] for k in ('ec', 'posto') if k in consulta})
     return {**gravados, **{dia.isoformat(): resultado for dia, resultado in resultados.items()}}
 
 
```

## 4. Quem mais lê

| Consumidor | Efeito |
|---|---|
| Lista admin | Recebe a A11 e seu endereço cadastral vigente. `app/escala/services/cadastro_realidade.py:1107,1190` |
| PDF da lista | Recebe as mesmas assinaturas e URLs da lista. `app/escala/views.py:747-766`, `app/escala/services/cadastro_realidade.py:1453-1454` |
| `dias_na_lista` e vigia | Recebem as datas classificadas pela lista. `app/escala/services/cadastro_realidade.py:1372-1393`, `app/chamados/services/vigia_fio.py:197` |
| Gaveta e resumo | Consomem destinos e estados da oferta vigente. `app/folha/retrato_folha.py:1103-1137`, `app/colaboradores/views.py:1088-1092` |

## 5. Censo residual

A busca por `ec_do_dia` em `app/folha` e `app/escala` encontrou estes outros usos da identidade gravada em lavras distintas, registrados para avaliação posterior.

- C10 transporta o EC da lavra de fase e o utiliza na URL de folga. `app/escala/services/cadastro_realidade.py:482-487,1180-1183`
- O propositor utiliza o EC gravado no censo de fase para identificar pares colaborador/vínculo invertidos. `app/escala/services/propositor.py:492`
- A supressão da A11 agregada compara a identidade da medição com a datada. `app/escala/services/cadastro_realidade.py:1225-1232`

A formatação histórica dos endereços do acervo também permanece disponível. `app/folha/retrato_folha.py:1079-1083,1141-1143`

## 6. Conferência da entrega

- AST válido nos três arquivos autorizados.
- Comparação AST confirmou que as únicas funções de produção alteradas são os dois leitores designados e que todas as funções de teste preexistentes foram preservadas. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Cinco testes novos, com relógio congelado pela classe. `app/folha/tests/test_dono_cadastral_do_dia.py:52,634-803`

A certificação do RED-CERTO, dos mutantes e da suite cabe ao Code e ao opus verificador. Resultado de execução e efeito em produção [nao verificado]. [nao verificado]

## 19/12 01:08 · sessao 0909d12fd46b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar RED e mutante, Opus verificar diff | onde: app/core/tests/test_medida_turno_do_par.py:131

## Diff por arquivo

| Arquivo | Alterações | Diff |
|---|---|---:|
| `app/ponto/tests/test_e4b_c5_sem_banco.py:118` | Testemunhas carregadas da fonte real, preservando batidas, filtros temporais e `Exists` correlacionado. | +36 −6 |
| `app/ponto/tests/test_os6_lastro_sem_banco.py:101` | Reutilização dos dublês corrigidos, preservando a batida PK 17 e isolando o leitor de célula. | +11 −8 |
| `app/core/tests/test_medida_turno_do_par.py:131` | Derivações 49 → 47. B1 46 → 44. | +2 −2 |

A comparação por AST confirmou os mesmos métodos de teste e as mesmas 373 asserções. O diff contém exclusivamente os três arquivos autorizados. [nao verificado]

## Medida da catraca

Medida pela função real `app/core/medida_turno_do_par.py:447`.

| Indicador | Antes de F7 (`b5fbbeb1e`) | Base recebida | Após a cura |
|---|---:|---:|---:|
| Pareadores | 9 | 9 | 9 |
| Derivações de dia | 49 | 47 | 47 |
| A1 | 6 | 6 | 6 |
| A2 | 15 | 15 | 15 |
| B1 | 46 | 44 | 44 |
| B2 | 167 | 165 | 165 |

As duas derivações retiradas por F7 foram:

- `_dia_do_contexto_fraco` — hunk `@@ -138,42 +137,41 @@` de x_2. O carimbo passa pelo juiz do turno. `app/chamados/juizes.py:174`.
- `_plantio_na_hora_do_slot` — hunk `@@ -276,15 +265,21 @@` de x_2. A âncora passa a ser o dia declarado. `app/chamados/juizes.py:269`.

Zero identidades novas ou renomeadas nessa baixa. A composição medida contém 54 funções. Os registros de identidades, ocorrências e classificação já correspondiam à medida. `app/core/tests/test_medida_turno_do_par.py:133`, `:191`, `:249`, `:306`.

## Ensaios locais

**172 testes passaram**, em Python sem Django, com bytecode desabilitado. [nao verificado]

- 43 testes da catraca. `app/core/tests/test_medida_turno_do_par.py:473`.
- 65 testes dos dois módulos corrigidos e do selo consumidor. `app/ponto/tests/test_e4b_c5_sem_banco.py:153`, `app/ponto/tests/test_os6_lastro_sem_banco.py:23`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`.
- 64 testes adicionais identificados na varredura abaixo. [nao verificado]

O RED fornecido em x_1 foi reproduzido retirando `batidas_apuraveis` dos dublês em memória. Três testes representativos voltaram a produzir o `ImportError`. Restaurar o registro 49 também reproduziu a falha `47 not greater than or equal to 49`. `app/ponto/management/commands/supra_juiz.py:73`, `app/core/tests/test_medida_turno_do_par.py:485`.

## Demais testes encontrados [nao verificado]

Todos estes já dispunham da autoridade necessária. Os 64 ensaios adicionais passaram.

- `app/ponto/tests/test_dia_batida_leitores_c10.py:251`.
- `app/api/tests/test_dia_batida_c1.py:121`.
- `app/ponto/tests/test_dedup_retratada_c1.py:130`.
- `app/ponto/tests/test_dedup_retratada_c2.py:73`.
- `app/ponto/tests/test_dedup_retratada_c3.py:64`.
- `app/ponto/tests/test_dedup_retratada_c4.py:42`.
- `app/ponto/tests/test_dia_batida_leitores_c4.py:65`.
- `app/chamados/tests/test_cef_c2_sem_banco.py:65`.

## Mutante de produção

Consulta crua nos dois pontos de leitura do `supra_juiz`. Patch conferido com `git apply --check` e exercitado exclusivamente em memória.

```diff
diff --git a/app/ponto/management/commands/supra_juiz.py b/app/ponto/management/commands/supra_juiz.py
--- a/app/ponto/management/commands/supra_juiz.py
+++ b/app/ponto/management/commands/supra_juiz.py
@@ -67,10 +67,11 @@
     def handle(self, *args, **o):
         from django.db.models import Exists, OuterRef
         from colaboradores.models import Colaborador
+        from ponto.models import Batida
         from chamados.models import ChamadoColaborador
         from chamados.juizes import dia_do_fato, fio_vivo
         from escala.services.leitor_celula import grade_da_celula
-        from ponto.turnos import ausencia_cobre, batidas_apuraveis, dia_das_batidas, janela_com_pad
+        from ponto.turnos import ausencia_cobre, dia_das_batidas, janela_com_pad
         from ponto.supra_juiz import COBRANCA_ORFA_REGENERACAO as motivo_cobranca_orfa
         from ponto.supra_juiz import classificar_dia
         from django.utils import timezone as _tz
@@ -104,7 +105,7 @@
         fim_pad = _tz.make_aware(dt.datetime.combine(pad_fim + dt.timedelta(days=1), dt.time.min))
         # A janela do mapa anterior exigia ao menos uma marca física no pad.
         # Conserva esse universo antes de pedir o mapa histórico completo.
-        marcas_na_janela = batidas_apuraveis(None).filter(
+        marcas_na_janela = Batida.objects.filter(
             colaborador_id=OuterRef('pk'), timestamp__gte=inicio_pad, timestamp__lt=fim_pad)
         for c in Colaborador.objects.filter(empresa_id=o['empresa'], situacao='ativo').filter(Exists(marcas_na_janela)):
             dias_por_batida = dia_das_batidas(c, None, None)
@@ -124,7 +125,7 @@
             g = grade_da_celula(c, ini, fim)
             # adesao = 1a batida do colab no sistema (fato, nao cadastro):
             # antes disso o furo e gate por construcao (cutover/admissao).
-            _p = batidas_apuraveis(c).order_by('timestamp', 'pk').first()
+            _p = Batida.objects.filter(colaborador=c).order_by('timestamp', 'pk').first()
             adesao = dias_por_batida.get(_p.pk) if _p else None
             # T6.1: o leitor nao tem regua-uniao do periodo; os marcos sao do
             # DIA (dna da celula). Passar a uniao aqui era o que fabricava
```

**Morte do mutante [nao verificado].** Os 13 ensaios sem banco exercitados sobreviveram. O teste candidato é `test_RED_R4_supra_primeira_retratada`, que exige o piso da primeira batida viva. `app/ponto/tests/test_pisos_adesao_f5.py:155`. Sua execução depende de Django e banco.

**LEI-AKITA** — origem `app/ponto/turnos.py:2992`, testemunha `app/ponto/tests/test_e4b_c5_sem_banco.py:118`, juízes novos = 0, padrão juiz único.

Certificação pendente pelo Code e pelo Opus verificador.

## 19/12 01:02 · sessao faefeb81014a · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: devolver ao construtor na mesma obra | onde: app/escala/services/cadastro_realidade.py:685

## Bloqueios da volta anterior — x_10

| Bloqueio | Veredicto |
|---|---|
| B1 — Resumo acusa falta de permissão quando a oferta desapareceu | **Curado.** O resumo recebe os estados calculados pelo detalhe. `app/colaboradores/views.py:1088-1092`, `app/folha/retrato_folha.py:1200` |
| B2 — Terceira competência aberta conserva A11 falsa | **Curado parcialmente.** A correção no mesmo vínculo e mês elimina a A11 datada. Uma troca retroativa de vínculo produz o bloqueio abaixo. `app/escala/services/cadastro_realidade.py:678-691` |
| B3 — Atual entregue esconde anterior aberta | **Curado.** A caminhada inclui inicialmente a atual, exclui sua fotografia quando entregue e termina na primeira anterior entregue. `app/escala/services/cadastro_realidade.py:665-668`, `app/ponto/services/esmeril_espelho.py:47-54` |

## BLOQUEIA

### B1 — O filtro mensal julga o vínculo da fotografia, mesmo depois de ele perder autoridade sobre o dia

Contraexemplo concreto, construído pelas portas existentes.

1. Uma fotografia publica aviso de 08/12 para o vínculo A, 6x1 sem folga definida. `app/folha/portas_retencao.py:346-381`
2. O administrador troca retroativamente a escala a partir de 07/12, criando o vínculo B, também 6x1 sem folga definida. A porta encerra A e regenera as células do trecho, passando B a ser a geradora do dia. `app/colaboradores/views.py:465-478`, `app/colaboradores/services/vinculo.py:245-252,316-330,350-361`, `app/ponto/portas/celula.py:349-356`
3. O administrador cadastra uma folga em 03/12 no vínculo A, dentro da sua vigência. O defeito mensal de A passa a falso. B continua com o defeito verdadeiro. `app/escala/views_plano_folgas.py:145-176`, `app/escala/models.py:1388-1397`
4. A lista consulta A pelo identificador gravado na fotografia, elimina a A11 de 08/12 e ignora B. O juiz vigente do vínculo responderia B. `app/escala/services/cadastro_realidade.py:678-691`, `app/escala/alimentacao.py:286-299`

A A11 datada desaparece apesar de o defeito daquele dia continuar vigente. Uma A11 agregada eventualmente existente não recompõe a data. `app/escala/services/cadastro_realidade.py:1230-1243,1395-1397`

O contraexemplo inverso também existe. Caso B tenha folga definida e A continue sem folga, a fotografia pode conservar uma A11 indevida. Quando A é apagado, o leitor conserva seu identificador e pode oferecer um endereço que já não existe. Há produtor dessa exclusão na recusa do aceite de escala. `app/colaboradores/services/vinculo.py:1055-1073`, `app/chamados/services/acoes_chamado.py:143-151`, `app/escala/services/cadastro_realidade.py:683-696,881-884`

**BLOQUEIA por regressão da volta e descumprimento da L-099.** O identificador histórico é testemunha da publicação. A vigência do defeito exige consultar o vínculo que atualmente responde pelo dia, conforme a composição já estabelecida em `app/ponto/supra_juiz.py:162-187,216-224`.

Ocorrência desses contraexemplos na frota fornecida [nao verificado].

## FILA NOVA

**F1 — Consulta mensal por vínculo no request da lista.** Para 100 colaboradores com um vínculo 6x1 defeituoso cada, em dois meses civis, o caminho pode acrescentar 200 consultas de existência de `FolgaDia`, além da carga em lote dos vínculos. O cache limita a consulta por vínculo/mês. O custo e a latência efetivos em produção estão [nao verificado]. `app/escala/services/cadastro_realidade.py:678-691`, `app/escala/models.py:1393-1397`

Os nove itens de fila de x_10 não foram recontados.

## 1. UM DONO

Para os dias da medida fornecida, a apresentação esperada pela cópia é:

| Dia | Resumo e detalhe da Folha | Lista admin |
|---|---|---|
| 13/12 | Admin · Validar no fio · aviso cadastral | A11 · CADASTRO · 13/12 |
| 16/12 | Colab · Responder no app · aviso cadastral | A11 · CADASTRO · 16/12 |

Fundamento em `x_4_medida.txt:4`, `app/folha/retrato_folha.py:580-600,1121-1127,1192-1205`. Resultado efetivo em produção [nao verificado].

- **Escritor:** conserva fio, dono operacional e verbo vindos do C19. O aviso cadastral ocupa campo próprio. `app/folha/portas_retencao.py:369-407`
- **Resumo e detalhe:** compartilham `_rotulos_dos_dias_publicados`. `app/folha/retrato_folha.py:580-600,1121-1127,1192-1205`
- **PDF e Raio-X da Folha:** consomem o mesmo LED e a distribuição dos donos. As ações individuais por data ficam na gaveta. `app/folha/views_retrato.py:440-459,535-542`
- **Retenção individual:** conserva o fio, verbo, destinos autorizados e aviso. `app/folha/fora_da_folha.py:351-365`
- **Vigia:** dá precedência à porta do C19. Consulta a classificação cadastral quando inexiste porta operacional. `app/chamados/services/vigia_fio.py:644-667`

A indisponibilidade do Plano agora resulta em `sem_destino`. A negativa de permissão resulta em `sem_portao`, que o resumo e o detalhe utilizam. O contraexemplo anterior foi eliminado. `app/chamados/services/tarefa_do_dia.py:1008-1020`, `app/folha/retrato_folha.py:1103-1110,1196-1202`

Permanece a questão do endereço histórico quando o vínculo muda. A leitura da gaveta consulta a oferta vigente e reaplica nela o EC e posto da fotografia. `app/folha/portas_retencao.py:297-312`

## 2. SEMÂNTICA

| Campo | Escritor, significado e leitores |
|---|---|
| `dono` da linha | Fio agregado da pessoa, gravado por `montar_linhas`. Lido por `fio_da_linha`, baldes e LED. `app/folha/retrato_folha.py:478-491,1331-1354` |
| `fio`, `dono` da tarefa | Fio do C19 e balde correspondente. Lidos pela agregação, gaveta e retenção individual. `app/folha/portas_retencao.py:383-403`, `app/folha/fora_da_folha.py:263-289` |
| `acao` | Verbo, rota, ausência, turno e alvo quando aplicáveis. Usado para consultar a oferta vigente. `app/folha/portas_retencao.py:149-153,247-267,397-403` |
| `enderecos` | Ofertas estruturadas do C19, com EC e posto acrescentados ao Plano. `app/chamados/services/tarefa_do_dia.py:925-950`, `app/folha/portas_retencao.py:390-403` |
| `destinos` | Referências resumidas de tela/id, utilizadas também pelo leitor do acervo. `app/folha/portas_retencao.py:394-403` |
| `aviso_cadastral` | Classificação L-099, data, vínculo, posto e texto. Lido pela gaveta, retenção individual e lista A11. `app/folha/portas_retencao.py:369-381,411-417`, `app/escala/services/cadastro_realidade.py:673-696` |
| `avisos_cadastrais` | Projeção plural dos avisos diários, incluindo a representação antiga. `app/folha/retrato_folha.py:1271-1275,1365-1366` |
| `tarefas_retencao` | Acervo das publicações diárias e bloqueios do export. `app/folha/retrato_folha.py:1332-1354` |

A data do aviso é a data da célula retida. O defeito mensal usa o mês civil dessa data. `dia_do_turno` é transportado separadamente para localizar a operação no Fio. `app/folha/export.py:1373-1374`, `app/folha/portas_retencao.py:149-153,369-378`, `app/chamados/services/tarefa_do_dia.py:997-1009`

Os significados dos campos estão preservados. O bloqueio novo está no emprego da identidade histórica como autoridade cadastral vigente. `app/escala/services/cadastro_realidade.py:678-691`

## 3. FOTO

| Caso | Comportamento |
|---|---|
| Foto antiga com aviso plural | Recupera o aviso e, se faltar EC gravado, resolve o vínculo do dia em lote. `app/folha/portas_retencao.py:411-417`, `app/escala/services/cadastro_realidade.py:678-696` |
| Foto anterior aos avisos | Conserva o fio agregado e os mecanismos legados. `app/folha/retrato_folha.py:478-491,1098-1099,1141-1143` |
| Linha mista | Exibe contagens de datas por dono. `app/folha/retrato_folha.py:603-629` |
| União | Concatena publicações e agrega os fios das partes. `app/folha/retrato_folha.py:1037-1048` |
| DP sem edição de escala | Exibe a indicação de indisponibilidade e omite o link. `app/colaboradores/views.py:1003-1006`, `app/folha/retrato_folha.py:1103-1110,1133-1137` |
| Usuário sem permissão de Retrato | Recebe queryset vazio. `app/colaboradores/views.py:981-991` |
| Colaborador sem vínculo | A publicação deixa de criar o aviso de folga indefinida. O C19 pode oferecer a correção do vínculo. `app/folha/portas_retencao.py:14-20,346-352`, `app/chamados/services/tarefa_do_dia.py:778-784` |

Sem fotografia ou aviso conhecido, a A11 datada fica ausente. Sem endereço operacional, a lista ainda consegue consumir o aviso. Sem EC recuperável, apresenta a indicação de falta de vínculo publicado. O leitor está fora da guarda de exceções usada para outros produtores da lista. `app/escala/services/cadastro_realidade.py:661-681,881-887,1105-1114`

## 4. LISTA

A C15 desta funcionalidade saiu do produtor, do registro de assinaturas e da apresentação. A ocorrência `MatrizC15Test` pertence a outro selo. `app/escala/services/cadastro_realidade.py:692-696,1197-1199,1294`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:200`

A medida contém 500 dias publicados, dos quais 401 pertenciam a pessoas já presentes pela A11 agregada. A identidade do respectivo vínculo/mês e a cobertura efetiva após o pouso estão [nao verificado]. `x_4_medida.txt:1-4` [nao verificado]

- A supressão da agregada exige EC medido, EC atualmente resolvido e mês civil da medição coincidentes com a datada. `app/escala/services/cadastro_realidade.py:1141-1148,1230-1237`
- A cobertura da datada falha no bloqueio novo, quando muda a autoridade sobre a data. `app/escala/services/cadastro_realidade.py:685-691`
- O desempate em discordância consulta o juiz atual ou reaproveita a resposta vigente da C11. A remoção da C14 utiliza a data da própria iteração. `app/escala/services/cadastro_realidade.py:1325-1359`
- A data e o link aparecem no HTML e no PDF da lista. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1451-1459`

**Consumidores de `dias_na_lista`**

- Reatamento conserva o produtor próprio C11 e exige pai LIMBO vivo na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`
- Alarme passa a reconhecer a A11 datada como CADASTRO e pode retirar o dia sem porta do fio morto. A supressão indevida do bloqueio novo pode retirar essa proteção. `app/chamados/services/vigia_fio.py:196-208,268-279`
- Backfill de disputas pode receber outro conjunto de candidatos, pois seleciona os dias classificados como `sem_porta`. Sua execução permanece sob ordem. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82`, `app/config/crons.py:888-889`

## 5. DINHEIRO

**Nenhuma alteração direta de minuto, fechamento ou TXT encontrada no caminho estático.**

1. A geração do TXT obtém a apuração em somente leitura e chama `classificar_export`. `app/folha/views.py:182-188`
2. A classificação consulta o retentor das células julgadas. `app/folha/export.py:1096-1101,1356-1392`
3. A publicação do aviso acontece depois da classificação e da obtenção dos dias retidos. `app/folha/fora_da_folha.py:150-169,218-258`
4. As rubricas continuam saindo dos fechamentos e da seleção de entrada. `app/folha/export.py:826-850`
5. O cron automático chama o lavrador do Retrato, que grava `linhas` e `lavrado_em`. `app/config/crons.py:1774-1776`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`

O juiz monetário de escala certa consulta `assinaturas_do_colab` diretamente. Os novos metadados somente são registrados quando existe dicionário `medida`. `app/escala/services/escala_certa.py:26-47`, `app/ponto/services/esmeril_espelho.py:115-119`

A alteração dos candidatos a uma futura execução do backfill pode ter efeitos indiretos nos atos executados. Esses efeitos e a igualdade monetária e de hashes da frota estão [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:536-552`

## 6. LEIS

- **L-129 vigente.** A pergunta exigível e alcançável pelo colaborador dá precedência ao fio colab. Essa decisão permanece dentro do C19. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:814-847`
- **L-099 vigente.** Folga indefinida é CADASTRO, inclusive na batida ímpar. O novo bloqueio viola a coerência do vínculo do dia. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:77-110`
- **C11 preservada.** Mantém célula indefinida, pergunta viva, ausência de porta, defeito mensal e terminal ou M1. `app/escala/services/cadastro_realidade.py:538-609`
- **F6 preservada no desempate.** A seleção anterior ao desempate ainda pode fornecer o insumo errado, conforme o bloqueio. `app/docs/PROMPTS.md:1858`, `app/escala/services/cadastro_realidade.py:685-691,1325-1359`

A L-129 continua dando ao colaborador o dono operacional do dia em que ele deve responder. A decisão cadastral da L-099 responde à divergência, conforme os cortes vigentes. `app/docs/CORTES.md:567,648`

## 7. SELO

O recibo fornecido registra **266 testes verdes, quatro mutantes mortos e quatro falhas no RED**. `x_9_red_mutantes.txt:1-6` [nao verificado]

Os novos testes mordem estados, cardinalidade, destino, vigência mensal e preservação da fotografia, além do texto apresentado. `app/folha/tests/test_dono_cadastral_do_dia.py:302-333,592-662,664-717`

Limites da certificação:

- O selo de correção mensal lança uma folga pela porta existente, porém mantém a identidade do EC. Escapa a troca de geradora do bloqueio novo. `app/folha/tests/test_dono_cadastral_do_dia.py:592-625`
- A fixture das três competências cria fotografias diretamente. As datas 19/10 e 23/11 ficam fora do intervalo das células criadas pela fixture, que vai de 21/10 a 20/11. O formato é possível em produção com células indefinidas correspondentes. A geração integral dessas fotografias pelo lavrador está [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:37,76-81,175-188,575-582`
- A fixture da resposta aguardando validação inclui o chamado-container, mas força o veredito e os protestos da célula. Reprodução integral pelos escritores naturais [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:87-116`
- O selo de C11 conserva os candidatos mediante supressão artificial de uma oferta DP. Equivalência sem mock [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:782-804`

## 9. LAVRA DO ESMERIL

Os novos campos são justificáveis para identificar a pendência efetivamente medida.

- `medido_ate` indica o fim da janela da medição.
- `ecs_a11` identifica o vínculo que produziu a A11, inclusive sem célula.

A identidade sai da própria medição, e os dois campos são gravados pelo escritor existente. `app/ponto/services/esmeril_espelho.py:115-119,250-283,348-382`

### Leitores de `ler_lavra`

| Leitor | Lavra antiga |
|---|---|
| Cadastro x Realidade | Conserva agregada e datada quando falta identidade da medição. `app/escala/services/cadastro_realidade.py:1141-1148,1230-1243` |
| Aplicação da proposta | Consome `proposta` e `por_colab`. `app/escala/views.py:728-741` |
| Escala automática | Consome `por_colab`. `app/escala/services/escala_auto.py:168-185` |
| Validação de chamados | Consome `por_colab` e vínculo vigente. `app/chamados/services/validacao.py:1364-1375` |
| Pautas do Esmeril | Consomem as assinaturas anteriores. `app/ponto/services/pautas_do_esmeril.py:27-33,57-61` |
| Pauta semanal | Consome `por_assinatura`. `app/ponto/services/esmeril_espelho.py:410-419` |
| Comando Esmeril | Imprime assinaturas, universo e carimbo. `app/ponto/management/commands/esmeril_espelho.py:17-24` |
| API da mensageria | Seleciona os quatro campos anteriores. `app/api/views_mensageria.py:1810-1814` |

A lavra vazia conserva a inclusão das A11 datadas, sujeitas ao filtro mensal. A lista reúne o cadastro antes de verificar se existe conteúdo no Esmeril. `app/escala/services/cadastro_realidade.py:1111-1112,1131-1137`

**`janela` conserva o resultado anterior**, inclusive sem empresa e quando a atual está entregue. Começa na atual, examina cada anterior pelo K6 e pela existência de célula, e termina ontem. Sem empresa, usa o corte padrão e dispensa a consulta K6. `app/ponto/services/esmeril_espelho.py:38-78`, `app/ponto/janelas.py:48-84`

## 10. CAMPO NOVO

`sem_acesso` exige usuário identificado, consulta fora da lavra, estado de permissão negada e existência de destino. `app/folha/portas_retencao.py:353-358`

O campo é removido nas duas entradas da fotografia e consumido pela retenção individual. O app continua lendo sua própria consulta de perguntas pendentes. `app/folha/fora_da_folha.py:269,309-313,359-365`, `app/chamados/services/pergunta_no_app.py:70-79`

Sem `medido_ate`, conservar as duas A11 é coerente com a identidade desconhecida da medição. Suprimir a agregada poderia apagar a pendência de outro vínculo/mês. `app/escala/services/cadastro_realidade.py:1141-1148,1230-1237`

A duplicação temporária termina na primeira lavra nova bem-sucedida. O cron está agendado diariamente às **08:52**. Duração efetiva e eventuais atrasos em produção [nao verificado]. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:355-382`

## 8. CLASSES DE REPROVAÇÃO

| Classe | Veredicto |
|---|---|
| Segundo juiz | C19 preservado. O filtro cadastral usa vínculo histórico sem confirmar a autoridade vigente, conforme o bloqueio novo. `app/folha/portas_retencao.py:383-407`, `app/escala/services/cadastro_realidade.py:685-691` |
| Segundo escritor | Campos novos passam pelo escritor existente. `app/ponto/services/esmeril_espelho.py:348-382` |
| Relógio fora da borda | A derivação pelo carimbo saiu. Permanece o resíduo anteriormente declarado do retentor financeiro. `app/escala/services/cadastro_realidade.py:1141-1148`, `app/folha/fora_da_folha.py:141-144` |
| Derivação paralela | A composição do vínculo e defeito mensal diverge da autoridade de cadastro do dia. `app/ponto/supra_juiz.py:162-187,216-224` |
| Consulta por linha | Nova F1 desta volta. `app/escala/services/cadastro_realidade.py:686-691` |
| Selo sem mordida | Mutantes relatados mortos. Escapa o caso de troca de vínculo após a fotografia. `x_9_red_mutantes.txt:1-6`, `app/folha/tests/test_dono_cadastral_do_dia.py:592-625` |
| Campo com dois significados | Fio operacional e classificação cadastral separados. `app/folha/portas_retencao.py:374-407` |
| Comentário falso | A descrição de aviso cujo defeito mensal ainda vigora é mais forte que a garantia oferecida pelo leitor, conforme o bloqueio. `app/escala/services/cadastro_realidade.py:645,685-691` |

## 11. ESTA VOLTA

**(a) Filtro e inversão do teste.** Sim, a troca de vínculo pode esconder um aviso ainda válido. EC apagado conserva o aviso, mas pode deixar endereço inválido. A competência atravessando meses está tratada corretamente pelo uso de `dia.year` e `dia.month`. `app/escala/services/cadastro_realidade.py:678-696`

A inversão do teste com juiz retornando `None` é correta **quando o defeito mensal foi efetivamente corrigido no vínculo que responde pelo dia**. A consulta mensal fornece essa resposta independentemente da disponibilidade do desempate F6. O teste direto do desempate ainda conserva o aviso com resposta `None`. `app/folha/tests/test_dono_cadastral_do_dia.py:675-690,713-717`

**(b) Consultas adicionais.** Uma consulta por chave distinta de EC/ano/mês cujo template seja 6x1 sem folga semanal, além da carga `in_bulk` e de uma consulta K6 para a competência atual por empresa com fotografia. Para a mesma chave mensal, o custo permanece constante ao aumentar o número de dias. `app/escala/services/cadastro_realidade.py:665-691`, `app/escala/models.py:1393-1397`

**(c) Caminhada.** Correta. Atual entregue e anterior aberta visita a anterior. Atual entregue e anterior entregue encerra a caminhada antes de alcançar a terceira. O selo cobre ambas as situações. `app/ponto/services/esmeril_espelho.py:47-54`, `app/folha/tests/test_dono_cadastral_do_dia.py:628-648`

**(d) Chamadores sem `dias_visiveis`.** O censo localizou como único chamador de produção de `o_que_fazer` o painel do colaborador, que agora fornece esse argumento. Os chamadores de teste podem continuar omitindo-o para formatar a foto. `app/colaboradores/views.py:1091-1092`, `app/folha/retrato_folha.py:1146,1200`, `app/folha/tests/

[truncado em 20000 de 20456 caracteres]

## 19/12 00:57 · sessao 5992728da6f1 · ORFAS-VOLTOU · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: suite inteira da fatia 2 | onde: app/chamados/services/disputa_emissao.py:499

## 0. Delta sobre x_6

**O bloqueio anterior fechou.** A releitura voltou a ocorrer exclusivamente no retorno verdadeiro, como na base. A escrita da trilha complementar ocorre depois da saída do atomic do reate. (`app/chamados/services/disputa_emissao.py:496-520`, `x_7_delta_f3_f4.patch`)

O contraexemplo de x_6 agora está selado. O reconciliador real sofre o veto da competência entregue, preserva a retenção e retorna `False`. O teste arma uma falha na releitura posterior, exige que ela jamais seja chamada e confere a retenção persistida. (`app/chamados/reconciliador.py:2010-2017`, `app/chamados/tests/test_emissao_reata_orfa.py:172-228`)

### Os três itens de fila anteriores

| Classificação | Contraexemplo e fundamento |
|---|---|
| **FILA 1** — Seletor de auditoria | O operador abre a auditoria e encontra a ação nova na listagem, mas precisa usar o GET explícito para filtrá-la. O seletor possui um conjunto fechado de ações. (`app/core/models.py:285-293`, `app/core/views.py:705-706`, `app/templates/core/log_auditoria.html:23-27`) |
| **FILA 2** — Autoria antes do savepoint | A resolução preguiçosa de `request.user` pode falhar no banco antes da proteção transacional da auditoria. A exposição já existia no escritor comum. A ocorrência especificamente na ação nova em produtor real está [nao verificado]. (`app/core/observ.py:110-139`) |
| **FILA 3** — Concorrência sem atomic externo | Uma segunda transação pode costurar a pergunta entre o nascimento confirmado e a tentativa de reate. A foto de exceção fixa o destino em `None`, ainda que a segunda escrita tenha sobrevivido. Os principais produtores identificados seguram a transação do colaborador. Um produtor real que alcance essa janela está [nao verificado]. (`app/chamados/models.py:3468`, `app/chamados/services/disputa_emissao.py:490-510`, `:720-736`, `app/chamados/reconciliador.py:1604-1609`) |

Nenhum dos três satisfaz, pela evidência disponível, a condição de bloqueio estabelecida nesta verificação. Ocorrências em produção [nao verificado].

## 1. Contrato

As portas `abrir` e `abrir_conversa` convergem em `_sob_contrato` e `_nascer`. O INSERT precede a trilha de nascimento. O reapontamento e o reuso retornam antes dela. (`app/chamados/models.py:3438-3469`, `:3666-3700`)

Os produtores diretos de declaração, despacho administrativo e emissão também passam por essas portas. (`app/chamados/services/declaracao_texto.py:403`, `:709`, `app/chamados/services/acoes_disputa.py:278`, `app/chamados/services/disputa_emissao.py:466`, `:471`, `:938`, `:1547`)

A matriz da trilha fica assim.

| Caso | Nascimento | Retorno | Falhou | Destino após reate | Carimbo após reate |
|---|---|---|---|---|---|
| Destino derivado | ID | — | — | — | — |
| Porta direta órfã | null | — | — | — | — |
| C2 costura | null | true | false | ID | false |
| C1 encerra | null | true | false | null | true |
| Histórico carimba | null | true | false | ID | true |
| Veto | null | false | false | null | false |
| Exceção com rollback | null | null | true | null | false |

Fundamento da matriz: `app/chamados/models.py:3693-3696`, `app/chamados/services/disputa_emissao.py:490-520`, `app/chamados/tests/test_emissao_reata_orfa.py:79-90`, `:123-169`, `:213-254`, `:310-340`, `app/chamados/tests/test_porta_pergunta_identidade.py:178-197`.

A releitura no verdadeiro é necessária porque o S128 carrega outra instância da pergunta e nela grava o carimbo. O falso com veto histórico já relê a pergunta dentro do reconciliador, depois do rollback da cerca. (`app/chamados/services/disputa_emissao.py:2213-2219`, `:2279-2280`, `:2358-2361`, `app/chamados/reconciliador.py:2002-2017`)

O nascimento e o reate imediato têm cobertura nas portas identificadas, ressalvadas as falhas best-effort e a fila 3. (`app/chamados/models.py:3685-3700`, `app/chamados/services/disputa_emissao.py:490-520`, `app/core/observ.py:110-153`)

O contrato geral da obra de estancar as órfãs permanece pendente. O teste da pré-adoção exige expressamente a sobrevivência da pergunta sem destino. A presente fatia instrumenta esse nascimento. (`x_3_aval.txt:3`, `app/chamados/tests/test_emissao_reata_orfa.py:137-148`)

O texto integral dos requisitos específicos D1–D6 da fatia está [nao verificado].

## 2. Quem escreve e quem lê

### Escritores e leitores específicos

| Campo ou ação | Escritor | Leitor específico |
|---|---|---|
| `destino_no_nascimento` | `models.py:3696` | `test_emissao_reata_orfa.py:62-63`, `test_porta_pergunta_identidade.py:191-192` |
| `retorno` | `disputa_emissao.py:509`, `:517` | `test_emissao_reata_orfa.py:72` |
| `falhou` | `disputa_emissao.py:509`, `:517` | `test_emissao_reata_orfa.py:72` |
| `destino_apos_reate` | `disputa_emissao.py:509`, `:518` | `test_emissao_reata_orfa.py:73` |
| `materializada_apos_reate` | `disputa_emissao.py:510`, `:519` | `test_emissao_reata_orfa.py:74` |
| `pergunta_reate_na_emissao` | `disputa_emissao.py:507`, `:515` | `test_emissao_reata_orfa.py:55`, `:69`, `test_porta_pergunta_identidade.py:188` |

Arquivos da tabela situados em `app/chamados/`, `app/chamados/services/` e `app/chamados/tests/`, respectivamente.

A escrita física converge no escritor comum `core.observ.evento`, inclusive pelo adaptador `registrar_log`. O selo existente cobra a exclusividade desse INSERT. (`app/core/auditoria.py:17`, `app/core/observ.py:152`, `app/core/tests/test_contract_trilha.py:57-59`)

### Leitores abrangentes com efeito

| Consumidor | Efeito |
|---|---|
| Tela de auditoria | Uma linha adicional no total e na janela limitada a 500 registros. A ação recebe o estilo genérico da tabela. (`app/core/views.py:701-734`, `app/templates/core/log_auditoria.html:54-74`) |
| Contador `escritas_por_cron` | Soma uma linha por tentativa auditada quando o ator integra os crons consultados. A lista de juízes por varredura está vazia na cópia. (`app/chamados/services/vigia_loop.py:71-95`, `app/config/crons.py:2174-2239`, `:2501-2510`) |
| Foto E4B | Inclui a linha nova e o JSON acrescido na comparação de campos. A cerca verifica o alcance associado à pergunta. (`app/chamados/services/foto_e4b.py:124-166`, `:258`, `:322-334`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:551-565`) |
| Raspagem da sombra | Percorre o JSON recursivamente. Conserva os IDs destas chaves, booleanos e nulos. (`bin/sombra_regras_pessoais.py:36-45`, `:148`) |

No E4B, a pergunta recém-criada já participa da mesma foto e da mesma verificação de alcance. Uma nova recusa provocada exclusivamente pela linha complementar está [nao verificado]. (`app/chamados/services/foto_e4b.py:258`, `:322-334`)

### Leitores cujos filtros excluem a ação nova

- Vitalidade, retratação e tranca do dia. `app/chamados/juizes.py:308`, `:1491`, `:1513`, `:1532`, `app/chamados/services/carga_pergunta_viva.py:106`.
- Recusas e retenções. `app/chamados/models.py:455`, `:1273`, `:1300`, `:3648`, `app/chamados/reconciliador.py:509`, `:529`, `app/chamados/services/materializacao.py:2573`.
- Histórico, canal, abertura do atendimento, transições e reabertura. `app/chamados/services/historico.py:86`, `app/chamados/canal.py:19-35`, `app/chamados/views.py:619-624`, `app/chamados/services/verbos.py:304`, `app/chamados/services/vigia_loop.py:28`, `:114`, `app/chamados/services/trilha_reabertura.py:57-67`.
- Cadastro, vínculos, regeneração, folgas e férias. `app/colaboradores/views.py:320`, `app/escala/services/vigencia_sem_trilha.py:57`, `app/escala/services/regeneracao.py:58`, `app/escala/folgas.py:550`, `app/ferias/services.py:215`.
- Batidas, veredito e competência. `app/ponto/services/retratar_humano.py:34`, `:59`, `:234`, `app/ponto/services/flip_batida.py:87`, `app/ponto/services/par_relampago_na_lista.py:30`, `:42`, `:55`, `app/ponto/services/veredito_celula.py:116`, `app/ponto/services/fechamento.py:73`, `app/ponto/portas/celula.py:1198`, `:1215`.
- Comandos e notificações. `app/chamados/management/commands/medir_ramo_slot_celula.py:172`, `:207`, `app/chamados/management/commands/auditar_invariantes_chamados.py:125`, `app/ponto/management/commands/alertar_disputas_pendentes.py:94`, `app/ponto/management/commands/batidas_retratadas_por_humano.py:40`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:159`, `app/api/views.py:1902`, `app/core/intake_conversa.py:116`.
- O censo das portas de tela restringe suas ações às assinaturas `registrar_log(request, ...)` extraídas das views. (`app/core/portas_da_tela.py:150`, `:179`)

### Selos que contam trilhas

O selo de identidade continua contando especificamente `pergunta_emitida`. Os selos C7 que esperam uma única linha por pergunta sem filtro de ação inserem o estoque diretamente na fixture. (`app/chamados/tests/test_porta_pergunta_identidade.py:164`, `app/chamados/tests/test_c7_red_minimos.py:110-118`, `:231`, `:276`)

Os contadores abrangentes de idempotência e vigia comparam a quantidade anterior com a posterior ao ato examinado. (`app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:117-120`, `:196-204`, `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:130-137`, `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:349-354`)

Resultado dos demais selos na suíte inteira e leitores externos à cópia [nao verificado]. [nao verificado]

## 3. Transação

| Ocorrência | Efeito persistido |
|---|---|
| Nascimento bem-sucedido | Pergunta e trilha pertencem ao atomic da porta. |
| INSERT da trilha de nascimento falha | O savepoint da auditoria desfaz seu INSERT. O nascimento pode prosseguir. |
| Reate verdadeiro e releitura bem-sucedida | Conserva os efeitos do reate e tenta gravar a trilha complementar. |
| Retorno falso com retenção | Conserva a retenção. A emissão dispensa releitura adicional. |
| Exceção dentro do reate | Desfaz seus efeitos e tenta registrar a falha após o rollback. |
| Falha na releitura do retorno verdadeiro | Desfaz o reate, conforme a conduta anterior da base. |
| INSERT da trilha complementar falha | Desfaz a escrita de auditoria em seu próprio savepoint. |
| Atomic externo posteriormente desfeito | Desfaz todas as gravações subordinadas a ele. |

Fundamento: `app/chamados/models.py:3468-3473`, `:3685-3700`, `app/chamados/services/disputa_emissao.py:496-520`, `app/core/observ.py:128-153`, `x_1_diff.patch`.

Dentro de atomic externo, a falha do INSERT de auditoria fica isolada pelo savepoint. Fora dele, o escritor abre sua própria transação. Em ambos os casos permanece a ressalva da preparação da autoria antes do savepoint, fila 2. (`app/core/observ.py:110-152`)

Os testes provocam violação real da coluna `acao` obrigatória e verificam a sobrevivência do destino e do chamado. (`app/core/models.py:294`, `app/chamados/tests/test_emissao_reata_orfa.py:272-308`)

## 4. Regra

O encadeamento de negócio continua pelas portas existentes.

- Emissão e derivação de destino — `criar_ou_atualizar_disputa` → `gerar_perguntas_disputa` → `PerguntaDisputa.abrir`. (`app/chamados/services/disputa_emissao.py:769`, `:433`, `:471`)
- Costura e encerramento — `reatar_pergunta_orfa` utiliza as portas de derivação, histórico, C1 e C2, com a cerca e os juízes existentes. (`app/chamados/reconciliador.py:1913-2018`, `app/chamados/services/fio.py:1224-1262`)
- Fechamento da disputa pelo C7 — permanece na efetiva resolução da pergunta. (`app/chamados/reconciliador.py:415-421`)
- Envio — permanece condicionado à disputa nascida ou aos motivos novos, com o silenciamento da fábrica. (`app/chamados/services/disputa_emissao.py:778-782`, `:2054-2064`, `app/chamados/services/fabrica_da_celula.py:220-221`)

O diff fornecido acrescenta a instrumentação a essas chamadas e conserva a condição de releitura da base. Mudança de decisão de negócio demonstrada nesta volta: nenhuma. (`x_1_diff.patch`, `app/chamados/services/disputa_emissao.py:490-520`)

O I8 continua contando perguntas vivas de motivos atendíveis com destino nulo. A instrumentação, por si, conserva esse universo. (`app/chamados/management/commands/auditar_invariantes_chamados.py:833-870`)

## 5. Custo

Delta estático perante a main, com auditoria bem-sucedida.

| Caminho | Queries adicionais de dados | SQL incluindo bordas transacionais |
|---|---:|---:|
| Nascimento com destino ou porta direta | 0 | 0 |
| Reate verdadeiro | 1 INSERT | 3 |
| Reate falso | 1 INSERT | 3 |
| Reate com exceção | 1 INSERT | 3 |
| Reuso | 0 | 0 |

O SELECT do retorno verdadeiro já existia na base. A releitura adicional no falso, introduzida na f2, foi retirada. A linha complementar paga seu INSERT e a borda transacional própria. (`x_1_diff.patch`, `x_7_delta_f3_f4.patch`, `app/core/observ.py:139-152`)

Há lote no `processar_cartorio`, que percorre colaboradores e células julgadas, e no consumidor de eventos de célula. O custo adicional é proporcional às perguntas recém-emitidas que tentam o reate. (`app/ponto/management/commands/processar_cartorio.py:60-70`, `app/ponto/services/cartorio.py:1159-1174`, `app/chamados/reconciliador.py:1604-1609`, `app/chamados/services/fabrica_da_celula.py:301-304`)

Tempo real, volume adicional de auditoria e resultado do selo de teto de queries [nao verificado]. O teto é cobrado em `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354`.

## 6. Dinheiro e dado pessoal

- O diff fornecido contém somente instrumentação do nascimento e do resultado do reate. A validação e o plantio permanecem nas portas existentes. (`x_1_diff.patch`, `app/chamados/services/validacao.py:705`, `:841`, `:862`)
- Alteração efetiva de minutos pagos, células, competência entregue ou TXT em produção [nao verificado].
- A trilha acrescenta uma relação identificável entre pergunta e chamado por meio dos IDs de destino. A linha complementar também registra a autoria e o IP pelo mecanismo comum. (`app/chamados/models.py:3696`, `app/chamados/services/disputa_emissao.py:507-519`, `app/core/observ.py:112-152`)
- O JSON novo contém exclusivamente IDs, booleanos e nulos. A descrição é fixa. (`app/chamados/services/disputa_emissao.py:507-519`)

## 7. Selo

Os testes mordem principalmente pelo estado persistido e pela fidelidade do JSON. Também verificam quantidade, ordem das linhas e descrição literal. (`app/chamados/tests/test_emissao_reata_orfa.py:57-77`, `app/chamados/tests/test_porta_pergunta_identidade.py:188-197`)

A mordida da f3 exige a sobrevivência da retenção real e impede a releitura adicional. Uma alteração textual seria insuficiente para satisfazer a asserção. (`app/chamados/tests/test_emissao_reata_orfa.py:212-228`)

A mordida da f4 é consistente com o código. A costura escreve na instância original, o S128 carimba outra instância e o teste compara a trilha com a pergunta relida do banco. Sem a releitura do retorno verdadeiro, o carimbo registrado pela trilha diverge. (`app/chamados/services/fio.py:1257-1261`, `app/chamados/services/disputa_emissao.py:2280`, `:2358-2361`, `:498-500`, `app/chamados/tests/test_emissao_reata_orfa.py:326-340`)

O anexo x_4 informa:

- Controle, 27 testes, OK. [nao verificado]
- `f3_nunca_rele`, 27 testes, uma falha no caso histórico. [nao verificado]

Referência: `x_4_red_mutantes.txt:1-2`. Execução independente e resultado dos demais mutantes nesta volta [nao verificado].

As fixtures representam estados admitidos pelo código. A fábrica admite pergunta de dia trabalhado em competência entregue. O reconciliador possui expressamente o ramo de estoque histórico encerrado. (`app/chamados/services/fabrica_da_celula.py:214-234`, `app/chamados/reconciliador.py:1938-1967`)

Para o caso histórico de célula concorde, existe possibilidade estrutural pelo emissor da API, que calcula motivos, registra a batida e depois entrega os motivos à emissão. A ocorrência exata dessa combinação em produção, inclusive o estoque semeado por `bulk_create`, está [nao verificado]. (`app/api/views.py:645-661`, `:759`, `app/chamados/tests/test_emissao_reata_orfa.py:310-324`)

## 8. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | A emissão lê o resultado da autoridade existente. (`app/chamados/services/disputa_emissao.py:498`) |
| Segundo escritor | A trilha converge em `evento`. (`app/core/observ.py:152`) |
| Relógio fora da borda | A linha recebe o carimbo automático normal da auditoria. (`app/core/models.py:307`) |
| Derivação paralela | A foto lê o destino e o carimbo da pergunta. (`app/chamados/services/disputa_emissao.py:518-519`) |
| Selo sem mordida | O mutante da ausência de releitura foi morto segundo x_4. (`x_4_red_mutantes.txt:2`) |
| Ordem de trava | A nova ação acrescenta o atomic de auditoria. A ressalva concorrente permanece na fila 3. (`app/chamados/services/disputa_emissao.py:497-520`, `app/core/observ.py:139`) |
| Campo com dois significados | `materializada_apos_reate` expressa presença do carimbo. `retorno=None` expressa a tentativa desfeita por exceção, inclusive na releitura já existente. (`app/chamados/services/disputa_emissao.py:498-519`) |
| Comentário falso | O comentário do retorno falso corresponde ao ramo de retenção real. A ressalva da foto de rollback sem atomic externo permanece na fila 3. (`app/chamados/services/disputa_emissao.py:505-515`, `app/chamados/reconciliador.py:2014-2017`) |

**Limites do laudo.** A base Git e o hash da cópia estão [nao verificado], pois o diretório disponibilizado carece de metadados Git acessíveis. A suíte inteira, o efeito financeiro e o comportamento em produção estão [nao verificado]. [nao verificado]

A conferência foi somente leitura, sem subagentes e sem alteração de arquivos. Houve sobreposição parcial de algumas janelas de leitura, em desacordo com a dieta solicitada.

_4669 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
