# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 05:37** · publicado em **20/12/2026 05:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 05:37 · sessao 4a292fcfd01a · FOLGA-TRABALHADA-RESOLVE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | proximo: corrigir ordem das travas, guardas concorrentes, universo das batidas e promessa da tela | onde: app/ponto/services/veredito_celula.py:349

## BLOQUEIA

### B1. A nova ordem das travas encontra um caminho de produção na ordem inversa

O Resolver `trabalhou` agora toma Empresa → Colaborador. Existe um caminho que toma Colaborador → Empresa ao declarar folga. `app/ponto/services/veredito_celula.py:421-425`, `app/ponto/services/declarar_dia.py:188-192`

A cadeia é:

1. Aceitar a resposta de folga toma a trava do colaborador. `app/chamados/services/validacao.py:589-597`
2. `_escrever_folga` chama `lancar_folga`. `app/ponto/services/declarar_dia.py:179-194`
3. `lancar_folga` chama `relavrar_celulas_da_foto`, que alcança `regenerar_celulas_vinculo`. `app/escala/folgas.py:358-360`, `:306-310`, `app/ponto/management/commands/gerar_celulas.py:13`
4. Havendo cobrança viva no intervalo, a regeneração tenta adquirir Empresa. `app/ponto/portas/celula.py:270-280`

**Contraexemplo:** aceitar uma declaração de folga de um colaborador com outra cobrança viva no intervalo regenerado, simultaneamente ao Resolver desse colaborador. O primeiro ato segura Colaborador e espera Empresa. O segundo segura Empresa e espera Colaborador. `app/escala/folgas.py:306-310`, `app/ponto/portas/celula.py:270-280`, `app/ponto/services/veredito_celula.py:421-425`

O ciclo de dependências está demonstrado pelo código. Ocorrência efetiva do deadlock no banco de produção [nao verificado].

### B2. Aprovação e trancamento ainda podem vencer a guarda durante o ato

A guarda F6 consulta o fechamento individual, e o flip volta a consultá-lo antes de escrever. A aprovação avulsa e a aprovação em lote escrevem o fechamento sem adquirir as mesmas travas do Resolver. `app/ponto/janelas.py:95-107`, `app/ponto/services/flip_batida.py:46-59`, `app/ponto/services/fechamento.py:1633-1671`

**Contraexemplo:** folga com duas saídas órfãs `S,S`, fechamento aberto e colaborador elegível à aprovação. Entre a consulta F6 do último flip e `anotar`, o DP aprova a competência. O Resolver prossegue com a inversão, apesar de o fechamento agora estar aprovado. A conferência final compara somente o mapa das batidas. `app/ponto/turnos.py:1501-1502`, `app/ponto/views.py:1484-1535`, `app/ponto/services/flip_batida.py:48-59`, `app/ponto/services/veredito_celula.py:398`

A aprovação integral também chama `trancar_periodo`, cujo escritor cria ou atualiza a tranca sem adquirir Empresa e Colaborador. A janela concorrente alcança C20. `app/ponto/views.py:1385-1390`, `app/ponto/services/fechamento.py:1771-1796`

### B3. A promessa continua divergindo da grade quando existe FolgaDia

A grade viva pode devolver `folga` mesmo com `CelulaDia.trabalha=True`. O overlay de folga lançada escreve esse tipo depois da montagem da grade. A tela acrescenta um veto próprio quando a célula diz trabalho. `app/escala/utils.py:1992`, `:1248-1253`, `app/colaboradores/services/calendario.py:795-800`

**Contraexemplo:** feriado com uma `FolgaDia` válida, posteriormente transformado em dia de trabalho pela porta de edição do feriado.

- A porta admite editar a célula de folga e escreve `trabalha=True`. `app/colaboradores/services/calendario.py:899-901`, `app/ponto/views.py:3647-3658`, `app/ponto/portas/celula.py:749-756`
- A foto de folga continua elegível ao overlay da grade. `app/escala/utils.py:1244-1253`
- Com quatro batidas `E,S,S,E`, a tela calcula `folga_com_batidas=False`. `app/colaboradores/services/calendario.py:797-801`
- O clique recebe `dd0.tipo_dia='folga'` e corrige os tipos pela ordem. `app/ponto/services/veredito_celula.py:461-469`

A condição adicional sobre `celula.trabalha` cria uma segunda resposta para a pergunta que D4 pretendia unificar.

### B4. A tela e o Resolver contam universos diferentes

A tela reúne as batidas pertencentes aos turnos apresentados. O Resolver também inclui as batidas apuráveis que nenhum turno reivindicou, atribuindo-lhes o dia civil. `app/colaboradores/services/calendario.py:441-444`, `:748`, `app/ponto/turnos.py:3027-3054`, `:3105-3113`

**Contraexemplo:** dia de folga com as seguintes marcas:

| Hora | Tipo | Particularidade |
|---|---|---|
| 07h | E | Intervalo manual |
| 10h | S | App |
| 17h | S | App |

Sem turno aberto às 07h, o pareador deixa a primeira marca sem reclamante. As duas saídas aparecem como órfãs. A tela conta duas marcas fora da ordem e pode oferecer o Resolver como último recurso. A porta conta três e recusa por ímpar. `app/ponto/turnos.py:1378-1383`, `:1501-1502`, `app/colaboradores/services/calendario.py:104-108`, `:797-801`, `app/ponto/services/veredito_celula.py:359-365`

Há produtores de intervalo manual no Resolver de trabalho, de retração humana e de mudança de trabalho para folga. Portanto, o estado pode ser construído por portas existentes. `app/ponto/services/veredito_celula.py:522`, `:564-565`, `app/ponto/views.py:3448-3457`, `app/ponto/portas/celula.py:749-756`

Incidência desse conjunto exato em produção [nao verificado].

### B5. O lote oferece uma promessa incorreta para as novas folgas selecionáveis

A tabela mantém o checkbox também nas folgas que passaram a oferecer Resolver. O botão coletivo continua dizendo **“Trabalharam no horário da escala”**. `app/templates/colaboradores/partials/_calendario_grade.html:155-158`, `app/templates/ponto/partials/_veredito_lote_barra.html:10`

**Contraexemplo:** selecionar uma folga com quatro batidas `E,S,S,E` e um dia previsto incompleto. O mesmo botão materializa marcos no trabalho e inverte tipos na folga, conforme a natureza que o serviço encontra. `app/ponto/views.py:3564-3572`, `app/ponto/services/veredito_celula.py:461-573`

A promessa avulsa recebeu a mudança. A promessa coletiva ficou incorreta após a ampliação do universo selecionável.

## 1. Escritores e leitores

| Campo ou função | Escritor e consumidores |
|---|---|
| `Batida.tipo` | Nasce em `registrar_batida`, inclusive pelo aplicativo. A obra usa `flip_tipo` → `anotar`. O pareador lê o tipo e o papel da ata. `app/ponto/registro_batida.py:225-229`, `app/api/views.py:659`, `app/ponto/services/flip_batida.py:56`, `app/ponto/turnos.py:1389` |
| `origem`, `aprovada_por_id`, `retratada_em` | Escritas pela porta de Batida. O Resolver consulta origem e aprovação das inversões. `batidas_apuraveis` elimina retratadas. `app/ponto/registro_batida.py:298-301`, `app/ponto/views.py:482`, `app/ponto/services/veredito_celula.py:368-371`, `app/ponto/turnos.py:3010-3025` |
| `CelulaDia.trabalha`, `dna`, `escala_geradora` | Escritos pela geração e edição da célula. Lidos pelo juiz do vínculo, `eh_dia_trabalho`, grade e `_marcos_do_dia`. `app/ponto/portas/celula.py:749-756`, `:1471-1476`, `app/escala/alimentacao.py:280-297`, `app/escala/models.py:1236-1244`, `app/ponto/services/veredito_celula.py:23-43` |
| Veredito, via, instante, ata e status | `lavrar_veredito` escreve. `status_da_lavra` decide o status e D4 o publica segundo a borda temporal. `app/ponto/portas/celula.py:1646-1737`, `app/ponto/status_dia.py:113-165`, `:279-305` |
| Trilha | `anotar` chama `_trilha`, `registrar_log` e `evento`. O calendário lê `flips_de` e a decisão humana. `app/ponto/registro_batida.py:320`, `:382-388`, `app/core/auditoria.py:8`, `app/core/observ.py:94`, `app/colaboradores/services/calendario.py:541`, `:739` |
| `tipos_fora_da_ordem` | Função pura compartilhada pelo calendário e Resolver. `app/ponto/services/flip_batida.py:10-12`, `app/colaboradores/services/calendario.py:801`, `app/ponto/services/veredito_celula.py:367` |
| `folga_com_batidas` | Produzido pelo calendário. Consumido pelo template avulso e pela derivação da paridade. `app/colaboradores/services/calendario.py:797-801`, `app/templates/colaboradores/partials/_calendario_grade.html:158`, `app/templates/ponto/partials/_veredito_dia.html:35-55` |
| `resolver_dia_oferecido` | Produzido pelo predicado homônimo. Lido pelo template, consulta plural, tarefa e indiretamente pelo vigia. `app/colaboradores/services/calendario.py:96-108`, `:219`, `:265`, `:920-923`, `app/chamados/services/tarefa_do_dia.py:766`, `app/chamados/services/vigia_fio.py:391` |
| `dias_da_competencia` | Derivação pura consumida por F6 e pelo conjunto de datas das guardas C20/K6. `app/ponto/janelas.py:87-105`, `app/ponto/services/veredito_celula.py:373` |

A unidade principal é colaborador × dia do turno, com timestamps aware e projeção no fuso local. O fuso padrão é `America/Sao_Paulo`. A tela usa o teto `agora`, enquanto a porta consulta o histórico apurável sem esse teto. A data civil é usada também para marcas sem reclamante e para a competência das batidas. `app/config/settings/base.py:94`, `app/colaboradores/services/calendario.py:362-365`, `app/ponto/turnos.py:3027-3054`, `:3140-3159`, `app/ponto/janelas.py:87-92`

## 2 e 13. Matriz da tela e do clique

A fórmula por status ou faixa pertence à versão anterior. Na cópia atual, `folga_com_batidas` depende do tipo da grade, da presença de batidas e do veto de `celula.trabalha=True`. `x_7_delta.patch`, `app/colaboradores/services/calendario.py:795-801`

| Situação | Tela e clique |
|---|---|
| Folga par fora da ordem | Oferece no último recurso quando o status permite. Corrige respeitando as guardas. `app/colaboradores/services/calendario.py:104-108`, `app/ponto/services/veredito_celula.py:365-400` |
| Folga par em ordem | Pode oferecer por pergunta aberta ou status genérico elegível. Lavra com zero flips. `app/colaboradores/services/calendario.py:104-108`, `app/ponto/services/veredito_celula.py:470-474` |
| Folga ímpar | Pode oferecer por pergunta aberta ou status `aberto`, `irregular` ou `sem_certidao`. Trabalhou recusa com a contagem. `app/colaboradores/services/calendario.py:93-108`, `app/ponto/services/veredito_celula.py:365-366` |
| Feriado sem jornada | A grade devolve `folga`. Aplica a promessa nova e a porta de folga. `app/escala/utils.py:1753-1755`, `:1944`, `app/ponto/services/veredito_celula.py:461` |
| Feriado com jornada prevista | Grade `trabalho`, texto usual e tratamento de marcos. `app/escala/models.py:1236-1244`, `app/escala/utils.py:1952`, `app/ponto/services/veredito_celula.py:475-573` |
| Feriado editado com FolgaDia ainda válida | Divergência B3. `app/escala/utils.py:1251`, `app/colaboradores/services/calendario.py:798` |
| Ausência aprovada | Grade `ausencia`, inclusive parcial. Trabalhou recusa. A oferta pode persistir se o status pedir decisão. `app/escala/utils.py:1342-1350`, `app/ponto/services/veredito_celula.py:475-476` |
| Falta aprovada sobre trabalho | Grade `falta`. Trabalhou recusa. `app/escala/utils.py:1332-1339`, `app/ponto/services/veredito_celula.py:475-476` |
| Falta aprovada sobre folga | A grade conserva `folga`. Aplica o ramo da folga. `app/escala/utils.py:1332`, `app/ponto/services/veredito_celula.py:461` |
| Sem célula, vínculo válido | Pode oferecer por `sem_certidao`. O serviço pode corrigir e gerar a célula antes de lavrar. `app/ponto/status_dia.py:297-305`, `app/ponto/services/veredito_celula.py:589-597` |
| Fora do vínculo, com ou sem célula | A grade viva pode devolver `folga`. O serviço recusa antes do flip pela guarda de vínculo. `app/escala/utils.py:1746-1750`, `:1944`, `app/ponto/services/veredito_celula.py:384-385` |

### De onde vem o tipo da grade

- **Grade viva calculada.** `sobras_das_linhas` a consulta quando algum dia com batidas carece de foto de sobras. O calendário aproveita o resultado da janela toda. A ordem `data_fim - i` respeita o contrato da grade. `app/escala/services/leitor_celula.py:314-320`, `app/colaboradores/services/calendario.py:448-457`, `app/escala/utils.py:1007-1025`
- **Grade viva dispensada.** `grade_da_celula` usa `ata.tipo_dia`, depois `cel.trabalha`. Também possui as respostas `sem_celula` e `fora_vinculo`. O calendário adota essa classificação por `setdefault`. `app/escala/services/leitor_celula.py:519-526`, `app/colaboradores/services/calendario.py:493`
- **Grade viva em produção.** O builder por turno é o padrão configurado. Existe o caminho legado, que também consulta o juiz do vínculo e aplica os overlays. `app/config/settings/base.py:166`, `app/escala/utils.py:2245-2251`, `:1072-1115`
- **Falha da grade da célula.** A exceção é registrada e engolida. Sem tipo previamente carregado, o mapa fica sem resposta e a condição de folga resulta falsa. `app/colaboradores/services/calendario.py:533-535`, `:797-798`

A igualdade entre ata histórica e grade viva depende da atualização da ata. O teste de feriados exercita a grade viva, pois sua fixture não preenche as chaves que declaram a foto de sobras. `app/ponto/tests/test_folga_trabalhada_resolve.py:436-443`, `:482-517`, `app/escala/services/leitor_celula.py:242-244`

## 3. Travas, atomicidade e recusas

| Recusa | Estado no ponto da recusa |
|---|---|
| Veredito inválido | Antes do atomic. `app/ponto/services/veredito_celula.py:416-417` |
| Empresa mudou | Após as travas e releitura, antes das escritas do veredito. `app/ponto/services/veredito_celula.py:421-432` |
| C20 inicial ou motivo vazio | Antes de corrigir batidas. `app/ponto/services/veredito_celula.py:434-444` |
| Sem marcas, ímpar, intocável, competência ou vínculo ausente | Antes do primeiro flip. `app/ponto/services/veredito_celula.py:362-385` |
| Segundo flip recusado | Pode existir escrita temporária do primeiro flip, incluindo trilha e sinais. O atomic recebe rollback. `app/ponto/services/veredito_celula.py:388-393`, `:464-466` |
| Mapa alterado | Após inversões e recompute. Mesmo rollback integral. `app/ponto/services/veredito_celula.py:394-400`, `:464-466` |
| Não conseguiu gerar célula | Após as inversões. Rollback integral. `app/ponto/services/veredito_celula.py:589-597` |
| Exceção propagada | O atomic abrange o ato. `app/ponto/services/veredito_celula.py:419-620` |

O sucesso fecha perguntas, grava decisões e ocorrências, lavra a célula e reconcilia os chamados. Os sinais das batidas já podem ter atuado durante as inversões. `app/ponto/services/veredito_celula.py:174-248`, `app/ponto/signals.py:167-172`, `:245-279`

Os callbacks transacionais de recálculo ficam subordinados ao commit. O aviso de abono pertence ao ramo `justificado`. `app/ponto/services/fechamento.py:2292-2296`, `app/ponto/services/veredito_celula.py:612-618`

A recusa HTTP grava uma linha deliberada de log fora da transação recusada, inclusive por dia de lote. `app/ponto/views.py:3564-3596`, `app/core/respostas.py:158`, `app/core/recusa_critica.py:70-86`

### FILA F1. Trilha e efeitos essenciais continuam best-effort

**Contraexemplo:** falha na inserção da trilha do primeiro flip. `evento` usa savepoint próprio e pode devolver `None`, enquanto `anotar` prossegue e o flip retorna sucesso. O fechamento por evento também captura exceções. `app/core/observ.py:108-151`, `app/ponto/registro_batida.py:382-388`, `app/ponto/services/flip_batida.py:67`, `app/ponto/services/fechamento.py:2283-2299`

Falhas concretas desses efeitos no dado fornecido [nao verificado].

## 4 e 12. Duas inversões, vizinhança e universo do mapa

Cada flip relê a linha travada e consulta o dia do turno naquele momento. Portanto, o primeiro pode mudar a geometria que o segundo consulta. `app/ponto/services/flip_batida.py:28-31`, `:46-59`

O sinal compara dias e assinaturas dos turnos antes e depois de cada escrita. O recompute e o cartório podem alcançar outros dias, inclusive a véspera. `app/ponto/turnos.py:3252-3278`, `app/ponto/signals.py:130-146`

A cura D3 passou a comparar integralmente os mapas. A consulta D−1 até D+1 também carrega o histórico, inclui o envelope civil adicional e as PKs reivindicadas pelos turnos apresentados. `app/ponto/services/veredito_celula.py:358-360`, `:394-399`, `app/ponto/turnos.py:1848-1860`, `:3225-3236`

| Evento | Efeito sobre a comparação |
|---|---|
| Batida deslocada ou absorvida do vizinho | Muda o valor de uma PK ou o conjunto, provocando rollback. `app/ponto/services/veredito_celula.py:398-399` |
| Batida retratada | Sai do universo apurável. Se surgir diferença no intervalo, recusa. `app/ponto/turnos.py:3010-3025` |
| Batida nova | Entra no mapa quando contemplada pelo recorte ou reivindicada pelo turno. Diferença provoca recusa. `app/ponto/turnos.py:3225-3236` |
| Eco de batida offline | O carimbo `_eco_flush` é calculado em memória. A marca original ainda pode integrar o mapa civil. `app/ponto/turnos.py:351-381`, `:1405-1408`, `:3105-3113` |
| Outra interpretação de sombra | [nao verificado] |

A igualdade dos mapas protege a atribuição final de PKs a dias. Mudanças de papel, minutos, fechamento de turno e efeitos intermediários podem ocorrer com os mesmos pares PK/data. `app/ponto/turnos.py:3266-3278`, `app/ponto/services/veredito_celula.py:398`

## 5 e 16. Competências e extração de `dias_da_competencia`

A extração está correta. A resposta continua sendo `(dia_civil,)` quando o turno inexiste ou coincide com o civil, e `(dia_turno, dia_civil)` quando diverge. F6 continua deduplicando as competências e recusando `aprovado` e `exportado`. `app/ponto/janelas.py:87-107`, `x_7_delta.patch`

Os quatro leitores com `data_turno` continuam recebendo a mesma resposta:

- `app/chamados/services/materializacao.py:928`.
- `app/ponto/registro_batida.py:208`.
- `app/ponto/services/flip_batida.py:48`.
- `app/ponto/services/veredito_celula.py:381`.

Há também o leitor sem `data_turno` no comando de lavratura de folgas. `app/escala/management/commands/lavrar_foto_folgas.py:95`

Para turno de 17/10 com saída em 18/10 e corte da empresa no dia 18:

| Guarda | Cobertura |
|---|---|
| K6, entregue | Competências 10 e 11. `app/ponto/services/veredito_celula.py:373-379` |
| C20, trancada | Ambas as datas. A chamada com colaborador/dia usa `acervo=True`, inclusive depois de toque administrativo. `app/chamados/juizes.py:1103-1105`, `:1201-1208` |
| F6, aprovada ou exportada individualmente | Ambas as competências. `app/ponto/janelas.py:87-107` |
| TXT concorrente | Serializado pela trava de Empresa. `app/folha/views.py:157`, `app/ponto/services/veredito_celula.py:424` |
| Aprovação ou trancamento concorrente | Lacuna B2. `app/ponto/services/fechamento.py:1633-1671`, `:1771-1796` |

A catraca conserva 47 derivações registradas. A ocorrência que estava em `competencia_fechada` foi transferida para `dias_da_competencia`, mantendo uma ocorrência B1. O registro por sítio acompanha a mudança. `app/core/medida_turno_do_par.py:197-228`, `app/core/tests/test_medida_turno_do_par.py:131,213,271`, `app/ponto/tests/test_contract_no_batida_date.py:258`

## 6. Lote, tarefa e vigia

O lote chama o mesmo serviço por data, com o mesmo motivo e a mesma guarda. Cada sucesso pode permanecer gravado quando uma data posterior recusa. `app/ponto/views.py:3564-3572`

### FILA F2. O lote pode escrever posteriormente sobre o dia recusado

**Contraexemplo:** sábado corrigido e domingo ímpar recusado. O sucesso do sábado dispara o pós-vínculo sobre o intervalo inteiro. O pós-vínculo pode forçar julgamento do domingo e regravar furos. `app/ponto/views.py:3575-3580`, `app/colaboradores/services/pos_vinculo.py:67-90`

### FILA F3. Oferta e execução legítima de Trabalhou são condições diferentes

**Contraexemplo:** folga ímpar, ainda com pergunta aberta. A oferta permanece verdadeira e Trabalhou recusa. Se a tarefa chegar ao ramo sem outra rota elegível, ela anuncia `resolver_dia/admin/porta_acao`, que o vigia contabiliza como fio vivo. `app/colaboradores/services/calendario.py:104-108`, `app/ponto/services/veredito_celula.py:365-366`, `app/chamados/services/tarefa_do_dia.py:758-771`, `:853-862`, `app/chamados/services/vigia_fio.py:406`

Na competência corrente, a consulta plural otimizada consegue responder pela pergunta aberta usando o mesmo predicado. `app/colaboradores/services/calendario.py:190-222`

A afirmação de que existe uma porta é verdadeira. Se há um veredito legítimo disponível para aquele dia depende do caso concreto [nao verificado].

## 7. Repetição e concorrência

Dois administradores que ex

[truncado em 20000 de 31769 caracteres]

## 20/12 05:37 · sessao 9fbda760a600 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | proximo: reduzir releituras na origem, mantendo o recalculo por evento e medir novamente a posse de Empresa | onde: app/escala/utils.py:1545

# PILHA-DA-BATIDA-RECALCULO-INLINE — Dossiê v2

**Recomendação.** Começar pela opção **(a), menos trabalho para entregar o mesmo resultado no mesmo ato**. Existem releituras dispensáveis demonstráveis no código. O mensal e o cartório respondem juntos por 69,2% do tempo medido na sombra. A transferência do mensal para a fila retiraria uma parcela maior da latência individual, mas contraria o aval vigente de frescor do gravado na competência aberta. `app/escala/utils.py:1433–1439,1545–1546` · `x_1_medida.txt:4–6` · `app/docs/PROMPTS.md:3500`

A fila de Empresa em produção está comprovada. A contribuição de cada bloqueador para a cauda da latência permanece [nao verificado]. `app/docs/RELATO.md:9935`

## 1. Mapa do POST da batida

O Caddy encaminha `/api/ponto/*` ao core. As duas cascas REST chegam ao escritor único `registrar_batida`. O caminho comum opera em autocommit, com transações locais. Assim, o callback mensal executa antes de a porta devolver a batida à view. `Caddyfile:8` · `app/api/urls_core.py:14` · `app/api/urls.py:67` · `app/config/settings/saas.py:83–92` · `app/ponto/registro_batida.py:222–230` · `app/ponto/services/fechamento.py:2292–2299`

| Ordem | Etapa | Transação, trava e soltura |
|---|---|---|
| 1 | Autenticação, situação do colaborador, afastamento, corpo e anomalias | Leituras ordinárias. A cobrança de afastamento pode escrever Pauta. Empresa ainda livre. `app/api/views_core.py:378–424` · `app/ponto/services/afastado_avisa.py:46` |
| 2 | Hora efetiva, dedup, sequência e autoridade de tipo | Consultas da API e julgamento da tentativa. Empresa ainda livre. Duplicata da API termina aqui. `app/api/views_core.py:487–544,572–633` |
| 3 | Dedup e colisão na porta | Leituras da chave, mesmo tipo e tipo oposto. Retorno antecipado quando aplicável. `app/ponto/registro_batida.py:185–220` |
| 4 | INSERT da Batida | Unicidade por colaborador e timestamp. No caminho em autocommit, a inserção se confirma antes do trabalho subsequente dos signals. A disputa de unicidade pode causar espera entre inserções concorrentes. `app/ponto/models.py:111` · `app/ponto/registro_batida.py:222–225` |
| 5 | Signals de núcleo, onboarding e tempo real | Julgamento antes/depois da marca, recomposição de `TurnoMaterializado` em atomic próprio, atualização eventual de onboarding e `pg_notify`. As escritas liberam suas travas no término da respectiva transação. `app/ponto/signals.py:19–57` · `app/ponto/nucleo.py:40–70` · `app/colaboradores/signals.py:87–102` · `app/ponto/realtime.py:22–42` |
| 6 | Cartório de cada dia afetado e da véspera | Seleção inicial da célula. Para lavra elegível ordinária, atomic com **Empresa FOR NO KEY UPDATE → Colaborador FOR NO KEY UPDATE**. Releitura da célula, carga, grade, julgamento, lavras e precedência acontecem sob essas travas. Soltura ao sair do contexto de transações do julgamento unitário. `app/ponto/signals.py:97–140,167–172` · `app/ponto/services/cartorio.py:1055–1101,2481–2515` · `app/folha/export.py:599–618` · `app/chamados/models.py:3304` |
| 7 | Fechos e emissão dentro do cartório | Conforme o ramo, alcança célula, Disputa, Chamado, Pergunta e Justificativa. O salvamento da célula e seu evento são atômicos. Há emissão com push à supervisão dentro do julgamento. `app/chamados/models.py:3315–3338` · `app/ponto/services/justificativa.py:453–482` · `app/ponto/portas/celula.py:1557–1577` · `app/ponto/management/commands/detectar_ausencias.py:790–799` |
| 8 | Reconciliação de chamados e adesão | Após o cartório, signals chamam o reconciliador e o fechamento de adesão. Nos ramos S143 existe trava do contador DP seguida de `pg_advisory_xact_lock` da âncora, liberadas ao término do atomic do ato. `app/ponto/signals.py:245–280` · `app/chamados/services/fecho_runtime.py:86–146` · `app/pautas/services.py:367–382` |
| 9 | Reunião dos dias e agendamento mensal | Reúne os dias julgados no salvamento e os dias lavrados pelas células. Chama `recalcular_por_evento(serializar=True)` por um contexto que captura falhas. `app/ponto/registro_batida.py:30–51,244–251,267–277` |
| 10 | Callback mensal | Para cada dia candidato, atomic com **Empresa FOR NO KEY UPDATE → Colaborador FOR NO KEY UPDATE**. Relê cadastro, confirma Empresa, resolve competência, deduplica, apura e grava. Solta as travas ao sair do `with escopo`. `app/ponto/services/fechamento.py:2254–2284,2323–2342` |
| 11 | Publicação financeira do mensal | Dentro do escopo anterior: carga do universo, feriados, células, marcas, motor, `FechamentoMensal`, `DiaPago` e efeitos de exportada. Quando aplicável, adquire também **FechamentoMensal FOR UPDATE**. Soltura no término da transação externa do callback. `app/ponto/services/fechamento.py:749–875,1190–1200,1417–1479` |
| 12 | Retorno à API, desvio de escala e disputa | Atualização eventual de ordem, abertura de chamado ou disputa, perguntas e notificações. A transação do mensal já terminou. `app/api/views_core.py:667–749` |
| 13 | Foto, geofence, resolução de entrada e resposta | Foto inline pode criar `FotoBatida` e anotar `Batida` sob **Colaborador → Batida FOR UPDATE**. Geofence pode enviar push. Entrada pode fechar cobrança. Resposta segue ao final. `app/api/views_core.py:752–802` · `app/ponto/registro_batida.py:346–348,453–469` · `app/ponto/services/geofence.py:331–340` |

### Fronteiras importantes

- A trava de Empresa do cartório permanece até publicar a precedência, inclusive quando a lavra chama outros escritores. Se houver atomic externo, a soltura depende do término desse atomic. `app/ponto/services/cartorio.py:1055–1093,2481–2515` · `app/folha/export.py:599–627`
- A ordem inversa, quando o chamador já segura Colaborador, possui tratamento específico de adiamento do julgamento para depois do commit. `app/ponto/services/cartorio.py:2426–2454,2510–2515`
- A deduplicação mensal acontece **depois** da aquisição das travas, por chave Empresa e competência. Dois dias da mesma competência podem pagar duas aquisições e um único cálculo. `app/ponto/services/fechamento.py:2254–2277`
- O modo da Empresa é `FOR NO KEY UPDATE`, tanto no cartório quanto no mensal e na entrega do TXT. Duas lavras que disputam a mesma linha de Empresa serializam mesmo quando pertencem a colaboradores diferentes. `app/folha/export.py:599–618` · `app/folha/views.py:126,157`

## 2. A posse de Empresa explica a fila?

### Conta com x_1

| Componente | Soma em 68 batidas | Média por batida |
|---|---:|---:|
| Mensal | 45,70 s | 0,672 s |
| DiaPago | 1,13 s | 0,017 s |
| Cartório | 30,35 s | 0,446 s |
| Soma dos três | 77,18 s | **1,135 s** |
| Espera pela aquisição | 0,24 s | 0,004 s |

Fonte dos valores e cálculo: `x_1_medida.txt:2–6`. Os três primeiros componentes são uma aproximação do serviço sob Empresa, considerando suas respectivas fronteiras transacionais. A sonda mede fases, e o tempo exato de posse da linha permanece [nao verificado]. `app/ponto/services/cartorio.py:2481–2515` · `app/ponto/services/fechamento.py:2254–2284`

Supondo todas as batidas de uma única Empresa e aproximadamente 1,135 s de posse acumulada por batida:

| Batidas/minuto | Demanda da trava por minuto | Ocupação estimada |
|---:|---:|---:|
| 11 | 12,5 s | 21% |
| 30 | 34,1 s | 57% |
| 50 | 56,8 s | 95% |
| 60 | 68,1 s | 114% |

Conta derivada de `x_1_medida.txt:4–6`. Capacidade teórica aproximada de **53 batidas/minuto por Empresa**, sem outros escritores e sob as hipóteses acima.

**Onze batidas distribuídas uniformemente durante um minuto não saturariam a trava.** Onze chegando quase juntas podem formar fila, porque competem por dois trechos serializados no caminho individual. O agrupamento do access log é por minuto. A distribuição intraminuto e a concentração por Empresa estão [nao verificado]. `app/docs/RELATO.md:9641` · `app/folha/export.py:612`

### O que x_5 acrescenta

- Às 07:00 houve até oito esperadores, espera máxima de 14,3 s e 363,8 s somados de espera `tuple` naquela janela. O mecanismo de amplificação por rajada está demonstrado. `x_5_trava_em_producao.txt:92–108` · `app/docs/RELATO.md:9935`
- O serviço aproximado de oito batidas serializadas seria 9,1 s. É uma ordem de grandeza compatível com a fila observada, sob a hipótese de que sejam as mesmas chaves e que cada requisição consuma o serviço médio da sombra. A identidade dos bloqueadores está [nao verificado]. `x_1_medida.txt:4–6` · `x_5_trava_em_producao.txt:92–108`
- Às 07:30 apareceu espera de 43,3 s por Empresa e espera de 37,5 s por Colaborador. A ordem Empresa → Colaborador torna possível que um detentor de Empresa esteja esperando pelo dono. A cadeia concreta desse bloqueio está [nao verificado]. `x_5_trava_em_producao.txt:120–137` · `app/ponto/services/fechamento.py:2336–2338`
- Há bloqueadores cuja assinatura contém `ponto_diapago` e `ponto_fechamentomensal`, e outros com célula, eventos e chamados. As duas famílias são compatíveis com os respectivos caminhos do código. A assinatura de tabelas isoladamente não identifica a função responsável. `x_5_trava_em_producao.txt:66–90` · `app/ponto/services/fechamento.py:1417–1479` · `app/ponto/portas/celula.py:1557–1577`

### Outras causas

| Candidata | Evidência |
|---|---|
| Workers do Gunicorn | Configuração de dois workers gthread com quatro threads cada, portanto oito posições de atendimento simultâneo nessa configuração. Oito requests bloqueados podem ocupar essas posições. Saturação efetiva em produção [nao verificado]. `app/gunicorn.core.conf.py:2–6` |
| Conexões | Há conexão PostgreSQL por configuração Django. Esgotamento, fila de conexões e limite efetivo em produção [nao verificado]. `app/config/settings/saas.py:83–92` |
| Foto | Foto inline envolve dois registros e armazenamento em filesystem. Frequência e duração em produção [nao verificado]. `app/ponto/registro_batida.py:453–469` · `app/config/settings/saas.py:109–110` |
| Push | Web Push percorre inscrições e FCM chama `messaging.send`. A emissão do cartório pode ocorrer sob Empresa. A sombra fez mock do push. Tempo real dos provedores [nao verificado]. `app/chamados/push_utils.py:38–49` · `app/chamados/fcm_utils.py:85` · `app/ponto/management/commands/detectar_ausencias.py:790–799` · `x_1_medida.txt:8` |
| Trabalho próprio | Mesmo sem concorrência, a porta real tem p50 1,40 s e p95 3,18 s. É uma contribuição medida para a latência de base. `x_1_medida.txt:10` |

**Veredito causal:** o trabalho serializado explica um mecanismo real da fila. Ainda não existe atribuição quantitativa das 1.627 batidas lentas ao mensal, ao cartório, aos demais bloqueadores ou à saturação das threads. `app/docs/RELATO.md:9641,9935` · [nao verificado]

As decomposições v3 e v4 foram contaminadas pelo bloqueador criado pela própria sonda. Ficam descartadas para estimar a participação da espera pela trava. `app/docs/RELATO.md:10979–10981`

## 3. O que existe nos 30,91 s de «resto»?

São **20.761 de 43.170 consultas (48,1%)**, aproximadamente 305 consultas e 455 ms por batida medida. `x_1_medida.txt:2,9`

A sonda fornecida mede a porta `registrar_batida`. O trabalho anterior e posterior da view, incluindo o detector chamado antes do dedup da API, integra a análise da pilha completa. A atribuição de consultas desse trabalho ao «resto» da sonda está [nao verificado]. `app/api/views_core.py:424,521,648,690` · `x_1_medida.txt:1`

### Trabalho compatível com o resto

| Código | Trabalho |
|---|---|
| `registrar_batida` | Dedup, chave existente, colisão oposta, sanitização e INSERT. `app/ponto/registro_batida.py:183–225` |
| `julgamento_do_salvamento` | Carrega histórico e julga as versões anterior e atual, determinando os dias afetados. `app/ponto/turnos.py:3255–3286` |
| `recompute_turnos` | Recomposição materializada e emissão por fechamento de turno. `app/ponto/nucleo.py:40–97` |
| Signals restantes | Onboarding, tempo real, reconciliação de chamados e fechamento de adesão. `app/colaboradores/signals.py:87–102` · `app/ponto/signals.py:51–57,245–280` |
| Preparação do mensal | Reunião de dias, resolução de competência, releitura cadastral e deduplicação. `app/ponto/registro_batida.py:267–277` · `app/ponto/services/fechamento.py:2254–2277` |

A divisão dos 20.761 SQL entre essas funções está [nao verificado].

### Há leitura do histórico inteiro?

**Sim, em vários caminhos.**

- Antes do dedup da API, `detectar_bloqueio_turno_orfao` lista todas as batidas apuráveis e chama o pareador. `app/chamados/detector_anomalias.py:31–32` · `app/ponto/utils_turno_orfao.py:20–39`
- `_carregar_dias_das_batidas` consulta as marcas do colaborador desde o início do histórico, monta células e vínculos no envelope histórico, julga e posteriormente recorta a saída. `app/ponto/turnos.py:3140–3233`
- O julgamento da tentativa, utilizado pela API e pela colisão na porta, volta a esse carregador. `app/ponto/turnos.py:3070–3095` · `app/ponto/registro_batida.py:54–65`
- A apuração mensal também pode repetir a leitura histórica por dia de falta, pois `_furos_encerrados` chama `dia_encerrado` individualmente, que consulta o pareador. `app/ponto/services/fechamento.py:447–502` · `app/ponto/turnos.py:2067,1864–1880`

### Releitura concretamente dispensável

Dentro de `montar_grade_prevista_periodo_por_turno`, a função já carrega `_cels_gr` com as células da janela ampliada. Depois consulta novamente a mesma tabela para extrair o DNA dos marcos e das pausas. Os dois carregadores já aceitam o mapa de células como alimentação e fazem o mesmo recorte por colaborador e data em memória. `app/escala/utils.py:28–57,85–111,1433–1439,1545–1546`

A janela necessária está contida na carga existente, inclusive a véspera do primeiro dia. `app/escala/utils.py:1430–1439,1543–1561` · `app/ponto/turnos.py:1848–1861` · `app/escala/alimentacao.py:54–80`

Essa é uma candidata concreta a **duas consultas a menos por montagem elegível**, conservando a autoridade, os filtros e as respostas.

Há ainda dois pareamentos dentro da grade, mas eles recebem versões diferentes das atas. O primeiro usa as células lidas, e o segundo recebe atas produzidas em memória pela própria grade. É possível investigar compartilhamento da carga bruta, preservando os dois julgamentos. `app/escala/utils.py:1584–1603,2032–2049`

O código já possui um instrumento de alimentação desse tipo, `CargaDaJanela`, com memos delimitados por histórico, corte temporal e envelope de células. `app/ponto/turnos.py:3295–3373`

Também existe economia potencial no mensal, pois o adaptador entrega apenas `colaborador_ids=[id]`, embora já tenha a Empresa confirmada sob trava. O universo consulta todas as Empresas para montar o predicado de elegibilidade. Restringir a consulta à Empresa confirmada preserva o predicado quando a identidade e o corte são os mesmos. `app/ponto/services/fechamento.py:553–566,749–753,2274–2277,2336–2342`

## 4. Opções de cura

| Opção | Mudança | Ganho sustentado pela medida | Frescor e lei |
|---|---|---|---|
| **(a) Alimentação reutilizada** | Alimentar marcos e pausas com as células que a grade já carregou. Depois medir o reaproveitamento do histórico bruto e o escopo da Empresa no mensal. | Duas consultas por montagem elegível. Na x_1, 136 chamadas da grade no cartório dão até 272 consultas evitáveis nesse recorte, condicionadas ao builder usado. O tempo dessas consultas isoladamente está [nao verificado]. O custo exclusivo da grade inteira foi 14,32 s. `app/escala/utils.py:1545–1546` · `x_1_medida.txt:11` | Mantém o frescor atual. Permitida pela L-001, L-002 e MENOS-E-MAIS. `app/docs/LEIS.md:59–60` · `CLAUDE.md:175–179` |
| **(b1) Empresa por menos tempo** | Calcular a parte pura fora da trava e validar todos os insumos na entrada da publicação. | Pode retirar da posse parte dos 76,05 s de mensal e cartório. O POST continua pagando a computação. Economia efetiva [nao verificado]. `x_1_medida.txt:4,6` | Exige prova de que fato novo, transferência, mudança cadastral ou TXT concorrente invalidam a fotografia anterior. `app/ponto/services/fechamento.py:2336–2342` · `app/folha/views.py:126–157` |
| **(b2) Empresa em FOR SHARE nas lavras** | Lavras compatíveis poderiam coexistir enquanto a entrega conservaria modo incompatível. | Redução da fila potencialmente relevante. Custo individual de cálculo permanece. Ganho produtivo [nao verificado]. `app/folha/export.py:599–618` | Precisa migrar todo o protocolo de participantes, distinguir os modos na sentinela e provar ausência de promoção concorrente de trava. A guarda de exportação continua obrigatória. `app/folha/export.py:582–665` · `app/docs/LEIS.md:161` |
| **(b3) Chave Empresa/competência** | Separar competências distintas. | Duas batidas na mesma competência ainda disputariam a chave. A distribuição da fila por competência está [nao verificado]. `app/ponto/services/fechamento.py:2262–2269` | Requer protocolo comum também para TXT, cadastro, viradas e transferências. `app/folha/views.py:157` · `app/ponto/services/fechamento.py:2335–2342` |
| **(c) Pedido durável mensal** | Adaptar o mecanismo financeiro da REGEN para os fatos da batida. | Teto aritmético de retirada da pilha medido em 45,70 s + 1,13 s de DiaPago, aproximadamente 0,69 s por batida ou 42,7% do total, antes do custo novo de emissão. `x_1_medida.txt:4–5` | Introduz uma janela de gravado velho após a batida. O aval de frescor de 04/12 decide contra essa janela na competência aberta. `app/docs/PROMPTS.md:3500` |
| **(d) Tirar push externo do trecho crítico** | Preservar ato e intenção de notificar, enviando posteriormente. | A x_1 fez mock do push. Economia em produção [nao verificado]. `x_1_medida.txt:8` | Cabe preservar a condição de emissão, a trilha e a atomicidade do ato. `app/ponto/management/commands/detectar_ausencias.py:790–799` · `app/docs/LEIS.md:65` |

O custo exclusivo de `montar_grade_prevista_periodo` e de `dias_encerrados` soma **21,06 s**, 19,2% do total da x_1. Esse é o envelope de trabalho a investigar, e não uma previsão de economia integral. `x_1_medida.txt:11–12`

### Quem observaria o mensal velho na opção (c)?

| Leitor | Consequência |
|---|---|
| Confirmação da batida | A resposta usa a marca, seus campos e os resultados do ato. O mensal fica fora do conteúdo financeiro dessa resposta. `app/api/views_core.py:791–802` |
| Cartão, espelho e app | Podem ler rubricas online, porém `turnos_abertos` continua vindo do gravado. A existência da linha mensal também importa. `app/relatorios/cartao_pela_celula.py:48–69,346–380` |
| Lista e prontidão do fechamento | Podem apresentar totais, consistência ou turnos anteriores. `app/ponto/services/fechamento_lista.py:108–123` |
| Relatórios e CSV mensais | Leem `FechamentoMensal` e podem entregar os valores anteriores. `app/relatorios/views.py:76–104,147–168` |
| Aprovação em lote | Pode decidir com os mensais anteriores ao fato. `app/ponto/views.py:1296–1355,1384–1393` |
| Aprovação individual | Já deriva a leitura pela porta `fechamento_lido`, com as exceções da guarda. `app/ponto/views.py:1487–1542` · `app/ponto/services/fechamento.py:2178–2187` |
| TXT | Recalcula rubricas em leitura, mas usa `turnos_abertos` gravado em seu crivo. A defasagem chega a uma decisão financeira. `app/folha/views.py:199–208` · `app/folha/export.py:945–953` |

A REGEN possui as seguintes peças reaproveitáveis:

- Emissão do pedido com autoria, motivo, colaborador e data, representando uma competência. `app/ponto/portas/celula.py:1525–1545`
- Consumidor com transação durável que trava o evento e baixa a etapa financeira após lavra ou veto definitivo. `app/chamados/reconciliador.py:1744–1769`
- Cron a cada minuto, seleção de até cinco tentativas e distinção entre pendente e esgotado. `app/config/crons.py:429` · `app/chamados/reconciliador.py:1542,1582–1588`

A idade normal de um pedido dependeria da próxima rodada, da fila anterior e do cálculo. Pode exceder um minuto e ficar indefinida se esgotar as tentativas. Prazo máximo garantido [nao verificado]. 

[truncado em 20000 de 41670 caracteres]

## 20/12 05:28 · sessao 23723576b517 · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e Opus verificar | onde: app/api/views.py:1156

## Decisões

| Decisão | Entrega | Referência |
|---|---|---|
| D1 | A correção recebe as perguntas recém-carregadas do fio. O rótulo conserva a reutilização das instâncias da consulta do app. | `app/api/views.py:1094,1121,1156` |
| D2 | Preservados os juízes existentes, sem cópia de memo, comparação de respostas ou recarga adicional. | `app/api/views.py:1094,1156` |
| D3 | Comentário ajustado para descrever o universo e as instâncias efetivamente usados pelo rótulo. | `app/api/views.py:1119-1120` |
| D4 | R10 conta os julgamentos frios até a produção do rótulo. A igualdade de consultas entre uma e cinco perguntas foi preservada como asserção. | `app/api/tests/test_rotulo_da_espera_no_app.py:201-233` |
| D5 | Diff restrito aos dois arquivos autorizados, conforme `git status --short`. | `app/api/views.py:1156`, `app/api/tests/test_rotulo_da_espera_no_app.py:201` |

## RED-CERTO

- **T1:** executa `reabrir_por_colab` entre as duas cargas, confirma a limpeza da resposta e o incremento do contador. Na i5, a instância antiga permite indevidamente a correção, fazendo falhar `assertFalse`. `app/api/tests/test_rotulo_da_espera_no_app.py:235-254`, `app/chamados/models.py:2700-2706`.
- **T2:** titular com `is_staff=True` recebe «Falta a sua resposta» pelo GET real. M1 retira essa espera e deve derrubar a asserção final. `app/api/tests/test_rotulo_da_espera_no_app.py:256-263`.

Ambos usam o relógio congelado e o GET real. `app/api/tests/test_rotulo_da_espera_no_app.py:27,72-75`.

### Julgamentos frios no cenário do R10

Contagem esperada pela leitura do código, com todas as perguntas da fixture vivas e pendentes.

| Versão | Uma pergunta | Cinco perguntas |
|---|---:|---:|
| Base `921eb6f47` | 2 | 6 |
| i5 | 1 | 5 |
| i6 | 2 | 6 |

A consulta julga todas as perguntas. Na base e na i6, a porta de correção acrescenta um julgamento frio pelo curto-circuito de `fio_vivo`. O rótulo da i6 acrescenta zero. `app/chamados/services/pergunta_no_app.py:66`, `app/chamados/juizes.py:968,1720`, `app/api/views.py:1121,1156`.

A nova asserção observa os julgamentos antes da entrada em `rotulo_para_pessoa`, quando a espera já foi avaliada e a correção ainda será consultada. Assim, M7 deve falhar mesmo quando a contagem do GET inteiro coincide com a da cura. `app/api/tests/test_rotulo_da_espera_no_app.py:205-218`.

Contagens em execução e igualdade efetiva de consultas nesta volta [nao verificado].

## Comando para o Code

A partir de `app/`, executar R1–R10, T1 e T2.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  api.tests.test_rotulo_da_espera_no_app.RotuloDaEsperaNoAppTest \
  --settings=config.settings.ci --noinput
```

## Mutantes

M1–M5 continuam aplicáveis quanto ao comportamento descrito no laudo. A aplicabilidade literal dos patches originais da i5 está [nao verificado], pois o anexo contém seus efeitos, sem os diffs. Reconstruí os cinco abaixo. Todos os sete patches passaram individualmente por `git apply --check --recount --unidiff-zero`.

### M1 — Retirar a espera

Queda esperada em R1 e T2. `app/api/tests/test_rotulo_da_espera_no_app.py:100-106,263`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1121,1 +1121,1 @@
-            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))[0],
+            'status_display': rotulo_para_pessoa(c.status_local)[0],
```

### M2 — Usar o universo do payload

Queda esperada em R9 pela inclusão da pergunta da disputa não eleita. `app/api/tests/test_rotulo_da_espera_no_app.py:176-185`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1121,1 +1121,1 @@
-            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))[0],
+            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas))[0],
```

### M3 — Restringir a espera a dois estados

Queda esperada em R2. `app/api/tests/test_rotulo_da_espera_no_app.py:108-115`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1121,1 +1121,1 @@
-            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))[0],
+            'status_display': rotulo_para_pessoa(c.status_local, c.status_local in ('aberto', 'em_analise') and aguarda_o_colaborador(perguntas_cartao))[0],
```

### M4 — Excluir perguntas ausentes da consulta

Queda esperada em R6, pela ausência do julgamento C6 da pergunta morta. `app/api/tests/test_rotulo_da_espera_no_app.py:141-154`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1094,1 +1094,1 @@
-        perguntas_cartao = [perguntas_julgadas.get(p.pk, p) for p in perguntas_do_fio.get(c.pk, ())]
+        perguntas_cartao = [perguntas_julgadas[p.pk] for p in perguntas_do_fio.get(c.pk, ()) if p.pk in perguntas_julgadas]
```

### M5 — Retirar a reutilização das instâncias

Queda esperada na nova asserção de R10. `app/api/tests/test_rotulo_da_espera_no_app.py:217-218`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1094,1 +1094,1 @@
-        perguntas_cartao = [perguntas_julgadas.get(p.pk, p) for p in perguntas_do_fio.get(c.pk, ())]
+        perguntas_cartao = perguntas_do_fio.get(c.pk, ())
```

### M6 — Correção volta a receber as instâncias da consulta

Queda esperada em T1, pelo booleano indevidamente verdadeiro. `app/api/tests/test_rotulo_da_espera_no_app.py:254`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1156,1 +1156,1 @@
-            'pode_solicitar_correcao': pode_solicitar_correcao(disputa, perguntas_do_fio.get(c.pk, ())),
+            'pode_solicitar_correcao': pode_solicitar_correcao(disputa, perguntas_cartao),
```

### M7 — Rótulo usa somente as instâncias do fio

Queda esperada na nova asserção do R10, pelo julgamento frio adicional antes do rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:217-218`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1121,1 +1121,1 @@
-            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))[0],
+            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_do_fio.get(c.pk, ())))[0],
```

Mortes efetivas dos mutantes e motivos observados em execução [nao verificado].

## Prova entregue

- `python3 -m py_compile` passou nos dois arquivos modificados, com `PYTHONDONTWRITEBYTECODE=1` e cache temporário removido ao término. [nao verificado]
- `git diff --check` passou. [nao verificado]
- `git status --short` confirmou somente `app/api/views.py` e `app/api/tests/test_rotulo_da_espera_no_app.py` modificados.

**LEI-AKITA** — origem `app/api/views.py:1156`, testemunha `app/chamados/services/fio.py:255-257`, RED `app/api/tests/test_rotulo_da_espera_no_app.py:235-254`, juízes novos zero, padrão Single Source of Truth.

Suite, RED executado, mutantes mortos e homologação final [nao verificado], conforme o rito reservado ao Code e ao Opus verificador. [nao verificado]

## 20/12 05:25 · sessao 9d95e786f36e · - · - · origem=Ronald (tmux)

Leitura concluída sem escrita. Os resultados individualizados e referências foram enviados ao agente principal, incluindo:

- O261-F5C (1) curado na tarefa do dia pelo LU-02, (2) pendente de definição de destino, (3) relógio ainda interno, (5) escritores migrados parcialmente e tabelas duplicadas, (6) fila já lavrada com apresentação ainda incompleta, (7) divergência entre painel e fila ainda presente.
- LENVIVOS (2) selo verifica chamado vivo e contagem, (3) falta alarme, (4) omissão histórica não verificada, (5) colaboradores sem batidas continuam excluídos.
- ORFAS (1) seletor incompleto, (2) autoria fora do savepoint, (3) risco concorrente condicional com produtor efetivo não verificado.
- PREVISTO (1–3) possibilidades remanescentes com alcance real por medir, (4) implementação protegida e teste de UPDATE ausente, (5) sonda existente sem resultado disponível, (6) guarda repetida, (7) PK fixo, (8) comentário desatualizado. [nao verificado]

A abertura de PREVISTO (1–2) continua condicionada a caso real medido, conforme app/docs/CORTES.md:803. O restante deve passar pela ENTRADA-DE-OBRA, conforme CLAUDE.md:233–241 e app/docs/CORTES.md:854–855.

## 20/12 05:24 · sessao 3cb057a84a86 · - · - · origem=Ronald (tmux)

## Triagem das linhas atribuídas

A regra de entrada exige impacto real em colaboradores e dias. Abaixo de dez colaboradores e sem dinheiro errado exportado, a saída prevista é cadastro ou lista ao DP. Se uma obra altera juiz ainda em unificação, entra como fatia da dona. `CLAUDE.md:233-238`, `app/docs/CORTES.md:854-855`.

### CLOCK-INJECTION-RESTO

O padrão L-128 exige leitura única do relógio na borda e propagação do instante. `app/docs/LEIS.md:152`, `app/docs/GLOSSARIO.md:20`. Os remanescentes existem, mas não se demonstrou divergência temporal em produção [nao verificado].

| Função | Estado, porta e medida proposta | Arquivos da cura estimados |
|---|---|---|
| `aplicar_folgas_em_lote` | Sim, `app/escala/folgas.py:444-449`. A porta do Plano de Folgas já passa `hoje` e `agora` em `app/escala/views_plano_folgas.py:236-247`, perfil `editar_escalas` em `:29-32`. Medir pares da prévia real `previa_folgas`, comparando essas datas antes/depois da virada. Relavra células em `folgas.py:455-472`. | `folgas.py` e chamadores, 1–2 |
| `reparentar_folga` | Sim, `app/escala/folgas.py:520-574`. Comando `app/escala/management/commands/reparentar_folgas.py:34` e signal `app/escala/signals.py:186-204` omitem relógio. Censo de folgas manuais cujo vínculo não cobre o dia mediante `reparentar_folga(aplicar=False)` e `vinculo_cobre_a_data`, contando pessoa-dia por resultado. A diferença temporal pode alterar o `so_rejulgar` de `:574`. | `folgas.py`, `signals.py`, comando, 3 |
| `recusa_ancora_futura` | Sim, `app/escala/models.py:1085-1115`. Usa hoje novamente, inclusive quando chamada em `app/colaboradores/services/vinculo.py:162-163`. Porta `vincular_escala` para DP/RH/admin TI `app/colaboradores/views.py:429-466` e comando `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185`. Comparar o resultado do próprio juiz para as duas datas de referência, por vínculo. | Modelo e dois chamadores, 3–4 |
| `escala_auto_executor` | Sim, `inicio_do_efeito:24-31`, `aplicar_no_vinculo:87-108`, `desfazer:118-148`. Comando `app/escala/management/commands/ajustar_escalas_auto.py:39,95`, exige aval `!` no serviço `:96`. Medir alteração no início efetivo e prazo mediante `inicio_do_efeito` com hoje fixado, contando vínculos e dias com células entre os limites. Pode alcançar cálculo futuro pelas regenerações. | Executor e comando, 2 |
| `apurar_colab` | Sim, `app/escala/services/furos_diarios.py:18-26`. Cron de `apurar_furos_diarios` encadeado ao cartório `app/config/crons.py:1650`. Chamadores já passam hoje em `furos_diarios.py:95-98` e `app/colaboradores/services/pos_vinculo.py:89`. Comparar conjuntos retornados por `apurar_colab` com o relógio das duas bordas, contar pares diferentes. Métrica de cobrança, dinheiro direto [nao verificado]. | Serviço e chamadores que omitam o instante, 1–2 |
| `julgar_vinculo` | Sim, `app/colaboradores/services/vinculo.py:90-99,162-171`. Porta DP/RH/admin TI e chat `app/colaboradores/views.py:429-466`, `app/colaboradores/services/troca_pelo_chat.py:58,72`. Medir recusas distintas pelo juiz de piso e de âncora e `impacto_da_troca` para os mesmos pedidos. | Serviço, view, chat e comando, 3–5 |
| `_copiar_folga_padrao` | Sim, `app/colaboradores/services/vinculo.py:180-195`, chamado em `:314,330`; materializa mês corrente e próximo por relógio interno. Comparar janelas resultantes e folgas de calendário de vínculos que têm padrão e ainda não têm calendário próprio, usando `gerar_foto_folgas` como referência sem executá-lo. Pode alterar previsto. | `vinculo.py`, 1 |
| `pos_vinculo` | Sim, `reconciliar_apos_vinculo` lê relógio interno `app/colaboradores/services/pos_vinculo.py:56-80,86-93`. Entradas `app/colaboradores/services/vinculo.py:373`, `corrigir_escala_retroativa.py:238`, `app/ponto/views.py:3578`. Medir o intervalo de pessoas-dias que a função percorreria, excluindo `datas_com_decisao_humana`, e comparar `apurar_colab`. | Serviço e entradas, 3–4 |
| `julgar_celula` | Sim, `app/ponto/services/cartorio.py:2406-2415` aceita agora omitido, calcula hoje a partir dele e já repassa o mesmo par ao lote em `:2490-2494`. Signals sem agora `app/chamados/signals.py:241`, `app/ponto/signals.py:114`; vigia passa agora `app/ponto/services/vigia_de_hora.py:183`. Comparar em leitura os julgamentos `apply_=False` para instantes dos dois lados da virada, contando retornos distintos. | Cartório e entradas, ≥5 |

Validação cadastral não conserta divergência de relógio dentro de um ato. A origem é a respectiva borda temporal, obedecendo L-128 e L-001. Pré-requisito expresso na linha [nao verificado]. Impacto na competência já exportada de cada função [nao verificado]. As estimativas de arquivos são hipóteses de cura pelos chamadores citados.

### LASTRO-GUARDA-NO-CADASTRO

**Sim.** `gravar_tipo_ausencia` ainda grava sem consultar faixa em `app/ponto/services/ausencia.py:1989-2002`. O mapa e a recusa já existem em `app/ponto/precedencia.py:50-84,96-109`. O vigia lista tipos ativos fora do mapa em `app/ponto/services/vigia_ausencia.py:135-137,217-220`.

A porta `/ponto/tipos-ausencia/.../salvar/` em `app/ponto/urls.py:85-86` permite superusuário ou ação `editar_ausencias` (`app/ponto/views_tipos_ausencia.py:19-20,57-97`). A prévia do chat admite tipo presente no catálogo, sem perguntar faixa (`app/ponto/services/checar_ausencia.py:23-40`, chamada em `app/core/views_ia.py:943`). A escrita já exige faixa (`app/ponto/services/ausencia.py:75-81,418,779`).

**Medir:** começar no queryset real do vigia, depois confrontar tipos encontrados com `recusas_de_faixa` sobre os pares pessoa-dia de cada competência (`app/ponto/precedencia.py:309-330`). Separar tipos ativos sem uso, ausência existente com recusa e mera tentativa. Contar colaboradores, dias e recusas, e verificar competência entregue por `app/folha/export.py:668`. Nenhuma dessas quantidades é fornecida pelo dado raspado [nao verificado].

**Cura na origem:** exigir a faixa no escritor antes de criar ou ativar tipo e traduzir a recusa na view; mesma autoridade na prévia do chat. Três arquivos, além de selo: `ausencia.py`, `views_tipos_ausencia.py`, `checar_ausencia.py`. Aplicam-se L-001, L-002 e L-006 (`app/docs/LEIS.md:59-60,64`). Pré-requisito nomeado pela linha, fora o escopo literal do aval, [nao verificado].

### LASTRO-SALDO-BORDAS

A consulta comum de leitura é `recusas_de_faixa(pares)` (`app/ponto/precedencia.py:309-330`), restrita ao universo que efetivamente chega a cada leitura. A A2 estrita levanta `TipoSemFaixa`; a diagnóstica devolve a recusa nomeada pelo dia (`:447-465`). Contar pares únicos e pessoas únicas e cruzar o alcance financeiro e competência entregue. Números [nao verificado].

| Borda | Existência, produção, medida e cura |
|---|---|
| API espelho | **Parcialmente curada.** A palavra de recusa já vem do espelho (`app/ponto/services/espelho.py:326-327`), D4 devolve `sem_certidao` e recusa nomeada (`app/ponto/status_dia.py:272-281`). A API `/api/espelho/v2/` lê colaborador do usuário e D4, mas publica apenas seu status, sem fonte/rotulo próprios (`app/api/views.py:1309-1313,1454-1458,1554-1585`, `app/api/urls.py:81`). Medir diferença entre recusa real e payload, por colab/dia exibido. Cura de apresentação em `api/views.py`, se ainda necessária, 1 arquivo. |
| Reavaliação feriado | **Sim.** `espurios` chama A2 estrita sem tratamento local (`app/chamados/services/feriado_reavaliar.py:15-41`), cron 07:37 e evento (`app/config/crons.py:660`; serviço `:8-9,64-75`). Universo `universo()` de `batida_ausente` vivo com `dia_do_fato`. Recusa pode interromper reconciliação; `encerrar` altera chamado em `:44-61`. Curar no serviço, 1 arquivo. |
| Detector | **Sim.** `app/ponto/management/commands/detectar_ausencias.py:623-625` sem tratamento próprio. Cron a cada 5 min `app/config/crons.py:399`; cartório também entra no funil `detectar_ausencias.py:614-616`. Medir dias candidatos reais depois dos vetos régua/degenerada `:606-625`, usando recusa por par. Cura no funil, 1 arquivo. |
| Abriu e não bateu | **Sim.** `com_nomes` aplica faixa estrita `app/ponto/services/abriu_nao_bateu.py:94-124`; cron horário `app/config/crons.py:317`, comando `app/ponto/management/commands/lavrar_abriu_nao_bateu.py:30`. Medir chaves de `mudos`/`recusados` que resolvem colaboradores `:108-123`, data do ato. Cura no serviço, 1 arquivo. |
| Faltas de hoje | **Sim.** `app/ponto/services/faltas_de_hoje.py:32-62`; comando `app/ponto/management/commands/faltas_de_hoje_sem_cobranca.py:16`. Medir somente candidatos após os vetos e cobertura em `:32-60`. Cura no serviço, 1 arquivo. |
| Deslogados | **Sim.** `app/ponto/services/deslogados.py:141-168`; cron `app/config/crons.py:1680-1682`. Medir candidatos obtidos por `_dias_furados` e `_corrida` em `:143-162` e pares contidos na lâmpada `:165-166`. Cura no serviço, 1 arquivo. |
| Sem furo | **Sim.** `app/folha/services/sem_furo.py:16-32` chama A2 estrita sobre intervalo contendo marcos apagados; comando `app/folha/management/commands/colabs_sem_furo.py:13`. Universo da certificação e janela real `sem_furo.py:35-57`; medir recusas no intervalo efetivamente consultado, inclusive dias entre marcos apagados. Cura no serviço, 1 arquivo. |
| API mensageria | **Parcialmente curada.** `grade_do_posto` captura recusa e a grava em célula/buraco, sem proposta falsa (`app/escala/services/semana_do_posto.py:153-160,206-208`), mas API publica total de buracos e propostas sem a recusa nomeada (`app/api/views_mensageria.py:2136-2154`; `app/api/urls.py:56`). Medir buracos com `recusa` devolvidos pela grade real e omitidos pelo payload. Cura em API, 1 arquivo. |

Essas bordas produzem apresentação, cobranças ou contadores. Dano direto em dinheiro/competência exportada por cada uma [nao verificado]. Uma guarda cadastral diminui entrada futura, mas não elimina acervo. Lei L-001 e L-002, `app/docs/LEIS.md:59-60`. O próprio anexo bloqueia construtor das oito até caso real medido. `CLAUDE.md:233-238`.

### LASTRO-SALDO-CARTA-DE-TROCA

**Sim no caminho da cobertura.** A A2 já exclui carta de troca da disputa do dia (`app/ponto/precedencia.py:447-465`), mesmo aprovada. A porta altera os dois dias em par (`app/ponto/portas/celula.py:813-829`). O corte exige que a carta seja pedido até confirmação (`app/docs/CORTES.md:401`).

A cobertura, porém, aceita toda aprovada para folha e toda não rejeitada para cobrança (`app/ponto/turnos.py:2599-2608,2888-2920`), sem excluir carta. A grade marca a carta como ausência (`app/escala/utils.py:1310-1345`). O fechamento converte efeito ABONA em dias justificados (`app/ponto/services/fechamento.py:917-938`) e `por_dia_da_grade` calcula abono de dia de ausência pelo previsto menos coberto (`app/ponto/services/dia_pago.py:428-436`). Pode chegar a dinheiro. Exportada errada [nao verificado].

**Consulta:** `cobertura_ausencia_periodo` para folha/cobrança, filtrar vencedoras `troca_de_plantao`, confrontar com `fatos_do_periodo` e `por_dia_da_grade` sobre a grade da célula, contando somente diferenças pessoa-dia e minutos de abono, incluindo `DiaPago`/competência entregue (`app/folha/export.py:668`). O saldo depende de caso real medido, segundo o anexo.

**Origem:** a cobertura comum em `turnos.py`, alinhada à natureza não efetiva da carta e ao ato confirmado. Verificar leitores e teste de cobrança/diária. Cura estimada em 2–4 arquivos. L-001, L-002 (`app/docs/LEIS.md:59-60`) e corte `app/docs/CORTES.md:401`.

### PORTA-DE-[nome]-LE-A-TRANCA

**Sim.** O nascimento passa por `PerguntaDisputa.abrir` e `_sob_contrato` (`app/chamados/models.py:3424-3473`). O corpo único trava colaborador, recusa desligado (`:3501-3505`), resolve o dia real (`:3534-3537`) e grava pergunta (`:3673-3685`) sem consultar C20. A fábrica segue emissão (`app/chamados/services/fabrica_da_celula.py:126-135,160-176`); C6 só cala pergunta que já existe (`app/chamados/juizes.py:1603-1606`).

Censo de emissores direto: `app/chamados/services/disputa_emissao.py:471,938`, `app/chamados/services/declaracao_texto.py:403,709`, além da fábrica da célula. O anexo forneceu 58 casos históricos em três colaboradores; quantidade de dias únicos [nao verificado].

**Consulta:** percorrer candidatos de `motivos_a_perguntar` (`fabrica_da_celula.py:92-157`), usando o dia do turno resolvido e identidade do fato, e perguntar `dias_trancados` (`app/chamados/juizes.py:1126-1149`). Distinguir nascimento de reuso e conversa, comparar com perguntas datadas gravadas e época da tranca, contar pares únicos, pessoas e perguntas. Dinheiro direto [nao verificado].

**Origem:** guarda no nascimento real, sob trava, com dia já julgado, antes de `save(force_insert=True)` e preservando reuso e conversa. Aval define censo antes e sem construtor agora. Estimativa 1–3 arquivos e selo. L-051 e L-050 (`app/docs/LEIS.md:93-94`).

### DIAPAGO-ABONADOS-ACEITA-NULO

**Sim quanto à nulabilidade.** `DiaPago.minutos_abonados` segue `FloatField(default=0.0)` (`app/ponto/models.py:354`). `lavrar` recebe mapas e acumula valor zero por omissão (`app/ponto/services/dia_pago.py:319-323`); `por_dia_da_grade` deriva abono de dia de ausência, previsto e realizado (`:421-437`).

A soma usa `Sum` e converte `None` em zero (`:583-602`), a contagem de dias abonados usa `minutos_abonados__gt=0` (`:726-745`). A marca literal `sem_ata` no escritor e a catraca K1 nomeadas no anexo não foram localizadas [nao verificado].

Medida fornecida pelo anexo: uma pessoa, cinco dias com zero sem ata e zero leitor somando. Para repetir, filtrar `DiaPago.TIPO_DIA` de zero, confrontar com a célula correspondente e o retorno real da grade e `por_dia_da_grade`, contando pessoa-dia sem lavra, separados dos zeros demonstrados. Cruzar `soma_da_competencia`, competência entregue (`app/folha/export.py:668`) e demais leitores. Dano exportado [nao verificado].

A migração exige modelo, migração, escritor e leitores, pelo menos quatro arquivos. L-095 (`app/docs/LEIS.md:115`). Dependência expressa de JUSTIFICATIVA-PAGA-O-PERIODO, cuja obra está registrada em `app/docs/CORTES.md:629,644`. Pelo alcance informado, a ENTRADA-DE-OBRA não justifica abrir a cura agora (`CLAUDE.md:233-238`).

## 20/12 05:24 · sessao 3efb0f74aa2d · - · - · origem=Ronald (tmux)

**Leitura concluída, somente leitura.** Resultados dos oito grupos encaminhados ao agente principal, com referências de código, portas de produção, consultas propostas, pré-requisitos e estimativas de arquivos.

| Linha/item | Existe hoje | Alcance a medir | Cura estimada | Pré-requisito |
|---|---|---|---|---|
| HJ-066 | Sim | Usuários da dashboard e acessos por dia | 2 templates | Medir alcance |
| HJ-068 | Sim, contador já curado | Fio integral versus `qs_na_fila` | 3–4 arquivos | Nenhum declarado |
| HJ-071-NO-APP-NATIVO | Sim | Colab-dia com período publicado pelo espelho | 1–2 arquivos | HJ-071 | [nao verificado]
| HJ-073 | Sim | Decidir por causa, dia e permissão | 3–5 arquivos | Censo e F0 |
| HJ-058-MEDIA-AUSENCIAS | Origem não verificada, permissividade confirmada | Arquivos referenciados, órfãos, colaboradores e dias | 1–3 arquivos | Censo da origem |
| A4-PUSH 1 — reenvio | Sim | Reaberturas sem chamado acionável | 2–3 arquivos | Caso real medido | [nao verificado]
| A4-PUSH 2 — push duplo | Sim | Submissões PWA com chamado criado | 1–2 arquivos | Medir | [nao verificado]
| A4-PUSH 3 — textos | Sim | Ausências abertas por estado e origem | 2–3 arquivos | Medir | [nao verificado]
| A4-PUSH 4 — Histórico | Sim, perda efetiva não verificada | Edições interrompidas | 1–2 arquivos | Medir | [nao verificado]
| A4-PUSH 5 — selo | Sim | Teste do mapa `ESPERA` | 1 arquivo | Nenhum declarado | [nao verificado]
| A4-HISTORICO 1–5 | Sim | Ausências e leitores dos textos | 4–6 arquivos | Junto de A4-PUSH | [nao verificado]
| BO-ROTULO 1 | Sim | Chave sem leitor | 1 arquivo | Nenhum declarado |
| BO-ROTULO 2 | Sim, produtor não verificado | Fotos inválidas | 2–3 arquivos | Caso real |
| BO-ROTULO 3 | Sim | Linhas sem aviso cadastral | 1–2 arquivos | Medir |
| BO-ROTULO 4 | Possibilidade confirmada, defeito não verificado | Coincidências A11/C11/C14 e donos | 1–2 arquivos | Confirmar divergência |
| BO-ROTULO 5 | Sim, comportamento testado | A11 agregada e datada sem identidade comum | 1–2 arquivos | Lei/caso real |
| BO-ROTULO 6–7 | Sim, comportamento da lavra | Pares que mudaram desde a foto | 2–3 arquivos | Medir latência |

Referências centrais: `CLAUDE.md:233-238`, `app/docs/LEIS.md:59-60,90`, `app/docs/CORTES.md:809-810,855`. Dados de quantidade e efeito financeiro além dos anexos são [nao verificado].

## 20/12 05:23 · sessao c5bbf7d2aeb7 · ROTULO-APLICADA-SEM-BATIDA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar RED e mutantes, opus verificar | onde: app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379

### D1 — Confirmado

O explicador consulta `dia_da_pergunta_trancado` para compor o item apresentado na tela. As alterações são feitas no dicionário local `base`, sem escrita no banco, bloqueio de toque ou derivação própria da tranca. (`app/chamados/services/explicador.py:103-128`)

A autoridade permanece em `app/chamados/juizes.py:1096-1118`.

### D2 — Construído

Acrescentei exclusivamente o papel solicitado em `PERMITIDO`, preservando as demais entradas e as asserções. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379`)

### D3 — Censo de selos

Nenhum outro selo examinado exige nova entrada.

- O Resolver executa a própria classe O44, consumindo automaticamente a entrada nova. (`app/ponto/tests/test_resolver_passa_na_frente.py:545-554`)
- O contrato de vitalidade fiscaliza comparações por carimbo cru. (`app/chamados/tests/test_contract_leitores_vitalidade.py:334-367`)
- O selo do fio fiscaliza reduções booleanas de coleções. (`app/chamados/tests/test_o261_fio_tem_uma_porta.py:99-120`)
- O selo C7 fiscaliza decisões de fechamento. (`app/chamados/tests/test_c7_red_minimos.py:519-528`)

Há uma enumeração documental de leitores do C20 que ainda omite o explicador, em `app/core/juizes.py:162-163`. Relatada conforme D3.

### Prova

- `python3 -m py_compile` retornou código 0, com cache temporário removido. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379`)
- `git diff --check` e a conferência de aplicabilidade dos dois mutantes retornaram código 0.
- Suite e execução dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

### Diff da cura

```text
diff --git a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
--- a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
+++ b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
@@ -376,6 +376,7 @@ class O44SeloEstruturalTest(TestCase):
                                'o C6 (`dia_da_pergunta_trancado`): a tranca cala a pergunta nao tocada pelo admin'),
         'chamados/reconciliador.py': ({'dia_da_pergunta_trancado'}, 'horizonte das perguntas no reconciliador'),
         'chamados/services/disputa_emissao.py': ({'dia_da_pergunta_trancado'}, 'horizonte da pergunta existente'),
+        'chamados/services/explicador.py': ({'dia_da_pergunta_trancado'}, 'explica o encerramento da pergunta na tela'),
         'chamados/services/tarefa_do_dia.py': ({'dias_trancados'}, 'leitura em lote pelo C19'),
         # RESOLVER-B3-0312-1325: a porta consulta o acervo fechado pelo C20 antes de escrever.
         'ponto/services/veredito_celula.py': ({'dia_da_pergunta_trancado'}, 'recusa na porta do Resolver'),
```

### M12 — Remover o papel

RED esperado em `test_quem_le_a_tranca_em_producao`, pela chamada sem papel declarado. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-448`)

```diff
diff --git a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
--- a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
+++ b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
@@ -379,1 +378,0 @@
-        'chamados/services/explicador.py': ({'dia_da_pergunta_trancado'}, 'explica o encerramento da pergunta na tela'),
```

### M13 — Declarar o juiz errado

RED esperado em `test_quem_le_a_tranca_em_producao` e `test_MORDE_a_lista_de_papeis`, pela divergência entre o nome chamado e o nome declarado. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-448,475-479`)

```diff
diff --git a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
--- a/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
+++ b/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
@@ -379,1 +379,1 @@
-        'chamados/services/explicador.py': ({'dia_da_pergunta_trancado'}, 'explica o encerramento da pergunta na tela'),
+        'chamados/services/explicador.py': ({'competencia_trancada'}, 'explica o encerramento da pergunta na tela'),
```

## 20/12 05:22 · sessao f6388ce6f262 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: devolver ao construtor | onde: app/api/views.py:1094,1121,1156

## 1. Paridade entre GET e detalhe web

Para o titular comum, com os dados estáveis, os dois leitores usam `carga_dos_cartoes_do_fio`, `aguarda_o_colaborador` e `rotulo_para_pessoa`. A regra vale para os sete estados. `app/api/views.py:1007,1094,1121`, `app/chamados/views.py:230-236`, `app/chamados/templatetags/chamados_tags.py:72-79`, `app/chamados/services/verbos.py:162-167`.

| Caso | Resultado pela leitura do código | Referência |
|---|---|---|
| Disputa própria eleita | Mesma espera | `app/chamados/services/fio.py:260-276` |
| Disputa própria não eleita | Excluída do universo do rótulo | `app/chamados/services/fio.py:267-275` |
| Disputa externa eleita | Perguntas externas excluídas | `app/chamados/services/fio.py:265-275` |
| Disputa fechada | Perguntas excluídas | `app/chamados/services/fio.py:327-334` |
| Destino distinto | Espera no cartão de destino, com fallback para o container | `app/chamados/services/fio.py:98-118,344-347` |
| Chamado silenciado | Ausente do GET. Detalhe exibe o rótulo do estado | `app/chamados/services/janela_colab.py:70-74`, `app/chamados/views.py:223-235` |
| GLPI com registro local | Mesma preparação da espera e mesmo filtro de template | `app/chamados/views.py:281-293`, `app/templates/chamados/detalhe.html:37-47` |

### BLOQUEIA 1 — Titular que também é gestor

Contraexemplo concreto reproduzível pelo código.

- Colaborador com perfil `supervisor_posto`, chamado aberto próprio e pergunta viva sem resposta. A porta de alteração de perfil permite que o usuário vinculado ao colaborador receba `is_staff=True`. `app/colaboradores/views.py:1604-1615`, `app/core/credenciais.py:126-140`.
- No detalhe web, `_is_gestor` devolve `True` e a preparação retorna com a espera desligada. Resultado: **Com o DP**. `app/chamados/views.py:38-41,223-226`.
- No GET v2, basta possuir colaborador vinculado. Resultado: **Falta a sua resposta**. `app/api/views.py:952-962,1121`.

O login móvel de gestores tem restrição, mas o endpoint aceita autenticação por sessão e permanece acessível em desktop. `app/api/login_helpers.py:162-166`, `app/config/settings/base.py:34-41`.

É uma divergência introduzida pela volta, com produtor de perfil existente no código. Ocorrência em produção [nao verificado].

### FILA 1 — Colisão de identificadores GLPI

Contraexemplo: chamado local #42 e chamado #7 cujo `ticket_id_glpi=42`. O detalhe `/chamados/42/` procura primeiro o chamado local #42 e redireciona para ele. O GET serializa #7 normalmente. `app/chamados/models.py:553`, `app/chamados/views.py:244-250`, `app/api/views.py:1115-1121`.

Problema anterior à volta. Existência dessa colisão em produção [nao verificado].

## 2. Reutilização das instâncias

Com dados estáveis, a troca preserva o resultado de `pode_solicitar_correcao`. A disponibilidade continua delegada à disputa eleita, com o mesmo recorte por `disputa_id`, teto e predicado de espera. `app/api/views.py:1094,1156`, `app/chamados/models.py:2700-2706`.

### BLOQUEIA 2 — A reutilização pode alterar a disponibilidade de correção

As duas instâncias são carregadas em consultas distintas. `app/api/views.py:986,1007-1011`, `app/chamados/services/pergunta_no_app.py:50-67`, `app/chamados/services/fio.py:284-296`.

Contraexemplo com operações concorrentes:

1. O GET carrega uma pergunta viva, respondida, cuja disputa tem zero correções utilizadas.
2. Outro request solicita a correção. A porta limpa a resposta e incrementa `reaberturas_colab` para 1. `app/chamados/models.py:2814-2819`, `app/chamados/services/disputa_emissao.py:1834,1890-1892`.
3. O GET carrega o fio depois desse ato, mas substitui a pergunta recém-carregada pela instância respondida anteriormente. `app/api/views.py:1007-1011,1094`.

| Campo | Antes da volta | Depois da volta |
|---|---|---|
| `pode_solicitar_correcao` | `False` | `True` |
| `status_display` | Com o DP | Com o DP, embora a pergunta esteja pendente |

A regressão do booleano decorre diretamente da substituição em `app/api/views.py:1094,1156` e da guarda em `app/chamados/models.py:2700-2706`. O POST seguinte pode recusar a correção anunciada pelo GET ao reavaliar a disponibilidade. `app/chamados/models.py:2776-2784,2806-2812`.

Há produtor real para essa transição no POST de correção. `app/api/views.py:2633-2657`. Reprodução concorrente em execução [nao verificado].

## 3. Consumidores de `status_display`

- Na web, os detalhes e o cartão de atendimento renderizam o texto via `|espera`. A cor continua selecionada por `status_local`. `app/templates/chamados/detalhe.html:37-47`, `app/templates/chamados/detalhe_local.html:44-54`, `app/templates/chamados/partials/_card_atendimento.html:18-24`.
- O GET mantém o código `status` e entrega separadamente `status_display`. `app/api/views.py:1118-1121`.
- Consumidores JS ou nativos que comparem, filtrem ou escolham cor pelo texto recebido da API [nao verificado]. O código do cliente nativo não foi localizado na cópia.

## 4. Custo

### FILA 2 — Crescimento por pergunta morta datada

`perguntas_julgadas` contém somente perguntas que sobreviveram ao C6. As mortas podem já ter sido julgadas pela consulta e mesmo assim ficam fora do mapa. `app/chamados/services/pergunta_no_app.py:65-79`, `app/api/views.py:1008-1011`.

Contraexemplo: disputa aberta no teto de duas correções, com cinco perguntas datadas, sem resposta, em competência trancada, com células e chamados vinculados e sem toque administrativo posterior.

O caminho existe entre a tranca e o encerramento da fila, inclusive quando este é disparado em processo separado. `app/ponto/services/fechamento.py:1790-1797`, `app/chamados/services/competencia_trancada.py:305-330`.

Antes, o teto evitava julgar essas perguntas novamente pela disponibilidade de correção. Agora, o rótulo precisa julgá-las. `app/chamados/models.py:2704-2706`, `app/api/views.py:1121`.

Contagem adicional estática para essa configuração:

| Operação | Consultas |
|---|---:|
| Empresa, com memo frio | 1 |
| Tranca da mesma competência | 1 |
| Usuário de sistema existente, com memo frio | 1 |
| Busca de toque administrativo sem testemunha encontrada, com todos os vínculos | 5 por pergunta |

Referências: `app/chamados/juizes.py:1146-1208,1389-1505`, `app/core/utils.py:6-17`.

Assim, são **até 28 consultas adicionais para cinco perguntas**, nesse caminho específico. Com uma pergunta, oito. Contagem executada e frequência em produção [nao verificado].

A função `fio_vivo` tem curto-circuito e pode interromper os julgamentos diante da primeira viva. `app/chamados/juizes.py:1707-1720`.

Também há custos anteriores à volta:

- Uma consulta de followups por chamado pelo `order_by` aplicado dentro do laço, além das leituras de autor. `app/api/views.py:989,1101-1108`.
- Uma consulta por resposta dropdown que precise resolver posto ou escala. `app/chamados/models.py:4477-4500`.

## 5. POST e demais rotas

| Rota | Retorno | Referência |
|---|---|---|
| POST chamados v2 | `status: ok`, aviso | `app/api/views.py:982-985` |
| POST abrir chamado | ID, área, categoria e aviso | `app/api/views.py:2136-2144` |
| POST responder pergunta | Status, ID da pergunta e instante | `app/api/views.py:2598-2602` |
| POST solicitar correção | Status, correções usadas e limite | `app/api/views.py:2665-2669` |
| GET disputa/perguntas | Perguntas, respostas e histórico | `app/api/views.py:2530-2540` |

O único produtor de `status_display` de chamado localizado na API da cópia é o GET v2. `app/api/views.py:1121`.

## 6. Teste OS6 [nao verificado]

**Preservado.** O teste continua compilando o laço real do serializador e exercitando disputa própria e externa. Permanecem as três asserções de ID, disponibilidade e rótulo. Foram acrescentadas as dependências necessárias à execução. `app/folha/tests/test_os6_botao_do_dia_c6.py:300-326`.

Sua cobertura continua limitada ao cartão sem perguntas e à guarda da disputa externa, com a função de correção simulada. `app/folha/tests/test_os6_botao_do_dia_c6.py:313-321`.

## 7. RED e mutantes

| Prova | Motivo esperado pela leitura do teste | Referência | [nao verificado]
|---|---|---|
| RED | Espera ausente na base e julgamento frio repetido | `app/api/tests/test_rotulo_da_espera_no_app.py:84-91,99-114,200-209` |
| M1 | Retirada do predicado elimina a espera | `app/api/tests/test_rotulo_da_espera_no_app.py:99-114` |
| M2 | Universo incorreto inclui disputa não eleita | `app/api/tests/test_rotulo_da_espera_no_app.py:175-184` |
| M3 | Cinco estados deixam de apresentar espera | `app/api/tests/test_rotulo_da_espera_no_app.py:107-114` |
| M4 | Pergunta morta ausente deixa de passar pelo C6 | `app/api/tests/test_rotulo_da_espera_no_app.py:140-153` |
| M5 | Instâncias frias provocam julgamento repetido | `app/api/tests/test_rotulo_da_espera_no_app.py:200-221` |

As falhas listadas no anexo são compatíveis com os motivos esperados. O placar não contém as mensagens das asserções que falharam. Motivo exato observado em execução [nao verificado]. `x_4_placar.txt:1-7`.

R6 tem mordida estrutural legítima, pois exige a passagem pelo C6 mesmo quando o rótulo final seria idêntico. R10 exige tanto a contagem de julgamentos frios quanto a igualdade de consultas. `app/api/tests/test_rotulo_da_espera_no_app.py:140-153,200-221`.

### Classes de reprovação

- **Segundo juiz e derivação paralela:** a alteração delega aos juízes existentes. `app/api/views.py:1121`, `app/chamados/services/fio.py:226-257`.
- **Segundo escritor:** o diff acrescenta leituras. O caminho de tranca pode chegar ao `get_or_create` preexistente do usuário de sistema. `app/chamados/juizes.py:1405-1407`, `app/core/utils.py:6-17`.
- **Relógio:** o GET continua sem fornecer `agora` à consulta. O C6 pode ler `localdate()` internamente, reforçando a ausência de um horizonte temporal comum entre as leituras. `app/api/views.py:986`, `app/chamados/juizes.py:649-660`.
- **Campo com dois significados:** `status_display` passa deliberadamente a representar a espera ou o estado, conforme D1. A compatibilidade dos consumidores nativos permanece [nao verificado].

O anexo da volta informa 21.001 testes verdes e Ruff zero para o hash indicado. `x_5_volta.txt:1`. Os dois contraexemplos bloqueantes acima permanecem demonstráveis pela leitura do código. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado.

## 20/12 05:22 · sessao 40b52248312c · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: corrigir os textos remanescentes | onde: app/docs/TICKETS.md:170

## 1. Situação das filas da rf2

| Item | Veredito | Evidência |
|---|---|---|
| Fila 2 — dia normal | **Fechado** | Exige os cinco campos do diagnóstico. `app/ponto/tests/test_completude_marcos_do_dia.py:56–64` |
| Fila 2 — O247 | **Fechado** | Preserva as duas asserções e acrescenta abertura, esperado e motivo. `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132–137` |
| Fila 3 — abertura posterior sem dono | **Fechado** | Confirma ausência de vínculo e exige o diagnóstico completo de sábado. `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:88–99` |
| Fila 5 — dublê | **Fechado** | `app/ponto/tests/test_dia_batida_c1.py:123–130` |
| Fila 5 — três textos do O247 | **Fechado** | `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:13–14`, `:118–135` |
| Fila 5 — atributo `cls.ec` | **Fechado** | `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:66–69` |
| Fila 5 — help | **Fechado** | `app/ponto/management/commands/reconciliar_fantasmas.py:144–147` |

A fila 5 permanece **parcial no censo do repositório**, pelos textos identificados no item 6 deste laudo.

## 2. As tuplas negativas correspondem à regra

**D1 — dia normal.** A escala prevê 09h–18h, com intervalo das 12h às 13h. A saída das 12h é absorvida como intervalo por estar exatamente no marco previsto. Nenhuma batida posterior permite promovê-la a saída final. (`app/ponto/tests/test_completude_marcos_do_dia.py:26–32`, `app/ponto/turnos.py:1371–1389`, `:1156–1162`)

**D2 — O247.** E09:00 abre o turno. S12:00 e E13:00 são explicitamente internas. S18:02 está retratada e fica fora do universo apurável. (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:127–130`, `app/ponto/turnos.py:1383–1390`, `:3014–3023`)

Nos dois casos, a regra exige uma saída externa, encontra zero e produz:

```python
(False, 'E09:00', 1, 0, 'incompleto 0<1')
```

A derivação é consistente com `app/ponto/management/commands/reconciliar_fantasmas.py:86–91`, `:120–131`.

A origem intelectual da tupla e a ordem em que o construtor escreveu comentário e asserção [nao verificado].

## 3. Dia posterior sem dono

**A fixture é válida pelos dois caminhos da autoridade.**

- **Vigência.** O vínculo antigo termina em 24/10. O novo termina em 25/10 pela atualização do teste. Nenhum cobre 26/10. (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:54–58`, `:91–93`, `app/escala/alimentacao.py:223–225`)
- **Célula.** O setup gera células de domingo até quarta-feira. A geradora da segunda-feira pode ser recuperada pelo carregador, mas a autoridade a recusa por estar fora da vigência. (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:59–60`, `app/ponto/portas/celula.py:1464–1471`, `app/escala/alimentacao.py:155–160`, `:291–298`)

E13:00 inicia outro par, pois E07:00 S16:00 já encerrou o primeiro. Os marcos diurnos preservam a data de segunda-feira. `_abre` recebe ausência de dono e encerra a janela antes de incorporar S22:00. (`app/ponto/turnos.py:298–299`, `:1423–1427`, `:1496–1505`, `app/ponto/management/commands/reconciliar_fantasmas.py:103–125`)

**Limites da prova:** o teste também passaria se a célula de segunda-feira estivesse ausente, ou se uma implementação descartasse todos os turnos posteriores a `d0`. A asserção final observa o diagnóstico, enquanto M5 comprova especificamente a necessidade da guarda atual. (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:94–99`, `x_4_placar.txt:7`)

## 4. Preservação do diff

Os hashes dos cinco blobs da cópia coincidem com os índices de chegada de `x_7_delta.patch:1` e das quatro seções seguintes.

- Nenhuma asserção anterior foi retirada ou afrouxada no delta fornecido. A alteração da mensagem do O247 preserva `assertFalse(completo)` e `assertEqual(n, 0)`. (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:133–137`, `x_7_delta.patch:1`)
- A única alteração de produção apresentada é o help. (`x_7_delta.patch:1–15`, `app/ponto/management/commands/reconciliar_fantasmas.py:144–147`)
- A cópia não contém metadados Git. Comparação independente da árvore completa com a rf2 e certificação do hash do commit [nao verificado]. [nao verificado]

## 5. Mutantes e volta

| Mutante | Veredito | Mordida esperada |
|---|---|---|
| M1 | Correto | Os quatro casos originais e o novo caso sem dono falham. `x_4_placar.txt:3`, `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:73–107`, `:124–127` |
| M2 | Correto | E13:00 do domingo é interpretada pelos marcos antigos, incorporando S22:00. `x_4_placar.txt:4`, `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:79–86` |
| M3 | Correto | A sexta-feira sem dono passa a receber vínculo indevidamente. `x_4_placar.txt:5`, `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:101–108` |
| M4 | Correto | Derruba especificamente os dois testes negativos reforçados, além de seis outros. `x_4_placar.txt:6` | [nao verificado]
| M5 | Correto | Derruba exclusivamente o novo teste D5. `x_4_placar.txt:7` | [nao verificado]

O placar comprova as mortes pelos nomes dos testes. Patches efetivamente executados de M1–M3 e mensagens das falhas [nao verificado]. [nao verificado]

O RED ainda apresenta quatro falhas e dezesseis erros. A causa efetiva desses erros [nao verificado]. (`x_4_placar.txt:2`)

A volta informa **20.949 testes, zero vermelhos, zero fora da catraca e Ruff zero**, para o hash solicitado. (`x_5_volta.txt:1`) [nao verificado]

## 6. Leitores e achado restante

- **Help:** atributo da classe `BaseCommand`, destinado à ajuda do comando. Leitor operacional adicional [nao verificado]. (`app/ponto/management/commands/reconciliar_fantasmas.py:30`, `:143–147`)
- **Dublê:** integrava o ambiente da função extraída por AST. `handle` deixou de referenciar `EscalaColaborador`. (`app/chamados/tests/e4_apoio.py:14–20`, `app/ponto/tests/test_dia_batida_c1.py:123–130`, `app/ponto/management/commands/reconciliar_fantasmas.py:157–313`)
- **Atributo:** nenhum leitor de `cls.ec` ou `self.ec` localizado no O247. A criação do vínculo permanece. (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:66–69`, `:132`)

### FILA 1 — autoridade descrita incorretamente em outros textos

- `app/docs/TICKETS.md:170` ainda atribui expressamente a `_completude` a decisão fantasma versus legítimo, no registro histórico da O247.
- `app/ponto/tests/test_fantasmas_catalogo_premissa.py:4–6` ainda descreve a morfologia OK como evidência de turno fechado.

**Contraexemplo concreto:** E07:00 S13:00, com fim previsto às 19h, fica a 360 minutos do fim. O núcleo considera o turno fechado e o teste exige a reconciliação do chamado, apesar da morfologia incompleta. (`app/ponto/tests/test_reconciliar_fantasmas.py:111–119`)

O achado é documental. A decisão efetiva consulta o núcleo e a premissa do catálogo. (`app/ponto/management/commands/reconciliar_fantasmas.py:226–249`)

**Conclusão:** nenhum bloqueio demonstrado na fatia. Dano financeiro, alteração de competência exportada ou regressão em produção [nao verificado].

Nenhum arquivo foi criado, editado ou apagado durante esta verificação.

## 20/12 05:14 · sessao fda960832653 · ATA-X-TURNO-PAUSA · censo · origem=Code

RESUMO: achado | proximo: decompor os 201 dias por ramo do casador e escrever a bateria pela regra | onde: app/escala/utils.py:583

## 1. MAPA — da pausa reconhecida ao FURO_PARCIAL

A conclusão estrutural de x_3 procede. Existe um caminho pelo qual o casador recebe uma pausa reconhecida, atribui suas duas batidas aos marcos e posteriormente retira uma delas. Entretanto, existem outros caminhos capazes de produzir a mesma assinatura. (`app/escala/utils.py:450-479`, `app/escala/utils.py:583-604`)

Encontrei **seis degraus diagnosticáveis**.

| Degrau | Mecanismo | Como distingui-lo |
|---|---|---|
| 1. Seleção do turno | O alinhamento por papel exige exatamente um turno fechado no dia, com as batidas disponíveis e ainda não consumidas. | Registrar quantidade de turnos, identidade das batidas, `consumed` e retorno de `_papeis_do_turno`. (`app/escala/utils.py:457-467`, `app/escala/utils.py:1736-1744`) |
| 2. Admissão do papel | L-084 desativa o papel. Cadeia incompatível ou quantidade de pares superior às pausas disponíveis também devolve o casamento à DP. | Registrar motivo do abandono e distância das duas pontas externas. (`app/escala/utils.py:538-557`, `app/escala/utils.py:628-659`) |
| 3. [nome] | O par inicialmente ocupa dois marcos. A guarda posterior pode retirar uma perna. A DP possui a mesma guarda. | Comparar a atribuição imediatamente antes e depois da guarda, incluindo a exceção dos 90/15 minutos. (`app/escala/utils.py:515-521`, `app/escala/utils.py:583-604`, `app/escala/utils.py:672-688`) |
| 4. Projeção na régua | Marco casado sem coluna correspondente pode virar órfã. Pausas sem coluna nominal disputam os slots `I` disponíveis. | Comparar `abs_marcos`, `indices`, ocupantes e capacidade dos slots. (`app/escala/utils.py:1852-1884`) |
| 5. Segundo julgamento | O builder consulta novamente o juiz usando a ata montada em memória. A reconciliação subsequente percorre somente entrada e saída externas. | Comparar as pausas de `_turnos_pre` com as de `_turnos_juiz` e com os ocupantes finais. (`app/escala/utils.py:1599-1603`, `app/escala/utils.py:2038-2048`, `app/escala/utils.py:2125`, `app/escala/utils.py:2197`) |
| 6. Lavratura antiga | A ata persistida pode conservar uma resposta de julgamento anterior. O cartório pode pular uma célula cuja impressão continua válida. | Comparar a grade atual, a ata produzida dela e a ata gravada. (`app/ponto/services/cartorio.py:1651-1672`, `app/ponto/services/cartorio.py:1006-1016`) |

O caminho principal é:

1. `batidas_apuraveis` entrega as batidas válidas ao cartório, que chama o builder oficial. (`app/ponto/services/cartorio.py:1360-1379`)
2. `turnos_do_colab` fornece os turnos, e `intervalos_do_turno` fornece as pausas reconhecidas. (`app/escala/utils.py:1583-1603`, `app/ponto/turnos.py:485-529`)
3. `_papeis_do_turno` entrega entrada, saída, pares internos e batidas soltas ao casador. (`app/escala/utils.py:450-479`)
4. O builder produz `celulas`, `orfas` e minutos realizados. O realizado desconta as pausas reconhecidas pelo juiz. (`app/escala/utils.py:1849-1899`, `app/escala/utils.py:2202-2215`, `app/ponto/turnos.py:740-754`)
5. `ata_do_dia` publica lâmpadas, órfãs, contagens e minutos. (`app/ponto/services/cartorio.py:763-797`)
6. `classificar_dia` acusa `FURO_PARCIAL` quando há fato, previsão, dia encerrado e marco faltante, observadas as demais guardas. (`app/ponto/supra_juiz.py:330-359`, `app/ponto/supra_juiz.py:430-500`)
7. O cartório emite ou atualiza a cobrança e lavra o veredito. (`app/ponto/services/cartorio.py:2141-2197`)

**Distinção fundamental:** existem dois julgamentos do turno durante a montagem. Logo, a pausa reconhecida na segunda consulta pode aparecer órfã mesmo que a primeira consulta não tenha fornecido aquele par. A hipótese de x_3 sobre [nome] é verdadeira como mecanismo, mas sua participação nos 201 dias permanece [nao verificado]. (`app/escala/utils.py:1599-1603`, `app/escala/utils.py:2048`, `app/escala/utils.py:2125`)

O caso histórico col841, 20/10, confirma a assinatura da obra, com pausa 21:44–22:41, cadastro 01:00–02:00 e 681 minutos realizados. Sua reprodução na cópia atual permanece [nao verificado]. (`app/docs/BACKLOG.md:1941`)

## 2. CENSO FECHADO — escritores e leitores

### 2.1 Escritores e autoridades

| Estado | Autoridade ou escritor |
|---|---|
| Marcos congelados | `montar_dna`, consumido pelas portas de geração e regeneração da célula. (`app/ponto/management/commands/gerar_celulas.py:73`, `app/ponto/portas/celula.py:342`, `app/ponto/portas/celula.py:736`) |
| Associação batida–marco | `_match_marcos`, registrado como juiz único. (`app/core/juizes.py:222`, `app/escala/utils.py:617`) |
| Células e órfãs | Builders por turno e legado, incluindo distribuição das sobras, dispensas e reconciliação de pontas. (`app/escala/utils.py:818-851`, `app/escala/utils.py:1274-1386`, `app/escala/utils.py:1849-1986`, `app/escala/utils.py:2195-2197`) |
| Lâmpadas e representação da ata | `lampadas_do_dia` e `ata_do_dia`. (`app/ponto/services/cartorio.py:630`, `app/ponto/services/cartorio.py:763`) |
| Protesto | `classificar_dia`, com derivação do veredito pela entidade. (`app/ponto/supra_juiz.py:227`, `app/escala/models.py:1770`) |
| Persistência da ata, protestos e veredito | `CelulaDia.lavrar_veredito`, delegando à porta da célula. (`app/escala/models.py:1979-1989`, `app/ponto/portas/celula.py:1646-1736`) |
| Cadastro x realidade | O motor publica `_cadastro_x_realidade` em `ResultadoMes.dias_cadastro_x_realidade`. (`app/ponto/motor_calculo_v2.py:1839-1867`, `app/ponto/motor_calculo_v2.py:3013`) |

A ata provisória usada dentro da grade é escrita numa cópia em memória da célula. A persistência permanece pela porta. (`app/escala/utils.py:2038-2048`, `app/ponto/portas/celula.py:1725-1732`)

A decisão humana conserva seu veredito e protestos enquanto o cartório pode atualizar a ata factual. Esse controle precisa integrar a regressão. (`app/ponto/portas/celula.py:1694-1708`)

### 2.2 Leitores que chegam a dinheiro

| Rubrica ou decisão | Caminho atingido |
|---|---|
| Previsto | `minutos_previstos_do_dia`, previsto da grade, `_previsto_do_dia` do motor e consolidação da folha. (`app/escala/utils.py:2391-2451`, `app/escala/utils.py:1769-1790`, `app/ponto/motor_calculo_v2.py:1375`, `app/folha/export.py:1221-1281`) |
| Realizado | `periodos_do_dia` → `papel_por_minuto_da_ata` → pareador → realizado. (`app/ponto/juiz_batida.py:225`, `app/ponto/turnos.py:1562-1679`, `app/ponto/turnos.py:690-754`) |
| Períodos remunerados e intervalo | `_periodos_pelo_marco` lê a ata e pode substituir períodos fornecidos pela geometria. Uma mudança nas lâmpadas altera a possibilidade de aceitar a ata. (`app/ponto/motor_calculo_v2.py:582`, `app/ponto/motor_calculo_v2.py:664-734`) |
| Atraso, antecipada e HE | Zona 5 chama `_match_marcos` diretamente. A defesa da volta do intervalo também passa pelo casador mediante `marco_ocupado_pela_batida`. (`app/ponto/motor_calculo_v2.py:3353-3370`, `app/ponto/motor_calculo_v2.py:2370`, `app/escala/regua_defesa.py:454-487`, `app/escala/utils.py:440`) |
| Noturno e HE noturna | Os períodos e intervalos alimentam `_escrever_noturnas` e `_aplicar_he_noturna`. (`app/ponto/motor_calculo_v2.py:1114-1139`, `app/ponto/motor_calculo_v2.py:3101`, `app/ponto/motor_calculo_v2.py:3555`) |
| Intrajornada | `periodos_do_dia` distingue pausa batida e cadastrada. O motor consome os intervalos e calcula supressão. (`app/ponto/juiz_batida.py:379-419`, `app/ponto/motor_calculo_v2.py:2145`, `app/ponto/motor_calculo_v2.py:3072-3073`) |
| Retenção e TXT | `motivos_retencao_celula` lê veredito e protestos. A isenção L-033 exige exclusivamente `FURO_PARCIAL` e furo apenas de pausa. (`app/folha/export.py:1325-1353`, `app/folha/export.py:1427`, `app/folha/export.py:1483-1486`) |
| Projeções financeiras | `FechamentoMensal`, `DiaPago` e a comparação do gravado com a grade. (`app/ponto/services/fechamento.py:648`, `app/ponto/services/dia_pago.py:160`, `app/ponto/services/dia_pago.py:497`, `app/folha/porta_export.py:145`) |

Portanto, uma alteração de `_match_marcos` tem superfície financeira direta, mesmo com o diff limitado a `escala/utils.py`. (`app/ponto/motor_calculo_v2.py:3353-3370`)

### 2.3 Leitores de tela, diagnóstico e chamados

O censo estático dos consumidores localizados, incluindo os leitores intermediários, é o seguinte.

| Família | Leitores e referências |
|---|---|
| Leitura comum da ata | `escala/services/leitor_celula.py:170`, `:247`, `:314`, `:487`, que alimentam as grades e sobras dos consumidores. |
| Espelho, calendário e cartão | `app/ponto/services/espelho.py:512-545`, `app/colaboradores/services/calendario.py:436-468`, `app/relatorios/cartao_pela_celula.py:276-282`, `app/relatorios/pdf_espelho.py:280`, `app/templates/ponto/espelho.html:155-162`. |
| Relatórios, indicadores e inteligência | `app/relatorios/furos.py:135-155`, `:217-220`, `app/relatorios/dia_da_frota.py:25`, `app/escala/services/furos_diarios.py:16-34`, `app/inteligencia/calculadores.py:44`, `:143`, `:330`. |
| Lista DP e causa da retenção | `app/escala/services/cadastro_realidade.py:301`, `:447`, `:732`, `app/ponto/services/cxr_na_lista.py:79`, `app/ponto/services/esmeril_espelho.py:153-166`, `app/folha/causas.py:119-175`, `app/folha/portas_retencao.py:123`, `app/folha/previa.py:85`, `app/folha/services/sem_furo.py:23`. |
| Diagnóstico nominal do dia | `app/ponto/worklist.py:20-30`, `app/ponto/services/dia_do_colab.py:31-51`, `app/ponto/services/diagnostico_escala.py:157`, `app/pautas/services.py:461-462`, `app/colaboradores/services/feriado_do_posto.py:100`. |
| Lastro e encerramento | `app/ponto/services/lastro.py:84-180`, `:215`, `:448`, `app/chamados/signals.py:231`, `app/chamados/models.py:1387-1389`, `app/chamados/juizes.py:568-575`, `:1031-1083`, `:1533`, `:1663`, `app/chamados/reconciliador.py:903`, `:1341`, `:1802`, `app/ponto/services/entrada_sincronizada.py:26`. |
| Formação e materialização da pergunta | `app/chamados/services/tarefa_do_dia.py:112-128`, `:689-697`, `app/chamados/services/materializacao.py:446-454`, `:514`, `:564`, `app/chamados/services/disputa_emissao.py:87-88`, `app/chamados/services/carga_pergunta_viva.py:150-153`, `app/chamados/services/declaracao_texto.py:101-104`. |
| Detectores | `app/chamados/detector_anomalias.py:179-200`, `app/ponto/propositor.py:39`, `app/ponto/services/cluster_espurio.py:31-34`, `app/ponto/services/furos_sem_cobranca.py:35-57`, `app/ponto/management/commands/detectar_intervalo_ausente.py:29-67`. |
| Folga e simulação | `app/escala/folgas.py:735`, `:823`, `app/ponto/services/simular_dia.py:5-12`. |
| Vigias e instrumentos | `app/ponto/services/vigia_pareador_celula.py:76-80`, `app/ponto/services/vigia_entrada.py:82`, `:127`, `app/ponto/services/bordas_realizado.py:49-68`, `app/folha/services/vigia_pausa.py:62`, `:127`, `:157`, `app/ponto/management/commands/reconciliar_grade.py:117`, `app/ponto/management/commands/tripwire_celulas.py:266`, `:344`. |

Os leitores de chamados têm efeito potencial indireto na folha pela cobrança, resolução e retenção. Exemplos são o lastro da pergunta e a classificação do veredito retido. (`app/ponto/services/lastro.py:180`, `app/folha/export.py:1483-1486`)

O censo cobre os produtores e consumidores localizados pelas referências estáticas aos campos e às funções comuns. Chamadores dinâmicos, comandos efetivamente habilitados em produção e a incidência de cada consumidor nos 201 dias são [nao verificado].

## 3. LEIS HERDADAS E AVAIS

### Origem e autoridade

> L-001 — “ORIGEM, NUNCA BAND-AID: a cura vai no sitio que e a FONTE”. (`app/docs/LEIS.md:59`)

> L-002 — “TESTEMUNHA LE, NAO RECALCULA”. (`app/docs/LEIS.md:60`)

> L-007 — “campo de estado tem 1 escritor canonico + tripwire”. (`app/docs/LEIS.md:65`)

> ATA-PAUSA-ORDEM — “ata le o juiz do par, sem limite proprio; >3 h a CADASTRO x REALIDADE antes do pouso”. (`app/docs/PROMPTS.md:1527`)

O aval posterior de 08/11 acrescenta a obrigação de consultar a ocupação pelo juiz existente.

> “ocupacao pelo juiz core/juizes.py:200 marco_ocupado_pela_batida, bloco METADE PAUSA deixa de derivar, fixture contra o juiz”. (`app/docs/PROMPTS.md:1984`)

Na cópia, `marco_ocupado_pela_batida` transcreve a resposta de `_match_marcos`. A referência ao número antigo de linha no aval deve ser atualizada para o registro atual do juiz. (`app/escala/utils.py:400-449`, `app/core/juizes.py:222`)

### [nome]

O corte D1 das 18:00 foi substituído. Vale o item 1 de RESPOSTAS-1711-1950.

> “a guarda NAO tira a batida que esta a ate RAIO_DO_MARCO_MIN do PROPRIO marco E a mais de JANELA_CLUSTER_MIN da batida DONA do marco vizinho. Nenhum numero novo. Vale nos dois ramos, pela mesma funcao.” (`app/docs/CORTES.md:672`)

A comparação anterior permanece vigente. A implementação usa 90 minutos para o marco próprio e separação estritamente superior a 15 minutos da batida vizinha. (`app/docs/CORTES.md:672`, `app/escala/regua_defesa.py:387`, `app/escala/orfa_classe.py:16`, `app/escala/utils.py:515-521`)

**Consequência:** remover genericamente a guarda para qualquer pausa reconhecida violaria o corte vigente. (`app/docs/CORTES.md:672`)

### Pausa realizada e cadastro

> L-032 — “batida de intervalo fora do horario exato mas dentro do envelope E o intervalo -- nunca espuria, nunca HE”. (`app/docs/LEIS.md:82`)

> L-033 — “dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL, e a pergunta ao colab segue aberta sem bloquear”. (`app/docs/LEIS.md:83`)

> L-084 — “entrada E saida, as DUAS, a mais de 3 h dos seus marcos = o TURNO INTEIRO esta em outro horario e o cadastro NAO descreve o dia”. (`app/docs/LEIS.md:118`)

A L-084 determina Cadastro x Realidade, supressão da pontualidade contra aquele cadastro e contagem normal das horas trabalhadas. O predicado utiliza ambas as distâncias e o limite de 180 minutos. (`app/docs/LEIS.md:118`, `app/ponto/motor_calculo_v2.py:2184-2199`)

Há duas aplicações distintas do limite, a incoerência das pontas externas do turno e a incoerência das pontas da pausa. A segunda tem aval próprio.

> ATA-PAUSA-NO-MOTOR — “os 10 turnos de pausa a >3 h nas duas pontas explicados 10 de 10 (na CxR com causa l084_pausa ou com motivo nomeado por turno); dinheiro igual na frota (minutos, periodos, atraso, intrajornada) provado no DIFF.” (`app/docs/CORTES.md:518`)

O método `acusar_pausa_l084` referido nesse aval pertence ao trabalho histórico. Na cópia, a publicação existente ocorre por `_acusa_cadastro_x_realidade` e `ResultadoMes.dias_cadastro_x_realidade`. (`app/ponto/motor_calculo_v2.py:1839-1867`, `:3013`)

**Complemento de 18/12**, ausente da análise x_3.

> “em dia L-084 a pausa pre-assinalada nao desconta pelo cadastro [...], vale o resultado da main e o dia vai a CADASTRO x REALIDADE”. (`app/docs/PROMPTS.md:3996`)

Essa classe foi recebida pela ATA-X-TURNO-PAUSA como registro. (`app/docs/BACKLOG.md:1941`)

### Demais leis que decidem os controles

| Lei | Trecho decisório |
|---|---|
| L-020 | “dia + marcos sao DADO com DNA congelado, irretroativo”. (`app/docs/LEIS.md:71`) |
| L-031 | “quem decide se o intervalo NAO BATIDO indeniza e o CADASTRO”. (`app/docs/LEIS.md:79`) |
| L-085 | “A JORNADA PERTENCE AO DIA DE INICIO”. (`app/docs/LEIS.md:119`) |
| L-087 | “o papel (E/S) sai da ata contra o DNA congelado, o instante sai da `Batida`”. (`app/docs/LEIS.md:121`) |
| L-093 | “atraso + saida antecipada do DIA nunca passam de (previsto do dia - trabalhado do dia)”. (`app/docs/LEIS.md:113`) |
| L-099 | “O estrutural se separa do dado.” (`app/docs/LEIS.md:124`) |
| L-115 | “essa batida e a SAIDA do turno pela POSICAO, qualquer que seja o tipo GRAVADO”. (`app/docs/LEIS.md:158`) |
| L-131 | “todo o deficit de intra indenizada vai no periodo apos o ultimo vao reconhecido”. (`app/docs/LEIS.md:154`) |
| L-132 | “jornada nao atravessa troca de vinculo”. (`app/docs/LEIS.md:155`) |

O aval F4-PAR-PELA-CELULA resolve ainda a ausência de marco de pausa.

> “par da pausa LIDO dos marcos da celula (sem juiz novo); sem marco de pausa = CADASTRO”. (`app/docs/PROMPTS.md:2095`)

## 4. CONTRATO DE ENTRADA

| Elemento | Contrato |
|---|---|
| Fonte do cadastro | Célula do dia, DNA congelado, vínculo gerador e cadeia dos marcos declarados. (`app/docs/LEIS.md:71`, `app/escala/utils.py:1754-1768`) |
| Fonte do fato | Turnos e pausas reconhecidos pelo juiz do par. (`app/ponto/turnos.py:485-529`, `:1864-1879`) |
| Fonte da atribuição | `_match_marcos`. (`app/core/juizes.py:222`) |
| Unidade | Colaborador, `data_turno`, ocorrência da batida e par de pausa. `HH:MM` é a representação histórica da lâmpada. (`app/escala/utils.py:608-614`, `app/escala/utils.py:2111-2125`, `app/ponto/turnos.py:3025-3048`) |
| Universo | Batidas apuráveis, inclusive pendentes do DP, excluídas as retratadas. (`app/ponto/turnos.py:2992-3023`) |
| Piso da pausa | 15 minutos para descanso reconhecido. Pares abaixo do piso também chegam ao alinhamento por papel, com seu tratamento financeiro próprio. (`app/ponto/turnos.py:482-554`, `app/escala/utils.py:468`) |
| Escalas | Cadeia fixa ou personalizada, diurna ou noturna, com zero, uma ou duas pausas no DNA. Intervalo livre e intermitente têm ramos próprios. (`app/escala/models.py:1810-1824`, `app/escala/utils.py:1614-1638`, `:1751-1849`) |
| Exclusões e controles | Folga, ausência, dispensa, isenção, falta de vínculo, turno aberto, L-084 e excesso de pausas sobre os marcos disponíveis exigem os respectivos caminhos existentes. (`app/escala/utils.py:1274-1386`, `:457-467`, `:538-557`, `:628-644`, `:1751-1757`) |
| Escala operacional | Alimentação por janela e lote, com relógio recebido na borda. A construção deve aproveitar os turnos já carregados. (`app/escala/utils.py:1585-1603`, `app/ponto/services/cartorio.py:1360-1379`) |

O parâmetro `agora` do builder e o `ate` de `turnos_do_colab` precisam ser considerados na equivalência do instrumento. A consulta `_parear` do builder sem carga chama `turnos_do_colab` sem passar `ate=agora`. (`app/escala/utils.py:1585-1588`, `app/ponto/turnos.py:1864-1879`)

## 5. MATRIZ DE CASOS — regra antes do código

Fixtures sintéticas. Os números abaixo são gabaritos calculados para os horários escolhidos. A execução dos testes e seu estado RED ou GREEN são [nao verificado]. O critério é escrever os casos pela regra, conforme L-110 e L-114. (`app/docs/LEIS.md:138`, `:159`)

`D+1` significa o dia seguinte ao início do turno.

| Caso | Cadastro | Batidas | Resposta pela regra | Selo |
|---|---|---|---|---|
| Pausa deslocada | 07–11–12–19 | E07, S11:31, E12, S19 | As quatro batidas ocupam seus marcos. Previsto 660, realizado 691 min. A própria exceção [nome] exige preservar 11:31. (`app/docs/CORTES.md:672`, `app/ponto/turnos.py:740-754`) | RED histórico da guarda; controle da cura atual |
| Pausa atravessa meia-noite | 19–23:45–00:45–07 | E19, S23:30, E00:30 D+1, S07 D+1 | Pausa de 60 min no turno D. Previsto e realizado 660 min. Ambas as lâmpadas acesas na célula D. (`app/docs/LEIS.md:119`, `:121`, `app/escala/utils.py:1736-1744`) | RED de propriedade e conservação |
| Pausa fora de qualquer marco próximo | 19–01–02–07 | E19, S21:44, E22:41, S07 D+1 | Pausa real de 57 min, realizado 663 min. Ambas as pontas da pausa distam mais de 180 min dos respectivos marcos. Deve haver publicação CxR com a causa da pausa. (`app/docs/CORTES.md:518`, `app/docs/PROMPTS.md:1527`) | RED de CxR |
| Meia pausa | 07–12–13–19 | E07, S12:26, S19 | Ida ocupada, volta faltante. Pergunta legítima, dia pagável pela exceção L-033. (`app/docs/LEIS.md:79`, `:83`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:208-219`) | Controle |
| Meia pausa inversa | 07–12–13–19 | E07, E13:09, S19 | Volta ocupada, ida faltante. Pergunta legítima. (`app/docs/LEIS.md:83`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:221-230`) | Controle |
| Duas pausas | 07–10–10:30–14–14:30–19 | E07, S09:50, E10:20, S14:10, E14:40, S19 | Seis lâmpadas, duas pausas de 30 min, previsto e realizado 660 min. (`app/escala/models.py:1810-1824`, `app

[truncado em 20000 de 31733 caracteres]

## 20/12 05:12 · sessao 20f0c7dd7547 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code executar REDs, mutantes e selos, depois Opus verificar o diff | onde: app/ponto/portas/celula.py:415

# O50-CELULA-APOS-DESLIGAMENTO — volta 13

Base `4157a0756b372856d7301c029793ca8415414ac0`, conferida pelo `git rev-parse HEAD`. Cura escrita nos sete arquivos autorizados. `py_compile` e `git diff --check` retornaram 0.

## Decisões

**D1 — Trava condicional do regenerador.** O vínculo e seu colaborador são relidos do banco. Depois da extensão do horizonte, a porta examina as cobranças vivas e os dias efetivamente aptos ao nascimento. Havendo qualquer dessas condições, adquire Empresa → Colaborador antes da primeira escrita e relê os insumos sob a trava. `app/ponto/portas/celula.py:355-424`.

**D2 — Guarda do nascimento.** A criação pós-desligamento conserva as exigências de batida própria, competência aberta e entrega anterior ao dono. A comparação das declarações Python com a base identificou somente uma função produtiva alterada, `regenerar_celulas_vinculo`. `app/ponto/portas/celula.py:150-176`, `:429-438`.

**D3 — Dublês corrigidos.**

| Arquivo | Correção | Asserções originais preservadas |
|---|---|---:|
| `app/ponto/tests/test_cadastro_futuro_c3.py:295` | Fornece o candidato pós-desligamento vazio do apoio compartilhado. | 54 |
| `app/ponto/tests/test_cadastro_futuro_c5b.py:253` | Inclui as dependências do gerador na extração nominal. | 35 |
| `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:78` | Conserva os dublês de `travar_entrega` e `entregas_travadas`. | 20 |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1001` e `:1067` | Fornece a releitura do dono sob trava e completa a fotografia da frota aberta com a célula de hoje. | 260 |

A célula adicional do E4B já possui o DNA correto. Isso faz o controle de reescrita representar um intervalo inteiramente preenchido, conforme a condição do D1. A asserção `cadastro.travar.assert_not_called()` foi preservada. `app/ponto/tests/test_e4b_c5_sem_banco.py:1001`, `:1515`.

A preservação das asserções foi conferida por comparação AST. Resultado dos quatro módulos em execução [nao verificado].

**D4 — Teste da futura existente.** A segunda metade de `test_MORDE_C5_R_futura_existente_serializa_com_desligamento` agora exercita diretamente a porta, exige reescrita efetiva e ausência de aquisição de Empresa e Colaborador. A primeira metade continua verificando o desligamento anterior à reescrita pelo suplemento de feriado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1028`.

**D5 — Aviso verdadeiro.** O texto entregue a quem clicou passou a ser: [nao verificado]

> Dia 12/03/2026 após desligamento: ficou sem célula neste ato. A batida continua com o DP.

`app/ponto/portas/celula.py:639`.

**D6 — Mutantes E4B.** Atualizada a âncora de `regen_trava_sem_cobranca`. A alteração mutante continua acrescentando a trava indevida ao caso sem cobrança. Conferidas as âncoras dos dez mutantes que referenciam a porta, todas com ocorrência única. `app/chamados/tests/e4b_c7_mutantes.py:107-163`. Morte efetiva [nao verificado].

**D7 — Ruff.** As nove referências às variáveis do laço foram vinculadas por argumentos default nas três funções apontadas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1409`, `:1421`, `:1428`. Ruff indisponível no ambiente local. Resultado do lint [nao verificado].

**LEI-AKITA.** Origem em `regenerar_celulas_vinculo`, testemunha `esta_desligado`, RED em `app/ponto/tests/test_o50_celula_apos_desligamento.py:664`. Juízes novos = 0. Single Source of Truth. `app/ponto/portas/celula.py:140`, `:400-408`.

## RED-CERTO

Os três REDs principais foram escritos antes da cura produtiva. As precondições e os controles foram reforçados durante a construção. Os motivos dos vermelhos foram examinados por leitura. Execução na base [nao verificado].

| Teste novo | Motivo esperado do vermelho na base | [nao verificado]
|---|---|
| `test_RED_regen_sem_cobranca_com_celulas_existentes_nao_trava`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:664` | A base adquiria C incondicionalmente. O teste exige reescrita efetiva, zero travas de Empresa e Colaborador, inclusive no horizonte preenchido e nos dias ausentes cujo nascimento é vetado. |
| `test_RED_regen_nascimento_no_horizonte_trava_entrega_e_dono_antes_da_escrita`, mesmo arquivo `:716` | A base adquiria somente C no intervalo exclusivamente futuro. O teste exige E → C antes da reescrita da primeira célula e da criação da ausente no horizonte. Inclui concorrência com o gerador preenchendo essa ausência antes de C. | [nao verificado]
| `test_RED_regen_sem_trava_rele_desligamento_confirmado`, mesmo arquivo `:762` | A base reconhecia o desligamento mediante trava. O teste exige reconhecer o desligamento real confirmado, preservar a célula e adquirir zero travas de E e C. | [nao verificado]

### Testes existentes modificados [nao verificado]

Todos os testes abaixo estão em `app/ponto/tests/test_o50_celula_apos_desligamento.py`.

| Teste | Antes | Depois e motivo | [nao verificado]
|---|---|---|
| `test_MORDE_C5_R_futura_existente_serializa_com_desligamento`, `:1028` | Segunda metade exigia bloqueio do desligamento durante a reescrita pelo calendário. | Reescrita direta de futura existente, com zero travas. A aquisição incondicional tornaria o teste vermelho. | [nao verificado]
| `test_MORDE_ordem_da_escrita_real_sem_preparo_do_atendimento`, `:1057` | Buscava as três consultas com `next()`. | Exige explicitamente a presença das travas e da escrita antes de comparar sua ordem. A retirada da trava pela cobrança viva produz falha de asserção. |
| `test_RED_aceite_de_folga_adia_nascimento_para_o_gerador`, `:1113` | Esperava a promessa de nascimento na próxima geração. | Exige o aviso do D5. O texto antigo provoca o vermelho. |
| `test_RED_template_regenera_primeiro_dono_e_adia_o_segundo`, `:1179` | Esperava a mesma promessa em `barrados`. | Exige o aviso do D5, preservando as verificações da regeneração e do adiamento. |
| `test_RED_entrega_e_nascimento_serializados_nas_duas_ordens`, `:1396` | Funções internas capturavam variáveis do laço. | Vincula as nove referências por default. O vermelho correspondente é B023, conforme x_2. |

A exigência de serialização concorrente do nascimento com desligamento e entrega foi preservada nos testes de `app/ponto/tests/test_o50_celula_apos_desligamento.py:988`, `:1396`.

## Mutantes para o Code

Aplicar isoladamente sobre a cura. Os trechos abaixo descrevem as substituições. A morte dos mutantes permanece [nao verificado].

| Regra | Texto antes → texto depois | Teste que deve matar | [nao verificado]
|---|---|---|
| M1 — Suprimir a condição da trava, `app/ponto/portas/celula.py:415` | `if tem_cobranca or ha_nascimento_no_intervalo():` → `if True:` | RED sem cobrança e células existentes, `app/ponto/tests/test_o50_celula_apos_desligamento.py:664`. |
| M2 — Retirar a condição de cobrança viva, `app/ponto/portas/celula.py:415` | `if tem_cobranca or ha_nascimento_no_intervalo():` → `if ha_nascimento_no_intervalo():` | Controle da ordem da escrita com cobrança viva, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1057`. |
| M3 — Retirar a condição de nascimento, `app/ponto/portas/celula.py:415` | `if tem_cobranca or ha_nascimento_no_intervalo():` → `if tem_cobranca:` | RED do nascimento no horizonte, `app/ponto/tests/test_o50_celula_apos_desligamento.py:716`. |
| M4 — Ignorar o horizonte, `app/ponto/portas/celula.py:368`, `:401` | Guardar `ate_original = ate` antes da extensão e trocar `range((ate - desde).days + 1)` por `range((ate_original - desde).days + 1)` na decisão de nascimento. | RED do nascimento no horizonte, `app/ponto/tests/test_o50_celula_apos_desligamento.py:716`. |
| M5 — Considerar qualquer ausência como nascimento, `app/ponto/portas/celula.py:403-409` | Conservar `if dia in existentes: continue` e substituir a verificação seguinte por `return True`. | RED dos dias ausentes cujo nascimento é vetado, `app/ponto/tests/test_o50_celula_apos_desligamento.py:664`. |
| M6 — Suprimir a entrega, `app/ponto/portas/celula.py:416` | Trocar `entrega=True` por `entrega=False` na aquisição do regenerador. | RED do nascimento no horizonte, `app/ponto/tests/test_o50_celula_apos_desligamento.py:716`. |
| M7 — Suprimir a releitura sem trava, `app/ponto/portas/celula.py:365` | `ec = reler_vinculo()` → `pass` | RED do desligamento confirmado, `app/ponto/tests/test_o50_celula_apos_desligamento.py:762`. |
| M8 — Usar o dono anterior à trava, `app/ponto/portas/celula.py:417` | `ec = reler_vinculo(donos[dono_id])` → `ec = reler_vinculo(ec.colaborador)` | `test_MORDE_C5_R_rele_sob_C_com_desligamento_real`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:988`. |
| M9 — Conservar a fotografia anterior das células, `app/ponto/portas/celula.py:420` | `_exp, existentes, dias_pos, exp_pos = ler_insumos()` → `_exp, _celulas_relidas, dias_pos, exp_pos = ler_insumos()` | Controle da criação concorrente pelo gerador, `app/ponto/tests/test_o50_celula_apos_desligamento.py:747`. |
| M10 — Conservar a lavra lida antes da trava, `app/ponto/portas/celula.py:420` | `_exp, existentes, dias_pos, exp_pos = ler_insumos()` → `_exp_relida, existentes, dias_pos, _exp_pos_relida = ler_insumos()` | RED da entrega anterior ao nascimento, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1396`. |
| M11 — Restaurar a promessa do cron, `app/ponto/portas/celula.py:639` | `ficou sem célula neste ato. A batida continua com o DP.` → `a célula nasce na próxima geração, pela batida própria` | REDs do aceite e template, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1113`, `:1179`. |

### M12 — Inverter a ordem de aquisição

`app/ponto/portas/celula.py:187-192`.

Antes:

```python
if entrega and not travados:
    for empresa_id in sorted(set(empresas_por_dono.values()) - {None} - entregas_travadas()):
        travar_entrega(empresa_id)
faltam = sorted(set(ids) - travados)
if faltam:
    PerguntaDisputa.trava_na_ordem(faltam)
```

Depois:

```python
faltam = sorted(set(ids) - travados)
if faltam:
    PerguntaDisputa.trava_na_ordem(faltam)
if entrega and not travados:
    for empresa_id in sorted(set(empresas_por_dono.values()) - {None} - entregas_travadas()):
        travar_entrega(empresa_id)
```

Mordida esperada pelo RED do nascimento no horizonte, que compara a ordem das consultas SQL. `app/ponto/tests/test_o50_celula_apos_desligamento.py:716`.

## Módulos para o Code executar

**REDs e quatro selos da volta**

- `ponto.tests.test_o50_celula_apos_desligamento`
- `ponto.tests.test_cadastro_futuro_c3`
- `ponto.tests.test_cadastro_futuro_c5b`
- `escala.tests.test_escala_nao_descreve_c5_sem_banco`
- `ponto.tests.test_e4b_c5_sem_banco`

**Regressões das extrações e composição dos atos**

- `ponto.tests.test_cadastro_futuro_sem_banco`
- `ponto.tests.test_cadastro_futuro_c3_folgas`
- `ponto.tests.test_cadastro_futuro_c5`
- `ponto.tests.test_cadastro_futuro_c5d`
- `ponto.tests.test_cadastro_futuro_c5e`
- `ponto.tests.test_razao_sobra_c15n_sem_banco`
- `ponto.tests.test_resolver_passa_na_frente`
- `ponto.tests.test_ordem_regen_julga_antes_do_dinheiro`
- `escala.tests.test_gerador_folgas`
- `escala.tests.test_o143_batida_sem_vinculo`
- `escala.tests.test_atomicidade_plano_folgas`
- `chamados.tests.test_o199_aceite_de_folga_decide_o_dia`
- `chamados.tests.test_porta_confere_trava_entrega`
- `colaboradores.tests.test_feriado_matriz_p1`

Executar também os mutantes que referenciam `REGEN` em `app/chamados/tests/e4b_c7_mutantes.py:107-163`.

## Achado de escopo

O suplemento de futuras do template possui aquisição própria de C antes da seleção das células, inclusive quando a seleção retorna vazia. Esse comportamento tem selo específico em `app/ponto/tests/test_o50_celula_apos_desligamento.py:776` e sua origem está fora dos sete arquivos autorizados, em `app/ponto/services/cadastro_futuro.py:30-36`.

A cura do D1 alcança a aquisição feita pelo regenerador. O número total de colaboradores travados durante o ato completo de salvar um template permanece [nao verificado].

## Entrega e verificação pendente

Sete arquivos alterados, todos do recorte autorizado. Sintaxe conferida com `python3 -m py_compile`, cache temporário removido e `git diff --check` sem apontamentos.

Execução dos REDs na base, suíte sobre a cura, morte dos mutantes, Ruff, efeitos concorrentes reais e efeitos em produção [nao verificado]. Certificação pelo Code e APROVA-DIFF pelo Opus pendentes. [nao verificado]

## 20/12 05:11 · sessao 7b781cfbcf38 · SOBRAS-O169-E4C-F5 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter corte Ronald sobre a extensao do D3 aos dois escritores | onde: app/docs/BACKLOG.md:2508

## 1. O que a retenção protege

| Escritor | Comportamento atual | Prova |
|---|---|---|
| Entrada sincronizada | Após fechar o chamado, rejeita a justificativa pendente apontada por ele. | `app/ponto/services/entrada_sincronizada.py:32-47` |
| Triagem da batida | Após fechar a cobrança de entrada ou saída, rejeita a justificativa pendente apontada. | `app/ponto/services/triagem_batida.py:610-626` |
| Porta canônica | Seleciona pendentes pelo ponteiro **ou** pelo `chamado_origem`, elimina duplicatas, relê sob trava e consulta a retenção. | `app/ponto/services/justificativa.py:453-484,572-589` |

A porta protege três situações.

- **`irma_orfa`** — existe pergunta respondida pelo colaborador, ainda sem validação nem materialização. A retenção preserva a decisão humana pendente. `app/chamados/reconciliador.py:442-459`, `app/chamados/models.py:2102-2135`.
- **`justificativa_alheia`** — durante a aprovação de J1 pelo DP, outra justificativa pendente J2 vinculada ao chamado fica protegida da rejeição automática. `app/chamados/reconciliador.py:450-469`.
- **A própria justificativa em aprovação** — fica excluída do universo de rejeição, inclusive quando o portão de retenção é dispensado. `app/ponto/services/justificativa.py:475-477,553-571`.

A porta também preserva uma justificativa compartilhada quando qualquer chamado do lote que a alcança estiver retido. `app/ponto/services/justificativa.py:581-589`.

**Os 78 chamados da sonda correspondem à retenção `irma_orfa`**, por inferência do código. A sonda roda fora do contexto de aprovação e `_APROVANDO` começa com `None`. `x_2_sonda.py:45-54`, `app/chamados/reconciliador.py:429-469`.

### Alcance medido

| Universo potencial | Chamados | Justificativas | Colaboradores |
|---|---:|---:|---:|
| Escrita direta | 265 | 264 | 132 |
| Porta com retenção | 187 | 187 | 97 |
| Divergência | **78** | **77** | **60** |

Fonte: `x_1_sonda.txt:9-18`.

**A sonda mede alcance potencial.** Seleciona chamados vivos, lê vínculos pendentes e calcula conjuntos. A execução ocorre em transação somente leitura. `x_2_sonda.py:22-54,134-142`.

Há uma ressalva importante. Ambos os escritores já consultam guardas de conversa antes do fechamento. O universo dessas guardas inclui perguntas da origem e do destino, pelo mesmo juiz de respostas sem veredito. A sonda não executa esses gates nem verifica se a transição seria aceita. `app/ponto/services/lastro.py:215-237`, `app/ponto/services/triagem_batida.py:596-613`, `app/ponto/supra_juiz.py:688-732,754-759`.

O número de rejeições efetivamente indevidas permanece **[nao verificado]**. O contador de rejeições históricas com a descrição pesquisada retornou zero. `x_1_sonda.txt:19-20`.

## 2. Nos 78, rejeitar ou reter?

**Reter, pela regra vigente da porta, enquanto persistir a condição de retenção.** `app/ponto/services/justificativa.py:581-589`.

O D3 define o universo de justificativas alcançáveis. O BACKLOG registra literalmente:

> toda pendente de origem+ponteiro, D4 fora com contador, fecho cru

`app/docs/BACKLOG.md:853`.

O complemento R7 estabelece a precedência da retenção sobre esse universo:

> retencao = portao, D3 = quem morre com portao aberto

`app/docs/RELATO-ARQUIVO.md:44672`.

O corte está materializado na porta:

> Candidata de chamado RETIDO fica pendente -- inclusive a que outro chamado do lote tambem alcanca (a mais restritiva).

`app/ponto/services/justificativa.py:547-550`.

Portanto, sob o estado fotografado pela sonda, a regra D3/R7 preserva as 77 justificativas divergentes. A aplicação dessa decisão aos dois escritores externos é a questão de escopo ainda aberta. `x_1_sonda.txt:13-18`, `app/docs/BACKLOG.md:2508`.

## 3. A migração já está autorizada por lei?

**A unificação dos escritores é exigida pela L-007. A extensão do comportamento D3 aos dois escritores exige corte específico.** `app/docs/LEIS.md:65`, `app/docs/BACKLOG.md:2508`.

| Lei candidata | Responde? | Fundamento |
|---|---|---|
| L-007 — escritor único | Sim, quanto à arquitetura | Exige um escritor canônico por estado. `app/docs/LEIS.md:65` |
| L-001 e L-002 — origem e autoridade única | Sim, quanto ao local da cura | Fundamentam a centralização do escritor e do predicado. `app/docs/LEIS.md:59-60` |
| D3, D4 e R7 | Sim, dentro do escopo aprovado | Definem candidatos e retenção para a retratação e os dois fechamentos de não-protesto do cartório. `app/docs/BACKLOG.md:853,2435`, `app/docs/RELATO-ARQUIVO.md:44672` |
| L-130 | Parcialmente | Define o que é uma pergunta respondida para todas as finalidades, inclusive retenção. A extensão da rejeição de justificativas fica fora dessa definição. `app/docs/LEIS.md:153` |
| O168 — juiz do veredito | Parcialmente | Protege a conversa sem veredito no pai/destino. Os dois escritores já consultam essa autoridade antes de fechar. `app/docs/CORTES.md:587`, `app/ponto/services/lastro.py:229-237`, `app/ponto/services/triagem_batida.py:605-609` |
| L-020, L-061 e lâmpada | Parcialmente | Fundamentam o julgamento do marco e do fechamento. O destino da justificativa vinculada depende do D3/R7. `app/docs/LEIS.md:71,96`, `app/docs/BACKLOG.md:1890` |
| L-081 — cura mais restritiva | Insuficiente para autorizar a extensão | A própria lei ressalva o caso enquadrado na L-009. `app/docs/LEIS.md:67,110` |
| L-004, L-008 e L-009 | Sim, quanto à necessidade do aval | A rotina é autorizada dentro do escopo literal. A ausência de movimentação financeira não amplia o aval. `app/docs/LEIS.md:62,66-67`, `CLAUDE.md:31-32` |

**Trecho decisivo da L-007:**

> UM ESCRITOR POR ESTADO, NADA EM BRANCO: campo de estado tem 1 escritor canonico + tripwire; acao critica grava usuario, antes/depois e motivo

`app/docs/LEIS.md:65`.

**Trecho decisivo sobre o escopo desta obra:**

> migrar muda universo D3 = aval

`app/docs/BACKLOG.md:2508`.

A pendência é, portanto, o aval de extensão do D3, já expressamente registrado no BACKLOG. `app/docs/BACKLOG.md:2508`.

## 4. Pergunta ao Ronald

**Quando uma batida real encerra a cobrança, a justificativa vinculada deve permanecer pendente se houver resposta do colaborador aguardando decisão do DP?**

- **A — Reter pela porta canônica.** Preserva potencialmente 77 justificativas de **60 pessoas** e deixa o tratamento pendente para o DP.
- **B — Preservar o resultado dos escritores diretos.** Mantém **60 pessoas** potencialmente expostas à rejeição automática dessas 77 justificativas.

Nas duas opções, há zero justificativas divergentes em competência entregue no recorte. Custo financeiro efetivo e quantidade de atos que realmente ocorreriam **[nao verificado]**. `x_1_sonda.txt:13-20`.

## 5. Arquivos da cura, testes e obras em voo [nao verificado]

### Arquivos da cura

| Arquivo | Intervenção proposta |
|---|---|
| `app/ponto/services/entrada_sincronizada.py:32-47` | Substituir a rejeição direta pela porta. |
| `app/ponto/services/triagem_batida.py:610-626` | Substituir a rejeição direta pela porta. |
| `app/ponto/services/justificativa.py:527-589` | Incorporar os chamadores conforme o corte, preservando o motivo e a ordem das travas. |
| `app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:128-131` | Ampliar a proteção contra escritores externos. |

A integração deve considerar a transação do fechamento, pois hoje a rejeição direta está depois da chamada à transição, enquanto a porta D3 pressupõe a rejeição dentro da transação do ato. `app/chamados/services/fecho_runtime.py:146-172`, `app/ponto/services/justificativa.py:541-544`.

### Testes que fixam o comportamento atual [nao verificado]

- Retenção de irmã órfã e liberação após consumo das respostas. `app/chamados/tests/test_bug31_irma_orfa.py:90-129`.
- Porta retém a justificativa com irmã órfã e protege J2 durante aprovação de J1. `app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:225-265`.
- D3 alcança justificativa de origem sem ponteiro. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:299-308`.
- Retenção de justificativa alheia ligada somente pela origem. `app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:32-69`.
- Os fechadores por batida respeitam a guarda de conversa. `app/ponto/tests/test_e4b_c5_sem_banco.py:296-337,392-420`.
- Saída fecha o turno correto e preserva outro turno aberto. `app/ponto/tests/test_selo_saida_fecha_turno_certo.py:85-110`.
- O selo C6 enumera somente os dois leitores originais, deixando os escritores externos fora da cobertura. `app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:128-131`.

Execução dos testes e existência de teste específico que demonstre os dois escritores rejeitando uma justificativa apesar da retenção **[nao verificado]**. [nao verificado]

### Obras em voo

- **DIA-DA-BATIDA-JUIZ-UNICO** — aberta, com `triagem_batida.py` no inventário. `app/docs/BACKLOG.md:1929`, `app/docs/RELATO.md:454`.
- **APP-MENSAGENS-MSG-0** — trabalha em `justificativa.py`, com a fatia de contagem do encerramento em andamento. `app/docs/BACKLOG.md:2708`, `app/docs/RELATO.md:1609,1797`.
- **DP-LOTE-SEM-TRAVA** — obra relacionada à mesma porta, registrada como no ar desde 14/12. `app/docs/BACKLOG.md:2510`.

Sobreposição nos diffs atuais dessas obras e obra simultânea em `entrada_sincronizada.py` **[nao verificado]**.

**Limite da conclusão:** o achado estrutural está demonstrado, assim como a exposição potencial de 60 colaboradores. O dano efetivo permanece [nao verificado]. A extensão do D3 aguarda o corte registrado em `app/docs/BACKLOG.md:2508`.

**Leitura:** duas janelas excederam o teto solicitado da dieta (`app/docs/LEIS.md:1-163` e `app/ponto/services/justificativa.py:453-589`). O hash da cópia não pôde ser conferido independentemente [nao verificado].

## 20/12 05:11 · sessao 1353c77b346a · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e mutantes, rodar suite e encaminhar ao opus | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:90

**Obra DIA-FILA-ABANDONO-COMPETENCIA — volta 1**

Cura e três testes RED construídos. Sintaxe conferida nos dois arquivos. Certificação funcional pendente. [nao verificado]

## 1. Decisões implementadas

| Decisão | Implementação | Referência |
|---|---|---|
| D1 | Consulta a competência de cada dia e ignora os entregues antes de chamar a porta de ausência. | `app/ponto/management/commands/marcar_abandono_provisorio.py:90` |
| D2 | Removidos `alcancado_antes`, `limite_civil`, `instante_e`, imports e elemento excedente da tupla. | `app/ponto/management/commands/marcar_abandono_provisorio.py:8`, `:68` |
| D3 | Travas de todas as empresas candidatas em ordem crescente, dentro da transação. Dry-run com rollback. | `app/ponto/management/commands/marcar_abandono_provisorio.py:73`, `:122` |
| D4 | Contador atualizado para `Dias em competencia entregue ignorados: N`. | `app/ponto/management/commands/marcar_abandono_provisorio.py:116` |
| D5 | Dicionário local por `(empresa_id, mes, ano)`, consultado sob a trava. | `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `:91` |
| D6 | Expectativas recalculadas pela competência do fato. | `app/ponto/tests/test_abandono_nucleo.py:124`, `:155` |

## 2. RED-CERTO

Testes escritos antes da cura. Os motivos abaixo foram deduzidos pela leitura da BASE. A execução dos REDs permanece [nao verificado]. [nao verificado]

| Teste novo | Motivo esperado do vermelho na BASE | [nao verificado]
|---|---|
| `test_RED_abandono_antigo_em_competencia_entregue_nao_cria` (`app/ponto/tests/test_abandono_nucleo.py:161`) | Entrada em 15/10, candidatos 16, 17 e 18/10. Os três dias escapavam da guarda antiga. A asserção de inexistência de ausências falharia. |
| `test_RED_abandono_antigo_em_competencia_entregue_nao_reabre` (`app/ponto/tests/test_abandono_nucleo.py:173`) | A falta rejeitada de 16/10 chegaria à porta, que a reabriria e gravaria trilha. O teste também exige preservação dos registros existentes e ausência de chamadas à porta. |
| `test_RED_abandono_atravessa_competencias_e_trava_empresas_em_ordem` (`app/ponto/tests/test_abandono_nucleo.py:204`) | A BASE incluiria indevidamente 20/10 na empresa com competência 10 entregue. A outra empresa deve receber os quatro dias. |

A reabertura e sua trilha têm fundamento em `app/ponto/services/ausencia.py:576`, `:1549` e `:1182`.

## 3. Recálculo manual de D6

O corte cadastrado é dia 21 (`app/ponto/tests/test_abandono_nucleo.py:21`). A competência 10 termina em 20/10 e a competência 11 começa em 21/10 (`app/ponto/janelas.py:36`).

| Competências entregues | Execução | Dias candidatos | Ausências esperadas | Ignorados |
|---|---|---|---|---:|
| 10 | 23/10 | 20, 21, 22 | 21, 22 | 1 |
| 10 | 24/10 | 20, 21, 22, 23 | 21, 22, 23 | 1 |
| 10 e 11 | 23/10 | 20, 21, 22 | Nenhuma | 3 |
| 10 e 11 | 24/10 | 20, 21, 22, 23 | Nenhuma | 4 |

- `test_RED_R5_competencia_10_entregue` conserva as datas e o número de ignorados calculados. O vermelho esperado na BASE decorre do rótulo antigo do contador. `app/ponto/tests/test_abandono_nucleo.py:117`.
- `test_RED_R5_competencias_10_e_11_entregues_sob_trava` passa a exigir zero ausências em 24/10, quatro ignorados e uma consulta por competência. O vermelho esperado na BASE é a criação dos dias 21, 22 e 23. `app/ponto/tests/test_abandono_nucleo.py:130`.

**Controle:** sem entrega, o caso diurno continua exigindo as faltas de 20, 21 e 22/10. Expectativa verde antes e depois pela leitura da regra. Execução [nao verificado]. `app/ponto/tests/test_abandono_nucleo.py:232`.

## 4. Mutantes para certificação

**D1 — apagar a guarda de entrega** (`app/ponto/management/commands/marcar_abandono_provisorio.py:94`).

Antes:

```python
if entregues[chave]:
```

Depois:

```python
if False:
```

Morte esperada pelos três REDs novos, nas asserções de criação indevida, reabertura e datas permitidas. `app/ponto/tests/test_abandono_nucleo.py:169`, `:197`, `:223`.

**D3 — substituir a aquisição antecipada por aquisição individual** (`app/ponto/management/commands/marcar_abandono_provisorio.py:73`).

Antes:

```python
for empresa_id in sorted({colab.empresa_id for colab, _, _ in abandonos}):
    travar_entrega(empresa_id)

entregues = {}
for colab, data_e, dias_ausente in abandonos:
```

Depois:

```python
entregues = {}
for colab, data_e, dias_ausente in abandonos:
    travar_entrega(colab.empresa_id)
```

Morte esperada pelo teste de duas empresas, que exige a aquisição em ordem crescente e anterior à trava de colaborador. `app/ponto/tests/test_abandono_nucleo.py:225`.

**D5 — apagar a reutilização da consulta** (`app/ponto/management/commands/marcar_abandono_provisorio.py:92`).

Antes:

```python
if chave not in entregues:
```

Depois:

```python
if True:
```

Morte esperada pela exigência de exatamente duas consultas para três dias em duas competências. `app/ponto/tests/test_abandono_nucleo.py:156`.

Execução dos mutantes: [nao verificado].

## 5. LEI-AKITA

LEI-AKITA: origem=app/ponto/management/commands/marcar_abandono_provisorio.py::Command.handle, testemunha=app/folha/export.py::competencia_entregue, RED=app/ponto/tests/test_abandono_nucleo.py, quem-mais-le=app/ponto/tests/test_lost_update_ausencia_c5.py:392/402 e app/ponto/tests/test_lost_update_ausencia_c7.py:91, juizes novos=0, padrao=Single Source of Truth

## 6. Conferência e pendências

- `py_compile` com retorno 0 nos dois arquivos, executado via `runpy` com a gravação de bytecode suprimida para respeitar a proibição de `.pyc`.
- `git diff --check` sem erros.
- Diff restrito aos dois arquivos autorizados.
- Suite, RED executado na BASE, morte dos mutantes, resultado funcional na sombra e certificação do opus: [nao verificado]. [nao verificado]

A entrega segue para certificação pelo Code e pelo opus verificador.

## 20/12 04:56 · sessao 6283535f1ecf · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: medir custo do historico e reforcar selos | onde: app/colaboradores/services/drawer.py:74

O controle passou 198 testes, os três mutantes morreram e a volta informa 20.950 testes sem vermelhos, com Ruff zero. `x_4_placar.txt:1–5`, `x_5_volta.txt:1`. [nao verificado]

## 1. Dias da grade

Exemplo construído com hoje em 10/12/2026 e corte da empresa no dia 21. A janela das duas competências vai de 21/10 a 20/12. `app/ponto/janelas.py:22–45`, `app/colaboradores/services/drawer.py:67–69`.

Considerando vínculos posicionáveis e sem conflito de geradora:

| Cadastro | Base de x_1 | Entrega |
|---|---|---|
| Único, iniciado em 01/11 | 01/11–20/12 | 01/11–20/12 |
| Troca em 05/12 | 05/12–20/12 | 01/11–20/12 |
| Encerrado, vigente de 01/11 a 04/12 | 21/10–20/12 | 01/11–20/12 |
| Exclusivamente futuro, iniciado em 15/12 | 10/12–20/12 | 10/12–20/12 |
| Exclusivamente futuro, iniciado em 21/12 | Sem grade | Sem grade |
| Nenhum dia com dono | Sem grade | Sem grade |

Fontes do comparativo — `app/colaboradores/services/drawer.py:99–134` na base de `x_1_diff.patch`, `app/ponto/services/espelho.py:46–56`, `app/colaboradores/services/drawer.py:130–143`.

A grade inclui todos os dias entre suas extremidades, inclusive lacunas entre vínculos e dias posteriores ao encerramento. Quando todos os donos da janela têm escala personalizada sem blocos, aparece o aviso e `cal` fica vazio. `app/colaboradores/services/calendario.py:719–725`, `:840–885`, `app/colaboradores/services/drawer.py:130–136`.

## 2. Posto de cada batida

| Situação | Posto exibido |
|---|---|
| Batida reclamada por turno | Dono do dia do turno |
| Batida sem turno reclamante | Dono do dia publicado pelo juiz, que nesse caso usa o dia civil | [nao verificado]
| Retratada | Dono do dia publicado após reapresentação pelo juiz | [nao verificado]
| Saída às 07h após entrada às 19h do dia anterior, atravessando troca de vínculo | Posto antigo |
| Ordem de substituição | Posto da ordem, inclusive se faltar dia ou dono |
| Dia sem dono ou PK ausente do mapa, sem ordem | `-` |

`app/ponto/turnos.py:3027–3033`, `:3105–3137`, `app/colaboradores/services/drawer.py:84–91`.

Na base de x_1, todas as marcas sem ordem recebiam o posto do cabeçalho. A entrega separa o posto atual do posto histórico. `app/colaboradores/services/drawer.py:59–65` na base de `x_1_diff.patch`, `app/colaboradores/services/drawer.py:28–38`, `:84–91`.

Os testes verificam inclusive a diferença entre presença de **12h para saída viva** e **0h para saída retratada**, ambas exibindo o posto antigo. `app/colaboradores/tests/test_drawer_caracterizacao.py:172–213`.

## 3. Consultas

Contagem estática das cargas relevantes:

| Operação | Consultas |
|---|---:|
| Vínculo ativo do cabeçalho | 1 |
| Lista de batidas | 1 |
| Carga conjunta dos donos dos dias | 2–3 |
| Cada dia adicional consultado no mapa de vínculos | 0 |
| Cada acesso a `vinculo.tipo_escala` ou `vinculo.posto` | 0 |
| Cada batida exibida | 0 adicionais |

`app/colaboradores/services/drawer.py:28–42`, `:78–91`, `:130`, `app/escala/alimentacao.py:75–80`, `:150–162`, `:362–370`.

`select_related('tipo_escala', 'posto__municipio')` carrega o posto em ambas as consultas de vínculos, inclusive a complementar das geradoras. A ordem de substituição também chega carregada. `app/escala/alimentacao.py:154–160`, `app/colaboradores/services/drawer.py:42`.

A presença de sete dias consulta o histórico apurável uma vez, acrescentando 2–3 consultas de células e vínculos quando existe contexto histórico pertinente. `app/ponto/turnos.py:1875–1879`, `:3158–3224`.

**FILA 1 — Constância da rota inteira.** O calendário tem pelo menos uma consulta de flips por dia com batidas. Contraexemplo: uma grade posicionável com marcas em dois dias paga duas consultas de flips, contra uma em uma grade com marcas em apenas um dia. Esse caminho fica excluído do teste de lote. `app/colaboradores/services/calendario.py:724–734`, `app/ponto/services/flip_batida.py:83–88`, `app/colaboradores/tests/test_drawer_caracterizacao.py:367–405`.

Total SQL efetivamente executado pela rota e diferenças absolutas entre versões não constam do placar. [nao verificado]

## 4. Testes existentes alterados [nao verificado]

- **Ramo invertido retirado.** A base simulava um `piso_visual` posterior ao fim da competência. O piso real é limitado a hoje, que pertence à competência atual. Sua remoção elimina uma caracterização artificial do drawer. `app/colaboradores/tests/test_drawer_caracterizacao.py:97–104` na base de `x_1_diff.patch`, `app/ponto/services/espelho.py:46–56`, `app/ponto/janelas.py:72–75`.
- **Geradora.** O teste agora prova três resultados para o posto no dia da fronteira, ativo, geradora válida e ausência de dono quando a geradora perde vigência. O calendário permanece disponível pelos dias anteriores posicionáveis. `app/colaboradores/tests/test_drawer_caracterizacao.py:281–326`.
- **Lote.** Na volta 2, a comparação passa de duas vigências com duas marcas para duas vigências com duas e seis marcas. Exige igualdade das contagens, uma chamada ao juiz cru e o conjunto completo dos pares da janela. `app/colaboradores/tests/test_drawer_caracterizacao.py:362–412`.

**FILA 2 — Cobertura da seleção dos donos para o aviso.** As três situações do teste da geradora agora esperam calendário disponível. Contraexemplo para reforçar o selo: dois vínculos candidatos sobrepostos durante toda a janela, um personalizado sem blocos que vence em todos os dias e outro posicionável que jamais vence. O resultado correto é aviso ligado e calendário ausente. O teste alterado perdeu a capacidade de distinguir esse caso pela asserção do calendário, embora continue verificando a geradora pelo posto da batida. `app/colaboradores/tests/test_drawer_caracterizacao.py:298–326`, `app/colaboradores/services/drawer.py:130–134`.

O teste de lote também usa um único vínculo. Uma regressão que acrescentasse uma consulta por vínculo distinto poderia sobreviver à comparação. A implementação atual evita essa regressão pela carga conjunta. `app/colaboradores/tests/test_drawer_caracterizacao.py:369–381`, `app/escala/alimentacao.py:150–162`.

## 5. Mordida do RED e dos mutantes

| Execução | Resultado e motivo compatível com o código |
|---|---|
| M1 | 2 falhas. Perde o início histórico na troca e no teste da geradora. `test_drawer_caracterizacao.py:145`, `:317` | [nao verificado]
| M2 | 6 falhas. Troca postos históricos pelo atual, inclusive madrugada, retratada, saída sem turno e dia sem dono. `test_drawer_caracterizacao.py:165`, `:187`, `:210`, `:231`, `:249`, `:319` |
| M3 | 11 falhas. Três comportamentais, relativas à madrugada viva, madrugada retratada e PK ausente do mapa, mais oito selos. `test_drawer_caracterizacao.py:187`, `:210`, `:239` |
| RED | 12 falhas. Oito selos e quatro testes comportamentais relativos à retratada noturna, saída sem turno, lote e marca exterior à competência. `test_drawer_caracterizacao.py:192`, `:215`, `:350–360`, `:404` | [nao verificado]

Placar em `x_4_placar.txt:2–5`. Os sites dos testes da tabela pertencem a `app/colaboradores/tests/test_drawer_caracterizacao.py`.

Os oito selos de M3 e do RED são coerentes com a reintrodução da derivação civil. As catracas verificam ocorrências e números do censo, e os testes sintéticos utilizam a fonte real como base. `app/core/tests/test_medida_turno_do_par.py:480–516`, `:518–550`, `app/ponto/tests/test_contract_no_batida_date.py:431–437`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153–164`.

A correspondência entre os nomes das falhas e os defeitos está confirmada por leitura. A asserção exata que disparou em cada execução é [nao verificado], pois x_4 não contém tracebacks.

## 6. Janela e custo do juiz das marcações cruas

O drawer entrega **03/01/0001 a 30/12/9999**. O pad do juiz amplia a seleção para os limites representáveis de `date`. `app/colaboradores/services/drawer.py:74`, `app/ponto/turnos.py:1848–1861`.

O juiz:

1. Carrega todas as batidas cruas do colaborador.
2. Carrega novamente todo o histórico apurável.
3. Carrega células, vínculos e DNA entre os limites efetivos das marcas históricas.
4. Havendo retratadas, refaz o julgamento sobre cópias reapresentadas.
5. Publica o mapa histórico, do qual o drawer retém as oito PKs exibidas.

`app/ponto/turnos.py:3117–3137`, `:3158–3231`, `app/colaboradores/services/drawer.py:73–75`.

A carga adicional direta custa normalmente 4–5 consultas com histórico vivo e 6–8 quando também há retratadas. O volume de linhas e o processamento crescem com o histórico. `app/ponto/turnos.py:3122–3130`, `:3158–3224`, `app/escala/alimentacao.py:75–80`, `:150–162`.

**FILA 3 — Custo histórico desproporcional à lista.** Contraexemplo analítico: um colaborador com cinco anos de registros, aproximadamente 7.300 marcas em minutos distintos e 1.825 atas completas, pode provocar cerca de 13,3 milhões de iterações do laço de minutos por julgamento, além das ordenações. Uma única retratada permite outro julgamento histórico. Mesmo quando nenhuma marca está listada, a chamada acontece. `app/ponto/turnos.py:1746–1760`, `:3124–3131`, `app/colaboradores/services/drawer.py:73–75`.

Com calendário e retratadas, há ainda uma segunda chamada ao juiz cru pela própria montagem do calendário, caminho preexistente. `app/colaboradores/services/calendario.py:364`, `app/ponto/services/marcacao_exibida.py:13–20`.

Tempo real, memória e impacto em produção [nao verificado].

## 7. Batidas fora das competências e PKs ausentes

Os dias publicados das marcas exteriores entram na consulta de donos, enquanto o aviso e a abertura do calendário usam exclusivamente `vinculos_grade`. O teste correspondente cria uma marca em `fim + 1`, exige seu posto e conserva calendário ausente e aviso desligado. `app/colaboradores/services/drawer.py:76–81`, `:130–143`, `app/colaboradores/tests/test_drawer_caracterizacao.py:337–360`.

Com histórico coerente e datas usuais, nenhuma marca listada perde o dia apenas por estar fora da competência, retratada, sem turno ou sem vínculo. O juiz parte do mapa civil de todas as PKs e sobrepõe os dias dos turnos reclamantes. `app/ponto/turnos.py:3105–3137`, `:3187–3190`.

Uma PK que efetivamente não seja publicada recebe `-`, salvo ordem de substituição. Há teste explícito simulando o mapa vazio. `app/colaboradores/services/drawer.py:86–91`, `app/colaboradores/tests/test_drawer_caracterizacao.py:235–239`.

Quais PKs reais faltam no mapa em produção [nao verificado].

## 8. Classes históricas de reprovação

- **Derivação paralela:** eliminada na fatia. O dia é recebido do juiz das marcas cruas e o dono é recebido de `vinculos_dos_dias`. `app/colaboradores/services/drawer.py:74–87`.
- **Dia civil no lugar do turno:** M3 morre e os testes da madrugada verificam o posto anterior. `x_4_placar.txt:5`, `app/colaboradores/tests/test_drawer_caracterizacao.py:172–213`.
- **Selo sem mordida:** os três mutantes têm falhas comportamentais correspondentes. As lacunas de cobertura restantes estão na FILA 1 e na FILA 2. `x_4_placar.txt:2–5`.
- **Órfão:** a saída de intervalo sem turno reclamante possui teste que verifica o dia publicado e a ausência de PK. A função também tem caminho efetivo da view até o template. `app/colaboradores/tests/test_drawer_caracterizacao.py:215–239`, `app/colaboradores/views.py:3106–3114`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:47–53`.

**Veredito:** nenhum bloqueante funcional demonstrado na fatia. Três achados de fila, referentes a custo e cobertura. A identidade Git da cópia, medições de produção e tracebacks das execuções permanecem [nao verificado].

## 20/12 04:54 · sessao 688f6066ffee · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code executar o caso corrigido, RED-CERTO e mutantes | onde: app/chamados/juizes.py:1664

## D1 — Causa do vermelho

O degrau identificado pela leitura do código é o da célula que absolve. Os valores deduzidos são `cel.veredito='concorde'` e `marcos_pendentes(cel)=[]`, levando ao `return False`. A confirmação desses valores durante a execução permanece [nao verificado]. `app/chamados/juizes.py:1649-1665`.

O caminho que produz esse estado é:

1. A fixture congelava o relógio às 09h locais. O turno das 19h às 07h, com somente a entrada registrada, permanece vivo até as 11h. `app/ponto/tests/test_guarda_f6_dia_julgado.py:96-105`, `app/ponto/turnos.py:1976-1998`.
2. O nascimento do chamado dispara o julgamento da célula. O cartório recebe `turno_encerrado=False`, o que impede a acusação de furo parcial. `app/chamados/signals.py:233-241`, `app/ponto/services/cartorio.py:1731-1738`, `app/ponto/supra_juiz.py:489-501`.
3. Sem protesto nem fio vivo, o veredito derivado é `concorde`. A fábrica de produção abstém-se de emitir a pergunta. `app/escala/models.py:1782-1786`, `app/chamados/services/fabrica_da_celula.py:120-121`.
4. A fixture chamava diretamente `gerar_perguntas_disputa`, que encaminha a pergunta datada à porta de nascimento. Essa porta vincula a célula já julgada, que o C6 lê ao decidir a vitalidade. `app/chamados/services/disputa_emissao.py:469-479`, `app/chamados/models.py:3552-3555,3674-3685`.

## D2 — Cura

Somente o caso da virada passou a usar 12h locais, depois da expiração do turno. Acrescentei a asserção de encerramento pelo juiz existente. O helper recupera a pergunta emitida pelo julgamento e sua disputa real, evitando criar uma segunda disputa. `app/ponto/tests/test_guarda_f6_dia_julgado.py:80-83,243-253`.

## D3 — Asserções

| Asserção | Antes | Depois |
|---|---:|---:|
| Turno encerrado | — | 250 |
| Pergunta datada, destino correto e viva | 83–86 | 88–91 |
| Chamado vivo | 87 | 92 |
| Testemunha `bloqueada_competencia` | 251 | 261 |
| F6 com `data_turno=DIA`, nos dois caminhos | 253, 258 | 263, 268 |
| Zero materializadas | 256 | 266 |
| Sem carimbo de materialização | 260 | 270 |
| Somente a entrada gravada | 261 | 271 |

Todas as linhas da tabela pertencem a `app/ponto/tests/test_guarda_f6_dia_julgado.py`.

Os casos do Resolver conservam o caminho anterior, pelo valor padrão de `pergunta_do_cartorio=False`. Juízes novos = 0. `app/ponto/tests/test_guarda_f6_dia_julgado.py:73-93,328-334`.

## D4 — Produção

O caminho da fábrica contém a guarda esperada contra a emissão sob célula que absolve. O achado deste recorte está na preparação temporal da fixture. Defeito correspondente observado em produção [nao verificado]. `app/chamados/services/fabrica_da_celula.py:120-121`.

## RED-CERTO e mutantes

- **M1 — Restaurar o relógio anterior.** Deve falhar na asserção de turno encerrado. `app/ponto/tests/test_guarda_f6_dia_julgado.py:250`.
- **M2 — Retirar da F6 a proteção do dia julgado.** Substituir `dias = (data_turno, _dloc)` por `dias = (_dloc,)`. Deve falhar na asserção `bloqueada_competencia`, pois dezembro está aberto e novembro deixa de participar da consulta. `app/ponto/janelas.py:108`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:261`.

Morte efetiva dos mutantes e chegada às asserções finais [nao verificado].

## Prova

Sintaxe conferida com o módulo `py_compile`, executado via `runpy` com a gravação de bytecode interceptada para respeitar o wrapper. Retorno 0. `git diff --check` também retornou 0.

Único arquivo alterado — [test_guarda_f6_dia_julgado.py](app/ponto/tests/test_guarda_f6_dia_julgado.py).

Execução com banco, RED-CERTO, suite e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 20/12 04:52 · sessao 9e8333b7bbbc · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | bloqueia 2 | proximo: Code executar REDs, mutantes e selos, conferir alcance do cron e dublês pendentes | onde: app/ponto/management/commands/gerar_celulas.py:290; app/ponto/tests/test_cadastro_futuro_c5b.py:253

# O50-CELULA-APOS-DESLIGAMENTO — volta 12

Base `4b072719b7b7a85b3f54869914fbdc26716c691e`, conferida por `git rev-parse HEAD`.

Cura escrita nos quatro arquivos autorizados. `py_compile` retornou 0 para os quatro arquivos e `git diff --check` retornou 0. Os sete patches de mutantes passaram em `git apply --check --recount --unidiff-zero`. Execução dos REDs, mutantes e suíte [nao verificado], conforme o rito solicitado. [nao verificado]

## D1 — Regeneração em ato que já travou o colaborador

O regenerador passa uma lista de dias adiados à decisão de nascimento. A decisão consulta `entrega_travada_antes`, cuja testemunha é o registro de travas da transação. Quando a empresa não precedeu o colaborador, o dia admissível entra nessa lista e o laço segue.

O adiamento acontece após as guardas de batida própria, horizonte, competência entregue e célula existente. Cada dia adiado acrescenta a `barrados` o texto:

> Dia 12/03/2026 após desligamento: a célula nasce na próxima geração, pela batida própria

O gerador continua exigindo a trava da entrega na ordem correta. Uma empresa registrada tardiamente também provoca o adiamento no regenerador. `app/ponto/portas/celula.py:150`, `:170`, `:337`, `:393`, `:602`, `:1658` e `app/folha/export.py:630`.

A transmissão do texto utiliza os leitores existentes:

- Aceite de folga — `app/ponto/services/declarar_dia.py:192`, `:195` e `app/chamados/services/validacao.py:642`.
- Plano de Folgas — `app/escala/views_plano_folgas.py:176`, `:250`.
- Calendário em lote — `app/escala/views.py:655`, `:659`.
- Template — `app/escala/services/cadastro_tipo.py:326` e `app/escala/views_wizard.py:119`.

**LEI-AKITA.** Origem em `regenerar_celulas_vinculo`, testemunha em `entrega_travada_antes`, RED em `app/ponto/tests/test_o50_celula_apos_desligamento.py:984`. Juízes novos = 0. Single Writer Principle. `app/ponto/portas/celula.py:237` e `:398`.

## D2 — Alcance da geração posterior

O cron das 05:50 chama `gerar_celulas` sem intervalo explícito. A janela padrão é a união das competências correntes das empresas ativas. `app/config/crons.py:467` e `app/ponto/management/commands/gerar_celulas.py:290`, `:349`.

O caminho de nascimento está completo dentro dessa janela:

1. `candidatos_pos_desligamento` inclui desligados com batida candidata, inclusive sem vínculo. `app/ponto/portas/celula.py:209`.
2. `batidas_apuraveis` exclui retratadas e conserva pendentes. `app/ponto/turnos.py:2992`.
3. O comando reúne os candidatos e toma Empresa antes de Colaborador. `app/ponto/management/commands/gerar_celulas.py:359`, `:369`.
4. O gerador mapeia o dia pelo T1 e cria a célula ausente sem geradora, sem marcos e com `trabalha=False`. `app/ponto/portas/celula.py:219`, `:1605`, `:1650` e `app/ponto/turnos.py:3057`.

### Achado 1 — Dia admissível fora da janela padrão

Com todas as empresas ativas no corte 21, uma execução em 13/03/2026 abrange 21/02/2026 a 20/03/2026. Uma batida própria admissível de 20/02/2026 fica fora da geração padrão desde 21/02/2026.

O template pode alcançar esse dia pela competência anterior e adiá-lo. O cron seguinte pode igualmente perder um dia que estava na janela quando o ato ocorreu, caso a janela avance antes da próxima execução.

Essa limitação decorre da janela introduzida em 23/09, conforme o comentário da implementação. `app/ponto/janelas.py:22`, `:36`, `app/ponto/management/commands/gerar_celulas.py:290` e `app/escala/services/cadastro_tipo.py:342`.

O gerador existente aceita intervalo explícito em `--ini` e `--fim`. `app/ponto/management/commands/gerar_celulas.py:332`, `:345`.

Dias efetivamente afetados em produção [nao verificado].

## D3 — Lavra da cobrança

**A lavra é preservada.** A marcação de cobrança órfã e o despacho ao cartório continuam acontecendo no ato da regeneração. `app/ponto/portas/celula.py:495`, `:501`, `:676`.

O cartório distingue as situações:

| Situação | Comportamento |
|---|---|
| Empresa travada antes do dono | Lavra no ato. `app/ponto/services/cartorio.py:1055`, `:1084`. |
| Dono travado sem Empresa, com ata cuja reescrita exige entrega | Registra a lavra para depois do commit. `app/ponto/services/cartorio.py:2435`, `:2444`, `:2454`. |
| Dono travado sem Empresa, lavra ordinária | Pode prosseguir no ato. Se encontrar necessidade de entrega, o savepoint é revertido e a unidade retorna após o commit. `app/ponto/services/cartorio.py:1081`, `:2514`. |

O callback chama novamente `julgar_celula` fora do atomic original. A nova lavra pode então adquirir Empresa antes de Colaborador. `app/ponto/services/cartorio.py:2437`, `:1055`, `:1092`.

O RED de D3 usa uma cobrança viva em dia de reescrita anterior ao desligamento, abrangendo também uma batida posterior. Verifica a ata gravada no ato com a ordem completa e, na ordem inversa, a ata antiga antes do commit, o callback registrado pelo cartório e a ata atualizada após o commit real. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1087`, `:1129`, `:1138`, `:1143`.

Resultado executado e comportamento perante falha do callback [nao verificado].

## D4 — Dois selos

### `test_cadastro_futuro_c5.py`

Antes, `PORTA_NOMES` continha sete funções. Depois, contém as mesmas sete e:

- `_travar_donos_da_celula`
- `_dia_apos_desligamento`
- `_pode_nascer_celula`
- `_dias_com_batida_pos_desligamento`
- `_batidas_no_envelope`

Acrescentado o dublê de `batida_agendada_cobre_celula` para a limpeza do julgamento futuro. Os dublês de aquisição e releitura do dono já vêm do apoio compartilhado. As asserções do selo foram conservadas. `app/ponto/tests/test_cadastro_futuro_c5.py:71`, `:103`, `:111` e `app/ponto/tests/test_cadastro_futuro_sem_banco.py:397`.

### `test_gerador_folgas.py`

| Asserção | Antes, na base | Depois |
|---|---|---|
| Primeira leitura de `EscalaColaborador` | Primeiro SELECT, contendo `FOR UPDATE`. | Primeira consulta que menciona o vínculo, exigindo raiz em `EscalaColaborador` e `FOR UPDATE`. |
| Consultas anteriores | Nenhuma. | Travas de Empresa e Colaborador, incluindo a releitura do dono sob trava feita pela autoridade existente. |
| Ordem da foto mensal | Implícita. | Empresa → Colaborador → vínculo. |
| Ordem da foto futura | Implícita. | Colaborador → vínculo. |

`app/escala/tests/test_gerador_folgas.py:65`, `:93`, `:94`.

O selo conserva as asserções de autocommit, número de folgas, datas, proveniência e savepoint da seleção de células futuras. `app/escala/tests/test_gerador_folgas.py:42`, `:96`, `:124`.

A releitura permitida corresponde à consulta real de `donos_relidos_sob_a_trava`. `app/chamados/services/trava_do_colaborador.py:135`, `:138`.

## D5 — Censo de extrações AST

### Achado 2 — Dublês e carregadores pendentes fora dos quatro arquivos

| Arquivo | Dependência faltante por inspeção |
|---|---|
| `app/ponto/tests/test_cadastro_futuro_c5b.py:253` | A extração nominal de `gerar_celulas_periodo` precisa incluir `_travar_donos_da_celula`, `_pode_nascer_celula`, `_dia_apos_desligamento`, `_dias_com_batida_pos_desligamento` e fornecer o candidato pós-desligamento. |
| `app/ponto/tests/test_cadastro_futuro_c3.py:295` | A extração transitiva alcança o candidato real. Para os cenários de colaboradores ativos, falta fornecer o candidato vazio já existente no apoio. Se executar o candidato real, faltam `timezone`, `batidas_apuraveis`, `janela_com_pad` e a alimentação de `esta_desligado(filtro=True)`. |
| `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:51`, `:78` | O dublê de `folha.export` substitui o do apoio. Faltam `travar_entrega` e `entregas_travadas`, chamados pela edição de célula. |

O apoio transitivo está em `app/chamados/tests/e4_apoio.py:23` e os dublês compartilhados em `app/ponto/tests/test_cadastro_futuro_sem_banco.py:397`, `:403`, `:423`.

Também foram examinadas as extrações de `cadastro_futuro_c3_folgas`, `cadastro_futuro_c5d`, `cadastro_futuro_c5e`, `resolver_passa_na_frente` e `razao_sobra_c15n_sem_banco`. A compatibilidade em execução permanece [nao verificado]. `app/ponto/tests/test_cadastro_futuro_c3_folgas.py:35`, `app/ponto/tests/test_cadastro_futuro_c5d.py:63`, `app/ponto/tests/test_cadastro_futuro_c5e.py:174`, `app/ponto/tests/test_resolver_passa_na_frente.py:185`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:279`.

## RED-CERTO

Os três testes foram escritos antes da alteração produtiva. Posteriormente foram reforçadas as precondições e os controles de ordem. A causa esperada de cada RED foi examinada por leitura. Execução na base [nao verificado]. [nao verificado]

| Teste novo | Motivo esperado do RED na base | [nao verificado]
|---|---|
| `test_RED_aceite_de_folga_adia_nascimento_para_o_gerador`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:984` | O aceite chegou ao regenerador com o dono travado e sem Empresa. A exigência de entrega lançava `EntregaNaoTravada`, fazendo a declaração retornar recusada. O teste exige aceite, fotografia da folga, carimbos, aviso, ausência da célula nesse ato e nascimento posterior pelo cron padrão. |
| `test_RED_template_regenera_primeiro_dono_e_adia_o_segundo`, mesmo arquivo `:1050` | A primeira empresa podia completar sua regeneração. Ao alcançar a segunda empresa, a guarda de entrega interrompia a propagação antes de atribuir `tipo._barrados`. O teste exige regeneração efetiva do primeiro dono e aviso do segundo. | [nao verificado]
| `test_RED_cobranca_lavrada_no_ato_ou_apos_commit_conforme_travas`, mesmo arquivo `:1087` | No subcaso sem Empresa, o nascimento posterior interrompia a regeneração antes do despacho da cobrança. O subcaso com Empresa também serve de controle da lavra que já funcionava. Isoladamente, o mecanismo de adiamento do cartório já existe na base. |

## Mutantes para o Code

Aplicar cada bloco isoladamente sobre a cura, a partir da raiz da cópia, usando `git apply --recount --unidiff-zero`. A aplicabilidade dos sete diffs foi conferida com `--check`. A morte efetiva dos mutantes [nao verificado].

### M1 — Restaurar a exigência incondicional no regenerador

Mordida esperada pelos três REDs, nos casos de ordem inversa. `app/ponto/portas/celula.py:399`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -399,2 +399 @@
-                        ec.colaborador, d, hoje=_hoje, dias_pos=dias_pos, exportadas=exp_pos,
-                        adiados_por_trava=adiados_por_trava)):
+                        ec.colaborador, d, hoje=_hoje, dias_pos=dias_pos, exportadas=exp_pos)):
```

### M2 — Aceitar presença de Empresa registrada depois do dono

Mordida esperada pelo controle de registro tardio em `test_RED_aceite_de_folga_adia_nascimento_para_o_gerador`. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1039`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -165 +165 @@
-    from folha.export import entrega_travada_antes, exigir_entrega_travada
+    from folha.export import entregas_travadas, exigir_entrega_travada
@@ -171 +171 @@
-        if not entrega_travada_antes(colaborador.empresa_id, antes_de=antes_de):
+        if colaborador.empresa_id not in entregas_travadas():
```

### M3 — Suprimir o aviso em `barrados`

Mordida esperada pelos REDs de aceite de folga e template. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1022`, `:1073`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -602 +602 @@
-        for dia in adiados_por_trava:
+        for dia in ():
```

### M4 — Suprimir a exigência de entrega no gerador

Mordida esperada pelo `assertRaises(EntregaNaoTravada)` do RED de aceite, quando o gerador é chamado na ordem inversa. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1036`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -175 +175 @@
-        exigir_entrega_travada([colaborador.empresa_id], 'nascimento pós-desligamento', antes_de=antes_de)
+        pass
```

### M5 — Perder a lavra quando existe nascimento adiado

Mordida esperada pelo subcaso sem Empresa do RED D3. O despacho e o callback do cartório desaparecem. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1087`, `:1138`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -501 +501 @@
-        if folgas:
+        if folgas and not adiados_por_trava:
```

### M6 — Limitar o nascimento posterior ao dia corrente

Mordida esperada pelo RED de aceite. A geração padrão deixa de criar a célula de 12/03 na execução de 13/03. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1046`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1657 +1657 @@
-        for d in sorted(ausentes):
+        for d in sorted(d for d in ausentes if d == hoje):
```

### M7 — Adquirir Empresa depois de Colaborador

Mordida esperada pelo selo da foto mensal. A sequência SQL passa a contrariar a ordem exigida. `app/escala/tests/test_gerador_folgas.py:42`, `:93`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -186,0 +187,3 @@
+    faltam = sorted(set(ids) - travados)
+    if faltam:
+        PerguntaDisputa.trava_na_ordem(faltam)
@@ -190,3 +192,0 @@
-    faltam = sorted(set(ids) - travados)
-    if faltam:
-        PerguntaDisputa.trava_na_ordem(faltam)
```

## Módulos para o Code executar

**REDs e selos da volta**

- `ponto.tests.test_o50_celula_apos_desligamento`
- `ponto.tests.test_cadastro_futuro_c5`
- `escala.tests.test_gerador_folgas`

**Composição dos atos e cartório**

- `chamados.tests.test_o199_aceite_de_folga_decide_o_dia`
- `chamados.tests.test_porta_confere_trava_entrega`
- `ponto.tests.test_e4b_c5_sem_banco`
- `ponto.tests.test_ordem_regen_julga_antes_do_dinheiro`
- `escala.tests.test_atomicidade_plano_folgas`
- `colaboradores.tests.test_feriado_matriz_p1`

**Extrações AST e regressões da c11**

- `ponto.tests.test_cadastro_futuro_sem_banco`
- `ponto.tests.test_cadastro_futuro_c3`
- `ponto.tests.test_cadastro_futuro_c3_folgas`
- `ponto.tests.test_cadastro_futuro_c5b`
- `ponto.tests.test_cadastro_futuro_c5d`
- `ponto.tests.test_cadastro_futuro_c5e`
- `escala.tests.test_escala_nao_descreve_c5_sem_banco`
- `ponto.tests.test_razao_sobra_c15n_sem_banco`
- `ponto.tests.test_resolver_passa_na_frente`
- `escala.tests.test_o143_batida_sem_vinculo`

Suíte completa e verificação opus [nao verificado]. [nao verificado]

## Entrega e pendências

Quatro arquivos alterados, conforme `git status` e `git diff --stat`:

- [app/ponto/portas/celula.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-043716/app/ponto/portas/celula.py:150)
- [app/ponto/tests/test_o50_celula_apos_desligamento.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-043716/app/ponto/tests/test_o50_celula_apos_desligamento.py:984)
- [app/ponto/tests/test_cadastro_futuro_c5.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-043716/app/ponto/tests/test_cadastro_futuro_c5.py:71)
- [app/escala/tests/test_gerador_folgas.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-043716/app/escala/tests/test_gerador_folgas.py:65)

Sintaxe conferida e cache temporário de compilação removido. Os dois achados são o alcance temporal do cron em D2 e os selos externos ao recorte em D5. Certificação dos REDs, mutantes, efeitos no banco e suíte permanece [nao verificado]. [nao verificado]

## 20/12 04:48 · sessao f42b10790869 · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, mutantes e suite, seguido do opus final | onde: app/ponto/views.py:2620

## 1. Entrega

B1 e B2 corrigidos nos três arquivos autorizados. A sintaxe Python foi conferida com sucesso. A certificação comportamental continua [nao verificado].

### Decisões implementadas

- **D1 — B1.** O tipo da resposta depende dos alertas anteriores. O parâmetro `recusas` recebe o motivo original antes do acréscimo do texto do abono. (`app/ponto/views.py:2616`, `app/core/respostas.py:158`)
- **D2 — B2.** Aprovação, rejeição e cancelamento em lote tratam falhas de rede e de leitura do JSON pelo mesmo `toastLoteERecarregar`. O cancelamento conserva sua recarga imediata quando recebe JSON. (`app/templates/ponto/ausencias.html:292`, `:320`, `:332`, `:345`)
- **D3.** O RED médico exige uma linha real de recusa, com motivo idêntico nos cenários com e sem batida. (`app/ponto/tests/test_aviso_abono_portas_f2.py:138`)
- **D4.** Acrescentados dois REDs de navegador, exercitando as três ações em lote. (`app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:492`)

A mensagem apresentada ao DP é:

> O lote não terminou normalmente. Parte das alterações pode ter sido gravada. Confira a lista recarregada.

(`app/templates/ponto/ausencias.html:321`)

O servidor conserva o atomic por item e a propagação da exceção técnica. (`app/ponto/views.py:2385`, `:2396`)

## 2. Contrato de B1

| Alerta anterior | Aviso de abono | Tipo | Recusas |
|---|---|---|---|
| Ausente | Ausente | Sucesso | 0 |
| Ausente | Presente | Sucesso | 0 |
| Presente | Ausente | Aviso | 1, motivo original |
| Presente | Presente | Aviso | 1, motivo original |

Fonte das quatro combinações por inspeção: `app/ponto/views.py:2616-2624` e `app/core/respostas.py:158`.

LEI-AKITA: origem=app/ponto/views.py::lancar_ausencia, testemunha=app/core/recusa_critica.py::registrar, RED=app/ponto/tests/test_aviso_abono_portas_f2.py, quem-mais-le=app/core/respostas.py:158 e app/core/recusa_critica.py:108, juizes novos=0, padrao=juiz unico

## 3. REDs

| Teste | Motivo esperado do vermelho na base | [nao verificado]
|---|---|
| `test_RED_aviso_do_abono_coexiste_com_alerta_medico_preservando_recusa` | Com batida, a base retorna sucesso e suprime a recusa. O RED exige tipo aviso, ambos os textos na tela e a linha original no logger real. `app/ponto/tests/test_aviso_abono_portas_f2.py:138`, base `app/ponto/views.py:2621`. |
| `test_RED_lote_com_500_html_avisa_gravacao_parcial_e_recarrega` | `r.json()` rejeita a promessa ao receber HTML. Na base, a recarga e o toast ficam sem execução. `app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:541`. |
| `test_RED_lote_com_rede_recusada_avisa_gravacao_parcial_e_recarrega` | O Chromium rejeita o POST na interceptação existente. Na base, falta o tratamento da promessa rejeitada. `app/ponto/tests/test_aviso_abono_portas_f2.py:492`, `:546`, `app/core/tests/smoke_feriado_chromium.js:181`. |

O par médico usa o mesmo colaborador e o mesmo terceiro lançamento, com rollback entre os cenários. A linha esperada contém exatamente o mesmo motivo, usuário, porta e tipo. (`app/ponto/tests/test_aviso_abono_portas_f2.py:138-161`)

Os REDs de tela exigem um pedido, um toast imediato de erro, uma recarga real, o texto presente após a recarga e o consumo do estado do toast. (`app/ponto/tests/test_aviso_abono_portas_f2.py:495-508`)

As asserções do smoke de sucesso foram preservadas, assim como o RED de rollback parcial do servidor. (`app/ponto/tests/test_aviso_abono_portas_f2.py:475-487`, `:311-329`)

Execução dos REDs na base e na cura [nao verificado].

## 4. Mutantes

Os sete patches abaixo passaram individualmente por `git apply --check --recount --unidiff-zero`, na cópia corrigida. A mordida de cada execução permanece [nao verificado].

### M1 — Restaurar a supressão do tipo aviso

Mordida esperada pelo RED médico em `app/ponto/tests/test_aviso_abono_portas_f2.py:138`.

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2623 +2623 @@
-            return resposta_acao(request, tipo='aviso' if _avisos else 'sucesso', msg=_msg_aus,
+            return resposta_acao(request, tipo='aviso' if _avisos and not aviso_abono else 'sucesso', msg=_msg_aus,
```

### M2 — Contaminar o motivo da recusa com o aviso de abono

Mordida esperada pela comparação da linha do logger em `app/ponto/tests/test_aviso_abono_portas_f2.py:156`.

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2620 +2620 @@
-            _recusas = [{'motivo': _msg_aus}] if _avisos else []
+            _recusas = [{}] if _avisos else []
```

### M3 — Registrar recusa quando existe somente o aviso de abono

Mordida esperada pelo RED existente `test_RED_lancar_avisa_pendente_apuravel_e_preserva_criterios_do_juiz`, em `app/ponto/tests/test_aviso_abono_portas_f2.py:116`.

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2620 +2620 @@
-            _recusas = [{'motivo': _msg_aus}] if _avisos else []
+            _recusas = [{'motivo': _msg_aus}] if _avisos or aviso_abono else []
```

### M4 — Retirar tratamento da aprovação

Mordida esperada pelos dois REDs de tela, subcaso `aprovar`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:492`)

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -332 +332 @@
-    }).then(r => r.json()).then(toastLoteERecarregar, falhaLoteERecarregar);
+    }).then(r => r.json()).then(toastLoteERecarregar);
```

### M5 — Retirar tratamento da rejeição

Mordida esperada pelos mesmos REDs, subcaso `rejeitar`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:492`)

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -345 +345 @@
-    }).then(r => r.json()).then(toastLoteERecarregar, falhaLoteERecarregar);
+    }).then(r => r.json()).then(toastLoteERecarregar);
```

### M6 — Retirar tratamento do cancelamento

Mordida esperada pelos mesmos REDs, subcaso `cancelar`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:489`, `:492`)

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -292 +292 @@
-    }).then(function (r) { return r.json(); }).then(function () { location.reload(); }, falhaLoteERecarregar);
+    }).then(function (r) { return r.json(); }).then(function () { location.reload(); });
```

### M7 — Exibir o erro e omitir a recarga

Mordida esperada pelos dois REDs de tela, pela ausência do novo documento. (`app/ponto/tests/test_aviso_abono_portas_f2.py:502`, `:507-508`)

```diff
diff --git a/app/templates/ponto/ausencias.html b/app/templates/ponto/ausencias.html
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -321 +321 @@
-  toastLoteERecarregar({ok: false, msg: 'O lote não terminou normalmente. Parte das alterações pode ter sido gravada. Confira a lista recarregada.'});
+  hxToast('O lote não terminou normalmente. Parte das alterações pode ter sido gravada. Confira a lista recarregada.', true);
```

## 5. Módulos para certificação pelo Code

- `ponto.tests.test_aviso_abono_portas_f2` — REDs novos, controle de sucesso e rollback.
- `ponto.tests.test_resolver_passa_na_frente` — controle da composição do aviso.
- `ponto.tests.test_lancar_casca` — contrato de lançamento.
- `ponto.tests.test_editar_cancelar_ausencia` — contrato do cancelamento em lote.
- `core.tests.test_contrato_recusa_critica` — registro e contador de recusas.
- `core.tests.test_resposta_acao_contrato` — contrato do envelope.

## 6. Conferências realizadas e pendências

- `python3 -m py_compile` passou para `app/ponto/views.py` e `app/ponto/tests/test_aviso_abono_portas_f2.py`, com bytecode temporário removido fora da árvore da obra.
- `git diff --check` passou nos três arquivos alterados. [nao verificado]
- Sintaxe JavaScript por ferramenta dedicada [nao verificado]. Node indisponível nesta execução.
- Suite, Chromium, execução diferencial dos mutantes, comportamento efetivo em produção e opus final [nao verificado]. [nao verificado]
- FILA 1–4 do laudo continuam fora desta entrega, conforme escopo do brief.

**Cura e testes entregues para certificação pelo Code.** Nenhuma pergunta de lei necessária. [nao verificado]

## 20/12 04:40 · sessao d485efedb32d · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: Code executar os dois harnesses com Django disponível e certificar os mutantes | onde: app/ponto/precedencia.py:43

# COMPETENCIA-PAGA-UM-JUIZ — m3, construtor

Base conferida: `8cba3b146b30e861be6e2a9a371198e336fdfb76`. Diff restrito aos quatro arquivos autorizados, com 10 linhas acrescentadas e 5 removidas.

## D1–D5 — entrega

| Decisão | Construção |
|---|---|
| D1 | Dublês atualizados para as interfaces de `consumir_eventos_celula` e `competencias_a_lavrar` (app/chamados/reconciliador.py:1677,1716–1727; app/ponto/services/he_pendente_lavrado.py:339–346). |
| D2 | Todas as asserções preservadas, com identidade estrutural conferida por AST. |
| D3 | Limite zero nas fixtures de relógio, CSF e turno (app/chamados/tests/test_os6_relogio_memoria.py:729; app/ponto/tests/test_e4b_c5_sem_banco.py:86; app/ponto/tests/test_os6_turno_aberto_saida.py:162). |
| D4 | K10 injetado com a resposta de pagamento da fixture. K6 continua alimentando a guarda do TXT (app/chamados/tests/test_e4_backfill_porta_c3.py:198–207). |
| D5 | Contagem do selo preservada em 87 (app/chamados/tests/test_e4c_f5_duble_conforme.py:33,41–47). |

O backfill apresentou ainda uma deficiência de isolamento na execução individual. A transição real consulta `alcancado_pela_cascata` e o dublê deixava escapar o import de desligamento, que falhava por falta de `NAO_FECHADOS`. Foi acrescentado o dublê de ausência de cascata, seguindo o cenário da fixture (app/chamados/models.py:289; app/colaboradores/services/desligamento.py:18,123–128; app/chamados/tests/test_e4_backfill_porta_c3.py:555).

## Asserções — antes e depois

**Asserções tocadas: nenhuma.**

| Harness | Antes | Depois |
|---|---:|---:|
| app/chamados/tests/test_os6_relogio_memoria.py:709 | 69 | 69 |
| app/ponto/tests/test_e4b_c5_sem_banco.py:192 | 260 | 260 |
| app/ponto/tests/test_os6_turno_aberto_saida.py:102 | 69 | 69 |
| app/chamados/tests/test_e4_backfill_porta_c3.py:42 | 123 | 123 |

A contagem geral inclui chamadas `assert_*` de mocks. O critério específico do selo de backfill permanece **87 → 87** (app/chamados/tests/test_e4c_f5_duble_conforme.py:41–47).

## D6 — censo dos TestCase

Nenhuma fixture de empresa criada nos módulos censados demonstrou a conjunção das três condições.

O limite padrão é 15, porém a janela de HE nasce desligada e sem vigência. O espelho produz pontas somente quando a janela está ativa e vigente. Sem minutos de ponta, o serviço não chega à escrita da recusa (app/colaboradores/models.py:58–60,82–89,117–121; app/ponto/services/espelho.py:742–749,819; app/ponto/services/ponta_pequena.py:99–110).

| Módulo | Cadastro da empresa | Consumo real |
|---|---:|---:|
| app/chamados/tests/test_c20_juiz3_outbox.py | :40 | :242 |
| app/chamados/tests/test_jv3_reconciliar_vira_vigia.py | :44 | :145 |
| app/chamados/tests/test_e2_celula_regenerada_reavalia.py | :46 | :302,311,357,360 |
| app/chamados/tests/test_e4c_f5_guarda_reconciliador.py | :146 | :328–330 |
| app/chamados/tests/test_orfas_nao_morre_na_guarda_da_porta.py | :51 | :152 |
| app/chamados/tests/test_orfas_pelo_evento.py | :46 | :87,212,244,252,268,334 |
| app/chamados/tests/test_raiz_disputa_acervo.py | :42–44 | :202 |
| app/ponto/tests/test_bug114_fechador_de_dois_dias.py | :69–70 | :115 |
| app/ponto/tests/test_bug115_lampada_do_marco.py | :45–46 | :202,219 |
| app/ponto/tests/test_e4b_c12_conversa.py | :38 | :83 |
| app/ponto/tests/test_e4b_c42_recalculo_regen.py | :29–30 | :94,108,122 |
| app/ponto/tests/test_lastro_parte2_fecho_no_evento.py | :54–55 | :83,170,398–537 |
| app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py | :59–60 | :116,123 |
| app/ponto/tests/test_orfas_vigia.py | :37 | :97 |
| app/ponto/tests/test_veredito_celula.py | :21 | :208 |
| app/ponto/tests/test_o_outbox_celula.py | :28,758–759 | :173–517,796 |

**Ressalva do último módulo.** `CobrancaIndevida36424Test` usa `Empresa.objects.get_or_create(pk=2)`. Se a empresa for criada pela fixture, aplicam-se os campos padrão. O cadastro da empresa caso já exista, sua eventual ponta elegível e o registro efetivo das travas são [nao verificado] (app/ponto/tests/test_o_outbox_celula.py:828–856,916–1001).

## PROVA

Execuções com `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest`, individualmente.

| Harness | Base m2 | Após a cura |
|---|---|---|
| Relógio em memória | Erro na releitura | **17/17 OK** |
| Backfill C3 | 4 erros em 41 testes | **41/41 OK** | [nao verificado]
| E4B C5 | ImportError | ImportError |
| OS6 turno aberto | ImportError | ImportError |

Nos dois últimos, falta `django.db` no ambiente Python. A execução para durante a importação de `ponto.precedencia` (app/ponto/precedencia.py:43). Resultado funcional [nao verificado].

- `python3 -m py_compile` dos quatro arquivos: rc 0.
- `git diff --check`: rc 0.
- Suíte Django, banco e comportamento em produção: [nao verificado]. [nao verificado]

## RED-CERTO

**Relógio.** RED observado sobre o harness original da base. O `SimpleNamespace` carecia de `select_related`, provocando `AttributeError` na releitura. O tratamento da falha encontrava depois um `TypeError` no dublê de `F` (app/chamados/reconciliador.py:1716,1735). Após a cura, passaram as asserções de instante, processamento e baixa (app/chamados/tests/test_os6_relogio_memoria.py:754–759).

**Backfill.** Os quatro erros da execução individual foram eliminados pelo dublê de cascata (app/chamados/tests/test_e4_backfill_porta_c3.py:555,697,708,735,742).

Foi executada também uma sonda da função real extraída de `competencias_a_lavrar`, usando os dublês do próprio backfill (app/chamados/tests/test_e4_backfill_porta_c3.py:198–207; app/ponto/services/he_pendente_lavrado.py:339–346).

| Pagamento da anterior | Recorte obtido | Consulta K10 |
|---|---|---|
| Sim | 12/2026 | `(2, 11, 2026)` |
| Não | 12/2026 e 11/2026 | `(2, 11, 2026)` |

O apply com competência explícita pode prescindir dessa seleção. Por isso, o RED específico do K10 foi observado na sonda, mediante remoção do leitor injetado, que produziu `ImportError` (app/chamados/services/vigia_fio.py:576–581).

### Mutantes para certificação pelo Code

- **M3-N1:** restaurar o dublê de consulta do relógio sem `select_related`. O RED da base foi reproduzido (app/chamados/reconciliador.py:1716).
- **M3-N2:** retirar `limite_decisao_he_min` da Empresa sintética de CSF. Deve falhar na condição de entrada da HE e impedir a baixa normal (app/chamados/reconciliador.py:1721,1728–1741). Execução [nao verificado].
- **M3-N3:** retirar `limite_decisao_he_min` da Empresa sintética do turno aberto. Deve falhar na asserção de zero falhas (app/ponto/tests/test_os6_turno_aberto_saida.py:644). Execução [nao verificado].
- **M3-N4:** retirar o leitor K10 injetado. A sonda observou `ImportError` na função extraída (app/ponto/services/he_pendente_lavrado.py:339).

A certificação dos mutantes, da suíte e da cura cabe ao Code e ao opus verificador [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=`app/chamados/reconciliador.py::consumir_eventos_celula`, testemunha=código real extraído por AST, RED=quatro harnesses do brief, quem-mais-le=censo D6, juízes novos=0, padrão=Single Writer Principle.

## 20/12 04:38 · sessao c638637456fd · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: preservar a trilha do alerta anterior e tratar a falha parcial do lote | onde: app/ponto/views.py:2621

## 1. Bloqueios

### B1 — BLOQUEIA — O aviso de abono silencia uma recusa anteriormente registrada

No terceiro atestado da competência, o alerta médico já produzia `tipo='aviso'`. Com a presença de uma batida apurável, o novo código passa a devolver `tipo='sucesso'`, eliminando o registro anterior da recusa crítica. O alerta médico continua presente na mensagem. (`app/ponto/views.py:2605`, `app/ponto/views.py:2621`, `app/core/respostas.py:158`)

**Contraexemplo concreto:** o próprio RED cria dois atestados aprovados e lança o terceiro com batida. Ele exige que nenhuma recusa seja registrada. Retirando somente a batida, a mesma operação volta a registrar recusa crítica. O contador passa a depender da existência da batida, embora o alerta médico seja idêntico. (`app/ponto/tests/test_aviso_abono_portas_f2.py:137`, `app/core/recusa_critica.py:108`)

O cenário tem produtor real: três lançamentos sucessivos pela porta administrativa podem criar os três atestados aprovados. (`app/ponto/views.py:2562`, `app/ponto/catalogo/ausencias.py:95`)

A regra do aviso novo está satisfeita isoladamente. A preservação da trilha anterior precisa ser resolvida na coexistência dos dois avisos. (`app/ponto/views.py:2616`)

### B2 — BLOQUEIA — Falha técnica no lote deixa aprovação parcial sem resposta utilizável

A nova consulta pode levantar depois da aprovação do item corrente. O atomic desfaz esse item, mas a view deixa escapar a exceção e interrompe o lote. O JavaScript espera JSON e não possui tratamento para a rejeição da promessa. (`app/ponto/views.py:2385`, `app/ponto/views.py:2396`, `app/templates/ponto/ausencias.html:327`)

**Contraexemplo concreto:** lote A, B, C. O aviso de A funciona, o de B levanta `RuntimeError`. A fica aprovada, B permanece pendente e C nem é processada. O próprio RED exige esse resultado no banco e aceita a exceção da requisição. (`app/ponto/tests/test_aviso_abono_portas_f2.py:296`)

A rota real recebe os IDs selecionados. Uma resposta HTTP 500 em HTML interrompe `r.json()` antes do toast e da recarga. O DP permanece na lista anterior, sem saber que A foi aprovada. (`app/ponto/urls.py:54`, `app/templates/ponto/ausencias.html:320`, `app/config/settings/saas.py:14`)

A ocorrência dessa falha técnica em produção é [nao verificado].

## 2. Campos, escritores e leitores

| Campo ou valor | Escritor ou origem | Leitor |
|---|---|---|
| `Ausencia.status` | `criar_ausencia`, `mudar_estado` | Juiz do aviso, aprovação e edição. `app/ponto/services/ausencia.py:630`, `:1158`, `:262` |
| `tipo`, `data`, `data_fim` | Criação, edição e derivação no modelo | Juiz do aviso e cobertura da ausência. `app/ponto/services/ausencia.py:428`, `:805`, `:268`, `app/ponto/models.py:917` |
| `efeito` | Cadastro `TipoAusencia`, pela porta `gravar_tipo_ausencia` | Propriedade `Ausencia.efeito`, que consulta o catálogo vigente. `app/ponto/services/ausencia.py:1987`, `app/ponto/models.py:855`, `app/ponto/catalogo/ausencias.py:293` |
| `colaborador_id`, `colaborador`, `nome` | FK da ausência e cadastro do colaborador | Juiz, agrupamento do lote e mensagem. `app/ponto/services/ausencia.py:627`, `:276`, `app/colaboradores/services/colaborador.py:126`, `app/ponto/views.py:2390`, `:2408` |
| `timestamp`, `tipo`, `retratada_em`, `aprovada` da batida | `registrar_batida`, `anotar`, `retratar_batida` | Universo apurável e geometria do turno. `app/ponto/registro_batida.py:221`, `:351`, `:398`, `app/ponto/turnos.py:2992` |
| `data_turno` | Pareamento de turnos | `batidas_do_dia_turno`. `app/ponto/turnos.py:325`, `:330`, `:3436` |
| `_antes_do_ato`, `minutos`, `dias_corridos` | Escritor da edição e modelo | Trilha da edição. `app/ponto/services/ausencia.py:803`, `:812`, `app/ponto/models.py:902`, `app/ponto/views.py:3014` |
| `hora_ini`, `hora_fim`, `aprovado_por`, `aprovada_em` | `decidir` | Período aprovado e trilha. `app/ponto/services/ausencia.py:1292`, `:1304`, `:1312` |
| `documento`, `documento_referencia` | Criação, anexação, reabertura e campo legado | Gate, limpeza do anexo e grupo da aprovação. `app/ponto/services/ausencia.py:633`, `:1206`, `:1542`, `app/ponto/views.py:2589`, `:2794` |
| `datas_aviso_abono` | Serviço do Resolver, em memória | View do Resolver, agregação por data. `app/ponto/services/veredito_celula.py:540`, `app/ponto/views.py:3612` |
| `ausenciaLote` | JavaScript após resposta JSON | `DOMContentLoaded`, que consome o estado. `app/templates/ponto/ausencias.html:316`, `:212` |

O significado utilizado pelo **aviso** é dia do turno. A ausência fornece as datas de sua cobertura, e o juiz seleciona as batidas pela jornada que as reclama. Uma saída às 07h de D+1 pode pertencer ao turno de D. (`app/ponto/services/ausencia.py:275`, `app/ponto/turnos.py:2922`, `:3416`)

O contador médico utiliza a cobertura dentro da competência empresarial. O significado de dia nesse contador já era próprio da cobertura da ausência. (`app/ponto/services/alertas_ausencia.py:45`)

## 3. Respostas antes e depois

O envelope deriva `ok=True` tanto para `sucesso` quanto para `aviso`. A resposta HTMX contém `msg` e `tipo`, com HTTP 204. Os tipos `erro` e `aviso` produzem recusa crítica, salvo lista explícita de recusas. (`app/core/respostas.py:154`, `:158`, `:168`, `app/core/recusa_critica.py:34`)

### As quatro combinações de `lancar_ausencia`

| Aviso anterior | Aviso abono | Antes | Depois | Recusa antes → depois |
|---|---|---|---|---|
| Ausente | Ausente | Sucesso | Sucesso | 0 → 0 |
| Ausente | Presente | Sucesso | Sucesso + abono | 0 → 0 |
| Presente | Ausente | Aviso anterior | Aviso anterior | 1 → 1 |
| Presente | Presente | Aviso anterior | Sucesso + ambos | **1 → 0** |

Fonte da comparação: x_1, hunk de `lancar_ausencia`, e `app/ponto/views.py:2616`, `:2621`, `app/core/respostas.py:158`. A última combinação é B1.

### Demais portas

| Porta | Antes → depois |
|---|---|
| Aprovação individual | Sucesso com `n` processados → mesmo sucesso, acrescido das datas dos irmãos. `app/ponto/views.py:2811`, `:2835` |
| Aprovação em lote | Mesmo JSON, `ok`, `aprovadas`, `falhas`, `recusadas` e contagem textual de bloqueadas. Acrescenta aviso por colaborador. `app/ponto/views.py:2400`, `:2410` |
| Edição de tipo/faixa | Sucesso → sucesso com aviso, quando aplicável. Preserva respostas de validação e `X-Campo-Erro`. `app/ponto/views.py:3024`, `:3035` |
| Edição de período | Sucesso → sucesso com aviso. Preserva tratamento das três exceções previstas. `app/ponto/views.py:2862`, `:2868` |
| Resolver avulso | Mesmo texto das ações, tipo e recusas. O novo campo é consumido internamente. `app/ponto/services/veredito_celula.py:541`, `app/ponto/views.py:3625` |
| Resolver lote | Mesmos contadores de dias resolvidos e recusados, mais um texto consolidado. A lista explícita conserva somente as recusas reais. `app/ponto/views.py:3607`, `:3634`, `:3644` |
| Rejeição e cancelamento | Respostas e escritores preservados. `app/ponto/views.py:2414`, `:2449`, `:2872`, `:2925` |

**FILA 1 — Contrato anterior do contador de bloqueadas.** Um lote composto exclusivamente de uma falta com anexo, bloqueada pelo gate, devolve `ok=True`, `aprovadas=0` e nenhuma falha ou recusa. A mensagem informa a bloqueada, mas a tela apresenta sucesso. É comportamento anterior preservado pela fatia. (`app/ponto/views.py:2379`, `:2404`, `:2410`, `app/templates/ponto/ausencias.html:313`)

## 4. Limites transacionais

- **Lançamento sem INSS:** antes, o atomic próprio de `criar_ausencia` concluía a escrita. Agora, o atomic externo inclui o escritor e a consulta do aviso. Falha nessa consulta desfaz a ausência e a trilha gravada no banco. (`app/ponto/services/ausencia.py:475`, `:732`, `app/ponto/views.py:2559`, `:2580`)
- **INSS:** preserva o atomic externo que reúne ausência e situação do colaborador, estendendo-o à consulta do aviso. (`app/ponto/views.py:2559`, `:2579`)
- **Com anexo:** o rollback do banco é acompanhado pela limpeza do arquivo novo. A comparação usa o nome do documento que permaneceu gravado após o rollback. (`app/ponto/views.py:2581`, `:2589`, `app/ponto/services/ausencia.py:315`)
- **Reabertura de rejeitada:** a porta segue devolvendo a linha reaberta, com estado inicial recalculado. Como o estado resultante é pendente, o juiz retorna vazio. O atomic externo passa a envolver também essa reabertura. (`app/ponto/services/ausencia.py:576`, `:1540`, `:1557`, `:262`)
- **Aprovação individual:** continua uma transação de todos os irmãos. Uma falha no segundo aviso desfaz também a aprovação do primeiro. (`app/ponto/views.py:2789`, `:2807`, `app/ponto/tests/test_aviso_abono_portas_f2.py:224`)
- **Aprovação em lote:** atomic por item. A falha técnica apresenta o resultado descrito em B2. Exceções de negócio tratadas continuam permitindo o processamento dos itens seguintes. (`app/ponto/views.py:2375`, `:2385`, `:2396`)
- **Edição de tipo/faixa:** a trilha explícita, anteriormente posterior ao escritor, passa a integrar o mesmo atomic da edição e do aviso. Sua gravação continua sendo best-effort, com savepoint próprio. (`app/ponto/views.py:3002`, `:3013`, `app/core/observ.py:135`)
- **Edição de período:** a nova consulta passa a integrar o ato que grava período e respectiva trilha. `RuntimeError` sobe depois do rollback. (`app/ponto/views.py:2860`, `:2863`, `app/ponto/services/ausencia.py:1312`)

Os consumidores de ausência registrados com `on_commit` aguardam a conclusão do atomic externo e são descartados se houver rollback. (`app/ponto/signals.py:289`, `:311`)

A limpeza após falha do aviso em reabertura com substituição de anexo antigo é coerente por inspeção. Execução específica desse cenário [nao verificado].

## 5. Identidade do objeto devolvido

**Conferido.**

`_abrir_ato` relê a própria instância sob trava, incluindo `colaborador`. `editar_ausencia_registro` atribui `_antes_do_ato` nessa instância e devolve-a. A substituição de `a` preserva PK, campos e foto anterior. (`app/ponto/services/ausencia.py:97`, `:108`, `:803`, `:824`)

`decidir` devolve a ausência por `_decidir_no_ato`. Na aprovação individual, `a` só recebe o resultado do irmão cujo PK coincide com o alvo original. O push posterior utiliza esse colaborador e esse tipo, com o total processado. (`app/ponto/services/ausencia.py:1281`, `:1328`, `app/ponto/views.py:2812`, `:2821`, `:2833`)

A entrega efetiva do push é [nao verificado]. [nao verificado]

### Contrato do dict do Resolver

Todos os retornos antecipados sem `datas_aviso_abono` possuem `ok=False`. O retorno final possui a chave, inclusive para `faltou`, `trabalhou` e justificado sem aviso. O acesso por `r['datas_aviso_abono']` está dentro do ramo `r['ok']`. (`app/ponto/services/veredito_celula.py:364`, `:376`, `:383`, `:403`, `:409`, `:470`, `:480`, `:505`, `:515`, `:523`, `:545`, `app/ponto/views.py:3610`)

O outro consumidor de produção localizado é `declarar_dia._escrever_falta`, que lê `ok` e `erros`. (`app/ponto/services/declarar_dia.py:213`)

## 6. Tela, recarga e histórico

No fluxo simples, há um toast imediato e outro após a recarga. O segundo é exibido uma vez por documento carregado, pois a chave é apagada antes da exibição. Um novo GET da mesma entrada não dispõe dessa chave. (`app/templates/ponto/ausencias.html:212`, `:314`)

O estado da edição e o deep-link continuam sendo tratados pelo código anterior. A volta pelo histórico depois do consumo é coerente por inspeção. Comportamento efetivo de restauração de documento pelo navegador [nao verificado]. (`app/templates/ponto/ausencias.html:205`, `:218`, `:277`)

A rejeição em lote passa pela mesma recuperação de toast. A barra atual oferece Aprovar e Cancelar, e não possui botão chamando `rejeitarLote`. Essa função permanece definida. (`app/templates/ponto/ausencias.html:117`, `:332`)

O texto chega a `box.textContent`. Portanto, inclusive o nome do colaborador agregado no JSON é exibido como texto. As mensagens Django também passam por escape no template base. (`app/templates/core/_dialogo.html:37`, `app/templates/base.html:338`)

**FILA 2 — Estado único para respostas concorrentes.** Se dois lotes distintos concluírem durante os 900 ms anteriores à recarga, a segunda resposta substitui `ausenciaLote` da primeira. A recarga preservará somente a última mensagem. O smoke testa uma única resposta e um único GET posterior. (`app/templates/ponto/ausencias.html:314`, `app/ponto/tests/test_aviso_abono_portas_f2.py:469`, `:490`, `:511`)

## 7. REDs e mutantes

O placar fornecido registra controle g2 verde com 1.404 testes e M10 morto. A volta registra 20.962 testes, zero vermelhos, zero fora da catraca e ruff zero. (`x_4_placar.txt:14`, `x_4_placar.txt:15`, `x_5_volta.txt:1`) [nao verificado]

### Qualidade dos dados dos REDs

| REDs em `app/ponto/tests/test_aviso_abono_portas_f2.py` | Verificação |
|---|---|
| `:115`, `:137`, `:148` | POST real de lançamento. Batidas pendentes e turno noturno têm produtores correspondentes em `app/ponto/services/triagem_batida.py:705` e `app/ponto/registro_batida.py:221`. |
| `:161` | Fim aberto configurável pela porta real do cadastro. A fixture altera diretamente o cadastro. `app/ponto/views_tipos_ausencia.py:72`, `:86`. |
| `:181` | POST real com upload. O mock injeta falha após verificar linha e arquivo existentes. |
| `:204`, `:224` | Aprovação real, porém grupo legado montado diretamente por ORM. |
| `:246`, `:296` | Aprovação real com pendências fabricadas diretamente. O segundo prova rollback corrente, com a lacuna de resposta de B2. |
| `:323`, `:339`, `:349` | Edição real, incluindo alteração de tipo, faixa, estado e rollback da trilha. |
| `:374`, `:384` | Período parcial pela porta real. A ausência aprovada por minutos é produzível por `app/ponto/views.py:2562`. |
| `:415`, `:428` | Resolver real com banco, deduplicação, recusa real de sobreposição e contagem das chamadas ao juiz. |
| `:449` | GET e POST reais no cliente Django. O Chromium recebe a resposta do POST interceptada, reproduz a recarga e verifica o consumo. |

O teste adicional g2 verifica a composição das datas com escritor e juiz de datas simulados. O formatador é a função real extraída do serviço. (`app/ponto/tests/test_resolver_passa_na_frente.py:200`, `:233`, `:548`)

**FILA 3 — Parte das fixtures não reproduz o estado produzido pelas portas atuais.**

- `abono` sem documento nasce em `aguardando_documento` pelo cadastro semeado. A fixture o cria em `aguardando_decisao`, sem documento. O caminho real pode ser montado com anexo ou alteração válida do cadastro. (`app/ponto/migrations/0052_seed_tipoausencia.py:24`, `app/ponto/services/ausencia.py:1096`, `app/ponto/tests/test_aviso_abono_portas_f2.py:87`)
- Os irmãos com `documento_referencia` representam o esquema legado. A submissão atual grava um único range. Existência desses irmãos pendentes no acervo atual [nao verificado]. (`app/ponto/views.py:2694`, `app/ponto/tests/test_aviso_abono_portas_f2.py:206`)
- O RED fabrica férias pendentes. O produtor atual de férias materializa aprovadas, e a porta genérica recusa seu nascimento. Existência de férias pendentes legadas [nao verificado]. (`app/ponto/tests/test_aviso_abono_portas_f2.py:272`, `app/ponto/services/ausencia.py:423`, `:1615`)
- A batida retratada do RED conserva `aprovada=True` por default, enquanto a porta de retratação grava também `aprovada=False`. Ainda assim, o teste morde corretamente a exclusão por `retratada_em`. (`app/ponto/tests/test_aviso_abono_portas_f2.py:120`, `app/ponto/models.py:68`, `app/ponto/registro_batida.py:398`, `app/ponto/turnos.py:3015`)

### Mordida dos mutantes

| Mutante | Falhas diferenciais no placar | Avaliação |
|---|---:|---|
| M1 | 5 | Lançamento e rollback com anexo. `x_4_placar.txt:3` |
| M2 | 2 | Grupo individual e rollback do grupo. `x_4_placar.txt:9` |
| M3 | 3 | Agregação do lote, rollback corrente e aviso apresentado. `x_4_placar.txt:4` |
| M4 | 3 | Edição de tipo/faixa e rollback. `x_4_placar.txt:10` |
| M5 | 2 | Período parcial e rollback. `x_4_placar.txt:5` |
| M6 | 2 | Agregação do Resolver e sucesso parcial. `x_4_placar.txt:11` |
| M7 | 1 | Precisamente o turno noturno. `x_4_placar.txt:6` |
| M8 | 4 | Recusa indevida do aviso novo. Também reforça a perda da recusa anterior apontada em B1. `x_4_placar.txt:12` |
| M9 | 1 | Precisamente o smoke de recarga. `x_4_placar.txt:7` |
| M10 | 3 | Dois REDs de banco e o novo teste g2 de composição. `x_4_placar.txt:15` | [nao verificado]

Os nomes das falhas correspondem às mordidas pretendidas. A asserção efetivamente atingida por cada execução é [nao verificado], pois o placar não fornece os tracebacks. Os três erros comuns de g1 desapareceram no controle g2. (`x_4_placar.txt:2`, `:14`)

## 8. Custo e obra concorrente

**FILA 4 — Recarregamento do histórico de batidas por dia.**

Para cada ausência aprovada, abonadora e com cobertura de D dias, há D chamadas a `batidas_do_dia_turno`. Cada chamada recarrega o histórico apurável inteiro do colaborador. Se houver contexto no pad, carrega também células e vínculos. (`app/ponto/services/ausencia.py:276`, `app/ponto/turnos.py:3436`, `:1876`, `:3155`, `:3190`)

Na carga principal, por chamada:

- Uma consulta de batidas.
- Com contexto, mais uma de células e uma de vínculos.
- Eventualmente, outra consulta para vínculos geradores faltantes. (`app/ponto/turnos.py:3155`, `:3190`, `app/escala/alimentacao.py:54`, `:149`, `:156`)

**Contraexemplo:** uma ausência abonadora de 30 dias, com batidas no pad de todos os dias, acrescenta 90 a 120 consultas somente nessas cargas. Um lote de dez ausências equivalentes pode acrescentar 900 a 1.200 consultas. Há ainda custo de processamento do histórico, cache de catálogo e savepoints. (`app/ponto/turnos.py:3219`, `app/ponto/catalogo/ausencias.py:267`, `app/ponto/views.py:2385`)

Em pendentes e tipos que não abonam, o juiz encerra antes da geometria. No Resolver, nenhuma segunda carga de batidas é acrescentada pela agregação. (`app/ponto/services/ausencia.py:262`, `:270`, `app/ponto/views.py:3612`, `:3640`)

Latência e número total de SQL medidos em produção [nao verificado].

### ABONO-LE-O-CATALOGO

Conflito textual direto com `ausencia.py` não aparece no diff de entrega fornecido. A fatia importa o juiz existente, cuja autoridade para o efeito é o catálogo vigente. (`x_1`, `app/ponto/services/ausencia.py:268`, `app/ponto/models.py:855`)

A compatibilidade da junção com o diff concorrente, incluindo eventuais mudanças de contrato do escritor e do catálogo, é [nao verificado].

## 9. Classes de reprovação anteriores

| Classe | Resultado da leitura |
|---|---|
| Segundo juiz | Nenhum novo predicado de abono ou de batida. `app/ponto/services/ausencia.py:260`, `app/ponto/views.py:2580` |
| Segundo escritor | As portas continuam delegando aos escritores existentes. `app/ponto/views.py:86`, `:2562`, `:3003` |
| Relógio fora da borda | O juiz existente usa `timezone.localdate()` para ausência aberta. Chamadas atravessando a meia-noite podem observar tetos distintos. Caso concreto de produção e necessidade de instante comum ao conjunto [nao verificado]. `app/ponto/services/ausencia.py:273` |
| Derivação paralela | Agregação de datas obtidas do juiz, sem reconstrução da regra de abono. `app/ponto/views.py:2390`, `:3612` |
| Selo sem mordida | Mutantes apresentam falhas diferenciais. Permanecem as limitações de fixtures da FILA 3. `x_4_placar.txt:3`, `:15` |
| Ordem de trava | Os novos atomics envolvem as portas, preservando sua ordem de aquisição. A trava de entrega precede a do colaborador quando aplicável. `app/ponto/services/ausencia.py:84`, `:108` |
| Campo com dois significados | As novas datas representam cobertura de ausência com batidas do respectivo turno. `app/ponto/services/ausencia.py:275`, `app/ponto/turnos.py:3416` |

**Competência exportada:** não identifiquei escrita nova de valores financeiros no diff. A invalidação de projeção permanece no escritor existente, que consul

[truncado em 20000 de 20393 caracteres]

## 20/12 04:35 · sessao 7dfc6a193f32 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | bloqueia 2 | proximo: Code conferir REDs e ordem das travas | onde: app/ponto/portas/celula.py:150,167

A cura foi construída na cópia, com a decisão de nascimento compartilhada pelos três escritores. (`app/ponto/portas/celula.py:150,385,840,1599`)

O [r.md completo](/tmp/tmp.xUEYIvabPX/r.md) contém as decisões D1–D8, os testes retirados, os REDs, os mutantes propostos e os módulos para certificação. [nao verificado]

**Dois bloqueios identificados por inspeção**

1. Atos compostos da main que chegam à escrita com o colaborador travado antes da entrega. A resolução depende das bordas reservadas pela D5. (`app/chamados/services/validacao.py:589`, `app/escala/services/cadastro_tipo.py:342`)
2. Selos fora do inventário da volta que precisam atualizar a alimentação AST e a instrumentação da ordem das travas. (`app/ponto/tests/test_cadastro_futuro_c5.py:71`, `app/escala/tests/test_gerador_folgas.py:65`)

**Verificação:** os 22 arquivos Python alterados passaram no `py_compile`. O `git diff --check` passou. ([r.md](/tmp/tmp.xUEYIvabPX/r.md:5)) [nao verificado]

Suíte, execução dos REDs e mordida dos mutantes permanecem **[nao verificado]**, conforme o rito solicitado. [nao verificado]

_5441 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
