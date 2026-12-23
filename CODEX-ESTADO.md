# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 05:16** · publicado em **23/12/2026 05:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 05:16 · sessao 7c1be2c69bef · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: encerrar volta, conferir o ciclo entre Resolver e aceite inline, colher inteira e DIFF [nao verificado] | onde: app/chamados/views_cobrar.py:218

## Achados

**BLOQUEIA 1 — Novo ciclo entre duas portas de produção.**

1. `validar_inline` adquire o Colaborador na transação externa e chama a validação. `app/chamados/views_cobrar.py:211-226`.
2. A validação interna dispensa a Empresa porque `get_autocommit()` é falso. `app/chamados/services/validacao.py:763-771`.
3. O aceite escreve a folga e pode alcançar a regeneração com cobrança viva, que pede a Empresa enquanto ainda segura o Colaborador. `app/ponto/services/declarar_dia.py:208-223`, `app/escala/folgas.py:533-539,481-486`, `app/ponto/portas/celula.py:285-297`.
4. O Resolver de falta agora pode segurar essa Empresa e esperar o mesmo Colaborador. `app/ponto/views.py:3634-3636`, `app/ponto/services/veredito_celula.py:514-526`.

A inversão do aceite é herdada. O ciclo específico com o Resolver ordinário nasce nesta volta, pois anteriormente ele adquiria primeiro o Colaborador. O fio também possui a entrada externa que trava C antes da validação. `app/chamados/services/fio.py:969-981`, anexo x_1, diff de `veredito_celula.py`.

Produtores reais são o POST do Resolver e o botão de validação inline. `app/ponto/urls.py:58`, `app/templates/chamados/partials/_lista_chamados.html:83`. Ocorrência efetiva do deadlock em produção [nao verificado].

**FILA 1 — Cobertura das recusas concorrentes incompleta.** R7 protege somente a edição. A troca, a permuta, o aceite e o Resolver receberam novas conferências de titularidade sem testes equivalentes de mudança concorrente. `app/ponto/tests/test_ordem_cadastro_oc1.py:212-220`, `app/ponto/portas/celula.py:949,1254`, `app/chamados/services/validacao.py:776`, `app/ponto/services/veredito_celula.py:531`.

**FILA 2 — Órfãos candidatos à L-111.** O censo textual encontrou zero chamador externo produtivo de `trocar_plantao` e `permutar_plantoes`. Ambas as portas já existiam na BASE. Chamadas dinâmicas [nao verificado]. `app/ponto/portas/celula.py:870,1173`, `app/docs/LEIS.md:139`.

**FILA 3 — Documentação da ordem incompleta.** A permuta descreve a aquisição começando pelos colaboradores. O PAR ainda descreve o Resolver com Colaborador no topo, e a declaração mantém o comentário de ordem global antiga. `app/ponto/portas/celula.py:1180-1182`, `app/ponto/services/par_relampago_na_lista.py:179`, `app/ponto/services/declarar_dia.py:213`.

## 1. Regra primeiro, teste depois [nao verificado]

L-001 exige a cura na origem, L-007 preserva o escritor canônico e a trilha, e L-111 exige remover autoridades órfãs. `app/docs/LEIS.md:59,65,139`. A ordem contratada está em `app/docs/BACKLOG.md:2231` e no anexo x_3.

| Caso | Resposta exigida pela regra | Comparação com o teste | [nao verificado]
|---|---|---|
| R1 | TXT vence; edição recusada, sem escrita ou efeito posterior. | Confere `barrada`, motivo, fotografia, trilha e rabo. `app/ponto/tests/test_ordem_cadastro_oc1.py:150-157`. |
| R2 | E antes de C, edição permitida. | Confere as duas primeiras aquisições e `editada`. `app/ponto/tests/test_ordem_cadastro_oc1.py:159-164`. |
| R3 | E1, E2, C1, C2; troca integral. | Confere ordenação, `trocada` e ausência de aquisições adicionais de E. `app/ponto/tests/test_ordem_cadastro_oc1.py:166-173`. |
| R4 | Mesma ordem, seguida de recusa por CNPJ. | Confere ordem, recusa, frase e fotografia. `app/ponto/tests/test_ordem_cadastro_oc1.py:175-187`. |
| R5 | E antes do fio; aceite produz a folga. | Confere ordem, `ok` e existência de FolgaDia. `app/ponto/tests/test_ordem_cadastro_oc1.py:189-199`. |
| R6 | E antes de C; Resolver produz a falta aprovada. | Confere ordem, `ok` e ausência aprovada. `app/ponto/tests/test_ordem_cadastro_oc1.py:201-210`. |
| R7 | Empresa mudou; recusa explícita, nenhuma edição. | Confere `mudou`, frase integral, fotografia, trilha e rabo. `app/ponto/tests/test_ordem_cadastro_oc1.py:212-220`. |
| K1 | Plano já protege a edição interna; nenhuma aquisição adicional de E. | Confere sucesso, célula corrigida e zero chamadas adicionais. `app/ponto/tests/test_ordem_cadastro_oc1.py:257-278`. |
| K3 | Repetição devolve `igual` sem nova escrita ou despacho. | Confere fotografia final, uma trilha e um rabo. Ausência absoluta de SQL de escrita [nao verificado]. `app/ponto/tests/test_ordem_cadastro_oc1.py:222-229`. |
| K4 | Recusa do segundo lado desfaz o primeiro integralmente. | Confere tentativa de UPDATE, recusa, fotografia, ausência de trilha e rabo. `app/ponto/tests/test_ordem_cadastro_oc1.py:231-242`. |

K2 conserva as asserções de ausência de despacho e trava na regeneração sem cobrança viva. `app/ponto/tests/test_e4b_c5_sem_banco.py:1497-1507`.

## 2. O teste prova a corrida? [nao verificado]

**R1 e R7 exercitam duas conexões e transações sobrepostas.** Usam `TransactionTestCase`, executor em outra thread, eventos de sincronização e limite de 15 segundos. A conexão principal segura E enquanto a edição chega à aquisição. `app/ponto/tests/test_ordem_cadastro_oc1.py:27,39,110-145`.

O evento é sinalizado antes de executar o SQL. A espera efetiva dentro do PostgreSQL em cada execução está [nao verificado]. O intercalamento da leitura anterior com a alteração concorrente está representado no teste. [nao verificado]

R1 utiliza `ExportacaoDominio.registrar`, a autoridade de gravação, diretamente. A execução concorrente do POST completo de exportação está [nao verificado]. `app/ponto/tests/test_ordem_cadastro_oc1.py:83-84,150-157`.

R2–R6 observam a sequência de SQL numa conexão. A concorrência dessas quatro portas com as demais origens de escrita e a ausência universal de ciclos estão [nao verificado]. `app/ponto/tests/test_ordem_cadastro_oc1.py:95-108,159-210`.

## 3. RED e mutantes

O anexo x_4 registra controle de 408 testes verdes, RED com sete falhas e cinco mutantes mortos. Os nomes das falhas correspondem aos casos exigidos. A asserção exata de cada traceback está [nao verificado]. [nao verificado]

| Mutante | Falhas registradas | Asserção esperada |
|---|---|---|
| M1 | R1 | `estado == 'barrada'`. `app/ponto/tests/test_ordem_cadastro_oc1.py:153`. |
| M2 | R2, R5, R6 | Ordem E → C. `app/ponto/tests/test_ordem_cadastro_oc1.py:163,197,208`. |
| M3 | R3, R4 | Empresas crescentes antes dos colaboradores. `app/ponto/tests/test_ordem_cadastro_oc1.py:171,183`. |
| M4 | R7 | `estado == 'mudou'` e recusa declarada. `app/ponto/tests/test_ordem_cadastro_oc1.py:216-217`. |
| M5 | K1 e R3 | Zero aquisição adicional no Plano e exatamente duas Empresas na troca. `app/ponto/tests/test_ordem_cadastro_oc1.py:278,173`. |

Resultado compatível com os cinco defeitos injetados, conforme `x_4_provas.txt:4-9`.

Ficam sem mutante específico a releitura do vínculo, a mudança de Empresa nas demais portas, a resposta que vira aceite de folga durante a espera e o ciclo encontrado nas transações externas. `app/ponto/portas/celula.py:779,949,1254`, `app/chamados/services/validacao.py:826-829`, `app/ponto/services/veredito_celula.py:531`.

## 4. Dublês sem banco

Pelo diff fornecido, as asserções anteriores foram preservadas.

- Cadastro futuro ganhou a conferência E → C nas duas edições. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:483-490`.
- Escala representa a transação externa e acrescentou `travar_entrega.assert_not_called()`. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:24,189-195`.
- Resolver acrescentou a ordem às verificações anteriores de ausência, pergunta, decisão e trilha. `app/ponto/tests/test_resolver_passa_na_frente.py:325-342`.
- C29/C30 conservam as asserções originais. `app/ponto/tests/test_e4b_c5_sem_banco.py:1497-1507`.

O `setdefault` preserva autoridades explicitamente fornecidas pelos testes. Contudo, `frozenset` sempre vazio deixa sem representação a evolução dos registros durante a transação. Essa limitação pode ocultar comportamento de reentrada. A ordem avulsa continua tendo asserção própria. `app/ponto/tests/test_resolver_passa_na_frente.py:108-114,328`, `app/folha/export.py:619-630`, `app/chamados/services/trava_do_colaborador.py:55-61,72-82`.

## 5. Censo dos chamadores e respostas

| Chamador produtivo | Fronteira e resposta |
|---|---|
| Feriado vira trabalho | Avulsa, `ato_humano=True`. Recusa conserva o envelope de erro e transmite `barrados`. A nova frase de Empresa mudada chega à tela. `app/ponto/views.py:3737-3749`. |
| Plano individual e lote | Transação externa, E e C previamente adquiridos. A edição recusada continua levantando `ValueError` com o resultado da porta. `app/escala/views_plano_folgas.py:115-124,154,214`, `app/escala/folgas.py:578-584`. |
| Troca e permuta | Edições internas. A recusa continua sendo `'recusada'`, com motivo em `barrados` e rollback. `app/ponto/portas/celula.py:972-974,1003,1310,1330-1334`. |
| Detalhe do chamado | Validação avulsa. `folga_recusada` e `resposta_mudou` chegam como `aviso` com a mensagem da autoridade. `app/chamados/views.py:534`, `app/chamados/services/acoes_disputa.py:68-69`. |
| Inline | Transação externa C primeiro. Avisos continuam no JSON `avisos`, com contagem de pendências. Há o ciclo descrito em BLOQUEIA 1. `app/chamados/views_cobrar.py:211-234`. |
| Fio | Transação externa C primeiro. Conserva a resposta renderizada com tipo e mensagem; também alcança BLOQUEIA 1. `app/chamados/services/fio.py:850-854,969-981`. |
| Lote classe A | Transação externa por item. Aceite de folga é excluído como escape. Recusas conservam os motivos do resultado. `app/chamados/services/validacao.py:1260-1292,1375-1385`. |
| CLI classe A | Transação externa por item. Conserva contagem pelo `estado` retornado. `app/chamados/management/commands/validar_classe_a.py:119-135`. |
| Correção de resposta e declaração textual | Conservam recusa explícita e mensagem da validação. `app/chamados/services/acoes_disputa.py:465-477`, `app/chamados/services/declaracao_texto.py:747-749`. |
| Processamento de foto | Transação externa com C previamente travado. Continua contabilizando somente `ok`. `app/api/foto_recebida.py:92-99`. |
| Resolver na tela | Avulsa por dia. Recusas seguem `erro` no dia individual e `aviso` no lote parcial, conservando o texto da porta. `app/ponto/views.py:3634-3642,3664-3684`. |
| Resolver de horário | Validação com `somente_pergunta=True`, fora do novo ramo de aceite. Conserva `ok` e mensagem. `app/ponto/services/veredito_celula.py:343-350`. |
| Declaração de falta pelo chat | Chamada dinâmica pelo registro de intenções. A recusa do Resolver é convertida em `ValueError`, depois em motivo declarado no lote JSON. `app/core/intake.py:90-93,481-487`, `app/ponto/services/declarar_dia.py:244-249,265-279`, `app/core/views_ia.py:791-803`. |

Os envelopes convencionais do ponto conservam HTTP 204 em HTMX e redirect fora dele. O inline mantém `JsonResponse`. Certificação efetiva dos códigos HTTP após a mudança [nao verificado]. `app/core/respostas.py:176-192`, `app/chamados/views_cobrar.py:232-233`.

## 6. Custo

Estimativa estática das consultas nas entradas, antes dos efeitos posteriores.

| Ato | Acréscimo |
|---|---:|
| Edição avulsa ordinária | +1 trava E, +1 releitura do colaborador. A recusa previamente barata por entrega passa também pela trava C. `app/ponto/portas/celula.py:738-757`. |
| Edição avulsa humana da tela | 0 consultas adicionais nessas aquisições, já existentes na BASE. `app/ponto/portas/celula.py:741-756`, anexo x_1. |
| Troca e permuta avulsas | +2 leituras de Empresa e +1 ou +2 travas E, conforme empresas distintas. `app/ponto/portas/celula.py:930-934,1226-1230`. |
| Aceite avulso de folga | +1 leitura do colaborador anterior à trava e +1 trava E no caminho comum. `app/chamados/services/validacao.py:763-776`. |
| Resolver ordinário avulso | +1 trava E. `app/ponto/services/veredito_celula.py:514-532`. |
| Edição interna no Plano | 0 aquisições adicionais de E. `app/ponto/tests/test_ordem_cadastro_oc1.py:278`. |

Os registros `entregas_travadas` e `colaboradores_travados` consultam a fila da conexão, sem novo SQL. `app/folha/export.py:623-630`, `app/chamados/services/trava_do_colaborador.py:55-61`.

Nenhum teto foi aumentado no diff fornecido. Totais líquidos medidos por ato e situação dos tetos na inteira [nao verificado].

## 7–8. Órfãos e classes reincidentes

- **Segundo juiz e derivação paralela:** nenhuma nova autoridade de competência ou escritor de trava introduzido. A edição reutiliza a guarda da lavra e a leitura canônica do vínculo. `app/ponto/portas/celula.py:742-781`, `app/escala/alimentacao.py:301-330`.
- **Selo sem mordida:** os cinco mutantes morreram segundo o anexo. Permanecem as lacunas de concorrência e cobertura da FILA 1. `app/ponto/tests/test_ordem_cadastro_oc1.py:159-220`, `x_4_provas.txt:5-9`.
- **Fallback e except que engula:** a exceção larga da identificação textual da lavra foi deslocada com a guarda, preservando a recusa. `app/ponto/portas/celula.py:759-771`, anexo x_1. Nenhum except largo novo no diff.
- **Trava antiga:** persiste a aquisição tardia alcançável pelo aceite interno, fundamento do BLOQUEIA 1. `app/ponto/portas/celula.py:292-297`.
- **Órfãos e prosa:** FILAS 2 e 3. `app/ponto/portas/celula.py:870,1173,1180`, `app/ponto/services/par_relampago_na_lista.py:179`.

**Limite da verificação:** inteira, DIFF, incidência em produção e tracebacks integrais [nao verificado]. Desvio da dieta durante a leitura de `app/chamados/services/trava_do_colaborador.py:1-170`, cuja saída inicial foi limitada a 119 linhas. O parecer foi produzido em modo somente leitura, sem criar o `r.md`.

## 23/12 05:15 · sessao 6e65eb525836 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir B1/B2, certificar concorrencia, concluir inteira e DIFF | onde: app/chamados/services/fio.py:969-981

## 1. Quem abre a transação

| Chamador de produção | Trava na entrada |
|---|---|
| Feriado vira trabalho | A edição abre a transação, com `ato_humano=True`. `app/ponto/views.py:3737-3738` |
| Resolver dia | O serviço abre uma transação por dia. `app/ponto/views.py:3633-3636` |
| Resolver horário | Empresa e Colaborador já travados pelo chamador. `app/ponto/services/veredito_celula.py:273-280,343-348` |
| Declaração pelo chat | O escritor abre a transação por dia. `app/core/views_ia.py:791-793`, `app/ponto/services/declarar_dia.py:179-186,203-213,243-246` |
| Validação pelo detalhe do chamado | A validação abre a transação. `app/chamados/views.py:515-534` |
| Validação pelo fio e inline | **Atomic externo com Colaborador travado, sem Empresa.** `app/chamados/services/fio.py:969-981`, `app/chamados/views_cobrar.py:216-226` |
| Lote classe A, web e comando | Atomic externo com Colaborador travado. A classificação exclui o aceite de folga. `app/chamados/services/validacao.py:1263-1274,1384-1398`, `app/chamados/management/commands/validar_classe_a.py:118-132`, `app/chamados/models.py:4771` |
| Foto recebida | Atomic externo com Colaborador travado. Resposta específica de foto. `app/api/foto_recebida.py:25,38-46,92-96` |
| Plano de Folgas | Atomic externo, Empresas antes dos Colaboradores e vínculos. `app/escala/views_plano_folgas.py:115-124,135-154,182-214` |
| Troca dentro da permuta | Travas adquiridas pela permuta avulsa. `app/ponto/portas/celula.py:1225-1231,1310` |

Cron de geração e signals de vigência/âncora chegam à regeneração, cuja ordem permanece pendente. `app/ponto/management/commands/gerar_celulas.py:320-325,345-352`, `app/escala/signals.py:68-85,120-134`.

Chamador produtivo externo de troca ou permuta avulsa [nao verificado].

## 2. Ato humano com Colaborador já travado

**BASE:** C adquirido pelo chamador → porta pede E → consulta a entrega → escreve → commit. O TXT espera E durante a consulta e a escrita. BASE `app/ponto/portas/celula.py:759-772`, `app/ponto/services/veredito_celula.py:515-525`, conforme `x_1_diff.patch`.

**VOLTA:** C adquirido pelo chamador → porta pula E → consulta a entrega → TXT pode adquirir E e entregar → porta escreve. `app/ponto/portas/celula.py:741-778`, `app/ponto/services/veredito_celula.py:517-538`, `app/folha/views.py:163,260,298-301`.

A janela existe. Chamador produtivo que alcance especificamente essa alteração com `ato_humano=True` e somente C adquirido [nao verificado]. O feriado avulso e o Resolver avulso tomam E nas entradas encontradas. `app/ponto/views.py:3633-3636,3737-3738`.

## 3. Duas empresas

A troca e a permuta avulsas montam o conjunto dos IDs das empresas antes da primeira trava, eliminam duplicatas e ordenam por PK. Depois travam os Colaboradores por PK. `app/ponto/portas/celula.py:928-935,1225-1231`, `app/chamados/models.py:3274-3306`.

A troca reconfere os donos e as empresas das cartas. A permuta relê ambos os Colaboradores. Mudança de empresa causa recusa antes da escrita. `app/ponto/portas/celula.py:940-950,1251-1255`.

## 4. Releitura

- **Edição avulsa:** empresa conferida, competência consultada novamente, vínculo carregado e célula travada antes da alteração. `app/ponto/portas/celula.py:748-788`.
- **Troca e permuta:** os objetos relidos alimentam as edições internas. `app/ponto/portas/celula.py:940-972,1253-1310`.
- **Aceite avulso:** a pergunta é relida, a empresa é conferida e uma resposta que virou aceite durante a aquisição é recusada explicitamente. `app/chamados/services/validacao.py:769-778,825-829`.
- **Resolver:** atualiza Empresa e situação na instância, consulta as guardas e carrega célula e marcos depois da aquisição. `app/chamados/services/trava_do_colaborador.py:146-151`, `app/ponto/services/veredito_celula.py:530-551`.

Há uma ressalva no Plano. O universo das Empresas é obtido antes de C e a função devolve os vínculos sem conferir novamente se os donos permanecem nessas Empresas. Uma transferência concorrente pode invalidar esse universo. `app/escala/views_plano_folgas.py:115-124`, `app/colaboradores/views.py:1563-1566`. Consequência demonstrada em B1.

## 5. Somente pergunta e dry

`somente_pergunta=True` continua dispensando a nova aquisição de Empresa, mas **é uma operação de escrita**. Trava o plantio, carimba a validação e pode materializar a hora. `app/chamados/services/validacao.py:763-775,864-900`.

O dry de declaração consulta as guardas e devolve aceitos e recusados. O dry do comando classe A retorna antes do atomic de aplicação. `app/ponto/services/declarar_dia.py:135-162`, `app/chamados/management/commands/validar_classe_a.py:100-118`.

## 6. Competência exportada

**B2 — BLOQUEIA. A corrida herdada permanece no aceite de folga pelo fio e inline.**

1. O fio trava C e chama a validação, que pula a nova aquisição de E. `app/chamados/services/fio.py:969-981`, `app/chamados/services/validacao.py:763-774`.
2. A declaração verifica K6 e considera o dia aceito. A trava de E também é dispensada dentro da declaração ordinária porque C já está travado. `app/ponto/services/declarar_dia.py:108-119,208-219`.
3. O TXT adquire E, registra a entrega e comita. `app/folha/views.py:126,163,298-301`.
4. A declaração grava `FolgaDia`. Mesmo quando a regeneração encontra a entrega e barra a célula, a declaração contabiliza o dia como feito. `app/escala/folgas.py:526-540`, `app/ponto/services/declarar_dia.py:182-194,220-240`.

Existe ainda a janela em que a regeneração lê `_exp` antes da entrega, espera E por cobrança viva e usa a resposta antiga para reescrever a célula. `app/ponto/portas/celula.py:252-297,349-375`.

O defeito precede a volta, mas satisfaz o critério bloqueante de escrita em competência exportada. Ocorrência efetiva em produção [nao verificado].

## 7. Batida de chão

**F1 — FILA.** A aquisição de E pelo Resolver ordinário amplia a possibilidade de espera inclusive para batidas de outros colaboradores da mesma empresa. `app/ponto/services/veredito_celula.py:514-526`.

O POST web e a API chamam `registrar_batida`, cujo `post_save` aciona o cartório. O cartório e o recálculo por evento disputam E e C. `app/ponto/services/triagem_batida.py:715`, `app/api/views.py:659`, `app/ponto/signals.py:168-172,97-112`, `app/ponto/services/cartorio.py:1063-1099`, `app/ponto/services/fechamento.py:2444-2447`.

Ambas as autoridades utilizam `select_for_update(no_key=True)`. A espera adicional no tempo de resposta é possível. Sua duração e frequência estão [nao verificado]. `app/folha/export.py:613-615`, `app/chamados/models.py:3304`.

## 8. Deadlock novo

**B1 — BLOQUEIA. Aceite avulso contra aceite pelo fio ou inline.**

Considere um colaborador com contestação de folga e outra cobrança viva no intervalo regenerado.

- **BASE:** os dois aceites adquirem C primeiro. Um espera C enquanto o outro consegue prosseguir para E. BASE `app/chamados/services/validacao.py:763-766`, conforme `x_1_diff.patch`.
- **VOLTA:** o detalhe do chamado adquire E e espera C. Simultaneamente, o fio detém C, aceita a folga e alcança a regeneração, que pede E quando encontra a cobrança viva. Forma-se o ciclo **E → C → E**. `app/chamados/services/validacao.py:763-774,598-599`, `app/chamados/services/fio.py:969-981`, `app/escala/folgas.py:477-485,534-540`, `app/ponto/portas/celula.py:286-297`.

O mesmo cruzamento é possível com o Resolver ordinário recém-migrado e o Plano quando uma transferência troca E1 por E2 entre as aquisições de E1 e C. O Plano pode conservar uma confirmação válida porque o DIFF não inclui o ID da Empresa, alcançar a regeneração e pedir E2 depois de C. `app/escala/views_plano_folgas.py:115-124,154-176`, `app/escala/folgas.py:957-976`, `app/ponto/services/veredito_celula.py:514-526`, `app/ponto/portas/celula.py:286-297`.

Ocorrência efetiva do deadlock em produção [nao verificado]. Outros ciclos novos específicos com fechamento ou exportação [nao verificado].

## Certificação

O anexo informa 408 controles verdes, sete RED por falha de asserção e cinco mutantes mortos. `x_4_provas.txt:2-9`. Suite inteira e DIFF [nao verificado]. [nao verificado]

Verificação exclusivamente por leitura. Duas janelas excederam aproximadamente 120 linhas. `app/chamados/management/commands/validar_classe_a.py:1-144`, `app/escala/views_plano_folgas.py:115-244`.

## 23/12 05:14 · sessao 1b2c3938b385 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: encerra | onde: CLAUDE.md:269

**1. DECIDIDO PELA LEI ENTRADA-DE-OBRA — encerrar a fatia 2 | contestável.** Zero ocorrências nos quatro pontos e zero travamentos atribuídos ao cadastro sustentam a saída por aviso. Os 15 colabs/106 dias contrafactuais carecem de atribuição à fatia 2. Comandos manuais fora da casca e impacto financeiro efetivo [nao verificado]. `x_3_ocorrencias.txt:1-7`, `CLAUDE.md:166-184,250-283`.

**2. Zero arquivos na fatia 2.**

- C2 passa ao contrato do P4, com intervenção mínima em `app/chamados/services/acoes_chamado.py:144-157`. A dependência é expressa em `app/docs/RELATO.md:16366`.
- Os quatro `except` implementam deliberadamente continuidade com aviso. Fazer a exceção subir altera a aceitação do cadastro e exige corte específico, diante da ausência de bug ocorrido comprovado. `app/escala/signals.py:52-54,76-78,128-130,199-211`, `app/escala/services/cadastro_tipo.py:315-330`, `CLAUDE.md:194-197`, `app/docs/LEIS.md:110`.

**3. Linha de saldo proposta**

> ORDEM-CADASTRO-CELULA f2 ENCERRADA POR MEDIDA — zero ocorrências observadas de C1–C8. Reabre com ≥10 colaboradores afetados por causa comprovada, dinheiro errado já exportado ou bug comprovado no caminho obrigatório de outra fatia. Code confere pela colheita existente e pelos logs já sondados. `CLAUDE.md:166-174,228-234,250-272`.

Leitor automático dos quatro avisos [nao verificado]. O tripwire existente cobre divergência futura. `app/ponto/management/commands/tripwire_celulas.py:1-8`, `app/config/crons.py:470`.

**4. Dependências**

- **P4-SYNC-FERIADO** espera a cura do C2 no próprio contrato, trava modo N e prova concorrente de integração com os demais escritores pertinentes. `app/docs/BACKLOG.md:2229`, `app/docs/RELATO.md:16366`.
- **FOLGA-TRABALHADA-RESOLVE** espera B1 da fatia 1, DIA e a autoridade de competência transferida à ORDEM. `app/docs/RELATO.md:2725,2871`, `app/docs/BACKLOG.md:12,2231`.

**5. Fatia 3 segue integralmente**, incluindo fechamento, publicador, K1, LU2-06 e conferência concorrente de integração. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:191,2133`.

**6. PERGUNTAS DE LEI — 0.** `CLAUDE.md:198-207,250-283`.

## 23/12 05:08 · sessao a372f150e5f4 · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: vermelho | proximo: resolver a dependencia da DIA pela ENTRADA-DE-OBRA (4) | onde: CLAUDE.md:273

## 1. Aval e lei viva — conformes

- **Teto e alvo.** `app/docs/LEIS.md:641` registra literalmente «teto de 2 voltas, so na lavra de HE pendente e na de cadastro x realidade». O brief respeita ambos.
- **Portão da volta 1 cumprido.** O anexo `x_5_tabela_volta1.txt:16-23` registra 232 comparações HE e 224 CXR iguais, com ganho central de 15,4 min/noite. Cabe a segunda volta pelo critério autorizado em `app/docs/LEIS.md:641`.
- **Origem e MENOS-E-MAIS.** O recorte utiliza a autoridade existente. `CLAUDE.md:179-183` proíbe «mecanismo novo no motor, no fechamento ou na fila de pautas». O desenho proposto respeita essa restrição.
- **Moratória.** O corte de outubro manda «cura na origem, nao na agenda» (`app/docs/CORTES.md:615`). O brief segue essa ordem e a moratória de instrumento (`.claude/skills/fila-e-dossie/SKILL.md:29`).
- **Pouso.** A construção é mão única. Continuam obrigatórios suite, mutantes, censo e opus final (`CLAUDE.md:163-178` e `.claude/skills/cura-e-selos/SKILL.md:50-57`). Explicitar esses portões no brief.

## 2. VERMELHO — ENTRADA-DE-OBRA (4)

O trecho decisivo é `CLAUDE.md:273-275`:

> A obra muda ou consome juiz, celula ou entrada de juiz que outra obra viva ainda esta unificando? Se sim, nao abre: vira fatia k/N da dona.

Há dependências funcionais concretas.

| Causa da DIA | Dependência das lavras |
|---|---|
| B | `app/docs/CORTES.md:1217` identifica o mapa interno do motor. HE consome `resultado.dia_da_jornada[id(p)]` em `app/ponto/janela_he.py:216`. CXR consome `_dia_turno_juiz_calc` em `app/ponto/motor_calculo_v2.py:2385`. |
| C | `app/docs/CORTES.md:1218` identifica «credito parcial e dia pago». A revogação HE chama `recalcular_por_evento` com relavra (`app/ponto/portas/he.py:549-550`), alcançando o fechamento em construção. |
| F | `app/docs/CORTES.md:1221` identifica «Destino da sobra na grade». O espelho chama `grade_espelho_janela` (`app/ponto/services/espelho.py:510-513`), cujo builder ainda atribui a sobra pela data civil (`app/escala/utils.py:1994`). |
| H | Dependência direta dos sítios de cobrança descritos em `app/docs/CORTES.md:1222` [nao verificado]. |

A DIA continua viva, com C em construção e B, F e H esperando decisão (`app/docs/BACKLOG.md:1943`).

A ausência de interseção entre arquivos, informada na pergunta, é compatível com essas dependências. O Git da cópia recebida não está disponível para reconferir o diff e o HEAD [nao verificado].

**Conclusão:** pela redação vigente de `CLAUDE.md:273-275`, há impedimento à abertura como obra independente.

## 3. D-1 a D-6 — fila de ajustes do brief

**D-1 — correto.** `app/ponto/services/espelho.py:1305-1307` distingue `ate_ontem(apur_fim, hoje=hoje)` de `min(piso_visual(colaborador, hoje), apur_ini), hoje`. B1 preserva o fim necessário.

**D-2 — censo incompleto.** Acrescentar os chamadores omitidos:

- `app/ponto/management/commands/e6_oraculo.py:182,334`
- `app/ponto/management/commands/e6_piso_autopsia.py:66`
- `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:68`
- `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92`
- `app/relatorios/management/commands/diff_pdf_x_espelho.py:76`

Acrescentar também os leitores de `autoridade_do_periodo`, cuja assinatura será alterada:

- `app/ponto/services/espelho.py:396`
- `app/ponto/services/autorizacao_he_periodo.py:96`
- `app/folha/porta_export.py:77`
- `app/ponto/management/commands/diff_janela_he.py:59`
- `app/ponto/management/commands/aplicar_09_he_intra.py:87`
- `app/ponto/management/commands/diff_calculador.py:150`

HE alcança ainda a ponta pequena por evento, a relavra individual e o selo dos leitores. O próprio código declara «a MESMA conta do retrato» (`app/ponto/services/he_pendente_lavrado.py:90-95,300`; `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:53,61`).

**D-3 — preservar também o universo dos vínculos.**

- Folgas respondem pela referência mais próxima: `base = (abs((data - _ref).days) % 2 == 1)` (`app/escala/models.py:1514`). R2 está fundamentado.
- `_escalas` determina os IDs carregados em `_folgas` (`app/ponto/services/espelho.py:1114-1131`). Encolher a lista pode também trocar o ramo `if _escalas:` pelo cálculo sem vigência (`:1223-1253`). Acrescentar controle de vínculo encerrado antes da competência.
- Células, ausências, feriados e contexto da folga trabalhada entram na alimentação em `app/ponto/services/espelho.py:1081-1131,1192-1219,1236`. A equivalência integral desses insumos após o recorte está [nao verificado].

**D-4 — alcance direto da régua nos campos-alvo não encontrado.** `app/core/regua_cct.py:459-478` injeta os parâmetros convencionais. A pendência integral usa `periodo.minutos_trabalhados` (`app/ponto/motor_calculo_v2.py:1726-1746`). Os minutos trabalhados são calculados antes da conversão noturna (`:3231-3239,3691-3696`). Manter o controle C9 do dossiê. Resultado executado [nao verificado].

**D-5 — perda de item sem dia tem consequência visível.**

| Consumidor | Trecho decisivo |
|---|---|
| Tela e PDF CXR | `x.get('data') or 'sem dia'` — `app/escala/services/cadastro_realidade.py:447-466`. |
| Contador C12 | `_e['ocorrencias'] += 1` — `app/escala/services/cadastro_realidade.py:1219-1224`. |
| Vigia do fio | `elif not ps and no_dia == (False, None) and lista.colab_na_lista(cid)` — `app/chamados/services/vigia_fio.py:686-687`. A retirada da última assinatura da pessoa pode mudar essa classificação. |
| Leitor do dono por dia | `if x.get('data'):` — `app/ponto/services/cxr_na_lista.py:178`. Descarta os itens sem dia. |

O selo existente exige expressamente a publicação do item sem data (`app/ponto/tests/test_cxr_tela_le_o_motor.py:208-218`). Existência de itens históricos desse tipo na frota atual [nao verificado].

Já `fora_da_competencia` conta descartes efetivamente recebidos e aparece na saída do comando (`app/ponto/services/cxr_na_lista.py:95-97,128`; `app/ponto/management/commands/lavrar_cxr_do_motor.py:36`). Leitura direta por tela, selo ou vigia [nao verificado]. A diferença desse contador deve ser declarada na prova, preservando sua semântica.

**D-6 — intenção correta, igualdade pendente de prova.** A entrada modificada alimenta a revisão e a reapuração (`app/ponto/services/he_pendente_lavrado.py:164-183`). Preservar o código dos escritores, por si só, não garante igualdade dos atos.

## 4. Prova combinada

Os dois comandos reais com `--apply` cobrem as portas pertinentes, conforme `app/ponto/management/commands/lavrar_he_pendente.py:25-38` e `app/ponto/management/commands/lavrar_cxr_do_motor.py:23-42`.

A prova do dossiê precisa continuar integralmente no brief:

- Revisão, revogação, reapuração e conferência das vigentes (`app/ponto/services/he_pendente_lavrado.py:195-235`).
- Decisão, trilha, fechamento, DiaPago, relavra individual e snapshots (`app/ponto/portas/he.py:542-550`; `app/ponto/services/fechamento.py:2342-2357`).
- Mesmo banco inicial mascarado, mesma lavra de referência e mesmo relógio em A/A e A/B. A porta `--rodar` importa a lavra de produção a cada chamada (`bin/sombra.sh:622-627`).
- Exercitar os controles C6 e C7 mesmo se a frota daquela noite tiver zero revogações. Há testes existentes de publicação posterior à revogação, rollback e repetição (`app/ponto/tests/test_feriado_um_juiz_porta.py:931-995`) e mudança das vigentes (`app/ponto/tests/test_feriado_l097_c11.py:427`).

A cobertura proposta é adequada se esses atos forem efetivamente exercidos e comparados. Execução, igualdade integral e ganho após preservar os insumos históricos [nao verificado].

**Perguntas de lei: 0.** A decisão de dependência está escrita em `CLAUDE.md:273-275`.

## 23/12 05:08 · sessao c4a3b4661928 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: B | onde: app/escala/signals.py:76

**Decisão — reduzir a fatia 2.** Há caminhos que permitem confirmar cadastro após perder sua regeneração histórica, além de atos interrompidos cuja retomada pode deixar etapas pendentes. Isso justifica conservar um recorte de segurança da obra já aberta. Os 17 deadlocks de produção pertencem a outra família. `app/escala/signals.py:68-83,120-134,205-211`, `app/escala/services/cadastro_tipo.py:309-331`, `app/chamados/services/passivo_validado.py:431-489`, `x_6_vitimas.txt:1-84`.

## 1. O que acontece quando C1 a C8 se fecham?

O deadlock desfaz a unidade transacional vitimada. A questão decisiva é descobrir **qual unidade o escritor considera indivisível e o que acontece depois do rollback**.

| Ciclo e raiz | Resultado, visibilidade e refazimento |
|---|---|
| **C1 — executor de vínculo** | O executor tem atomic externo e regeneração explícita posterior. Se esta falhar, o ato volta inteiro. O erro técnico chega à tela. Novo ato humano pode refazer. `app/colaboradores/services/vinculo.py:198-199,343-367`, `app/colaboradores/views.py:535-542`. |
| **C1 — encerramento de vínculo** | **Pode gravar pela metade.** O signal captura o erro da REGEN histórica, registra warning e continua a futura. O vínculo pode confirmar com células históricas anteriores. A tela pode apresentar sucesso. `app/colaboradores/services/vinculo.py:933-944`, `app/escala/signals.py:68-83`, `app/ponto/portas/celula.py:270-298`. |
| **C1 — fotografia comum e calendário aplicado em lote** | A falha que sobe da fotografia desfaz o atomic da fotografia ou do lote externo. Erro visível ao chamador, reaplicação humana. `app/escala/folgas.py:262-358`, `app/escala/views.py:642-655`. |
| **C1 — marca de feriado** | A unidade por vínculo volta inteira. Na propagação do Posto, a marca e as propagações anteriores podem já estar confirmadas. O operador recebe o erro e pode reaplicar a marca. `app/colaboradores/services/vinculo.py:959-1018`, `app/colaboradores/services/feriado_do_posto.py:325-379`. |
| **C2 — recusa do aceite** | Snapshot e transição do chamado estão no mesmo atomic. Erro chega à tela. Nova tentativa humana. `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`. |
| **C3 — template histórico** | **Pode gravar pela metade.** A regeneração histórica é executada por pessoa. O `except` interrompe esse percurso, registra o erro e permite continuar a regeneração futura. Template e prefixo histórico podem confirmar juntos, deixando o restante desatualizado. O wizard pode mostrar sucesso. `app/escala/services/cadastro_tipo.py:142-143,309-359`, `app/ponto/portas/celula.py:118-135`, `app/escala/views_wizard.py:105-115`. |
| **C3 — gerador de células** | Rollback da rodada inteira da frota. Erro no cron. Próxima rodada às 05:50 do dia seguinte. A regeneração das células existentes estará então olhando outro dia. `app/ponto/management/commands/gerar_celulas.py:303-325,337-353`, `app/config/crons.py:467`. |
| **C3 — município do posto** | Rollback da atualização e de suas regenerações. Erro na tela ou no comando. Nova execução humana. `app/colaboradores/services/estrutura.py:66-107`, `app/colaboradores/views.py:976-979`. |
| **C4 — feriado e template futuro** | Nos formulários atômicos, importação e porta de template, a falha volta a unidade inteira. O operador recebe o erro. Refazimento pela mesma porta. `app/core/views_config.py:40-95,126-181`, `app/escala/services/cadastro_tipo.py:362-384`. |
| **C5 — edição do calendário** | Atomic do calendário e sincronização. Erro na tela. Reaplicação humana. `app/escala/folgas.py:806-899`. |
| **C5 — correção avulsa de vigências** | **Pode ficar incompleta.** O comando reabre, fecha e absorve em etapas separadas. Uma falha após a reabertura pode deixar vigências simultaneamente ativas. O operador vê o erro e pode retomar manualmente. `app/escala/management/commands/corrigir_vinculo_vigencia.py:81-123`, `app/colaboradores/services/vinculo.py:820-873`. |
| **C6 — ESCALA-AUTO** | Rollback do ajuste ou desfazimento vitimado. Erro no comando. Nova execução humana, sujeita à janela de desfazimento. `app/escala/services/escala_auto_executor.py:101-151`. |
| **C7 — reparentamento** | **Pode gravar pela metade.** A migração individual da folga volta inteira, mas o signal de vínculo captura a exceção. O vínculo pode confirmar deixando folgas sem migrar. Erro no log. Comando avulso permite reparentar novamente. `app/escala/folgas.py:741-771`, `app/escala/signals.py:205-211`, `app/escala/management/commands/reparentar_folgas.py:22-34`. |
| **C8 — passivo validado** | O par pessoa/competência vitimado volta inteiro. O comando interrompe o lote. Pares anteriores podem estar confirmados sem executar a cauda de fechamento das disputas. `app/chamados/services/passivo_validado.py:431-489`. |

O **C8 tem uma particularidade importante de retomada**. A nova execução pula perguntas classificadas como `com_registro`, enquanto a cauda trabalha com as disputas dos plantios daquela execução. Assim, repetir o comando pode deixar de alcançar uma disputa quitada na rodada interrompida. `app/chamados/services/passivo_validado.py:359-363,482-489,671-673`, `app/chamados/services/vigia_carimbo.py:65-80`.

O cron de células regenera as existentes de hoje. O tripwire mede divergências futuras. Nenhum deles garante a recomposição da história perdida pelos `except` de C1, C3 e C7. `app/ponto/management/commands/gerar_celulas.py:303-325`, `app/ponto/portas/celula.py:1519-1540`, `app/ponto/management/commands/tripwire_celulas.py:1-8`.

Ocorrência efetiva desses estados parciais em produção **[nao verificado]**.

## 2. QUANTO AFETA?

| Medida | Resultado |
|---|---:|
| DNA comparável, segundo x_3 | 693 colabs, 50.623 dias |
| DNA divergente até hoje | 17 colabs, 186 dias |
| DNA divergente futuro | 2 colabs, 22 dias |
| A2 mudaria contrafactualmente | **15 colabs, 106 dias** |
| Dessas divergências em competência entregue | 0 |
| Deadlocks registrados na sonda | **17** |

Fontes `x_3_entrada_da_obra.md`, referências da sonda `mede.py:220-248,260-318`, `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:939`, `x_4_logs.txt:1-9`. Recontagem independente de x_3 [nao verificado].

Os **15/106 medem alteração contrafactual do A2** diante da divergência de DNA. A regeneração compara cadastro, cobertura e DNA produzido. A medida inclui possíveis diferenças históricas legitimamente preservadas. `app/ponto/portas/celula.py:303-391`, `app/ponto/management/commands/tripwire_celulas.py:1-8`, x_3, `mede.py:208-248`.

A repartição solicitada é esta:

| Atribuição | Resultado comprovável |
|---|---|
| Dos 15/106, quantos foram causados pela fatia 1 | [nao verificado] |
| Dos 15/106, quantos foram causados pela fatia 2 | [nao verificado] |
| Dos 17 deadlocks, quantos identificados como C1–C8 | **0 identificados** |
| Dinheiro efetivamente errado por C1–C8 | [nao verificado] |

A sonda anexada não cruza a divergência de A2 com a raiz transacional causadora. Os deadlocks apresentam a assinatura descrita na seção 7. `app/docs/RELATO.md:939`, x_3, `mede.py:220-248,260-399`, `x_5_deadlocks.txt:2-103`, `x_6_vitimas.txt:1-84`.

Portanto, transportar os 15/106 integralmente para justificar a fatia 2 contrariaria a estratificação por causa exigida na ENTRADA-DE-OBRA. `CLAUDE.md:263-269`.

## 3. JÁ FAZ? Fatia 1 e obras dependentes

**Nenhum dos oito ciclos desaparece integralmente com o escopo informado da fatia 1.**

- C1, C2, C3, C4, C7 e C8 conservam a contraparte do Plano de Folgas, que já adquire suas travas na ordem. `app/escala/views_plano_folgas.py:115-124,214-252`.
- C5 e C6 conservam os pares entre edição de calendário, correção de vigências e ESCALA-AUTO. `app/escala/folgas.py:828-851`, `app/colaboradores/services/vinculo.py:731-756,820-844,1231-1238`.

### FOLGA-TRABALHADA-RESOLVE

O impedimento registrado era B1, entre Resolver E→C e declaração pela pergunta C→E. É precisamente o alcance informado da fatia 1. `app/docs/RELATO.md:2725`, `app/ponto/services/veredito_celula.py:514-528`, `app/chamados/services/validacao.py:591-599`, `app/ponto/services/declarar_dia.py:203-223`.

Dependência específica de C1–C8 para liberar essa obra [nao verificado]. O contrato registrado também depende da DIA e das autoridades de competência. `app/docs/BACKLOG.md:1165`, `app/docs/RELATO.md:2730,2871`.

### P4-SYNC-FERIADO

Tem duas necessidades concretas.

- **C2.** A recusa de aceite adquire V antes de C, enquanto o P4 pretende adquirir C antes de V. Esse foi o impedimento expressamente identificado, inclusive com trava em modo N. `app/docs/RELATO.md:16366`, `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`.
- **C1.** O executor de vínculo com aceite pode pedir C depois de gravar V. A marca de feriado também grava V antes da regeneração que pode adquirir E/C. `app/colaboradores/services/vinculo.py:313-329,411-425,959-1015`, `app/ponto/portas/celula.py:286-298`.

O RED de integração do P4 deve ainda conferir C5 e C8, porque o sync alcança células futuras e passará a compartilhar a ordem E→C. `app/ponto/services/cadastro_futuro.py:52-67`, `app/escala/folgas.py:828-851`, `app/chamados/services/passivo_validado.py:431-449`.

## 4. CABE MENOR?

Sim. Há quatro capturas de exceção que merecem tratamento antes de qualquer expansão da ordenação global.

| Arquivo | Sítio |
|---|---|
| `app/escala/signals.py` | 76–78, 128–130 e 209–211 |
| `app/escala/services/cadastro_tipo.py` | 327–328 |

**Dois arquivos, quatro pontos.** Fazer a falha transacional obrigatória propagar protege os atomics externos existentes contra o sucesso parcial. A cura da inversão exige antecipar as travas na origem. `app/ponto/portas/celula.py:270-298`, `app/colaboradores/services/vinculo.py:198,933`, `app/escala/services/cadastro_tipo.py:142-143`.

### Custo por ciclo e recorte

Os números abaixo são arquivos e sítios existentes de intervenção. Quantidade líquida de linhas alteradas [nao verificado].

| Ciclo | Arquivos e linhas de intervenção | Destino |
|---|---|---|
| **C1** | 5 arquivos. `app/colaboradores/services/vinculo.py:198,933,959`, `app/escala/folgas.py:262`, `app/escala/views.py:642`, `app/colaboradores/services/feriado_do_posto.py:365`, `app/escala/signals.py:76,128` | Construção. Ordem nas origens e propagação da falha histórica. |
| **C2** | 1 arquivo. `app/chamados/services/acoes_chamado.py:144-157` | Construção, pela dependência concreta do P4. |
| **C3** | 3 arquivos no recorte. `app/escala/services/cadastro_tipo.py:309-384`, `app/ponto/management/commands/gerar_celulas.py:345-353`, `app/escala/views.py:642-655` | Construção no template, cron e lote de calendário. Município fica como saldo. `app/colaboradores/services/estrutura.py:66-107`. |
| **C4** | 2 arquivos no contrato integral. `app/core/views_config.py:40-95,126-201`, `app/escala/services/cadastro_tipo.py:362-384` | Saldo da propagação de feriado. O template compartilha a proteção de C3. |
| **C5** | 1 arquivo no recorte. `app/escala/management/commands/corrigir_vinculo_vigencia.py:81-123` | Tornar indivisível a correção da linha do tempo da pessoa. O restante do ciclo calendário/vigências fica como saldo. |
| **C6** | 2 arquivos no contrato integral. `app/escala/folgas.py:828-851`, `app/escala/services/escala_auto_executor.py:144-151` | Saldo. A unidade de desfazimento já é atômica. |
| **C7** | 2 arquivos. `app/escala/folgas.py:741-771`, `app/escala/signals.py:205-211` | Construção. Proteger a migração e impedir sucesso parcial pelo signal. |
| **C8** | 1 arquivo. `app/chamados/services/passivo_validado.py:431-449,482-489` | Construção. E antes do plantio e RED da retomada da cauda das disputas. |

A correção avulsa retroativa conserva sua dívida de atomicidade registrada em x_1. Retenção simultânea das travas necessária para atribuí-la a C1–C8 [nao verificado]. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-245`.

Nos lotes incluídos, utilizar o universo integral de Empresas e Colaboradores antes da primeira escrita, com releitura. A infraestrutura existe. `app/folha/export.py:601-667`, `app/chamados/models.py:3277-3306`.

## 5. DECISÃO — B, fatia 2 reduzida

**Ciclos incluídos: C1, C2, C3, C5, C7 e C8**, com os recortes da tabela anterior. C3 e C5 entram pelas raízes explicitamente selecionadas.

Lista exata de arquivos de produção propostos, descontando as interseções:

1. `app/colaboradores/services/vinculo.py:198,933,959`
2. `app/escala/folgas.py:262,741`
3. `app/escala/views.py:642`
4. `app/colaboradores/services/feriado_do_posto.py:365`
5. `app/escala/signals.py:76,128,209`
6. `app/chamados/services/acoes_chamado.py:144`
7. `app/escala/services/cadastro_tipo.py:309-384`
8. `app/ponto/management/commands/gerar_celulas.py:345`
9. `app/escala/management/commands/corrigir_vinculo_vigencia.py:81-123`
10. `app/chamados/services/passivo_validado.py:431-489`

**Teto proposto:** uma construção e uma volta de verificador, com RED concorrente pelas portas reais antes da cura. `CLAUDE.md:169-178,277-281`, `app/escala/tests/test_atomicidade_plano_folgas.py:12-45`.

A decisão resulta da leitura conjunta de:

- **PRINCIPIO, EMENDA-V3-1212-2015:** protege contra mistura de dado em silêncio e atos sem volta, exigindo prova pela porta real ou dado real. `CLAUDE.md:162-174`.
- **ENTRADA-DE-OBRA, itens 2 e 3:** exige alcance estratificado e privilegia a saída existente. `CLAUDE.md:263-272`.
- **MENOS-E-MAIS:** exige verificar a cura na origem e evitar mecanismo novo. `CLAUDE.md:179-184`.
- **L-001 e L-007:** origem e escritor canônico. `app/docs/LEIS.md:59,65`.

Os REDs dos estados parciais ainda estão [nao verificado]. São o portão para justificar cada intervenção do recorte, sem atribuir os 15/106 a ela.

**O que as outras decisões perdem**

- **A, inteira.** Consome construção em C4, C6 e nas demais raízes de C3/C5 sem dano atribuído medido. Perde a proporcionalidade da ENTRADA-DE-OBRA. `CLAUDE.md:263-281`.
- **C, encerrar.** Deixa sem tratamento os caminhos de sucesso parcial, a cauda interrompida de C8 e o impedimento concreto de C2 para o P4. `app/escala/signals.py:76,128,209`, `app/escala/services/cadastro_tipo.py:327`, `app/chamados/services/passivo_validado.py:482-489`, `app/docs/RELATO.md:16366`.

O restante fica como **saldo registrado**, com aviso sobre as raízes e suas possibilidades de reaplicação. Reabre mediante medida por causa de pelo menos dez colaboradores afetados ou dinheiro errado já exportado. Também deve ser reconsiderado caso uma nova porta introduza regressão concorrente comprovada no seu caminho obrigatório. `CLAUDE.md:166-174,263-272`.

## 6. A fatia 3 muda?

**Mantém seu contrato e ganha uma obrigação de conferência de integração.**

O fechamento já possui aquisição ordenada, releitura e recusa por ordem incorreta. O publicador grava `publicado_em` em atomic que altera a autoridade do K9. `app/ponto/services/fechamento.py:779-797,1118-1152,2433-2453`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/folha/export.py:711-742`.

Existe precedente documentado de ciclo novo entre calendário segurando E2 e pedindo E3 e publicador segurando E3 e pedindo E2 após releitura de titularidade. Logo, ampliar a proteção do publicador exige conferir C3 na integração. `app/docs/RELATO.md:191-192`.

K1 continua sendo a entrega transferida à obra pelo COMPETENCIA-REDUZ-V2-2112-0055, incluindo tela, trilha, desfazimento e portão LU2-06. A m11 foi encerrada sem pouso. `app/docs/BACKLOG.md:2231`, `app/docs/CORTES.md:702`, `app/docs/RELATO.md:2133`.

A certificação da base guardada `799a61f00` [nao verificado].

## 7. Os 17 travamentos reais

### O que os anexos efetivamente demonstram

| Assinatura | Quantidade |
|---|---:|
| COMMIT × DELETE de `ponto_turnomaterializado` | 17 | [nao verificado]
| Vítima executando COMMIT, esperando FK de Batida | 14 | [nao verificado]
| Vítima executando COMMIT, esperando FK de Colaborador | 2 | [nao verificado]
| Vítima executando DELETE | 1 |

Fonte `x_6_vitimas.txt:1-84`.

A reconstituição do outro lado precisa considerar que **o COMMIT pode ser do próprio recompute**. A porta apaga o recorte, insere novamente os turnos e confirma referências a Batida e Colaborador. `app/ponto/nucleo.py:40-86`, `app/ponto/models.py:1244-1259`.

A assinatura observada é distinta dos pares C1–C8. Pode haver escritores de cadastro entre os processos envolvidos, pois existe recompute disparado também pela escala. A identidade desses processos [nao verificado]. `app/ponto/signals.py:65-81`.

### Quem pode ser o outro lado?

Há um candidato concreto demonstrável pelo código.

1. Uma execução de `recompute_turnos` apaga os turnos e os reinsere com suas FKs. `app/ponto/nucleo.py:61-86`.
2. Outra execução de `anotar` adquire `FOR UPDATE` sobre Batida e salva a marca. `app/ponto/registro_batida.py:353-387`.
3. O `post_save` chama outro recompute, que tenta apagar o recorte ocupado pela primeira conexão. `app/ponto/signals.py:19-48`.

A primeira conexão pode aguardar `KEY SHARE` sobre Batida no COMMIT, enquanto a segunda aguarda o DELETE. É precisamente a forma dos 14 eventos com FK sobre Batida. `x_6_vitimas.txt:1-84`. [nao verificado]

Anexar selfie, retratar ou inverter tipo de batida são entradas concretas do escritor. `app/ponto/registro_batida.py:399-407,460-475`, `app/ponto/services/flip_batida.py:79-97,115`, `app/api/views_core.py:751-757,807-819`.

Qual dessas entradas ocorreu em cada deadlock [nao verificado].

Nos dois eventos sobre Colaborador, falta identificar quem reteve a trava incompatível com a FK. A porta central da cópia utiliza `no_key=True`, compatível com essa referência. `app/chamados/models.py:3301-3306`. Escritor e versão responsáveis pelos dois eventos [nao verificado].

### Quem perdeu e quem refaz?

O recompute contém DELETE, novas linhas e eventos de fechamento do turno no mesmo atomic. Se falhar, a fotografia anterior permanece e os novos eventos daquele recompute são desfeitos. `app/ponto/nucleo.py:61-72`.

| Entrada | Perda e refazimento |
|---|---|
| `processar_alertas_turno` | Captura a falha e continua. Pode consultar a fotografia anterior naquela rodada. Próximo tick previsto em **5 minutos**, condicionado à elegibilidade do colaborador. `app/ponto/management/commands/processar_alertas_turno.py:54-81`, `app/config/crons.py:397`. |
| `processar_alertas_avancados` | A falha interrompe o comando antes dos alertas daquela pessoa e das seguintes. Atos anteriores podem permanecer. Próxima execução prevista em **30 minutos**, enquanto ainda estiver no universo de ontem. `app/ponto/management/commands/processar_alertas_avancados.py:28-100,119-205`, `app/config/crons.py:398`. |
| Core por signal | O signal captura a exceção do recompute e registra o erro. Próximo save ou cron elegível pode refazer. Tempo efetivo de recuperação [nao verificado]. `app/ponto/signals.py:19-48`, `app/config/crons.py:397-398`. |

Há uma limitação relevante no cruzamento dos anexos. X_7 contém 13 ocorrências de alertas de turno, duas linhas de exceção dos avançados e uma ocorrência do core. São 16 registros, e as duas linhas dos avançados podem pertencer a uma única exceção encadeada. A correspondência individual com as 17 vítimas SQL [nao verificado]. `x_7_quem_perdeu.txt:1-51`, `x_6_vitimas.txt:1-84`.

### A batida do core foi perdida?

**Pelo caminho normal da batida de chão, a marca está preservada.**

A porta grava Batida antes do `post_save`. O signal captura a falha do atomic interno de recompute. As configurações examinadas não declaram `ATOMIC_REQUESTS`. `app/ponto/registro_batida.py:228-237`, `app/ponto/signals.py:19-48`, `app/config/settings/prod.py:9-18`, `app/config/settings/saas.py:83-92`.

A ocorrência core de 07/12 às 08:00:18 é compatível com a única vítima DELETE às 11:00:18 UTC, caso o primeiro registro esteja em hora local. `x_7_quem_perdeu.txt:48-51`, `x_6_vitimas.txt:6-9`.

O ID da batida, o tipo de ato, o ato

[truncado em 20000 de 21585 caracteres]

## 23/12 05:06 · sessao dae4ad704d8f · - · - · origem=Ronald (tmux)

**Q7 — saldo registrado.** Os 17 deadlocks dos anexos x5/x6 possuem assinatura `COMMIT × DELETE ponto_turnomaterializado`, ausente dos ciclos C1–C8 descritos em x1. São 16 vítimas no COMMIT, sendo 14 esperando FK de Batida e duas de Colaborador, e uma no DELETE. A atribuição individual das vítimas a raiz de cadastro permanece [nao verificado]. [nao verificado]

Um par estrutural demonstrável é `recompute_turnos`, que apaga e reinsere turnos com referências FK a Batida e Colaborador, concorrendo com `anotar`, que trava Batida antes de salvar e acionar o signal do próprio recompute. A selfie é uma entrada possível dessa escrita. `app/ponto/nucleo.py:40-86`, `app/ponto/models.py:1244-1259`, `app/ponto/registro_batida.py:353-387,460-475`, `app/ponto/signals.py:19-48`, `app/api/views_core.py:751-757,807-819`. Identidade efetiva [nao verificado].

- **Alertas de turno:** desfaz o recompute e o evento correspondente, avisa no stdout e segue consumindo os turnos remanescentes. Próximo tick previsto em cinco minutos, condicionado à elegibilidade do colaborador. `app/ponto/nucleo.py:61-72`, `app/ponto/management/commands/processar_alertas_turno.py:54-81`, `app/config/crons.py:397`.
- **Avançados:** falha interrompe o comando antes do N3/N5 daquela pessoa e das seguintes. Atos anteriores podem estar gravados. Próxima execução prevista em 30 minutos, enquanto elegível para o dia de ontem. `app/ponto/management/commands/processar_alertas_avancados.py:28-100,119-205`, `app/config/crons.py:398`.
- **Core:** o signal captura a falha do atomic de recompute. A criação da batida pelo chokepoint ocorre antes do signal, sem atomic externo demonstrado nas APIs ou configurações examinadas. Pelo caminho normal de chão, perde-se o refazer, preservando-se a marca. `app/ponto/registro_batida.py:228-237`, `app/ponto/signals.py:19-48`, `app/config/settings/saas.py:83-92`, `app/api/views_core.py:376-378,648-664`. Identidade e persistência da marca efetivamente envolvida [nao verificado]. A ocorrência core às 08:00:18 coincide com a única vítima DELETE às 11:00:18 UTC caso x7 use hora local.

O x7 contabiliza 16 ocorrências/linhas. As duas do avançado podem representar a mesma exceção encadeada [nao verificado]. Os demais horários também não permitem associar todos os 17 eventos.

A porta de trava de Colaborador da cópia usa `no_key=True`. O RELATO documenta a mudança em 29/11, inicialmente em cópia, e o RED anterior com `FOR UPDATE` incompatível com FK. `app/chamados/models.py:3304`, `app/docs/RELATO-ARQUIVO.md:55986,56002,57991,58056`. Encontram-se pousos posteriores da DIA em `app/docs/RELATO.md:3975,1597`, mas o Git da cópia está indisponível (`fatal: not a git repository`). A alteração responsável pelo zero posterior a 19/12 permanece [nao verificado].

A ENTRADA-DE-OBRA exige alcance medido por colaboradores e dias, além da dependência do juiz em construção. Os 17 eventos não identificam 17 pessoas. Registrar o saldo, reabrindo pela medida de pelo menos dez colaboradores afetados ou dinheiro errado efetivamente exportado. `CLAUDE.md:255-274`. Nenhum arquivo alterado.

## 23/12 05:05 · sessao 552484ff3282 · - · - · origem=Ronald (tmux)

**Achados para o recorte B**

- **C1:** os signals capturam falha na regeneração histórica e continuam com o suplemento futuro. O encerramento pode confirmar o vínculo com células históricas desatualizadas. O executor tem regeneração explícita posterior, que pode reparar o trecho ou desfazer o ato se falhar. `app/escala/signals.py:68-83,120-134`, `app/colaboradores/services/vinculo.py:343-367,933-944`.
- **C3:** o template pode confirmar com regeneração histórica incompleta, preservando o prefixo que passou. A falha histórica é registrada somente no log e o wizard pode comunicar sucesso. `app/escala/services/cadastro_tipo.py:142-143,309-359`, `app/ponto/portas/celula.py:118-135`, `app/escala/views_wizard.py:105-115`.
- **C5:** a correção avulsa da vigência confirma os três passos separadamente. Uma falha depois da reabertura pode preservar vigências sobrepostas. A repetição manual pode completar o ato. `app/escala/management/commands/corrigir_vinculo_vigencia.py:81-123`, `app/colaboradores/services/vinculo.py:798-843,847-873`.
- **C7:** cada migração individual desfaz F e relavra no atomic próprio, mas o signal captura a exceção e permite que o vínculo novo permaneça com folgas antigas. `app/escala/folgas.py:741-753`, `app/escala/signals.py:205-211`.
- **C8:** o par vítima desfaz plantio, regeneração e pauta. Uma falha interrompendo o lote pode deixar uma disputa de par anterior sem o fechamento posterior. Reexecutar pula perguntas classificadas com registro. `app/chamados/services/passivo_validado.py:359-363,431-489,671-673`, `app/chamados/services/vigia_carimbo.py:65-80`.
- **C2, C4 e C6:** o erro sobe à tela ou ao operador do comando, com rollback da respectiva unidade atômica. A repetição humana é possível, com os limites do próprio ato. `app/chamados/services/acoes_chamado.py:144-157`, `app/core/views_config.py:40-95,126-181`, `app/escala/services/escala_auto_executor.py:101-114,118-151`.

O cron diário regenera células existentes de hoje, preservando células históricas existentes e contando divergências futuras. Não recompõe por construção a regeneração histórica perdida. `app/config/crons.py:466-470`, `app/ponto/management/commands/gerar_celulas.py:303-325`, `app/ponto/portas/celula.py:1519-1540`.

O menor remendo para a gravação parcial dos C1/C3/C7 é propagar erro transacional nos quatro pontos de captura de dois arquivos. Isso protege os atomics existentes. A cura dos ciclos requer antecipar as travas nas respectivas raízes. `app/escala/signals.py:76-78,128-130,209-211`, `app/escala/services/cadastro_tipo.py:327-328`. Linhas líquidas de implementação e RED reais [nao verificado].

Nenhum arquivo escrito.

## 23/12 05:04 · sessao 7f8093d69ff0 · - · - · origem=Ronald (tmux)

### 3. Já faz e dependências

- **Nenhum dos oito ciclos desaparece integralmente com a fatia 1.** C1–C4, C7 e C8 têm contraparte no Plano de Folgas, já ordenado. C5 e C6 envolvem edição de calendário, fechamento/reabertura de vigência e ESCALA-AUTO. `app/escala/views_plano_folgas.py:115-124,214-252`, `app/escala/folgas.py:828-851`, `app/colaboradores/services/vinculo.py:731-756,820-844,1231-1238`.
- **FOLGA-TRABALHADA-RESOLVE:** o bloqueio B1 registrado era Resolver E→C contra declaração pela pergunta C→E. A fatia 1 informada resolve essa inversão. Dependência específica de C1–C8 [nao verificado]. Permanece a dependência dos juízes da DIA e da competência. `app/docs/RELATO.md:2725,2730,2871`, `app/ponto/services/veredito_celula.py:514-528`, `app/chamados/services/validacao.py:591-599`, `app/ponto/services/declarar_dia.py:203-223`.
- **P4-SYNC-FERIADO:** C2 é o impedimento explicitamente documentado, inclusive com modo N. O sync pretendido adquire C antes de V, enquanto a recusa restaura V/D antes de adquirir C. `app/docs/RELATO.md:16366`, `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`. Também precisa da ordem antecipada de C1, especialmente executor de vínculo com aceite, que adquire C depois da escrita de V. `app/colaboradores/services/vinculo.py:313-329,411-425,53-61`. A própria porta de feriado adquire V antes da regeneração que pode pedir E/C. `app/colaboradores/services/vinculo.py:959-1015`, `app/ponto/portas/celula.py:286-298`. Modo N já existe. `app/chamados/models.py:3301-3306`.
- P4 pode participar de um C5 equivalente, pois a regeneração futura trava todas as D alcançadas antes de filtrar o vínculo dono. Seu RED de integração deve conferir essa possibilidade e C8 quando adquirir E antes de C. Existência das condições iniciais em produção [nao verificado]. `app/ponto/services/cadastro_futuro.py:52-67`, `app/escala/folgas.py:828-851`, `app/chamados/services/passivo_validado.py:431-449`.

### 6. Fatia 3

O contrato permanece necessário. Qualquer redução da fatia 2 deve preservar a conferência das arestas C1/C3 quando a fatia 3 ampliar os escritores protegidos por Empresa. O ciclo entre calendário e publicador da m9 foi registrado expressamente. `app/docs/RELATO.md:191-192`.

O fechamento já dispõe de aquisição ordenada, releitura e recusa por ordem incorreta. `app/ponto/services/fechamento.py:779-797,1118-1152,2433-2453`. O publicador atual grava o carimbo `publicado_em` sem trava de Empresa demonstrada, alterando a resposta do K9. `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/folha/export.py:711-742`.

K1 permanece transferido à obra, com cadastro pela tela, trilha, desfazimento, medida na sombra e portão da espinha. A carga por Empresa termina uma transação antes de adquirir a próxima. `app/docs/BACKLOG.md:2231`, `app/docs/CORTES.md:702`, `app/docs/RELATO.md:2100-2101,2133`. A base guardada da m11 e o histórico Git estão [nao verificado], pois a cópia não contém repositório Git.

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

_6661 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
