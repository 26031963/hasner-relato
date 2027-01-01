# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 07:18** · publicado em **01/01/2027 07:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 07:18 · sessao 32509e512c86 · ENTRADA-LOTE14-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/services/fechamento.py:1022

**ENTRADA-LOTE14-0101 — 01/01/2027**

Usei o anexo fornecido. A cópia não contém `x_1_linhas.md` nem metadados Git. O hash e o estado atual da produção ficam [nao verificado].

### 1. LOTE-AGRUPA-POR-DIA-E-RASGA-O-PAR-DA-MEIA-NOITE

- (0–1) Absorvida em parte. `acoes_lote.py` desapareceu. Hoje `passivo_validado.py` agrupa pelo dia do turno registrado em `data_evento`. Sem data, consulta o juiz do turno. As duas pontas corretamente datadas entram na mesma guarda de geometria. `app/chamados/services/passivo_validado.py:105,572,644`.
- (2) Em 22/10, 51 recusas em 32 dias-colab, quatro singleton e quatro pares perdidos. Remedir pelas funções atuais, distinguindo datas legadas das atribuídas pelo escritor atual. Minutos e quantidade atual [nao medido]. `app/docs/BACKLOG.md:1258`.
- (3–6) JA FAZ para perguntas corretamente datadas. Saldo legado sem prova atual. Alterar a identidade do turno cruzaria O280 pelo juiz `app/ponto/turnos.py`, chamado em `passivo_validado.py:113`. Teto zero. PAR-PELO-TURNO-V2 mantém sua regra de jornada, e os saldos congelados da DIA aguardam palavra própria. `app/docs/CORTES.md:999,3698,3747`.

### 2. O85 — BURACO DE VÍNCULO

- (0–1) Cura das trabalhadas já instalada. O fechamento identifica dias descobertos, apura os pares em passagem própria e acrescenta os minutos às trabalhadas, com trilha. Exige algum vínculo na competência. `app/ponto/services/fechamento.py:1022,1046,1091,1265`.
- **Saldo:** o código deixa o adicional noturno órfão sem pagamento deliberadamente. As noturnas prometidas na linha original não recebem a mesma soma das trabalhadas. `app/ponto/services/fechamento.py:1036,1234,1265`.
- (2) Em 27/09, cinco colaboradores, 159,25 h faltantes, um deles no TXT. Minutos exclusivamente noturnos e resultado atual [nao medido]. Sonda mínima pela apuração real dos dias descobertos. `app/docs/BACKLOG.md:1598`.
- **Lista da Folha e retenção:** `cadastro_zero` exige trabalhadas zeradas, pelo menos duas batidas e nenhum previsto na competência inteira. O buraco parcial recuperado não acende necessariamente essa retenção. Dias sem célula e vínculo são pulados pela retenção por célula. `app/folha/export.py:1107,1165,1525`.
- **Cadastro x Realidade e DP:** existe a C14. O cron das 08h30 chama `lavrar_previsto_cego`, que mede batidas sem vínculo, lavra o resultado e encaminha pauta de Cadastro ao DP. A tela oferece **Conferir vínculo**. `app/config/crons.py:580`, `app/escala/services/previsto_cego.py:127`, `app/escala/management/commands/lavrar_previsto_cego.py:75`, `app/escala/services/cadastro_realidade.py:798,824`.
- (3–6) JA FAZ para trabalhadas e LISTA AO DP para cadastro e rubrica pendente. Cruzaria O280 em `app/ponto/services/fechamento.py`, a data da lista em `app/folha/retrato_folha.py:258` se alterasse essa lista. Corrigir vínculo ou gravado exportado exige `!`. Teto zero. `app/docs/LEIS.md:67`, `CLAUDE.md:193`.

### 3. CARIMBO-SEM-VIGENCIA

- (0–1) Parcialmente absorvida. Perder ou recuperar cobertura altera o veto, que entra na impressão do cartório e provoca rejulgamento. `app/ponto/services/furos_vetados.py:21`, `app/ponto/services/cartorio.py:520,1573,1657`.
- (2–3) Edições de vigência após carimbo [nao medido]. Restam casos possíveis de troca entre vínculos sadios com DNA congelado e do ramo sem adesão. Sondar mudança de resposta do juiz versus impressão. Existe porta de regeneração de células. `app/ponto/tests/test_d3_impressao_cobre_insumos.py:187`, `app/ponto/services/cartorio.py:1497`, `CLAUDE.md:130`.
- (4–6) JA FAZ para perda ou recuperação de cobertura. Fechar o saldo independente sem dano provado. Alteração do cartório cruzaria a área do motor novo e os contratos da Pirâmide. Teto zero. Corte de 30/10 autoriza o veto por falta de vínculo. `app/docs/CORTES.md:861`.

### 4. MOTOR-PAGA-DIA-DE-TURNO-ABERTO-COMO-DIA-CHEIO

- (0–1) A BO-B já tratou essa classe. O motor soma pares fechados. O teste exige zero para entrada solta e 357 minutos para turno aberto com um par fechado. `app/docs/BACKLOG.md:1721`, `app/ponto/motor_calculo_v2.py:2951`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131,146`.
- (2) Em 20/10, um colaborador, um dia, +9,85 h trabalhadas e 0,84 h noturnas. Resultado atual daquele caso [nao verificado]. Sonda mínima reproduz o dia pela função real. `app/docs/BACKLOG.md:3423`.
- (3–6) JA FAZ pela regra atual. Caso residual cabe na bateria O280. Teto zero independente. Alteração do v2 ou gravado exportado exige `!`. O corte do motor novo determina que desconto do turno duvidoso depende de decisão do DP. `CLAUDE.md:193`, `app/docs/CORTES.md:4989`.

### 5. LAVRA-DAS-04H-NAO-ALCANCA-TODO-COLAB-DA-COMPETENCIA-ABERTA

- (0–1) Premissa antiga superada. O comando de recálculo não tem cron próprio. Mudanças de batida ou célula agendam recálculo por evento. O indicador atual de frescor é `derivado_em`. `app/config/crons.py:1266`, `app/ponto/services/fechamento.py:2323`, `app/ponto/models.py:462`.
- (2) Em 20/10, 171 linhas divididas em 25/54/92 por data. No outro lote, 37/47 regravadas após o corte, 21 por cron/outro ato. Sonda atual pela projeção vencida e conta real, estratificada por causa. `app/docs/BACKLOG.md:3424`, `app/ponto/services/fechamento.py:2200`.
- (3–6) FECHAR. O corte FOLHA-ESTRATIFICA-1712-1845 encerrou a FOLHA-ONLINE em 17/12 e proibiu reabri-la com outro nome. As causas seguem às donas. Os saldos congelados aguardam corte próprio. Arquivo comum com O280: `app/ponto/services/fechamento.py`. Teto zero. `app/docs/CORTES.md:1042,3698`.

### 6. EMIS-FALSE-ATA-TRABALHO

- (0–1) A contradição literal ainda pode existir. A cobrança já usa o juiz que considera `trabalha=False` suficiente para reconhecer dia sem trabalho. `app/escala/services/leitor_celula.py:532`, `app/chamados/juizes.py:529`, `app/ponto/supra_juiz.py:571`.
- (2–3) Em 31/10, 56/51/9 células nas competências 09/10/11. Pessoas, minutos e dano [nao medido]. Sondar conflitos com cobrança viva e divergência nos leitores reais. `app/docs/BACKLOG.md:1137`.
- (4–6) FECHAR independente. Alteração do juiz cruza a Pirâmide pelo contrato C18, registrado em `app/core/juizes.py:314`. O corte de 31/10 já determina a precedência usada pela cobrança. Teto zero. `app/docs/CORTES.md:864`.

### 7. O24 — FECHAMENTO-UI-PORTAS

O39 supera expressamente O24. A Folha nova absorveu as portas de uso corrente. O corte de 29/12 mantém a tela antiga pelo endereço e aposenta o acesso normal ao recálculo. O portão CARTÃO=ESPELHO foi cumprido. `app/docs/BACKLOG.md:1519`, `app/docs/CORTES.md:702,3809`.

1. **Filtro:** JA FAZ na Folha nova, pelo filtro universal e situação em colunas. `app/templates/folha/gestao.html:28`, `app/folha/views_retrato.py:266`, `app/folha/views_gestao.py:305`.
2. **Reabrir:** botão individual existe. A view registra `reabrir_fech_colab`, porém carece de motivo obrigatório e antes/depois. O saldo pertence à O39 e foi mantido apenas registrado em 27/12. `app/templates/folha/_gestao_pessoa.html:57`, `app/ponto/views.py:1483,1502`, `app/docs/CORTES.md:3081`.
3. **Recalcular:** existe por empresa na tela antiga, com chamada única ao serviço. O comando também existe. Zero cliques entre 19 e 26/12. Botão novo aposentado pelo corte posterior. `app/templates/ponto/fechamento.html:100`, `app/ponto/views.py:1255`, `app/ponto/management/commands/recalcular_fechamento.py:216`, `app/docs/CORTES.md:3809`.
4. **Aprovação:** data visível no detalhe atual. Autor e hover pedidos originalmente não demonstrados. Dano [nao medido]. `app/templates/folha/_gestao_pessoa.html:27`, `app/docs/CORTES.md:3086`.

(2–5) Censo de uso dos demais itens [nao medido]. O col905 é caso de RED, não medida de produção. O saldo de reabertura cruza `app/ponto/services/fechamento.py` com O280. A parte Haiku cruzaria `app/core/intake.py` e `app/core/views_ia.py`. Teto proposto para o saldo da O39, se autorizado, uma volta. `app/docs/BACKLOG.md:1504`, `app/ponto/services/fechamento.py:1695`, `app/core/intake.py:31`, `app/core/views_ia.py:706`.

(6) **ESPERA PALAVRA**, sem data de liberação, para o saldo de reabertura. Ronald autoriza retomar a O39 somente para exigir motivo e trilha antes/depois? `app/docs/CORTES.md:3081,3092`.

### 8. NOME-EM-COMENTARIO-DE-CODIGO

- (0–3) Um sítio medido em 18/10. Localização atual [nao verificado]. A referência antiga permanece no BACKLOG. O296 já recebeu saída simples em 11/12. Cabe recensear comentários e docstrings pelo juiz existente, sem publicar os achados. `app/docs/BACKLOG.md:1833,1805`, `bin/nome_no_texto.py:69,197`.
- (4–6) FECHAR como obra independente, encaminhando eventual sítio confirmado à saída simples da O296. Uma volta de limpeza pontual, se confirmado. Nenhuma alteração de juiz necessária. O sítio protegido do v2 exige `!`. História preservada. `app/docs/BACKLOG.md:1805,1833`, `CLAUDE.md:193`.

### 9. PASSADO-SEM-TURNO-SEM-PAUTA-NAO-CONTADO

- (0–1) Lacuna ainda existe no vigia. A emissão já encaminha pauta de Cadastro, mas o caminho de conferência pode calar sem pauta. O contador soma pautas vivas. `app/chamados/services/fabrica_da_celula.py:203,236,374,397`, `app/chamados/management/commands/disparar_perguntas_competencia.py:181`.
- (2–3) [nao medido]. Sondar dias passados ativos, excluindo sem adesão e sem trabalho, com turno previsto ausente e sem pauta reconhecida pelo juiz. Se houver casos, lista ao DP. `app/chamados/services/fabrica_da_celula.py:185,351`.
- (4–6) FECHAR independente por falta de caso medido. Cruzamento eventual com Pirâmide em `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py`. O juiz já está autorizado pelo corte de 09/11. Teto zero. `app/docs/CORTES.md:869`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1258 | Par da meia-noite | JA FAZ | Agrupa perguntas corretamente datadas pelo turno | `app/chamados/services/passivo_validado.py:572` |
| 1598 | Trabalhadas órfãs | JA FAZ | Soma recuperada na origem | `app/ponto/services/fechamento.py:1265` |
| 1598 | Cadastro e noturnas | LISTA AO DP | C14 já denuncia vínculo ausente | `app/escala/services/cadastro_realidade.py:798` |
| 1729 | Carimbo e vigência | JA FAZ | Mudança de cobertura altera a impressão | `app/ponto/services/cartorio.py:520` |
| 3423 | Turno aberto | JA FAZ | Motor soma pares fechados | `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131` |
| 3424 | Lavra defasada | FECHAR | Cobertura mudou e FOLHA-ONLINE encerrou | `app/docs/CORTES.md:1042` |
| 1137 | EMIS | FECHAR | Juiz protege cobrança, dano residual não medido | `app/chamados/juizes.py:529` |
| 1504 | O24.1 filtro | JA FAZ | Filtro universal disponível | `app/templates/folha/gestao.html:28` |
| 1504 | O24.2 reabrir | ESPERA PALAVRA | Auditoria obrigatória registrada na O39 | `app/docs/CORTES.md:3081` |
| 1504 | O24.3 recalcular | FECHAR | Porta antiga existente e aposentada | `app/docs/CORTES.md:3809` |
| 1504 | O24.4 aprovação | FECHAR | Data disponível, saldo sem dano medido | `app/templates/folha/_gestao_pessoa.html:27` |
| 1833 | Comentário | FECHAR | Recensear pela saída simples da O296 | `app/docs/BACKLOG.md:1805` |
| 2817 | Dia sem pauta | FECHAR | Lacuna sem população afetada medida | `app/chamados/services/fabrica_da_celula.py:236` |

**Nenhuma obra independente abre neste lote.** Os saldos cabem em portas existentes, saída simples, obras donas ou espera de palavra. `CLAUDE.md:259-283`.

## 01/01 07:16 · sessao c4749b899fc8 · - · - · origem=Ronald (tmux)

- **O24** — filtro universal e situação presentes na Folha atual (`app/templates/folha/gestao.html:28`, `app/folha/views_gestao.py:308`). Reabrir individual já existe, mas sem motivo obrigatório ou valores antes/depois (`app/ponto/views.py:1483-1506`). Saldo absorvido pela O39, registrado pelo corte de 27/12 (`app/docs/BACKLOG.md:1519`, `app/docs/CORTES.md:3081`). Recalcular por empresa existe na tela antiga, aposentado no caminho normal após zero cliques entre 19–26/12 (`app/docs/CORTES.md:3809`). Data da aprovação já aparece no detalhe (`app/templates/folha/_gestao_pessoa.html:27`), autor e hover [nao verificado].
- **NOME** — sítio nominal atual [nao verificado]. Busca das variantes de 09/09 retorna apenas comentário técnico em `app/chamados/juizes.py:71-75`. O296 recebeu saída simples em 11/12, com censo histórico de 10 comentários, sendo um em motor protegido (`app/docs/BACKLOG.md:1805`). Preservar o achado público histórico de 18/10 (`app/docs/BACKLOG.md:1833`), recensear usando `bin/nome_no_texto.py:69-89,97-114,197-225`. Teto de uma volta para limpeza pontual, `!` separado para comentário do motor.
- **PASSADO-SEM-TURNO** — emissão já encaminha pauta de Cadastro (`app/chamados/services/fabrica_da_celula.py:203-207,397-445`), mas vigia continua sem contar dias sem pauta (`:236-247`, `app/chamados/management/commands/disparar_perguntas_competencia.py:181-190`). Contador mede somente pautas vivas (`fabrica_da_celula.py:374-386`). Lei vigente em `app/docs/CORTES.md:869`. [nao medido] — sondar dias passados de ativos, excluindo sem adesão e sem trabalho, sem turno previsto e sem pauta reconhecida pelo juiz. Fechar obra independente até prova de caso, usando saída de Cadastro/DP existente.

## 01/01 07:16 · sessao d56ad1c9ebf8 · - · - · origem=Ronald (tmux)

- **LOTE-AGRUPA — JA FAZ, com saldo legado não verificado.** A chave atual é o dia do turno, inclusive a saída na madrugada. A guarda continua medindo o grupo inteiro. `app/chamados/services/passivo_validado.py:106-129`, `:534-542`, `:572-665`. A medida de 22/10 precisa ser refeita. O contrato existente cobre duas pontas no mesmo dia e uma ponta noturna com outra existente, mas não as duas pontas antigas datadas civilmente. `app/chamados/tests/test_o330_plantio_nao_abre_turno.py:198-236`.
- **O85 — JA FAZ, LISTA AO DP para o cadastro.** As horas órfãs são incorporadas em trabalhadas, com trilha e sem adicional noturno, quando há vínculo em alguma parte da competência. `app/ponto/services/fechamento.py:1022-1101`, `:1265-1269`, `app/ponto/services/dia_pago.py:287-290`. A Folha retém `cadastro_zero` somente com trabalhadas zeradas, duas batidas ou mais e nenhum previsto em toda a competência. A retenção por célula pula dias sem célula e vínculo. `app/folha/export.py:1107-1175`, `:1525-1568`. A C14 cobre os dias descobertos e gera pauta DP com prazo. `app/escala/services/previsto_cego.py:127-179`, `app/config/crons.py:580-581`, `app/escala/management/commands/lavrar_previsto_cego.py:49-55`, `:75-88`, `app/escala/services/cadastro_realidade.py:771-824`. O143 pousada em 14/12. `app/docs/BACKLOG.md:1618`.
- **CARIMBO — JA FAZ para mudança de cobertura no ramo normal.** A vigência alterada muda o veto, que muda a impressão quando se perde ou recupera vínculo sadio. `app/ponto/services/furos_vetados.py:21-47`, `app/ponto/services/cartorio.py:520-521`, `:1573-1581`, `:1657-1685`. Corte de 30/10, `app/docs/CORTES.md:861`. O contrato prevê o caso de perda de cobertura. `app/ponto/tests/test_d3_impressao_cobre_insumos.py:180-185`. Troca entre escalas sadias com DNA congelado tem RED declarado e porta de regeneração existente. `:187-194`, `CLAUDE.md:130-133`. Ramo sem adesão não passa veto ao hash. `app/ponto/services/cartorio.py:1497-1510`. Impacto residual [nao medido], sem prova de dano atual.

O corte de 29/12 congela os saldos específicos da DIA e os lugares do contrato 20/20, com os três lugares de fechamento destinados à O280. Não estabelece identidade entre esses saldos e os três itens acima. `app/docs/CORTES.md:3688-3703`, `:3747-3750`.

## 01/01 07:15 · sessao ceb336c22239 · - · - · origem=Ronald (tmux)

- **MOTOR — BACKLOG:3423. JA FAZ.** A BO-B foi fechada (BACKLOG:1721). O motor credita os pares efetivamente fechados (`app/ponto/motor_calculo_v2.py:2951-3030`), e o teste de uma entrada solta exige zero (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:140-145`). A reprodução exata do col882, em 19/10, permanece [nao verificado]. Medido em 20/10: 1 pessoa, 1 dia, +9,85 h, 0,84 h noturnas. Caso para a bateria O280 se persistir. Teto zero para construção independente. Alterar motor v2 ou gravado exportado exige ! (`CLAUDE.md:123,193-195`).
- **LAVRA — BACKLOG:3424. FECHAR.** O comando de recálculo é ato do DP, e a atualização ocorre por evento (`app/config/crons.py:1266-1276`, `app/ponto/services/fechamento.py:2323-2415`). O contador de projeções vencidas usa `derivado_em`, pois `atualizado_em` mede qualquer toque (`app/ponto/models.py:459-469`; `app/ponto/services/fechamento.py:2200-2228`). Medição de 20/10: 171 linhas em três datas, 37/47 regravadas após o corte, 21 por cron/outro ato. A FOLHA-ONLINE foi encerrada em 17/12, com 161/0/4 pessoas nas competências 10/11/12, e sua reabertura sob outro nome foi proibida (`app/docs/CORTES.md:1042`, `app/docs/BACKLOG.md:2667`). Sonda mínima: projeções vencidas e diferenças por causa contra a leitura real. Teto zero independente.
- **EMIS — BACKLOG:1137. FECHAR.** O juiz considera `trabalha=False` dia sem trabalho, mesmo com ata de trabalho (`app/chamados/juizes.py:529-544`). A fábrica e o supra-juiz já o consultam (`app/chamados/services/fabrica_da_celula.py:110-113`, `app/ponto/supra_juiz.py:571-579`; corte `app/docs/CORTES.md:864`). A contradição literal ainda pode ser carregada pelo leitor (`app/escala/services/leitor_celula.py:532-564`). Medição de 31/10: 56/51/9 células, comps. 09/10/11. Pessoas, minutos e dano [nao medido]. Sonda mínima: conflitos, cobrança viva e diferença de previsto/realizado pelos leitores reais. Teto zero independente. Cruzamento potencial com a Pirâmide no contrato C18 (`app/core/juizes.py:314`).

## 01/01 07:06 · sessao 647bdeb5afc9 · ENTRADA-LOTE13-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/templates/ponto/triagem/apto.html:253

O arquivo `x_1_linhas.md` foi substituído na leitura pelo anexo fornecido. Hash da cópia [nao verificado], pois ela não contém metadados Git.

**Régua comum aos 16 itens:** menos de 10 colaboradores sem dinheiro exportado errado segue para cadastro ou DP. Dependência de juiz em obra vira fatia da dona. Sem teto, não abre. CLAUDE.md:255-283.

## 1. TRIAGEM-OFFLINE-SEM-CAMERA

- **(0–1)** Defeito vivo. Online, a câmera indisponível libera a batida. Offline, aparece “Camera indisponivel — contate o supervisor”, desaparece Confirmar e a batida não chega à fila. `app/templates/ponto/triagem/apto.html:156-164,211-282`.
- A v2 e a fila já aceitam foto ausente. O pouso de 30/12 resolveu a tela vizinha. A triagem continua expressamente no saldo, item 6. Viola a L-030. `app/templates/ponto/bater_ponto_v2.html:391-423`, `app/static/pwa.js:107-123`, `app/docs/BACKLOG.md:2836-2837`, `app/docs/LEIS.md:78`.
- **(2–3)** Laudo de campo de 10/11, às 22:20. Pessoas, dias e minutos [nao medido]. Sonda autorizada: usuários semanais do site desde 01/12, iPhones e possibilidade de usar o aplicativo. Abaixo de 10, lista ao DP. `app/docs/BACKLOG.md:2741`, `app/docs/CORTES.md:3793`.
- **(4–5)** Possível cruzamento com PIRÂMIDE pelo registro do juiz em `app/core/juizes.py:1231-1234`. Diff guardado [nao verificado]. Teto proposto de duas voltas, sem motor, migration ou alteração de escala. CLAUDE.md:272-281.
- **(6)** ESMERIL-NA-RUA-2912-0745 autorizou somente medida e contrato. O saldo de 30/12 espera palavra. **Autoriza retomar o item 6 após medir a classe e provar o RED offline nas duas cascas?** `app/docs/CORTES.md:3793`, `app/docs/BACKLOG.md:2837`.

## 2. ABONO-SINAL-SEM-SAVEPOINT

- **(0–1)** Defeito de código permanece. O isolamento existe, mas os sinais de ausência não passam `usando_savepoint`. A criação acontece dentro de transação e `engolir` captura a exceção. `app/ponto/signals.py:97-115,179-188`, `app/ponto/services/ausencia.py:502-522`, `app/core/observ.py:86-91`.
- **(2–3)** A mesma classe foi fechada em 17/12, com registro de zero falhas do cartório vindas de ausência desde 04/11. Depois dessa data [nao medido]. Sonda mínima pelo aviso existente, contando `ausencia_id` e falhas de julgamento. `app/docs/BACKLOG.md:915,920`, `app/core/observ.py:73-82`.
- **(4–6)** Consome o cartório em `app/ponto/services/cartorio.py:2423`. Sobreposição com diff guardado [nao verificado]. Teto zero, sem `!`. Fechar pela decisão anterior e reabrir se o aviso acusar. `app/docs/BACKLOG.md:920`.

## 3. COMENTARIO-DO-RECALCULAR-PROMETE-RECUSA-QUE-A-L-113-TIROU

- **(0–1)** Continua vivo, deslocado para as linhas 117-122. O comando chama corretamente o serviço, que registra a exportação e aplica a guarda específica. `app/ponto/management/commands/recalcular_fechamento.py:117-122,213-218`, `app/ponto/services/fechamento.py:760-789`, `app/docs/LEIS.md:160-161`.
- **(2–6)** Dano operacional [nao medido]. Sonda documental: conferir comentário contra a porta. Uma linha de comentário no próximo marco que tocar o arquivo. Zero voltas próprias, sem `!`. Obra guardada em comum [nao verificado]. `app/docs/BACKLOG.md:3428`, `app/docs/LEIS.md:134`, CLAUDE.md:35-36.

## 4. CALENDARIO-DE-FOLGAS-ARQUIVA-NAO-APAGA

- **(0–1)** A tela atual oferece criação, edição e aplicação. Não oferece excluir nem arquivar. O modelo ainda não possui campo de arquivamento. `app/escala/urls.py:36-39`, `app/templates/escala/folga_calendarios_lista.html:8-48`, `app/escala/models.py:1831-1859`.
- Uma exclusão pelo ORM perde a referência de origem das folgas materializadas, desvincula escalas e calendário padrão e apaga tamanhos. As fotos `FolgaDia` sobrevivem. `app/escala/models.py:145-149,1149-1153,1863-1889`.
- **(2–3)** Exclusões efetivas e pessoas afetadas [nao medido]. Sonda por calendário, vínculos, padrões e fotos materializadas, agrupando pessoas e datas. A interface atual não fornece o arquivamento pedido. `app/escala/models.py:1831-1889`.
- **(4–5)** Arquivo em comum com troca de posto: `app/colaboradores/services/vinculo.py:197-208,495-535`. A lista de atos é leitora da trilha em `app/core/atos_de_gestao.py:303-307,443`. Teto proposto de duas voltas. Migration e alteração de dado de escala/vínculo exigem `!`. CLAUDE.md:193-196, `app/docs/LEIS.md:67`.
- **(6)** Aval de 20/10 mandou esperar o reset, arquivar com uso e excluir somente sem uso, com confirmação, permissão e LogAuditoria. O148-EDITAR, de 27/10, foi somente registro. CORTE-CADERNO-1330-5-CALENDARIO-POR-VERSAO, de 20/11, exige aval próprio, censo fechado e ordem atrás da F5, CADEIA e FERIADO. Data de liberação do reset [nao verificado]. **Autoriza abrir a fatia de arquivamento após fechar o censo?** `app/docs/BACKLOG.md:3427`, `app/docs/CORTES.md:795,979`.

## 5. UI-PAINEL-FILA-OPUS-V5

Os nove itens permanecem POS-20. CONGELA-O-20 continua vigente e a chegada permanece em 19/20. Nenhum item deste lote traz prova numérica de quebra do contrato ou fio morto novo. `app/docs/BACKLOG.md:3525`, `app/docs/CORTES.md:874,3747`.

1. **Data:** a API entrega data civil, enquanto o juiz devolve `None` para conversa e o painel mostra “—”. DATA-EVENTO-CRU já tem destino no admin, com registro de 19/12: comp. 11, uma pessoa/um dia; comp. 12, zero. Alcance desta tela [nao medido]. Sonda comparando payload e dia do juiz. `app/api/views.py:1166-1167`, `app/chamados/juizes.py:373-377`, `app/docs/BACKLOG.md:2759`.
2. **Rótulo:** absorvido em 12/12. Avisos e Chamados agora têm menus e contadores separados. [nao medido]. Sonda confrontando os contadores com suas fontes. `app/core/views.py:257-260`, `app/templates/core/dashboard_colaborador_v2.html:74-80`, `app/docs/BACKLOG.md:1324`.
3. **Prosa antiga:** descreve o RED histórico. Dano [nao medido]. Sonda confrontando descrição com os asserts atuais. Fechar. `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:6-11`.
4. **Mutantes ORM:** existem e são instalados pelo teste. Execução [nao verificado]. [nao medido]. Sonda pelo relatório dos mutantes. `app/colaboradores/tests/ui_painel_fontes.py:57-83`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:97`.
5. **Usuário ausente:** a faixa ainda pode aparecer para colaborador sem usuário. [nao medido]. Sonda contando colaboradores nessa condição com badge positivo pelo juiz. `app/colaboradores/models.py:353`, `app/colaboradores/views.py:1164-1183`, `app/templates/colaboradores/partials/painel_colaborador.html:195-196`.
6. **Contagem dupla:** soma chamados e perguntas. O teste exige essa soma. Dano [nao medido]. Sonda pela interseção de chamados e perguntas da mesma disputa. `app/templates/colaboradores/partials/painel_colaborador.html:39-41`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:123-125,148-161`.
7. **L-107:** a lei já exige merge e reload no mesmo ato. Ocorrências [nao medido]. Sonda comparando horários dos atos registrados. `app/docs/LEIS.md:135`.
8. **Mutante de catálogo:** existem mutantes da origem, mas cobertura específica do catálogo [nao verificado]. [nao medido]. Sonda pelo censo dos mutantes. `app/colaboradores/tests/ui_painel_fontes.py:20-36`, `app/chamados/tests/test_pergunta_no_app.py:247-250`.
9. **Censo:** absorvido por DATA-EVENTO-CRU. Registro de 11/11: 190 leitores Python, quatro templates, duas chaves JSON e 149 leitores de teste. Completude atual [nao verificado]. Sonda pelos consumidores restantes. `app/docs/BACKLOG.md:2759`.

**(4–6)** Itens 5 e 6 cruzam a PILULA-UMA-MEDIDA no arquivo `app/templates/colaboradores/partials/painel_colaborador.html`. O corte de 31/12 preserva esse bloco. Demais cruzamentos específicos [nao verificado]. Teto zero para os nove itens, sem `!`. `app/docs/CORTES.md:5027-5045`, CLAUDE.md:267-283.

## 6. ABONO-LEITOR-HISTORICO-DO-EFEITO

- **(0–1)** ABONO pousou em 20/12, mas o leitor continua consultando o efeito vigente. O cadastro permite editar o efeito de tipos usados. A palavra do dia e as parcelas de falta podem mudar conforme essa edição. `app/docs/BACKLOG.md:2358,3584`, `app/ponto/services/dia_decidido.py:484-487,529`, `app/ponto/services/ausencia.py:2066-2082`, `app/folha/export.py:149-174`, `app/relatorios/cartao_pela_celula.py:335-339`.
- **(2–3)** Pessoas, dias e minutos históricos alterados [nao medido]. Sonda comparando efeito registrado à época, veredito atual e lavratura, por competência. A porta do admin permite criar outro tipo de ausência. `app/ponto/views_tipos_ausencia.py:57-97`.
- **(4–6)** Cruza a área do motor novo em `app/ponto/services/dia_decidido.py` e a leitura da folha em `app/folha/export.py`. Diff guardado [nao verificado]. Teto zero agora. Eventual relavra exportada exige `!`. Preservação histórica pela L-124. Corte específico de espera [nao verificado]. `app/docs/LEIS.md:147`, `app/docs/BACKLOG.md:3584`.

## 7. E4-8-FORA-VINCULO

- **(0–1)** Vivo. O relatório cobra todo status irregular lavrado, inclusive quando a grade devolve `fora_vinculo`. A hipótese de ativo após demissão mudou com o juiz atual. `app/relatorios/furos.py:140-162`, `app/ponto/status_dia.py:299-302`, `app/escala/services/leitor_celula.py:36-71,524-530`.
- **(2–3)** [nao medido]. Sonda pela grade real cruzada com D4 e vigência do vínculo. Confirmados seguem à lista do DP, dono CADASTRO pela L-099. `app/docs/BACKLOG.md:2873`, `app/docs/LEIS.md:124`.
- **(4–6)** Consome D4, registrado em `app/core/juizes.py:204-208`. Conflito de arquivo guardado [nao verificado]. Teto zero. Alterar vínculo exige `!`. O corte O50 de 19/12 excluiu expressamente este caso de colaborador ativo. `app/docs/LEIS.md:67`, `app/docs/CORTES.md:1168-1175`.

## 8. E4-8-ROTULO-OK

- **(0–1)** Vivo. A frase antiga permanece, embora `ok` também resulte de decisões de cobertura ou cobrança indevida. O relatório já cobra somente `irregular`. `app/ponto/status_dia.py:33,155-165`, `app/relatorios/furos.py:150-152`.
- **(2–3)** [nao medido]. Sonda de células `ok` por competência, rótulo gravado, veredito e marcos reais. O comando existente apenas completa status nulo. `app/ponto/services/cartorio.py:995-1013`.
- **(4–6)** Relavrar cruzaria `app/ponto/services/cartorio.py` e o juiz D4 da PIRÂMIDE. Diff guardado [nao verificado]. Teto zero. Exportada exige `!`. A L-124 conserva o passado até fato novo e backfill único. `app/docs/BACKLOG.md:2876`, `app/docs/LEIS.md:147`, `app/docs/CORTES.md:866,5065`.

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---:|---|---|---|
| TRIAGEM-OFFLINE-SEM-CAMERA | 1 | ESPERA PALAVRA | Batida bloqueada, retomada depende de aval. | app/docs/BACKLOG.md:2837 |
| ABONO-SINAL-SEM-SAVEPOINT | 1 | FECHAR | Classe anteriormente fechada, aviso existente. | app/docs/BACKLOG.md:920 |
| COMENTARIO-DO-RECALCULAR | 1 | FECHAR | Comentário acompanha próximo marco do arquivo. | app/docs/BACKLOG.md:3428 |
| CALENDARIO-DE-FOLGAS-ARQUIVA-NAO-APAGA | 1 | ESPERA PALAVRA | Arquivamento exige aval próprio e censo. | app/docs/CORTES.md:795,979 |
| UI-PAINEL-FILA-OPUS-V5 | 1 | LISTA AO DP | Absorvido pela DATA-EVENTO-CRU. | app/docs/BACKLOG.md:2759 |
| UI-PAINEL-FILA-OPUS-V5 | 2 | JA FAZ | Contadores separados na origem. | app/core/views.py:257 |
| UI-PAINEL-FILA-OPUS-V5 | 3 | FECHAR | Prosa histórica sem dano comprovado. | app/colaboradores/tests/test_ui_painel_mostra_o_app.py:6 |
| UI-PAINEL-FILA-OPUS-V5 | 4 | FECHAR | Mutantes implementados, execução sem prova disponível. | app/colaboradores/tests/ui_painel_fontes.py:57 |
| UI-PAINEL-FILA-OPUS-V5 | 5 | FECHAR | Alcance desconhecido, cruza ficha da PILULA. | app/docs/CORTES.md:5045 |
| UI-PAINEL-FILA-OPUS-V5 | 6 | FECHAR | Soma deliberada, dano sem prova. | app/templates/colaboradores/partials/painel_colaborador.html:39 |
| UI-PAINEL-FILA-OPUS-V5 | 7 | FECHAR | Rito de pouso já definido. | app/docs/LEIS.md:135 |
| UI-PAINEL-FILA-OPUS-V5 | 8 | FECHAR | Lacuna de teste sem dano demonstrado. | app/colaboradores/tests/ui_painel_fontes.py:20 |
| UI-PAINEL-FILA-OPUS-V5 | 9 | FECHAR | Censo encaminhado à DATA-EVENTO-CRU. | app/docs/BACKLOG.md:2759 |
| ABONO-LEITOR-HISTORICO-DO-EFEITO | 1 | FECHAR | Risco histórico sem impacto medido. | app/docs/BACKLOG.md:3584 |
| E4-8-FORA-VINCULO | 1 | FECHAR | Cadastro, encaminhar casos confirmados ao DP. | app/docs/LEIS.md:124 |
| E4-8-ROTULO-OK | 1 | FECHAR | Relavra sem impacto produtivo comprovado. | app/docs/BACKLOG.md:2876 |

**Nenhuma obra abre agora.** As duas entradas prioritárias aguardam palavra do Ronald, conforme `app/docs/CORTES.md:3793,795,979`. Sem pedido de construtor nesta rodada.

## 01/01 07:04 · sessao 3f8bfb1ccde9 · - · - · origem=Ronald (tmux)

- **TRIAGEM-OFFLINE-SEM-CAMERA — ESPERA PALAVRA.** A falha permanece. A triagem offline desabilita o botão principal, tenta abrir a câmera e, se falhar, mostra «Camera indisponivel — contate o supervisor» e esconde a confirmação. A batida não chega à fila. Online, libera sem selfie. A v2 e o armazenamento offline já aceitam foto ausente. `app/templates/ponto/triagem/apto.html:156-164,211-256,282`; `app/templates/ponto/bater_ponto_v2.html:391-423`; `app/static/pwa.js:107-123`; L-030 `app/docs/LEIS.md:78`. O saldo da obra-mãe ficou registrado em 30/12, esperando Ronald (`app/docs/BACKLOG.md:2836-2837`). Corte literal de 29/12 ordenou somente medida e contrato (`app/docs/CORTES.md:3793`). [nao medido] Colabs/dias/minutos. Sonda semanal desde 01/12, usuários do site, iPhone e uso do app. Teto proposto 2 voltas. Eventual registro de juiz cruza Pirâmide (`app/core/juizes.py:1231-1234`; `app/docs/CORTES.md:4702-4713`). **Autoriza retomar somente o item 6 após medir e provar RED offline?**

- **CALENDARIO-DE-FOLGAS-ARQUIVA-NAO-APAGA — ESPERA PALAVRA.** A lista permite criar e editar, sem excluir ou arquivar (`app/escala/urls.py:36-39`; `app/templates/escala/folga_calendarios_lista.html:8-48`). Exclusão pelo ORM ainda apaga origem das fotos, referência do vínculo e calendário padrão e elimina tamanhos (`app/escala/models.py:145-149,1149-1153,1863-1889`). O modelo não tem campo de arquivo (`:1831-1859`). [nao medido] Exclusões em produção. Sonda por calendário, vínculos, padrões e fotos materializadas, com datas e pessoas. Cruzamento com `app/colaboradores/services/vinculo.py:197-208,495-535`, escritor que troca e herda calendário; a lista de atos lê o histórico (`app/core/atos_de_gestao.py:303-307,443`). Teto proposto 2 voltas, migration e eventual alteração de escala/vínculo exigem ! (`CLAUDE.md:193-196`). O corte de 27/10 foi só registro (`app/docs/CORTES.md:795`). O de 20/11 exige aval próprio com censo fechado, atrás da F5, CADEIA e FERIADO (`:979`). O121 fechou posteriormente (`app/docs/BACKLOG.md:1419`). **Autoriza abrir a fatia de arquivamento após fechar o censo?**

## 01/01 07:04 · sessao b0c883137436 · - · - · origem=Ronald (tmux)

**UI-PAINEL-FILA-OPUS-V5** permanece registrada como POS-20. A chegada estrutural segue em 19/20, conforme `app/docs/CORTES.md:874,3747`. A reforma da ficha exclui expressamente esta fila em `app/docs/CORTES.md:5045`.

| Item | Saída | Evidência |
|---|---|---|
| 1 | LISTA AO DP | API entrega data civil da conversa, painel entrega dia do juiz. Absorvido por DATA-EVENTO-CRU. `app/api/views.py:1166`, `app/chamados/juizes.py:373`, `app/docs/BACKLOG.md:2759`. |
| 2 | JA FAZ | Contadores de Avisos e Chamados vêm da projeção, com menus separados conforme corte posterior. `app/core/views.py:257`, `app/docs/CORTES.md:2423`, `app/docs/BACKLOG.md:1324`. |
| 3 | FECHAR | Prosa registra RED histórico, sem dano demonstrado. `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:6`. |
| 4 | FECHAR | Mutantes ORM implementados; execução e logs [nao verificado]. `app/colaboradores/tests/ui_painel_fontes.py:57`. |
| 5 | FECHAR | Faixa ainda pode enganar para colaborador sem usuário. Alcance [nao medido]. `app/colaboradores/models.py:353`, `app/colaboradores/views.py:1183`, `app/templates/colaboradores/partials/painel_colaborador.html:196`. |
| 6 | FECHAR | Soma chamados e perguntas permanece deliberadamente testada. Dano [nao verificado]. `app/templates/colaboradores/partials/painel_colaborador.html:39`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:123`. |
| 7 | FECHAR | Rito de pouso já estipulado pela L-107. `app/docs/LEIS.md:135`. |
| 8 | FECHAR | Mutantes de origem existem; lacuna específica de catálogo [nao verificado]. `app/colaboradores/tests/ui_painel_fontes.py:20`, `app/chamados/tests/test_pergunta_no_app.py:247`. |
| 9 | FECHAR | Absorvido pelo censo DATA-EVENTO-CRU. `app/docs/BACKLOG.md:2759`. |

Sondas mínimas para 1, 5 e 6 são comparação da data apresentada com o juiz, contagem de colaboradores sem usuário com badge e interseção entre chamados e perguntas da mesma disputa. Medição própria [nao medido]. O registro DATA-EVENTO-CRU traz 1 colaborador/1 dia na competência 11 e zero na 12, em 19/12, sem discriminar esta tela (`app/docs/BACKLOG.md:2759`).

Itens 5 e 6 compartilham `app/templates/colaboradores/partials/painel_colaborador.html` com a ficha dentro da PILULA. O corte `app/docs/CORTES.md:5027-5045` preserva essa parte da ficha. Nenhum aval específico de espera da palavra foi localizado para 1, 5 ou 6 [nao verificado]. Teto sugerido de zero voltas de construção, pela entrada `CLAUDE.md:267-283`.

## 01/01 07:03 · sessao 0703ddaa5b08 · - · - · origem=Ronald (tmux)

- **E4-8-FORA-VINCULO — FECHAR a entrada independente.** Continua na fila, com dono CADASTRO. O relatório ainda cobra toda célula irregular, mesmo quando a grade retorna `fora_vinculo`; a hipótese pós-demissão para ativo mudou, pois o juiz distingue desligamento efetivado. [nao medido]. Sonda por competência cruzando grade real, D4, cadastro e dias cobrados. Casos confirmados seguem ao DP, pela L-099. Teto 0 voltas. Alterar vínculo exige `!`. O corte O50 de 19/12 excluiu expressamente este caso. `app/docs/BACKLOG.md:2873`, `app/relatorios/furos.py:140-162`, `app/escala/services/leitor_celula.py:36-71`, `app/ponto/status_dia.py:299-302`, `app/docs/CORTES.md:1168-1175`, `app/docs/LEIS.md:67,124`.

- **E4-8-ROTULO-OK — FECHAR.** A frase antiga permanece e pode descrever incorretamente decisões `coberta` ou `cobranca_indevida`. O relatório já cobra somente `irregular`. [nao medido]. Sonda por competência, exportação, status, rótulo e veredito, conferindo marcos reais. O rótulo fica gravado pela porta e o comando existente só completa status nulo. Relavra cruzaria `app/ponto/services/cartorio.py` e o juiz D4, registrado para a PIRÂMIDE. Conflito específico com a cópia guardada [nao verificado]. L-124 conserva passado até fato novo e prevê backfill único. Exportada exige `!`. Teto 0 voltas sem dano produtivo provado. `app/docs/BACKLOG.md:2876`, `app/ponto/status_dia.py:33,155-165,299-302`, `app/relatorios/furos.py:150-152`, `app/ponto/portas/celula.py:1848-1869`, `app/ponto/services/cartorio.py:995-1013`, `app/core/juizes.py:204-208`, `app/docs/LEIS.md:147`, `app/docs/CORTES.md:866,5065`.

## 01/01 06:57 · sessao 1f2270a714b9 · ENTRADA-LOTE12-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: [nao verificado]

Não consegui acessar as ferramentas de leitura nesta execução. A conferência do commit permanece pendente. Os dados raspados, sozinhos, não permitem decidir a abertura das obras. [nao verificado]

## 01/01 06:56 · sessao deacbe345ea9 · ENTRADA-LOTE12-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: [nao verificado]

Triagem incompleta. Os dez registros fornecidos permitem identificar os casos de origem, mas a leitura do código deste commit e dos cortes vigentes não foi realizada. [nao verificado]

- Reabrir: 29.292 chamados com oferta recusada, medidos em 17/12. Cliques não medidos. [nao verificado]
- Férias: `ValidationError` registrado como causa de erro 500. [nao verificado]
- Empresas visíveis: falta confirmar o alcance e as portas irmãs. [nao verificado]
- O47: 272 de 693 registros sem IP em 25/09, com absorção registrada pelo O43 em 07/12. [nao verificado]

Nenhuma obra está autorizada a abrir com base nesta verificação incompleta.

## 01/01 06:55 · sessao 7881b11b38a2 · ACABAMENTO-LAUDO-FILA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: preservar leitura de fotos antigas e reforçar ausências nos testes | onde: app/folha/retrato_folha.py:124

**1. Os cinco leitores**

- Lista da Folha, apresentação. `app/folha/views_gestao.py:51`
- Lista anterior, apresentação. `app/folha/views_retrato.py:342`
- PDF, apresentação. `app/folha/views_retrato.py:481`
- Gaveta do Raio-X, apresentação. `app/folha/views_retrato.py:576`
- Gaveta individual, que já usava `br`. `app/folha/retrato_folha.py:1365`
- O filtro compara a data gravada antes da formatação. Nenhuma gravação ocorre nessa função. `app/folha/retrato_folha.py:115`
- A busca em `bin/tests` não encontrou leitor desse texto. Execução dos selos de host [nao verificado].

**2. Entrada estranha — bloqueio 1**

- `''` continua vazio. `None` antes aparecia como `None` nos quatro leitores alterados, agora aparece vazio. `app/core/filtro.py:298`
- Número positivo ou booleano verdadeiro lança `TypeError` em `br`, enquanto antes `str` devolvia texto. `app/core/filtro.py:303`
- A regressão ocorre sem filtro de período. Com filtro, valores incompatíveis já podiam falhar na comparação. `app/folha/retrato_folha.py:1569`
- Fotos sem a chave continuam funcionando. A existência de fotos com datas inválidas em produção é [nao verificado].

**3. Virada do ano**

- Competência 01/2027 cobre 21/12/2026 a 20/01/2027. Com a competência visível, DD/MM identifica unicamente o dia. `app/ponto/janelas.py:22`, `app/templates/folha/_gestao_barra.html:4`

**4. Testes** [nao verificado]

- Dia a dia, HE e dois donos — preserva as conferências e acrescenta a integridade da foto. `app/folha/tests/test_gestao_folha.py:329`
- R3 — preserva busca, pessoas e recolhimento. `app/folha/tests/test_gestao_folha.py:712`
- R4 — preserva detalhe individual e acrescenta conferência do Raio-X. `app/folha/tests/test_gestao_folha.py:727`
- R5 — preserva período, contagem e saldo, rejeitando também ISO. `app/folha/tests/test_gestao_folha.py:759`
- Tela e PDF — preservam associação entre motivo e dia, contagem e foto, exigindo DD/MM. `app/folha/tests/test_retrato_por_que_por_dia.py:401,483`
- `_rotulo_projetado` — preserva as três conferências de significado dos motivos. `app/folha/tests/test_retrato_por_que_por_dia.py:1594,1663`
- Navegador A — mantém presença dos dois dias. `app/folha/tests/test_smoke_gestao_folha.py:466`
- Navegador B — mantém presença de 04/09 e ausência de 02/09. `app/folha/tests/test_smoke_gestao_folha.py:471`
- Navegador na janela — mantém presença de 02/09 e ausência de 07/09. `app/folha/tests/test_smoke_gestao_folha.py:520`
- **Bloqueio 2:** nenhuma ausência procura somente o formato antigo, porém as ausências agora aceitam vazamento misto de datas ISO. Exemplo concreto seria B mostrar 04/09 junto com 2026-09-02. `app/folha/tests/test_gestao_folha.py:744`, `app/folha/tests/test_smoke_gestao_folha.py:471,520`
- Os cinco defeitos plantados têm testes que falham, segundo `x_2_placar.txt:2-6`. Cura com 1.877 testes e 27 pulados, `x_2_placar.txt:1`. [nao verificado]
- Teto pelo patch fornecido, produto 4/6 e testes 30/30. Conferência independente sobre a base [nao verificado]. [nao verificado]

**5. ISO ainda visível**

- Lista, gavetas e PDF examinados, nenhuma ocorrência explícita restante nos motivos diários. `app/templates/folha/_gestao_lista.html:47`, `app/templates/folha/_retrato_o_que_fazer.html:36,46`, `app/folha/views_retrato.py:483,576`

**6. Mensagem e LEI-AKITA**

- Coerentes com o corte, com a origem única, a testemunha e os leitores. A gaveta compreende Raio-X e ficha individual. `app/docs/CORTES.md:4338`, `app/folha/retrato_folha.py:105`, `app/folha/tests/test_gestao_folha.py:343`
- Hash e mensagem efetivamente gravada no Git [nao verificado]. A cópia disponível não contém o repositório Git.

## 01/01 06:48 · sessao 4bacbcfe573d · GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: registrar fila e seguir para pouso | onde: CLAUDE.md:175 [nao verificado]

**1. Encerramento**

- Uma pergunta encerrada: **1 linha**, mesmo que a disputa continue aberta. app/chamados/models.py:2385–2403.
- Todas as perguntas encerradas: **N linhas**, uma por pergunta efetivamente encerrada. app/core/atos_de_gestao.py:374,626.
- Duas escolhidas, uma recusada pela porta: **1 linha nova**. Reenvio sem novo encerramento: zero. app/chamados/tests/test_c7_tela_admin_encerra.py:513–533.
- Cada frase mostra o dia da pergunta (`data_evento`). O Histórico registra o ato no dia do clique. app/core/atos_de_gestao.py:188,472,593.
- O fechamento da disputa não acrescenta outro ato. O registro do sistema continua sendo efeito. app/core/atos_de_gestao.py:331,457.

**2. Resolver**

Sim. Passa `perguntas=[p.pk]` à mesma porta, com a conta de quem clicou. app/ponto/services/veredito_celula.py:324; app/chamados/models.py:2385–2390.

**3. Mensagem e placar**

- A mensagem fornecida corresponde ao código. A origem permanece única e a gravação permanece igual. x_5_mensagem.txt:3–5; app/core/atos_de_gestao.py:374,577–590.
- Os 200 casos históricos citados na mensagem e sua gravação efetiva no commit estão [nao verificado]. [nao verificado]
- Placar fornecido: 107 testes passaram e os nove defeitos plantados foram detectados. x_2_placar.txt:1–10. [nao verificado]
- Teto respeitado: produto **16/30**, testes **60/60**, pelo patch x_3. app/core/atos_de_gestao.py:336–588; app/core/tests/test_painel_campo.py:19–894.

**4. Destino da primeira leitura**

- Encerramento parcial corrigido. O dado mostra um caso em produção alcançado pela nova regra. x_6_medida.txt:3; app/core/atos_de_gestao.py:374.
- Mensagem fornecida conferida. Permanecem três itens na fila:

  1. Confirmação sem célula. Zero casos em 691 confirmações medidas. x_6_medida.txt:2; CLAUDE.md:169–171.
  2. Cobertura explícita de ator sistema e ordem invertida no mesmo instante. app/core/tests/test_painel_campo.py:351–385.
  3. Registro da importação de feriados em obra própria. app/core/views_config.py:147.

## 01/01 06:45 · sessao 920fc97f41bf · ACABAMENTO-LAUDO-FILA · construtor · origem=Code

RESUMO: achado | proximo: sessão validar suíte e mutante | onde: app/folha/tests/test_smoke_gestao_folha.py:466

- **T-1:** Presenças e ausências corrigidas para DD/MM nas linhas 466, 471 e 520.
- **T-2:** Ausências redundantes removidas em `app/folha/tests/test_gestao_folha.py:718,738,744`. Conferência da foto reunida na linha 343.
- **T-3:** Datas ISO preservadas nos filtros, endereço e foto (`test_smoke_gestao_folha.py:515,521`, `test_gestao_folha.py:342,343`).

**Teto contra `HEAD~1`**

| Categoria | Linhas inseridas | Limite |
|---|---:|---:|
| Produto | 4 | 6 |
| Testes | 30 | 30 | [nao verificado]

Nenhuma linha inserida ultrapassa 160 colunas.

**RED-CERTO:** mutante proposto em `app/folha/retrato_folha.py:124`, trocando `map(br, datas)` por `map(str, datas)`. Deve falhar em `test_smoke_gestao_folha.py:466`. Execução [nao verificado].

A busca não encontrou outro leitor desse texto no formato antigo nos testes examinados. [nao verificado]

Diff entregue na cópia. Produto intacto. Certificação da suíte pendente [nao verificado]. [nao verificado]

## 01/01 06:43 · sessao 0b4f9023f2aa · GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e suíte | onde: app/core/atos_de_gestao.py:374

- **T-1:** aplicada a regra `pergunta_encerrada_pelo_admin` com `_sobre_dia`. O fechamento da disputa volta a ser efeito. `app/core/atos_de_gestao.py:374–375`
- **T-2:** a tabela exige “Encerrou a pergunta de Caio Turno do dia 22/12/2026” e ausência de frase para `disputa_fechada`. `app/core/tests/test_painel_campo.py:892–894`

**Teto contra `HEAD~1`**

| Arquivo | Linhas acrescentadas | Teto |
|---|---:|---:|
| `app/core/atos_de_gestao.py` | 16 | 30 |
| `app/core/tests/test_painel_campo.py` | 60 | 60 |

Maior linha acrescentada com 120 colunas, conferida no diff.

**Mutante a plantar** (`app/core/atos_de_gestao.py:374`)

```python
Regra(_t('PerguntaDisputa', 'pergunta_encerrada_pelo_admin'), 'ponto',
      _sobre_dia('encerrou a pergunta de')),
```

Troca proposta: apagar essas duas linhas. `FrasesTest.test_uma_frase_por_ato` deverá falhar ao receber `[]` em vez da frase esperada (`app/core/tests/test_painel_campo.py:959`).

RED, mutante e suíte aguardam execução pelo Code [nao verificado]. [nao verificado]

## 01/01 06:43 · sessao abb602f8055b · TROCA-POSTO-FILA-2 · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: conferir histórico e trilha antiga | onde: app/colaboradores/services/vinculo.py:1276

1. **Escritor:** o único escritor de produto encontrado grava `EscalaColaborador`, preservado por `evento`. `app/colaboradores/services/vinculo.py:1282`, `app/core/observ.py:139`.
2. **Índice:** igualdade por modelo, objeto, ação e início no JSON, com `ORDER BY pk LIMIT 1`. A consulta permite usar o índice composto. `app/colaboradores/services/vinculo.py:1276`, `app/core/models.py:378`.
3. **RED correto:** sem a cura, a trilha alheia vence pelo menor PK e a segunda troca herda `True` indevidamente. Cai na linha 225. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:215`.
4. **Trecho que sobrevive aos dois defeitos:** a primeira troca para C força `True` pela marca declarada do posto. As asserções 221 e 222 passam também nos mutantes. `app/colaboradores/services/feriado_do_posto.py:203`.
5. **Placar:** cura verde, 11 testes. Ambos os defeitos foram pegos. `x_2_placar.txt:1-3`. [nao verificado]
6. **Teto:** 1 linha de produto e 19 de teste, dentro de 3 e 20. `x_1_entrega.patch:1-39`. [nao verificado]
7. **LEI-AKITA:** origem, testemunha, RED, zero juízes novos e padrão coerentes com a entrega. `x_3_pedido.md`, `app/docs/GLOSSARIO.md:11`.

**Fila**

- Histórico indisponível na cópia sem `.git`. Escritores antigos e existência de trilha com modelo diferente ou vazio em produção [nao verificado].
- Plano efetivamente escolhido pelo banco e impacto em vínculos reais [nao verificado].
- Mensagem do commit indisponível [nao verificado]. [nao verificado]
- O censo `quem-mais-le=ninguém` vale para produto. Há outro leitor de teste sem filtro de modelo. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:259`.

## 01/01 06:40 · sessao f3486a13d704 · GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: devolver ao construtor | onde: app/core/atos_de_gestao.py:365

**Bloqueios**

1. **Confirmação sem nome e dia.** Se a célula for apagada, a frase vira “Confirmou o trabalho de um colaborador”. O próprio escritor também admite `objeto_id=0` quando não existe célula. app/core/atos_de_gestao.py:64,188,467,604; app/ponto/services/veredito_celula.py:723.
2. **Encerramento parcial invisível.** O admin pode encerrar perguntas escolhidas com sucesso e deixar a disputa aberta. Nesse caso, grava `pergunta_encerrada_pelo_admin`, que continua sendo efeito do sistema. Um clique humano fica sem ato. app/chamados/models.py:2385,2403; app/core/atos_de_gestao.py:374,459.

**Conferência das nove perguntas**

1. **Corrigir e validar.** Um escritor, três entradas: detalhe, fio e Resolver dia. Todas passam a mesma pergunta, conta e request à validação. app/chamados/views.py:600; app/chamados/services/fio.py:1197; app/ponto/services/veredito_celula.py:340; app/chamados/services/acoes_disputa.py:524,533.
   - Conta nula não casa com outra conta nula na igualdade SQL. O ator de sistema mantém sua precedência. app/core/atos_de_gestao.py:331,584.
   - Correção persistida seguida de recusa conserva a frase da correção. A devolução continua efeito. app/chamados/services/acoes_disputa.py:535; app/chamados/services/validacao.py:335.
   - Dois cliques independentes dentro dos dez segundos permanecem indistinguíveis, conforme o corte adotado. Ocorrência em produção [nao verificado]. app/core/atos_de_gestao.py:583.

2. **Confirmar trabalho.** Um escritor com `acoes`. A lavra automática usa outras chaves. O lote do Resolver dia grava por data, com a conta de quem clicou. O outro chamador interno usa `faltou`. app/ponto/services/veredito_celula.py:723; app/ponto/portas/celula.py:1945,1960; app/ponto/views.py:3671; app/ponto/services/declarar_dia.py:245.

3. **Encerrar.** As duas entradas encontradas são humanas. A seleção de várias perguntas produz uma linha se fechar a disputa inteira e zero se permanecer aberta, conforme o bloqueio 2. app/chamados/views_disputa_admin.py:67; app/ponto/services/veredito_celula.py:324; app/chamados/models.py:2403,2420.

4. **Arquivar.** O extra entra em `valor_depois`. Os dois comandos com autor indicado carregam `lote`. O comando `arquivar_prescritos` não carrega essa chave, mas assina com o usuário sistema e recebe o ator de processo. app/chamados/services/arquivo.py:130; app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:95; app/chamados/management/commands/arquivar_competencia_encerrada.py:291; app/chamados/management/commands/arquivar_prescritos.py:89; app/core/observ.py:22,123.

5. **Feriado.** Cadastro manual grava `criar` com nome e data. A importação não grava essa ação. A gaveta e Atividades usam escape de template, e o PDF chama `escape` explicitamente. app/core/views_config.py:90,147; app/templates/core/partials/_painel_campo_dia.html:26; app/templates/core/config/_contas_setores_atividades.html:22; app/core/relatorio_pdf.py:80.

6. **Ordem.** Somente as validações reconhecidas como consequência da correção perdem a frase anterior. As quatro promoções restantes eram efeitos. Sistema continua vencendo. app/core/atos_de_gestao.py:331–390,457.

7. **Leitores.** A classificação permanece centralizada nos cinco leitores. Atividades conserva também os acessos, conforme seu contrato anterior. app/core/atos_de_gestao.py:590,665,702,749; app/core/views_painel_campo.py:83,144,200; app/core/views_contas_setores.py:393.

8. **Testes.** As frases esperadas são literais, com comparação da lista inteira. A correção usa a porta real. Nenhum defeito plantado escapou e os 73 testes passaram no placar fornecido. app/core/tests/test_painel_campo.py:351,881,958; x_2_placar.txt:1–10.

9. **Mensagem.** A declaração LEI-AKITA fornecida é coerente com a fonte única e seus leitores. A mensagem efetiva do commit está [nao verificado]. app/core/atos_de_gestao.py:577,665,702,749.

**Teto e produção**

- Produto **16/30**. Teste **60/60**, pelo patch fornecido. app/core/atos_de_gestao.py:336,349,365,374,389,582; app/core/tests/test_painel_campo.py:19,29,351,877.
- Sem consulta adicional por linha. O `Exists` permanece no SQL e os alvos são carregados por modelo. app/core/atos_de_gestao.py:493,582.
- Maior tempo diário medido passou de 85 para 100 ms. Última atividade passou de 20 para 31 ms. Lentidão visível na tela [nao verificado]. x_6_producao.txt:2–18. [nao verificado]

**Fila**

1. Cobrir explicitamente precedência com ator de sistema e ordem invertida no mesmo instante. app/core/tests/test_painel_campo.py:351.
2. Registrar o clique de importação de feriados em obra própria. app/core/views_config.py:147.
3. Conferir a mensagem efetiva do commit, indisponível na cópia. [nao verificado]. [nao verificado]

## 01/01 06:40 · sessao d826d96d8ea9 · TROCA-POSTO-FILA-2 · construtor · origem=Code

RESUMO: achado | proximo: certificar RED e mutantes na sessão | onde: app/colaboradores/services/vinculo.py:1276

- **T-1** — Filtro `modelo='EscalaColaborador'` acrescentado, aproveitando o índice composto existente. `app/colaboradores/services/vinculo.py:1276`, `app/core/models.py:378`.
- **T-2** — Teste com trilha de outro modelo, PK menor, duas trocas e conferência da chave final no vínculo e na trilha. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:210`.

**Teto conferido**

| Arquivo | Entradas | Teto |
|---|---:|---:|
| `vinculo.py:1276` | 1 | 3 |
| `test_troca_de_posto_leva_a_escala.py:210` | 19 | 20 |

Sintaxe válida, `git diff --check` limpo e maior linha acrescentada com 132 colunas.

**Dois defeitos para plantar**

1. Em `vinculo.py:1276`, trocar `modelo='EscalaColaborador', objeto_id=ec.pk` por `objeto_id=ec.pk`. A trilha alheia vence pelo PK.
2. Em `vinculo.py:1278`, trocar `primeira.valor_antes['trabalha_em_feriado']` por `primeira.valor_depois['trabalha_em_feriado']`. A segunda troca herda `True` indevidamente.

Ambos devem derrubar `test_troca_repetida_herda_chave_da_trilha_do_proprio_modelo`, na asserção da linha 225.

**Sem prova** — RED executado, verde, morte dos mutantes e desempenho real da consulta [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 01/01 06:36 · sessao 9c540d92cd51 · ACABAMENTO-LAUDO-FILA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e suíte, seguido do opus verificador | onde: app/folha/retrato_folha.py:105

### Cura entregue

- **T-1.** `motivos_diarios` formata em DD/MM usando `br`. A opção `formatar_data` saiu. Os cinco leitores recebem o mesmo formato. `app/folha/retrato_folha.py:105,124,1365`, `app/folha/views_gestao.py:51`, `app/folha/views_retrato.py:342,481,576`.
- **T-2.** O recorte continua comparando datas ISO antes da formatação. A testemunha confere `datas` e `motivos_por_dia` da foto. `app/folha/retrato_folha.py:115-124`, `app/folha/tests/test_gestao_folha.py:339-344`.
- **T-3.** Expectativas atualizadas antes da cura. A sonda isolada reproduziu o vermelho original e passou após a alteração. `app/folha/tests/test_gestao_folha.py:333-335`.

### Testes alterados [nao verificado]

| Teste | Motivo | Onde | [nao verificado]
|---|---|---|
| `test_o_dia_a_dia_o_detalhe_da_he_e_os_dois_donos_saem_como_foram_gravados` | DD/MM e integridade da foto | `test_gestao_folha.py:329` |
| `test_R3_tipo_exato_e_busca` | Detalhe recolhido | `test_gestao_folha.py:713` |
| `test_R4_linha_e_detalhe_individual` | Datas na linha aberta e na lente | `test_gestao_folha.py:729` |
| `test_R5_periodo_e_saldo` | Datas apresentadas dentro do período | `test_gestao_folha.py:763` |
| `test_RED_linha_nova_cada_data_sob_seu_motivo` | Formato exato na tela anterior | `test_retrato_por_que_por_dia.py:401` |
| `test_RED_linha_nova_cada_data_sob_seu_motivo_no_PAPEL` | Formato exato no PDF | `test_retrato_por_que_por_dia.py:483` |

Três testes tiveram sua expectativa atualizada pelo auxiliar compartilhado `_rotulo_projetado`, em `app/folha/tests/test_retrato_por_que_por_dia.py:1594`:

- `test_fato_em_ausencia_SEM_par_realizado_ZERO_o_rotulo_nao_afirma_trabalho` — linha 1663.
- `test_fato_em_ausencia_COM_realizado_o_rotulo_nao_exige_par` — linha 1677.
- `test_nunca_bateu_com_batida_RETRATADA_o_rotulo_nao_nega_o_registro` — linha 1691.

### Quatro defeitos para plantar

| Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `map(br, datas)` | `map(str, datas)` | `test_R4_linha_e_detalhe_individual` |
| `_data_no_periodo(data, de_data, ate_data)` | `_data_no_periodo(br(data), de_data, ate_data)` | `test_R5_periodo_e_saldo` |
| `datas.append(data)` | Acrescentar `par['data'] = br(data)` na linha seguinte | `test_o_dia_a_dia_o_detalhe_da_he_e_os_dois_donos_saem_como_foram_gravados` |
| `map(br, datas)` | `map(br, datas[:1])` | `test_RED_linha_nova_cada_data_sob_seu_motivo` |

Os quatro mutantes falharam na sonda isolada de `app/folha/retrato_folha.py:117-124`. A execução dos respectivos testes pelo Code está [nao verificado].

### Teto

| Categoria | Entraram | Limite |
|---|---:|---:|
| Produto | 4 | 6 |
| Testes | 28 | 30 | [nao verificado]
| Maior linha acrescentada | 114 colunas | 160 |

`git diff --numstat HEAD` e `git diff --check HEAD` conferidos nos três arquivos alterados.

**Sem prova pendente de certificação:** suíte, renderização integrada, testes com banco e parecer do opus [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 01/01 06:31 · sessao ac7071623bc2 · GESTAO-DE-CAMPO-PAINEL-ATOS-SALDO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e suite | onde: app/core/tests/test_painel_campo.py:351

**Cura entregue na cópia.**

| Decisão | Implementação |
|---|---|
| T-1 | Validações da mesma pergunta e conta, em até 10 segundos, viram efeito. `app/core/atos_de_gestao.py:336,582` |
| T-2 | Confirmação de trabalho sem erros. `app/core/atos_de_gestao.py:365` |
| T-3 | Encerramento manual das perguntas. `app/core/atos_de_gestao.py:374` |
| T-4 | Arquivamento individual. `app/core/atos_de_gestao.py:389` |
| T-5 | Cadastro de feriado. `app/core/atos_de_gestao.py:349` |
| T-6 | Frases próprias e precedência do ator sistema. `app/core/atos_de_gestao.py:331,349,365,374,389` |
| T-7 | Caso de origem, limites temporais, efeitos, última atividade e vizinhos das frases. `app/core/tests/test_painel_campo.py:351,883` |

**Teto conferido pelo diff**

- Produto: **16/30** linhas acrescentadas.
- Testes: **60/60** linhas acrescentadas. [nao verificado]
- Maior linha acrescentada: 120 colunas.
- Sintaxe Python e `git diff --check` aprovados nos dois arquivos.

O teto de nove consultas permanece exigido em `app/core/tests/test_painel_campo.py:841`.

**Seis defeitos para plantar**

| Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `da_correcao=True` na regra de efeito | Apagar a regra inteira | Correção duplicada, `test_painel_campo.py:369` |
| `criado_em__gte=OuterRef('criado_em') - MESMO_CLIQUE` | Retirar o filtro | Validação aos 11 segundos, `test_painel_campo.py:384` |
| `valor_depois__has_key='acoes', valor_depois__erros=[]` | Retirar ambas as condições | Lavra e trabalho com erro, `test_painel_campo.py:886` |
| `valor_depois__motivo_fechamento='admin_encerra'` | Retirar a condição | Fechamento automático, `test_painel_campo.py:894` |
| `& ~Q(valor_depois__has_key='lote')` | Retirar a condição | Arquivos em lote, `test_painel_campo.py:896` |
| `_t('Feriado', 'criar', valor_depois__has_key='nome')` | Apagar a regra do feriado | Cadastro do Natal, `test_painel_campo.py:898` |

**Pendente de prova:** RED executado, mutantes, suite e custo efetivo das consultas [nao verificado]. A correção usa a porta real, enquanto a confirmação do trabalho é exercitada pela trilha em `app/core/tests/test_painel_campo.py:356,373`.

Sem commit. [nao verificado]

## 01/01 06:30 · sessao 61847f471d5d · ENTRADA-LOTE11-0101 · leitura · origem=Code

RESUMO: achado | proximo: CENTRAL-FILTRO-500, corrigir a entrada dos filtros | onde: app/chamados/services/painel.py:114

**Entrada de obra — 01/01/2027**

- Usei o anexo fornecido, pois `x_1_linhas.md` e `.git` não estavam disponíveis. O HASH ficou [nao verificado].
- Aplicam-se ENTRADA-DE-OBRA, L-099 e PARADA 2. FECHAR e JA FAZ têm teto zero. OBRA tem teto proposto de uma volta. Escrita em escala, vínculo ou competência exportada exige !. `CLAUDE.md:193-196,255-283`, `app/docs/LEIS.md:124`.
- **Conversa:** staff e membros de `dp_rh`, `gestor` ou `admin_ti` passam pelo juiz atual. A gaveta e o fio completo consultam todos os chamados da pessoa selecionada. A gaveta também marca mensagens como lidas. A autorização por departamento governa os atos. `chamados/views.py:44,55,788,1050-1070`, `chamados/services/fio.py:635-650`, `chamados/utils.py:76`.
- **Ronald já decidiu o alcance:** a conta de Campo não entra pelo computador, o perfil Supervisor de Posto fica sem ninguém até outra palavra e a limitação por base espera autorização para construir. O filtro Supervisor da Central é filtro de lista, expressamente sem mudança de permissão. `CORTES.md:3655-3661,3292-3300,4796-4813`. Quantidade atual de contas que excedem seu alcance [nao medido].
- **Trilha da troca:** acrescentar `modelo='EscalaColaborador'` à consulta existente aproveita o índice composto. A lista dos 71 já recebeu !: 37 correções realizadas, 34 divergências restantes. Quantos ainda usarão essa consulta [nao medido]. `vinculo.py:1276-1282`, `core/models.py:378`, `BACKLOG.md:897`, `CORTES.md:4795`.
- **Pousos:** Central em 31/12 às 20:05 e peças seguintes até 01/01 às 05:40, Troca às 10:15, Uniformes às 04:59 e 20:19, Gestão F4 às 12:05, Plano de Escalas com dois passos entregues. `BACKLOG.md:3123,897,3140,3111,3038`.
- O corte temporário manda registrar testes mais fracos e documentos até 03/01 às 21h, sem segurar as peças. Defeito visível admite a volta prevista. Direitos e dados gravados continuam sujeitos à autorização. `CORTES.md:4929-4942`. [nao verificado]
- Cruzamentos específicos aparecem abaixo. Os diffs guardados de O280, PILULA, gaveta, HAIKU e PIRÂMIDE estão [nao verificado]. A coluna Linha refere-se a `app/docs/BACKLOG.md`.

| Linha | Item | Saída | Motivo | Medida ou sonda mínima | Arquivo:linha |
|---|---|---|---|---|---|
| 3619 | Filtros dão 500 | OBRA | Conversão inválida reproduzida, cura estrutural conhecida. | Prova 31/12 13:11, uso real [nao medido] | `chamados/services/painel.py:116-130,295-298,439`, `BACKLOG.md:1987` |
| 3603 | 1. Alcance da conversa | ESPERA PALAVRA | Mudança de direito já reservada pelo Ronald. | Autoriza aplicar o recorte às conversas agora? | `CORTES.md:3661,3300`, `chamados/views.py:1053` |
| 3603 | 2. Consultas avulsas | FECHAR | Caminho avulso preserva o julgamento. | [nao medido] consultas por pergunta | `chamados/juizes.py:963-1000` |
| 3603 | 3. Reabrir | FECHAR | Contagem já reutilizada por disputa, custo residual desconhecido. | [nao medido] consultas por disputa | `chamados_tags.py:253-270`, `chamados/juizes.py:1989` |
| 3603 | 4. Resposta atrasada e ordem | FECHAR | Prova existente, embora com garantia menor de ordem. | [nao medido] repetir chegada invertida | `chamados/tests/test_smoke_central_limpa.py:381-404` |
| 3603 | 5. Frescor e três usos | FECHAR | Memo por instância, regressão na escrita ainda não demonstrada. | [nao medido] mudar data entre leituras nos três usos | `fio.py:73-93`, `materializacao.py:191,656,2219` |
| 3603 | 6. Perda do lote | FECHAR | Retorno avulso protege contra informação temporal divergente. | [nao medido] conversas por causa da perda | `chamados/services/fio.py:465-486` |
| 3603 | 7. Virada da hora | JA FAZ | Prova existente atravessa a mudança do relógio. | [nao medido] viradas em uso | `chamados/tests/test_conversa_em_lote.py:218-230` |
| 3603 | 8. Falha persistente das batidas | FECHAR | Carga pode ser repetida, custo desconhecido. | [nao medido] consultas após falha | `chamados/services/fio.py:737-751` |
| 3603 | 9. `marcos` e docstring | FECHAR | Parâmetro inutilizado, sem dano demonstrado. | [nao medido] leitores vivos | `chamados/services/raiox.py:191-228` |
| 3603 | 10. ERROR | FECHAR | Aumento registrado, causa ainda desconhecida. | 31/12, 525→755 linhas. Separar por operação | `BACKLOG.md:3603` |
| 3604 | 1. Holerite simultâneo | FECHAR | Corrida possível, publicação errada não demonstrada. | [nao medido] publicações durante troca | `holerite/motor.py:371,409` |
| 3604 | 2. Gerador simultâneo | FECHAR | Travas existentes, divergência concreta não demonstrada. | [nao medido] células após corrida | `escala/management/commands/gerar_celulas.py:347`, `vinculo.py:1242,1253` |
| 3604 | 3. Operacional, supervisão, API e gaveta | FECHAR | Ficha muda imediatamente, escala conserva o dia corrente. | [nao medido] divergências visíveis no dia da troca | `core/services/painel_op.py:254`, `core/views_supervisao_campo.py:44`, `api/views.py:365`, `gaveta_posto.py:27-50`, `CORTES.md:4453` |
| 3604 | 4. Semana do posto | FECHAR | Seleção semanal pode repetir pessoa entre postos. | [nao medido] duplicações pessoa-dia | `escala/services/semana_do_posto.py:76,136-144` |
| 3604 | 5. Erro da ficha no lote | FECHAR | Resposta técnica possível, transação preserva os dados. | [nao medido] falhas da ficha | `colaboradores/views.py:832-846` |
| 3604 | F2. Futuro no posto antigo | LISTA AO DP | Porta já trata futuros, localizar divergências residuais. | [nao medido] vínculos futuros divergentes | `vinculo.py:1247-1269` |
| 3604 | F3. Frase da recusa | ESPERA PALAVRA | Corte mandou registrar sem construir, sem prazo automático. | Autoriza corrigir apenas o conselho da recusa por folga? | `CORTES.md:4561,4590` |
| 3604 | F4. Ponto dobrado | FECHAR | Pontuação duplicada possível, sentido do laudo [nao verificado]. | [nao medido] mensagens de recusa | `colaboradores/views.py:785-789` |
| 3604 | F5. Dia editado sem vínculo | LISTA AO DP | Identificar célula sem vínculo ou geradora. | [nao medido] células nessa condição | `vinculo.py:1286-1290`, `ponto/portas/celula.py:371-373` |
| 3604 | F6. Ordem de trava | FECHAR | Mapa de travas já encerrou fatias pertinentes. | [nao medido] deadlocks nesta porta | `vinculo.py:240-263`, `BACKLOG.md:2241`, `CORTES.md:1189-1193` |
| 3604 | F7. Autor do fechamento | FECHAR | Evento da troca existe, autoria residual desconhecida. | [nao medido] fechamentos sem autor | `vinculo.py:752-759,1273,1281` |
| 3604 | F8. Recálculo por dia | FECHAR | Custo no clique ainda desconhecido. | [nao medido] callbacks e tempo por clique | `vinculo.py:1286-1290`, `ponto/portas/celula.py:642-659` |
| 3604 | F9. Teste vínculo sem posto | FECHAR | Falta de caso específico, dano não demonstrado. | [nao medido] vínculos sem posto | `test_troca_de_posto_leva_a_escala.py:100-147` | [nao verificado]
| 3608 | 1. Recusa restaura posto antigo | FATIA DE O280 | Snapshot pode desfazer vínculo posterior, cruza entrada do motor. | [nao medido] aceites anteriores a trocas posteriores | `vinculo.py:1136-1151`, `BACKLOG.md:3595` |
| 3608 | 2. Nome na recusa do lote | FECHAR | Texto sem nome, impacto operacional desconhecido. | [nao medido] recusas ambíguas | `colaboradores/views.py:785-789,835-846` |
| 3608 | 3. Retirar posto | JA FAZ | Ronald preservou o aviso atual e o vínculo. | [nao medido] retiradas no dia da troca | `CORTES.md:4454`, `colaboradores/views.py:863` |
| 3608 | 4. Consulta da trilha | OBRA | Falta predicado do modelo coberto pelo índice existente. | 31/12, 14–160 ms contra 1 ms por vínculo | `vinculo.py:1276-1282`, `core/models.py:378` |
| 3608 | 5. Diagrama `relavrar` | FECHAR | Parâmetro booleano, desenho incorreto sem dano funcional. | [nao medido] impacto documental | `ARQUITETURA.mmd:181`, `escala/folgas.py:703,752-776` |
| 3594 | 1. Ícone para afastado | FECHAR | Porta recusa corretamente, ícone permanece. | [nao medido] afastados que clicaram | `api/painel_do_app.py:55`, `uniformes.py:47` |
| 3594 | 2. Foto com localização | FECHAR | Original pode subir, presença efetiva de GPS desconhecida. | [nao medido] fotos com EXIF GPS | `uniformes/meus.html:92-112`, `uniformes.py:109-120` |
| 3594 | 3. Desfazer mídia | JA FAZ | Proteção geral já impede leitura pela porta antiga. | [nao medido] preservar teste da proteção | `core/media_protegida.py:11` |
| 3594 | 4. Pedido recusado | FECHAR | Frase genérica, sem dano contado. | [nao medido] recusados sem confirmação | `uniformes/_gaveta.html:6` |
| 3594 | 5. Teste migration | FECHAR | Prova presa à migration existente. | [nao medido] sem caso funcional | `test_uniformes_pessoa.py:274-276` | [nao verificado]
| 3594 | 6. Autor com CPF | LISTA AO DP | Cadastro do nome resolve exposição pelo fallback. | [nao medido] contas autoras sem nome | `uniformes.py:225-228`, `estrutura.py:428-429` |
| 3594 | 7. Sombra no desfazer | JA FAZ | Foto mascarada, motivo isento no estado atual. | Eventual reversão de migration exige ! | `bin/sombra_regras_pessoais.py:81,245` |
| 3594 | 8. Zebra e destaque | FECHAR | Aparência residual cruza CSS da PILULA. | [nao medido] linhas afetadas | `uniformes/lista.html:18`, `static/css/hasner-ponto.css:479` |
| 3594 | 9. Filtro após Separar | FECHAR | Retorna à casca, perda de contexto desconhecida. | [nao medido] separar com filtro ativo | `views_uniformes.py:127-135` |
| 3594 | 10. Envelope repetido | FECHAR | Contexto repetido, sem efeito funcional medido. | [nao medido] pedidos e retorno | `_filtro_ativos.html:17`, `uniformes/lista.html:11` |
| 3594 | 11. Painel reabre | FECHAR | Estado persistente deliberado. | [nao medido] voltar sem limpar estado | `botao_painel_situacional.html:40-51` |
| 3594 | 12. Limite dos testes | JA FAZ | Corte limitou a alteração a dois testes. | 31/12, dois testes autorizados | `CORTES.md:4787` | [nao verificado]
| 3594 | 13. Bloco atravessa 50 | FECHAR | Prova verde, abertos não paginados. | 31/12, 60 pedidos | `BACKLOG.md:3594`, `views_uniformes.py:101` | [nao verificado]
| 3594 | 14. Endereço antigo | FECHAR | Prova verde registrada no anexo. | 31/12, `next=/` | `BACKLOG.md:3594`, `core/respostas.py:38-48` |
| 3592 | 1. Palavra falta | ESPERA PALAVRA | Apresentação generaliza tipos distintos de ausência. | [nao medido] contar tipos e perguntar: suspensão, desligamento e declaração mostram coberto? | `ponto/services/espelho.py:415-422`, `CORTES.md:4383` |
| 3592 | 2. Tipo inativo | JA FAZ | Cadastro recusa inativar tipo referenciado. | [nao medido] conferir legado | `ponto/services/ausencia.py:2051-2077` |
| 3592 | 3. TXT anterior à 12 | JA FAZ | Corte preserva competências antigas, mudança exige !. | [nao medido] nenhum recálculo autorizado | `folha/export.py:131-146`, `CORTES.md:4214` |
| 3592 | 4. Datas ISO | OBRA | Formato visível diverge do corte aprovado. | [nao medido] renderizar uma linha | `folha/views_gestao.py:50-51`, `CORTES.md:4338` |
| 3592 | 5. PORTA_DO_FIO | FECHAR | Vocabulário histórico sem leitor vivo encontrado. | [nao medido] confirmar leitores | `folha/retrato_folha.py:1182-1190,1217` |
| 3606 | 1. Interrogação 24h | FECHAR | Nenhum afetado naquele instante. | 31/12 12:43, 0/25 | `ponto/services/espelho.py:818-821`, `BACKLOG.md:3606` |
| 3606 | 2. Falta saída futura | FECHAR | Mesmo censo, nenhum dano demonstrado. | 31/12 12:43, 0/25 | `ponto/services/espelho.py:904` |
| 3606 | 3. Casos de teste | FECHAR | Cobertura incompleta sem regressão medida. | [nao medido] testar antes e depois do marco | `ponto/tests/test_impar_tela.py:95` |
| 3618 | 1. Âncora sem raiz | FECHAR | Identificador diferente, destaque residual. | [nao medido] escalas fora da árvore editadas | `escala/views.py:562-564`, `_tipos_resultado.html:95` |
| 3618 | 2. Recusa do Excluir | FECHAR | Teste parcial, cadastro preservado. | [nao medido] verificar frase inteira | `escala/views.py:165-176`, `test_o122_etapa3_barra_e_lista.py:81` |
| 3618 | 3. Rolagem lateral | FECHAR | Persistência após passo dois [nao verificado]. | [nao medido] largura com cada gaveta aberta | `tipos_lista.html:103-118`, `_drawer_generico.html:4` |
| 3613 | 1. Férias de um dia | JA FAZ | Juiz inclusivo compartilhado pelas três portas. | 31/12 12:43, uso geral: uma pessoa/30 dias | `ferias/services.py:49-65`, `views_supervisao_campo.py:77,221`, `contas_setores.py:445` |
| 3613 | 2. Destaque no arrasto | JA FAZ | Soltar diretamente sobre destino elegível foi autorizado. | [nao medido] arrasto sem seleção | `_supervisores_script.html:509-544`, `CORTES.md:3987` |
| 3613 | 3. Busca com posto extra | FECHAR | Busca inclui nome do supervisor e praça. | [nao medido] termos reais e resultados | `views_supervisao_campo.py:38-41` |
| 3613 | 4. Clique contado novo | FECHAR | Deduplicação existente, gravação indevida desconhecida. | 31/12, 57 cliques até 3 s, 35/36 donos preservados | `_supervisores_script.html:342,458`, `BACKLOG.md:3613` |
| 3613 | 5. Enter segurado | FECHAR | Guarda de repetição existe, prova física pendente. | [nao medido] Enter após recusa contando atos | `_supervisores_script.html:756-760` |

**Cruzamentos e teto:** snapshot entra em O280 com teto a definir pela dona e ! antes de mudar vínculo. Espelho, recálculo e validação de ausência cruzariam `app/ponto/services/`. Zebra cruza `hasner-ponto.css` e eventual rolagem da moldura cruza `_drawer_generico.html`. Alterar a autoria da trilha alcançaria seu leitor `core/atos_de_gestao.py:337`. Nas três OBRA propostas, nenhuma alteração desses arquivos ou dos juízes guardados foi demonstrada necessária. `BACKLOG.md:3595,3126`, `CLAUDE.md:273-283`.

**CASO-DE-ORIGEM**
Central com filtro inválido gera 500, conforme prova de 31/12 às 13:11. `BACKLOG.md:3619`.
**ARQUIVOS**
`chamados/services/painel.py:114-135,202,295-298,439`, `core/sanitiza.py:11`, `chamados/tests/test_painel_colab_lixo.py:13`.
**decisoes**
Normalizar a entrada na origem, reutilizando a conversão segura da casa. Recusar filtro inválido sem ampliar o recorte.
**RED**
Testar os três identificadores inválidos, número excessivo e texto com nulo. Hoje a conversão e os filtros ORM recebem entrada inadequada. `painel.py:116-130`.
**leitores**
Lista, placar, gaveta, prévia de cobrança e arquivamento. `chamados/views.py:857,1033,1073`, `views_cobrar.py:175`, `views_arquivar.py:135`.
**escritores**
Nenhum novo. Preservar seleção e confirmação dos atos existentes. `views_cobrar.py:166-180`.
**perguntas de lei (número)**
0 pendentes. Cura técnica pela lei existente. `CLAUDE.md:197-206`.
**PROIBIDO**
Alterar permissões, motor, escala, vínculo, migration, competência exportada ou regra da fila. `CLAUDE.md:193-196`.
**TETO**
Uma volta, exclusivamente sanitização e sua prova. `CLAUDE.md:275-276`.

_2807 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
