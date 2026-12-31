# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 10:24** · publicado em **31/12/2026 10:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 10:24 · sessao 96a462b1a621 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 2 | fila 1 | proximo: pedir aval para terceira volta | onde: app/chamados/services/fio.py:468

**1. Mesma classe?**

- **B1 — SIM.** Primeiro laudo: “Relógio congelado muda a explicação”. Segundo: “enquanto os demais conservam 17:59:59. A paridade fica quebrada”. Ambos tratam da divergência temporal introduzida pela carga. `x_1_leitura_1.md:5`, `x_2_leitura_2.md:6` (anexos).
- **B2 — NÃO.** Primeiro laudo: “Uma exceção nessa consulta interrompe o montador inteiro”. Segundo: “O contador parcial é dado incorreto introduzido pela volta”. São consequências distintas. `x_1_leitura_1.md:6`, `x_2_leitura_2.md:13` (anexos).

**2. Relógio**

- Antes, sim, cada pergunta que alcançava o juiz temporal lia o relógio naquele momento. A mistura de instantes já existia. `x_3_fatia_2.patch` (linhas removidas do explicador), `app/escala/servico_jornada.py:385-390`.
- Agora há menos instantes independentes, mas a distância temporal pode ser maior. O lote captura o relógio antes de carregar e julgar as perguntas. Os avulsos continuam lendo depois. `fio.py:448-479,661`, `explicador.py:209`.
- Se todas as explicações antigas fossem executadas depois das 18h, todas acusariam a saída faltante. Na versão nova, parte pode aparecer resolvida e parte acusada. É uma diferença efetiva de estado, texto e contagem, embora a variação temporal já existisse. `juizes.py:815-824`, `explicador.py:217-237`, `app/escala/servico_jornada.py:462-469`.
- Existe produtor de carimbo posterior à captura inicial. A validação grava `timezone.now()` e a carga das perguntas ocorre depois da captura. Ocorrência concreta em produção [nao verificado]. `validacao.py:169-182`, `fio.py:448-451,661`.

**3. Contador de órfãos**

- **Antes, sim**, uma exceção na contagem derrubava o modal, pois a soma chamava novamente o juiz fora da proteção. `x_3_fatia_2.patch` (linhas removidas de `views.py:1048` e `fio.py:899`).
- Existe caminho real para falha no segundo cartão. A cadeia é `chamado_orfao_e_regularizavel` → `motivo_fora_da_fabrica` → `cobra_marcos_da_ata` ou `dia_do_fato` → `_orfao_resolvido_cross_meianoite`. `disputa_emissao.py:788-905`.
- A leitura da célula verifica o veredito. A leitura dos marcos pode lançar exceção por estrutura JSON inesperada. Datas inválidas têm tratamento parcial. A existência desse JSON em produção está [nao verificado]. `fabrica_da_celula.py:87-89`, `ponto/marcos.py:48-54`, `ponto/services/lastro.py:64-84`, `juizes.py:92-168`.
- Dois órfãos de datas distintas podem executar consultas independentes de batidas, células e escalas. Uma consulta pode completar e a seguinte falhar. Existe inclusive emissor produtivo desses chamados. `disputa_emissao.py:805-818`, `ponto/turnos.py:1993-2011,3300-3368`, `ponto/management/commands/processar_alertas_turno.py:336-351`.
- O contador parcial altera o rótulo **e a confirmação da operação**. A porta recalcula os órfãos e pode encaminhar três quando o gestor confirmou um. Gravação incorreta de batida ou dinheiro [nao verificado]. `modal_fio.html:654-667`, `acoes_disputa.py:251-269`.

**4. Aplicação literal do PRINCÍPIO**

- **B1 bloqueia.** Há divergência de apresentação criada pela antecipação do relógio. A ausência de produtor pelas portas pertinentes não foi demonstrada. `CLAUDE.md:166-171`.
- **B2 bloqueia.** O contador parcial é regressão demonstrável pelo código, com consultas reais capazes de falhar individualmente. Aplica-se também “Duvida bloqueia”. `CLAUDE.md:166-171`, `fio.py:803-836`.

**5. Menor cura proposta**

- B1, `fio.py:480`. **+2/−0:** se alguma pergunta do universo explicativo não possuir carga, executar `cargas.clear()`. A conversa mista recupera a leitura avulsa anterior, preservando o lote quando completo.
- B2, `fio.py:808-809`. **+3/−2:** calcular primeiro a lista completa de resultados de `_orf` e somente depois atribuí-los aos cartões. Uma exceção deixa todos com o falso inicial.
- Total conservador de **207/250 linhas de produto e 300/300 de teste**. Execução e desempenho após essas curas [nao verificado]. [nao verificado]
- **Volta ao Ronald, sim.** O aval limita a duas voltas e determina retorno quando o teto for ultrapassado. Ambas já foram consumidas. `x_4_aval.txt:28` (anexo).

**6. Fila 1**

- Continua fila. A falha persistente pode multiplicar consultas e prolongar a montagem, sem alterar a classificação dos dois achados. `fio.py:734-747`.
- As 40 conversas com HTML idêntico demonstram a paridade da amostra fornecida. A passagem pelas 18h com carga mista e a falha no segundo órfão estão [nao verificado]. `x_5_medida.txt:5` (anexo).

## 31/12 10:19 · sessao 543f16df4b8b · O280 · leitura · origem=Code

RESUMO: achado | bloqueia 4 | fila 5 | proximo: decidir precedência da pausa e curar três guardas | onde: app/ponto/calculador/noturno.py:58

**1. Pausa sem horário — pergunta de lei.**

- O corte de 19/12 estabelece duas prioridades: base e trecho diurno. Não estabelece qual vence quando são disjuntos. `app/docs/CORTES.md:1069`
- A resposta 1a de 31/12 ordena cronologicamente os dois trechos diurnos num caso com HE. A N-7 do contrato generaliza essa resposta para todo o diurno, mas a precedência sobre a base permanece sem decisão expressa. `x_4_cortes_e_producao.txt:3` (anexo).
- **A — base primeiro:** descontar 22–23. Trabalho 480, base 360, noturno 360, legal 411,43.
- **B — diurno primeiro:** descontar 21–22. Trabalho 480, base 420, noturno 420, legal 480. Diferença de 68,57 minutos legais. Ambas as contas seguem `app/ponto/calculador/noturno.py:42-61,145`.
- Recomendo **A**, que preserva a precedência já implementada pela fatia 3 e seus consumidores. `app/ponto/calculador/pausa_janela.py:138-146`
- **V2:** há uma surpresa. A obra que implementaria o corte de 19/12 encerrou sem pouso. `_pausa_pre_assinalada` somente materializa pausas com janela cadastrada. Por duração, retorna vazio. `app/docs/CORTES.md:1174`, `app/ponto/motor_calculo_v2.py:2194-2257`
- Assim, `calcular_noturnas` calcula 420 − 0 = **420 noturnos**, enquanto o trabalhado permanece **540**. O resultado noturno coincide numericamente com B, por ausência do desconto. `app/ponto/motor_calculo_v2.py:1114-1118,3703-3740`

**2. Com autorização e prorrogação.**

| Condição | Pausa | Trabalho | Noturno |
|---|---|---:|---:|
| HE autorizada, sem prorrogação | 21–22 | 480 | 420 |
| HE autorizada, com prorrogação | 21–22 | 480 | 480 |

A base passa a abranger tudo. As duas prioridades deixam de disputar o desconto. O código já acerta esses casos. `app/ponto/calculador/pausa_janela.py:74,109-122`, `app/ponto/calculador/noturno.py:27-61`

Para uma cota autorizada de 60, a HE noturna é respectivamente 0 e 60. Se o previsto líquido for 360, a cota será 120, com 60 e 120 noturnos. `app/ponto/calculador/noturno.py:72-106`

Sem autorização, conceder prorrogação mantém a pergunta anterior aberta, agora entre 420 e 480 noturnos. `app/ponto/calculador/noturno.py:36,58-61`

**3. Hora de 60 minutos — bloqueia; cadastro da PR000573 é fila.**

- PR000251, 6x1, 360 noturnos: publicar **411,428571 minutos legais**. L-036 e o teste são explícitos. `app/docs/LEIS.md:86`, `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:140-147`
- A guarda indevida confunde a régua de excedente com a duração da hora noturna. O cadastro já limita o afastamento da redução ao 12x36. `app/core/regua_cct.py:445,501-503`, `app/ponto/calculador/noturno.py:147-149`
- PR000573 exige representação cadastral própria e validação antes da ativação, pela MENOS-E-MAIS. `app/core/models.py:50-51`, `CLAUDE.md:179-183`
- O dado fornecido indica PR000573 inativa e 18 vínculos ativos convencionais noturnos fora do 12x36. Quantos dias afetados [nao verificado].

**4. Zero de HE — bloqueia.**

- Consulta feita e vazia, excedente zero e nenhuma ponta pendente: **zero nas quatro grandezas de HE**. `app/docs/LEIS.md:117`
- Consulta falhou: dúvida de HE. A ausência da consulta é expressamente distinta da consulta vazia. `app/ponto/calculador/dia_e_pares.py:91-96`
- Minutos fora da janela aguardando decisão: dúvida de HE. Trabalho e noturno determinados continuam publicáveis. `app/docs/LEIS.md:117`, `app/ponto/calculador/noturno.py:118,156-161`
- A guarda atual recusa `None` mesmo quando significa consulta vazia e excedente zero. `app/ponto/calculador/noturno.py:77-84`

**5. Quarto bloqueio — L-084 cala trabalho factual.**

Escala 22–06, marcas fechadas 10–14/15–18, pausa batida. Trabalho 420, noturno zero. A L-084 manda contar as horas trabalhadas normalmente. A causa hoje suprime as sete grandezas simultaneamente. `app/docs/LEIS.md:118`, `app/ponto/calculador/pausa_janela.py:68-74`, `app/ponto/calculador/noturno.py:118,136-138`

A cura deve preservar a dúvida de HE e a eventual dúvida sobre pausa não confirmada. `app/ponto/calculador/noturno.py:134-138,152-161`

**6. Cura mínima e teto — contagem proposta, diff e RED [nao verificado].**

| Ponto | Produto entra/sai | Teste entra/sai | [nao verificado]
|---|---:|---:|
| 1, se A | 0/0 | 1/0 |
| 2, retirar guarda e corrigir B13 | 0/3 | 2/5 |
| 3, aceitar silêncio com zero e sem pendência | 3/2 | 4/2 |
| 4, restringir L-084 por grandeza | 4/2 | 1/0 |

Locais respectivos: `app/ponto/calculador/noturno.py:58,147-149,68-84,118-135`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:96-128`. Produto estimado **170/170**. Teste estimado **181/180**, exigindo recuperar uma linha. Se B, será necessário alinhar também a distribuição da pausa na fatia 3. Custo adicional [nao verificado].

Fila: quatro itens da primeira leitura preservados, mais cadastro da PR000573. `app/ponto/calculador/noturno.py:42-50,89-106`, `app/ponto/tests/test_s5b_porta_unica.py:37-44`, `app/ponto/management/commands/diff_calculador.py:96`, `CLAUDE.md:179-183`

PERGUNTAS DE LEI: 1

## 31/12 10:12 · sessao 37c41c6b2b55 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: fechar o relógio dos avulsos e evitar contador parcial de órfãos | onde: app/chamados/services/fio.py:468

**1. B1 — Relógio único**

- A prova compara a explicação completa e o item individual dos dez cartões nos dois instantes, atravessando as 18h durante a montagem. Execução [nao verificado]. `test_conversa_em_lote.py:188-205`.
- **Bloqueio 1:** acrescente ao cenário um cartão com carimbo posterior ao instante inicial. Ele fica fora do lote e será explicado depois das 18h, enquanto os demais conservam 17:59:59. A paridade fica quebrada. Contraexemplo pelo código, execução [nao verificado]. `fio.py:468-479`, `explicador.py:209`, `juizes.py:815-824`.
- Também continuam avulsas a testemunha de aplicação, a consulta de materialização sem veredito lavrado e a data dos órfãos. `fio.py:710,750`, `raiox.py:220-226`, `disputa_emissao.py:849`.

**2. B2 — Isolamento das falhas**

- Batidas: desaparece a explicação afetada. Mensagens, formulários e desenlace sobrevivem. A main protegia cada explicação individualmente. A proteção voltou, mas agora a consulta compartilhada pode afetar todas as disputas. `fio.py:730-747`, `test_conversa_em_lote.py:262-269`, `x_1_fatia_2.patch` (anexo).
- Órfãos: desaparece o desenlace de todos os cartões. A explicação permanece. A main ainda consultava os órfãos fora da proteção, podendo derrubar o GET. `fio.py:803-836`, `views.py:1048`, `x_1_fatia_2.patch` (anexo).
- **Bloqueio 2:** se o primeiro dos três órfãos retorna verdadeiro e o segundo lança exceção, a conversa anuncia apenas um. O botão pode encaminhar os três quando a leitura voltar. O contador parcial é dado incorreto introduzido pela volta. `fio.py:803-809,833-836,899`, `views.py:1048`, `modal_fio.html:654-667`, `acoes_disputa.py:251-264`.
- Ambos os erros são registrados em nível ERROR. O explicador registra a exceção, e o desenlace registra a operação e o traceback. `fio.py:746,834`, `app/core/observ.py:73-84`.
- **Fila 1 nova:** falha persistente na carga compartilhada pode repetir a consulta inteira N vezes, sendo N o número de cartões com disputa, inclusive cartões da mesma disputa. Tempo em segundos [nao verificado]. `fio.py:734-747`, `explicador.py:161-181`.

**3. Atributo dos órfãos**

- Sem explicação, o desenlace continua consultando `_orf(ch)` diretamente. Os únicos leitores do atributo novo para contagem são os dois contextos administrativos com explicação. `fio.py:828-829,869,899`, `views.py:1045-1048`.
- Aplicativo usa a fotografia da janela. Gestão de Campo retorna por `so_lista`. A página comum usa o montador sem explicação. Nenhum desses caminhos passou a consumir o falso inicial. `app/api/views.py:1018`, `janela_colab.py:98`, `app/core/views_gestao_campo.py:175`, `views.py:713,803`, `fio.py:646-647`.

**4. Testes** [nao verificado]

- Permanecem as provas anteriores de universo, identidade, paridade, HTML, propostas, órfãos e crescimento das consultas. `test_conversa_em_lote.py:48-149,152-239,242-289`.
- O teste novo de falha não verifica o registro do erro nem a falha no segundo órfão. A comparação exata com o arquivo anterior está [nao verificado]. `test_conversa_em_lote.py:262-269`. [nao verificado]
- A medida final foi expressamente adiada para depois do comboio. Sem bloqueio, conforme orientação desta releitura. [nao verificado].

**5. Resposta atrasada**

- Continua enfraquecida a prova da fila 3 anterior. A resposta velha é liberada logo após disponibilizar a nova ao servidor HTTP. O navegador pode recebê-la antes da nova. A asserção final continua válida, mas a ordem adversa de entrega deixou de ser garantida. `test_smoke_central_limpa.py:269-282`, `app/core/tests/navegador_com_portas.py:167-175`.

**6. Teto e Proibido**

- Contagem manual das entradas do patch anexado confirma **202/250 de produto e 300/300 de teste**. Conferência por Git [nao verificado]. [nao verificado]
- Validar, cobrar e decidir: portas preservadas, com as divergências de apresentação apontadas nos bloqueios. `fio.py:533-538,1040-1056`, `views_cobrar.py:139,242`.
- Pílulas, palavra da linha, direitos, informações e aparência da lista: nenhuma alteração identificada no patch anexado. Diff integral por Git [nao verificado].
- JS, ponto, folha e migrations: única entrada nessas áreas é o teste autorizado da folha. `app/folha/tests/test_os6_botao_do_dia_c2.py:155-189,306-335`.
- Resolver conserva a chamada sem `cargas`. Aplicativo, Gestão de Campo e página comum conservam os caminhos descritos no item 3. `resolver_caso.py:512-516`. Paridade integral do copiloto [nao verificado].

Critério dos dois bloqueios aplicado conforme `CLAUDE.md:166-174`. [nao verificado]

## 31/12 10:11 · sessao 838388bf4ae7 · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: volta da fatia 7, RED dos tres achados | onde: app/ponto/calculador/noturno.py:58

**Bloqueios** — conta pela regra e entrega obrigatória, conforme CLAUDE.md:166-171.

1. **Pausa noturna com diurno ainda disponível.** Escala 22–05, marcas 21–06, pausa confirmada de 60 por duração, sem prorrogação e sem HE autorizada. A base é 22–05. A porta desconta 22–23 da noite, publicando 360 noturnos. Pela decisão N-7, deve descontar 21–22, preservando 420 noturnos. A precedência da base sobre todo o diurno produz a divergência. `app/ponto/calculador/pausa_janela.py:98-118`, `app/ponto/calculador/noturno.py:42-61`.
2. **Dúvida indevida no adicional convencional.** Toda CCT recebe `regua_excedente='legais'`. A guarda da fatia transforma qualquer noturno fora do 12x36 em dúvida. Vigilante 6x1, 360 minutos noturnos, continua tendo direito a 411,43 legais pela L-036. O próprio teste cadastral anterior reconhece essa conta. `app/core/regua_cct.py:445`, `app/ponto/calculador/noturno.py:147`, `app/ponto/tests/test_v3_cadastro_por_dia.py:25`, `app/docs/LEIS.md:86`.
3. **Zero certo vira dúvida nos dias normais.** CLT, escala e batidas 08–12/13–17, previsto 480, pausa integral, nenhuma decisão de HE necessária. A consulta bem-sucedida e vazia entrega `decisao=None`. A porta calcula excedente zero e depois recusa as quatro grandezas de HE. O mesmo problema alcança o plantão normal de 12x36. `app/ponto/calculador/dia_e_pares.py:91-96`, `app/ponto/calculador/pausa_janela.py:62`, `app/ponto/calculador/noturno.py:77-84`, `app/docs/LEIS.md:117`.

**1. Quatro contas de papel**

Premissas: jornadas fechadas, pausas batidas, cadastro certo e CLT comum, salvo indicação. Hora reduzida de 52min30s. `app/docs/LEIS.md:85-86`.

| Jornada | Trabalho | Noturno relógio | Noturno legal |
|---|---:|---:|---:|
| 18–06, pausa 20–21 | 660 | 480 | 548,57 |
| 04–12, pausa 08–09 | 420 | 420 | 480 |
| 18–01, pausa 20–21, outra jornada 06–10 | 600 | 180 | 205,71 |
| 12x36 CLT, 19–07, pausa 01–02 | 660 | 360 | 411,43 |
| Mesmo 12x36, CCT com prorrogação e hora simples | 660 | 480 | 480 |

As contas conferem com `app/ponto/calculador/noturno.py:27-39,127-145`. No terceiro caso, pressupõe-se identidade distinta já julgada e atribuição ao mesmo dia. Se atribuídas a dias diferentes, publicam-se separadamente. `app/ponto/calculador/dia_e_pares.py:51`.

**2. Prorrogação:** exige concessão pelo cadastro e interseção positiva com trabalho entre 00–05. Trabalhar somente 22–24 ou tocar exatamente as 05h não dispara prorrogação. Trabalhar 04–05 e continuar dispara, conforme o entendimento implementado pela casa. `app/ponto/calculador/noturno.py:36`, `app/ponto/motor_calculo_v2.py:105-116`, `app/docs/LEIS.md:85`.

**3. Pausa:** dentro da mesma base, a ordem cronológica está correta. O bloqueio 1 demonstra a precedência indevida quando resta diurno fora dela. `app/ponto/calculador/noturno.py:42-61`.

**4. HE noturna:** recua pelos segmentos efetivamente trabalhados, pula pausas, transborda e retira os cortes da base antes da próxima cota. As parcelas fecham por construção. O adicional noturno total inclui a HE noturna, cumulatividade prevista pela regra. `app/ponto/calculador/noturno.py:87-107`, `app/ponto/motor_calculo_v2.py:442-451`.

**5. Tolerância:** confere com a fatia 5. Com régua 5/10, 5+5 são tolerados, 5+6 geram 11 integrais. Uma marca isolada de 6 já excede a tolerância individual. A correção da chegada após o almoço repercute pela decisão `tolerada` e pelas variações entregues pela fatia 5. Alterar somente o valor do atraso não muda a HE nesta porta. `app/ponto/calculador/pontualidade.py:123-143`, `app/ponto/calculador/noturno.py:78,139-141`, `app/docs/PROMPTS.md:3636`.

**6. Classes comuns:** além dos bloqueios 2 e 3, o 12x36 CLT e o comercial diurno têm fator corretamente representado. A hora simples convencional fora do 12x36 continua exigindo informação cadastral específica. Incidência dos achados na frota [nao verificado]. `app/ponto/calculador/noturno.py:145-153`, `app/docs/LEIS.md:990`.

**7. Porta única:** incluída no selo, inclusive para importação com apelido. O único chamador em código de produto encontrado é `_dia_e_pares_v3`. `app/ponto/tests/test_s5b_porta_unica.py:66-84`, `app/ponto/management/commands/diff_calculador.py:95-101`.

**8. Consultas:** nenhuma nova identificada. A porta recebe mapas previamente carregados e tem teste de zero consultas para uma e trinta pessoas. Execução independente [nao verificado]. `app/ponto/management/commands/diff_calculador.py:76-97`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:151-155`.

**9. Proibido dos avais**

- Motor v2, fechamento, espelho e folha fora dos sete arquivos do patch fornecido. `app/ponto/tests/test_s5b_porta_unica.py:64-84`.
- Troca de quem paga, escrita em competência entregue ou chamada pela tela/TXT ausentes do caminho novo. `app/ponto/management/commands/diff_calculador.py:95-101`.
- DIA preservada. A alteração transporta a identidade já julgada. `app/ponto/calculador/dia_e_pares.py:50-52`.
- Fatia 8: continua aguardando cotas nas classes reservadas. `app/ponto/calculador/noturno.py:64-84,150-155`.
- Exceção por pessoa, nome, CPF e migration ausentes do patch fornecido. Lei aplicada com as divergências dos bloqueios acima. `app/ponto/calculador/noturno.py:110-162`.
- Teto pelo patch fornecido: produto **162+3+5 = 170/170**. Teste **167+1+4+8 = 180/180**. Conferência independente por Git [nao verificado], pois a cópia não contém `.git`. [nao verificado]

**Fila**

1. `_pausa` pode terminar com quantidade residual sem publicar causa. Falta propriedade explícita da conservação da pausa. Caso alcançável pelo produtor real [nao verificado]. `app/ponto/calculador/noturno.py:42-50`.
2. Cotas simultâneas com igual horário de saída podem distribuir HE50/HE100 noturnas conforme a ordem de entrada. Fixar contrato na alimentação futura. `app/ponto/calculador/noturno.py:89-106`.
3. O selo não captura atribuição indireta da função a outra variável. Nenhum chamador indevido encontrado. `app/ponto/tests/test_s5b_porta_unica.py:37-44,75-84`.
4. Crédito parcial sinaliza também o dia anterior indiscriminadamente, podendo suprimir uma cota daquele dia que esteja determinada. `app/ponto/management/commands/diff_calculador.py:96`.

Prova campo a campo do dinheiro, espelho, TXT e desempenho antes/depois permanece [nao verificado]. É exigência do aval original para o pouso. `app/docs/CORTES.md:3901`.

PERGUNTAS DE LEI: 0

## 31/12 09:16 · sessao 39a9a6803194 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs e mutantes | onde: app/chamados/services/fio.py:734

- **V-1:** carga preguiçosa dentro da proteção existente, com registro de exceção. `fio.py:734-747`.
- **V-2:** órfãos inicializados como falsos e calculados dentro do `try` do desenlace. `fio.py:803-835`.
- **V-3:** prova às 17:59:59 e 18:00:01, atravessando o horário de encerramento durante a montagem. Prevista verde na BASE pela passagem do instante em `explicador.py:209`. Execução [nao verificado]. `test_conversa_em_lote.py:188-205`. [nao verificado]
- **V-4:** GET com três chamados, mensagem e três botões, sob cada falha injetada. Preserva a seção não afetada. `test_conversa_em_lote.py:260-269`.

**Teto conferido por `git diff --numstat HEAD`**

- Produto: 12/20 entradas.
- Teste: 26/26 entradas. Arquivo de 285 para 289 linhas (+4). [nao verificado]

**Defeitos para plantar**

1. **V-1** — `fio.py:668`: trocar `batidas_explicador = None` por `batidas_explicador = explicador.carga_batidas_do_explicador(_disputa_por_pk, perguntas_por_disputa) if com_explicacao else {}`.
2. **V-2** — `fio.py:805`: mover o `try:` para depois de `ch.orfao_regularizavel = _orf(ch, turnos_por_dia=turnos_por_dia)`, desindentando o cálculo.
   - Ambos devem derrubar o respectivo subteste de `test_RED_orfao_uma_vez_por_cartao_e_turnos_uma_vez_por_dia`, linha 262, pela propagação da exceção no GET.
3. **V-3** — `fio.py:742`: trocar `cargas=cargas` por `cargas=None`.
   - Deve derrubar `test_RED_explicador_turnos_do_mes_e_paridade`, linha 204, pela leitura após as 18h.

Diff entregue na cópia, sem commit. Sintaxe e `git diff --check` conferidos. Suíte, REDs e mutantes [nao verificado]. [nao verificado]

## 31/12 09:13 · sessao c8b03e4c3525 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, suíte e mutantes | onde: app/ponto/calculador/noturno.py:110

Construção entregue na cópia da O280, sobre a BASE `091fe8f7fbea643c541566f44f3d22ccb86c5476`, com a porta nova ligada ao DIFF. Certificação dos resultados [nao verificado].

O caso de origem exige **480 minutos trabalhados, 480 noturnos, 548,571428 legais e 60 de HE50 noturna**. A resposta está escrita no RED `test_v3_noturno_dos_julgados.py:89`.

## Teto

Contagem das linhas acrescentadas, incluindo os dois arquivos novos.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `noturno.py` | 162 | |
| `dia_e_pares.py` | 3 | |
| `diff_calculador.py` | 5 | |
| `test_v3_noturno_dos_julgados.py` | | 167 |
| `test_s5b_porta_unica.py` | | 1 |
| `test_v3_cadastro_por_dia.py` | | 4 |
| `test_o280_bateria_da_lei.py` | | 8 |
| **Total** | **170/170** | **180/180** |

Os sete arquivos passaram pela leitura sintática AST. Execução da suíte, RED e mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## N-1 a N-13

| Decisão | Implementação |
|---|---|
| N-1 | Porta exclusiva em `noturno.py:110`, chamada em `diff_calculador.py:95`. |
| N-2 | Janela unificada por jornada, com prorrogação e interseção temporal. `noturno.py:27-39,142-144`. |
| N-3 | Transporte da identidade publicada pelo juiz. `dia_e_pares.py:51`, `noturno.py:127-129`. | [nao verificado]
| N-4 | Trabalho admitido e base autorizada tratados pelas respectivas geometrias. `noturno.py:53-61`. |
| N-5 | Conversão única de 8/7 e tratamento da lacuna convencional fora do 12x36. `noturno.py:145-149`. |
| N-6 | Recuo pelos trechos trabalhados, com transbordo e classes separadas. `noturno.py:87-107`. |
| N-7 | Pausa por duração descontada primeiro do diurno mais antigo. `noturno.py:42-50`. |
| N-8 | Consumo da decisão de tolerância da fatia 5 para valorar a volta da pausa. `noturno.py:133-141`. |
| N-9 | Cota dos casos determinados e causas para as demais situações. `noturno.py:64-84,150-153`. |
| N-10 | Consumo do julgamento existente da pausa indenizável. `pausa_janela.py:82`, `test_v3_noturno_dos_julgados.py:111`. |
| N-11 | Aviso de cadastro para folga-feriado no 12x36 com dobra. `noturno.py:154-155`. |
| N-12 | Grandezas indeterminadas acompanhadas de causa. `noturno.py:114-137,156-161`. |
| N-13 | Inclusão da porta no selo de exclusividade. `test_s5b_porta_unica.py:66-84`. |

## RED-CERTO

O motivo comum do vermelho na BASE é a ausência da porta importada por `test_v3_noturno_dos_julgados.py:14`. A execução desse vermelho permanece [nao verificado].

| Caso | Regra que o RED exige | Onde |
|---|---|---|
| B01 | HE noturna prorrogada de 60 min | `test_v3_noturno_dos_julgados.py:89` |
| B02 | Pausa anterior às 05h preserva a prorrogação | `test_v3_noturno_dos_julgados.py:90` |
| B03 | Retorno tolerado, 360 min noturnos | `test_v3_noturno_dos_julgados.py:91` |
| B04 | Cinco minutos tolerados, HE zero | `test_v3_noturno_dos_julgados.py:92` |
| B05 | Seis minutos extraordinários integrais | `test_v3_noturno_dos_julgados.py:93` |
| B06 | Dez minutos tolerados no dia | `test_v3_noturno_dos_julgados.py:94` |
| B07 | Onze minutos extraordinários integrais | `test_v3_noturno_dos_julgados.py:95` |
| B08 | Entrada e cauda preservadas no noturno | `test_v3_noturno_dos_julgados.py:96` |
| B09 | HE de 180 min distribuída pelo trabalho | `test_v3_noturno_dos_julgados.py:97` |
| B10 | Janela estrita no 12x36 CLT | `test_v3_noturno_dos_julgados.py:106` |
| B11 | 420 min legais e 420 de HE100 noturna | `test_v3_noturno_dos_julgados.py:107` |
| B12 | Prorrogação convencional e hora simples | `test_v3_noturno_dos_julgados.py:108` |
| B13 | Dúvida cadastral no fator legal | `test_v3_noturno_dos_julgados.py:109` |
| B14 | União sem duplicação, 1.380 min noturnos | `test_v3_noturno_dos_julgados.py:110` |
| B15 | Pausa indenizável preserva 540 min | `test_v3_noturno_dos_julgados.py:111` |
| B16 | Pausa diurna mais antiga, HE noturna zero | `test_v3_noturno_dos_julgados.py:112` |
| B17 | Aberto, par relâmpago e cadastro indeterminado | `test_v3_noturno_dos_julgados.py:124` |
| B18 | Fator e identidade por dia do vínculo | `test_v3_noturno_dos_julgados.py:128`, `test_v3_cadastro_por_dia.py:78` |
| B19 | Ausência de trabalho entre 00h e 05h | `test_v3_noturno_dos_julgados.py:132` |
| B20 | Dobra indeterminada com aviso cadastral | `test_v3_noturno_dos_julgados.py:137` |
| F4d | HE50 noturna de 60 min pela nova porta | `test_o280_bateria_da_lei.py:4521` |

As provas de repetibilidade, limites, ordem das marcas, independência do previsto, consultas para 1 e 30 pessoas, identidade e transbordo estão em `test_v3_noturno_dos_julgados.py:82,141,151,157,164`.

## Dez defeitos a plantar

Mutantes especificados para execução pelo verificador.

| G | Trecho literal | Troca do mutante | RED que deve cair |
|---|---|---|---|
| 1 | `noturna = _medida(_dentro(cortes,janela))` — `noturno.py:103` | Usar `_janela(_unir(cortes), True)` como janela da HE. | B01 e B12 |
| 2 | `for a,z in reversed((*anteriores,*_dentro(base,((e,s),)))):` — `noturno.py:94` | Substituir o recuo por interseção com `(s-timedelta(minutes=x50+x100), s)`, prescindindo do transbordo. | B01 e B09 |
| 3 | `janela = _janela(trabalho,c.cct.prorrogacao_pos5h)` — `noturno.py:57` | Calcular por trecho, conservando a prorrogação somente no primeiro. | B02 e B09 |
| 4 | `if p.tolerada and extra <= sum(abs(d) for _,d in p.variacoes):` — `noturno.py:78` | Trocar a condição por `sum(abs(d) for _,d in p.variacoes) <= 10`. | B05 |
| 5 | `extra = max(0,_medida(base)-previsto-intra.devolucao)` — `noturno.py:77` | Subtrair ainda 10 minutos. | B07 |
| 6 | `n = _medida(_dentro(trabalho,janela))` — `noturno.py:144` | Trocar `trabalho` por `base`. | B08 |
| 7 | `legais = n if c.cct.hora_reduzida_afastada else n*8/7` — `noturno.py:145` | Aplicar sempre `n*8/7` e retirar a guarda de lacuna cadastral da linha 147. | B11 e B13 |
| 8 | `return _dentro(((inicio,fim),), _unir(janelas))` — `noturno.py:39` | Retornar janelas individuais recortadas, retirar sua união na linha 143 e somar suas interseções individualmente na linha 144. | B14 |
| 9 | `and not getattr(te, 'intervalo_indenizavel', False)` — `pausa_janela.py:82` | Remover essa guarda. | B15 |
| 10 | `_dentro(trabalho, ((zero,cinco),))` — `noturno.py:36` | Trocar por `inicio < cinco and fim > zero`. Adicionalmente, agrupar por `dia` na linha 127 reproduz a perda da identidade. | B19 e prova de identidade da linha 157 |

A captura efetiva dos dez mutantes permanece [nao verificado].

## Limites cadastrais e de composição

- A hora simples fora do 12x36 permanece sem representação geral no cadastro. A porta declara a grandeza legal indeterminada quando recebe essa lacuna convencional. `core/regua_cct.py:501-503`, `noturno.py:147-149`.
- B16 usa a premissa sintética de redução mantida. A aplicabilidade dessa combinação em cadastro real [nao verificado]. `test_v3_noturno_dos_julgados.py:112`.
- Feriados, folgas, crédito, compensação, classes acima de 120 minutos e cotas ainda indeterminadas ficam para a fatia 8. B09, B10 e B11 provam a interseção quando recebem as cotas expressas. `noturno.py:64-84`, `test_v3_noturno_dos_julgados.py:101,106-107,116`.
- A autorização do trabalho de construção encontra-se refletida na porta exclusiva e no seu selo. Impacto nos valores pagos em produção [nao verificado]. `diff_calculador.py:95`, `test_s5b_porta_unica.py:66-84`.

**LEI-AKITA:** origem `noturno.py:110`, testemunhas `dia_e_pares.py:51`, `pausa_janela.py:121`, `pontualidade.py:123` e `cadastro.py:91`, RED `test_v3_noturno_dos_julgados.py:87`, leitor `diff_calculador.py:95`. Juízes novos, zero. Padrão Single Source of Truth.

**PERGUNTAS DE LEI: 0.**

## 31/12 09:04 · sessao beb97411c8a2 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a fronteira temporal, restaurar o isolamento de falhas e completar a medida | onde: app/chamados/services/fio.py:455

**Bloqueios** — critérios de CLAUDE.md:166-174.

- **B1. Relógio congelado muda a explicação.** Turno previsto até 18h, somente entrada registrada, pergunta anteriormente validada e carimbada por `completude_turno`. Carga às 17:59:59 e explicador depois das 18h. A carga absolve pelo teto temporal, enquanto o avulso acusa a saída faltante. Nenhuma batida futura é necessária. O filtro atual deixa passar esse caso. Contraexemplo pelo código, execução [nao verificado]. `fio.py:468-479`, `explicador.py:122,209`, `juizes.py:799-824`, `app/escala/servico_jornada.py:385-390,462-469`.
- **B2. Perda do isolamento de falhas.** A leitura das batidas do explicador saiu do bloco protegido por disputa. Uma exceção nessa consulta interrompe o montador inteiro e, consequentemente, o modal. Antes a explicação afetada podia desaparecer e os demais cartões sobreviver. `fio.py:668,730-743`, `explicador.py:179,205-207`, `app/chamados/views.py:1045`.
- **B3. Entrega da medida incompleta.** O anexo informa pesadas de 2.543/7.991 ms para 1.364/5.566 ms e comuns de 943/2.643 ms para 766/2.538 ms, antes do último corte. A tabela individual das 40 conversas e a medida final estão [nao verificado]. `x_4_medida.txt:1-7` (anexo), `x_2_aval.txt:23,30` (anexo).

**1. Continência das cargas**

- Abertas próprias eleitas pelo container trazem todas as perguntas. Fechadas próprias trazem todas para C7/explicador, mas somente candidatas de `q_vivas` confirmadas pelo C6 entram nos cartões. `fio.py:295-307,414-420,447-451,480-499`.
- Externa eleita pelo destino, inclusive sem container, traz a disputa inteira para explicação. Externas não eleitas ficam fora. Pergunta de outra disputa própria eleita entra pelo destino, ou pelo container quando não tem destino. `fio.py:100-120,167-201,439-451,485-499`.
- Sem dia, conversa e retratada permanecem no universo da explicação. Retratação é julgada pelo C6, e conversa datada civilmente fica fora do lote temporal. `fio.py:449-470`, `juizes.py:373-377,1632-1641`.
- Batidas cruas incluem retratadas, com recorte individual por disputa de D−1 a D+2. A prova de turno usa batidas apuráveis. Disputas inteiramente sem data conservam a leitura avulsa. `explicador.py:152-181,204-210`, `app/ponto/turnos.py:3126-3158`.
- Órfãos recebem todas as perguntas vinculadas ao destino, inclusive fora das disputas listadas. Propostas recebem todos os followups, filtrados por autor colaborador, prefixo e hora extraível. `fio.py:653-657,722-723`, `disputa_emissao.py:867-870`, `declaracao_texto.py:655-695`.

**2. Instante do lote**

- Ato posterior. Validação às 01h com instante às 23:59 do dia anterior produz projeções diferentes e conserva o avulso. Há teste específico. `fio.py:465-470`, `app/chamados/tests/test_conversa_em_lote.py:112-121`.
- Carimbo posterior. Materialização às 18:01 para carga às 18h é removida na projeção temporal. A diferença exclui a pergunta do lote. `juizes.py:1599-1620`, `fio.py:468-470`.
- Batida posterior. Entrada às 22h e saída às 06h futuras em relação à carga impedem o lote da pergunta carimbada. Para explicação, também se descarta a carga quando existe batida futura ligada pela origem da pergunta. `fio.py:455-479`.
- Conversa com dia civil preenchido fica fora. Pergunta sem data entra pelo ramo avulso de `perguntas_vivas_em_lote`, sem receber carga mensal. `juizes.py:373-377,2729-2737`.
- Quem saiu cedo pela validação continua com seus turnos disponíveis ao explicador. A carga agrupa por mês, acrescenta um dia em cada borda e consulta todo o histórico apurável, recortando posteriormente os turnos pedidos. `juizes.py:2873-2901`, `app/chamados/services/carga_pergunta_viva.py:82-85,163-183`.
- Resta a divergência de relógio do B1. Também é possível atravessar a virada da competência durante o render, reutilizando o C6 calculado sob a janela anterior. `juizes.py:676-712,987-1003`, `fio.py:475`.

**3. Memória e gravações**

- `_pv_memo` depende dos campos mutáveis e da estampa da trava. `DecisaoPergunta.registrar` descarta o memo e o prefetch da decisão na instância recebida. `juizes.py:921-1003`, `app/chamados/models.py:5372-5381`.
- Validar e reabrir chamam suas portas antes do render parcial. Recobrar também grava antes de reconstruir o contexto. Cada reconstrução cria novos objetos e dicionários de carga. Não identifiquei reutilização posterior à gravação nesses caminhos. `fio.py:863,968,1110,1151`, `app/chamados/services/acoes_disputa.py:37,91,396`, `app/chamados/views.py:1594,1633-1649`.
- Cobrança direta devolve JSON. A carga emprestada permanece local ao montador. `app/chamados/views_cobrar.py:139-150`, `fio.py:658-668`.

**4. Demais chamadores**

- `montar_chamados_fio` — atendimento do colaborador, página administrativa, modal, render parcial e Gestão de Campo. `app/chamados/views.py:713,803,1045`, `fio.py:863`, `app/core/views_gestao_campo.py:175`.
- `carga_dos_cartoes_do_fio` — detalhe do colaborador, modelo da disputa, disponibilidade das portas, montador e aplicativo. `app/chamados/views.py:256`, `app/chamados/models.py:2750`, `fio.py:574,660`, `app/chamados/services/janela_colab.py:98`.
- `perguntas_vivas_em_lote` — juiz dos containers/dias, Resolver, Gestão de Campo e nova conversa. Os chamadores anteriores conservam `cargas=None`. `juizes.py:2786,2868,2895`, `app/chamados/services/resolver_caso.py:512-516`, `app/core/views_gestao_campo.py:188`, `fio.py:473`.
- `por_que_nao_fecha` tem o montador como chamador de produção localizado. `explicar_pergunta` é seu leitor interno. `fio.py:739`, `explicador.py:209`.
- Aplicativo, Resolver, Gestão de Campo e página comum conservam seus caminhos anteriores. Copiloto utiliza os serviços de fila e histórico; paridade integral das respostas [nao verificado]. `app/api/views.py:1018`, `app/chamados/services/fila.py:4-15`, `app/chamados/services/historico.py:3`, `fio.py:647-648,658-663`.

**5–6. Cartões, direitos e posto**

- O HTML compartilhado contém somente resumo e itens da disputa. Validação, propostas e demais botões continuam calculados por cartão e condicionados a `pode_agir_map`. `app/templates/chamados/partials/_explicacao.html:1-12`, `modal_fio.html:126-173,287-302`.
- A carga maior conserva o filtro original dos cartões. A explicação das disputas externas já lia a disputa inteira. Não identifiquei ampliação do conteúdo exibido por posto. `fio.py:447-451,480-499`, `explicador.py:196-200`.
- **Fila 1.** A porta do modal verifica gestor e busca diretamente o colaborador, sem recorte explícito por posto nesse ponto. Condição anterior à fatia. `app/chamados/views.py:1025-1032`.

**7–8. Falhas e consultas**

- Além do B2, a apuração antecipada dos órfãos ocorre fora da proteção do desenlace. O erro ali também pode interromper a montagem. `fio.py:797-805`.
- **Fila 2.** Ainda há consultas por pergunta nas testemunhas de aplicação, materialização avulsa e preparação de formulário. O pior caso cresce com perguntas excepcionadas, dias, fatos distintos, meses e volume do histórico de batidas. A explicação repetida no HTML também cresce com perguntas vezes cartões da disputa. `fio.py:625,746-750`, `materializacao.py:1016-1050`, `carga_pergunta_viva.py:174-183`, `test_conversa_em_lote.py:282-284`. Custo exato dos 98/460 [nao verificado].

**9. Testes** [nao verificado]

- Teto de 1.238 para 100 ficou mais rigoroso, com medida declarada de 88. O teste da folha conserva as asserções que retiram Validar quando a testemunha falha, adequando os dublês à assinatura nova. `app/chamados/tests/test_selo_teto_modal.py:155-188`, `app/folha/tests/test_os6_botao_do_dia_c2.py:155-185,306-335`.
- **Fila 3.** O smoke libera a resposta antiga assim que chega `decidir`, dispensando a espera anterior pelo placar. Enfraquece a garantia da ordem de entrega das respostas. `app/chamados/tests/test_smoke_central_limpa.py:269-282`, `app/core/tests/navegador_com_portas.py:167-175`.
- **Fila 4.** Faltam provas da virada real do relógio, da falha da carga compartilhada no GET, de direitos distintos em cartões da mesma disputa e de batida futura ligada a pergunta de outro colaborador. Os testes novos congelam o relógio e usam superusuário. `test_conversa_em_lote.py:21,152-211,267-284`. [nao verificado]
- **Fila 5.** O reaproveitamento do container em `data_do_fato_de` alcança também leitores da validação e materialização. Frescor após alteração por outra instância ainda precisa de prova. `fio.py:83-95`, `app/chamados/services/validacao.py:1176`, `materializacao.py:191,656,2219`.

**10. Proibido do aval e teto**

- Validar, cobrar e decidir conservam as portas. O B1 viola a paridade exigida da leitura. Segunda conta das pílulas, alteração da aparência da lista, retirada de informação e direito novo não aparecem no diff fornecido. `fio.py:533-538,574,1110-1151`, `x_1_fatia_2.patch` (anexo).
- Nenhuma entrada em `app/static/js`, produto de `ponto/`, produto de `folha/` ou migrations no patch. A alteração em teste da folha é da categoria autorizada. `app/folha/tests/test_os6_botao_do_dia_c2.py:155-185`.
- Contagem manual das linhas acrescentadas no anexo, **194/250 de produto e 296/300 de teste**. Dentro do teto. Conferência por Git [nao verificado], pois a cópia não contém o repositório. [nao verificado]

## 31/12 09:03 · sessao 00800f0e1240 · O280 · leitura · origem=Code

RESUMO: achado | proximo: pedir ao Ronald uma volta curta adicional para a fatia 6 e abrir a 7 sobre a 5 | onde: app/docs/CORTES.md:3903

**1. Mesma classe? Não.** A primeira leitura aponta «Período curto legítimo confundido com turno relâmpago»; a segunda, «o código publica devido 60 sem causa». A primeira inventa dúvida; a segunda esconde dúvida. O laço por arquivo dispara igualmente. `x_1_leitura_1.md:5`, `x_2_leitura_2.md:25`, `CLAUDE.md:216-226`.

**2. O ponto é real.** Devido pode ser 30 ou 60. Hoje o DIFF publica a resposta integral e os testes leem o campo. Suprimido, indenizado e devolução são zero nas duas hipóteses. Nenhuma diferença financeira neste caso. `LEIS.md:961`, `intrajornada.py:28-47`, `diff_calculador.py:92-93`, `test_v3_intrajornada_julgada.py:70`. [nao verificado]

Os consumidores específicos das fatias 8 a 11 estão [nao verificado]. O mapa referido pelos avais está ausente da cópia. A ocorrência em produção também está [nao verificado].

**3. Segura o pouso.** «Bloqueiam a regressao criada pela volta» e «Duvida bloqueia». A segunda volta passou a publicar uma certeza indevida e o teste passou a exigi-la. `CLAUDE.md:167-171`, `x_4_construtor.md:9`, `test_v3_intrajornada_julgada.py:70`. [nao verificado]

O contrato exige respostas pela regra, inclusive sem impacto financeiro. `CORTES.md:3901`, `LEIS.md:138`. Frase específica dos avais sobre dúvida publicada como número [nao verificado]. [nao verificado]

**4. Não cabe outra volta automática.** «Fatia que estourar o teto, ou bloqueada depois das voltas dela, volta a mim com o que ficou pronto, e nada se empilha em cima dela.» `CORTES.md:3903`, `CLAUDE.md:277-281`.

O aval 2a fornecido contém somente a escolha, cujo enunciado está [nao verificado]. A lei resolve a conta, e o contrato resolve a autoridade. Pedir autorização para uma volta adicional.

**5. Conserto proposto**, `intrajornada.py:30-31`, antes
```python
        if fatos.ajuste_individual is None and c.regua.intra_cadastrada_min < piso and gozo < piso*60:
            return p._replace(gozado=gozo/60, causa=('ajuste individual não comprovado',)), 0 if fatos.sdf else None, 0
```
Depois
```python
        if fatos.ajuste_individual is None and c.regua.intra_cadastrada_min < piso:
            sem_supressao = gozo >= piso*60
            return p._replace(gozado=gozo/60, suprimido=0 if sem_supressao else None, causa=('ajuste individual não comprovado',)), 0 if sem_supressao or fatos.sdf else None, 0
```
Teste, `test_v3_intrajornada_julgada.py:70`, substituir `(480, 60, 60, 0, 0, 0)` por `(480, None, 60, 0, 0, 0)`. Na linha 75: [nao verificado]
```python
                self.assertEqual((numeros(p), p.causa), (esperado, ('ajuste individual não comprovado',) if esperado[1] is None else ()))
```
Teto calculado sobre o dado fornecido, 94/120 produto e 170/170 teste. Contagem executada [nao verificado]. [nao verificado]

As três curas permanecem: SDF sem supressão, cadastrado de 60 sem ajuste comprovado e trabalho zero. `intrajornada.py:30-39`, `test_v3_intrajornada_julgada.py:68-71`.

**6. A fatia 7 pode abrir sobre a 5.** O segundo bloco determina literalmente que as três dependem da 3 e da 4, independentemente entre si. `x_5_avais.txt:34-35` (anexo fornecido).

PERGUNTAS DE LEI: 0

## 31/12 08:59 · sessao e60b8929e098 · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: preservar a dúvida do intervalo devido quando falta prova do ajuste individual | onde: app/ponto/calculador/intrajornada.py:30
Bloqueios da fatia 5 = 0. Fatia 6 = 1. `CLAUDE.md:166-171`

**1. Bloqueios anteriores**

- F5-B1 — Em parte. A consulta por pessoa permanece, encaminhada à fila conforme o enunciado. `dia_e_pares.py:95-105`, `escala_certa.py:31-47`
- F5-B2 — Curado. 231 + 360 = 591 minutos reais. A pausa comum de 60 minutos volta a exigir confirmação. Desconto indeterminado com causa. `pausa_janela.py:84-92,130-135`
- F5-B3 — Curado. Pontas de 430 e 60 minutos, sobrepostas em 10, resultam em bruto 480. Cobertura 10, real 210, teto e desconto 270. `pontualidade.py:71,128-142`
- F5-B4 — Curado. Ausência integral com previsto 480 e fechado 240 conserva desconto zero, teto `None` e causa do aberto. `pontualidade.py:95-107`
- F6-B1 — Curado. Envelope 08h–12h25, com pausa de 20 minutos, resulta em trabalho 245, devido 60 e indenizado 40. Na pontualidade, 120 + 5 = 125 trabalhados e 95 de antecipada no caso B08. `intrajornada.py:65`, `pontualidade.py:96`, `test_v3_intrajornada_julgada.py:67`, `test_o280_bateria_da_lei.py:6864`

**2. Fronteiras dos consertos**

- Dois blocos sem pausa cadastrada. A guarda especial fica falsa. Com duração cadastrada zero, nenhuma confirmação fictícia nasce. Sem identidade dos blocos, ambas as portas declaram dúvida. `pausa_janela.py:79-92`, `pontualidade.py:114-117`, `intrajornada.py:60-74`
- Dois turnos, um de 6 minutos e outro de 240. Conservam-se 246 minutos reais e a causa relâmpago impede julgar o dia. `pontualidade.py:87-104`, `intrajornada.py:62-74`
- Turno sem saída. Conserva o trabalho dos pares fechados e declara o aberto nas duas portas. `pausa_janela.py:98`, `pontualidade.py:94-104`, `intrajornada.py:63-74`
- Ausência integral em folga fechada. Previsto zero, desconto e teto zero. Sem cadastro, desconto zero, teto indeterminado e causa adicional. Só marca solta, desconto zero e causa da marca preservada. `pontualidade.py:83-110`
- Pontas independentes. Cadastro 08h–12h/15h–19h, batidas 08h10–12h/15h–18h50. Real 460, atraso 10, antecipada 10, teto 20. As duas uniões são independentes. `pontualidade.py:65-75,123-142`

**3. Fatia 6**

- SDF desconhecido com supressão de 40 minutos. Devido e gozado determinados, indenização e devolução indeterminadas. Com supressão zero, ambas ficam zero. `intrajornada.py:35-47,78-85`
- Ajuste desconhecido, cadastrado 30, gozado 20. Devido possível 30 ou 60, supressão 10 ou 40. A dúvida permanece corretamente. `intrajornada.py:28-31`
- Ajuste desconhecido, cadastrado 60. O devido permanece 60 em qualquer hipótese. Cura correta. `intrajornada.py:30-34`
- **B1 — Novo bloqueio.** Cadastrado 30, gozado 60, jornada acima de seis horas. Com ajuste, devido 30. Sem ajuste, devido 60. A indenização é zero nas duas hipóteses, mas o código publica devido 60 sem causa. O teste passou a exigir esse número. `intrajornada.py:30-35`, `test_v3_intrajornada_julgada.py:70`, `LEIS.md:961` [nao verificado]
- Jornada sem trabalho, cadastro de 60. Devido, suprimido, indenizado e devolução zero. Cura correta. `intrajornada.py:34-47`, `test_v3_intrajornada_julgada.py:71`

**4. Coerência e provas**

- Com blocos únicos, ambas somam o mesmo trabalho publicado. Aberto, relâmpago e pausa não confirmada têm causas compartilhadas. `pontualidade.py:85-104`, `intrajornada.py:13,62-74` [nao verificado]
- Diferença legítima: ausência integral determina desconto zero mesmo com aberto, enquanto a intrajornada permanece indeterminada. Ambas explicam a resposta. `pontualidade.py:100-104`, `intrajornada.py:23-24`
- B12/B13 mantêm cobrança de trabalho real, desconto, teto, total e causas. A tabela acrescenta os casos das curas. Perda de afirmação anterior não demonstrada. `test_o280_bateria_da_lei.py:6889-6900`
- O selo conserva as duas portas novas, a carga de créditos, chamadas por atributo, apelidos de importação e chamadas dentro do calculador antigo. `test_s5b_porta_unica.py:38-44,66-86`
- REDs, mutantes, suíte e prova do dinheiro [nao verificado]. [nao verificado]

**5. Proibido dos avais**

- V2, fechamento, espelho, TXT e DIA fora dos patches fornecidos. Identidade contra a base Git [nao verificado].
- Troca de pagador e gravação em competência entregue ausentes do caminho novo. Chamador exclusivo no comando de comparação. `diff_calculador.py:67-97`
- Fatia 8 em diante ausente dos patches. Lei nova e exceção por pessoa não identificadas nas duas portas. `pontualidade.py:19-144`, `intrajornada.py:12-90`
- Nome e CPF ausentes das alterações apresentadas. `diff_calculador.py:80-93`
- Teto F5, 180/180 produto e 200/200 testes, conforme anexo do construtor. Contagem independente contra a base [nao verificado]. [nao verificado]
- Teto F6, 93/120 produto e 170/170 testes pelas adições do patch fornecido. `intrajornada.py:90`, `test_v3_intrajornada_julgada.py:169` [nao verificado]

**Fila**

1. Carregar certeza da escala em lote, conforme encaminhamento do bloqueio anterior. `dia_e_pares.py:102-105`
2. Dia com ausência integral e nenhuma marca ou pendência fica fora da resposta. Cobrir essa fronteira. `pontualidade.py:83`
3. Selar ausência integral em folga, marca solta, pontas de rubricas distintas e dia com dois turnos sendo um relâmpago. `test_o280_bateria_da_lei.py:6862-6900`
4. Com cópia idêntica de `PausaJanela`, F5 deduplica e F6 soma novamente. Produtor dessa duplicação [nao verificado]. `pontualidade.py:85`, `intrajornada.py:57-61`

PERGUNTAS DE LEI: 0

## 31/12 08:56 · sessao 2e22fc5322e7 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e medir as 40 conversas | onde: app/chamados/juizes.py:2895

**Diff entregue na cópia, sem commit.** [nao verificado]

| Decisão | Entrega |
|---|---|
| N-1 | Carga por pergunta, opcional. `chamados/juizes.py:2722,2900` |
| N-2 | Carga e instante chegam ao juiz de fato. `chamados/services/explicador.py:122,209` |
| N-3 | Conserva os colaboradores cujas perguntas validadas dispensaram turnos no C6. `chamados/juizes.py:2895` |
| N-4 | Batidas futuras preservam a consulta avulsa. Teste com ausência, retratação e dia sem turno. `chamados/services/fio.py:478`, `chamados/tests/test_conversa_em_lote.py:195` |
| N-5 | `escala/servico_jornada.py:249` já aceita a carga. Para `chamados/services/disputa_emissao.py:809`, preencher `turnos_por_dia` quando a carga cobrir integralmente a janela de seis dias. |

**Teto:** 35/60 linhas de produto e 22/22 de teste, por `git diff --numstat HEAD`. [nao verificado]

**Quatro mutantes para RED-CERTO**

Todos devem cair em `chamados/tests/test_conversa_em_lote.py:195`.

| Local | Trecho literal → troca | Motivo esperado do RED |
|---|---|---|
| `juizes.py:2900` | `cargas.update({p.pk: vida for p in lista})` → `cargas.update({})` | Retornam consultas avulsas. |
| `juizes.py:2895` | `ids_turnos = set(colabs) if cargas is not None else {p.disputa.colaborador_id for p in pediram}` → `ids_turnos = {p.disputa.colaborador_id for p in pediram}` | Perde o turno completo. |
| `explicador.py:122` | `if _pergunta_materializada_de_fato(p, carga=carga, agora=agora):` → `if _pergunta_materializada_de_fato(p):` | Retornam consultas avulsas. |
| `fio.py:478` | `if cargas is not None and (p.disputa.colaborador_id in futuras or p.pk in futuras_plantadas):` → `if False:` | A pergunta com batida futura recebe carga. |

AST e `git diff --check` passaram. Paridade do HTML, REDs, mutantes, suíte e meta de 1 s/2 s [nao verificado]. Selo de HTML em `chamados/tests/test_conversa_em_lote.py:152`.

**LEI-AKITA:** origem=`chamados/juizes.py:2873`, testemunha=`chamados/juizes.py:765`, RED=`chamados/tests/test_conversa_em_lote.py:195`, quem-mais-le=`chamados/services/fio.py:740`, juízes novos=0, padrão=n/a (medida).

**PERGUNTAS DE LEI: 0.**

## 31/12 08:54 · sessao 8732c4cfa443 · O280 · construtor · origem=Code

RESUMO: achado | proximo: certificar RED-CERTO na sessão | onde: app/ponto/calculador/intrajornada.py:65

**Entregue na cópia**

- R-1. Relâmpago pelo envelope completo, preservando o teto de 360 segundos. `pontualidade.py:96`, `intrajornada.py:65`.
- R-2. Real = 120 + 5 = 125; atraso = 0; antecipada = 95. `test_o280_bateria_da_lei.py:6864`.
- R-3. Trabalho = 240 + 5 = 245; devido = 60; gozado = 20; suprimido, indenizado e devolução = 40. `test_v3_intrajornada_julgada.py:67`.
- R-4. SDF desconhecido com supressão zero permite julgamento. `intrajornada.py:39`.
- R-5. Dúvida do ajuste condicionada ao cadastro e ao gozo inferiores ao piso. `intrajornada.py:30`.
- R-6. Trabalho zero implica devido e indenizado zero. `intrajornada.py:34`.
- R-7. Quatro casos adicionais, incluindo ambas as condições da R-5. `test_v3_intrajornada_julgada.py:68-71`.

**Teto conferido por `git diff --numstat HEAD`**

| Fatia | Arquivo | Entra/sai | Saldo |
|---|---|---:|---:|
| 5 | pontualidade.py | 1/1 | 0 |
| 5 | test_o280_bateria_da_lei.py | 2/2 | 0 |
| 6 | intrajornada.py | 4/4 | 0 |
| 6 | test_v3_intrajornada_julgada.py | 13/7 | +6 |

**Quatro mutantes para plantar**

1. R-1, `pontualidade.py:96`. Trocar `any(None not in r.envelope and (r.envelope[1]-r.envelope[0]).total_seconds() <= TETO_RETRATACAO_SEG for r in rs)` por `any((z-a).total_seconds() <= TETO_RETRATACAO_SEG for a, z in pares)`. Cai B08, linha 6864, por dúvida indevida.
2. R-1, `intrajornada.py:65`. Trocar a mesma expressão por `any(d == dia and z is not None and (z-a).total_seconds() <= TETO_RETRATACAO_SEG for a, z, d in julgado.pares)`. Cai o caso de origem, linha 67.
3. R-4, `intrajornada.py:39`. Trocar `if fatos.sdf is None and suprimido:` por `if fatos.sdf is None:`. Cai a linha 68.
4. R-5, `intrajornada.py:30`. Trocar `if fatos.ajuste_individual is None and c.regua.intra_cadastrada_min < piso and gozo < piso*60:` por `if fatos.ajuste_individual is None:`. Caem as linhas 69 e 70.

R-6 tem RED previsto na linha 71 ao retirar `if trabalho else 0` da linha 34, retornando 60 devidos e indenizados.

RED, mutantes e suíte [nao verificado]. Diff sem commit. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:48 · sessao 241720d36191 · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: corrigir a identificação do par relâmpago na intrajornada | onde: app/ponto/calculador/intrajornada.py:65

**BLOQUEIO**

- **B1. Período curto legítimo confundido com turno relâmpago.** A nova guarda examina cada período trabalhado, inclusive dentro de jornada longa. Exemplo, 08:00–12:00 e 12:20–12:25, com pausa cadastrada de 60: trabalho 245, gozado 20, indenização devida 40. O código devolve dúvida pelo último período de cinco minutos. O detector existente julga o turno completo. O produtor admite períodos superiores a 60 segundos. `intrajornada.py:65-74`, `dia_e_pares.py:50-60`, `detectar_par_relampago.py:27-34,65-73`, `LEIS.md:80`. Bloqueia pela entrega incorreta de caso abrangido pela fatia, `CLAUDE.md:166-170`.

**1. Contas à mão**

Ordem das parcelas: trabalho, devido, gozado, suprimido, indenizado, devolvido. Minutos de relógio. Assumo regime CLT, trabalho autorizado e cadastro confirmado, salvo indicação contrária. `LEIS.md:79-82`, `PROMPTS.md:215,1221-1222`.

- **(a)** 360, 15, 0, 15, 15, 0. Código igual. `escala/models.py:20-24`, `intrajornada.py:25-47,84-85`.
- **(b)** 360min01s, 60, 0, 60, 60, 0. Código igual. Se o segundo excedente estiver cortado pela janela, devido 15. `LEIS.md:117`, `intrajornada.py:25-35`.
- **(c)** 540, 60, 0, 60, 60, 60. Código igual. `LEIS.md:79-80`, `pausa_janela.py:80-89`, `intrajornada.py:34-47,84-85`.
- **(d)** No envelope 08:00–17:00, 540 − 25 − 24 = 491. Resultado 491, 60, 49, 11, 11, 11. Código igual. `LEIS.md:80,154`, `intrajornada.py:25-35,75-85`.
- **(e)** Primeiro bloco 365, 60, 55, 5, 5, 5. Segundo 396, 30, 24, 6, 6, 6. Total 761, 90, 79, 11, 11, 11. Código igual com identidades, cadastros e ajuste comprovados. A porta real ainda declara dúvida. `LEIS.md:80,961`, `intrajornada.py:28-35,60-85`, `diff_calculador.py:92`.
- **(f)** Duração declarada de 60, elegível e não indenizável: 720 − 60 = 660. Resultado 660, 60, 60, 0, 0, 0. Código igual. `CORTES.md:1069`, `pausa_janela.py:135-149`, `intrajornada.py:25-43`.

**2. Tolerância**

- Pelo dia inteiro. O corte diz expressamente que interessa o dia com mais de dez minutos. O código soma os candidatos de todas as jornadas identificadas do colaborador e indeniza integralmente acima de 600 segundos. Sem atribuição dos vínculos ou blocos, propaga a dúvida. `CORTES.md:1209`, `LEIS.md:80`, `intrajornada.py:60-85`.

**3. AVISOS**

- `HE fora da janela`: pode ignorar na conta da pausa, cuja duração autorizada vem de `trabalho_base`. `LEIS.md:117`, `intrajornada.py:25`.
- `teto da janela de HE`: idem, com a base já recortada. `pausa_janela.py:104-114`.
- `pausa por duração sem instante`: pode ignorar para esta quantidade, pois o desconto escalar está disponível. `pausa_janela.py:135-149`, `intrajornada.py:25-26`.
- `pausa abaixo do piso`: pode ignorar financeiramente. O juiz já excluiu esse gozo. `turnos.py:499-545`.
- As demais causas impedem a conta e ficam escritas. A exceção legítima é SDF comprovado com ajuste individual desconhecido, cuja indenização continua zero pela isenção. `intrajornada.py:17-24,29-31,69,78-89`, `LEIS.md:81`.

**4–7. Período, dúvidas, cadastro e consultas**

- `max` compara a tupla pelo instante inicial, incluindo a data após meia-noite. Sem segmento, devolve `None`. `intrajornada.py:14`, `periodo.py:288-304`.
- Só pendência sem bloco: seis campos `None`, causa escrita. Aberto: conserva trabalho fechado, demais campos indeterminados. Relâmpago de seis minutos: trabalho 6, indenização indeterminada, ressalvado B1. `intrajornada.py:55-90`, `test_v3_intrajornada_julgada.py:135-148`.
- CCT sem SDF: conserva trabalho, devido, gozado e suprimido quando determinados. Indenização e devolução ficam `None`. `intrajornada.py:36-40,73`.
- **F1.** A guarda SDF alcança todo `regime_trabalhista != 'clt'`, inclusive CCT com supressão zero. É dúvida explícita, excessivamente abrangente nesses casos. Quantidade de pessoas e proporção da casa [nao verificado]. O anexo carece do efetivo por regime. `intrajornada.py:39-40,71-73`.
- L-034 determina piso legal para empresa CLT. A isenção SDF vem da cláusula 25 da CCT. Isso fundamenta a inaplicabilidade da isenção convencional nesse regime. Inexistência da modalidade SDF em empresa CLT [nao verificado]. `LEIS.md:81,84,954`.
- **F2.** `ajuste_individual` hoje chega exclusivamente por argumento explícito. O mínimo sindical existe, mas a prova individual exigida pela cláusula 35 não está demonstrada. Mesmo quando o cadastrado já é 60, a guarda do ajuste produz dúvida desnecessária. `core/models.py:66-67`, `LEIS.md:961`, `intrajornada.py:7,28-34,72-73`.
- **F3.** A identidade e a atribuição por jornada seguem pendentes na alimentação real, dentro do adiamento autorizado. `dia_e_pares.py:41-49`, `cadastro.py:40-48`, `diff_calculador.py:92`.
- **F4.** Trabalho vazio com cadastro de 60 e marca indenizável pode produzir indenização de 60 com `periodo=None`. Falta provar o tratamento dessa fronteira. Ocorrência real [nao verificado]. `intrajornada.py:13-14,25-47,84-85`.
- Consultas adicionais esperadas no DIFF: **zero**. O cadastro carrega antecipadamente `tipo_escala` e `colaborador__empresa`, e o juiz devolve objetos da lista carregada. Tempo em segundos [nao verificado]. `cadastro.py:18-24,40-48`, `escala/alimentacao.py:300-306`.

**8. Decisões de x_5**

- I-1 cumprida. Porta exclusiva e relações carregadas. `diff_calculador.py:92-97`, `cadastro.py:21-22`.
- I-2 cumprida. Piso, segundos, máximo cadastral e ajuste. `intrajornada.py:25-35`.
- I-3 cumprida. Agrupa pela identidade e declara falta dela. `intrajornada.py:17-18,56-61`.
- I-4 cumprida. Tolerância diária. `intrajornada.py:75-85`.
- I-5 cumprida. Marca, pausa batida e pré-assinalação. `intrajornada.py:37-47`.
- I-6 cumprida. Devolução limitada. `intrajornada.py:47,85`.
- I-7 em parte. Último período e SDF implementados, com F1 e F4. `intrajornada.py:14,39-43`.
- I-8 cumprida no recorte autorizado, com F3. `intrajornada.py:60-89`.
- I-9 em parte. Causas expressas, mas B1 classifica indevidamente período legítimo. `intrajornada.py:62-74`.
- I-10 cumprida. Lacunas explicitadas no código e no anexo do construtor. `intrajornada.py:17-24,30-40`.
- I-11 cumprida. Selo inclui apelidos e varre o calculador. `test_s5b_porta_unica.py:77-95`.
- I-12 em parte. Reutiliza o piso existente, porém B1 cria classificação inadequada do relâmpago. `intrajornada.py:4-5,27,65`.

**Proibido dos avais:** v2, fechamento, espelho, folha, migrations, DIA e fatias futuras sem alterações no patch fornecido. Porta sem escrita, sem troca de pagador, sem exceção por pessoa, nome ou CPF. A ressalva de autoridade é B1. `intrajornada.py:1-90`, `diff_calculador.py:92-97`. Teto informado 93/120 e 164/170, dentro do autorizado. Identidade Git da cópia [nao verificado].

**9. Provas**

- **F5.** Faltam SDF com pausa batida e o caso exato 12x36 noturno por duração. B16 usa 6x1 e oito horas brutas. `test_v3_intrajornada_julgada.py:126-128,150-154`.
- **F6.** Faltam pendência sem bloco, jornada sem trabalho e exercício explícito dos avisos da janela. `test_v3_intrajornada_julgada.py:47-59,135-148`.
- **F7.** As respostas principais são literais da regra. A soma das parcelas repete a agregação como propriedade autorizada. O teto da devolução está fixado em 60 e as consultas são testadas em objetos construídos em memória, não na carga real. `test_v3_intrajornada_julgada.py:155-163`.

RED na base, mutantes, suíte, bateria e prova do dinheiro [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:46 · sessao 3ffb3bacc2ea · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suíte | onde: app/ponto/calculador/pontualidade.py:100

**Entregue na cópia, sem commit.** [nao verificado]

- V-1. A dispensa exige que todas as pausas sejam vãos partidos. Gabarito de 591 minutos reais, desconto indeterminado e causa explícita. `app/ponto/calculador/pausa_janela.py:84`
- V-2. Pontas unidas antes do bruto e da cobertura. Gabarito de 480, 10, 210, 270 e 270 minutos. `app/ponto/calculador/pontualidade.py:71`
- V-3. Ausência integral com turno aberto conserva desconto zero, teto `None` e ambas as causas. B15 conserva teto 30. `app/ponto/calculador/pontualidade.py:100-107`
- V-4. As quatro ausências recebem `self.admin`. Demais campos obrigatórios conferidos. `app/ponto/tests/test_o280_bateria_da_lei.py:6632` e `app/ponto/models.py:756-837`
- V-5. Variável `dna` eliminada, B01–B20 preservados e varreduras do selo reunidas, incluindo apelidos, calculador antigo e classificação. `app/ponto/calculador/cadastro.py:86`, `app/ponto/tests/test_o280_bateria_da_lei.py:6837`, `app/ponto/tests/test_s5b_porta_unica.py:66`

**Teto medido contra `2a34fcc9f1`**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 180 | 180 |
| Testes | 200 | 200 | [nao verificado]

**Três mutantes para plantar**

1. `pausa_janela.py:84` — trocar `(len(blocos)>1 and declaradas and all(eh_turno_partido(*p) for p in declaradas))` por `(len(blocos)>1 and eh_turno_partido(*marcos[2:]))`. Cai o subcaso da segunda pausa em `test_o280_bateria_da_lei.py:6893`, pela perda da causa e da indeterminação.
2. `pontualidade.py:71` — trocar `return variacoes, _unir(atrasos), _unir(antecipadas)` por `return variacoes, atrasos, antecipadas`. Cai `test_o280_bateria_da_lei.py:6879`: bruto 490 e cobertura 20, contra 480 e 10.
3. `pontualidade.py:103` — trocar `base._replace(teto=None, causa=('ausência integral', *causa) if base is zeros else causa)` por `base._replace(teto=max(0,c.regua.previsto_min-real), causa='ausência integral') if base is zeros else pendente._replace(causa=causa)`. Cai o subcaso de ausência integral aberta em `test_o280_bateria_da_lei.py:6894`: teto 240 e dúvida omitida.

Usei o plano anexado e reuni os casos V-1 e V-3 em subtestes independentes, cobrando também o desconto final.

REDs executados, mutantes e suíte [nao verificado]. Certificação a cargo do Code e do opus. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:41 · sessao 1a6cb9068a49 · O280 · leitura · origem=Code

RESUMO: três bloqueios de conta confirmados, consulta com cura de outro dono | proximo: volta de 180 linhas de produto e 200 de teste | onde: app/ponto/calculador/pontualidade.py:90-129

### 1. Julgamento dos quatro bloqueios

- **B1 — Consulta.** A fatia 5 introduziu o chamador. O custo já existia no juiz: consulta de vínculo por dia, colaborador por pessoa e assinaturas por competência. O cache evita repetir assinaturas, mas conserva a consulta diária. `app/ponto/calculador/dia_e_pares.py:95-105`, `app/escala/services/escala_certa.py:31-47`.
- Para 30 pessoas com uma folga trabalhada cada, são pelo menos 30 consultas de vínculo, contra uma para uma pessoa. O teste substitui justamente essa autoridade por um mock. `app/escala/servico_jornada.py:41-64`, `app/ponto/tests/test_o280_bateria_da_lei.py:6625-6628`.
- **Fila pelo critério de desempenho do aval.** O chamador exclusivo é o comando de comparação. O aval protege a velocidade da batida e do recálculo. Entretanto, o RED de `x_3_decisoes.md:16` exige carga em lote por fonte. Essa exigência precisa de ressalva expressa para o pouso com a consulta em fila. `app/docs/CORTES.md:3902`, `CLAUDE.md:166-171`, `app/ponto/management/commands/diff_calculador.py:67-94`.
- **B2 — Verdadeiro.** Vão 12h–16h = 240 min, segunda pausa 18h–19h = 60 min. A guarda reconhece o primeiro vão como partido e pula a confirmação inteira. Real = 231 + 360 = 591. A segunda pausa fica sem causa de dúvida. `app/ponto/calculador/pausa_janela.py:78-92,130-135`.
- **B3 — Verdadeiro.** O alinhamento ocupa as entradas de 08h e 15h com 15h10 e 16h. Pontas de atraso de 430 e 60 min, cuja união mede 480. A parcial de 15h–15h10 cobre atualmente 20 min, embora tenha apenas 10. `app/escala/utils.py:556-605`, `app/ponto/calculador/pontualidade.py:46-75`.
- Nesse exemplo, real = 210 e teto = 270. A conta atual e a corrigida chegam ao mesmo desconto final de 270, mas publicam brutos e cobertura diferentes. O RED precisa cobrar esses campos. `app/ponto/calculador/pontualidade.py:128-142`.
- **B4 — Verdadeiro.** Previsto 480, fechado 240 e entrada ainda aberta. O retorno antecipado escreve teto 240 e esconde a dúvida. A dispensa do desconto continua determinada pela ausência integral. `app/ponto/calculador/pontualidade.py:87-106`, `app/docs/CORTES.md:890`.

### 2. Menor cura em produto

**B2 — substituir a linha 84 de `app/ponto/calculador/pausa_janela.py`:**

```python
(len(blocos)>1 and eh_turno_partido(*marcos[2:])) or
```

por:

```python
(len(blocos)>1 and declaradas and all(eh_turno_partido(*p) for p in declaradas)) or
```

A dispensa da confirmação fica restrita ao cadastro composto por vãos partidos. Com pausa comum adicional, a guarda da ata volta a funcionar. Real 591, causa de pausa não confirmada, desconto indeterminado. **+0 linha.** `app/ponto/calculador/pausa_janela.py:84-92,132-135`.

**B3 — substituir** `return variacoes, atrasos, antecipadas` **por** `return variacoes, _unir(atrasos), _unir(antecipadas)`. Reutiliza a união existente, antes dos brutos e da cobertura. **+0 linha.** `app/ponto/calculador/pontualidade.py:71,128-129`, `app/ponto/calculador/pausa_janela.py:22-27`.

**B4 — retirar o retorno integral das linhas 90–93 e substituir as linhas 104–106 de `app/ponto/calculador/pontualidade.py` pelo trecho:**

```python
if causas or not rs or not pares:
    causa = tuple(dict.fromkeys(causas)) or ('sem par ou pausa julgada',)
    base = zeros if dia in ausencias_inteiras_por_dia else pendente
    resposta[dia] = base._replace(teto=None, causa=('ausência integral', *causa) if base is zeros else causa)
    continue
if dia in ausencias_inteiras_por_dia:
    resposta[dia] = zeros._replace(causa='ausência integral', teto=max(0, c.regua.previsto_min-real))
    continue
```

**+1 linha líquida.** No aberto, desconto zero, teto `None` e ambas as causas. No B15 fechado, permanece teto 30. `app/ponto/tests/test_o280_bateria_da_lei.py:6900-6903`.

### 3. O que entra e o que sai

| Alteração proposta | Linhas |
|---|---:|
| Eliminar a variável `dna` e usar `(cel.dna or {}).get('marcos')` diretamente, pois `cel.dna` já é lido anteriormente. `app/ponto/calculador/cadastro.py:72,86-88` | −1 produto |
| B2, inserir caso `B2 partido segunda pausa pendente`, real 591, aproveitando o verificador de pendência existente. `app/ponto/tests/test_o280_bateria_da_lei.py:6704-6710,6788-6789` | +1 teste |
| B3, acrescentar cenário, parcial, chamada e afirmação de brutos 480, cobertura 10, real 210, atraso 270 e teto 270. `app/ponto/tests/test_o280_bateria_da_lei.py:6873-6878` | +4 testes |
| B4, parametrizar B12/B13 com terceiro caso, ausência integral, teto `None`, desconto zero e ambas as causas. Duas linhas de tabela e uma de iteração das causas. `app/ponto/tests/test_o280_bateria_da_lei.py:6888-6893` | +3 testes |
| Eliminar `setUp` que apenas cria o apelido `self.porta`. Usar a função diretamente nos quatro sítios. `app/ponto/tests/test_o280_bateria_da_lei.py:6797-6798,6834-6836,6859` | −2 testes |
| Unificar as duas varreduras do selo. Preservar a exclusão antiga para o teste antigo e aplicar o teste de pontualidade a toda a árvore. São 15 adições contra as atuais 21, incluindo a prova de apelido e classificação. `app/ponto/tests/test_s5b_porta_unica.py:66-96` | −6 testes |

Não retiraria nenhum B01–B20. B02 e B06 têm gabarito de seis minutos em comum, mas provam respectivamente a régua padrão e a vigência da régua. `app/ponto/tests/test_o280_bateria_da_lei.py:6842,6854-6860`.

### 4. Conta contra a base

- **Produto:** 180 + 1 − 1 = **180/180**.
- **Teste:** 200 + 8 − 8 = **200/200**. [nao verificado]
- As três curas cabem. A cura do carregamento do juiz permanece na fila indicada no B1. Teto adicional para essa obra [nao verificado].
- Contagem projetada sobre o patch fornecido. A cópia está sem metadados Git, portanto identidade do commit, `numstat` final e execução dos REDs [nao verificado]. [nao verificado]

### 5. Fatia 6

- Reaplicar a guarda corrigida de `pausa_janela.py:84` na árvore da fatia 6 e rever os casos de turno partido com segunda pausa. Os 591 minutos de pares fechados continuam disponíveis, agora acompanhados da pendência.
- Se a fatia 6 consumir pontualidade, deve considerar teto `None` mesmo com desconto zero por ausência integral e os brutos unidos. `app/ponto/calculador/pontualidade.py:71,90-106`.
- Nenhuma alteração proposta em `dia_e_pares.py`. A construção efetiva da fatia 6 [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 08:40 · sessao 55e52c9c9d24 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: devolver à sessão o defeito da seleção após o swap real | onde: app/templates/colaboradores/vincular.html:146

Conferência pelo código da cópia e pelo patch fornecido. Hash independente, execução dos testes, mutantes e fotos [nao verificado]. [nao verificado]

**1. Aval, item por item**

- **1.1 Cumprido.** “bolinha azul com a inicial, nome em negrito 12, empresa pequena e cinza embaixo; so o nome pesa. O alfinete de quem tem local fica ao lado do nome, so o icone, sem a pilula.” `app/templates/colaboradores/partials/vinculo_row.html:10-21`, `app/templates/colaboradores/vincular.html:18-23`.
- **1.2 Cumprido.** “matricula em letra 11, cinza, sem negrito; posto em letra 12, sem negrito, com a praca pequena e cinza embaixo; Ok e App com a pilula pequena da Central, nas cores de hoje.” `app/templates/colaboradores/partials/vinculo_row.html:6-55`.
- **1.3 Cumprido.** “em cima o tipo e a pausa, ou o INT; embaixo o horario. O apelido, os dias da semana, o desenho do turno e a data de inicio vao para a dica do mouse, e continuam no painel.” Forma curta opcional e assinatura acompanhada. `app/core/templatetags/hasner_filters.py:77-109`, `app/core/juizes.py:1032`, `app/templates/colaboradores/partials/painel_vinculo.html:44`.
- **1.4 Em parte — bloqueio 1.** “A pessoa aberta fica com o fundo #eff6ff, tambem na linha par, e abre por mouse ou por teclado, com o foco no nome.” Estilo e abertura corretos. A marca desaparece após a conclusão do swap real. `app/templates/colaboradores/vincular.html:16-19,114-119,145-150`.
- **1.5 Cumprido no código.** “FICAM as seis colunas, a ordem delas, a ordenacao pelo titulo, as paginas de 25 e o clique. Texto que nao couber corta com reticencias e aparece inteiro na dica. Sai o vao branco entre o filtro e a tabela.” `app/templates/colaboradores/vincular.html:9-24,61-71`, `app/colaboradores/views.py:120`. Medidas reais [nao verificado].
- **1.6 Cumprido.** “A bolinha e a pilula pequena viram classe em app/static/css/hasner-ponto.css. A Central nao se toca aqui”. `app/static/css/hasner-ponto.css:483-490`, `app/templates/chamados/partials/_lista_resumo.html:65-75`.

**2. Ficha longa e escape**

Sim, pela comparação com o patch dado. Com `curta=False`, os retornos anteriores, inclusive `None`, exceção e `linha=True`, seguem pelo mesmo código. `app/core/templatetags/hasner_filters.py:77-120`.
Censo das 15 chamadas em templates:
- Padrão — `app/templates/escala/wizard_tipo_escala.html:56,61`, `app/templates/escala/_wizard_preview.html:4`, `app/templates/escala/minha_escala.html:24`.
- Catálogo — `app/templates/escala/_tipos_resultado.html:12,43`.
- Compacta anterior — `app/templates/core/gestao_campo.html:24`, `app/templates/ponto/_fech_linha.html:42`, `app/templates/folha/_gestao_colunas.html:38`.
- Painéis — `app/templates/colaboradores/partials/agenda_modal.html:25,154`, `app/templates/colaboradores/partials/painel_colaborador.html:73`, `app/templates/colaboradores/partials/painel_vinculo.html:44`, `app/templates/colaboradores/partials/painel_posto.html:58`.
- Curta nova — `app/templates/colaboradores/partials/vinculo_row.html:35`.
- Chamadas diretas em testes — `app/escala/tests/test_leitores_segundo_intervalo.py:234,242,243`, `app/colaboradores/tests/test_vincular_linha.py:111-118`.
- Corpo e `title` escapados por `format_html`, inclusive no fallback. `app/core/templatetags/hasner_filters.py:87-105`.

**3. Conteúdo da escala**

- Duas pausas completas, na ordem cadastrada, e INT preservado. `app/escala/models.py:328-345`, `app/core/templatetags/hasner_filters.py:93-105,198-202`.
- Intermitente aparece com horário vazio quando a definição é flexível, descrita na dica. Sem escala continua “A definir”. `app/escala/models.py:483-488,552-568`, `app/templates/colaboradores/partials/vinculo_row.html:31-36`.
- Falha das partes conserva o texto anterior escapado, inteiro na dica. A falha fica sem indicação explícita, conforme o fallback existente. `app/core/templatetags/hasner_filters.py:83-91`.
- Textos longos permanecem inteiros nos atributos `title`. `app/templates/colaboradores/partials/vinculo_row.html:14-28`, `app/core/templatetags/hasner_filters.py:102-105`.

**4. Gestos** — Nome, linha, alfinete e pílula chegam ao único `onclick` do `tr`. Enter e Espaço acionam o botão nativo `type="button"`, fora do formulário. Uma abertura, um pedido por gesto. `app/templates/colaboradores/partials/vinculo_row.html:2-21`, `app/templates/colaboradores/vincular.html:37-42,114-126`.

**5. Seleção — bloqueio 1.** A especificidade da regra azul vence linha par e hover, preservando a tarja. Entretanto, o HTMX restaura a classe recebida do servidor durante o settle, depois do `afterSwap`, apagando `ativo`. A resposta de posto, inclusive recusado, e a de escala usam a mesma linha sem `ativo`. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/colaboradores/partials/vinculo_row.html:3`, `app/colaboradores/views.py:453-463,496-497`. A entrega obrigatória L-6 fica incompleta pelo `CLAUDE.md:167-169`.
**Fila 1.** Se a resposta de A chega com B selecionado, a busca pelo ID atual aponta para B. Permanece a corrida anterior entre respostas de carregamento do painel, que aplicam HTML independentemente do CID atual. `app/templates/colaboradores/vincular.html:122-148`. Ocorrência real [nao verificado].

**6. Página antiga.** Abre, ordena e grava pelo contrato preservado de ID, células e `onclick`. `app/templates/colaboradores/partials/vinculo_row.html:2-49`, `app/templates/colaboradores/partials/painel_vinculo.html:127-154`.
**Fila 2.** A página antiga carece do CSS local novo. Aparência e rolagem após receber a linha nova [nao verificado].

**7. Ordenação e largura.** As seis expressões `data-value` são literalmente iguais às do patch anterior. O motor continua lendo essas chaves, ajustando larguras e restaurando preferências. Os 34% são a largura inicial nova da escala. `app/templates/colaboradores/partials/vinculo_row.html:6-49`, `app/static/js/hasner-table.js:35-42,88-111,131-218`, `app/templates/colaboradores/vincular.html:66`.

**8. Caixa relativa.** Contém o posicionamento do `sr-only`. O cabeçalho continua sticky no mesmo ancestral rolável, a régua é relativa ao `th`, os menus mantêm seus próprios contextos e o aviso está ancorado em `.vinc-topo`. Nenhuma outra tela usa `vinc-table-wrap`. `app/static/css/hasner-ponto.css:453-455,515`, `app/templates/base.html:27-79`, `app/templates/colaboradores/vincular.html:9-12,60`. Resultado visual [nao verificado].

**9. Acessibilidade.** Nome acessível derivado do conteúdo, foco visível e um botão por linha na ordem do DOM. Inicial e ícones decorativos ocultos do leitor. Alfinete identificado. `app/templates/colaboradores/partials/vinculo_row.html:10-21,40-51`, `app/templates/colaboradores/vincular.html:19`.
**Fila 3.** Cinza `#94a3b8` sobre `#eff6ff` tem contraste calculado de 2,36:1. É a cor do modelo avalado, mas insuficiente para texto pequeno. Dicas e estado de seleção também merecem conferência por teclado e leitor. `app/templates/colaboradores/vincular.html:16,23`, `app/templates/chamados/partials/_lista_resumo.html:66`.

**10. Testes.** O patch acrescenta as provas sem reduzir as anteriores. `app/core/tests/test_modelo_da_casa.py:89-100`.
**Fila 4.** Repor `htmx-request` a cada 50 ms comprova apenas que o aviso fica opaco sob a classe forçada. Enfraquece a observação da persistência da classe e não comprova o aviso durante um pedido real. `app/colaboradores/tests/test_vincular_linha.py:57-69`.
**Fila 5.** A prova do swap usa `outerHTML` e evento sintético, sem settle. A medida `cabe` verifica apenas a escala de uma pausa. O mouse testa a matrícula, sem provar separadamente nome, pino e pílula. `app/colaboradores/tests/test_vincular_linha.py:62,83-93`. Mordida dos nove mutantes [nao verificado].

**11. Proibido e teto — pelo patch fornecido**

- Gravações, recusas e perguntas do painel preservadas. `app/colaboradores/views.py:397-497`.
- Escala, posto e folga reais sem alteração no patch. Dados de produção [nao verificado].
- Aparência de outras telas preservada pelos seletores exclusivos e pela ficha longa. `app/static/css/hasner-ponto.css:483-490`, `app/core/templatetags/hasner_filters.py:106-120`.
- Gaveta, atualização por trás dela e peças 2/3 não introduzidas. `app/templates/colaboradores/vincular.html:37-42,77-81`.
- Nenhuma alteração em `ponto/`, `folha/`, migrations, JS, service worker ou base consta do patch. Comparação independente [nao verificado].
- Teto respeitado pela recontagem do patch, **66/90 linhas de produto e 126/130 de teste**. `app/colaboradores/tests/test_vincular_linha.py:118`, `app/core/tests/test_modelo_da_casa.py:89-97`.

## 31/12 08:39 · sessao fe5ea64330fd · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: suíte, mutantes e APROVA-DIFF pelo Code | onde: app/chamados/services/fio.py:453

- **K-1.** Teto de 1.238 para 100 consultas, ante as 88 informadas no anexo. Folga de 12. `app/chamados/tests/test_selo_teto_modal.py:188`
- **K-2.** Dublês completados, com todas as afirmações preservadas. `app/folha/tests/test_os6_botao_do_dia_c2.py:158`
- **K-3.** Duas leituras cruas eliminadas. Batidas futuras consultadas em lote; a projeção existente do C6 preserva a seleção da consulta avulsa. ALLOWLIST dispensada. `app/chamados/services/fio.py:453–467`

**Nomes conferidos no caminho do modal:** `PerguntaDisputa.objects.only`, `Prefetch`, `prefetch_related_objects`, `timezone.now`, `explicador.carga_batidas_do_explicador`, `followups.all` e os argumentos adicionais dos leitores de explicação e regularização. `app/chamados/services/fio.py:645–790`

**Mutantes para a sessão:**
- Restaurar `TETO = 1238` — reproduz o RED de `test_selo_teto_modal.py:155`.
- Retirar o dublê `PerguntaDisputa` — reproduz o NameError de `fio.py:645`.
- Restaurar qualquer comparação crua removida — reproduz o RED de `test_contract_leitores_vitalidade.py:364`.

**Teto respeitado:** produto 4/4, testes 10/20 linhas acrescentadas. `git diff --numstat HEAD` e `git diff --check HEAD` conferidos. [nao verificado]

Suíte, mutantes e medição após o diff [nao verificado]. [nao verificado]

## 31/12 08:39 · sessao 067a69c8336b · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs, mutantes e suíte, seguido da verificação opus | onde: app/ponto/calculador/intrajornada.py:50

Construção entregue na cópia de O280, com os quatro arquivos autorizados.

**Caso de origem:** os testes estabelecem trabalho de 540 minutos, devido de 60, gozado de zero, indenização de 60 e devolução de 60 ao limite da HE. A fronteira de 50 minutos e a de 49min59s também estão cobertas. Execução [nao verificado]. `test_v3_intrajornada_julgada.py:64,75-76`. [nao verificado]

## Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| [intrajornada.py](app/ponto/calculador/intrajornada.py) | 90 |
| [diff_calculador.py](app/ponto/management/commands/diff_calculador.py) | 3 |
| **Produto** | **93/93** |
| [test_v3_intrajornada_julgada.py](app/ponto/tests/test_v3_intrajornada_julgada.py) | 163 |
| [test_s5b_porta_unica.py](app/ponto/tests/test_s5b_porta_unica.py) | 1 |
| **Testes** | **164/164** | [nao verificado]

Contagem por `git diff --numstat HEAD`, complementada pelo `--no-index` para os dois arquivos novos.

## I-1 a I-12

Referências abreviadas nesta entrega.

- **I** — `app/ponto/calculador/intrajornada.py`
- **T** — `app/ponto/tests/test_v3_intrajornada_julgada.py`
- **D** — `app/ponto/management/commands/diff_calculador.py`
- **S** — `app/ponto/tests/test_s5b_porta_unica.py`

| Decisão | Construção |
|---|---|
| I-1 | Porta exclusiva em I:50, chamada por D:92-93. |
| I-2 | Piso pela duração autorizada, em segundos, combinado com o cadastro. I:25-35. |
| I-3 | Agrupamento pela identidade julgada. Bloco único usa sua entrada. Identidade ausente gera dúvida. I:17-18,56-61. |
| I-4 | Tolerância diária conjunta, superior a 600 segundos. I:75-85. |
| I-5 | Leitura da marca indenizável, da pré-assinalação e da pausa batida. I:37-45. |
| I-6 | Devolução limitada ao intervalo retirado do previsto. I:47,85. |
| I-7 | Último período identificado e tratamento de SDF comprovado. I:14,39-43. |
| I-8 | Cadastro atribuído por jornada e propagação da incompletude. I:19-24,70-89. |
| I-9 | Causas escritas, valores indeterminados e trabalho comprovado conservado. I:13-24,62-69. |
| I-10 | As lacunas de alimentação são explicitadas em I:17-20,30-31,39-40. |
| I-11 | Selo estendido, incluindo aliases e chamadas internas ao calculador. S:77-95. |
| I-12 | Reuso de `piso_intervalo_art71` e do limite existente de par relâmpago. I:4-5,27,65. |

## REDs entregues

O motivo esperado do vermelho na BASE é a ausência da porta importada em T:9. A execução cabe ao Code. [nao verificado]

| Casos | Resposta escrita pela regra | Teste | [nao verificado]
|---|---|---|
| B01–B04 | Devido de 0, 15, 60 e 60 minutos, respectivamente. | T:47 |
| B05 | Trabalho 480, indenização zero. | T:61 |
| B06 | Trabalho 540, indenização e devolução 60. | T:64 |
| B07 e marcada com batida | Trabalho 520, indenização 40 em ambos. | T:65-66 |
| B08 | Supressão 10, indenização zero. | T:73 |
| B09 | Indenização 11, atribuída ao período após 14h24. | T:74,83 |
| B10 | Indenização de 10min01s. | T:76 |
| B11 | Trabalho 270, indenização zero. | T:85 |
| B12 | Devido 15, gozado 30, indenização zero. | T:88-89 |
| B13 | Trabalho 780, parcela normal zero, total indeterminado. | T:91-99 |
| B14 | Indenização 11 com dois cadastros comprovados. Sem atribuição, dúvida. | T:100-112 |
| B15 | Devido 30 em jornadas independentes e 60 na mesma jornada. | T:114 |
| B16 | Trabalho 420, indenização zero na virada do ano. | T:126-128 |
| B17 | Indenizações 0 e 15 nos respectivos dias, respeitando a vigência. | T:129-133 |
| B18 | Trabalho 500, indenização indeterminada. | T:135-140 |
| B19 | Trabalho 540, indenização 60. | T:141-142 |
| B20 | Trabalho 780, indenização 60, devolução zero. | T:143-144 |
| Par relâmpago | Trabalho 6, indenização indeterminada. | T:145-148 |
| SDF | Zero quando comprovado, dúvida sem cadastro. | T:150-154 |
| Propriedades | Repetição, soma das parcelas, limites e zero consultas adicionais para 1 e 30 pessoas. | T:155-163 |

## Dez defeitos para plantar

Mutantes descritos para execução pelo verificador. Nenhum resultado de mutação foi certificado nesta sessão. [nao verificado]

| Nº | Trecho literal | Troca do mutante | RED que deve cair |
|---|---|---|---|
| 1 | `piso = piso_intervalo_art71(segundos/60)` — I:27 | Aplicar o piso somente quando `segundos > 21600`. | B02, T:47 |
| 2 | `devido = max(piso, c.regua.intra_cadastrada_min)` — I:34 | Substituir o termo cadastral por `c.regua.intra_cadastrada_min or 60`. | B01/B02, T:49-50 |
| 3 | `trabalho = sum(r.minutos_trabalho for r in rs)` — I:13 | Descontar `devido` do trabalho quando marcada e sem pausa batida. | B06, T:64 |
| 4 | `if fatos.sdf or (not marcada ...` — I:41 | Retirar a isenção da pré-assinalada confirmada. | B05, T:63 |
| 5 | `if fatos.sdf or (not marcada ...` — I:41 | Eximir toda escala com `not marcada`, inclusive com batida. | B07, T:65 |
| 6 | `suprimido = max(0, devido*60-gozo)` — I:35 | Dividir o devido entre as pausas e tolerar separadamente cada déficit de até 600 segundos. | B09, T:74 |
| 7 | `devido*60-gozo` — I:35 | Trocar `gozo` por `round(gozo/60)*60`. | B10, T:76 |
| 8 | `valores = [sum(getattr(p, k) for p in partes)` — I:86 | Inserir `partes = partes[:1]` antes da agregação. | B13, T:98 |
| 9 | `cadastros_por_jornada.get((dia, identidade))` — I:72 | Reutilizar o primeiro cadastro nas demais jornadas com atribuição. Para a variante entre datas, reutilizar o primeiro cadastro diário em I:70. | B14, T:104, e B17, T:133 |
| 10 | `devolucao=min(indenizado, teto)` — I:85 | Trocar por `devolucao=indenizado`. | B20, T:144 |

Mutantes complementares para as demais guardas.

- Trocar `total > 600` por `total >= 600` em I:84. B08 deve cair, T:73.
- Usar o bruto incluindo a pausa na escolha do piso em I:27. B12 deve cair, T:89.
- Trocar `max` por `min` na escolha do período em I:14. B09 deve cair, T:83.
- Retirar a parcela escalar da pausa por duração em I:26. B16 deve cair, T:128.
- Retirar a exigência de ajuste comprovado em I:29-33. B14 deve cair, T:106-109.
- Retirar a guarda de SDF em I:39-43. O caso SDF deve cair, T:153-154.
- Retirar a propagação de causas em I:23-24. B18 deve cair, T:139.
- Introduzir uma consulta ORM na composição. A propriedade em T:157 deve cair.
- Invocar a nova porta na versão lateral por apelido de importação. O selo em S:87-95 deve cair.

## Lacunas que permanecem

- **Identidade em dias com vários blocos.** O juiz publica a identidade, porém `DiaEPares` ainda a descarta. A conta aceita identidades fornecidas explicitamente e declara dúvida quando faltam. `app/ponto/calculador/dia_e_pares.py:49`, I:60.
- **Dia misto e dois vínculos na mesma data.** B13 e B14 provam as parcelas com atribuição fornecida nos testes. Na alimentação real, o cadastro continua respondendo por dia. O fechamento completo fica para as fatias 8 e 11. `app/ponto/calculador/cadastro.py:40-48`, T:91-112.
- **SDF.** O cadastro específico ainda falta. Nas empresas CCT sem essa informação, a indenização sai indeterminada. `app/docs/BACKLOG.md:2980`, I:39-40,71-73.
- **Ajuste individual.** A existência do mínimo convencional reduzido precisa vir acompanhada da comprovação do ajuste. Sem essa comprovação, há dúvida expressa. I:28-33.

**LEI-AKITA:** origem=app/ponto/calculador/intrajornada.py, testemunha=o dia, a pausa e o cadastro julgados, RED=test_v3_intrajornada_julgada, quem-mais-le=diff_calculador.py:92, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0.**

Suíte, REDs executados, mutantes executados e impacto em produção [nao verificado]. A certificação permanece com o Code e o opus verificador. [nao verificado]

## 31/12 08:34 · sessao 6ea8203d2008 · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e suite | onde: app/templates/colaboradores/vincular.html:12

- V-1: `position:relative` aplicado à caixa da tabela. [nao verificado]
- V-2 a V-4: medida da página nas duas larguras, espera de até 5 segundos e diagnóstico por medida (`app/colaboradores/tests/test_vincular_linha.py:50`).
- Mutante: remover `position:relative`. Esperado: falha na medida `pagina` (`app/colaboradores/tests/test_vincular_linha.py:69`).
- Teto: produto **1/2**, teste **3/4**. `git diff --check` limpo. [nao verificado]
- RED escrito antes da cura. Execução e certificação pela sessão [nao verificado].

LEI-AKITA: origem=app/templates/colaboradores/vincular.html:12, testemunha=.vinc-table-wrap, RED=app/colaboradores/tests/test_vincular_linha.py:69, quem-mais-le=só esta tela, juizes novos=0, padrao=n/a (medida).

## 31/12 08:34 · sessao 40db232db745 · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir carga em lote, conservação das pausas, cobertura das pontas e propagação da dúvida | onde: app/ponto/calculador/dia_e_pares.py:104

### Bloqueios — CLAUDE.md:166-171

1. **Consultas crescem por pessoa e dia.** A certeza da escala consulta novamente o vínculo e carrega assinaturas por colaborador. O teste substitui essa autoridade por um mock. A propriedade obrigatória do lote não foi cumprida. `app/escala/services/escala_certa.py:31-47`, `app/ponto/tests/test_o280_bateria_da_lei.py:6625`
2. **Regressão da fatia 3.** Cadastro 08h–22h, vão partido 12h–16h e segunda pausa 18h–19h. Pares 08h09–12h e 16h–22h, sem confirmação da segunda pausa. A guarda nova pula toda a verificação de pausa. Publica 591 minutos reais e desconto zero, embora a segunda pausa esteja indeterminada. `app/ponto/calculador/pausa_janela.py:82-92,132-135`
3. **Cobertura repetida.** Cadastro partido 08h–12h/15h–19h, pares julgados 15h10–15h40 e 16h–19h. Surgem pontas de atraso 08h–15h10 e 15h–16h. Uma parcial 15h–15h10 cobre os mesmos dez minutos duas vezes. A união protege os períodos de abono, mas não as pontas sobrepostas. `app/ponto/calculador/pontualidade.py:46-75,80-81,129`
4. **Dúvida escondida pela ausência integral.** Com ausência integral, previsto 480, 240 fechados e outra entrada aberta, a resposta publica teto 240 e causa exclusivamente de ausência integral. A dispensa do desconto é determinada, a parcela descoberta permanece incerta. O retorno antecede a guarda do aberto. `app/ponto/calculador/pontualidade.py:87-105`

### 1. Seis contas pela regra

Cadastro de referência com 480 minutos previstos e tolerância 5/10. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:3636`

| Caso | Conta manual | Resposta por leitura do código |
|---|---|---|
| Atraso 5min59s | 359/60 = 5,9833 min | Atraso integral de aproximadamente 5,9833. `pontualidade.py:42-43,123-140` |
| Entrada +6, saída −5 | 6+5=11, teto 11 | Atraso 6, antecipada 5. `pontualidade.py:123-140` |
| 11 numa ponta | 11 excede ambos os limites | Desconto integral de 11. `pontualidade.py:123-140` |
| Par repetido, atraso 9 | 231+210=441, teto 39 | Atraso 9, antecipada zero. `pausa_janela.py:100`, `pontualidade.py:86,94,136` |
| Abono com período e crédito solto | A25−15−8=2. S40−30=10 | Atraso 2, antecipada 10. `pontualidade.py:128-142` |
| Entrada 20 antes, saída normal | Real 500, trabalho 480, fora 20, teto zero | Atraso e antecipada zero. `pausa_janela.py:115-126`, `pontualidade.py:136` |

### 2–6. Fronteiras da conta

- **Tolerância.** Zero, `None` e vazio usam 5/10. Maior, como 8/12, vale integralmente. Um positivo inferior ao piso também seria usado pelo cálculo, mas a porta de cadastro o rejeita. `pontualidade.py:123`, `app/core/models.py:84-87`, `app/core/views_config.py:319-339`
- **Folga incerta.** Conserva os 240 minutos do exemplo, base HE zero com causa `escala incerta`, desconto indeterminado. O 100% ainda não é calculado por esta porta. `pausa_janela.py:63,73-74,114-126`, `pontualidade.py:86-105`
- **Virada.** A entrada continua no trabalho do turno que cruza. No caso 08, real 540, publicado 520 e fora 20. O teto usa diretamente 540. A nova guarda das pausas, entretanto, cria o bloqueio 2. `pausa_janela.py:84,118-126,143-147`, `pontualidade.py:136` [nao verificado]
- **Aberto, relâmpago e L-084.** As situações reconhecidas produzem desconto `None` com causa. Há as exceções dos bloqueios 2 e 4. `pontualidade.py:87-105`
- **Dia misto.** O caso testado fica pendente. A classificação continua diária, e dois blocos internos ao envelope de um turno partido podem passar pela guarda sem atribuição individual comprovada. `diff_calculador.py:82`, `pontualidade.py:114-117`
- **Créditos.** Dois créditos soltos de 3 e 5 somam 8 e abatem até o atraso residual. Abono que atravessa o marco cobre somente a interseção com a ponta. A exceção de sobreposição está no bloqueio 3. `pontualidade.py:31-37,74-75,141`, `app/ponto/services/credito_parcial.py:86-97`
- **Ausência integral com dia fechado.** Real 450, desconto zero, parcela descoberta 30, conforme a regra. `app/docs/CORTES.md:890`, `pontualidade.py:90-93`

### 7. Consultas e alcance

Cadastro tem prova escrita de seis consultas, pares de sete, créditos de duas e cálculo puro de zero. A classificação real introduz o crescimento apontado no bloqueio 1. `app/ponto/tests/test_v3_cadastro_por_dia.py:130-131`, `app/ponto/tests/test_o280_bateria_da_lei.py:6619,6641,6833`

A porta nova tem chamador exclusivo no ramo de comparação. A lavratura lateral continua usando `insumos_do_calculador` e `rubricas_por_dia`, sem campo novo. Folha, tela, PDF e TXT têm impacto estático zero pelo caminho novo. Impacto executado [nao verificado]. `diff_calculador.py:78-94`, `app/ponto/services/fechamento.py:1525-1554`

### 8. Decisões

| Decisão | Veredito |
|---|---|
| P-1 | Cumprida. `diff_calculador.py:80-94` |
| P-2 | Cumprida para cadastro válido. `pontualidade.py:123-128` |
| P-3 | Parcial, pela geometria do bloqueio 3. `pontualidade.py:46-71` |
| P-4 | Não cumprida integralmente, bloqueio 3. `pontualidade.py:74-75,129` |
| P-5 | Parcial, bloqueio 2. `pausa_janela.py:82-92,118-126` |
| P-6 | Classificação repassada, carga em lote incompleta. `dia_e_pares.py:102-105` |
| P-7 | Não cumprida integralmente, bloqueios 2 e 4. `pontualidade.py:90-105` |
| P-8 | Cumprida. `app/ponto/services/credito_parcial.py:86-97` |
| P-9 | Autoridades existentes reutilizadas. A classificação por bloco continua sem autoridade suficiente. `pontualidade.py:46-71,114-117` |
| P-10 | Parcial. Guarda geométrica insuficiente para certificar todo dia misto. `pontualidade.py:114-117` |
| P-11 | Cumprida nos gabaritos escritos B07, B14 e B15. `test_o280_bateria_da_lei.py:6861,6894,6900` |
| P-12 | Cumprida para chamadas diretas e apelidos de importação. `test_s5b_porta_unica.py:38-44,76-95` |

**Proibido do aval:** v2, fechamento, espelho e folha ausentes do diff fornecido; troca de pagador e gravação em competência entregue ausentes da porta nova; DIA e fatia 8 ausentes do diff; sem exceção por pessoa, nome de colaborador, CPF ou migration introduzidos. Lei nova não identificada, ressalvados os defeitos acima. `diff_calculador.py:67-94`. Identidade Git e impacto efetivo [nao verificado].

### 9. Provas

Gabaritos B01–B20 literais, com propriedades de idempotência, soma e independência de outro dia. Caso 08 corrigido pela L-097, com afirmação adicional dos 540 reais e 20 fora. Selo alcança inclusive o calculador antigo e `from ... import ... as ...`. `test_o280_bateria_da_lei.py:6664,6772,6830-6921`, `test_s5b_porta_unica.py:76-95`

Tetos declarados no anexo de 180/180 e 200/200. RED executados, dez mutantes, suíte inteira e prova do dinheiro [nao verificado]. [nao verificado]

### Fila

1. Cobrir tolerância positiva inferior ao piso em cadastro legado. `pontualidade.py:123`
2. Completar prova da recusa vencida pelo carregador real, pendente do laudo da fatia 3. `dia_e_pares.py:85-93`
3. Acrescentar fronteiras de segundos, abono atravessando marco e duas parciais sem período aos testes. `test_o280_bateria_da_lei.py:6839-6878` [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:29 · sessao 8c7b310404e5 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: vermelho | bloqueia 7 | fila 1 | proximo: corrigir a lista e o AVISO AO RONALD | onde: app/chamados/management/commands/validar_classe_a.py:124

**A conta fecha. A conclusão sobre pagamento precisa mudar.** As referências aos anexos usam a numeração reconstruída do texto fornecido, pois os arquivos físicos estão ausentes [nao verificado].

**1. A conta**

- 35 fichas, sendo 22 com recálculo, 9 integralmente curadas e 4 duplicadas. Conferi os identificadores e suas multiplicidades. São 52 registros históricos mais dois achados AP28 e um FE08. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:11-12`, `x_1_lista.md:81-83`.
- As cinco seções somam 5 + 13 + 16 + 14 + 7 = **55**. Nenhuma ficha histórica falta. FE08 e IN08 têm destinos mistos. `x_1_lista.md:12-78`.

**2. Os sete bloqueios e suas correções**

1. **NC4 1/3 paga.** O comando manual pode materializar batidas, recalcular o fechamento e alterar minutos que chegam ao TXT. A ausência de cron não elimina esse caminho. Correção do resumo: «Existe um lugar divergente com efeito financeiro possível, NC4 1/3. Alteração efetiva em produção não medida». `app/chamados/management/commands/validar_classe_a.py:124-133`, `app/chamados/services/validacao.py:858-890`, `app/ponto/services/fechamento.py:1424-1449,2413-2435`, `app/folha/export.py:915-938`.
2. **NK25 tem alcance maior.** Aparece também na prévia de rescisão que oferece Gerar TXT. A descrição errada não altera automaticamente as linhas monetárias. Correção: «Descrição ambígua de rubrica sem associação inequívoca, no PDF e na prévia da rescisão. Sonda sem TXT utilizável. Prévias não medidas». `app/folha/rubricas.py:11-14`, `app/folha/pdf_export.py:86-125`, `app/folha/views_rescisao.py:161-180`, `app/folha/services/rescisao_emissao.py:94-105`.
3. **Zero não demonstra ausência de holerites publicados.** HL27, HL31 e HL07 medem conjuntos específicos de titulares. Todos os documentos assinados também poderiam produzir zero. Retirar «nenhum holerite no ar» e «última comp com holerite no ar». `app/holerite/matriz.py:154-160`, `app/holerite/views.py:1491-1508`, `x_5_contas.txt:3-11,35-43`.
4. **HL31 afirma conhecer registros de acesso.** O dado fornecido não contém esses registros. Correção: «CSV sem botão localizado na cópia. Frequência de acesso [nao verificado]». `app/holerite/urls.py:26-27`, `app/holerite/views.py:1077-1100`.
5. **Duplicados com coordenadas antigas.** CO18 e CO48 apontam para linhas deslocadas. Atualizar os recálculos de VT para `app/inteligencia/views.py:168,475` e a função de referência para `app/colaboradores/models.py:980-985`. Descrever os sete registros como duplicidades de perguntas herdadas do censo.
6. **Competência da sonda.** Os recortes foram fixados de 21 a 20, enquanto a competência real pode variar por empresa. Acrescentar essa ressalva aos números de NC4 e AP20. Configuração produtiva [nao verificado]. `app/ponto/janelas.py:22-32,48-75`.
7. **Faltam campos exigidos pelo aval.** A lista deve identificar expressamente o juiz e o caso de divergência de cada lugar ainda aberto. Preencher esses campos pelas leituras anteriores e incluir a coordenada de NK30. `x_6_aval.txt:7-9`, `app/ponto/services/fechamento.py:991-994`.

**3. Restante da amostra no código**

- NC4 2/3 correto. Escolhe o lote por outra ordem, mas a porta recompõe a seleção antes da confirmação. `mensageria/nucleo/ferramentas.py:198-218`, `app/core/views_ia.py:137-162,195-200`.
- NC4 3/3 correto. O dado enviado ao chat conta todos os elegíveis, enquanto o lote tem teto de 200. Mensagens efetivamente vistas [nao verificado]. `mensageria/nucleo/ferramentas.py:1533-1545`, `app/chamados/services/validacao.py:1580-1608`.
- HL27 correto. O botão começa desabilitado e o servidor aceita entrega previamente comprovada. A ciência protege a assinatura do documento. Efeito em valores do TXT [nao verificado]. `app/templates/holerite/meus.html:22-55`, `app/holerite/views.py:1491-1554,1169-1183`.
- HL31 correto quanto ao destino. O CSV compara um estado literal com o nome de um grupo de estados. Consumo financeiro externo [nao verificado]. `app/holerite/views.py:1079-1100`, `app/holerite/matriz.py:379-380`.
- **FE09 tem risco financeiro não medido.** O cancelamento concorrente pode devolver saldo, rejeitar ausências, invalidar fechamento e retirar retenção do TXT. Manter como divergência latente e explicitar esse efeito. `app/ferias/services.py:695-706,724-746`, `app/ponto/services/ausencia.py:1782-1799`, `app/folha/export.py:1076-1087`.
- HL07, ambos corretos. A matriz considera qualquer recibo sem assinatura. Gaveta e barra usam o primeiro recibo. `app/holerite/matriz.py:154-160,262-265`, `app/holerite/views.py:299-307`.
- H15, ambos corretos. Repetem exatamente os minutos fixos anteriores e posteriores da escala ao gerar a célula. `app/ponto/management/commands/gerar_celulas.py:128-131`, `app/escala/models.py:376-390`.
- IN08, destinos amostrados corretos para a mesma fotografia e recorte. **Fila 1:** ampliar a descrição do painel e PDF para os demais indicadores de jornada agregados ali. `app/inteligencia/views.py:132-142,403-428,536-553`.
- NK28 curado confirmado. Consulta a autoridade do estado vigente da porta. `app/folha/porta_export.py:1377-1443`.
- PA03, ambos curados quanto ao recálculo. Os universos são distintos e usam a mesma autoridade do devido. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`, `app/escala/folgas.py:1004-1058`, `app/ponto/services/fechamento.py:654-679`.

**4. A ordem do aval**

NC4 1/3 pertence ao primeiro grupo, mesmo sendo manual. Os cinco lugares com divergência medida permanecem os mesmos. Minha ordem proposta é NC4 1/3, HL31, HL27, NC4 3/3 e NC4 2/3. O aval não fixa desempate dentro do grupo informativo. `x_6_aval.txt:9`, `x_5_contas.txt:19-24,35-38`.

**5. Contas de produção**

Todos os números de incidência transcritos conferem com x_5. NC4 mede pessoas e dias divergentes, não minutos alterados. NK31 tem conjuntos de resposta vazios e IN07 não teve linhas ativas abrangidas. Nenhum desses zeros comprova equivalência geral. `x_5_contas.txt:3-29,35-44`.

**6. Proibido**

Não encontrei nome de colaborador, CPF, conserto executado, lei nova ou juiz novo na lista fornecida. `x_1_lista.md:3-83`. Esta conferência permaneceu em leitura exclusiva.

_2485 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
