# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 08:26** · publicado em **19/12/2026 08:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 08:26 · sessao 894cddac3d86 · - · - · origem=Ronald (tmux)

### B3 — Horizonte

A main já recalculava competências exportadas fora da guarda temporária. A a3 acrescenta um gatilho de relavra pela v6, mantendo a permissão anterior. Main reconstruída pelo lado removido de x_3, pois a cópia não contém `.git` e a identidade Git permanece [nao verificado]. `app/ponto/services/fechamento.py:699-717,754-792,1404-1437`, `app/ponto/services/cartorio.py:159-164`.

A L-124 determina horizonte literal, estável e declarado junto à versão. Derivar a versão da entrega faria a v6 retroceder à v5 após o TXT, provocando outra relavra. `app/docs/LEIS.md:147,161`, `app/docs/CORTES.md:549`, `app/ponto/services/cartorio.py:191-198,288-307`.

**Destino:** não é defeito atual demonstrado. A x_5 mede sete empresas, todas com corte 21, e nenhuma entregue nas competências 10, 11, 12 e 01/2027. A 09 é guardada pela lei, mas sua entrega atual não foi medida. Conservar a declaração estável e as guardas existentes. `app/ponto/services/cartorio.py:1305-1324,1502-1504,1674-1678`, `app/ponto/services/fechamento.py:39-55`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:24-44`.

RED de proteção: versões 09=1, 10=4, 11 em diante=6. Entregar a competência mantém a versão 6. Dentro da guarda, conservar o mensal e o DiaPago. `app/ponto/services/cartorio.py:159-164,288-307`, `app/ponto/services/fechamento.py:773-792`.

### B4 — Transição

O comando seleciona as células passadas do colaborador e chama `julgar_colab` com `reler_lote=True`. O cartório adquire as travas, relê as células sob a transação e encerra essa transação no `finally`. A porta agenda recálculo por evento em `on_commit`. Assim, os callbacks do lote normal leem as atas do colaborador após a conclusão. `app/ponto/management/commands/processar_cartorio.py:45-79`, `app/ponto/services/cartorio.py:1080-1107,1264-1277`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2210-2287`.

O signal unitário pode produzir foto intermediária. A próxima lavra bem-sucedida recompõe o mensal por toda a grade da competência. `app/ponto/signals.py:97-114,179-184`, `app/folha/export.py:329-339`, `app/ponto/services/fechamento.py:1324-1350`.

Guardas:

- Batida sem par em competência entregue. Zero pelas entregas medidas entre 10 e 01. `app/ponto/services/cartorio.py:1502-1504,1674-1678`.
- Fora do vínculo em competência fechada por TXT ou holerite. O próprio leitor exclui a linha fora do vínculo. Quantidade de holerites publicados [nao verificado]. `app/ponto/services/cartorio.py:1305-1324`, `app/folha/export.py:707-738`, `app/escala/services/leitor_celula.py:519-523`.
- Tipo sem faixa recusa a passada inteira. Todos os tipos das tabelas de ausências aprovadas da x_5 e os três códigos históricos sem efeito estão mapeados. Falta medir não rejeitadas fora dessas tabelas e períodos anteriores. `app/ponto/precedencia.py:50-81,291-331`, `app/ponto/services/cartorio.py:1294-1301`.
- Falha do callback pode preservar o mensal anterior, caminho herdado e registrado em log. Ocorrências [nao verificado]. `app/ponto/services/fechamento.py:2275-2289`.

**Destino:** transição normal não é defeito. A permanência de mistura errada no final do lote está [nao verificado]. Exigir RED da porta real, sem estado de transição novo: dois dias INSS de 660 minutos, antes 1320 previstos e 1320 abonados, lavra unitária 660/660, lote completo 0/0 com zero dias previstos, motivo afastado e DiaPago coerente. Segunda passada idempotente. `app/ponto/services/dia_pago.py:425-440`, `app/ponto/services/fechamento.py:1324-1350`.

### F5 — Emissão

A v6 invalida também a impressão de dias sem ausência. O portão aceita furo com cobrança morta. A proteção contra falta de fato novo cobre especificamente as parciais e os encerramentos administrativos. `app/ponto/services/cartorio.py:535-536,592-594,2077-2118,428-459`, `app/chamados/models.py:1437-1451`.

**Destino:** fila de estrutura e RED de efeito lateral. A x_5 não mede impressões, cobranças mortas, reaberturas, perguntas ou fatos novos. Ocorrências em produção [nao verificado]. Há precedente de marcador específico por dia sem bump global no `app/docs/BACKLOG.md:2911`, porém D5 exige o mecanismo existente de versões. Qualquer redução desse contrato precisa ser deliberada, preservando o horizonte estável.

## 19/12 08:22 · sessao 312c4a20e4af · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 6 | proximo: corrigir horizonte, transição das atas, efeitos indevidos e leitores de zero; certificar novamente | onde: app/ponto/services/cartorio.py:288

Verificação estática da cópia e dos anexos fornecidos. Identidade Git do hash informado, execução da inteira após a a3 e estado atual da produção [nao verificado].

## 1. Achados que bloqueiam

### B1 — BLOQUEIA | O catálogo contém efeitos incompatíveis com cortes vigentes

A obra passa a produzir consequências mensais de uma classificação cuja correção ainda está pendente.

- `saida_antecipada` está semeada como SUPRIME. O corte determina DESCONTA em minutos. `app/ponto/migrations/0052_seed_tipoausencia.py:13`, `app/docs/CORTES.md:389`.
- `suspensao` está semeada como SUPRIME. O corte determina desconto da jornada prevista e perda do DSR da semana. Existe ainda uma contradição entre esse corte e o serviço de efeito, que exemplifica suspensão como SUPRIME. `app/ponto/catalogo/ausencias.py:89`, `app/docs/CORTES.md:396`, `app/ponto/services/efeito_ausencia.py:12`.
- `atraso` também está semeado como SUPRIME, embora seja um tipo parcial e a exportação trate atraso como desconto em horas. `app/ponto/catalogo/ausencias.py:90`, `app/folha/export.py:463-466`.

**Contraexemplo:** saída antecipada aprovada de 60 minutos num plantão de 660, com 600 minutos batidos. A grade transporta SUPRIME e cobertura parcial. O derivador elimina os 660 minutos previstos e os 600 realizados da régua mensal. O corte exige desconto em minutos. `app/escala/utils.py:1312,1335,1353`, `app/ponto/services/dia_pago.py:429-440`, `app/docs/CORTES.md:389`.

Quantidade dessas ocorrências em produção [nao verificado].

### B2 — BLOQUEIA | Efeito desconhecido vira ausência sem abono silenciosamente

O cadastro permite inativar tipos e declara que o histórico será preservado. O catálogo vigente exclui os inativos, podendo devolver `None`. A grade grava a chave com esse valor e o derivador passa a negar o abono. `app/ponto/models.py:614-615`, `app/ponto/catalogo/ausencias.py:240-250,293-296`, `app/escala/utils.py:1335`, `app/ponto/services/dia_pago.py:429-435`.

**Contraexemplo:** atestado aprovado, previsto 660, nenhuma batida. Inativar o tipo pelo cadastro e relavrar pela v6 pode produzir `ausencia_efeito: null`. A resposta passa de 660 minutos abonados para zero, embora nenhuma decisão DESCONTA tenha sido tomada. `app/ponto/views_tipos_ausencia.py:57-86`, `app/ponto/services/cartorio.py:814-815`, `app/ponto/services/dia_pago.py:433-434`.

### B3 — BLOQUEIA | A versão 6 alcança competências exportadas

`versao_para` seleciona a versão pelo horizonte, deliberadamente sem consultar a entrega. A guarda geral da competência fechada no cartório opera apenas para classe fora do vínculo. Existe outra guarda específica de batida sem par. Um dia ordinário de ausência pode atravessar ambas em competência entregue. `app/ponto/services/cartorio.py:288-307,1305-1324,1634,1674-1678`.

**Contraexemplo:** empresa com novembro exportado e ata v5 de INSS com previsto e abono de 660 minutos. O lote normal encontra impressão vencida, lavra v6 e transporta SUPRIME. A porta da célula agenda recálculo mensal, que pode atualizar os campos gravados. `app/ponto/services/cartorio.py:1626-1658,1679-1682,2235`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:1410-1437`.

A legislação vigente permite recálculo de exportada fora da guarda temporária, mas D5 delimita esta obra às abertas. A simples troca de versão constitui o gatilho da mudança descrita. `app/docs/LEIS.md:147,161`, `app/ponto/services/cartorio.py:164,535-536`.

### B4 — BLOQUEIA | O mensal aceita estado misto e carimba a foto

Uma ata sem chave conserva abono legado. Uma ata v6 aplica o efeito novo. O mensal soma ambas indistintamente e preenche `previsto_em`. `app/ponto/services/dia_pago.py:429-440`, `app/ponto/services/fechamento.py:1324-1350`.

**Contraexemplo:** dois dias de INSS, cada qual com 660 minutos previstos, somente um relavrado. O mensal grava 660 previstos, 660 abonados, um dia previsto e prontidão 100%. Após a segunda relavra, a resposta seria previsto zero, abono zero e motivo `afastado`. `app/ponto/services/fechamento.py:1324-1350`, `app/folha/export.py:1221-1256`.

O julgamento unitário provocado pelo signal de ausência oferece uma entrada real para essa transição. `app/ponto/signals.py:179-184`, `app/ponto/portas/celula.py:1574-1577`.

### B5 — BLOQUEIA | O cartão descarta previsto zero conhecido

O leitor mensal aceita zero. O leitor da lavratura transforma zero em `None`, e `aplicar_nos_totais` ignora esse valor. `app/relatorios/cartao_pela_celula.py:110-114,162,180,189-199`.

**Contraexemplo:** recorte com dia SUPRIME já lavrado, previsto exigível zero e cinco horas trabalhadas. O catálogo é posteriormente alterado para ABONA, enquanto a ata permanece SUPRIME. O espelho pode obter 11 horas previstas pela autoridade de cadastro atual. A lavratura responde zero, mas o cartão conserva as 11 horas e calcula saldo −6h, enquanto a projeção lavrada implica +5h. `app/ponto/services/espelho.py:1106-1130,1338-1345`, `app/relatorios/cartao_pela_celula.py:162,196-199,337-356,390-392`.

### B6 — BLOQUEIA | O teste do DESCONTA cadastrado pela tela contorna uma recusa real [nao verificado]

A a3 acrescentou `desconto_especial` à tabela de precedência mediante `patch.dict`. A porta real do cadastro cria o tipo, mas a porta de lançamento exige faixa conhecida e o cartório também recusa códigos sem faixa. `app/ponto/tests/test_abono_le_catalogo.py:59-67`, `app/ponto/views_tipos_ausencia.py:83-94`, `app/ponto/services/ausencia.py:75-82,418`, `app/ponto/services/cartorio.py:1295-1301`.

**Contraexemplo:** criar `desconto_especial` pela tela e tentar lançar a ausência pela porta normal. A precedência recusa `TipoSemFaixa`. O teste cria diretamente o registro após instalar uma faixa artificial. Assim, D7 cobre a derivação com fixture preparada, mas não comprova o percurso real anunciado. `app/ponto/precedencia.py:104-109`, `app/ponto/tests/test_abono_le_catalogo.py:59-67`.

### B7 — BLOQUEIA | Feriado em folga pode virar afastamento integral

O predicado `_afastado` exige uma linha `ausencia` SUPRIME e soma de previsto exigível zero. Ele aceita ausência aplicada sobre folga com previsto original zero. A grade converte folga coberta por ausência diferente de `falta` em `ausencia`. `app/folha/causas.py:28-37,53`, `app/escala/utils.py:1332-1345`.

**Contraexemplo:** janela sem plantões previstos, contendo apenas uma ausência `feriado_folga` aprovada e folgas. O tipo é SUPRIME, mas nenhuma jornada foi efetivamente suprimida. A causa anterior `sem_escala` passa a `afastado`. Isso ultrapassa D4, que exige ausência em dia útil da janela. `app/ponto/catalogo/ausencias.py:94`, `app/folha/causas.py:80-89`.

## 2. Conferência literal de D1 a D8

| Decisão | Veredito | Prova |
|---|---|---|
| D1 | Cumprida no transporte, com falha para efeito desconhecido | `app/escala/utils.py:1312,1335`, `app/ponto/services/cartorio.py:814`, `app/escala/services/leitor_celula.py:566` |
| D2 | Cumprida para os três efeitos explícitos | `app/ponto/services/dia_pago.py:429-440` |
| D3 | Cumprida para a grade produzida pelo leitor normal, com ressalva de cardinalidade | `app/ponto/services/fechamento.py:1346-1349`, `app/escala/services/leitor_celula.py:515-576` |
| D4 | Implementada em foto e ao vivo, com os defeitos B5 e B7 nos consumidores | `app/folha/export.py:1243-1283`, `app/folha/causas.py:28-37,162-164` |
| D5 | Parcial. Ata legada preservada, horizonte sem proteção suficiente de exportada e sem coordenação da transição | `app/ponto/services/dia_pago.py:433`, `app/ponto/services/cartorio.py:288-307` |
| D6 | Carimbos parciais e falta literal preservados. Parcial SUPRIME produz efeito mensal adicional | `app/escala/utils.py:1353-1388`, `app/ponto/services/dia_pago.py:425-440` |
| D7 | Bateria substantiva, com falha de integração B6 | `app/ponto/tests/test_abono_le_catalogo.py:59-67,176-217`, `app/folha/tests/test_abono_le_catalogo.py:56-133` |
| D8 | O diff apresentado permanece nos arquivos autorizados, usando a ata JSON e os campos existentes | `app/escala/models.py:1934-1938`, `app/ponto/models.py:437-459`, anexo `x_1_diff.patch` |

## 3. Catálogo e regra escrita

Considerando dia anteriormente classificado como `ausencia`, com previsto positivo, a mudança é a seguinte.

| Tipo semeado | efeito novo na projeção |
|---|---|
| `atestado_inss`, `afastamento_inss` | SUPRIME |
| `suspensao`, `atraso`, `saida_antecipada` | SUPRIME, com as ressalvas de B1 |
| `feriado_folga` | SUPRIME, normalmente com jornada originalmente zero |
| `falta` | Continua excluída pelo tipo literal |
| Demais tipos ABONA semeados | Conservam o abono do descoberto |

`app/ponto/migrations/0052_seed_tipoausencia.py:10-26`, `app/ponto/catalogo/ausencias.py:88-104`, `app/ponto/services/dia_pago.py:425-440`.

Nenhum outro DESCONTA aparece na semente. Tipos adicionais efetivamente cadastrados e seus efeitos atuais [nao verificado].

**Casos herdados**

- Férias e declaração permanecem ABONA pela semente. `app/ponto/catalogo/ausencias.py:96,101`.
- Atestado por horas pode ser parcial, inclusive após a migration que habilitou essa entrada. O derivador continua abonando todo o descoberto, como na base. `app/ponto/migrations/0063_atestado_aceita_horas.py:20`, `app/ponto/turnos.py:2673-2690`, `app/ponto/services/dia_pago.py:433-434`.
- Justificativa aprovada conserva sua via própria de dispensa, sem adquirir automaticamente abono pelo mapa de ausências. `app/escala/utils.py:1384-1388`, `app/ponto/services/cartorio.py:881-894`.
- Ausência pendente ou rejeitada fica fora da cobertura de folha. `app/ponto/turnos.py:2599-2609`.

**F1 — FILA | Divergência herdada da cobertura parcial e da falta literal.** Uma parcial ABONA de 60 minutos com 300 minutos batidos sobre 660 permite abono de 360 no mapa. O serviço de efeito declara crédito limitado à parcial. A falta literal continua sem os 660 minutos previstos esperados pela regra DESCONTA, por decisão expressa D6. `app/ponto/services/efeito_ausencia.py:19-23,46-61`, `app/ponto/services/dia_pago.py:425-440`.

## 4. Exportadas, horizonte e relavra

| Caminho | Resultado da inspeção |
|---|---|
| Leitor da célula | Transporta a chave somente quando a ata possui a chave. `app/escala/services/leitor_celula.py:566-567` |
| Retrato da 09 guardada | Retorna antes de usar o derivador. `app/ponto/services/dia_pago.py:488-498` |
| Retrato de exportada fora da guarda | Pode atualizar ou zerar os três campos em DiaPago. `app/ponto/services/dia_pago.py:501-534` |
| `porta_export` | Pode mudar a classificação da divergência entre grade, mensal e DiaPago. `app/folha/porta_export.py:128-151,524-528` |
| Prontidão | Foto existente lê os campos gravados. Sem foto, consulta a grade pelo derivador novo. `app/folha/export.py:1221-1283` |
| Cartório | A v6 altera a impressão a partir da competência 11. `app/ponto/services/cartorio.py:164,303-307,535-536` |

Para a 09 e a 10, a declaração de versões conserva a versão anterior, inclusive quando o corte da empresa difere de 21. A 10 está fora da guarda específica de competência exportada, portanto permanece sujeita aos caminhos anteriores de recálculo. `app/ponto/services/cartorio.py:162-164,288-307`, `app/ponto/services/fechamento.py:39-55`.

**O horizonte não equivale ao conjunto das abertas.** Em 19/12, empresa com corte 21 está na competência 12, enquanto empresa com corte 10 está na competência 01/2027. Ambas recebem a v6 desde 11. A condição de entrega também independe desse cálculo. `app/ponto/janelas.py:22-46`, `app/ponto/services/cartorio.py:288-307`.

Cortes e exportações efetivos de cada empresa [nao verificado].

### Quem relavra

O `processar_cartorio --apply` está agendado por empresa às 06h27, sujeito às dependências da rotina. Percorre células anteriores a hoje e delega ao cartório. Um evento unitário também pode julgá-las antes desse lote. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:40-78`, `app/ponto/signals.py:179-184`.

O lote relê as células sob as travas existentes. Se uma célula for pulada pela guarda de competência entregue, permanecerá com a ata anterior. Se houver recusa de faixa, o comando pode pular o colaborador inteiro. Nenhum desses caminhos estabelece, nesta obra, um estado mensal de transição. `app/ponto/services/cartorio.py:1085-1107,1674-1678`, `app/ponto/management/commands/processar_cartorio.py:73-79`, `app/ponto/services/fechamento.py:1324-1350`.

## 5. Leitor único e equivalência com main

A derivação dos três mapas converge em `por_dia_da_grade`. Os chamadores são mensal, retrato, conferência da folha, prontidão ao vivo e predicado de afastamento. `app/ponto/services/dia_pago.py:399-442,501`, `app/ponto/services/fechamento.py:1324`, `app/folha/porta_export.py:145`, `app/folha/export.py:1272`, `app/folha/causas.py:36`.

A foto e o caminho ao vivo são equivalentes quando a foto foi materializada da mesma grade e causa, respeitadas as guardas de rescisão e isenção. O estado misto B4 impede garantir igualdade durante a implantação. `app/folha/export.py:1212-1283`, `app/ponto/services/fechamento.py:1343-1350`.

**F2 — FILA | A prova de identidade com main depende da cardinalidade.**

| Entrada sintética | Main: dias/previsto | Cópia: dias/previsto |
|---|---:|---:|
| Duas linhas de mesma data, 660 cada | 2 / 1320 | 1 / 1320 |
| Uma linha trabalho sem data, 660 | 1 / 660 | 0 / 0 |
| Uma linha SUPRIME batida, 660/300 | 1 / 660 | 0 / 0 |

O último caso também elimina os 300 minutos do realizado limitado, conforme D2. A grade de produção normal monta uma linha datada por iteração do calendário. Produtor de duplicata ou linha sem data nesse percurso [nao verificado]. `anexo x_1_diff.patch`, `app/ponto/services/dia_pago.py:425-440`, `app/escala/services/leitor_celula.py:515-576`.

**F3 — FILA | Autoridades paralelas herdadas.** O cálculo do motor ainda consulta efeito vigente, a apresentação diária consulta o catálogo e o espelho monta previsto por período. Por exemplo, uma edição de catálogo pode mudar a explicação apresentada antes de mudar a ata. A projeção mensal nova já possui uma fonte única para seus mapas, mas o restante da casa continua com essa diferença temporal. `app/ponto/services/fechamento.py:917-938`, `app/ponto/services/dia_decidido.py:522-527`, `app/ponto/services/espelho.py:1106-1130,1338-1349`.

## 6. Zero, causas, tela e elegibilidade

A prontidão verifica denominador zero antes da divisão e preserva a precedência da rescisão. Com órfã, o classificador responde `sem_previsao_escala` e a prontidão responde `sem_escala`, tanto pela foto quanto ao vivo. `app/folha/export.py:1227-1256,1265-1283`, `app/folha/causas.py:81-89,162-164`.

### Consumidores do conjunto de causas encontrados

| Consumidor | Tratamento |
|---|---|
| Mensal | Materializa `causa_espelho`. `app/ponto/services/fechamento.py:1340-1345` |
| Prontidão | Consome a causa gravada ou chama o classificador no caminho ao vivo. `app/folha/export.py:1244,1277` |
| Lista | Transporta a causa gravada. `app/ponto/services/fechamento_lista.py:134` |
| Linha HTML | Apresenta o rótulo `afastado`. `app/templates/ponto/_fech_linha.html:6-8,37` |
| Retrato da folha | Mapeia `afastado` para `TIPO_SEM_CAUSA` e lê a causa gravada. `app/folha/retrato_folha.py:295,432,1185` |
| Selo de exaustividade | Compara causas produzidas com as chaves do mapa. `app/folha/tests/test_retrato_folha_quadros.py:292-311` |

A aprovação e a elegibilidade utilizam suas próprias respostas de cadastro, espelho e rubricas. Nenhuma condição encontrada consulta diretamente `causa_espelho` ou o novo denominador zero para excluir o colaborador do TXT. `app/folha/export.py:926-965,983-1151`.

**F4 — FILA | Rótulos agregados imprecisos.** A causa `afastado` aparece na faixa `cego`, cujo tooltip ainda diz sem vigência de escala. No retrato, a categoria exigida por D4 tem legenda que afirma inexistir causa gravada. Exemplo, afastado com escala vigente e causa efetivamente lavrada recebe ambas as descrições imprecisas. `app/ponto/services/fechamento_lista.py:124-129`, `app/templates/ponto/fechamento.html:200`, `app/folha/retrato_folha.py:295,384`.

## 7. Dinheiro e TXT

Mantidos os campos do motor e a elegibilidade, nenhuma rubrica do TXT usa diretamente `minutos_previstos`, `dias_previstos`, `dias_incertos`, `minutos_abonados` ou `minutos_realizados`.

- HE50, HE100, feriado, folga trabalhada, adicional noturno, intrajornada e 8069 usam campos próprios de horas. `app/folha/export.py:437-466`.
- Falta usa datas consultadas pelo efeito DESCONTA vigente. `app/folha/export.py:169-185,851-855`.
- A autoridade auxiliar da 8932 consulta o catálogo. O montador atual emite eventos-hora e o bloco de falta. `app/folha/export.py:193-206,843-857`.
- Os campos atingidos chegam aos totais, saldo do cartão, PDF, comparação do pago com devido e prontidão. `app/relatorios/cartao_pela_celula.py:110-114,162-180`, `app/relatorios/pdf_espelho.py:474-485`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132-185`, `app/folha/export.py:1252-1256`.

Identidade efetiva do TXT, mudanças indiretas de elegibilidade e valores por rubrica em produção [nao verificado].

## 8. Impressão e cobranças

A impressão inclui efeito e versão como insumos determinísticos. Com insumos estáveis, a nova chave, por si só, não cria laço. Os dois ramos usam a mesma autoridade de versão, com cache por data. `app/ponto/services/cartorio.py:535-536,592-593,1411-1414,1495-1505,1657-1682`.

Editar exclusivamente o tipo de ausência relavra **zero dias imediatamente**. A porta de cadastro salva o tipo e o signal invalida o cache. O próximo julgamento normal pode relavrar as células alcançadas pela v6 cujo efeito mudou. Esse número depende da cobertura, das guardas e das células existentes. `app/ponto/services/ausencia.py:1987-2001`, `app/ponto/models.py:1281-1284`, `app/ponto/services/cartorio.py:592-593`.

Quantidade de dias atingidos e eventual oscilação entre processos durante o TTL do catálogo [nao verificado]. `app/ponto/catalogo/ausencias.py:257-281`.

**F5 — FILA | Reentrada na emissão por troca de versão.** A v6 invalida também a impressão de dias sem ausência. Um dia com furo, cobrança morta e sem chamado vivo, anteriormente pulado pela impressão em dia, pode voltar ao portão de emissão. Permanecem as guardas de emissão, afastamento e parcial sem fato novo. Reaberturas efetivas e perda de fato novo [nao verificado]. `app/ponto/services/cartorio.py:535-536,1679-1682,2069-2128`, `app/ponto/management/commands/detectar_ausencias.py:729-751`.

## 9. Testes e delta da a3 [nao verificado]

### Os testes mordem? [nao verificado]

A matriz fixa valores explícitos de previsto, realizado, abono, cardinalidade e prontidão. O teste mensal verifica persistência e soma de DiaPago. Os testes de relavra verificam ata v5, efeito novo, mudança da impressão e segunda passada idempotente. `app/folha/tests/test_abono_le_catalogo.py:56-89`, `app/ponto/tests/test_abono_le_catalogo.py:75-135,176-217`.

O anexo `x_7_placares.txt` informa controle de 174 testes OK, RED de 31 testes com 20 falhas e falhas nos 16 mutantes. Motivo preciso de cada falha, execução integral após a a3 e inteira certificada [nao verificado]. [nao verificado]

### Mudanças nos testes antigos [nao verificado]

- **O219:** acrescenta v6 à declaração esperada. O selo de chamada ao helper permanece. `app/ponto/tests/test_o219_versao_da_regra.py:79-82,235-242`.
- **C7:** atualiza versão e hash esperados de 5 para 6. Conserva a exigência de relavra, razão da sobra e escrita única. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167`.
- **B5u:** `kw.pop('ausencia_efeito', None)` amplia deliberadamente o mutante de cegueira à cobertura. Sem essa remoção, o efeito novo poderia invalidar a impressão e impedir a reprodução do defeito histórico. A asserção final continua exigindo ausência não

[truncado em 20000 de 23723 caracteres]

## 19/12 08:17 · sessao b2fda29eeade · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: fechar o instante da lavra aninhada e certificar REDs, mutantes e tetos | onde: app/chamados/reconciliador.py:1105

**Resultado da verificação estática da c12 e da c13.** Os dois bloqueios descritos no contrato da c11 têm cura no caminho examinado. A certificação executável permanece [nao verificado]. `app/chamados/reconciliador.py:1177-1208`.

O material recebido termina durante x_2. A íntegra de x_5, x_6, x_7, x_8 e x_9 está indisponível. A comparação individual com as filas anteriores e a confirmação independente do hash Git ficam [nao verificado].

## 1. Corridas da c10 contra a c12

Reprodução por leitura do código e dos intercaladores existentes, com B representando `batida_ausente`.

| Corrida | Caminho na c12 | Resultado estático |
|---|---|---|
| B encerrado nas duas leituras, Empresa muda corte de 21 para 28 | Adquire C, relê B, carrega Empresa atualizada e pergunta novamente pelo piso. | Recusa antes de `abrir`. `app/chamados/reconciliador.py:1055-1057,1178-1184`. |
| B encerrado nas duas, nasce ausência integral pendente | Relê B sob C e consulta novamente a ausência para cobrança. | Recusa. `app/chamados/reconciliador.py:1071-1072,1180-1184`. |
| B encerrado, veto muda durante lavra concluída | Callback registra tentativa, B é reclassificado e os vetos são consultados novamente. | Recusa. `app/chamados/reconciliador.py:1190-1208`. |
| B encerrado, veto muda durante lavra que levanta exceção | Callback antecede a chamada ao cartório. A exceção é capturada e a tentativa permanece registrada. | Recusa pelo mesmo caminho posterior. `app/chamados/reconciliador.py:897-912,1197-1208`. |
| Controle sem mudança de veto | Revalidação permite prosseguir até a porta de renascimento. | Renascimento permitido. `app/chamados/reconciliador.py:1182-1221`. |

Os quatro REDs observam os fatos correspondentes, inclusive renascimento intermediário que tenha sido fechado novamente. `app/chamados/tests/test_emissao_reemite_c2.py:526-545,635-735`.

**Resta autorização anterior à trava?** Entre os sete vetos da função `_vetada`, a passagem ordinária de emissão recebe nova autorização. Existem duas guardas anteriores à aquisição de C fora dessa função, a situação ativa e a cerca dos intervalos. A cerca também possui memo na pergunta. Essa disposição já existia na main fornecida. `app/chamados/reconciliador.py:937-957,1023-1024,1151-1154`.

O contraexemplo dessa classe é uma mudança da situação de ativo para afastado entre a primeira leitura e a aquisição de C. A porta de nascimento recusa desligado e o renascimento exige ativo. A guarda inicial de ativo continua fora da revalidação local. `app/chamados/models.py:1001-1004,1105-1107` e `app/chamados/services/trilha_reabertura.py:8-15`. Mudança de classe em relação a x_6 [nao verificado].

## 2. Troca da instância de colaborador

A substituição por `nonlocal colab` funciona para os consumidores locais.

| Consumidor | Instância lida |
|---|---|
| `_reguas` | A instância vigente quando `next()` executa o corpo do gerador. `app/chamados/reconciliador.py:1044,1048-1055,1126`. |
| `_outra_cobranca_responde` | A instância vigente na chamada. `app/chamados/reconciliador.py:1156-1172`. |
| `_ctx_c2` | A instância passada explicitamente no momento da chamada. `app/chamados/reconciliador.py:1194`. |
| `_chave_c2` | Módulo e data em texto, independentes da identidade do objeto. `app/chamados/reconciliador.py:1038`. |

O leitor da régua carrega o vínculo por PK e data. O veto de escore lê o vínculo carregado. A ausência também pesquisa pelo colaborador no banco. `app/escala/servico_jornada.py:40-66`, `app/escala/regua_defesa.py:552-560`, `app/ponto/turnos.py:2642-2647`.

Há memo associado à identidade do colaborador em outros consumidores. A nova instância pode chegar fria ao cartório, enquanto `p.disputa.colaborador` conserva a instância do mapa original. O custo dessa separação precisa entrar na medição. `app/chamados/juizes.py:1269-1292,1349-1370`, `app/chamados/reconciliador.py:1987-1992`.

**FILA 1 — colaborador ausente na releitura.**

O registro de C admite registrar um PK sem linha correspondente. Se o dono desaparecer, `.get()` levanta `DoesNotExist`. Na main, a consulta de B seguida da ausência de protestos podia devolver `False`. O laço de reate e a emissão imediata capturam a exceção. A incidência desse desaparecimento nas portas de produção permanece [nao verificado]. `app/chamados/services/trava_do_colaborador.py:39-41,135-143`, `app/chamados/reconciliador.py:1055,1083-1087,1142,1990-1995`, `app/chamados/services/disputa_emissao.py:496-511`.

## 3. Parcial antes e depois da trava

A dispensa antes da trava tem alcance preciso.

- Fora de julgamento em curso, a parcial continua sendo perguntada na recusa inicial.
- Dentro de julgamento em curso, com C ainda ausente, a consulta é adiada.
- Se B permanece encerrado ou ausente, `_vetada(False, reler_dono=True)` consulta a parcial sob C.
- Se B estava vivo e a tentativa de lavra o encerra, a segunda classificação também conduz à consulta da parcial.

`app/chamados/reconciliador.py:1092-1111,1178-1186,1194-1208`.

Com B inequivocamente identificado e seus escritores respeitando C, o caminho ordinário de costura que vira emissão passa pela pergunta da parcial. A ressalva de identificação de B está no item seguinte.

## 4. Subquery e definição de `_ex`

O modelo tem ordenação padrão `-criado_em`. Tanto `.first()` quanto a Subquery limitada a uma linha conservam essa ordenação. Sem B, a Subquery entrega `NULL`, fora de `VIVOS`. `app/chamados/models.py:120`, `app/chamados/reconciliador.py:1141-1148`, `app/chamados/catalogo/motor.py:24`.

`_ex` está definido em todos os ramos que o leem. O ramo pretravado inicial usa `_dono.status_c2`. As duas releituras que usam `_ex` atribuem a variável imediatamente antes. `app/chamados/reconciliador.py:1141-1148,1180-1181,1202-1203`.

**FILA 2 — empate de B com estados diferentes.**

Contraexemplo concreto:

- Dois chamados com a mesma chave e o mesmo `criado_em`.
- Um vivo e outro encerrado.
- A Subquery escolhe o vivo e dispensa os vetos de emissão.
- O `.first()` de `abrir` pode escolher o encerrado e tentar renascê-lo.

O empate carece de desempate por PK. A main já tinha ordenação ambígua, mas a c12 introduz outra forma de consulta, cujo plano pode resolver o empate diferentemente. A existência desse empate exato produzido no acervo está [nao verificado]. `app/chamados/models.py:81,120,1005-1024`, `app/chamados/reconciliador.py:1141-1143`.

## 5. Savepoint e integridade da batida

### SQL na releitura posterior

O bloqueio específico da c10 fecha estruturalmente.

No ramo pretravado de costura, o `atomic()` envolve a classificação, a nova autorização e D1 posteriores à lavra. Uma exceção SQL que sai desse bloco desfaz seu savepoint antes de chegar ao tratador do reate. Nos demais ramos, o `atomic()` exterior contém esse SQL. `app/chamados/reconciliador.py:1177,1201-1208`.

O RED injeta `SELECT 1/0`, exige receber a exceção com a transação em `INTRANS` e verifica aprovação e batida persistidas. `app/chamados/tests/test_emissao_reemite_c2.py:736-817`.

### SQL anterior à releitura

A classe transacional anterior permanece.

Contraexemplo: na costura pretravada, o SELECT inicial de `_ctx_c2` falha, a exceção é capturada dentro da função e o SQL seguinte encontra uma transação abortada. O savepoint posterior ainda não existia. A mesma deficiência alcançava a main pelas consultas do contexto. `app/chamados/reconciliador.py:883-912,1176-1177,1194-1201`.

Uma falha desse tipo durante aprovação pode impedir as consultas posteriores e provocar rollback da batida e da aprovação. O `except` do signal, sozinho, não recupera uma transação PostgreSQL abortada. `app/ponto/signals.py:246-257`, `app/ponto/services/justificativa.py:362-397`.

O novo SQL posterior está isolado. Uma regressão transacional efetivamente produzida pela c11 ou c12 antes dele permanece [nao verificado]. O saldo anterior registrado em x_10 conserva sua classe.

## 6. Custo

Os tetos continuam **224 e 32** na fonte. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`.

Conta estática por passagem do C2, em relação à main fornecida:

| Caminho | Delta |
|---|---:|
| Batida sem passagem pelo C2 | 0 |
| Recusa barata pelo protesto | 0 |
| Costura estável com C preexistente | −1 SELECT de protestos |
| Costura estável sem C preexistente, dentro de transação | +3 comandos SQL líquidos |
| Emissão sem C preexistente | Trava +1, B +1, dono +1, atomic +2, D1 +1 ou +2, além dos vetos repetidos |
| Tentativa de lavra na costura pretravada | Releitura +1, savepoint/release +2, autorização adicional se B deixou de estar vivo |

`app/chamados/reconciliador.py:1055,1083-1087,1141-1149,1162-1208`.

A Subquery substitui a consulta inicial de B por uma consulta que também entrega o dono. O caminho estável dispensa o savepoint adicional.

Os totais efetivos da batida comum, a eventual perda de aproveitamento de memo, os 224, os 32 e o contador de `on_commit` permanecem [nao verificado]. Os selos relevantes estão em `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354,404-414,501-534`.

## 7. Qualidade dos testes da c11 e c12 [nao verificado]

Os REDs prendem a regra com testemunhas específicas.

- Piso e ausência alterados enquanto outra conexão aguarda C. `app/chamados/tests/test_emissao_reemite_c2.py:376-424,635-676`.
- Mudança do veto durante lavra, inclusive falha, com memo antigo de Empresa efetivamente instalado. `app/chamados/tests/test_emissao_reemite_c2.py:686-735`.
- Erro SQL real e persistência da aprovação. `app/chamados/tests/test_emissao_reemite_c2.py:736-817`.
- Parcial com primeiro julgamento, fato novo, falha depois de carimbar, lista sem fato novo e sem período. `app/ponto/tests/test_cobparc7_instante_do_ato.py:94-204`.

No diff das voltas, o MORDE original do piso conserva a exigência de destino e ganha a exigência de estado vivo. A fixture recebeu adesão anterior. `app/chamados/tests/test_emissao_reemite_c2.py:63-85`.

Esse MORDE isoladamente pode satisfazer sua asserção pela emissão interna do cartório seguida da costura. A c13 acrescenta outro MORDE que exige origem C2. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90-104`.

### Dublê de memória

O novo `.get()` devolve deliberadamente o mesmo objeto antigo. O teste também simula ausência de outras cobranças, trava e contexto sem tentativa de lavra. Portanto, ele continua exercitando a fixture vizinha e a chegada à costura. Sua capacidade de detectar releitura vencida ou falha concorrente é limitada. As quatro asserções finais permanecem efetivas. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-100,112-124`.

Já os testes originais da obra sobre justificativa tiveram asserções alteradas em razão da mudança expressa de regra para eleição e envelope. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113`, `app/ponto/tests/test_justificativa_celula_c14.py:47`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83`.

Execução dos REDs e morte dos mutantes [nao verificado].

## 8. Janela de Empresa e régua

Empresa e régua continuam tendo escritores independentes de C. `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1086-1108`.

A c12 melhora a atualidade da autorização pelo retrato sob C e pela repetição após a lavra. Permanece uma janela depois da última consulta até `abrir`, inclusive durante D1. A própria porta de nascimento também consulta novamente a régua. `app/chamados/reconciliador.py:1182-1209`, `app/chamados/models.py:1065-1069,1117-1120,1237-1246`.

A ausência de estabilidade conjunta continua sendo da mesma classe prevista no contrato da c11. A duração efetiva dessa janela em relação à main está [nao verificado]. Nenhuma mudança de classe demonstrada.

## 9. Instante da tentativa de lavra na c12

### Fora de outro julgamento

O transporte funciona no caminho ordinário. `_ctx_c2` captura o carimbo anterior e o relógio antes da chamada. `julgar_celula` recebe esse relógio, e a releitura posterior utiliza a ata atual com o par capturado. `app/chamados/reconciliador.py:894-899,1103-1109,1190-1194`.

Se a lavra falha antes de gravar, a ata ainda disponível e o par anterior permanecem consultáveis, desde que a transação esteja utilizável. `app/chamados/reconciliador.py:908-912,1201-1205`.

Se a célula inexistia, o callback registra `None` como anterior. O cartório retorna sem julgamento ao constatar ausência da célula. Uma emissão já classificada como tal encontra antes o veto da falta de protestos. `app/chamados/reconciliador.py:898,1083-1087`, `app/ponto/services/cartorio.py:2418-2420`.

### FILA 3 — tentativa durante outro ato do cartório

O par transportado é descartado sempre que existe algum `_tl.agora`, independentemente de o julgamento exterior conter o par colaborador-dia da tentativa. `app/chamados/reconciliador.py:1099-1109`.

Contraexemplo concreto no ramo:

1. O ato exterior julga A às 10h.
2. C2 tenta julgar B às 10h05, com julgamento anterior às 8h e fato novo às 9h.
3. A lavra de B grava 10h05 e restaura o contexto exterior.
4. A releitura despreza `(8h, 10h05)`.
5. `_ja_c2` procura B no mapa do ato de A e, ausente essa chave, devolve o carimbo novo de B.
6. A parcial pergunta por fato novo no intervalo posterior a 10h05 até 10h. O resultado é lista, mesmo com fato novo às 9h.

`app/ponto/services/cartorio.py:90-108,399-421,450-455,1108-1113,1263-1266`.

A emissão real da fábrica alcança C2 dentro do cartório. Contudo, o caminho nominal da fábrica pergunta pela ata do mesmo dia já lavrada. A produção efetiva do cenário de lavra aninhada de outro dia ainda está [nao verificado]. `app/chamados/services/fabrica_da_celula.py:139-157,160-177`, `app/ponto/services/cartorio.py:1169-1174`.

O contraexemplo é temporalmente incompatível com a contratação de transportar o par da tentativa pertinente. Classifico em fila pela falta de demonstração do produtor específico.

### Dia de hoje e teto

Para o mesmo instante, passar `agora` explicitamente conserva o cálculo de hoje, a conversão local e o teto do turno. O carimbo utiliza esse mesmo instante. `app/ponto/services/cartorio.py:2405-2417,2451-2456,2482-2485`, `app/ponto/portas/celula.py:1830-1837`.

A captura passou para a borda imediatamente anterior à chamada. Uma virada de dia entre essa captura e o ponto onde a main obtinha o relógio pode produzir diferença de instante. Sua ocorrência e consequência concreta estão [nao verificado]. [nao verificado]

Os casos de pré-adoção, nunca bateu e concordância descobertos pela lavra são recusas previstas pela autoridade vigente. `app/ponto/supra_juiz.py:385-388`, `app/ponto/services/cartorio.py:1513-1522`, `app/chamados/reconciliador.py:1083-1087`.

Cobrança comprovadamente devida que a main emite e a c12 cala em produção [nao verificado].

## 10. Classes

| Classe | Resultado |
|---|---|
| Segundo juiz | Os sete vetos reutilizam seus predicados. D1 reutiliza C8, `motivos_atendidos` e `dia_do_fato`. `app/chamados/reconciliador.py:1047-1130,1156-1172`. |
| Segundo escritor | A emissão segue por `abrir`, a costura por `reapontar_resolvedora` e a lavra pelo cartório. `app/chamados/reconciliador.py:899,1209-1221,1253`. |
| Relógio fora da borda | A tentativa captura seu relógio na entrada. A seleção indevida do relógio exterior está na fila 3. `app/chamados/reconciliador.py:897-899,1105-1108`. |
| Derivação paralela de dia | O novo leitor D1 utiliza o juiz de dia forte existente. A normalização anterior do dia continua presente. `app/chamados/reconciliador.py:1034,1171,1250`. |
| Órfão deixado pela volta | Nenhum órfão de código novo demonstrado. O callback, o gerador e a variável de classificação têm consumidores. `app/chamados/reconciliador.py:1044,1126,1188-1208`. |

**FILA 4 — comentário que ficou falso.**

A mensagem de `_ctx_c2` promete que a falha na nomeação nunca impede o nascimento. Na c12, uma tentativa que falhou pode revelar alteração do veto e levar legitimamente à recusa. O próprio RED desse caso exige a recusa. A mensagem deve refletir essa possibilidade. `app/chamados/reconciliador.py:908-911,1197-1208`, `app/chamados/tests/test_emissao_reemite_c2.py:733-734`.

## 11. c13

### Asserções e premissas

O diff x_13 conserva as asserções antigas dos quatro arquivos. A leitura dos cenários modificados confirma estes reforços.

| Arquivo | Verificação |
|---|---|
| `test_c2_le_o_protesto_que_cobra.py` | Conserva contagem unitária e destino, acrescenta origem C2, estado vivo e ata lavrada. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90-104`. |
| `test_emissao_reata_orfa.py` | Conserva cardinalidade, trilha, dedup e rollback. O teste do cron agora exige sucesso da emissão inicial. `app/chamados/tests/test_emissao_reata_orfa.py:111-143,165-181,276-364`. |
| `test_orfa_sem_candidato.py` | Conserva premissa morta e viva, alinhando a batida ao dia e verificando o universo de turnos abertos. `app/chamados/tests/test_orfa_sem_candidato.py:89-109,116-140`. |
| `test_cobparc_v4_procedentes.py` | O caso positivo passa pela ata real e introduz fato novo reconhecido pelo juiz. Conserva as três respostas esperadas. `app/ponto/tests/test_cobparc_v4_procedentes.py:230-290`. |

A contagem AST de exatamente 114 asserções originais, informada em x_15, está [nao verificado].

### Isolamento da emissão lateral

O isolamento permite testar a autorização do C2 depois da lavra real. Em produção, quando o cartório emite B primeiro, a chave do chamado coincide com a do C2. A releitura encontra B vivo e a porta `abrir` devolve o existente. `app/ponto/management/commands/detectar_ausencias.py:705-725`, `app/chamados/reconciliador.py:1038,1202-1221`, `app/chamados/models.py:1005-1024`.

Não encontrei nesse cenário uma cobrança dupla ou calada causada pela c13. A interação integral dos dois escritores com dedup, estados legados e efeitos síncronos permanece [nao verificado].

### RED da pré-adoção descoberta durante a lavra

**Morde estruturalmente.** A fixture exige protesto inicialmente cobrável, ausência de veto CVC, primeira batida posterior ao dia e inexistência de B. Após a lavra, exige `FURO_PRE_ADOCAO`, interseção vazia e CVC ainda sem veto. O espião exige que o C2 nem tente abrir a cobrança. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:106-133`.

O mutante que dispensa o protesto posterior pode chegar a `abrir`, mesmo que uma defesa posterior impeça a persistência. A asserção da chamada detecta esse desvio. `app/chamados/reconciliador.py:1083-1087,1204-1221`.

Morte efetiva do mutante M2 [nao verificado].

---

**Encaminhamento de pouso** [nao verificado]

Os dois bloqueios específicos da c10 fecham pela leitura dos novos caminhos. Há quatro achados em fila, conforme discriminados acima.

A aprovação do PRONTO permanece pendente de certificação executável. Para mão única, a regra exige suíte verde, mutantes e opus final. `CLAUDE.md:162-174`. [nao verificado]

Resultado de produção, incidência dos contraexemplos, minutos, tetos medidos e suíte integral [nao verificado]. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 19/12 08:09 · sessao 6e29eab5f4af · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code validar os dois REDs e o mutante | onde: app/chamados/tests/test_os6_relogio_memoria.py:696.

### D1 e D2 — Cura

O dublê passa a devolver um carregador de datas sem dono, respeitando o contrato de `app/escala/utils.py:85–143` e o vínculo falso de `app/chamados/tests/test_os6_relogio_memoria.py:694`.

A alteração está restrita à alimentação do dublê. As asserções foram preservadas. Juízes novos: 0. (`app/chamados/tests/test_os6_relogio_memoria.py:696–708`)

### D3 — Censo por leitura

Nenhum outro dublê foi identificado chegando ao import de `app/ponto/turnos.py:1815`.

- `app/ponto/tests/dia_batida_c1_apoio.py:144` substitui `papel_por_minuto_da_ata`.
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:154–164` substitui o pareador por um mock.
- `app/ponto/tests/test_os6_turno_aberto_saida.py:528` fornece seu próprio `turnos_do_colab`.
- `app/ponto/tests/test_juiz_unico_eventos.py:153–162` remove o módulo anterior para importar a implementação real.

### RED e mutante

- Saída às 01:01 — `app/chamados/tests/test_os6_relogio_memoria.py:643`.
- Batida futura fora da janela — `app/chamados/tests/test_os6_relogio_memoria.py:646`.

**Mutante proposto.** Retirar o argumento `donos_da_janela` acrescentado ao dublê. Espera-se reproduzir o `ImportError` em `app/ponto/turnos.py:1815`. Execução dos dois REDs, mutante e suíte inteira [nao verificado].

Sintaxe e contrato isolado conferidos com Python 3, sem Django. `git diff --check` passou para `app/chamados/tests/test_os6_relogio_memoria.py:697`.

### Diff integral

```diff
diff --git a/app/chamados/tests/test_os6_relogio_memoria.py b/app/chamados/tests/test_os6_relogio_memoria.py
index 974ec7b98..1153f2827 100644
--- a/app/chamados/tests/test_os6_relogio_memoria.py
+++ b/app/chamados/tests/test_os6_relogio_memoria.py
@@ -693,7 +693,9 @@ class ParHistoricoTest(TestCase):
             'escala.alimentacao': N(escalas_do_periodo_por_colab=lambda *a, **kw: {}, celulas_do_periodo=lambda *a: {},
                                     vinculo_do_dia=lambda *a, **kw: None),
             'escala.models': N(CelulaDia=N(PARES_PAUSA_DNA=()), EscalaColaborador=N(objects=Linhas())),
-            'escala.utils': N(marcos_dna_periodo=lambda *a, **kw: marcos),
+            'escala.utils': N(marcos_dna_periodo=lambda *a, **kw: marcos,
+                              donos_da_janela=lambda *a, **kw: lambda inicio, final: {
+                                  inicio + timedelta(days=i): None for i in range((final - inicio).days + 1)}),
         }):
             turnos = import_module('ponto.turnos')
             consulta = funcao('ponto/turnos.py', 'turnos_do_colab', vars(turnos).copy())
```

## 19/12 07:56 · sessao 2dd39dadd2ff · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 1 corrigido | proximo: Code validar o recorte [nao verificado] | onde: app/ponto/tests/test_teto_vira_aviso.py:871

**D1 — Cumprida.** A asserção exige igualdade de vínculo entre D e D+1, com mensagem explicando a continuidade que autoriza o fecho com aviso. Todas as demais asserções foram conservadas.

**D2 — Cumprida.** Nenhuma outra referência obsoleta encontrada. O controle `col129` cria deliberadamente uma troca artificial em fixture própria, conforme `app/ponto/tests/test_teto_vira_aviso.py:604-631`.

**Diff integral**

```diff
@@ -868,7 +868,8 @@ class TetoViraAvisoPortasTest(TestCase):
         self.assertEqual([x['ec'] for x in d['itens']],
                          [vinculo_do_dia_carregado(colab.pk, dia).pk for dia in (D - 2 * UM_DIA, D)])
         self.assertNotEqual(d['itens'][0]['ec'], d['itens'][1]['ec'])
-        self.assertNotEqual(d['itens'][1]['ec'], vinculo_do_dia_carregado(colab.pk, D + UM_DIA).pk)
+        self.assertEqual(d['itens'][1]['ec'], vinculo_do_dia_carregado(colab.pk, D + UM_DIA).pk,
+                         'A continuidade do vínculo entre D e D+1 autoriza o fecho com aviso.')
         # O resumo do command deve apresentar o mesmo universo misto.
         stdout = StringIO()
         with mock.patch('ponto.management.commands.lavrar_teto_do_dia.medir', return_value=d):
```

**LEI-AKITA**

- Origem — `app/ponto/turnos.py:1566`.
- Testemunha — `app/escala/alimentacao.py:240`.
- RED informado — desigualdade entre vínculos iguais (`75 == 75`), na linha 871.
- Mutante proposto — restaurar `assertNotEqual` na linha 871, reproduzindo o RED informado. [nao verificado]
- Juízes novos — 0.

**Verificação:** `git diff --check` limpo. Apenas o arquivo autorizado foi modificado. Django, suíte e mutante não executados. [nao verificado] [nao verificado]

## 19/12 07:54 · sessao 56f68025a40e · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED, mutantes e suite, seguido do opus | onde: app/ponto/tests/test_col129_teto_vira_lista.py:83

## Gabarito

- **D1:** o par de 25/10 exige `par separado`, preservando os três horários. A guarda exige vínculo presente e contínuo em todos os dias do par. (`app/ponto/tests/test_col129_teto_vira_lista.py:83`, `app/ponto/turnos.py:1563`)
- **D2:** novo teste com vínculo único desde 01/10, cobrindo 25 e 26/10, exige `jornada fechada, conferir o excesso` pela mesma porta de lavra e lista. (`app/ponto/tests/test_col129_teto_vira_lista.py:88`)
- **D3:** preservadas as expectativas de duas linhas, total 2, somente `self.sep` e dono `CADASTRO`. (`app/ponto/tests/test_col129_teto_vira_lista.py:78`, `:115`, `:122`)

## Diff entregue

```diff
diff --git a/app/ponto/tests/test_col129_teto_vira_lista.py b/app/ponto/tests/test_col129_teto_vira_lista.py
index 664394b16..e0253c353 100644
--- a/app/ponto/tests/test_col129_teto_vira_lista.py
+++ b/app/ponto/tests/test_col129_teto_vira_lista.py
@@ -1,12 +1,13 @@
 """COL129-TETO-x-PORTAO-26H e MOTOR-LE-O-TURNO 1/N -- um item C9 por par acima do teto.

 CASOS PELA REGRA (L-110):
-  * o mesmo colab tem um par diurno separado e um noturno fechado com aviso (21:30-05:42 que bate 17:30 -> 06:30);
+  * o mesmo colab sem vinculo tem um par diurno e um noturno separados;
     depois da lavra tem UMA linha C9 por par, com o horário real ao lado do cadastrado; o colab dentro do teto nao tem;
     SEM lavra ninguem tem (nao se inventa acusacao);
+  * com vinculo unico e continuo nos dois dias, o par noturno (21:30-05:42 que bate 17:30 -> 06:30) fecha com aviso;
   * contador == universo: `por_assinatura['C9']['ocorrencias']` e o `total` da lavra;
   * a lavra nao escreve batida nem celula (so `MetricaSnapshot`), e rodar 2x da o mesmo estado (1 snapshot);
-  * o dono mostrado sao os DOIS possiveis -- a lista nao decide.
+  * sem vinculo, o dono mostrado e CADASTRO, vindo do juiz do dono.
 """
 from django.utils import timezone
 import datetime
@@ -79,6 +80,28 @@ class TetoViraListaTest(TestCase):
         por_dia = {a['data']: a['detalhe'] for a in c9[self.sep.pk]}
         self.assertIn('par separado', por_dia['2026-10-11'])
         det = por_dia['2026-10-25']
+        self.assertIn('par separado', det)
+        self.assertIn('17:30', det)
+        self.assertIn('06:30', det)
+        self.assertIn('21:30-05:42', det, 'o cadastrado ao lado do real')
+
+    def test_MORDE_par_noturno_com_vinculo_continuo_fecha_com_aviso_na_lista(self):
+        from escala.models import EscalaColaborador, TipoEscala
+
+        colab = Colaborador.objects.create(cpf='[cpf]', nome='_C9L CONTINUO', empresa=self.sep.empresa,
+                                            posto=self.sep.posto, situacao='ativo', matricula_hasner=77903)
+        tipo = TipoEscala.objects.create(codigo='C9L-N', descricao='C9L noite', tipo_ciclo='6x1',
+                                         hora_inicio=NOITE[0], hora_fim=NOITE[1], noturno=True, folga_dia_semana='2',
+                                         template_nome='C9L noite', is_template=True, editavel=True)
+        EscalaColaborador.objects.create(colaborador=colab, posto=colab.posto, tipo_escala=tipo, ativa=True,
+                                         data_inicio=datetime.date(2026, 10, 1))
+        Batida.objects.create(colaborador=colab, timestamp=_ts(25, 17, 30), tipo='E', origem='app')
+        Batida.objects.create(colaborador=colab, timestamp=_ts(26, 6, 30), tipo='S', origem='app')
+
+        self._lavrar()
+        c9 = self._c9(self._lista())[colab.pk]
+        self.assertEqual([a['data'] for a in c9], ['2026-10-25'], 'uma linha para o par fechado')
+        det = c9[0]['detalhe']
         self.assertIn('jornada fechada, conferir o excesso', det)
         self.assertIn('17:30', det)
         self.assertIn('06:30', det)
```

## RED-CERTO — Mutantes propostos

**Mutante 1 — apaga o fecho com aviso.** A jornada com vínculo contínuo cai na declaração de par separado, devendo falhar na legenda exigida pelo teste novo. (`app/ponto/tests/test_col129_teto_vira_lista.py:105`, `app/ponto/turnos.py:1566-1572`) [nao verificado]

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1566,5 +1566,1 @@
-                if continuo and (segmento is None or segmento[0] <= inicio <= fim <= segmento[1]):
-                    turnos[i] = _materializar_fecho_com_aviso(aberto, orfa, dia, marcos, teto_s, vao_s)
-                    del turnos[j]
-                    continue
         if separado is not None:
```

**Mutante 2 — admite ausência de dono como continuidade.** Dois dias com dono `None` passam na comparação de igualdade, devendo falhar na asserção D1. (`app/ponto/turnos.py:1563`, `app/ponto/tests/test_col129_teto_vira_lista.py:83`) [nao verificado]

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1563,3 +1563,3 @@
-                    continuo = dono is not None and all(
+                    continuo = all(
                         donos.get(inicio + datetime.timedelta(days=k)) == dono
                         for k in range((fim - inicio).days + 1))
```

## Verificação

- `git diff --check` e compilação em memória passaram.
- Diff restrito a `app/ponto/tests/test_col129_teto_vira_lista.py:1`.
- Data fixa preservada (`app/ponto/tests/test_col129_teto_vira_lista.py:42`).
- Django, RED, mutantes e suite [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/turnos.py::parear_turnos, testemunha=escala/alimentacao.py::vinculo_do_dia, RED=app/ponto/tests/test_col129_teto_vira_lista.py, quem-mais-le=ninguem, juizes novos=0, padrao=juiz unico.

## 19/12 07:52 · sessao 98e7829c9896 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde 1 | proximo: homologação pelo Code e opus | onde: app/ponto/motor_calculo_v2.py:2189.

## Diff entregue

```diff
@@ -2185,10 +2185,11 @@ class MotorBase:
         if not pagos:
             return
         pagos = sorted(pagos, key=lambda p: p.entrada)
-        dobra = self._feriado_dobra_no_dia(dia)
-        if dobra:
+        dobra = False
+        if self._feriado_dobra_no_dia(dia):
             partes = sorted(pagos + creditos, key=lambda p: p.entrada)
             self._escrever_dobra_do_dia(partes, reapuracao=True)
+            dobra = True
```

A pergunta ao juiz ocorre uma única vez na função. O indicador da reapuração nasce no ramo positivo e alimenta o leitor em `app/ponto/motor_calculo_v2.py:2199`.

## Evidência executada

- **RED da base** — uma violação em `app/ponto/motor_calculo_v2.py:2191`.
- **Entregue** — `violacoes_da_dobra` devolveu `[]` (`app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:180`).
- **Mutante** — uma violação, com o motivo `chamada do escritor sem o juizo positivo do dia`, em `app/ponto/motor_calculo_v2.py:2191`.

A função pura foi executada com Python 3, utilizando o universo de fontes do próprio selo (`app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:264`).

## Mutante

Restaura a pergunta indireta que o selo rejeita.

```diff
-        dobra = False
-        if self._feriado_dobra_no_dia(dia):
+        dobra = self._feriado_dobra_no_dia(dia)
+        if dobra:
             partes = sorted(pagos + creditos, key=lambda p: p.entrada)
             self._escrever_dobra_do_dia(partes, reapuracao=True)
-            dobra = True
```

## Fechamento

- Único arquivo alterado — `app/ponto/motor_calculo_v2.py:2188`.
- Zero juízes novos. Zero testes novos. [nao verificado]
- `git diff --check` limpo. Ausência de `__pycache__` conferida.
- Suíte Django e homologação final [nao verificado]. [nao verificado]

## 19/12 07:48 · sessao fa167b688b7f · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir REDs, mutantes e fixture externa ao brief | onde: app/ponto/tests/test_col129_teto_vira_lista.py:82

## 1. Construção

**Seis arquivos alterados. 340 linhas inseridas, 102 removidas.** Diff conferido.

| Arquivo | Diff | Alteração |
|---|---:|---|
| `app/ponto/turnos.py:1553` | +55 / −78 | Guarda de continuidade e retirada da composição. |
| `app/escala/utils.py:85` | +75 / −2 | Alimentação dos donos pela juíza existente, sob demanda. |
| `app/core/tests/test_medida_turno_do_par.py:141` | +1 / −4 | Atualização da composição registrada. |
| `app/ponto/tests/test_contract_no_batida_date.py:367` | +1 / −0 | Registro da projeção civil usada pela guarda. |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389` | +155 / −11 | REDs e gabaritos da virada. |
| `app/ponto/tests/test_teto_vira_aviso.py:500` | +53 / −7 | Fixture contínua de col129 e RED da troca artificial. |

`motor_calculo_v2.py` permanece fora do diff.

### Continuidade

A guarda exige um dono presente e idêntico em cada dia entre o menor e o maior dos dias das peças, do fecho proposto e das marcas, inclusive entrada e saída. O segmento histórico também delimita a autorização. `app/ponto/turnos.py:1553-1572`.

A composição, os adiamentos e o `Counter` correspondente foram retirados. `_pks_do_turno` permanece disponível aos demais consumidores. `app/ponto/turnos.py:38,46,1575,1967-2044,2242`.

### Alimentação

O DNA e os papéis transportam uma consulta aos proprietários dos dias. A alimentação usa exclusivamente `vinculo_do_dia` e seus carregadores. `app/escala/utils.py:85-169`, `app/escala/alimentacao.py:240-298,346-371`.

O mapa de papéis vazio conserva valor lógico verdadeiro enquanto carrega essa alimentação, permitindo sobreviver ao `or None` do motor partido. Suas chaves e valores continuam representando os papéis da ata. `app/ponto/turnos.py:1620-1627,1823`, `app/ponto/motor_calculo_v2.py:523-551`.

O turno vivo passou a receber também o DNA da janela, usando a carga de células compartilhada com a ata. Essa alteração permite alcançar o julgamento do teto civil pela mesma geometria. O impacto sobre os demais casos de presença está [nao verificado]. `app/ponto/turnos.py:2340-2399`.

### Portas

| Porta | Alimentação |
|---|---|
| Histórico | `app/ponto/turnos.py:2040` |
| Financeira por fatia | `app/ponto/services/fechamento.py:404-417` |
| Espelho | `app/ponto/services/espelho.py:1191,1225` |
| Dia do motor | `app/ponto/motor_calculo_v2.py:983-985` |
| Turno vivo | `app/ponto/turnos.py:2398-2399` |
| Tentativa da API | `app/api/views.py:591`, `app/api/views_core.py:574`, `app/ponto/turnos.py:3159` |

Chamadas geométricas avulsas conservam o gabarito puro quando todas as marcas carecem do atributo `colaborador_id` e a alimentação de vínculo está ausente. As fixtures puras de C9 usam essa representação. `app/ponto/turnos.py:1558-1559`, `app/ponto/tests/test_teto_vira_aviso.py:47-74`.

**Limite da alimentação:** o partido chamado sem células alimentadas ainda pode perder o dono ao projetar o DNA. Nesse caso, a guarda conserva a separação das marcas reais, conforme D5. `app/ponto/motor_calculo_v2.py:523-551`, `app/ponto/turnos.py:1556-1566`. Execução [nao verificado].

## 2. Asserções antigas alteradas

| Caso | Gabarito anterior → atual | Motivo |
|---|---|---|
| R4 | Um fechado → aberto e órfã. C9 fechado → separado. | Troca de dono. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:515-522` |
| Templates diferentes | Um fechado → duas peças e C9 separado. | Continuidade depende do vínculo. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:524-531` |
| Duas órfãs | Duas peças → três peças. E–S1 fechado → E aberta e S1 órfã. C9 fechado → separado. | Preservação das três marcas e do carimbo de E–S1. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:570-582` |
| Três vínculos sem reivindicação concorrente | Um fechado → duas peças. C9 fechado → separado. | A concordância geométrica perdeu a autorização de compor vínculos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:601-608` |

A fixture de col129 passou a ter vínculo contínuo. No misto, permanece a troca diurno–noturno em D. As asserções dos onze mais três pares foram preservadas. `app/ponto/tests/test_teto_vira_aviso.py:500-523,540-582`.

## 3. REDs pelas portas reais

Todos escritos com relógio fixo. Execução e motivo efetivo de falha [nao verificado].

| RED | Teste | [nao verificado]
|---|---|
| B1 — 1.050/732 min | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619` |
| B1 — dissenso de 870 min | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:533` |
| B2 — tentativa R4 | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389` |
| B2 — vínculo contínuo | Controle chamado pelo RED R4. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:408-423` |
| R5 — 780/732 min dentro de A | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631` |
| Motor partido, papéis vazios | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425` |
| A→B→A | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:457` |
| Dia sem dono | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:470,546` |

O RED próprio da troca artificial de col129 inclui histórico, tentativa, marca gravada, motor, dia do motor, turno vivo, espelho e C9. `app/ponto/tests/test_teto_vira_aviso.py:604`.

## 4. Sete mutantes para o rito RED-CERTO

Cada bloco representa uma mutação independente. A morte indicada é a esperada por leitura estática [nao verificado].

**M1 — Autorizar incondicionalmente quando faltar segmento.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1566 +1566 @@
-                if continuo and (segmento is None or segmento[0] <= inicio <= fim <= segmento[1]):
+                if segmento is None or (continuo and segmento[0] <= inicio <= fim <= segmento[1]):
```

RED esperado: dissenso financeiro de 1.050 min. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619`.

**M2 — Retirar a guarda do histórico.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1566 +1566 @@
-                if continuo and (segmento is None or segmento[0] <= inicio <= fim <= segmento[1]):
+                if segmento is not None or continuo:
```

RED esperado: R4, duas peças após a gravação. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389,515`.

**M3 — Conferir exclusivamente o dia do fecho.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1555 +1555 @@
-                inicio, fim = min(dias), max(dias)
+                inicio = fim = dia
```

RED esperado: adversarial de 1.050 min. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619`.

**M4 — Usar marcos como identidade do vínculo.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1561 +1561 @@
-                    donos = carregar_donos(inicio, fim)
+                    donos = marcos_por_dia
```

RED esperado: R4 com templates idênticos pela porta do motor. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389`.

**M5 — Comparar somente os extremos.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1563,3 +1563 @@
-                    continuo = dono is not None and all(
-                        donos.get(inicio + datetime.timedelta(days=k)) == dono
-                        for k in range((fim - inicio).days + 1))
+                    continuo = dono is not None and donos.get(fim) == dono
```

RED esperado: A→B→A. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:457`.

**M6 — Desligar o aviso para qualquer colaborador com vários donos na janela.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1563 +1563,2 @@
-                    continuo = dono is not None and all(
+                    continuo = dono is not None and len({
+                        v for v in donos.values() if v is not None}) == 1 and all(
```

RED esperado: R5, fecho legítimo dentro de A, com B presente na janela financeira. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631`.

**M7 — Deixar o mapa de papéis vazio desaparecer no motor partido.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1627 +1627 @@
-        return bool(len(self)) or hasattr(self, 'donos_da_janela')
+        return bool(len(self))
```

RED esperado: controle interno do partido, que deve fechar mesmo com zero papéis publicados. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425-455`.

## 5. Consultas

A alimentação reaproveita candidatos fornecidos e geradoras carregadas. Dias que exigem uma carga adicional são resolvidos em lote, com resultado armazenado para o julgamento. `app/escala/utils.py:85-144`.

Selos de custo identificados para a certificação:

- Partido alimentado e carga direta de vínculos: `app/ponto/tests/test_o142_turno_invariante_na_janela.py:447-448,649`.
- Turno vivo singular e em lote: `app/ponto/tests/test_colabs_em_turno_stored.py:46,164`.
- Página situacional: `app/colaboradores/tests/test_situacional_pergunta_em_lote.py:94`.
- Painel operacional: `app/core/tests/test_e4_7iii_lote_d4.py:47`.
- Presença operacional: `app/core/tests/test_e4_7iii_painel_e_presenca.py:305`.
- Grade alimentada: `app/escala/tests/test_grade_alimentada.py:45`.
- Chokepoint da batida: `app/ponto/tests/test_selo_chokepoint_escrita.py:380,394,404`.
- Teto de consultas da API: `app/api/tests/test_f2_teto_consultas_app.py:54`.

Contagens executadas [nao verificado].

## 6. Achado fora do brief

A fixture de `app/ponto/tests/test_col129_teto_vira_lista.py:44-61` cria colaboradores e batidas sem vínculo, fornece DNA por mock e exige a legenda de jornada fechada com aviso em `:82`.

Essa expectativa conflita com D1. O resultado esperado pela nova guarda é **par separado**. A fixture externa aos seis arquivos permanece pendente de adequação. Falha efetiva [nao verificado].

## 7. Conferência estática

- Sintaxe AST dos seis arquivos conferida.
- Censo estático com 9 pareadores e 47 derivações, mantendo os contadores registrados em `app/core/tests/test_medida_turno_do_par.py:131`.
- A composição registrada perdeu também a referência a `_pks_do_turno`, cuja função continua existente. Sua única ligação ao fechamento estático anterior vinha da composição retirada. `app/core/tests/test_medida_turno_do_par.py:133`, `app/ponto/turnos.py:2242`.
- Registro civil conferido nos dois arquivos de produção. `app/ponto/tests/test_contract_no_batida_date.py:367`.
- `git diff --check` verde. HEAD conferido em `656459b2053292e7965a841fcfe538a5c170da07`.

**Suíte Django, REDs, mutantes e selos de consultas [nao verificado].** A certificação cabe ao Code e ao opus verificador. [nao verificado]

**LEI-AKITA** — origem `app/ponto/turnos.py:1566`, testemunha `app/escala/alimentacao.py:240-298`, REDs B1/B2/R5 acima, leitores motor, fatia, espelho, API, turno vivo e histórico, juízes novos 0, padrão juiz único.

## 19/12 07:38 · sessao 3b930890ae4d · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde 2 | proximo: Code certificar os seis casos, mutantes e inteira | onde: app/ponto/services/cartorio.py:1495.

**Entrega:** quatro arquivos alterados. Os dois REDs executáveis isoladamente por AST foram reproduzidos na base e passaram na cópia. Os cinco mutantes provocaram falhas nas fatias das asserções existentes. A certificação integral permanece [nao verificado].

## D1 a D5

| Decisão | Alteração | Referência |
|---|---|---|
| D1 | Os dois ramos voltam a chamar diretamente `_regra_do_dia` em `regra=`. `incluir_efeito` é calculado junto de `incluir_razoes` no ramo com batida. | `app/ponto/services/cartorio.py:1485`, `:1495`, `:1626`, `:1657` |
| D2 | Ambiente do OS6 recebe `incluir_efeito=True`. | `app/ponto/tests/test_os6_lastro_sem_banco.py:48` |
| D3 | C2b afirma que o efeito existe e incorpora o valor da própria grade aos insumos esperados. | `app/ponto/tests/test_x1_folga_sem_adesao.py:135`, `:148` |
| D4 | Cadastro pela tela preservado. `desconto_especial` recebe explicitamente a faixa `atestado` mediante `patch.dict`, com limpeza registrada por `enterContext`. | `app/ponto/tests/test_abono_le_catalogo.py:59–63` |
| D5 | Censo dos demais consumidores concluído sem identificar outra alteração necessária. | Referências abaixo. |

### Censo D5

- `app/ponto/tests/test_e3_nb_impressao_memoria.py:22`, `:98`, `:402–412` recompõe a impressão de ausência em novembro com versão 4 explicitamente fixada.
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:143–150` usa grade sintética e versão `None`.
- `app/ponto/tests/test_x1_folga_sem_adesao.py:173–196` recompõe a impressão de ausência aguardando decisão. A própria grade exclui essa cobertura.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1455–1463` intercepta a impressão real, repassando seus argumentos.
- `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:177` já contempla a retirada do efeito no seu mutante.

## Os seis REDs da base

Evidência da inteira de 20.858 testes fornecida no anexo x_3. [nao verificado]

| Teste | Motivo do RED na base | [nao verificado]
|---|---|
| `test_relavra_e_idempotencia_com_batida` | Recusa de `desconto_especial` sem faixa. `app/ponto/tests/test_abono_le_catalogo.py:84` (base). |
| `test_relavra_e_idempotencia_sem_batida` | Mesma recusa. `app/ponto/precedencia.py:109`. |
| `test_so_ausencia_aprovada_transporta_o_efeito` | Mesma recusa ao julgar. `app/ponto/tests/test_abono_le_catalogo.py:166` (base). |
| `test_cartorio_lavra_ids_dos_chamados_que_protestaram` | `NameError` de `regra` na fatia executada. `app/ponto/services/cartorio.py:1631` (base). Reproduzido localmente. |
| `test_c2b_folga_com_ausencia_parcial_aprovada_guarda_o_marcador` | Impressão esperada sem o efeito da ausência. `app/ponto/tests/test_x1_folga_sem_adesao.py:148` (base). |
| `test_a_regra_vem_do_helper_unico_e_nao_de_conta_propria` | `ast.Name` onde o selo exige `ast.Call`. `app/ponto/tests/test_o219_versao_da_regra.py:241`. Reproduzido localmente. |

## Mutantes

Todos foram exercitados em memória, mediante extração das funções e asserções reais. Nenhum teste novo foi necessário para os cinco mutantes nas fatias exercitadas. A execução integral dos respectivos testes permanece [nao verificado]. [nao verificado]

### M2 — Ata sem o efeito

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -814,3 +814,1 @@
-    if incluir_efeito and 'ausencia_efeito' in dia:
-        _ata['ausencia_efeito'] = dia['ausencia_efeito']
     if incluir_razoes and _ata['n_orfas']:
```

**RED observado na fatia:** `None != 'desconta'`.

Testes que mordem `test_relavra_e_idempotencia_sem_batida` e `test_relavra_e_idempotencia_com_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:109`.

### M12 — Retirada da versão 6

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -164,1 +163,0 @@
-    (6, '2026-11'),
```

**RED observado na fatia:** `5 != 6`.

Teste que morde `test_horizonte_e_ata_09_sem_efeito`, em `app/ponto/tests/test_abono_le_catalogo.py:146`.

### M13 — Impressão sem o efeito

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -592,3 +592,1 @@
-    if ausencia_efeito is not None and (regra or 0) >= 6:
-        partes.append('ausencia_efeito:%s' % ausencia_efeito)
     return hashlib.sha256('|'.join(partes).encode()).hexdigest()[:64]
```

**RED observado na fatia:** impressões de `desconta` e `suprime` iguais.

Teste que morde `test_horizonte_e_ata_09_sem_efeito`, em `app/ponto/tests/test_abono_le_catalogo.py:157–159`.

### N1 — Efeito incondicional com batida

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1627,1 +1627,1 @@
-        incluir_efeito = (_regra_do_dia(data) or 0) >= 6
+        incluir_efeito = True
```

**RED observado na fatia:** presença indevida de `ausencia_efeito` na ata v5.

Teste que morde `test_relavra_e_idempotencia_com_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:90`.

### N2 — Efeito incondicional sem batida

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1485,1 +1485,1 @@
-                ata_do_dia(_dia_nb, marcos, dna=cel.dna, incluir_efeito=(_regra_do_dia(cel.data) or 0) >= 6)
+                ata_do_dia(_dia_nb, marcos, dna=cel.dna, incluir_efeito=True)
```

**RED observado na fatia:** presença indevida de `ausencia_efeito` na ata v5.

Teste que morde `test_relavra_e_idempotencia_sem_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:90`.

## Linhas não provadas integralmente

- Lavra e persistência pelos dois ramos de `_julgar_colab_corpo` — `app/ponto/services/cartorio.py:1484–1498`, `:1626–1660` [nao verificado].
- Cadastro pela tela, relavra, aprovação e limpeza da faixa durante o ciclo completo do teste — `app/ponto/tests/test_abono_le_catalogo.py:59–63`, `:75–174` [nao verificado].
- As duas igualdades de impressão de C2b com ORM — `app/ponto/tests/test_x1_folga_sem_adesao.py:150`, `:166` [nao verificado].
- Inteira após a cura e execução integral dos mutantes [nao verificado].

Os quatro arquivos compilam em memória e `git diff --check` passou. Django não foi executado. Nenhum bytecode foi gerado. [nao verificado]

**LEI-AKITA:** juiz único preservado em `app/ponto/services/cartorio.py:1411–1414`. Juízes novos: zero.

## 19/12 07:32 · sessao b628c24ccd31 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar ruff | onde: app/ponto/tests/test_intervalo_he_parcela_f13.py:186

**Cura D1 e D2 aplicada. Diff integral:** [nao verificado]

```diff
diff --git a/app/ponto/tests/test_intervalo_he_parcela_f13.py b/app/ponto/tests/test_intervalo_he_parcela_f13.py
index 191020ca9..23f3fa685 100644
--- a/app/ponto/tests/test_intervalo_he_parcela_f13.py
+++ b/app/ponto/tests/test_intervalo_he_parcela_f13.py
@@ -183,16 +183,16 @@ class IntervaloHEParcelaF13Test(SimpleTestCase):
                 motor._previsto_min = {DIA: 480}
                 motor._intervalo_desc_min = {DIA: 60}
 
-                def parcela(a, z, base):
+                def parcela(motor, a, z, base):
                     p = PeriodoCalculo(entrada=instante(a), saida=instante(z),
                                        efetivo_entrada=instante(a), efetivo_saida=instante(z),
                                        minutos_trabalhados=base)
                     motor._escrever_he_por_par(p, base, p.efetivo_entrada, DIA)
                     return p
 
-                primeira = parcela('00:00', '09:00', 540)
-                segunda = parcela('09:15', '18:15', 540)
-                credito = parcela('18:30', '18:40', 10)
+                primeira = parcela(motor, '00:00', '09:00', 540)
+                segunda = parcela(motor, '09:15', '18:15', 540)
+                credito = parcela(motor, '18:30', '18:40', 10)
                 credito.minutos_intrajornada_indenizada = 30  # destino único do juiz
                 motor._reapurar_he_das_parcelas([segunda, primeira], [credito], DIA)
                 self.assertEqual([p.minutos_intrajornada_indenizada for p in (primeira, segunda, credito)],
```

**Verificações**

- Sintaxe válida. A tabela de símbolos confirma que `motor` passou de variável livre a parâmetro local. [nao verificado]
- Nenhuma asserção, valor, caso ou nome de teste mudou. Confirmado por comparação da AST integral. [nao verificado]
- `git diff --check` passou. Único arquivo alterado: `app/ponto/tests/test_intervalo_he_parcela_f13.py:186`.
- Juízes novos: zero.

**RED e mutante**

O mutante consiste em reverter as quatro linhas alteradas, restaurando a captura de `motor` em `parcela`, na linha 190.

- Ruff B023 na base e no mutante: [nao verificado].
- Ruff na cura: [nao verificado]. Executável indisponível no ambiente.
- Django e suíte: [nao verificado], conforme instrução. [nao verificado]

Certificação reservada ao Code e ao opus verificador.

## 19/12 07:28 · sessao c0fd6e276fab · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar ruff, suite e mutantes | onde: app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90

## 1. Entrega

Os quatro arquivos de teste foram editados. As **114 asserções originais permanecem intactas**, conferidas por comparação AST com as cópias anteriores à edição. [nao verificado]

A emissão lateral do cartório foi isolada conforme o precedente de `app/ponto/tests/test_cobparc7_instante_do_ato.py:148`. Os cenários positivos exigem chamado vivo com origem `reconciliador_c2`.

## 2. Censo dos nove vermelhos e da parcial

| Teste | Premissa antiga | Premissa nova | Fundamento em produção | [nao verificado]
|---|---|---|---|
| `test_MORDE_furo_sem_cobranca_emite` | Nunca bateu | Par aprovado na véspera e emissão pelo C2 | `app/ponto/supra_juiz.py:419` |
| `test_MORDE_falha_da_trilha_do_nascimento_preserva_emissao_e_reate` | Nunca bateu | Adesão anterior e isolamento da emissão lateral | `app/chamados/models.py:3693` |
| `test_MORDE_falha_da_trilha_do_reate_preserva_emissao_e_reate` | Nunca bateu | Adesão anterior e reate real | `app/chamados/services/disputa_emissao.py:490` |
| `test_MORDE_repetir_o_fato_nao_acrescenta_trilha_de_nascimento_ou_reate` | Nunca bateu | Emissão inicial válida, seguida da repetição | `app/chamados/services/disputa_emissao.py:435` |
| `test_MORDE_trilha_de_falha_do_reate_apos_rollback` | Nunca bateu | Reate real com origem registrada antes do rollback | `app/chamados/services/disputa_emissao.py:496` |
| `test_orfao_nasce_com_o_chamado_do_dia` | Nunca bateu | Adesão anterior ao furo cobrável | `app/chamados/services/disputa_emissao.py:490` |
| `test_saida_sem_entrada_tambem` | Nunca bateu, inclusive sem saída | Adesão anterior e saída aprovada no dia cobrado | `app/ponto/services/triagem_batida.py:715` |
| `test_premissa_morta_SEM_o_juiz_de_acordo_nao_carimba_reemite` | Nunca bateu | Adesão anterior, núcleo sem turno aberto e pergunta viva | `app/chamados/reconciliador.py:343` |
| `test_premissa_viva_reemite_e_reata` | Entrada posterior ao dia cobrado | Entrada, turno materializado e pergunta no mesmo dia, conferidos pelo leitor real | `app/chamados/reconciliador.py:84` |
| `test_RED_parcial_com_periodo_o_resto_e_reemitido` | Sem adesão e foto sobrescrita | Adesão anterior, ata real da parcial e ampliação da declaração como fato novo | `app/ponto/services/cartorio.py:383`, `app/ponto/supra_juiz.py:419` |

**Localização da entrega**

- [test_c2_le_o_protesto_que_cobra.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90)
- [test_emissao_reata_orfa.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_emissao_reata_orfa.py:58)
- [test_orfa_sem_candidato.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_orfa_sem_candidato.py:31)
- [test_cobparc_v4_procedentes.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/ponto/tests/test_cobparc_v4_procedentes.py:212)

Resultado dos dez cenários após a edição [nao verificado].

### Decisão sobre a parcial — D5

A primeira declaração cobre 08h–11h e aciona a lavra real. A fixture exige `furo`, `FURO_SEM_COBRANCA`, cobertura parcial e somente S17 apagada. Depois, amplia a declaração até 12h, mediante atualização do fato, preservando integralmente a ata anterior. O leitor real `houve_fato_novo` deve reconhecer a alteração antes da emissão pelo C2. `app/ponto/tests/test_cobparc_v4_procedentes.py:230-280`.

A produção efetiva dessa ata e o cumprimento de D5 dependem da execução pelo Code [nao verificado].

## 3. Asserções originais preservadas

| Arquivo | Originais | Acrescentadas | Retiradas |
|---|---:|---:|---:|
| `test_c2_le_o_protesto_que_cobra.py` | 6 | 19 | 0 |
| `test_emissao_reata_orfa.py` | 62 | 11 | 0 |
| `test_orfa_sem_candidato.py` | 14 | 11 | 0 |
| `test_cobparc_v4_procedentes.py` | 32 | 15 | 0 |
| **Total** | **114** | **56** | **0** |

Contagem conferida estaticamente por função nos quatro arquivos entregues.

### Emissão e trilha

- Pré-adoção, indefinida e concorde continuam com zero chamados. Furo cobrável continua exigindo um chamado e destino preenchido. `test_c2_le_o_protesto_que_cobra.py:74-99`.
- Trilha de nascimento com destino original, cardinalidade de um ou dois eventos, ordem dos eventos, descrição, conteúdo e reconstrução do destino e carimbo. `test_emissao_reata_orfa.py:89-109`.
- Órfã com destino, módulo `batida_ausente`, data correta e ausência de materialização. Saída sem entrada com destino. Cron com zero reates posteriores. `test_emissao_reata_orfa.py:111-143`.
- Controles de desligado, pré-adoção, materialização pelo C1 e retenção na competência entregue. `test_emissao_reata_orfa.py:145-274`.
- Chamado preexistente com mesmo identificador e contagem unitária. `test_emissao_reata_orfa.py:165-181`.
- Rollback com uma tentativa, retorno verdadeiro, destino intermediário existente, destino final nulo, ausência de materialização e chamado intermediário desfeito. `test_emissao_reata_orfa.py:276-307`.
- Repetição com destino preenchido, uma pergunta e trilha idêntica. `test_emissao_reata_orfa.py:309-323`.
- Falhas de auditoria com uma tentativa referente à pergunta testada, destino preservado, ausência de materialização, chamado existente e conteúdo original do evento sobrevivente. `test_emissao_reata_orfa.py:325-364`.
- Reate histórico com célula, data, destino, materialização, pergunta morta, histórico resolvido e contagem unitária. `test_emissao_reata_orfa.py:366`.

### Premissas e parcial

- Premissa morta com pergunta viva, um reate, nenhum carimbo, nenhuma resposta ou validação, disputa aberta, destino preenchido e origem C2. `test_orfa_sem_candidato.py:89-105`.
- Premissa viva com um reate, ausência de materialização, destino preenchido, origem C2 e data correta. `test_orfa_sem_candidato.py:130-136`.
- Cobertura parcial conforme parâmetro, declaração parcial com uma emissão, atestado integral com zero e parcial sem fato novo com zero. `test_cobparc_v4_procedentes.py:247-290`.
- Asserções dos cenários de grade noturna, leitura da célula, âncora, desempate, calendário e auditoria dos espelhos preservadas. `test_cobparc_v4_procedentes.py:81`, `:109`, `:136`, `:163`, `:296`, `:326`.

## 4. Mutantes de produto — RED-CERTO

Os três diffs abaixo tiveram correspondência textual e sintaxe conferidas em memória. A morte dos mutantes permanece [nao verificado].

### M1 — C2 deixa de emitir em dia cobrável

Deve morrer em `test_MORDE_furo_sem_cobranca_emite`, que exige `n == 1`. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:96`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1206,6 +1206,8 @@
                         return False
                     if _outra_cobranca_responde():
                         return False
+        if not _costura_no_vivo:
+            return False
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

### M2 — C2 ignora os protestos depois da lavra

Acrescentei `test_RED_pre_adocao_descoberta_na_lavra_veta_a_emissao`. A foto inicial admite cobrança, mas a primeira batida posterior ao dia deve levar a lavra real a `FURO_PRE_ADOCAO`. A testemunha de `abrir` exige que o C2 sequer tente a emissão. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:106`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1080,7 +1080,7 @@
         # celula, `batida_ausente` nao nasce: corte 10/09, ver `ponto/marcos.py::celula_veta_cobranca`).
         from escala.models import CelulaDia as _Cel_c2
         from ponto.services.furos_sem_cobranca import PROTESTOS_QUE_COBRAM as _PQC_c2
-        if not costura_no_vivo:
+        if not costura_no_vivo and instante_lavra is None:
             _prot_c2 = _Cel_c2.objects.filter(colaborador_id=colab.pk, data=data_ctx).values_list(
                 'protestos', flat=True).first()
             if not (set(_prot_c2 or []) & set(_PQC_c2)):
```

### M3 — C2 abre o chamado e deixa a pergunta órfã

Deve morrer em `test_orfao_nasce_com_o_chamado_do_dia`, que exige o destino persistido e confere a trilha do reate. `app/chamados/tests/test_emissao_reata_orfa.py:111-125`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1250,6 +1250,8 @@
         _d_c2 = dia_do_turno_da_celula(_dt.date.fromisoformat(str(data_ctx)[:10]))  # dia do chamado do dia (P13)
     except ValueError:
         _d_c2 = None          # contexto sem dia parseavel: a porta nao data
+    if ch_novo.status_local in VIVOS:
+        return True
     _ok, _mot = reapontar_resolvedora(p, ch_novo, data_evento=_d_c2, religar_celula=True)
     if not _ok:
         _log.info('E4-c: costura recusada pergunta=%s -- %s', p.pk, _mot)
```

## 5. Verificação pendente

- Sintaxe Python dos quatro arquivos conferida em memória.
- Ruff indisponível no ambiente local (`No module named ruff`). Resultado [nao verificado].
- Suíte Django, RED e morte dos mutantes [nao verificado]. [nao verificado]
- Tetos 224 e 32 preservados na fonte. Medição [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291`, `:296`.
- Certificação pelo Code e opus pendente [nao verificado].

**LEI-AKITA:** origem=fixtures dos quatro arquivos de teste, testemunha=lavra real do cartorio, RED=9 vermelhos da volta c12, quem-mais-le=ninguem, juizes novos=0, padrao=n/a (instrumento). [nao verificado]

## 19/12 07:15 · sessao b8d7feadd288 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, mutantes e volta intermediaria | onde: app/ponto/services/dia_pago.py:399

Construção entregue na cópia da base `c9cb5068b1b59cdfe5e8c4dbe3c646aaf85d3dd8`. Checagem estática de sintaxe dos 13 arquivos Python e `git diff --check` concluídos. Suite e RED-CERTO **[nao verificado]**.

## 1. Mudanças por decisão

| Decisão | Implementação | Onde |
|---|---|---|
| D1 | A ausência vencedora da cobertura fornece `ausencia_efeito` pelo catálogo vigente. | `app/escala/utils.py:1312,1335` |
| D1 | O cartório lavra a chave e o leitor da célula a transporta. | `app/ponto/services/cartorio.py:814-815`, `app/escala/services/leitor_celula.py:566-567` |
| D2 | SUPRIME retira o dia do previsto exigível. O cap diário resulta em realizado zero. DESCONTA conserva o previsto e elimina o abono. ABONA cobre o descoberto. | `app/ponto/services/dia_pago.py:429-440` |
| D3 | O mensal materializa os três totais e a quantidade de dias pelos mapas do derivador. Os dias incertos são contados dentro do previsto exigível. | `app/ponto/services/fechamento.py:1324-1349` |
| D4 | O predicado de afastamento integral alimenta o classificador legado e a regra (i) das parciais. Órfã conserva precedência. | `app/folha/causas.py:28-37,80-89,162-164` |
| D4 | A foto lê a causa gravada. O caminho ao vivo usa o derivador e o classificador existentes. | `app/folha/export.py:1243-1247,1269-1283` |
| D4 | Mapeamento de `afastado` para `TIPO_SEM_CAUSA` e rótulo na tela. | `app/folha/retrato_folha.py:295`, `app/templates/ponto/_fech_linha.html:6-8,37` |
| D5 | Versão 6 com horizonte `2026-11`. O efeito participa da impressão nos dois ramos do cartório. | `app/ponto/services/cartorio.py:164,592-593,1486-1497,1627-1658` |
| D5 | Ata legada conserva a derivação histórica. A guarda da exportada antecede o derivador do retrato. | `app/ponto/services/dia_pago.py:433,485-501` |
| D6 | Cobertura parcial conserva seus carimbos. Falta literal permanece fora do universo do derivador. | `app/escala/utils.py:1336-1356`, `app/ponto/services/dia_pago.py:425-426` |

As horas trabalhadas continuam materializadas pelo cálculo existente em `app/ponto/services/fechamento.py:1247-1251`.

### Prova de D3 sem SUPRIME

Na base, o previsto mensal era a soma dos minutos dos dias `trabalho` e `ausencia`, e a quantidade correspondia ao tamanho dessa lista. `app/ponto/services/fechamento.py:1319-1323` **(base)**.

A grade da célula entrega uma linha datada por dia da janela. Para dias sem SUPRIME, o derivador mantém esse universo, inclusive linhas de zero minutos. Portanto, `sum(prev.values())` equivale à soma anterior e `len(prev)` equivale à quantidade anterior. O teste materializa ABONA, DESCONTA e SUPRIME pelo fechamento real. `app/escala/services/leitor_celula.py:515-576`, `app/ponto/services/dia_pago.py:425-436`, `app/ponto/tests/test_abono_le_catalogo.py:175`.

## 2. Bateria RED-CERTO

Valores sintéticos em minutos, deduzidos por inspeção da base `dia_pago.py:422-437` e `export.py:1271-1290`. A resposta esperada está em `app/folha/tests/test_abono_le_catalogo.py:56`.

| Caso | Base P/R/A | Regra P/R/A | Prontidão base → regra |
|---|---:|---:|---:|
| ABONA sem batida | 660/0/660 | 660/0/660 | 100% → 100% |
| ABONA com 300 min | 660/300/360 | 660/300/360 | 100% → 100% |
| ABONA cumprido | 660/660/0 | 660/660/0 | 100% → 100% |
| DESCONTA cadastrado | 660/0/660 | 660/0/0 | 100% → 0% |
| Falta literal, D6 | 0/0/0 | 0/0/0 | Sem escala |
| INSS integral | 660/0/660 | 0/0/0 | 100% → afastado |
| INSS com 300 min batidos | 660/300/360 | 0/0/0 | 100% → afastado |
| INSS + trabalho cumprido | 1320/660/660 | 660/660/0 | 100% → 100% |
| INSS batido + trabalho vazio | 1320/300/360 | 660/0/0 | 50% → 0% |
| Pendente ou rejeitada | 660/0/0 | 660/0/0 | 0% → 0% |
| Folga coberta por ABONA | 0/0/0 | 0/0/0 | Sem escala |
| Ata legada com 300 min | 660/300/360 | 660/300/360 | 100% → 100% |
| Excedente de um dia + outro vazio | 1320/660/0 | 1320/660/0 | 50% → 50% |

P = previsto exigível, R = realizado limitado, A = abono.

### Testes novos e motivo esperado do RED [nao verificado]

| Teste | Resposta da base que deve produzir o RED | [nao verificado]
|---|---|
| `test_relavra_e_idempotencia_sem_batida` | Grade sem efeito declarado. |
| `test_relavra_e_idempotencia_com_batida` | Grade sem efeito declarado. |
| `test_horizonte_e_ata_09_sem_efeito` | Competências 11 e 12 respondem versão 5, esperada 6. |
| `test_so_ausencia_aprovada_transporta_o_efeito` | DESCONTA aprovado recebe 660 minutos de abono. |
| `test_mensal_materializa_os_mapas_inclusive_dias_previstos` | INSS mais trabalho vazio conserva 1320 minutos previstos e dois dias, esperados 660 minutos e um dia. |
| `test_matriz_D7_e_igualdade_foto_ao_vivo` | Divergências da tabela acima. |
| `test_foto_le_afastado_gravado_e_rescisao_tem_precedencia` | Motivo `sem_escala` diante da causa gravada `afastado`. |
| `test_causa_e_prontidao_legado_e_regra_i_com_e_sem_orfa` | Classificação `sem_escala` no afastamento integral. |
| `test_tela_rotula_afastado` | Zero rótulos `afastado`, esperados dois. |

Testes em `app/ponto/tests/test_abono_le_catalogo.py:136-175` e `app/folha/tests/test_abono_le_catalogo.py:56-128`. Execução dos REDs e confirmação do motivo **[nao verificado]**.

Três testes existentes foram adequados à versão 6 e ao novo insumo da impressão, preservando seus contratos anteriores. `app/ponto/tests/test_o219_versao_da_regra.py:81`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:163-164`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:177`.

## 3. Mutantes para a sessão

Aplicar cada mutante isoladamente sobre a cura. Os resultados abaixo são os REDs esperados por inspeção **[nao verificado]**.

### D1 — grade cega ao efeito

`app/escala/utils.py:1335`

```diff
-            dia['ausencia_efeito'] = _efeito
```

Mata os dois testes de relavra, na asserção que exige `desconta` na grade. `app/ponto/tests/test_abono_le_catalogo.py:96`.

### D1 — efeito perdido na ata

`app/ponto/services/cartorio.py:814`

```diff
-    if incluir_efeito and 'ausencia_efeito' in dia:
-        _ata['ausencia_efeito'] = dia['ausencia_efeito']
```

Mata os dois testes de relavra quando a ata v6 deveria trazer `desconta`. `app/ponto/tests/test_abono_le_catalogo.py:108-109`.

### D1 — efeito perdido pelo leitor

`app/escala/services/leitor_celula.py:566`

```diff
-            if 'ausencia_efeito' in ata:
-                _dia['ausencia_efeito'] = ata['ausencia_efeito']
```

Mata `test_so_ausencia_aprovada_transporta_o_efeito` e os dois testes de relavra. `app/ponto/tests/test_abono_le_catalogo.py:111,160`.

### D2 — SUPRIME conserva previsto

`app/ponto/services/dia_pago.py:420,430`

```diff
-    from ponto.catalogo.ausencias import ABONA, SUPRIME
+    from ponto.catalogo.ausencias import ABONA

-        _suprimido = _d.get('tipo_dia') == 'ausencia' and _efeito == SUPRIME
+        _suprimido = False
```

Mata `test_matriz_D7_e_igualdade_foto_ao_vivo`. INSS batido volta a conservar 660 minutos previstos e 300 realizados. `app/folha/tests/test_abono_le_catalogo.py:56`.

### D2 — DESCONTA volta a abonar

`app/ponto/services/dia_pago.py:420,433`

```diff
-    from ponto.catalogo.ausencias import ABONA, SUPRIME
+    from ponto.catalogo.ausencias import SUPRIME

-        if _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
+        if _d.get('tipo_dia') == 'ausencia':
```

Mata a matriz D7 e o teste do DESCONTA cadastrado pela tela. Abono observado pelo mutante: 660 minutos. `app/folha/tests/test_abono_le_catalogo.py:56`, `app/ponto/tests/test_abono_le_catalogo.py:160`.

### D3 — restauração da soma paralela do mensal

`app/ponto/services/fechamento.py:1346-1347`

```diff
-                    fechamento.minutos_previstos = sum(_prev_dia_m.values())
-                    fechamento.dias_previstos = len(_prev_dia_m)
+                    _dt_trab = [d for d in _dias_g
+                                if d.get('tipo_dia') in ('trabalho', 'ausencia')]
+                    fechamento.minutos_previstos = sum(d.get('minutos_previstos') or 0 for d in _dt_trab)
+                    fechamento.dias_previstos = len(_dt_trab)
```

Mata `test_mensal_materializa_os_mapas_inclusive_dias_previstos`. O caso SUPRIME mais trabalho recupera 1320 minutos e dois dias no mensal. `app/ponto/tests/test_abono_le_catalogo.py:175`.

### D4 — classificador perde afastamento

`app/folha/causas.py:28-37`

```diff
 def _afastado(uteis):
     """Janela sem previsto exigivel e com efeito SUPRIME lavrado."""
-    from ponto.catalogo.ausencias import SUPRIME
-    from ponto.services.dia_pago import por_dia_da_grade
-
-    if not any(d.get('tipo_dia') == 'ausencia' and d.get('ausencia_efeito') == SUPRIME
-               for d in uteis):
-        return False
-    _, previsto, _ = por_dia_da_grade({'dias': uteis})
-    return not any(previsto.values())
+    return False
```

Mata `test_causa_e_prontidao_legado_e_regra_i_com_e_sem_orfa`. `app/folha/tests/test_abono_le_catalogo.py:104`.

### D4 — foto ignora a causa gravada

`app/folha/export.py:1243-1245`

```diff
             _mot = ('rescisao' if (colab.data_demissao and colab.data_demissao < _ini_j)
-                    else 'afastado' if (fech.causa_espelho or {}).get('causa') == 'afastado'
                     else 'sem_escala')
```

Mata `test_foto_le_afastado_gravado_e_rescisao_tem_precedencia`. `app/folha/tests/test_abono_le_catalogo.py:91`.

### D4 — ao vivo ignora o classificador

`app/folha/export.py:1274-1279`

```diff
     if previsto <= 0:
-        from folha.causas import classificar_causa
-
-        causa = classificar_causa(_g)['causa']
         return {'pct': None, 'trab': trab, 'previsto': 0.0,
-                'cego': True, 'motivo': 'afastado' if causa == 'afastado' else 'sem_escala'}
+                'cego': True, 'motivo': 'sem_escala'}
```

Mata a matriz D7 e o teste de igualdade foto/ao vivo com afastamento integral. `app/folha/tests/test_abono_le_catalogo.py:56,104`.

### D4 — prontidão volta a somar abono próprio

`app/folha/export.py:1280`

```diff
-    _abon = sum(abono.values()) / 60.0
+    _abon = sum((d.get('minutos_previstos') or 0) for d in _g.get('dias', [])
+                if d.get('tipo_dia') == 'ausencia') / 60.0
```

Mata a matriz D7 pelo DESCONTA, cuja prontidão volta a 100%. `app/folha/tests/test_abono_le_catalogo.py:56`.

### D4 — rótulo removido

`app/templates/ponto/_fech_linha.html:6-8`

```diff
-            {% if r.pront and r.pront.cego and r.pront.motivo == 'afastado' %}
-              <span title="Afastamento suprimiu a jornada prevista na competência." style="font-size:10px;color:#7c3aed;background:#faf5ff;border:1px solid #e9d5ff;border-radius:999px;padding:1px 7px;">afastado</span>
-            {% elif r.pront and r.pront.cego %}
+            {% if r.pront and r.pront.cego %}
```

Mata `test_tela_rotula_afastado`. `app/folha/tests/test_abono_le_catalogo.py:128`.

### D5 — versão retirada

`app/ponto/services/cartorio.py:164`

```diff
-    (6, '2026-11'),
```

Mata `test_horizonte_e_ata_09_sem_efeito` e o selo da declaração de versões. `app/ponto/tests/test_abono_le_catalogo.py:142`, `app/ponto/tests/test_o219_versao_da_regra.py:79-82`.

### D5 — impressão cega à edição do efeito

`app/ponto/services/cartorio.py:592-593`

```diff
-    if ausencia_efeito is not None and (regra or 0) >= 6:
-        partes.append('ausencia_efeito:%s' % ausencia_efeito)
```

Mata a comparação de impressões DESCONTA/SUPRIME da versão 6. `app/ponto/tests/test_abono_le_catalogo.py:156-158`.

### D5 — ata histórica perde a regra legada

`app/ponto/services/dia_pago.py:433`

```diff
-        if _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
+        if _d.get('tipo_dia') == 'ausencia' and _efeito == ABONA:
```

Mata a matriz D7 no caso de ata legada, que perde 360 minutos de abono, e a relavra a partir da foto v5. `app/folha/tests/test_abono_le_catalogo.py:56`, `app/ponto/tests/test_abono_le_catalogo.py:100-104`.

## 4. Censo dos leitores e saldo

- `porta_export` e o retrato da exportada continuam chamando o mesmo derivador. `app/folha/porta_export.py:145`, `app/ponto/services/dia_pago.py:501`.
- O cartão lê as horas previstas e abonadas materializadas. Seu saldo é a diferença entre horas trabalhadas e previstas. A redução do previsto por SUPRIME alcança esse saldo. `app/relatorios/cartao_pela_celula.py:110-114,158-176`.
- O PDF consome os campos de abono, conforme o censo fornecido. `app/relatorios/pdf_espelho.py:474-485`.
- A falta literal conserva sua exclusão do previsto e, consequentemente, a resposta histórica do saldo. `app/ponto/services/dia_pago.py:425-426`, `app/relatorios/cartao_pela_celula.py:113-114`.

## 5. Comandos para o Code

Executar o recorte primeiro com os testes novos sobre a base, depois sobre a cura e sobre cada mutante isolado. A porta de recorte está em `bin/suite.sh:198-199,226-231`.

```bash
WT=/home/ronald/wt-codex-abono-le-o-catalogo-065001

PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/suite.sh" \ [nao verificado]
  --dir "$WT" \
  --only "ponto.tests.test_abono_le_catalogo folha.tests.test_abono_le_catalogo"
```

Recorte complementar dos contratos existentes.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/suite.sh" \ [nao verificado]
  --dir "$WT" \
  --only "ponto.tests.test_o219_versao_da_regra ponto.tests.test_c7_razao_sobra_sem_banco ponto.tests.test_selo_b5u_nunca_bateu_ve_ausencia ponto.tests.test_retrato_exportada ponto.tests.test_dia_pago_soma ponto.tests.test_bob_b2_abono_feriado_guarda ponto.tests.test_grade_v5_cartorio_rejulga_a_exportada folha.tests.test_causas folha.tests.test_retrato_folha_quadros.CausaExaustivaTest"
```

Volta intermediária conforme `bin/volta_intermediaria.sh:8-12`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/volta_intermediaria.sh" \
  "$WT" c9cb5068b1b59cdfe5e8c4dbe3c646aaf85d3dd8 \
  /tmp/abono-le-o-catalogo
```

## 6. Linhas não provadas

- Suite, Ruff, REDs e mutantes executados **[nao verificado]**. [nao verificado]
- Idempotência efetiva das duas relavras e materialização ORM mensal/diária **[nao verificado]**. Testes escritos em `app/ponto/tests/test_abono_le_catalogo.py:136-139,175`.
- Identidade efetiva do TXT da 09 exportada **[nao verificado]**. Contrato existente em `app/ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:118`.
- DIFF quantitativo por colaborador, competência, saldo e rubrica nas abertas **[nao verificado]**.
- Impacto indireto sobre elegibilidade e prontidão em produção **[nao verificado]**.

Nenhum apply, comando Django, migration, commit ou operação em produção foi executado nesta sessão. [nao verificado]

**LEI-AKITA:** origem=app/ponto/services/dia_pago.py::por_dia_da_grade, testemunha=efeito lavrado na ata, RED=tabela D7, quem-mais-le=fechamento, export, porta_export, cartao, pdf, juizes novos=0, padrao=juiz unico.

## 19/12 07:13 · sessao aaf4734b018d · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado | decisao C | proximo: corrigir as fixtures por cenario e isolar a emissao interna do cartorio nos testes do C2 | onde: app/chamados/reconciliador.py:1203-1209

## 1. Os nove testes vermelhos [nao verificado]

O veto efetivamente aplicável aos nove casos é o da **interseção dos protestos cobráveis**, em `app/chamados/reconciliador.py:1083-1087`.

O conjunto aceito contém `FURO_PARCIAL`, `FURO_SEM_COBRANCA` e `FURO_COM_COBRANCA_MORTA`. `app/ponto/services/furos_sem_cobranca.py:35`.

A tabela individualiza as conclusões por leitura das fixtures. A sonda x_5 confirma os vereditos, embora suas impressões não identifiquem nominalmente cada teste. [nao verificado]

| Teste | Veto após a lavra e diagnóstico | Com adesão | [nao verificado]
|---|---|---|
| `test_MORDE_furo_sem_cobranca_emite` | `nunca_bateu`, protestos vazios. Colaborador criado sem batidas e célula artificialmente cobrável. Fixture incoerente. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:24-52,70-74` | Verde |
| `test_MORDE_falha_da_trilha_do_nascimento_preserva_emissao_e_reate` | `nunca_bateu`. A fixture comum não sustenta a cobrança necessária para testar a falha do log de nascimento. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,271-301` | Vermelho |
| `test_MORDE_falha_da_trilha_do_reate_preserva_emissao_e_reate` | `nunca_bateu`. A emissão esperada pelo teste de falha do segundo evento fica vetada. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,271-291,303-308` | Verde |
| `test_MORDE_repetir_o_fato_nao_acrescenta_trilha_de_nascimento_ou_reate` | `nunca_bateu`. A primeira emissão, necessária para testar idempotência, parte de fixture incoerente. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,257-269` | Vermelho |
| `test_MORDE_trilha_de_falha_do_reate_apos_rollback` | `nunca_bateu`. O reate real retorna falso antes de existir o destino que o teste pretende desfazer. `app/chamados/tests/test_emissao_reata_orfa.py:230-255` | Verde |
| `test_orfao_nasce_com_o_chamado_do_dia` | `nunca_bateu`. A pergunta criada artificialmente encontra uma célula que a lavra transforma em dívida de adesão. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,79-91` | Verde |
| `test_saida_sem_entrada_tambem` | `nunca_bateu`. A fixture também carece da própria saída que dá sentido ao motivo. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,93-95` | Verde |
| `test_premissa_morta_SEM_o_juiz_de_acordo_nao_carimba_reemite` | `nunca_bateu`. O juiz inicialmente considera viva a pergunta sobre a foto artificial, mas a lavra corrige o dia sem adesão. `app/chamados/tests/test_orfa_sem_candidato.py:24-55,57-85` | Vermelho |
| `test_premissa_viva_reemite_e_reata` | **`FURO_PRE_ADOCAO`.** Existe uma entrada, porém seu timestamp é `now()-20h`, posterior ao dia cobrado, definido como `now()-5d`. O `TurnoMaterializado` declara artificialmente outro dia. Fixture temporalmente incoerente. `app/chamados/tests/test_orfa_sem_candidato.py:37,87-109` | Vermelho |

Resultados dos dois braços conforme `x_5_medida.txt:13-23,36-42`, anexo fornecido.

Nos oito primeiros testes, o cartório encontra zero batidas não retratadas e lavra `nunca_bateu` com `codigos=[]`. O CVC também vetaria esse veredito, mas a interseção vazia retorna primeiro. `app/ponto/services/cartorio.py:1417-1425,1513-1522`, `app/ponto/marcos.py:166,208-209`, `app/chamados/reconciliador.py:1083-1115`.

No nono, a primeira batida posterior ao dia determina pré-adoção. Esse protesto está expressamente fora da cobrança do colaborador. `app/ponto/supra_juiz.py:31-51,314,385-388`.

**Nenhum dos nove demonstra, como está montado, supressão de cobrança diária devida pela lei vigente.** `app/ponto/services/cartorio.py:1420-1425`, `app/ponto/supra_juiz.py:385-388`.

## 2. O braço com adesão

**Não.** Dos nove vermelhos, cinco ficam verdes, quatro permanecem vermelhos e surge um erro em `test_MORDE_chamado_do_dia_ja_existe_nao_duplica`. `x_5_medida.txt:36-42`.

Há uma mudança relevante no caminho exercitado:

1. Com adesão, o cartório pode emitir seu próprio chamado durante a lavra. `app/ponto/services/cartorio.py:2080-2112`.
2. Pode produzir perguntas adicionais e reler a célula como `cobrado`. `app/ponto/services/cartorio.py:1174-1208`.
3. O C2 encontra o chamado já vivo e segue pela costura. `app/chamados/reconciliador.py:1203-1209`.

Isso explica a importância das fotografias `('cobrado', [])` do braço com adesão (`x_5_medida.txt:25-35`). A origem individual dos chamados dessa sonda permanece [nao verificado].

### O que precisa ser preservado

| Cenário | Condição que a cura precisa conservar |
|---|---|
| Premissa morta | Núcleo sem turno aberto, pergunta viva pelo juiz, nenhum carimbo e chamado originado pelo C2. `app/chamados/tests/test_orfa_sem_candidato.py:69-85` |
| Premissa viva | Entrada e turno aberto correspondentes ao dia da pergunta, destino do C2 e mesma data. `app/chamados/tests/test_orfa_sem_candidato.py:91-109` |
| Falha de trilha | Exatamente a tentativa de auditoria referente à pergunta testada. `app/chamados/tests/test_emissao_reata_orfa.py:275-308` |
| Idempotência | Uma única pergunta na disputa e trilha idêntica após repetição. `app/chamados/tests/test_emissao_reata_orfa.py:257-269` |
| Chamado preexistente | Reutilização do chamado original, contagem unitária e trilha correspondente. `app/chamados/tests/test_emissao_reata_orfa.py:123-135` |

Os dois testes de premissa exigem `contexto_json.origem == 'reconciliador_c2'`. O emissor interno do cartório cria contexto sem essa origem. `app/chamados/tests/test_orfa_sem_candidato.py:84-85,108`, `app/ponto/management/commands/detectar_ausencias.py:705-723`.

A emissão interna também pode gerar perguntas adicionais, afetando a cardinalidade exigida nos testes de trilha. `app/ponto/management/commands/detectar_ausencias.py:808-822`, `app/chamados/tests/test_emissao_reata_orfa.py:264,291`.

O erro novo no teste do chamado preexistente pode decorrer da lavra disparada pela abertura de `ch0`. A exceção específica está [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:123-129`, `app/chamados/signals.py:203-241`.

Os quatro asserts que falharam após a adesão também estão [nao verificado], pois x_5 não traz seus tracebacks.

## 3. Produção e lei viva

**A existência de colaborador real nas condições perguntadas, com diferença de emissão entre main e c12, está [nao verificado].**

Os escritores esclarecem a possibilidade estrutural:

| Caminho escritor | Condição |
|---|---|
| Anomalia `orfao_14h` | O detector procura uma entrada pendente no universo de batidas. `app/ponto/utils_turno_orfao.py:20-47`, `app/chamados/detector_anomalias.py:29-53` |
| Anomalia `saida_sem_entrada` | A batida é registrada antes da geração da disputa. A primeira saída válida já constitui adesão. `app/ponto/services/triagem_batida.py:713-757`, `app/api/views.py:657-673,734-759` |
| Fábrica da célula | Pode gerar perguntas a partir de marcos previstos sem batidas, mas possui guarda expressa para `nunca_bateu`. `app/chamados/services/fabrica_da_celula.py:52-74,87-106,160-186` |
| Declaração e repasse de chamados | Criam perguntas fornecendo um chamado de destino. `app/chamados/services/declaracao_texto.py:400-404,705-710`, `app/chamados/services/disputa_emissao.py:1323-1340,1374-1413` |

Há uma ressalva. Os motivos `orfao_14h` e `saida_sem_entrada` pertencem à família MARCO, cuja porta admite pergunta sem `batida_origem`. Isso permite estruturalmente pergunta legada ou derivada de uma célula desatualizada. Sua incidência real está [nao verificado]. `app/chamados/catalogo/motivos.py:34-35`, `app/chamados/models.py:3521-3537,4405-4420`.

### Lei aplicável

- **Corte c3-adesao, 11/09:** quem nunca bateu ou cessou não recebe cobrança diária. Há chamado agregado e pauta da supervisão. `app/docs/TICKETS.md:357`.
- **Dívida de adesão:** o cartório registra o dia trabalhável de quem nunca bateu e encerra o ramo sem emitir. `app/ponto/services/cartorio.py:1420-1425,1513-1522,1541-1546`.
- **Pré-adoção:** `FURO_PRE_ADOCAO` pertence ao conjunto de protestos declaradamente não cobráveis do colaborador. `app/ponto/supra_juiz.py:31-51`.
- **L-061 e L-099:** o consumidor lê a lâmpada vigente e conserva coerência entre consumidores. `app/docs/LEIS.md:97,124`.

Uma primeira batida órfã pertencente ao próprio turno pode gerar `FURO_PARCIAL` quando existe marco faltante exigível. `app/ponto/supra_juiz.py:482-501`.

Portanto, a manutenção do veto pós-lavra é coerente com a lei. `app/chamados/reconciliador.py:1083-1087,1194-1208`.

## 4. Outro teste com fixture incoerente [nao verificado]

**Sim.** `C2ReemiteORestoTest.test_RED_parcial_com_periodo_o_resto_e_reemitido`, em `app/ponto/tests/test_cobparc_v4_procedentes.py:234-241`.

A sequência explica como ele pode passar:

1. Cria colaborador com vínculo e sem batidas. `app/ponto/tests/test_cobparc_v4_procedentes.py:198-209`.
2. A ausência provoca lavra real pelo signal. `app/ponto/signals.py:179-183`.
3. A fixture sobrescreve veredito, protestos e carimbo, preservando a ata. `app/ponto/tests/test_cobparc_v4_procedentes.py:216-226`.
4. Com lâmpadas presentes, `_ctx_c2` dispensa nova lavra e, consequentemente, a revalidação posterior à tentativa. `app/chamados/reconciliador.py:884-902,1194-1208`.

O teste espera uma emissão sobre essa foto artificial. `app/ponto/tests/test_cobparc_v4_procedentes.py:234-241`.

A confirmação por execução isolada e a exaustividade dos caminhos indiretos da suíte estão [nao verificado]. [nao verificado]

Outro controle merece atenção. `test_o_cron_nao_tem_mais_o_que_fazer` verifica zero reates posteriores mesmo quando a emissão inicial falha. `app/chamados/tests/test_emissao_reata_orfa.py:97-101`.

## 5. Decisão para a c13 — C

A c13 precisa corrigir os cenários de teste e demonstrar que o escritor exercitado continua sendo o pretendido. A adesão global de x_2 mostrou-se insuficiente. `x_5_medida.txt:36-42`. [nao verificado]

Existe um precedente na própria c12 para conservar a lavra real, controlando as emissões laterais do cartório. `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-155`.

### Arquivos propostos

| Arquivo | Alteração |
|---|---|
| `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:70-74` | Adesão anterior no cenário positivo e testemunha de nascimento pelo C2. |
| `app/chamados/tests/test_emissao_reata_orfa.py:24-49,79-101,123-149,230-308` | Adesão nos cenários positivos, controle dos escritores laterais e preservação das cardinalidades da trilha. |
| `app/chamados/tests/test_orfa_sem_candidato.py:37,57-109` | Adesão anterior e alinhamento temporal da entrada aberta no teste de premissa viva. |
| `app/ponto/tests/test_cobparc_v4_procedentes.py:198-241` | Adesão anterior, lavra coerente da parcial e testemunha de emissão pelo reconciliador. |

### Fixture proposta para os cenários positivos

O par de batidas de x_2 serve como base, aplicado ao colaborador e dia de cada cenário (`cls.colab/cls.DIA` ou `self.colab/self.data`). A execução dessa proposta está [nao verificado].

```python
Batida.objects.bulk_create([
    Batida(
        colaborador=colab,
        tipo=tipo,
        aprovada=True,
        timestamp=timezone.make_aware(
            datetime.datetime.combine(
                dia - datetime.timedelta(days=1),
                datetime.time(hora),
            )
        ),
    )
    for tipo, hora in (('E', 8), ('S', 17))
])
```

Nos testes específicos do C2, controlar os escritores laterais conforme o padrão existente em `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-155`.

```python
mock.patch.object(
    Command, '_abrir_chamado', return_value='VETO_TESTE'
)
mock.patch.object(
    fabrica_da_celula, 'perguntar', return_value=0
)
```

O retorno textual é contado pelo cartório como veto de emissão. `app/ponto/services/cartorio.py:2359-2368`.

No teste de premissa viva, alinhar o timestamp da entrada à data do `TurnoMaterializado`. `app/chamados/tests/test_orfa_sem_candidato.py:91-97`. Exigir testemunha de turno aberto pelo leitor real. `app/chamados/reconciliador.py:84-116,160-170`.

Preservar especificamente os controles de pré-adoção, cuja premissa temporal seria alterada pela adesão global. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:54-58`, `app/chamados/tests/test_emissao_reata_orfa.py:137-149`.

### Prova exigida na volta

- Diff conservando integralmente as asserções originais de emissão, origem, idempotência, trilha e rollback citadas acima.
- Testemunhas adicionais de adesão, premissa do núcleo, zero chamado anterior quando devido e destino vivo originado pelo C2.
- Tracebacks completos para qualquer falha residual.
- Suíte integral verde e tetos de **224 e 32** preservados. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`.

A proposta altera exclusivamente testes, portanto seu delta estático nas consultas do produto é zero. A medição efetiva dos tetos e o resultado da c13 estão [nao verificado]. [nao verificado]

O hash da cópia também não pôde ser conferido por Git, pois o diretório fornecido não contém metadados de repositório. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. [nao verificado]

## 19/12 07:11 · sessao 30c697b2e9f8 · - · - · origem=Ronald (tmux)

**Q3 — existência em produção [nao verificado].** Os anexos medem testes. A lei determina que o dia de trabalho de quem nunca bateu seja tratado como dívida de adesão, com destino ao cadastro e sem cobrança diária. `app/docs/TICKETS.md:357`, `app/docs/CORTES.md:509`, `app/ponto/services/cartorio.py:1417-1425,1513-1522,1541-1546`.

- **API e PWA:** registram a batida antes de gerar a disputa da saída sem entrada. Uma primeira saída viva já constitui adesão. `app/api/views.py:657-673,734-759`, `app/api/views_core.py:646-662,723-748`, `app/ponto/services/triagem_batida.py:713-757`, `app/ponto/services/adesao.py:31-45`.
- **Turno órfão:** o detector exige entrada pendente no universo apurável. `app/ponto/utils_turno_orfao.py:20-47`, `app/chamados/detector_anomalias.py:29-53`.
- **Fábrica da célula:** escreve perguntas por marco da ata, inclusive diante de dia sem batidas, mas exclui expressamente `nunca_bateu`. `app/chamados/services/fabrica_da_celula.py:52-74,87-106,160-186`.
- **Declarações e repasse:** também escrevem perguntas por marco, mas passam o chamado de destino existente. `app/chamados/services/declaracao_texto.py:400-404,705-710`, `app/chamados/services/disputa_emissao.py:1323-1340,1374-1381,1393-1413`.

Não existe exigência universal de batida-origem para esses motivos, que pertencem à família MARCO. Uma pergunta legada ou uma célula com veredito desatualizado é estruturalmente possível. Sua incidência em produção está [nao verificado]. `app/chamados/catalogo/motivos.py:34-35`, `app/chamados/models.py:3521-3537,3673-3685,4405-4420`.

O dia anterior à primeira batida viva, sem fato pertencente ao turno, recebe `FURO_PRE_ADOCAO`, expressamente não cobrável. Uma primeira batida órfã pertencente ao turno pode fundamentar `FURO_PARCIAL` após o encerramento. `app/ponto/supra_juiz.py:31-51,364-388,489-501`.

A revalidação da c12 conserva a lei da célula vigente. `app/docs/LEIS.md:97,124`, `app/chamados/reconciliador.py:1083-1087,1194-1208`.

## 19/12 07:11 · sessao e46e9a9483cf · - · - · origem=Ronald (tmux)

**Decisão C.** A adesão anterior corrige a causa do veto, mas a sonda com adesão ainda falha em quatro testes e gera um erro. A cura precisa preservar o caminho específico exercitado pelas asserções [nao verificado]. `app/chamados/reconciliador.py:1083-1087,1203-1207`.

- Os oito primeiros cenários sem batida anterior recebem `nunca_bateu`, sem protestos cobráveis. O cenário de premissa viva tem uma entrada posterior ao dia cobrado e recebe `FURO_PRE_ADOCAO`. `app/ponto/services/cartorio.py:1417-1425,1513-1522`, `app/ponto/supra_juiz.py:387`, `app/chamados/tests/test_orfa_sem_candidato.py:37,91-97`.
- Com adesão, o cartório pode emitir antes do C2, deixando `cobrado` e permitindo costura. O chamado emitido pelo cartório carece da origem exigida pelos dois testes de premissa. `app/ponto/services/cartorio.py:2080-2112,1198-1208`, `app/ponto/management/commands/detectar_ausencias.py:705-723`, `app/chamados/tests/test_orfa_sem_candidato.py:84-85,108`.
- As falhas de trilha podem decorrer das perguntas adicionais produzidas pela emissão interna. Os asserts específicos que falham no braço com adesão estão [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:257-269,275-301`, `app/ponto/management/commands/detectar_ausencias.py:808-822`.
- O erro do chamado preexistente pode decorrer da lavra disparada na abertura de sua fixture. Traceback [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:123-135`, `app/chamados/signals.py:203-241`.
- A c13 pode controlar somente a emissão interna e as perguntas laterais, mantendo a lavra real, conforme precedente da c12. `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-155`.
- O teste de premissa viva precisa alinhar a E ao dia do `TurnoMaterializado`, preservar o turno aberto e testemunhar a premissa antes da chamada. `app/chamados/tests/test_orfa_sem_candidato.py:91-109`, `app/chamados/reconciliador.py:84-116`.
- `test_o_cron_nao_tem_mais_o_que_fazer` pode passar sem a emissão inicial, pois só verifica zero reates posteriores. `app/chamados/tests/test_emissao_reata_orfa.py:97-101`.

A aprovação da proposta em execução permanece [nao verificado].

## 19/12 07:11 · sessao e88c8fcc8d50 · - · - · origem=Ronald (tmux)

**Q4 — Sim.** O teste `C2ReemiteORestoTest.test_RED_parcial_com_periodo_o_resto_e_reemitido` possui a mesma incoerência. [nao verificado]

- Cria colaborador com vínculo, sem batidas. `app/ponto/tests/test_cobparc_v4_procedentes.py:198-209`
- O signal da ausência provoca lavra real, mas a fixture sobrescreve posteriormente veredito, protestos e instante do julgamento, preservando a ata. `app/ponto/signals.py:179-183`, `app/ponto/tests/test_cobparc_v4_procedentes.py:216-226`
- Espera uma cobrança pelo reconciliador. `app/ponto/tests/test_cobparc_v4_procedentes.py:227-235`
- A ata existente contém lâmpadas produzidas pelo cartório, inclusive no ramo `nunca_bateu`. Assim, `_ctx_c2` pode dispensar nova lavra e conservar o protesto artificial. `app/ponto/services/cartorio.py:1466,1516-1522,763-806`, `app/chamados/reconciliador.py:884-902,1194-1208`

Proposta para c13, após `app/ponto/tests/test_cobparc_v4_procedentes.py:209`, usando `_aware` já definido em `:38-39`:

```python
from ponto.models import Batida
Batida.objects.bulk_create([
    Batida(
        colaborador=cls.colab,
        tipo=tipo,
        aprovada=True,
        timestamp=_aware(
            cls.DIA - datetime.timedelta(days=1), hora),
    )
    for tipo, hora in (('E', 8), ('S', 17))
])
```

A ausência pode provocar emissão interna antecipada após a adesão. Controlar exclusivamente essa emissão durante a criação da ausência, usando o padrão de `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-156`, e exigir zero cobrança antes da chamada do reconciliador. Manter as três asserções existentes de `app/ponto/tests/test_cobparc_v4_procedentes.py:235,238,241`. Resultado efetivo [nao verificado].

Outros candidatos conferidos:

- `app/chamados/tests/test_reemissao_c2.py:75-80` possui entrada real no dia investigado.
- `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:86-100` possui entrada real e documenta expressamente o problema da fixture sem adesão.
- `app/chamados/tests/test_raiz_disputa_acervo.py:270-282` e `app/chamados/tests/test_porta_reapontamento_pergunta.py:238-245,285-303` exercitam costura em chamado existente.

A exaustividade dos caminhos indiretos de todos os testes permanece [nao verificado]. [nao verificado]

## 19/12 06:59 · sessao 15385f2e567e · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code executar RED-CERTO e opus conferir DIFF | onde: app/ponto/motor_calculo_v2.py:2153

**Cura f13 entregue na cópia da base `0724b5168ed281c89987cd05b0f0924925be89a4`.**

### 1. O que mudou

| Alteração | Local |
|---|---|
| Previsto resolvido na primeira valoração guardado no período e reutilizado na reapuração, preservando os contadores. | `app/ponto/motor_calculo_v2.py:264,2153-2157` |
| Déficit da parcela creditada incorporado ao limite da HE pela função existente, uma única vez. | `app/ponto/motor_calculo_v2.py:2160-2165,2193-2199` |
| Dobra calculada sobre todas as parcelas do dia, com o resultado individual de cada parcela paga. | `app/ponto/motor_calculo_v2.py:2131,2188-2191` |
| Reapuração transferida para depois do consumo de todas as decisões de intervalo da composição. | `app/ponto/motor_calculo_v2.py:3096-3106` |
| Nove testes acrescentados. | `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-211` |

A decisão de implementação para múltiplas parcelas pagas foi aplicar o déficit creditado à primeira parcela, em ordem cronológica, com HE a pagar cujo limite aumenta. O déficit próprio continua atribuído à sua parcela. `app/ponto/motor_calculo_v2.py:2183-2199`.

### 2. Contas dos testes [nao verificado]

Todos os valores abaixo estão em minutos.

| Caso | Conta pela regra | Teste em f13 | [nao verificado]
|---|---|---|
| **a — Dia comum** | Déficit `60 − 15 = 45`. Limite `480 + 45 = 525`. HE50 paga `540 − 525 = 15`. Excedente máximo diário `550 − 525 = 25`. | Linha 79 |
| **b — Feriado** | `550 − 45 = 505`. Retiram-se 10 do crédito e 35 do pago. HE100 paga = 505. | Linha 87 |
| **c — Déficit próprio** | Base `615 − 15 = 600`. HE50 `600 − 525 = 75`. Na dobra, `600 − 45 = 555`. | Linha 94 |
| **d — Pausa integral** | Déficit zero. HE50 `600 − 480 = 120`. Na dobra, parcela paga = 600. Crédito de 10 permanece fora da HE do portador. | Linha 108 |
| **e — Previsto zero** | `360 − 60 = 300` trabalhados, HE zero e `_dias_sem_previsto = 1`. | Linha 122 |
| **f — Juiz sem resposta** | `600 − 60 − 480 = 60` HE50. `_dias_sem_juiz = 1`, correspondente à primeira valoração. | Linha 134 |
| **g — Ordem invertida** | Repetição de a e b com as parcelas da decisão invertidas. HE50 = 15 e HE100 = 505. | Linha 147 |
| **h — Plantão 24h** | `1.440 − 480 = 960` excedentes, sendo 120 HE50 e 840 HE100. | Linha 167 |

**Duas pagas e uma creditada.** Testemunha financeira adicional com bases 540, 540 e 10, dois vãos de 15 e déficit de 30 atribuído ao crédito.

- Dia comum: primeira HE50 `540 − (480 + 30) = 30`, segunda `540 − 480 = 60`. Total de 90.
- Dobra: `1.090 − 30 = 1.060`. Crédito absorve 10, primeira paga absorve 20 e recebe 520, segunda recebe 540.

`app/ponto/tests/test_intervalo_he_parcela_f13.py:176`.

Esse teste exercita a fronteira financeira com parcelas já julgadas. A borda posicional exige um único turno fechado. `app/ponto/turnos.py:621-658`.

### 3. Verificação realizada

Sondagem isolada das funções financeiras extraídas do código, sem Django:

| Predicado | F12 | Entrega |
|---|---:|---:|
| HE50 de a | 60 | 15 |
| HE100 de b | 540 | 505 |
| HE50 com déficit próprio | 75 | 75 |
| Contador de previsto zero | 2 | 1 |
| Contador de juiz sem resposta | 2 | 1 |
| HE50 total das duas pagas | 120 | 90 |
| Dobra total das duas pagas | 1.080 | 1.060 |

Referências das funções sondadas: `app/ponto/motor_calculo_v2.py:781-818,1454-1469,2031-2199`.

A sondagem da borda posicional confirmou os 15 minutos de pausa e os 10 de crédito das quatro batidas originais. `app/ponto/turnos.py:658-686`. A chegada à composição aberta pela execução mensal completa dos testes a e b está **[nao verificado]**.

Sintaxe Python conferida nos dois arquivos e `git diff --check` sem apontamentos. Suíte Django, RED-CERTO integral, execução dos mutantes, incidência em produção e certificação pelo Code e opus **[nao verificado]**. [nao verificado]

### 4. Censo de consumidores

| Consumidor | Efeito |
|---|---|
| Alimentação | Continua lendo os cinco campos de HE da composição. `app/ponto/calculador/alimentacao.py:728-741` |
| DiaPago | Continua lavrando os valores dos períodos. `app/ponto/services/dia_pago.py:202-211` |
| 12x36 | Primeira valoração pelo escritor existente. `app/ponto/motor_calculo_v2.py:3343` |
| Plantão | Reutiliza o cálculo por par. `app/ponto/motor_calculo_v2.py:3974-3977` |
| Partido | Conserva o limite por dia. `app/ponto/motor_calculo_v2.py:3605` |
| Comercial | Conserva a apuração por par e por dia. `app/ponto/motor_calculo_v2.py:3721,3844` |
| Juiz do intervalo | Conserva a atribuição do déficit ao destinatário. `app/ponto/juiz_batida.py:1061-1085` |

A tolerância, os splits e a separação HE50/HE100 continuam no escritor único. `app/ponto/motor_calculo_v2.py:2165-2179`.

### 5. Mutantes para RED-CERTO

Os diffs abaixo aplicam-se individualmente sobre a entrega. Sintaxe dos mutantes conferida. Morte dos selos na execução Django **[nao verificado]**.

**M1 — Ignorar o déficit creditado no limite.** O teste a (linha 79) deve morrer com HE50 de 60 em vez de 15. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2160,5 +2160,5 @@
             limite = self._limite_com_suprimido(_prev_dia, [periodo], e) if _prev_dia else duracao
             if creditos and duracao - limite > (TOLERANCIA_HE_MIN_DIA if isinstance(self, Motor12x36) else 0):
-                limite_com_creditos = self._limite_com_suprimido(_prev_dia, [periodo, *creditos], e)
+                limite_com_creditos = self._limite_com_suprimido(_prev_dia, [periodo], e)
                 credito_aplicado = limite_com_creditos > limite
                 limite = limite_com_creditos
```

**M2 — Ignorar o déficit creditado na dobra.** O teste b (linha 87) deve morrer com HE100 de 540 em vez de 505. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2188,5 +2188,5 @@
         dobra = self._feriado_dobra_no_dia(dia)
         if dobra:
-            partes = sorted(pagos + creditos, key=lambda p: p.entrada)
+            partes = pagos
             self._escrever_dobra_do_dia(partes, reapuracao=True)
         # Na régua por par, o déficit creditado entra uma vez, no primeiro par
```

**M3 — Contar novamente na segunda valoração.** Os testes e e f (linhas 122 e 134) devem morrer com contador 2 em vez de 1. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2151,8 +2151,7 @@
             # (limite 0) transformaria o dia inteiro em HE por falta de cadastro, que e o erro mais
             # caro possivel para quem recebe.
-            if not reapuracao:
-                periodo._previsto_he = self._jornada_do_dia(e)
-                if not periodo._previsto_he:
-                    self._dias_sem_previsto += 1
+            periodo._previsto_he = self._jornada_do_dia(e)
+            if not periodo._previsto_he:
+                self._dias_sem_previsto += 1
             _prev_dia = periodo._previsto_he
             # BUG-HE-INTRA-DOBRADA: o previsto do juiz e LIQUIDO; o suprimido indenizado entra no
```

**M4a — Descontar o déficit creditado em duas parcelas pagas.** O teste da linha 176 deve morrer com 30 + 30 = 60 HE50, em vez de 90. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2197,5 +2197,5 @@
             if self._escrever_he_por_par(p, base, p.efetivo_entrada, dia, reapuracao=True,
                                         creditos=creditos_limite, dobra_reapurada=dobra and base > 0):
-                creditos_limite = ()
+                pass
 
     def _intra_minima(self, quando, bruto_min=None):
```

**M4b — Descontar duas vezes o déficit próprio.** O teste c (linha 94) deve morrer com HE50 de 60, pois o limite incorporaria 60 de suprimido em vez de 45. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2158,5 +2158,5 @@
             # BUG-HE-INTRA-DOBRADA: o previsto do juiz e LIQUIDO; o suprimido indenizado entra no
             # limite, senao a mesma hora sai como HE e como intra.
-            limite = self._limite_com_suprimido(_prev_dia, [periodo], e) if _prev_dia else duracao
+            limite = self._limite_com_suprimido(_prev_dia, [periodo, periodo] if reapuracao else [periodo], e) if _prev_dia else duracao
             if creditos and duracao - limite > (TOLERANCIA_HE_MIN_DIA if isinstance(self, Motor12x36) else 0):
                 limite_com_creditos = self._limite_com_suprimido(_prev_dia, [periodo, *creditos], e)
```

**LEI-AKITA:** origem=app/ponto/motor_calculo_v2.py::_escrever_he_por_par, testemunha=decisão do intervalo do dia, RED=app/ponto/tests/test_intervalo_he_parcela_f13.py:79,87,122, quem-mais-le=alimentacao e dia_pago, juizes novos=0, padrao=escritor unico.

## 19/12 06:55 · sessao 10b9a859a42d · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: reduzir | bloqueios reais: 2 | perguntas de lei: 0 | proximo: rodar sonda das comps 10–12 e selar a reducao na origem | onde: app/ponto/turnos.py:1557

## 1. Veredito dos bloqueios

**Os dois bloqueios são reais por leitura estática e têm leitores de produção.** Sua incidência efetiva na frota permanece [nao verificado]. `app/ponto/turnos.py:1557-1562,1962-1981,3182-3206`, `app/ponto/services/fechamento.py:395-417`, `app/api/views.py:591-607`.

A escolha de reduzir é contestável até a medida exigida pelo LACO. `CLAUDE.md:212-220,233-238`, `app/docs/CORTES.md:717`.

### Bloqueio 1 — Fecho financeiro recusado pelo histórico

Refeito o contraexemplo de x_1, com A terminando em D, B começando em D+1 e ambos com jornada 21:30–05:42. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:487-495`.

| Fato | Resultado |
|---|---|
| E em D+1 00:30 | Aberto atribuído a D pela geometria da véspera. |
| S em D+1 18:00 | Órfã atribuída a D+1. |
| Vão | 1.050 min contra teto de 732 min. |
| Dia do fecho proposto | D+1, pois a saída ultrapassa o envelope da véspera. |

`app/ponto/turnos.py:293-332,1453-1493`.

A divergência nasce depois de O68b e O95.

- No histórico, a composição recusa o fecho porque `dia != aberto.data_turno`. `app/ponto/turnos.py:1537-1540,1962-1964`.
- Na porta financeira, `segmento is None` autoriza a materialização. O mesmo escritor transforma as duas peças em um turno fechado de D+1. `app/ponto/turnos.py:1178-1182,1557-1561`.
- O motor pergunta tanto pelos períodos quanto pelo dia do turno usando essa alimentação sem segmento. `app/ponto/motor_calculo_v2.py:551-554,970-985`.
- A apuração por fatia recebe as batidas das bordas. O tratamento especial de virada exige pelo menos quatro marcas, portanto as duas marcas deste contraexemplo seguem pelo caminho ordinário. `app/ponto/services/fechamento.py:310-335,349-359,395-417`.

**Segundo contraexemplo independente.** E em D às 17:30 e S em D+1 às 08:00. A admite o fecho de 870 minutos. Em B, a proximidade da saída aos marcos da pausa, depois do envelope de absorção, encerra o aberto antes do julgamento da saída. Falta a concordância de B, embora a porta financeira de A possa fechar. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-413`, `app/ponto/turnos.py:1378-1384,1557-1562`.

Pelo lado removido do diff x_3, a MAIN conservava o aberto e a órfã nesses casos de excesso do teto.

**Produtores e leitores alcançáveis**

| Porta | Leitura ou escrita |
|---|---|
| Períodos financeiros | `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:2599-2606,3045-3096` |
| Espelho | `app/ponto/services/espelho.py:1222-1229` |
| Diária | `app/ponto/services/dia_pago.py:197-210`, `app/ponto/services/fechamento.py:1462-1475` |
| Mensal | `app/ponto/services/fechamento.py:1417-1435` |
| Exportação | `app/folha/export.py:1109-1147`, `app/folha/porta_export.py:205-229` |

A existência de período financeiro indevido está demonstrada pelo código. Valor efetivamente lavrado, exportado ou pago [nao verificado].

### Bloqueio 2 — A tentativa recebe outro dia

Refeito o R4 literal. A termina em D, B começa em D+1, ambos com marcos 21:30–05:42. E gravada em D às 17:30 e tentativa S em D+1 às 06:30. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393`.

| Versão das marcas | Dia atribuído à S |
|---|---|
| E gravada + S tentativa com `pk=None` | D+1 |
| E gravada + mesma S gravada com PK | D |

A tentativa entra no histórico por `dia_do_turno_da_batida`. A composição recusa qualquer PK `None`. Depois da gravação, os certificados do R4 permitem a união, e o mapa de dias passa a atribuir D à saída. `app/ponto/turnos.py:3182-3206,1968-1989,3217-3225`.

Há consumo dessa resposta antes da persistência.

| Leitor | Consequência possível |
|---|---|
| API retroativa | Consulta os marcos de outro vínculo para determinar E/S. `app/api/views.py:591-607`, `app/api/views_core.py:574-590` |
| Registro | Seleciona o envelope de colisão a partir do dia da tentativa. `app/ponto/registro_batida.py:54-62` |
| API após tipagem | Encaminha a marca ao registro. `app/api/views.py:660`, `app/api/views_core.py:648` |

O R4 prova a mudança de dia com templates iguais. A mudança efetiva de tipo, com templates diferentes, exige RED próprio pela API. Ocorrência real [nao verificado].

## 2. Cura menor na origem

### B1 — Selar a materialização existente

A origem é uma única operação, `_materializar_fecho_com_aviso`, autorizada em `parear_turnos` depois de O68b e O95. `app/ponto/turnos.py:1178-1182,1537-1565`.

A guarda deve exigir que as peças e o fecho proposto pertençam ao mesmo segmento contínuo. Para a redução integral da virada, incluo também os dias civis das marcas que compõem as peças. Assim, uma jornada que atravessa fisicamente a virada conserva o comportamento anterior ao novo fecho com aviso. Essa extensão da guarda é uma decisão proposta, cuja incidência precisa ser medida. `app/ponto/turnos.py:293-332,1537-1565`, `CLAUDE.md:175-179`.

**Há uma insuficiência de alimentação que precisa ser resolvida.** A porta financeira recebe horários, porém o mapa de DNA contém somente datas e quatro marcos. Dois vínculos consecutivos com o mesmo template são indistinguíveis de um vínculo contínuo nesse mapa. `app/escala/utils.py:85-109`, `app/ponto/motor_calculo_v2.py:518-526,981-985`.

A alimentação deve carregar os limites dos segmentos decididos por `vinculo_do_dia`, incluindo dias sem célula, folgas e retorno A→B→A. Essa autoridade já existe. `app/escala/alimentacao.py:240-298`, `app/ponto/turnos.py:2031-2041`.

Forma proposta para o construtor:

1. Concentrar a guarda em `parear_turnos`, usando o `segmento` existente no histórico.
2. Transportar a informação de vínculo pela alimentação existente de `marcos_dna_periodo`, preservando os quatro horários e seu contrato de leitura.
3. Cobrir também o motor partido pelo mapa já recebido de `papel_por_minuto_da_ata`. O motor partido reconstrói o mapa de DNA, eliminando atributos externos do dicionário. Essa cobertura precisa de RED específico. `app/ponto/motor_calculo_v2.py:523-550,3171-3186`, `app/ponto/turnos.py:1613-1616`.
4. Para chamadas diretas com DNA gravado e sem células fornecidas, a carga dos donos pode usar o carregador existente `vinculos_dos_dias`, numa única operação por julgamento. Isso altera o contrato de pureza da porta pública e precisa ser avaliado pelos testes de consultas. O corpo geométrico deve permanecer puro. `app/escala/alimentacao.py:346-371`, `app/ponto/turnos.py:1214-1217`.

A guarda fica em `turnos.py`. O transporte pela alimentação exige alterar também `app/escala/utils.py`. Uma solução estritamente confinada a `turnos.py`, mantendo a pureza e usando somente os argumentos atuais, não consegue distinguir os dois vínculos do contraexemplo. `app/escala/utils.py:85-109`.

**Custo e risco:** carga adicional de vínculos, cobertura do motor partido, preservação do contrato de células fornecidas e testes de consultas. Desempenho e compatibilidade da implementação [nao verificado]. [nao verificado]

### B2 — Duas alternativas

| Alternativa | Custo |
|---|---|
| Reduzir a virada à separação anterior | Retirar a composição. A tentativa e a marca gravada deixam de depender de dois certificados com PKs. |
| Conservar a composição | Dar identidade efêmera à tentativa uma única vez, antes das cópias por segmento, e utilizá-la nas assinaturas, multiplicidades e substituição das peças. |

`app/ponto/turnos.py:184-186,1942-1990,2058,3182-3206`.

Na segunda alternativa, a identidade precisa sobreviver às cópias da mesma tentativa e distinguir duas marcas diferentes com o mesmo instante e tipo. A substituição atual por igualdade de PK também teria de mudar, pois todas as marcas sem PK teriam `None` como chave. `app/ponto/turnos.py:1965-1970,1983-1988`.

A redução permite conservar a identidade local atual, inclusive o comportamento das fixtures puras sem PK. `app/ponto/turnos.py:184-186`, `app/ponto/tests/test_teto_vira_aviso.py:332-351`.

## 3. Redução versus manutenção da composição

**Sim. Conservar o comportamento da MAIN em todo par afetado pela virada fecha os dois contraexemplos e permite retirar código**, desde que a guarda seja aplicada também à porta financeira sem segmento. `app/ponto/turnos.py:1557-1562,1942-1990,2072-2073`.

| Aspecto | Reduzir | Manter composição |
|---|---|---|
| Dissenso financeiro | Conserva as peças anteriores ao fecho | Exige certificado histórico integral disponível à apuração |
| Tentativa sem PK | Recupera a igualdade nos casos introduzidos pela composição | Exige identidade compartilhada entre cópias |
| Alimentação | Exige conhecimento do segmento | Exige conhecimento do segmento e transporte dos certificados |
| R4 concordante | Volta a separado | Continua fechado |
| Fechos longe da virada | Permanecem curados | Permanecem curados |

`app/ponto/turnos.py:1537-1565,1942-1990`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-402,497-527`.

Manter a composição exige ainda selar a concordância entre os parâmetros do histórico e os parâmetros financeiros. Caso o histórico feche e a porta financeira apenas recuse o fecho sem certificado, aparece a divergência no sentido inverso. `app/ponto/motor_calculo_v2.py:551-554,970-985`, `app/ponto/turnos.py:2064-2073`.

A redução retira:

- `_compor_fechos_adiados`, inclusive `assinatura`.
- `fechos_adiados` de `_TurnosComAta`.
- Acumulação e consumo de `adiados`.
- Importação de `Counter`, usada pela composição.
- Os dois registros correspondentes da catraca.

`app/ponto/turnos.py:38,46-51,1541,1562,1942-1990,2046,2072-2073`, `app/core/tests/test_medida_turno_do_par.py:157-159`.

Permanecem `_pks_do_turno`, o materializador único, os pendentes locais e o carimbo C9. Todos têm consumidores independentes da composição. `app/ponto/turnos.py:177-221,1178-1182,1537-1565,2272-2286,2308,3374`.

## 4. Decisão e brief do construtor

**DECIDIDO PELA LEI — REDUZIR ESCOPO | contestável, pendente da medida real.**

A cura das regressões introduzidas pela obra é obrigatória. A necessidade de manter a ampliação da cura na virada depende da medida exigida pelo LACO. `CLAUDE.md:162-179,212-220,233-238`.

O dado fornecido registra:

| Medida anterior | Resultado |
|---|---:|
| Colaboradores com batida | 727 |
| Colaboradores com virada | 498 |
| Viradas | 839 |
| Colaboradores com aberto encontrado pela sonda anterior | 6 |
| Abertos encontrados | 11 |

`x_2_laco_n1m.md`, seção 1, referência a `x_5_medida_da_virada.txt:3-73` no anexo.

Esses números medem outra ampliação da obra, a segunda passada. A incidência dos dois bloqueios atuais permanece [nao verificado].

### Arquivos e funções

| Arquivo | Alteração proposta |
|---|---|
| `app/ponto/turnos.py:1537-1565` | Guarda única antes do materializador. |
| `app/ponto/turnos.py:1942-1990,2044-2075` | Retirada da composição. |
| `app/ponto/turnos.py:1613-1647` | Alimentação da informação de segmento na porta existente da ata. |
| `app/escala/utils.py:85-109` | Completar a alimentação do DNA com a informação necessária do vínculo. |
| `app/core/tests/test_medida_turno_do_par.py:157-159` | Retirar os símbolos eliminados. |
| `app/ponto/tests/test_contract_no_batida_date.py:364-367` | Registrar eventual nova leitura civil usada exclusivamente para a guarda da geometria. |

O motor permanece fora do diff por MOTOR-879-AO-DP-1812-2320. `app/docs/CORTES.md:789`, conforme x_5.

### REDs pela porta real

| RED | Asserção |
|---|---|
| B1, 1.050/732 min | Histórico conserva os dois dias. Apuração por fatias e espelho deixam de produzir o período fechado indevido. |
| B1, dissenso de 870 min | A autorização unilateral de A deixa de produzir o fecho financeiro. |
| B2, R4 | Consultar S tentativa, gravar a mesma S e consultar novamente. Ambas respondem D+1. |
| B2, vínculo contínuo | A mesma geometria responde D antes e depois da gravação e fecha com aviso. |
| R5 | Fecho de 780/732 min dentro de A preservado nas portas histórica, financeira e C9. |
| Motor partido | Virada separada e controle interno fechado, inclusive com mapa de papéis vazio. |
| A→B→A | A igualdade dos donos nos extremos não autoriza atravessar B. |
| Dia sem dono | Ausência de célula ou vínculo não se confunde com continuidade de segmento. |

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-421,487-527`, `app/ponto/tests/test_teto_vira_aviso.py:766-792`, `app/ponto/motor_calculo_v2.py:523-550`, `app/escala/alimentacao.py:281-298`.

### Asserções atuais que mudam

- R4, templates diferentes e três vínculos sem reivindicação concorrente passam a exigir E aberta e S órfã, com C9 separado de 780/732 minutos e multiplicidade unitária. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-402,469-476`.
- O caso de duas órfãs passa a exigir três peças, preservando E, S1 e S2 e atribuindo o carimbo ao par que o recebeu. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:438-450`.
- R1, R2, R3, D2, dissensos, reivindicação concorrente e os limites dentro do segmento conservam seus gabaritos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:352-384,404-436,452-467,478-556`.
- O selo C9 separado deve ser conferido na consulta que contém ambas as peças. O recorte estreito conserva a igualdade dos turnos e das PKs. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`, `app/ponto/turnos.py:208-211`.

**Cuidado obrigatório com o caso de origem.** A fixture de COL129 cria uma troca de vínculo artificial em D+1, enquanto exige o fecho de todos os onze mais três pares pelas portas. A sonda precisa provar que a redução conserva os casos reais de origem antes de alterar essa fixture. `app/ponto/tests/test_teto_vira_aviso.py:500-520,544-586`, `app/docs/CORTES.md:730-733`.

O dado de produção fornecido não informa os proprietários de todos esses pares. [nao verificado]

### Mutantes

| Mutante | RED que deve morrer |
|---|---|
| Restabelecer `segmento is None` como autorização incondicional | B1 |
| Retirar a guarda histórica ou recolocar a composição | R4/B2 |
| Conferir somente o dia do fecho | Adversarial de 1.050 min |
| Comparar template ou marcos em vez do vínculo | R4 com template idêntico |
| Comparar somente os donos dos extremos | A→B→A |
| Desligar o aviso em todo colaborador que teve virada | R5 |
| Perder a informação do segmento na projeção do motor partido | RED do partido |

`app/ponto/turnos.py:1557-1562,1962-1981`, `app/ponto/motor_calculo_v2.py:523-526`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393,487-505`.

Execução dos REDs, mutantes, suíte e selos de consultas [nao verificado]. [nao verificado]

**LEI-AKITA:** `origem=app/ponto/turnos.py:1557; testemunha=segmentos decididos por escala/alimentacao.py:240-298; RED=B1+B2+R5; juizes novos=0; escritor do fecho=app/ponto/turnos.py:1178`.

`CLAUDE.md:11-15,58-66`.

## 5. Sonda de impacto

### Universo e critério

- B1 financeiro mensal, todos os colaboradores de `universo_da_competencia` nas competências 10, 11 e 12 de 2026. `app/ponto/services/fechamento.py:505-566`.
- B1 espelho e B2, colaboradores com marcas apuráveis cujo julgamento alcança a competência. Inclui desligados com histórico. `app/ponto/turnos.py:3104-3136,3252-3298`.
- Cada competência usa o corte da própria empresa. `app/ponto/janelas.py:66-69`.
- A medida da redução inclui todos os fechos com aviso que seriam retirados pela guarda da virada, mesmo quando hoje existe concordância. `app/ponto/turnos.py:1557-1562,1942-1990`.

A sonda deve rodar **com o código da candidata sobre a base de produção**, em processo isolado, sem deploy. A MAIN sozinha não contém o escritor e a composição que precisam ser observados. A disponibilidade dessa candidata no ambiente executor [nao verificado]. [nao verificado]

O script abaixo observa as funções existentes mediante substituições temporárias em memória. Usa a porta financeira em modo de leitura e a transação PostgreSQL read-only. `app/ponto/services/fechamento.py:648-672`, `app/ponto/services/espelho.py:1222-1229`.

A diferença entre tentativa e marca gravada é medida retirando primeiro a PK original da carga em memória. Assim, a tentativa ocupa o lugar da marca, sem duplicá-la artificialmente. `app/ponto/turnos.py:3268-3295`.

```python
import copy
import logging
import datetime as dt
from collections import Counter, defaultdict
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Colaborador
from ponto import turnos as T
from ponto.services import fechamento as F
from ponto.services.espelho import autoridade_do_periodo
from ponto.janelas import janela_fechamento
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from folha.models import ExportacaoDominio
from folha.export import agregar_export_dominio, competencia_entregue

logging.disable(logging.CRITICAL)

MESES = (10, 11, 12)
ANO = 2026
UM = dt.timedelta(days=1)

P = T.parear_turnos
W = T._materializar_fecho_com_aviso
C = T._compor_fechos_adiados
L = T._carregar_dias_das_batidas
A = F.apurar_por_fatia

pares = defaultdict(dict)
colabs = defaultdict(set)
erros = defaultdict(set)
numeros = defaultdict(Counter)
exportacoes = defaultdict(set)
matriculas_encontradas = defaultdict(set)

CAMPOS = (
    'minutos_trabalhados',
    'minutos_extra_50',
    'minutos_extra_100',
    'minutos_noturnos_legais',
    'minutos_intrajornada_indenizada',
)

def observar(destino):
    def escritor(aberto, orfa, dia, marcos, teto, vao):
        chave = (
            aberto.data_turno,
            orfa.data_turno,
            dia,
            tuple(b.pk for b in aberto.batidas),
            tuple(b.pk for b in orfa.batidas),
            tuple(marcos[:2]),
            teto,
            vao,
        )
        destino[chave] = (aberto.entrada.pk, orfa.saida.pk)
        return W(aberto, orfa, dia, marcos, teto, vao)
    return escritor

def contar(mes, classe, cid, e, s, vao):
    pares[mes, classe][cid, e, s] = vao
    colabs[mes, classe].add(cid)

def fim_certificado(chave, pontas):
    return chave[2], *pontas, chave[3] + chave[4]

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    agora = timezone.now()

    universo = {
        m: set(F.universo_da_competencia(m, ANO)
               .values_list('pk', flat=True))
        for m in MESES
    }

    for colab in Colaborador.objects.select_related('empresa').order_by(
        'pk'
    ).iterator(chunk_size=200):

        cid = colab.pk
        historico = {}
        compostos = {}

        try:
            with transaction.atomic():
                bs = list(T.batidas_apuraveis(colab)
                          .order_by('timestamp', 'pk'))
                if not bs:
                    continue

                por_pk = {b.pk: b for b in bs}
                repeticoes = Counter(b.timestamp for b in bs)
                civis = [T.data_local(b.timestamp) for b in bs]

                inicio = min(civis) - UM
                ultimo = max(civis)
                ci, cf = T.janela_com_pad(inicio, ultimo)

                cel = celulas_do_periodo([cid], ci, cf)
                esc = escalas_do_periodo_por_colab(
                    [cid], ci, ultimo,
                    mais=[c.escala_geradora_id for c in cel.values()],
                ).get(cid, ())
                esc = sorted(esc, key=lambda e: e.data_inicio)
                donos = {}

                def dono(d):
                    if d not in donos:
                        donos[d] = getattr(
                            vinculo_do_dia(cid, d, esc, celulas=cel),
                            'pk', None,
                        )
                    return donos[d]

                def atravessa(k):
                    ds = list(k[:3])
                    ds.extend(
                        T.data_local(

[truncado em 20000 de 33593 caracteres]

## 19/12 06:51 · sessao 4592ff615124 · - · - · origem=Ronald (tmux)

A sonda deve executar a candidata sobre uma conexão de produção somente leitura, utilizando:

- `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True, retornar_objeto=True)` para a apuração financeira real. `app/ponto/services/fechamento.py:648-672,991-994,1383-1389`.
- Observação do escritor `_materializar_fecho_com_aviso` e da composição histórica, comparando certificados pelas PKs ordenadas, dias, marcos, teto e vão. `app/ponto/turnos.py:1178-1182,1942-1990`.
- Reapresentação da tentativa após retirar sua PK original da carga em memória. `app/ponto/turnos.py:3182-3208,3268-3295`.
- Competências delimitadas pelo corte de cada empresa e universo financeiro definido pelo escritor. `app/ponto/janelas.py:66-69`, `app/ponto/services/fechamento.py:505-566`.
- Conferência dos registros históricos e vigentes de exportação. `app/folha/models.py:75-102`, `app/folha/export.py:310-321,668-706`.

O script completo foi encaminhado ao agente principal. Execução, incidência em produção e diferenças efetivamente exportadas [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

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

_4875 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
