# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 01:59** · publicado em **19/12/2026 01:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 01:59 · sessao 0eeb7c282d2d · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 18 | proximo: medir por causa e encaminhar cadastro ao admin | onde: app/docs/CORTES.md:724

Peneira pela L-099, pela ENTRADA-DE-OBRA e pela FOLHA-ESTRATIFICA (`app/docs/LEIS.md:124`, `CLAUDE.md:233`, `app/docs/CORTES.md:724`). As medidas históricas abaixo não comprovam integralmente a estratificação exigida. Hash da cópia [nao verificado].

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2079 | V3-ALIMENTACAO-VAZIA — ESTRUTURA | Parcial. Inclui dias bloqueados pelo motor, mas ainda recusa alimentação vazia. | [nao verificado] | [nao verificado] | [nao verificado] | Na autoridade dos dias. Peça padrão: Single Source of Truth. | MEDIR | V3 | `app/ponto/calculador/alimentacao.py:533-545`, `app/ponto/services/dia_pago.py:344-353`, `app/ponto/services/fechamento.py:1545-1555` |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA — ESTRUTURA | Não. A flag corrente é aplicada à janela histórica. | [nao verificado] | [nao verificado] | [nao verificado] | Na autoridade `isento_ponto`, pela vigência da trilha existente. Peça padrão: vigência temporal. | MEDIR | MODO-COMUM | `app/core/constants.py:13-18`, `app/ponto/services/cartorio.py:1390-1393`, `app/colaboradores/views.py:181-194` |
| 2135 | REG-EXTERNA-FATO-DE-CHAO — ESTRUTURA | Parcial. Materializa, porém a natureza institucional do ato fica implícita. A L-113 permite recalcular fora da guarda. | [nao verificado]. Em 25/11, comp. 11: 0 regularizações/itens. Estoque: 2, comps. 08/09, pela `sonda_leitura` (`BACKLOG.md:2135`). | [nao verificado] | Duas exportadas no estoque. Erro no TXT [nao verificado]. | Na porta institucional, respeitando a materialização autorizada e a guarda. Peça padrão: Policy Enforcement Point. | MEDIR | REG-EXTERNA-FATO-DE-CHAO / REGEN-EM-EXPORTADA | `app/chamados/services/regularizacao_ext.py:67-72`, `app/ponto/registro_batida.py:203-210`, `app/ponto/services/fechamento.py:613-624`, `app/docs/LEIS.md:161` |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B — ESTRUTURA | Parcial. Grade já lê recortes do motor. Permanecem fallback civil e assimetria das pontas. | [nao verificado]. Recorte da entrada antecipada: 9 na comp. 11 (`CORTES.md:726`). | 862 min nesse recorte, sonda de 17/12. Total da dívida [nao verificado]. | [nao verificado] | Na autoridade do turno e nos leitores existentes. Peça padrão: juiz único. | MEDIR | MOTOR-LE-O-TURNO / NOTURNO-NAO-APURADO | `app/ponto/services/espelho.py:746-762`, `app/ponto/motor_calculo_v2.py:1885-1898`, `:2663`, `app/core/juizes.py:367-371`, `app/docs/BACKLOG.md:2538` |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA — ESTRUTURA | Não. Recorta o período, mas o split pode ler a saída bruta. | [nao verificado] | Caso de 27/11: 0 contra 25,7 min (`BACKLOG.md:2139`). Frota/competência [nao verificado]. | [nao verificado] | Na entrada do juiz de HE noturna, usando as pontas efetivas. Peça padrão: fonte única. | MEDIR | MOTOR-LE-O-TURNO, B-SPLIT | `app/ponto/motor_calculo_v2.py:1127-1144`, `:3190-3208`, `app/ponto/calculador/alimentacao.py:118-125`, `app/docs/BACKLOG.md:2538` |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES — ESTRUTURA | Não. Apura intra dentro do par e pode ignorar a pausa gozada entre pares. RED permanece. | [nao verificado] | Caso de teste: 60 contra 0. Impacto por competência [nao verificado]. | [nao verificado] | No cálculo de intervalo da jornada. Peça padrão: autoridade única do intervalo. | MEDIR | INTERVALO | `app/ponto/motor_calculo_v2.py:3072-3092`, `app/ponto/tests/test_o280_bateria_da_lei.py:1655-1677`, `app/docs/PROMPTS.md:2956` |
| 2151 | E1-PREVISAO-24H — CADASTRO | Parcial. Valida o template, mas falta o veredito completo da previsão inválida na célula. | [nao verificado] | [nao verificado] | [nao verificado] | Sim. Validação dos marcos na entrada do TipoEscala e lista do admin. Peça padrão: validação de invariantes. | LISTA AO DP (admin) | O54 E1 | `app/escala/models.py:645-669`, `:1911-1919`, `app/docs/PROMPTS.md:2960`, `app/docs/BACKLOG.md:2151` |
| 2155 | E1-INTERMITENTE-PAR-LONGO — ESTRUTURA | O envelope de 26 h existe e está declarado. Obrigação específica de cortar em 24 h [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso de jornada longa é compatível com o corte vigente. Peça padrão: limite de duração existente. | MEDIR | E1 | `app/ponto/turnos.py:73-89`, `:390`, `:1440-1459`, `app/ponto/motor_calculo_v2.py:3868-3883`, `app/docs/CORTES.md:721` |
| 2163 | MESA-VALIDA-SEM-BATIDA — ESTRUTURA | Não. Pode devolver sucesso sem comprovar a materialização correspondente. | [nao verificado]. Três ocorrências citadas em 25/11 (`BACKLOG.md:2163`). | [nao verificado] | [nao verificado] | Na própria porta de validação/materialização. Peça padrão: máquina de estados e verificação da pós-condição. | MEDIR | ESCRITOR-UNICO-DE-CHAMADO | `app/chamados/services/validacao.py:862-886`, `:909-913`, `app/chamados/services/materializacao.py:968-994`, `app/docs/BACKLOG.md:848` |
| 2170 | PORTA-DO-RESOLVER-CONFERE-OFERTA — ESTRUTURA | Não. O POST verifica outras condições, mas omite o predicado da oferta. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na porta existente, conferindo a oferta. Peça padrão: validação de pré-condição. | MEDIR | RESOLVER-PASSA-NA-FRENTE | `app/ponto/views.py:3651-3659`, `app/ponto/services/veredito_celula.py:372-385`, `app/colaboradores/services/calendario.py:96-104`, `app/docs/BACKLOG.md:2169` |
| 2358 | FDS-C6-ESC12-SAIDA-NA-PAUSA — ESTRUTURA | Não. A pausa do template pode absorver saída em dia cujo DNA não contém pausa. | Comp. 11: 3 colabs/3 dias, recorte de 442 colabs e 5.089 dias, S0b de 27/11 (`BACKLOG.md:2358`). Frota integral [nao verificado]. | [nao verificado] | [nao verificado] | No pareador, respeitando o DNA do dia. Peça padrão: fonte única. | MEDIR | MOTOR-LE-O-TURNO, candidata pelo escopo. Dona formal [nao verificado]. | `app/ponto/turnos.py:1217-1225`, `:1363-1382`, `app/ponto/tests/test_inventario_escala.py:424-448`, `app/docs/BACKLOG.md:2538` |
| 2405 | INVENTARIO-CLASSES-SEM-OBRA-T2 — ESTRUTURA | ESC-12 persiste. AUS-03 já encaminhada ao DP. CMP-14 conserva cálculo semanal após desligamento. | AUS-03: 9 colabs/20 dias, sombra de 13/12 (`BACKLOG.md:2359`). ESC-12/CMP-14 integrais [nao verificado]. | ESC-12: caso de 240 min. Totais [nao verificado]. | [nao verificado] | Pareador pelo DNA, precedência folga/ausência e vigência antes do DSR. Peças padrão: fonte única e validação de vigência. | MEDIR | ESC-12: mesma candidata da 2358. AUS-03: lista DP. CMP-14: dona [nao verificado]. | `app/docs/FILA.md:19`, `:21`, `:24`, `app/escala/utils.py:1274-1284`, `app/ponto/motor_calculo_v2.py:3756-3780`, `app/folha/tests/test_inventario_competencia.py:556-581` |
| 2410 | RELAVRA-11-DOS-50 — ESTRUTURA | Parcial. Foto mensal existente. Falta a cobertura de DiaPago e a reversão demonstrada na porta desta cópia. | 47 autorizados para apply condicionado (`BACKLOG.md:2410`). Apply e afetados atuais [nao verificado]. | Abono 52.146→168.246 registrado no laudo. Delta causal atual [nao verificado]. | [nao verificado] | Na foto da própria relavratura. Peça padrão: snapshot e rollback. | MEDIR | O196 / RELAVRA-11-DOS-50 | `app/ponto/management/commands/recalcular_fechamento.py:57-72`, `:130-151`, `app/ponto/services/dia_pago.py:394-395`, `app/docs/BACKLOG.md:1647`, `app/docs/RELATO-ARQUIVO.md:45766`, `:45777` |
| 2416 | E4D-CONTRATO-ATO-FUTURO — ESTRUTURA | Parcial. Compensação temporal declarada, leitores com horizontes diferentes e criação sem PK admitida. | [nao verificado]. Zero atos futuros na sombra de 22/11 (`BACKLOG.md:2416`). | [nao verificado] | [nao verificado] | Na porta do ato, conforme a decisão sobre admitir ato futuro [nao verificado]. Peça padrão: Clock Injection. | MEDIR | E4D-PROJECAO-UM-ESCRITOR | `app/chamados/models.py:4954-4957`, `:5023-5051`, `:5227-5258`, `app/chamados/services/tarefa_do_dia.py:415`, `app/docs/BACKLOG.md:2414` |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA — ESTRUTURA | Não. Invalida previsto de todas as competências do colaborador. A exportação pode voltar à grade viva. | 6 FM da comp. 10, sombra de 21/11 (`BACKLOG.md:2475`). Colabs estratificados [nao verificado]. | [nao verificado] | Alteração gravada na sombra. TXT errado [nao verificado]. | Na invalidação existente, respeitando a guarda. Peça padrão: invalidação de snapshot. | MEDIR | COMPETENCIA-PAGA-UM-JUIZ | `app/escala/signals.py:137-146`, `app/ponto/services/fechamento.py:2019-2025`, `app/folha/export.py:1218-1224`, `:1266-1284`, `app/docs/LEIS.md:161` |
| 2512 | PORTA-EXPORT-FOTO-NAO-INVALIDA — ESTRUTURA | Não. Carimbo de hoje e tentativa concluída podem autorizar a porta após alteração dos insumos. | [nao verificado] | [nao verificado] | [nao verificado] | Na própria porta de exportação. Peça padrão: invalidação de cache e conferência de frescor. | MEDIR | PORTA-MEDE-A-QUE-VAI-SAIR / PORTA-DO-EXPORT-SEM-BECO | `app/folha/porta_export.py:784-822`, `:1367-1407`, `:1448-1463`, `app/docs/BACKLOG.md:2514` |
| 2536 | V2-I2-FILA — ESTRUTURA, com parcela CADASTRO | Parcial. Testemunhas da porta já leem o dia da autoridade e a dobra possui escritor comum. Split cru/efetivo e esmeril pela entrada civil persistem. Feriado em dobra do 12x36 é cadastro. | 92 colabs/184 falhas no laudo de 06–07/11 (`BACKLOG.md:2536`). Classe causal integral [nao verificado]. | Dois exemplos de divergência em outubro (`BACKLOG.md:2536`). Total [nao verificado]. | [nao verificado] | Nos leitores dos juízes existentes. Cadastro `feriado_em_dobra` ao admin. Peça padrão: juiz e escritor únicos. | MEDIR | MOTOR-LE-O-TURNO, fatia DIA/B-SPLIT | `app/folha/porta_export.py:100-108`, `:555-561`, `app/ponto/motor_calculo_v2.py:1127-1144`, `:3383-3397`, `:3646-3666`, `app/ponto/services/esmeril_espelho.py:181-188`, `app/docs/BACKLOG.md:2538` |
| 2596 | E4B-FILA-OPUS-C14 — ESTRUTURA | Parcial. A recusa contempla carga exportada/limbo, a Pauta ancora na pergunta e o backfill usa data civil. Selo admite lacuna na associação do ato. | [nao verificado] | [nao verificado] | [nao verificado] | No juiz do dia e na porta de transição existentes. Peça padrão: escritor único e transação atômica. | MEDIR | FIO-E0-V4-E4B | `app/chamados/services/disputa_emissao.py:2111-2143`, `:2299-2304`, `app/chamados/services/fecho_runtime.py:118-146`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:266-283`, `app/chamados/tests/e4b_c12_ast.py:255` |

**Mesmas causas**

- **2139 + parcela B-SPLIT da 2536:** pontas brutas contra efetivas. Dona MOTOR-LE-O-TURNO (`app/docs/BACKLOG.md:2538`).
- **2137 + parcela DIA da 2536:** pertencimento do período pela data civil em vez do dia da jornada. Dona MOTOR-LE-O-TURNO (`app/docs/BACKLOG.md:2132`, `:2538`).
- **2358 + ESC-12 da 2405:** mesma absorção da saída pela pausa do template. MOTOR-LE-O-TURNO é candidata pelo escopo do pareador. Atribuição formal [nao verificado] (`app/docs/BACKLOG.md:2405`, `:2538`).
- **2079:** mesma classe da ORACULO-RECUSA-LINHA-SO-FOLGA, dona V3 (`app/docs/BACKLOG.md:1906`).
- **2410:** a lacuna da foto de DiaPago já pertence à O196 (`app/docs/BACKLOG.md:1647`).
- **2475:** mesma invalidação sem recorte das linhas ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO e FERIADO-PREVISTO-EM-SEM-RECORTE (`app/docs/BACKLOG.md:1511`, `:2236`).

**Sondas necessárias**

Todas com filtro exclusivamente causal, universo integral, FP=0, FN=0 e repetição sem ajuste na competência anterior. Contar colaboradores distintos, dias e minutos por rubrica e competência. A comparação com o TXT deve usar a autoridade `txt_vigente_x_gravado`, conferindo os insumos vigentes quando ocorreu a exportação (`app/docs/CORTES.md:724`, `app/folha/export.py:743`). Resultado das sondas [nao verificado].

**S1 — Grade, motor, lavratura e exportação.** Uma passagem pelo `universo_da_competencia` e pelos FM gravados de todas as empresas, comps. 12/11, 11/10 e períodos históricos apontados com suas anteriores. Motor e operações de escrita exclusivamente na sombra (`app/ponto/services/fechamento.py:505`, `:648`, `app/ponto/services/espelho.py:1029`).

- **2079:** `rubricas_por_dia` vazio seguido de recusa real da porta. Contar recusas, DiaPago ausente/antigo e diferenças de rubricas (`app/ponto/calculador/alimentacao.py:533-545`, `app/ponto/services/dia_pago.py:344-353`).
- **2137 e 2536:** comparar o dia produzido pelo juiz do turno com o mapa do motor, esmeril e testemunhas. Filtrar divergência efetiva de dia, recorte L-084, dobra e rubricas. Contar também falhas de lavratura e verificar os resíduos restantes da fila (`app/ponto/motor_calculo_v2.py:987-998`, `:2663`, `app/ponto/services/esmeril_espelho.py:181-188`).
- **2139 e 2536:** pares com HE positiva e pontas efetivas diferentes das brutas, cujo split diverge. Medir HE noturna pela função real `he_noturna` (`app/ponto/motor_calculo_v2.py:430`, `:1127-1144`, `app/ponto/calculador/alimentacao.py:118-125`).
- **2141:** 12x36 com pausa gozada entre pares da mesma jornada e intra apurada inferior à pausa devida. Medir diferença de intra e dobra (`app/ponto/motor_calculo_v2.py:3072-3092`).
- **2151:** todos os tipos e células vigentes, marcos invertidos ou jornada prevista superior a 24 h. Conferir `TipoEscala.clean` e `derivar_veredito`, listar cadastro inválido e medir o efeito nas comps. 06–12 (`app/escala/models.py:645-669`, `:1782`).
- **2155:** todos os pares intermitentes, contar separadamente duração entre 24 e 26 h e pares acima do teto efetivamente admitidos. A primeira faixa tem cobertura pela escolha vigente de 26 h (`app/ponto/turnos.py:1440-1459`, `app/docs/CORTES.md:721`).
- **2358 e 2405:** ESC-12 com DNA sem pausa e saída absorvida pelo template. AUS-03 com folga transformada em ausência. CMP-14 com semana posterior ao desligamento produzindo DSR positivo (`app/ponto/turnos.py:1363-1382`, `app/escala/utils.py:1274-1284`, `app/ponto/motor_calculo_v2.py:3756-3780`).
- **2410:** executar a relavratura em transação desfeita, comparando a foto real, FM e ambas as versões de DiaPago antes e depois. Contar colaboradores/dias alterados sem cobertura da foto, diferenças de minutos e identidade do TXT, comps. 11/10 (`app/ponto/management/commands/recalcular_fechamento.py:57-72`, `app/ponto/services/dia_pago.py:394-395`).
- **2475 e 2512:** confrontar alteração causal dos insumos após snapshot/carimbo com `prontidao`, `estado_da_porta` e nova medição real. Contar FM invalidados, liberações indevidas e diferenças de rubricas, inclusive comps. 10/09 (`app/folha/export.py:1202`, `app/ponto/services/fechamento.py:2019`, `app/folha/porta_export.py:374`, `:1367`).

**S2 — Trilhas, chamados, atos e materialização.** Universo de todos os dias-colab, regularizações, perguntas e atos das competências 12/11, 11/10 e 09/08, acrescentando 08/07 e 06/05 para o estoque histórico informado. Consultas em leitura na produção. Reexecução de atos e cálculo somente na sombra.

- **2091:** confrontar a vigência reconstruível de `LogAuditoria` com `isento_ponto` atual e o resultado de `classificar_dia`. Contar mudanças de veredito/cobrança e minutos. Trilha insuficiente fica indeterminada (`app/core/models.py:285-307`, `app/ponto/supra_juiz.py:227-246`).
- **2135:** regularizações confirmadas e itens materializados, existência da Batida, natureza institucional inferida, competência entregue e guarda. Conferir Pauta e simular materialização pela porta real. Incluir o estoque lateral de 27 itens sem batida registrado em 25/11 (`app/docs/BACKLOG.md:2135`, `app/chamados/services/regularizacao_ext.py:37`, `app/ponto/janelas.py:87-104`).
- **2163 e 2170:** reconstituir o estado anterior ao ato, comparar a resposta de validar com a prova de Batida e a aceitação do Resolver com a oferta real. Contar sucessos sem aplicação, encerramentos indevidos e POSTs aceitos sem oferta (`app/chamados/services/validacao.py:705`, `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`).
- **2416 e 2596:** `DecisaoPergunta.leitura` com os horizontes reais, `tarefa_do_dia` e `reabrir_credor_de_pergunta_viva(executar=False)`. Filtrar atos futuros com divergência, data civil diferente do dia do turno, recusas e Pautas com competência divergente. Conferir também os chamadores do selo AST (`app/chamados/models.py:5023`, `app/chamados/services/tarefa_do_dia.py:1264`, `app/chamados/services/disputa_emissao.py:2082`, `app/chamados/tests/e4b_c12_ast.py:255`).

**Total por destino**

- CURADA: 0
- AVISO: 0
- LISTA AO DP: 1 (cadastro, lista do admin)
- FATIA DA OBRA DONA: 0
- MEDIR: 17
- **Total: 18 dívidas**

O total corresponde às 18 linhas da tabela. A 2155 permanece em MEDIR pela exigência de número, embora o teto vigente esteja declarado. A AUS-03 conserva o encaminhamento já registrado ao DP (`app/docs/CORTES.md:721`, `app/docs/BACKLOG.md:2359`).

## 19/12 01:59 · sessao fcd336a7cf0d · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 18 | proximo: MEDIR por estratificação causal | onde: app/docs/CORTES.md:724

As 18 dívidas têm correspondência no BACKLOG. Nenhuma medida localizada satisfaz integralmente o critério de estratificação vigente. A classificação abaixo considera a causa da dívida, conforme `app/docs/LEIS.md:124`, e a quarta pergunta da entrada de obra, conforme `app/docs/PROMPTS.md:3906`.

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2193 | [nome]-PRECEDENCIA-FERIADO-EDITADA | **ESTRUTURA.** Não. A condição do vínculo ainda prevalece sobre a célula editada. | [nao verificado] | [nao verificado] | [nao verificado] | Edição válida. Cabe migrar o leitor para a célula soberana. Peça padrão: fonte única. | MEDIR | O10-TROCA-DE-PLANTAO-ENTRA | `app/ponto/precedencia.py:358-383`, `app/ponto/portas/celula.py:750-758`, `app/docs/BACKLOG.md:2785` |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | **ESTRUTURA.** Não. Tipo desconhecido ainda recebe `atestado`. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, parcialmente. Validar catálogo na porta existente e aplicar a recusa nomeada já declarada. Peça padrão: conjunto fechado de valores. | MEDIR | LASTRO | `app/ponto/precedencia.py:52-79`, `app/ponto/views_tipos_ausencia.py:57-97`, `app/docs/PROMPTS.md:2126`, `app/docs/BACKLOG.md:2254` |
| 2830 | FAIXA-NO-CADASTRO | **ESTRUTURA.** Não. Cadastro continua sem faixa e o mapa permanece fixo. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, pelo campo de cadastro já deliberado. Peça padrão: fonte única e escolhas fechadas. | MEDIR | LASTRO, etapa FAIXA-NO-CADASTRO | `app/ponto/models.py:567-615`, `app/ponto/precedencia.py:52-79`, `app/docs/BACKLOG.md:2830` |
| 1706 | CARIMBO-SEM-VIGENCIA | **ESTRUTURA.** Não. A impressão considera a classe do vínculo trabalhista, mas omite a vigência da escala. | [nao verificado] | [nao verificado] | [nao verificado] | Uma alteração válida de vigência pode deixar o carimbo vencido. Peça padrão: bitemporal e projeção reconstruível. | MEDIR | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 | `app/ponto/services/cartorio.py:500-514,584-587,1631-1658`, `app/escala/services/leitor_celula.py:38-63`, `app/docs/BACKLOG.md:1703` |
| 2699 | B5-F4-DONA-DO-PROTESTO | **ESTRUTURA.** Não. A impressão omite a identidade da cobertura e o backfill pode trocar a FK sem rejulgar. | [nao verificado] | [nao verificado] | [nao verificado] | A troca pode ser legítima. Cabe na porta existente. Peça padrão: escritor único e reprocessamento. | MEDIR | B5 F4 | `app/ponto/services/cartorio.py:500-514`, `app/ponto/portas/celula.py:1856-1876`, `app/docs/BACKLOG.md:2699` |
| 2844 | TIPO-ATA-12-CHAVES-B | **ESTRUTURA.** Parcial. Ainda existem chaves que guardam horas de fatos sem instante. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe no escritor da ata. Peça padrão: tipo soma e Expand-Contract, já deliberados. | MEDIR | TIPO-NA-FONTE | `app/ponto/services/cartorio.py:744-780`, `app/docs/GLOSSARIO.md:19,34`, `app/docs/BACKLOG.md:2844` |
| 2700 | GUARDA-09-TODO-ESCRITOR | **ESTRUTURA.** Parcial. `retratar_exportada` consulta a guarda. A apuração histórica de furo ainda grava por outra porta. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe aplicar a guarda existente nas portas da classe, considerando a exceção histórica declarada. Peça padrão: Policy Enforcement Point. | MEDIR | GUARDA-09-TODO-ESCRITOR | `app/ponto/services/dia_pago.py:480-490,636-647,684-719`, `app/docs/BACKLOG.md:2700` |
| 2799 | H12H06-B-FILA-OPUS | **ESTRUTURA residual.** Teto temporal e invalidação do fim já tratados. Predicado repetido permanece. Divergência efetiva [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe conferir a projeção e o escritor existente. Peça padrão: CQRS. | MEDIR | LEI-H12H06-B-A | `app/ponto/services/ausencia.py:181-232,1929-1943`, `app/ponto/services/efeito_ausencia.py:48,55`, `app/ponto/services/credito_parcial.py:30`, `app/ponto/services/fechamento.py:931`, `app/docs/BACKLOG.md:2108` |
| 2266 | FOLHA-JULGA-DIA-ORFAO-COL741 | **ESTRUTURA.** A folha contempla horas órfãs de vínculo parcial pela regra declarada da O85. O espelho apura as fatias cobertas. A ausência do vínculo, isoladamente, é CADASTRO. | [nao verificado] | [nao verificado] | [nao verificado] | Cadastro insuficiente vai ao admin. A divergência entre leitores pertence à projeção. Peça padrão: fonte única. | MEDIR | TELA-MENOR-QUE-O-GRAVADO | `app/ponto/services/fechamento.py:1007-1084`, `app/ponto/services/espelho.py:1220-1226`, `app/docs/BACKLOG.md:1813` |
| 2241 | PONTA-ACHADOS-OPUS-V4 | **ESTRUTURA.** Limite atual aplicado ao evento antigo; candidato à emissão exige dia trabalhado; retorno 2 ainda existe. Concorrência exige medida. A documentação do evento não morto continua divergente. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso na alteração do limite pode resolver parte cadastral. Emissão, consumo e concorrência pertencem ao fluxo existente. Peça padrão: Timeout/Deadline Event. | MEDIR | PONTA-PEQUENA-NA-BORDA | `app/ponto/services/ponta_pequena.py:12,83-117`, `app/ponto/services/vigia_de_hora.py:23-32,88-125`, `app/ponto/management/commands/recusar_ponta_pequena.py:66-77,128-129`, `app/chamados/reconciliador.py:1545-1637` |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | **ESTRUTURA.** Reabertura continua alcançável por `on_commit`, materialização e escritor da pergunta sem consulta à K6 nesses trechos. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe nas portas existentes. Peça padrão: Policy Enforcement Point. | MEDIR | K6-SITIOS-FORA-DO-CARTORIO | `app/ponto/signals.py:289-311`, `app/chamados/services/materializacao.py:1375-1397`, `app/chamados/models.py:2672-2691`, `app/docs/PROMPTS.md:3035` |
| 2195 | [nome]-VIEW-EMPRESAS-VISIVEIS | **ESTRUTURA.** A view consulta o colaborador sem restringi-lo a `empresas_visiveis`. O drawer apresenta a mesma lacuna. Alcance efetivo [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, validação de escopo nas próprias views. Peça padrão: Policy Enforcement Point. | MEDIR | [nome]-FERIADO-PELA-TELA | `app/ponto/views.py:3702-3736`, `app/colaboradores/views.py:3105-3111`, `app/colaboradores/queries.py:78-87`, `app/docs/BACKLOG.md:2175` |
| 1549 | O67b | **ESTRUTURA residual.** Item 6 parcialmente curado pela O156. Composição distinta do badge tem escolha declarada. Restam divergências efetivas, HE (7), atribuição de jornada (8) e rótulo do efeito do atestado (9). | [nao verificado] | [nao verificado] | [nao verificado] | Cabe nos leitores e na tradução do efeito real. Peça padrão: projeção única. | MEDIR | O67b, família E3/O65; O156 para o rodapé | `app/relatorios/pdf_espelho.py:448,467,615-620,696-706`, `app/relatorios/cartao_pela_celula.py:89-106`, `app/ponto/services/dia_decidido.py:398-407,485`, `app/docs/BACKLOG.md:1549,1605` |
| 2782 | PWA-FILA-OFFLINE-400 | **ESTRUTURA.** IndexedDB já guarda batidas offline. HTTP 400 apaga a pendência; HTTP 5xx online na v2 pode encerrar sem enfileirar. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, nas duas rotinas existentes de envio e sincronização. Peça padrão: fila durável e desfecho visível. | MEDIR | PWA-FILA-OFFLINE / PWA-SYNC-NAO-DIZ-STATUS | `app/static/pwa.js:107-125,166-175`, `app/templates/ponto/bater_ponto_v2.html:366-381`, `app/docs/BACKLOG.md:2298,2629,2782` |
| 2692 | TRIAGEM-OFFLINE-SEM-CAMERA | **ESTRUTURA.** Online libera sem câmera; offline pode retirar o botão que possibilita registrar a batida. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, na admissibilidade das cascas existentes. Peça padrão: escritor único, conforme L-030. | MEDIR | BO-0611-05-RESTO-DA-CLASSE | `app/templates/ponto/triagem/apto.html:159-163,252-256,280`, `app/ponto/registro_batida.py:110`, `app/docs/LEIS.md:78`, `app/docs/BACKLOG.md:2691-2692` |
| 2718 | TRIAGEM-OFFLINE-FILA | **ESTRUTURA.** Sincronização omite precisão, gap e instante corrigido. O texto de selfie obrigatória persiste. Onboarding já possui alternativa de captura. Dependência alegada da foto online em `pwa.js` [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, no transporte e na admissibilidade existentes. Peça padrão: fila durável e escritor único. | MEDIR | BO-0611-05-RESTO-DA-CLASSE / PWA-FILA-OFFLINE | `app/static/pwa.js:114-117,145-158`, `app/templates/ponto/triagem/apto.html:124,228-255`, `app/templates/core/onboarding.html:152-181` |
| 1930 | ATA-X-TURNO-PAUSA | **ESTRUTURA.** Alinhamento ainda pode retirar batida de marco ocupado pelo papel atribuído. A classe L-084 está deliberada. | [nao verificado] | [nao verificado] | [nao verificado] | Cabe no leitor da resposta do juiz de turno. Cadastro divergente já tem aviso próprio. Peça padrão: fonte única. | MEDIR | ATA-X-TURNO-PAUSA | `app/escala/utils.py:599-605,645`, `app/ponto/juiz_batida.py:225`, `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/docs/BACKLOG.md:1930` |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | **ESTRUTURA.** Restam leitores que selecionam pelo ativo de hoje. `regen_exportada` já consulta a cobertura declarada. | [nao verificado] | [nao verificado] | [nao verificado] | Validação de vigência resolve a parte CADASTRO. Os leitores remanescentes precisam consultar a juíza existente. Peça padrão: fonte única e bitemporal. | MEDIR | O137-ESCALA | `app/ponto/services/espelho.py:46,213`, `app/ponto/services/faltas_de_hoje.py:35`, `app/ponto/turnos.py:2552,2571`, `app/ponto/portas/regen_exportada.py:226-250`, `app/api/views.py:577-584,661` |

### Causas compartilhadas

| Dívidas | Causa comum | Dona |
|---|---|---|
| 2254 e 2830 | Descompasso entre catálogo de ausências e mapa de precedência. | LASTRO, com a etapa posterior FAIXA-NO-CADASTRO. `app/ponto/precedencia.py:52-79`, `app/docs/BACKLOG.md:2254,2830` |
| 1706 e 2699 | Impressão de insumos incompleta, permitindo conservar julgamento de insumo anterior. | CONTRATOS-RESTANTES para vigência; B5 F4 para identidade da cobertura. `app/ponto/services/cartorio.py:500-514,1631-1658` |
| 2700 e 1522 | Escritores fora da aplicação da K6, com escopos registrados distintos. | GUARDA-09-TODO-ESCRITOR e K6-SITIOS-FORA-DO-CARTORIO, respectivamente. `app/docs/BACKLOG.md:1522,2700` |
| 2692 e 2718 | Admissibilidade divergente entre as cascas. | BO-0611-05-RESTO-DA-CLASSE. `app/docs/BACKLOG.md:2691-2692` |
| 2782 e 2718 | Perda de informação no fluxo de transporte offline. | PWA-FILA-OFFLINE e o complemento PWA-SYNC-NAO-DIZ-STATUS. `app/static/pwa.js:114-175`, `app/docs/BACKLOG.md:2298,2629` |

A falta de vínculo, a ausência parcial sem período e a escala que não descreve a realidade pertencem à lista do admin quando classificadas como CADASTRO pelo juiz existente. As dívidas estruturais correspondentes são as divergências dos leitores ou escritores. `app/ponto/management/commands/e6_oraculo.py:53-108`, `app/ponto/supra_juiz.py:435-441`, `app/docs/LEIS.md:124`.

### Medidas anteriores aproveitáveis como histórico

- **2193.** Pré-desenho de 19/11 registrou zero células editadas na classe e dois sítios leitores. Falta comprovação pela estratificação atual. `app/docs/BACKLOG.md:2785`.
- **2266.** O caso registrado em 18/11 aponta 718 minutos em um dia órfão. O laudo de 19/10 da obra dona, com 269,57 horas em nove colaboradores, corresponde integralmente a folga trabalhada sem escala certa. `app/docs/BACKLOG.md:2263,2266,1813`.
- **1930.** Sombra de 27/10, 122 dias-colaborador e 40 colaboradores. O próprio registro invalida o DIFF de 08/11 como impacto. `app/docs/BACKLOG.md:1930`.
- **1549.** O156 registra em 18/12 smoke de 48 cartões das competências 09 e 11, com zero divergências de rodapé, além do contador histórico `cartao_x_fechamento_total` de 325/520. `app/docs/BACKLOG.md:1605`.
- **2782.** PWA-FILA-OFFLINE registra na competência 11 zero de 876 batidas PWA com atraso superior a uma hora. A obra PWA-SYNC-NAO-DIZ-STATUS encerrou em 13/12 com quatro colaboradores medidos na sombra. `app/docs/BACKLOG.md:2298,2629`.

A validade desses números para as causas específicas desta peneira permanece [nao verificado], conforme `app/docs/CORTES.md:724`.

### Sondas necessárias

**Régua comum.** Competências de 2026, janela real por empresa (`app/ponto/janelas.py:66`), universo integral do escritor (`app/ponto/services/fechamento.py:505`), filtro por atributo causal e validação contra a função real no universo inteiro, com FP=0 e FN=0, repetida na competência anterior. Contar colaboradores distintos, dias e minutos divergentes por rubrica. Para dinheiro, usar `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, calcular_devido=True)` na sombra e confrontar o TXT vigente por `competencia_entregue`, `montar_linhas_export` e `diff_de_linhas`. `app/docs/CORTES.md:724`, `app/ponto/services/fechamento.py:648-673`, `app/folha/export.py:668,802`, `app/folha/services/vigia_txt.py:120`. Atribuir divergência à causa antes de declarar exportação errada, conforme `app/docs/LEIS.md:160`.

**S1 — Uma carga da frota mensal, células, atas, vínculos, ausências e batidas**, com os seguintes filtros sobre o mesmo universo:

- **2193, 2254, 2830 — 12/11.** `fatos_do_periodo` e `faixa_de` (`app/ponto/precedencia.py:259,76`): célula editada para trabalho em feriado ainda classificada como feriado; tipos ativos e efetivamente incidentes fora do mapa de faixas. Contar tipos, dias, colaboradores e efeitos divergentes. Leitura; efeito monetário pelo recálculo na sombra, condicionado à faixa declarada.
- **1706, 2699, 2844 — 12/11; também 10/09 para vigência.** `impressao_insumos`, `julgar_colab` e `julgar_celula` (`app/ponto/services/cartorio.py:500,1006,2397`): vigência alterada após lavra, identidade de cobertura alterada com impressão igual, chave de fato sem instante válido. Contar carimbos indevidamente conservados, protestos, chaves, colaboradores e minutos. Leitura de estoque e trilha; relavra normal e forçada na sombra. Histórico insuficiente de alterações fica [nao verificado].
- **2799 — 06/05, 12/11 e competências futuras carimbadas com suas anteriores.** `recalcular_fechamento_mes` e o juiz da cobertura parcial (`app/ponto/services/fechamento.py:648`, `app/ponto/turnos.py:2673-2689`): derivação futura indevida, ausência com fim rederivado, divergência efetiva do predicado pago/parcial e universo ausente do retorno. Contar linhas futuras, colaboradores omitidos, dias e minutos. Sombra.
- **2266 — 11/10 e 12/11.** Motor do fechamento e autoridade do espelho (`app/ponto/services/fechamento.py:1045-1084`, `app/ponto/services/espelho.py:1029,1220`): batida em dia descoberto dentro de janela com vínculo parcial. Comparar minutos falados e pagos e classificar pelo dono real. Sombra.
- **1549, 1930 — 09/08, 10/09 e 12/11.** `_coletar_dados_espelho`, `_build_story`, `dia_das_batidas`, `periodos_do_dia` e `_alinhar_por_papel` (`app/relatorios/pdf_espelho.py:176,363`, `app/ponto/turnos.py:3027`, `app/ponto/juiz_batida.py:225`, `app/escala/utils.py:524,599`): divergência efetiva de mesma rubrica descontada a composição declarada; HE e batida atribuídas ao dia divergente do juiz; pausa fechada desalojada; rótulo de abono incompatível com efeito real. Contar cartões, furos espúrios, colaboradores e minutos por classe. Sombra.
- **1941 — 10/09 e 12/11.** `vinculo_do_dia` confrontado com `piso_visual`, `resumo_escala`, `faltas_de_hoje_sem_cobranca` e `proximo_tipo_de` (`app/escala/alimentacao.py:240`, `app/ponto/services/espelho.py:17,204`, `app/ponto/services/faltas_de_hoje.py:14`, `app/ponto/turnos.py:2538`): ativo de hoje diferente do vínculo válido com resposta efetivamente divergente. Contar sítios, dias, colaboradores, tipos e minutos alterados. Leitura dos leitores; motor e TXT na sombra.
- **2241 — 11/10 e 12/11.** `motivo_de_nao_decidir`, `minutos_do_dia`, `decidir_dias` e a porta `recusar_ponta_pequena` (`app/ponto/services/ponta_pequena.py:39,65,83`, `app/ponto/portas/he.py:317`): mudança do limite após emissão, folga com batida sem evento, evento não morto e falhas transitórias. Contar eventos, colaboradores, dias e minutos; leitura do estoque, consumo e concorrência na sombra.

**S2 — K6, universo integral de atos sobre competências entregues — 2700 e 1522.** Comp. 09/08 para a guarda específica; demais entregues e respectivas anteriores para reabertura. `competencia_entregue` e `empresas_com_competencia_guardada` (`app/folha/export.py:668`, `app/ponto/services/fechamento.py:1932`), confrontadas com `apurar_furo_da_exportada` e materialização (`app/ponto/services/dia_pago.py:684`, `app/chamados/services/materializacao.py:1375`). Filtrar atos posteriores à entrega que efetivamente ultrapassaram a guarda aplicável; contar atas, reaberturas, colaboradores e minutos/rubricas afetados. Leitura da trilha; portas de escrita somente na sombra.

**S3 — Escopo das views — 2195.** Comp. 11/10 e 12/11, todas as empresas, colaboradores, permissões e portas irmãs. Comparar decisões das views com `empresas_visiveis` (`app/ponto/views.py:3702`, `app/colaboradores/views.py:3105`, `app/colaboradores/queries.py:78`). Filtrar atos aceitos fora do escopo; contar acessos, colaboradores, dias alterados e eventual impacto em minutos. Leitura da trilha disponível; chamadas mutantes na sombra.

**S4 — Uma sonda das tentativas de captura e envio nas duas cascas PWA — 2782, 2692, 2718.** Comp. 11/10 e 12/11. Fluxos reais `registrarBatidaOffline`, `sincronizarBatidas`, `v2Confirmar`, `handleBatida`, `abrirCameraOffline` e porta da API (`app/static/pwa.js:107,126`, `app/templates/ponto/bater_ponto_v2.html:351`, `app/templates/ponto/triagem/apto.html:210,242`, `app/api/views.py:395,661`). Filtrar 400 descartado, 5xx sem fila, câmera falha com botão morto e metadados presentes na captura omitidos no envio. Contar tentativas, perdas, duplicatas, colaboradores e minutos pelo escritor mensal. Leitura do estoque de batidas e replay na sombra. Tentativas perdidas antes do POST ou apagadas da fila carecem de testemunha completa; incidência histórica e FP/FN zero permanecem [nao verificado]. `app/static/pwa.js:166-175`, `app/ponto/models.py:60-84`.

### Total por destino

| Destino | Dívidas |
|---|---:|
| CURADA | 0 |
| AVISO | 0 |
| LISTA AO DP | 0 |
| FATIA DA OBRA DONA | 0 |
| MEDIR | **18** |
| **Total** | **18** |

Fechamento pelo critério de `app/docs/CORTES.md:724` e pelas 18 linhas do lote entre `app/docs/BACKLOG.md:1522-2844`. Há subitens já curados ou declarados, identificados na tabela. A medida residual de cada dívida continua pendente.

## 19/12 01:57 · sessao 268a2a785e00 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: publicar a recusa L-084 e executar o RED | onde: app/ponto/motor_calculo_v2.py:1794

## 1. Caminho exato

**A hipótese se confirma. A main contém a mesma omissão**, por comparação estática com a cópia `4ea9994d6e272b6169e201bd7d62ab7453954866`. (`motor_calculo_v2.py:1791-1803`; main:1746-1758).

O caminho nas duas datas é:

1. O teste usa a família 12x36, previsto de 440 minutos e janela ativa. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:22-42,260-267`).
2. `_cadastro_nao_descreve` reconhece as duas pontas a 280 minutos dos respectivos marcos, acima do corte de 180 minutos. (`app/ponto/motor_calculo_v2.py:1791-1794,2289-2292`).
3. O primeiro ramo registra o dia em `_janela_fora_por_l084` e retorna `None`. A publicação existente no segundo ramo fica inalcançada. (`app/ponto/motor_calculo_v2.py:1799-1803,1835-1858`).
4. `_julgar_pontualidade` encontra a saída às 18:20, a 20 minutos do início da pausa e a 280 minutos da saída cadastrada. A guarda elimina `hora_prev_saida`. (`app/ponto/motor_calculo_v2.py:2515-2520`).
5. `aplicar_tolerancia` recebe `_de=-280` e `_ds=None`. O predicado L-084 falha, os descontos ficam zerados e a lista permanece vazia. (`app/ponto/motor_calculo_v2.py:2313-2353,2560,2626,3192`).

Na main, esses mesmos passos estão em `app/ponto/motor_calculo_v2.py:1746-1758,2184-2202,2223-2263,2425-2430,2470,3013`.

A obra passou a transportar o marcador L-084 ao juiz para conservar a valoração financeira. O carimbo `l084_publicada` lê `_janela_fora_por_l084`, independentemente da publicação efetiva na lista. (`app/ponto/motor_calculo_v2.py:2146,2991`; `app/ponto/juiz_batida.py:860-861`).

Execução da main [nao verificado].

## 2. Lei escrita

| Dispositivo | Texto literal relevante |
|---|---|
| L-084 | “o dia vai para **CADASTRO x REALIDADE** com o horario real ao lado do cadastrado” — `app/docs/LEIS.md:118` |
| L-040 | “uma so lista de ‘o cadastro diz uma coisa e o ponto mostra outra’” — `app/docs/LEIS.md:90` |
| L-097 | “Fora do teto (>60 min) o dia conta do marco **e** entra na lista CADASTRO x REALIDADE.” — `app/docs/LEIS.md:117` |

**Há ainda um corte específico para este caso**, posterior ao aval x_3, registrado em `app/docs/PROMPTS.md:3996`:

> INTERVALO-PERGUNTA-A-L084-1812-1145 [...] vale o resultado da main e o dia vai a CADASTRO x REALIDADE; col1023 06/11 e 12/11 iguais a main

O corte posterior da refatoração mantém expressamente os casos L-084 e col1023 no contrato da INTERVALO. (`app/docs/CORTES.md:767`).

Portanto, a publicação é uma entrega expressamente exigida pela lei e pelo aval da obra. (`app/docs/LEIS.md:118`; `app/docs/PROMPTS.md:3996`).

## 3. Dinheiro e admin

**Dinheiro.** A ausência da publicação não altera diretamente a valoração deste caso. A janela preserva as batidas e a base da HE fica `None`. (`app/ponto/motor_calculo_v2.py:1920-1922,1972-1974,2032-2037`).

| Campo | Resultado esperado nas duas datas |
|---|---:|
| Trabalhado | 500 min |
| Intrajornada indenizada | 60 min |
| HE50 | 0 min |
| Noturno | 0 min |

Os valores são cobrados por `conferir_main`, que passa antes da falha registrada no x_1. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:231-267`). O cálculo financeiro efetivo de produção permanece [nao verificado].

**Admin.** A omissão deixa muda a C12:

- A lavra extrai exclusivamente os itens publicados em `resultado.dias_cadastro_x_realidade`. (`app/ponto/services/cxr_na_lista.py:78-99`).
- A tela formata essa lavra como C12. (`app/escala/services/cadastro_realidade.py:447-469`).
- C9 e C10 têm predicados próprios. As assinaturas A são agregadas por colaborador, sem identificação do dia. (`app/escala/services/cadastro_realidade.py:431-445,473-489,1141-1148`).
- `pontas_do_relato` depende de publicação existente da janela de HE. (`app/ponto/janela_he.py:343-372`).

Nenhuma dessas portas recupera obrigatoriamente o dia omitido pela L-084. A ocorrência de outra classe independente nas duas datas está [nao verificado].

Há também possível repercussão no dono da divergência, pois o oráculo utiliza a presença em CxR para distinguir CADASTRO de ESTRUTURA. (`app/ponto/management/commands/e6_oraculo.py:99-111,163-172`).

## 4. ENTRADA-DE-OBRA

**(1) Já faz?** O motor reconhece a L-084 e possui um publicador para ela, mas o primeiro ramo retorna antes de publicar. (`app/ponto/motor_calculo_v2.py:1794-1803,1835-1858`).

**(2) Quanto afeta?** Dois dias de um caso reproduzido no teste. O número de colaboradores e dias afetados na frota permanece [nao verificado]. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260-267`).

### Sonda proposta, sem execução

Usa a mesma porta da lavra C12, captura todas as instâncias reais do motor e conta a diferença de conjuntos. Isso é necessário porque a autoridade devolve em `.motor` somente a última fatia. (`app/ponto/services/cxr_na_lista.py:62-99`; `app/ponto/services/espelho.py:1051,1169,1221-1256,1300`).

```python
import datetime as dt
from collections import Counter
from unittest.mock import patch

from django.conf import settings
from django.db import connection
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core import regua_cct
from ponto.janelas import janela_fechamento
from ponto.models import Batida
from ponto.services.espelho import espelho_do_colab

assert settings.SETTINGS_MODULE == "config.settings.sombra"
assert connection.schema_name == "juliani"

with connection.cursor() as cursor:
    cursor.execute("SHOW transaction_read_only")
    assert cursor.fetchone()[0] == "on"

agora = timezone.now()
hoje = timezone.localtime(agora).date()
fabrica = regua_cct.get_motor_cct
falhas = Counter()

for mes in (10, 11, 12):
    recusados = set()
    omitidos = set()
    universo = set()

    for emp in Empresa.objects.all().order_by("pk"):
        ini, fim = janela_fechamento(mes, 2026, emp)

        lo = timezone.make_aware(
            dt.datetime.combine(ini, dt.time.min)
        )
        hi = timezone.make_aware(
            dt.datetime.combine(
                fim + dt.timedelta(days=1), dt.time.min
            )
        )

        ids = set(Batida.objects.filter(
            timestamp__gte=lo,
            timestamp__lt=hi,
            colaborador__empresa_id=emp.pk,
        ).order_by().values_list("colaborador_id", flat=True))

        universo.update(ids)

        for pk in sorted(ids):
            motores = []

            def registrar(*args, **kwargs):
                motor = fabrica(*args, **kwargs)
                motores.append(motor)
                return motor

            try:
                c = Colaborador._base_manager.select_related(
                    "empresa"
                ).get(pk=pk)

                with patch.object(
                    regua_cct, "get_motor_cct",
                    side_effect=registrar,
                ):
                    r = espelho_do_colab(
                        c, hoje, ini, fim, agora=agora
                    )["resultado"]

                fora = {
                    d
                    for motor in motores
                    for d in getattr(
                        motor, "_janela_fora_por_l084", ()
                    )
                    if d is not None and ini <= d <= fim
                }

                publicados = { [nao verificado]
                    item.get("dia")
                    for item in r.dias_cadastro_x_realidade
                }

                recusados.update((pk, d) for d in fora)
                omitidos.update((pk, d) for d in fora - publicados) [nao verificado]

            except Exception as exc:
                falhas[(mes, type(exc).__name__)] += 1

        pares = {(pk, d) for pk, d in omitidos if pk in ids}

        print(mes, emp.pk,
              "colabs", len({pk for pk, d in pares}),
              "dias", len(pares))

    print(mes, "universo", len(universo))
    print(mes, "L084", len({pk for pk, d in recusados}),
          len(recusados))
    print(mes, "omitidos", len({pk for pk, d in omitidos}),
          len(omitidos))

print("falhas", dict(falhas))
assert not falhas, "Medicao incompleta"
```

Porta prevista para execução futura:

```bash
SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra <sonda.py>
```

A porta seleciona o banco sombra e utiliza a role de leitura. (`bin/sonda_leitura.sh:42,94,226-240`). Resultado da sonda [nao verificado].

**(3) Cabe na origem?** Sim. O primeiro ramo pode reutilizar a publicação e a deduplicação existentes para a L-084. A solução pertence à entrega já aprovada, sem abertura de outra obra. (`app/ponto/motor_calculo_v2.py:1794-1803,1841-1858`; `app/docs/PROMPTS.md:3996`; `CLAUDE.md:233-237`).

## 5. Alcance do aval

**Sim, para esta publicação.**

O COMBOIO-PELA-REGRA libera o motor dentro do escopo de cada obra. O corte de 18/12 inclui literalmente a publicação das duas datas do col1023. (`app/docs/PROMPTS.md:3700,3996`).

As quatro invariantes são atendíveis:

- **(a)** Reutilizar a decisão L-084 já tomada. (`app/ponto/motor_calculo_v2.py:1794`).
- **(b)** Publicar pelo dia do juiz, `_dia_t`. (`app/ponto/motor_calculo_v2.py:1058-1059,1764`).
- **(c)** Conservar a apuração financeira cobrada pelo teste e a regra vigente da L-031. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:231-266`; `app/docs/PROMPTS.md:3704,3715`).
- **(d)** DIFF na sombra e opus final continuam obrigatórios. (`app/docs/CORTES.md:767`).

A autorização abrange esta publicação. A HE por jornada permanece fora do escopo literal da INTERVALO. (`CLAUDE.md:31-32`; `app/docs/CORTES.md:713`).

## 6. DECISÃO

**(b) A obra publica o dia no motor. DECIDIDO PELA LEI L-084 e pelo corte INTERVALO-PERGUNTA-A-L084-1812-1145.** (`app/docs/LEIS.md:118`; `app/docs/PROMPTS.md:3996`).

Reutilizar o publicador do segundo ramo, com deduplicação por dia diante das chamadas repetidas da janela e da publicação pela pontualidade. (`app/ponto/motor_calculo_v2.py:1841-1858,2331-2348,2750,3968-3969`).

Substituir a asserção de `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:267` por:

```python
self.assertEqual(
    [
        (x["dia"], x["delta_entrada_min"], x["delta_saida_min"])
        for x in r.dias_cadastro_x_realidade
    ],
    [(dia, -280.0, 280.0)],
)
```

**Mutante:** retirar somente a publicação da primeira recusa, conservando `_janela_fora_por_l084` e o `return None`. O mutante reproduz a lista vazia do x_1 e deve derrubar a asserção após passar por `conferir_main`. (`app/ponto/motor_calculo_v2.py:1794-1803`; `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:266-267`). Execução do mutante [nao verificado].

Nenhuma pergunta de lei necessária. (`CLAUDE.md:193-203`).

Leitura somente, sem alteração de arquivos. Registro dois desvios da dieta de leitura, nas janelas `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:45-186` e `app/escala/services/cadastro_realidade.py:1-140`, que excederam o limite aproximado sem justificativa prévia.

## 19/12 01:57 · sessao b9afce7b2963 · - · - · origem=Ronald (tmux)

As seis entradas são ESTRUTURA, com destino MEDIR (LEIS.md:124, CORTES.md:724).

- 2079 — V3-ALIMENTACAO-VAZIA. Correção parcial dos dias bloqueados em `ponto/calculador/alimentacao.py:533-545`, mas permanece a recusa em `ponto/services/dia_pago.py:344-353`. Mesma causa do BACKLOG:1906, dona V3.
- 2091 — MODO-COMUM-PASSE-LIVRE-PELO-DIA. Flag atual em `core/constants.py:13-18` e `ponto/services/cartorio.py:1390-1391`, apesar da trilha temporal existente em `colaboradores/views.py:181-194`. Dona MODO-COMUM.
- 2135 — REG-EXTERNA-FATO-DE-CHAO. Inferência indevida em `ponto/registro_batida.py:203-210`, embora a porta de recálculo por evento e aviso já existam (`ponto/services/fechamento.py:2210`, `:613-624`). A lei permite materializar inclusive em exportada, respeitando a guarda (LEIS.md:161). Medição histórica no BACKLOG:2135, insuficiente para concluir impacto financeiro.
- 2137 — NOTURNO-A-ACHADOS-OPUS-V10B. Grade já lê recortes do motor (`ponto/services/espelho.py:746-762`), resta fallback civil (`ponto/motor_calculo_v2.py:2663`) e assimetria (`:1885-1898`, `:1937-1948`). Donas MOTOR-LE-O-TURNO e NOTURNO-NAO-APURADO, BACKLOG:2538 e CORTES.md:726.
- 2139 — PARTIDO-HE-NOTURNA-SAIDA-BRUTA. Split com ponta bruta (`ponto/motor_calculo_v2.py:1138-1143`) apesar de recorte efetivo (`:3190-3208`). Mesma causa do B-SPLIT da 2536, dona MOTOR-LE-O-TURNO, BACKLOG:2538.
- 2141 — INTERVALO-12X36-PAUSA-ENTRE-PARES. Intra julgada dentro do par (`ponto/motor_calculo_v2.py:3072-3092`), teste de regra ainda `expectedFailure` (`ponto/tests/test_o280_bateria_da_lei.py:1665-1677`). Dona INTERVALO, BACKLOG:2141.

As sondas consolidadas e padrões existentes foram encaminhados ao agente principal.

## 19/12 01:56 · sessao 665fb4e930b9 · - · - · origem=Ronald (tmux)

Seis dívidas verificadas. Todas têm causa ESTRUTURA e destino MEDIR, pois não há medida atual que satisfaça a FOLHA-ESTRATIFICA (app/docs/LEIS.md:124, app/docs/CORTES.md:724).

- **1549** — O67b. Rodapé curado pela O156; composição do badge declarada. Restam medir divergências reais de rubricas, HE, dia da jornada e efeito visual do atestado (app/docs/BACKLOG.md:1549,1605; app/relatorios/pdf_espelho.py:448,615–620,696–706; app/ponto/services/dia_decidido.py:398–407).
- **2782** — PWA-FILA-OFFLINE-400. Perdas possíveis por descarte de HTTP 400 e ausência de enfileiramento após HTTP 5xx (app/static/pwa.js:166–175; app/templates/ponto/bater_ponto_v2.html:366–381).
- **2692** — TRIAGEM-OFFLINE-SEM-CAMERA. Admissibilidade incoerente entre online e offline; dona BO-0611-05-RESTO-DA-CLASSE (app/templates/ponto/triagem/apto.html:159–163,252–256; app/docs/BACKLOG.md:2691–2692).
- **2718** — TRIAGEM-OFFLINE-FILA. Transporte omite precisão e instante corrigido; câmera do onboarding já tem alternativa. Dependência alegada da foto online em pwa.js [nao verificado] (app/static/pwa.js:114–117,145–158; app/templates/core/onboarding.html:152–181; app/templates/ponto/triagem/apto.html:228–235).
- **1930** — ATA-X-TURNO-PAUSA. Alinhamento pode remover marco ocupado segundo papel atribuído. Laudo histórico de 40 colaboradores e 122 dias, sem estratificação válida (app/escala/utils.py:599–605; app/docs/BACKLOG.md:1930).
- **1941** — VINCULO-DE-HOJE-FORA-DO-CENSO. Os leitores do vínculo ativo sobrevivem; regen_exportada já consulta cobertura declarada. Dona O137-ESCALA (app/ponto/services/espelho.py:46,213; app/ponto/services/faltas_de_hoje.py:35; app/ponto/turnos.py:2552,2571; app/ponto/portas/regen_exportada.py:226–250; app/docs/BACKLOG.md:1587,1941).

Sondas e provas detalhadas encaminhadas à consolidação. Colaboradores, minutos e exportação errada atuais permanecem [nao verificado].

## 19/12 01:56 · sessao 4dc123bdd58e · - · - · origem=Ronald (tmux)

Seis dívidas verificadas no código, todas com destino **MEDIR**. Os quantitativos de colaboradores, minutos e exportações erradas permanecem [nao verificado], conforme o critério de estratificação em `app/docs/CORTES.md:724`.

- **2700 e 1522** — ESTRUTURA, mesma família de contorno da K6, com escopos próprios registrados em `app/docs/BACKLOG.md:2700,1522`.
- **2799** — ESTRUTURA residual. A invalidação da projeção futura e a escrita do fim já foram corrigidas em `app/ponto/services/ausencia.py:181-232,1929-1943`.
- **2266** — ESTRUTURA na divergência dos leitores. CADASTRO quando falta vínculo. Dona TELA-MENOR-QUE-O-GRAVADO, `app/docs/BACKLOG.md:1813`.
- **2241** — ESTRUTURA na temporalidade e emissão dos eventos. `app/ponto/services/ponta_pequena.py:83-117`, `app/ponto/services/vigia_de_hora.py:23-32,88-125`.
- **2195** — ESTRUTURA na aplicação da validação de escopo das views. `app/ponto/views.py:3702-3736`, `app/colaboradores/views.py:3105-3111`.

Provas, sondas agrupáveis e padrões de mercado foram encaminhados ao agente principal.

## 19/12 01:56 · sessao 2d9fc9e009db · - · - · origem=Ronald (tmux)

As seis entradas são de causa ESTRUTURA, com destino MEDIR pela exigência de estratificação causal e repetição na competência anterior (`app/docs/LEIS.md:124`, `app/docs/CORTES.md:724`). A parcela de cadastro de V2-I2-FILA permanece na lista do admin.

| BACKLOG linha | obra | já faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---|---|---|---|---|---|---|---|---|---|
| 2410 | RELAVRA-11-DOS-50 | Parcial. Foto apenas do mensal | 47 autorizados, impacto atual [nao verificado] | [nao verificado] | [nao verificado] | Na foto da porta existente. Padrão snapshot e reversão | MEDIR | O196 | `app/ponto/management/commands/recalcular_fechamento.py:57-72,130-151`, `app/ponto/services/dia_pago.py:394`, `app/docs/BACKLOG.md:1647,2410`, `app/docs/RELATO-ARQUIVO.md:45766,45777` |
| 2416 | E4D-CONTRATO-ATO-FUTURO | Compensação declarada; leitura admite horizontes diferentes; save sem PK permitido | [nao verificado], zero atos futuros na sombra 22/11 | [nao verificado] | [nao verificado] | Porta `registrar`, após decisão sobre ato futuro. Clock Injection e relógio lógico híbrido já declarados | MEDIR | E4D-PROJECAO-UM-ESCRITOR | `app/chamados/models.py:4954-4957,5023-5051,5227-5258,5295`, `app/chamados/services/tarefa_do_dia.py:415`, `app/docs/BACKLOG.md:2414,2416` |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | Invalida todos os FM sem recorte de competência; prontidão volta à grade viva | [nao verificado], 6 FM atingidos na 10/2026, sombra 21/11 | [nao verificado] | [nao verificado] | Guarda no invalidar_previsto. Invalidação de snapshot | MEDIR | COMPETENCIA-PAGA-UM-JUIZ | `app/escala/signals.py:137-146`, `app/ponto/services/fechamento.py:2019-2025`, `app/folha/export.py:1218-1224,1266-1284`, `app/docs/BACKLOG.md:2475` |
| 2512 | PORTA-EXPORT-FOTO-NAO-INVALIDA | PRONTA pelo carimbo do dia e tentativa concluída; sem versão dos insumos | [nao verificado] | [nao verificado] | [nao verificado] | Frescor na porta existente. Invalidação por versão dos insumos, adoção [nao verificado] | MEDIR | PORTA-MEDE-A-QUE-VAI-SAIR, fatia da PORTA-DO-EXPORT-SEM-BECO | `app/folha/porta_export.py:784-822,1367-1407,1448-1463`, `app/docs/BACKLOG.md:2512-2514` |
| 2536 | V2-I2-FILA | Split com entrada crua versus ponta efetiva, esmeril por entrada civil | [nao verificado], 92 colabs/184 falhas históricas de lavratura | [nao verificado] | [nao verificado] | Leitores dos juízes existentes. Juiz único, declarado no BACKLOG | MEDIR | MOTOR-LE-O-TURNO, ESMERIL-ORACULO-NOTURNA; feriado_em_dobra 12x36 ao admin | `app/ponto/motor_calculo_v2.py:1127-1144`, `app/ponto/calculador/alimentacao.py:97,118-125`, `app/ponto/services/esmeril_espelho.py:181-188`, `app/docs/BACKLOG.md:2536,2538` |
| 2596 | E4B-FILA-OPUS-C14 | Recusa pela carga que toca exportada ou limbo, pauta pela competência da pergunta, backfill pelo civil, selo não vincula ato ao chamado | [nao verificado] | [nao verificado] | [nao verificado] | Juiz do dia e porta da transição existentes. Escritor único, transação atômica | MEDIR | E4B | `app/chamados/services/disputa_emissao.py:2111-2143,2299-2304`, `app/chamados/services/fecho_runtime.py:118-138,146`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:266-283`, `app/chamados/juizes.py:351-355`, `app/chamados/tests/e4b_c12_ast.py:255` |

**Mesmas causas:** 2410 = O196 (`BACKLOG.md:1647`). 2475 = ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO e FERIADO-PREVISTO-EM-SEM-RECORTE (`BACKLOG.md:1511,2236`). 2536 compartilha split com 2139 e dia civil com 2137 (`BACKLOG.md:2137,2139,2536,2538`).

Sondas consolidadas:

- **2410 e 2536** — sombra, `universo_da_competencia:505`, `recalcular_fechamento_mes:648` em `app/ponto/services/fechamento.py`. Comparar foto mensal e ambas versões DiaPago antes/depois da lavra, rubricas e minutos por colaborador, pontas brutas/efetivas e dia do turno. Competências 12/11 e históricos 11/10, 10/09. Comparar ao TXT gravado.
- **2475 e 2512** — universo integral da competência e FM gravados, incluindo fora do universo atual. `prontidao` (`app/folha/export.py:1202`), `invalidar_previsto` (`app/ponto/services/fechamento.py:2019`), `estado_da_porta` e `medir` (`app/folha/porta_export.py:1367,374`). Alteração causal após snapshot/carimbo, divergência de valor, colabs, minutos, TXT. Competências 12/11 e 10/09. Consulta de trilhas em leitura; invalidação e recálculo na sombra.
- **2416 e 2596** — universo integral de perguntas e atos por competência, inclusive conversas como controle. `DecisaoPergunta.leitura` (`app/chamados/models.py:5023`) com/sem agora, `tarefa_do_dia` (`app/chamados/services/tarefa_do_dia.py:1264`), `reabrir_credor_de_pergunta_viva(executar=False)` (`app/chamados/services/disputa_emissao.py:2082`). Contar atos futuros com divergência, recusas por carga exportada/limbo, divergência de dia e pautas indevidas, colabs/dias/minutos. Competências 12/11 e 11/10, entregues 09/08. Consulta em leitura, efeitos de escrita na sombra.

Todas as sondas exigem FP/FN zero e repetição do mesmo filtro causal na anterior (`app/docs/CORTES.md:724`).

Subtotal das seis: MEDIR 6.

## 19/12 01:56 · sessao 66425cbeff5d · - · - · origem=Ronald (tmux)

As seis dívidas permanecem **ESTRUTURA / MEDIR**. Valores de colaboradores, minutos e erro exportado são [nao verificado], conforme o critério de app/docs/CORTES.md:724.

| BACKLOG | Obra | Já faz? | Origem e peça padrão | Obra dona |
|---|---|---|---|---|
| 2193 | PRECEDENCIA-FERIADO-EDITADA | Não. O vínculo ainda determina a supressão, mesmo com célula editada. app/ponto/precedencia.py:358-383 | Edição válida. Célula soberana, fonte única. app/ponto/portas/celula.py:750-758; app/docs/GLOSSARIO.md:11 | O10-TROCA-DE-PLANTAO-ENTRA. app/docs/BACKLOG.md:2785 |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | Não. Tipo desconhecido recebe `atestado`. app/ponto/precedencia.py:52-79 | Validação na porta do catálogo e recusa nomeada pelo juiz existente. app/ponto/views_tipos_ausencia.py:57-97; app/docs/PROMPTS.md:2126 | CONTRATO-20-LASTRO-E-ORFAS. app/docs/BACKLOG.md:820,2254 |
| 2830 | FAIXA-NO-CADASTRO | Não. Cadastro sem campo de faixa. app/ponto/models.py:567-615 | Fonte única e escolhas fechadas, como já existe para efeito. app/ponto/models.py:577-588; app/docs/GLOSSARIO.md:11 | LASTRO, etapa FAIXA-NO-CADASTRO POS-20. app/docs/BACKLOG.md:2830 |
| 1706 | CARIMBO-SEM-VIGENCIA | Não. Classe de admissão/demissão entra na impressão; vigência da escala continua ausente. app/ponto/services/cartorio.py:500-514,584-587; app/escala/services/leitor_celula.py:38-63 | Alteração válida pode preservar hash vencido. Bitemporal e CQRS. app/ponto/services/cartorio.py:1631-1658; app/docs/GLOSSARIO.md:25,27 | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6. app/docs/BACKLOG.md:1703,1706 |
| 2699 | B5-F4-DONA-DO-PROTESTO | Não. Hash ignora identidade e backfill troca FK sem julgamento. app/ponto/services/cartorio.py:500-514; app/ponto/portas/celula.py:1856-1876 | Escritor único e reprocessamento. app/docs/GLOSSARIO.md:12,24. A parcial sem período é CADASTRO, conforme app/ponto/supra_juiz.py:435-441. | B5 F4. app/docs/BACKLOG.md:2699 |
| 2844 | TIPO-ATA-12-CHAVES-B | Não. A ata guarda luz e órfãs como horas. app/ponto/services/cartorio.py:744-780 | Tipo soma e Expand-Contract. app/docs/GLOSSARIO.md:19,34 | TIPO-NA-FONTE. app/docs/BACKLOG.md:2843-2844 |

Sondas e referências detalhadas encaminhadas ao agente principal.

## 19/12 01:55 · sessao 966873d592e5 · - · - · origem=Ronald (tmux)

- **2151** — CADASTRO, LISTA AO DP. Validação parcial existente, ausência do veredito próprio. Dona O54 E1. `app/escala/models.py:645-669,1911-1919`; `app/docs/BACKLOG.md:2151`.
- **2155** — AVISO. O teto de 26 h está declarado e implementado. Limite específico de 24 h [nao verificado]. `app/docs/CORTES.md:721`; `app/ponto/turnos.py:73-89,390,1440-1459`.
- **2163** — ESTRUTURA, MEDIR. Retorno de sucesso sem confirmação da batida. Dona ESCRITOR-UNICO-DE-CHAMADO, `app/docs/BACKLOG.md:848`; `app/chamados/services/validacao.py:862-913`.
- **2170** — ESTRUTURA, MEDIR. Porta não confere oferta existente. Dona RESOLVER-PASSA-NA-FRENTE. `app/ponto/services/veredito_celula.py:372-385`; `app/colaboradores/services/calendario.py:96`; `app/docs/BACKLOG.md:2169`.
- **2358** — ESTRUTURA, MEDIR. ESC-12 confirmado no pareador. Dona candidata MOTOR-LE-O-TURNO pelo escopo de `app/docs/BACKLOG.md:2538`, sem atribuição formal. `app/ponto/turnos.py:1217-1225,1363-1382`.
- **2405** — ESTRUTURA, MEDIR. ESC-12 duplicado de 2358. AUS-03 já encaminhado à lista do DP em `app/docs/BACKLOG.md:2359`. CMP-14 confirmado no cálculo semanal, dona formal [nao verificado]. `app/ponto/motor_calculo_v2.py:3756-3780`; `app/docs/FILA.md:19,21,24,69`.

Totais destas seis entradas, pela classificação acima, 1 LISTA AO DP, 1 AVISO e 4 MEDIR. Números estratificados atuais [nao verificado].

## 19/12 01:55 · sessao 8f249fd25b82 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 7 | proximo: conferir a herança financeira restante, preservar o par na virada de vínculo e completar o DIFF das competências 10–12 | onde: app/ponto/turnos.py:1458-1466

A conferência foi feita em leitura da cópia. A identidade Git do hash, a igualdade byte a byte com a main e qualquer execução adicional de testes estão [nao verificado]. [nao verificado]

## 1. Achados anteriores de x_5

| Achado | Situação na árvore atual |
|---|---|
| BLOQUEIA 1 — absorção indevida do par seguinte | **Resolvido.** A separação termina o ramo antes da pausa deslocada. `app/ponto/turnos.py:1467-1480` |
| BLOQUEIA 2 — mudança de pertença financeira | **Parcialmente resolvido.** A guarda protege a geometria medida do col879. Outros caminhos continuam permitindo a herança financeira. `app/ponto/turnos.py:1458-1466`, `app/ponto/motor_calculo_v2.py:2665-2693` |
| BLOQUEIA 3 — HE nova sem decisão | **PRONTO ainda pendente.** Os caminhos financeiros continuam alcançáveis. `app/ponto/motor_calculo_v2.py:1562-1567,1928-1948,3147-3162` |
| FILA 1 — perda do carimbo ao reparear | Permanece. `app/ponto/turnos.py:1301-1302` |
| FILA 2 — lavra parcial substitui retrato | Permanece. `app/ponto/services/teto_na_lista.py:81-108` |
| FILA 3 — comentários falsos | Parcialmente resolvida. `app/ponto/turnos.py:224-238,1287-1292`, `app/config/crons.py:556-558` |
| FILA 4 — dia do turno apresentado com marcos civis | Permanece. `app/ponto/turnos.py:208-219,1441-1475` |
| FILA 5 — excesso inferior a um minuto invisível | Permanece. `app/ponto/turnos.py:219` |
| FILA 6 — pendente descartado sem declarar separado | Resolvido para as identidades sobreviventes na mesma chamada. `app/ponto/turnos.py:1535-1551` |
| FILA 7 — contador do snapshot e contador apresentado | Permanece a diferença de universo. `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138` |

## 2. Aval x_6 e guarda da cauda

O diff fornecido mantém o motor intocado. A igualdade integral do arquivo com a versão da main está [nao verificado].

A guarda implementa D1–D3b. Exige véspera com marcos que cruzam a meia-noite, turno fechado daquela véspera e entrada dentro do envelope ancorado no `hi`. O limite é inclusivo. `app/ponto/turnos.py:236-238,1456-1466`.

### Os 19 pares medidos

| Grupo do raspado x_9 | Pares | Resultado do predicado D1 |
|---|---:|---|
| col129 e col155 | 14 | Entrada depois do envelope das 09:42 |
| col174 | 1 | Entrada às 18:59, depois do envelope das 09:00 |
| col450 e col451 | 3 | Véspera sem marcos |
| col879 | 1 | Entrada às 08:00, dentro do envelope das 09:00, com predecessor fechado |

A guarda preserva a elegibilidade dos outros 18 nas geometrias fornecidas. `x_9_medida_19_pares.txt:5-107`, `app/ponto/turnos.py:1456-1466`.

O teste do col879 pela porta exige separação, 480 trabalhados em 16/10, zero em 17/10 e HE zero nos dois dias. O resultado certificado pelo recorte é verde. `app/ponto/tests/test_teto_vira_aviso.py:643-707`, `x_10_placar.txt:2-3`.

A igualdade de todas as rubricas efetivamente calculadas e gravadas para o col879 na candidata atual, inclusive noturnas, está [nao verificado]. O encaminhamento do gabarito ao DP está [nao verificado].

### BLOQUEIA 1 — A guarda permite outra herança financeira indevida

O próprio controle das 09:01 contém o contraexemplo.

| Dia | Batidas | Cadastro |
|---|---|---|
| D | E 20:00, S 05:00 de D+1 | 20:00–05:00 |
| D+1 | E 09:01, S 05:27 de D+2 | 20:00–05:00 |

- Na main, o segundo par de 1.226 minutos excede o teto de 780 e permanece separado.
- A candidata fecha com aviso porque a entrada ultrapassou o envelope das 09:00.
- O motor encontra um vão de **241 minutos**, dentro das seis horas, e atribui o segundo período a D. Uma autorização de D+1 continua sendo lida pela janela desse segundo par.

`app/ponto/tests/test_teto_vira_aviso.py:144-162`, `app/ponto/motor_calculo_v2.py:1039-1054,1719,1830-1837,2665-2693`.

Há ainda a variante com predecessor pendente. E às 15:30 de D, S às 05:00 de D+1, E às 08:00 de D+1 e S às 05:27 de D+2. O primeiro excesso tem 810 minutos. Durante o julgamento do segundo, o primeiro permanece aberto. D1 deixa passar os dois. Depois da materialização, o motor encontra o vão de 180 minutos. `app/ponto/turnos.py:1458-1480,1527-1547`.

O produtor é o caminho de produção que monta os períodos e aplica a herança. A ocorrência dessas variantes na frota está [nao verificado]. A ausência de produtor exigida para dispensá-las também está [nao verificado]. A certificação financeira fica bloqueada pelo `CLAUDE.md:164-167`.

O caso de sete horas fica corretamente separado pelo limite expressamente aceito em D3b. `app/ponto/tests/test_teto_vira_aviso.py:164-177`, `app/ponto/turnos.py:1200`.

## 3. Classe, ordem e limites

### Classe

A alteração direta exige simultaneamente:

- Separação pelo teto efetivo civil.
- Vão de até 26 horas.
- Teto declarado da jornada atribuída ao par.
- Excesso desse teto, escala cruzando a meia-noite e ausência da cauda D1.

`app/ponto/turnos.py:1441-1466`.

Para um par isolado, os diurnos, sem marcos, folgas sem marcos e marcos iguais conservam a decisão do fecho civil. Marcos iguais devolvem `do_dia=False`, embora o juiz da travessia reconheça jornadas de 24 horas. `app/ponto/turnos.py:73-89,1441-1480`, `app/escala/servico_jornada.py:104-111`.

A troca para a consulta pelo dia da jornada ocorre exclusivamente na autorização do aviso. O teto que determina a separação continua civil. `app/ponto/turnos.py:1441-1455`.

O segundo par diurno de 720 minutos do laudo anterior volta a sobreviver. O teste exige dois pares de 840 e 720 minutos, com suas próprias batidas. `app/ponto/tests/test_teto_vira_aviso.py:709-730`.

Permanece o efeito indireto sobre o dia financeiro dos pares seguintes, inclusive nas variantes diurna, sem marcos e marcos iguais de X2. O teste cobra D+1 no pareador. O motor ainda pode herdar D após o fechamento introduzido pela fatia. `app/ponto/tests/test_teto_vira_aviso.py:604-641`, `app/ponto/motor_calculo_v2.py:2665-2693`. É parte do BLOQUEIA 1.

### Ordem

A antecipação de `_vespera(cur)` para o fecho normal é equivalente à chamada anterior. A função lê a entrada, os marcos e os turnos acumulados. O `append(b)` final altera somente `cur["batidas"]`. Os caminhos que a alteram antecipadamente terminam em `continue`. `app/ponto/turnos.py:1254-1297,1491-1517`.

### Limites

| Guarda | Conferência |
|---|---|
| L-084 | Conserva as duas distâncias circulares estritamente superiores a 180 min. `app/ponto/turnos.py:333-346,1244-1253` |
| Envelope de 26 h | Inclusivo para o aviso. `app/ponto/turnos.py:1445-1452` |
| O68b | Executado antes da efetivação. `app/ponto/turnos.py:1050-1089,1524` |
| O95 | Executado antes da efetivação. `app/ponto/turnos.py:1150-1175,1525` |
| Absorção | Conserva a precedência da separação civil da main. `app/ponto/turnos.py:1476-1504` |
| Degenerado | Conserva a entrada corrente e declara a saída órfã. `app/ponto/turnos.py:1510-1513` |

O previsto de 23 horas e vão de 1.561 minutos fecha pelo mesmo caminho da main. Seu teto declarado vale 1.620 minutos e a separação é falsa. `app/ponto/turnos.py:85-89,1449,1514-1517`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`.

### B — Mutante `sem_l084`

A prova de equivalência de x_4 **vale para a geometria examinada**.

1. Se `_dia_fecho` for o dia civil, os marcos das duas chamadas são iguais. Uma L-084 ativa na primeira chamada devolveria 26 horas, impossibilitando simultaneamente `_separa=True` e vão de até 26 horas. `app/ponto/turnos.py:1244-1253,1441-1455`.
2. Se `_dia_fecho` for a véspera com marcos distintos, `_data_do_turno` exige que a saída caiba no envelope ancorado no `hi` da véspera. A entrada ocorre depois dessa âncora. Logo, o vão é inferior ao teto cadastrado da véspera. `app/ponto/turnos.py:236-238,307-317`.
3. Com marcos iguais, `_teto_da_jornada` devolve o envelope solicitado e `do_dia=False`. A L-084 também devolve `do_dia=False`. A condição do aviso permanece falsa nos dois casos. `app/ponto/turnos.py:85-89,1244-1253,1464-1466`.

Por exemplo, véspera 23:00–23:00, entrada às 00:00 de D+1 e saída às 13:00:00, com `cont_max_s=14h`. A saída está exatamente no limite ancorado da véspera. A entrada tem hora civil inferior ao `hi`, mas ocorre uma hora **depois** da âncora. A segunda chamada devolve 26 horas e `False`. Um segundo além do limite faz o juiz escolher o dia civil. `app/ponto/turnos.py:236-238,307-317,1246`.

A diferença entre 14 e 26 horas não mata esse mutante, pois a segunda chamada recebe explicitamente `ENVELOPE_FECHO_SEGUNDOS` e o aviso exige `do_dia=True`. `app/ponto/turnos.py:1246,1464-1466`.

A equivalência fora do recorte temporal, envolvendo mudanças de offset, está [nao verificado]. O sobrevivente `sem_l084` observado em `x_10_placar.txt:9` não constitui achado adicional para as competências examinadas.

## 4. Carimbo e fecho final

| Operação | Local |
|---|---|
| Escritor único | `app/ponto/turnos.py:176-180` |
| Limpeza | `app/ponto/turnos.py:1301-1302` |
| Declaração de separado | `app/ponto/turnos.py:1474-1475,1551` |
| Declaração de fechado | `app/ponto/turnos.py:1547` |
| Leitor e deduplicação | `app/ponto/turnos.py:188-221` |
| Lavra | `app/ponto/services/teto_na_lista.py:61-80` |

O leitor exige as pontas sobreviventes e deduplica por PK ou identidade de instância. Nas geometrias de O68b e O95 testadas, a separação cuja entrada foi consumida fica fora da C9. `app/ponto/turnos.py:183-219`, `app/ponto/tests/test_teto_vira_aviso.py:386-433`.

A busca na cópia não encontrou leitor do atributo antigo `_separada_pelo_teto` [nao verificado fora da cópia].

### Fecho pendente

No recorte de 2026, todo pendente nasce de excesso civil declarado dentro das 26 horas. Assim, `separado` fica preenchido. Se não for possível consumar o fechamento, resta o carimbo de separado. O contraexemplo anterior com PK duplicado agora exige uma C9. `app/ponto/turnos.py:1445-1452,1467-1472,1550-1551`, `app/ponto/tests/test_teto_vira_aviso.py:414-433`.

O corpo de `parear_turnos` tem sua devolução após O68b, O95 e o fechamento pendente. A substituição ocorre na posição do aberto e remove a órfã. Os demais turnos preservam sua ordem relativa, com alteração dos índices posteriores. `app/ponto/turnos.py:1524-1554`.

Leitores por posição incluem o adaptador dos períodos, o último aberto vivo e a apresentação da primeira entrada e última saída no diagnóstico. `app/ponto/adaptador_motor.py:36-86`, `app/ponto/turnos.py:2005-2023`, `app/ponto/services/diagnostico_escala.py:219`.

### BLOQUEIA 2 — Par desaparece entre segmentos de vínculo

Contraexemplo com duas meias-noites, vínculo A terminando em D, vínculo B começando em D+1, marcos 21:30–05:42 e ausência de ata interveniente.

- E em D às 23:00.
- S em D+2 às 00:30.
- Vão de 1.530 minutos, teto de 732. A entrada fica a 90 minutos do marco e a L-084 não afasta o teto.

`app/ponto/turnos.py:85-89,1244-1253,1441-1466`.

**Segmento A:** seu limite superior de carga é D+2 às 00:00. Recebe somente a entrada e devolve aberto em D.

**Segmento B:** recebe ambas as batidas. A candidata fecha o par em D, mas o filtro de pertença descarta esse turno porque o segmento começa em D+1.

`app/ponto/turnos.py:1984-2003`.

Na main, o segmento B produziria a saída órfã atribuída à jornada de D+1 e conservaria seu carimbo. Na candidata, a saída desaparece da lista de turnos e a C9 desaparece junto. `app/ponto/turnos.py:302-310,195-219,1543-1547`.

A projeção das batidas acaba devolvendo o dia civil da saída sem reclamante. `app/ponto/turnos.py:3148-3158`.

É uma regressão derivada da porta de produção `turnos_do_colab`. Sua reprodução ORM e ocorrência na frota estão [nao verificado]. O teste F verifica cópias de um único turno fechado. Falta cobertura do recorte de dois segmentos quando a saída ultrapassa o limite da carga. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:104-114`.

## 5. Dinheiro

### BLOQUEIA 3 — A ausência de HE nova sem decisão permanece sem prova

A geometria dos 18 pares remanescentes é fornecida em x_9. O raspado não contém vigência das janelas, piso, extras declaradas, decisões, previsto líquido, classificação financeira ou rubricas recalculadas [nao verificado].

O relato x_4 afirma que a ausência de produtor dos N9 foi demonstrada. O próprio laudo x_5 registra essas configurações como não verificadas. A prova adicional citada pelo construtor não integra os anexos disponíveis [nao verificado].

Os caminhos de produção continuam aceitando esses cadastros, inclusive janela desligada por padrão e vigência nula. `app/colaboradores/models.py:58-75,101-120`.

Para a fixture financeira de 432 minutos previstos, pausa suprimida de 60 e E 17:30/S 06:30:

| Configuração | Base de HE | HE50 nova | HE100 nova |
|---|---:|---:|---:|
| Janela integral, piso e extra declarada zero | 492 | 0 | 0 |
| Entrada ativa, saída desligada | 540 | 48 | 0 |
| Janela desligada | 780 | 120 | 168 |
| Janela sem vigência | 780 | 120 | 168 |

`app/ponto/motor_calculo_v2.py:1562-1567,1873-1878,1928-1948,2018-2056,3147-3162`.

A janela integral também deixa de valer quando a L-084 ancorada afasta o cadastro. Exemplo de E 00:00 e S 22:00, com marcos 21:30–05:42. A distância circular da entrada é 150 minutos, enquanto as distâncias ancoradas são 1.290 e 462. O pareador fecha com aviso e o motor admite **828 minutos de HE**, sendo 120 HE50 e 708 HE100. `app/ponto/turnos.py:333-346,1244-1253`, `app/ponto/motor_calculo_v2.py:1743-1758,2184-2203,3147-3162`.

Nos 18 pares raspados, a geometria da dupla de pontas apresentada não demonstra esse último contraexemplo. A L-084 das pontas do dia inteiro e os demais parâmetros financeiros estão [nao verificado].

O piso e a extra declarada também liberam minutos sem decisão individual. Um piso de 60 minutos permite a saída excedente de 48 da fixture. `app/ponto/janela_he.py:127-136,197-200`.

A retirada dos quatro N9 da suíte não demonstra a ausência de produtor na fronteira de produção. O PRONTO financeiro exigido pelo aval continua pendente. `CLAUDE.md:164-167`, `app/ponto/services/diff_frota.py:61-88`.

### Dobra de feriado

N3 cobra 288 minutos de pendência, HE zero e 60 minutos de intrajornada indenizada. N4 cobra 432 minutos de dobra devida pelo ciclo, com HE50 zero. `app/ponto/tests/test_teto_vira_aviso.py:762-788`.

A dobra integra HE100. A exceção autorizada deve ser deduzida uma única vez ao calcular o residual de HE sem decisão. `app/ponto/motor_calculo_v2.py:1994-2016`, `app/docs/LEIS.md:117`.

### Caminho até o gravado

| Etapa | Evidência |
|---|---|
| Pareador alimenta períodos | `app/ponto/motor_calculo_v2.py:551-579` |
| Dia financeiro e herança | `app/ponto/motor_calculo_v2.py:2663-2745` |
| Cálculo de trabalhadas, intra e HE | `app/ponto/motor_calculo_v2.py:3053-3162` |
| Espelho publica pendência e decisão | `app/ponto/services/espelho.py:740-768,956-965` |
| Lavra da pendência | `app/ponto/services/he_pendente_lavrado.py:98-119` |
| Retenção do colaborador no export | `app/folha/export.py:1128-1145` |
| Agregação mensal | `app/ponto/services/fechamento.py:1216-1223` |
| Rubricas diárias | `app/ponto/services/dia_pago.py:197-210` |
| Gravação diária | `app/ponto/services/dia_pago.py:394-395` |
| Gravação mensal | `app/ponto/services/fechamento.py:1417-1427` |

Com a janela desligada ou sem vigência, a criação da pendência fica fora desse caminho. O portão de HE pendente não intercepta os 288 minutos do contraexemplo. `app/ponto/services/espelho.py:740-768`, `app/folha/export.py:1128-1145`.

### Exportada

O gravado de uma competência exportada pode mudar pelo recálculo genérico e por evento, fora da guarda da 09/2026. A L-113 autoriza esse comportamento com trilha. `app/ponto/services/fechamento.py:39-54,745-775,1417-1427,1559-1560,2266-2267`, `app/docs/LEIS.md:160-161`.

O recálculo da 10 e 11 é autorizado pelo corte específico. `app/docs/CORTES.md:714`. A preservação material da 09 e os movimentos efetivos da candidata estão [nao verificado].

## 6. Lista C9 e filas

O dono usa os insumos indexados pela competência do dia e o vínculo daquele dia. O snapshot antigo recebe a situação `separado`. A lavra sequencial usa a chave histórica e `update_or_create`. O texto distingue as duas situações em português e apresenta os horários real e cadastrado. `app/ponto/services/teto_na_lista.py:62-80,101-123`, `app/escala/services/cadastro_realidade.py:427-441`.

| Fila | Contraexemplo e evidência |
|---|---|
| **1 — Carimbo mutável** | Guardar um turno fechado com aviso e reparear as mesmas instâncias com os marcos corrigidos apaga o aviso do primeiro resultado. Repetir a mesma instância de S num par diurno separado também pode limpar o carimbo na segunda iteração. Produtor dessas reutilizações em produção [nao verificado]. `app/ponto/turnos.py:178-180,1301-1302` |
| **2 — Lavra parcial** | Uma exceção retira o colaborador inteiro da medida. O command grava esse retrato antes de retornar erro. Herdado da main. `app/ponto/services/teto_na_lista.py:81-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| **3 — Documentação** | Cron ainda descreve exclusivamente separado. Comentários tratam C9 como item por dia. A docstring do O68b imediatamente antes dos pós-passes também omite a materialização posterior. `app/config/crons.py:556-558`, `app/escala/services/cadastro_realidade.py:78,107,120`, `app/ponto/turnos.py:1522-1526` |
| **4 — Dois significados do dia** | Véspera 23:00–01:30, civil 04:00–06:00, E 00:00 e S 08:00. A C9 usa dia e vínculo da véspera com teto civil de 360 minutos. O O68b recusa 480 contra 390. Herdado da main. `app/ponto/turnos.py:307-317,1072-1080,1441-1475,208-219` |
| **5 — Fração escondida** | E 17:30:00, S 05:42:01. Há excesso, mas a C9 apresenta vão e teto iguais a 732 minutos. `app/ponto/turnos.py:1443-1446,219` |
| **6 — Contador** | Snapshot com dois pares de empresas diferentes. Uma lista filtrada por uma empresa conta uma ocorrência. A igualdade vale no mesmo universo apresentado. `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138` |
| **7 — Plantão com envelopes diferentes** | Véspera 08:00–08:00, E às 08:00 e S às 08:00 de D+1. Cadastro de D+1 20:00–05:00, E 09:00 e S 05:27 de D+2. O envelope da cauda termina às 22:00 de D pela porta do juiz e às 10:00 de D+1 pelo `MotorPlantao`. A candidata pode apresentar C9 fechada enquanto o motor conserva separado. Produtor dessa combinação de DNA e plantão na frota [nao verificado]. `app/ponto/turnos.py:85-89,1178,1458-1466,2001-2003`, `app/ponto/motor_calculo_v2.py:551-553,3810` |

## 7. Classes conhecidas de reprovação

- **Segundo juiz:** a função de envelope existente é reutilizada. A decisão financeira posterior ainda diverge do dia declarado, conforme BLOQUEIA 1. `app/ponto/turnos.py:1458-1466`, `app/ponto/motor_calculo_v2.py:2665-2693`.
- **Segundo escritor:** o atributo C9 tem escritor único e a lavra usa o escritor histórico do snapshot. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108`.
- **Relógio fora da borda:** o novo fecho utiliza timestamps das batidas. A lavra captura o instante do ato. `app/ponto/turnos.py:1441-1466`, `app/ponto/services/teto_na_lista.py:42-43`.
- **Derivação paralela:** permanecem a herança financeira, a L-084 ancorada e a possível diferença de envelope entre leitores. `app/ponto/motor_calculo_v2.py:1743-1758,2665-2693,3810`.
- **Selo sem mordida:** o mutante sobrevivente tem prova de equivalência no recorte. Continuam sem cobertura financeira os vizinhos de D1 e sem cobertura integral a virada de vínculo com duas meias-noites. `app/ponto/tests/test_teto_vira_aviso.py:144-162`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:104-114`.
- **Campo com dois significados e documentação falsa:** filas 4 e 3, respectivamente. `app/ponto/turnos.py:208-219`, `app/config/crons.py:556-558`.

**Decisão:** os 57 testes verdes, o RED correto e os 26 mutantes mortos demonstram o recorte certificado em x_10. O pouso conti

[truncado em 20000 de 20349 caracteres]

## 19/12 01:54 · sessao 511854347b9f · - · - · origem=Ronald (tmux)

A omissão está na C12. A lavra lê exclusivamente `resultado.dias_cadastro_x_realidade`, e a tela formata os itens lavrados. [app/ponto/services/cxr_na_lista.py:78-99] [app/escala/services/cadastro_realidade.py:447-469]

As assinaturas A são agregadas por colaborador, sem chave `data`; portanto não substituem a C12 na identificação do dia. As demais classes C têm condições próprias, cuja ocorrência no caso apresentado permanece [nao verificado]. [app/escala/services/cadastro_realidade.py:1141-1148,1278-1301]

O eventual efeito na classificação do dono também merece registro. Na ausência dos demais predicados prioritários, a omissão faz o oráculo devolver ESTRUTURA em lugar de CADASTRO. [app/ponto/management/commands/e6_oraculo.py:99-111]

Enviei ao agente principal a sonda completa, que captura todas as instâncias reais do motor durante `espelho_do_colab`, une os dias recusados pela L-084 e subtrai as datas publicadas. A contagem cobre todas as fatias, pois `Autoridade.motor` guarda somente o último motor. [app/ponto/services/espelho.py:1051,1169,1221-1256,1300] [nao verificado]

Nenhum arquivo foi escrito e a sonda permanece sem execução.

## 19/12 01:54 · sessao 5d298ff1964d · - · - · origem=Ronald (tmux)

Hipótese confirmada por leitura estática nas duas árvores. O caso é 12x36 com dois desvios de 280 minutos. A janela recusa o par pela L-084 e retorna antes da publicação. O julgamento de pontualidade elimina o marco de saída pela proximidade do início da pausa. A tolerância recebe `_ds=None`, devolve `(0,0)` e não publica. (`app/ponto/motor_calculo_v2.py:1791-1803,2289-2292,2515-2520,2560,2313-2353`; main `app/ponto/motor_calculo_v2.py:1746-1758,2184-2202,2425-2430,2470,2223-2263`).

A decisão escrita de 18/12 manda conservar os valores da main e publicar o dia em Cadastro x Realidade, nomeando as duas datas do col1023. (`app/docs/PROMPTS.md:3996`).

**Decisão (b).** Publicar no primeiro ramo da recusa, reaproveitando os marcos já julgados e o mecanismo de deduplicação do segundo ramo. Usar `_dia_t`, preservar a geometria e o retorno da tolerância. (`app/ponto/motor_calculo_v2.py:1764,1791-1803,1841-1858,2750`).

Asserção proposta em `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:267`:

```python
self.assertEqual(
    [(x['dia'], x['delta_entrada_min'], x['delta_saida_min'])
     for x in r.dias_cadastro_x_realidade],
    [(dia, -280.0, 280.0)],
)
```

Mutante que deve derrubá-la: retirar somente a publicação da primeira recusa, conservando o contador e `return None`. Produz a lista vazia observada em x_1 e mantém o contrato financeiro. (`app/ponto/motor_calculo_v2.py:1791-1803,2146`; execução do mutante [nao verificado]).

## 19/12 01:54 · sessao 1a2caadd5492 · - · - · origem=Ronald (tmux)

**Decisão (b), publicação restrita ao caso L-084.**

- A L-084 exige literalmente que “o dia vai para **CADASTRO x REALIDADE** com o horario real ao lado do cadastrado”. A L-040 exige lista única, e a L-097 também prevê encaminhamento à lista quando ultrapassado o teto aplicável. `app/docs/LEIS.md:90,117-118`.
- O corte INTERVALO-PERGUNTA-A-L084-1812-1145 determina expressamente que “vale o resultado da main e o dia vai a CADASTRO x REALIDADE”, nomeando as duas datas de col1023. `app/docs/PROMPTS.md:3996`.
- O corte posterior determina refatorar a decisão da pausa no juiz e preserva expressamente os casos L-084 e col1023. Nenhuma revogação da publicação foi encontrada. `app/docs/CORTES.md:767`, `app/docs/PROMPTS.md:4013`, `app/docs/LEIS.md:554`.
- A classe encaminhada à ATA-X-TURNO-PAUSA é a divergência **pausa x cadastro em dia L-084**. `app/docs/BACKLOG.md:1930`.
- O trecho inicial da janela registra a recusa e retorna sem publicar. O ramo seguinte já possui publicação com os horários e deduplicação por dia. A cura deve reutilizar essa autoridade e preservar a deduplicação diante da publicação pela pontualidade. `app/ponto/motor_calculo_v2.py:1794-1803,1835-1857,2331-2346`.
- O escopo literal autoriza cumprir essa publicação expressamente exigida, preservando as quatro invariantes do aval x_3, a classificação financeira vigente e a exclusão de HE por jornada. `CLAUDE.md:31-32,189-192`, `app/docs/CORTES.md:712-713,767`.

Asserção proposta em `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:267`:

```python
self.assertEqual(
    [item['dia'] for item in r.dias_cadastro_x_realidade],
    [dia],
)
```

Mutante que preserva o marcador `_janela_fora_por_l084`, mas retorna antes da publicação. A lista vazia derruba a asserção sem precisar alterar as rubricas cobradas por `conferir_main`. `app/ponto/motor_calculo_v2.py:1794-1803`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:231-267`.

A população afetada permanece [nao verificado]. A sonda real na sombra é necessária pela ENTRADA-DE-OBRA, `CLAUDE.md:233-237`, e pela LEI-AKITA 8, `CLAUDE.md:29-30`. Nenhuma pergunta de lei necessária.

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

_4682 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
