# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 06:50** · publicado em **19/12/2026 06:50** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 06:50 · sessao 8b98effaab3e · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | fatia livre ja: nenhuma | perguntas de lei: 0 | proximo: preparar PROPOSITOR e liberar os dois selos compartilhados | onde: app/core/tests/test_medida_turno_do_par.py:229,287,543-550

## 1. Resultado do censo

Os 16 sítios fora do motor estão distribuídos em dez arquivos. O corte de 18/12 às 14:10 continua vigente e exige a baixa efetiva da dívida. (`app/ponto/tests/test_contract_no_batida_date.py:172-345`, `app/docs/CORTES.md:751-757`)

**Achado de concorrência:** além da catraca J, existe uma segunda catraca que registra as ocorrências de derivação do dia e exige a atualização do registro no mesmo commit da cura. Os dois arquivos de teste estão em voo na MOTOR-LE-O-TURNO. O segundo também está na INTERVALO. Isso impede uma fatia integralmente independente neste momento. (`app/core/tests/test_medida_turno_do_par.py:200-237,258-295,518-550`, anexo x_3)

O hash foi recebido como premissa. A cópia está sem metadados Git acessíveis. HEAD, execução dos testes e impacto atual em produção [nao verificado]. [nao verificado]

### Autoridades disponíveis

| Pergunta | Autoridade existente |
|---|---|
| A que dia pertence cada PK? | `dia_das_batidas` (`app/ponto/turnos.py:3027-3054`). |
| A que dia pertence esta batida ou tentativa? | `dia_do_turno_da_batida` (`app/ponto/turnos.py:3070-3096`). |
| A que dias pertencem estas PKs de vários colaboradores? | `dias_das_batidas_identificadas` (`app/ponto/turnos.py:3057-3062`). |
| Quais batidas compõem os turnos deste dia? | `batidas_do_dia_turno` (`app/ponto/turnos.py:3416-3444`). |
| Qual o dia, estado e composição de cada turno? | `turnos_do_colab` e `Turno.data_turno` (`app/ponto/turnos.py:43,1864`). |
| Quais dias um salvamento afetou? | `julgamento_do_salvamento`, `dias_do_salvamento` (`app/ponto/turnos.py:3246-3292`). |
| Qual dia o motor atribuiu ao período já apurado? | `ResultadoMes.dia_da_jornada[id(periodo)]` (`app/ponto/motor_calculo_v2.py:313,3011`). |

A carga de `dia_das_batidas` considera o histórico apurável, células, vínculos e DNA. Chamar uma vez por batida repetiria esse trabalho. Existe carga em lote com compartilhamento do julgamento. (`app/ponto/turnos.py:3140-3235,3295-3385`)

## 2. Os 16 sítios

Os REDs abaixo são especificações de casos sintéticos pela regra. Quando há teste já escrito, indico sua localização. A ocorrência desses casos na frota atual permanece [nao verificado]. [nao verificado]

### Fatia A — `disputa_emissao.py` (2)

**1. `app/chamados/services/disputa_emissao.py:810` — dia da entrada**

- **Pergunta.** A entrada pertence ao par que resolve o chamado? Lê o dia civil mediante `localtime(...).date()`. O núcleo já entregou o turno, seu `data_turno` e seu `cross_meianoite`. (`app/chamados/services/disputa_emissao.py:786-813`, `app/ponto/turnos.py:319-331`)
- **Destino.** Cobrança. Alimenta `motivo_fora_da_fabrica` e os emissores de regularização. (`app/chamados/services/disputa_emissao.py:881-894,1192,1219`)
- **RED.** Escala noturna D 23:50–D+1 07:50, E D+1 00:02, S D+1 07:50. O turno pertence a D, embora ambas as batidas tenham data civil D+1. O teste atual da função deixa de reconhecer a virada. (`app/ponto/turnos.py:255-331`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`)
- **Custo e ciclo.** Zero consultas adicionais para ler o turno existente. A função já importa localmente `turnos_do_colab`. (`app/chamados/services/disputa_emissao.py:802-813`)

**2. `app/chamados/services/disputa_emissao.py:811` — dia da saída**

- **Pergunta.** A saída fecha o turno denunciado na data de referência? Lê o dia civil localizado da saída. A autoridade sobre o dia da jornada é `t.data_turno`. (`app/chamados/services/disputa_emissao.py:811-813`, `app/ponto/turnos.py:319-331`)
- **Destino.** A mesma decisão de cobrança do sítio 1, inclusive a causa `turno_fechado_na_virada` apresentada pelo leitor do painel. (`app/chamados/services/disputa_emissao.py:881-894`, `app/chamados/services/pergunta_no_app.py:176`)
- **RED.** Noturno D 19:00–D+1 07:00, par completo nessas horas. O predicado civil também absolve a referência D+1. O par pertence a D. O chamado de D+1 precisa ser julgado pelo seu próprio fato. Controle de par completo e de intervalo que cruza meia-noite já existe. (`app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`, `app/ponto/turnos.py:319-331`)
- **Custo e ciclo.** Os dois sítios devem aproveitar a mesma leitura do turno. O predicado envolve também a duração máxima de 26 horas. (`app/chamados/services/disputa_emissao.py:803-813`)

**Cuidado da fatia.** `cross_meianoite` no juiz compara o dia da saída com o `data_turno`. Por isso, sua semântica abrange inclusive o RED da entrada atrasada depois de meia-noite. (`app/ponto/turnos.py:329-331`)

### Fatia B — `escala/utils.py` (1)

**3. `app/escala/utils.py:1965` — destino da sobra**

- **Pergunta.** Em qual linha da grade deve cair uma marca ainda não consumida? `locs[_k][0]` já foi localizado, e `.date()` obtém a data civil. (`app/escala/utils.py:1452,1960-1983`)
- **Autoridade.** `dia_das_batidas` responde quem reclama a PK, inclusive quando nenhum turno a reclama. A grade já dispõe de turnos julgados na pré-passagem e posteriormente com sua própria ata. (`app/ponto/turnos.py:3027-3054`, `app/escala/utils.py:1584-1604,2029-2049`)
- **Destino.** Tela, cobrança e indiretamente dinheiro. A sobra ocupa `I` ou entra em `orfas`, participa dos overlays, da ata e do veredito consumido pelo cartório. (`app/escala/utils.py:1970-2001,2033-2049,2061-2067`)
- **RED.** Cadastro D 23:50–D+1 07:50, marcas 00:02 e 07:50 de D+1 ainda sobrando na montagem. Se reclamadas pelo turno D, seu destino é D. Uma marca realmente sem reclamante segue no dia em que ocorreu. Cobrir também a segunda madrugada, D+2, do exemplo já selado. (`app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`, `app/ponto/turnos.py:3030-3034`)
- **Custo e ciclo.** Aproveitar o julgamento da pré-passagem e compatibilizá-lo com a ata desta montagem. A carga histórica importa `escala.utils.marcos_dna_periodo`. Há risco de dependência circular e de ler a ata anterior se simplesmente for feita nova consulta. (`app/ponto/turnos.py:3148-3149,3220-3225`, `app/escala/utils.py:2013-2049`)

### Fatia C — `folha/export.py` (1)

**4. `app/folha/export.py:518` — férias com batida**

- **Pergunta.** Qual dia entra no cruzamento férias × batida que retém o colaborador? Usa data civil localizada. (`app/folha/export.py:478-530`)
- **Autoridade.** A função já consulta `dia_das_batidas` para publicar separadamente o dia do turno das marcas retidas. O juiz do dia responde a esse segundo campo. O cruzamento físico entre instante trabalhado e período de férias possui semântica própria descrita na função. (`app/folha/export.py:478-494,517-530`)
- **Destino.** Retenção do TXT, tela administrativa e retrato da folha. (`app/folha/export.py:910-911,999-1009`, `app/folha/retrato_folha.py:1286,1314-1315`)
- **Caso discriminante.** Férias começam D+1. Plantão D 19:00–D+1 07:00, E19:00/S07:00. A saída ocorreu fisicamente nas férias, mas pertence ao turno D. A L-085 atribui a jornada a D. O comportamento da retenção diante dessa distinção precisa ser preservado ou demonstrado pelo teste da regra específica de férias. Os testes existentes cobrem presença, ausência, cancelamento e competência, mas a prova de equivalência na virada está [nao verificado]. (`app/docs/LEIS.md:119`, `app/folha/tests/test_ferias_com_batida.py:74-102`)
- **Custo e ciclo.** Hoje há carga de batidas por colaborador e consulta do juiz quando existem marcas retidas. A carga em lote por PK está disponível. O import do juiz já está dentro da função. (`app/folha/export.py:501,516-528`, `app/ponto/turnos.py:3057-3062`)

### Fatia D — `ponto/calculador/nucleo.py` (2)

**5. `app/ponto/calculador/nucleo.py:141` — `_e.date()`**

- **Pergunta.** Qual a chave diária do segmento de trabalho quando o terceiro elemento do par está ausente? Lê `.date()` diretamente do instante recebido. (`app/ponto/calculador/nucleo.py:110-159`)
- **Autoridade.** O terceiro elemento já transporta o dia da jornada, proveniente do mapa do resultado. Com apenas dois datetimes, o núcleo puro não possui identidade da batida nem cadastro suficiente para consultar o juiz. (`app/ponto/calculador/nucleo.py:135-141`, `app/ponto/calculador/alimentacao.py:87-102,129-168`)
- **Destino.** Rubricas por dia do calculador, releitura do período e DIFF. (`app/ponto/calculador/alimentacao.py:518-524`, `app/ponto/calculador/periodo.py:350`, `app/ponto/management/commands/diff_calculador.py:448`)
- **RED existente.** Plantão 22/09 18:53–23/09 07:00, intervalo 01:00–02:00. Os 667 minutos trabalhados e 60 de pausa pertencem a 22/09. Sem o dia fornecido, o núcleo divide a jornada em 367 e 300 minutos, em dias diferentes. (`app/ponto/tests/test_e6_oraculo_julga_impar.py:151-185`)
- **Custo e ciclo.** Zero consultas se o leitor receber o dia já julgado. Introduzir ORM dentro do núcleo puro criaria dependência nova da alimentação. (`app/ponto/calculador/nucleo.py:22-25,42`, `app/ponto/calculador/alimentacao.py:518-524`)

**6. `app/ponto/calculador/nucleo.py:241` — `tu[0].date()`**

- **Pergunta.** Qual dia recebe o grupo que o oráculo reconstruiu a partir de timestamps? Lê o atributo `.date()` do primeiro instante. (`app/ponto/calculador/nucleo.py:224-258`)
- **Autoridade.** Nenhuma resposta exata para a entrada dessa função quando ela recebe somente timestamps. `dia_das_batidas` responde mediante identidade, colaborador e cadastro, dados que precisam chegar pela alimentação. (`app/ponto/calculador/nucleo.py:42,109-110,241`, `app/ponto/turnos.py:3027-3054`)
- **Destino.** Diagnóstico E6 e caminho alternativo do DIFF. O E6 completo já tem retirada autorizada depois do comboio INTERVALO/TOLERANCIA. (`app/ponto/management/commands/e6_oraculo.py:153`, `app/ponto/management/commands/diff_calculador.py:361,448`, `app/docs/BACKLOG.md:2904-2905`)
- **RED.** Dois dias de cadastro noturno 23:50–07:50. E/S na madrugada D+1 00:02–07:50 e D+2 00:10–07:50. A resposta do juiz é D=468, D+1=460, D+2=0. O agrupamento pela primeira marca civil desloca as duas jornadas. (`app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`)
- **Custo e ciclo.** O caminho puro pode receber a resposta sem consulta própria. A migração ou retirada dos chamadores que usam entrada sem dia merece censo conjunto com APOSENTA-ORACULO. (`app/ponto/calculador/nucleo.py:109-159,224-258`, `app/docs/PROMPTS.md:3766`)

O teste de compatibilidade ainda exige que pares de dois elementos funcionem. A eliminação do fallback precisa considerar esse contrato. (`app/ponto/tests/test_e6_oraculo_julga_impar.py:185-192`)

### Fatia E — `ponto/janelas.py` (1)

**7. `app/ponto/janelas.py:96` — competência fechada**

- **Pergunta.** Quais competências precisam estar abertas para permitir a escrita? Lê `localtime(timestamp).date()` e consulta também `data_turno` quando diferente. (`app/ponto/janelas.py:87-104`)
- **Autoridade.** `dia_do_turno_da_batida` já chega pelo flip e o dia declarado da pergunta chega pela materialização. Nenhuma função de dia responde sozinha à guarda das duas competências. (`app/ponto/services/flip_batida.py:38-45`, `app/chamados/services/materializacao.py:925-931`)
- **Destino.** Bloqueio de escrita, materialização de resposta, flip e tela de recusa. Também é chamada pela lavra da foto de folgas. (`app/ponto/registro_batida.py:205-210`, `app/chamados/services/materializacao.py:928-930`, `app/escala/management/commands/lavrar_foto_folgas.py:95`)
- **Caso discriminante já selado.** Corte 21, turno do dia 20, saída às 02:00 do dia 21. O escritor deve recusar quando qualquer uma das duas competências estiver fechada. Existe teste explícito para os dois meses. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`)
- **Custo e ciclo.** Atualmente, até duas consultas de fechamento, mais eventual leitura do corte da empresa. O módulo declara finalidade de baixo acoplamento. Inserir nele a carga histórica do juiz sem necessidade seria uma regressão de custo e dependência. (`app/ponto/janelas.py:1-7,48-64,94-104`)

**Decisão da fatia:** substituir a consulta dupla por somente `data_turno` viola um teste existente. Não há prova de que o sítio inteiro seja apenas baixa de registro. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`)

### Fatia F — `ponto/propositor.py` (1)

**8. `app/ponto/propositor.py:364` — completude posicional**

- **Pergunta.** Quais marcas alimentam o teste da completude deste dia? Carrega D−1/D/D+1 e conserva pela data civil localizada. (`app/ponto/propositor.py:341-368`)
- **Autoridade.** `dia_das_batidas`, para recortar as marcas pela jornada atribuída. `primeiro_furo_posicional` continua responsável pela completude. (`app/ponto/turnos.py:3027-3054`, `app/ponto/propositor.py:277-338`)
- **Destino.** Cobrança. O reconciliador usa o booleano para vetar uma representação de turno aberto quando todos os dias correspondentes estão completos. (`app/chamados/reconciliador.py:84-117`)
- **RED proposto.** Cadastro D−1 18:00–D 02:00, cadastro D 09:00–13:00. Batidas nas quatro pontas. A saída 02:00 pertence a D−1. Para D, a posição recebe 09:00 e 13:00 e declara completo. O filtro civil recebe três marcas e o teste posicional de jornada curta recusa a completude. A execução do caso integral com o juiz real está [nao verificado]. (`app/ponto/propositor.py:307-309,357-368`, `app/ponto/turnos.py:3105-3114`)
- **Custo e ciclo.** A consulta atual de marcas é uma seleção ORM da vizinhança. O juiz exige carga histórica, que deve ocorrer uma vez por julgamento. Import local de `ponto.turnos` mantém a dependência no coletor. Ciclo efetivo [nao verificado]. (`app/ponto/propositor.py:346-364`, `app/ponto/turnos.py:3140-3235`)

### Fatia G — `ponto/services/cartorio.py` (1)

**9. `app/ponto/services/cartorio.py:1428` — início de adesão**

- **Pergunta.** Desde qual dia o colaborador está em operação? Lê a data civil da primeira batida viva da vida. (`app/ponto/services/cartorio.py:1419-1434`)
- **Autoridade.** `dia_do_turno_da_batida(c, _p)` responde o dia atribuído àquela mesma primeira marca. (`app/ponto/turnos.py:3070-3096`)
- **Destino.** Cobrança e lavratura da célula. O valor entra como `em_operacao_desde` no supra-juiz, que decide `pre_adocao`. (`app/ponto/services/cartorio.py:1735`, `app/ponto/supra_juiz.py:314,385,505`)
- **RED.** Primeiro plantão cadastrado em D 23:50–D+1 07:50, primeiras marcas da vida E00:02/S07:50 em D+1. O juiz atribui D. A adesão civil deixa D anterior à adoção e pode impedir a cobrança de seus marcos faltantes. (`app/ponto/turnos.py:255-331`, `app/ponto/supra_juiz.py:314,385`)
- **Custo e ciclo.** Hoje uma consulta `.first()`. O juiz acrescenta a carga histórica. A rodada deve compartilhar essa resposta quando já tiver a geometria disponível. O cartório já depende das autoridades de `turnos` em import local. (`app/ponto/services/cartorio.py:1426-1428,1458-1459`, `app/ponto/turnos.py:3140-3235`)

### Fatia H — `ponto/services/credito_parcial.py` (1)

**10. `app/ponto/services/credito_parcial.py:77` — dia do período para crédito**

- **Pergunta.** A qual dia pertence o atraso deste período? Usa `localtime(p.entrada).date()`. (`app/ponto/services/credito_parcial.py:73-88`)
- **Autoridade.** `resultado.dia_da_jornada[id(p)]`, já disponível no único chamador produtivo encontrado de `atraso_por_dia`. O período isolado recebido pela função não transporta o mapa. (`app/ponto/services/fechamento.py:1261-1268,1478`)
- **Destino.** Dinheiro direto. O crédito usado reduz `FechamentoMensal.horas_atraso` e os mapas chegam à lavratura do DiaPago. (`app/ponto/services/fechamento.py:1265-1268,1465-1466`, `app/ponto/services/dia_pago.py:293-298`)
- **RED.** Cadastro D noturno, segmento que retorna do intervalo em D+1 pertencente a D, 30 minutos de atraso apurados nesse período e crédito sem ponta de 30 minutos em D. Pela regra do próprio dia, sobram zero minutos de atraso. A chave civil D+1 impede o abatimento. (`app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:86-89`, `app/ponto/services/credito_parcial.py:35-51,80-102`)
- **Custo e ciclo.** Zero consultas adicionais mediante passagem do mapa já apurado. Evitar dependência de `credito_parcial` para `fechamento`, que já o importa. (`app/ponto/services/fechamento.py:1261-1265`)

### Fatia I — `ponto/services/dia_pago.py` (1)

**11. `app/ponto/services/dia_pago.py:132` — fallback do dia do período**

- **Pergunta.** A qual dia vai o período quando o mapa inexiste ou não contém sua identidade? Lê data civil localizada da entrada. (`app/ponto/services/dia_pago.py:109-132`)
- **Autoridade.** Mapa `dia_da_jornada`, quando disponível. Para o período isolado sem mapa, nenhuma função existente recebe informação suficiente para determinar sua jornada com segurança. (`app/ponto/services/dia_pago.py:127-132`, `app/ponto/turnos.py:3070-3096`)
- **Destino.** Dinheiro por dia, dobra de feriado, calendário e testemunha da exportação. Também é lido pela alimentação do calculador. (`app/ponto/services/dia_pago.py:139-155,198,250,262,276`, `app/folha/porta_export.py:108,346`, `app/ponto/calculador/alimentacao.py:379-404`)
- **Caso discriminante escrito.** O teste de `_dia_de` fornece entrada 29/09 19:13 e mapa indicando 28/09. Com mapa exige 28/09, sem mapa exige 29/09. O fallback também é exigido quando a identidade do período falta no mapa. (`app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:53-76`)
- **Achado.** A docstring atribui a ausência de mapa ao `retratar_exportada`. O corpo atual dessa porta lê grade e linhas existentes sem chamar `_dia_de` no caminho examinado. O alcance produtivo atual do fallback continua [nao verificado]. (`app/ponto/services/dia_pago.py:123-125,440-511`)
- **Custo e ciclo.** Zero consultas pelo mapa. A recuperação mediante histórico exigiria identidade e colaborador no chamador. DiaPago já importa localmente fechamento e motor em outros caminhos, portanto não convém criar dependência de módulo adicional. (`app/ponto/services/dia_pago.py:147,127-132,478-484`)

### Fatia J — `ponto/services/fechamento.py` (5)

**12. `app/ponto/services/fechamento.py:253` — seleção da fatia**

- **Pergunta.** Quais batidas entram na fatia de vigência e em sua borda? Usa `_data_local(b.timestamp)`. (`app/ponto/services/fechamento.py:253,384-396`)
- **Autoridade.** `dia_das_batidas` determina o dia da jornada. A geometria física de carga já utiliza `data_local`. O sítio mistura a chave da fatia com a carga necessária para o pareamento. (`app/ponto/services/fechamento.py:253-264,384-415`)
- **Destino.** Dinheiro do mensal e testemunha do espelho. (`app/ponto/services/fechamento.py:991,410-438`, `app/ponto/services/espelho.py:1224`)
- **RED.** Vínculo A em D, vínculo B em D+1; plantão de A com duas marcas em D+1 00:02–07:50 reclamadas por D. Os minutos são da jornada de A. A chave civil aponta para B. Os testes existentes exigem simultaneamente conservar os limites físicos do pad e a localização UTC−3. (`app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:291-329`)
- **Custo e ciclo.** Aproveitar a geometria existente e julgar uma vez por lote. A chamada já usa autoridades de `turnos`, `juiz_batida` e motor. (`app/ponto/services/fechamento.py:225-227,398-415`)

**13. `app/ponto/services/fechamento.py:1031` — descoberta de dia órfão**

- **Pergunta.** Em quais dias há batida que nenhuma fatia visitou? Lê `localtime(...).date()`. (`app/ponto/services/fechamento.py:1030-1034`)
- **Autoridade.** Mapa diário por PK comparado com `_dias_cobertos`. (`app/ponto/turnos.py:3027-3054`, `app/ponto/services/fechamento.py:998,1034`)
- **Destino.** Dinheiro. Determina se haverá a passada adicional para trabalho em dia sem cobertura de vínculo. (`app/ponto/services/fechamento.py:1035-1081`)
- **RED.** Último dia do vínculo D, E19:00/S07:00 em D+1. Jornada D já coberta, D+1 sem vínculo. A saída civil pode introduzir uma falsa candidatura a dia ór

[truncado em 20000 de 31477 caracteres]

## 19/12 06:49 · sessao eac493d68975 · - · - · origem=Ronald (tmux)

**Bloqueio financeiro real, por leitura estática.** As fatias recebem batidas de D±1, e a consulta conjunta na virada exige quatro marcações. O contraexemplo de duas passa diretamente ao pareador sem segmento. O fechamento materializado alimenta o mapa financeiro e os períodos calculados. `app/ponto/services/fechamento.py:310-335,349-359,395-413`, `app/ponto/motor_calculo_v2.py:515-554,970-985,2599-2606,2713-2744`.

**A guarda exige informação do vínculo.** Dois vínculos consecutivos com template e DNA idênticos são indistinguíveis, pelo insumo atual, de um vínculo contínuo. `app/escala/utils.py:85-106`. O juiz existente `vinculo_do_dia` resolve também dias sem célula pela vigência e precedência. `app/escala/alimentacao.py:240-298`.

Para reduzir preservando o pareamento puro, é necessário enriquecer a alimentação com os donos dos dias, conservando a geometria original. O custo inclui a cobertura das bordas e do motor partido, que recompõe o dicionário de DNA e descartaria seus metadados. Seu mapa de papéis só é fornecido quando há células e pode estar vazio. `app/ponto/motor_calculo_v2.py:518-550`, `app/ponto/turnos.py:1613-1616,1642-1647,1902`.

Uma carga centralizada dos donos na porta de `parear_turnos`, delegando uma única vez ao corpo puro, evita a dependência de cada chamador, porém aumenta queries e altera o contrato público de pureza. `app/ponto/turnos.py:1214-1217`, `app/escala/alimentacao.py:107-163,240-298`. Viabilidade de desempenho e REDs [nao verificado].

A sonda deve usar `autoridade_do_periodo`, observar os fechos declarados pela função real `turnos_via_autoridade`, cruzá-los com os períodos efetivamente calculados e com o histórico correspondente. `app/ponto/services/espelho.py:1029,1222-1229`, `app/ponto/motor_calculo_v2.py:578-579,3011,3045-3051`. A ocorrência em TXT exige conferir o registro vigente e sua matrícula internamente, publicando apenas IDs e contagens. `app/folha/export.py:668-704,1120-1125`. Impacto real [nao verificado].

## 19/12 06:49 · sessao b8a538b70a55 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI — REDUZIR ESCOPO | contestável**, sujeito à medida real e à preservação dos casos de origem. A regressão criada pela obra bloqueia independentemente da incidência. A ampliação da cura na virada depende do critério de impacto. `CLAUDE.md:162-179,212-220,233-238`, `app/docs/CORTES.md:717,728,730-733`.

**Brief de testes para a redução** [nao verificado]

- R4, templates diferentes e três vínculos sem reivindicação concorrente passam a exigir aberto em D, órfã em D+1, C9 separado 780/732 e cada PK uma vez. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-402,469-476`.
- Duas órfãs passam a exigir três turnos, preservando ambas as saídas e o C9 da primeira. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:438-450`.
- R5, limites 1.560/1.561, fechos anteriores, dissenso e reivindicação concorrente conservam seus gabaritos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-436,452-467,478-556`.
- RED financeiro reproduz os casos de 1.050 e 870 minutos pela porta real do espelho/apuração por fatia, exigindo ausência do período indevidamente fechado. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-413,487-495`, `app/ponto/services/espelho.py:1222-1229`.
- RED da tentativa consulta S sem PK antes de gravar e consulta a mesma S gravada depois, ambas em D+1. Controle dentro do segmento exige D em ambas as consultas, preservando também virada comum dentro do teto. `app/ponto/turnos.py:3182-3225`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:74-80`.
- As duas APIs consomem o dia antes de tipar e escrever. `app/api/views.py:591-607,660`, `app/api/views_core.py:574-590,648`. Preservar os controles de retipagem existentes. `app/api/tests/test_dia_batida_c1.py:42-48,103-109`.

**Atenção aos casos de origem.** A fixture cria artificialmente uma troca em D+1 para col129 e misto. O controle dos onze mais três pares exige fecho em todas as jornadas. Só se pode retirar essa virada artificial do col129 se a sonda comprovar que a origem real permanece curada. A fixture mista pode conservar a troca diurno/noturno anterior a D para continuar verificando C9 misto, com teste separado da virada recusada. `app/ponto/tests/test_teto_vira_aviso.py:500-520,544-586,794-852`, `app/docs/CORTES.md:731-733`. Incidência real [nao verificado].

Mutantes específicos devem retirar separadamente a guarda da porta sem segmento, retirar a guarda histórica, conferir apenas o dia do fecho, equiparar templates em vez de vínculos e desligar todos os fechos de um colaborador que teve virada. Os respectivos controles são B1, R4/B2, adversarial de 1.050 minutos, R4 de template idêntico e R5. Execução [nao verificado]. `app/ponto/turnos.py:1557-1562`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393,487-505`.

Retirar `_compor_fechos_adiados`, `fechos_adiados`, `Counter` e os dois registros da composição. `_pks_do_turno` tem outros consumidores e permanece. `app/ponto/turnos.py:38,47-51,1942-1990,2072-2073,2286,2308,3374`, `app/core/tests/test_medida_turno_do_par.py:157-159`.

A alimentação financeira precisa carregar identidade dos segmentos. O mapa de marcos sozinho não distingue vínculos de horário idêntico. O fornecedor atual devolve quatro horários por dia apenas quando há DNA com marcos. `app/escala/utils.py:85-109`. A autoridade do vínculo é `app/escala/alimentacao.py:240-298`. Qualquer enriquecimento precisa contemplar folga, dias sem célula e sequência A→B→A. Consultar diretamente o banco em `turnos_de_batidas` violaria seu contrato de pureza. `app/ponto/turnos.py:1583-1601`.

Perguntas de lei: **0**. A lacuna é de impacto e certificação. `CLAUDE.md:193-203`. Nenhum arquivo foi alterado.

## 19/12 06:46 · sessao 6ddf1183bc01 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: decidir como a foto mensal registra o afastamento integral | onde: app/folha/export.py:1221-1247

## Bloqueio D4

**A foto mensal perde a informação necessária para distinguir afastamento integral de ausência de escala.**

O contrato D4 determina a interrupção da construção nessa condição.

### Prova por inspeção do código

Aplicando D2 e D3, dois casos sintéticos produzem os seguintes valores:

| Campo | INSS integral sem batidas | Sem escala |
|---|---:|---:|
| Minutos previstos | 0 | 0 |
| Minutos realizados | 0 | 0 |
| Minutos abonados | 0 | 0 |
| Dias previstos | 0 | 0 |
| Horas trabalhadas | 0 | 0 |
| Motivo exigido por D4 | `afastado` | `sem_escala` |

Fundamento dos valores projetados: `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/dia_pago.py:399-437`, `app/ponto/models.py:437-451`.

Conferi também os outros campos disponíveis:

- `causa_espelho` pode devolver exatamente `sem_escala` nos dois casos. Seu classificador considera como previstos apenas os dias `trabalho`, na ausência de cobertura parcial. `app/folha/causas.py:39-74`.
- `motivos_espelho` pode ser uma lista vazia nos dois casos, pois registra motivos de retenção. `app/folha/export.py:1473-1490`.
- `previsto_em` registra o frescor da foto. `app/ponto/models.py:458-459`.
- `afastado_hoje` consulta afastamentos por colaborador e data. `app/ponto/turnos.py:2857-2864`.
- A simulação chama `prontidao(f)` diretamente, sem alimentação adicional. `app/folha/management/commands/simular_folha.py:87`.

Portanto, a foto precisa carregar uma informação adicional sobre a causa do previsto zero. A representação dessa informação fica pendente de decisão.

## Entrega interrompida

| Decisão | Situação |
|---|---|
| D1 | Transporte do efeito pendente. `app/escala/utils.py:1304-1345` |
| D2 | Derivação pendente. `app/ponto/services/dia_pago.py:399-437` |
| D3 | Unificação do previsto pendente. `app/ponto/services/fechamento.py:1319-1359` |
| D4 | **Bloqueia a obra.** `app/folha/export.py:1221-1247` |
| D5 | Versionamento pendente. `app/ponto/services/cartorio.py:284-303` |
| D6 | A falta literal já fica fora do universo do derivador. O saldo do cartão depende do previsto gravado. `app/ponto/services/dia_pago.py:422-423`, `app/relatorios/cartao_pela_celula.py:110-114` |

Nenhum arquivo editado nesta sessão. Nenhum juiz criado. Nenhum comando Django ou de aplicação executado.

**REDs, mutantes, idempotência, identidade do TXT exportado e impacto nas competências abertas:** [nao verificado]. A construção foi interrompida conforme D4, antes da implementação da bateria.

## 19/12 06:46 · sessao fcb735e8dc3d · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: achado | proximo: rodar a mesma sonda nas duas arvores da sombra | onde: app/ponto/services/fechamento.py:648

## 1. Critérios da medida

- **Folha:** os 26 campos numéricos do fechamento real, inclusive os campos de grade que podem responder `None`. A apuração observa o resultado do processador chamado pelo próprio fechamento. `app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/ponto/services/fechamento.py:991-998,1360-1379,2171-2175`.
- **Universo:** colaboradores com batidas apuráveis na competência ou na vizinhança oficial do pareador. O universo da folha pode excluir parte deles, mesmo quando são fornecidos IDs explícitos. Essa exclusão será contabilizada. `app/ponto/turnos.py:1905-1920,3104-3137`, `app/ponto/services/fechamento.py:551-568,749-753`.
- **Multiplicidade:** a conferência usa o histórico integral. Isso permite detectar perdas de PK sem produzir falsos positivos nas bordas das competências. `app/ponto/turnos.py:1921-1937,3295-3344`.
- **Protegidas:** serão medidos tanto o devido virtual quanto o mensal gravado e a leitura oficial da guardada. `calcular_devido=True` permite calcular virtualmente uma competência guardada. `app/ponto/services/fechamento.py:671-672,792-810`.
- **Dissenso:** a candidata possui certificados dos dois donos das peças. O instrumento observa os votos efetivamente produzidos pela composição, inclusive os unilaterais. A existência desse mecanismo na base é [nao verificado]. `app/ponto/turnos.py:1942-1990`.
- **Relógio:** adotei o instante `2026-12-19T02:00:00-03:00`, conforme o molde fornecido. As duas execuções devem usar a mesma sombra congelada. [nao verificado]

## 2. Sonda única

Os imports e assinaturas internos estão referenciados nos comentários. A conferência foi feita na cópia disponibilizada. A identidade Git da cópia e a compatibilidade executável na MAIN estão [nao verificado], pois a cópia não contém os metadados Git.

```python
# sonda.py
import datetime as dt
import hashlib
import json
import logging
import sys
import traceback
from collections import Counter, defaultdict
from decimal import Decimal
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

# app/colaboradores/models.py:40,283,321
from colaboradores.models import Colaborador, Empresa

# app/ponto/management/commands/aplicar_09_corte_b.py:71-78
from ponto.management.commands.aplicar_09_corte_b import CAMPOS

# app/ponto/models.py:403-475
from ponto.models import FechamentoMensal

# app/ponto/turnos.py:189,691,1905,1921,3104
from ponto import turnos as juiz

# app/ponto/janelas.py:12,66
from ponto.janelas import (
    janela_fechamento,
    limites_das_batidas_da_apuracao,
)

# app/ponto/services/fechamento.py:167,505,648,1867,1932
from ponto.services import fechamento

# app/ponto/calculador/nucleo.py:367
from ponto.calculador.nucleo import periodos_do_resultado

# app/ponto/services/espelho.py:1029,1250-1255
from ponto.services.espelho import autoridade_do_periodo

# app/escala/utils.py:2484-2504
from escala.utils import grade_espelho_janela

# app/escala/services/leitor_celula.py:487
from escala.services.leitor_celula import grade_da_celula

# app/ponto/services/dia_pago.py:399-435
from ponto.services.dia_pago import por_dia_da_grade

# app/escala/alimentacao.py:54,107,240
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)

# app/ponto/supra_juiz.py:162-187
from ponto.supra_juiz import cadastro_do_dia

# app/ponto/management/commands/e6_oraculo.py:113-195
from ponto.management.commands.e6_oraculo import InsumosDoDono

# app/ponto/janela_he.py:72,107,150
from ponto import janela_he


ALVO = (9, 10, 11, 12)
ANO = 2026
AGORA = dt.datetime.fromisoformat("2026-12-19T02:00:00-03:00")
HOJE = AGORA.date()
UM = dt.timedelta(days=1)

# Rodada integral: (0, 1).
# Fatiamento: (0, N), (1, N), ..., (N-1, N).
FATIA = (0, 1)

SAIDA = sys.stdout
CONTAGEM = Counter()

# app/ponto/motor_calculo_v2.py:208-267
MINUTOS = (
    "minutos_trabalhados",
    "minutos_noturnos_relogio",
    "minutos_noturnos_legais",
    "minutos_extra",
    "minutos_extra_50",
    "minutos_extra_100",
    "minutos_extra_50_noturna",
    "minutos_extra_100_noturna",
    "minutos_extra_100_feriado",
    "minutos_atraso",
    "minutos_saida_antecipada",
    "minutos_fora_janela",
    "minutos_base_da_he",
    "minutos_intrajornada_indenizada",
    "intra_descontada",
)

GRADE = (
    "tipo_dia",
    "minutos_previstos",
    "minutos_realizados",
    "realizado_sem_turno",
    "realizado_turno_aberto",
    "realizado_turno_longo",
    "sem_ancora",
    "futuro",
)


def numero(v):
    if v is None:
        return None
    if isinstance(v, bool) or not isinstance(v, (int, float, Decimal)):
        raise TypeError("campo numerico inesperado")
    n = Decimal(str(v))
    if not n.is_finite():
        raise ValueError("numero nao finito")
    return str(n.normalize()) if n else "0"


def emitir(tipo, **dados):
    CONTAGEM[tipo] += 1
    print(json.dumps(
        {"tipo": tipo, **dados},
        sort_keys=True,
        allow_nan=False,
        ensure_ascii=True,
    ), file=SAIDA, flush=True)


def erro(chave, etapa, exc=None, **dados):
    quadro = None
    if exc is not None:
        pilha = traceback.extract_tb(exc.__traceback__)
        if pilha:
            q = pilha[-1]
            quadro = [q.filename, q.lineno]

    emitir(
        "erro",
        **chave,
        etapa=etapa,
        classe=type(exc).__name__ if exc else None,
        onde=quadro,
        **dados,
    )


def executar(chave, etapa, fn):
    """Savepoint de leitura; erros de um colab nao encerram a frota."""
    logs = []

    def observar_log(logger, registro):
        if registro.levelno >= logging.ERROR:
            logs.append([registro.pathname, registro.lineno])

    try:
        with transaction.atomic():
            with patch.object(logging.Logger, "handle", observar_log):
                resultado = fn()
    except Exception as exc:
        erro(chave, etapa, exc)
        resultado = None

    for arquivo, linha in logs:
        erro(
            chave, etapa,
            motivo="erro_interno_logado",
            local=[arquivo, linha],
        )
    return resultado


def dias(ini, fim):
    return [ini + i * UM for i in range((fim - ini).days + 1)]


def meia_noite(dia):
    return timezone.make_aware(dt.datetime.combine(dia, dt.time.min))


def pk(batida):
    return batida.pk if batida is not None else None


def ordenar(itens):
    return sorted(itens, key=lambda x: json.dumps(x, sort_keys=True))


def foto_turno(t):
    return {
        "dia": t.data_turno.isoformat(),
        "entrada": pk(t.entrada),
        "saida": pk(t.saida),
        "pks": [b.pk for b in t.batidas],
        "aberto": t.aberto,
        "cross_meianoite": t.cross_meianoite,
        "vao_min": (
            numero((t.saida.timestamp - t.entrada.timestamp)
                   .total_seconds() / 60)
            if t.entrada is not None and t.saida is not None
            else None
        ),
    }


def foto_c9(ts):
    # A base pode omitir situacao. x_1_diff.patch.
    return ordenar([
        {
            "dia": p["data_turno"].isoformat(),
            "entrada": pk(p["entrada"]),
            "saida": pk(p["saida"]),
            "vao_min": numero(p["vao_min"]),
            "teto_min": numero(p["teto_min"]),
            "situacao": p.get("situacao", "separado"),
        }
        for p in juiz.pares_separados_pelo_teto(ts)
    ])


def foto(ts):
    return {
        "turnos": ordenar([foto_turno(t) for t in ts]),
        "c9": foto_c9(ts),
    }


def historico_com_votos(colab):
    """
    Observa os votos locais do compositor real.
    app/ponto/turnos.py:1942-1990.
    Instrumentacao CPython em execucao: [nao verificado].
    """
    real = getattr(juiz, "_compor_fechos_adiados", None)

    if real is None:
        return juiz.turnos_do_colab(colab, None, None), None

    observados = []

    def observar(ts, adiados):
        pecas = [foto_turno(t) for t in ts]
        propostas = [
            {
                "dia": d.isoformat(),
                "entrada": pk(a.entrada),
                "saida": pk(o.saida),
                "minutos": numero(vao / 60),
            }
            for a, o, d, marcos, teto, vao in adiados
        ]
        votos = []

        def perfil(frame, evento, arg):
            if evento == "return" and frame.f_code is real.__code__:
                for chave, lados in frame.f_locals.get("votos", {}).items():
                    i, j, dia, bordas, teto, vao = chave
                    votos.append({
                        "dia": dia.isoformat(),
                        "aberto": pecas[i],
                        "orfa": pecas[j],
                        "teto_min": numero(teto / 60),
                        "vao_min": numero(vao / 60),
                        "bordas": [h.isoformat() for h in bordas],
                        "donos": sorted(lados),
                    })

        anterior = sys.getprofile()
        sys.setprofile(perfil)
        try:
            resposta = real(ts, adiados)
        finally:
            sys.setprofile(anterior)

        observados.append({
            "propostas": ordenar(propostas),
            "votos": ordenar(votos),
        })
        return resposta

    with patch.object(juiz, "_compor_fechos_adiados", observar):
        ts = juiz.turnos_do_colab(colab, None, None)

    return ts, observados


def conferir_historico(colab):
    # app/ponto/turnos.py:3104-3137,3295-3344
    marcas = dict(juiz.batidas_apuraveis(colab)
                  .values_list("pk", "timestamp"))

    ampla, votos = historico_com_votos(colab)
    segunda = juiz.turnos_do_colab(colab, None, None)

    esperado = Counter(marcas.keys())
    obtido = Counter(b.pk for t in ampla for b in t.batidas)

    faltantes = esperado - obtido
    excedentes = obtido - esperado

    problemas = [
        {
            "pk": k,
            "civil": timezone.localdate(marcas[k]).isoformat()
                     if k in marcas else None,
            "esperado": esperado[k],
            "obtido": obtido[k],
        }
        for k in sorted(faltantes.keys() | excedentes.keys())
    ]

    assinatura = sorted(
        (k, ts.isoformat()) for k, ts in marcas.items()
    )
    resumo = {
        "apuraveis": sum(esperado.values()),
        "ocorrencias": sum(obtido.values()),
        "faltantes": sum(faltantes.values()),
        "excedentes": sum(excedentes.values()),
        "pks_repetidas": sum(n > 1 for n in obtido.values()),
        "problemas": problemas,
        "idempotente": foto(ampla) == foto(segunda),
        "universo_sha256": hashlib.sha256(
            json.dumps(assinatura).encode()
        ).hexdigest(),
        "composicao": votos,
    }
    return marcas, ampla, resumo


def valores_mensais(linha):
    if linha is None:
        return None
    if isinstance(linha, dict):
        if set(linha) != set(CAMPOS):
            raise ValueError("campos do mensal divergentes")
        return {k: numero(linha[k]) for k in CAMPOS}
    return {k: numero(getattr(linha, k)) for k in CAMPOS}


def ler_motor(resultado):
    por_dia = defaultdict(list)

    # app/ponto/calculador/nucleo.py:367-405
    # app/ponto/motor_calculo_v2.py:289-313
    for p in periodos_do_resultado(resultado):
        dia = resultado.dia_da_jornada[id(p)]
        por_dia[dia].append({
            k: numero(getattr(p, k))
            for k in MINUTOS
        })

    cxr = set()
    l084 = set()

    # app/ponto/motor_calculo_v2.py:1798-1812,2239-2257
    for item in resultado.dias_cadastro_x_realidade:
        d = dt.date.fromisoformat(str(item["dia"])[:10])
        cxr.add(d)
        if (
            item.get("causa") == "l084_do_dia"
            or (
                "causa" not in item
                and "delta_entrada_min" in item
                and "delta_saida_min" in item
            )
        ):
            l084.add(d)

    return por_dia, cxr, l084


def apurar(colab, mes, ini, fim, oficial):
    resultados = []
    pisos = set()
    contexto_piso = []

    apurar_real = fechamento.apurar_por_fatia
    entrada_real = janela_he.entrada_efetiva
    saida_real = janela_he.saida_efetiva
    piso_real = janela_he.dentro_da_janela

    def observar(c, *args, **kwargs):
        resposta = apurar_real(c, *args, **kwargs)
        if c.pk != colab.pk:
            raise ValueError("apuracao fora do escopo")
        resultados.append(resposta.resultado)
        return resposta

    def observar_piso(minutos_antes, piso_min=10):
        resposta = piso_real(minutos_antes, piso_min)
        if resposta and minutos_antes > 0 and contexto_piso:
            d = contexto_piso[-1]
            if d is not None:
                pisos.add(d)
        return resposta

    def observar_entrada(
        entrada, hi, piso_min=10, teto_min=60,
        extra_min=0, dia=None,
    ):
        contexto_piso.append(dia)
        try:
            return entrada_real(
                entrada, hi, piso_min, teto_min, extra_min, dia
            )
        finally:
            contexto_piso.pop()

    def observar_saida(
        saida, marco_saida, piso_min=0, teto_min=60,
        extra_min=0, dia=None,
    ):
        contexto_piso.append(dia)
        try:
            return saida_real(
                saida, marco_saida, piso_min, teto_min, extra_min, dia
            )
        finally:
            contexto_piso.pop()

    kwargs = dict(
        empresa_id=colab.empresa_id,
        colaborador_ids=[colab.pk],
        somente_leitura=True,
        lavrar_dias_pagos=False,
        propagar_falha=True,
        agora=AGORA,
    )

    with (
        patch.object(fechamento, "apurar_por_fatia", observar),
        patch.object(janela_he, "dentro_da_janela", observar_piso),
        patch.object(janela_he, "entrada_efetiva", observar_entrada),
        patch.object(janela_he, "saida_efetiva", observar_saida),
    ):
        if oficial:
            linhas = fechamento.recalcular_fechamento_mes(
                mes, ANO, calcular_devido=True, **kwargs
            )
            if set(linhas) != {colab.pk}:
                raise ValueError("mensal ausente ou fora do universo")
            mensal = valores_mensais(linhas[colab.pk])
        else:
            mensal = None

        # Inclusive quem a folha exclui recebe leitura do motor.
        # app/ponto/services/espelho.py:1222-1255
        if not resultados:
            autoridade = autoridade_do_periodo(colab, ini, fim)
            resultados = [autoridade.resultado]

    por_dia = defaultdict(list)
    cxr = set()
    l084 = set()

    for resultado in resultados:
        md, c, l = ler_motor(resultado)
        for d, periodos in md.items():
            por_dia[d].extend(periodos)
        cxr.update(c)
        l084.update(l)

    return mensal, por_dia, cxr, l084, pisos


def proteger(colab, mes, guardada):
    # Leitura do que existe no gravado; ausencia permanece None.
    gravado = FechamentoMensal.objects.filter(
        colaborador_id=colab.pk, mes=mes, ano=ANO
    ).first()

    leitura = None
    if guardada:
        linhas = fechamento.recalcular_fechamento_mes(
            mes, ANO,
            empresa_id=colab.empresa_id,
            colaborador_ids=[colab.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=False,
            propagar_falha=True,
            agora=AGORA,
        )
        leitura = valores_mensais(linhas.get(colab.pk))

    return {
        "gravado": valores_mensais(gravado),
        "leitura_guardada": leitura,
    }


def ler_grades(colab, ini, fim):
    # app/ponto/janelas.py:12
    lo, hi = limites_das_batidas_da_apuracao(ini, fim)
    batidas = list(juiz.batidas_apuraveis(colab, lo, hi))

    viva = grade_espelho_janela(
        colab, batidas, ini, fim, hoje=HOJE, agora=AGORA
    )
    lavrada = grade_da_celula(colab, ini, fim)

    # A grade viva usa a ordem ref_fim - i.
    # app/escala/utils.py:1007-1025,2202-2232
    gv = {
        fim - i * UM: {k: linha.get(k) for k in GRADE}
        for i, linha in enumerate(viva["dias"])
    }
    gl = {
        dt.date.fromisoformat(str(linha["data"])[:10]):
            {k: linha.get(k) for k in GRADE}
        for linha in lavrada["dias"]
    }

    abono, previsto, realizado = por_dia_da_grade(lavrada)

    mapas = [
        {str(k)[:10]: numero(v) for k, v in mapa.items()}
        for mapa in (abono, previsto, realizado)
    ]
    return gv, gl, mapas


def normalizar_grade(linha):
    if linha is None:
        return None
    return {
        k: numero(v) if k.startswith("minutos_") else v
        for k, v in linha.items()
    }


def d2(t):
    return (
        t.entrada is not None
        and t.saida is not None
        and timezone.localdate(t.saida.timestamp)
            >= timezone.localdate(t.entrada.timestamp) + 2 * UM
    )


def diario(colab, ini, fim, hist, ap, grades):
    marcas, ampla, propriedades = hist
    mensal, motor, cxr, l084, pisos = ap
    gv, gl, mapas = grades

    # app/escala/alimentacao.py:54,107,240
    cel = celulas_do_periodo([colab.pk], ini, fim)
    esc = escalas_do_periodo_por_colab(
        [colab.pk], ini, fim,
        mais=[c.escala_geradora_id for c in cel.values()],
    ).get(colab.pk, ())

    cadastro = cadastro_do_dia(colab, esc, cel)
    donos = InsumosDoDono(
        colab, ini, fim, HOJE,
        agora=AGORA, cadastro=cadastro, cxr=cxr,
    )

    turnos_dia = defaultdict(list)
    for t in ampla:
        turnos_dia[t.data_turno].append(t)

    c9_dia = defaultdict(list)
    for p in juiz.pares_separados_pelo_teto(ampla):
        c9_dia[p["data_turno"]].append(p)

    civis = defaultdict(list)
    for k, ts in marcas.items():
        civis[timezone.localdate(ts)].append(k)

    emp = colab.empresa
    saida = {}

    for d in dias(ini, fim):
        ts = turnos_dia[d]
        k = d.isoformat()
        estreita = juiz.turnos_do_colab(colab, d, d)

        eq = foto(estreita) == foto(ts)

        realizado = juiz.realizado_dos_turnos(ts, d, livre=True)

        vinculo = vinculo_do_dia(
            colab.pk, d, esc, celulas=cel
        )
        # app/escala/models.py:1357-1386
        extra = (
            vinculo.extra_declarada_do_dia(d, celulas=cel)
            if vinculo is not None else None
        )

        avisos = c9_dia[d]
        tem_d2_c9 = any(
            timezone.localdate(p["saida"].timestamp)
            >= timezone.localdate(p["entrada"].timestamp) + 2 * UM
            for p in avisos
        )

        tem_fato = bool(ts or civis[d] or avisos)

        recortes = {
            "janela_desligada": not emp.janela_he_ativa,
            "janela_sem_vigencia": (
                emp.janela_he_desde is None
                or d < emp.janela_he_desde
            ),
            "sem_vinculo": vinculo is None,
            "saida_desligada": not emp.janela_he_saida_ativa,
            "piso_configurado": bool(emp.janela_he_piso_min),
            "piso_aplicado": d in pisos,
            "extra_declarada": bool(extra and any(extra)),
            "l084": d in l084,
            "saida_d2": any(d2(t) for t in ts) or tem_d2_c9,
            "col879_16_10": (
                colab.pk == 879
                and d == dt.date(2026, 10, 16)
            ),
            "col879_contexto": (
                colab.pk == 879
                and dt.date(2026, 10, 16)
                <= d <= dt.date(2026, 10, 18)
            ),
        }

        saida[k] = {
            "dia_turno": k,
            "pks_civis": sorted(civis[d]),
            "tem_fato": tem_fato,
            "turnos": foto(ts)["turnos"],
            "minutos_pareador_livre": numero(realizado.minutos),
            "motor_periodos": ordenar(motor.get(d, [])),
            "grade_viva": normalizar_grade(gv.get(d)),
            "grade_lavrada": normalizar_grade(gl.get(d)),

[truncado em 20000 de 49695 caracteres]

## 19/12 06:46 · sessao dea77e30807a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: corrigir a HE quando o deficit migra para parcela creditada e tornar a reapuracao idempotente | onde: app/ponto/motor_calculo_v2.py:3074-3075

## BLOQUEIOS

### 1. A cura da HE falha quando o déficit migra entre parcelas

**MUDOU.** O contraexemplo original de x_4 está curado. Entretanto, a f12 pode produzir excesso de HE quando o déficit da jornada é atribuído à parcela creditada. `app/ponto/motor_calculo_v2.py:3074-3075`, `app/ponto/juiz_batida.py:1061-1085`.

Contraexemplo sintético, pela mesma testemunha de pareamento admitida no teste da f12. [nao verificado]

- Cadastro 07h–16h, pausa fixa 12h–13h, previsto líquido 480 minutos.
- Batidas 07h E, 16h S, 16h15 E, 16h25 E.
- Janela desligada, jornada aberta, primeiro par pago e segundo creditado.

A borda posicional reconhece 15 minutos de pausa e 10 minutos de crédito. O déficit de 45 minutos pousa na segunda parcela, conforme L-131. `app/ponto/turnos.py:621-686`, `app/ponto/juiz_batida.py:1061-1085`, `app/docs/LEIS.md:154`.

| Minutos | Main | F12 |
|---|---:|---:|
| Base do par pago | 540 | 540 |
| Déficit do par pago | 60 | 0 |
| Déficit no portador | 0 | 45 |
| HE50 paga | 0 | **60** |

Pela conta do dia, mesmo incluindo os dez minutos creditados, o excedente máximo seria `550 − (480 + 45) = 25`. A f12 paga **35 minutos acima desse máximo** porque `_limite_com_suprimido` recebe somente `[periodo]`. `app/ponto/motor_calculo_v2.py:2054-2092,2151-2167,3064-3078`.

Em feriado com dobra, geometria 12x36 e ciclo 6x1 que trabalha no feriado, a mesma composição produz:

- Main = 540 − 60 = 480 minutos de HE100.
- F12 = 540 minutos de HE100.
- Teto pela regra da dobra do dia = 550 − 45 = 505 minutos.

Novamente, **35 minutos pagos a maior**. A regra da dobra exige retirar o suprimido do dia inteiro. `app/ponto/motor_calculo_v2.py:781-817,2122-2125,4107-4108`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:1-11`.

O oráculo reproduz a HE do motor e a lavra soma seus campos. Assim, a divergência pode passar silenciosamente pelos dois leitores. `app/ponto/calculador/alimentacao.py:729-741`, `app/ponto/services/dia_pago.py:202-211`.

Execução dos contraexemplos e incidência na produção [nao verificado].

### 2. A segunda chamada duplica contadores

A reapuração executa novamente `_jornada_do_dia` e incrementa `_dias_sem_previsto` quando o previsto é zero. Quando a autoridade responde `None`, também repete o incremento de `_dias_sem_juiz`. `app/ponto/motor_calculo_v2.py:1453-1468,2147-2149,3075`.

Exemplo de entrada admitida pelo contrato: jornada D, cadastro 19h–07h, parcela paga 00h–06h de D+1, entrada aberta às 08h, com previsto zero em D+1. O juiz pode atribuir os períodos a D, enquanto a HE consulta a data civil da entrada efetiva. A primeira valoração conta uma ocorrência e a recomposição conta outra. `app/ponto/motor_calculo_v2.py:995-1007,1420-1426,2822-2884,3075`.

É regressão diagnóstica da f12. Existe selo antigo exigindo contagem exata de dia sem previsto. `app/ponto/tests/test_e3_completa_o_marco_manda.py:144-154`.

Efeito monetário desse contador e incidência na frota [nao verificado].

## 0. O bloqueio original de x_4

**CURADO no caso original.** A f12 reapura a HE depois de escrever o novo trabalhado, a base e o noturno. `app/ponto/motor_calculo_v2.py:3068-3075`.

| Caso | Gabarito da f12 | Teste | [nao verificado]
|---|---|---|
| Excedente da parcela | 600 − 60 − 480 = 60 | `test_intervalo_he_parcela_f12.py:64` |
| Tolerância | 545 − 60 − 480 = 5 → 0 | `test_intervalo_he_parcela_f12.py:68` |
| Limite HE100 | 660 − 60 − 480 = 120 HE50 | `test_intervalo_he_parcela_f12.py:72` |
| Split HE50 antigo | 540 − 60 − 480 = 0 | `test_intervalo_he_parcela_f12.py:76` |
| Split HE100 antigo | HE100 passa de 60 a zero | `test_intervalo_he_parcela_f12.py:82` |

O anexo x_10 informa 57 testes verdes no controle, cinco falhas no RED e mutantes M1/M2/M3/M4 mortos por 5/3/2/2 falhas, respectivamente. Reprodução independente dos placares [nao verificado]. [nao verificado]

## 1. Equivalência da fórmula nos quatro motores

| Motor | Conferência contra o delta x_3 |
|---|---|
| 12x36 | Mesma fórmula, mesma duração líquida, entrada efetiva e dia resolvido. `app/ponto/motor_calculo_v2.py:2094-2168,3296-3312` |
| Plantão | Reutiliza o 12x36, preservando a ausência de tolerância específica dessa classe. `app/ponto/motor_calculo_v2.py:2157,3943-3948` |
| Comercial | Conserva sua fórmula por par e sua reapuração mensal por dia. `app/ponto/motor_calculo_v2.py:3669-3700,3733-3827` |
| Partido | Conserva o cálculo diário e a régua semanal, quando aplicável. `app/ponto/motor_calculo_v2.py:3551-3609` |

A chamada nova recebe `base, e, _d_a`, provenientes da parcela recomposta e do mesmo agrupamento mensal. É a mudança financeira pretendida pela f12. `app/ponto/motor_calculo_v2.py:3000-3002,3064-3075`.

## 2. Efeitos da segunda chamada

| Campo | Resultado |
|---|---|
| HE50, HE100 e HE100 feriado | Zerados antes da reapuração. `app/ponto/motor_calculo_v2.py:2096-2100` |
| Splits noturnos e flag HE100 | Zerados, inclusive quando o novo excedente desaparece. `app/ponto/motor_calculo_v2.py:2100-2102` |
| Dobra | Recalculada sobre a base atual. Persiste o bloqueio 1 quando o déficit migra. `app/ponto/motor_calculo_v2.py:2030-2052` |
| Base da HE | Atualizada antes da reapuração, pela porta existente. `app/ponto/motor_calculo_v2.py:3071-3075` |
| Alertas de feriado | Prefixo da data removido da lista do próprio período. Os escritores localizados desse prefixo são financeiros. Nenhuma colisão demonstrada. `app/ponto/motor_calculo_v2.py:2104-2139,3535-3547,3679-3686,3766-3785` |
| Contadores | Duplicação demonstrada no bloqueio 2. `app/ponto/motor_calculo_v2.py:2147-2149` |

## 3. Casos de fronteira

| Caso | Resultado da leitura |
|---|---|
| Feriado | Reapuração correta para parcela isolada. Contraexemplo de composição no bloqueio 1. `app/ponto/motor_calculo_v2.py:2122-2129` |
| Folga trabalhada | Períodos encaminhados a `periodos_ft`, fora da reapuração R1 examinada. `app/ponto/motor_calculo_v2.py:2942-2990` |
| L-084 | Conservação da referência. A segunda chamada fica inacessível nessa classe. `app/ponto/juiz_batida.py:900-914`, `app/ponto/motor_calculo_v2.py:3063` |
| Dois pares pagos | A composição exige correspondência integral das testemunhas e dos vãos reconhecidos. `app/ponto/juiz_batida.py:1001-1033` |
| Cauda de madrugada | O escritor recebe a base recortada ao marco, com a cauda no trabalhado e no noturno. `app/ponto/motor_calculo_v2.py:1981-2008,3070-3075` |
| Crédito novo e portador aberto | A segunda chamada exclui a parcela creditada. Os controles exigem HE zero nesse portador. `app/ponto/tests/test_intervalo_he_parcela_f12.py:97-127` |
| Plantão | Controle exige 1.440 trabalhados, 120 HE50 e 840 HE100. `app/ponto/tests/test_intervalo_he_parcela_f12.py:129-137` |

## 4. Tolerância e limite com duas parcelas

No 12x36, ambos continuam aplicados **por par**. Comercial e Partido aplicam a tolerância e o limite consolidado na apuração diária. `app/ponto/motor_calculo_v2.py:2151-2167,3574-3589,3813-3827`.

Exemplo histórico: dois pares de 245 minutos, previsto diário 480. O 12x36 entrega zero HE nos dois pares. Pela soma, seriam dez minutos de excesso, ainda tolerados. Com 246 minutos em cada par, seriam 12 minutos de HE diária, porém a main e a f12 entregam zero. Essa diferença já está registrada como `HE-12X36-DOIS-PARES`. `app/docs/BACKLOG.md:2439`, `app/ponto/motor_calculo_v2.py:2151-2167`.

Na composição aberta, a f12 pode aumentar a HE contra a main pela transferência do déficit, conforme bloqueio 1. `app/ponto/juiz_batida.py:1083`, `app/ponto/motor_calculo_v2.py:3075`.

## 5. HE ou noturno adicional sem decisão

**Existe aumento de HE contra a main**, inclusive com a janela desligada, pelo contraexemplo do bloqueio 1. A perda do déficit no limite do par pago explica os 60 minutos novos. `app/ponto/motor_calculo_v2.py:2151-2167,3075`.

A f12 também reapura o subconjunto noturno dessa HE. O adicional noturno integral já era recomposto na f11. `app/ponto/motor_calculo_v2.py:1147-1165,3073-3075`.

A liberação de minutos efetivamente excluídos pela janela L-097 em decorrência exclusiva da f12 está [nao verificado].

## 6. Qualidade dos testes [nao verificado]

Os cinco gabaritos RED derivam de contas independentes com previsto de 480 minutos, pausa de 60, tolerância de dez e divisão após 120 minutos. As asserções incluem os seis campos de HE e a flag HE100. `app/ponto/tests/test_intervalo_he_parcela_f12.py:31-86`.

A deficiência da bateria está nos insumos comuns: feriados vazios, janela desligada e nominal descontado do previsto igual a zero. O controle misto usa pausa integral, com déficit zero. Portanto, deixa escapar os dois bloqueios acima. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:63`, `app/ponto/tests/test_intervalo_he_parcela_f12.py:35,111-127`.

O delta x_3 acrescenta o arquivo de testes da f12. As mudanças de asserções antigas pertencem ao delta acumulado x_2, incluindo: [nao verificado]

- Espelho, 11 h; adicional noturno, 9,14 h; fatias, 17,14 h. As contas incorporam a pausa declarada. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`, `app/chamados/tests/test_o317_b1_lavra_unica.py:673`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-98`.
- Pausa de 59 minutos passa a indenizar um minuto, conforme complemento da L-031. `app/ponto/tests/test_intra_tolerancia.py:19`, `app/docs/LEIS.md:80`.

## 7. Quatro invariantes

A íntegra de x_7 e x_8 está [nao verificado]. Conferência pelas invariantes registradas em `app/docs/PROMPTS.md:3700-3703`.

| Invariante | Veredito sobre a f12 |
|---|---|
| Juiz único | Cumpre. O novo método é escritor financeiro e consome a decisão existente. `app/ponto/motor_calculo_v2.py:3064-3075` |
| Sem default ou data civil substituindo o juiz | Repete a consulta histórica pela entrada efetiva e agrava os contadores. Bloqueio 2. `app/ponto/motor_calculo_v2.py:1420,2147-2149` |
| L-031, L-032 e tolerância da HE | Cura o exemplo original, mas falha no limite quando o déficit muda de destinatário. Bloqueio 1. `app/ponto/motor_calculo_v2.py:2151,3075` |
| DIFF e opus final | [nao verificado] |

**Banco e exportadas.** A f12 muda valores que chegam à lavra existente, cujo caminho de escrita executa `delete` e `bulk_create` de DiaPago. A guarda da competência 09 permanece, incluindo sua reconferência sob trava. Competências entregues fora dessa guarda podem passar pelo recálculo histórico da L-113. `app/ponto/services/dia_pago.py:394-395`, `app/ponto/services/fechamento.py:39-55,755-774,1106-1130`.

O delta x_3 limitado ao escritor examinado opera sobre `PeriodoCalculo`. Alteração de batidas, escrita direta nova em banco e alteração efetiva de exportadas em produção [nao verificado].

## FILA — 6 itens

1. Migração parcial dos leitores históricos do intervalo, incluindo o Partido. `app/ponto/motor_calculo_v2.py:3415-3450`, `app/ponto/calculador/regras.py:866-876`.
2. Consulta histórica do previsto pela data civil. `app/ponto/motor_calculo_v2.py:1420,1504`.
3. Unicidade incompleta das acusações L-084 de pontualidade. `app/ponto/motor_calculo_v2.py:1865-1873,2405`.
4. HE e tolerância por par no 12x36, dívida registrada da main. `app/docs/BACKLOG.md:2439`.
5. **Precedência base noturna × cauda diurna.** Continuam possíveis 360 minutos de base líquida noturna, 60 de cauda diurna e 420 de adicional noturno no exemplo de x_4. A fórmula do juiz permanece a mesma. `app/ponto/juiz_batida.py:262-272,337-356`.
6. **Flag `intervalo_indenizavel`.** B1 com flag verdadeira continua aceitando desconto de 60 e déficit zero. Uma ponta conserva a valoração histórica. A f12 não altera essas decisões. `app/ponto/juiz_batida.py:255-272,313-318`, `app/ponto/tests/test_intervalo_nucleo_f2.py:168-172`.

Os itens 5 e 6 seguem ao Ronald com medida, conforme escopo solicitado. Agravamento independente dessas duas perguntas pela f12 [nao verificado].

## 8. Predicados obrigatórios do DIFF de 10, 11 e 12

Comparar **main × f11 × f12**, por empresa, colaborador, competência, dia do juiz e par. O comando existente oferece `--periodos-do-fechamento`, `--pares-da-autoridade` e `--intervalos-f5`. Sua projeção atual exige complementação para mostrar a HE antes e depois por parcela. `app/ponto/management/commands/diff_calculador.py:50-61,539-570`.

| Predicado | Medida exigida |
|---|---|
| R1 determinada, parcela paga | HE antes/depois, base, déficit e todos os splits. `app/ponto/motor_calculo_v2.py:3064-3075` |
| R1 com crédito e déficit deslocado | HE paga contra o limite e o déficit do dia inteiro. `app/ponto/juiz_batida.py:1061-1097` |
| Previsto zero ou ausente | Diferença dos contadores por jornada recomposta. `app/ponto/motor_calculo_v2.py:1453-1468,2147-2149` |
| Feriado, folga, L-084, famílias reservadas | Conferência da conservação nos caminhos excluídos. `app/ponto/motor_calculo_v2.py:2942-2967,3034-3063` |
| Dia D × D+1, cauda e decisão de HE | HE paga adicional sem autorização, base efetiva e minutos fora da janela. `app/ponto/motor_calculo_v2.py:1835-1843,1978-1984` |
| R2 e flag | Distribuição do desconto entre base/noturno/cauda e valores por estado da pausa e flag. `app/ponto/juiz_batida.py:255-272,337-356` |
| Lavra e guardadas | Equivalência das rubricas, DSR, banco, recusa do oráculo e integridade do gravado exportado. `app/ponto/services/dia_pago.py:202-211,356-365`, `app/ponto/services/fechamento.py:1106-1130` |

**Veredito:** a cura original morde, mas a f12 introduz uma reapuração incompleta do limite financeiro e duplica contadores. Os dois bloqueios precisam de RED específico. `app/ponto/motor_calculo_v2.py:2147-2152,3074-3075`.

Identidade Git da cópia, íntegra de x_5–x_8, execução independente da bateria e resultados da sombra [nao verificado].

## 19/12 06:44 · sessao 95149fde5803 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: selar a concordância na apuração financeira e na tentativa de batida | onde: app/ponto/motor_calculo_v2.py:551

## 1. Bloqueios da n1m

| Achado de x_5 | Veredito na árvore atual |
|---|---|
| Herança financeira de seis horas | Fora do escopo desta fatia, conforme x_6 e x_8. O mecanismo permanece em `app/ponto/motor_calculo_v2.py:2665-2707`. |
| Perda do par entre segmentos | Resolvida para o R4 literal, mediante concordância dos proprietários. `app/ponto/turnos.py:1962-1989`. |
| HE nova sem decisão | Remetida à medida financeira das competências 10–12, conforme x_7. `app/ponto/motor_calculo_v2.py:3147-3162`. |
| Duplicação da saída em D+2 | Resolvida. Retirada a segunda carga, falta o certificado de A e a composição recusa o fecho. `app/ponto/turnos.py:2050-2058,1973-1981`. |
| Captura da saída errada pela segunda carga | Resolvida. Cada segmento executa um único pareamento, e a composição exige identidade integral das peças certificadas. `app/ponto/turnos.py:1947-1949,1965-1976,2067-2073`. |

A identidade Git da árvore e da MAIN está [nao verificado]. A cópia não contém metadados Git acessíveis. As comparações com a MAIN usam o código anterior apresentado em x_1.

## 2. Composição entre segmentos

**A composição conserva o multiconjunto de PKs recebido.** Para materializar, exige cumulativamente:

- Dia do fecho igual ao do aberto e dia da órfã imediatamente seguinte. `app/ponto/turnos.py:1962-1964`.
- Identidade das peças completas, incluindo PKs internas ordenadas, bordas, teto e vão. `app/ponto/turnos.py:1947-1949,1965-1972`.
- Multiplicidade unitária de todas as PKs participantes no agregado. `app/ponto/turnos.py:1951-1958,1968-1970`.
- Certificado emitido por cada segmento proprietário, identificado pela própria instância sobrevivente ao filtro. `app/ponto/turnos.py:1973-1981,2070-2072`.
- Substituição das duas peças pela concatenação das respectivas batidas, retirando a órfã original. `app/ponto/turnos.py:1178-1182,1983-1990`.

A exclusividade dos acordos decorre do consumo da entrada corrente quando nasce o pendente. Uma mesma entrada gravada não produz dois pendentes no julgamento do segmento proprietário. `app/ponto/turnos.py:1483-1493`.

Portanto, **a composição histórica cumpre as quatro condições de x_6**. Ela consome a decisão certificada pelo pareador após O68b e O95, sem recalcular a geometria. O escritor do fecho é compartilhado entre a materialização local e a histórica. `app/ponto/turnos.py:1537-1562,1178-1182,1988`.

A conservação é relativa ao agregado anterior à composição. Permanecem perdas e reivindicações múltiplas herdadas do filtro da MAIN, detalhadas na fila 7. `app/ponto/turnos.py:2070-2073`.

## 3. BLOQUEIA 1 — O dinheiro materializa fecho recusado pelos segmentos

O motor continua chamando `parear_turnos` sem `segmento`, tanto para obter períodos financeiros quanto para obter o mapa do dia do turno. Essa omissão passou a alterar a resposta justamente na virada de vínculo. `app/ponto/motor_calculo_v2.py:551-554,970-985` e `app/ponto/turnos.py:1601,1557-1562`.

### Contraexemplo

O próprio controle da árvore fornece a geometria:

- A termina em D, B começa em D+1.
- Ambos têm jornada 21:30–05:42.
- E em D+1 às 00:30, S em D+1 às 18:00.
- Vão de 1.050 minutos, teto de 732 minutos, sem ata interveniente.

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:253-306,487-495`.

| Porta | Resultado deduzido |
|---|---|
| Histórico | E aberta em D e S órfã em D+1. Ambos os pendentes propõem fecho em D+1, recusado pela condição de igualdade do dia do aberto. `app/ponto/turnos.py:1962-1964`. |
| Motor da fatia B | Recebe as duas batidas e materializa o fecho em D+1, pois `segmento is None`. `app/ponto/services/fechamento.py:317-318,395-397`, `app/ponto/turnos.py:1557-1561`. |
| Apuração | O mapa financeiro recebe D+1 e o período fechado passa pelo recorte da fatia. `app/ponto/motor_calculo_v2.py:2599-2606,2663,2713-2744`. |

O adaptador converte o turno fechado em período trabalhado. Com janela de HE desligada, há duração positiva onde o histórico conserva a entrada aberta. `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:1562-1567,3045-3096`.

O mesmo problema aparece no dissenso do controle com A de 21:30–05:42, E às 17:30 e S às 08:00 do dia seguinte. A fatia A pode materializar os 870 minutos embora B tenha recusado certificar o fecho. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-413`, `app/ponto/turnos.py:1378-1384,1557-1562`.

**MAIN:** o ramo anterior separava esses pares pelo teto. O período fechado unilateral constitui comportamento novo. `x_1`, lado removido de `app/ponto/turnos.py:1427-1466`.

**Produtor:** `apurar_por_fatia`, utilizado pelo espelho e pelo fechamento mensal. Seus períodos alimentam também a lavratura diária. `app/ponto/services/espelho.py:1222-1229`, `app/ponto/services/fechamento.py:1216-1223,1462-1475`.

**Classificação:** BLOQUEIA por descumprimento de x_6 numa porta financeira de produção. A ocorrência efetiva na frota e o valor gravado estão [nao verificado]. Este achado é independente da medida agregada das competências 10–12.

## 4. BLOQUEIA 2 — A tentativa sem PK recebe dia diferente da batida gravada

`dia_do_turno_da_batida` admite uma tentativa representada por `SimpleNamespace(pk=None, ...)` e a encaminha ao mesmo histórico. Entretanto, a composição rejeita qualquer pendente que contenha PK `None`. `app/ponto/turnos.py:3182-3206,1968-1970`.

### Contraexemplo

R4 literal, com dois vínculos consecutivos de 21:30–05:42, entrada gravada em D às 17:30 e tentativa de saída em D+1 às 06:30.

- Antes da gravação, a saída sem PK permanece órfã em D+1.
- Depois da gravação da mesma saída, os certificados concordam e o fecho passa a D.

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393`, `app/ponto/turnos.py:1968-1989,3217-3225`.

A diferença é observável antes da persistência. A porta retroativa consulta o vínculo pelo dia da tentativa e pode corrigir o tipo da batida usando seus marcos. Com B de 06:30–15:30, por exemplo, a S das 06:30 recebe interpretação de entrada pelo cadastro B. `app/api/views.py:591-607`, `app/ponto/turnos.py:2624-2647`.

**MAIN:** conservava a separação tanto na tentativa quanto na marca gravada. A diferença de dia entre as duas respostas nasce com a composição. `x_1`, lado removido de `app/ponto/turnos.py:1427-1466,1955-1964`.

**Classificação:** BLOQUEIA por regressão do contrato da tentativa, com consumidor na porta de registro. Reprodução ORM e ocorrência real [nao verificado].

## 5. Limite do segmento e invariância

O fim do histórico é `max(dias_civis.values())` de cada versão das batidas, inclusive quando a carga utiliza `ate` ou compara um evento. `app/ponto/turnos.py:3268-3298`.

O limite novo não corta por si só uma peça existente. `_data_do_turno` atribui à peça seu dia civil ou a véspera, enquanto o histórico começa um dia antes da primeira marca e termina no dia civil da última. `app/ponto/turnos.py:293-332,3295-3298`.

Assim:

- Se `ate` excluir a S das 06:30, o turno permanece aberto. Se incluí-la, pode fechar. Essa diferença decorre da batida admitida pelo corte. `app/ponto/turnos.py:3270-3275,1557-1562`.
- Com o mesmo histórico, células, vínculos e instante de corte, `[d,d]`, competência e mês civil recebem o mesmo turno de D. A composição antecede o recorte de apresentação. `app/ponto/turnos.py:3336-3344`.
- Células fornecidas diferentes podem modificar os insumos, pois substituem a alimentação gravada na respectiva janela. Invariância entre essas alimentações [nao verificado]. `app/ponto/turnos.py:3310-3315`.

Os controles da virada conferem multiplicidades, horários e dias esvaziados. A cobertura do C9 separado tem a ressalva registrada na fila 8. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`.

## 6. Chamadores sem segmento

| Chamador | Resultado |
|---|---|
| `turnos_de_batidas`, usado por `_turnos_do_juiz` | Pode materializar qualquer pendente autorizado localmente. Incide no BLOQUEIA 1. `app/ponto/turnos.py:1583-1601`. |
| `turnos_via_autoridade` | Mesma ausência de limite, com parâmetros próprios do motor. Incide no BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:501-554`. |
| Turno vivo | Continua usando template e papel da ata, sem mapa diário para habilitar o aviso novo. `app/ponto/turnos.py:2400-2424`. |
| `utils_turno_orfao`, `fila_por_causa`, `regua_defesa`, `semana_do_posto`, `meio_periodo`, `diagnostico_escala`, `lastro` | Chamadas sem DNA diário. A geometria nova do aviso fica inalcançável. `app/ponto/utils_turno_orfao.py:31`, `app/chamados/services/fila_por_causa.py:197`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/lastro.py:317`. |
| Reconciliação de fantasmas e piso de intervalo | Passam marcos do template, sem mapa diário. Conservam a geometria anterior. `app/ponto/management/commands/reconciliar_fantasmas.py:95`, `app/ponto/services/piso_intervalo.py:48`. |

## 7. Dinheiro, espelho, diária, mensal e TXT

Para o fecho **dentro de um segmento**, a fixture de E17:30–S06:30, cadastro 21:30–05:42, janela ativa e nenhuma decisão, cobra:

| Parcela | Minutos |
|---|---:|
| Vão bruto | 780 |
| Antecipação | 240 |
| Prorrogação | 48 |
| Base da HE | 492 |
| Intrajornada indenizada | 60 |
| HE comum | 0 |
| Pendência de decisão | 288 |
| HE100 de feriado, quando a dobra é devida pelo ciclo | 432 |

`app/ponto/tests/test_teto_vira_aviso.py:766-792`.

Caminho conferido:

- **Motor:** períodos derivados da geometria, recorte pela janela de entrada e saída e cálculo das rubricas. `app/ponto/adaptador_motor.py:35-86`, `app/ponto/motor_calculo_v2.py:1950-1972,3053-3162`.
- **Espelho:** realizado pelo turno histórico e resultado financeiro pela apuração por fatias. Aqui a divergência do BLOQUEIA 1 fica visível. `app/ponto/services/espelho.py:632-635,696-697,1222-1229`.
- **Diária:** soma as rubricas dos períodos e utiliza o mapa financeiro fornecido pelo motor. `app/ponto/services/dia_pago.py:197-210,394-395`, `app/ponto/services/fechamento.py:1462-1475`.
- **Mensal:** grava os campos calculados de `FechamentoMensal`. `app/ponto/services/fechamento.py:1417-1435`.
- **TXT:** a pendência do espelho é lavrada e, quando ativa a trava, retém o colaborador apto cuja pendência supera o limite sem decisão vigente. Uma recusa registrada libera essa condição. Matrículas já presentes na entrega vigente são preservadas. `app/ponto/services/he_pendente_lavrado.py:98-119`, `app/folha/export.py:1109-1147`, `app/folha/porta_export.py:205-229`.

**Exportada pode ter o gravado tocado.** A L-113 permite o recálculo com trilha e encaminhamento da diferença ao DP. A guarda específica da competência 09 permanece. `app/ponto/services/fechamento.py:39-54,754-765,1107-1131,1417-1435,1560`, `app/docs/CORTES.md:725,731-733`.

Movimento efetivo do gravado, diferença em rubricas e conteúdo entregue ao DP [nao verificado]. A medida financeira das competências 10–12 fica fora da contagem deste laudo.

## 8. Os 19 pares fornecidos

| Grupo | Pares | Elegibilidade pela geometria raspada |
|---|---:|---|
| Col129 e col155 | 14 | Elegíveis ao aviso, entradas fora do envelope anterior. |
| Col174 | 1 | Elegível ao aviso. |
| Col450 e col451 | 3 | Elegíveis ao aviso, vésperas sem marcos. |
| Col879 | 1 | A guarda da cauda conserva a separação se o predecessor estiver fechado durante o laço. |

`x_9_medida_19_pares.txt:5-107` (anexo), `app/ponto/turnos.py:1458-1478`.

Os 18 primeiros são candidatos geométricos. A concordância efetiva dos segmentos, os papéis completos das atas e a unicidade das PKs nesses registros estão [nao verificado].

No col879, a fixture pelas portas exige preservar os 480 minutos trabalhados no dia 16, zero no dia 17 e HE zero nos dois dias. O aval x_8 encaminha o caso real ao DP. `app/ponto/tests/test_teto_vira_aviso.py:647-714`. Pagamento efetivo em produção [nao verificado].

## 9. Fila consolidada

| FILA | Contraexemplo e comparação com a MAIN |
|---|---|
| 1. Limpeza do carimbo | Reparear as mesmas instâncias com cadastro corrigido remove o aviso do resultado anteriormente retido. A obra introduz essa mutação. Produtor que retenha simultaneamente os dois resultados [nao verificado]. `app/ponto/turnos.py:177-181,1313-1314`. |
| 2. Lavra incompleta | Havendo falha de um colaborador, seus itens são descartados, o snapshot parcial é gravado e depois o command termina com erro. Herdado da MAIN. `app/ponto/services/teto_na_lista.py:81-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`. |
| 3. Teto civil apresentado no dia da véspera | Véspera 23:00–01:30, civil 04:00–06:00, E00:00/S08:00. O aberto pertence à véspera e C9 apresenta os 360 minutos de teto civil. Herdado da MAIN. `app/ponto/turnos.py:208-221,310-322,1453-1491`. |
| 4. Precisão | E17:30:00/S05:42:01 produz excesso, apresentado como 732/732 minutos. Arredondamento herdado. As fixtures representam minutos, enquanto o anexo também apresenta diferenças de um minuto em alguns pares. `app/ponto/turnos.py:221,1455-1458`, `app/ponto/tests/test_teto_vira_aviso.py:20-38`, `x_9_medida_19_pares.txt:36-41,63-72`. |
| 5. Contadores por escopo | Duas empresas com um item cada produzem snapshot de dois itens e lista filtrada de um item. Comportamento herdado, correspondente aos diferentes universos. `app/ponto/services/teto_na_lista.py:55-92`, `app/escala/services/cadastro_realidade.py:1078,1138`. |
| 6. Envelope do plantão | Véspera 08:00–08:00 e entrada seguinte às 09:00. O juiz utiliza envelope de 14 h e o MotorPlantao de 26 h. A diferença de parâmetros é herdada e agora alcança a guarda do aviso. Incidência [nao verificado]. `app/ponto/turnos.py:85-89,1470-1478`, `app/ponto/motor_calculo_v2.py:827,3810`. |
| 7. Conservação anterior à composição | R3 perde S1; R6 perde S2; o controle de três vínculos conserva E duas vezes. O filtro da MAIN já permitia esses resultados. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:377-384,452-467,540-556`, `app/ponto/turnos.py:459-477,2070`. |
| 8. Alcance do selo C9 | Um aberto em D e órfã em D+1 produzem C9 na consulta ampla. O recorte `[D,D]` perde a órfã exigida pelo leitor. A comparação do teste usa o mesmo recorte dos dois lados. Herdado da MAIN. `app/ponto/turnos.py:208-211,3340`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`. |

### D4, dissenso sem peça sobrevivente

A livre 21:30–05:42, B com pausa 06:00–07:00, E17:30/S06:30 e D+1 sem marcos. A separa E/S. B absorve S como interna no aberto atribuído a D. O filtro descarta tanto a órfã de A quanto o aberto de B que contém S. O lado anterior de x_1 já contém esse mecanismo. A perda fica fora do escopo por D4, incorporada à fila 7. `app/ponto/turnos.py:1232-1247,1385-1408,1160-1175,2070`.

## 10. Retirada e classes de reprovação

- **Segunda passada:** retirada. Há uma chamada ao pareador por segmento. `app/ponto/turnos.py:2045-2073`.
- **Segundo juiz:** a composição histórica está conforme x_6. A divergência operacional permanece nas chamadas financeiras sem segmento, BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:551-554,985`.
- **Segundo escritor:** a materialização utiliza um único escritor; C9 grava exclusivamente o snapshot pelo escritor histórico. `app/ponto/turnos.py:1178-1182,1559,1988`, `app/ponto/services/teto_na_lista.py:101-108`.
- **Relógio fora da borda:** a composição não consulta relógio. O carregador respeita `ate` quando fornecido. `app/ponto/turnos.py:1942-1990,3268-3275`.
- **Derivação paralela do dia:** `_materializar_fecho_com_aviso` recebe o dia certificado; a data civil da saída determina apenas `cross_meianoite`. O registro atual corresponde ao sítio. `app/ponto/turnos.py:1178-1182`, `app/ponto/tests/test_contract_no_batida_date.py:367`.
- **Retirada de símbolos:** o escritor antigo do carimbo foi substituído, e as quatro funções da composição constam da catraca. `app/ponto/turnos.py:177-181,1942-1990`, `app/core/tests/test_medida_turno_do_par.py:158-178`.

Sobrou a afirmação de equivalência entre a receita financeira e a de `turnos_do_colab`, atualmente falsa na virada, parte do BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:970-985`, `app/ponto/turnos.py:1583-1601`.

**Asserções anteriores à obra mudaram**, deliberadamente, nos casos COL129, lista C9 mista e col879 com véspera aberta. O novo gabarito deriva da mudança autorizada para o fecho com aviso. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:55-69,104-114`, `app/ponto/tests/test_col129_teto_vira_lista.py:73-86`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.

O placar fornecido registra 80 testes verdes no controle e falhas no RED e nos mutantes da n1p. `x_10_placares.txt:2-23` (anexo). A execução na árvore atual, a certificação integral da suíte e a medida financeira na sombra estão [nao verificado]. [nao verificado]

**Decisão:** retornar os dois bloqueios à construção localizada, selando o dissenso pela porta financeira e a igualdade do julgamento antes e depois da gravação da tentativa. `app/ponto/motor_calculo_v2.py:551`, `app/ponto/turnos.py:1968-1970,3182-3206`.

Conferência realizada somente por leitura. Nenhum arquivo criado, editado ou apagado.

## 19/12 06:44 · sessao 745d37c92075 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suite | onde: app/chamados/reconciliador.py:1105

**Cura entregue nos três arquivos autorizados.** Sintaxe Python validada e asserções existentes preservadas por comparação de AST. Execução Django [nao verificado].

## 1. Decisões implementadas

- D1 — Revalidação pós-lavra integral, incluindo protestos e CVC. `app/chamados/reconciliador.py:1083-1115,1197-1208`.
- D2 — `_ctx_c2` transporta o par `(julgada_antes, agora)` obtido antes da tentativa. A releitura usa a ata atual, distingue primeiro julgamento de ausência de tentativa e conserva a precedência do contexto temporal do cartório. `app/chamados/reconciliador.py:894-902,1099-1111,1188-1206`.
- D4 — O MORDE recebeu duas batidas aprovadas em 21/10. A asserção original permanece, acrescida da testemunha de destino vivo. `app/chamados/tests/test_emissao_reemite_c2.py:63-85`.

O predicado continua sendo `parcial_so_lista`. Juízes novos = 0. `app/chamados/reconciliador.py:1093-1111`.

## 2. REDs e controles

| Teste | Resultado exigido | [nao verificado]
|---|---|
| `test_RED_foto_cobravel_lavra_concorde_veta_c2` | Lavra real concorde, CVC ausente, zero nascimento. `app/chamados/tests/test_emissao_reemite_c2.py:87` |
| `test_RED_c2_lavra_primeiro_julgamento_da_parcial_e_emite` | Destino vivo. `app/ponto/tests/test_cobparc7_instante_do_ato.py:191` |
| `test_RED_c2_lavra_parcial_com_fato_novo_e_emite` | Destino vivo. `app/ponto/tests/test_cobparc7_instante_do_ato.py:194` |
| `test_RED_c2_falha_apos_lavrar_parcial_com_fato_novo_e_emite` | Destino vivo após exceção na tentativa. `app/ponto/tests/test_cobparc7_instante_do_ato.py:197` |
| `test_controle_c2_lavra_parcial_sem_fato_novo_e_recusa` | Recusa pós-lavra. `app/ponto/tests/test_cobparc7_instante_do_ato.py:200` |
| `test_controle_c2_parcial_sem_periodo_recusa` | Recusa barata. `app/ponto/tests/test_cobparc7_instante_do_ato.py:203` |

Todos os resultados de execução [nao verificado].

### Motivo esperado do RED na base

A fixture da parcial exige lavra real, carimbo gravado, E13:00 apagada e protesto cobrável. Controla a emissão interna do cartório e verifica diretamente o destino produzido pelo C2. `app/ponto/tests/test_cobparc7_instante_do_ato.py:149-189`.

Na base, o carimbo recém-gravado passa a ser lido como julgamento anterior. O predicado manda a parcial para a lista, fazendo falhar `self.assertIs(retorno, cobrar)` nos três REDs positivos. `app/ponto/services/cartorio.py:90-108,450-455,1263-1266` e `app/ponto/tests/test_cobparc7_instante_do_ato.py:178`. RED efetivo [nao verificado].

## 3. Conta de consultas

| Teto | Delta SELECT | Delta SAVEPOINT/RELEASE | Conta estática |
|---|---:|---:|---:|
| Costura estável — 224 | 0 | 0 | 224 + 0 = 224 |
| Recusa barata — 32 | 0 | 0 | 32 + 0 = 32 |

O transporte temporal aproveita a leitura existente de `CelulaDia`. O ramo de recusa barata antecede `_ctx_c2`. `app/chamados/reconciliador.py:884-902,1149,1176-1208`.

Tetos declarados em `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`. Totais efetivos [nao verificado].

## 4. Mutantes sobre a entrega

Os quatro mutantes abaixo passaram pela validação sintática em memória. A morte de cada mutante em execução permanece [nao verificado].

**M1 — Dispensar exclusivamente o protesto pós-lavra.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1084,5 +1084,5 @@
             _prot_c2 = _Cel_c2.objects.filter(colaborador_id=colab.pk, data=data_ctx).values_list(
                 'protestos', flat=True).first()
-            if not (set(_prot_c2 or []) & set(_PQC_c2)):
+            if instante_lavra is None and not (set(_prot_c2 or []) & set(_PQC_c2)):
                 return True
         # LISTA-SEM-PUSH VALE AQUI (COBPARC v4; corte JUIZ-PERIODO-DA-PARCIAL (i)). Com a ausencia parcial deixando de calar [nao verificado]
```

Deve morrer em `test_RED_foto_cobravel_lavra_concorde_veta_c2`, na testemunha `abrir.assert_not_called()`. A porta comum também protege o nascimento contra célula absolvida. `app/chamados/tests/test_emissao_reemite_c2.py:116` e `app/chamados/models.py:1204-1216`.

**M2 — Ler o carimbo recém-gravado como anterior.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1104,5 +1104,6 @@
                 if _cel_psl:
                     if instante_lavra is not None and agora_do_ato is None:
-                        julgada_antes, agora_do_ato = instante_lavra
+                        _, agora_do_ato = instante_lavra
+                        julgada_antes = _cel_psl['julgada_em']
                     else:
                         julgada_antes = _ja_c2(colab.pk, _d_hz, _cel_psl['julgada_em'])
```

Deve morrer nos três REDs positivos da parcial, pela cobrança calada. `app/ponto/tests/test_cobparc7_instante_do_ato.py:178,191-198`.

**M3 — Suprimir a revalidação pós-lavra.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1195,5 +1195,5 @@
         # A lavra pode emitir ou reconciliar chamados no proprio ato, mesmo sob C.
         # Revalida apos a tentativa, inclusive se a nomeacao do marco falhou.
-        if instante_lavra is not None:
+        if False:
             # No ramo pretravado da costura, o reate pode capturar um erro SQL
             # aqui. Desfaz o savepoint antes de devolver o erro a transacao da
```

Deve morrer no RED da foto concorde, no controle sem fato novo e nos REDs existentes de alteração do veto durante a lavra. `app/chamados/tests/test_emissao_reemite_c2.py:87,730,733` e `app/ponto/tests/test_cobparc7_instante_do_ato.py:200`.

**M4 — Suprimir a recusa pela ausência.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1069,6 +1069,4 @@
         # que vence o dia o explica (a composicao unica `_coberto_por_ausencia`); era `ausencia_cobre(...) is not None`, e a
         # parcial COM periodo calava a re-emissao do RESTO que a grade deixou cobrado.
-        if dia and _aus_c2(colab, dia):
-            return True
         # O c2 SO COBRA O QUE A EMISSAO COBRA (23/10, VARREDURA 1b-iii-b). Ele e um SEGUNDO emissor do chamado do
         # dia e julgava so pelos vetos de `celula_veta_cobranca` -- predicado mais fraco que o do cartorio. Medido
```

Deve morrer no controle sem período, pela tentativa indevida de lavra. `app/ponto/tests/test_cobparc7_instante_do_ato.py:160,203`.

## 5. Entrega e verificação

- Origem e escritor único — `app/chamados/reconciliador.py:960,1209`.
- Consumidores — batida em `app/ponto/signals.py:254`, emissão em `app/chamados/services/disputa_emissao.py:498` e encerramento de filho em `app/chamados/signals.py:402`.
- `git diff --check` e compilação sintática em memória concluídos. Diff restrito aos três arquivos autorizados.
- REDs na base, GREEN, mutantes executados, tetos medidos e suíte integral [nao verificado]. [nao verificado]

A certificação permanece com o Code e o opus verificador.

## 19/12 06:42 · sessao 8d8673e64fb3 · LASTRO-FAIXA-SEM-DEFAULT · leitura · origem=Code

RESUMO: vermelho | falta: 30 sítios J em 11 arquivos | proximo: zerar a dívida pela DIA-DA-BATIDA-JUIZ-UNICO | onde: app/core/contratos_estruturais.py:225-231

## 1. O placar real

**A célula faltante hoje é `turno/marcos × um juiz por pergunta`.** Chamado já está declarado verde. (`app/core/contratos_estruturais.py:229,269`)

- **Denominador:** 7 famílias × 3 contratos + 1 global − 2 famílias sem cadastro editável (chamado e escala) = 20. (`app/core/contratos_estruturais.py:1043-1051`)
- **Numerador:** contagem das células declaradas com `verde=True`, incluindo a global. (`app/core/contratos_estruturais.py:1058-1060`)
- **Autoridade:** a própria matriz declara o verde. O selo exige classe de teste existente, todas as exceções vazias e, para contratos de escritor único, classe de idempotência existente. (`app/core/tests/test_selo_contratos_estruturais.py:71-96,121-137`)

A célula faltante declara duas exceções:

| Exceção | Estado |
|---|---|
| `PENDENTES_TURNO` | Vazia. `app/core/juizes.py:417-442,1397` |
| `DIVIDA_DIA_DA_BATIDA` | 30 sítios J. `app/ponto/tests/test_contract_no_batida_date.py:391-410` |

Classes de teste exigidas: [nao verificado]

- `JuizTurnoContratoTest`. (`app/core/contratos_estruturais.py:226`)
- `ContractNoBatidaDateTest`, que confere o registro contra os achados AST e impede verde enquanto houver dívida. (`app/ponto/tests/test_contract_no_batida_date.py:430-437,600-606`)
- `MatrizDoEstruturalTest` e `R6FraseDoJuizTest`, que conferem a declaração e a frase publicada. (`app/core/tests/test_selo_contratos_estruturais.py:71-96`, `app/core/tests/test_selo_r6_frase_do_juiz.py:20-25`)

## 2. Condições escritas e vigência

| Condição | Resultado |
|---|---|
| O168 e O169 | **Cumprida.** A nota da célula registra ambas pousadas. `app/core/contratos_estruturais.py:270` |
| LASTRO como condição única, aval de 24/11 | **Superada.** O aval de 07/12 levantou essa condição após medir as duas listas vazias. `app/docs/PROMPTS.md:2872,3628`; `app/core/contratos_estruturais.py:270-275` |
| Pouso da E4B, exigido pelo REMEDE | **Cumprida.** Original pousada em 12/11. Complemento SCA-25 pousado em `dd003c450`, 06/12 15:50, deploy OK. `app/docs/BACKLOG.md:2594`; `app/docs/RELATO.md:896-901` |
| Passo 4 da CADEIA-DO-CONTRATO-20 | **Cumprida.** Registro de 12 testes OK com chamado verde. Cadeia registrada como pousada em `a0311aab1`. `app/core/contratos_estruturais.py:273-275`; `app/docs/BACKLOG.md:2115` |
| LASTRO-FAIXA-SEM-DEFAULT | **Implementação presente.** Mapa explícito, recusa `TipoSemFaixa`, testes e vigia dos tipos ativos. `app/ponto/precedencia.py:48-109`; `app/ponto/tests/test_faixa_sem_default.py:24-45,150-200`; `app/ponto/services/vigia_ausencia.py:217-220` |
| Dia da batida | **Não cumprida.** O registro efetivo ainda contém sítios J e a matriz mantém turno/marcos vermelho. `app/ponto/tests/test_contract_no_batida_date.py:391-410`; `app/core/contratos_estruturais.py:225-231` |

O pouso da LASTRO às 06:36 de 19/12 é a premissa fornecida. A confirmação independente do hash, do deploy, da suite e do contador de tipos ativos em produção fica [nao verificado]. [nao verificado]

### Qual corte vale

1. **24/11 09:15:** LASTRO era condição única para fechar chamado. (`app/docs/PROMPTS.md:2872`)
2. **04/12 21:50:** REMEDE exige pouso da E4B e PAREI antes da ESMERIL. (`app/docs/PROMPTS.md:3507-3508`)
3. **07/12 10:41:** autoriza declarar chamado verde, comprová-lo pelos selos e pousar em 19/20. Revoga a dependência anterior da LASTRO nessa célula. (`app/docs/PROMPTS.md:3628`; `app/core/contratos_estruturais.py:270-275`)
4. **18/12 14:05:** encerrava DIA-DA-BATIDA com lista e remetia os 14 sítios do motor ao v3. (`app/docs/CORTES.md:740-744`)
5. **18/12 14:10 — vigente:** substitui integralmente o anterior. Mantém a obra viva até zerar a catraca, virar turno/marcos verde e alcançar a frase 20/20. (`app/docs/CORTES.md:751-757`)

### CONGELA-O-20 e série E

O corte de 11/11 também incluiu E3-LEITORES, E4B, E4C e E4D até zerar `fio_morto_alcance`. É a condição de conclusão da série E e da organização da fila. (`app/docs/CORTES.md:557`)

- E3-LEITORES consta absorvida. (`app/docs/BACKLOG.md:2570`)
- E4C tem pousos registrados, inclusive F8 e sua fila pós-pouso. (`app/docs/BACKLOG.md:2480-2481`)
- E4D rota B tem pouso registrado, com complementos pendentes. (`app/docs/BACKLOG.md:841`)
- A conclusão integral de ORDEM-ATE-O-ZERO e as três rodadas exigidas continuam [nao verificado]. (`app/docs/BACKLOG.md:2581`)

## 3. Lista fechada do que falta

São **30 sítios registrados, 16 fora do motor e 14 no motor**. A contagem usa os ordinais classificados como `J` pelo registro atual. (`app/ponto/tests/test_contract_no_batida_date.py:391-410`)

| Arquivo sob `app/` | Sítios | Prova no registro |
|---|---:|---|
| `chamados/services/disputa_emissao.py` | 2 | `test_contract_no_batida_date.py:172-174` |
| `escala/utils.py` | 1 | `test_contract_no_batida_date.py:232-238` |
| `folha/export.py` | 1 | `test_contract_no_batida_date.py:243-244` |
| `ponto/calculador/nucleo.py` | 2 | `test_contract_no_batida_date.py:249-255` |
| `ponto/janelas.py` | 1 | `test_contract_no_batida_date.py:257-258` |
| `ponto/motor_calculo_v2.py` | 14 | `test_contract_no_batida_date.py:295-310` |
| `ponto/propositor.py` | 1 | `test_contract_no_batida_date.py:312-314` |
| `ponto/services/cartorio.py` | 1 | `test_contract_no_batida_date.py:319-320` |
| `ponto/services/credito_parcial.py` | 1 | `test_contract_no_batida_date.py:323-324` |
| `ponto/services/dia_pago.py` | 1 | `test_contract_no_batida_date.py:326-327` |
| `ponto/services/fechamento.py` | 5 | `test_contract_no_batida_date.py:337-345` |

**Dona dos 11 arquivos nesta dívida:** DIA-DA-BATIDA-JUIZ-UNICO, pelo corte vigente. Os 49 do corte e os 48 do BACKLOG são contagens anteriores. Há baixas posteriores registradas no RELATO. (`app/docs/CORTES.md:751-757`; `app/docs/BACKLOG.md:1925`; `app/docs/RELATO.md:10359,10444,10507`)

MOTOR-LE-O-TURNO também possui escopo registrado sobre motor, calculador e DiaPago. (`app/docs/BACKLOG.md:2538`)

### Ato exato da futura virada

A célula ainda não pode virar. Quando a dívida estiver efetivamente zerada:

1. Baixar os sítios curados do registro, com o selo AST conferindo a correspondência exata. (`app/ponto/tests/test_contract_no_batida_date.py:431-437`)
2. Comprovar DIFF das competências 10, 11 e 12 antes de cada pouso que toque o motor, conforme o `!` já concedido para os 14 sítios. (`app/docs/CORTES.md:753-756`)
3. Trocar `verde=False` por `verde=True`. (`app/core/contratos_estruturais.py:229`)
4. Remedir a frase do R6 no mesmo ato para `contratos_estruturais: 20/20 verdes`. (`app/core/placar_estrutural.py:443`; `app/core/tests/test_selo_r6_frase_do_juiz.py:21-25`)

**Achado adicional da leitura:** o teste Haiku usa `next(...)` sobre as células vermelhas. Em 20/20, esse iterador fica vazio e lança `StopIteration`. O selo existente precisa de uma fixture adequada para testar a transição. Seu dono histórico é O135. (`app/core/tests/test_haiku_contratos_estruturais.py:64-74`; `app/docs/BACKLOG.md:1584`)

## 4. O que acontece em 20/20

### Consequências do placar

- Violações dos contratos passam a constituir **vermelho no commit**, conforme o corte original. (`app/core/placar_tickets.py:322-325`)
- A moratória de lei L-117 extingue-se automaticamente. (`app/docs/LEIS.md:140`)
- Obras com gatilho expresso pós-20/20 tornam-se elegíveis, como IA-DOMINIO-POR-FERRAMENTA. (`app/docs/BACKLOG.md:825`)

### O que depende do Ronald ou de outras condições

- **ESMERIL-V2/O243:** escrever no topo do RELATO o `PAREI ! ESMERIL-V2` e O243 prontas para disparo, esperando Ronald. O disparo é manual. (`app/docs/PROMPTS.md:3508`; `app/docs/BACKLOG.md:843,1932`)
- A fila congelada de 10/09 possui condição própria, `toques_pendentes_semana < 100`. (`app/docs/TICKETS.md:836-845`)
- O encerramento integral do estrutural possui quatro parâmetros, 20/20, ESPELHO-VERDADE, FOLHA-ONLINE e BATERIA verde nas quatro famílias de dinheiro. Portanto, a restrição da L-096 durante a obra estrutural ainda depende desse encerramento. (`app/docs/CORTES.md:693`; `app/docs/LEIS.md:116`)
- Faturamento possui portão próprio, incluindo os 15 invariantes zerados em sequência de rodadas. (`app/docs/LEIS.md:143`)

**Próximo passo autorizado:** continuar DIA-DA-BATIDA-JUIZ-UNICO pelo corte de 18/12 14:10, usando o juiz existente `dia_das_batidas`, até a catraca zero. (`app/docs/CORTES.md:751-757`)

A auditoria foi feita por leitura estática. Execução atual dos testes e confirmação independente do HEAD [nao verificado]. [nao verificado]

## 19/12 06:41 · sessao a529d9fd2767 · - · - · origem=Ronald (tmux)

- **Chamado já está verde.** O aval de 07/12 10:41 levantou a condição anterior sobre o LASTRO e exigiu os testes com a célula verde. O código registra o resultado de 12 testes aprovados. `app/docs/PROMPTS.md:3628`, `app/core/contratos_estruturais.py:265-275`.
- **E4B cumprida.** Pouso original em 12/11 e complemento SCA-25 em 06/12, ambos com deploy registrado. `app/docs/BACKLOG.md:2594`, `app/docs/RELATO.md:899`.
- **LASTRO implementado.** Mapa explícito, recusa nomeada, teste do caso 5356 e vigia dos tipos ativos. `app/ponto/precedencia.py:48-109`, `app/ponto/tests/test_faixa_sem_default.py:24-45,75-100,150-200`. Pouso de 19/12 informado pelo usuário. Recibo de deploy e execução dos testes nesse hash [nao verificado].
- **A catraca do dia da batida permanece aberta.** O corte vigente de 18/12 14:10 substituiu integralmente o de 14:05. Exige dívida zero, célula turno/marcos verde e DIFF das competências 10, 11 e 12 antes de cada pouso que toque o motor. `app/docs/CORTES.md:751-757`, `app/docs/BACKLOG.md:1925`.
- **CONGELA-O-20 disciplina a fila**, com lista fechada e exceção para quebra provada de contrato ou fio morto novo. A meta das três sombras com alcance zero permanece registrada como aberta. `app/docs/CORTES.md:557`, `app/docs/BACKLOG.md:2581,2828`. Cumprimento integral das três sombras [nao verificado].
- **20/20 torna violações vermelhas no commit e extingue a moratória de lei.** `.claude/skills/estrutural/SKILL.md:13`, `app/docs/LEIS.md:140`.
- **ESMERIL-V2/O243 espera Ronald.** Registrar PAREI no topo do RELATO na virada, com disparo manual. `app/docs/PROMPTS.md:3508`, `app/docs/BACKLOG.md:843,1932`.
- **Demais filas têm condições próprias.** A fila congelada de 10/09 exige menos de 100 toques pendentes semanais. `app/docs/TICKETS.md:836-845`. O encerramento integral do estrutural exige quatro parâmetros. `app/docs/CORTES.md:693`. O faturamento exige também 15 invariantes zerados em sequência de rodadas. `app/docs/LEIS.md:143`.

## 19/12 06:40 · sessao b39e39d684fb · - · - · origem=Ronald (tmux)

- Grade viva: `escala.utils.grade_espelho_janela(c, batidas, ini, fim, hoje=hoje, agora=agora)`. O retorno contém `marcos`, `dias`, com dias ordenados `fim-i`. Capturar `minutos_realizados`, `minutos_previstos`, `realizado_sem_turno`, `realizado_turno_aberto`, `realizado_turno_longo` e `tipo_dia`. `app/escala/utils.py:2484-2504,1007-1025,2202-2232`.
- Dono L-099: `InsumosDoDono(c, ini, fim, hoje, espelho={'resultado': resultado}, agora=agora, cadastro=cadastro_do_dia(c, escalas, celulas)).dono(dia)`. `app/ponto/management/commands/e6_oraculo.py:128-195, app/ponto/supra_juiz.py:162-187`.
- Extra declarada: `ec.extra_declarada_do_dia(dia, celulas=celulas)`, com vínculo consultado pela autoridade `vinculo_do_dia`. `app/escala/models.py:1357-1386, app/escala/alimentacao.py:240`.
- Janela desligada, vigência, saída desligada e piso vêm dos campos da empresa. Para medir piso efetivamente aplicado, observar `dentro_da_janela` durante chamadas reais aos clipadores, identificando sobra positiva e retorno verdadeiro. `app/ponto/motor_calculo_v2.py:1544-1567,1830-1836,1887-1891,1937-1939, app/ponto/janela_he.py:72-137,194-200`.
- L-084 deixa carimbos em `_janela_fora_por_l084` e no relato `dias_cadastro_x_realidade`. Observar todos os motores das fatias, pois a autoridade devolve somente a última instância. `app/ponto/motor_calculo_v2.py:1754-1757,1792-1812,2239-2257, app/ponto/services/espelho.py:1250-1255`.
- O custo da grade pode crescer no intermitente, cujo início de reserva alcança 60 dias adicionais. `app/escala/utils.py:1579-1600`.

As assinaturas foram conferidas na cópia local e encaminhadas ao agente principal. Execução e incidência efetiva [nao verificado].

## 19/12 06:40 · sessao e10bc76ac1bb · - · - · origem=Ronald (tmux)

- `turnos_do_colab(colab, None, None)` fornece o histórico integral para comparar `Counter` das PKs presentes com `Counter` das PKs de `batidas_apuraveis(colab)`. Ambos aceitam corte temporal quando informado. `app/ponto/turnos.py:1921-1937,3104-3137,3263-3344`.
- A fotografia diária deve comparar as PKs ordenadas de cada turno, as pontas e C9 lido sobre o próprio recorte. Um C9 separado pode depender de dois dias. `app/ponto/turnos.py:189-220,3337-3344`.
- Os votos efetivamente elegíveis dos dois donos podem ser observados no retorno de `_compor_fechos_adiados` via `sys.setprofile`, acessando `frame.f_locals["votos"]`. A composição mantém propostas e votos distintos, possibilitando contar rejeições e dissensos. Compatibilidade do instrumento em execução [nao verificado]. `app/ponto/turnos.py:1942-1990`.
- O dono oficial da divergência vem de `InsumosDoDono(..., agora=agora, cxr=dias_cxr).dono(data)`, tal como na lavra C9. `app/ponto/management/commands/e6_oraculo.py:113-195`, `app/ponto/services/teto_na_lista.py:56-78`.
- Cada consulta estreita carrega e julga o histórico completo. Caso se comparem todos os dias, esse é um custo potencial dominante. `app/ponto/turnos.py:3263-3344`.
- Recortes adicionais podem ler `pausas_abaixo_do_piso(turno)`, `EscalaColaborador.extra_declarada_do_dia(data)` e as acusações de L-084 publicadas pelo motor. `app/ponto/turnos.py:533-550`, `app/escala/models.py:1357`, `app/ponto/motor_calculo_v2.py:1798-1810,2241-2257`.

Nenhum arquivo alterado. Execução na sombra [nao verificado].

## 19/12 06:40 · sessao 60823b89f7dc · - · - · origem=Ronald (tmux)

**A célula faltante é `turno/marcos × um juiz por pergunta`.** Está com `verde=False` e duas listas de exceções, em `app/core/contratos_estruturais.py:225-231`. `PENDENTES_TURNO` está vazia (`app/core/juizes.py:417-442`, `:1397`). A dívida efetiva é `DIVIDA_DIA_DA_BATIDA`, com 30 sítios `J` em 11 arquivos, contados pelos ordinais (`app/ponto/tests/test_contract_no_batida_date.py:391-410`).

| Arquivo sob `app/` | Sítios | Registro em `test_contract_no_batida_date.py` |
|---|---:|---|
| chamados/services/disputa_emissao.py | 2 | 172-174 |
| escala/utils.py | 1 | 232-238 |
| folha/export.py | 1 | 243-244 |
| ponto/calculador/nucleo.py | 2 | 249-255 |
| ponto/janelas.py | 1 | 257-258 |
| ponto/motor_calculo_v2.py | 14 | 295-310 |
| ponto/propositor.py | 1 | 312-314 |
| ponto/services/cartorio.py | 1 | 319-320 |
| ponto/services/credito_parcial.py | 1 | 323-324 |
| ponto/services/dia_pago.py | 1 | 326-327 |
| ponto/services/fechamento.py | 5 | 337-345 |

A dona dos 30 sítios é **DIA-DA-BATIDA-JUIZ-UNICO** (`app/docs/BACKLOG.md:1925`). O corte vigente de 18/12 14:10 substituiu integralmente o das 14:05, que remetia os 14 sítios do motor ao v3 e os restantes às obras dos arquivos (`app/docs/CORTES.md:740-744`, `:751-757`). O novo corte autoriza os 14 sítios do motor exclusivamente para leitura do juiz existente, exige dívida zero e DIFF 10/11/12 antes de cada pouso que toque o motor. MOTOR-LE-O-TURNO tem escopo cruzado sobre motor e DiaPago (`app/docs/BACKLOG.md:2538`).

A diferença para os 48 do BACKLOG é histórica: a a32 baixou um dos 49 e as fatias seguintes avançaram (`app/docs/RELATO.md:10342`, `:10444`, `:10359`, `:10507`). A quantidade de 30 vem do código atual.

O selo `JuizTurnoContratoTest` cobra zero pendentes (`app/ponto/tests/test_contract_juiz_turno.py:66-84`). `ContractNoBatidaDateTest` exige coincidência exata entre sítios AST e registro, sem entradas novas ou obsoletas (`app/ponto/tests/test_contract_no_batida_date.py:431-437`), e célula vermelha enquanto houver dívida (`:600-606`). A edição futura do `verde=False` em `app/core/contratos_estruturais.py:229` depende de zerar efetivamente os `J`, manter ambos os registros coerentes e demonstrar a frase 20/20 (`app/docs/CORTES.md:753-756`).

A célula chamado já está verde pelo aval de 07/12 que levantou a condição LASTRO, com O168/O169 pousadas, listas vazias e prova registrada (`app/core/contratos_estruturais.py:265-275`). A E4B pousou em `dd003c450`, 06/12 15:50, com aprovação opus, inteira verde e deploy confirmado (`app/docs/RELATO.md:406-407`, `:427`, `:899`).

LASTRO está materializada no mapa explícito de faixas e na recusa `TipoSemFaixa` (`app/ponto/precedencia.py:48-84`, `:96-109`), com teste da tabela completa e da recusa (`app/ponto/tests/test_faixa_sem_default.py:24-45`). Pouso de 19/12 06:36 e execução da suite desse hash [nao verificado]. O workspace não contém metadados Git acessíveis [nao verificado por arquivo:linha].

## 19/12 06:40 · sessao 379e50cee9bd · - · - · origem=Ronald (tmux)

- `recalcular_fechamento_mes(mes, ano, empresa_id=..., colaborador_ids=[cid], somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True, retornar_objeto=True, propagar_falha=True, agora=...)` executa a apuração real sem gravar. `app/ponto/services/fechamento.py:648-653,746-753,991-998,1383-1389`.
- Os 26 campos numéricos encontram-se em `CAMPOS`, importável de `ponto.management.commands.aplicar_09_corte_b`. `app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/ponto/services/fechamento.py:2171-2175`.
- O observador deve chamar a implementação original de `apurar_por_fatia`, capturando `resultado`, `dias_cobertos` e `periodos_do_resultado(resultado)`. A data é `resultado.dia_da_jornada[id(periodo)]`. `app/ponto/services/fechamento.py:167-169,411-444`, `app/ponto/calculador/nucleo.py:367-405`, `app/ponto/motor_calculo_v2.py:289-313`.
- O universo da folha é menor que o universo potencial de batidas apuráveis. IDs explícitos apenas restringem a seleção. Ausências de linha devem ser contabilizadas como fora do universo da folha ou falha, conforme o caso. `app/ponto/services/fechamento.py:551-568,728-733,749-753`.
- `calcular_devido=True` deriva inclusive competências guardadas. `False` lê os mensais gravados nas guardadas e omite aqueles sem registro. Convém medir os dois retratos. `app/ponto/services/fechamento.py:792-810`.
- A grade canônica é `folha.export.grade_do_fechamento(fech)`, e `ponto.services.dia_pago.por_dia_da_grade(grade)` retorna os mapas de abono, previsto e realizado. `app/folha/export.py:329-339`, `app/ponto/services/dia_pago.py:399-435`.
- Eventos financeiros podem ser observados também por `folha.export.eventos_do_fechamento_da_competencia(fech)`. A função fornece eventos-horas, e faltas têm portas próprias. Valor efetivamente pago em moeda [nao verificado]. `app/folha/export.py:125,169,184,388-397,419-477`.
- Parte do cálculo ocorre antes do `try` individual e existe tratamento de falha de grade que produz campos `None`. Recomenda-se isolamento por savepoint e colaborador, ou lote limitado seguido de recuperação individual. `app/ponto/services/fechamento.py:991,1099,1360-1372,1573-1581`.

Execução na sombra e correspondência dos imports na MAIN [nao verificado].

## 19/12 06:34 · sessao abf7a6695bdc · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: vermelho | decisao C | proximo: corrigir a fixture e preservar o instante anterior da parcial na revalidacao pos-lavra | onde: app/chamados/reconciliador.py:1087-1101,1184-1198

## 1. Qual veto atuou

**Atuou o veto de protestos, em `reconciliador.py:1078-1082`.** A sonda x_11 demonstra a transformação ocorrida sob a trava.

| Campo | Antes da lavra | Depois da lavra |
|---|---|---|
| Protestos | `FURO_SEM_COBRANCA` | `[]` |
| Veredito | `furo` | `nunca_bateu` |
| Piso | Permitido | Permitido |
| Ausência | False | False |
| CVC | None | NUNCA_BATEU |

Fonte: `x_11_medida.txt:2-4`.

O CVC também vetaria, mas o retorno pela interseção vazia acontece antes de sua consulta. `app/chamados/reconciliador.py:1078-1104`.

A cadeia de escrita está identificada.

1. `_ctx_c2` encontra a célula sem lâmpadas e chama `julgar_celula`. `app/chamados/reconciliador.py:883-899`.
2. `julgar_celula` chama `julgar_colab`. `app/ponto/services/cartorio.py:2479-2485`.
3. O cartório procura a primeira batida não retratada da vida do colaborador. Sem nenhuma, entra no ramo da dívida de adesão. `app/ponto/services/cartorio.py:1417-1425`.
4. Esse ramo lavra `nunca_bateu` com `codigos=[]`. `app/ponto/services/cartorio.py:1513-1522`.
5. `CelulaDia.lavrar_veredito` delega ao escritor canônico, que substitui os protestos pelos códigos recebidos, ressalvada a decisão humana. `app/escala/models.py:1979-1989`, `app/ponto/portas/celula.py:1694-1730`.
6. `carimbar` persiste os campos lavrados juntamente com `julgada_em`. `app/ponto/portas/celula.py:1817-1838`.

A fixture do MORDE cria um colaborador sem batida anterior e declara artificialmente um furo cobrável. A lavra real corrige essa inconsistência. `app/chamados/tests/test_emissao_reemite_c2.py:32-47,63-72`.

## 2. O furo legítimo em produção

O conjunto cobrável contém exatamente `FURO_PARCIAL`, `FURO_SEM_COBRANCA` e `FURO_COM_COBRANCA_MORTA`. `app/ponto/services/furos_sem_cobranca.py:35`.

Para turno encerrado, previsão válida, marco exigível, depois da adoção, sem cobertura integral e sem cobrança que já explique o furo, o classificador produz os seguintes resultados.

| Caso | Veredito e protesto | Intersecta? |
|---|---|---|
| Dia inteiro sem batidas, sem chamado | `furo` / `FURO_SEM_COBRANCA` | Sim. `app/ponto/supra_juiz.py:364-424` |
| Dia inteiro sem batidas, cobrança antiga morta | `furo` / `FURO_COM_COBRANCA_MORTA` | Sim. `app/ponto/supra_juiz.py:412-424` |
| Saída ou volta de intervalo faltante, com realizado | `furo` / `FURO_PARCIAL` | Sim. `app/ponto/supra_juiz.py:468-478` |
| Saída sem entrada ou entrada sem saída, realizado zero | `furo` / `FURO_PARCIAL` | Sim. `app/ponto/supra_juiz.py:482-501` |
| Ponta sem par em dia fechado, realizada jornada inferior à prevista | `furo` / `FURO_PARCIAL` | Sim. `app/ponto/supra_juiz.py:74-76,343-356,431-432` |
| Órfã fora da tolerância com marco faltante exigível | `furo` / `FURO_PARCIAL`, podendo coexistir com protesto de discordância | Sim. `app/ponto/supra_juiz.py:433-478,555-586`, `app/escala/models.py:1769-1789` |
| Órfã espúria em dia cheio, sem furo devido | `discordante`, quando há protesto de batida órfã | Não. `app/docs/CORTES.md:686`, `app/ponto/supra_juiz.py:555-586` |

As classes que legitimamente saem do conjunto cobrável são estas.

| Veredito | Motivo |
|---|---|
| `nunca_bateu` | Dívida de adesão. `app/ponto/services/cartorio.py:1417-1425,1513-1522` |
| `furo` | `FURO_PRE_ADOCAO` ou `FURO_COM_REGUA_DEGENERADA`. `app/ponto/supra_juiz.py:387-406` |
| `indefinida` | Vínculo inválido, âncora indefinida, fase ausente ou parcial sem período. `app/ponto/supra_juiz.py:392-411,433-442` |
| `concorde` | Ausência de protestos após aplicação das precedências. `app/escala/models.py:1782-1789` |
| `cobrado` | Fio vivo de chamado que ainda protesta pelo dia. `app/ponto/services/cartorio.py:1756-1781` |
| `coberta`, `cobranca_indevida`, `fato_em_ausencia` | Cobertura, cobrança sem furo ou fato dentro da ausência. `app/ponto/supra_juiz.py:450-456,509-550,595-598` |

**Resultado da leitura:** os ramos normais de furo devido e descoberto preservam a interseção. Existe, porém, diferença temporal no veto da parcial, descrita no item 4, mesmo quando a interseção permanece válida. `app/ponto/supra_juiz.py:364-501`, `app/chamados/reconciliador.py:1093-1101`.

Duas ressalvas ao universo:

- A segunda passada do cartório pode retirar o protesto porque a própria lavra criou a cobrança. A c11 então reclassifica B, permitindo costura no vivo ou aplicando D1. `app/ponto/services/cartorio.py:1175-1208`, `app/chamados/reconciliador.py:1192-1198`.
- O cartório conta fios vivos de chamados do dia, enquanto D1 exige também atendimento ao motivo. A equivalência universal sobre estados legados do acervo permanece [nao verificado]. `app/ponto/services/cartorio.py:133-158,1617-1622`, `app/chamados/reconciliador.py:1152-1162`.

A existência em produção de cobrança devida perdida pela c11, sua incidência e a execução equivalente na main estão [nao verificado].

## 3. Qual veredito prevalece pela lei

**Se a lavra válida absolveu o dia, o C2 deve recusar a emissão.**

- L-061 determina que o consumidor leia a lâmpada. `app/docs/LEIS.md:97`.
- L-099 exige coerência determinística entre os consumidores do mesmo dado. `app/docs/LEIS.md:124`.
- O comentário de 23/10 estabelece expressamente que o C2 só cobra aquilo que a emissão cobra, exigindo protesto cobrável. `app/chamados/reconciliador.py:1068-1082`.
- O corte de 31/10 estabelece a leitura da ata deste julgamento como autoridade. `app/docs/CORTES.md:547`, `app/ponto/services/cartorio.py:69-87`.

O comentário sobre falha na nomeação do marco protege a emissão quando a nomeação falha. A sonda demonstrou uma lavra concluída que modificou o veredito. `app/chamados/reconciliador.py:892-907`, `x_11_medida.txt:3-4`.

Há lei suficiente para conservar o veto pós-lavra.

## 4. Quais vetos podem mudar sob C

| Veto | Escritor e possibilidade de mudança |
|---|---|
| Piso | Empresa. Pode mudar independentemente de C. `app/ponto/services/cartorio.py:366-380`, `app/colaboradores/services/estrutura.py:18-22` |
| Isenção | Cadastro do colaborador, cuja atualização disputa a mesma linha travada. `app/core/constants.py:13-18`, `app/chamados/models.py:3302-3306` |
| Ausência | A porta ordinária adquire C. A lavra grava sua referência na célula. `app/ponto/services/ausencia.py:75-105,466-478`, `app/ponto/portas/celula.py:1817-1838` |
| Protestos | **A própria lavra altera.** `app/ponto/portas/celula.py:1694-1730` |
| Parcial | **A própria lavra altera** ata e `julgada_em`. `app/ponto/portas/celula.py:1817-1838` |
| CVC | **A própria lavra altera** o veredito consultado pelo veto. `app/ponto/marcos.py:166-213` |
| Régua | Template, vínculo e escore possuem escritores independentes. O chamado de cadastro produzido pelo emissor é consequência da régua. `app/escala/regua_defesa.py:35-79,552-561`, `app/colaboradores/services/vinculo.py:1104-1122` |

Existem ainda escritores independentes de C no catálogo de ausências, nos templates compartilhados e na regeneração quando inexiste cobrança viva no recorte. Portanto, C por si só não certifica estabilidade conjunta dos sete vetos. `app/ponto/services/ausencia.py:1974-1988`, `app/escala/services/cadastro_tipo.py:309-330`, `app/ponto/portas/celula.py:263-282`.

### Achado COBPARC v7

**Sim, a releitura pós-lavra pode confundir o julgamento deste ato com o anterior.**

1. `julgar_colab` fotografa o julgamento anterior e o relógio antes do corpo. `app/ponto/services/cartorio.py:1105-1113`.
2. `carimbar` grava o novo `julgada_em`. `app/ponto/portas/celula.py:1829-1838`.
3. Ao sair, `julgar_colab` restaura seu contexto temporal. `app/ponto/services/cartorio.py:1263-1266`.
4. Se o C2 iniciou a lavra fora desse contexto, `_ja_c2` passa a devolver o carimbo recém-gravado. `app/ponto/services/cartorio.py:90-108`, `app/chamados/reconciliador.py:1093-1101`.
5. A consulta de fato novo usa o intervalo posterior a esse carimbo. A parcial com período que deveria emitir por fato novo pode virar somente lista. `app/ponto/services/cartorio.py:383-421,450-455`.

Isso contraria o corte JUIZ-PERIODO-DA-PARCIAL, que determina emissão por fato novo. `app/docs/CORTES.md:510`.

O RED existente monta uma ata pronta e instala manualmente o contexto temporal do julgamento. Falta exercitar a saída da lavra iniciada pelo próprio C2. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`.

Quando a lavra já tornou B vivo, esse veto é dispensado pela costura. A incidência de cobrança efetivamente perdida com B ainda encerrado está [nao verificado]. `app/chamados/reconciliador.py:1192-1198`.

## 5. Decisão C para a c12

Manter a revalidação integral da c11 e corrigir dois pontos.

- **Fixture.** Dar adesão real ao colaborador do MORDE com batidas aprovadas anteriores ao dia testado. Conservar o furo de 22/10, a tentativa de lavra e a asserção original da linha 72. Acrescentar testemunha de que o destino está vivo. `app/chamados/tests/test_emissao_reemite_c2.py:63-72,105-124`.
- **Instante da parcial.** Entregar à revalidação posterior a ata atual e o par `(julgada_antes, agora)` da lavra pertinente, incluindo `None` como primeiro julgamento válido. Aproveitar a leitura já feita em `_ctx_c2` e o instantâneo existente no cartório. A referência precisa corresponder ao julgamento efetivamente iniciado, inclusive perante tentativa que falha. O predicado continua sendo `parcial_so_lista`. `app/chamados/reconciliador.py:883-900,1087-1101`, `app/ponto/services/cartorio.py:1105-1113,424-455`.

A opção B permitiria conservar uma autorização sobre protestos que a própria lavra acabou de invalidar. A opção A isolada deixaria a regressão temporal da parcial aberta. `app/chamados/reconciliador.py:1078-1082,1093-1101,1184-1198`.

### REDs e mutantes

| RED | Mutante que deve morrer |
|---|---|
| B encerrado nas duas leituras, piso muda. | Suprimir a revalidação sob C. `app/chamados/tests/test_emissao_reemite_c2.py:586-607` |
| B encerrado nas duas leituras, ausência integral nasce. | Conservar autorização anterior à trava. `app/chamados/tests/test_emissao_reemite_c2.py:608-628` |
| Veto muda durante a tentativa de lavra, com sucesso ou falha. | Suprimir revalidação posterior. `app/chamados/tests/test_emissao_reemite_c2.py:637-685` |
| Erro SQL real na releitura posterior, mantendo aprovação e batida. | Retirar o savepoint de `app/chamados/reconciliador.py:1191`. RED existente em `app/chamados/tests/test_emissao_reemite_c2.py:687-770`. |
| **Novo —** fotografia antiga cobrável, lavra real conclui `concorde`, sem interseção e sem CVC. Exigir zero nascimento C2. | Dispensar exclusivamente o protesto pós-lavra. `app/chamados/reconciliador.py:1078-1082,1194-1196` |
| **Novo —** primeiro julgamento de parcial declarada, e segundo cenário com fato novo desde julgamento anterior. Ata ausente força lavra. Manter B ainda sem emissão interna para exercitar o C2 e exigir destino vivo. | Restaurar a leitura do `julgada_em` recém-gravado como anterior. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`, `app/chamados/reconciliador.py:1093-1101` |

O último RED precisa observar a lavra e o escritor reais, controlando somente a emissão interna do cartório para alcançar a revalidação de C2. Controles de parcial sem fato novo e sem período declarado devem continuar recusando. `app/ponto/services/cartorio.py:2093-2112,2147-2156,450-455`.

### Tetos

| Teto | Conta proposta da c12 |
|---|---|
| **224** | Delta estático zero na costura estável. O transporte do instante utiliza dados já lidos. Nenhuma consulta ou savepoint novo nesse caminho. `app/chamados/reconciliador.py:883-899,1166-1191`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291,501-534` |
| **32** | Delta estático zero na recusa barata, que permanece anterior à tentativa de lavra. `app/chamados/reconciliador.py:1139-1144`, `app/ponto/tests/test_selo_chokepoint_escrita.py:296,404-414` |

Totais efetivos, REDs da c12, mutantes e suíte integral [nao verificado]. Conserva-se o portão de mutantes definido em `app/docs/CORTES.md:720`.

**Conclusão:** a falha observada é explicada pela fixture incoerente. A c12 deve também fechar a referência temporal da parcial, mantendo os vetos atuais, D1 e o isolamento SQL. `app/chamados/tests/test_emissao_reemite_c2.py:63-72`, `app/chamados/reconciliador.py:1087-1101,1184-1198`.

## 19/12 06:33 · sessao 21c8433f0a5f · - · - · origem=Ronald (tmux)

**Q1 — veto de protesto.** A sonda x_11 registra `FURO_SEM_COBRANCA → []` e `furo → nunca_bateu`. O primeiro retorno verdadeiro é a interseção vazia em `app/chamados/reconciliador.py:1078-1082`. O veto de célula `NUNCA_BATEU` também seria verdadeiro, mas aparece posteriormente em `:1102-1106`.

A fixture cria colaborador e vínculo sem nenhuma batida, gerando artificialmente protesto de furo sem ata. `app/chamados/tests/test_emissao_reemite_c2.py:32-47,63-72`.

Cadeia de escrita:

- `_ctx_c2` chama `julgar_celula` na ausência de lâmpadas. `app/chamados/reconciliador.py:883-899`.
- `julgar_celula` delega a `julgar_colab`. `app/ponto/services/cartorio.py:2479-2485`.
- Adoção é a data da primeira batida não retratada. Sem adoção, a dívida pertence à adesão e sai por ramo próprio. `app/ponto/services/cartorio.py:1417-1425`.
- O ramo grava `nunca_bateu`, `codigos=[]`, ata e carimbo. `app/ponto/services/cartorio.py:1513-1516,1541-1546`.
- `CelulaDia.lavrar_veredito` delega à porta, que substitui protestos e veredito. Decisão humana preserva ambos. `app/escala/models.py:1979-1989`, `app/ponto/portas/celula.py:1694-1703,1724-1738,1817-1838,1557-1566`.

**Q2 — classificação do furo devido.**

| Caso | Veredito e protesto |
|---|---|
| Dia inteiro exigível, encerrado, sem batidas nem fio, após adoção, cadastro válido | `furo`, `FURO_SEM_COBRANCA` ou `FURO_COM_COBRANCA_MORTA`. `app/ponto/supra_juiz.py:364-424` |
| Intervalo apagado, inclusive realizado maior ou igual ao previsto | `furo`, `FURO_PARCIAL`. `app/ponto/supra_juiz.py:468-478,509-522` |
| Saída sem entrada ou entrada sem saída, realizado zero | `furo`, `FURO_PARCIAL`. `app/ponto/supra_juiz.py:489-501` |
| Extremidade especial sem par | `furo`, `FURO_PARCIAL`. `app/ponto/supra_juiz.py:343-356,431-432`, `app/ponto/services/cartorio.py:833-842` |
| Órfã e marco efetivamente faltante | `FURO_PARCIAL` pode coexistir com `BATIDA_ORFA_FORA_TOLERANCIA`. O veredito de furo tem precedência. `app/ponto/supra_juiz.py:468-478,565-586`, `app/escala/models.py:1769-1790` |
| Discordância apenas de pareamento, sem marco devido | `discordante`, sem protesto cobrável. `app/ponto/supra_juiz.py:555-586`, `app/escala/models.py:1774` |

Os três protestos de furo devido pertencem a `PROTESTOS_QUE_COBRAM`. `app/ponto/services/furos_sem_cobranca.py:35`.

A releitura O222 pode retirar o protesto após criação de cobrança pelo próprio ato, produzindo `cobrado` quando existe fio vivo. `app/ponto/services/cartorio.py:1175-1208,1756-1781`. A c11 reclassifica B e dispõe de D1 nessa hipótese. `app/chamados/reconciliador.py:1192-1198`.

Chamados de outros dias fortes não entram no universo da classificação deste dia. `app/ponto/services/cartorio.py:133-158,1585-1587`. As categorias canônicas de turno cobrem os quatro motivos. `app/chamados/models.py:4624-4661`, `app/chamados/juizes.py:2443-2454`.

A classificação conta qualquer fio vivo dos chamados de furo daquele dia. A existência de fio indevidamente costurado ou categoria legada fora do mapa poderia criar diferença em relação ao C2, cujo D1 exige motivo atendido. Incidência e realizabilidade desse estado em produção [nao verificado]. `app/ponto/services/cartorio.py:1617-1622`, `app/chamados/reconciliador.py:1152-1162`.

**Proposta:** corrigir o MORDE com adoção anterior comprovada, duas lâmpadas apagadas e assertiva adicional da origem `reconciliador_c2`, preservando a assertiva antiga. Selar separadamente a tentativa de lavra real com B ausente. `app/chamados/tests/test_emissao_reemite_c2.py:63-72,273-289`.

Para a parcial, conservar a ata atualizada junto ao instante anterior à tentativa. Usar a nova `julgada_em` depois do retorno de uma lavra independente transforma primeiro julgamento em julgamento sem fato novo. Preservar apenas o booleano anterior também perderia uma parcial sem período descoberta na lavra. `app/ponto/services/cartorio.py:424-455,1105-1112,1263-1266`. Execução dos REDs e incidência produtiva [nao verificado].

## 19/12 06:33 · sessao 33febc155d41 · - · - · origem=Ronald (tmux)

**Q4 — a lavra modifica três dos sete vetos do C2.**

| Veto | Fonte e possibilidade de mudança |
|---|---|
| Piso | Competência calculada pela Empresa. Escritor independente de C. `app/ponto/services/cartorio.py:366-380`, `app/colaboradores/services/estrutura.py:18-22`. |
| Isenção | Flag do próprio colaborador. A escrita fica serializada pela trava de sua linha. `app/core/constants.py:13-18`, `app/colaboradores/views.py:183-184`, `app/chamados/models.py:3302-3306`. |
| Ausência | Ausência vencedora não rejeitada. A porta ordinária toma C. A lavra grava somente sua FK na célula. `app/chamados/services/materializacao.py:60-85`, `app/ponto/services/ausencia.py:75-105,466-478`, `app/ponto/portas/celula.py:1817-1839`. |
| Protestos | A própria lavra pode alterá-los. `app/ponto/services/cartorio.py:1019-1026`. |
| Parcial | A própria lavra altera ata e `julgada_em`, ambos insumos do veto. `app/chamados/reconciliador.py:1087-1101`, `app/ponto/portas/celula.py:1817-1839`. |
| CVC | A própria lavra pode alterar o veredito. `app/ponto/marcos.py:166-213`, `app/ponto/services/cartorio.py:1019-1026`. |
| Régua | Template, vínculo e escore. A lavra pode criar aviso de cadastro, mas o aviso não altera o escore. `app/ponto/services/furos_vetados.py:21-46`, `app/escala/regua_defesa.py:35-79,552-561,639-643`. |

O escore é escrito pela avaliação do termômetro, pela corroboração humana ou por seu desfazimento. A porta de gravação atualiza o vínculo sem adquirir C. `app/escala/regua_defesa.py:645-768`, `app/escala/management/commands/termometro_regua.py:41-44`, `app/colaboradores/services/vinculo.py:1104-1122`.

Há também escritores independentes de C no catálogo de tipos de ausência, nos templates compartilhados e na regeneração quando inexiste cobrança viva no recorte. `app/ponto/services/ausencia.py:1974-1988`, `app/escala/services/cadastro_tipo.py:309-330`, `app/ponto/portas/celula.py:263-282`.

**COBPARC:** o risco temporal existe. O C2 iniciado fora do cartório chama a lavra unitária. Esta captura o julgamento anterior e restaura o contexto temporal ao retornar. A releitura seguinte pelo C2 usa então o `julgada_em` recém-gravado como anterior, podendo converter um fato novo em lista sem emissão. `app/chamados/reconciliador.py:883-897,1093-1101`, `app/ponto/services/cartorio.py:90-109,424-455,1105-1113,1263-1266`.

O RED vigente cobre o C2 dentro do contexto temporal do cartório com ata já lavrada. O caminho que inicia e retorna da própria lavra precisa de RED específico. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`.

A cura proposta preserva o julgamento anterior à tentativa, inclusive `None`, e o relógio pertinente, reaplicando o mesmo predicado sobre a ata atual. Preserva também reclassificação, D1 e savepoint. `app/chamados/reconciliador.py:883-897,1187-1198`, `app/ponto/services/cartorio.py:424-455`.

Execução dos REDs propostos, incidência em produção e conta efetiva de consultas [nao verificado].

## 19/12 06:32 · sessao 7aa7a8f8f693 · - · - · origem=Ronald (tmux)

**Q3 — Prevalece o julgamento válido da lavra atual.**

- L-061 manda o consumidor ler a lâmpada. L-099 exige coerência entre os consumidores do mesmo dado. `app/docs/LEIS.md:97,124`.
- O comentário de 23/10 estabelece que o C2 só cobra o que a emissão cobra, exigindo protesto cobrável. `app/chamados/reconciliador.py:1068-1082`.
- O corte de 31/10 expressamente manda consultar a ata deste julgamento. A exposição da ata e do veredito em curso foi criada precisamente porque consultar o julgamento anterior gerava decisões erradas. `app/docs/CORTES.md:547`, `app/ponto/services/cartorio.py:69-87`.
- O comentário de falha na nomeação do marco protege a cobrança quando a tentativa falha. A sonda demonstrou julgamento novo que concluiu `nunca_bateu`, hipótese distinta. `app/chamados/reconciliador.py:892-907`, anexo x_11.

**Q4 — Existe uma regressão temporal potencial na parcial.**

A lei JUIZ-PERIODO-DA-PARCIAL determina que ausência parcial declarada com fato novo emite. Sem fato novo, vai à lista. Ausência parcial sem período permanece na lista. `app/docs/CORTES.md:506,510`, `app/ponto/services/cartorio.py:424-455`.

A cadeia causal é demonstrável:

1. `julgar_colab` captura o julgamento anterior e o relógio antes do corpo. `app/ponto/services/cartorio.py:1105-1113`.
2. A emissão interna consulta essa referência temporal. `app/ponto/services/cartorio.py:2076-2077,2093-2112,2147-2156`.
3. O escritor grava a ata atual e `julgada_em=agora`. `app/ponto/services/cartorio.py:2183-2215`, `app/ponto/portas/celula.py:1817-1838`.
4. Ao retornar, o cartório restaura o contexto anterior. Fora de julgamento, os leitores devolvem o carimbo persistido e `agora=None`. `app/ponto/services/cartorio.py:90-108,1263-1266,2481-2485`.
5. O C2 pergunta novamente pela parcial, usando esse carimbo recém-gravado como limite inferior estrito da busca de fatos novos. `app/chamados/reconciliador.py:1093-1101,1184-1198`, `app/ponto/services/cartorio.py:383-421,450-455`.

Logo, a releitura pode produzir `PARCIAL_SO_LISTA` após a própria lavra mesmo quando existia fato novo no início dela. Se a lavra já tornou B vivo, a costura dispensa esse veto. A incidência efetiva de cobrança devida perdida quando B permanece encerrado está [nao verificado]. `app/chamados/reconciliador.py:1192-1198`.

O selo COBPARC v7 atual monta a ata pronta e o contexto temporal manualmente. Ele assegura o instante anterior dentro do ato, mas a chamada que relavra e retorna ao C2 precisa de RED próprio. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`.

**Decisão C.** Preservar a revalidação da fotografia atual, corrigir a fixture incoerente e fazer a parcial pós-lavra receber a ata atual com os instantes próprios daquela lavra, conservando `parcial_so_lista` como predicado único. RED com parcial declarada e fato novo ou primeiro julgamento, sem cobrança viva após a lavra, exigindo emissão e destino. Controles sem fato novo e sem período exigem recusa. Mutante restaura a leitura do carimbo recém-gravado como julgamento anterior. Execução e custo [nao verificado]. `app/chamados/reconciliador.py:884-900,1083-1101,1184-1198`, `app/ponto/services/cartorio.py:424-455,1105-1113`.

## 19/12 06:25 · sessao 5564cc39d188 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes, tetos 224/32 e suite | onde: app/chamados/reconciliador.py:1166-1198

## 1. Cura entregue

- **D1 — Autorização atualizada.** Todo nascimento ou renascimento passa pelos vetos sob a trava do Colaborador, inclusive quando B permanece encerrado nas duas leituras. A tentativa de lavra exige nova classificação e autorização. `app/chamados/reconciliador.py:1166-1198`.
- **D2 — Dono atualizado.** As autorizações empregam uma leitura atualizada de Colaborador e Empresa. `app/chamados/reconciliador.py:1042-1051,1123-1138`.
- **D3 — Isolamento.** A releitura posterior à tentativa de lavra recebe savepoint no ramo da costura previamente travada. Os demais ramos já possuem atomic envolvente. `app/chamados/reconciliador.py:1166-1198`.
- **D6 — Cobrança viva e sentido inverso.** A classificação pelos estados vigentes, a consulta C8 e a chave forte continuam presentes. `app/chamados/reconciliador.py:1146-1176`.

O nascimento e o renascimento continuam pela porta `ChamadoColaborador.abrir`. Juízes novos: **0**. `app/chamados/reconciliador.py:1199`, `app/chamados/models.py:998-1024`.

### Atualidade do memo por leitura

| Leitura | Situação do memo | Tratamento |
|---|---|---|
| Primeira, sem C | Instância recebida pode estar velha | Recusa preliminar |
| Primeira, com C | A aquisição pode possuir memo anterior | Uma consulta conjunta de dono e estado de B |
| Depois de adquirir C | A aquisição nova possui estampa própria | Nova leitura do dono para autorizar a emissão |
| Depois da tentativa de lavra | A mesma estampa pode conservar o dono anterior à alteração | Nova leitura de Colaborador e Empresa |

`app/chamados/services/trava_do_colaborador.py:65-84,103-145`, `app/chamados/reconciliador.py:1042-1051,1123-1139,1170-1198`.

Preservei também a leitura única da parcial dentro do ato do cartório. Quando o relógio desse ato está definido e C ainda precisa ser adquirida, a consulta da parcial ocorre na autorização sob C. Essa escolha preserva a asserção existente de COBPARC v7. `app/chamados/reconciliador.py:1093-1102`, `app/ponto/tests/test_cobparc7_instante_do_ato.py:63-91`. Execução [nao verificado].

### D5 — Limite

Os escritores de Empresa e de régua podem alterar seus insumos independentemente da trava do Colaborador. A janela entre a última autorização e `abrir` permanece possível nesses casos. `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1104-1122`.

Incidência efetiva em produção [nao verificado].

## 2. Conta de consultas

Conta estática local do C2:

- **V** — consultas dos sete vetos de emissão, conforme os predicados alcançados.
- **G** — consultas dos vetos comuns à costura.
- **Q** — C8 e eventual consulta das demais cobranças, de uma a duas consultas.
- **A** — preparação do contexto, porta `abrir` e costura.

`app/chamados/reconciliador.py:1042-1116,1146-1243`.

| Caminho sem tentativa de lavra | Conta local | Delta sobre c10 |
|---|---:|---:|
| Recusa barata por protesto | Mesmo prefixo de consulta | 0 |
| B vivo, C previamente adquirida | 1 + G + A | 0 |
| B continua vivo, C adquirida pelo C2 | 1 + G + 4 + A | 0 |
| Emissão, C previamente adquirida | 1 + V + 2 + Q + A | 0 |
| B permanece encerrado, C adquirida pelo C2 | 1 + V + 4 + 1 + V + Q + A | +1 + V |
| B vivo passa a encerrado durante a espera | 1 + G + 4 + 1 + V + Q + A | Até +1 |
| B encerrado passa a vivo durante a espera | 1 + V + 4 + A | 0 |

Os quatro custos da aquisição são a consulta da trava, a releitura de B e o par transacional. O `+1` da autorização renovada corresponde à leitura do dono com Empresa. A eventual consulta anterior da Empresa por atributo não está incluída em V. `app/chamados/models.py:3301-3306`, `app/chamados/reconciliador.py:1042-1051,1166-1176`.

### Depois da tentativa de lavra

| Caminho | Custo local da etapa posterior |
|---|---:|
| Costura previamente travada, B continua vivo | 1 releitura + 2 comandos de savepoint |
| Costura previamente travada, B passa a encerrado | 1 releitura + 2 comandos de savepoint + 1 dono + V + Q |
| Emissão ou aquisição de C pelo C2 | 1 releitura e, se B estiver encerrado, 1 dono + V + Q |
| Erro SQL no ramo previamente travado | SAVEPOINT, ROLLBACK TO SAVEPOINT e RELEASE |

`app/chamados/reconciliador.py:1187-1198`.

**Teto 224.** A costura estável previamente travada conserva uma consulta inicial e zero savepoints adicionais. Permanece a economia de uma consulta de protestos em relação à referência histórica. `app/chamados/reconciliador.py:1078-1083,1123-1138,1166-1198`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291,512-534`.

**Teto 32.** A recusa barata permanece anterior à aquisição de C, à cerca, à revalidação e ao savepoint novo. Delta estático zero nesse recorte. `app/chamados/reconciliador.py:1078-1083,1139-1144`, `app/ponto/tests/test_selo_chokepoint_escrita.py:296,404-414`.

Totais efetivos dos dois tetos e contador de `on_commit` [nao verificado].

## 3. RED-CERTO

| Teste acrescentado | Resultado exigido | Mutante | [nao verificado]
|---|---|---|
| Encerrado nas duas leituras, corte alterado de 21 para 28 | Recusa e zero renascimentos | M1 |
| Encerrado nas duas leituras, ausência integral aguardando decisão | Recusa e zero renascimentos | M1 |
| Encerrado nas duas leituras com autorização vigente | Renascimento e costura | Controle |
| Veto alterado durante lavra | Recusa antes de `abrir` | M2 |
| Veto alterado durante tentativa de lavra que falha | Recusa antes de `abrir` | M2 |
| SQL real `SELECT 1/0` na releitura posterior à lavra | Transação utilizável, aprovação e batida persistidas | M3 |

`app/chamados/tests/test_emissao_reemite_c2.py:586,608,629,637,681,684,687`.

Os dois primeiros REDs utilizam o intercalador existente com espera PostgreSQL comprovada por `pg_blocking_pids`. O teste de SQL percorre a aprovação real, injeta a falha na primeira consulta posterior ao contexto e exige `INTRANS` quando a exceção chega ao tratador do reate. `app/chamados/tests/test_emissao_reemite_c2.py:327-384,687-768`.

Execução dos REDs, motivo observado de falha e morte dos mutantes [nao verificado].

## 4. Mutantes sobre a entrega

### M1 — Suprime a revalidação de B encerrado nas duas leituras

Devem morrer os testes de piso e de ausência integral, pela autorização vencida. `app/chamados/tests/test_emissao_reemite_c2.py:586,608`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1136,6 +1136,7 @@
     else:
         _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
         _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
+        _encerrado_na_primeira = _ex is not None and _ex.status_local in ENCERRADOS
     if _vetada(_costura_no_vivo, antes_da_trava=not _ja_travado):
         return False
     if not _decidir(_NASC, 'EMITIR').permitido:
@@ -1170,7 +1171,9 @@
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
             _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
         if not _costura_no_vivo:
-            if not _ja_travado and _vetada(False, reler_dono=True):
+            if (not _ja_travado
+                    and not (_encerrado_na_primeira and _ex is not None and _ex.status_local in ENCERRADOS)
+                    and _vetada(False, reler_dono=True)):
                 return False
             if _outra_cobranca_responde():
                 return False
```

### M2 — Suprime a revalidação posterior à tentativa de lavra

Devem morrer os dois REDs da lavra, inclusive o que provoca `RuntimeError` depois de alterar o veto. `app/chamados/tests/test_emissao_reemite_c2.py:637-685`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1192,8 +1192,6 @@
                 _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
                 _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
                 if not _costura_no_vivo:
-                    if _vetada(False, reler_dono=True):
-                        return False
                     if _outra_cobranca_responde():
                         return False
         ch_novo, _cr = ChamadoColaborador.abrir(
```

### M3 — Retira o savepoint posterior à lavra

Deve morrer o RED de SQL real, pela conexão em `INERROR` quando a exceção chega ao reate. `app/chamados/tests/test_emissao_reemite_c2.py:736-768`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1188,7 +1188,7 @@
             # No ramo pretravado da costura, o reate pode capturar um erro SQL
             # aqui. Desfaz o savepoint antes de devolver o erro a transacao da
             # batida; nos demais ramos o atomic externo ja protege este SQL.
-            with transaction.atomic() if _costura_pretravada else nullcontext():
+            with nullcontext():
                 _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
                 _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
                 if not _costura_no_vivo:
```

Os três textos mutantes compilam em memória. Execução [nao verificado].

## 5. Conferências realizadas

- HEAD conferido em `8fc63937bc8eb3b1896e6d2d931362fb4ad66644`.
- Diff restrito aos três arquivos autorizados. `git diff --check` sem ocorrências.
- Compilação em memória dos três arquivos concluída.
- Selo de memória com **2 testes aprovados**, após adequação do dublê da leitura do dono. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-123`.
- Asserções existentes preservadas no diff. `app/chamados/tests/test_emissao_reemite_c2.py:49-585`.

Django, PostgreSQL, RED-CERTO, R1–R4, mutantes executados, tetos medidos e suíte integral [nao verificado]. A certificação permanece com Code e opus. [nao verificado]

**LEI-AKITA** — origem=`app/chamados/reconciliador.py:955`, testemunha=vetos lidos sob C em `:1139,1173,1195`, RED=`app/chamados/tests/test_emissao_reemite_c2.py:586,608`, quem-mais-le=batida, emissão e encerramento de filho (`app/ponto/signals.py:245`, `app/chamados/services/disputa_emissao.py:704-720`, `app/chamados/signals.py:397-403`), juízes novos=0, padrão=escritor único.

## 19/12 06:10 · sessao 768de75e3235 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 2 | proximo: executar a medida na sessão sombra/leitor | onde: app/ponto/juiz_batida.py:255-322,337-356

```python
import sys

sys.dont_write_bytecode = True

import logging
import traceback

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch

logging.disable(logging.CRITICAL)

ALVOS = ((2026, 10), (2026, 11), (2026, 12))
AGORA = datetime.fromisoformat("2026-12-19T02:00:00-03:00")

ZERO = Decimal(0)
EPS = Decimal("0.0000001")

GRUPOS_M2 = (
    "M2A/fixo",
    "M2A/duracao",
    "M2B",
    "M2C/False",
    "M2C/True",
)


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def numero(v):
    if isinstance(v, bool):
        raise TypeError()
    n = Decimal(str(v))
    if not n.is_finite():
        raise ValueError()
    return n


def minutos(v):
    return format(round(v, 6), "f")


def iguais(a, b):
    return all(abs(x - y) <= EPS for x, y in zip(a, b))


def colabs(chaves):
    return len({k[1] for k in chaves})


def erros_limpos(erro):
    vistos = set()
    while erro is not None and id(erro) not in vistos:
        vistos.add(id(erro))
        quadros = traceback.extract_tb(erro.__traceback__)
        local = (
            f"{quadros[-1].filename}:{quadros[-1].lineno}"
            if quadros else "[nao verificado]"
        )
        yield type(erro).__name__, local
        erro = erro.__cause__


class Relatorio:
    def __init__(self):
        self.c = Counter()
        self.erros = Counter()
        self.oficiais = set()
        self.apurados = set()
        self.dias = {}
        self.trilha = None

    def erro(self, exc):
        self.erros.update(erros_limpos(exc))

    def casos_m2(self, nomes):
        return {
            k: [g for nome, g in d.m2.items() if nome in nomes]
            for k, d in self.dias.items()
            if any(nome in nomes for nome in d.m2)
        }

    def tipos_m2(self, nomes):
        casos = self.casos_m2(nomes)
        return {
            tid
            for grupos in casos.values()
            for grupo in grupos
            for tid in grupo.tipos
        }

    def imprimir_m1(self):
        universo = {
            k: d for k, d in self.dias.items() if d.m1
        }

        print(
            "M1_UNIVERSO",
            "dias", len(universo),
            "colabs", colabs(universo),
            "envelopes", sum(len(d.m1) for d in universo.values()),
        )

        for nome, predicado in (
            (
                "M1_INCOMPATIVEL",
                lambda d: any(x.impossivel for x in d.m1),
            ),
            (
                "M1_AB_DIFERE",
                lambda d: any(x.difere is True for x in d.m1),
            ),
        ):
            casos = {
                k: d for k, d in universo.items() if predicado(d)
            }

            deltas = [
                x.delta
                for d in casos.values()
                for x in d.m1
                if x.delta is not None
            ]

            totais = [
                sum((v[i] for v in deltas), ZERO)
                for i in range(3)
            ]

            print(
                nome,
                "dias", len(casos),
                "colabs", colabs(casos),
                "B-A_base", minutos(totais[0]),
                "B-A_cauda", minutos(totais[1]),
                "B-A_noturno_relogio", minutos(totais[2]),
                "dias_HE_paga_positiva",
                sum(d.he is True for d in casos.values()),
                "dias_HE_indeterminada",
                sum(d.he is None for d in casos.values()),
                "dias_delta_parcial",
                sum(
                    any(x.delta is None for x in d.m1)
                    for d in casos.values()
                ),
            )

        # Uma identidade de dia, ainda que existam vários envelopes.
        # Exige concordância com a leitura em TODOS os envelopes do dia.
        classificadas = defaultdict(lambda: defaultdict(list))

        for (emp, cid, dia), d in universo.items():
            if any(x.delta is None for x in d.m1):
                classe = "indeterminada"
            else:
                a = all(x.a for x in d.m1)
                b = all(x.b for x in d.m1)

                classe = {
                    (True, False): "A",
                    (False, True): "B",
                    (True, True): "ambas",
                    (False, False): "nenhuma",
                }[(a, b)]

            impossivel = int(any(x.impossivel for x in d.m1))

            if any(x.difere is True for x in d.m1):
                difere = 1
            elif any(x.difere is None for x in d.m1):
                difere = -1
            else:
                difere = 0

            chave = (classe, impossivel, difere, d.dono)

            classificadas[chave][emp, cid].append(
                int(dia.strftime("%Y%m%d"))
            )

        for (classe, imp, dif, dono), grupos in sorted(
            classificadas.items()
        ):
            ids = [
                (emp, cid, sorted(dias))
                for (emp, cid), dias in sorted(grupos.items())
            ]

            print(
                "M1_F11", classe,
                "incompativel", imp,
                "AB_difere", dif,
                "dono", dono,
                "dias", sum(len(x[2]) for x in ids),
                "ids", ids,
            )

    def imprimir_m2(self):
        for nome in GRUPOS_M2:
            casos = {
                k: d.m2[nome]
                for k, d in self.dias.items()
                if nome in d.m2
            }

            m = sum((g.m for g in casos.values()), ZERO)
            n = sum((g.n for g in casos.values()), ZERO)

            linha = [
                nome,
                "dias", len(casos),
                "colabs", colabs(casos),
            ]

            if nome.startswith("M2A/"):
                linha += [
                    "delta_trabalhado_literal", minutos(m),
                    "delta_indenizacao_literal", minutos(n),
                ]

            elif nome == "M2B":
                linha += [
                    "deficit_f11", minutos(m),
                ]

            else:
                positivos = {
                    k for k, g in casos.items() if g.m > ZERO
                }

                linha += [
                    "intra_historica", minutos(m),
                    "dias_intra_positiva", len(positivos),
                    "colabs_intra_positiva", colabs(positivos),
                    "dias_com_multiplas_pausas",
                    sum(g.multipla for g in casos.values()),
                ]

            print(*linha)

        for nome, grupos, flag in (
            ("M2_TIPO_A", ("M2A/fixo", "M2A/duracao"), True),
            ("M2_TIPO_B", ("M2B",), False),
        ):
            tipos = self.tipos_m2(grupos)
            casos = self.casos_m2(grupos)

            linha = [
                nome,
                "tipos", len(tipos),
                "ids", sorted(tipos),
                "dias_sem_tipo",
                sum(
                    any(g.sem_tipo for g in gs)
                    for gs in casos.values()
                ),
            ]

            if self.trilha is None:
                linha += [
                    "trilha_indeterminada", len(tipos),
                ]
            else:
                com = {
                    tid for tid in tipos
                    if self.trilha.get(tid) is flag
                }

                sem = tipos - com

                linha += [
                    "com_trilha_explicita", len(com),
                    "ids", sorted(com),
                    "sem trilha", len(sem),
                    "ids", sorted(sem),
                ]

            print(*linha)

    def falha(self):
        return bool(
            self.erros
            or self.oficiais - self.apurados
            or any(
                self.c[k]
                for k in (
                    "periodos_sem_dia",
                    "dias_sem_dono",
                    "dias_sem_tipo",
                    "envelopes_regua_nao_aditiva",
                    "envelopes_sem_delta",
                )
            )
        )

    def imprimir(self, ano, mes):
        print("COMPETENCIA", f"{mes:02d}/{ano}")

        print(
            "ESCOPO",
            *(
                item
                for k in (
                    "empresas",
                    "exportadas",
                    "guardadas",
                    "exportadas_e_guardadas",
                    "excluidas",
                    "empresas_medidas",
                    "empresas_com_falha",
                )
                for item in (k, self.c[k])
            ),
        )

        print(
            "APURACAO",
            "oficiais", len(self.oficiais),
            "colabs_apurados", len(self.apurados),
            "oficiais_sem_apuracao",
            len(self.oficiais - self.apurados),
            "periodos_sem_dia", self.c["periodos_sem_dia"],
            "dias_sem_dono", self.c["dias_sem_dono"],
            "dias_sem_tipo", self.c["dias_sem_tipo"],
            "dias_conservados", self.c["dias_conservados"],
            "dias_pendencia_credito",
            self.c["dias_pendencia_credito"],
            "envelopes_regua_nao_aditiva",
            self.c["envelopes_regua_nao_aditiva"],
            "envelopes_sem_delta",
            self.c["envelopes_sem_delta"],
        )

        self.imprimir_m1()
        self.imprimir_m2()

        parcial = (
            self.falha()
            or self.c["excluidas"]
            or self.c["dias_conservados"]
        )

        print(
            "COBERTURA",
            "PARCIAL" if parcial else "COMPLETA_NO_ESCOPO",
        )

        for (tipo, local), quantidade in sorted(self.erros.items()):
            print("ERRO", tipo, local, quantidade)


def medir_envelope(p, d, mv):
    # Decisão composta: juiz_batida.py:1097-1099.
    # Decisão simples: motor_calculo_v2.py:242-255,2023-2028.
    if d.get("composicao_aberta"):
        bordas = (
            d["efetivo_entrada"],
            d["efetivo_saida"],
            d["saida_base_he"],
        )
    else:
        bordas = (
            p.efetivo_entrada,
            p.efetivo_saida,
            p.saida_da_base_da_he or p.efetivo_saida,
        )

    if any(v is None for v in bordas):
        raise ValueError()

    # juiz_batida.py:244-252.
    # motor_calculo_v2.py:73-82.
    e, s, z = map(mv.localizar, bordas)

    if not e <= z <= s:
        raise ValueError()

    B = numero((z - e).total_seconds()) / 60
    C = numero((s - z).total_seconds()) / 60

    # Régua publicada pelo juiz. [nao verificado]
    # juiz_batida.py:1085,1113-1114,1134.
    pr, _hora_reduzida_afastada = d["regua_noturna"]

    # Autoridades existentes, em minutos de relógio.
    # motor_calculo_v2.py:82-121,162-196.
    NB = numero(mv.minutos_noturnos_dos_intervalos(
        e, s, ((e, z),), prorrogacao=pr
    ))

    NC = numero(mv.minutos_noturnos_dos_intervalos(
        e, s, ((z, s),), prorrogacao=pr
    ))

    N = numero(mv.minutos_noturnos(e, s, prorrogacao=pr))

    DB = B - NB
    DC = C - NC

    # Escalares publicados: juiz_batida.py:262-272,335-357. [nao verificado]
    D = numero(d["desconto"])
    X = numero(d["desconto_base"])
    Y = numero(d["desconto_noturno"])

    # Predicado de x_1, seção 4, bloqueio 2.
    inferior = max(ZERO, X - DB) + max(ZERO, D - X - DC)
    superior = min(X, NB) + min(D - X, NC)

    impossivel = Y < inferior - EPS or Y > superior + EPS

    # Ressalva de aditividade do medidor existente.
    # motor_calculo_v2.py:150-161.
    nao_aditiva = abs(N - NB - NC) > EPS

    resposta = SimpleNamespace(
        impossivel=impossivel,
        nao_aditiva=nao_aditiva,
        difere=None,
        delta=None,
        a=None,
        b=None,
    )

    capacidade = (DB, NB, DC, NC)

    if (
        min(capacidade) < -EPS
        or D < -EPS
        or D > B + C + EPS
    ):
        return resposta

    capacidade = tuple(max(ZERO, v) for v in capacidade)

    def distribuir(ordem):
        abatido = [ZERO] * 4
        restante = D

        for i in ordem:
            abatido[i] = min(restante, capacidade[i])
            restante -= abatido[i]

        if restante > EPS:
            raise ValueError()

        db, nb, dc, nc = abatido

        return (
            B - db - nb,
            C - dc - nc,
            NB + NC - nb - nc,
        )

    # A: base antes da cauda, diurno dentro de cada região.
    A = distribuir((0, 1, 2, 3))

    # B: diurno antes do noturno, base dentro de cada região.
    alternativa_B = distribuir((0, 2, 1, 3))

    # Vetor líquido f11.
    # juiz_batida.py:335-357,1068-1095.
    # motor_calculo_v2.py:1111-1116,1142-1145.
    f11 = (
        B - X,
        C - (D - X),
        N - Y,
    )

    resposta.delta = tuple(
        b - a for a, b in zip(A, alternativa_B)
    )

    resposta.difere = not iguais(A, alternativa_B)
    resposta.a = iguais(f11, A)
    resposta.b = iguais(f11, alternativa_B)

    return resposta


def coletar():
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context

    # app/colaboradores/models.py:40.
    from colaboradores.models import Empresa

    # app/core/models.py:285-315.
    from core.models import LogAuditoria

    from ponto import juiz_batida as jb
    from ponto import motor_calculo_v2 as mv
    from ponto.calculador import regras

    # app/ponto/calculador/alimentacao.py:355-368.
    from ponto.calculador.alimentacao import insumos_do_calculador

    # app/ponto/calculador/nucleo.py:367-398.
    from ponto.calculador.nucleo import periodos_do_resultado

    # app/ponto/management/commands/e6_oraculo.py:113-195.
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    # app/ponto/janelas.py:66.
    from ponto.janelas import janela_fechamento

    from ponto.services import dia_pago, fechamento

    def tentar(rel, funcao):
        try:
            with transaction.atomic():
                return True, funcao()
        except Exception as exc:
            rel.erro(exc)
            return False, None

    def calcular_empresa(emp, ano, mes, universo):
        observadas = {}
        particoes = {}

        apurar_real = fechamento.apurar_por_fatia
        particionar_real = regras.particionar_ft
        juiz_real = jb.periodos_do_dia

        # fechamento.py:1222-1239.
        # calculador/regras.py:404-460.
        def particionar(colab, resultado, contexto, cache, **kw):
            particao = particionar_real(
                colab, resultado, contexto, cache, **kw
            )

            a = observadas.get(colab.pk)

            if a is not None and resultado is a.ap.resultado:
                particoes[colab.pk] = particao

            return particao

        # fechamento.py:167-169,413-443.
        def observar(colab, ini, fim, batidas, escalas,
                     celulas, montar_motor, **kw):
            tipos = {}

            # Captura a autoridade efetiva da pausa.
            # motor_calculo_v2.py:2122-2144,2841-2849,2977-2986.
            # juiz_batida.py:376-403,889-899,974-979,1102-1134.
            # escala/models.py:1010.
            def observar_juiz(*args, **kwargs):
                resposta = juiz_real(*args, **kwargs)
                contexto = kwargs.get("contexto_intervalo")

                if contexto is not None:
                    decisao = resposta["decisao_intervalo"]
                    vinculo = contexto.get("vinculo")

                    tid = (
                        vinculo.tipo_escala_id
                        if vinculo is not None else None
                    )

                    # Referência forte: impede reutilização do id.
                    tipos[id(decisao)] = (decisao, tid)

                return resposta

            with patch.object(jb, "periodos_do_dia", new=observar_juiz):
                ap = apurar_real(
                    colab, ini, fim, batidas, escalas,
                    celulas, montar_motor, **kw
                )

            if colab.pk in observadas:
                raise RuntimeError()

            observadas[colab.pk] = SimpleNamespace(
                colab=colab,
                ap=ap,
                celulas=celulas,
                tipos=tipos,
            )

            return ap

        # Apuração real. fechamento.py:648-678,1383-1390,1574-1577.
        with (
            patch.object(fechamento, "apurar_por_fatia", new=observar),
            patch.object(regras, "particionar_ft", new=particionar),
        ):
            calculado = fechamento.recalcular_fechamento_mes(
                mes,
                ano,
                empresa_id=emp.pk,
                colaborador_ids=sorted(universo),
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                propagar_falha=True,
                agora=AGORA,
            )

        if (
            set(calculado) - universo
            or set(observadas) - universo
            or set(particoes) - universo
        ):
            raise ValueError()

        return calculado, observadas, particoes

    def medir_colab(rel, emp, ini, fim, a, particao):
        c = a.colab
        r = a.ap.resultado
        cont = Counter()
        linhas = {}

        # Dia do juiz e objetos publicados. [nao verificado]
        # alimentacao.py:95-108,355-368.
        # motor_calculo_v2.py:295-296,314.
        insumos = insumos_do_calculador(
            c, r, ini, fim, celulas=a.celulas
        )

        por_dia = insumos["periodos_com_decisao_intervalo"]

        todos = periodos_do_resultado(r)

        sem_mapa = {
            id(p) for p in todos
            if id(p) not in r.dia_da_jornada
        }

        cont["periodos_sem_dia"] = max(
            len(sem_mapa),
            insumos["contadores"].get("sem_dia_da_jornada", 0),
        )

        # HE paga do dia, incluindo FT promovida a folga-feriado.
        # motor_calculo_v2.py:217-218,295-296,314.
        # fechamento.py:1217-1239.
        # dia_pago.py:139-158,195-210,253-267.
        # calculador/regras.py:385-390,404-460.
        he_por_dia = defaultdict(lambda: ZERO)
        he_sem_mapa = False

        def creditar_he(p, valor):
            nonlocal he_sem_mapa

            dia = r.dia_da_jornada.get(id(p))

            if dia is None:
                if valor > ZERO:
                    he_sem_mapa = True
            else:
                he_por_dia[dia] += valor

        for p in r.periodos:
            creditar_he(
                p,
                numero(p.minutos_extra_50)
                + numero(p.minutos_extra_100),
            )

        for f, he, _noturna in dia_pago.dobra_da_folga_feriado(
            particao[1], r.dia_da_jornada
        ):
            creditar_he(f.periodo, numero(he))

        # Não duplicar decisões de parcelas reescritas.
        # juiz_batida.py:1083-1099.
        # motor_calculo_v2.py:2986-2998.
        filhas = {
            id(parte["decisao"])
            for ps in por_dia.values()
            for p in ps
            if p.decisao_intervalo
            and p.decisao_intervalo.get("composicao_aberta")
            for parte in p.decisao_intervalo["parcelas"]
        }

        # Dono pela autoridade existente.
        # motor_calculo_v2.py:310.
        # e6_oraculo.py:113-195.
        ok, juiz_dono = tentar(
            rel,
            lambda: InsumosDoDono(
                c, ini, fim, AGORA.date(), agora=AGORA,
                cxr=[x["dia"] for x in r.dias_cadastro_x_realidade],
            ),
        )

        if not ok:
            juiz_dono = None

        for dia, ps in sorted(por_dia.items()):
     

[truncado em 20000 de 36322 caracteres]

_4856 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
