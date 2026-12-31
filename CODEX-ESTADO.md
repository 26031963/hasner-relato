# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 15:48** · publicado em **31/12/2026 15:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 15:48 · sessao 5c6d324dff13 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: recuperar a prova da Empresa no navegador | onde: app/colaboradores/tests/test_vincular_ui_filtros.py:259

**B1 — Prova perdida.** Antes, escolher Empresa reduzia o total de 35 para 30 pessoas. Agora, Praça e Posto já restringem às 30 da primeira empresa, tornando a escolha da Empresa indistinguível na lista e nos contadores. O endereço continua sendo conferido, mas perdeu-se a prova do efeito cumulativo da Empresa no navegador, inclusive a 375. A contagem nova está matematicamente correta. `app/colaboradores/tests/test_vincular_ui_filtros.py:37-43,259,288-290`

**1. A conta.** Lista e oito pílulas usam o mesmo aplicador. Cada pílula substitui somente o filtro do próprio quadro. Os números antecedem a paginação. `app/colaboradores/views.py:124-139`

Refiz três combinações à mão, na ordem das oito pílulas:

- Praça original: 00, 30, 31 → **2,1,1,1,3,0,2,1**.
- Posto Azul: 30, 31 → **1,0,1,1,2,0,2,0**.
- Praça + Azul + Sem escala + Parcial + Revisar: 31 → **1,0,1,1,1,0,1,0**. Há um completo alternativo, a pessoa 30.

Os três resultados conferem com a fixture e as asserções. `app/colaboradores/tests/test_vincular_ui_filtros.py:32-56,149-156`

Vale o posto da ficha. A pessoa 00 tem A DEFINIR na ficha e Azul na escala. O filtro e a coluna Posto leem a ficha, com a apresentação especial da pílula A definir. `app/colaboradores/views.py:68-69,85-86; app/templates/colaboradores/partials/vinculo_row.html:23-29`

**2. Opções.** Todos os colaboradores ativos, inclusive vinculados a posto inativo. Deduplicação por PK, nomes iguais preservados, nome vazio ordenável como texto. `app/colaboradores/views.py:114-124,154-155; app/colaboradores/models.py:221`

**3. Endereços.** Entraram somente `praca` e `posto`. Os sete endereços antigos conservam as provas. Contexto, paginação e recarga carregam os novos campos. Cada select tem um único nome no formulário. `app/colaboradores/views.py:82-107,126-150; app/templates/colaboradores/vincular.html:34-36,83-100,131-134; app/colaboradores/tests/test_vincular_ui_filtros.py:118-137,163-171`

**4. Valores tortos.** Texto, PK inexistente, vírgula e `<script>` resultam em recorte vazio pela comparação textual exata. A opção indisponível usa escape do template e a URL recebe codificação e `escapejs`. `app/core/filtro.py:83-93,165-168,197-199,228-236; app/templates/core/_filtro_posto.html:5; app/templates/core/_filtro_campo_praca.html:5; app/templates/colaboradores/vincular.html:74`

**5. Outras telas.** A alteração depende de dois indicadores exclusivos do Vincular. Os dez hashes anteriores continuam exigidos. Identidade por bytes demonstrável pela leitura, execução [nao verificado]. `app/chamados/tests/test_central_filtro.py:40-59`

**6. Consultas.** Zero consultas adicionais pela leitura. `posto__praca` já está no `select_related`. A prova nova exige seis consultas com 1 e 60 pessoas, fortalecendo a medida de custo. `app/colaboradores/views.py:112-123; app/colaboradores/tests/test_vincular_ui_filtros.py:188-213`

**7. Testes.** Oito combinações, sete endereços, ordem de Tab e saída do recorte escritos. A perda identificada é B1. `app/colaboradores/tests/test_vincular_ui_filtros.py:118-177; app/core/tests/test_modelo_da_casa.py:92-99; app/colaboradores/tests/test_vincular_gaveta.py:211-215`

**8. Teto e Proibido.**

- Produto **14/60**, testes **100/100**, contando as adições do patch fornecido. Conferência independente por Git [nao verificado]. `app/docs/CORTES.md:4660`
- Gravação, recusa e perguntas do painel preservadas pelo diff fornecido. `app/colaboradores/views.py:82-165`
- Escala, posto e folga de pessoas preservados pelo diff de produto. `app/colaboradores/views.py:114-124`
- Aparência das demais telas preservada pelo opt-in. `app/templates/core/_filtro_posto.html:5; app/templates/core/_filtro_campo_praca.html:5`
- Lista e barra imóveis durante a gaveta, com prova após gravar. `app/colaboradores/tests/test_vincular_gaveta.py:70-79`
- Nenhuma alteração em ponto/, folha/ ou migrations no patch apresentado. Integridade do diff completo [nao verificado].

**Fila**

1. Cobrir postos homônimos e nome vazio na fixture. `app/colaboradores/tests/test_vincular_ui_filtros.py:139-169`
2. Cobrir vírgula e `<script>` no teste de valores indisponíveis. `app/colaboradores/tests/test_vincular_ui_filtros.py:179-186`
3. Exercitar a mudança individual dos selects no navegador. Hoje ambos são preenchidos antes do clique na pílula. `app/colaboradores/tests/test_vincular_ui_filtros.py:242`

RED, sete mutantes, suíte e navegador [nao verificado]. [nao verificado]

## 31/12 15:46 · sessao 6a6218eae2dd · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: executar os três testes, mutantes e suíte | onde: app/chamados/services/fio.py:357

1. **Imports corretos.** Todos os usos de `Batida` no explicador têm import local. `app/chamados/services/explicador.py:51,70,83,163,180,188,209`
   - `DisputaSupervisao` e `batidas_apuraveis` também estão cobertos em todas as funções consumidoras. `app/chamados/services/fio.py:142,148,150,154,357,358,444,459,2383,2389,2767,2770`
2. **Caminhos antigos.** A busca em `app/`, incluindo imports com apelidos e mocks, não encontrou consumidores dos três nomes removidos. Os testes encontrados usam as funções consumidoras ou os módulos de origem. `app/chamados/tests/test_conversa_em_lote.py:209`, `app/ponto/tests/test_veredito_view.py:405`
3. **Folga.** A marca é exclusiva do título imediatamente anterior ao formulário de `folga_calendario_id`. A condição de formulário sujo e o texto exibido permanecem iguais. `app/templates/colaboradores/partials/painel_vinculo.html:193-204`, `app/templates/colaboradores/vincular.html:180`
4. **Agenda.** O fragmento entrega modal e script adjacentes. Vínculo e agenda os inserem no `body`. O retrato preserva essa adjacência na gaveta. O seletor encontra o mesmo script. `app/templates/colaboradores/partials/agenda_edit_dia.html:140-142`, `app/templates/colaboradores/partials/agenda_modal.html:220-243`, `app/templates/folha/_retrato_o_que_fazer.html:79-83`
   - O guarda `isConnected` antecede a remoção, sem espera intermediária. Nos caminhos examinados, o pai é um elemento existente. `app/templates/colaboradores/partials/agenda_edit_dia.html:221-227`
5. **Escopo.** O patch fornecido contém somente os três ajustes pedidos, em cinco arquivos. Comparação independente pelo Git [nao verificado].

Nenhuma regressão identificada na leitura. Resultado efetivo das telas e da suíte [nao verificado]. Fila 3 herdada de `x_5_leitura_anterior.md:1`. [nao verificado]

## 31/12 15:45 · sessao c44b479ae102 · INTERVALO-PELO-ADMIN · leitura · origem=Code

RESUMO: nao cabe | estimativa P365/340 e T290/260 [nao verificado] | proximo: conferir as confirmações vigentes independentemente do outbox | onde: app/ponto/portas/celula.py:1783

## 1. O ponto que decide

**Não há garantia de nascimento de um `EventoCelula` para cada batida nova.** A proposta Q1, como está, deixa um buraco. (`app/ponto/portas/celula.py:1726-1792`, `app/ponto/nucleo.py:60-65`)

### Os caminhos da batida

| Origem | Escritor |
|---|---|
| Celular atrasado | `app/api/hora_do_aparelho.py:124-151` → `app/api/views_core.py:662` |
| Lançamento manual pelo Trabalhou | `app/ponto/services/veredito_celula.py:618` |
| Regularização externa | `app/chamados/services/regularizacao_ext.py:67` |
| Escritor comum | `app/ponto/registro_batida.py:229-235` |

O Django Admin propriamente dito possui acesso somente de leitura à Batida. O lançamento administrativo acontece pelas portas do produto. (`app/ponto/admin.py:12`, `app/core/admin.py:72-80`)

### Os emissores

| Emissor | Condição para emitir |
|---|---|
| `salvar_e_emitir` | Escrita de veredito ou ata. `app/ponto/portas/celula.py:1726,1788-1792` |
| `recompute_turnos` | Um turno anteriormente aberto desaparece do conjunto de abertos. `app/ponto/nucleo.py:60-65` |
| Chamados | Nascimento ou retorno a vivo nas classes previstas. `app/chamados/models.py:1073-1080,1198-1201`, `app/chamados/signals.py:217-234` |
| Perguntas | Alteração de campos que acordam a célula. `app/chamados/signals.py:282-293` |
| Relógio | Prazo vencido ainda sem evento correspondente. `app/ponto/services/vigia_de_hora.py:105-125` |
| Regeneração e semeadura | Operações específicas de reescrita e recuperação. `app/ponto/portas/celula.py:1597,1751-1780`, `app/chamados/reconciliador.py:1618-1650` |

Se a ata e o veredito permanecem iguais, nenhum turno aberto fecha e nenhum dos demais fatos ocorre, **nenhum desses caminhos emite**. A impressão dos insumos pode mudar e ser gravada silenciosamente. (`app/ponto/services/cartorio.py:504-520`, `app/ponto/portas/celula.py:1938-1943,2043-2064`)

### Ensaio executado em memória

Usei as funções reais `parear_turnos`, `intervalos_do_turno` e `realizado_dos_turnos`, adaptando o fuso horário e a importação de constantes em memória. Sem banco. (`app/ponto/turnos.py:499-544,704-769,1191-1594`)

Dia sintético: 08:00 E / 12:00 S / 13:00 E / 17:00 S, com as duas pontas internas marcadas.

| Batida acrescentada | Pausa reconhecida | Trabalhado | Turnos fechados |
|---|---:|---:|---:|
| Nenhuma | 60 min | 480 min | 1 |
| 12:30 E | 30 min | 510 min | 1 |
| 12:30 S | 30 min | 510 min | 1 |
| 12:05 S | 55 min | 485 min | 1 |
| 12:30 E, ata atribuindo `Xi` às pontas | 60 min | 480 min | 1 |
| 12:30 S, ata atribuindo `Xi` às pontas | 60 min | 480 min | 1 |
| 12:05 S, ata atribuindo `Xi` às pontas | 60 min | 480 min | 1 |

Resultados do ensaio. (`app/ponto/turnos.py:795-883,887-910,1355-1388`)

Executei também a peneira de dez minutos da grade. Ela descartou a nova saída das 12:05, conservando as quatro marcações originais na grade. (`app/escala/utils.py:1476-1490,1556`)

Por último, executei as portas reais de lavratura com uma célula simulada, capturando os eventos em memória. [nao verificado]

| Alteração na célula | Eventos |
|---|---:|
| Impressão diferente, ata igual | 0 |
| Ata com realizado passando de 480 para 510 | 1 |

(`app/ponto/portas/celula.py:1783-1802,1922-1927,2043-2064`)

O contraexemplo está demonstrado por componentes. A execução integrada das duas origens, com ORM e cartório completos, permanece [nao verificado].

## 2. Qual gancho escolher

Existem mais dois problemas na proposta original.

- O consumidor abandona o evento na quinta falha. Ele passa a contar como morto e deixa de ser selecionado. (`app/chamados/reconciliador.py:1540-1588`)
- O consumidor trava primeiro o colaborador. A invalidação com conferência de entrega precisa travar primeiro a empresa. (`app/chamados/reconciliador.py:1700-1717`, `app/folha/export.py:662-680`)

**Escolheria o próprio comando `consumir_eventos_celula`, com uma conferência independente da existência de eventos**, sob a trava de execução que ele já possui. A conferência teria uma transação própria para cada par conflitante. (`app/chamados/management/commands/consumir_eventos_celula.py:20-42`, `app/chamados/reconciliador.py:1557-1576`) [nao verificado]

O cron `reconciliar_fantasmas` tem frequência de quinze minutos e está configurado com `--alarme`. Seu contrato atual é somente observar e acusar. (`app/config/crons.py:452-454`, `app/ponto/management/commands/reconciliar_fantasmas.py:149-158,309-313`)

### Comparação de custo adicional

Estimativas de desenho, sem medição SQL. Todas [nao verificado].

| Gancho | Consultas de descoberta | Frequência |
|---|---:|---|
| Consumidor limitado aos eventos | 1 por lote, mais 1 se encontrar confirmações | Até cada minuto |
| Consumidor com conferência independente | 1 da trilha, mais 1 das batidas se houver confirmações | Cada minuto |
| Varredura pelo relógio dos fantasmas | As mesmas 1 a 2 | A cada 15 minutos |

A consulta de batidas pode usar o universo de `batidas_apuraveis`, restringido aos colaboradores e aos instantes das pontas confirmadas. Isso contempla também a passagem da meia-noite. (`app/ponto/turnos.py:3126-3155`)

Para os 17 dias candidatos do anexo, supondo 17 confirmações vigentes:

- 34 pontas esperadas e as eventuais batidas intervenientes.
- 17 registros de confirmação, mais os registros históricos de desfazer e invalidar.

O número de linhas históricas e de intervenientes é [nao verificado]. O modelo de auditoria dispõe de índice por modelo e objeto, e o volume efetivamente percorrido pelo banco precisa ser medido. (`app/core/models.py:349-378`)

A conferência sob trava acrescentaria consultas somente para conflitos encontrados, inclusive as duas consultas da guarda K10. (`app/folha/services/competencia_paga.py:23-63`)

### Recuperação da falha

A confirmação vigente deve continuar como trabalho a conferir até que a invalidação, a trilha e a relavra tenham concluído juntas. Se a trilha falhar, a transação volta e a próxima conferência reencontra o mesmo conflito, inclusive com o outbox vazio. (`app/core/observ.py:94-153`) [nao verificado]

Essa solução permite repetir a tentativa sem depender do limite de cinco do outbox. O registro de erros e a repetição precisam ser cobertos no RED. (`app/chamados/reconciliador.py:1723-1735`) [nao verificado]

## 3. Quanto tempo a conta fica diferente

| Momento | Efeito |
|---|---|
| Chegada da batida | O escritor agenda o recálculo do fato. `app/ponto/registro_batida.py:229-235,276-284` |
| Até a conferência | As duas marcas administrativas continuam presentes. [nao verificado] |
| Conferência bem-sucedida | Caem ambas as marcas, com trilha da causa. [nao verificado] |
| Na mesma transação | Núcleo, cartório, `DiaPago` e mensal são refeitos. `app/ponto/nucleo.py:40-65`, `app/ponto/services/cartorio.py:2423-2542`, `app/ponto/services/fechamento.py:1470-1507` |
| Depois | O retrato da Folha e a lista Resolver recebem suas atualizações ordinárias. `app/chamados/management/commands/consumir_eventos_celula.py:40-42`, `app/config/crons.py:434-435` |

A espera nominal seria de até um minuto, mais o processamento, pelo consumidor independente. Pelo outro cron, até quinze minutos, mais o processamento. Não existe limite real garantido diante de execução concorrente ou falha repetida. (`app/chamados/reconciliador.py:1542-1576,1735-1742`)

**A relavra precisa certificar o dia.** O escritor mensal pode declarar processamento mesmo após recusa da lavratura diária. A confirmação e a invalidação devem exigir a presença da chave em `lavras_completas`. (`app/ponto/services/fechamento.py:1511-1515,1573-1586`)

Há ainda um detalhe: o ensaio das 12:30, retirando as duas flags, continuou reconhecendo uma pausa de 30 minutos por inferência do pareador. A invalidação retira a decisão administrativa. O juiz continua responsável pela nova conta. (`app/ponto/turnos.py:407-495,865-883`)

## 4. Competência entregue no meio do caminho

A marca permanece e o conflito vai ao DP, conforme o contrato fornecido.

A guarda deve ser refeita sob a trava da empresa, usando `competencia_ja_paga`, que cobre tanto TXT vigente quanto pagamento externo declarado. (`app/folha/export.py:662-680`, `app/folha/services/competencia_paga.py:23-63`)

Já existe publicação automática de Pauta DP quando o recálculo de uma competência exportada muda o gravado. (`app/ponto/services/fechamento.py:619-631,1571-1572`)

Para o conflito específico do intervalo, essa publicação é insuficiente quando os números permanecem iguais. Usaria `pautas.services.escrever`, com destino DP, âncora do dia, identidade da confirmação e da batida interveniente. A gravação da pauta e do registro de encaminhamento seria conjunta e idempotente. (`app/pautas/services.py:176-214`, `app/pautas/models.py:33`) [nao verificado]

**Uma varredura exclusivamente das competências abertas também deixa um buraco.** Se a entrega acontecer antes da conferência, o par desapareceria da seleção. É necessário alcançar as confirmações entregues cujo conflito ainda não foi encaminhado. A quantidade futura dessas confirmações é [nao verificado].

## 5. Teto por arquivo

Estimativa a partir dos dois dossiês fornecidos, aplicando as três economias e acrescentando a conferência independente. Todas as quantidades de linhas abaixo são [nao verificado].

| Arquivo | P |
|---|---:|
| `app/ponto/registro_batida.py` — ato, Desfazer, invalidador e trilha | 92 |
| `app/ponto/signals.py` — julgamento conjunto das pontas | 10 |
| `app/ponto/services/intervalo_admin.py` — guardas e ensaio, incluindo conferência periódica | 170 |
| `app/ponto/services/fechamento.py` — garantia da lavra | 10 |
| `app/colaboradores/services/calendario.py` | 18 |
| `app/templates/colaboradores/partials/_calendario_grade.html` | 18 |
| `app/ponto/views.py` — POST e aviso | 20 |
| `app/ponto/urls.py` | 2 |
| `app/chamados/management/commands/consumir_eventos_celula.py` | 5 |
| `app/chamados/services/resolver.py` — reserva para retorno do conflito à lista | 20 |
| **Total** | **365/340** |

| Arquivo de teste proposto | T | [nao verificado]
|---|---:|
| `test_intervalo_admin.py` | 175 |
| `test_intervalo_admin_eventos.py` | 80 |
| `test_intervalo_admin_calendario.py` | 35 |
| **Total** | **290/260** |

A reserva para o retorno à Resolver tem motivo concreto. A lista nasce dos chamados e das HE, enquanto o ensaio demonstrou a possibilidade de um turno continuar fechado após a invalidação. A simples atualização da lista pode encontrar zero pendências. (`app/chamados/services/resolver.py:151-176`, `app/chamados/services/fabrica_da_celula.py:290-302`)

O primeiro corte seria reaproveitar a fábrica existente, caso se demonstre que ela consegue materializar esse conflito em todos os casos, e reutilizar as instalações de teste da F1. Mesmo eliminando as 20 linhas dessa reserva, a estimativa fica em 345/340. [nao verificado] [nao verificado]

Se não houver economia comprovada, devolveria o recorte pela Pauta DP, conforme a entrada de obra. (`CLAUDE.md:269-283`)

## 6. Lei

As três perguntas anteriores têm resposta no contrato e nas leis lidas.

- **L-007** — ato crítico exige trilha com autor, antes, depois e motivo. A invalidação falha integralmente se falhar a trilha. (`app/docs/LEIS.md:65`)
- **L-030** — a batida de chão entra pela porta própria. A recuperação posterior satisfaz essa exigência juntamente com a L-007. (`app/docs/LEIS.md:78`)
- **L-031** — indenização do suprimido, com tolerância de dez minutos. (`app/docs/LEIS.md:80`)
- **L-115** — saída posicional depois de pausa fechada. O caso da última entrada continua entregue ao juiz existente. (`app/docs/LEIS.md:158`)
- **L-113** — o sistema calcula os fatos existentes, preservando as condições de entrega e trilha. O veto específico deste botão vem do contrato. (`app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:3750-3754`)

O prazo de conferência, a repetição e a apresentação do conflito são questões de implementação ainda sem prova.

## 7. As dez respostas antes do código

Expectativas de aceite pela L-110. Nenhuma constitui teste integrado aprovado. (`app/docs/LEIS.md:138`)

| Caso | O que o admin que confirmou deve ver |
|---|---|
| 1. Col990 e variante noturna | Intervalo confirmado, pausa indenizada zero, dias vizinhos preservados. `app/docs/CORTES.md:3745`, `app/ponto/turnos.py:3571-3599` |
| 2. Marcar e desfazer | As duas pontas marcadas. Ao desfazer, ambas voltam ao estado anterior e a conta é relavrada. `app/ponto/registro_batida.py:337-397` |
| 3. Vão de 109 min | Botão disponível para devida de 60. Para devida de 120, permanece a indenização dos 11 minutos suprimidos. `app/docs/LEIS.md:80` |
| 4. Vãos de 120 e 121 min | Com as demais guardas satisfeitas, 120 admite confirmação. 121 segue ao DP. `app/docs/CORTES.md:3750` |
| 5. Entregue ou paga | Oferta e Desfazer vedados, com encaminhamento ao DP. `app/folha/services/competencia_paga.py:23-63` |
| 6. Alteração posterior de uma ponta | Confirmação invalidada integralmente, motivo registrado e caso novamente disponível na Resolver. `app/docs/LEIS.md:65,78` |
| 7. Última entrada | Intervalo confirmado se válido. A eventual pendência final continua disponível para regularização. `app/docs/LEIS.md:158` e anexo x_1 |
| 8. Gaveta e recálculo | Sucesso após coerência entre célula, DiaPago e mensal. A própria Resolver recebe o aviso do POST. `app/ponto/services/fechamento.py:1577-1583`, `app/chamados/services/lista_resolver_lavrada.py:329-338` |
| 9. Celular atrasado às 12:30 | A quinta batida aparece. Na conferência seguinte, desaparece a confirmação antiga e aparece o conflito para nova resolução. `app/api/views_core.py:662-674` [nao verificado] |
| 10. Lançamento manual às 12:30 | A mesma reação do caso 9, após o sucesso da porta administrativa de criação. `app/ponto/services/veredito_celula.py:618-634` [nao verificado] |

Nos casos 9 e 10, a conta transitória pode mostrar 510 minutos trabalhados e 30 de pausa reconhecida, como no ensaio. Depois da invalidação, vale a nova resposta do juiz. (`app/ponto/turnos.py:704-769,865-883`)

A chegada desse conflito à lista Resolver precisa ser demonstrada mesmo quando a célula permanece regular. (`app/chamados/services/resolver.py:151-176`)

**Recomendação:** preservar a conferência independente a cada minuto, fechar a prova do retorno à Resolver e revisar o teto antes de autorizar construção. A hipótese de que todo fato intermediário emite evento foi refutada. (`app/ponto/portas/celula.py:1938-1943,2043-2064`)

PERGUNTAS DE LEI: 0

## 31/12 15:45 · sessao e69120b9c55f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir EMENDA e restaurar alcance do contrato 01 | onde: app/docs/BACKLOG.md:3596

**BLOQUEIOS**

1. **Entrega faltante.** A fila `CENTRAL-ABRE-FILA` conserva os dois pontos cuja retirada foi expressamente autorizada. `app/docs/BACKLOG.md:3596`, `app/docs/CORTES.md:4601`.
2. **Prova enfraquecida.** O contrato 01 agora examina exclusivamente o toolbar. Um quinto disparador da lista, colocado fora dele com recorte incompleto, escaparia da afirmação anterior. `app/chamados/tests/test_contract_filtros_painel.py:30`.

**CONFERÊNCIA**

1. **Outras telas.** Comparação textual dos trechos extraídos preserva ordem antiga, espaços, IDs padrão, querystring e atributos quando as opções novas estão desligadas. `app/templates/core/_filtro_campos.html:26`, `:83`, `:85`, `:132`.
   - Os dez hashes esperados são constantes gravadas. Sua obtenção efetivamente anterior à construção está [nao verificado]. `app/chamados/tests/test_central_filtro.py:39`.
   - Renderização independente não executada. O ambiente retornou `ModuleNotFoundError: django.template`. Identidade efetiva dos bytes [nao verificado].
2. **Recorte.** Os oito campos, nomes, IDs e autocomplete permanecem. Os quatro disparadores herdam o destino da lista. `app/chamados/views.py:879`, `app/templates/chamados/painel_gestao.html:148`, `:364`.
   - Cada ação conserva seu contrato anterior. Placar leva cinco filtros efetivos, Cobrar TODOS leva cinco traduzidos, Resolver leva busca, empresa, praça e lado, Raio-X leva verbo e empresa. `app/templates/chamados/painel_gestao.html:62`, `:260`, `:582`, `:589`.
   - Links antigos, retorno de contexto, etiqueta, Limpar e encerrados conservam os parâmetros e mecanismos existentes. `app/templates/core/_posicao_volta.html:65`, `app/templates/chamados/painel_gestao.html:620`, `app/templates/chamados/partials/_acoes_filtro.html:2`.
3. **Teclado.** Ordem DOM Busca, Empresa, Praça, Urgência. Busca independente de formulário, com troca restrita à lista. O teste verifica Tab, foco, cursor e Enter. `app/templates/core/_filtro_campos.html:32`, `app/chamados/tests/test_central_filtro.py:136`.
4. **Peça 1.** `abertos` continua separado dos oito campos. Marca, compensação da posição, nome preso e guardas contra placar atrasado permanecem no código. `app/templates/chamados/painel_gestao.html:202`, `:212`, `:303`, `:431`, `app/templates/chamados/partials/_lista_resumo.html:49`.
5. **Altura.** Toolbar sticky, altura disponível calculada e observação dos três blocos superiores. O recálculo também precede a compensação ao abrir e fechar. `app/templates/chamados/painel_gestao.html:148`, `:421`, `:463`, `:521`.
6. **Mensagens.** Render inicial e atualizações produzem corretamente 0 pessoas, 1 pessoa e 266 pessoas pela mesma regra de plural. Número continua isolado no `<b>`. `app/templates/chamados/painel_gestao.html:47`, `:206`, `:294`, `:329`.
7. **Situacional e Comunicados.** Central, Painel Operacional, Vincular e manual atendem ao texto autorizado. Título da janela preservado. `app/templates/colaboradores/partials/botao_painel_situacional.html:3`, `:26`, `app/templates/core/painel_operacional.html:139`, `app/colaboradores/views.py:138`, `app/templates/core/manual.html:108`.
   - Comunicados usa `icon-message`, Cobrar TODOS conserva o sino. Retrato alterado no ponto autorizado. `app/templates/chamados/painel_gestao.html:108`, `app/templates/core/_icone_barra.html:8`, `app/colaboradores/tests/o122_antes/painel_barra_bloco.html:26`.
8. **Equipe.** Seis números presentes e atualizados. Teste mede 1920 aberta e 1366 fechada, incluindo altura dos quadros. Resultado no navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:133`, `:271`, `app/chamados/tests/test_central_filtro.py:128`.
9. **Contratos.** 01 perde alcance. 02 ganha unicidade, 03 mantém a afirmação, 04 ganha ambos os modos, 05 passa a exigir existência e autocomplete. `app/chamados/tests/test_contract_filtros_painel.py:28`, `:43`, `:49`, `:60`, `:69`.
   - As 96 transferências literais conferem pelo patch fornecido: 57 ações, 18 Busca, 7 Empresa, 7 Praça e 7 Posto. Desconto resulta em 74 linhas de produto. Os 188 de teste declarados cabem na ampliação do teto. `app/docs/CORTES.md:4605`, `:4747`.

**PROIBIDO**

- Desenho novo, filtro novo, conta nova, alteração de ordenação, direito ou composição das pílulas: nenhuma infração identificada no patch fornecido. `app/chamados/views.py:875`, `app/chamados/services/painel.py:113`, `:240`, `:502`.
- Pedido de lista na abertura por pessoa e alteração do miolo da Detalhada: nenhuma regressão identificada pela leitura. `app/templates/chamados/painel_gestao.html:435`, `app/templates/chamados/partials/_lista_chamados.html:2`.
- Alterações externas de aparência, menu superior, JS compartilhado, ponto, folha e migrations: nenhuma alteração direta identificada no patch fornecido além das exceções autorizadas. `app/docs/CORTES.md:4606`.

**FILA**

1. Executar identidade byte a byte com contextos reais dos consumidores, além das dez fixtures sintéticas. `app/chamados/tests/test_central_filtro.py:16`.
2. Lavrar tabela das oito combinações efetivamente medidas antes/depois, fotos, RED, mutantes e suíte. Resultados ausentes do dado fornecido. `app/docs/CORTES.md:4608`.
3. Confirmar ausência de rolagem adicional e recálculo na quebra. O teste atual mede o limite inferior da lista, sem medir a rolagem adicional da página. `app/chamados/tests/test_central_filtro.py:125`.
4. Confirmar geometria com Colunas, etiqueta ativa, encerrados e contagens de três dígitos. O teste geométrico novo usa ações do Resumo e números pequenos. `app/chamados/tests/test_central_filtro.py:126`, `:132`.

## 31/12 15:45 · sessao 6842d3e77384 · UNIFORMES · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: corrigir a volta e completar as provas | onde: app/templates/colaboradores/uniformes/lista.html:11

**Bloqueios**

1. **Origem perdida pelo filtro.** O campo oculto não tem `data-volta-repassar`. No envio nativo, a peça comum captura novamente a origem, substituindo o Painel por Uniformes. app/templates/core/_posicao_volta.html:58, :80, :99; app/templates/colaboradores/uniformes/lista.html:11.
2. **Destino fixo.** A pílula também aparece no Painel Operacional, mas `next=/` devolve sempre ao painel principal. app/templates/core/painel_operacional.html:139; app/core/urls.py:40; app/colaboradores/services/uniformes.py:262.
3. **Prova incompleta do caso de origem.** O cenário de 31/12 roda a 375. Os smokes de 1366 e 1920 usam outro cenário. Nenhum confere o bloco renderizado após Separar uma das três peças. app/colaboradores/tests/test_smoke_uniformes_pessoa.py:25-28, :57, :87; app/colaboradores/tests/test_smoke_uniformes.py:115, :136, :169-171.

**Conferência**

- **Motivo:** primeiro na lista, grava `primeira_entrega`. Os consumidores são a validação do pedido próprio, a apresentação em Meus pedidos e a view do celular. Identidade, direitos e demais motivos preservados. app/colaboradores/services/uniformes.py:34, :74-104, :271; app/colaboradores/views_uniformes.py:234.
- **Rótulos:** Pedido e Separado mostram Ainda não recebi. Entregue e Recusado mostram a situação. Recebimento confirmado e motivo visível da recusa continuam presentes. app/colaboradores/services/uniformes.py:269-275; app/templates/colaboradores/uniformes/meus.html:60-65.
- **Bloco:** correto por pessoa e posto, inclusive posto nulo, agrupado após o filtro. Exigente é constante dentro do mesmo posto, portanto o primeiro pedido do bloco é o mais antigo visível. app/core/filtro.py:171-226; app/colaboradores/services/uniformes.py:253; app/colaboradores/views_uniformes.py:49, :71-76.
- **Separar:** grava somente o pedido acionado. `HX-Redirect` recarrega a lista e a gaveta, recalculando os `rowspan`. app/colaboradores/services/uniformes.py:142-179; app/colaboradores/views_uniformes.py:127-149; app/core/respostas.py:190.
- **Autoria:** A própria pessoa somente nos abertos. Histórico, PDF e gaveta leem o nome original. app/colaboradores/services/uniformes.py:220-250; app/colaboradores/views_uniformes.py:65; app/templates/colaboradores/uniformes/lista.html:27; app/templates/colaboradores/uniformes/_gaveta.html:10.
- **Paginação:** `hx-table-modelo` escapa do inicializador automático. Ordenação e redimensionamento já dependiam de `data-col`, ausente nesta tabela. Histórico conserva classe e paginação de 50. app/static/js/hasner-table.js:132, :201, :361-365; app/templates/colaboradores/uniformes/lista.html:17-18; app/colaboradores/views_uniformes.py:101.
- **Número:** pílulas e faixa contam pedidos. Agrupamento não introduz consultas. Existe teste de igualdade entre 1 e 60 pedidos, execução [nao verificado]. app/colaboradores/views_uniformes.py:76-100; app/colaboradores/tests/test_uniformes.py:304-313.
- **PDF:** opção exclusiva de Uniformes pelo censo de consumidores. Sem a opção, o trecho acrescentado produz zero bytes. O teste cobre essa saída. app/templates/core/_filtro_ativos.html:29-30; app/colaboradores/tests/test_uniformes.py:315-319.
- **PDF filtrado:** abertos e Histórico recompõem a URL e atualizam a faixa por OOB. app/colaboradores/views_uniformes.py:100; app/templates/colaboradores/uniformes/lista.html:9.
- **Voltar:** destino externo direto passa pela validação comum e cai no destino padrão. Abertos sem contexto não apresentam Voltar. app/core/respostas.py:51-94; app/core/templatetags/nav_extras.py:42-51; app/templates/colaboradores/uniformes/lista.html:5-6.
- **Propagação:** gaveta e Separar conservam o envelope. Filtros HTMX enviam o contexto duplicado pela URL e pelo formulário. O servidor o recompõe numa única chave. app/colaboradores/views_uniformes.py:35, :124-130; app/templates/core/_filtro_campos.html:128; app/static/js/htmx-1.9.10.min.js:1; app/core/filtro.py:228-234.
- **Botão:** regras novas restritas à lista. Grid reserva espaço para ambos os rótulos, com indicador por formulário. Medida e altura têm teste. Largura e isolamento simultâneo no navegador [nao verificado]. app/static/css/hasner-ponto.css:405-409; app/templates/colaboradores/uniformes/lista.html:31-32; app/colaboradores/tests/test_smoke_uniformes.py:68-72.
- **Testes:** os dois testes autorizados foram ajustados, conservando as verificações de tamanho, inatividade, gaveta e PDF. app/colaboradores/tests/test_uniformes_pessoa.py:52-73, :94-122.

**Fila (4)**

- Recuperar zebra e hover perdidos pela troca da classe da tabela. app/static/css/hasner-ponto.css:478-480.
- Separar descarta os filtros atuais, comportamento anterior ao acerto conforme anexo. app/colaboradores/views_uniformes.py:127-130.
- Eliminar a duplicação do envelope nos GETs HTMX. app/templates/core/_filtro_ativos.html:25-27; app/templates/colaboradores/uniformes/lista.html:11.
- Restaurar a afirmação explícita de Meus pedidos removida do smoke móvel. app/colaboradores/tests/test_smoke_uniformes_pessoa.py:43.

**Teto e proibidos**

- Anexo informa 49/70 linhas de produto e 120/120 de testes. `git diff --numstat a6a80aa40f HEAD` indisponível nesta cópia sem `.git`. Teto efetivo [nao verificado].
- Pelo patch fornecido, sem migration, mudança de passo, prazo, direito, aviso ou ação em massa. Sem alterações em template base, app nativo, service worker, `ponto/`, `folha/` ou `escala/`. Confirmação integral contra o commit-base [nao verificado]. [nao verificado]
- RED, mutantes, suite, fotos antes/depois, preservação dos nove pedidos reais e aviso da publicação [nao verificado]. [nao verificado]

## 31/12 15:43 · sessao c78378c5d2f0 · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, sete mutantes e suíte | onde: app/colaboradores/views.py:98

### Entrega

| Decisão | Implementação |
|---|---|
| V-1 | Praça e Posto integrados à leitura e ao aplicador comum das oito pílulas. `app/colaboradores/views.py:82-139` |
| V-2 | Opções deduplicadas, ordenadas por nome e extraídas de `todos`, com relações previamente carregadas. `app/colaboradores/views.py:114-123` |
| V-3 | Grade compartilhada de uma linha, na ordem solicitada. `app/colaboradores/views.py:153`, `app/templates/core/_filtro_campos.html:31` |
| V-4 | Praça e Posto excluídos dos campos escondidos. `app/colaboradores/views.py:150` |
| V-5 | Opção selecionada indicando valor fora da lista, mediante opt-in. `app/templates/core/_filtro_campo_praca.html:5`, `app/templates/core/_filtro_posto.html:5` |
| V-6 | Endereços legados, paginação, histórico e recarga da gaveta contemplados pelas provas. `app/colaboradores/tests/test_vincular_ui_filtros.py:118`, `:258`, `app/colaboradores/tests/test_vincular_gaveta.py:211` |
| V-7 | Provas dos oito recortes, opções invariáveis, custo, valor torto, saída do recorte, linha única e Tab. `app/colaboradores/tests/test_vincular_ui_filtros.py:139-213`, `app/core/tests/test_modelo_da_casa.py:92-99` |

### Teto

| Arquivo | Linhas que entram |
|---|---:|
| `app/colaboradores/views.py:82` | 12 |
| `app/templates/core/_filtro_campo_praca.html:5` | 1 |
| `app/templates/core/_filtro_posto.html:5` | 1 |
| **Produto** | **14/60** |
| `app/colaboradores/tests/test_vincular_ui_filtros.py:26` | 84 |
| `app/colaboradores/tests/test_vincular_gaveta.py:73` | 9 |
| `app/core/tests/test_modelo_da_casa.py:92` | 5 |
| `app/chamados/tests/test_central_filtro.py:55` | 2 |
| **Testes** | **100/100** | [nao verificado]

Contagem conferida com `git diff --numstat HEAD`.

### Afirmações dos testes alteradas [nao verificado]

| Teste | Velha | Nova | [nao verificado]
|---|---|---|
| `prova_vincular` | Dois campos com medidas da casa. | Quatro campos com as mesmas medidas, linha única e Tab na ordem solicitada. `app/core/tests/test_modelo_da_casa.py:92-99` |
| `test_custo_fixo_com_escalas_personalizadas_distintas` | Custo constante entre 37 e 57 pessoas. | Custo constante entre 1 e 60 pessoas, com Praça e Posto, exigindo seis consultas da view. `app/colaboradores/tests/test_vincular_ui_filtros.py:188-213` |
| `test_barra_e_tabela_no_navegador` | Endereço com Empresa e Busca. Contagens `35,35,30,30,10,30`. | Endereço incluindo Praça e Posto. Contagens `35,30,30,30,10,30`. `app/colaboradores/tests/test_vincular_ui_filtros.py:258-290` |

O teste dos endereços legados ganhou a conferência dos três endereços paginados sem `q`. A fixture de filtros passou para 31/12/2026. `app/colaboradores/tests/test_vincular_ui_filtros.py:26`, `:135-137`

### Sete defeitos para plantar

Quedas esperadas, execução **[nao verificado]**.

| Nº | Local e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 1 | `views.py:98` — `for k in _VINCULO_LEITOR` | `for k in _VINCULO_LEITOR if k != "praca"` | `test_recortes_de_praca_e_posto` |
| 2 | `views.py:86` — `"posto": lambda d: d["colaborador"].posto_id,` | Apagar a entrada. | `test_recortes_de_praca_e_posto`, `test_posto_sai_do_recorte_ao_fechar` |
| 3 | `views.py:121` — `for d in todos` | `for d in cf.aplicar(todos, filtro, _VINCULO_LEITOR, estados)` | `test_recortes_de_praca_e_posto`, pela invariância das opções. |
| 4 | `views.py:139` — `cf.aplicar(todos, recorte, _VINCULO_LEITOR, estados)` | Substituir `recorte` por `{k: v for k, v in recorte.items() if k not in ("praca", "posto")}`. | `test_recortes_de_praca_e_posto`, pelos números das pílulas. |
| 5 | `views.py:150` — `("q", "empresa_id", "praca", "posto")` | `("q", "empresa_id")` | `test_recortes_de_praca_e_posto`, pela duplicidade dos nomes. |
| 6 | `vincular.html:84` — `['q', 'empresa_id', 'praca', 'posto']` | `['q', 'empresa_id', 'praca']` | `test_barra_e_tabela_no_navegador`, pelo endereço solicitado sem Posto. |
| 7 | `_filtro_posto.html:5` — `{% if fu.posto_indisponivel %}` | `{% if False %}` | `test_local_fora_da_lista`, pela ausência da opção selecionada. |

**LEI-AKITA** — origem em `app/colaboradores/views.py:98`, testemunha em `app/core/filtro.py:159`, RED em `app/colaboradores/tests/test_vincular_ui_filtros.py:139`, juízes novos zero. Single Source of Truth.

**Estado da entrega:** diff na cópia, sintaxe Python e `git diff --check` conferidos. Suíte, navegador, RED e mutantes reservados à sessão **[nao verificado]**. [nao verificado]

## 31/12 15:41 · sessao 2d60888b0d11 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os três testes e os mutantes | onde: app/chamados/services/fio.py:357

**Correções entregues**

- **A-1.** Imports adiados para as funções consumidoras. `app/chamados/services/fio.py:357-358` e `app/chamados/services/explicador.py:51,163,188`.
- **A-2.** Título localizado por `data-titulo-folga`, preservando o texto. `app/templates/colaboradores/partials/painel_vinculo.html:194` e `app/templates/colaboradores/vincular.html:180`.
- **A-3.** Script removido pelo seletor `#agenda-edit-modal + script`, com encadeamento opcional. `app/templates/colaboradores/partials/agenda_edit_dia.html:226`.
- **A-4.** Teto dos templates preservado, conforme a medição abaixo.

| Linhas adicionadas | Medidas | Teto |
|---|---:|---:|
| Produto | 9 | 14 |
| Testes | 0 | 4 | [nao verificado]
| Templates desde `03d2f387` | 193 | 193 |

Soma na BASE: 22 + 3 + 168 = **193**. Soma após a cura: 22 + 4 + 167 = **193**. Medição por `git diff --numstat`.

**Três mutantes para o RED-CERTO**

1. `app/chamados/services/fio.py:358` — mover `from ponto.turnos import batidas_apuraveis` novamente para o topo. Cai `test_chamados_NAO_importa_ponto_no_topo` (`app/core/tests/test_contract_direcao_a16.py:112`).
2. `app/chamados/services/fio.py:237` — trocar por `from chamados.models import ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, PerguntaDisputa`, retirando o import local da linha 357. Cai `test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte` (`app/chamados/tests/test_os6_relogio_memoria.py:338`).
3. `app/templates/colaboradores/partials/agenda_edit_dia.html:226` — trocar `old.parentElement.querySelector('#agenda-edit-modal + script')?.remove();` por `if (old.nextElementSibling?.tagName === 'SCRIPT') old.nextElementSibling.remove();`. Cai `test_MORDE_nenhum_js_novo_acha_elemento_por_posicao` (`app/core/tests/test_selo_js_por_posicao.py:14`).

LEI-AKITA: origem=app/chamados/services/fio.py:357, testemunha=app/core/tests/test_contract_direcao_a16.py:112, RED=app/core/tests/test_selo_js_por_posicao.py:14, quem-mais-le=conversa da Central, painel do vínculo e editor da agenda, juizes novos=0, padrao=Policy Enforcement Point

Diff entregue na cópia, sem commit. Sintaxe Python conferida e `git diff --check` limpo. Suíte, execução dos mutantes e comportamento das telas após a cura **[nao verificado]**. [nao verificado]

## 31/12 15:35 · sessao 43adde7881bd · UNIFORMES · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, oito mutantes, suite e verificador | onde: app/colaboradores/views_uniformes.py:70

Diff entregue na cópia, sem commit. [nao verificado]

## Entrega U-1 a U-8

| Item | Alteração | Onde |
|---|---|---|
| U-1 | Ainda não recebi como primeiro motivo, gravando `primeira_entrega`. | `app/colaboradores/services/uniformes.py:34` |
| U-2 | Blocos por pessoa e posto, agrupados após o filtro e com gaveta por peça. | `app/colaboradores/views_uniformes.py:70`, `app/templates/colaboradores/uniformes/lista.html:21` |
| U-3 | Abertos sem paginação automática e com divisor entre blocos. | `app/templates/colaboradores/uniformes/lista.html:17`, `app/static/css/hasner-ponto.css:438` |
| U-4 | A própria pessoa na lista de abertos, pela condição compartilhada de autoria. | `app/colaboradores/services/uniformes.py:220`, `app/templates/colaboradores/uniformes/lista.html:27` |
| U-5 | Botão pequeno da casa com espaço reservado para Enviando. | `app/static/css/hasner-ponto.css:405` |
| U-6 | PDF na faixa do filtro, com opção de inclusão exclusiva de Uniformes. | `app/colaboradores/views_uniformes.py:100`, `app/templates/core/_filtro_ativos.html:29` |
| U-7 | Voltar condicional, origem do Painel e propagação pelas ações. | `app/colaboradores/services/uniformes.py:262`, `app/colaboradores/views_uniformes.py:33`, `app/templates/colaboradores/uniformes/lista.html:5` |
| U-8 | Provas de agrupamento, 60 pedidos, consultas, filtro, retorno e smokes. | `app/colaboradores/tests/test_uniformes.py:288`, `app/colaboradores/tests/test_smoke_uniformes.py:169`, `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:55` |

## Teto

Contagem medida por `git diff --numstat HEAD`, considerando as linhas que entram.

| Categoria | Entram | Saem | Teto |
|---|---:|---:|---:|
| Produto | 49 | 21 | 70 |
| Testes | 120 | 26 | 120 | [nao verificado]

## Afirmações alteradas

| Teste | Velha | Nova | [nao verificado]
|---|---|---|
| `test_primeira_entrega_tamanho_e_inativo` | Primeira entrega era recusada. | Primeira entrega grava um pedido. Tamanho vazio e pessoa inativa seguem recusados. |
| `test_nome_do_autor_na_central` | Nome da pessoa na coluna Quem pediu. | A própria pessoa nos abertos. Nome na gaveta e PDF. |
| Smoke móvel | Camisa G, confirmação em 29/12. | Crachá, Camisa M e Calça 38, confirmação em 31/12. |
| Smoke central | Um pedido filtrado, dois após limpar. | Dois pedidos filtrados, 60 após limpar, com bloco atravessando a posição 50. |

Onde: `app/colaboradores/tests/test_uniformes_pessoa.py:52`, `:94`, `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:31`, `:90`, `app/colaboradores/tests/test_smoke_uniformes.py:169`.

## Oito defeitos para plantar

| Item | Trecho literal → troca | RED esperado |
|---|---|---|
| U-1 | Remover `[('primeira_entrega', 'Ainda não recebi')] +` | `test_primeira_entrega_tamanho_e_inativo`, recusa do motivo. |
| U-2 | `(p.colaborador_id, p.posto_id)` → `p.colaborador_id` | `test_blocos_por_posto_e_filtro_antes_do_agrupamento`, mistura postos. |
| U-2 | `bloco[0].rowspan = len(bloco)` → `bloco[0].rowspan = sum(p.colaborador_id == bloco[0].colaborador_id and p.posto_id == bloco[0].posto_id for p in universo)` | Mesmo teste, rowspan inclui peça escondida. | [nao verificado]
| U-3 | `hx-table-modelo` → `hx-table` no template dos abertos | Smoke central, bloco cortado na divisa de 50. |
| U-4 | `{% if not historico and p.pedido_proprio %}` → `{% if False %}` | `test_nome_do_autor_na_central`, falta A própria pessoa. |
| U-5 | Remover `, #uniformes-lista button[type="submit"].hx-btn-sm` | Smoke central, falha Medida pequena. |
| U-6 | `{% if fu.pdf_ativos_url %}` → `{% if fu %}` | `test_faixa_pdf_opcional_e_volta`, saída comum deixa de ser idêntica. |
| U-7 | `volta = contexto_volta(request) or request.GET.get('contexto_volta')` → `volta = contexto_volta(request)` | Mesmo teste, HX-Redirect perde a origem. | [nao verificado]

Sítios dos mutantes e testemunhas nas referências de U-1 a U-8. Execução dos mutantes [nao verificado].

## Rito

- Sintaxe Python e `git diff --check` conferidos.
- Suite, RED executado, navegador, fotos e aviso após publicação [nao verificado], conforme execução reservada à sessão. [nao verificado]
- Node indisponível nesta cópia. Sintaxe JavaScript [nao verificado].

LEI-AKITA: origem=app/colaboradores/services/uniformes.py, testemunha=ler_pedidos, RED=app/colaboradores/tests/test_uniformes_pessoa.py, quem-mais-le=lista, Histórico, PDF, gaveta, Meus pedidos, pílula do Painel e faixa do filtro, juizes novos=0, padrao=Single Source of Truth

PERGUNTAS DE LEI: 0

## 31/12 15:35 · sessao f16ebce4b500 · INTERVALO-PELO-ADMIN · leitura · origem=Code

RESUMO: nao cabe | estimativa 390/340 e 300/260 [nao verificado] | proximo: devolver o recorte P2 e encaminhar a lista ao DP | onde: app/ponto/turnos.py:865-883

**P1 é viável. P2 falha como garantia da conta.** O recorte alcança nominalmente 332 linhas de produto e 260 de teste, mas deixa o pareador substituir uma das pontas confirmadas pelo administrador. (`app/ponto/turnos.py:865-883`)

## 1. Batida nova entre as duas marcadas

Executei `parear_turnos`, `intervalos_do_turno` e `realizado_dos_turnos` em memória, com Python3 `-B`, sem banco. Como o Django estava indisponível, adaptei em memória as funções de fuso horário necessárias. (`app/ponto/turnos.py:499-544,704-769,1191-1594`)

Resultados com intervalo livre, bordas previstas às 08:00 e 17:00, sem alimentação da ata:

| Batida nova | Pausa reconhecida | Trabalhado |
|---|---|---:|
| Nenhuma | 12:00–13:00 | 480 min |
| 12:30 E | 12:00–12:30 | 510 min |
| 12:30 S | 12:30–13:00 | 510 min |
| 12:01 E | Zero, par de 1 min recusado | 540 min |
| 12:01 S | 12:01–13:00 | 481 min |
| 12:58 E | 12:00–12:58 | 482 min |
| 12:58 S | Zero, par de 2 min recusado | 540 min |

Nos seis ensaios saiu **um turno fechado, sem indicação de turno aberto ou longo**. A pausa confirmada mudou silenciosamente dentro do pareador. (`app/ponto/turnos.py:541-544,745-769,865-883`)

O mecanismo é:

- A flag absorve a batida como interna ao turno. (`app/ponto/turnos.py:1385-1388,1431-1437`)
- O pareamento da pausa admite uma saída marcada seguida de entrada adjacente, mesmo quando essa entrada não tem a flag. (`app/ponto/turnos.py:865-883`)
- O piso de 15 minutos elimina os pares curtos da valorização da pausa. (`app/ponto/turnos.py:496-544`)

Duas ressalvas foram também ensaiadas:

- Com intervalo fixo declarado, os casos de 1 e 2 minutos retornam 480 minutos pelo desconto da janela cadastrada. (`app/ponto/turnos.py:745-768`)
- Com a ata atribuindo `Xi` às duas pontas originais, o pareador preserva os 60 minutos nos seis casos. Essa resposta depende da alimentação da ata. (`app/ponto/turnos.py:808-814,1961-1964`)

**A Resolver não oferece garantia de recuperação.** A grade descarta marcas consecutivas do mesmo tipo distantes menos de dez minutos. O suprajuiz acusa a sobra por `BATIDA_ORFA_FORA_TOLERANCIA` quando o realizado é zero. A lista da Resolver parte dos chamados e das HE. (`app/escala/utils.py:1476-1490,1556-1557`, `app/ponto/supra_juiz.py:595-616`, `app/chamados/services/resolver.py:151-176`)

O resultado integrado de cada caso na Resolver e na folha está [nao verificado].

Algumas das batidas ensaiadas podem ser absorvidas pelas guardas de duplicidade e colisão da criação real. O caso das 12:30 já demonstra o defeito independentemente dessas guardas. (`app/ponto/registro_batida.py:124-155,187-235`)

## 2. Uma ponta órfã

Executei novamente o dia, marcando apenas uma ponta. [nao verificado]

| Flags presentes | Turnos | Pausa | Trabalhado |
|---|---|---:|---:|
| Apenas 12:00 S | 1 fechado | 60 min | 480 min |
| Apenas 13:00 E | 1 fechado | 60 min | 480 min |

A marca órfã passa despercebida. (`app/ponto/turnos.py:407-495,865-883,1463-1471`)

Acrescentando a quinta batida, com as bordas previstas e intervalo livre:

- Só a saída marcada e nova entrada. O dia passa a ter um turno aberto.
- Só a saída marcada e nova saída. Repete os valores da tabela anterior.
- Só o retorno marcado. Repete os seis resultados obtidos com ambas as flags.

Resultados do ensaio em memória. (`app/ponto/turnos.py:407-495,1367-1386,1457-1480`)

Com marcos fixos de intervalo, ambas as variantes órfãs também reproduzem os resultados das duas flags. (`app/ponto/turnos.py:1417-1437`)

**A integridade das duas pontas precisa ser garantida pelo escritor.** (`app/ponto/registro_batida.py:337-397`)

## 3. Portas humanas

| Operação | Caminho existente |
|---|---|
| Inverter pelo Espelho | `app/ponto/views.py:3528-3536` |
| Inverter pelo Trabalhou | `app/ponto/services/veredito_celula.py:600-606` |
| Escritor da inversão | `app/ponto/services/flip_batida.py:77-83` |
| Retratar pelo Espelho | `app/ponto/services/retratar_humano.py:185-195` |
| Recusar batida fora do posto | `app/chamados/services/acoes_chamado.py:416` |
| Ajustar horário ou tipo | `app/chamados/services/regularizacao_ext.py:149-164` |
| Apagar por regularização externa | `app/chamados/services/regularizacao_ext.py:139-145` |
| Aprovar ou rejeitar batida offline | `app/ponto/views.py:485-494` |
| Restaurar retratação | `app/ponto/registro_batida.py:415-427` |
| Restaurar pela revisão do cron | `app/ponto/services/par_relampago_na_lista.py:524-534` |

P1 comporta uma função compartilhada, com **dois pontos de chamada**:

- `anotar`, depois de identificar os campos efetivamente alterados. (`app/ponto/registro_batida.py:355-377`)
- `apagar`, antes da exclusão. (`app/ponto/registro_batida.py:442-450`)

A função deve tratar também inversões e retratações automáticas que passam pela mesma porta, pois igualmente podem deixar uma ponta órfã. (`app/ponto/management/commands/flip_automatico.py:72`, `app/ponto/management/commands/passivo_disputa_retro.py:161`)

Foto e metadados precisam ficar fora desse gatilho. O APK pode anexar foto posteriormente pelo próprio caminho de `anotar`. (`app/api/views_core.py:822-835`, `app/ponto/registro_batida.py:460-475`)

A restauração não reativa a confirmação anterior. (`app/ponto/registro_batida.py:415-427`)

O custo adicional zero no chão permanece sujeito ao selo existente. (`app/ponto/tests/test_selo_chokepoint_escrita.py:380-387`) [nao verificado].

## 4. Confirmação vigente sem campo novo

A solução é uma ação específica em `LogAuditoria`, identificada pelo colaborador, contendo as duas PKs, horários, tipos, motivo e estados anterior e posterior. O modelo já comporta esses dados. (`app/core/models.py:349-379`)

Desfazer e invalidar devem referenciar a PK da confirmação original. O leitor consulta o histórico em ordem de `criado_em, pk`, seguindo o precedente da revisão de pares-relâmpago. (`app/ponto/services/par_relampago_na_lista.py:39-69,543-560`)

A trilha deve ser estrita, aproveitando `evento(estrito=True)`. (`app/core/observ.py:94-153`)

Origem manual, aprovador e `is_intervalo=True` são insuficientes para estabelecer a proveniência. O Trabalhou já produz essa combinação. (`app/ponto/services/veredito_celula.py:618-619`)

A retenção permanente desse histórico está [nao verificado].

## 5. P3 e as perguntas de lei

**(1) Última entrada. Resolvida.** O aviso x_1 permite confirmar a pausa mantendo a pendência final. O ensaio verifica a pausa e preserva os vizinhos. O juiz continua responsável pelo fechamento posicional, conforme a L-115. (`app/docs/LEIS.md:158`, `app/ponto/turnos.py:942-1104`)

**(2) Competência entregue. Resolvida pelo recorte do contrato.** Marcar, desfazer e a invalidação específica ficam restritos à competência aberta. O conflito posterior em entregue segue ao DP. A guarda específica utiliza K10, pois a L-113 permite determinadas intervenções pelas outras portas existentes. (`app/folha/services/competencia_paga.py:23-63`, `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:3754`)

**(3) Trilha no chão. Continua condicionada à solução de P2.** A L-030 protege a entrada do fato e a L-007 exige trilha do ato crítico. Como P2 não garante a conta, permanece a pergunta sobre como recuperar uma invalidação automática cuja trilha falhe, caso esse caminho volte ao escopo. (`app/docs/LEIS.md:65,78`)

## 6. Teto com P1 e P2

Estimativa revisada a partir do x_3, retirando a invalidação pela chegada de nova batida. Todos os números são [nao verificado].

| Arquivo | P |
|---|---:|
| `app/ponto/registro_batida.py` | 92 |
| `app/ponto/signals.py` | 10 |
| `app/ponto/nucleo.py` | 0 |
| `app/ponto/services/intervalo_admin.py` — novo | 150 |
| `app/ponto/services/fechamento.py` | 10 |
| `app/colaboradores/services/calendario.py` | 18 |
| `app/templates/colaboradores/partials/_calendario_grade.html` | 22 |
| `app/ponto/views.py` | 16 |
| `app/ponto/urls.py` | 2 |
| `app/chamados/services/lista_resolver_lavrada.py` | 8 |
| `app/chamados/signals.py` | 4 |
| **Total** | **332/340** |

| Arquivo de teste proposto | T | [nao verificado]
|---|---:|
| `test_intervalo_admin.py` | 180 |
| `test_intervalo_admin_eventos.py` | 40 |
| `test_intervalo_admin_calendario.py` | 40 |
| **Total** | **260/260** |

A reserva nos signals é necessária porque os consumidores reagem a cada gravação. Devem receber o estado final das duas pontas. (`app/ponto/registro_batida.py:301-302`, `app/ponto/signals.py:245-258`)

Também é indispensável certificar a lavra diária. O mensal pode ser atualizado mesmo com recusa da lavra pelo motor. (`app/ponto/services/fechamento.py:1573-1586`)

**O recorte cabe nominalmente, mas entrega P2 com o defeito demonstrado.** A solução integral segura dentro do teto permanece [nao verificado].

## 7. O que ainda pode sair

Há três economias legítimas:

- Oferecer apenas uma dupla elegível inequívoca por dia.
- Usar a Pauta DP existente para os vãos superiores a 120 minutos.
- Emitir o aviso imediato pelo próprio POST da Resolver, mantendo os atos externos no relógio já aprovado de dez minutos.

(`app/docs/CORTES.md:3750,3655-3659`, `app/templates/colaboradores/partials/_calendario_grade.html:161`, `app/chamados/services/lista_resolver_lavrada.py:303-338`)

Essas economias preservam o caso de origem, col990 em 11/12, com pausa de 60 minutos. (`app/docs/CORTES.md:3745`) Entretanto, mesmo restringir o botão a esse caso não impede uma quinta batida posterior. (`app/ponto/turnos.py:865-883`)

**Recomendação:** encerrar este recorte pela lista ao DP. A entrada de obra permite essa saída quando o teto se esgota, e o corte vigente protege expressamente o motor e o juiz do turno. (`CLAUDE.md:269-283`, `app/docs/CORTES.md:3754`)

PERGUNTAS DE LEI: 1

## 31/12 15:34 · sessao 1034a6790303 · - · - · origem=Ronald (tmux)

**P2 cai como garantia geométrica.** Executei `parear_turnos`, `intervalos_do_turno` e `realizado_dos_turnos` em memória, usando `python3 -B`, com adaptação das funções de fuso horário do Django ausente. [nao verificado]

| Nova batida | Pausa reconhecida | Realizado |
|---|---|---:|
| 12:30 E | 12:00–12:30 | 510 min |
| 12:30 S | 12:30–13:00 | 510 min |
| 12:01 E | Nenhuma, abaixo do piso | 540 min |
| 12:01 S | 12:01–13:00 | 481 min |
| 12:58 E | 12:00–12:58 | 482 min |
| 12:58 S | Nenhuma, abaixo do piso | 540 min |

Os seis casos produzem um turno fechado, sem indicação de turno aberto ou longo, com ambas as flags e em modo livre. Com intervalo fixo declarado, os dois casos abaixo do piso retornam 480 minutos, descontando a janela declarada de 60 minutos. Uma ata alimentada com `Xi` nas duas pontas originais preserva o par original nos seis casos. (`app/ponto/turnos.py:541-543,753-768,808-814,875-883,1379-1386,1432-1437,1961-1964`)

Com uma única flag, sem quinta batida, ambas as variantes continuam reconhecendo a pausa de 60 minutos. Com a quinta batida e marcos fixos, as duas variantes reproduzem integralmente os mesmos resultados da tabela, ressalvada a janela declarada. (`app/ponto/turnos.py:875-883,1417-1437`)

O caminho integrado até a Resolver permanece [nao verificado]. A grade deduplica batidas consecutivas de mesmo tipo em menos de dez minutos. A classificação `BATIDA_ORFA_FORA_TOLERANCIA` exige realizado zero. A fonte da Resolver parte de chamados e HE. Portanto, a presença da quinta batida tampouco garante um caso na fila. (`app/escala/utils.py:1476-1490,1555; app/ponto/supra_juiz.py:595-616; app/chamados/services/resolver.py:151-176`)

A criação real também tem condições próprias. A nova S às 12:01 exatas, se já existir S às 12:00, é reutilizada pelo dedup de 60 segundos. Colisões de tipos opostos e correção de tipo retroativa dependem das guardas aplicáveis. (`app/ponto/registro_batida.py:186-197,219-228; app/api/views_core.py:571-602`)

## 31/12 15:33 · sessao 779b53fc3f5b · SENHA-ERRADA-MEDE-O-LIMITE · leitura · origem=Code

RESUMO: cabe | estimativa 176/180 e 247/250 | proximo: registrar aval de 31/12 e abrir RED da fatia 1 | onde: app/core/signals.py:116

**Conferência da cópia.** Executei os comandos solicitados. A cópia contém o código das contas com código e alias. Entretanto, não contém `.git` nem os três arquivos de anexos. A identidade exata da main está [nao verificado]. Usei os anexos fornecidos no pedido. A subida das contas em 30/12 às 13:14 está registrada em `app/docs/BACKLOG.md:2959`.

## A. Censo da entrada

| Porta | Caminho conferido |
|---|---|
| Site `/login/` | `login_view` → `autenticar_colaborador` → `authenticate`. `app/core/views.py:50–63` |
| Aplicativo | `api/views_core.py::api_login` → mesmo autenticador. `app/api/views_core.py:199–217` |
| API completa, incluindo clientes antigos | `api/views.py::api_login` → mesmo autenticador. `app/api/views.py:220–238` |
| `/admin/login/` | `LoginAdmin`, derivado de `AdminAuthenticationForm`. `app/core/admin.py:144,285` |
| Troca de senha pelo site | `request.user.check_password` → `credenciais.trocar_senha_do_dono`. `app/core/views.py:303–316` |
| Troca pelo aplicativo | Conferência direta por `check_password`, nos dois kernels. `app/api/views_core.py:1209`, `app/api/views.py:2904` |
| Troca pelo `/admin/` | Encaminha contas de gestão à troca da casa ou utiliza a troca do Django. `app/core/views.py:286–291` |
| Diagnóstico administrativo | Chamada de `authenticate` em comando de diagnóstico. `app/colaboradores/management/commands/diagnostico_login.py:57` |

**A mudança decisiva desde o contrato de 29/12** é que já existe uma passagem comum ainda mais central que `autenticar_colaborador`.

`core/signals.py::_authenticate_conta` resolve o identificador e chama o autenticador original do Django. A substituição de `ModelBackend.authenticate` está instalada em `app/core/signals.py:113–125`. Os sinais são carregados pelo `CoreConfig.ready`, em `app/core/apps.py:8`.

É ali que deve nascer a observação da tentativa. O escritor da medida deve morar em `core/credenciais.py`, seguindo o contrato de escritor único. `app/docs/LEIS.md:65`.

Há uma distinção indispensável.

- O backend conhece o resultado da autenticação da credencial.
- A admissão definitiva ainda passa pelas regras de cadastro, perfil e dispositivo. `app/api/login_helpers.py:157–175`, `app/core/admin.py:145–148`, `app/api/views_core.py:214–217`.

O resultado gravado deve expressar essa distinção. Uma recusa posterior jamais vira senha errada.

**`user_login_failed` sozinho é insuficiente.** Ele não fornece os acertos e não alcança as conferências diretas de senha nas trocas. A implementação interna desse sinal na versão instalada do Django está [nao verificado]. `app/core/views.py:303`, `app/api/views_core.py:1209`.

## B. Identidade da conta

A sequência atual é esta.

1. O site e as APIs normalizam o identificador pelo `username_para_login`. CPF formatado vira os seus onze dígitos. `app/core/identifiers.py:81–94`, `app/api/login_helpers.py:151`.
2. O cadastro pessoal cria o usuário Django com o CPF como `username` e relaciona o colaborador à empresa. `app/colaboradores/views.py:1419–1434`.
3. Para contas de equipe, código e alias vigente resolvem para o mesmo usuário mediante `NomeReservadoConta`. O alias removido permanece reservado, mas deixa de permitir entrada. `app/core/signals.py:101–111`, `app/colaboradores/models.py:756–782`.
4. A identidade durável da medida é `User.pk`, dentro do schema do inquilino. O código, o alias e a grafia podem mudar. `app/colaboradores/services/contas_setores.py:350–356`.

**Chave proposta**

| Situação | Identificação gravada |
|---|---|
| Conta pessoal encontrada | ID interno da conta e ID da empresa |
| Conta de gestão encontrada | ID interno da conta, empresa quando inequivocamente associada |
| Identificador desconhecido | Conta e empresa nulas, HMAC com segredo e domínio do tenant |
| Alias retirado ou conta de campo | Recusa cadastral, fora da contagem de senha errada |

Essa classificação deve aproveitar a resolução existente em `app/core/signals.py:101–122`. A implementação proposta está [nao verificado].

A conta de gestão pode ter um titular externo ou uma ligação própria, distinta do login pessoal do colaborador. Portanto, preencher empresa por conveniência fabricaria uma associação. `app/colaboradores/models.py:672–699`.

## C. Tabela e subida

Proponho uma tabela de eventos, com uma linha por tentativa observada.

| Campo | Finalidade |
|---|---|
| `id` | Identidade do evento |
| `usuario_id` | ID interno, anulável |
| `empresa_id` | Empresa no instante da tentativa, anulável |
| `criado_em` | Instante da conferência, com fuso |
| `casca` | Site, API ou admin |
| `resultado` | Senha errada, credencial aceita ou identificador desconhecido |
| `identificador_hmac` | Somente para identificador desconhecido |
| `origem_hmac` | Origem pseudonimizada |

Modelo proposto em `app/core/models.py`, junto das entidades de auditoria e credenciais existentes. `app/core/models.py:349–393`. Campos e índices definitivos [nao verificado].

Usaria referências escalares para conservar o fato observado durante os 30 dias, inclusive se a conta posteriormente mudar de vínculo ou for excluída. Índices por instante e por conta/instante. [nao verificado].

**Banco.** `core` está em `TENANT_APPS`; o schema `public` tem autenticação própria, mas não tem a tabela de `core`. A medida pertence ao banco lógico do inquilino. `app/config/settings/saas.py:22–53,83–94`, `app/config/urls_public.py:7`.

**Migration.** Uma `0020`, exclusivamente aditiva, dependente da `0019_troca_obrigatoria_da_conta`. A última migration encontrada foi `app/core/migrations/0019_troca_obrigatoria_da_conta.py:37–53`.

O deploy aplica as migrations dos tenants antes do HUP gracioso. Os workers anteriores continuam atendendo enquanto terminam suas requisições. A janela oficial dos 30 dias deve começar depois da subida e do smoke completo das cascas. `bin/deploy.sh:283–312`.

### Custo previsto por tentativa

| Caminho | Consultas adicionais estimadas |
|---|---|
| Conta encontrada | Até 2 SELECT e 1 INSERT |
| Identificador desconhecido | 1 SELECT e 1 INSERT |
| Fora do período ou excluído | Zero INSERT |
| Renovação de sessão e token | Zero |

São estimativas de desenho [nao verificado]. A resolução de CPF deve continuar dispensando consulta à tabela de aliases, conforme o teste existente em `app/api/tests/test_login_campos.py:71–86`.

**Guarda de falha.** O escritor da medida deve ter transação isolada por savepoint, com a captura da exceção do lado de fora. A casa já demonstra precisamente essa necessidade em `app/core/observ.py:94–139`.

O aviso interno usa o contador de engolidos e um `ERROR` com operação e causa sanitizada. O resultado original da autenticação permanece válido. Nunca se encaminham senha, identificador digitado ou conteúdo arbitrário da exceção à trilha. `app/core/observ.py:50–92`.

A latência efetiva da escrita deverá ser medida. [nao verificado].

## D. O que fica fora da contagem

| Caso | Resultado esperado | Fundamento |
|---|---|---|
| Formulário vencido, CSRF 403 | Zero ocorrências | `app/config/settings/base.py:59`, `app/core/views.py:1214–1250` |
| Campos vazios | Zero ocorrências | `app/api/login_helpers.py:141–149` |
| Senha atual errada durante troca | Zero ocorrências | `app/core/views.py:303`, `app/api/views_core.py:1209` |
| Renovação JWT | Zero ocorrências | `app/api/views_core.py:129–193` |
| Entrada por token WebView | Zero ocorrências | `app/core/views.py:1255–1280` |
| Conta bloqueada por cadastro | Zero falhas de senha | `app/core/credenciais.py:439–449` |
| Colaborador desligado, inativo ou empresa inativa | Zero falhas de senha | `app/api/login_helpers.py:130–137,170–175` |
| Conta de campo | Zero falhas de senha | `app/colaboradores/mixins.py:340–345` |
| Diagnóstico e autenticações sem pedido de entrada | Zero ocorrências | `app/colaboradores/management/commands/diagnostico_login.py:57` |

O detalhe mais importante é que `authenticate` pode devolver `None` também para uma conta cadastrada e bloqueada. A medida precisa conhecer o estado cadastral antes de classificar esse resultado como senha errada. `app/core/signals.py:116–122`, `app/core/credenciais.py:439–449`.

## E. Retenção e número ao fim dos 30 dias

A rotina existente que aproveitaria é `calcular_metricas`, executada diariamente às 04:32. Ela já materializa resultados datados e isola falhas de cada métrica. `app/config/crons.py:460`, `app/inteligencia/management/commands/calcular_metricas.py:30–46`.

O procedimento proposto é:

- Agregar as tentativas pela função real de leitura da tabela.
- Publicar a fotografia final dos 30 dias.
- Expurgar eventos anteriores ao corte de retenção.
- Encerrar a coleta ao terminar o período.

O armazenamento de resultados agregados já existe em `MetricaSnapshot`, com cálculo idempotente. `app/inteligencia/metricas.py:36–56`, `app/inteligencia/models.py:81–108`.

O cron atual está configurado para o schema Juliani. Para abranger outros tenants, existe `para_cada_tenant`, inclusive com opção de alcançar os inativos. `app/config/crons.py:17–21`, `app/tenants/cron.py:13–30`. A extensão proposta está [nao verificado].

**Número a entregar ao Ronald**, somente agregado:

- Entradas com credencial aceita, falhas de senha e identificadores desconhecidos.
- Quantidade de contas distintas com falhas.
- Distribuição de falhas por conta.
- Contas que repetiram falhas e posteriormente acertaram a senha.
- Quantidade de tentativas sem classificação devido a falha da medida.

A regra da medição pela função real está em `app/docs/LEIS.md:61`. Todos esses números ainda estão [nao verificado].

O vigia atual de login agrega por IP a partir do access log. Sua finalidade é detectar ruptura da entrada do aplicativo. `bin/vigia_logins_conta.py:18–37`, `app/config/crons.py:343–348`.

A exclusão diária dos registros vencidos acontecerá na passada seguinte do cron. A retenção das cópias de segurança está [nao verificado].

## F. Sigilo e classificação da tabela

### Registros atuais

- Login pelo site grava `Login: {user.username}`. Para conta pessoal, esse valor pode ser o CPF. `app/core/views.py:73–74`, `app/colaboradores/views.py:1422`.
- Logout grava o mesmo identificador textual. `app/core/views.py:89`.
- A troca de senha pelo titular inclui `user.username` na descrição. `app/core/credenciais.py:541–544`.
- A auditoria existente guarda IP. `app/core/auditoria.py:18–22`, `app/core/models.py:365`.

O contrato prevê substituir os identificadores textuais por identificadores internos nas descrições tocadas. Colunas de auditoria já existentes precisam continuar com sua semântica. `app/core/observ.py:94–139`.

### Obrigações da tabela nova

| Obrigação | Local |
|---|---|
| CLASSIFICAR a entidade e declarar seu escritor | `app/core/portas.py:38–40,475–483` |
| Inventariar HMACs e referências escalares no tratamento de dados pessoais | `bin/sombra_regras_pessoais.py:186–200` |
| Conferir inventário dos modelos antes do deploy | `bin/inventario_pessoal_dos_modelos.py:65–94` |
| Regenerar MAPA.md e ARQUITETURA.mmd pelo gerador existente | `app/core/management/commands/gerar_diagrama.py:862–876` |
| Conferir contratos de entidades e portas | `app/core/tests/test_censo_escritas.py:312–359` |

Classificação proposta: família `cadastro`, escritor `core/credenciais.py`, contemplando tanto a gravação quanto o expurgo. `app/core/portas.py:475`. [nao verificado].

Os HMACs devem ser tratados explicitamente no inventário. A detecção de colunas pessoais por nome não garante encontrar todos os campos sensíveis. `bin/sombra_regras_pessoais.py:174–195`.

## G. Prova antes do código

### Casos com gabarito

| Caso | Resposta esperada |
|---|---|
| Duas senhas erradas no site e uma no aplicativo, mesma conta | 3 falhas em uma conta |
| Código e alias vigente, mesma conta | Mesma identidade interna |
| Senha correta depois de três erros | 3 falhas e 1 acerto |
| Identificador desconhecido repetido | 2 eventos desconhecidos, zero conta fictícia |
| Conta bloqueada ou alias retirado | Zero falhas de senha |
| Dois pedidos simultâneos | 2 eventos completos |
| Escrita da medida indisponível | Entrada conserva o resultado original |
| Evento de 29 dias e evento de 31 dias | Conserva o primeiro, expurga o segundo |
| Fim do período experimental | Fotografia agregada, coleta encerrada |

Gabaritos propostos com fundamento em `app/core/signals.py:101–125`, `app/api/login_helpers.py:140–175`, `app/core/observ.py:130–139`. Execução [nao verificado].

### Oito defeitos plantados

O teste deve ficar vermelho diante de cada defeito: [nao verificado]

1. Medir duas vezes a mesma tentativa.
2. Separar a mesma conta pelo código e pelo alias.
3. Misturar contas de tenants diferentes.
4. Perder uma tentativa simultânea.
5. Classificar conta bloqueada como senha errada.
6. Gravar CPF, alias, senha ou IP bruto.
7. Propagar falha de gravação da medida para a entrada.
8. Expurgar antes de publicar o resultado final ou conservar evento vencido.

Rito exigido em `.claude/skills/cura-e-selos/SKILL.md:16–20,38–57`.

### Testes existentes que exigem conferência [nao verificado]

- `app/api/tests/test_login_campos.py:71–86` compara consultas com o autenticador original. Se a instrumentação alcançar chamadas diretas sem request, a igualdade de consultas quebra. A medição proposta fica restrita às portas HTTP reais.
- `app/api/tests/test_login_campos.py:137–175` já cobre código, alias retirado, bloqueio e os quatro caminhos de entrada.
- `app/api/tests/test_contract_paridade_kernels.py:23–37` acusa alteração de uma API esquecida na outra.
- `app/core/tests/test_selo_diagrama_do_codigo.py:44–57` acusa documentação estrutural desatualizada.
- `bin/inventario_pessoal_dos_modelos.py:65–94` acusa coluna pessoal descoberta sem inventário.
- `app/core/tests/test_chave_contas.py:80–92` e `app/core/tests/test_contas_setores_sombra.py:48–52` enumeram explicitamente tabelas em seus retratos. Conferir o lugar da nova entidade nas provas de ausência de escrita indevida.

Também devem continuar verdes os contratos de login, sessão única, troca obrigatória e renovação. `app/core/tests/test_login_view.py:44–77`, `app/core/tests/test_sessao_unica.py:24`, `app/api/tests/test_api_login.py:66–167,221–255`.

Quebras efetivas da suíte [nao verificado]. [nao verificado]

## H. Quatro contra-exemplos

| Contra-exemplo | Resultado correto |
|---|---|
| Uma pessoa erra pelo site e pelo aplicativo | Identidade de conta única. `app/core/signals.py:116` |
| Duas empresas usam o mesmo CPF | Em tenants distintos, duas identidades isoladas. Dentro do mesmo schema, o modelo atual exige CPF único, inclusive entre empresas. `app/colaboradores/models.py:321`, `app/config/settings/saas.py:83–94` |
| Duas falhas simultâneas | Dois eventos independentes. Nenhum contador em memória nem atualização concorrente por leitura e sobrescrita. [nao verificado] |
| Dez pessoas entram pela rede de um posto | Cada tentativa pertence à sua conta. A origem serve à análise agregada, sem decidir acesso. [nao verificado] |

O último contra-exemplo está sustentado pelo dado fornecido: 29 recusas numa rede em um dia, compartilhada por até dez pessoas. A distribuição dessas recusas entre as contas continua [nao verificado].

## I. Teto

Estimativa de linhas acrescentadas, sujeita a conferência pelo diff real [nao verificado].

| Arquivo de produto | Linhas |
|---|---:|
| `app/core/models.py` | 17 |
| `app/core/migrations/0020_*.py` | 24 |
| `app/core/signals.py` | 20 |
| `app/core/credenciais.py` | 80 |
| `app/core/views.py` | 2 |
| `app/core/middleware.py` | 6 |
| `app/api/login_helpers.py` | 3 |
| `app/config/settings/base.py` | 6 |
| `app/inteligencia/management/commands/calcular_metricas.py` | 12 |
| `app/core/portas.py` | 2 |
| `bin/sombra_regras_pessoais.py` | 4 |
| **Total** | **176/180** |

| Arquivo de teste | Linhas | [nao verificado]
|---|---:|
| Novo `app/core/tests/test_medida_login.py` | 200 |
| `app/api/tests/test_login_campos.py` | 22 |
| `app/inteligencia/tests/test_command_metricas.py` | 18 |
| `app/tenants/test_isolamento.py` | 7 |
| **Total** | **247/250** |

Cabe, com margem pequena. O teto de uma volta exige reaproveitar as fixtures e os contratos existentes. `CLAUDE.md:277–283`.

## J. Obras em voo e rito

| Obra | Relação com esta fatia |
|---|---|
| ESCOPO-POR-BASE, Contas por setor e alias | Alterou a própria resolução da entrada. Pouso registrado em 30/12. `app/docs/CORTES.md:3930–3939`, `app/docs/BACKLOG.md:2959` |
| UAC-SENHA-E-BLOQUEIO | Alterou senha, situação cadastral, troca obrigatória e `core/credenciais.py`. `app/docs/CORTES.md:3315–3330` |
| ESCOPO-POR-BASE, virada e arquivos | Continua dependente da palavra do Ronald. `app/docs/BACKLOG.md:2959`, `app/docs/CORTES.md:3962` |
| ESMERIL-NA-RUA, bibliotecas | Inclui mudanças de dependências da entrada. Sobreposição efetiva na árvore candidata [nao verificado]. `app/docs/CORTES.md:3776` |

**Rito de mão única obrigatório**, tanto pela migration quanto por ser a entrada de todos. `bin/mao_unica.py:26,254–292`, `app/docs/CORTES.md:3949–3953`.

Ordem do próximo marco:

1. Registrar o aval de 31/12, pois o BACKLOG da cópia ainda registra a espera. `app/docs/BACKLOG.md:2960`.
2. Conferir a árvore candidata e fechar o RED.
3. Construir, plantar os oito defeitos, rodar verificador, suíte inteira e bateria. `.claude/skills/cura-e-selos/SKILL.md:38–57`.
4. Fazer replay de credenciais na sombra, usando a porta existente. `app/core/management/commands/replay_credenciais.py:2–25`.
5. Leitura final no opus e `APROVA-DIFF` do diff que efetivamente pousará. `.claude/skills/codex-e-agentes/SKILL.md:28–31`.
6. Merge, migration e deploy no mesmo ato. A antiga janela de autenticação por horário foi retirada em 06/12. `app/docs/LEIS.md:135`, `bin/deploy.sh:127–130`.

**Conclusão:** a fatia 1 cabe sobre o autenticador comum instalado pelas contas. O dado fornecido sustenta a necessidade da medida, mas a quantidade de contas que um limite atingiria permanece [nao verificado]. O desenho da fatia 2 continua fora do aval recebido.

PERGUNTAS DE LEI: 0

## 31/12 15:33 · sessao b732cfd991c5 · - · - · origem=Ronald (tmux)

**P1 cabe em uma função comum, com dois pontos de chamada.** `anotar`, depois de determinar a alteração efetiva, e `apagar`, antes da exclusão. (`app/ponto/registro_batida.py:355-397,431-459`)

| Ato | Caminho |
|---|---|
| Inversão avulsa e Trabalhou | `app/ponto/views.py:3528-3536`, `app/ponto/services/veredito_celula.py:600-606`, `app/ponto/services/flip_batida.py:80` |
| Retratação humana e recusa GPS | `app/ponto/services/retratar_humano.py:185-195`, `app/chamados/services/acoes_chamado.py:416` |
| Correção e exclusão pela regularização externa | `app/chamados/services/regularizacao_ext.py:139-164` |
| Aprovação e rejeição offline pelo DP | `app/ponto/views.py:485-494` |
| Restauração humana e revisão do cron | `app/ponto/services/retratar_humano.py:217`, `app/ponto/services/par_relampago_na_lista.py:524-534` |

O gatilho precisa distinguir mudanças efetivas de tipo, timestamp, retratação e origem da anexação de foto e outros metadados. O APK anexa foto posteriormente pela mesma porta. Existem também inversões e retratações por comandos, que podem alcançar a mesma função de invalidação. (`app/ponto/registro_batida.py:369-384,460-475`, `app/api/views_core.py:822-835`, `app/ponto/management/commands/flip_automatico.py:72`, `app/ponto/management/commands/passivo_disputa_retro.py:161`)

Django Admin é somente leitura. Colaborador e posto efetivo têm `PROTECT`. Exclusões em massa da porta são restritas ao banco de ensaio. (`app/ponto/admin.py:11-15`, `app/core/admin.py:66-79`, `app/ponto/models.py:27,95-101`, `app/ponto/registro_batida.py:480-514`)

**Proveniência** — ação específica em `LogAuditoria`, identificada pelo colaborador, contendo ambas PKs e estados. Desfazer e invalidar referenciam a PK da confirmação original. Ler por ordem `(criado_em, pk)`, aproveitando o índice existente de modelo/objeto. Gravar por `evento(estrito=True)`. A origem manual e o aprovador são insuficientes, pois Trabalhou também grava essas marcas. (`app/core/models.py:349-379`, `app/core/observ.py:94-153`, `app/ponto/services/par_relampago_na_lista.py:39-69,543-560`, `app/ponto/tests/test_veredito_view.py:369-372`). Retenção permanente da trilha [nao verificado].

**Competência entregue** — o veto específico deve usar K10 e a trava da entrega. A guarda genérica permite atos em determinados meses com TXT, conforme L-113. O contrato fornecido, item 5, determina o encaminhamento do conflito ao DP. (`app/folha/services/competencia_paga.py:23-63`, `app/ponto/services/fechamento.py:2048-2116`, `app/docs/LEIS.md:160-161`)

O teste de custo do chão permanece necessário [nao verificado]. A função de invalidação em `anotar/apagar` pode evitar consultas adicionais nas criações e na anexação de foto. (`app/ponto/registro_batida.py:229-235,369-384,460-475`).

## 31/12 15:33 · sessao 9f684cbf1ee3 · VINCULAR-UI · leitura · origem=Code

RESUMO: cabe | estimativa 28/60 e 92/100 | proximo: RED dos oito recortes e dos sete endereços antigos | onde: app/colaboradores/views.py:96

## A. Tela atual e mudança

A tela já apresenta seis colunas — matrícula, colaborador, posto, escala, Ok e APP. Usa páginas de 25 pessoas, exceto quando há busca digitada. (`app/templates/colaboradores/vincular.html:54`, `app/colaboradores/views.py:120`)

Hoje filtra cumulativamente por:

- Busca por nome, duas matrículas, nome do posto, CEP e empresa. (`app/colaboradores/views.py:76`)
- Empresa, estado do vínculo, postos a revisar e estado do aplicativo. (`app/colaboradores/views.py:82`)
- Praça e Posto ainda estão ocultos e ausentes da leitura da querystring. (`app/colaboradores/views.py:96`, `:148`)

A peça compartilhada já comporta os quatro campos na ordem pedida.

| Opção de `fu` | Uso no Vincular |
|---|---|
| `uma_linha` | Ativar. `_filtro_campos.html:26` |
| `mostrar_empresa` | Manter. `_filtro_empresa.html:1` |
| `ocultar_local` | Desativar para apresentar Praça e Posto. `_filtro_campo_praca.html:1`, `_filtro_posto.html:1` |
| `pracas`, `postos` | Entregar pares de identificador e nome. `_filtro_campo_praca.html:6`, `_filtro_posto.html:6` |
| `form` | Manter `vinculo-form`. `_filtro_busca.html:9` |
| `autocomplete_off` | Disponível para os quatro campos. `_filtro_posto.html:3` |

Todos os caminhos acima são de `app/templates/core/`.

A Central fornece Urgência no quarto lugar. O componente já oferece Posto nesse lugar quando `mostrar_urgencia` está desligado. A opção de dados que falta no contexto da Central para essa finalidade é `postos`, já reconhecida pelo componente. Nenhuma extensão da grade compartilhada é necessária. (`app/chamados/views.py:875`, `app/templates/core/_filtro_campos.html:39`)

## B. Universo das opções e consultas

A fonte é a lista `todos`, construída antes de `cf.aplicar`. Ela contém todos os colaboradores ativos, com posto, empresa do posto e praça carregados por `select_related`. (`app/colaboradores/views.py:112-120`)

Dela devem sair duas coleções deduplicadas por PK e ordenadas pelo nome. Os mesmos postos e praças permanecem disponíveis independentemente de empresa, busca, pílula ou página escolhida. (`app/docs/CORTES.md:4648`)

**Custo previsto pela leitura do código:**

| Consulta de negócio | Hoje | Depois |
|---|---:|---:|
| Colaboradores e relações diretas | 1 | 1 |
| Escalas ativas e tipos | 1 | 1 |
| Blocos dos tipos de escala | 1 | 1 |
| Pessoas com geolocalização | 1 | 1 |
| Pessoas com push ativo | 1 | 1 | [nao verificado]
| Empresas do seletor | 1 | 1 |
| Total habitual | **6** | **6** |

Fonte: `app/colaboradores/views.py:105-118`, `app/templates/core/_filtro_empresa.html:7`.

No parcial HTMX, a consulta do seletor de empresas pode sequer ser avaliada, ficando cinco consultas dessa camada. Prefetches também podem ser dispensados quando faltam registros relacionados. O custo integral da requisição, incluindo autenticação e navbar, está [nao verificado]. (`app/colaboradores/views.py:151`, `app/core/context_processors.py:108`)

A exigência é **zero consultas adicionais**. O teste existente já verifica custo constante ao aumentar a quantidade de pessoas. (`app/colaboradores/tests/test_vincular_ui_filtros.py:134`)

## C. Pílulas

A conta já está no lugar certo. Cada pílula substitui o filtro do seu próprio quadro, conserva os demais e conta `len(cf.aplicar(todos, recorte, ...))`. (`app/colaboradores/views.py:125-136`)

`core/filtro.py` já oferece:

- Leitura de `praca` e `posto`. (`app/core/filtro.py:34`, `:73`)
- Comparação exata por PK e combinação cumulativa. (`app/core/filtro.py:155-187`)
- Composição da querystring. (`app/core/filtro.py:230`)

Basta declarar os dois leitores em `_VINCULO_LEITOR` e incluir os campos na leitura da view. Os oito números passam a considerar os dois campos pelo aplicador existente. (`app/colaboradores/views.py:82`, `:96`, `:135`)

## D. Endereços e gaveta

| Percurso | Tratamento |
|---|---|
| Entrada direta | Ler `praca` e `posto` junto aos filtros atuais. `app/colaboradores/views.py:96` |
| Mudança de campo | O formulário envia os campos juntos e recebe a URL canônica. `app/templates/colaboradores/vincular.html:32`, `app/colaboradores/views.py:154` |
| Página seguinte | `querystring` já acompanha os links de paginação. `app/templates/colaboradores/partials/vinculos_tabela.html:17` |
| Volta de outra tela | Preservar o envelope e os parâmetros existentes de posição. `app/core/respostas.py:38`, `:99`, `app/templates/colaboradores/vincular.html:73` |
| Gaveta aberta | O endereço da lista permanece onde estava. `app/templates/colaboradores/vincular.html:107` |
| Depois de gravar | `camposVinculo` já reconhece `praca` e `posto`. A recarga restaura endereço e posição. `app/templates/colaboradores/vincular.html:83`, `:129`, `:149` |

**Atenção:** retirar `praca` e `posto` de `contexto["filtros"]`, pois esse dicionário vira campos ocultos. Os dois passam a ter seus próprios selects. Caso contrário, o formulário envia nomes duplicados. (`app/colaboradores/views.py:145`, `app/templates/colaboradores/vincular.html:35`)

Os sete endereços legados são `pendentes`, `sem_posto`, `sem_escala`, `completos`, `revisar`, `empresa_id` e `q`. A adaptação existente deve ser preservada. (`app/docs/CORTES.md:4144`, `app/colaboradores/views.py:97-109`)

Caso a pessoa mude de posto e deixe de caber no recorte, desaparece somente após fechar a gaveta. Se a última página deixar de existir, o paginador ajusta a página válida. (`app/docs/CORTES.md:4653`, `app/colaboradores/views.py:121`)

## E. Testes e consumidores atingidos [nao verificado]

| Prova existente | Consequência |
|---|---|
| `test_modelo_da_casa` | Hoje observa dois campos. Deve passar a observar quatro, com as mesmas medidas. `app/core/tests/test_modelo_da_casa.py:94-96` |
| `test_barra_e_tabela_no_navegador` | As URLs simuladas dos pedidos HTMX ganham Praça e Posto. `app/colaboradores/tests/test_vincular_ui_filtros.py:206-211` |
| `test_custo_fixo_com_escalas_personalizadas_distintas` | Deve continuar com custo constante, inclusive com os novos filtros. `app/colaboradores/tests/test_vincular_ui_filtros.py:134` |
| `test_bytes_dos_consumidores` | Já possui uma prova explícita dos quatro campos do Vincular na ordem desejada. `app/chamados/tests/test_central_filtro.py:52-57` |
| `test_linha_tab_foco_e_equipe` | Guarda a ordem própria da Central. `app/chamados/tests/test_central_filtro.py:121-136` |
| `test_origem_mouse_e_teclado` | Aproveitável para provar a conservação do novo recorte após gravar. `app/colaboradores/tests/test_vincular_gaveta.py:198` |

Os contextos de identidade por bytes incluem Escalas, Holerite, Contas, Uniformes, Histórico, Retrato, Gestão, Colunas e Parcial. Devem conservar seus nove resultados. (`app/chamados/tests/test_central_filtro.py:25-57`)

O teste de identidade do modo antigo do Vincular também pode continuar existindo. A prova da rota real passa a exigir quatro campos. Assim se protege tanto o modo antigo do componente quanto a nova configuração. (`app/chamados/tests/test_central_filtro.py:52`, `app/core/tests/test_modelo_da_casa.py:94`)

Resultados de execução [nao verificado].

## F. Bordas

| Caso | Resposta esperada |
|---|---|
| Pessoa sem posto | Entra sem filtro local. Fica fora quando uma praça ou posto específico é escolhido. `app/colaboradores/models.py:324`, `app/core/filtro.py:155-187` |
| Posto A DEFINIR | Continua contando como Sem posto, mas possui PK e praça reais e pode ser encontrado pelos dois campos. `app/colaboradores/views.py:68-69` |
| Posto sem praça | O modelo exige praça. Se houver objeto incompleto em memória, fica fora do recorte de praça e pode casar pelo posto. `app/colaboradores/models.py:231`, `app/core/filtro.py:155` |
| Posto inativo com pessoa ativa | Deve aparecer no seletor e encontrar a pessoa. O universo autorizado é de colaboradores ativos. `app/docs/CORTES.md:4648`, `app/colaboradores/views.py:112` |
| Valor torto ou PK inexistente | Recorte vazio, sem erro de conversão. O aplicador compara texto com PK. `app/core/filtro.py:79-86`, `:155-187` |
| Campo vazio ou `todos` | Ausência de filtro. `app/core/filtro.py:79-86` |

Há um cuidado adicional com o endereço torto. Os selects atuais, quando nenhum identificador casa, podem aparentar “Todas as praças” ou “Todos os postos”, apesar do recorte vazio. O ajuste proposto é uma opção selecionada, oculta entre as escolhas disponíveis, identificando o valor indisponível. Deve ser opt-in do Vincular, preservando o valor no formulário até Limpar ou nova escolha. (`app/templates/core/_filtro_campo_praca.html:5-6`, `app/templates/core/_filtro_posto.html:5-6`, `app/templates/colaboradores/vincular.html:83-88`)

Existência desses casos em produção [nao verificado].

## G. Grade e gaveta

A grade compartilhada usa quatro células de no mínimo 220 px, separadas por 8 px. O espaço interno mínimo para as quatro é 904 px. Os campos têm 30 px de altura, letra 12 e raio de 6 px. (`app/templates/core/_filtro_campos.html:31`, `app/templates/core/_filtro_posto.html:4`)

| Largura | Resultado esperado |
|---|---|
| 1366 | Busca, Empresa, Praça e Posto na mesma linha. |
| 1920 | Mesma ordem, com as quatro células ampliadas. |

Previsão pelo CSS de `app/templates/core/_filtro_campos.html:31` e `app/static/css/hasner-ponto.css:294-295`. Medidas no navegador [nao verificado].

A gaveta é sobreposta, com posição fixa e largura solicitada de 1100 px. A lista fica inerte enquanto aberta, sem redução de sua largura. (`app/templates/core/_drawer_generico.html:4`, `:20-21`, `app/templates/colaboradores/vincular.html:111`, `:124`)

A prova nova mede exclusivamente 1366 e 1920. O ensaio existente de 375 continua, com os endereços atualizados, conforme o aval. (`app/docs/CORTES.md:4640`)

## H. Prova escrita antes da construção

Usar a fixture existente com os índices 00 a 36. Em um teste isolado, acrescentar uma segunda praça com posto B inativo, vincular a pessoa 32 a ele e tornar a 36 inativa em outro posto. (`app/colaboradores/tests/test_vincular_ui_filtros.py:28-44`)

Ordem dos números da tabela abaixo: Incompletos, Sem posto, Sem escala, Completos, Postos a revisar, Pendente, Parcial, OK. (`app/colaboradores/views.py:52-62`)

| Recorte | Pessoas esperadas | Números das pílulas |
|---|---|---|
| Praça original | 00, 30, 31 | 2, 1, 1, 1, 3, 0, 2, 1 |
| Posto Azul | 30, 31 | 1, 0, 1, 1, 2, 0, 2, 0 |
| Praça original + Azul | 30, 31 | 1, 0, 1, 1, 2, 0, 2, 0 |
| Segunda praça + Azul | Nenhuma | 0, 0, 0, 0, 0, 0, 0, 0 |
| Segunda praça + B + empresa Beta | 32 | 1, 0, 1, 0, 0, 1, 0, 0 |
| Praça original + busca NEXT-00 | 00 | 1, 1, 0, 0, 1, 0, 0, 1 |
| Praça original + A DEFINIR + Sem posto + OK + Revisar | 00 | 1, 1, 0, 0, 1, 0, 0, 1 |
| Praça original + Azul + Sem escala + Parcial + Revisar | 31 | 1, 0, 1, 1, 1, 0, 1, 0 |

Resultados esperados pela fixture e pelas definições em `app/colaboradores/views.py:52-85`. Execução [nao verificado].

Em cada caso, conferir também as opções invariáveis e seguir as pílulas apagadas para confrontar o número com o total da lista. (`app/colaboradores/tests/test_vincular_ui_filtros.py:78-86`)

Complementar com a paginação de 26 pessoas no mesmo posto, a volta pelo navegador e a saída da pessoa do recorte após mudar de posto na gaveta. (`app/colaboradores/tests/test_vincular_gaveta.py:198`, `:234`)

### Seis defeitos para plantar

| Defeito | Prova que deve cair |
|---|---|
| Retirar `praca` da leitura da URL | Recorte por praça. `app/colaboradores/views.py:96` |
| Retirar o leitor de `posto` | Recorte pelo Azul. `app/colaboradores/views.py:82` |
| Extrair opções de `dados` em vez de `todos` | Opções invariáveis. `app/colaboradores/views.py:119-120` |
| Excluir Praça e Posto da conta das pílulas | Oito vetores de contagem. `app/colaboradores/views.py:135` |
| Manter os dois campos nos inputs ocultos | Unicidade dos nomes e troca de endereço. `app/colaboradores/views.py:145` |
| Retirar `posto` de `camposVinculo` | Paginação e recarga com recorte alterado. `app/templates/colaboradores/vincular.html:84` |

Mutantes ainda não plantados [nao verificado].

## I. Teto por arquivo

Estimativa de **linhas que entram**, contando as substituições. (`app/docs/CORTES.md:4660`)

| Produto | Linhas |
|---|---:|
| `app/colaboradores/views.py` — leitores, opções, contexto e campos ocultos | 24 |
| `app/templates/core/_filtro_campo_praca.html` — valor indisponível opt-in | 2 |
| `app/templates/core/_filtro_posto.html` — valor indisponível opt-in | 2 |
| **Total** | **28/60** |

| Testes | Linhas | [nao verificado]
|---|---:|
| `app/colaboradores/tests/test_vincular_ui_filtros.py` — recortes, bordas, URLs, consultas e navegador | 68 |
| `app/core/tests/test_modelo_da_casa.py` — quatro campos e medidas | 6 |
| `app/colaboradores/tests/test_vincular_gaveta.py` — permanência e saída do recorte | 14 |
| `app/chamados/tests/test_central_filtro.py` — contrato de identidade | 4 |
| **Total** | **92/100** |

Estimativa de construção [nao verificado]. Cabe sem corte adicional. Se o teste crescer, a primeira economia é reaproveitar a sonda existente de navegação e seus auxiliares. (`app/colaboradores/tests/test_vincular_ui_filtros.py:160-191`)

## J. Obras em voo e rito

- **Central, peça 2** — possui precedência e compartilha os partials do filtro, o contrato dos bytes e o arquivo `views.py` pelo acerto do Situacional. (`app/docs/CORTES.md:4658`, `app/chamados/tests/test_central_filtro.py:39`, `app/colaboradores/views.py:138`)
- **Vincular, peças 1 e 3** — compartilham a tela e as provas de navegador. O registro da cópia determina que a linha sobe junto com a gaveta. (`app/docs/CORTES.md:4731-4732`, `app/docs/RELATO.md:31870`)
- **POSTO-LEVA-A-ESCALA** — compartilha `views.py` pela porta de gravação e é precedência da peça 3. A peça 2 concentra sua alteração na função de listagem. (`app/docs/CORTES.md:4432`, `:4658`, `app/colaboradores/views.py:397`)

Estado efetivo do pouso dessas obras em produção [nao verificado]. [nao verificado]

Executei `bin/mao_unica.py` com os sete caminhos estimados acima, usando `python3 -B` para respeitar a leitura exclusiva. Resultado **MAO DUPLA**, rc 0. (`bin/mao_unica.py:254`, `:343`)

O rito é RED antes, seis defeitos plantados, verificador Codex, conferência da sessão e suíte do comboio. (`app/docs/CORTES.md:4659`, `.claude/skills/cura-e-selos/SKILL.md:55`)

**LEI-AKITA:** origem=app/colaboradores/views.py:96, testemunha=app/core/filtro.py:159, RED=app/colaboradores/tests/test_vincular_ui_filtros.py:78, quem-mais-le=app/chamados/tests/test_central_filtro.py:25-57, juizes novos=0, padrao=Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

A L6 resolve a combinação dos campos, a L1 resolve os contadores e o aval resolve o universo das opções. As demais decisões são de implementação. (`app/docs/LEIS-UI.md:12`, `:68`, `app/docs/CORTES.md:4648`)

PERGUNTAS DE LEI: 0

## 31/12 15:33 · sessao d3fd4dc53ad3 · - · - · origem=Ronald (tmux)

### P3

1. Última entrada. A resposta consta do aviso x_1. A confirmação deve resolver o intervalo, conservando eventual pendência final. O resultado do fechamento pertence ao juiz vigente, conforme L-115 e L-133 (`app/docs/LEIS.md:156,158`).
2. Competência entregue. Marcar e desfazer são vedados. K10 reconhece TXT vigente e pagamento externo (`app/folha/services/competencia_paga.py:23-63`). Existe uma questão residual caso P1 pretenda invalidar a confirmação durante outro ato humano permitido em competência entregue, pois L-113 admite alterações pelas portas existentes e o corte proíbe esta obra de mexer em entregue (`app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:3754`, `app/ponto/services/fechamento.py:2048-2116`).
3. Trilha no chão. P3 elimina essa necessidade somente se P2 for segura. L-007 exige trilha do ato crítico, e L-030 preserva a entrada da batida de chão (`app/docs/LEIS.md:65,78`).

### Teto nominal

Estimativa derivada de x_3, considerando a exclusão da invalidação pelo chão. Todos os números são [nao verificado].

| Arquivo | P |
|---|---:|
| `app/ponto/registro_batida.py` | 92 |
| `app/ponto/signals.py` | 10 |
| `app/ponto/nucleo.py` | 0 |
| `app/ponto/services/intervalo_admin.py` | 150 |
| `app/ponto/services/fechamento.py` | 10 |
| `app/colaboradores/services/calendario.py` | 18 |
| `app/templates/colaboradores/partials/_calendario_grade.html` | 22 |
| `app/ponto/views.py` | 16 |
| `app/ponto/urls.py` | 2 |
| `app/chamados/services/lista_resolver_lavrada.py` | 8 |
| `app/chamados/signals.py` | 4 |
| **Total** | **332/340** |

| Testes propostos | T | [nao verificado]
|---|---:|
| Ato e relavra | 180 |
| Invalidação humana e regressões | 40 |
| Calendário | 40 |
| **Total** | **260/260** |

A reserva de 10 linhas nos signals considera que a cadeia reage a cada `save` e captura exceções. É necessário assegurar que os consumidores recebam o estado final das duas flags (`app/ponto/registro_batida.py:301-302`, `app/ponto/signals.py:19-34,97-119,167-177,245-274`). A execução efetiva dentro do teto está [nao verificado].

### Recorte adicional

- Uma dupla inequívoca por dia e utilização da Pauta DP existente para vãos superiores a 120 minutos (`app/docs/CORTES.md:3750`, `app/templates/colaboradores/partials/_calendario_grade.html:161`).
- Aviso da Resolver no próprio POST, reaproveitando a autoridade existente. Atos externos seguem o relógio de dez minutos já aprovado (`app/chamados/services/lista_resolver_lavrada.py:303-338`, `app/docs/CORTES.md:3655-3659`).
- Manter a certificação da relavra diária. Um mensal atualizado pode coexistir com uma lavra diária recusada (`app/ponto/services/fechamento.py:1470-1515,1573-1586`).

Se P2 produz uma conta silenciosamente errada, o teto nominal corresponde a um produto incompleto. Restringir a oferta a dias fechados tampouco impede uma inserção posterior. Sem uma solução dentro do teto e da proibição de alterar motor e juiz, a saída autorizada é a lista DP (`app/docs/CORTES.md:3754`, `CLAUDE.md:269-283`).

## 31/12 15:28 · sessao 45921e51cca7 · INTERVALO-PELO-ADMIN · leitura · origem=Code

RESUMO: nao cabe | estimativa 390/340 e 300/260 [nao verificado] | proximo: recorte da RESOLVER-F1 e prova da invalidação sem custo adicional no chão | onde: app/ponto/signals.py:19-49

O contrato continua correto no objetivo. Os dois obstáculos ao teto são a invalidação do par após uma batida nova e a garantia de relavratura integral dentro da transação. (`app/ponto/registro_batida.py:229-284`, `app/ponto/services/fechamento.py:1557-1586`)

A cópia declara HEAD `79116a7610`, em 31/12 às 14:45. A correspondência com o hash da obra e os números de produção permanecem [nao verificado]. (`app/docs/HANDOFF-SESSAO.md:3-7`)

## A. O que mudou desde o contrato

| Assunto | Situação na cópia de hoje |
|---|---|
| Universo do dia | `batidas_do_dia_turno` está em `app/ponto/turnos.py:3571-3599`. |
| Gaveta da Resolver | A inclusão do Espelho passou para `app/templates/chamados/partials/_resolver_pessoa.html:227-231`. |
| JavaScript dos atos | Está em `app/templates/chamados/partials/_js_resolver_gaveta.html:165-272`. |
| Escritor | `anotar` continua sem admitir `is_intervalo`. `app/ponto/registro_batida.py:304-307`. |
| Relavra síncrona | Já existe `no_atomic_do_ato=True`, aproveitado pela F1. `app/ponto/services/fechamento.py:2323-2386`. |
| Garantia da relavra | O mensal pode ser atualizado mesmo quando a lavratura diária é recusada. O comportamento tem teste próprio. `app/ponto/tests/test_dia_causa_c.py:224-250`. |
| Atualização da Resolver | A F3 foi encerrada sem subir. A F4 concilia os avisos dos atos da Resolver e permanece o relógio de dez minutos. `app/docs/CORTES.md:3655-3659`. |
| Competência entregue | A guarda genérica dos atos humanos admite intervenções com TXT em determinadas condições. Este botão precisa do veto específico aprovado. `app/ponto/services/fechamento.py:2048-2116`. |

O alcance aprovado fica restrito à competência 12/2026 em diante, com 12 pessoas e 17 dias candidatos segundo o dado fornecido [nao verificado].

## B. Quem escreve e quem lê `is_intervalo`

**Escritores e produtores atuais**

| Local | Papel |
|---|---|
| `app/ponto/models.py:31` | Campo persistido. |
| `app/ponto/services/veredito_celula.py:470` | Marca em memória os marcos internos do preenchimento de jornada. |
| `app/ponto/services/veredito_celula.py:618-619` | Materializa essas batidas administrativas com a marca. |
| `app/ponto/registro_batida.py:171-172,229-232` | Recebe a marca pelos campos adicionais da criação. |
| `app/ponto/services/simular_dia.py:27-34` | Preserva a marca ao copiar batidas para ensaio. |

A porta Trabalhou já produz batidas manuais, aprovadas pelo administrador, com `is_intervalo=True`. Há teste que exige exatamente essa combinação. Portanto, origem manual e usuário aprovador são insuficientes para identificar o futuro par confirmado. (`app/ponto/tests/test_veredito_view.py:369-372`)

**Leitores atuais**

- Reconhecimento de pausas e tratamento de marcações internas. `app/ponto/turnos.py:422,820,875-881,937-939,1197-1198,1385-1388`.
- Construção e interpretação da grade de marcos. `app/escala/utils.py:1476,1670,1816-1818,1999-2009`.
- Instrumentos de diagnóstico. `app/chamados/management/commands/medir_ramo_slot_celula.py:140`, `app/ponto/management/commands/vigiar_motor_autoridade.py:84`.

As inferências `_intra_dur`, `_intra_ata` e `_intra_declarado` também participam do pareamento em memória. (`app/ponto/turnos.py:1358-1384`)

### Proveniência do par

**É possível sem campo novo.** A estrutura de `LogAuditoria` comporta identidade, autor, instante e estados anterior e posterior. Já existe precedente de guardar em trilha as PKs de um par de batidas. (`app/core/models.py:349-378`, `app/ponto/services/par_relampago_na_lista.py:543-560`)

Proponho registrar um ato específico, indexado pelo colaborador, contendo as duas PKs, horários, tipos e motivo. Desfazer e invalidar referenciam a identidade do ato original. A existência de uma confirmação vigente resulta desse histórico. (`app/core/models.py:349-378`, `app/ponto/services/par_relampago_na_lista.py:34-69`)

A retenção permanente dessa trilha está [nao verificado]. A solução proposta acrescenta zero campos e zero migrations [nao verificado].

## C. A porta

A porta deve nascer em `registro_batida.py`, como operação sobre o par inteiro. Abrir indiscriminadamente a lista de campos de `anotar` permitiria gravar uma ponta isolada. (`app/ponto/registro_batida.py:304-307,337-377`)

O ato proposto tem esta sequência:

1. POST, direito `regularizar_batida`, administrador identificado e motivo obrigatório. Reaproveita a autorização dos atos de inversão e retratação. (`app/ponto/views.py:3531-3560`)
2. Uma transação, com ordem de travas Empresa → Colaborador → Batidas por PK crescente. (`app/ponto/services/par_relampago_na_lista.py:176-192`)
3. Releitura das duas marcas, guardas e ensaio sob as travas. (`app/ponto/services/flip_batida.py:20-36`)
4. Gravação conjunta das flags, seguida de trilha estrita com as duas PKs e antes/depois. (`app/core/observ.py:94-153`)
5. Relavra e publicação do efeito final antes do sucesso. (`app/ponto/services/fechamento.py:2364-2386`)

### Falha de auditoria

`registrar_log` captura exceções. A porta nova pode usar diretamente `core.observ.evento(..., estrito=True)`, que propaga a falha. Isso permite desfazer integralmente o ato na transação externa e preservar o comportamento atual das outras telas. (`app/core/auditoria.py:17-27`, `app/core/observ.py:94-153`)

Marcar novamente o mesmo par vigente devolve sucesso sem nova escrita ou trilha. Desfazer exige o ato vigente e retira ambas as marcas, com nova trilha e as mesmas guardas de competência. O padrão de idempotência está presente em `anotar`. (`app/ponto/registro_batida.py:337-377`)

## D. Guardas, na ordem

| Guarda | Autoridade existente |
|---|---|
| 1. Saída e retorno consecutivos, com uma marca anterior e outra posterior | `batidas_do_dia_turno`, ordenadas pelo dia da jornada. `app/ponto/turnos.py:3571-3599`. |
| 2. Dia que paga pausa | `dia_pago.linhas_do_periodo`, versão `motor`, campo `horas_intra_indenizada`. `app/ponto/services/dia_pago.py:917-939`, `app/ponto/models.py:327-342`. |
| 3. Vão alcança a pausa devida com tolerância | `MotorBase._intra_minima`, pela fábrica `get_motor_cct`, com previsto do dia, cadastro e piso. Constante `TOLERANCIA_INTRA_MIN`. `app/ponto/motor_calculo_v2.py:69,1461-1510,2166-2192`, `app/core/regua_cct.py:511-555`. |
| 4. Vão até 120 minutos | Limite específico do botão, escrito no corte. `app/docs/CORTES.md:3750`. |
| 5. Competência igual ou posterior a 12/2026 | `competencia_do_fato`. `app/ponto/services/fechamento.py:2015-2022`. O horizonte vem do aval fornecido [nao verificado]. |
| 6. Competência entregue ou paga | `competencia_ja_paga`, sob `travar_entrega`, além das guardas existentes. `app/folha/services/competencia_paga.py:23-63`, `app/folha/export.py:662`, `app/ponto/services/fechamento.py:2048-2116`. |
| 7. Dia inteiro e vizinhos preservados | `turnos_do_colab`, `grade_dia`, `dia_perfeito` e `intervalos_do_turno`. `app/ponto/turnos.py:499-544,1993-2016`, `app/ponto/services/simular_dia.py:5-25`. |

**A pausa devida merece atenção.** `intervalo_cadastrado` lê o cadastro. `_intra_minima` aplica também piso e perfil. O adaptador deve chamar a autoridade vigente, sem reproduzir essa matemática. (`app/ponto/juiz_batida.py:136-189`, `app/ponto/motor_calculo_v2.py:2166-2192`)

O teto geral de pausa do pareador é de três horas. O limite de 120 minutos pertence à oferta administrativa. (`app/ponto/turnos.py:389`, `app/docs/CORTES.md:3750`)

### O ensaio

`dia_perfeito` confere trabalho, órfãs, marcos faltantes e tipos. Sozinho, é insuficiente para provar turno fechado e preservação do dia vizinho. (`app/ponto/services/simular_dia.py:12-25`)

O ensaio proposto deve:

- Usar histórico apurável completo, antes e depois, preservando PKs. A entrada em memória já existe em `turnos_do_colab`. (`app/ponto/turnos.py:1993-2016,3126-3160`)
- Exigir que as duas pontas estejam no mesmo turno fechado e que o vão confirmado seja reconhecido por `intervalos_do_turno`. (`app/ponto/turnos.py:499-544`)
- Comparar a identidade dos turnos, vínculos, ocupantes dos marcos, intervalos e abertura dos demais dias. Há assinatura de turnos e ocupantes disponível. (`app/ponto/turnos.py:3412-3421,3540-3547`, `app/escala/utils.py:1882-1885,2230-2264`)

A composição dessas respostas ainda precisa ser escrita. (`app/ponto/services/simular_dia.py:5-34`)

## E. A conta na hora

O caminho existente é:

1. `recompute_turnos`.
2. `cartorio.julgar_celula`.
3. `recalcular_por_evento`, com `no_atomic_do_ato=True`, uma vez por competência atingida, usando o escritor `recalcular_fechamento_mes`.

(`app/ponto/nucleo.py:40-65`, `app/ponto/services/cartorio.py:2423-2545`, `app/ponto/services/fechamento.py:2323-2386`)

Esse último escritor produz o mensal e `DiaPago`. (`app/ponto/services/fechamento.py:1470-1507`)

**A insuficiência atual é relevante.** O modo síncrono propaga falhas técnicas, porém uma recusa de procedência da lavra diária pode conservar o `DiaPago` anterior. A grade mensal também pode perder campos por exceção capturada. (`app/ponto/services/fechamento.py:1366-1380,1511-1515,1573-1586`)

Para este botão, a condição de sucesso deve incluir:

- Célula rejulgada.
- Chave da competência e pessoa presente em `lavras_completas`.
- Grade mensal válida e linha `DiaPago` do dia efetivamente lavrada.

O escritor oferece `lavras_completas` para certificar sua execução. (`app/ponto/services/fechamento.py:657-689,1577-1583`)

Se alguma condição falhar, a proposta é levantar a recusa dentro da transação e desfazer flags, trilha e relavra. O mesmo vale no Desfazer. Há precedente de reversão por falha de lavratura. (`app/ponto/tests/test_dia_causa_c.py:260-274`)

Os signals atuais têm tratamento defensivo de exceções. A conclusão do ato precisa receber o estado final das duas pontas e verificar explicitamente o sucesso. (`app/ponto/signals.py:19-34,97-119,245-258`)

## F. Quem mexe depois

| Operação | Caminho atual |
|---|---|
| Inverter | `app/ponto/services/flip_batida.py:77-83` |
| Retratar | `app/ponto/registro_batida.py:399-414` |
| Restaurar | `app/ponto/registro_batida.py:415-427` |
| Ajustar | `app/chamados/services/regularizacao_ext.py:149-164` |
| Apagar | `app/ponto/registro_batida.py:431-459` |
| Nova batida | `app/ponto/registro_batida.py:229-235` |

O lugar único proposto é um invalidador na porta `registro_batida`, chamado antes dos consumidores do novo estado, pelos caminhos de salvamento e exclusão. A ordem atual de núcleo, cartório e reconciliador precisa ser preservada. (`app/ponto/signals.py:45-64,167-177,245-258`)

O invalidador localiza o ato administrativo vigente, verifica a alteração, retira ambas as marcas e registra a causa e a batida interveniente. A restauração posterior de uma retratada não ressuscita a confirmação antiga. (`app/core/models.py:349-378`, `app/ponto/registro_batida.py:415-427`)

### O obstáculo ao teto

O núcleo recebe turnos já julgados. A projeção perde parte do universo cru necessário para localizar com segurança um par anteriormente confirmado. (`app/ponto/nucleo.py:40-57`, `app/ponto/turnos.py:2074-2095`)

Uma consulta adicional indiscriminada para cada batida nova ameaça o selo de custo do chão, cujo teto é de 26 consultas. (`app/ponto/tests/test_selo_chokepoint_escrita.py:110,380-387`)

A carga de batidas já existe dentro do juiz, com coletor opcional. Reaproveitá-la pela cadeia atual demandaria abertura dessa interface, justamente em território protegido pelo corte. (`app/ponto/turnos.py:3283-3305,3389-3435`, `app/docs/CORTES.md:3754`)

A solução que satisfaça simultaneamente invalidação integral, trilha, custo do chão e preservação do juiz está [nao verificado].

## G. A tela

**É a mesma peça.** A ficha e a gaveta chegam à rota do calendário, que inclui `_calendario_grade.html`. (`app/templates/colaboradores/detalhe.html:207-215`, `app/chamados/views_resolver.py:594-608`, `app/templates/chamados/partials/_resolver_pessoa.html:227-231`, `app/templates/colaboradores/calendario_partial.html:74`)

O encaixe proposto:

- Oferta no popover do horário de saída, junto aos atos atuais da marcação.
- Confirmação mostrando saída e retorno, com motivo obrigatório.
- Desfazer no mesmo local enquanto houver confirmação vigente e competência permitida.

(`app/templates/colaboradores/partials/_calendario_grade.html:142-145`)

O produtor do calendário já carrega batidas, turnos e dados lavrados. A oferta deve chamar o mesmo serviço que o POST revalida sob trava. (`app/colaboradores/services/calendario.py:462-489,916-929,1064-1087`)

**Acima de 120 minutos**, apresentar o encaminhamento à Pauta DP do dia. O compositor existente recebe colaborador e data. Na gaveta, conservar o caminho para o ato existente na ficha, pois há teste que exige ausência do botão DP dentro da gaveta comum. (`app/templates/colaboradores/partials/_calendario_grade.html:161`, `app/templates/core/_copiloto.html:640-658`, `app/colaboradores/tests/test_calendario_na_gaveta.py:64-74`)

### Atualização da Resolver

O JavaScript atual já intercepta o POST, trava a interação, transmite `X-Resolver`, apresenta o resultado e relê a gaveta. (`app/templates/chamados/partials/_js_resolver_gaveta.html:165-272`)

A nova ação precisa emitir um aviso pelo mecanismo F4. O filtro atual ignora alterações exclusivas de `is_intervalo`. A releitura reconcilia a pessoa afetada e atualiza os contadores. (`app/chamados/signals.py:454-457`, `app/chamados/services/lista_resolver_lavrada.py:301-338`, `app/chamados/services/resolver_lavrado.py:30-45,122-150`, `app/templates/chamados/partials/_js_resolver.html:551-577`)

A invalidação ocorrida fora da Resolver deve emitir o aviso específico do par atingido, se for exigido retorno imediato à lista. A atualização ordinária de atos externos ainda tem o relógio de dez minutos. (`app/docs/CORTES.md:3655-3659`)

### LEIS-UI

- L2 e L4 — mesma autoridade para oferta e execução, botão apenas quando pode agir. (`app/docs/LEIS-UI.md:23-29,39-54`)
- L5 — bloqueio dos controles e feedback de ação lenta. (`app/docs/LEIS-UI.md:56-66`)
- L7 e L8 — ajuda vem do juiz, confirmação pelo componente da casa. (`app/docs/LEIS-UI.md:77-93`)
- L12 e L13 — preservar a apresentação existente. (`app/docs/LEIS-UI.md:203-227`)

## H. Os casos difíceis

**Col468, quatro dias terminados em entrada.** A L-115 autoriza o fechamento posicional após pausa fechada. O pareador exige condições adicionais de DNA, posição, proximidade das bordas, ausência de papel contrário na ata e envelope do turno. (`app/docs/LEIS.md:158`, `app/ponto/turnos.py:942-1104`)

Se o juiz fechar o turno com a confirmação da pausa, o ensaio pode aceitar. Se permanecer aberto, a guarda de dia inteiro exige recusa. O resultado individual dos quatro dias é [nao verificado].

**Col922, 01/11.** Já está fora do horizonte aprovado [nao verificado]. Hipoteticamente, 480 minutos previstos mais quatro horas de envelope ordinário seriam insuficientes para uma extensão de 24h10. Existe exceção de deslocamento das duas pontas que pode ampliar o envelope. (`app/ponto/turnos.py:73-89,1492-1515`)

Sem os horários completos, o DNA e os postos, o resultado do ensaio e a hipótese de dois serviços são [nao verificado].

## I. As oito provas

Escrever a expectativa pela regra antes do código, conforme L-110. Os resultados abaixo são especificações de RED, ainda [nao verificado]. (`app/docs/LEIS.md:138`, `.claude/skills/cura-e-selos/SKILL.md:16-19`)

| Caso | Resposta pela regra | Defeito a plantar |
|---|---|---|
| 1. Col990 e variante noturna | Par interno confirmado, turno fechado, pausa integral gozada, indenização zero e vizinhos preservados. `LEIS.md:80,119` | Exigir turno único antes da confirmação. |
| 2. Marcar e desfazer | As duas flags e a conta retornam ao estado inicial, sem fatos intervenientes. `registro_batida.py:337-377` | Desfazer uma ponta. |
| 3. Vão de 109 min | Admite devida de 60. Recusa devida de 120. Acrescentar 110/120, que admite pela tolerância. `LEIS.md:80` | Exigir a pausa integral, ignorando os dez minutos. |
| 4. Limite | 120 admite. 121 encaminha ao DP. `CORTES.md:3750` | Admitir 121. |
| 5. Entregue ou paga | Recusa marcar e desfazer, gravado intacto. `competencia_paga.py:23-63` | Omitir K10. |
| 6. Alteração posterior | Retira ambas as flags administrativas, registra a causa, conserva marcas de outras origens e recebe a batida de chão. `LEIS.md:65,78` | Conservar a ponta órfã. |
| 7. Última entrada | Aceita somente quando o julgamento existente satisfaz o fechamento exigido. `LEIS.md:158` | Forçar o fechamento. |
| 8. Espelho, conta e lista | Duas cascas, mesma porta, célula, DiaPago e mensal coerentes, saída da pendência resolvida. `fechamento.py:1470-1507`, `resolver_lavrado.py:122-150` | Omitir o aviso da Resolver. |

Adicionar aos casos 2 e 8 falha da trilha, falha da célula, recusa de lavratura diária, repetição do POST e concorrência com entrega. São condições da atomicidade definida pela porta. (`app/core/observ.py:94-153`, `app/ponto/tests/test_resolver_f1a.py:1008-1047,1249`)

### Testes existentes ameaçados por implementações incorretas [nao verificado]

| Teste | O que protege | [nao verificado]
|---|---|
| `app/ponto/tests/test_chokepoint_batida_gate.py:42-46` | Escrita exclusiva pela porta. |
| `app/ponto/tests/test_veredito_view.py:369-377` | Marca legítima produzida pelo ato Trabalhou. |
| `app/ponto/tests/test_selo_chokepoint_escrita.py:380-387` | Custo da batida de chão. |
| `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:83-103` | Ordem dos consumidores da batida. |
| `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:84-113` | Falha do recálculo ordinário sem barrar o chão. |
| `app/ponto/tests/test_dia_causa_c.py:224-274` | Semântica vigente de recusa e falha da lavratura. |
| `app/ponto/tests/test_o80_selo_l092.py:98-117` | Recálculo genérico em competência exportada. |
| `app/chamados/tests/test_avisos_resolver.py:212-265` | Avisos distintos e ausência de aviso desnecessário no chão. |
| `app/colaboradores/tests/test_calendario_na_gaveta.py:45-76` | Contrato das duas apresentações do Espelho. |

Nenhum desses testes foi executado nesta leitura. Quedas efetivas [nao verificado]. [nao verificado]

### Prova de dinheiro igual sem clique

Comparar as duas árvores, anterior e candidata, na mesma fotografia de dados e no mesmo marco temporal, sem confirmação administrativa em nenhuma delas. Chamar o escritor real e comparar todos os colaboradores, por competência, dia e rubrica, incluindo cobertura e linhas ausentes. (`app/ponto/services/diff_frota.py:7-24,45-98`)

O instrumento `diff_frota.medir` limita-se às pessoas com mensal encontrado. A conferência de frota precisa comprovar também a cobertura desse universo. (`app/ponto/services/diff_frota.py:60-85`)

Um DIFF com mutação vazia executado apenas na árvore candidata seria insuficiente para demonstrar igualdade entre árvores. A prova de frota exige o mesmo marco e a comparação com as linhas gravadas. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20-35`)

Resultado exigido, zero diferenças atribuíveis ao botão sem clique. Prova efetiva [nao verificado].

## J. Teto por arquivo

Estimativa de construção, incluindo as condições encontradas nesta leitura. Todos os números são [nao verificado].

| Arquivo | P |
|---|---:|
| `app/ponto/registro_batida.py` | 92 |
| `app/ponto/signals.py` | 50 |
| `app/ponto/nucleo.py` | 18 |
| `app/ponto/services/intervalo_admin.py` — proposto | 150 |
| `app/ponto/services/fechamento.py` | 10 |
| `app/colaboradores/services/calendario.py` | 18 |
| `app/templates/colaboradores/partials/_calendario_grade.html` | 22 |
| `app/ponto/views.py` | 16 |
| `app/ponto/urls.py` | 2 |
| `app/chamados/services/lista_resolver_lavrada.py` | 8 |
| `app/chamados/signals.py` | 4 |
| **Total** | **390/340** |

| Arquivo de teste proposto | T | [nao verificado]
|---|---:|
| `app/ponto/tests/test_intervalo_

[truncado em 20000 de 23438 caracteres]

## 31/12 15:26 · sessao 65ab28f9a4a5 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: executar mutante e suíte | onde: app/chamados/tests/test_smoke_central_limpa.py:124

1. **Escopo correto.** O patch fornecido altera somente duas linhas do teste, nas linhas 124 e 297. Comparação independente por Git [nao verificado]. [nao verificado]
2. **Espera válida.** O HTMX adiciona `htmx-settling` antes de `afterSwap` e remove a classe no assentamento, cujo prazo padrão é 20 ms. `app/static/js/htmx-1.9.10.min.js:1`
3. **Prazo finito.** `esperar` consulta a cada 10 ms, aguarda mais 30 ms quando satisfeita e lança erro ao vencer o prazo. `app/core/tests/test_smoke_resolver_portas.py:52`
4. **Prova preservada.** A espera antecede a medição e o clique. Continuam exigidos marca azul, foco, diferença máxima de 2 px ao abrir e fechar e ausência de novo pedido da lista. `app/chamados/tests/test_smoke_central_limpa.py:53,59,124,207`
5. **Nenhuma afirmativa apagada.** Saíram duas esperas por quadro de animação. Permanecem a retenção da pessoa, o total 26 e a verificação da troca de página. `app/chamados/tests/test_smoke_central_limpa.py:297-299`

Saltos transitórios entre medições e resultado efetivo do navegador [nao verificado].

Fila anterior mantida conforme o anexo x_5. Nenhum novo bloqueio identificado.

## 31/12 15:25 · sessao 58e7065f463f · - · - · origem=Ronald (tmux)

**B, C e F.** A proveniência do par pode ser guardada na trilha existente, sem campo novo. `LogAuditoria` comporta as duas PKs, identificador do colaborador, estado anterior/posterior, motivo, autor e instante. Há precedente de trilha de par em `app/ponto/services/par_relampago_na_lista.py:543-560` e estrutura em `app/core/models.py:349-378`. A retenção permanente dessa trilha está [nao verificado].

A única criação explicitamente marcada encontrada ocorre na resolução que materializa marcos internos, em `app/ponto/services/veredito_celula.py:470,618-619`. A porta de criação recebe a flag por `**campos`, mas o dedup devolve a batida existente sem alterá-la (`app/ponto/registro_batida.py:171-172,193-204,229-232`). O teste exige a preservação dessa origem em `app/ponto/tests/test_veredito_view.py:371-372`.

Para o ato novo, usar a porta canônica `registro_batida.py`, com trava Empresa → Colaborador → duas Batidas em ordem de PK, conforme `app/ponto/services/par_relampago_na_lista.py:176-192`. Uma trilha de par com `core.observ.evento(..., estrito=True)` propaga falha e desfaz a transação, preservando a semântica do registrador das demais telas (`app/core/observ.py:94-153`, `app/core/auditoria.py:17-27`). A nova ação precisa distinguir marca vigente, desfazer e invalidação. A eventual repetição consulta esse estado sob trava.

A invalidação deve convergir no mesmo helper da porta, acionado antes do núcleo e dos consumidores pelo `post_save` e `post_delete`. A inversão, retratação, restauração, ajuste e exclusão passam pelas portas em `app/ponto/services/flip_batida.py:80-83`, `app/ponto/registro_batida.py:399-459` e `app/chamados/services/regularizacao_ext.py:138-164`. A ordem existente está selada em `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:83-103`.

Há dois obstáculos à garantia inteira dentro do teto:

- A batida de chão precisa entrar embora a trilha da invalidação falhe. A criação ocorre antes do recálculo defensivo (`app/ponto/registro_batida.py:229-235,251-284`), respeitando L-030 (`app/docs/LEIS.md:78`), enquanto L-007 exige trilha do ato crítico (`app/docs/LEIS.md:65`). O comportamento de recuperação e a invalidação posterior à entrega merecem decisão.
- O núcleo recebeu os turnos julgados, e a carga crua se perdeu na projeção (`app/ponto/nucleo.py:40-57`, `app/ponto/turnos.py:2074-2095`). Uma consulta adicional indiscriminada para encontrar um par confirmado aumenta o custo do chão, cujo selo tem teto 26 e folga declarada zero (`app/ponto/tests/test_selo_chokepoint_escrita.py:110,380-387`). Uma solução que abra o carregador do juiz conflita com o corte em `app/docs/CORTES.md:3754`.

Estimativa B/C/F de 160 linhas de produto [nao verificado], sem garantia de solução para esses dois obstáculos.

## 31/12 15:24 · sessao 6e57140d2af2 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: seguir a fila sem esperar 05/01 | onde: app/docs/CORTES.md:4719

- Retirar a espera por cota respeita a regra viva. .claude/skills/paradas-e-avais/SKILL.md:14.
- O corte Ronald pode decidir a ordem nos limites do aval. CLAUDE.md:214.
- A ordem da Central, do Vincular, da Pirâmide e do catálogo permanece correta. app/docs/CORTES.md:4603,4658,4691,4719.
- O passo 2 da Pirâmide conserva sua própria espera. app/docs/CORTES.md:4691.
- Rito, Teto, Proibido e Pronto permanecem obrigatórios. app/docs/CORTES.md:4720-4723.
- A execução descrita respeita o alcance da emenda fornecida. app/docs/CORTES.md:4703,4719.

Observações:

1. A cópia ainda contém a data antiga em BACKLOG.md:3134, LEIS.md:893, PROMPTS.md:4737 e CORTES.md:649,4703. Atualização posterior [nao verificado]. Preservar o literal antigo.
2. Anexos locais e hash da cópia não puderam ser confirmados. Usei o texto fornecido [nao verificado].
3. Disponibilidade efetiva da vaga, conclusão dos predecessores e impacto em produção [nao verificado].

## 31/12 15:24 · sessao f25d3f93fd1a · - · - · origem=Ronald (tmux)

**G — a tela e os avisos**

- O Espelho da ficha e o da Resolver carregam a mesma rota e o mesmo partial. O contrato precisa atualizar a referência da gaveta para `app/templates/chamados/partials/_resolver_pessoa.html:227-231`, que recebe a URL de `app/chamados/views_resolver.py:594-608`. A ficha chama a mesma rota em `app/templates/colaboradores/detalhe.html:207-215`. Ambas chegam a `app/templates/colaboradores/calendario_partial.html:74`.
- A oferta pode consumir o lote cru e os turnos já carregados pelo calendário, usando o mesmo serviço de elegibilidade no GET e POST. O botão fica no popover das marcações, com CSRF, motivo obrigatório e confirmação dos dois horários. `app/colaboradores/services/calendario.py:462-489,1019-1025,1064-1087`; `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- O JS atual já intercepta formulários POST do Espelho, envia `X-Resolver`, trava os controles, mostra feedback e relê a gaveta. Não precisa outro JS. `app/templates/chamados/partials/_js_resolver_gaveta.html:107-113,165-197,217-255,269-272`. A lista e os contadores são atualizados em `_js_resolver.html:551-577`.
- Incluir a nova rota na classificação de atos e emitir aviso pelo mecanismo F4, observando que alterações exclusivas de `is_intervalo` ainda são ignoradas. `app/chamados/services/lista_resolver_lavrada.py:301-325,328-338`; `app/chamados/signals.py:454-457`. A página consulta os avisos e recompõe o universo afetado em `app/chamados/services/resolver_lavrado.py:30-45,122-150`. A gaveta relê diretamente o universo vivo em `app/chamados/views_resolver.py:531-560`.
- DP já abre compositor ancorado em pessoa e dia. O caminho existente está na ficha, condicionado por `resolver_dia_oferecido` e `not na_gaveta`. `app/templates/colaboradores/partials/_calendario_grade.html:161`; `app/templates/core/_copiloto.html:640-658`. O teste atual exige que a gaveta comum não contenha `hxPautasAbrir`. `app/colaboradores/tests/test_calendario_na_gaveta.py:64-74`.
- LEIS-UI exige mesma função para oferta e ato, ausência de botão quando o ato não cabe, ajuda derivada do juiz, bloqueio e feedback durante ação lenta, confirmação da casa e preservação da aparência. `app/docs/LEIS-UI.md:23-29,39-66,77-93,203-227`.
- Estimativa da interface e atualização: 49–77 linhas P e 35–50 T [nao verificado].

**K — obras concorrentes e rito**

- HEAD declarado da cópia é `79116a7610`, c67. O280 fatias 3 e 4 no ar, 5 aprovada, 6 reprovada e aguarda Ronald, 7 depende da 6. A troca do motor ainda não ocorreu. `app/docs/HANDOFF-SESSAO.md:6,23`; `app/docs/BACKLOG.md:1785`; `app/docs/RELATO.md:31905`.
- SDF-CADASTRO construída sobre as fatias 5–7, com voltas esgotadas e erro para intermitente. Aguarda nova volta. A folha atual não lê a marca. `app/docs/RELATO.md:6,31867,31880,31912`; `app/docs/BACKLOG.md:2980`.
- Central peça 1 e Vincular gaveta compõem c68, ainda em prova. O registro confirma ausência de arquivos comuns entre essas duas peças, não entre elas e a obra proposta. Central tem verificação verde com prova pendente. Vincular já tem passo 1 e acerto do aplicativo no ar. `app/docs/RELATO.md:31836,31850,31908,31913`; `app/docs/BACKLOG.md:3034,3122`. Inventário exato dos arquivos dos candidatos c68 [nao verificado].
- RESOLVER-F1 consta como EM VOO, com código já no ar aguardando smoke segundo os registros. A nova fatia deve usar seus juízes e portas. Dependência de juiz/célula/entrada de juiz em obra exige virar fatia da dona. `app/docs/BACKLOG.md:2599`; `app/docs/RELATO.md:1924,1953`; `CLAUDE.md:270-281`.
- Raia paralela exige ausência de arquivo comum. Comboio certifica uma árvore, separa conflito e não espera mais de 30 min. `.claude/skills/raias-e-pouso/SKILL.md:36-55`.
- Mão única por tocar ponto e fechamento. RED, censo, mutantes, verificação, suíte inteira verde e opus final nessa ordem. Prova de frota sem clique, POUSO-REGRAVA se conta mudar. `CLAUDE.md:163-177`; `.claude/skills/cura-e-selos/SKILL.md:13-19,31-57`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-35`.

## 31/12 15:24 · sessao b03aba572899 · - · - · origem=Ronald (tmux)

**D — guardas em ordem**

1. Obter as marcas vivas ordenadas pelo dia da jornada com `batidas_do_dia_turno`, selecionar saída e retorno consecutivos, ambos internos. `app/ponto/turnos.py:3571-3599`.
2. Ler a indenização efetivamente lavrada em `linhas_do_periodo`, versão `motor`, campo `horas_intra_indenizada`. `app/ponto/services/dia_pago.py:917-939`, `app/ponto/models.py:433`.
3. Consultar `_intra_minima` pela mesma fábrica `get_motor_cct` e pelo previsto do dia. A regra inclui cadastro, piso, eventual perfil e duração bruta quando falta previsto. Aplicar a constante existente `TOLERANCIA_INTRA_MIN`. Não duplicar o mínimo no serviço. `app/ponto/motor_calculo_v2.py:69,948-978,1461-1510,2166-2192`, `app/core/regua_cct.py:511-555`, `app/ponto/services/fechamento.py:977-1005`.
4. Aplicar o teto de 120 minutos do aval fornecido [nao verificado]. O teto geral do pareador é de três horas. `app/ponto/turnos.py:389`.
5. Resolver a competência com `competencia_do_fato`, inclusive na virada. `app/ponto/services/fechamento.py:2015-2022`.
6. Consultar K10 sob trava de Empresa, além das guardas de ato humano. K10 reconhece TXT vigente e pagamento externo. A guarda genérica permite certas intervenções após TXT. `app/folha/services/competencia_paga.py:23-63,94-115`, `app/ponto/services/fechamento.py:2048-2116`.
7. Ensaiar com histórico apurável completo e cópias novas mantendo PKs. Comparar antes/depois dos turnos fora do alvo, incluindo identidade, dias, bordas, abertura e intervalos reconhecidos. `turnos_do_colab` aceita `batidas_exibicao` em memória, e `grade_dia` fornece o juízo dos marcos. `dia_perfeito` isoladamente não testa turno aberto nem garante que o par confirmado seja o intervalo reconhecido. `app/ponto/turnos.py:1993-2016,3283-3374,3412-3421,499-544`, `app/ponto/services/simular_dia.py:5-25`, `app/escala/utils.py:2230-2264`.

**E — relavra**

`recalcular_por_evento(no_atomic_do_ato=True)` usa uma data por competência, com propagação de falha técnica. Porém, a recusa `sem_dia_da_jornada` preserva o DiaPago anterior e pode atualizar o mensal. Isso é comportamento deliberadamente testado. `app/ponto/services/fechamento.py:2323-2386,1511-1515,1573-1586`, `app/ponto/tests/test_dia_causa_c.py:224-250`.

Para este ato, exigir chave em `lavras_completas`, mensal com grade válida, linha DiaPago e célula atualizadas antes do commit. A própria montagem da grade pode falhar e gerar campos `None` sem propagar exceção. `app/ponto/services/fechamento.py:1366-1380,1577-1583`.

O núcleo, cartório e reconciliador dos signals são defensivos. Reusar suas portas diretamente no estado final do par sob as travas, em uma transação administrativa, com recusa propagada. `app/ponto/signals.py:19-33,97-119,245-258`, `app/ponto/nucleo.py:40-65`, `app/ponto/services/cartorio.py:2423-2545`.

`lavrar_efeito_mensal_no_ato` não fornece certificação suficiente, pois retorna `None` mesmo em competência trancada e não exige `lavras_completas`. Seu consumidor é a cerca E4B. `app/ponto/services/fechamento.py:2441-2459`, `app/chamados/services/foto_e4b.py:75-90`.

**H — casos**

- Col468. A L-115 pode fechar a última entrada por posição quando existe uma pausa fechada, uma única marca candidata sem saída nem papel contrário da ata, DNA com ambas as bordas, proximidade adequada e envelope respeitado. Se continuar aberto, o ensaio exigido pelo contrato recusa. Os quatro resultados concretos são [nao verificado]. `app/docs/LEIS.md:158`, `app/ponto/turnos.py:942-1104`.
- Col922. Competência 11 já é inelegível pelo aval fornecido [nao verificado]. Para o ensaio hipotético, o teto ordinário é jornada prevista mais quatro horas. A exceção L-084 pode aplicar envelope de 26 horas quando ambas as pontas divergem do cadastro. A extensão de 24h10 não permite provar isoladamente o resultado ou os dois serviços. `app/ponto/turnos.py:73-89,1492-1515`.

**Estimativa D/E.** 145–175 linhas de produto, sujeita à construção [nao verificado]. Os 140 do contrato ficam apertados devido à validação do ensaio, relavra completa e preservação dos comportamentos anteriores.

**Perguntas de lei.** Confirmar a prioridade entre recusar dia aberto e aceitar a pausa do col468, e entre invalidar automaticamente o par após fato de chão e proteger a competência paga. A L-115 disciplina o fechamento posicional e a L-030/L-113 disciplinam entrada do fato novo, sem responder integralmente a essas duas combinações. `app/docs/LEIS.md:78,158,160`.

_2606 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
