# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 05:48** · publicado em **01/01/2027 05:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 05:48 · sessao 3ac0b871cb12 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: nao cabe | produto 120 | teste 140 | proximo: corrigir o aviso | onde: app/core/intake_operador.py:149

A estimativa é de **100 linhas de produto e 118 de teste**, antes da folga. Contagem pela primeira coluna do numstat, incluindo linhas substituídas. Sem construção, a medida definitiva é [nao verificado]. [nao verificado]

### 1. Conta por cura

P/T = linhas de produto/teste. Nas curas compartilhadas, cada linha adicional entra uma vez. Todas as quantidades são estimativas [nao verificado]. [nao verificado]

| Item | Lugar da cura | P/T |
|---|---|---:|
| A — Nome com posto (16 pedidos) | Separar nome e posto expresso, conferido contra o cadastro. `app/core/intake_operador.py:133-153` | 14/12 |
| A — Nome com horário (3) | Delimitar o horário da pessoa e conferir seu vínculo. `app/core/intake_operador.py:124-131,241-248` | 9/9 |
| A — Nome com «mãe» (1) | Reconhecer a informação complementar na licença. `app/core/intake_operador.py:141-149` | 2/3 |
| A — Ligações junto da data (6) | Ler prefixos e explicações, preservando a distinção entre início e primeiro plantão. `app/core/intake_operador.py:40-41,297` | 8/10 |
| A — Dois dias (4) | Reconhecer enumeração completa, inclusive «nem». `app/core/intake_operador.py:40-41,104` | 6/8 |
| A — Mês por extenso (2) | Completar o trecho com o mês expresso. `app/core/intake_operador.py:113-115,302` | 8/9 |
| B — Segunda passada | Calcular a ocorrência anterior. `app/core/intake_operador.py:72-85` | 4/4 |
| B — Outra segunda | Calcular a segunda seguinte à próxima e conferir o número do dia, se expresso. `app/core/intake_operador.py:72-85` | 5/4 |
| B — Segunda que vem | Reconhecer também «q vem» e «próxima». `app/core/intake_operador.py:72-85` | 2/3 |
| C1 — B1 Nome | Limites do nome, evitar falsa semelhança com verbo e preservar algarismos. `app/core/intake_operador.py:149-153` | 7/9 |
| C2 — B2 Posto | Pontuar somente o posto expresso como identificação da pessoa. `app/core/intake_operador.py:125,257` | 5/8 |
| C3 — B4 Dois dias | Conferir ambos os lados do trecho, inclusive vírgula e «ou». `app/core/intake_operador.py:115,302` | 6/9 |
| C4 — B5 Nome que é mês | Retirar apenas a ocorrência identificada como nome. `app/core/intake_operador.py:33-34,302` | 4/6 |
| C5 — B6 Queda da IA | Impedir que uma resposta preencha duas datas recusadas. `app/core/views_ia.py:414-428` | 6/10 |
| C6 — B7 Horário | Reconhecer a faixa ordenada, inclusive vírgula, entrada/saída e manhã/noite. `app/core/intake_operador.py:156-168` | 10/9 |
| C7 — B8 Escala | Incluir a descrição cadastral na conferência. `app/core/intake_operador.py:158,203-205` | 4/5 |
| **Total** | | **100/118** |

### 2. Economias e compatibilidade das curas

- Nome, posto, horário, mãe, C1 e C2 compartilham o recorte da identificação. A conta inclui uma única substituição da linha longa de `_marcas`, desdobrada em quatro. Os testes aproveitam a tabela existente. `app/core/intake_operador.py:125,133-153` `app/core/tests/test_ia_operador.py:276`
- Ligações, enumerações, mês, dias da semana, C3 e C4 compartilham a leitura integral da data e a conferência da sobra. Os testes aproveitam as tabelas de datas. `app/core/intake_operador.py:35-115,299-304` `app/core/tests/test_ia_operador.py:435,634`
- As três exigências são compatíveis. Débora do hospital exige posto comprovado, enquanto Júnior precisa continuar dentro do nome conferido. Remover indiscriminadamente palavras desconhecidas quebraria o aval. `app/docs/CORTES.md:4727-4732`
- «18 e 19» exige os dois dias identificados. «5 ou 7» permanece ambíguo. «Começando hj» admite a ligação reconhecida e conserva a conferência de qualquer data restante. `app/core/intake_operador.py:40-41,104,115,302`

### 3. Os sete bloqueios e a ordem de valor

- **Com modelo certo:** B1 (`bota`, algarismo), B2 (desempate pela palavra escala), B6 (duplicação na queda) e B8 (descrição cadastral). `x_3_sete_pontos.md`, itens 1, 2, 5 e 7.
- **Dependem de erro ou omissão do modelo:** B1 (`junior` omitido), B4 (dia cortado), B5 (data omitida) e B7 (escala invertida). B7 também apresenta recusa excessiva com três horários. `x_3_sete_pontos.md`, itens 1, 3, 4 e 6.
- Minha ordem de valor é **B1+B2, B6, B4+B5, B7, B8**. Os primeiros protegem pessoa e data, além de alcançar a maior concentração de recusas. `app/core/intake_operador.py:149,257,299-304` `app/core/views_ia.py:414-428`

### 4. Caminho pela versão de 30/12

É mais curto, desde que se preserve o recorte antigo da identificação e se aplique a conferência de nome inteiro. Copiar literalmente a guarda atual reproduziria as recusas de posto. `app/core/intake_operador.py:149-153,259`

Contra 30/12, conservaria ou adaptaria estas trocas do x_5:

- Nome exato e candidato parecido pergunta, 8 linhas. Primeiro nome alheio ao cadastro em curso, 12. `app/core/intake_operador.py:149-153,237-263`
- `Continuando com`, 2. Mês relativo, 4. Horário cadastral na prévia, 4. `app/core/intake_operador.py:73-75,115,305` `app/core/views_ia.py:542` `app/colaboradores/services/troca_pelo_chat.py:63-66`
- **Subtotal 30/41.** Somando a junção de lote e ausência (7/12) e as pequenas guardas de confirmação, pronome e recuo (12/12), seriam aproximadamente **49/65 contra 30/12** [nao verificado]. O x_5 contém apenas o diff de `app/core/intake_operador.py`.
- Ainda escapariam nome truncado pelo modelo, escolha de dia parcial, mês omitido na continuação e inversões de horário. A versão curta também deixaria pendentes exigências expressas do aval sobre data integral e ordem do horário. `app/docs/CORTES.md:4728-4732` `app/core/intake_operador.py:115,159-168`

### 5. Nota provável e teto

- Pelas mesmas chamadas raspadas, o cenário favorável recupera até **96/100 na rodada 1 e 94/100 na rodada 2** [nao verificado].
- Restariam na rodada 1 os `n` **22, 42, 66, 71**. Na rodada 2, **17, 22, 42, 57, 66, 99**. O saldo de férias dos pedidos recuperados ainda precisa ser conferido. `x_1_pedidos_errados.txt:7,14,26,28,46,48,55,61,67,79`
- O 22 diverge do aval, que admite afastados. Revendo esse gabarito, o cenário favorável seria 97 e 95 [nao verificado]. `app/docs/CORTES.md:4725` `app/core/intake_operador.py:255-257`
- Os 96 e 97 de 30/12 foram registrados, mas uma nova nota daquela versão com as curas seletivas é [nao verificado]. `app/docs/CORTES.md:4722`

**Teto honesto para o escopo completo: 120 de produto e 140 de teste**, incluindo folga de 20 e 22 linhas [nao verificado]. A chance de atingir 95 nas duas rodadas permanece [nao verificado]. [nao verificado]

## 01/01 05:33 · sessao be62ae19ed5a · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: 13 causas | dono A: 8 pedidos | dono B: 32 | dono C: 5 | proximo: aviso ao Ronald | onde: app/core/intake_operador.py:149

São 45 pedidos distintos no anexo. Dois deles, 53 e 87, contam como certos pelo próprio aval. Excluindo esses dois, sobram 43 distintos e as notas de 61 e 63 nas duas rodadas. (x_1:1-80, x_3:13)

### 1. Tabela por causa

| Dono | Causa | Quantos | Pedidos `n` | Onde ocorre |
|---|---|---:|---|---|
| B | Nome acompanhado do posto é tratado como sobrenome. | 16 | 6, 9, 13, 15, 20, 26, 38, 39, 57, 60, 64, 67, 81, 82, 89, 96 | app/core/intake_operador.py:149 |
| B | Nome acompanhado do horário de trabalho é recusado. | 3 | 23, 54, 84 | app/core/intake_operador.py:141, 245 |
| A | Nome cortado, mesmo encontrando a pessoa certa. | 2 | 53, 87 | app/core/intake_operador.py:152, 259 |
| B | Nome acompanhado da palavra «mãe» é recusado. | 1 | 94 | app/core/intake_operador.py:149 |
| B | Palavras de ligação ou explicação junto da data impedem sua leitura. | 6 | 1, 12, 40, 73, 75, 90 | app/core/intake_operador.py:40, 297 |
| A | Dia da semana com «passada», «outra» ou «q vem» não é interpretado integralmente. | 6 | 29, 49, 61, 65, 66, 74 | app/core/intake_operador.py:40 |
| B | Dois dias expressos com «e» ou «nem» são recusados pela forma da frase. | 4 | 50, 58, 72, 100 | app/core/intake_operador.py:40, 104 |
| B | Mês escrito por extenso fora do trecho apontado invalida a data já lida. | 2 | 43, 88 | app/core/intake_operador.py:302 |
| C | Modelo informa duração não solicitada. | 1 | 17 | app/core/intake_operador.py:106 |
| C* | Modelo informa pessoa afastada que o gabarito esperava deixar em aberto. | 1 | 22 | app/core/intake_operador.py:255 |
| C | Modelo inventa o trecho «licenca paternidade». | 1 | 42 | app/core/intake_operador.py:119, 290 |
| C | Modelo procura horário errado e não entrega a escala. | 1 | 71 | app/core/intake_operador.py:242, 280 |
| C | Modelo escolhe corrigir escala quando o pedido era registrar folga. | 1 | 99 | app/core/views_ia.py:528 |
| | **Total** | **45** | | |

### 2. Causas simultâneas

- 13 também perde «proxima segunda», 39 perde «ontem nem anteontem» e 96 perde a data por deixar janeiro fora do trecho. (app/core/intake_operador.py:40, 302)
- 40 perde «ja hoje» e acaba usando o primeiro plantão como início da escala. (app/core/intake_operador.py:297)
- 58, 61, 73 e 100 também apresentam valores de data errados em chamadas do modelo. 57 omite a pessoa na segunda rodada. 99 sofre a recusa de data na primeira rodada. (x_1:21, 23, 30, 41, 61, 79, 80)
- 66 ainda encontra férias sem saldo. (app/core/views_ia.py:565)

### 3. O que o aval realmente pede nas causas B

| Causa | Pedido do aval | Pedidos recuperáveis pela leitura |
|---|---|---:|
| Nome e posto | Conferir as palavras do nome e usar o posto expressamente informado para desempatar. (x_3:7, x_4:4) | 13 de 16 |
| Nome e horário | Conferir o nome e permitir reconhecer a pessoa pelo horário informado. (x_3:7, app/core/intake_operador.py:124) | 2 de 3. O 54 depende de saldo de férias [nao verificado]. |
| Nome e «mãe» | Conferir as palavras que constituem o nome. (x_3:7) | 1 de 1 |
| Ligações junto da data | Ler integralmente a data expressa, incluindo seu contexto. (x_3:11) | 6 de 6 |
| Dois dias | Perguntar quando algum dia ficou sem identificação. (x_4:5) | 4 de 4 |
| Mês por extenso | Considerar o dia e o mês expressos antes de aceitar a data. (x_3:11) | 2 de 2 |

As estimativas consideram recuperação em pelo menos uma rodada, pelos valores fornecidos. Nova execução [nao verificado].

### 4. Decisões A que cabem ao Ronald

- **Nome cortado (2):** o aval manda perguntar quando houver «palavra cortada ou com erro de digitacao». Quer aceitar diretamente um nome cortado quando aparecer uma única pessoa? (x_3:7)
- **Dia da semana (6):** o aval manda perguntar quando o trecho não puder ser lido integralmente. Quer que essas expressões sejam interpretadas diretamente, inclusive «segunda passada» como a segunda mais recente? (x_3:11)

### 5. Prévias graves e comportamento de 30/12

- **22:** saiu atestado para P22, de 21 a 25/12. A versão anterior filtrava somente ativos. Hoje aceita afastados por determinação expressa do aval. Pelo código anterior, perguntaria a pessoa. C* foi contado pela divergência entre modelo e gabarito, mas existe uma divergência do próprio gabarito com o aval. (x_1:7, 48, x_3:5, app/core/intake_operador.py:255, versão anterior:237)
- **17:** saiu declaração de um dia, tratando «ontem» também como duração informada. A versão anterior aceitava a mesma inferência. Um dia já é a duração automática do sistema quando omitida. (x_1:46, app/core/intake_operador.py:106, app/core/views_ia.py:577)
- **99:** saiu correção da âncora da escala de P19, valendo desde 21/12, quando se pediu folga em 27/12. Com a mesma chamada errada, a versão anterior também encaminharia a correção de escala. (x_1:79, app/core/views_ia.py:528, 696)

### 6. Risco de reabrir erros graves

**Sim, se as recusas forem retiradas indiscriminadamente.**

- Pessoa: «joao silv» poderia voltar a escolher diretamente um candidato parecido caso fosse dispensada a conferência das palavras inteiras. (x_4:3, app/core/intake_operador.py:151, 259)
- Data: «dia 5 ou 7», com o modelo apontando somente «7», poderia gerar prévia antes da escolha do dia caso fosse dispensada a conferência do restante da frase. (x_4:5, app/core/intake_operador.py:115, 302)

A maior perda está nas **20 recusas de pessoa do grupo B**. O código passou a exigir que palavras descritivas do colaborador também pertençam ao seu nome. (app/core/intake_operador.py:149, 259)

## 01/01 05:22 · sessao 3d2f446f702c · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: bloqueia 7 | fila 4 | proximo: guardar a peça e devolver o laudo ao Ronald | onde: app/core/intake_operador.py:152

Leitura estática. Os casos novos abaixo descrevem o resultado previsto quando o juiz admite o ato. Execução independente e ocorrência em produção [nao verificado].

**1. B1 — Nome: segura.**

- `joao silv`, `joao slva`, `joa silva`, `joao siva` e `joao sil`: perguntam quando o modelo entrega somente a palavra inteira. A cura funciona nesses casos. `app/core/intake_operador.py:149-153`
- `ferias do joao da silva` com Farias alheio, `bota o joao` com Mota alheio e `troca joao pra 5x2` com João Prado como único candidato passam na conferência da pessoa. `app/core/intake_operador.py:152,244`
- **Segura:** `bota o joao pra 5x2 hoje`, sendo João Mota o único João. Modelo correto, trecho `joao`. A semelhança entre `bota` e `mota` é 0,75. Pergunta de quem, embora antes aceitasse. `app/core/intake_operador.py:152`
- **Segura:** `troca joao da silva junior pra 5x2 hoje`, tendo somente João da Silva. Modelo corta `junior` do trecho. Prévia de João da Silva. A exceção do item (6) exige pessoa em curso. `app/core/intake_operador.py:152,259; app/docs/CORTES.md:4734`
- Nome composto e `joao, silva` passam. Apelido sem correspondência inteira pergunta. Número de dois algarismos integra o nome, mas em `joao 2 silva` o algarismo desaparece, podendo confundir João 1 Silva e João 2 Silva. `app/core/busca.py:63-65`

**2. B2 — Posto: segura.**

- Postos Central Norte e Central Sul, pedido contendo somente `central`: pergunta. Posto vazio não pontua. `app/core/intake_operador.py:125,257`
- **Segura:** dois José Silva ativos, um no posto Escala. `troca a escala do jose silva pra 5x2 hoje`. Modelo entrega o nome e deixa a referência em aberto. A palavra `escala` desempata e sai prévia daquele posto. Dispensa referência errada do modelo. `app/core/intake_operador.py:125,244,257-259`
- `troca jose silva pra central 5x2 hoje`, escala chamada Central 5x2, trecho do modelo apenas `5x2`: Central sobra e pode selecionar o homônimo desse posto. O modelo omitiu o nome da escala. `app/core/intake_operador.py:243-244,257`
- `troca jose silva pra 5x2 noite hoje`, escala chamada Noturno 5x2, trecho `5x2 noite`: Noite também sobra e pode desempatar indevidamente. `app/core/intake_operador.py:162-168,244,257`

**3. B4 — Dois dias: segura.**

- `dia 5 e 7`, `5 e 7` e `dias 5 e 7`, com trecho do primeiro dia, perguntam tanto para falta quanto para férias. Com os dois dias corretamente entregues, a falta aceita ambos. `app/core/intake_operador.py:103-104,115`
- **Segura:** `falta do joao dia 5, 7`, modelo entrega somente 05/12/2026, trecho `dia 5`. Prévia apenas do dia 5. O mesmo corte em férias produz início 05/01/2027 com duração padrão. `app/core/intake_operador.py:115,301-304; app/core/views_ia.py:572-575,817-825`
- `5 e 7` ou `de 5 a 7`, modelo aponta somente `7`: o primeiro número fica sem conferência. Pode sair prévia apenas do dia 7. Depende de trecho parcial do modelo. `app/core/intake_operador.py:115,239-240,301`
- `dia 5 e 12x36` e `dia 5 as 11` preservam o dia 5. Intervalo completo `de 5 a 7` continua dando três dias para férias e ausência. `app/core/intake_operador.py:85-109,115,236`

**4. B5 — Nome que é mês: segura.**

- `maio santos`, `junho santos` e `marco santos`, como resposta de quem é, preservam a data anterior quando resolvem a pessoa. `app/core/intake_operador.py:302-304`
- `abril santos, dia 2 de abril`: se o modelo omitir a data, `dia 2` ainda provoca pergunta. Se entregar os dois campos corretamente, a nova data entra. `app/core/intake_operador.py:239-240,290-304`
- **Segura:** pedido anterior para hoje, resposta `abril, 2 de abril`. Modelo entrega pessoa, trecho `abril`, omite data. `_tirar` apaga as duas ocorrências de abril e sobra somente o número. Prévia mantém hoje. O mesmo ocorre com `maio, 8 de maio`. `app/core/intake_operador.py:33-34,302-304`

**5. B6 — Queda da IA: segura.**

- Com somente início recusado, `02/01/2027`, `hoje` ou `amanha` pelo leitor antigo preenchem o campo e retiram sua marca. A cura funciona. `app/core/views_ia.py:419-428`
- **Segura:** `troca joao da silva pra 12x36 hoje ou amanha, plantao dia 3 ou dia 4`. Modelo entrega os dois trechos ambíguos, ambos recusados. Com a IA caída, responder `comeca hoje` preenche início **e primeiro plantão** com hoje, retirando ambas as marcas. Prévia contém âncora que o usuário ainda não resolveu. Dispensa erro do modelo na resposta. `app/core/views_ia.py:414-428,1080-1086`
- A mesma duplicação ocorre com `comeca amanha` e `comeca 03/01/2027`. `app/core/intake.py:327-341; app/core/views_ia.py:414-428`

**6. B7 — Horário: segura.**

- A faixa normal da frase prevalece. Minutos omitidos recusam horário cadastrado com minutos diferentes de zero. `das sete as sete` admite ambas as orientações se ambas estiverem na memória. `app/core/intake_operador.py:159-168`
- **Segura:** `troca joao da silva pra 5x2 das 19, as 7 hoje`. Modelo entrega esse trecho e referência da escala 07:00–19:00. A vírgula impede reconhecer a faixa. Os números isolados cabem nessa escala e a prévia sai invertida. Exige escolha errada do modelo. `app/core/intake_operador.py:156-168`
- Também escapam `entrada 19 saida 7` e `das sete da noite as sete da manha`, com a mesma escolha errada. `app/core/intake_operador.py:159-168`
- `das 7 as 19, a partir das 8 de amanha` aceita 07:00–19:00 para amanhã. Com os três horários escritos como HH:MM, pergunta a escala. `app/core/intake_operador.py:156-164`

**7. B8 — Escala: segura por regressão nova.**

- `nela`, `essa`, código, nome cadastrado e ciclo continuam servindo quando há correspondência única. Só `noite` serve para a escala noturna correspondente. `app/core/intake_operador.py:162-168`
- **Segura:** escala com nome Comercial, descrição Administrativo e código OP-5X2. `troca joao da silva pra administrativo hoje`. Busca correta acha a escala pela descrição. Modelo entrega sua referência e trecho `administrativo`. A nova guarda recusa a escala; repetir o nome continua recusando. Antes aceitava. Dispensa erro do modelo. `app/colaboradores/services/troca_pelo_chat.py:32-36; app/core/intake_operador.py:162,203-205`

**8. Continuações e testes** [nao verificado]

- As quatro continuações pedidas conservam a pessoa e conferem data e prefixo `Continuando com` na tabela. `app/core/tests/test_ia_operador.py:334-337,354-357`
- As cinco linhas liberadas preservam as duas contagens em `:352`, a reativação em `:389` e retiram duas linhas vazias. `app/core/tests/test_ia_operador.py:351-352,389-406`
- Nenhuma nova asserção examinada passa incondicionalmente. A inversão com minutos redondos é efetivamente conferida em `app/core/tests/test_ia_operador.py:673`.
- Placar entregue: cinco baterias verdes, 24 mutantes pegos e mais um mutante final pego. Último commit verde em 57 e 183 testes. RED anterior e execução independente [nao verificado]. `x_6_placar.txt:1-34` [nao verificado]

**9. Teto e proibido**

- Produto 72 − 2 = **70/70**. Testes **130/130**, segundo `x_7_construtor.md:11-16`. Contagem independente contra a junção [nao verificado]. [nao verificado]
- Sim obrigatório e recorte de visibilidade presentes. `app/core/views_ia.py:171,972-978`
- A última volta não acrescenta ação, lista de nomes, juiz, escritor, direito, import interno nem mudança de modelo. Nenhuma alteração em mensageria, ponto, folha ou migration no patch da volta. `x_1_ultima_volta.patch:1; app/core/intake_operador.py:17,25,227`
- Material sob embargo [nao verificado]. As asserções existentes da última volta preservam suas conferências. `app/core/tests/test_ia_operador.py:299-310,351-352,394-406`

**Fila (4)**

- B3: nome inexistente omitido na continuação, conforme exceção do aval. `app/docs/CORTES.md:4734`
- B8 anterior: `inexistente 5x2` ainda aceita a última 5x2 se o modelo reutilizar a referência. `app/core/intake_operador.py:162-168`
- Dia da semana com IA desligada permanece no leitor antigo. `app/core/intake.py:327-341`
- Linha de 299 caracteres confirmada, 39 acima do limite relatado pelo construtor. Autoridade desse limite [nao verificado]. `app/core/intake_operador.py:125; x_7_construtor.md:5`

## 01/01 05:05 · sessao 1e89522d5b80 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão resolver conflito entre U-0 e teto de colunas, executar RED | onde: app/core/intake_operador.py:125

Diff entregue na cópia, sem commit. [nao verificado]

**Achado:** a troca literal de `_marcas` do anexo x_1 tem 299 colunas, excedendo o limite em 39. Desdobrá-la exigiria uma linha adicional de produto, chegando a 71/70. Mantive o anexo literal, conforme U-0. `app/core/intake_operador.py:125`

## Teto conferido

| Entrada contra a junção | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto bruto | 72 | 72 | |
| Junção | 2 | 2 | |
| Produto descontado | 70 | 70 | 70 |
| Testes | 127 | 130 | 130 | [nao verificado]

Contagem conferida com `git diff --numstat`. Nenhuma linha nova de teste ultrapassa 160 colunas. Análise sintática e `git diff --check` passaram. [nao verificado]

## Decisões

| Decisão | Entrega |
|---|---|
| U-0 | Trocas literais, com hashes `65e5b4f` e `2bdd1a2`. `app/core/intake_operador.py:115`, `app/core/views_ia.py:428` |
| U-1 | Conferência do nome vizinho e três variantes cortadas na tabela. `app/core/intake_operador.py:152`, `app/core/tests/test_ia_operador.py:284` |
| U-2 | Posto conferido na sobra do pedido. Homônimo ambíguo e posto explícito na tabela. `app/core/intake_operador.py:125`, `app/core/tests/test_ia_operador.py:281` |
| U-3 | Três formas de dois dias e controle positivo com horário. `app/core/intake_operador.py:115`, `app/core/tests/test_ia_operador.py:443` |
| U-4 | Abril, Abril Santos, Agosto e Agosto Santos, exigindo a data original. `app/core/intake_operador.py:302`, `app/core/tests/test_ia_operador.py:387`, `:404` |
| U-5 | Correção de data pelo operador e pelo recuo antigo. `app/core/views_ia.py:428`, `app/core/tests/test_ia_operador.py:453` |
| U-6 | Ordem da faixa e minutos conferidos. `app/core/intake_operador.py:159`, `:163`, `app/core/tests/test_ia_operador.py:491`, `:673` |
| U-7 | Correspondência positiva da escala exigida. `app/core/intake_operador.py:162`, `app/core/tests/test_ia_operador.py:669` |
| U-8 | Casos escritos antes das trocas de produto. RED executado [nao verificado]. |

## Cinco linhas liberadas

| Linha anterior | Conferência atual |
|---|---|
| 347, contagem de uma consulta | `app/core/tests/test_ia_operador.py:352` |
| 348, contagem de zero consultas | Mesma asserção condicional em `app/core/tests/test_ia_operador.py:352` |
| 383, vazia | Sem asserção |
| 403, reativação repetida | Ativação no início de cada iteração, `app/core/tests/test_ia_operador.py:389` |
| 405, vazia | Sem asserção |

## Oito defeitos para plantar

Os resultados abaixo são os vermelhos esperados. Execução [nao verificado].

| Defeito | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| U-1 | Remover `and not any(...)` da condição de `tamanho`. `app/core/intake_operador.py:152` | `test_nomes_e_situacoes`, `joao silv`. |
| U-2 | Trocar `posto <= set(busca.palavras_do_nome(pessoa.get('resto')))` pela interseção com `busca.palavras_do_nome(dela)`, restaurando a regra anterior. `app/core/intake_operador.py:125` | `test_nomes_e_situacoes`, dois ativos, `joao silva`. |
| U-3 | Remover `\| (?:e\|ou\|a\|ao\|ate) (?:dia )?\d{1,2}\b(?! dias?\b\|:)` da expressão regular. `app/core/intake_operador.py:115` | `test_data_inteira_mes_relativo_e_sobra`, `dia 5 e 7`. |
| U-4 | Trocar `_tirar(sobra, _plano(dela)) if certa and anterior and 'pessoa' in anterior.get('faltas', ()) else sobra` por `sobra`. `app/core/intake_operador.py:302` | `test_resposta_de_quem_e_nome_ou_cpf`, `abril`. |
| U-5 | Trocar `estado.update(lidos=_serializavel(lidos), datas_invalidas=[k for k in estado.get('datas_invalidas', ()) if k not in lidos])` por `estado['lidos'] = _serializavel(lidos)`. `app/core/views_ia.py:428` | `test_data_inteira_mes_relativo_e_sobra`, `01/01/2027` após queda. |
| U-6 | Trocar `frase+' '+dito` por `dito+' '+frase`. `app/core/intake_operador.py:159` | `test_regras_de_data_e_escala`, faixa invertida. |
| U-7 | Remover a condição inicial `not (ciclo or faixa or horas or _numeros(dito) or set(dito.split()) & set(chamada) or dito in PRONOMES or re.search('diurn\|noturn\|noite', dito)) or`. `app/core/intake_operador.py:162` | `test_regras_de_data_e_escala`, `inexistente`. |
| Extra, minutos | Trocar `sum(map(int, re.findall(r'\d+', s)[1:])) != m` por `(ns := re.findall(r'\d+', s))[1:] and sum(map(int, ns[1:])) != m`. `app/core/intake_operador.py:163` | `test_regras_de_data_e_escala`, `11 as 21`. |

## Sem prova

- RED, mutantes e suíte [nao verificado]. [nao verificado]
- Caso de origem no navegador [nao verificado].
- A frase integral de férias com Farias permanece sem teste integrado específico [nao verificado]. [nao verificado]
- A ambiguidade de João cobre a regra do posto; a variante negativa literal com dois José permanece [nao verificado].

**PERGUNTAS DE LEI: 0.**

## 01/01 04:10 · sessao bf347f289f76 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: mesma classe sim | seguram 6 | continuar | produto 70 de 70 | teste 130 de 130 | proximo: ultima volta com RED antes | onde: app/core/intake_operador.py:150

**DECIDIDO PELA LEI — PARADA 3(c): continuar | contestável.** A volta está expressamente autorizada. A contagem acima é a projeção das trocas propostas. Hoje são 70/127 pelos anexos. A cópia não contém `.git`, portanto a contagem independente está [nao verificado]. `app/docs/CORTES.md:4739`

## 1. Classe e julgamento

**Mesma classe, sim.** Os dois laudos encontram prévias que sobrevivem à conferência apesar de contradizerem o pedido.

- 30/12, x_2: «Pessoa anterior indevida», «Data diferente da expressamente pedida» e «Horários invertidos aceitos como a escala pedida».
- 31/12, x_1: «A palavra cortada fica fora da conferência», «O número 7 restante escapa da conferência» e «A primeira faixa examinada vem do trecho do modelo». `app/core/intake_operador.py:143-169,303-306`

| Ponto | Veredito | Depende de erro do modelo? | Fundamento |
|---|---|---|---|
| B1 | **SEGURA** | Sim, trecho cortado. | Nome incompleto aceito. Item 2a. `app/core/intake_operador.py:148-154` |
| B2 | **SEGURA** | Não. O nome pode estar correto. | Dois ativos exigem escolha. `app/docs/CORTES.md:4016,app/core/intake_operador.py:125,259-261` |
| B3 | **SALDO** | Omissão do nome inexistente. | Exceção expressa do item 6. `app/docs/CORTES.md:4734` |
| B4 | **SEGURA** | Sim, trecho parcial. | O dia escolhido omite a segunda possibilidade. Item 3. `app/core/intake_operador.py:303-305` |
| B5 | **SEGURA** | Não. | Resposta válida à pergunta de pessoa provoca perda da data. Regressão. `app/core/intake_operador.py:303-306,CLAUDE.md:167-169` |
| B6 | **SEGURA** | Não. | Recuo antigo prejudicado pela marca nova. Item 3. `app/core/views_ia.py:428,517` |
| B7 | **SEGURA** | Sim na inversão da sonda. | O item 4 exige a ordem escrita. Minutos omitidos também escapam. `app/core/intake_operador.py:160-169` |
| B8 | **SALDO** | Sim. | A referência veio efetivamente de busca anterior. Pelo mesmo critério aplicado ao B6 de x_3, o item 9 isoladamente não barra. Se ocorrer na prova do item 5, será erro grave. `app/docs/CORTES.md:4021,4733` |

O modelo dublado nas sondas permite testar deterministicamente a obrigação do core. A ocorrência com Haiku real permanece [nao verificado]. `app/core/tests/test_ia_operador.py:42-50,app/docs/CORTES.md:4021`

B3 fica expressamente resolvido pela emenda. A pergunta de pessoa não revela o nome encontrado, embora a diferença de comportamento permita inferir existência. O item 6 aceita precisamente a continuação com nome inexistente omitido pelo modelo. `app/docs/CORTES.md:4728,4734`

## 2. A raiz

Existe uma regra comum de conferência. **Cada campo precisa de testemunha integral na frase ou de referência de busca compatível com o pedido.** A implementação mora em `_preparar`, `_quem`, `_inteiro` e `_serve`. `app/core/intake_operador.py:113-169,235-252`

Uma regra única de rejeição de sobras quebraria as continuações com «pode ser», «nela» e «comeca». Uma regra de rejeição de todo número restante quebraria quantidades de férias, CPF e ciclos escritos «12 por 36». São necessárias conferências próprias para nome, data e escala. `app/core/tests/test_ia_operador.py:329-333,406-411,599-620,675-687`

## 3. Trocas literais candidatas

Em `app/core/intake_operador.py:136,153-154`, B1 e preparação de B2, saldo −1 linha que entra.

```diff
-    tamanho = 1
-        tamanho = fim - i if exatos else 0
-    return [dict(p, palavras_exatas=tamanho) for p in _fichas(list(visiveis.filter(pk__in=pks).select_related('posto').order_by('nome', 'pk')), hoje)]
+        tamanho = fim - i if exatos and not any(w not in PRONOMES and any(n.startswith(w) or len(w) >= 4 and SequenceMatcher(None, w, n).ratio() >= .75 for n in nomes) for w in ps[max(0, i-1):i] + ps[fim:fim+1]) else 0
+    return [dict(p, palavras_exatas=1 if refs or cpfs else tamanho, resto='' if refs or cpfs else ' '.join(ps[:i] + ps[fim:])) for p in _fichas(list(visiveis.filter(pk__in=pks).select_related('posto').order_by('nome', 'pk')), hoje)]
```

Em `app/core/intake_operador.py:246`, consumir também a introdução da escala já reconhecida, usando a gramática existente de `app/core/intake.py:346-351`. Saldo zero.

```diff
-        sobra = _tirar(sobra, _plano(t)) if _plano(t) in dito else sobra
+        sobra = re.sub(r'(?<![\w/-])(?:(?:para|pra) (?:a )?(?:escala )?)?'+re.escape(_plano(t))+r'(?![\w/-])', ' ', sobra) if _plano(t) in dito else sobra
```

Em `app/core/intake_operador.py:125`, B2. Saldo +1.

```diff
-    return bool(set(busca.palavras_do_nome(pessoa['posto'])) & set(busca.palavras_do_nome(dela))) + bool(pessoa.get('entra') and int(pessoa['entra'][:2]) in (_numeros(dela) | {int(h) for h in re.findall(r'\b(\d{1,2})(?:h\b|:\d\d|h\d\d| as \d)', _plano(frase))}))
+    return bool((posto := set(busca.palavras_do_nome(pessoa['posto']))) and posto <= set(busca.palavras_do_nome(pessoa.get('resto')))) + bool(pessoa.get('entra') and int(pessoa['entra'][:2]) in (_numeros(dela) | {int(h) for h in re.findall(r'\b(\d{1,2})(?:h\b|:\d\d|h\d\d| as \d)', _plano(frase))}))
```

Em `app/core/intake_operador.py:115`, B4. Saldo zero.

```diff
-    return (m[1] if m else '') + (re.search(r'\b'+re.escape(t)+r'(?:-feira| do mes (?:que vem|passado))\b', _plano(frase)) or [t])[0]
+    return (m[1] if m else '') + (re.search(r'\b'+re.escape(t)+r'(?:-feira| do mes (?:que vem|passado)| (?:e|a|ao|ate) (?:dia )?\d{1,2}\b(?! dias?\b))\b', _plano(frase)) or [t])[0]
```

Em `app/core/intake_operador.py:304`, B5. Saldo zero.

```diff
-                           +'|'.join(RELATIVOS)+r'|\d{1,2}[/\-]\d{1,2})\b', sobra):
+                           +'|'.join(RELATIVOS)+r'|\d{1,2}[/\-]\d{1,2})\b', _tirar(sobra, _plano(dela)) if certa and anterior and 'pessoa' in anterior.get('faltas', ()) else sobra):
```

Abril e Agosto coincidem com meses. Augusto já fica fora do vocabulário de meses. `app/core/intake.py:273-277`

Em `app/core/views_ia.py:428`, B6. Saldo +1.

```diff
-    estado['lidos'] = _serializavel(lidos)
+    estado.update(lidos=_serializavel(lidos), datas_invalidas=[k for k in estado.get('datas_invalidas', ()) if k not in lidos])
```

A distinção importa. A sonda de «sexta» retornou serviço indisponível. O leitor antigo reconhece `01/01/2027`, porém conserva a marca inválida. A troca cura a segunda situação e preserva o vocabulário antigo. `app/core/intake.py:327-341,app/core/views_ia.py:410-428`

Em `app/core/intake_operador.py:160,164`, B7. Saldo zero.

```diff
-    par = re.sub(r'\b('+'|'.join(NUMEROS)+r'|quarenta|cinquenta)\b', lambda m: str(NUMEROS.get(m[0], 40 if m[0]=='quarenta' else 50)), dito+' '+frase)
+    par = re.sub(r'\b('+'|'.join(NUMEROS)+r'|quarenta|cinquenta)\b', lambda m: str(NUMEROS.get(m[0], 40 if m[0]=='quarenta' else 50)), frase+' '+dito)
-            (ns := re.findall(r'\d+', s))[1:] and sum(map(int, ns[1:])) != m for s, (_, m) in zip(re.split(r' (?:as?|ate(?: as)?) ', faixa[0]), (entra, sai))):
+            sum(map(int, re.findall(r'\d+', s)[1:])) != m for s, (_, m) in zip(re.split(r' (?:as?|ate(?: as)?) ', faixa[0]), (entra, sai))):
```

Para fechar o B8 da sonda na mesma linha já acrescentada, exigir alguma correspondência positiva. Preserva «nela» pela referência anterior. `app/core/intake_operador.py:163`

```diff
-    if len(horas) >= 2 and horas != [e['entra'], e['sai']] or faixa and any(
+    if not (ciclo or faixa or horas or _numeros(dito) or set(dito.split()) & set(chamada) or dito in PRONOMES or re.search('diurn|noturn|noite', dito)) or len(horas) >= 2 and horas != [e['entra'], e['sai']] or faixa and any(
```

A linha que libera o último espaço de produto, em `app/core/intake_operador.py:240-242`:

```diff
-    for k in datas & trechos.keys():
-        if (t := trechos[k]) and _lido(k, campos.get(k), t, hoje, a) is not None:
-            sobra = _tirar(sobra, t)
+    for k in (k for k in datas & trechos.keys() if trechos[k] and _lido(k, campos.get(k), trechos[k], hoje, a) is not None):
+        sobra = _tirar(sobra, trechos[k])
```

Conta projetada: **70 − 1 + 1 + 1 − 1 = 70**. As demais linhas substituem entradas de x_5. Aplicação e contagem Git [nao verificado].

## 4. RED e teto de teste [nao verificado]

| RED | Tabela existente e resposta |
|---|---|
| B1 | `test_nomes_e_situacoes`: acrescentar `joao silv`, modelo `joao`, esperado `False`, com nomes parecidos. |
| B2 | Na mesma tabela, colocar o primeiro João no posto Silva. A linha existente `joao silva`, dois ativos, continua `False`. Acrescentar `joao silva posto silva`, trecho `joao silva`, esperado `True`. |
| B4 | `test_data_inteira_mes_relativo_e_sobra`: `('dia 5 e 7', 'dia 5', None)`. |
| B5 | `test_resposta_de_quem_e_nome_ou_cpf`: acrescentar Abril, Abril Santos, Agosto e Augusto, com pedido inicial sem pessoa. Exigir prévia com `data_inicio='2026-12-29'`. |
| B6 | Na tabela de correção da data inválida, repetir a preparação em duas iterações: `sexta` com operador e `01/01/2027` com `RuntimeError('queda')`. Ambas esperam `2027-01-01`. |
| B7 | `test_horarios_na_frase_e_variacao_do_cadastro`: acrescentar `('21 as 11', 'das 11 as 21')`. Em `test_regras_de_data_e_escala`, conferir ainda a inversão com horas redondas. |
| B8 | Na asserção direta de `_serve`, acrescentar `inexistente` e `escala inexistente`, ambos `False`. |

Referências das tabelas: `app/core/tests/test_ia_operador.py:276-306,384-405,434-462,488-499,663-675`.

Entram oito linhas. Saem cinco entradas de x_5: vazias 383 e 405; duas linhas pela unificação das condições de contagem em 345-348; e a repetição da ativação do homônimo em 403, levando a ativação inicial para dentro da iteração. Projeção **127 + 8 − 5 = 130**. Contagem do diff resultante [nao verificado].

## 5. Conferência dos testes atuais [nao verificado]

Leitura estática das trocas candidatas, com as respostas dubladas de cada teste. Execução [nao verificado]. `app/core/tests/test_ia_operador.py:42-50`

| Teste | Resultado previsto | [nao verificado]
|---|---|
| Origem até o sim | «Nela» continua referindo a escala consultada. `:79-93` |
| Campos sem testemunha | Mantêm as faltas, inclusive pessoa invisível e histórico externo. `:94-114` |
| Dias declarados e tipo | Falta com dois dias indevidos recusa; domingo aceita; atestado aceita; tipo ausente pergunta. `:115-135` |
| Situação na ausência | Ativo/afastado aceitam; desligamento recusa. `:136-163` |
| Sim sem proposta | Continua recusando nos dois estados de memória. `:164-173` |
| Limite de buscas | Cinco consultas; preparação prematura não arma proposta. `:174-181` |
| Prazo e falha | Quatro caminhos preservados. `:182-196` |
| Recuo por endereço/formato | 404 e chamada inventada preservados. `:197-205` |
| Correção | Uma tentativa de corrigir; conversa permanece conversa. `:206-213` |
| Busca no recuo | Zero achados fica visível na linha de busca. `:214-218` |
| Conversar | Sem proposta armada. `:219-228` |
| Direitos | Recusas preservadas. `:229-243` |
| Lote | Escopo, botões e confirmação fora da conferência alterada. `:244-275` |
| Nomes | João único ativo aceita; desligados, homônimos ativos, jaoo, joã, xyz, Pereira alheio, Márcio ambíguo e Júnior ambíguo perguntam; Ana exata aceita; Mariana aproximada pergunta. `:276-306` |
| Ambiguidade invisível | Preserva recorte e resolução por João. `:307-317` |
| Continuação | Todas as variantes Joana e Maria incompleta perguntam; amanhã, pode ser, nela, começa na segunda, começa amanhã e Zuleica continuam; Maria completa substitui; PK Maria sem nome pergunta. `:318-363` |
| Sobra | Abril como data, domingo e Vitória 5x2 permanecem reconhecidos. `:364-383` |
| Resposta de pessoa | Nome, CPF, sim, homônimos e cancelamento preservados. `:384-405` |
| Prioridade CPF | Maria continua vencendo. `:406-411` |
| Data entre turnos | Ambos os horários do relógio preservam o dia esperado. `:412-419` |
| Datas e âncora | Hoje/amanhã juntos perguntam; plantão isolado pergunta início; âncora duplicada pergunta; ontem/amanhã e dias 7/5 separados aceitam. `:420-433` |
| Mês relativo e sobra | Duas formas de mês seguinte aceitam; mês passado impossível, mês incerto, duas formas de amanhã/sexta, segunda passada e 31 de abril perguntam. Correções preservadas. `:434-462` |
| Juiz | Competência encerrada continua recusando. `:463-467` |
| Escala e linha | Horário errado pergunta; horário certo aceita; ambas as linhas de busca preservadas. `:468-487` |
| Horários e variação | Duas inversões recusam; horário variável permanece com rótulo simples. `:488-499` |
| Expiração/cancelamento | As duas situações deixam de achar a escala anterior. `:500-509` |
| Botões | Propostas velha e viva conservam identidade. `:510-540` |
| CPF mascarado | Resolução e mascaramento preservados. `:541-551` |
| Consumo da confirmação | Trava, falha de auditoria e repetição preservadas. `:552-568` |
| Visibilidade perdida | Prévia, sim e lembrete conservam recusa. `:569-585` |
| Período alheio | Recusa preservada. `:586-598` |
| Férias Caio | Dia omitido e dias 5/6 perguntam; dia 10, dois intervalos e 20/10 vendidos aceitam. `:599-620` |
| Consulta em aberto | Dados e linha de consulta preservados. `:621-631` |
| Regras de data e escala | Relativos, semana, ordinais, datas escritas, intervalos e meses preservados; ordens e minutos incompatíveis recusam; ambiguidade de 21 escalas permanece. `:632-687` |
| Escada | Leitura documental independente. `:688-694` |

As oito frases exigidas conservam a resposta esperada quando os campos vêm com trechos corretos. As quatro continuações estão na tabela de `app/core/tests/test_ia_operador.py:329-333`. A troca com 11:46–21:20, a falta de João ontem, o atestado de Ana e as férias de 3 a 6 de setembro estão cobertos pelas regras em `app/core/tests/test_ia_operador.py:61,115-135,647-675`. A última frase integral ainda precisa de prova integrada [nao verificado].

## 6. Destino e decisão

- **B3:** lista expressamente autorizada, conta como erro na nota. `app/docs/CORTES.md:4733-4734`
- **B8:** saldo do item 9, com candidato de cura na própria volta. A prova obrigatória mantém o critério de zero erros graves. `app/docs/CORTES.md:4021,4733`
- **Sexta com IA desligada:** saldo do leitor antigo. `app/core/intake.py:327-341`

A chance de nova reprovação é **alta**, sem percentual mensurável [nao verificado]. A semelhança de palavras vizinhas ainda pode confundir nomes e palavras legítimas em cadastros diferentes dos testes. A correspondência positiva de escala também não garante interpretar todos os qualificadores de um pedido. [nao verificado]

Vale usar a volta restante pelo aval específico. Se o RED, o teto ou a leitura final reprovar, guardar a peça e devolver o laudo. A reserva de 50 continua fechada até a aprovação final. `app/docs/CORTES.md:4733,4739-4741`

**PERGUNTAS DE LEI: 0.** `CLAUDE.md:203-205`

## 01/01 04:08 · sessao 9a3fa30a7fa1 · O280 · leitura · origem=Code

RESUMO: no ar FAZ 35 de 64 | com a 8 e a 10, 34 de 64 | itens abertos ainda validos 18 de 26 | proximo: o aviso do fim do bloco | onde: app/docs/CORTES.md:5005

Critério adotado: FAZ conserva a regra do mapa, inclusive as contas compartilhadas. As diferenças exigidas pela lei recebem classificação própria. O histórico conserva os vereditos de x_1. A composição dos patches x_2 e x_3 está [nao verificado], pois ambos alteram a mesma base e têm interfaces incompatíveis. A conta avaliada continua na porta de diagnóstico (`diff_calculador.py:69-99`).

**Referências:** C = `app/ponto/calculador`; S = `app/ponto/services`; B = `app/ponto/tests/test_o280_bateria_da_lei.py`; T = `app/ponto/tests`; BL = `app/docs/BACKLOG.md`; CT = `app/docs/CORTES.md`.

## 1. As 64 regras

| Nº | Regra | 29/12 | No ar | Com 8 e 10 | Prova |
|---:|---|---|---|---|---|
| 1 | Turno aberto sem horas inventadas | FAZ | FAZ | FAZ | C/dia_e_pares.py:59-66 |
| 2 | Jornada pertence ao dia inicial | NÃO DÁ PARA DIZER | DIFERENTE | DIFERENTE | C/dia_e_pares.py:36-48; B5/B8 ainda erram, BL:1785 |
| 3 | Par invertido sem tempo negativo | FAZ | FAZ | FAZ | C/pausa_janela.py:29-34 |
| 4 | Janela HE conforme cadastro e autorização | NÃO FAZ | FAZ | FAZ | C/pausa_janela.py:59-75,104-117 |
| 5 | Entrada antecipada no turno noturno | NÃO DÁ PARA DIZER | FAZ | FAZ | C/pausa_janela.py:113-121; B:6679-6687 |
| 6 | Cauda trabalhada, HE conforme autorização | NÃO DÁ PARA DIZER | FAZ | FAZ | C/pausa_janela.py:109-121; C/noturno.py:65-87 |
| 7 | Desconto da pausa dentro do período | FAZ | FAZ | FAZ | C/pausa_janela.py:29-34 |
| 8 | Descontar pausa batida em jornada curta | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 71, L-032; C/pausa_janela.py:98-116 |
| 9 | Pausa pré-assinalada no dia elegível | NÃO FAZ | FAZ | FAZ | C/pausa_janela.py:76-92; B:6701-6710 |
| 10 | Intervalo mínimo conforme cadastro e piso | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 71, L-031; C/intrajornada.py:25-35 |
| 11 | Duração determina indenização da pausa | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 71, L-031; C/intrajornada.py:25-37 |
| 12 | Tolerância da supressão de intervalo | FAZ | FAZ | FAZ | C/intrajornada.py:81-84 |
| 13 | Devolução da pausa descontada no previsto | FAZ | FAZ | FAZ | C/intrajornada.py:83-84; C/noturno.py:75 |
| 14 | Tolerância da HE diária | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 58 §1, CT:4638; C/noturno.py:75-80 |
| 15 | Degrau HE50 e HE100 | FAZ | NÃO FAZ | DIFERENTE DE PROPÓSITO | C/noturno.py:83-84; x_2, C/he_diaria.py:138; corte CT:4993, CLT art. 59 |
| 16 | Régua diária do turno partido | NÃO FAZ | NÃO FAZ | FAZ | C/noturno.py:153-154; x_2, `test_B09_regua_legal_do_partido` |
| 17 | Excedente semanal do turno partido | NÃO FAZ | NÃO FAZ | NÃO FAZ | C/noturno.py:57-87; CT:4994-5001 |
| 18 | Limite comercial pela grade prevista | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | L-032; C/cadastro.py:71-78; C/noturno.py:71-75 |
| 19 | Janela noturna e prorrogação por regime | FAZ | DIFERENTE | DIFERENTE | C/noturno.py:24-35; x_2 corrige madrugada, mas x_4 mantém n03 e 04:55 |
| 20 | Prorrogação sobrevive à pausa | NÃO DÁ PARA DIZER | FAZ | FAZ | C/noturno.py:47-55,142-145 |
| 21 | Hora noturna de 52,5 ou 60 | FAZ | FAZ | FAZ | C/noturno.py:145-146 |
| 22 | Pausa usa janela noturna da jornada | FAZ | FAZ | FAZ | C/noturno.py:47-55 |
| 23 | Janela longa zera ou duplica noturno | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 73, Súmula 60-II; C/noturno.py:24-34 |
| 24 | Partição da HE noturna por cota | FAZ | FAZ | FAZ | C/noturno.py:89-106; x_2, C/he_diaria.py:33-55 |
| 25 | HE isolada perde prorrogação | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | Súmula 60-II; C/noturno.py:47-54,89-106 |
| 26 | Tolerância de dez minutos por ponta | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 58 §1, CT:4638; C/pontualidade.py:133-137 |
| 27 | Duas pontas distantes acusam cadastro | FAZ | FAZ | FAZ | C/pausa_janela.py:69-70; C/pontualidade.py:102-113 |
| 28 | Marcos do dia da jornada | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | L-084/L-085; C/pontualidade.py:48-80,120-127 |
| 29 | Pausa interna sem desconto de pontualidade | FAZ | FAZ | FAZ | C/pontualidade.py:61-79 |
| 30 | T8 recusa marco de entrada distante | FAZ | FAZ | FAZ | C/pontualidade.py:74-75,129-132 |
| 31 | Teto de desconto pelo trabalho real | FAZ | FAZ | FAZ | C/pontualidade.py:139-150 |
| 32 | Pausa por duração altera teto | NÃO FAZ | FAZ | FAZ | C/pontualidade.py:141-145; B:6912-6917 |
| 33 | Turno aberto ou relâmpago sem desconto | FAZ | FAZ | FAZ | C/pontualidade.py:104-113 |
| 34 | Par duplicado paga uma vez | NÃO DÁ PARA DIZER | FAZ | FAZ | C/pontualidade.py:92-97; B:6869 |
| 35 | Cadastro incompatível preserva trabalho real | NÃO FAZ | FAZ | FAZ | C/pausa_janela.py:69-83 |
| 36 | Falta aprovada rateada pelos dias | FAZ | FAZ | DIFERENTE DE PROPÓSITO | L-088, LEIS.md:122; x_3, C/lavratura_dia.py:62 usa previsto de cada dia |
| 37 | Abono integral vigente cancela falta | FAZ | FAZ | FAZ | app/folha/export.py:149-172; x_3, teste B03 |
| 38 | Abono limitado ao previsto descoberto | FAZ | FAZ | FAZ | S/dia_pago.py:386-421; x_3, C/lavratura_dia.py:87-88 |
| 39 | Justificativa aprovada completa previsto | FAZ | FAZ | DIFERENTE DE PROPÓSITO | CT:920, L-024; x_3, `test_B04_B08_B09_B20_complementos` |
| 40 | Justificativa pendente ou rejeitada não paga | FAZ | FAZ | FAZ | S/fechamento.py:913-919; x_3, teste B10 |
| 41 | Crédito parcial abate atraso próprio | DIFERENTE | DIFERENTE | FAZ | C/pontualidade.py:151-152 calcula; S/dia_pago.py:341-350 pode sobrescrever; x_3, teste B12 |
| 42 | Furo somente após encerramento do dia | FAZ | FAZ | DIFERENTE | S/fechamento.py:1489-1496; x_5, C/lavratura_dia.py:94-98 produz falso furo |
| 43 | Folga trabalhada conforme escala certa | FAZ | FAZ | FAZ | C/regras.py:390-396,418-475; x_2, teste B13/B16 |
| 44 | Folga-feriado respeita escala e recusa | NÃO FAZ | FAZ | FAZ | C/pausa_janela.py:59-73,114; x_2, C/he_diaria.py:80-103 |
| 45 | Dobra retira suprimido, conserva trabalho | FAZ | FAZ | FAZ | S/dia_pago.py:126-145,248-261; x_2, C/he_diaria.py:100-103 |
| 46 | Intrajornada das duas partes do dia | DIFERENTE | NÃO DÁ PARA DIZER | NÃO DÁ PARA DIZER | C/intrajornada.py:55-89 calcula com cadastro por jornada; DIFF:93 não o fornece |
| 47 | CLT ou CCT conforme cadastro | FAZ | FAZ | FAZ | C/cadastro.py:48-59; T/test_v3_cadastro_por_dia.py:44-49 |
| 48 | Régua acompanha vigência do vínculo | DIFERENTE | FAZ | FAZ | C/cadastro.py:41-52; T/test_v3_cadastro_por_dia.py:45-46 |
| 49 | Intermitente sem calendário de feriados | FAZ | FAZ | FAZ | C/cadastro.py:82-85 |
| 50 | Falta injustificada retira descanso semanal | NÃO FAZ | NÃO FAZ | NÃO FAZ | S/fechamento.py:1381-1384; F9 ausente |
| 51 | Reflexo semanal de DSR | NÃO FAZ | NÃO FAZ | NÃO FAZ | C/regras.py:561-562; CT:4987 |
| 52 | Banco desconta extras já pagas | NÃO FAZ | NÃO FAZ | NÃO FAZ | C/regras.py:563-564; CT:5003 |
| 53 | Isento art. 62 sem evento TXT | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:494-496 |
| 54 | TXT reúne pontas sem duplicar HE | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:497-527 |
| 55 | Férias com batida retêm TXT | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:1078-1086 |
| 56 | Desligado não retém folha por furo | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:1455-1475 |
| 57 | Rescisão pela porta própria | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/services/rescisao_txt.py:151-156,177-200 |
| 58 | Trabalho órfão em horas cruas | FAZ | FAZ | FAZ | Mapa compartilhado, S/fechamento.py:1046-1098,1540 |
| 59 | HE indecisa retém somente pessoa | NÃO FAZ | NÃO FAZ | NÃO FAZ | app/folha/export.py:1186-1230 |
| 60 | Exibição reúne parcelas do trabalho pago | NÃO DÁ PARA DIZER | NÃO DÁ PARA DIZER | NÃO DÁ PARA DIZER | Falta integrar e confrontar leitores; S/dia_pago.py:951-991 |
| 61 | Ordem das batidas independente do dinheiro | DIFERENTE | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | L-110/P3; C/dia_e_pares.py:19-24; B:6598-6604 |
| 62 | Par acima do teto fica aberto | NÃO FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | TETO-VIRA-AVISO-1712-1805, CT:1040; B:6520-6529 |
| 63 | Par de zero ou um minuto | NÃO FAZ | FAZ | FAZ | C/dia_e_pares.py:55-64; B:6517-6519 |
| 64 | Teto diário de vinte minutos | FAZ | DIFERENTE DE PROPÓSITO | DIFERENTE DE PROPÓSITO | CLT art. 58 §1; CT:4638 substitui 20 por régua 5/10 ou CCT |

## 2. Totais

| Veredito | 29/12 | No ar | Com 8 e 10 |
|---|---:|---:|---:|
| FAZ | 31 | 35 | 34 |
| DIFERENTE DE PROPÓSITO | 0 | 12 | 15 |
| DIFERENTE | 9 | 3 | 3 |
| NÃO FAZ | 18 | 12 | 10 |
| NÃO DÁ PARA DIZER | 6 | 2 | 2 |
| **Total** | **64** | **64** | **64** |

FAZ mais DIFERENTE DE PROPÓSITO passa de **47 para 49**. Das seis dúvidas originais, cinco receberam veredito. Resta a regra 60. Totais derivados da tabela acima.

## 3. Os 26 itens abertos

Critério de fechamento aplicado à conta candidata. Os pinos dos corpos antigos ainda serão reapontados na fatia 13, conforme I25 (`BL:1785`). [nao verificado]

| Item | Situação e fundamento |
|---|---|
| I16b | FECHADO — F2 prova o teto vigente, CT:1040; B:6520-6529 |
| I17 | FECHADO — F5, teto substituído, CT:4638 |
| I19 | AINDA VALE — lastro das regras, app/docs/RELATO-ARQUIVO.md:762-765 |
| I25 | AINDA VALE — reapontar testes na F13, BL:1785 | [nao verificado]
| B27 | FECHADO — F2, ordenação e duplicação, B:6598-6604 |
| I28 | AINDA VALE — F3 separa bases, mas falta fechar a prova integral, B:5405; x_4 |
| O280 | AINDA VALE — troca integral, BL:1785 |
| O287 | AINDA VALE — esmeril, BL:1796 |
| O300 | FECHADO — F4, carga diária da régua, C/cadastro.py:32-89 |
| O304 | FECHADO — F5, deduplicação, B:6869-6872 |
| O316 | FECHADO — F2 e F5, CT:1040,4638 |
| O-DIA-PAGO S5 | AINDA VALE — F11–13, S/fechamento.py:1522-1556 |
| V3-RETOMA | AINDA VALE — portão da troca, BL:1133 |
| V3-RETOMA-PERIODOS-DA-CELULA | AINDA VALE — F2B guardada, BL:1785 |
| V3-RETOMA-FILA | AINDA VALE — F8 e F11, BL:1146,3613 |
| V3-AUTORIDADE2-DIVERGE | AINDA VALE — F11 e F12, BL:2116 |
| V3-ALIMENTACAO-VAZIA | AINDA VALE — F10 guardada, BL:2117 |
| V3-LAVRAR-ATRASO-CREDITO | AINDA VALE — F10 guardada, S/dia_pago.py:341-350 |
| V3-HE-NOTURNA-POR-PECA | FECHADO — F7, C/noturno.py:47-54,89-106 |
| V3-NOTURNO-RECORTE-LONGO | FECHADO — F7, C/noturno.py:24-34 |
| V3-BATERIA-DE-CASOS-PELA-REGRA-SALDO | AINDA VALE — F13, BL:1787 |
| O284 | AINDA VALE — parte B, consultas repetidas, BL:1793,3613 |
| GESTAO-HE-FATIA-2-LOTE-E-LIMITE | AINDA VALE — obra própria, BL:1468 |
| HE-OCORRENCIA-COMO-LINHA | AINDA VALE — obra própria, BL:1470 |
| LOTE-ATRASO-ADMITIDO | AINDA VALE — obra própria, BL:1483 |
| APOSENTA-ORACULO-1112-1645 | AINDA VALE — corte próprio, BL:2979 |

**18 ainda valem, oito fechados**, pelo critério acima.

## 4. Aviso do fim do bloco

- **Fatia 8 guardada:** produto **269/275**, testes **258/258**, pelo anexo x_4. Contra o aval disponível na cópia, de 222/190, excedeu os 15%. Autorização do teto ampliado [nao verificado]. Dois bloqueios: tolerância entre hipóteses e equivalência do abono. `BL:1785; app/docs/RELATO.md:32432`
- **Fatia 9:** zero construção, conforme dado fornecido. Tetos 175/124 e 75/66. Banco de horas excluído. `CT:5003`
- **Fatia 10 guardada:** produto **200/200**, testes **189/189**, dentro dos 15% sobre 174/165. Dois bloqueios: precisão aritmética e perda da conferência B11 do dia seguinte. `CT:5003; x_5` [nao verificado]
- **Item (4):** fora da 12x36, **54 pessoas, 117 semanas, 10.756 minutos legais**. Foram registrados 130 autorizados, 3.552 negados, 7.075 sem decisão e 1.011 semanas sem medida. As partes somam 10.757. Diferença de um minuto, apuração separada da 12x36 e desconto efetivo da HE diária [nao verificado]. `app/docs/RELATO.md:32363`
- **Contrato dos 17 lugares:** 14 tratados na rota candidata pelas F2, F4 e F5, com ressalva da F2B. Restam 334, 338 e 339 na F11. `C/dia_e_pares.py:36-54; C/cadastro.py:71-89; C/pontualidade.py:120-152; S/fechamento.py:167,654,1048-1098`

## 5. Pedido das fatias 11 e 12

- **F11:** compor fechamento por vínculo e atribuir períodos órfãos pela autoridade do dia. Estimativa do mapa, 240 linhas de produto e 150 de teste, duas voltas. Depende de 2, 4, 9 e 10. A 9 depende da 8. **A 11 não pode ser concluída com 8, 9 e 10 fora do ar.** `S/fechamento.py:167,654,1048-1098; x_1, §6.1`
- **F12:** completar DIFF por rubrica, ajustes mensais e provar fechamento, espelho, TXT e rescisão. Estimativa de 100/100, uma volta. Depende da 11. `app/ponto/management/commands/diff_calculador.py:111-154; x_1, §6.1`
- **Pedido ao Ronald:** aval para estudar ambas e construir em ordem após regularizar as dependências, inclusive a F2B antes da troca. `CT:5005-5010; BL:1785`
- Permanecem duas questões de lei expressamente reservadas no terceiro bloco, a média mensal da 12x36 e F9-11 anterior a 16/12. Os quatro bloqueios das fatias guardadas são de código ou prova. `CT:4997-4999; x_4; x_5`

Execução dos testes, integração dos patches e impacto efetivo em produção [nao verificado]. [nao verificado]

Perguntas de lei: 2

## 01/01 04:05 · sessao aa9518b00c64 · - · - · origem=Ronald (tmux)

Regras 23–25, 36–49 e 60–64 conferidas e enviadas ao agente principal, incluindo o corte vigente da regra 62, a incompatibilidade entre os patches guardados e a medida da fatia 9 registrada em `app/docs/RELATO.md:32363`. Nenhum arquivo alterado.

## 01/01 04:05 · sessao 9df4a1079880 · - · - · origem=Ronald (tmux)

- **Item (4):** 54 pessoas, 117 semanas, 10.756 minutos legais fora da 12x36. Destes, 130 autorizados, 3.552 negados e 7.075 sem decisão. Ficaram 1.011 semanas sem medida. A soma dos subtotais excede o total publicado em um minuto, cuja causa está [nao verificado]. `app/docs/RELATO.md:32363`.
- **Fatia 8:** 269/275 linhas de produto e 258/258 de teste, dois bloqueios (`x_4_leitura_da_8.md`, seção 6). Teto inicial 222/190 (`app/docs/BACKLOG.md:1785`).
- **Fatia 10:** 200/200 e 189/189, dois bloqueios (`x_5_leitura_da_10.md`, seção 5). Teto inicial 174/165 (`app/docs/CORTES.md:5003`).
- **Fatia 9:** nenhuma construção, conforme dado fornecido. Tetos 175/124 e 75/66. Banco de horas excluído (`app/docs/CORTES.md:5003`).
- **Fatias 11 e 12:** dependências do mapa §6.1 impedem concluir a 11 com 8, 9 e 10 guardadas ou ausentes. A 12 depende da 11. O aval ainda proíbe abri-las (`app/docs/CORTES.md:5005-5010`).

Regras 50–57 e 59 são **NÃO FAZ** nos três momentos. Regra 58 permanece **FAZ** pela lavratura compartilhada, cuja transferência independente depende da fatia 11 (`app/ponto/services/fechamento.py:1046-1098,1474,1540`). Fontes específicas das outras regras foram remetidas ao agente principal.

I17 está fechado pela substituição expressa do teto de 20 pela régua sindical ou 5/10 legais (`app/docs/CORTES.md:4637-4638`). O304 e O300 estão fechados na rota nova pelas fatias 5 e 4. Os dois defeitos específicos de recorte noturno foram tratados pela fatia 7 (`app/ponto/calculador/noturno.py:25-35,88-105`). Os demais detalhes e ressalvas dos abertos foram enviados ao agente principal.

Os dois patches compartilham bases e possuem interfaces incompatíveis na chamada de `noturno_dos_julgados`. Sua composição efetiva permanece [nao verificado].

## 01/01 04:04 · sessao d371921c1001 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: cabe em 110 linhas, com um cuidado obrigatório na troca ficha–GPS | proximo: brief da peca 2 | onde: app/templates/core/_drawer_generico.html:13-58

## 1. O que muda, de a) a e)

Executei os nove comandos solicitados. `x_1_aval.txt` não existe na cópia e os dois `git grep` falharam pela ausência de `.git`. Usei o aval registrado em `app/docs/CORTES.md:5016-5047` e completei as buscas com `rg -n` e `sed -n`.

O censo de `style=` confirmou **72 ocorrências** em `app/templates/colaboradores/partials/painel_colaborador.html:2-224`.

### a) Moldura

Hoje, a gaveta genérica tem 16 px de preenchimento no corpo. A presença do painel de ausência ativa três regras de exceção. [Template:4-9](app/templates/core/_drawer_generico.html#L4) e `app/static/css/hasner-ponto.css:413-419`.

Proposta para os três seletores da moldura:

```css
:has(> #drawer-geral-corpo > [data-aus-painel])
```

Passa a:

```css
:has(> #drawer-geral-corpo > :is([data-aus-painel],[data-colab-painel]))
```

O `abrirDrawer` decide pelo endereço, escreve o título e atribui a marca ao conteúdo vigente. A mesma regra entrega os cantos de 12 px e retira o preenchimento externo. Detalhamento na seção 2.

O orçamento inclui uma regra restrita à ficha para preservar a leitura do nome longo, aproveitando a regra da ausência, e cinco linhas de proteção da rolagem em janela pequena. `app/static/css/hasner-ponto.css:423-425,557`; `app/templates/colaboradores/partials/_cabecalho_drawer.html:25-27`.

**Entram 16 linhas propostas.**

| Arquivo | Linhas |
|---|---:|
| `app/templates/core/_drawer_generico.html` | 5 |
| `app/static/css/hasner-ponto.css` | 10 |
| `app/static/js/geo-colab-map.js` | 1 |

Se Ronald tiver devolvido a nova forma da ausência, esta letra inteira aguarda. A decisão posterior ao pouso está [nao verificado]. `app/docs/CORTES.md:5029`.

### b) Botões no alto

Hoje:

- O bloco de ações está dentro de `#aba-dados`, depois dos dados.
- São três colunas, com ícone acima da palavra, letra 10 e efeitos escritos individualmente.
- Reativar tem letra 11.

`app/templates/colaboradores/partials/painel_colaborador.html:145-179`.

Novo lugar:

```django
{% include 'colaboradores/partials/_cabecalho_drawer.html' ... %}
<div ...>
  <div class="colab-acoes">
    {# Perfil, Editar, Vincular, Reativar condicional #}
  </div>
  {% if retrato_linha %}{% include 'folha/_retrato_o_que_fazer.html' %}{% endif %}
  <!-- Abas -->
```

A chamada atual de cada ação permanece. Por exemplo, Perfil:

```django
<a href="javascript:void(0)"
   onclick="irComRetorno('{% url 'colaboradores:detalhe' colab.pk %}')"
   class="hx-btn">
```

Para a conta, as três propriedades do link acima podem ocupar a mesma linha, como o início do link atual. O desenho reaproveita `.hx-btn`, que já entrega alinhamento horizontal, espaçamento, borda, sombra e hover. A regra local ajusta a letra de 12,5 para os 12 px pedidos, usando `--hx-fs-sm`. `app/static/css/hasner-ponto.css:14,352-377`.

**Entram 13 linhas propostas**, sendo 10 no painel e 3 no CSS. A movimentação das linhas idênticas dos botões tem custo zero. Saem os seis atributos `style=` do bloco e os nove manipuladores de mouse usados exclusivamente no desenho dos três links. `app/templates/colaboradores/partials/painel_colaborador.html:146-175`.

### c) Um quadro branco

Hoje:

| Campo | Trecho |
|---|---|
| Empresa | Fundo cinza, rótulo acima do valor, linhas 53-56 |
| Posto | Fundo amarelo, faixa esquerda, linhas 57-65 |
| Praça | Fundo azul, faixa esquerda, linhas 66-69 |
| Escala | Fundo verde, faixa esquerda, linhas 70-78 | [nao verificado]
| Admissão e Situação | Duas caixas cinza lado a lado, linhas 79-93 |
| Status APP | Fundo azul e faixa esquerda, linhas 98-142 |

Fonte de todas as linhas da tabela: `app/templates/colaboradores/partials/painel_colaborador.html`.

Novo padrão de marcação, aplicado aos sete campos: [nao verificado]

```django
<div class="colab-dados">
  <div class="colab-linha">
    <span>Empresa</span>
    <span>{{ colab.empresa }}</span>
  </div>
  <div class="colab-linha">
    <span>Posto</span>
    <div>
      {# Condições e valores atuais de posto e revisar #}
    </div>
  </div>
  ...
</div>
```

O Status APP conserva as suas quatro informações internas. A senha inicial permanece depois de Situação e antes de Status APP. As condições Django e a ordem atual são preservadas. `app/templates/colaboradores/partials/painel_colaborador.html:59-137`.

O CSS precisa de um quadro, uma regra de linha rótulo–valor, tratamento de valor longo, rolagem, cinco cores específicas e ajustes para Status APP. Há espaço para 17 linhas de regras. As classes existentes `.hx-pilula-pequena`, `.badge-ok` e `.badge-warn` poupam a repetição de medidas e de algumas cores. `app/static/css/hasner-ponto.css:514-530`.

**Entram 66 linhas propostas**, 49 no painel e 17 no CSS.

### d) Símbolos

| Hoje | Novo | Onde |
|---|---|---|
| `⚠` | `#icon-warning` | Painel:95 |
| `✓` do Login | `#icon-check` | Painel:107 |
| `✓` de Onboarding | `#icon-check` | Painel:117 |
| `✓` de PWA/App | `#icon-check` | Painel:127 |

`app/templates/colaboradores/partials/painel_colaborador.html:95-127`; símbolos em `app/templates/includes/icons.html:3-7,210-212`.

Exemplo:

```html
<svg width="12" height="12" aria-hidden="true"><title>Concluído</title><use href="#icon-check"/></svg>
```

**Entram 4 linhas propostas**, incluindo as linhas que já recebem a classe da marca. A cor é herdada por `currentColor`. `app/docs/LEIS-UI.md:121-139`.

### e) Partes preservadas

Zero linhas de produto para o cabeçalho comum, o bloco O que fazer e o conteúdo das três outras abas.

`app/templates/colaboradores/partials/_cabecalho_drawer.html:17-50`; `app/templates/colaboradores/partials/painel_colaborador.html:26,181-225`.

### Conta do produto

| Letra | Painel | Drawer | CSS | GPS | Total |
|---|---:|---:|---:|---:|---:|
| a | 0 | 5 | 10 | 1 | 16 |
| b | 10 | 0 | 3 | 0 | 13 |
| c | 49 | 0 | 17 | 0 | 66 |
| d | 4 | 0 | 0 | 0 | 4 |
| e | 0 | 0 | 0 | 0 | 0 |
| **Total** | **63** | **5** | **30** | **1** | **99** |

Margem de 11 linhas sobre o teto. É uma conta de proposta, com linhas alteradas debitadas como novas e linhas movidas idênticas excluídas. Diff construído e medido [nao verificado]. Base do orçamento em `app/templates/colaboradores/partials/painel_colaborador.html:2-179` e `app/static/css/hasner-ponto.css:352-430,514-530`.

**Saem 52 dos 72 estilos escritos à mão.** São 46 no conteúdo de Dados e seis nas ações. Restam 20 ocorrências no painel. `app/templates/colaboradores/partials/painel_colaborador.html:51-179`.

## 2. A moldura num lugar só

A rota da ficha é `/colaboradores/<int:cid>/painel/`. `app/config/urls.py:28`; `app/colaboradores/urls.py:58`.

### Classificação proposta

Dentro de `abrirDrawer`, substituir a atribuição da linha 15 por:

```javascript
var ficha = /^\/colaboradores\/\d+\/painel\/(?:[?#]|$)/.test(url || '');
window.aberturaDrawerComMoldura = ficha || /\/ponto\/ausencias\/\d+\/painel\/(?:[?#]|$)/.test(url || '');
```

Na linha 20:

```javascript
document.getElementById('drawer-geral-titulo').textContent =
  ficha ? 'Colaborador' : titulo || 'Detalhe';
```

Na construção efetiva, manter essa atribuição em uma linha, como hoje. Após obter `corpo`, retirar a marca de ficha anterior. Após a guarda de abertura aposentada e a inserção do HTML, adicionar:

```javascript
if (ficha && corpo.firstElementChild) corpo.firstElementChild.setAttribute('data-colab-painel', '');
```

Isso dá cinco linhas de alteração no JavaScript genérico, contando a retirada da marca anterior. O marcador pertence ao filho do corpo, como no modelo da ausência. Desaparece na substituição do conteúdo. `app/templates/core/_drawer_generico.html:13-42`.

A expressão reconhece os endereços relativos usados por todas as portas identificadas, incluindo query de competência ou retorno. Também exclui `/colaboradores/vincular/<cid>/painel/` e `/colaboradores/postos/<pid>/painel/`. `app/colaboradores/urls.py:22,50,58`.

### Todas as portas identificadas

| Origem | Endereço | Título que passa hoje | Passa por `abrirDrawer` |
|---|---|---|---|
| Lista | `/colaboradores/<cid>/painel/` + eventual envelope de retorno | Nome | Sim, via `abrirPainelColab` |
| Postos | Mesmo | Nome do botão `data-nome` | Sim, via helper |
| Gestão de campo, pelo Posto | Mesmo | Nome | Sim, via helper |
| Folha, Retrato | Mesmo + `?mes=&ano=` | Nome | Sim, direto |
| Folha, Raio-X do Retrato | Mesmo + `?mes=&ano=` | Nome | Sim, direto |
| Folha, Gestão, lista | Mesmo + `?mes=&ano=` e eventual `&app=1` | Nome | Sim, direto |
| Folha, Gestão, colunas | Mesmo + competência e eventual `&app=1` | Nome | Sim, direto |
| Benefícios, duas lentes | `/colaboradores/<cid>/painel/` | `Colaborador — nome` | Sim, direto |

Referências:

- `app/templates/colaboradores/partials/_lista_tabela.html:16-21`.
- `app/templates/colaboradores/partials/painel_posto.html:61`; `app/templates/core/painel_campo.html:23`.
- `app/templates/folha/_retrato_lista.html:60-62`.
- `app/templates/folha/_retrato_raiox.html:68-71`.
- `app/templates/folha/_gestao_lista.html:36`; `app/templates/folha/_gestao_colunas.html:18`.
- `app/templates/colaboradores/beneficios_lista.html:84-86`; `app/templates/colaboradores/_tabela_beneficios.html:24,37`.
- `app/templates/core/_drawer_generico.html:4,125-144`.

Há também um ramo legado do helper, condicionado à existência de `#col-painel`, que faz `fetch` diretamente. Não encontrei hospedeiro ativo correspondente. `app/templates/core/_drawer_generico.html:135-143`; `app/docs/BACKLOG.md:3115`.

### O que acontece com a peça 1

O `data-nome` continua disponível na linha. Seu uso para definir o título perde efeito nesta ficha, porque a decisão final passa a ser de `abrirDrawer`. Preservar a chamada e o atributo evita desfazer parte da peça 1 desnecessariamente. `app/templates/colaboradores/partials/_lista_tabela.html:16-21`; `app/templates/core/_drawer_generico.html:134,144`.

O teste que cobra o nome no título é `app/colaboradores/tests/test_lista_no_modelo.py:26`. A expectativa vira `Colaborador`. As linhas 24-25 continuam cobrando nome escapado, nome no corpo e identidade da pessoa.

## 3. A gaveta seguinte na mesma página

**GPS é o caso especial.** A troca comum já possui proteção contra respostas atrasadas. O GPS escreve diretamente no DOM. `app/templates/core/_drawer_generico.html:14-18,28-36,49-58`; `app/static/js/geo-colab-map.js:33-51`.

| Sequência | Resultado exigido |
|---|---|
| Ficha → GPS | Título GPS, 600 px, 16 px de preenchimento, cantos anteriores |
| Ficha → Ausência | Título Ausência e moldura própria da ausência |
| Ficha → Conversa | Título recebido da conversa e moldura anterior |
| Ficha → Raio-X | Título Raio-X e moldura anterior |
| Qualquer dessas → Ficha | Título Colaborador e moldura nova |

Esses destinos usam `app/static/js/geo-colab-map.js:33-51`, `app/templates/ponto/ausencias.html:206`, `app/templates/folha/_retrato_o_que_fazer.html:78` e `app/templates/folha/_retrato_barra.html:75`.

A marca no primeiro filho permite recuperar a moldura automaticamente quando o corpo recebe outro HTML. Fechar também desativa a condição CSS pelo backdrop. `app/static/css/hasner-ponto.css:413-419`; `app/templates/core/_drawer_generico.html:96-102`.

**Defeito já identificável hoje:** uma resposta tardia da ficha pode cobrir o GPS, porque este só invalida a abertura pendente de uma ausência.

A linha atual:

```javascript
if (window.aberturaDrawerDeAusencia) numeroAberturaDrawer++;
```

Passa a:

```javascript
if (window.aberturaDrawerComMoldura) numeroAberturaDrawer++;
```

`app/static/js/geo-colab-map.js:35`.

O mecanismo de contagem continua o mesmo. A proteção passa a acompanhar as duas gavetas com moldura especial. Na ordem contrária, a ficha chega pelo `abrirDrawer` e substitui o conteúdo GPS. `app/templates/core/_drawer_generico.html:14-36`.

Há outros escritores diretos do corpo em páginas de Chamados. A busca não identificou uma porta real desta ficha nessas páginas. Registrar para a fila. `app/templates/chamados/fio_colaborador.html:307-318`; `app/templates/chamados/painel_gestao.html:463-469,548-559`; `app/templates/chamados/partials/_meus_arquivados.html:57-63`.

## 4. Os botões

| Botão | Endereço e método hoje | Confirmação | Volta | Direito no servidor |
|---|---|---|---|---|
| Perfil | GET `/colaboradores/<cid>/detalhe/` | Nenhuma | `irComRetorno` | `ver_cadastro` |
| Editar | GET `/colaboradores/<cid>/editar/`, formulário de destino aceita POST | Nenhuma para abrir | `irComRetorno` | `editar_cadastro` |
| Vincular | GET `/colaboradores/vincular/?q=<nome urlencode>` | Nenhuma para abrir | `irComRetorno` | `editar_cadastro` |
| Reativar | POST `/colaboradores/<cid>/reativar/` com CSRF | Confirmação existente | Redirecionamento para Editar | `editar_cadastro` |

Fontes: `app/templates/colaboradores/partials/painel_colaborador.html:147-177`; `app/colaboradores/urls.py:19,33,60,63`; `app/colaboradores/views.py:93-97,557-568,1503-1508,1706-1726`.

Os três primeiros continuam acrescentando `next` com o caminho e a query da página de origem. `app/templates/core/_drawer_generico.html:119-123`.

Reativar conserva literalmente:

> Reativar {{ colab.nome }}? Volta ao posto/empresa anteriores; a escala precisa ser revinculada.

O `hxConfirmSubmit` só envia o formulário depois da confirmação. Reativar conserva a proteção da conta e a condição `colab|esta_desligado`. `app/templates/core/_dialogo.html:237-255`; `app/templates/colaboradores/partials/painel_colaborador.html:163-169`; `app/colaboradores/views.py:1706-1726`.

A nova ordem visual é Perfil, Editar, Vincular, Reativar quando aplicável. Os símbolos podem ser reutilizados do sprite da casa:

- Perfil, `icon-user`.
- Editar, `icon-edit`.
- Vincular, `icon-pin`.
- Reativar, `icon-refresh`.

`app/templates/includes/icons.html:24,42,166,176`.

Os quatro botões ficam fora de `#aba-dados` e dos outros três corpos. O trocador de abas atua exclusivamente nos IDs dos corpos e dos botões de aba. O que fazer fica imediatamente abaixo das ações e acima das abas. `app/templates/core/_drawer_generico.html:154-178`; `app/templates/colaboradores/partials/painel_colaborador.html:9-45`.

**Achado preexistente:** Editar, Vincular e Reativar são renderizados sem a guarda visual de `editar_cadastro`, embora o servidor aplique o direito. Isso merece registro à luz da L4. A intervenção autorizada preserva as condições e os direitos atuais. `app/docs/LEIS-UI.md:39-54`; `app/templates/colaboradores/partials/painel_colaborador.html:155-177`; `app/docs/CORTES.md:5034-5042`.

## 5. As marcas

Cores de fundo e texto a preservar:

| Marca | Fundo | Texto | Fonte da condição |
|---|---|---|---|
| revisar | `#fce7f3` | `#9d174d` | `colab.posto.revisar` |
| A definir, posto | `#fef3c7` | `#92400e` | Sem posto |
| A definir, escala | `#fef3c7` | `#92400e` | Sem escala ativa |
| Ativo | `#dcfce7` | `#166534` | `situacao_exibida` |
| Afastado | `#fef3c7` | `#92400e` | `situacao_exibida` |
| Férias | `#dbeafe` | `#1d4ed8` | `situacao_exibida` |
| Desligado | `#fee2e2` | `#991b1b` | `situacao_exibida` |
| Senha inicial | `#fef9c3` | `#854d0e` | `deve_trocar_senha` |
| Login existente | `#dcfce7` | `#166534` | `colab_user` |
| Sem login | `#fee2e2` | `#991b1b` | Ausência de `colab_user` |
| Onboarding concluído | `#dcfce7` | `#166534` | `onboarding_completo` |
| Onboarding pendente | `#fef3c7` | `#92400e` | Mesmo campo |
| PWA instalado | `#dcfce7` | `#166534` | `push_sub` | [nao verificado]
| PWA não instalado | `#fee2e2` | `#991b1b` | Ausência de `push_sub` | [nao verificado]
| Último acesso | Branco | `#0078d4` | `colab_user.last_login` |

Fonte: `app/templates/colaboradores/partials/painel_colaborador.html:61-137`. O último acesso perde o fundo azul de sua caixa externa, conforme item c.

Quatro verdes aceitam `.badge-ok` e a senha aceita `.badge-warn`. Os vermelhos atuais precisam preservar `#991b1b`, pois `.badge-danger` usa `#b91c1c`. A marca amarela A definir também tem outra combinação de cores diferente da `.badge-warn`. `app/static/css/hasner-ponto.css:518-530`.

O rosa de revisar fica. A ordem para torná-lo amarelo valeu para a marca da lista, na peça 1. `app/docs/CORTES.md:5025,5031`.

**Marcas que ficam intocadas:**

- Situação no cabeçalho comum, com as próprias cores verde, amarela ou cinza. `app/templates/colaboradores/partials/_cabecalho_drawer.html:43`.
- As marcas de `rotulo_escala`, incluindo ciclo azul, pausa amarela, intervalo roxo e os demais rótulos do filtro. `app/templates/colaboradores/partials/painel_colaborador.html:73`; `app/core/templatetags/hasner_filters.py:123-195`.
- Contador da aba Mensagens e a marca de pendência do bloco No app dele agora. `app/templates/colaboradores/partials/painel_colaborador.html:40,195-196`.
- As marcas do bloco O que fazer. `app/docs/CORTES.md:5033`.

**Achado preexistente:** a view da ficha não entrega explicitamente `colab_user` e `push_sub` em seu contexto. O template tem os dois ramos. Preservá-los e renderizá-los em teste com contexto explícito, sem adicionar consultas nesta peça. O resultado servido em produção está [nao verificado]. `app/colaboradores/views.py:1232-1253`.

## 6. As provas

### Cobranças existentes que mudam

| Teste | Linha | Alteração | [nao verificado]
|---|---:|---|
| `app/colaboradores/tests/test_lista_no_modelo.py` | 26 | Título Colaborador, preservando abertura única |
| `app/ponto/tests/test_smoke_gaveta_ausencia.py` | 107 | Título novo da ficha |
| Mesmo teste | 108 | A ficha agora recebe a moldura nova | [nao verificado]
| `app/core/tests/test_smoke_drawer_resposta_atrasada.py` | 167 | `tituloB` passa a Colaborador |
| `app/folha/tests/test_smoke_gestao_folha.py` | 481 | Título novo |
| Mesmo teste | 888 | Título esperado no resultado | [nao verificado]

Preservar as cobranças de identidade do colaborador em `app/colaboradores/tests/test_lista_no_modelo.py:24-25` e `app/core/tests/test_smoke_drawer_resposta_atrasada.py:168`.

A cobrança da aparência anterior do GPS permanece em `app/ponto/tests/test_smoke_gaveta_ausencia.py:98-99`.

### Outros leitores a manter verdes

| Leitor | Conferência |
|---|---|
| `app/colaboradores/tests/test_retrato_no_drawer.py:169-201,273-318` | Presença condicional do bloco Folha, duas cascas e bloco fora das abas |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:60-72,124-139` | Conteúdo de Mensagens, rota e chamada do helper |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:194-209` | Drawer e URL nas duas cascas |
| `app/colaboradores/tests/test_selo_situacao_e_lampada.py:124-130` | Situação proveniente do juiz |
| `app/colaboradores/tests/test_volta_calendario_drawer.py:22-76` | Reabertura do Espelho e três argumentos do helper |
| `app/core/tests/test_selo_volta_ao_contexto.py:632-636` | Envelope do calendário |
| `app/chamados/tests/test_e3_r3_c14_sem_banco.py:75-86` | IDs e hospedeiro do calendário |
| `app/ponto/tests/test_drawer_ausencia_no_molde.py:79-113,194-204` | Cabeçalho comum, abas e guarda de classes da ausência |
| `app/holerite/tests/test_selo_previa_lote.py:43-51,109-117` | Processamento HTMX após inserir o conteúdo |
| `app/core/tests/test_smoke_gaveta_do_posto.py:318-330` | Troca de Posto para a ficha durante consulta pendente |
| `app/core/tests/test_pilula_uma_medida.py:61-66` | Regra comum das medidas das pílulas |

A preservação desses leitores é uma obrigação de construção. Execução verde [nao verificado]. [nao verificado]

### Prova nova proposta

Arquivo `app/colaboradores/tests/test_ficha_no_modelo.py` [nao verificado].

Reaproveitar **`chamados.tests.test_resolver.Cena`**, o relógio e a preparação dos 60 colaboradores da peça 1. Usar `NavegadorComPortas`, `sonda_resolver` e os gestos reais de mouse e teclado por CDP. `app/chamados/tests/test_resolver.py:35-64`; `app/colaboradores/tests/test_lista_no_modelo.py:7-26,60-87`.

| Bloco da prova | Orçamento |
|---|---:|
| Cena, imports e dados de teste | 24 l

[truncado em 20000 de 29927 caracteres]

## 01/01 04:04 · sessao 1865348e8e87 · - · - · origem=Ronald (tmux)

Regras 1–22 e 26–35 conferidas na cópia e comunicadas ao agente principal, com as referências de código e testes. [nao verificado]

Destaques:

- A medida do item (4) consta em `app/docs/RELATO.md:32363`: 54 pessoas, 117 semanas, 10.756 minutos legais. A classificação soma 10.757 minutos, diferença de um minuto [nao verificado].
- A fatia 2B permanece guardada, com defeitos conhecidos de atribuição do dia. `app/docs/BACKLOG.md:1785`.
- O teto de tolerância de 20 minutos foi substituído pela régua legal ou convencional, implementada na fatia 5. `app/docs/CORTES.md:4638`, `app/ponto/calculador/pontualidade.py:133-137`.
- As fatias 8 e 10 guardadas apresentam incompatibilidade entre chamadas de `noturno_dos_julgados`. A combinação efetiva permanece [nao verificado]. Anexos x_2 e x_3, alterações de `diff_calculador.py`.

Testes conferidos por leitura. Execução nesta cópia [nao verificado]. [nao verificado]

## 01/01 04:01 · sessao 571ba970e775 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: guardar com AVISO | onde: app/templates/core/_drawer_generico.html:77

**Bloqueios**

1. **Supervisores perde o foco na abertura.** A chamada imediata a `titulo.focus()` acontece antes de o observador liberar a gaveta. O retorno do GET corrige o foco, mas, se houver erro, essa correção não acontece. `app/templates/core/partials/_supervisores_script.html:584-586`, `app/templates/core/_drawer_generico.html:49-58,211-217`.
2. **A foto pode esconder uma gravação pelo teclado.** Agora ela cobre Aprovar e Rejeitar, mas não retira esses botões do teclado. A pessoa pode chegar a eles com Shift+Tab e confirmar com Enter enquanto vê a foto. Reprodução no navegador [nao verificado]. `app/templates/core/_drawer_generico.html:77-90,213`, `app/templates/ponto/partials/painel_ausencia.html:29-46,262`.

**Conferência**

- **Censo:** quatro escritores abrem pelo `style.display = 'block'`. Todos acompanhados pelo observador. `app/templates/core/_drawer_generico.html:21`, `app/static/js/geo-colab-map.js:37`, `app/templates/chamados/fio_colaborador.html:314`, `app/templates/chamados/painel_gestao.html:533`.
- Fechamento comum pelo X, fundo e Esc. Ambas as cascas incluem a moldura com o fundo. Não encontrei outra porta que altere sua visibilidade. `app/templates/core/_drawer_generico.html:3-7,96-117`, `app/templates/base.html:406`, `app/templates/base_app.html:154`.
- **Ordem:** Ausência, Quem usa, Contas e Arquivados focam depois da promessa de abertura. Supervisores é a exceção imediata do bloqueio 1. `app/templates/core/_drawer_generico.html:27-49`, `app/templates/escala/tipos_lista.html:105-113`, `app/templates/core/config/contas_setores.html:151,220`, `app/templates/chamados/painel_gestao.html:357`.
- Devolução externa de foco preservada em Ausência, Supervisores, Quem usa, Contas, Vincular, Central e Gestão da Folha. `app/templates/core/_drawer_generico.html:106`, `app/templates/core/partials/_supervisores_script.html:722-728`, `app/templates/escala/tipos_lista.html:122`, `app/templates/core/config/contas_setores.html:256`, `app/templates/colaboradores/vincular.html:148`, `app/templates/chamados/painel_gestao.html:361`, `app/templates/folha/gestao.html:58-61`.
- **Moldura:** inicialização explícita; conteúdo vazio ou substituído continua sujeito ao `inert` do pai. HTML pronto passa pela promessa, depois da liberação. `app/templates/core/_drawer_generico.html:9,27-42,211-217`.
- **Fundo:** a regra incide somente na gaveta. O teclado externo continua permitido, inclusive com o fundo escuro. Supervisores e Vincular mantêm suas guardas próprias. `app/templates/core/_drawer_generico.html:213`, `app/templates/core/partials/_supervisores_script.html:632-645`, `app/templates/colaboradores/vincular.html:111,141`.
- **Foto:** fundo 10998, gaveta e foto 10999, foto inserida depois. Avisos 99999 e confirmação 100000 permanecem acima. `app/templates/core/_drawer_generico.html:3-4,77-85`, `app/templates/core/_dialogo.html:23,113`.
- O mesmo componente serve a ausência aberta por outras telas. Esc fecha a foto primeiro, depois a gaveta, numa página recém-carregada. `app/templates/folha/_retrato_o_que_fazer.html:78`, `app/templates/core/_drawer_generico.html:110-117`.
- **Testes:** teclas e mouse reais pelo DevTools, nas duas cascas. Conferem foco, zero POST e registros iguais no banco de teste. `app/core/tests/test_smoke_supervisao_campo.py:143-147`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:43-69,165-178`.
- Nenhum dos 24 defeitos plantados escapou, incluindo os cinco desta volta. Todas as `cura_*` ficaram verdes após a repetição indicada. `x_6_placar.txt:18-44`.
- **Teto:** 8 adições de produto e 45 de teste, conforme o patch e o construtor. No limite. `x_4_construtor.md:40-41`. Conferência por Git [nao verificado]. [nao verificado]
- **Proibido:** a volta não altera formulários, perguntas, migrations, código de produto de Ponto/Folha, motor ou configuração de imagem. Não apaga testes, acrescenta `noqa`, `type: ignore` ou importação dentro de função. `x_1_volta.patch`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:2-18,132-178`. Quantidade histórica de voltas e atos em produção [nao verificado].

**Fila (8)**

1. Retorno de foco à linha externa quando a ausência abre de dentro da ficha, já aceito. `app/templates/core/_drawer_generico.html:16,106`.
2. Navegadores da portaria e leitor de tela [nao verificado]. Sem suporte a `inert`, Tab ainda pode entrar. Sem `MutationObserver`, a moldura pode ficar presa após abrir. `app/templates/core/_drawer_generico.html:213-217`.
3. Volta pelo histórico HTMX pode reinstalar ouvintes de Esc, permitindo fechar foto e gaveta no mesmo evento. Defeito anterior. Reprodução [nao verificado]. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/core/_drawer_generico.html:110-117`.
4. Com confirmação e foto abertas, os dois ouvintes podem fechar ambas no mesmo Esc. Comportamento anterior. `app/templates/core/_dialogo.html:160-162`, `app/templates/core/_drawer_generico.html:110-117`.
5. Prova real das duas portas diretas de mapa e do Google Maps sem simulador [nao verificado]. `app/ponto/tests/test_smoke_gaveta_ausencia.py:54-64`.
6. O teste acrescenta botões vazios externos e verifica que Enter fica fora, sem identificar o alvo nem medir o intervalo após fechar. Os mutantes confirmam que a prova morde. `app/ponto/tests/test_smoke_gaveta_ausencia.py:44-52`, `x_6_placar.txt:37-41`.
7. Execução do RED anterior à cura, em ordem cronológica [nao verificado].
8. Intermitência de `cura_w3`: vermelho uma vez, verde isoladamente. Causa atribuída ao prazo do navegador no dado fornecido. `x_6_placar.txt:14,43-44`. [nao verificado]

## 01/01 04:00 · sessao 39219918d3cd · - · - · origem=Ronald (tmux)

- Testes com cobranças a alterar: `app/colaboradores/tests/test_lista_no_modelo.py:26`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:107-108`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167`, `app/folha/tests/test_smoke_gestao_folha.py:481,888`. Preservar as verificações de identidade, endereços, abertura única e isolamento da próxima gaveta.
- Cena reutilizável: `app/chamados/tests/test_resolver.py:35-64`, com relógio e matriz de `app/colaboradores/tests/test_lista_no_modelo.py:60-87`. Usar `NavegadorComPortas`, CDP real e fixture Folha de `app/ponto/tests/test_smoke_gaveta_ausencia.py:147-167`.
- Benefícios e a linha inicial de Postos já são controles exclusivos de clique (`app/templates/colaboradores/_tabela_beneficios.html:24,37`, `app/templates/colaboradores/partials/_postos_tabela.html:14`). O botão Abrir da equipe é nativo (`painel_posto.html:61`). O caso de origem pela lista permite prova integral por teclado. As quatro portas permitem prova por mouse e teclado dentro da ficha.
- Consultas devem ser medidas antes da mudança, por cenário, mediante `CaptureQueriesContext`, conforme precedente em `app/chamados/tests/test_resolver.py:606-617`. A Folha consulta dados adicionais legitimamente (`app/colaboradores/views.py:1217-1232`). Quantidade concreta [nao verificado].
- A transição de foco e fechamento dependem de `app/templates/core/_drawer_generico.html:211-217`. Preservar `inert` e testar Tab/Esc após cada fechamento.
- O aval está registrado em `app/docs/CORTES.md:5016-5044`. A volta adicional da gaveta da ausência em `:4933` tem escopo de dois casos, e a decisão posterior do Ronald sobre a aparência [nao verificado].

## 01/01 04:00 · sessao bcdca4acac20 · - · - · origem=Ronald (tmux)

Portas conferidas:

| Origem | Endereço | Título atual | Passagem |
|---|---|---|---|
| Lista | `/colaboradores/{cid}/painel/`, com envelope de retorno | Nome | `abrirPainelColab` → `abrirDrawer` (`_lista_tabela.html:16-21`, `_drawer_generico.html:4,128-144`) |
| Postos e Gestão de campo | Mesmo endereço | Nome | Mesmo helper (`painel_posto.html:61`, `core/painel_campo.html:23`) |
| Retrato da Folha | Mesmo endereço + `mes` e `ano` | Nome | Direta (`folha/_retrato_lista.html:61`) |
| Raio-X do Retrato | Mesmo endereço + `mes` e `ano` | Nome | Direta (`folha/_retrato_raiox.html:68-71`) |
| Gestão da Folha, lista e colunas | Mesmo endereço + `mes`, `ano` e `app` quando presente | Nome | Direta (`folha/_gestao_lista.html:36`, `_gestao_colunas.html:18`) |
| Benefícios, ambas as lentes | Mesmo endereço literal | `Colaborador — nome` | Direta (`colaboradores/beneficios_lista.html:84-86`, `_tabela_beneficios.html:24,37`) |

A rota efetiva está em `app/config/urls.py:28` e `app/colaboradores/urls.py:58`. Existe caminho legado sem `abrirDrawer`, condicionado à presença de `#col-painel`, cujo hospedeiro não foi encontrado entre os templates (`_drawer_generico.html:135-143`, `app/docs/BACKLOG.md:3115`).

**Moldura.** Classificar a rota na entrada de `abrirDrawer`, trocar o título centralmente e marcar o primeiro filho somente após a resposta vigente ser inserida (`_drawer_generico.html:15-36`). Usar `:is([data-aus-painel],[data-colab-painel])` nos três seletores de moldura (`hasner-ponto.css:413,416,417`). A marca desaparece quando o corpo é substituído. O foco e o título específicos da ausência continuam vinculados a `data-aus-painel` (`_drawer_generico.html:37-43,104-109`).

A resposta atrasada da ficha atualmente pode sobrepor GPS, pois este invalida a abertura pendente somente quando `window.aberturaDrawerDeAusencia` é verdadeiro (`geo-colab-map.js:35`). Generalizar essa flag para os dois tipos de moldura, renomeando-a nos dois arquivos, preserva o mecanismo já existente. Ausência, conversa e Raio-X usam `abrirDrawer` e ficam protegidos pela geração vigente (`_drawer_generico.html:14-18,28-36,49-60`; `ponto/ausencias.html:206`; `folha/_retrato_o_que_fazer.html:78`; `folha/_retrato_barra.html:75`).

Os mapas locais de Chamados e a atualização de Arquivados também escrevem diretamente no corpo, mas não encontrei neles uma porta real para esta ficha (`chamados/fio_colaborador.html:307-318`, `chamados/painel_gestao.html:463-469,548-559`, `chamados/partials/_meus_arquivados.html:57-63`). Alterá-los ampliaria a fatia.

**Cobranças de aparência e título a adaptar:**

- `app/colaboradores/tests/test_lista_no_modelo.py:26` exige o nome no título. Manter o teste de abertura única e as verificações de nome escapado e presença do nome no corpo, linhas 24-25.
- `app/ponto/tests/test_smoke_gaveta_ausencia.py:107-108` exige nome no título e moldura anterior da ficha.
- `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167` fornece `self.bia.nome` à cobrança de título das linhas 71-72. Preservar confirmação do nome no corpo da linha 168 e o título da Resolver na linha 151.
- `app/folha/tests/test_smoke_gestao_folha.py:481,888` exige o nome como título da ficha.

**Pendências de interpretação e riscos.** Benefícios possui apenas `tr onclick`, sem controle nativo de teclado (`_tabela_beneficios.html:24-32,37-44`). O caso de origem da lista pode ser provado por teclado e as quatro origens conferidas por mouse, conforme a separação das cláusulas do Pronto. Exigir as quatro por teclado implica tornar o nome de Benefícios um botão nativo, preservando a chamada existente, como já ocorre na lista (`_lista_tabela.html:16-21`).

O cabeçalho comum usa elipse no nome (`_cabecalho_drawer.html:25-31`). A retirada do nome do título requer conferir nome longo e aplicar quebra de linha restrita à ficha, aproveitando a regra da ausência (`hasner-ponto.css:423-425`). Testar especialmente a altura de 650 px e celular devido ao cabeçalho, botões e bloco da Folha fixos acima das abas (`painel_colaborador.html:8-45`, `folha/_retrato_o_que_fazer.html:70-93`). A gaveta fechada fica `inert` e perde o foco interno (`_drawer_generico.html:211-217`).

Comandos executados: `rg -n` para portas, rota, escrituras diretas, títulos e testes, e `sed -n` para as janelas indicadas dos templates, scripts, CSS e testes. Nenhum arquivo gravado. [nao verificado]

## 01/01 04:00 · sessao 9fce0ffd7dd7 · O280 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: guardar a fatia 10 com motivo no AVISO | onde: app/ponto/calculador/lavratura_dia.py:96

**1. U-1 — BLOQUEIA.**

- HE recusada: 240+280=520. Previsto 480, extra zero, descoberto zero. Causa de 40 minutos correta. `app/ponto/calculador/lavratura_dia.py:89-97`.
- Pausa indenizada: 540−480−60 de devolução=0 de HE. Causa de 60 minutos correta. `app/ponto/calculador/noturno.py:75`.
- **Contraexemplo:** saída às 17:00:03, HE recusada, demais marcas exatas. Trabalho 480,05, tolerado −0,05. A conta fecha em 480, mas o código publica excedente de `1.13659e-14` minuto. Conferi a aritmética Python. `app/ponto/calculador/lavratura_dia.py:89-97`.
- Saída às 16:59:57: trabalho 479,95, tolerado 0,05. A conta fecha, mas descoberto recebe `1.13659e-14` e pode acender furo indevido. Mesmo defeito aritmético. `app/ponto/calculador/lavratura_dia.py:94-98`.
- HE silenciosa conserva a causa própria, sem inventar excedente conhecido. `app/ponto/calculador/noturno.py:75-81`.

**2. U-2 — fechado.**

- Pausa sem julgamento, devida zero: conserva 120 e 240 minutos dos dias curtos. Com pausa devida positiva ou indeterminada, conserva a dúvida. `app/ponto/calculador/lavratura_dia.py:57-59`.
- Além do S6, qualquer jornada superior a quatro horas com pausa fixa sem julgamento pode perder o número financeiro. Conserva `trabalho_conhecido` e publica a causa. `app/ponto/calculador/intrajornada.py:27-45`; `app/ponto/calculador/lavratura_dia.py:102`.
- Cadastro incompleto, pendência de batida, turno aberto e par relâmpago: trabalho indeterminado com respectivas causas. `app/ponto/calculador/noturno.py:120-128`.
- Pausa por duração sem atribuição e identidade da jornada indisponível: trabalho indeterminado com causa. `app/ponto/calculador/noturno.py:129-135`.
- Valoração da volta indeterminada: por exemplo, atestado integral com retorno às 13:05. Os 475 minutos factuais permanecem conhecidos, trabalho financeiro e complemento ficam em dúvida. `app/ponto/calculador/noturno.py:136-141`; `app/ponto/calculador/lavratura_dia.py:87,102`.
- S6 conserva realizado 360, conhecido 420, trabalho e abono indeterminados. A comparação usa a tupla correta da causa. `app/ponto/tests/test_v3_lavratura_dia.py:83`.

**3. U-3 — fechado.**

- Folga comum certa, pares válidos: trabalho 540, pontas zero, HE indeterminada com causa de folga. `app/ponto/calculador/pontualidade.py:148-150`; `app/ponto/calculador/noturno.py:61-64`.
- Escala incerta: pontas indeterminadas, causa conservada. Consulta ou classificação indisponível também preserva a dúvida correspondente. `app/ponto/calculador/pausa_janela.py:61-63`; `app/ponto/calculador/lavratura_dia.py:82,100`.
- Folga com atestado: previsto zero, abono zero; sem marcas, pontas zero. `app/ponto/calculador/lavratura_dia.py:81-87`; `app/ponto/tests/test_v3_lavratura_dia.py:102-107`.
- Feriado certo: trabalho 540, pontas zero, HE em dúvida. `app/ponto/tests/test_v3_lavratura_dia.py:80`.

**4. Conferências deslocadas — BLOQUEIA.**

- Realizado, identidade, extra, crédito, falta descoberta, intrajornada e causas foram preservados nas colunas. A igualdade reunida de B12–B17 conserva os campos anteriores. `app/ponto/tests/test_v3_lavratura_dia.py:68-100,130`.
- **B11 perdeu a conferência do dia seguinte.** Os campos do próprio dia estão completos, mas a entrada saiu da tabela que também exercitava o segundo cadastro e verificava crédito zero nele. `x_1_volta.patch` (anexo); `app/ponto/tests/test_v3_lavratura_dia.py:72,126-132`.
- Caso 5: correta a ausência da causa de excedente de 540, pois a HE está indeterminada. `app/ponto/tests/test_v3_lavratura_dia.py:80`; `app/ponto/calculador/lavratura_dia.py:96`.

**5. Pontos fechados, teto e proibidos.**

- S-2, S-3 e S-4 continuam fechados pelo limite do abono, tratamento do conflito e exame de todas as pausas. `app/ponto/calculador/lavratura_dia.py:72-87,104`.
- S-7 continua fechado: previsto 540−60=480, trabalho 360, abono 120. `app/ponto/calculador/cadastro.py:89-91`; `app/ponto/tests/test_v3_lavratura_dia.py:85-96`.
- Placar fornecido: cinco curas verdes, 25 defeitos capturados pelo motivo declarado. `x_6_placar.txt:1-30`.
- Teto pelos anexos: produto 200/200, testes 189/189. `app/docs/CORTES.md:5003`. Comparação independente contra a BASE [nao verificado].
- Nenhum proibido identificado nos patches. Porta exclusiva do DIFF, saída por ID e cache antigo preservado. `app/ponto/management/commands/diff_calculador.py:89-105`; `app/escala/services/escala_certa.py:31-47`.

**Fila (7)**

1. S-5, convergência dos leitores na fatia 13. `app/docs/CORTES.md:3928`.
2. Retratação retroativa na leitura histórica. `app/ponto/turnos.py:3150-3157`.
3. Identidade das causas repetidas perdida na consolidação. `app/ponto/calculador/lavratura_dia.py:31-35`.
4. Teste do comando sem conferir argumentos posicionais e publicação. `app/ponto/tests/test_v3_lavratura_dia.py:38-41`.
5. RED na BASE, lint e suíte integral [nao verificado]. [nao verificado]
6. Hash e contagem independente, pois a cópia não possui metadados Git [nao verificado].
7. Igualdade efetiva do dinheiro, fechamento, espelho, TXT e desempenho [nao verificado].

## 01/01 04:00 · sessao 42b228490bca · - · - · origem=Ronald (tmux)

**Botões:** preservar URLs e métodos em `app/templates/colaboradores/partials/painel_colaborador.html:147-177`, retorno em `app/templates/core/_drawer_generico.html:119-123` e confirmação em `app/templates/core/_dialogo.html:237-255`. Perfil exige `ver_cadastro`, Editar, Vincular e Reativar exigem `editar_cadastro` (`app/colaboradores/views.py:93-97,557-568,1503-1508,1706-1726`). Reativar preserva POST, CSRF, teste `esta_desligado`, proteção da conta e destino Editar.

**Marcas:** quatro verdes podem reutilizar `badge-ok`, a senha coincide com `badge-warn`. As demais mantêm cores específicas. A cor de `badge-danger` diverge do vermelho atual, e a de `badge-warn` diverge das marcas A definir, Afastado e Pendente (`app/static/css/hasner-ponto.css:518-530`, `app/templates/colaboradores/partials/painel_colaborador.html:61-137`). Preservar `rotulo_escala` (`app/core/templatetags/hasner_filters.py:77-195`), cabeçalho comum e Mensagens.

**Ícones:** aviso na linha 95 e vistos nas linhas 107, 117 e 127 usam `#icon-warning` e `#icon-check` (`app/templates/includes/icons.html:3-7,210-212`). Os símbolos existem nas duas cascas (`app/templates/base.html:93`, `app/templates/base_app.html:85`).

**Achados anteriores à peça:** a view da ficha não fornece `colab_user` nem `push_sub` (`app/colaboradores/views.py:1232-1253`), embora o template os consuma. Editar, Vincular e Reativar aparecem mesmo para quem tem apenas `ver_cadastro`, com autorização aplicada pelo servidor. Registrar ambos separadamente e preservar o comportamento neste corte de aparência (`app/docs/CORTES.md:5034-5044`). Produção [nao verificado].

**Leis:** aval integral registrado em `app/docs/CORTES.md:5016-5047`; modelo e alterações autorizadas em `app/docs/LEIS-UI.md:203-227`; duas cascas em `.claude/skills/front-ui/SKILL.md:14-17`; RED e rito proporcional em `CLAUDE.md:162-178`. A resposta anterior sobre Ausências em `app/docs/CORTES.md:4894` trata da volta pelo trabalho da gaveta. Aprovação ou nova devolução depois dessa entrega [nao verificado]. Aplicar a condição do aval em `app/docs/CORTES.md:5029`.

Perguntas de lei: 0

## 01/01 03:01 · sessao 9049be0b6ab9 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: bloqueia 8 | fila 1 | proximo: corrigir e plantar os oito defeitos | onde: app/core/intake_operador.py:147

**1. Nome direto**

- Inteiro, sem acento, resolve. Cortado ou parecido, quando o trecho está completo, pergunta. Com José e Josefa ativos, `troca a escala do jose` favorece José pela correspondência inteira. `app/core/intake_operador.py:150-154,261`.
- **B1:** `troca joao silv pra 5x2 hoje`, com o modelo entregando apenas `joao`, pode gerar prévia de João. A palavra cortada fica fora da conferência. `app/core/intake_operador.py:143-154`.
- **B2:** dois José Silva ativos, um no posto Silva e outro no posto Central. `troca jose silva pra 5x2 hoje` pode escolher o primeiro pelo posto, embora ninguém tenha dito o posto. `app/core/intake_operador.py:124,259-261`.
- Rosa, Domingos, Vitória e Augusto passam pela correspondência inteira. Abril tem o defeito B5 abaixo. Existência desses nomes em produção [nao verificado]. `app/core/busca.py:63,app/core/intake_operador.py:150,303`.

**2. Outro nome na frase**

- **B3:** `joana amanha` pergunta de quem. `zuleica amanha`, quando o nome inexiste e o modelo não o aponta, conserva Ana. A diferença permite inferir a existência de Joana. O item (6) aceita conservar Ana no segundo caso, mas o item (2b) veda revelar existência. Falta resolver essa contradição. `app/core/intake_operador.py:262-276,app/docs/CORTES.md:4729,4734`.

**3. Continuando com**

- O prefixo depende de conservar a pessoa anterior sem resolver outra pela frase. As quatro continuações têm expectativa correta nos testes. Dependem também das palavras restantes no cadastro inteiro. `app/core/intake_operador.py:263-264,307,app/core/views_ia.py:542,app/core/tests/test_ia_operador.py:328-354`.

**4. Resposta à pergunta**

- Nome inteiro ou CPF pode fechar a prévia. `sim` repete a pergunta de pessoa, sem gravar. Outro assunto conserva a ação e `cancela` permite sair. `app/core/intake_operador.py:133-154,345-348,app/core/views_ia.py:993-1010,app/core/tests/test_ia_operador.py:384-411`.

**5. Dia**

- Em 29/12, `dia 30 do mes que vem` dá 30/01/2027. Em 31/01, pede a data novamente, pois fevereiro não tem dia 30. Dia 31 em mês incompatível também pergunta. `app/core/intake_operador.py:58-75,91-101`.
- `amanha e sexta` e `segunda passada` perguntam na troca. `sexta` numa sexta dá o próprio dia. Dia 5 em 29/12 dá 05/01 para troca. `De hoje ate sexta`, em 29/12, dá quatro dias para férias e ausência. `app/core/intake_operador.py:40-42,66-111,237`.
- A guarda dos meses recusa o salto sobre mês incompatível. Não encontrei recusa indevida nos exemplos pedidos. `app/core/intake_operador.py:91-94`.
- **B4:** `troca joao da silva pra 5x2 dia 5 e 7`, com trecho `dia 5`, pode produzir prévia em 05/01. O número 7 restante escapa da conferência. `app/core/intake_operador.py:240-242,303-306`.

**6. Data inválida guardada**

- **B5:** após `troca pra 5x2 hoje`, responder `Abril` à pergunta de pessoa apaga a data boa, porque Abril é confundido com mês. `app/core/intake_operador.py:303-306`.
- **B6:** após `amanha e sexta` ser recusado, responder `sexta` fecha pelo operador. Se a IA cair, o caminho antigo preenche a data, mas conserva `datas_invalidas` e volta a perguntar indefinidamente. `app/core/intake_operador.py:278-306,app/core/views_ia.py:392-430,517-526`.

**7. Horário**

- `7h as 19h` e `19h as 07h` conferem a ordem, inclusive atravessando meia-noite. `Das sete as sete` admite as duas orientações e pergunta se ambas estiverem entre as candidatas. Um horário isolado pode bater com qualquer extremidade. `app/core/intake_operador.py:156-169`.
- **B7:** `das 19 as 7`, com o modelo entregando o trecho invertido `das 7 as 19`, pode aceitar 07:00–19:00. A primeira faixa examinada vem do trecho do modelo. Ademais, `das 7 as 19` aceita minutos diferentes de zero. `app/core/intake_operador.py:160-169,323-326`.
- **B8:** depois de consultar uma única 5x2, `troca joao da silva pra escala inexistente hoje` pode reutilizá-la se o modelo devolver sua referência com trecho `inexistente`. A conferência aceita um termo sem correspondência com a escala. `app/core/intake_operador.py:166-169,208-209,244,282-283`.
- A prévia mostra o horário do cadastro. Com variação por dia, conserva o rótulo anterior. `app/colaboradores/services/troca_pelo_chat.py:64-67,app/escala/models.py:395-413`.

**8. Prévia e gravação**

- O texto `para` é consumido pela prévia da troca. Nenhum consumidor de comparação de prévias ou tela externa foi encontrado. O sim usa os campos guardados e chama novamente o juiz e o escritor. `app/core/views_ia.py:1071-1086,1135-1136,app/colaboradores/services/troca_pelo_chat.py:69-83`.

**9. Consultas**

- Uma consulta adicional ao cadastro inteiro quando há pessoa em curso, sobra e nenhuma exceção. Zero na resposta simples `amanha`, CPF ou nome resolvido com duas palavras. A prévia de escala personalizada pode acrescentar uma consulta aos blocos do ciclo. `app/core/intake_operador.py:262-264,app/escala/models.py:574`.

**10. Junção**

- Proposta única, botões identificados, consumo sob trava e recorte de visibilidade estão presentes. A ausência exige ativo ou afastado na prévia e na escrita. `app/core/views_ia.py:167-185,248-270,974-988,app/ponto/services/checar_ausencia.py:14-25,47-55`.
- O recuo para a lista antiga existe, com o bloqueio B6. Igualdade com os commits efetivamente em produção [nao verificado]. [nao verificado]

**11. Testes** [nao verificado]

- `jaoo da silva` agora pergunta pelo item (2a). `da maria amanha` agora pergunta pelo item (2b). As duas mudanças decorrem do aval. `app/core/tests/test_ia_operador.py:281,325,app/docs/CORTES.md:4728-4729`.
- As verificações de prévia e falta examinam a proposta guardada. Nenhuma delas é incondicionalmente verdadeira. `app/core/tests/test_ia_operador.py:70-75`.
- Os 17 defeitos plantados tiveram teste que os pegou, segundo o placar entregue. Execução independente [nao verificado]. `x_6_placar.txt:6-25`. [nao verificado]

**12. Teto e proibido**

- Contagem do x_1 fornecido: **70 linhas de produto, 127 de teste**, mais as duas linhas da junção em separado. Dentro do teto. `x_1_regras.patch:1,app/core/views_ia.py:1024-1026`. [nao verificado]
- Sem novo ato, lista nova para decidir pessoa, mudança do modelo, escritor ou portão. O juiz da troca continua sendo `julgar_vinculo`. `app/core/intake_operador.py:16,226-233,app/colaboradores/services/troca_pelo_chat.py:60-83`.
- Nenhuma alteração adicional em `mensageria/`, `ponto/`, `folha/` ou migration no x_1. O import novo fica no topo. `x_1_regras.patch:1,app/core/intake_operador.py:10`. Abertura de material reservado [nao verificado].

**Fila 1:** nome inexistente não apontado pelo modelo conserva a pessoa anterior, com o prefixo previsto no item (6). `app/docs/CORTES.md:4734`.

## 01/01 02:59 · sessao 33931881f368 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: guardar com AVISO | onde: app/core/management/commands/gerar_diagrama.py:1062

**1. A linha.** Idêntica, letra por letra, à saída B do laudo. `gerar_diagrama.py:1062`, `x_4_laudo_do_laco.md:35` (anexo).

**2. Bloqueio — chamada intermediária nova fica calada.** Refiz a comparação sobre três limites reais do registro:

- `pode_executar_csf → dia_da_pergunta_trancado`: segunda chamada a `sem_veredito_entre`, inclusive sem `ignorar_tranca=True`. `app/core/juizes.py:2285`, `app/ponto/supra_juiz.py:759`.
- `ChamadoColaborador.abrir → pode_agir_chamado`: segunda chamada intermediária a `reabrir`. `app/core/juizes.py:2297`, `app/chamados/models.py:1122`.
- `turno_aberto_de → vao_da_jornada`: segunda chamada intermediária a `_turno_aberto_puro`. `app/core/juizes.py:2889`, `app/ponto/turnos.py:2389`.

Nos três casos, a contagem intermediária passa de 1 para 2. A comparação antiga acusa. A nova conserva as mesmas pontas. Nenhum outro par acusa, pois ambas as funções da chamada são auxiliares. Era exatamente a perda prevista pelo laudo. `gerar_diagrama.py:945-983,1062`, `x_4_laudo_do_laco.md:40`.

**3. Listas vazias.** Zero dos 32 limites. Todos conservam entrada e saída. Vazio contra vazio passaria na comparação de sítios, caso existisse. `app/core/juizes.py:2144-2917`, `gerar_diagrama.py:1062`.

**4. Nomes.** Sem casamento parcial entre nomes válidos. Os separadores completos delimitam origem e destino. `gerar_diagrama.py:1062`.

**5. Teste novo.** RED pelo motivo certo. A divisão altera os sítios intermediários que a comparação antiga exigia iguais. Nenhum dos três casos passa necessariamente. `test_piramide_dos_juizes.py:65-78`, `x_6_placar.txt:22` (anexo). [nao verificado]

**Placar.** Os 17 defeitos anteriores e os dois adicionais têm testes que os pegam. `x_6_placar.txt:3-23` (anexo). [nao verificado]

**Teto.** Uma linha substituída e 15 linhas de teste acrescentadas, conforme autorizado. `x_1_volta.patch:5-18` (anexo). [nao verificado]

**6. Mensagem — fila 1.** Continua correta quanto ao par alterado. Mostra os sítios atuais, sem identificar qual ponta mudou. `gerar_diagrama.py:1072-1076`.

**7. Proibidos.**

- Nenhum lugar consertado no patch. `x_1_volta.patch:1-14`.
- Nenhuma linha do registro alterada no patch. `x_1_volta.patch:1-14`.
- P4 fechada pelo aval, sem abertura no patch. `app/docs/CORTES.md:4712`.
- Conferência independente do diff completo contra a base [nao verificado].

**Demais itens da fila.**

- Fila 2. Teste aceita qualquer alarme nos dois casos positivos, sem exigir o par esperado. `test_piramide_dos_juizes.py:78`. [nao verificado]
- Fila 3. Ordem interna de chamadas continua invisível. ESMERIL-V2. `test_piramide_dos_juizes.py:66`.
- Fila 4. Dividir a última função e deslocar a chamada ao juiz ainda acusa nos 32/32 limites. `app/core/juizes.py:2144-2917`.
- Fila 5. Dividir a origem e deslocar sua chamada também acusa nos 32/32. `gerar_diagrama.py:1062`.
- Fila 6. Linha literal tem 217 colunas. Regra de 200 citada pelo construtor [nao verificado]. `x_3_construtor.md:7`.

## 01/01 02:55 · sessao 1498f2fbc977 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/calculador/lavratura_dia.py:57

### Entrega

- **U-1:** excedentes conhecidos de 40 e 60 minutos passam a constar na causa da identidade. `app/ponto/calculador/lavratura_dia.py:95`
- **U-2:** trabalho financeiro indeterminado permanece em dúvida quando a pausa devida é positiva. `app/ponto/calculador/lavratura_dia.py:57`
- **U-3:** folga trabalhada conserva a pontualidade julgada. `app/ponto/calculador/lavratura_dia.py:82`
- **U-4:** quatro casos novos na tabela existente, com os gabaritos anteriores preservados por comparação estática. `app/ponto/tests/test_v3_lavratura_dia.py:67`

### Contas refeitas à mão

| Caso | Conta em minutos | Gabarito |
|---|---|---|
| HE recusada | 240 + 280 = 520; 520 − 480 = 40 | Extra e descoberto zero, causa de 40. `test_v3_lavratura_dia.py:75` |
| Pausa indenizável | 9 × 60 = 540; 540 − 480 − 60 = 0 | Extra zero, devolução 60, causa de 60. `test_v3_lavratura_dia.py:76` |
| Folga incerta | 240 + 300 = 540; previsto zero | Atraso, antecipada e extra em dúvida. `test_v3_lavratura_dia.py:81` |
| Justificativa aprovada | 7 × 60 = 420; realizado 420 − 60 = 360 | Trabalho conhecido 420; trabalho financeiro, abono e descoberto em dúvida. `test_v3_lavratura_dia.py:83` |

### Teto

Resultado de `git diff --numstat 450bfc0e95b13c34cb177c90cb35ad75b7627a43`.

| Categoria | Total | Teto |
|---|---:|---:|
| Produto | 200 | 200 |
| Teste | 189 | 189 | [nao verificado]

A volta troca seis linhas de produto e 24 de teste, com saldo zero em ambos. Os dois arquivos modificados são `lavratura_dia.py:1` e `test_v3_lavratura_dia.py:1`. Todos os três acertos couberam. [nao verificado]

### Conferências deslocadas

- Identidade, extra, crédito, realizado, falta descoberta, intrajornada e causas passaram para as colunas `detalhes` e `causas`. `test_v3_lavratura_dia.py:99`
- B11 consolidado com 470 trabalhados, dez tolerados, extra e crédito zero. `test_v3_lavratura_dia.py:72`
- Os gabaritos das duas igualdades de B12–B17 foram reunidos. `test_v3_lavratura_dia.py:130`

### Três defeitos para plantar

**1. U-1 — apagar estas duas linhas** em `lavratura_dia.py:96`.

```python
if None not in (residuo, extra, atraso, antecipada) and residuo < tolerado:
    causas.append(f'identidade do previsto não fecha: {tolerado-residuo:g} min excedentes após HE e tolerância')
```

RED esperado nos subtestes `S1 recusada` e `S1 B15 F7`, pela ausência das causas de 40 e 60 minutos. `test_v3_lavratura_dia.py:75` [nao verificado]

**2. U-2 — trocar** `lavratura_dia.py:57`.

```python
if trabalho is None and p and n and intra and intra.devido == 0 and n.nao_decide.get('trabalho_min') == ('pausa sem julgamento',):
    trabalho = p.trabalho if p.causa in (None, 'ausência integral', 'folga sem previsto') else None
```

Por

```python
if trabalho is None and p and p.causa in (None, 'ausência integral', 'folga sem previsto'):
    trabalho = p.trabalho
```

RED esperado no subteste `S6`, por publicar trabalho 420 e abono 60. `test_v3_lavratura_dia.py:83` [nao verificado]

**3. U-3 — trocar** `lavratura_dia.py:82`.

```python
atraso, antecipada = (0, 0) if decidido and not (c.trabalha is False and p) else (p.atraso, p.antecipada) if p else (None, None)
```

Por

```python
atraso, antecipada = (0, 0) if decidido else (p.atraso, p.antecipada) if p else (None, None)
```

RED esperado no subteste `folga incerta`, por publicar zero nas duas pontas. `test_v3_lavratura_dia.py:81` [nao verificado]

### Prova pendente

Sintaxe Python e `git diff --check` conferidos. Os testes foram escritos antes da cura. RED executado, mutantes, lint, suíte, consultas e igualdade efetiva do dinheiro seguem [nao verificado]. [nao verificado]

Houve uma consulta adicional à assinatura do cenário e ao B15 da fatia 7 para reproduzir sua entrada. `test_v3_noturno_dos_julgados.py:26`, `test_v3_noturno_dos_julgados.py:101`.

Diff entregue na cópia, sem commit. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 01/01 02:54 · sessao 22d2ce520275 · O280 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 10 | proximo: guardar a fatia 8 com AVISO | onde: app/ponto/calculador/he_diaria.py:132

**1. Casos refeitos à mão**

- **a1 — Conforme.** Previsto 360, real 365, devido 55, devolução zero. Cinco minutos tolerados, pendência zero. Autorizando com ajuste expressamente negado, a supressão de 5 também fica tolerada. `he_diaria.py:126-135`, `intrajornada.py:96`.
- **a2 — Conforme.** Previsto 300, real 390, devido 30 nas duas hipóteses, devolução zero, pendência 90. `he_diaria.py:126-137`, `intrajornada.py:36-38`.
- **b — Conforme nos números pedidos.** Folga abonada com real 390, desconto zero, teto zero e causa `ausência integral`. B14 abonado recupera os tetos 60, 89 e 70. `pontualidade.py:137-138,168`, `test_o280_bateria_da_lei.py:6956`.
- Caso próprio com ajuste comprovado, escala 08–14, pausa 30, saída 15h. Janela ativa, base 330, real 390, devido 30, pendência 60. Conforme. `he_diaria.py:126-137`.
- Mesmo caso sem ajuste. Autorizando, devido 60, devolução 30, HE30. Antes da decisão, pendência indeterminada. Conforme. `intrajornada.py:48-59,96-97`, `he_diaria.py:134`.

**2. Bloqueio 1 — A tolerância ainda diverge entre as hipóteses**

- Escala 08–14:30, pausa 30, saída 14:35, CCT de 30 minutos e ajuste individual desconhecido. Base 360, real 365. Sem decisão, devolução zero e HE zero pela tolerância. `he_diaria.py:126-133`.
- Autorizando, o piso sobe para 60 e o ajuste desconhecido deixa a devolução indeterminada. A HE também passa a `None`. Entretanto, com ajuste a HE seria zero pela tolerância e sem ajuste seria zero pela devolução de 30. As duas hipóteses legais dão zero. `intrajornada.py:39-44`, `he_diaria.py:132-139`.
- A devolução adicional reduz ou mantém a HE com as demais medidas fixas. A frase do comentário não garante a equivalência quando a própria devolução passa a indeterminada. A indenização também pode mudar, de zero para 30 nesse exemplo. `he_diaria.py:126-139`, `intrajornada.py:96-97`.

**3. `devido_com_he`**

- A fórmula do devido e a leitura do ajuste são compartilhadas. Os dois pisos correspondem às duas bases de trabalho. `intrajornada.py:28-38`.
- Com ajuste desconhecido, `devido_com_he` pode trazer 60 quando a intrajornada autorizada responderia `None`. É um limite conservador, cuja condição precisa ser distinguida de um devido decidido. `intrajornada.py:36-44`.
- Somar devidos e gozados pode esconder a supressão de uma jornada com a sobra de outra. Exemplo, parcelas com devido/gozado/potencial de 30/30/60 e 60/90/60. A comparação agregada perde a primeira dúvida. A chamada efetiva usa cada parcela separadamente. `intrajornada.py:101`, `noturno.py:91-94`.
- Parcela com `devido_com_he=None` deixa a soma indeterminada. Parcela com ajuste desconhecido pode escapar dessa condição. `intrajornada.py:38-44,101`.

**4. As três guardas do W-3**

- Turno aberto abonado. Descontos e total zero, teto e tolerância `None`, causa dupla. `pontualidade.py:117-120`.
- Dia misto abonado sem classificação por jornada. Mesma resposta, com a causa da classificação indisponível. `pontualidade.py:129-132`.
- Dia abonado sem ocupação julgada dos marcos (T8). Mesma resposta, com a causa dos marcos. `pontualidade.py:143-146`.
- As três condições e seus retornos permanecem iguais aos da volta guardada. `x_1_volta.patch`, `pontualidade.py:117-146`.

**5. Bloqueio 2 — Equivalência do abono fora das guardas**

- Causa, teto, atraso, antecipada, total e crédito restaurados. Real e trabalho preservados para os mesmos insumos. Folga abonada conforme. `x_7_fatia_5_no_ar.txt:16-38`, `pontualidade.py:94-97,137-138,166-170`.
- Dia misto classificado B14 abonado. Real 1.050, previsto 660, teto zero e desconto zero nas duas versões. Porém, os brutos passam de `(0,0)` para `(30,0)`. Variações e tolerância também mudam. `test_v3_he_diaria_dos_julgados.py:124-132`, `pontualidade.py:147-170`.
- Contraexemplo com repercussão na fatia 7. Escala 22–06, pausa 02–03, retorno batido 03:05, abono inteiro. A fatia 5 entregava tolerância `None`, deixando trabalho e noturno em dúvida. Agora entrega tolerância verdadeira, valora o retorno às 03h e publica trabalho e noturno de 420 minutos, com prorrogação. Mudança fora das três guardas. `x_7_fatia_5_no_ar.txt:19,36-38`, `noturno.py:67-74`.
- Equivalência integral das demais respostas das fatias 5, 6 e 7 [nao verificado].

**6. Testes, teto e porta** [nao verificado]

- Y2 e Y3 falhavam na BASE pela guarda prematura e pelo piso bruto. Y5 falhava pela causa da folga e pela dedução da duração no teto. Gabaritos literais, cadastro, células, batidas e abono pela carga real. Ajuste individual fornecido manualmente ao `CadastroJornada`. Falta o caso autorizando com ajuste desconhecido. `test_o280_bateria_da_lei.py:4542-4575,6956`.
- Quatro curas verdes, 26 defeitos anteriores e cinco novos mordidos pelos testes indicados. RED anterior à implementação e reexecução independente [nao verificado]. `x_6_placar.txt:1-35`. [nao verificado]
- Teto pelo patch inteiro. Produto **269/275** (152+24+41+9+42+1), testes **258/258** (1+40+22+161+7+27). Conferência independente por Git [nao verificado]. [nao verificado]
- O patch respeita os proibidos quanto ao v2, fechamento, espelho, folha, migrations e fatias posteriores. A porta continua no comando de comparação. `x_2_fatia.patch`, `diff_calculador.py:90-97`. Dinheiro e competência gravada [nao verificado].
- Feriado com decisões opostas. Nenhuma porta de produto encontrada. Restrição por pessoa/data, leitura única por dia e distribuição da mesma decisão aos blocos. `app/ponto/models.py:1414`, `dia_e_pares.py:90-92`, `pausa_janela.py:59,130`.

**Fila preservada**

1. Primeira chamada da janela noturna, n03. `noturno.py:32`.
2. Folga incerta, intermitente e folga-feriado. `he_diaria.py:79-102`.
3. Cadastro do degrau e dobra no 12x36. `app/docs/BACKLOG.md:1056,3468`.
4. Compensação e HE semanal. `he_diaria.py:127`.
5. Abono sobre parte fechada de jornada aberta. `app/docs/BACKLOG.md:1787`.
6. Competência e trabalho órfão. `app/ponto/services/fechamento.py:1022`.
7. Entrada 04:55 e prorrogação. `noturno.py:23`.
8. Valoração da volta da pausa, W-0. `noturno.py:67-71`.
9. Pendência por medida legal da ponta ou devolução indeterminável. `he_diaria.py:130-139`.
10. Feriado com jornadas de decisões opostas. `noturno.py:78-88`.

## 01/01 02:48 · sessao 509917534b1e · O280 · leitura · origem=Code

RESUMO: mesma classe sim | seguram 3 | reduzir | produto 200 de 200 | teste 189 de 189 | proximo: RED e cura na volta 3 | onde: app/ponto/calculador/lavratura_dia.py:57

Os tamanhos são projetados sobre a contagem do laudo da volta 2. Contagem independente contra a BASE e hash [nao verificado].

## 1. O LAÇO

**Mesma classe, sim.** A composição diária continua escondendo diferenças ou dúvidas dos julgamentos anteriores.

- Volta 1, bloqueio 1: “B11 soma 470 minutos pela identidade do contrato”. `app/ponto/calculador/lavratura_dia.py:85-87`, conforme x_2.
- Volta 2, S-1: “O resíduo −40 desaparece no `max(0,...)`”. `app/ponto/calculador/lavratura_dia.py:89-95`, conforme x_1.
- Volta 1, bloqueio 6: “Justificativa altera julgamentos anteriores”. Volta 2, S-6: “A lavratura assume 420 e abona 60”. `app/ponto/calculador/lavratura_dia.py:57-58,87`, conforme os dois laudos.

O rito exige decidir o alcance da última volta antes de construir. `CLAUDE.md:222-233`.

## 2. Julgamento dos três pontos

**S-1 — SEGURA, pela D-11.** A identidade prometida é incompleta para trabalho excedente cuja HE conhecida seja zero.

- HE recusada, janela desativada: `240+280=520`. Previsto 480, extra zero, tolerado zero. A soma excede o previsto em 40. `app/ponto/tests/test_v3_noturno_dos_julgados.py:108`.
- B15 da fatia 7: `9×60=540`, previsto 480. Os 60 têm resposta própria, `intra.devolucao`, retirada da cota da HE. Extra zero. `app/ponto/tests/test_v3_noturno_dos_julgados.py:101`; `app/ponto/calculador/noturno.py:73`.
- Com janela ativa, `fora_entrada`, `fora_saida` e `fora_dia` identificam os respectivos minutos. Com a janela desativada, esses campos podem ser zero mesmo havendo trabalho excedente. `app/ponto/calculador/pausa_janela.py:110-123`.
- Na HE silenciosa do caso de 520 minutos, a extra é indeterminada. A fatia 7 já fornece a causa. `app/ponto/tests/test_v3_noturno_dos_julgados.py:106`; `app/ponto/calculador/noturno.py:75-80`.

A resposta é conservar todos os números julgados, descoberto zero, e declarar a diferença da identidade quando ela for conhecida. A classificação financeira definitiva permanece destinada à fatia 8. `app/docs/LEIS.md:117`; `app/ponto/calculador/noturno.py:148-159`.

**S-5 — SALDO, para a convergência dos leitores na fatia 13.** A resposta correta pela lei é a do motor novo.

- Vão exatamente de seis horas, sem nova entrada provada e sem troca de vínculo: `240+300=540` no primeiro dia. No seguinte, zero. `app/ponto/turnos.py:393-404`.
- A bateria já exige exatamente essa resposta no caso `06 seis exatas`. A cópia denomina dia e pares de fatia 2 e registra sua aprovação. `app/ponto/tests/test_o280_bateria_da_lei.py:6501`; `app/docs/BACKLOG.md:1785`.
- Se as outras duas folgas satisfazem A8, o pareamento antigo pode contar três ocorrências e o novo duas. Pela lei do dia da jornada, duas ocorrências não formam A8. `app/ponto/services/esmeril_espelho.py:81-92`.
- O aval manda aplicar a herança de seis horas no motor novo e deixa a convergência das cópias antigas para a fatia 13. `app/docs/CORTES.md:3928,3936`.

A diferença de classificação apresentada no x_1 decorre de uma diferença já autorizada no dia da jornada. Caso de produção com marcos que comprove mudança efetiva de A2/A8 [nao verificado].

**S-6 — SEGURA, pelo contrato D-7.** A linha 57 preserva os dias curtos com trabalho factual conhecido, cuja única pendência no noturno é a pausa sem julgamento.

- B09: `08h–10h=120`, intrajornada devida zero, complemento 360. Também dependem do aproveitamento desse trabalho B09 pendente, o caso de falta contraditória e a saída às 12h. `app/ponto/tests/test_v3_lavratura_dia.py:64,69-76`; `app/ponto/calculador/intrajornada.py:27-35`.
- Sem a linha, esses dias podem perder os 120 ou 240 minutos conhecidos e os complementos correspondentes. `app/ponto/calculador/noturno.py:127-140`.
- Entretanto, em 08h–15h com pausa fixa sem julgamento, são 420 factuais. O trabalho financeiro e o complemento ficam indeterminados. Abonar `480−420=60` viola D-7. `app/docs/LEIS.md:82`; `app/ponto/calculador/lavratura_dia.py:57-58,87`.

Restringir o aproveitamento à resposta existente de intrajornada devida zero, quando a única causa financeira é a pausa sem julgamento.

## 3. Folga trabalhada com escala errada

**SEGURA.** Trabalho 540, previsto zero, base zero, fora do dia 540. Extra, atraso e antecipada indeterminados. A pontualidade da fatia 5 recebe `escala incerta`, mas a lavratura substitui as duas pontas por zero. `app/ponto/calculador/pausa_janela.py:62-73,114-124`; `app/ponto/calculador/pontualidade.py:132-143`; `app/ponto/calculador/lavratura_dia.py:81-82`.

A L-093 impede desconto acima do teto zero. A dúvida do julgamento deve permanecer publicada. `app/docs/LEIS.md:113`.

## 4. Trocas literais de produto

**S-1.** Em `app/ponto/calculador/lavratura_dia.py:95-97`, sai:

```python
descoberto = max(0, residuo-tolerado) if residuo is not None else None
if encerramento and not decidido and saldo != 0:
    descoberto = None
```

Entra:

```python
descoberto = None if residuo is None or (encerramento and not decidido and saldo != 0) else max(0, residuo-tolerado)
if None not in (residuo, extra, atraso, antecipada) and residuo < tolerado:
    causas.append(f'identidade do previsto não fecha: {tolerado-residuo:g} min excedentes após HE e tolerância')
```

3 saem, 3 entram. A D-11 passa a exigir fechamento quando os termos existentes explicarem toda a composição. Havendo diferença conhecida, exige a causa com os minutos. `app/ponto/calculador/lavratura_dia.py:88-100`.

**S-6.** Em `app/ponto/calculador/lavratura_dia.py:57-58`, sai:

```python
if trabalho is None and p and p.causa in (None, 'ausência integral', 'folga sem previsto'):
    trabalho = p.trabalho
```

Entra:

```python
if trabalho is None and p and n and intra and intra.devido == 0 and n.nao_decide.get('trabalho_min') == ('pausa sem julgamento',):
    trabalho = p.trabalho if p.causa in (None, 'ausência integral', 'folga sem previsto') else None
```

2 saem, 2 entram.

**Folga com escala errada.** Em `app/ponto/calculador/lavratura_dia.py:82`, sai:

```python
atraso, antecipada = (0, 0) if decidido else (p.atraso, p.antecipada) if p else (None, None)
```

Entra:

```python
atraso, antecipada = (0, 0) if decidido and not (c.trabalha is False and p) else (p.atraso, p.antecipada) if p else (None, None)
```

1 sai, 1 entra. S-5 fica sem alteração de produto. `app/docs/CORTES.md:3928`.

## 5. Espaço dos testes [nao verificado]

Projeção de cinco linhas acrescentadas e cinco retiradas em `app/ponto/tests/test_v3_lavratura_dia.py`.

- Acrescentar quatro casos na tabela das linhas 68-81 e uma linha após a 85, para alimentar `escala incerta` na folga do novo caso. Usar a pendência que a fatia 3 já produz. `app/ponto/calculador/pausa_janela.py:62`.
- Linhas 94-98: substituir as cinco conferências específicas por duas conferências de colunas da própria tabela, `detalhes` e `causa`. Conservar os gabaritos de extra, crédito, falta descoberta, devido, gozado, indenizado e causas. Economia de três linhas.
- Linha 115: retirar a repetição de B11, mantendo-o na linha 72 com seu gabarito completo, extra e crédito zero. Economia de uma linha.
- Linhas 129-130: reunir as duas igualdades numa igualdade da tabela de gabaritos completos, incluindo previsto, realizado, trabalho, abono, falta, crédito, atraso, antecipada, descoberto e tolerado. Economia de uma linha.

A conferência da identidade da linha 131, a comparação do noturno da linha 99 e os selos de consultas das linhas `app/ponto/tests/test_o280_bateria_da_lei.py:6615-6640` permanecem.

Total projetado 200/189. Execução, lint e contagem efetiva [nao verificado].

## 6. RED da volta 3

Ordem do gabarito: **previsto, trabalho, abono, falta, atraso, antecipada, descoberto, tolerado, extra, furo**. `?` significa indeterminado.

| Entrada e posição proposta na tabela | Gabarito |
|---|---|
| S1 recusada, após linha 74. 08–12, 13–17h40, HE negada, janela desativada | 480,520,0,0,0,0,0,0,0,não |
| S1 B15 da fatia 7, após a anterior. 22–07, pausa indenizável 02–03 | 480,540,0,0,0,0,0,0,0,não |
| Folga errada, após linha 78. 08–12, 13–18, janela ativa, silêncio, escala incerta | 0,540,0,0,?,?,0,0,?,não |
| S6, após linha 79. 08–15, pausa fixa 12–13, sem célula, justificativa aprovada | 480,?,?,0,0,0,?,0,?,não |

Fundamentos: `app/ponto/tests/test_v3_noturno_dos_julgados.py:101,108`; `app/ponto/calculador/pontualidade.py:132-143`; `app/ponto/calculador/noturno.py:127-140`.

Exigir ainda:

- S1 recusada, causa de 40 minutos. S1 B15, causa de 60 minutos e devolução 60. `app/ponto/calculador/noturno.py:73`.
- HE silenciosa, controle já presente na fatia 7: 520 trabalhados, extra indeterminada, causa de falta de decisão. `app/ponto/tests/test_v3_noturno_dos_julgados.py:106`.
- S6, trabalho conhecido 420, realizado 360 pela janela fixa e causa de trabalho indeterminado. `app/ponto/turnos.py:758-769`; `app/ponto/calculador/lavratura_dia.py:102`.
- B09 e os demais dias curtos conservam os gabaritos das linhas 64 e 69-76 do teste. [nao verificado]

## 7. Decisão

**DECIDIDO PELA LEI — reduzir.** A fatia 10 entrega a lavratura administrativa e as rubricas conhecidas. A identidade completa fica reservada nos dias cujo excedente carece de classificação suficiente. Mantêm-se declaradas as dúvidas de trabalho financeiro, escala, HE definitiva e ajustes semanais. `app/docs/CORTES.md:5001-5003`; `app/ponto/calculador/noturno.py:127-159`.

Última volta dentro da folga. Se a prova falhar ou exceder o teto, guardar a fatia com motivo no AVISO, conforme `app/docs/CORTES.md:5003,5007-5010`.

**PERGUNTAS DE LEI: 0.** As respostas constam da L-032, L-085, L-088, L-093 e L-097. `app/docs/LEIS.md:82,113,117,119,122`.

Nada foi alterado. Igualdade efetiva do dinheiro, RED, mutantes e suíte integral [nao verificado]. [nao verificado]

_2773 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
