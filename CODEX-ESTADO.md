# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 20:34** · publicado em **01/01/2027 20:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 20:34 · sessao ea61116e4bb2 · ENTRADA-LOTE63-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: BACKLOG.md:2741

A análise de entrada permanece pendente. O anexo registra PERGUNTA-DUPLICATA-1110 como fechada em 12/12 e F4-PAR-PELA-CELULA como absorvida em 18/12. [BACKLOG.md:2741, BACKLOG.md:2734]

A vigência desses registros no código, as consultas de produção e os cruzamentos com obras vivas estão [nao verificado].

## 01/01 20:32 · sessao 04611691756d · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os RED e os mutantes adicionais | onde: app/ponto/calculador/ajustes_semanais.py:119

**O280 — troca x_4 aplicada integralmente.** Os quatro hashes resultantes coincidem com os destinos do anexo. BASE confirmada em `31d15ffa114f84235bd050e89ce1f7c9eb7b171d`.

### Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| `app/ponto/calculador/ajustes_semanais.py` | 64 |
| `app/ponto/management/commands/diff_calculador.py` | 8 |
| `app/ponto/tests/test_v3_ajustes_semanais.py` | 64 |
| `app/ponto/tests/test_s5b_porta_unica.py` | 2 |

**Produto 72/75. Teste 66/66.** Contagem por `git diff --numstat HEAD`. Os quatro arquivos passaram pela análise sintática e pelo `git diff --check HEAD`. [nao verificado]

### Conferência das decisões

| Decisão | Resultado da leitura | Fonte |
|---|---|---|
| D-1 | Resposta por semana, na ordem recebida, com os nove campos e competência herdada. | `ajustes_semanais.py:16,124,129,162` |
| D-2 | Regime extraído do cadastro do domingo, sem data fixa. | `ajustes_semanais.py:137,140` |
| D-3 | Um sexto. Caso de origem 120/6 = 20. | `ajustes_semanais.py:149,156` |
| D-4 | Divisor por dias trabalhados, multiplicador por repousos. Há ressalva sobre feriado e grade. | `ajustes_semanais.py:151-156` |
| D-5 | HE50 e HE100 das cotas, exclusão da dobra e folga, composição semanal e pendência separada. Há ressalva sobre a dedução por totais. | `ajustes_semanais.py:116-144` |
| D-6 | Uma perda semanal, inclusive diante de outra falta ou dúvida. Reflexo zero. | `ajustes_semanais.py:135-148` |
| D-7 | Dúvida preservada com causa e base conhecida. A falta decidida tem precedência. | `ajustes_semanais.py:135-147` |
| D-8 | SDF e ciclos excluídos. Ciclo misto identificado, com ressalva sobre SDF misto. | `ajustes_semanais.py:19-24,132-134` |
| D-9 | Horista identificado pela autoridade existente. Conta de um sexto e causa para regime antigo ou vínculo misto. | `ajustes_semanais.py:157-161` |
| D-10 | Semana vazia conservada, reflexo zero, nos casos cobertos pelo ensaio. | `test_v3_ajustes_semanais.py:213` |
| D-11 | Lavratura ampliada, publicação diária restrita à competência e publicação semanal acrescentada. Selo atualizado. | `diff_calculador.py:102-117`, `test_s5b_porta_unica.py:68,98` |
| D-12 | Cumprimento parcial. Há comparações de minutos com zero sem `sobra`. | `ajustes_semanais.py:119,141,144,151,156` |

### Ressalvas à troca ensaiada

- **D-12.** `if espera` e os dois `max(0, ...)` passam ao largo de `sobra`. A regra expressa exige sua aplicação nessas comparações. `app/ponto/calculador/ajustes_semanais.py:119,141,144`.
- **D-4.** A identificação do feriado em dia obrigatório consulta o desenho do template. Uma folga mensal de 6x1 coincidente com feriado pode ser excluída indevidamente dos repousos, pois o template sem folga semanal cadastrada responde `True`. `app/ponto/calculador/ajustes_semanais.py:153`, `app/escala/models.py:1096-1108`.
- **D-5.** A dedução da pendência e da rubrica própria ocorre por totais. Falta provar a combinação de HE diária pendente e HE semanal autorizada em trechos distintos. `app/ponto/calculador/ajustes_semanais.py:141-144`.
- **D-8.** Semana parcialmente SDF recebe a causa `SDF: parcela fixa`. A mistura deveria ser identificada expressamente. `app/ponto/calculador/ajustes_semanais.py:24`.

Mantive essas linhas conforme o anexo, por determinação de reproduzir exatamente x_4.

### RED-CERTO

Os três testes novos têm, respectivamente, 16, 10 e 9 linhas. Na BASE, o comando não chama a porta nova. O motivo esperado do vermelho é a asserção `o comando não responde o descanso da semana`, em `app/ponto/tests/test_v3_ajustes_semanais.py:59`. Execução local [nao verificado].

| RED | Mutante proposto |
|---|---|
| `test_RED_descanso_falta_e_abono`, linha 201 | Substituir a atribuição de `descanso` na linha 146 do motor por `descanso = None if duvida else 'conservado'`. A falta e a suspensão deixam de produzir perda. |
| `test_RED_reflexo_base_e_pendencia`, linha 217 | Trocar `q.origem not in ('folga','feriado')` por `q.origem != 'folga'`, na linha 118 do motor. F12 passa de base 150 para 450 e de reflexo 60 para 180. |
| `test_RED_fora_da_semana_e_horista`, linha 227 | Trocar `/6` por `/5` na linha 159 do motor. O horista de 2.400 minutos recebe 480 em lugar de 400. |

O selo da porta também cobra a chamada nova dentro de `_dia_e_pares_v3`. `app/ponto/tests/test_s5b_porta_unica.py:68-85`.

O ensaio fornecido em x_5 registra 14, 49 e 224 testes verdes e 22 mutantes derrubados. A correspondência individual dos mutantes k1–k22 com suas alterações está [nao verificado]. [nao verificado]

### Lacunas de cobertura e defeitos a plantar

| Lacuna | Trecho literal → troca |
|---|---|
| Cadastro variável dentro da semana | `cs[-1].parametros` → `cs[0].parametros`. Todos os dias do teste recebem o mesmo número de repousos. `ajustes_semanais.py:137`, `test_v3_ajustes_semanais.py:47`. | [nao verificado]
| Transmissão da lavratura real | `descanso_e_reflexo(semanas,cadastro,noturno,lavrados)` → `descanso_e_reflexo(semanas,cadastro,noturno,{})`. O teste recompõe o terceiro mapa dentro do captador. `diff_calculador.py:116`, `test_v3_ajustes_semanais.py:52-54`. | [nao verificado]
| Competência devolvida | `Descanso(*s[:3],descanso` → `Descanso(*s[:2],(12,1999),descanso`. A asserção verifica somente os campos posteriores à competência. `ajustes_semanais.py:162`, `test_v3_ajustes_semanais.py:199`. |
| Ordem de várias semanas | `return tuple(resposta)` → `return tuple(reversed(resposta))`, na função nova. O captador exige exatamente uma semana. `ajustes_semanais.py:163`, `test_v3_ajustes_semanais.py:59`. |
| Restos inferiores a um segundo | `if sobra(v) else 0` → `if v else 0`. Falta caso fracionário específico do reflexo. `ajustes_semanais.py:156`. |

Sobrevivência desses mutantes [nao verificado].

### Fechamento

- `except` novos = **0**.
- Fallback de fonte cadastral ou consulta novo = **0**. Existe a ressalva aritmética `len(trabalhados) or 1` e normalizações `or 0`. `app/ponto/calculador/ajustes_semanais.py:118,141,144,155`.
- Repetição, inversão da ordem dos mapas e ausência de consultas são cobradas em `app/ponto/tests/test_v3_ajustes_semanais.py:54-58` e `app/ponto/tests/test_v3_lavratura_dia.py:30`.
- As duas pendências reservadas à fatia 11 permanecem na base. `app/ponto/calculador/ajustes_semanais.py:89-108`, `app/ponto/calculador/lavratura_dia.py:88`.

Diff entregue na cópia, sem commit. Suíte, banco e aprovação final [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 01/01 20:28 · sessao 24896e332c8d · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir cor e retorno do foco | onde: app/templates/core/_drawer_generico.html:108

**Bloqueios**

1. O Espelho de Ponto ainda mostra o crachá da falta em laranja fixo, embora o juiz entregue `cor_dia`. A regra continua descumprida nessa tela. `app/templates/ponto/espelho.html:206`, `app/ponto/services/espelho.py:336`.
2. A grade também muda a cor de atrasos e saídas antecipadas quando classificados como desconto integral. A regra exigia preservar as demais ausências. `app/colaboradores/services/calendario.py:939`, `app/ponto/catalogo/ausencias.py:90`, `app/folha/export.py:144`.
3. Fechar diretamente a gaveta do posto pelo X, após usar um controle interno, perde o foco. O fechamento só devolve foco quando encontra painel de colaborador ou ausência. `app/templates/core/_drawer_generico.html:108`, `:218`.
   - Na Gestão de campo, gravar e abrir a ficha também pode perder a origem: a atualização substitui os elementos da lista enquanto a ficha está aberta. `app/templates/core/partials/_supervisores_script.html:279`, `:730`.

**Conferências**

- O chip da grade aparece no calendário, na ficha, no diagnóstico e no relatório de furos. Todos recebem `cor_dia`. `app/colaboradores/services/calendario.py:997`, `app/colaboradores/services/drawer.py:142`, `app/relatorios/furos.py:184`, `app/templates/colaboradores/partials/painel_colaborador.html:177`.
- A borda hexadecimal com `66` é válida para toda cor da tabela do juiz. Para cor vazia, há fallback laranja. O teste cria falta aguardando, mas só confere a descontada e o atestado. `app/ponto/services/dia_decidido.py:46`, `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:224`.
- Abrir pelo nome ou cidade, abrir a ficha e fechar por Esc, inclusive após gravação, está provado. `app/colaboradores/tests/test_gaveta_da_ficha.py:91`, `:94`, `:98`, `x_5_placar.txt:1`.
- Trocar de posto passando a linha atualiza a origem com `preventScroll`. Rolagem efetiva e fechamento pelo fundo no navegador [nao verificado]. `app/templates/colaboradores/partials/_gaveta_posto_script.html:31`.
- `refazerTabela` preserva o botão, atualiza o nome e substitui o selo. Células sem botão seguem pela atualização comum. `app/templates/colaboradores/partials/_gaveta_posto_script.html:269`, `:275`.
- As dez correções de apóstrofo conferem. A mensagem chega como texto legível ao diálogo. Nenhum outro nome, razão social ou título cru foi encontrado na varredura. Cobertura universal [nao verificado]. `app/templates/core/_dialogo.html:190`, `app/colaboradores/tests/test_gaveta_da_ficha.py:114`.
- As conferências antigas foram preservadas no patch. Nenhuma alteração de consulta ou gravação encontrada no produto. Medição em produção [nao verificado]. `x_1_peca.patch:1`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:165`.
- **Prova:** 1.420 testes verdes e os 11 defeitos plantados detectados. `x_5_placar.txt:1-18`. [nao verificado]
- **Teto:** produto 23/25, teste 35/100, conforme numstat informado pelo construtor. Reexecução independente do numstat [nao verificado]. `x_7_construtor.md:29-32`. [nao verificado]

**Fila**

1. Contraste sobre branco: vermelho 4,83:1, laranja aberto 3,56:1, cinza 2,56:1. Conferir legibilidade das cores mais claras. `app/ponto/services/dia_decidido.py:46`.
2. Nome visível atualizado, mas atributos usados na busca e ordenação podem conservar o nome antigo. Limitação anterior à cura. `app/static/js/hasner-table.js:194`, `:238`.
3. Linha de 247 caracteres, ressalva do construtor fora do teto de linhas solicitado. `app/templates/colaboradores/editar.html:263`.

## 01/01 20:26 · sessao 25635dd98c26 · O280 · verificador · origem=Code

RESUMO: verde | familia 2 | fila 6 | proximo: registrar a família e abrir 9b e 11a | onde: app/ponto/calculador/lavratura_dia.py:99

**Os oito pontos da triagem**

1. Fechou. 6,999999 ÷ 7 = 0,999999857 s, abaixo de 1 s. Com 7 s, resulta 1 s. `pontualidade.py:73; test_v3_ajustes_semanais.py:65–68`.
2. Fechou. As duas pontas de 0,6 s somam 1,2 s e são conservadas. O resíduo é zero exato. `lavratura_dia.py:90–103; test_v3_lavratura_dia.py:146–149`.
3. Fechou. Duas noites de 0,6 s somam 1,2 s, acionando PR000573 e deixando a semana indeterminada. `ajustes_semanais.py:60–62,84–86; test_v3_ajustes_semanais.py:63–64`.
4. Fechou. Crédito de 0,5 s com trabalho indeterminado resulta em abono zero. `lavratura_dia.py:87; test_v3_lavratura_dia.py:160–161`.
5. Fechou. O excedente de 9/7 s é distribuído em 8/7 + 1/7 s. `ajustes_semanais.py:92–96; test_v3_ajustes_semanais.py:69–74`.
6. Fechou pela conta. Tolerado de 0,6 s e resto de 0,6 s permanecem escritos. `lavratura_dia.py:92–99; test_v3_lavratura_dia.py:156–159`.
7. Fechou. Trabalho de 0,6 s fica abaixo do limiar de conflito, mantendo a falta de 60 min. `lavratura_dia.py:72; test_v3_lavratura_dia.py:162–164`.
8. Fechou. Trabalho de 0,6 s resulta em extra zero. `lavratura_dia.py:88; test_v3_lavratura_dia.py:165`.

**Origem, precisão e partes**

- Origem de 13/01. Trabalho = 479,97999999999996 min. Subtraindo as duas pontas de 0,01 min, sobra 3,8653e-14 min, agora convertido em zero. Furo falso, nenhuma frase de identidade. O teste cobra zero exato. `lavratura_dia.py:90–104; test_v3_lavratura_dia.py:145–149`.
- O mínimo de um milionésimo resolve a origem. A hora reduzida pode produzir informação de 1/7 de microssegundo legal. Existência de resíduo diário verdadeiro abaixo do mínimo ou poeira acima dele em produção [nao verificado]. `noturno.py:77; lavratura_dia.py:90`.
- O primeiro teste alterado está certo. A jornada de 08:00:00,6 até 17:00:00,9, com pausa de uma hora, entrega 480,005 min. O teto do atraso é zero. `pontualidade.py:198–205; test_v3_lavratura_dia.py:152–153`. [nao verificado]
- O segundo reproduz a conta de 1,2 s, mas usa carga artificial de 480,01 min. O cadastro verdadeiro calcula previsto em minutos inteiros. A grade original com segundos ainda merece teste pela porta real. `escala/utils.py:2473–2516; cadastro.py:74–81; test_v3_lavratura_dia.py:156–159`.
- A limpeza conjunta apaga menos de um segundo em valor absoluto. Pode conservar poeira em outra parcela, conforme a família 2 abaixo. `lavratura_dia.py:96–100`.

**FAMILIA**

- **1. Trecho fisicamente vazio.** Semana 04–10/01/2027, CLT, carga 2.520 min, janela desativada. Segunda a quarta, batidas 08:00, 12:00, 13:00, 17:24. Quinta e sexta, grade 12:36–22:00, pausa 16–17. `x_6_leitura_anterior.md:19–24`.
- Quinta, HE recusada: 12:35:59.000001, 16:06, 17:06, 22:00:00.000001. Sexta, autorizada: 12:36:01, 16:06, 17:06, 22:00:01. Após distribuir 8/7 s, sobram 1/7 de microssegundo. O motor escreve trecho de duração física zero. A regra exige conservar o total sem trecho vazio. `ajustes_semanais.py:92–96`.
- **2. Abono com poeira.** 13/01/2027, CLT, grade 08–17, pausa 12–13, janela desativada, HE recusada. Batidas 08:01:00.600000, 12:07, 13:06, 16:59:59.400000. Declaração aprovada de 08:00 a 08:01, crédito de 1 min.
- Pela aritmética conferida, trabalho = 479,97999999999996 min, atraso líquido e antecipada de 0,6 s cada. O disponível resulta em 3,8644e-14 min de abono, preservado pela soma das parcelas. A regra pede abono zero. `pontualidade.py:190–205; lavratura_dia.py:86–99`. Execução integral do caso [nao verificado].
- A sonda chama as funções originais pelo comando de comparação e verifica tanto trechos positivos de duração zero quanto abono positivo abaixo de 1 s. `x_9_script_da_sonda.txt:79–112,180–240; diff_calculador.py:102–119`.
- Foram examinados 51.433 dias, 13.364 semanas e 194 trechos, com 1.028 pessoas completas por competência e zero ocorrências ou erros. As duas famílias podem seguir para a fila pelo critério do aval. `x_8_sonda_da_familia.txt:1–3; x_4_aval.txt:6–7`.

**Demais conferências**

- Laço finito. Com trechos válidos e fator positivo, cada consumo é positivo e limitado pela falta restante. A duração física pode zerar, conforme família 1. `ajustes_semanais.py:23–30,91–96`.
- Sete casas conferidas também sobre 12.480 min. Para ±0,999999 s e ±1 s, a comparação produz respectivamente 0, 0, +1 e −1. `pontualidade.py:73; test_v3_lavratura_dia.py:130–131`.
- Comparei todas as trocas de produto do x_2. Nenhuma mudança numérica fora da família identificada. Comparação integral em execução [nao verificado]. `lavratura_dia.py:72–104; ajustes_semanais.py:60,87–96`.
- Causa completa do turno aberto restaurada. Nenhuma conferência antiga retirada no x_2. `test_v3_ajustes_semanais.py:171–172; x_2_so_a_volta.patch`.

**Defeitos e teto**

- As duas curas passaram, com 18 e 273 testes. Os 25 defeitos plantados falharam. `x_5_placar.txt:1–27`. [nao verificado]
- x1/x2/x4/x5/x12 atingem os testes de fronteira e precisão. x7 atinge o saldo com poeira; x10, a pendência de 0,5 s; x13/x14, as dúvidas de extra e almoço. `x_5_placar.txt:3–12; test_v3_lavratura_dia.py:63–65,82–94; test_v3_ajustes_semanais.py:143`. [nao verificado]
- y1–y12 e z1–z3 têm testemunhas compatíveis com as respectivas alterações. Código dos mutantes e asserções individuais que falharam [nao verificado]. `x_5_placar.txt:13–27`.
- x3 agora cai pelo teste certo. 4 × 504 + 505 + 1/7 − 2.520 = 8/7 min, em um único trecho. `test_v3_ajustes_semanais.py:75–77`. [nao verificado]
- y8 agora cai pelo teste certo. 479,99 − 480,01 = −1,2 s, composto por tolerado de −0,6 s e resto de −0,6 s. Sem frase de identidade. `test_v3_lavratura_dia.py:154–155; lavratura_dia.py:101`. [nao verificado]
- Teto conferido por contagem das adições do x_2, 16/20 de produto e 43/45 de teste. Os cinco hashes dos arquivos coincidem. Nenhuma alteração proibida identificada no patch. `x_7_construtor.md:24–29; x_4_aval.txt:14–15`. [nao verificado]
- Fila total de seis pontos, os quatro anteriores mais as duas famílias. Hash do commit completo, igualdade do dinheiro e leitura final [nao verificado]. `x_6_leitura_anterior.md; x_4_aval.txt:7,16`. [nao verificado]

## 01/01 20:24 · sessao c7c67e402e41 · QUARENTENA-VENCIDA · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: integrar a cura | onde: app/colaboradores/views.py:570

1. **Lista correta.** A âncora de pessoa usa igualdade e a de dia usa prefixo com dois-pontos. `1:` não casa com `11:`. Só entram pautas sem pai. `app/pautas/services.py:492-496`

2. **Permissão preservada.** Abrem a ficha usuários ativos autenticados com `ver_cadastro` e superusuários ativos. `app/colaboradores/views.py:558-570`, `app/colaboradores/mixins.py:348-362`

   Esses usuários passam a ler texto, departamentos, data e estado da pauta. A restrição ao destinatário governa a marcação de lida e feita. Sigilo obrigatório do texto [nao verificado]. `app/templates/colaboradores/detalhe.html:81-84`, `app/pautas/services.py:245-284`

3. **Tela.** Escape padrão do Django, texto limitado a 180 caracteres, até 20 pautas e rolagem vertical com altura máxima de 160px. `app/templates/colaboradores/detalhe.html:79-86`, `app/pautas/services.py:492-496`

4. **Import.** Sem retorno circular nos imports examinados. `app/colaboradores/views.py:32`, `app/pautas/services.py:23-32`, `app/pautas/models.py:22-25`, `app/colaboradores/mixins.py:7-13`

5. **Relógio e testes.** O congelamento da classe alcança `setUpTestData`, que monta as datas relativas. As verificações de A4, A8, donos, contador e lavra permanecem. `app/ponto/tests/test_esmeril_espelho.py:20-69`

   A quarentena ficou vazia e o runner conserva a suíte quando não há entradas. `app/core/testes_em_quarentena.txt:1-5`, `app/core/runner_quarentena.py:115-123`

   As três curas passaram e os três defeitos plantados foram derrubados. `x_5_placar.txt:1-6`

6. **Teto respeitado pelo patch.** Produto 2/3, testes 5/15. `x_7_construtor.md:12` [nao verificado]

**Fila**

- Cobrir pauta própria de pessoa e dia alheio com IDs `1` e `11`. `app/pautas/tests/test_pauta_do_dia.py:47-57`
- Conferir visualmente vinte pautas longas. [nao verificado]
- Confirmar o numstat diretamente no Git, indisponível na cópia. [nao verificado]
- Certificar a suíte completa além dos lotes apresentados. [nao verificado] [nao verificado]

## 01/01 20:23 · sessao 5d67d69f68e6 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir teto de colunas, REDs e mutantes | onde: app/templates/colaboradores/editar.html:263

**Troca aplicada integralmente.** Os nove hashes de destino coincidem com `x_1_troca.patch`. [nao verificado]

Concordo com a cura funcional. Há uma ressalva contratual em `app/templates/colaboradores/editar.html:263`, que passa de 238 para 247 caracteres. Preservei o anexo literalmente.

### Decisões

- **T-1:** chip lê `cor_dia`, preservando o roxo do atestado. `app/templates/colaboradores/partials/_calendario_grade.html:110`.
- **T-2:** foco no nome do posto com `preventScroll`. `app/templates/colaboradores/partials/_gaveta_posto_script.html:31`.
- **T-3:** preservação do botão durante a atualização da tabela. Mesmo arquivo, linhas 269–275.
- **T-4:** dez ocorrências corrigidas com `escapejs`. `editar.html:234,256,263,288`, `gestao_usuarios.html:65,73`, `painel_colaborador.html:25`, `_fech_linha.html:3,63` e `flip_fila.html:17`.

A varredura estática de `templates/` encontrou **zero confirmações restantes com nome cru interpolado em string JavaScript**. Nomes em atributos HTML `data-confirmar` são lidos como texto (`app/templates/core/_dialogo.html:271–276`).

### RED-CERTO

| RED | Mutante a plantar |
|---|---|
| `test_chip_ausencia_duas_linhas.py:222` | Restaurar a cor laranja fixa. |
| `test_gaveta_da_ficha.py:94` | Retirar a chamada de foco anterior à abertura. |
| `test_gaveta_da_ficha.py:98` | Restaurar a substituição integral da célula. |
| `test_gaveta_da_ficha.py:103` | Retirar individualmente cada `escapejs` introduzido. |

### Teto

| Categoria | Entram | Limite |
|---|---:|---:|
| Produto | 23 | 25 |
| Teste | 35 | 100 | [nao verificado]

Contagem conferida por `git diff --numstat HEAD`. `git diff --check HEAD` sem apontamentos.

REDs, mutantes, suíte e comportamento no navegador: [nao verificado]. A execução cabe à sessão. Diff entregue sem commit. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 01/01 20:23 · sessao adf3a2e90c4a · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: acerto do relógio das decisões e nova prova | onde: app/ponto/services/aviso_da_batida.py:67

**BLOQUEIO — A demora do livro ainda pode mudar a resposta.**

- Produtor real: botão de bater ponto do navegador V2, que envia diretamente à API. `app/templates/ponto/bater_ponto_v2.html:389-399`.
- Pessoa com licença-maternidade aprovada a partir de 02/01 bate em 01/01 às 23:55. Sem o livro, recebe resposta antes da meia-noite. Com os 11 minutos de demora usados na prova, chega às 00:06 e recebe o aviso da licença do dia seguinte, mesmo com a hora da batida compensada. `app/ponto/services/aviso_da_batida.py:55-89`, `app/api/views_core.py:811-822`, `app/api/views.py:828-839`.
- A prova com demora compara somente tipo e timestamp. A comparação integral das respostas ocorre com demora zero. Reprodução da virada [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:242-250`.

**Conferências**

1. Os quatro bloqueios anteriores perderam suas causas. Saíram passe, reconhecimento da primeira confirmação, relógio monotônico e DELETE do passe. `app/ponto/livro_marcacao.py:25-48`, `x_2_so_a_volta.patch:1`.
2. O formulário grava antes da triagem. Confirmações simultâneas ou com hora idêntica ficam com hora vazia, fora das duas restrições de unicidade. `app/ponto/views.py:265-285`, `app/ponto/models.py:132-136`.
3. Origem, duas abas, confirmação tardia, hora repetida e saída confirmada passaram. `app/ponto/tests/test_livro_da_marcacao.py:206-223`, `x_5_placar.txt:1`.
4. GPS, foto e nome do arquivo da foto continuam nas chaves antigas da sessão. `app/ponto/views.py:343-352`, `app/ponto/services/triagem_batida.py:509-529`.
5. A duração é medida depois da saída do `atomic`, inclusive após falha tratada. A compensação chega às três portas. Dentro de transação externa, mede a saída do savepoint. `app/ponto/livro_marcacao.py:28-40`, `app/api/views.py:530`, `app/api/views_core.py:508`, `app/ponto/services/triagem_batida.py:645`.
6. Nas APIs, recusas, corpo malfeito, repetição, reenvio e falha do INSERT passaram nos casos executados. `app/ponto/tests/test_livro_da_marcacao.py:98-184,252-271`, `x_5_placar.txt:1`.
7. A conferência anterior de `_sse_pendente` permanece. A classificação da função nova também preservou a comparação do censo. `app/ponto/tests/test_dia_batida_c1.py:107-115`, `app/core/tests/test_medida_turno_do_par.py:421,648`.
8. A tabela guarda identificadores numéricos, tipo, canal, porta e horas. A imutabilidade passou para UPDATE, DELETE e TRUNCATE. `app/ponto/models.py:120-138`, `app/ponto/tests/test_livro_da_marcacao.py:273-301`, `x_5_placar.txt:1`.
9. Sete baterias verdes, com uma omissão declarada, e os 37 defeitos plantados apanhados. `x_5_placar.txt:1-44`.
10. **Teto dentro: 199/240 produto e 370/370 teste**, incluindo a migration. O diff fornecido respeita o Proibido estrutural. Numstat direto indisponível nesta cópia sem `.git`. `x_7_construtor.md:16-21`, `x_4_aval.txt:16-17`. [nao verificado]

**Fila**

1. Contagem informativa: pedido às 18:50 e confirmação às 18:51 ficam ambos explicados pela mesma batida. Confirmação tardia funciona conforme a prova. `app/ponto/livro_marcacao.py:72-86`, `app/ponto/tests/test_livro_da_marcacao.py:328-348`.
2. Janela de cinco minutos: toque às 10:00 sem hora do aparelho, livro demora 11 minutos, batida criada às 10:11 com timestamp compensado. O vigia acusa falta indevida. `app/ponto/models.py:84`, `app/ponto/livro_marcacao.py:71-77`.
3. POST comum com hora de aparelho repetida pode perder linha pela unicidade. Os formulários atuais examinados enviam sem esse campo. Outro produtor [nao verificado]. `app/templates/ponto/triagem/apto.html:86-103`, `app/ponto/livro_marcacao.py:33-39`.
4. Página antiga diante de novo primeiro acesso e recuperação offline ficam na parte 3. `x_4_aval.txt:10`, `app/ponto/views.py:265-267`.
5. Sessões persistidas de versão anterior e limpeza de passes antigos [nao verificado].
6. Rollback da transação externa desfaz o INSERT. Produtor normal que envolva a requisição inteira nessa transação [nao verificado]. `app/ponto/livro_marcacao.py:38-39`.
7. Privacidade: o contexto explícito do erro contém somente o identificador. A hora crua aceita texto arbitrário e o log inclui a exceção original. Presença efetiva de dado pessoal [nao verificado]. `app/ponto/livro_marcacao.py:29-35`, `app/core/observ.py:73-83`.
8. Três consultas passaram na prova. Medição dos 20 ms em 95% das confirmações [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:303-315`, `x_4_aval.txt:11`.
9. Ligação das contagens ao vigia permanece destinada à subida seguinte. Carimbo em produção [nao verificado]. `x_4_aval.txt:7`.

## 01/01 20:22 · sessao c0c74172a120 · GESTAO-HE-FORMA · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: encaminhar para leitura final | onde: app/ponto/services/gestao_he.py:400

**1. Botão global e recortes**

- Sem recorte ou com busca, anuncia todos os dias pendentes e somente as pessoas com pendências. `app/ponto/services/gestao_he.py:400-404`
- Praça, posto, dono válido e pessoa individual ocultam o botão global, inclusive quando combinados. `app/ponto/services/gestao_he.py:400`
- Estado `sem_decisao` preserva o botão quando há pendências. `autorizado` e `nao` zeram o contador e ocultam o botão. `app/ponto/services/gestao_he.py:371-383`
- Acima do limite corresponde a `dono=admin`, que oculta o botão. `app/ponto/services/gestao_he.py:36,373,400`
- Botão e confirmação usam os mesmos números. `app/templates/ponto/gestao_he.html:83,347`

**2. Universo do gesto**

- GET e POST leem o mesmo retrato, passam o mesmo limite e aplicam a mesma busca. A ciência usa `so_acima=False`, abrangendo ambos os donos. `app/ponto/views.py:601-604,967-968`
- A contagem e a seleção dos itens usam os mesmos dias julgados e o estado da decisão vigente. `app/ponto/services/gestao_he.py:317-318,462-465`
- A gravação continua pela porta, como `NAO`, dia por dia. `app/ponto/views.py:624`, `app/ponto/portas/he.py:294`

**3. Contrato e consumidores**

- Sem retrato, devolve `ciencia_alcanca=0`. `app/ponto/services/gestao_he.py:279`
- PDF conserva os totais anteriores. A Resolver consome somente `colabs`. `app/ponto/views.py:863-865`, `app/chamados/services/resolver_he.py:33`

**4. Prova e teto**

- O RED passa pela lavratura, GET real e POST real. Confere 12 dias, uma pessoa, botão, pergunta e gravações. `app/ponto/tests/test_tela_gestao_he_forma_b.py:179-197`
- Conferências antigas preservadas, inclusive 13 recusas e zero autorizações. `app/ponto/tests/test_tela_gestao_he_forma_b.py:163-177`
- Ambas as curas passaram. Todos os 12 defeitos plantados foram detectados. `x_5_placar.txt:1-14`
- Numstat conferido sobre o patch fornecido. Produto **8/20**, teste **20/45**. `x_1_peca.patch:1` [nao verificado]

**Fila**

1. Na ciência por pessoa, um recorte por dono pode anunciar menos dias que o POST alcança. Exemplo hipotético com dois dias pendentes de donos diferentes. A questão pertence ao gesto individual preexistente. `app/templates/ponto/gestao_he.html:135-154`, `app/ponto/views.py:604`
2. Complementar o RED com combinações de filtros, demais estados e POST global sem busca após a ciência do EVENTO. Execução desses casos específicos [nao verificado]. `app/ponto/tests/test_tela_gestao_he_forma_b.py:179-197`

## 01/01 20:22 · sessao 2ef0314eaffa · QUARENTENA-VENCIDA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED, mutantes e suíte | onde: app/colaboradores/views.py:570

Troca aplicada. Os quatro hashes resultantes coincidem com o anexo, inclusive o da fixture com CPF mascarado. Concordo com todas as linhas. [nao verificado]

**Decisões implementadas**

- Q-1 — Contexto da ficha recebe `pautas_do_colab(colaborador)`. `app/colaboradores/views.py:570`
- Q-2 — Três entradas retiradas da quarentena, cabeçalho preservado. `app/core/testes_em_quarentena.txt:1`
- Q-3 — Relógio do `EsmerilTest` congelado no instante acordado. `app/ponto/tests/test_esmeril_espelho.py:20`
- Q-4 — Teste exige a presença da pauta própria e a ausência da alheia. `app/pautas/tests/test_pauta_do_dia.py:51-57`

**Teto** — produto **2/3**, testes **5/15**, conforme `git diff --numstat HEAD`. [nao verificado]

**RED e mutantes**

- Retirar a entrega do contexto deve derrubar a conferência da pauta própria.
- Retirar o filtro por colaborador em `app/pautas/services.py:495` deve derrubar o `assertNotIn` em `app/pautas/tests/test_pauta_do_dia.py:57`.

**Quem passa a ler:** usuários autenticados com `ver_cadastro` passam a visualizar o texto das pautas da pessoa cuja ficha abriram. `app/colaboradores/views.py:558-570`, `app/templates/colaboradores/detalhe.html:84`.

Diff conferido, sem commit. Suíte, RED e mutantes aguardam certificação pelo Code. [nao verificado] [nao verificado]

## 01/01 20:21 · sessao 6df40004e2de · O280 · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar suíte e mutantes | onde: app/ponto/tests/test_v3_ajustes_semanais.py:75

Troca aplicada literalmente. Os dois hashes dos arquivos resultantes coincidem com o anexo `x_1_troca.patch`. Concordo com as cinco linhas. [nao verificado]

**E-1 — Semana** (`app/ponto/tests/test_v3_ajustes_semanais.py:75-77`)

- Quatro dias × 504 = 2.016 minutos.
- Sexta-feira = 204 + 301 = 505 minutos.
- Com a redução noturna, o total semanal é 2.521 + 1/7 minutos.
- Excedente sobre 2.520 = 8/7 minuto, em um único trecho.

**Mutante `x3_laco_sem_a_conta`** — substituir a guarda de `sobra(falta,minimo=1e-7)` pela comparação literal com zero produziria um segundo trecho residual. A conferência receberia `[8,0]` em vez de `[8]`. (`app/ponto/calculador/ajustes_semanais.py:87-96`)

**E-2 — Dia** (`app/ponto/tests/test_v3_lavratura_dia.py:154-155`)

- Carga = 479,99 minutos.
- Trabalho = 480,01 minutos.
- Excesso = 0,02 minuto = 1,2 segundo.
- Tolerado = −0,6 segundo. Resto = −0,6 segundo.
- As parcelas juntas atingem 1,2 segundo e são preservadas. O resto isolado fica abaixo de um segundo.

**Mutante `y8_identidade_literal`** — substituir `sobra(resto) < 0` por `resto < 0` produziria indevidamente a causa de identidade, derrubando a última conferência. (`app/ponto/calculador/lavratura_dia.py:90-104`)

**Contagem medida pelo Git**

| Recorte | Produto | Teste | [nao verificado]
|---|---:|---:|
| Esta volta | 0/0 | 5/5 |
| Acumulado contra `5617772a98` | 16/20 | 43/45 |

Maior linha acrescentada: 134 colunas. `git diff --check` limpo. Sintaxe conferida em memória nos dois arquivos alterados.

Suíte e morte efetiva dos dois mutantes: [nao verificado]. Certificação a cargo da sessão. Diff entregue na cópia, sem commit. [nao verificado]

## 01/01 20:20 · sessao 6fb9ff866aa3 · QUARENTENA-VENCIDA · construtor · origem=Code

RESUMO: achado | proximo: conferir os arquivos e aplicar a troca | onde: app/colaboradores/views.py:566

A alteração ainda não foi aplicada. A conferência na cópia está [nao verificado]. [nao verificado]

## 01/01 19:33 · sessao 2da5c63c7c6a · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: nenhuma obra independente; medir os resíduos pelas donas existentes | onde: app/docs/BACKLOG.md:2627-2695

**Conferência:** as 22 entradas correspondem às linhas do anexo menos um na cópia. `x_1_linhas.md` estava ausente, portanto usei o anexo incorporado à mensagem. A identidade do commit por Git ficou [nao verificado]. [nao verificado]

**Regra comum:** menos de 10 pessoas sem dinheiro exportado errado leva à saída existente. Dependência de juiz leva à dona. Teto desta entrada: zero voltas de construção independente. Motor, exportadas, escala, vínculo e migrations exigem autorização própria. CLAUDE.md:193-195,255-283.

### Sondas de leitura para 12/2026 e 01/2027

Todas as sondas abaixo são propostas, sem execução. Resultado atual [nao medido]. Convenções:

- Para cada `(m,a)` em `[(12,2026),(1,2027)]`, usar `janela_fechamento(m,a,empresa)`, limitando os fatos ao dia da leitura. Janeiro está incompleto. app/ponto/janelas.py:66-78.
- `N(S) = (len({c for c,d in S}), len(set(S)))`, contando pessoas e dias-pessoa. `P` = `PerguntaDisputa`. `Pm` = perguntas com `conversa=False` e `data_evento` dentro da competência da empresa do colaborador. app/chamados/models.py:3037-3077.
- Nas sondas sobre `Pm`, contar `N({(p.colaborador_id,p.data_evento) ...})`. Separar registros sem dia ou sem testemunha. app/chamados/juizes.py:373-378.

### Leitura das 22 entradas

**2628 — E3-CADASTRO-ADMIN.** Lista viva. Em 11/11, P=8, X3=16, além dos três cadastros citados. A parcial sem período já vai à lista, o desligado não retém e a vigência impossível tem validador próprio. Erro estrutural atual [nao verificado]. L-099. app/ponto/services/cartorio.py:428-459, app/folha/export.py:1427-1464, app/colaboradores/services/vinculo.py:656-674.

- Sonda P: para cada colaborador, `cobertura_ausencia_periodo(c,ini,fim,para='folha').items()`, filtrar `cobre_parte_do_dia(a) and periodo_da_parcial_no_dia(a,[])=='sem_periodo'`. X3: dias retidos de `dias_que_seguram`, tarefa `fio=='nada'` e `InsumosDoDono.dono(d)=='CADASTRO'`. Desligados: `informativo_rescisao`. Vigências: `vigencias_impossiveis()` e células cuja `escala_geradora_id` consta na resposta. TESTE12X36: `escala_geradora__tipo_escala__codigo='TESTE12X36'`, literal do código [nao verificado]. app/ponto/turnos.py:2807,2838,3001, app/chamados/services/tarefa_do_dia.py:1317, app/ponto/management/commands/e6_oraculo.py:195, app/escala/models.py:1130,1979.

**2630 — E3-COL962-C6-X-LAMPADA.** Registro vivo. Em 25/10, uma pergunta de intervalo permanecia viva com quatro marcos acesos, classificada depois como BATIDA. Horário [nao verificado]. Hoje C6 ainda pode manter pergunta sem materialização quando o dia acusa. Medir pelo juiz, sem mudar a lâmpada. app/docs/RELATO-ARQUIVO.md:46947-46953, app/chamados/juizes.py:1668-1689. Sonda `p in Pm` com `pergunta_viva(p)` e `fato_do_marco_no_espelho(p) is True`, estratificando respondidas e mudas pela L-130. Cruza a família C6 registrada em app/core/juizes.py:302.

**2635 — E4-ESCRITORES.** E4a pousou em 09/11 e E4d em 29/11. A porta de registro e a comparação ato/coluna existem. Os 16 escritores históricos não demonstram 16 erros atuais. app/docs/BACKLOG.md:2634,850, app/chamados/models.py:5123-5153,5330. Sonda `Pm` com `DecisaoPergunta.divergencia_ato_x_coluna(p,DecisaoPergunta.marco_do_estoque())`, separar `novo is True` de indeterminado. Vigia existente, também arquivo do livro dos toques, `app/chamados/management/commands/vigiar_fio_morto.py:239-253`.

**2639 — A03.** Reabrir administrativamente ainda altera a disputa sem fato próprio da reabertura. A exceção declarada continua. app/chamados/models.py:2645-2696. Sonda `Pm.filter(disputa__reaberturas_admin__gt=0)` mede exposição, não a data exata da reabertura. Caso danoso [nao verificado]. app/chamados/models.py:2013.

**2641 — A06.** Duplicata continua pela porta de identidade com projeção. app/chamados/services/fio.py:2204-2222, app/chamados/models.py:3975-4008. Sonda `Pm.filter(via_resolucao__in=P.VIAS_DE_IDENTIDADE)`. Caso danoso e momento histórico [nao verificado].

**2642 — A17.** Pendência técnica ainda usa `pendencia_admin` e `recusa_motivo`. app/chamados/services/materializacao.py:1599-1605. Sonda `Pm.exclude(pendencia_admin='')`. Impacto e divergência em produção [nao verificado].

**2643 — A18.** Recusa técnica ainda tem carimbo e nota, sem fato específico. app/chamados/services/materializacao.py:1959-2006. Sonda `Pm.exclude(recusa_motivo='')`, discriminando as recusas técnicas pela porta. Histórico sobrescrito e alcance exato [nao verificado].

**2644 — A20.** Achado de código: conferência antiga pode liberar um par que mudou. A regra exige validade apenas para o par conferido, LU-08. app/docs/CORTES.md:906, app/chamados/services/validacao.py:1180-1199, app/chamados/services/materializacao.py:2214-2220. Sonda: para `Pm.filter(data_conferida_em__isnull=False)`, comparar o par de `fio.data_do_fato_de(p)` com o último `LogAuditoria.objects.filter(acao='conferir_data',modelo='PerguntaDisputa',objeto_id=p.pk)` pelos campos `valor_antes['data_turno']` e `valor_depois['data_evento']`. Sem trilha, indeterminado. app/core/models.py:349-370. Caso atual [nao medido].

- **Corte comum A03/A06/A17/A18/A20:** E4-EXPAND-CONTRACT de 09/11 mandava esperar E4d, que pousou em 29/11. Literal em CORTES [nao verificado], resumo em app/docs/PROMPTS.md:2034. Condição temporal cumprida. Eventual cura comprovada pertence à E4D, ainda com fatia em 01/01. app/docs/BACKLOG.md:850,1368. A alteração das ligações de registro também cruza a Pirâmide. app/core/juizes.py:2384-2385,2515-2518.

**2646 — E4B.** Pousou em 12/11. Restam itens 18–19, DIFF e ação nas exportadas no fim do programa. A sombra histórica deu 253→1 na comp 11 e 132→0 na comp 10. app/docs/BACKLOG.md:2645. Sonda existente: `censo_alcance(agora=agora)` mais `_complemento_classe_e(None,hoje)`, filtrar `x[3]` pela competência, `x[4]=='sem_porta'` e contar `N({(x[1],x[2])})`. A lista não cobre necessariamente todas as exportadas. DIFF integral [nao verificado]. app/chamados/services/vigia_fio.py:524-595, app/chamados/management/commands/backfill_fio_morto_e4b.py:241-284,408-446. APPLY espera `!`.

**2648 — FILA OPUS C14.** Credor pode recusar por outra pergunta guardada e limbo pode encaminhar ao DP sem exportada. Isso permanece implementado e testado, sem erro de lei comprovado. app/chamados/services/disputa_emissao.py:2113-2186, app/chamados/services/fecho_runtime.py:95-145, app/chamados/tests/test_e4b_c6_orm.py:110-145. Medida 19/12, comp 10: 1 pessoa/1 dia. Sonda `Pm` com `reabrir_credor_de_pergunta_viva(p,executar=False,pela_guarda=True)` retornando `recusa:credor_...`.

- Classe E ainda usa `data_evento` cru, inclusive possibilidade de conversa. Sonda complementar `P.objects.filter(conversa=True,data_evento__isnull=False)` submetida ao mesmo leitor, sem atribuir dia do fato. Selo AST continua sem conferir a identidade do chamado no argumento `ato`. Comentário C8 envelheceu de 987 para 1011. Dano funcional desses três achados [nao verificado]. app/chamados/management/commands/backfill_fio_morto_e4b.py:241-284, app/chamados/tests/e4b_c12_ast.py:249-258, app/ponto/services/cartorio.py:1011.

**2651 — BO-DISPUTA-SEM-PERGUNTA.** O atomic já engloba a emissão, mas permanece caminho que devolve disputa sem nenhuma pergunta. X: disputa aberta vazia. Y: recusa ou encerramento pelo agregado. Sete casos em 10/11 15h0x, horas individuais [nao verificado]. app/chamados/services/disputa_emissao.py:719-783, app/chamados/juizes.py:2915-2932. Sonda `DisputaSupervisao.objects.filter(fechada_em__isnull=True,perguntas__isnull=True,aberta_em__date__range=(ini,fim))`, filtrando `batida_fora_escala_grave in d.motivos`. Contar colaborador e dia local de abertura. Dia do fato nem sempre recuperável. app/chamados/models.py:1990-2009.

- Corte 14/11: c25 guardada, matriz e aval antes de nova volta. Soltura condicionada à RAIZ e dependências. **Autoriza a construção da F1 da RAIZ após conferir a matriz e cumprir F5, CADEIA e FERIADO?** app/docs/CORTES.md:921,923,978-983.

**2656 — BUG-PAR-FROTA.** Mãe fechada e par conjunto já implementado. Teste: turno 25/09, S01h e E02h de 26/09, grava ambas juntas. Passivo medido em 10/11 15h0x: 77 dias, 48 pessoas, 18 na comp 11. app/chamados/tests/test_bug_par_projetado.py:265-290, app/docs/BACKLOG.md:2655,2823. Sonda `Pm` de motivos `intervalo_saida/intervalo_volta`, pares por `sao_metades_irmas_do_intervalo(p,q)` com `DecisaoPergunta.composta(p).validada_em` preenchido e `pergunta_viva(q)` sem validação. app/chamados/services/materializacao.py:140-179. Fatia RAIZ F3/F4. Exportadas esperam `!`. app/docs/CORTES.md:929,939,1232.

**2659 — EM-DISPUTA.** Três derivações permanecem. X: disputa existe, resposta manda à lista vazia. Y: abrir perguntas quando a partição contém pendências. Ocorrências do APK 3.9.3 registradas em 15/11, número e horário individuais [nao verificado]. app/api/views_core.py:751-763, app/api/views.py:768-780,1360-1362,2570. Sonda `Batida.objects.filter(canal__in=('apk','pwa'),timestamp__date__range=(ini,fim))`, comparar `colaborador_em_disputa(b.colaborador)` com `bool(consulta_do_app(b.colaborador,agora=agora)['pendentes'])`, contar pessoa e `dia_do_turno_da_batida`. Mede desacordo atual, não a resposta histórica. app/ponto/models.py:26-54, app/chamados/services/pergunta_no_app.py:76-131. Cruza livro dos toques e ESMERIL-V2 em `app/api/views.py`. Corte sem construtor autônomo registrado em BACKLOG:2658, literal CORTES [nao verificado].

**2664 — DECLARADO-X-GRAVADO.** Cura parcial. Teste de 01/06/2026 declara E02:00 e espera uma E03:00. Hoje o ramo sem célula ainda substitui a hora declarada pela nominal. Regra para frente: respeitar declaração ou recusar marco oposto. app/chamados/tests/test_s139.py:37-66, app/chamados/services/materializacao.py:758-768, app/docs/PROMPTS.md:2175. Em 12/11 13:17: 152 com batida, 62 horas diferentes, 31 acima de 30 minutos, 52 pessoas. Passivo 11 encerrado. app/docs/BACKLOG.md:2663-2664.
- Sonda: `Batida.objects.filter(pergunta_origem__motivo__in=('intervalo_saida','intervalo_volta'),retratada_em__isnull=True)` com pergunta em `Pm` e `divergencia_declarado_x_gravado(p,b.timestamp,b.tipo)` não vazio. Para novos plantios, `_ts_tipo_do_plantio(p.disputa,p,[],pendencia=[])` e o mesmo comparador. Separar sem célula, recusas e delta no dia do turno. app/chamados/services/materializacao.py:689-790,820-843. FATIA RAIA-INTERVALO, arquivo comum `materializacao.py` com RAIZ/BUG-PAR. app/docs/BACKLOG.md:2946,2984.

**2671 — FOLHA-ESTRATIFICA.** Encerrada 18/12 08h0x. 165 pessoas: 161 comp 10, quatro comp 12. Causas: 133 caudas, oito dobras, 11 L-097 e 17 resíduos encaminhados conforme registro. app/docs/BACKLOG.md:2670, app/docs/CORTES.md:1045. Sonda atual: para `universo_da_competencia(m,a,e.pk)`, ler `dias_fora_do_dia_pago(c,m,a,*janela_fechamento(m,a,e))`, contar `(x['colab'],x['dia'])` e somar `60*(x['espelho_h']-x['dia_pago_h'])`. Separar motivos sem medição. app/folha/porta_export.py:26-129. Reconstruir os 17 históricos está proibido.

**2684 — TEXTO TÉCNICO RETRATO.** Ainda existe. Se faltar uma foto, X: instrução `manage.py` ao administrador. Y: aviso administrativo. Em 17/12, zero de oito recortes sem foto. app/templates/folha/_retrato_lista.html:17-20, app/docs/BACKLOG.md:2683. Caso atual [nao verificado]. Sonda Qfoto abaixo. Corte de retrato trata o texto antigo separadamente. app/docs/CORTES.md:4329.

**2685 — DIFF SOMBRA SEM AÇÃO.** Instrumento ainda omite `acao`; produto possui leitura da ação. Dano [nao verificado]. app/chamados/management/commands/diff_e3_sombra.py:46-69, app/chamados/services/tarefa_do_dia.py:1238-1262. Sonda: células na competência, contar as que têm `porta_da_tarefa(tarefa_do_dia(c.colaborador,c.data,agora)).get('acao')` preenchida. Mede omissão do instrumento, sem exigir mudança de juiz.

**2686 — RETRATOS ORFÃOS.** Função ainda existe, com zero chamador de produção no censo estático. A L-111 manda retirar função e testes. Já consta em ESMERIL-7-ACHADOS. app/folha/retrato_folha.py:1747-1753, app/folha/tests/test_frescor_do_retrato.py:125-156, app/docs/LEIS.md:139, app/docs/BACKLOG.md:1943. Sonda é censo de chamadores, inaplicável a pessoas/dias. Execução em produção [nao medido].

**2689 — TODAS USA JANELA DA PRIMEIRA.** Ainda possível. Exemplo condicional: 10/12 às 09h, cortes 21 e 2, a primeira empresa indica 12 e a segunda 01. X: tela usa 12 nas duas. Y: janela de cada empresa. app/folha/views_retrato.py:155-208, app/docs/LEIS.md:125. Medida 17/12: quatro empresas, zero dias divergentes em 365. Sonda: para cada empresa visível e dia da sua competência, `janela_atual(d,e)[1]!=janela_atual(d,E[0])[1]`, contar pares de `CelulaDia.objects.filter(colaborador__empresa=e,data=d)`. Caso real atual [nao verificado].

**2690 — FRESCOR SOME.** Ainda possível. Se houver três fotos frescas em quatro empresas, X: atualizado. Y: nomear a falta da quarta. app/folha/views_retrato.py:224-229, app/templates/folha/_retrato_barra.html:23. Medida 17/12: zero empresa sem retrato. Sonda Qfoto, alcance efetivo da tela [nao verificado].

- **Qfoto:** `E=list(empresas_visiveis())`, `falta=[e for e in E if not RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).exists()]`. Para essas empresas contar `N` dos pares de `CelulaDia.objects.filter(colaborador__empresa=e,data__range=janela_fechamento(m,a,e)).values_list('colaborador_id','data')`. Exposição potencial, não visitas à página. app/folha/models.py:450-466, app/escala/models.py:1979-1985.

**2691 — EMPRESA OCULTA.** Divergência de escopo permanece no código. A autorização e o universo do seletor devem concordar. Acesso indevido efetivo [nao verificado]. Em 17/12, três empresas excluídas, zero preferências e retratos. Nova medida registrada em 31/12: zero pessoas/preferências. app/folha/views_retrato.py:155-177,304-315, app/colaboradores/queries.py:83-92, app/docs/BACKLOG.md:3595. Sonda defensiva: agregar pessoas e datas gravadas nas linhas de `RetratoFolha` das empresas fora de `empresas_visiveis()`, por `mes,ano`, e contar preferências correspondentes em `PreferenciaUI.dados`. app/folha/models.py:404-466, app/colaboradores/models.py:198-203.

**2696 — L2-BACKFILL.** Retirado em 15/11 19h3x até o corte JUIZ-RESPONDIDA, já ocorrido pela L-130. Backfill específico continua ausente e juiz ainda lê trilha auditada. app/docs/BACKLOG.md:2695, app/docs/CORTES.md:927, app/docs/LEIS.md:153, app/chamados/juizes.py:321,771-774. Sonda `Pm.filter(pk__in=LogAuditoria.objects.filter(acao='retratar_pergunta_obsoleta',modelo='PerguntaDisputa').values('objeto_id'),materializada_em__isnull=False).exclude(decisoes__ato=DecisaoPergunta.RETRATACAO)`. Os atos de outro motivo ficam indeterminados. [nao medido]. APPLY espera `!`.

### Fecho

| Linha anexo | Item | Saída | Motivo | Fonte |
|---:|---|---|---|---|
| 2628 | Cadastro | LISTA AO DP | Cadastro e vigência têm portas próprias | LEIS.md:124 |
| 2630 | C6/lâmpada | LISTA AO DP | Um caso classificado como BATIDA | RELATO-ARQUIVO.md:46953 |
| 2635 | Escritores | JA FAZ | Registro e vigia de divergência existentes | chamados/models.py:5123 |
| 2639 | A03 | FECHAR | Exceção declarada sem dano medido | chamados/models.py:2661 |
| 2641 | A06 | FECHAR | Exceção de identidade sem dano medido | chamados/models.py:3975 |
| 2642 | A17 | FECHAR | Pendência técnica sem alcance medido | materializacao.py:1599 |
| 2643 | A18 | FECHAR | Recusa técnica sem alcance medido | materializacao.py:1959 |
| 2644 | A20 | FECHAR | Defeito potencial, medir antes de fatia E4D | CORTES.md:906 |
| 2646 | E4B 18–19 | ESPERA ! | Exportadas reservadas ao fim do programa | BACKLOG.md:2645 |
| 2648 | Credor/limbo | LISTA AO DP | Porta existente e alcance medido pequeno | fecho_runtime.py:95 |
| 2648 | Classe E, AST, comentário | FECHAR | Limitações instrumentais sem dano comprovado | backfill_fio_morto_e4b.py:241 |
| 2651 | Disputa vazia | ESPERA PALAVRA | Matriz e aval da RAIZ pendentes | CORTES.md:921 |
| 2656 | Frota | FATIA DE RAIZ-DA-DISPUTA | Par já atômico, passivo na dona | BACKLOG.md:2655 |
| 2659 | Em disputa | FATIA DE RAIZ-DA-DISPUTA | Três derivações, arquivo comum com ESMERIL | BACKLOG.md:2658 |
| 2664 | Declarado/gravado | FATIA DE RAIA-INTERVALO | Medir ramo residual sem célula | materializacao.py:758 |
| 2671 | Estratificação | LISTA AO DP | Encerrada com 17 resíduos históricos | BACKLOG.md:2670 |
| 2684 | Texto técnico | FECHAR | Zero recorte atingido | BACKLOG.md:2683 |
| 2685 | DIFF | FECHAR | Omissão instrumental sem dano provado | diff_e3_sombra.py:57 |
| 2686 | Órfão | FATIA DE ESMERIL-7-ACHADOS | Remoção já atribuída pela L-111 | BACKLOG.md:1943 |
| 2689 | Janela | FECHAR | Zero divergência medida | BACKLOG.md:2688 |
| 2690 | Frescor | FECHAR | Zero empresa sem foto | BACKLOG.md:2689 |
| 2691 | Escopo | FECHAR | Registro posterior sem alcance real | BACKLOG.md:3595 |
| 2696 | L2 | FECHAR | Corte cumprido, dano atual sem prova | BACKLOG.md:2695 |

**Nenhuma obra independente abre.** As três telas de empresa ficam fechadas pela medida disponível. As fatias seguem nas respectivas donas, sem teto novo concedido nesta leitura. CLAUDE.md:265-283. Nenhum pedido de construtor emitido.

## 01/01 19:31 · sessao 7e7e9ee1df3b · ENTRADA-LOTE60-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2563

**Convenções.** As referências abaixo partem de `app/`, exceto CLAUDE.md. Numeração da tabela conforme o anexo. Na cópia, todas as 20 linhas estão uma posição antes. O anexo não existe como arquivo separado. Hash Git [nao verificado].
**Régua:** CLAUDE.md:193-195,255-283; docs/CORTES.md:1208. Teto independente de zero voltas para JA FAZ, FECHAR, LISTA AO DP e saldos de obras existentes. Motor v2, gravado exportado, dados de escala ou vínculo e migration exigem autorização. Exemplos hipotéticos abaixo são contraprovas de código, sem atribuí-los à produção.

**Consultas B, somente leitura, propostas para 12/2026 e 01/2027.** Para cada competência `(m,a)`, `C(S)=(len({c for c,d in S}),len(set(S)))` conta pessoas e dias-pessoa distintos. Usar janela `J=janela_competencia(empresa,m,a)`, conforme folha/export.py:51-55. Nenhuma consulta executada. Onde faltar histórico, a sonda mede exposição.
- **B1 — Foto:** `MetricaSnapshot.objects.filter(chave=chave_do_carimbo(m,a),escopo='empresa',valor=0)`. Para cada `s`, exigir pedido correspondente concluído, mesma tentativa, empresa e `data_ref`, e `not _carimbo_contou_he(s)`. Aplicar `C` à união de `DiaPago.objects.filter(colaborador__empresa_id=s.escopo_id,mes=m,ano=a,tipo='dia',versao='motor',lavrado_em__gt=s.calculado_em,lavrado_em__date=s.data_ref).values_list('colaborador_id','data')`. Mede última lavra posterior, não alteração de valor. Fotos sobrescritas são irrecuperáveis. inteligencia/models.py:81-106; ponto/models.py:320-328,393; folha/porta_export.py:793-830,1377-1417.
- **B2 — Empresa:** para cada empresa ativa, `classificar_export(e,m,a)`; para cada item `status='entra'` ou `motivo='he_sem_decisao'`, obter `Colaborador` pelo `colaborador_id`, chamar `divergencia(c,m,a,_coletar_dados_espelho_mes(c,m,a,agora=instante)['resumo'])`. Contar distintos por empresa e comparar com total global. Dias de divergência de rubrica mensal [nao verificado]. relatorios/management/commands/cartao_x_txt_divergentes.py:51-76; relatorios/cartao_pela_celula.py:213-277.
- **B3 — Pedidos:** `S=MetricaSnapshot.objects.filter(escopo='empresa',chave=chave_do_pedido(m,a))`. Aplicar os filtros da tabela e contar distintos `(escopo_id,data_ref)`. O registro não possui pessoa nem dia trabalhado. inteligencia/models.py:87-106; folha/porta_export.py:1115-1125.
- **B4 — Intermitente:** em `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',horas_trabalhadas__gt=0)`, selecionar `p` quando `ec=vinculo_do_dia_carregado(p.colaborador_id,p.data)` existe, `intermitente_do_tipo(ec.tipo_escala)` e `p.data in feriados_do_colab(p.colaborador,p.data,p.data)`. Aplicar `C` aos pares, subdividindo por `horas_extras_100>0` ou `horas_extras_100_feriado>0`. Repetir para `versao='oraculo'`. Cobertura ausente à parte. ponto/models.py:319-336; escala/alimentacao.py:309-338; core/feriados.py:135; ponto/calculador/regras.py:386.
- **B5 — Justificativa:** em `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor')` selecionar dias com `Justificativa.objects.filter(colaborador_id=p.colaborador_id,data_turno=p.data,status='aprovada',tipo='esqueci_saida',saida_informada__isnull=True).exists()`, `0<p.minutos_realizados<p.minutos_previstos` e `p.minutos_abonados<p.minutos_previstos-p.minutos_realizados`. Aplicar `C` e somar diferença. Sonda candidata, verificar cobertura pelo juiz e ausências sobrepostas. ponto/models.py:120-169,319-363; docs/CORTES.md:922.
- **B6 — Férias:** `LogAuditoria.objects.filter(modelo='AgendamentoFerias',valor_depois__status='cancelado')`; obter pessoa por `AgendamentoFerias.objects.get(pk=x.objeto_id).periodo_aquisitivo.colaborador_id`. Contar datas de `valor_antes['data_inicio']` a `['data_fim']` dentro de J; para trilha errada selecionar diferença `valor_antes['dias_concedidos_periodo']-valor_depois['dias_concedidos_periodo'] != valor_antes['dias']`. Corridas sem trilha não são mensuráveis. core/models.py:349-371; ferias/models.py:121-134,311-331; ferias/views.py:393-418.
- **B7 — Motor/oráculo:** `D=DiaPago.objects.filter(mes=m,ano=a,tipo='dia')`; construir `M` e `O` por `(colaborador_id,data)` com `versao='motor'` e `'oraculo'`. Aplicar `C` à interseção com `abs(M[k].horas_extras_100_noturna-O[k].horas_extras_100_noturna)>0.02`; cobertura em `M.keys()-O.keys()`. ponto/models.py:319-363.
- **B8 — Geometria:** para cada `c` de `universo_da_competencia(m,a)`, obter `R=autoridade_do_periodo(c,*J,competencia=(a,m)).resultado`. Por período `p`, usar `_dia_de(p,R.dia_da_jornada)` e contar pares distintos pelos predicados da tabela. Testemunhas reais `dias_fora_do_dia_pago` e `he_acima_do_teto_por_dia`. ponto/services/fechamento.py:511; ponto/services/espelho.py:1057; folha/porta_export.py:26,321-374.
- **B9 — Fio/repasse:** `q=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=J)`. Aplicar `C` a `q.filter(pk__in=perguntas_com_destino_de_outro_colaborador()['pks']).values_list('colaborador_id','data_evento')` e às divergências com dono da disputa ou chamado pai (`F('disputa__colaborador_id')`, `F('disputa__chamado__colaborador_id')`). Deadlock revertido não deixa trilha garantida. Sonda de custo por pessoa com `fecho_do_repasse(c,orfaos_para_perguntar(c))`, contando SELECT e tempo. chamados/models.py:3037-3061; chamados/services/fio.py:914,1871-1892; chamados/services/disputa_emissao.py:1059-1105.
- **B10 — Leitores:** `diff_e3_sombra --colab PK --inicio INI --fim FIM --agora 2027-01-01T12:00:00-03:00`, por pessoa do universo de cada empresa, J. Somar `todos.diferentes` e contar pessoas com resultado positivo. Comando já protege leitura. chamados/management/commands/diff_e3_sombra.py:30-42,95-167.
- **B11 — Cadastro:** `ids=set(Empresa.objects.filter(em_rollout=True).values_list('pk',flat=True)) ^ set(EMPRESAS)`; aplicar `C` a `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador__empresa_id__in=ids).values_list('colaborador_id','data')`. Exposição à divergência cadastral. colaboradores/models.py:45,323; ponto/models.py:320-328; config/crons.py:17.

| BACKLOG | Item | Saída | Motivo | Leitura, exemplo A, medida B e arquivo:linha |
|---|---|---|---|---|
| 2564 | Foto | ESPERA PALAVRA | Foto continua válida depois de mudança. | Vivo. Exemplo hipotético 19/12 06h foto zero, 10h muda um dia, 11h PRONTA; deveria conferir novamente. B1; sombra 19/12, 8/609 pessoas, 185 dias, valor [nao medido]. Teto proposto 1. CORTES:952,954 exige aval próprio; BACKLOG:2563,2565 manda apenas leitura. **Autoriza invalidar a foto após mudança posterior?** folha/porta_export.py:1377-1417. |
| 2566 | 1/2 tela | JA FAZ | Retorno preserva empresa e competência. | Pousada 21/12; folha/views.py:184-205. Impacto individual [nao medido]; B3. BACKLOG:2565. |
| 2566 | 2/2 cron | JA FAZ | Mede também competência anterior. | Cron considera anterior sem TXT vigente; relatorios/management/commands/selo_leitores_no_mesmo_numero.py:79-95; ponto/services/he_pendente_lavrado.py:330-346. Teto original 2, docs/CORTES.md:1303-1311. B2. |
| 2566 | HE | JA FAZ | Retém pessoa conforme decisão humana. | Porta e geração individual por HE, folha/porta_export.py:1411-1455; folha/views.py:306-332; L-097, docs/LEIS.md:117. B2. |
| 2566 | Regravação | JA FAZ | Pouso cumprido, clique conservado. | 22/12 19h43, 12 portas prontas, um divergente col171; seis pessoas regravadas na 11 às 17h32. B2. docs/BACKLOG.md:2565; docs/CORTES.md:1522-1530. |
| 2566 | OITO / divergência real | ESPERA PALAVRA | Corte devolveu a retenção individual ao chat. | Oito pessoas na 01 antes; uma após regravação. F4 encerrou sem construir. B2, dias [nao medido]. docs/CORTES.md:1394-1401,1522-1530. **Autoriza reter apenas a pessoa por divergência real nas competências abertas?** |
| 2566 | Polling, swap, retidos | FATIA DE PORTA | Saldo já tem dona. | Fora do p8r; [nao medido], B3. Apetite original 2, consumidas 7; nova volta só por teto autorizado. docs/BACKLOG.md:2565; docs/CORTES.md:1208. |
| 2566 | Corrida do estado | FATIA DE DIA | Saldo expressamente atribuído à DIA. | Leitura de pedido e carimbo em consultas distintas; ocorrência [nao verificado], B3. Arquivo comum folha/porta_export.py:1391-1417; docs/BACKLOG.md:2565. |
| 2566 | F1 redirect | FATIA DE ESMERIL | Saldo já registrado para ESMERIL. | Duplicação de mensagem sem produtor HTMX no caso original; impacto [nao medido], B3 não mede toast. docs/BACKLOG.md:2565. Arquivo comum atual [nao verificado]. |
| 2566 | Empresa emitente | ESPERA PALAVRA | Contador global acusa pendência de outra empresa. | Ainda erra: 29/12 06h50, comp10 emp1/4 recebem 54 da emp2/3, deveriam receber zero destas. B2. Corte 29/12 mantém 10, paga à mão; registra sem vez. **Autoriza restringir o contador à empresa emitente nas abertas?** folha/porta_export.py:698-704; docs/CORTES.md:3768. |
| 2570 | Feriado intermitente | JA FAZ | Caminho mensal injeta calendário vazio. | Teste 21/04/26 07–19h: 12h normais, HE100/dobra zero; caminho mensal v3 idem. Avulso com calendário injetado ainda dobra, relevante à O280. Produção [nao medido], B4. ponto/tests/test_s6_intermitente_feriado.py:54-56,123-137; ponto/calculador/alimentacao.py:652-656; ponto/calculador/regras.py:903-917. |
| 2571 | Parâmetro dobra | FECHAR | Parâmetro entregue, efeito neutralizado. | `get_motor` entrega flag, intermitente esvazia feriados. Não há dinheiro errado demonstrado; B4. Tocar v2 exigiria !. ponto/motor_calculo_v2.py:4074-4077,4188-4199. |
| 2572 | (1) Prosa motor | FECHAR | Exceção documental sem efeito financeiro provado. | Docstring não explicita vazio deliberado. Cálculo correto no teste S6; B4. Motor intocado sem !. ponto/motor_calculo_v2.py:1087-1098; docs/BACKLOG.md:2571. |
| 2572 | (2) Prosa contrato | JA FAZ | Contrato já descreve intermitente. | Menção antiga a S6 pendente desapareceu. B4; dano inexistente no dado fornecido. core/contrato_feriado.py:31-39. |
| 2575 | v6 (3) Suporte | FECHAR | Repetição de aviso sem dano provado. | Hipótese 02/01 09h, uma divergência, duas frases de suporte em vez de uma. B3 `detalhe__resultado='divergente'`; pessoas/dias [nao medido]. folha/porta_export.py:879-880,938-943. |
| 2575 | v6 (4) Parse | FECHAR | Entrada normal grava ISO válido. | Hipótese 01/01 09h, pedido corrompido, ValueError em vez de FALHOU. B3, testar parse de `detalhe['pedido_em']`; ocorrência [nao verificado]. relatorios/management/commands/selo_leitores_no_mesmo_numero.py:208-225; folha/porta_export.py:1115-1121. |
| 2575 | v6 (5) Prazo | JA FAZ | Prazo agora tem constante comum. | 09h00 + 300s permitido; 09h05min01s vencido. B3. folha/porta_export.py:931,1333-1337; relatorios/management/commands/selo_leitores_no_mesmo_numero.py:208-210. |
| 2575 | v6 (6) | FECHAR | Enunciado original não consta do dado. | Trecho atual verificável em folha/porta_export.py:1368-1375. Erro, horário e número [nao verificado]; B3. |
| 2575 | v6 (7) | FECHAR | Não há dano demonstrado para o achado. | Trechos atuais folha/porta_export.py:1229-1235,1423-1427. Enunciado original [nao verificado]; B3. Corrida nomeada segue DIA. |
| 2575 | v6 (8) Botão | JA FAZ | Texto e botão dizem Gerar TXT. | Caminho atual folha/porta_export.py:940; templates/folha/index.html:132-135. B3; impacto [nao medido]. |
| 2575 | v7 2(a)-(c) Rótulos | JA FAZ | SEM VEREDITO já tem rótulo próprio. | relatorios/management/commands/selo_leitores_no_mesmo_numero.py:195-205,400-408. Correspondência individual das letras [nao verificado]. B3. |
| 2575 | v7 RC | FECHAR | RC zero não certifica resultado verde. | Dois resultados textuais com RC zero. Consumidor errado [nao verificado]; B3. docs/CORTES.md:952; relatorios/management/commands/selo_leitores_no_mesmo_numero.py:400-408. |
| 2575 | v7 c3 | FECHAR | Falta de log sem ocorrência comprovada. | CAS perdido pode resultar sem registro. B3; contagem histórica por tentativa [nao verificado]. folha/porta_export.py:1083-1094; relatorios/management/commands/selo_leitores_no_mesmo_numero.py:220-225. |
| 2576 | Vigia | FECHAR | Linha envenenada registrada como inalcançável. | Hipótese 01/01 08h, dois pedidos, primeiro com PID inválido impede vigiar segundo. B3 selecionar estados pedido/em_curso e aplicar `tentativa_morta` com captura de exceção por linha. [nao medido]. folha/porta_export.py:1028,1323-1363; docs/BACKLOG.md:2575. |
| 2577 | Dois criadores | FECHAR | Unicidade e trava protegem linha concorrente. | Dois criadores atuais; hipótese 01/01 08h, dois pedidos, uma linha como esperado. B3 agrupar chave, escopo_id, data_ref e contar duplicatas; constraint impede. inteligencia/models.py:103-105; folha/porta_export.py:1117-1125,1167-1204. |
| 2578 | Relógio | FECHAR | Borda residual sem caso de produção. | Hipótese 31/12 23h59min59s, conflito resolve 01/01 e relê outro dia; deveria preservar o anterior. B3 comparar data local de `pedido_em` com `data_ref`. [nao medido]. L-073, docs/LEIS.md:102; folha/porta_export.py:1077-1078,1113-1124. |
| 2586 | Justificativa | LISTA AO DP | Entrada já fechada pelo impacto. | Ainda falta abono parcial. Hipótese 25/12 07–12h, previsto 660min, justificativa aprovada: abono zero em vez de 360min. Lei docs/CORTES.md:922. 23/12: 17 pessoas comp10, três comp11; col428 sem aprovação não prova defeito. B5, DIFF antes de qualquer cura, ! para motor. docs/CORTES.md:837; ponto/motor_calculo_v2.py:3072-3087; docs/BACKLOG.md:2585. |
| 2587 | (2) Recusa | FECHAR | Escritor julga status sob trava. | Regra repetida; sem erro comprovado. B6. ferias/models.py:309-350; ferias/services.py:636-708. |
| 2587 | (3) Concorrência | FECHAR | Trava e teste sequencial presentes. | Teste simultâneo em duas conexões [nao verificado]. B6; zero trilhas em 17/12, docs/BACKLOG.md:2586. ferias/test_cancelar_2x.py:104-127. |
| 2587 | (4) Foto | FECHAR | Trilha antiga possível, sem caso medido. | Hipótese 25/12 10h, janela muda de 10 para 12 dias antes da trava; saldo devolve 12, log diz 10. B6. ferias/views.py:393-418; docs/BACKLOG.md:2586. |
| 2587 | (5) Relógio | JA FAZ | Troca recebe relógio da borda. | ferias/services.py:711-751; ferias/views.py:542,744. B6, dano [nao medido]. |
| 2588 | Testemunha civil | JA FAZ | Usa dia julgado pela autoridade. | B8, predicado `localtime(p.entrada).date()!=d` mede exposição. folha/porta_export.py:97-108; L-085, docs/LEIS.md:119. |
| 2588 | Par >26h | FECHAR | Zero casos medidos na sombra. | Hipótese par 25/12 07h a 26/12 10h, 27h, proteção retorna zero noturno. B8 `p.saida-p.entrada>timedelta(hours=26)`. Medida 19/12 zero. ponto/motor_calculo_v2.py:89-95; docs/BACKLOG.md:2587. |
| 2588 | HE acima do teto | JA FAZ | Testemunha usa mapa do dia. | B8 pela função real; 19/12 zero. folha/porta_export.py:321-374,591-598. |
| 2588 | Janela/dobra, banco, DSR | JA FAZ | Agrupamento comercial passou ao dia julgado. | B8. ponto/motor_calculo_v2.py:3803-3809,3924-3935,3952-3982; dano residual [nao medido]. |
| 2588 | Espelho/PDF | JA FAZ | Resumo agrega pelo dia da jornada. | B8. ponto/services/espelho.py:84-87; docs/LEIS.md:119. |
| 2588 | Dobra 12x36 | LISTA AO DP | Regra variável pertence ao cadastro. | B4 adaptada ao vínculo 12x36 e feriado, conferir regra real da CCT. [nao medido]. core/regua_cct.py:507; ponto/motor_calculo_v2.py:4118,4188-4199; L-006. |
| 2588 | (1) Split efetivo | FATIA DE O280 | Pontas distintas ainda alimentam mesmo juiz. | Hipótese 25/12 20–23h brutas, efetivas até 22h, HE100=60min: fórmula bruta dá 60min noturnos, efetiva zero. Lei da ponta exige confirmação. 19/12 sombra 2/7/1 dias. B7/B8, comparar pontas efetivas/base. Arquivo comum ponto/calculador/alimentacao.py:111-133; v2:1146-1156 exige !. docs/CORTES.md:3934. |
| 2588 | (2) Períodos/dia | JA FAZ | Esmeril usa conjuntos de dias. | Dois pares de um dia contam um dia. B8 por `assinaturas_do_colab`; ponto/services/esmeril_espelho.py:200-223. |
| 2588 | (3) Dobra duplicada | JA FAZ | Método único chamado pelos motores. | ponto/motor_calculo_v2.py:2102-2125,3302,3567,3750,3836. B8. |
| 2588 | (4) Predicado período | JA FAZ | Calculador soma dobra já julgada. | ponto/calculador/periodo.py:817-819,881-892. Arquivo comum O280. B7. |
| 2588 | (5) Data UTC | JA FAZ | Usa o dia do mapa. | Exemplo entrada 25/12 22h local, UTC 26/12, atribuição ao dia julgado. B8. folha/porta_export.py:347-356; L-085. |
| 2588 | (6) Lavratura sem dono | FATIA DE O280 | Cobertura parcial continua sendo saldo lateral. | 184 erros/92 pessoas no dado antigo; 19/12 167/120/35 erros por competência 10/11/12. B7 mede falta de cobertura; causa por dia [nao verificado]. ponto/services/dia_pago.py:332-340; ponto/services/fechamento.py:1522-1569; docs/CORTES.md:3934. |
| 2588 | (7) HE100 noturna | FATIA DE O280 | Mesma causa do item 1. | 19/12, 6/9/1 dias; col865 12/10, 5,16h × 3,10h; col469 1h × 1,10h. Hora das batidas [nao verificado]. B7. **A ponta deve ser a efetiva/base?** ponto/calculador/alimentacao.py:111-133; ponto/motor_calculo_v2.py:1146-1156; L-110. |
| 2609 | A1 | JA FAZ | Derivação protegida pelos testes AST. | chamados/tests/test_e1_fila.py:74-139; chamados/models.py:3061. Acervo zero 08/11; B9. |
| 2609 | A2 | JA FAZ | Migração obtém conjunto antes da escrita. | chamados/services/fio.py:2922-2930,2969-2989. B9; acervo zero 08/11. |
| 2609 | A3 | JA FAZ | Repasse adquiriu fecho transitivo. | chamados/services/disputa_emissao.py:1059-1138,1182-1192. B9. |
| 2609 | f1/f2/f3 | FECHAR | Saldos de ordem sem ocorrência medida. | Fecho entra no repasse e declaração; extensão a outras portas segue 2617. B9. chamados/services/declaracao_texto.py:306-310; docs/BACKLOG.md:2608. |
| 2609 | f4 | FECHAR | Encaminhado ao rebase E2. | Resultado individual [nao verificado]; E2 pousada. B9/B10. docs/BACKLOG.md:2608,2620. |
| 2609 | f5 | JA FAZ | Relógio usa dia local compartilhado. | Hipótese 22/12 21h01 local, 23/12 00h01 UTC; dia local 22 correto. chamados/veredito_lavrado.py:95-134,286. B9. |
| 2609 | f7 | JA FAZ | Prosa atual descreve escritores reais. | chamados/services/fio.py:1464-1488. B9; efeito [nao medido]. |
| 2609 | P3/P6/P7(c) | JA FAZ | Casos e mutantes presentes na cópia. | chamados/tests/test_e1_fila.py:304-339,377-386; testes não executados. B9. |
| 2616 | Trava repasse | JA FAZ | Fecho inclui terminais e recusa crescimento. | Pousada 09/11, acervo residual zero. Fecho antes da primeira escrita, inclui pais e donos, limite 128. chamados/services/disputa_emissao.py:1059-1138,1190; docs/BACKLOG.md:2615. B9. |
| 2617 | Declaração | JA FAZ | Usa fecho do ato. | chamados/services/declaracao_texto.py:306-310,366,715. B9. |
| 2617 | Validar pergunta | FECHAR | Trava local e reconferência, sem dano provado. | chamados/services/validacao.py:760-765; chamados/services/materializacao.py:2402-2441. B9. |
| 2617 | Reabrir órfãs | JA FAZ | Porta antiga retirada do cron. | config/crons.py:953-956; L-111, docs/LEIS.md:139. B9. |
| 2617 | Disputa/S143 | FECHAR | Escopo local ainda existe, acervo zero. | chamados/models.py:2331-2365; chamados/signals.py:99-131. B9; deadlock real [nao verificado]. |
| 2617 | Fio | FECHAR | Fecho parcial e recusa de outro dono. | chamados/services/fio.py:1052,1321-1323,1523-1535,2452-2469. B9. |
| 2617 | Data evento | FECHAR | Trava própria sem ocorrência demonstrada. | chamados/services/fio.py:1693-1695. B9. |
| 2617 | `_gravar_estado` | FECHAR | Risco teórico, acervo zero. | Hipótese 22/12 10h, C1 travado antes de alcançar C2; pode recusar ou disputar ordem. B9. chamados/models.py:326-337,3276-3282. Corte estrutural docs/CORTES.md:877,1192; medida 09/11 zero, docs/BACKLOG.md:2616. |
| 2618 | B4 retorno/prosa | FECHAR | Retorno None pode acompanhar escrita. | Hipótese 22/12 10h, um órfão já ligado e um marco complementar gravado; retorna None. Dano [nao medido]. B9. chamados/services/disputa_emissao.py:1162,1222-1226,1248-1252. |
| 2618 | Custo | FECHAR | Volume máximo conhecido, lentidão não medida. | 09/11 máximo 1147 Ch/440 P. B9 com tempo e contagem de SELECT. docs/BACKLOG.md:2617; chamados/services/disputa_emissao.py:1059-1105. |
| 2618 | Docstri

[truncado em 20000 de 22304 caracteres]

## 01/01 19:31 · sessao 6d8b667b535e · - · - · origem=Ronald (tmux)

Conferidas as nove linhas do lote. Nenhum arquivo alterado.

- **2635 — JA FAZ**, ressalvados os fatos excepcionados. E4a pousada, E4d no ar em 29/11. Divergência entre ato e coluna tem juiz e vigia. `app/docs/BACKLOG.md:2634,850`, `app/chamados/models.py:5123`, `app/chamados/services/vigia_ato_x_coluna.py:13`.
- **2639, 2641–2644 — FECHAR entrada independente sem dano provado**. As exceções ainda existem; a espera pela E4d foi satisfeita. Falta medir os fatos próprios para justificar obra. `app/docs/PROMPTS.md:2034`, `app/docs/BACKLOG.md:850`, `app/chamados/models.py:2661,3975`, `app/chamados/services/materializacao.py:1603,1998`, `app/chamados/services/validacao.py:1180`.
- **2644 — A20**. O carimbo anterior pode liberar par novo. LU-08 exige conferir o par efetivo. A sonda compara o par atual de `fio.data_do_fato_de` com o registrado em `LogAuditoria.valor_antes['data_turno']` e `valor_depois['data_evento']`. `app/docs/CORTES.md:906`, `app/chamados/services/validacao.py:1192`, `app/chamados/services/materializacao.py:2220`, `app/core/models.py:349`. [nao medido] na produção.
- **2646 — ESPERA !**. Restam DIFF e autorização das exportadas no fim do programa. `app/docs/BACKLOG.md:2645`, `app/docs/LEIS.md:127`, `CLAUDE.md:193`.
- **2648 — LISTA AO DP** para credor/limbo; demais achados FECHAR sem dano demonstrado. Pauta está implementada e testada; citação 987 envelheceu, função está em 1011. `app/chamados/services/fecho_runtime.py:95`, `app/chamados/tests/test_e4b_c6_orm.py:130`, `app/ponto/services/cartorio.py:1011`. Comp10, 1 pessoa/dia, em 19/12. `app/docs/BACKLOG.md:2647`.
- **2696 — FECHAR entrada independente; APPLY ESPERA !**. A condição do corte L-130 já ocorreu. O backfill específico de RETRACAO obsoleta segue ausente, e o juiz ainda lê a trilha auditada. `app/docs/BACKLOG.md:2695`, `app/docs/CORTES.md:927`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:456`, `app/chamados/juizes.py:321`. Não há caso atual demonstrado.

As consultas detalhadas e referências dos modelos foram enviadas ao agente principal. Não identifiquei abertura independente respaldada por impacto atual.

## 01/01 19:30 · sessao 0b9d4b9044b2 · - · - · origem=Ronald (tmux)

- **2651 — ESPERA PALAVRA.** A criação já é atômica, mas retorna disputa vazia quando a geração omite perguntas e não registra identidade recusada (disputa_emissao.py:719–783). A S127 continua travando o chamado sem perguntas (juizes.py:2915–2932). O corte de 14/11 mantém c25 estacionada, incorpora a matriz na RAIZ e exige aval próprio (CORTES.md:921,923,978–979,983). Medida histórica de sete disputas em 10/11, 15h0x (BACKLOG.md:2650).
- **2656 — FATIA DA RAIZ F3/F4.** A gravação conjunta já funciona, inclusive rollback integral (validacao.py:663–710, materializacao.py:1638–1659,1780–1798). O teste de 25–26/09 grava S01:00 e E02:00 conjuntamente (test_bug_par_projetado.py:31–39,265–290). Frota de 77 dias/48 pessoas medida em 10/11. O passivo exportado depende de autorização; listas congeladas continuam preservadas (CORTES.md:929,939,1232). A mãe pousou e a frota foi absorvida (GRADE-MESTRA.md:792–794). [nao verificado]
- **2659 — FATIA DA RAIZ.** Os três critérios continuam distintos (api/views_core.py:751–763, api/views.py:768–780,1360–1362,2570). O juiz da lista é a partição das perguntas vivas (pergunta_no_app.py:76–88,119–131). Sonda histórica por canal e comportamento do APK [nao verificado]. Arquivo comum com ESMERIL e livro dos toques.
- **2664 — FATIA DA RAIA-INTERVALO, medir.** A declaração é respeitada quando há célula e não há marco oposto; sem célula, a hora nominal prevalece (materializacao.py:758–768). Teste de 01/06 declara E02:00 e espera uma E03:00 (test_s139.py:37,57,64–66). Regra para frente exige declaração ou recusa de marco oposto (PROMPTS.md:2175). Medição de novembro não prova alcance remanescente. Grade registra dependência e colisão em materializacao.py (GRADE-MESTRA.md:170–171); passivo de novembro separado e encerrado (BACKLOG.md:2664). Nenhuma obra independente liberada com a evidência disponível. [nao verificado]

## 01/01 19:30 · sessao 1e2346eab16b · - · - · origem=Ronald (tmux)

- 2671 — **LISTA AO DP / FECHAR entrada independente**. Corte encerrado em 18/12, 17 resíduos históricos. Proibido reconstruir histórico. `BACKLOG.md:2670`, `CORTES.md:1045`, `PROMPTS.md:3985`.
- 2684 — **FECHAR**. Texto técnico ainda existe. Zero de oito recortes atingidos em 17/12. `templates/folha/_retrato_lista.html:17-20`.
- 2685 — **FECHAR**. Limitação do instrumento confirmado, dano funcional [nao verificado]. `diff_e3_sombra.py:46-69`.
- 2686 — **FATIA DE ESMERIL-7-ACHADOS**. Função órfã e testes permanecem. Remoção pela L-111. `retrato_folha.py:1747-1753`, `BACKLOG.md:1943`, `LEIS.md:139`. [nao verificado]
- 2689 — **FECHAR**. Divergência possível entre cortes empresariais, zero dias medidos em 17/12. `views_retrato.py:155-192`.
- 2690 — **FECHAR**. Aviso omite recorte inexistente. Zero ocorrência medida em 17/12. `views_retrato.py:224-229`.
- 2691 — **FECHAR entrada independente**. Seleção mais ampla que conjunto visível. Nenhuma preferência ou retrato nas empresas excluídas segundo a medida de 17/12. `views_retrato.py:155-177`, `BACKLOG.md:3595`.

Sondas, limites e referências detalhadas enviados ao agente principal. Nenhuma obra independente demonstrada neste lote.

## 01/01 19:29 · sessao 0a7bdbaedcd9 · - · - · origem=Ronald (tmux)

- **2609** JA FAZ A1/A2/A3/f1/f3/f5/f7 e mutantes P3/P6/P7c. `models.py:3061`, `fio.py:2969-2989`, `disputa_emissao.py:1190`, `declaracao_texto.py:306-310`, `veredito_lavrado.py:95-134`, `fio.py:1464-1488`, `test_e1_fila.py:113-139,304-339`. Saldos f2/f4 e outros não provados, FECHAR, acervo 0 08/11 (`app/docs/BACKLOG.md:2608`). Exemplo hipotético 22/12 às 21:01 BRT, a expiração usa dia 22 corretamente embora UTC seja 23.
- **2616** JA FAZ. Fecho inclui terminais, donos cruzados, pais, perguntas antigas; trava e reconfere antes da escrita (`disputa_emissao.py:1059-1138,1190`; `models.py:3264-3368`). Pousou 09/11 (`BACKLOG.md:2615`). [nao verificado]
- **2617** Declaração e início/reabertura pelo fio já consomem fecho (`declaracao_texto.py:306-310`, `fio.py:1052,1321`). Reabrir órfãs enterradas saiu em 17/11 (`config/crons.py:953-956`, LEIS:139). Validar usa inventário específico (`validacao.py:760-765`, `materializacao.py:2402-2441`). Disputa/S143, fim do fio, data_evento e `_gravar_estado` ainda travam escopos locais (`models.py:2331-2365,326-337`, `disputa_emissao.py:2204-2208`, `fio.py:1323,1693-1695`). Novo destino de outro colaborador proibido (`fio.py:2452-2469`). Histórico N=0 em 09/11. FECHAR por ausência de dano. MAPA-TRAVAS analisou lotes de atendimento e saiu aviso DIFF 0/0 (`CORTES.md:1192`, `BACKLOG.md:2242`). Sem teto novo.
- **2618** FECHAR. Docstring `None (nada a converter)` não afirma literalmente sem escrita no código atual (`disputa_emissao.py:1162`), mas pode gravar complemento e retornar None (`:1222-1226,1248-1252`). Exemplo hipotético 22/12 10h, 1 pergunta irmã gravada e nenhum órfão novo convertido. Custo Ch máx.1147/P máx.440 em 09/11, SQL [nao medido]. Docstring de teste :8 histórica sem efeito funcional. [nao verificado]
- **2621** JA FAZ (`juizes.py:1119-1158`, `tarefa_do_dia.py:1301-1330`, CORTES:870-871, LEIS:94). Pousou 09/11, teto original 2, 4 voltas anotadas (`BACKLOG.md:2620`). [nao verificado]
- **2622** Absorvida 90f3fa66b (`BACKLOG.md:2621`). Itens 11 e 12 JA FAZ. Explicador sempre recebe agora e carga da disputa inteira (`fio.py:666-668,446-465,738-748`); todas_respondidas usa C6 e par carimbo/texto (`fio.py:252-277,762-764`). C17 só DIFF (`diff_e3_sombra.py:144`), demais funções continuam para fins distintos. C6 expressamente conservado CORTES:957; L129 LEIS:151 e L130:153. Cruza API e vigia (arquivo `api/views.py:2500`, serviço `vigia_fio.py:644`), livro toques/ESMERIL e PIRAMIDE se mexer inscrição `core/juizes.py:315`. Sem obra autônoma.
- **2624** Crédito ainda escolhe destino vivo, senão pai (`raiox.py:72-93,179-189`); âncora do fio sempre prefere destino (`fio.py:100-117`). Exemplo hipotético dia 22/12 09h, pergunta aponta Ch2 terminal, pai Ch1 vivo: crédito Ch1 e fio Ch2. Sem dano demonstrado, são funções de finalidade explicitamente distinta. FECHAR, reabrir se medição provar dano.

**Sondas** (instruções ao pai já enviadas, execução nenhuma). Pela competência `janela_competencia(empresa,m,a)` (`folha/export.py:51-55`), usar `PerguntaDisputa` com `colaborador__empresa`, `data_evento__range` e `conversa=False` (`models.py:3051-3063`), contar conjunto `(colaborador_id,data_evento)` e colaboradores distintos.

- E1: `perguntas_com_destino_de_outro_colaborador()['pks']` (`fio.py:1871-1892`), recortar na consulta; complementar desigualdades de dono P/D e P/pai com `F`, `Q`. `reabrir_credor_de_pergunta_viva(p,executar=False)` mede possibilidade de terminal ressuscitável, sem escrever (`disputa_emissao.py:2113-2177`).
- Repasse recusado: `LogAuditoria.objects.filter(acao='repasse_recusado',modelo='Colaborador',valor_depois__motivo='universo_mudou_sob_trava',criado_em__date__range=(ini,fim),objeto_id__in=ids).values_list('objeto_id','criado_em')` (`core/models.py:359-371`, `disputa_emissao.py:1476-1480`). Dia do ato, não do trabalho; deadlock real [nao verificado].
- Custo: `fecho_do_repasse(c,orfaos_para_perguntar(c))` mede C/D/Ch/P com contador SQL SELECT e tempo, por colaborador e dias das perguntas alcançadas (`disputa_emissao.py:1059-1105`, `fio.py:914-925`).
- E3: comando existente `diff_e3_sombra --colab pk --inicio ini --fim fim --agora 2027-01-01T12:00:00-03:00` por colaborador e competência. Soma de `todos.diferentes` e pessoas com >0, por consumidor (o campo `colabs` do comando inclui todos, inclusive iguais). Proteção SELECT (`diff_e3_sombra.py:30-42,95-167`). Universo 232 de 11/11 não é impacto.
- Raios X: para cada pergunta do recorte, `a,b=creditos_perguntas(qs_vivos(f_colab=p.colaborador_id),conferir_vitalidade=True,perguntas_ids=[p.pk])`; agregar colab-dia quando `(a|b)-{chamado_que_lista(p)}` não vazio. `raiox.py:72-85,153-189`, `painel.py:139-160`, `fio.py:100-117`.

Corte estrutural geral CORTES:877 mantém POS-20 até palavra, salvo quebra de contrato/fio morto medida; não achei corte específico E1 no CORTES. Nenhuma abertura independente justificada nesses sete itens.

## 01/01 19:28 · sessao 581815d7902a · - · - · origem=Ronald (tmux)

Leitura concluída e referências enviadas ao agente principal. Nenhuma obra independente demonstrada nos itens examinados. Os saldos de divergência de cálculo pertencem à O280 ou exigem autorização sobre o motor (`app/docs/CORTES.md:3934-3943`). Nenhuma consulta executada em produção.

## 01/01 19:27 · sessao ce3a08560faf · - · - · origem=Ronald (tmux)

As seis linhas da PORTA não justificam obra independente agora.

- **2564 — ESPERA PALAVRA.** Foto continua válida após alteração no mesmo dia. O dado de 19/12 demonstra 8 colaboradores e 185 dias tocados, sem medir dinheiro. Autoriza invalidar a foto após alteração posterior? `app/folha/porta_export.py:1377-1417`, `app/docs/CORTES.md:954`.
- **2566 — JA FAZ** para competência anterior, retorno da tela e retenção individual por HE. **ESPERA PALAVRA** para restringir a conferência à empresa emitente e reter divergência real por pessoa. `app/docs/CORTES.md:1305-1308,1526-1529,3768`.
- **2575 — FECHAR** duplicação textual, tratamento residual de exceções e rótulos sem dano medido. **JA FAZ** prazo compartilhado e botão correspondente. Corrida existente permanece **FATIA DE DIA**. `app/folha/porta_export.py:879-880,931,940-943,1391-1417`.
- **2576 — FECHAR.** Falta isolamento por registro, mas o anexo registra caso inalcançável. `app/folha/porta_export.py:1351-1363`.
- **2577 — FECHAR.** Dois criadores ainda existem, protegidos por unicidade e releitura da linha concorrente. `app/folha/porta_export.py:1117-1125,1167-1204`, `app/inteligencia/models.py:103-106`.
- **2578 — FECHAR.** Relógio ainda repetido em partes do pedido. A identidade da tentativa preserva o dia nas transições principais. Dano em produção não demonstrado. `app/folha/porta_export.py:1077-1078,1113-1125,1285`. 

Sondas, exemplos e referências detalhadas enviados ao agente principal. Nenhum arquivo gravado.

## 01/01 19:25 · sessao 59972ceb248f · ENTRADA-LOTE59-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2522,2534,2547,2557

**Entrada de obra — 01/01/2027.** As 20 linhas existem na cópia, com numeração deslocada em −1. A tabela conserva os números do anexo. Confirmação independente do hash e acesso aos logs originais [nao verificado].

**Regra aplicada.** Menos de 10 colaboradores e nenhum dinheiro exportado errado leva à saída simples. Dependência de juiz em obra vira fatia da dona. Sem impacto comprovado e teto definido, a obra não abre. CLAUDE.md:255-283, app/docs/LEIS.md:124,138,160, app/docs/CORTES.md:1045,1208.

**Sondas abaixo, somente leitura.** Para cada empresa, executar separadamente nas competências 12/2026 e 01/2027, usando `i,f=janela_fechamento(mes,ano,empresa)`. `N(pares)` conta colaboradores distintos e pares distintos de colaborador/dia. Nenhuma sonda foi executada. app/ponto/janelas.py:66-78.

### Conferência dos itens

- **2512 — F5-H4.** O código já veta o POST sob absorção vigente, inclusive após a correção administrativa. O teste preserva a absorção ao corrigir o texto de 19:02 para 19:03. Falta a sequência integral pela tela [nao verificado]. Sonda: `PerguntaDisputa.objects.filter(data_evento__range=(i,f),decisoes__ato=DecisaoPergunta.ABSORCAO).distinct()`, selecionar absorção vigente com auditoria `acao='corrigir_resposta_admin', objeto_id=p.pk`, contar `N((p.colaborador_id,p.data_evento))`. Cruzamento possível com livro e ESMERIL em `app/api/views.py:2627`. app/chamados/services/disputa_emissao.py:1688-1700, app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:564-591, app/core/models.py:359-371.
- **2514 — CRON15.** Pousada 21/11 às 03:39, 17.031 testes verdes. O teste atual congela 21/10 às 12h e comprova uma folga transferida. A marca teve prazos posteriores, inclusive 14/12. Consulta de pessoas/dias inaplicável ao instrumento. app/docs/BACKLOG.md:2483-2484,2513, app/escala/tests/test_folga_segue_a_pessoa.py:27-75.
- **2519 — Comentários F5.** Ainda existem dois comentários desatualizados. O C6 já lê o ato composto. Efeito operacional do comentário inexistente. Acerto textual no próximo toque do arquivo. Sem cruzamento direto identificado. app/chamados/juizes.py:1606,1625,1780, app/docs/BACKLOG.md:2518.
- **2520 — Mutantes BUG-PAR.** O teste ainda omite `exportadas=1`. A porta real trata competência entregue e pergunta sem dia. Mutantes sobreviventes registrados em 21/11, comportamento atual [nao verificado]. Sonda: `PerguntaDisputa.objects.filter(pk__in=_carregar_universo_bug_par().U103,data_evento__range=(i,f))`, classificar pela `competencia_do_fato` e contar `N`. Pergunta sem dia fica em contagem separada. app/chamados/tests/test_bug_par_103.py:64-76,101-119, app/chamados/services/validacao.py:375-379.
- **2521 — T43.** Em 21/11, 10:4x, MAIN respondeu 29 consultas contra 28 esperadas; F5, 28 contra 27. O teste ainda compara cargas sem aquecimento equivalente. Reincidência atual [nao verificado]. Sonda: `L=carga_da_tarefa(cs,i,f,agora)`, `N((c.pk,d) for c in cs for d in dias if L.tarefa(c,d)!=tarefa_do_dia(c,d,agora))`. Medir consultas separadamente com `CaptureQueriesContext`. app/chamados/tests/test_e2_tarefa_do_dia.py:925-952, app/chamados/services/tarefa_do_dia.py:1301-1328.
- **2523 — Motivo do sucesso.** Ainda pode dizer “Pergunta validada” em “Ficaram de fora” após concorrência. Em 19/12, zero ocorrências em 1.922 validações. Dia/hora de caso real [nao verificado]. Sonda: `LogAuditoria.objects.filter(acao='validou_lote_tela',modelo='PerguntaDisputa').values_list('valor_depois',flat=True)`, extrair `recusados` cujo `motivo.startswith('Pergunta validada')` e consultar `PerguntaDisputa.objects.filter(pk__in=refs,data_evento__range=(i,f))` para `N`. Cura na origem seria `validacao.py`; HAIKU consome o serviço. app/chamados/services/validacao.py:1395-1417, app/chamados/views_cobrar.py:476-500, app/core/models.py:359-371, app/core/views_ia.py:188-200.
- **2525 — Previsto exportado.** Absorvida pela PREVISTO-ZERADO-SEM-GUARDA, no ar 19/12 às 02:32. Antes, seis mensais de 10/2026 perderam carimbo, sem mudança de valor. Em 19/12, fora da guarda: 0/684, 0/625, 0/610. Hoje o invalidante protege competência guardada, trancada ou com holerite. Sonda: `FechamentoMensal.objects.filter(mes=m,ano=a,previsto_em__isnull=False)`, selecionar exportadas por `marcos_da_competencia`, excluir protegidas por `empresas_com_competencia_guardada` e `motivo_que_barra_ato_humano`. Contar pessoas; dias efetivamente atingidos [nao verificado]. app/ponto/models.py:403-458, app/ponto/services/fechamento.py:2118-2135, app/docs/BACKLOG.md:1555,2524.
- **2529 — B2b-F0.** Pousada 24/11, 05:4x, efeito inicial zero. Coletor e retenção já têm consumidores reais. Sonda: `LogAuditoria.objects.filter(acao='pergunta_retida_competencia_entregue')`, extrair `valor_depois['perguntas_retidas']` e consultar perguntas desses PKs por `data_evento__range=(i,f)`, contando `N`. Mede retenções, dano [nao medido]. app/chamados/reconciliador.py:516-533,1772-1786, app/chamados/fio.py:2120-2177.
- **2530 — E4C-F8.** Pousada 30/11 às 03:30. Flip antigo/novo igual por PK. A leitura vigente usa o ato. Sonda: comparar leitura dos atos de `PerguntaDisputa.objects.filter(data_evento__range=(i,f),conversa=False)` pelo juiz real com os leitores de procedência e flip. Os nove sítios originais completos [nao verificado]. app/docs/BACKLOG.md:2529, app/chamados/models.py:4199-4237, app/ponto/services/procedencia_batida.py:45-70.
- **2531.1 — Dois horizontes.** Curado. No teste, retratação posterior às 13h: às 12:59:59 dá veto temporal; às 13h, slot E, tanto avulso quanto lote. Sonda: para cada pergunta da competência, comparar `pergunta_viva(p,agora=t)` com a leitura carregada por `carga_da_vida(carga_da_tarefa([c],i,f,t),perguntas)`, contar divergências por pessoa/dia. app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:71-122, app/chamados/juizes.py:394-418,1622-1627.
- **2531.2 — Três cortadores.** Curados. Teste de 20/10: resposta 07:11 às 11h, resposta 07:13 às 13h, consulta às 12h retorna 07:11. Sonda: comparar `pergunta_respondida(DecisaoPergunta.composta(p,agora=t))` com `_fatos_das_perguntas(perguntas,t)['leituras'][p.pk].respondida` e a projeção temporal, por pessoa/dia. app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:125-141, app/colaboradores/services/calendario.py:734-750, app/escala/services/cadastro_realidade.py:575-584, app/chamados/services/tarefa_do_dia.py:406-455.
- **2531.4 — Relógios próprios.** Ainda há dupla leitura de relógio na ficha. Exemplo hipotético: chamada iniciada 31/12 às 23:59:59 e terminada 01/01 às 00:00:00 pode combinar competências diferentes. Caso real [nao medido]. Sonda mínima: relógio congelado atravessando meia-noite nas duas funções. Não existe consulta histórica exata pelos modelos [nao verificado]. app/colaboradores/services/ficha.py:117-119,282.
- **2531.5 — Teto e UTC.** O flip ainda admite validação futura quando omite `agora`. Entrada semelhante fechada hoje às 08:15 por ausência de caso real. A procedência ainda formata UTC diretamente: exemplo hipotético, 31/12 às 22h30 local pode mostrar 01/01. Sonda: `PerguntaDisputa.objects.filter(data_evento__range=(i,f)).filter(P.q_validada_pelo_ato(desde=t-timedelta(days=30)),~P.q_validada_pelo_ato(desde=t-timedelta(days=30),agora=t),via_resolucao=P.VIA_PARIDADE_RECUSADA)`; procedência, comparar data UTC com local nas `Batida` ligadas por `pergunta_origem`. Impacto [nao medido]. app/ponto/services/flip_auto.py:130-149, app/ponto/services/procedencia_batida.py:78, app/docs/BACKLOG.md:1365.
- **2531.6 — RED em memória.** Superado por teste ORM com perguntas e atos reais. Pouso registrado em 05/12, 12:24, com complemento em 06/12, 17:20. Sem população própria para contar. app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:14-141, app/docs/BACKLOG.md:2530, app/docs/RELATO.md:7419.
- **2532 — DST C6.** No ar 19/11, 11:4x. Retenção usa a mesma função D3 para ponteiro e origem; teste preserva J3. Sonda: `LogAuditoria.objects.filter(modelo='ChamadoColaborador',acao='retratacao_retida_justificativa_alheia')`, extrair IDs em `valor_depois['justificativa_pendente']` e `['em_aprovacao']`, consultar `Justificativa.objects.filter(pk__in=ids,data_turno__range=(i,f))` e contar `N`. app/chamados/reconciliador.py:442-468,503-513, app/ponto/services/justificativa.py:501-531, app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:32-50.
- **2533 — DST C7.** Pousada 19/11. O sistema relê ponteiro e retenção dentro da trava. J3 indevidamente rejeitada caiu de 3/12 para 0/12 na prova. Mesma sonda do C6; ocorrências históricas da corrida [nao medido]. app/chamados/reconciliador.py:570-595, app/ponto/tests/test_dst_l2_jz1_c7_retencao_sob_trava.py:116-131,230-264.
- **2535 — Leitores C11.** O card ainda lê `dia.folga`; chip e ícone leem a classe decidida. Em 19/11 foram medidos 56.362 dias na troca de rótulo, sem medir o card. Sonda: para cada colaborador, `dias=espelho_do_colab(c,hoje,i,f,agora=t,periodo_exato=True)['dias']`, chamar `montar_semanas(dias,hoje,colaborador=c,agora=t)` e contar classe presente sem card, além de card existente só por `folga`. São candidatos, dano [nao medido]. Os 13 leitores originais e seus cruzamentos completos [nao verificado]. app/ponto/services/espelho.py:158-205,347,715, app/templates/ponto/espelho.html:181-210, app/docs/BACKLOG.md:2535.
- **2537 — Selo C11 inalcançável.** Ainda injeta combinação de folga/feriado com pendência. Caso real pela A2 e obrigação de mostrar ambos os rótulos [nao verificado]. Sonda anterior, contando dias com `folga`, `_pendente_do_dia is not None`, `_cobertura_folha is None` e `classe_dia is None`. Nenhuma medida específica apresentada. app/ponto/tests/test_espelho_decidiu_icone.py:232-251, app/ponto/precedencia.py:289-304,448-501.
- **2543 — Escritor fora da porta.** Fechada em 20/12: zero dos 78 chamados divergentes passam nas guardas, zero em exportadas. Os escritores ainda existem. Sonda de candidatos: `ChamadoColaborador.objects.filter(modulo_origem__in=['batida_ausente','turno_aberto'],justificativa_relacionada__status='pendente',justificativa_relacionada__data_turno__range=(i,f)).exclude(justificativa_relacionada__chamado_origem_id=F('pk'))`, contar pessoa/data_turno. app/ponto/services/entrada_sincronizada.py:28-47, app/ponto/services/triagem_batida.py:594-632, app/chamados/models.py:52-88.
- **2545.1 — Gestor titular.** Ainda pode apagar o rótulo de espera do próprio chamado. Dia/hora e número reais [nao medido]. Sonda: para colaboradores com usuário e `_is_gestor(c.usuario)`, obter `chamados_visiveis_colab(c,hoje=t)` e `carga_dos_cartoes_do_fio`, contar perguntas vivas que `espera_o_texto_do_colaborador(p)` confirma, pelo dia de turno na competência. app/chamados/views.py:247-264,614, app/chamados/models.py:3037-3077.
- **2545.2 — Ticket externo.** Curado: ticket externo prevalece sobre PK local. Em 23/12 havia zero tickets externos entre 45.705 chamados. Sonda de colisões: `ChamadoColaborador.objects.filter(ticket_id_glpi__isnull=False,criado_em__date__range=(i,f)).filter(Exists(ChamadoColaborador.objects.filter(pk=OuterRef('ticket_id_glpi'),ticket_id_glpi__isnull=True).exclude(pk=OuterRef('pk'))))`, agrupar colaborador/data de criação. app/chamados/views.py:275-288, app/chamados/models.py:52-83.
- **2545.3 — GET v2.** Absorvida pela RF2 em 21/12, 09:40. Consulta e julgamento compartilham carga. Antigo: até 28 consultas com cinco perguntas. Nova medida de execução [nao verificado]. Sonda mínima: carga real com uma versus cinco perguntas mortas datadas, agrupadas por colaborador/data_evento, medindo consultas. Cruzava livro e ESMERIL em `app/api/views.py`. app/api/views.py:1016-1042,1118-1148, app/api/tests/test_rotulo_da_espera_no_app.py:261-320, app/docs/RELATO.md:4587.
- **2547 — Lote DP.** No ar 14/12, 23:17. As portas lote e avulsa travam, releem e gravam somente a decisão. Sonda de candidatos: `Justificativa.objects.filter(data_turno__range=(i,f),status='rejeitada').values_list('colaborador_id','data_turno').distinct()`. Sobrescritas históricas [nao medido]. Arquivo comum com livro: app/ponto/views.py:1897-1962, app/ponto/services/justificativa.py:539-572.
- **2547.F1 — POST do app.** Absorvido em 19/12. Teste intercalado às 08h de 25/11: um registro preservado e HTTP 409 quando a decisão já mudou. Leitura de candidatos igual à anterior. Cruzamento com livro e ESMERIL em `app/api/views.py:1979-1987`. app/ponto/services/justificativa.py:128-166, app/ponto/tests/test_envio_justificativa_unico.py:803-829. F2–F7, conteúdo do laudo [nao verificado].
- **2548 — Regularização.** A ordem inversa permanece documentada; a transação aborta inteira. MAPA-TRAVAS mediu zero pessoas/dias em 20/12, 18:08. Saída simples, aviso. Sonda: `LogAuditoria.objects.filter(acao='regul_retorno',modelo='Justificativa',criado_em__date__range=(i,f))`, consultar justificativas pelos `objeto_id` e contar `N`. Deadlock abortado não se mede por essa trilha. app/ponto/services/regularizacao.py:86-104,142-152, app/ponto/services/justificativa.py:291-296, app/docs/RELATO.md:1791.
- **2558 — Login público.** Ainda herda autenticação de sessão. O defeito de contrato permanece. Entre 12 e 19/12, 201 respostas e oito HTTP 403; causa individual [nao verificado]. A entrada já foi encerrada em 19/12 às 17:33. Contagem exata de pessoas/dias recusados exige telemetria de requisição indisponível. Cruzamento com livro e ESMERIL: app/api/views.py:219-221, app/api/views_core.py:197-199, app/config/settings/base.py:33-44, app/docs/RELATO.md:6986.
- **2559 — Próxima batida.** O servidor entrega os dois campos e grava pelo juiz do tipo. Entre 04 e 16/12, 89–167 batidas/dia com campos discordantes, zero tipo gravado errado. Sonda: `Batida.objects.filter(origem='app',canal='apk',retratada_em__isnull=True,timestamp__date__range=(i,f))`, comparar `('S' if turno_aberto_de(c,t) else 'E')` com `proximo_tipo_de(c,t)`, usando `t=b.timestamp-timedelta(microseconds=1)` e agrupar pelo dia de turno. Botão efetivamente visto e estado histórico completo [nao verificado]. app/api/views.py:326-329,591-603, app/ponto/turnos.py:2672-2703, app/ponto/models.py:27-72.
- **2559 — PingGeo.** Em 17/12: 17 pings, dez pessoas, zero sem precisão. Sonda: `PingGeo.objects.filter(timestamp__date__range=(i,f),accuracy__isnull=True).annotate(dia=TruncDate('timestamp')).values_list('colaborador_id','dia','provider').distinct()`. `provider` existe no modelo; origem do cliente [nao verificado]. app/ponto/models.py:1046-1066, app/docs/BACKLOG.md:2558.

**Cortes e tetos.** Teto zero para novas obras independentes deste lote. PREVISTO exige `!` para gravado exportado, conforme PREVISTO-DOIS-INVALIDADORES-1812-2316; o saldo espera caso real medido. MAPA-TRAVAS-ABRE-V2-2012-1515 autorizou leitura, concluída com aviso para regularização. REGISTROS-E-O10D-1611 destinou o app à próxima versão Android/iOS, sem build exclusivo. Nenhuma alteração de motor, escala, vínculo ou migration está proposta. Os cortes literais de 20/11 e 21/11 citados nas linhas [nao verificado]. app/docs/CORTES.md:937,1097,1192-1197, CLAUDE.md:193-196.

**ESPERA PALAVRA.** Se os resíduos 2531.4 e 2531.5 forem mantidos no ESMERIL-V2 como novas fatias, o corte de 29/12, 03:30, exige outra palavra de Ronald. Pergunta: **autoriza abrir a fatia dos relógios e da data da procedência após medir o alcance real?** Por ausência de caso comprovado, a saída desta entrada é fechar. app/docs/CORTES.md:3751, app/docs/BACKLOG.md:2530, CLAUDE.md:264-269.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2512 | H4 | JA FAZ | Absorção protegida sob trava | app/chamados/services/disputa_emissao.py:1688 |
| 2514 | CRON15 | FECHAR | Pousada e prazo superado | app/docs/BACKLOG.md:2513 |
| 2519 | Comentários | FECHAR | Acabamento no próximo toque | app/chamados/juizes.py:1606 |
| 2520 | Mutantes | FECHAR | Lacuna de teste sem dano provado | app/chamados/tests/test_bug_par_103.py:64 |
| 2521 | T43 | FECHAR | Aquecimento de uma consulta | app/chamados/tests/test_e2_tarefa_do_dia.py:925 |
| 2523 | Motivo | FECHAR | Zero em 1.922 validações | app/docs/BACKLOG.md:2522 |
| 2525 | Previsto | JA FAZ | Proteção absorvida por outra obra | app/docs/BACKLOG.md:1555 |
| 2529 | F0 | JA FAZ | Instrumentos possuem consumidores | app/chamados/reconciliador.py:1772 |
| 2530 | F8 | JA FAZ | Migração pousada | app/docs/BACKLOG.md:2529 |
| 2531 | 1 | JA FAZ | Horizonte compartilhado | app/chamados/juizes.py:1622 |
| 2531 | 2 | JA FAZ | Leitura temporal unificada | app/chamados/services/tarefa_do_dia.py:406 |
| 2531 | 4 | FECHAR | Relógio duplicado sem ocorrência medida | app/colaboradores/services/ficha.py:282 |
| 2531 | 5 | FECHAR | Sem caso de validação futura | app/docs/BACKLOG.md:1365 |
| 2531 | 6 | JA FAZ | Prova ORM existente | app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:14 |
| 2532 | C6 | JA FAZ | Retenção pela mesma autoridade | app/chamados/reconciliador.py:442 |
| 2533 | C7 | JA FAZ | Retenção relida sob trava | app/chamados/reconciliador.py:570 |
| 2535 | Card | FECHAR | Divergência potencial sem dano medido | app/ponto/services/espelho.py:158 |
| 2537 | Selo | FECHAR | Falta caso real com prejuízo | app/ponto/tests/test_espelho_decidiu_icone.py:232 |
| 2543 | Escritores | FECHAR | Zero de 78 passam nas guardas | app/docs/BACKLOG.md:2542 |
| 2545 | 1 | FECHAR | Rótulo incorreto sem alcance medido | app/chamados/views.py:247 |
| 2545 | 2 | JA FAZ | Ticket externo tem prioridade | app/chamados/views.py:275 |
| 2545 | 3 | JA FAZ | RF2 unificou a consulta | app/api/views.py:1118 |
| 2547 | Lote | JA FAZ | Releitura e decisão sob trava | app/ponto/services/justificativa.py:539 |
| 2547 | F1 | JA FAZ | POST preserva decisão concorrente | app/ponto/services/justificativa.py:128 |
| 2547 | F2–F7 | FECHAR | Entrada sem prova disponível | app/docs/BACKLOG.md:2546 |
| 2548 | Travas | FECHAR | MAPA-TRAVAS mediu zero afetados | app/docs/RELATO.md:1791 |
| 2558 | Login | FECHAR | Entrada encerrada, oito recusas possíveis | app/docs/RELATO.md:6986 |
| 2559 | App | FATIA DE Android/iOS | Contrato da próxima versão | app/docs/CORTES.md:937 |
| 2559 | PingGeo | FECHAR | Zero pings sem precisão | app/docs/BACKLOG.md:2558 |

**Nenhum pedido de construtor abre.** As sobras não demonstraram impacto suficiente para obra independente pela ENTRADA-DE-OBRA. CLAUDE.md:255-283.

_3139 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
