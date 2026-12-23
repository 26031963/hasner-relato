# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 07:26** · publicado em **23/12/2026 07:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 07:26 · sessao 872ead200c10 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir os quatro bloqueios, medir na sombra e rodar a suite certificada | onde: app/ponto/services/declarar_dia.py:217

## 1. Regra e confronto dos leitores

Pelo CORTE-LU2-06-PAGA, a marca representa pagamento por empresa e competência. Pela GUARDA-10-B, a 10 continua recalculável e a 09 conserva sua proteção. `app/docs/CORTES.md:702`, `app/docs/PROMPTS.md:2967`.

| Leitor | Regra exigida | Resultado encontrado |
|---|---|---|
| Cobrança em massa | Excluir paga, identificar motivo e destino DP. | Conforme. `app/chamados/views_cobrar.py:100-128` |
| Cobrança individual | Mesma exclusão, preservando autorização e throttle. | Conforme. `app/chamados/views_cobrar.py:24-65` |
| Vigia do fio | Passivo pago pertence ao DP. | Destino correto, rótulo incorreto. `app/chamados/services/vigia_fio.py:827-835` |
| Tarefa do dia | Veto na extensão automática, preservando as tarefas do colaborador. | Conforme. `app/chamados/services/tarefa_do_dia.py:612-686` |
| Cartório | Respeitar as fronteiras existentes, agora alimentadas pelo K10/K9. | Conforme no caminho ordinário travado. `app/ponto/services/cartorio.py:1083-1099,1313-1330,1426-1434` |
| Célula | K9 protege a competência paga ou com holerite próprio publicado. | Proteção incompleta nas escritas e corridas descritas abaixo. `app/ponto/portas/celula.py:251-254,738-760` |
| Gerador | Incluir marca ativa nas janelas protegidas. | Enumerador conforme, aplicação incompleta. `app/ponto/management/commands/gerar_celulas.py:170-190` |
| HE | Excluir anterior paga, corrente paga da Central e vetar recusa automática. | Leitura conforme, escrita e desfazimento incompletos. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/ponto/services/gestao_he.py:477-480`, `app/ponto/portas/he.py:370-410` |
| Abandono | Vetar somente o alcance adicional. | Conforme, sob trava de Empresa. `app/ponto/management/commands/marcar_abandono_provisorio.py:77-105` |
| Pautas | Encaminhar ao DP, identificando a fonte verdadeira. | Parcial. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101-151`, `app/chamados/services/fabrica_da_celula.py:270-286` |
| Marcos | `paga` pelo K10, `exportada` pelo K6, holerite como evidência independente. | Conforme. `app/ponto/services/fechamento.py:1920-1937` |

## 2. BLOQUEIOS

### B1 — Aceite de folga pode gravar cadastro e encerrar o fio sem corrigir a célula

**Produtor real:** validação pelo cartão do chamado. `app/chamados/views.py:515-534`.

A sequência possível, com marca ativa e sem TXT, é a seguinte.

1. A validação comum chama `validar_pergunta` sem `ato_humano=True`. `app/chamados/services/acoes_disputa.py:27-31`.
2. A guarda de declaração da folga consulta exclusivamente K6 e permite a operação. `app/ponto/services/declarar_dia.py:108-127`.
3. A porta grava `FolgaDia`. `app/escala/folgas.py:526-536`.
4. A regeneração consulta K9 e pula a célula paga. `app/ponto/portas/celula.py:251-254,354-358`.
5. A declaração aceita os impedimentos como informação, fecha o fio e pode retornar sucesso. A validação fecha também a pergunta. `app/ponto/services/declarar_dia.py:179-194,221-240`, `app/chamados/services/validacao.py:597-612`.

**BLOQUEIA.** A marca introduz uma combinação nova de foto cadastrada, célula preservada e pergunta encerrada. A mesma operação precisa decidir integralmente o dia ou recusar integralmente o ato. Valor monetário afetado e quantidade de casos em produção [nao verificado].

### B2 — A recusa automática de HE pode atravessar a marcação

**Produtor real:** consumidor de eventos de célula, executado a cada minuto. `app/config/crons.py:429`, `app/chamados/reconciliador.py:1713-1718`.

A porta automática toma a trava de Empresa somente nas competências integrantes da `GUARDA_COMPETENCIA`. A 10 está fora dessa guarda. `app/ponto/portas/he.py:151-167`, `app/ponto/services/fechamento.py:39-53`.

Na 10, portanto:

- A HE trava o colaborador, consulta K10 e encontra competência aberta. `app/ponto/portas/he.py:370-396`.
- O admin pode adquirir a trava de Empresa e concluir a marcação. `app/folha/services/competencia_paga.py:128-140`.
- A HE prossegue e grava `DecisaoHE.NAO`. A trava SHARE utilizada protege `ExportacaoDominio`, enquanto a marca é escrita em outra tabela. `app/ponto/portas/he.py:389-410`.

**BLOQUEIA.** Existe uma ordem de execução em que a decisão automática é gravada depois da marcação concluída. O consumidor já possui a trava de colaborador, portanto a correção deve respeitar a ordem Empresa → Colaborador. Ocorrência efetiva e diferença monetária [nao verificado].

### B3 — A proteção K9 da regeneração pode vencer antes da escrita

**Produtor real:** regeneração disparada pela alteração da vigência do vínculo. `app/escala/signals.py:57-75`.

A porta calcula `_exp` antes do seu bloco transacional. A aquisição posterior de Empresa, quando necessária por cobrança, não reconfirma esse conjunto. `app/ponto/portas/celula.py:251-254,270-300`.

Se a marca for concluída nesse intervalo, a regeneração usa a resposta antiga e pode alterar `trabalha`, DNA e geradora de uma célula agora protegida por K9. `app/ponto/portas/celula.py:354-375`.

A edição e a reversão têm a mesma janela entre consultar a proteção e escrever. `app/ponto/portas/celula.py:738-760,1393-1416`.

**BLOQUEIA.** A nova proteção da competência paga admite escrita posterior à conclusão do cadastro. Colaboradores atingidos em produção [nao verificado].

### B4 — Desfazer a marca pode deixar HE elegível sem evento para decidir

**Produtores reais:** consumidor de eventos e vigia de hora. `app/config/crons.py:402,429`.

Com a marca ativa, o consumidor encontra `MOTIVO_PAGA`, pula a decisão e posteriormente baixa o evento como processado. `app/ponto/services/ponta_pequena.py:58-64,99-102`, `app/chamados/reconciliador.py:1717-1718,1731-1732`.

Ao desfazer, o K10 volta a responder aberta, porém a porta de desfazimento apenas inativa a marca e grava auditoria. `app/folha/services/competencia_paga.py:149-164`.

O vigia considera também eventos já processados como eventos que não morreram. Se o evento anterior nasceu depois do encerramento do dia, dispensa nova emissão. `app/chamados/reconciliador.py:1585-1588`, `app/ponto/services/vigia_de_hora.py:108-125`.

**BLOQUEIA.** O desfazimento pode reabrir a competência sem restaurar a oportunidade de decisão automática já consumida. A recuperação depende de outro evento ou da evolução do horizonte do vigia. Casos reais [nao verificado].

## 3. FILA

1. **F1 — Pagamento externo identificado como exportação.** A fábrica de perguntas passou a encaminhar limbo pago ao DP, mas escreve a pauta com o título `LIMBO EM COMPETENCIA EXPORTADA` e afirma que a competência foi entregue. O vigia também soma a marca em `exportada`. Produtores reais em `app/chamados/services/fabrica_da_celula.py:216-218,250,281-286`, `app/chamados/management/commands/vigiar_fio_morto.py:234-235`.

2. **F2 — Leitores residuais de competência aberta.** A11, previsto cego e esmeril continuam tratando a marca externa como competência aberta. A foto E4B usa K10 no alcance diário e K6 no mensal. São respostas divergentes na medida, sem efeito financeiro incorreto demonstrado. `app/escala/services/cadastro_realidade.py:679-688`, `app/escala/services/previsto_cego.py:141-149`, `app/ponto/services/esmeril_espelho.py:38-54`, `app/chamados/services/foto_e4b.py:240-256`.

3. **F3 — Diferença devido × pago externo da 10 sem demonstração de destino.** O comando existente de comparação exclui precisamente a competência marcada sem TXT. O corte exige a lista ao DP. A existência de outro produtor dessa lista e dos valores efetivamente pagos fora [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-137`, `app/docs/PROMPTS.md:2967`.

4. **F4 — Autorização do K10 pendente de registro literal em CORTES.** O juiz está registrado e autorizado em PROMPTS. A frase literal está ausente de CORTES na cópia consultada, enquanto o selo a procura naquele arquivo. `app/core/juizes.py:364-365`, `app/docs/PROMPTS.md:2328`, `bin/tests/test_juiz_novo_tem_corte.sh:37-44`.

5. **F5 — Cobrança concorrente com marcação.** A seleção consulta K10, mas o push posterior utiliza o conjunto anteriormente calculado, sem reconferência. Uma marca concluída nesse intervalo pode deixar passar cobrança. `app/chamados/views_cobrar.py:36-63,98-146`. Ocorrência em produção [nao verificado].

## 4. Competência sem marca

Encontrei as seguintes diferenças deliberadas na volta, mesmo sem marca ativa.

| Caso | Antes → depois | Avaliação |
|---|---|---|
| TXT vigente, cobrança individual | Podia cobrar → exclui. | Exigido pelo portão comum. `app/chamados/views_cobrar.py:34-41` |
| TXT vigente sem holerite | `paga=False` → `paga=True`. | Exigido pelo novo marco. `app/ponto/services/fechamento.py:1926-1937` |
| Holerite publicado sem TXT | `paga=True` → `paga=False`, K9 continua protegido. | Exigido pela distinção das autoridades. `app/folha/export.py:733-744` |
| Corrente exportada, C11 | Reata passa a excluir, lista administrativa permanece incluindo. | Conforme. `app/escala/services/cadastro_realidade.py:644-650,1122-1123` |
| Pauta de folga exportada | Identificação por nome passa a conter PK. | Conforme. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121-127` |

No estado estável, o K6 conserva a eleição pelo maior `(gerado_em, pk)` e exclui o último TXT invalidado. K10 individual e em lote delegam a mesma resposta ao K6. `app/folha/models.py:233-265`, `app/folha/export.py:694-708`, `app/folha/services/competencia_paga.py:30-44,65-90`.

Equivalência integral de respostas na frota sem marca [nao verificado].

## 5. Competência marcada sem TXT — escritores e batida de chão

- A marca e seu desfazimento escrevem o cadastro e a auditoria estrita. `app/folha/services/competencia_paga.py:128-163`.
- A tela e o histórico de exportação continuam dependendo do registro real do TXT. O gerador de TXT usa a própria porta de registro de exportação. `app/folha/views.py:298-302,382-383`.
- A batida de chão segue pelo chokepoint com `autoridade_humana=False`, ficando fora da guarda F6 e chegando ao `create`. `app/ponto/services/triagem_batida.py:713-727`, `app/ponto/registro_batida.py:204-237`.
- O gerador geral ainda admite criar célula ausente ou enriquecer DNA nulo no passado. Esses ramos preexistentes não consultam K9. A existência de dias nesses estados nas competências a cadastrar [nao verificado]. `app/ponto/portas/celula.py:1518-1534`.

A afirmação falsa de entrega encontrada na Pauta DP e os escritores problemáticos estão enumerados em F1 e B1–B4.

## 6. Censo dos leitores diretos que permanecem no K6

Considerando marca ativa e ausência de TXT:

| Sítio | Consequência |
|---|---|
| `app/folha/export.py:771,1123` | Sem TXT vigente para comparação ou matrículas efetivamente entregues. Correto. |
| `app/folha/views.py:383` | Sem registro de exportação. Correto. |
| `app/folha/services/ranking_he.py:89-91` | Ranking permanece parcial. Leitura de lavra. |
| `app/ponto/services/fechamento.py:1664,1770,2349,2446` | Mantém os caminhos de aprovação, restauração, recálculo e efeito mensal aplicáveis à competência sem TXT. |
| `app/ponto/services/veredito_celula.py:292,586,661` | Conserva tratamento específico dos atos humanos que atingem TXT. |
| `app/ponto/services/justificativa.py:341` | Sem relavra especial vinculada ao TXT na saída. |
| `app/ponto/services/flip_batida.py:103-108` | Sem relavra especial por entrega. |
| `app/ponto/services/declarar_dia.py:116` | Permite declaração comum de folga. **B1.** |
| `app/escala/folgas.py:460` | Permite alcance automático posterior, sujeito à guarda K9 da regeneração. |
| `app/escala/folgas.py:863,890-900` | Foto futura pode ser sincronizada; regeneração continua sujeita a K9. Efeito em competências autorizadas [nao verificado]. |
| `app/escala/folgas.py:957,1044-1063` | DIFF sem TXT e recálculo on-line. |
| `app/ponto/services/par_relampago_na_lista.py:202-208` | Marca não configura entrega. Preserva a fronteira específica do TXT. |
| `app/chamados/services/materializacao.py:885,1746` | Preserva BUG-PAR e condição específica de dispensa de F6. |
| `app/chamados/services/passivo_validado.py:144,443-449` | Usa caminho de plantio sem exportação. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py:505,532` | Marca não entra na classificação de exportação. |
| `app/chamados/management/commands/medir_passivo_slot_celula.py:130` | Sem registro TXT para medir seu hash. |
| `app/chamados/services/foto_e4b.py:256` | Alcance mensal continua K6, embora o alcance diário tenha migrado. **F2.** |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:35-45` | Mantém a fronteira TXT do selo. |
| `app/escala/services/cadastro_realidade.py:681`, `app/escala/services/previsto_cego.py:143`, `app/ponto/services/esmeril_espelho.py:50` | Continuam incluindo a marcada no universo aberto. **F2.** |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-119` | Exclui a marcada da pauta comparativa. **F3.** |

A migração indiscriminada desses K6 quebraria a distinção exigida pela GUARDA-10-B e pelo BUG-PAR. `app/docs/PROMPTS.md:2967`, `app/chamados/services/materializacao.py:872-885`.

## 7. Corrida e guarda financeira

| Operação | Resultado |
|---|---|
| Marcar × desfazer | Ambas serializam pela mesma Empresa. Desfazimento relê o registro indicado. `app/folha/services/competencia_paga.py:128-133,149-159` |
| Marcar × cartório | Caminho ordinário do cartório toma Empresa antes do colaborador. O ramo de ordem inversa admite lavra ordinária sob trava do colaborador. `app/ponto/services/cartorio.py:1063-1099,2453-2475` |
| Marcar × HE automática | Falta serialização na 10. **B2.** `app/ponto/portas/he.py:151-167,370-410` |
| Marcar × nascimento de TXT pela tela | Ambos tomam a trava de Empresa antes da escrita. `app/folha/views.py:125-127,162-164,298-301`, `app/folha/services/competencia_paga.py:128` |
| Desfazer durante consumo de evento | Retorno do predicado é reversível. O efeito da baixa do evento exige correção. **B4.** `app/folha/services/competencia_paga.py:149-164`, `app/chamados/reconciliador.py:1731-1732` |

**09:** a guarda ainda exige exportação vigente. Uma marca isolada não satisfaz `marcos['exportada']`. A escrita do mensal reconfirma a guarda. `app/ponto/services/fechamento.py:39-53,1902,1926,1959-1963,1124-1148`.

**10:** permanece fora da guarda, inclusive quando marcada. O recálculo continua permitido. `app/ponto/services/fechamento.py:46-53,1959-1963`.

Integridade efetiva do gravado e hashes da 09 [nao verificado].

## 8. Migration 0014 e admin

**Migration**

- A volta para 0013 preserva fisicamente a tabela e o histórico. A reaplicação confere colunas, índice único parcial e três chaves estrangeiras. `app/folha/migrations/0014_competenciapagaforadosistema.py:10-49`.
- A unicidade ativa é garantida no banco por `(empresa, mes, ano)` condicionado a `ativo=True`. `app/folha/migrations/0014_competenciapagaforadosistema.py:88-92`.
- A operação cria tabela nova, com referências à Empresa e ao usuário. Bloqueios efetivos das tabelas referenciadas e duração em produção [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:59-83`.

**Admin**

- Inclusão e alteração ficam sob as permissões do ModelAdmin. A alteração exige marca ativa. `app/folha/admin.py:12-14,34-35`.
- O motivo é obrigatório no formulário e validado novamente pelo serviço. `app/folha/admin.py:8-9,49-54`, `app/folha/services/competencia_paga.py:124-127,146-148`.
- Exclusão pela tela é recusada. Empresa, mês, ano, autoria e demais campos históricos ficam somente para leitura na alteração. `app/folha/admin.py:19-38`.
- Um admin com permissão global de alteração pode desfazer marca criada por outro responsável. A autorização específica por empresa ou autoria [nao verificado]. `app/folha/admin.py:27-35,49-56`.
- Ambos os atos efetivos têm autoria, motivo, antes/depois e auditoria estrita no mesmo atomic. `app/folha/services/competencia_paga.py:128-164`.

## 9. Próximo

Corrigir B1–B4. Na medida da sombra, verificar os conjuntos antes, depois e após desfazer, incluindo a diferença contra os 1.134 chamados e 620 colaboradores e a integridade da 09. `app/docs/CORTES.md:702`.

A sombra e a suíte certificada permanecem pendentes, conforme o dado fornecido. Ocorrências e magnitudes dos quatro bloqueios em produção [nao verificado]. [nao verificado]

Revisão exclusivamente por leitura. O hash Git da cópia [nao verificado], pois o diretório fornecido não contém metadados Git acessíveis. Nenhum arquivo criado, alterado ou apagado.

## 23/12 07:26 · sessao 15909582aad5 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval F-H-B, manter os 7 sitios J e conferir a medida do ensaio | onde: app/docs/CORTES.md:1212

## 1. Encerramento das causas F, H e B

**Verde.** O DIA-POR-CAUSA-V3 substituiu expressamente o OBJETIVO e o PRONTO do DIVIDA-A-ZERO e preservou o «teto de 1 volta (construcao que estourar encerra com lista e volta ao chat, sem segunda volta)». (app/docs/CORTES.md:1212)

- **F:** encerrar sem pouso é compatível com o PRINCIPIO, que determina «suite verde antes de todo pouso». A proposta apresentou 15 vermelhos na inteira. (CLAUDE.md:175, x_2_perguntas_do_topo.txt:1) [nao verificado]
- **H:** encerrar com lista ao DP e registrar a volta adicional dos dois lugares como saldo respeita o teto. (CLAUDE.md:277-284, x_1_aval.txt:2)
- **B:** a decisão de não abrir está expressamente reservada ao Ronald: «A decisao de abrir a B e o alcance do ! sao meus, depois de ler». (app/docs/CORTES.md:1442)

O saldo sem vaga até 26/12 18:58 respeita as respostas literais. Há precedente na própria DIA de saldo registrado «sem vaga agora». (x_1_aval.txt:1-2, app/docs/CORTES.md:1476)

### Catraca

Os sete lugares permanecem **J**, conforme o proibido literal «baixar J sem a cura no ar; afrouxar a catraca». (app/docs/CORTES.md:1226)

| Causa | Lugares preservados | Registro na catraca |
|---|---:|---|
| B | 4 | app/ponto/tests/test_contract_no_batida_date.py:298-300,306 |
| F | 1 | app/ponto/tests/test_contract_no_batida_date.py:238 |
| H | 2 | app/ponto/tests/test_contract_no_batida_date.py:173-174 |

**Fila:** a redação do PRONTO do V3 ainda menciona «de 29 ate os 3 que saem». Os sete lugares agora encerrados continuam como dívida estrutural, com a célula turno/marcos vermelha. (app/docs/CORTES.md:1228, app/core/contratos_estruturais.py:225-231)

## 2. Volta 2 do ensaio

**Pode abrir, condicionada à medida da volta 1.** O aval registrado estabelece «a 1a volta so mede e encerra se o ganho for menor que 15 min por noite». (app/docs/LEIS.md:641)

A origem do desperdício está identificada nos seguintes pontos:

- HE: `dias_na_janela` chama o espelho e depois conserva somente `ini <= dd <= fim`. (app/ponto/services/he_pendente_lavrado.py:76-87)
- CXR: `medir` chama o mesmo espelho, lê `dias_cadastro_x_realidade` e descarta os itens fora da competência. (app/ponto/services/cxr_na_lista.py:75-95)
- Espelho: a janela padrão é `vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje`. (app/ponto/services/espelho.py:1307)

**Relação com F e B**

| Causa | Código | Dependência encontrada |
|---|---|---|
| F | app/escala/utils.py:1994 | Destino da sobra na grade. O espelho consome essa grade pelo caminho de app/ponto/services/espelho.py:509-512. |
| B | app/ponto/motor_calculo_v2.py:993-1003,635,743-744,2798 | Mapa do dia e reservas civis. O espelho consome a apuração do motor por app/ponto/services/espelho.py:1231-1250. |

As lavras já executam sobre esses leitores existentes. A cura de F ou B não é pré-requisito expresso do aval do ensaio, cujo resultado exigido é preservar as duas lavras «iguais linha a linha». (app/docs/PENDENTES_RONALD.json:3285, x_3_ensaio.txt:1252)

O ganho efetivo da volta 1, o diff pretendido para a volta 2 e a identidade das lavras antes e depois estão **[nao verificado]**.

**BLOQUEIA: 0 divergências identificadas.** Permanecem os portões de verificação e a condição de ganho mínimo do aval. (CLAUDE.md:166-177, app/docs/LEIS.md:641)

## 23/12 07:26 · sessao 583003d31caf · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e o teto | onde: app/docs/CORTES.md:814

## 1. Retirada do registro automático da sombra — VERDE [nao verificado]

A resposta literal do Ronald, «opcao (a), teto de uma volta», acolhe a opção A da pergunta apresentada na seção 5 do LAÇO (`x_1_aval.txt:1`, `x_2_laco.md`, seção 5).

O corte original exigia:

> «todo job da esteira ganha registro proprio e duravel»

A opção A emenda expressamente essa abrangência, aceitando os descobertos, as perdas sem rastro e a redução do universo dos PRONTOS 1 e 2. A exceção à moratória de ferramenta permanece aplicável à fatia (`app/docs/CORTES.md:814`).

Três pontos conferidos:

- **E1 SOMBRA.** A exigência anterior era «comando que deixa descendente em segundo plano perde o registro». A aceitação expressa das perdas nas chamadas excluídas resolve essa obrigação contratual (`app/docs/CORTES.md:1327`).
- **Cobertura do ensaio.** Continua exigido «ensaio de HOJE dos comandos que a fatia TOCA». A retirada da instrumentação do registro é compatível com a conservação dos comandos e das provas operacionais (`app/docs/CORTES.md:615,814`).
- **Medida honesta.** Continua valendo «ZERO NUMERO SEM MEDICAO NA FONTE». A chamada herdada retorna antes de escrever a trilha de espera, justificando declarar sua quantidade indeterminada (`app/docs/LEIS.md:61`, `bin/sombra_trava.sh:22-31`).

Não identifiquei divergência impeditiva no escopo autorizado (`CLAUDE.md:162-183`, `app/docs/CORTES.md:814`).

## 2. Última volta e construtor — VERDE [nao verificado]

O teto de uma volta, seguido de encerramento se houver nova reprovação de código, está de acordo com a ENTRADA-DE-OBRA:

> «Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar pela saida do item (3)»

`CLAUDE.md:277-281`.

**Codex pode ser o construtor.** A regra determina que:

> «`bin/` comum e migration sao do Codex construtor»

`CLAUDE.md:330-332`.

Os oito arquivos de produção da tabela estão fora dos itens proibidos e da lista fechada do wrapper (`bin/codex_pergunta.sh:317-356`). O selo `bin/tests/test_registro_job.sh` também é admissível em princípio, sujeito à guarda de conteúdo residual da base e da cópia. O selo está ausente da cópia disponível, portanto sua classificação definitiva está [nao verificado].

O pouso continua sujeito ao opus final e ao recibo `APROVA-DIFF`, conforme `.claude/skills/codex-e-agentes/SKILL.md:28-31`.

## 3. Construtor da fatia b — condição preservada

O FATIA-B-CONSTROI-JA determina:

> «Abre quando a a16c, ja com a cura do E1, tiver volta e verificador verdes, sem esperar a inteira, a leitura final nem o pouso dela.» [nao verificado]

`app/docs/CORTES.md:1341`.

A referência ao E1 passa a ser lida conforme a exclusão autorizada. A abertura continua dependendo da volta e do verificador verdes da fatia a reduzida. Seu teto permanece em duas voltas de código e a ordem de pouso permanece a → b → orquestrador (`app/docs/CORTES.md:1341-1345`).

A prova de espera atual procura um processo vivo do wrapper, da raiz, obra, UID e papel correspondentes. Sua função é independente dos registros individuais da sombra (`bin/hook_stop_fila1.py:867-908`).

Se a fatia a encerrar sem cumprir a condição de abertura, o construtor da b permanece travado (`app/docs/CORTES.md:1341-1344`).

## Fila

- A tabela da seção 5 contém dez linhas e nove arquivos distintos, pois `bin/registro_job.py` aparece duas vezes (`x_2_laco.md`, seção 5).
- As referências do LAÇO ao corte original em `app/docs/CORTES.md:803` correspondem, nesta cópia, à linha `814`.
- Código candidato do registro, resultados dos REDs, mutantes, disponibilidade de vaga e efeito em produção [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 23/12 07:25 · sessao cd1c83fe0225 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: fechar os selos, executar smoke nas duas cascas, medida na sombra e suite certificada | onde: app/core/juizes.py:365

## 1. Testes antigos [nao verificado]

**FILA 1 — Divergência entre o diagnóstico do backfill e sua porta de escrita.**

O `backfill_decisoes_pergunta` mantém consultas diretas ao K6 para classificar o acervo, enquanto a porta `aplicar` consulta o veto que agora lê K10. Com somente a marca externa, as classificações podem divergir. Os testes que simulam simultaneamente K6 e K10 escondem essa diferença. A porta continua vetando a escrita. `app/chamados/management/commands/backfill_decisoes_pergunta.py:505,532,286`, `app/chamados/tests/test_e1_v5_portas_backfill.py:281,294`.

**FILA 2 — Duas asserções antigas perderam capacidade de detectar regressões.**

- O teste da Central usa o mesmo `Mock` para K6 e K10. Continua contando consultas, mas aceita um leitor que volte exclusivamente ao K6. Os novos testes de integração compensam parcialmente essa lacuna. `app/chamados/tests/test_atalho_he_na_central.py:137-142,202`, `app/folha/tests/test_consumidores_competencia_paga.py:160`.
- O teste do holerite não publicado e da outra empresa ainda verifica `paga=False`. A antiga evidência passou para `holerite_publicado`. Faltam as respectivas asserções negativas nesse campo, que é consumido pelo backfill de turnos. `app/ponto/tests/test_marco_da_competencia.py:103,113`, `app/ponto/management/commands/materializar_turnos.py:41`.

Os testes de BUG-PAR preservam o K6 real nos casos correspondentes. A fixture que verifica entrega concorrente também conserva as asserções de ausência de escrita e preservação integral dos dados. `app/chamados/tests/test_bug_par_volta.py:505-506,579-589`, `app/chamados/tests/test_e4_backfill.py:263-282`.

## 2. Tetos de consulta

| Selo | Antes | Depois | Veredito |
|---|---:|---:|---|
| Central HE, sem TXT | 6 | 6 | Igual |
| Central HE, corrente entregue | 5 | 5 | Igual |
| Central HE, anterior revogada | 6 | 6 | Igual |
| Tarefa em lote, `test_e3_c8b_sem_banco` | 2 | 2 | Igual |

Base fornecida em x_3. Tetos atuais em `app/chamados/tests/test_atalho_he_na_central.py:298-316` e `app/chamados/tests/test_e3_c8b_sem_banco.py:556-574`.

O custo do lote mudou de composição. A leitura de marcas substitui a segunda leitura do acervo TXT. O K6 individual também utiliza o acervo completo já consultado. `app/folha/services/competencia_paga.py:73-86`, `app/folha/export.py:702-704`.

Os dois selos gerais mantêm seus mecanismos de teto. Nenhuma alteração deles consta em x_3. `app/ponto/tests/test_selo_chokepoint_escrita.py:348-354`, `app/core/tests/test_selo_performance.py:363-369`. Comparação independente com a árvore base [nao verificado].

## 3. Equivalência do K10 individual e em lote

O `Exists` de TXT funciona como condição para consultar o K6. A atribuição da fonte `exportacao` exige resposta positiva do K6. `app/folha/services/competencia_paga.py:33-44`.

| Entrada | Individual | Lote |
|---|---|---|
| Empresa inexistente | `False` / `None` | `False` / `None` |
| Empresa `None` | `False` / `None` | `False` / `None` |
| Objeto Empresa | Normaliza pelo PK | Normaliza pelo PK |
| Mês e ano numéricos em texto | Converte para `int` | Converte para `int` |

Equivalência por leitura de código, considerando o acervo estável e as chaves estrangeiras válidas. `app/folha/services/competencia_paga.py:30-44,65-95`, `app/folha/models.py:78,107`.

**FILA 3 — Cobertura incompleta das entradas.** O teste individual versus lote contém empresa inexistente, TXT revogado e marca inativa. Faltam exercícios explícitos com empresa `None`, objeto Empresa e mês/ano em texto nas duas APIs. `app/folha/tests/test_competencia_ja_paga.py:125-155,344-350`.

## 4. RED e mutantes

**FILA 4 — Certificação comportamental parcial.**

Pelos resultados de x_5, os seguintes mutantes encontram testemunhas coerentes com a alteração injetada. A linha exata de cada falha e o respectivo traceback permanecem [nao verificado].

| Mutante | Testemunha correspondente |
|---|---|
| M1, `Exists` substitui K6 | `test_competencia_ja_paga.py:112,283` |
| M2, ignora marca individual | `test_competencia_ja_paga.py:198` |
| M3, consulta K6 desnecessariamente | `test_competencia_ja_paga.py:125` |
| M4, marca inativa no individual | `test_competencia_ja_paga.py:217,283` |
| M5, marca inativa no lote | `test_competencia_ja_paga.py:308` |
| M6, ignora marca no lote | `test_competencia_ja_paga.py:308` |
| M7, perde idempotência | `test_competencia_ja_paga.py:217,366` |
| M8, apaga histórico | `test_competencia_ja_paga.py:500` |
| M9, K9 ignora marca | `test_competencia_ja_paga.py:198` |
| M10, enumerador omite marca | `test_competencia_ja_paga.py:230` |
| M11, cobrança individual | `test_consumidores_competencia_paga.py:679` |
| M12, barra individual sem data | `app/chamados/tests/test_e5_cobrar.py:34` |
| M13, motivo incorreto | `test_consumidores_competencia_paga.py:639-665` |
| M14, espinha permanece K6 | `test_consumidores_competencia_paga.py:692-730` |
| M15, tarefa permanece K6 | `test_consumidores_competencia_paga.py:730-744` |
| M16, anterior paga entra | `test_consumidores_competencia_paga.py:149` |
| M17, corrente paga na Central | `test_consumidores_competencia_paga.py:160` |
| M18, leitura da ponta pequena | `test_consumidores_competencia_paga.py:188` |
| M19, escrita da ponta pequena | `test_consumidores_competencia_paga.py:208` |
| M20, abandono | `test_consumidores_competencia_paga.py:301` |
| M21, reata da corrente paga | `test_consumidores_competencia_paga.py:381` |
| M22, Pauta DP | `test_consumidores_competencia_paga.py:337` |
| M23, marco paga | `app/ponto/tests/test_marco_da_competencia.py:84` |
| M24, violações históricas | `app/ponto/tests/test_marco_da_competencia.py:71,96` |
| M25, materialização | `test_consumidores_competencia_paga.py:588` |

Os arquivos `test_competencia_ja_paga.py` e `test_consumidores_competencia_paga.py` ficam em `app/folha/tests/`.

Ressalvas:

- M7 morreu por `IntegrityError`, conforme x_5. A restrição física protege o cadastro, mas a asserção comportamental da idempotência ficou interrompida. `app/folha/models.py:94-99`.
- M8 apresenta 24 erros e uma falha no teste de preservação histórica. A falha específica é pertinente. A causa dos 24 erros [nao verificado]. [nao verificado]
- M12 foi corrigido na segunda rodada, passando a alcançar o teste da cobrança individual legítima. `app/chamados/tests/test_e5_cobrar.py:34`.
- O RED da base ainda apresenta um `ERROR` no cartão misto, evidenciado em x_5. O teste contém um patch direto do módulo introduzido nesta obra. A causa exata do erro [nao verificado]. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:337`.
- Os REDs que começam por `_modelo` demonstram ausência da entidade na base. Sua falha inicial não exercita a regra subsequente. `app/folha/tests/test_competencia_ja_paga.py:54-58`.

Os mutantes fornecidos não demonstram cobertura específica da concorrência com marcação/desfazimento, da perda isolada de cada dimensão da tripla, da auditoria fora do atomic, do veto indevido ao recálculo da 10 ou da montagem da prévia no navegador. Há testes de controle para parte desses contratos. `app/folha/tests/test_competencia_ja_paga.py:198-215,436-450`, `app/folha/tests/test_competencia_paga_lote2.py:101-115`.

## 5. Prévia da cobrança

**FILA 5 — Smoke de clique pendente.**

- **Escape:** a lista chega ao DOM por `textContent`, inclusive nomes e demais campos da resposta JSON. `app/templates/chamados/painel_gestao.html:69-75`, `app/templates/core/_dialogo.html:190`.
- **500 excluídos:** serão enumerados os 500 chamados, identificados por PK, colaborador, empresa, competência, dia, origem, motivo e destino. O texto tem altura máxima de `60vh` e rolagem vertical. `app/templates/chamados/painel_gestao.html:39,69-75`.
- **Zero excluídos:** aparece a confirmação habitual, sem o bloco adicional de exclusões. `app/templates/chamados/painel_gestao.html:74-75`.
- **Celular:** há viewport, quebra de texto e largura limitada do modal. Funcionamento efetivo da rolagem e acesso aos botões em tela pequena [nao verificado]. `app/templates/base.html:6`, `app/templates/core/_dialogo.html:113-135`.
- **Cascas:** os dois templates base incluem o mesmo diálogo. Existe selo do grafo de includes. `app/templates/base.html:405`, `app/templates/base_app.html:145`, `app/core/tests/test_selo_modal_nao_nasce_vazio.py:115`.
- **Smoke:** a skill front-ui exige prova de clique nas duas cascas. O `node_check.sh` deixa expressamente os scripts inline fora da verificação. `.claude/skills/front-ui/SKILL.md:15-17`, `bin/node_check.sh:17-21`. Execução do smoke [nao verificado].

## 6. Órfãos e L-111

**FILA 6 — Referências à regra antiga remanescentes.**

| Sítio | Sobra |
|---|---|
| `app/chamados/views_cobrar.py:96` | Comentário atribui a cobrança a `empresas_exportadas_no_escopo`. |
| `app/chamados/services/fio.py:1733-1734` | Docstring do veto ainda termina no K6. |
| `app/chamados/services/tarefa_do_dia.py:549` | Descreve custo do K6 onde o lote consulta K10. |
| `app/ponto/management/commands/recusar_ponta_pequena.py:34,55` | Ajuda e comentário descrevem a anterior não exportada e o K6. |
| `app/ponto/management/commands/gerar_celulas.py:155` | Identifica K6 onde o juiz consultado é K9. |
| `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:11-12` | Docstring aponta para a autoridade anterior da cobrança. |

`empresas_exportadas_no_escopo` tem leitores reais e deve permanecer, inclusive na guarda financeira. `app/ponto/services/fechamento.py:766,1963`.

O parâmetro histórico `apesar_da_lavra` continua tendo consumidores e efeito nas portas existentes. Sua preservação é coerente com a retirada da normalização geral do recorte. `app/ponto/portas/celula.py:251,738,1393`, `app/ponto/portas/regen_exportada.py:280`.

## 7. Registro e selos

**FILA 7 — Registro formal incompleto para o pouso.** [nao verificado]

- K10 está registrado na família fechamento. K9 declara sua composição com K10. `app/core/juizes.py:358-365`.
- A autorização literal existe em `app/docs/PROMPTS.md:2328`. Falta a frase correspondente em CORTES, cobrada pela L-011 e pelo selo de host. `app/docs/LEIS.md:69`, `bin/tests/test_juiz_novo_tem_corte.sh:33-41`.
- `MAPA-JUIZES.md` conserva a descrição antiga de K9 e contabiliza nove juízes de fechamento. O selo exige a presença da autoridade nova. `app/docs/MAPA-JUIZES.md:128,197`, `bin/tests/test_mapa_juizes.sh:53`.
- O mapa geral e o diagrama já apresentam K10. `app/docs/MAPA.md:216`, `app/docs/ARQUITETURA.mmd:356-358`.

## 8. Classes de reprovação anteriores

| Classe | Resultado da leitura |
|---|---|
| Segundo juiz | Ambas as modalidades do K10 delegam o TXT ao K6. `app/folha/services/competencia_paga.py:40,85` |
| Derivação paralela | Divergência diagnóstica identificada na fila 1. |
| Selo sem mordida | Lacunas identificadas nas filas 2 e 4. |
| Fallback | Empresa inexistente tem retorno explícito. `app/folha/services/competencia_paga.py:37-38` |
| Except que engole | K10 propaga falhas. O consumidor do outbox registra a falha e conserva o evento pendente. `app/folha/services/competencia_paga.py:23-44`, `app/chamados/reconciliador.py:1719-1727` |
| Memo entre transações | A HE reutiliza memo no lote e a porta relê K10 quando efetivamente tenta escrever. A atualidade de uma resposta positiva durante desfazimento concorrente permanece [nao verificado]. `app/ponto/services/ponta_pequena.py:95-110`, `app/ponto/portas/he.py:396` |

**Conclusão:** nesta parte da verificação, os sete achados ficam em fila. A ocorrência em produção e a preservação efetiva dos hashes continuam [nao verificado]. A medida na sombra e a suite certificada permanecem como próximos passos do corte. `app/docs/CORTES.md:702`.

Nenhum arquivo foi criado, editado ou apagado.

## 23/12 07:21 · sessao 6f169559b3c5 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: rodar a remedição individual de 11/2026 a 01/2027 | onde: CLAUDE.md:263-272

## 1. Conferência da sonda

A leitura dos **73 dias e 42 colaboradores** confere. São 76 dias com quantidade par de batidas fora da ordem, dos quais três têm decisão humana. `x_2_resultado.txt:1-6`

| Competência | Dias sem decisão humana | Colaboradores |
|---|---:|---:|
| 08/2026 | 24 | 14 |
| 09/2026 | 17 | 12 |
| 10/2026 | 16 | 12 |
| 11/2026 | 8 | 6 |
| 12/2026 | 8 | 7 |

Fonte: `x_2_resultado.txt:1-5`, contando as linhas JSON do anexo.

### Significado dos campos

| Campo | Significado |
|---|---|
| `batidas` | Batidas apuráveis, excluídas as retratadas. Pendentes de DP contam. `app/ponto/turnos.py:2997-3030` |
| `folga` | A grade plural classificou o dia como `folga`. `app/escala/utils.py:2520-2543` |
| `folga_grade_dia` | A mesma comparação, usando a grade isolada do dia. `app/ponto/services/simular_dia.py:5-9` |
| `par_fora_ordem` | Quantidade par cuja sequência cronológica diverge de E,S,E,S, conforme a classificação do anexo x₁. |
| `lavrado` | Existe valor em `CelulaDia.veredito`. `app/escala/models.py:1928-1933`, anexo x₁, `classificar`. |
| `humano` | Existe `veredito_via='admin'` na célula. `app/ponto/catalogo/vereditos.py:3-17` |
| `oferecido` | O juiz ofereceu Resolver dia. `app/colaboradores/services/calendario.py:94-104` |
| `entregue` | Existe TXT vigente para a competência. `app/folha/export.py:670-709` |
| `fechada` | A guarda F6 encontrou mensal aprovado ou exportado. `app/ponto/janelas.py:87-113` |
| `trancada` | A guarda de acervo cala a pergunta daquele dia. `app/chamados/juizes.py:1092-1111` |
| `protegida` | Pelo menos uma das três guardas anteriores respondeu positivamente, conforme a composição do anexo x₁. |
| `_atual`, `_historica` | Consultas respectivamente pela empresa atual e pela empresa do vínculo histórico do dia. `app/escala/alimentacao.py:301-326` |
| `_indeterminado` | A sonda não obteve resposta conclusiva para aquele estado, conforme a função `algum` do anexo x₁. |
| `vinculo_ausente` | O carregador não encontrou vínculo para pelo menos uma das datas consultadas. `app/escala/alimentacao.py:301-326` |
| `empresa_divergente` | A empresa histórica difere da atual, conforme `guardas` do anexo x₁. |
| `inversao_intocavel` | A alternância exigiria modificar batida manual, de disputa retroativa ou aprovada. `app/ponto/services/veredito_celula.py:20,428-434` |

**Duas ressalvas sobre a leitura de x₁.**

- Os 73 dias têm lavra e ausência de decisão via admin. A via literal de cada lavra automática permanece [nao verificado], pois x₁ não a emite. `app/ponto/catalogo/vereditos.py:16-17`
- Em x₁, a memória das guardas usa empresa e competência como chave. A tranca também depende do dia e do toque humano posterior. Portanto, essa agregação merece reconferência por dia. `app/chamados/juizes.py:1092-1111`

Em agosto, os 25 dias da classe foram declarados protegidos pela sonda. Em setembro, os 17 foram declarados entregues. Em outubro, o corte confirma pagamento externo das empresas 2, 3 e 4, porém x₂ não identifica a empresa dos 16 dias-alvo. A exclusão integral desses 16 por pagamento permanece [nao verificado]. `x_2_resultado.txt:1-3`, `app/docs/CORTES.md:702`

### O caso col502, 10/10, chamado #35892

**A conclusão de que hoje existe um botão Trabalhou acionável não está demonstrada.**

`oferecido=1` comprova a oferta de Resolver dia. A sonda chamou `contexto_calendario` sem habilitar `com_resolver_f1a`, cujo valor padrão é `False`. O ensaio específico de Trabalhou ocorre posteriormente. `app/colaboradores/services/calendario.py:365,999-1007`

A interface ainda verifica a permissão do admin, a tranca e o impedimento específico de Trabalhou. `app/colaboradores/views.py:2145-2158`, `app/templates/colaboradores/partials/_calendario_grade.html:151-160`, `app/templates/ponto/partials/_veredito_dia.html:51-55`

Os dois campos `folga=0` e `folga_grade_dia=0` confirmam que o caso está fora da classificação de folga. O valor literal de `tipo_dia` permanece [nao verificado]. `x_2_resultado.txt:7`

Admitindo a natureza de trabalho informada na pergunta, `simular_trabalhou` pode:

- Retornar sem inversões nem novas batidas, se a grade já estiver perfeita. `app/ponto/services/veredito_celula.py:413-416`
- Propor inversões autorizadas pela geometria dos marcos e eventuais preenchimentos. Somente aceita o candidato que produz dia perfeito. `app/ponto/services/veredito_celula.py:428-491`
- Recusar se nenhum candidato tornar o dia coerente. `app/ponto/services/veredito_celula.py:485-489`

O simulador usa `decidir_tipo_estrito`, que exige proximidade ao marco oposto e distância do marco próprio. A mera quantidade par não determina a inversão. `app/ponto/turnos.py:2490-2516`

**Qual dessas três respostas ocorre concretamente em col502?** [nao verificado]. Faltam horários, marcos e a resposta do simulador.

Há ainda uma incompatibilidade no aceite da obra. O aval determina alternância por ordem em folga, preserva o dia de trabalho e exige col502 como caso de aceite. Hoje esse caso não aparece na classe de folga medida. `app/docs/BACKLOG.md:1165`, `app/docs/PROMPTS.md:1666`, `x_2_resultado.txt:7`

## 2. Script completo

O roteiro conserva o universo, a classificação e o mecanismo de hipótese de x₁. Usa competências pelo corte da empresa, inclusive a virada do ano. Os minutos diários vêm de `minutos_realizados`, produzido pela autoridade `realizado_do_dia`. O mensal é recalculado em memória, inclusive quando ainda não existe fechamento gravado. `app/ponto/janelas.py:21-75`, `app/escala/utils.py:2230-2249`, `app/ponto/services/fechamento.py:654-682`

A hipótese ordena conjuntamente os dias-alvo de cada colaborador nas três competências. Por isso, `rubricas_mes_conjunto` é a diferença mensal desse conjunto, repetida nas linhas dos respectivos dias. As quantidades são minutos de rubrica, conforme os eventos-horas da exportação. `app/folha/export.py:388-398,452-476,1156-1164`

O script também identifica vetos observáveis por dia. A contagem exata de pessoas curáveis pelo contrato dependerá dessas respostas. A execução do roteiro permanece [nao verificado].

```python
import datetime as dt
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import contextmanager, redirect_stdout, redirect_stderr
from copy import copy
from decimal import Decimal
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.services.calendario import contexto_calendario
from chamados.models import ChamadoColaborador
from chamados.juizes import dia_do_fato, dia_da_pergunta_trancado
from core.observ import engolidos
from escala import utils as escala_utils
from escala.models import CelulaDia
from escala.alimentacao import vinculo_do_dia_carregado
from folha.export import (
    competencia_entregue,
    competencia_fechada_para_celula,
    eventos_do_fechamento_da_competencia,
    _rubricas_map,
)
from ponto import turnos
from ponto.catalogo.vereditos import datas_com_decisao_humana
from ponto.janelas import (
    janela_atual,
    janela_fechamento,
    competencia_fechada,
    limites_das_batidas_da_apuracao,
)
from ponto.models import Batida
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.services.simular_dia import grade_dia
from ponto.services.veredito_celula import (
    ORIGENS_INTOCAVEIS,
    _marcos_do_dia,
    simular_trabalhou,
)


def medir():
    comps = ((11, 2026), (12, 2026), (1, 2027))
    um = dt.timedelta(days=1)
    caso_id = 502
    caso_dia = dt.date(2026, 10, 10)
    caso_ref = 35892
    saida = sys.stdout
    contexto = {}
    erros_log = Counter()
    excecoes_internas = Counter()
    pessoas = set()
    pessoas_dia = set()
    pessoas_mes = set()
    pessoas_sem_veto = set()
    dias_comp = Counter()
    pessoas_comp = defaultdict(set)
    n_dias = 0
    agora = None

    class Mudo:
        def write(self, texto):
            return len(texto)

        def flush(self):
            pass

    class Coletor(logging.Handler):
        def emit(self, registro):
            if registro.exc_info and registro.exc_info[0]:
                erros_log[registro.exc_info[0].__name__] += 1
            elif registro.levelno >= logging.ERROR:
                erros_log['ErroDeLogSemClasse'] += 1

    def emitir(registro, **campos):
        print(
            json.dumps(
                {'registro': registro, **campos},
                ensure_ascii=False,
                allow_nan=False,
            ),
            file=saida,
            flush=True,
        )

    codigos_rastreados = {
        recalcular_fechamento_mes.__code__,
        escala_utils._marcar_isencao.__code__,
        escala_utils._marcar_ausencias.__code__,
    }

    def trace_local(frame, evento, arg):
        if evento == 'exception':
            classe = arg[0]
            if not issubclass(classe, (StopIteration, GeneratorExit)):
                excecoes_internas[classe.__name__] += 1
        return trace_local

    def trace_global(frame, evento, arg):
        if evento == 'call' and frame.f_code in codigos_rastreados:
            frame.f_trace_lines = False
            return trace_local
        return None

    def ler(etapa, funcao):
        contexto['etapa'] = etapa
        antes = (
            engolidos()['total'],
            sum(erros_log.values()),
            sum(excecoes_internas.values()),
        )

        resposta = funcao()

        depois = (
            engolidos()['total'],
            sum(erros_log.values()),
            sum(excecoes_internas.values()),
        )

        if depois != antes or connection.needs_rollback:
            raise RuntimeError('LeituraIndeterminada')

        return resposta

    def instante(dia):
        return timezone.make_aware(
            dt.datetime.combine(dia, dt.time.min)
        )

    def competencia(c, dia):
        fim = janela_atual(dia, c.empresa)[1]
        return fim.month, fim.year

    def chave_comp(comp):
        m, a = comp
        return f'{a:04d}-{m:02d}'

    def numero(valor):
        if valor is None:
            raise RuntimeError('MinutosIndeterminados')
        v = Decimal(str(valor))
        if not v.is_finite():
            raise ValueError('NumeroInvalido')
        return v.quantize(Decimal('0.0001'))

    def minutos_horas(valor):
        return numero(Decimal(str(valor)) * Decimal(60))

    def montar(c, ini, fim):
        carga = turnos.CargaDaJanela(
            [c], ini, fim, dias_anteriores=1,
        )
        mapa = carga.dia_das_batidas(c, ate=agora)
        historico = carga._batidas_lidas.get(agora, {}).get(c.pk, [])

        if set(mapa) - {b.pk for b in historico}:
            raise RuntimeError('MapaSemBatida')

        marcas = sorted(
            {
                b.pk: b
                for t in carga.turnos(c, ate=agora)
                for b in t.batidas
            }.values(),
            key=lambda b: (b.timestamp, b.pk),
        )

        grade = escala_utils.grade_espelho_janela(
            c, marcas, ini, fim, agora=agora, carga=carga,
        )['dias']

        if len(grade) != (fim - ini).days + 1:
            raise RuntimeError('GradeIncompleta')

        return mapa, historico, grade

    def alvos(c, ini, fim, mapa, historico, grade):
        humanas = datas_com_decisao_humana(
            CelulaDia.objects.filter(
                colaborador=c, data__range=(ini, fim),
            )
        )
        grupos = defaultdict(list)

        for b in historico:
            d = mapa.get(b.pk)
            if d is not None and competencia(c, d) in comps:
                if not ini <= d <= fim:
                    raise RuntimeError('DiaForaDaJanela')
                grupos[d].append(b)

        resultado = []

        for d, bs in sorted(grupos.items()):
            bs.sort(key=lambda b: (b.timestamp, b.pk))
            dd = grade[(fim - d).days]

            if not dd.get('tipo_dia'):
                raise RuntimeError('NaturezaIndeterminada')

            if dd['tipo_dia'] != 'folga' or d in humanas:
                continue
            if len(bs) % 2:
                continue

            tipos = ['E' if i % 2 == 0 else 'S'
                     for i in range(len(bs))]
            alteracoes = {
                b.pk: (tipo, b.timestamp)
                for b, tipo in zip(bs, tipos)
                if b.tipo != tipo
            }

            if not alteracoes:
                continue

            resultado.append({
                'dia': d,
                'comp': competencia(c, d),
                'bs': bs,
                'tipos': tipos,
                'alteracoes': alteracoes,
            })

        return resultado

    def guardas(c, row):
        d = row['dia']
        bs = row['bs']

        intocavel = any(
            b.pk in row['alteracoes']
            and (
                b.origem in ORIGENS_INTOCAVEIS
                or b.aprovada_por_id is not None
            )
            for b in bs
        )

        estados = {
            'entregue': False,
            'fechada': False,
            'trancada': False,
            'paga_pelo_corte': False,
            'protecao_da_celula': False,
            'vinculo_ausente': False,
            'empresa_divergente': False,
            'inversao_intocavel': intocavel,
        }

        datas = {d}
        datas.update(timezone.localdate(b.timestamp) for b in bs)

        for dia in sorted(datas):
            empresas = {c.empresa_id: c.empresa}
            v = vinculo_do_dia_carregado(c.pk, dia)

            if v is None:
                estados['vinculo_ausente'] = True
            else:
                empresa_h = v.posto.empresa
                empresas[empresa_h.pk] = empresa_h
                estados['empresa_divergente'] |= (
                    empresa_h.pk != c.empresa_id
                )

            for eid, empresa in empresas.items():
                cc = copy(c)
                cc.empresa = empresa
                m, a = competencia(cc, dia)

                ts = timezone.make_aware(
                    dt.datetime.combine(dia, dt.time(12))
                )

                estados['entregue'] |= bool(
                    competencia_entregue(eid, m, a)
                )
                estados['fechada'] |= bool(
                    competencia_fechada(cc, ts, data_turno=dia)
                )
                estados['trancada'] |= bool(
                    dia_da_pergunta_trancado(
                        colaborador=cc, dia=dia,
                    )
                )
                estados['protecao_da_celula'] |= bool(
                    competencia_fechada_para_celula(
                        eid, m, a, c.pk,
                    )
                )
                estados['paga_pelo_corte'] |= (
                    (m, a) == (10, 2026) and eid in (2, 3, 4)
                )

        estados['sem_veto_medido'] = not any(estados.values())
        return estados

    @contextmanager
    def hipotese(cid, alteracoes):
        real = turnos.batidas_apuraveis
        recebidas = set()
        cargas_motor = defaultdict(set)
        limites_motor = {}

        def bap(colab, ini=None, fim=None, *, batidas=None):
            resposta = real(colab, ini, fim, batidas=batidas)
            carga_motor = (
                getattr(colab, 'pk', colab) == cid
                and (ini, fim) in limites_motor
            )

            def converter(b):
                if b.pk not in alteracoes:
                    return b

                recebidas.add(b.pk)

                if carga_motor:
                    cargas_motor[limites_motor[ini, fim]].add(b.pk)

                novo = alteracoes[b.pk][0]

                # Preserva identidade quando o objeto ja foi retipado.
                if b.tipo == novo:
                    return b

                copia = copy(b)
                copia.tipo = novo
                return copia

            if batidas is not None:
                return [converter(b) for b in resposta]

            class Copiadas(resposta._iterable_class):
                def __iter__(self):
                    for b in super().__iter__():
                        yield converter(b)

            resposta._iterable_class = Copiadas
            return resposta

        with patch.object(turnos, 'batidas_apuraveis', bap):
            yield recebidas, cargas_motor, limites_motor

    def calcular(c, comp, mapa_rubricas):
        m, a = comp
        f = recalcular_fechamento_mes(
            m, a,
            colaborador_ids=[c.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=agora,
        ).get(c.pk)

        if f is None:
            raise RuntimeError('FechamentoSemResposta')

        if any(
            getattr(f, campo) is None
            for campo in (
                'minutos_previstos',
                'minutos_realizados',
                'minutos_abonados',
            )
        ):
            raise RuntimeError('GradeMensalIndeterminada')

        vetor = defaultdict(Decimal)

        for evento, horas in eventos_do_fechamento_da_competencia(f):
            if not horas:
                continue

            rub = mapa_rubricas.get(evento)
            if rub is None or rub.tipo != 'horas':
                raise RuntimeError('RubricaNaoMensuravel')

            codigo = rub.codigo_fopag
            if not codigo.isascii() or not codigo.isdigit():
                raise RuntimeError('CodigoRubricaInvalido')

            vetor[int(codigo)] += minutos_horas(horas)

        return dict(vetor), minutos_horas(f.horas_trabalhadas)

    def diferencas(atual, ordenado):
        zero = Decimal(0)
        return [
            {
                'codigo': k,
                'min_atual': float(atual.get(k, zero)),
                'min_ordenado': float(ordenado.get(k, zero)),
                'delta_min': float(
                    ordenado.get(k, zero) - atual.get(k, zero)
                ),
            }
            for k in sorted(set(atual) | set(ordenado))
            if atual.get(k, zero) != ordenado.get(k, zero)
        ]

    def medir_caso():
        c = Colaborador.objects.select_related('empresa').get(pk=caso_id)
        ch = ChamadoColaborador.objects.get(pk=caso_ref)

        if (
            ch.colaborador_id != caso_id
            or dia_do_fato(ch, fortes=True) != caso_dia
        ):
            raise RuntimeError('ReferenciaDivergente')

        ini, fim = janela_atual(caso_dia, c.empresa)
        mapa, historico, grade = montar(c, ini, fim)
        bs = sorted(
            (b for b in historico if mapa.get(b.pk) == caso_dia),
            key=lambda b: (b.timestamp, b.pk),
        )

        bs_isolada = list(
            Batida.objects.filter(
                colaborador=c,
                timestamp__gte=instante(caso_dia),
                timestamp__lt=instante(caso_dia + 2 * um),
            ).order_by('timestamp', 'pk')
        )
        _, isolada = grade_dia(c, bs_isolada, caso_dia, agora=agora)

        cal = contexto_calendario(
            c,
            {
                'modo': 'custom',
                'data_ini': caso_dia.isoformat(),
                'data_fim': caso_dia.isoformat(),
                'mes': str(caso_dia.month),
                'ano': str(caso_dia.year),
            },
            agora=agora,
            com_resolver_f1a=True,
        )
        dd = next(d for d in cal['dias'] if d['data'] == caso_dia)

        _, marcos, pausas = _marcos_do_dia(c, caso_dia)
        flips, novas, erro = simular_trabalhou(
            c, caso_dia, marcos, pausas, agora=agora,
        )

        if erro:
            resultado = 'recusa'
        elif flips or novas:
            resultado = 'propoe_alteracoes'
        else:

[truncado em 20000 de 34219 caracteres]

## 23/12 07:18 · sessao 740ed30c1a72 · - · - · origem=Ronald (tmux)

- O recorte de competências deve usar `janela_fechamento(mes, ano, empresa)` e `janela_atual(data, empresa)`, inclusive dezembro/janeiro. `app/ponto/janelas.py:21-42,66-75`.
- Para os minutos do dia, montar a grade viva com `CargaDaJanela` nova em cada hipótese e ler `minutos_realizados`. A autoridade é `realizado_do_dia`. `app/escala/utils.py:2230-2249`, `app/ponto/turnos.py:690-778`.
- O mensal em memória usa `recalcular_fechamento_mes` com `somente_leitura=True`, `calcular_devido=True`, `retornar_objeto=True`, `lavrar_dias_pagos=False` e `propagar_falha=True`. `app/ponto/services/fechamento.py:654-682,752-757,1385-1391`.
- Conservar a comparação de x_1 por `eventos_do_fechamento_da_competencia` e `_rubricas_map`, sem exigir mensal gravado. `app/folha/export.py:388-398,1156-1164`.
- A hipótese deve preservar identidade dos objetos já retipados, pois o intermitente filtra por `id(b)`. `app/escala/utils.py:1550-1553`.
- Conferir contador de engolidos, logs com exceção e exceções internas da montagem, incluindo as duas capturas silenciosas. `app/core/observ.py:60-86`, `app/escala/utils.py:949-964,1319-1326`, `app/ponto/services/fechamento.py:1355-1374`.
- Os resultados de janeiro e os totais individuais permanecem [nao verificado].

## 23/12 07:17 · sessao 9cf9b96e2ce2 · - · - · origem=Ronald (tmux)

- `oferecido=1` comprova que o juiz ofereceu **Resolver dia**. A disponibilidade de **Trabalhou** depende do ensaio adicional, ausente da chamada de x₁. [app/colaboradores/services/calendario.py:365], [app/colaboradores/services/calendario.py:999], [app/templates/ponto/partials/_veredito_dia.html:51].
- `simular_trabalhou` retorna vazio quando o dia já está perfeito, ensaia inversões autorizadas pelos marcos e eventuais preenchimentos, ou recusa se nenhum candidato produzir dia perfeito. A alternância E/S por posição não é seu algoritmo. [app/ponto/services/veredito_celula.py:388], [app/ponto/turnos.py:2490].
- O resultado concreto para col502 depende dos horários, marcos e grade resultante. [nao verificado].
- O contrato propõe alternância por ordem em folga e preserva o comportamento dos dias de trabalho. Col502, pelo resultado fornecido, é dia de trabalho. O critério de aceite precisa ser reconferido. [app/docs/BACKLOG.md:1165], [app/docs/PROMPTS.md:1666], [x_2_resultado.txt:7].
- Para os minutos diários, a grade publica `minutos_realizados` pela autoridade `realizado_do_dia`, inclusive em folga. [app/escala/utils.py:2233], [app/ponto/turnos.py:757].

## 23/12 07:17 · sessao 8960b4777414 · - · - · origem=Ronald (tmux)

**Conclusão da lei:** destinar os meses entregues ao DP e medir novamente o alcance da cura antes de abrir o construtor. [app/docs/CORTES.md:809] [app/docs/PROMPTS.md:4160]

- **ENTRADA, item 1:** cadastro ou decisão humana com cálculo correto dispensa obra. O erro financeiro da classe precisa ser demonstrado. `CLAUDE.md:260-263`
- **Item 2:** exige pessoas, dias e minutos pela função real. A redução exige simultaneamente menos de 10 colaboradores e ausência de dinheiro errado já exportado. `CLAUDE.md:263-269`
- **Item 3:** se a lista ao DP ou a porta existente resolver o problema, esse é o destino. `CLAUDE.md:270-272`
- **FOLHA-ESTRATIFICA:** exige filtro causal, FP=FN=0 no universo da competência, controle anterior sem ajuste. O que foi ao TXT vai ao DP, cadastro ao admin e motor à sua obra dona. `app/docs/CORTES.md:809`
- **NOTURNO-CONTADOR:** exige remedição no dia de abrir o construtor e manda fechar com lista ao DP abaixo do limite, satisfeita a condição financeira. `app/docs/PROMPTS.md:4160`

No anexo x₂, 11 e 12 somam 16 dias, em 7 a 13 pessoas distintas. Janeiro e a união exata estão [nao verificado]. As diferenças em horas trabalhadas das competências entregues não comprovam, isoladamente, dinheiro incorreto no TXT, cujas rubricas não foram apresentadas para 08 e 09. [nao verificado]

As três regras deixam em aberto se dinheiro errado já exportado exclusivamente fora do alcance contratual impede o fechamento de uma obra com menos de 10 pessoas curáveis. Se essa condição for confirmada, cabe pergunta ao Ronald, com duas opções e custos:

- Contar o alcance curável, encaminhar o histórico ao DP e fechar abaixo do limite.
- Considerar também o erro financeiro histórico para manter a obra, arcando com construção sem recuperação desse histórico.

O rito de lacuna está em `CLAUDE.md:197-206,233-236`. O corte de outubro comprova o pagamento externo das empresas 2, 3 e 4, mas os IDs de empresa dos 16 dias-alvo de outubro e a efetivação do cadastro estão [nao verificado]. `app/docs/CORTES.md:702`

## 23/12 07:14 · sessao d6307a42f5cb · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: fechar a serializacao na dona do fechamento e abrir o construtor da folga trabalhada | onde: app/ponto/services/fechamento.py:1646

**DECIDIDO PELA LEI L-001/L-002/L-007 e ENTRADA-DE-OBRA item (4): conservar a ação avulsa, aproveitar as entregas das donas e resolver o saldo de serialização na origem | contestavel.** `CLAUDE.md:274-281`.

## 1. Conferência das entradas das donas

| Entrada | O que x_1 supôs | O que existe nesta cópia |
|---|---|---|
| `competencia_ja_paga` | Autoridade comum ainda contratada. | **Mudou.** K10 existe e responde por TXT vigente ou marca ativa de pagamento externo, distinguindo as fontes. `app/folha/services/competencia_paga.py:23-44`. |
| `tripla_da_competencia` | Competência pela janela da empresa. | **Existe.** Obtém mês e ano pelo fim da janela que contém o dia informado. `app/folha/services/competencia_paga.py:47-52`. |
| K9 | Entrega ou holerite publicado. | **Mudou.** Consome K10 e holerite publicado da própria pessoa. `app/folha/export.py:711-742`. |
| Trava de Empresa | Entrada comum para serializar os atos. | **Igual na origem, ampliada nos consumidores.** `travar_entrega` usa atomicidade e `no_key`; marcar e desfazer pagamento externo tomam essa trava. `app/folha/export.py:601-666`, `app/folha/services/competencia_paga.py:120-163`. |
| Aprovação individual | Compartilharia a serialização do Resolver. | **Ainda falta.** Consulta K6 antes do atomic e atualiza o mensal sem tomar Empresa e Colaborador. `app/ponto/services/fechamento.py:1658-1685`. |
| Aprovação coletiva | Compartilharia a mesma serialização. | **Ainda falta.** Atualização direta do queryset. `app/ponto/services/fechamento.py:1646-1655`. |
| Trancar período | Compartilharia a serialização. | **Ainda falta.** `get_or_create` e gravação sem a trava comum. `app/ponto/services/fechamento.py:1784-1818`. |
| `resolver_dia_oferecido` | Juiz existente receberia a oferta nova. | **Mudou parcialmente.** A preparação do Resolver passou a consultar guardas, simulador e impedimentos. O predicado continua booleano e exclui o status `folga_trabalhada`. `app/colaboradores/services/calendario.py:94-104,142-229`. |
| `veredito_celula` | Entrada atômica resultante da DIA. | **Mudou.** Recebe `ato_humano`, trava Empresa → Colaborador, relê empresa, simula sob trava e desfaz o ato humano diante das falhas previstas. `app/ponto/services/veredito_celula.py:514-558,610-634,642-673`. |
| `simular_trabalhou` | Receberia a nova ação de folga. | **Ainda falta.** Continua recusando natureza diferente de trabalho. Já utiliza a grade efetiva. `app/ponto/services/veredito_celula.py:388-414`. |
| `flip_tipo` | Escritor único com autor e motivo. | **Mudou.** Recebe `ato_humano` e `dias_de_turno`, trava Empresa → Colaborador → Batida, verifica atribuição, proteção e empresa relida. O veto de manual/aprovada continua sendo responsabilidade do chamador. `app/ponto/services/flip_batida.py:10-108`, `app/ponto/services/veredito_celula.py:431-436`. |
| Dia da batida | Mapa de PKs pelo juiz, incluindo órfãs. | **Existe.** `dia_das_batidas` incorpora órfãs pelo dia civil; `batidas_apuraveis` exclui retratadas. `app/ponto/turnos.py:2997-3068`. |
| Geometria dos vizinhos | Autoridade para comparar antes/depois. | **Existe parcialmente.** `julgar_evento_da_batida` compara reclamantes, atribuições e assinaturas para o evento de uma PK. O histórico e o simulador em memória permitem conferir a ordenação inteira. `app/ponto/turnos.py:3154-3246,3260-3307`, `app/ponto/services/simular_dia.py:27-35`. |
| `pautas.services.escrever` | Escritor existente com encaminhamento reaproveitável. | **Igual.** Escritor atômico. A deduplicação pertence ao chamador, com precedente de cabeça por âncora e marcador. `app/pautas/services.py:175-212`, `app/chamados/services/fabrica_da_celula.py:253-287`. |

### Destino dos cinco bloqueios de x_1

| Bloqueio | Situação depois das donas |
|---|---|
| **B1 — ordem das travas** | **Parcialmente resolvido.** Resolver e declaração avulsa tomam Empresa antes do Colaborador. A validação legada já chega com Colaborador travado, e a declaração dispõe de ramo que dispensa Empresa nessa condição. A inversão residual efetivamente alcançável está [nao verificado]. `app/ponto/services/veredito_celula.py:515-528`, `app/ponto/services/declarar_dia.py:197-219`, `app/chamados/services/validacao.py:589-597`. |
| **B2 — aprovação e tranca concorrentes** | **Aberto.** K10 serializa a marca de pagamento externo, mas aprovação individual, coletiva e tranca ainda apresentam as lacunas acima. A concorrência da tranca e da publicação de holerite já consta como saldo da O121-F2. `app/ponto/services/fechamento.py:1646-1685,1784-1818`, `app/docs/BACKLOG.md:1415`. |
| **B3 — FolgaDia × célula editada** | **Autoridade pronta.** A grade efetiva já respeita o calendário do vínculo e a folga da pessoa. Falta oferecer e executar a ação nova nessa mesma natureza. `app/escala/utils.py:1228-1253`, `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:52-94`. |
| **B4 — universos de paridade** | **Entrada pronta, consumo pendente.** O mapa por PK existe e inclui órfãs. A lista de batidas exibidas e `batidas_do_dia_turno` ainda têm universo insuficiente para essa paridade. `app/ponto/turnos.py:3041-3068,3442-3469`, `app/colaboradores/services/calendario.py:533-536`. |
| **B5 — promessa do lote** | **Aberto.** A view recebe `datas` ou `data` e identifica ato humano por quantidade igual a um. Um lote de uma data satisfaz essa condição. `app/ponto/views.py:3590,3634-3636`. |

**Achado adicional:** a REABERTURA passou a permitir determinados atos humanos em competência com TXT vigente. `motivo_que_barra_ato_humano` inclusive dispensa F6 em determinadas condições e não veta expressamente a fonte `paga_fora_do_sistema`. A folga trabalhada precisa da recusa específica de K10 prevista no contrato e no escopo desta solicitação. `app/ponto/services/fechamento.py:2043-2110`, `app/docs/CORTES.md:989-998`.

## 2. Algo já foi feito?

| Entrega | O que aproveita a FOLGA-TRABALHADA |
|---|---|
| **D** | Identificação de vínculo e dia de órfãs. Ainda há três lugares residuais na catraca; a saída registrada foi lista ao DP. `app/ponto/tests/test_contract_no_batida_date.py:332-337`, `app/docs/BACKLOG.md:1943`. |
| **E** | Guarda F6 pelo dia julgado e pelo civil, incluindo as duas pontas da jornada. `app/ponto/janelas.py:87-111`, `app/ponto/tests/test_dia_causa_e_guarda.py:58-116`. |
| **G** | Piso de adesão obtido pelo primeiro dia julgado das PKs apuráveis. `app/ponto/services/cartorio.py:1436-1446`. |
| **C** | Crédito parcial e DiaPago passam a consumir o dia publicado pelo motor. Já cobre jornada noturna que termina na folga, jornada partida e virada de competência. `app/ponto/services/credito_parcial.py:72-83`, `app/ponto/services/dia_pago.py:108-123`, `app/ponto/tests/test_dia_causa_c.py:164-212`. |
| **K1** | Identifica competência paga fora do sistema com fonte, tripla e escritor próprio. `app/folha/services/competencia_paga.py:23-52,120-163`. |
| **REABERTURA** | Resolve parte importante da atomicidade e das guardas do Resolver humano. `app/ponto/services/veredito_celula.py:514-673`, `app/ponto/tests/test_resolver_f1a.py:1008-1047`. |

### Casos do contrato cuja implementação muda

- **Virada da meia-noite ou da competência:** usar as respostas já entregues por C e E. Sai a necessidade de construir outra atribuição de jornada. `app/ponto/tests/test_dia_causa_c.py:164-212`, `app/ponto/janelas.py:87-111`.
- **FolgaDia válida sobre célula editada:** reutilizar a natureza efetiva já certificada. `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:70-94`.
- **Competência paga fora:** passa a ter resposta concreta pelo K10, condicionada à existência da marca ativa. `app/folha/services/competencia_paga.py:23-52`.
- **Segundo flip ou lavratura falha:** aproveitar a infraestrutura transacional do ato humano. Continua necessário um RED específico da ordenação em folga. `app/ponto/services/veredito_celula.py:632-653`.
- **Par já ordenado:** o fio existente suporta lavratura sem alterações de batida no trabalho. A extensão para folga continua pendente. `app/ponto/services/veredito_celula.py:412-415,642-653`.

**A regra central permanece pendente:** alternar tipos das marcas de folga pelo ato humano explícito, inclusive o caso E,S,S,E. `app/ponto/services/veredito_celula.py:388-414`, `app/docs/BACKLOG.md:1165`.

### Medida de 23/12

O universo informado é de **73 dias e 42 pessoas**. A parte A da sonda não consta no trecho de x_3 fornecido, portanto sua recontagem e estratificação individual estão [nao verificado].

O efeito incremental da ordenação continua presente na parte B:

| Competência | Delta trabalhado (min) | Delta absoluto (min) | Pessoas com delta | Entregues com delta |
|---|---:|---:|---:|---:|
| 08/2026 | +6.867,0 | 6.987,0 | 10 | 8 |
| 09/2026 | +3.798,6 | 3.798,6 | 7 | 7 |
| 10/2026 | +2.351,4 | 3.637,8 | 7 | 0 |
| 11/2026 | +481,8 | 601,8 | 2 | 0 |
| 12/2026 | +1.117,8 | 1.217,4 | 3 | 0 |

Fonte: `x_3_medida_2312.txt:8-12`, numeração do trecho fornecido.

Há três `FechamentoSemResposta`, que permanecem indeterminados. `x_3_medida_2312.txt:13`.

Quais dos 73 dias foram beneficiados individualmente pelas entregas das donas, a situação atual de col502 e a quantidade de pessoas ainda elegíveis depois de excluir competências protegidas estão [nao verificado].

## 3. Arquivos em comum

Os dois comandos Git retornaram `Not a git repository`.

- `7a1db4bf6..HEAD` — arquivos em comum com K1 [nao verificado].
- `de250d410..HEAD` — arquivos em comum com a causa C [nao verificado].

A dependência comum comprovada pelo código atual é `app/ponto/services/fechamento.py`, que contém o caminho de lavratura utilizado pela causa C e as consultas de proteção consumidas pelo Resolver. `app/ponto/services/fechamento.py:1249,1283,1486,2069-2074`.

## 4. MENOS-E-MAIS e ENTRADA-DE-OBRA

**Conservar a obra, enxugar o desenho e fechar a entrada pendente.** A medida informada supera o piso de dez pessoas e apresenta diferenças em competências entregues. O ato necessário continua ausente do Resolver. `x_3_medida_2312.txt:8-12`, `CLAUDE.md:259-281`, `app/ponto/services/veredito_celula.py:388-414`.

O registro da obra ainda determina que ela espere as donas. A serialização encontrada na cópia justifica manter essa condição de entrada. `app/docs/BACKLOG.md:1165,1415`.

**O que sai do desenho de x_1:**

- Uma nova infraestrutura de atomicidade. Consumir a entrada existente do Resolver humano. `app/ponto/services/veredito_celula.py:514-673`.
- Um novo pareador ou juiz de geometria. Consumir o histórico, simulador e atribuição das batidas existentes. `app/ponto/turnos.py:3154-3307`, `app/ponto/services/simular_dia.py:27-35`.
- Uma nova composição genérica de competência protegida. Consultar K10 e as guardas existentes no ato específico. `app/folha/services/competencia_paga.py:23-52`, `app/ponto/services/fechamento.py:2043-2110`.
- Uma nova fila de Pautas ou cálculo hipotético de folha para a recusa. Usar a Pauta existente, com deduplicação e números disponíveis pelas autoridades existentes. `CLAUDE.md:179-183`, `app/pautas/services.py:113-123,175-212`.
- A reconciliação ampla de cadastro depois do novo ato. Aproveitar o fio do próprio dia e o recálculo das competências afetadas. `app/ponto/services/veredito_celula.py:183-260`, `app/ponto/services/fechamento.py:2318-2381`.

**O que permanece indispensável:** oferta explícita, paridade pelo universo apurável, ordenação pelo escritor existente, proteção dos vizinhos, lavratura humana e recusa avulsa em competência protegida. `app/docs/PROMPTS.md:1666`, `app/docs/BACKLOG.md:1165`.

**Teto escolhido:** uma volta da FOLGA-TRABALHADA-RESOLVE, composta de uma construção e um verificador. A correção da serialização pertence à dona já identificada. Esgotado o teto, reduzir ao que puder ser certificado ou encerrar com a lista ao DP, indicando o saldo do golden. `CLAUDE.md:278-281`, `app/docs/BACKLOG.md:1415`.

## 5. Brief do construtor

```markdown
PAPEL: construir
OBRA: FOLGA-TRABALHADA-RESOLVE, fatia 1/1, ação humana exclusivamente avulsa.
APETITE: 1 volta (1 construção e 1 verificador). Estourou, encerra com a lista do que falta, conforme CLAUDE.md:278-281.
BASE: @BASE@
COPIA: @COPIA@

ENTRADA: consumir a base resultante da DIA, REABERTURA e K1.
Antes de abrir este construtor, conferir a serialização da aprovação individual,
coletiva e tranca na dona do fechamento (app/ponto/services/fechamento.py:1646-1685,1784-1818).
Concorrência de tranca/holerite já é saldo O121-F2 (app/docs/BACKLOG.md:1415).
Sem prova dessa entrada, devolver o bloqueio à dona, pela ENTRADA-DE-OBRA (4).
Não curar genericamente o fechamento nesta fatia.

CASO-DE-ORIGEM: col502, 10/10/2026, chamado #35892 -> em um clique
humano, ordenar as batidas apuráveis E,S,E,S e lavrar trabalhou,
obedecidas as guardas de jurisdição.
Fonte: app/docs/BACKLOG.md:1165.
Estado individual atual, empresa e proteção pelo K10 [nao verificado].
Se estiver protegido, a resposta do clique é recusa com destino DP.
Não desproteger a competência para produzir um smoke verde. [nao verificado]

ARQUIVOS: app/ponto/services/veredito_celula.py
app/colaboradores/services/calendario.py
app/ponto/views.py
app/templates/ponto/partials/_veredito_dia.html
app/templates/colaboradores/partials/_calendario_grade.html
app/ponto/tests/test_folga_trabalhada_resolve.py

O último arquivo nasce. Arquivo que não precisar mudar, não mude.
Precisou de outro, liste no r.md com arquivo:linha e o motivo.

A REGRA, antes do código: Resolver dia em folga efetiva com quantidade par
positiva de batidas apuráveis oferece "Trabalhou — as batidas valem na ordem".
As marcas são ordenadas cronologicamente e recebem E,S,E,S...
pelo escritor flip_tipo. Impossibilidade de completar o ato implica recusa
integral. A lavratura usa o veredito trabalhou já existente.
Fonte: app/docs/PROMPTS.md:1666; app/docs/BACKLOG.md:1165.

ORDEM DE ENTREGA

1. REDs do novo comportamento, pelas portas reais.
2. Ato avulso no Resolver, consumindo as entradas das donas.
3. Oferta comum ao calendário e consulta plural, texto e exclusão do lote.
4. Encaminhamento DP pelo escritor existente.
5. Certificação, mutantes, censo e caso de origem.

decisoes:

- FT-1. Natureza pela grade efetiva, inclusive FolgaDia válida sobre
  célula editada. Reutilizar simular_dia.grade_dia, a precedência A2 e D4.
  Fonte: app/ponto/services/veredito_celula.py:406-414;
  app/escala/utils.py:1228-1253; app/ponto/status_dia.py:113-158.

- FT-2. Oferta e POST usam o mesmo universo de PKs apuráveis atribuído
  ao dia por dia_das_batidas. Inclui órfãs do juiz, exclui retratadas,
  preserva o universo cru de exibição. Quantidade zero ou ímpar recusa.
  Fonte: app/ponto/turnos.py:2997-3068;
  app/docs/LEIS.md:76.

- FT-3. Usar identificador explícito da ação avulsa, mantendo
  veredito='trabalhou' na lavratura. Recusar a ação nova se o POST contiver
  datas de lote, inclusive uma única data e a combinação data + datas.
  Fonte: app/ponto/views.py:3590,3634-3636;
  app/templates/ponto/partials/_veredito_lote_barra.html:3-13.

- FT-4. Consumir a atomicidade do Resolver humano, ordem Empresa →
  Colaborador → Batida, releitura da empresa, vínculo, natureza e competência.
  Tripla pela janela da empresa e pelo dia julgado.
  Fonte: app/ponto/services/veredito_celula.py:514-558;
  app/ponto/services/flip_batida.py:10-50;
  app/folha/services/competencia_paga.py:47-52.

- FT-5. Para a ação nova, competência entregue, paga externamente,
  mensal aprovado/exportado, tranca ou holerite pessoal publicado [nao verificado]
  impedem a correção. Consumir K10, F6, C20, K9 e a guarda existente.
  Conferir todas as competências afetadas. Esse recorte preserva
  a exportada e a política geral da REABERTURA.
  Fonte: app/folha/services/competencia_paga.py:23-52;
  app/folha/export.py:711-742; app/ponto/janelas.py:87-111;
  app/chamados/juizes.py:1092-1107;
  app/ponto/services/fechamento.py:2043-2110.

- FT-6. Para cada marca divergente, consumir flip_tipo com autor admin
  e motivo literal "folga trabalhada: tipos pela ordem, decisao do admin".
  Marca manual, disputa_s84_retro ou aprovada que precisaria inverter
  implica recusa integral. Preservar PK, horário e marca retratada.
  Fonte: app/docs/BACKLOG.md:1165;
  app/ponto/services/veredito_celula.py:431-436;
  app/ponto/services/flip_batida.py:10-108.

- FT-7. Simular o conjunto completo pelo histórico e juiz existentes.
  Conferir a atribuição por PK, reclamantes e assinaturas dos turnos
  estranhos ao dia. Revalidar depois dos flips sob trava.
  Mudança alheia implica rollback. Os minutos dos vizinhos são controle
  pelo realizado existente. Fazer o ensaio completo no ato.
  Fonte: app/ponto/services/simular_dia.py:27-35;
  app/ponto/turnos.py:690-755,3154-3307.

- FT-8. Flips, fechamento do fio, lavratura e efeitos financeiros
  autorizados devem completar a mesma unidade atômica. Consumir o rabo
  síncrono recalcular_por_evento, no_atomic_do_ato=True, propagando
  falha e respeitando barrados. O evento posterior sozinho não certifica
  a atomicidade financeira da ação.
  Fonte: app/ponto/services/veredito_celula.py:632-673;
  app/ponto/services/fechamento.py:2318-2434.

- FT-9. Se o par já estiver em ordem e faltar decisão humana, lavrar
  sem flip. Se a decisão já existir e o fato estiver resolvido,
  repetição não duplica flips, ata, trilha do ato ou efeito financeiro.
  Fonte: app/ponto/portas/celula.py:1753-1788.

- FT-10. Recusa financeira explica empresa, competência e proteção.
  Encaminhar ao DP por pautas.services.escrever, com âncora pessoa/dia,
  motivo e tripla. Reutilizar o padrão de deduplicação existente sob
  trava do Colaborador. Incluir gravado/devido quando disponíveis,
  identificando números indeterminados. Nada de cifra inventada.
  A recusa anterior às alterações retorna normalmente para confirmar
  a Pauta. Se constatada durante o ato, desfazer primeiro o savepoint
  das alterações, depois escrever a Pauta sob as mesmas travas.
  Fonte: app/pautas/services.py:113-123,175-212;
  app/chamados/services/fabrica_da_celula.py:253-287.

- FT-11. A oferta da folga deve alcançar a grade, o atalho corrente
  e a consulta plural pelo juiz existente. Impedimento explica a recusa
  e o encaminhamento, sem reabilitar as outras opções protegidas.
  Retirar a nova ação da seleção coletiva.
  Fonte: app/colaboradores/services/calendario.py:94-104,142-229,258-333;
  app/templates/colaboradores/partials/_calendario_grade.html:151-160;
  app/templates/ponto/partials/_veredito_dia.html:54-59.

- FT-12. Preservar os comportamentos do Resolver de trabalho, faltou,
  justificado e F1A. A ação nova resolve o dia julgado e seus efeitos
  autorizados, sem disparar reconciliação ampla de vínculo fora do ato.
  Fonte: app/ponto/views.py:3604-3659;
  app/ponto/services/veredito_celula.py:183-260,388-491.

leitores:
app/colaboradores/services/calendario.py:94-104,142-229,258-333,999-1002;
app/chamados/services/tarefa_do_dia.py:767-773;
app/templates/colaboradores/partials/_calendario_grade.html:151-160;
app/templates/ponto/partials/_veredito_dia.html:47-59;
app/templates/ponto/partials/_veredito_lote_barra.html:3-13;
app/ponto/views.py:3590,3634-3636;
app/ponto/services/declarar_dia.py:244-245;
app/ponto/turnos.py:2997-3068,3154-3307;
app/folha/services/competencia_paga.py:23-52;
app/folha/export.py:711-742;
app/ponto/services/fechamento.py:2043-2110.

escritores:
app/ponto/services/veredito_celula.py:514-673 (ato e fio);
app/ponto/services/flip_batida.py:10-108 (tipo da batida);
app/ponto/portas/celula.py:1697-1792 (lavratura);
app/ponto/services/fechamento.py:2318-2381 (efeitos financeiros);
app/pautas/services.py:175-212 (encaminhamento);
app/folha/services/competencia_paga.py:120-163 (marca paga, consumida);
app/ponto/services/fechamento.py:1646-1685,1784-1818
(aprovação e tranca, entradas da dona a certificar).

RED — respos

[truncado em 20000 de 26878 caracteres]

## 23/12 07:09 · sessao 4bf78c9c7a89 · - · - · origem=Ronald (tmux)

**DIA/REABERTURA — conferência concluída.**

- **B3:** a natureza efetiva já vem da grade compartilhada. A folga válida prevalece sobre `CelulaDia.trabalha=True`, conforme `app/escala/utils.py:1228-1253` e `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:52-94`. Falta incorporar essa resposta à oferta e à execução da nova ação.
- **B4:** existe mapa por PK com as órfãs e exclusão das retratadas. A lista atualmente exibida ainda deriva dos turnos. `app/ponto/turnos.py:2997-3068`, `app/colaboradores/services/calendario.py:533-536`.
- **Atomicidade:** o Resolver humano já dispõe de trava da Empresa, releitura do colaborador, guardas e rollback. Deve-se aproveitar essa entrada. `app/ponto/services/veredito_celula.py:514-532,610-673`.
- **Geometria:** o juiz já recebe histórico em memória, e o julgamento de salvamento identifica outras PKs reassociadas e assinaturas alteradas. Falta provar a preservação dos dias vizinhos pelo conjunto de flips. `app/ponto/turnos.py:3154-3246,3260-3307`.
- **B5:** um lote com apenas uma data atualmente recebe `ato_humano=True`. A ação nova precisa distinguir explicitamente POST avulso de coletivo. `app/ponto/views.py:3590,3634-3636`.
- **Causas D/E/G/C:** C corrige os consumidores do mapa financeiro, E corrige guardas e normalizações, G adota o dia publicado pelo juiz no piso de adesão e D mantém três lugares J. Nenhuma implementa a alternância de tipos em folga. `app/ponto/services/credito_parcial.py:72-83`, `app/ponto/services/dia_pago.py:108-145`, `app/ponto/services/cartorio.py:1436-1440`, `app/ponto/tests/test_contract_no_batida_date.py:321-341`.

A quantidade de ocorrências da medida que essas entregas efetivamente resolveriam está [nao verificado]. A ação de folga permanece necessária, conforme `app/ponto/services/veredito_celula.py:388-414` e `app/docs/BACKLOG.md:1165`.

Encaminhei ao agente principal as referências completas, escritores, leitores e ajustes dos casos RED.

## 23/12 07:09 · sessao a73dae0f70fd · - · - · origem=Ronald (tmux)

- K10 e tripla da competência existem. K10 responde TXT vigente ou marca externa ativa, com fonte distinta. A tripla vem do fim da janela da empresa. Marcar e desfazer adquirem a trava Empresa e fazem auditoria estrita. `app/folha/services/competencia_paga.py:23-52,120-163`.
- K9 mudou para K10 mais holerite publicado da própria pessoa. A composição da REABERTURA permite TXT vigente fora das guardas e não possui veto explícito para pagamento externo. `app/folha/export.py:711-742`, `app/ponto/services/fechamento.py:2043-2110`.
- B1 parcialmente resolvido. Resolver avulso e declaração avulsa adquirem Empresa antes do Colaborador e releem a empresa. A declaração legada pode receber Colaborador já travado e pular Empresa. `app/ponto/services/veredito_celula.py:515-528`, `app/ponto/services/declarar_dia.py:197-219`, `app/chamados/services/validacao.py:589-597`.
- B2 permanece aberto. Aprovação coletiva atualiza diretamente, aprovação individual usa K6 antes do atomic e atualização condicional, tranca usa `get_or_create` sem trava Empresa. `app/ponto/services/fechamento.py:1646-1685,1784-1818`. Trancar/publicar holerite durante ato administrativo já é saldo da O121-F2. `app/docs/BACKLOG.md:1415`.
- `pautas.services.escrever` permanece escritor único e atômico, sem deduplicação própria. Reutilizar o padrão de cabeça por âncora e marcador sob trava do Colaborador. Recusa encaminhada deve retornar normalmente para preservar o commit da Pauta. `app/pautas/services.py:175-212`, `app/chamados/services/fabrica_da_celula.py:253-287`.
- Rabo financeiro síncrono existe, mas o Resolver atual só o aciona explicitamente para TXT entregue. Na competência aberta, a correção deve consumir a entrada síncrona existente para cumprir a atomicidade contratada. `app/ponto/services/veredito_celula.py:636-677`, `app/ponto/services/fechamento.py:2318-2381`.
- O corte posterior de 21/12 autoriza o ato individual em competência com TXT vigente não trancada, fora da guarda e sem holerite pessoal publicado. A recusa absoluta de exportada do contrato antigo não representa a regra geral atual. O recorte específico solicitado pelo usuário preserva a exportada. `app/docs/CORTES.md:989-998`, `app/docs/LEIS.md:160-161`.

## 23/12 07:08 · sessao c4a26e2e73c0 · - · - · origem=Ronald (tmux)

- Git, ambos os intervalos solicitados retornaram `Not a git repository`. Arquivos em comum por diff [nao verificado].
- Causa D conserva três lugares J na catraca. O uso civil ainda aparece em `app/ponto/services/fechamento.py:255-257,1094`. Encerramento com lista ao DP registrado em `app/docs/BACKLOG.md:1943`.
- Causa E separa dia julgado e civil para a proteção F6, com testes próprios das duas pontas. `app/ponto/janelas.py:87-111`, `app/ponto/tests/test_dia_causa_e_guarda.py:58-116`. Permanecem saldos registrados em `app/docs/BACKLOG.md:1945`.
- Causa G obtém adesão pela primeira PK apurável julgada. `app/ponto/services/cartorio.py:1436-1446`.
- Causa C transporta o dia publicado pelo motor ao crédito e à lavratura, incluindo jornadas noturnas que terminam na folga, jornadas partidas e virada de competência. `app/ponto/services/credito_parcial.py:72-83`, `app/ponto/services/dia_pago.py:108-123`, `app/ponto/tests/test_dia_causa_c.py:164-212`.
- Nenhuma dessas causas implementa o ato avulso de ordenação de tipos requerido pelo caso golden. `app/docs/CORTES.md:1203-1214`, `app/docs/BACKLOG.md:1165`. Correção individual dos 73 dias [nao verificado].
- A referência atual do golden, do motivo literal e da ordem do ato é `app/docs/BACKLOG.md:1165`, corroborada por `app/docs/PROMPTS.md:1666`.

## 23/12 06:59 · sessao e21848efc77b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: executar a sonda de comparacao da comp 11 | onde: bin/sonda_leitura.sh:235

## 1. Quem recalcula a competência 11

O cron é o `processar_cartorio --apply`, com três disparos diários.

| Hora | Empresa |
|---|---:|
| 06:27 | 2 |
| 07:10 | 3 |
| 07:22 | 4 |

A fila está correta quanto às 07:22, que correspondem ao último disparo. `app/config/crons.py:668-671`, `app/docs/CRONS.md:72`.

O command seleciona colaboradores distintos da empresa indicada com `CelulaDia.data < hoje`, sem filtro de situação ou competência. O cartório rejulga células cujo insumo tenha mudado. A alteração do veredito ou da ata pode disparar o recálculo mensal da pessoa por evento. `app/ponto/management/commands/processar_cartorio.py:47-71`, `app/ponto/services/cartorio.py:1657-1694`, `app/ponto/portas/celula.py:1608-1628`.

### Um fato posterior importante

A documentação da cópia registra dois atos depois do pouso original. [nao verificado]

- Às 17:30 de 22/12, regravação da comp 11 para col043, col282, col522, col924, col932 e col934. `app/docs/RELATO.md:1452`.
- Às 19:12, regravação da comp 11 nas quatro empresas, com 657 processados, 10 pessoas modificadas e 43 fechamentos zerados criados. O corte posterior emendou expressamente a restrição do pouso original. `app/docs/RELATO.md:1412`, `app/docs/CORTES.md:1286-1295`.

A execução efetiva desses atos e o estado atual do banco são [nao verificado]. Portanto, a diferença encontrada pela sonda pode incluir recálculos deliberados posteriores ao pouso. [nao verificado]

## 2. Script para a sessão

O script recebe `MES=11`, `FOTO_B64` e `SNAPSHOT_B64` previamente definidos pela sessão. Usa `snap.estado()` para ler os dois modelos, como em x_1 e x_2. `bin/snapshot_o263_comp10.py:97-108`.

A classificação emprega os seguintes critérios:

- **TETO** — redução exclusivamente nas duas rubricas da 8069, sustentada pelos dias modificados e pelo cadastro de pausa por duração. `app/ponto/motor_calculo_v2.py:1155-1203`.
- **FATO NOVO** — carimbo posterior à foto em cada dia com diferença material. `app/ponto/models.py:27-84,813-829,1352-1400`, `app/escala/models.py:1861-1896`.
- **SEM CAUSA** — diferenças restantes, incluindo pessoas com dias cuja explicação está incompleta.

Os campos ignorados são os de x_3. Os carimbos de procedência do DiaPago continuam sendo comparados e exibidos. Textos livres são representados por hashes para evitar exposição de identificação pessoal. `app/ponto/models.py:379-384,457-481`.

```python
# A sessão define previamente:
# MES = 11
# FOTO_B64 = ...
# SNAPSHOT_B64 = ...

import base64
import datetime as dt
import hashlib
import json
import types
from collections import Counter, defaultdict
from decimal import Decimal
from zoneinfo import ZoneInfo

from django.db import connection, transaction
from django.db.models import Q

from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia
from ponto.juiz_batida import intervalo_cadastrado
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal,
)
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import dias_da_ausencia, julgar_evento_da_batida

ANO = 2026

# IGN literal de x_3.
IGN = {
    "derivado_em", "previsto_em", "atualizado_em",
    "calculado_em", "lavrado_em", "criado_em", "id",
}
ALVO = {"horas_atraso", "horas_saida_antecipada"}
PROVENIENCIA = {"versao_motor", "versao_dna", "evento_origem"}
CHAVES = {"colaborador_id", "mes", "ano", "data", "tipo", "versao"}
GRUPOS = ("TETO", "FATO NOVO", "SEM CAUSA")
SEM_LINHA = object()
ZERO = Decimal("0")


def exigir(condicao, mensagem):
    if not condicao:
        raise ValueError(mensagem)


def col(cid):
    return f"col{cid:03d}"


def campo_de_hora(campo):
    return campo.startswith("horas_") or campo == "saldo_banco_horas"


def campo_de_tempo(campo):
    return campo_de_hora(campo) or campo.startswith("minutos_")


def minutos(campo, valor):
    if valor is SEM_LINHA or valor is None:
        return None
    numero = Decimal(str(valor))
    exigir(numero.is_finite(), "numero nao finito")
    return numero * 60 if campo_de_hora(campo) else numero


def mostrar_valor(campo, valor):
    if valor is SEM_LINHA:
        return "SEM_LINHA"
    if valor is None:
        return "NULL"
    if campo_de_tempo(campo):
        return f"{minutos(campo, valor):f} min"
    if campo == "linha":
        return valor
    if isinstance(valor, (int, float, bool)):
        return str(valor)
    # Texto livre e JSON podem conter identificação.
    conteudo = json.dumps(valor, sort_keys=True, ensure_ascii=False)
    return "sha256=" + hashlib.sha256(conteudo.encode()).hexdigest()


def mostrar_diff(prefixo, mudancas):
    for campo, (antes, depois) in sorted(mudancas.items()):
        print(
            prefixo, campo,
            mostrar_valor(campo, antes), "->",
            mostrar_valor(campo, depois),
        )


def diff(antes, depois):
    if antes is None and depois is None:
        return {}

    resultado = {}
    if antes is None or depois is None:
        resultado["linha"] = (
            "ausente" if antes is None else "presente",
            "ausente" if depois is None else "presente",
        )

    campos = set(antes or {}) | set(depois or {})
    for campo in sorted(campos - IGN - CHAVES):
        a = SEM_LINHA if antes is None else antes[campo]
        b = SEM_LINHA if depois is None else depois[campo]
        if a != b:
            resultado[campo] = (a, b)
    return resultado


def indexar(registros, modelo, ids, diarios=False):
    excluidos = snap.DP_EXCLUIDOS if diarios else ()
    campos = {
        f.attname for f in snap.campos_concretos(modelo, excluidos)
    }
    resultado = defaultdict(dict) if diarios else {}

    for linha in registros:
        exigir(set(linha) == campos, "campos da foto divergem do modelo")
        cid = linha["colaborador_id"]
        exigir(cid in ids, "linha fora do alvo")
        exigir(
            (linha["mes"], linha["ano"]) == (MES, ANO),
            "linha fora da competencia",
        )

        if diarios:
            exigir(linha["versao"] in snap.VERSOES_DP, "versao inesperada")
            dia = dt.date.fromisoformat(linha["data"]) if linha["data"] else None
            tipo = linha["tipo"]
            exigir(
                (dia is None and tipo == DiaPago.TIPO_AJUSTE)
                or (dia is not None and tipo == DiaPago.TIPO_DIA),
                "data/tipo DiaPago inconsistente",
            )
            chave = (dia, linha["versao"], tipo)
            exigir(chave not in resultado[cid], "DiaPago duplicado")
            resultado[cid][chave] = linha
        else:
            exigir(cid not in resultado, "FechamentoMensal duplicado")
            resultado[cid] = linha

    return resultado


def so_teto(mudancas):
    if not mudancas or set(mudancas) - ALVO:
        return False

    for campo, (antes, depois) in mudancas.items():
        a = minutos(campo, antes)
        b = minutos(campo, depois)
        if a is None or b is None or b >= a:
            return False
    return True


# Cadastro usado pelo teto.
# motor_calculo_v2.py:1183-1203
# juiz_batida.py:136-160
# escala/alimentacao.py:240-330
def pausa_cadastrada(cid, dia):
    cel = CelulaDia.objects.filter(
        colaborador_id=cid, data=dia
    ).first()
    ec = vinculo_do_dia_carregado(cid, dia)

    if cel is None or ec is None:
        return 0, "sem celula/vinculo"

    dna = cel.dna
    if (
        not isinstance(dna, dict)
        or not dna.get("marcos")
        or dna.get("intervalo_livre") is not True
        or cel.trabalha is not True
        or cel.escala_geradora_id not in (None, ec.pk)
    ):
        return 0, "DNA inelegivel"

    if ec.pausas_do_dia(dia, celulas={(cid, dia): cel}):
        return 0, "janela fixa"

    duracao, fonte = intervalo_cadastrado(
        ec.tipo_escala, dia, cadastro=True, pausas=None
    )
    if fonte == "duracao declarada" and duracao > 0:
        return duracao, fonte
    return 0, fonte


def recentes(qs, campos):
    filtro = Q()
    for campo in campos:
        filtro |= Q(**{
            campo + "__gt": foto_em,
            campo + "__lte": leitura_em,
        })
    return qs.filter(filtro)


def carimbos(objeto, campos):
    return [
        (campo, getattr(objeto, campo))
        for campo in campos
        if getattr(objeto, campo) is not None
        and foto_em < getattr(objeto, campo) <= leitura_em
    ]


def fatos_nos_dias(cid, dias):
    fatos = defaultdict(set)
    if not dias:
        return fatos

    def registrar(tipo, objeto, campos, datas):
        for dia in dias.intersection(datas):
            for campo, carimbo in carimbos(objeto, campos):
                fatos[dia].add(
                    (tipo, objeto.pk, campo, carimbo.isoformat())
                )

    # ponto/models.py:1352-1400
    campos = ("decidida_em", "atualizada_em", "revogada_em")
    qs = DecisaoHE.objects.filter(colaborador_id=cid, data__in=dias)
    for decisao in recentes(qs, campos):
        registrar("DecisaoHE", decisao, campos, {decisao.data})

    # ponto/models.py:27-84; ponto/turnos.py:3260-3290
    campos = (
        "criado_em", "retratada_em",
        "aprovada_em", "sincronizado_em",
    )
    qs = Batida.objects.filter(colaborador_id=cid)
    for batida in recentes(qs, campos):
        nomes = {campo for campo, _ in carimbos(batida, campos)}

        if "retratada_em" in nomes:
            julgamento = julgar_evento_da_batida(
                batida, reapresentar=True
            )
        elif nomes & {"criado_em", "aprovada_em", "sincronizado_em"}:
            julgamento = julgar_evento_da_batida(
                batida, anterior=None
            )
        else:
            julgamento = julgar_evento_da_batida(batida)

        registrar("Batida", batida, campos, set(julgamento.dias))

    # ponto/models.py:748-829; ponto/turnos.py:2927-2943
    campos = ("criado_em", "atualizado_em", "aprovada_em")
    qs = Ausencia.objects.filter(
        colaborador_id=cid, data__lte=max(dias)
    )
    for ausencia in recentes(qs, campos):
        cobertura = dias_da_ausencia(
            ausencia.tipo, ausencia.data, ausencia.data_fim,
            min(dias), max(dias),
        )
        registrar("Ausencia", ausencia, campos, set(cobertura))

    # escala/models.py:1861-1896
    campos = ("editada_em", "regenerada_em")
    qs = CelulaDia.objects.filter(colaborador_id=cid, data__in=dias)
    for celula in recentes(qs, campos):
        registrar("CelulaDia", celula, campos, {celula.data})

    return fatos


exigir(MES == 11, "esta sonda exige MES=11")

foto = json.loads(base64.b64decode(FOTO_B64, validate=True))
snap = types.ModuleType("snapshot_o263_comp10")
exec(
    compile(
        base64.b64decode(SNAPSHOT_B64, validate=True),
        "snapshot_o263_comp10.py",
        "exec",
    ),
    snap.__dict__,
)

exigir(foto["formato"] == snap.FORMATO == 2, "formato incorreto")
exigir(foto["competencia"] == "11/2026", "foto de outra competencia")

foto_em = dt.datetime.fromisoformat(foto["gerado_em"])
exigir(foto_em.utcoffset() is not None, "foto sem fuso horario")
local = foto_em.astimezone(ZoneInfo("America/Sao_Paulo"))
exigir(
    (local.year, local.month, local.day, local.hour, local.minute)
    == (2026, 12, 22, 7, 22),
    "foto diferente da solicitada",
)

alvo = {
    r["colaborador_id"]: r["empresa_id"]
    for r in foto["alvo"]
}
exigir(alvo and len(alvo) == len(foto["alvo"]), "alvo invalido")

ids_foto = set(alvo)
n_grupo = Counter()
queda_8069 = defaultdict(lambda: ZERO)
queda_por_campo = defaultdict(lambda: defaultdict(lambda: ZERO))
sem_par_fm = Counter()
sem_delta = Counter()

mudadas_fm = 0
somente_dia = 0
somente_proveniencia = 0

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )
        cur.execute(
            "SELECT current_database(), current_schema(), "
            "transaction_timestamp()"
        )
        banco, tenant, leitura_em = cur.fetchone()

    exigir(
        (banco, tenant) == ("saas_hasner", "juliani")
        == (foto["banco"], foto["tenant"]),
        "ambiente diferente da foto",
    )
    exigir(foto_em < leitura_em, "foto posterior a leitura")

    universo = universo_da_competencia(MES, ANO, foto["empresa"])
    atual = dict(universo.order_by("pk").values_list("pk", "empresa_id"))

    ids_atual = set(atual)
    ids_leitura = ids_foto | ids_atual

    # Mesmo instrumento da foto. Ambas as versões de DiaPago.
    fm, dp = snap.estado(MES, ANO, sorted(ids_leitura))

    A = indexar(foto["fechamento_mensal"], FechamentoMensal, ids_foto)
    B = indexar(fm, FechamentoMensal, ids_leitura)
    DA = indexar(foto["dia_pago"], DiaPago, ids_foto, diarios=True)
    DB = indexar(dp, DiaPago, ids_leitura, diarios=True)

    sem_antes = ids_foto - set(A)
    sem_agora = ids_atual - set(B)

    exigir(
        sem_antes == set(foto["sem_linha_hoje"]),
        "sem_linha_hoje inconsistente",
    )

    entraram = ids_atual - ids_foto
    sairam = ids_foto - ids_atual
    comuns = ids_foto & ids_atual
    trocaram_empresa = {
        cid for cid in comuns if alvo[cid] != atual[cid]
    }

    print("FOTO", foto_em.isoformat(), "LEITURA", leitura_em.isoformat())
    print("UNIVERSO antes", len(ids_foto), "depois", len(ids_atual))
    print("FM antes", len(A), "depois", len(B))

    for cid in sorted(entraram):
        print("ENTROU", col(cid), "SEM_BASE_NA_FOTO",
              "FM_ATUAL", "sim" if cid in B else "nao")

    for cid in sorted(sairam):
        print("SAIU", col(cid), "FM_ATUAL",
              "sim" if cid in B else "nao")

    for cid in sorted(trocaram_empresa):
        print("TROCOU_EMPRESA", col(cid), alvo[cid], "->", atual[cid])

    for cid in sorted(sem_antes):
        print("SEM_FM_ANTES", col(cid))

    for cid in sorted(sem_agora | (ids_foto - set(B))):
        print("SEM_FM_AGORA", col(cid))

    for cid in sorted(ids_foto):
        antes, depois = A.get(cid), B.get(cid)
        mensal = diff(antes, depois)

        dias_antes = DA.get(cid, {})
        dias_depois = DB.get(cid, {})
        diarios = {}
        materiais = {}

        chaves = set(dias_antes) | set(dias_depois)
        for chave in sorted(
            chaves, key=lambda k: (k[0] or dt.date.min, k[1], k[2])
        ):
            mudancas = diff(
                dias_antes.get(chave), dias_depois.get(chave)
            )
            if mudancas:
                diarios[chave] = mudancas
                material = {
                    k: v for k, v in mudancas.items()
                    if k not in PROVENIENCIA
                }
                if material:
                    materiais[chave] = material

        if mensal:
            mudadas_fm += 1
        elif materiais:
            somente_dia += 1
        elif diarios:
            somente_proveniencia += 1
            print("SO_PROVENIENCIA", col(cid), "linhas", len(diarios))
            continue
        else:
            continue

        datas = {chave[0] for chave in materiais if chave[0] is not None}
        fatos = fatos_nos_dias(cid, datas)
        grupos_dia = {}
        pausas = {}

        for chave, mudancas in materiais.items():
            dia, versao, tipo = chave

            if dia is not None and fatos.get(dia):
                grupo = "FATO NOVO"
            elif dia is not None and so_teto(mudancas):
                pausa, fonte = pausa_cadastrada(cid, dia)
                pausas[chave] = (pausa, fonte)
                grupo = "TETO" if pausa > 0 else "SEM CAUSA"
            else:
                grupo = "SEM CAUSA"

            grupos_dia[chave] = grupo

        # Classificação da pessoa. Todos os dias materiais
        # precisam sustentar a classificação escolhida.
        grupos_encontrados = set(grupos_dia.values())

        if grupos_encontrados == {"FATO NOVO"}:
            grupo = "FATO NOVO"
        elif grupos_encontrados == {"TETO"} and so_teto(mensal):
            grupo = "TETO"
        else:
            grupo = "SEM CAUSA"

        n_grupo[grupo] += 1

        print("PESSOA", col(cid), grupo)
        mostrar_diff("  MES", mensal)

        for chave, mudancas in diarios.items():
            dia, versao, tipo = chave
            print(
                "  DIA", dia.isoformat() if dia else "AJUSTE_MES",
                versao, tipo,
                grupos_dia.get(chave, "SO_PROVENIENCIA"),
            )
            mostrar_diff("    DP", mudancas)

            if chave in pausas:
                duracao, fonte = pausas[chave]
                print("    PAUSA_CADASTRADA", duracao, "min", fonte)

            for fato in sorted(fatos.get(dia, ())):
                print("    FATO", *fato)

        # Totais pelo FM. Nunca somar motor e oráculo.
        if antes is None or depois is None:
            sem_par_fm[grupo] += 1
            continue

        for campo, (a, b) in mensal.items():
            if not campo_de_tempo(campo):
                continue
            ma, mb = minutos(campo, a), minutos(campo, b)
            if ma is None or mb is None:
                sem_delta[grupo] += 1
                continue

            queda = ma - mb
            queda_por_campo[grupo][campo] += queda

            if campo in ALVO:
                queda_8069[grupo] += queda

for grupo in GRUPOS:
    print(
        "GRUPO", grupo,
        "pessoas", n_grupo[grupo],
        "queda_8069_min", f"{queda_8069[grupo]:.2f}",
        "sem_par_FM", sem_par_fm[grupo],
        "campos_sem_delta", sem_delta[grupo],
    )
    for campo, queda in sorted(queda_por_campo[grupo].items()):
        print("  QUEDA_MIN", campo, f"{queda:.2f}")

print(
    "FIM 11",
    f"mudadas={mudadas_fm}",
    f"somente_dia={somente_dia}",
    f"somente_proveniencia={somente_proveniencia}",
    f"TETO_pessoas={n_grupo['TETO']}",
    f"TETO_min={queda_8069['TETO']:.2f}",
    f"FATO_NOVO_pessoas={n_grupo['FATO NOVO']}",
    f"FATO_NOVO_min={queda_8069['FATO NOVO']:.2f}",
    f"SEM_CAUSA_pessoas={n_grupo['SEM CAUSA']}",
    f"SEM_CAUSA_min={queda_8069['SEM CAUSA']:.2f}",
    f"comparadas={len(ids_foto)}",
    f"pares_FM={len(set(A) & set(B) & ids_foto)}",
    f"entrou={len(entraram)}",
    f"saiu={len(sairam)}",
    f"trocou_empresa={len(trocaram_empresa)}",
    f"sem_FM_antes={len(sem_antes)}",
    f"sem_FM_agora={len(sem_agora)}",
    f"sem_par_FM={sum(sem_par_fm.values())}",
)
```

**Leitura dos totais:** minutos positivos representam redução, negativos representam aumento. A linha `FIM 11` totaliza a 8069 pelo mensal, enquanto `QUEDA_MIN` discrimina as demais rubricas. `comparadas` é o número de pessoas da foto confrontadas com o estado atual. Quem entrou depois aparece sem base histórica. A estrutura decorre das rubricas e versões dos dois modelos. `app/ponto/models.py:315-356,417-473`.

O grupo TETO identifica a assinatura solicitada. A prova causal completa exigiria também confirmar turno único fechado, pausa efetivamente batida e desconto correspondente. Exclusões físicas de insumos e estados cadastrais anteriores à foto ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:1163-1182`, `app/escala/models.py:1861-1889`.

Execução e resultado da sonda em produção [nao verificado].

## 3. Quando levar ao DP

| Resultado da sonda | Decisão |
|---|---|
| Zero mudanças materiais no FM e DiaPago, universo igual, nenhuma alteração de existência de linha | Nada a levar ao DP |
| TETO com mudança de rubrica | Lista ao DP com antes e depois |
| FATO NOVO com mudança de rubrica | Lista ao DP com o fato identificado |
| SEM CAUSA | Lista ao DP, com causa pendente de apuração |
| Entrada, saída ou alteração de existência de linha | Lista para conferência do DP |

A L-113 prevê aviso ao DP quando o gravado entregue muda. O corte específico da competência 11 determina atualizar a lista da homologação com os novos minutos. `app/docs/LEIS.md:161`, `app/docs/RE

[truncado em 20000 de 20407 caracteres]

## 23/12 06:55 · sessao 037490d5573b · - · - · origem=Ronald (tmux)

- Cron diário `processar_cartorio --apply` às 06:27, 07:10 e 07:22, respectivamente para empresas 2, 3 e 4. A expressão “cartório das 07:22” corresponde ao último disparo. `app/config/crons.py:17,668-671` e `app/docs/CRONS.md:72`.
- Seleciona colaboradores distintos com células anteriores a hoje, da empresa indicada, sem filtro de situação ou competência. `app/ponto/management/commands/processar_cartorio.py:25-29,47-71`.
- O julgamento verifica a impressão dos insumos e pula células em dia, respeitando as guardas. A lavra da célula que altera veredito ou ata aciona o fechamento por evento da competência a que pertence seu dia. `app/ponto/services/cartorio.py:1657-1694,2209-2241`, `app/ponto/portas/celula.py:1551,1608-1628,1868-1889`, `app/ponto/services/fechamento.py:1993-2000,2374-2387,2401-2406`.
- A competência 11 não consta da guarda. O comando mensal `recalcular_fechamento` não tem cron próprio. `app/ponto/services/fechamento.py:39-53`, `app/config/crons.py:1239-1249`.
- A execução efetiva em produção e os colaboradores recalculados são [nao verificado].
- Conforme decisão fornecida em x_4, qualquer mudança segue à lista ao DP. Os grupos qualificam a diferença para essa lista. [nao verificado] quanto à localização da decisão em arquivo do repositório.

## 23/12 06:55 · sessao 8f5670570c42 · - · - · origem=Ronald (tmux)

O leitor real é `intervalo_cadastrado(ec.tipo_escala, dia, cadastro=True, pausas=None)`, retornando a duração declarada em minutos. O pouso exige DNA com `intervalo_livre=True`, dia trabalhável e ausência de janelas fixas. A pausa pré-assinalada financeira sem batida é expressamente excluída. `app/ponto/motor_calculo_v2.py:1155-1203`, `app/ponto/juiz_batida.py:136-160`.

Para consultar o cadastro sem recomputar:

```python
from escala.models import CelulaDia
from escala.alimentacao import vinculo_do_dia_carregado
from ponto.juiz_batida import intervalo_cadastrado

def pausa_cadastrada(cid, dia):
    cel = CelulaDia.objects.filter(
        colaborador_id=cid, data=dia
    ).first()
    ec = vinculo_do_dia_carregado(cid, dia)
    if cel is None or ec is None:
        return 0
    dna = cel.dna
    if (
        not isinstance(dna, dict)
        or not dna.get("marcos")
        or dna.get("intervalo_livre") is not True
        or cel.trabalha is not True
        or cel.escala_geradora_id not in (None, ec.pk)
    ):
        return 0
    if ec.pausas_do_dia(dia, celulas={(cid, dia): cel}):
        return 0
    duracao, fonte = intervalo_cadastrado(
        ec.tipo_escala, dia, cadastro=True, pausas=None
    )
    return duracao if fonte == "duracao declarada" and duracao > 0 else 0
```

A seleção do vínculo respeita a geradora e sua vigência, inclusive vínculos históricos. `app/escala/alimentacao.py:240-330`. A seleção das janelas consulta o DNA daquele dia. `app/escala/models.py:1313-1356`.

A assinatura cadastral permite a classificação solicitada. A atribuição causal ao teto depende também de turno único fechado, pausa efetivamente batida e descontada e demais guardas do motor. `app/ponto/motor_calculo_v2.py:1163-1182`. Essa confirmação causal fica [nao verificado].

## 23/12 06:55 · sessao 3aed5dfb43ad · - · - · origem=Ronald (tmux)

- **DecisaoHE** — filtrar por `colaborador_id`, `data` e pelos carimbos `decidida_em`, `atualizada_em` ou `revogada_em` posteriores à foto. Usar `objects` para incluir revogadas. `app/ponto/models.py:1301-1319,1352-1400`.
- **Batida** — verificar `criado_em`, `retratada_em`, `aprovada_em` e `sincronizado_em`. `app/ponto/models.py:27-84`. Associar ao dia do turno pelo leitor `ponto.turnos.julgar_evento_da_batida`, incluindo a reapresentação de retratadas. `app/ponto/turnos.py:3260-3290`.
- **Ausencia** — verificar `criado_em`, `atualizado_em`, `aprovada_em`, inclusive rejeitadas. Determinar cobertura do dia por `dias_da_ausencia(tipo, data, data_fim, dia, dia)`, contemplando afastamentos em aberto. `app/ponto/models.py:748-767,813-829`, `app/ponto/turnos.py:2927-2943`.
- **Edição de célula** — `escala.models.CelulaDia`, por `colaborador_id`, `data` e `editada_em`. `app/escala/models.py:1793,1841-1896`.

O cartório possui `houve_fato_novo`, mas responde apenas booleano e considera uma janela mais ampla de batidas. `app/ponto/services/cartorio.py:387-425`.

Exclusões físicas, intervalos anteriores de ausências editadas e atribuição histórica exata de batidas após múltiplas alterações ficam [nao verificado] pelo conjunto da foto e registros atuais.

## 23/12 06:45 · sessao 1b847e44120e · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e conferir os três tetos | onde: app/folha/services/competencia_paga.py:23

## K1c — função construída

`app/folha/services/competencia_paga.py:23`

```python
def competencia_ja_paga(empresa_id, mes, ano, *, fonte=False):
    """K10 individual: o Exists de TXT só pergunta se há o que julgar, junto à leitura da marca ativa.
    Havendo TXT, só o K6 julga a vigência; quando ele nega ou não há TXT, decide a marca ativa."""
    from django.db.models import Exists
    from colaboradores.models import Empresa
    from folha import export

    tripla = _tripla(empresa_id, mes, ano)
    filtro = dict(empresa_id=tripla[0], mes=tripla[1], ano=tripla[2])
    perguntas = Empresa.objects.filter(pk=tripla[0]).annotate(
        tem_txt=Exists(ExportacaoDominio.objects.filter(**filtro)),
        marca_ativa=Exists(CompetenciaPagaForaDoSistema.objects.filter(**filtro, ativo=True)),
    ).values_list('tem_txt', 'marca_ativa').first()
    if perguntas is None:
        return None if fonte else False
    tem_txt, marca_ativa = perguntas
    origem = None
    if tem_txt and export.competencia_entregue(*tripla):
        origem = 'exportacao'
    elif marca_ativa:
        origem = 'paga_fora_do_sistema'
    return origem if fonte else origem is not None
```

## Testes alterados [nao verificado]

K6 designa `folha.export.competencia_entregue` e K10 designa `folha.services.competencia_paga.competencia_ja_paga`.

| Arquivo de teste | Leitor exercitado | Simulação anterior → atual | [nao verificado]
|---|---|---|
| `app/chamados/tests/test_atalho_he_na_central.py:298` | `app/ponto/services/gestao_he.py:479` | K6 e K10 já simulados. Contagem SQL adaptada aos dois Exists na mesma consulta. |
| `app/chamados/tests/test_bug_par_projetado.py:118` | `app/chamados/services/materializacao.py:885,1512` | K6 → K6 e K10. |
| `app/chamados/tests/test_bug_par_volta.py:30` | `app/chamados/services/materializacao.py:885,1512` | K6 → K6 e K10. Autoridades reais no controle U163 (`:506`). |
| `app/chamados/tests/test_e1_c2_grupo_vetado_inteiro.py:61` | `app/chamados/services/vigia_fio.py:857` | K6 → K10. |
| `app/chamados/tests/test_e1_entradas.py:275` | `app/chamados/management/commands/backfill_decisoes_pergunta.py:286,505` | K6 → K6 e K10. |
| `app/chamados/tests/test_e1_v13d_exportada_fora.py:57,216,326` | `app/chamados/services/fio.py:1740` e `app/chamados/management/commands/backfill_decisoes_pergunta.py:532` | K6 → ambos no helper do CLI; K10 no veto e na migração. |
| `app/chamados/tests/test_e1_v15d.py:126` | `app/chamados/services/vigia_fio.py:857` | K6 → K10. |
| `app/chamados/tests/test_e1_v5_portas_backfill.py:282,294` | `app/chamados/management/commands/backfill_decisoes_pergunta.py:286,532` | K6 → K6 e K10. |
| `app/chamados/tests/test_e1_v6_horizonte.py:344` | `app/chamados/services/fio.py:1740` | K6 → K10. |
| `app/chamados/tests/test_e4_backfill.py:216,223,254` | `app/ponto/services/fechamento.py:1920` e `app/chamados/services/foto_e4b.py:256` | K6 → K6 e K10, com a mesma visibilidade da entrega concorrente. |
| `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:338` | `app/chamados/services/materializacao.py:885` e `app/chamados/models.py:416` | K6 → K6 e K10. |
| `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:201` | `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:326` | K6 → K10. |
| `app/chamados/tests/test_o261e_f1_porta_encerramento.py:116` | `app/chamados/models.py:416` | K6 → K10. |
| `app/chamados/tests/test_s139.py:28` | `app/chamados/services/materializacao.py:885,1512` | K6 → K6 e K10. |
| `app/folha/tests/test_competencia_ja_paga.py:112,125` | `app/folha/services/competencia_paga.py:23` | TXT real como precondição do teste da assinatura pública de K6. Prova nova de custo e paridade individual/lote. |
| `app/folha/tests/test_porta_sem_beco.py:355` | `app/ponto/services/he_pendente_lavrado.py:344` | K6 → K10. Conservadas as duas chamadas esperadas e a mudança do relógio dentro da primeira leitura. |

O teste de custo da Central passa a exigir exatamente 6, 5 e 6 consultas por empresa nos respectivos cenários, contando as duas subconsultas Exists dentro da consulta do K10. `app/chamados/tests/test_atalho_he_na_central.py:303,307,310,313,317`.

## RED novo e mutantes para o Code

`app/folha/tests/test_competencia_ja_paga.py:125,135,148,152`

| Caso | Fonte esperada | Consultas esperadas |
|---|---|---:|
| Sem TXT e sem marca | `None` | 1 |
| Sem TXT, marca ativa | `paga_fora_do_sistema` | 1 |
| TXT vigente | `exportacao` | 2 |
| TXT revogado | `None` | 2 |
| TXT revogado, marca ativa | `paga_fora_do_sistema` | 2 |
| Marca inativa | `None` | 1 |
| Empresa inexistente | `None` | 1 |

Todos os casos comparam também a resposta booleana e a fonte com o lote. O RED na BASE deve aparecer pela contagem individual nos casos sem TXT e no caso com TXT vigente. `app/folha/tests/test_competencia_ja_paga.py:146-155`. Execução do RED [nao verificado].

| Mutante | Motivo esperado da morte |
|---|---|
| Trocar `if tem_txt and export.competencia_entregue(*tripla)` por `if tem_txt` | TXT revogado passa a entregar a competência. `app/folha/tests/test_competencia_ja_paga.py:139` |
| Eliminar `elif marca_ativa` | Marca ativa perde o efeito. `app/folha/tests/test_competencia_ja_paga.py:137,140` |
| Eliminar `tem_txt and` | K6 faz consulta adicional nos casos sem TXT. `app/folha/tests/test_competencia_ja_paga.py:136,137,148` |
| Retirar `ativo=True` do Exists da marca | Marca desfeita passa a pagar a competência. `app/folha/tests/test_competencia_ja_paga.py:141` |

Morte efetiva dos mutantes [nao verificado].

## Arquivos preservados

- Leitores diretos de K6 em `app/chamados/tests/test_e4c_f5_instante_c1.py:153,221`, `app/chamados/tests/test_f1nova_b2_leitores.py:508`, `app/folha/tests/test_he_retem_so_o_colab.py:449`, `app/folha/tests/test_raiox_dias_deriva.py:67` e `app/ponto/tests/test_feriado_um_juiz.py:68`.
- TXT real em `app/ponto/tests/test_e3_status_lavrado.py:299`.
- Simulações já direcionadas ao K10 em `app/ponto/tests/test_feriado_guarda_c11n.py:227` e `app/folha/tests/test_consumidores_competencia_paga.py:79`.
- Lote e escritores permanecem conforme a BASE. `app/folha/services/competencia_paga.py:55,121,144`.
- Diagrama reservado à sessão, conforme x_2. `app/core/tests/test_selo_diagrama_do_codigo.py:46`.

## Conferência local

- 71 testes sem banco passaram em `app/chamados/tests/test_e3_c8b_sem_banco.py:482` e `app/chamados/tests/test_e4_backfill_porta_c3.py:42`.
- Sintaxe dos 17 arquivos alterados e `git diff --check` conferidos.
- Tetos 148, 225 e 55 [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:526,531`, `app/core/tests/test_selo_performance.py:439`.
- Certificação RED-CERTO, suíte integral e verificador único pendentes do Code e do Opus [nao verificado]. [nao verificado]

## 23/12 06:35 · sessao 2c89bfc6f1ee · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: executar a medida na sombra e reconciliar os 620 historicos | onde: app/docs/RELATO-ARQUIVO.md:45711

## 1. Fundamentação da medida

- **Cadastro:** `POST /admin/folha/competenciapagaforadosistema/add/`, com `empresa`, `mes`, `ano`, `motivo` e `_save`. Desfazimento por `POST /admin/folha/competenciapagaforadosistema/<pk>/change/`, com `motivo` e `_save`. O admin exige permissão de inclusão ou alteração, respectivamente. A alteração somente está disponível para marca ativa. `app/config/urls.py:24`, `app/folha/admin.py:24-56`.
- **Tenant:** `juliani`, host `juliani.hasner.com.br`. O script usa superusuário ativo e confirma banco e esquema antes das escritas. `app/config/settings/saas.py:85-115`, `bin/sombra.sh:625-627`.
- **Migration:** `Migration.apply` com `schema_editor` é o caminho já empregado nos testes, inclusive dentro de `atomic`. A aplicação positiva do DDL sob django-tenants na sombra permanece [nao verificado]. O script confirma o roteador, a capacidade de rollback do DDL e a existência da tabela criada. `app/folha/tests/test_competencia_ja_paga.py:463-477`, `app/folha/tests/test_competencia_paga_lote2.py:134-143`.
- **Se o DDL transacional falhar:** o caminho alternativo seria migrar previamente o tenant da sombra e depois executar a medida transacional. Isso deixaria a tabela física e, usando `migrate`, o registro da migration. A própria 0014 preserva a tabela na reversão. A recomposição completa da sombra pela porta existente resolveria esse saldo. `app/folha/migrations/0014_competenciapagaforadosistema.py:47-50`, `CLAUDE.md:159`.
- **Cobrança:** a prévia da rota real percorre a seleção, a partição de verbos, a autorização por área e o K10, retornando antes de enviar push. A observação das chamadas à função real permite recuperar todos os PKs examinados, inclusive quando várias cobranças pertencem à mesma pessoa. `app/chamados/views_cobrar.py:69-128`.
- **Cartório:** a execução em `apply_=False` permite observar os dias efetivamente colocados em `dias_entregues` pelo corpo original. Também permite medir o veto individual do K9 no ramo O66. `app/ponto/services/cartorio.py:1061,1113-1116,1313-1330,1426-1434`.

## 2. Script

```python
import hashlib
import json
import logging

from collections import defaultdict
from contextlib import ExitStack
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import connection, router, transaction
from django.db.migrations.loader import MigrationLoader
from django.db.models import Q
from django.test import Client
from django.urls import reverse
from django.utils import timezone
from freezegun import freeze_time

from chamados.catalogo.motor import COBRANCA
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, DisputaSupervisao,
    FollowupChamado, PerguntaDisputa,
)
from chamados.reconciliador import _dia_fora_do_alcance_c
from chamados.services import cobranca_folha
from chamados.services.painel import qs_vivos
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.tarefa_do_dia import carga_da_tarefa
from chamados.services.vigia_fio import (
    carimbos_sem_lastro_por_dono,
    competencia_do_dia_entregue,
)
from colaboradores.models import Colaborador, Empresa
from core.models import LogAuditoria
from escala.models import CelulaDia
from folha.export import competencia_fechada_para_celula, hash_do_txt
from folha.models import (
    CompetenciaPagaForaDoSistema as Marca,
    ExportacaoDominio, RetratoFolha,
)
from folha.services.competencia_paga import competencia_ja_paga
from holerite.models import Holerite, LoteHolerite
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.management.commands.gerar_celulas import _competencias_exportadas
from ponto.models import DiaPago, FechamentoMensal, PeriodoFechado
from ponto.services import cartorio
from ponto.services.fechamento import (
    marcos_da_competencia, universo_da_competencia,
)

EMPRESAS = (2, 3, 4)
MES, ANO = 10, 2026
HOST = 'juliani.hasner.com.br'
ADMIN = 'admin:folha_competenciapagaforadosistema'
MIGRATION = ('folha', '0014_competenciapagaforadosistema')

# x_1, secao 7. Valores fornecidos, sem acesso a x_6 integral.
REFERENCIA = {
    2: (553, 135, 749, 394, 92),
    3: (123, 12, 183, 85, 19),
    4: (21, 21, 33, 20, 5),
}


class DesfazerEnsaio(Exception):
    pass


def conferir_sombra():
    assert settings.HASNER_SOMBRA
    assert settings.BANCO_DE_ENSAIO
    assert connection.settings_dict['HOST'] == 'sombra_db'
    assert connection.settings_dict['NAME'] == 'sombra'
    with connection.cursor() as cursor:
        cursor.execute('SELECT current_database(), current_schema()')
        assert cursor.fetchone() == ('sombra', 'juliani')


def instalar_0014():
    # app/folha/tests/test_competencia_ja_paga.py:463-477
    assert connection.features.can_rollback_ddl
    assert connection.in_atomic_block
    assert router.allow_migrate(
        connection.alias, 'folha', model_name=Marca._meta.model_name
    )
    tabela = Marca._meta.db_table
    assert tabela not in connection.introspection.table_names()

    loader = MigrationLoader(connection)
    assert MIGRATION not in loader.applied_migrations
    assert (
        'folha', '0013_retrato_lavrado_em_help_text_e3r3'
    ) in loader.applied_migrations

    migracao = loader.get_migration(*MIGRATION)
    anterior = loader.project_state([MIGRATION], at_end=False)
    with connection.schema_editor() as editor:
        migracao.apply(anterior.clone(), editor)

    assert tabela in connection.introspection.table_names()
    assert Marca.objects.count() == 0


def hash_linhas(qs):
    digest = hashlib.sha256()
    n = 0
    for linha in qs.order_by('pk').values().iterator(chunk_size=500):
        digest.update(json.dumps(
            linha, sort_keys=True, ensure_ascii=True,
            default=str, separators=(',', ':'),
        ).encode('utf-8'))
        digest.update(b'\n')
        n += 1
    return n, digest.hexdigest()


def foto_gravado():
    foto = {}
    for mes in (9, 10):
        for modelo in (
            FechamentoMensal, DiaPago, PeriodoFechado,
            ExportacaoDominio, RetratoFolha,
        ):
            foto[f'{mes:02d}_{modelo.__name__}'] = hash_linhas(
                modelo.objects.filter(mes=mes, ano=ANO)
            )

        for modelo in (Holerite, LoteHolerite):
            foto[f'{mes:02d}_{modelo.__name__}'] = hash_linhas(
                modelo.objects.filter(
                    competencia_mes=mes, competencia_ano=ANO
                )
            )

        # app/ponto/janelas.py:46-74
        filtro = Q(pk__in=[])
        for emp in Empresa.objects.all():
            ini, fim = janela_fechamento(mes, ANO, emp)
            filtro |= Q(
                colaborador__empresa_id=emp.pk,
                data__range=(ini, fim),
            )
        foto[f'{mes:02d}_CelulaDia'] = hash_linhas(
            CelulaDia.objects.filter(filtro)
        )

        # app/folha/export.py:570-581
        txts = tuple(
            (pk, hash_gravado, hash_do_txt(conteudo))
            for pk, hash_gravado, conteudo in
            ExportacaoDominio.objects.filter(mes=mes, ano=ANO)
            .order_by('pk')
            .values_list('pk', 'hash_sha256', 'conteudo')
        )
        foto[f'{mes:02d}_TXT'] = (len(txts), txts)

    # Superconjunto integral, inclusive legados sem data determinavel.
    for modelo in (
        CelulaDia, ChamadoColaborador, FollowupChamado,
        DisputaSupervisao, PerguntaDisputa, DecisaoPergunta,
    ):
        foto[f'integral_{modelo.__name__}'] = hash_linhas(
            modelo.objects.all()
        )
    return foto


def competencia(dia, emp):
    if dia is None:
        return None
    fim = janela_atual(dia, emp)[1]
    return fim.year, fim.month


def medir_cobranca(cliente, emp, vivos, m):
    # app/chamados/services/cobranca_folha.py:29-82
    comps = {
        ch.pk: competencia(cobranca_folha.dia_do_chamado(ch), emp)
        for ch in vivos
    }
    pessoas = {ch.pk: ch.colaborador_id for ch in vivos}

    m['vivos10'] = {
        pk for pk, comp in comps.items() if comp == (ANO, MES)
    }
    m['vivos10_dia_do_fato'] = {
        ch.pk for ch in vivos
        if competencia(dia_do_fato(ch), emp) == (ANO, MES)
    }
    m['status_COBRANCA10'] = {
        ch.pk for ch in vivos
        if ch.pk in m['vivos10'] and ch.status_local in COBRANCA
    }
    m['vivos_sem_data'] = {
        pk for pk, comp in comps.items() if comp is None
    }
    m['vivos_anteriores09'] = {
        pk for pk, comp in comps.items()
        if comp is not None and comp < (ANO, 9)
    }

    examinados = {}
    regra_real = cobranca_folha.muda_a_folha

    def observar(ch, *args, **kwargs):
        resposta = regra_real(ch, *args, **kwargs)
        examinados[ch.pk] = resposta
        return resposta

    # A regra continua sendo executada pelo leitor da rota real.
    # app/chamados/views_cobrar.py:76-128
    with patch.object(cobranca_folha, 'muda_a_folha', new=observar):
        resposta = cliente.post(
            reverse('chamados:cobrar_massa'),
            {'empresa': str(emp.pk), 'previa': '1'},
            secure=True,
        )

    assert resposta.status_code == 200
    previa = resposta.json()
    assert previa['ok'] and previa['previa']
    assert len(examinados) == previa['chamados']

    recusas = {
        e['pk']: (e['motivo'], e['destino'])
        for e in previa['excluidos']
    }
    efetivos = {pk for pk, permite in examinados.items() if permite}

    assert set(examinados) - efetivos == set(recusas)
    assert len({pessoas[pk] for pk in efetivos}) == previa['colabs']

    m['verbo_cobrar10'] = set(examinados) & m['vivos10']
    m['em_cobranca10'] = efetivos & m['vivos10']
    m['pessoas_cobradas10'] = {
        pessoas[pk] for pk in m['em_cobranca10']
    }
    m['em_cobranca_anteriores09'] = (
        efetivos & m['vivos_anteriores09']
    )

    for motivo, destino in (
        ('exportada', 'DP'),
        ('paga_fora', 'DP'),
        ('sem_data', 'triagem de data'),
    ):
        ids = {
            pk for pk, causa in recusas.items()
            if causa == (motivo, destino)
        }
        assert len(ids) == previa[f'fora_da_folha_{motivo}']
        m[f'excluidos_{motivo}_empresa'] = ids
        if motivo != 'sem_data':
            m[f'excluidos_{motivo}10'] = ids & m['vivos10']

    m['previa_pessoas_empresa'] = previa['colabs']
    m['previa_ja_cobrados_empresa'] = previa['ja_cobrados']
    m['previa_sem_app_empresa'] = previa['sem_app']
    m['previa_a_enviar_empresa'] = previa['a_enviar']
    return pessoas, recusas


def medir_perguntas(emp, ini, fim, agora, vivos, m):
    # app/chamados/juizes.py:936-970
    perguntas = list(
        PerguntaDisputa.objects.filter(
            disputa__colaborador__empresa_id=emp.pk,
            data_evento__range=(ini, fim),
        ).select_related(
            'disputa__colaborador__empresa',
            'celula', 'chamado_destino', 'disputa__chamado',
        ).prefetch_related('decisoes')
    )
    pessoas = {p.pk: p.disputa.colaborador_id for p in perguntas}
    m['perguntas_vivas10'] = set()
    m['perguntas_alcance_cobranca10'] = set()
    m['perguntas_fora_alcance10'] = set()

    for p in perguntas:
        if pergunta_viva(p, agora=agora):
            m['perguntas_vivas10'].add(p.pk)
            # app/chamados/reconciliador.py:915-948
            fora = _dia_fora_do_alcance_c(
                p, p.disputa.colaborador, p.data_evento
            )
            chave = (
                'perguntas_fora_alcance10' if fora
                else 'perguntas_alcance_cobranca10'
            )
            m[chave].add(p.pk)

    # Portao real da espinha, no pos-estado resolvido.
    # app/chamados/models.py:381-424
    m['perguntas_seguram_fecho10'] = {
        p.pk
        for ch in vivos
        for p in ch._vivas_entre(
            'resolvido', ch._ancoradas(agora=agora), agora=agora
        )
        if p.pk in pessoas
    }

    # A tarefa e a pendencia do app sao leitores distintos.
    # app/chamados/services/pergunta_no_app.py:73-89,116-128
    # app/chamados/services/tarefa_do_dia.py:285-298,725-754
    colabs = list(
        Colaborador.objects.filter(pk__in=set(pessoas.values()))
        .select_related('empresa')
    )
    m['perguntas_pendentes_app10'] = set()
    m['perguntas_tarefa_responder10'] = set()
    m['perguntas_tarefa_admin10'] = set()

    if colabs:
        carga = carga_da_tarefa(colabs, ini, fim, agora)
        por_id = {c.pk: c for c in colabs}

        for c in colabs:
            m['perguntas_pendentes_app10'].update(
                p.pk for p in consulta_do_app(c, agora=agora)['pendentes']
                if p.pk in pessoas
            )

        pares = {
            (p.disputa.colaborador_id, p.data_evento)
            for p in perguntas
        }
        for cid, dia in sorted(pares):
            tarefa = carga.tarefa(por_id[cid], dia)
            for instancia in tarefa['instancias']:
                pk = instancia['pergunta_id']
                if pk not in pessoas:
                    continue
                for acao in instancia['acoes']:
                    if acao['de'] == 'admin':
                        m['perguntas_tarefa_admin10'].add(pk)
                    if (
                        acao['de'] == 'colaborador'
                        and acao['acao'] == 'responder'
                    ):
                        m['perguntas_tarefa_responder10'].add(pk)

    # Leitor do passivo DP com a fonte do pagamento.
    # app/chamados/services/vigia_fio.py:805-845
    for motivo, ids in carimbos_sem_lastro_por_dono(
        [emp.pk], por_fonte=True
    ).items():
        m[f'carimbos_{motivo}_empresa'] = set(ids)

    return pessoas


def medir_cartorio(emp, ini, fim, agora, m):
    hoje = timezone.localdate(agora)
    celulas10 = CelulaDia.objects.filter(
        colaborador__empresa_id=emp.pk,
        data__range=(ini, fim), data__lt=hoje,
    )
    pares = set(celulas10.values_list('colaborador_id', 'data'))
    memo = {}

    m['dias_celula10'] = pares
    m['dias_competencia_entregue10'] = {
        (cid, dia) for cid, dia in pares
        if competencia_do_dia_entregue(dia, emp, memo=memo)
    }
    m['dias_cartorio_entregues10'] = set()
    m['dias_cartorio_veto_O6610'] = set()

    # Observar os conjuntos preenchidos pelo proprio cartorio.
    # app/ponto/services/cartorio.py:1313-1330,1426-1434
    corpo_real = cartorio._julgar_colab_corpo

    def observar_corpo(c, cels, **kwargs):
        retorno = corpo_real(c, cels, **kwargs)
        m['dias_cartorio_entregues10'].update(
            (c.pk, dia) for dia in kwargs['dias_entregues']
            if ini <= dia <= fim
        )
        dias_ato = kwargs['out'].get('_dias_do_ato', {})
        m['dias_cartorio_veto_O6610'].update(
            (c.pk, dia)
            for dia in dias_ato.get(
                'lavras_o66_bloqueadas_competencia_fechada', set()
            )
            if ini <= dia <= fim
        )
        return retorno

    # Mesma entrada do command: todas as celulas passadas da pessoa.
    # app/ponto/management/commands/processar_cartorio.py:40-71
    with patch.object(
        cartorio, '_julgar_colab_corpo', new=observar_corpo
    ):
        for cid in sorted({cid for cid, _ in pares}):
            c = Colaborador.objects.select_related('empresa').get(pk=cid)
            cels = list(CelulaDia.objects.filter(
                colaborador=c, data__lt=hoje
            ).order_by('data'))
            cartorio.julgar_colab(
                c, cels, hoje=hoje, agora=agora,
                apply_=False, emissor=Emissor(),
                out=cartorio.contadores(), reler_lote=True,
            )


def medir(cliente, agora):
    resultado = {}
    for eid in EMPRESAS:
        emp = Empresa.objects.get(pk=eid)
        ini, fim = janela_fechamento(MES, ANO, emp)
        m = {}

        # Universo real do escritor e das telas de fechamento.
        # app/ponto/services/fechamento.py:511-572
        universo = set(universo_da_competencia(
            MES, ANO, eid
        ).values_list('pk', flat=True))
        m['universo'] = universo

        fontes = {
            cid: tuple(competencia_fechada_para_celula(
                eid, MES, ANO, colaborador_id=cid, fontes=True
            ))
            for cid in sorted(universo)
        }
        m['K9_abertas'] = {
            cid for cid, f in fontes.items() if not f
        }
        for fonte in ('holerite', 'exportacao', 'paga_fora_do_sistema'):
            m[f'K9_{fonte}'] = {
                cid for cid, f in fontes.items() if fonte in f
            }

        # Consumidor real da guarda de regeneracao.
        # app/ponto/management/commands/gerar_celulas.py:135-191
        m['K9_protegidos_gerador'] = {
            cid for cid in universo
            if (ini, fim, MES, ANO) in _competencias_exportadas(eid, cid)
        }

        paga = competencia_ja_paga(eid, MES, ANO)
        m['K10_colaboradores_alcancados'] = (
            set(universo) if paga else set()
        )
        marco = marcos_da_competencia(eid, MES, ANO)
        for chave in ('paga', 'exportada', 'holerite_publicado'):
            m[f'marco_{chave}'] = int(marco[chave])

        vivos = list(qs_vivos(f_empresa=str(eid)))
        ch_pessoas, recusas = medir_cobranca(cliente, emp, vivos, m)
        p_pessoas = medir_perguntas(emp, ini, fim, agora, vivos, m)
        medir_cartorio(emp, ini, fim, agora, m)

        resultado[eid] = (m, fontes, ch_pessoas, p_pessoas, recusas)

    conferir_sombra()
    return resultado


def conferir_trilha(marca, acao, ator, antes, depois):
    evento = LogAuditoria.objects.get(
        modelo='CompetenciaPagaForaDoSistema',
        objeto_id=marca.pk,
        acao=acao,
    )
    assert evento.usuario_id == ator.pk
    assert evento.valor_antes['ativo'] is antes
    assert evento.valor_depois['ativo'] is depois


def cadastrar(cliente, ator):
    marcas = {}
    for eid in EMPRESAS:
        resposta = cliente.post(
            reverse(f'{ADMIN}_add'),
            {
                'empresa': eid, 'mes': MES, 'ano': ANO,
                'motivo': 'Ensaio CORTE-LU2-06-PAGA',
                '_save': '1',
            },
            secure=True,
        )
        assert resposta.status_code == 302
        conferir_sombra()

        marca = Marca.objects.get(
            empresa_id=eid, mes=MES, ano=ANO, ativo=True
        )
        assert marca.marcado_por_id == ator.pk
        conferir_trilha(
            marca, 'marcar_competencia_paga', ator, False, True
        )
        marcas[eid] = marca.pk

    assert Marca.objects.filter(ativo=True).count() == 3
    return marcas


def desfazer_pela_tela(cliente, ator, marcas):
    for eid, pk in marcas.items():
        resposta = cliente.post(
            reverse(f'{ADMIN}_change', args=[pk]),
            {'motivo': 'Desfazimento do ensaio', '_save': '1'},
            secure=True,
        )
        assert resposta.status_code == 302
        conferir_sombra()
        marca = Marca.objects.get(pk=pk)
        assert not marca.ativo
        assert marca.desfeito_por_id == ator.pk
        conferir_trilha(
            marca, 'desfazer_competencia_paga', ator, True, False
        )

    assert Marca.objects.count() == 3
    assert Marca.objects.filter(ativo=True).count() == 0


def quantidade(valor):
    return len(valor) if isinstance(valor, set) else int(valor)


def mostrar_colabs(rotulo, ids):
    print(rotulo, len(ids), ' '.join(
        f'col{cid:03d}' for cid in sorted(ids)
    ))


def apresentar(fases, hashes):
    for eid in EMPRESAS:
        a, af, ac, ap, _ = fases[0][eid]
        d, df, dc, dp, recusas = fases[1][eid]
        r, rf, rc, rp, _ = fases[2][eid]

        

[truncado em 20000 de 30275 caracteres]

## 23/12 06:33 · sessao 556e82ee8b30 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: resolver custo da leitura individual e executar RED-CERTO pelo Code | onde: app/folha/services/competencia_paga.py:23

## Construção

| Arquivo | Alteração |
|---|---|
| `folha/services/competencia_paga.py:23,45` | K10 consulta K6 no momento da chamada. Individual usa três argumentos e lote conserva duas leituras. |
| `chamados/views_cobrar.py:36` | Cobrança individual volta a admitir chamado sem data. |
| `chamados/services/vigia_fio.py:805,839,861` | Retirados `por_fonte` e `fonte`. Preservados os baldes históricos por dono. |
| `ponto/services/fechamento.py:1934` | Violações calculadas pela evidência histórica de TXT e holerite. |
| `templates/chamados/painel_gestao.html:39,74` | Lista textual rolável pelo diálogo existente, com altura máxima de 60vh. |
| `core/tests/testes_sem_relogio.txt:385` | Retirada a entrada do teste que passou a congelar o relógio. |

O diálogo utiliza `textContent`, que preserva a apresentação segura dos valores, inclusive a quantidade de excluídos. `app/templates/core/_dialogo.html:190`.

## Vermelhos do x_2

- **A — feriado:** dublê consulta K10 e conserva as asserções de ordem. K1b-6. `app/ponto/tests/test_feriado_guarda_c11n.py:220`.
- **A — batidas:** pendência K1b-2, detalhada abaixo.
- **B — E1, migração, F1:** K1b-1 recupera a assinatura pública do K6. Os testes indicados permanecem no texto da BASE. Aprovação pelo Code [nao verificado]. `app/folha/services/competencia_paga.py:25`.
- **B — cobrança:** K1b-3 recupera o comportamento individual sem data. `app/chamados/views_cobrar.py:36`.
- **B — E3 e E4:** carga em lote, dublês do pagamento e testemunha da entrega concorrente adequados. `app/chamados/tests/test_e3_c8b_sem_banco.py:556`, `app/chamados/tests/test_e4_backfill_porta_c3.py:291`, `app/chamados/tests/test_e4_backfill.py:214`.
- **B — relatórios:** dublê da origem K10. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:138`.
- **C — calendário:** pendência K1b-8.
- **C — recorte R6:** recuperada a chamada de três argumentos. `app/folha/tests/test_porta_sem_beco.py:372`, `app/folha/services/competencia_paga.py:29`.
- **C — template e relógio:** aplicados K1b-10 e K1b-11. `app/templates/chamados/painel_gestao.html:39,74`, `app/core/tests/testes_sem_relogio.txt:385`.
- **C — diagrama:** regeneração pertence à sessão, conforme K1b-12.

## Cartório

Na competência marcada, o ramo sem adesão preserva a ata anterior que contém `batida_sem_par`. O ramo normal pula igualmente a lavra com ata sem par ou ponta sem par de turno encerrado. O dia entregue é registrado no conjunto do ato automático.

`app/ponto/services/cartorio.py:1431,1505,1677`.

## RED e mutantes para o Code

| Mutante | Testemunha |
|---|---|
| Voltar a importar K6 no topo do módulo | `app/folha/tests/test_competencia_ja_paga.py:112` |
| Ignorar a marca externa no lote | `app/chamados/tests/test_e3_c8b_sem_banco.py:556` |
| Reconsultar TXT após materializar o acervo | `app/chamados/tests/test_e3_c8b_sem_banco.py:576` |
| Recusar cobrança individual sem data | `app/chamados/tests/test_e5_cobrar.py:34` |
| Calcular violações diretamente pelo marco visual `paga` | `app/ponto/tests/test_marco_da_competencia.py:68,92,109` |
| Vigia voltar a consultar exclusivamente K6 | `app/folha/tests/test_consumidores_competencia_paga.py:749` |

K1b-7: a Central verifica a presença da chave antes de acessá-la. Os B4 receberam cabeçalhos históricos literais, permitindo executar as asserções sem depender da assinatura de `_cabeca`. `app/folha/tests/test_consumidores_competencia_paga.py:175,422,445`.

RED efetivo em 9298, morte dos mutantes e certificação [nao verificado].

## Bloqueios

**1. Tetos de consultas — K1b-2 e K1b-8.**

O K6 individual realiza uma leitura de TXT. Quando a competência está aberta, K10 precisa consultar a existência da marca ativa. `app/folha/export.py:702`, `app/folha/services/competencia_paga.py:31`.

| Caminho | x_2 | Teto |
|---|---:|---:|
| Batida, um furo que fica | 149 | 148 |
| Batida, três furos que ficam | 226 | 225 |
| Calendário | 56 | 55 |

Os memos existentes já abrangem a rodada do cartório, o gate F1 e as leituras de fechamento do calendário. Não identifiquei uma duplicação eliminável nesses cenários. Atribuição SQL e nova contagem [nao verificado]. `app/ponto/services/cartorio.py:1424`, `app/chamados/models.py:407`, `app/ponto/services/fechamento.py:2067`.

A leitura conjunta exigiria intervenção no carregamento do K6, em `app/folha/export.py:702`, fora dos arquivos autorizados.

**2. Diagrama — K1b-12.** Regeneração de `app/docs/ARQUITETURA.mmd` pela sessão. `app/core/tests/test_selo_diagrama_do_codigo.py:46`.

## Verificação e saldo

- Execução local sem banco de E3 C8b e E4 C3: **71 testes passaram**. `app/chamados/tests/test_e3_c8b_sem_banco.py`, `app/chamados/tests/test_e4_backfill_porta_c3.py`.
- Sintaxe dos 12 arquivos Python alterados e `git diff --check` conferidos.
- Suite integral, limites de consultas e comportamento visual [nao verificado]. [nao verificado]
- Caso de origem, empresas 2, 3 e 4 de 10/2026, com zero dos 499 chamados cobrados após a marcação [nao verificado].

## 23/12 06:29 · sessao 31dd6407450a · REABERTURA-QUE-A-PORTA-RECUSA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: pouso com suite inteira da junção verde conforme x_4 | onde: app/chamados/services/fio.py:599

## 1. Regra primeiro, confronto com os testes [nao verificado]

Expectativas derivadas do A9 e da regra anterior de eleição (`app/docs/BACKLOG.md:2248`, `app/chamados/services/fio.py:165-208`).

| Caso | Resposta esperada pelo corte | Confronto com o teste | [nao verificado]
|---|---|---|
| C1 | Fechada de outro container: formulário ausente, POST recusado. | Confere. `test_reabertura_que_a_porta_recusa.py:127-136` |
| C2 | Eleger a fechada própria mais recente e reabrir exclusivamente ela. | Confere. `test_reabertura_que_a_porta_recusa.py:138-149` |
| C3 | Aberta pelo destino: oferecer a reabertura da fechada própria. | Confere. `test_reabertura_que_a_porta_recusa.py:151-160` |
| C4 | Aberta própria: preservar a supressão da base. | Confere com a base. A equivalência com a aceitação do POST tem a ressalva FILA 1 abaixo. `test_reabertura_que_a_porta_recusa.py:162-168` |
| C5 | Fechada própria com duas reaberturas: somente aviso do limite. | Confere. `test_reabertura_que_a_porta_recusa.py:170-175` |
| C6 | Fechada externa no limite: histórico preservado, formulário e aviso ausentes naquele cartão. | Confere. `test_reabertura_que_a_porta_recusa.py:177-184` |
| C7 | Conferir eleição, visibilidade, contador e HTML contra a consulta da porta. | Confere para os cenários exercitados. O teste incorpora a supressão de C4. `test_reabertura_que_a_porta_recusa.py:101-116` | [nao verificado]

## 2. Autoridade do A9

- **Aval B:** “PROIBIDO esconder pergunta/validar/reabertura em fechada”. `app/docs/PROMPTS.md:2850`
- **Aval C:** “SUBSTITUI INTEIRO o 82-B-1845” e “proibido esconder o que a PORTA aceita”. `app/docs/PROMPTS.md:2859`
- **A9:** “o form de reabertura admin so aparece para D que a porta reabre”. `app/docs/BACKLOG.md:2248`

O aval C prevalece. O desaparecimento do formulário recusado no R1 inverso está expressamente autorizado pelo A9.

A medida fornecida registra 117 cartões afetados, 68 colaboradores distintos, 7.573 controles com alvo e zero falsos positivos ou negativos. As somas dos cartões mensais conferem. `x_2_corte_e_medida.txt:5-17`

## 3. Consumidores dos três campos

- **Template:** é o único consumidor de produção encontrado dos três campos. `app/templates/chamados/partials/modal_fio.html:428-438`
- **GET e POST do modal:** ambos consomem o mesmo montador. `app/chamados/views.py:928`, `app/chamados/services/fio.py:796`
- **API e aplicativo:** os leitores localizados usam a eleição e a carga das perguntas. `app/api/views.py:2532`, `app/chamados/services/janela_colab.py:94`
- **Comandos:** o escalonador usa o seletor em lote. `app/ponto/management/commands/escalonar_chamados_supervisao.py:149`
- **Testes:** os consumidores diretos são o novo C7, o teste do cartão misto e a âncora do template. `app/chamados/tests/test_reabertura_que_a_porta_recusa.py:111-113`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:195,302-303,786`

Perda de informação necessária por outro consumidor [nao verificado].

## 4. Eleição da tela e da porta

A função é a mesma. O universo tem uma diferença de propriedade.

- A porta consulta todas as fechadas com `chamado=ch`. `app/chamados/services/acoes_disputa.py:285-288`
- A tela restringe a carga histórica ao colaborador e agrupa pelo chamado. `app/chamados/services/fio.py:280-292,592`

| Contraexemplo procurado | Resultado |
|---|---|
| Fechada própria e aberta de outro chamado | Formulário da própria preservado. `fio.py:592-600` |
| Duas fechadas | Vence a maior `fechada_em`, com desempate pela maior PK. `fio.py:197-208` |
| Fechada sem `fechada_por` | Elegível pela data de fechamento. O teste anterior cobre inclusive essa apresentação. `fio.py:208`, `test_views.py:243-275` | [nao verificado]
| Fechada eleita no limite | Aviso de limite e POST recusado, mesmo existindo fechada mais antiga abaixo do limite. `modal_fio.html:429-431`, `models.py:2646-2647` |

**FILA 1 — Supressão da aberta própria e aceitação pela porta.**

O produtor real é o primeiro POST de reabertura. C2 demonstra a transição que deixa uma disputa aberta e outra fechada no mesmo container. Um POST subsequente pode eleger a fechada restante, pois `reabrir_admin` verifica o estado da disputa selecionada, o limite e o usuário. C7 reproduz a supressão da tela em sua expectativa. A segunda execução efetiva e sua incidência na frota [nao verificado]. A supressão já existia na base. `app/chamados/tests/test_reabertura_que_a_porta_recusa.py:138-149`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:170-182`, `app/chamados/services/acoes_disputa.py:286-305`, `app/chamados/models.py:2641-2668`

**FILA 2 — A3, diferença de universo por dono, já registrada.**

Uma fechada de outro colaborador ligada ao container pode ser eleita pela porta e excluída pela carga da tela. A possibilidade de esconder um formulário anteriormente aceito existe caso o cabeçalho fechado por destino sustentasse o formulário antigo. Produtor desse vínculo cruzado e ocorrência desse contraexemplo na frota [nao verificado]. O A3 está expressamente registrado entre os itens que seguem em fila. `app/chamados/services/fio.py:280-292,592-604`, `app/chamados/services/acoes_disputa.py:286`, `app/docs/BACKLOG.md:2247`

## 5. Limite de duas reaberturas

O zero sem alvo é correto para o contador do formulário. O histórico mantém sua própria exibição de `reaberturas_admin`, inclusive quando alcançou 2/2. A ressalva de propriedade permanece no A3. `app/chamados/services/fio.py:599-604`, `app/templates/chamados/partials/modal_fio.html:423-431`

## 6. Teste antigo invertido [nao verificado]

As provas relevantes foram preservadas:

- Pergunta viva e botão Validar nas duas cascas. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:138-144,294-295`
- Nomeação exclusiva da disputa pelo cartão container. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:296-303`
- Eleição correta e reabertura pelo POST. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:184-198`

A ausência integral do formulário agora garante também a ausência de sua nomeação indevida. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:296`

## 7. Órfãos — L-111

**FILA 3 — Documentação da regra revogada.**

Sobrevivem duas docstrings que citam a proibição ampla do aval B:

- `app/chamados/services/fio.py:203-204`
- `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:4-5`

Devem registrar a autoridade atual do A9. A variável `_do_limite` e sua derivação pelo cabeçalho foram retiradas do montador. `app/chamados/services/fio.py:596-604`

## 8. Classes de reprovação e provas

- **Segundo juiz:** seletor compartilhado. As diferenças preexistentes estão nas filas 1 e 2. `app/chamados/services/fio.py:197-208,592-604`
- **Derivação paralela e fallback:** visibilidade e contador derivam diretamente do alvo atribuído. `app/chamados/services/fio.py:599-604`
- **Selo sem mordida:** o anexo informa controle de 79 testes verdes, RED de C1/C6 e cinco mutantes mortos. `x_4_provas.txt:1-8` [nao verificado]
- **Except que engula:** o trecho alterado contém somente seleção e atribuições. `app/chamados/services/fio.py:592-604`

A suite inteira da junção informa **21.567 testes, zero vermelhos, rc=0**. `x_4_provas.txt:9-10` [nao verificado]

Hash conferido independentemente e execução independente das provas [nao verificado]. A verificação foi exclusivamente de leitura.

**Parecer:** A9 aprovado para pouso, com três itens de fila e zero bloqueadores demonstrados. `app/chamados/services/fio.py:599-604`

_6710 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
