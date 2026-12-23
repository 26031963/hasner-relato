# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 05:02** · publicado em **23/12/2026 05:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 05:02 · sessao 079c34209381 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: suíte inteira e DIFF das comps 10/11/12 | onde: app/chamados/reconciliador.py:1764

## 1. Quem mais lê

Nenhum chamador produtivo localizado omite o mapa exigido pelos helpers alterados.

| Função | Chamadores produtivos |
|---|---|
| `lavrar` do DiaPago | Motor e oráculo, ambos com mapa. `app/ponto/services/fechamento.py:1470,1486,1536,1546` |
| `_dia_de` | `app/ponto/services/dia_pago.py:138,185,237,249,263`; `app/ponto/calculador/alimentacao.py:399,413,424`; `app/folha/porta_export.py:110,350`; `app/ponto/services/credito_parcial.py:80` |
| `atraso_por_dia` | `app/ponto/services/fechamento.py:1283` |
| `sem_dia_da_jornada` | `app/ponto/services/dia_pago.py:117`; `app/folha/porta_export.py:108,348` |
| `dobra_da_folga_feriado` | `app/ponto/services/fechamento.py:1249`; `app/ponto/services/dia_pago.py:248`; `app/ponto/calculador/alimentacao.py:402` |
| `he_acima_do_teto_por_dia` | `app/folha/porta_export.py:591` |

**Chamadores de `recalcular_fechamento_mes`:**

- Views: `app/ponto/views.py:1280`, `app/folha/views.py:204`.
- Portas e serviços: `app/ponto/portas/regen_exportada.py:287`, `app/chamados/reconciliador.py:1760`, `app/escala/folgas.py:998,1049`.
- Internos ao fechamento: `app/ponto/services/fechamento.py:579,586,2277,2357,2402,2444,2516`.
- Comandos em `app/ponto/management/commands/`: `recalcular_fechamento.py:130`, `lavrar_dias_pagos.py:108`, `diff_calculador.py:143`, `diff_reclassificar_partido.py:194`, `desvio_o68b.py:94`, `folga_que_sumiu.py:70`, `apurar_furo_da_exportada.py:111`, `plano_b_no_dinheiro.py:110`.
- Outros comandos: `app/folha/management/commands/simular_folha.py:123,130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`.
- Medições: `app/ponto/services/diff_frota.py:84,87`, `app/scripts/medir_custo_frota_razao.py:58`.

**Chamadores de `recalcular_por_evento`:**

- Batidas: `app/ponto/registro_batida.py:283,453`, `app/ponto/services/flip_batida.py:107`.
- HE, células e revisão: `app/ponto/portas/he.py:250,549`, `app/ponto/portas/celula.py:1462,1628`, `app/ponto/services/fechamento.py:2513`.
- Atos humanos: `app/chamados/services/validacao.py:638,865`, `app/ponto/services/justificativa.py:354`, `app/ponto/services/veredito_celula.py:298,666`.
- Crons alcançados: `gerar_celulas` e `consumir_eventos_celula`. `app/config/crons.py:429,467`, `app/ponto/portas/celula.py:1544`, `app/chamados/reconciliador.py:1701`.

O backfill da exportada segue pelo retrato do gravado. O comando DIFF intercepta a lavratura e transporta o mapa para a projeção FT. `app/ponto/management/commands/lavrar_dias_pagos.py:107,125`, `app/ponto/management/commands/diff_calculador.py:129,299,300`.

## 2. Porta do TXT

**FILA 1 — cobertura incompleta elimina a medição inteira do colaborador.**

As duas testemunhas retornam durante o agrupamento. As divergências dos colaboradores anteriores permanecem acumuladas. Dentro do colaborador corrente, os agrupamentos anteriores são descartados antes da comparação. `app/folha/porta_export.py:107-127,347-373,597-599,631-635`.

Consequência condicional: um dia coberto com HE indevida, acompanhado de outro período sem chave, perde a cobrança da HE. A testemunha do teto participa de `falhas` e pode alterar o veredito do TXT. A testemunha espelho × DiaPago já ficava fora desse total. `app/folha/porta_export.py:721-733,1262-1264`.

A ausência de produtor atual sustenta a classificação FILA. O motor atribui a chave antes de inserir cada período e a composição preserva as identidades. `app/ponto/motor_calculo_v2.py:2798,2879,2911,2913,3146`, `app/ponto/services/fechamento.py:427-444`. Ocorrência produtiva e reprodução do caso misto [nao verificado].

## 3. REGEN e consumidores do sucesso

**FILA 2 — baixa posterior do pedido durável.**

A REGEN evita o retrato e deixa `chave_lavrada=None` quando a lavra foi recusada. Entretanto, o consumidor posterior do pedido aceita `lavrados` como condição de baixa. O fechamento incrementa `processados` mesmo na recusa específica. `app/ponto/portas/regen_exportada.py:298-310`, `app/ponto/services/fechamento.py:1573-1576`, `app/chamados/reconciliador.py:1760-1766`.

O consumidor real é o cron `consumir_eventos_celula`. Se houver período sem chave, poderá baixar o pedido com a lavra antiga preservada. Produtor atual dessa ausência [nao verificado]. `app/config/crons.py:429`, `app/ponto/portas/celula.py:1592-1596`.

**FILA 3 — informação incompleta para o DP.**

A REGEN preserva as linhas anteriores, mas continua lendo `regua_depois` dessas linhas. Havendo alteração do mensal, a pauta do passivo apresenta os valores novos acompanhados da régua antiga como régua do devido, sem explicitar a recusa diária. `app/ponto/portas/regen_exportada.py:298-339`, `app/folha/porta_export.py:288-296`, `app/chamados/services/passivo_validado.py:211-215,554-565`.

O efeito alcançaria colaboradores do passivo regenerado com mensal alterado e lavra recusada. Pessoas efetivamente atingidas [nao verificado].

**FILA 4 — callback de HE também suprimido.**

A condição nova de `apos_lavra` alcança a revogação da recusa automática de HE. Nesse caminho, o callback atualiza o retrato da Gestão de HE. Portanto, havendo recusa diária, a decisão pode ser gravada e o retrato da Gestão permanecer antigo. `app/ponto/services/fechamento.py:2369-2371`, `app/ponto/portas/he.py:543-551`, `app/ponto/services/he_pendente_lavrado.py:287-310`. Incidência produtiva [nao verificado].

## 4. Catracas e órfãos

Conferem as duas retiradas J. Os registros de crédito parcial e DiaPago ficaram vazios e a comparação continua cobrando sítios novos e obsoletos. `app/ponto/tests/test_contract_no_batida_date.py:321-325,427-433`.

A medida estrutural baixou de 47 para 45 derivações e de 44 para 42 B1. O registro nominal e a contagem por ocorrência continuam exigidos. `app/core/tests/test_medida_turno_do_par.py:38-39,140-141,523-555`.

Nos dois arquivos atingidos, nenhuma conversão civil residual foi localizada. `dia_do_periodo` saiu, seu import de timezone saiu e `_dia_de` permanece como leitor estrito. O `timezone` de DiaPago tem uso real nos carimbos. `app/ponto/services/credito_parcial.py:72-84`, `app/ponto/services/dia_pago.py:108-119,604`.

A passagem sobre entrada em `linhas_do_periodo` descreve o universo histórico de turnos fechados. Não existe decisão de dia nessa função. `app/ponto/services/dia_pago.py:920-941`.

## 5. Testes e selos [nao verificado]

Nos 12 arquivos de teste do diff, as alterações de fixtures, expectativas de chamadas e carregamento de dependências preservam as asserções financeiras anteriores. `app/ponto/tests/test_dia_pago_soma.py:235,262,280`, `app/ponto/tests/test_o140_furo_lavrado.py:82,157-179`, `app/folha/tests/test_porta_do_export.py:503`, `app/ponto/tests/test_juiz_unico_eventos.py:653`, `app/ponto/tests/test_resolver_f1a.py:756`, `app/folha/tests/_inventario_c3_mutantes.py:519`.

A expectativa invertida de `test_ramo2b_c2u_export.py` decorre da regra do dia publicado. O teste positivo conserva a cobrança dos 30 minutos de HE sobre teto zero. `app/docs/LEIS.md:119`, `app/ponto/tests/test_ramo2b_c2u_export.py:22-47`.

**FILA 5 — lacunas de certificação.**

- O mutante antigo `omite_dia_da_jornada` agora injeta uma chamada com argumento obrigatório ausente. Pela assinatura atual, produziria `TypeError`, antes da asserção financeira. Seu executor distingue erro de morte por asserção. `app/ponto/tests/ramo2b_c2n_mutantes.py:35,53`, `app/ponto/services/dia_pago.py:113`. Execução [nao verificado].
- O selo da passagem do mapa pelo fechamento exige `any`, permitindo que uma das duas chamadas perca o mapa. Hoje ambas entregam o mapa correto. `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:113`, `app/ponto/services/fechamento.py:1486,1546`.
- O dublê conserva a composição verdadeira das fatias, mas injeta períodos e datas já escolhidos e substitui insumos e rubricas do oráculo. C5 e C6, por exemplo, não provam a classificação real do período pelo motor. C12 prova a recusa e preservação das linhas, mas não exercita a REGEN nem o consumidor durável. `app/ponto/tests/test_dia_causa_c.py:75-104,164-192,225-249`.
- C10 e C11 não têm casos próprios na bateria nova. O mensal com atraso positivo e sem chave também fica fora do C12, que usa atraso zero. `app/ponto/tests/test_dia_causa_c.py:225-234,301-327`, `app/ponto/services/fechamento.py:1283,1586-1594`.

## 6. RED e mutantes

O anexo informa controle de 245 testes verdes, sete REDs por falha de asserção e dez mutantes mortos. `x_5_provas.txt:2-14`. [nao verificado]

| Mutante | Falha informada e asserção pertinente |
|---|---|
| M1 | C1, C2, C3, C7, C8 — atraso líquido mensal. `app/ponto/tests/test_dia_causa_c.py:126-127` |
| M2 | C2 — conserva 30 minutos. `app/ponto/tests/test_dia_causa_c.py:148` |
| M3 | C3 e teste anterior de excedente — conserva 20 minutos. `app/ponto/tests/test_dia_causa_c.py:156` |
| M4 | C8 e C9 — composição das duas fatias. `app/ponto/tests/test_dia_causa_c.py:208-211,222-223` |
| M5 | C12 — recusa e preservação da lavra. `app/ponto/tests/test_dia_causa_c.py:236-242` |
| M6 | C12 — mensal processado. `app/ponto/tests/test_dia_causa_c.py:237-238` |
| M7 | C15 — propagação da falha técnica. `app/ponto/tests/test_dia_causa_c.py:269-274` |
| M8 | C12 — exclusão da completude. `app/ponto/tests/test_dia_causa_c.py:240` |
| M9 e M10 | C13 — motivos declarados pelas testemunhas. `app/ponto/tests/test_dia_causa_c.py:317-327` |

Os testes que falharam são pertinentes aos mutantes descritos. O anexo não contém os tracebacks nem o patch individual do M10. A asserção exata que matou cada execução permanece [nao verificado]. [nao verificado]

As lacunas dos dez mutantes abrangem os caminhos produtivos identificados nas FILAS 1 a 5.

## 7. Custo e classes de reprovação

- **Custo:** zero consultas novas identificadas por leitura estática. São buscas no mapa dentro dos laços existentes e sinalização por conjunto. Nenhum novo laço por período. `app/ponto/services/credito_parcial.py:77-83`, `app/ponto/services/dia_pago.py:108-119`, `app/folha/porta_export.py:108,348`, `app/ponto/services/fechamento.py:1574-1575`. Contagem executada [nao verificado].
- **Segundo juiz, derivação paralela e fallback:** os dois retornos civis da C desapareceram. A dívida anterior do motor continua registrada. `app/ponto/services/dia_pago.py:113-119`, `app/ponto/services/credito_parcial.py:72-84`, `app/ponto/motor_calculo_v2.py:2798`.
- **Relógio:** nenhuma leitura nova no código produtivo alterado, conforme diff fornecido. Execução temporal [nao verificado].
- **Except:** a recusa nomeada é distinguida da falha técnica. A atomicidade desta última continua cobrada pelo C15. `app/ponto/services/fechamento.py:1507-1515`, `app/ponto/tests/test_dia_causa_c.py:269-274`.
- **Campo com dois significados:** `processados` agora admite mensal válido sem lavra diária completa. O consumidor durável ainda interpreta esse sucesso como lavra, conforme FILA 2. `app/ponto/services/fechamento.py:1573-1576`, `app/chamados/reconciliador.py:1764`.

**Portões pendentes:** suíte inteira, DIFF 10/11/12 e confirmação do hash da base pelo Git [nao verificado]. Nenhum bloqueio produtivo demonstrado pelo dado fornecido. As consequências das recusas acima permanecem em fila até existir produtor do mapa incompleto. `app/ponto/motor_calculo_v2.py:2879,3146`.

Nenhum arquivo criado, editado ou apagado.

## 23/12 05:01 · sessao d7ac5efbff6f · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: achado | proximo: construtor | onde: app/ponto/services/espelho.py:1307

A economia projetada de 15,4 min/noite atingiu o mínimo do aval, com igualdade em 456 de 456 medições. Entretanto, **B1 aplicada indiscriminadamente tem um contraexemplo na alimentação das folgas**. A construção deve preservar essa dependência e demonstrar a igualdade das duas lavras completas. `x_1_tabela_48.txt:16-24` (anexo), `app/docs/LEIS.md:641`, `app/escala/models.py:1501-1514`.

## 1. Por que hoje começa antes

| Efeito | Alcance dentro da competência |
|---|---|
| Piso visual | Permite navegar pelos dias históricos desde o início da operação ou do vínculo. A primeira batida deixou de determinar esse piso. `app/ponto/services/espelho.py:17-51,1296-1307`. |
| Histórico do espelho | Carrega dias pagos, batidas, ausências e grade anteriores à competência. A grade histórica usa o builder e a competência privilegia a célula. `app/ponto/services/espelho.py:464-490,505-547,579-586,603-618`. |
| Histórico do juiz do turno | Continua sendo carregado integralmente mesmo com B1. A janela seleciona os resultados depois do julgamento. `app/ponto/turnos.py:3172-3179,3200-3245`. |
| Turno da véspera | Pode determinar a atribuição de uma batida civil do primeiro dia à competência anterior. A autoridade já carrega um dia de margem em cada ponta e o DNA da véspera. `app/ponto/janelas.py:9-19`, `app/ponto/services/espelho.py:1081-1089,1108-1110`. |
| Folgas anteriores | Podem alterar o previsto de um dia interno quando falta célula e o vínculo responde pela paridade da foto mais próxima. `app/escala/alimentacao.py:83-104`, `app/escala/models.py:1216-1243,1493-1514`. |
| DSR | Pode mudar os agregados semanais e reflexos do resultado intermediário. Os campos das linhas de HE e CXR possuem outras fontes. `app/ponto/motor_calculo_v2.py:2994-3084,3901-3948`, `app/ponto/services/he_pendente_lavrado.py:98-117`, `app/ponto/services/cxr_na_lista.py:81-110`. |

### Caso A — a véspera precisa continuar respondendo

Competência 12, começando em 21/11. Vínculo noturno 19:00–07:00, intervalo 04:30–05:30. Batidas:

- 20/11, E19:00.
- 21/11, S04:30, E05:30, S07:00.

**Resposta da regra:** os 660 minutos pertencem ao dia 20/11. As batidas da madrugada continuam integrando aquele plantão. O dia 21/11 da competência nova não recebe uma jornada ou pendência fabricada por essas batidas. A L-085 e o selo existente já determinam a resposta. `app/docs/LEIS.md:119`, `app/ponto/tests/test_ramo2_heranca_vao.py:350-364`, `app/ponto/motor_calculo_v2.py:2795-2851`.

B1 conserva a margem de um dia e a recuperação do vínculo da borda. Esse é um controle obrigatório, inclusive na troca de vínculo. `app/ponto/services/fechamento.py:268-278,314-320,355-389`.

### Caso B — a foto anterior pode mudar HE e CXR

Caso sintético para RED, ainda sem execução.

- Empresa com corte 2, janela de HE ativa, piso zero e teto de chegada de 60 minutos.
- Vínculo 12x36 vigente desde 01/11, marcos 07:00–19:00, escala certa e sem célula no dia examinado.
- `FolgaDia` em 30/11 e 31/12.
- Em 02/12, E05:30 e S09:30, sem feriado e sem autorização de HE.

O corte 2 é suportado pelo cálculo de competências. `app/ponto/janelas.py:22-33`.

**Resposta da regra:** 02/12 está a dois dias de 30/11, portanto é folga. A foto vence a âncora e a paridade par determina folga. Os 240 minutos do par devem aparecer como pendência de dia inteiro, com `marco=None` e `sentido='dia'`, nas condições de escala certa. `app/docs/LEIS.md:73,117`, `app/escala/models.py:1493-1514`, `app/ponto/motor_calculo_v2.py:1665-1699,1726-1746`, `app/ponto/services/espelho.py:765-770`.

Na janela A, novembro integra a alimentação das folgas. Com B1 começando em dezembro, a folga de novembro desaparece do conjunto. A referência restante, 31/12, dista 29 dias de 02/12 e o juiz alimentado passa a responder trabalho. O previsto pode passar de zero para positivo. `app/ponto/services/espelho.py:1128-1131,1159-1219`, `app/escala/alimentacao.py:94-104`, `app/escala/models.py:1501-1514`, `app/escala/utils.py:2453-2469`.

Isso alcança diretamente a HE de dia sem previsto. Também abre o caminho para uma acusação de chegada 90 minutos antes do marco, acima do teto de 60, na lista CXR. A divergência da paridade é demonstrável pelo código. O resultado integral desse fixture ainda está [nao verificado]. `app/ponto/motor_calculo_v2.py:1780-1785,1956-1967`, `app/ponto/janela_he.py:107-136`.

### Outros dois riscos

- **Régua CCT.** A data inicial da fatia escolhe a régua. Encurtar uma fatia de vínculo iniciado em julho para 21/11 pode trocar a convenção selecionada, se a vigência convencional começou entre as duas datas. Exemplo de controle: plantão 22/11, E22:00–S05:00, CCT cadastrada afastando a hora reduzida do 12x36. O resultado da regra são 420 minutos noturnos, com o adicional devido. O alcance específico dessa troca sobre as linhas HE/CXR está [nao verificado]. `app/ponto/services/espelho.py:1161-1176`, `app/ponto/services/fechamento.py:280-282`, `app/core/regua_cct.py:259-275,366-380`, `app/docs/LEIS.md:86`.
- **CXR sem dia.** O motor pode publicar uma divergência com `dia=None`. O consumidor conserva esse item, inclusive quando o período que o originou é histórico. Retirar o histórico pode retirar um item que entrava na competência por esse caminho. `app/ponto/motor_calculo_v2.py:2376-2391`, `app/ponto/services/cxr_na_lista.py:84-110`. Existência desse caso na frota atual [nao verificado].

## 2. Quem chama e onde mudar

Censo dos chamadores de execução encontrados na cópia.

| Leitor | Chamada |
|---|---|
| Espelho do admin | `app/ponto/views.py:163-164` |
| App do colaborador | `app/api/views.py:1307-1314` |
| Cartão/PDF, inclusive rescisão | `app/relatorios/pdf_espelho.py:240-243` |
| Extrato parcial | `app/relatorios/views.py:570` |
| Ficha do colaborador | `app/colaboradores/services/ficha.py:200-201` |
| Porta do export | `app/folha/porta_export.py:540-543` |
| Lavra HE pendente | `app/ponto/services/he_pendente_lavrado.py:86` |
| Lavra CXR | `app/ponto/services/cxr_na_lista.py:78` |
| Oráculo E6 e insumos do dono | `app/ponto/management/commands/e6_oraculo.py:182,334` |
| Autópsia do piso | `app/ponto/management/commands/e6_piso_autopsia.py:66` |
| Conferência do vínculo do dia | `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:68` |
| Conferências PDF × espelho | `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92`, `app/relatorios/management/commands/diff_pdf_x_espelho.py:76` |

O leitor de HE é compartilhado. Além do cron, `dias_na_janela` atende a decisão de ponta pequena por evento, a relavra individual e, por meio de `apurar` e `relavrar_colaborador`, o selo de leitores. `app/ponto/services/he_pendente_lavrado.py:90-95,147-150,297-310`, `app/ponto/services/ponta_pequena.py:65-80`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:37-61`.

**Menor ponto de mudança:** parâmetro opcional `inicio_na_competencia=False` em `espelho_do_colab`, com adesão nos dois serviços da lavra e preservação do caminho A nas condições em que o histórico determina a resposta. O ponto de seleção fica na janela existente. `app/ponto/services/espelho.py:1267-1268,1302-1309`, `app/ponto/services/he_pendente_lavrado.py:85-87`, `app/ponto/services/cxr_na_lista.py:78`.

O parâmetro `periodo_exato` possui outro contrato:

- Limita o fim a `min(apur_fim, hoje - 1 dia)`. No HE, `hoje` já é o fim da competência, portanto desapareceria o último dia pedido. `app/ponto/services/espelho.py:1302-1305`, `app/relatorios/cartao_pela_celula.py:37-39`, `app/ponto/services/he_pendente_lavrado.py:86`.
- Acrescenta cálculo de previstos, saldo e faltas ao resumo e altera o argumento `hoje` de `folha_manda`. `app/ponto/services/espelho.py:1344-1359,1376-1379`.
- É utilizado pelo cartão, inclusive na lavratura parcial de rescisão. `app/relatorios/pdf_espelho.py:239-248`.

B1 é a candidata pelo menor alcance. B2 ainda altera o fim visual do CXR, sem ganho adicional significativo na projeção fornecida. `x_1_tabela_48.txt:20-23`, `x_2_sonda.md:5-7` (anexos).

## 3. O que a sonda não mediu

| Etapa | Consequência possível da redução |
|---|---|
| Revisão dos candidatos | Mudar o total de minutos ou a presença da pendência muda quais recusas serão revistas. `app/ponto/services/he_pendente_lavrado.py:164-170,195-210`. |
| Revogação | Uma recusa vigente do sistema perde efeito quando o total do dia ultrapassa o limite da empresa. Uma diferença de um minuto pode mudar o ato. `app/ponto/portas/he.py:297-307,515-545`. |
| Recálculo | A revogação grava decisão e trilha, recalcula fechamento e DiaPago e chama a relavra individual. `app/ponto/portas/he.py:438-453,542-550`, `app/ponto/services/fechamento.py:2342-2357`. |
| Reapuração | A mudança de decisão exige uma nova leitura dos dias e da linha. `app/ponto/services/he_pendente_lavrado.py:168-183`. |
| Conferência final | Sob a trava do retrato, releem-se as vigentes. Alteração de PK, origem ou estado exige repetir a publicação. `app/ponto/services/he_pendente_lavrado.py:211-235`. |
| Gravação | HE grava o retrato por empresa e competência. CXR grava a foto da frota com itens, universo e contadores. `app/ponto/services/he_pendente_lavrado.py:238-258`, `app/ponto/services/cxr_na_lista.py:142-149`. |

A igualdade depois desses atos permanece [nao verificado]. A sonda comparou linhas construídas com as decisões vigentes, sem exercer o ciclo completo de revisão e publicação. `x_2_sonda.md:9-11` (anexo).

### Prova exigida na sombra

Usar a porta existente, em duas árvores, com o mesmo estado inicial do banco e o mesmo instante. A sessão pode executar um script pelo `SOMBRA_ARVORE=<copia>/app bin/sombra.sh --rodar <script.py> <rotulo>`. Essa porta oferece execução na sombra sob sua trava. `bin/sombra.sh:13-21,618-628`.

Dentro da medição, executar os comandos reais, inclusive a escrita:

```bash
python manage.py tenant_command lavrar_he_pendente --schema=juliani --apply
python manage.py tenant_command lavrar_cxr_do_motor --schema=juliani --apply
```

As entradas de ambos os comandos e a opção `--apply` estão em `app/ponto/management/commands/lavrar_he_pendente.py:25-38` e `app/ponto/management/commands/lavrar_cxr_do_motor.py:23-42`.

**Universo integral:**

- HE em todas as empresas ativas, competência corrente e anterior enquanto não entregue. `app/ponto/management/commands/lavrar_he_pendente.py:31-38`, `app/ponto/services/he_pendente_lavrado.py:330-346`.
- CXR em todas as empresas, anterior e corrente, inclusive a anterior entregue quando estiver no universo do comando atual. Todos os colaboradores selecionados pelas batidas da respectiva janela. `app/ponto/services/cxr_na_lista.py:27,34-40,62-72`.

Em cada passagem, comparar:

- HE: cada linha, dia, ponta, minuto, estado, denominador, pendências, chaves e detalhe do snapshot, revogações efetivas, respectivas decisões e trilha. `app/ponto/services/he_pendente_lavrado.py:98-117,164-183,238-257`, `app/ponto/portas/he.py:438-453`.
- CXR: itens completos na mesma ordem e multiplicidade, vínculo, template, dono, causa, sem dia, repetidos, cobertura, universo e erros. `app/ponto/services/cxr_na_lista.py:81-138`.
- DiaPago, fechamento e conteúdo/hash dos TXTs, inclusive competências exportadas alcançadas por recálculo. `app/ponto/services/fechamento.py:2342-2357`, `app/ponto/services/dia_pago.py:160,491`, `app/folha/export.py:553,570,745`.
- Tempo integral de cada comando, incluindo revisão, reapuração, espera por travas e publicação. Controle A/A e execução A/B a partir de estados iniciais equivalentes. `app/ponto/services/he_pendente_lavrado.py:186-235`.

O contador CXR `fora_da_competencia` merece comparação expressa. Ele conta publicações efetivamente descartadas, logo pode diminuir quando o motor produz menos histórico. A sonda excluiu esse contador da comparação A/B. Deve continuar contando corretamente as publicações recebidas. `app/ponto/services/cxr_na_lista.py:90-97,128,135`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:227-237`, `x_2_sonda.md` (anexo).

Para provar concorrência e commits reais, o teste integral deve exercer as transações de produção. Um único atomic externo com rollback permite medir efeitos intermediários, mas altera as fronteiras dos commits. `bin/sondas_rollback.py:45-62`, `app/ponto/services/he_pendente_lavrado.py:205-235`.

## 4. Contrato para o construtor

**Apetite:** uma construção e um verificador. A função ganha a opção de recorte local. Casos que dependem do histórico conservam a resposta pela alimentação e autoridade existentes. Se as dependências exigirem ampliar os sítios ou se a economia integral ficar insuficiente, encerrar a obra nessa volta. `app/docs/LEIS.md:641`, `CLAUDE.md:179-183`.

### Casos RED pela regra

Respostas a fixar antes da alteração.

| Caso | Resposta esperada |
|---|---|
| C1 — 21/11, cauda do plantão de 20/11 | 660 minutos no dia anterior, nenhuma jornada criada pela cauda na competência nova. `app/docs/LEIS.md:119`, `app/ponto/tests/test_ramo2_heranca_vao.py:350-364`. |
| C2 — troca de vínculo na borda | A jornada anterior e o novo par pertencem aos respectivos dias quando os dois juízos confirmam a troca. Exercitar também a troca noturno → diurno curto, com E06:00–S11:00 = 300 min no vínculo novo. `app/ponto/services/fechamento.py:355-389`, `app/ponto/motor_calculo_v2.py:2813-2826`, `app/docs/RELATO.md:1259-1260`. |
| C3 — foto anterior, caso B | 02/12 é folga e os 240 minutos ficam pendentes de decisão, preservadas as premissas de escala certa. `app/docs/LEIS.md:73,117`, `app/ponto/motor_calculo_v2.py:1691-1746`. |
| C4 — folga com célula soberana | A célula determina trabalho ou folga, inclusive quando a fase aritmética diverge. `app/escala/models.py:1216-1243`. |
| C5 — última data da competência | Uma jornada iniciada no último dia continua contada nele, inclusive com a saída em D+1. `app/ponto/janelas.py:12-19`, `app/ponto/tests/test_dupla_contagem_dia20.py:30-42`. |
| C6 — revogação | Limite 15, duas pontas de 8 min = 16 min. Recusa vigente do sistema revogada uma vez. Com 15 min permanece vigente. Decisão humana é preservada. `app/ponto/portas/he.py:297-307,520-545`. |
| C7 — publicação posterior à revisão | A decisão revogada sai das vigentes, a linha é reapurada e a foto final usa as decisões atuais. Divergência na conferência exige nova tentativa. `app/ponto/services/he_pendente_lavrado.py:168-183,224-235`. |
| C8 — CXR | Duas pontas a mais de três horas dos marcos produzem divergência L-084. Uma única ponta longe segue sua regra de pontualidade. Item repetido entra uma vez e publicação sem dia continua sem data. `app/docs/LEIS.md:118`, `app/ponto/motor_calculo_v2.py:2321-2337`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:208-237`. |
| C9 — mudança de vigência CCT | A régua correspondente ao cadastro aplicável deve continuar respondendo pela fatia. Conferir o caso com vigência iniciada entre piso visual e competência. `app/core/regua_cct.py:259-275,366-380`, `app/ponto/services/espelho.py:1161-1176`. |

### Controles

- Vínculo único, jornada regular, sem pendência e sem item CXR. Vínculo iniciado no meio da competência e pessoa sem vínculo nela. `app/ponto/services/espelho.py:1223-1253`, `app/ponto/services/he_pendente_lavrado.py:111-117`.
- Aplicação real de decisões autorizadas, recusadas, revogadas e sem decisão. `app/ponto/services/he_pendente_lavrado.py:103-109`, `app/ponto/portas/he.py:520-541`.
- Comparação byte a byte do espelho admin/app, extrato, cartão normal e de rescisão, TXT e fechamento, com os insumos e relógio fixos. `app/ponto/views.py:164`, `app/api/views.py:1314`, `app/relatorios/views.py:570`, `app/relatorios/pdf_espelho.py:240-243`, `app/folha/export.py:553-570`.

### Mutantes

- M1 — opção do recorte ignorada. Deve morrer pelo teste que comprova redução efetiva da janela. `app/ponto/services/espelho.py:1307-1309`.
- M2 — recorte aplicado a todos os chamadores ou substituído por `periodo_exato`. Devem morrer os controles de tela e último dia. `app/ponto/services/espelho.py:1302-1307`.
- M3 — eliminar a margem da véspera ou seu DNA. Devem morrer C1 e C2. `app/ponto/services/fechamento.py:268-278,319-320,369-381`.
- M4 — perder a foto anterior na alimentação. Deve morrer C3. `app/escala/models.py:1501-1514`.
- M5 — revogar com `>= limite`, por ponta isolada ou sem conferir a origem. Deve morrer C6. `app/ponto/portas/he.py:297-307,520-538`.
- M6 — publicar sem reapurar ou sem conferir as vigentes. Deve morrer C7. `app/ponto/services/he_pendente_lavrado.py:168-183,230-235`.
- M7 — descartar CXR sem dia ou duplicar item repetido. Deve morrer C8. `app/ponto/services/cxr_na_lista.py:84-110`.

**Fora do escopo:** motor, juiz de turno, regras de dinheiro, cache novo, paralelismo, reescrita dos comandos, agenda, folga de segurança e backfill. O aval delimita a obra às lavras HE e CXR. `app/docs/LEIS.md:641`, `CLAUDE.md:179-183`.

A execução dos REDs, controles e mutantes acima está [nao verificado].

## 5. Conflito

**Interseção de arquivos propostos para escrita com os dois conjuntos informados: zero.**

| Obra em curso | Dependência funcional |
|---|---|
| DIA causa C | O espelho lê DiaPago, chama a apuração por fatia de fechamento e a revogação pode recalcular a folha. `app/ponto/services/espelho.py:464-469,1231-1234`, `app/ponto/portas/he.py:549-550`. |
| ORDEM-CADASTRO fatia 1 | A lavra lê células e vínculos e depende da consistência dos atos que os alteram. `app/ponto/services/espelho.py:1108-1131`, `app/ponto/portas/celula.py:140`, `app/chamados/services/validacao.py:708`, `app/ponto/services/veredito_celula.py:494`. |

Há uma ressalva de ordem. O RELATO anterior já registrou `espelho.py` como arquivo compartilhado com a DIA. A reserva precisa conferir a árvore em que abrirá a construção. Estado atual das árvores em voo [nao verificado]. `app/docs/RELATO.md:1270`.

## 6. Cabe no corredor?

**Sim, pela projeção.** O corredor útil é 225 minutos, equivalentes a uma duração medida máxima de 9.000 s antes do fator 1,5. `app/config/crons.py:239-242,284-305`, `bin/crons_duracao.py:101`.

A noite quantitativamente mais recente registrada no RELATO é 22/12, com 8.461 s. A noite que causou a recusa foi 17/12, com 9.289 s. `app/docs/RELATO.md:1249,1255`.

| Noite | Original | Projetada com economia de 924 s | Orçamento com folga, arredondado | Margem no corredor |
|---|---:|---:|---:|---:|
| 17/12 | 9.289 s | 8.365 s | 210 min | 15 min |
| 22/12 | 8.461 s | 7.537 s | 189 min | 36 min |

Cálculos pela economia do anexo e pelo arredondamento do render. `x_1_tabela_48.txt:20`, `app/config/crons.py:291-295`, `bin/crons_duracao.py:101`.

Mesmo pelo extremo inferior da faixa, a noite de 17/12 ficaria em `9.289 − 870 = 8.419 s`; com folga e arredondamento, 211 minutos. Cabe por 14 minutos. `x_1_tabela_48.txt:20`, `app/config/crons.py:239,291-295`.

A cópia contém ainda a duração versionada de 12/12, `sombra.sh=11986` segundos já orçados. A agenda efetiva depende da nova medição dos sete dias. `app/config/crons_duracao.json:91,125-128`, `bin/crons_duracao.py:78-101`.

Ganho integral, duração da noite de 23/12 e aprovação efetiva do novo render [nao verificado].

## 7. Perguntas de lei

**0.** A L-022 responde pela paridade das folgas, a L-085 pela atribuição da jornada, a L-097 pela pendência de HE, a L-084 pelo CXR e a L-110 determina a regra como referência dos REDs. Os pontos restantes exigem prova do recorte e respeito ao teto da obra. `app/docs/LEIS.md:73,117-119,138,641`.

---

**leitores:**

```text
app/ponto/services/espelho.py:1267
app/ponto/services/espelho.py:1307
app/ponto/services/espelho.py:1031
app/ponto/services/espelho.py:412
app/ponto/services/he_pendente_lavrado.py:76
app/ponto/services/he_pendente_lavrado.py:90
app/ponto/services/he_pendente_lavrado.py:125
app/ponto/services/he_pendente_lavrado.py:300
app/ponto/services/cxr_na_lista.py:47
app/ponto/services/ponta_pequena.py:76
app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:53
app/rel

[truncado em 20000 de 21213 caracteres]

## 23/12 05:01 · sessao 21c396deebf9 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: suite inteira e DIFF das comps 10/11/12 [nao verificado] | onde: app/ponto/services/fechamento.py:1283

## 1. A regra primeiro

A jornada pertence ao dia de início. O crédito abate até o limite do atraso daquele dia. A lavratura consome essa resposta e as testemunhas leem o valor lavrado. `app/docs/LEIS.md:65,113,115,119,122,138` e `app/docs/TICKETS.md:1108`.

D = 09/12/2026. Cada tripla representa minutos trabalhados, atraso líquido e crédito utilizado.

| Caso | Resposta pela regra | Comparação com o teste | [nao verificado]
|---|---|---|
| C1 | D = (450, 0, 30). L-085, corte 17/09. | Confere. `test_dia_causa_c.py:143` |
| C2 | D = (450, 30, 0). L-085, corte 17/09. | Confere. `test_dia_causa_c.py:148` |
| C3 | D = (450, 0, 30). Outro dia = (460, 20, 0). Corte 17/09. | Confere. `test_dia_causa_c.py:156` |
| C4 | D = (480, 0, 0). L-093. | Confere. `test_dia_causa_c.py:162` |
| C5 | D = (468, 0, 0). Nenhuma FT no dia seguinte. L-085. | Confere. `test_dia_causa_c.py:177–178` |
| C6 | Os dois períodos somam 480 minutos em D. L-085. | Confere. `test_dia_causa_c.py:192` |
| C7 | 20/12 = (450, 0, 30), competência 12. Competência 01 sem esse período. L-085/L-090. | Confere. `test_dia_causa_c.py:199–201` |
| C8 | Vínculo A/D = (450, 0, 30). B/D+1 = (180, 0, 0). L-085/L-132. | Confere. `test_dia_causa_c.py:203–211` |
| C9 | A/D = 240 minutos. B/D+1 = 300 minutos. L-132. | Confere. `test_dia_causa_c.py:223` |
| C17 | D = (450, 15, 15). Corte 17/09. | Confere. `test_dia_causa_c.py:297` |

Os testes isolam a causa C entregando períodos e dias previamente julgados. A composição e a lavratura são exercitadas, inclusive a leitura do atraso pelo cartão. `app/ponto/tests/test_dia_causa_c.py:75–105,124–138`.

## 2. Produtor de período sem dia — decisão C-4

**Ausência de produtor demonstrada na implementação atual.**

| Caminho | Prova |
|---|---|
| Normal | O mapa exclui respostas nulas do juiz e o motor preenche a data civil quando falta resposta. A chave por identidade nasce antes da anexação. `app/ponto/motor_calculo_v2.py:993–1004,2798,2879,2913` |
| Folga trabalhada | O mesmo período já mapeado entra em `periodos_ft`. `app/ponto/motor_calculo_v2.py:2879,2911` |
| Feriado | A partição consulta a chave antes da classificação e conserva o período original nas promoções. `app/ponto/calculador/regras.py:425–438,470` |
| Turno aberto | O período aberto também passa pela inclusão no mapa. Os períodos auxiliares transferem minutos ao objeto existente. `app/ponto/motor_calculo_v2.py:3180–3184,2879,2973–2988` |
| Oráculo | O núcleo recebe pares com dia obrigatório e devolve `Veredito`. A lavratura recebe os períodos e o mapa do resultado original. `app/ponto/calculador/nucleo.py:114–135`, `app/ponto/services/fechamento.py:1526–1547` |
| Fatias | A composição concatena períodos e mescla os mapas correspondentes. `app/ponto/services/fechamento.py:425–445` |
| Órfãos | A apuração auxiliar entrega minutos em `_orfaos_por_dia`. `app/ponto/services/fechamento.py:1093–1097` |

**FILA 1 — pré-condição da futura causa B.** Um período com atraso positivo e sem chave levantaria `RecusaDeProcedencia` antes da captura específica. O atomic reverteria o mensal. Na FT, a ausência de chave já produz `KeyError` na partição. A fixture C-4 demonstra essa pré-condição. `app/ponto/services/credito_parcial.py:77–81`, `app/ponto/services/fechamento.py:1242,1283,1586–1594`, `app/ponto/calculador/regras.py:426`, `app/ponto/tests/test_dia_causa_c.py:301–308`.

Produtor atual dessa condição ausente pelos caminhos demonstrados acima. Ocorrência em produção [nao verificado].

## 3. Identidade e reaproveitamento de `id`

- As três construções de `PeriodoCalculo` convergem para o laço que registra a identidade. Os overrides trabalham sobre o resultado recebido de `super()`. `app/ponto/motor_calculo_v2.py:3180,3328,3639,2879,3358,3749`.
- A cópia de trabalho é de batidas. As listas ordenadas, a composição de fatias e `periodos_do_resultado` mantêm referências aos períodos originais. `app/ponto/motor_calculo_v2.py:2651,3376–3378`, `app/ponto/services/fechamento.py:429–442`, `app/ponto/calculador/nucleo.py:376–384`.
- O `replace` encontrado no DIFF substitui o contêiner do resultado, mantendo os objetos selecionados e seu mapa. `app/ponto/management/commands/diff_calculador.py:266–299`.

Todos os objetos registrados permanecem referenciados durante a composição e o consumo do mapa. Consequentemente, seus identificadores não podem ser reutilizados nesse intervalo. `app/ponto/motor_calculo_v2.py:2879,2911–2913,3146`, `app/ponto/services/fechamento.py:429–445`.

## 4. Captura, savepoint e completude

A captura exige simultaneamente a classe `RecusaDeProcedencia` e a mensagem exata `sem_dia_da_jornada`. As demais exceções seguem com rollback. `app/ponto/services/fechamento.py:1507–1514`.

A recusa de dia acontece antes da substituição das linhas. O `delete` e o `bulk_create` estão dentro do mesmo `atomic`. Uma falha durante a substituição restaura inclusive as linhas apagadas naquela lavra. `app/ponto/services/dia_pago.py:185,237,249,263,380–382`.

`lavras_completas` recebe a chave `(empresa, colaborador, mes, ano)`, a janela e os feriados, condicionados ao sucesso do motor e do oráculo. A REGEN consome essa informação para publicar `chave_lavrada` e alimentar `lavras_regen`. O evento consulta os insumos para dispensar recálculo redundante. `app/ponto/services/fechamento.py:1576–1581,642–651,2394–2397`, `app/ponto/portas/regen_exportada.py:303–310`.

## 5. `lavras_sem_dia`

| Chamador | Comportamento |
|---|---|
| REGEN | Passa o conjunto e suprime o retrato da chave recusada. `app/ponto/portas/regen_exportada.py:285–299` |
| Evento síncrono | Passa o conjunto quando há `apos_lavra` e suprime o callback. `app/ponto/services/fechamento.py:2355–2371` |
| Evento pós-commit | Mesmo tratamento do callback. `app/ponto/services/fechamento.py:2399–2409` |
| Chamador sem conjunto | Recebe o mensal como processado e a recusa é registrada no log. `app/ponto/services/fechamento.py:1508–1511,1573–1575,1631–1634` |

A tela de recálculo apresenta sucesso pela quantidade processada, sem indicar separadamente a recusa diária. `app/ponto/views.py:1280–1281`.

**FILA 2 — baixa durável de lavra incompleta.** Existe uma porta produtiva que chama o mensal sem `lavras_sem_dia`: `_consumir_recalculo_da_regen`. Ela baixa o pedido quando `lavrados` é positivo. Uma recusa diária com mensal válido satisfaria essa condição, embora a lavra anterior permanecesse intacta. `app/chamados/reconciliador.py:1760–1766`, `app/ponto/services/fechamento.py:1573–1576`.

A porta é alcançada pelo consumidor de eventos de célula, cadastrado no cron. `app/chamados/reconciliador.py:1701`, `app/config/crons.py:429`. A entrada necessária para provocar o defeito continua sem produtor no motor atual, conforme item 2. Ocorrência efetiva [nao verificado].

## 6. Crédito nos dois dias

Pode mudar o valor líquido. Exemplo aritmético com atraso publicado de 30 minutos em D, entrada civil em D+1 e créditos de 15 e 30 minutos, respectivamente. [nao verificado]

- BASE usa 30 minutos de D+1 e deixa atraso líquido zero. `x_1_diff.patch`, hunk de `credito_parcial.py:70`.
- Cura usa 15 minutos de D, deixando 15 minutos líquidos, ou 0,25 h no mensal. `app/ponto/services/credito_parcial.py:72–96`, `app/ponto/services/fechamento.py:1283–1286`.

O teto continua sendo aplicado pelo motor antes do abatimento. Permanecem `min(atraso, crédito do dia)`, a conversão para horas, o arredondamento mensal em duas casas e a lavratura sem arredondamento diário das horas. `app/ponto/motor_calculo_v2.py:3146–3147`, `app/ponto/services/credito_parcial.py:93–96`, `app/ponto/services/fechamento.py:1286`, `app/ponto/services/dia_pago.py:281–285`.

## 7. Competência exportada

Nenhuma nova autorização de escrita identificada.

- A guarda da 09 continua anterior à escrita do mensal e à lavratura diária. `app/ponto/services/fechamento.py:39–45,865–867,1127–1130`.
- O retrato verifica a mesma guarda antes de consultar ou escrever as linhas. `app/ponto/services/dia_pago.py:520–534`.
- O backfill encaminha as exportadas ao retrato. A REGEN ganhou uma condição que impede o retrato após recusa diária. `app/ponto/management/commands/lavrar_dias_pagos.py:106–125`, `app/ponto/portas/regen_exportada.py:297–299`.
- Exportadas fora da guarda já possuem caminho de recálculo com escrita e trilha. O impacto financeiro da troca de dia nessas competências permanece [nao verificado]. `app/ponto/services/fechamento.py:765–775,1396–1439`.

## Portões

O anexo `x_5_provas.txt:2–14` informa controle de 245 testes verde, sete falhas esperadas no RED e zero mutantes vivos entre dez. [nao verificado]

Suíte inteira, DIFF 10/11/12, identidade do gravado em produção e confirmação independente do hash Git [nao verificado]. [nao verificado]

**Veredito da parte 1:** nenhum bloqueio demonstrado. As duas pendências ficam em FILA pela ausência comprovada de produtor atual da cobertura incompleta. `app/ponto/motor_calculo_v2.py:2879,2911–2913`, `app/ponto/services/fechamento.py:429–445`.

## 23/12 05:00 · sessao 430a8e21843c · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e opus verificar diff | onde: app/ponto/tests/test_resolver_passa_na_frente.py:328

### Entrega

- `app/ponto/tests/test_ordem_cadastro_oc1.py:74-78` — corrigida a consulta de `EventoCelula` pelo identificador inteiro.
- `app/ponto/tests/test_resolver_passa_na_frente.py:108-114,178,217,328` — dublês completos e asserção da ordem Empresa → Colaborador.

### Rastro dos campos

Todos os números da primeira coluna referem-se a `app/ponto/tests/test_ordem_cadastro_oc1.py`.

| Chamada | Autoridade dos campos |
|---|---|
| 46-47 — Empresa | `app/colaboradores/models.py:41-46` |
| 48 — Praca | `app/colaboradores/models.py:178-180` |
| 49-52 — TipoEscala | `app/escala/models.py:46-52,116,169,192` |
| 58-59 — CelulaDia | `app/escala/models.py:1839-1859` |
| 62 — Posto | `app/colaboradores/models.py:220-230` |
| 64-66 — Colaborador | `app/colaboradores/models.py:319-324,351,369` |
| 67-68 — EscalaColaborador | `app/escala/models.py:1008-1013` |
| 76 — filtro CelulaDia | `app/escala/models.py:1839` |
| 77 — filtro EventoCelula | `app/escala/models.py:2020` |
| 81 — filtro LogAuditoria | `app/core/models.py:296` |
| 84 — registrar ExportacaoDominio | `app/folha/models.py:77-86,174-187` |
| 88-90 — Ausencia | `app/ponto/models.py:748-755,782,814-819` |
| 199 — filtro FolgaDia | `app/escala/models.py:1743-1746` |
| 210 — filtro Ausencia | `app/ponto/models.py:748-755,814` |
| 214-215 — filtro e atualização Colaborador | `app/colaboradores/models.py:321` |
| 45,63 — User | Gerenciador do Django importado na linha 7. Fonte na cópia [nao verificado]. |

Assinaturas conferidas em `app/ponto/portas/celula.py:689,870,1173`, `app/ponto/services/veredito_celula.py:494`, `app/chamados/services/validacao.py:708`, `app/ponto/services/fechamento.py:654` e `app/ponto/management/commands/gerar_celulas.py:73`.

Auxiliares reutilizados conferidos em `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:99`, `app/ponto/tests/test_o10d_permuta_reciproca.py:81` e `app/escala/tests/test_folga_alcanca_o_dia.py:40,57,60,79,345`.

### Execução sem banco

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_resolver_passa_na_frente \
  ponto.tests.test_resolver_f1a \
  chamados.tests.test_fio_k6_sem_banco \
  ponto.tests.test_saida_noturna_c48_sem_banco
```

**75 testes passaram**, incluindo os três consumidores do dublê. Asserções anteriores preservadas. [nao verificado]

### RED e mutantes

- Item 1 — vermelho de `x_2` na consulta incompatível com `app/escala/models.py:2020`.
- Item 2 — vermelho de `x_2` reproduzido pela ausência de `get_autocommit`, exigido em `app/ponto/services/veredito_celula.py:514`.
- Item 3 — testados dois mutantes em memória, antecipando a trava do Colaborador e retirando a trava inicial da Empresa. Ambos derrubaram `self.assertEqual(self.travas[:2], ...)` em `app/ponto/tests/test_resolver_passa_na_frente.py:328`.

Execução com banco e certificação RED-CERTO [nao verificado].

## 23/12 04:57 · sessao 55598530df48 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: construtor | onde: app/escala/folgas.py:262-284

A BASE já eliminou parte das inversões enumeradas em `x_1`. Permanecem ciclos entre escritores de vínculo, calendário, fotografia de folgas e regenerações em lote. A cura cabe nas raízes transacionais existentes. `app/escala/folgas.py:262-284,806-851`, `app/escala/services/cadastro_tipo.py:342-384`, `app/colaboradores/services/vinculo.py:198-367`.

## 1. CHAMADORES

**Legenda:** E = Empresa, C = Colaborador, V = EscalaColaborador, D = CelulaDia, F = FolgaDia, P = Posto. E e C são travados por `FOR NO KEY UPDATE`. `app/folha/export.py:601-621`, `app/chamados/models.py:3239-3307`.

As configurações examinadas de produção e SaaS não declaram `ATOMIC_REQUESTS`. As fronteiras abaixo são os atomics encontrados no código. Configuração efetiva do processo de produção [nao verificado]. `app/config/settings/prod.py:9-18`, `app/config/settings/saas.py:83-92`.

### 1.1. Cadastro futuro — três funções públicas

| Função | Chamadores diretos e comportamento |
|---|---|
| `alcance_celulas_geradas` | Vigia, somente leitura, em `app/ponto/services/vigia_cadastro_futuro.py:44`. Leitura por feriado em `app/ponto/services/cadastro_futuro.py:82`. Escrita futura trava D em `app/ponto/services/cadastro_futuro.py:54-57`. Sincronização de calendário trava V antes de chamar o alcance com trava em `app/escala/folgas.py:848-851`. |
| `regenerar_futuras_do_cadastro` | Signals de vínculo em `app/escala/signals.py:81,132`. Template em `app/escala/services/cadastro_tipo.py:372`. Folgas em `app/escala/folgas.py:464,486,597,898`. Vínculo em `app/colaboradores/services/vinculo.py:364,753,841,1012,1059,1134`. Correção retroativa em `app/colaboradores/management/commands/corrigir_escala_retroativa.py:243`. Feriado em `app/ponto/services/cadastro_futuro.py:95`. |
| `regenerar_futuras_por_feriado` | `post_save` e `post_delete` de Feriado. Agrupa células por geradora e percorre os grupos dentro da transação herdada. Pode alcançar várias empresas. `app/core/signals.py:28-43`, `app/ponto/services/cadastro_futuro.py:70-97`. |

**Distinção decisiva:** `regenerar_futuras_do_cadastro` seleciona exclusivamente D posteriores a hoje e chama a regeneração com `estender_horizonte=False`. Isso, por si só, não ativa `tem_cobranca`, cuja aquisição E → C exige alcance até hoje ou rejulgamento passado. `app/ponto/services/cadastro_futuro.py:24-34,52-67`, `app/ponto/portas/celula.py:267-298`.

Existe aquisição tardia de C pela marcação de cobrança órfã, inclusive sem filtro explícito de data passada. A existência de cobrança viva futura apta a esse ramo em produção está [nao verificado]. `app/ponto/portas/celula.py:386-391`, `app/ponto/management/commands/gerar_celulas.py:232-265`, `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-540`.

### 1.2. Folgas — raízes transacionais

| Raiz | Árvore, ordem atual e alcance |
|---|---|
| Plano individual e lote | Views atômicas → `_travar_correcao` → `lancar_folga`, `alterar_folga`, `aplicar_folgas_em_lote` → `_foto_do_dia`, `_relavrar_folgas_corrigidas`, `concluir_folgas_corrigidas`. E por PK → C por PK → V → F/D. Individual de uma E, lote de várias. `app/escala/views_plano_folgas.py:115-124,134-175,181-252`, `app/escala/folgas.py:491-653,1004-1054`. |
| Declaração avulsa | View IA → intake → `_escrever_folga` → `lancar_folga`. Uma E por ato. Já adquire E e C na entrada autônoma. `app/core/views_ia.py:154-162,770-795`, `app/core/intake.py:78`, `app/ponto/services/declarar_dia.py:203-221`. |
| Declaração pela pergunta | `_aceitar_a_folga` → `trava_na_ordem` → declaração. Uma E. Raiz entregue à fatia 1. `app/chamados/services/validacao.py:589-599`, `app/ponto/services/declarar_dia.py:203-221`. |
| Fotografia mensal comum | `gerar_foto_folgas` → trava V → `_gerar_foto_folgas_no_ato` → F → `relavrar_celulas_da_foto` → E/C condicionais. Chamadores `executar_vinculo` e calendário em lote. Uma E por chamada, várias no lote. `app/escala/folgas.py:251-358,479-487`, `app/colaboradores/services/vinculo.py:180-199`, `app/escala/views.py:642-655`. |
| Fotografia aditiva | Command `lavrar_foto_folgas` → `gerar_foto_folgas(aditiva=True)` → E → C → V → F/D. Uma E por transação de vínculo/mês. `app/escala/management/commands/lavrar_foto_folgas.py:161-167`, `app/escala/folgas.py:262-306`. |
| Aplicação de calendário por tipo | `aplicar_folga_calendario` abre atomic da coleção → `trocar_calendario_de_folga` → fotografia de dois meses → relavra. V antes de E/C. Pode alcançar várias E. `app/escala/views.py:611-655`, `app/colaboradores/services/vinculo.py:478-556`. |
| Edição do calendário | `editar_folga_calendario` → `salvar_calendario_de_folga`, atomic → grava calendário → `sincronizar_foto_futura_do_calendario`. V (`FOR UPDATE`) → todas D futuras do C → F → regeneração. Vínculos percorridos por `-data_inicio`. Pode alcançar toda a frota. `app/escala/views.py:551,591`, `app/escala/folgas.py:799-899`, `app/escala/models.py:1147-1150`. |
| Reparentamento | Signal de vínculo → `reparentar_folgas_do_colaborador` → `reparentar_folga`. Também command `reparentar_folgas`. Atualiza F antes da relavra, que pode pedir E/C. Uma E por pessoa. `app/escala/signals.py:189-211`, `app/escala/folgas.py:699-771`, `app/escala/management/commands/reparentar_folgas.py:20-34`. |
| Criação de calendário | Wizard → `criar_calendario_de_folga`, atomic próprio. Grava calendário e tamanhos, zero E de colaboradores alcançadas nesse ato. `app/escala/views_wizard.py:140-192`, `app/escala/folgas.py:903-920`. |

### 1.3. Gravação de vínculo

| Raiz | Ordem e universo |
|---|---|
| `executar_vinculo` | Atomic externo. Fecha/absorve vigências, grava V e regenera. O aceite pode pedir C posteriormente. Uma E. `app/colaboradores/services/vinculo.py:198-367,416-429`. |
| `encerrar_vinculo` | Atomic próprio → grava V → signals de vigência e folga. Uma E. `app/colaboradores/services/vinculo.py:917-944`. |
| `fechar_vigencia` e `reabrir_vigencia_impossivel` | UPDATE em V → alcance e trava D futuras. Uma E nos chamadores examinados. `app/colaboradores/services/vinculo.py:731-764,820-844`. |
| `absorver_vigencias_posteriores` | Atualiza V. Uma E por colaborador. Sem aquisição tardia demonstrada isoladamente. `app/colaboradores/services/vinculo.py:847-913`. |
| `trocar_calendario_de_folga` | No ramo humano, E → C → V, releitura da empresa e relavra. No ramo de lote, V antes da fotografia. `app/colaboradores/services/vinculo.py:478-556`. |
| `marcar_trabalha_em_feriado` | Atomic → V → regeneração passada e futura. E/C podem ser adquiridos tarde. Uma E. `app/colaboradores/services/vinculo.py:959-1018`. |
| Recusa do aceite de escala | Atomic de `acao_responder_escala` → `reverter_para_snapshot` → V → D → transição do chamado, que pede C. Uma E. `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`, `app/chamados/services/fecho_runtime.py:181-187`. |
| Desligamento | Atomic → coleção C por PK → entidades do fio → fechamento de V e regeneração futura. Pode alcançar várias E pelos donos do repasse. `app/colaboradores/services/desligamento.py:156-183,230-232`, `app/colaboradores/services/vinculo.py:946-956`. |
| ESCALA-AUTO | Atomic de aplicação/desfazimento → V → D. Desfazimento também tem aquisição explícita de todos os V por PK antes de D. Uma E. `app/escala/services/escala_auto_executor.py:101-114,144-151`, `app/colaboradores/services/vinculo.py:1203-1248`. |
| Correção retroativa | Command → criação/correção de V → regeneração passada e futura. Sem atomic externo abrangendo toda a sequência demonstrado. Uma E por caso. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-245`, `app/colaboradores/services/vinculo.py:1065-1082`. |
| Régua | `gravar_regua` atualiza os campos próprios de V. Sem signal pelo UPDATE. Uma E por vínculo. `app/colaboradores/services/vinculo.py:1149-1182`, `app/escala/regua_defesa.py:728-765`. |

**Subida até as entradas de produção:**

- `executar_vinculo` recebe tela de vínculo, proposta da lista, troca pelo chat e command de fase. `app/colaboradores/views.py:477-527`, `app/escala/views.py:675-741`, `app/escala/regua_defesa.py:283-329`, `app/colaboradores/services/troca_pelo_chat.py:64-75`, `app/ponto/management/commands/censo_fase_12x36.py:401-428`.
- Encerramento recebe a remoção pela tela de escala e o command de vínculos de desligados. `app/escala/views.py:491-504`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:33-60`.
- Correção de vigência recebe o command que chama reabertura, fechamento e absorção em passos separados. `app/escala/management/commands/corrigir_vinculo_vigencia.py:86-120`.
- Desligamento recebe tela e command de efetivação de agendados. `app/colaboradores/views.py:1623`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`.
- ESCALA-AUTO recebe o command de ajuste/desfazimento. `app/escala/management/commands/ajustar_escalas_auto.py:39,95`.
- Recusa de aceite recebe a view de chamados. `app/chamados/views.py:499`, `app/chamados/services/acoes_chamado.py:129-157`.

Os signals são descendentes do `save` de vínculo. Vigência e âncora regeneram, âncora também remove motivo de disputa podendo adquirir C, e nascimento/vigência reparentam folgas. A aquisição precisa anteceder o `save` no escritor. `app/escala/signals.py:18-83,86-134,158-211`, `app/chamados/models.py:2516-2523`.

O admin de EscalaColaborador é somente leitura. O admin de template tem escritor próprio. `app/escala/admin.py:24-49`, `app/core/admin.py:53-65`.

### 1.4. Template, transferência e três caminhos

| Raiz | Ordem atual e empresas |
|---|---|
| Template pelo wizard/limbo | `salvar_tipo`, atomic → grava template → regenera histórico pela ordem de C, adquirindo E sucessivamente → futuras por ordem dos vínculos. Várias E. `app/escala/views_wizard.py:98-108`, `app/chamados/services/limbo_folgas.py:66-84`, `app/escala/services/cadastro_tipo.py:142-143,309-373`. |
| Template pelo admin | `save_model` → `salvar_tipo_no_admin`, atomic → template → regenerações futuras na ordem padrão de V. Várias E. Atomic adicional do framework admin [nao verificado]. `app/escala/admin.py:24-28`, `app/escala/services/cadastro_tipo.py:362-384`. |
| Transferência/edição de empresa | View → `salvar_inteiro` → atomic da guarda → C → save. Até duas E, origem e destino. `app/colaboradores/views.py:1481-1514,1540-1578`, `app/colaboradores/services/colaborador.py:72-91,152-162`. |
| Feriado do posto | Command → `aplicar_marca` → atomic de propagação P → V → regeneração E/C. Uma pessoa por transação de propagação. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:104-124`, `app/colaboradores/services/feriado_do_posto.py:325-374`, `app/colaboradores/services/vinculo.py:959-1018`. |
| Sincronização de feriado administrativo | Command → `marcar_trabalha_em_feriado`. Atomic por V, uma E. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:40-74`. |
| Município do posto | Formulário/backfill → `atualizar_posto` ou `definir_municipio_posto`, atomic → UPDATE de P → `reavaliar_pela_troca_de_municipio` → regenerações por C. Pode alcançar várias E, pois o vínculo aponta para P e a empresa pertence a C. `app/colaboradores/views.py:978`, `app/colaboradores/management/commands/backfill_municipio_posto.py:87-93`, `app/colaboradores/services/estrutura.py:66-107`, `app/colaboradores/services/vinculo.py:1052-1061`, `app/escala/models.py:1007-1009`, `app/colaboradores/models.py:321`. |
| Calendário de feriados | Formulário atômico, importação atômica em lote e exclusão pela view → signals → `regenerar_futuras_por_feriado`. D por geradora, várias E. Atomic implícito da exclusão ORM [nao verificado na cópia]. `app/core/views_config.py:40-95,126-167,185-201`, `app/core/signals.py:28-43`, `app/ponto/services/cadastro_futuro.py:70-97`. |

### 1.5. Crons e comandos regeneradores

| Entrada | Fronteira e ordem |
|---|---|
| `gerar_celulas` | Atomic da frota → `_regenerar_hoje_existentes` por C → E/C condicionais → `gerar_celulas_periodo`. Pode adquirir E2 antes de E1. `app/ponto/management/commands/gerar_celulas.py:303-325,337-353`, `app/ponto/portas/celula.py:286-298,1465-1545`. |
| `lavrar_foto_folgas` | Uma transação por V/mês, pela fotografia aditiva. Já ordenado. `app/escala/management/commands/lavrar_foto_folgas.py:163-167`, `app/escala/folgas.py:262-285`. |
| `marcar_abandono_provisorio` | Atomic do command, todas E por PK antes do laço C. Par de ciclo próprio [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:22-23,41-79,104-112`. |
| `termometro_regua` | Grava régua e fotografia da lista, sem regeneração nesse percurso. `app/escala/management/commands/termometro_regua.py:35-48,92-95`, `app/escala/regua_defesa.py:728-765`, `app/escala/services/regua_na_lista.py:42-54`. |

Os crons de fotografia e geração são de frota, às 05:47 e 05:50, com dependência declarada. `app/config/crons.py:466-467,2024-2033`.

Outras entradas localizadas:

- `materializar_passivo_validado` → atomic por pessoa/competência → C e fio → plantio → `regenerar_em_exportada`. Pode pedir E depois de C. `app/chamados/management/commands/materializar_passivo_validado.py:67-84`, `app/chamados/services/passivo_validado.py:431-449,541-551`, `app/ponto/portas/regen_exportada.py:271-287`.
- `curar_residuo_bug115` e Resolver chamam `gerar_celulas_periodo`. O primeiro é avulso, o segundo pertence à fatia 1. `app/ponto/management/commands/curar_residuo_bug115.py:133-146`, `app/ponto/services/veredito_celula.py:514-522,634-637`.
- `aplicar_col900` opera por dia. `diff_col900` usa atomic de ensaio com rollback envolvendo várias empresas. `app/ponto/management/commands/aplicar_col900.py:173-203,227-241`, `app/ponto/management/commands/diff_col900.py:59-79`, `app/ponto/services/diff_frota.py:72-96`.

## 2. JA FAZ — retirar da construção

| Raiz ou ramo | Prova da ordem |
|---|---|
| Plano de folgas, individual e lote | E → C → V → F/D. `app/escala/views_plano_folgas.py:115-124,134-252`. |
| Cron de fotografia aditiva | E → C → V, com releitura da empresa e divergência. `app/escala/folgas.py:262-306`, `app/escala/management/commands/lavrar_foto_folgas.py:163-167`. |
| Troca individual de calendário, humana | E → C → V, com releitura. `app/colaboradores/views.py:261-262`, `app/colaboradores/services/vinculo.py:489-525`. |
| Declaração avulsa autônoma | E → C antes da folga. `app/ponto/services/declarar_dia.py:203-221`. |
| Restauração exata do previsto | E → C → fechamento mensal. `app/ponto/portas/regen_exportada.py:146-159`. |

A ordem do Plano está demonstrada. A certificação integral da corrida de mudança de titularidade permanece [nao verificado]. `app/escala/views_plano_folgas.py:115-124`.

## 3. CICLO REAL — pares demonstráveis pelo código

São contraexemplos estruturais com estados iniciais a montar no RED. A execução concorrente e a ocorrência em produção estão [nao verificado].

| Raiz A | Porta B que fecha o ciclo | Condição do contraexemplo |
|---|---|---|
| **C1. Executor de vínculo, encerramento, fotografia comum, calendário aplicado em lote e marca de feriado**. V → pede E/C. | Plano ou troca humana de calendário. E → C → pede V. | Mesmo vínculo com regeneração de passado/hoje e cobrança viva. `app/colaboradores/services/vinculo.py:198-367,933-937,959-1018`, `app/escala/folgas.py:262-356,479-487`, `app/escala/views.py:642-655`, `app/ponto/portas/celula.py:286-298`, `app/escala/views_plano_folgas.py:115-124`. |
| **C2. Recusa do aceite**. V → D → pede C. | Plano. E → C → pede V. | Snapshot e confirmação concorrentes da mesma pessoa. `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`, `app/escala/views_plano_folgas.py:115-124`. |
| **C3. Template histórico, cron de células, lote de calendário e município**. E2 → C correspondente → pede E1. | Plano em lote. E1 → pede E2. | Duas empresas, com ordem de aquisição do primeiro laço inversa à dos PKs de E. `app/escala/services/cadastro_tipo.py:342-359`, `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`, `app/escala/views.py:642-655`, `app/colaboradores/services/vinculo.py:1052-1061`, `app/escala/views_plano_folgas.py:119-124`. |
| **C4. Feriado e propagação futura de template**. D2 → pede D1. | Plano em lote. D1 → pede D2. | Ordenar as duas pessoas inversamente pela chave usada no lote futuro e pelo PK de V do Plano. Independe de cobrança futura. `app/ponto/services/cadastro_futuro.py:53-67,82-96`, `app/escala/models.py:1147-1150,1991-1995`, `app/escala/services/cadastro_tipo.py:362-384`, `app/escala/views_plano_folgas.py:214-252`, `app/escala/folgas.py:595-598`. |
| **C5. Edição de calendário**. V novo → D futuras → pede V antigo. | Fechamento/reabertura de V antigo. V antigo → pede D futura. | Dois vínculos da mesma pessoa e do mesmo calendário. A sincronização trava todas as D alcançadas antes de filtrar cobertura. `app/escala/folgas.py:828-851`, `app/escala/models.py:1147-1150`, `app/colaboradores/services/vinculo.py:731-756,820-844`. |
| **C6. Desfazimento ESCALA-AUTO**. V antigo → pede V novo por PK. | Edição de calendário. V novo → pede V antigo pela data de início. | O ajuste herdou o calendário. `app/colaboradores/services/vinculo.py:1211-1218,1231-1238`, `app/escala/folgas.py:828-848`, `app/escala/models.py:1147-1150`. |
| **C7. Reparentamento**. Atualiza F → pede E durante relavra. | Plano. E → C → V → pede a linha/chave única de F. | Folga migrada para o destino onde o Plano tenta materializar a mesma data. `app/escala/folgas.py:741-753,480-487,548-562`, `app/escala/models.py:1761`, `app/escala/views_plano_folgas.py:115-124`. |
| **C8. Passivo validado**. C → fio → regeneração → pede E. | Plano. E → pede C. | Par exportado com regeneração que alcança cobrança viva. `app/chamados/services/passivo_validado.py:431-449,547-551`, `app/chamados/services/materializacao.py:2421-2428`, `app/ponto/portas/regen_exportada.py:271-287`, `app/ponto/portas/celula.py:286-298`. |

O C5 também alcança o fechamento efetuado pelo ESCALA-AUTO e pelo desligamento. Este último já adquire C antes de V, de modo que a serialização por C na edição do calendário elimina esse par com o desligamento. `app/colaboradores/services/vinculo.py:946-956,1209-1218`, `app/colaboradores/services/desligamento.py:156-183,230-232`.

Há um segundo contraexemplo para a edição de calendário. V travado com `FOR UPDATE` → D, contra `editar_dia` que trava D e altera sua FK para V. Exige D inicialmente com outra geradora ou sem geradora. A confirmação desta corrida FK no banco está [nao verificado]. `app/escala/folgas.py:848-851`, `app/ponto/portas/celula.py:780,794-801`, `app/escala/models.py:1850-1854`.

### Saldo

- **Transferência de empresa, B2.** A ordem incompleta existe, mas não encontrei aquisição de E posterior a C que feche o ciclo. O signal examinado usa `on_commit`. A trava de E é `NO KEY UPDATE`, compatível com a referência FK. Continua a dívida de titularidade e releitura. `app/colaboradores/services/colaborador.py:72-91,152-162`, `app/chamados/signals.py:302-314`, `app/folha/export.py:614-615`, `app/colaboradores/models.py:321`.
- **Abandono, B5.** Falta certificar a releitura integral do universo. Par de ciclo próprio [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-112`.
- **Correção retroativa avulsa.** Dívida de atomicidade do ato inteiro. Retenção simultânea de V seguida de aquisição reversa durante todo o command [nao verificado]. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-245`.
- **Absorção isolada, régua e criação de calendário.** Par demonstrado [nao verificado]. `app/colaboradores/services/vinculo.py:847-913,1149-1182`, `app/escala/folgas.py:903-920`.
- **Comandos avulsos e instrumentos de DIFF.** `diff_col900` admite inversão multiempresa no ensaio. Sua concorrência efetiva com escritores de produção está [nao verificado]. `app/ponto/mana

[truncado em 20000 de 32939 caracteres]

## 23/12 04:55 · sessao 48c2d0f13736 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e avaliar os dubles externos | onde: app/ponto/tests/test_resolver_passa_na_frente.py:169

### Entrega

- `app/ponto/tests/test_cadastro_futuro_sem_banco.py:338,465-489` — autocommit verdadeiro, autoridades simuladas e lista única exigindo Empresa antes do Colaborador.
- `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:24,82,195` — autocommit falso e `travar_entrega.assert_not_called()`. Asserções anteriores preservadas.

### RED e mutantes

Os dois casos isolados passaram. Na BASE, ambos falharam por `AttributeError` em `app/ponto/portas/celula.py:738`.

- M2 — antecipar a trava do Colaborador inverte a lista e derruba a asserção em `app/ponto/tests/test_cadastro_futuro_sem_banco.py:484`.
- M5 — tornar incondicional a guarda da trava da Empresa derruba a asserção em `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:195`.

### Censo externo

Dublê sem `get_autocommit` em `app/ponto/tests/test_resolver_passa_na_frente.py:169`, também utilizado por:

- `app/ponto/tests/test_resolver_f1a.py:64,796`
- `app/chamados/tests/test_fio_k6_sem_banco.py:15,88`
- `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:18,208`

Alcançam a validação com `somente_pergunta=True`, que dispensa a consulta ao autocommit:

- `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:173,183,243`
- `app/ponto/tests/test_resolver_f1a_grade.py:115,259`

Execução dos casos externos e certificação da suíte [nao verificado]. [nao verificado]

## 23/12 04:53 · sessao e09ba6db4e71 · - · - · origem=Ronald (tmux)

**Crons e sinais — achados da BASE**

- `gerar_celulas` abre atomic de frota, percorre colaboradores por PK e pode adquirir Empresas em ordem inversa. Ciclo com o plano de folgas, que adquire todas as Empresas por PK antes dos colaboradores. Antecipar as travas no atomic do command. `app/ponto/management/commands/gerar_celulas.py:316-325,345-353`, `app/ponto/portas/celula.py:286-298`, `app/escala/views_plano_folgas.py:119-124`.
- `lavrar_foto_folgas` **já faz**. Chama `gerar_foto_folgas(aditiva=True)` por vínculo/mês, com Empresa → Colaborador → vínculo e releitura da empresa e divergência. Excluir o cron da fatia. `app/escala/management/commands/lavrar_foto_folgas.py:163-167`, `app/escala/folgas.py:251-306`.
- Os dois crons são de frota, às 05:47 e 05:50, com dependência declarada. `app/config/crons.py:21,29-38,466-467,2024-2033`.
- `termometro_regua` grava exclusivamente os campos da régua por vínculo, com `update()` sem signals, e a fotografia da lista. Sem regeneração. `app/escala/management/commands/termometro_regua.py:35-48,92-95`, `app/escala/regua_defesa.py:728-765`, `app/colaboradores/services/vinculo.py:1167-1182`, `app/escala/services/regua_na_lista.py:42-54`.
- Abandono e sincronização de feriados são comandos sob ordem, fora do pipeline. Abandono já trava Empresas por PK, percorre colaboradores por PK, mas não relê todo o universo sob trava. Par de ciclo específico [nao verificado]. `app/config/crons.py:825,1519-1521`, `app/ponto/management/commands/marcar_abandono_provisorio.py:41-79,104-112`.

**Três caminhos**

- Feriado do posto → `aplicar_marca`, por vínculo num atomic → `marcar_trabalha_em_feriado`, que escreve vínculo antes da regeneração de passado/hoje, podendo pedir Empresa e Colaborador. Ciclo V → E/C contra plano E → C → V. Também alcançado por `sincronizar_feriado_admin`, cujo service abre o atomic por vínculo. `app/colaboradores/services/feriado_do_posto.py:364-372`, `app/colaboradores/services/vinculo.py:959-1015`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:40-47,70-74`, `app/escala/views_plano_folgas.py:119-124`.
- Município → formulário do posto ou backfill → atomic `atualizar_posto`/`definir_municipio_posto` → grava Posto → regenera sucessivos vínculos pelo PK do colaborador. Possível E2 → E1 contra plano E1 → E2 se houver vínculos de empresas diferentes no mesmo posto. Ocorrência desse universo em produção [nao verificado]. `app/colaboradores/views.py:978`, `app/colaboradores/management/commands/backfill_municipio_posto.py:87-93`, `app/colaboradores/services/estrutura.py:66-107`, `app/colaboradores/services/vinculo.py:1052-1061`.
- Signal de feriado → `form_feriado` atomic, importação atomic por lote, exclusão pela view → post-save/delete → futuras de todas as empresas. `app/core/views_config.py:39-44,65-95,126-152,184-204`, `app/core/signals.py:28-43`, `app/ponto/services/cadastro_futuro.py:70-97`. Futuras normalmente não pedem trava E/C da lavra (`app/ponto/portas/celula.py:286-298`), mas cobrança órfã pode adquirir C após célula. `app/ponto/portas/celula.py:367-391`, `app/ponto/management/commands/gerar_celulas.py:250-265`, `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-540`. Par inverso `editar_dia` C → célula. `app/ponto/portas/celula.py:754-780`. Existência de cobrança futura viva em produção [nao verificado].

**Outras entradas**

- Signals de vigência e âncora regeneram passado/hoje e futuro após save; o da âncora também revalida Disputa, e o de vigência/nascimento reparenta folgas. A cura sobe ao escritor do vínculo. `app/escala/signals.py:18-83,86-134,158-211`. Admin de vínculo somente leitura; admin de template delega ao service. `app/escala/admin.py:24-49`, `app/core/admin.py:53-65`.
- `gerar_celulas_periodo` é atomic e chamado pelo cron, Resolver e cura avulsa de BUG115. Resolver pertence à fatia 1. Cura avulsa gera antes de julgar em outro ato, sem ciclo comprovado. `app/ponto/portas/celula.py:1465-1545`, `app/ponto/services/veredito_celula.py:514-522,634-637`, `app/ponto/management/commands/curar_residuo_bug115.py:133-146`, `app/config/crons.py:1571-1572`.
- `regenerar_em_exportada` difere de `restaurar_previsto_exato`, que já trava E → C → mensal. O único chamador de produto localizado é o comando avulso `materializar_passivo_validado`, cujo atomic por par começa C → Disputa → Chamado → Pergunta, planta e regenera, podendo então pedir E. Par inverso plano E → C. A cura pode ficar na raiz `passivo_validado.py:431`, evitando os arquivos da DIA causa C. `app/ponto/portas/regen_exportada.py:146-159,271-287`, `app/chamados/services/passivo_validado.py:431-449,541-551`, `app/chamados/services/materializacao.py:2421-2428`, `app/config/crons.py:950-955`.
- `aplicar_col900` usa a porta de regeneração/reversão por dia, sem atomic externo. `diff_col900` usa o ensaio com rollback, num atomic de múltiplas empresas na ordem recebida, sujeito ao mesmo ciclo condicional multiempresa do cron. Comandos avulsos, saldo de instrumento. `app/ponto/management/commands/aplicar_col900.py:173-203,227-241`, `app/ponto/management/commands/diff_col900.py:59-79`, `app/ponto/services/diff_frota.py:72-96`, `app/config/crons.py:1004-1013,1062-1068`.

**Afeta.** Histórico de produção registra zero deadlocks nos 30 dias até 05/11. Existe RED de deadlock do Posto em teste, cuja correção já usa `no_key=True`. Há medida de espera de trava em sombra para batidas (0,2% em 68 batidas sem concorrência), e registro de `log_lock_waits` desligado no estudo das batidas lentas de 15/16 dezembro. Incidência efetiva dos ciclos desta fatia [nao verificado]. `app/docs/RELATO-ARQUIVO.md:55435`, `app/docs/RELATO.md:16408,2712,13995`, `app/colaboradores/services/feriado_do_posto.py:321-326,365-372`.

Leitura exclusivamente em cópia. Uma solicitação de janela `celula.py:1314-1448` excedeu 120 linhas, com saída truncada antes do limite. Nenhum arquivo gravado.

## 23/12 04:52 · sessao 5a4ba96d3be6 · - · - · origem=Ronald (tmux)

**Recorte recomendado da família vínculo**

- `executar_vinculo`, `encerrar_vinculo`, `marcar_trabalha_em_feriado` e a recusa do aceite possuem ciclos estruturais demonstráveis com a troca individual de calendário ou o Plano de Folgas. Antecipar Empresa e Colaborador nas respectivas transações externas. `app/colaboradores/services/vinculo.py:198-367,489-503,933-936,959-1018,1116-1137`, `app/chamados/services/acoes_chamado.py:144-157`, `app/escala/views_plano_folgas.py:115-124`.
- A troca individual de calendário já segue Empresa → Colaborador → vínculo, com releitura. O lote continua escrevendo vínculo antes da regeneração. `app/colaboradores/views.py:261-262`, `app/colaboradores/services/vinculo.py:489-525`, `app/escala/views.py:625-655`.
- O suplemento futuro ordinário seleciona estritamente datas posteriores a hoje. A aquisição Empresa → Colaborador condicionada à cobrança histórica não alcança automaticamente esses dias. `app/ponto/services/cadastro_futuro.py:24,52-67`, `app/ponto/portas/celula.py:267-297`.
- A transferência de empresa permanece saldo de serialização e releitura. Trava Colaborador e grava cadastro. O signal examinado agenda seu efeito após commit. Empresa utiliza `FOR NO KEY UPDATE`, compatível com a trava de referência da FK. Ciclo Empresa × Colaborador efetivamente produzido pela transferência [nao verificado]. `app/colaboradores/views.py:1481,1509-1514,1556-1578`, `app/colaboradores/services/colaborador.py:72-91,152-162`, `app/chamados/signals.py:302-314`, `app/colaboradores/models.py:321`, `app/folha/export.py:614-615`.
- A correção retroativa pelo comando escreve em autocommit, sem transação externa demonstrada que retenha o vínculo durante toda a regeneração. Saldo de atomicidade. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:53-164,195-245`.
- Nenhuma alteração realizada. Execução concorrente e ocorrência em produção [nao verificado].

O censo completo dos chamadores, sinais, comandos, administração, pares de portas e saldos foi encaminhado ao agente principal.

## 23/12 04:52 · sessao ba1659065955 · - · - · origem=Ronald (tmux)

**Achados para a fatia 2**

- Fotos mensais não aditivas: vínculo → Empresa/Colaborador em relavra passada com cobrança viva. O Plano confirma Empresa → Colaborador → vínculo, fechando o ciclo. `app/escala/folgas.py:262-284,330-356,480-487`, `app/ponto/portas/celula.py:285-298`, `app/escala/views_plano_folgas.py:115-124`.
- Propagação histórica de template: Empresas adquiridas sucessivamente na ordem dos colaboradores, potencialmente inversa à ordem do Plano em lote. `app/escala/services/cadastro_tipo.py:142,310-359`, `app/escala/views_plano_folgas.py:115-124`.
- Lotes futuros de feriado e template: células agrupadas em ordens diferentes do Plano. Dois colaboradores com ordenações inversas permitem a espera D1 → D2 versus D2 → D1. `app/ponto/services/cadastro_futuro.py:53-67,82-96`, `app/escala/models.py:1147-1150,1991-1995`, `app/escala/services/cadastro_tipo.py:369-384`, `app/escala/views_plano_folgas.py:214-252`, `app/escala/folgas.py:595-598`.
- Calendário editado: vínculo `FOR UPDATE` → célula versus edição da célula → FK do novo vínculo. O RED precisa de célula cuja geradora anterior seja outra ou nula. `app/escala/folgas.py:806-851`, `app/ponto/portas/celula.py:780,796-801`, `app/escala/models.py:1850-1854`, `app/escala/migrations/0030_celuladia.py:28`. O mecanismo FK `KEY SHARE` versus `FOR UPDATE` tem precedente em `app/docs/RELATO.md:16387-16388`. A execução concorrente desta variante está [nao verificado].
- Reparentamento: atualização da FolgaDia → Empresa durante relavra passada. O Plano pode segurar Empresa e esperar pela chave única da folga migrada ao tentar criá-la. `app/escala/folgas.py:741-753,480-487,548-562`, `app/escala/models.py:1761`, `app/escala/views_plano_folgas.py:115-124`.

**Já fazem**

- Plano individual e lote. `app/escala/views_plano_folgas.py:115-124,134-175,181-252`.
- Cron de fotografia aditiva, uma empresa por unidade atômica. `app/escala/management/commands/lavrar_foto_folgas.py:161-167`, `app/escala/folgas.py:262-285`.
- Alteração individual do calendário por ato humano. `app/colaboradores/views.py:261-262`, `app/colaboradores/services/vinculo.py:489-556`.
- Declaração avulsa de folga, quando abre sua transação. A declaração pela pergunta pertence à fatia 1. `app/ponto/services/declarar_dia.py:203-221`, `app/chamados/services/validacao.py:589-599`.

O cadastro exclusivamente futuro não aciona por si o ramo `tem_cobranca`. O marcador de cobrança órfã pode adquirir Colaborador posteriormente, mas a existência de cobrança viva futura apta a esse caminho está [nao verificado]. `app/ponto/services/cadastro_futuro.py:23,53-67`, `app/ponto/portas/celula.py:285-298,391`, `app/ponto/management/commands/gerar_celulas.py:232-266`, `app/chamados/services/contexto.py:82-105`, `app/chamados/models.py:529-539`.

Nenhum arquivo alterado. Os RED concorrentes descritos estão [nao verificado].

## 23/12 04:51 · sessao ca4865210af3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED/verde e mutantes | onde: app/ponto/tests/test_dia_causa_c.py:47

### Entrega

- `app/ponto/tests/test_dia_causa_c.py:47` — base `turno_partido`. As variantes C5, C6, C9 e C17 passam pelo `save()` validado. Todas as asserções e chamadas `_confere` permanecem idênticas à BASE.
- `app/ponto/tests/test_resolver_f1a.py:754` — acrescentado `lavras_sem_dia=set()`.
- `app/folha/tests/_inventario_c3_mutantes.py:519` — carregadas as duas dependências de `_dia_de`.
- `app/ponto/tests/ramo2b_c2u_mutantes.py:17` — atualizado o teste renomeado e substituído o mutante superado.

### Rastro dos cadastros

| Create | Validações e motivo da aceitação |
|---|---|
| Empresa, teste `:38` | CNPJ com 14 dígitos, normalizado pelo `save()`. Corte 21 válido. `app/colaboradores/models.py:40,172`, `app/core/identifiers.py:46`, `app/ponto/janelas.py:63`. |
| Praça, teste `:41` | Campos textuais e defaults aceitos pela escrita ORM. `app/colaboradores/models.py:177`. |
| Posto, teste `:40` | FKs previamente criadas. Receiver de reativação retorna em `created=True`, geofence fica em `on_commit`. `app/colaboradores/models.py:219,230`, `app/colaboradores/signals.py:58`, `app/ponto/signals.py:330,346`. |
| Colaborador, teste `:42` | CPF normalizado para 11 dígitos. Matrícula gerada dentro de transação. Isenção falsa encerra o receiver. `app/colaboradores/models.py:294,319,415,427`, `app/core/identifiers.py:24`, `app/chamados/signals.py:304`. |
| TipoEscala, teste `:46` | Código explícito, nível zero, modo duração derivado, campos tipados e escolhas válidas. Ciclo 5x2, jornada bruta 480 min, intervalo declarado 60 min e piso 60 min. Base aceita a virada. Sem pai, HPD ou segunda pausa. `app/escala/models.py:46,109,162,356,370,386,594,680,734,782,837,899,934`, `app/ponto/juiz_batida.py:155`. |
| EscalaColaborador, teste `:50,66` | FKs existentes, inícios distintos, fim nulo nos creates. Vínculo anterior termina em D, novo começa em D+1. Os receivers de vigência e âncora retornam em criação; invalidam previsto, consultam folgas e recompõem o núcleo defensivamente. `app/escala/models.py:1007,1151,1185`, `app/escala/signals.py:18,54,111,137,162,189`, `app/ponto/signals.py:65,84`. |
| TipoEscala de `_troca`, teste `:62` | Comercial diurno 08–11 em C8 e 06–11 em C9. Pisos respectivos de 0 e 15 min, duração declarada de 60 min. Mesmas validações do cadastro principal. `app/escala/models.py:6,356,370,782,934`. |
| Células, teste `:69,172` | Chave colaborador/data única, geradoras existentes, origem válida, DNA serializável. Trabalho/folga responde pela célula; marcos recorrem ao tipo quando ausentes no DNA. `app/escala/models.py:1241,1271,1839,1855,1994`. |
| Ausência, teste `:56` | Declaração aprovada, minutos positivos, um dia, sem fim declarado. `save()` carimba aprovação e preserva minutos. Unicidade por colaborador/tipo/dia. Cartório defensivo e consumidor pós-commit. `app/ponto/models.py:675,766,842,883,892,908`, `app/ponto/signals.py:97,179,314`. |
| Feriado, teste `:188` | Data válida, abrangência nacional, campos territoriais vazios permitidos. Unicidade territorial/data. Regeneração retorna porque 10/12 antecede o relógio congelado em 23/01. `app/core/models.py:5,28`, `app/core/signals.py:14,28`, `app/ponto/services/cadastro_futuro.py:78`, `app/chamados/signals.py:358`. |

As variantes também atravessam o piso legal. C5 tem 720/60 min, C6 tem 780/300 min com pausa dentro do turno, C9 tem 240 min e piso zero, C17 tem 480/60 min (`app/ponto/tests/test_dia_causa_c.py:164,180,213,288`, `app/escala/models.py:6,594,660`).

O mapa publicado continua alimentado pelas mesmas identidades e datas, com fatias por vigência e corte 21 preservados (`app/ponto/tests/test_dia_causa_c.py:86,194,203`, `app/ponto/services/fechamento.py:280,440`, `app/ponto/janelas.py:22`).

### RED e mutantes

- **1.** Vermelho observado em x_2, `test_dia_causa_c.py:46`, pela recusa de `comercial` em `app/escala/models.py:372`.
- **3.** Na BASE, cai `test_resolver_f1a.py:754` pela expectativa incompleta da chamada (`app/ponto/services/fechamento.py:2355`).
- **4.** Na BASE, `_dia_de` levanta `NameError` ao alcançar `app/ponto/services/dia_pago.py:117`. Os mutantes de folga continuam visando a asserção de rubricas em `app/ponto/tests/test_inventario_escala.py:173,346`.
- **5.** Na BASE, o carregamento do teste em `ramo2b_c2u_mutantes.py:44` usa nome inexistente. O novo mutante troca `return None` por `continue` na guarda de `app/folha/porta_export.py:349`. A medição perde o motivo declarado e deve cair em `app/ponto/tests/test_ramo2b_c2u_export.py:32`.

**Conferência estática:** sintaxe AST dos quatro arquivos, preservação dos esperados e `git diff --check` conferidos. Execução dos testes, unicidade efetiva no banco e morte dos mutantes [nao verificado]. [nao verificado]

## 23/12 04:48 · sessao 7eafc2c295c4 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: vermelho | proximo: sessao ajustar os dubles externos, executar RED-CERTO e mutantes, encaminhar ao verificador | onde: app/ponto/tests/test_cadastro_futuro_sem_banco.py:338

LEI-AKITA: origem=portas escritoras, testemunha=travar_entrega e trava_na_ordem, RED=R1-R7, quem-mais-le=censo O-2, juizes novos=0, padrao=escritor unico (`app/docs/GLOSSARIO.md:12`).

### Cura entregue

- Edição avulsa adquire Empresa, Colaborador e reconsulta a entrega. `app/ponto/portas/celula.py:738-784`.
- Troca e permuta adquirem todas as Empresas por PK antes dos Colaboradores e conferem a titularidade relida. `app/ponto/portas/celula.py:930-950,1226-1255`.
- Aceite de folga adquire Empresa antes da primeira trava do plantio. Se a resposta virar aceite de folga durante a aquisição, devolve recusa explícita para reapresentação. `app/chamados/services/validacao.py:763-829`.
- Resolver adquire Empresa também nos atos ordinários que abrem transação. `app/ponto/services/veredito_celula.py:514-532`.

A declaração avulsa de folga e o Resolver de horário já cumpriam a ordem na BASE. `app/ponto/services/declarar_dia.py:208-219`, `app/ponto/services/veredito_celula.py:273-280`.

### Censo O-2

| Chamador | Classificação |
|---|---|
| `app/ponto/views.py:3737` | Edição avulsa, abre transação. |
| `app/escala/folgas.py:578` | Interna ao Plano de Folgas, com travas anteriores em `app/escala/views_plano_folgas.py:115-124,154,214`. |
| `app/ponto/portas/celula.py:972` | Edição interna à troca. |
| `app/ponto/portas/celula.py:899` | Entrada pública da troca. Nenhum chamador produtivo encontrado pelo censo textual. |
| `app/ponto/portas/celula.py:1310` | Troca interna à permuta. |

Chamadas dinâmicas [nao verificado].

### RED-CERTO e controles

Arquivo novo `app/ponto/tests/test_ordem_cadastro_oc1.py`, escrito antes da cura.

| Caso | Linha | Resultado esperado na BASE |
|---|---:|---|
| R1 | 148 | Escreve após resposta velha. |
| R2 | 157 | Colaborador primeiro. |
| R3 | 164 | Faltam as duas Empresas antes dos Colaboradores. |
| R4 | 173 | Mesmo defeito na permuta, preservada a recusa por CNPJ. |
| R5 | 187 | Plantio trava Colaborador primeiro. |
| R6 | 199 | Resolver ordinário trava Colaborador primeiro. |
| R7 | 210 | Aceita empresa alterada durante a espera. |
| K1 | 255 | Verde, edição interna ao Plano. | [nao verificado]
| K3 | 220 | Verde, repetição idempotente. | [nao verificado]
| K4 | 229 | Verde, rollback integral e rabo ausente. | [nao verificado]

Execução dos casos na BASE e na cura [nao verificado]. Concorrência implementada com `TransactionTestCase`, duas conexões, eventos e limite de 15 segundos. `app/ponto/tests/test_ordem_cadastro_oc1.py:108-145`.

K2 preservado no código. A tentativa de execução de c29/c30 encontrou `ModuleNotFoundError: django.db`. Resultado funcional [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:1497-1508`.

### Pendências constatadas

Dois dublês externos falharam por ausência de `get_autocommit`:

- `app/ponto/tests/test_cadastro_futuro_sem_banco.py:338,476` — representar a transação avulsa e suas autoridades de trava.
- `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:22,184` — representar a transação externa do Plano.

Ambos ficaram pendentes conforme o limite de arquivos autorizado.

AST dos quatro arquivos alterados e `git diff --check` passaram. Tetos de consultas, RED funcional, controles verdes e morte dos mutantes [nao verificado].

### Mutantes para execução pela sessão

**M1 — R1, resposta velha.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -737,2 +737,4 @@
     _emp_id = _empresa_do_colab(_cid)
+    if not ato_humano and not apesar_da_lavra:
+        _exp = _competencias_exportadas(_emp_id, colaborador_id=_cid)
     abre_transacao = transaction.get_autocommit()
@@ -756,3 +758,2 @@
         if not ato_humano and not apesar_da_lavra:
-            _exp = _competencias_exportadas(_emp_id, colaborador_id=_cid)
             if any(a <= dia <= z for a, z, _m, _a in _exp):
```

**M2 — R2, R5 e R6, inversão Empresa × Colaborador.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -739,2 +739,3 @@
     with transaction.atomic():
+        PerguntaDisputa.trava_na_ordem(_cid)
         # Plano de Folgas e atos compostos já chegam com as travas (ou escritas) do ato maior.
@@ -743,6 +744,5 @@
             from folha.export import entregas_travadas, travar_entrega
-            if _emp_id is not None and _emp_id not in entregas_travadas() and not colaboradores_travados():
+            if _emp_id is not None and _emp_id not in entregas_travadas():
                 travar_entrega(_emp_id)
         # A mesma ordem da confirmação do Plano. A edição e a conferência do DIFF se serializam por colaborador.
-        PerguntaDisputa.trava_na_ordem(_cid)
         if abre_transacao or ato_humano:
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -765,2 +765,3 @@
     with transaction.atomic(), ExitStack() as escopo_do_plantio:
+        irmas_confirmadas = travar_o_ato_do_plantio(perg.disputa.colaborador_id, [perg])
         # O aceite declara folga dentro deste ato. A Empresa vem antes da trava do plantio.
@@ -773,3 +774,2 @@
         # leem a resposta, o dia e as batidas depois dessa reconferência.
-        irmas_confirmadas = travar_o_ato_do_plantio(perg.disputa.colaborador_id, [perg])
         perg.refresh_from_db()
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -516,2 +516,4 @@
     with transaction.atomic():
+        from chamados.models import PerguntaDisputa as _PD_ordem
+        _PD_ordem.trava_do_colaborador(colaborador.pk)
         if abre_transacao or ato_humano:
@@ -519,3 +521,3 @@
             from folha.export import entregas_travadas, travar_entrega
-            if empresa_id is not None and empresa_id not in entregas_travadas() and not colaboradores_travados():
+            if empresa_id is not None and empresa_id not in entregas_travadas():
                 travar_entrega(empresa_id)
@@ -524,4 +526,2 @@
             from ponto.services.fechamento import _so_a_data, competencia_do_fato, motivo_que_barra_ato_humano
-        from chamados.models import PerguntaDisputa as _PD_ordem
-        _PD_ordem.trava_do_colaborador(colaborador.pk)
         # Uma resposta pode ter sido gravada enquanto o Resolver esperava a trava.
```

**M3 — R3 e R4, Empresas na ordem dos Colaboradores.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -932,3 +932,3 @@
                 empresas = {cid: _empresa_do_colab(cid) for cid in sorted(set(_donos))}
-                for empresa_id in sorted(set(empresas.values()) - {None}):
+                for empresa_id in (e for e in dict.fromkeys(empresas.values()) if e is not None):
                     travar_entrega(empresa_id)
@@ -1228,3 +1228,3 @@
                 empresas = {cid: _empresa_do_colab(cid) for cid in sorted(_donos)}
-                for empresa_id in sorted(set(empresas.values()) - {None}):
+                for empresa_id in (e for e in dict.fromkeys(empresas.values()) if e is not None):
                     travar_entrega(empresa_id)
```

**M4 — R7, retirada da releitura.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -747,10 +747,2 @@
         PerguntaDisputa.trava_na_ordem(_cid)
-        if abre_transacao or ato_humano:
-            from chamados.services.trava_do_colaborador import empresa_relida_na_instancia
-            empresa_relida_na_instancia(colaborador, 'editar_dia')
-            if colaborador.empresa_id != _emp_id:
-                if barrados is not None:
-                    barrados.append({'dias': 1, 'de': dia, 'ate': dia,
-                                     'texto': 'A empresa do colaborador mudou. Recarregue o dia.'})
-                return 'mudou'
         if not ato_humano and not apesar_da_lavra:
```

**M5 — K1, aquisição tardia pela porta interna.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -740,6 +740,6 @@
         # Plano de Folgas e atos compostos já chegam com as travas (ou escritas) do ato maior.
-        if abre_transacao or ato_humano:
+        if True:
             from chamados.services.trava_do_colaborador import colaboradores_travados
             from folha.export import entregas_travadas, travar_entrega
-            if _emp_id is not None and _emp_id not in entregas_travadas() and not colaboradores_travados():
+            if _emp_id is not None:
                 travar_entrega(_emp_id)
```

Os cinco patches de mutação foram preparados para a sessão. Morte por asserção [nao verificado].

## 23/12 04:46 · sessao cf389e8ea58b · ABSOLVIDA-PELA-FOLGA · leitura · origem=Code

RESUMO: achado | proximo: pergunta | onde: CLAUDE.md:263

### 1. Contagem de 22/12

Ordem dos campos conferida em `x_2_sonda.py.txt:183-202`. Contagem dos colabs por identificador distinto, dentro da competência do turno.

| Competência | Deslocadas / colabs | Defeito / colabs | Defeito entregue / colabs | Defeito aberto / colabs | Fonte x_1 |
|---|---:|---:|---:|---:|---|
| 07/2026 | 27 / 22 | 0 / 0 | 0 / 0 | 0 / 0 | :1-14 |
| 08/2026 | 109 / 54 | 14 / 12 | 6 / 6 | 8 / 6 | :15-43 |
| 09/2026 | 52 / 38 | 20 / 17 | 20 / 17 | 0 / 0 | :44-92,94 |
| 10/2026 | 61 / 35 | 15 / 15 | 0 / 0 | 15 / 15 | :93,95-148,150 |
| 11/2026 | 42 / 30 | 19 / 18 | 0 / 0 | 19 / 18 | :149,151-185 |
| 12/2026 | 18 / 10 | 3 / 3 | 0 / 0 | 3 / 3 | :186-202 |
| **Total global** | **309 / 127** | **71 / 54** | **26 / 22** | **45 / 38** | :1-202 |

**71 defeitos**, dos quais 26 entregues e 45 fora de competência entregue. `x_1_deslocadas.txt:1-202`.

### 2. Lista das absolvidas sem resposta

Para todas as perguntas abaixo, dia gravado e dia do turno **[nao verificado]**. A impressão suprimiu as datas individuais. A diferença comprovada é de um dia. `x_2_sonda.py.txt:196,229`.

**Turno hoje aberto — 71 perguntas**

- **08/2026 — entregue não:** 23252/col072, 3533/col110, 6055/col165, 9782/col094, 3686/col134, 5715/col134, 7642/col134, 9189/col127. `x_1_deslocadas.txt:15,23-24`.
- **08/2026 — entregue sim:** 23261/col499, 25262/col634, 35287/col865, 37081/col296, 9192/col344, 10104/col891. `x_1_deslocadas.txt:27-30,43`.
- **09/2026 — entregue sim:** 20900/col649, 21229/col425, 22275/col272, 22514/col747, 22518/col820, 23025/col067, 23344/col888, 25187/col499, 25561/col499, 25567/col820, 25832/col475, 26113/col332, 26178/col612, 26344/col331, 26346/col673, 26717/col331, 32655/col110, 33624/col241, 15980/col072, 16271/col478. `x_1_deslocadas.txt:44-92`.
- **10/2026 — entregue não:** 34753/col165, 36109/col938, 36061/col863, 38296/col396, 38608/col121, 38600/col841, 39002/col347, 39409/col960, 40234/col331, 42053/col340, 42809/col467, 44515/col451, 45740/col599, 55068/col496, 46463/col516. `x_1_deslocadas.txt:95-150`.
- **11/2026 — entregue não:** 49135/col496, 50394/col999, 50668/col976, 51001/col551, 51402/col490, 51404/col888, 51407/col999, 52139/col516, 52434/col876, 53269/col335, 53628/col407, 53376/col416, 53721/col332, 54170/col297, 54345/col1011, 54473/col612, 54449/col879, 57521/col992, 58977/col300. `x_1_deslocadas.txt:151-185`.
- **12/2026 — entregue não:** 64683/col566, 70089/col1052, 73151/col300. `x_1_deslocadas.txt:188,193,198`.

**Turno hoje fechado — zero defeitos.** `x_1_deslocadas.txt:1-202`.

### 3. Lei viva

- **Entregue:** lista textual ao DP. Alteração do gravado exige aval próprio. `app/docs/CORTES.md:719`, `CLAUDE.md:193-203`.
- **Aberta:** pergunta ressuscitada pertence ao ADMIN, que resolve ou cobra caso a caso. Resposta exige instante e texto. `app/docs/CORTES.md:719`, `app/docs/LEIS.md:153`.
- **ENTRADA-DE-OBRA:** agosto, setembro, outubro e novembro atingem 12, 17, 15 e 18 colabs afetados. O limite de menos de 10 não se cumpre. `x_1_deslocadas.txt:15-185`, `CLAUDE.md:263-272`. Dinheiro errado já exportado e minutos afetados [nao verificado].
- O migrador existente exclui órfãs materializadas. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:169-170`.

### 4. Recomendação — pergunta

Com 71 defeitos, todos de turno aberto, e quatro competências acima do limiar, qual opção seguir? `x_1_deslocadas.txt:15-202`, `CLAUDE.md:263-272`.

- **A)** Encerrar com lista ao DP das 26 entregues e triagem individual pelo ADMIN das 45 abertas.
- **B)** Manter a obra para tratar as 45 abertas e encaminhar as 26 entregues ao DP. Custo do reparo [nao verificado].

## 23/12 04:45 · sessao 9b11a0d0a329 · - · - · origem=Ronald (tmux)

| Competência do turno | Deslocadas / colabs | Defeito / colabs | Entregues / colabs |
|---|---:|---:|---:|
| 07/2026 | 27 / 22 | 0 / 0 | 0 / 0 |
| 08/2026 | 109 / 54 | 14 / 12 | 6 / 6 |
| 09/2026 | 52 / 38 | 20 / 17 | 20 / 17 |
| 10/2026 | 61 / 35 | 15 / 15 | 0 / 0 |
| 11/2026 | 42 / 30 | 19 / 18 | 0 / 0 |
| 12/2026 | 18 / 10 | 3 / 3 | 0 / 0 |

309 deslocadas, 71 defeitos, 26 entregues e 45 fora. Todos os 71 turnos estão abertos. Fonte: x_1_deslocadas.txt:1–202, x_2_sonda.py.txt:183–201.

Os dias exatos são [nao verificado]. O anexo imprime somente pergunta, colab e destino (x_2_sonda.py.txt:229). A diferença é de um dia para todos os defeitos (x_1_deslocadas.txt:15–202).

## 23/12 04:45 · sessao 0ac0c4e0e717 · - · - · origem=Ronald (tmux)

- **Entregue:** pergunta ressuscitada de dia entregue ou pago fora vai à lista textual do DP. `app/docs/CORTES.md:719`.
- **Aberta:** pergunta ressuscitada pertence ao admin, que resolve ou cobra o colaborador pelo botão. `app/docs/CORTES.md:719`.
- **Entrada:** abaixo de 10 colabs e sem dinheiro errado exportado, lista DP ou cadastro. A saída existente prevalece quando resolve o caso. `CLAUDE.md:263-272`.
- **Passivo:** o migrador exclui expressamente `orfao_14h` materializada. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:169-170`. O seletor atual exige materialização nula. `app/chamados/reconciliador.py:798-808`.

Recomendação de perguntar ao Ronald sobre o tratamento do passivo aberto acima do limiar, preservando a lista das entregues. Impacto financeiro [nao verificado].

## 23/12 04:44 · sessao f330c4020e54 · - · - · origem=Ronald (tmux)

71 perguntas com carimbo de absolvição e sem resposta, todas com turno aberto (x_1_deslocadas.txt:15–198).

| Competência | Perguntas | Colabs | Entregues | Colabs entregues |
|---|---:|---:|---:|---:|
| 07/2026 | 0 | 0 | 0 | 0 |
| 08/2026 | 14 | 12 | 6 | 6 |
| 09/2026 | 20 | 17 | 20 | 17 |
| 10/2026 | 15 | 15 | 0 | 0 |
| 11/2026 | 19 | 18 | 0 | 0 |
| 12/2026 | 3 | 3 | 0 | 0 |

Datas individuais gravadas e do turno [nao verificado]. A impressão registra somente o identificador da pergunta, do colab e do destino. Lista completa com referências individuais enviada ao agente principal.

## 23/12 04:43 · sessao 9cf743f5cdf7 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão tratar pendências e certificar RED/verde | onde: app/ponto/tests/test_resolver_f1a.py:754

### Entrega e RED esperado

- `app/ponto/tests/test_o140_furo_lavrado.py:82` — sete lavraturas receberam o mapa dos próprios períodos. Asserções preservadas.
- `app/folha/tests/test_porta_do_export.py:503` — mapa dos dois períodos entregue. Asserções preservadas.
- `app/ponto/tests/test_ramo2b_c2u_export.py:31` — exige ausência de medição e motivo declarado. Na BASE, cai a antiga asserção da lista de divergências. Controle positivo em `:43`.
- `app/ponto/tests/test_juiz_unico_eventos.py:651` — corrigida a comparação de chamadas com `lavras_sem_dia=set()`. Única expectativa que exige essa alteração.

Nos dois primeiros arquivos, a BASE levanta `RecusaDeProcedencia` antes das asserções (`app/ponto/services/dia_pago.py:118`, `:185`).

### Mutantes

- Trocar `return None` por `return []` em `app/folha/porta_export.py:349` deve derrubar a asserção do motivo em `test_ramo2b_c2u_export.py:32`.
- Recusar incondicionalmente a medição deve derrubar o controle positivo em `:43`.

### Achados fora da lista

- `app/ponto/tests/test_resolver_f1a.py:754` — expectativa sem `lavras_sem_dia=set()`.
- `app/folha/tests/_inventario_c3_mutantes.py:519` — ambiente isolado carrega `_dia_de` sem sua nova dependência `sem_dia_da_jornada`.
- `app/ponto/tests/ramo2b_c2u_mutantes.py:17`, `:38` — referência ao teste renomeado e mutante superado pela guarda anterior à leitura da chave.

Sintaxe dos quatro arquivos, preservação das asserções dos itens 1 e `git diff --check` conferidos. Execução dos testes e mutantes [nao verificado]. [nao verificado]

## 23/12 04:43 · sessao 8ae76db79e30 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | bloqueia 14 | fila 11 | proximo: pergunta ao Ronald | onde: bin/registro_job.py:428

## 1. MESMA CLASSE? SIM.

O redesenho da a16 resolveu contraexemplos anteriores, mas conservou três classes de reprovação.

| Classe | a11, conforme x_4 | a15b | a16d |
|---|---|---|---|
| Interferência operacional | B4 — “Ordem da trava e rc 75” | B4 — “A espera do registro altera a ocupação de travas reais” | x_1 B3 — “O titular espera a trava local ANTES de fechar o descritor 8”. `bin/sombra.sh:608-624` |
| Cobertura incorreta | B7 — “Cobertura falsa” | B2 — “A identidade da tentativa continua insuficiente para medir cobertura” | x_3 B1 — “Registro dividido entre raízes”. `bin/volta_intermediaria.sh:43-45,112-117` |
| Verdade do registro | B9 — “RC bruto incorreto” | B7 — “A classe do RC bruto incorreto permanece” | x_1 B4 — “KILL depois do fato final pode deixar verde que o cron não recebeu”. `bin/registro_job.py:548-559` |

Os trechos da a11 constam da transcrição em x_4. O laudo original da a11 está [nao verificado].

**O LAÇO disparou novamente pela classe**, independentemente da redução da quantidade de bloqueios em cada laudo. `CLAUDE.md:222-227`, `app/docs/CORTES.md:901-905`.

## 2. TRIAGEM

O PRINCÍPIO manda bloquear regressão criada pela volta, bug provado por porta de produção e entrega contratual obrigatória incompleta. A dúvida bloqueia. `CLAUDE.md:162-170`.

### Bloqueios consolidados

São 18 apontamentos bloqueantes nos três laudos, consolidados em 14 defeitos. Separei a declaração de opções e a propagação de raiz, que x_2 B8 reuniu.

| Nº | Origem | Triagem pelo PRINCÍPIO |
|---|---|---|
| 1 | x_1 B1, x_2 B8 parcialmente, x_3 B1 | **BLOQUEIA.** A raiz do registro acompanha o módulo carregado. Chamadas entre cópias perdem o filho ou o registram em outro acervo. Produtor real na volta de pouso. `bin/registro_job.py:68-75,473-482`, `bin/volta_intermediaria.sh:43-45,115-117` |
| 2 | x_1 B2 | **BLOQUEIA.** O selo C5 disputa o inode global de `/tmp`. Existe caminho de execução pela régua sem o isolamento da bateria de host. Regressão que alcança jobs do cron. `bin/registro_job.py:428-435`, `bin/tests/test_registro_job.sh:1201-1208`, `bin/regua.sh:138-145` |
| 3 | x_1 B3, x_2 B4, x_3 B7 | **BLOQUEIA.** A contenção do registro prolonga a posse operacional da sombra, podendo negar a trava a outro job. `bin/registro_job.py:464-470,491-504,535-580`, `bin/sombra.sh:608-624`, `bin/sombra_trava.sh:26-36` |
| 4 | x_1 B4 | **BLOQUEIA.** O fato final verde antecede a recolha. KILL nessa janela pode produzir registro verde e impedir o `--bloco` do cron. `bin/sombra.sh:608-624`, `bin/registro_job.py:548-559`, `app/config/crons.py:385-387` |
| 5 | x_1 B5, x_2 B10 | **BLOQUEIA.** A reserva durável pode sobreviver à falha da pasta temporária. O recuperador abandona esse titular permanentemente. Recuperação obrigatória incompleta. `bin/registro_job.py:372-374,469-482,526-531` |
| 6 | x_2 B3 | **BLOQUEIA.** O aviso síncrono pode esperar por um pipe cheio depois do orçamento. Viola o prazo obrigatório pelas portas reais. `bin/registro_job.py:33-65,387-401`, `bin/acorda.py:273-283` |
| 7 | x_2 B7 | **BLOQUEIA.** A volta pode declarar decisão e evidência sem execução da etapa. Também permanece decisão anterior durante a preparação de nova tentativa de pista. `bin/volta_intermediaria.sh:79-83,144-162`, `bin/suite.sh:469,696-724` |
| 8 | x_2 B8 parcialmente | **BLOQUEIA.** `--volta-intermediaria` efetivamente muda a execução do selo, mas falta na declaração da bateria. `bin/suite_impacto.py:302-304`, `bin/suite_impacto_host.sh:35-38,75-77` |
| 9 | x_2 B11 | **BLOQUEIA.** Os arquivos auxiliares podem consumir o espaço necessário ao canal original de RC da suite. Regressão de diagnóstico sob ENOSPC. `bin/suite.sh:219-230,977-981,1014-1023` |
| 10 | x_3 B2 | **BLOQUEIA.** A volta em cópia pode produzir log válido que a própria medida classifica como descoberto. `bin/volta_intermediaria.sh:160-162`, `bin/registro_job.py:758-762` |
| 11 | x_3 B3 | **BLOQUEIA.** Existe rastro independente de tentativa perdida que a medida ignora. Produtor real no cron. `app/config/crons.py:385-387`, `bin/sombra_trava.sh:26-32`, `bin/registro_job.py:733-793` |
| 12 | x_3 B4 | **BLOQUEIA.** A medida compartilha um prazo de 1,8 s entre recuperação e varredura integral do acervo. R10 retira esse prazo na prova de volume. Entrega obrigatória sem prova sob crescimento. `bin/registro_job.py:795-838`, `bin/tests/test_registro_job.sh:338-352` |
| 13 | x_3 B5 | **BLOQUEIA.** O parser pode emitir argumento inválido antes da sanitização. O diagnóstico do interpretador também escapa à proteção do módulo. Violação do contrato D2. `bin/registro_job.py:851-854,892-893`, `bin/suite_impacto_host.sh:18-24` |
| 14 | x_3 B6 | **BLOQUEIA.** R22 pode reprovar código correto ao observar o arquivo de RC antes de seu conteúdo. Regressão introduzida no selo que participa da bateria. `bin/tests/test_registro_job.sh:862-884`, `bin/suite_impacto_host.sh:80-94` |

### Fila

Conservo os onze saldos dos verificadores. A materialização dos defeitos condicionais abaixo por produtor de produção está [nao verificado].

| Origem | Saldo |
|---|---|
| x_1 F1 | Colisão de UUID no transporte local. `bin/registro_job.py:464-482` |
| x_1 F2 | Prova permissiva de morte sob falha excepcional de `/proc`. `bin/registro_job.py:128-143` |
| x_1 F3 | Pasta temporária abandonada por KILL. `bin/sombra.sh:591-592`, `bin/registro_job.py:450-459` |
| x_2 F1 | Reutilização do caminho de insumo por outra tentativa. `bin/registro_job.py:738,756-762` |
| x_2 F2 | `comparar` avulso sem instrumentação própria. `bin/simular_folha.sh:139-151` |
| x_2 F3 | Validação permissiva de JSON terminado. `bin/registro_job.py:207-224` |
| x_3 F1 | Reescrita divergente do recibo com mesmo ID. `bin/registro_job.py:744-755` |
| x_3 F2 | Metadados com campos livres. `bin/registro_job.py:233-270` |
| x_3 F3 | Retenção do acervo durável. `bin/retencao_disco.py:385-405` |
| x_3 F4 | Tripwire insuficiente para provar escritor único. `bin/tests/test_registro_job.sh:326-336` |
| x_3 F5 | Protocolo adiado repetido em três scripts. `bin/sombra.sh:571-625`, `bin/simular_folha.sh:61-115`, `bin/diff_janela_he_total.sh:18-72` |

### Quanto afeta

A unidade desta fatia é a tentativa de job. A referência histórica é de 393/942 linhas com causa identificada, aproximadamente 41,72%. A ACORDA tem 1.440 chamadas previstas por dia, representando até 2.880 novos arquivos diários do registro. `app/docs/CORTES.md:803`, `app/config/crons.py:346-347`, `bin/registro_job.py:88-100,184-199`.

Quantidade efetivamente registrada, colaboradores afetados, minutos, dinheiro, falhas reais de produção e ganho de consumo da sessão [nao verificado].

## 3. TETO

**SEM TETO ESCRITO PARA A FATIA A.**

- O aval original concede exceção à moratória de ferramenta e fixa três itens de PRONTO. Não fixa número de voltas da fatia a. `app/docs/CORTES.md:803`.
- O contrato x_6 fixa prazo por operação e janela de três dias para medir efeito, sem fixar apetite em voltas. `x_6_contrato.md:28-32`.
- O BACKLOG registra a construção e as dependências da fatia a, sem teto para ela. `app/docs/BACKLOG.md:3017`.
- O teto de **duas voltas de código** pertence expressamente à fatia b. `app/docs/CORTES.md:1332`.

A fatia chegou à **16ª volta na numeração, a16d**, conforme identificação desta leitura. As a8, a9 e a10 tiveram reprovação por teto de selo, e as a11 e a12 tiveram correções de montagem registradas. `app/docs/CORTES.md:908-909`. O total exato de voltas de código, descontadas repetições por infraestrutura e contadas as subdivisões da a16, está [nao verificado].

O item (5) determina literalmente “sem teto escrito, nao abre”. Outra construção depende de apetite explícito. `CLAUDE.md:277-281`.

## 4. O MENOR CORTE

### 4.1. Retirar somente o registro da chamada herdada

Esse corte é insuficiente para eliminar o transporte adiado.

| Bloqueio x_1 | Resultado |
|---|---|
| B1 — filha de outra raiz | Cai o contraexemplo específico. A filha deixa de procurar o titular. `bin/registro_job.py:473-482` |
| B2 — trava global de `/tmp` | Sobra. O próprio titular ainda adquire `_trava_local`. `bin/registro_job.py:462-470` |
| B3 — posse operacional prolongada | Sobra. O titular ainda chama `fecha-adiado` antes de fechar FD 8. `bin/sombra.sh:608-624` |
| B4 — verde antes do KILL | Sobra. Permanecem fato final e recolha posterior. `bin/registro_job.py:501-504,548-559` |
| B5 — titular durável sem pasta | Sobra. A abertura do titular ainda depende da criação do fato local. `bin/registro_job.py:469-482,526-531` |

### 4.2. Retirar todo o registro automático das três portas da sombra

O menor corte que elimina integralmente a classe do transporte adiado é retirar a instrumentação automática de `sombra.sh`, `simular_folha.sh` e `diff_janela_he_total.sh`, junto com o protocolo temporário. As operações originais dessas portas continuam disponíveis. `bin/sombra.sh:571-625`, `bin/simular_folha.sh:61-115`, `bin/diff_janela_he_total.sh:18-72`.

Nesse recorte:

- Caem os cinco contraexemplos de x_1, x_2 B4 e B10, x_3 B6 e B7. A raiz divergente da suite continua bloqueando. `bin/registro_job.py:428-593`, `bin/tests/test_registro_job.sh:845-892`, `bin/volta_intermediaria.sh:115-117`.
- Sobram **nove bloqueios consolidados** da tabela, números 1, 6, 7, 8, 9, 10, 11, 12 e 13. Os respectivos caminhos permanecem nas portas e na medida citadas na triagem.

**DESCOBERTO por porta tem uma limitação importante.** A trilha `sombra_espera.jsonl` fornece evidência das aquisições da trava, mas uma chamada herdada retorna antes de escrever essa trilha. A medida pode contar rastros comprovados e declarar nominalmente as portas excluídas. A quantidade exata das chamadas herdadas sem rastro é desconhecida. `bin/sombra_trava.sh:17-32`, `bin/registro_job.py:733-838`.

Inventar uma contagem ou instalar outro escritor durante a posse recriaria o problema que motivou o corte. `CLAUDE.md:179-183`, `app/docs/LEIS.md:59-61`.

### 4.3. Qual contrato perde a entrega

- `x_6_contrato.md:7,9,13` exige toda chamada de sombra, inclusive direta, com identidade própria.
- `x_6_contrato.md:10` exige censo fechado e zero DESCOBERTO.
- `x_7_desenho_a16.md:5` exige registro próprio inclusive das chamadas dentro de ocupação alheia.

O corte precisa alterar essas exigências expressamente.

### 4.4. Quem precisa dessa cobertura?

**Fatia b — a função do leitor dispensa os registros da sombra.** `_prova_censo` verifica wrapper vivo da raiz correta, UID, obra, papel e identidade do processo. Seu substituto precisa dos registros do wrapper para responder a essa mesma pergunta. `bin/hook_stop_fila1.py:867-908`, `app/docs/CORTES.md:1329-1330`.

**Orquestrador — precisa do registro e da fatia b pousada.** O aval manda ler o registro, despachar o próximo passo de cada obra e acordar a sessão quando houver decisão dela. A dependência particular de registros individuais de `--conferir`, `foto`, `par` e `diff` está [nao verificado]. `app/docs/CORTES.md:809-813,1333`.

Há um núcleo ainda menor, composto pelo escritor durável, suas transições, identidade, recuperação, entrada `executa` e a futura gravação do wrapper. Ele permitiria construir a prova de espera da fatia b. Retirar também a instrumentação automática de suite, volta, ACORDA e selos de host sacrificaria uma parcela maior do objetivo original. A suficiência desse núcleo para o orquestrador completo está [nao verificado]. `bin/registro_job.py:273-382,610-730`, `app/docs/CORTES.md:803,809-813`.

## 5. DECISÃO DO LAÇO

**Proposta ao Ronald — R, retirar o registro automático da sombra e limitar a fatia a a uma última volta.** O corte preserva o núcleo aproveitável e elimina a origem da classe de interferência recorrente. `CLAUDE.md:162-183,231-233`.

### Escopo exato, condicionado ao aval

| Arquivo | Sai ou fica |
|---|---|
| `bin/registro_job.py:428-593` | Sai o transporte adiado inteiro, sua trava local, pasta, fatos e recolha. Saem também os respectivos ramos da recuperação e da CLI. `:372-374,845-935` |
| `bin/sombra.sh:571-641` | Sai a instrumentação automática, titular e herdada. |
| `bin/simular_folha.sh:61-115,124-164` | Sai a instrumentação automática de foto, par e comparar. |
| `bin/diff_janela_he_total.sh:18-75,88-103` | Sai a instrumentação automática do diff. |
| `bin/registro_job.py:273-425,610-838` | Ficam escritor único, estados, recuperação comum, `executa` e medida. Corrigem-se aviso, segredo, evidência e cobertura. |
| `bin/suite.sh:38-72,219-238,692-724,977-1023` | Fica o registro da suite, com cura da decisão prematura e do transporte auxiliar. |
| `bin/volta_intermediaria.sh:35-45,79-162` | Fica o registro da volta, com raiz, decisão e evidência corretas. |
| `bin/suite_impacto_host.sh:18-38` | Fica o registro da bateria, com declaração completa e aviso seguro. |
| `bin/acorda.py:250-307` | Fica o registro da passagem e o lançamento direto do Bash. |
| `bin/tests/test_registro_job.sh:61-1283` | Selo das regras conservadas e das exclusões autorizadas. |

### Casos vermelhos e mutantes da última volta

Proposta textual, execução [nao verificado].

| Caso | Cobra | Mutante a derrubar |
|---|---|---|
| R21/R22 substitutivos | Sombra direta, herdada, entre raízes e descendente tardio preservam RC e posse, sem transporte adiado. `bin/tests/test_registro_job.sh:780-892` | Reintroduzir a abertura automática da sombra ou desbloqueio explícito de FD 8. |
| R4/R15/R18 | Pipe de aviso cheio, escritor indisponível e prazo vencido preservam a porta. `bin/tests/test_registro_job.sh:108,601,709` | Restaurar `print(..., flush=True)` bloqueante fora do prazo. |
| R17/C4 | Duas raízes sem variável previamente fornecida, raiz comum explícita e opção `--volta-intermediaria` declarada. `bin/tests/test_registro_job.sh:671,1082` | Retirar a propagação da raiz ou a declaração da opção. |
| R11/R20/R24 | Log inexistente, interrupção anterior à decisão e repetição de pista sem decisão herdada. `bin/tests/test_registro_job.sh:444,768,940` | Antecipar a decisão ou conservar a marca da tentativa anterior. |
| R7/R13 | Falha dos auxiliares da suite preserva o canal original, RC e diagnóstico. `bin/tests/test_registro_job.sh:211,509` | Voltar a escrever auxiliares que disputem o espaço indispensável ao `_RCF`. |
| R16/R10 | Log real da volta coberto e rastros disponíveis da sombra publicados como descobertos por porta. `bin/tests/test_registro_job.sh:616,338` | Restaurar a raiz fixa da evidência ou ignorar `sombra_espera.jsonl`. |
| R10 | Prazo ativo, resultado completo no caso normal e cobertura explicitamente indeterminada se a medição não terminar. `bin/tests/test_registro_job.sh:338-352` | Desativar o prazo ou apresentar resultado parcial como censo completo. |
| R8/R19 | Segredo no argumento inválido e diagnóstico de escritor indisponível. `bin/tests/test_registro_job.sh:309,734` | Restaurar diagnóstico cru do parser ou interpretador. |

R1–R20, R23, R24 e C4 conservam as provas pertinentes ao escopo restante. R7, R11 e R12 perdem exclusivamente a exigência de JSON da sombra. Retiram-se C1–C3 e C5–C7, cujos objetos são o protocolo eliminado. Retiram-se seus mutantes correspondentes e os mutantes M21/M22 da publicação adiada, substituídos pelas provas operacionais acima. `bin/tests/test_registro_job.sh:211-305,444-508,780-892,967-1276`.

**Teto proposto: uma volta de código.** Novo bloqueio ao final dessa volta encerra esta tentativa pela saída simples, conforme `CLAUDE.md:277-281`.

### A decisão exige Ronald

O aval literal obriga a peça cuja retirada proponho:

> “todo job da esteira ganha registro proprio e duravel”

Também exige que todo job lançado depois do pouso tenha registro final e causa, e proíbe mudar o fluxo dos jobs. `app/docs/CORTES.md:803`.

O corte posterior acrescenta a condição de a16c com cura do E1, volta e verificador verdes antes do construtor da b. `app/docs/CORTES.md:1330`.

O PRINCÍPIO e MENOS-E-MAIS justificam reduzir o mecanismo. A ENTRADA-DE-OBRA limita o apetite. Nenhuma dessas regras autoriza alterar unilateralmente o universo literal do aval. `CLAUDE.md:162-183,211-213,277-281`, `app/docs/LEIS.md:62,140`.

**Pergunta ao Ronald — qual corte autoriza?**

- **A — R:** retirar a instrumentação automática da sombra, aceitar seus descobertos e perdas sem rastro, redefinir o universo do PRONTO 1 e medir o PRONTO 2 nesse universo reduzido. Uma única volta para os nove bloqueios restantes. Custo: perde-se a identidade e o veredito individual das chamadas automáticas excluídas; preserva-se o caminho para a fatia b. `app/docs/CORTES.md:803,1329-1333`.
- **B — E:** encerrar a tentativa atual sem pouso, usando os avisos e trilhas existentes para a saída do item (3). Custo: perde-se o novo censo por tentativa e a migração da prova de espera. A fatia b e o orquestrador continuam travados pela ordem vigente. A referência de consumo permanece em 276 turnos e 1,208 ponto de cota, sem ganho posterior medido. `CLAUDE.md:272-274`, `app/docs/CORTES.md:809-813,1333`, `app/docs/BACKLOG.md:3017`.

Recomendo **A**, condicionada ao corte literal do Ronald. A próxima construção fica dependente dessa decisão. `CLAUDE.md:219-235`.

Execução dos REDs e mutantes, equivalência com a BASE, efeito em produção e economia efetiva [nao verificado]. Leitura realizada sem criação, edição ou remoção de arquivos.

## 23/12 04:41 · sessao b285984cbbfd · ABSOLVIDA-PELA-FOLGA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: lista | onde: app/chamados/services/disputa_emissao.py:1333

## 1. Nascimentos depois da f21

**Zero perguntas comprovadamente nascidas com dia errado. Quatro candidatas, de três colaboradores, todas na competência 12/2026.** As quatro têm célula de trabalho no dia gravado, permitindo uma cobrança nominal legítima pela regra da seção 6 de `x_1_leitura9.md`. `x_4_nascidas.txt:8,10-12`, `app/chamados/services/disputa_emissao.py:954-987`

| Competência | Erros comprovados | Perguntas candidatas | Colaboradores candidatos |
|---|---:|---:|---:|
| 07/2026 | 0 | 0 | 0 |
| 08/2026 | 0 | 0 | 0 |
| 09/2026 | 0 | 0 | 0 |
| 10/2026 | 0 | 0 | 0 |
| 11/2026 | 0 | 0 | 0 |
| 12/2026 | 0 | 4 | 3 |

Fonte: `x_4_nascidas.txt:2-42`.

A sonda identifica um turno anterior pela coincidência da saída prevista com o dia gravado. Essa coincidência admite outra cobrança legítima. A quantidade real de nascimentos defeituosos permanece [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:109-127`

### Lista das quatro candidatas

| Pergunta | Colaborador | Dia gravado | Dia do turno candidato | Destino no nascimento | Produtor |
|---|---|---|---|---:|---|
| 73899 | col451 | 18/12¹ | 17/12¹ | 46110 | Fábrica ou repasse pela ata [nao verificado] |
| 75256 | col451 | [nao verificado] | Dia gravado − 1 | 46594 | [nao verificado] |
| 75259 | col673 | [nao verificado] | Dia gravado − 1 | 46593 | [nao verificado] |
| 75093 | col369 | [nao verificado] | Dia gravado − 1 | 46554 | [nao verificado] |

Fonte: `x_4_nascidas.txt:8,10-12`. ¹ Datas da leitura anterior, `x_1_leitura9.md`, seção 1, linha 73899. A confirmação dessas datas no nascimento permanece [nao verificado].

A nova sonda imprime a diferença entre os dias, mas omite seus valores absolutos e a origem usada para identificar o turno. `x_2_sonda.py.txt:86-108,176-202`

A pergunta 74709 apresenta diferença zero e turno fechado. Nenhuma das quatro candidatas recebeu o carimbo de absolvição pela célula. `x_4_nascidas.txt:8-12`

## 2. R1 e R3 na árvore atual

**R1 — vermelho pela porta real [nao verificado].**

A fábrica chamada pelo julgamento já retorna sem emitir quando a célula é de folga. Além disso, as entradas pendentes passam individualmente pelo juiz do dia da batida. `app/ponto/services/cartorio.py:1187-1189`, `app/chamados/services/fabrica_da_celula.py:110-113`, `app/chamados/services/disputa_emissao.py:280-303`

Subsiste uma abertura na emissão genérica caso o produtor entregue diretamente 11/12 como dia do fato. A porta aceita a chave MARCO e vincula a célula correspondente. Sua reprodução pelo produtor real de R1 permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:392-398,451-479`, `app/chamados/models.py:3534-3555`

**R3 — vermelho condicional pela porta real.**

O caminho que conserva o risco é:

`criar_disputa_a_partir_de_chamados_orfaos` → `_por_ata` → `_complementar_marcos_faltantes` → `_criar_pergunta_se_couber` → `PerguntaDisputa.abrir`. `app/chamados/services/disputa_emissao.py:1317-1342,978-987,938-948`

Nesse caminho, 18/12 vem da ata. A pergunta nominal de 18/12 é legítima. Se a cobrança efetivamente representar a saída da entrada de 17/12, a chave continua capaz de atravessar a porta como 18/12. O ramo que identifica a batida já consulta T1. `app/chamados/services/disputa_emissao.py:1333-1340,1363-1378`, `app/chamados/services/fio.py:2245-2255`

A execução de R1 e R3, incluindo FK, destino, idempotência e decisão do C6, permanece [nao verificado].

## 3. ENTRADA-DE-OBRA

1. **Já faz?** Parcialmente. A emissão com episódio identificado consulta T1. A emissão por data declarada ainda admite erro de origem. `app/chamados/services/disputa_emissao.py:1363,1394-1409`

2. **Quanto afeta?** Dezembro tem três colaboradores candidatos, abaixo do limite de dez. Os quatro casos pertencem a competência ainda não entregue. Minutos e dinheiro errado já exportado permanecem [nao verificado]. `x_4_nascidas.txt:8,10-12`, `CLAUDE.md:263-269`

3. **Cabe em saída existente?** Sim, lista ao DP para conferir a identidade das quatro cobranças. Confirmado o erro, existe a porta `rechavear_data_evento`, sujeita às guardas de identidade, célula e resolvedora. `CLAUDE.md:270-272`, `app/chamados/services/fio.py:1398-1415,1452-1463`

4. **Depende de juiz em obra viva?** A lista é independente. A causa H trata da supressão de cobrança de turno fechado na virada. Os quatro candidatos têm turno aberto. Existe sobreposição de arquivo registrada entre as obras. `app/chamados/services/disputa_emissao.py:786-814,858-882`, `x_4_nascidas.txt:8,10-12`, `app/docs/RELATO.md:1275`

## 4. Decisão

**Lista ao DP**, com as quatro perguntas da tabela, para conferência do turno efetivamente cobrado. A evidência disponível fica abaixo do limiar da ENTRADA-DE-OBRA e não comprova nova absolvição pela folga. `CLAUDE.md:268-272`, `x_4_nascidas.txt:8,10-12`

Leitura concluída em modo somente leitura.

## 23/12 04:37 · sessao b0cbb84ab0a2 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 5 | proximo: corrigir cobertura, prazo, canal de aviso, ordem de trava e selo | onde: bin/registro_job.py:733

## 6. MEDIDA

As contagens fecham somente sobre os registros legíveis selecionados pela janela:

`verde + CODIGO + AMBIENTE + SUPERADO + SEM CAUSA + sem_final` [nao verificado]

DONO MORTO integra `sem_final` e também DESCOBERTO. Os ilegíveis são contados antes do filtro temporal. Os rastros de uma mesma tentativa podem aparecer várias vezes em DESCOBERTO. Portanto, a soma geral não representa um universo de tentativas distintas. `bin/registro_job.py:795-838`

**B1 — BLOQUEIA — Registro dividido entre raízes.** Na chamada direta da volta com motivo `pouso OBRA`, a volta abre o registro na árvore instalada e executa a suite da candidata. Exporta ID e obra, mas omite `REGISTRO_JOB_RAIZ`. Sem essa variável previamente definida, a suite filha registra na candidata. A medida da árvore instalada perde essa tentativa. `bin/volta_intermediaria.sh:43-45,112-116`, `bin/registro_job.py:68-71,737`

**B2 — BLOQUEIA — Evidência de saída classificada incorretamente.** Uma volta executada numa cópia, com saída absoluta dentro dos próprios `logs/OBRA/` e sem `REGISTRO_JOB_RAIZ`, produz seu `.log` normalmente. O fechamento guarda a referência fixa `bin/volta_intermediaria.sh#decisao`. A medida considera aquela saída descoberta, embora a volta esteja registrada. `bin/volta_intermediaria.sh:143-162`, `bin/registro_job.py:758-762`

**B3 — BLOQUEIA — Perda com rastro independente ignorado.** O cron chama `sombra.sh --refazer`. Se a abertura do registro falhar por contenção da trava local, a operação prossegue e `trancar_sombra` escreve `logs/sombra_espera.jsonl`. A medida ignora essa trilha, apesar de existir um produtor real de tentativas descobertas. `app/config/crons.py:385-386`, `bin/sombra.sh:589-606`, `bin/sombra_trava.sh:26-32`, `bin/registro_job.py:733-793`

**B4 — BLOQUEIA — Medida sem resultado sob crescimento do acervo.** Recuperação, leitura integral dos JSONs, varredura dos logs e cruzamento das trilhas compartilham 1,8 segundo. Ao vencer, a CLI devolve 1 sem publicar medida parcial. O cron da ACORDA gera continuamente registros para esse acervo. R10 desativa precisamente o prazo na prova com 200 tentativas. O volume em que a medida deixa de caber no prazo está [nao verificado]. `bin/registro_job.py:47-65,367-385,795-838,931-935`, `app/config/crons.py:346`, `bin/tests/test_registro_job.sh:338-352`

| Recibo dentro da janela | Classificação |
|---|---|
| Sem `job=` ou vazio | DESCOBERTO |
| ID aberto, ilegível, inexistente ou com evidência de outro caminho | INDETERMINADO |
| ID terminado com evidência do mesmo caminho | Coberto |

`bin/registro_job.py:744-755`

**F1 — FILA — Recibo reescrito com conteúdo divergente.** Um recibo que conserve o ID e o caminho, mas troque `rc=0` por `rc=1`, continua coberto. Também falta conferir o tipo da tentativa associada. R16 prova a reescrita idêntica e o ID de outro caminho. Produtor real dessa reescrita divergente [nao verificado]. `bin/registro_job.py:750-755`, `bin/tests/test_registro_job.sh:616-648`

Os anexos fornecidos não apresentam os recibos reais de hoje necessários para classificá-los individualmente. Quantidades efetivas e incidência dos contraexemplos em produção [nao verificado].

## 7. SEGREDO

**B5 — BLOQUEIA — Diagnóstico anterior à sanitização.** A CLI executa `parse_args()` fora do tratamento que reduz os erros à classe da exceção. Contraexemplo pela entrada de produção `executa`, com `--paralelo=TOKEN-PRIVADO`: o argumento inválido chega ao diagnóstico do parser. As portas também encaminham diretamente ao descritor de aviso o diagnóstico do interpretador quando o módulo está ausente. R18 exige somente que esse aviso tenha conteúdo. `bin/registro_job.py:41-43,851-854,892-893`, `bin/suite_impacto_host.sh:18-24`, `bin/tests/test_registro_job.sh:720-731`

**F2 — FILA — Campos de metadados permissivos.** A árvore pedida entra como caminho relativo, inclusive com componentes livres. O titular adiado guarda o caminho absoluto da trava e o caminho temporário. Esses metadados chegam ao JSON ou fato local por portas reais. A presença efetiva de nome pessoal ou segredo nesses campos está [nao verificado]. `bin/volta_intermediaria.sh:36-44`, `bin/registro_job.py:233-270,450-482`

O comando opaco, no caminho normal de `executa`, vira rótulo fechado e contagem de argumentos. `bin/registro_job.py:610-619`

## 8. CUSTO

| Operação | Acréscimo estrutural |
|---|---|
| Job comum | 2 arquivos persistentes, 3 publicações, 6 `fsync` |
| Titular da sombra | Publicações duráveis e fatos temporários de abertura e fechamento |
| Filho adiado | 2 fatos locais, mais publicação durável na recolha |
| Suite VM | Até 2 arquivos temporários adicionais | [nao verificado]

`bin/registro_job.py:88-100,184-199,273-310,336-342,450-504,559-587`, `bin/colher_rc.py:66-83`, `bin/suite.sh:977-979,1018-1020`

A ACORDA está configurada para uma passagem por minuto. Isso representa até **1.440 jobs e 2.880 arquivos persistentes por dia**, pela ACORDA sozinha. `app/config/crons.py:346-347`

**F3 — FILA — Retenção.** O coletor remove os fatos locais publicados. Os JSONs duráveis e suas travas permanecem. A retenção examinada seleciona arquivos `.log`, deixando esses dois tipos fora. Retenção externa, bytes por dia e tempo efetivo adicional [nao verificado]. `bin/registro_job.py:583-587`, `bin/retencao_disco.py:385-405`

## 9. PÉTREA

O diff apresentado não toca diretamente nenhum dos 12 itens fechados. O selo novo também não contém os nomes pelos quais o juiz reconhece esses itens. `bin/codex_pergunta.sh:345-358`, `bin/tests/test_registro_job.sh:1`

Os três selos restaurados mantêm as seguintes provas na cópia:

| Selo | Prova preservada pela leitura |
|---|---|
| `test_suite_impacto_host_mundo.sh` | Entrega da montagem, RC e SHA da porta candidata. `bin/tests/test_suite_impacto_host_mundo.sh:135-162,651-675` |
| `test_suite_impacto.py` | Seleção da volta e propagação do RC da bateria. `bin/tests/test_suite_impacto.py:668-714` |
| `test_volta_intermediaria_rc.sh` | Precedência do veredito, tradução dos RCs e mutantes do Ruff. `bin/tests/test_volta_intermediaria_rc.sh:115-175` |

Igualdade byte a byte com a main e execução dos três selos nesta recomposição [nao verificado]. A cópia não disponibiliza o histórico Git para comparação independente.

## 10. SELO

O anexo x_5 informa controle verde e mutantes derrubados nas linhagens anteriores. A execução desses resultados no hash desta leitura está [nao verificado]. [nao verificado]

| Caso | Mordida conferida pela leitura |
|---|---|
| R1 | RC bruto e devolvido, inclusive 124 e morte por sinal. `bin/tests/test_registro_job.sh:61` |
| R2 | Exclusividade do ID entre concorrentes. `bin/tests/test_registro_job.sh:76` |
| R3 | Declaração imutável e fechamento divergente. `bin/tests/test_registro_job.sh:86` |
| R4 | Pasta indisponível e flock ocupado. `bin/tests/test_registro_job.sh:108` |
| R5 | Morte comprovada, executor vivo e recuperação pela medida. `bin/tests/test_registro_job.sh:125` |
| R6 | Vínculo parental e ausência de nova tentativa na subporta. `bin/tests/test_registro_job.sh:171` |
| R7 | Ordem, argv, tradução de RC e portas com dublês. `bin/tests/test_registro_job.sh:211` |
| R8 | Segredo sintético no executável e argumento. `bin/tests/test_registro_job.sh:309` |
| R9 | Tripwire textual, insuficiente como prova de escritor único. F4 abaixo. `bin/tests/test_registro_job.sh:326` |
| R10 | Denominador e cobertura. Prazo retirado na prova de volume, B4. `bin/tests/test_registro_job.sh:338` |
| R11 | TERM anterior à decisão. `bin/tests/test_registro_job.sh:444` |
| R12 | Decisão explícita nas saídas verdes. `bin/tests/test_registro_job.sh:456` |
| R13 | Bruto separado do RC final e segunda suite entrando antes da publicação. `bin/tests/test_registro_job.sh:509` |
| R14 | ACORDA com escritor indisponível, com passagem substituída por dublê. `bin/tests/test_registro_job.sh:556` |
| R15 | Ausência de escrita após prazo simulado. `bin/tests/test_registro_job.sh:601` |
| R16 | ID correto, aberto, ilegível, ausente e relance com falha. `bin/tests/test_registro_job.sh:616` |
| R17 | Obra, árvore e cadeia de IDs. A fixture fornece explicitamente a raiz, deixando escapar B1. `bin/tests/test_registro_job.sh:671,694-705` |
| R18 | Igualdade da decisão com escritor ausente e canal separado. `bin/tests/test_registro_job.sh:709` |
| R19 | Exec recusado versus retorno legítimo e causa sem decisão. `bin/tests/test_registro_job.sh:734` |
| R20 | Bruto anterior à tradução e ausência de nascimento. `bin/tests/test_registro_job.sh:768` |
| R21 | Identidades, quantidade de filhos e publicação da sombra. Falta a disputa descrita em B7. `bin/tests/test_registro_job.sh:780` |
| R22 | Descendente com posse retida ou devolvida. Possui corrida, B6. `bin/tests/test_registro_job.sh:845` |
| R23 | Repasse de TERM, INT e HUP mediante marcadores observados. `bin/tests/test_registro_job.sh:897` |
| R24 | Reinício do bruto entre pedidos e conservação dos IDs. `bin/tests/test_registro_job.sh:940` |
| C1 | Abertura tardia após remoção da pasta. `bin/tests/test_registro_job.sh:967` |
| C2 | Filho morto sem fato final. `bin/tests/test_registro_job.sh:1012` |
| C3 | Titular inexistente, pasta alheia e symlink. `bin/tests/test_registro_job.sh:1049` |
| C4 | Variante com três argumentos da volta. `bin/tests/test_registro_job.sh:1082` |
| C5 | Contenção observada dos dois lados e vencimento do prazo. Ainda compartilha a trava global de `/tmp`. `bin/tests/test_registro_job.sh:1093-1209` |
| C6 | Vida incerta preservada. `bin/tests/test_registro_job.sh:1211` |
| C7 | Modo inseguro e UID divergente. `bin/tests/test_registro_job.sh:1242` |

**B6 — BLOQUEIA — R22 pode reprovar código correto.** Na variante `retendo=False`, o filho abre `filho.rc` para escrita depois de já soltar o FD 8. O teste pode observar a existência do arquivo entre a abertura e o `echo`, passar pela condição de espera e encontrar conteúdo vazio na asserção seguinte. C1 utiliza também a condição de conteúdo não vazio. O vermelho desse selo derruba a bateria de host. `bin/tests/test_registro_job.sh:862-884,996-997`, `bin/suite_impacto_host.sh:80-94`

## 12. CLASSES

**B7 — BLOQUEIA — Ordem de trava operacional ainda vulnerável.** `_trava_local` é o flock do próprio `/tmp`. O novo titular conserva essa trava durante reserva e publicação durável. Enquanto isso, outro titular pode estar com a sombra presa e chamar `--conferir`, que precisa da mesma trava local.

Contraexemplo concreto: uma foto já detém a sombra. Outra chamada inicia a reserva de um titular e segura `_trava_local` durante a escrita durável. O `--conferir` da primeira foto espera pela escrita da segunda, prolongando a posse operacional e podendo consumir o prazo de uma terceira chamada. `bin/registro_job.py:428-435,462-482`, `bin/simular_folha.sh:125-128`, `bin/sombra_trava.sh:17-34`

R21 intercepta a aquisição de `_trava` e verifica a posse naquele instante. Seu comentário promete cobrar qualquer publicação durante a posse, mas a prova não cobre essa contenção entre titulares. `bin/tests/test_registro_job.sh:783-787`

C5 também utiliza o inode global de `/tmp`. Duas execuções literais concorrentes podem disputar a trava que C5c deliberadamente conserva até o prazo vencer. A bateria isolada monta seu próprio `/tmp`, mas a entrada avulsa continua sujeita à disputa. `bin/tests/test_registro_job.sh:1197-1209`, `bin/suite_impacto_host.sh:261-263`

**F4 — FILA — Tripwire de segundo escritor insuficiente.** R9 procura a palavra `registro_jobs`. Seu mutante acrescenta um comentário. Um segundo escritor que obtivesse o caminho por `registro_job.pasta()` escaparia dessa busca. Segundo escritor de produção identificado [nao verificado]. `bin/tests/test_registro_job.sh:326-336`, `bin/registro_job.py:74-75`

**F5 — FILA — Derivação paralela.** Sim, o protocolo shell está repetido integralmente nos três scripts. Uma futura correção do fechamento, da pasta adiada ou do descritor 8 precisaria ser replicada. Divergência atual entre essas três implementações [nao verificado]. `bin/sombra.sh:571-625`, `bin/simular_folha.sh:61-115`, `bin/diff_janela_he_total.sh:18-72`

O escritor durável permanece centralizado no módulo, que reutiliza a publicação de `colher_rc`. Os demais juízos de cobertura apresentam B1–B4. `bin/registro_job.py:184-199,227-230,733-838`

Há leitores efetivos no código, `recupera` e `medida`. O primeiro efeito real, a cobertura efetiva em produção e o cumprimento do percentual esperado estão [nao verificado]. `bin/registro_job.py:367,795`

## 23/12 04:37 · sessao 2cf77d209859 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar RED, mutantes, suíte e DIFF 10/11/12 | onde: app/ponto/tests/test_dia_causa_c.py:140

### Cura

- Crédito parcial e DiaPago passam a consumir o mapa publicado pelo motor. `app/ponto/services/credito_parcial.py:72`, `app/ponto/services/dia_pago.py:113`.
- A recusa `sem_dia_da_jornada` preserva o mensal válido e a lavra anterior, utilizando o savepoint existente. A falha técnica mantém o rollback. `app/ponto/services/fechamento.py:1508`, `app/ponto/services/dia_pago.py:380`.
- A sinalização de recusa alcança o evento e a REGEN, preservando a lavra anterior inclusive na passagem pelo retrato. `app/ponto/services/fechamento.py:2370`, `app/ponto/portas/regen_exportada.py:298`.
- Ambas as testemunhas declaram cobertura incompleta. O contador de divergências efetivamente medidas continua sendo cobrado. `app/folha/porta_export.py:108`, `app/folha/porta_export.py:596`, `app/folha/porta_export.py:728`.

**LEI-AKITA** — juízes novos=0, padrão=Single Source of Truth. `app/ponto/services/dia_pago.py:113`.

**Except/fallback novos no diff: 0, esperado no máximo 1.** Reutilizado o bloco de tratamento existente em `app/ponto/services/fechamento.py:1508`.

### RED

Testes escritos antes da cura. A execução Django ficou bloqueada por `ModuleNotFoundError: django.core`, em `app/manage.py:11`.

| Caso | BASE e asserção que deve cair |
|---|---|
| C1 | Líquido 30, esperado 0. `test_dia_causa_c.py:140` |
| C2 | Líquido 0, esperado 30. `test_dia_causa_c.py:145` |
| C3 | Líquido 50, esperado 20. `test_dia_causa_c.py:150` |
| C7 | Líquido 30, esperado 0. `test_dia_causa_c.py:189` [nao verificado] |
| C8 | Líquido 30, esperado 0 na composição A/B. `test_dia_causa_c.py:198` [nao verificado] |
| C12 | Ausência da recusa declarada, cobrada por `assertLogs`, e substituição indevida da lavra anterior. `test_dia_causa_c.py:218` [nao verificado] |
| C13 | Motivo de não medição ausente, cobrado por `assertEqual`. `test_dia_causa_c.py:301` [nao verificado] |

C1–C3 foram observados na execução isolada das funções da BASE e da cura, em memória. A execução integrada permanece [nao verificado].

Controles C4, C5, C6, C9, C14, C15, C16 e C17 escritos em `app/ponto/tests/test_dia_causa_c.py:158`, `:164`, `:177`, `:208`, `:244`, `:253`, `:269`, `:281`. [nao verificado]

### Mutantes para a sessão

| Mutante | Patch | Asserção que deve matar |
|---|---|---|
| M1 | Trocar `_dia_de(p, dia_da_jornada)` por `timezone.localtime(p.entrada).date()` em `credito_parcial.py:79`. | C1/C2, líquido mensal. |
| M2 | Somar `creditos.get(d + timedelta(days=1), 0)` ao crédito de D em `credito_parcial.py:93`. | C2, 30 minutos líquidos. |
| M3 | Acumular o excedente em saldo para o dia seguinte em `credito_parcial.py:91`. | C3, conservação dos 20 minutos. |
| M4 | Trocar `.update(...)` pela atribuição do último mapa em `fechamento.py:441`. | C8, processamento da composição. |
| M5 | Trocar a recusa por `return timezone.localtime(p.entrada).date()` em `dia_pago.py:118`. | C12, recusa e lavra anterior. |
| M6 | Remover o tratamento específico, executando sempre o rollback em `fechamento.py:1510`. | C12, mensal processado. |
| M7 | Substituir a condição da recusa por `True` em `fechamento.py:1510`. | C15, `assertRaises(RuntimeError)`. |
| M8 | Retirar `not recusou_motor` em `fechamento.py:1576`. | C12, `assertNotIn(chave, completas)`. |
| M9 | Retornar `([], None)` ou `[]` na ausência de cobertura em `porta_export.py:109`, `:349`. | C13, contadores de não medição. |

Execução dos nove mutantes pela sessão [nao verificado].

### C-4 e quem mais lê

O motor publica a chave antes de incluir o período. A composição mescla os mapas. Não encontrei produtor atual de período sem chave. `app/ponto/motor_calculo_v2.py:2879`, `:2911`, `:2913`, `:3146`, `app/ponto/services/fechamento.py:441`.

A partição FT exige a chave antes da dobra mensal. A fixture dessa pré-condição está em `app/ponto/tests/test_dia_causa_c.py:292`. Sua execução permanece [nao verificado].

O calculador já consome o mapa e declara ausência de resposta. O retrato lê o gravado e a grade. `app/ponto/calculador/alimentacao.py:399`, `:460`, `app/ponto/services/dia_pago.py:478`.

### Catracas

- Dívida J medida **25 → 23**. `app/ponto/tests/test_contract_no_batida_date.py:406`.
- Censo efetivo A1=6, A2=15, B1=42, B2=163, pareadores=9, derivações=45, ocorrências=95. `app/core/tests/test_medida_turno_do_par.py:38`, `:140`.
- Seis testes estruturais executados em memória com `unittest` passaram, segundo os selos em `app/core/tests/test_medida_turno_do_par.py:523`, `:553` e `app/ponto/tests/test_contract_no_batida_date.py:427`.

### Expectativas invertidas

- `test_o116_lavratura_le_o_dia_do_motor.py:61` — pela C-2, fornecer o mapa é obrigatório.
- `test_o116_lavratura_le_o_dia_do_motor.py:65` — pela L-007/L-085, mapa sem a chave exige recusa declarada.
- Fixtures em `test_dia_pago_soma.py:235`, `:262`, `:280` receberam a identidade publicada. [nao verificado]

### Dublês pendentes fora da lista autorizada

- `app/ponto/tests/test_o140_furo_lavrado.py:81`, `:97`, `:107`, `:157`, `:160`, `:171`, `:175` — fornecer mapa aos períodos sintéticos.
- `app/folha/tests/test_porta_do_export.py:502` — fornecer mapa aos dois períodos.
- `app/ponto/tests/test_ramo2b_c2u_export.py:22` — expectativa civil desmentida pela C-5. Deve exigir cobertura incompleta.
- `app/ponto/tests/test_juiz_unico_eventos.py:653` — atualizar a expectativa da chamada com a saída `lavras_sem_dia`.

### Pendências

Suíte Django, RED integrados, mutantes, contagem efetiva de consultas e DIFF das competências 10, 11 e 12 [nao verificado]. [nao verificado]

A construção está na cópia indicada, aguardando a sessão de certificação. Nenhum commit realizado. [nao verificado]

_6653 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
