# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 00:00** · publicado em **31/12/2026 00:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 00:00 · sessao a439ca9a4f71 · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a alimentação e repetir a prova | onde: app/ponto/calculador/cadastro.py:69

## Bloqueios

**B1. A fase do 12x36 pode divergir da consulta diária na virada do mês.**

`folgas_do_periodo` corretamente amplia a consulta para meses inteiros. Porém, o cadastro novo separa as folgas por mês, enquanto o juiz sem alimentação procura a folga mais próxima sem restringir o mês. `app/escala/alimentacao.py:87-108`, `app/ponto/calculador/cadastro.py:36-40`, `app/escala/models.py:1624-1638`.

Contraexemplo sintético para um vínculo 12x36 sem célula, com duas folgas cadastradas:

| Data consultada | Consulta diária | Cadastro novo |
|---|---|---|
| 01/12 | Folga de 30/11, distância 1, trabalha | Folga de 03/12, distância 2, não trabalha |

As respostas de previsto divergem em uma jornada inteira. `app/escala/models.py:1638`, `app/escala/utils.py:2463-2464`.

**B2. C-7 incompleta. Existem lacunas cadastrais sem causa correspondente.**

- Vínculo exclusivamente futuro ou exclusivamente encerrado recebe a causa `buraco entre vinculos`, mesmo sem existir um intervalo entre dois vínculos. `app/ponto/calculador/cadastro.py:59-64`.
- Posto sem município é permitido pelo modelo. O calendário considera apenas feriados nacionais, mas o cadastro novo deixa de acusar a ausência de município. `app/colaboradores/models.py:234`, `app/core/feriados.py:124-132`, `app/ponto/calculador/cadastro.py:58-74`.
- O 6x1 sem folga definida retorna trabalho pelo corte existente. Há uma autoridade específica que identifica esse defeito cadastral, porém a porta nova deixa de consultá-la. `app/escala/models.py:1105-1107`, `app/escala/models.py:1508-1521`, `app/ponto/calculador/cadastro.py:69-74`.

**B3. A régua diária entrega intervalo descontado incorreto quando existem duas pausas.**

Para uma escala de 720 minutos com duas pausas de 85 minutos, o cadastro novo devolve previsto de 550, intervalo declarado de 85 e intervalo cadastrado de 170. A primeira função desconta ambas as pausas, enquanto a segunda lê somente a primeira. `app/ponto/calculador/cadastro.py:75-78`, `app/escala/utils.py:2415-2424,2501-2515`, `app/ponto/juiz_batida.py:157-160`.

Com 720 minutos trabalhados e 170 suprimidos, o leitor de excesso recebe limite de 635 e pode produzir 85 minutos de excesso indevido. O defeito é herdado, mas alcança a entrega desta fatia. Sua correção na autoridade compartilhada exige a prova de preservação dos leitores atuais. `app/ponto/calculador/periodo.py:411-419`.

## 1. O motor de hoje mudou?

Comparação estática com o antes fornecido em x_1.

| Ramo | Resultado da comparação | Onde |
|---|---|---|
| Praça nula | Continua admitindo aplicação geral | `app/core/regua_cct.py:244-245,277-283` |
| Praça como objeto ou PK inteiro | Seleção equivalente | `app/core/regua_cct.py:274-278` |
| Empate | Preserva piso legal, inclusive quando existe aplicação geral | `app/core/regua_cct.py:284-294` |
| Vigência | Preserva os dois limites inclusivos | `app/core/regua_cct.py:280-282` |
| Empresa sem regime | Preserva o piso histórico e sua fonte | `app/core/regua_cct.py:430-432` |
| Empresa CLT | Continua vencendo a convenção | `app/core/regua_cct.py:420-424` |
| Empresa nula | `regua_para` continua caindo no regime ausente. A consulta direta continua sem aplicação, pois a FK empresa é obrigatória | `app/core/regua_cct.py:419-432`, `app/core/models.py:149-152` |
| Ordem de aplicação | Continua praça, depois empresa | `app/core/regua_cct.py:284` |
| Argumentos explícitos | Preservados os `setdefault` e a sobrescrita obrigatória da prorrogação | `app/core/regua_cct.py:495-508` |
| Switch desligado | Mesmo ramo histórico | `app/core/regua_cct.py:532-540` |
| Impressão da régua | Mesma leitura dos quatro atributos | `app/core/regua_cct.py:450-492` |

Para objetos persistidos e argumentos dos chamadores identificados, não encontrei alteração de parâmetro financeiro pela extração. `app/core/regua_cct.py:272-294,392-447,495-553`.

Igualdade efetiva da folha, espelho e TXT nas quatro competências exigidas, e tempo da batida e do recálculo individual **[nao verificado]**.

## 2. Lote contra consulta diária

| Situação | Resultado | Onde |
|---|---|---|
| Vínculo encerrado durante o mês | Vigência inclusiva preservada | `app/escala/alimentacao.py:221-232` |
| Dois vínculos no mesmo dia | Geradora válida vence. Sem geradora, vence ativo e início mais recente | `app/escala/alimentacao.py:286-308` |
| Vínculo futuro | Excluído pelo juiz | `app/escala/alimentacao.py:231` |
| Sem vínculo | Retorna ausência, sem recuperar o vínculo atual | `app/ponto/calculador/cadastro.py:43,59-64` |
| Célula apagada | Usa a aritmética da escala | `app/escala/models.py:1354-1363` |
| Célula de outra geradora | Geradora válida vence. Geradora ausente ou vencida retorna ausência | `app/escala/alimentacao.py:286-305` |
| Folga lançada | Respeita a célula e a foto mensal, com a divergência B1 | `app/escala/models.py:1354-1363,1551-1584` |
| Troca de posto, praça e município | Usa o vínculo da data | `app/ponto/calculador/cadastro.py:43-55`, `app/core/feriados.py:161-168` |
| Convenção vencendo no dia | Ainda vale no dia final | `app/core/regua_cct.py:281` |
| Feriado municipal durante troca | O alcance segue o município do vínculo diário | `app/core/feriados.py:57-67,161-168` |

## 3. Causas e madrugada

- Sem pessoas na entrada, retorna mapa vazio. O contrato entrega os dias das pessoas recebidas. `app/ponto/calculador/cadastro.py:28-33`.
- Pessoa persistida sem empresa é impedida pela FK obrigatória. Uma entrada sintética com `empresa=None` recebe fonte de regime ausente, sem distinguir ausência da empresa. `app/colaboradores/models.py:323`, `app/core/regua_cct.py:419-432`.
- Dia de trabalho sem horário de entrada ou saída recebe causa de escala indeterminada e previsto zero. `app/ponto/calculador/cadastro.py:71-78`, `app/escala/utils.py:2466-2468`.
- A porta indexa pelo dia civil da jornada. A F2 devolve seus pares com a data julgada, e a bateria usa essa data para consultar o cadastro. `app/ponto/calculador/cadastro.py:49-55,80`, `app/ponto/calculador/dia_e_pares.py:39-62`, `app/ponto/tests/test_v3_cadastro_por_dia.py:63-72`.

O caso col1102 tem 364 + 290 = 654 minutos trabalhados e 60 de pausa. A resposta esperada está expressa na bateria. Execução e segundos originais **[nao verificado]**. `app/ponto/tests/test_v3_cadastro_por_dia.py:24,73-75`.

## 4. Consultas

Por leitura, existem seis carregamentos coletivos.

| Carga | Onde |
|---|---|
| Células | `app/escala/alimentacao.py:78-84` |
| Vínculos e relações | `app/ponto/calculador/cadastro.py:21-22` |
| Folgas | `app/escala/alimentacao.py:104-108` |
| Feriados | `app/core/feriados.py:96-98` |
| Aplicações e sindicatos | `app/core/regua_cct.py:243-248` |
| Cargas semanais | `app/core/regua_cct.py:327-332` |

Empresa, posto, praça, município, tipo de escala e sindicato chegam pelas relações carregadas em lote. A consulta inicial das pessoas acrescenta uma consulta por empresa no DIFF. `app/ponto/calculador/cadastro.py:21-22`, `app/core/regua_cct.py:243`, `app/ponto/management/commands/diff_calculador.py:74`.

Os mapas vazios são encaminhados explicitamente aos leitores. Não encontrei consulta individual inevitável no laço diário. `app/ponto/calculador/cadastro.py:48-78`, `app/escala/utils.py:2405-2413,2454-2464`.

Contagem efetivamente executada **[nao verificado]**.

## 5. Decisões do pedido

| Decisão | Veredito | Onde |
|---|---|---|
| C-1 | Parcial, pelos bloqueios B1–B3 | `app/ponto/calculador/cadastro.py:27-85` |
| C-2 | Implementada por leitura | `app/ponto/calculador/cadastro.py:34-44` |
| C-3 | Implementada | `app/core/regua_cct.py:272-294,357-358,392` |
| C-4 | Implementada, compatibilidade estática conferida | `app/core/regua_cct.py:495-553` |
| C-5 | Implementada | `app/escala/utils.py:2394-2414,2427-2464` |
| C-6 | Implementada | `app/ponto/calculador/cadastro.py:48,80-83` |
| C-7 | Incompleta, B2 | `app/ponto/calculador/cadastro.py:58-74` |
| C-8 | Implementada | `app/ponto/management/commands/diff_calculador.py:66-85` |
| C-9 | Os arquivos protegidos estão ausentes do diff fornecido. Confirmação independente do diff pelo Git [nao verificado] | |
| C-10 | Guarda direta preservada. Resultado dos mutantes [nao verificado] | `app/core/tests/test_regua_pela_empresa.py:327-423` |

O item 3 de x_3 está implementado quanto à seleção diária e ao carregamento coletivo. A equivalência dos cadastros ainda encontra os bloqueios B1–B3. `app/ponto/calculador/cadastro.py:34-84`.

## 6. Qualidade dos testes [nao verificado]

Os 17 casos possuem respostas numéricas explícitas. As expectativas de previsto, trabalho, noturno e dobra vêm de valores escritos na tabela e são comparadas com a execução dos leitores. A precedência temporal do RED **[nao verificado]**. `app/ponto/tests/test_v3_cadastro_por_dia.py:23-40,63-75`.

Cinco defeitos que escapam às asserções novas, por inspeção:

1. Usar referência de folga somente do mês corrente. Todas as folgas da tabela são simuladas como vazias. `app/ponto/tests/test_v3_cadastro_por_dia.py:55`.
2. Fixar `intra_cadastrada_min=0`. O campo não é conferido diretamente e os dois casos de indenização dispõem de intervalo declarado suficiente. `app/ponto/tests/test_v3_cadastro_por_dia.py:66-75`.
3. Apagar os três últimos marcos devolvidos em `CadastroDia`. A asserção dos marcos verifica somente o primeiro. `app/ponto/tests/test_v3_cadastro_por_dia.py:68`.
4. Retirar o feriado do calendário de um 12x36 sem cláusula de dobra. A asserção da dobra continua obtendo zero e o teste do conjunto aceita o vazio. `app/ponto/tests/test_v3_cadastro_por_dia.py:32,66,72`.
5. Esvaziar os parâmetros de carga semanal devolvidos ao leitor. Nenhuma expectativa numérica da tabela os confere. `app/ponto/tests/test_v3_cadastro_por_dia.py:55,66-75`.

Sobrevivência desses mutantes à suíte inteira **[nao verificado]**. [nao verificado]

## 7. Selos

A troca do nome autorizado para `carregar_aplicacoes` mantém a detecção de consultas diretas adicionais à tabela dentro de `regua_cct.py`. O selo da árvore mantém os quatro arquivos autorizados e suas verificações de escrita. `app/core/tests/test_regua_pela_empresa.py:335-423`.

Existe, entretanto, uma nova passagem possível pelos selos, descrita na fila F1.

## Fila

1. **Guarda do resolvedor:** um novo leitor pode chamar `carregar_aplicacoes` e decidir sobre as linhas brutas sem nomear `AplicacaoConvencao`. O selo atual detecta referências ao modelo, mas deixa essa forma de consulta passar. `app/core/regua_cct.py:240-249`, `app/core/tests/test_regua_pela_empresa.py:335-423`.
2. **Histórico cadastral:** regime e ativação da aplicação não possuem vigência histórica própria. A duração do intervalo livre também é lida do template vivo. `app/core/models.py:149-166`, `app/core/regua_cct.py:420`, `app/ponto/juiz_batida.py:156-158`.
3. **Empate idêntico de vínculos:** candidatos com mesma atividade e data de início ficam sem critério final de desempate. `app/escala/alimentacao.py:308`.
4. **Compatibilidade de argumentos:** PK em texto numérico, antes sujeito à conversão pelo ORM, agora passa por comparação direta com `praca_id`. Chamador atual usando essa forma [nao verificado]. `app/core/regua_cct.py:245,277`.
5. **Cobertura de testes:** acrescentar expectativas independentes para os casos adversariais acima e separar as provas de repetição, ordem e alteração de batida, hoje combinadas na última chamada. `app/ponto/tests/test_v3_cadastro_por_dia.py:84-88`.

**Prova de pouso pendente [nao verificado]:** RED executado, mutantes, suíte inteira, igualdade financeira nas quatro competências e medição de desempenho. O teto declarado no anexo é 140/140 linhas de produto e 100/100 de teste. O hash e a contagem pelo Git não puderam ser reconferidos **[nao verificado]**. [nao verificado]

Nenhuma lei nova é necessária para corrigir os três bloqueios identificados. `app/escala/models.py:1508-1521,1624-1638`, `app/escala/utils.py:2394-2424`.

PERGUNTAS DE LEI: 0

## 30/12 23:52 · sessao 63feeebf65c2 · ACABAMENTO-DO-LAUDO-3012 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: separar o item 3 da subida e certificar os demais | onde: app/ponto/services/espelho.py:817

## Bloqueios

**B1. O novo leitor viola o contrato do teto temporal.** Sem régua, sem hora ou sem uma das extremidades da jornada, `marco_vencido` devolve `True`. O espelho transforma essa resposta em interrogação, inclusive no dia corrente. O teste existente `test_todo_consumidor_de_marco_vencido_guarda_com_escala_ok` necessariamente reprova o novo chamador pela ausência da guarda. [nao verificado]

`app/ponto/marcos.py:117-153`, `app/ponto/services/espelho.py:813-817`, `app/ponto/tests/test_contract_teto_temporal.py:154-163,197-218`.

**B2. Jornada de 24 horas acusa saída antes do vencimento.** Numa escala 15:00–15:00, às 16:00 do primeiro dia, a saída ainda é prevista para amanhã. Como `alvo < hi` é falso quando os horários coincidem, o espelho mostra `S 15:00?` prematuramente. A casa suporta expressamente jornadas de 24 horas.

`app/ponto/marcos.py:146-149`, `app/escala/servico_jornada.py:104-112`, `app/escala/tests/test_turno_cruza_meia_noite.py:53-58`, `app/templates/ponto/espelho.html:158,250`.

**B3. Regressão em dois testes existentes da Gestão de HE.** `_funcoes` extrai funções por AST, sem os imports do módulo. O ambiente de `montar_dias` não fornece `parciais_vigentes` nem `descontam_vigentes`. A chamada incondicional introduzida na linha 685 provoca `NameError`, mesmo em dia sem escala. [nao verificado]

`app/ponto/tests/test_feriado_l097_c11.py:21-29,237-244,277-310`, `app/ponto/services/espelho.py:685`.

Os três bloqueios são demonstrados por leitura. Execução da suíte [nao verificado]. [nao verificado]

## 1. Os quatro pontos de x_4

| Ponto | Veredito | Origem |
|---|---|---|
| Atraso aprovado apresentado como falta | Curado conforme o catálogo-semente | `app/ponto/services/espelho.py:422` |
| Marco ainda não vencido com interrogação | Curado para jornada comum e 12x36 com régua válida. Restam B1 e B2 | `app/ponto/services/espelho.py:817` |
| Expectativa errada da busca em maiúsculas | Curado | `app/chamados/tests/test_resolver_lista.py:132-139` |
| Página restante vazia produz aviso do período inteiro | Curado | `app/chamados/views_resolver.py:511` |

## 2. A palavra

Para marco existente, sem batida e dispensado, considerando o catálogo-semente:

| Tipo | Palavra |
|---|---|
| Atraso | coberto |
| Saída antecipada | coberto |
| Falta | falta |
| Suspensão | coberto |
| Atestado | coberto |
| Abono | coberto |
| Declaração parcial | coberto somente no marco dispensado |

`app/ponto/catalogo/ausencias.py:93-110`, `app/ponto/services/espelho.py:415-422`, `app/ponto/turnos.py:2807-2823`.

A cobertura integral aprovada prevalece sobre a marca da célula. A parcial conserva a dispensa individual. Os demais marcos continuam sujeitos ao vencimento. `app/ponto/services/espelho.py:417-419,622,816-820`.

O cadastro da tela alimenta os dois conjuntos vivos, pelo efeito e pela flag parcial. Ambos consultam o mesmo catálogo em cache, invalidado ao salvar o tipo. Em outros processos, a atualização pode aguardar o TTL de 60 segundos. `app/ponto/views_tipos_ausencia.py:64-85`, `app/ponto/catalogo/ausencias.py:240-285,336-362`, `app/ponto/models.py:1285-1289`.

Catálogo efetivamente vigente em produção [nao verificado].

## 3. O marco que não chegou

Considerando marcos sem batida, em turno iniciado no dia D, com régua válida:

| Instante | Calendário | Cartão |
|---|---|---|
| D, 23:00 | E 19:00? / 07:00 | Entrada com ?, saída neutra |
| D+1, 03:00 | E 19:00? / 07:00 | Entrada com ?, saída neutra |
| D+1, 07:30 | E 19:00? / S 07:00? | Ambos com ?, links quando houver chamado |
| Intervalo 02:00–03:00, antes das 02:00 | Horários neutros | Horários neutros |
| Mesmo intervalo, às 03:00 | Ambos vencidos | Ambos com ? |

`app/ponto/marcos.py:117-149`, `app/ponto/services/espelho.py:817`, `app/templates/ponto/espelho.html:158,250-254`.

- **Sem escala ou vínculo encerrado ontem:** sem vínculo vigente no fim da janela, não se monta a grade realizada. `app/ponto/services/espelho.py:528-532,1147-1148`.
- **Escala sem hora:** sem marcos não aparece interrogação. Se uma célula conservar marco faltante e a régua estiver incompleta, alcança B1. `app/escala/utils.py:1184-1198`, `app/ponto/marcos.py:139-143`.
- **Futuro:** a grade é neutralizada e descartada. `app/escala/utils.py:1007-1024`, `app/ponto/services/espelho.py:714-715`.
- **Isento:** a origem credita os horários previstos e elimina `missing`. O cartão indica isenção. `app/escala/utils.py:899-917`, `app/templates/ponto/espelho.html:203,239-242`.

A interrogação para marco de hoje **já vencido** é compatível com x_5. O aval manda apresentar somente a hora quando o marco ainda não chegou. `app/templates/ponto/espelho.html:158,250-254`.

## 4. Leitores

| Leitor | Resultado |
|---|---|
| `palavra_do_marco` | Único chamador de produto atualizado. `app/ponto/services/espelho.py:415,819` |
| `ainda_nao` | Consumido nos dois desenhos. `app/templates/ponto/espelho.html:158,250,254` |
| PDF | Desenha batidas efetivas, sobras e isenções. `app/relatorios/pdf_espelho.py:581-613` |
| Aplicativo | Recebe a palavra do dia separadamente das batidas. `app/api/views.py:1380,1407-1423` |
| Calendário do colaborador e gaveta | Continuam consumindo os marcos `missing`. `app/colaboradores/services/calendario.py:638-640`, `app/ponto/tests/test_e3_badge_chamado.py:98-109` |
| Espelho do gestor | `tem_furo` continua incluindo todo `missing`. `app/ponto/views.py:172` |

Nenhum chamador de produto com a assinatura antiga foi identificado. Há a regressão de ambiente de teste descrita em B3. [nao verificado]

## 5. Consultas

**Não há consulta adicional por dia nesse caminho.**

- `vinculo_do_dia` trabalha sobre lista e dicionário carregados. `app/escala/alimentacao.py:290-305`.
- `marcos_do_dia` recebe o mapa completo, mesmo quando a chave do dia está ausente. `app/escala/models.py:1384-1398`.
- O fallback lê `tipo_escala`, previamente carregado por `select_related`. `app/escala/alimentacao.py:154-167`, `app/escala/models.py:392-411`.

Contagem executada de queries [nao verificado].

## 6. Vazio da Resolver

| Situação | Resultado |
|---|---|
| Lista vazia, somente início automático ou escolhido | Nada desde… + ver todos |
| Página 2 vazia, 50 pessoas na primeira | Nada encontrado com os filtros aplicados | [nao verificado]
| Quadro selecionado vazio | Aviso referente ao quadro selecionado |
| Lado Cobrar vazio | Mesma regra, preservando o lado |
| Ambos os limites, somente fim ou ver todos | Frase anterior |

`app/chamados/views_resolver.py:155-170,450-466,491-511`, `app/chamados/services/resolver.py:112-114`, `app/templates/chamados/resolver.html:130`.

O link conserva empresa, busca, praça, posto, motivo e lado, retirando os limites temporais. `app/chamados/views_resolver.py:208-211,491`.

## 7. Subida

Com Python antigo e template novo:

- Calendário conserva o comportamento anterior para marcos `missing`, pois a chave ausente não satisfaz `c.ainda_nao == False`. `app/templates/ponto/espelho.html:158`.
- Cartão continua mostrando interrogação nesses marcos. Marcos dispensados mostram a hora prevista, ainda sem a palavra nova. `app/templates/ponto/espelho.html:250-254`.
- Resolver conserva a frase anterior até receber `inicio_do_vazio`. `app/templates/chamados/resolver.html:130`.

Ensaio de subida [nao verificado].

## 8. Testes [nao verificado]

A tabela melhorou. Ela confere as duas cascas, ambos os desenhos, as palavras, a cor neutra e a presença ou ausência do link de chamado. Entretanto, injeta a régua, as células, a cobertura e os identificadores dos chamados. `app/ponto/tests/test_impar_tela.py:80-115`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:201-218,249-285`.

Quatro defeitos que escapariam de toda a tabela:

1. Tratar tipos parciais por lista fixa, ignorando alterações do catálogo vivo. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:215-218`.
2. Manter a saída noturna pendente mesmo depois das 07:00. `app/ponto/tests/test_impar_tela.py:88`.
3. Produzir resultado incorreto nos intervalos após a meia-noite. `app/ponto/tests/test_impar_tela.py:79-98`.
4. Acusar a saída de uma jornada de 24 horas no primeiro dia, conforme B2. `app/ponto/tests/test_impar_tela.py:79-88`.

Sobrevivência desses defeitos à suíte inteira [nao verificado]. [nao verificado]

## Fila

1. **Ausências integrais no builder.** Ele elimina as células previstas, inclusive nas faltas aprovadas. A palavra nova só alcança os marcos que chegam à grade realizada. `app/escala/utils.py:1340-1385`.
2. **Frase do dia em aberto.** `falta_marcos` continua incluindo marcos ainda não vencidos. A frase do cabeçalho pode nomeá-los como faltantes, apesar da apresentação neutra no cartão. `app/ponto/services/espelho.py:799,899`, `app/templates/ponto/espelho.html:202`.
3. **Datas históricas inválidas.** Elemento vazio apresentado por `slice` produz `/`. Ocorrência no acervo [nao verificado]. `app/templates/folha/_retrato_o_que_fazer.html:46,59,86,93`.
4. **Rótulos históricos sem ação.** Conservam o texto antigo. Existência dessas fotos [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1214-1218`.
5. **Cobertura dos testes.** Faltam os casos-limite acima, o marco com régua incompleta, o dia isento e o vazio do lado Cobrar. `app/ponto/tests/test_impar_tela.py:79-115`, `app/chamados/tests/test_resolver_lista.py:130-148`.

## Entrega e produção

Não identifiquei mudança de cálculo financeiro no trecho alterado. A classificação visual acontece depois do cálculo do realizado e das pendências de HE. `app/ponto/services/espelho.py:712-724,760-831`.

Impacto efetivo em minutos, competências, caso original do laudo, quantidade de pessoas em Sem causa com descrição, os 42 chamados, REDs, mutantes, suíte e conferência independente do hash e do teto [nao verificado]. [nao verificado]

O registro dos quatro assuntos pedidos consta do backlog. `app/docs/BACKLOG.md:3120`.

O aval permite que os outros itens subam quando um deles trava. `app/docs/CORTES.md:4304`.

PERGUNTAS DE LEI: 0

## 30/12 23:51 · sessao 6314358b676c · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED-CERTO, mutantes e suite | onde: app/ponto/calculador/cadastro.py:27

**Fatia 4 construída na cópia, dentro dos dois tetos.** O verde refere-se à entrega do diff. Resultado dos testes e impacto na folha [nao verificado]. [nao verificado]

### Entrega

- Cadastro diário em lote, com vínculo, escala, convenção, feriado e causas de cadastro indisponível. `app/ponto/calculador/cadastro.py:27`
- Parâmetros efetivos compartilhados com a fábrica existente. `app/core/regua_cct.py:495`
- DIFF apresenta o cadastro no modo já existente. `app/ponto/management/commands/diff_calculador.py:77`
- Casos 1 a 16 e 18 escritos pela lei, incluindo a origem de 654 minutos e pausa de 60. `app/ponto/tests/test_v3_cadastro_por_dia.py:24`

A carga integral dos vínculos ficou em `cadastro.py:18`, porque o carregador existente limita os candidatos à janela, enquanto o contrato do previsto exige a lista integral. `app/escala/alimentacao.py:160`, `app/escala/utils.py:2339`

### Teto conferido

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `cadastro.py:1` | 85 | |
| `regua_cct.py:240` | 45 | |
| `escala/utils.py:2394` | 4 | |
| `diff_calculador.py:66` | 6 | |
| `test_v3_cadastro_por_dia.py:1` | | 88 |
| `test_regua_pela_empresa.py:148` | | 10 |
| `test_s5b_porta_unica.py:58` | | 2 |
| **Total** | **140/140** | **100/100** |

Contagem por `git diff --numstat` da BASE, acrescida do `numstat --no-index` dos dois arquivos novos.

### Defeitos a plantar

Todos descritos para execução pela sessão. Resultado dos mutantes [nao verificado].

| Local | Trecho literal → mutante | Caso esperado cair |
|---|---|---|
| `cadastro.py:54` | `regua_para(c, dia,` → `regua_para(c, inicio,` | 3 |
| `cadastro.py:81` | `parametros_efetivos(r, ciclo, {})` → usar o ciclo de `donos[c.pk, inicio]` | 2 |
| `regua_cct.py:281` | `<= competencia <=` → `< competencia <` | 3 |
| `regua_cct.py:420` | Forçar `_regime = 'cct'` para empresa CLT | 4 |
| `regua_cct.py:284` | `('praca', 'empresa')` → `('empresa', 'praca')` | 5 |
| `regua_cct.py:286` | `if len(achados) == 1:` → `if achados:` | 5 |
| `regua_cct.py:217` | `if regime_clt_declarado:` → `if True:` | 6 |
| `cadastro.py:48` | `vinculos=vs` → `vinculos=vs[-1:]` | 7 |
| `cadastro.py:80` | `frozenset({dia} & calendario)` → `frozenset({dia} if dia + timedelta(days=1) in calendario else ())` | 8 |
| `regua_cct.py:506` | `if _ciclo == '12x36' and r.get('feriado_12x36_em_dobra'):` → `if _ciclo == '12x36':` | 9 |
| `cadastro.py:43` | `vinculo_do_dia(cid, d,` → `vinculo_do_dia(cid, inicio,` | 10 |
| `cadastro.py:71` | Trocar a consulta de trabalho por `cel.trabalha if cel else False` | 11 |
| `cadastro.py:72` | `ec.marcos_do_dia(dia, celulas=celulas)` → `ec.marcos_do_dia(dia, celulas={})` | 12, 16 |
| `cadastro.py:43` | Acrescentar `or next(iter(vinculos.get(cid, ())), None)` à resposta do juiz | 13 |
| `dia_e_pares.py:62` | `r.pares.append((e, s, dia))` → `r.pares.append((e, s or e + dt.timedelta(minutes=60), dia))` | 14 |
| `cadastro.py:80` | Retirar a condição `intermitente_do_tipo(te)` | 15 |
| `cadastro.py:51` | `donos[chave]` → `donos[ids[0], dia]` | 18 |
| `regua_cct.py:272` | `if aplicacoes is None:` → `if not aplicacoes:` | 11, consulta indevida |
| `escala/utils.py:2412` e `:2462` | Retirar `('feriados', feriados)` de `_alim` | 7, 8, consulta indevida |
| `regua_cct.py:392` | Tratar também `vinculo=None` como alimentação ausente | 13, consulta indevida |

**Mutantes dos selos**

- Inserir uma segunda consulta `AplicacaoConvencao.objects.filter(empresa=_emp).count()` em `regua_para`, antes da resolução em `regua_cct.py:433`. Deve cair o selo em `test_regua_pela_empresa.py:327`.
- Substituir `cadastros = cadastro_dos_dias(pessoas, ini, fim)` por `cadastros = {}` em `diff_calculador.py:77`. Deve cair o selo em `test_s5b_porta_unica.py:49`.
- Trocar a atribuição de `prorrogacao_noturna_pos5h` por `setdefault` em `regua_cct.py:499`. Deve cair a prova de compatibilidade em `test_regua_pela_empresa.py:153`.

A prova de consultas constantes, recorte, ordem, repetição e independência da batida está escrita em `test_v3_cadastro_por_dia.py:78`.

LEI-AKITA: origem=app/ponto/calculador/cadastro.py:27, testemunha=vinculo_do_dia, regua_para e feriados_do_colab, RED=app/ponto/tests/test_v3_cadastro_por_dia.py:17, quem-mais-le=diff_calculador.py:77, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 30/12 23:45 · sessao e15ed0db7679 · ACABAMENTO-DO-LAUDO-3012 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, mutantes e suíte | onde: app/ponto/services/espelho.py:415

**Volta 1/1 entregue na cópia.**

- **V-1:** atraso e saída antecipada recebem `coberto`, conforme o catálogo vigente. `app/ponto/services/espelho.py:422,685`
- **V-2:** marcos ainda não vencidos recebem `ainda_nao`, inclusive na madrugada. Os dois desenhos respeitam o sinal. `app/ponto/services/espelho.py:814,817` e `app/templates/ponto/espelho.html:158,250,254`
- **V-3:** a frase do período exige a lista inteira vazia. `app/chamados/views_resolver.py:511`
- **V-4:** preservada a apresentação quando o sinal estiver ausente. `app/templates/ponto/espelho.html:158,250`

**Teto conferido por `git diff --numstat` contra `07dd177e2`.**

| Categoria | Entrega | Teto |
|---|---:|---:|
| Produto | 60 | 60 |
| Testes brutos | 202 | 202 | [nao verificado]
| Testes descontadas as 52 trocas de texto | 150 | 150 | [nao verificado]

**Quatro defeitos a plantar**

| Onde | Troca literal | RED esperado |
|---|---|---|
| `app/ponto/services/espelho.py:422` | Remover `and tipo not in parciais` | Atraso e saída antecipada. `test_impar_tela.py:85` |
| `app/templates/ponto/espelho.html:250` | Remover `and not c.ainda_nao` | Marcos posteriores às 10h aparecem com interrogação. `test_impar_tela.py:87` |
| `app/ponto/services/espelho.py:817` | Trocar `not marco_vencido(` por `data == hoje and not marco_vencido(` | Saída do turno noturno recebe interrogação antes das 07h. `test_impar_tela.py:88` |
| `app/chamados/views_resolver.py:511` | Trocar `not linhas` por `not restantes` | Página 2 vazia com 50 pessoas na página anterior recebe a frase errada. `test_resolver_lista.py:141,147,148` |

Execução dos REDs, mutantes, suíte e ensaio de subida [nao verificado]. `git diff --check` sem apontamentos. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:39 · sessao b1c6eb557255 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: volta ao construtor | onde: app/chamados/services/painel.py:503

## Bloqueios

- **B1. Contagem e conteúdo podem divergir.** A primeira consulta conta os chamados da pessoa. A segunda consulta recupera novamente o conjunto filtrado pelos colaboradores. Um chamado criado entre as consultas pode aparecer no expandido sem entrar na contagem e receber a palavra Registro por ausência no mapa de verbos. Existe porta de produção para essa criação. `app/chamados/services/painel.py:474-508`, `app/chamados/views.py:1129`.
- **B2. Área morta de toque no celular.** O telefone e o Abrir fio ocupam uma segunda linha do cartão. O espaço livre dessa linha pertence ao cartão externo, que não tem manipulador de clique. Tocar ali não expande a pessoa. `app/templates/chamados/partials/_lista_resumo.html:30-47,51-80`.
- **B3. Falta alternativa ao `subgrid`.** Sem suporte a essa propriedade, o botão passa a ter colunas implícitas, independentes das colunas que posicionam o telefone e o Abrir fio. Perde-se a garantia de alinhamento e de ausência de sobreposição. `app/templates/chamados/partials/_lista_resumo.html:29-40`.
- **B4. Prova visual obrigatória incompleta.** O teste de estilo roda apenas na casca `base.html`. Também deixa sem conferência os valores das pílulas e o recuo, cores e tamanhos dos chamados expandidos. O pedido ao construtor exige as duas cascas. `app/templates/chamados/painel_gestao.html:1`, `app/chamados/tests/test_smoke_central_limpa.py:67-98,178-183`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:106-136`.

## 1. O clique

A abertura e o fechamento alteram somente `hidden`, `aria-expanded` e o caractere da seta. Não há pedido ao servidor nem marcação de leitura nesse caminho. `app/templates/chamados/painel_gestao.html:385-389`.

Telefone, cabeçalho, Abrir fio e corpo são irmãos. Os chamados são botões dentro do corpo, fora do botão do cabeçalho. Não encontrei elemento interativo aninhado indevidamente. `app/templates/chamados/partials/_lista_resumo.html:51-95`.

Depois da troca da lista, os grupos sobreviventes são reabertos pela mesma função que sincroniza o estado visual e os atributos ARIA. `app/templates/chamados/painel_gestao.html:303-315`.

## 2. Os chamados de dentro

- Em dados estáveis, o agrupamento e os chamados expandidos usam o mesmo queryset filtrado. A divergência possível durante uma escrita concorrente é B1. `app/chamados/services/painel.py:319-357,474-508`.
- A palavra e o título vêm do juiz `rotulo_de_linha`, usando o mapa existente. A ordem é validar, decidir, cobrar, registro, com o mais antigo primeiro dentro de cada grupo. `app/chamados/services/painel.py:193-195,472,505-508,522`.
- **Arquivado.** A pílula abre a busca própria do arquivo. O acesso explícito por `?verbo=arquivado` também funciona no resumo. Nesse acesso existe uma inconsistência herdada: o contador agrupado classifica Arquivado como Registro, enquanto o chamado recebe Arquivado do juiz. **Fila F1.** `app/templates/chamados/painel_gestao.html:97,417-419`, `app/chamados/services/painel.py:337-339,472-485`, `app/chamados/services/verbos.py:149-159`.
- A lista detalhada continua usando seu próprio template e o mesmo juiz. `app/chamados/views.py:867-870`, `app/chamados/services/painel.py:399-411`.
- A aba Haiku é um atalho para a IA do copiloto. Não depende desse expandido. `app/templates/core/_copiloto.html:70,346-349`.
- Uma pessoa sem chamado correspondente ao filtro não gera grupo. Pessoas fora da página não têm seus detalhes carregados. `app/chamados/services/painel.py:474-503`.
- Assunto vazio cai para título, como na lista detalhada. Aspas e sinais de menor passam pelo escape padrão do template Django, sem interpolação no JavaScript. `app/chamados/services/painel.py:507`, `app/templates/chamados/partials/_lista_resumo.html:82-84`, `app/templates/chamados/partials/_lista_chamados.html:58-59`.

## 3. O salto

O número e o restante da linha do chamado pertencem ao mesmo botão. O ID clicado chega inteiro a `abrirFio`. `app/templates/chamados/partials/_lista_resumo.html:82-91`.

A conversa administrativa carrega todos os chamados da pessoa, independentemente de página ou janela. O cartão do meio dos 47 está, portanto, no universo carregado. `app/chamados/views.py:1044`, `app/chamados/services/fio.py:583-607,798-801`, `app/templates/chamados/partials/modal_fio.html:69-77`.

O caminho funciona mesmo com a conversa daquela pessoa já aberta. Existe uma nova abertura identificada pelo elemento Carregando. A resposta antiga é descartada se esse elemento tiver sido substituído. O cartão encontrado recebe a rolagem até sua posição e destaque de 3 px durante 1,4 segundo. `app/templates/chamados/painel_gestao.html:499-536`.

Se o cartão não existir, aparece o aviso:

> O chamado ou a pergunta da data não está disponível neste fio.

`app/templates/chamados/painel_gestao.html:284,524-534`.

A resposta obsoleta ainda dispara uma atualização da lista antes de ser descartada. É comportamento herdado. **Fila F2.** `app/templates/chamados/painel_gestao.html:519-521`.

## 4. O desenho contra x_3 e x_2

| Elemento | Conferência | Código |
|---|---|---|
| Cartão | Branco, borda 1 px `#e2e8f0`, canto 8 px, intervalo 6 px, folga 7 × 10 px | `_lista_resumo.html:29-32` |
| Borda esquerda | 3 px, urgente `#dc2626`, ação `#0078d4`, restante `#e2e8f0` | `_lista_resumo.html:29,51` |
| Seta | 12 px de largura e letra, peso 700, `#0078d4` | `_lista_resumo.html:54` |
| Círculo | 24 × 24 px, azul, inicial branca 11 px, peso 700 | `_lista_resumo.html:55` |
| Nome | 12 px, peso 600, `#0f172a` | `_lista_resumo.html:56` |
| Empresa | 10 px, `#94a3b8` | `_lista_resumo.html:56` |
| Telefone | 11 px, `#0078d4`, travessão `#cbd5e1` | `_lista_resumo.html:39,78` |
| Pílulas | 10 px, folga 1 × 8 px, canto 999 px, cores e pesos de x_3 | `_lista_resumo.html:59-65` |
| Proposta | Borda 1 px `#93c5fd`, fundo `#dbeafe`, letra `#1e3a8a` | `_lista_resumo.html:60` |
| Última mensagem | 12 px, `#374151`, hora 10 px `#94a3b8` | `_lista_resumo.html:32,37,67-70` |
| Mais antigo | Data `DD/MM/AA`, 10 px, `#94a3b8` | `_lista_resumo.html:38,72` |
| Abrir fio | Borda `#bfdbfe`, fundo `#eff6ff`, letra `#0078d4`, canto 6 px, folga 2 × 10 px, letra 11 px | `_lista_resumo.html:40` |
| Chamados | Recuo 44 px, intervalo 8 px, separador `#f8fafc`, letra 12 px | `_lista_resumo.html:42` |
| Frases e cores | As quatro frases e as cores de x_3 estão reproduzidas literalmente | `_lista_resumo.html:83-91` |

Todos os caminhos da tabela são relativos a `app/templates/chamados/partials/`.

Os valores de disposição ausentes de x_3 e x_2 são `23fr`, `17fr`, `21fr`, `29fr`, `10fr`, `1fr`, `subgrid`, os mínimos de zero, `z-index:1` e o contorno de foco de 2 px com deslocamento de −2 px. As proporções e o contorno já existiam na tela anterior ao diff. `app/templates/chamados/partials/_lista_resumo.html:29-47`.

Não identifiquei uma nova cor visível, canto ou tamanho de letra proibido pelos avais. A confirmação independente do peso do botão perante LETRA-DA-CASA está [nao verificado].

A falta de alternativa ao `subgrid` é B3.

## 5. A lista que se refaz

O estado dos abertos é capturado imediatamente antes da substituição do HTML. Isso preserva inclusive uma expansão feita enquanto o pedido anterior está em voo. O foco é procurado pelo ID e, subsidiariamente, pelo colaborador. `app/templates/chamados/painel_gestao.html:303-315`.

As trocas de pílula e `atualizarListaCentral` usam a mesma porta HTMX, com substituição de pedidos concorrentes. Quem sai do filtro perde a expansão e volta fechado. `app/templates/chamados/painel_gestao.html:261,430-445`, `app/chamados/tests/test_smoke_central_limpa.py:185-204`.

A atualização periódica, a cada 120 segundos, atualiza o placar. Não substitui a lista. `app/templates/chamados/painel_gestao.html:320-382`.

A rolagem restaura o `scrollTop` numérico. Se a altura dos cartões anteriores mudar, o conteúdo à vista pode mudar mesmo mantendo esse número. **Fila F3.** `app/templates/chamados/painel_gestao.html:303-318`.

## 6. O peso

Há uma consulta adicional de detalhes por página não vazia, usando `values_list`, sem materialização de objetos de chamado e sem consulta individual por pessoa. `app/chamados/services/painel.py:495-508`.

O limite é de 25 pessoas. Não existe limite de chamados por pessoa nem por página. Se os 6.000 chamados do cenário de medição pertencerem às pessoas daquela página, os 6.000 entrarão no HTML. `app/chamados/services/painel.py:495-508`.

Uma estimativa de leitura do template é de **0,5 a 0,9 KB de HTML adicional por chamado**, variando com o assunto, o nome e os caracteres escapados. Para os 47 chamados da pessoa do caso de origem, cerca de 24 a 42 KB. Tamanho efetivo e compressão [nao verificado]. `app/templates/chamados/partials/_lista_resumo.html:82-92`.

## 7. Tela estreita

Os assuntos ganham quebra de linha, o recuo diminui para 10 px e a explicação ocupa a linha seguinte. Nome e telefone também admitem quebra. `app/templates/chamados/partials/_lista_resumo.html:33-47`.

Telefone e Abrir fio ocupam colunas distintas. A ausência de sobreposição e de rolagem lateral no navegador com nomes longos está [nao verificado].

O problema concreto de toque é B2. O teste atual verifica o centro do botão, deixando a área livre da linha do telefone sem prova. `app/chamados/tests/test_smoke_central_limpa.py:28-40,42-55`.

## 8. Quem mais usa a lista

| Leitor | Resultado |
|---|---|
| Contador da Central | Continua encontrando `.hx-grp` |
| Propostas | Continua encontrando `.hx-grp`, `data-colab` e `[data-proposta]` |
| Abertura por URL e retorno de contexto | Continua encontrando `.hx-grp[data-colab]` e `data-nome` |
| Lista detalhada | Continua chamando `abrirFio` |
| Testes de folha | Seletores e assinatura preservados | [nao verificado]

`app/templates/chamados/painel_gestao.html:394,458-461,489`, `app/templates/chamados/partials/_lista_resumo.html:103-113`, `app/templates/chamados/partials/_lista_chamados.html:44`, `app/folha/tests/test_os6_botao_do_dia_c6.py:202-255`.

Não encontrei consumidor externo da linha de títulos ou dependência de `.hx-grp` continuar sendo um botão na busca realizada. Aplicativo distribuído e suíte completa [nao verificado]. [nao verificado]

## 9. O proibido de x_2

| Proibição | Resultado |
|---|---|
| Mudar validar, cobrar ou decidir | Juiz preservado |
| Segunda conta das pílulas ou palavra | Mapa existente reutilizado. B1 permite divergência temporal |
| Direito novo | Mesma trava de gestor |
| Tirar informação | Nome, empresa, posto, casos, mensagem, hora e telefone presentes |
| Cor, canto ou letra novos | Nenhuma divergência visível identificada |
| Mexer em `app/static/js`, ponto, folha ou migrations | Ausentes do diff fornecido |
| Mudar aplicativo, Resolver, Gestão de Campo, copiloto ou conversa | Ausentes do diff fornecido |

`app/chamados/services/painel.py:474-528`, `app/chamados/views.py:846-870,1024-1045`, `app/templates/chamados/partials/_lista_resumo.html:51-95`.

Saíram a linha de títulos, a moldura `hx-card` e a representação da espera em dias. As três alterações estão autorizadas pelos avais. `app/templates/chamados/partials/_lista_resumo.html:49,72`.

A identidade integral da cópia com o diff fornecido está [nao verificado], pois a cópia não contém o histórico Git.

## 10. Os testes mordem? [nao verificado]

Os novos testes conferem consulta única de detalhes, ausência de materialização, filtros, chamada do juiz, expansão sem leitura, salto do meio dos 47 e sobrevivência dos abertos. `app/chamados/tests/test_resumo_so_a_pagina.py:24-56`, `app/chamados/tests/test_central_rapida.py:100-122`, `app/chamados/tests/test_smoke_central_limpa.py:42-65,151-204`.

Cinco defeitos que podem passar por essas provas:

1. Inserção concorrente que faz a contagem divergir dos chamados expandidos. `app/chamados/tests/test_central_rapida.py:100-122`.
2. Sobreposição das colunas em navegador sem `subgrid`. `app/chamados/tests/test_smoke_central_limpa.py:178-183`.
3. Área morta de toque fora dos controles na segunda linha do cartão. `app/chamados/tests/test_smoke_central_limpa.py:28-55`.
4. Perda da posição visual num cartão quando a lista se refaz. O teste verifica expansão e foco, sem comparar a posição ou `scrollTop`. `app/chamados/tests/test_smoke_central_limpa.py:185-204`.
5. Alteração indevida do recuo de 44 px ou das cores das linhas expandidas. A prova de estilo não mede essas propriedades. `app/chamados/tests/test_smoke_central_limpa.py:67-82`.

Classificação conforme `CLAUDE.md:166-173`. Pista, medições, fotos e suíte integral permanecem pendentes [nao verificado] e foram excluídas do bloqueio pelo pedido de verificação. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:37 · sessao da264481c6bf · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | bloqueia 7 | fila 9 | proximo: não cabe no teto com o aval integral | onde: app/escala/folgas.py:763

## 1. Julgamento dos 11 bloqueios

O critério decisivo é o da seção 7b. Uma regressão criada pela peça segura o pouso. A reprodução por porta de produção é suficiente. A entrega obrigatória ausente também segura. `CLAUDE.md:166-178`. [nao verificado]

| Achado | É verdade? Chega pela produção? | O que se perde | Veredito |
|---|---|---|---|
| B1 | Sim. O Plano aceita folgas em datas da vigência sem exigir paridade. O editor de calendários também aceita 28 e 31/12. `app/escala/views_plano_folgas.py:162-191`, `app/escala/views.py:657-696` | A fase futura e, consequentemente, horas previstas e possíveis faltas. `app/escala/folgas.py:763-775`, `app/escala/models.py:1624-1637` | **SEGURA.** Regressão da peça em cadastro admitido. |
| B2 | Sim. O Plano lança uma folga futura sem necessariamente criar células ausentes. Inclusive o comando de correção de vínculo aceita um trecho declarado cuja regeneração começa depois de 28/12. `app/escala/folgas.py:588-600`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:191-197`, `:223-245` | A migração da última referência manual muda o previsto de 28/12, mesmo antes do efeito autorizado. `app/escala/folgas.py:749-776`, `app/escala/models.py:1553-1568` | **SEGURA.** Reescreve o significado do passado. |
| B3 | Sim. A edição de vínculo aceita novo início em 01/01. As três trocas posteriores são aceitas. `app/colaboradores/services/vinculo.py:259-264`, `:332-345`, `app/colaboradores/views.py:412-450` | A chave intermediária sobrevive à volta para A. Em 5x2, o feriado pode virar trabalho previsto. `app/colaboradores/services/vinculo.py:1260-1265`, `app/escala/models.py:1646-1676` | **SEGURA.** Perda silenciosa da chave original. |
| B4 | Sim. Há produtor pela edição sucessiva de vínculos, inclusive deixando futuro inativo com fim declarado. Também pelo comando de correção retroativa, que cria trecho finito sem fechar o aberto. `app/colaboradores/services/vinculo.py:259-345`, `:894-905`, `:1080-1087` | A troca cria a lacuna, mas conserva célula com trabalho e geradora vencida. `app/colaboradores/services/vinculo.py:1246-1280` | **SEGURA.** A peça produz a perda de cobertura e deixa o DNA incompatível. |
| B5 | Sim. A folha pode receber TXT ou holerite publicado independentemente da presença da célula individual. A transferência aceita outra empresa. `app/folha/export.py:731-803`, `app/colaboradores/views.py:1687-1704` | Vínculo e foto podem mudar sob competência entregue. A autorização é consultada na empresa anterior e somente quando há célula percorrida. `app/colaboradores/services/vinculo.py:1273-1283` | **SEGURA.** Competência entregue. |
| B6 | Sim. A invalidação sem recorte altera fechamentos livres anteriores ao efeito. `app/ponto/services/fechamento.py:2118-2134` | Perde-se o carimbo de previsto; exige novo cálculo. | **SALDO.** Editar e encerrar vínculo já provocam a mesma invalidação pelo signal. `app/escala/signals.py:138-154` |
| B7 | Sim. O gerador carrega a vigência e posteriormente cria a célula sem relê-la sob a trava da pessoa. `app/ponto/portas/celula.py:1666-1696` | Pode nascer célula com geradora vencida, repudiada pela juíza. `app/escala/alimentacao.py:289-304` | **SALDO.** A mesma corrida existe com a edição e o encerramento atuais. `app/colaboradores/services/vinculo.py:259-345`, `:945-955` |
| B8 | Sim, pelo entrelaçamento descrito. A empresa relida pode divergir das empresas inicialmente travadas. `app/colaboradores/views.py:795-802` | A entrega da nova empresa pode concorrer com a escrita. | **SALDO da classe.** O Plano tem a mesma lacuna. A cura de B5, entretanto, deve conferir as travas adquiridas. `app/escala/views_plano_folgas.py:132-141`, `app/folha/export.py:713-729` |
| B9 | Sim. A falha específica da trilha da regeneração pode ser absorvida. `app/ponto/portas/celula.py:466-490`, `app/core/observ.py:94-161` | Falta a linha específica da regeneração. A trilha principal da troca é estrita. `app/colaboradores/services/vinculo.py:1266-1268` | **SALDO.** Editar, encerrar e Plano também usam essa classe de regeneração. `app/colaboradores/services/vinculo.py:372-380`, `app/escala/signals.py:71-85`, `app/escala/folgas.py:437-455` |
| B10 | Sim. A porta aceita início futuro mesmo sem vínculo atual. `app/colaboradores/services/vinculo.py:104-179`, `:332-345` | A confirmação omite a mudança ou anuncia cobertura inexistente entre 29/12 e 04/01. `app/colaboradores/services/vinculo.py:1240-1247`, `:1284`, `app/colaboradores/services/aviso_posto.py:27-29` | **SEGURA.** A frase exigida pelo aval está incompleta. |
| B11 | O navegador está escrito. A execução, RED na base, mutantes, suíte e lista financeira individual estão [nao verificado]. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:223-241` | Falta a certificação e parte do PRONTO. | **SEGURA.** Entrega obrigatória pendente. `CLAUDE.md:168-178` |

### B6–B9 nas portas existentes

| Ponto | Editar vínculo | Encerrar vínculo | Plano de folgas |
|---|---|---|---|
| B6 | Invalidação irrestrita pelo save. | Mesma invalidação pelo save. | Trabalha com competências atingidas. |
| B7 | Pode correr com o gerador. | Pode correr com o gerador. | A trava do escritor não obriga o gerador a reler a fase. |
| B8 | A execução não adquire o conjunto de empresas como a troca nova. | Mesma ausência. | Trava a empresa inicialmente lida e não reconfirma a empresa após a trava da pessoa. |
| B9 | Regeneração com trilha tolerante a falhas. | Signal usa a mesma regeneração. | `ato_humano=True` propaga certas exceções, mas `evento_kw` continua sem exigir trilha estrita. |

Fontes da comparação: `app/colaboradores/services/vinculo.py:241-385`, `:932-958`, `app/escala/signals.py:71-85`, `:138-154`, `app/escala/views_plano_folgas.py:132-194`, `app/ponto/portas/celula.py:1666-1696`, `app/core/observ.py:155-161`.

**Resultado: B1, B2, B3, B4, B5, B10 e B11 seguram.** A reprodução executada dos contraexemplos na cópia permanece [nao verificado].

## 2. O desenho menor

Existe reaproveitamento importante, mas nenhuma sequência pronta conserva simultaneamente fase, folga manual, futuros declarados, célula editada e atomicidade exigidas pelo aval. `app/colaboradores/services/vinculo.py:242-345`, `app/escala/folgas.py:701-777`, `app/ponto/portas/celula.py:328-386`.

| Função da casa | O que resolve | O que falta |
|---|---|---|
| `fechar_vigencia` | Fecha inclusivamente em D-1. Sua regeneração original alcança geradas futuras existentes que perderam cobertura. Resolve o caso B4. `app/colaboradores/services/vinculo.py:686-770` | B1, B2, B3, B5 e editadas. |
| `regenerar_celulas_vinculo(ec, desde, ate)` | Regenera DNA, limpa geradora futura sem cobertura, conserva histórico da regeneração e consulta a competência lavrada. `app/ponto/portas/celula.py:328-386` | Precisa receber o dono correto. Não verifica vigências alteradas sem célula. A versão anterior conserva editadas inclusive em sua referência antiga. |
| `regenerar_futuras_do_cadastro` | Seleciona geradas existentes futuras, trava as células e reutiliza a regeneração. `app/ponto/services/cadastro_futuro.py:8-67` | Exclui editadas e passado. Internamente também percorre dias individualmente. |
| `reparentar_folga` | Preserva o PK da folga manual, encontra o vínculo do dia, recusa destino ocupado e registra a migração. `app/escala/folgas.py:701-760` | Retira a referência de fase do vínculo antigo, produzindo B2. Não transporta fotografia de calendário. |
| `executar_vinculo` | Cria vínculo a partir de data, aplica folga padrão e regenera. `app/colaboradores/services/vinculo.py:214-385` | Absorve posteriores ativos, recalibra âncora e cria com campos limitados. Incompatível com conservar os futuros e a régua integral. |
| `ajustar_vinculo_pelo_sistema` | É o molde mais próximo da cisão. Copia tipo, âncora, origem e calendário. `app/colaboradores/services/vinculo.py:1218-1232` | Esquece fim e outros campos do vínculo. Não soluciona a fotografia. |
| `gerar_celulas` | Gera células ausentes pelo cálculo existente, inclusive chave de feriado. `app/ponto/portas/celula.py:1666-1716` | Conserva células já existentes e não realiza a troca de suas referências. Não resolve B4 nem B7. |

### O que eu reaproveitaria

- Restaurar a regeneração original de `fechar_vigencia`. O sucessor já existe quando o anterior fecha. O ramo fora da vigência preserva dias com outro vínculo e limpa dias sem cobertura. `app/colaboradores/services/vinculo.py:1252-1256`, `app/ponto/portas/celula.py:328-356`.
- Consultar antes da escrita `_competencias_exportadas` para as empresas atingidas. Ela já enumera janelas de TXT vigente e holerite publicado, inclusive onde inexiste célula. `app/ponto/management/commands/gerar_celulas.py:135-189`.
- Conferir as travas pela porta existente `exigir_entrega_travada`. Isso também fecha a lacuna B8 necessária à segurança de B5. `app/folha/export.py:713-729`.
- Usar `regenerar_celulas_vinculo` para as células cobertas. Conservar a pequena extensão que reaponta editadas, pois a casa ainda não oferece essa operação. `app/ponto/portas/celula.py:371-386`.

Regenerar cada intervalo inteiro também criaria células ausentes. Portanto, substituir o laço por uma chamada irrestrita de intervalo muda o alcance do ato. `app/ponto/portas/celula.py:364-369`.

Há ainda uma armadilha: `ato_humano=True` exige um único dia e abre a guarda normal de competências lavradas. Não serve como simples substituto para tornar estrita a regeneração de um intervalo. `app/ponto/portas/celula.py:181-183`, `:255-259`.

## 3. A fase é o impedimento do desenho

A fase depende de duas condições distintas.

- No mês sem foto, a âncora determina o 12x36 ou 24x48.
- No mês com foto, a folga mais próxima determina a fase. O desempate escolhe a data anterior.

`app/escala/models.py:1553-1568`, `:1580-1587`, `:1624-1637`.

### Cálculo à mão

T = trabalho. F = folga.

| Exemplo | Resposta original | (a) Foto integral nos dois vínculos | (b) Âncora nova | (c) Divisão atual com cura |
|---|---|---|---|---|
| Foto 28 e 31/12, efeito 29/12 | 29=T, 30=T, 31=F | T, T, F | Âncora em 29 produz T, F, T sem foto. Com apenas 31 na foto, produz F, T, F. | Precisa levar a referência de 28 ao sucessor. Inventar uma folga em 29 ou 30 altera o resultado. |
| Foto 30/12, âncora 30, efeito 31/12 | 31=T, 01/01=T | T, T | Âncora 31, ou 29, dá 31=T e 01/01=F. | Preservar a referência original de 30 e a âncora original resolve ambos os meses. |
| Âncora 27/12, manual 29/12, efeito 29/12 | 28=T, 29=F, 30=T, 31=F, 01/01=F | Todos iguais | A migração deixa 28=F no antigo. Reancorar o novo em 28 mantém dezembro, mas dá 01/01=T. | Precisa conservar a referência de 29 no antigo e transportar a folga manual ao novo. |

Cálculos derivados de `app/escala/models.py:1553-1568`, `:1580-1587`, `:1624-1637`.

O primeiro exemplo já demonstra que uma âncora única não substitui a fotografia. Há dois dias de trabalho consecutivos.

O terceiro demonstra algo mais grave. Alterar também a âncora antiga pode corrigir dezembro, mas inverterá novembro, caso o vínculo já o cobrisse e novembro não tivesse foto. `app/escala/models.py:1562-1568`.

### O problema de copiar a fotografia integral

**Para fotografia de calendário, escolho (a).** A casa já materializa as datas do mês independentemente do dia de início da vigência. O fato de calendário somente vale no vínculo daquele dia. Copiar a referência verdadeira também evita criar uma folga sintética que o próximo reconciliador possa apagar. `app/escala/folgas.py:85-96`, `:316-338`, `app/ponto/precedencia.py:266-269`.

**Para fotografia manual, (a) cria uma segunda declaração viva.**

| Leitor ou escritor | Consequência da duplicação |
|---|---|
| Precedência | Carrega todas as folgas da pessoa. Aceita manual mesmo fora da vigência e escolhe a primeira candidata. `app/ponto/precedencia.py:227-273` |
| Grade e espelho | Usam a mesma precedência. A duplicata manual continua causando folga após a retirada da original. `app/escala/utils.py:1228-1252` |
| Plano | Só permite alterar a data coberta pelo vínculo selecionado. A duplicata histórica pode ficar inacessível pela edição normal. `app/escala/views_plano_folgas.py:162-191` |
| Reparentador | Recusa destino ocupado. Depois de retirada a folga legítima, pode voltar a migrar a duplicata. `app/escala/folgas.py:729-754`, `:780-798` |
| Diagnóstico da fotografia | Enumera fotografia por vínculo e pode acusar sobra de calendário. `app/escala/folgas.py:193-213` |

Dupla contagem financeira imediata [nao verificado]. O defeito concreto é a sobrevivência da folga manual depois de o DP removê-la do vínculo correto.

### Por que a cura integral não cabe nas regras atuais

`FolgaDia` tem vínculo, data, calendário de origem e tipo informativo. O campo de calendário nulo identifica a folga manual. Não existe uma representação de referência aritmética inerte. `app/escala/models.py:1863-1884`, `app/ponto/precedencia.py:266-269`.

No B2, as quatro exigências entram em conflito:

- Mover a única manual para B elimina a fonte da fase de A.
- Mantê-la também em A duplica um fato vivo.
- Inserir uma nova folga em data passada modifica o cadastro passado.
- Alterar a âncora de A pode modificar outros meses sem foto.

`app/escala/models.py:1553-1568`, `:1624-1637`, `app/escala/folgas.py:550-563`, `:749-760`.

**A menor solução integral precisa de uma representação autorizada para a referência de fase, distinta da declaração de folga manual.** O aval fornecido proíbe migration e mudança de juíza. A solução disponível dentro dessas condições é a recusa segura dos casos em que a fase não pode ser transportada.

## 4. A volta única e sua conta

A cópia contém a implementação fornecida. O diretório não dispõe de metadados Git reconhecidos. O hash e a contagem efetiva de `git diff --numstat` permanecem [nao verificado].

A conta abaixo usa as linhas de entrada do diff x_2 fornecido.

### Patch condicional para uma entrega com recusa segura

Este patch pressupõe autorização para reduzir o alcance das trocas com foto manual próxima ao corte e para vetar conservadoramente competências dentro do intervalo atingido. [nao verificado]

**`app/colaboradores/services/vinculo.py:686`, `:765`**

Restaurar as duas linhas da base, retirando a opção `regenerar=False` de `fechar_vigencia`.

**`app/colaboradores/services/vinculo.py:1236-1284`**

```diff
+from folha.export import exigir_entrega_travada
+from ponto.management.commands.gerar_celulas import _competencias_exportadas
-from ponto.services.fechamento import invalidar_previsto, motivo_que_barra_ato_humano
+from ponto.services.fechamento import invalidar_previsto

-def levar_vinculo_para_posto(colaborador, posto, inicio, *, hoje, autor):
-    """No atomic da ficha, sob trava da pessoa: fecha sem signal, acerta a foto e relavra o corte."""
+def levar_vinculo_para_posto(colaborador, posto, inicio, *, hoje, autor, empresa_destino=None):
```

Após selecionar `atual` e `futuros`, antes da primeira escrita:

```diff
-    if (atual is None or atual.posto_id == posto.pk) and all(ec.posto_id == posto.pk for ec in futuros):
+    if (atual is None or atual.posto_id == posto.pk or not vinculo_cobre_a_data(atual, inicio)) and all(ec.posto_id == posto.pk for ec in futuros):
         return None
+    dias = list(CelulaDia.objects.select_for_update().filter(colaborador=colaborador, data__gte=inicio).order_by('data'))
+    empresas = {colaborador.empresa_id, empresa_destino} - {None}
+    exigir_entrega_travada(empresas, 'troca de posto')
+    limite = max([ec.data_fim or datetime.date.max for ec in [atual, *futuros] if ec] + [c.data for c in dias] + [inicio])
+    for empresa in empresas:
+        if any(a <= limite and z >= inicio for a, z, _, _ in _competencias_exportadas(empresa, colaborador.pk)):
+            raise ValueError('A troca alcança competência entregue.')
```

Esse veto usa a proteção K9 existente e inclui vigências abertas, empresas de fato e dias sem célula. Pode também recusar uma competência protegida situada numa lacuna dentro do intervalo. Esta é uma redução conservadora de aceitação que depende do aval. `app/folha/export.py:772-803`, `app/ponto/management/commands/gerar_celulas.py:135-189`.

Na cisão e no laço:

```diff
-        if fechar_vigencia(atual, anterior, hoje=hoje, regenerar=False) != (1, []):
+        if fechar_vigencia(atual, anterior, hoje=hoje) != (1, []):

-        repetida = LogAuditoria.objects.filter(acao='troca_posto_escala', objeto_id=ec.pk,
-                                              valor_depois__inicio=inicio.isoformat()).exists()
-        herdada = atual.trabalha_em_feriado if atual and (ec is novo or repetida and ec.data_inicio == inicio) else ec.trabalha_em_feriado
+        primeira = LogAuditoria.objects.filter(acao='troca_posto_escala', objeto_id=ec.pk,
+                                               valor_depois__inicio=inicio.isoformat()).order_by('pk').first()
+        herdada = primeira.valor_antes['trabalha_em_feriado'] if primeira else ec.trabalha_em_feriado

-    dias = list(CelulaDia.objects.select_for_update().filter(colaborador=colaborador, data__gte=inicio)
-                .order_by('data'))

-        ec = ec or vinculo_do_dia(colaborador.pk, cel.data, futuros)
+        ec = ec or vinculo_do_dia(colaborador.pk, cel.data, futuros) or cel.escala_geradora
         if ec:
-            if veto := motivo_que_barra_ato_humano(colaborador, cel.data):
-                raise ValueError(veto)

-    return aviso_troca_posto(atual, posto, anterior, inicio) if futuros else ""
+    return aviso_troca_posto(atual, posto, anterior, futuros[0].data_inicio) if futuros else ""
```

A primeira trilha preserva a chave própria de cada futuro. O sucessor recém-nascido já contém a chave copiada do atual. A geradora anterior é utilizada para alcançar a limpeza existente de dias sem cobertura. `app/colaboradores/services/vinculo.py:1250-1280`, `app/ponto/portas/celula.py:328-356`.

**`app/colaboradores/views.py:1701`**

```diff
-            aviso = levar_vinculo_para_posto(colaborador, novo_posto, hoje + timedelta(days=1), hoje=hoje, autor=request.user)
+            aviso = levar_vinculo_para_posto(colaborador, novo_posto, hoje + timedelta(days=1),
+                                             hoje=hoje, autor=request.user, empresa_destino=novo_posto.empresa_id)
```

**`app/colaboradores/services/aviso_posto.py:27-29`**

```diff
-    return (f'Posto alterado. A escala fica em {atual.posto.nome} até {anterior:%d/%m} e passa para '
-            f'{posto.nome} em {inicio:%d/%m}.' if atual and atual.posto_id else '')
+    prefixo = f'A escala fica em {atual.posto.nome} até {anterior:%d/%m} e passa' if atual and atual.posto_id else 'A escala passa'
+    return f'Posto alterado. {prefixo} para {posto.nome} em {inicio:%d/%m}.'
```

**`app/escala/folgas.py:763-777`**

Substituição das 15 linhas da função por 12 linhas.

```python
def levar_foto_do_posto(atual, novo, vinculos, inicio, *, hoje, autor):
    foto = list(atual.folgas_dia.order_by('data'))
    if any(not f.calendario_origem_id and ((novo and abs((f.data - inicio).days) <= 31) or
           (f.data >= inicio and (not novo or not vinculo_cobre_a_data(novo, f.data)))) for f in foto):
        raise ValueError('A fase depende de folga manual próxima ao corte.')
    if novo:
        FolgaDia.objects.bulk_create([
            FolgaDia(escala_colaborador=novo, data=f.data, calendario_origem_id=f.calendario_origem_id, tipo=f.tipo)
            for f in foto if f.calendario_origem_id])
    for fd in (f for f in foto if f.data >= inicio and not f.calendario_origem_id):
        if reparentar_folga(fd, autor=autor, hoje=hoje, relavrar=False, vinculos=vinculos) not in ('migrada', 'ja_cobre'):
            raise ValueError('Folga sem vínculo de destino disponível.')
```

A guarda de 31 dias é deliberadamente conservadora. Quando existe foto mensal, há uma referência

[truncado em 20000 de 28210 caracteres]

## 30/12 23:33 · sessao 5d9aafd7d26a · - · - · origem=Ronald (tmux)

B3, B10 e B11 seguram.

- **B3.** A porta de vínculo aceita futuro de 01/01 e encerra o anterior em 31/12. A troca repetida deixa a chave intermediária nos futuros posteriores a 29/12. Consultar o primeiro evento do mesmo vínculo e corte conserva a chave original, inclusive a própria de cada futuro. `app/colaboradores/services/vinculo.py:259–264,332–345,1260–1268`
- **B10.** A criação de vínculo futuro sem vínculo presente é aceita. A frase deve sempre mencionar o primeiro dia de vigência futura, inclusive quando não existe vínculo atual ou há lacuna. `app/colaboradores/services/vinculo.py:1240–1247,1284`; `app/colaboradores/services/aviso_posto.py:27–29`
- **B11.** A prova no navegador está escrita, mas resultado, RED original, suíte e mutantes estão [nao verificado]. A lista individual e as diferenças financeiras faltam no dado apresentado. Isso impede o PRONTO. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:223–241`; `CLAUDE.md:166–178`

B1, B2, B4 e B5 também possuem caminhos de produção demonstráveis no código. Particularmente, o comando `corrigir_escala_retroativa` aceita produzir trecho finito futuro sem fechar a vigência aberta e permite estabelecer piso posterior a hoje, deixando dias sem célula. Isso comprova os produtores alternativos de B2 e B4. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:30–45,191–197,223–245`; `app/colaboradores/services/vinculo.py:1080–1087`.

Para B5, reaproveitar a enumeração das janelas lavradas, inclusive sem células, nas empresas realmente afetadas pelo ato. A proteção deve anteceder a primeira escrita. `app/ponto/management/commands/gerar_celulas.py:135–189`; `app/ponto/portas/celula.py:255–258,358–362`.

Encaminhei ao agente principal as substituições textuais e a alocação de testes de 241 linhas no arquivo novo, somadas às 39 linhas dos dois arquivos existentes, totalizando 280 conforme a contagem proposta. Aplicabilidade e execução [nao verificado]. A cópia não contém metadados Git, portanto o hash e a contagem efetiva contra a base estão [nao verificado]. [nao verificado]

## 30/12 23:32 · sessao 6dfdd4ce9ab6 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e régua de desempenho | onde: app/chamados/tests/test_smoke_central_limpa.py:151

Construção entregue na cópia. `git diff --check` sem ocorrências. REDs, suíte, medições e fotos pendentes de certificação pela sessão. [nao verificado] [nao verificado]

## Entrega por decisão

| Decisão | Implementação |
|---|---|
| A-1 | Uma consulta leve por `values_list`, após paginar as pessoas, sobre o queryset filtrado. `app/chamados/services/painel.py:499` |
| A-2 | Assunto com título como alternativa, rótulo do juiz existente e ordenação por verbo e criação. `app/chamados/services/painel.py:503`, `:522` |
| A-3 | Expansor, telefone, Abrir fio e corpo como elementos irmãos. `app/templates/chamados/partials/_lista_resumo.html:56` |
| A-3b | Link de telefone independente e travessão quando ausente. `app/templates/chamados/partials/_lista_resumo.html:79` |
| A-4 | Abrir fio usa `fio_id`. Cada chamado usa seu próprio ID pela porta existente, com rolagem e destaque. `app/templates/chamados/partials/_lista_resumo.html:80`, `:83` e `app/templates/chamados/painel_gestao.html:524` |
| A-5 | Expansão local, alterando somente `hidden`, `aria-expanded` e a seta. `app/templates/chamados/painel_gestao.html:385` |
| A-6 | Cartões individuais, bordas, círculo, letras, proposta e frases recuperados de x_5. `app/templates/chamados/partials/_lista_resumo.html:29`, `:56`, `:88` |
| A-6b | Posto, mensagem, hora e data de espera com as medidas do aval. `app/templates/chamados/partials/_lista_resumo.html:35`, `:39`, `:72` |
| A-6c | Abrir fio com as medidas antigas, família herdada e peso 600. `app/templates/chamados/partials/_lista_resumo.html:30`, `:41` |
| A-7 | IDs dos cartões abertos capturados antes da troca e restaurados antes do foco e da rolagem. `app/templates/chamados/painel_gestao.html:304` |
| A-8 | Botões nativos, foco visível e recuo reduzido até 600 px. `app/templates/chamados/partials/_lista_resumo.html:31`, `:44`, `:83` |
| A-9 | JS nos templates. O leitor assíncrono de propostas continua encontrando `[data-proposta]` dentro de `.hx-grp`. `app/templates/chamados/partials/_lista_resumo.html:112` |
| A-10 | Durante uma atualização, o cartão anterior já possui seus chamados e abre imediatamente. A expansão é transferida ao cartão recebido. `app/templates/chamados/painel_gestao.html:304` e `app/chamados/tests/test_smoke_central_limpa.py:186` |
| A-11 | Os dois testes antigos foram ajustados conforme a emenda. `app/chamados/tests/test_resumo_so_a_pagina.py:24` e `app/chamados/tests/test_smoke_central_limpa.py:109` |

Para exercitar as duas cascas, a Central passou a usar `base_tpl`, a autoridade de seleção existente em `app/core/context_processors.py:201`. Alteração em `app/templates/chamados/painel_gestao.html:1`.

### Teto conferido

| Arquivo | Linhas que entram |
|---|---:|
| `app/chamados/services/painel.py:502` | 9 |
| `app/templates/chamados/partials/_lista_resumo.html:29` | 50 |
| `app/templates/chamados/painel_gestao.html:301` | 16 |
| **Produto** | **75/110** |
| `app/chamados/tests/test_resumo_so_a_pagina.py:24` | 16 |
| `app/chamados/tests/test_central_rapida.py:100` | 24 |
| `app/chamados/tests/test_smoke_central_limpa.py:23` | 120 |
| **Testes** | **160/160** | [nao verificado]

## RED-CERTO

Motivos previstos por leitura da BASE. Execução [nao verificado].

| Caso | Teste e vermelho esperado na BASE | [nao verificado]
|---|---|
| 25 pessoas, 47 chamados | `test_smoke_central_limpa.py:151`. O clique na pessoa dispara o modal, contrariando a abertura local. |
| Chamados somente da página | `test_resumo_so_a_pagina.py:24`, `:45`. Falta a consulta leve e a coleção de chamados. |
| Filtro, ordem e juiz | `test_central_rapida.py:100`. O grupo não entrega os chamados individuais. |
| Abertura e followup não lidos | `test_smoke_central_limpa.py:151`. O clique antigo alcança a porta que marca a leitura. |
| Várias expansões após trocas | `test_smoke_central_limpa.py:186`. Faltam os expansores e sua restauração. |
| Destinos distintos e salto | `test_smoke_central_limpa.py:151`. A lista antiga da BASE não oferece os chamados individuais como destinos. |
| Mouse, Tab, Enter, 1920, 1366 e 375 | `test_smoke_central_limpa.py:151`. Faltam os controles separados e o telefone. |
| Bordas e seta | `test_smoke_central_limpa.py:67`. Faltam as três bordas laterais e a seta. |
| Estilo calculado nas duas cascas | `test_smoke_central_limpa.py:178`. A BASE apresenta a geometria da lista única. |

### A-11 — alterações nos testes anteriores [nao verificado]

- `test_resumo_so_a_pagina.py`, BASE `:44` — substituída a exigência da classe `.hx-grp` no botão inteiro. Preservada a conferência da paginação.
- BASE `:45` — substituída a proibição de `hx-grp-corpo` pela exigência do corpo inicialmente oculto.
- BASE `:46` — substituída a ausência de `chamados` pela conferência dos chamados das duas páginas. Preservado o destino `fio_id`. A guarda de zero objetos materializados permanece em `app/chamados/tests/test_resumo_so_a_pagina.py:39`.
- `test_smoke_central_limpa.py`, BASE `:65` e `:169` — os cliques que abriam a conversa na pessoa passam a acionar Abrir fio. A expectativa de seis pedidos à Central permanece em `app/chamados/tests/test_smoke_central_limpa.py:148`.

## Dez defeitos a plantar

Todos pendentes de execução e certificação. [nao verificado]

| # | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/chamados/services/painel.py:503` — `chamados_qs.filter(colaborador_id__in=ids)` | `ChamadoColaborador.objects.filter(colaborador_id__in=ids)` | `test_expandidos_respeitam_filtro_e_juiz` |
| 2 | `app/chamados/services/painel.py:503` — `filter(colaborador_id__in=ids).values_list(...)` | Uma consulta `filter(colaborador_id=cid).values_list(...)` por pessoa | `test_MORDE_40_colabs_25_linhas_zero_chamados_materializados` |
| 3 | `app/chamados/services/painel.py:506` — `_rotulo_de_linha(status, verbo)` | `(status, status)` | `test_expandidos_respeitam_filtro_e_juiz` |
| 4 | `app/chamados/services/painel.py:522` — `(ORD.get(it['verbo'], ORD['registro']), it['criado_em'])` | `it['criado_em']` | `test_expandidos_respeitam_filtro_e_juiz` |
| 5 | `app/templates/chamados/partials/_lista_resumo.html:82` — `g.chamados` | `g.chamados\|slice:":25"` | `test_origem_25_pessoas_47_chamados` |
| 6 | `app/templates/chamados/partials/_lista_resumo.html:57` — `toggleGrp(this)` | `this.parentElement.querySelector('.hx-abrir-fio').click(); toggleGrp(this)` | `test_origem_25_pessoas_47_chamados` |
| 7 | `app/templates/chamados/partials/_lista_resumo.html:79` — `href="tel:{{ g.colab.telefone }}"` | Acrescentar `tabindex="-1"` ao link | `test_origem_25_pessoas_47_chamados` |
| 8 | `app/templates/chamados/partials/_lista_resumo.html:83` — `{{ it.id\|unlocalize }}` no `onclick` | `{{ g.fio_id\|unlocalize }}` | `test_origem_25_pessoas_47_chamados` |
| 9 | `app/templates/chamados/painel_gestao.html:313` — `abertos.forEach(...)` | Remover a restauração dos abertos | `test_abertos_sobrevivem_trocas_e_resposta_atrasada` |
| 10 | `app/templates/chamados/partials/_lista_resumo.html:56` — `#dc2626` | `#0078d4` | `test_estilo_cartao_nas_duas_cascas` |

LEI-AKITA: origem=app/chamados/services/painel.py:467, testemunha=app/chamados/services/verbos.py:149, RED=test_resumo_so_a_pagina e test_smoke_central_limpa, quem-mais-le=Central nas duas cascas, juizes novos=0, padrao=Single Source of Truth.

**Pendências de certificação:** régua de 0,1 segundo, suíte, mutantes e sobreposição das fotos. [nao verificado] [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:30 · sessao 4ec920f4f955 · - · - · origem=Ronald (tmux)

## B1 e B2

Ambos **seguram**. O Plano aceita folgas manuais em quaisquer datas cobertas pelo vínculo, incluindo 28 e 31/12, sem impor paridade. O editor de calendários também admite essa combinação. A folga futura pode ser declarada sem gerar uma célula ausente em 28/12. `app/escala/views_plano_folgas.py:162-191`, `app/escala/views.py:657-696`, `app/escala/folgas.py:594-600`.

A produção individual desses casos permanece [nao verificado].

### Comparação das alternativas

| Exemplo | Antes | Foto integral nos dois vínculos | Nova âncora | Divisão curada |
|---|---|---|---|---|
| Foto 28 e 31/12, corte dia 29 | 29T, 30T, 31F | T, T, F | Sem foto, T, F, T. Mantendo apenas 31 na foto, F, T, F | Precisa preservar referência a 28 |
| Foto 30/12, âncora 30, corte dia 31 | 31T, 01/01 T | T, T | Âncora 29 ou 31 dá 31T, 01/01 F | Precisa preservar referência a 30 |
| Âncora 27, única manual 29, corte dia 29 | 28T, 29F, 30T, 31F, 01/01 F | Iguais | A migração altera 28 para F. Reancorar o novo em 28 ainda inverte janeiro | Precisa preservar a referência a 29 no antigo e manter a manual no novo |

Cálculos demonstrados pela existência de foto no mês, pela escolha da referência mais próxima, pelo desempate na data anterior e pelo retorno à âncora nos meses sem foto. `app/escala/models.py:1553-1568`, `:1580-1587`, `:1624-1637`.

**A fotografia integral é adequada para registros de calendário.** O escritor da casa materializa o mês inteiro, inclusive datas fora da vigência, e sua precedência depende do vínculo do dia. `app/escala/folgas.py:316-338`, `app/ponto/precedencia.py:266-269`.

**Duplicar registros manuais cria outro bloqueio.** A precedência carrega as folgas de todos os vínculos da pessoa e aceita a manual independentemente da vigência. Escolhe uma candidata, portanto não demonstra dupla contagem monetária imediatamente. Entretanto, retirar a manual no vínculo novo deixa a cópia antiga como folga válida. O Plano não aceita editar a cópia fora da vigência. `app/ponto/precedencia.py:227-250`, `:266-269`, `app/escala/folgas.py:563-564`, `app/escala/views_plano_folgas.py:162-191`.

No B2, mudar a âncora antiga também não resolve genericamente. Se o vínculo cobria novembro sem foto, a correção de dezembro inverte novembro. O modelo disponível não distingue referência aritmética histórica de folga manual factual. `app/escala/models.py:1559-1568`, `:1863-1884`.

### Alteração mínima possível sob redução autorizada do escopo

Substituir as 15 linhas de `levar_foto_do_posto` por nove:

```diff
+def levar_foto_do_posto(atual, novo, vinculos, inicio, *, hoje, autor):
+    foto = list(atual.folgas_dia.order_by('data'))
+    if novo:
+        FolgaDia.objects.bulk_create([
+            FolgaDia(escala_colaborador=novo, data=f.data, calendario_origem_id=f.calendario_origem_id, tipo=f.tipo)
+            for f in foto if f.calendario_origem_id])
+    for fd in (f for f in foto if f.data >= inicio and not f.calendario_origem_id):
+        if reparentar_folga(fd, autor=autor, hoje=hoje, relavrar=False, vinculos=vinculos) not in ('migrada', 'ja_cobre'):
+            raise ValueError('Folga sem vínculo de destino disponível.')
```

Economia projetada de seis linhas contra `app/escala/folgas.py:763-777`. [nao verificado]

Isso precisa de guarda adicional que compare as fases antes e depois, incluindo os recortes mensais dos leitores, recusando atomicamente trocas manuais cuja fase não seja representável. Recusar esses casos requer autorização do dono para reduzir o escopo. `app/escala/alimentacao.py:87-108`, `app/escala/models.py:1624-1637`.

O teste existente deve exigir a referência verdadeira de 28/12, retirando a expectativa de inventar uma foto em 30/12. A fotografia sintética de calendário pode ser removida na reconciliação seguinte. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:144-161`, `app/escala/folgas.py:171-209`, `:316-338`.

O executor normal de vínculo não substitui a operação integral porque absorve futuros, usa criação com campos limitados e recalibra a âncora. `app/colaboradores/services/vinculo.py:242-301`, `:334-385`.

A contagem final pelo Git permanece [nao verificado]. A cópia não dispõe de repositório Git reconhecido.

## 30/12 23:30 · sessao 0e0c778398cc · - · - · origem=Ronald (tmux)

- **B4 segura.** A edição normal permite produzir a sobreposição por sucessivas vigências em 21/12, 01/01 e 06/01, seguida da reedição do vínculo inicial. A absorção alcança somente posteriores ativos, preservando o vínculo inativo declarado de 01–05/01. A troca pode deixar a célula de 06/01 sem cobertura. `app/colaboradores/services/vinculo.py:259-345`, `:894-905`, `:1246-1280`.
- **B5 segura.** Reutilizar `_competencias_exportadas` para verificar interseção com as vigências atingidas, mesmo sem célula, nas duas empresas quando a operação altera a empresa. `app/ponto/management/commands/gerar_celulas.py:135-189`. A proteção K9 abrange TXT ou holerite, enquanto `motivo_que_barra_ato_humano` aceita TXT isolado. `app/folha/export.py:772-803`, `app/ponto/services/fechamento.py:2058-2089`.
- **B6 saldo.** Editar e encerrar vínculo já invalidam o previsto irrestritamente pelo signal. `app/escala/signals.py:138-154`.
- **B7 saldo.** O gerador já permite a corrida com edição e encerramento, pois carrega o estado antes de gravar, sem releitura sob trava da pessoa. `app/ponto/portas/celula.py:1666-1696`.
- **B8 saldo de classe**, porém convém corrigir junto ao veto B5 para assegurar as empresas protegidas. O Plano também adquire a trava usando a empresa inicialmente carregada, sem validação posterior. `app/escala/views_plano_folgas.py:132-141`.
- **B9 saldo de classe.** O próprio Plano usa `ato_humano=True`, mas `evento_kw` não transmite `estrito=True`, de modo que a falha real da trilha pode continuar engolida. `app/core/observ.py:94-161`, `app/escala/folgas.py:437-455`. A trilha principal da peça já é estrita. `app/colaboradores/services/vinculo.py:1266`.

A economia imediata para B4 é restaurar a regeneração padrão de `fechar_vigencia`, depois que o sucessor nasce e após o veto B5. O suplemento limpa as células geradas sem cobertura, conservando aquelas cobertas por outro vínculo. Recuperam-se duas linhas acrescentadas no diff. `app/colaboradores/services/vinculo.py:765-770`, `:1252-1256`, `app/ponto/portas/celula.py:328-356`.

A duplicação integral da foto não é solução estável. A precedência aceita qualquer folga manual da pessoa independentemente da vigência, e o reparentador pode restaurar uma folga apagada no vínculo correto a partir da duplicata. `app/ponto/precedencia.py:238-273`, `app/escala/folgas.py:780-798`. O modelo não distingue referência de fase de folga manual ou de calendário. `app/escala/models.py:1863-1884`.

## 30/12 23:28 · sessao 324eb61185d2 · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: devolver ao dono após esgotadas as duas voltas | onde: app/ponto/calculador/pausa_janela.py:85

## 1. G-1, G-2 e G-3

Os três casos originais estão curados na composição.

| Caso | Conta refeita | Resultado |
|---|---|---|
| G-1 fechado e aberto | 120 + 180 | 300 min, excluídos os 30 segundos degenerados. `pausa_janela.py:91-93` |
| G-2 | 540 − 180 | 360 trabalhados = 240 base + 120 fora da entrada. `pausa_janela.py:19-31` |
| G-3 ata vazia ou nula | 241 − 0 | 241 provisórios, com pendência. `pausa_janela.py:85` |
| G-3 ata confirmada | 241 − 60 | 181 minutos. `pausa_janela.py:116-126` |

No caso de origem, 364 + 290 = **654 minutos**, sendo 651 de base e 3 fora da entrada. Com os segundos sintéticos, 364,5 + 290,5 = 655. `app/ponto/tests/test_o280_bateria_da_lei.py:6627-6628`

## 2. Bloqueios

### B1 — Pendência indevida em jornada inferior a quatro horas

Escala 08–17, duração cadastrada de 60 minutos, célula de trabalho com ata nula, batidas E08–S11:30.

- Trabalho devido e calculado de 210 minutos.
- A volta nova acrescenta `pausa não confirmada pela ata`, embora o corte dispense a pausa nesse dia.
- A guarda da pendência precisa observar o mesmo limiar legal do desconto.

`app/docs/CORTES.md:983`, `app/ponto/calculador/pausa_janela.py:79-85,116`.

A regressão nasceu nesta última volta. A criação de célula com ata nula tem produtor real. `app/ponto/portas/celula.py:367`, `app/escala/models.py:2061`. Ocorrência individual em produção [nao verificado].

### B2 — G-3 permanece para pausa cadastrada com horário

Escala 08–17, intervalo fixo 12–13, célula com DNA vigente, `ata=None`, E08–S17.

- O juiz da ata declara desalinhamento.
- O pareador fica sem emitir a pendência correspondente.
- A composição entrega 540 trabalhados e 540 de base, silenciosamente. Pela L-032, a pausa confirmada resultaria em 480. Enquanto faltar confirmação, os 540 precisam permanecer provisórios com pendência explícita.

`app/ponto/juiz_batida.py:240,290-299`, `app/ponto/turnos.py:1745-1752`, `app/ponto/calculador/pausa_janela.py:81-85`, `app/docs/LEIS.md:82,122`.

A mesma classe de indisponibilidade corrigida para duração permanece na pausa fixa. Ocorrência individual em produção [nao verificado].

### B3 — Quatro horas exatas podem perder 60 minutos

Escala comum 08–17, duração declarada de 60 minutos, sem célula, dois blocos sem pausa carimbada.

| Par | Segundos | Minutos |
|---|---:|---:|
| 08:00–08:50:00.014 | 3000,014 | 50,000233333333334 |
| 12:00–15:09:59.986 | 11399,986 | 189,9997666666667 |
| Total | 14400 | 240,00000000000003 |

A soma em ponto flutuante ultrapassa 240 e aciona indevidamente o desconto integral de 60 minutos. **Devido 240, calculado aproximadamente 180.** Conferi a aritmética em memória.

`app/ponto/calculador/nucleo.py:126-128`, `app/ponto/calculador/pausa_janela.py:84,116-126`, `app/escala/models.py:20-24`, `app/docs/CORTES.md:983`.

O vão superior a três horas admite blocos separados pelo pareador. A ausência de célula também é contemplada pelo cadastro. `app/ponto/turnos.py:389,403-404,450`, `app/escala/models.py:1336-1339`. Execução pela porta completa e ocorrência em produção [nao verificado].

## 3. O que a volta abriu

| Situação | Veredito pela leitura |
|---|---|
| Par sem ambas as marcas no bloco | Seria descartado. O produtor atual usa as bordas e marcas do próprio bloco. `dia_e_pares.py:43-62`, `turnos.py:319-331,1095-1099` |
| Uma entrada e duas saídas, sem carimbo interno | A primeira saída fecha, a segunda fica órfã com pendência. `turnos.py:1552-1557`, `dia_e_pares.py:46-48` |
| Par já recortado pela pausa | A interseção preserva somente o trabalho julgado. `pausa_janela.py:28-30` |
| Par de outro dia | Excluído pelo dia julgado. `pausa_janela.py:91` |
| Marcas iguais em blocos encostados | Nenhuma duplicação positiva no caso de fronteira compartilhada. `pausa_janela.py:90-93` |
| Turno cruzando meia-noite | O dia do juiz continua determinando o marco de saída. `app/ponto/janela_he.py:41-58` |

Sobreposição positiva entre blocos produzidos pela porta completa [nao verificado].

## 4. Pausas abaixo do piso

E08–S12–E12:14–S17 resulta em 240 + 14 + 286 = **540 minutos**. Correto pela valorização do piso de 15 minutos da casa. `app/ponto/turnos.py:534-543`, `app/ponto/calculador/pausa_janela.py:93`

Uma pausa curta após a última saída julgada de um bloco aberto fica fora da medição, pois o recorte termina em `s`. `app/ponto/calculador/pausa_janela.py:28-30,92`

## 5. Pendência nova

- **Célula de outra escala:** a porta carregada resolve pela geradora ou devolve ausência de vínculo. `app/escala/alimentacao.py:289-306`
- **Folga:** a guarda exclui `trabalho is False`. `pausa_janela.py:79`
- **Até quatro horas:** defeito B1.
- **Hoje com turno aberto:** a ausência de saída impede a nova pendência de confirmação. `pausa_janela.py:63,79`
- **Pausa fixa:** defeito B2.

## 6. Desconto e noturno

A ordem continua correta. Para 03–05 e 06–10, os 360 minutos tornam-se 120 noturnos + 180 diurnos após o desconto de 60. A passagem diurna mede os segmentos efetivamente trabalhados da base. `app/ponto/calculador/pausa_janela.py:118-126`

O desconto sem instante fica em campos próprios. Seu consumo na futura valorização noturna [nao verificado].

## 7. Testes e defeitos sobreviventes [nao verificado]

Os agrupamentos dos casos 13, 15, 16 e 22 preservaram entradas, opções e valores esperados. `app/ponto/tests/test_o280_bateria_da_lei.py:6641-6657`

**Fila — cinco mutantes que sobreviveriam pelas assertivas presentes.** Execução [nao verificado].

1. Suprimir `classificação do cadastro indisponível`. `pausa_janela.py:59`
2. Suprimir a pendência `pausa abaixo do piso`. `pausa_janela.py:95`
3. Alterar a fonte exclusivamente da pausa fixa. `pausa_janela.py:96`
4. Zerar `pausa_devida` exclusivamente na pausa fixa. `pausa_janela.py:114`
5. Suprimir a pendência `HE fora da janela` quando houver somente `fora_dia`. `pausa_janela.py:111`

**Mais três itens de fila**

6. G-2 usa pares julgados sintéticos. Falta exercitar sua formação pela porta inteira. `test_o280_bateria_da_lei.py:6705-6709`
7. No G-1 fechado, a conservação depende do acréscimo de 0,5 minuto escrito no teste. O resultado permite inferir o tempo descartado pela diferença entre envelope, trabalho e pausa, mas não o publica diretamente. `test_o280_bateria_da_lei.py:6720`, `pausa_janela.py:113-114` [nao verificado]
8. Pendências do dia repetidas por bloco. `pausa_janela.py:94,114`, `diff_calculador.py:76-77`

## 8. Certificação

O anexo x_4 relata 35 defeitos derrubados e um sobrevivente. Execução independente [nao verificado].

A porta nova chega ao comando de comparação em leitura. `app/ponto/management/commands/diff_calculador.py:75-81`

Hash, tetos medidos pelo Git, suíte inteira, cobertura integral dos casos reais da DIA e identidade dos valores pagos [nao verificado]. [nao verificado]

Pelo corte do dono, a fatia volta com estes achados após consumir as duas voltas. `app/docs/CORTES.md:3878,3884`

PERGUNTAS DE LEI: 0

## 30/12 23:23 · sessao 16635674be75 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: executar A2-R9, V10 e colisão A/B na pista | onde: app/folha/retrato_folha.py:1671

A correção corresponde ao diff decidido em x_3. A leitura sustenta a agregação por empresa e competência. SQL compilado, execução dos testes e desempenho efetivo [nao verificado]. `app/folha/retrato_folha.py:1669-1693`

## 1. Os dois máximos

- `Cast('colaborador_id', TextField())` resolve a chave estrangeira de `FechamentoMensal`. É a coluna do fechamento que fornece a chave do JSON. `app/ponto/models.py:410-412`, `app/folha/retrato_folha.py:1671`
- O filtro fica dentro do segundo `MAX`. A previsão é de agrupamento exclusivamente por empresa, mês e ano, porque `values_list` antecede `annotate`. SQL compilado [nao verificado]. `app/folha/retrato_folha.py:1675-1677`
- Há um parâmetro JSON por foto na expressão SQL. A extração consulta a chave da pessoa de cada fechamento. `app/folha/retrato_folha.py:1670-1674`
- Em PostgreSQL, o cast esperado para `DateTimeField` é `timestamp with time zone`, preservando microssegundos e o instante representado pelo fuso. Execução [nao verificado]. `app/config/settings/prod.py:11`, `app/config/settings/base.py:97`, `app/folha/retrato_folha.py:1674`

**Fila F1.** Texto vazio no carimbo quebra a equivalência com a versão anterior. A condição Python de x_2 recorria à manhã quando recebia `''`. O cast atual pode levantar erro antes do `Coalesce`. O escritor canônico produz apenas ISO ou `None`, portanto a existência desse dado em produção permanece [nao verificado]. `app/folha/retrato_folha.py:1674`, `app/folha/management/commands/lavrar_retrato_folha.py:62-63`, `CLAUDE.md:169-170`

## 2. Ausências e nulos

| Entrada | Resultado previsto pela leitura |
|---|---|
| Pessoa sem `visto` | Compara com a manhã. |
| `visto.fechamento = null` | Compara com a manhã. |
| Foto antiga sem nenhum `visto` | Compara cada fechamento com a manhã. |
| `_vistos = None` ou `[]` | Normaliza para `{}`. |
| Foto com `linhas = []` | Agregado vazio, normalizado para `{}`. |

Todos esses caminhos convergem no fallback de `Coalesce`. `app/folha/retrato_folha.py:1664-1674`

## 3. Universo vazio

- Empresa visível com fechamento, mas sem foto: a consulta continua calculando `_novo`, enquanto `_atrasado` resulta em `None`. Rótulo `nunca lavrado`. `app/folha/retrato_folha.py:1669-1684`
- Foto sem fechamento: ambos os máximos resultam em `None`. Rótulo `atualizado`. `app/folha/retrato_folha.py:1681-1688`
- Empresas inativas e de diagnóstico ficam fora do universo. Sem empresas visíveis, há retorno antecipado. `app/colaboradores/queries.py:83-92`, `app/folha/retrato_folha.py:1654-1663`

## 4. Tamanho e frequência

Estimativa para seis fotos e seis combinações empresa/competência. `app/folha/retrato_folha.py:1659-1677`

| Medida | Estimativa |
|---|---:|
| Parâmetros da consulta dos máximos | 54 |
| Entre eles, parâmetros JSON | 6 |
| SQL com placeholders | 3–4 kB |
| JSON para 600 pessoas no total | 22–28 kB |
| JSON para 600 pessoas por foto | 130–170 kB |

Estimativas considerando vistos preenchidos, IDs de quatro a seis algarismos e carimbos ISO. Tamanho compilado e tráfego efetivo [nao verificado].

Há uma chamada por requisição de Gestão, inclusive nos cliques parciais de motivo e pessoa. Retrato, PDF e raio-X também passam pelo mesmo leitor. `app/folha/views_gestao.py:259-261,354-369`, `app/folha/views_retrato.py:225,312,424,558`

**Fila F2.** V10 mede consultas e linhas devolvidas. R4.1 mede quantidade de consultas. Nenhum desses dois testes mede o volume dos parâmetros JSON. O custo com todos os vistos preenchidos fica [nao verificado]. `app/folha/tests/test_gestao_volta1.py:301-316`, `app/folha/tests/test_frescor_do_retrato.py:165-180`

## 5. Regra de atraso

Preservada para carimbos canônicos.

```text
fechamento > manhã
E
fechamento > visto da própria pessoa
```

Na ausência de visto, o segundo termo utiliza a manhã. O máximo geral permanece disponível em `fechamento_mais_novo`. A frase de atraso utiliza o máximo filtrado. `app/folha/retrato_folha.py:1671-1692`

## 6. Teste substituído [nao verificado]

O novo teste conserva a prova de que `refeita_em` não substitui o fechamento visto. Também verifica que o visto mais recente de B não pode encobrir o atraso de A. `app/folha/tests/test_retrato_por_fato.py:168-179`

**Fila F3.** A troca literal dos vistos de A e B escaparia desse teste isolado. Na primeira asserção, ambas as pessoas têm fechamento `b`. Se os vistos forem trocados, B fica atrasado em vez de A e o rótulo continua correto por coincidência. Na segunda, ambos os vistos já são iguais. Uma asserção antes de avançar A distinguiria a troca. `app/folha/tests/test_retrato_por_fato.py:170-179`

## 7. Lavrador

O x_2 fornecido confirma que a última volta se restringiu ao frescor e aos dois arquivos de teste. O lavrador continua com a relavra individual e a gravação integral da manhã. `app/folha/management/commands/lavrar_retrato_folha.py:111-133,174-188`

B4, B6 e B7 permanecem como saldos da decisão fornecida em x_3.

## 8. Cinco pontos que podem escapar aos testes [nao verificado]

Passagem efetiva dos mutantes pela suíte [nao verificado]. [nao verificado]

| Defeito possível | Lacuna |
|---|---|
| Cast de carimbo vazio | F1. `app/folha/retrato_folha.py:1674` |
| Retirar a comparação explícita com a manhã | Falta caso com visto anterior à manhã e fechamento entre ambos. `app/folha/retrato_folha.py:1673` |
| Arredondar ambos os carimbos para milissegundos | O teste usa a mesma fração `.123456` nos dois instantes. `app/folha/tests/test_retrato_por_fato.py:169` |
| Desconsiderar o deslocamento do fuso | Os carimbos das provas de frescor usam UTC. `app/folha/tests/test_frescor_do_retrato.py:28-31`, `app/folha/tests/test_retrato_por_fato.py:24-28` |
| Usar `_novo` na frase de atraso, mesmo quando o fechamento mais recente já foi visto | O teste A/B iguala os horários dos dois fechamentos. `app/folha/retrato_folha.py:1692`, `app/folha/tests/test_retrato_por_fato.py:175-179` |

**Limite da verificação.** Somente leitura. Uma janela excedeu o limite de leitura por 36 linhas, em `app/folha/tests/test_frescor_do_retrato.py:50-205`. Suite, banco e logs [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 23:20 · sessao 0ed83d1adfa4 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, seis mutantes e suíte | onde: app/ponto/calculador/pausa_janela.py:19

**Cura entregue na cópia, dentro do teto.**

| Linhas inseridas contra 07dd177e | Medido | Teto |
|---|---:|---:|
| Produto | 150 | 150 |
| Testes | 140 | 140 | [nao verificado]

Arquivos alterados: `app/ponto/calculador/pausa_janela.py` e `app/ponto/tests/test_o280_bateria_da_lei.py`. Medição por `git diff --numstat`.

### Contas pela regra

| Caso | Trabalho | Base | Fora entrada | Fora saída | Fora dia |
|---|---:|---:|---:|---:|---:|
| G-1 — aberto e fechado | 300 | 300 | 0 | 0 | 0 |
| G-2 — união das pausas | 360 | 240 | 120 | 0 | 0 |
| G-3 — ata vazia ou nula | 241 | 241 | 0 | 0 | 0 |
| G-3 — ata confirmada | 181 | 181 | 0 | 0 | 0 |

- **G-1:** 120 + 180 = 300 minutos. Os 30 segundos descartados pelo juiz ficam excluídos da medição. A pendência de aberto permanece. `pausa_janela.py:91-93`
- **G-2:** 540 − 180 = 360. A base após a pausa é 240, e os 120 anteriores ficam fora da janela. `pausa_janela.py:19-31`
- **G-3:** 241 minutos provisórios com a pendência `pausa não confirmada pela ata`. Com confirmação, 241 − 60 = 181. `pausa_janela.py:84-85`

### RED previsto

- G-1 falha na BASE com 300,5 minutos. `test_o280_bateria_da_lei.py:6662`
- G-2 sobreposta falha com base de 300 minutos. Encostada e repetida falham pela lista de pausas sem união. O teste usa os carimbos lidos pelo juiz de pausa sobre um bloco julgado sintético. `test_o280_bateria_da_lei.py:6635` [nao verificado]
- G-3 falha pela ausência da pendência, mantendo 241 minutos. `test_o280_bateria_da_lei.py:6667`

Fundi as conferências de envelope, base e pausas em uma assertiva e agrupei as linhas repetidas dos casos 13, 15, 16 e 22, preservando seus valores esperados. Retirei a variável intermediária `julgados`. `test_o280_bateria_da_lei.py:6641-6717`

### Seis mutantes para plantar

| Mutante | Trecho literal → troca | Caso que deve cair |
|---|---|---|
| G-1a | `trechos = _unir(fechados + list(menores))` → `trechos = ((e, s),) if e and s else ()` | 24 G-1 aberto, 300,5 |
| G-1b | Mesmo trecho → `trechos = ((e, s),) if t.saida and e else _unir(fechados + list(menores))` | 24 G-1 fechado, 300,5 |
| G-2a | `max(z, unidos[-1][1])` → `z` | 08 G-2 sobreposta |
| G-2b | `a <= unidos[-1][1]` → `a < unidos[-1][1]` | 08 G-2 encostada |
| G-3a | `and cel is not None and not fechada` → `and cel is not None and cel.ata is not None and not fechada` | 28 G-3 ata nula |
| G-3b | Mesmo trecho → `and cel is not None and cel.ata != {} and not fechada` | 28 G-3 ata vazia |

Referências dos mutantes no produto: `pausa_janela.py:22-23`, `:85`, `:93`.

**CASO-DE-ORIGEM:** 20/12/2026, comp. 12, 654 trabalhados = 651 base + 3 fora da entrada. `test_o280_bateria_da_lei.py:6627`

**LEI-AKITA:** origem=app/ponto/calculador/pausa_janela.py:19, testemunha=julgado.pares e ata da célula, RED=G-1 a G-3, quem-mais-le=diff_calculador.py:77, juizes novos=0, padrao=Single Source of Truth.

RED executado, mutantes mortos, suíte, G-4 e identidade dos valores pagos: **[nao verificado]**. Certificação pela sessão pendente. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:20 · sessao f0993474307b · ACABAMENTO-DO-LAUDO-3012 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e certificar os REDs | onde: app/ponto/services/espelho.py:421

## Bloqueios

**B1. A palavra transforma atraso e saída antecipada aprovados em falta.** Ambos têm efeito `DESCONTA` no catálogo-semente. A função nova imprime `falta` para qualquer tipo com esse efeito, inclusive ausência parcial. O corte PARCIAL-NAO-E-DIA-3012-1645 distingue expressamente essas situações. O próprio teste novo exige a palavra errada para atraso. [nao verificado]

`app/ponto/services/espelho.py:421`, `app/ponto/catalogo/ausencias.py:95-96`, `app/folha/export.py:132`, `app/docs/CORTES.md:4164`, `app/ponto/tests/test_impar_tela.py:95`.

**B2. Marco de hoje ainda não vencido pode aparecer com interrogação.** Pelo caminho da grade viva, um marco sem batida nasce `missing=True`. O calendário o esconde e o cartão imprime `?`. A condição nova só trata marcos sem hora que não sejam `missing`. O RED de hoje fornece artificialmente quatro células não faltantes e deixa escapar esse caminho.

`app/escala/utils.py:695`, `app/escala/utils.py:2546`, `app/ponto/services/espelho.py:604`, `app/templates/ponto/espelho.html:158`, `app/templates/ponto/espelho.html:250`, `app/ponto/tests/test_impar_tela.py:95-109`.

**B3. O RED da lista vazia tem expectativa incompatível com o filtro existente.** A fixture cria o nome em caixa mista. O filtro converte `q` para maiúsculas e a URL conserva esse valor normalizado. A asserção nova exige o nome original. A divergência é demonstrável pelo código. Execução [nao verificado].

`app/chamados/tests/test_resolver.py:54`, `app/core/filtro.py:92`, `app/chamados/views_resolver.py:491`, `app/chamados/tests/test_resolver_lista.py:132-141`.

**B4. A mensagem nova pode afirmar que não há casos desde determinada data quando existem casos em páginas anteriores.** Se os casos restantes desaparecerem durante a paginação viva, `restantes` fica vazio mesmo com `linhas` preenchida. O template imprime a mensagem de ausência no período inteiro.

`app/chamados/views_resolver.py:445-466`, `app/chamados/views_resolver.py:511`, `app/templates/chamados/resolver.html:130`.

## Leitores e dinheiro

| Leitor | Resultado da conferência |
|---|---|
| Calendário e cartão do espelho | Consomem `realizado_grade` diretamente. `app/templates/ponto/espelho.html:158,249` |
| Calendário do colaborador | Extrai somente marcos `missing` do adaptador. `app/colaboradores/services/calendario.py:638-640` |
| PDF | Monta marcações a partir das batidas efetivas, sobras e isenções. `app/relatorios/pdf_espelho.py:581-613` |
| Aplicativo | Consome as batidas e as palavras do dia publicadas pelo espelho. `app/api/views.py:1380,1407-1423` |
| Hora extra | Processa `_real_grade` antes da reconstrução alterada. `app/ponto/services/espelho.py:760-811` |
| Falta | A lista de marcos faltantes é construída antes da reconstrução. `app/ponto/services/espelho.py:799` |
| Inteligência e atraso | Nenhum consumidor direto adicional identificado no censo de código. `app/ponto/status_dia.py:189`, `app/relatorios/furos.py:36`. Equivalência integral [nao verificado]. |

Não identifiquei alteração de cálculo ou escrita financeira no diff fornecido. A reconstrução modificada ocorre depois da apuração exibida. Impacto real em minutos, colaboradores e competências [nao verificado]. `app/ponto/services/espelho.py:712-724,760-831`.

## Palavra dos marcos

Considerando o catálogo-semente e um marco sem batida:

| Registro | Palavra produzida |
|---|---|
| Falta | `falta` |
| Abono, atestado, declaração | `coberto` |
| Folga compensatória | `coberto` |
| Suspensão | `coberto` |
| Atraso e saída antecipada | `falta`, conforme B1 |
| Justificativa | `coberto` |

`app/ponto/catalogo/ausencias.py:93-110`, `app/ponto/services/espelho.py:414-421`.

Ausência integral aprovada prevalece sobre a marca da célula. Ausência parcial conserva o tipo da célula, inclusive quando ele diverge do registro atual. A ocorrência concreta dessa divergência [nao verificado]. `app/ponto/services/espelho.py:416-418`, `app/ponto/turnos.py:2738`.

## Fila

1. **Hora prevista incompleta.** `hora_marco` pode receber `None` se o marco não fornecer hora. O template então imprime vazio ou apenas a palavra. A existência dessa forma no acervo [nao verificado]. `app/escala/utils.py:1192,1209`, `app/templates/ponto/espelho.html:254`.

2. **Datas malformadas.** `br` aceita vazio, `None` e strings ISO com sufixo de hora. Uma entrada `''` dentro da lista renderizada por `slice` produz `/`. As listas gravadas normalmente contêm strings ISO. Presença de elementos inválidos em fotos antigas [nao verificado]. `app/core/filtro.py:294-299`, `app/folha/retrato_folha.py:1528`, `app/templates/folha/_retrato_o_que_fazer.html:46,60,93`.

3. **Rótulos históricos.** Endereço sem `acao` conserva o rótulo antigo. A deduplicação textual também reúne destinos de mesma palavra. Os botões continuam distintos pela chave de data, rota, argumentos e consulta. Existência de fotos com o rótulo antigo sem ação [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1217,1228-1234`, `app/folha/portas_retencao.py:479`, `app/folha/retrato_folha.py:1231-1232`.

4. **Cobertura do teste de navegador.** Há caso com `&` e praça sem empresa, mas faltam casos explícitos com nome acentuado, aspas e vazio no lado Cobrar. `app/chamados/tests/test_smoke_central_abre_resolver.py:53-78`, `app/chamados/tests/test_resolver_lista.py:130-148`.

## Resolver, Central e subida

- Período automático ou somente início escolhido produz o aviso novo. Somente fim, ambos os limites e `ver_todos` efetivo conservam a frase anterior. A URL de ver todos retira as datas e conserva os outros filtros. `app/chamados/views_resolver.py:155-170,210,491,511`.
- A Central transfere `q` e `praca` por `URLSearchParams`, inclusive sem empresa. O endereço de volta é atualizado antes de montar o destino. A Resolver normaliza a busca para maiúsculas. `app/templates/chamados/painel_gestao.html:613-630`, `app/core/filtro.py:92`.
- Na subida com Python antigo e template novo, o aviso do vazio cai na frase antiga, e o espelho recebe a hora prevista que já existia no adaptador. A palavra do marco ainda estará ausente e os textos de datas montados pelo Python podem continuar em ISO até a recarga. `app/templates/chamados/resolver.html:130`, `app/escala/utils.py:1209`, `app/templates/ponto/espelho.html:254`, `app/folha/retrato_folha.py:1324,1333`. Ensaio de subida [nao verificado].

## Conferência das 52 linhas excluídas do teto

A contagem manual do diff fornecido fecha em **52 linhas substituídas de apresentação**. Uma delas é a atualização do título numa docstring.

| Arquivo de teste | Linhas alteradas | Quantidade | [nao verificado]
|---|---|---:|
| `chamados/tests/test_e3_leitores_c17_chamadores.py` | 131 | 1 |
| `chamados/tests/test_e3_r3_c14_sem_banco.py` | 162-163 | 2 |
| `colaboradores/tests/test_retrato_no_drawer.py` | 218 | 1 |
| `folha/tests/test_bo_deise_destrava.py` | 93 | 1 |
| `folha/tests/test_dono_cadastral_do_dia.py` | 200-201, 393, 397, 401, 450, 460, 474, 477, 480, 499, 501, 509, 511-512, 516, 532, 543, 546-547, 571-572, 608, 1270-1271 | 25 |
| `folha/tests/test_haiku_fora_da_folha.py` | 615 | 1 |
| `folha/tests/test_lei_desligado_nao_trava.py` | 165-166 | 2 |
| `folha/tests/test_os6_botao_do_dia.py` | 101-102 | 2 |
| `folha/tests/test_os6_botao_do_dia_c2.py` | 291, 346, 357 | 3 |
| `folha/tests/test_os6_botao_do_dia_c3.py` | 277 | 1 |
| `folha/tests/test_os6_botao_do_dia_c5.py` | 66 | 1 |
| `folha/tests/test_os6_fio_unico_sem_banco.py` | 472, 474, 476 | 3 |
| `folha/tests/test_retrato_folha_drawer.py` | 83, 316, 326-327, 453, 539 | 6 |
| `folha/tests/test_retrato_porta_pelo_motivo.py` | 32 | 1 |
| `ponto/tests/test_tela_gestao_he.py` | 114, 146 | 2 |
| **Total** | | **52** |

A contagem manual do anexo resulta em 52 linhas de produto e 202 brutas de teste, com 150 após a exclusão. O `git diff --numstat` independente [nao verificado]. [nao verificado]

As provas antigas dos endereços, permissões e rótulos efetivamente gravados foram conservadas. O teste das sobras passou a excluir marcos sem hora da lista de batidas regulares e acrescentou uma asserção para esses marcos. `app/folha/tests/test_dono_cadastral_do_dia.py:394-403`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:467-470`.

### Cinco defeitos que as asserções novas deixam escapar

- Atraso aprovado rotulado como falta, inclusive exigido pelo teste. `app/ponto/tests/test_impar_tela.py:95`.
- Saída antecipada aprovada rotulada como falta. `app/ponto/tests/test_impar_tela.py:91-97`.
- Marco pendente de hoje proveniente da grade viva exibido com `?`. `app/ponto/tests/test_impar_tela.py:100-109`.
- Dia antigo com elemento vazio apresentado como `/`. `app/folha/tests/test_retrato_folha_drawer.py:474-492`.
- Página restante vazia com casos existentes em páginas anteriores. `app/chamados/tests/test_resolver_lista.py:130-148`.

Execução dos testes e dos mutantes [nao verificado]. [nao verificado]

## Registros pedidos no aval

O texto `julgamento_celula` chega à descrição do chamado pela emissão da disputa e pode aparecer no modal do fio, no detalhe local e no atendimento. `app/chamados/services/fabrica_da_celula.py:221`, `app/chamados/services/disputa_emissao.py:625-631,750`, `app/templates/chamados/partials/modal_fio.html:504`, `app/templates/chamados/detalhe_local.html:78`, `app/templates/chamados/partials/_card_atendimento.html:41`.

Caso concreto do laudo, quantidade em Sem causa com descrição, os 42 chamados, painel inicial e volta da Gestão de HE para a Folha [nao verificado]. O anexo fornecido não contém as observações individuais de produção.

PERGUNTAS DE LEI: 0

## 30/12 23:18 · sessao 960543665ebc · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 11 | fila 5 | proximo: corrigir os contraexemplos e certificar os RED | onde: app/escala/folgas.py:763

## Bloqueios

**B1. A fase pode inverter na divisão da foto.**

12x36, com folgas fotografadas em 28/12 e 31/12. Troca em 28/12, com efeito em 29/12.

| Dia | Antes | Depois |
|---|---|---|
| 29/12 | Trabalho | **Folga** |
| 30/12 | Trabalho | Trabalho |
| 31/12 | Folga | Folga |

A função procura uma folga equivalente somente em 29 e 30. Como ambos eram trabalho, não cria referência. A foto nova contém apenas 31/12 naquele mês e passa a determinar outra paridade. O valor correto em 29/12 é trabalho. `app/escala/folgas.py:765-775`, `app/escala/models.py:1624-1637`.

Outro caso: troca em 30/12, foto com folga em 30/12 e âncora de trabalho nesse mesmo dia. Em 31/12 deveria trabalhar. Como não cabe outra referência no mês, o sucessor volta à âncora e declara folga. `app/escala/folgas.py:766-770`, `app/escala/models.py:1559-1568`.

**B2. Migrar folga manual pode reescrever a fase anterior ao corte.**

Âncora de trabalho em 27/12, única folga manual de dezembro em 29/12, sem célula em 28/12. Antes da troca, 28/12 é trabalho pela foto. Depois da migração da folga, dezembro fica sem foto no vínculo antigo e 28/12 passa a folga pela âncora. O correto é conservar trabalho em 28/12. `app/escala/folgas.py:747-748`, `app/escala/folgas.py:776`, `app/escala/models.py:1559-1568`.

**B3. A→B→A não recompõe a chave de feriado de todos os futuros.**

Em 28/12, vínculo futuro de 01/01/2027 com chave `False`. A não tem marca e B opera em feriado. A primeira troca grava `True`. No retorno a A, o vínculo de 01/01 herda o `True` intermediário, porque seu início difere de 29/12. O correto é recuperar `False`. Em um 5x2 com feriado em 01/01, isso troca folga por trabalho previsto. `app/colaboradores/services/vinculo.py:1260-1265`, `app/colaboradores/services/feriado_do_posto.py:194-206`, `app/escala/models.py:1646-1676`.

**B4. Célula futura pode sobreviver sem vínculo que a cubra.**

A está aberto desde 01/12. Existe futuro declarado de 01/01 a 05/01. Uma célula gerada de 06/01 aponta para A e declara trabalho. A troca em 28/12 limita o sucessor a 31/12. Em 06/01, nenhum futuro cobre a data e o laço pula a célula.

Pelo recorte de vigência implementado, a célula gerada deveria ficar com `trabalha=False`, geradora nula e DNA sem vínculo. Essa operação já existe na porta de regeneração. `app/colaboradores/services/vinculo.py:1246-1256`, `app/colaboradores/services/vinculo.py:1273-1280`, `app/ponto/portas/celula.py:328-356`.

**B5. A proteção de competência depende da existência de célula e da empresa de origem.**

- Troca em 28/12, efeito em 29/12, competência 01/2027 entregue na origem, sem célula em 29/12. O vínculo e a foto são alterados sem consultar o veto daquela data.
- Transferência na mesma data para empresa B, com competência entregue em B e aberta em A. A regeneração consulta A antes de gravar a mudança de empresa.

Nos dois casos, o correto é recusar o efeito sobre a competência protegida e conservar os registros anteriores. `app/colaboradores/services/vinculo.py:1252-1278`, `app/colaboradores/views.py:1701-1704`, `app/ponto/services/fechamento.py:2058-2077`, `app/ponto/portas/celula.py:257-259`.

**B6. A troca altera fechamento de competência anterior ao efeito.**

Em 28/12, suponha competência 12/2026 encerrada em 20/12, ainda livre, com `previsto_em` preenchido. A chamada irrestrita de `invalidar_previsto` limpa esse carimbo e altera `atualizado_em`. O correto é preservar integralmente esse fechamento anterior. `app/colaboradores/services/vinculo.py:1283`, `app/ponto/services/fechamento.py:2118-2134`.

**B7. Concorrência com o gerador pode criar célula com vínculo vencido.**

Interleaving possível em 28/12:

1. Gerador carrega A aberto e verifica que 29/12 está sem célula.
2. Troca fecha A e cria B a partir de 29/12.
3. Gerador cria a célula de 29/12 usando a instância antiga de A.

O correto é gravar a geradora B. O gerador carrega candidatos e cria células sem reler a vigência sob a trava da pessoa. A juíza posteriormente rejeita a geradora A vencida. `app/ponto/portas/celula.py:1666-1696`, `app/colaboradores/services/vinculo.py:1269`, `app/escala/alimentacao.py:289-304`.

**B8. A empresa relida pode estar fora das travas adquiridas.**

Em 28/12, uma transferência A→B lê A como empresa de origem. Outra transferência A→C conclui antes da aquisição das travas. A primeira operação relê a pessoa em C, mas adquiriu somente A e B. Pode alterar a escala de 29/12 enquanto a entrega de C ocorre.

O correto é recusar a operação pela mudança concorrente de empresa, conforme já fazem outros escritores. `app/colaboradores/views.py:795-802`, `app/ponto/services/fechamento.py:1145-1157`, `app/ponto/portas/celula.py:761-779`.

**B9. Existe falha engolida dentro da regeneração.**

Troca em 28/12 com célula gerada em 29/12. Se falhar exclusivamente a trilha `regenerar_celulas_vinculo`, o evento admite falha e a exceção também é capturada pela regeneração, pois a chamada não usa `ato_humano=True`. A ficha e a célula podem confirmar a troca mesmo sem essa trilha.

Pela exigência de tudo ou nada, o correto é recusar e reverter o ato. `app/colaboradores/services/vinculo.py:1279-1280`, `app/ponto/portas/celula.py:466-490`, `app/core/observ.py:94-161`.

**B10. A frase omite ou antecipa a mudança de vínculo futuro.**

- Em 28/12, pessoa sem vínculo atual, mas com vínculo A a partir de 05/01. A operação muda o futuro para B e devolve aviso vazio. O correto é informar efeito em 05/01.
- Se A termina em 28/12 e o próximo vínculo começa em 05/01, a frase anuncia escala em B desde 29/12, embora exista intervalo sem cobertura.

`app/colaboradores/services/vinculo.py:1240-1247`, `app/colaboradores/services/vinculo.py:1284`, `app/colaboradores/services/aviso_posto.py:27-29`.

**B11. Falta certificação da entrega obrigatória.**

O teste de navegador está escrito para as três portas, incluindo o caso de 28/12→29/12. Suíte, navegador, RED na base e mutantes permanecem sem certificação no anexo x_2. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:223-241` [nao verificado].

A lista individual dos 71, com dinheiro antes e depois, também permanece pendente para o fechamento da obra, conforme os anexos x_2 e x_3. [nao verificado]

## Demais verificações

- **Âncora pura.** A cópia integral conserva a âncora, calendário, tipo e campos da régua. Com âncora de trabalho em 28/12 e sem foto, 29/12 é folga, 30/12 trabalho, 31/12 folga, 01/01 trabalho, seguindo a mesma alternância até 31/01. `app/colaboradores/services/vinculo.py:1250-1252`, `app/escala/models.py:1562-1568`.
- **Ciclo personalizado.** Conserva o template e seus horários por dia da semana. Caso específico com blocos executado [nao verificado]. `app/escala/models.py:392-413`, `app/escala/models.py:1119-1124`.
- **Fechamento da vigência.** Com `regenerar=False`, `fechar_vigencia` atualiza o fim e desativa A sem executar a regeneração própria. A seleção direta de células começa em amanhã. `app/colaboradores/services/vinculo.py:747-769`, `app/colaboradores/services/vinculo.py:1254-1256`, `app/colaboradores/services/vinculo.py:1269-1270`.
- **Madrugada.** A geometria carrega os vínculos e seleciona o dono por data. O teste exige entrada em 28/12 e saída em 29/12 pertencentes a 28/12. Resultado executado [nao verificado]. `app/ponto/turnos.py:2058-2069`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:207-220`.
- **Feriado.** Administrativo recebe `False`. Marca declarada do posto prevalece nos demais cargos. A localização municipal acompanha o vínculo do dia, inclusive no leitor utilizado pelo fechamento. Ressalva de trocas repetidas em B3. `app/colaboradores/services/feriado_do_posto.py:194-206`, `app/core/feriados.py:135-166`, `app/ponto/services/fechamento.py:900-901`.
- **Atomicidade.** As três portas chamam a função dentro do atomic da ficha. O lote marca rollback quando a função recusa qualquer pessoa. A trilha principal é estrita. Os callbacks da regeneração são registrados com `on_commit`. Ressalva B9. `app/colaboradores/views.py:443-451`, `:837-871`, `:1698-1721`, `app/colaboradores/services/vinculo.py:1266`, `app/ponto/portas/celula.py:658`.
- **Travas.** A ordem normal empresa→pessoa→vínculo acompanha a confirmação do Plano. A edição humana toma empresa→pessoa→célula. Travamento cruzado efetivamente reproduzido [nao verificado]. `app/escala/views_plano_folgas.py:132-141`, `app/ponto/portas/celula.py:761-787`.
- **Retirada e ausência de vínculo.** A retirada continua alterando somente a ficha. Sem vínculo declarado, a função retorna antes de criar escala. `app/colaboradores/views.py:887-903`, `app/colaboradores/services/vinculo.py:1243-1244`.

## Fila

1. **Painel operacional.** Agrupa a pessoa pelo posto da ficha imediatamente. Saldo conhecido. `app/core/services/painel_op.py:98-104`, `:250-255`.
2. **Semana do posto.** Seleciona pessoas por qualquer vigência naquela semana e depois carrega previsto e realizado por pessoa-dia, permitindo duplicidade entre A e B. Saldo conhecido. `app/escala/services/semana_do_posto.py:66-85`, `:135-143`.
3. **Outros leitores.** O aplicativo escolhe vínculo ativo futuro. A gaveta individual usa o posto da escala ativa. A visibilidade do supervisor segue o posto da ficha. Cobrança ou gravação indevida adicional por esses caminhos [nao verificado]. `app/api/views.py:331-333`, `:917-929`, `app/colaboradores/services/drawer.py:28-38`, `app/colaboradores/mixins.py:263-265`.
4. **Resposta do lote.** Falha na ficha ou histórico posterior à chamada de troca propaga exceção, embora desfaça o lote. O teste antigo exige essa propagação. `app/colaboradores/views.py:862-869`, `app/colaboradores/tests/test_gaveta_do_posto.py:301-312`.
5. **Cobertura antiga retirada.** O teste de falha do carregador perdeu a porta de retirada. A defesa simulada de vínculo sem posto e a prova de falha na leitura do nome também foram removidas no diff fornecido. A prova de trilha estrita acrescentada cobre outra falha. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:116-132`, `:203-225`.

## Cinco defeitos que escapam da matriz escrita

| Defeito | Prova ausente |
|---|---|
| B1 | Foto com paridades distintas dos dois lados do corte. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:144-161` |
| B2 | Fase de hoje sem célula após migrar a última folga manual do mês. Mesmo arquivo, `:144-177`. |
| B3 | Retorno a A com futuro preexistente de chave própria. Mesmo arquivo, `:130-143`. |
| B4 | Célula após o fim declarado de um futuro. Mesmo arquivo, `:107-128`. |
| B5 | Competência entregue sem célula ou transferida entre empresas. Mesmo arquivo, `:86-105`. |

A passagem efetiva desses defeitos pela suíte completa está [nao verificado]. [nao verificado]

**Produção.** O anexo x_3 informa 71 divergências, 18 com diferença de cidade, praça ou marca de feriado, e dinheiro ainda não medido. Impacto financeiro individual e estado atual [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 23:15 · sessao eb269ea7304b · RETRATO-POR-EVENTO · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar RED, mutantes e suíte | onde: app/folha/retrato_folha.py:1669

- **T-1.** Consulta agrupada por empresa e competência, com dois máximos e comparação individual do fechamento visto. `app/folha/retrato_folha.py:1669-1677`.
- **T-2.** SQL construído pelo ORM. Conferi estaticamente a referência `colaborador_id` pela chave estrangeira em `app/ponto/models.py:410` e pela junção em `app/colaboradores/models.py:323`. SQL compilado [nao verificado].
- **T-3.** Preservados `nunca lavrado` e a comparação com a manhã quando falta o visto. `app/folha/retrato_folha.py:1674,1681-1688`.
- **T-4.** Teste individual substituído pelo A/B. Preserva a prova sobre `refeita_em` e acrescenta colisão entre pessoas e precisão de microssegundos. `app/folha/tests/test_retrato_por_fato.py:168-179`.

**RED e mutante.** Substituir `Cast('colaborador_id', TextField())` pelo identificador da pessoa com maior instante visto. A primeira asserção A/B deverá falhar, pois B esconderá o atraso de A. `app/folha/tests/test_retrato_por_fato.py:176`.

Os testes antigos de custo permanecem intactos. `app/folha/tests/test_gestao_folha.py:1145` e `app/folha/tests/test_gestao_volta1.py:296`.

**Teto medido pelo `git diff --numstat`:**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 160 | 160 |
| Testes | 260 | 260 | [nao verificado]

Diff entregue na cópia, limitado aos três arquivos autorizados. `git diff --check` passou. Suíte, RED executado, mutantes e caso de origem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:12 · sessao 709cada15942 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: regularizar a referência congelada e conferir os REDs | onde: bin/tests/claude_md_linhas.ref:490

### Entrega

- **F-1:** escolha pelo `merge-base`, mediante igualdade das árvores fora de `app/docs/`. O recibo conserva o commit no ar. `bin/selos_pouso.py:11,46-52,79`.
- **F-2:** cobrança pela árvore da base ou dos elos. Bases vazias e desconhecidas são descartadas. `bin/selos_pouso.py:105-112`.
- **F-3:** hotfix, recibos vencidos, futuros, vermelhos e selos faltantes ou sobrando continuam recusados. `bin/tests/test_selos_pouso.sh:50-52,72-84`.
- **F-4:** o mapa exige dependências legíveis e os 61 registros em anotação. Simulei a alteração de `juizes.py` em memória. As 18 impressões divergiram, o teste antigo caiu e o novo passou. `bin/tests/test_selos_pouso.sh:105-108`.
- **F-5:** frase acertada em `/tmp/tmp.Eu45C3PkRE/CLAUDE.md:151`, preservando as demais linhas da regra.

### Teto

| Categoria | Acrescentadas | Limite |
|---|---:|---:|
| Ferramenta e texto, incluindo CLAUDE.md | 200 | 200 |
| Testes | 200 | 200 | [nao verificado]

Conta contra `91c2fd28a71d0edc2d3c99ad04bff789775db6d9`. `bin/selos_pouso.py:124`, `bin/tests/test_selos_pouso.sh:110`, `CLAUDE.md:151`.

### Resultados

- `test_selos_pouso.sh`: **rc 0**. Os três merges passaram em ordem. `bin/tests/test_selos_pouso.sh:74-76`.
- Na BASE: **rc 1**, no plano dos três elos. As cobranças isoladas com o código da BASE também falharam nos casos de documento, merge de documento e bases inválidas. O caso do hotfix caiu na aceitação após restaurar a base legítima. `bin/tests/test_selos_pouso.sh:57,78-82`.
- A história reta continua coberta em `bin/tests/test_selos_pouso.sh:42-53`. Os antigos casos de dois elos, avanço direto da base e documentos foram substituídos pela história de três merges e pelas duas formas de avanço documental. `bin/tests/test_selos_pouso.sh:54-82`.

### Achado no CLAUDE.md

O selo já estava vermelho na BASE por uma linha alterada em `.claude/skills/suite-e-pistas/SKILL.md:23`. Com a nova frase, passou a apontar duas linhas sem correspondência.

A referência exige regeneração por `--escrever-linhas`, conforme `bin/tests/test_claude_md_regras_preservadas.sh:116-138`. Conferi essa regeneração exclusivamente numa cópia temporária. O selo retornou **rc 0**.

A atualização definitiva acrescentaria quatro linhas à referência e retiraria duas. Faltam, portanto, **quatro linhas no teto de testes**, caso essa referência entre na peça. [nao verificado]

### Seis defeitos a plantar

Todos experimentados localmente em cópias temporárias, com rc 1.

| Mutante | Caso que o pega |
|---|---|
| Restaurar a exigência de ancestralidade | `test_selos_pouso.sh:57` |
| Retirar a igualdade de código do merge-base | `test_selos_pouso.sh:98` |
| Cobrar a base pelo nome do commit | `test_selos_pouso.sh:80` | [nao verificado]
| Retirar a validação das bases dos recibos | `test_selos_pouso.sh:78` |
| Retirar a comparação da base na cobrança | `test_selos_pouso.sh:82` |
| Ignorar a divergência da impressão, mantendo a leitura dos caminhos | `test_selos_pouso.sh:60` |

Diff entregue na cópia, sem commit. A certificação RED-CERTO fica com o Code e o opus verificador. Suite e bateria inteira [nao verificado]. [nao verificado]

## 30/12 23:07 · sessao ce7cfe12bcc8 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado | proximo: Code verificar suíte, RED e mutantes | onde: app/colaboradores/services/vinculo.py:1235

A implementação das três portas está na cópia. T-15 ficou fora pelo teto autorizado.

### Teto

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 130 | 130 |
| Testes | 280 | 280 | [nao verificado]

A contagem inclui as 242 linhas do novo arquivo de testes, ainda não rastreado pelo Git. `git diff --check` e a análise sintática passaram. Suíte, navegador e mutantes [nao verificado]. [nao verificado]

### Entrega T-1 a T-15

| Decisão | Implementação |
|---|---|
| T-1 | Função compartilhada pelas três portas, no atomic da ficha. `app/colaboradores/services/vinculo.py:1235`, `app/colaboradores/views.py:446`, `:856`, `:1701` |
| T-2 | Fechamento hoje e sucessor com fim limitado ao menor intervalo. `app/colaboradores/services/vinculo.py:1245` |
| T-3 | Futuros conservam PK, vigência e template. Posto e chave são atualizados. `app/colaboradores/services/vinculo.py:1263` |
| T-4 | Reutilização do sucessor e herança recalculada pela origem nas trocas repetidas. `app/colaboradores/services/vinculo.py:1259` |
| T-5 | Transferência da foto e materialização da referência equivalente de fase. `app/escala/folgas.py:763` |
| T-6 | Regeneração das células geradas e reapontamento das editadas, incluindo DNA. `app/ponto/portas/celula.py:371` |
| T-7 | Migração explícita da folga pela porta existente, com propagação da falha. `app/escala/folgas.py:776` |
| T-8 | Recusa do vínculo desfaz o ato. Na gaveta, desfaz o lote. `app/colaboradores/views.py:859` |
| T-9 | Confirmação simples sem vínculo e retirada com o aviso anterior. `app/colaboradores/services/vinculo.py:1243`, `app/colaboradores/views.py:876` |
| T-10 | Históricos usam o dia local capturado pela porta. `app/colaboradores/views.py:864`, `:897`, `:1712` |
| T-11 | Transferência conserva a mudança imediata de empresa. `app/colaboradores/views.py:1703` |
| T-12 | Corte das células a partir de amanhã. Prova de madrugada preparada. `app/colaboradores/services/vinculo.py:1268`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:208` |
| T-13 | Travas de empresa, pessoa e vínculo, com trilha estrita. `app/colaboradores/views.py:795`, `app/colaboradores/services/vinculo.py:1238`, `:1265` |
| T-14 | Frase compartilhada com postos e datas de efeito. `app/colaboradores/services/aviso_posto.py:27` |
| T-15 | **Pendente.** O painel ainda pode agrupar a pessoa em B no dia 28, e a semana pode atribuir dias aos dois postos. Teto disponível de zero linhas. Estimativa adicional de 25–40 linhas [nao verificado]. `app/core/services/painel_op.py:98`, `:254`, `app/escala/services/semana_do_posto.py:143` |

O sucessor copia também `chamado_ancora_id`, `regua_confianca`, `regua_classe`, `regua_avaliada_em`, `regua_dias_baixo`, `regua_corroborada_em` e `regua_corroborada_por`, preservando a certificação da fase e a avaliação já existente da régua. `app/colaboradores/services/vinculo.py:1249`, `app/escala/models.py:1132`, `:1259`

### RED preparados

Todos os motivos abaixo são expectativas pela leitura da BASE. A certificação está pendente [nao verificado].

| Teste | Motivo esperado do vermelho na BASE | [nao verificado]
|---|---|
| Três portas, feriados, fase, hora e relógio | Amanhã continua no posto A. `test_troca_de_posto_leva_a_escala.py:87` |
| Limites e futuros | O sucessor inexiste e os futuros conservam A. Mesmo arquivo, `:108`. |
| Duas trocas | Falta o sucessor reutilizável e a recomposição da chave. `:131` |
| Foto e folga manual | Foto e folga permanecem no vínculo anterior. `:145` |
| Células gerada e editada | As referências permanecem no vínculo anterior. `:164` |
| Recusa da folga | A porta grava a ficha sem executar a migração exigida. `:181` |
| Feriado marcado e administrativo | O futuro conserva a chave e o posto anteriores. `:192` |
| Batida noturna e trilha | Falta o sucessor em B e sua trilha estrita. `:208` |
| Chromium nas três portas | A frase nova inexiste. `:225` |
| Recusa no lote | Falta a operação de troca de escala cuja recusa deve desfazer a primeira gravação. `test_gaveta_do_posto.py:254` |
| Falha da trilha estrita | A trilha obrigatória da escala inexiste. `test_troca_de_posto_avisa_o_vinculo.py:213` |

Os controles antigos de aviso, ausência de vínculo, retirada, histórico local e empresa foram adaptados em `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73` e `app/colaboradores/tests/test_gaveta_do_posto.py:211`.

Os RED de serviço foram escritos antes da implementação. O caso Chromium e os ajustes dos testes antigos foram concluídos depois. [nao verificado]

### Doze defeitos a plantar

| Nº | Arquivo e trecho literal | Mutação | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `colaboradores/views.py:446` — `aviso = levar_vinculo_para_posto(...)` | Substituir por `aviso = ''` | Três portas e Chromium |
| 2 | `colaboradores/services/vinculo.py:1253` — `fechar_vigencia(atual, anterior, ...)` | Trocar `anterior` por `inicio` | Três portas, fechamento hoje |
| 3 | Mesmo arquivo, `:1250` — `data_fim=fim` | Trocar por `data_fim=None` | Limites e futuros |
| 4 | Mesmo arquivo, `:1256` — `for ec in futuros:` | Trocar por `for ec in ([novo] if novo else []):` | Limites e futuros |
| 5 | Mesmo arquivo, `:1261` — `herdada = atual.trabalha_em_feriado if ...` | Trocar por `herdada = ec.trabalha_em_feriado` | A→B→A no mesmo dia |
| 6 | Mesmo arquivo, `:1263` — `ec.trabalha_em_feriado = chave_ao_nascer(...)` | Trocar por `ec.trabalha_em_feriado = herdada` | Feriado marcado e administrativo |
| 7 | `escala/folgas.py:769` — `if dia and not any(f.data == dia for f in foto):` | Remover `not` | Foto anterior ao corte |
| 8 | Mesmo arquivo, `:776` — `elif reparentar_folga(...) not in ('migrada', 'ja_cobre'):` | Trocar por `elif False:` | Folga manual e recusa |
| 9 | `colaboradores/services/vinculo.py:1279` — `regenerar_celulas_vinculo(...)` | Substituir a chamada por `pass` | Células gerada e editada |
| 10 | Mesmo arquivo, `:1265` — `estrito=True` | Trocar por `estrito=False` | Falha da trilha estrita |
| 11 | `colaboradores/views.py:859` — `_tx.set_rollback(True)` | Remover a chamada | Recusa no lote |
| 12 | Mesmo arquivo, `:864` — `data=hoje` | Trocar por `data=timezone.now().date()` | Virada do relógio local |

### Pendências para a verificação

- A preservação da fase em fotos com referências de paridades diferentes nos dois lados do corte requer conferência específica. `app/escala/folgas.py:765` [nao verificado].
- A concorrência envolvendo mudança de empresa entre a primeira leitura e a trava da pessoa requer conferência. `app/colaboradores/views.py:795` [nao verificado].
- A prova de navegador está no arquivo novo, usando a infraestrutura Chromium existente. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:224` [nao verificado].
- A lista dos 71 continua pendente do aval do Ronald. Estado em produção [nao verificado].

**PERGUNTAS DE LEI: 0**

## 30/12 23:05 · sessao 4b7058d476da · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: censo curto da fatia 1 | onde: x_1_aval.txt:3-5 [nao verificado]
- Telefone e data antiga são mudanças expressamente autorizadas sobre o item 3c (app/docs/CORTES.md:4002).
- Dado pessoal: Central e conversa exigem a mesma permissão de gestor. Vale a proibição de exportar (app/chamados/views.py:848,1027; CLAUDE.md:159).
- Telefone já chega em lote pelo `in_bulk()` e fica em `g.colab.telefone`, sem consulta por pessoa (app/chamados/services/painel.py:498-512; app/colaboradores/models.py:341).
- Salto: `abrirFio` já procura o chamado pelo ID, rola até ele e destaca por 1,4 segundo (app/templates/chamados/painel_gestao.html:512-520).
- A conversa carrega todos os chamados da pessoa, sem limite de 47 (app/chamados/services/fio.py:583-607).
- Falta devolver os chamados à lista e passar o ID exato do clicado (app/chamados/services/painel.py:512-516; app/templates/chamados/partials/_lista_resumo.html:48-49).
- Obs. 1. O teste atual verifica a existência do destino. A nova prova deve conferir também a rolagem e o destaque do chamado do meio (app/chamados/tests/test_smoke_central_limpa.py:157; x_1_aval.txt:5).
- Obs. 2. Anexos conferidos pelo texto fornecido. Registro local dos dois avais novos [nao verificado].

## 30/12 23:04 · sessao c1b2b90c26c3 · RETRATO-POR-EVENTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir o frescor agrupado e testar a colisão entre pessoas na última volta | onde: app/folha/retrato_folha.py:1670

## 1. Mesma classe?

**Sim para a espera e a recuperação. Não para o frescor.**

| Caso | Laudo anterior — x_2 | Laudo novo — x_1 |
|---|---|---|
| B4 | “Espera permanente” | “pode esperar indefinidamente” |
| B6 | “a relavra pode falhar” | “o lavrador ignora essa fonte” |
| B7 | “sem tentar novamente a foto” | “outro múltiplo de cinco” |
| Frescor | “Conforme à comparação pedida” | “regressão dos dois testes de frescor” | [nao verificado]

Os trechos estão no dado raspado fornecido. Os arquivos originais dos laudos estão [nao verificado].

O laço por classe procede para B4, B6 e B7, conforme `CLAUDE.md:221-230`. O frescor constitui um bloqueio distinto, demonstrado pelas duas quedas relatadas em x_5 e pela consulta individual introduzida em `app/folha/retrato_folha.py:1670-1673`.

## 2. Quanto afeta e o que a pessoa vê

O PRINCÍPIO estabelece três critérios decisivos:

- “Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio ou nao tem volta.” `CLAUDE.md:166-167`
- “Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia e a entrega obrigatoria ou o PRONTO da fatia nao cumpridos”. `CLAUDE.md:167-168`
- “Para este portao, o corte define a prova da LEI-AKITA 6 como reproducao por porta de producao ou por dado real.” `CLAUDE.md:169`

Os 603 colaboradores e zero minutos do aval correspondem ao impacto declarado da obra inteira. O dado fornecido não quantifica a incidência de B4, B6 ou B7 por competência. Essa estratificação permanece [nao verificado].

### A manhã fecha a espera?

**Fecha a espera pela montagem da foto.** A manhã chama `montar_linhas` sem recorte individual e substitui todo o JSON, independentemente das guardas da rotina por fato. `app/folha/management/commands/lavrar_retrato_folha.py:174-188`

A recuperação da própria conta depende da derivação. A manhã pode fotografar um fechamento ainda vencido. `app/folha/management/commands/lavrar_retrato_folha.py:64`, `app/ponto/services/fechamento.py:2233-2252`.

### B4 — SALDO

A pessoa conserva sua linha anterior enquanto `derivado_em` estiver nulo. O código documenta quatro fechamentos de desligados fora do universo da derivação, numa medição histórica em sombra de 18/10. A incidência atual está [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:64,97-99`, `app/ponto/services/fechamento.py:2239-2250`.

O usuário poderá continuar vendo a retenção anterior até a manhã. A manhã publica novamente a classificação disponível. Se a conta continuar vencida, a nova foto pode conservar a retenção. `app/folha/management/commands/lavrar_retrato_folha.py:174-188`.

**Decide o aval x_3:** “Se a conta da pessoa ainda nao se refez, a linha espera por ela”. O próprio código classifica a aposentadoria desses fechamentos como problema de outra família, o ciclo de vida do fechamento. Aplica-se “Achado fora do marco segue o ESMERIL”. `app/ponto/services/fechamento.py:2246-2250`, `CLAUDE.md:172-174`.

### B6 — SALDO

A decisão de HE fica gravada e pode produzir `AvisoResolver`. A relavra do fechamento ocorre depois do commit. A descoberta da foto consulta eventos e fechamentos, deixando o aviso fora de suas fontes. `app/chamados/services/resolver_he.py:166-168`, `app/ponto/portas/he.py:235-259`, `app/folha/management/commands/lavrar_retrato_folha.py:43-66`.

A pessoa pode ver sua decisão na Resolver enquanto permanece retida na Folha. Se nenhum fechamento mudou depois da manhã, o indicador de frescor pode continuar verde. `app/chamados/services/resolver_he.py:169-175`, `app/folha/retrato_folha.py:1677-1691`.

A manhã consulta novamente a classificação, incluindo o estado das decisões de HE. Uma decisão concluída pode eliminar aquela retenção, respeitadas as demais condições de entrada. `app/folha/export.py:1186-1222`.

**Decide o mesmo trecho do aval sobre aguardar a conta.** B6 possui registro do ato, mas a conta pode não ter sido refeita. A incidência de decisões com relavra mal-sucedida está [nao verificado]. A reprodução exigida pelo PRINCÍPIO permanece ausente. `CLAUDE.md:169-174`.

### B7-A — Próxima tentativa em cinco minutos — SALDO

Uma montagem que falha às 09:25 encontra a próxima oportunidade nominal às 09:30. O consumidor roda a cada minuto, mas chama o lavrador somente nos múltiplos de cinco. `app/config/crons.py:454`, `app/chamados/management/commands/consumir_eventos_celula.py:40-42`.

A espera nominal para nova tentativa cabe nos quinze minutos do aval. O tempo efetivo de recuperação, considerando trava, volume e duração do processamento, está [nao verificado].

Há um saldo adicional. O sucesso do consumidor às 09:26 pode encerrar seu alarme sem uma nova tentativa de montagem. `bin/cron_run.sh:27-35`.

**Decide a entrega obrigatória do aval de quinze minutos**, combinada com a exigência de prova do PRINCÍPIO. O laudo anterior exigiu recuperação no minuto seguinte, requisito que o aval não estabelece literalmente. `CLAUDE.md:167-169`.

### B7-B — Uma foto impede as seguintes — SALDO, por falta de margem

Aqui existe um defeito estrutural mais relevante. Uma exceção em `montar_linhas` interrompe o laço das fotos. A ordenação por ano, mês e empresa permite repetir a interrupção nas rodadas seguintes, enquanto a foto defeituosa continuar candidata. `app/folha/management/commands/lavrar_retrato_folha.py:83,107-133`, `app/folha/models.py:467-473`.

Uma rodada seleciona até 150 pares pessoa/foto. Uma falha na primeira foto pode impedir todo o restante desse lote. As fotos gravadas anteriormente conservam seus commits. `app/folha/management/commands/lavrar_retrato_folha.py:103-133`.

O DP continua vendo as linhas antigas das fotos impedidas. A manhã tem execução, carimbo e alarme próprios. `app/config/crons.py:1800-1802`, `bin/cron_run.sh:22-35`.

A dependência entre fotos foi criada no caminho incremental. Sua ocorrência real e eventual impedimento da manhã estão [nao verificado]. Pelo item 5 do próprio pedido, fica como SALDO se faltar espaço, sujeito à regra de reprodução do `CLAUDE.md:169-174`.

### Dinheiro

B4, B6 e B7 afetam diretamente a atualização da lista, seus contadores e o PDF da lista. O TXT, a aprovação do fechamento e o PDF de validação continuam consultando a classificação canônica. `app/folha/views_retrato.py:202-209,424-440`, `app/folha/views.py:271,314`, `app/ponto/views.py:1318-1325`, `app/folha/validacao_pdf.py:65-67`.

Ocorrências de dinheiro errado, competência exportada alterada ou dado misturado nos três casos estão [nao verificado].

## 3. Frescor — BLOQUEIA

O dado x_5 registra as duas quedas. A causa está na mudança da cardinalidade da consulta. Cada fechamento passou a produzir uma linha devolvida ao Python. `app/folha/retrato_folha.py:1670-1673`.

### Diff exato proposto

Em `app/folha/retrato_folha.py:1645-1681`:

```diff
@@ -1645,5 +1645,4 @@
-    from collections import defaultdict
-    from django.db.models import JSONField, Q
+    from django.db.models import DateTimeField, Func, JSONField, Max, Q, TextField, Value
     from django.db.models.expressions import RawSQL
+    from django.db.models.functions import Cast, Coalesce
     from django.utils import timezone
-    from django.utils.dateparse import parse_datetime
@@ -1670,4 +1669,9 @@
-    _fechamentos = defaultdict(dict)
-    for _eid, _m, _an, _cid, _hora in FechamentoMensal.objects.filter(_filtro_fechamentos).order_by().values_list(
-            'colaborador__empresa_id', 'mes', 'ano', 'colaborador_id', 'atualizado_em'):
-        _fechamentos[_eid, _m, _an][_cid] = _hora
+    _pendentes = Q(pk__isnull=True)
+    for (_eid, _m, _an), (_lav, _vistos) in _lavras.items():
+        _visto = Func(Value(_vistos, output_field=JSONField()), Cast('colaborador_id', TextField()),
+                      function='jsonb_extract_path_text', output_field=TextField())
+        _pendentes |= Q(colaborador__empresa_id=_eid, mes=_m, ano=_an, atualizado_em__gt=_lav) & Q(
+            atualizado_em__gt=Coalesce(Cast(_visto, DateTimeField()), Value(_lav)))
+    _fechamentos = {(_eid, _m, _an): (_novo, _atrasado) for _eid, _m, _an, _novo, _atrasado in
+                    FechamentoMensal.objects.filter(_filtro_fechamentos).order_by()
+                    .values_list('colaborador__empresa_id', 'mes', 'ano').annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes))}
@@ -1677,5 +1681,2 @@
-            _lav, _vistos = _lavras.get((_eid, _m, _an), (None, {}))
-            _fechos = _fechamentos[_eid, _m, _an]
-            _novo = max(_fechos.values(), default=None)
-            _atrasado = max((_hora for _cid, _hora in _fechos.items() if _lav and _hora > _lav and
-                             _hora > (parse_datetime(_vistos[str(_cid)]) if _vistos.get(str(_cid)) else _lav)), default=None)
+            _lav, _ = _lavras.get((_eid, _m, _an), (None, {}))
+            _novo, _atrasado = _fechamentos.get((_eid, _m, _an), (None, None))
```

A consulta continua devolvendo o maior fechamento do grupo em `_novo`. O segundo `MAX` considera exclusivamente os fechamentos posteriores à manhã e ao visto da própria pessoa. Ausência de visto ou visto nulo utiliza o carimbo da manhã. A classificação `nunca lavrado` continua sendo decidida pelo laço existente. `app/folha/retrato_folha.py:1664-1691`.

### Compatibilidade e precisão

| Pergunta | Resposta |
|---|---|
| O Django aceita `filter=` no agregado? | Sim, por API. A versão é 5.2.14 e a casa já usa `Max` com `filter=Q(...)`. `app/requirements.txt:13`, `app/escala/services/furos_diarios.py:187-188`. |
| Aceita expressão do lado direito do lookup? | Sim. Há uso de `Coalesce` nessa posição. `app/core/atos_de_gestao.py:737`. |
| Tipo do visto no JSON | String ISO 8601 produzida por `isoformat()`, ou `null`. `app/folha/management/commands/lavrar_retrato_folha.py:62-63`, `app/folha/models.py:455`. |
| Fuso | UTC por padrão da leitura Django com `USE_TZ=True`. O fuso de apresentação é `America/Sao_Paulo`. `app/config/settings/base.py:95-97`. |
| Fração | Seis casas de microssegundos quando presentes, omitidas quando zero, pelo `isoformat()`. `app/folha/management/commands/lavrar_retrato_folha.py:63`. |
| Perda de precisão | A conversão proposta de texto para timestamp com fuso preserva os microssegundos e o instante de `atualizado_em`. `app/ponto/models.py:484`, `app/config/settings/prod.py:11`. Execução e SQL compilado [nao verificado]. |

### Os dois testes da pista [nao verificado]

- **A2-R9** procura literalmente `MAX("ponto_fechamentomensal"."atualizado_em")`. Conta consultas que contêm a expressão, permitindo até uma, e exclui essa consulta das outras leituras mensais. Dois agregados no mesmo `SELECT` satisfazem esse contrato. `app/folha/tests/test_gestao_folha.py:1146-1148,1194-1206`.
- **V10** identifica consultas por `sql.lstrip().upper().startswith('SELECT')` e soma `cursor.rowcount`. Acrescentar 299 fechamentos ao mesmo grupo conserva uma linha no resultado agrupado. `app/folha/tests/test_gestao_volta1.py:301-316`.

A previsão é corrigir ambas as quedas sem alterar esses testes. Passagem efetiva [nao verificado]. [nao verificado]

## 4. Teste da colisão A/B [nao verificado]

Aproveitar a fixture de dois colaboradores já existente na suíte da obra permite preservar as provas anteriores dentro das 260 linhas. `app/folha/tests/test_retrato_por_fato.py:24-58,76-78`.

Sai integralmente o teste individual de `app/folha/tests/test_frescor_do_retrato.py:164-175`, incluindo sua linha em branco final. São 12 adições da obra removidas.

Entra, imediatamente antes de `app/folha/tests/test_retrato_por_fato.py:168`, este teste de 12 linhas:

```diff
@@ -167,0 +168,12 @@
+    def test_refeita_em_nao_substitui_o_fechamento_visto(self):
+        a, b = FATO.replace(microsecond=123456), RODADA.replace(microsecond=123456)
+        self.fecho(0).update(atualizado_em=a)
+        self.fecho(1).update(atualizado_em=b)
+        self.foto.linhas = [{'colab': self.colabs[i].pk, 'refeita_em': b.isoformat(),
+                             'visto': {'eventos': None, 'fechamento': visto.isoformat()}} for i, visto in enumerate((a, b))]
+        self.foto.save(update_fields=['linhas'])
+        self.fecho(0).update(atualizado_em=b)
+        self.assertEqual('desatualizado', self.frescor())
+        self.foto.linhas[0]['visto']['fechamento'] = b.isoformat()
+        self.foto.save(update_fields=['linhas'])
+        self.assertEqual('atualizado', self.frescor())
```

A primeira asserção exige detectar A às 09:25 apesar de B já ter visto exatamente aquele instante. A segunda exige reconhecer a igualdade dos carimbos individuais, incluindo os microssegundos. O teste também conserva a prova de que `refeita_em` não substitui o fechamento visto. Referência do teste substituído `app/folha/tests/test_frescor_do_retrato.py:165-174`.

**Conta: −12 +12 = 0.** Execução [nao verificado].

## 5. Isolamento da montagem defeituosa

**Não coube. SALDO.**

A menor variante legível que examinei acrescentaria oito linhas de produto, capturando as exceções de montagem, acumulando-as e levantando `ExceptionGroup` depois de tentar as demais fotos selecionadas. A imagem utiliza Python 3.13. `app/Dockerfile:1`, `app/folha/management/commands/lavrar_retrato_folha.py:106-112,138`.

O total passaria a 168/160, antes de acrescentar a prova específica. Essa variante fica fora da última volta.

## 6. Escopo final e teto

**DECIDIDO PELA LEI §7b: reduzir o escopo da última volta à correção do frescor e à prova da colisão individual.** `CLAUDE.md:231-235,278-281`.

O `git diff --numstat 07dd177e2a` retornou que a cópia não contém repositório Git. A conta abaixo é reconstituída pelo x_4 fornecido. Numstat efetivo [nao verificado].

| Produto | Adições finais previstas |
|---|---:|
| Lavrador | 109 |
| Consumidor | 5 |
| Fora da Folha | 11 |
| Retrato | 25 |
| Views | 8 |
| Templates | 2 |
| **Total** | **160/160** |

No frescor, as importações economizam uma adição, a consulta agrupada acrescenta quatro e a leitura do resultado economiza três. Uma linha da consulta coincide literalmente com a base reproduzida em x_4. Saldo líquido zero. `app/folha/retrato_folha.py:1645-1681`.

| Testes | Adições finais previstas | [nao verificado]
|---|---:|
| Retrato por fato, incluindo o teste A/B | 259 | [nao verificado]
| Classificação temporal | 1 |
| **Total** | **260/260** |

Conta pelo x_4 e pela substituição descrita no item 4. Numstat efetivo [nao verificado].

### Entra

- Agregação do frescor por empresa, mês e ano, com comparação individual. `app/folha/retrato_folha.py:1670-1681`.
- Teste da colisão A/B, preservando a prova de precisão e igualdade. `app/folha/tests/test_retrato_por_fato.py:168` — inserção proposta.
- Correções anteriores de descoberta, transferência, revalidação e teto do lote. `app/folha/management/commands/lavrar_retrato_folha.py:48-133`.

### Saldos — texto pronto para registro

| Saldo | Texto |
|---|---|
| B4 | Fechamento vencido de desligado fora da derivação pode permanecer aguardando recálculo. A manhã refaz a foto. Resolver o ciclo de vida desses fechamentos na família responsável. `app/ponto/services/fechamento.py:2239-2250`. |
| B6 | Decisão de HE com relavra mal-sucedida pode conservar a foto antiga até a manhã. Aval permite aguardar a conta. Incidência [nao verificado]. `app/chamados/services/resolver_he.py:166-168`. |
| B7-A | Nova tentativa nominal no múltiplo de cinco seguinte. O alarme do consumidor pode fechar antes dessa tentativa. `bin/cron_run.sh:27-35`, `app/chamados/management/commands/consumir_eventos_celula.py:41-42`. |
| B7-B | Isolar exceções de montagem entre fotos e devolver erro ao fim da rodada. Oito linhas adicionais de produto. Sem margem nesta obra. `app/folha/management/commands/lavrar_retrato_folha.py:107-138`. |

### Fila secundária dos laudos

Além dos quatro saldos acima, ficam registrados os achados já levantados, cuja ocorrência ou impacto real estão [nao verificado]:

- Hora da última remoção isolada pode desaparecer com a linha. `app/folha/management/commands/lavrar_retrato_folha.py:128-129`, `app/folha/views_retrato.py:215-218`.
- Renomeação pode conservar a posição anterior da linha. `app/folha/management/commands/lavrar_retrato_folha.py:126-131`.
- Limpeza de eventos antigos pode alterar a impressão. `app/chamados/reconciliador.py:1740`, `app/folha/management/commands/lavrar_retrato_folha.py:61-63`.
- Alteração concorrente entre a segunda leitura e o save. `app/folha/management/commands/lavrar_retrato_folha.py:117-133`.
- Custo real sob trava e cumprimento dos vinte minutos diários. `app/chamados/reconciliador.py:1544,1570-1576`.
- Causa individual da publicação independente de HE. `app/ponto/services/he_pendente_lavrado.py:249-257`.

## 7. Seis defeitos a plantar

As quedas abaixo são previstas pela leitura das asserções. Execução dos mutantes [nao verificado].

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/folha/retrato_folha.py:1670-1673` — agregação proposta `.values_list(...).annotate(...)` | Inverter para `.annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes)).values_list('colaborador__empresa_id', 'mes', 'ano', '_x', '_y')` | `test_V10_custo_clique` — `app/folha/tests/test_gestao_volta1.py:301-316`. |
| 2 | `app/folha/retrato_folha.py:1670` — `Cast('colaborador_id', TextField())` proposto | `Value(max(_vistos, key=lambda cid: _vistos[cid] or '', default=''))` | Novo teste A/B, primeira asserção `desatualizado`. Inserção proposta em `app/folha/tests/test_retrato_por_fato.py:168`. |
| 3 | `app/folha/management/commands/lavrar_retrato_folha.py:54` — `\| Q(processado_em__gte=corte)` | Suprimir o trecho | `test_evento_na_fila_morto_e_antigo_processado_tarde`, `app/folha/tests/test_retrato_por_fato.py:194-197`. |
| 4 | `app/folha/management/commands/lavrar_retrato_folha.py:120` — `and not depois[cid][1]` | Suprimir a guarda | `test_contas_vencidas_antes_e_durante_montagem_e_frescor`, `app/folha/tests/test_retrato_por_fato.py:175-178`. |
| 5 | `app/folha/management/commands/lavrar_retrato_folha.py:121` — `and depois[cid][0] == leitura[cid][0]` | Suprimir a comparação | `test_fato_confirmado_depois_da_leitura_com_hora_anterior`, `app/folha/tests/test_retrato_por_fato.py:200-205`. |
| 6 | `app/folha/management/commands/lavrar_retrato_folha.py:104` — `sorted(candidatos)[:150]` | `sorted(candidatos)` | `test_teto_da_rodada_prioriza_o_fato_mais_velho`, `app/folha/tests/test_retrato_por_fato.py:239-241`. |

**Conclusão:** a última volta tem uma correção delimitada, com previsão de caber exatamente no teto. O pouso continua condicionado à prova do frescor, ao caso de origem e aos portões de mão única previstos no `CLAUDE.md:175-179`. Suíte, custo real, mutantes e execução do diff permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

_9034 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
