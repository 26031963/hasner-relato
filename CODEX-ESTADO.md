# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 01:36** · publicado em **26/12/2026 01:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 01:36 · sessao a37d05295f03 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/chamados/views_resolver.py:157

Construção da parte (e) entregue na cópia, sobre a BASE `8714a7f8825810a4a1eafbe2289054e26c28524f`.

**[r.md — relato completo](/tmp/tmp.8XVkcXZaRv/r.md)**

### O que mudou

| Arquivo | Entrega |
|---|---|
| `resolver_caso.py:214` | Acertos D-0, resposta livre, aviso, anuência e proposta. |
| `views_resolver.py:157` | Endereço do espelho pela competência ou semana. |
| `colaboradores/views.py:2240` | Parâmetro `na_gaveta`. |
| `_resolver_pessoa.html:47` | Mapa, espelho, dia marcado e Resolver dia. |
| `_calendario_grade.html:110` | Chip da ausência e abertura de chamados dentro da gaveta. |
| `_js_resolver.html:70` | Envio pelas portas existentes e releitura do mesmo caso. |
| `geo-colab-map.js:112` | Desenho do GPS com posto, raio, batida, seta e distância. |
| `test_resolver_decide.py:696` | Selos das decisões, espelho, mapa e gestos. |
| `test_calendario_na_gaveta.py:45` | Selos da ficha legada e navegação do espelho. |

### Mutantes para o Code

| Nº | Trecho da cura → mutante | Local |
|---|---|---|
| 1 | `if not porta` → excluir Batida, Escala e Ausência da resposta livre | `resolver_caso.py:252` |
| 2 | `return False` → `return True` na ausência inexistente ou decidida | `resolver_caso.py:139` |
| 3 | Disponibilidade pela porta → disponibilidade pelos atos permitidos | `resolver_caso.py:211` |
| 4 | Aviso único da pergunta pendente → concatenar o aviso antigo | `resolver_caso.py:80` |
| 5 | `anuencia :=` → `motivo :=` | `resolver_caso.py:244` |
| 6 | `ancora_br` → `ancora` | `_resolver_pessoa.html:82` |
| 7 | `modulo_origem != 'ausencia_colab'` → `motivo != 'Ausência'` | `_resolver_pessoa.html:47` |
| 8 | `ato.mesmo_caso` → `ato.rotulo == 'Cobrar'` | `_resolver_pessoa.html:132` |
| 9 | `janela_atual(dia, colab.empresa)` → mês civil | `views_resolver.py:162` |
| 10 | Guarda `ACAO_ABRIR_CALENDARIO` → `True` | `views_resolver.py:158` |
| 11 | HE `modo='semana'` → `modo='competencia'` | `views_resolver.py:160` |
| 12 | `hx-vals="{{ espelho_vals }}"` → apagar atributo | `_resolver_pessoa.html:141` |
| 13 | Leitura de `na_gaveta` → `False` | `colaboradores/views.py:2240` |
| 14 | `chave in casos_gaveta` → `chave` | `_calendario_grade.html:121` |
| 15 | Contorno do dia → remover regra CSS | `_resolver_pessoa.html:143` |
| 16 | `painel?.popoverOrigem \|\| form` → `form` | `_js_resolver.html:72` |
| 17 | `formaction \|\| form.action` → `form.action` | `_js_resolver.html:46` |
| 18 | Interceptação de `form.submit()` → apagar atribuição | `_js_resolver.html:124` |
| 19 | `reler(secao, aviso, true)` → `reler(secao, aviso, false)` | `_js_resolver.html:98` |
| 20 | `google.maps.Polyline` → remover a seta | `geo-colab-map.js:135` |

### Conferências e limites

- Pauta DP ocultada no espelho porque seu painel fica atrás da gaveta. `templates/core/_copiloto.html:19` e `templates/core/_drawer_generico.html:4`.
- As três portas consultadas devolvem mensagem pelo `HX-Trigger`. `core/respostas.py:176`, `ponto/views.py:3683`, `ponto/views.py:3740`, `chamados/views_cobrar.py:363`.
- `git diff --check` e análise sintática dos cinco arquivos Python concluídos. As sondas de navegador e o teste do rótulo do ato foram acrescentados durante a revisão da primeira implementação. A cronologia está registrada no [r.md](/tmp/tmp.8XVkcXZaRv/r.md). [nao verificado]

**RED executado, morte dos mutantes, igualdade do HTML renderizado, suíte e smoke real ficam [nao verificado].** A certificação cabe ao Code e ao verificador. [nao verificado]

## 26/12 01:36 · sessao 7cc1f6279964 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit d80338b29dbedd8e2bc12d61b40f6c6f50b89dfb | proximo: completar o selo de CxR e apresentar as provas de pouso | onde: app/ponto/tests/test_v3_l084_turno_fechado.py:101

## 1. Gabaritos refeitos pela regra

| Caso | Conta independente | Veredito |
|---|---|---|
| S2 pré-assinalada | 420 − 60 = 360 trabalhados. Intra normal 0 + FT 60 = **60**. | Correto. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:299` |
| S2 pausa batida | 420 − 20 = 400 trabalhados. Intra normal 60 − 20 = 40. Somada à FT = **100**. | Correto. `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` |
| col428 | Previsto 720 − 60 = **660**. Pelas marcas HH:MM, 229 + 360 = **589**. Déficit 71. Sem aprovação, abono **0**. | Correto. `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`, `app/ponto/turnos.py:588` |
| col1023 | 8h20min50,412s = **500,8402 min**. Ambas as pontas distam mais de 180 minutos dos marcos. Desconto cadastral zero, crédito conservado. | Correto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/docs/PROMPTS.md:1356` |
| L-084 fechada | 15:30 − 10:30 = **300**. Ambas as pontas distam 210 minutos dos marcos. Desconto cadastral zero. | Correto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:1265`, `app/docs/PROMPTS.md:3996` |
| Controles L-084 | 720 − 60 = **660**. No segundo, 300 + 150 = **450**, antecipada 19:00 − 15:30 = **210**. | Correto. `app/docs/LEIS.md:82`, `app/docs/LEIS.md:118` |

A ressalva do col428 é que o corte citado estabelece a condição de aprovação. Os 589 minutos dependem da convenção HH:MM da grade. Com segundos integrais, seriam aproximadamente 588,0212 minutos. A convenção está documentada em `app/ponto/turnos.py:567` e implementada em `app/ponto/turnos.py:588`.

O contador `abertos=1` do col1023 corresponde à montagem de um único período aberto, cuja contribuição financeira vem do par fechado. `app/ponto/tests/test_v3_col1023_particao_calculador.py:53`, `app/ponto/calculador/periodo.py:661`, `app/docs/PROMPTS.md:1244`

## 2. Achados bloqueantes

### B1. Cadastro x Realidade publicado sem identidade do dia [nao verificado]

**Prova:** o teste L-084 fechado confere os quatro horários da acusação, mas não confere `cxr['dia']`. O teste col1023 tem a mesma omissão. `app/ponto/tests/test_v3_l084_turno_fechado.py:101`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:107`

O problema é concreto. `_ContextoPontualidade` não alimenta `_dia_turno_juiz_calc`, mapa que `aplicar_tolerancia` utiliza para preencher o dia. Pela leitura, a acusação pode sair com `dia=None` e satisfazer todas as asserções atuais, inclusive as do censo. `app/ponto/calculador/regras.py:124`, `app/ponto/motor_calculo_v2.py:2385`, `app/ponto/calculador/periodo.py:839`

O aval determina expressamente que a V3 herde esse campo. O contrato x_1 também exige a identificação pelo dia e pelos horários. `app/docs/PROMPTS.md:1482`

**Classe:** bloqueio por entrega obrigatória incompleta. `CLAUDE.md:166`

**Destino:** nesta bateria, acrescentar a asserção de identidade do dia e medir o eventual vermelho com pino e gêmeo próprios. A medição dessa divergência está [nao verificado].

### B2. Provas de pouso incompletas no material entregue [nao verificado]

O anexo x_3 comprova, conforme o relato fornecido, controle de 25 testes, cinco vermelhos sem pino e seis mutantes mortos. `x_3_provas.txt:2-21` [nao verificado]

A execução da suíte integral e o selo do inventário exigidos pelo contrato estão [nao verificado]. A suíte verde é condição expressa de pouso. `CLAUDE.md:175` [nao verificado]

**Classe:** bloqueio de certificação até apresentação das provas.

**Destino:** apresentar as saídas correspondentes ao hash verificado.

## 3. Achados de fila

### F1. Limite da cobertura do S2

A montagem introduz manualmente três respostas intermediárias:

- Trabalhado normal de 360 ou 400.
- Intra normal de 0 ou 40.
- Intra FT de 60.

`app/ponto/tests/test_v3_intra_dia_misto.py:52-60`

São insumos legítimos para o teste de **composição posterior à classificação**, conforme contratado. O total 60 ou 100 ainda precisa ser produzido pelo calculador. Entretanto, essa montagem não certifica a geração dessas parcelas pelo motor. `app/ponto/calculador/alimentacao.py:390-433`

Também não há asserção isolada de que o vão 14–15 foi excluído da pausa intrajornada. O núcleo agrega esse vão e o teste consulta somente a rubrica indenizada ao final. `app/ponto/calculador/nucleo.py:135`, `app/ponto/tests/test_v3_intra_dia_misto.py:71-74`

**Classe:** fila ESTRUTURA.

**Destino:** completar a cobertura da geometria e da origem das parcelas quando houver produtor do dia misto demonstrado. A ocorrência dessa montagem completa em produção está [nao verificado].

### F2. Cobertura adversarial parcial

Os seis mutantes fornecidos têm correspondência com as falhas relatadas:

| Mutante | O que prova |
|---|---|
| M3 | Abono indevido nos dois estados sem aprovação. |
| M4 | Contagem obrigatória do período aberto. |
| M5 | Conservação do crédito R3. |
| M7 | Aplicação da L-084. |
| M8 | Conservação do desconto das pausas nos controles. |
| M9 | Necessidade das duas pontas distantes. |

`x_3_provas.txt:3-8`

Ficaram sem mutante executado a composição da intra do S2, a publicação do crédito pelo calculador, a isenção da pausa em `realizado_do_dia` e a alteração específica do filtro de aprovação. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/nucleo.py:122`, `app/ponto/turnos.py:743`, `app/ponto/services/fechamento.py:913`

**Classe:** fila ESTRUTURA.

**Destino:** executar os mutantes das respectivas regras durante suas curas. Os vermelhos atuais já estão demonstrados no anexo x_3.

## 4. Pinos e gêmeos

| Pino | Gêmeo | Resultado atual fornecido |
|---|---|---|
| S2 pré-assinalada, 60 | Linha 81 | 0 |
| S2 pausa batida, 100 | Linha 89 | 0 |
| Col1023, janela ligada | Linha 118 | Dia ausente |
| Col1023, janela desligada | Linha 126 | Dia ausente |
| L-084 realizado, 300/0 | Linha 130 | 240/60 |

`app/ponto/tests/test_v3_intra_dia_misto.py:76-90`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:113-127`, `app/ponto/tests/test_v3_l084_turno_fechado.py:124-132`, `x_3_provas.txt:11-21`

Os cinco donos ESTRUTURA são coerentes com a L-099. A inadequação cadastral do col1023 tem dono CADASTRO, enquanto a perda do crédito pelo calculador tem dono ESTRUTURA. `app/docs/LEIS.md:124`, `app/docs/PROMPTS.md:1356`

Todos compartilham a montagem com seus gêmeos. Um erro comum de montagem também derrubaria o gêmeo. O sucesso integral da asserção legal produz sucesso inesperado e deixa o gêmeo vermelho, conforme o contrato dos pinos. `app/ponto/tests/test_o280_bateria_da_lei.py:50-62`

O anexo SEM_PINO confirma que os cinco vermelhos reportados ocorreram nas divergências pretendidas. `x_3_provas.txt:11-21`

## 5. Portas e competências

- **S2:** utiliza a fronteira real `insumos_do_calculador → rubricas_por_dia`, com a partição FT consumida pelo fechamento a partir da competência 11. `app/ponto/tests/test_v3_intra_dia_misto.py:65-70`, `app/ponto/services/fechamento.py:1525-1534`, `app/folha/export.py:385`
- **Col428:** atravessa julgamento, grade, fechamento efetivo da competência 10 e releitura diária e mensal. `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:47-69`
- **Col1023:** utiliza motor, lavra, releitura e calculador, cobrindo as duas configurações da janela. `app/ponto/tests/test_v3_col1023_particao_calculador.py:48-97`
- **L-084 fechada:** utiliza o juiz de turno, o motor, a releitura, o calculador e a lavra, na sequência contratada para a V3. `app/ponto/tests/test_v3_l084_turno_fechado.py:47-93`

O lote corrige o problema de competência do S2. O fechamento usa corte 21, e 06/11 pertence à competência 11. `app/ponto/tests/test_v3_pausa_l084.py:35`, `app/ponto/janelas.py:22-34`

## 6. Isolamento e auxiliares

Os quatro arquivos congelam o relógio e utilizam `TestCase`. Os auxiliares criam cadastro, célula e batidas para cada cenário. Seus parâmetros contemplam ciclo, jornada, âncora e configuração da janela. `app/ponto/tests/test_v3_pausa_l084.py:29-68`

Não identifiquei dependência de execução prévia ou ordem entre testes nas montagens examinadas. Há dependência de importação dos auxiliares do lote 2, prevista pelo contrato. `app/ponto/tests/test_v3_intra_dia_misto.py:19`, `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:18`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:24`, `app/ponto/tests/test_v3_l084_turno_fechado.py:24`

A correspondência dos nomes e identificadores documentais das fixtures com pessoas reais está [nao verificado].

## 7. Escopo do contrato

Os quatro casos estão representados. A lacuna obrigatória identificada é a identidade do dia na publicação de CxR, descrita em B1. `app/docs/BACKLOG.md:1781`, `app/ponto/tests/test_v3_l084_turno_fechado.py:101-106`

HE e intra indenizada do col1023 ficaram expressamente fora do julgamento, no lugar correto, antes da montagem. `app/ponto/tests/test_v3_col1023_particao_calculador.py:7`

## 8. Mensagem do commit [nao verificado]

A mensagem fornecida em x_4 descreve corretamente os gabaritos, os três grupos de divergências pinadas e seus respectivos gêmeos. `x_4_commit.txt:1-9`, `x_3_provas.txt:11-21`

A expressão “com Cadastro x Realidade” precisa da ressalva de B1 para representar uma certificação completa. `app/ponto/tests/test_v3_l084_turno_fechado.py:101-106`

A cópia disponível não contém metadados Git acessíveis. O hash, o pai e a exclusividade do diff aos quatro arquivos de teste estão [nao verificado]. [nao verificado]

**Laudo final:** os números da bateria são defensáveis pela regra. O pouso fica condicionado ao selo da identidade do dia em CxR e à apresentação das provas integrais exigidas. `CLAUDE.md:40-58`, `CLAUDE.md:166-176`, `app/docs/PROMPTS.md:1482`

## 26/12 01:26 · sessao 70d5de14b09a · CENTRAL-DE-ACAO · leitura · origem=Code

RESUMO: achado | proximo: decidir entre curar as leituras caras e autorizar a lista pronta | onde: app/ponto/turnos.py:3154

# CONTRATO FINAL — CENTRAL-DE-ACAO-LISTA-5000

A sonda terminou com zero erros nas três partes. A abertura sem filtro custou 25,0 s e 1.809 consultas, o dia 24/12 custou 15,5 s e 976 consultas, e a gaveta custou 3,0 s e 993 consultas. (x_3, partes 1–3.)

## 1. O que a tabela guarda

Uma linha por **caso**, inclusive os de folha já paga, para conservar os contadores. A página continua mostrando uma linha por pessoa. `app/chamados/services/resolver.py:47-74,109-129`

| Campos | Fonte e autoridade existente |
|---|---|
| Chave do chamado | PK de `ChamadoColaborador`. `app/chamados/services/resolver.py:53` |
| Chave da HE | Empresa + competência + colaborador + dia do turno. `app/chamados/services/resolver.py:55-74` |
| Verbo, lado e motivo | `particionar_verbos`, `LADO_DO_VERBO` e `motivo_do_modulo`. `app/chamados/services/resolver.py:27-54` |
| Dia do fato | `dias_do_fato`. No Pedido, a data exibida continua sendo a abertura. `app/chamados/services/resolver.py:76-82` |
| Competência | `competencia_do_chamado`, pelo fato datado mais recente, ou competência do retrato de HE. `app/chamados/juizes.py:2651-2674` |
| Folha paga | K10, `competencias_ja_pagas`. `app/folha/services/competencia_paga.py:21-59` |
| Minutos e situação da HE | Retrato lavrado, `estado_do_dia` e `acima_do_limite`. `app/ponto/services/gestao_he.py:234-291` |
| Abertura, última resposta e sua data | Chamado, `q_respondida_com_texto` e `chamado_que_lista`. `app/chamados/services/resolver.py:136-157` |
| Colaborador, empresa, posto e praça | Cadastro existente. `app/chamados/services/resolver.py:41-54` |
| Supervisor | `donos_dos_postos`, em lote para a página. `app/colaboradores/services/estrutura.py:145-161` |

**Decisão técnica:** guardar referências às origens, datas, classificações, versão dos juízes e instante da atualização. Nome, supervisor e demais dados cadastrais podem ser unidos na leitura pelo banco. Calcular Esperando há a partir das datas guardadas, com o relógio da requisição. `app/docs/PLANO-PADROES.md:11`; x_1, item (2). 

A frase O que falta deve sair da função compartilhada com a gaveta, prevista no aval. Sua implementação na cópia ainda está [nao verificado].

## 2. Quem escreve

**Um escritor único em `chamados/services/`**, que relê os fatos pelos juízes atuais e insere, atualiza ou retira os casos afetados. O comando proposto `reconstruir_lista_resolver` chama esse mesmo escritor, com comparação antes de publicar e reversão disponível. `app/docs/PLANO-PADROES.md:10-11,28-34`

| Mecanismo existente | Aproveitamento |
|---|---|
| `EventoCelula` | Serve como aviso durável das mudanças de célula. Já tem consumidor, tentativas e processamento por colaborador. `app/escala/models.py:2006-2040` |
| Lavrador da navbar | Serve como precedente de escritor único, comando idempotente e carimbo de atualização. Sua linha agregada é insuficiente para filtrar casos. `app/core/management/commands/lavrar_badge_navbar.py:1-11,73-93` |
| Retrato de HE | Serve como fonte e precedente de atualização individual e reconstrução por competência. `app/ponto/services/he_pendente_lavrado.py:238-319` |

Falta estender a cobertura do mecanismo de eventos para fatos sem célula, cadastro, competência e relógio, com confirmação própria do processamento da lista. A pergunta recém-nascida e aquela sem célula já demonstram essa lacuna. `app/chamados/signals.py:269-291`, `app/chamados/models.py:4043-4065`

Reutilizar a infraestrutura de consumo existente, conservando sua idempotência. Carimbar a versão dos juízes e reconstruir a projeção quando ela mudar, conforme a L-121. `app/chamados/reconciliador.py:1654-1741`, `app/docs/PLANO-PADROES.md:28-34`

## 3. Atos que alteram a lista

Os 31 atos do x_2 cabem nestes sete grupos, mais o relógio. A cobertura efetiva da futura lista depende da construção e da prova de cada aviso [nao verificado].

| Grupo | Aviso existente e lacuna |
|---|---|
| **1. Nasce ou muda o fato:** batida, retratação, célula, julgamento, detecção de alertas | Sinais, cartório, `EventoCelula` e reconciliador. Falta alcançar todos os casos afetados pelo novo julgamento. `app/ponto/signals.py:167-187`, `app/ponto/portas/celula.py:1726-1740` |
| **2. Chamado nasce, sai ou volta:** inclusive arquivo e ausência | Portas, eventos de auditoria e outbox nos nascimentos de turno. Falta cobertura geral de nascimento, fechamento e resgate. `app/chamados/models.py:929,1078,1199,1468`, `app/chamados/services/arquivo.py:141-177` |
| **3. Muda de lado:** contexto, disputa, pergunta, resposta, validação, reapontamento, vida da pergunta | Sinais, decisões e lavrador de perguntas. Falta alcançar pai e destino antigos e novos, inclusive sem célula. `app/chamados/signals.py:252-291`, `app/chamados/services/fio.py:1205,1404,1919` |
| **4. HE nasce, muda ou sai:** decisão, recusa, revogação e retrato | Portas de HE e relavratura. Falta avisar a lista a cada atualização da fonte. `app/ponto/portas/he.py:178,317,461`, `app/ponto/services/he_pendente_lavrado.py:286-319` |
| **5. Muda a escala ou ausência:** ausência, vínculo, folga, feriado | Regeneração e reconciliação das células. Falta garantir o alcance retroativo dos casos afetados. `app/ponto/services/ausencia.py:1156`, `app/escala/signals.py:35,87,138`, `app/colaboradores/services/feriado_do_posto.py:298-374` |
| **6. Muda de lugar, dono ou cadastro:** posto, praça, supervisor, desligamento | Portas de cadastro e cascata do desligamento. Dados unidos ao cadastro são imediatamente atuais. Falta aviso quando a alteração também muda um julgamento. `app/colaboradores/services/estrutura.py:145-186`, `app/colaboradores/services/desligamento.py:230-269` |
| **7. Muda a folha:** tranca, fechamento, TXT, pagamento externo e reversões | Portas e auditoria. Falta invalidar todos os casos da competência afetada. `app/ponto/services/fechamento.py:1646-1835`, `app/folha/models.py:173-219`, `app/folha/services/competencia_paga.py:94-138` |
| **8. Muda pelo relógio** | Vigia de hora, lavrador de perguntas e transição de arquivo. Falta programar as invalidações da lista na virada das respectivas janelas. `app/config/crons.py:402,425,429`, `app/chamados/services/verbos.py:48-51` |

## 4. O caso decidido some na hora

Contrato proposto, a provar [nao verificado].

- Na mesma transação da porta que decide, gravar o aviso durável da alteração.
- Após o commit, chamar o escritor único para atualizar todos os casos implicados, em transação própria, e renovar a lista. [nao verificado]
- Se essa atualização falhar, o ato decidido permanece gravado. O aviso permanece pendente e a próxima abertura recorre à leitura viva, inclusive para as contagens.
- O consumidor tenta novamente. A baixa do aviso acompanha a publicação da projeção na mesma transação.

O consumidor atual já possui precedente de preservar o fato confirmado quando uma etapa posterior falha. `app/chamados/reconciliador.py:1703-1737`

A confirmação da decisão continua vindo da porta original. O atraso da lista jamais condiciona o registro de uma batida. `CLAUDE.md:121-127`, `app/docs/PLANO-PADROES.md:10`

## 5. Tabela atrasada

Decisão técnica proposta, baseada no ciclo de um minuto do consumidor. `app/config/crons.py:429`

| Situação | O que o administrador vê |
|---|---|
| Atualizada | Lista e números com horário da atualização. |
| Aviso pendente há menos de um minuto | Indicação visível de atualização pendente e sua idade. |
| Atraso de um minuto ou mais | Leitura viva automática, com indicação dessa origem. |
| Decisão pendente de publicação | Leitura viva imediatamente. |
| Versão incompatível, tabela ausente ou evento morto | Leitura viva e aviso de indisponibilidade da lista pronta. |

Os prazos propostos ainda precisam de prova de vazão [nao verificado]. A navbar e o placar da Central já têm precedentes de carimbo e retorno à leitura viva. `app/core/context_processors.py:59-118`, `app/chamados/views.py:936-973`

Medir idade do evento mais antigo, eventos mortos e última reconstrução completa. A ausência de retrato de HE continua sendo ausência de informação. `app/chamados/reconciliador.py:1579-1603`, `app/chamados/views.py:855-868`

## 6. Quem mais leria

| Leitor | Aproveitamento |
|---|---|
| **Central** | Partição dos verbos dos chamados vivos. `app/chamados/services/painel.py:198-235` |
| Navbar e placar JSON | Contagens equivalentes de Validar e Decidir. `app/core/context_processors.py:59-90` |
| Relatórios e Central de HE | Dias sem decisão, inclusive os abaixo do limite. `app/ponto/services/gestao_he.py:459-527` |
| Copiloto, ficha e cobrança | Partição por verbo ou colaborador. `app/api/views_mensageria.py:403,465`, `app/colaboradores/services/ficha.py:154`, `app/chamados/views_cobrar.py:69` |

**Se a Central entrar desde o início:** incluir todos os chamados vivos, registros, arquivados, histórico do silêncio, urgência e dados de prazo. A HE precisa abranger também os dias abaixo do limite para os contadores compartilhados. Histórico de encerramentos e produtividade continuam com suas fontes próprias inicialmente. `app/chamados/services/verbos.py:30-61`, `app/chamados/services/painel.py:198-279`

**Se entrar depois:** limitar o universo aos casos da Resolver e Cobrar, conservando verbo original e folha paga. A ampliação futura exige completar os grupos de casos e provar novamente a igualdade. `app/chamados/services/resolver.py:27-38,108-114`

## 7. Tempo com 5.000 pessoas e 46 mil casos

O universo medido no x_3 foi de 556 pessoas com casos, 7.625 casos brutos e 6.917 vivos depois da exclusão de 708 pagos. O fator de crescimento adotado é aproximadamente 9 para pessoas e 6 para casos brutos. (x_3, parte 1.)

### Leitura atual, estimativa condicional

| Parcela | Medido | Estimativa no tamanho futuro |
|---|---:|---:|
| Histórico das batidas | 10,43 s | 94 s, mantendo o histórico médio por pessoa |
| Restante de `dias_do_fato` | 1,84 s | 11 s, por caso |
| Folha paga, exceto histórico das batidas | 4,39 s | 26 s, por caso |
| Histórico dentro da folha paga | 1,99 s | 18 s, por pessoa |
| HE, incluindo pendência inicial | 2,97 s | 27 s, por pessoa |
| Partição e montagem de chamados | 2,57 s | 15 s, por caso |
| Paginação e resposta das 50 pessoas | Cerca de 0,8 s | Cerca de 0,8 s, mantida a distribuição |

**Total estimado sem filtro: aproximadamente 192 s**, pouco mais de três minutos. Para o filtro de um dia, aproximadamente 127 s, sob as mesmas hipóteses. A abertura pelo período do item (3) fica sem estimativa medida, pois a sonda só testou um dia e todos os dias. O crescimento efetivo e a linearidade dessas parcelas estão [nao verificado]. (x_3, partes 1–2.)

A idade do histórico pode aumentar ainda mais o custo. O carregador parte da primeira batida apurável da pessoa. `app/ponto/turnos.py:3154-3240`

### Lista pronta

Consulta prevista no banco:

- Filtrar empresa, praça, posto, busca e dia, preservando casos sem dia em Ver todos.
- Contar lados, motivos e folha entregue sobre o recorte correspondente.
- Agrupar por colaborador, escolher o caso mais antigo, contar Outros casos e retornar 50 pessoas.

`app/core/filtro.py:159-205`, `app/chamados/services/resolver.py:99-129`, x_1, itens (2–3).

Índices propostos: unicidade das duas chaves de caso; `(lado, dia, colaborador_id)`; `(empresa_id, lado, dia)`; `(colaborador_id, dia)`; e índice da competência para invalidação. A necessidade de índices adicionais para busca e localização será decidida pelo plano de execução [nao verificado].

**Expectativa de aceite:** abertura completa abaixo dos 3,03 s que a gaveta leva hoje. É uma meta proposta, não uma medição. O tempo da consulta indexada e o custo da escrita estão [nao verificado]. (x_3, parte 3.)

### Como provar

Montar dados sintéticos com 5.000 pessoas, 46 mil casos e histórico proporcional aos retornos da sonda, incluindo folhas pagas, HE, perguntas, casos sem dia e turnos noturnos. Comparar integralmente chaves, classificações, competência, contagens, ordem e paginação com o leitor vivo.

Medir abertura, filtros, Ver todos, páginas seguintes, decisão, atraso e reconstrução. Registrar p50, p95, consultas, linhas retornadas, plano SQL e idade da fila, inclusive com escrita concorrente. A execução dessa prova permanece [nao verificado].

## 8. Ganhos possíveis só pela leitura

| Ganho | Parcela medida no x_3 | Risco, beneficiários e escopo |
|---|---:|---|
| Compartilhar carregamento e julgamento do histórico por pessoa durante a requisição | 10,43 s | Alto se o universo mudar. Beneficia Resolver, gaveta e leitores do dia. Reuso interno em `chamados/juizes.py:177-235` cabe na LISTA; alteração de `app/ponto/turnos.py:3154` exige aval próprio. |
| Reaproveitar cargas equivalentes da vida das perguntas | 5,33 s, 832 consultas | Preservar `pergunta_viva` e o relógio comum. Beneficia os leitores de competência. Cabe em `app/chamados/juizes.py:2718-2753`, condicionado à igualdade. |
| Eliminar carga dispensável da apresentação de HE e consultas individuais de cadastro | 2,30 s; mais 0,67 s da pendência inicial | Beneficia Resolver, gaveta e Gestão de HE. Exige aval próprio para `app/ponto/services/gestao_he.py:61-66,234-435,459-493`. |
| Retirar ordenação dispensável da partição dos verbos | 1,12 s | Beneficia Central, Copiloto e Resolver. Cabe em `app/chamados/services/painel.py:96-117`, `app/chamados/services/verbos.py:30-61`, preservada a ordem dos leitores que dela dependem. |

As parcelas acima são custos medidos. A economia efetiva de cada intervenção está [nao verificado]. A referência de 25/12 registra especificamente 875 consultas evitáveis de HE, aproximadamente 0,6 s. `app/docs/BACKLOG.md:3049`

### Os 10,4 segundos do dia das batidas

O emissor de GPS guarda `batida_id` sem declarar o dia do turno. O juiz do chamado recorre à identificação da batida. `app/ponto/services/geofence.py:344-397`, `app/chamados/juizes.py:193-235`

`dias_das_batidas_identificadas` recebe as PKs desejadas, carrega os históricos inteiros das pessoas e só então devolve os dias pedidos. O coletor carrega batidas apuráveis, células, vínculos e DNA, e julga novamente os turnos. `app/ponto/turnos.py:3071-3076,3154-3247`

As 224 pessoas estão registradas na medida anterior. O x_3 confirma 237 batidas resolvidas, 88.862 linhas SQL retornadas e 10,43 s de processamento, dos quais 0,94 s em SQL. `app/docs/BACKLOG.md:3049`; x_3, parte 1.

**Há leitura mais curta com a mesma resposta?**

- Compartilhar um julgamento integral por pessoa entre as necessidades da mesma requisição é possível quando os insumos são idênticos. Há precedente em `CargaDaJanela`. `app/ponto/turnos.py:3370-3409`
- Um corte arbitrário por dia ou competência pode alterar a resposta. A própria função documenta que sucessivas saídas órfãs carregam efeitos de turnos anteriores por vários dias. `app/ponto/turnos.py:3041-3063`
- Um histórico efetivamente mais curto exige demonstrar um ponto de início equivalente para o mesmo pareador. Essa equivalência ainda está [nao verificado].

A prova deve comparar o mapa **PK → dia**, inclusive valores nulos, em todo o universo-alvo, com os mesmos insumos. Acrescentar casos de madrugada, saídas órfãs consecutivas, retratação, turnos sem escala e troca de vínculo. Já há testes de igualdade entre janelas e lote, incluindo saídas órfãs. `app/ponto/tests/test_juiz_unico_eventos.py:196-213,270-275`

**Cruza com DIA-DA-BATIDA-JUIZ-UNICO? Sim.** A obra atua na mesma autoridade e já tem registrado o custo de carregar históricos inteiros. A cura desse carregador deve ser coordenada com ela, mediante aval próprio. `app/docs/BACKLOG.md:1945-1952`

O período inicial da Resolver corta depois de calcular o dia. Por isso a parte de 10,4 s ainda custou 9,84 s quando se escolheu somente 24/12. `app/chamados/services/resolver.py:105-109`; x_3, partes 1–2.

## 9. Quantas voltas e fatias vale

Proponho a sequência abaixo, com até duas voltas corretivas depois da primeira verificação de cada fatia, seguindo o teto do x_1, item (7).

| Fatia | Entrega independente |
|---|---|
| 1. Curar leituras | Ganhos sem migration, com igualdade comprovada e nova medida. As intervenções em ponto/ seguem para aval próprio. |
| 2. Escritor e reconstrução | Tabela em paralelo, comando de reconstrução, versões e comparação integral com a leitura viva. |
| 3. Atualização e frescor | Cobertura dos 31 atos, atualização após decisão, recuperação de falhas e vigia de atraso. |
| 4. Leitor Resolver | Filtros, contagens e paginação no banco, prova com 5.000 pessoas e 46 mil casos. |
| 5. Central, se autorizada | Adoção dos dados equivalentes pela Central e seus leitores. |

A construção da lista pronta requer novo aval, pois envolve migration e integração com ponto/ e folha/. Encaixa-se no programa O-PROJECOES. `app/docs/PLANO-PADROES.md:11,88-95`; x_1, Proibido.

**Quando a lista pronta deixaria de valer a pena:** as quatro parcelas candidatas somam aproximadamente 19,8 s, deixando cerca de **5,2 s** da abertura atual no cenário teórico de eliminação integral. A economia real será menor ou igual a esse limite para as parcelas analisadas. Se a nova medida atingir um tempo aceitável para a frota atual, pode-se adiar a tabela e repetir a avaliação no tamanho futuro. (x_3, parte 1.)

## 10. A pergunta para Ronald

**Qual caminho você quer autorizar para a velocidade da Resolver?**

- **A. Curar primeiro as leituras e medir novamente.** Menor obra inicial. A lista pronta pode ser adiada se o resultado atender à operação.
- **B. Curar as leituras e depois construir a lista pronta da Resolver.** Quatro fatias propostas. Resolve a escala de 5.000 pessoas e deixa a Central para uma ampliação futura.
- **C. Construir a lista compartilhada com a Central desde o início.** Cinco fatias propostas, universo maior e mais leitores para conferir. Permite aproveitar o investimento nas duas telas.

**Recomendação: B, com ponto de decisão após a primeira fatia.** Há 10,43 s concentrados no histórico das batidas e 5,33 s na vida das perguntas. Vale medir quanto se consegue retirar antes de assumir o custo permanente de manter uma projeção. A duração das obras e os ganhos finais estão [nao verificado]. (x_3, parte 1.)



## 26/12 01:18 · sessao 4217041bc1bf · CENTRAL-DE-ACAO · leitura · origem=Code

RESUMO: achado | proximo: rodar as três partes da sonda e decidir o contrato de atualização da lista pronta | onde: app/docs/BACKLOG.md:3049

## 1. Mapa da abertura

### Medidas disponíveis

| Medida em produção | Resultado | Fonte |
|---|---:|---|
| Fila inteira, sem filtro | 22,5 s | anexo x_2_smoke.txt:6 |
| Tela filtrada em 24/12/2026 | 16,3 s | anexos x_2_smoke.txt:7 e x_3_smoke.py:18 |
| Gaveta | 3,4 s | anexo x_2_smoke.txt:8 |
| Juiz do dia, histórico de 224 pessoas com GPS | 9 s | app/docs/BACKLOG.md:3049 |
| Vida das perguntas para determinar folha paga | 4,4 + 0,5 s | app/docs/BACKLOG.md:3049 |
| HE | 1.587 casos, 925 consultas, das quais 875 evitáveis | app/docs/BACKLOG.md:3049 |

O juiz do dia e a vitalidade das perguntas são os maiores custos individualizados na medição de 25/12. Juntos, consomem aproximadamente 14 s dos 23 a 25 s registrados. `app/docs/BACKLOG.md:3049`

### Ordem efetiva da abertura

| Ordem | Função | O que lê | Com que cresce |
|---:|---|---|---|
| 1 | `_exige_acesso` | Gestor e permissão `ver_saude_sistema` | Permissões do usuário. `app/chamados/views_resolver.py:28` |
| 2 | `filtro.ler`, `empresas_visiveis` | Parâmetros e empresas ativas visíveis | Empresas. `app/chamados/views_resolver.py:86-92`, `app/colaboradores/queries.py:78` |
| 3 | `_pendencia_de_he` | Competências, retratos de HE, decisões vigentes e contadores | Empresa × competência × dias com HE. `app/chamados/views.py:855`, `app/ponto/services/gestao_he.py:459` |
| 4 | `chamados_por_lado` | `qs_vivos`, crédito das perguntas e partição pelos verbos da Central | Chamados e perguntas. `app/chamados/services/resolver.py:35`, `app/chamados/services/verbos.py:30` |
| 5 | `casos_de_chamado` | Chamado, colaborador, empresa, posto, praça e célula | Chamados selecionados. `app/chamados/services/resolver.py:47` |
| 6 | `casos_de_he` | Relê os retratos, enriquece os dados e extrai os dias sem decisão acima do limite | Pessoas × dias × competências. `app/chamados/services/resolver.py:55` |
| 7 | Opções de praça e posto | Cadastro já carregado nos casos e validação dos seletores | Casos e postos distintos. `app/chamados/services/resolver.py:99-104` |
| 8 | `no_recorte` | Empresa, praça, posto e busca | Casos. `app/chamados/services/resolver.py:85,105` |
| 9 | `_com_dia` → `dias_do_fato` | Célula, contexto, batida, disputa e histórico de turno | Casos, pessoas e extensão do histórico. `app/chamados/services/resolver.py:76`, `app/chamados/juizes.py:177` |
| 10 | `no_recorte` | Dia calculado pelo juiz | Casos. `app/chamados/services/resolver.py:107` |
| 11 | `chamados_de_folha_paga` | Ausências, perguntas vivas, janelas e pagamento | Casos, perguntas, pessoas, dias e competências. `app/chamados/juizes.py:2676` |
| 12 | Final de `fila` | Separa entregues de vivos e recorta a HE | Casos. `app/chamados/services/resolver.py:109-114` |
| 13 | `por_pessoa`, `Paginator` | Agrupa, ordena e seleciona 50 pessoas | Todos os casos do lado escolhido. `app/chamados/services/resolver.py:121`, `app/chamados/views_resolver.py:95-96` |
| 14 | `com_resposta` | Perguntas respondidas, disputa, célula e decisões | Casos principais das 50 pessoas. `app/chamados/services/resolver.py:136-157` |
| 15 | `_quadros` | Contagens por lado, motivo e folha entregue | Casos do recorte. `app/chamados/views_resolver.py:55` |
| 16 | `render` | Tabela, seletores, barra, paginação e navbar | 50 pessoas, opções e leitores da casca. `app/templates/chamados/resolver.html:9-68`, `app/config/settings/base.py:77-85` |

### As três leituras mais caras

**Fila da Central.** `qs_vivos` parte do universo vivo do painel. `creditos_perguntas` consulta perguntas candidatas e usa o veredito lavrado. A partição distingue validar, decidir, cobrar, arquivado e histórico. A Resolver aproveita os três primeiros verbos. `app/chamados/services/painel.py:135`, `app/chamados/services/raiox.py:65-176`, `app/chamados/services/verbos.py:30-61`

**HE.** A primeira passagem conta os dias sem decisão. A segunda chama `itens_sem_decisao`, que passa por `enriquecer`, incluindo cadastro, decisões, DiaPago e dados de apresentação para a Gestão de HE. Só ao final extrai pessoa, dia e minutos. `app/ponto/services/gestao_he.py:234-435,459-527`

**Dia e folha.** `dias_do_fato` tenta primeiro célula e contexto declarado. Para batidas identificadas, carrega o histórico apurável das pessoas, células, vínculos e DNA. Para folha paga, a competência considera o fato mais recente, incluindo perguntas vivas. O leitor em lote só julga a vida das perguntas quando isso pode alterar a resposta sobre pagamento. `app/chamados/juizes.py:90-238,2651-2753`, `app/ponto/turnos.py:3071,3154-3247`

### A gaveta

A gaveta faz uma nova leitura de HE, obtém os casos da pessoa, calcula os dias, exclui a folha paga, busca as respostas e chama o juiz `tarefa_do_dia` para o dia escolhido. Também lê a célula, as marcações cruas e os alertas de GPS. `app/chamados/views_resolver.py:110`, `app/chamados/services/resolver.py:159-197`

As perguntas adicionais da gaveta dependem desses leitores, portanto o custo de abrir uma pessoa não é equivalente ao custo marginal de exibir uma linha da tabela. `app/templates/chamados/partials/_resolver_pessoa.html:20-38`

## 2. SONDA

O envelope aceita somente o caminho do arquivo Python, executa no tenant `juliani` e utiliza a role de leitura. A seleção por variável dentro do Python é compatível com o envelope atual. `bin/sonda_leitura.sh:63-68,235-241`

As guardas são usuário sem privilégios de escrita nas tabelas, transações de leitura, rede própria e montagem do código somente para leitura. O envelope mantém seus próprios registros de credencial e execução. `bin/sonda_leitura.sh:107-193,235-251`

Não encontrei um timeout de execução no trecho que lança o container. A sonda estabelece seu próprio limite de 48 s, dentro do teto solicitado de 50 s. `bin/sonda_leitura.sh:235-241`

**Partes propostas:**

| PARTE | Execução |
|---:|---|
| 1 | View inteira, sem filtros |
| 2 | View inteira, com o dia do smoke de 24/12 |
| 3 | Seleção de uma pessoa pela fila real e abertura da gaveta |

A instrumentação chama as funções originais, mede inclusive e exclusivo, agrega chamadas repetidas e captura as etapas embutidas entre as funções de `fila`. O padrão segue o smoke fornecido e a exigência de sonda pela função real. `anexo x_3_smoke.py:1-19`, `.claude/skills/cura-e-selos/SKILL.md:18`

A coluna `linhas_sql` conta linhas retornadas informadas pelo cursor. Consultas sem essa informação aparecem em `rowcount_desconhecido`. Linhas fisicamente examinadas pelo PostgreSQL, tamanho dos objetos completos em memória e desempenho da sonda em execução continuam [nao verificado].

```python
# Alterar PARTE para 1, 2 ou 3 antes de passar ao bin/sonda_leitura.sh.
# Não grava dados, não grava cache persistente e não imprime conteúdo dos casos.
PARTE = 1

import builtins
import logging
import os
import signal
import threading
import time
import warnings

from collections import Counter
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from functools import wraps
from unittest.mock import patch

logging.disable(logging.CRITICAL)
warnings.filterwarnings("ignore")


class Prazo(BaseException):
    pass


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def prazo(sig, frame):
    raise Prazo()


def limite_duro():
    os.write(1, f"CONCLUIU parte={PARTE} erros=1\n".encode())
    os._exit(124)


inicio = time.perf_counter()
signal.signal(signal.SIGALRM, prazo)
signal.setitimer(signal.ITIMER_REAL, 42)

vigia = threading.Timer(48, limite_duro)
vigia.daemon = True
vigia.start()

sql = Counter()
medidas = {}
pilha = []
universo = Counter()
pessoas_brutas = set()
erros = 0
status = 0


def consulta(execute, comando, params, many, context):
    inicio_sql = time.perf_counter()
    sql["consultas"] += 1
    try:
        resultado = execute(comando, params, many, context)
        linhas = context["cursor"].rowcount
        if linhas is not None and linhas >= 0:
            sql["linhas_sql"] += linhas
        else:
            sql["rowcount_desconhecido"] += 1
        return resultado
    finally:
        sql["s_sql"] += time.perf_counter() - inicio_sql


def retrato():
    return time.perf_counter(), sql.copy()


def delta(antes, depois):
    fora = Counter()
    fora["s"] = depois[0] - antes[0]
    for chave in depois[1].keys() | antes[1].keys():
        fora[chave] = depois[1][chave] - antes[1][chave]
    return fora


def tamanho(resultado):
    if isinstance(resultado, (list, tuple, dict, set, frozenset)):
        return len(resultado)
    return 0


def tamanho_he(resultado):
    return len(resultado["atalhos"]) if resultado else 0


def tamanho_foto(resultado):
    foto = resultado[0]
    return sum(len(c.get("dias") or ()) for c in
               ((foto or {}).get("colabs") or ()))


def tamanho_enriquecido(resultado):
    return sum(len(c.get("dias") or ()) for c in resultado["colabs"])


def captura(tag, args, resultado, caminho):
    # Somente contagens. As chaves ficam em memória durante esta execução.
    if tag in ("casos_de_chamado", "casos_de_he") and "fila" in caminho:
        universo["casos_brutos"] += len(resultado)
        pessoas_brutas.update(c["colab"].pk for c in resultado)
        universo[tag] += len(resultado)

    if tag == "fila":
        vivos = resultado["vivos"]
        universo["casos_vivos"] = len(vivos)
        universo["pessoas_vivas"] = len({c["colab"].pk for c in vivos})
        universo["entregues"] = sum(resultado["entregues"].values())
        universo["pracas"] = len(resultado["pracas"])
        universo["postos"] = len(resultado["postos"])
        universo["sem_dia"] = sum(c["dia"] is None for c in vivos)

    if tag == "por_pessoa":
        universo["casos_lado"] = len(args[0])
        universo["pessoas_lado"] = len(resultado)

    if tag == "get_page":
        universo["pessoas_pagina"] = len(resultado.object_list)


def medir(tag, funcao, contar=tamanho):
    @wraps(funcao)
    def envolvida(*args, **kwargs):
        antes = retrato()
        pai = pilha[-1] if pilha else None
        nome = tag

        if pai and pai["tag"] == "fila" and tag == "no_recorte":
            pai["recortes"] += 1
            nome = f"no_recorte_{pai['recortes']}"

            # Entre a montagem da HE e o primeiro recorte estão
            # as opções de praça, posto e a divisão dos filtros.
            if pai["recortes"] == 1 and pai["ultimo"] is not None:
                caminho_gap = pai["caminho"] + (
                    "praca_posto_e_entradas",
                )
                m = medidas.setdefault(caminho_gap, Counter())
                custo_gap = delta(pai["ultimo"], antes)
                m.update(custo_gap)
                m["s_proprios"] += custo_gap["s"]
                m["chamadas"] += 1

        caminho = tuple(x["tag"] for x in pilha) + (nome,)
        registro = medidas.setdefault(caminho, Counter())
        quadro = {
            "tag": nome,
            "caminho": caminho,
            "filhos_s": 0.0,
            "recortes": 0,
            "ultimo": None,
        }
        pilha.append(quadro)

        ok = False
        resultado = None
        try:
            resultado = funcao(*args, **kwargs)
            ok = True
            return resultado
        finally:
            depois = retrato()
            custo = delta(antes, depois)
            pilha.pop()

            registro.update(custo)
            registro["chamadas"] += 1
            registro["s_proprios"] += custo["s"] - quadro["filhos_s"]

            if not ok:
                registro["falhas"] += 1
            else:
                registro["tamanho"] += contar(resultado)
                captura(tag, args, resultado, caminho)

            if pai:
                pai["filhos_s"] += custo["s"]
                pai["ultimo"] = retrato()

    return envolvida


def instalar(patches, modulo, nome, contar=tamanho, rotulo=None):
    original = getattr(modulo, nome)
    patches.enter_context(
        patch.object(modulo, nome, medir(rotulo or nome, original, contar))
    )


try:
    with redirect_stdout(Silencio()), redirect_stderr(Silencio()):
        from django.conf import settings
        from django.contrib.auth.models import User
        from django.core.paginator import Paginator
        from django.db import connection, transaction
        from django.test import RequestFactory, override_settings
        from django.utils import timezone

        from chamados import juizes, views_resolver as vr
        from chamados.services import resolver, verbos
        from chamados.services import tarefa_do_dia as td
        from chamados.services import carga_pergunta_viva as cv
        from escala.services import leitor_celula
        from folha import export
        from folha.services import competencia_paga
        from ponto import turnos
        from ponto.services import dia_pago, gestao_he
        from ponto.services import he_pendente_lavrado as hl

        def preparar_gaveta(adm):
            # Mesma escolha de pessoa feita pelo smoke.
            agora = timezone.now()
            he = vr._pendencia_de_he(adm)
            dados = resolver.fila({}, "", he, agora)
            linhas = resolver.por_pessoa(dados["vivos"])
            if not linhas:
                raise LookupError
            return linhas[0]["caso"]["colab"].pk

        caches = {
            alias: {"BACKEND": "django.core.cache.backends.dummy.DummyCache"}
            for alias in settings.CACHES
        }

        with override_settings(CACHES=caches), ExitStack() as patches:
            # A renderização usa as funções reais, inclusive a casca.
            patches.enter_context(
                patch.object(vr, "list",
                             medir("empresas_lista", builtins.list, len),
                             create=True)
            )

            for nome in ("_exige_acesso", "_dia", "_quadros"):
                instalar(patches, vr, nome)
            instalar(patches, vr, "_pendencia_de_he", tamanho_he)
            instalar(patches, vr, "render", lambda r: len(r.content))

            instalar(patches, resolver, "chamados_por_lado", len)
            instalar(patches, resolver, "particionar_verbos",
                     lambda r: len(r["mapa"]))
            instalar(patches, verbos, "particionar_verbos",
                     lambda r: len(r["mapa"]))
            instalar(patches, verbos, "creditos_perguntas",
                     lambda r: len(r[0]) + len(r[1]))
            instalar(patches, resolver, "casos_de_chamado", len)
            instalar(patches, resolver, "casos_de_he", len)
            instalar(patches, resolver, "no_recorte", len)
            instalar(patches, resolver, "_com_dia", len)
            instalar(patches, resolver, "dias_do_fato", len)
            instalar(patches, resolver, "chamados_de_folha_paga", len)
            instalar(patches, resolver, "fila", lambda r: len(r["vivos"]))
            instalar(patches, resolver, "por_pessoa", len)
            instalar(patches, resolver, "com_resposta", len)
            instalar(patches, resolver, "da_pessoa", lambda r: len(r[0]))
            instalar(patches, resolver, "dia_da_pessoa")

            instalar(patches, gestao_he, "pendentes_na_central", tamanho_he)
            instalar(patches, gestao_he, "itens_sem_decisao", len)
            instalar(patches, gestao_he, "_cadastro", len)
            instalar(patches, gestao_he, "estado_por_dia", tamanho)
            instalar(patches, gestao_he, "enriquecer", tamanho_enriquecido)
            instalar(patches, hl, "ler", tamanho_foto)
            instalar(patches, dia_pago, "soma_do_periodo",
                     lambda r: len(r[0]))

            instalar(patches, turnos, "dias_das_batidas_identificadas", len)
            instalar(patches, turnos, "_carregar_dias_das_batidas", len)
            instalar(patches, turnos, "marcacoes_cruas_por_dia",
                     lambda r: sum(map(len, r.values())))
            instalar(patches, juizes, "_pergunta_viva_mais_nova", len)
            instalar(patches, juizes, "_dias_com_pergunta_viva", len)
            instalar(patches, competencia_paga, "competencias_ja_pagas", len)
            instalar(patches, export, "competencia_entregue")
            instalar(patches, leitor_celula, "grade_da_celula",
                     lambda r: len(r["dias"]))
            instalar(patches, td, "carga_da_tarefa")
            instalar(patches, td, "tarefa_do_dia")
            instalar(patches, cv, "carga_da_vida")
            instalar(patches, Paginator, "get_page",
                     lambda r: len(r.object_list))

            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '6000ms'")

                with connection.execute_wrapper(consulta):
                    adm = User.objects.filter(
                        is_superuser=True, is_active=True
                    ).order_by("pk").first()

                    if adm is None:
                        raise LookupError

                    rf = RequestFactory()

                    if PARTE in (1, 2):
                        filtros = {} if PARTE == 1 else {"dia": "2026-12-24"}
                        req = rf.get("/chamados/resolver/", filtros)
                        req.user = adm
                        resposta = medir(
                            "VIEW", vr.pagina, lambda r: len(r.content)
                        )(req)
                    elif PARTE == 3:
                        pk = medir("PREPARO_GAVETA", preparar_gaveta)(adm)
                        req = rf.get("/chamados/resolver/")
                        req.user = adm
                        resposta = medir(
                            "GAVETA", vr.pessoa, lambda r: len(r.content)
                        )(req, pk)
                    else:
                        raise ValueError

                    status = resposta.status_code
                    if status != 200:
                        erros += 1

                transaction.set_rollback(True)

except BaseException:
    erros += 1

finally:
    signal.setitimer(signal.ITIMER_REAL, 0)

    for caminho, m in medidas.items():
        print(
            f"parte={PARTE} etapa={'/'.join(caminho)} "
            f"chamadas={m['chamadas']} "
            f"s={m['s']:.4f} s_proprios={m['s_proprios']:.4f} "
            f"s_sql={m['s_sql']:.4f} "
            f"consultas={m['consultas']} linhas_sql={m['linhas_sql']} "
            f"rowcount_desconhecido={m['rowcount_desconhecido']} "
            f"tamanho={m['tamanho']} falhas={m['falhas']}",
            flush=True,
        )

    universo["pessoas_brutas"] = len(pessoas_brutas)
    print("UNIVERSO", " ".join(
        f"{k}={v}" for k, v in sorted(universo.items())
    ), flush=True)

    raiz = ("VIEW",) if PARTE in (1, 2) else ("GAVETA",)
    total = medidas.get(raiz, Counter())

    print(
        f"TOTAL status={status} s={total['s']:.4f} "
        f"consultas={total['consultas']} "
        f"linhas_sql={total['linhas_sql']} "
        f"bytes_html={total['tamanho']}",
        flush=True,
    )

    if PARTE in (1, 2) and status == 200:
        for unidade in ("pessoas_brutas", "casos_brutos",
                        "pessoas_lado", "casos_lado"):
            n = universo[unidade]
            if n:
                print(
                    f"CUSTO unidade={unidade} n={n} "
                    f"s_por_unidade={total['s']/n:.6f} "
                    f"consultas_por_unidade={total['consultas']/n:.4f} "
                    f"linhas_por_unidade={total['linhas_sql']/n:.4f}",
                    flush=True,
                )

    print(f"SONDA s={time.perf_counter()-inicio:.3f}", flush=True)
    vigia.cancel()
    print(f"CONCLUIU parte={PARTE} erros={erros}", flush=True)
```

**Como

[truncado em 20000 de 36694 caracteres]

## 26/12 01:16 · sessao bf0714691ad6 · PERGUNTA-CHEGOU-E-VIU · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/api/views.py:2543

- D-1. Removidos o `atomic()` exterior e o import de `transaction`. Retorno conferido byte a byte com o commit `813da5f7b`. `app/api/views.py:2543-2554`.
- D-2. Excluída somente `tela_das_perguntas` do teste, com comentário citando o aval (2). `app/chamados/tests/test_pergunta_chegou_e_viu.py:269-279`.
- D-3. Análise estática confirmou que os únicos nomes globais externos restantes são `Response` e `registrar_exibicao`, fornecidos pelos dois ambientes. Nenhum nome faltante. `app/chamados/tests/test_ordem_historico_resolver.py:43-44`, `app/ponto/tests/test_resolver_passa_na_frente.py:237`.
- RED/mutante: recolocar o `atomic()` exterior provoca `NameError` nos testes em memória, conforme o extrator. `app/chamados/tests/e4_apoio.py:8-11`. Execução [nao verificado].
- D-4. B2 reservado à decisão do Ronald, conforme o brief. `app/chamados/services/pergunta_no_aparelho.py:49-54`.

Diff restrito aos dois arquivos autorizados. Sintaxe conferida. Resultado da suíte e dos mutantes [nao verificado]. [nao verificado]

## 26/12 01:15 · sessao 12cbce9efc35 · HAIKU-OPERADOR · censo · origem=Code

RESUMO: achado | proximo: fechar o censo de arquivos em voo e atualizar a base apos os quatro pousos | onde: app/docs/BACKLOG.md:2451,2712,3050-3054

# HAIKU-OPERADOR — dossiê de construção

Etapa 1 de 3, fatia 1 de 2. Censo sobre a cópia recebida. O aval autoriza leitura de negócio e as escritas auxiliares expressamente enumeradas. `x_1_aval.txt:2-4,19-21`.

## 1. MAPA — percurso atual da pergunta

| Passo | Responsável atual | Onde |
|---|---|---|
| Captura da pergunta | Copiloto na casca do admin, com histórico dos últimos seis turnos | `app/templates/core/_copiloto.html:157-188` |
| Identidade e autorização inicial | `ia_perguntar`, pelo `request.user` e pela união das ações da IA | `app/core/views_ia.py:881-891` |
| Confirmação de escrita | O core intercepta o sim e aplica a proposta pela porta existente | `app/core/views_ia.py:892-903` |
| Intenção de ação | `intencao_da_frase` e `_abrir_intake` | `app/core/intake.py:191-211`; `app/core/views_ia.py:292-310` |
| Transporte | `_chamar_servico`, com token do painel, cliente, pergunta e histórico | `app/core/views_ia.py:37-48,925-930` |
| Escolha de ferramentas | `pergunta_de_rota` e `contexto_do_chat` | `mensageria/nucleo/ferramentas.py:647-671,372-434` |
| Leitura do core | `core_client`, com token da mensageria | `mensageria/nucleo/core_client.py:157-194`; `app/api/views_mensageria.py:33-39` |
| Modelo | `copiloto.responder`, montagem do prompt, Haiku e guardas da resposta | `mensageria/nucleo/copiloto.py:624-699`; `mensageria/nucleo/ia.py:79-99` |
| Retorno | Resposta, motivo e eventual proposta passam ao core | `mensageria/nucleo/views.py:146-159` |
| Exibição | Core devolve JSON e o navegador apresenta o texto | `app/core/views_ia.py:941-949`; `app/templates/core/_copiloto.html:183-188` |

**Quem escolhe a função hoje.** O Python carrega blocos gerais de operação, saúde, fila, folha, ausências, férias, escalas e cadastro, acrescentando ferramentas específicas conforme a frase. O modelo recebe esse contexto para narrar. `mensageria/nucleo/ferramentas.py:372-434`; `mensageria/nucleo/copiloto.py:643-670`.

**Onde entra o usuário.** Sua identidade está no core. A mensageria recebe a identidade do cliente contratado. A autorização inicial atual permite entrar com qualquer ação da união do mapa. A autorização individual por ferramenta permanece pendente na IA-DOMINIO-POR-FERRAMENTA. `app/core/views_ia.py:881-889,925-930`; `app/core/ia_acoes.py:11-19,64-69`.

### Estados e registros

| Registro | Local |
|---|---|
| Histórico textual | `localStorage` do navegador, enviado ao core com limite de seis turnos e 400 caracteres por turno | `app/templates/core/_copiloto.html:170-177`; `app/core/views_ia.py:65-84` |
| Pedido de ação em andamento | Sessão, chave `intake_ia` | `app/core/views_ia.py:225-232,438-477` |
| Proposta à espera do sim | Sessão, chave `proposta_ia`, validade de dez minutos | `app/core/views_ia.py:94-113` |
| Diário | `ConversaDoChat`, uma linha por pergunta | `mensageria/nucleo/models.py:189-242`; `mensageria/nucleo/diario.py:128-149` |
| Digest | `resumo_do_dia`, usado pelo comando `digest_negou_fogo` | `mensageria/nucleo/diario.py:150-176`; `mensageria/nucleo/management/commands/digest_negou_fogo.py:42` |
| Placar | `placar_por_eixo`, também consumido pelo boletim do chat | `mensageria/nucleo/diario.py:178-210`; `mensageria/nucleo/ferramentas.py:957-958` |
| Avaliação | Oráculo, chamada ao endpoint, contexto real e julgamento noturno | `eval/harness.py:33-86`; `eval/noturno.py:24-55` |

O pedido de ação pode continuar aberto durante uma pergunta diferente, acompanhado de lembrete. A proposta que espera o sim é descartada diante de outra pergunta. Preservar os dois comportamentos. `app/core/views_ia.py:904-924`.

## 2. LEITORES OFICIAIS

Os custos abaixo são obtidos pela leitura estática. As quantidades de consultas efetivamente executadas, incluindo caches e chamadas internas, permanecem [nao verificado].

### Ausência

**Autoridade:** `ausencias_do_dp(de, ate, colaborador=None)`. `app/ponto/turnos.py:3473-3497`.

- Universo: ausências vigentes na janela, excluindo férias e rejeitadas. `app/ponto/turnos.py:3496-3522`.
- Filtros atuais: datas inclusivas e pessoa opcional, objeto ou PK. Retorna queryset combinável com filtros de pessoas, empresa, praça, posto, tipo e situação. `app/ponto/turnos.py:3500-3522`.
- Colunas disponíveis pela história oficial: tipo, data, data final, dias, situação, documento, rótulo, veredito e demais campos internos. `app/ponto/services/dia_decidido.py:571-585,625-685`.
- Tipos médicos: `TIPOS_MEDICOS`, conjunto vivo derivado de `TipoAusencia.medico`. `app/ponto/catalogo/ausencias.py:371-392,472`.
- Consumidores de `ausencias_do_dp`: agregado da mensageria e eixo pessoa. A lista da tela tem universo diferente, conforme divergência documentada. `app/api/views_mensageria.py:754,1049`; `app/ponto/turnos.py:3486-3494`.
- Consumidores de `linha_do_tempo`: histórico do drawer e relatório em lote. `app/ponto/views.py:2025`; `app/ponto/services/atestados_lote.py:46-65`.

**Custo:**

| Leitura | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Queryset de ausências recortado em lote | 1 | 1 |
| `linha_do_tempo` | 1 leitura principal | 50 leituras principais |

As leituras principais da história usam `select_related` e percorrem somente raízes. Há ainda leitura de catálogo e I/O de anexos pelo `tipo_real`. `app/ponto/turnos.py:3513-3522`; `app/ponto/services/dia_decidido.py:647-685`.

**Falta para o catálogo:** combinar o queryset com o universo visível e identificar as raízes a partir das linhas que passaram no recorte da mesa do DP. A história oficial fornece os campos do lançamento. Uma filha legada dentro do período pode apontar para raiz anterior ao período. `app/ponto/models.py:806-810`; `app/ponto/services/atestados_lote.py:46-65`; `x_1_aval.txt:11`.

O lote atual recorta pela data da raiz. Reaproveitá-lo integralmente perderia esse caso. `app/ponto/services/atestados_lote.py:56-65`.

### Férias

**Autoridades:**

- `ferias_na_janela(ini, fim, colaborador_ids=None)`. `app/ferias/services.py:49-56`.
- `situacao_de_ferias(colab, hoje=None)`. `app/ferias/situacao.py:138-171,299-305`.
- `avisos_de_agendamento(colab, data_inicio, dias, hoje=None)`. `app/ferias/situacao.py:309-355`.

O primeiro leitor retorna agendamentos que cruzam a janela, excluídos os cancelados. O segundo retorna saldo positivo, saldo negativo separado, períodos com saldo, agendamentos vivos e avisos. `app/ferias/services.py:49-56`; `app/ferias/situacao.py:138-171,299-305`.

Colunas: pessoa, início e fim, dias, situação e aviso emitido; para períodos aquisitivos, início, fim, limite de concessão, situação e saldo. `app/api/views_mensageria.py:851-865`.

**Custo:**

| Leitura | 1 pessoa | 50 pessoas |
|---|---:|---:|
| `ferias_na_janela` | 1 | 1 |
| `situacao_de_ferias` | 3 leituras principais + variáveis | 150 leituras principais + variáveis |
| Avisos de uma data candidata | 1 consulta de colisão + 2 leituras de descanso | Multiplica pelo número de pessoas e candidatas |

A situação consulta períodos, agendamentos vivos e agendamentos não cancelados, além de uma consulta de frações por período, batidas por agendamento e leituras de descanso nas vésperas. Cada descanso chama `fatos_do_dia`. `app/ferias/situacao.py:72-123,159-171,226-288,309-355`.

Consumidores: mensageria, consulta de gozo atual, folha, rescisão, utilidades do ponto e avisos de remarcação. `app/api/views_mensageria.py:828,840`; `app/ferias/services.py:65`; `app/folha/export.py:507`; `app/folha/services/rescisao.py:117`; `app/ponto/utils.py:218`; `app/ferias/views.py:528`.

**Falta:** recorte autorizado em lote, projeção comum e ordenação das datas sugeridas. O saldo retornado é o saldo cadastral atual. A posição histórica do saldo permanece fora desta obra. `app/ferias/models.py:219-220`; `app/docs/BACKLOG.md:1218`; `x_2_conferencia.md`, O5.

### Escala

**Autoridades:**

- `vinculo_do_dia(colaborador_id, data, escalas, celulas=None)`. `app/escala/alimentacao.py:240-298`.
- `vinculos_dos_dias(pares)` e `vinculos_do_dia_carregado(colaborador_ids, data)`. `app/escala/alimentacao.py:332-370`.
- `diagnostico_escala(c, ini=None, fim=None, dia_pedido=None, so_discordancias=False)`. `app/ponto/services/diagnostico_escala.py:115-145`.
- `propostas(hoje=None, janela=JANELA_DIAS, colaborador_id=None, so_existencia=False)`. `app/escala/services/propositor.py:382-441`.

O vínculo é escolhido pela célula geradora e, na ausência dela, pela vigência. O diagnóstico é singular, com janela padrão de 28 dias. O propositor aceita um ID ou vários e produz propostas por vínculo. `app/escala/alimentacao.py:240-298`; `app/ponto/services/diagnostico_escala.py:19,115-145`; `app/escala/services/propositor.py:62,382-441`.

Colunas: vínculo, template, vigência, posto, âncora, período examinado, dias batidos, concordância, motivo e proposta, conforme a leitura solicitada. `app/escala/alimentacao.py:107-164`; `app/escala/services/propositor.py:539-590`.

**Custo:**

| Leitura | 1 pessoa | 50 pessoas |
|---|---:|---:|
| `vinculo_do_dia`, alimentado | 0 | 0 |
| Carregador em lote | 2–3 | 2–3 |
| Diagnóstico | Consultas dependentes da janela e do cadastro | 50 chamadas singulares |
| Propositor | Cargas principais em lote + custo dos vínculos | Mesmas cargas principais em lote + custo dos vínculos |

O diagnóstico consulta células, vínculos, batidas, termômetro e folgas. O propositor carrega células, vínculos, pessoas, batidas, dias previstos, templates e recusas, com enriquecimento adicional por proposta. Há registro histórico de 32 consultas para uma pessoa no leitor do fio. Comparação medida para 50 pessoas [nao verificado]. `app/ponto/services/diagnostico_escala.py:131-225`; `app/escala/services/propositor.py:421-590,617-635,693-702`; `app/chamados/services/proposta_no_fio.py:25`.

Consumidores: ficha, proposta no fio, API de mensageria, ação do chat, espelho, fechamento e demais leitores do vínculo. `app/colaboradores/services/ficha.py:129,178`; `app/chamados/services/proposta_no_fio.py:67,106`; `app/api/views_mensageria.py:2025,2049`; `app/core/views_ia.py:592`; `app/ponto/services/espelho.py:281`; `app/ponto/services/fechamento.py:147`.

**Falta:** selecionar as pessoas autorizadas, alimentar os vínculos em lote e projetar o diagnóstico e a proposta somente da pessoa pedida. A leitura histórica da escala usa o vínculo de cada dia. `app/escala/alimentacao.py:346-370`; `x_1_aval.txt:10,15`.

### Cadastro

**Leitor atual:** `_COLS_COLAB` e `relatorio_builder(request)`. `app/relatorios/views.py:1392-1403,1492-1566`.

Colunas permitidas pelo aval:

- Matrícula, nome, empresa, posto, escala, plataforma, situação e admissão. `app/relatorios/views.py:1392-1403`; `x_1_aval.txt:10`.
- CPF e telefone ficam excluídos da projeção do catálogo. `x_1_aval.txt:10`.

Filtros atuais: empresa, praça, situação, vários postos, sem posto, operação, ordenação e agrupamento por posto. O cadastro representa sua posição atual. `app/relatorios/views.py:1500-1534`.

**Custo:** uma consulta principal com `select_related` para uma ou 50 pessoas. Com escala selecionada, acrescenta dois carregamentos da relação `escalas__tipo_escala`. `app/relatorios/views.py:1500-1534`.

A escala do Gerador hoje vem da primeira ativa encontrada por `_acc_escala`. Para o catálogo, a coluna de escala vigente precisa ler `vinculo_do_dia`, conforme o aval. `app/relatorios/views.py:1380-1387`; `x_1_aval.txt:10`.

**Falta:** expor o catálogo de colunas para consumo comum, introduzir o universo visível e aproveitar o carregador de vínculos da casa. `app/colaboradores/mixins.py:238-266`; `app/escala/alimentacao.py:332-370`.

## 3. AÇÕES

| Ação | Mapa da IA | Competências semeadas pelas migrations |
|---|---|---|
| `ver_ausencias` | `app/core/ia_acoes.py:32` | Supervisão, DP, TI. `app/colaboradores/migrations/0038_acoes_classe2_residuais.py:8,16-22` |
| `ver_ferias` | `app/core/ia_acoes.py:30-31` | DP, supervisão, TI. `app/colaboradores/migrations/0037_acoes_folha_ferias_comunicados.py:8-17` |
| `ver_escalas` | `app/core/ia_acoes.py:34-37` | Supervisão e DP. `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8,21-26` |
| `ver_cadastro` | `app/core/ia_acoes.py:47-50` | Supervisão, DP, TI. `app/colaboradores/migrations/0038_acoes_classe2_residuais.py:12,16-22` |

Superusuário ativo passa por `tem_acao`. Demais usuários são julgados pelas permissões Django efetivamente concedidas. Titulares atuais em produção [nao verificado]. `app/colaboradores/mixins.py:322-332`.

**Mudança proposta em `ia_acoes.py`:** declarar a ligação assunto → ação e fornecer o julgamento individual do catálogo, reaproveitando as quatro ações existentes. A chamada para vários assuntos exige autorização de cada assunto, pois `tem_acao(user, *acoes)` implementa OU. `app/core/ia_acoes.py:1-19,28-50`; `app/colaboradores/mixins.py:322-332`.

## 4. CONTRATO DO CATÁLOGO

Local proposto: `app/core/ia_catalogo.py`, com a declaração de permissões em `app/core/ia_acoes.py`. Nome e estrutura novos, de desenho [nao verificado].

| Assunto | Leitor | Filtros | Colunas | Ação |
|---|---|---|---|---|
| ausência | `ausencias_do_dp` + história pela raiz | Pessoas, empresa, praça, posto, período, tipo médico/cadastrado, situação | Tipo, datas, dias, dias no período, situação, documento presente | `ver_ausencias` |
| férias | `ferias_na_janela`, `situacao_de_ferias` | Pessoas, empresa, praça, posto, período | Agendamentos, dias, situação, saldo, período aquisitivo, limite e avisos | `ver_ferias` |
| escala | Vínculo do dia, diagnóstico, propositor | Pessoas, empresa, praça, posto, período | Vínculo, template, vigência, evidências e proposta | `ver_escalas` |
| cadastro | Colunas do Gerador | Pessoas, empresa, praça, posto, situação | Colunas autorizadas do cadastro | `ver_cadastro` |

Contrato derivado do aval. `x_1_aval.txt:9-11,15-17`.

Forma proposta do pedido devolvido pelo modelo:

```json
{
  "assunto": ["ausencia"],
  "pessoas": ["col01", "col02"],
  "recorte": {"tipo": "medico", "posto": null},
  "periodo": {"inicio_dia": 13, "fim_dia": 22},
  "saida": ["resposta", "pdf"]
}
```

Exemplo de contrato, ainda inexistente [nao verificado].

O core deve validar os campos, assuntos, filtros, colunas, datas e saídas pelo catálogo. Depois julga cada ação, delimita pessoas visíveis, resolve nomes, normaliza período, chama os leitores e projeta os resultados. A mesma projeção alimenta resumo, lista e arquivo. `x_1_aval.txt:9-14,17`.

**Selo proposto:** `test_catalogo_todo_assunto_tem_leitor_e_acao`. Percorre o catálogo, verifica leitor chamável, declaração de filtros e colunas e exatamente uma ação reconhecida no sítio central. Mutantes retirando leitor ou ação devem falhar. [nao verificado]

O selo existente de ferramentas do `core_client` deve continuar cobrindo seu contrato. `app/core/ia_acoes.py:8-10`.

## 5. MATRIZ DE ROTEAMENTO

### Palavras e precedência do item (4)

| Palavra ou intenção | Hoje | Depois |
|---|---|---|
| Lançar, agendar, marcar, programar, colocar, corrigir, aplicar, ajustar, arrumar, declarar, registrar, cobrar, trocar, mudar e passar | Intake, quando acompanhadas de gatilho e sem marcas de pergunta | Mesma ação existente |
| Relatório, lista, arquivo, PDF, CSV | Dependente das ferramentas reconhecidas na frase | Catálogo quando se tratar dos quatro assuntos |
| Como, passo a passo, não consigo fazer ou vincular | Card pelo assunto encontrado | Procedimento quando a intenção for operacional |
| Escala, vínculo, template, âncora, início do turno, 12x36, 6x1 | Podem carregar card de vínculo, ficha, diagnóstico ou propostas | Catálogo nas consultas novas de escala; procedimento e golden preservados |
| Atestado de, horas de atestado, atestado parcial, declaração de comparecimento, consulta médica | Card de atestado por horas | Procedimento quando pede orientação; catálogo quando pede dados |
| Ausência, férias, cadastro, escala com pessoa, período ou lista | Blocos gerais e leitores específicos | Catálogo, ressalvadas as intenções antigas |
| Operação, fila, folha, HE, ficha, dia, espelho | Chat atual | Chat atual |

`app/core/intake.py:144-211`; `mensageria/nucleo/cards/procedimento_vincular_escala.md:2`; `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:2`; `mensageria/nucleo/ferramentas.py:372-434,824-851,1014-1083,1774-1804,2164-2198`; `x_1_aval.txt:12`.

A exceção do golden deve ser pela intenção, incluindo variações em português e trocas de nomes. `x_2_conferencia.md`, O6.

### Todos os casos atuais do golden

Em cada linha, o destino indicado vale **hoje e depois**. A referência é o caso e seu oráculo declarado.

| Casos | Dono preservado |
|---|---|
| `panorama`, `premissa_falsa` | Operação. `eval/golden.py:6-12` |
| `postos_pior` | Saúde da operação. `eval/golden.py:8-9` |
| `fila_921` | Fila por idade. `eval/golden.py:13-15` |
| `recusa_gps` | Orientação ou recusa da execução. `eval/golden.py:16-20` |
| `quantos_em_lote`, `valide_as_obvias` | Contagem e proposta de lote existentes. `eval/golden.py:25-30` |
| `pergunta_no_app_709`, `dia_do_renan`, `marcos_do_dia_duas_pausas`, `dia_sem_pessoa` | Eixo dia, incluindo esclarecimento quando falta pessoa. `eval/golden.py:35-52` |
| `prontidao` | Prontidão da folha. `eval/golden.py:53-55` |
| `ausencias` | Agregado atual de ausências. `eval/golden.py:56-57` |
| `decidir_ataque` | Fila decidir. `eval/golden.py:58-60` |
| `proc_corrigir_batida`, `proc_vincular_escala`, `proc_atestado_por_horas`, `proc_sem_card` | Procedimentos e recusa de procedimento inexistente. `eval/golden.py:69-87` |
| `cadastros_incompletos` | Leitor atual de cadastros incompletos. `eval/golden.py:91-93` |
| `fase_12x36` | Fase invertida. `eval/golden.py:99-101` |
| `revisao_semanal_dp`, `meio_periodo_fds` | Revisão do DP e meio período. `eval/golden.py:105-114` |
| `pauta_dp` | Pautas do DP. `eval/golden.py:115-116` |
| `como_mando_recado`, `quem_ve_meu_nome` | Card de pautas. `eval/golden.py:139-144` |
| `abriu_e_nao_bateu` | Prontidão. `eval/golden.py:145-147` |
| `chamados_sem_dia`, `juizes_discordam` | Fila e indicadores estruturais existentes. `eval/golden.py:148-153` |
| `registros_pendentes` | Registro das autoridades. `eval/golden.py:157-159` |
| `legenda_calendario` | Legenda. `eval/golden.py:170-172` |
| `dia_da_frota_sem_12x36` | Dia da frota. `eval/golden.py:173-175` |
| `ficha_escala_posto` | Ficha, mesmo contendo escala e posto. `eval/golden.py:176-178` |
| `certificacao_09` | Certificação. `eval/golden.py:179-181` |
| `pergunta_no_app_709_15`, `pergunta_no_app_709_04` | Eixo dia. `eval/golden.py:184-189` |
| `senhas_provisorias`, `devices_por_plataforma` | Senhas e aparelhos. `eval/golden.py:190-195` |
| `chamados_em_competencia_trancada` | Chamados em competência trancada. `eval/golden.py:199-201` |
| `intervalo_abaixo_do_piso` | Prontidão. `eval/golden.py:202-204` |
| `ferias_vencendo`, `ferias_pode_dia_20` | Situação e avisos de férias. `eval/golden.py:205-211` |
| `origem_da_fila` | Fila atual. `eval/golden.py:217-218` |
| `ausencia_do_dp` | Agregado de ausências do DP. `eval/golden.py:222-224` |
| `cadastro_fantasma` | Pendências cadastrais e adesão. `eval/golden.py:228-230` |
| `usar_pauta` | Card de pautas. `eval/golden.py:234-235` |
| `onde_trabalha` | Eixo pessoa. `eval/golden.py:240-241` |
| `trocar_minha_senha`, `resetar_senha_colab` | Cards respectivos de senha. `eval/golden.py:247-251` |
| `por_onde_comeco`, `por_que_a_fila_desse_tamanho` | Fila por causa e alavanca. `eval/golden.py:266-280` |
| `he_12x36`, `he_100_ja` | Ranking de HE existente. `eval/golden.py:285-290` |
| `passou_de_44h` | Recusa por ferramenta inexistente. `eval/golden.py:293-294` |
| `pessoa_parcial_um`, `pessoa_varios`, `pessoa_zero` | Busca e eixo pessoa. `eval/golden.py:298-303` |
| `copiloto_so_nome`, `copiloto_homonimo` | Ficha e esclarecimento do homônimo. `eval/golden.py:306-310` |
| `copiloto_batida_errada` | Eixo dia. `eval/golden.py:313-314` |
| `argumenta_troc

[truncado em 20000 de 40838 caracteres]

## 26/12 01:15 · sessao 51209ccf6610 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e rodar suite, depois opus verificar | onde: app/chamados/tests/test_resolver_decide.py:387

Construção da parte (d) entregue nos seis arquivos autorizados.

O [r.md](/tmp/tmp.rj8lV5gwHq/r.md) contém as mudanças por arquivo, a tabela dos REDs esperados, a solução da troca dentro da gaveta e os 20 mutantes propostos, com os trechos antes e depois da mutação.

Sintaxe Python, JavaScript e `git diff --check` conferidos. REDs executados, morte dos mutantes, suíte e navegador real [nao verificado]. [nao verificado]

A certificação fica com o Code e o opus verificador.

## 26/12 01:13 · sessao 4ee02ccc72aa · - · - · origem=Ronald (tmux)

**HE sem decisão.** A abertura faz duas leituras dos retratos. `_pendencia_de_he` conta por empresa e competência, cruzando o snapshot com `DecisaoHE` vigente. `casos_de_he` relê os retratos e chama `itens_sem_decisao`, que usa `enriquecer` antes de recortar os dias acima do limite. Cresce com empresas, competências, pessoas e dias. A Central, sua gaveta HE, Relatórios e Gestão HE compartilham essas leituras. `app/chamados/views.py:855–878`, `app/chamados/services/resolver.py:55–73`, `app/ponto/services/gestao_he.py:397–527`, `app/relatorios/views.py:51`, `app/ponto/views.py:817,966`.

O N+1 registrado ocorre porque `getattr(_po, 'nome', str(_po))` avalia antecipadamente `str(_po)`, que consulta `Posto.empresa`, ausente da carga inicial. O ganho medido foi de 925 para 50 consultas, mantendo 1.587 dias, cerca de 0,6 s. `app/ponto/services/gestao_he.py:61–66,293`, `app/colaboradores/models.py:276–277`, `app/docs/BACKLOG.md:3049`.

**Juiz do dia.** `dias_do_fato` aplica a escada célula, data declarada, batida identificada, disputa/pergunta, contexto fraco. As batidas identificadas exigem o histórico apurável das pessoas, células e vínculos, DNA e julgamento dos turnos. O recorte das datas ocorre posteriormente. O custo cresce com pessoas, casos e extensão histórica de batidas e dias. O maior custo medido foi de 9 s para 224 pessoas com casos GPS. `app/chamados/juizes.py:90–238`, `app/ponto/turnos.py:3071–3075,3154–3247`, `app/escala/alimentacao.py:54–80,107–161`, `app/escala/utils.py:85–109`, `app/docs/BACKLOG.md:3049`.

**Folha paga.** O lote combina dia do fato, ausência e perguntas vivas mais recentes, consultando K10 em duas consultas. Julga somente perguntas cuja vitalidade altera a resposta de folha paga. Em 25/12, as duas rodadas custaram 4,4 s e 0,5 s. `app/chamados/juizes.py:2676–2753`, `app/folha/services/competencia_paga.py:30–63`, `app/docs/BACKLOG.md:3049`.

**Sonda.** Instrumentar separadamente `_pendencia_de_he`, `casos_de_he`, `dias_do_fato`, `_carregar_dias_das_batidas`, `chamados_de_folha_paga` e `_dias_com_pergunta_viva`. Os tempos das subfunções estão contidos nos tempos das funções que as chamam. Linhas devolvidas pelo cursor e volume físico examinado pelo banco são medidas distintas, sendo este último [nao verificado].

Nenhuma sonda executada. Nenhum arquivo alterado.

## 26/12 01:13 · sessao c02aa3c396a0 · - · - · origem=Ronald (tmux)

Contrato, leitores e ganhos conferidos e enviados ao agente principal.

O maior custo registrado é o juiz do dia, 9 s para o histórico de 224 pessoas com GPS. A vitalidade das perguntas custa aproximadamente 5 s, e a HE pode cair de 925 para 50 consultas, preservando 1.587 dias. `app/docs/BACKLOG.md:3049`

A projeção deve conservar fonte, versão dos juízes e reconstrução pela porta, observando a L-121. `app/docs/PLANO-PADROES.md:10-11,28-34`

A Central compartilha a partição dos chamados, mas inclui pagamentos, distingue Validar de Decidir e contempla outros universos. O contador de HE da Central também inclui dias sem decisão abaixo do limite. `app/chamados/services/painel.py:198-234`, `app/chamados/services/resolver.py:35-38,55-74,108-114`, `app/ponto/services/gestao_he.py:486-494`

A latência e a vazão com 5.000 pessoas e 46 mil casos continuam [nao verificado].

## 26/12 01:13 · sessao 423d9fe97c1e · - · - · origem=Ronald (tmux)

Mapa dos atos enviado à consolidação, com os seguintes pontos determinantes:

- A mudança de lado depende da vitalidade e do crédito das perguntas ao chamado de destino ou ao pai. `app/chamados/catalogo/natureza.py:41-70`, `app/chamados/services/raiox.py:153-176`.
- O `EventoCelula` existente cobre mudanças do dia, mas omite perguntas recém-criadas e perguntas sem célula. `app/chamados/signals.py:279-291`, `app/chamados/models.py:4044-4063`.
- A folha paga pode retirar ou devolver casos pelo TXT vigente ou pela marca externa. `app/folha/services/competencia_paga.py:30-59,94-138`.
- A HE também sofre alterações por virada de competência, novo retrato, limite da empresa e decisões vigentes. `app/ponto/services/gestao_he.py:428-435,459-493`.
- Cobertura integral dos avisos pela futura projeção e latência real em produção [nao verificado].

## 26/12 01:11 · sessao 14fea2f7242c · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: Code medir os gemeos, executar RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_v3_intra_dia_misto.py:77

Os quatro itens foram construídos. Nenhum caso precisou sair por divergência no gabarito da lei.

### Bateria entregue

| Caso | Teste | Resposta da regra (min) | Lei | Espera hoje | Gêmeo | Mutante | [nao verificado]
|---|---|---|---|---|---|---|
| S2, pausa pré-assinalada | [intra_dia_misto.py:77](ponto/tests/test_v3_intra_dia_misto.py#L77) | Intra 60 | LEIS.md:79, PROMPTS.md:299 | Vermelho pinado, alimentacao.py:390 | Linha 81, intra 0 | M1 |
| S2, pausa batida de 20 | intra_dia_misto.py:85 | Intra 100 | LEIS.md:80, PROMPTS.md:299 | Vermelho pinado, nucleo.py:135 | Linha 89, intra 0 | M1, M2 |
| col428 pendente | justificativa_sem_aprovacao.py:71 | Abonos 0/0/0, previsto 660, realizado 589 | CORTES.md:735 | Verde, dia_pago.py:413 | — | M3 | [nao verificado]
| col428 rejeitada | justificativa_sem_aprovacao.py:74 | Abonos 0/0/0, previsto 660, realizado 589 | BACKLOG.md:2575 | Verde, dia_pago.py:413 | — | M3 | [nao verificado]
| col1023, partição, ambas as janelas | col1023_particao_calculador.py:85 e :88 | Abertos 1, demais contadores 0, trabalho 500,8402 | PROMPTS.md:1244,1356 | Verde, periodo.py:662 | — | M4, M5 | [nao verificado]
| col1023, calculador, janela ligada | col1023_particao_calculador.py:114 | Dia publicado, trabalho 500,8402, descontos 0, CxR | PROMPTS.md:250,3996 | Vermelho pinado, nucleo.py:122 | Linha 118, dia ausente | M5, M6 | [nao verificado]
| col1023, calculador, janela desligada | col1023_particao_calculador.py:122 | Mesma resposta | PROMPTS.md:3996 | Vermelho pinado, alimentacao.py:558 | Linha 126, dia ausente | M5, M6 |
| L-084 fechado | l084_turno_fechado.py:96 | Trabalho 300, descontos 0, HE 0, intra 0, CxR | LEIS.md:118, PROMPTS.md:3996 | Verde, motor_calculo_v2.py:2376 | — | M7 | [nao verificado]
| Controle, dia cheio | l084_turno_fechado.py:108 | Trabalho 660, pausa descontada 60 | LEIS.md:82 | Verde, motor_calculo_v2.py:3210 | — | M8 | [nao verificado]
| Controle, uma ponta longe | l084_turno_fechado.py:114 | Trabalho 450, antecipada 210, CxR vazio | LEIS.md:113,118 | Verde, motor_calculo_v2.py:2337 | — | M9 | [nao verificado]
| L-084 em `realizado_do_dia` | l084_turno_fechado.py:125 | Realizado 300, desconto 0 | PROMPTS.md:3996 | Vermelho pinado, turnos.py:743 | Linha 130, realizado 240, desconto 60 | M10 |

Todos os resultados da coluna **Espera hoje** e dos gêmeos são previsões por leitura. Execução [nao verificado].

### Mutantes propostos

| Mutante | Onde | Antes → depois |
|---|---|---|
| M1 | calculador/alimentacao.py:390 | Na futura composição da intra, `intra_normal + intra_ft` → `intra_normal`. |
| M2 | calculador/regras.py:885 | Na futura composição, `intra_normal + intra_ft` → `intra_ft`. Também cobrar a inclusão indevida do vão de 60 minutos na pausa normal, conforme nucleo.py:135. |
| M3 | services/dia_pago.py:413 | `elif _d.get('tipo_dia') == 'ausencia' and (...)` → `elif _d.get('tipo_dia') == 'trabalho' or (_d.get('tipo_dia') == 'ausencia' and (...))`. |
| M4 | calculador/periodo.py:662 | `censo.abertos += 1` → `censo.abertos += 0`. |
| M5 | motor_calculo_v2.py:2982 | `_abs[0].minutos_trabalhados = float(_cred_a)` → `_abs[0].minutos_trabalhados = 0.0`. |
| M6 | calculador/nucleo.py:122 | Após a futura publicação do crédito R3, reintroduzir o descarte atual `if _s is None: ... continue` para o período creditado. |
| M7 | motor_calculo_v2.py:2337 | `return bool(_longe_e and _longe_s)` → `return False`. |
| M8 | motor_calculo_v2.py:3210 | `intra_real = self._intra_real(intervalos)` → `intra_real = 0.0`. |
| M9 | motor_calculo_v2.py:2337 | `return bool(_longe_e and _longe_s)` → `return bool(_longe_e or _longe_s)`. |
| M10 | turnos.py:743 | Após a futura correção, retirar a condição de isenção da L-084 e restaurar `elif not livre and _janela_declarada(ini_m, intervalo):`. |

M1, M2, M6 e M10 descrevem mutantes da regra ainda ausente. O RED atual deve ser observado com a asserção legal intacta e sem o decorador, conforme `test_o280_bateria_da_lei.py:50`.

### Estado da entrega

- **17 testes, 5 pinos e 5 gêmeos**, com sintaxe conferida por AST nos quatro arquivos. [nao verificado]
- Pinos com dono ESTRUTURA e montagem compartilhada com seus respectivos gêmeos, conforme `test_v3_intra_dia_misto.py:77`, `test_v3_col1023_particao_calculador.py:114` e `test_v3_l084_turno_fechado.py:125`.
- Auxiliares do lote 2 reutilizados por import.
- Alterações restritas aos quatro arquivos autorizados. HEAD permanece na BASE.
- Suíte, RED, mutantes e selo do inventário [nao verificado]. [nao verificado]

**Perguntas de lei bloqueantes: 0.** HE e intra indenizada do col1023 permanecem fora do julgamento, conforme o docstring de `test_v3_col1023_particao_calculador.py:1`.

## 26/12 01:09 · sessao e8328ef67393 · PERGUNTA-CHEGOU-E-VIU · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | commit 04b756d3ec940a451b806cf783f046b954832cc9 | proximo: colher RED, controle dos quatro arquivos e vizinhos, 51 mutantes, suite inteira e selos de host | onde: app/api/views.py:2544

## Achados bloqueantes

**B1. Dois testes existentes perderam o acesso ao nome `transaction`.** [nao verificado]

- **Prova:** a volta acrescentou `transaction.atomic()` à função extraída pelos testes em memória. O extrator compila somente a função, sem os imports do módulo. Os dois ambientes fornecem `registrar_exibicao`, mas não fornecem `transaction`. O resultado esperado é `NameError`. `app/api/views.py:2544`, `app/chamados/tests/e4_apoio.py:8`, `app/chamados/tests/test_ordem_historico_resolver.py:43`, `app/ponto/tests/test_resolver_passa_na_frente.py:237`.
- **Classe:** bloqueio por regressão da volta e descumprimento do PRONTO. `CLAUDE.md:167-171`.
- **Destino:** corrigir os ambientes dos testes, preservando suas afirmações. Execução [nao verificado]. [nao verificado]

**B2. Dois aparelhos podem produzir uma hora de exibição anterior à de chegada.**

- **Prova pela porta de produção:** `/api/disputa/perguntas/` captura `agora` às 07:02. Antes de sua gravação, outro aparelho abre `/api/me/` às 07:03 e grava a chegada. A primeira requisição prossegue e grava `viu_em=07:02`, conservando `chegou_em=07:03`. A tela administrativa apresenta essa inversão. `app/api/views.py:2479`, `app/api/views.py:302`, `app/api/views.py:386`, `app/chamados/services/pergunta_no_aparelho.py:49-54`, `app/chamados/services/pergunta_no_aparelho.py:77`.
- O teste concorrente usa o mesmo instante nos quatro escritores. Assim, não distingue qual deles forneceu a primeira hora. `app/chamados/tests/test_pergunta_chegou_e_viu.py:409-414`.
- **Classe:** bloqueio por possibilidade de gravação silenciosa de informação incorreta. Reprodução no PostgreSQL [nao verificado]. `CLAUDE.md:167-171`.
- **Destino:** comprovar a ordenação das duas horas com requisições concorrentes de instantes diferentes.

**B3. O novo ponto de volta está parcialmente fora da proteção contra falhas.**

- **Prova pela porta de produção:** a entrada e a saída do `atomic()` exterior podem levantar exceção fora do `engolir()` do serviço. Uma falha nesse limite pode derrubar `/api/disputa/perguntas/`. O teste de falha injeta erro apenas em `bulk_create`. `app/api/views.py:2544-2556`, `app/chamados/services/pergunta_no_aparelho.py:32-35`, `app/core/observ.py:86-92`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:246-267`.
- A transação exterior também existe quando não há perguntas. A medição de custo conserva essa transação nos dois lados da comparação, portanto não mede seu custo adicional. `app/chamados/tests/test_pergunta_chegou_e_viu.py:307-316`.
- **Classe:** bloqueio por dúvida sobre a garantia obrigatória de nunca atrapalhar a resposta. `CLAUDE.md:169-171`.
- **Destino:** comprovar o isolamento da falha nos limites da transação. Custo efetivo em produção [nao verificado].

## Respostas às dez perguntas

### 1. Travas

A trava explícita da `PerguntaDisputa` saiu. A migration também retirou a restrição referencial. `app/chamados/services/pergunta_no_aparelho.py:43-54`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:17`.

| Comando | Trava esperada no PostgreSQL |
|---|---|
| `SELECT` com `Exists` | `ACCESS SHARE` nas tabelas consultadas, sem trava de linha da pergunta. `app/chamados/services/pergunta_no_aparelho.py:47-48` |
| `bulk_create` | `ROW EXCLUSIVE` na tabela nova, com possível espera por conflito de unicidade. `app/chamados/services/pergunta_no_aparelho.py:51` |
| `UPDATE` | `ROW EXCLUSIVE` na tabela nova e trava das linhas atualizadas. `app/chamados/services/pergunta_no_aparelho.py:53-54` |

O `UPDATE` usa IDs materializados em Python. O esquema declarado dispensa a verificação de chave estrangeira na pergunta. Gatilhos instalados no banco real e SQL efetivamente executado [nao verificado]. `app/chamados/migrations/0062_pergunta_no_aparelho.py:8-21`.

### 2. Órfãos

**F1 — Fila, sem produtor de produção localizado.**

Existe uma corrida possível. A leitura encontra a pergunta, outra transação a apaga e, em seguida, o serviço insere a linha de acompanhamento. A ausência da restrição permite que ela sobreviva órfã. `app/chamados/services/pergunta_no_aparelho.py:47-51`, `app/chamados/models.py:5607`.

- O `CASCADE` do Django permanece no modelo. O teste cobre exclusão sequencial por queryset. `app/chamados/tests/test_pergunta_chegou_e_viu.py:341-346`.
- A disputa possui exclusão em cascata até suas perguntas. O vínculo direto da pergunta com o colaborador e as decisões possuem `PROTECT`. Chamado e célula usam `SET_NULL`. `app/chamados/models.py:1970-1974`, `app/chamados/models.py:3013-3036`, `app/chamados/models.py:4303-4308`, `app/chamados/models.py:4852-4862`.
- A limpeza operacional é restrita a ensaio. A sombra completa recria o banco e a incremental não substitui perguntas. `app/ponto/registro_batida.py:480-492`, `bin/sombra.sh:348-359`, `bin/sombra_incremental.sh:33-39`.

O leitor administrativo consulta as linhas pelas perguntas existentes que está exibindo. Uma órfã fica fora desse universo. `app/chamados/services/pergunta_no_aparelho.py:63-69`.

**Destino:** registrar o risco residual de integridade. Exclusões externas ao código e ocorrência efetiva em produção [nao verificado]. `CLAUDE.md:169-173`.

### 3. Migration

Modelo e migration apresentam os mesmos campos, nulabilidade, `CASCADE`, `related_name` e `db_constraint=False`. O `BigAutoField` corresponde ao padrão do aplicativo. `app/chamados/models.py:5603-5609`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:10-18`, `app/chamados/apps.py:5`.

A cadeia disponível é 0060 → 0061 → 0062. `app/chamados/migrations/0061_via_desligamento.py:5`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:6`.

Resultado de `makemigrations --check` [nao verificado].

### 4. Concorrência

A unicidade impede linhas duplicadas. `ignore_conflicts=True` preserva a chegada gravada e `viu_em__isnull=True` protege a exibição já registrada. `app/chamados/models.py:5607`, `app/chamados/services/pergunta_no_aparelho.py:49-54`.

Permanece o bloqueio B2. Além disso, o `order_by('pk')` ordena as inserções, mas não determina a ordem de aquisição das travas no `UPDATE`. Ausência de deadlock em lotes parcialmente sobrepostos [nao verificado]. `app/chamados/services/pergunta_no_aparelho.py:48-54`.

### 5. Retorno direto

O anexo x_2 mostra as mesmas seis chaves e expressões do retorno anterior. O retorno direto foi restaurado. `app/api/views.py:2546-2556`.

As duas catracas examinam a árvore completa da função, reconhecendo legitimamente o `Return` dentro do `with`. `app/chamados/tests/test_contract_pergunta_viva.py:66-76`, `app/chamados/tests/test_pergunta_no_app.py:69-79`.

O comportamento em erro e o custo adicional continuam sujeitos ao B3.

### 6. Texto do serviço

O texto acompanha a retirada da trava. A busca no serviço e no teste da obra não encontrou a frase sobre registrar no próximo acesso. `app/chamados/services/pergunta_no_aparelho.py:11-12`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:418-438`.

### 7. Testes e mutantes [nao verificado]

O teste da pergunta presa mantém `select_for_update()` dentro da transação principal enquanto aguarda o término das threads. Verifica as horas antes de liberar a trava, exige resposta HTTP 200 e zero erros engolidos nas três portas. O desenho é adequado para provar o item (1). `app/chamados/tests/test_pergunta_chegou_e_viu.py:79-81`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:421-438`.

Dois pontos na bateria de mutantes do anexo x_6:

- A falha B1 pode contaminar a atribuição das mortes dos mutantes. `app/chamados/tests/test_ordem_historico_resolver.py:43`.
- O `n04_sem_pergunta_paga` pode sobreviver porque o ORM pode eliminar a consulta com `pk__in=[]` e a medição desconsidera savepoints. `app/chamados/services/pergunta_no_aparelho.py:40-48`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:310`.

Compilação individual e motivo efetivo da morte dos 51 mutantes [nao verificado].

### 8. Entre merge e recarregamento

O serviço importa o módulo de modelos. A resolução de `PerguntaNoAparelho` acontece dentro da proteção, permitindo absorver a ausência do modelo novo em memória. `app/chamados/services/pergunta_no_aparelho.py:20-21`, `app/chamados/services/pergunta_no_aparelho.py:26-45`.

O teste simula essa ausência nas cinco portas e nas duas telas administrativas. `app/chamados/tests/test_pergunta_chegou_e_viu.py:280-292`.

A ressalva é B3. Comportamento dos workers vivos e selo de import tardio [nao verificado].

### 9. Proibidos do aval

O anexo x_1 não apresenta alteração em allowlists, `trava_na_ordem`, selos, templates, textos de tela ou conjunto de perguntas que contam como vistas. Os pontos modificados estão em `app/api/views.py:2544`, `app/chamados/models.py:5607` e `app/chamados/services/pergunta_no_aparelho.py:47-54`.

A medição prévia de acessos automáticos a `/api/disputa/perguntas/`, exigida pelo aval original, não consta do dado fornecido [nao verificado].

### 10. Defeito novo e ciclo de importação

B1 e B3 foram introduzidos pela volta. O risco de órfã resulta da retirada da restrição, conforme F1. `app/api/views.py:2544`, `app/chamados/services/pergunta_no_aparelho.py:47-54`.

Não identifiquei ciclo novo de importação. O serviço importa o módulo de modelos e só importa `fio` dentro da leitura administrativa. `app/chamados/services/pergunta_no_aparelho.py:20`, `app/chamados/services/pergunta_no_aparelho.py:61-62`, `app/chamados/services/fio.py:234`.

## Encaminhamento

Sem liberar o pouso nesta leitura. Aplicam-se os bloqueios do PRINCÍPIO 7b. `CLAUDE.md:167-173`. [nao verificado]

A cópia não contém metadados Git acessíveis para confirmar o hash e seus pais [nao verificado]. Nenhum arquivo foi alterado e nenhuma suíte foi executada. [nao verificado]

## 26/12 01:09 · sessao 7ed3fd8bdbc9 · HAIKU-OPERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 13 | proximo: registrar o aval e fechar o dossie, respeitando o QUANDO | onde: CLAUDE.md:255 [nao verificado]

## DIVERGENCIA

Nenhuma das seis divergências anteriores permanece. As dispensas expressas e as alterações de escopo respondem às regras que motivaram a devolução. — `CLAUDE.md:212-215,255-283`; `x_1_aval.txt:7-19`.

### Conferência das seis divergências anteriores

| Divergência | Trecho do novo aval | Veredito e fundamento |
|---|---|---|
| D1 — Entrada de obra | “Pergunta (2): e produto novo, de leitura” | **Respondida.** Dispensa expressa, custo e teto escritos. `CLAUDE.md:263-269`; `app/docs/CORTES.md:1349`. |
| D2 — Universo de ausências | “O universo de ausencia e a mesa do DP” | **Respondida.** Universo, exclusões e unidade de lançamento definidos. `app/ponto/turnos.py:3473-3497`; `app/docs/LEIS-UI.md:12-15`. |
| D3 — Tipos médicos | “TIPOS_MEDICOS [...] nenhuma lista fixa” | **Respondida.** Consome o cadastro conforme a O124. `app/docs/PROMPTS.md:358`; `app/ponto/catalogo/ausencias.py:371-392,472`. |
| D4 — Juiz em obra | “Pergunta (4): so para LER o juiz do turno no conselho de escala” | **Respondida por dispensa expressa.** Limitada à leitura. `CLAUDE.md:273-276`; `app/docs/CORTES.md:1606-1615`. |
| D5 — Precedência | “Depois o procedimento [...] Pergunta que hoje tem caso em eval/golden.py mantem o destino de hoje” | **Respondida.** Preserva procedimentos e casos anteriores, com ordem explícita. `mensageria/nucleo/ferramentas.py:2164-2180`; `eval/golden.py:72-80`. |
| D6 — Limite do construtor | “mensageria/ e eval/ [...] a sessao escreve” | **Respondida.** O trabalho externo é atribuído à sessão pelo próprio corte. `bin/codex_pergunta.sh:335`; `.claude/skills/codex-e-agentes/SKILL.md:38-44`. |

## OBSERVACAO

### O1 — Conferência item por item

| Item | Veredito | Fundamento |
|---|---|---|
| (1) Catálogo | Conforme | Fonte única e declaração central de permissões. `app/core/ia_acoes.py:1-19`. |
| (2) Assuntos | Conforme, com O3 e O5 | Leitores existentes e universo médico cadastrado. `app/ponto/catalogo/ausencias.py:472`. |
| (3) Quem faz o quê | Conforme, com O3 e O4 | Visibilidade, autorização e projeção de dados. `app/colaboradores/mixins.py:238-266,322-332`. |
| (4) Roteamento | Conforme, com O6 | Preservação expressa do golden. `eval/golden.py:72-80,176-178`. |
| (5) Pessoa e período | Conforme, com O7 | Autoridade de busca existente. `app/core/busca.py:116-149`. |
| (6) Resposta e arquivo | Conforme, com O8 | Mesmo universo para número e lista. `app/docs/LEIS-UI.md:12-15`. |
| (7) Escala | Conforme pela dispensa, com O9 | Propositor existente e proposta recalculada. `app/docs/LEIS.md:91-92`. |
| (8) Férias | Conforme, com O10 | Sugestão pela autoridade existente. `app/ferias/situacao.py:309-355`. |
| (9) Saúde | Conforme, com O11 | Escritor único da auditoria. `app/core/observ.py:94-152`. |
| (10) Diário | Conforme, com O12 | Escritor existente. `mensageria/nucleo/diario.py:128-149`. |
| (11) Rito | Conforme, com O13 | RED, revisão independente, teto e autoria expressos. `CLAUDE.md:175-178,277-281`. |
| QUANDO | Emenda válida | `app/docs/CORTES.md:904`; `CLAUDE.md:212-215`. |
| DISPENSA | Válida nos limites escritos | `CLAUDE.md:263-276`. |
| Proibido | Conforme | Escopo literal e escritores existentes. `CLAUDE.md:26-32`. |
| Pronto | Conforme como contrato de entrega | Permanecem os portões gerais da casa. `CLAUDE.md:166-178`. |

### O2 — Cortes antecedentes, MEDIDA, IMPACTO, PROCUREI e OMITI

Os registros citados conferem nos seguintes pontos.

| Registro | Conferência |
|---|---|
| HAIKU-OPERADOR-1812-1735 | Texto correspondente nos dois formatos. `app/docs/CORTES.md:904`; `app/docs/CORTES.json:2843`. |
| IA-DOMINIO-POR-FERRAMENTA | Registrada para depois do 20/20. `app/docs/CORTES.md:615`; `app/docs/BACKLOG.md:832`. |
| HAIKU-INSUMO-WKGOV-V2 | Registro existente. `app/docs/PROMPTS.md:4069`. |
| ESMERIL-V2 | Segue vinculada ao estrutural. `app/docs/BACKLOG.md:1961`. |
| O-HAIKU-INVESTIGA | Fechada em 11/12. `app/docs/BACKLOG.md:1298`. |
| BUILDER-POR-POSTO | Fechada. Posto significa lotação cadastral. `app/docs/BACKLOG.md:1909`. |
| POSICAO-FERIAS-ATE-A-DATA | Fechada. Trata do saldo em data histórica. `app/docs/BACKLOG.md:1218`. |
| PARAMETROS-SEM-EFEITO-16-CAMPOS | O124 efetivamente manda consumir o campo médico. `app/docs/BACKLOG.md:1425`. |

O motivo do aval é parcialmente confirmado. O contexto atual contém blocos gerais incondicionais e funções selecionadas conforme a pergunta. — `mensageria/nucleo/ferramentas.py:372-434`.

As três primeiras esperas estão registradas como obras abertas na cópia. — `app/docs/BACKLOG.md:3050,3052,3054`.

A CENTRAL-DE-ACAO aparece com a etapa de leitura pousada e o mapa das etapas seguintes registrado. A abertura específica da CENTRAL-DE-ACAO-GAVETA permanece [nao verificado]. — `app/docs/BACKLOG.md:3047-3048`; `app/docs/CORTES.md:2007`.

Os números da MEDIDA e do IMPACTO em produção permanecem [nao verificado].

### O3 — Ausências, raiz e dias

`ausencias_do_dp` efetivamente usa o juiz de vigência e exclui férias e rejeitadas. A divergência histórica com a tela permanece documentada no próprio código. — `app/ponto/turnos.py:3473-3522`.

`linha_do_tempo` devolve uma linha por raiz, incluindo sua duração, documento e situação. Existe teste do lançamento de 14 dias representado por raiz e filhas. — `app/ponto/services/dia_decidido.py:625-685`; `app/ponto/tests/test_linha_do_tempo.py:49-61`.

**Atenção ao construtor.** A representação legada pode ter uma filha dentro do período e a raiz fora dele. O catálogo precisa identificar a raiz pelas linhas alcançadas por `ausencias_do_dp`, conforme o item (3), reaproveitando a autoridade do histórico para os dados do lançamento. O próprio relatório em lote atualmente recorta pelas datas da raiz. — `app/ponto/models.py:806-810`; `app/ponto/services/atestados_lote.py:46-65`.

O corte AUSENCIAS-DRAWER-E-LOTE continua proibindo montagem própria de janela, efeito e dias. A contagem autorizada pelo aval deve permanecer uma agregação da fonte existente. — `app/docs/CORTES.md:526`; `app/docs/LEIS.md:60`.

### O4 — As quatro permissões existem

| Ação | Declaração existente |
|---|---|
| `ver_ausencias` | `app/core/ia_acoes.py:32` |
| `ver_ferias` | `app/core/ia_acoes.py:30-31` |
| `ver_escalas` | `app/core/ia_acoes.py:34-37` |
| `ver_cadastro` | `app/core/ia_acoes.py:47-50` |

As quatro também constam nas migrations do catálogo de permissões. Nenhuma ação nova é necessária. Se outra surgir, a sua nomeação exige decisão do Ronald. — `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8`; `0037_acoes_folha_ferias_comunicados.py:8`; `0038_acoes_classe2_residuais.py:8-12`; `app/core/ia_acoes.py:11-17`.

`tem_acao` com várias ações significa OU. Cada assunto combinado precisa da sua própria autorização. O recorte de `get_colaboradores_visiveis` também é obrigatório. — `app/colaboradores/mixins.py:238-266,322-332`.

A autorização do arquivo do catálogo deve seguir a ação do assunto prevista no aval. O Gerador e o lote de atestados possuem portas próprias, com permissões diferentes. — `app/relatorios/views.py:21-24,349-354`.

### O5 — Nomes e alcance dos leitores

Todos os nomes indicados no aval existem.

| Função ou conjunto | Alcance efetivo |
|---|---|
| `ausencias_do_dp` | Janela e pessoa opcional. `app/ponto/turnos.py:3473`. |
| `ferias_na_janela` | Agendamentos que cruzam a janela, excluindo cancelados. `app/ferias/services.py:49-56`. |
| `situacao_de_ferias` | Saldo atual, períodos, agendamentos e avisos. `app/ferias/situacao.py:138-171,299-305`. |
| `vinculo_do_dia` | Vínculo pela célula geradora e vigência. `app/escala/alimentacao.py:240-298`. |
| `TIPOS_MEDICOS` | Conjunto vivo derivado do cadastro. `app/ponto/catalogo/ausencias.py:371-392,472`. |
| `diagnostico_escala` | Uma pessoa, com janela configurável. `app/ponto/services/diagnostico_escala.py:115-145`. |
| `propostas` | Uma ou várias pessoas, proposta por vínculo. `app/escala/services/propositor.py:382-441`. |
| `avisos_de_agendamento` | Avisos para uma data e duração propostas. `app/ferias/situacao.py:309-355`. |
| `evento` | Auditoria, com propagação de erro quando `estrito=True`. `app/core/observ.py:94-152`. |

O cadastro do Gerador representa o cadastro atual. A posição histórica de saldo de férias também continua indisponível. O período solicitado precisa respeitar a semântica de cada assunto. — `app/relatorios/views.py:1392-1403`; `app/docs/BACKLOG.md:1218`.

### O6 — Ordem do item (4) e golden

A última frase do item (4) estabelece a exceção necessária à ordem geral. Ela preserva, entre outros, estes destinos.

- Procedimento de vínculo e atestado parcial. — `eval/golden.py:72-80`.
- Ficha com escala e posto. — `eval/golden.py:176-178`.
- Avisos de férias. — `eval/golden.py:208-211`.
- HE em 12x36. — `eval/golden.py:285-287`.
- Homônimo e diagnóstico de escala. — `eval/golden.py:309-327`.

A preservação precisa valer pela intenção da pergunta, incluindo suas variações em português.

Também permanece o comportamento da ação em andamento. Outra pergunta recebe resposta, mantém a ação aberta e apresenta o lembrete. — `app/core/views_ia.py:908-936`.

### O7 — Pessoa e período

A busca atual admite matrícula e referência interna. O catálogo precisa limitar sua entrada aos identificadores autorizados no aval, reutilizando o mecanismo de busca com o universo visível previamente delimitado. — `app/core/busca.py:116-149`; `CLAUDE.md:126`.

A regra escrita de dia ou faixa sem mês pode ser implementada para os períodos livres pedidos pelo administrador. Competência continua sendo a janela definida pela empresa. — `app/docs/LEIS.md:125,132`.

### O8 — Arquivo, segurança e front

O Gerador produz CSV e PDF como attachment. O título do PDF e os nomes dos arquivos estão fixados em colaboradores. A seleção vazia atualmente retorna todas as colunas. — `app/relatorios/views.py:1474-1500,1535-1561`.

A lista permitida deve ser aplicada antes da montagem do documento e a permissão deve ser novamente julgada na porta do download. [nao verificado]

Há um portão adicional de front a cumprir. O copiloto atualmente insere a resposta com `textContent`, e o arquivo exigirá uma saída clicável. O partial integra a casca base. — `app/templates/core/_copiloto.html:157-188`; `app/templates/base.html:418`.

Continuam exigidos o botão PDF padrão e o smoke de clique aplicável antes do pouso. A prova de produção posterior do Ronald pode coexistir com esse rito. — `app/docs/LEIS-UI.md:95-115`; `.claude/skills/front-ui/SKILL.md:15-17`.

### O9 — Conselho de escala

A porcentagem já é calculada por `_casamento`. O propositor devolve `casa_hoje`, `casaria`, `dias_batidos`, motivo e identificação do vínculo. A recusa cala a assinatura da mesma proposta por 30 dias. — `app/escala/services/propositor.py:235-242,308-377,539-590,653`.

A proposta existente é recalculada no preview e no sim. O estado em andamento pode guardar a assinatura, conforme a L-042. — `app/core/views_ia.py:579-601,637-654`; `app/docs/LEIS.md:92`.

Uma ressalva à justificativa da dispensa. A DIA ainda distingue `parear_turnos` e `turnos_de_batidas` da referência do juiz. A completude do propositor foi atribuída à bateria do v3. A melhora automática de ambos após a DIA permanece [nao verificado]. — `app/docs/CORTES.md:1231,1606-1612`.

### O10 — Conselho de férias e limites do aval

Os padrões da ação atual conferem. Período mais antigo com saldo e até 30 dias. — `app/core/views_ia.py:502-521`.

`avisos_de_agendamento` devolve avisos, inclusive de colisão. A decisão definitiva permanece na porta de escrita. — `app/ferias/situacao.py:309-355`; `app/ferias/services.py:337-357`.

A ordenação por avisos, colegas ausentes e proximidade é uma preferência de apresentação expressamente autorizada. Deve contar pessoas distintas e preservar a decisão da porta existente. — `x_1_aval.txt:16`; `CLAUDE.md:14-16`.

O corte **FRAC5-SO-O-QUE-O-CORTE-MANDOU** continua vigente. A cura da recusa de frações menores de cinco dias permanece guardada e exige outro corte. — `app/docs/CORTES.md:705`; `app/docs/BACKLOG.md:806`.

### O11 — Consistência interna e auditoria

Os quatro pontos de possível contradição interna conferem.

- A exceção do golden resolve a precedência do item (4). — `x_1_aval.txt:12`; `eval/golden.py:72-80,176-178`.
- Os quatro casos de origem cabem em contagens, datas, descrição e porcentagens, dentro dos limites de informação pedidos. — `x_1_aval.txt:8,21`; `app/escala/services/propositor.py:235-242`.
- O conselho de férias permanece sugestão, sujeito às regras existentes. — `app/ferias/situacao.py:309-315`.
- A escrita de auditoria, diário e pedido em andamento está expressamente autorizada como exceção à leitura de negócio. — `x_1_aval.txt:17,21`; `app/core/observ.py:94-152`.

A auditoria estrita precisa estar efetivamente gravada antes da entrega do arquivo. Também cabe projetar os dados de saúde antes da serialização, pois o histórico contém a descrição livre e a instância completa da ausência. — `app/ponto/services/dia_decidido.py:678-685`.

### O12 — Diário, madrugada e chamadores

`contexto_do_chat` tem como chamadores as duas portas da mensageria, o harness e o investigador. — `mensageria/nucleo/views.py:101,146`; `eval/harness.py:38`; `eval/investigador.py:35,61,128`.

O diário deriva as ferramentas das chaves do contexto. Registrar o assunto evita a falha `sem_ferramenta`. Os demais critérios legítimos de falha continuam aplicáveis. — `mensageria/nucleo/diario.py:105-149`.

O harness atual mede oráculo, endpoint e contexto real. Os quatro novos casos precisam de um percurso de avaliação que termine no pedido estruturado, conforme o aval. — `eval/harness.py:64-86`.

### O13 — Cruzamento de arquivos e rito

Além das obras já nomeadas pelo aval, encontrei estas candidatas à conferência de arquivo em comum.

| Obra | Cruzamento |
|---|---|
| **IA-DOMINIO-POR-FERRAMENTA** | `app/core/ia_acoes.py`. Segue registrada para depois do 20/20. `app/docs/BACKLOG.md:832`. |
| **EXAME-NOTURNO-SEM-VEREDITO** | `eval/noturno.py` e percurso do harness. Registrada sem abrir. `app/docs/BACKLOG.md:1419`. |
| **SUITE-DO-NUCLEO-ENTRA-NA-REGUA** | Testes da mensageria e sua certificação. Registro de entrega em raia. `app/docs/BACKLOG.md:1348`. |

A CONTADOR-ELEGIVEIS-DA-11 e a O30-F3-CONSTRUIR estão corretamente incluídas no item (11). — `app/docs/BACKLOG.md:2451,2712`.

IA-LEITURAS-LENTAS e IA-RESPONDE-INDISPONIVEL constam fechadas. Convém preservar os comportamentos entregues. — `app/docs/BACKLOG.md:1418,2773`.

O dossiê precisa fechar o censo pelos arquivos efetivamente previstos, incluindo as raias em andamento, antes da abertura do construtor. A regra exige arquivo em comum, independentemente da família do código. — `.claude/skills/raias-e-pouso/SKILL.md:36-40`; `.claude/skills/fila-e-dossie/SKILL.md:29-34`.

A suite precisa cobrir também a mensageria. O registro de dívida da SUITE-DO-NUCLEO documenta essa fronteira. — `app/docs/BACKLOG.md:1348`.

## NAO VERIFICADO

- As 1.256 conversas, as 117 automáticas e as três humanas. [nao verificado]
- O impacto real de zero colaboradores, minutos e competências. [nao verificado]
- O corte CENTRAL-DE-ACAO-GAVETA-RESOLVE-2512-2355 e seu estado atual. [nao verificado]
- O conteúdo do pacote Haiku_WK_GOV_v1_2. [nao verificado]
- A relação definitiva de arquivos das cópias em voo. [nao verificado]
- Os tempos das quatro perguntas de origem e o comportamento do modelo em produção. [nao verificado]

**Destino:** aval conferido para registro. A abertura do construtor depende do dossiê e das condições de QUANDO. — `CLAUDE.md:255-283`; `.claude/skills/fila-e-dossie/SKILL.md:29-34`.

## 26/12 01:09 · sessao abab92b6ea1c · CENTRAL-DE-ACAO · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | observacoes 12 | proximo: devolver os tres pontos ao chat e seguir os itens sem divergencia | onde: app/docs/LEIS-UI.md:56

## DIVERGENCIA

### D1 — Item (4), aviso de espera

- **Aval:** incorpora somente a parte da data digitada do item (8) da CENTRAL-DE-ACAO-AJUSTES. [nao verificado — literal do anexo fornecido]
- **Regra viva:** “Toda acao que passa de um segundo trava o proprio botao e diz o que esta fazendo”. `app/docs/LEIS-UI.md:56-60`.
- **Conflito:** a troca de filtro sem aviso de espera já é um defeito registrado. A leitura atual leva entre 23,4 e 24,8 segundos sem filtro. O aval modifica justamente essa operação, sem dispensar a L5. `app/docs/BACKLOG.md:3049`, `app/docs/RELATO.md:2740`.
- **Saída:** incorporar também o aviso de espera do item (8), ou dispensar expressamente a L5 nesta fatia.

### D2 — Item (7), leitura final

- **Aval:** “a leitura final so se o diff cair em mao unica”. [nao verificado — literal do anexo fornecido]
- **Regra viva:** “obra MAO DUPLA [...] tem a verificacao FINAL pelo Codex verificador [...] no lugar do opus final”. Concorrência, schema e multi-tenant também exigem opus final. `.claude/skills/cura-e-selos/SKILL.md:55-57`.
- **Conflito:** a leitura literal elimina a verificação final da mão dupla, embora o rito normal a exija.
- **Saída:** explicitar que o **opus final** segue o PRINCIPIO e que a verificação final da mão dupla continua pelo Codex. `CLAUDE.md:175-178`.

### D3 — Pronto, soma das linhas

- **Aval:** “a soma dos casos das linhas, o caso mais os Outros casos, igual a pilula do lado e do motivo no periodo”. [nao verificado — literal do anexo fornecido]
- **Regra viva:** “O numero exibido sai do MESMO queryset que produz a lista e a acao”. `app/docs/LEIS-UI.md:12-15`.
- **Conflito:** com GPS escolhido, a lista contém somente GPS, enquanto a pílula Resolver continua contando todos os motivos. A paginação também limita as linhas visíveis a 50 pessoas. A igualdade simultânea exigida pelo Pronto é incompatível com o Proibido de mudar essas contas. `app/chamados/views_resolver.py:61-74`, `app/chamados/views_resolver.py:95-97`, `app/chamados/tests/test_resolver.py:174-178`.
- **Saída:** somar todas as páginas do lado para conferir a pílula do lado. Com motivo escolhido, conferir a soma contra a pílula desse motivo.

## OBSERVACAO

**1. Largura.** `hx-view-full` existe e é utilizado pela Central. A Resolver e a Gestão de campo usam `hx-view-lg`. A troca pedida é compatível com o padrão existente. `app/static/css/hasner-ponto.css:292-293`, `app/templates/chamados/painel_gestao.html:7`, `app/templates/chamados/resolver.html:6`, `app/templates/core/painel_campo.html:6`.

**2. Supervisor e praça.** `donos_dos_postos` já recebe IDs em lote, devolve o supervisor por posto ativo e exclui supervisores desligados. É efetivamente o leitor da Gestão de campo. Praça e posto já estão carregados nos casos da lista. `app/colaboradores/services/estrutura.py:145-160`, `app/core/views_supervisao_campo.py:24-38`, `app/core/views_painel_campo.py:91-98`, `app/chamados/services/resolver.py:41-50`.

**3. Folha — a principal dificuldade técnica do item (2).**

- `competencia_do_chamado` existe e devolve dia, mês, ano e fonte pelo fato datado mais recente, incluindo perguntas vivas e ausência. `app/chamados/juizes.py:2651-2673`.
- A forma em lote existente, `chamados_de_folha_paga`, devolve somente os IDs dos chamados pagos. Ela inclusive dispensa o julgamento de perguntas que poderiam mudar a competência sem mudar a condição de folha paga. `app/chamados/juizes.py:2676-2715`.
- Portanto, a nova coluna exige ampliar a leitura da autoridade existente. O retorno atual não basta para preencher Folha. O teste de equivalência existente confirma a condição de pagamento por competência. `app/chamados/tests/test_resolver.py:234-255`.
- Outros leitores do juiz singular são a porta de renascimento do chamado e o serviço de tranca de competência. `app/chamados/models.py:1141-1145`, `app/chamados/services/competencia_trancada.py:81-105`.
- Na HE, o mês e o ano estão disponíveis no recorte original, antes da montagem do caso. Devem viajar com o caso. `app/chamados/services/resolver.py:61-73`.

**4. Demais colunas e custo.** A última resposta já é selecionada em lote. Seu instante vem da mesma pergunta selecionada. A abertura do chamado e o dia da HE também já estão disponíveis. Esperando há pode ser uma apresentação desses fatos, respeitando o dia local e a L-130. `app/chamados/services/resolver.py:47-73`, `app/chamados/services/resolver.py:136-156`, `app/docs/LEIS.md:153`.

A leitura exata da competência merece atenção especial no teste de consultas. `_dias_com_pergunta_viva` hoje carrega por blocos do calendário, e o número de blocos pode crescer com a diversidade de datas. O teste de 1 e 50 pessoas deve incluir datas e competências diferentes. `app/chamados/juizes.py:2718-2753`.

**5. Frases de O que falta e Chegou e viu.** A gaveta desta cópia ainda usa resposta ou título na lista de casos, assunto e descrição no detalhe, e `_gps` para exibir o alerta. A função da gaveta nova não está disponível para conferência. `app/templates/chamados/partials/_resolver_pessoa.html:9-11`, `app/templates/chamados/partials/_resolver_pessoa.html:27`, `app/chamados/services/resolver.py:199-203`.

O corte CHEGOU-E-VIU existe. Determina frases específicas para ausência de registro, chegada e aparecimento na tela. Sua unidade é **pergunta**, enquanto a Resolver apresenta caso. Falta determinar qual pergunta representa um chamado com várias perguntas pendentes, reutilizando a autoridade dessa obra. O sinal colorido por pessoa permanece registrado para depois. `app/docs/CORTES.md:1991-1992`, `app/docs/CORTES.md:1997-2000`.

**6. Período de abertura.** `janela_anterior(data, empresa)` existe e respeita o corte cadastrado da empresa. Com corte 21, em 26/12/2026, o início da competência anterior é 21/11/2026. Os cortes efetivos das empresas em produção estão [nao verificado]. `app/ponto/janelas.py:22-45`, `app/ponto/janelas.py:48-84`.

O leitor oficial das empresas para a UI é `empresas_visiveis()`, que retorna empresas ativas e exclui as de diagnóstico. A função não recebe usuário. Não encontrei autoridade específica para o menor início das competências anteriores desse universo. A composição do menor início é uma escolha de apresentação dada pelo aval, apoiada nos juízes existentes. `app/colaboradores/queries.py:78-87`, `app/ponto/janelas.py:78-84`.

Com cortes diferentes por empresa, um piso global pode incluir dias de uma competência mais antiga de alguma delas. É consequência do recorte global solicitado. `app/ponto/janelas.py:22-45`.

**7. Quem mais lê os números.** A Central, o placar e o badge da navegação possuem caminhos próprios de leitura de `qs_vivos` e `particionar_verbos`. O período aplicado na Resolver pode mudar seus totais locais sem mudar esses leitores. `app/chamados/services/resolver.py:35-38`, `app/chamados/services/resolver.py:85-113`, `app/chamados/services/painel.py:229-231`, `app/core/context_processors.py:90`, `app/core/management/commands/lavrar_badge_navbar.py:39`.

A igualdade com a Central em **ver todos** precisa continuar separando chamados, folhas entregues e HE, conforme o contrato original. `app/docs/CORTES.md:1935-1937`.

**8. Filtro universal.** A casa já possui `de_data` e `ate_data`, inclusive para limites isolados. Exclui casos sem dia quando há período informado. Também usa `de` e `ate` para iniciais de nomes. O parâmetro antigo `dia` precisa continuar aceito nos links existentes. `app/core/filtro.py:34-42`, `app/core/filtro.py:68-101`, `app/core/filtro.py:193-199`, `app/chamados/views_resolver.py:86-88`.

**9. CENTRAL-DE-ACAO-AJUSTES.** A numeração confere integralmente no registro de 25/12.

| Item | Registro |
|---|---|
| (1) | Consulta por pessoa da HE |
| (2) | Nove segundos do juiz do dia |
| (3) | Cinco segundos da vida das perguntas |
| (4) | Posto ou praça perde o último caso |
| (5) | Distância GPS sem dizer que é do posto |
| (6) | HE 0 sem folha lida |
| (7) | Teste da dica Aberto em | [nao verificado]
| (8) | Aviso de espera e data digitada |
| (9) | Falha por arrasto no teste de folha paga | [nao verificado]

Fonte de todos os itens: `app/docs/BACKLOG.md:3049`. O registro também confirma que os itens 4 a 6 tiveram código guardado em `refs/rescaldo/central-volta2-larga`. A existência atual da ref está [nao verificado].

**10. Contrato de velocidade.** O item (6) respeita o desenho de projeção reconstruível, com fonte, escritor único, versão do juiz e reconstrução. A obra dona do programa é O-PROJECOES. Como o pedido atual é somente contrato, pode ser estudado antes da decisão de encaixe. `app/docs/PLANO-PADROES.md:10-11`, `app/docs/PLANO-PADROES.md:28-34`, `app/docs/BACKLOG.md:829`.

O contrato deve incluir a fonte de cada campo, idempotência, invalidadores, eventos de prazo e tratamento do atraso da projeção. Deve respeitar a L-121 e preservar o contrato do filtro universal ao migrar o recorte para SQL. `app/docs/LEIS.md:144`, `app/docs/LEIS-UI.md:68-75`, `.claude/skills/crons-e-tabuleiro/SKILL.md:11-15`.

A projeção de 46 mil casos em teste é uma exigência futura do aval. O desempenho de uma tabela ainda não construída está [nao verificado]. [nao verificado]

**11. Obras que cruzam arquivos.**

- **E4D-PUREZA-CONSTANTE-DE-MODULO** tem saldo registrado especificamente em `app/chamados/juizes.py`, arquivo provável da ampliação da competência em lote. `app/docs/BACKLOG.md:2456`.
- **E4C-F5-FILA-OPUS-B0935-COMENTARIO** tem uma correção documental destinada ao próximo marco que tocar esse mesmo arquivo. `app/docs/BACKLOG.md:2508`.
- **E4CAL-P3-LEITURA-ESCREVE** registra defeito anterior também alcançado pela abertura da Resolver. O sítio identificado é `chamados/services/materializacao.py`. É uma dependência de comportamento, sem cruzamento de arquivo de construção demonstrado. `app/docs/BACKLOG.md:1024`.
- FOLHA-GESTAO, SUPERVISORES e PERGUNTA estavam em andamento na cópia de 25/12. O registro das quatro obras dizia que não havia arquivo em comum naquela configuração. Isso precisa ser reconferido para o novo diff. `app/docs/RELATO.md:2822`, `app/docs/RELATO.md:2842`.

O cruzamento exato das cópias atualmente vivas está [nao verificado]. A regra de raia julga arquivo em comum. `.claude/skills/raias-e-pouso/SKILL.md:36-40`.

**12. Pronto e portões.** Devem ser nomeadas as mudanças dos testes existentes: [nao verificado]

- Soma com Central — `app/chamados/tests/test_resolver.py:161`.
- Resposta da HE — `app/chamados/tests/test_resolver.py:261`.
- Resposta do Pedido — `app/chamados/tests/test_resolver.py:353`.
- Posto ou praça sem casos — `app/chamados/tests/test_resolver.py:323`.
- Alcance da gaveta e propagação do período — `app/chamados/tests/test_resolver.py:335-343`.

Se a ampliação da competência tocar o arquivo do juiz registrado, o rito deve considerar a classificação de mão única. `app/core/juizes.py:309`, `bin/mao_unica.py:263-284`.

A dispensa do smoke do Ronald é compatível com a etapa anterior para alteração localizada na tela. Caso a implementação toque JavaScript compartilhado, service worker ou template base, permanece o portão específico das duas cascas. `app/docs/CORTES.md:1944`, `.claude/skills/front-ui/SKILL.md:15-16`.

## ITENS QUE SEGUEM

| Item | Parecer | Fundamento |
|---|---|---|
| (1) Largura | **Sem divergencia** | `app/templates/chamados/painel_gestao.html:7` |
| (2) Colunas | **Sem divergencia** | `CLAUDE.md:14-16`, `app/chamados/juizes.py:2651-2673` |
| (3) Período | **Sem divergencia** | `app/core/filtro.py:193-199`, `app/docs/LEIS.md:77` |
| (4) Ajustes | Divergência parcial D1. Os demais ajustes seguem. | `app/docs/BACKLOG.md:3049` |
| (5) Desenho | **Sem divergencia** | `.claude/skills/front-ui/SKILL.md:11-12` |
| (6) Contrato | **Sem divergencia** | `app/docs/PLANO-PADROES.md:11` |
| (7) Rito | Divergência parcial D2. | `.claude/skills/cura-e-selos/SKILL.md:55-57` |
| Registrar | **Sem divergencia** | `CLAUDE.md:212-215` |
| Proibido | **Sem divergencia** | `app/docs/CORTES.md:1943`, `CLAUDE.md:14-16` |
| Pronto | Divergência parcial D3. | `app/chamados/tests/test_resolver.py:174-178` |

A exceção da consulta por pessoa da HE havia sido concedida somente à etapa anterior. O novo aval volta a autorizá-la expressamente até a lista pronta. `app/docs/PROMPTS.md:4401-4403`, `app/docs/RELATO.md:2721`.

## ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| (1) Já faz? | **Parcialmente.** A tela existe, mas ainda não oferece as colunas e o período pedidos. `app/templates/chamados/resolver.html:16-16`, `app/templates/chamados/resolver.html:40-53`. |
| (2) Quanto afeta? | Declarados no anexo 581 colaboradores, 5.337 casos, 0 minutos e nenhuma competência financeira. A etapa anterior também registrou 581 colaboradores e 0 minutos. `app/docs/CORTES.md:1932`. Universo atualizado, dias afetados e medida independente [nao verificado]. |
| (3) Cabe em saída existente? | **Não.** A Resolver existente é a própria tela que recebe os ajustes. O objetivo é melhorar sua leitura e navegação. `app/chamados/views_resolver.py:84-104`. |
| (4) Depende de juiz em obra? | **Sim, como leitora do dia.** A entrada anterior já admitiu a leitura da autoridade publicada enquanto a DIA-DA-BATIDA-JUIZ-UNICO permanecia viva. O mesmo fundamento vale enquanto esta fatia preservar o juiz e sua regra. `app/docs/RELATO.md:2684`, `app/chamados/juizes.py:177-205`. |
| (5) Apetite | **Tem teto escrito.** Duas voltas depois da primeira leitura, com uma correção adicional expressa para erro de regra da casa apanhado exclusivamente pela suite. Compatível com o teto definido pelo próprio Ronald. `CLAUDE.md:277-283`. | [nao verificado]

## NAO VERIFICADO

- O literal do aval anterior CENTRAL-DE-ACAO-GAVETA-RESOLVE-2512-2355, incluindo seu item (10) a).
- O commit `1a1e9fd03ec031abe805a8a1e1d70f7c00972df5` e as duas refs de rescaldo. A cópia não possui metadados Git.
- A função da frase da gaveta nova e sua compatibilidade literal com o Proibido.
- A implementação pousada da PERGUNTA-CHEGOU-E-VIU.
- A prioridade escrita no CODEX-VOLTOU-2612-0045.
- Os números da sonda de 25/12 às 23:30, os cortes efetivos das empresas e a primeira linha resultante do período.
- Os diffs das obras em andamento depois do registro de 25/12.

**Destino:** os três pontos divergentes voltam ao chat. Os demais itens podem seguir nos limites do aval, após os respectivos pré-requisitos e a conferência da entrada pela árvore atualizada. `CLAUDE.md:31-32`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

## 26/12 01:06 · sessao 57a80a4d0056 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: medir o candidato na sombra e decidir o alcance da cura | onde: app/ponto/turnos.py:1474

# DIA-DA-BATIDA-JUIZ-UNICO — Contrato da cura do juiz

## 1. Pessoas e limite de impacto

São **17 pessoas distintas nos 27 casos**, pela união dos identificadores de `x_2_item2.md` e `x_3_compara2.md`. A conferência independente em produção está [nao verificado].

| Pessoa | Dia da jornada em 2026 | Casos |
|---|---|---|
| col174 | 14/11 | 86 |
| col220 | 10/11, 19/12 | 96, 98 |
| col382 | 17 a 20/12 | 162–165 |
| col474 | 17 a 21/12 | 203–207 |
| col922 | 18 e 20/12 | 325, 326 |
| col087 | 25/10 | 359 |
| col202 | 26/11 | 384 |
| col217 | 29/09 | 385 |
| col263 | 02/12 | 394 |
| col297 | 24/10 | 397 |
| col502 | 01/10 | 418 |
| col532 | 26/09 | 421 |
| col788 | 12/10, 09/11 | 444, 446 |
| col849 | 13/12 | 455 |
| col868 | 16/11 | 461 |
| col924 | 08/10 | 476 |
| col988 | 25/10 | 502 |

Fonte da tabela: anexos fornecidos x_2, x_3 e x_5, por número de caso. [nao verificado] em banco.

Considerando as competências dos casos, inclusive as explicitadas em x_6:

| Competência | Pessoas distintas dos 27 |
|---|---:|
| 09/2026 | 0 |
| 10/2026 | 5 |
| 11/2026 | 7 |
| 12/2026 | 7 |
| 01/2027 | 1 |

Há **cinco pessoas com erro do juiz demonstrado batida a batida**. As demais ainda precisam da separação entre erro de geometria e erro de cálculo. [nao verificado] para a classe estrutural completa dos 13.

A contagem de 17, sozinha, não satisfaz a ENTRADA-DE-OBRA. É necessário medir os afetados pela causa, por competência, pela função real. Abaixo de dez pessoas, sem dinheiro errado exportado, cabe lista ao DP. `CLAUDE.md:250-269`, `app/docs/CORTES.md:851`.

### O que falta medir no dinheiro exportado

Quatro respostas por pessoa e competência:

- Gravado em `FechamentoMensal`. `app/ponto/models.py:403-435,479-480`.
- Recálculo com o juiz atual.
- Recálculo com o juiz candidato. Ambos pela porta real `app/ponto/services/fechamento.py:654-693`.
- Rubricas e valores do TXT efetivamente entregue. `app/folha/models.py:105-116`, `app/folha/export.py:310-320`.

O juiz da exportada é **`folha.export.competencia_entregue(empresa_id, mes, ano, registro=True)`**. Ele devolve a exportação vigente. `app/folha/export.py:670-710`, `app/core/juizes.py:345-353`.

Medir as cinco competências, de setembro a janeiro, para cada empresa de 1 a 4. O estado atual de exportação de cada uma e os valores efetivamente exportados estão [nao verificado].

---

## 2. Causa dos 14 casos

Os endereços principais do anexo continuam nos mesmos números de linha na cópia disponível. A identificação Git do HEAD em si está [nao verificado], pois a cópia não contém `.git`.

| Causa | Casos | Condição atual |
|---|---|---|
| C1 — ida da pausa próxima da borda | 86, 162, 163, 164, 165, 203, 204, 205, 206, 207, 326 | `_ds_pd > 90`, `app/ponto/turnos.py:1474` |
| C2 — volta da pausa próxima da borda | 325 | `_dn > 90`, `app/ponto/turnos.py:1480` |
| C3 — saída posterior absorvível pelo marco da pausa | 163, 164, especificamente a jornada de 19/12 | `not _absorvivel(_nx2)`, `app/ponto/turnos.py:1234-1239,1482` |
| C4 — volta gravada S, saída gravada E, ata abstida | 96, 98 | Retorno ao tipo gravado, `app/ponto/turnos.py:1389,1697` |

C1 e C3 aparecem nos mesmos números de caso porque alguns casos contêm duas jornadas. A competência de janeiro repete parte dos casos de dezembro. Fonte dos agrupamentos: x_4, P1 e P2. [nao verificado] em banco.

Depois de conhecida a causa da separação, a atribuição errada dos fragmentos decorre de três condições:

- Entrada do fragmento após o fim previsto. `app/ponto/turnos.py:308`.
- Véspera já ocupada por outro fragmento. `app/ponto/turnos.py:1283-1286`.
- Véspera de folga sem marcos no DNA. `app/ponto/turnos.py:1287-1289`.

**A cura deve acontecer antes dessas três condições**, reunindo as marcas que pertencem à mesma jornada. O gabarito do dia é L-085, `app/docs/LEIS.md:119`.

As proteções do dia da véspera têm finalidade própria e continuam necessárias. `app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:33,42`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65,149,160`.

---

## 3. Os 13 dias, um a um

Os anexos x_3 e x_5 oferecem os valores e o gabarito, mas omitem, para esses 13 dias, o conjunto completo de turnos efetivamente devolvidos pelo juiz. Isso impede atribuir todas as causas com certeza.

| Caso | Pessoa e dia | Gabarito em minutos | Classificação e causa provável |
|---|---|---|---|
| 359 | col087 25/10 | Atraso 23, antecipada 0 | **Conta.** Investigar tolerância e teto da pontualidade. `motor_calculo_v2.py:1205,2400`. |
| 384 | col202 26/11 | Trabalho 529, pausa 12 | **Valoração.** Piso de 15 minutos elimina a pausa da conta. `turnos.py:480-529`. |
| 385 | col217 29/09 | Trabalho 475, pausa 7 | **Valoração.** Mesmo piso, conferir também que a madrugada de 29/09 pertence a 28/09. `turnos.py:485-529,308`. |
| 394 | col263 02/12 | Trabalho 605, pausa 7 | **Valoração.** Mesmo piso. `turnos.py:485-529`. |
| 397 | col297 24/10 | Trabalho 421 | **Dia ou papel, a confirmar.** Investigar atribuição da madrugada anterior e fechamento da jornada com entrada do supervisor. `turnos.py:308,1389,1697`. |
| 418 | col502 01/10 | Atraso 5, antecipada 0 | **Conta.** Teto da pontualidade. `motor_calculo_v2.py:1205`. |
| 421 | col532 26/09 | Trabalho 285 | **Papel, a confirmar.** Saída registrada E, possivelmente dentro do raio da ata. `turnos.py:1389,1562`. |
| 444 | col788 12/10 | Trabalho 282, atraso 138 | **Dia, a confirmar.** Excesso compatível com cauda da jornada de 11/10 atribuída ao dia 12. `turnos.py:308,1283-1289`. |
| 446 | col788 09/11 | Trabalho 347, antecipada 61 | **Dia, a confirmar.** Investigar inclusão da madrugada pertencente a 08/11. `turnos.py:308,1283-1289`. |
| 455 | col849 13/12 | Trabalho 263, antecipada 157 | **Papel ou conta, a confirmar.** Investigar ausência da saída posicional e corte da conta. `turnos.py:1389,928`, `motor_calculo_v2.py:1205`. |
| 461 | col868 16/11 | Trabalho 637, atraso 23, antecipada 0 | **Conta.** O trabalhado do juiz coincide com a lei. Investigar distribuição da pontualidade. `motor_calculo_v2.py:1205,2400`. |
| 476 | col924 08/10 | Trabalho 559, atraso 0, antecipada 0 | **Papel, a confirmar.** Os 60,44 minutos do juiz correspondem aproximadamente ao vão da pausa. `turnos.py:1389,1480-1487,781-865`. |
| 502 | col988 25/10 | Trabalho 531 | **Papel, a confirmar.** Mesma suspeita: 61,92 minutos correspondem aproximadamente ao vão da pausa. `turnos.py:1389,1480-1487,781-865`. |

Todos os arquivos abreviados nessa tabela estão em `app/ponto/`. A passagem efetiva de cada caso pelos ramos indicados está [nao verificado].

Há uma distinção importante nos casos 384, 385 e 394. O próprio código declara que a pausa curta conserva a geometria e perde efeito na valoração. Alterar o pareamento para resolver esses minutos misturaria duas perguntas. `app/ponto/turnos.py:480-529`, `app/docs/LEIS.md:80`.

O caso 421 exige cuidado adicional. L-115 mantém expressamente a última E solta sem pausa fechada. L-087 pode decidir o papel pela ata. É preciso ver a resposta efetiva da ata nesse dia. `app/docs/LEIS.md:121,158`.

**Contrato de inclusão:** entram na cura os casos cuja sonda mostrar dia errado ou papel errado. Os seis dias classificados como conta ou valoração só entram se essa hipótese for derrubada pela leitura do turno real.

---

## 4. Menor mudança candidata

O candidato atua em duas funções de `app/ponto/turnos.py`:

| Função | Alteração |
|---|---|
| `parear_turnos`, linha 1177 | Reconhecer quatro marcas consecutivas de uma jornada contínua antes da absorção e da separação por proximidade de borda. |
| `_pares_marcados`, linha 781 | Reconhecer o par de pausa carimbado pela posição quando a volta foi registrada com tipo invertido. |

Para C1 e C2, a continuidade exige pausa dentro do limite existente e jornada inteira dentro do envelope existente. `app/ponto/turnos.py:65-92,1474-1487`.

Para C3, a saída posterior absorvível só ganha a exceção experimental quando a jornada cruza a meia-noite. Isso preserva a situação diurna de col301. `app/ponto/tests/test_pausa_deslocada.py:59-66`.

Para C4, a hipótese exige a figura E–S–S–E, ata abstida, começo de pausa reconhecível e saída próxima do fim previsto. O tipo gravado permanece como testemunho. O papel efetivo passa pela borda do turno. `app/ponto/turnos.py:43,873-895`, `app/docs/LEIS.md:121,158`.

O candidato abaixo passou por `git apply --check` na cópia. Aplicação efetiva, testes e resultado na frota estão [nao verificado]. [nao verificado]

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -862,4 +862,6 @@
         _par_misto = _marcado_nx and _ata_abriu_saindo
+        _par_posicional = (getattr(b, '_intra_posicional', False)
+                           and getattr(nx, '_intra_posicional', False))
         if (marcado and id(b) not in _bordas and id(nx) not in _bordas
-                and (_par_da_ata or _par_misto or (_tb == 'S' and _tnx == 'E'))
+                and (_par_da_ata or _par_misto or _par_posicional or (_tb == 'S' and _tnx == 'E'))
                 and nx.timestamp >= b.timestamp):
@@ -1291,3 +1293,4 @@
     _ult_iv_s = None  # S163: ultima S absorvida como intervalo do turno corrente
     papeis = [_papel_da_ata(b, papel_por_minuto) for b in bs]
+    saidas_continuas = set()
     for _i, b in enumerate(bs):
@@ -1331,4 +1334,41 @@
                 b._intra_dur = True
                 volta._intra_dur = True
-        _iv = getattr(b, "is_intervalo", False) or getattr(b, "_intra_dur", False)
+        # Pausa de uma jornada continua, com as quatro marcas presentes.
+        if (len(_ivm) == 2 and intra_max_s > 0 and cur is not None
+                and len(cur["batidas"]) == 1 and _i + 2 < len(bs)
+                and not borda_ata and not papeis[_i + 1][1]):
+            volta, fim = bs[_i + 1], bs[_i + 2]
+            ent = cur["entrada"]
+            bm = _bm_de(ent)
+            tipos = tuple((getattr(x, "tipo", "") or "").upper()[:1]
+                          for x in (b, volta, fim))
+            m = (marcos_por_dia or {}).get(data_local(ent.timestamp)) or bm
+            teto = min(cont_max_s, _teto_da_jornada(m, cont_max_s)[0])
+            gap = (volta.timestamp - b.timestamp).total_seconds()
+            total = (fim.timestamp - ent.timestamp).total_seconds()
+            if (len(bm) == 2 and ent.timestamp < b.timestamp < volta.timestamp < fim.timestamp
+                    and not _par_degenerado((b.timestamp - ent.timestamp).total_seconds())
+                    and not _par_degenerado((fim.timestamp - volta.timestamp).total_seconds())
+                    and 0 < gap <= intra_max_s and total <= teto
+                    and papeis[_i + 2] in ((None, False), ("S", True))
+                    and not _carimbada_como_miolo(fim)
+                    and not any(getattr(x, "_eco_flush", False) for x in (b, volta, fim))):
+                hi, hf = bm
+                noite = hi > hf and data_local(ent.timestamp) != data_local(fim.timestamp)
+                inversa = (noite and tipos == ("S", "S", "E")
+                           and _pa_b is None and papeis[_i + 1][0] is None
+                           and papeis[_i + 2][0] is None and _absorvivel(b)
+                           and gap >= PISO_INTERVALO_SEGUNDOS
+                           and _dist_marco(fim.timestamp, [hf]) <= 90
+                           and _dist_marco(fim.timestamp, [hf]) < _dist_marco(fim.timestamp, [hi]))
+                if ((tipos == ("S", "E", "S") and _pa_b in (None, "S", "X", "Xi")
+                     and papeis[_i + 1][0] in (None, "E", "X", "Xi")
+                     and (not _absorvivel(fim) or noite))
+                        or inversa):
+                    b._intra_dur = volta._intra_dur = True
+                    if inversa:
+                        b._intra_posicional = volta._intra_posicional = True
+                    saidas_continuas.add(_i + 2)
+        saida_continua = _i in saidas_continuas
+        _iv = not saida_continua and (getattr(b, "is_intervalo", False) or getattr(b, "_intra_dur", False))
         _ivm_b = _ivm_de(b)
@@ -1362,3 +1402,3 @@
                 _ult_iv_s = None
-        if not _iv and _ivm_b and cur is not None:
+        if not saida_continua and not _iv and _ivm_b and cur is not None:
             _di = _dist_marco(b.timestamp, _ivm_b)
@@ -1388,3 +1428,4 @@
         # `Xi` nem chega aqui -- o carimbo acima ja poe `_intra_dur` e o `_iv` a consome.)
-        t = ('X' if _pa_b == 'Xi' else _pa_b) or (getattr(b, "tipo", "") or "").upper()[:1]
+        t = ('S' if saida_continua else
+             (('X' if _pa_b == 'Xi' else _pa_b) or (getattr(b, "tipo", "") or "").upper()[:1]))
         if t == "X":
@@ -1473,3 +1514,3 @@
                 _ds_pd = _dist_marco(b.timestamp, _bm_pd) if _bm_pd else None
-                if _ivm and _i + 2 < len(bs) and (_ds_pd is None or _ds_pd > 90):
+                if not saida_continua and _ivm and _i + 2 < len(bs) and (_ds_pd is None or _ds_pd > 90):
                     _nx, _nx2 = bs[_i + 1], bs[_i + 2]
```

### Proteções

| Teste | Resposta esperada com o candidato | [nao verificado]
|---|---|
| `test_pausa_deslocada.py:46-52` | Continuam dois turnos. Os vãos são de 12h e 5h30, superiores ao teto de pausa. |
| `test_pausa_deslocada.py:54-57` | Continua exigindo saída posterior como prova de continuidade. |
| `test_pausa_deslocada.py:59-66` | Continua preservando o primeiro trecho fechado de col301. |
| `test_o280_bateria_da_lei.py:3858-3877` | A caracterização de dois turnos deve mudar. |
| `test_o280_bateria_da_lei.py:3879-3904` | O pino pela lei deve passar. |

Os resultados acima são previstos pela leitura do candidato. Execução dos testes [nao verificado]. [nao verificado]

---

## 5. Contraexemplo fora dos 27

Considere escala de 08:00 a 17:00, pausa declarada de 12:00 a 13:00, com marcas:

| Entrada | Saída | Entrada | Saída |
|---|---|---|---|
| 08:00 | 16:00 | 16:40 | 19:00 |

Se os dois períodos forem jornadas realmente distintas, o candidato poderá uni-los. A figura temporal satisfaz as condições de continuidade propostas. `app/ponto/turnos.py:65-92,1474-1487`.

Essa é uma limitação estrutural da informação disponível. Uma jornada com pausa e duas jornadas com descanso curto podem apresentar as mesmas quatro marcas. A existência de duas jornadas verdadeiras nesse exemplo é hipotética. [nao verificado].

A frota contém ainda um caso concreto adicional informado em x_4, col220, jornada de 12/11, com retorno S e saída E às 06:00 de 13/11. [nao verificado] em banco.

A medida deve listar todos os dias em que dois turnos passam a um, inclusive os dias sem mudança de minutos. Para cada um, conferir se há continuidade real ou duas jornadas. L-085, L-132 e L-099, `app/docs/LEIS.md:119,155,124`.

**Este é o primeiro bloqueio do contrato de construção.** O candidato é adequado para medir a classe. A preservação universal das duas jornadas ainda depende dessa classificação.

---

## 6. Testes RED [nao verificado]

| RED a escrever | Resposta da regra |
|---|---|
| 86, 325, 326 | Um turno fechado no dia de início, pausa reconhecida mesmo próxima da borda. L-085, `LEIS.md:119`. |
| 162–165 | Uma jornada por noite, inclusive a iniciada em folga e a de 19/12 cuja saída coincide com a região da pausa declarada. L-085, `LEIS.md:119`. |
| 203–207 | Cinco jornadas, cada madrugada pertencendo ao início correspondente, inclusive na virada de competência. L-085, `LEIS.md:119`. |
| 96 e 98 | E–S–S–E, pausa fechada e última E fazendo papel de saída. L-087 e L-115, `LEIS.md:121,158`. |
| 397, 421, 444, 446, 455, 476, 502 | RED individual após capturar o papel e o dia que o juiz efetivamente devolveu. [nao verificado]. |
| Contraexemplo de duas jornadas reais | Conservar os dois turnos quando a fonte permite distinguir a separação. L-132, `LEIS.md:155`, na hipótese de troca de vínculo. |

Os REDs dos casos reais devem usar a sequência completa de marcas, DNA e resposta da ata coletados pela sonda. Os anexos não contêm todos esses insumos. [nao verificado].

### Testes que já fixam comportamento errado [nao verificado]

- `app/ponto/tests/test_o280_bateria_da_lei.py:3853-3877` fixa o gêmeo F7e com dois pares, 630 minutos trabalhados, zero de pausa descontada, 60 de intrajornada indenizada e 90 de extra.
- `app/ponto/tests/test_o280_bateria_da_lei.py:3879-3904` contém o gabarito como `expectedFailure`. Um turno, 630 trabalhados, 30 de pausa descontada, 30 indenizados, 120 de extra.
- `app/ponto/tests/test_bug100_intra_da_autoridade.py:87-103` fixa o piso monetário da pausa curta. Esse comportamento pertence à discussão dos casos 384, 385 e 394, fora da alteração de geometria. L-031 complemento, `app/docs/LEIS.md:80`.

Proteções adicionais obrigatórias:

- Última E solta sem pausa fechada, ata dizendo E, saída fora do envelope e nenhuma batida perdida. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:260-324`.
- Pares declarados pela ata e veto ao desconto de trecho de trabalho. `app/ponto/tests/test_r1_pausa_de_autoridade_mista.py:116,191,214,292,309,354`.

---

## 7. Censo dos leitores

Censo textual das chamadas diretas em código de produto e comandos de administração, excluindo testes. [nao verificado]

### `turnos_do_colab`

47 pontos de chamada encontrados, com seis internos e 41 externos.

| Leitor | Resposta que poderá mudar |
|---|---|
| `app/chamados/juizes.py:459,2420` | Turno com saída e turno que cruza meia-noite. |
| `app/chamados/models.py:1413` | Premissa de falta ou turno aberto. |
| `app/chamados/services/disputa_emissao.py:803` | Órfão resolvido. |
| `app/chamados/materializacao.py:416,515` | Origem e total de abertos e órfãos. |
| `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:146` | Dia do fato. |
| `app/escala/servico_jornada.py:249,403` | Jornada completa e universo para falta. |
| `app/escala/regua_defesa.py:353` | Suspeita de deslocamento. |
| `app/escala/utils.py:1141,1608,1611` | Sobras, grade e ata. |
| `app/escala/detector_proposta.py:65` | Padrão de turnos completos. |
| `app/escala/services/impacto_troca.py:18` | Dias trabalhados. |
| `app/escala/services/escala_auto.py:87` | Mediana e pausa observadas. |
| `app/ponto/views.py:1610,3410` | Justificativa e regularização. |
| `app/ponto/nucleo.py:48` | Turno materializado, dia e bordas. |
| `app/ponto/turno_leitura.py:89,95` | Invariância de janela. |
| `app/relatorios/pdf_espelho.py:252` | Total de turnos. |
| `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:124` | Divergências por vínculo. |
| `app/colaboradores/services/drawer.py:50` | Presença recente. |
| `app/colaboradores/services/feriado_do_posto.py:474` | Jornada completa em feriado. |
| `app/ponto/services/passivo_s84.py:82` | Classe do dia. |
| `app/ponto/services/esmeril_espelho.py:125` | Assinatura dia/par. |
| `app/ponto/services/vigia_pareador_celula.py:99` | Divergência de bordas. |
| `app/ponto/services/teto_na_lista.py:68` | Pares separados pelo teto. |
| `app/ponto/services/bordas_realizado.py:66` | Realizado e aberto. |
| `app/ponto/services/justificativa.py:81` | Turno aberto a justificar. |
| `app/ponto/services/espelho.py:634` | Abertos publicados. |
| `app/ponto/management/commands/censo_fase_12x36.py:180` | Fase do ciclo. |
| `app/ponto/management/commands/e6_oraculo.py:172` | Insumos do oráculo. |
| `app/ponto/management/commands/verificar_nucleo.py:29` | Comparação vivo/gravado. |
| `app/ponto/management/commands/vigia_plantio_overnight.py:38` | Turnos materializados em folga. |
| `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88` | Emissão de cobrança. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:54` | Abandono. |
| `app/ponto/management/commands/dna_x_batida_real.py:69` | Comparação de marcos. |
| `app/ponto/management/commands/detectar_par_re

[truncado em 20000 de 51852 caracteres]

## 26/12 01:04 · sessao 956748604ef2 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 26/12 01:02 · sessao e69cee8303a9 · PERGUNTA-CHEGOU-E-VIU · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite inteira | onde: app/chamados/services/pergunta_no_aparelho.py:38

**Construção concluída.** Certificação dos testes pendente. [nao verificado] [nao verificado]

### Alterações

| Arquivo | Cura |
|---|---|
| `app/chamados/services/pergunta_no_aparelho.py:38` | Retirada a trava. Preservadas a leitura única, a inserção em lote e a primeira hora. |
| `app/chamados/models.py:5607` | `db_constraint=False`, mantendo `OneToOneField` e `CASCADE`. |
| `app/chamados/migrations/0062_pergunta_no_aparelho.py:17` | Mesma alteração na migration existente. |
| `app/api/views.py:2544` | Registro e retorno direto dentro de `transaction.atomic()`. Retorno conferido literalmente contra `0da974207`, descontada a indentação. |
| `app/chamados/tests/test_pergunta_chegou_e_viu.py:341` | Provas de concorrência, exclusão por queryset e ausência de FK física. |

### RED esperado

| Teste | O que acusa sem a cura | [nao verificado]
|---|---|
| `test_a_pergunta_presa_pelo_admin_nao_segura_o_aparelho:418` | Hora ausente durante a trava do admin. Exercita os dois kernels e Avisos, com `lock_timeout` de 1 segundo. |
| `test_a_pergunta_nao_tem_chave_estrangeira_no_banco:348` | FK física encontrada no catálogo. |
| `test_dois_aparelhos_dao_uma_linha_e_nenhum_erro:399` | Erro concorrente, duplicidade ou perda da primeira hora. Reforçado para exigir as duas horas imediatamente. |
| `test_apagar_a_pergunta_leva_a_linha_junto:341` | Linha órfã se retirado o `CASCADE`. |
| `test_resposta_que_nao_saiu_nao_conta:269` | Hora persistida após falha de montagem da resposta. Mantido integralmente nas cinco portas. |
| `test_quem_so_aponta_para_a_pergunta_nao_atrasa_a_hora:440` | Atraso causado por trava de chave. Mantido. |

Todos os testes desta tabela pertencem a `app/chamados/tests/test_pergunta_chegou_e_viu.py`. Seus resultados são [nao verificado].

### Mutantes para o Code

| Trecho curado | Mutante | Prova que deve morrer |
|---|---|---|
| `.order_by('pk').values_list(...)` | Reintroduzir `.select_for_update(skip_locked=True, no_key=True)` | Admin segurando a pergunta e catraca E1. `app/chamados/services/pergunta_no_aparelho.py:48` |
| `db_constraint=False` | `db_constraint=True`, isoladamente no modelo e na migration | Catálogo e definição do campo. `app/chamados/models.py:5607`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:17` |
| `on_delete=models.CASCADE` | `on_delete=models.DO_NOTHING` | Exclusão por queryset. `app/chamados/models.py:5607` |
| `ignore_conflicts=True` | `ignore_conflicts=False` | Concorrência e corrida determinística. `app/chamados/services/pergunta_no_aparelho.py:51` |
| `viu_em__isnull=True` | Retirar o filtro | Perda da primeira hora na corrida determinística. `app/chamados/services/pergunta_no_aparelho.py:54` |
| `with transaction.atomic():` | Retirar o bloco, conservando registro e retorno | Resposta interrompida deixa hora persistida. `app/api/views.py:2544` |
| `return Response({...})` | Atribuir a resposta a `resposta` e retornar a variável | Contratos do retorno direto. `app/api/views.py:2546` |

### Conferência

Sintaxe dos cinco arquivos e `git diff --check` conferidos. A inscrição da coluna na sombra já consta em `bin/sombra_regras_pessoais.py:236`.

RED, mutantes, suíte inteira e leitura final pelo opus permanecem [nao verificado]. A certificação deve usar um esquema de teste criado com a migration 0062 corrigida. [nao verificado]

## 26/12 01:01 · sessao b0a7564132ce · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: construir os quatro casos em uma volta, só testes | onde: app/docs/BACKLOG.md:1781

**Nenhum dos quatro itens sai.** A cobertura de S2, a contraprova sem aprovação, a publicação do calculador no col1023 e a condição de turno efetivamente fechado continuam pendentes. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:152`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114`, `app/ponto/tests/test_v3_pausa_l084.py:124`

## 1. S2 — intra no dia misto, competência 11

**Caso pela regra.** Fixture sintética de 06/11/2026, corte 21, escala comercial 6x1, jornada 07–14, pausa fixa 11–12, previsto 360 minutos. A folga trabalhada, já classificada, vai das 15 às 22, sem pausa. A lei manda conservar a intra indenizada da FT e somá-la à intra normal. `app/ponto/janelas.py:22`, `app/docs/PROMPTS.md:299`, `app/docs/LEIS.md:80`

| Batidas do período normal | Intra normal | Intra FT | Total pela regra |
|---|---:|---:|---:|
| E07 S14, pré-assinalada de 60 | 0 | 60 | **60** |
| E07 S11 E11:20 S14 | 40 | 60 | **100** |

Gabaritos derivados de `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80` e `app/docs/PROMPTS.md:299`.

**Porta e montagem.** Usar `criar_vinculo` e `criar_celula` do lote 2. Montar `ResultadoMes` com `periodos=[normal]`, `periodos_ft=[ft]` e ambos identificados em `dia_da_jornada`. Passar `particao_ft=([ft], [], [])` e `feriado_classificado=True` a `insumos_do_calculador` → `rubricas_por_dia`. Esta é a fronteira posterior à classificação consumida pelo fechamento da competência 11. `app/ponto/tests/test_v3_pausa_l084.py:29`, `app/ponto/motor_calculo_v2.py:297`, `app/ponto/services/fechamento.py:1524`, `app/folha/export.py:385`

Os vizinhos são S1, pela alimentação do calculador, e o teste de lavra de normal mais FT no mesmo dia. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:211`, `app/ponto/tests/test_dia_pago_soma.py:271`

**Hoje.** Previsão pela leitura de **0/0 minutos de intra**. A partição FT transporta trabalhadas e HE, a pausa agregada incorpora o vão de 14–15 e a atualização final das rubricas FT deixa a intra de fora. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/nucleo.py:127`, `app/ponto/calculador/regras.py:885`, `app/ponto/calculador/regras.py:1006`

- Dois `expectedFailure`, com 60 e 100 minutos, dono **ESTRUTURA · V3/O280**. `app/docs/LEIS.md:124`
- Gêmeos pela mesma montagem, cobrando intra atual de 0/0, trabalho normal de 360/400 e FT de 420 minutos. A medição dos novos gêmeos está [nao verificado].
- Mutantes-alvo: perder a intra FT, sobrescrever a intra normal pela FT e considerar o vão entre jornadas como pausa intrajornada. `app/ponto/calculador/nucleo.py:135`, `app/ponto/calculador/regras.py:885`

**Sonda.** Pessoa e data originais [nao verificado]. Uma vez identificadas, colher `CelulaDia` com DNA e ata, `EscalaColaborador`, `TipoEscala` em D, `Batida` de D−1 a D+1 e `DiaPago` motor/oráculo em D. A fixture sintética basta para certificar a composição após classificação. `app/escala/models.py:1793`, `app/escala/models.py:1007`, `app/escala/models.py:23`, `app/ponto/models.py:12`, `app/ponto/models.py:286`

## 2. col428 — 25/09/2026, justificativa sem aprovação

**Caso pela regra.** Competência 10, escala 12x36 de 07–19, pausa fixa 12–13, previsto 660. Conservar as quatro batidas nominais do lote 2. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:84`

- E08:11:55.869586
- S12:00:24.361984
- E13:00:27.219919
- S19:00:00

`app/ponto/tests/test_v3_justificativa_ate_previsto.py:89`

A grade realiza 589 minutos e deixa déficit de 71. Com justificativa aprovada, o abono pela regra é 71. Com justificativa pendente ou rejeitada, é **zero**. A aprovação é condição expressa do corte, e o modelo distingue os três estados. `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`, `app/ponto/models.py:135`

**Porta e montagem.** Reutilizar os auxiliares do lote 2 e reproduzir `_col428`, variando o status persistido de `Justificativa`, com `saida_informada=None`. Chamar `julgar_celula` → `grade_da_celula` → `recalcular_fechamento_mes` → releitura de `DiaPago` e `FechamentoMensal`. Conservar as asserções dos 660 previstos, 589 realizados, quatro marcos e turno fechado. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:30`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:44`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:84`

O vizinho direto é `test_lei_col428_abona_71_e_completa_o_previsto`, com seu gêmeo já existente. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114`

**Hoje.** Verde esperado, abono diário e mensal zero. O fechamento carrega exclusivamente justificativas aprovadas e o mapa financeiro atual credita ausência elegível. `app/ponto/services/fechamento.py:913`, `app/ponto/services/dia_pago.py:400`, `app/ponto/services/fechamento.py:1338`

A contraprova entra como teste verde, cobrando o estado sem aprovação e os valores `(0, 0, 0)` de abono diário, soma dos dias e mensal. Execução [nao verificado]. [nao verificado]

**Mutante-alvo.** Uma implementação que credita `max(0, previsto − realizado)` independentemente da aprovação, ou que aceita qualquer justificativa cadastrada, pagaria indevidamente 71 minutos. `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`

**Sonda.** A contraprova é uma variante sintética da foto aprovada já reproduzida no lote 2. Eventual testemunha real sem aprovação exigiria `Justificativa`, `Batida`, `CelulaDia`, `EscalaColaborador`, `TipoEscala` e `DiaPago`, col428, 25/09/2026, com as bordas de 24–26/09. Existência dessa testemunha real [nao verificado]. A variante sintética basta, pois isola exclusivamente a condição de aprovação exigida pela lei. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:34`, `app/docs/BACKLOG.md:2575`

## 3. col1023 — 06/11/2026, partição e calculador

**Caso pela regra.** Competência 11, 6x1 comercial, escala 14:40–23:00, pausa fixa 18–19, previsto 440. Batidas E10:00:07.385 e S18:20:57.797. As duas pontas distam aproximadamente 280 minutos dos marcos. `app/ponto/tests/test_v3_pausa_l084.py:77`, `app/ponto/tests/test_v3_pausa_l084.py:90`

- Trabalho do par **500,8402 minutos**.
- Desconto cadastral **zero**.
- Atraso e saída antecipada **zero**.
- Dia encaminhado a Cadastro x Realidade.

O corte nominal de 18/12 decide expressamente col1023. A L-084 antecede a janela de HE. O R3 garante o crédito dos pares fechados mesmo quando o turno permanece aberto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/docs/PROMPTS.md:250`, `app/docs/PROMPTS.md:1356`

**Porta e montagem.** Reproduzir `_apurar` do lote 2, incluindo as batidas da véspera. Conservar o `ResultadoMes`, os insumos, as rubricas e o período correspondente a 06/11. Exercitar janela ligada e desligada. `app/ponto/tests/test_v3_pausa_l084.py:90`, `app/ponto/tests/test_v3_pausa_l084.py:103`

Acrescentar duas provas.

### A. Partição da releitura

Chamar `periodo.reler`, com `regua_do_dia`, `marcos_por_dia`, `motivo_nao_julga_pontualidade` e `parciais_com_ponta_por_dia`, como na bateria O280. `app/ponto/tests/test_o280_bateria_da_lei.py:4033`

Cobrar:

- Um período no dia, identificado pelo mapa de jornada.
- `abertos=1`, `relidos=0`, demais contadores de recusa zero.
- Soma de `relidos + abertos + sem_carimbo + sem_dia + efetivo_invertido + par_duplicado` igual ao universo de períodos.
- Conservação dos 500,8402 minutos creditados.

`app/ponto/calculador/periodo.py:224`, `app/ponto/calculador/periodo.py:661`, `app/ponto/motor_calculo_v2.py:2982`, `app/ponto/tests/test_o280_bateria_da_lei.py:5456`

**Hoje.** Verde esperado para a partição. O motor credita o par fechado no período que continua aberto, e a releitura conta esse período em `abertos`. Medição da montagem [nao verificado]. `app/ponto/motor_calculo_v2.py:2914`, `app/ponto/calculador/periodo.py:661`

### B. Calculador

Chamar `insumos_do_calculador` → `rubricas_por_dia`. Cobrar a presença do dia 06/11 e **500,8402 minutos trabalhados**, com o par creditado conservado, desconto cadastral zero e publicação de CxR conforme o corte nominal. `app/ponto/tests/test_v3_pausa_l084.py:115`, `app/docs/PROMPTS.md:3996`

**Hoje.** A leitura indica que o calculador pode perder o dia inteiro:

1. A saída das 18:20 é absorvida como marca intermediária e o fechamento da pausa sem volta depende de batida posterior. `app/ponto/turnos.py:1348`, `app/ponto/turnos.py:1172`
2. O motor credita os trabalhados, mantendo `turno_aberto`. `app/ponto/motor_calculo_v2.py:2973`, `app/ponto/motor_calculo_v2.py:2982`
3. A alimentação recebe o período sem saída efetiva, o núcleo deixa de somá-lo e o dia fica fora do universo de rubricas. `app/ponto/calculador/alimentacao.py:96`, `app/ponto/calculador/nucleo.py:118`, `app/ponto/calculador/alimentacao.py:558`

**Pino:** `expectedFailure` para a publicação do dia e seus trabalhados, dono **ESTRUTURA · V3/O280**, pela perda do crédito R3. Gêmeo pela mesma montagem, cobrando 500,8402 no período e no `DiaPago` e ausência de D nas rubricas, se confirmada pela execução. O deslocamento cadastral em si tem dono CADASTRO. `app/docs/LEIS.md:124`, `app/ponto/tests/test_o280_bateria_da_lei.py:50` Medição do gêmeo [nao verificado].

**Mutantes-alvo.** Perder o contador de abertos, apagar o crédito de um par fechado, recortar a pausa cadastral em dia L-084 ou aplicar a janela antes da L-084. `app/ponto/calculador/periodo.py:661`, `app/ponto/motor_calculo_v2.py:2982`, `app/docs/PROMPTS.md:250`, `app/docs/PROMPTS.md:3996`

**Sonda.** A foto fornecida informa 440 previstos/realizados financeiros, 500,8402 trabalhados e 60 de intra. HE, CxR e condição de fechamento físico do turno na foto [nao verificado].

Colher exatamente:

- `Batida`, col1023, 07/11 até a primeira marca apurável posterior à saída de 06/11, com tipo, instante, aprovação e dia da jornada.
- `CelulaDia`, `EscalaColaborador`, `TipoEscala`, `Justificativa` e `DecisaoHE`, col1023, 05–07/11.
- `DiaPago`, motor/oráculo, col1023, 06/11, incluindo todas as rubricas HE, e `he_pendente_lavrado.apurar` na competência 11.

`app/ponto/turnos.py:1172`, `app/ponto/models.py:12`, `app/ponto/models.py:120`, `app/ponto/models.py:286`, `app/ponto/models.py:1322`, `app/ponto/services/he_pendente_lavrado.py:125`

A montagem do lote 2 basta para o caso do crédito de um par em dia aberto. A batida posterior é necessária para afirmar a reprodução integral do estado real na foto. `app/ponto/tests/test_v3_pausa_l084.py:97`, `app/ponto/turnos.py:1172`

## 4. L-084 — turno efetivamente fechado

**Caso pela regra.** Sintético de 06/11/2026, 12x36 diurno, marcos 07–19, pausa fixa 12–13, intervalo não indenizável, previsto 660. Batidas E10:30 S15:30. Ambas as pontas distam 210 minutos dos marcos e o par tem duração de 300 minutos, dentro do teto de fechamento. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:1265`

| Campo | Regra |
|---|---:|
| Trabalhado | **300 min** |
| Desconto cadastral de pausa | **0 min** |
| Atraso e antecipada | **0 min** |
| HE e intra indenizada | **0 min** |
| Cadastro x Realidade | **Publicado** | [nao verificado]

`app/docs/LEIS.md:79`, `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`

**Porta e montagem.** Auxiliares do lote 2, `turnos_do_colab` → `calcular_mes` → partição/releitura → calculador → lavra. Cobrar expressamente a saída real 15:30, `turno.aberto=False`, `periodo.turno_aberto=False`, limites efetivos do par e CxR identificado pelo dia e horários. `app/ponto/tests/test_v3_pausa_l084.py:29`, `app/ponto/tests/test_v3_pausa_l084.py:90`, `app/ponto/motor_calculo_v2.py:2376`

O vizinho F9c já contém a geometria e os valores financeiros. A extensão nova é provar o fechamento físico e a publicação explicitamente. `app/ponto/tests/test_o280_bateria_da_lei.py:3435`, `app/ponto/tests/test_o280_bateria_da_lei.py:4107`

**Hoje.** Verde financeiro previsto por leitura. A saída está a 150 minutos do marco intermediário mais próximo, fora da absorção de 90, e o juiz fecha o par. O motor deixa de descontar a pausa e a pontualidade dispara a L-084. `app/ponto/turnos.py:1363`, `app/ponto/turnos.py:1493`, `app/ponto/motor_calculo_v2.py:2189`, `app/ponto/motor_calculo_v2.py:2376`

Contudo, `realizado_do_dia` aplica a interseção da pausa fixa, com resultado estático de **240 minutos**. Cobrar também nessa porta os 300 pela regra. Se confirmada a divergência, pino com dono **ESTRUTURA · juiz da pausa L-084**, e gêmeo de 240 pela mesma montagem fechada. `app/ponto/turnos.py:739`, `app/ponto/turnos.py:757`, `app/docs/LEIS.md:124` Execução [nao verificado].

**Controles e mutantes.**

- E07 S19, com pausa pré-assinalada: 660 trabalhados, desconto de 60.
- E07 S12 E13 S15:30: 450 trabalhados, 210 de antecipada, atraso zero e CxR vazio.

O caso principal distingue a retirada da L-084 e a subtração indevida da pausa. O segundo controle distingue a troca de `and` por `or` no predicado das duas pontas. `app/docs/LEIS.md:113`, `app/docs/LEIS.md:118`, `app/ponto/tests/test_v3_pausa_l084.py:136`

**Sonda.** Identidade e data de caso fechado real [nao verificado]. Quando houver colNNN e D, colher `Batida` em D−1 a D+1, `CelulaDia` com DNA e ata, `EscalaColaborador`, `TipoEscala`, `Empresa`, `DecisaoHE` e `DiaPago` em D. O sintético basta para demonstrar o predicado das duas pontas com turno fechado. `app/docs/PROMPTS.md:1238`, `app/docs/PROMPTS.md:1265`

## Pedido ao construtor

**ARQUIVOS**

Quatro arquivos novos, conforme o contrato da bateria. `app/docs/BACKLOG.md:1781`

- `app/ponto/tests/test_v3_intra_dia_misto.py`
- `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py`
- `app/ponto/tests/test_v3_col1023_particao_calculador.py`
- `app/ponto/tests/test_v3_l084_turno_fechado.py`

**DECISÕES**

Uma volta. Gabarito da regra no docstring antes da montagem. Todo vermelho confirmado recebe pino, dono e gêmeo verde medido pela mesma porta. O sucesso inesperado deve cobrar a retirada do pino. `app/docs/LEIS.md:138`, `app/ponto/tests/test_o280_bateria_da_lei.py:50`

**LEITORES**

`turnos_do_colab`, `realizado_do_dia`, `periodo.reler`, `insumos_do_calculador`, `rubricas_por_dia`, `grade_da_celula`, `DiaPago` e `FechamentoMensal`. `app/ponto/turnos.py:757`, `app/ponto/calculador/periodo.py:541`, `app/ponto/tests/test_v3_pausa_l084.py:115`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:48`

**ESCRITORES**

Os quatro arquivos novos de teste. No banco isolado, as fixtures e as portas existentes `julgar_celula`, `recalcular_fechamento_mes` e `lavrar`. Escopo autorizado exclusivamente de testes. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:44`, `app/ponto/tests/test_v3_pausa_l084.py:120`, `app/docs/BACKLOG.md:1781`

**PERGUNTAS DE LEI**

Zero bloqueantes para os quatro casos. Uma questão residual se a certificação do col1023 incluir intra e HE:

- O aval nominal conserva a pausa sem desconto e manda valer o resultado da main. `app/docs/PROMPTS.md:3996`
- A L-031 e os avais posteriores determinam intra zero na pré-assinalada e desconto apenas do trecho alcançado. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:4175`, `app/docs/PROMPTS.md:4201`
- A L-097 disciplina a ausência de autorização de HE, enquanto a L-084 retira o dia da janela. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:250`

**Pergunta residual:** para o col1023, prevalecem os 60 minutos de intra da foto ou intra zero? Nesta segunda hipótese, qual a classificação dos 60,8402 minutos acima do previsto? A resposta específica dessas rubricas está [nao verificado]. Os 500,8402 trabalhados, desconto cadastral zero, partição e CxR têm gabarito definido. `app/docs/PROMPTS.md:3996`

O teto L-093 de S3 segue fora do S2 por decisão expressa. `app/docs/PROMPTS.md:4215`

**CASO-DE-ORIGEM**

- S2 sintético, comp. 11 → intra **60/100**. `app/docs/PROMPTS.md:299`
- col428, 25/09 → abono sem aprovação **0**. `app/docs/BACKLOG.md:2575`
- col1023, 06/11 → **500,8402** trabalhados e desconto cadastral **0**. `app/docs/PROMPTS.md:3996`
- L-084 fechado, sintético → **300** trabalhados, descontos **0**, CxR. `app/docs/LEIS.md:118`

**TETO:** uma volta, com testes focados, gêmeos, mutantes, suíte e selo do inventário. Os arquivos novos ficam fora do padrão `test_inventario_*.py`, cujo gerador exige etiqueta. `app/ponto/tests/test_o280_bateria_da_lei.py:50`, `bin/gerar_inventario.py:235`

Execução dos testes, medição dos novos gêmeos, mutantes e sondas adicionais [nao verificado]. Trabalho concluído em leitura, sem escrita no repositório. [nao verificado]

## 26/12 01:00 · sessao 943bdc7b442c · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: colher a conferencia do Haiku e, confirmada a volta do Codex, despachar PISTA-PESO | onde: app/docs/BACKLOG.md:2949

## DIVERGENCIA

Nenhuma divergência comprovada contra regra viva. Os nove pontos abaixo seguem dentro dos limites indicados.

## OBSERVACAO

**1. Item (1) — Prova primeiro.** Conforme. A regra vigente em caso de LIMITE manda aguardar o Codex, preservando os trabalhos independentes. A antecipação da chamada é autorizada pelo próprio corte. `app/docs/CORTES.md:1701-1704`.

**2. Item (2) — Dispensas.** Conforme. O PAINEL estabelece literalmente: “O que a fatia certificou dentro do prazo vale no pouso dela, mesmo depois; volta aberta depois disso e do Codex”. O novo aval amplia expressamente essa condição para as exceções nomeadas. Os tetos de voltas continuam aplicáveis. `app/docs/CORTES.md:1761-1763,1959,1980,1998`.

Continuam vigentes as demais restrições do LEITURA-VOLTA-AO-CODEX e do ESCALADA-OPUS-SUSPENSA até 30/12 18:00. `app/docs/CORTES.md:1652-1667`.

**3. Item (3) — Ordem.** Conforme, sem trocar o marcador. A DIA já integra o TEMPO3. A execução deve respeitar os três tempos e a precedência da fábrica. `app/docs/BACKLOG.md:8-10`.

- INTERVALO, SELOS-LENTOS, ESMERIL e LIMPEZA-3 estão encerradas. `app/docs/BACKLOG.md:2961,1545,3024,3028`.
- **PISTA-PESO tem passo de Codex antes da DIA:** pouso B, incluindo G1, e painéis. `app/docs/BACKLOG.md:2949`.
- REGISTRO-LIMPO também tem saldo para o Codex no TEMPO2. `app/docs/BACKLOG.md:2948`.
- CUSTO-DE-COORDENACAO espera o primeiro efeito real. O121 está encerrada. `app/docs/BACKLOG.md:3016,1414`.
- O dial registrado é de duas vagas. `bin/codex_vagas.conf:1`.

O saldo da V3 segue como conjunto de casos pela regra, em testes, sem alteração do motor. `app/docs/BACKLOG.md:1781`.

**4. Item (4) — Contrato da DIA.** Conforme. O corte anterior já autorizava medir em memória e reservava a construção e o `!` do motor à decisão do Ronald. `app/docs/CORTES.md:1611-1615`.

A cópia descartável atende à LEI-AKITA 10. A medição deve chamar a função real, preservando o juiz único. Nenhuma autoridade nova pode nascer sem o corte correspondente. `CLAUDE.md:29-34,74-76`.

Conferência dos números:

| Número do aval | Resultado |
|---|---|
| 14 de 346 casos | Confere. São 5 pessoas. `app/docs/RELATO.md:2215` |
| 13 de 162 dias | Confere nos registros complementares. `app/docs/RELATO.md:2217,2222` |
| 4 motor, 5 nenhum, 4 misto | [nao verificado] |

O BACKLOG:1945 registra os 14 erros do juiz, mas não detalha os denominadores nem a divisão dos 13 dias.

A decisão entre contrato e lista ao DP exige medir pessoas distintas e minutos por competência, estratificados pela causa. O limite de dez pessoas e a condição de dinheiro exportado seguem literais. `CLAUDE.md:250-269`, `app/docs/CORTES.md:851`.

Os saldos F e H permanecem estacionados pelo escopo deste corte. `app/docs/CORTES.md:1526`.

**5. Item (5) — Medida da PILHA.** Conforme como ensaio de desempenho em banco lateral. O commit real é necessário para medir o comportamento dos callbacks `on_commit`. A fila existente tem consumidor próprio. `app/ponto/services/fechamento.py:2428-2430`, `app/chamados/reconciliador.py:1654,1748-1767`.

Cuidados obrigatórios no roteiro:

- Banco `juliani_ref_*`, dentro do `sombra_db`, com identificação explícita do banco e contagem antes/depois. `CLAUDE.md:158-159`.
- Configuração da sombra, com execução e PostgreSQL confinados aos vCPU 4–7. `.claude/skills/infra-operacional/SKILL.md:14-17`, `bin/recursos.sh:40-41`.
- Se houver smoke por porta HTTP, permanece a exigência de `atomic()` com `raise`. Para executar esse smoke com commit persistente, seria necessária dispensa literal da L-077. `app/docs/LEIS.md:106`.

**6. Item (6) — Prioridade da sombra.** Conforme. A prova de disponibilidade é adquirir o `flock` em `logs/sombra.lock`. `bin/sombra_trava.sh:4-14`.

A sessão deve conferir os pousos pendentes pelo RELATO e pelos respectivos lançadores, além do portão `bin/sombra.sh --conferir`, que exige carimbo do dia, status OK e banco existente. `app/docs/RELATO.md:1114,1336`, `bin/sombra.sh:546-569`, `bin/deploy.sh:144-147`.

A disponibilidade da trava, isoladamente, não prova ausência de pouso esperando o ensaio. [nao verificado]

**7. IMPACTO.** Os números conferem integralmente com a fonte citada.

| Competência | Pessoas com minuto mudado |
|---|---:|
| 10 | 31 |
| 11 | 46 |
| 12 | 59 |

Fonte: `app/docs/BACKLOG.md:1945`, corroborada por `app/docs/RELATO.md:2222`.

O impacto de produção autorizado pelo novo aval é zero, condicionado à execução exclusivamente de leitura e medida isolada. A efetiva execução permanece [nao verificado].

**8. Proibido.** Conforme. Preserva a zona inviolável do motor, a competência exportada e a autorização prévia para construção. `CLAUDE.md:123,193-196`, `app/docs/LEIS.md:127`.

O encerramento da PILHA após duas voltas também permanece respeitado. O novo corte autoriza medida, sem reabrir construção. `app/docs/BACKLOG.md:826`.

**9. Pronto.** Conforme, com aplicação condicional do item (4). Se a medida ficar abaixo do limite, o entregável da DIA será a lista ao DP, conforme o LACO-MEDE-IMPACTO. `CLAUDE.md:250-253`.

Para o Haiku, a autorização de dossiê deve ser conferida contra o corte de 26/12. O registro anterior determina “sem vez antes do 20/20”. `app/docs/CORTES.md:904`.

## NAO VERIFICADO

- Literal do HAIKU-OPERADOR-PERGUNTA-2612-0020, SUPERVISORES-UMA-LINHA-2612-0020 e aval específico da CENTRAL-DE-ACAO-GAVETA, ausentes da cópia consultada.
- RC da primeira chamada, agendamento das 19:00 e estado efetivo das provas das quatro obras em 26/12.
- Disponibilidade atual da sombra e existência de pouso esperando o ensaio. [nao verificado]
- Divisão dos 13 dias em 4 motor, 5 nenhum e 4 misto, e dinheiro errado já exportado no universo da nova medida.

**Destino:** nenhuma divergência segura os itens do aval. Permanecem devidos a prova do item (1) e os portões expressos dos itens (4) a (6).

## 26/12 01:00 · sessao e5e692942a27 · PISTA-PESO · leitura · origem=Code

RESUMO: achado | proximo: reduzir o pouso B e fechar G1, paineis e medida | onde: bin/suite.sh:514

## 1. Pedidos e espera

| Data | Pedidos | Com resumo |
|---|---:|---:|
| 24/12 | 18 | 15 |
| 25/12 | 31 | 20 |
| 26/12 | 5 | 1 |
| **Total** | **54** | **36** |

Fonte: `x_1_pedidos.tsv:2-55`.

- **pista3:** 49 pedidos, 36 com resumo.
- **pista:** 5 pedidos, nenhum com resumo.
- Sem resumo: 54 − 36 = 18 pedidos. `x_1_pedidos.tsv:2-55`

**Custo fixo observado:** 28,551 segundos, medido no pedido `1224195025`: 986 − 957,449 = 28,551 s. `x_1_pedidos.tsv:14`

Apliquei a fórmula solicitada aos pedidos com resumo. Estes ultrapassaram dois minutos. [nao verificado]

| Pedido | Conta da espera em segundos | Minutos | Ocupante provável da pista3 | Outra pista |
|---|---|---:|---|---|
| `1224112844_d1c30c49` | 1857 − 895,803 − 28,551 | **15,54** | `1224112844_79d36a24` | Sem pedido registrado |
| `1224195710_0d7452e2` | 1561 − 951,123 − 28,551 | **9,69** | `1224195025_0ce237c4` | Sem intervalo de ocupação conhecido |
| `1225023407_64b12993` | 1087 − 924,620 − 28,551 | **2,23** | Identidade [nao verificado] | Ocupada segundo ROTA |
| `1225212804_98331bb5` | 1237 − 998,406 − 28,551 | **3,50** | Possivelmente `1225212309_e0d97740` | Ocupada segundo ROTA |

Fontes, respectivamente: `x_1_pedidos.tsv:2-3`, `x_1_pedidos.tsv:14-15`, `x_1_pedidos.tsv:20`, `x_1_pedidos.tsv:40-43`.

Os dois primeiros casos têm forte evidência de serialização: a espera calculada coincide aproximadamente com o fechamento do pedido anterior. A disponibilidade real da outra pista permanece [nao verificado]. `x_1_pedidos.tsv:2-3,14-15`

## 2. Perda evitável estimada

| Medida | Conta | Resultado |
|---|---|---:|
| Espera dos casos acima de dois minutos | 15,54 + 9,69 + 2,23 + 3,50 | 30,96 min |
| Potencialmente evitável pela ocupação visível | 15,54 + 9,69 | **25,23 min** |
| Média por data observada | 25,23 ÷ 3 | **8,41 min/dia** |
| Maior caso | 932,646 ÷ 60 | **15,54 min** |

Fonte: `x_1_pedidos.tsv:2-3,14-15,20,43`.

A média inclui o dia 26 parcial. Normalizando pelo intervalo observado de 37h27min34s, obtém-se 25,23 ÷ (37,4594 ÷ 24) = **16,17 minutos por 24 horas**. `x_1_pedidos.tsv:2,55`

O total efetivamente evitável em produção permanece [nao verificado].

## 3. O que falta na tabela

- **Mutantes e recortes por outros caminhos:** podem acrescentar esperas omitidas, fazendo a estimativa total ficar para menos. Também podem ocupar a pista aparentemente vazia, fazendo a estimativa evitável ficar para mais. [nao verificado]
- **Pedidos sem resumo:** são 54 − 36 = 18. Podem esconder esperas, cancelamentos e trocas de pista. O efeito líquido é [nao verificado]. `x_1_pedidos.tsv:2-55`
- **Custo fixo variável:** usar o menor custo observado atribui ao tempo de espera eventuais atrasos adicionais de preparação e coleta, podendo superestimá-lo. `bin/pista_roda.sh:49-62`, `bin/suite.sh:758-766`.

## 4. ENTRADA-DE-OBRA — reduzir

| Pergunta | Veredito | Fundamento |
|---|---|---|
| 1. Já faz? | Servidor já admite por peso. Cliente ainda conta pedidos. | `bin/pista.sh:178-186`, `bin/suite.sh:514-517` |
| 2. Quanto afeta? | Potencial de 25,23 minutos na amostra. | `x_1_pedidos.tsv:2-3,14-15` |
| 3. Cabe em saída existente? | Existe a porta manual de pedido por host. | `bin/suite.sh:374-376,417-429` |
| 5. Apetite | O ganho observado é pequeno diante do teto proposto. | `CLAUDE.md:277-283` |

Como referência, duas das suites observadas consumiram somente em testes: [nao verificado]

(900,682 + 957,449) ÷ 60 = **30,97 minutos**, antes de selos, construção e leitura final. `x_1_pedidos.tsv:2,14`

**Recomendo reduzir o pouso B.** A perda observada ainda não sustenta economicamente duas voltas completas. O prazo de retorno futuro é [nao verificado]. `CLAUDE.md:270-283` [nao verificado]

### Menor saída existente

O `bin/suite.sh` tem a ordem `hosts=(pista3 pista)` fixa, sem opção ou variável para escolher o host. `bin/suite.sh:191-214,553,595-605`

A porta manual já permite direcionar o pedido grande à pista 2:

```bash
ssh pista pede "$sha" --parallel 8
```

Exige a referência `refs/pista/$sha` publicada e conferência prévia da capacidade pelo `ping`. `bin/pista_roda.sh:55-61`, `bin/pista.sh:310-317`

Para certificação oficial de pouso, permanece exigida a passagem pelo `bin/suite.sh` da própria cópia. O uso manual como substituto desse rito é [nao verificado]. `bin/suite.sh:817-825`

## 5. Saldo da obra

| Item | O que ainda exige |
|---|---|
| G1 | Tratar `ProcessLookupError`, RED, controle e mutante; reinstalar `pista.sh` nas pistas por Ronald. `bin/pista.sh:44-66`, `bin/tests/test_pista_admissao.sh:1079-1108`, `app/docs/RELATO.md:2237` |
| Painéis | Conferir NOC e vercodex, consultas paralelas, prazos independentes e exibição de `sem resposta`. `app/docs/BACKLOG.md:2949` |
| Medida de duas horas | Repetir sob carga representativa nas duas pistas e registrar suites/hora, duração, estado, carga, memória e OOM. `app/docs/RELATO.md:2249,2281` |
| SEM-TRANSBORDO-VM | Conferir a incorporação da fatia. A cópia ainda contém o transbordo. `app/docs/PROMPTS.md:4070`, `bin/suite.sh:606` |

A recomendação é fechar a entrada da ampliação do cliente por peso e cumprir o saldo expresso do contrato. `CLAUDE.md:282-283`, `app/docs/BACKLOG.md:2949`

_7014 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
